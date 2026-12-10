---
layout: single
title: "[파이썬 #09] 마인크래프트 에듀케이션 — while True 게임, 에이전트 인베이더 만들기"
classes: wide
toc: true
categories: [Python]
tags: [마인크래프트, 코딩 교육, 게임 개발, 파이썬]
excerpt: "게임 루프 while True로 계속 도는 프로그램을 만듭니다. 색깔 블록으로 에이전트를 조종하고, 폭죽 로켓으로 금 블록을 맞히고, 점수와 승리 화면까지 붙여 하나의 게임으로 완성합니다."
---

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 8편 함수](/python/mc-python-08-functions-reuse/) · **9편 · 게임 만들기** · [시리즈 전체 보기](/categories/#python) · [10편 종합 프로젝트 →](/python/mc-python-10-final-project-review/)

> ⚠️ **NOT AN OFFICIAL MINECRAFT EDUCATION PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**  
> 이 글은 마인크래프트 에듀케이션 공식 **Python 101** 수업을 직접 진행하며 정리한 개인 학습 기록입니다. Microsoft·Mojang과 제휴·후원·승인 관계가 없습니다.  
> 화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용 · 삽화: 직접 제작(AI 생성)  
> 발행인: 강인구 · 문의: edu.kig2929kig@gmail.com

지금까지 만든 프로그램은 한 번 실행하면 끝났습니다. 하지만 게임은 다릅니다. **플레이어가 조작하는 동안 계속 돌아가야** 합니다.

이번 편에서는 `while True:`로 **게임 루프**를 만들고, 지금까지 배운 변수·조건문·반복문·함수를 모두 모아 **에이전트 인베이더**라는 슈팅 게임을 완성합니다.

![별이 빛나는 하늘의 금 블록을 향해 폭죽을 쏘는 에이전트](/assets/images/mc-python/lesson-09.png)

*9편의 무대: 하늘에 떠 있는 금 블록을 폭죽 로켓으로 맞히는 게임. (삽화: 직접 제작(AI 생성))*

## 1. while True — 일부러 무한 반복하기

```python
while True:
    player.say("게임 실행 중")
```

`True`는 항상 참입니다. 그래서 이 반복문은 **스스로 끝나지 않습니다.** 게임에서는 이게 정상입니다. 플레이어가 그만두고 싶을 때까지 계속 돌아야 하니까요.

> ⚠️ **7편에서는 무한 반복이 실수였는데, 9편에서는 설계입니다.** 대신 `while True` 안에는 반드시 **상태를 바꾸는 코드**(이동, 점수 증가, 대기)가 있어야 합니다. 아무것도 하지 않는 `while True: pass`는 게임을 멈춥니다.

### 게임 루프의 구조

```python
while True:
    check_input()     # 입력 확인
    update()          # 상태 갱신
    draw()            # 화면 표시
```

마인크래프트에서는 "화면 표시" 대신 **월드의 블록과 채팅**이 화면 역할을 합니다.

## 2. 활동 1 — 게임 조작 시스템 만들기

![MakeCode 파이썬 에디터 실제 화면](/assets/images/mc-python/editor-09.png)

*9편 튜토리얼 화면. `while True:` 안에서 `move_agent()` 함수를 계속 호출해, 플레이어가 밟은 버튼에 따라 에이전트가 좌우로 움직이는 게임 컨트롤러를 만듭니다. (화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용)*

게임 컨트롤러에는 두 개의 버튼이 있습니다.

- **파란색 버튼** → 에이전트 왼쪽 이동
- **빨간색 버튼** → 에이전트 오른쪽 이동

플레이어가 색깔 블록 위에 서면, 에이전트가 그 방향으로 움직입니다.

```python
def move_agent():
    if blocks.test_for_block(LIGHT_BLUE_CONCRETE, pos(0, -1, 0)):
        agent.move(LEFT, 1)
    elif blocks.test_for_block(RED_CONCRETE, pos(0, -1, 0)):
        agent.move(RIGHT, 1)

while True:
    move_agent()
```

| 명령어 | 의미 |
|---|---|
| `blocks.test_for_block(블록, 위치)` | 그 위치에 해당 블록이 있으면 `True` |
| `pos(0, -1, 0)` | 플레이어 **발밑** 한 칸 |

> 💡 `pos(0, -1, 0)`이 중요합니다. 플레이어는 블록 **위에** 서 있으므로, 밟고 있는 블록은 한 칸 아래입니다. `pos(0, 0, 0)`을 쓰면 발이 있는 공간을 검사해 항상 `False`가 됩니다.

> ⚠️ **월드의 템플릿 주석이 방향을 다르게 지정할 수도 있습니다.** 활동 설명은 파란색=왼쪽, 빨간색=오른쪽이지만, 템플릿에 반대 방향으로 적혀 있다면 그 월드의 안내를 따르세요. 중요한 것은 "색을 확인하고 방향을 정한다"는 구조입니다.

## 3. 활동 2 — 눈부신 조명 만들기

두 번째 활동은 에이전트가 **통로를 따라 이동하며 레드스톤 조명을 설치**하는 것입니다.

```python
while not blocks.test_for_block(GOLD_BLOCK, pos(0, 0, 5)):
    agent.move(FORWARD, 1)
    agent.place(DOWN)
```

- `while not ...` : "금 블록이 앞에 보이지 않는 동안" 계속합니다.
- `agent.place(DOWN)` : 아래쪽에 조명을 설치합니다.

에이전트 인벤토리에 필요한 블록이 이미 들어 있으니 따로 지급할 필요는 없습니다. 다만 **어떤 블록을 놓을지는 인벤토리 슬롯**에 달려 있으니, 필요하면 `agent.set_slot(1)`로 슬롯을 선택하세요.

> 💡 `test_for_block`의 위치는 월드마다 다릅니다. "에이전트 기준 앞쪽 5칸"이 아니라 "플레이어 기준"일 수도 있습니다. 실행해 보고 조건이 맞지 않으면 숫자를 조정하세요.

## 4. 활동 3 — 다이아몬드일까, 흙일까?

세 번째 활동은 **계산 결과에 따라 블록을 고르는** 것입니다.

- 계산 결과가 **1**이면 **다이아몬드 블록**
- 계산 결과가 **0**이면 **흙 블록**

```python
result = 10000 / 10000 + 64.64 + 64.64 - 72 - 57.28

if result == 1:
    blocks.place(DIAMOND_BLOCK, pos(1, 0, 0))
else:
    blocks.place(DIRT, pos(1, 0, 0))
```

이 활동의 함정은 **부동소수점**입니다. 컴퓨터는 소수를 정확히 저장하지 못해서 `1.0`이 아니라 `0.9999999999`가 나올 수 있습니다. 그래서 실수 비교는 이렇게 하는 편이 안전합니다.

```python
if result > 0.9 and result < 1.1:
    blocks.place(DIAMOND_BLOCK, pos(1, 0, 0))
else:
    blocks.place(DIRT, pos(1, 0, 0))
```

| 계산식 | 결과 | 놓을 블록 |
|---|---|---|
| `10000 / 10000 + 64.64 + 64.64 - 72 - 57.28` | 1 | 다이아몬드 |
| `64 / 4 + 64 / 64 - 128 / 8 - 1` | 0 | 흙 |
| `19283746 / 19283746 - 1 + 1000 / 100 - 9` | 1 | 다이아몬드 |
| `8 - 9 + 7 + 32 * 2 - 64 / 2 - 38` | 0 | 흙 |

> 💡 나눗셈이 많으면 결과가 `1.0`, `0.0`처럼 소수로 나옵니다. `1`과 똑같지 않을 수 있으니, 위처럼 **범위로 비교**하면 안전합니다.

## 5. 종합 프로젝트 — 에이전트 인베이더

이제 게임을 완성합니다. 세 가지 시스템을 만듭니다.

1. **조작 시스템** — 색깔 블록으로 에이전트 이동
2. **발사 시스템** — 폭죽 로켓으로 금 블록 공격
3. **점수 시스템** — 명중할 때마다 점수 1 증가, 15점이면 승리

### 전체 코드

```python
score = 0

def move_agent():
    # 플레이어가 밟은 색깔 블록에 따라 에이전트를 좌우로 이동
    if blocks.test_for_block(LIGHT_BLUE_CONCRETE, pos(0, -1, 0)):
        agent.move(LEFT, 1)
    elif blocks.test_for_block(RED_CONCRETE, pos(0, -1, 0)):
        agent.move(RIGHT, 1)

def shoot():
    global score
    # 위로 2칸에 금 블록이 있으면 폭죽 발사
    if blocks.test_for_block(GOLD_BLOCK, positions.add(agent.get_position(), pos(0, 2, 0))):
        mobs.spawn(FIREWORKS_ROCKET, agent.get_position())
        loops.pause(100)
        blocks.place(AIR, positions.add(agent.get_position(), pos(0, 2, 0)))
        score += 1
    # 위로 3칸에 금 블록이 있으면 한 번 더
    elif blocks.test_for_block(GOLD_BLOCK, positions.add(agent.get_position(), pos(0, 3, 0))):
        mobs.spawn(FIREWORKS_ROCKET, agent.get_position())
        loops.pause(100)
        blocks.place(AIR, positions.add(agent.get_position(), pos(0, 3, 0)))
        score += 1

gameplay.title(mobs.target(NEAREST_PLAYER), "에이전트 인베이더", "금 블록을 모두 맞혀라!")

while score <= 15:
    move_agent()
    shoot()

gameplay.title(mobs.target(NEAREST_PLAYER), "축하합니다!", "승리했습니다!")
mobs.spawn(LIGHTNING_BOLT, agent.get_position())
```

### 코드 읽기

| 부분 | 역할 |
|---|---|
| `score = 0` | 점수 변수 초기화 |
| `global score` | 함수 안에서 바깥의 `score`를 수정하겠다는 선언 |
| `positions.add(위치, pos(0, 2, 0))` | "에이전트 위치에서 위로 2칸" 계산 |
| `blocks.place(AIR, ...)` | 맞힌 금 블록을 공기로 바꿔 제거 |
| `while score <= 15` | 15점 이하일 때만 반복 |
| `mobs.spawn(LIGHTNING_BOLT, ...)` | 마지막 축하 번개 |

> ⚠️ **`global score`를 빼먹으면 점수가 올라가지 않습니다.** 함수 안에서 `score += 1`을 하면 파이썬은 "함수 안의 새 지역 변수"로 생각하기 때문입니다. 함수 밖의 변수를 고칠 때는 `global`을 꼭 씁니다.

### 게임이 안 끝난다면

`while score <= 15`는 점수가 16이 되는 순간 끝납니다. 그런데 점수가 영원히 오르지 않으면 게임도 끝나지 않습니다. 이럴 때는 **안전 장치**를 넣으세요.

```python
while score <= 15:
    move_agent()
    shoot()
    if score > 15:
        break
```

## 6. 게임을 다듬는 아이디어

| 아이디어 | 방법 |
|---|---|
| 난이도 올리기 | 금 블록 줄 늘리기, 발사 대기 줄이기 |
| 시간 제한 | `loops.pause()`로 텀을 두고 점수 초기화 |
| 효과음 | `player.execute("/playsound")` |
| 점수 표시 | `gameplay.title()`로 현재 점수 출력 |
| 두 명이서 | 플레이어별 컨트롤러 블록 분리 |

## 7. 자주 하는 실수와 해결법

| 증상 | 원인 | 해결 |
|---|---|---|
| 게임이 시작하자마자 끝남 | `score` 초기값이 16 이상 | `score = 0` 확인 |
| 점수가 안 올라감 | `global score` 누락 | 함수 안에 선언 |
| 블록이 안 맞음 | 위치 계산 오류 | `pos(0, 2, 0)` 값 조정 |
| 조작이 안 됨 | 발밑이 아니라 발 위치 검사 | `pos(0, -1, 0)` |
| 폭죽이 안 보임 | 스폰 위치가 에이전트 내부 | 위쪽 좌표로 조정 |
| 게임이 멈춤 | `while True` 안에 대기만 있음 | 상태를 바꾸는 코드 추가 |
| 승리 화면이 안 나옴 | 조건이 영원히 참 | 점수 상한 확인 |

## 8. 오늘의 월드 열기

이 편의 활동은 마이크로소프트가 무료로 배포하는 공식 **Python 101** 월드 **Lesson 9**에서 진행합니다. 월드 파일을 따로 내려받지 않고, 마인크래프트 에듀케이션 안의 라이브러리에서 바로 열면 됩니다.

1. 마인크래프트 에듀케이션을 실행하고 로그인합니다.
2. **Library(라이브러리)** → **Computer Science** → **Python 101** → **Lesson 9** 월드를 선택합니다.
3. 월드가 열리면 이 글을 옆에 두고 순서대로 따라옵니다.

👉 [공식 Python 101 자료 안내 — education.minecraft.net](https://education.minecraft.net/en-us/resources/computer-science/python-101)

> ⚠️ Python 101 월드는 **마인크래프트 에듀케이션 에디션**에서만 열립니다. 일반 마인크래프트(자바/베드락)에서는 열리지 않습니다.

## 9. 정리

- `while True:`는 **게임 루프**입니다. 스스로 끝나지 않습니다.
- `blocks.test_for_block()`으로 특정 위치의 블록을 확인합니다.
- 함수 안에서 바깥 변수를 바꿀 때는 **`global`** 을 씁니다.
- `positions.add()`로 **상대 위치를 계산**할 수 있습니다.

다음 편은 마지막입니다. 10개의 미니 프로젝트로 지금까지 배운 모든 문법을 점검합니다. 문법 기호 채우기, 조명 설치, 계산 퀴즈, 꽃밭 만들기, 광물 채굴, 다이아몬드 개수 세기, 미로 탈출까지 — 스스로 풀어 보며 실력을 확인해 보세요.

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 8편 함수](/python/mc-python-08-functions-reuse/) · **9편 · 게임 만들기** · [시리즈 전체 보기](/categories/#python) · [10편 종합 프로젝트 →](/python/mc-python-10-final-project-review/)

오늘도 즐거운 코딩 하세요! 😊
