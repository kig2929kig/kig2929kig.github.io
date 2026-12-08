---
layout: single
title: "[AI] 파이썬으로 LLM API 실전 연동하기: JSON 구조화 응답·스트리밍·재시도 설계"
excerpt: "LLM API를 데모가 아니라 서비스에 붙이는 방법을 정리합니다. JSON 스키마로 응답 형식을 고정하고, 스트리밍으로 체감 속도를 높이고, 타임아웃과 429 레이트 리밋을 견디는 재시도, 토큰 비용 관리까지 파이썬 코드로 따라갑니다."
classes: wide
toc: true
categories: [AI]
tags: [인공지능, 파이썬, 파이썬 프로젝트]
---

안녕하세요! 오늘은 요즘 서비스 개발에서 가장 많이 붙이는 외부 의존성, **LLM API**를 다뤄보겠습니다.

노트북에서 `client.chat.completions.create(...)` 한 줄로 답을 받아 보는 것과, 그 코드를 실제 서비스에 넣는 것은 전혀 다른 일입니다. 데모에서는 잘 돌던 코드가 운영에 올라가면 이런 일이 생깁니다.

- 열 번에 한 번은 응답이 ```` ```json ```` 코드 블록으로 감싸져 와서 `json.loads()`가 터집니다.
- 답이 길어지면 게이트웨이가 504를 뱉고, 사용자는 아무것도 못 봅니다.
- 트래픽이 몰리면 429가 쏟아지는데, 재시도 코드가 없어서 요청이 그냥 유실됩니다.
- 월말에 청구서를 보고서야 "이 기능이 이렇게 비쌌나?"를 알게 됩니다.

이 글은 **OpenAI Python SDK(`openai` 패키지)를 기준**으로, 그 네 가지 문제를 하나씩 정면으로 다룹니다. 특정 모델 이름이나 가격표는 쓰지 않습니다. 그건 제공사마다, 시점마다 바뀌는 값이고, 여기서 중요한 건 **구조**이기 때문입니다. 모델 이름은 환경 변수로 빼 두고, 실제 이름은 발급받은 서비스 문서에서 채우시면 됩니다.

> 💡 OpenAI 호환 API(`base_url`만 바꿔 쓰는 형태)를 제공하는 서비스가 많아서, 여기서 다루는 패턴(구조화 응답·스트리밍·재시도·비용 로깅)은 대부분 그대로 옮겨 쓸 수 있습니다. 다만 예외 클래스 이름과 지원 파라미터는 SDK마다 다르니, 그 부분만 각 제공사 문서를 확인하세요.

---

[![요청 준비, API 호출, 응답 검증, 사용자 전달과 재시도·비용·관측성 구조](/assets/images/diagrams/llm-api-production-flow.png)](/assets/images/diagrams/llm-api-production-flow.png)

*운영 코드는 한 번 부르고 끝나지 않는다. 검증하고, 실패하면 다시 부르고, 기록을 남긴다.*

## 🧭 1. 데모 코드와 운영 코드는 무엇이 다른가

먼저 목표를 분명히 하고 가겠습니다. "LLM을 호출한다"는 기능 하나에도 운영에서는 다섯 가지 요구가 붙습니다.

| 요구 | 데모 | 운영 |
|---|---|---|
| **형식** | 텍스트를 사람이 읽으면 끝 | 프로그램이 파싱해야 함 → **스키마로 고정** |
| **속도** | 3초 기다려도 괜찮음 | 첫 글자가 1초 안에 보여야 함 → **스트리밍** |
| **장애** | 실패하면 다시 실행 | 실패해도 사용자 요청은 살아야 함 → **재시도·타임아웃** |
| **비용** | 신경 안 씀 | 요청당 토큰을 기록하고 한도를 둠 → **계측·가드** |
| **관측** | `print()` | 누가·언제·얼마나·왜 실패했는지 남김 → **구조화 로그** |

이 글의 순서도 이 표를 그대로 따라갑니다. 준비 → 형식 → 속도 → 장애 → 비용 → 오류 → 통합 코드.

### 준비물

```bash
# 가상환경은 프로젝트마다 따로 (파이썬 3.10 이상 권장)
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

pip install openai python-dotenv pydantic
# 토큰 수를 직접 세어 보고 싶다면
pip install tiktoken
```

예제 파일 구조는 이렇게 잡겠습니다.

```
llm-app/
├── .env                 # API 키 (절대 커밋 금지)
├── .gitignore
├── prices.json          # 모델별 단가표 (제공사 문서에서 채움)
├── llm_client.py        # 이 글의 핵심: 호출·재시도·로깅·비용
└── app.py               # 서비스에서 쓰는 쪽
```

---

## 🔑 2. API 키와 클라이언트 설정

### 키는 코드에 쓰지 않습니다

가장 흔한 사고가 **키를 코드에 하드코딩해서 GitHub에 올리는 것**입니다. 공개 저장소에 올라간 키는 몇 분 안에 스캔되어 악용됩니다. 아래 세 가지만 지키면 됩니다.

```bash
# .env
OPENAI_API_KEY=sk-...여기에_본인_키...
LLM_MODEL=여기에_사용할_모델_이름
```

```gitignore
# .gitignore
.env
.venv/
__pycache__/
```

```python
# llm_client.py (앞부분)
import os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()                      # .env를 환경 변수로 올립니다

MODEL = os.environ["LLM_MODEL"]    # 없으면 여기서 KeyError → 조용히 기본값으로 도망가지 않게

client = OpenAI(
    api_key=os.environ["OPENAI_API_KEY"],
    timeout=60.0,      # 요청 하나에 60초 (기본값은 10분입니다)
    max_retries=0,     # 재시도는 아래에서 직접 설계합니다 (이유는 5장에서)
)
```

`os.environ["..."]`처럼 **대괄호로 접근**한 점을 눈여겨보세요. `os.environ.get()`은 키가 없으면 `None`을 돌려주고, 그러면 SDK가 엉뚱한 곳에서 "인증 실패"로 터집니다. 설정 누락은 **시작 시점에** 드러나는 게 훨씬 낫습니다.

> ⚠️ 브라우저(프론트엔드)에서 직접 LLM API를 호출하지 마세요. 프론트엔드에 넣은 키는 개발자 도구로 그대로 보입니다. **키는 항상 서버에서만** 쓰고, 브라우저는 내 서버를 호출하게 만드세요.

키가 유출된 것 같다면 순서는 **① 대시보드에서 해당 키 폐기(revoke) → ② 새 키 발급 → ③ 서버 환경 변수 교체 → ④ 사용량 확인**. 폐기가 먼저입니다. 새 키를 먼저 만들면 유출된 키가 계속 살아 있습니다.

### 첫 호출과 응답 구조

```python
resp = client.chat.completions.create(
    model=MODEL,
    messages=[
        {"role": "system", "content": "당신은 간결하게 답하는 한국어 기술 도우미입니다."},
        {"role": "user", "content": "파이썬에서 리스트와 튜플의 차이를 한 문장으로 알려줘."},
    ],
    temperature=0.2,               # 0에 가까울수록 일관적, 높을수록 다양
    max_completion_tokens=300,     # 응답 길이 상한
)

print(resp.choices[0].message.content)
print(resp.usage)
```

응답에서 실제로 봐야 하는 필드는 네 개입니다.

| 필드 | 의미 | 운영에서 쓰는 법 |
|---|---|---|
| `choices[0].message.content` | 본문 텍스트 | `None`일 수 있음 → 반드시 확인 |
| `choices[0].finish_reason` | 왜 끝났는가 | `length`면 **잘린 것** → 잘림 처리 |
| `choices[0].message.refusal` | 안전 정책상 거부 | 거부도 정상 응답의 한 종류로 처리 |
| `usage.prompt_tokens` / `completion_tokens` | 입력/출력 토큰 | 비용 계산과 로그의 근거 |

`finish_reason`은 대표적으로 `stop`(정상 종료), `length`(토큰 상한 도달), `content_filter`(필터), `tool_calls`(도구 호출)가 옵니다. **`stop`이 아닌 경우를 정상으로 취급하면** 잘린 JSON을 파싱하려다 이상한 오류가 나고, 원인은 한참 떨어진 곳에서 찾게 됩니다.

> 💡 `max_completion_tokens`는 비교적 최근에 정리된 이름이고, 예전 코드·구형 모델에서는 `max_tokens`를 씁니다. 둘을 동시에 넘기면 오류가 날 수 있으니, **쓰는 모델의 문서에서 어느 쪽인지 확인**하고 하나만 넘기세요. 최신 모델일수록 `max_completion_tokens`가 권장됩니다.

### temperature와 top_p

- **temperature**: 확률 분포를 얼마나 평평하게 만들지. 분류·추출·JSON 생성은 `0`~`0.3`, 브레인스토밍은 `0.8` 이상.
- **top_p**: 누적 확률 컷오프. temperature와 **둘 다 동시에 만지지** 말고 하나만 조절하는 게 보통입니다.
- 아무리 `0`으로 둬도 **완전히 같은 출력이 보장되지는 않습니다.** "결정적이어야 하는 값"은 모델 출력이 아니라 코드에서 검증·고정해야 합니다. (그래서 다음 장이 JSON 스키마입니다.)

---

## 🧱 3. JSON 구조화 응답: 파싱되는 응답 만들기

### "JSON으로 답해줘"는 약속이 아니라 부탁입니다

프롬프트에 "설명 없이 JSON만 출력해"라고 쓰면 90%는 잘 됩니다. 나머지 10%가 문제입니다.

~~~
```json
{
  "category": "배송",
  ...
}
```                    ← 코드 펜스로 감싸 옴 → json.loads() 실패
~~~

- 앞뒤에 "네, 요청하신 결과입니다:" 같은 인사말이 붙음
- 키 이름이 `category`였다가 `카테고리`로 바뀜
- 마지막 중괄호가 없음(토큰 상한에 잘림)
- `"priority": "높음"`처럼 **enum에 없는 값**이 옴

이걸 정규식으로 긁어내는 코드를 쓰기 시작하면 유지보수가 끝나지 않습니다. 그래서 API 차원에서 형식을 고정하는 기능이 나왔습니다.

### 세 단계로 이해하는 구조화 응답

| 단계 | 방법 | 보장 | 언제 쓸까 |
|---|---|---|---|
| ① 자유 텍스트 | 프롬프트로 부탁 | 없음 | 사람이 읽는 글 |
| ② JSON 모드 | `response_format={"type": "json_object"}` | **유효한 JSON**까지만 | 스키마가 자주 바뀌는 실험 |
| ③ 구조화 출력 | `response_format={"type": "json_schema", ...}` | **내 스키마 준수** | 운영 코드 (권장) |

②와 ③의 차이가 핵심입니다. JSON 모드는 "문법이 맞는 JSON"을 보장하지만 **필드가 내가 원하는 대로 온다는 보장은 없습니다.** ③ 구조화 출력(Structured Outputs)은 내가 넘긴 JSON Schema에 맞춰 출력을 제한합니다. 다만 **모델 지원 여부**가 있으니(구형 모델은 ③ 미지원) 쓰는 모델의 지원 목록을 확인해야 하고, 지원하지 않으면 ② + 검증으로 내려가면 됩니다.

> 💡 최신 SDK/API에는 `text.format` 방식의 Responses API도 있습니다. 개념은 같습니다 — "스키마를 주고, 그 스키마대로 받는다". 여기서는 호환성이 넓은 Chat Completions 경로로 설명합니다.

### 스키마 작성 규칙 (strict 모드)

strict 모드에는 지켜야 하는 규칙이 몇 개 있습니다. 이걸 어기면 400이 납니다.

1. **모든 필드를 `required`에 넣습니다.** "선택 필드"는 `required`에서 빼는 게 아니라 **`null`을 허용**해서 표현합니다.
2. **`additionalProperties: false`** 를 객체마다 넣습니다. 정의하지 않은 키가 끼어들지 못하게 막습니다.
3. 값의 후보가 정해져 있으면 **`enum`** 을 씁니다. 자유 문자열보다 훨씬 안정적입니다.
4. `description`을 충실히 씁니다. 스키마는 **검증 규칙이자 프롬프트**입니다.
5. 지원하지 않는 JSON Schema 키워드가 있을 수 있습니다. 복잡한 스키마를 쓰기 전에 제공사 문서의 "지원 스키마" 항목을 확인하세요.

### 예제: 문의 메일 자동 분류

고객 문의 메일을 받아서 분류·요약하는 기능을 만든다고 해봅시다.

```python
INQUIRY_SCHEMA = {
    "type": "object",
    "properties": {
        "category": {
            "type": "string",
            "enum": ["배송", "환불", "결제", "상품문의", "기타"],
            "description": "문의의 주된 분류",
        },
        "priority": {
            "type": "string",
            "enum": ["높음", "보통", "낮음"],
            "description": "24시간 내 응답이 필요하면 높음",
        },
        "summary": {
            "type": "string",
            "description": "고객이 원하는 것을 2문장 이내로 요약",
        },
        "order_number": {
            "type": ["string", "null"],
            "description": "주문번호가 본문에 있으면 그대로, 없으면 null",
        },
        "needs_human": {
            "type": "boolean",
            "description": "법적 분쟁·개인정보·감정적 불만이면 true",
        },
    },
    "required": ["category", "priority", "summary", "order_number", "needs_human"],
    "additionalProperties": False,
}
```

`order_number`를 `"type": ["string", "null"]`로 둔 부분이 포인트입니다. **선택 필드를 `required`에서 빼는 대신 `null`을 허용**하는 것이 strict 모드의 정석입니다. 그래야 "키가 없음"과 "값이 없음"이 한 가지 경우로 정리됩니다.

### 호출 코드

```python
import json

def classify_inquiry(text: str) -> dict:
    resp = client.chat.completions.create(
        model=MODEL,
        messages=[
            {
                "role": "system",
                "content": (
                    "너는 이커머스 고객문의 분류기다. "
                    "본문에 없는 정보는 추측하지 말고 null로 둔다. "
                    "요약은 고객의 요구만 담는다."
                ),
            },
            {"role": "user", "content": text},
        ],
        response_format={
            "type": "json_schema",
            "json_schema": {
                "name": "inquiry_classification",
                "strict": True,
                "schema": INQUIRY_SCHEMA,
            },
        },
        temperature=0,
        max_completion_tokens=500,
    )

    choice = resp.choices[0]

    # ① 잘림 확인 — 이걸 빼면 "왜 JSON이 깨졌지?"로 하루를 보냅니다
    if choice.finish_reason == "length":
        raise ValueError(
            f"응답이 잘렸습니다. max_completion_tokens를 늘리거나 입력을 줄이세요. "
            f"(usage={resp.usage})"
        )

    # ② 거부 확인
    if choice.message.refusal:
        raise ValueError(f"모델이 응답을 거부했습니다: {choice.message.refusal}")

    content = choice.message.content
    if not content:
        raise ValueError("빈 응답을 받았습니다")

    # ③ 파싱
    return json.loads(content)
```

`json_schema`의 `name`은 스키마 식별자입니다(영문·숫자·언더스코어). 같은 이름으로 스키마를 자주 바꾸면 캐시가 어긋날 수 있으니, **스키마를 바꾸면 `name`도 바꾸는** 편이 안전합니다.

### 스키마가 잡지 못하는 것은 코드로 검증합니다

스키마는 **형태**만 보장합니다. "환불 문의인데 주문번호가 없으면 사람이 봐야 한다" 같은 **업무 규칙**은 코드의 몫입니다. 여기서 pydantic이 편합니다.

```python
from pydantic import BaseModel, Field, ValidationError
from typing import Literal

class Inquiry(BaseModel):
    category: Literal["배송", "환불", "결제", "상품문의", "기타"]
    priority: Literal["높음", "보통", "낮음"]
    summary: str = Field(min_length=1, max_length=300)
    order_number: str | None = None
    needs_human: bool

def classify_and_validate(text: str) -> Inquiry:
    raw = classify_inquiry(text)
    try:
        item = Inquiry.model_validate(raw)
    except ValidationError as err:
        # 스키마를 지켰는데도 여기까지 오면: 모델/스키마 버전 불일치를 의심
        raise ValueError(f"검증 실패: {err}") from err

    # 업무 규칙은 여기서
    if item.category in ("환불", "결제") and not item.order_number:
        item = item.model_copy(update={"needs_human": True})

    return item
```

이렇게 하면 "모델이 이상한 값을 줬다"와 "내 업무 규칙에 안 맞는다"가 **코드에서 구분**됩니다. 장애 대응할 때 이 구분이 결정적입니다.

### 구조화 응답이 실패했을 때의 전략

실패는 세 종류로 나눠서 대응합니다.

| 실패 유형 | 신호 | 대응 |
|---|---|---|
| 형식 위반 | `json.loads` 예외, `ValidationError` | 오류 메시지를 붙여 **1~2회 재요청** |
| 잘림 | `finish_reason == "length"` | 상한 올리기 / 입력 줄이기 / 분할 |
| 거부 | `message.refusal` 있음 | 재시도 무의미 → 사람 검토 큐로 |

재요청할 때는 **왜 실패했는지를 프롬프트에 넣는 것**이 효과적입니다.

```python
def classify_with_repair(text: str, attempts: int = 2) -> Inquiry:
    last_error: Exception | None = None
    for _ in range(attempts):
        try:
            return classify_and_validate(text)
        except (json.JSONDecodeError, ValueError) as err:
            last_error = err
            # 다음 시도에서는 "왜 실패했는지"를 문맥에 추가합니다
            text = (
                f"{text}\n\n[이전 시도 오류] {err}\n"
                "위 오류를 고쳐서 스키마에 정확히 맞는 JSON만 출력하세요."
            )
    raise RuntimeError(f"구조화 응답 실패: {last_error}")
```

> 💡 재요청도 **비용**입니다. 같은 요청을 3번 하면 3번 과금됩니다. 재요청은 2회로 제한하고, 그 이상은 폴백(더 단순한 스키마, 상위 모델, 사람 검토)으로 넘기는 편이 낫습니다.

---

## 🌊 4. 스트리밍: 체감 속도를 바꾸는 가장 큰 스위치

### 왜 필요한가

LLM 응답에서 사용자가 가장 답답해하는 건 **"첫 글자가 나오기까지의 시간"** 입니다. 800토큰짜리 답을 한 번에 받으면 8초 동안 빈 화면을 봐야 합니다. 스트리밍을 켜면 같은 8초라도 **0.8초에 첫 글자가 뜨고** 나머지가 흘러갑니다. 총 시간은 같지만 체감은 완전히 다릅니다.

부수 효과도 큽니다. 긴 응답을 한 번에 기다리면 **프록시·게이트웨이 타임아웃**(Nginx `proxy_read_timeout`, 로드밸런서 idle timeout)에 걸려 504가 나기 쉽습니다. 스트리밍은 조각이 계속 흐르므로 그 사이 idle이 없습니다.

### 기본 코드

```python
def stream_answer(prompt: str) -> str:
    stream = client.chat.completions.create(
        model=MODEL,
        messages=[{"role": "user", "content": prompt}],
        stream=True,
        stream_options={"include_usage": True},   # 마지막 청크에 usage를 실어 줍니다
        temperature=0.3,
    )

    parts: list[str] = []
    usage = None

    for chunk in stream:
        if chunk.usage is not None:      # usage 전용 청크 (choices가 비어 있음)
            usage = chunk.usage
        if not chunk.choices:            # usage 청크는 choices가 없습니다
            continue

        delta = chunk.choices[0].delta.content
        if delta:
            parts.append(delta)
            print(delta, end="", flush=True)

    text = "".join(parts)
    print(f"\n\n[usage] {usage}")
    return text
```

스트리밍 청크는 **완성된 문장이 아니라 토큰 조각**입니다. 한글은 특히 토큰 경계가 글자 중간에 걸릴 수 있어서, `print()`로 보여줄 때는 괜찮지만 **청크를 따로 저장하거나 번역하면 깨집니다.** 항상 `"".join(parts)`로 합친 뒤 다루세요.

### FastAPI + SSE로 브라우저에 흘려보내기

```python
import json
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

@app.get("/api/answer")
def answer(q: str):
    def events():
        stream = client.chat.completions.create(
            model=MODEL,
            messages=[{"role": "user", "content": q}],
            stream=True,
        )
        try:
            for chunk in stream:
                if not chunk.choices:
                    continue
                delta = chunk.choices[0].delta.content
                if delta:
                    payload = json.dumps({"delta": delta}, ensure_ascii=False)
                    yield f"data: {payload}\n\n"
            yield "data: [DONE]\n\n"
        except Exception as err:                    # 스트림 도중 오류
            payload = json.dumps({"error": str(err)}, ensure_ascii=False)
            yield f"data: {payload}\n\n"

    return StreamingResponse(
        events(),
        media_type="text/event-stream",
        headers={"X-Accel-Buffering": "no"},        # Nginx 버퍼링 끄기
    )
```

프록시 뒤에 둔다면 Nginx 쪽도 손봐야 합니다.

```nginx
location /api/answer {
    proxy_pass http://127.0.0.1:8000;
    proxy_buffering off;              # 조각을 모았다 보내지 않음
    proxy_cache off;
    proxy_read_timeout 300s;          # 스트림이 오래 이어질 수 있음
    proxy_http_version 1.1;
    proxy_set_header Connection "";
}
```

> 💡 `X-Accel-Buffering: no` 헤더와 `proxy_buffering off`를 빼먹으면 **서버는 스트리밍하는데 브라우저는 다 끝난 뒤에 한 번에 받습니다.** "스트리밍이 안 돼요"의 90%가 이 조합입니다. Nginx 설정 전반은 [Nginx 리버스 프록시와 HTTPS 가이드](https://kig2929kig.github.io/network/nginx-reverse-proxy-https-certbot-guide/)를 참고하세요.

### 스트리밍의 함정: 재시도가 안 됩니다

이건 꼭 기억하셔야 합니다. **SDK의 자동 재시도는 스트리밍 응답에는 적용되지 않습니다.** 이유는 명확합니다 — 이미 사용자에게 흘려보낸 조각을 다시 보내면 **출력이 중복**됩니다.

그래서 스트림에서 오류가 나면 이렇게 판단합니다.

1. **첫 조각이 나오기 전에 실패** → 아직 아무것도 안 보냈으니 **재시도해도 안전**합니다.
2. **조각이 나온 뒤 실패** → 자동 재시도 금지. 부분 출력을 살리고, 사용자에게 "응답이 중단되었습니다 · 다시 시도" 버튼을 주는 쪽이 정직합니다.

```python
import time

def stream_with_safe_retry(prompt: str, attempts: int = 3) -> str:
    for attempt in range(1, attempts + 1):
        parts: list[str] = []
        try:
            stream = client.chat.completions.create(
                model=MODEL,
                messages=[{"role": "user", "content": prompt}],
                stream=True,
            )
            for chunk in stream:
                if not chunk.choices:
                    continue
                delta = chunk.choices[0].delta.content
                if delta:
                    parts.append(delta)
            return "".join(parts)

        except Exception:
            # 아직 아무것도 못 보냈다면 재시도가 안전합니다
            if not parts and attempt < attempts:
                time.sleep(2 ** attempt)
                continue
            # 이미 일부를 보냈다면 부분 결과를 살려서 올려보냅니다
            raise RuntimeError(
                "스트림이 중단되었습니다. 부분 응답: " + "".join(parts)[:200]
            )
```

> 💡 스트림 도중의 오류는 **HTTP 오류가 아니라 스트림 이벤트**로 올 수도 있습니다. `try/except`로 감싸되, 이벤트 타입(`error`, `response.failed` 등)도 함께 확인하는 습관을 들이세요.

---

## 🔁 5. 재시도와 타임아웃 설계

여기가 운영 품질을 가장 크게 가르는 부분입니다. "재시도 3회"라는 한 줄도 **어떤 오류를, 얼마나 기다려서, 언제 포기할지**가 정해져야 의미가 있습니다.

### 어떤 오류를 재시도하는가

| 응답 | 의미 | 재시도? | 비고 |
|---|---|---|---|
| 연결 실패 / 타임아웃 | 네트워크·서버 지연 | ✅ | 지수 백오프 |
| 408 Request Timeout | 서버가 요청 시간 초과 | ✅ | |
| 409 Conflict | 일시적 충돌 | ✅ | |
| **429 Too Many Requests** | 레이트 리밋 | ✅ | **`Retry-After` 존중** |
| 500, 502, 503 | 서버 내부/과부하 | ✅ | 503은 과부하 신호 |
| 400 Bad Request | 요청이 잘못됨 | ❌ | 코드를 고쳐야 함 |
| 401 / 403 | 인증·권한 | ❌ | 키·프로젝트 설정 문제 |
| 404 | 모델명 오타 등 | ❌ | |
| 422 | 파라미터·스키마 문제 | ❌ | |

핵심 원칙 하나: **내가 고치지 않으면 절대 성공하지 않는 오류는 재시도하지 않습니다.** 400·401을 세 번 다시 보내면 같은 400을 세 번 받고, 사용자는 3배로 기다립니다.

### SDK의 기본 재시도를 먼저 알아 둡니다

OpenAI Python SDK는 **기본적으로 2회 자동 재시도**합니다. 연결 오류, 408, 409, 429, 5xx가 대상이고, 짧은 지수 백오프를 씁니다. 본문을 안전하게 다시 보낼 수 있는 요청만 재시도합니다.

```python
# SDK 기본: max_retries=2
client = OpenAI(max_retries=2)

# 요청 단위로만 바꾸고 싶을 때
client.with_options(max_retries=5).chat.completions.create(...)
```

그런데 여기에 함정이 있습니다. **내 코드에도 재시도 루프를 두면 재시도가 곱해집니다.** SDK 2회 × 내 루프 4회 = 최대 12번 호출입니다. 12번 과금되고, 12번 실패하고, 응답은 1분 뒤에 돌아옵니다.

그래서 두 가지 중 하나를 고르세요.

- **SDK에 맡긴다**: `max_retries=3` 정도로 두고 직접 루프를 쓰지 않는다.
- **직접 관리한다**: `max_retries=0`으로 끄고, 아래처럼 내 루프에서만 재시도한다. (세밀한 제어·로깅에 유리)

이 글은 후자를 씁니다. 이미 클라이언트를 `max_retries=0`으로 만들었죠.

### 직접 구현하는 재시도: 백오프 + 지터 + 상한

```python
import logging
import random
import time
from functools import wraps

from openai import (
    APIConnectionError,
    APITimeoutError,
    InternalServerError,
    RateLimitError,
)

logger = logging.getLogger("llm")

RETRYABLE = (APIConnectionError, APITimeoutError, RateLimitError, InternalServerError)


def retry_after_seconds(err: Exception) -> float | None:
    """429 응답의 Retry-After 헤더를 초 단위로 읽습니다 (없거나 이상하면 None)."""
    response = getattr(err, "response", None)
    if response is None:
        return None
    value = response.headers.get("retry-after")
    try:
        return float(value)
    except (TypeError, ValueError):
        return None


def retry_llm(max_attempts: int = 4, base_delay: float = 1.0, max_delay: float = 20.0):
    """재시도 가능한 오류만 지수 백오프로 다시 시도합니다."""
    def decorator(fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return fn(*args, **kwargs)
                except RETRYABLE as err:
                    if attempt == max_attempts:
                        logger.error("LLM 호출 최종 실패: %s", err)
                        raise

                    delay = retry_after_seconds(err)
                    if delay is None:
                        # 1, 2, 4, 8... 초에 지터(0.8~1.2배)를 곱합니다
                        delay = base_delay * (2 ** (attempt - 1))
                        delay *= random.uniform(0.8, 1.2)
                        delay = min(delay, max_delay)
                    elif delay > max_delay:
                        # 서버 요구 대기가 내 상한보다 길다 → 더 빨리 보내면 또 429
                        logger.error(
                            "Retry-After(%.0fs) > 상한(%.0fs): 재시도를 중단합니다",
                            delay, max_delay,
                        )
                        raise

                    logger.warning(
                        "LLM 재시도 %d/%d: %s (%.1fs 후)",
                        attempt, max_attempts, type(err).__name__, delay,
                    )
                    time.sleep(delay)
        return wrapper
    return decorator
```

네 가지가 들어 있습니다.

1. **`Retry-After` 우선** — 서버가 "이만큼 기다려"라고 말했으면 그게 정답입니다. 무시하고 빨리 다시 보내면 429만 더 쌓입니다.
2. **지터(jitter)** — 여러 워커가 동시에 실패하면 같은 시각에 같이 재시도해서 또 429가 납니다. 0.8~1.2배 흔들어 그 동시성을 흩습니다.
3. **상한(`max_delay`)** — 지수 백오프는 그냥 두면 1024초까지 늘어납니다. 전체 대기 시간에 상한을 둬야 요청이 영원히 매달리지 않습니다.
4. **상한보다 긴 안내는 포기** — 서버가 `Retry-After`로 60초를 요구했는데 내 상한이 20초라면, 20초 만에 다시 보내도 다시 429입니다. 이 경우는 재시도를 멈추고 상위(큐, 사람, 다른 모델)로 넘깁니다.

### 타임아웃은 계층으로 맞춥니다

타임아웃은 한 곳만 설정하면 의미가 없습니다. 요청이 지나는 길목마다 시간 제한이 있고, **가장 안쪽이 가장 짧아야** 합니다.

```
브라우저(프론트 fetch abort: 90s)
  └─ Nginx (proxy_read_timeout: 120s)
       └─ 앱 워커 (gunicorn --timeout 90 / uvicorn 기본)
            └─ LLM SDK (timeout=60s)
                 └─ 시도당 타임아웃
```

```python
client = OpenAI(
    timeout=60.0,        # 전체 요청 60초
    max_retries=0,
)

# 연결은 빨리 실패하고, 읽기는 길게 (스트리밍이 아닌 일반 호출 기준)
timeout = (5.0, 60.0)    # (connect, read) 형태의 튜플도 받습니다
```

타임아웃이 나면 `APITimeoutError`가 발생합니다. 주의할 점 두 가지.

- **타임아웃 난 요청도 기본 설정에서는 재시도됩니다.** 즉 "60초 × (1+2회)" 동안 사용자를 붙잡아 둘 수 있습니다. 사용자에게 보이는 응답 시간이 중요하면 **전체 데드라인**을 따로 두세요.
- **재시도 전체 시간에 상한**을 걸어야 합니다. 시도 횟수만 제한하면 60초 × 4 = 4분이 됩니다.

```python
import time

def call_with_deadline(fn, deadline_seconds: float = 45.0, **kwargs):
    started = time.monotonic()
    @retry_llm(max_attempts=3, base_delay=1.0, max_delay=8.0)
    def _inner():
        if time.monotonic() - started > deadline_seconds:
            raise TimeoutError(f"전체 데드라인 {deadline_seconds}s 초과")
        return fn(**kwargs)
    return _inner()
```

### 동시에 많이 보낼 때: 레이트 리밋을 미리 지키기

429는 "재시도해서 푸는 문제"가 아니라 **"요청량을 줄여야 하는 신호"** 입니다. 레이트 리밋은 보통 **분당 요청 수(RPM)** 와 **분당 토큰 수(TPM)** 두 축으로 걸립니다. 재시도만 열심히 하면 TPM은 계속 차 있는데 요청만 더 쌓입니다.

비동기로 대량 처리할 때는 **동시성 상한**을 두는 게 가장 효과적입니다.

```python
import asyncio
from openai import AsyncOpenAI

aclient = AsyncOpenAI(timeout=60.0, max_retries=2)

async def summarize(doc: str, sem: asyncio.Semaphore) -> str:
    async with sem:                                  # 동시에 5개까지만
        resp = await aclient.chat.completions.create(
            model=MODEL,
            messages=[{"role": "user", "content": f"다음을 3문장으로 요약:\n\n{doc}"}],
            temperature=0,
        )
        return resp.choices[0].message.content or ""

async def summarize_many(docs: list[str]) -> list[str]:
    sem = asyncio.Semaphore(5)
    return await asyncio.gather(*(summarize(d, sem) for d in docs))
```

동시성을 5로 두면 처리량은 충분하면서 429는 크게 줄어듭니다. 처음에는 3~5에서 시작해서 429 로그를 보며 올리세요.

> 💡 **레이트 리밋은 계정·조직 단위로 걸립니다.** 내 서버가 조용해도 같은 조직의 다른 서비스(배치 작업, 테스트 환경)가 TPM을 다 먹으면 429가 납니다. 대시보드에서 사용량을 함께 보세요.

### 재시도와 부작용

재시도는 **같은 요청이 두 번 성공할 수 있다**는 뜻입니다. LLM 호출 자체는 읽기라 안전하지만, 그 결과로 무언가를 하면 위험합니다.

```python
# ❌ 위험: 타임아웃 후 재시도되면 메일이 두 번 갈 수 있습니다
@retry_llm()
def notify():
    text = call_llm(...)
    send_email(text)              # 부작용이 재시도 안에 있음

# ✅ 안전: 외부 호출이 모두 끝난 뒤에 한 번만
def notify_safe():
    text = call_llm(...)          # 재시도는 여기까지만
    send_email(text)              # 성공한 뒤에 단 한 번
```

결제·메일·DB 쓰기는 **LLM 호출이 성공한 뒤, 재시도 루프 밖에서** 한 번만. 이 원칙만 지켜도 사고의 절반이 사라집니다.

---

## 💰 6. 비용 관리: 토큰을 세고, 한도를 두고, 기록하기

### 토큰이 곧 돈입니다

비용은 대개 이렇게 계산됩니다.

```
비용 = 입력 토큰 × 입력 단가 + 출력 토큰 × 출력 단가
```

중요한 감각 두 가지.

- **출력 토큰이 입력보다 비쌉니다.** (제공사·모델마다 배수는 다릅니다.) "길게 답해줘"는 생각보다 비쌉니다.
- **시스템 프롬프트도 매 요청 과금됩니다.** 2,000토큰짜리 시스템 프롬프트를 붙이고 하루 10,000번 호출하면, 시스템 프롬프트만 2,000만 토큰입니다.

### 단가표는 코드에 박지 않습니다

가격은 자주 바뀝니다. 코드에 숫자를 쓰면 어느 순간 조용히 틀린 계산을 합니다. 파일로 분리하고, **모르는 모델은 계산을 거부**하게 만드세요.

```json
// prices.json — 값은 반드시 제공사 가격표에서 확인해 채우세요 (1M 토큰당 USD)
{
  "여기에_모델_이름": { "input": 0.0, "output": 0.0 }
}
```

```python
import json
from pathlib import Path

PRICES = json.loads(Path("prices.json").read_text(encoding="utf-8"))

def estimate_cost_usd(model: str, prompt_tokens: int, completion_tokens: int) -> float:
    """단가가 없으면 KeyError. 조용히 0원으로 계산하는 것이 가장 위험합니다."""
    price = PRICES[model]
    return (prompt_tokens * price["input"] + completion_tokens * price["output"]) / 1_000_000
```

### 토큰을 미리 세어 보고 싶다면

호출 전에 대략의 크기를 알고 싶을 때는 `tiktoken`을 씁니다. 단, **로컬 계산은 근사치**입니다. 메시지 포맷 오버헤드, 이미지·도구 호출, 제공사의 토크나이저 차이 때문에 실제 `usage`와 조금 다릅니다. 정산의 근거는 항상 **응답의 `usage`** 를 쓰세요.

```python
import tiktoken

def count_tokens(text: str, model: str) -> int:
    try:
        enc = tiktoken.encoding_for_model(model)
    except KeyError:
        # 아직 라이브러리가 모르는 새 모델일 때의 근사치
        enc = tiktoken.get_encoding("o200k_base")
    return len(enc.encode(text))
```

### 모든 호출을 한 줄씩 기록합니다

비용 관리의 시작은 **측정**입니다. 요청마다 아래 항목을 JSON 로그로 남기면, "어느 기능이 얼마를 쓰는지"가 바로 보입니다.

```python
import json
import logging
import time

logger = logging.getLogger("llm.usage")

def log_usage(feature: str, model: str, resp, elapsed: float) -> float:
    usage = resp.usage
    cost = estimate_cost_usd(model, usage.prompt_tokens, usage.completion_tokens)
    logger.info(json.dumps({
        "feature": feature,                  # "inquiry_classify", "summary" 등
        "model": model,
        "prompt_tokens": usage.prompt_tokens,
        "completion_tokens": usage.completion_tokens,
        "elapsed_ms": round(elapsed * 1000),
        "cost_usd": round(cost, 6),
    }, ensure_ascii=False))
    return cost
```

`feature` 태그가 핵심입니다. 이게 없으면 월말 청구서를 보고도 **어떤 기능을 손대야 하는지** 알 수 없습니다.

### 줄이는 방법 (효과 큰 순서)

| 방법 | 효과 | 주의 |
|---|---|---|
| **`max_completion_tokens` 상한** | 출력 폭주 차단 | 너무 작으면 잘림 → `finish_reason` 확인 |
| **프롬프트 캐시 활용** | 긴 공통 프리픽스 비용 절감 | 공통 부분을 **앞에 고정**해야 적중 |
| **모델 라우팅** | 쉬운 일은 저렴한 모델로 | 품질 게이트 필요 |
| **결과 캐싱** | 같은 입력은 재호출 안 함 | 입력 해시 키, TTL |
| **입력 다이어트** | 불필요한 예시·설명 제거 | 품질과 트레이드오프 |
| **배치 API** | 급하지 않은 대량 작업 | 실시간성 없음 |
| **문서 분할·검색** | 긴 문서 통째로 넣지 않기 | 검색 품질이 관건 |

프롬프트 캐시는 특히 효과가 큽니다. 대화형 서비스에서 **시스템 프롬프트와 도구 정의를 매번 똑같이, 맨 앞에** 두면 캐시가 적중합니다. 반대로 요청마다 타임스탬프나 사용자 이름을 시스템 프롬프트에 끼워 넣으면 캐시가 매번 깨집니다.

### 일일 예산 가드

비용 사고는 대부분 **버그로 인한 폭주**에서 납니다. 무한 루프, 재시도 폭발, 크론 중복 실행. 코드에 상한을 두세요.

```python
class BudgetExceeded(RuntimeError):
    pass

class DailyBudget:
    def __init__(self, limit_usd: float):
        self.limit_usd = limit_usd
        self.spent_usd = 0.0
        self.day = time.strftime("%Y-%m-%d")

    def add(self, usd: float) -> None:
        today = time.strftime("%Y-%m-%d")
        if today != self.day:          # 날짜가 바뀌면 리셋
            self.day, self.spent_usd = today, 0.0

        self.spent_usd += usd
        if self.spent_usd > self.limit_usd:
            # 호출을 막고 알림을 보냅니다 (Slack/메일)
            raise BudgetExceeded(
                f"일일 예산 초과: ${self.spent_usd:.2f} / ${self.limit_usd:.2f}"
            )
```

> 💡 예산 가드는 **사용자 요청 경로**에 두면 안 됩니다. 예산을 넘겼다고 서비스가 죽으면 그게 더 큰 장애입니다. 보통은 ① 경고 임계치(예: 80%)에서 알림, ② 하드 리밋은 **배치·크론 같은 비실시간 작업**에만 적용, ③ 실시간 경로는 모델 다운그레이드 정도로 대응합니다.

---

## 🧯 7. 자주 겪는 오류 다섯 가지

### ① 401 AuthenticationError — 인증 실패

**증상**: `AuthenticationError: Incorrect API key provided`

**원인과 해결**

1. `load_dotenv()`를 호출했는가? (`client` 생성보다 **먼저**)
2. 환경 변수 이름이 정확한가? (`OPENAI_API_KEY` 오타, 앞뒤 공백, 따옴표 포함)
3. 키를 폐기한 뒤 예전 키를 쓰고 있지 않은가?
4. 배포 환경(Docker, systemd)에 `.env`가 실제로 전달되는가?

> 💡 `.env`는 **현재 작업 디렉터리** 기준으로 찾습니다. systemd로 띄운 서비스는 작업 디렉터리가 `/`인 경우가 많아 `.env`를 못 찾습니다. `WorkingDirectory=`를 지정하거나 `EnvironmentFile=`로 넘기세요. ([systemd 서비스 등록 가이드](https://kig2929kig.github.io/linux/linux-systemd-service/))

### ② 429 RateLimitError — 레이트 리밋

**증상**: `RateLimitError: 429 ... rate limit ...`

**원인**: RPM/TPM 초과, 동시 요청 폭주, 조직 내 다른 서비스의 사용량.

**해결**

- `Retry-After` 헤더를 읽고 그만큼 기다립니다 (5장의 `retry_after_seconds`).
- **동시성 상한**을 두고, 처리량을 천천히 올립니다.
- 요청을 **모아서** 보냅니다 (10건을 10번 부르지 말고, 가능하면 합쳐서 1~3번).
- 429가 계속 나면 재시도 횟수를 늘리는 게 아니라 **요청량을 줄여야** 합니다. 실패한 요청도 분당 한도에 계산됩니다.

### ③ 400 — 입력이 너무 길거나 파라미터가 틀림

**증상 예시**

```
BadRequestError: 400 This model's maximum context length is N tokens.
However, your messages resulted in M tokens. (code: context_length_exceeded)
```

**해결**

- 긴 문서는 **분할 요약 → 통합**으로 처리합니다. (map-reduce 요약)
- 대화 기록은 **최근 N턴 + 요약**으로 압축합니다.
- `max_completion_tokens`와 입력 합이 컨텍스트 창을 넘지 않는지 확인합니다.
- 400 중 `unsupported_value`, `invalid schema` 계열은 **파라미터·스키마 문제**입니다. 재시도 무의미.

### ④ JSON 파싱 실패

**증상**: `json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)`

**원인 체크리스트 (위에서부터 확인)**

1. **`finish_reason == "length"`** 인가? → 잘린 것. 상한을 올리거나 입력을 줄입니다. **가장 흔합니다.**
2. 응답이 **코드 블록**으로 감싸였나? → `json_schema` 모드를 쓰면 사라집니다.
3. `message.refusal`이 있나? → 재시도 대신 사람 검토.
4. `content`가 `None`인가? → 빈 응답 처리.
5. 스키마는 맞는데 값이 이상한가? → pydantic 검증 추가.

정규식으로 코드 블록을 벗겨내는 응급처치는 **임시방편**입니다. 근본 해결은 `json_schema` + `finish_reason` 확인입니다.

### ⑤ 타임아웃과 504

**증상**: `APITimeoutError`, 또는 사용자에게 `504 Gateway Timeout`

**원인**: 응답이 길어서 게이트웨이가 먼저 포기, 또는 출력 토큰이 많아 생성 시간이 김.

**해결**

- **스트리밍으로 전환** (4장). 가장 효과가 큽니다.
- 계층별 타임아웃을 안쪽이 짧게 맞춥니다.
- `max_completion_tokens`를 줄여 응답 길이 자체를 줄입니다.
- 배치성 작업은 **비동기 큐**로 빼서 HTTP 요청 안에서 기다리지 않게 합니다.

---

## 🧰 8. 한 파일로 정리한 `llm_client.py`

지금까지의 조각을 하나로 합치면 이렇게 됩니다. 이 파일 하나만 있으면 새 프로젝트에 그대로 복사해서 쓸 수 있습니다.

```python
"""LLM 호출 공통 모듈: 재시도 · 구조화 응답 · 사용량 로깅 · 비용 추정."""
from __future__ import annotations

import json
import logging
import os
import random
import time
from functools import wraps
from pathlib import Path

from dotenv import load_dotenv
from openai import (
    APIConnectionError,
    APITimeoutError,
    InternalServerError,
    OpenAI,
    RateLimitError,
)

load_dotenv()

logger = logging.getLogger("llm")
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s %(message)s")

MODEL = os.environ["LLM_MODEL"]
FEATURE = os.environ.get("LLM_FEATURE", "default")

client = OpenAI(
    api_key=os.environ["OPENAI_API_KEY"],
    timeout=60.0,
    max_retries=0,          # 재시도는 이 모듈에서만 (중첩 방지)
)

PRICES_PATH = Path(__file__).with_name("prices.json")
PRICES = json.loads(PRICES_PATH.read_text(encoding="utf-8")) if PRICES_PATH.exists() else {}

RETRYABLE = (APIConnectionError, APITimeoutError, RateLimitError, InternalServerError)


def retry_after_seconds(err: Exception) -> float | None:
    response = getattr(err, "response", None)
    if response is None:
        return None
    try:
        return float(response.headers.get("retry-after"))
    except (AttributeError, TypeError, ValueError):
        return None


def retry_llm(max_attempts: int = 4, base_delay: float = 1.0, max_delay: float = 20.0):
    def decorator(fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return fn(*args, **kwargs)
                except RETRYABLE as err:
                    if attempt == max_attempts:
                        raise
                    delay = retry_after_seconds(err)
                    if delay is None:
                        delay = base_delay * (2 ** (attempt - 1)) * random.uniform(0.8, 1.2)
                        delay = min(delay, max_delay)
                    elif delay > max_delay:
                        raise       # 서버가 요구한 대기가 상한보다 길면 포기
                    logger.warning(
                        "재시도 %d/%d %s %.1fs", attempt, max_attempts, type(err).__name__, delay
                    )
                    time.sleep(delay)
        return wrapper
    return decorator


def _estimate_cost(model: str, prompt_tokens: int, completion_tokens: int) -> float | None:
    price = PRICES.get(model)
    if not price:
        return None         # 단가 미등록 → 로그에 null로 남겨 눈에 띄게
    return (prompt_tokens * price["input"] + completion_tokens * price["output"]) / 1_000_000


def _log(feature: str, model: str, usage, elapsed: float, ok: bool) -> None:
    prompt_tokens = getattr(usage, "prompt_tokens", 0) or 0
    completion_tokens = getattr(usage, "completion_tokens", 0) or 0
    cost = _estimate_cost(model, prompt_tokens, completion_tokens)
    logger.info(json.dumps({
        "feature": feature,
        "model": model,
        "prompt_tokens": prompt_tokens,
        "completion_tokens": completion_tokens,
        "elapsed_ms": round(elapsed * 1000),
        "cost_usd": None if cost is None else round(cost, 6),
        "ok": ok,
    }, ensure_ascii=False))


@retry_llm(max_attempts=4)
def chat(messages: list[dict], *, feature: str = FEATURE, temperature: float = 0.2,
         max_tokens: int = 800, model: str | None = None) -> str:
    model = model or MODEL
    started = time.monotonic()
    ok = False
    resp = None
    try:
        resp = client.chat.completions.create(
            model=model,
            messages=messages,
            temperature=temperature,
            max_completion_tokens=max_tokens,
        )
        choice = resp.choices[0]
        if choice.finish_reason == "length":
            raise ValueError(f"응답 잘림 (max_tokens={max_tokens})")
        if choice.message.refusal:
            raise ValueError(f"거부됨: {choice.message.refusal}")
        if not choice.message.content:
            raise ValueError("빈 응답")
        ok = True
        return choice.message.content
    finally:
        _log(feature, model, resp.usage if resp else None, time.monotonic() - started, ok)


@retry_llm(max_attempts=3)
def chat_json(messages: list[dict], schema: dict, *, name: str = "result",
              feature: str = FEATURE, max_tokens: int = 800,
              model: str | None = None) -> dict:
    model = model or MODEL
    started = time.monotonic()
    ok = False
    resp = None
    try:
        resp = client.chat.completions.create(
            model=model,
            messages=messages,
            response_format={
                "type": "json_schema",
                "json_schema": {"name": name, "strict": True, "schema": schema},
            },
            temperature=0,
            max_completion_tokens=max_tokens,
        )
        choice = resp.choices[0]
        if choice.finish_reason == "length":
            raise ValueError("응답이 잘려 JSON이 깨졌습니다. max_tokens를 늘리세요.")
        if choice.message.refusal:
            raise ValueError(f"거부됨: {choice.message.refusal}")
        if not choice.message.content:
            raise ValueError("빈 응답")
        data = json.loads(choice.message.content)     # JSONDecodeError → 재시도
        ok = True
        return data
    finally:
        _log(feature, model, resp.usage if resp else None, time.monotonic() - started, ok)
```

### 사용하는 쪽

```python
import llm_client

answer = llm_client.chat(
    [{"role": "user", "content": "systemd와 crontab의 차이를 표로 정리해줘."}],
    feature="howto_answer",
    max_tokens=1200,
)

data = llm_client.chat_json(
    [
        {"role": "system", "content": "너는 고객문의 분류기다. 추측하지 않는다."},
        {"role": "user", "content": "어제 주문한 운동화가 아직 안 왔어요. 주문번호 A1234."},
    ],
    schema=INQUIRY_SCHEMA,
    name="inquiry_classification",
    feature="inquiry_classify",
)
print(data["category"], data["priority"])
```

몇 가지 설계 의도가 숨어 있습니다.

- **`finally`에서 로그**: 실패한 호출도 기록해야 429·타임아웃 비율이 보입니다.
- **단가 미등록은 `null`**: `prices.json`에 없는 모델은 `cost_usd`가 `null`로 찍힙니다. 0원으로 조용히 계산되지 않으니 로그에서 바로 발견됩니다.
- **재시도는 함수 바깥**: `chat()` 전체를 재시도하므로 로그가 시도마다 찍힙니다.
- **`chat_json`의 `json.loads` 예외**는 `RETRYABLE`이 아니라서 재시도되지 않습니다. JSON 파싱 실패까지 재시도하고 싶다면 `ValueError`를 잡는 래퍼를 한 겹 더 두세요(3장의 `classify_with_repair` 방식).

### 테스트는 어떻게?

실제 API를 매번 호출하는 테스트는 느리고 비쌉니다. **경계를 나눠서** 테스트하세요.

| 대상 | 방법 |
|---|---|
| 스키마·검증 로직 | 실제 API 없이 고정 JSON으로 단위 테스트 |
| 재시도 로직 | `time.sleep`을 monkeypatch하고, 예외를 던지는 가짜 클라이언트로 |
| 프롬프트 품질 | 소량의 **골든 셋**(입력 20~50개)으로 정기 평가 |
| 전체 경로 | 스테이징에서 실제 호출, 야간 1회 |

```python
# 재시도 로직만 떼어 테스트하는 모양
import pytest
import llm_client

class FakeRateLimitError(Exception):
    """SDK 예외 대신 쓰는 가짜 예외 (SDK 버전이 바뀌어도 테스트가 안 깨집니다)"""
    def __init__(self):
        super().__init__("429 simulated")
        self.response = None

def test_retry_gives_up(monkeypatch):
    sleeps = []
    monkeypatch.setattr(llm_client.time, "sleep", lambda s: sleeps.append(s))
    monkeypatch.setattr(llm_client, "RETRYABLE", (FakeRateLimitError,))

    @llm_client.retry_llm(max_attempts=2, base_delay=0.1)
    def always_429():
        raise FakeRateLimitError()

    with pytest.raises(FakeRateLimitError):
        always_429()

    assert len(sleeps) == 1        # 2회 시도 = 1회 대기
```

> 💡 `RateLimitError(...)` 같은 SDK 예외의 생성자 인자는 버전에 따라 바뀝니다. 테스트에서는 위처럼 **가짜 예외 클래스**를 하나 만들어 쓰면 SDK를 올려도 테스트가 깨지지 않습니다. `RETRYABLE`은 모듈 전역이라 `monkeypatch`로 갈아끼울 수 있습니다.

---

## 📋 9. 운영 체크리스트

### 호출부

- [ ] API 키는 `.env`/환경 변수에만 있고, 저장소에 없다
- [ ] 키 누락 시 **시작 시점에** 실패한다 (`os.environ[...]`)
- [ ] 브라우저에서 직접 호출하지 않는다
- [ ] `timeout`을 명시했다 (기본 10분은 서비스에 너무 길다)
- [ ] `max_completion_tokens`(또는 `max_tokens`) 상한이 있다

### 형식

- [ ] 사람이 읽는 응답이 아니라면 `json_schema`(strict)를 쓴다
- [ ] 모든 필드가 `required`, `additionalProperties: false`
- [ ] 선택 값은 `null` 허용으로 표현했다
- [ ] `finish_reason == "length"`와 `refusal`을 처리했다
- [ ] 스키마 밖의 업무 규칙은 코드에서 검증한다 (pydantic)

### 속도

- [ ] 긴 응답은 스트리밍을 쓴다
- [ ] 프록시 버퍼링을 껐다 (`proxy_buffering off`, `X-Accel-Buffering: no`)
- [ ] 청크를 합치기 전에는 가공하지 않는다

### 장애

- [ ] 400·401·404·422는 재시도하지 않는다
- [ ] 429·5xx·타임아웃만 백오프 재시도한다
- [ ] `Retry-After`를 존중한다
- [ ] 지터와 `max_delay` 상한이 있다
- [ ] SDK 자동 재시도와 내 루프가 **중첩되지 않는다**
- [ ] 재시도 전체 데드라인이 있다
- [ ] 스트리밍 중 오류는 자동 재시도하지 않는다
- [ ] 부작용(메일·결제·DB 쓰기)은 재시도 밖에서 한 번만

### 비용·관측

- [ ] 모든 호출에 `feature` 태그를 붙여 로그를 남긴다
- [ ] 토큰·지연·비용·성공 여부를 기록한다
- [ ] 단가표는 파일로 분리했고, 미등록 모델을 조용히 0원 처리하지 않는다
- [ ] 일일 예산 경고가 있다
- [ ] 429 발생률과 평균 지연을 대시보드에서 본다

---

## 📝 10. 마치며

정리하겠습니다.

- **형식**은 프롬프트 부탁이 아니라 **스키마**로 고정합니다. `json_schema` + strict, 모든 필드 `required`, `additionalProperties: false`. 그리고 `finish_reason`과 `refusal`을 반드시 확인하세요. JSON 파싱 오류의 절반은 잘린 응답입니다.
- **속도**는 스트리밍이 답입니다. 체감 지연이 줄고, 게이트웨이 타임아웃도 피합니다. 대신 **프록시 버퍼링을 꺼야** 실제로 흐릅니다.
- **장애**는 "다시 하면 되는 오류"와 "고쳐야 하는 오류"를 나누는 것에서 시작합니다. 429·5xx·타임아웃만, `Retry-After`를 존중하며, 지터와 상한을 두고 재시도합니다. SDK 자동 재시도와 내 루프가 곱해지지 않게 `max_retries=0`으로 한쪽을 끄세요.
- **타임아웃은 계층**입니다. SDK < 앱 워커 < 프록시 순으로 짧게 잡고, 재시도 전체에 데드라인을 둡니다.
- **비용**은 `feature` 태그가 붙은 로그에서 시작합니다. 상한(`max_completion_tokens`), 프롬프트 캐시, 모델 라우팅, 결과 캐싱 순으로 줄이세요. 단가는 코드에 박지 말고 파일로 빼세요.
- **부작용은 재시도 밖에서.** 메일·결제·DB 쓰기는 LLM 호출이 끝난 뒤 한 번만.

LLM 연동은 결국 **평범한 외부 API 연동**입니다. 다만 응답이 확률적이고, 비용이 요청마다 다르고, 지연이 크다는 세 가지 성질이 있어서, 그 셋을 다루는 코드가 필요할 뿐입니다. 이 구조를 한 번 잡아 두면 모델을 바꾸든 제공사를 바꾸든 애플리케이션 코드는 거의 그대로 갑니다.

함께 보면 좋은 글입니다. 파이썬으로 업무 자동화를 넓히고 싶다면 [openpyxl로 엑셀 보고서 자동화하기](https://kig2929kig.github.io/python/python-excel-automation/), 만든 서비스를 24시간 돌리고 싶다면 [systemd로 무중단 서비스 등록하기](https://kig2929kig.github.io/linux/linux-systemd-service/), 앞단에 프록시와 HTTPS를 세우려면 [Nginx 리버스 프록시와 HTTPS 가이드](https://kig2929kig.github.io/network/nginx-reverse-proxy-https-certbot-guide/)를 읽어 보세요.

다음 글에서는 이 구조 위에 **프롬프트를 코드처럼 관리하는 법**(버전 관리, 골든 셋 평가, A/B 비교)을 다뤄보겠습니다. 오늘도 즐거운 코딩 하세요! 🤖
