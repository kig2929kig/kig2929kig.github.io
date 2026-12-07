---
layout: single
title: "[파이썬 문법 #06] 함수와 스코프: 매개변수, *args/**kwargs, lambda, LEGB 규칙"
classes: wide
toc: true
categories: [Python]
tags: [파이썬, Python, 파이썬문법, 함수, 스코프, lambda, args, kwargs, LEGB]
excerpt: "함수는 코드를 재사용하는 도구이자, 프로그램을 읽기 좋게 나누는 경계입니다. 기본값 인자의 함정, *args와 **kwargs, lambda의 한계, LEGB 규칙으로 변수 범위를 이해하는 방법까지 정리했습니다."
---

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 5편 자료구조 4종](/python/python-grammar-05-data-structures/) · **6편 · 함수와 스코프** · [시리즈 전체 보기](/categories/#python) · [7편 모듈과 가상환경 →](/python/python-grammar-07-modules-packages-venv/)

안녕하세요! 6편에서는 **함수와 스코프**를 다룹니다.

함수는 "같은 코드를 두 번 쓰지 않기 위한 도구"로 배우지만, 실무에서 함수의 진짜 가치는 다릅니다. **이름을 붙여 의도를 드러내고, 프로그램을 읽을 수 있는 크기로 쪼개는 것**입니다. 잘 나눈 함수 10개는 주석 100줄보다 이해하기 쉽습니다.

이번 편은 세 부분입니다. ① 함수를 정의하고 호출하는 정확한 규칙, ② `*args`/`**kwargs`와 `lambda` 같은 유연한 도구, ③ **LEGB 규칙**으로 변수의 범위를 이해하는 것입니다. 특히 기본값 인자와 스코프는 파이썬에서 가장 조용히 틀리는 부분이니, 예제를 직접 실행해 보시길 권합니다.

---

## 1. 함수의 기본형

```python
def greet(name):
    """이름을 받아 인사말을 돌려줍니다."""
    return f"안녕하세요, {name}님!"

message = greet("인구")
print(message)
```

```text
안녕하세요, 인구님!
```

구성 요소는 네 가지입니다.

| 부분 | 설명 |
|---|---|
| `def` | 함수 정의 시작 |
| `greet` | 함수 이름 (동사로 시작하면 읽기 좋음) |
| `(name)` | 매개변수(parameter) 목록 |
| `return` | 반환값. 없으면 `None` |

함수 이름은 소문자와 밑줄을 씁니다(`get_user_name`). `greet()`처럼 괄호를 붙여야 **호출**이고, `greet`만 쓰면 함수 객체 자체를 가리킵니다.

```python
print(greet)          # <function greet at 0x...>
print(greet("인구"))   # 안녕하세요, 인구님!
```

### docstring

함수 첫 줄의 문자열은 문서화 문자열(docstring)입니다. `help()`나 편집기의 툴팁에 나타납니다.

```python
def area(width, height):
    """직사각형의 넓이를 구합니다.

    Args:
        width: 가로 길이
        height: 세로 길이

    Returns:
        가로 x 세로
    """
    return width * height

print(area(3, 4))     # 12
print(area.__doc__.splitlines()[0])   # 직사각형의 넓이를 구합니다.
```

짧은 함수라도 "무엇을 하는지" 한 줄은 남기는 습관이 좋습니다. 나중에 그 함수를 처음 보는 사람은 대부분 미래의 자신입니다.

---

## 2. 매개변수와 인자

- **매개변수(parameter)**: 함수를 정의할 때 받는 이름
- **인자(argument)**: 함수를 호출할 때 넘기는 실제 값

```python
def introduce(name, age):      # name, age는 매개변수
    print(f"{name}, {age}세")

introduce("인구", 46)           # "인구", 46은 인자
```

### 위치 인자와 키워드 인자

```python
def order(item, quantity, price):
    return f"{item} {quantity}개, {quantity * price:,}원"

# 위치 인자 (순서대로)
print(order("사과", 3, 1200))          # 사과 3개, 3,600원

# 키워드 인자 (이름으로)
print(order(price=1200, item="사과", quantity=3))   # 사과 3개, 3,600원

# 섞어 쓰기: 위치 인자가 먼저
print(order("사과", price=1200, quantity=3))        # 사과 3개, 3,600원
# order(item="사과", 3, 1200)                       # SyntaxError
```

키워드 인자는 **순서를 기억하지 않아도 되고, 읽을 때 의미가 드러난다**는 장점이 있습니다. 인자가 3개를 넘어가면 키워드를 쓰는 편이 좋습니다.

### 기본값 인자

```python
def greet(name, greeting="안녕하세요"):
    return f"{greeting}, {name}님!"

print(greet("인구"))                 # 안녕하세요, 인구님!
print(greet("인구", "반갑습니다"))     # 반갑습니다, 인구님!
print(greet("인구", greeting="좋은 아침"))  # 좋은 아침, 인구님!
```

기본값이 있는 매개변수는 **뒤쪽에** 와야 합니다.

```python
# def f(a=1, b):    # SyntaxError: non-default argument follows default argument
def f(b, a=1):
    return a + b
print(f(10))          # 11
```

### ⚠️ 가변 기본값의 함정

파이썬에서 가장 유명한 함정입니다.

```python
def add_item(item, bucket=[]):
    bucket.append(item)
    return bucket

print(add_item("사과"))     # ['사과']
print(add_item("바나나"))   # ['사과', '바나나']  ← ?
print(add_item("체리"))     # ['사과', '바나나', '체리']
```

호출할 때마다 새 리스트가 만들어질 것 같지만, **기본값은 함수가 정의될 때 한 번만 평가**되고 그 객체가 계속 재사용됩니다. 그래서 `bucket=[]`은 모든 호출이 공유하는 하나의 리스트입니다.

해결책은 `None`을 기본값으로 두고 함수 안에서 새로 만드는 것입니다.

```python
def add_item(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket

print(add_item("사과"))     # ['사과']
print(add_item("바나나"))   # ['바나나']
```

`None` 대신 `()` 같은 불변 값을 기본값으로 쓰는 방법도 있습니다. **리스트·딕셔너리·집합을 기본값으로 쓰지 않는다**는 규칙만 기억하세요.

### 기본값은 정의 시점에 평가됩니다

```python
import time

def log(message, timestamp=time.time()):
    return f"{timestamp:.0f} {message}"

print(log("첫 번째"))
time.sleep(1)
print(log("두 번째"))       # 시간이 그대로! 정의 시점의 값이 계속 쓰임
```

```text
1796654214 첫 번째
1796654214 두 번째
```

(숫자는 실행 시각에 따라 달라집니다.)

현재 시각이 필요하면 기본값을 `None`으로 두고 함수 안에서 `time.time()`을 호출하세요.

```python
def log(message, timestamp=None):
    timestamp = time.time() if timestamp is None else timestamp
    return f"{timestamp:.0f} {message}"
```

---

## 3. 반환값

### `return`은 즉시 함수를 끝냅니다

```python
def check(score):
    if score < 0:
        return "잘못된 점수"
    if score >= 60:
        return "합격"
    return "불합격"

print(check(85))     # 합격
print(check(40))     # 불합격
print(check(-1))     # 잘못된 점수
```

`return`을 만나는 순간 함수가 끝나므로, 아래 코드는 실행되지 않습니다. 이 성질을 이용해 **예외 상황을 위에서 먼저 걸러내는** 조기 반환 패턴을 씁니다.

### 반환값이 없으면 `None`

```python
def say_hello(name):
    print(f"안녕하세요, {name}님")

result = say_hello("인구")     # 안녕하세요, 인구님
print(result)                  # None
```

`print()`는 화면에 보여줄 뿐, 값을 돌려주지 않습니다. "출력"과 "반환"은 다릅니다.

```python
def add_print(a, b):
    print(a + b)        # 출력만 함

def add_return(a, b):
    return a + b        # 값을 돌려줌

x = add_print(1, 2)     # 3
y = add_return(1, 2)
print(x, y)             # None 3
```

계산 결과를 다른 곳에서 쓰려면 **반드시 `return`** 해야 합니다.

### 여러 값 반환

```python
def stats(nums):
    return min(nums), max(nums), sum(nums) / len(nums)

low, high, avg = stats([4, 8, 6])
print(low, high, avg)     # 4 8 6.0
```

쉼표로 나열하면 **튜플 하나**로 반환됩니다. 받을 때 풀어 쓰면 됩니다.

```python
result = stats([4, 8, 6])
print(result)             # (4, 8, 6.0)
print(type(result))       # <class 'tuple'>
```

---

## 4. `*args`와 `**kwargs`

인자 개수가 정해지지 않았을 때 씁니다.

```python
def total(*args):
    print(args)
    return sum(args)

print(total(1, 2, 3))          # (1, 2, 3) → 6
print(total())                 # () → 0
```

`*args`는 **위치 인자를 튜플로** 모읍니다.

```python
def introduce(*names):
    for name in names:
        print(f"안녕하세요, {name}님")

introduce("인구", "영희", "철수")
```

`**kwargs`는 **키워드 인자를 딕셔너리로** 모읍니다.

```python
def show_profile(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

show_profile(name="인구", age=46, city="서울")
```

```text
name: 인구
age: 46
city: 서울
```

### 함께 쓰는 순서

```python
def mixed(a, b=2, *args, c=3, **kwargs):
    print(f"a={a}, b={b}, args={args}, c={c}, kwargs={kwargs}")

mixed(1, 10, 20, 30, c=40, d=50)
```

```text
a=1, b=10, args=(20, 30), c=40, kwargs={'d': 50}
```

순서는 **위치 인자 → 기본값 → `*args` → 키워드 전용 → `**kwargs`** 입니다. 이 순서를 어기면 `SyntaxError`가 납니다.

### 호출할 때의 `*`와 `**` (언패킹)

정의뿐 아니라 **호출**에서도 쓸 수 있습니다.

```python
def add(a, b, c):
    return a + b + c

nums = [1, 2, 3]
print(add(*nums))          # 6  ← 리스트를 풀어서 전달

data = {"a": 1, "b": 2, "c": 3}
print(add(**data))         # 6  ← 딕셔너리를 키워드 인자로 전달
```

리스트를 함수 인자로 넘길 때 `f(lst)`와 `f(*lst)`는 완전히 다릅니다. `f(lst)`는 리스트 하나를, `f(*lst)`는 요소들을 각각 넘깁니다.

### 키워드 전용 인자

`*` 뒤에 오는 매개변수는 **반드시 키워드로만** 받을 수 있습니다. 의도를 강제할 때 유용합니다.

```python
def connect(host, *, timeout=5, retries=3):
    return f"{host} (timeout={timeout}, retries={retries})"

print(connect("db.local"))                       # db.local (timeout=5, retries=3)
print(connect("db.local", timeout=10))           # db.local (timeout=10, retries=3)
# connect("db.local", 10)                        # TypeError
```

반대로 `/` 앞의 매개변수는 **위치로만** 받을 수 있습니다(3.8+).

```python
def power(base, /, exponent):
    return base ** exponent

print(power(2, 3))         # 8
# power(base=2, exponent=3)  # TypeError: power() got some positional-only arguments passed as keyword arguments
```

표준 라이브러리 함수들에서 종종 보게 되니, 오류 메시지를 만나면 "위치 전용 인자구나" 하고 이해하면 됩니다.

---

## 5. `lambda`: 이름 없는 짧은 함수

`lambda`는 **한 줄짜리 표현식**을 함수로 만듭니다.

```python
square = lambda x: x ** 2
print(square(5))         # 25
print((lambda a, b: a + b)(3, 4))   # 7
```

문법은 `lambda 매개변수: 반환식`입니다. `return`을 쓰지 않고, 식의 결과가 자동으로 반환됩니다.

### 실무에서 가장 많이 쓰는 곳: `key`

```python
records = [("김", 28), ("이", 35), ("박", 22)]

print(sorted(records, key=lambda r: r[1]))
# [('박', 22), ('김', 28), ('이', 35)]

words = ["banana", "Apple", "cherry"]
print(sorted(words, key=lambda w: w.lower()))
# ['Apple', 'banana', 'cherry']
```

`max`, `min`에도 쓸 수 있습니다.

```python
prices = {"apple": 1200, "banana": 800, "cherry": 4500}
print(max(prices, key=lambda k: prices[k]))    # cherry
print(min(prices.items(), key=lambda kv: kv[1]))  # ('banana', 800)
```

### `map`과 `filter`

```python
nums = [1, 2, 3, 4]

print(list(map(lambda x: x * 2, nums)))          # [2, 4, 6, 8]
print(list(filter(lambda x: x % 2 == 0, nums)))  # [2, 4]
```

다만 요즘 파이썬에서는 컴프리헨션이 더 읽기 좋습니다.

```python
print([x * 2 for x in nums])            # [2, 4, 6, 8]
print([x for x in nums if x % 2 == 0])  # [2, 4]
```

### lambda의 한계

1. **문장을 담을 수 없습니다.** `if` 문, `for`, `print` 같은 문장은 안 됩니다(삼항 연산자는 가능).
2. **이름이 없어서 디버깅이 어렵습니다.** 오류 추적에 `<lambda>`로만 나옵니다.
3. **복잡해지면 읽기 어렵습니다.**

```python
# ✅ 한 줄짜리 기준에는 적합
sorted(data, key=lambda x: (x.age, x.name))

# ❌ 이 정도면 일반 함수로
def score_grade(record):
    total = sum(record["scores"])
    return total / len(record["scores"]) if record["scores"] else 0
```

> 💡 `lambda`에 기본값을 줄 수도 있습니다: `lambda x, y=2: x + y`. 하지만 실무에서는 거의 쓰지 않습니다.

### 늦은 바인딩(late binding) 함정

```python
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])     # [2, 2, 2]
```

`lambda`는 **호출되는 시점**의 `i`를 봅니다. 반복이 끝난 뒤 `i`는 2이므로 모두 2가 됩니다. 기본값으로 현재 값을 고정하면 해결됩니다.

```python
funcs = [lambda i=i: i for i in range(3)]
print([f() for f in funcs])     # [0, 1, 2]
```

---

## 6. 스코프: 변수는 어디까지 보이는가

변수는 **정의된 위치에 따라 보이는 범위**가 다릅니다. 파이썬은 다음 네 계층을 **안쪽에서 바깥쪽으로** 찾습니다. 앞 글자를 따서 **LEGB 규칙**이라고 합니다.

| 계층 | 이름 | 설명 |
|---|---|---|
| L | Local | 함수 안에서 정의된 지역 변수 |
| E | Enclosing | 바깥 함수의 지역 변수 (중첩 함수) |
| G | Global | 모듈 최상위에서 정의된 변수 |
| B | Built-in | `len`, `print` 같은 내장 이름 |

```python
x = "global"

def outer():
    x = "enclosing"

    def inner():
        x = "local"
        print(x)        # local

    inner()
    print(x)            # enclosing

outer()
print(x)                # global
```

각 함수는 자기 `x`를 가지고, 서로 영향을 주지 않습니다. 찾는 순서는 **자기 함수 → 바깥 함수 → 전역 → 내장**입니다.

### 지역 변수는 함수 밖에서 보이지 않습니다

```python
def calculate():
    result = 42
    return result

print(calculate())     # 42
# print(result)        # NameError: name 'result' is not defined
```

이것이 함수가 안전한 이유입니다. 함수 안에서 만든 변수는 밖으로 새지 않으므로, 다른 코드와 충돌하지 않습니다.

### 전역 변수를 읽는 것은 자유, 쓰려면 `global`

```python
count = 0

def show():
    print(count)       # 읽기는 가능

show()                 # 0
```

함수 안에서 **대입**하는 순간 그 이름은 지역 변수가 됩니다. 그래서 아래 코드는 오류입니다.

```python
count = 0

def increment():
    count = count + 1   # UnboundLocalError
```

`count = ...`가 있는 순간 `count`는 이 함수의 지역 변수로 결정되는데, 대입 전에 읽으려 했기 때문입니다. 전역 변수를 수정하려면 `global`을 선언합니다.

```python
count = 0

def increment():
    global count
    count += 1

increment()
increment()
print(count)            # 2
```

`global`은 동작하지만 **권장되지 않습니다.** 어디서 값이 바뀌는지 추적하기 어려워지기 때문입니다. 대신 값을 반환하고, 필요하면 객체(리스트·딕셔너리)에 담아 전달하세요.

```python
def increment(value):
    return value + 1

count = 0
count = increment(count)
count = increment(count)
print(count)            # 2
```

### `nonlocal`: 바깥 함수의 변수 수정

중첩 함수에서 **바깥 함수의** 지역 변수를 바꾸려면 `nonlocal`을 씁니다.

```python
def make_counter():
    count = 0

    def counter():
        nonlocal count
        count += 1
        return count

    return counter

c = make_counter()
print(c())     # 1
print(c())     # 2
print(c())     # 3
```

`make_counter()`가 끝난 뒤에도 `count`가 살아 있는 이유는, `counter` 함수가 그 변수를 **클로저**로 붙잡고 있기 때문입니다. 클로저는 11편에서 자세히 다룹니다.

### 이름을 가리면 디버깅이 어려워집니다

```python
list = [1, 2, 3]       # ❌ 내장 이름 list를 가림
# print(list("abc"))   # TypeError: 'list' object is not callable

del list
print(list("abc"))     # ['a', 'b', 'c']
```

`list`, `dict`, `str`, `sum`, `max`, `id`, `type` 같은 내장 이름은 변수명으로 쓰지 마세요. 편집기가 경고를 띄우는 경우도 많습니다.

---

## 7. 함수는 값이다

파이썬에서 함수는 **일급 객체**입니다. 변수에 담고, 인자로 넘기고, 반환할 수 있습니다.

```python
def shout(text):
    return text.upper() + "!"

def whisper(text):
    return text.lower() + "..."

def say(func, text):
    print(func(text))

say(shout, "hello")      # HELLO!
say(whisper, "HELLO")    # hello...
```

함수를 반환하는 함수도 만들 수 있습니다.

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

이 패턴은 11편의 **데코레이터**로 이어집니다. 지금은 "함수를 값처럼 주고받을 수 있다"는 감각만 잡으면 충분합니다.

### 함수를 딕셔너리로 분기

`if/elif`가 길어질 때 유용한 패턴입니다.

```python
def add(a, b):
    return a + b

def sub(a, b):
    return a - b

operations = {"+": add, "-": sub}

print(operations["+"](3, 4))     # 7
print(operations["-"](3, 4))     # -1
```

새 연산을 추가할 때 딕셔너리에 한 줄만 넣으면 되므로, 분기문을 고치지 않아도 됩니다.

---

## 8. 재귀 함수

함수가 자기 자신을 호출하는 것을 재귀라고 합니다.

```python
def factorial(n):
    if n <= 1:          # 종료 조건 (없으면 무한 반복)
        return 1
    return n * factorial(n - 1)

print(factorial(5))     # 120
```

```text
factorial(5) = 5 * factorial(4)
             = 5 * 4 * factorial(3)
             = ...
             = 120
```

재귀는 트리 구조, 파일 탐색, 분할 정복처럼 **문제 자체가 반복 구조**일 때 읽기 좋습니다. 다만 종료 조건을 빠뜨리면 `RecursionError`가 납니다.

```python
def count_down(n):
    print(n, end=" ")
    if n > 0:
        count_down(n - 1)

count_down(3)      # 3 2 1 0
```

파이썬의 기본 재귀 한도는 약 1,000회입니다.

```python
import sys
print(sys.getrecursionlimit())     # 1000
```

깊은 재귀가 필요하면 반복문으로 바꾸거나 `sys.setrecursionlimit()`을 올릴 수 있지만, 스택 메모리 문제가 생길 수 있어 권장하지 않습니다. 대부분의 경우 반복문이 더 안전합니다.

---

## 9. 자주 하는 실수와 오류 해결

| 오류/증상 | 원인 | 해결 |
|---|---|---|
| 기본값 리스트가 호출마다 쌓임 | 가변 기본값 공유 | `None` 기본값 + 함수 안에서 생성 |
| `UnboundLocalError` | 함수 안에서 대입한 이름을 그 전에 읽음 | `global`/`nonlocal` 또는 매개변수 사용 |
| `NameError` | 지역 변수를 밖에서 사용 | 반환값 사용 |
| `TypeError: f() missing 1 required positional argument` | 인자 부족 | 개수 확인 |
| `TypeError: f() takes 0 positional arguments but 1 was given` | `self` 누락 또는 인자 과다 | 정의 확인 |
| `TypeError: f() got an unexpected keyword argument` | 오타 또는 `**kwargs` 누락 | 이름 확인 |
| `SyntaxError: non-default argument follows default argument` | 기본값 있는 매개변수가 앞에 | 뒤로 옮기기 |
| `SyntaxError: positional argument follows keyword argument` | 호출 순서 오류 | 위치 인자를 먼저 |
| `return` 했는데 `None` | `return`이 조건문 안에만 있음 | 모든 경로에 반환값 |
| `RecursionError` | 종료 조건 누락 | 종료 조건 추가, 반복문 검토 |
| `TypeError: 'list' object is not callable` | 내장 이름을 덮어씀 | 변수명 변경 |
| lambda가 모두 같은 값 | 늦은 바인딩 | `lambda i=i: ...` |

### 반환 경로를 빠뜨리지 마세요

```python
def grade(score):
    if score >= 60:
        return "합격"
    # score < 60일 때 반환값이 없다 → None

print(grade(50))     # None
```

```python
def grade(score):
    if score >= 60:
        return "합격"
    return "불합격"     # ✅ 모든 경로에 반환
```

타입 힌트(12편)를 쓰면 이런 실수를 편집기가 미리 잡아줍니다.

---

## 10. 스스로 점검하기

### 연습 1 — 기본값 함정 고치기

다음 함수가 호출마다 새로운 리스트를 쓰도록 고치세요.

```python
def add_tag(tag, tags=[]):
    tags.append(tag)
    return tags
```

**정답**

```python
def add_tag(tag, tags=None):
    if tags is None:
        tags = []
    tags.append(tag)
    return tags

print(add_tag("python"))    # ['python']
print(add_tag("java"))      # ['java']
```

### 연습 2 — 가변 인자로 평균 구하기

`*args`를 받아 평균을 반환하는 함수를 작성하세요. 인자가 없으면 `0`을 반환합니다.

**정답**

```python
def average(*nums):
    if not nums:
        return 0
    return sum(nums) / len(nums)

print(average(80, 90, 100))   # 90.0
print(average())              # 0
```

### 연습 3 — 정렬 기준 만들기

다음 직원 목록을 **부서 이름 오름차순, 같은 부서 안에서는 나이 내림차순**으로 정렬하세요.

```python
staff = [
    {"name": "김", "dept": "개발", "age": 28},
    {"name": "이", "dept": "영업", "age": 35},
    {"name": "박", "dept": "개발", "age": 41},
    {"name": "최", "dept": "영업", "age": 30},
]
```

**정답**

```python
result = sorted(staff, key=lambda s: (s["dept"], -s["age"]))
for s in result:
    print(s["dept"], s["name"], s["age"])
```

```text
개발 박 41
개발 김 28
영업 이 35
영업 최 30
```

`key`가 튜플을 반환하면 **첫 번째 기준으로 먼저, 같으면 두 번째 기준으로** 정렬됩니다. 내림차순은 `-`를 붙입니다(숫자일 때).

### 연습 4 — 카운터 만들기

호출할 때마다 1씩 증가한 값을 반환하는 `counter` 함수를 `nonlocal`로 만드세요.

**정답**

```python
def make_counter():
    count = 0
    def counter():
        nonlocal count
        count += 1
        return count
    return counter

c = make_counter()
print(c(), c(), c())     # 1 2 3
```

---

## 📝 마치며

6편의 핵심을 정리합니다.

- 함수는 `def 이름(매개변수):`로 정의하고, `return`으로 값을 돌려줍니다. `print()`와 `return`은 다릅니다.
- 인자는 **위치 → 키워드** 순서로 넘깁니다. 인자가 많으면 키워드가 읽기 좋습니다.
- **가변 기본값(`[]`, `{}`)은 절대 쓰지 마세요.** `None`을 기본값으로 두고 함수 안에서 만드세요.
- 기본값은 **정의 시점에 한 번** 평가됩니다. 현재 시각 같은 값은 함수 안에서 계산하세요.
- `*args`는 위치 인자를 튜플로, `**kwargs`는 키워드 인자를 딕셔너리로 모읍니다. 호출할 때 `*`/`**`는 반대로 풀어줍니다.
- `lambda`는 한 줄 기준 함수에 적합합니다. 복잡해지면 일반 함수로 빼세요.
- 변수는 **Local → Enclosing → Global → Built-in** 순서로 찾습니다(LEGB).
- 전역 변수 수정은 `global`, 바깥 함수 변수 수정은 `nonlocal`입니다. 둘 다 최소화하는 편이 좋습니다.
- 함수는 값입니다. 인자로 넘기고 반환할 수 있으며, 이 성질이 11편의 데코레이터로 이어집니다.

다음 7편에서는 **모듈, 패키지, 가상환경**을 다룹니다. `import`가 실제로 무엇을 하는지, `if __name__ == "__main__"`의 의미, `venv`와 `pip`로 프로젝트별 환경을 분리하는 법까지 정리합니다. 6편에서 만든 함수를 여러 파일로 나누는 단계입니다.

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 5편 자료구조 4종](/python/python-grammar-05-data-structures/) · **6편 · 함수와 스코프** · [시리즈 전체 보기](/categories/#python) · [7편 모듈과 가상환경 →](/python/python-grammar-07-modules-packages-venv/)

오늘도 즐거운 코딩 하세요! 😊
