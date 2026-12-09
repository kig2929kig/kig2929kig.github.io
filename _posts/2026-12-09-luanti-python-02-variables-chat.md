---
layout: single
title: "[루안티 파이썬 #02] 변수와 자료형으로 속도·중력·낮밤·채팅 바꾸기"
classes: wide
toc: true
categories: [Python]
tags: [파이썬, 파이썬 문법, 게임 개발, 코딩 교육]
date: 2026-12-09 16:18:00 +0900
last_modified_at: 2026-12-09 16:18:00 +0900
lastmod: 2026-12-09 16:18:00 +0900
excerpt: "루안티에서 내 캐릭터의 속도·중력·비행 권한과 게임 속 시각·채팅을 파이썬 변수로 바꿉니다. 달 중력 점프, 3·2·1 변신 카운트다운, 오늘의 영웅 공지까지 그대로 실행할 수 있는 예제 4개와 원상복구 코드를 담았습니다."
---

> 🧱 **루안티(Luanti)로 배우는 파이썬**
> [1편 · 설치와 첫 코드](/python/luanti-python-01-getting-started/) · **2편 · 변수와 자료형** · [3편 좌표와 if 조건문 →](/python/luanti-python-03-if-trap-treasure/) · [시리즈 전체 보기](/categories/#python)

안녕하세요! 지난 [1편](/python/luanti-python-01-getting-started/)에서는 루안티를 설치하고 **세 줄짜리 파이썬 코드**로 채팅을 보내고 시간을 바꿔 봤습니다.

```python
lt.chat.send_to_all("Hello from Python!")
lt.time_of_day = 0.5
```

그런데 여기서 자연스럽게 이런 의문이 생깁니다.

- `0.5`는 왜 `50`도, `"0.5"`도 아닌 걸까요?
- `lt.players.miney.gravity = 0.16`처럼 **중력**도 바꿀 수 있다던데, 왜 어떤 값은 되고 어떤 값은 오류가 날까요?
- 숫자 대신 **내 이름**을 넣어 채팅을 보내려면 어떻게 해야 할까요?

이 모든 질문의 답이 **변수와 자료형**입니다. 1편이 "일단 돌아가게 만들기"였다면, 2편은 **"왜 그렇게 쓰는지 이해하기"** 입니다. 그리고 그 이해를 확인하는 방법은 하나뿐입니다. **직접 게임 속 세상을 이상하게 만들어 보는 것.** 오늘은 그걸 제대로 해 봅니다.

![자료형 4가지와 루안티 게임 속성을 연결한 도식](/assets/images/luanti-python/luanti-02-types-diagram.png)

*오늘의 지도. 왼쪽 이름표(int·float·str·bool)를 맞춰야 오른쪽 게임 속성이 움직입니다.*

---

## 📌 한눈에 보기

> **한눈에 보기**
> - `int`는 **속도·점프 배수**, `float`는 **중력·하루 시각**, `bool`은 **비행 권한**, `str`은 **채팅 문장**에 씁니다.
> - 달 중력 점프, 3·2·1 변신 카운트다운, '오늘의 영웅' 공지까지 **바로 실행되는 스크립트 4개**를 담았습니다.
> - 오늘의 목표는 문법 암기가 아니라 **"값의 종류를 맞춰 넣는 습관"** 하나입니다.

| 항목 | 내용 |
| --- | --- |
| 무엇을 만드나 | 내 캐릭터의 속도·중력·비행 권한, 게임 속 시각, 채팅을 파이썬으로 조종 |
| 준비물 | 1편에서 만든 `miney-world` 폴더 (루안티 + miney 0.7.0) |
| 걸리는 시간 | 읽기 25분 + 실습 20분 |
| 쓸 명령 | `uv run miney start` → `uv run world.py` |
| 오늘의 코드 | `me.gravity = 0.16`, `me.fly = True`, `lt.time_of_day = 0.0` |
| 실습 환경 | miney 0.7.0 · Luanti 5.18.1 · Python 3.12 · Minetest Game |
| 끝낼 때 | `uv run miney stop` |

> 💡 1편을 건너뛰셨다면 먼저 [루안티 파이썬 #01](/python/luanti-python-01-getting-started/)에서 설치를 끝내 주세요. 이 글의 코드는 **`uv run miney start`로 게임 창이 떠 있는 상태**를 전제로 합니다.

---

## 🏷️ 1. 변수는 '게임 속 값의 이름표'입니다

1편에서 우리는 이미 변수를 하나 썼습니다.

```python
import miney

lt = miney.Luanti()      # ← 이것도 변수입니다
lt.time_of_day = 0.5
```

`lt`는 **루안티 서버와의 연결**을 가리키는 이름표였습니다. 이번에는 이름표를 하나 더 붙입니다.

```python
import miney

lt = miney.Luanti()
me = lt.players.miney       # 내 캐릭터
```

`lt.players`는 접속 중인 플레이어 목록이고, `lt.players.miney`는 **`miney`라는 이름으로 접속한 내 캐릭터**입니다. 이름표를 붙여 두면 이후 코드가 훨씬 짧아집니다.

```python
lt.players.miney.gravity = 0.16      # 이름표 없이
me.gravity = 0.16                    # 이름표를 붙이면
```

지금 접속한 플레이어 이름이 `miney`가 아니라면 이렇게 확인합니다.

```python
print(lt.players)
```

```text
<Players: ['miney']>
```

이름이 다르면 `lt.players["내이름"]` 또는 `lt.players[0]`처럼 쓸 수 있습니다. (1편에서 `uv run miney start`로 게임을 열었다면 기본값이 `miney`입니다.)

> 💡 **`lt.player`가 아니라 `lt.players`입니다.** 단수로 쓰면 `AttributeError: 'Luanti' object has no attribute 'player'`가 납니다. 실제로 가장 자주 나는 오타입니다.

---

## 🧬 2. 자료형 4가지 — 무엇을 바꿀 수 있는지는 '값의 종류'가 정합니다

파이썬의 값에는 종류가 있습니다. 오늘 쓰는 것은 네 가지입니다.

| 자료형 | 뜻 | 값의 예 | 루안티에서 쓰는 곳 |
| --- | --- | --- | --- |
| `int` | 정수 | `1`, `5`, `-3` | 속도 배수 `speed`, 점프 배수 `jump` |
| `float` | 실수 | `0.5`, `0.16`, `1.0` | 중력 배수 `gravity`, 하루 시각 `time_of_day` |
| `str` | 문자열 | `"안녕"`, `"[속보] 지우님!"` | 채팅 메시지 |
| `bool` | 참/거짓 | `True`, `False` | 비행 권한 `fly`, 빠른 이동 `fast`, 투명 `invisible` |

종류를 확인하는 함수는 `type()`입니다.

```python
print(type(5), type(0.5), type("5"), type(True))
```

```text
<class 'int'> <class 'float'> <class 'str'> <class 'bool'>
```

이 네 줄이 오늘의 전부입니다. 나머지는 **"이 속성에는 어떤 종류를 넣어야 하는가"** 를 하나씩 확인하는 일입니다.

> ⚠️ **`5`와 `"5"`는 완전히 다릅니다.** 앞은 숫자, 뒤는 글자입니다. 파이썬은 이 둘을 절대 섞어 주지 않습니다. 이 차이가 오늘 나오는 오류의 90%입니다.

---

## 🏃 3. `int` — 속도와 점프는 '몇 배'입니다

내 캐릭터의 이동 속도를 바꿔 봅니다.

```python
import miney

lt = miney.Luanti()
me = lt.players.miney

print("지금 속도:", me.speed)

me.speed = 3
print("바꾼 뒤:", me.speed)
```

```text
지금 속도: 1
바꾼 뒤: 3
```

게임 창에서 `W`를 눌러 보세요. **세 배 빠르게 미끄러지듯** 움직입니다.

| 코드 | 의미 |
| --- | --- |
| `me.speed` | 지금 적용된 이동 속도 배수 (기본값 `1`) |
| `me.speed = 3` | 이동 속도를 3배로 (달리기 느낌) |
| `me.jump` | 점프 높이 배수 (기본값 `1`) |
| `me.jump = 2` | 두 배 높이 뛰기 |

`speed`와 `jump`는 **배수**입니다. `0`이 기준값이 아니라 `1`이 기준값이라는 점이 중요합니다. `1`이 "평소의 나", `2`가 "두 배", `0.5`가 "절반"입니다.

> ⚠️ **`0`이나 음수를 넣지 마세요.** `me.speed = 0`은 "가만히 서 있기"가 아니라 **움직임 자체가 죽은 상태**가 됩니다. 게임을 다시 켜기 전까지는요. 값을 되돌릴 때는 항상 `1`입니다.

> 💡 `speed`는 정수 배수(`1`, `2`, `3`…)로 쓰는 게 자연스럽습니다. `2.5` 같은 실수를 넣어도 동작하지만, 오늘은 **"속도는 int"** 로 기억해 두면 자료형 구분이 쉬워집니다.

---

## 🌍 4. `float` — 중력과 하루 시각은 '소수'입니다

이번엔 중력입니다. 중력은 `int`가 아니라 `float`입니다.

```python
import miney

lt = miney.Luanti()
me = lt.players.miney

me.gravity = 0.5        # 중력 절반
me.jump = 1.5           # 점프는 조금 더

print("중력:", me.gravity)
```

```text
중력: 0.5
```

`Space`를 눌러 보세요. **몸이 두 배쯤 가볍게 떠오릅니다.** 중력이 절반이면 같은 힘으로 더 높이, 더 오래 뜨기 때문입니다.

하루 시각도 `float`입니다. 1편에서 `0.5`(정오)를 썼던 그 값입니다.

```python
lt.time_of_day = 0.75   # 저녁 6시, 노을
print("하루 시각:", round(lt.time_of_day, 2))
```

```text
하루 시각: 0.75
```

`round()`를 쓴 이유는, 이 값이 `0.7500000000000001`처럼 아주 긴 소수로 돌아올 수 있기 때문입니다.

| 값 | 게임 속 시각 | 분위기 |
| --- | --- | --- |
| `0.0` | 자정 | 캄캄한 밤 |
| `0.25` | 아침 6시 | 해 뜨는 시간 |
| `0.5` | 정오 | 가장 밝음 |
| `0.75` | 저녁 6시 | 노을 |
| `1.0` | 다음 날 자정 | `0.0`과 같음 |

> ⚠️ **0과 1 사이만 넣을 수 있습니다.** `lt.time_of_day = 25`라고 쓰면 `ValueError: Time value has to be between 0 and 1.`이 납니다. "25시"가 아니라 **하루를 1로 본 비율**이기 때문입니다. 25시를 원한다면 `25 / 24`가 아니라, 그냥 `1.0` 근처의 값을 쓰면 됩니다.

> 💡 **중력은 서버가 계산합니다.** 값을 바꾼 뒤 점프해야 반영됩니다. 이미 공중에 떠 있을 때 바꾸면 그 순간부터 새 중력이 적용됩니다.

---

## 🕊️ 5. `bool` — 비행 권한은 참/거짓입니다

`bool`은 `True`와 `False`, 딱 두 값뿐입니다. 게임에서는 **"권한을 준다 / 뺏는다"** 에 주로 씁니다.

```python
import miney

lt = miney.Luanti()
me = lt.players.miney

me.fly = True
print("비행 권한:", me.fly)
```

```text
비행 권한: True
```

이제 게임 창에서 **`K` 키**를 눌러 보세요. 비행 모드가 켜지고, `Space`로 상승, `Shift`로 하강합니다. 하늘로 날아올라 발밑을 내려다보는 순간이 이 연재에서 가장 짜릿한 장면입니다.

권한을 빼앗는 것도 같은 문법입니다.

```python
me.fly = False
```

### `bool`에는 `bool`만 넣을 수 있습니다

여기서 일부러 오류를 내 봅니다. **오류를 한 번 보는 게 열 번 읽는 것보다 오래 남습니다.**

```python
me.fly = "True"     # 따옴표를 붙였다
```

```text
TypeError: Value for 'fly' must be a boolean.
```

영어로 나오지만 뜻은 간단합니다. **"`True`는 참/거짓 값인데, `"True"`는 글자입니다."** 파이썬은 글자를 참으로 바꿔 주지 않습니다. (이 점이 `if` 문에서 `"False"`도 참으로 취급되는 파이썬의 유명한 함정입니다.)

### 함께 쓸 수 있는 `bool` 속성

| 속성 | `True`로 두면 |
| --- | --- |
| `me.fly` | K키로 나는 권한 |
| `me.fast` | `E`(Aux1)를 누르며 빠르게 이동하는 권한 |
| `me.noclip` | 블록을 뚫고 지나가는 권한 |
| `me.invisible` | 내 캐릭터 모델·이름표·미니맵 표시를 숨김 |
| `me.creative` | 크리에이티브 모드(무한 아이템·무피해) |

> 💡 **`me.fly`는 "지금 나는 중"이 아니라 "날 수 있는 권한"입니다.** 실제로 날려면 게임에서 `K`를 눌러야 합니다. 이 차이를 헷갈리면 "코드는 맞는데 안 난다"는 착각에 빠집니다.

---

## 💬 6. `str` — 채팅은 문장이고, f-string으로 조립합니다

채팅은 `str`입니다. 여기에 숫자를 섞어 넣고 싶을 때 쓰는 도구가 **f-string**입니다.

```python
import miney

lt = miney.Luanti()

name = "지우"
speed = 3

lt.chat.send_to_all(f"[공지] {name}님이 {speed}배속으로 등장했습니다!")
```

게임 채팅창에 이렇게 뜹니다.

```text
[공지] 지우님이 3배속으로 등장했습니다!
```

| 표기 | 뜻 |
| --- | --- |
| `f"..."` | 앞에 `f`를 붙이면 문자열 안의 `{ }`를 **변수 값으로 바꿔서** 만듭니다 |
| `{name}` | `name` 변수의 값을 글자로 끼워 넣기 |
| `{speed}` | 숫자도 자동으로 글자로 바뀌어 들어감 |

f-string이 없던 시절에는 `"[공지] " + name + "님이 " + str(speed) + "배속으로..."`처럼 썼습니다. f-string은 그 지저분한 `+`와 `str()`을 없애 줍니다.

> ⚠️ **`f`를 빼먹으면 `{name}`이 그대로 나옵니다.** `lt.chat.send_to_all("{name}님이...")`라고 쓰면 채팅창에 정말 `{name}`이라는 글자가 뜹니다. 오류가 나지 않기 때문에 더 위험한 실수입니다.

> 💡 `send_to_all()`에 숫자를 그냥 넣으면(예: `lt.chat.send_to_all(5)`) miney가 경고를 남기고 문자열로 바꿔 보내 줍니다. 하지만 **"알아서 바꿔 주는 것"에 기대지 말고 f-string으로 직접 만드는 습관**을 들이는 편이 좋습니다.

---

## ⚡ 7. 한 번에 실행 — 초능력 모드 (종합 예제)

이제 네 자료형을 한 파일에 모아 봅니다. `power.py`라는 파일을 만들고 아래를 그대로 적으세요. *(1편에서 만든 `miney-world` 폴더 안에)*

```python
import time

import miney

lt = miney.Luanti()
me = lt.players.miney

# 1) 환영 인사 — str + f-string
lt.chat.send_to_all("[초능력 모드] 3초 뒤에 시작합니다. 준비하세요!")
time.sleep(3)

# 2) 몸 바꾸기 — int(속도·점프) + float(중력) + bool(비행)
me.speed = 5
me.jump = 2
me.gravity = 0.6
me.fly = True

# 3) 밤으로 — float(하루 시각)
lt.time_of_day = 0.0

# 4) 시작 알림
lt.chat.send_to_all("[초능력 모드] 달빛 아래로 출발! Space로 점프, K로 비행")
```

실행합니다.

```bash
uv run power.py
```

3초 뒤, 세상이 밤으로 바뀌고 몸이 가벼워집니다. `Space`를 누르면 지붕까지 날아오르고, `K`를 누르면 하늘을 걸을 수 있습니다. `W`로 이동하면 순식간에 지형이 지나갑니다.

### 무슨 일이 일어난 걸까요

| 줄 | 자료형 | 한 일 |
| --- | --- | --- |
| `me.speed = 5` | `int` | 이동 속도 5배 |
| `me.jump = 2` | `int` | 점프 높이 2배 |
| `me.gravity = 0.6` | `float` | 중력 60% (더 오래 뜸) |
| `me.fly = True` | `bool` | 비행 권한 부여 |
| `lt.time_of_day = 0.0` | `float` | 자정으로 |

### ⚠️ 반드시 원상복구하세요

`speed`·`jump`·`gravity`와 하루 시각은 **세계를 다시 열면 초기값으로 돌아갑니다.** 하지만 `me.fly = True`로 준 **비행 권한은 플레이어 계정에 저장되어 남습니다.** 그래서 되돌리는 코드를 따로 만들어 두는 편이 좋습니다. `reset.py`를 만들어 둡니다.

```python
import miney

lt = miney.Luanti()
me = lt.players.miney

me.speed = 1
me.jump = 1
me.gravity = 1
me.fly = False

lt.time_of_day = 0.4

lt.chat.send_to_all("[초능력 모드] 해제 완료. 평범한 몸으로 돌아왔습니다.")
```

| 되돌릴 것 | 값 |
| --- | --- |
| `me.speed` | `1` (기본) |
| `me.jump` | `1` (기본) |
| `me.gravity` | `1` (기본) |
| `me.fly` | `False` (권한 회수) |
| `lt.time_of_day` | `0.4` (아침) |

> ⚠️ **비행 중에 `me.fly = False`를 하면 그 자리에서 떨어집니다.** 가볍게 `Shift`로 착지한 뒤 해제하거나, 낙하 피해가 걱정되면 먼저 땅 위로 내려오세요. (`miney`는 기본적으로 크리에이티브 권한을 주므로 보통은 다치지 않습니다.)

---

## 🌕 8. [놀이 1] 달 표면 점프 — 중력 16%

가장 손쉽게 함성이 나오는 예제입니다. 중력만 지구의 1/6(약 16%)로 줄여도 **게임이 완전히 다른 장르**가 됩니다.

```python
import time

import miney

lt = miney.Luanti()
me = lt.players.miney

print("지구 중력:", me.gravity)      # 1

me.gravity = 0.16     # 지구의 약 1/6 (달)
me.jump = 1.5         # 점프는 조금 더 세게
me.speed = 2          # 걸음도 조금 빠르게

lt.chat.send_to_all("[달 모드] 중력 16%! Space를 눌러 보세요")
time.sleep(20)        # 20초 동안 둥실둥실 체험

me.gravity = 1.0      # 지구로 귀환
me.jump = 1
me.speed = 1
lt.chat.send_to_all("[달 모드] 지구 중력 100%로 복귀")
```

`Space`를 누르면 **몇 초 동안 하늘로 떠오릅니다.** 내려오는 것도 느립니다. 걸으면 발이 땅을 밀어내는 느낌이 나고, 계단에서 뛰어내리면 영화 속 우주인처럼 미끄러지듯 착지합니다.

| 값 | 지구 기준 배수 | 느낌 |
| --- | --- | --- |
| `1.0` | 100% | 평소의 나 |
| `0.5` | 50% | 가벼운 몸, 두 배 높이 |
| `0.25` | 25% | 낮은 중력 행성 |
| `0.16` | 16% | **달** (지구의 약 1/6) |

> ⚠️ **`0`은 우주입니다.** `me.gravity = 0`이면 한 번 떠오른 뒤 **내려오지 않습니다.** 재미로 해 볼 수는 있지만, 돌아올 값을 반드시 기억해 두세요. (`me.gravity = 1`)

> 💡 **`jump`를 2로 올리면 달에서 슈퍼 점프**가 됩니다. 다만 점프 높이는 `jump² ÷ gravity`로 커지기 때문에, `jump=2` + `gravity=0.16` 조합은 지붕을 훌쩍 넘어 하늘 끝까지 올라갑니다. 수업에서는 `1.5` 정도가 "웃기고 안전한" 지점입니다.

> 💡 이 값을 **변수로 빼 두면** 실험이 쉬워집니다.
>
> ```python
> moon_gravity = 0.16
> me.gravity = moon_gravity
> ```
>
> 여기서 `0.16`만 고쳐 가며 "화성(0.38)", "목성(2.5)"을 만들어 보면, 숫자 하나가 게임의 물리를 통째로 바꾼다는 감각이 옵니다.

---

## 🌗 9. [놀이 2] 3·2·1 변신 카운트다운 & 낮밤 타임랩스

변수·반복문·`time.sleep()` 몇 줄로 **연출**을 만듭니다. 게임 방송 오프닝 같은 장면이 나옵니다.

```python
import time

import miney

lt = miney.Luanti()

# 1) 3·2·1 카운트다운
for n in (3, 2, 1):
    lt.chat.send_to_all(f"{n}...")
    time.sleep(1)

lt.chat.send_to_all("변신!")

# 2) 하루(0.0 ~ 1.0)를 5초에 압축한 타임랩스
for step in range(21):
    lt.time_of_day = step / 20
    time.sleep(0.25)
```

화면에서 실제로 일어나는 일은 이렇습니다.

1. 채팅창에 `3...` → 1초 → `2...` → 1초 → `1...`
2. `변신!` 과 함께 게임 속 시간이 **자정부터 다음 자정까지 5초 만에** 흐릅니다.

| 코드 | 의미 |
| --- | --- |
| `for n in (3, 2, 1):` | `3`, `2`, `1`을 차례로 꺼내 `n`에 담기 |
| `f"{n}..."` | 숫자를 문자열로 바꿔 채팅에 넣기 |
| `time.sleep(1)` | 1초 멈추기 (그동안 게임은 계속 돌아갑니다) |
| `step / 20` | `0/20`부터 `20/20`까지 → `0.0` ~ `1.0` |

> ⚠️ **`step // 20`을 쓰면 안 됩니다.** `//`는 몫을 구하는 나눗셈이라 `0/20`, `1/20`이 모두 `0`이 되고, 마지막 `20/20`만 `1`이 됩니다. 그러면 "캄캄하다가 갑자기 낮"이 되어 타임랩스가 사라집니다. **소수점이 필요하면 `/`** 입니다.

> 💡 `range(21)`이 21개인 이유는 **양 끝(0.0과 1.0)을 모두 보여 주기 위해서**입니다. `range(20)`이면 `1.0`이 나오지 않아 밤이 완성되지 않습니다.

> 💡 이 스크립트를 `while True:`로 감싸면 **낮밤이 무한히 흐르는 세계**가 됩니다. 멈추려면 `Ctrl + C`를 누릅니다. (`time_of_day`는 서버가 계속 흘려보내기 때문에, 코드를 멈춰도 시간은 알아서 흐릅니다.)

---

## 📣 10. [놀이 3] 내 이름 입력받아 '오늘의 영웅' 공지하기

이제 `input()`으로 **사람이 값을 넣는** 프로그램을 만듭니다. 수업에서 학생 이름을 받아 공지하면 교실이 잠깐 들썩입니다.

`hero.py` 파일을 만듭니다.

```python
import miney

lt = miney.Luanti()

name = input("영웅의 이름: ")
power = float(input("각성 배수(예: 3): "))

lt.players.miney.speed = power
lt.chat.send_to_all(f"[속보] {name}님이 {power:g}배속 영웅으로 각성했습니다!")

print(f"{name}님의 현재 속도 배수: {lt.players.miney.speed}")
```

실행하면 터미널이 입력을 기다립니다.

```text
영웅의 이름: 지우
각성 배수(예: 3): 3
```

엔터를 치는 순간, 게임 채팅창에 이렇게 뜹니다.

```text
[속보] 지우님이 3배속 영웅으로 각성했습니다!
```

`W`를 눌러 보세요. 그 학생의 화면에서 캐릭터가 **3배속으로 날아갑니다.**

| 코드 | 의미 |
| --- | --- |
| `input("...")` | 화면에 안내를 띄우고 **한 줄을 문자열로** 받기 |
| `float(input(...))` | 받은 문자열을 실수로 바꾸기 |
| `{power:g}` | 실수 `3.0`을 `3`처럼 **불필요한 소수점 없이** 출력 |
| `lt.players.miney.speed = power` | 입력받은 값을 그대로 속도에 넣기 |

> ⚠️ **`{power:g}`가 없으면 `3.0배속`으로 나옵니다.** `float("3")`의 결과는 `3.0`이기 때문입니다. `:g`는 "의미 없는 0은 지워서 보여 달라"는 서식 지정자입니다. (`{power:.0f}`를 써도 `3`이 됩니다.)

> ⚠️ **`input()`은 터미널에서 입력합니다.** 게임 창을 클릭한 상태에서 키를 눌러도 터미널에는 아무것도 들어가지 않습니다. `Alt + Tab`으로 터미널로 돌아와 입력하고 엔터를 누르세요.

> 💡 **정수로 받고 싶다면 `int()`입니다.** 점프 배수를 입력받을 때는 이렇게 씁니다.
>
> ```python
> jump = int(input("점프 배수(1~3): "))
> lt.players.miney.jump = jump
> ```
>
> 여기서 `int`와 `float`를 바꿔 쓰면 오류가 납니다. `int("2.5")`는 `ValueError`이고, `float("2")`는 조용히 `2.0`이 됩니다. **`input()`은 언제나 문자열을 돌려준다**는 사실만 기억하면 헷갈리지 않습니다.

---

## 🩺 11. 자주 겪는 오류와 주의점

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `TypeError: Value for 'fly' must be a boolean.` | `"True"`처럼 따옴표를 붙임 | `True` / `False` (따옴표 없이) |
| `ValueError: Time value has to be between 0 and 1.` | `25` 같은 시각을 넣음 | 하루를 1로 본 비율 (`0.0` ~ `1.0`) |
| `AttributeError: 'Luanti' object has no attribute 'player'` | `lt.player` | `lt.players` (복수) |
| `ValueError: could not convert string to float: ''` | `input()`에 아무것도 입력하지 않고 엔터 | 숫자를 입력하거나, 빈 값일 때의 기본값 처리 |
| `PlayerNotFoundError: There is no player 'miney'.` | 게임이 꺼져 있거나 이름이 다름 | `uv run miney start` 후 `print(lt.players)`로 이름 확인 |
| 코드는 도는데 캐릭터가 그대로 | 다른 세계·다른 포트에 접속 | `uv run miney check`로 확인 |
| 채팅이 안 보임 | `F2`로 채팅을 숨긴 상태 | `F2`를 다시 누르기 |
| 게임을 다시 켜니 다 원래대로 | 물리 값(`speed`·`jump`·`gravity`)은 접속이 끊기면 초기화 | 정상입니다. 다만 `fly` 같은 **권한은 저장되어 남으니** `me.fly = False`로 되돌리세요 |

몇 가지는 조금 더 설명하겠습니다.

### ① "코드는 맞는데 캐릭터가 안 움직인다"

대부분 **입력 값이 이상한 경우**입니다. `me.speed = 0`이면 움직이지 않고, `me.gravity`를 아주 크게 잡으면(예: `10`) 점프해도 발끝만 들썩입니다. 먼저 현재 값을 확인하세요.

```python
print(me.speed, me.jump, me.gravity, me.fly)
```

### ② 서식 지정자를 몰라 `3.0배속`이 나온다

`float`은 항상 소수로 보입니다. 화면에 보이는 모양만 다듬고 싶다면 `f"{값:g}"` 또는 `f"{값:.0f}"`를 씁니다. **값 자체는 그대로 실수**라는 점이 중요합니다. `:g`는 "보여 주는 방식"만 바꿉니다.

### ③ `input()`에서 엔터만 쳤다

`float("")`은 `ValueError`입니다. 사용자가 빈 칸으로 엔터를 칠 수 있는 프로그램이라면 기본값을 정해 둡니다.

```python
answer = input("각성 배수(기본 3): ") or "3"
power = float(answer)
```

`or`는 빈 문자열일 때 오른쪽 값을 씁니다. (파이썬에서 빈 문자열 `""`은 `False`로 취급됩니다.)

### ④ 그래도 안 되면

```bash
uv run miney check
```

1편에서 소개한 이 명령이 서버·모드·권한을 한 번에 점검합니다. `Server`나 `Privilege` 줄이 ❌라면 원인이 거기 있습니다.

---

## 🎯 12. 연습 미션 4개

정답은 없습니다. 오류가 나도 좋습니다. **오류를 읽는 것이 이 연습의 절반**입니다.

| 미션 | 힌트 |
| --- | --- |
| 1. 무중력 체험하기 | `me.gravity = 0`으로 점프한 뒤, **내려오는 코드**를 만들어 보세요. (`me.gravity = 1`을 몇 초 뒤에 실행) |
| 2. 일출 연출 만들기 | `time_of_day`를 `0.2`에서 `0.4`까지 `0.01`씩 올리며 `time.sleep(0.2)` |
| 3. 두 명 공지하기 | `input()`을 두 번 받아 `f"...{a}님과 {b}님..."`으로 한 문장 만들기 |
| 4. 비행 토글 함수 | `def toggle_fly():` 안에서 `me.fly = not me.fly` 후 현재 상태를 채팅에 출력 |

> 💡 4번의 `not`은 `bool`을 뒤집는 연산자입니다. `True`면 `False`, `False`면 `True`. 함수로 감싸 두면 게임 중에 `toggle_fly()` 한 줄로 비행을 껐다 켤 수 있습니다.

---

## ✅ 13. 오늘 배운 것 정리

- 변수는 값의 **이름표**이고, 이름표를 붙이면 코드가 짧아지고 실험이 쉬워집니다. (`me = lt.players.miney`)
- `int`는 **속도·점프 배수**, `float`은 **중력·하루 시각**, `bool`은 **권한**, `str`은 **채팅**입니다.
- 게임 속성은 **정해진 자료형**만 받습니다. `"True"`(글자)와 `True`(참)는 다릅니다.
- f-string(`f"...{변수}..."`)은 숫자와 문장을 안전하게 붙이는 도구입니다.
- 바꾼 물리 값은 **접속이 끊기면 초기화**되지만, **비행 같은 권한은 저장되어 남습니다.** `reset.py`를 준비해 두면 마음껏 실험할 수 있습니다.

여기까지 왔다면 이제 **"내가 원하는 대로 세상을 비트는"** 단계입니다. 다음 [3편](/python/luanti-python-03-if-trap-treasure/)에서는 **좌표와 if 조건문**으로 밟으면 반응하는 발판을 만듭니다. 오늘 배운 `int`와 `float`가 좌표에서 그대로 다시 등장합니다.

파이썬 문법이 아직 낯설다면, 이 블로그의 [파이썬 문법 #01 변수·자료형·입출력](/python/python-grammar-01-variables-types-io/)을 옆에 두고 보세요. 오늘 쓴 `input()`, `type()`, f-string이 모두 그 글에 있습니다.

---

## 🔜 다음 편 예고 — 좌표와 if 조건문으로 함정·보물 발판 만들기

- 내 발 위치(`me.position`)와 발밑 블록(`y - 1` 칸) 읽기
- `if / elif / else`로 블록 이름 판별하기
- 밟으면 하늘로 튀는 **트램펄린**, 출발점으로 돌아가는 **워프**, 발이 빠지는 **함정** 발판
- 실험장을 한 번에 깔아 주는 스크립트와 실시간 감시 루프(`while True` + `Ctrl+C`)

그다음 4편에서 좌표를 `for` 반복문과 묶어 **3D 집**을 짓습니다.

---

## 🧾 참고 링크

- miney 공식 문서 — [Player (speed·jump·gravity·fly)](https://miney.readthedocs.io/en/latest/api/player.html) · [Luanti (time_of_day·chat)](https://miney.readthedocs.io/en/latest/api/Luanti.html) · [설치 안내](https://miney.readthedocs.io/en/latest/getting_started/installation.html)
- [루안티 Lua API — set_physics_override](https://api.luanti.org/class-reference/) · [플레이어 물리 설명](https://docs.luanti.org/for-creators/player-physics/)
- [루안티 기본 조작키](https://docs.luanti.org/for-players/controls/)
- [miney PyPI (0.7.0)](https://pypi.org/project/miney/)

> 본문의 API는 **miney 0.7.0 소스와 공식 문서(2026년 12월 기준)** 로 확인했습니다. `speed`·`jump`·`gravity`의 기본값은 `1`이고, `fly`는 `bool`만 받으며, `time_of_day`는 `0`~`1` 밖의 값에 `ValueError`를 냅니다. 오류 메시지 문구는 실행 환경에 따라 조금 다를 수 있으니, 값이 안 바뀔 때는 `uv run miney check`로 버전과 연결을 먼저 확인해 보세요.

> 🧱 **루안티(Luanti)로 배우는 파이썬**
> [1편 · 설치와 첫 코드](/python/luanti-python-01-getting-started/) · **2편 · 변수와 자료형** · [3편 좌표와 if 조건문 →](/python/luanti-python-03-if-trap-treasure/) · [시리즈 전체 보기](/categories/#python)
