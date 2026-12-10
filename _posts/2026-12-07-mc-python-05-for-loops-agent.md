---
layout: single
title: "[파이썬 #05] 마인크래프트 에듀케이션 — for 반복문, 에이전트에게 일 시키기"
classes: wide
toc: true
categories: [Python]
tags: [마인크래프트, 코딩 교육, 파이썬]
excerpt: "같은 일을 여러 번 시키는 for 반복문과 range()를 배웁니다. 들여쓰기의 규칙, 중첩 반복문에서 변수 이름을 바꿔야 하는 이유, 상자 옮기기·세탁기 돌리기·카펫 청소 활동 3개를 다룹니다."
---

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 4편 리스트](/python/mc-python-04-lists-animals/) · **5편 · for 반복문** · [시리즈 전체 보기](/categories/#python) · [6편 조건문 →](/python/mc-python-06-if-elif-else-detect/)

> ⚠️ **NOT AN OFFICIAL MINECRAFT EDUCATION PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**  
> 이 글은 마인크래프트 에듀케이션 공식 **Python 101** 수업을 직접 진행하며 정리한 개인 학습 기록입니다. Microsoft·Mojang과 제휴·후원·승인 관계가 없습니다.  
> 화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용 · 삽화: 직접 제작(AI 생성)  
> 발행인: 강인구 · 문의: edu.kig2929kig@gmail.com

2편에서 통로를 만들며 블록을 다섯 번 놓았습니다. 4편에서는 리스트를 돌며 블록을 놓았죠. 그때 "이걸 자동으로 반복할 수 없을까?"라는 생각이 들었다면, 이번 편이 그 답입니다.

**for 반복문**은 같은 코드를 정해진 횟수만큼 반복합니다. 그리고 마인크래프트에는 **에이전트(Agent)** 라는 로봇이 있어서, 반복 작업을 대신 시킬 수 있습니다. 에이전트는 지치지도, 화내지도 않습니다.

![농장을 한 바퀴 도는 경로와 반복 화살표](/assets/images/mc-python/lesson-05.png)

*5편의 무대: 같은 작업을 여러 번 반복하는 에이전트의 이동 경로를 설계합니다. (삽화: 직접 제작(AI 생성))*

## 1. 에이전트 먼저 만나기

에이전트는 마인크래프트 에듀케이션에서 코드로 조종하는 작은 로봇입니다. 주요 명령어는 이렇습니다.

| 명령어 | 하는 일 |
|---|---|
| `agent.move(FORWARD, 5)` | 앞으로 5칸 이동 |
| `agent.turn(LEFT_TURN)` | 왼쪽으로 90도 회전 |
| `agent.collect_all()` | 주변 아이템 모두 줍기 |
| `agent.drop_all(FORWARD)` | 가진 아이템을 앞에 모두 버리기 |
| `agent.place(FORWARD)` | 앞에 블록 놓기 |
| `agent.destroy(FORWARD)` | 앞의 블록 부수기 |
| `agent.till(RIGHT)` | 오른쪽 땅 경작 |
| `agent.set_slot(1)` | 인벤토리 1번 슬롯 선택 |

방향 상수는 `FORWARD`, `BACK`, `LEFT`, `RIGHT`, `UP`, `DOWN`이고, 회전은 `LEFT_TURN`, `RIGHT_TURN`입니다.

> 💡 **`agent.move()`는 한 번에 여러 칸을 갑니다.** `agent.move(FORWARD, 5)`는 5칸을 이동하지만, 그 사이에 블록을 놓거나 아이템을 줍지는 않습니다. "지나가면서 일하기"는 반복문으로 한 칸씩 처리해야 합니다.

## 2. for 반복문의 기본형

```python
for i in range(4):
    agent.collect_all()
```

- `for` : "반복하겠다"는 선언입니다.
- `i` : 반복 변수입니다. 몇 번째 반복인지 담깁니다. 다른 이름을 써도 됩니다.
- `range(4)` : 0, 1, 2, 3을 만들어 냅니다. **4는 포함되지 않습니다.**
- 끝의 **콜론(`:`)** 을 잊지 마세요.
- 반복할 코드는 **들여쓰기(보통 4칸, Tab 키)** 합니다.

### range()의 세 가지 모양

```python
for i in range(4):        # 0 1 2 3
for i in range(2, 5):     # 2 3 4
for i in range(0, 10, 2): # 0 2 4 6 8
```

| 모양 | 뜻 |
|---|---|
| `range(n)` | 0부터 n-1까지 n번 |
| `range(a, b)` | a부터 b-1까지 |
| `range(a, b, s)` | a부터 b-1까지 s씩 증가 |

> ⚠️ **`range(4)`는 4번 반복합니다. 0부터 3까지입니다.** "4까지"라고 생각해서 5번 반복하는 코드를 쓰는 실수가 아주 흔합니다.

## 3. 들여쓰기가 곧 "반복 범위"입니다

```python
for i in range(3):
    agent.collect_all()
agent.move(FORWARD, 1)
```

이 코드에서 `collect_all`은 **3번** 실행되고, `move`는 **1번** 실행됩니다. `move`는 들여쓰기가 없어서 반복문 밖에 있기 때문입니다.

```python
for i in range(3):
    agent.collect_all()
    agent.move(FORWARD, 1)
```

이번에는 둘 다 3번 실행됩니다. **들여쓰기 한 단계가 "반복에 포함되느냐"를 결정합니다.** 파이썬에서 들여쓰기는 스타일이 아니라 문법입니다.

> 💡 여러 줄을 한꺼번에 들여쓰기하려면 블록을 선택한 뒤 **Tab 키**를 누르세요. 반대로 내어쓰기는 **Shift + Tab** 입니다.

## 4. 활동 1 — 너무 무거워요!

![MakeCode 파이썬 에디터 실제 화면](/assets/images/mc-python/editor-05.png)

*5편 튜토리얼 화면. `for i in range(4):` 아래에 들여쓰기한 명령 네 줄이 한 슴으로 묶여 네 번 반복됩니다. 실행은 오른쪽 아래 ▶ 버튼으로 합니다. (화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용)*

첫 활동은 상자를 **4번** 옮기는 작업입니다.

**파트 1:** 에이전트가 상자를 수집하고, 앞으로 6블록 이동한 뒤, 상자를 앞쪽에 놓습니다.

```python
agent.collect_all()
agent.move(FORWARD, 6)
agent.place(FORWARD)
```

**파트 2:** 시작 위치로 돌아와서 같은 작업을 4번 반복합니다.

```python
for i in range(4):
    agent.collect_all()
    agent.move(FORWARD, 6)
    agent.place(FORWARD)
    agent.move(BACK, 6)
```

`agent.move(BACK, 6)`이 "돌아오기"입니다. 상자는 자동으로 쌓이므로, 같은 동작을 반복하면 창고가 채워집니다.

> ⚠️ **돌아올 때는 `BACK`을 쓰세요.** 방향을 헷갈려 `FORWARD`로 계속 가면 에이전트가 벽에 부딪혀 제자리에 서 있게 됩니다.

## 5. 활동 2 — 세탁기 회전시키기

두 번째 활동은 **중첩 반복문(nested loop)** 입니다. 반복문 안에 또 반복문이 들어갑니다.

**파트 1:** 빨래를 모아 앞으로 이동해 세탁기 안으로 들어가고, 왼쪽으로 **20번** 회전한 뒤 나옵니다.

```python
for i in range(20):
    agent.turn(LEFT_TURN)
```

**파트 2:** 이 작업을 **3번** 반복합니다.

```python
for j in range(3):
    agent.collect_all()
    agent.move(FORWARD, 7)
    agent.drop_all(FORWARD)
    for i in range(20):
        agent.turn(LEFT_TURN)
    agent.collect_all()
    agent.move(BACK, 7)
    agent.drop_all(LEFT)
```

> ⚠️ **바깥 반복문과 안쪽 반복문은 변수 이름이 달라야 합니다.** 둘 다 `i`를 쓰면 안쪽 반복이 바깥 변수를 덮어써서 예상과 다르게 동작합니다. 그래서 위 코드는 바깥을 `j`, 안쪽을 `i`로 썼습니다.

실행 순서를 글로 풀어 보면 이렇습니다.

1. 바깥 반복 1회차: 빨래 모으기 → 7칸 이동 → 내려놓기 → 20번 회전 → 다시 줍기 → 7칸 후진 → 내려놓기
2. 2회차, 3회차에 같은 일을 반복

> 💡 회전 20번은 90도 × 20 = **1800도**, 즉 5바퀴입니다. 세탁기가 도는 느낌을 내려고 일부러 많이 돌리는 것입니다. `loops.pause()`를 넣으면 더 그럴듯합니다.

## 6. 활동 3 — 카펫 청소하기

세 번째 활동은 **중첩 반복문으로 넓은 구역을 청소**하는 것입니다.

**파트 1:** 작은 카펫을 앞으로 갔다가, 오른쪽으로 한 칸, 다시 뒤로 오는 경로로 청소합니다.

```python
for i in range(5):
    agent.collect_all()
    agent.move(FORWARD, 1)
agent.move(RIGHT, 1)
for k in range(5):
    agent.collect_all()
    agent.move(BACK, 1)
```

**파트 2:** 이 왕복을 3번 반복해 더 큰 카펫을 청소하고, 마지막에 먼지를 오른쪽 쓰레기통에 버립니다.

```python
for j in range(3):
    for i in range(5):
        agent.collect_all()
        agent.move(FORWARD, 1)
    agent.move(RIGHT, 1)
    for k in range(5):
        agent.collect_all()
        agent.move(BACK, 1)
    agent.move(RIGHT, 1)

agent.drop_all(RIGHT)
```

| 반복문 | 역할 |
|---|---|
| `for j` | 줄(row) 3개 |
| `for i` | 앞으로 5칸 |
| `for k` | 뒤로 5칸 |

이렇게 **바깥 반복 = 줄, 안쪽 반복 = 칸**으로 나누면 넓은 구역도 규칙적으로 처리할 수 있습니다. 10편에서 나오는 "봄이 찾아왔어요" 활동도 정확히 이 구조입니다.

## 7. 반복 횟수를 세는 법

"몇 번 반복해야 하지?"가 헷갈릴 때는 **시작점과 끝점을 종이에 적어 보세요.**

| 하고 싶은 일 | 코드 |
|---|---|
| 5칸 이동하며 블록 놓기 | `for i in range(5)` |
| 1부터 10까지 출력 | `for i in range(1, 11)` |
| 짝수만 5개 | `for i in range(0, 10, 2)` |
| 리스트 전체 | `for i in range(len(my_list))` |

## 8. 자주 하는 실수와 해결법

| 증상 | 원인 | 해결 |
|---|---|---|
| `IndentationError` | 들여쓰기 없음/불일치 | 콜론 다음 줄은 4칸 |
| `SyntaxError` | `for i in range(4)` 뒤 콜론 누락 | `:` 붙이기 |
| 5번 반복됨 | `range(4)`를 4까지로 착각 | 0~3, 즉 4번 |
| 반복문 밖 코드가 같이 반복 | 들여쓰기 과다 | 반복할 줄만 들여쓰기 |
| 중첩 반복이 이상하게 돎 | 안팎 변수 이름이 같음 | `i`, `j`, `k` 구분 |
| 에이전트가 벽에 걸림 | 이동 칸 수가 지형과 안 맞음 | 칸 수를 하나씩 줄여 확인 |
| 아이템을 안 줍고 지나감 | `move(FORWARD, 5)`로 한 번에 이동 | 한 칸씩 + `collect_all()` |

## 9. 오늘의 월드 열기

이 편의 활동은 마이크로소프트가 무료로 배포하는 공식 **Python 101** 월드 **Lesson 5**에서 진행합니다. 월드 파일을 따로 내려받지 않고, 마인크래프트 에듀케이션 안의 라이브러리에서 바로 열면 됩니다.

1. 마인크래프트 에듀케이션을 실행하고 로그인합니다.
2. **Library(라이브러리)** → **Computer Science** → **Python 101** → **Lesson 5** 월드를 선택합니다.
3. 월드가 열리면 이 글을 옆에 두고 순서대로 따라옵니다.

👉 [공식 Python 101 자료 안내 — education.minecraft.net](https://education.minecraft.net/en-us/resources/computer-science/python-101)

> ⚠️ Python 101 월드는 **마인크래프트 에듀케이션 에디션**에서만 열립니다. 일반 마인크래프트(자바/베드락)에서는 열리지 않습니다.

## 10. 정리

- `for i in range(n):` 은 **n번 반복**합니다. (0부터 n-1까지)
- 반복할 코드는 **들여쓰기**로 구분합니다.
- 중첩 반복문에서는 **변수 이름을 다르게** 씁니다.
- 에이전트에게 반복 작업을 시키면 넓은 구역도 자동으로 처리할 수 있습니다.

다음 편에서는 **조건문**을 배웁니다. "왼쪽에 블록이 있으면 이동한다", "블록이 파란색이면 왼쪽으로, 분홍색이면 오른쪽으로 돈다"처럼 **상황에 따라 다르게 행동**하는 코드를 만듭니다. `if`, `elif`, `else`와 함께 `not`, `and` 연산자도 등장합니다. 에이전트가 처음으로 "판단"을 하기 시작하는 편입니다.

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 4편 리스트](/python/mc-python-04-lists-animals/) · **5편 · for 반복문** · [시리즈 전체 보기](/categories/#python) · [6편 조건문 →](/python/mc-python-06-if-elif-else-detect/)

오늘도 즐거운 코딩 하세요! 😊
