---
layout: single
title: "[파이썬 문법 #12] 타입 힌트와 비동기 프로그래밍: typing, Protocol, async/await"
classes: wide
toc: true
categories: [Python]
tags: [파이썬, Python, 파이썬문법, 타입힌트, typing, mypy, asyncio, async, await]
excerpt: "타입 힌트로 코드의 의도를 드러내고 편집기와 mypy의 도움을 받는 법, Optional·Union·Protocol·TypedDict, 그리고 async/await로 I/O 작업을 동시에 처리하는 원리까지 정리했습니다. 이 시리즈의 마지막 편입니다."
---

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 11편 클로저와 데코레이터](/python/python-grammar-11-closures-decorators/) · **12편 · 타입 힌트와 비동기** · [시리즈 전체 보기](/categories/#python)

안녕하세요! 드디어 **12편, 마지막 편**입니다. 오늘은 **타입 힌트**와 **비동기 프로그래밍**을 다룹니다.

이 둘은 서로 다른 주제처럼 보이지만, 공통점이 있습니다. **"코드가 어떤 일을 하는지 더 분명하게 만드는 도구"** 라는 점입니다. 타입 힌트는 "이 함수는 무엇을 받고 무엇을 돌려주는가"를 적어 두고, 비동기는 "이 작업은 기다리는 시간이 길다"는 사실을 코드에 드러냅니다.

파이썬은 타입을 강제하지 않습니다. 그래서 타입 힌트는 **런타임에 아무것도 바꾸지 않습니다.** 대신 편집기의 자동 완성, 정적 검사 도구(mypy, pyright), 그리고 코드를 읽는 동료(미래의 나 포함)에게 큰 도움을 줍니다. 실무 코드, 특히 여러 사람이 함께 쓰는 코드에서는 사실상 표준입니다.

---

## 1. 타입 힌트란 무엇인가

```python
def add(a: int, b: int) -> int:
    return a + b

print(add(3, 4))       # 7
```

`a: int`는 "a는 정수", `-> int`는 "정수를 반환"이라는 **주석**입니다. 실행에는 영향을 주지 않습니다.

```python
print(add("3", "4"))   # 34  ← 타입 힌트를 어겨도 실행된다
```

파이썬은 `"3"`과 `"4"`를 받아 문자열을 이어 붙였습니다. 타입 힌트는 **강제가 아니라 약속**입니다. 이 약속을 검사해 주는 도구가 `mypy`, `pyright`, `pyre` 같은 정적 타입 검사기입니다.

### 타입 힌트의 세 가지 이점

1. **편집기 자동 완성**: `user.`을 입력하면 필드 목록이 뜹니다.
2. **버그 조기 발견**: `mypy`가 "여기서 `None`일 수 있습니다"를 알려 줍니다.
3. **문서화**: 함수 시그니처만 봐도 사용법을 알 수 있습니다.

특히 6편에서 본 "기본값 함정"이나 "모든 경로에 return이 없는 함수" 같은 실수를 정적 검사가 미리 잡아 줍니다.

---

## 2. 기본 타입 표기

```python
name: str = "인구"
age: int = 46
height: float = 175.5
is_admin: bool = False
tags: list[str] = ["python", "blog"]
scores: dict[str, int] = {"국어": 90, "수학": 85}
point: tuple[int, int] = (3, 4)
```

> 💡 `list[str]`, `dict[str, int]` 같은 표기는 **파이썬 3.9 이상**에서 동작합니다. 3.8 이하에서는 `from typing import List, Dict`를 쓰고 `List[str]`처럼 대문자를 사용해야 합니다. 이 글은 3.10+ 기준입니다.

### 함수의 타입

```python
def greet(name: str, times: int = 1) -> str:
    return f"안녕하세요, {name}님! " * times

print(greet("인구", 2))
```

```text
안녕하세요, 인구님! 안녕하세요, 인구님! 
```

반환값이 없으면 `-> None`을 씁니다.

```python
def log(message: str) -> None:
    print(message)
```

### 컬렉션의 중첩

```python
def average(values: list[float]) -> float:
    return sum(values) / len(values)

def group_by_team(records: list[tuple[str, str]]) -> dict[str, list[str]]:
    result: dict[str, list[str]] = {}
    for name, team in records:
        result.setdefault(team, []).append(name)
    return result

print(average([80, 90, 100]))       # 90.0
print(group_by_team([("김", "A"), ("이", "B"), ("박", "A")]))
```

```text
90.0
{'A': ['김', '박'], 'B': ['이']}
```

`dict[str, list[str]]`처럼 중첩되면 읽기 어려워집니다. 이럴 때는 타입 별칭(alias)을 씁니다.

```python
TeamMap = dict[str, list[str]]

def group_by_team(records: list[tuple[str, str]]) -> TeamMap:
    ...
```

### `from __future__ import annotations`

3.7~3.9에서는 `list[str]`을 그대로 쓰면 런타임 오류가 날 수 있습니다. 파일 맨 위에 다음 한 줄을 넣으면 **모든 타입 힌트가 문자열처럼 지연 평가**되어 버전 문제를 피할 수 있습니다.

```python
from __future__ import annotations

def f(x: list[str]) -> dict[str, int]:
    return {s: len(s) for s in x}
```

3.10+에서는 필수는 아니지만, 순환 참조 타입을 다룰 때 여전히 유용합니다.

---

## 3. `Optional`, `Union`, `|`

"값이 없을 수도 있다"는 `Optional`, "둘 중 하나"는 `Union`입니다.

```python
from typing import Optional, Union

def find_user(user_id: int) -> Optional[str]:
    if user_id == 1:
        return "인구"
    return None

def parse(value: Union[int, str]) -> str:
    return str(value)

print(find_user(1))     # 인구
print(find_user(2))     # None
print(parse(42))        # 42
```

3.10부터는 `|`로 짧게 씁니다.

```python
def find_user(user_id: int) -> str | None:
    return "인구" if user_id == 1 else None

def parse(value: int | str) -> str:
    return str(value)

Number = int | float
print(parse(3.14))      # 3.14
```

`Optional[str]`은 `str | None`과 같은 뜻입니다. **`Optional`은 "선택적 인자"가 아니라 "`None`일 수 있음"** 이라는 점을 기억하세요.

### `None` 검사를 잊지 마세요

```python
def get_name(user_id: int) -> str | None:
    return None if user_id != 1 else "인구"

name = get_name(2)
# print(name.upper())     # AttributeError: 'NoneType' object has no attribute 'upper'

if name is not None:
    print(name.upper())     # ← 이렇게 검사 후 사용
```

mypy는 이 검사가 없으면 "Item `None` of `str | None` has no attribute `upper`"라고 알려 줍니다. 타입 힌트의 진짜 가치는 이런 **런타임 오류를 미리 잡는 것**입니다.

---

## 4. `Any`, `Literal`, `TypedDict`

### `Any`: 검사를 포기

```python
from typing import Any

def log(value: Any) -> None:
    print(value)
```

`Any`는 모든 타입과 호환됩니다. 편하지만 **타입 검사의 이점을 포기**하는 것이므로, 정말 타입을 모를 때만 쓰세요. `Any`가 많아지면 타입 힌트를 쓰는 의미가 줄어듭니다.

### `Literal`: 정해진 값만

```python
from typing import Literal

def set_level(level: Literal["debug", "info", "error"]) -> None:
    print(f"레벨: {level}")

set_level("info")       # 레벨: info
# set_level("warning")  # mypy: Argument 1 has incompatible type
```

문자열 상수를 다룰 때 오타를 잡아 줍니다.

### `TypedDict`: 딕셔너리의 구조

```python
from typing import TypedDict

class User(TypedDict):
    name: str
    age: int

def greet(user: User) -> str:
    return f"{user['name']}님, {user['age']}세"

user: User = {"name": "인구", "age": 46}
print(greet(user))       # 인구님, 46세
```

JSON 응답처럼 딕셔너리로 다루는 데이터에 구조를 붙일 수 있습니다. `user["name"]`의 오타를 mypy가 잡아 줍니다.

### `Protocol`: 구조적 타이핑

"이 메서드가 있으면 이 타입이다"라는 **덕 타이핑**을 타입 시스템으로 표현합니다.

```python
from typing import Protocol

class Speaker(Protocol):
    def speak(self) -> str: ...

class Dog:
    def speak(self) -> str:
        return "멍멍"

class Robot:
    def speak(self) -> str:
        return "삐빅"

def announce(speaker: Speaker) -> None:
    print(speaker.speak())

announce(Dog())      # 멍멍
announce(Robot())    # 삐빅
```

`Dog`와 `Robot`은 `Speaker`를 상속하지 않았는데도 통과합니다. **메서드 모양이 맞으면 같은 타입**으로 보는 것이 `Protocol`입니다. 상속 없이 인터페이스를 표현할 수 있어, 외부 라이브러리 타입에도 적용할 수 있습니다.

### 제네릭: `TypeVar`

입력과 출력의 타입 관계를 표현할 때 씁니다.

```python
from typing import TypeVar

T = TypeVar("T")

def first(items: list[T]) -> T:
    return items[0]

print(first([1, 2, 3]))          # 1
print(first(["a", "b"]))         # a
```

`first`는 "리스트의 요소 타입과 같은 타입을 반환"한다는 것을 표현합니다. 3.12+에서는 `def first[T](items: list[T]) -> T:` 문법도 있습니다.

### `Callable`

```python
from typing import Callable

def apply(func: Callable[[int, int], int], a: int, b: int) -> int:
    return func(a, b)

def add(x: int, y: int) -> int:
    return x + y

def mul(x: int, y: int) -> int:
    return x * y

print(apply(add, 3, 4))     # 7
print(apply(mul, 3, 4))     # 12
```

`Callable[[인자 타입들], 반환 타입]` 형태입니다. 6편의 "함수를 인자로 받는 함수"에 타입을 붙인 것입니다.

---

## 5. 정적 검사 도구: mypy

타입 힌트는 도구와 함께 써야 빛이 납니다. 가장 널리 쓰이는 것이 `mypy`입니다.

```bash
python -m pip install mypy
mypy app.py
```

```python
# sample.py
def add(a: int, b: int) -> int:
    return a + b

add("3", "4")
```

```text
sample.py:4: error: Argument 1 to "add" has incompatible type "str"; expected "int"  [arg-type]
Found 1 error in 1 file (checked 1 source file)
```

VS Code에서는 Pylance(pyright 기반)가 저장할 때마다 검사해 줍니다. 편집기에서 빨간 밑줄이 뜨는 것이 바로 이 검사입니다.

### 점진적으로 도입하기

처음부터 모든 파일에 엄격한 타입을 붙이면 스트레스가 큽니다. 보통은 이렇게 진행합니다.

1. 새로 작성하는 함수부터 타입을 붙인다.
2. `mypy`를 CI에 넣고, 기존 오류는 `# type: ignore`로 표시한다.
3. `--strict` 옵션을 켜고 조금씩 정리한다.

```python
result = legacy_function()  # type: ignore[no-untyped-call]
```

`# type: ignore`는 임시 방편입니다. 남발하면 타입 검사의 의미가 사라지므로, 이유를 함께 적어 두세요.

### `@dataclass`와 궁합

9편의 `@dataclass`는 타입 힌트를 기반으로 동작합니다.

```python
from dataclasses import dataclass

@dataclass
class Order:
    item: str
    quantity: int
    price: int

    @property
    def total(self) -> int:
        return self.quantity * self.price

order = Order("노트북", 2, 1_500_000)
print(order.total)     # 3000000
```

타입 힌트를 쓰면 `@dataclass`의 필드를 자동으로 인식하고, `__init__`의 시그니처도 정확해집니다.

---

## 6. 비동기 프로그래밍: 왜 필요한가

지금까지 작성한 코드는 **동기(synchronous)** 입니다. 한 줄이 끝나야 다음 줄이 실행됩니다.

```python
import time

def download(name, seconds):
    print(f"{name} 시작")
    time.sleep(seconds)        # 이 시간 동안 아무것도 못 함
    print(f"{name} 완료")

download("A", 1)
download("B", 1)
download("C", 1)
```

```text
A 시작
A 완료
B 시작
B 완료
C 시작
C 완료
```

총 3초가 걸립니다. 그런데 `sleep` 동안 CPU는 아무 일도 하지 않습니다. **기다리는 시간이 아깝습니다.**

비동기는 "기다리는 동안 다른 일을 하자"는 발상입니다.

```python
import asyncio

async def download(name, seconds):
    print(f"{name} 시작")
    await asyncio.sleep(seconds)     # 기다리는 동안 제어권을 넘김
    print(f"{name} 완료")

async def main():
    await asyncio.gather(
        download("A", 1),
        download("B", 1),
        download("C", 1),
    )

asyncio.run(main())
```

```text
A 시작
B 시작
C 시작
A 완료
B 완료
C 완료
```

세 작업이 **동시에 시작**되어 총 1초 만에 끝납니다.

### `async`/`await`의 규칙

| 키워드 | 의미 |
|---|---|
| `async def` | 코루틴 함수를 정의 |
| `await` | 코루틴이 끝날 때까지 기다리되, 그동안 다른 작업에 제어권을 넘김 |
| `asyncio.run()` | 이벤트 루프를 만들고 코루틴 실행 |
| `asyncio.gather()` | 여러 코루틴을 동시에 실행 |

중요한 점은 **`await`를 만나야** 다른 작업이 실행된다는 것입니다. 아래 코드는 동시에 실행되지 않습니다.

```python
async def main():
    await download("A", 1)      # A가 끝날 때까지 기다림
    await download("B", 1)      # 그 다음 B
```

`await`를 연달아 쓰면 순차 실행입니다. 동시 실행은 `gather`나 `Task`로 만듭니다.

```python
async def main():
    task_a = asyncio.create_task(download("A", 1))
    task_b = asyncio.create_task(download("B", 1))
    await task_a
    await task_b
```

---

## 7. 비동기 실전 패턴

### ① 결과 모으기

```python
import asyncio

async def fetch(name, delay):
    await asyncio.sleep(delay)
    return f"{name}: {delay}초"

async def main():
    results = await asyncio.gather(
        fetch("A", 0.3),
        fetch("B", 0.1),
        fetch("C", 0.2),
    )
    print(results)

asyncio.run(main())
```

```text
['A: 0.3초', 'B: 0.1초', 'C: 0.2초']
```

`gather`는 **입력 순서대로** 결과를 돌려줍니다. 완료 순서가 아닙니다.

### ② 예외 처리

```python
import asyncio

async def risky(name):
    await asyncio.sleep(0.1)
    if name == "B":
        raise ValueError(f"{name} 실패")
    return name

async def main():
    results = await asyncio.gather(
        risky("A"), risky("B"), risky("C"),
        return_exceptions=True,
    )
    for r in results:
        print(type(r).__name__, r)

asyncio.run(main())
```

```text
str A
ValueError B 실패
str C
```

`return_exceptions=True`를 주면 예외가 결과로 담겨, 나머지 작업이 취소되지 않습니다. 기본값(`False`)이면 첫 예외가 `gather` 밖으로 던져집니다.

### ③ 시간 제한

```python
import asyncio

async def slow():
    await asyncio.sleep(5)
    return "완료"

async def main():
    try:
        result = await asyncio.wait_for(slow(), timeout=1)
        print(result)
    except asyncio.TimeoutError:
        print("시간 초과")

asyncio.run(main())
```

```text
시간 초과
```

### ④ 동기 함수를 비동기 안에서 실행

`async def` 안에서 `time.sleep()`이나 무거운 CPU 작업을 호출하면 **이벤트 루프 전체가 멈춥니다.** 이때는 `asyncio.to_thread()`로 별도 스레드에 넘깁니다.

```python
import asyncio
import time

def blocking_io():
    time.sleep(1)          # 블로킹 호출
    return "완료"

async def main():
    result = await asyncio.to_thread(blocking_io)
    print(result)

asyncio.run(main())
```

파일 읽기, DB 드라이버, `requests`처럼 **동기 라이브러리**를 비동기 코드에서 쓸 때 이 방법을 씁니다. 가능하면 `aiohttp`, `httpx`, `asyncpg`처럼 비동기를 지원하는 라이브러리를 쓰는 편이 좋습니다.

---

## 8. 동시성 vs 병렬성, 언제 비동기를 쓰나

| 구분 | 동시성(concurrency) | 병렬성(parallelism) |
|---|---|---|
| 의미 | 여러 작업을 번갈아 처리 | 여러 CPU에서 동시에 처리 |
| 도구 | `asyncio`, 스레드 | `multiprocessing` |
| 적합한 작업 | I/O 대기 (네트워크, 파일, DB) | CPU 계산 (이미지 처리, 대량 연산) |

비동기는 **I/O 바운드** 작업에 효과적입니다. 네트워크 요청 100개를 보내는 일은 CPU를 거의 쓰지 않고 기다리는 시간이 대부분이기 때문입니다.

반대로 **CPU 바운드** 작업(예: 1억 번 연산)은 `asyncio`로 빨라지지 않습니다. CPU는 어차피 하나이므로, 그럴 때는 `multiprocessing`이나 `concurrent.futures.ProcessPoolExecutor`를 씁니다.

```python
# CPU 바운드: 비동기로 해도 빨라지지 않는다
async def compute():
    total = 0
    for i in range(10_000_000):
        total += i
    return total
```

### 비동기를 쓰면 안 되는 경우

- 스크립트가 한 번 실행되고 끝나는 단순 작업 (복잡도만 늘어남)
- 이미 동기 라이브러리로 충분히 빠른 경우
- 팀원들이 비동기에 익숙하지 않은 경우 (디버깅이 어려워짐)

비동기는 "I/O가 많고 동시에 처리할 작업이 많을 때" 쓰는 도구입니다. **무조건 비동기가 좋은 것은 아닙니다.**

---

## 9. 자주 하는 실수와 오류 해결

| 오류/증상 | 원인 | 해결 |
|---|---|---|
| `SyntaxError: 'await' outside function` | `async def` 밖에서 `await` | `async def` 안에서 사용 |
| `RuntimeWarning: coroutine 'f' was never awaited` | 코루틴을 호출만 하고 await 안 함 | `await f()` 또는 `asyncio.run()` |
| `TypeError: object int can't be used in 'await' expression` | 일반 함수에 `await` | `async def`로 변경 |
| `RuntimeError: asyncio.run() cannot be called from a running event loop` | 이벤트 루프 안에서 `run()` | `await` 사용, 주피터는 `await main()` |
| 비동기인데 빨라지지 않음 | `await`를 순차로 나열, 블로킹 호출 | `gather`, `to_thread` |
| `asyncio.TimeoutError` | 제한 시간 초과 | `wait_for`, 타임아웃 조정 |
| `AttributeError: 'coroutine' object has no attribute ...` | await 없이 코루틴 사용 | `await` 추가 |
| mypy: `Item "None" ... has no attribute` | `Optional`인데 검사 안 함 | `if x is not None` |
| mypy: `Missing return statement` | 모든 경로에 return 없음 | 누락 경로에 `return` 추가 |
| `list[str]`이 3.8에서 오류 | 제네릭 문법 미지원 | `from typing import List` 또는 `from __future__ import annotations` |

### 코루틴을 await하지 않으면

```python
import asyncio

async def hello():
    return "안녕"

async def main():
    hello()          # ❌ await 없음
    print("끝")

asyncio.run(main())
```

```text
끝
RuntimeWarning: coroutine 'hello' was never awaited
```

`hello()`는 코루틴 객체를 만들 뿐 실행하지 않습니다. `await hello()`로 실행해야 합니다. 이 경고는 조용히 지나가기 쉬우니, 경고를 켜 두세요.

### 이벤트 루프 안에서 `asyncio.run()`을 부르면

주피터 노트북이나 이미 비동기로 실행 중인 프레임워크 안에서는 `asyncio.run()`이 오류를 냅니다.

```python
# 주피터 노트북에서는
await main()        # ✅

# 스크립트에서는
asyncio.run(main())  # ✅
```

---

## 10. 스스로 점검하기

### 연습 1 — 타입 힌트 붙이기

다음 함수에 타입 힌트를 붙이세요.

```python
def count_words(text):
    words = text.split()
    counts = {}
    for w in words:
        counts[w] = counts.get(w, 0) + 1
    return counts
```

**정답**

```python
def count_words(text: str) -> dict[str, int]:
    words = text.split()
    counts: dict[str, int] = {}
    for w in words:
        counts[w] = counts.get(w, 0) + 1
    return counts
```

### 연습 2 — `Optional` 처리

사용자 이름을 찾는 함수를 작성하세요. 없으면 `None`을 반환하고, 호출하는 쪽에서는 `None` 검사 후 출력하세요.

**정답**

```python
def find_name(user_id: int) -> str | None:
    users = {1: "인구", 2: "영희"}
    return users.get(user_id)

for uid in [1, 3]:
    name = find_name(uid)
    if name is not None:
        print(f"{uid}: {name}")
    else:
        print(f"{uid}: 사용자 없음")
```

```text
1: 인구
3: 사용자 없음
```

### 연습 3 — 동시 요청

`fetch(name, delay)` 코루틴을 만들어 세 개를 `asyncio.gather`로 동시에 실행하고, 걸린 시간을 출력하세요.

**정답**

```python
import asyncio
import time

async def fetch(name: str, delay: float) -> str:
    await asyncio.sleep(delay)
    return f"{name} 완료"

async def main() -> None:
    start = time.perf_counter()
    results = await asyncio.gather(
        fetch("A", 1),
        fetch("B", 1),
        fetch("C", 1),
    )
    elapsed = time.perf_counter() - start
    print(results)
    print(f"총 {elapsed:.2f}초")

asyncio.run(main())
```

```text
['A 완료', 'B 완료', 'C 완료']
총 1.00초
```

순차로 실행하면 3초가 걸리지만, `gather`로 동시에 실행하면 1초입니다.

### 연습 4 — `Protocol`로 인터페이스

`price()` 메서드를 가진 `Priced` 프로토콜을 정의하고, `Book`과 `Coffee`가 이를 만족하도록 작성하세요.

**정답**

```python
from typing import Protocol

class Priced(Protocol):
    def price(self) -> int: ...

class Book:
    def price(self) -> int:
        return 15000

class Coffee:
    def price(self) -> int:
        return 4500

def total(items: list[Priced]) -> int:
    return sum(item.price() for item in items)

print(total([Book(), Coffee(), Coffee()]))     # 24000
```

---

## 📝 마치며

12편의 핵심을 정리합니다.

- 타입 힌트는 **런타임 강제가 아니라 약속**입니다. 편집기, `mypy`, 문서화에 도움을 줍니다.
- `list[str]`, `dict[str, int]`는 3.9+, `str | None`은 3.10+입니다. 3.8 이하는 `typing`의 대문자 타입을 씁니다.
- `Optional[str]`은 "`str` 또는 `None`"이라는 뜻입니다. 사용 전에 `None` 검사를 하세요.
- `Literal`은 정해진 값, `TypedDict`는 딕셔너리 구조, `Protocol`은 상속 없는 인터페이스를 표현합니다.
- `Any`는 검사를 포기하는 것입니다. 꼭 필요할 때만 쓰세요.
- `@dataclass`는 타입 힌트를 기반으로 동작합니다.
- `async def`는 코루틴을, `await`는 "기다리는 동안 다른 일을 하라"를 뜻합니다.
- `asyncio.gather`로 여러 코루틴을 동시에 실행합니다. `await`를 연달아 쓰면 순차 실행입니다.
- 비동기는 **I/O 바운드** 작업에 효과적입니다. CPU 바운드에는 `multiprocessing`을 쓰세요.
- `async` 안에서 블로킹 호출을 하면 이벤트 루프가 멈춥니다. `asyncio.to_thread()`를 쓰세요.

---

## 🏁 12편 시리즈를 마치며

12편에 걸쳐 파이썬 문법을 기초부터 고급까지 정리했습니다. 마지막으로 전체 흐름을 다시 짚어 보겠습니다.

| 편 | 주제 | 핵심 한 줄 |
|---|---|---|
| 1 | 변수·자료형·입출력 | 변수는 이름표, `input()`은 문자열 |
| 2 | 문자열 | 불변, 슬라이싱, f-string |
| 3 | 연산자·조건문 | `and/or`는 값을 반환, 진리값 평가 |
| 4 | 반복문 | `range` 끝값 미포함, `enumerate`/`zip` |
| 5 | 자료구조 4종 | 용도와 성능이 다르다 |
| 6 | 함수·스코프 | 가변 기본값 금지, LEGB |
| 7 | 모듈·가상환경 | `__main__`, venv, `python -m pip` |
| 8 | 파일·예외 | `with open`, 좁은 `except` |
| 9 | 객체지향 | 데이터와 행동을 묶기, 합성 우선 |
| 10 | 이터레이터·제너레이터 | `yield`로 메모리 절약 |
| 11 | 클로저·데코레이터 | `@wraps`, `with`의 원리 |
| 12 | 타입 힌트·비동기 | 약속으로 버그를 줄이고, I/O를 겹치기 |

문법을 아는 것과 잘 쓰는 것은 다릅니다. 잘 쓰는 가장 빠른 방법은 **작은 프로그램을 끝까지 만들어 보는 것**입니다. 이 시리즈에서 배운 내용으로 다음 중 하나를 시도해 보세요.

1. CSV를 읽어 보고서를 만드는 스크립트 (5·8편)
2. 파일을 정리하는 CLI 도구 (7·8편)
3. 간단한 할 일 관리 클래스와 JSON 저장 (9·8편)
4. 여러 API를 동시에 호출하는 수집기 (12편)

막히면 이 시리즈의 해당 편으로 돌아오세요. 12편이 여러분의 파이썬 여정에 작은 지도가 되었으면 합니다. 긴 시리즈를 끝까지 읽어 주셔서 감사합니다! 🐍

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 11편 클로저와 데코레이터](/python/python-grammar-11-closures-decorators/) · **12편 · 타입 힌트와 비동기** · [시리즈 전체 보기](/categories/#python)

오늘도 즐거운 코딩 하세요! 😊
