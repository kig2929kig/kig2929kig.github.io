---
layout: single
title: "파이썬 디지털 시계 만들기: 문자로 그리는 터미널 시계"
excerpt: "터미널에서 문자만으로 돌아가는 디지털 시계를 만듭니다. 숫자 하나를 3줄×4칸 문자 조각으로 정의하고, 시간 문자열을 옆으로 이어 붙여 출력하는 원리를 설명합니다."
classes: wide
toc: true
categories: [Python]
tags: [파이썬 프로젝트, 파이썬]
description: "터미널에 글자로 숫자를 찍어 만드는 디지털 시계입니다. 3줄 버퍼로 숫자를 그리는 원리와 함께, 원문 코드의 화면 지우기·초 비교 문제를 고친 수정판을 정리했습니다."
redirect_from: ["/python project/digitClock/"]
---

터미널에서 돌아가는 **글자로 만든 디지털 시계**입니다. 큰 숫자는 이미지가 아니라 `_`, `|`, `*` 같은 문자를 이어 붙여 만듭니다.

![실행 화면](https://user-images.githubusercontent.com/47412229/196572789-45bf58e4-5655-436e-9a83-882d71f8e276.png)

```text
 __      __          __  __
|  ||__|  * |  ||__   * |  ||  |
|__| __|  * |__| __|  * |__||__|
```

## 동작 원리

핵심은 **가로 3줄짜리 버퍼**입니다.

- 숫자 하나는 3줄 × 4칸 크기의 문자 조각입니다. (예: `8`은 `" __ "`, `"|__|"`, `"|__|"`)
- 시간 문자열 `"12.34.56"`에서 한 글자씩 꺼내 해당 조각을 **3줄 버퍼에 옆으로 이어 붙입니다**.
- 문자열을 다 처리하면 버퍼 3줄을 그대로 출력합니다.

즉 "가로로 붙여서 세로로 출력"하는 방식입니다. 그래서 숫자 조각의 폭이 모두 4칸으로 같아야 세로줄이 맞습니다.

## 원문 코드

```python
from datetime import datetime
from pytz import timezone
import sys, time, os

rows = ['','','']
seconds = ""

def digit(number) :
  if number == 0 :
    rows[0] += ' __ '
    rows[1] += '|  |'
    rows[2] += '|__|'
  elif number == 1 :
    rows[0] += '    '
    rows[1] += '   |'
    rows[2] += '   |'
  elif number == 2 :
    rows[0] += ' __ '
    rows[1] += ' __|'
    rows[2] += '|__ '
  elif number == 3 :
    rows[0] += ' __ '
    rows[1] += ' __|'
    rows[2] += ' __|'
  elif number == 4 :
    rows[0] += '    '
    rows[1] += '|__|'
    rows[2] += '   |'
  elif number == 5 :
    rows[0] += ' __ '
    rows[1] += '|__ '
    rows[2] += ' __|'
  elif number == 6 :
    rows[0] += ' __ '
    rows[1] += '|__ '
    rows[2] += '|__|'
  elif number == 7 :
    rows[0] += ' __ '
    rows[1] += '   |'
    rows[2] += '   |'
  elif number == 8 :
    rows[0] += ' __ '
    rows[1] += '|__|'
    rows[2] += '|__|'
  elif number == 9 :
    rows[0] += ' __ '
    rows[1] += '|__|'
    rows[2] += ' __|'
  elif number == '.':
    rows[0] += '    '
    rows[1] += '  * '
    rows[2] += '  * '


while True :

  try :
    korea_time = datetime.now(timezone('Asia/Seoul'))
    hours = str(korea_time.hour)
    hours = hours.zfill(2)

    minutes = str(korea_time.minute)
    minutes = minutes.zfill(2)

    seconds = str(korea_time.second)
    seconds = seconds.zfill(2)

    digit(int(hours[0]))
    digit(int(hours[1]))
    digit('.')
    digit(int(minutes[0]))
    digit(int(minutes[1]))
    digit('.')
    digit(int(seconds[0]))
    digit(int(seconds[1]))

    if datetime.now(timezone('Asia/Seoul')).second != seconds :
        os.system("cls")
        print("\n".join(rows))
        print()
        print('Press Ctrl-C to quit.')
        time.sleep(0.5)
        rows = ['', '', '']

  except KeyboardInterrupt :
    print("Digital Clock, by kig2929kig.github.io")
    sys.exit() # Ctrl-C is pressed
```

## 코드 설명

### `zfill(2)`

`str(9)`는 `"9"`인데 `"09"`로 만들려면 `zfill(2)`를 씁니다. 이걸 빠뜨리면 9시 5분이 `9.5.0`처럼 자리수가 달라져 시계가 흔들립니다.

### `digit()`가 하는 일

`rows`는 함수 밖의 전역 리스트입니다. `digit()`는 여기에 **덧붙이기만** 하므로, 함수를 호출한 순서대로 글자가 옆으로 붙습니다.

### 시간대 지정

`pytz.timezone('Asia/Seoul')`로 한국 시간을 명시했습니다. 서버가 다른 시간대에 있어도 한국 시간이 나옵니다.

## 원문에서 걸리는 부분

그대로 실행해도 시계는 돌아가지만, 세 가지가 아쉽습니다.

### ① 초 비교가 항상 참이 된다

```python
seconds = str(korea_time.second)          # "07" (문자열)
if datetime.now(...).second != seconds :  # 7 (정수) != "07" (문자열) → 항상 True
```

`seconds`는 **문자열**인데 오른쪽은 **정수**입니다. 파이썬에서 `7 != "07"`은 언제나 참이므로, 이 조건은 사실상 아무것도 걸러 내지 못합니다. 그 결과 0.5초마다 화면을 지우고 다시 그려서 **깜빡임**이 생기고, 초가 바뀌는 순간을 정확히 잡지 못합니다.

해결은 초를 **정수로** 보관하고 비교하는 것입니다.

```python
last_second = None
if now.second != last_second:
    last_second = now.second
```

### ② `os.system("cls")`는 윈도우 전용

리눅스·macOS에서는 `clear`입니다. 두 환경을 모두 지원하려면 `os.name`으로 나누면 됩니다.

```python
os.system("cls" if os.name == "nt" else "clear")
```

### ③ if/elif 11개는 딕셔너리로 바꿀 수 있다

숫자마다 3줄 조각을 붙이는 구조는 표(딕셔너리)로 정리하면 훨씬 읽기 쉽습니다.

## 수정판 전체 코드

```python
import os
import sys
import time
from datetime import datetime
from zoneinfo import ZoneInfo      # 파이썬 3.9+

KST = ZoneInfo("Asia/Seoul")

DIGITS = {
    "0": (" __ ", "|  |", "|__|"),
    "1": ("    ", "   |", "   |"),
    "2": (" __ ", " __|", "|__ "),
    "3": (" __ ", " __|", " __|"),
    "4": ("    ", "|__|", "   |"),
    "5": (" __ ", "|__ ", " __|"),
    "6": (" __ ", "|__ ", "|__|"),
    "7": (" __ ", "   |", "   |"),
    "8": (" __ ", "|__|", "|__|"),
    "9": (" __ ", "|__|", " __|"),
    ".": ("    ", "  * ", "  * "),
}


def render(text):
    """'12.34.56' 같은 문자열을 3줄짜리 글자 그림으로 바꾼다."""
    rows = ["", "", ""]
    for ch in text:
        for i in range(3):
            rows[i] += DIGITS[ch][i]
    return "\n".join(rows)


def clear():
    os.system("cls" if os.name == "nt" else "clear")


def main():
    last_second = None
    try:
        while True:
            now = datetime.now(KST)
            if now.second != last_second:        # 초가 바뀔 때만 다시 그린다
                last_second = now.second
                clear()
                print(render(now.strftime("%H.%M.%S")))
                print()
                print("Press Ctrl-C to quit.")
            time.sleep(0.1)                      # 100ms마다 확인
    except KeyboardInterrupt:
        print("Digital Clock, by kig2929kig.github.io")
        sys.exit(0)


if __name__ == "__main__":
    main()
```

달라진 점을 정리하면 이렇습니다.

| 원문 | 수정판 |
|---|---|
| `if/elif` 11개 | `DIGITS` 딕셔너리 |
| 문자열과 정수 비교 | `last_second`를 정수로 보관 |
| `os.system("cls")` | 윈도우·리눅스 모두 대응 |
| `pytz` 의존 | 표준 라이브러리 `zoneinfo` |
| 0.5초 대기 | 0.1초마다 확인 |

> 💡 `zoneinfo`는 파이썬 3.9부터 표준 라이브러리입니다. 윈도우에서는 별도 `tzdata` 패키지가 필요할 수 있고, 그럴 때는 기존처럼 `pytz.timezone("Asia/Seoul")`을 써도 됩니다.

## 자주 하는 실수

- **숫자 조각의 폭이 다르다** → 세로줄이 어긋납니다. 모든 조각을 정확히 4칸으로 맞추세요.
- **`rows`를 초기화하지 않는다** → 시간이 지날수록 글자가 옆으로 계속 붙어 한 줄이 무한히 길어집니다. 그릴 때마다 새로 만드세요.
- **`print("\n".join(rows))` 대신 `print(rows)`** → 리스트가 그대로 출력됩니다.
- **터미널 폰트가 고정폭이 아니다** → 글자 폭이 제각각이라 그림이 깨집니다. Consolas, D2Coding, Menlo 같은 고정폭 글꼴을 쓰세요.
- **코랩에서 실행한다** → 코랩 출력창은 `cls`/`clear`가 먹지 않아 위로 계속 쌓입니다. 로컬 터미널에서 실행하는 편이 좋습니다.

## 응용

- 시간 대신 **남은 시간**을 표시하는 카운트다운
- `render()`에 넘기는 문자열만 바꿔서 온도계·진행률 표시
- 아스키 아트 폰트로 큰 글씨 만들기: [파이썬 아스키 아트](https://kig2929kig.github.io/잠시,멈춤/ascii_art/) 글 참고
