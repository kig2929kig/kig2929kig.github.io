---
layout: single
title: "[파이썬 #08] 마인크래프트 에듀케이션 — 함수, 한 번 만들고 여러 번 쓰기"
classes: wide
toc: true
categories: [Python]
tags: [마인크래프트, 코딩 교육, 파이썬]
excerpt: "같은 코드를 이름 붙여 묶는 def 함수를 배웁니다. 묘목 심고 비료 주기, 돌 부수고 나무 심기, 초원 가꾸기 활동을 통해 함수 정의·호출·들여쓰기와 코드 재사용 감각을 익힙니다."
---

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 7편 while 반복문](/python/mc-python-07-while-loops-wall/) · **8편 · 함수** · [시리즈 전체 보기](/categories/#python) · [9편 게임 만들기 →](/python/mc-python-09-while-true-agent-invader/)

> ⚠️ **NOT AN OFFICIAL MINECRAFT EDUCATION PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**  
> 이 글은 마인크래프트 에듀케이션 공식 **Python 101** 수업을 직접 진행하며 정리한 개인 학습 기록입니다. Microsoft·Mojang과 제휴·후원·승인 관계가 없습니다.  
> 화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용 · 삽화: 직접 제작(AI 생성)  
> 발행인: 강인구 · 문의: edu.kig2929kig@gmail.com

지금까지 코드는 위에서 아래로 한 줄씩 실행됐습니다. 그런데 같은 동작을 여러 번 써야 한다면? 복사·붙여넣기를 하면 코드가 길어지고, 하나를 고칠 때 여러 곳을 고쳐야 합니다.

**함수(function)** 는 이 문제를 해결합니다. 자주 쓰는 코드에 **이름을 붙여 묶어 두고**, 필요할 때 이름만 불러 쓰는 것입니다.

![묘목을 심는 에이전트와 설계도 두루마리](/assets/images/mc-python/lesson-08.png)

*8편의 무대: 같은 작업을 반복해서 수행하는 함수를 만들어 나무를 심습니다. (삽화: 직접 제작(AI 생성))*

## 1. 함수 정의와 호출

```python
def say_hello():
    player.say("안녕하세요!")
```

- `def` : "함수를 정의하겠다"는 선언입니다.
- `say_hello` : 함수 이름입니다. 변수처럼 짓되, **동사로 시작**하면 읽기 좋습니다.
- `()` : 매개변수를 받는 자리입니다. 지금은 비어 있습니다.
- `:` 과 들여쓰기 : 함수가 하는 일을 적습니다.

**정의만 해서는 아무 일도 일어나지 않습니다.** 불러야 실행됩니다.

```python
say_hello()      # 안녕하세요!
say_hello()      # 안녕하세요!
```

| 구분 | 의미 |
|---|---|
| `def say_hello():` | 함수 만들기 (설계도) |
| `say_hello()` | 함수 부르기 (실행) |

> ⚠️ **가장 흔한 실수는 정의만 하고 호출하지 않는 것**입니다. 코드를 실행했는데 아무 반응이 없다면 함수를 불렀는지 확인하세요.

## 2. 활동 1 — 한 줄씩 나무 심기

![MakeCode 파이썬 에디터 실제 화면](/assets/images/mc-python/editor-08.png)

*8편 튜토리얼 화면. `def plant_tree():`로 함수를 정의하고, `for` 반복문 안에서 그 함수를 호출해 여러 칸에 나무를 심는 모습입니다. (화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용)*

첫 활동은 **묘목을 심고 비료를 6번 주는 작업**을 함수로 만드는 것입니다.

에이전트의 인벤토리는 이렇게 쓰입니다.

| 슬롯 | 아이템 |
|---|---|
| 1번 | 묘목 |
| 2번 | 비료 |

```python
def plant_tree():
    # 왼쪽 땅을 경작하고 묘목을 심은 뒤, 비료를 6번 준다
    agent.set_slot(1)
    agent.till(LEFT)
    agent.place(LEFT)

    agent.set_slot(2)
    for i in range(6):
        agent.place(LEFT)
```

이제 함수를 호출하며 한 칸씩 이동합니다.

```python
agent.move(FORWARD, 1)
plant_tree()
agent.move(FORWARD, 1)
plant_tree()
agent.move(FORWARD, 1)
plant_tree()
```

만약 함수를 쓰지 않았다면 위 코드가 **세 배**로 늘어났을 것입니다. 함수 하나로 코드가 훨씬 읽기 쉬워졌습니다.

> 💡 **함수 위에 주석으로 역할을 적어 두세요.** `# 왼쪽 땅을 경작하고 묘목을 심은 뒤, 비료를 6번 준다`처럼 한 줄만 있어도 나중에 코드를 볼 때 큰 도움이 됩니다.

### `set_slot()`이 왜 필요할까?

에이전트는 **한 번에 한 종류의 아이템만** 사용합니다. 묘목을 심을 때는 1번 슬롯, 비료를 줄 때는 2번 슬롯을 선택해야 합니다.

```python
agent.set_slot(1)    # 묘목 선택
agent.place(LEFT)    # 묘목 심기

agent.set_slot(2)    # 비료 선택
agent.place(LEFT)    # 비료 주기
```

슬롯을 바꾸지 않으면 비료 대신 묘목을 계속 놓거나, 아무 일도 일어나지 않습니다.

## 3. 활동 2 — 바위 제거하기

두 번째 활동은 **상황에 따라 다른 함수를 호출**하는 것입니다.

```python
def remove_stone():
    # 앞의 돌을 부수고 수집한다
    agent.destroy(FORWARD)
    agent.collect_all()
    agent.move(FORWARD, 1)

def plant_sapling():
    # 지나온 땅을 경작하고 묘목을 심는다
    agent.move(FORWARD, 1)
    agent.till(BACK)
    agent.place(BACK)
```

이제 12칸을 지나며 블록을 검사합니다.

```python
for i in range(12):
    if agent.inspect(AgentInspection.BLOCK, FORWARD) == STONE:
        remove_stone()
    elif agent.inspect(AgentInspection.BLOCK, FORWARD) == GRASS:
        plant_sapling()
    else:
        agent.move(FORWARD, 1)
```

| 앞의 블록 | 호출하는 함수 | 결과 |
|---|---|---|
| `STONE` | `remove_stone()` | 돌을 부수고 전진 |
| `GRASS` | `plant_sapling()` | 경작하고 묘목 심기 |
| 그 외 | — | 그냥 전진 |

**함수 이름만 읽어도 무슨 일을 하는지 알 수 있습니다.** 이것이 함수를 쓰는 가장 큰 이유입니다. 코드가 "명령의 나열"에서 "이야기"로 바뀝니다.

> ⚠️ 함수 안에서 `agent.move(FORWARD, 1)`를 넣었다면, 함수를 호출한 뒤에 또 이동하지 않도록 조심하세요. 이동이 두 번 일어나 한 칸씩 밀리는 실수가 흔합니다.

## 4. 활동 3 — 나무가 가득한 초원 만들기

세 번째 활동은 **작은 함수 여러 개를 조합**해 넓은 구역을 가꾸는 것입니다.

```python
def move_forward():
    # 한 칸 전진하고, 잔디면 묘목을 심는다
    if agent.inspect(AgentInspection.BLOCK, DOWN) == GRASS:
        plant_sapling()
    agent.move(FORWARD, 1)

def turn_right():
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 1)
    agent.turn(RIGHT_TURN)

def turn_left():
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 1)
    agent.turn(LEFT_TURN)
```

이렇게 하면 **한 줄 이동 → 오른쪽 회전 → 한 줄 이동 → 왼쪽 회전**을 반복하는 지그재그 경로를 만들 수 있습니다.

```python
for row in range(4):
    for i in range(9):
        move_forward()
    turn_right()
    for i in range(9):
        move_forward()
    turn_left()
```

| 함수 | 역할 |
|---|---|
| `move_forward()` | 전진 + 필요하면 묘목 심기 |
| `turn_right()` | 오른쪽으로 방향 전환 후 다음 줄로 |
| `turn_left()` | 왼쪽으로 방향 전환 후 다음 줄로 |

이 구조는 5편의 카펫 청소, 10편의 "봄이 찾아왔어요" 활동과 똑같습니다. **넓은 구역 = 줄 반복 + 칸 반복**입니다.

## 5. 함수에 값 넘기기 (조금 더)

함수는 값을 받아서 쓸 수도 있습니다. 이걸 **매개변수**라고 합니다.

```python
def build_wall(block_type, length):
    for i in range(length):
        blocks.place(block_type, pos(i + 1, 0, 0))

build_wall(BRICKS, 5)
build_wall(STONE, 8)
```

| 호출 | 결과 |
|---|---|
| `build_wall(BRICKS, 5)` | 벽돌 벽 5칸 |
| `build_wall(STONE, 8)` | 돌 벽 8칸 |

함수 하나로 **재료와 길이를 바꿔 가며** 여러 벽을 만들 수 있습니다. 8편 활동에서는 매개변수 없이도 충분하지만, 이 개념을 알면 10편의 종합 프로젝트가 훨씬 쉬워집니다.

### 값을 돌려주기: return

```python
def add(a, b):
    return a + b

result = add(3, 4)
player.say(result)      # 7
```

`return`은 함수의 결과를 밖으로 돌려줍니다. 지금은 "이런 것도 있다" 정도만 알아 두세요.

## 6. 함수가 코드를 바꾸는 방식

```python
# 함수 없이
agent.set_slot(1)
agent.till(LEFT)
agent.place(LEFT)
agent.set_slot(2)
for i in range(6):
    agent.place(LEFT)
agent.move(FORWARD, 1)
agent.set_slot(1)
agent.till(LEFT)
...

# 함수로
def plant_tree():
    ...
plant_tree()
agent.move(FORWARD, 1)
plant_tree()
```

함수로 바꾸면 **"무엇을 하는지"가 한눈에 보이고**, 묘목 심는 방식을 바꿀 때 **함수 하나만 고치면** 모든 호출이 함께 바뀝니다.

## 7. 자주 하는 실수와 해결법

| 증상 | 원인 | 해결 |
|---|---|---|
| 아무 일도 안 일어남 | 함수를 정의만 하고 호출 안 함 | `plant_tree()` 추가 |
| `IndentationError` | 함수 본문 들여쓰기 누락 | `def` 다음 줄 4칸 |
| `NameError` | 함수 이름 오타 | 정의한 이름과 같게 |
| 묘목 대신 비료를 놓음 | `set_slot` 순서 | 심기 전 1번, 비료 전 2번 |
| 한 칸씩 밀림 | 함수 안팎에서 이동 중복 | 이동 위치 한 곳으로 |
| 함수가 위에 있어야 하나? | 호출보다 정의가 먼저 | 정의를 먼저, 호출을 나중에 |
| 너무 많은 일을 한 함수 | 책임 과다 | 작은 함수로 나누기 |

## 8. 오늘의 월드 열기

이 편의 활동은 마이크로소프트가 무료로 배포하는 공식 **Python 101** 월드 **Lesson 8**에서 진행합니다. 월드 파일을 따로 내려받지 않고, 마인크래프트 에듀케이션 안의 라이브러리에서 바로 열면 됩니다.

1. 마인크래프트 에듀케이션을 실행하고 로그인합니다.
2. **Library(라이브러리)** → **Computer Science** → **Python 101** → **Lesson 8** 월드를 선택합니다.
3. 월드가 열리면 이 글을 옆에 두고 순서대로 따라옵니다.

👉 [공식 Python 101 자료 안내 — education.minecraft.net](https://education.minecraft.net/en-us/resources/computer-science/python-101)

> ⚠️ Python 101 월드는 **마인크래프트 에듀케이션 에디션**에서만 열립니다. 일반 마인크래프트(자바/베드락)에서는 열리지 않습니다.

## 9. 정리

- 함수는 **`def 이름():`** 으로 만들고, **`이름()`** 으로 부릅니다.
- 함수 본문은 **들여쓰기**로 구분합니다.
- 함수를 쓰면 코드가 짧아지고, **한 곳만 고쳐도 전체가 바뀝니다.**
- `set_slot()`으로 에이전트의 사용 아이템을 바꿉니다.

다음 편에서는 **게임**을 만듭니다. `while True:`로 계속 도는 게임 루프, 플레이어가 밟은 색깔 블록에 따라 에이전트를 움직이는 조작, 폭죽 로켓으로 금 블록을 맞히는 슈팅, 점수와 승리 화면까지. 지금까지 배운 변수·조건문·반복문·함수가 전부 모입니다.

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 7편 while 반복문](/python/mc-python-07-while-loops-wall/) · **8편 · 함수** · [시리즈 전체 보기](/categories/#python) · [9편 게임 만들기 →](/python/mc-python-09-while-true-agent-invader/)

오늘도 즐거운 코딩 하세요! 😊
