---
layout: single
title: "[파이썬 #03] 마인크래프트 에듀케이션 — 변수와 산술 연산, 과일 가격 계산하기"
classes: wide
toc: true
categories: [Python]
tags: [마인크래프트, 코딩 교육, 파이썬]
excerpt: "값에 이름을 붙이는 변수부터 +=·-= 연산자까지 배웁니다. 과일 순서 맞추기, 좌표 변수로 작물 심기, 가격 변동을 반영한 총액 계산 활동 3개로 변수 감각을 익힙니다."
---

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 2편 블록과 좌표](/python/mc-python-02-blocks-place-coordinates/) · **3편 · 변수와 계산** · [시리즈 전체 보기](/categories/#python) · [4편 리스트 →](/python/mc-python-04-lists-animals/)

> ⚠️ **NOT AN OFFICIAL MINECRAFT EDUCATION PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**  
> 이 글은 마인크래프트 에듀케이션 공식 **Python 101** 수업을 직접 진행하며 정리한 개인 학습 기록입니다. Microsoft·Mojang과 제휴·후원·승인 관계가 없습니다.  
> 화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용 · 삽화: 직접 제작(AI 생성)  
> 발행인: 강인구 · 문의: edu.kig2929kig@gmail.com

2편까지는 블록을 하나하나 직접 놓았습니다. 그런데 블록이 100개, 1000개라면 어떨까요? 코드를 1000줄 쓰는 건 답이 아닙니다. 이때 필요한 것이 **변수**입니다.

변수는 **값에 붙이는 이름표**입니다. 값을 한 번 저장해 두고, 필요할 때 이름으로 꺼내 씁니다. 이번 편에서는 변수에 글자와 숫자를 담고, 담긴 값으로 계산하는 연습을 합니다.

![과일 상자 앞에 선 에이전트 로봇](/assets/images/mc-python/lesson-03.png)

*3편의 무대: 상자에 담긴 사과·수박·베리를 변수로 관리하고 가격을 계산합니다. (삽화: 직접 제작(AI 생성))*

## 1. 변수 만들기: `이름 = 값`

파이썬에서 변수를 만드는 방법은 아주 간단합니다.

```python
fruit = "apple"
```

이 한 줄은 "**`fruit`라는 이름표를 붙인 상자에 `"apple"`이라는 글자를 넣는다**"는 뜻입니다. 이제 `fruit`라고 부르면 언제든 `"apple"`이 나옵니다.

```python
fruit = "apple"
player.say(fruit)      # apple
```

`player.say(fruit)`에 따옴표가 없다는 점을 보세요. `fruit`는 글자가 아니라 **변수 이름**이기 때문입니다. 따옴표를 붙이면 `"fruit"`라는 글자가 출력됩니다.

```python
player.say(fruit)      # apple
player.say("fruit")    # fruit
```

### 변수 이름 규칙

| 규칙 | 예 |
|---|---|
| 영문·숫자·밑줄 사용 | `apple`, `cat_name`, `score1` |
| 숫자로 시작할 수 없음 | `1score` ❌ |
| 대소문자 구분 | `Score`와 `score`는 다른 변수 |
| 띄어쓰기 불가 | `cat name` ❌ → `cat_name` ✅ |
| 예약어 사용 불가 | `for`, `if`, `while` ❌ |

> 💡 **의미 있는 이름을 쓰세요.** `a`, `b`, `c`는 짧지만 나중에 보면 무슨 값인지 모릅니다. `apple_price`, `total_cost`처럼 **읽으면 뜻이 보이는 이름**이 좋은 코드의 시작입니다.

## 2. 값은 바꿀 수 있습니다

변수는 한 번 정하면 끝이 아니라 **언제든 다시 넣을 수** 있습니다. 이것이 변수(variable)라는 이름의 뜻입니다.

```python
fruit = "apple"
player.say(fruit)      # apple

fruit = "melon"
player.say(fruit)      # melon
```

마지막에 넣은 값이 이깁니다. 위에서 아래로 한 줄씩 실행되기 때문입니다.

### 계산해서 넣기: `+=`와 `-=`

숫자 변수는 자기 자신을 기준으로 값을 더하거나 뺄 수 있습니다.

```python
apple = 10
apple += 2        # apple = apple + 2 와 같음 → 12
apple -= 3        # apple = apple - 3 과 같음 → 9
player.say(apple) # 9
```

| 연산자 | 뜻 | 같은 코드 |
|---|---|---|
| `+=` | 더해서 저장 | `x = x + 1` |
| `-=` | 빼서 저장 | `x = x - 1` |
| `*=` | 곱해서 저장 | `x = x * 2` |
| `/=` | 나눠서 저장 | `x = x / 2` |

> ⚠️ **`=`와 `==`는 완전히 다릅니다.** `=`는 "넣는다", `==`는 "같은가?"를 묻습니다. 6편에서 조건문을 배우면 `==`가 본격적으로 등장합니다.

## 3. 활동 1 — 과일 순서 정렬하기

![MakeCode 파이썬 에디터 실제 화면](/assets/images/mc-python/editor-03.png)

*3편 튜토리얼 화면. 변수 `a`·`b`·`c`를 만들고 값을 바꾼 뒤 `player.say(fruit)`로 채팅창에 확인하는 코드를 편집기에 입력한 모습입니다. (화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용)*

첫 활동은 **변수 `b`와 `c`를 새로 만들고**, 모니터에 표시된 순서대로 `fruit` 변수의 값을 바꾸는 것입니다.

요구 사항은 이렇습니다.

- 변수 **`b`** 에는 **`melon`** 을 저장합니다.
- 변수 **`c`** 에는 **`apple`** 을 저장합니다.
- 그다음 모니터에 나온 순서대로 `fruit` 값을 바꿔 가며 출력합니다.

```python
a = "berries"
b = "melon"
c = "apple"
d = a

fruit = c
player.say(fruit)      # apple

fruit = b
player.say(fruit)      # melon

fruit = d
player.say(fruit)      # berries
```

> 💡 **모니터의 순서는 월드마다 조금씩 다를 수 있습니다.** 위 코드는 "사과 → 수박 → 베리" 순서의 예시입니다. 모니터에 다른 순서가 나온다면 `fruit = b` 와 `fruit = c` 의 위치를 바꾸면 됩니다.

코드를 실행하면 채팅창에 과일 이름이 순서대로 출력됩니다. 그 순서와 **같은 순서로** 게임 속 과일 버튼을 누르세요. 모든 조명이 켜지면 성공입니다.

## 4. 활동 2 — 좌표에도 이름을 붙이자

2편에서 `pos(1, 0, 0)` 같은 좌표를 직접 썼습니다. 이번에는 그 좌표를 **변수에 저장**합니다.

```python
location1 = world(-24, 40, -18)
location2 = world(-31, 40, -11)
location3 = world(-28, 40, -16)
location4 = world(-25, 40, -13)
location5 = world(-31, 40, -17)
```

여기서 `world(x, y, z)`는 **월드 절대 좌표**입니다. 2편의 `pos()`가 "내 위치 기준"이었다면, `world()`는 "지도 위의 고정된 지점"입니다. 남의 위치와 상관없이 같은 곳을 가리키고 싶을 때 씁니다.

이제 다섯 위치에 호박과 수박을 심습니다. **각 좌표에 어떤 작물이 있는지**를 먼저 확인하세요.

```python
blocks.place(PUMPKIN, location1)
blocks.place(MELON_BLOCK, location2)
blocks.place(PUMPKIN, location3)
blocks.place(MELON_BLOCK, location4)
blocks.place(PUMPKIN, location5)
```

> 💡 어떤 위치에 어떤 작물이 있어야 하는지는 월드의 안내판과 땅에 표시된 표시를 보면 알 수 있습니다. 좌표를 확인하려면 **코딩 창 절반 크기 버튼**을 눌러 게임 화면과 코드 창을 동시에 띄워 두면 편합니다.

이 활동의 진짜 목적은 작물 심기가 아니라 **"좌표를 변수에 담아 두면 재사용이 쉽다"** 는 사실을 느끼는 것입니다. 같은 위치에 여러 번 블록을 놓을 때 변수 하나면 충분합니다.

## 5. 활동 3 — 계산이 잘못되었을까?

세 번째 활동은 **가격 계산**입니다. 템플릿에는 과일 가격이 변수로 주어집니다.

```python
apple = 10
melon = 15
berries = 20
potato = 2
```

### 1단계 — 총액 구하기

먼저 `cost` 변수를 만들고, 모니터에 표시된 값들의 합계를 계산합니다.

```python
cost = apple + melon + berries + potato
player.say(cost)
```

### 2단계 — 새 작물 추가하기

호박(`pumpkin`)이 새로 등장했습니다. **`berries`와 `apple`의 차이**를 값으로 저장하고, 그 값을 `cost`에 더합니다.

```python
pumpkin = berries - apple
cost = cost + pumpkin
```

`cost = cost + pumpkin`은 `cost += pumpkin`과 같습니다. 둘 다 `cost`에 `pumpkin`을 더해 다시 저장합니다.

### 3단계 — 가격 변동 반영하기

마지막으로 사과 가격이 2 오르고, 수박 가격이 3 내렸습니다. `+=`와 `-=`를 씁니다.

```python
apple += 2
melon -= 3
```

### 전체 코드

```python
apple = 10
melon = 15
berries = 20
potato = 2

pumpkin = berries - apple      # 2단계
apple += 2                     # 3단계: 사과 +2
melon -= 3                     # 3단계: 수박 -3

cost = apple + melon + berries + potato + pumpkin
player.say(cost)
```

> ⚠️ **순서가 중요합니다.** `cost`를 먼저 계산하고 나중에 가격을 바꾸면, 총액에는 가격 변동이 반영되지 않습니다. "지금 값을 계산해서 저장"하는 것이므로 **값을 바꾼 뒤에 계산**해야 합니다.

계산 결과를 확인하고, 채팅창에 나온 숫자와 일치하는 버튼을 누르세요.

## 6. 변수 없이 vs 변수 있게

같은 일을 두 가지로 써 보면 변수의 가치가 보입니다.

```python
# 변수 없이
player.say(10 + 15 + 20 + 2)
player.say(10 + 15 + 20 + 2 + 10)
player.say(12 + 12 + 20 + 2 + 10)

# 변수 있게
apple = 10
melon = 15
berries = 20
potato = 2
pumpkin = berries - apple
apple += 2
melon -= 3
cost = apple + melon + berries + potato + pumpkin
player.say(cost)
```

가격이 바뀔 때 어디를 고쳐야 하는지 생각해 보세요. 변수 없이 쓴 코드는 **세 군데를 모두** 고쳐야 하고, 하나를 빠뜨리면 조용히 틀린 답이 나옵니다. 변수 있게 쓴 코드는 **가격 한 줄만** 고치면 됩니다.

## 7. 자주 하는 실수와 해결법

| 증상 | 원인 | 해결 |
|---|---|---|
| `melon is not defined` | 변수 이름 오타 또는 만들지 않음 | 철자 확인, 먼저 대입 |
| `apple`이 출력됨 | 따옴표 없이 변수를 출력 | 변수면 따옴표 없이 쓰는 게 맞음 |
| `10`이 아니라 `"10"`처럼 나옴 | 숫자를 따옴표로 감쌈 | 숫자는 따옴표 없이 |
| 총액이 안 바뀜 | 가격 변경 전에 cost 계산 | 순서 바꾸기 |
| `+=`를 `=+`로 씀 | 기호 순서 오류 | `+=`, `-=` |
| 변수 이름에 띄어쓰기 | `cat name` | `cat_name` |
| 같은 이름을 두 번 만듦 | 재대입이 아니라 새 변수인 줄 앎 | 파이썬은 마지막 값이 남음 |

## 8. 오늘의 월드 열기

이 편의 활동은 마이크로소프트가 무료로 배포하는 공식 **Python 101** 월드 **Lesson 3**에서 진행합니다. 월드 파일을 따로 내려받지 않고, 마인크래프트 에듀케이션 안의 라이브러리에서 바로 열면 됩니다.

1. 마인크래프트 에듀케이션을 실행하고 로그인합니다.
2. **Library(라이브러리)** → **Computer Science** → **Python 101** → **Lesson 3** 월드를 선택합니다.
3. 월드가 열리면 이 글을 옆에 두고 순서대로 따라옵니다.

👉 [공식 Python 101 자료 안내 — education.minecraft.net](https://education.minecraft.net/en-us/resources/computer-science/python-101)

> ⚠️ Python 101 월드는 **마인크래프트 에듀케이션 에디션**에서만 열립니다. 일반 마인크래프트(자바/베드락)에서는 열리지 않습니다.

## 9. 정리

- 변수는 **`이름 = 값`** 으로 만듭니다.
- `pos()`는 상대 좌표, `world()`는 절대 좌표입니다.
- `+=`, `-=`로 값을 **누적해서 바꿀** 수 있습니다.
- 계산 결과를 저장할 때는 **값을 바꾼 뒤에 계산**해야 합니다.

다음 편에서는 **리스트**를 배웁니다. 변수가 하나의 값을 담는 상자라면, 리스트는 **여러 값을 순서대로 담는 서랍장**입니다. 동물 다섯 마리를 리스트에 넣고 인덱스로 꺼내 소환하고, 사료 목록에서 특정 항목만 빼는 활동을 합니다. 인덱스가 0부터 시작한다는 사실이 이때 가장 중요한 함정이 됩니다.

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 2편 블록과 좌표](/python/mc-python-02-blocks-place-coordinates/) · **3편 · 변수와 계산** · [시리즈 전체 보기](/categories/#python) · [4편 리스트 →](/python/mc-python-04-lists-animals/)

오늘도 즐거운 코딩 하세요! 😊
