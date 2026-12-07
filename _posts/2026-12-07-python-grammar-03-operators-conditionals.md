---
layout: single
title: "[파이썬 문법 #03] 연산자와 조건문: if/elif/else, 진리값 평가, 삼항 연산자와 match"
classes: wide
toc: true
categories: [Python]
tags: [파이썬, Python, 파이썬문법, 조건문, 연산자, match, 삼항연산자]
excerpt: "산술·비교·논리 연산자의 정확한 동작과 if/elif/else, 그리고 파이썬 3.10의 match 문까지 정리했습니다. and/or가 True 대신 값을 돌려주는 이유, 음수 나눗셈의 함정, 조건문에서 자주 하는 실수도 함께 다룹니다."
---

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 2편 문자열](/python/python-grammar-02-strings/) · **3편 · 연산자와 조건문** · [시리즈 전체 보기](/categories/#python) · [4편 반복문 →](/python/python-grammar-04-loops/)

안녕하세요! 3편에서는 **연산자와 조건문**을 다룹니다.

프로그램은 결국 "계산하고, 비교하고, 갈림길에서 고르는" 일의 연속입니다. 그 계산과 비교를 담당하는 것이 연산자, 갈림길을 담당하는 것이 조건문입니다. 문법 자체는 어렵지 않지만, **파이썬 특유의 동작**을 모르면 조용히 틀린 코드가 만들어집니다. 대표적으로 이런 것들입니다.

- `and`와 `or`는 `True`/`False`가 아니라 **피연산자 중 하나를 그대로** 돌려줍니다.
- 음수에 `//`와 `%`를 쓰면 C나 자바와 결과가 다릅니다.
- `if answer == "y" or "Y":`는 **항상 참**입니다.
- 빈 리스트, 빈 문자열, `0`, `None`은 조건문에서 거짓으로 평가됩니다.

이 네 가지만 확실히 이해해도 실무 코드의 버그가 눈에 띄게 줄어듭니다.

---

## 1. 산술 연산자

| 연산자 | 의미 | 예 | 결과 |
|---|---|---|---|
| `+` | 더하기 / 문자열·리스트 연결 | `7 + 2` | `9` |
| `-` | 빼기 | `7 - 2` | `5` |
| `*` | 곱하기 / 반복 | `7 * 2` | `14` |
| `/` | 나누기 (결과는 항상 float) | `7 / 2` | `3.5` |
| `//` | 몫 (내림) | `7 // 2` | `3` |
| `%` | 나머지 | `7 % 2` | `1` |
| `**` | 거듭제곱 | `7 ** 2` | `49` |

```python
print(7 + 2, 7 - 2, 7 * 2, 7 / 2)
print(7 // 2, 7 % 2, 7 ** 2)
```

```text
9 5 14 3.5
3 1 49
```

### `/`는 정수여도 float

```python
print(10 / 2)          # 5.0
print(type(10 / 2))    # <class 'float'>
print(10 // 2)         # 5
```

정수 결과가 필요하면 `//`를 쓰세요. 다만 `//`는 **버림(truncate)이 아니라 내림(floor)** 입니다.

```python
print(7 // 2)      # 3
print(-7 // 2)     # -4   ← C/자바의 -3과 다르다
print(-7 % 2)      # 1    ← 나머지는 항상 0 이상
print(divmod(-7, 2))   # (-4, 1)
```

파이썬에서 `a == (a // b) * b + (a % b)`는 항상 성립합니다. 그래서 `-7 = (-4) * 2 + 1`이 됩니다. 이 규칙을 모르면 "음수 나머지가 왜 1이지?" 하고 헤매게 됩니다.

`divmod()`는 몫과 나머지를 한 번에 돌려줍니다.

```python
total_seconds = 3725
minutes, seconds = divmod(total_seconds, 60)
hours, minutes = divmod(minutes, 60)
print(f"{hours}시간 {minutes}분 {seconds}초")    # 1시간 2분 5초
```

### 거듭제곱은 오른쪽부터

```python
print(2 ** 3 ** 2)     # 512  ← 2 ** (3 ** 2)
print((2 ** 3) ** 2)   # 64
```

`**`는 결합 방향이 **오른쪽에서 왼쪽**입니다. 수학의 관례와 같습니다.

### 0으로 나누면 오류

```python
# print(1 / 0)     # ZeroDivisionError: division by zero
# print(1 % 0)     # ZeroDivisionError: integer modulo by zero
```

나누기 전에 0인지 확인하는 습관을 들이세요.

```python
def safe_rate(part, whole):
    return part / whole if whole else 0

print(safe_rate(3, 4))     # 0.75
print(safe_rate(3, 0))     # 0
```

---

## 2. 비교 연산자

| 연산자 | 의미 | 예 | 결과 |
|---|---|---|---|
| `==` | 값이 같다 | `3 == 3.0` | `True` |
| `!=` | 값이 다르다 | `3 != 4` | `True` |
| `<` `<=` | 작다 / 작거나 같다 | `2 < 3` | `True` |
| `>` `>=` | 크다 / 크거나 같다 | `3 >= 3` | `True` |
| `is` | 같은 객체다 | `None is None` | `True` |
| `in` | 포함되어 있다 | `"a" in "cat"` | `True` |

비교 결과는 항상 `bool`입니다.

```python
print(3 == 3.0)        # True  (값이 같으면 타입이 달라도 True)

num_i, num_f = 3, 3.0
print(num_i is num_f)  # False (서로 다른 객체)
print("a" in "cat")    # True
print("z" not in "cat")  # True
```

### 연쇄 비교

파이썬은 `0 < x < 10`을 수학처럼 쓸 수 있습니다.

```python
x = 5
print(0 < x < 10)          # True
print(0 < x and x < 10)    # True (위와 같은 뜻)
print(10 < x < 20)         # False
```

연쇄 비교는 `and`로 자동 연결되며, 앞의 조건이 거짓이면 뒤는 평가하지 않습니다. `x = 100`일 때 `0 < x < 10`은 `0 < 100`을 본 뒤 `100 < 10`에서 멈춥니다.

### `==`와 `is`

- `==`는 **값**을 비교합니다.
- `is`는 **같은 객체인지**(메모리상 동일한지)를 비교합니다.

값 비교에는 `==`, `None`·`True`·`False` 비교에는 `is`를 쓰는 것이 관례입니다.

```python
value = None
print(value is None)       # ✅ 관례
print(value == None)       # 동작은 하지만 권장하지 않음

flag = True
print(flag is True)        # ✅
print(flag == 1)           # True (bool이 int의 하위 클래스라서)
```

마지막 줄처럼 `True == 1`이 성립하기 때문에, "정수 1"과 "참"을 구분해야 하는 코드에서는 `is`가 안전합니다.

### 부동소수 비교

2편에서 다뤘듯 `0.1 + 0.2 == 0.3`은 `False`입니다.

```python
import math

print(0.1 + 0.2 == 0.3)                     # False
print(math.isclose(0.1 + 0.2, 0.3))         # True
```

---

## 3. 논리 연산자: `and`, `or`, `not`

| 연산자 | 규칙 | 결과 |
|---|---|---|
| `A and B` | A가 거짓이면 A, 아니면 B | 값을 그대로 반환 |
| `A or B` | A가 참이면 A, 아니면 B | 값을 그대로 반환 |
| `not A` | A의 진리값을 뒤집음 | 항상 `bool` |

```python
print(True and False)     # False
print(True or False)      # True
print(not True)           # False
```

여기까지는 다른 언어와 같습니다. 문제는 **`and`/`or`가 `bool`이 아니라 피연산자 자체를 돌려준다**는 점입니다.

```python
print(1 and 2)            # 2
print(0 and 2)            # 0
print(1 or 2)             # 1
print(0 or 2)             # 2
print("" or "기본값")      # 기본값
print("값" and "결과")      # 결과
```

이 동작은 "단락 평가(short-circuit)"의 자연스러운 결과입니다.

- `and`는 왼쪽이 거짓이면 **거기서 멈추고 왼쪽 값을** 돌려줍니다. 오른쪽을 볼 필요가 없기 때문입니다.
- `or`는 왼쪽이 참이면 **거기서 멈추고 왼쪽 값을** 돌려줍니다.

### 실무에서 유용한 활용

```python
# 1) 기본값 지정
username = input("이름: ").strip() or "익명"
print(username)

# 2) 안전한 접근 (앞이 None이면 뒤를 평가하지 않음)
config = {"debug": False}
print(config.get("debug") and "디버그 모드")
```

`or`를 이용한 기본값 지정은 아주 흔한 관용구입니다. 다만 **`0`, `""`, `[]`도 거짓**이라서 "0을 유효한 값으로 받아야 하는" 경우에는 쓰면 안 됩니다.

```python
count = 0
print(count or 10)     # 10  ← 0을 기본값으로 대체해 버림 (의도와 다를 수 있음)

# 0을 유효한 값으로 인정하려면
count = 0
print(count if count is not None else 10)   # 0
```

### 우선순위

`not` > `and` > `or` 순서입니다.

```python
print(True or False and False)     # True  → True or (False and False)
print((True or False) and False)   # False
```

헷갈릴 때는 **괄호를 쓰세요**. 우선순위를 외우는 것보다 괄호가 읽기 좋습니다.

### 단락 평가를 이용한 방어 코드

```python
data = None
# print(data["name"])              # TypeError

if data and "name" in data:
    print(data["name"])
else:
    print("데이터 없음")               # 데이터 없음
```

`data`가 `None`이면 `data and ...`에서 바로 멈추므로 `data["name"]`까지 가지 않습니다. 4편 이후에도 자주 나오는 패턴입니다.

---

## 4. 비트 연산자 (알아두면 좋은 정도)

| 연산자 | 의미 | 예 | 결과 |
|---|---|---|---|
| `&` | AND | `5 & 3` | `1` |
| `\|` | OR | `5 \| 3` | `7` |
| `^` | XOR | `5 ^ 3` | `6` |
| `~` | NOT | `~5` | `-6` |
| `<<` | 왼쪽 시프트 | `1 << 3` | `8` |
| `>>` | 오른쪽 시프트 | `8 >> 2` | `2` |

```python
print(5 & 3, 5 | 3, 5 ^ 3, ~5)
print(1 << 3, 8 >> 2)
print(bin(5), bin(3), bin(5 & 3))
```

```text
1 7 6 -6
8 2
0b101 0b11 0b1
```

`bool`에 `&`와 `|`를 쓰면 `and`/`or`와 비슷하게 동작하지만, **단락 평가가 없고 우선순위가 다릅니다.** 조건문에서는 `and`/`or`를 쓰세요. 비트 연산자는 플래그 조합, 해시, 암호화 같은 곳에서 주로 씁니다.

```python
READ, WRITE, EXEC = 0b100, 0b010, 0b001
perm = READ | WRITE
print(bool(perm & READ))      # True
print(bool(perm & EXEC))      # False
```

---

## 5. 대입 연산자

```python
x = 10
x += 5      # x = x + 5
x -= 3
x *= 2
x //= 4
x %= 4
x **= 2
print(x)    # 4
```

`+=`는 문자열·리스트에도 쓸 수 있습니다. 다만 **가변 객체에서는 동작이 다릅니다.**

```python
a = [1, 2]
b = a
b += [3]        # 리스트를 제자리에서 extend
print(a, b)     # [1, 2, 3] [1, 2, 3]  ← a도 바뀜

c = [1, 2]
d = c
d = d + [3]     # 새 리스트를 만들어 d에 재할당
print(c, d)     # [1, 2] [1, 2, 3]     ← c는 그대로
```

`+=`는 "제자리 수정", `+`는 "새 객체 생성"입니다. 튜플은 불변이므로 `+=`도 새 튜플을 만듭니다. 이 차이는 5편에서 다시 정리합니다.

---

## 6. 조건문: `if`, `elif`, `else`

가장 기본 형태입니다.

```python
score = 87

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"

print(grade)     # B
```

규칙은 세 가지입니다.

1. 조건 뒤에 **콜론(`:`)**
2. 조건이 참일 때 실행할 코드는 **들여쓰기**(보통 4칸)
3. 위에서부터 검사하고, **처음 참이 되는 블록 하나만** 실행

`elif`는 "그게 아니면, 만약"입니다. 순서가 중요합니다. 위 코드에서 `score >= 70`을 맨 위에 두면 87점도 C가 됩니다.

### 들여쓰기와 블록

```python
if True:
    print("블록 안")
print("블록 밖")       # 들여쓰기가 없으므로 항상 실행
```

들여쓰기가 어긋나면 `IndentationError` 또는 `TabError`가 납니다. 편집기 설정에서 탭을 공백 4칸으로 자동 변환하도록 해두세요.

### `pass`: 아직 비워두고 싶을 때

```python
def todo():
    pass        # 나중에 구현

if score > 100:
    pass        # 예외 상황, 일단 무시
else:
    print("정상 범위")
```

파이썬은 블록에 최소 한 줄이 필요합니다. 빈 블록을 두려면 `pass`를 씁니다. `...`(Ellipsis)도 같은 용도로 쓰입니다.

### 중첩을 줄이는 법: 조기 반환

조건이 여러 개 겹치면 들여쓰기가 깊어집니다.

```python
def process(user):
    if user is not None:
        if user.get("active"):
            if user.get("email"):
                return f"{user['email']}로 발송"
    return "발송 불가"
```

이렇게 **예외 상황을 먼저 걸러내고 빠져나오는** 방식(early return)이 읽기 쉽습니다.

```python
def process(user):
    if user is None:
        return "발송 불가"
    if not user.get("active"):
        return "발송 불가"
    if not user.get("email"):
        return "발송 불가"
    return f"{user['email']}로 발송"
```

중첩이 3단을 넘어가면 "이 함수가 너무 많은 일을 하고 있지 않은가"를 의심해 보세요. 6편에서 다루는 함수 분리로 대부분 해결됩니다.

### `in`으로 여러 값 중 하나인지 검사

```python
color = "red"

# ❌ 길고 반복적
if color == "red" or color == "green" or color == "blue":
    print("삼원색")

# ✅ 짧고 명확
if color in ("red", "green", "blue"):
    print("삼원색")
```

`in`은 문자열, 리스트, 튜플, 집합, 딕셔너리(키) 모두에 쓸 수 있습니다.

---

## 7. 진리값 평가: 무엇이 참이고 무엇이 거짓인가

파이썬은 조건식에 `bool`이 아닌 값도 넣을 수 있습니다. 이때 내부적으로 `bool()`이 적용됩니다.

| 거짓으로 평가되는 값 | 참으로 평가되는 값 |
|---|---|
| `False`, `None` | `True` |
| `0`, `0.0`, `0j` | 0이 아닌 모든 수 |
| `""` (빈 문자열) | `"0"`, `" "`, `"False"` 등 비어 있지 않은 문자열 |
| `[]`, `()`, `{}`, `set()` | 요소가 하나라도 있는 모든 묶음 |
| `range(0)` | `range(1)` 이상 |

```python
values = [0, 1, "", "0", [], [0], None, "None", {}, {"a": 1}]
for v in values:
    print(f"{v!r:<10} → {bool(v)}")
```

```text
0          → False
1          → True
''         → False
'0'        → True
[]         → False
[0]        → True
None       → False
'None'     → True
{}         → False
{'a': 1}   → True
```

이 규칙 덕분에 파이썬에서는 `if len(items) > 0:` 대신 `if items:`라고 씁니다.

```python
items = [1, 2, 3]
if items:
    print(f"{len(items)}개 있습니다")
```

다만 **"값이 없는 것"과 "0"을 구분해야 하는 경우**에는 명시적으로 비교하세요.

```python
quantity = 0

if quantity:                 # False로 평가됨
    print("주문 있음")

if quantity is not None:     # 0도 유효한 값으로 처리
    print(f"수량: {quantity}")
```

### `if not x`와 `if x is None`은 다릅니다

```python
x = 0
print(not x)          # True
print(x is None)      # False
```

"0이나 빈 값을 걸러내고 싶은지", "진짜 `None`만 걸러내고 싶은지"를 먼저 정해야 합니다.

---

## 8. 삼항 연산자(조건부 표현식)

"참일 때 값 if 조건 else 거짓일 때 값" 형태입니다.

```python
age = 20
status = "성인" if age >= 18 else "미성년자"
print(status)      # 성인

score = 75
grade = "합격" if score >= 60 else "불합격"
print(grade)       # 합격
```

`if`/`else`를 여러 줄로 쓰는 것보다 짧고, 값을 바로 대입할 수 있어 편리합니다. 다만 **중첩하면 읽기 어려워집니다.**

```python
# ❌ 읽기 어려움
label = "높음" if n > 80 else "보통" if n > 50 else "낮음"

# ✅ 차라리 if 문
if n > 80:
    label = "높음"
elif n > 50:
    label = "보통"
else:
    label = "낮음"
```

또 하나 주의할 점은 **`else`가 필수**라는 것입니다. `x = "a" if cond`는 문법 오류입니다.

```python
# x = "a" if True      # SyntaxError: expected 'else' after 'if' expression
```

함수 인자로도 자주 씁니다.

```python
def greet(name=None):
    return f"안녕하세요, {name if name else '손님'}님"

print(greet())          # 안녕하세요, 손님님
print(greet("인구"))     # 안녕하세요, 인구님
```

---

## 9. `match` 문 (파이썬 3.10+)

`match`는 "값의 모양"을 보고 분기하는 문법입니다. `if/elif`로 길게 늘어놓던 코드를 정리할 수 있습니다.

### 기본: 리터럴 매칭

```python
def http_message(code):
    match code:
        case 200:
            return "OK"
        case 301 | 302:
            return "리다이렉트"
        case 404:
            return "찾을 수 없음"
        case 500:
            return "서버 오류"
        case _:
            return "알 수 없음"

print(http_message(200))    # OK
print(http_message(302))    # 리다이렉트
print(http_message(418))    # 알 수 없음
```

- `case 301 | 302:`는 "둘 중 하나"라는 뜻입니다(`or` 패턴).
- `case _:`는 나머지 전부(와일드카드)입니다. `if`의 `else`에 해당합니다.
- `match`는 **비교가 아니라 구조 분해**에 가깝습니다. 그래서 `case` 뒤에는 변수명이 올 수 있고, 그 변수에 값이 담깁니다.

### 가드(조건) 붙이기

```python
def grade(score):
    match score:
        case 100:
            return "만점"
        case s if s >= 90:
            return "A"
        case s if s >= 80:
            return "B"
        case _:
            return "C"

print(grade(100), grade(95), grade(85), grade(70))   # 만점 A B C
```

`case s if s >= 90:`은 "값을 `s`에 담고, `s >= 90`이면 실행"입니다.

### 튜플 구조 분해

```python
def describe(point):
    match point:
        case (0, 0):
            return "원점"
        case (x, 0):
            return f"x축 위: x={x}"
        case (0, y):
            return f"y축 위: y={y}"
        case (x, y):
            return f"일반 좌표: ({x}, {y})"

print(describe((0, 0)))     # 원점
print(describe((5, 0)))     # x축 위: x=5
print(describe((3, 4)))     # 일반 좌표: (3, 4)
```

### 딕셔너리 패턴

```python
def handle(event):
    match event:
        case {"type": "click", "x": x, "y": y}:
            return f"클릭 ({x}, {y})"
        case {"type": "key", "key": k}:
            return f"키 입력 {k}"
        case {"type": t}:
            return f"기타 이벤트: {t}"
        case _:
            return "형식 오류"

print(handle({"type": "click", "x": 10, "y": 20}))   # 클릭 (10, 20)
print(handle({"type": "key", "key": "Enter"}))       # 키 입력 Enter
print(handle({"type": "scroll"}))                    # 기타 이벤트: scroll
```

딕셔너리 패턴은 **지정한 키가 모두 있어야** 매칭됩니다. 추가 키가 있어도 상관없습니다.

### `match`를 쓸 때 주의할 점

```python
value = 10
match value:
    case 10:
        print("10입니다")
    case value:              # ⚠️ 이건 "값이 10인지"가 아니라 "무조건 잡는" 패턴
        print("다른 값")
```

마지막 `case value:`는 와일드카드와 같아서 모든 값을 잡습니다. 변수 패턴은 항상 매칭되므로 **맨 마지막에만** 두세요. 그리고 `case` 안의 변수는 match 문을 빠져나와도 남아 있을 수 있으니, 같은 이름을 다른 용도로 쓰고 있었다면 덮어쓰기에 주의해야 합니다.

> 💡 `match`는 3.10 이상에서만 동작합니다. 3.9 이하와 호환이 필요하면 `if/elif`를 쓰세요.

---

## 10. 자주 하는 실수와 오류 해결

| 오류/증상 | 원인 | 해결 |
|---|---|---|
| `if x = 10:` → `SyntaxError` | 대입 `=`를 비교로 사용 | `==` 사용 |
| `if answer == "y" or "Y":`가 항상 참 | `or "Y"`가 항상 참 | `if answer in ("y", "Y"):` |
| `elif` 순서 때문에 결과가 이상함 | 넓은 조건을 먼저 검사 | 좁은 조건부터 위에 배치 |
| `IndentationError` / `TabError` | 들여쓰기 불일치, 탭·공백 혼용 | 공백 4칸 통일 |
| `ZeroDivisionError` | 0으로 나눔 | 나누기 전 0 확인 |
| `-7 // 2`가 `-3`이 아닌 `-4` | 내림(floor) 나눗셈 | 의도 확인, 필요하면 `int(a / b)` |
| `"1" == 1`이 `False` | 타입이 다름 | `int()`로 변환 |
| `0.1 + 0.2 == 0.3`이 `False` | 부동소수 오차 | `math.isclose()` |
| `if items:`가 의도와 다르게 동작 | 빈 묶음을 거짓으로 평가 | `if items is not None:` |
| `match` 문에서 `SyntaxError` | 3.9 이하 | 3.10+ 또는 `if/elif` |
| `case value:`가 모든 값을 잡음 | 변수 패턴은 항상 매칭 | 맨 마지막에 두거나 `_` 사용 |

### 조건문을 읽기 쉽게 쓰는 팁

```python
# ❌ 부정문이 겹치면 읽기 어렵다
if not (user is None or not user.get("active")):
    send(user)

# ✅ 긍정문으로
if user is not None and user.get("active"):
    send(user)
```

```python
# ❌ 매직 넘버
if status == 3:
    ...

# ✅ 의미 있는 이름
STATUS_DONE = 3
if status == STATUS_DONE:
    ...
```

---

## 11. 스스로 점검하기

### 연습 1 — 윤년 판별

연도를 입력받아 윤년이면 `"윤년"`, 아니면 `"평년"`을 출력하세요. 윤년은 **4의 배수이면서 100의 배수가 아니거나, 400의 배수**입니다.

**정답**

```python
year = int(input("연도: "))

if (year % 4 == 0 and year % 100 != 0) or year % 400 == 0:
    print("윤년")
else:
    print("평년")
```

`2000`은 윤년, `1900`은 평년, `2024`는 윤년, `2026`은 평년입니다.

### 연습 2 — 요금 계산

나이가 65세 이상이거나 7세 이하면 무료, 8~19세는 5,000원, 그 외에는 10,000원을 출력하세요.

**정답**

```python
age = int(input("나이: "))

if age >= 65 or age <= 7:
    fee = 0
elif age <= 19:
    fee = 5000
else:
    fee = 10000

print(f"입장료: {fee:,}원")
```

### 연습 3 — `match`로 메뉴 처리

입력이 `"1"`이면 `"커피"`, `"2"`이면 `"차"`, `"3"`이면 `"주스"`, 그 외에는 `"메뉴에 없습니다"`를 출력하는 함수를 `match`로 작성하세요.

**정답**

```python
def menu(choice):
    match choice:
        case "1":
            return "커피"
        case "2":
            return "차"
        case "3":
            return "주스"
        case _:
            return "메뉴에 없습니다"

for c in ["1", "3", "9"]:
    print(c, "→", menu(c))
```

```text
1 → 커피
3 → 주스
9 → 메뉴에 없습니다
```

---

## 📝 마치며

3편의 핵심을 정리합니다.

- `/`는 항상 float, `//`는 내림, `%`는 항상 0 이상입니다. 음수에서는 C·자바와 다릅니다.
- `==`는 값, `is`는 동일 객체를 비교합니다. `None`과 `bool` 비교에는 `is`를 쓰세요.
- `and`/`or`는 `bool`이 아니라 **피연산자를 그대로** 돌려줍니다. 단락 평가 덕분에 `x and x.attr` 같은 방어 코드가 가능합니다.
- `or`를 기본값으로 쓸 때는 `0`, `""`, `[]`도 거짓이라는 점을 조심하세요.
- 조건문에서 `not`, `and`, `or`의 우선순위가 헷갈리면 괄호를 쓰세요.
- 빈 값은 거짓으로 평가됩니다. `if items:`는 파이써닉하지만, `0`과 `None`을 구분해야 할 때는 명시적으로 비교하세요.
- 삼항 연산자는 한 번만 쓸 때 읽기 좋습니다. 중첩은 `if` 문으로 푸세요.
- `match`는 3.10+의 구조 분해 문법입니다. 변수 패턴은 모든 값을 잡으므로 마지막에 두세요.

다음 4편에서는 **반복문**을 다룹니다. `for`와 `while`의 차이, `range`의 끝값 규칙, `enumerate`와 `zip`으로 인덱스와 여러 리스트를 동시에 다루는 법, 그리고 컴프리헨션의 첫걸음까지 정리합니다. 반복문은 코드의 양을 가장 극적으로 줄여주는 문법이니 기대해 주세요.

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 2편 문자열](/python/python-grammar-02-strings/) · **3편 · 연산자와 조건문** · [시리즈 전체 보기](/categories/#python) · [4편 반복문 →](/python/python-grammar-04-loops/)

오늘도 즐거운 코딩 하세요! 😊
