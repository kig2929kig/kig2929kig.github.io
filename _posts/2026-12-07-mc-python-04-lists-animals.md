---
layout: single
title: "[파이썬 #04] 마인크래프트 에듀케이션 — 리스트, 동물 우리와 고양이 이름 정렬"
classes: wide
toc: true
categories: [Python]
tags: [마인크래프트, 코딩 교육, 파이썬]
excerpt: "여러 값을 순서대로 담는 리스트를 배웁니다. 인덱스가 0부터 시작한다는 규칙, append·pop·sort·reverse 메서드, 리스트에 담긴 좌표로 동물을 소환하고 사료를 만드는 활동 3개를 다룹니다."
---

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 3편 변수와 계산](/python/mc-python-03-variables-arithmetic/) · **4편 · 리스트** · [시리즈 전체 보기](/categories/#python) · [5편 for 반복문 →](/python/mc-python-05-for-loops-agent/)

> ⚠️ **NOT AN OFFICIAL MINECRAFT EDUCATION PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**  
> 이 글은 마인크래프트 에듀케이션 공식 **Python 101** 수업을 직접 진행하며 정리한 개인 학습 기록입니다. Microsoft·Mojang과 제휴·후원·승인 관계가 없습니다.  
> 화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용 · 삽화: 직접 제작(AI 생성)  
> 발행인: 강인구 · 문의: edu.kig2929kig@gmail.com

3편에서 변수는 **값 하나를 담는 상자**라고 배웠습니다. 그런데 동물 다섯 마리, 사료 네 종류, 고양이 이름 여섯 개를 각각 변수로 만들면 `animal1`, `animal2`, `animal3`… 이렇게 끝없이 늘어납니다.

이럴 때 쓰는 것이 **리스트(list)** 입니다. 리스트는 **여러 값을 순서대로 담는 서랍장**입니다. 서랍칸마다 번호가 붙어 있어서 "세 번째 칸"처럼 콕 집어 꺼낼 수 있습니다.

![유리 진열장에 담긴 다섯 마리의 동물과 지나가는 에이전트](/assets/images/mc-python/lesson-04.png)

*4편의 무대: 동물 다섯 마리를 리스트에 담고, 순서대로 우리에 소환합니다. (삽화: 직접 제작(AI 생성))*

## 1. 리스트 만들기

리스트는 **대괄호 `[ ]`** 로 만듭니다. 값과 값 사이는 콤마로 구분합니다.

```python
fruits = ["apple", "melon", "berries"]
numbers = [10, 20, 30, 40]
```

빈 리스트에서 시작할 수도 있습니다.

```python
my_list = []
```

### 인덱스는 0부터 시작합니다

리스트의 각 칸에는 **인덱스(index)** 라는 번호가 붙습니다. 그런데 이 번호가 **1이 아니라 0부터** 시작합니다. 파이썬에서 가장 많이 실수하는 지점입니다.

```python
fruits = ["apple", "melon", "berries"]
#           [0]      [1]       [2]

player.say(fruits[0])    # apple
player.say(fruits[1])    # melon
player.say(fruits[2])    # berries
```

| 값 | apple | melon | berries |
|---|---|---|---|
| 인덱스 | 0 | 1 | 2 |
| 사람이 세는 순서 | 1번째 | 2번째 | 3번째 |

**"세 번째 값"은 `[3]`이 아니라 `[2]`입니다.** 이 규칙 하나만 기억하면 리스트 문제의 절반은 틀리지 않습니다.

> 💡 맨 뒤의 값은 `fruits[-1]`로도 꺼낼 수 있습니다. 리스트 길이가 바뀌어도 "마지막"을 가리키기 때문에 편리합니다.

## 2. 리스트를 다루는 메서드

리스트에는 값을 넣고 빼고 정렬하는 **메서드**가 있습니다. 메서드도 `리스트이름.메서드()` 형태로 씁니다.

| 메서드 | 하는 일 | 예 |
|---|---|---|
| `append(값)` | 맨 뒤에 추가 | `fruits.append("grape")` |
| `pop(인덱스)` | 해당 위치 값 제거 | `fruits.pop(1)` |
| `sort()` | 오름차순 정렬 | `fruits.sort()` |
| `reverse()` | 순서 뒤집기 | `fruits.reverse()` |
| `len(리스트)` | 값의 개수 | `len(fruits)` |

`sort()`와 `reverse()`는 **새 리스트를 만들지 않고 원본을 바꿉니다.** 이 점도 기억해 두세요.

## 3. 활동 1 — 동물 분류하기

![MakeCode 파이썬 에디터 실제 화면](/assets/images/mc-python/editor-04.png)

*4편 튜토리얼 화면. 동물 이름을 리스트 `My_list`에 담고 `My_list[0]`처럼 인덱스로 꺼내 `mobs.spawn()`으로 우리에 소환하는 코드입니다. (화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용)*

첫 활동은 **동물 다섯 마리를 리스트에 담고, 인덱스를 지정해 우리에 소환**하는 것입니다.

먼저 월드에 있는 동물 우리를 **왼쪽에서 오른쪽 순서**로 확인합니다. 안내판에 각 우리의 동물이 적혀 있습니다.

```python
My_list = [CHICKEN, COW, PIG, SHEEP, RABBIT]
```

> ⚠️ 위 동물 목록은 **예시**입니다. 실제 순서는 월드의 안내판을 보고 채우세요. 리스트에는 따옴표 없이 **동물 상수**를 넣습니다.

이제 위치 변수와 인덱스를 짝지어 소환합니다.

```python
location1 = world(-2, 40, -11)
location2 = world(-2, 40, -5)
location3 = world(-8, 40, -0)
location4 = world(-13, 40, -5)
location5 = world(-13, 40, -11)

mobs.spawn(My_list[0], location1)   # 세 번째? 아니고 첫 번째
mobs.spawn(My_list[2], location2)   # 세 번째 동물
mobs.spawn(My_list[4], location3)   # 다섯 번째 동물
mobs.spawn(My_list[1], location4)   # 두 번째 동물
mobs.spawn(My_list[3], location5)   # 네 번째 동물
```

주석과 인덱스의 관계를 잘 보세요.

| 주석 | 사람이 세는 순서 | 인덱스 |
|---|---|---|
| 첫 번째 동물 | 1번째 | `[0]` |
| 세 번째 동물 | 3번째 | `[2]` |
| 다섯 번째 동물 | 5번째 | `[4]` |

**"n번째"는 `[n-1]`** 입니다. 이 활동의 목적이 바로 이것을 몸으로 익히는 것입니다.

## 4. 활동 2 — 식단에 맞는 사료 만들기

두 번째 활동은 리스트에서 **추가하고, 빼는** 연습입니다.

사료 재료가 좌표 변수로 주어집니다.

```python
Bone = world(-21, 45, -31)
Beef = world(-21, 45, -29)
Chicken = world(-21, 45, -27)
Biscuit = world(-21, 45, -25)
Vitamins = world(-21, 45, -23)

Dog_Food = [Bone, Beef, Chicken, Biscuit]
```

### 2단계 — 비타민 추가하기

두 번째 강아지에게는 기존 음식에 **비타민을 더** 줍니다. `append()`로 맨 뒤에 붙입니다.

```python
Dog_Food.append(Vitamins)
```

### 3단계 — 소고기 빼기

세 번째 강아지에게는 **소고기를 제외한** 음식을 줍니다. 여기서 많이 틀립니다.

```python
Dog_Food.pop(1)          # ✅ 인덱스 1 = Beef
Dog_Food.pop(Beef)       # ❌ 좌표값을 인덱스로 씀
Dog_Food.pop("Beef")     # ❌ 문자열을 인덱스로 씀
```

`pop()`은 **값이 아니라 인덱스**를 받습니다. `Dog_Food`의 순서가 `[Bone, Beef, Chicken, Biscuit]`이므로 `Beef`는 인덱스 **1**입니다.

> 💡 `Dog_Food.index(Beef)`를 쓰면 값으로 인덱스를 찾을 수 있습니다. 순서가 바뀔 수 있는 코드라면 `Dog_Food.pop(Dog_Food.index(Beef))`처럼 쓰는 편이 안전합니다.

### 사료를 기계에 넣기

이제 리스트의 각 항목을 하나씩 꺼내 레드스톤 블록을 놓습니다. 원래 템플릿은 다섯 줄을 직접 쓰지만, 리스트와 반복문을 쓰면 짧아집니다.

```python
for i in range(len(Dog_Food)):
    blocks.place(REDSTONE_BLOCK, Dog_Food[i])
```

`len(Dog_Food)`는 리스트의 길이입니다. 리스트가 4개든 5개든 자동으로 맞춰집니다. **5편에서 배울 for 반복문을 미리 써 봤습니다.**

완성된 음식은 상자에서 꺼내 강아지에게 주세요. 핫바의 아이템은 **Q 키**로 떨어뜨립니다.

## 5. 활동 3 — 고양이의 이름은 무엇일까?

세 번째 활동은 **값을 바꾸고, 정렬하고, 뒤집는** 종합 연습입니다.

```python
Cat_Names = ["Smokey", "Oreo", "Sammy", "Patch", "Princess", "Snowy"]
```

### 1단계 — 마지막 이름을 Shadow로

마지막 값의 인덱스는 `5`입니다. 길이가 6이니까요.

```python
Cat_Names[5] = "Shadow"
player.say(Cat_Names[-1])     # Shadow
```

`[5]` 대신 `[-1]`을 써도 같은 값을 가리킵니다. 그리고 채팅창에 나온 이름과 같은 고양이를 선택합니다.

### 2단계 — 알파벳 순서로 정렬하고 네 번째 이름

```python
Cat_Names.sort()
player.say(Cat_Names[3])      # 네 번째 = 인덱스 3
```

정렬 결과는 이렇게 됩니다.

```text
["Oreo", "Patch", "Princess", "Sammy", "Shadow", "Smokey"]
#   0        1         2          3        4         5
```

네 번째는 `Sammy`입니다. `Cat_Names[4]`가 아닙니다!

### 3단계 — 순서를 뒤집고 같은 인덱스

```python
Cat_Names.reverse()
player.say(Cat_Names[3])
```

뒤집으면 `["Smokey", "Shadow", "Sammy", "Princess", "Patch", "Oreo"]`가 되고, 인덱스 3은 `Princess`입니다. **코드는 그대로 두고 리스트만 바꾸면 출력이 달라진다**는 점을 확인하세요.

## 6. 리스트 vs 변수, 언제 쓸까?

| 상황 | 변수 | 리스트 |
|---|---|---|
| 값이 1개 | ✅ |
| 값이 여러 개, 순서 중요 | | ✅ |
| 같은 종류를 반복 처리 | | ✅ |
| 값의 의미가 각각 다름 | ✅ | △ |

동물 다섯 마리, 사료 네 종류처럼 **같은 성격의 값이 여러 개**라면 리스트가 정답입니다. 반대로 `player_name`, `total_score`처럼 **의미가 완전히 다른 값**은 각각 변수로 두는 편이 읽기 쉽습니다.

## 7. 자주 하는 실수와 해결법

| 증상 | 원인 | 해결 |
|---|---|---|
| `IndexError: list index out of range` | 없는 인덱스를 꺼냄 | 길이 - 1까지만 |
| 한 칸씩 밀린 값이 나옴 | 0부터 시작하는 인덱스 | n번째 = `[n-1]` |
| `pop()`이 엉뚱한 값을 뺌 | 값 대신 인덱스를 넣어야 함 | `index()`로 찾기 |
| `append` 했는데 안 늘어남 | `fruits = fruits.append(...)` | 메서드만 호출 |
| 정렬이 안 됨 | 숫자와 문자열이 섞임 | 같은 타입으로 통일 |
| 리스트에 따옴표를 붙임 | `"My_list"`는 글자 | 변수는 따옴표 없이 |
| 동물이 안 나옴 | 동물 상수를 문자열로 씀 | `CHICKEN` (대문자 상수) |

## 8. 오늘의 월드 열기

이 편의 활동은 마이크로소프트가 무료로 배포하는 공식 **Python 101** 월드 **Lesson 4**에서 진행합니다. 월드 파일을 따로 내려받지 않고, 마인크래프트 에듀케이션 안의 라이브러리에서 바로 열면 됩니다.

1. 마인크래프트 에듀케이션을 실행하고 로그인합니다.
2. **Library(라이브러리)** → **Computer Science** → **Python 101** → **Lesson 4** 월드를 선택합니다.
3. 월드가 열리면 이 글을 옆에 두고 순서대로 따라옵니다.

👉 [공식 Python 101 자료 안내 — education.minecraft.net](https://education.minecraft.net/en-us/resources/computer-science/python-101)

> ⚠️ Python 101 월드는 **마인크래프트 에듀케이션 에디션**에서만 열립니다. 일반 마인크래프트(자바/베드락)에서는 열리지 않습니다.

## 9. 정리

- 리스트는 **`[값1, 값2, 값3]`** 으로 만듭니다.
- 인덱스는 **0부터** 시작하고, n번째 값은 `[n-1]`입니다.
- `append`는 추가, `pop`은 인덱스로 제거, `sort`는 정렬, `reverse`는 뒤집기입니다.
- 리스트와 반복문을 함께 쓰면 길이가 달라져도 코드가 그대로 동작합니다.

다음 편에서는 드디어 **for 반복문**을 배웁니다. 상자를 4번 옮기고, 세탁기를 3번 돌리고, 카펫을 줄줄이 청소하는 에이전트를 만듭니다. 들여쓰기 하나만 잘못해도 코드가 엉뚱하게 돌아가니, 5편은 특히 **Tab 키**와 친해져야 합니다.

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 3편 변수와 계산](/python/mc-python-03-variables-arithmetic/) · **4편 · 리스트** · [시리즈 전체 보기](/categories/#python) · [5편 for 반복문 →](/python/mc-python-05-for-loops-agent/)

오늘도 즐거운 코딩 하세요! 😊
