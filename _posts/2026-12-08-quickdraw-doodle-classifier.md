---
layout: single
title: "퀵드로우 데이터로 손그림 분류기 만들기 — numpy만으로 82.5%"
header:
  og_image: /assets/images/quickdraw/confusion-matrix.png
excerpt: "구글 퀵드로우 데이터로 손그림 분류기를 직접 학습시킵니다. 카테고리 8개, 1만 2천 장으로 softmax 회귀 75.5%, 은닉층 하나짜리 MLP 82.5%까지 올리고 혼동 행렬로 한계를 확인합니다."
classes: wide
toc: true
toc_sticky: true
categories: [AI]
tags: [인공지능, 파이썬, 데이터 분석]
description: "구글 퀵드로우 데이터셋(numpy_bitmap 28x28)으로 손그림 분류기를 numpy만으로 구현합니다. 8개 주제 1만2천 장 학습, softmax 회귀 75.5%에서 은닉층 1개 MLP 82.5%까지. 혼동 행렬과 카테고리별 정확도로 한계를 분석합니다."
---

> 🎨 **퀵드로우 시리즈 (전 7편)**
>
> [1편 게임 하기](/ai/quickdraw/) · [2편 데이터 불러오기](/ai/quickdraw2/) · [3편 그리기](/ai/quickdraw3/)
>
> [4편 GIF 저장](/ai/quickdraw-gif-animation/) · [5편 데이터 분석](/ai/quickdraw-mosaic-analysis/)
>
> **6편 분류기** · [7편 실시간 판정기](/ai/quickdraw-tkinter-canvas/)

## 먼저 결과부터

구글 퀵드로우 데이터로 **손그림 분류기**를 만들어 봤습니다. 라이브러리는 numpy와 matplotlib뿐입니다. 텐서플로도, 파이토치도 쓰지 않았습니다.

| 항목 | 값 |
|---|---|
| 주제(클래스) | 8개 — 고양이, 강아지, 사과, 비행기, 자전거, 해, 우산, 물고기 |
| 학습 데이터 | 12,800장 (주제당 1,600장) |
| 테스트 데이터 | 3,200장 (주제당 400장) |
| 선형 분류기(softmax 회귀) | **75.5%** |
| 은닉층 1개 MLP | **82.5%** |

![혼동 행렬](/assets/images/quickdraw/confusion-matrix.png)

82.5%는 "10번 중 8번 맞힌다"는 뜻입니다. 게임에서 우리가 느끼는 "AI가 내 그림을 잘 못 알아본다"는 감각과 비슷한 수준입니다. 이 글은 그 82.5%를 만드는 코드와, **어디서 틀리는지**를 봅니다.

## 1. 데이터 준비 — 28×28 비트맵 받기

퀵드로우 데이터셋은 여러 형태로 공개되어 있습니다. 우리가 쓸 것은 **`numpy_bitmap`** 입니다. 각 그림이 28×28 픽셀, 784개 숫자로 미리 변환되어 있습니다. 머신러닝 입문용으로 가장 다루기 쉬운 형태입니다.

```text
https://storage.googleapis.com/quickdraw_dataset/full/numpy_bitmap/cat.npy
https://storage.googleapis.com/quickdraw_dataset/full/numpy_bitmap/dog.npy
...
```

```python
import numpy as np

CLASSES = ["cat", "dog", "apple", "airplane", "bicycle", "sun", "umbrella", "fish"]

# 파일 하나가 100MB 안팎입니다. 처음 한 번만 받으면 됩니다.
import urllib.request
for c in CLASSES:
    urllib.request.urlretrieve(
        f"https://storage.googleapis.com/quickdraw_dataset/full/numpy_bitmap/{c}.npy",
        f"{c}.npy")
```

> 파일 8개를 합치면 **약 800MB**입니다. 디스크 여유를 확인하고, 필요하면 주제를 3~4개로 줄여도 실습은 그대로 됩니다. (정확도는 조금 내려갑니다.)

불러온 데이터가 어떻게 생겼는지 먼저 눈으로 확인합니다.

```python
import matplotlib.pyplot as plt

cat = np.load("cat.npy", mmap_mode="r")
print(cat.shape)          # (123202, 784) — 그림 수, 28×28 픽셀

fig, axes = plt.subplots(1, 6, figsize=(9, 2))
for ax, img in zip(axes, cat[:6]):
    ax.imshow(np.asarray(img).reshape(28, 28), cmap="gray_r")
    ax.axis("off")
plt.show()
```

값은 0~255이고, **선이 밝을수록 큰 값**입니다. 그래서 흑백으로 볼 때 `cmap="gray_r"`(반전)을 씁니다.

## 2. 1단계 — 선형 분류기(softmax 회귀)

가장 단순한 모델부터 시작합니다. 784개 픽셀에 가중치를 곱해 8개 점수를 만들고, softmax로 확률로 바꿉니다.

```python
import numpy as np

rng = np.random.default_rng(42)
PER_CLASS, TRAIN_PER_CLASS = 2000, 1600

X, y = [], []
for i, c in enumerate(CLASSES):
    a = np.load(f"{c}.npy", mmap_mode="r")[:PER_CLASS]
    X.append(np.asarray(a, dtype=np.float32) / 255.0)   # 0~1로 정규화
    y.append(np.full(PER_CLASS, i))
X, y = np.vstack(X), np.concatenate(y)

# 주제별로 학습/테스트를 나눈다
tr, te = [], []
for i in range(len(CLASSES)):
    idx = np.where(y == i)[0]
    rng.shuffle(idx)
    tr.append(idx[:TRAIN_PER_CLASS])
    te.append(idx[TRAIN_PER_CLASS:])
tr, te = np.concatenate(tr), np.concatenate(te)
Xtr, ytr, Xte, yte = X[tr], y[tr], X[te], y[te]
print(Xtr.shape, Xte.shape)      # (12800, 784) (3200, 784)
```

```python
def softmax(z):
    z = z - z.max(axis=1, keepdims=True)      # 큰 값에서 넘치지 않게
    e = np.exp(z)
    return e / e.sum(axis=1, keepdims=True)

def onehot(y, k):
    Y = np.zeros((len(y), k), dtype=np.float32)
    Y[np.arange(len(y)), y] = 1
    return Y

W = np.zeros((784, 8), dtype=np.float32)
b = np.zeros(8, dtype=np.float32)
Ytr = onehot(ytr, 8)

for epoch in range(24):
    perm = rng.permutation(len(Xtr))
    for s in range(0, len(Xtr), 256):
        xb, yb = Xtr[perm[s:s+256]], Ytr[perm[s:s+256]]
        p = softmax(xb @ W + b)
        g = (p - yb) / len(xb)                # 오차의 평균
        W -= 0.5 * (xb.T @ g + 1e-4 * W)      # 학습률 0.5, L2 1e-4
        b -= 0.5 * g.sum(axis=0)

acc = (softmax(Xte @ W + b).argmax(1) == yte).mean()
print(f"정확도: {acc*100:.1f}%")             # 정확도: 75.5%
```

**75.5%** 입니다. 8지선다이므로 찍어도 12.5%인 걸 생각하면 나쁘지 않지만, 그림을 "픽셀의 합"으로만 보기 때문에 위치와 모양을 잘 못 잡습니다.

## 3. 2단계 — 은닉층 하나 추가하기

은닉층 128개를 넣으면 "픽셀 조합이 어떤 특징을 만드는지"를 스스로 학습합니다. 역전파는 직접 구현합니다(체인룰만 알면 됩니다).

```python
H = 128
W1 = (rng.standard_normal((784, H)) * np.sqrt(2.0 / 784)).astype(np.float32)
b1 = np.zeros(H, dtype=np.float32)
W2 = (rng.standard_normal((H, 8)) * np.sqrt(2.0 / H)).astype(np.float32)
b2 = np.zeros(8, dtype=np.float32)
mom = [np.zeros_like(v) for v in (W1, b1, W2, b2)]      # 모멘텀

for epoch in range(24):
    perm = rng.permutation(len(Xtr))
    for s in range(0, len(Xtr), 128):
        idx = perm[s:s+128]
        xb, yb = Xtr[idx], Ytr[idx]

        z1 = xb @ W1 + b1                 # 은닉층
        a1 = np.maximum(z1, 0)            # ReLU
        p = softmax(a1 @ W2 + b2)         # 출력

        g = (p - yb) / len(idx)
        gW2 = a1.T @ g + 1e-4 * W2
        gb2 = g.sum(axis=0)
        ga1 = (g @ W2.T) * (z1 > 0)       # ReLU의 미분
        gW1 = xb.T @ ga1 + 1e-4 * W1
        gb1 = ga1.sum(axis=0)

        for m, gr, w in zip(mom, (gW1, gb1, gW2, gb2), (W1, b1, W2, b2)):
            m[...] = 0.9 * m - 0.2 * gr   # 모멘텀 0.9, 학습률 0.2
            w += m

def predict(Xq):
    return softmax(np.maximum(Xq @ W1 + b1, 0) @ W2 + b2)

pred = predict(Xte).argmax(1)
print(f"정확도: {(pred == yte).mean()*100:.1f}%")     # 정확도: 82.5%
```

**82.5%** 로 올라갑니다. 선형 모델보다 **7%p** 좋아졌습니다. 같은 데이터, 같은 시간인데 층 하나로 이만큼 차이가 납니다.

![학습 곡선](/assets/images/quickdraw/training-curve.png)

그래프에서 재미있는 점이 보입니다. 정확도가 에포크마다 **위아래로 흔들립니다**(선형 모델은 71~76% 사이). 학습률을 고정해 두어서 마지막까지 진동하는 것인데, 실제로 학습률을 에포크마다 조금씩 줄이면(스케줄링) 조금 더 안정적으로 올라갑니다. 입문 단계에서는 "이런 흔들림이 정상이고, 학습률 탓"이라는 것만 기억하면 충분합니다.

## 4. 어디서 틀릴까 — 혼동 행렬

정확도 하나만 보면 "잘 만든 것 같다"로 끝납니다. 어디서 틀리는지 보려면 **혼동 행렬(confusion matrix)** 을 그립니다.

```python
import matplotlib.pyplot as plt

cm = np.zeros((8, 8), dtype=int)
for t, p in zip(yte, pred):
    cm[t, p] += 1

KO = ["고양이", "강아지", "사과", "비행기", "자전거", "해", "우산", "물고기"]

fig, ax = plt.subplots(figsize=(7, 6))
ax.imshow(cm, cmap="Blues")
ax.set_xticks(range(8), KO, rotation=45, ha="right")
ax.set_yticks(range(8), KO)
ax.set_xlabel("모델이 예측한 이름")
ax.set_ylabel("실제 이름")
for i in range(8):
    for j in range(8):
        ax.text(j, i, cm[i, j], ha="center", va="center",
                color="white" if cm[i, j] > cm.max() * 0.5 else "black")
plt.show()
```

혼동 행렬에서 읽을 것은 **대각선이 아닌 칸**입니다.

- **고양이 275장 중 60장이 강아지로** 분류됐습니다.
- **강아지 400장 중 67장이 고양이로** 분류됐습니다.
- 사과는 400장 중 374장, 우산은 379장을 맞혀 거의 틀리지 않습니다.

즉 오답의 대부분이 **고양이↔강아지**입니다. [5편](/ai/quickdraw-mosaic-analysis/)에서 본 "고양이 인식률이 가장 낮다"는 관찰과 정확히 같은 지점입니다. 28×28 픽셀에서는 귀 모양과 얼굴 윤곽의 차이가 몇 픽셀뿐이라, 선형/MLP 모델에게는 거의 같은 그림입니다.

![카테고리별 정확도](/assets/images/quickdraw/per-class-accuracy.png)

![분류 결과 예시 — 위 2줄은 맞힌 그림, 아래 2줄은 틀린 그림](/assets/images/quickdraw/prediction-samples.png)

틀린 그림을 보면 이유가 보입니다. 다리만 있는 강아지를 고양이로, 세로로 길쭉한 강아지를 비행기로 분류했습니다. 사람도 잠깐 고민할 그림입니다.

## 5. 모델 저장하고 다시 쓰기

학습에 쓴 시간을 아끼려면 가중치를 저장합니다.

```python
np.savez_compressed("doodle_model.npz", W1=W1, b1=b1, W2=W2, b2=b2)

# 나중에 불러와서 쓰기
m = np.load("doodle_model.npz")
def predict_file(Xq):
    a1 = np.maximum(Xq @ m["W1"] + m["b1"], 0)
    return softmax(a1 @ m["W2"] + m["b2"])

for i in (0, 400, 800, 1200, 1600):      # 주제마다 한 장씩
    p = predict_file(Xte[i:i+1])[0]
    top = p.argsort()[::-1][:3]
    print(f"정답 {KO[yte[i]]:4s} →", [f"{KO[j]} {p[j]*100:.0f}%" for j in top])
```

```text
정답 고양이  → ['고양이 100%', '해 0%', '우산 0%']
정답 강아지  → ['강아지 100%', '비행기 0%', '자전거 0%']
정답 사과   → ['사과 100%', '강아지 0%', '자전거 0%']
정답 비행기  → ['비행기 96%', '강아지 4%', '고양이 1%']
정답 자전거  → ['자전거 100%', '비행기 0%', '고양이 0%']
```

저장 파일은 **약 370KB**입니다. 블로그·깃허브에 올려 두고 다른 프로젝트에서 다시 쓸 수 있습니다.

> **내가 그린 그림을 넣고 싶다면**: 입력은 28×28, 흰 바탕에 검은 선, 그림의 내용 영역을 20×20 상자에 맞춰 가운데 놓은 형태여야 합니다. 이 전처리가 어긋나면(선이 너무 굵거나, 그림이 구석에 치우치거나) 정확도가 크게 떨어집니다. 그래서 이 글의 예시는 **데이터셋 이미지**로 검증했습니다. 캔버스에 직접 그려 넣는 앱을 만든다면, 그릴 때부터 같은 크기·굵기로 정규화하는 처리를 꼭 넣으세요.

> **정정(7편)**: 실제 데이터셋을 실측한 결과 긴 변 **26px** 기준입니다. 20px로 맞추면 정확도가 35%까지 떨어지므로 [7편 실시간 판정기](/ai/quickdraw-tkinter-canvas/) 기준을 따라 주세요.

## 6. 왜 82.5%에서 멈출까 — 다음 단계

이 모델의 한계는 분명합니다. **위치를 모릅니다.** 고양이를 3픽셀 오른쪽으로 옮기면 완전히 다른 입력이 됩니다. 사람은 그걸 같은 고양이로 보지만, 완전연결층은 그렇지 않습니다.

정확도를 더 올리는 방법은 이렇습니다.

| 방법 | 기대 효과 | 난이도 |
|---|---|---|
| 합성곱 신경망(CNN) | **가장 큰 폭** (같은 데이터로 90%대 중반 기대) | ⭐⭐⭐ |
| 주제 수 줄이기(8 → 4개) | 10%p 안팎 | ⭐ |
| 데이터 늘리기(1,600 → 10,000장/주제) | 3~5%p | ⭐⭐ |
| 학습률 스케줄링·에포크 늘리기 | 1~2%p | ⭐ |
| 스트로크 시계열 모델(RNN) | 그리는 순서까지 활용 | ⭐⭐⭐⭐ |

구글은 이 데이터로 **텐서플로 튜토리얼**도 공개했습니다. keras로 CNN을 몇 줄 만에 돌려 볼 수 있으니, 여기까지 왔다면 다음은 CNN이 자연스러운 순서입니다. 다만 이 글처럼 numpy로 한 번 직접 구현해 보면, `softmax`, `역전파`, `혼동 행렬`이 라이브러리 안에서 무슨 일을 하는지가 남습니다. 그게 라이브러리를 쓸 때의 실력 차이로 이어집니다.

## 자주 묻는 질문(FAQ)

**Q. 8개 주제 대신 345개 전체로 하면 정확도가 어떻게 되나요?**
A. 클래스가 43배로 늘어나 같은 모델로는 정확도가 크게 떨어집니다. 주제가 늘수록 CNN 같은 공간 특징 추출이 필수입니다. 입문용으로는 4~8개가 적당합니다.

**Q. 정확도가 실행할 때마다 조금씩 다릅니다.**
A. 초기 가중치와 미니배치 순서가 무작위이기 때문입니다. `rng = np.random.default_rng(42)`처럼 시드를 고정하면 재현됩니다. 발표자료에는 시드를 밝히는 게 좋습니다.

**Q. 학습이 너무 느립니다.**
A. 데이터 로딩(`np.load`)이 대부분입니다. `mmap_mode="r"`로 필요한 만큼만 읽고, `PER_CLASS`를 1,000으로 줄이면 몇 배 빨라집니다. numpy 행렬곱은 CPU 코어를 잘 쓰므로, 코랩 무료 런타임에서도 1~2분이면 끝납니다.

**Q. 라이브러리 없이 진짜로 이게 학습이 되나요?**
A. 됩니다. 이 글의 코드는 실제로 실행해서 나온 수치입니다. 다만 실무에서는 keras·파이토치를 쓰세요. 직접 구현은 **원리 확인용**이고, 속도·안정성·기능 면에서 라이브러리가 압도적입니다.

| 편 | 다루는 것 |
|---|---|
| [1편](/ai/quickdraw/) | 게임 하는 법, AI 원리, 데이터셋 소개 |
| [2편](/ai/quickdraw2/) | `QuickDrawDataGroup`으로 낙서 묶음 다루기 |
| [3편](/ai/quickdraw3/) | matplotlib로 그리기, 좌표 뒤집힘, 애니메이션 반복 |
| [4편](/ai/quickdraw-gif-animation/) | 낙서를 움직이는 GIF 애니메이션으로 저장 |
| [5편](/ai/quickdraw-mosaic-analysis/) | 낙서 100장 모자이크, 인식률·획 수 데이터 분석 |
| **6편 (이 글)** | 데이터로 손그림 분류기 학습시키기 |
| [7편](/ai/quickdraw-tkinter-canvas/) | 캔버스에 그린 그림을 실시간으로 판정하는 앱 만들기 |

---

> **데이터 출처** — 이 글의 손그림 데이터는 [Google Creative Lab — Quick, Draw! Dataset](https://github.com/googlecreativelab/quickdraw-dataset){:target="_blank"} ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/){:target="_blank"})을 활용했습니다.

