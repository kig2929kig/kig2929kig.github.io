---
layout: single
title: "FastAPI REST API 만들기 예제"
excerpt: "FastAPI로 REST API를 만드는 설치부터 CRUD, 자동 문서, pytest 테스트까지 예제 코드로 정리했습니다."
classes: wide
toc: true
categories: [Python]
tags: [파이썬, 파이썬 프로젝트, 개발 환경]
date: 2026-12-09 09:15:00 +0900
---

> **한눈에 보기**
> 1. `pip install "fastapi[standard]"` 설치 후 `fastapi dev main.py` 실행 — 서버와 문서(`/docs`)가 한 번에 뜹니다.
> 2. 함수 인자에 타입만 적으면 쿼리·경로·본문 검증과 OpenAPI 문서가 자동으로 만들어집니다.
> 3. 아래 CRUD 예제와 pytest 테스트는 복사해서 그대로 실행해도 동작합니다(FastAPI 0.165.2, Python 3.12에서 확인).

안녕하세요! 오늘은 파이썬으로 API 서버를 만들 때 요즘 가장 먼저 손이 가는 프레임워크, **FastAPI**를 다뤄 보겠습니다.

"Flask로도 되는데 왜 FastAPI를 쓰나요?"라는 질문을 자주 받습니다. 답은 한 줄로 정리됩니다. **FastAPI는 함수의 타입 힌트를 읽어서 검증 규칙과 API 문서를 대신 만들어 줍니다.** 검증 코드를 따로 쓰지 않아도 되고, 문서를 손으로 관리하지 않아도 됩니다.

| 내가 쓰는 것 | 프레임워크가 만들어 주는 것 |
|---|---|
| `def get_todo(todo_id: int)` | 경로 변수를 정수로 변환, 실패 시 422 응답 |
| `def list_todos(done: bool = False)` | 쿼리 문자열 파싱, `true/1/yes/on` 을 논리값으로 변환 |
| `class Todo(BaseModel)` | 요청 본문 검증, 필드 설명이 포함된 JSON 스키마 |
| 위 두 개를 합친 함수 | `/docs` 화면, `/openapi.json` 명세, 클라이언트 코드 생성 재료 |

이 글은 **설치 → 첫 서버 → 파라미터 → Pydantic 모델 → CRUD 전체 코드 → 자동 문서 다듬기 → pytest 테스트 → 자주 겪는 오류** 순서로 진행합니다. 중간에 나오는 코드는 전부 실제로 실행해 확인한 것이고, 오류 메시지도 실제 출력을 그대로 옮겼습니다.

---

## 🧭 1. FastAPI는 무엇 위에 서 있나

FastAPI는 두 라이브러리 위에 올라가 있습니다.

- **Starlette** — 웹(라우팅, 요청·응답, ASGI) 담당
- **Pydantic** — 데이터 검증과 직렬화 담당

그래서 FastAPI를 이해한다는 건 사실 이 두 가지를 이해하는 것과 비슷합니다. 라우팅은 Starlette 방식이고, 검증은 Pydantic 모델 방식입니다.

몇 가지 사실만 먼저 짚고 가겠습니다.

- **Python 3.11 이상**이 필요합니다(PyPI 메타데이터 기준, `fastapi` 0.165.2).
- **ASGI** 프레임워크입니다. `async def`로 만든 엔드포인트는 이벤트 루프에서, `def`로 만든 엔드포인트는 스레드풀에서 실행됩니다. 둘 다 지원하니 "비동기로 다 짜야 한다"는 부담은 없습니다.
- 실행 서버로 **Uvicorn**을 씁니다. `fastapi[standard]`로 설치하면 Uvicorn과 CLI까지 함께 들어옵니다.
- 자동 문서는 **Swagger UI(`/docs`)**, **ReDoc(`/redoc`)**, 그리고 원본 명세 **`/openapi.json`** 세 가지로 제공됩니다.

> 💡 참고: 이 글의 예제는 FastAPI **0.165.2**(2026-12-05 배포), Pydantic **2.14**, Python **3.12**에서 실행해 확인했습니다. 버전이 크게 다르면 `pip show fastapi`로 확인하고 공식 문서의 해당 버전을 함께 보세요.

---

## 🛠️ 2. 설치: 가상환경부터

프로젝트 폴더를 하나 만들고 가상환경을 켭니다. 가상환경 개념이 낯설다면 [모듈, 패키지, 가상환경 정리 글](/python/python-grammar-07-modules-packages-venv/)을 먼저 보면 좋습니다.

```bash
python -V                    # 3.11 이상인지 확인
mkdir todo-api && cd todo-api
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install "fastapi[standard]"
```

`fastapi`가 아니라 **`"fastapi[standard]"`** 인 점이 중요합니다. 따옴표도 꼭 붙이세요. zsh 같은 셸에서는 대괄호를 파일 패턴으로 해석해서 `no matches found` 오류가 납니다.

`standard` 묶음에는 다음이 함께 들어옵니다.

- `uvicorn[standard]` — 실제로 요청을 받는 ASGI 서버
- `fastapi-cli` — `fastapi` 명령(`fastapi dev`, `fastapi run`)
- `httpx` — 테스트용 `TestClient`가 쓰는 HTTP 클라이언트
- `jinja2`, `python-multipart`, `email-validator` — 템플릿·폼·이메일 검증용

즉 `standard`로 설치하면 **서버 실행과 테스트 준비가 끝난 상태**가 됩니다. `pip install fastapi`만 하면 서버도 CLI도 없어서 직접 `uvicorn`을 설치해야 합니다.

`uv`를 쓴다면 같은 일을 이렇게 합니다.

```bash
uv init todo-api && cd todo-api
uv add "fastapi[standard]"
uv run fastapi dev main.py
```

설치 확인은 다음 두 줄이면 충분합니다.

```bash
pip show fastapi | head -3
python -c "import fastapi, pydantic; print(fastapi.__version__, pydantic.VERSION)"
```

---

## 🚀 3. 첫 서버: 10줄이면 뜹니다

`main.py` 파일을 만듭니다.

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def read_root():
    return {"message": "안녕하세요, FastAPI!"}
```

실행은 명령 한 줄입니다.

```bash
fastapi dev main.py
```

그러면 이런 안내가 나옵니다.

```text
 ╭──────── FastAPI CLI - Development mode ────────╮
 │  Serving at: http://127.0.0.1:8000             │
 │  API docs:   http://127.0.0.1:8000/docs        │
 │  Running in development mode, for production:  │
 │  fastapi run                                   │
 ╰────────────────────────────────────────────────╯
INFO:     Uvicorn running on http://127.0.0.1:8000
```

브라우저에서 `http://127.0.0.1:8000/docs`를 열어 보세요. 방금 만든 `GET /` 가 목록에 있고, **Try it out** 버튼을 누르면 화면에서 바로 요청을 보낼 수 있습니다. 코드로 문서를 만든 적이 없는데 문서가 이미 있다는 게 FastAPI의 첫인상입니다.

### `fastapi dev`와 `fastapi run`의 차이

| | `fastapi dev main.py` | `fastapi run main.py` |
|---|---|---|
| 기본 주소 | `127.0.0.1` (내 PC만) | `0.0.0.0` (외부 접속 허용) |
| 코드 변경 감지 | 켜짐(자동 리로드) | 꺼짐 |
| 용도 | 개발 | 서버 배포 |

`--reload`(자동 리로드)는 파일을 감시하고 프로세스를 다시 띄우기 때문에 자원을 많이 쓰고 불안정할 수 있습니다. 개발할 때만 쓰고, 운영에서는 `fastapi run`을 쓰세요. 이건 공식 문서도 명시하는 주의 사항입니다.

---

## 🔎 4. 파라미터: 선언만 하면 검증된다

쿼리 파라미터와 경로 파라미터를 한 번에 봅니다.

```python
from typing import Annotated

from fastapi import FastAPI, Query

app = FastAPI()


@app.get("/search")
def search(
    q: Annotated[str, Query(min_length=2, max_length=30, description="검색어")],
    page: Annotated[int, Query(ge=1, le=100)] = 1,
):
    return {"q": q, "page": page}
```

이 20줄이 해 주는 일은 생각보다 많습니다.

- `q`와 `page`를 쿼리 문자열에서 찾아 파싱합니다.
- `page`는 정수로 변환하고, 1~100 범위를 검사합니다.
- `q`는 **필수**입니다. 기본값을 주지 않았기 때문입니다.
- `description`은 그대로 `/docs` 화면의 설명으로 표시됩니다.
- 검증에 실패하면 **422 Unprocessable Entity**와 함께 어디가 왜 틀렸는지 알려 줍니다.

실제 응답을 확인해 봅시다.

```bash
curl -s "http://127.0.0.1:8000/search?q=fastapi&page=2"
# {"q":"fastapi","page":2}

curl -s "http://127.0.0.1:8000/search?q=a"
# 422
# {"detail":[{"type":"string_too_short","loc":["query","q"],
#   "msg":"String should have at least 2 characters","input":"a",
#   "ctx":{"min_length":2}}]}
```

`loc`가 `["query", "q"]`이므로 "쿼리 문자열의 `q`"가 문제라는 걸 바로 알 수 있습니다. 이 구조를 읽는 법을 익혀 두면 422를 만났을 때 로그를 뒤질 일이 줄어듭니다.

### 논리값은 알아서 변환됩니다

`bool` 타입을 선언하면 다음 문자열을 모두 논리값으로 받아 줍니다(실행 확인).

```python
@app.get("/flag")
def flag(done: bool | None = None):
    return {"done": done}
```

| 보낸 값 | 결과 |
|---|---|
| `true`, `1`, `yes`, `on` | `true` |
| `false`, `0`, `no`, `off` | `false` |
| `maybe` | 422 |

경로 파라미터도 같은 원리입니다. `@app.get("/todos/{todo_id}")`에 `todo_id: int`를 선언하면 `/todos/abc`는 422가 되고, `/todos/3`은 `todo_id=3`(정수)으로 들어옵니다.

---

## 🧱 5. Pydantic 모델로 요청 본문 검증하기

POST 요청의 JSON 본문은 `BaseModel`을 상속한 클래스로 정의합니다. 검증 규칙은 `Field`로 붙입니다.

```python
from pydantic import BaseModel, Field


class TodoBase(BaseModel):
    title: str = Field(min_length=1, max_length=100, description="할 일 내용")
    done: bool = False


class TodoCreate(TodoBase):
    """새로 만들 때 받는 본문 (id는 서버가 붙입니다)"""


class TodoUpdate(BaseModel):
    title: str | None = Field(default=None, min_length=1, max_length=100)
    done: bool | None = None


class Todo(TodoBase):
    """응답으로 내보낼 때 쓰는 모델 (id 포함)"""

    id: int
```

모델을 세 개로 나눈 이유가 있습니다.

- **`TodoCreate`** — 클라이언트가 `id`를 보내면 무시하거나 오류로 처리해야 하므로 `id`가 없습니다.
- **`TodoUpdate`** — PATCH용이라 모든 필드가 `None` 기본값입니다. 수정할 필드만 보내면 됩니다.
- **`Todo`** — 응답 전용. `id`가 필수입니다.

이렇게 나눠 두면 "입력 모델"과 "출력 모델"이 섞이지 않습니다. 실무에서 자주 하는 실수 중 하나가 하나의 모델을 입력·출력에 같이 쓰는 것인데, 그러면 클라이언트가 `id`를 조작할 수 있는 구멍이 생깁니다.

### `response_model`이 내부 필드를 걸러 줍니다

응답에 `response_model`을 지정하면 **선언한 필드만 나갑니다.** 실제로 확인한 예입니다.

```python
class Item(BaseModel):
    name: str


@app.get("/items/{item_id}", response_model=Item)
def read_item(item_id: int):
    return {"name": "pen", "secret_note": "내부 값"}   # secret_note는 응답에서 사라짐
```

```text
GET /items/1  →  {"name":"pen"}
```

DB 내부 컬럼이나 비밀번호 해시가 실수로 응답에 섞여 나가는 사고를 막아 주는 안전장치입니다. 타입 힌트로 반환형을 적는 것(`-> Item`)도 같은 효과를 냅니다.

---

## 🗂️ 6. CRUD 예제 전체 코드

이제 할 일 관리 API를 만듭니다. DB는 쓰지 않고 파이썬 딕셔너리에 담습니다. **DB를 붙이는 부분만 바꾸면 그대로 실전 코드가 됩니다.**

```python
# main.py
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException, Query, status
from pydantic import BaseModel, Field

app = FastAPI(
    title="할 일 관리 API",
    version="1.0.0",
    description="FastAPI 입문 예제로 만든 미니 할 일 API",
)


class TodoBase(BaseModel):
    title: str = Field(min_length=1, max_length=100, description="할 일 내용")
    done: bool = False


class TodoCreate(TodoBase):
    pass


class TodoUpdate(BaseModel):
    title: str | None = Field(default=None, min_length=1, max_length=100)
    done: bool | None = None


class Todo(TodoBase):
    id: int


_db: dict[int, Todo] = {}
_next_id = 1


def get_db() -> dict[int, Todo]:
    """지금은 메모리, 나중에 세션으로 바꿀 자리"""
    return _db


@app.get("/todos", response_model=list[Todo], tags=["todos"])
def list_todos(
    db: Annotated[dict[int, Todo], Depends(get_db)],
    done: Annotated[bool | None, Query(description="완료 여부로 거르기")] = None,
):
    items = list(db.values())
    if done is not None:
        items = [t for t in items if t.done == done]
    return items


@app.get("/todos/{todo_id}", response_model=Todo, tags=["todos"])
def get_todo(todo_id: int, db: Annotated[dict[int, Todo], Depends(get_db)]):
    todo = db.get(todo_id)
    if todo is None:
        raise HTTPException(status_code=404, detail=f"id {todo_id}인 할 일이 없습니다")
    return todo


@app.post(
    "/todos",
    response_model=Todo,
    status_code=status.HTTP_201_CREATED,
    tags=["todos"],
)
def create_todo(payload: TodoCreate, db: Annotated[dict[int, Todo], Depends(get_db)]):
    global _next_id
    todo = Todo(id=_next_id, **payload.model_dump())
    db[todo.id] = todo
    _next_id += 1
    return todo


@app.patch("/todos/{todo_id}", response_model=Todo, tags=["todos"])
def update_todo(
    todo_id: int,
    payload: TodoUpdate,
    db: Annotated[dict[int, Todo], Depends(get_db)],
):
    todo = db.get(todo_id)
    if todo is None:
        raise HTTPException(status_code=404, detail=f"id {todo_id}인 할 일이 없습니다")

    # 기존 값 위에 "보낸 필드만" 덮어쓰기
    merged = todo.model_dump() | payload.model_dump(exclude_unset=True)
    updated = Todo(**merged)
    db[todo_id] = updated
    return updated


@app.delete("/todos/{todo_id}", status_code=status.HTTP_204_NO_CONTENT, tags=["todos"])
def delete_todo(todo_id: int, db: Annotated[dict[int, Todo], Depends(get_db)]):
    if db.pop(todo_id, None) is None:
        raise HTTPException(status_code=404, detail=f"id {todo_id}인 할 일이 없습니다")
```

코드에서 눈여겨볼 부분만 짚겠습니다.

**`Annotated[..., Depends(get_db)]`** — 의존성 주입입니다. 나중에 `get_db`를 DB 세션으로 바꾸면 이 함수를 쓰는 엔드포인트는 그대로 둔 채 교체할 수 있습니다. 테스트에서 가짜 DB를 넣기도 쉬워집니다.

**`status_code=status.HTTP_201_CREATED`** — 생성은 201, 삭제는 204. 상태 코드를 문자열 `"201"`이 아니라 상수로 쓰면 오타를 줄일 수 있습니다.

**`model_dump(exclude_unset=True)`** — PATCH의 핵심입니다. 요청에 **실제로 들어온 필드만** 꺼냅니다. `exclude_unset`을 빼면 보내지 않은 `done`이 `None`으로 채워져서 기존 값까지 지워집니다.

**`db.pop(todo_id, None)`** — 없는 id를 지우려 하면 404를 냅니다. 삭제 성공은 본문 없는 204입니다.

### curl로 확인하기

서버를 띄운 뒤 순서대로 보내 봅니다.

```bash
# 1) 생성
curl -s -X POST http://127.0.0.1:8000/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"우유 사기"}'
# {"title":"우유 사기","done":false,"id":1}

# 2) 목록 (미완료만)
curl -s "http://127.0.0.1:8000/todos?done=false"

# 3) 일부만 수정
curl -s -X PATCH http://127.0.0.1:8000/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"done":true}'
# {"title":"우유 사기","done":true,"id":1}

# 4) 삭제 (204, 본문 없음)
curl -s -o /dev/null -w "%{http_code}\n" -X DELETE http://127.0.0.1:8000/todos/1

# 5) 없는 id
curl -s http://127.0.0.1:8000/todos/999
# {"detail":"id 999인 할 일이 없습니다"}
```

`/docs` 화면에서 같은 요청을 버튼으로 실행할 수도 있습니다. 각 엔드포인트를 펼치면 요청 본문 예시와 응답 스키마가 함께 보입니다.

---

## 📚 7. 자동 문서를 내 서비스답게 다듬기

기본 문서도 충분히 쓸 만하지만, 두세 가지만 손보면 훨씬 읽기 좋아집니다.

```python
app = FastAPI(
    title="할 일 관리 API",
    version="1.0.0",
    description="FastAPI 입문 예제로 만든 미니 할 일 API",
)


@app.get("/todos", summary="할 일 목록", response_description="할 일 배열")
def list_todos(...):
    ...
```

- **`title`, `version`, `description`** — 문서 상단에 표시됩니다. `/openapi.json`의 `info`에도 그대로 들어갑니다.
- **`tags=["todos"]`** — 엔드포인트를 그룹으로 묶습니다. 엔드포인트가 10개를 넘으면 필수입니다.
- **`summary`, `response_description`** — 목록에서 보이는 한 줄 설명과 응답 설명입니다.

앞의 예제에서 `/openapi.json`의 `info`는 이렇게 나옵니다(실제 출력).

```json
{"title": "할 일 관리 API", "description": "FastAPI 입문 예제로 만든 미니 할 일 API", "version": "1.0.0"}
```

여기서 중요한 사실 하나. **이 명세 파일이 곧 계약서**입니다. 프런트엔드 개발자에게 `/openapi.json` 주소만 주면 타입이 붙은 클라이언트 코드를 뽑을 수 있고, API가 바뀌면 명세도 자동으로 바뀝니다. 문서와 코드가 어긋나는 문제가 구조적으로 줄어듭니다.

---

## 🧪 8. pytest로 테스트하기

`standard` 설치에 `httpx`가 포함되어 있으니 `TestClient`를 바로 쓸 수 있습니다. pytest는 따로 설치합니다.

```bash
pip install pytest
```

```python
# test_main.py
from fastapi.testclient import TestClient

from main import _db, app

client = TestClient(app)


def reset_db():
    _db.clear()


def test_create_todo():
    reset_db()
    res = client.post("/todos", json={"title": "우유 사기"})
    assert res.status_code == 201
    body = res.json()
    assert body["title"] == "우유 사기"
    assert body["done"] is False
    assert "id" in body


def test_validation_error():
    reset_db()
    res = client.post("/todos", json={"title": ""})
    assert res.status_code == 422


def test_patch_partial():
    reset_db()
    created = client.post("/todos", json={"title": "청소"}).json()
    res = client.patch(f"/todos/{created['id']}", json={"done": True})
    assert res.status_code == 200
    assert res.json()["done"] is True
    assert res.json()["title"] == "청소"      # 건드리지 않은 필드는 그대로


def test_not_found_and_delete():
    reset_db()
    assert client.get("/todos/99999").status_code == 404
    created = client.post("/todos", json={"title": "지우기"}).json()
    assert client.delete(f"/todos/{created['id']}").status_code == 204
    assert client.get(f"/todos/{created['id']}").status_code == 404
```

실행 결과는 이렇습니다(실제 출력).

```text
$ pytest -q
test_main.py ....                                                        [100%]

============================== 4 passed in 1.19s ===============================
```

테스트 함수는 **`async def`가 아니라 그냥 `def`** 이고, `client.get(...)`도 `await` 없이 씁니다. 이 덕분에 pytest의 기본 기능을 그대로 쓸 수 있습니다. 서버를 실제로 띄우지 않아도 되니 CI에서도 빠릅니다.

> 💡 `pip install fastapi`(standard 없이)로 설치했다면 `TestClient`가 `httpx`를 찾지 못해 실패합니다. 이때는 `pip install httpx` 한 줄을 추가하세요.

---

## ⚠️ 9. 자주 겪는 오류와 해결

### ① `Could not import module "main"`

```text
ERROR:    Error loading ASGI app. Could not import module "main".
```

실제로 나오는 메시지입니다. 원인은 세 가지 중 하나입니다.

- `main.py`가 **현재 작업 디렉터리에 없다** → 프로젝트 폴더로 이동한 뒤 실행
- 파일 이름이 `app.py`인데 `main`을 찾고 있다 → `fastapi dev app.py`처럼 경로를 지정
- `app` 객체 이름이 다르다 → `fastapi dev main.py --app my_app` 또는 `pyproject.toml`에 `[tool.fastapi] entrypoint = "main:app"` 설정

### ② 307 리다이렉트: 슬래시 하나 때문에

`@app.get("/todos")`로 정의했는데 클라이언트가 `/todos/`로 요청하면, FastAPI는 404가 아니라 **307**로 `/todos`에 다시 보냅니다(실행 확인).

```text
GET /todos/  →  307, Location: http://127.0.0.1:8000/todos
```

브라우저와 대부분의 HTTP 클라이언트는 자동으로 따라가므로 평소엔 문제가 없습니다. 하지만 리다이렉트를 따라가지 않는 클라이언트, 또는 CORS 사전 요청(preflight)이 얽히면 원인을 찾기 어려운 실패가 됩니다. **경로 끝 슬래시는 한 가지로 통일**하세요. 컬렉션은 `/todos`, 단일 항목은 `/todos/{id}`처럼 규칙을 정하면 헷갈리지 않습니다.

### ③ 422가 뜨는데 이유를 모르겠다

`detail` 배열의 `loc`를 읽으면 됩니다.

| `loc` | 뜻 |
|---|---|
| `["body", "title"]` | JSON 본문의 `title` |
| `["query", "q"]` | 쿼리 문자열 `q` |
| `["path", "todo_id"]` | 경로 변수 |
| `["header", "x-token"]` | 헤더 |

`type`은 `string_too_short`, `int_parsing`, `missing` 같은 값으로 이유를 알려 줍니다. 프런트엔드에서 이 구조를 그대로 사용자 메시지로 바꿔 쓰기도 합니다.

### ④ 브라우저에서만 `CORS policy` 오류

서버는 200을 주는데 브라우저 콘솔에 CORS 오류가 뜨는 경우입니다. 프런트엔드가 다른 포트(예: `localhost:3000`)에서 돌고 있다면 미들웨어를 추가합니다.

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],   # 실제 프런트 주소
    allow_methods=["*"],
    allow_headers=["*"],
)
```

`allow_origins=["*"]`와 `allow_credentials=True`를 함께 쓰면 브라우저가 막습니다. 쿠키·인증 헤더를 쓴다면 출처를 구체적으로 나열하세요.

### ⑤ 포트가 이미 사용 중

```text
OSError: [Errno 98] Address already in use
```

앞에서 띄운 서버가 살아 있거나 다른 프로그램이 8000번을 쓰고 있습니다. 확인과 회피는 이렇게 합니다.

```bash
ss -ltnp | grep 8000          # 누가 쓰는지 확인
fastapi dev main.py --port 8001
```

`ss` 사용법은 [ss로 포트 점검하기](/linux/linux-20-ss-port-check/)에 정리해 두었습니다.

### ⑥ `async def` 안에서 막히는 코드

`async def` 엔드포인트 안에서 `requests.get()`이나 무거운 파일 읽기처럼 **동기 블로킹 호출**을 하면 이벤트 루프가 멈춰서 동시 요청이 전부 느려집니다. 선택지는 세 가지입니다.

1. 엔드포인트를 `def`로 바꾼다 → 스레드풀에서 실행되어 이벤트 루프를 막지 않습니다.
2. `await run_in_threadpool(func, ...)`로 블로킹 함수만 스레드로 넘긴다.
3. 비동기 클라이언트(`httpx.AsyncClient`)로 바꾼다.

급할 때는 1번이 가장 간단하고 안전합니다. "비동기가 항상 빠르다"가 아니라, **기다리는 일이 많으면 비동기, 계산이 무거우면 스레드나 프로세스**가 맞습니다.

---

## 🚢 10. 운영으로 넘어가기

개발이 끝나면 `fastapi run`으로 실행합니다.

```bash
fastapi run main.py --port 8000 --workers 4
```

- `fastapi run`은 기본이 **`0.0.0.0`**, 자동 리로드 꺼짐입니다.
- `--workers`로 프로세스를 여러 개 띄울 수 있습니다. `--reload`와는 함께 쓸 수 없습니다.
- `--proxy-headers`가 기본으로 켜져 있어, Nginx 같은 프록시 뒤에서도 클라이언트 IP와 프로토콜을 올바르게 인식합니다.

서버가 재부팅돼도 살아 있게 하려면 systemd에 등록합니다. 유닛 파일 작성법은 [파이썬 서버를 systemd 서비스로 등록하기](/linux/linux-systemd-service/)에, HTTPS까지 붙이는 방법은 [Nginx 리버스 프록시와 Let's Encrypt](/network/nginx-reverse-proxy-https-certbot-guide/)에 정리해 두었습니다. 핵심만 옮기면 이렇습니다.

```ini
[Unit]
Description=Todo API (FastAPI)
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/srv/todo-api
ExecStart=/srv/todo-api/.venv/bin/fastapi run main.py --port 8000
Restart=always

[Install]
WantedBy=multi-user.target
```

`ExecStart`에 가상환경 안의 `fastapi` 실행 파일 경로를 **절대 경로로** 적는 것이 포인트입니다. systemd는 셸의 활성화 상태를 물려받지 않기 때문입니다.

---

## ✅ 마무리: 오늘 만든 것 정리

- `pip install "fastapi[standard]"` → `fastapi dev main.py`로 개발 서버와 `/docs` 확보
- 타입 힌트만으로 경로·쿼리·본문 검증, 실패 시 422와 `loc` 정보
- Pydantic 모델을 입력용(`TodoCreate`)·수정용(`TodoUpdate`)·출력용(`Todo`)으로 분리
- `response_model`로 내부 필드 유출 차단, `exclude_unset=True`로 PATCH 안전하게
- 201/204/404 상태 코드를 상수로 명시
- `TestClient` + pytest로 서버 없이 검증 (4 passed 확인)
- 307·422·CORS·포트 충돌·이벤트 루프 블로킹 다섯 가지 단골 오류의 원인과 처방
- `fastapi run --workers` + systemd로 운영 배포

다음 단계로 자연스러운 것은 **실제 DB 붙이기**입니다. `get_db` 함수 하나만 SQLAlchemy 세션으로 바꾸면 나머지 엔드포인트는 손대지 않아도 됩니다. 그게 처음부터 `Depends`로 DB를 주입해 둔 이유입니다.

API 서버는 한 번 만들면 계속 고치게 되는 코드입니다. 검증과 문서를 프레임워크에 맡겨 두면, 정작 손이 필요한 비즈니스 로직에 시간을 쓸 수 있습니다. 오늘 예제를 조금씩 늘려 가며 자기 서비스의 첫 엔드포인트로 바꿔 보세요.

막히는 부분이 있다면 각 단계의 요청과 응답을 하나씩 다시 확인해 보시면 대부분 해결됩니다. 읽어 주셔서 감사합니다!
