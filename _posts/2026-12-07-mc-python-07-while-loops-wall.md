---
layout: single
title: "[파이썬 #07] 마인크래프트 에듀케이션 — while 반복문, 벽과 방화벽을 이어서 쌓기"
classes: wide
toc: true
categories: [Python]
tags: [마인크래프트, 코딩 교육, 파이썬]
excerpt: "정해진 횟수가 아니라 조건이 만족하는 동안 계속 도는 while 반복문을 배웁니다. 레드스톤 경로를 따라 벽을 쌓고, 지형이 높아지면 스스로 올라가 방화벽을 잇고, 안쪽 모서리까지 처리해 집의 기초를 만드는 활동 3개를 다룹니다."
---

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 6편 조건문](/python/mc-python-06-if-elif-else-detect/) · **7편 · while 반복문** · [시리즈 전체 보기](/categories/#python) · [8편 함수 →](/python/mc-python-08-functions-reuse/)

> ⚠️ **NOT AN OFFICIAL MINECRAFT EDUCATION PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**  
> 이 글은 마인크래프트 에듀케이션 공식 **Python 101** 수업을 직접 진행하며 정리한 개인 학습 기록입니다. Microsoft·Mojang과 제휴·후원·승인 관계가 없습니다.  
> 화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용 · 삽화: 직접 제작(AI 생성)  
> 발행인: 강인구 · 문의: edu.kig2929kig@gmail.com

5편의 for 반복문은 **몇 번 반복할지 미리 아는** 경우에 씁니다. 그런데 실제 세상에서는 "길이 어디서 끝날지" 모르는 일이 더 많습니다. 레드스톤 가루가 어디까지 이어지는지, 지형이 언제 높아지는지 미리 알 수 없죠.

이때 쓰는 것이 **while 반복문**입니다. "**조건이 참인 동안 계속**" 반복합니다.

![레드스톤 길을 따라 벽을 쌓는 에이전트와 반복 화살표](/assets/images/mc-python/lesson-07.png)

*7편의 무대: 끝이 보이지 않는 레드스톤 경로를 따라가며 벽을 쌓습니다. (삽화: 직접 제작(AI 생성))*

## 1. while의 기본형

```python
while 조건:
    반복할 코드
```

for와 똑같이 **콜론**과 **들여쓰기**가 필요합니다. 차이는 반복 횟수를 세는 대신 **조건을 계속 확인**한다는 점입니다.

```python
count = 0
while count < 3:
    player.say(count)
    count += 1
```

실행 순서를 따라가 봅시다.

| 회차 | `count` | 조건 `count < 3` | 출력 |
|---|---|---|---|
| 1 | 0 | 참 | 0 |
| 2 | 1 | 참 | 1 |
| 3 | 2 | 참 | 2 |
| 4 | 3 | 거짓 | 반복 종료 |

> ⚠️ **`count += 1`을 빼먹으면 무한 반복**입니다. 조건이 영원히 참이기 때문입니다. while을 쓸 때는 "조건을 언젠가 거짓으로 만들 장치"가 반드시 있어야 합니다.

## 2. for vs while

| 상황 | for | while |
|---|---|---|
| 10번 반복 | ✅ `for i in range(10)` |
| 리스트 전체 | ✅ `for x in list` |
| 길이 끝날 때까지 | | ✅ `while 블록이 있다` |
| 특정 값이 나올 때까지 | | ✅ `while not 도착` |

**"횟수를 아는가?"** 로 고르면 쉽습니다. 횟수를 알면 for, 모르면 while입니다.

## 3. 활동 1 — 물을 막는 벽 만들기

![MakeCode 파이썬 에디터 실제 화면](/assets/images/mc-python/editor-07.png)

*7편 튜토리얼 화면. `while` 반복문 안에서 오른쪽에 블록을 놓고 위·아래로 움직이며 벽을 쌓고, 앞으로 한 칸씩 이동하는 코드입니다. (화면 출처: Minecraft Education 공식 Python 101 튜토리얼(Microsoft), 교육 목적 인용)*

첫 활동은 **에이전트 앞에 레드스톤 가루가 있는 동안** 앞으로 이동하며, 오른쪽에 **높이 2블록짜리 벽**을 쌓는 것입니다.

```python
while agent.detect(AgentDetection.BLOCK, FORWARD):
    agent.place(RIGHT)      # 오른쪽에 블록
    agent.move(UP, 1)       # 한 칸 올라가
    agent.place(RIGHT)      # 한 칸 더
    agent.move(DOWN, 1)     # 다시 내려와
    agent.move(FORWARD, 1)  # 앞으로 한 칸
```

동작을 그림으로 보면 이렇습니다.

```text
위   □ ← 두 번째 블록
아래 □ ← 첫 번째 블록
     에이전트 → 앞으로
```

에이전트가 한 칸 갈 때마다 벽이 두 칸씩 높아집니다. 결과적으로 **물을 막는 2블록 높이의 벽**이 완성됩니다.

> 💡 에이전트 인벤토리에 필요한 블록이 이미 들어 있습니다. 블록을 따로 지급하지 않아도 됩니다.

## 4. 활동 2 — 방화벽 만들기

두 번째 활동은 조건이 두 개입니다. **레드스톤 경로를 따라가면서**, **지형이 높아지면 스스로 올라가** 왼쪽에 높이 1블록의 방화벽을 잇는 것입니다.

```python
while agent.inspect(AgentInspection.BLOCK, FORWARD) == REDSTONE_WIRE:
    while agent.detect(AgentDetection.BLOCK, FORWARD):
        agent.place(LEFT)
        agent.move(UP, 1)
        agent.place(LEFT)
        agent.move(FORWARD, 1)
    agent.place(LEFT)
    agent.move(FORWARD, 1)
```

바깥 while은 "경로가 끝날 때까지", 안쪽 while은 "앞이 막혔을 때 위로 올라가면서" 처리합니다.

핵심 아이디어는 이렇습니다.

1. 앞으로 갈 수 있으면 → 왼쪽에 블록 놓고 한 칸 전진
2. 앞이 막히면(지형이 높아지면) → 위로 올라가서 블록을 놓고 전진
3. 경로가 끝나면 → 반복 종료

> ⚠️ **레드스톤 가루를 어떤 명령어로 감지하는지는 월드 구성에 따라 다를 수 있습니다.** 템플릿이 `detect(AgentDetection.BLOCK, FORWARD)`를 쓰라고 하면 그대로 쓰고, 가루가 감지되지 않으면 `inspect`로 블록 종류를 비교해 보세요. 두 방법 모두 "앞에 무엇이 있는지 확인한다"는 점은 같습니다.

## 5. 활동 3 — 주택 재건하기

세 번째 활동은 **집의 기초(윤곽선)** 를 만드는 것입니다. 이번에는 모서리 처리가 관건입니다.

- **바깥쪽 모서리**: 에이전트가 방향을 돌면 자연스럽게 처리됩니다.
- **안쪽 모서리**: 윤곽선보다 한 칸 더 들어가서 블록을 놓고, 다시 뒤로 빠져나와야 합니다.

```python
while agent.detect(AgentDetection.BLOCK, FORWARD):
    agent.place(LEFT)
    agent.move(FORWARD, 1)

    while agent.detect(AgentDetection.BLOCK, FORWARD):
        agent.turn(LEFT_TURN)
        agent.move(FORWARD, 1)

    while agent.detect(AgentDetection.BLOCK, FORWARD):
        agent.place(LEFT)
        agent.move(FORWARD, 1)
        agent.place(LEFT)
        agent.move(BACK, 1)
        agent.turn(RIGHT_TURN)
```

파트 2에서는 세 번째 while을 추가해 **안쪽 모서리**를 처리합니다. 안쪽 모서리에서는 이렇게 움직입니다.

```text
1. 왼쪽에 블록 놓기
2. 앞으로 한 칸
3. 왼쪽에 블록 한 번 더
4. 뒤로 한 칸 (빠져나오기)
5. 오른쪽으로 회전
```

> 💡 **정답은 하나가 아닙니다.** 집의 크기와 모양에 따라 while의 개수와 순서가 달라집니다. 중요한 것은 "**막히면 돌고, 뚫리면 간다**"는 규칙을 while과 if로 표현하는 것입니다.

## 6. 무한 반복에서 빠져나오는 법

while을 쓰다 보면 코드가 멈추지 않는 경우가 있습니다. 당황하지 말고 **코드 빌더의 정지(■) 버튼**을 누르세요.

무한 반복을 예방하는 방법은 세 가지입니다.

```python
# 1. 조건을 거짓으로 만드는 코드 넣기
count = 0
while count < 100:
    count += 1

# 2. 안전 장치(break) 넣기
while True:
    agent.move(FORWARD, 1)
    if agent.detect(AgentDetection.BLOCK, FORWARD):
        break

# 3. 반복 횟수 상한 두기
for i in range(1000):
    if not agent.detect(AgentDetection.BLOCK, FORWARD):
        break
```

9편에서 배우는 `while True:`는 **일부러 무한 반복**시키는 것입니다. 게임처럼 계속 돌아야 하는 프로그램에서 씁니다.

## 7. while로 만드는 패턴

| 패턴 | 코드 |
|---|---|
| 앞이 뚫린 동안 전진 | `while not agent.detect(BLOCK, FORWARD): move` |
| 아이템이 있는 동안 수집 | `while agent.detect(BLOCK, DOWN): collect` |
| 목표에 도착할 때까지 | `while not test_for_block(GOLD_BLOCK, pos): move` |
| 게임 루프 | `while True: ...` |

## 8. 자주 하는 실수와 해결법

| 증상 | 원인 | 해결 |
|---|---|---|
| 코드가 멈추지 않음 | 조건이 항상 참 | 정지 버튼 → 조건 점검 |
| 한 칸만 가고 멈춤 | 조건이 처음부터 거짓 | detect 방향/블록 확인 |
| 벽이 한 칸씩 어긋남 | 이동과 설치 순서 | "놓고 → 이동" 순서 통일 |
| 지형에서 막힘 | 위로 오르는 처리 없음 | 안쪽 while로 UP 처리 |
| 모서리가 비어 있음 | 회전 후 전진 누락 | 회전 뒤 이동 추가 |
| `SyntaxError` | 콜론 누락 | `while 조건:` |
| 반복이 너무 느림 | `pause` 과다 | 필요한 곳에만 |

## 9. 오늘의 월드 열기

이 편의 활동은 마이크로소프트가 무료로 배포하는 공식 **Python 101** 월드 **Lesson 7**에서 진행합니다. 월드 파일을 따로 내려받지 않고, 마인크래프트 에듀케이션 안의 라이브러리에서 바로 열면 됩니다.

1. 마인크래프트 에듀케이션을 실행하고 로그인합니다.
2. **Library(라이브러리)** → **Computer Science** → **Python 101** → **Lesson 7** 월드를 선택합니다.
3. 월드가 열리면 이 글을 옆에 두고 순서대로 따라옵니다.

👉 [공식 Python 101 자료 안내 — education.minecraft.net](https://education.minecraft.net/en-us/resources/computer-science/python-101)

> ⚠️ Python 101 월드는 **마인크래프트 에듀케이션 에디션**에서만 열립니다. 일반 마인크래프트(자바/베드락)에서는 열리지 않습니다.

## 10. 정리

- `while`은 **조건이 참인 동안** 계속 반복합니다.
- 조건을 거짓으로 만들 장치가 없으면 **무한 반복**입니다.
- 중첩 while로 "경로 따라가기 + 지형 오르기"처럼 **두 가지 규칙**을 동시에 처리할 수 있습니다.
- 모서리 처리처럼 예외 상황은 **if로 분기**합니다.

다음 편에서는 **함수**를 배웁니다. 같은 코드를 여러 번 복사하는 대신, 이름을 붙여 한 번만 정의하고 필요할 때 호출합니다. 묘목을 심고 비료를 주는 작업을 함수로 만들면, 코드가 얼마나 짧아지는지 직접 확인하게 됩니다.

> 🧱 **마인크래프트 에듀케이션 파이썬 (전 10편)**
> [← 6편 조건문](/python/mc-python-06-if-elif-else-detect/) · **7편 · while 반복문** · [시리즈 전체 보기](/categories/#python) · [8편 함수 →](/python/mc-python-08-functions-reuse/)

오늘도 즐거운 코딩 하세요! 😊
