---
layout: single
title: "[파이썬 #10] 마인크래프트 에듀케이션 — 종합 프로젝트, 문법 퀴즈부터 미로 탈출까지"
classes: wide
toc: true
categories: [Python]
tags: [마인크래프트, 코딩 교육, 파이썬]
excerpt: "10편 시리즈의 마지막입니다. 문법 기호 채우기, 조명 설치, 계산 퀴즈, 꽃밭 만들기, 측면 이동, 광물 채굴, 다이아몬드 개수 세기, 미로 탈출, 리스트 정리까지 10개의 미니 프로젝트로 그동안 배운 문법을 모두 점검합니다."
---

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 9편 게임 만들기](/python/mc-python-09-while-true-agent-invader/) · **10편 · 종합 프로젝트** · [시리즈 전체 보기](/categories/#python)

> ⚠️ **NOT AN OFFICIAL MINECRAFT EDUCATION PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**  
> 이 글은 마인크래프트 에듀케이션 공식 **Python 101** 수업을 직접 진행하며 정리한 개인 학습 기록입니다. Microsoft·Mojang과 제휴·후원·승인 관계가 없습니다.  
> 화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용 · 삽화: 직접 제작(AI 생성)  
> 발행인: 강인구 · 문의: edu.kig2929kig@gmail.com

드디어 마지막 편입니다. 1편에서 `player.say("Hi")` 한 줄로 시작했는데, 이제는 게임까지 만들 수 있게 되었습니다.

10편은 새로운 문법을 배우는 편이 아니라 **그동안 배운 것을 스스로 점검하는 편**입니다. 월드에는 10개의 미니 프로젝트가 준비되어 있습니다. 각 활동의 요구 사항을 읽고, 직접 코드를 작성해 보세요. 막히면 해당 편으로 돌아가면 됩니다.

![언덕 위에서 곡괭이를 든 에이전트와 완성된 마을](/assets/images/mc-python/lesson-10.png)

*10편의 무대: 10개의 프로젝트를 모두 마치면 나만의 마을이 완성됩니다. (삽화: 직접 제작(AI 생성))*

## 활동 1 — 이 문법은 무엇일까!?

![MakeCode 파이썬 에디터 실제 화면](/assets/images/mc-python/editor-10.png)

*10편 튜토리얼 화면. 빠진 문법 기호를 채워 넣는 활동으로, `for` 반복문과 `player.say("Finished")`를 편집기에 입력한 모습입니다. (화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용)*

따옴표가 빠진 코드를 문법에 맞게 고치는 활동입니다.

```python
for i in range 10
    agent move FORWARD 1
player say  Finished
```

정답은 이렇습니다.

```python
for i in range(10):
    agent.move(FORWARD, 1)
player.say("Finished")
```

| 빠진 것 | 위치 | 복구한 기호 |
|---|---|---|
| 괄호 | `range` 뒤 | `(10)` |
| 콜론 | `for` 줄 끝 | `:` |
| 점 | `agent`와 `move` 사이 | `.` |
| 괄호·콤마 | `move` 인자 | `(FORWARD, 1)` |
| 점·괄호·따옴표 | `player say` | `.say("Finished")` |

고친 코드를 실행한 뒤, **빠진 기호에 해당하는 블록**을 월드의 알맞은 위치에 설치하면 됩니다.

> 💡 이 활동은 1편에서 배운 **괄호·점·따옴표**가 얼마나 중요한지 다시 확인시켜 줍니다. 문법 오류의 90%는 이 세 가지입니다.

## 활동 2 — 눈부신 조명 만들기

통로를 따라 이동하며 **금 블록에 도달할 때까지** 레드스톤 조명을 설치합니다.

```python
while not blocks.test_for_block(GOLD_BLOCK, pos(0, 0, 1)):
    agent.place(DOWN)
    agent.move(FORWARD, 1)
```

- `while not ...` : 금 블록이 앞에 나타나지 않는 동안 반복
- `agent.place(DOWN)` : 아래에 조명 설치
- `agent.move(FORWARD, 1)` : 한 칸 전진

> ⚠️ **`test_for_block`의 위치는 월드마다 기준이 다릅니다.** 플레이어 기준인지 에이전트 기준인지 확인하고, 값이 맞지 않으면 `pos()`의 숫자를 조정하세요. 9편 활동 2와 같은 구조입니다.

## 활동 3 — 다이아몬드일까, 흙일까?

네 개의 계산식을 풀고, 결과에 따라 블록을 고릅니다.

| 계산식 | 결과 | 블록 |
|---|---|---|
| `10000 / 10000 + 64.64 + 64.64 - 72 - 57.28` | 1 | 다이아몬드 |
| `64 / 4 + 64 / 64 - 128 / 8 - 1` | 0 | 흙 |
| `19283746 / 19283746 - 1 + 1000 / 100 - 9` | 1 | 다이아몬드 |
| `8 - 9 + 7 + 32 * 2 - 64 / 2 - 38` | 0 | 흙 |

```python
result = 10000 / 10000 + 64.64 + 64.64 - 72 - 57.28
if result > 0.9 and result < 1.1:
    blocks.place(DIAMOND_BLOCK, pos(1, 0, 0))
else:
    blocks.place(DIRT, pos(1, 0, 0))
```

> 💡 실수 계산은 오차가 생길 수 있습니다. `결과 > 0.9 and 결과 < 1.1`처럼 **범위로 비교**하면 안전합니다.

## 활동 4 — 봄이 찾아왔어요

작은따옴표로 감싸인 코드를 정리하고, 조건문과 반복문의 오류를 고치는 활동입니다.

```python
for index in range(4):
    for index2 in range(8):
        if agent.inspect(AgentInspection.BLOCK, DOWN) == GRASS:
            agent.place(DOWN)
        agent.move(FORWARD, 1)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 1)
    agent.turn(RIGHT_TURN)
    for index3 in range(8):
        if agent.inspect(AgentInspection.BLOCK, DOWN) == GRASS:
            agent.place(DOWN)
        agent.move(FORWARD, 1)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 1)
    agent.turn(LEFT_TURN)
```

수정한 부분은 세 가지입니다.

1. 각 줄 앞뒤의 **작은따옴표 제거**
2. 두 번째 줄의 `if True:`를 **잔디 검사 조건**으로 변경
3. 바깥 반복 횟수를 **줄 수에 맞게** 조정 (한 회차가 두 줄을 처리하므로 4줄이면 2회)

> 💡 잔디 위에만 꽃을 심어야 하므로 `inspect(DOWN) == GRASS`가 반드시 필요합니다. 이 조건이 없으면 돌이나 물 위에도 꽃을 심으려다 실패합니다.

## 활동 5 — 한 줄씩 이동하기

이번에는 **회전하지 않고 옆으로** 이동합니다.

```python
for i in range(9):
    agent.move(RIGHT, 1)
```

`agent.move(RIGHT, 1)`은 방향을 돌리지 않고 오른쪽으로 한 칸 갑니다. 회전(`turn`)과 이동(`move`)을 구분하는 것이 포인트입니다.

| 명령어 | 결과 |
|---|---|
| `agent.turn(RIGHT_TURN)` | 제자리에서 오른쪽으로 90도 회전 |
| `agent.move(RIGHT, 1)` | 보는 방향은 그대로, 오른쪽으로 한 칸 이동 |

## 활동 6 — 땅속 깊은 곳의 광물 채굴하기

뒤쪽의 다이아몬드 광석을 캐서 수집 구역으로 옮기는 활동입니다.

```python
# 1. 뒤쪽 다이아몬드 캐기
agent.destroy(BACK)
agent.collect_all()

# 2. 수집 구역으로 이동해 내려놓기
agent.move(FORWARD, 5)
agent.drop_all(DOWN)

# 3. 원래 위치로 돌아오기
agent.move(BACK, 5)
```

그다음 새로 나타나는 **에메랄드 광석**에 같은 작업을 반복합니다. 같은 동작이 반복되므로 **함수**로 묶으면 깔끔합니다.

```python
def mine_and_deliver():
    agent.destroy(BACK)
    agent.collect_all()
    agent.move(FORWARD, 5)
    agent.drop_all(DOWN)
    agent.move(BACK, 5)
```

## 활동 7 — 호박일까, 수박일까?

수박만 부수고 호박은 남기는 활동입니다.

```python
while not blocks.test_for_block(GOLD_BLOCK, pos(0, 0, 1)):
    if agent.inspect(AgentInspection.BLOCK, FORWARD) == MELON_BLOCK:
        agent.destroy(FORWARD)
        agent.collect_all()
    agent.move(FORWARD, 1)
```

| 블록 | 행동 |
|---|---|
| 수박(`MELON_BLOCK`) | 부수고 수집 |
| 호박(`PUMPKIN`) | 그대로 두고 지나감 |

`if` 조건이 참일 때만 부수므로, 호박은 자연스럽게 남습니다.

## 활동 8 — 다이아몬드 찾기

지나가면서 **다이아몬드 개수를 세고**, 도착하면 그 개수만큼 블록을 설치합니다.

```python
diamond = 0

for index in range(11):
    agent.move(FORWARD, 1)
    if agent.inspect(AgentInspection.BLOCK, DOWN) == DIAMOND_BLOCK:
        diamond += 1

for index2 in range(diamond):
    agent.place(FORWARD)
    loops.pause(500)
```

| 부분 | 역할 |
|---|---|
| `diamond = 0` | 개수 세기 시작 |
| `if ... == DIAMOND_BLOCK` | 밟고 지나간 다이아몬드 확인 |
| `diamond += 1` | 개수 증가 |
| `range(diamond)` | 센 개수만큼 설치 |

피스톤이 설치된 블록을 자동으로 위로 쌓아 줍니다.

> 💡 **개수를 세는 패턴**은 아주 자주 씁니다. "0으로 시작 → 조건에 맞으면 1 증가 → 그 값만큼 반복"을 기억하세요.

## 활동 9 — 에이전트의 미로 탈출

색깔 블록을 **방향 버튼**으로 사용해 미로를 통과합니다.

```python
def move_agent():
    if blocks.test_for_block(LIGHT_BLUE_CONCRETE, pos(0, -1, 0)):
        agent.move(FORWARD, 1)
    elif blocks.test_for_block(YELLOW_CONCRETE, pos(0, -1, 0)):
        agent.move(LEFT, 1)
    elif blocks.test_for_block(RED_CONCRETE, pos(0, -1, 0)):
        agent.move(RIGHT, 1)

while True:
    move_agent()
    loops.pause(100)
```

| 색깔 블록 | 이동 |
|---|---|
| 하늘색 | 앞으로 |
| 노란색 | 왼쪽 |
| 빨간색 | 오른쪽 |

플레이어가 블록 위를 걸어 다니며 에이전트를 조종합니다. `loops.pause(100)`을 넣으면 너무 빠르게 움직이는 것을 막을 수 있습니다.

> ⚠️ **색깔과 방향은 월드 안내판을 따르세요.** 활동마다 색이 다를 수 있습니다. 구조는 "발밑 블록 검사 → 해당 방향 이동" 하나입니다.

## 활동 10 — 리스트를 정리해 볼까요?

리스트를 정렬·뒤집기·제거해서 **에이전트와 플레이어가 서야 할 블록**을 찾는 퍼즐입니다.

```python
block_list = ["DIAMOND", "ICE", "EMERALD", "STONE", "WOOD", "GOLD", "QUARTZ"]
```

### 1단계 — 정렬하고 두 번째

```python
block_list.sort()
player.say(block_list[1])
```

정렬 결과: `["DIAMOND", "EMERALD", "GOLD", "ICE", "QUARTZ", "STONE", "WOOD"]`
두 번째(인덱스 1)는 **EMERALD**입니다. 에이전트를 에메랄드 블록 위에 세웁니다.

### 2단계 — 뒤집고 네 번째 제거

```python
block_list.reverse()
block_list.pop(3)
```

뒤집은 결과: `["WOOD", "STONE", "QUARTZ", "ICE", "GOLD", "EMERALD", "DIAMOND"]`
네 번째(인덱스 3)는 **ICE**이므로 제거합니다.

```text
["WOOD", "STONE", "QUARTZ", "GOLD", "EMERALD", "DIAMOND"]
```

### 3단계 — 여섯 번째 블록

여섯 번째(인덱스 5)는 **DIAMOND**입니다. 플레이어가 다이아몬드 블록 위에 서면 됩니다.

| 단계 | 연산 | 결과 |
|---|---|---|
| 1 | `sort()` | 두 번째 = EMERALD |
| 2 | `reverse()`, `pop(3)` | 네 번째 = ICE 제거 |
| 3 | 목록 확인 | 여섯 번째 = DIAMOND |

> ⚠️ 이 퍼즐은 **연산 순서**가 생명입니다. `sort()`를 먼저 하고, 그다음 `reverse()`를 해야 합니다. 순서를 바꾸면 완전히 다른 답이 나옵니다.

## 10편 전체 정리

| 편 | 주제 | 핵심 문법 |
|---|---|---|
| 1 | 첫 명령어 | `player.say()`, 그룹.이름() |
| 2 | 블록과 좌표 | `blocks.place()`, `pos()`, X·Y·Z |
| 3 | 변수와 계산 | `=`, `+=`, `-=`, `world()` |
| 4 | 리스트 | 인덱스 0, `append`, `pop`, `sort`, `reverse` |
| 5 | for 반복문 | `range()`, 들여쓰기, 중첩 반복 |
| 6 | 조건문 | `if`/`elif`/`else`, `==`, `not`, `and` |
| 7 | while 반복문 | 조건 반복, 무한 루프 탈출 |
| 8 | 함수 | `def`, 호출, `set_slot()` |
| 9 | 게임 | `while True`, `global`, `test_for_block` |
| 10 | 종합 | 모든 문법의 조합 |

## 10편을 마치며

이 시리즈에서 여러분은 **마인크래프트라는 놀이터에서 진짜 파이썬 문법**을 배웠습니다. 변수, 리스트, 조건문, 반복문, 함수는 마인크래프트를 떠나서도 똑같이 쓰입니다. 게임을 만들든, 데이터를 분석하든, 웹 서비스를 만들든 뼈대는 같습니다.

다음으로 해 볼 만한 것들을 추천합니다.

1. **자유 건축** — 8편의 함수와 2편의 좌표로 집을 자동으로 짓는 코드
2. **미니 게임 2탄** — 9편의 게임을 변형해 새로운 규칙 만들기
3. **일상 자동화** — 파이썬으로 파일 정리, 엑셀 처리 (블로그의 다른 파이썬 시리즈)
4. **마인크래프트 에듀케이션 공식 튜토리얼** — 더 많은 월드와 API 도전 ([Python 101 자료](https://education.minecraft.net/en-us/resources/computer-science/python-101))

10편을 끝까지 따라오신 여러분, 정말 수고하셨습니다. 이제 여러분은 **코드로 세상을 바꾸는 사람**입니다. 🧱

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 9편 게임 만들기](/python/mc-python-09-while-true-agent-invader/) · **10편 · 종합 프로젝트** · [시리즈 전체 보기](/categories/#python)

오늘도 즐거운 코딩 하세요! 😊
