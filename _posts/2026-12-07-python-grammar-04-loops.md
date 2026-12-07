---
layout: single
title: "[파이썬 문법 #04] 반복문 마스터: for, while, range, enumerate, zip, 컴프리헨션 입문"
classes: wide
toc: true
categories: [Python]
tags: [파이썬, Python, 파이썬문법, 반복문, for, while, enumerate, zip, 컴프리헨션]
excerpt: "for와 while의 차이, range의 끝값 규칙, enumerate·zip으로 인덱스와 여러 리스트를 함께 다루는 법, 그리고 컴프리헨션 입문까지 한 편에 정리했습니다. 반복문 안에서 리스트를 수정하면 생기는 버그와 무한 루프 탈출법도 다룹니다."
---

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 3편 연산자와 조건문](/python/python-grammar-03-operators-conditionals/) · **4편 · 반복문** · [시리즈 전체 보기](/categories/#python) · [5편 자료구조 4종 →](/python/python-grammar-05-data-structures/)

안녕하세요! 4편에서는 **반복문**을 다룹니다.

반복문은 "같은 일을 여러 번" 하게 해주는 문법입니다. 프로그래밍이 사람보다 빠른 이유의 절반은 여기에 있습니다. 10만 건의 데이터를 처리하든, 1,000개의 파일을 읽든, 코드는 똑같이 한 줄씩 실행됩니다.

파이썬의 반복문은 다른 언어보다 단순합니다. **`for`는 "묶음의 각 요소를 하나씩"**, **`while`은 "조건이 참인 동안"** 입니다. C나 자바처럼 `for (i = 0; i < n; i++)`를 쓸 필요가 없습니다. 대신 `range`, `enumerate`, `zip`, 컴프리헨션이라는 강력한 도구가 함께 제공됩니다. 이번 편에서 그 네 가지를 모두 익혀 보겠습니다.

---

## 1. `for`: 묶음의 요소를 하나씩

```python
fruits = ["사과", "바나나", "체리"]

for fruit in fruits:
    print(fruit)
```

```text
사과
바나나
체리
```

`for 변수 in 반복가능객체:` 형태입니다. `fruits`의 요소가 하나씩 `fruit`에 담기고, 들여쓰기된 블록이 반복됩니다.

### 문자열, 튜플, 딕셔너리, 집합도 순회됩니다

```python
for ch in "abc":
    print(ch, end=" ")
print()

for n in (1, 2, 3):
    print(n, end=" ")
print()

for key in {"a": 1, "b": 2}:
    print(key, end=" ")
print()

for value in {"a": 1, "b": 2}.values():
    print(value, end=" ")
print()
```

```text
a b c
1 2 3
a b
1 2
```

딕셔너리를 그냥 순회하면 **키**가 나옵니다. 값이 필요하면 `.values()`, 둘 다 필요하면 `.items()`를 씁니다.

```python
prices = {"apple": 1200, "banana": 800}

for name, price in prices.items():
    print(f"{name}: {price:,}원")
```

```text
apple: 1,200원
banana: 800원
```

> 💡 파이썬 3.7부터 딕셔너리는 **입력 순서를 유지**합니다. 예전처럼 "순서가 보장되지 않는다"고 걱정하지 않아도 됩니다. 다만 집합(`set`)은 순서가 없으므로 출력 순서가 실행마다 달라질 수 있습니다.

---

## 2. `range`: 숫자 범위 만들기

`range()`는 숫자를 메모리에 모두 만들지 않고 **필요할 때 하나씩 생성**하는 객체입니다. `list(range(...))`로 확인할 수 있습니다.

```python
print(range(5))              # range(0, 5)
print(list(range(5)))        # [0, 1, 2, 3, 4]
print(list(range(1, 6)))     # [1, 2, 3, 4, 5]
print(list(range(0, 10, 2))) # [0, 2, 4, 6, 8]
print(list(range(5, 0, -1))) # [5, 4, 3, 2, 1]
```

**`stop`은 포함되지 않습니다.** `range(1, 6)`은 1부터 5까지입니다. "1부터 6까지"라고 생각하고 `range(1, 6)`을 쓰면 6이 빠지므로, `range(1, 7)`처럼 **끝값 + 1**을 넣는 습관이 필요합니다.

```python
for i in range(3):
    print(i, end=" ")
print()
# 0 1 2
```

`range`는 시작값을 생략하면 0, 간격을 생략하면 1입니다.

```python
print(list(range(3)))          # [0, 1, 2]
print(list(range(2, 8, 3)))    # [2, 5]
print(len(range(0, 10, 2)))    # 5
print(5 in range(1, 10))       # True
```

`range` 객체는 `in` 연산과 `len()`을 지원합니다. 리스트로 바꾸지 않아도 됩니다.

### 실무에서 자주 쓰는 range 패턴

```python
# 1부터 n까지 합
n = 10
total = 0
for i in range(1, n + 1):
    total += i
print(total)        # 55

# n번 반복 (값이 필요 없을 때)
for _ in range(3):
    print("재시도")
```

값이 필요 없을 때는 관례적으로 `_`를 씁니다. "이 변수는 쓰지 않는다"는 표시입니다.

```python
# 거꾸로 출력
for i in range(5, 0, -1):
    print(i, end=" ")
print()
# 5 4 3 2 1
```

---

## 3. `while`: 조건이 참인 동안

```python
count = 0
while count < 3:
    print(count)
    count += 1
```

```text
0
1
2
```

`while`은 **반복 횟수를 미리 모를 때** 씁니다. 대표적으로 "조건을 만족할 때까지 입력받기"입니다.

```python
while True:
    answer = input("계속할까요? (y/n): ").strip().lower()
    if answer == "y":
        print("계속합니다")
        break
    if answer == "n":
        print("종료합니다")
        break
    print("y 또는 n을 입력하세요")
```

`while True` + `break`는 가장 흔한 입력 검증 패턴입니다. 조건을 위에 몰아넣으려다 보면 코드가 꼬이기 쉬운데, 이 방식은 "일단 받고, 유효하면 빠져나간다"로 읽기 쉽습니다.

### 무한 루프에 빠졌을 때

터미널에서 `Ctrl+C`를 누르면 `KeyboardInterrupt`로 중단됩니다. 주피터 노트북에서는 정지(■) 버튼을 누르세요.

무한 루프는 대부분 **조건 변수를 갱신하지 않았거나**, 갱신 위치가 블록 밖에 있어서 생깁니다.

```python
# ❌ count가 증가하지 않아 영원히 반복
# count = 0
# while count < 3:
#     print(count)

# ✅ 반복 블록 안에서 갱신
count = 0
while count < 3:
    print(count)
    count += 1
```

### `break`, `continue`, `else`

| 키워드 | 동작 |
|---|---|
| `break` | 반복문을 **즉시 종료**하고 빠져나감 |
| `continue` | 이번 회차를 **건너뛰고** 다음 회차로 |
| `else` | 반복문이 **break 없이 끝났을 때** 실행 |

```python
for i in range(1, 10):
    if i % 2 == 0:
        continue        # 짝수는 건너뛴다
    if i > 7:
        break           # 7을 넘으면 멈춘다
    print(i, end=" ")
print()
# 1 3 5 7
```

`for ... else`는 처음 보면 낯설지만, "끝까지 찾았는데 없더라"를 표현할 때 유용합니다.

```python
target = 5
for n in [1, 3, 7, 9]:
    if n == target:
        print("찾았습니다")
        break
else:
    print("목록에 없습니다")     # break 없이 끝났으므로 실행됨
```

```text
목록에 없습니다
```

`else` 블록은 `break`로 빠져나가면 실행되지 않습니다. 플래그 변수(`found = False`)를 쓰지 않아도 되는 장점이 있습니다.

---

## 4. 중첩 반복문

반복문 안에 반복문을 넣을 수 있습니다. 대표적인 예가 구구단입니다.

```python
for dan in range(2, 4):
    for n in range(1, 4):
        print(f"{dan} x {n} = {dan * n}")
    print("-" * 12)
```

```text
2 x 1 = 2
2 x 2 = 4
2 x 3 = 6
------------
3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
------------
```

### `break`는 가장 안쪽 반복문만 빠져나갑니다

이건 정말 자주 하는 실수입니다.

```python
for i in range(3):
    for j in range(3):
        if j == 1:
            break       # 안쪽 for만 종료, 바깥 for는 계속
    print(f"i={i} 끝")

# i=0 끝
# i=1 끝
# i=2 끝
```

바깥까지 한 번에 빠져나가려면 **플래그**나 **함수 + `return`** 을 씁니다.

```python
def find_pair(pairs, target):
    for a, b in pairs:
        if a + b == target:
            return (a, b)
    return None

pairs = [(1, 2), (3, 4), (5, 6)]
print(find_pair(pairs, 9))     # (3, 4)
```

함수 안이라면 `return`이 가장 깔끔합니다. 반복문이 깊어질수록 "함수로 빼는 것"이 정답인 경우가 많습니다.

### 별 찍기: 반복문 감각 익히기

```python
for i in range(1, 6):
    print("*" * i)
```

```text
*
**
***
****
*****
```

```python
for i in range(1, 6):
    print(" " * (5 - i) + "*" * (2 * i - 1))
```

```text
    *
   ***
  *****
 *******
*********
```

---

## 5. `enumerate`: 인덱스와 값을 함께

```python
fruits = ["사과", "바나나", "체리"]

for i, fruit in enumerate(fruits):
    print(i, fruit)
```

```text
0 사과
1 바나나
2 체리
```

`enumerate`는 인덱스와 값을 **튜플로** 돌려줍니다. `range(len(fruits))`로 인덱스를 만들고 `fruits[i]`로 접근하는 방식보다 짧고 안전합니다.

```python
# ❌ 파이써닉하지 않음
for i in range(len(fruits)):
    print(i, fruits[i])

# ✅
for i, fruit in enumerate(fruits):
    print(i, fruit)
```

### 1부터 시작하고 싶을 때

```python
for rank, name in enumerate(["김", "이", "박"], start=1):
    print(f"{rank}등: {name}")
```

```text
1등: 김
2등: 이
3등: 박
```

`start`는 0.5나 100처럼 정수면 아무 값이나 가능합니다.

### 인덱스를 이용해 리스트 수정하기

`enumerate`는 "값을 바꿔야 할 때" 특히 유용합니다.

```python
scores = [90, 55, 78, 40]

for i, score in enumerate(scores):
    if score < 60:
        scores[i] = 60

print(scores)     # [90, 60, 78, 60]
```

값만 순회하면서 `score = 60`을 해도 리스트는 바뀌지 않습니다. `for score in scores:`에서 `score`는 값의 복사본이기 때문입니다.

---

## 6. `zip`: 여러 묶음을 나란히

```python
names = ["사과", "바나나", "체리"]
prices = [1200, 800, 4500]

for name, price in zip(names, prices):
    print(f"{name}: {price:,}원")
```

```text
사과: 1,200원
바나나: 800원
체리: 4,500원
```

`zip`은 여러 반복가능객체에서 **같은 위치의 요소를 묶어** 줍니다. 세 개 이상도 됩니다.

```python
for name, price, qty in zip(["a", "b"], [100, 200], [1, 2]):
    print(name, price, qty)
```

### 길이가 다르면 짧은 쪽에 맞춰집니다

```python
print(list(zip([1, 2, 3], ["a", "b"])))     # [(1, 'a'), (2, 'b')]
```

이 동작은 조용히 데이터를 버릴 수 있어 위험합니다. 파이썬 3.10부터는 `strict=True`로 길이가 다르면 오류를 낼 수 있습니다.

```python
# list(zip([1, 2, 3], ["a", "b"], strict=True))
# ValueError: zip() argument 2 is shorter than argument 1
```

데이터를 합치는 코드라면 `strict=True`를 습관처럼 붙이세요.

### 두 리스트를 딕셔너리로

```python
keys = ["a", "b", "c"]
values = [1, 2, 3]
print(dict(zip(keys, values)))     # {'a': 1, 'b': 2, 'c': 3}
```

### 반대로 풀기(unzip)

```python
pairs = [("a", 1), ("b", 2)]
letters, numbers = zip(*pairs)
print(letters)     # ('a', 'b')
print(numbers)     # (1, 2)
```

`*pairs`는 리스트를 각 요소로 풀어 `zip`에 전달합니다. `zip(*[[1, 2], [3, 4]])`는 `zip([1, 2], [3, 4])`와 같습니다.

---

## 7. 컴프리헨션 입문

컴프리헨션은 **반복문으로 리스트를 만드는 일을 한 줄로** 표현하는 문법입니다.

```python
# 일반 반복문
squares = []
for x in range(1, 6):
    squares.append(x ** 2)
print(squares)      # [1, 4, 9, 16, 25]

# 컴프리헨션
squares = [x ** 2 for x in range(1, 6)]
print(squares)      # [1, 4, 9, 16, 25]
```

형태는 `[표현식 for 변수 in 반복가능객체]`입니다. "각 x에 대해 x**2를 모아 리스트로 만들어라"로 읽으면 됩니다.

### 조건 붙이기

```python
numbers = range(1, 11)

evens = [x for x in numbers if x % 2 == 0]
print(evens)        # [2, 4, 6, 8, 10]

labels = ["짝" if x % 2 == 0 else "홀" for x in range(1, 6)]
print(labels)       # ['홀', '짝', '홀', '짝', '홀']
```

`if`를 뒤에 붙이면 **걸러내기**, 앞에 붙이면 **값 바꾸기**입니다. 두 개를 함께 쓸 수도 있습니다.

```python
result = [x * 10 for x in range(1, 11) if x % 3 == 0]
print(result)       # [30, 60, 90]
```

### 문자열 다루기에도 유용

```python
words = ["  Apple ", " banana", "CHERRY  "]
cleaned = [w.strip().lower() for w in words]
print(cleaned)      # ['apple', 'banana', 'cherry']

lengths = [len(w) for w in cleaned]
print(lengths)      # [5, 6, 6]
```

### 중첩 컴프리헨션

```python
pairs = [(x, y) for x in range(1, 4) for y in range(2, 4)]
print(pairs)
```

```text
[(1, 2), (1, 3), (2, 2), (2, 3), (3, 2), (3, 3)]
```

읽는 순서는 **왼쪽 `for`가 바깥, 오른쪽 `for`가 안쪽**입니다. 중첩이 두 단계를 넘으면 차라리 일반 반복문이 읽기 좋습니다.

### 집합·딕셔너리 컴프리헨션

```python
print({x % 3 for x in range(10)})          # {0, 1, 2}
print({x: x ** 2 for x in range(1, 5)})    # {1: 1, 2: 4, 3: 9, 4: 16}
```

딕셔너리 컴프리헨션은 키와 값을 함께 지정합니다. 리스트를 딕셔너리로 바꿀 때 자주 씁니다.

```python
words = ["apple", "banana", "cherry"]
print({w: len(w) for w in words})     # {'apple': 5, 'banana': 6, 'cherry': 6}
```

### 컴프리헨션을 쓰면 안 되는 경우

```python
# ❌ 부수 효과(출력)만을 위한 컴프리헨션
[print(x) for x in range(3)]

# ✅ 그냥 for 문
for x in range(3):
    print(x)
```

컴프리헨션은 **새 묶음을 만들 때** 씁니다. 결과를 쓰지 않고 부수 효과만 원한다면 일반 `for`가 맞습니다. 또 너무 길어지면(조건 2개 + 중첩) 읽기 어려워지니, 그때는 풀어 쓰세요.

> 💡 대괄호 대신 소괄호를 쓰면 **제너레이터 표현식**이 됩니다. `(x ** 2 for x in range(5))`는 리스트를 만들지 않고 하나씩 생성합니다. 이 내용은 10편에서 자세히 다룹니다.

---

## 8. 실전 패턴

### ① 합계·평균·최댓값

```python
scores = [88, 92, 79, 95, 61]

total = 0
for s in scores:
    total += s
print(f"합계 {total}, 평균 {total / len(scores):.1f}")
```

```text
합계 415, 평균 83.0
```

파이썬 내장 함수를 쓰면 더 짧습니다.

```python
print(sum(scores), max(scores), min(scores), len(scores))
```

다만 "가장 큰 값의 위치"처럼 인덱스가 필요하면 직접 찾습니다.

```python
best_idx = 0
for i, s in enumerate(scores):
    if s > scores[best_idx]:
        best_idx = i
print(best_idx, scores[best_idx])     # 3 95
```

### ② 개수 세기

```python
logs = ["ERROR", "INFO", "ERROR", "WARN", "ERROR"]
counts = {}

for level in logs:
    counts[level] = counts.get(level, 0) + 1

print(counts)     # {'ERROR': 3, 'INFO': 1, 'WARN': 1}
```

`counts.get(level, 0)`은 "키가 있으면 그 값, 없으면 0"입니다. 딕셔너리 기본 패턴이니 꼭 익혀두세요(5편에서 더 자세히).

### ③ 리스트를 그룹으로 나누기

```python
records = [("김", "A"), ("이", "B"), ("박", "A")]
groups = {}

for name, team in records:
    groups.setdefault(team, []).append(name)

print(groups)     # {'A': ['김', '박'], 'B': ['이']}
```

### ④ 여러 줄 입력 처리

```python
import sys

total = 0
for line in sys.stdin:
    line = line.strip()
    if not line:
        continue
    total += int(line)
print(total)
```

파일을 읽을 때도 같은 형태를 씁니다(8편).

### ⑤ 반복문으로 파일명 만들기

```python
for i in range(1, 4):
    filename = f"report_{i:02d}.csv"
    print(filename)
```

```text
report_01.csv
report_02.csv
report_03.csv
```

---

## 9. 반복문에서 자주 하는 실수

| 오류/증상 | 원인 | 해결 |
|---|---|---|
| `range(1, 6)`에 6이 안 나옴 | `stop` 미포함 | `range(1, 7)` |
| 반복문이 끝나지 않음 | 조건 변수 갱신 누락, 갱신 위치 오류 | 블록 안에서 갱신, `break` 확인 |
| `IndexError` | `range(len(...))`에서 범위 초과 | `enumerate`, `zip` 사용 |
| 리스트를 순회하며 `remove()` | 인덱스가 밀림 | 새 리스트 컴프리헨션으로 필터링 |
| `break`했는데 바깥 루프가 계속됨 | `break`는 안쪽만 종료 | 플래그, 함수 `return` |
| `for` 변수가 반복 후에도 남음 | 파이썬은 블록 스코프가 없음 | 반복 후 값 사용 주의 |
| `zip` 결과가 짧음 | 짧은 쪽 기준으로 잘림 | `strict=True`(3.10+) |
| `TypeError: 'int' object is not iterable` | `for x in 5` | `for x in range(5)` |
| `TypeError: 'NoneType' object is not iterable` | 함수가 `None` 반환 | 반환값 확인 |
| 컴프리헨션이 너무 김 | 중첩·조건 과다 | 일반 `for`로 풀기 |

### 리스트를 순회하면서 수정하지 마세요

```python
nums = [1, 2, 3, 4, 5, 6]

# ❌ 짝수를 지우려는 의도인데 결과가 틀림
for n in nums:
    if n % 2 == 0:
        nums.remove(n)
print(nums)        # [1, 3, 5]  ← 이번엔 맞아 보이지만...

nums = [2, 4, 6]
for n in nums:
    if n % 2 == 0:
        nums.remove(n)
print(nums)        # [4]  ← 엉망
```

순회 중 리스트가 바뀌면 인덱스가 밀려 일부 요소를 건너뜁니다. **새 리스트를 만드는 것이 정답**입니다.

```python
nums = [2, 4, 6]
nums = [n for n in nums if n % 2 != 0]
print(nums)        # []
```

### 반복 변수는 블록 밖에서도 살아 있습니다

```python
for i in range(3):
    pass
print(i)       # 2  ← 파이썬에는 블록 스코프가 없다
```

C나 자바에 익숙하면 의외입니다. 반복이 끝난 뒤 `i`를 다른 용도로 쓰면 예상치 못한 값이 들어 있을 수 있습니다. 함수 안이면 지역 변수로 남고, 모듈 수준이면 전역에 남습니다.

---

## 10. 스스로 점검하기

### 연습 1 — 1부터 100까지의 짝수 합

`for`와 `if`를 사용해 1~100 중 짝수의 합을 구하세요. (정답은 2550)

**정답**

```python
total = 0
for n in range(1, 101):
    if n % 2 == 0:
        total += n
print(total)      # 2550

# 컴프리헨션으로도
print(sum(n for n in range(1, 101) if n % 2 == 0))   # 2550
```

### 연습 2 — 단어 길이 표

문장을 입력받아, 각 단어와 그 길이를 `enumerate`로 번호를 붙여 출력하세요.

**정답**

```python
sentence = input("문장: ")
for i, word in enumerate(sentence.split(), start=1):
    print(f"{i}. {word} ({len(word)}자)")
```

`"파이썬 문법 시리즈"`를 입력하면 이렇게 나옵니다.

```text
1. 파이썬 (3자)
2. 문법 (2자)
3. 시리즈 (3자)
```

### 연습 3 — 구구단 표

2단부터 9단까지를 `for` 중첩으로 출력하되, 각 단의 끝에 빈 줄을 넣으세요.

**정답**

```python
for dan in range(2, 10):
    for n in range(1, 10):
        print(f"{dan} x {n} = {dan * n}")
    print()
```

### 연습 4 — 리스트 필터링

`[3, 12, 7, 25, 8, 30]`에서 10 이상인 값만 골라 두 배로 만든 리스트를 컴프리헨션으로 만드세요.

**정답**

```python
nums = [3, 12, 7, 25, 8, 30]
result = [n * 2 for n in nums if n >= 10]
print(result)     # [24, 50, 60]
```

---

## 📝 마치며

4편의 핵심을 정리합니다.

- `for`는 묶음의 요소를, `while`은 조건이 참인 동안을 반복합니다.
- `range(start, stop, step)`의 `stop`은 **포함되지 않습니다.** 끝값 + 1을 기억하세요.
- `break`는 반복문을 즉시 종료하고, `continue`는 이번 회차만 건너뜁니다. `for ... else`는 break 없이 끝났을 때 실행됩니다.
- 중첩 반복에서 `break`는 **가장 안쪽만** 빠져나갑니다. 함수 `return`이나 플래그를 쓰세요.
- 인덱스가 필요하면 `range(len(...))` 대신 `enumerate`, 여러 묶음은 `zip`을 쓰세요.
- `zip`은 짧은 쪽에 맞춰지므로, 데이터를 합칠 때는 `strict=True`를 고려하세요.
- 컴프리헨션은 새 묶음을 만들 때 씁니다. 부수 효과만 원하면 일반 `for`가 맞습니다.
- **순회 중인 리스트를 수정하지 마세요.** 새 리스트를 만드세요.

다음 5편에서는 **list, tuple, dict, set 네 가지 자료구조를 비교**합니다. "언제 무엇을 써야 하는가"를 기준으로, 각각의 시간 복잡도와 실무 선택 기준까지 정리합니다. 4편에서 만든 데이터를 어떤 그릇에 담을지 결정하는 중요한 편입니다.

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 3편 연산자와 조건문](/python/python-grammar-03-operators-conditionals/) · **4편 · 반복문** · [시리즈 전체 보기](/categories/#python) · [5편 자료구조 4종 →](/python/python-grammar-05-data-structures/)

오늘도 즐거운 코딩 하세요! 😊
