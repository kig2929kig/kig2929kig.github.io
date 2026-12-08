---
layout: single
title: "파이썬 리스트(list) 사용법: 추가·삭제·정렬과 슬라이싱"
excerpt: "파이썬 리스트의 기본을 예제로 정리했습니다. 생성과 인덱싱, 슬라이싱, 추가·삭제·정렬 같은 자주 쓰는 메서드와 얕은 복사 주의점을 다룹니다."
classes: wide
categories: [Python]
toc: true
tags: [파이썬, 파이썬 문법, 자료구조]
description: "파이썬 리스트의 선언, 인덱싱, 슬라이싱, 추가·삭제·정렬 메서드와 컴프리헨션까지 예제로 정리했습니다."
redirect_from: ["/python_list/"]
---

## 리스트란

- 리스트(list)는 다양한 값(숫자, 문자 등)을 묶어서 표현할 수 있는 자료형입니다.
- 대괄호 사이에 쉼표(`,`)로 구분된 값(항목)들의 목록으로 표현합니다.
- 서로 다른 자료형의 항목들을 포함할 수 있지만, 항목들이 모두 같은 자료형인 경우가 많습니다.
- 순서가 있고, 같은 값을 여러 번 담을 수 있으며, 만든 뒤에도 자유롭게 바꿀 수 있습니다.

```python
lst = [1, 2, 3]
print(type(lst))   # <class 'list'>
```

## 리스트 초기화

```python
empty_lst = []
string_lst = ['a', 'b', 'c']
integer_lst = [1, 2, 3, 4]
lst_of_lists = [[1, 2, 3], ['a', 'b', 'c']]
lst_of_tuples = [(1, 'a'), (2, 'b'), (3, 'c')]
print(empty_lst)
print(string_lst)
print(integer_lst)
print(lst_of_lists)
print(lst_of_tuples)
```

    []
    ['a', 'b', 'c']
    [1, 2, 3, 4]
    [[1, 2, 3], ['a', 'b', 'c']]
    [(1, 'a'), (2, 'b'), (3, 'c')]

`list(range(5))`처럼 다른 반복 가능한 객체에서 리스트를 만들 수도 있습니다.

```python
print(list(range(5)))        # [0, 1, 2, 3, 4]
print(list("hello"))         # ['h', 'e', 'l', 'l', 'o']
```

## 인덱싱과 슬라이싱

```python
lst = [1, 'a', 2, 'b', 3, '가']
print(lst[0])
print(lst[-1])
print(lst[-3:])
print(lst[:])
```

    1
    가
    ['b', 3, '가']
    [1, 'a', 2, 'b', 3, '가']

- 인덱스는 0부터 시작합니다.
- 음수 인덱스는 뒤에서부터 셉니다. `-1`이 마지막 항목입니다.
- `lst[start:end:step]` 형태로 범위를 잘라 냅니다. `end`는 **포함되지 않습니다**.
- `lst[::2]`처럼 쓰면 한 칸씩 건너뛰며 가져옵니다.

```python
lst = [0, 1, 2, 3, 4, 5]
print(lst[1:4])    # [1, 2, 3]
print(lst[::2])    # [0, 2, 4]
print(lst[::-1])   # [5, 4, 3, 2, 1]  (뒤집기)
```

## 리스트 연결

```python
lst = [1, 2, 3] + [4, 5, 6]
print(lst)
lst = lst + ['a', 'b', 'c']
print(lst)
```

    [1, 2, 3, 4, 5, 6]
    [1, 2, 3, 4, 5, 6, 'a', 'b', 'c']

`+`는 **새 리스트**를 만듭니다. 원본을 그대로 두고 싶을 때 쓰고, 원본에 이어 붙이려면 `extend()`를 씁니다.

```python
a = [1, 2]
b = a + [3]     # 새 리스트
print(a, b)     # [1, 2] [1, 2, 3]

a.extend([3])   # a 자체가 바뀜
print(a)        # [1, 2, 3]
```

## 리스트의 값을 변경

```python
lst = [1, 2, 4, 5, 9]
lst[3] = 10
print(lst)
```

    [1, 2, 4, 10, 9]

## 리스트의 값을 삽입, 삭제

```python
lst = [1, 2, 3, 4, 10, 9]
lst.insert(4, 5)
print(lst)
del lst[4]
print(lst)
```

    [1, 2, 3, 4, 5, 10, 9]
    [1, 2, 3, 4, 10, 9]

- `insert(위치, 값)` — 해당 위치에 값을 끼워 넣습니다. 뒤 항목은 한 칸씩 밀립니다.
- `del lst[위치]` — 위치로 삭제합니다.
- `remove(값)` — 값으로 삭제합니다. 같은 값이 여러 개면 처음 것만 지웁니다.
- `pop()` — 마지막 항목을 꺼내면서 삭제합니다. `pop(0)`처럼 위치를 줄 수도 있습니다.

```python
lst = ['a', 'b', 'c', 'b']
lst.remove('b')
print(lst)        # ['a', 'c', 'b']
print(lst.pop())  # b
print(lst)        # ['a', 'c']
```

## 슬라이싱을 이용한 리스트의 값 변경

```python
letters = ['a', 'b', 'c', 'd', 'e', 'f', 'g']
print(letters)
letters[2:5] = ['C', 'D', 'E']
print(letters)
letters[2:5] = []
print(letters)
letters[:] = []
print(letters)
```

    ['a', 'b', 'c', 'd', 'e', 'f', 'g']
    ['a', 'b', 'C', 'D', 'E', 'f', 'g']
    ['a', 'b', 'f', 'g']
    []

슬라이스에 다른 개수의 값을 넣으면 리스트 길이가 늘거나 줄어듭니다. `letters[:] = []`는 모든 항목을 지우지만 리스트 객체 자체는 남습니다.

## append() - 리스트의 끝에 항목을 추가

```python
lst = [1, 2, 3, 4, 10, 9]
lst.append(4**3)
lst.append("공정")
lst.append((5, '정의'))
print(lst)
```

    [1, 2, 3, 4, 10, 9, 64, '공정', (5, '정의')]

`append()`는 **하나의 항목**을 넣습니다. 리스트를 넣으면 리스트 안에 리스트가 들어갑니다. 항목을 펼쳐서 넣고 싶으면 `extend()`를 씁니다.

```python
a = [1, 2]
a.append([3, 4])
print(a)          # [1, 2, [3, 4]]

b = [1, 2]
b.extend([3, 4])
print(b)          # [1, 2, 3, 4]
```

## index() - 리스트 값의 인덱스 번호

```python
lst = [1, 2, 3, 4, 10, 9]
print(lst.index(10))
```

    4

찾는 값이 없으면 `ValueError`가 납니다. 있는지 먼저 확인하려면 `in`을 씁니다.

## len() - 리스트 항목의 수

```python
letters = ['a', 'b', 'c']
print(len(letters))
```

    3

## 정렬과 반전

```python
lst = [4, 5, 1, 9, 2]
lst.sort()
print(lst)
lst.reverse()
print(lst)
```

    [1, 2, 4, 5, 9]
    [9, 5, 4, 2, 1]

- `sort()`는 원본을 정렬하고, `sorted()`는 정렬된 **새 리스트**를 돌려줍니다.
- `reverse=True`로 내림차순, `key=`로 기준을 정할 수 있습니다.

```python
words = ['banana', 'apple', 'kiwi']
print(sorted(words))                 # ['apple', 'banana', 'kiwi']
print(sorted(words, key=len))        # ['kiwi', 'apple', 'banana']
print(sorted(words, reverse=True))   # ['kiwi', 'banana', 'apple']
```

## 리스트 항목을 이용한 반복

```python
lst = ['first', 'second', 'third']
for s in lst:
    print('this entry is %s' % s)

pairs = [('사과', 'apple'), ('바나나', 'banana')]
for korean, english in pairs:
    print('한국어 %s는 영어로 %s입니다.' % (korean, english))
```

    this entry is first
    this entry is second
    this entry is third
    한국어 사과는 영어로 apple입니다.
    한국어 바나나는 영어로 banana입니다.

`for korean, english in pairs`처럼 항목이 튜플이면 한 번에 풀어서 받을 수 있습니다. 인덱스도 함께 필요하면 `enumerate()`를 씁니다.

```python
for i, s in enumerate(['a', 'b', 'c'], start=1):
    print(i, s)
```

## 리스트의 항목에 포함되어 있는지 확인

```python
if "사과" in ['바나나', '사과', '망고', '포도', '수박']:
    print(True)
if '*' in "abc*123":
    print(True)
```

    True
    True

`in`은 리스트에서는 항목을, 문자열에서는 부분 문자열을 찾습니다. 리스트에서 `in`은 앞에서부터 하나씩 비교하므로, 아주 긴 리스트를 반복해서 검색할 때는 집합(`set`)이 빠릅니다.

## 리스트 컴프리헨션

반복해서 리스트를 만드는 코드는 한 줄로 줄일 수 있습니다.

```python
squares = [n * n for n in range(5)]
print(squares)                       # [0, 1, 4, 9, 16]

evens = [n for n in range(10) if n % 2 == 0]
print(evens)                         # [0, 2, 4, 6, 8]

words = ['Hello', 'World']
print([w.lower() for w in words])    # ['hello', 'world']
```

조건이 두 개 이상이면 오히려 읽기 어려워집니다. 그때는 보통 `for` 문으로 풀어 쓰는 편이 좋습니다.

## 자주 쓰는 메서드 한눈에 보기

| 메서드 | 하는 일 | 결과 |
| --- | --- | --- |
| `append(x)` | 끝에 하나 추가 | 길이 +1 |
| `extend(iterable)` | 여러 항목을 이어 붙임 | 길이 +n |
| `insert(i, x)` | i 위치에 삽입 | 길이 +1 |
| `remove(x)` | 값 x를 삭제 | 길이 -1 |
| `pop([i])` | 꺼내면서 삭제 | 삭제한 값 반환 |
| `index(x)` | 값 x의 위치 | 정수 |
| `count(x)` | 값 x의 개수 | 정수 |
| `sort()` | 원본 정렬 | `None` |
| `reverse()` | 원본 뒤집기 | `None` |
| `copy()` | 얕은 복사 | 새 리스트 |

## 자주 하는 실수

- **`sort()`의 결과를 받는다** — `lst = lst.sort()`라고 쓰면 `None`이 들어갑니다. `sort()`는 원본을 정렬하고 아무것도 돌려주지 않습니다.
- **`=`로 복사한다** — `b = a`는 복사가 아니라 같은 리스트를 가리키는 이름을 하나 더 만드는 것입니다. `b = a.copy()`나 `b = list(a)`를 씁니다.
- **반복 중에 삭제한다** — `for x in lst: lst.remove(x)`는 인덱스가 밀려 항목을 건너뜁니다. 새 리스트를 만들어 걸러 내는 편이 안전합니다.
- **없는 인덱스에 접근한다** — `IndexError: list index out of range`. 길이를 확인하거나 `try/except`로 처리합니다.
- **2차원 리스트를 곱해서 만든다** — `[[0] * 3] * 3`은 안쪽 리스트를 공유합니다. `[[0] * 3 for _ in range(3)]`처럼 컴프리헨션으로 만듭니다.

```python
bad = [[0] * 3] * 3
bad[0][0] = 1
print(bad)    # [[1, 0, 0], [1, 0, 0], [1, 0, 0]]  모두 바뀜

good = [[0] * 3 for _ in range(3)]
good[0][0] = 1
print(good)   # [[1, 0, 0], [0, 0, 0], [0, 0, 0]]
```

## 정리

- 리스트는 순서가 있고 바꿀 수 있는 값의 묶음입니다.
- 추가는 `append`/`extend`/`insert`, 삭제는 `remove`/`pop`/`del`, 정렬은 `sort`/`sorted`로 나눠 기억하면 헷갈리지 않습니다.
- 복사와 참조의 차이, 반복 중 삭제, 2차원 리스트 생성 이 세 가지가 초보자가 가장 자주 밟는 지점입니다.
