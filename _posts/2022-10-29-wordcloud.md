---
layout: single
title: "파이썬 워드 클라우드 만들기: 코랩 한글 폰트 설정까지"
excerpt: "네이버 뉴스 제목을 모아 워드 클라우드를 그립니다. 크롤링, konlpy 형태소 분석, 빈도 세기, 코랩 한글 폰트 설정의 네 단계를 순서대로 정리했습니다."
classes: wide
toc: true
categories: [Python]
tags: [데이터 분석, 파이썬, 코랩]
description: "네이버 뉴스 제목을 모아 워드 클라우드를 그립니다. 크롤링, konlpy 형태소 분석, 빈도 세기, 코랩 한글 폰트 설정의 네 단계를 순서대로 정리했습니다."
redirect_from: ["/python project/wordcloud/"]
---


### 📌 한눈에 보기

| 단계 | 할 일 | 핵심 |
|---|---|---|
| 1 | 형태소 분석으로 단어 추출 | `konlpy`의 Okt / Komoran |
| 2 | 빈도 세기 | `Counter` |
| 3 | 한글 폰트 지정 | 코랩은 나눔폰트 경로를 직접 지정 |
| 4 | 그리기 | `WordCloud().generate_from_frequencies()` |

워드 클라우드는 글에서 자주 나온 단어를 **크기로** 보여 주는 그림입니다. 이 글에서는 코랩(Colab)에서 네이버 뉴스 제목을 모아 워드 클라우드를 만드는 과정을 정리합니다.

전체 흐름은 네 단계입니다.

1. 뉴스 제목 수집(크롤링)
2. 형태소 분석으로 명사·형용사만 추출
3. 빈도 세기
4. 워드 클라우드로 그리기

## 1. 코랩 ipynb → md 변환

작성한 노트북을 블로그에 올리기 위해 마크다운으로 바꾸는 방법입니다. 드라이브를 마운트한 뒤 `nbconvert`를 실행합니다.

```python
from google.colab import drive
drive.mount("/content/drive")
!jupyter nbconvert --to markdown "/content/drive/MyDrive/Colab Notebooks/wordcloud.ipynb"
```

## 2. 코랩에 나눔 폰트 설치

워드 클라우드는 지정한 폰트 파일을 직접 읽습니다. 폰트가 없으면 **한글이 네모(□)로 깨져** 나옵니다. 코랩에는 나눔 폰트가 기본으로 없으므로 설치해 줍니다.

```python
!sudo apt-get install -y fonts-nanum
!sudo fc-cache -fv
!rm ~/.cache/matplotlib -rf
```

마지막 줄이 중요합니다. matplotlib은 폰트 목록을 캐시하는데, 폰트를 새로 설치해도 캐시가 남아 있으면 인식하지 못합니다. 캐시를 지우고 나서 **런타임을 다시 시작**하면 확실합니다.

## 3. 패키지 설치

```python
!pip install wordcloud
!pip install konlpy
!pip install requests
!pip install bs4
```

> ⚠️ 원문에는 `!pip install collection`도 있었지만, 이는 잘못된 줄입니다. 표준 라이브러리 이름은 `collections`이고 이미 파이썬에 들어 있으므로 **설치할 필요가 없습니다.**
>
> `konlpy`는 내부적으로 자바(JVM)를 사용합니다. 코랩에는 자바가 이미 설치되어 있지만, 내 PC에서 실행할 때는 JDK가 필요하고 `JAVA_HOME` 설정이 없으면 `JVMNotFoundException`이 납니다.

## 4. 원문 소스 코드

```python
from bs4 import BeautifulSoup
import requests
from konlpy.tag import Twitter
from collections import Counter
from wordcloud import WordCloud
import matplotlib.pyplot as plt

search_word = "안산공업고등학교"
start_num = 1
title_list = []
#print(req)

def get_title(start_num, end_num) :

  while start_num <= end_num :
    url = 'https://search.naver.com/search.naver?where=news&sm=tab_jum&query={}&start={}'.format(search_word,start_num)
    req = requests.get(url)

    if req.ok :
      html = req.text
      soup = BeautifulSoup(html, "html.parser")
      #print(soup)
      titles = soup.select('.news_tit')
      for title in titles :
        title_list.append(title['title'])
    start_num += 1
  #print(title_list)
  #print(len(title_list))
get_title(1, 10)

def make_wordcloud(word_count) :
  twitter = Twitter()
  sentences_tag = []
  for sentence in title_list :
    morph = twitter.pos(sentence)
    sentences_tag.append(morph)
    #print(morph)
    #print("-" * 30)
  #print(sentences_tag)
  #print("\n" * 3)

  noun_adj_list = []

  for sentence in sentences_tag :
    for word, tag in sentence :
      if tag in ['Noun', 'Adjective'] :
        noun_adj_list.append(word)

  counts = Counter(noun_adj_list)
  tags = counts.most_common(word_count)
  #print(tags)

  wc = WordCloud(font_path = '/usr/share/fonts/truetype/nanum/NanumBarunGothic.ttf', background_color='white', width=800, height=600)
  print(dict(tags))
  plt.rc('font', family='NanumBarunGothic')
  cloud = wc.generate_from_frequencies(dict(tags))
  plt.figure(figsize=(10,8))
  plt.axis('off')
  plt.imshow(cloud)
  plt.show()


make_wordcloud(10)
```

## 5. 코드 설명

### 제목 수집

네이버 뉴스 검색 결과 페이지는 `start` 파라미터로 페이지를 넘깁니다. `start=1`, `start=11`, … 처럼 10개 단위로 넘어가며 제목을 모읍니다. 제목 요소의 클래스가 `news_tit`이고, 화면에 보이는 텍스트 대신 `title` 속성에 원문 제목이 들어 있습니다.

### 형태소 분석

`pos()`는 문장을 `(단어, 품사)` 쌍의 목록으로 나눠 줍니다. 여기서 `Noun`(명사)과 `Adjective`(형용사)만 남깁니다. 조사·어미는 빈도만 높이고 의미는 없어서 걸러 내는 것입니다.

### 빈도 세기와 시각화

`Counter.most_common(n)`으로 상위 n개를 뽑고, `generate_from_frequencies()`에 `{단어: 빈도}` 딕셔너리를 넘기면 워드 클라우드가 만들어집니다.

## 6. 지금 실행하면 달라지는 부분

2022년에 쓴 코드라 그대로는 돌아가지 않는 부분이 있습니다.

| 항목 | 원문 | 지금 |
|---|---|---|
| 형태소 분석기 이름 | `from konlpy.tag import Twitter` | `from konlpy.tag import Okt` |
| `pip install collection` | 설치 시도 | 불필요 (`collections`는 표준 라이브러리) |
| 네이버 뉴스 HTML | `.news_tit` 셀렉터 | 사이트 개편으로 셀렉터가 바뀔 수 있음 |
| 요청 예절 | 바로 연속 요청 | 간격(`sleep`)을 두고, 과도한 수집은 피하기 |

`Twitter`는 예전 이름이고 지금은 **`Okt`** 가 정식 이름입니다. 하위 호환용 별칭이 남아 있는 버전도 있지만, 새로 작성하는 코드라면 `Okt`를 쓰세요.

크롤링은 상대 사이트의 HTML 구조에 의존합니다. 구조가 바뀌면 `soup.select('.news_tit')`이 빈 목록을 돌려주고, 그러면 워드 클라우드가 아니라 **빈 화면**을 보게 됩니다. 그래서 아래 수정판에서는 수집 결과 개수를 먼저 확인하도록 했습니다.

> ⚠️ 크롤링 전에 대상 사이트의 `robots.txt`와 이용약관을 확인하세요. 개인 학습용으로 소량 수집하는 것과 대량으로 긁어 가는 것은 다릅니다.

## 7. 수정판 코드

```python
import time
from collections import Counter

import matplotlib.pyplot as plt
import requests
from bs4 import BeautifulSoup
from konlpy.tag import Okt
from wordcloud import WordCloud

SEARCH_WORD = "안산공업고등학교"
HEADERS = {"User-Agent": "Mozilla/5.0"}     # 기본 브라우저로 인식시키기


def get_titles(keyword, pages=3):
    """뉴스 제목을 모아 리스트로 돌려준다. 한 페이지에 10개씩."""
    titles = []
    for page in range(pages):
        start = page * 10 + 1
        url = ("https://search.naver.com/search.naver"
               f"?where=news&sm=tab_jum&query={keyword}&start={start}")
        res = requests.get(url, headers=HEADERS, timeout=10)
        if not res.ok:
            print("요청 실패:", res.status_code, url)
            break

        soup = BeautifulSoup(res.text, "html.parser")
        found = soup.select(".news_tit")
        if not found:
            print("제목을 찾지 못했습니다. 셀렉터를 확인하세요:", url)
            break

        titles += [t.get("title") or t.get_text(strip=True) for t in found]
        time.sleep(1)          # 상대 서버에 부담을 주지 않는다

    return titles


def make_wordcloud(titles, top_n=30):
    okt = Okt()

    words = []
    for title in titles:
        for word, tag in okt.pos(title):
            if tag in ("Noun", "Adjective") and len(word) > 1:
                words.append(word)

    counts = Counter(words).most_common(top_n)
    print(dict(counts))

    wc = WordCloud(
        font_path="/usr/share/fonts/truetype/nanum/NanumBarunGothic.ttf",
        background_color="white",
        width=800,
        height=600,
    )
    cloud = wc.generate_from_frequencies(dict(counts))

    plt.rc("font", family="NanumBarunGothic")
    plt.figure(figsize=(10, 8))
    plt.axis("off")
    plt.imshow(cloud)
    plt.show()


titles = get_titles(SEARCH_WORD, pages=3)
print("수집한 제목 수:", len(titles))
make_wordcloud(titles)
```

원문 대비 달라진 점은 다섯 가지입니다.

- `Twitter` → `Okt`
- 수집 결과가 0건일 때 이유를 알 수 있게 안내 문구 출력
- `User-Agent` 헤더와 `timeout` 지정
- 요청 사이 1초 간격
- 한 글자 단어(`len(word) > 1`) 제거로 의미 없는 조각 줄이기

## 자주 하는 실수

- **한글이 네모로 나온다** → 폰트 경로가 틀렸거나 폰트 캐시가 남아 있습니다. `fc-list | grep -i nanum`으로 경로를 확인하고 `~/.cache/matplotlib`을 지운 뒤 런타임을 재시작하세요.
- **`JVMNotFoundException`** → `konlpy`는 자바가 필요합니다. JDK 설치 후 `JAVA_HOME`을 지정하세요.
- **`ModuleNotFoundError: No module named 'konlpy'`** → 코랩 런타임을 재시작하면 `!pip install`로 설치한 패키지가 유지되지만, 런타임을 **초기화**하면 사라집니다. 다시 설치하세요.
- **제목이 0건** → 사이트 구조 변경입니다. 브라우저 개발자 도구로 실제 클래스명을 확인해 셀렉터를 고치세요.
- **관련 없는 단어가 1등** → 조사·보통명사가 섞인 경우입니다. 불용어 목록(`제외할 단어`)을 만들어 걸러 내면 결과가 훨씬 깔끔해집니다.

## 정리

- 워드 클라우드는 "수집 → 형태소 분석 → 빈도 → 시각화" 네 단계로 만들 수 있습니다.
- 한글 폰트 설정이 가장 자주 발목을 잡습니다.
- 크롤링 코드는 언제든 깨질 수 있으니, **결과 개수를 확인하는 방어 코드**를 꼭 넣으세요.

```python
# 불용어를 걸러 내는 한 줄 예시
STOPWORDS = {"학교", "있는", "합니다"}
words = [w for w in words if w not in STOPWORDS]
```
