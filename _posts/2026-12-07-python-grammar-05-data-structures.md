---
layout: single
title: "[파이썬 문법 #05] 핵심 자료구조 4종 비교: list, tuple, dict, set 언제 무엇을 쓸까"
classes: wide
toc: true
categories: [Python]
tags: [파이썬, Python, 파이썬문법, 리스트, 딕셔너리, 튜플, 집합, 자료구조]
excerpt: "list, tuple, dict, set은 모양이 비슷해 보이지만 쓰임과 성능이 전혀 다릅니다. 네 자료구조를 한 표로 비교하고, 복사 함정·조회 속도·실무 선택 기준까지 예제로 정리했습니다."
---

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 4편 반복문](/python/python-grammar-04-loops/) · **5편 · 자료구조 4종** · [시리즈 전체 보기](/categories/#python) · [6편 함수와 스코프 →](/python/python-grammar-06-functions-scope/)

안녕하세요! 5편에서는 파이썬의 **네 가지 핵심 자료구조**를 비교합니다. `list`, `tuple`, `dict`, `set`입니다.

이 넷은 문법만 보면 다 비슷해 보입니다. 하지만 **"무엇을 넣고, 어떻게 꺼내고, 얼마나 빠른가"** 가 완전히 다릅니다. 데이터 100건을 다룰 때는 아무거나 써도 되지만, 100만 건을 다루면 선택 하나가 프로그램을 100배 느리게 만들 수도 있습니다.

이번 편의 목표는 하나입니다. **"이 상황에서 무엇을 써야 하는가"를 스스로 판단할 수 있게 되는 것.** 먼저 전체 비교표를 보고, 각 자료구조의 핵심 사용법과 함정을 살펴본 뒤, 마지막에 선택 기준을 정리하겠습니다.

---

## 1. 한눈에 비교

| 항목 | `list` | `tuple` | `dict` | `set` |
|---|---|---|---|---|
| 표기 | `[1, 2, 3]` | `(1, 2, 3)` | `{"a": 1}` | `{1, 2, 3}` |
| 순서 | 있음 | 있음 | 있음(입력 순서) | **없음** |
| 중복 | 허용 | 허용 | 키 중복 불가 | **불가** |
| 변경 | 가능 | **불가** | 가능 | 가능 |
| 인덱스 접근 | `lst[0]` | `tpl[0]` | 키로 접근 | 불가 |
| 값 찾기 속도 | 느림 `O(n)` | 느림 `O(n)` | 빠름 `O(1)` | 빠름 `O(1)` |
| 딕셔너리 키로 사용 | 불가 | **가능** | 불가 | `frozenset`만 가능 |
| 대표 용도 | 순서 있는 목록 | 고정된 묶음, 반환값 | 키-값 조회, 집계 | 중복 제거, 포함 검사 |

> 💡 `O(1)`은 "데이터가 몇 개든 거의 같은 시간", `O(n)`은 "데이터가 늘어난 만큼 시간도 늘어남"이라는 뜻입니다. 100만 건에서 `in` 검사를 하면 list는 100만 번 비교하고, set은 거의 한 번에 찾습니다.

---

## 2. `list`: 가장 유연한 그릇

리스트는 **순서가 있고 수정 가능한** 값의 나열입니다. 파이썬에서 가장 많이 쓰는 자료구조입니다.

```python
fruits = ["사과", "바나나", "체리"]
print(fruits[0])        # 사과
print(fruits[-1])       # 체리
print(fruits[1:])       # ['바나나', '체리']
print(len(fruits))      # 3
```

### 추가와 삭제

| 작업 | 코드 | 설명 |
|---|---|---|
| 끝에 추가 | `lst.append(x)` | 가장 빠름(상각 `O(1)`) |
| 여러 개 추가 | `lst.extend([a, b])` | 리스트를 이어 붙임 |
| 중간에 삽입 | `lst.insert(1, x)` | 뒤 요소를 밀어냄 `O(n)` |
| 값으로 삭제 | `lst.remove(x)` | 첫 번째 일치만, 없으면 `ValueError` |
| 위치로 꺼내기 | `lst.pop()` / `lst.pop(0)` | 기본은 마지막, 인덱스 지정 가능 |
| 전체 비우기 | `lst.clear()` | 길이 0으로 |

```python
nums = [10, 20, 30]
nums.append(40)
print(nums)             # [10, 20, 30, 40]

nums.extend([50, 60])
print(nums)             # [10, 20, 30, 40, 50, 60]

nums.insert(1, 15)
print(nums)             # [10, 15, 20, 30, 40, 50, 60]

nums.remove(30)
print(nums)             # [10, 15, 20, 40, 50, 60]

last = nums.pop()
print(last, nums)       # 60 [10, 15, 20, 40, 50]
```

`append`와 `extend`의 차이는 자주 헷갈립니다.

```python
a = [1, 2]
a.append([3, 4])
print(a)        # [1, 2, [3, 4]]   ← 리스트 하나가 요소로 들어감

b = [1, 2]
b.extend([3, 4])
print(b)        # [1, 2, 3, 4]     ← 요소를 풀어서 이어 붙임
```

### 정렬: `sort()`와 `sorted()`

```python
nums = [3, 1, 4, 1, 5, 9, 2]

nums.sort()
print(nums)                 # [1, 1, 2, 3, 4, 5, 9]  ← 원본을 바꿈

result = sorted(nums, reverse=True)
print(result)               # [9, 5, 4, 3, 2, 1, 1]
print(nums)                 # [1, 1, 2, 3, 4, 5, 9]  ← 원본 유지
```

**`sort()`는 반환값이 `None`** 입니다. `nums = nums.sort()`라고 쓰면 `nums`가 `None`이 되어 버립니다. 아주 흔한 실수입니다.

```python
nums = [3, 1, 2]
result = nums.sort()
print(result)      # None
```

### `key`로 원하는 기준 정렬

```python
words = ["banana", "apple", "cherry"]
print(sorted(words, key=len))                  # ['apple', 'banana', 'cherry']

records = [("김", 28), ("이", 35), ("박", 22)]
print(sorted(records, key=lambda r: r[1]))     # [('박', 22), ('김', 28), ('이', 35)]
print(sorted(records, key=lambda r: r[1], reverse=True))
```

`lambda`는 6편에서 자세히 다룹니다. 지금은 "정렬 기준을 정하는 짧은 함수" 정도로 이해하면 됩니다.

### 슬라이스 대입

리스트는 슬라이스로 한 번에 여러 요소를 바꿀 수 있습니다.

```python
nums = [1, 2, 3, 4, 5]
nums[1:3] = [20, 30]
print(nums)              # [1, 20, 30, 4, 5]

nums[1:3] = [20]
print(nums)              # [1, 20, 4, 5]   ← 개수가 달라도 됨

nums[1:1] = [99]
print(nums)              # [1, 99, 20, 4, 5]  ← 삽입 효과
```

### 복사: 얕은 복사 vs 깊은 복사

가장 위험한 함정입니다.

```python
a = [1, 2, 3]
b = a               # 같은 리스트를 가리킴
b.append(4)
print(a, b)         # [1, 2, 3, 4] [1, 2, 3, 4]
```

진짜 복사본을 만들려면 `copy()`나 슬라이스를 씁니다.

```python
a = [1, 2, 3]
b = a.copy()        # 또는 a[:]
b.append(4)
print(a, b)         # [1, 2, 3] [1, 2, 3, 4]
```

그런데 **중첩 리스트**에서는 이것도 부족합니다.

```python
a = [[1, 2], [3, 4]]
b = a.copy()
b[0].append(99)
print(a)            # [[1, 2, 99], [3, 4]]  ← a까지 바뀜
```

`copy()`는 **바깥 리스트만** 새로 만들고, 안쪽 리스트는 같은 객체를 공유합니다(얕은 복사). 내부까지 완전히 분리하려면 `copy.deepcopy()`를 씁니다.

```python
import copy

a = [[1, 2], [3, 4]]
b = copy.deepcopy(a)
b[0].append(99)
print(a)            # [[1, 2], [3, 4]]
print(b)            # [[1, 2, 99], [3, 4]]
```

### 리스트의 시간 복잡도

| 작업 | 복잡도 | 이유 |
|---|---|---|
| `lst[i]` | `O(1)` | 인덱스로 바로 접근 |
| `lst.append(x)` | `O(1)` (상각) | 끝에 붙임 |
| `lst.pop()` | `O(1)` | 끝에서 꺼냄 |
| `lst.insert(0, x)` | `O(n)` | 모두 한 칸씩 밀어냄 |
| `lst.pop(0)` | `O(n)` | 모두 한 칸씩 당김 |
| `x in lst` | `O(n)` | 처음부터 비교 |
| `lst.index(x)` | `O(n)` | 처음부터 찾음 |
| `lst.sort()` | `O(n log n)` | 팀소트 |

**앞쪽에서 자주 꺼내야 한다면** 리스트는 좋지 않습니다. 그럴 때는 `collections.deque`를 씁니다.

```python
from collections import deque

q = deque([1, 2, 3])
q.appendleft(0)     # O(1)
q.pop()             # O(1)
print(q)            # deque([0, 1, 2])
```

---

## 3. `tuple`: 바꿀 수 없는 묶음

튜플은 **한 번 만들면 수정할 수 없는** 나열입니다. 괄호를 생략할 수 있고, 요소가 하나일 때는 콤마가 필요합니다.

```python
point = (3, 4)
rgb = 255, 0, 0
single = (42,)          # 콤마 없이 (42)라고 쓰면 그냥 숫자 42
not_tuple = (42)
print(type(single))     # <class 'tuple'>
print(type(not_tuple))  # <class 'int'>
```

```python
t = (1, 2, 3)
# t[0] = 9        # TypeError: 'tuple' object does not support item assignment
print(t[1:])      # (2, 3)
print(len(t))     # 3
```

### 언패킹

튜플의 가장 큰 장점은 **여러 값을 한 번에 주고받는 것**입니다.

```python
x, y = (3, 4)
print(x, y)          # 3 4

def min_max(nums):
    return min(nums), max(nums)      # 튜플로 반환

low, high = min_max([4, 1, 9, 3])
print(low, high)     # 1 9
```

함수가 여러 값을 반환할 때 실제로는 튜플을 반환합니다. 그래서 아래처럼 받을 수 있습니다.

```python
def divmod_like(a, b):
    return a // b, a % b

q, r = divmod_like(7, 3)
print(q, r)          # 2 1
```

`*`로 나머지를 묶는 것도 가능합니다.

```python
first, *middle, last = (1, 2, 3, 4, 5)
print(first, middle, last)     # 1 [2, 3, 4] 5
```

### 튜플은 딕셔너리 키가 될 수 있습니다

튜플은 불변이므로 **해시 가능**합니다. 리스트는 해시할 수 없어서 딕셔너리 키로 쓸 수 없습니다.

```python
locations = {
    (37.5665, 126.9780): "서울",
    (35.1796, 129.0756): "부산",
}
print(locations[(37.5665, 126.9780)])     # 서울

# d = {[1, 2]: "x"}    # TypeError: unhashable type: 'list'
```

좌표, (행, 열), (이름, 나이)처럼 **여러 값을 하나의 키로** 묶을 때 튜플이 딱 맞습니다.

### `namedtuple`: 이름 붙은 튜플

튜플의 가벼움은 유지하면서 필드 이름을 붙이고 싶을 때 씁니다.

```python
from collections import namedtuple

Point = namedtuple("Point", ["x", "y"])
p = Point(3, 4)
print(p.x, p.y)      # 3 4
print(p)             # Point(x=3, y=4)
print(p[0])          # 3  ← 인덱스도 가능
x, y = p
print(x + y)         # 7
```

데이터 클래스(`@dataclass`)는 9편에서 다룹니다. 간단한 값 묶음이라면 `namedtuple`이 가볍고 좋습니다.

### 튜플은 언제 쓰나

- **절대 바뀌면 안 되는 값**: 요일 목록, 설정 상수, 좌표
- **함수의 다중 반환값**
- **딕셔너리의 복합 키**
- **리스트보다 메모리를 조금 아끼고 싶을 때** (튜플이 조금 더 가볍습니다)

---

## 4. `dict`: 키로 값을 찾는 사전

딕셔너리는 **키-값 쌍**을 저장합니다. 키로 값을 찾는 속도가 `O(1)`이라, 데이터가 많아질수록 리스트보다 압도적으로 유리합니다.

```python
prices = {"apple": 1200, "banana": 800, "cherry": 4500}
print(prices["apple"])       # 1200
print(prices.get("durian"))  # None
print(prices.get("durian", 0))   # 0
```

### `KeyError` vs `get()`

```python
# print(prices["durian"])      # KeyError: 'durian'
print(prices.get("durian"))    # None  ← 오류 없이 None
```

"없으면 기본값"이 필요하면 `get()`을 씁니다. `get()`은 키가 없어도 딕셔너리를 바꾸지 않습니다.

### 추가·수정·삭제

```python
user = {"name": "인구"}
user["age"] = 46              # 추가
user["name"] = "강인구"        # 수정
print(user)                   # {'name': '강인구', 'age': 46}

user.update({"city": "서울", "age": 47})
print(user)                   # {'name': '강인구', 'age': 47, 'city': '서울'}

del user["city"]
age = user.pop("age")         # 값과 함께 삭제
print(age)                    # 47
print(user.pop("job", "없음")) # 없으면 기본값
print(user)                   # {'name': '강인구'}
```

### `setdefault`: 없으면 만들고, 있으면 그대로

```python
groups = {}
groups.setdefault("A", []).append("김")
groups.setdefault("A", []).append("박")
groups.setdefault("B", []).append("이")
print(groups)     # {'A': ['김', '박'], 'B': ['이']}
```

`setdefault(key, default)`는 키가 있으면 **기존 값**을, 없으면 **default를 넣고** 그 값을 돌려줍니다. 그룹핑 코드에서 아주 유용합니다.

### 순회

```python
scores = {"국어": 90, "수학": 85}

for key in scores:
    print(key)

for key, value in scores.items():
    print(key, value)

for value in scores.values():
    print(value)
```

```text
국어
수학
국어 90
수학 85
90
85
```

### 병합: `|` 연산자 (3.9+)

```python
a = {"x": 1, "y": 2}
b = {"y": 20, "z": 30}

print(a | b)       # {'x': 1, 'y': 20, 'z': 30}  ← b가 우선
print({**a, **b})  # 같은 결과 (예전 방식)
```

`update()`는 원본을 바꾸고, `|`는 새 딕셔너리를 만듭니다.

### 키는 해시 가능해야 합니다

```python
d = {}
d["문자열"] = 1
d[42] = 2
d[(1, 2)] = 3
print(d)     # {'문자열': 1, 42: 2, (1, 2): 3}

# d[[1, 2]] = 4    # TypeError: unhashable type: 'list'
```

리스트나 딕셔너리처럼 **내용이 바뀔 수 있는 값**은 키가 될 수 없습니다. 키가 바뀌면 해시 위치가 달라져 찾을 수 없기 때문입니다.

### 딕셔너리 컴프리헨션

```python
words = ["apple", "banana", "cherry"]
lengths = {w: len(w) for w in words}
print(lengths)     # {'apple': 5, 'banana': 6, 'cherry': 6}

prices = {"apple": 1200, "banana": 800}
expensive = {k: v for k, v in prices.items() if v >= 1000}
print(expensive)   # {'apple': 1200}
```

---

## 5. `set`: 중복 없는 집합

집합은 **중복을 허용하지 않고 순서도 없는** 값의 모음입니다. 중복 제거와 포함 검사에 특화되어 있습니다.

```python
nums = [1, 2, 2, 3, 3, 3]
unique = set(nums)
print(unique)             # {1, 2, 3}
print(len(unique))        # 3
print(2 in unique)        # True  ← O(1)
```

> ⚠️ 집합은 순서가 없으므로 출력 순서가 실행 환경마다 다를 수 있습니다. **순서를 유지하며 중복을 제거**하려면 `dict.fromkeys()`를 씁니다.

```python
nums = [3, 1, 3, 2, 1]
print(list(dict.fromkeys(nums)))     # [3, 1, 2]  ← 처음 나온 순서 유지
```

### 원소 추가·삭제

```python
s = {1, 2, 3}
s.add(4)
print(s)          # {1, 2, 3, 4}

s.remove(2)       # 없으면 KeyError
s.discard(99)     # 없어도 조용히 넘어감
print(s)          # {1, 3, 4}
```

`s.remove()`는 없는 값을 지우면 `KeyError`, `s.discard()`는 아무 일도 하지 않습니다. "있으면 지우고 없으면 넘어가라"면 `discard`가 편합니다.

### 집합 연산

| 연산 | 기호 | 메서드 | 결과 |
|---|---|---|---|
| 합집합 | `a \| b` | `a.union(b)` | 둘 중 하나에 있는 값 |
| 교집합 | `a & b` | `a.intersection(b)` | 둘 다 있는 값 |
| 차집합 | `a - b` | `a.difference(b)` | a에만 있는 값 |
| 대칭차 | `a ^ b` | `a.symmetric_difference(b)` | 한쪽에만 있는 값 |

```python
a = {1, 2, 3, 4}
b = {3, 4, 5}

print(a | b)     # {1, 2, 3, 4, 5}
print(a & b)     # {3, 4}
print(a - b)     # {1, 2}
print(a ^ b)     # {1, 2, 5}
```

부분집합·상위집합 검사도 됩니다.

```python
print({1, 2}.issubset({1, 2, 3}))      # True
print({1, 2, 3}.issuperset({1, 2}))    # True
print({1, 2}.isdisjoint({3, 4}))       # True  ← 겹치는 원소 없음
```

### `frozenset`: 수정 불가 집합

`frozenset`은 불변이므로 딕셔너리 키나 다른 집합의 원소로 쓸 수 있습니다.

```python
fs = frozenset([1, 2, 3])
print(fs)                    # frozenset({1, 2, 3})
# fs.add(4)                  # AttributeError

d = {frozenset([1, 2]): "A"}
print(d[frozenset([1, 2])])  # A
```

### 집합은 언제 쓰나

- **중복 제거** (순서가 중요하지 않을 때)
- **포함 검사**가 반복되는 경우 (`x in s`)
- **교집합·차집합** 같은 집합 연산
- **두 목록의 공통 항목** 찾기

```python
followers = {"kim", "lee", "park", "choi"}
following = {"lee", "choi", "jung"}

print(sorted(followers & following))     # ['choi', 'lee']  ← 맞팔
print(sorted(followers - following))     # ['kim', 'park']  ← 나만 팔로우
```

---

## 6. 언제 무엇을 쓸까: 선택 기준

```text
값을 순서대로 담아야 하나?
├─ 예 → 수정할 일이 있나?
│        ├─ 예 → list
│        └─ 아니오 → tuple
└─ 아니오 → 값을 무엇으로 찾나?
         ├─ 이름/키로 찾는다 → dict
         └─ 있냐 없냐만 본다 → set
```

| 상황 | 선택 | 이유 |
|---|---|---|
| 순서 있는 목록, 추가·정렬 | `list` | 가장 유연 |
| 함수 반환값, 좌표, 고정 상수 | `tuple` | 불변, 해시 가능 |
| 이름표를 붙여 값 조회 | `dict` | `O(1)` 조회 |
| 중복 제거 | `set` | 자동 중복 제거 |
| "이 값이 목록에 있나?" 반복 | `set` 또는 `dict` | `O(1)` 포함 검사 |
| 개수 세기 | `dict` (`Counter`) | 키별 집계 |
| 큐처럼 앞뒤로 꺼내기 | `collections.deque` | 양쪽 `O(1)` |
| 순서 있는 유일값 | `dict.fromkeys()` | 순서 유지 + 중복 제거 |

### 같은 문제, 네 가지 풀이

"리스트에 특정 값이 있는지 100번 확인"하는 상황을 비교해 봅시다.

```python
import time

data_list = list(range(100_000))
data_set = set(data_list)

start = time.perf_counter()
found = [99_999 in data_list for _ in range(100)]
list_time = time.perf_counter() - start

start = time.perf_counter()
found = [99_999 in data_set for _ in range(100)]
set_time = time.perf_counter() - start

print(f"list: {list_time:.4f}초, set: {set_time:.6f}초")
```

```text
list: 0.0747초, set: 0.000014초
```

(위 수치는 실행 환경에 따라 달라집니다. 중요한 것은 **자릿수가 다르다**는 사실입니다.)

`in` 한 번은 별것 아니지만, 반복문 안에서 수만 번 호출되면 이야기가 달라집니다. **"포함 검사가 반복된다"는 느낌이 들면 set이나 dict로 바꾸세요.**

---

## 7. 자주 하는 실수와 오류 해결

| 오류/증상 | 원인 | 해결 |
|---|---|---|
| `TypeError: unhashable type: 'list'` | 리스트를 dict 키나 set 원소로 사용 | `tuple`로 변환 |
| `KeyError: 'x'` | 없는 키에 `[]` 접근 | `get()`, `in`으로 확인 |
| `RuntimeError: dictionary changed size during iteration` | 순회 중 키 추가·삭제 | `list(d.items())`로 복사 후 순회 |
| `ValueError: list.remove(x): x not in list` | 없는 값 삭제 | `in` 확인 또는 `discard` |
| `nums = nums.sort()` 후 `None` | `sort()`는 반환값 없음 | `sorted()` 또는 `sort()`만 호출 |
| 리스트 복사했는데 원본도 바뀜 | 얕은 복사 | `copy.deepcopy()` |
| `set` 출력 순서가 매번 다름 | 집합은 순서 없음 | 순서 필요하면 `dict.fromkeys()` |
| `(42)`가 튜플이 아님 | 콤마 누락 | `(42,)` |
| `IndexError: list index out of range` | 범위 초과 | `len()` 확인, 슬라이스 |
| `TypeError: 'tuple' object does not support item assignment` | 튜플 수정 시도 | `list()`로 변환 후 다시 `tuple()` |

### 순회 중 딕셔너리 수정

```python
d = {"a": 1, "b": 2, "c": 3}

# ❌ RuntimeError
# for k in d:
#     if d[k] < 2:
#         del d[k]

# ✅ 키를 먼저 복사
for k in list(d):
    if d[k] < 2:
        del d[k]
print(d)      # {'b': 2, 'c': 3}
```

딕셔너리 컴프리헨션으로 새로 만드는 방법이 더 깔끔합니다.

```python
d = {"a": 1, "b": 2, "c": 3}
d = {k: v for k, v in d.items() if v >= 2}
print(d)      # {'b': 2, 'c': 3}
```

### `Counter`로 개수 세기

직접 `get()`으로 세도 되지만, 표준 라이브러리에 전용 도구가 있습니다.

```python
from collections import Counter

words = ["apple", "banana", "apple", "cherry", "apple"]
counter = Counter(words)
print(counter)                       # Counter({'apple': 3, 'banana': 1, 'cherry': 1})
print(counter.most_common(2))        # [('apple', 3), ('banana', 1)]
print(counter["apple"])              # 3
print(counter["durian"])             # 0  ← 없는 키도 KeyError 없이 0
```

`Counter`는 딕셔너리의 하위 클래스라서 `items()`, `keys()` 등이 그대로 동작합니다.

---

## 8. 스스로 점검하기

### 연습 1 — 중복 제거와 순서

`[5, 3, 5, 1, 3, 2]`에서 중복을 제거하되 **처음 나온 순서를 유지**한 리스트를 만드세요.

**정답**

```python
nums = [5, 3, 5, 1, 3, 2]
unique = list(dict.fromkeys(nums))
print(unique)     # [5, 3, 1, 2]
```

`set`을 쓰면 `{1, 2, 3, 5}`처럼 순서가 보장되지 않습니다.

### 연습 2 — 두 목록의 공통 항목

`a = ["사과", "바나나", "체리"]`, `b = ["바나나", "체리", "포도"]`의 공통 항목을 구하세요.

**정답**

```python
a = ["사과", "바나나", "체리"]
b = ["바나나", "체리", "포도"]

common = set(a) & set(b)
print(sorted(common))      # ['바나나', '체리']

# 순서를 유지하고 싶다면
common_ordered = [x for x in a if x in set(b)]
print(common_ordered)      # ['바나나', '체리']
```

### 연습 3 — 학생별 평균

다음 데이터를 `dict`로 묶어 학생별 평균 점수를 출력하세요.

```python
records = [("김", 90), ("이", 80), ("김", 100), ("이", 70)]
```

**정답**

```python
records = [("김", 90), ("이", 80), ("김", 100), ("이", 70)]

scores = {}
for name, score in records:
    scores.setdefault(name, []).append(score)

for name, values in scores.items():
    print(f"{name}: 평균 {sum(values) / len(values):.1f}점")
```

```text
김: 평균 95.0점
이: 평균 75.0점
```

### 연습 4 — 자료구조 선택

다음 상황에서 어떤 자료구조가 가장 적합할까요?

1. 스마트폰 연락처에서 이름으로 전화번호 찾기
2. 오늘 방문한 페이지 URL의 중복 제거
3. 쇼핑몰 장바구니의 상품 목록(순서 중요, 수량 수정)
4. 지도 위의 한 지점 좌표를 키로 사용

**정답**

1. `dict` — 이름(키)으로 `O(1)` 조회
2. `set` — 중복 제거가 목적 (순서가 중요하면 `dict.fromkeys`)
3. `list` — 순서와 수정이 모두 필요
4. `tuple` — 불변이고 해시 가능하므로 키로 사용 가능

---

## 📝 마치며

5편의 핵심을 정리합니다.

- `list`는 순서와 수정이 필요한 모든 곳에 쓰는 기본 그릇입니다. 다만 **앞쪽 삽입·삭제와 포함 검사는 느립니다.**
- `tuple`은 불변이라 안전하고, 해시 가능하므로 **딕셔너리 키**가 될 수 있습니다. 요소 하나는 `(42,)`처럼 콤마가 필요합니다.
- `dict`는 키로 값을 `O(1)`에 찾습니다. 없는 키는 `get()`, 그룹핑은 `setdefault()`, 병합은 `|`를 쓰세요.
- `set`은 중복 제거와 포함 검사에 특화되어 있습니다. 순서가 필요하면 `dict.fromkeys()`를 쓰세요.
- **포함 검사가 반복되는 순간** list를 set/dict로 바꾸는 것만으로 성능이 수십~수백 배 좋아질 수 있습니다.
- 복사는 `copy()`(얕은)와 `deepcopy()`(깊은)를 구분하세요. 중첩 구조는 반드시 깊은 복사입니다.
- `sort()`는 원본을 바꾸고 `None`을 반환합니다. `sorted()`는 새 리스트를 반환합니다.

다음 6편에서는 **함수와 스코프**를 다룹니다. 매개변수의 기본값이 언제 평가되는지, `*args`/`**kwargs`를 어떻게 쓰는지, `lambda`의 한계, 그리고 LEGB 규칙으로 변수의 범위를 이해하는 방법까지 정리합니다. 5편에서 만든 자료구조를 함수로 넘기고 돌려받는 과정에서 생기는 함정도 함께 다룹니다.

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 4편 반복문](/python/python-grammar-04-loops/) · **5편 · 자료구조 4종** · [시리즈 전체 보기](/categories/#python) · [6편 함수와 스코프 →](/python/python-grammar-06-functions-scope/)

오늘도 즐거운 코딩 하세요! 😊
