---
layout: single
title: "[파이썬 문법 #11] 파이써닉 고급 문법 ②: 클로저, 데코레이터(@wraps), 컨텍스트 매니저"
classes: wide
toc: true
categories: [Python]
tags: [파이썬, Python, 파이썬문법, 클로저, 데코레이터, wraps, 컨텍스트매니저, contextlib]
excerpt: "함수가 함수를 기억하고, 함수가 함수를 감싸는 파이썬의 고급 문법을 정리했습니다. 클로저의 원리와 __closure__, @decorator가 실제로 하는 일, @wraps를 빠뜨렸을 때 생기는 문제, with 문의 __enter__/__exit__과 contextlib.contextmanager까지 예제로 확인합니다."
---

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 10편 이터레이터와 제너레이터](/python/python-grammar-10-iterators-generators/) · **11편 · 클로저와 데코레이터** · [시리즈 전체 보기](/categories/#python) · [12편 타입 힌트와 비동기 →](/python/python-grammar-12-typing-async/)

안녕하세요! 11편에서는 **클로저, 데코레이터, 컨텍스트 매니저**를 다룹니다.

이 세 가지는 파이썬 라이브러리 코드를 읽을 때 계속 나오는 개념입니다. Flask의 `@app.route`, pytest의 `@pytest.fixture`, `@property`, `@dataclass`, `with open(...)` — 모두 이번 편의 주제입니다.

겉보기에는 마법 같지만 원리는 단순합니다.

- **클로저**: 함수가 만들어질 때 주변 변수를 기억한다.
- **데코레이터**: 함수를 받아서 **새 함수로 감싸 반환**한다.
- **컨텍스트 매니저**: `with` 블록의 시작과 끝에 실행할 코드를 정의한다.

하나씩 풀어 보겠습니다.

---

## 1. 클로저: 함수가 주변 변수를 기억한다

6편에서 "함수를 반환하는 함수"를 봤습니다.

```python
def make_multiplier(n):
    def multiply(x):
        return x * n
    return multiply

double = make_multiplier(2)
triple = make_multiplier(3)

print(double(10))     # 20
print(triple(10))     # 30
```

`make_multiplier(2)`가 끝났는데도 `multiply`는 `n=2`를 기억합니다. 이렇게 **바깥 함수의 지역 변수를 기억하는 내부 함수**를 **클로저(closure)** 라고 합니다.

### 어떻게 기억할까

파이썬은 함수가 만들어질 때 참조하는 바깥 변수를 **셀(cell)** 에 담아 함수 객체에 붙여 둡니다.

```python
def make_multiplier(n):
    def multiply(x):
        return x * n
    return multiply

double = make_multiplier(2)

print(double.__closure__)              # (<cell at 0x...: int object at 0x...>,)
print(double.__closure__[0].cell_contents)   # 2
print(double.__code__.co_freevars)     # ('n',)
```

`co_freevars`가 "이 함수가 바깥에서 가져다 쓰는 이름"입니다. `__closure__`에는 그 값이 실제로 담겨 있습니다.

### 클로저로 상태 유지하기

`nonlocal`과 함께 쓰면 호출 사이에 상태를 유지할 수 있습니다.

```python
def make_counter(start=0):
    count = start

    def counter():
        nonlocal count
        count += 1
        return count

    return counter

c1 = make_counter()
c2 = make_counter(10)

print(c1(), c1(), c1())      # 1 2 3
print(c2())                  # 11
```

`c1`과 `c2`는 **각자의 `count`** 를 가집니다. 함수를 호출할 때마다 새 셀이 만들어지기 때문입니다.

### 클로저 vs 전역 변수

```python
# ❌ 전역 변수: 어디서 바뀌는지 추적하기 어렵다
count = 0

def increment():
    global count
    count += 1

# ✅ 클로저: 상태가 함수 안에 갇혀 있다
def make_counter():
    count = 0
    def increment():
        nonlocal count
        count += 1
        return count
    return increment
```

클로저를 쓰면 상태를 원하는 곳에만 노출할 수 있습니다. 객체지향의 "캡슐화"를 함수로 구현한 셈입니다.

### 늦은 바인딩 다시 보기

```python
funcs = []
for i in range(3):
    funcs.append(lambda: i)

print([f() for f in funcs])     # [2, 2, 2]
```

클로저는 **변수 자체**를 기억하고, 그 변수의 값은 호출 시점에 읽습니다. 반복이 끝난 뒤 `i`는 2이므로 모두 2가 됩니다. 기본값으로 고정하면 해결됩니다.

```python
funcs = [lambda i=i: i for i in range(3)]
print([f() for f in funcs])     # [0, 1, 2]
```

---

## 2. 데코레이터: 함수를 감싸는 함수

데코레이터는 **함수를 인자로 받아, 기능을 덧붙인 새 함수를 반환**하는 함수입니다.

```python
def say_hello():
    return "안녕하세요"

def with_exclamation(func):
    def wrapper():
        return func() + "!"
    return wrapper

greet = with_exclamation(say_hello)
print(greet())      # 안녕하세요!
```

`with_exclamation`이 데코레이터입니다. `say_hello`를 감싼 `wrapper`를 돌려줍니다. `@` 문법은 이 과정을 짧게 쓴 것입니다.

```python
@with_exclamation
def say_hello():
    return "안녕하세요"

print(say_hello())      # 안녕하세요!
```

`@with_exclamation`은 `say_hello = with_exclamation(say_hello)`와 **완전히 같습니다.** 마법이 아니라 문법 설탕(syntactic sugar)입니다.

### 인자가 있는 함수 감싸기

```python
def logged(func):
    def wrapper(*args, **kwargs):
        print(f"호출: {func.__name__}({args}, {kwargs})")
        result = func(*args, **kwargs)
        print(f"결과: {result}")
        return result
    return wrapper

@logged
def add(a, b):
    return a + b

add(3, 4)
```

```text
호출: add((3, 4), {})
결과: 7
```

`*args, **kwargs`로 원래 함수의 인자를 그대로 전달합니다. 인자 개수와 종류를 몰라도 되므로, 범용 데코레이터는 항상 이 형태로 씁니다.

### ⚠️ `@wraps`를 빠뜨리면

`wrapper`로 감싸는 순간 원래 함수의 이름·docstring이 사라집니다.

```python
def logged(func):
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper

@logged
def add(a, b):
    """두 수를 더합니다."""
    return a + b

print(add.__name__)     # wrapper  ← 원래 이름이 아님
print(add.__doc__)      # None     ← docstring도 사라짐
```

디버깅, 로그, 문서 생성, IDE 자동 완성이 모두 `__name__`을 사용하므로 문제가 됩니다. `functools.wraps`가 이 정보를 복사해 줍니다.

```python
from functools import wraps

def logged(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper

@logged
def add(a, b):
    """두 수를 더합니다."""
    return a + b

print(add.__name__)     # add
print(add.__doc__)      # 두 수를 더합니다.
```

**직접 만드는 데코레이터에는 항상 `@wraps(func)`를 붙이세요.** 예외 없이 이 규칙을 지키면 됩니다.

---

## 3. 인자가 있는 데코레이터

"몇 번 재시도할지"처럼 데코레이터에 옵션을 주려면 함수를 세 겹으로 씁니다.

```python
from functools import wraps
import time

def retry(times=3, delay=0.1):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            last_error = None
            for attempt in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    last_error = e
                    print(f"{attempt}번째 실패: {e}")
                    time.sleep(delay)
            raise last_error
        return wrapper
    return decorator

@retry(times=3, delay=0)
def unstable():
    print("시도")
    raise ValueError("일시적 오류")

try:
    unstable()
except ValueError as e:
    print(f"최종 실패: {e}")
```

```text
시도
1번째 실패: 일시적 오류
시도
2번째 실패: 일시적 오류
시도
3번째 실패: 일시적 오류
최종 실패: 일시적 오류
```

구조를 정리하면 이렇습니다.

```text
retry(times=3)          → decorator 반환
decorator(func)         → wrapper 반환
wrapper(*args)          → 실제 func 호출
```

`@retry`처럼 괄호 없이 쓰면 `decorator`가 아니라 `retry` 자체가 함수를 받게 되어 오류가 납니다. **인자가 있는 데코레이터는 괄호가 필수**입니다.

```python
@retry()        # ✅ 괄호 있음
def f(): ...

# @retry        # ❌ decorator가 func로 들어가 버림
# def f(): ...
```

---

## 4. 실전 데코레이터

### ① 실행 시간 측정

```python
from functools import wraps
import time

def timer(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__}: {elapsed:.4f}초")
        return result
    return wrapper

@timer
def slow_sum(n):
    return sum(range(n))

print(slow_sum(1_000_000))
```

```text
slow_sum: 0.0147초
499999500000
```

(시간은 환경에 따라 달라집니다.)

더 정확한 벤치마크가 필요하면 `timeit` 모듈을 쓰세요.

### ② 로깅

```python
from functools import wraps

def log_calls(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"[호출] {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@log_calls
def save(name):
    print(f"{name} 저장 완료")

save("보고서")
```

```text
[호출] save
보고서 저장 완료
```

### ③ 권한 검사

```python
from functools import wraps

def require_admin(func):
    @wraps(func)
    def wrapper(user, *args, **kwargs):
        if not user.get("is_admin"):
            raise PermissionError("관리자만 접근할 수 있습니다")
        return func(user, *args, **kwargs)
    return wrapper

@require_admin
def delete_all(user):
    return "전체 삭제 완료"

print(delete_all({"name": "인구", "is_admin": True}))   # 전체 삭제 완료

try:
    delete_all({"name": "영희", "is_admin": False})
except PermissionError as e:
    print(e)     # 관리자만 접근할 수 있습니다
```

### ④ 결과 캐싱

표준 라이브러리의 `functools.lru_cache`가 이미 있습니다.

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)

print(fib(50))          # 12586269025
print(fib.cache_info()) # CacheInfo(hits=48, misses=51, maxsize=None, currsize=51)
```

직접 캐싱 데코레이터를 만들 수도 있지만, 검증된 표준 도구를 쓰는 편이 안전합니다.

### 데코레이터를 클래스로 만들기

함수 대신 `__call__`을 구현한 클래스도 데코레이터로 쓸 수 있습니다.

```python
class CountCalls:
    def __init__(self, func):
        self.func = func
        self.calls = 0

    def __call__(self, *args, **kwargs):
        self.calls += 1
        print(f"{self.func.__name__} 호출 {self.calls}회")
        return self.func(*args, **kwargs)

@CountCalls
def hello():
    return "안녕"

print(hello())     # hello 호출 1회 → 안녕
print(hello())     # hello 호출 2회 → 안녕
```

클래스 데코레이터는 상태를 인스턴스 속성으로 관리할 수 있어, 복잡한 데코레이터에 적합합니다. 다만 `functools.wraps`가 자동 적용되지 않으므로 `__name__` 같은 메타데이터는 직접 다뤄야 합니다.

---

## 5. 컨텍스트 매니저: `with` 문의 원리

8편에서 `with open(...)`을 배웠습니다. `with`는 **`__enter__`와 `__exit__`을 가진 객체**에서 동작합니다.

```python
class Timer:
    def __enter__(self):
        import time
        self.start = time.perf_counter()
        return self          # as 뒤에 바인딩될 값

    def __exit__(self, exc_type, exc_value, traceback):
        import time
        elapsed = time.perf_counter() - self.start
        print(f"소요 시간: {elapsed:.4f}초")
        return False         # False면 예외를 그대로 전파

with Timer():
    total = sum(range(1_000_000))
print(total)
```

```text
소요 시간: 0.0145초
499999500000
```

`__exit__`은 세 인자를 받습니다.

| 인자 | 의미 |
|---|---|
| `exc_type` | 예외 클래스 (없으면 `None`) |
| `exc_value` | 예외 객체 |
| `traceback` | 트레이스백 |

`__exit__`이 `True`를 반환하면 **예외를 삼킵니다.** `False`나 `None`이면 예외가 밖으로 전파됩니다.

```python
class Suppress:
    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_value, tb):
        if exc_type is ZeroDivisionError:
            print("0으로 나누는 오류는 무시합니다")
            return True        # 예외를 삼킴
        return False

with Suppress():
    print(1 / 0)
print("계속 실행")
```

```text
0으로 나누는 오류는 무시합니다
계속 실행
```

예외를 삼키는 것은 신중해야 합니다. 정말 복구 가능한 예외만 삼키고, 그 이유를 코드에 남기세요.

### 파일을 다루는 컨텍스트 매니저 직접 만들기

```python
class JsonFile:
    def __init__(self, path, mode="r"):
        self.path = path
        self.mode = mode
        self.file = None

    def __enter__(self):
        self.file = open(self.path, self.mode, encoding="utf-8")
        return self.file

    def __exit__(self, exc_type, exc_value, tb):
        if self.file:
            self.file.close()
        return False

with JsonFile("config.json") as f:
    content = f.read()
    print(len(content))
```

이렇게 하면 예외가 나도 파일이 닫힙니다. 8편의 `with open`이 정확히 이 원리입니다.

---

## 6. `contextlib.contextmanager`: 더 짧게

클래스로 `__enter__`/`__exit__`을 만드는 대신, 제너레이터로 컨텍스트 매니저를 만들 수 있습니다.

```python
from contextlib import contextmanager
import time

@contextmanager
def timer(label=""):
    start = time.perf_counter()
    try:
        yield                 # with 블록 본문이 여기서 실행됨
    finally:
        elapsed = time.perf_counter() - start
        print(f"{label} {elapsed:.4f}초")

with timer("합계 계산:"):
    total = sum(range(1_000_000))
print(total)
```

```text
합계 계산: 0.0138초
499999500000
```

`yield` 앞이 `__enter__`, 뒤가 `__exit__`에 해당합니다. `try/finally`로 감싸면 예외가 나도 정리 코드가 실행됩니다.

### 예외 처리도 가능

```python
from contextlib import contextmanager

@contextmanager
def ignore_zero_division():
    try:
        yield
    except ZeroDivisionError:
        print("0으로 나누기 무시")

with ignore_zero_division():
    print(1 / 0)
print("끝")
```

```text
0으로 나누기 무시
끝
```

`yield` 지점에서 예외가 발생하면 `contextmanager`가 그것을 제너레이터 안으로 던져 줍니다. 그래서 `except`로 잡을 수 있습니다. 단, **`yield`를 두 번 이상 쓰면 안 됩니다.** 한 번만 허용됩니다.

### `contextlib`의 유용한 도구들

| 도구 | 용도 |
|---|---|
| `contextmanager` | 제너레이터로 컨텍스트 매니저 생성 |
| `suppress(Exception)` | 특정 예외 무시 |
| `redirect_stdout(file)` | 표준 출력을 파일로 |
| `ExitStack()` | 여러 자원을 동적으로 관리 |
| `closing(obj)` | `close()`를 자동 호출 |

```python
from contextlib import suppress

with suppress(FileNotFoundError):
    open("없는파일.txt")
print("계속 진행")
```

```text
계속 진행
```

`try/except FileNotFoundError: pass`보다 짧고 의도가 분명합니다.

---

## 7. 자주 하는 실수와 오류 해결

| 오류/증상 | 원인 | 해결 |
|---|---|---|
| `TypeError: 'NoneType' object is not callable` | 데코레이터가 함수를 반환하지 않음 | `return wrapper` 확인 |
| `add.__name__`이 `wrapper` | `@wraps` 누락 | `@wraps(func)` 추가 |
| `TypeError: decorator() takes 1 positional argument but 2 were given` | 인자 있는 데코레이터에 괄호 누락 | `@retry()`처럼 호출 |
| `TypeError: wrapper() takes 0 positional arguments` | `*args, **kwargs` 누락 | 감싸는 함수에 인자 전달 |
| 데코레이터를 두 번 적용했는데 순서가 이상함 | 아래에서 위로 적용됨 | `@a` `@b`는 `a(b(func))` |
| `with`에서 `AttributeError: __enter__` | 컨텍스트 매니저가 아님 | `__enter__`/`__exit__` 구현 |
| `__exit__`에서 예외가 사라짐 | `return True`로 삼킴 | 의도한 예외만 삼키기 |
| `RuntimeError: generator didn't yield` | `@contextmanager` 함수에 `yield` 없음 | `yield` 추가 |
| `RuntimeError: generator didn't stop` | `yield`를 두 번 사용 | `yield` 하나만 |
| 클로저 변수가 예상과 다름 | 늦은 바인딩 | 기본값으로 고정, `nonlocal` 확인 |
| `NameError: free variable referenced before assignment` | `nonlocal` 누락 | `nonlocal` 선언 |

### 데코레이터는 아래에서 위로 적용됩니다

```python
@a
@b
def f():
    pass

# f = a(b(f))
```

`b`가 먼저 적용되고, 그 결과를 `a`가 감쌉니다. 실행 순서는 반대(`a`의 전처리 → `b`의 전처리 → 본문)라는 점도 함께 기억하세요.

### 클로저에서 `nonlocal`을 빠뜨리면

```python
def make_counter():
    count = 0
    def counter():
        count += 1      # ❌ UnboundLocalError
        return count
    return counter
```

`count += 1`은 대입이므로 `count`가 지역 변수로 결정됩니다. 바깥 변수를 수정하려면 `nonlocal count`가 필요합니다.

---

## 8. 스스로 점검하기

### 연습 1 — 곱셈 클로저

`make_power(n)`을 만들어 `n제곱`을 계산하는 함수를 반환하세요. `square = make_power(2)`일 때 `square(5)`는 25여야 합니다.

**정답**

```python
def make_power(n):
    def power(x):
        return x ** n
    return power

square = make_power(2)
cube = make_power(3)
print(square(5))     # 25
print(cube(2))       # 8
```

### 연습 2 — 호출 횟수 데코레이터

함수가 호출된 횟수를 출력하는 `@count_calls` 데코레이터를 `@wraps`와 함께 작성하세요.

**정답**

```python
from functools import wraps

def count_calls(func):
    calls = 0

    @wraps(func)
    def wrapper(*args, **kwargs):
        nonlocal calls
        calls += 1
        print(f"{func.__name__} {calls}번째 호출")
        return func(*args, **kwargs)

    return wrapper

@count_calls
def hello(name):
    return f"안녕, {name}"

print(hello("인구"))
print(hello("영희"))
```

```text
hello 1번째 호출
안녕, 인구
hello 2번째 호출
안녕, 영희
```

### 연습 3 — 컨텍스트 매니저로 임시 폴더

`@contextmanager`로 임시 폴더를 만들고, 블록이 끝나면 삭제하는 `temp_dir()`을 작성하세요.

**정답**

```python
import shutil
import tempfile
from contextlib import contextmanager
from pathlib import Path

@contextmanager
def temp_dir():
    path = Path(tempfile.mkdtemp())
    try:
        yield path
    finally:
        shutil.rmtree(path)

with temp_dir() as d:
    (d / "test.txt").write_text("임시 파일", encoding="utf-8")
    print((d / "test.txt").read_text(encoding="utf-8"))   # 임시 파일

print(d.exists())     # False
```

### 연습 4 — 예외 삼키기

`@contextmanager`로 `ok_or_ignore`를 만들어, `ValueError`는 무시하고 다른 예외는 그대로 전파하도록 하세요.

**정답**

```python
from contextlib import contextmanager

@contextmanager
def ok_or_ignore():
    try:
        yield
    except ValueError as e:
        print(f"무시: {e}")

with ok_or_ignore():
    int("abc")

try:
    with ok_or_ignore():
        raise TypeError("이건 전파")
except TypeError as e:
    print(f"전파됨: {e}")
```

```text
무시: invalid literal for int() with base 10: 'abc'
전파됨: 이건 전파
```

---

## 📝 마치며

11편의 핵심을 정리합니다.

- **클로저**는 바깥 함수의 변수를 기억하는 내부 함수입니다. `__closure__`와 `co_freevars`로 확인할 수 있습니다.
- 상태를 유지하려면 `nonlocal`을 씁니다. 늦은 바인딩은 기본값으로 고정하세요.
- **데코레이터**는 함수를 받아 새 함수를 반환합니다. `@decorator`는 `f = decorator(f)`의 문법 설탕입니다.
- 감싸는 함수에는 `*args, **kwargs`를 쓰고, **`@wraps(func)`를 반드시 붙이세요.**
- 인자가 있는 데코레이터는 세 겹 구조이며, 사용할 때 괄호가 필요합니다.
- 데코레이터는 **아래에서 위로** 적용됩니다.
- **컨텍스트 매니저**는 `__enter__`/`__exit__`을 가진 객체입니다. `__exit__`이 `True`를 반환하면 예외를 삼킵니다.
- `@contextmanager`와 `yield`로 더 짧게 만들 수 있습니다. `yield`는 한 번만, `try/finally`로 정리하세요.
- `contextlib.suppress`는 특정 예외를 무시할 때 `try/except: pass`보다 명확합니다.

다음 12편에서는 **타입 힌트와 비동기 프로그래밍**을 다룹니다. `typing`의 기본 타입, `Optional`/`Union`/`Protocol`, `mypy` 같은 정적 검사 도구, 그리고 `async`/`await`로 I/O를 동시에 처리하는 법까지 정리합니다. 이 시리즈의 마지막 편입니다.

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 10편 이터레이터와 제너레이터](/python/python-grammar-10-iterators-generators/) · **11편 · 클로저와 데코레이터** · [시리즈 전체 보기](/categories/#python) · [12편 타입 힌트와 비동기 →](/python/python-grammar-12-typing-async/)

오늘도 즐거운 코딩 하세요! 😊
