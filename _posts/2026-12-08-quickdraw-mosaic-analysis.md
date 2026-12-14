---
layout: single
title: "퀵드로우 낙서 100장 모자이크와 데이터 분석 — 인식률·획 수 비교"
header:
  og_image: /assets/images/quickdraw/mosaic-100-cats.png
excerpt: "퀵드로우 낙서 100장을 한 화면에 모자이크로 그리고, 8개 주제의 인식률과 평균 획 수를 직접 계산해 봅니다. AI가 가장 어려워하는 그림은 의외로 '고양이'였습니다."
classes: wide
toc: true
toc_sticky: true
categories: [AI]
tags: [파이썬, 인공지능, 데이터 분석]
description: "퀵드로우 낙서 100장을 모자이크로 그리는 코드와, 8개 주제 1,000장씩 인식률·평균 획 수를 pandas로 분석한 결과. 고양이 86.2%로 가장 어렵고 우산·자전거가 97.4%로 가장 쉬웠습니다."
---

> 🎨 **퀵드로우 시리즈 (전 7편)**
>
> [1편 게임 하기](/ai/quickdraw/) · [2편 데이터 불러오기](/ai/quickdraw2/) · [3편 그리기](/ai/quickdraw3/)
>
> [4편 GIF 저장](/ai/quickdraw-gif-animation/) · **5편 데이터 분석**
>
> [6편 분류기](/ai/quickdraw-doodle-classifier/) · [7편 실시간 판정기](/ai/quickdraw-tkinter-canvas/)

## 결과부터: 고양이 100마리

![Quick, Draw! 데이터셋의 고양이 낙서 100장](/assets/images/quickdraw/mosaic-100-cats.png)

같은 주제인데도 이렇게 다릅니다. 어떤 사람은 얼굴 동그라미를 먼저 그리고, 어떤 사람은 앉은 자세를 그립니다. 수염만 세 개 그어 놓은 '고양이'도 있습니다. 이 글에서는 이 100장을 한 화면에 모으는 코드부터 시작해서, 숫자로 비교해 봅니다.

이 글에서 답하는 질문은 세 가지입니다.

1. 낙서 100장을 한 화면에 모자이크로 그리는 코드 → 2번
2. AI가 잘 알아본 그림과 못 알아본 그림의 차이 → 3번
3. 주제별 평균 획 수와 인식률 비교 → 4~5번

준비물은 [2편](/ai/quickdraw2/)과 같습니다.

```bash
pip install quickdraw matplotlib pandas
```

## 1. 낙서 100장 모으기

`QuickDrawDataGroup`은 `drawings` 속성으로 전체 도면을 순회할 수 있습니다.

```python
from quickdraw import QuickDrawDataGroup

group = QuickDrawDataGroup("cat", max_drawings=100)
drawings = []
for d in group.drawings:      # 괄호 없음 (이터레이터 속성)
    drawings.append(d)
    if len(drawings) >= 100:
        break

print(len(drawings), drawings[0].name, drawings[0].no_of_strokes)
```

`get_drawing()`을 100번 부르는 방법도 있지만, 그룹을 한 번 만들고 `drawings`를 순회하는 쪽이 훨씬 빠릅니다. 데이터는 이미 메모리에 올라와 있고, `get_drawing()`은 매번 임의 인덱스를 뽑기 때문입니다.

## 2. 10×10 모자이크로 그리기

```python
import matplotlib.pyplot as plt

fig, axes = plt.subplots(10, 10, figsize=(12, 12), dpi=150)

for ax, d in zip(axes.ravel(), drawings):
    for xs, ys in d.image_data:
        ax.plot(xs, ys, color="black", lw=1.4, solid_capstyle="round")
    ax.set_xlim(0, 255)
    ax.set_ylim(255, 0)          # 세로축 반전 (3편 참고)
    ax.set_aspect("equal")
    ax.axis("off")

plt.tight_layout()
plt.savefig("mosaic_cats.png", facecolor="white")
```

포인트는 세 가지입니다.

- `axes.ravel()`로 2차원 배열을 1차원으로 펴면 `zip()`으로 도면과 축을 짝지을 수 있습니다.
- `ax.set_aspect("equal")`이 없으면 낙서가 납작하게 눌립니다.
- `dpi`를 150 정도로 주면 블로그·발표자료에 써도 깨지지 않습니다.

## 3. 인식된 그림과 못 알아본 그림

`recognized`는 "그 그림을 그린 순간 AI가 정답으로 인정했는지"입니다. 이 값을 기준으로 나눠 보면 **AI가 어떤 그림을 어려워하는지** 감이 옵니다.

![AI가 고양이로 인식한 그림과 그렇지 못한 그림](/assets/images/quickdraw/recognized-vs-not.png)

```python
fig, axes = plt.subplots(2, 6, figsize=(12, 4.4), dpi=150)

for row, flag in enumerate([True, False]):
    g = QuickDrawDataGroup("cat", recognized=flag, max_drawings=200)
    got = []
    for d in g.drawings:
        got.append(d)
        if len(got) >= 6:
            break
    for ax, d in zip(axes[row], got):
        for xs, ys in d.image_data:
            ax.plot(xs, ys, color="black", lw=1.8, solid_capstyle="round")
        ax.set_xlim(0, 255); ax.set_ylim(255, 0)
        ax.set_aspect("equal"); ax.axis("off")

plt.savefig("recognized_vs_not.png", facecolor="white")
```

위쪽 줄은 AI가 '고양이'로 알아본 그림, 아래쪽 줄은 못 알아본 그림입니다. 아래쪽에는 다리만 있는 것 같은 그림, 세로선 하나, 강아지처럼 생긴 그림이 섞여 있습니다. 억울하지만 **사람 눈에도 애매한 그림**이라는 점이 공통점입니다.

## 4. 주제별 평균 획 수

이제 숫자로 넘어갑니다. 주제마다 그림을 그리는 데 **획을 몇 번 쓰는지** 재 보면, 그림의 복잡도를 비교할 수 있습니다.

```python
import numpy as np
from quickdraw import QuickDrawDataGroup

CATS = ["cat", "dog", "airplane", "bicycle", "sun", "umbrella", "fish", "apple"]

result = {}
for c in CATS:
    g = QuickDrawDataGroup(c, max_drawings=1000, print_messages=False)
    strokes, n = [], 0
    for d in g.drawings:
        if d.recognized:                 # 인식된 그림만
            strokes.append(d.no_of_strokes)
        n += 1
        if n >= 1000:
            break
    result[c] = np.mean(strokes)

for c, v in sorted(result.items(), key=lambda x: -x[1]):
    print(f"{c:9s} {v:5.2f}획")
```

![주제별 평균 획 수](/assets/images/quickdraw/strokes-by-category.png)

| 주제 | 평균 획 수(인식된 그림) | 해석 |
|---|---|---|
| 고양이 | **9.6획** | 얼굴·귀·수염·몸통·꼬리까지 그리다 보니 가장 많음 |
| 해 | 8.0획 | 동그라미 + 빛살 여러 개 |
| 자전거 | 7.9획 | 바퀴 2개 + 몸통 + 핸들 |
| 강아지 | 7.0획 | 고양이와 비슷하지만 조금 단순 |
| 비행기 | 4.2획 | 동체 + 날개 2개면 끝 |
| 우산 | 3.4획 | 지붕 + 손잡이 |
| 물고기 | 3.2획 | 몸통 + 꼬리 |
| 사과 | **2.7획** | 동그라미 + 꼭지 |

"복잡한 그림일수록 획이 많다"는 상식이 숫자로 확인됩니다. 고양이는 사과보다 **3.5배** 많은 획을 씁니다.

## 5. 주제별 인식률 — AI가 가장 어려워하는 그림

이번에는 같은 1,000장에서 `recognized=True`의 비율을 계산합니다.

```python
result = {}
for c in CATS:
    g = QuickDrawDataGroup(c, max_drawings=1000, print_messages=False)
    n = rec = 0
    for d in g.drawings:
        n += 1
        rec += 1 if d.recognized else 0
        if n >= 1000:
            break
    result[c] = rec / n * 100

for c, v in sorted(result.items(), key=lambda x: x[1]):
    print(f"{c:9s} {v:5.1f}%")
```

![주제별 인식률](/assets/images/quickdraw/recognition-rate.png)

| 순위 | 주제 | 인식률 | 평균 획 수 |
|---|---|---|---|
| 1 | 우산 | **97.4%** | 3.4획 |
| 1 | 자전거 | **97.4%** | 7.9획 |
| 3 | 사과 | 96.7% | 2.7획 |
| 4 | 해 | 96.1% | 8.0획 |
| 5 | 물고기 | 94.6% | 3.2획 |
| 6 | 강아지 | 94.3% | 7.0획 |
| 7 | 비행기 | 90.0% | 4.2획 |
| 8 | **고양이** | **86.2%** | 9.6획 |

재미있는 결과가 두 가지 나옵니다.

**① 고양이가 가장 어렵습니다.** 20초 안에 얼굴·귀·수염·꼬리까지 그리려다 보니, 다 그리고 나면 **정작 중요한 특징이 흐려지는** 경우가 많습니다. 반대로 사과·우산은 형태가 단순해서 실패할 여지가 적습니다.

**② 그런데 "획이 많으면 어렵다"는 법칙은 깨집니다.** 자전거는 고양이만큼 복잡한데(7.9획) 인식률이 97.4%로 공동 1위입니다. 이유는 **형태가 정해져 있기 때문**입니다. 자전거는 바퀴 두 개라는 강한 특징이 있고, 고양이는 앉은 모습·얼굴만·옆모습 등 표현 방식이 너무 다양합니다. 즉 인식률을 떨어뜨리는 것은 복잡도가 아니라 **표현의 자유도**입니다.

이 관찰은 [6편](/ai/quickdraw-doodle-classifier/)에서 직접 분류기를 만들어 보면 더 분명해집니다. 고양이와 강아지가 서로 헷갈리는 혼동 행렬이 그대로 나타납니다.

## 6. pandas로 정리하고 CSV로 저장하기

데이터가 8행쯤 되면 표로 보는 게 편합니다. 위 두 계산을 한 번에 돌려 `DataFrame`으로 만들고 CSV로 남겨 둡니다.

```python
import pandas as pd
from quickdraw import QuickDrawDataGroup

rows = []
for c in CATS:
    g = QuickDrawDataGroup(c, max_drawings=1000, print_messages=False)
    n = rec = 0
    strokes = []
    for d in g.drawings:
        n += 1
        if d.recognized:
            rec += 1
            strokes.append(d.no_of_strokes)
        if n >= 1000:
            break
    rows.append({"topic": c, "count": n, "recognized": rec,
                 "recognition_rate": round(rec / n * 100, 1),
                 "avg_strokes": round(sum(strokes) / len(strokes), 2)})

df = pd.DataFrame(rows).sort_values("recognition_rate")
print(df.to_string(index=False))

df.to_csv("quickdraw_stats.csv", index=False, encoding="utf-8-sig")
```

```text
     topic  count  recognized  recognition_rate  avg_strokes
      cat   1000         862              86.2         9.63
 airplane   1000         900              90.0         4.23
      dog   1000         943              94.3         6.98
     fish   1000         946              94.6         3.25
      sun   1000         961              96.1         7.96
    apple   1000         967              96.7         2.66
  bicycle   1000         974              97.4         7.95
 umbrella   1000         974              97.4         3.38
```

`encoding="utf-8-sig"`는 엑셀에서 한글이 깨지지 않게 하는 옵션입니다. 주제 이름을 한글로 바꿔 저장하면 엑셀에서 바로 보고서로 쓸 수 있습니다.

> **주의**: `max_drawings=1000`은 처음 1,000장만 읽습니다. 데이터 파일의 순서가 무작위라 큰 편향은 없지만, 정확한 통계가 필요하면 `max_drawings=None`으로 전체를 돌리세요. 주제 하나에 십수만 장이 있으니 시간이 꽤 걸립니다.

## 자주 묻는 질문(FAQ)

**Q. 인식률은 왜 100%가 아닌가요? 게임에서 다 맞혔는데요.**
A. `recognized`는 사용자가 20초 안에 그린 **원본 그 그림**에 대한 기록입니다. 우리가 데이터셋에서 다시 꺼내 보는 그림에는 잘 그린 것과 못 그린 것이 섞여 있습니다. 그래서 86~97% 수준이 나옵니다.

**Q. 100장 말고 1,000장을 한 화면에 그릴 수 있나요?**
A. 코드는 됩니다(`subplots(32, 32)` 등). 다만 파일이 커지고 알아보기 어려워서, 보통은 100장까지가 보기 좋습니다. 발표자료에는 10×10이 적당합니다.

**Q. 모자이크 이미지가 너무 커서 블로그에 올리기 부담스럽습니다.**
A. `dpi=80`, `figsize=(10, 10)` 정도로 줄이고, PNG를 8비트 팔레트로 저장하면 200KB 안쪽으로 떨어집니다. 선 그림이라 압축이 잘 됩니다.

**Q. 주제 목록은 어디서 확인하나요?**
A. `QuickDrawData().drawing_names`에 345개 주제가 들어 있습니다. 원하는 단어가 있는지 먼저 확인하고 코드를 돌리면 오타로 인한 오류를 줄일 수 있습니다.

| 편 | 다루는 것 |
|---|---|
| [1편](/ai/quickdraw/) | 게임 하는 법, AI 원리, 데이터셋 소개 |
| [2편](/ai/quickdraw2/) | `QuickDrawDataGroup`으로 낙서 묶음 다루기 |
| [3편](/ai/quickdraw3/) | matplotlib로 그리기, 좌표 뒤집힘, 애니메이션 반복 |
| [4편](/ai/quickdraw-gif-animation/) | 낙서를 움직이는 GIF 애니메이션으로 저장 |
| **5편 (이 글)** | 낙서 100장 모자이크, 인식률·획 수 데이터 분석 |
| [6편](/ai/quickdraw-doodle-classifier/) | 데이터로 손그림 분류기 학습시키기 |

---

> **데이터 출처** — 이 글의 손그림 데이터는 [Google Creative Lab — Quick, Draw! Dataset](https://github.com/googlecreativelab/quickdraw-dataset){:target="_blank"} ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/){:target="_blank"})을 활용했습니다.

