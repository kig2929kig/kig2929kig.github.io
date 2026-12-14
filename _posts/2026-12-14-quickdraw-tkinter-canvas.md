---
layout: single
title: "퀵드로우 손그림 실시간 판정기 만들기 — tkinter 캔버스에 AI 붙이기"
header:
  og_image: /assets/images/quickdraw/tkinter-canvas-prediction.png
excerpt: "6편에서 numpy로 학습한 손그림 분류기(정확도 83%)에 tkinter 그림판을 붙여, 그리는 순간 Top-3 확률이 올라가는 판정기를 만듭니다. 280×280 캔버스를 28×28로 바꾸는 전처리 4단계와, 여기서 대부분이 틀리는 함정 5가지를 실측 그래프로 정리했습니다."
description: "퀵드로우 6편의 numpy MLP(정확도 83%)에 tkinter 캔버스를 붙여 손그림을 그리는 즉시 Top-3 확률로 판정하는 앱을 만듭니다. 클래스 8개, 280x280 캔버스를 28x28로 바꾸는 전처리(반전·여백 자르기·26px·가운데), 그리고 반전·상자 크기·여백·선 굵기 함정을 실측 수치로 비교합니다."
classes: wide
toc: true
toc_sticky: true
categories: [AI]
tags: [인공지능, 파이썬, 파이썬 프로젝트]
---

> 🎨 **퀵드로우 시리즈 (전 7편)**
>
> [1편 게임 하기](/ai/quickdraw/) · [2편 데이터 불러오기](/ai/quickdraw2/) · [3편 그리기](/ai/quickdraw3/)
>
> [4편 GIF 저장](/ai/quickdraw-gif-animation/) · [5편 데이터 분석](/ai/quickdraw-mosaic-analysis/)
>
> [6편 분류기](/ai/quickdraw-doodle-classifier/) · **7편 실시간 판정기**

## 먼저 결과부터

[6편](/ai/quickdraw-doodle-classifier/)에서 numpy만으로 손그림 분류기를 학습시켜 **82.5%** 를 얻었습니다. 그런데 그 모델은 **데이터셋 이미지를 넣어야만** 동작했습니다. 내가 마우스로 그린 그림을 넣을 방법이 없었던 겁니다. 이번 글은 그 마지막 조각입니다. **tkinter 캔버스에 선을 그으면, 그리는 도중에 판정 결과가 바뀝니다.**

![퀵드로우 손그림 실시간 판정 결과 — 캔버스에 그린 그림, 28×28 모델 입력, Top-3 확률](/assets/images/quickdraw/tkinter-canvas-prediction.png)

| 항목 | 값 |
|---|---|
| 그리는 판 | tkinter 캔버스 **280×280**, 붓 굵기 14px |
| 모델 입력 | **28×28 = 784픽셀**, 0~1 정규화 |
| 모델 | 6편의 은닉층 128 MLP (가중치 파일 **370KB**) |
| 테스트 정확도 | **83.0%** (8클래스, 3,200장, 시드 42) |
| 판정에 걸리는 시간 | 전처리 0.38ms + 추론 **0.015ms** |
| 내가 그린 낙서 8장 | **6장 정답** (틀린 2장은 아래에서 분석) |

표의 마지막 줄이 이 글의 핵심입니다. 데이터셋에서 83%였던 모델이 **내 그림에서는 8장 중 6장**을 맞혔습니다. 나머지 2장이 왜 틀렸는지가 이 글에서 가장 배울 게 많은 부분입니다.

> 이 글의 그림은 모두 **이 글을 쓰면서 실제로 계산한 결과**입니다. 다만 글을 쓴 환경(리눅스 서버)에는 tkinter 창을 띄울 수 있는 라이브러리가 없어서, **앱 안의 전처리·추론 함수를 그대로 불러 실행해 검증**했습니다. 첫 번째 그림의 왼쪽 280×280 낙서는 캔버스에 그리는 상황을 Pillow로 똑같이 재현한 것이고, 가운데 28×28과 오른쪽 확률 막대는 **앱에 들어 있는 그 함수로 계산한 실제 값**입니다.

## 1. 준비 — 6편 모델을 파일로 갖고 있기

판정기는 **학습을 하지 않습니다.** 6편에서 저장한 `doodle_model.npz`를 불러와 추론만 합니다. 학습 자체는 1~2분이면 끝나지만, 앱을 켤 때마다 학습할 수는 없으니까요.

6편 1절의 코드로 주제 8개의 `.npy`를 이미 받아 두었다면, 아래 코드로 같은 모델을 다시 만들 수 있습니다(6편 3절 MLP 부분을 그대로 옮긴 것입니다).

```python
import numpy as np

CLASSES = ["cat", "dog", "apple", "airplane", "bicycle", "sun", "umbrella", "fish"]
rng = np.random.default_rng(42)

X, y = [], []
for i, c in enumerate(CLASSES):
    a = np.load(f"{c}.npy", mmap_mode="r")[:2000]        # 주제당 2,000장
    X.append(np.asarray(a, dtype=np.float32) / 255.0)    # 0~1 정규화
    y.append(np.full(2000, i))
X, y = np.vstack(X), np.concatenate(y)

tr, te = [], []
for i in range(8):
    idx = np.where(y == i)[0]
    rng.shuffle(idx)
    tr.append(idx[:1600])
    te.append(idx[1600:])
tr, te = np.concatenate(tr), np.concatenate(te)
Xtr, Xte, ytr, yte = X[tr], X[te], y[tr], y[te]

def softmax(z):
    z = z - z.max(axis=1, keepdims=True)
    e = np.exp(z)
    return e / e.sum(axis=1, keepdims=True)

Ytr = np.zeros((len(ytr), 8), dtype=np.float32)
Ytr[np.arange(len(ytr)), ytr] = 1

H = 128
W1 = (rng.standard_normal((784, H)) * np.sqrt(2 / 784)).astype(np.float32)
b1 = np.zeros(H, dtype=np.float32)
W2 = (rng.standard_normal((H, 8)) * np.sqrt(2 / H)).astype(np.float32)
b2 = np.zeros(8, dtype=np.float32)
mom = [np.zeros_like(v) for v in (W1, b1, W2, b2)]

for epoch in range(24):
    perm = rng.permutation(len(Xtr))
    for s in range(0, len(Xtr), 128):
        i = perm[s:s + 128]
        xb, yb = Xtr[i], Ytr[i]

        z1 = xb @ W1 + b1
        a1 = np.maximum(z1, 0)                  # ReLU
        p = softmax(a1 @ W2 + b2)

        g = (p - yb) / len(i)
        gW2 = a1.T @ g + 1e-4 * W2
        gb2 = g.sum(axis=0)
        ga1 = (g @ W2.T) * (z1 > 0)
        gW1 = xb.T @ ga1 + 1e-4 * W1
        gb1 = ga1.sum(axis=0)

        for m, gr, w in zip(mom, (gW1, gb1, gW2, gb2), (W1, b1, W2, b2)):
            m[...] = 0.9 * m - 0.2 * gr
            w += m

acc = (softmax(np.maximum(Xte @ W1 + b1, 0) @ W2 + b2).argmax(1) == yte).mean()
print(f"정확도: {acc * 100:.1f}%")            # 정확도: 83.0% (6편은 82.5%)

np.savez_compressed("doodle_model.npz", W1=W1, b1=b1, W2=W2, b2=b2)
```

```text
정확도: 83.0%
저장 파일: doodle_model.npz 370.8KB  (W1 784×128, b1 128, W2 128×8, b2 8)
```

6편은 82.5%, 이번에 다시 학습한 결과는 83.0%입니다. 초기 가중치와 미니배치 순서가 같아도 행렬곱 라이브러리(numpy가 쓰는 BLAS) 버전에 따라 마지막 자리가 달라져서, **±0.5%p 정도는 같은 모델**로 봐도 됩니다. 중요한 것은 이 파일 하나로 추론이 된다는 점입니다. **370KB**면 블로그에 올리고, USB에 담고, 카톡으로 보낼 수 있는 크기입니다.

## 2. 앱 전체 코드

`quickdraw_app.py`로 저장하고 `doodle_model.npz`와 같은 폴더에서 `python quickdraw_app.py`로 실행합니다. 준비물은 `numpy`, `Pillow` 두 개이고 tkinter는 파이썬에 기본 포함입니다.

```python
"""내 손그림 실시간 판정기 — tkinter + 6편 numpy MLP"""
import tkinter as tk
from tkinter import font as tkfont

import numpy as np
from PIL import Image, ImageDraw, ImageTk

try:                      # Pillow 9.1 미만이면 옛 이름을 쓴다
    RESAMPLE = Image.Resampling.LANCZOS
except AttributeError:
    RESAMPLE = Image.LANCZOS

CANVAS = 280        # 그리는 판 크기
BRUSH = 14          # 붓 굵기
MODEL = "doodle_model.npz"
KO = ["고양이", "강아지", "사과", "비행기", "자전거", "해", "우산", "물고기"]


def softmax(z):
    z = z - z.max(axis=1, keepdims=True)
    e = np.exp(z)
    return e / e.sum(axis=1, keepdims=True)


class Judge:
    """6편에서 저장한 npz 가중치로 추론만 하는 클래스"""

    def __init__(self, path=MODEL):
        w = np.load(path)
        self.W1, self.b1 = w["W1"], w["b1"]
        self.W2, self.b2 = w["W2"], w["b2"]

    def predict(self, x):                       # x: (1, 784), 0~1
        a1 = np.maximum(x @ self.W1 + self.b1, 0)
        return softmax(a1 @ self.W2 + self.b2)[0]


def to_model_input(img, box=26):
    """캔버스 이미지(PIL 'L', 흰 바탕 255 · 검은 선 0) → 퀵드로우 형식 (1,784)"""
    ink = 255 - np.asarray(img, dtype=np.uint8)              # ① 선을 큰 값으로 뒤집기
    ys, xs = np.nonzero(ink > 40)
    if len(xs) == 0:                                         # 아직 아무것도 안 그렸다
        return None
    ink = ink[ys.min():ys.max() + 1, xs.min():xs.max() + 1]  # ② 여백 잘라내기
    h, w = ink.shape
    s = box / max(h, w)                                      # ③ 긴 변을 26px에 맞추기
    small = Image.fromarray(ink).resize(
        (max(1, round(w * s)), max(1, round(h * s))),
        RESAMPLE)
    out = Image.new("L", (28, 28), 0)                        # ④ 28×28 가운데에 붙이기
    out.paste(small, ((28 - small.width) // 2, (28 - small.height) // 2))
    return np.asarray(out, dtype=np.float32).reshape(1, 784) / 255.0


class App:
    def __init__(self, root):
        self.judge = Judge()
        self.image = Image.new("L", (CANVAS, CANVAS), 255)
        self.pen = ImageDraw.Draw(self.image)
        self.last = None

        big = tkfont.Font(size=22, weight="bold")
        root.title("내 손그림 판정기")

        self.canvas = tk.Canvas(root, width=CANVAS, height=CANVAS, bg="white",
                                cursor="pencil", highlightthickness=1,
                                highlightbackground="#888")
        self.canvas.grid(row=0, column=0, rowspan=3, padx=12, pady=12)
        self.canvas.bind("<Button-1>", self.start)
        self.canvas.bind("<B1-Motion>", self.paint)
        self.canvas.bind("<ButtonRelease-1>", self.paint)

        self.headline = tk.Label(root, text="그려 보세요", font=big, width=12)
        self.headline.grid(row=0, column=1, sticky="w", padx=(0, 12))

        self.preview = tk.Label(root, text="모델이 보는 28×28")
        self.preview.grid(row=1, column=1, sticky="n")
        self.bars = tk.Canvas(root, width=240, height=110, highlightthickness=0)
        self.bars.grid(row=2, column=1, sticky="n")

        tk.Button(root, text="지우기", command=self.clear).grid(
            row=3, column=0, columnspan=2, pady=(0, 12), ipadx=20)

    # --- 그리기 ---
    def start(self, e):
        self.last = (e.x, e.y)
        self.dot(e.x, e.y)

    def paint(self, e):
        if self.last is None:
            self.last = (e.x, e.y)
        x0, y0 = self.last
        self.canvas.create_line(x0, y0, e.x, e.y, width=BRUSH, fill="#111",
                                capstyle=tk.ROUND, smooth=True)
        self.pen.line([x0, y0, e.x, e.y], fill=0, width=BRUSH, joint="curve")
        self.dot(e.x, e.y)
        self.last = (e.x, e.y)
        self.judge_now()

    def dot(self, x, y):
        r = BRUSH / 2
        self.canvas.create_oval(x - r, y - r, x + r, y + r, fill="#111", outline="")
        self.pen.ellipse([x - r, y - r, x + r, y + r], fill=0)

    # --- 판정 ---
    def judge_now(self):
        x = to_model_input(self.image)
        if x is None:
            return
        self.show_input(x)
        p = self.judge.predict(x)
        order = p.argsort()[::-1][:3]
        self.headline.config(text=f"{KO[order[0]]}  {p[order[0]] * 100:.0f}%")
        self.bars.delete("all")
        for i, k in enumerate(order):
            y = 8 + i * 34
            self.bars.create_text(0, y, text=f"{KO[k]}", anchor="nw", font=("", 11))
            self.bars.create_rectangle(66, y, 66 + 150 * p[k], y + 22,
                                       fill="#2f6fd0", outline="")
            self.bars.create_text(222, y, text=f"{p[k] * 100:.0f}%", anchor="nw",
                                  font=("", 11))

    def show_input(self, x):
        im = Image.fromarray((x.reshape(28, 28) * 255).astype(np.uint8))
        self.photo = ImageTk.PhotoImage(im.resize((112, 112), Image.NEAREST))
        self.preview.config(image=self.photo, text="")

    def clear(self):
        self.canvas.delete("all")
        self.image = Image.new("L", (CANVAS, CANVAS), 255)
        self.pen = ImageDraw.Draw(self.image)
        self.last = None
        self.headline.config(text="그려 보세요")
        self.bars.delete("all")
        self.preview.config(image="", text="모델이 보는 28×28")


if __name__ == "__main__":
    root = tk.Tk()
    root.configure(bg="#f4f4f4")
    App(root)
    root.mainloop()
```

코드의 뼈대는 단순합니다.

- **캔버스 두 개를 동시에 쓴다.** 화면에 보이는 것은 `tk.Canvas`이고, 판정에 쓰는 것은 **PIL 이미지**(`self.image`)입니다. `tk.Canvas`는 픽셀을 꺼낼 방법이 없기 때문에, 같은 좌표로 두 곳에 동시에 그립니다.
- **마우스가 움직일 때마다 판정한다.** `<B1-Motion>` 이벤트마다 `judge_now()`가 불리고, 그 안에서 전처리+추론이 0.4ms 만에 끝납니다. 1초에 2,000번 해도 되는 속도라 "실시간"이 자연스럽게 됩니다.
- **모델은 `Judge` 클래스 하나로 분리한다.** 나중에 CNN으로 바꾸면 이 클래스만 갈아 끼우면 됩니다.

## 3. 핵심은 전처리 — 캔버스 280×280을 28×28로

모델은 **28×28 흰 바탕에 검은 선, 선이 밝은 값**인 입력만 압니다. 캔버스는 **280×280 흰 바탕에 검은 선, 선이 어두운 값**입니다. 이 차이를 그대로 두면 아무리 좋은 모델도 못 맞힙니다. `to_model_input()`이 하는 일이 네 단계입니다.

| 단계 | 하는 일 | 왜 필요한가 |
|---|---|---|
| ① 반전 | `255 - 픽셀값` | 퀵드로우 데이터는 **선이 큰 값**(선=255, 바탕=0)입니다. 캔버스는 반대입니다. |
| ② 여백 자르기 | 선이 있는 부분만 잘라내기 | 그림이 구석에 작게 있어도 모델은 "가운데 큰 그림"만 봤습니다. |
| ③ 26px 맞추기 | 긴 변을 26px로 축소 | 퀵드로우 데이터의 **모든 그림이 긴 변 26px**입니다(아래에서 설명). |
| ④ 가운데 놓기 | 28×28 한가운데에 붙이기 | 데이터가 모두 가운데 정렬되어 있습니다. |

### ③번이 왜 20px이 아니라 26px인가

6편 글에는 "그림의 내용 영역을 **20×20 상자**에 맞춰 가운데 놓은 형태"라고 적었습니다. 그런데 이번에 데이터셋을 직접 재 보니 **틀린 설명**이었습니다. 6편에서는 데이터셋 이미지만 넣었기 때문에 이 오류가 드러나지 않았습니다.

```python
import numpy as np
for c in ["cat", "dog", "apple", "airplane", "bicycle", "sun", "umbrella", "fish"]:
    a = np.asarray(np.load(f"{c}.npy", mmap_mode="r")[2000:3000], dtype=np.float32) / 255.0
    ext = []
    for im in a.reshape(-1, 28, 28):
        ys, xs = np.nonzero(im > 0.2)
        ext.append(max(xs.max() - xs.min() + 1, ys.max() - ys.min() + 1))
    ext = np.array(ext)
    print(c, "긴 변 중앙값", np.median(ext), "10%", np.percentile(ext, 10), "90%", np.percentile(ext, 90))
```

```text
cat 긴 변 중앙값 26.0 10% 26.0 90% 26.0
dog 긴 변 중앙값 26.0 10% 26.0 90% 26.0
... (8개 주제 모두 26.0)
```

1,000장씩 8,000장을 재 보면 **98.9%(7,911장)가 정확히 26px**이고, 나머지도 22~26px입니다. 퀵드로우 비트맵은 그림을 **26px 상자**에 맞춰 28×28 가운데에 넣어 만들어져 있습니다. 가운데 좌표를 재 보면 13.5로 정확히 중앙이고, 1px씩 여백이 남는 구조입니다. 20×20은 MNIST 숫자 이미지의 관례인데, 그걸 그대로 옮겨 적은 것이었습니다.

이 차이가 얼마나 큰지 직접 재 봤습니다. 데이터셋 이미지를 280×280 캔버스에 그린 것처럼 키운 뒤, 상자 크기만 바꿔서 같은 변환을 하고 정확도를 쟀습니다(주제당 30장, 240장).

![전처리에서 그림을 몇 px 상자에 맞추느냐에 따른 정확도 — 20px는 35%, 26px는 82%](/assets/images/quickdraw/quickdraw-input-size-sweep.png)

| 맞추는 상자 | 18px | 20px | 22px | 24px | **26px** | 28px |
|---|---|---|---|---|---|---|
| 정확도 | 23% | 35% | 50% | 74% | **82%** | 76% |

**상자 크기 하나로 정확도가 35%에서 82%까지 갑니다.** 모델은 그대로인데 말이죠. 전처리가 "부가 작업"이 아니라 모델의 절반이라는 걸 보여 주는 그래프입니다. 28px(여백 없이 꽉 채우기)도 76%로 조금 떨어지는데, 데이터에 원래 있던 1px 여백을 없애 버리면 그림이 살짝 커져서 분포에서 벗어나기 때문입니다.

## 4. 실제로 제가 밟은 함정 5가지

전처리를 조금만 어긋나게 하면 **같은 모델이 완전히 다른 답**을 냅니다. 아래는 사과 낙서 하나를 다섯 가지 방식으로 넣어 본 결과입니다. 왼쪽이 정상, 나머지 네 개가 실제로 제가 처음에 저질렀던 실수들입니다.

![전처리·붓 굵기 함정 5가지 — 올바름(사과 100%), 20px(해 99%), 여백 안 자름(해 99%), 반전 안 함(강아지 100%), 얇은 선(자전거가 해 100%)](/assets/images/quickdraw/quickdraw-preprocess-traps.png)

### 함정 1. 반전을 안 하면 — 사과가 강아지 100%

캔버스는 **흰 바탕(255)에 검은 선(0)** 입니다. 그대로 0~1로 나누면 **바탕이 1, 선이 0**이 됩니다. 모델이 학습한 것은 정확히 반대입니다. 결과는 사과 → **강아지 100%**. 확률이 100%로 나오는 게 무서운 점입니다. **틀렸는데 확신에 차 있습니다.**

반전은 한 줄이면 됩니다.

```python
ink = 255 - np.asarray(img, dtype=np.uint8)
```

### 함정 2. 20px에 맞추면 — 사과가 해 99%

3절에서 본 그대로입니다. 6편 글의 조언(20×20)을 그대로 따라 하면 정확도가 **35%** 로 떨어집니다. `box=20`을 `26`으로 바꾸는 것만으로 82%가 됩니다.

### 함정 3. 여백을 안 자르면 — 사과가 해 99%

`280 → 28`로 통째로 줄이면 그림이 화면의 일부만 차지합니다. 모델이 본 적 없는 "작고 한쪽에 치우친 그림"이 됩니다. 여백 자르기 + 가운데 정렬이 **그림의 위치와 크기를 흡수**해 주기 때문에, 사용자가 어디에 크게 그리든 같은 판정이 나옵니다.

```python
ys, xs = np.nonzero(ink > 40)                       # 선이 있는 픽셀
ink = ink[ys.min():ys.max() + 1, xs.min():xs.max() + 1]   # 그 부분만 잘라낸다
```

### 함정 4. 선이 너무 가늘면 — 자전거가 해 100%

캔버스에서 3px로 얇게 그리면 280→26으로 줄어들 때 **0.4px**이 됩니다. 28×28에서는 점선처럼 끊깁니다. 같은 낙서 8장을 굵기만 바꿔 판정해 봤습니다.

| 붓 굵기 | 3px | 4px | 6px | **14px** |
|---|---|---|---|---|
| 8장 중 정답 | 4장 | 5장 | 5장 | **6장** |

얇게 그린 자전거는 **해 100%**, 강아지는 **해 98.8%** 가 됩니다. 굵기는 8~18px 사이에서는 결과가 거의 같았으니, **10px 이상**으로 잡으면 됩니다. 코드에서는 `BRUSH = 14`입니다. 캔버스가 280px이므로, 28×28로 줄이면 약 1.4px — 데이터셋의 선 굵기와 비슷해집니다.

### 함정 5. tkinter와 PIL을 따로 그리면 어긋난다

화면(`tk.Canvas`)과 판정용 이미지(PIL)는 **별개**입니다. 한쪽만 갱신하면 "보이는 그림"과 "판정하는 그림"이 달라집니다. 그래서 `paint()`는 두 곳에 **같은 좌표·같은 굵기**로 그립니다. 좌표계는 둘 다 왼쪽 위가 (0,0), 아래로 갈수록 y가 커지는 방식이라 뒤집을 필요가 없습니다. (3편에서 본 matplotlib의 y축 뒤집힘과 헷갈리지 마세요.)

```python
self.canvas.create_line(x0, y0, e.x, e.y, width=BRUSH, fill="#111",
                        capstyle=tk.ROUND, smooth=True)      # 화면
self.pen.line([x0, y0, e.x, e.y], fill=0, width=BRUSH, joint="curve")  # 판정용
self.dot(e.x, e.y)     # PIL의 line은 끝이 네모라, 점을 찍어 둥글게 메운다
```

## 5. 실제로 그려서 판정해 본 결과

제가 만든 낙서 8장(주제마다 하나씩)을 앱과 같은 함수로 판정한 결과입니다. 이 8장은 손으로 그린 실사가 아니라, **캔버스에 그리는 상황을 좌표로 재현한 시뮬레이션 낙서**입니다(첫 번째 그림의 왼쪽 열에 그중 4장이 있습니다).

| 그린 것 | 1위 | 2위 | 결과 |
|---|---|---|---|
| 고양이 | 고양이 100% | 해 0.0% | O |
| **강아지** | **고양이 93%** | 물고기 6.6% | **X** |
| 사과 | 사과 100% | 강아지 0.0% | O |
| **비행기** | **우산 57%** | 비행기 30.2% | **X** |
| 자전거 | 자전거 100% | 강아지 0.0% | O |
| 해 | 해 100% | 강아지 0.0% | O |
| 우산 | 우산 100% | 비행기 0.0% | O |
| 물고기 | 물고기 100% | 비행기 0.0% | O |

**8장 중 6장.** 8지선다이므로 찍으면 12.5%인 걸 생각하면 잘하는 편입니다. 그런데 6편의 혼동 행렬을 기억하시나요? **6편에서도 오답의 대부분이 고양이↔강아지**였습니다. 캔버스에 직접 그려도 똑같은 곳에서 틀립니다. 데이터셋 이미지를 판정하든 내 그림을 판정하든 **모델의 약점은 그대로**라는 뜻입니다.

두 번째 오답인 비행기는 좀 더 재미있습니다. 제가 그린 비행기는 동체가 가로로 길고 날개가 위아래로 뻗은 모양인데, 모델은 이걸 **우산 57%** 로 봤습니다. 2순위는 비행기 30.2%였습니다. 28×28로 줄이면 동체(가로선)와 날개(대각선)만 남아 우산 천과 자루처럼 보이는 겁니다.

### 확률을 그대로 믿으면 안 되는 이유

표를 보면 맞힌 것도 틀린 것도 **100%** 가 많습니다. softmax는 "모른다"를 잘 표현하지 못합니다. 정확도 83%짜리 모델이 100%라고 말하는 것은 **과신(overconfidence)** 입니다. 실시간 앱에서는 이렇게 쓰는 게 좋습니다.

- 1위 확률이 **70% 미만이면** "잘 모르겠어요"로 표시한다
- Top-3를 항상 같이 보여 준다 (지금 앱이 그렇게 되어 있습니다)
- 학습할 때 정답을 살짝 섞는 **레이블 스무딩**을 넣으면 확률이 부드러워진다

## 6. 확률이 안 올라갈 때 확인 순서

실제로 이 앱을 만들면서 순서대로 막혔던 지점들입니다. 같은 증상이면 이 순서로 보세요.

| 증상 | 원인 | 확인 |
|---|---|---|
| 늘 "해"만 나온다 | 반전 누락 / 여백 미처리 | 캔버스를 흰 바탕·검은 선으로 두고 `255 - x`를 넣었는지 |
| 정확도가 30%대 | 그림을 20px에 맞춤 | `box=26`으로 (3절) |
| 얇게 그리면 엉뚱한 답 | 축소할 때 선이 끊김 | `BRUSH`를 10px 이상으로 |
| 창이 안 뜬다 | tkinter 미설치 | 아래 FAQ |
| 판정이 너무 느리다 | 매 이벤트마다 전체를 다시 그림 | 지금 코드는 0.4ms라 문제없음. 느리면 `<B1-Motion>` 대신 `<ButtonRelease-1>`에서만 판정 |

## 자주 묻는 질문(FAQ)

**Q. `ModuleNotFoundError: No module named 'tkinter'` 가 납니다.**
A. tkinter는 파이썬에 들어 있지만 리눅스에서는 따로 설치해야 합니다. 우분투·데비안은 `sudo apt install python3-tk`, 페도라는 `sudo dnf install python3-tkinter`입니다. 윈도우는 파이썬 설치 화면에서 **tcl/tk and IDLE**이 체크되어 있어야 하고, 빠졌다면 설치 프로그램을 다시 실행해 `Modify`로 추가하면 됩니다. 맥은 python.org 설치본에 포함되어 있습니다.

**Q. `ImportError: libtk8.6.so: cannot open shared object file` 이 납니다.**
A. 파이썬은 있는데 tk 라이브러리가 없는 상태입니다(제가 이 글을 쓴 서버가 그랬습니다). 위 명령으로 `python3-tk`를 설치하면 해결됩니다. 서버·도커처럼 화면이 없는 환경이라면 어차피 창을 띄울 수 없으니, 이 글의 `to_model_input()`과 `Judge`만 떼어 내 검증용으로 쓰면 됩니다(제가 그렇게 했습니다).

**Q. 한글이 네모(□)로 보입니다.**
A. tkinter는 OS 폰트를 쓰므로 보통은 그냥 나옵니다. 리눅스에서만 한글 폰트가 없을 때 깨지니 `sudo apt install fonts-nanum` 후 다시 실행하세요.

**Q. 웹 페이지에서 하고 싶습니다.**
A. tkinter 대신 HTML `<canvas>`를 쓰고, 같은 전처리를 JavaScript로 옮기면 됩니다. 판정은 두 가지 방법이 있습니다. ① 784×128 행렬곱은 자바스크립트로도 금방이라 가중치를 JSON으로 내보내 브라우저에서 계산, ② 모델을 ONNX로 변환해 `onnxruntime-web`으로 실행. 이 시리즈를 더 이어 간다면 다음 후보입니다.

**Q. 정확도를 더 올리려면?**
A. 6편 6절의 표와 같습니다. **CNN**이 가장 큰 폭(같은 데이터로 90%대 중반 기대)이고, 그다음이 데이터 늘리기입니다. 다만 이 앱처럼 실시간으로 쓰려면 28×28 입력을 64×64로 올리는 것도 효과가 있습니다. 280×280 캔버스를 28×28로 줄이는 과정에서 **선 굵기 정보가 사라지는 것**이 현재 구조의 가장 큰 손실이기 때문입니다.

## 정리 — 6편까지 만든 것과 7편에서 붙인 것

| 편 | 다루는 것 |
|---|---|
| [1편](/ai/quickdraw/) | 게임 하는 법, AI 원리, 데이터셋 소개 |
| [2편](/ai/quickdraw2/) | `QuickDrawDataGroup`으로 낙서 묶음 다루기 |
| [3편](/ai/quickdraw3/) | matplotlib로 그리기, 좌표 뒤집힘, 애니메이션 |
| [4편](/ai/quickdraw-gif-animation/) | 낙서를 움직이는 GIF 애니메이션으로 저장 |
| [5편](/ai/quickdraw-mosaic-analysis/) | 낙서 100장 모자이크, 인식률·획 수 데이터 분석 |
| [6편](/ai/quickdraw-doodle-classifier/) | 데이터로 손그림 분류기 학습시키기(numpy만으로 82.5%) |
| **7편 (이 글)** | 그 분류기에 tkinter 그림판을 붙여 실시간 판정기로 |

1편에서 "AI는 내 낙서를 알아볼까?"라고 물었습니다. 6편에서 데이터로 모델을 만들었고, 7편에서 **내 손으로 그린 그림**을 그 모델에 넣었습니다. 답은 "8장 중 6장은 알아본다, 고양이와 강아지는 헷갈린다"였습니다. 게임에서 우리가 느끼는 그 답답함이 어디서 오는지, 이제 코드로 설명할 수 있게 됐습니다.

---

> **데이터 출처** — 이 글의 손그림 데이터는 [Google Creative Lab — Quick, Draw! Dataset](https://github.com/googlecreativelab/quickdraw-dataset){:target="_blank"} ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/){:target="_blank"})을 활용했습니다.
