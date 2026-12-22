---
layout: single
title: "퀵드로우 게임 바로 하기 — 설치 없이 20초 안에 AI가 맞히는 그림 팁"
header:
  og_image: /assets/images/quickdraw/cover-ai-doodle-test.jpg
excerpt: "구글 퀵드로우(Quick, Draw!) 설치 없이 바로 시작하는 공식 링크와 6문제·20초 규칙. AI가 내 그림을 바로 알아보게 하는 팁과 한국어·휴대폰 실행법까지 정리했습니다."
classes: wide
toc: true
toc_sticky: true
categories: [AI]
tags: [인공지능, 파이썬]
description: "구글 퀵드로우(Quick, Draw!) 설치 없이 바로 시작하는 공식 링크와 6문제·20초 규칙. AI가 내 그림을 바로 알아보게 하는 팁과 한국어·휴대폰 실행법까지 정리했습니다."
redirect_from: ["/퀵, 드로우!/quickdraw/"]
---

<p style="text-align:center; margin:1.5em 0;">
  <a href="https://quickdraw.withgoogle.com/" target="_blank" rel="noopener" style="display:inline-block; padding:0.9em 2.2em; background:#1a73e8; color:#fff; font-size:1.15em; font-weight:bold; border-radius:999px; text-decoration:none;">🎨 퀵드로우 게임 바로 플레이</a>
</p>

<p style="text-align:center;">설치·로그인 없이 바로 시작 · 한국어 지원 · 휴대폰에서도 가능</p>

> 🎨 **퀵드로우 시리즈 (전 7편)**
>
> **1편 게임 하기** · [2편 데이터 불러오기](/ai/quickdraw2/) · [3편 그리기](/ai/quickdraw3/)
>
> [4편 GIF 저장](/ai/quickdraw-gif-animation/) · [5편 데이터 분석](/ai/quickdraw-mosaic-analysis/)
>
> [6편 분류기](/ai/quickdraw-doodle-classifier/) · [7편 실시간 판정기](/ai/quickdraw-tkinter-canvas/)

## 한눈에 보기

| 궁금한 것 | 답 |
|---|---|
| 게임 바로 하기 | [quickdraw.withgoogle.com](https://quickdraw.withgoogle.com/){:target="_blank"} (설치 없음, 구글 로그인 불필요, 한국어 지원) |
| 게임 규칙 | 주제 6개 × **20초** 안에 낙서, AI가 그리는 동안 계속 정답을 외침 |
| 데이터 규모 | **345개 주제, 약 5천만 장**. 공개 데이터셋은 [GitHub](https://github.com/googlecreativelab/quickdraw-dataset){:target="_blank"}에서 |
| AI 원리 | 완성된 그림이 아니라 **획의 순서와 좌표**를 보고 판단하는 신경망 |
| 파이썬으로 꺼내기 | `pip install quickdraw` 후 `qd.get_drawing("cat")` |

![표지: AI는 내 낙서를 알아볼까](/assets/images/quickdraw/cover-ai-doodle-test.jpg)

여러분은 그림을 잘 그리시나요? 저는 고양이를 그려도 강아지처럼 보이고, 비행기를 그리면 정체를 알 수 없는 무언가가 되곤 합니다. 그런데 문득 궁금했습니다. **사람이 봐도 헷갈리는 내 그림을 인공지능은 알아볼 수 있을까?**

이 궁금증을 가장 재미있게 확인할 수 있는 서비스가 구글의 **퀵드로우(Quick, Draw!)** 입니다. 게임처럼 보이지만 그 안에는 신경망, 그리고 세계에서 가장 큰 낙서 데이터셋이 들어 있습니다.

이 글은 "퀵드로우 게임을 하고 싶다"는 분께는 **바로 시작하는 방법**을, "이게 무슨 원리인가"가 궁금한 분께는 **AI가 그림을 맞히는 구조**를, 파이썬을 쓰는 분께는 **낙서 데이터를 직접 꺼내는 첫 코드**까지 한 번에 드립니다.

## 1. 퀵드로우 게임, 지금 바로 시작하기

주소는 하나입니다. **[https://quickdraw.withgoogle.com/](https://quickdraw.withgoogle.com/){:target="_blank"}**

![퀵드로우 시작 화면](/assets/images/quickdraw/game-start.png)

앱 설치도, 회원 가입도, 결제도 필요 없습니다. 크롬·엣지·사파리 어디서든 열리고, 휴대폰 브라우저에서도 터치로 그릴 수 있습니다. 접속하면 화면 안내와 주제 단어가 한국어로 표시됩니다.

게임 방식은 단순합니다.

1. 시작을 누르면 **주제 6개**가 차례로 나옵니다. (고양이, 비행기, 자전거, 사과, 우산, 시계 같은 단어)
2. 주제마다 **20초**가 주어집니다.
3. 그리는 동안 AI가 "선인가요?", "산인가요?", "잠깐, 혹시 고양이인가요?" 하며 계속 추측합니다.
4. 6문제를 다 그리면 AI가 몇 개를 맞혔는지 결과 화면이 나옵니다.

![6문제를 다 그린 뒤 결과 화면](/assets/images/quickdraw/game-result.png)

결과 화면에서 각 그림을 누르면 **내 그림을 정답으로 인식했는지**, **어떤 이름으로 잘못 판단했는지**, **다른 사람들은 같은 주제를 어떻게 그렸는지**까지 볼 수 있습니다. 이게 이 게임의 진짜 재미입니다. 남들이 그린 고양이를 백 장쯤 보다 보면 "이게 고양이야?" 싶은 그림이 잔뜩 있어서, 내 그림 실력에 대한 자책은 조금 줄어듭니다. 😅

> **팁**: 20초가 짧기 때문에, 선을 예쁘게 다듬기보다 **핵심 특징(귀, 수염, 바퀴, 날개)을 먼저** 그리는 편이 인식률이 높습니다. 그리는 동안 계속 추측하는 구조라서, 먼저 그린 선이 초기 판단을 좌우하기 때문입니다. 이 이야기는 아래 원리 설명에서 이어집니다.

## 2. AI는 내 낙서를 어떻게 알아볼까

퀵드로우의 신경망은 완성된 그림을 사진처럼 보는 게 아니라, **그리는 과정 자체**를 입력으로 받습니다.

- 펜이 지나간 **좌표(x, y)** 의 연속
- **획(stroke)의 순서와 개수**
- 그리는 동안의 **시간 흐름**

즉 "고양이 그림"이 아니라 "고양이를 그리는 손놀림 20초"를 보는 셈입니다. 그래서 귀를 먼저 그린 사람과 얼굴 동그라미를 먼저 그린 사람의 그림이 서로 달라도, **공통된 획의 패턴**을 학습해서 같은 '고양이'로 묶어 낼 수 있습니다.

이 구조를 연구자들은 **스케치 RNN(Sketch-RNN)** 계열의 문제로 다룹니다. 구글은 이 데이터로 학습한 모델과 튜토리얼도 공개했고, 덕분에 우리는 같은 데이터로 직접 분류기를 만들어 볼 수 있습니다(→ [6편 손그림 분류기](/ai/quickdraw-doodle-classifier/)).

정리하면 이런 흐름입니다.

```text
사람이 20초 동안 그림을 그린다
        ↓
그림이 (x, y, 시간) 좌표 데이터로 저장된다
        ↓
신경망이 수백만 장의 좌표 데이터에서 공통 특징을 학습한다
        ↓
새로 그리는 그림이 무엇인지 실시간으로 추측한다
```

그래서 "게임을 많이 할수록 AI가 똑똑해진다"는 말은 절반만 맞습니다. **여러분이 그린 그림이 데이터셋에 쌓이고, 그 데이터로 더 나은 모델을 학습**시키기 때문에 전체 시스템이 좋아지는 구조입니다. 개인별로 학습하는 것은 아닙니다.

## 3. 세계 최대의 낙서 데이터셋 — 약 5천만 장

퀵드로우가 단순한 게임으로 끝나지 않는 이유는 따로 있습니다. 게임을 하면서 그린 그림이 **공개 데이터셋**으로 세상에 풀렸기 때문입니다.

![빠르게 훑어보는 낙서 데이터](/assets/images/quickdraw/data-browser-home.png)

- **345개 주제, 약 5천만 장**의 낙서
- 1,500만 명이 넘는 사용자가 참여
- 각 그림에는 좌표, 인식 여부(`recognized`), 국가 코드, 작성 시각이 함께 저장
- 라이선스는 **CC BY 4.0** — 출처를 표시하면 학습·연구·창작에 자유롭게 쓸 수 있습니다

![비행기 주제의 낙서들](/assets/images/quickdraw/data-browser-airplane.png)

같은 '비행기'라도 위에서 본 그림, 옆모습, 선 몇 개로 끝낸 그림이 섞여 있습니다. 이 다양성이 이 데이터셋의 핵심입니다. 사람마다 다른 그림을 **한 주제로 묶어 주는 것**, 그게 머신러닝이 하는 일입니다.

> 데이터를 직접 구경하려면 [quickdraw.withgoogle.com/data](https://quickdraw.withgoogle.com/data){:target="_blank"} 에서 주제를 골라 보세요. 이상한 그림을 발견하면 신고(flag)도 할 수 있습니다.
>
> 참고로 원본 데이터 저장소는 2025년 3월 11일부터 **읽기 전용(보관) 상태**로 전환되었습니다. 새 데이터가 추가되지는 않지만, 기존 5천만 장과 문서는 계속 내려받아 쓸 수 있습니다.

## 4. 파이썬으로 낙서 데이터 꺼내 보기

여기서부터는 파이썬 실습입니다. 게임만 하고 끝내기 아쉬우니, 데이터셋에서 고양이 낙서 한 장을 꺼내 파일로 저장해 보겠습니다. (설치부터 저장까지 더 자세한 과정은 [4편 GIF 애니메이션 저장](/ai/quickdraw-gif-animation/)에 정리했습니다.)

### 4-1. 라이브러리 설치

```bash
pip install quickdraw
```

![pip install quickdraw 실행 화면](https://user-images.githubusercontent.com/47412229/194273702-96973813-deda-4fbe-8f67-b842fca9b89e.png)

### 4-2. 고양이 낙서 하나 가져오기

```python
from quickdraw import QuickDrawData

qd = QuickDrawData()
cat = qd.get_drawing("cat")
print(cat)
```

```text
QuickDrawing key_id=4827440083894272
```

`get_drawing(name, index)`는 주제 이름(`cat`, `airplane` 등)으로 낙서 하나를 가져옵니다. 인덱스를 생략하면 **매번 다른 낙서**가 나옵니다. `key_id`는 낙서마다 붙은 고유 번호입니다.

### 4-3. 낙서에 담긴 정보 확인하기

```python
print(cat.name)          # 주제 이름 (cat)
print(cat.key_id)        # 고유 번호
print(cat.countrycode)   # 그린 사람의 국가 코드 (예: US)
print(cat.recognized)    # 그때 AI가 정답으로 인식했는지 (True/False)
print(cat.timestamp)     # 작성 시각
print(cat.no_of_strokes) # 획 수
print(cat.strokes)       # 획별 (x, y) 좌표 목록
```

`image_data`와 `strokes`에는 그림을 이루는 좌표가 들어 있습니다. 좌표를 순서대로 이으면 원래 낙서가 됩니다. 좌표 범위는 **0~255, 왼쪽 위가 (0, 0)** 입니다.

![속성 값을 출력해 본 화면](https://user-images.githubusercontent.com/47412229/194285826-96470262-0220-441d-913d-35c3f26b2496.png)

### 4-4. 파일로 저장하고 화면으로 보기

```python
cat.image.save("my_cat.gif")   # GIF로 저장
cat.image.show()               # 기본 이미지 뷰어로 열기
```

![my_cat.gif 저장 결과](https://user-images.githubusercontent.com/47412229/194287774-3a4091e3-3225-4b0d-acba-dd6a082ec860.png)

저장된 파일은 흰 배경에 검은 선의 고양이입니다. 실행할 때마다 다른 고양이가 나오니 몇 번 돌려 보세요. 어떤 고양이는 귀와 수염이 또렷하고, 어떤 고양이는 선 두 개로 끝나 있습니다. **사람이 그린 낙서의 편차**를 몸으로 느끼는 것이 이 데이터셋을 이해하는 가장 빠른 길입니다.

한 장만 보면 심심하니, 다음 편에서는 **고양이 1,000장을 한 번에** 불러와 봅니다. (→ [2편 데이터 불러오기](/ai/quickdraw2/))

## 5. 자주 묻는 질문(FAQ)

**Q. 퀵드로우 게임은 어디서 하나요? 설치가 필요한가요?**
A. [quickdraw.withgoogle.com](https://quickdraw.withgoogle.com/){:target="_blank"} 에서 바로 시작합니다. 설치·로그인·결제가 없고, PC와 휴대폰 브라우저 모두에서 됩니다.

**Q. 한 문제당 시간과 문제 수는 정해져 있나요?**
A. 한 주제당 **20초**, 한 판에 **6문제**입니다. 판을 마치면 결과 화면에서 내 그림이 어떻게 인식됐는지 확인할 수 있고, 다시 하면 새로운 주제가 나옵니다.

**Q. 휴대폰(모바일)에서도 할 수 있나요?**
A. 됩니다. 모바일 브라우저로 접속해 손가락으로 그리면 됩니다. 화면이 작아 20초가 더 짧게 느껴지니, 되도록 가로로 돌려서 하시길 권합니다.

**Q. 퀵드로우 데이터는 무료로 쓸 수 있나요? 저작권은요?**
A. 공개 데이터셋은 **CC BY 4.0** 라이선스입니다. 출처(Quick, Draw! Dataset, Google)를 표시하면 학습·연구·작품 제작에 쓸 수 있습니다. 게임 화면 자체를 캡처해 소개하는 것도 출처를 밝히면 문제없습니다.

**Q. 게임이 안 열리거나 화면이 하얗게 나옵니다.**
A. ① 브라우저 광고 차단 확장 프로그램을 잠시 끄고, ② 시크릿 창에서 다시 열어 보고, ③ 회사·학교 네트워크라면 다른 네트워크(휴대폰 핫스팟)로 시도해 보세요. 구글 서비스이므로 네트워크 차단이나 오래된 브라우저가 가장 흔한 원인입니다.

**Q. AI가 제 그림을 못 맞히는데 제가 그림을 못 그리는 건가요?**
A. 아닙니다. 20초라는 시간 제한 때문에 **획이 적거나 특징이 빠진 그림**은 사람도 못 맞힙니다. 우리가 분석한 8개 주제 중 '고양이'의 인식률이 86.2%로 가장 낮았습니다(→ [5편 데이터 분석](/ai/quickdraw-mosaic-analysis/)). 귀·수염·꼬리처럼 **고양이를 고양이답게 만드는 요소**를 먼저 그려 보세요.

> **파이썬이 궁금해졌다면** — 이 블로그에서 클릭이 가장 많이 나오는 글들입니다.
>
> - [파이썬 문법 1편, 변수와 자료형부터](/python/python-grammar-01-variables-types-io/)
> - [파이썬 문법 5편, 리스트·딕셔너리 자료구조](/python/python-grammar-05-data-structures/)
> - [파이썬 문법 8편, 파일 읽기와 예외 처리](/python/python-grammar-08-files-exceptions/)

## 6. 정리 — 이 시리즈에서 이어지는 이야기

- 퀵드로우는 **6문제 × 20초**의 낙서 게임이고, [quickdraw.withgoogle.com](https://quickdraw.withgoogle.com/){:target="_blank"} 에서 바로 할 수 있습니다.
- AI는 완성된 그림이 아니라 **획의 순서와 좌표**를 보고 판단합니다.
- 그 결과물이 **345개 주제, 약 5천만 장**의 공개 데이터셋(CC BY 4.0)이 되었습니다.
- 파이썬 `quickdraw` 패키지로 이 데이터를 **내 컴퓨터로 가져와** 저장하고 분석할 수 있습니다.

| 편 | 다루는 것 |
|---|---|
| **1편 (이 글)** | 게임 하는 법, AI 원리, 데이터셋 소개, 첫 코드 |
| [2편](/ai/quickdraw2/) | `QuickDrawDataGroup`으로 같은 주제 낙서 묶음 다루기 |
| [3편](/ai/quickdraw3/) | matplotlib로 그리기, 좌표가 뒤집히는 이유, 애니메이션 반복 |
| [4편](/ai/quickdraw-gif-animation/) | 낙서를 움직이는 **GIF 애니메이션**으로 저장하기 |
| [5편](/ai/quickdraw-mosaic-analysis/) | 낙서 100장 모자이크, 인식률·획 수 **데이터 분석** |
| [6편](/ai/quickdraw-doodle-classifier/) | 데이터로 **손그림 분류기** 직접 학습시키기 (정확도 82.5%) |

인공지능 공부의 시작은 반드시 어려울 필요가 없습니다. 때로는 20초 동안 그린 엉성한 고양이 한 마리에서 시작될 수도 있습니다. 😊

---

> **데이터 출처** — 이 글의 손그림 데이터는 [Google Creative Lab — Quick, Draw! Dataset](https://github.com/googlecreativelab/quickdraw-dataset){:target="_blank"} ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/){:target="_blank"})을 활용했습니다.
