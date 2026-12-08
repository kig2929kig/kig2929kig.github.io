---
layout: single
title: "[파이썬 문법 #01] 변수, 기본 자료형, 입출력: 파이썬 첫걸음"
classes: wide
toc: true
categories: [Python]
tags: [파이썬, 파이썬 문법]
excerpt: "파이썬 문법 시리즈의 첫 편입니다. 변수가 이름표라는 사실부터 int·float·bool·None·str의 차이, input과 print의 동작 방식까지, 처음 배우는 사람이 가장 많이 걸리는 함정과 함께 정리했습니다."
---

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> **1편 · 변수와 기본 자료형, 입출력** · [시리즈 전체 보기](/categories/#python) · [2편 문자열 →](/python/python-grammar-02-strings/)

안녕하세요! 오늘부터 **파이썬 문법을 기초부터 고급까지 차근차근 정리하는 12편짜리 시리즈**를 시작합니다.

프로그래밍을 배울 때 가장 위험한 순간은 "코드는 돌아가는데 왜 돌아가는지 모르는" 상태입니다. 반대로 문법의 원리를 한 번 제대로 잡아두면, 그 뒤로는 라이브러리를 아무리 많이 써도 길을 잃지 않습니다. 이 시리즈는 그 뼈대를 세우는 것을 목표로 합니다.

1편인 오늘은 **변수, 기본 자료형, 그리고 입력과 출력**입니다. 너무 기초 아니냐고요? 그런데 실제로 파이썬에서 만나는 오류의 절반은 여기서 갈라집니다. `input()`이 숫자가 아니라 문자열을 돌려준다든지, `0.1 + 0.2`가 `0.3`이 아니라든지, 변수에 값을 넣었는데 다른 변수까지 바뀐다든지 하는 문제들입니다. 이 글을 끝까지 읽으면 그런 오류를 **원인부터** 이해하게 됩니다.

> 💡 이 시리즈의 모든 예제는 **파이썬 3.10 이상**에서 그대로 실행됩니다. 터미널에서 `python3 --version`으로 버전을 확인해 보세요. 3.9 이하라면 일부 예제(예: `match` 문)가 동작하지 않습니다.

---

## 1. 파이썬과 대화하는 첫 문장: `print()`

가장 먼저 할 일은 화면에 무언가를 보여주는 것입니다.

```python
print("안녕하세요, 파이썬!")
print(1 + 2)
print("1 + 2 =", 1 + 2)
```

```text
안녕하세요, 파이썬!
3
1 + 2 = 3
```

`print()`는 괄호 안의 값을 **콤마로 구분해 여러 개** 받을 수 있습니다. 이때 콤마 자리에는 기본적으로 **공백 한 칸**이 들어가고, 마지막에는 **줄바꿈**이 붙습니다. 이 두 가지 동작은 각각 `sep`과 `end`로 바꿀 수 있습니다.

```python
print("2026", "12", "07", sep="-")          # 구분자를 하이픈으로
print("로딩 중", end="")                     # 줄바꿈하지 않음
print("...완료")
print()                                      # 빈 줄 하나
```

```text
2026-12-07
로딩 중...완료
```

`print()`를 한 번도 써본 적 없다면 이 정도면 충분합니다. 다만 **`print`는 함수이고 괄호가 반드시 필요하다**는 점, 그리고 `print "안녕"`처럼 괄호 없이 쓰면 파이썬 3에서는 `SyntaxError`라는 점만 기억하세요. 파이썬 2 자료를 보고 공부하면 이 오류에서 막히는 경우가 아직도 있습니다.

---

## 2. 변수는 '상자'가 아니라 '이름표'입니다

대부분의 입문서가 변수를 "값을 담는 상자"라고 설명합니다. 틀린 비유는 아니지만, 파이썬에서는 **이름표**에 더 가깝습니다. 값(객체)이 메모리에 있고, 변수는 그 값을 가리키는 이름일 뿐입니다.

```python
score = 90
print(score)        # 90

score = "아흔"       # 같은 이름에 다른 타입의 값을 다시 붙일 수 있다
print(score)        # 아흔
```

파이썬은 **동적 타이핑(dynamic typing)** 언어입니다. 변수를 만들 때 타입을 선언하지 않고, 값이 대입되는 순간 타입이 정해집니다. 그리고 나중에 전혀 다른 타입을 넣어도 됩니다. 편리하지만, 타입을 신경 쓰지 않으면 런타임에 `TypeError`가 터집니다.

### 이름표 두 개가 같은 값을 가리킬 때

이 부분이 "상자" 비유를 깨뜨리는 지점입니다.

```python
a = [1, 2, 3]
b = a               # 값을 복사한 것이 아니라, 같은 리스트에 이름표를 하나 더 붙임
b.append(4)

print(a)            # [1, 2, 3, 4]
print(a is b)       # True  ← 두 이름이 같은 객체를 가리킨다
```

`b = a`는 리스트를 복사하지 않습니다. `a`와 `b`는 **같은 리스트**를 가리킵니다. 그래서 `b`를 바꾸면 `a`도 바뀝니다. 반면 숫자나 문자열 같은 불변(immutable) 값은 이 문제가 겉으로 드러나지 않습니다.

```python
x = 10
y = x
y = y + 1
print(x, y)         # 10 11  ← x는 그대로
```

`y = y + 1`은 기존 10을 고치는 것이 아니라 **새 정수 11을 만들어 `y`에 붙이는** 일이기 때문입니다. 리스트·딕셔너리·집합은 나중에 5편에서 자세히 다루지만, "가변 객체는 이름표가 여러 개 붙을 수 있다"는 사실은 지금 알아두시는 편이 좋습니다.

### 변수 이름 규칙

| 규칙 | 예 | 설명 |
|---|---|---|
| 영문·숫자·밑줄 사용 | `user_name`, `count2` | 한글도 가능하지만 실무에서는 영문 권장 |
| 숫자로 시작 불가 | `2nd_place` ❌ | `second_place` ✅ |
| 대소문자 구분 | `age`와 `Age`는 다른 변수 | 헷갈리므로 용도별 규칙을 정하세요 |
| 예약어 사용 불가 | `if`, `for`, `class`, `None` ❌ | `if_`, `class_name`처럼 피해가기 |
| 관례: 소문자 + 밑줄 | `total_price` | PEP 8 스타일 |
| 관례: 상수는 대문자 | `MAX_RETRY = 3` | 값이 바뀌지 않는다는 표시 |

이름은 **짧음보다 명확함**이 중요합니다. `a`, `b`, `tmp`보다 `user_count`, `total_price`가 나중에 읽을 때 훨씬 편합니다. 코드는 쓰는 시간보다 읽는 시간이 훨씬 길기 때문입니다.

---

[![파이썬 변수는 이름표이고, int·float·str·bool·None의 차이를 정리한 그림](/assets/images/diagrams/python-types-and-variables.png)](/assets/images/diagrams/python-types-and-variables.png)

*변수는 값을 담는 상자가 아니라 값에 붙는 이름표다. 자료형은 값에 따라온다.*

## 3. 기본 자료형 한눈에 보기

파이썬의 기본 자료형은 몇 개 되지 않습니다. 먼저 전체 지도를 그리고, 하나씩 자세히 보겠습니다.

| 자료형 | 예 | 쓰임 | 가변 여부 |
|---|---|---|---|
| `int` | `42`, `-7`, `0` | 정수 | 불변 |
| `float` | `3.14`, `1e-3` | 실수 | 불변 |
| `bool` | `True`, `False` | 참/거짓 | 불변 |
| `NoneType` | `None` | "값이 없음" | 불변 |
| `str` | `"hello"`, `'안녕'` | 문자열 (2편에서 집중) | 불변 |
| `list` | `[1, 2, 3]` | 순서 있는 묶음 (5편) | 가변 |
| `tuple` | `(1, 2)` | 수정 불가 묶음 (5편) | 불변 |
| `dict` | `{"a": 1}` | 키-값 (5편) | 가변 |
| `set` | `{1, 2}` | 중복 없는 집합 (5편) | 가변 |

### `type()`으로 확인하기

값의 타입이 헷갈릴 때는 `type()`이 정답을 알려줍니다.

```python
print(type(42))          # <class 'int'>
print(type(3.14))        # <class 'float'>
print(type(True))        # <class 'bool'>
print(type(None))        # <class 'NoneType'>
print(type("42"))        # <class 'str'>
```

출력의 `<class 'int'>`는 "이 값은 `int` 클래스의 인스턴스"라는 뜻입니다. 파이썬에서는 **모든 값이 객체**이기 때문에, 숫자 하나도 클래스로 표현됩니다. 이 관점은 9편(객체지향)에서 다시 중요해집니다.

특정 타입인지 검사할 때는 `isinstance()`를 씁니다. `type(x) == int`보다 하위 클래스까지 고려하는 `isinstance(x, int)`가 안전합니다.

```python
print(isinstance(42, int))        # True
print(isinstance(True, int))      # True  ← bool은 int의 하위 클래스!
print(isinstance(3.0, int))       # False
```

`True`가 `int`의 하위 클래스라는 점은 의외로 유용합니다. `True + True`가 `2`가 되는 것도 이 때문입니다. 다만 "정수만 받아야 하는 곳에 `True`가 들어오는" 버그를 만들 수 있으니, 엄격하게 구분할 때는 `type(x) is int`를 쓰기도 합니다.

### 정수 `int`: 생각보다 크다

파이썬의 `int`는 **크기 제한이 사실상 없습니다**. C나 자바에서 64비트를 넘으면 넘치는 것과 달리, 파이썬은 필요한 만큼 메모리를 늘려 계산합니다.

```python
big = 2 ** 100
print(big)                       # 1267650600228229401496703205376
print(big * big % 1000)          # 376
print(10 ** 20 + 1)              # 100000000000000000001
```

그리고 자릿수가 긴 숫자는 **밑줄로 구분**해 쓸 수 있습니다. 값에는 영향이 없고 사람이 읽기만 쉬워집니다.

```python
population = 51_000_000
price = 1_990_000
print(population, price)         # 51000000 1990000
```

진법도 지원합니다. `0b`는 2진수, `0o`는 8진수, `0x`는 16진수입니다.

```python
print(0b1010)    # 10
print(0o17)      # 15
print(0xFF)      # 255
print(bin(10), oct(15), hex(255))    # 0b1010 0o17 0xff
```

### 실수 `float`: 0.1 + 0.2의 진실

실수를 다룰 때 반드시 알아야 할 것이 있습니다.

```python
print(0.1 + 0.2)              # 0.30000000000000004
print(0.1 + 0.2 == 0.3)       # False
```

이건 파이썬의 버그가 아닙니다. 컴퓨터는 실수를 2진 부동소수점(IEEE 754)으로 저장하는데, 0.1과 0.2는 2진수로 정확히 표현되지 않습니다. 그래서 아주 작은 오차가 남습니다. 자바, C, 자바스크립트도 똑같습니다.

실무에서의 대응은 세 가지입니다.

1. **비교할 때는 `==` 대신 오차 허용 비교**를 씁니다.
2. **화면에 보여줄 때만** 자릿수를 잘라 씁니다.
3. **돈 계산**처럼 정확도가 중요한 곳은 `Decimal`이나 정수(원 단위)를 씁니다.

```python
import math
from decimal import Decimal

print(math.isclose(0.1 + 0.2, 0.3))                  # True
print(round(0.1 + 0.2, 2))                           # 0.3
print(Decimal("0.1") + Decimal("0.2"))               # 0.3
print(Decimal("1.1") * 3)                            # 3.3
```

`round()`는 "반올림"이 아니라 **"가장 가까운 짝수로 반올림"**(banker's rounding)이라는 점도 주의하세요.

```python
print(round(2.5))        # 2
print(round(3.5))        # 4
print(round(2.675, 2))   # 2.67  ← 2진 오차 때문에 기대와 다를 수 있음
```

표시용 서식은 f-string이 편합니다(2편에서 자세히).

```python
rate = 12.3456
print(f"{rate:.2f}")     # 12.35
print(f"{1234567:,}")    # 1,234,567
print(f"{0.873:.1%}")    # 87.3%
```

지수 표기도 가능합니다. 아주 크거나 작은 수는 자동으로 지수 형태로 출력됩니다.

```python
print(1e3)        # 1000.0
print(1e-3)       # 0.001
print(2.5e10)     # 25000000000.0
print(type(1e3))  # <class 'float'>
```

### 논리형 `bool`: `True`와 `False`

`bool`은 `True`와 `False` 두 값뿐입니다. **대문자로 시작**해야 하며, `true`나 `false`는 `NameError`가 납니다.

```python
is_ready = True
is_deleted = False
print(is_ready, is_deleted)      # True False
print(10 > 3)                    # True
print(bool(0), bool(1))          # False True
```

`bool()`은 어떤 값을 참/거짓으로 평가합니다. 이 규칙은 3편(조건문)에서 아주 중요해지므로 미리 표로 정리해 두겠습니다.

| 값 | `bool()` 결과 |
|---|---|
| `0`, `0.0`, `0j` | `False` |
| `""` (빈 문자열) | `False` |
| `[]`, `()`, `{}`, `set()` (빈 묶음) | `False` |
| `None` | `False` |
| 그 외 (`1`, `-1`, `"0"`, `" "`, `[0]`) | `True` |

특히 **`"0"`과 `" "`(공백)는 `True`** 입니다. 문자열이 비어 있지만 않으면 참입니다. 이걸 놓쳐서 "0을 입력했는데 왜 통과하지?" 하는 버그가 자주 생깁니다.

### `None`: "없음"을 나타내는 값

`None`은 **값이 아직 없거나, 해당 사항이 없음**을 나타내는 특별한 값입니다. `0`이나 `""`와는 다릅니다.

```python
result = None
print(result)                  # None
print(type(result))            # <class 'NoneType'>
print(result is None)          # True

# None 여부는 == 대신 is로 비교하는 것이 관례
if result is None:
    print("아직 결과가 없습니다")
```

파이썬에서 `None`은 **단 하나만 존재하는 객체**입니다. 그래서 값이 같은지를 묻는 `==`보다 **동일한 객체인지**를 묻는 `is`가 정확합니다. `None`을 반환하는 함수(예: `print()`, `list.append()`)를 변수에 담으면 `None`이 들어갑니다.

```python
x = print("출력은 하지만")
print(x)        # None
```

### 문자열 `str`: 맛보기만

문자열은 2편에서 통째로 다룹니다. 여기서는 생성 방법과 타입 변환만 봅니다.

```python
s1 = "작은따옴표"
s2 = '큰따옴표'
s3 = """여러 줄
문자열"""
print(s1, s2)
print(s3)
```

```text
작은따옴표 큰따옴표
여러 줄
문자열
```

---

## 4. 형 변환: `int()`, `float()`, `str()`, `bool()`

타입은 함수처럼 호출해 바꿀 수 있습니다. 다만 **모든 변환이 가능한 것은 아닙니다.**

```python
print(int("42"))        # 42
print(int(3.99))        # 3     ← 자르기(truncate), 반올림 아님
print(float("3.14"))    # 3.14
print(str(42))          # "42"
print(str(3.0))         # "3.0"
print(bool(""))         # False
```

자주 만나는 실패는 다음과 같습니다.

```python
int("3.5")      # ValueError: invalid literal for int() with base 10: '3.5'
int("사십이")    # ValueError
int(None)       # TypeError: int() argument must be a string...
```

`int("3.5")`는 먼저 `float("3.5")`로 바꾼 뒤 `int()`를 적용해야 합니다.

```python
print(int(float("3.5")))     # 3
```

`int(3.99)`가 `4`가 아니라 `3`인 것도 기억하세요. 반올림이 필요하면 `round()`를 씁니다.

```python
print(round(3.99))           # 4
```

---

## 5. 입력 받기: `input()`

`input()`은 사용자가 엔터를 누를 때까지 기다렸다가, 입력한 내용을 **문자열로** 돌려줍니다. 파이썬 입문자가 가장 많이 밟는 지뢰가 바로 여기 있습니다.

```python
name = input("이름을 입력하세요: ")
print("안녕하세요,", name, "님!")
```

```text
이름을 입력하세요: 인구
안녕하세요, 인구 님!
```

숫자를 받을 때는 반드시 형 변환이 필요합니다.

```python
age = int(input("나이: "))
print(age + 1)          # 41  (39를 입력했다면)
```

만약 `int()` 없이 `age + 1`을 하면 이렇게 됩니다.

```python
age = input("나이: ")    # 사용자가 39 입력
print(age + 1)
# TypeError: can only concatenate str (not "int") to str
```

문자열 `"39"`에 숫자 `1`을 더하려 했기 때문입니다. `"39" + "1"`은 `"391"`이 되고, `"39" + 1`은 타입이 맞지 않아 오류입니다.

### 여러 값 한 번에 받기

`input()`은 한 줄 전체를 하나의 문자열로 받습니다. 공백으로 나눠 받으려면 `split()`을 씁니다.

```python
a, b = input("두 수를 공백으로 구분해 입력: ").split()
print(int(a) + int(b))
```

```text
두 수를 공백으로 구분해 입력: 3 5
8
```

숫자 여러 개를 한 번에 받을 때는 `map()`을 조합하는 방식이 깔끔합니다.

```python
a, b, c = map(int, input("세 수: ").split())
print(a + b + c)

numbers = list(map(int, input("여러 수: ").split()))
print(numbers)
```

`map(int, ...)`는 "각 조각을 `int`로 바꿔라"는 뜻입니다. `split()`의 결과가 문자열 리스트이기 때문에, 변환 없이 `sum()`을 하면 문자열이 이어 붙습니다.

```python
print(sum(map(int, "1 2 3".split())))    # 6
```

### 입력이 끝났는지 모를 때

온라인 저지(백준 등)에서는 입력 줄 수가 정해지지 않은 문제가 많습니다. 이때는 `sys.stdin`을 쓰는 편이 빠르고 안전합니다.

```python
import sys

for line in sys.stdin:
    line = line.strip()
    if not line:
        continue
    print(line)
```

`input()`은 내부적으로 한 줄씩 읽지만, 반복문에서 수만 줄을 처리하면 느립니다. 그럴 때는 아래처럼 전체를 한 번에 읽습니다.

```python
import sys

data = sys.stdin.read().split()
print(len(data))
```

> ⚠️ 위 두 예제는 터미널에서 직접 실행하면 입력이 끝나지 않아 멈춘 것처럼 보입니다. 리눅스/맥에서는 `Ctrl+D`, 윈도우에서는 `Ctrl+Z` 후 엔터를 눌러 입력을 끝낼 수 있습니다.

`input()`에 프롬프트를 넣으면, 출력 결과에 프롬프트가 함께 찍힌다는 점도 알아두세요. 온라인 저지처럼 출력만 채점하는 환경에서는 프롬프트를 넣지 않는 것이 좋습니다.

---

## 6. 여러 변수 다루기: 동시 할당과 교환

파이썬은 여러 변수에 값을 한 번에 넣을 수 있습니다.

```python
x = y = z = 0
print(x, y, z)          # 0 0 0

a, b = 10, 20
print(a, b)             # 10 20
```

임시 변수 없이 두 값을 바꾸는 것도 가능합니다.

```python
a, b = 10, 20
a, b = b, a
print(a, b)             # 20 10
```

이유는 오른쪽 `b, a`가 **먼저 튜플로 묶여 평가된 뒤** 왼쪽에 풀어 담기기 때문입니다. 내부적으로는 `(20, 10)`이라는 임시 튜플이 생겼다가 사라집니다.

반대로 개수가 맞지 않으면 `ValueError`가 납니다.

```python
a, b = 1, 2, 3
# ValueError: too many values to unpack (expected 2)
```

이때 남는 값을 한꺼번에 받고 싶다면 별표를 씁니다.

```python
first, *rest = [1, 2, 3, 4]
print(first)     # 1
print(rest)      # [2, 3, 4]
```

### `del`과 `id()`

변수 자체를 지우고 싶을 때는 `del`을 씁니다.

```python
temp = 100
del temp
# print(temp)   # NameError: name 'temp' is not defined
```

`id()`는 객체의 고유 식별자(메모리 주소에 해당)를 돌려줍니다. 두 변수가 같은 객체를 가리키는지 확인할 때 유용합니다.

```python
a = [1, 2]
b = a
c = [1, 2]
print(id(a) == id(b))    # True
print(id(a) == id(c))    # False
print(a is c)            # False (값은 같지만 다른 객체)
```

`is`는 **동일 객체**인지, `==`는 **값이 같은지**를 묻습니다. 숫자나 문자열처럼 작은 불변 값은 파이썬이 재사용(interning)하기 때문에 `is`가 우연히 `True`가 될 수도 있습니다. 그래서 "값 비교에는 `==`, `None` 비교에만 `is`"를 규칙으로 삼으세요.

---

## 7. 자주 하는 실수와 오류 해결

| 오류 메시지 | 원인 | 해결 |
|---|---|---|
| `NameError: name 'x' is not defined` | 변수를 만들기 전에 사용, 오타, `del` 후 사용 | 이름 철자 확인, 대입 순서 확인 |
| `TypeError: can only concatenate str (not "int") to str` | 문자열 + 숫자 | `str(숫자)` 또는 f-string 사용 |
| `TypeError: unsupported operand type(s) for +: 'int' and 'str'` | 숫자 + 문자열 | `int()`로 변환 |
| `ValueError: invalid literal for int() with base 10: '3.5'` | 소수 문자열을 `int()`로 변환 | `int(float("3.5"))` |
| `ValueError: too many values to unpack` | 좌변 변수 개수 부족 | `*rest` 사용 또는 개수 맞추기 |
| `SyntaxError: invalid syntax` | 괄호 누락, 예약어를 변수명으로 사용 | 해당 줄 확인, 이름 변경 |
| `IndentationError` | 들여쓰기 불일치 | 공백 4칸으로 통일 |
| `0.1 + 0.2 != 0.3` | 2진 부동소수 오차 | `math.isclose()`, `Decimal`, `round()` |
| `input()` 결과가 숫자처럼 안 더해짐 | `input()`은 항상 `str` | `int(input())` |
| `true`/`false`를 씀 | 파이썬은 대문자 | `True` / `False` |

### 들여쓰기에 대한 짧은 조언

파이썬은 중괄호가 아니라 **들여쓰기로 블록을 구분**합니다. 탭과 공백을 섞으면 `TabError`가 납니다. 편집기에서 "공백 4칸"으로 통일하고, 탭을 공백으로 자동 변환하는 설정을 켜두세요.

```python
if True:
    print("들여쓰기 4칸")      # ✅
```

```python
if True:
        print("들여쓰기 8칸")   # 동작은 하지만 권장하지 않음 (블록이 하나면 오류는 아님)
```

---

## 8. 스스로 점검하기

### 연습 1 — 나이 계산기

이름과 태어난 해를 입력받아, 2026년 기준 나이와 "안녕하세요, ○○님" 인사말을 출력하세요. (태어난 해는 숫자로 변환해야 합니다.)

**정답**

```python
name = input("이름: ")
birth_year = int(input("태어난 해: "))
age = 2026 - birth_year
print(f"안녕하세요, {name}님! 2026년 기준 만 {age}세입니다.")
```

### 연습 2 — 평균 구하기

세 과목 점수를 한 줄에 공백으로 입력받아 합계와 평균을 소수점 둘째 자리까지 출력하세요.

**정답**

```python
korean, math, english = map(int, input("세 과목 점수: ").split())
total = korean + math + english
average = total / 3
print(f"합계 {total}점, 평균 {average:.2f}점")
```

입력이 `90 85 100`이라면 출력은 `합계 275점, 평균 91.67점`입니다.

### 연습 3 — 타입 맞히기

다음 각 값의 `type()` 결과를 종이에 적어본 뒤, 코드로 확인하세요.

`10 / 2`, `10 // 2`, `10 % 3`, `2 ** 0.5`, `bool(0.0)`, `int("007")`

**정답**

```python
print(type(10 / 2))       # <class 'float'>  → 나눗셈 결과는 항상 float
print(type(10 // 2))      # <class 'int'>    → 몫
print(type(10 % 3))       # <class 'int'>    → 나머지
print(type(2 ** 0.5))     # <class 'float'>  → 제곱근
print(type(bool(0.0)))    # <class 'bool'>   → False
print(int("007"))         # 7
```

특히 **`/`는 결과가 정수여도 `float`** 라는 점이 중요합니다. `10 / 2`는 `5.0`입니다. 정수 몫이 필요하면 `//`를 쓰세요.

---

## 📝 마치며

1편에서 정리한 내용은 이것입니다.

- 변수는 값에 붙는 **이름표**입니다. 가변 객체는 이름표가 여러 개 붙을 수 있습니다.
- 기본 자료형은 `int`, `float`, `bool`, `None`, `str` 다섯 가지가 출발점입니다.
- 파이썬 `int`는 크기 제한이 없고, `float`는 2진 오차를 가집니다. 돈 계산에는 `Decimal`이나 정수를 쓰세요.
- `bool()`은 빈 값만 `False`로 평가합니다. `"0"`과 `" "`는 `True`입니다.
- `None` 비교는 `is`로, 값 비교는 `==`로 합니다.
- `input()`은 **항상 문자열**을 돌려줍니다. 숫자는 `int()`나 `map(int, ...)`로 변환하세요.
- `==`는 값, `is`는 동일 객체를 비교합니다.

다음 2편에서는 **문자열을 완전히 정복**합니다. 인덱싱과 슬라이싱의 함정, `split`/`join`/`replace`/`strip`, 그리고 실무에서 가장 많이 쓰는 f-string 서식까지 다룹니다. 문자열은 파이썬 코드에서 가장 자주 만나는 타입이니, 2편이 이 시리즈에서 가장 실용적인 편이 될 것입니다.

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> **1편 · 변수와 기본 자료형, 입출력** · [시리즈 전체 보기](/categories/#python) · [2편 문자열 →](/python/python-grammar-02-strings/)

오늘도 즐거운 코딩 하세요! 😊
