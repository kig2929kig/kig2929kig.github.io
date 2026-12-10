---
layout: single
title: "[루안티 파이썬 #03] 좌표와 if 조건문으로 함정·보물 발판 만들기"
classes: wide
toc: true
categories: [Python]
tags: [파이썬, 파이썬 문법, 게임 개발, 코딩 교육]
date: 2026-12-09 16:52:00 +0900
last_modified_at: 2026-12-09 16:52:00 +0900
lastmod: 2026-12-09 16:52:00 +0900
excerpt: "내 발밑 블록의 이름을 읽어 if/elif/else로 갈림길을 만듭니다. 밟으면 하늘로 튀는 트램펄린, 출발점으로 돌아가는 워프, 발이 빠지는 함정 발판 3종과 원클릭 실험장·실시간 감시 루프를 그대로 실행할 수 있는 코드로 담았습니다."
---

> 🧱 **루안티(Luanti)로 배우는 파이썬**
> [1편 · 설치와 첫 코드](/python/luanti-python-01-getting-started/) · [2편 · 변수와 자료형](/python/luanti-python-02-variables-chat/) · **3편 · 좌표와 if 조건문** · [시리즈 전체 보기](/categories/#python) · 4편 좌표·반복문으로 3D 집 짓기 (예고)

안녕하세요! 지난 [2편](/python/luanti-python-02-variables-chat/)에서는 변수와 자료형으로 내 캐릭터의 **속도·중력·비행 권한**을 바꿨습니다. 몸은 마음대로 바꿀 수 있게 됐는데, 아직 한 가지가 남았습니다. **"내가 지금 어디에 있는지"** 를 코드가 모릅니다.

이번 3편의 질문은 딱 하나입니다.

> **"내 발밑에 깔린 블록이 무엇인지, 파이썬은 어떻게 알까?"**

이 질문에 답하는 순간 게임의 **규칙**을 만들 수 있습니다. 밟으면 하늘로 튀어 오르는 발판, 밟으면 발이 빠지는 함정, 밟으면 보물이 터지는 자리 — 전부 **"발밑 블록의 이름을 읽고, 그 이름에 따라 다른 일을 하는"** 프로그램입니다. 좌표 + `if` 조건문, 이 두 가지면 충분합니다.

![발밑 좌표와 if/elif/else 분기 도식](/assets/images/luanti-python/luanti-03-if-trap-diagram.png)

*오늘의 지도. 왼쪽이 "발밑 칸을 찾는 법", 오른쪽이 "찾은 이름으로 갈림길을 만드는 법"입니다.*

---

## 📌 한눈에 보기

> **한눈에 보기**
> - 내 위치는 `me.position`, 발밑 블록은 **`math.floor(y) - 1`** 칸입니다. 이 한 줄이 오늘의 뼈대입니다.
> - `lt.nodes.get()`이 돌려주는 `Node`의 **`.name`** 을 `if / elif / else`로 비교하면 발판마다 다른 일이 일어납니다.
> - **트램펄린·워프·함정** 3종을 만들고, **원클릭 실험장 세팅 + 실시간 감시 루프**까지 한 파일로 완성합니다.

| 항목 | 내용 |
| --- | --- |
| 무엇을 만드나 | 발밑 블록을 읽어 반응하는 발판 3종(트램펄린·워프·함정)과 실험장 스크립트 |
| 준비물 | 1편에서 만든 `miney-world` 폴더 (루안티 + miney 0.7.0) |
| 걸리는 시간 | 읽기 30분 + 실습 25분 |
| 쓸 명령 | `uv run miney start` → `uv run trap_lab.py` |
| 오늘의 코드 | `lt.nodes.get(Point(x, math.floor(y) - 1, z)).name` |
| 실습 환경 | miney 0.7.0 · Luanti 5.18.1 · Python 3.12 · Minetest Game |
| 끝낼 때 | `Ctrl + C` → `uv run miney stop` |

> 💡 1·2편을 건너뛰셨다면 먼저 [1편 설치](/python/luanti-python-01-getting-started/)와 [2편 변수](/python/luanti-python-02-variables-chat/)를 끝내 주세요. 이 글의 코드는 **`uv run miney start`로 게임 창이 떠 있는 상태**를 전제로 합니다.

---

## 📐 1. 좌표 세 개면 세상 어디든 가리킬 수 있습니다

마인크래프트나 루안티에서 `F5`(또는 디버그 화면)를 켜면 숫자 세 개가 보입니다. `(12.5, 11.0, -3.5)` 같은 값입니다. 이게 **3D 좌표**입니다.

```python
import miney

lt = miney.Luanti()
me = lt.players.miney

print(me.position)
```

```text
<Luanti Point(x=12.5, y=11.0, z=-3.5)>
```

`me.position`은 `miney.Point`라는 객체이고, 안에 `x`·`y`·`z` 세 값이 들어 있습니다. 점(`.`)으로 꺼내 씁니다.

```python
pos = me.position
print(pos.x, pos.y, pos.z)
```

```text
12.5 11.0 -3.5
```

| 축 | 방향 | 값이 커지면 |
| --- | --- | --- |
| `x` | 동(+) / 서(−) | 동쪽으로 이동 |
| `y` | 위(+) / 아래(−) | 하늘로 상승 |
| `z` | 남(+) / 북(−) | 남쪽으로 이동 |

> 💡 **`y`는 '발바닥'의 높이입니다.** 머리 높이가 아닙니다. 블록 위에 서 있으면 `y`는 그 블록의 **윗면** 높이가 됩니다. 예를 들어 `y=10` 블록(10층부터 11층까지 차지) 위에 서면 `y`는 `11.0`입니다. 이 사실이 다음 절의 전부입니다.

> ⚠️ **속성 이름은 `position`입니다.** 2편에서 `me = lt.players.miney`로 이름표를 붙였죠. 여기에 `me.pos`라고 쓰면 `AttributeError: 'Player' object has no attribute 'pos'`가 납니다. miney 0.7.0에는 `pos`가 없습니다. (`Point` 객체 안의 좌표는 `p.x`처럼 점으로 꺼냅니다.)

---

## 🧱 2. 내 발밑 블록은 `floor(y) - 1` 칸입니다

`y`가 발바닥 높이라면, **발밑 블록은 한 칸 아래**입니다. 그런데 `y`는 `11.0`처럼 소수입니다. 블록 칸 번호는 정수여야 하니, 소수점을 정리해야 합니다. 여기서 쓰는 것이 `math.floor()`입니다.

```python
import math

print(math.floor(11.0))    # 11
print(math.floor(11.4))    # 11
print(math.floor(11.9))    # 11
```

`math.floor()`는 **소수점 아래를 버리고 내림**합니다. 반올림이 아닙니다. 그래서 발이 조금 떠 있어도(`11.4`) 같은 칸(`11`)을 가리킵니다.

발밑 칸은 여기서 하나 더 빼면 됩니다. **`math.floor(y) - 1`**.

```python
import math

import miney
from miney import Point

lt = miney.Luanti()
me = lt.players.miney

pos = me.position                    # 내 발 위치 (실수)
print(pos.x, pos.y, pos.z)

below = Point(pos.x, math.floor(pos.y) - 1, pos.z)
node = lt.nodes.get(below)

print(node.name)                     # 'default:dirt' 같은 블록 이름
print(node.x, node.y, node.z)        # 실제로 읽어 온 칸 번호
```

`uv run under_feet.py`로 실행하면 이렇게 나옵니다.

```text
12.5 11.0 -3.5
default:dirt
12 10 -3
```

| 값 | 뜻 |
| --- | --- |
| `pos.y = 11.0` | 내 발바닥 높이 (실수) |
| `math.floor(pos.y)` | `11` — 내 몸이 서 있는 층 |
| `math.floor(pos.y) - 1` | `10` — **내가 밟고 있는 블록의 층** |

> 💡 **`x`와 `z`는 그대로 씁니다.** 블록은 가로·세로로 한 칸씩이므로, 발이 `12.5`에 있으면 그 블록은 `12`번 칸입니다. `lt.nodes.get()`은 넘겨받은 좌표를 **내부에서 `floor`로 정리**해 칸 번호로 바꿉니다. (miney 소스에서 `Node`가 좌표를 `math.floor`로 저장합니다.) 그래도 **`y`만큼은 직접 `floor`로 정리해 두는 습관**을 권합니다. 이유는 8절에서 설명합니다.

> ⚠️ **`pos.y - 1`을 그대로 쓰지 마세요.** `11.0 - 1`은 `10.0`이라 우연히 맞지만, 발이 `11.9`일 때는 `10.9`가 됩니다. 소수를 그대로 넘기면 어느 순간 **한 칸 어긋난 블록**을 읽습니다. `math.floor(pos.y) - 1`처럼 **정수부터 만들고 빼면** 언제나 같은 칸입니다.

---

## 🏷️ 3. 블록은 '이름'으로 말합니다

`lt.nodes.get()`이 돌려주는 것은 문자열이 아니라 **`Node` 객체**입니다. 이름은 `.name`에, 좌표는 `.x`·`.y`·`.z`에 들어 있습니다.

| 속성 | 값의 예 | 설명 |
| --- | --- | --- |
| `node.name` | `"default:dirt"` | 블록의 종류 (문자열) |
| `node.x` `node.y` `node.z` | `12` `10` `-3` | 실제 칸 번호 (정수) |
| `node.param1` | `0` | 밝기 등 부가 값 |
| `node.param2` | `0` | 회전 등 부가 값 |

블록 이름은 **`모드이름:블록이름`** 규칙입니다. 기본 게임(Minetest Game)의 블록은 모두 `default:`로 시작합니다.

| 블록 이름 | 게임에서 보이는 모습 | 오늘 쓰는 용도 |
| --- | --- | --- |
| `default:diamondblock` | 다이아몬드 블록 (하늘색) | 트램펄린 발판 |
| `default:goldblock` | 금 블록 (노란색) | 워프 발판 |
| `default:gravel` | 자갈 | 함정 발판 |
| `default:sand` | 모래 | 함정이 바뀌는 블록 |
| `default:stone` | 돌 | 바닥·실험장 |
| `default:ice` | 얼음 | 미끄러운 발판(변형) |
| `default:meselamp` | 빛나는 램프 | 보상 연출 |
| `air` | 공기 (빈 칸) | 블록 지우기 |

블록을 **설치**할 때는 `Node`를 만들어 `lt.nodes.set()`에 넘깁니다.

```python
from miney import Node

lt.nodes.set(Node(12, 10, -3, name="default:diamondblock"))
```

> 💡 **`lt.nodes.set()`은 `Node` 목록도 받습니다.** 블록 10개를 깔아도 호출은 한 번입니다.
>
> ```python
> lt.nodes.set([
>     Node(12, 10, -3, name="default:diamondblock"),
>     Node(13, 10, -3, name="default:goldblock"),
> ])
> ```

> ⚠️ **`air`와 `ignore`는 다릅니다.** `air`는 "비어 있는 칸", `ignore`는 "아직 읽지 못한 칸"입니다. 처음 간 곳에서 `ignore`가 나오면 그 지역이 아직 로드되지 않은 것이니, 몇 초 뒤 다시 읽으면 됩니다.

---

## 🔀 4. `if / elif / else` — 블록 이름으로 갈림길 만들기

이제 재료가 다 모였습니다. **발밑 블록의 이름**을 **조건**으로 쓰면 됩니다. `branch.py` 파일을 만들어 그대로 실행해 보세요.

```python
import math

import miney
from miney import Point

lt = miney.Luanti()
me = lt.players.miney

pos = me.position
node = lt.nodes.get(Point(pos.x, math.floor(pos.y) - 1, pos.z))

if node.name == "default:diamondblock":
    print("다이아 발판 — 트램펄린!")
elif node.name == "default:goldblock":
    print("금 발판 — 워프!")
elif node.name == "default:gravel":
    print("자갈 발판 — 함정!")
else:
    print(f"평범한 블록: {node.name}")
```

발밑이 다이아 블록이면 `다이아 발판 — 트램펄린!`, 돌이면 `평범한 블록: default:stone`이 한 줄 나옵니다.

`node.name`은 문자열이므로 **`==`로 비교**합니다. `=`(대입)가 아니라 `==`(같다)입니다. 이 실수는 오늘도 가장 많이 나옵니다.

```python
if node.name = "default:gravel":
```

```text
SyntaxError: invalid syntax
```

| 키워드 | 뜻 | 언제 쓰나 |
| --- | --- | --- |
| `if` | 만약 ~라면 | 첫 번째 조건 |
| `elif` | 그게 아니라 만약 ~라면 | 두 번째 이후 조건 (개수 제한 없음) |
| `else` | 위의 어느 것도 아니라면 | 마지막 그물 |

**위에서부터 차례로 검사하고, 처음 맞는 하나만 실행**합니다. 그래서 순서가 중요합니다. `default:gravel`을 `default:sand`보다 먼저 검사하면, 자갈은 함정으로 처리되고 뒤의 검사는 건너뜁니다.

여러 블록을 한 조건으로 묶고 싶으면 `in`이 편합니다.

```python
if node.name in ("default:gravel", "default:sand"):
    print("발이 빠지는 블록입니다")
```

| 비교 방법 | 예 | 뜻 |
| --- | --- | --- |
| 같다 | `node.name == "default:ice"` | 정확히 그 블록 |
| 여러 개 중 하나 | `node.name in ("default:ice", "default:snowblock")` | 둘 중 아무거나 |
| 이름에 포함 | `"gravel" in node.name` | 이름 일부로 찾기 (`default:gravel`에도 걸림) |
| 다르다 | `node.name != "air"` | 공기가 아닌 모든 블록 |

> 💡 조건문의 기본기는 [파이썬 문법 #03 연산자와 조건문](/python/python-grammar-03-operators-conditionals/)에 정리해 두었습니다. `elif`가 왜 `else if`가 아닌지, `in`이 리스트·문자열에서 어떻게 동작하는지 궁금하면 그 글의 6절을 보세요.

---

## 🚀 5. [실전 1] 밟으면 하늘로 — 트램펄린·워프 발판

먼저 발판을 깔아야 합니다. 손으로 설치해도 되지만, 코드로 까는 편이 정확합니다. **내가 서 있는 블록과 같은 높이**의 옆 칸에 다이아·금 블록을 놓습니다.

```python
import math

import miney
from miney import Node

lt = miney.Luanti()
me = lt.players.miney

p = me.position
y = math.floor(p.y) - 1          # 내가 서 있는 블록과 같은 높이

pads = [
    Node(p.x + 1, y, p.z, name="default:diamondblock"),
    Node(p.x + 2, y, p.z, name="default:goldblock"),
]
lt.nodes.set(pads)

print("발판을 깔았습니다:", [(n.x, n.y, n.z) for n in pads])
```

```text
발판을 깔았습니다: [(13, 10, -3), (14, 10, -3)]
```

이제 감시 루프를 만듭니다. `trampoline.py` 파일을 만드세요.

```python
import math
import time

import miney
from miney import Point

lt = miney.Luanti()
me = lt.players.miney

SPRING = 25          # 다이아 발판: 위로 25칸
COOLDOWN = 1.5       # 같은 발판이 연달아 터지지 않게 (초)
home = me.position   # 금 발판이 데려다줄 출발점

last_fire = 0.0

print("발판 감시를 시작합니다. 끝내려면 Ctrl+C.")
try:
    while True:
        p = me.position
        under = lt.nodes.get(Point(p.x, math.floor(p.y) - 1, p.z))
        now = time.time()

        if under.name == "default:diamondblock" and now - last_fire > COOLDOWN:
            last_fire = now
            me.position = Point(p.x, p.y + SPRING, p.z)
            lt.chat.send_to_all(f"[트램펄린] {SPRING}칸 상승!")

        elif under.name == "default:goldblock" and now - last_fire > COOLDOWN:
            last_fire = now
            me.position = home
            lt.chat.send_to_all("[워프] 출발 지점으로 복귀!")

        time.sleep(0.2)
except KeyboardInterrupt:
    print("감시를 끝냈습니다.")
```

실행합니다.

```bash
uv run trampoline.py
```

이제 게임 창에서 다이아 블록을 밟아 보세요. **몸이 순식간에 25칸 위로 올라갔다가**, 중력에 끌려 다시 떨어집니다. 금 블록을 밟으면 처음 서 있던 자리로 되돌아옵니다.

| 코드 | 하는 일 |
| --- | --- |
| `p = me.position` | 내 발 위치를 읽기 |
| `math.floor(p.y) - 1` | 발밑 칸 번호 |
| `under.name == "default:diamondblock"` | 밟은 블록이 다이아인가? |
| `me.position = Point(p.x, p.y + SPRING, p.z)` | y만 25 키워 **순간이동** |
| `me.position = home` | 미리 저장한 좌표로 복귀 |
| `time.sleep(0.2)` | 0.2초 쉬고 다시 확인 (1초에 5번) |

### 왜 `while True`인가요?

루안티는 **"플레이어가 블록을 밟았다"** 는 신호를 파이썬에 보내지 않습니다. miney 0.7.0이 받을 수 있는 사건은 채팅, 접속·종료, 블록 캐기·설치·때리기 정도입니다. 그래서 우리는 **0.2초마다 발밑을 직접 들여다보는** 방식을 씁니다. 이것을 **폴링(polling)** 이라고 부릅니다. 1초에 5번이면 사람 눈에는 즉시 반응하는 것처럼 보이고, 게임도 끄떡없습니다.

### 쿨타임이 없으면 무한 점프 지옥이 열립니다

가장 많이 겪는 사고입니다. 다이아 블록은 **밟은 자리에 그대로 있습니다.** 25칸 위로 올라갔다가 떨어지면 **또 그 블록 위**로 착지합니다. 쿨타임이 없으면 착지하는 순간 또 발동해서, 영원히 튀어 오르는 캐릭터가 됩니다.

그래서 `last_fire`에 **마지막으로 발동한 시각**을 적어 두고, `now - last_fire > COOLDOWN`일 때만 반응합니다.

```python
last_fire = 0.0                 # 아직 한 번도 발동 안 함
...
now = time.time()
if under.name == "default:diamondblock" and now - last_fire > COOLDOWN:
    last_fire = now             # "방금 발동했다"고 도장 찍기
```

> 💡 `last_fire`의 처음 값이 `0.0`인 이유는, `time.time()`이 1970년부터 흐른 **큰 수**(예: `1765...`)이기 때문입니다. 처음엔 무조건 `now - 0.0 > 1.5`가 참이라 첫 발동이 바로 됩니다.

> ⚠️ **`me.jump`로 점프력을 올리는 방법도 있습니다.** 다만 점프 배수는 착지 후에도 계속 남아서, 발판을 벗어나도 계속 높이 뛰게 됩니다. "한 번만" 효과를 원한다면 오늘처럼 **`me.position`으로 순간이동**시키는 편이 깔끔합니다. (`gravity`도 마찬가지로, 원래 값으로 되돌리는 코드를 꼭 같이 두세요.)

> ⚠️ **낙하 피해를 확인하세요.** 기본 설정(`enable_damage = false`)이나 크리에이티브 모드에서는 떨어져도 다치지 않습니다. 서바이벌로 바꿔 실험한다면 25칸 낙하는 치명적이니 `SPRING`을 `8` 정도로 줄이세요.

---

## 🕳️ 6. [실전 2] 밟으면 발이 빠지는 — 함정 발판

이번엔 반대로 **괴롭히는** 발판입니다. 자갈을 밟으면 발밑이 **모래로 바뀌고**, 3초 동안 **느려집니다.** 그리고 안전장치가 **원래대로 되돌립니다.**

`trap.py` 파일을 만듭니다.

```python
import math
import time

import miney
from miney import Node, Point

lt = miney.Luanti()
me = lt.players.miney

TRAP = "default:gravel"
SLOW = 0.3            # 평소 속도의 30%
SLOW_SECONDS = 3
COOLDOWN = 5.0

original = None       # 걸리기 전 블록을 기억해 둘 자리
last_fire = 0.0

print("함정 감시를 시작합니다. 자갈을 밟아 보세요. 끝내려면 Ctrl+C.")
try:
    while True:
        p = me.position
        under = lt.nodes.get(Point(p.x, math.floor(p.y) - 1, p.z))
        now = time.time()

        if under.name == TRAP and now - last_fire > COOLDOWN:
            last_fire = now

            # 1) 걸리기 전 블록을 그대로 기억 (이름과 좌표가 든 Node)
            original = under

            # 2) 발밑을 모래로 바꿔 '발이 빠지는' 느낌
            lt.nodes.set(Node(under.x, under.y, under.z, name="default:sand"))

            # 3) 잠깐 느려지게
            me.speed = SLOW
            lt.chat.send_to_all(f"[함정] 모래에 발이 빠졌습니다! {SLOW_SECONDS}초간 느려짐")
            time.sleep(SLOW_SECONDS)

            # 4) 안전장치 — 블록과 속도를 원래대로
            lt.nodes.set(original)
            me.speed = 1
            original = None
            lt.chat.send_to_all("[함정] 원래대로 돌아왔습니다.")

        time.sleep(0.2)
except KeyboardInterrupt:
    print("함정 감시를 끝냈습니다.")
finally:
    me.speed = 1                  # 무슨 일이 있어도 속도는 되돌린다
    if original is not None:      # 도중에 멈춰 모래로 남은 블록도 되돌린다
        lt.nodes.set(original)
```

자갈을 깔고 실행해 보세요. 밟는 순간 채팅창에 `[함정] 모래에 발이 빠졌습니다!`가 뜨고, 캐릭터가 **모래 위에서 느릿느릿** 움직입니다. 3초 뒤 자갈이 돌아오고 속도도 원래대로 돌아옵니다.

### 원상복구의 열쇠는 "Node를 통째로 기억"입니다

`original = under` 한 줄이 핵심입니다. `under`는 **블록 이름과 좌표를 함께 들고 있는 `Node`** 입니다. 그래서 나중에 `lt.nodes.set(original)`만 하면 **원래 블록이 그 자리에 그대로** 돌아옵니다. 이름만 저장했다면 좌표를 다시 계산해야 했을 겁니다.

| 순간 | 발밑 블록 | 내 속도 | 채팅 |
| --- | --- | --- | --- |
| 평소 | `default:gravel` | `1` | — |
| 밟은 직후 | `default:sand` | `0.3` | 모래에 발이 빠졌습니다! |
| 3초 뒤 | `default:gravel` | `1` | 원래대로 돌아왔습니다. |

> ⚠️ **`finally`는 "무슨 일이 있어도 실행되는 블록"입니다.** `Ctrl+C`로 멈추면 `while`이 `KeyboardInterrupt`로 끊기는데, 그때도 `finally`는 반드시 실행됩니다. 그래서 **모래로 바뀐 채 끝나거나, 느려진 채 게임이 남는 사고**를 막을 수 있습니다. 함정 코드에는 `finally`를 꼭 붙이세요.

> 💡 **모래 대신 얼음을 써 보세요.** `default:ice`는 루안티 기본 게임에서 **미끄러운 블록**(`slippery` 그룹)이라, 발을 내디뎌도 미끄러져 나갑니다. 자갈→얼음으로 바꾸면 "발이 빠지는" 대신 "중심을 잃는" 함정이 됩니다.

> ⚠️ **자갈과 모래는 '떨어지는 블록'입니다.** 받쳐 주는 블록이 없으면 아래로 흘러내립니다. 나무 위나 공중 구조물에서 실험하면 발판이 사라지는 것처럼 보이니, **평평한 땅**에서 하세요.

---

## 🧪 7. [실전 3] 원클릭 실험장 + 실시간 감시 루프

이제 앞의 두 예제를 **한 파일**로 합칩니다. 실행하면 내 앞에 **발판 3종이 자동으로 깔리고**, 그대로 감시가 시작됩니다. 파일 이름은 `trap_lab.py`.

```python
import math
import time

import miney
from miney import Node, Point

lt = miney.Luanti()
me = lt.players.miney

SPRING = 25          # 다이아: 위로 25칸
SLOW = 0.3           # 자갈: 3초 동안 30% 속도
SLOW_SECONDS = 3
COOLDOWN = 1.5

home = me.position
p0 = me.position
base_y = math.floor(p0.y) - 1

# ── 1) 내 앞(동쪽)에 발판 3종을 깔고, 머리 위 공간을 비운다
lab = [
    Node(p0.x + 1, base_y, p0.z, name="default:diamondblock"),
    Node(p0.x + 2, base_y, p0.z, name="default:goldblock"),
    Node(p0.x + 3, base_y, p0.z, name="default:gravel"),
]
lt.nodes.set(lab)
lt.nodes.fill(Point(p0.x + 1, base_y + 1, p0.z),
              Point(p0.x + 3, base_y + 2, p0.z),
              "air")

lt.chat.send_to_all("실험장 완성! 다이아=트램펄린, 금=워프, 자갈=함정")
print("발판 좌표:", [(n.x, n.y, n.z) for n in lab])

# ── 2) 발밑을 계속 지켜보는 감시 루프
last_fire = 0.0
original = None

try:
    while True:
        p = me.position
        under = lt.nodes.get(Point(p.x, math.floor(p.y) - 1, p.z))
        now = time.time()

        if under.name == "default:diamondblock" and now - last_fire > COOLDOWN:
            last_fire = now
            me.position = Point(p.x, p.y + SPRING, p.z)
            lt.chat.send_to_all(f"[트램펄린] {SPRING}칸 상승!")

        elif under.name == "default:goldblock" and now - last_fire > COOLDOWN:
            last_fire = now
            me.position = home
            lt.chat.send_to_all("[워프] 출발 지점으로 복귀!")

        elif under.name == "default:gravel" and now - last_fire > COOLDOWN:
            last_fire = now
            original = under
            lt.nodes.set(Node(under.x, under.y, under.z, name="default:sand"))
            me.speed = SLOW
            lt.chat.send_to_all(f"[함정] {SLOW_SECONDS}초간 느려집니다!")
            time.sleep(SLOW_SECONDS)
            lt.nodes.set(original)
            original = None
            me.speed = 1

        time.sleep(0.2)

except KeyboardInterrupt:
    print("감시를 끝냅니다. 실험장을 치웁니다.")
finally:
    me.speed = 1
    if original is not None:          # 모래로 바뀐 채 멈췄다면 되돌린다
        lt.nodes.set(original)
    lt.nodes.set([Node(n.x, n.y, n.z, name="air") for n in lab])
    lt.chat.send_to_all("실험장을 치웠습니다. 원래 자리로 돌아가세요.")
```

```bash
uv run trap_lab.py
```

```text
발판 좌표: [(13, 10, -3), (14, 10, -3), (15, 10, -3)]
```

게임 창에는 내 바로 옆에 **다이아·금·자갈**이 나란히 깔립니다. 차례로 밟아 보세요.

1. **다이아** — 25칸 위로 튀어 오릅니다. (떨어질 때의 그 짜릿함)
2. **금** — 처음 서 있던 자리로 순간이동합니다.
3. **자갈** — 3초 동안 느려지고, 발밑이 잠깐 모래로 바뀝니다.

그리고 **`Ctrl + C`** 를 누르면 감시가 끝나면서 **발판 3종이 모두 공기로 바뀌어** 흔적도 없이 정리됩니다. 정리되면 발밑이 비므로 땅으로 살짝 내려옵니다.

### `fill()`은 왜 썼나요?

발판 위 `y + 1`, `y + 2` 두 층을 공기로 밀었습니다. 발판 위에 나뭇잎이나 흙이 있으면 **머리가 끼어** 올라가지 못하기 때문입니다. 이렇게 넓은 영역을 한 번에 비울 때는 `lt.nodes.set()`보다 **`lt.nodes.fill()`** 이 압도적으로 빠릅니다. (1편에서 소개한 그 함수입니다. `set()`이 블록 하나에 한 번씩 명령을 보내는 반면, `fill()`은 **두 모서리와 이름만** 보내고 서버가 한꺼번에 씁니다.)

> 💡 `lab` 리스트를 그대로 `finally`에서 다시 쓰는 점을 눈여겨보세요. **설치한 좌표를 변수에 남겨 두면, 치울 때 좌표를 다시 계산할 필요가 없습니다.** "설치한 것은 반드시 치운다"를 코드 구조로 만들어 두는 습관은 나중에 훨씬 큰 프로젝트에서도 그대로 통합니다.

---

## 🩺 8. 자주 겪는 오류와 주의점

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `AttributeError: 'Player' object has no attribute 'pos'` | `me.pos` | `me.position` |
| `AttributeError: 'dict' object has no attribute 'x'` | 옛 방식처럼 `me.position = {"x": 1, ...}` | `me.position = Point(1, 2, 3)` |
| 블록이 한 칸 어긋나 읽힘 | `pos.y - 1`을 소수 그대로 사용 | `math.floor(pos.y) - 1` |
| 캐릭터가 끝없이 튀어 오름 | 쿨타임 없음 | `last_fire` + `COOLDOWN` |
| 발판이 없는데 반응함 | 블록 이름 오타 | `default:goldblock` (밑줄 없음) |
| `PlayerNotFoundError: There is no player 'miney'.` | 게임이 꺼졌거나 이름이 다름 | `uv run miney start`, `print(lt.players)` |
| 발판이 갑자기 사라짐 | 자갈·모래가 떨어지는 블록 | 평평한 땅에서 실험 |
| 느려진 채로 끝남 | 속도 복구 코드 없음 | `finally:`에 `me.speed = 1` |
| 코드는 도는데 아무 일도 없음 | 다른 세계·다른 포트에 접속 | `uv run miney check` |

몇 가지는 조금 더 설명합니다.

### ① 소수점 좌표: `y - 1` vs `floor(y) - 1`

`me.position.y`는 **실수**입니다. 발이 `11.0`일 때 `y - 1`은 `10.0`이라 잘 맞지만, 발이 `11.0`에서 아주 조금만 벗어나도 `10.4`, `10.9`처럼 **정수가 아닌 값**이 나옵니다. 이 값을 블록 조회에 그대로 넘기면, 라이브러리나 게임이 내부에서 반올림을 하느냐 내림을 하느냐에 따라 **칸이 달라집니다.** 직접 `floor`로 정리해 두면 그런 모호함이 사라집니다.

```python
# ❌ 어느 순간 한 칸 어긋난다
below = Point(p.x, p.y - 1, p.z)

# ✅ 언제나 같은 칸
below = Point(p.x, math.floor(p.y) - 1, p.z)
```

> 💡 `round()`(반올림)도 피하세요. `round(11.4) - 1 = 10`이지만 `round(11.6) - 1 = 11`이 되어, **점프하는 순간 위 칸**을 읽습니다. 블록 칸은 반올림이 아니라 **내림**입니다.

### ② 무한 순간이동 루프

발판 위로 순간이동시키는 코드는 **반드시 쿨타임**과 함께 쓰세요. 쿨타임이 없으면 0.2초마다 무한히 발동해서, 캐릭터가 화면 밖으로 사라지고 채팅창이 같은 말로 가득 찹니다. 이미 그렇게 됐다면 `Ctrl + C`로 멈추고, 게임에서 `me.position`을 직접 지정해 내려오면 됩니다.

```python
me.position = Point(0, 20, 0)   # 하늘에서 안전하게 내려오기
```

### ③ 블록 이름 오타: `default:gold_block`은 없습니다

블록 이름은 게임이 정한 **정확한 문자열**입니다. `default:gold_block`, `default:diamond`, `goldblock` 같은 이름은 없습니다. `lt.nodes.set()`은 **이름을 검사하지 않기 때문에** 오타가 있어도 오류 없이 지나가고, 게임 안에는 알아볼 수 없는 블록(`unknown`)이 남거나 아무것도 생기지 않습니다. 반면 `lt.nodes.fill()`은 모르는 이름을 받으면 `ValueError: This server has no block called ...`로 **바로 알려 줍니다.**

이름이 헷갈릴 때는 자동완성을 쓰세요. 대화형 파이썬에서 `lt.nodes.names`를 입력하고 점(`.`)을 찍으면 블록 이름이 주르륵 나옵니다.

```python
print(len(lt.nodes.names))          # 이 서버에 등록된 블록 종류 수
print(lt.nodes.names.default.dirt)  # 'default:dirt'
```

### ④ 코드는 맞는데 캐릭터가 반응하지 않는다

세 가지를 순서대로 확인하세요.

1. **발판 위에 실제로 서 있는가** — 점프 중이거나 옆 칸에 있으면 발밑 블록이 다릅니다.
2. **블록 이름이 정확한가** — `print(under.name)`으로 눈으로 확인하세요. 생각보다 자주 `default:gravel`이 아니라 `default:dirt`가 나옵니다.
3. **다른 세계에 접속했는가** — `uv run miney check`로 서버·모드·권한을 한 번에 점검합니다.

```python
p = me.position
under = lt.nodes.get(Point(p.x, math.floor(p.y) - 1, p.z))
print(under.name, under.x, under.y, under.z)
```

---

## 🎯 9. 연습 미션 4개

정답은 없습니다. 오류가 나도 좋습니다. **오류를 읽는 것이 이 연습의 절반**입니다.

| 미션 | 힌트 |
| --- | --- |
| 1. 보물 발판 만들기 | `default:meselamp`를 밟으면 주변 4칸에 램프를 잠깐 깔았다가 `air`로 되돌려 **반짝 폭죽** 연출. `for`와 `time.sleep(0.2)`를 섞어 보세요. |
| 2. 얼음 함정으로 바꾸기 | 6절의 `default:sand`를 `default:ice`로. 속도는 그대로 두고 **미끄러짐**만으로 함정이 됩니다. |
| 3. 발판별 쿨타임 | `last_fire`를 숫자 하나가 아니라 **딕셔너리**로: `last_fire = {"default:diamondblock": 0.0, ...}` |
| 4. 세 번 걸리면 폭발 | 함정에 걸린 횟수를 세는 변수를 두고, 3번째에 `lt.chat.send_to_all("펑!")` + 발판을 `air`로. |

> 💡 3번은 2편에서 배운 **자료형**이 다시 나옵니다. 숫자 하나로 충분했던 자리에 딕셔너리가 필요해지는 순간, "왜 자료구조를 배우는지"가 몸으로 느껴집니다.

---

## ✅ 10. 오늘 배운 것 정리

- `me.position`은 **`Point`** 이고, `x`·`y`·`z`를 담습니다. `y`는 **발바닥** 높이입니다.
- 발밑 블록 칸은 **`math.floor(y) - 1`**. 소수는 `floor`로 정리하고, **1을 빼면** 내가 밟고 있는 블록입니다.
- `lt.nodes.get()`은 **`Node`** 를 돌려주고, 블록 종류는 **`node.name`** 문자열입니다.
- `if / elif / else`로 블록 이름을 비교하면 **발판마다 다른 규칙**이 생깁니다.
- 순간이동은 **`me.position = Point(...)`**. 발판이 연달아 터지지 않게 **쿨타임**을 꼭 두세요.
- 블록을 바꿨으면 **되돌리는 코드**를 함께 쓰고, `finally`에 안전장치를 두세요.

여기까지 왔다면 이제 **"세상에 규칙을 심는"** 단계입니다. 오늘 만든 감시 루프는 앞으로 만들 미니게임의 심장이 됩니다.

---

## 🔜 다음 편 예고 — 좌표와 반복문으로 3D 집 짓기

4편에서는 오늘 배운 좌표를 **`for` 반복문**과 결합합니다.

- 벽 10칸을 `for` 한 번으로 쌓기
- 네 벽을 세우고 지붕 덮기 (좌표만 바꿔서)
- `lt.nodes.fill()`로 바닥·계단 만들기
- 내가 서 있는 자리에 집을 짓는 미니 프로젝트

반복문이 아직 낯설다면 [파이썬 문법 #04 for·while 반복문](/python/python-grammar-04-loops/)을 먼저 훑어보세요. 30분이면 충분합니다.

---

## 🧾 참고 링크

- miney 공식 문서 — [Player (position·move)](https://miney.readthedocs.io/en/latest/api/player.html) · [Nodes (get·set·fill)](https://miney.readthedocs.io/en/latest/api/nodes.html) · [Point](https://miney.readthedocs.io/en/latest/api/point.html) · [설치 안내](https://miney.readthedocs.io/en/latest/getting_started/installation.html)
- [루안티 Lua API — get_node·set_node](https://api.luanti.org/core-namespace-reference/) · [플레이어 물리](https://docs.luanti.org/for-creators/player-physics/) · [기본 조작키](https://docs.luanti.org/for-players/controls/)
- [miney 예제 모음 — treasure_hunt.py](https://github.com/miney-py/miney/tree/master/examples)
- [miney PyPI (0.7.0)](https://pypi.org/project/miney/)

> 본문의 API는 **miney 0.7.0 소스**에서 직접 확인했습니다. 위치는 `Player.position`(속성 이름이 `position`이고, 대입에도 `Point`가 필요합니다), 블록 읽기는 `Nodes.get(Point)`가 반환하는 `Node`의 `.name`, 설치는 `Nodes.set(Node)`, 영역 채우기는 `Nodes.fill(Point, Point, 이름)`입니다. 발판 이름(`default:diamondblock`·`default:goldblock`·`default:gravel`·`default:sand`·`default:ice`·`default:meselamp`)은 Minetest Game의 블록 정의에서 확인했고, 자갈·모래가 떨어지는 블록(`falling_node`)이며 얼음이 미끄러운 블록(`slippery`)이라는 점도 그 정의에 들어 있습니다.
>
> 본문 코드는 모두 `ast.parse`로 문법을 검사하고, miney 0.7.0과 같은 이름·형태로 만든 모의 객체 위에서 실제로 실행해 **분기·쿨타임·원상복구**까지 확인했습니다. 실제 게임 화면의 색감이나 낙하 피해 정도는 설정에 따라 다를 수 있습니다.

> 🧱 **루안티(Luanti)로 배우는 파이썬**
> [1편 · 설치와 첫 코드](/python/luanti-python-01-getting-started/) · [2편 · 변수와 자료형](/python/luanti-python-02-variables-chat/) · **3편 · 좌표와 if 조건문** · [시리즈 전체 보기](/categories/#python) · 4편 좌표·반복문으로 3D 집 짓기 (예고)
