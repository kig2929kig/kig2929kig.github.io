---
layout: single
title: "퀵드로우 낙서를 움직이는 GIF로 저장하기 with Python"
header:
  og_image: /assets/images/quickdraw/cover-ai-doodle-test.jpg
excerpt: "퀵드로우 낙서를 움직이는 GIF 애니메이션으로 저장하는 방법. quickdraw 한 줄 저장부터 matplotlib로 직접 프레임을 그려 색·굵기를 바꾸는 법, 여러 마리 이어 붙이기, 오류 해결까지."
classes: wide
toc: true
toc_sticky: true
categories: [AI]
tags: [파이썬, 인공지능, 파이썬 프로젝트]
description: "구글 퀵드로우 낙서를 움직이는 GIF로 저장하는 방법. quickdraw의 animation.save 옵션(frame_length·loop_times), matplotlib로 프레임 직접 그리기, 여러 마리 이어 붙이기와 자주 나는 오류 해결까지."
---

> 🎨 **퀵드로우 시리즈 (전 7편)**
>
> [1편 게임 하기](/ai/quickdraw/) · [2편 데이터 불러오기](/ai/quickdraw2/) · [3편 그리기](/ai/quickdraw3/)
>
> **4편 GIF 저장** · [5편 데이터 분석](/ai/quickdraw-mosaic-analysis/)
>
> [6편 분류기](/ai/quickdraw-doodle-classifier/) · [7편 실시간 판정기](/ai/quickdraw-tkinter-canvas/)

## 먼저 결과부터

아래는 이 글의 코드로 만든 GIF입니다. 낙서가 **획이 그려지는 순서대로** 나타납니다.

![고양이 낙서 애니메이션 GIF](/assets/images/quickdraw/cat-drawing-animation.gif)

정지 이미지와 무엇이 다를까요? 정지 이미지는 **무엇을 그렸는지**만 보여 주지만, 애니메이션은 **어떤 순서로 그렸는지**를 보여 줍니다. 퀵드로우 데이터는 원래 좌표와 시간의 연속이기 때문에, 이 순서 정보가 데이터 안에 그대로 남아 있습니다. 저장만 하면 꺼낼 수 있다는 뜻입니다.

이 글에서 다루는 것:

| 하고 싶은 것 | 방법 | 난이도 |
|---|---|---|
| 완성된 그림을 파일로 저장 | `cat.image.save("my_cat.gif")` | ⭐ |
| 획이 그려지는 과정을 GIF로 저장 | `cat.animation.save("cat.gif")` | ⭐ |
| 색·굵기·배경을 내 마음대로 | matplotlib로 프레임 직접 그리기 | ⭐⭐⭐ |
| 여러 마리를 한 파일로 이어 붙이기 | PIL `save_all` + `append_images` | ⭐⭐ |

준비물은 파이썬과 두 개의 패키지뿐입니다.

```bash
pip install quickdraw pillow
```

> `quickdraw`는 내부적으로 `pillow`(이미지 처리)와 `requests`(데이터 다운로드)를 씁니다. 요즘 파이썬에는 대부분 이미 깔려 있지만, 한 번에 지정해 두면 확실합니다.

## 1. 완성된 그림 한 장 저장하기

먼저 [1편](/ai/quickdraw/)과 같은 방법으로 고양이 낙서를 하나 가져옵니다.

```python
from quickdraw import QuickDrawData

qd = QuickDrawData()
cat = qd.get_drawing("cat")

print(cat.name, cat.no_of_strokes)   # 예: cat 10
```

`cat.image`는 **PIL 이미지 객체**입니다. 그래서 PIL이 아는 확장자를 주면 그 형식으로 저장됩니다.

```python
cat.image.save("my_cat.gif")   # GIF
cat.image.save("my_cat.png")   # PNG (투명 배경이 필요할 때)
```

![my_cat.gif가 저장된 폴더](/assets/images/quickdraw/save-my-cat.png)

실행하면 파이썬 파일이 있는 폴더에 그림이 생깁니다. 흰 배경에 검은 선, 크기는 255×255 픽셀입니다.

저장하지 않고 바로 보고 싶다면 `cat.image.show()`를 씁니다. 운영체제 기본 이미지 뷰어가 열립니다. 여러 번 실행하면 매번 다른 고양이가 나오니, "이게 고양이인가?" 싶은 그림을 몇 장 모아 보는 것도 재미입니다.

## 2. 획이 그려지는 과정을 GIF로 저장하기

`quickdraw` 패키지에는 애니메이션 기능이 이미 들어 있습니다. **한 줄**이면 됩니다.

```python
cat.animation.save("my_cat_animation.gif")
```

인자는 두 개만 기억하면 됩니다.

| 인자 | 기본값 | 의미 |
|---|---|---|
| `frame_length` | `0.1` | 프레임 사이 간격(초). 작을수록 빠르게 그려짐 |
| `loop_times` | `0` | `0`이면 무한 반복, `None`이면 한 번만, `3`이면 3바퀴 |

```python
# 천천히 그리는 느낌으로, 3번만 반복
cat.animation.save("cat_slow.gif", frame_length=0.15, loop_times=3)
```

실제로 만들어 보면 첫 프레임에서 선이 하나씩 추가되는 게 보입니다. 획 수가 많은 고양이는 10~20획 정도라서, `frame_length=0.1`이면 2~4초짜리 짧은 애니메이션이 됩니다.

> **파일 크기 팁**: 기본 설정으로 만든 GIF는 보통 100KB 안쪽입니다. 블로그·메신저에 올리기 부담 없는 크기입니다. 만약 수 MB로 커진다면 프레임 수가 많은 주제(자전거, 고양이처럼 획이 많은 그림)이거나 `frame_length`를 아주 작게 준 경우입니다.

## 3. matplotlib로 직접 그리기 — 색·굵기·배경을 바꾸고 싶다면

`animation.save()`는 편하지만 **디자인을 바꿀 수 없습니다.** 흰 배경에 검은 선, 고정된 굵기입니다. 썸네일용으로 색을 넣거나, 선을 굵게 해서 보기 좋게 만들고 싶다면 matplotlib로 프레임을 직접 그리는 편이 낫습니다. [3편](/ai/quickdraw3/)에서 다룬 `FuncAnimation` 방식입니다.

```python
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
from quickdraw import QuickDrawData

qd = QuickDrawData()
cat = qd.get_drawing("cat")

FRAMES_PER_STROKE = 20      # 선 하나를 그리는 데 쓸 프레임 수
COLOR = "#1d4ed8"           # 선 색 (파란색)
LW = 4                      # 선 굵기

# (스트로크 번호, 그리는 비율) 목록을 미리 만든다
frames = []
for idx, (xs, ys) in enumerate(cat.image_data):
    for k in range(1, FRAMES_PER_STROKE + 1):
        frames.append((idx, k / FRAMES_PER_STROKE))
frames += [frames[-1]] * 10          # 마지막에 완성된 그림을 잠깐 보여주기

fig, ax = plt.subplots(figsize=(4.8, 4.8), dpi=100)
lines = [ax.plot([], [], color=COLOR, lw=LW, solid_capstyle="round")[0]
         for _ in cat.image_data]

ax.set_xlim(0, 255)
ax.set_ylim(255, 0)                  # 세로축 반전 (3편 참고)
ax.set_aspect("equal")
ax.axis("off")

def update(frame):
    idx, ratio = frame
    for i, line in enumerate(lines):
        if i < idx:
            xs, ys = cat.image_data[i]
            line.set_data(xs, ys)
        elif i == idx:
            xs, ys = cat.image_data[i]
            n = max(1, int(len(xs) * ratio))
            line.set_data(xs[:n], ys[:n])
        else:
            line.set_data([], [])
    return lines

ani = FuncAnimation(fig, update, frames=frames,
                    interval=50, blit=True, repeat=True)
ani.save("cat_blue.gif", writer="pillow", fps=15)
```

이 코드로 만든 것이 글 맨 위의 GIF입니다. 바꾸고 싶은 값은 위쪽 세 줄(`FRAMES_PER_STROKE`, `COLOR`, `LW`)과 `figsize`뿐입니다.

- `writer="pillow"` : GIF를 ffmpeg 없이 저장합니다. **mp4로 저장할 때만** ffmpeg가 필요합니다.
- `fps=15` : 초당 프레임 수. `interval`과 별개로 저장 속도를 정합니다.
- `blit=True` : 바뀐 부분만 다시 그려서 빠릅니다.

> ⚠️ `ani`를 변수에 담아 두세요. 담지 않으면 가비지 컬렉터가 애니메이션 객체를 지워 버려, 저장이 안 되거나 화면이 멈출 수 있습니다.

배경을 투명하게 만들고 싶다면 `fig.savefig(..., transparent=True)`로 프레임을 PNG로 저장한 뒤 PIL로 GIF를 조립하는 방법을 씁니다(아래 4번 코드가 그 구조입니다). 다만 GIF는 1비트 투명도만 지원해서 가장자리가 거칠어질 수 있습니다.

## 4. 여러 마리를 한 파일로 이어 붙이기

한 마리로는 심심합니다. 고양이 세 마리가 차례로 그려지는 GIF를 만들어 봅니다. 핵심은 **프레임을 모아서 마지막에 한 번에 저장**하는 것입니다.

```python
import io
import matplotlib.pyplot as plt
from PIL import Image
from quickdraw import QuickDrawData

qd = QuickDrawData()

def drawing_frames(drawing, frames_per_stroke=8, size=260, lw=7):
    """낙서 하나를 프레임 목록(PIL 이미지)으로 바꾼다."""
    frames = []
    for idx, (xs, ys) in enumerate(drawing.image_data):
        for k in range(1, frames_per_stroke + 1):
            fig, ax = plt.subplots(figsize=(size / 100, size / 100), dpi=100)
            fig.subplots_adjust(0, 0, 1, 1)          # 여백 없이 꽉 채우기
            for j, (sx, sy) in enumerate(drawing.image_data):
                if j < idx:
                    ax.plot(sx, sy, color="black", lw=lw, solid_capstyle="round")
                elif j == idx:
                    n = max(1, int(len(sx) * k / frames_per_stroke))
                    ax.plot(sx[:n], sy[:n], color="black", lw=lw, solid_capstyle="round")
            ax.set_xlim(-12, 267)                     # 가장자리가 잘리지 않게 여백
            ax.set_ylim(267, -12)
            ax.set_aspect("equal")
            ax.axis("off")
            buf = io.BytesIO()
            fig.savefig(buf, format="png", facecolor="white")   # ★ 크기를 고정
            plt.close(fig)
            buf.seek(0)
            frames.append(Image.open(buf).convert("P", palette=Image.ADAPTIVE).copy())
    return frames

all_frames = []
for _ in range(3):                       # 서로 다른 고양이 3마리
    all_frames += drawing_frames(qd.get_drawing("cat"))

all_frames[0].save("three_cats.gif", save_all=True,
                   append_images=all_frames[1:], duration=70, loop=0)
```

![고양이 세 마리가 차례로 그려지는 GIF](/assets/images/quickdraw/three-cats.gif)

포인트는 두 가지입니다.

- **`bbox_inches="tight"`를 쓰지 마세요.** 프레임마다 잘라내는 범위가 달라져서, 그림이 점점 커지거나 흔들리는 GIF가 됩니다. `fig.subplots_adjust(0, 0, 1, 1)`로 크기를 고정하는 편이 안전합니다.
- **`.convert("P")`로 팔레트 이미지로 바꿔야** GIF 크기가 작아집니다. RGB 그대로 넣으면 파일이 몇 배로 커집니다.

고양이 3마리 × 168프레임인데 결과 파일은 **48KB** 정도입니다. 선 그림이라 GIF 압축이 잘 먹습니다.

## 5. 자주 겪는 오류와 해결

- **`FileNotFoundError: [Errno 2] No such file or directory: 'cat.mp4'` / ffmpeg 관련 오류**
  GIF는 `writer="pillow"`, mp4는 ffmpeg가 필요합니다. 이 실습은 GIF만 쓰므로 `writer="pillow"`를 지정하면 해결됩니다.

- **GIF가 한 장짜리 정지 이미지처럼 보인다**
  `frames` 목록이 비었거나 길이가 1인 경우입니다. 획이 하나뿐인 낙서(예: `line`)에 `frames_per_stroke`를 작게 주면 실제로 1~2프레임만 생깁니다. `FRAMES_PER_STROKE`를 키우고 `frames` 길이를 출력해 확인하세요.

- **애니메이션이 반복되지 않는다**
  matplotlib은 `repeat=True`, PIL로 직접 저장할 때는 `loop=0`입니다. 둘은 서로 다른 옵션이니 저장 경로에 맞는 쪽을 지정해야 합니다.

- **첫 실행이 느리다**
  데이터 파일을 내려받는 중입니다(고양이 약 20MB). 두 번째부터는 `./.quickdrawcache` 캐시를 씁니다.

- **첫 프레임이 하얗게만 나온다**
  첫 스트로크는 좌표가 수십 개뿐이라 1프레임에서는 점 하나 수준입니다. `frames` 맨 앞에 빈 프레임을 몇 개 넣으면 시작이 자연스러워집니다.

## 6. 이걸로 무엇을 더 할 수 있을까

- **라즈베리파이 액자**: 낙서 애니메이션을 매일 새로 받아 전자 액자에 띄우기. ([라즈베리파이 시리즈](/categories/#linux)와 잘 맞습니다)
- **낙서 일기**: 하루에 하나씩 그린 그림을 GIF로 남겨 한 달치를 이어 붙이기
- **블로그 썸네일**: 글 주제와 맞는 낙서를 움직이는 이미지로 넣기
- **데이터 탐색**: 같은 '고양이'라도 획 순서가 얼마나 다른지 눈으로 비교하기

## 자주 묻는 질문(FAQ)

**Q. GIF 말고 mp4로 저장할 수 있나요?**
A. 됩니다. `ani.save("cat.mp4", writer="ffmpeg")`처럼 쓰면 되지만, ffmpeg가 설치되어 있어야 합니다. 블로그나 메신저 공유용이라면 호환성이 좋은 GIF가 무난합니다.

**Q. 저장한 그림이 실제로 그린 순서와 같나요?**
A. 같습니다. 퀵드로우 데이터는 획의 순서와 좌표를 그대로 저장합니다. `drawing.image_data`의 순회 순서가 곧 사람이 그린 순서입니다.

**Q. 애니메이션 속도를 조절하려면요?**
A. `animation.save()`는 `frame_length`(초), matplotlib은 `fps`(초당 프레임 수)와 `interval`을 조절합니다. 값을 두 배로 하면 두 배 느려집니다.

**Q. GIF가 너무 커서 업로드가 안 됩니다.**
A. 세 가지를 줄이면 됩니다. ① `figsize`를 작게(예: 3×3인치), ② `FRAMES_PER_STROKE`를 작게(8~10), ③ `duration`을 길게. 실제로 260px·168프레임 GIF가 50KB 정도이니, 그보다 커진다면 팔레트 변환(`convert("P")`)을 빠뜨렸을 가능성이 큽니다.

**Q. 회사·학교 컴퓨터라 pip 설치가 안 됩니다.**
A. 구글 코랩에서 실행해도 됩니다. 셀 맨 앞에 `!pip install quickdraw`를 넣고, 저장한 GIF는 왼쪽 파일 탭에서 내려받으면 됩니다.

| 편 | 다루는 것 |
|---|---|
| [1편](/ai/quickdraw/) | 게임 하는 법, AI 원리, 데이터셋 소개 |
| [2편](/ai/quickdraw2/) | `QuickDrawDataGroup`으로 낙서 묶음 다루기 |
| [3편](/ai/quickdraw3/) | matplotlib로 그리기, 좌표 뒤집힘, 애니메이션 반복 |
| **4편 (이 글)** | 낙서를 움직이는 GIF 애니메이션으로 저장 |
| [5편](/ai/quickdraw-mosaic-analysis/) | 낙서 100장 모자이크, 인식률·획 수 데이터 분석 |
| [6편](/ai/quickdraw-doodle-classifier/) | 데이터로 손그림 분류기 학습시키기 |

---

> **데이터 출처** — 이 글의 손그림 데이터는 [Google Creative Lab — Quick, Draw! Dataset](https://github.com/googlecreativelab/quickdraw-dataset){:target="_blank"} ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/){:target="_blank"})을 활용했습니다.

