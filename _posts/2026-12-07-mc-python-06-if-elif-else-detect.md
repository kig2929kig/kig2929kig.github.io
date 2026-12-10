---
layout: single
title: "[파이썬 #06] 마인크래프트 에듀케이션 — if·elif·else, 블록을 감지하고 판단하기"
classes: wide
toc: true
categories: [Python]
tags: [마인크래프트, 코딩 교육, 파이썬]
excerpt: "에이전트가 주변을 보고 판단하게 만듭니다. detect와 inspect의 차이, if·elif·else 구조, ==·not·and 연산자, 밀리초 단위 pause까지 활동 3개로 익힙니다."
---

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 5편 for 반복문](/python/mc-python-05-for-loops-agent/) · **6편 · 조건문** · [시리즈 전체 보기](/categories/#python) · [7편 while 반복문 →](/python/mc-python-07-while-loops-wall/)

> ⚠️ **NOT AN OFFICIAL MINECRAFT EDUCATION PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**  
> 이 글은 마인크래프트 에듀케이션 공식 **Python 101** 수업을 직접 진행하며 정리한 개인 학습 기록입니다. Microsoft·Mojang과 제휴·후원·승인 관계가 없습니다.  
> 화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용 · 삽화: 직접 제작(AI 생성)  
> 발행인: 강인구 · 문의: edu.kig2929kig@gmail.com

5편까지의 에이전트는 시킨 대로만 움직였습니다. 앞에 벽이 있든 말든 그냥 갔죠. 이번 편에서는 **주변을 보고 스스로 판단하는** 에이전트를 만듭니다.

그 판단을 담당하는 것이 **조건문(if)** 입니다. "만약 ~라면" 이라는 뜻 그대로입니다.

![갈림길에 선 에이전트와 두 방향 화살표](/assets/images/mc-python/lesson-06.png)

*6편의 무대: 막힌 길과 열린 길을 구분해 스스로 길을 고르는 에이전트. (삽화: 직접 제작(AI 생성))*

## 1. 에이전트가 세상을 보는 두 가지 방법

| 명령어 | 돌려주는 값 | 쓰는 상황 |
|---|---|---|
| `agent.detect(AgentDetection.BLOCK, 방향)` | `True` / `False` | "거기에 블록이 있나?" |
| `agent.inspect(AgentInspection.BLOCK, 방향)` | 블록의 종류 | "거기에 무슨 블록이 있나?" |

```python
agent.detect(AgentDetection.BLOCK, FORWARD)     # True 또는 False
agent.inspect(AgentInspection.BLOCK, FORWARD)   # GRASS, STONE, GOLD_BLOCK ...
```

- **detect**는 "있냐 없냐"만 봅니다. 문을 열지 말지 정할 때 좋습니다.
- **inspect**는 "무엇이냐"를 봅니다. 색깔이나 재질에 따라 다르게 행동할 때 좋습니다.

## 2. if 문의 기본형

```python
if agent.detect(AgentDetection.BLOCK, FORWARD):
    agent.turn(LEFT_TURN)
```

읽는 순서는 이렇습니다.

1. `if` 뒤의 조건을 확인합니다.
2. 조건이 `True`면 들여쓰기된 코드를 실행합니다.
3. `False`면 그냥 건너뜁니다.

### 비교 연산자

| 연산자 | 뜻 | 예 |
|---|---|---|
| `==` | 같다 | `block == GRASS` |
| `!=` | 다르다 | `block != AIR` |
| `>` `<` | 크다 / 작다 | `score > 15` |
| `>=` `<=` | 이상 / 이하 | `score <= 15` |

> ⚠️ **`=`와 `==`를 꼭 구분하세요.** `if x = 1:`은 오류입니다. 비교할 때는 반드시 `==`입니다.

### else와 elif

```python
if agent.inspect(AgentInspection.BLOCK, FORWARD) == GRASS:
    agent.till(FORWARD)
elif agent.inspect(AgentInspection.BLOCK, FORWARD) == STONE:
    agent.destroy(FORWARD)
else:
    agent.move(FORWARD, 1)
```

- `if` : 첫 번째 조건
- `elif` : 앞 조건이 거짓일 때 확인하는 다음 조건 (여러 개 가능)
- `else` : 모든 조건이 거짓일 때

**위에서부터 차례로 검사하고, 처음 맞는 하나만 실행합니다.** 그래서 조건의 순서가 중요합니다.

## 3. 활동 1 — 멈추고 이동하기

![MakeCode 파이썬 에디터 실제 화면](/assets/images/mc-python/editor-06.png)

*6편 튜토리얼 화면. `if agent.detect(AgentDetection.BLOCK, LEFT):`로 왼쪽 블록을 확인하고, 조건이 맞을 때만 앞으로 이동하는 코드입니다. (화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용)*

첫 활동은 **왼쪽에 블록이 있을 때만 이동**하는 것입니다.

**파트 1:**

```python
for i in range(7):
    if agent.detect(AgentDetection.BLOCK, LEFT):
        agent.move(FORWARD, 1)
```

**파트 2:** 조건을 반대로 바꿉니다. 왼쪽에 블록이 **없을 때** 이동합니다.

```python
for i in range(7):
    if not agent.detect(AgentDetection.BLOCK, LEFT):
        agent.move(FORWARD, 1)
```

`not`은 **논리 부정**입니다. `True`를 `False`로, `False`를 `True`로 뒤집습니다.

| 원래 값 | `not`을 붙이면 |
|---|---|
| `True` | `False` |
| `False` | `True` |

**파트 3:** 마지막 금 블록까지 도달하도록, 블록을 만나면 잠시 기다렸다가 다시 이동합니다.

```python
for i in range(7):
    if not agent.detect(AgentDetection.BLOCK, LEFT):
        agent.move(FORWARD, 1)

    if agent.detect(AgentDetection.BLOCK, LEFT):
        loops.pause(2000)
        agent.move(FORWARD, 1)
```

`loops.pause(2000)`은 **2000밀리초 = 2초** 멈추라는 뜻입니다. 1000ms가 1초입니다.

> 💡 왜 기다릴까요? 월드에서 문이나 발판이 시간차로 열리는 구조라면, 기다렸다가 지나가야 합니다. 게임에서 "타이밍"을 코드로 맞추는 첫 경험입니다.

## 4. 활동 2 — 왼쪽일까, 오른쪽일까?

두 번째 활동은 **블록의 색을 보고 방향을 정하는** 것입니다. 검사한 블록의 값을 미리 정의된 변수와 비교합니다.

```python
left = BLUE_GLAZED_TERRACOTTA     # 파란색 유광 테라코타
right = PINK_GLAZED_TERRACOTTA    # 분홍색 유광 테라코타

for i in range(9):
    if agent.inspect(AgentInspection.BLOCK, FORWARD) == left:
        agent.turn(LEFT_TURN)
    elif agent.inspect(AgentInspection.BLOCK, FORWARD) == right:
        agent.turn(RIGHT_TURN)
    else:
        agent.move(FORWARD, 1)
```

동작을 표로 정리하면 이렇습니다.

| 앞에 있는 블록 | 에이전트 행동 |
|---|---|
| 파란색 테라코타 | 왼쪽으로 회전 |
| 분홍색 테라코타 | 오른쪽으로 회전 |
| 그 외 | 앞으로 이동 |

**파트 2**에서는 반복 횟수를 `9`에서 `21`로 늘리고 `elif`를 추가해, 두 색을 모두 처리하며 마지막 금 블록까지 갑니다.

> ⚠️ **`elif`는 `else if`의 줄임말입니다.** `else` 뒤에 또 `if`를 쓰면 들여쓰기가 한 단계 더 들어가고, 앞 조건이 참이어도 뒤 조건을 또 검사합니다. 여러 조건을 나열할 때는 `elif`가 맞습니다.

## 5. 활동 3 — 장애물 통과하기

세 번째 활동은 **여러 조건을 동시에 확인**하는 것입니다. `and`와 `and not`이 등장합니다.

| 연산자 | 뜻 |
|---|---|
| `A and B` | 둘 다 참일 때만 참 |
| `A and not B` | A는 참이고 B는 거짓일 때 참 |
| `not A` | A가 거짓일 때 참 |

```python
for i in range(23):
    if agent.detect(AgentDetection.BLOCK, FORWARD) and not agent.detect(AgentDetection.BLOCK, LEFT):
        agent.move(LEFT, 1)
    elif agent.detect(AgentDetection.BLOCK, FORWARD) and agent.detect(AgentDetection.BLOCK, LEFT):
        agent.move(RIGHT, 2)
    else:
        agent.move(FORWARD, 1)
```

해석해 보면 이렇습니다.

| 앞 | 왼쪽 | 판단 | 행동 |
|---|---|---|---|
| 막힘 | 뚫림 | 왼쪽으로 피할 수 있다 | 왼쪽 1칸 |
| 막힘 | 막힘 | 왼쪽도 막혔다 | 오른쪽 2칸 |
| 뚫림 | — | 그냥 간다 | 앞으로 1칸 |

이렇게 **조건을 조합하면 복잡한 상황도 논리로 정리**할 수 있습니다. 이 활동이 6편의 하이라이트입니다.

## 6. 조건문을 읽는 연습

다음 코드의 실행 결과를 머릿속으로 따라가 보세요.

```python
x = 5
if x > 10:
    player.say("큰 수")
elif x > 3:
    player.say("중간 수")
else:
    player.say("작은 수")
```

`x`는 5입니다. 첫 조건 `5 > 10`은 거짓, 두 번째 `5 > 3`은 참입니다. 그래서 **`중간 수`** 가 출력됩니다.

> 💡 `elif`는 앞 조건이 거짓일 때만 검사합니다. 그래서 조건의 **순서를 바꾸면 결과도 바뀝니다.** `x > 3`을 먼저 쓰면 5는 "중간 수"로 걸리고, `x > 10`은 검사조차 되지 않습니다.

## 7. 자주 하는 실수와 해결법

| 증상 | 원인 | 해결 |
|---|---|---|
| `SyntaxError` | `if` 뒤 콜론 누락 | `if 조건:` |
| `IndentationError` | 조건문 안쪽 들여쓰기 없음 | 4칸 들여쓰기 |
| 항상 else만 실행 | `=`와 `==` 혼동 | 비교는 `==` |
| `not`이 반대로 동작 | 괄호 위치 | `not (A and B)`처럼 묶기 |
| detect가 항상 False | 방향 상수 오타 | `FORWARD`, `LEFT` 대문자 |
| inspect 결과가 다름 | 블록 이름이 다름 | 자동 완성으로 확인 |
| 2초가 안 기다려짐 | `pause(2)`로 씀 | `pause(2000)` (밀리초) |
| 조건이 많은데 else로 몰림 | elif 순서 문제 | 좁은 조건을 위에 |

## 8. 오늘의 월드 열기

이 편의 활동은 마이크로소프트가 무료로 배포하는 공식 **Python 101** 월드 **Lesson 6**에서 진행합니다. 월드 파일을 따로 내려받지 않고, 마인크래프트 에듀케이션 안의 라이브러리에서 바로 열면 됩니다.

1. 마인크래프트 에듀케이션을 실행하고 로그인합니다.
2. **Library(라이브러리)** → **Computer Science** → **Python 101** → **Lesson 6** 월드를 선택합니다.
3. 월드가 열리면 이 글을 옆에 두고 순서대로 따라옵니다.

👉 [공식 Python 101 자료 안내 — education.minecraft.net](https://education.minecraft.net/en-us/resources/computer-science/python-101)

> ⚠️ Python 101 월드는 **마인크래프트 에듀케이션 에디션**에서만 열립니다. 일반 마인크래프트(자바/베드락)에서는 열리지 않습니다.

## 9. 정리

- `agent.detect()`는 **블록이 있는지**, `agent.inspect()`는 **무엇인지** 알려줍니다.
- `if` / `elif` / `else`는 **위에서부터 검사해 처음 맞는 하나**만 실행합니다.
- `not`은 조건을 뒤집고, `and`는 두 조건을 모두 만족해야 참입니다.
- `loops.pause(1000)`은 **1초**입니다.

다음 편에서는 **while 반복문**을 배웁니다. for가 "정해진 횟수"라면, while은 **"조건이 만족하는 동안 계속"** 입니다. 레드스톤 가루를 따라가며 벽을 쌓고, 지형이 높아지면 스스로 올라가 방화벽을 잇는 에이전트를 만듭니다. 무한 반복의 위험도 함께 배웁니다.

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 5편 for 반복문](/python/mc-python-05-for-loops-agent/) · **6편 · 조건문** · [시리즈 전체 보기](/categories/#python) · [7편 while 반복문 →](/python/mc-python-07-while-loops-wall/)

오늘도 즐거운 코딩 하세요! 😊
