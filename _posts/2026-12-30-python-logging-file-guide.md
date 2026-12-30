---
layout: single
title: "파이썬 logging 로그파일 사용법"
excerpt: "파이썬 logging으로 로그 파일을 남기는 basicConfig·포맷·RotatingFileHandler 설정과 중복 출력 해결법을 정리했습니다."
classes: wide
toc: true
date: 2026-12-30 09:13:11 +0900
categories: [Python]
tags: [파이썬, 파이썬 문법, 개발 환경, 트러블슈팅]
---

> **한눈에 보기**
> 1. 가장 빠른 설정: `logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s: %(message)s")` — 기본 레벨은 WARNING이라 INFO는 이 설정을 넣어야 보입니다.
> 2. 파일로 남기기: `logging.FileHandler("app.log", encoding="utf-8")`를 로거에 붙이고, 크기별 회전은 `RotatingFileHandler(maxBytes=1048576, backupCount=3)`, 날짜별 회전은 `TimedRotatingFileHandler(when="midnight")`를 씁니다.
> 3. 로거는 모듈마다 `logger = logging.getLogger(__name__)`로 만들고, 앱 전체 설정(핸들러·포맷·레벨)은 `dictConfig`로 한 곳에서 합니다.
> 4. 같은 줄이 두 번 찍히거나 아무것도 안 보이면 `logger.propagate`·중복 핸들러·레벨(로거와 핸들러 둘 다)을 확인합니다.

```text
logging의 기본 흐름

  logger = logging.getLogger("shop.orders")    ① 로거: 이름과 레벨을 가진다
        │  logger.info("주문 저장")              로거의 유효 레벨 미달이면 여기서 끝
        ▼
  Logger (레벨 통과) ──▶ Filter                ② 필터: 레코드를 통과·차단하고 필드를 더한다
        │
        ▼
  Handler (레벨 통과) ──▶ Formatter            ③ 핸들러(어디로), ④ 포매터(어떤 모양으로)
        │
        ├─ StreamHandler          → 터미널(stderr가 기본, sys.stdout 지정 가능)
        ├─ FileHandler            → app.log에 이어 쓰기(append)
        ├─ RotatingFileHandler    → 크기가 차면 app.log → app.log.1 → app.log.2
        └─ TimedRotatingFileHandler → 자정이 지나면 app.log.2026-12-29로 이름을 바꿈
```

안녕하세요! 오늘은 파이썬 표준 라이브러리 `logging`으로 **로그를 파일에 남기고, 포맷을 맞추고, 크기·날짜별로 파일을 회전**하는 방법을 정리해 보겠습니다.

처음에는 `print()`로 충분해 보이지만, 프로그램이 조금만 커지면 곧 막힙니다. 운영에서는 DEBUG를 끄고 INFO만 보고 싶은데 `print()`는 코드를 지워야 하고, 오류가 났을 때는 시각과 어느 모듈에서 났는지가 없으며, 하루 종일 돌리면 `app.log`는 몇 GB가 되어 디스크를 채웁니다. `logging`은 이 네 가지를 **레벨 · 핸들러 · 포매터 · 로테이션**으로 해결합니다.

다만 `logging`은 설정이 두 겹(로거 레벨과 핸들러 레벨)이고, `basicConfig()`는 한 번만 먹으며, 상위 로거로 전파(propagate)되면서 같은 줄이 두 번 찍히는 등 처음에 헷갈리는 지점이 많습니다. 이 글은 그 함정들을 실제로 재현해 보면서 하나씩 정리합니다.

이 글의 모든 코드와 출력은 **파이썬 3.12.16, 리눅스(C.UTF-8, Asia/Seoul)** 환경에서 빈 폴더를 만들어 실제로 실행한 결과를 그대로 옮겼습니다. 예제 데이터는 가상의 쇼핑몰 주문(`ORD-1001` 등)이고 개인정보나 실제 키는 쓰지 않았습니다. 파일 입출력과 예외 기초는 [파이썬 문법 #08 파일 입출력](/python/python-grammar-08-files-exceptions/), 모듈과 패키지는 [파이썬 문법 #07 모듈과 패키지](/python/python-grammar-07-modules-packages-venv/) 편을 먼저 보시면 좋습니다.

## 이 글의 실습 환경

```bash
python3 --version
```

```text
Python 3.12.16
```

| 항목 | 버전·비고 |
|---|---|
| 파이썬 | 3.12.16 |
| `logging`·`logging.handlers`·`logging.config` | 표준 라이브러리(설치 불필요) |
| 운영체제 | 리눅스 |
| 로케일·시간대 | `C.UTF-8`, `Asia/Seoul` |

`logging`은 표준 라이브러리라서 `pip install`이 필요 없습니다. 3.12 기준으로 확인했고, 그 밖의 버전에서 다르게 동작하는 부분은 해당 위치에 따로 적었습니다.

## 1. print 대신 logging을 쓰는 이유

| 항목 | `print()` | `logging` |
|---|---|---|
| 출력 대상 | 표준 출력(stdout) 하나 | 핸들러로 터미널·파일·여러 대상에 동시에 |
| 레벨 | 없음(직접 `if`로 거름) | DEBUG·INFO·WARNING·ERROR·CRITICAL 5단계 |
| 켜고 끄기 | 코드를 고쳐야 함 | `setLevel()` 설정만 바꿈 |
| 시각·출처 | 직접 찍어야 함 | `%(asctime)s`·`%(name)s`·`%(lineno)d` 자동 |
| 파일 회전 | 직접 구현 | `RotatingFileHandler`·`TimedRotatingFileHandler` |
| 예외 기록 | traceback을 직접 포맷 | `logger.exception()`이 traceback까지 남김 |
| 성능 | 항상 문자열을 만듦 | 레벨에 걸러지면 `%s` 포매팅도 안 함 |

짧은 디버깅은 `print()`가 빠릅니다. 그러나 "운영에서만 INFO, 개발에서는 DEBUG", "터미널에는 요약, 파일에는 전부", "자정마다 새 파일" 같은 요구가 하나라도 생기면 `logging`으로 넘어가는 편이 결과적으로 코드가 짧아집니다.

## 2. logging의 네 가지 부품

| 부품 | 클래스 | 하는 일 | 주로 만지는 것 |
|---|---|---|---|
| 로거 | `logging.Logger` | 이름과 레벨을 가지고 레코드를 만듦 | `getLogger(__name__)`, `setLevel()`, `propagate` |
| 핸들러 | `logging.Handler` | 레코드를 어디로 보낼지 결정 | `StreamHandler`, `FileHandler`, `RotatingFileHandler` |
| 포매터 | `logging.Formatter` | 레코드를 문자열로 바꿈 | `format=`, `datefmt=` |
| 필터 | `logging.Filter` | 레코드를 통과·차단하고 필드 추가 | `addFilter()`, `filter(record)` |

기억할 규칙은 하나입니다. **레코드는 (1) 로거의 유효 레벨, (2) 핸들러의 레벨을 둘 다 통과해야 출력됩니다.** 그래서 "INFO가 안 보인다"는 증상의 원인은 두 곳 중 어디든 될 수 있습니다.

## 3. 가장 빠른 시작 — basicConfig

### 3-1. 설정 없이 그냥 logging을 부르면

```python
import logging

logging.debug("디버그 메시지")
logging.info("정보 메시지")
logging.warning("경고 메시지")
logging.error("에러 메시지")
logging.critical("치명적 메시지")
```

```text
WARNING:root:경고 메시지
ERROR:root:에러 메시지
CRITICAL:root:치명적 메시지
```

아무 설정 없이 모듈 함수 `logging.info()`를 부르면, 파이썬이 자동으로 `basicConfig()`를 한 번 실행해 **WARNING 이상만**, 기본 포맷 `레벨:로거이름:메시지`로 stderr에 찍습니다. `DEBUG`와 `INFO`가 안 보이는 이유가 바로 기본 레벨 WARNING(30)입니다.

### 3-2. basicConfig로 레벨과 포맷 정하기

```python
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(name)s: %(message)s")

logging.debug("안 보입니다")
logging.info("보입니다: 정보 메시지")
logging.warning("보입니다: 경고 메시지")
```

```text
INFO root: 보입니다: 정보 메시지
WARNING root: 보입니다: 경고 메시지
```

`level=logging.INFO`를 주면 INFO부터 나옵니다. `format`에는 문자 그대로의 텍스트와 `%(필드)s`를 섞어 쓸 수 있습니다.

### 3-3. basicConfig는 처음 한 번만 먹는다

```python
import logging

logging.basicConfig(level=logging.INFO, format="INFO1 %(message)s")
logging.basicConfig(level=logging.DEBUG, format="INFO2 %(message)s")   # 무시됨

logging.info("첫 번째 설정만 적용됩니다")
logging.debug("DEBUG는 여전히 안 보입니다")
```

```text
INFO1 첫 번째 설정만 적용됩니다
```

루트 로거에 핸들러가 이미 있으면 두 번째 `basicConfig()`는 아무 일도 하지 않습니다. 설정을 바꾸고 싶으면 `force=True`를 붙입니다(3.8+).

```python
import logging

logging.basicConfig(level=logging.INFO, format="INFO1 %(message)s")
logging.basicConfig(level=logging.DEBUG, format="INFO2 %(message)s", force=True)

logging.debug("force=True로 다시 설정했습니다")
```

```text
INFO2 force=True로 다시 설정했습니다
```

실무에서는 이런 "한 번만 먹는" 동작 때문에 `basicConfig()`를 여러 모듈에서 부르는 방식을 피하고, 앱 진입점에서 [dictConfig](#13-dictconfig--설정을-한-곳에-모으기)로 한 번에 설정하는 편을 권합니다.

### 3-4. 출력 스트림을 stdout으로 바꾸기

```python
import logging
import sys

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s", stream=sys.stdout)
logging.info("stdout 스트림으로 출력합니다")
```

```text
INFO stdout 스트림으로 출력합니다
```

기본 대상은 stderr입니다. `print()`와 섞여 순서가 꼬이지 않게 stdout으로 보내고 싶으면 `stream=sys.stdout`을 줍니다.

| `basicConfig()` 인자 | 기본값 | 설명 |
|---|---|---|
| `level` | WARNING | 루트 로거의 레벨 |
| `format` | `%(levelname)s:%(name)s:%(message)s` | 레코드 문자열 형식 |
| `datefmt` | 없음 | `%(asctime)s`의 날짜 형식 |
| `filename` | 없음 | 주면 `FileHandler`를 만듦 |
| `filemode` | `a` | `filename` 파일을 여는 모드(`w`면 새로 씀) |
| `encoding` | 플랫폼 기본 | `filename`에 쓸 인코딩(3.9+) |
| `stream` | `sys.stderr` | `filename`이 없을 때 `StreamHandler`의 대상 |
| `handlers` | 없음 | 직접 만든 핸들러 목록으로 설정 |
| `force` | `False` | 이미 핸들러가 있어도 다시 설정(3.8+) |

## 4. 로그 레벨 5단계와 적용 순서

| 레벨 | 숫자 | 언제 쓰나 | 남기면 곤란한 것 |
|---|---|---|---|
| `DEBUG` | 10 | 변수 값·분기 확인 같은 상세 기록 | 운영에서 켜면 파일이 급격히 커짐 |
| `INFO` | 20 | 정상 동작의 기록(시작·완료·주문 저장) | 비밀번호·개인정보 |
| `WARNING` | 30 | 문제는 아니지만 눈여겨볼 일(재고 부족) | 매 요청마다 찍는 소음 |
| `ERROR` | 40 | 한 작업이 실패(예외 포함) | 이미 처리한 예외를 중복 기록 |
| `CRITICAL` | 50 | 프로그램 전체가 멈출 상황 | 일반적인 오류 |
| `NOTSET` | 0 | 로거에 레벨을 직접 정하지 않음(부모에서 물려받음) | — |

### 4-1. setLevel로 끊어 보기

```python
import logging

logging.basicConfig(level=logging.DEBUG, format="%(levelname)s %(message)s")
logger = logging.getLogger("shop")
logger.setLevel(logging.WARNING)

for level_name in ("debug", "info", "warning", "error", "critical"):
    getattr(logger, level_name)(f"{level_name.upper()} 레벨 메시지")
```

```text
WARNING WARNING 레벨 메시지
ERROR ERROR 레벨 메시지
CRITICAL CRITICAL 레벨 메시지
```

로거에 `WARNING`을 주면 그 아래(INFO·DEBUG)는 레코드 자체가 만들어지지 않습니다. `logger.info(...)`는 남기고 싶은데 운영에서만 끄고 싶다면 `logger.setLevel(logging.INFO)`를 인자로 돌려주면 됩니다.

### 4-2. isEnabledFor와 logging.disable

```python
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
logger = logging.getLogger("app")

print("DEBUG enabled:", logger.isEnabledFor(logging.DEBUG))
print("INFO enabled:", logger.isEnabledFor(logging.INFO))

logging.disable(logging.WARNING)
logger.info("disable(WARNING) 뒤에는 INFO 이하가 전부 차단됩니다")
logger.error("WARNING 이상인 ERROR는 통과합니다")

logging.disable(logging.NOTSET)
logger.info("NOTSET으로 되돌리면 다시 출력됩니다")
```

```text
DEBUG enabled: False
INFO enabled: True
ERROR WARNING 이상인 ERROR는 통과합니다
INFO NOTSET으로 되돌리면 다시 출력됩니다
```

`isEnabledFor(level)`은 "지금 이 레벨이 실제로 남는가"를 먼저 확인할 때 씁니다. 값이 비싼 문자열을 만들기 전에 `if logger.isEnabledFor(logging.DEBUG): ...`로 감싸면 낭비를 줄일 수 있습니다. `logging.disable(level)`은 그 레벨 **이하**를 전부 막는 함수로, 테스트에서 로그를 잠깐 끌 때 유용합니다.

### 4-3. 나만의 레벨을 끼워 넣기 — NOTICE

```python
import logging

logging.addLevelName(25, "NOTICE")
logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")

logger = logging.getLogger("app")
logger.log(25, "점검 안내 공지입니다")
print(logging.getLevelName(25), logging.getLevelNamesMapping()["NOTICE"])
```

```text
NOTICE 점검 안내 공지입니다
NOTICE 25
```

`addLevelName(25, "NOTICE")`처럼 숫자와 이름을 등록하면 INFO(20)와 WARNING(30) 사이에 레벨을 만들 수 있고, `logger.log(25, ...)`로 남깁니다. 남용하면 로그 필터링이 어려워지므로 꼭 필요한 경우에만 쓰고, 이름과 숫자가 다른 코드와 겹치지 않게 정합니다.

## 5. 로거 이름과 계층 — getLogger(__name__)

### 5-1. 이름은 점(.)으로 계층이 된다

```python
import logging

logging.basicConfig(level=logging.WARNING, format="%(levelname)s:%(name)s:%(message)s")

root = logging.getLogger()
app = logging.getLogger("app")
db = logging.getLogger("app.db")

print("root level:", logging.getLevelName(root.level))
print("app level:", logging.getLevelName(app.level), "| effective:", logging.getLevelName(app.getEffectiveLevel()))
print("db level:", logging.getLevelName(db.level), "| effective:", logging.getLevelName(db.getEffectiveLevel()))
print("app.parent is root:", app.parent is root)
print("db.parent is app:", db.parent is app)

db.info("숨김: db는 레벨이 없어 WARNING을 물려받음")
app.setLevel(logging.INFO)
db.info("보임: app에 INFO를 주면 db도 따라감")
db.debug("숨김: DEBUG는 INFO보다 낮음")
print("app.setLevel(INFO) 뒤 db effective:", logging.getLevelName(db.getEffectiveLevel()))
```

```text
root level: WARNING
app level: NOTSET | effective: WARNING
db level: NOTSET | effective: WARNING
app.parent is root: True
db.parent is app: True
INFO:app.db:보임: app에 INFO를 주면 db도 따라감
app.setLevel(INFO) 뒤 db effective: INFO
```

`getLogger("app.db")`의 부모는 `getLogger("app")`, 그 부모는 루트 로거입니다. 레벨을 직접 정하지 않으면(`NOTSET`) 부모의 레벨을 물려받는데, 이 실제로 적용되는 레벨을 `getEffectiveLevel()`로 확인할 수 있습니다. 그래서 **라이브러리나 하위 모듈은 레벨을 건드리지 않고**, 앱의 최상위 로거(`app`)에서 한 번 정하는 것이 깔끔합니다.

### 5-2. propagate=False — 상위 로거로 올리지 않기

```python
import logging

logging.basicConfig(level=logging.INFO, format="ROOT %(levelname)s %(name)s %(message)s")

app = logging.getLogger("app")
app.setLevel(logging.INFO)
app.propagate = False

handler = logging.StreamHandler()
handler.setFormatter(logging.Formatter("APP %(levelname)s %(message)s"))
app.addHandler(handler)

logging.getLogger("app.db").info("propagate=False면 ROOT 줄은 찍히지 않습니다")
```

```text
APP INFO propagate=False면 ROOT 줄은 찍히지 않습니다
```

레코드는 자기 로거의 핸들러에서 끝나지 않고 부모 로거의 핸들러로 계속 올라갑니다(propagate). `app.propagate = False`로 끊으면 `app`의 핸들러에서만 처리되고 루트로는 올라가지 않습니다.

### 5-3. 같은 줄이 두 번 찍히는 가장 흔한 이유

```python
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s:%(name)s:%(message)s")
child = logging.getLogger("app.db")
child.addHandler(logging.StreamHandler())   # 포매터 없는 보조 핸들러

child.info("한 줄이 두 번 찍힙니다")
```

```text
한 줄이 두 번 찍힙니다
INFO:app.db:한 줄이 두 번 찍힙니다
```

자식 로거에 핸들러를 붙였는데 `propagate`가 기본값 `True`라서, 자식 핸들러(포매터가 없으니 메시지만)와 루트 핸들러가 **각각 한 번씩** 찍었습니다. 자식에 핸들러를 직접 붙였다면 `propagate=False`로 끊거나, 아예 자식에 핸들러를 붙이지 않고 루트(또는 최상위 앱 로거) 핸들러 하나만 쓰면 됩니다.

```python
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s:%(name)s:%(message)s")
child = logging.getLogger("app.db")
child.addHandler(logging.StreamHandler())
child.propagate = False   # 상위(root) 핸들러로 더 올리지 않음

child.info("한 번만 찍힙니다")
```

```text
한 번만 찍힙니다
```

### 5-4. 모듈마다 getLogger(__name__) — 패키지 예제

`shop` 패키지를 만들어 봅니다. 각 모듈은 자기 이름으로 로거를 만들고, 앱 진입점(`shop/main.py`)에서 딱 한 번 로깅을 설정합니다.

```python
#!/usr/bin/env python3
"""shop/__init__.py — 패키지 표시용 파일"""
```

```python
#!/usr/bin/env python3
"""shop/pay.py — 결제 모듈의 로거"""
import logging

logger = logging.getLogger(__name__)


def charge(order_id, amount):
    logger.info("결제 시작 order=%s amount=%d", order_id, amount)
    if amount <= 0:
        logger.error("금액이 0 이하입니다: %d", amount)
        return False
    logger.info("결제 성공 order=%s", order_id)
    return True
```

```python
#!/usr/bin/env python3
"""shop/main.py — 앱 진입점에서 로깅 설정"""
import logging
import shop.pay

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
    datefmt="%H:%M:%S",
)
logging.info("프로그램 시작")
shop.pay.charge("ORD-1001", 25000)
shop.pay.charge("ORD-1002", 0)
```

```bash
python3 -m shop.main 2>&1
```

```text
09:13:13 INFO root: 프로그램 시작
09:13:13 INFO shop.pay: 결제 시작 order=ORD-1001 amount=25000
09:13:13 INFO shop.pay: 결제 성공 order=ORD-1001
09:13:13 INFO shop.pay: 결제 시작 order=ORD-1002 amount=0
09:13:13 ERROR shop.pay: 금액이 0 이하입니다: 0
```

`shop.pay`의 `logger = logging.getLogger(__name__)`은 이름이 `shop.pay`가 되어 출력에 모듈 이름이 그대로 찍힙니다. 나중에 `shop.pay.client`를 만들면 자동으로 `shop.pay`의 자식이 되어, 레벨을 한 곳에서 조절할 수 있습니다. `shop/main.py`에서 모듈 함수 `logging.info()`를 쓴 줄은 루트 로거 이름 `root`로 찍혔는데, 진입점도 `logger = logging.getLogger(__name__)`로 만들면 이름이 `__main__`으로 남아 구분하기 좋습니다.

### 5-5. 라이브러리는 NullHandler만 붙인다

```python
import logging

logging.getLogger("mylib").addHandler(logging.NullHandler())
lib = logging.getLogger("mylib.client")
lib.info("앱이 로깅을 설정하기 전에는 아무것도 출력하지 않습니다")
print("mylib handlers:", logging.getLogger("mylib").handlers)
```

```text
mylib handlers: [<NullHandler (NOTSET)>]
```

배포하는 라이브러리 코드에서는 `basicConfig()`를 부르거나 핸들러를 추가하지 말고, 패키지 최상위 로거에 `NullHandler()`만 붙입니다. 그러면 이 라이브러리를 쓰는 앱이 로깅을 설정했을 때만 로그가 흐르고, 설정 전에는 "No handlers could be found" 같은 소음이 생기지 않습니다.

## 6. 핸들러 — 어디에 남길지 고르기

| 핸들러 | 어디에 쓰나 | 특징 |
|---|---|---|
| `StreamHandler` | 터미널 | 기본 대상은 `sys.stderr`, `stream=sys.stdout`으로 변경 |
| `FileHandler` | 로그 파일 | 기본 append, `encoding="utf-8"` 권장 |
| `RotatingFileHandler` | 크기 기준 회전 | `maxBytes`를 넘기기 직전에 `.1`, `.2`로 밀어 냄 |
| `TimedRotatingFileHandler` | 날짜 기준 회전 | 자정마다 어제 날짜 이름의 파일로 바꿈 |
| `WatchedFileHandler` | logrotate와 함께 | 파일이 바깥에서 바뀌면(inode 변경) 다시 엶 |
| `NullHandler` | 라이브러리 | 아무것도 하지 않음 |
| `QueueHandler`/`QueueListener` | 비동기 로깅 | 큐에 넣고 다른 스레드가 실제 출력 |
| `SysLogHandler`·`HTTPHandler`·`SMTPHandler` | 시스템 로그·원격 전송 | 이 글에서는 다루지 않고 이름만 기억 |

### 6-1. 로거 레벨과 핸들러 레벨 — 콘솔은 INFO, 파일은 DEBUG

```python
import logging
import sys

logger = logging.getLogger("app")
logger.setLevel(logging.DEBUG)

console = logging.StreamHandler(sys.stdout)
console.setLevel(logging.INFO)
console.setFormatter(logging.Formatter("CONSOLE %(levelname)s %(message)s"))

file_handler = logging.FileHandler("handler_level.log", encoding="utf-8")
file_handler.setLevel(logging.DEBUG)
file_handler.setFormatter(logging.Formatter("FILE %(levelname)s %(message)s"))

logger.addHandler(console)
logger.addHandler(file_handler)

logger.debug("파일에만 기록되는 DEBUG")
logger.info("콘솔과 파일 모두")
logger.warning("콘솔과 파일 모두(경고)")
print("파일 내용:", open("handler_level.log", encoding="utf-8").read().splitlines())
```

```text
CONSOLE INFO 콘솔과 파일 모두
CONSOLE WARNING 콘솔과 파일 모두(경고)
파일 내용: ['FILE DEBUG 파일에만 기록되는 DEBUG', 'FILE INFO 콘솔과 파일 모두', 'FILE WARNING 콘솔과 파일 모두(경고)']
```

로거를 DEBUG로 열어 두고, 콘솔 핸들러는 INFO, 파일 핸들러는 DEBUG로 두면 "터미널에는 요약, 파일에는 전부"가 됩니다. 포매터를 지정하지 않은 핸들러는 기본 `%(message)s`만 출력한다는 점도 눈여겨보세요. 위에서 `logger.debug()`는 로거 레벨(DEBUG)은 통과했지만 콘솔 핸들러 레벨(INFO)에서 걸러져 파일에만 남았습니다.

## 7. 포맷 문자열 — %(asctime)s와 필드들

### 7-1. 자주 쓰는 포맷 필드

| 필드 | 내용 | 예 |
|---|---|---|
| `%(asctime)s` | 발생 시각(기본 `YYYY-MM-DD HH:MM:SS,mmm`) | `2026-12-30 09:00:00,000` |
| `%(levelname)s` | 레벨 이름 | `INFO` |
| `%(levelno)s` | 레벨 숫자 | `20` |
| `%(name)s` | 로거 이름 | `shop.orders` |
| `%(module)s` | 모듈 이름(파일 이름에서 `.py` 뺀 것) | `orders` |
| `%(funcName)s` | 함수 이름 | `save_order` |
| `%(lineno)d` | 호출한 줄 번호 | `42` |
| `%(filename)s` / `%(pathname)s` | 파일 이름 / 전체 경로 | `orders.py` |
| `%(process)d` / `%(processName)s` | 프로세스 ID / 이름 | `1234` / `MainProcess` |
| `%(thread)d` / `%(threadName)s` | 스레드 ID / 이름 | `5678` / `MainThread` |
| `%(message)s` | 포매팅된 메시지 | `주문 ORD-1001 저장` |

### 7-2. 고정된 레코드로 포맷 결과 확인하기

`%(asctime)s`가 들어가면 출력이 실행 시각에 따라 달라지므로, `logging.LogRecord`를 직접 만들어 시각을 고정해 확인했습니다.

```python
import datetime
import logging

record = logging.LogRecord(
    name="shop.orders",
    level=logging.INFO,
    pathname="/srv/shop/orders.py",
    lineno=42,
    msg="주문 %s 저장",
    args=("ORD-1001",),
    exc_info=None,
    func="save_order",
)
record.created = datetime.datetime(2026, 12, 30, 9, 0, 0).timestamp()
record.msecs = 0.0

fmt = logging.Formatter(
    "%(asctime)s %(levelname)-8s %(name)s %(module)s.%(funcName)s:%(lineno)d %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)
print(fmt.format(record))
print(logging.Formatter("%(asctime)s %(levelname)s %(message)s").format(record))
```

```text
2026-12-30 09:00:00 INFO     shop.orders orders.save_order:42 주문 ORD-1001 저장
2026-12-30 09:00:00,000 INFO 주문 ORD-1001 저장
```

- `datefmt`를 주면 초까지만 나오고, 안 주면 기본 형식으로 밀리초 `,000`까지 붙습니다.
- `%(levelname)-8s`는 8칸을 잡고 왼쪽 정렬입니다. 레벨 이름 길이가 달라도 뒤 칸이 맞아 표가 예쁘게 정렬됩니다.
- `%(funcName)s`·`%(lineno)d`는 로그를 남긴 함수와 줄을 알려 주어 "어디서 찍혔는지" 찾을 때 특히 유용합니다.

### 7-3. datefmt에 %f는 없다

```python
import datetime
import logging

record = logging.LogRecord("app", logging.INFO, "app.py", 1, "hello", (), None)
record.created = datetime.datetime(2026, 12, 30, 9, 0, 0).timestamp()
print("datefmt %f ->", logging.Formatter("%(asctime)s", "%Y-%m-%d %H:%M:%S,%f").format(record))
```

```text
datefmt %f -> 2026-12-30 09:00:00,%f
```

밀리초는 `datefmt` 대신 기본 형식(`%(asctime)s`만 쓰기)에 이미 들어 있습니다. `datefmt`에 `%f`를 쓰면 마이크로초가 아니라 글자 `%f`가 그대로 찍힙니다.

### 7-4. 시각을 UTC로 남기기

```python
import datetime
import logging
import time

logging.Formatter.converter = time.gmtime   # 기본값은 time.localtime
record = logging.LogRecord("app", logging.INFO, "app.py", 1, "UTC 로그", (), None)
record.created = datetime.datetime(2026, 12, 30, 9, 0, 0).timestamp()
print(logging.Formatter("%(asctime)s %(message)s", "%Y-%m-%d %H:%M:%S").format(record))
```

```text
2026-12-30 00:00:00 UTC 로그
```

여러 지역 서버의 로그를 한곳에서 모은다면 `logging.Formatter.converter = time.gmtime`으로 시각을 UTC로 통일하는 편이 해석하기 쉽습니다. 클래스 속성을 바꾸는 것이라 앱 시작 시 한 번만 설정합니다.

## 8. % 포매팅 — f-string 대신 %s를 쓰는 이유

### 8-1. %s·%d·%(이름)s

```python
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")

logging.info("user=%s count=%d ratio=%.2f", "kim", 3, 0.756)
logging.info("order=%(order_id)s total=%(total)d원", {"order_id": "ORD-1001", "total": 25000})
logging.info("인자가 없으면 %%는 그대로 나옵니다: 할인율 100%%")
logging.info("인자가 있을 때: 할인율 100%% %s", "적용")
```

```text
INFO user=kim count=3 ratio=0.76
INFO order=ORD-1001 total=25000원
INFO 인자가 없으면 %%는 그대로 나옵니다: 할인율 100%%
INFO 인자가 있을 때: 할인율 100% 적용
```

`logger.info("user=%s", name)`처럼 인자를 따로 넘기면, 로그 레벨이 꺼져 있을 때는 문자열 포매팅 자체를 건너뜁니다. 반면 f-string은 레벨과 관계없이 항상 문자열을 만들어 버립니다. 또 하나의 함정은 **인자가 없으면 `%` 연산을 아예 하지 않는다**는 점입니다. `%%`를 쓰려면 인자가 있는 경우에만 `%%`가 `%`로 바뀌고, 인자가 없으면 `%%` 글자 그대로 남습니다.

| 방식 | 레벨이 꺼져 있을 때 | 예외 처럼 `%`가 많은 문자열 | 추천 |
|---|---|---|---|
| `logger.info("x=%s", x)` | 포매팅 생략 | 인자를 따로 넘겨 안전 | 기본으로 권장 |
| `logger.info(f"x={x}")` | 항상 포매팅 | `{}`로 써야 함 | 간단할 때만 |
| `logger.info("x=%(x)s", {"x": x})` | 포매팅 생략 | 딕셔너리 키로 이름 지정 | 필드가 많을 때 |

### 8-2. 인자 개수나 타입이 틀리면 — Logging error

```python
#!/usr/bin/env python3
"""bad_args.py — % 인자를 잘못 넘긴 경우"""
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
logging.info("count=%d", "abc")
logging.info("이 줄은 계속 실행됩니다")
```

```bash
python3 bad_args.py 2>&1 | grep -E "^(--- Logging error ---|TypeError|Message:|Arguments:|INFO)"
echo "exit=${PIPESTATUS[0]}"
```

```text
--- Logging error ---
TypeError: %d format: a real number is required, not str
Message: 'count=%d'
Arguments: ('abc',)
INFO 이 줄은 계속 실행됩니다
exit=0
```

포매팅에 실패하면 예외가 위로 튀지 않고 stderr에 `--- Logging error ---`와 traceback이 찍힌 뒤, 그 레코드만 버리고 프로그램은 계속 돕니다. 그래서 로그가 조용히 빠지는 원인을 찾기 어려울 수 있습니다. 로그를 남기는 인자 타입과 개수를 꼭 맞추세요.

### 8-3. 운영에서는 조용히 넘기기 — raiseExceptions

```python
import logging

logging.raiseExceptions = False
logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
logging.info("count=%d", "abc")
logging.info("오류를 조용히 넘기고 계속 실행합니다")
```

```text
INFO 오류를 조용히 넘기고 계속 실행합니다
```

`logging.raiseExceptions`는 기본 `True`라서 위처럼 stderr에 오류를 찍어 줍니다. 운영 서버에서 이런 소음이 싫다면 `False`로 두면 조용히 넘어갑니다. 다만 개발 중에는 원인을 찾기 위해 그대로 두는 편이 좋습니다.

## 9. 파일에 로그 남기기 — FileHandler

### 9-1. logs/app.log에 DEBUG까지 남기기

```python
#!/usr/bin/env python3
"""file_logger.py — logs/app.log에 DEBUG까지 기록"""
import logging
from pathlib import Path

log_path = Path("logs") / "app.log"

logger = logging.getLogger("shop")
logger.setLevel(logging.DEBUG)

file_handler = logging.FileHandler(log_path, encoding="utf-8")
file_handler.setFormatter(logging.Formatter("%(asctime)s [%(levelname)s] %(name)s: %(message)s"))
logger.addHandler(file_handler)

logger.debug("재고 확인 시작")
logger.info("주문 ORD-1001 저장 완료")
logger.warning("재고 3개 남음")
```

`logs` 폴더를 먼저 만든 뒤 실행합니다.

```bash
mkdir -p logs && python3 file_logger.py
```

```bash
wc -l logs/app.log
cat logs/app.log
```

```text
3 logs/app.log
2026-12-30 09:13:14,187 [DEBUG] shop: 재고 확인 시작
2026-12-30 09:13:14,187 [INFO] shop: 주문 ORD-1001 저장 완료
2026-12-30 09:13:14,187 [WARNING] shop: 재고 3개 남음
```

다시 실행하면 파일을 덮어쓰지 않고 **뒤에 이어 붙습니다**(기본 `mode="a"`).

```bash
python3 file_logger.py && wc -l logs/app.log
```

```text
6 logs/app.log
```

### 9-2. basicConfig 한 줄로 파일에 쓰기 — filemode

```python
#!/usr/bin/env python3
"""one_shot.py — basicConfig(filename=..., filemode="w")"""
import logging

logging.basicConfig(
    filename="one_shot.log",
    filemode="w",
    level=logging.INFO,
    format="%(levelname)s %(message)s",
    encoding="utf-8",
)
logging.info("실행마다 파일을 비우고 새로 씁니다")
```

```bash
python3 one_shot.py
python3 one_shot.py
cat one_shot.log
wc -l one_shot.log
```

```text
INFO 실행마다 파일을 비우고 새로 씁니다
1 one_shot.log
```

`filemode="w"`는 실행할 때마다 이전 내용을 지웁니다. 로그 파일은 보통 이어 쓰기(`a`)가 기본인데, `basicConfig`의 `filemode` 기본값도 `a`입니다. `encoding="utf-8"`을 꼭 적어 두면 윈도우(cp949)에서도 한글이 깨지지 않습니다.

### 9-3. delay=True — 첫 로그가 찍힐 때 파일을 만든다

```python
import logging
import os

handler = logging.FileHandler("delayed.log", delay=True, encoding="utf-8")
print("로그 전 파일 존재:", os.path.exists("delayed.log"))

logger = logging.getLogger("delayed")
logger.setLevel(logging.INFO)
logger.addHandler(handler)
logger.info("첫 레코드")
print("로그 후 파일 존재:", os.path.exists("delayed.log"))
```

```text
로그 전 파일 존재: False
로그 후 파일 존재: True
```

### 9-4. 폴더가 없으면 FileNotFoundError

```python
import logging
import os

try:
    logging.FileHandler("no_such_dir/app.log")
except FileNotFoundError as e:
    print(type(e).__name__, "|", e.strerror, "|", os.path.basename(e.filename))
```

```text
FileNotFoundError | No such file or directory | app.log
```

`FileHandler`는 상위 폴더를 만들어 주지 않습니다. 코드에서 `Path("logs").mkdir(parents=True, exist_ok=True)`처럼 먼저 만들어 두거나, [pathlib 글](/python/python-pathlib-file-path-guide/)에서 다룬 `mkdir`을 활용하세요.

### 9-5. 권한이 없으면 PermissionError

```python
#!/usr/bin/env python3
"""readonly_demo.py — 읽기 전용 폴더에는 파일을 만들 수 없다"""
import logging
import os

try:
    logging.FileHandler("readonly/app.log")
except PermissionError as e:
    print(type(e).__name__, "|", e.strerror, "|", os.path.basename(e.filename))
```

```bash
mkdir -p readonly && chmod 555 readonly
python3 readonly_demo.py
chmod 755 readonly
```

```text
PermissionError | Permission denied | app.log
```

### 9-6. encoding="ascii"로 한글을 남기면 UnicodeEncodeError

```python
#!/usr/bin/env python3
"""ascii_log.py — encoding="ascii"로 한글을 남기면"""
import logging

handler = logging.FileHandler("ascii.log", encoding="ascii")
handler.setFormatter(logging.Formatter("%(levelname)s %(message)s"))

logger = logging.getLogger("enc")
logger.setLevel(logging.INFO)
logger.addHandler(handler)

logger.info("한글 로그")
```

```bash
python3 ascii_log.py 2>&1 | grep -E "^(--- Logging error ---|UnicodeEncodeError|Message:)"; echo "exit=${PIPESTATUS[0]}"; wc -c < ascii.log
```

```text
--- Logging error ---
UnicodeEncodeError: 'ascii' codec can't encode characters in position 5-6: ordinal not in range(128)
Message: '한글 로그'
exit=0
0
```

인코딩을 잘못 지정하면 레코드가 버려지고 파일에는 아무것도 남지 않습니다(위에서 `0`바이트). `FileHandler`에는 `encoding="utf-8"`을 습관처럼 붙이세요. 꼭 ASCII로 써야 한다면 `errors="backslashreplace"`를 주면 예외 대신 이스케이프 문자로 대신 씁니다.

| `FileHandler` 인자 | 기본값 | 설명 |
|---|---|---|
| `filename` | 필수 | 로그 파일 경로(`str` 또는 `Path`) |
| `mode` | `a` | `a` 이어 쓰기, `w` 새로 쓰기 |
| `encoding` | 플랫폼 기본 | `utf-8` 권장(한글 안전) |
| `delay` | `False` | `True`면 첫 레코드 때 파일을 만듦 |
| `errors` | `None` | 인코딩 오류 처리(`backslashreplace` 등) |

## 10. 크기 기준 회전 — RotatingFileHandler

### 10-1. maxBytes를 넘기기 직전에 회전한다

```python
#!/usr/bin/env python3
"""rotate_demo.py — 120바이트를 넘기기 직전에 회전"""
import logging
from logging.handlers import RotatingFileHandler

logger = logging.getLogger("rotate")
logger.setLevel(logging.INFO)

handler = RotatingFileHandler("rotate.log", maxBytes=120, backupCount=2, encoding="utf-8")
handler.setFormatter(logging.Formatter("%(levelname)s %(message)s"))
logger.addHandler(handler)

for i in range(1, 9):
    logger.info("line %02d %s", i, "x" * 20)
```

```bash
python3 rotate_demo.py
wc -c rotate.log rotate.log.1 rotate.log.2
for f in rotate.log rotate.log.1 rotate.log.2; do echo "== $f"; cat "$f"; done
```

```text
 68 rotate.log
102 rotate.log.1
102 rotate.log.2
272 total
== rotate.log
INFO line 07 xxxxxxxxxxxxxxxxxxxx
INFO line 08 xxxxxxxxxxxxxxxxxxxx
== rotate.log.1
INFO line 04 xxxxxxxxxxxxxxxxxxxx
INFO line 05 xxxxxxxxxxxxxxxxxxxx
INFO line 06 xxxxxxxxxxxxxxxxxxxx
== rotate.log.2
INFO line 01 xxxxxxxxxxxxxxxxxxxx
INFO line 02 xxxxxxxxxxxxxxxxxxxx
INFO line 03 xxxxxxxxxxxxxxxxxxxx
```

- 한 줄(34바이트)이 3줄(102바이트) 쌓인 뒤, 4번째 줄을 쓰기 전에 `102 + 34 >= 120`이 되어 회전합니다. 그래서 각 파일이 3줄(102바이트)씩 나뉘었습니다.
- 회전할 때 `rotate.log` → `rotate.log.1`, `rotate.log.1` → `rotate.log.2`로 밀려나고, `backupCount=2`를 넘는 가장 오래된 `.2`는 지워집니다.
- 마지막에 남은 줄은 일곱째·여덟째 줄(`rotate.log`, 68바이트)입니다.

### 10-2. 한 줄이 maxBytes보다 길어도 쓸 수는 있다

```python
#!/usr/bin/env python3
"""rotate_big.py — maxBytes(50)보다 긴 줄"""
import logging
from logging.handlers import RotatingFileHandler

logger = logging.getLogger("big")
logger.setLevel(logging.INFO)
handler = RotatingFileHandler("big.log", maxBytes=50, backupCount=1, encoding="utf-8")
handler.setFormatter(logging.Formatter("%(message)s"))
logger.addHandler(handler)

logger.info("A" * 30)
logger.info("B" * 80)
logger.info("C" * 10)
```

```bash
python3 rotate_big.py
for f in big.log big.log.1; do echo "$f: $(wc -c < $f) bytes, 첫 글자: $(head -c 1 $f)"; done
```

```text
big.log: 11 bytes, 첫 글자: C
big.log.1: 81 bytes, 첫 글자: B
```

`maxBytes=50`인데 80글자(`B` 80개 + 줄바꿈 = 81바이트)인 줄은 그대로 써집니다. 회전은 "쓰기 전에 넘으면 밀어내고 새로 쓴다"는 규칙이라, 한 줄이 한도를 넘으면 그 파일 하나만 한도를 넘습니다. `backupCount`가 작으면 이런 큰 줄이 차지한 백업 하나가 이전 기록을 밀어낼 수 있습니다(위에서는 `A` 줄이 사라졌습니다).

### 10-3. RotatingFileHandler 인자와 주의점

| 인자 | 기본값 | 설명 |
|---|---|---|
| `maxBytes` | 0 | 이 크기(바이트)에 닿기 전에 회전. 0이면 회전 안 함 |
| `backupCount` | 0 | 남길 백업 개수. 0이면 백업 없이 원본만 계속 커짐 |
| `encoding` | 플랫폼 기본 | `utf-8` 권장 |
| `delay` | `False` | `True`면 첫 레코드 때 파일 생성 |

문서에는 **여러 프로세스가 같은 파일에 동시에 쓰면서 회전하는 것은 안전하지 않다고** 명시되어 있습니다. 회전 순간에 다른 프로세스가 같은 파일을 쓰고 있으면 기록이 섞이거나 사라질 수 있습니다. 프로세스가 하나라면 그대로 써도 되고, 여러 개라면 한 프로세스로 모으거나(`QueueHandler`) 표준출력으로 보내 시스템 수집기로 넘기는 편이 안전합니다. 윈도우에서는 열려 있는 파일의 이름을 바꾸지 못해 회전과 파일 삭제가 실패할 수 있다는 점도 알아 두세요(이 환경은 리눅스라 직접 재현하지 않았습니다).

## 11. 날짜 기준 회전 — TimedRotatingFileHandler

### 11-1. 자정마다 어제 날짜 파일로 넘기기

```python
#!/usr/bin/env python3
"""daily_demo.py — 자정이 지나면 어제 날짜 파일로 회전"""
import logging
import time
from logging.handlers import TimedRotatingFileHandler

logger = logging.getLogger("daily")
logger.setLevel(logging.INFO)

handler = TimedRotatingFileHandler(
    "daily.log", when="midnight", interval=1, backupCount=3, encoding="utf-8"
)
handler.setFormatter(logging.Formatter("%(levelname)s %(message)s"))
logger.addHandler(handler)

logger.info("첫째 날 기록 1")
logger.info("첫째 날 기록 2")

# 자정이 지난 것처럼 rolloverAt을 1초 전으로 옮겨 회전을 바로 확인합니다.
handler.rolloverAt = int(time.time()) - 1
logger.info("둘째 날 기록")
```

```bash
python3 daily_demo.py
ls -1 daily.log*
for f in daily.log*; do echo "== $f"; cat "$f"; done
```

```text
daily.log
daily.log.2026-12-29
== daily.log
INFO 둘째 날 기록
== daily.log.2026-12-29
INFO 첫째 날 기록 1
INFO 첫째 날 기록 2
```

- 자정이 지나면 지금 쓰던 파일이 **어제 날짜**(`daily.log.2026-12-29`)로 이름을 바꾸고 새 `daily.log`를 엽니다.
- 실제로는 자정이 되어야 회전하므로, 위 예제는 `handler.rolloverAt`을 1초 전으로 옮겨 회전을 바로 일으킨 것입니다. 운영 코드에 이 줄을 넣지는 마세요.
- `backupCount=3`이면 날짜별 백업을 3개까지 남기고 오래된 것부터 지웁니다(`getFilesToDelete()`로 지울 파일을 확인할 수 있음).

### 11-2. when 값과 속성

```python
from logging.handlers import TimedRotatingFileHandler

handler = TimedRotatingFileHandler("x.log", when="midnight", backupCount=3, delay=True)
print(handler.when, handler.interval, handler.backupCount, handler.suffix)
```

```text
MIDNIGHT 86400 3 %Y-%m-%d
```

| `when` | 회전 주기 | `interval` 단위 |
|---|---|---|
| `S` | 초 | 초 |
| `M` | 분 | 분 |
| `H` | 시간 | 시간 |
| `D` | 일 | 일 |
| `MIDNIGHT` | 자정 | 일 |
| `W0`~`W6` | 요일(월요일=0) | 주 |

초기화하면 `interval`은 사람이 준 값(예: 1)이 아니라 **초로 환산된 값**(자정이면 86400)으로 바뀌고, `when`은 대문자(`MIDNIGHT`)로 저장된다는 점을 기억해 두세요. 그 밖에 `atTime="HH:MM:SS"`(자정 대신 그 시각), `utc=True`(UTC 기준), `suffix`와 `namer`(회전 파일 이름 형식) 같은 인자가 있습니다.

### 11-3. when을 잘못 쓰면

```python
from logging.handlers import TimedRotatingFileHandler

try:
    TimedRotatingFileHandler("x.log", when="hourly", delay=True)
except ValueError as e:
    print(type(e).__name__, e)
```

```text
ValueError Invalid rollover interval specified: HOURLY
```

`when`은 `S`·`M`·`H`·`D`·`MIDNIGHT`·`W0`~`W6`처럼 정해진 값만 받습니다. `hourly` 같은 말은 오류입니다.

## 12. logrotate와 함께 — WatchedFileHandler

리눅스 서버에서는 앱이 직접 회전하지 않고 `logrotate`가 파일을 다른 이름으로 옮긴 뒤 새 파일을 만드는 경우가 많습니다. `FileHandler`는 이미 열어 둔 이전 파일을 계속 쓰기 때문에, 바깥에서 파일이 바뀐 것을 모릅니다. 이때 `WatchedFileHandler`를 쓰면 파일을 쓸 때마다 inode를 확인해 바뀌었으면 새로 엽니다.

```python
#!/usr/bin/env python3
"""watched_demo.py — 파일이 바깥에서 바뀌면 다시 연다"""
import logging
import os
from logging.handlers import WatchedFileHandler

logger = logging.getLogger("watch")
logger.setLevel(logging.INFO)
handler = WatchedFileHandler("watch.log", encoding="utf-8")
handler.setFormatter(logging.Formatter("%(levelname)s %(message)s"))
logger.addHandler(handler)

logger.info("회전 전 기록")
os.remove("watch.log")          # logrotate가 파일을 다른 이름으로 옮긴 상황
logger.info("회전 후 기록")

print("watch.log 내용:", open("watch.log", encoding="utf-8").read().splitlines())
```

```bash
python3 watched_demo.py
```

```text
watch.log 내용: ['INFO 회전 후 기록']
```

`os.remove`로 기존 `watch.log`가 사라진 뒤(`logrotate`라면 이름을 바꿔 옮긴 것과 같음), 다음 로그는 새 `watch.log`를 만들어 쓰기 때문에 이전 줄(`회전 전 기록`)이 없고 새 줄만 남습니다. `logrotate` 설정의 `postrotate`에서 앱에 신호를 보내는 방식(`copytruncate` 등)과 함께 쓰이기도 합니다.

## 13. dictConfig — 설정을 한 곳에 모으기

### 13-1. 콘솔(INFO)과 회전 파일(DEBUG)을 함께

```python
#!/usr/bin/env python3
"""dict_demo.py — dictConfig로 콘솔과 회전 파일을 함께 설정"""
import logging
from logging.config import dictConfig

CONFIG = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "console": {"format": "%(levelname)s %(name)s: %(message)s"},
        "file": {"format": "%(levelname)s %(name)s %(message)s"},
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "level": "INFO",
            "formatter": "console",
            "stream": "ext://sys.stdout",
        },
        "file": {
            "class": "logging.handlers.RotatingFileHandler",
            "level": "DEBUG",
            "formatter": "file",
            "filename": "dict_app.log",
            "maxBytes": 1048576,
            "backupCount": 3,
            "encoding": "utf-8",
        },
    },
    "loggers": {
        "shop": {"level": "DEBUG", "handlers": ["console", "file"], "propagate": False},
    },
    "root": {"level": "WARNING", "handlers": ["console"]},
}

dictConfig(CONFIG)

shop = logging.getLogger("shop")
orders = logging.getLogger("shop.orders")
print("shop handlers:", [type(h).__name__ for h in shop.handlers], "| propagate:", shop.propagate)
print("orders effective level:", logging.getLevelName(orders.getEffectiveLevel()))

orders.debug("장바구니 비움 (DEBUG)")
orders.info("주문 ORD-1001 저장 (INFO)")
orders.warning("재고 부족 (WARNING)")
```

```bash
python3 dict_demo.py
echo "== dict_app.log"
cat dict_app.log
```

```text
shop handlers: ['StreamHandler', 'RotatingFileHandler'] | propagate: False
orders effective level: DEBUG
INFO shop.orders: 주문 ORD-1001 저장 (INFO)
WARNING shop.orders: 재고 부족 (WARNING)
== dict_app.log
DEBUG shop.orders 장바구니 비움 (DEBUG)
INFO shop.orders 주문 ORD-1001 저장 (INFO)
WARNING shop.orders 재고 부족 (WARNING)
```

- `handlers`의 `class`는 문자열로 적습니다. 파이썬 기본 모듈은 `logging.StreamHandler`처럼, 하위 모듈은 `logging.handlers.RotatingFileHandler`처럼 `logging.`까지 적어야 import됩니다.
- `stream: "ext://sys.stdout"`은 "파이썬의 `sys.stdout` 객체를 가져와 쓰라"는 뜻입니다. 이 접두사 `ext://`는 설정 파일에서 객체를 가리키는 문법입니다.
- `loggers.shop`에 `propagate: False`를 줬기 때문에 `shop`과 그 자식 `shop.orders`의 로그는 여기 붙인 콘솔·파일 핸들러로만 처리되고, `root`로는 올라가지 않습니다. `root`는 `shop`이 아닌 다른 로거(예: 외부 라이브러리)를 위한 설정입니다.

### 13-2. disable_existing_loggers 기본값은 True

```python
import logging
from logging.config import dictConfig

early = logging.getLogger("thirdparty")   # dictConfig 전에 만들어 둔 로거

CONFIG = {
    "version": 1,           # disable_existing_loggers를 안 적으면 True
    "handlers": {"console": {"class": "logging.StreamHandler"}},
    "root": {"level": "INFO", "handlers": ["console"]},
}
dictConfig(CONFIG)
print("disable_existing_loggers 기본값 -> early.disabled:", early.disabled)
```

```text
disable_existing_loggers 기본값 -> early.disabled: True
```

```python
import logging
from logging.config import dictConfig

early = logging.getLogger("thirdparty")

CONFIG = {
    "version": 1,
    "disable_existing_loggers": False,
    "handlers": {"console": {"class": "logging.StreamHandler"}},
    "root": {"level": "INFO", "handlers": ["console"]},
}
dictConfig(CONFIG)
print("disable_existing_loggers False -> early.disabled:", early.disabled)
```

```text
disable_existing_loggers False -> early.disabled: False
```

`dictConfig`는 기본적으로 설정에 없는 기존 로거를 disabled로 만들어 버립니다. import 순서에 따라 먼저 만들어진 라이브러리 로거가 조용히 꺼질 수 있으니, 앱 설정에는 `"disable_existing_loggers": False`를 거의 습관처럼 넣습니다.

### 13-3. incremental=True — 핸들러는 그대로 두고 레벨만 바꾸기

```python
#!/usr/bin/env python3
"""incr_demo.py — incremental로 DEBUG를 켠다"""
import logging
from logging.config import dictConfig

dictConfig({
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {"plain": {"format": "%(levelname)s %(name)s %(message)s"}},
    "handlers": {"console": {"class": "logging.StreamHandler", "formatter": "plain", "stream": "ext://sys.stdout"}},
    "loggers": {"shop": {"level": "INFO", "handlers": ["console"], "propagate": False}},
})

logger = logging.getLogger("shop.orders")
logger.debug("처음에는 DEBUG가 꺼져 있습니다")
dictConfig({"version": 1, "incremental": True, "loggers": {"shop": {"level": "DEBUG"}}})
logger.debug("incremental로 DEBUG를 켠 뒤에는 보입니다")
```

```bash
python3 incr_demo.py
```

```text
DEBUG shop.orders incremental로 DEBUG를 켠 뒤에는 보입니다
```

`incremental: True`를 주면 핸들러와 포매터를 새로 만들지 않고 레벨만 바꿉니다. 로그 파일 핸들러를 다시 만들면 파일이 열리거나 닫히는 부작용이 생기므로, 설정 화면에서 "로그 레벨 변경" 같은 기능을 구현할 때 쓰면 좋습니다.

### 13-4. version을 빼먹으면

```python
from logging.config import dictConfig

try:
    dictConfig({"handlers": {}})
except ValueError as e:
    print(type(e).__name__, e)
```

```text
ValueError dictionary doesn't specify a version
```

### 13-5. 환경 변수로 레벨 바꾸기

```python
#!/usr/bin/env python3
"""env_level.py — LOG_LEVEL 환경 변수로 레벨 결정"""
import logging
import os
from logging.config import dictConfig

level = os.environ.get("LOG_LEVEL", "INFO")

dictConfig({
    "version": 1,
    "disable_existing_loggers": False,
    "handlers": {"console": {"class": "logging.StreamHandler"}},
    "loggers": {"shop": {"level": level, "handlers": ["console"], "propagate": False}},
})

logging.getLogger("shop").debug("LOG_LEVEL=DEBUG일 때만 보입니다")
```

```bash
LOG_LEVEL=DEBUG python3 env_level.py 2>&1
```

```text
LOG_LEVEL=DEBUG일 때만 보입니다
```

기본값은 `INFO`라서 아무 설정 없이 실행하면 아무것도 찍히지 않고, `LOG_LEVEL=DEBUG`를 주면 DEBUG 줄이 나옵니다. 운영에서는 환경 변수만 바꿔 재배포 없이 레벨을 조절할 수 있습니다.

## 14. 예외와 traceback 남기기

### 14-1. logger.exception — ERROR 레벨 + traceback

```python
#!/usr/bin/env python3
"""exc_demo.py — 예외가 났을 때 traceback까지 남기기"""
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(name)s: %(message)s")
logger = logging.getLogger("shop.pay")

try:
    total = 100 // 0
except ZeroDivisionError:
    logger.exception("결제 금액 계산 실패")
```

```bash
python3 exc_demo.py 2>&1
```

```text
ERROR shop.pay: 결제 금액 계산 실패
Traceback (most recent call last):
  File "exc_demo.py", line 9, in <module>
    total = 100 // 0
            ~~~~^^~~
ZeroDivisionError: integer division or modulo by zero
```

`logger.exception(msg)`는 `logger.error(msg, exc_info=True)`와 같습니다. 지금 처리 중인 예외(`sys.exc_info()`)의 traceback을 메시지 아래에 그대로 붙여 주므로, 파일 로그에 남겨 두면 나중에 원인을 추적할 수 있습니다.

### 14-2. WARNING에도 붙일 수 있다 — exc_info=True

```python
#!/usr/bin/env python3
"""exc_warn.py — WARNING에도 traceback을 붙일 수 있다"""
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(name)s: %(message)s")
logger = logging.getLogger("shop.pay")

try:
    quantity = int("abc")
except ValueError as e:
    logger.warning("수량 변환 실패: %s", e, exc_info=True)
```

```bash
python3 exc_warn.py 2>&1
```

```text
WARNING shop.pay: 수량 변환 실패: invalid literal for int() with base 10: 'abc'
Traceback (most recent call last):
  File "exc_warn.py", line 9, in <module>
    quantity = int("abc")
               ^^^^^^^^^^
ValueError: invalid literal for int() with base 10: 'abc'
```

### 14-3. except 블록 밖에서 exception()을 부르면

```python
#!/usr/bin/env python3
"""exc_outside.py — except 블록 밖에서 logger.exception()"""
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(name)s: %(message)s")
logging.getLogger("shop.pay").exception("except 블록 밖에서 호출")
```

```bash
python3 exc_outside.py 2>&1
```

```text
ERROR shop.pay: except 블록 밖에서 호출
NoneType: None
```

처리 중인 예외가 없기 때문에 traceback 대신 `NoneType: None`이 찍힙니다. `logger.exception()`은 반드시 `except` 블록 안에서 부르세요.

### 14-4. stack_info=True — 호출 경로를 덧붙이기

```python
#!/usr/bin/env python3
"""stack_demo.py — stack_info=True는 호출 경로를 덧붙인다"""
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
logging.getLogger("demo").info("누가 불렀을까요?", stack_info=True)
```

```bash
python3 stack_demo.py 2>&1
```

```text
INFO 누가 불렀을까요?
Stack (most recent call last):
  File "stack_demo.py", line 6, in <module>
    logging.getLogger("demo").info("누가 불렀을까요?", stack_info=True)
```

예외는 아닌데 "이 로그가 어느 함수에서 찍혔는지" 궁금할 때 `stack_info=True`를 줍니다. 예외 traceback과 달리 `Stack (most recent call last):`로 시작합니다.

## 15. extra와 구조화 로그(JSON)

### 15-1. extra로 필드 추가하기

```python
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(name)s user=%(user)s %(message)s")
logger = logging.getLogger("shop")
logger.info("주문 저장", extra={"user": "kim"})
```

```text
INFO shop user=kim 주문 저장
```

`extra={"user": "kim"}`으로 넘긴 딕셔너리 키는 레코드 속성이 되어 `%(user)s`로 포맷할 수 있습니다.

### 15-2. extra에 LogRecord 기본 필드 이름을 쓰면 KeyError

```python
#!/usr/bin/env python3
"""extra_error.py — extra에 LogRecord 기본 필드 이름을 쓰면"""
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
logging.info("안녕", extra={"message": "덮어쓰기"})
```

```bash
python3 extra_error.py 2>&1 | tail -n 1; echo "exit=${PIPESTATUS[0]}"
```

```text
KeyError: "Attempt to overwrite 'message' in LogRecord"
exit=1
```

`message`·`name`·`levelname`·`asctime`처럼 `LogRecord`가 이미 쓰는 이름은 `extra`로 덮을 수 없어 `KeyError`가 납니다. `order_id`·`request_id`·`user`처럼 겹치지 않는 이름을 쓰세요.

### 15-3. 포맷에 있는데 extra를 안 넘기면

```python
#!/usr/bin/env python3
"""field_missing.py — 포맷에 %(user_id)s가 있는데 extra를 안 넘기면"""
import logging

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(user_id)s %(message)s")
logging.info("로그인 성공")
```

```bash
python3 field_missing.py 2>&1 | grep -E "^(--- Logging error ---|ValueError)"; echo "exit=${PIPESTATUS[0]}"
```

```text
--- Logging error ---
ValueError: Formatting field not found in record: 'user_id'
exit=0
```

`ValueError: Formatting field not found in record: 'user_id'`가 나고 그 레코드는 버려지지만, 프로그램 종료 코드는 0입니다. 포맷에 `%(user_id)s`를 넣었다면 모든 호출에 `extra={"user_id": ...}`를 넘기거나, 필터로 기본값을 채워야 합니다.

### 15-4. 한 줄에 하나씩 JSON으로 남기기

로그 수집기(Elasticsearch·CloudWatch 등)에 넘길 때는 JSON 한 줄(NDJSON) 형식이 편합니다. `logging.Formatter`를 상속해 `format()`만 바꾸면 됩니다.

```python
#!/usr/bin/env python3
"""json_formatter.py — 한 줄에 하나씩 JSON으로 남기기"""
import json
import logging

STANDARD = set(logging.makeLogRecord({}).__dict__) | {"message", "asctime"}


class JsonFormatter(logging.Formatter):
    def format(self, record):
        data = {
            "time": self.formatTime(record, "%Y-%m-%dT%H:%M:%S"),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
        }
        for key, value in record.__dict__.items():
            if key not in STANDARD and not key.startswith("_"):
                data[key] = value
        if record.exc_info:
            data["exception"] = self.formatException(record.exc_info)
        return json.dumps(data, ensure_ascii=False)


handler = logging.StreamHandler()
handler.setFormatter(JsonFormatter())
logger = logging.getLogger("shop.orders")
logger.setLevel(logging.INFO)
logger.addHandler(handler)

logger.info("주문 저장", extra={"order_id": "ORD-1001", "amount": 25000})
```

```bash
python3 json_formatter.py 2>&1
```

```text
{"time": "2026-12-30T09:13:15", "level": "INFO", "logger": "shop.orders", "message": "주문 저장", "order_id": "ORD-1001", "amount": 25000}
```

- `logging.makeLogRecord({})`로 기본 필드 이름 집합을 뽑아 두고, 그 집합에 없는 `record.__dict__` 키(`order_id`, `amount`)만 JSON에 더합니다.
- `record.exc_info`가 있으면 `self.formatException(record.exc_info)`로 traceback 문자열을 `exception` 필드에 넣습니다.
- `ensure_ascii=False`라서 한글이 `\uXXXX`가 아니라 그대로 보입니다.

## 16. 필터(Filter) — 모든 로그에 공통 필드 넣기

요청마다 `request_id`를 붙이는 필터를 만들어 봅니다. 핸들러에 `addFilter()`로 달면 그 핸들러로 가는 모든 레코드에 필터가 적용됩니다.

```python
#!/usr/bin/env python3
"""filter_demo.py — 요청 ID를 모든 로그에 자동으로 붙이기"""
import logging


class RequestIdFilter(logging.Filter):
    def filter(self, record):
        record.request_id = getattr(record, "request_id", "-")
        return True


logging.basicConfig(level=logging.INFO, format="%(levelname)s req=%(request_id)s %(message)s")
for handler in logging.getLogger().handlers:
    handler.addFilter(RequestIdFilter())

logger = logging.getLogger("http")
logger.info("GET /orders 200")
logger.info("GET /orders/9 404", extra={"request_id": "req-7f3a"})
```

```bash
python3 filter_demo.py 2>&1
```

```text
INFO req=- GET /orders 200
INFO req=req-7f3a GET /orders/9 404
```

`filter(record)`가 `True`를 돌려주면 레코드가 통과하고, `False`를 돌려주면 그 레코드는 버려집니다. `extra`로 넘긴 값이 있으면 그대로 두고, 없으면 `-`로 채우도록 `getattr(record, "request_id", "-")`를 썼습니다.

## 17. 테스트에서 로그 검증하기 — assertLogs

로그 문구가 바뀌지 않게 테스트로 고정해 둘 때는 `unittest.TestCase.assertLogs`를 씁니다.

```python
#!/usr/bin/env python3
"""test_logs.py — assertLogs로 로그 내용 검증"""
import logging
import unittest


class PayTest(unittest.TestCase):
    def test_retry_warning(self):
        logger = logging.getLogger("shop.pay")
        with self.assertLogs(logger, level="WARNING") as cm:
            logger.warning("결제 재시도 %d회", 1)
        print("captured:", cm.output)


if __name__ == "__main__":
    unittest.main(verbosity=0)
```

```bash
python3 test_logs.py 2>&1
```

```text
captured: ['WARNING:shop.pay:결제 재시도 1회']
----------------------------------------------------------------------
Ran 1 test in 0.000s

OK
```

`assertLogs`는 해당 블록 안에서 지정한 레벨 이상의 로그가 하나도 없으면 실패합니다. `cm.output`은 `['WARNING:shop.pay:결제 재시도 1회']`처럼 `레벨:로거이름:메시지` 문자열 목록이라 `assertIn`으로 확인할 수 있습니다.

## 18. 그 밖에 알아 두면 좋은 것

### 18-1. QueueHandler와 QueueListener — 로그를 다른 스레드로 넘기기

```python
#!/usr/bin/env python3
"""queue_demo.py — QueueHandler로 로그를 다른 핸들러에 넘기기"""
import logging
import queue
from logging.handlers import QueueHandler, QueueListener

log_queue = queue.Queue()
listener = QueueListener(log_queue, logging.StreamHandler())
listener.start()

logger = logging.getLogger("async.demo")
logger.setLevel(logging.INFO)
logger.addHandler(QueueHandler(log_queue))

for i in range(1, 4):
    logger.info("queued message %d", i)

listener.stop()
```

```bash
python3 queue_demo.py 2>&1
```

```text
queued message 1
queued message 2
queued message 3
```

`QueueHandler`는 레코드를 큐에 넣기만 하고, 실제 출력은 `QueueListener`가 맡습니다. 파일 쓰기·네트워크 전송이 느려도 요청 처리 코드가 멈추지 않게 할 때 씁니다. `listener.stop()`은 큐에 남은 레코드를 다 처리한 뒤 종료합니다.

### 18-2. warnings를 로깅으로 넘기기 — captureWarnings

```python
#!/usr/bin/env python3
"""warn_demo.py — warnings를 py.warnings 로거로 보내기"""
import logging
import warnings

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(name)s: %(message)s")
logging.captureWarnings(True)
warnings.warn("이 경고는 py.warnings 로거로 남습니다")
```

```bash
python3 warn_demo.py 2>&1
```

```text
WARNING py.warnings: warn_demo.py:8: UserWarning: 이 경고는 py.warnings 로거로 남습니다
  warnings.warn("이 경고는 py.warnings 로거로 남습니다")
```

`logging.captureWarnings(True)`를 켜면 `warnings.warn()`으로 나가는 경고가 `py.warnings` 로거로 들어와 다른 로그와 같은 핸들러·포맷으로 남습니다.

### 18-3. 레코드마다 flush되므로 강제 종료 직전 기록도 남는다

```python
#!/usr/bin/env python3
"""crash_demo.py — 기록 직후 강제 종료"""
import logging
import os

logger = logging.getLogger("crash")
logger.setLevel(logging.INFO)
logger.addHandler(logging.FileHandler("crash.log", encoding="utf-8"))
logger.info("크래시 직전 기록")
os._exit(1)
```

```bash
python3 crash_demo.py; echo "exit=$?"; cat crash.log
```

```text
exit=1
크래시 직전 기록
```

`FileHandler`는 레코드를 쓸 때마다 flush합니다. 그래서 `os._exit(1)`처럼 정리 과정 없이 바로 죽어도 이미 남긴 줄은 파일에 남아 있습니다. 반대로 말하면 줄이 아주 많을 때는 매 줄마다 flush 비용이 든다는 뜻이기도 합니다.

## 19. 자주 겪는 오류와 해결

### 19-1. 한눈에 보는 증상별 원인

| 증상 | 원인 | 해결 |
|---|---|---|
| INFO·DEBUG가 안 보임 | 루트 기본 레벨이 WARNING | `basicConfig(level=logging.INFO)` 또는 `logger.setLevel()` |
| 어떤 로그는 보이는데 어떤 것만 안 보임 | 핸들러 레벨이 로거 레벨보다 높음 | `handler.setLevel()` 확인 |
| 아무것도 안 보임 | 핸들러 없음(INFO 이하) 또는 `disabled` | `logger.handlers`·`logger.disabled`·`logging.getLogger().handlers` 확인 |
| 같은 줄이 두 번 찍힘 | propagate + 상위 핸들러, 핸들러 중복 추가 | `propagate=False` 또는 핸들러 하나만 |
| 두 번째 `basicConfig`가 무시됨 | 루트에 핸들러가 이미 있음 | `force=True` 또는 `dictConfig` |
| `--- Logging error ---` | `%s`·`%d` 인자 개수·타입 불일치 | 인자 맞추기, 운영은 `raiseExceptions=False` |
| `Formatting field not found in record` | 포맷의 `%(필드)s`에 `extra`를 안 넘김 | `extra={...}` 또는 필터로 기본값 |
| `Attempt to overwrite 'message' in LogRecord` | `extra` 키가 기본 필드 이름과 충돌 | 다른 키 이름 사용 |
| 로그 파일이 안 생김 | `delay=True`이고 아직 레코드 없음, 또는 레벨 미달 | `delay=False` 또는 레벨 확인 |
| `FileNotFoundError ... app.log` | 상위 폴더가 없음 | `mkdir(parents=True, exist_ok=True)` |
| `PermissionError ... app.log` | 폴더·파일 권한 없음 | 권한·소유자 확인 |
| 한글 로그에서 `UnicodeEncodeError` | `encoding`을 ascii 등으로 지정 | `encoding="utf-8"` |
| `Unknown level: 'VERBOSE'` | `setLevel`에 없는 레벨 문자열 | `DEBUG`·`INFO`·`WARNING`·`ERROR`·`CRITICAL`·`NOTSET` 또는 숫자 |
| `Invalid rollover interval specified: HOURLY` | `when`에 없는 값 | `S`·`M`·`H`·`D`·`MIDNIGHT`·`W0`~`W6` |
| `dictionary doesn't specify a version` | `dictConfig`에 `"version": 1` 누락 | `"version": 1` 추가 |
| `NoneType: None`만 찍힘 | `except` 밖에서 `logger.exception()` | `except` 블록 안에서 호출 |

### 19-2. 없는 레벨 이름을 주면

```python
import logging

try:
    logging.getLogger("app").setLevel("VERBOSE")
except ValueError as e:
    print(type(e).__name__, e)
```

```text
ValueError Unknown level: 'VERBOSE'
```

`setLevel()`은 레벨 이름 문자열도 받지만, 등록된 이름(또는 `addLevelName`으로 만든 이름)이어야 합니다. `VERBOSE`처럼 없는 이름은 `ValueError: Unknown level: 'VERBOSE'`입니다.

### 19-3. 로그가 한 줄도 안 나올 때 확인 순서

1. `print(logger.level, logger.getEffectiveLevel(), logger.disabled)` — 로거 레벨·유효 레벨·비활성 여부.
2. `print(logger.handlers, logging.getLogger().handlers)` — 핸들러가 실제로 붙어 있는지.
3. `for h in logger.handlers: print(h.level, h.formatter)` — 핸들러 레벨이 더 높지 않은지, 포매터가 있는지.
4. `logger.propagate` — `False`인데 자식 로거에 핸들러가 없는지.
5. 파일이라면 `delay=True` 여부와 폴더 존재·권한.

## 20. 실전 예제 — 주문 처리 스크립트에 로깅 붙이기

콘솔에는 INFO 이상을 요약해서, `orders.log`에는 DEBUG까지 전부 남기고, 잘못된 주문은 traceback과 함께 기록하는 스크립트입니다.

```python
#!/usr/bin/env python3
"""order_worker.py — 콘솔(INFO)과 회전 파일(DEBUG)에 함께 로깅하는 주문 처리기"""
import logging
from logging.config import dictConfig

dictConfig({
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "console": {"format": "%(levelname)s %(name)s: %(message)s"},
        "file": {"format": "%(asctime)s %(levelname)s %(name)s: %(message)s"},
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "level": "INFO",
            "formatter": "console",
            "stream": "ext://sys.stdout",
        },
        "file": {
            "class": "logging.handlers.RotatingFileHandler",
            "level": "DEBUG",
            "formatter": "file",
            "filename": "orders.log",
            "maxBytes": 5000,
            "backupCount": 3,
            "encoding": "utf-8",
        },
    },
    "loggers": {"orders": {"level": "DEBUG", "handlers": ["console", "file"], "propagate": False}},
})

logger = logging.getLogger("orders")

ORDERS = [
    {"id": "ORD-1001", "qty": 2, "unit_price": 12000},
    {"id": "ORD-1002", "qty": 0, "unit_price": 5000},
    {"id": "ORD-1003", "qty": 1, "unit_price": 9000},
]

saved = 0
for order in ORDERS:
    try:
        total = order["qty"] * order["unit_price"]
        if order["qty"] <= 0:
            raise ValueError("수량은 1 이상이어야 합니다")
    except ValueError as e:
        logger.exception("주문 %s 처리 실패: %s", order["id"], e)
        continue
    logger.debug("계산 완료 %s total=%d", order["id"], total)
    logger.info("주문 %s 저장 완료 (%d원)", order["id"], total)
    saved += 1

logger.info("처리 결과: %d/%d건 저장", saved, len(ORDERS))
```

```bash
python3 order_worker.py 2>&1
echo "== orders.log"
cat orders.log
```

```text
INFO orders: 주문 ORD-1001 저장 완료 (24000원)
ERROR orders: 주문 ORD-1002 처리 실패: 수량은 1 이상이어야 합니다
Traceback (most recent call last):
  File "order_worker.py", line 46, in <module>
    raise ValueError("수량은 1 이상이어야 합니다")
ValueError: 수량은 1 이상이어야 합니다
INFO orders: 주문 ORD-1003 저장 완료 (9000원)
INFO orders: 처리 결과: 2/3건 저장
== orders.log
2026-12-30 09:13:15,271 DEBUG orders: 계산 완료 ORD-1001 total=24000
2026-12-30 09:13:15,271 INFO orders: 주문 ORD-1001 저장 완료 (24000원)
2026-12-30 09:13:15,271 ERROR orders: 주문 ORD-1002 처리 실패: 수량은 1 이상이어야 합니다
Traceback (most recent call last):
  File "order_worker.py", line 46, in <module>
    raise ValueError("수량은 1 이상이어야 합니다")
ValueError: 수량은 1 이상이어야 합니다
2026-12-30 09:13:15,273 DEBUG orders: 계산 완료 ORD-1003 total=9000
2026-12-30 09:13:15,273 INFO orders: 주문 ORD-1003 저장 완료 (9000원)
2026-12-30 09:13:15,273 INFO orders: 처리 결과: 2/3건 저장
```

콘솔에는 INFO 이상만 나와 `DEBUG` 줄이 보이지 않는 반면, `orders.log`에는 `계산 완료` DEBUG 줄까지 그대로 남아 있습니다. 실패한 `ORD-1002`는 `logger.exception()`으로 ERROR 메시지와 traceback이 콘솔과 파일 양쪽에 함께 기록되었고, 실패해도 다음 주문 처리는 계속 진행됩니다.

## 21. 마무리 — 목적별 요약과 체크리스트

### 21-1. 하려는 일별 설정 한 줄

| 하려는 일 | 설정 |
|---|---|
| 콘솔에 INFO 이상 | `logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s: %(message)s")` |
| 파일에 DEBUG까지 | `logging.FileHandler("app.log", encoding="utf-8")` + `logger.setLevel(logging.DEBUG)` |
| 크기별 회전 | `RotatingFileHandler("app.log", maxBytes=1048576, backupCount=3, encoding="utf-8")` |
| 날짜별 회전 | `TimedRotatingFileHandler("app.log", when="midnight", backupCount=7, encoding="utf-8")` |
| logrotate와 함께 | `WatchedFileHandler("app.log", encoding="utf-8")` |
| 모듈별 로거 | `logger = logging.getLogger(__name__)` |
| 설정 한 곳에 | `logging.config.dictConfig(...)` (`"disable_existing_loggers": False`) |
| 예외 traceback | `logger.exception("...")` 또는 `exc_info=True` |
| JSON 구조화 로그 | `logging.Formatter`를 상속해 `format()` 재정의 |
| 공통 필드(요청 ID) | `logging.Filter`의 `filter()`에서 `record.request_id = ...` |
| 라이브러리 코드 | `logging.getLogger("mylib").addHandler(logging.NullHandler())` |
| 테스트에서 검증 | `assertLogs(logger, level="WARNING")` |
| 잠깐 끄기 | `logging.disable(logging.CRITICAL)` → 끝나면 `logging.disable(logging.NOTSET)` |

### 21-2. 마무리 점검표

1. 로거는 모듈마다 `logging.getLogger(__name__)`로 만들고, 레벨은 앱 최상위 로거에서 한 번 정했는가.
2. 핸들러는 루트(또는 최상위 앱 로거)에만 붙이고, 자식 로거에 붙이면 `propagate=False`로 끊었는가.
3. 파일 핸들러에는 `encoding="utf-8"`과 회전(`RotatingFileHandler` 또는 `TimedRotatingFileHandler`·`WatchedFileHandler`)을 붙였는가.
4. `basicConfig()`를 여러 모듈에서 부르지 않고, 필요하면 `force=True` 또는 `dictConfig`를 썼는가.
5. `dictConfig`에는 `"version": 1`과 `"disable_existing_loggers": False`를 넣었는가.
6. `%s` 포매팅 인자의 개수·타입이 메시지와 맞고, `extra`에 `message` 같은 기본 필드 이름을 쓰지 않았는가.
7. 예외는 `except` 블록 안에서 `logger.exception()`으로 남기고, 개인정보·비밀번호·토큰은 로그에 쓰지 않았는가.
8. 테스트에서 `assertLogs`로 중요한 로그 문구를 고정했는가.

`print()` 대신 `logging`을 쓰면 "어디에, 어떤 레벨로, 어떤 모양으로" 남길지가 모두 설정으로 빠집니다. 처음에는 3-2의 `basicConfig` 한 줄로 시작해서, 파일이 커지면 9장의 `FileHandler`, 10~11장의 회전 핸들러, 설정이 복잡해지면 13장의 `dictConfig` 순서로 넓혀 가면 됩니다. 주기적으로 도는 스크립트라면 [crontab 문제 해결](/linux/crontab-troubleshooting-log-path-guide/) 글의 경로·리다이렉션 주의사항도 함께 보시고, 리눅스 서비스 로그는 [journalctl 사용법](/linux/linux-18-journalctl-logs/)으로 확인해 보세요.

### 참고

- 파이썬 공식 문서 Logging HOWTO: https://docs.python.org/3/howto/logging.html
- 파이썬 공식 문서 logging — Logging facility for Python: https://docs.python.org/3/library/logging.html
- 파이썬 공식 문서 logging.handlers: https://docs.python.org/3/library/logging.handlers.html
- 파이썬 공식 문서 logging.config: https://docs.python.org/3/library/logging.config.html
