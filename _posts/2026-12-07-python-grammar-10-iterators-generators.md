---
layout: single
title: "[파이썬 문법 #10] 파이써닉 고급 문법 ①: 이터레이터, 제너레이터(yield), 컴프리헨션 심화"
classes: wide
toc: true
categories: [Python]
tags: [파이썬, Python, 파이썬문법, 이터레이터, 제너레이터, yield, 컴프리헨션, itertools]
excerpt: "for 문이 내부적으로 iter()와 next()를 쓰는 원리부터, yield로 메모리를 아끼는 제너레이터, 제너레이터 표현식과 컴프리헨션의 차이, itertools 활용까지 정리했습니다. 대용량 파일 처리에서 왜 제너레이터가 필요한지도 예제로 보여 드립니다."
---

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 9편 객체지향](/python/python-grammar-09-oop/) · **10편 · 이터레이터와 제너레이터** · [시리즈 전체 보기](/categories/#python) · [11편 클로저와 데코레이터 →](/python/python-grammar-11-closures-decorators/)

안녕하세요! 10편부터는 **파이써닉 고급 문법**입니다. 이번 편은 이터레이터와 제너레이터, 그리고 컴프리헨션 심화입니다.

4편에서 `for` 문을 배웠습니다. 그런데 `for`가 내부에서 정확히 무엇을 하는지는 다루지 않았습니다. 이걸 이해하면 ① 내가 만든 클래스를 `for`로 순회할 수 있고, ② **데이터 전체를 메모리에 올리지 않고** 처리할 수 있으며, ③ 무한한 수열도 표현할 수 있습니다.

특히 제너레이터는 "큰 파일을 읽는데 메모리가 터진다"는 문제의 표준 해법입니다. 1GB 로그 파일을 1GB 메모리로 읽으려 하면 실패하지만, 한 줄씩 처리하면 몇 MB로도 충분합니다. 이번 편에서 그 원리를 확실히 잡아 보겠습니다.

---

## 1. `for` 문이 실제로 하는 일

```python
nums = [10, 20, 30]

for n in nums:
    print(n)
```

이 코드는 내부적으로 이렇게 동작합니다.

1. `iter(nums)`로 **이터레이터**를 얻는다.
2. `next(iterator)`로 값을 하나씩 꺼낸다.
3. `StopIteration` 예외가 나면 반복을 끝낸다.

직접 확인해 봅시다.

```python
nums = [10, 20, 30]
it = iter(nums)

print(it)              # <list_iterator object at 0x...>
print(next(it))        # 10
print(next(it))        # 20
print(next(it))        # 30
print(next(it))        # StopIteration
```

마지막 줄에서 `StopIteration` 예외가 납니다. `for` 문은 이 예외를 **조용히 잡아서** 반복을 종료합니다.

```python
nums = [10, 20, 30]
it = iter(nums)

while True:
    try:
        n = next(it)
        print(n)
    except StopIteration:
        break
```

```text
10
20
30
```

이 코드가 `for n in nums:`와 완전히 같은 일을 합니다.

### 이터러블(iterable) vs 이터레이터(iterator)

| 구분 | 정의 | 예 |
|---|---|---|
| 이터러블 | `iter()`로 이터레이터를 만들 수 있는 객체 | `list`, `tuple`, `str`, `dict`, `set`, `range` |
| 이터레이터 | `next()`로 다음 값을 꺼낼 수 있는 객체 | `iter(list)`, 제너레이터, 파일 객체 |

```python
nums = [1, 2, 3]

print(hasattr(nums, "__iter__"))     # True  → 이터러블
print(hasattr(nums, "__next__"))     # False → 이터레이터는 아님

it = iter(nums)
print(hasattr(it, "__next__"))       # True  → 이터레이터
```

리스트는 이터러블이지만 이터레이터는 아닙니다. `next(nums)`를 하면 오류가 납니다.

```python
# next([1, 2, 3])
# TypeError: 'list' object is not an iterator
```

### 이터레이터는 한 번만 쓸 수 있습니다

```python
it = iter([1, 2, 3])
print(list(it))     # [1, 2, 3]
print(list(it))     # []  ← 이미 소진됨
```

이터레이터는 내부에 "현재 위치"를 기억하고 앞으로만 나아갑니다. 다시 쓰려면 새로 만들어야 합니다.

```python
data = [1, 2, 3]
print(sum(data))    # 6
print(sum(data))    # 6  ← 리스트는 이터러블이라 매번 새 이터레이터 생성
```

---

## 2. 직접 이터레이터 만들기

클래스에 `__iter__`와 `__next__`를 구현하면 `for`로 순회할 수 있습니다.

```python
class Countdown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        value = self.current
        self.current -= 1
        return value

for n in Countdown(3):
    print(n, end=" ")
print()
```

```text
3 2 1
```

`__iter__`는 이터레이터 자신을 반환하고, `__next__`는 다음 값을 반환하거나 끝났으면 `StopIteration`을 발생시킵니다. 이 두 메서드가 이터레이터의 전부입니다.

### 무한 이터레이터

끝이 없으면 `StopIteration`을 발생시키지 않으면 됩니다.

```python
class Naturals:
    def __init__(self):
        self.n = 0

    def __iter__(self):
        return self

    def __next__(self):
        self.n += 1
        return self.n

naturals = Naturals()
print([next(naturals) for _ in range(5)])     # [1, 2, 3, 4, 5]
```

`for n in Naturals():`를 그대로 실행하면 영원히 돌아갑니다. 무한 이터레이터는 **필요한 만큼만 꺼내는** 코드와 함께 써야 합니다.

---

## 3. 제너레이터: `yield`로 만드는 이터레이터

`__iter__`/`__next__`를 직접 구현하면 길어집니다. 제너레이터는 **`yield`가 들어간 함수**로 같은 일을 훨씬 짧게 만듭니다.

```python
def countdown(start):
    while start > 0:
        yield start
        start -= 1

for n in countdown(3):
    print(n, end=" ")
print()
```

```text
3 2 1
```

`yield`를 만나면 값을 **반환하고 함수 실행을 멈춥니다.** 다음 `next()`가 호출되면 멈춘 지점부터 다시 실행됩니다.

```python
def simple():
    print("A")
    yield 1
    print("B")
    yield 2
    print("C")

gen = simple()
print(next(gen))     # A → 1
print(next(gen))     # B → 2
# print(next(gen))   # C → StopIteration
```

```text
A
1
B
2
```

`simple()`을 호출해도 함수 본문은 **바로 실행되지 않습니다.** 제너레이터 객체만 만들어지고, `next()`를 호출해야 실행이 시작됩니다.

```python
def hello():
    print("실행되었습니다")
    yield 1

gen = hello()
print("아직 실행 전")
next(gen)
```

```text
아직 실행 전
실행되었습니다
```

> ⚠️ 제너레이터는 `return`으로 값을 돌려줄 수 없습니다. `return value`는 `StopIteration(value)`로 전달될 뿐, `next()`의 반환값이 되지 않습니다.

---

## 4. 제너레이터가 빛나는 순간: 메모리

### 큰 파일 한 줄씩 처리

```python
def read_lines(path):
    with open(path, encoding="utf-8") as f:
        for line in f:
            yield line.rstrip("\n")

# 파일 전체를 메모리에 올리지 않는다
for line in read_lines("big_log.txt"):
    if "ERROR" in line:
        print(line)
```

`read_lines`는 한 줄을 읽고 `yield`한 뒤 멈춥니다. 다음 줄은 호출될 때 읽습니다. 파일이 몇 GB여도 메모리 사용은 한 줄 분량입니다.

리스트로 만들면 이렇게 됩니다.

```python
# ❌ 전체를 메모리에 올림
lines = open("big_log.txt", encoding="utf-8").readlines()
```

### 무한 수열 다루기

```python
def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

fib = fibonacci()
print([next(fib) for _ in range(10)])
```

```text
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

무한 수열을 리스트로 만들 수는 없지만, 제너레이터로는 자연스럽게 표현됩니다.

### 파이프라인처럼 연결

```python
def read_numbers(path):
    with open(path, encoding="utf-8") as f:
        for line in f:
            yield int(line)

def only_positive(numbers):
    for n in numbers:
        if n > 0:
            yield n

def doubled(numbers):
    for n in numbers:
        yield n * 2

# 파일을 읽고 → 양수만 고르고 → 두 배로
total = sum(doubled(only_positive(read_numbers("numbers.txt"))))
print(total)
```

각 단계가 게으르게(lazy) 동작하므로, 중간 리스트가 만들어지지 않습니다. 데이터가 클수록 효과가 큽니다.

---

## 5. `yield from`과 `send()`

### `yield from`: 다른 이터러블을 그대로 위임

```python
def inner():
    yield 1
    yield 2

def outer():
    yield 0
    yield from inner()
    yield 3

print(list(outer()))     # [0, 1, 2, 3]
```

`yield from`은 중첩된 반복을 평평하게 펼칠 때 유용합니다.

```python
def flatten(matrix):
    for row in matrix:
        yield from row

print(list(flatten([[1, 2], [3, 4], [5]])))   # [1, 2, 3, 4, 5]
```

### `send()`: 제너레이터에 값 보내기

```python
def echo():
    while True:
        received = yield
        print(f"받음: {received}")

e = echo()
next(e)              # 첫 yield까지 실행
e.send("hello")      # 받음: hello
e.send("world")      # 받음: world
```

`send()`는 `yield` 표현식의 결과값이 됩니다. 고급 패턴(코루틴)의 기초이지만, 실무에서는 `async/await`(12편)가 그 역할을 대신합니다. 여기서는 "이런 것도 있다" 정도로 넘어가도 됩니다.

### `close()`와 `throw()`

```python
def resource():
    try:
        yield 1
        yield 2
    finally:
        print("정리 작업")

gen = resource()
print(next(gen))     # 1
gen.close()          # 정리 작업
```

`close()`는 제너레이터 안에 `GeneratorExit`를 던져 `finally` 블록을 실행하게 합니다. 파일이나 연결을 정리할 때 유용합니다.

---

## 6. 제너레이터 표현식

리스트 컴프리헨션의 대괄호를 **소괄호**로 바꾸면 제너레이터 표현식이 됩니다.

```python
squares_list = [x ** 2 for x in range(5)]
squares_gen = (x ** 2 for x in range(5))

print(squares_list)       # [0, 1, 4, 9, 16]
print(squares_gen)        # <generator object ...>
print(list(squares_gen))  # [0, 1, 4, 9, 16]
```

| 구분 | 리스트 컴프리헨션 | 제너레이터 표현식 |
|---|---|---|
| 표기 | `[...]` | `(...)` |
| 메모리 | 전체를 즉시 생성 | 필요할 때 하나씩 |
| 재사용 | 가능 | **한 번만** |
| `len()` | 가능 | 불가 |
| 인덱싱 | 가능 | 불가 |
| 속도 | 반복이 많으면 빠름 | 시작이 빠름 |

### 함수 인자로 바로 넘기기

제너레이터 표현식은 괄호를 한 번 더 감쌀 필요가 없습니다.

```python
print(sum(x ** 2 for x in range(5)))          # 30
print(max(len(w) for w in ["apple", "kiwi"]))  # 5
print(any(x < 0 for x in [1, 2, -3]))         # True
```

`sum([x ** 2 for x in range(5)])`보다 `sum(x ** 2 for x in range(5))`가 중간 리스트를 만들지 않아 효율적입니다.

### 재사용할 수 없다는 점

```python
gen = (x for x in range(3))
print(sum(gen))     # 3
print(sum(gen))     # 0  ← 이미 소진됨
```

제너레이터를 두 번 순회해야 한다면 리스트로 만들거나, 매번 새로 만들어야 합니다.

---

## 7. 컴프리헨션 심화

### 조건 여러 개

```python
nums = range(1, 31)

result = [n for n in nums if n % 2 == 0 if n % 3 == 0]
print(result)     # [6, 12, 18, 24, 30]
```

`if`를 연달아 쓰면 **AND** 조건이 됩니다. `and`로 묶어도 같습니다.

```python
print([n for n in nums if n % 2 == 0 and n % 3 == 0])
```

### 중첩 컴프리헨션의 순서

```python
matrix = [[1, 2, 3], [4, 5, 6]]

flattened = [n for row in matrix for n in row]
print(flattened)      # [1, 2, 3, 4, 5, 6]
```

읽는 순서는 **왼쪽 `for`가 바깥, 오른쪽 `for`가 안쪽**입니다. 일반 반복문으로 쓰면 이렇습니다.

```python
flattened = []
for row in matrix:
    for n in row:
        flattened.append(n)
```

### 조건부 표현식과 함께

```python
labels = ["짝" if n % 2 == 0 else "홀" for n in range(1, 6)]
print(labels)     # ['홀', '짝', '홀', '짝', '홀']
```

### 딕셔너리 뒤집기

```python
original = {"a": 1, "b": 2}
reversed_dict = {v: k for k, v in original.items()}
print(reversed_dict)     # {1: 'a', 2: 'b'}
```

### 파일에서 바로 읽기

```python
with open("numbers.txt", encoding="utf-8") as f:
    numbers = [int(line) for line in f if line.strip()]
print(numbers)
```

### 할당 표현식(왈러스, 3.8+)

계산 결과를 조건에서 한 번만 쓰고 싶을 때 유용합니다.

```python
data = ["apple", "", "banana", "", "cherry"]

# 일반 방식: len()을 두 번 호출
result = [w.upper() for w in data if len(w) > 0]

# 왈러스: 한 번 계산해서 재사용
result = [upper for w in data if (upper := w.upper())]
print(result)     # ['APPLE', 'BANANA', 'CHERRY']
```

왈러스는 코드를 짧게 만들지만, 남용하면 읽기 어려워집니다. "같은 계산을 두 번 하게 될 때"만 쓰세요.

---

## 8. `itertools`: 반복 도구 상자

표준 라이브러리의 `itertools`는 게으른 반복 도구를 제공합니다.

| 함수 | 설명 | 예 |
|---|---|---|
| `count(start, step)` | 무한 수열 | `count(10, 2)` → 10, 12, 14... |
| `cycle(iterable)` | 무한 반복 | `cycle("AB")` → A, B, A, B... |
| `islice(it, n)` | 앞 n개만 | `islice(count(), 3)` |
| `chain(a, b)` | 이어 붙이기 | `chain([1, 2], [3])` |
| `product(a, b)` | 데카르트 곱 | `product([1, 2], "ab")` |
| `permutations(x, r)` | 순열 | `permutations([1, 2, 3], 2)` |
| `combinations(x, r)` | 조합 | `combinations([1, 2, 3], 2)` |
| `groupby(x, key)` | 그룹화 | 정렬 후 사용 |

```python
from itertools import count, islice, chain, product, combinations

print(list(islice(count(10, 2), 4)))            # [10, 12, 14, 16]
print(list(chain([1, 2], [3, 4])))              # [1, 2, 3, 4]
print(list(product([1, 2], ["a", "b"])))
# [(1, 'a'), (1, 'b'), (2, 'a'), (2, 'b')]
print(list(combinations([1, 2, 3], 2)))
# [(1, 2), (1, 3), (2, 3)]
```

### `groupby`는 정렬이 필수

```python
from itertools import groupby

records = [
    ("김", "A"), ("이", "B"), ("박", "A"), ("최", "B"),
]

records.sort(key=lambda r: r[1])
for key, group in groupby(records, key=lambda r: r[1]):
    print(key, [r[0] for r in group])
```

```text
A ['김', '박']
B ['이', '최']
```

`groupby`는 **연속된 같은 키**만 묶습니다. 정렬하지 않으면 같은 키가 여러 그룹으로 나뉩니다. 이건 정말 자주 하는 실수입니다.

```python
records = [("김", "A"), ("이", "B"), ("박", "A")]
for key, group in groupby(records, key=lambda r: r[1]):
    print(key, len(list(group)))
```

```text
A 1
B 1
A 1
```

정렬하지 않으면 `A`가 두 번 나옵니다.

---

## 9. 자주 하는 실수와 오류 해결

| 오류/증상 | 원인 | 해결 |
|---|---|---|
| `TypeError: 'list' object is not an iterator` | 이터러블에 `next()` 직접 호출 | `iter(lst)`로 이터레이터 생성 |
| 두 번째 순회 결과가 비어 있음 | 제너레이터/이터레이터 소진 | 리스트로 변환하거나 새로 생성 |
| `TypeError: object of type 'generator' has no len()` | 제너레이터에 `len()` | `len(list(gen))` 또는 개수 직접 세기 |
| `TypeError: 'generator' object is not subscriptable` | 제너레이터 인덱싱 | `list()`로 변환 후 인덱싱 |
| 함수 호출해도 아무 일이 없음 | 제너레이터는 `next()` 전까지 실행 안 된다 | `next()`, `for`, `list()`로 소비 |
| `StopIteration`이 밖으로 새어 나옴 | 제너레이터 안에서 직접 `raise` | 정상 종료는 `return` |
| 무한 제너레이터에 `list()` | 끝이 없음 | `islice`로 제한 |
| `groupby` 결과가 이상함 | 정렬 누락 | `sort(key=...)` 후 사용 |
| 메모리가 계속 증가 | 중간에 리스트를 만듦 | 제너레이터 파이프라인 유지 |
| `RuntimeError: generator ignored GeneratorExit` | `close()` 중 `yield` | `finally`에서 `yield` 금지 |

### `return`과 `StopIteration`

```python
def gen():
    yield 1
    return "끝"

g = gen()
print(next(g))     # 1
try:
    next(g)
except StopIteration as e:
    print(e.value)  # 끝
```

`return` 값은 `StopIteration.value`에 담깁니다. `for` 문에서는 그냥 반복이 끝난 것으로 처리됩니다.

### 제너레이터 안에서 예외

```python
def safe_divide(pairs):
    for a, b in pairs:
        try:
            yield a / b
        except ZeroDivisionError:
            yield None

print(list(safe_divide([(1, 2), (1, 0), (3, 4)])))   # [0.5, None, 0.75]
```

제너레이터 안에서 예외를 잡으면 반복을 계속할 수 있습니다. 잡지 않으면 제너레이터가 종료되고 예외가 호출자에게 전달됩니다.

---

## 10. 스스로 점검하기

### 연습 1 — 짝수 제너레이터

0부터 시작해 짝수를 무한히 생성하는 제너레이터 `evens()`를 만들고, 앞의 5개를 출력하세요.

**정답**

```python
def evens():
    n = 0
    while True:
        yield n
        n += 2

from itertools import islice
print(list(islice(evens(), 5)))     # [0, 2, 4, 6, 8]
```

### 연습 2 — 파일에서 단어 길이

`words.txt`를 한 줄에 한 단어씩 읽어, 길이가 3 이상인 단어만 대문자로 출력하는 제너레이터 파이프라인을 만드세요.

**정답**

```python
def read_words(path):
    with open(path, encoding="utf-8") as f:
        for line in f:
            word = line.strip()
            if word:
                yield word

def long_upper(words):
    for w in words:
        if len(w) >= 3:
            yield w.upper()

for word in long_upper(read_words("words.txt")):
    print(word)
```

### 연습 3 — 컴프리헨션으로 행렬 뒤집기

다음 행렬을 전치(transpose)하세요. 컴프리헨션 한 줄로 작성해 보세요.

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
]
```

**정답**

```python
matrix = [[1, 2, 3], [4, 5, 6]]
transposed = [[row[i] for row in matrix] for i in range(len(matrix[0]))]
print(transposed)     # [[1, 4], [2, 5], [3, 6]]
```

바깥 컴프리헨션이 열 인덱스를, 안쪽이 행을 순회합니다. 읽기 어렵다면 `zip(*matrix)`가 더 깔끔합니다.

```python
print([list(col) for col in zip(*matrix)])   # [[1, 4], [2, 5], [3, 6]]
```

### 연습 4 — 제너레이터로 합계

1부터 n까지의 제곱 중 3의 배수만 더하는 코드를 제너레이터 표현식으로 작성하세요.

**정답**

```python
n = 10
total = sum(x ** 2 for x in range(1, n + 1) if x % 3 == 0)
print(total)     # 9 + 36 + 81 = 126
```

---

## 📝 마치며

10편의 핵심을 정리합니다.

- `for`는 `iter()`로 이터레이터를 얻고, `next()`로 값을 꺼내다 `StopIteration`에서 멈춥니다.
- 이터러블은 `iter()`가 가능한 객체, 이터레이터는 `next()`가 가능한 객체입니다. **이터레이터는 한 번만** 쓸 수 있습니다.
- 제너레이터는 `yield`로 값을 하나씩 내놓는 함수입니다. 호출만으로는 실행되지 않고, `next()`나 `for`로 소비해야 합니다.
- 제너레이터의 최대 장점은 **메모리**입니다. 큰 파일·무한 수열·파이프라인 처리에 필수입니다.
- 제너레이터 표현식 `(x for x in ...)`은 리스트 컴프리헨션보다 가볍지만, 재사용·`len()`·인덱싱이 불가능합니다.
- 컴프리헨션에서 `if`를 연달아 쓰면 AND 조건, 중첩 `for`는 왼쪽이 바깥입니다.
- `itertools`의 `islice`, `chain`, `product`, `combinations`는 게으른 반복을 짧게 표현합니다. `groupby`는 **정렬 후** 사용하세요.

다음 11편에서는 **클로저, 데코레이터, 컨텍스트 매니저**를 다룹니다. 6편에서 본 "함수를 반환하는 함수"가 어떻게 상태를 기억하는지, `@decorator` 문법이 실제로 무엇을 하는지, `with` 문이 내부적으로 `__enter__`/`__exit__`을 어떻게 호출하는지 정리합니다. 이 세 가지는 파이썬 라이브러리 코드를 읽는 데 꼭 필요한 개념입니다.

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 9편 객체지향](/python/python-grammar-09-oop/) · **10편 · 이터레이터와 제너레이터** · [시리즈 전체 보기](/categories/#python) · [11편 클로저와 데코레이터 →](/python/python-grammar-11-closures-decorators/)

오늘도 즐거운 코딩 하세요! 😊
