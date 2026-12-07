---
layout: single
title: "[python] 인공지능 스피커 만들기"
excerpt: "TTS와 STT, 웹 크롤링을 합쳐 인공지능 스피커를 흉내 내는 프로그램을 만듭니다. 말을 알아듣고 날씨와 뉴스를 읽어 주는 흐름과 전체 코드를 담았습니다."
classes: wide
toc: true
toc_sticky: true
categories: [Python]
tags: [python, TTS, STT, gTTS, SpeechRecognition, BeautifulSoup, 인공지능스피커, 파이썬프로젝트]
---

안녕하세요! 오늘은 지금까지 따로따로 다뤘던 **TTS(음성 합성)** 와 **STT(음성 인식)**, 그리고 **웹 크롤링**을 하나로 합쳐 봅니다. 목표는 스마트 스피커처럼 **말을 걸면 알아듣고 음성으로 대답하는 프로그램**입니다.

"오늘 날씨 어때?"라고 말하면 날씨를, "뉴스 들려줘"라고 하면 주요 뉴스 다섯 줄을 읽어 줍니다. 운세와 농담도 준비해 두었습니다.

이 글에서 쓰는 라이브러리는 아래 글에서 각각 자세히 설명했으니, 처음 보는 분은 먼저 읽고 오시면 훨씬 수월합니다.

- [TTS(Text to Speech) / 음성합성](https://kig2929kig.github.io/python/tts/)
- [STT(Speech To Text) / 음성인식](https://kig2929kig.github.io/python/stt/)
- [파이썬 워드 클라우드](https://kig2929kig.github.io/python/wordcloud/)

---

## 🎯 1. 무엇을 만드나

프로그램은 크게 네 단계로 움직입니다.

1. **듣기** — 마이크 입력을 계속 기다린다.
2. **알아듣기** — 말이 끝나면 구글 음성 인식으로 글자로 바꾼다.
3. **판단하기** — 문장 안에 어떤 단어가 들어 있는지 보고 할 일을 고른다.
4. **대답하기** — 준비된 문장을 음성으로 읽어 준다.

| 기능 | 사용하는 라이브러리 | 데이터 출처 |
| --- | --- | --- |
| 음성 읽기(TTS) | `gTTS`, `playsound` | 구글 번역 TTS |
| 음성 인식(STT) | `SpeechRecognition`, `PyAudio` | 구글 음성 인식 |
| 뉴스 | `feedparser` | 구글 뉴스 RSS |
| 날씨·운세 | `requests`, `BeautifulSoup` | 네이버 검색 결과 화면 |
| 대기·난수 | `time`, `random` | 표준 라이브러리 |

인식된 문장에 키워드가 **들어 있는지**(`in` 연산자)만 확인하므로, "오늘 날씨 알려줘"든 "날씨 어때"든 똑같이 날씨로 분기됩니다. 이 단순한 방식 덕분에 코드가 짧고 읽기 쉽습니다.

---

## 🧰 2. 준비물과 설치

- 파이썬 3.8 이상, 마이크가 달린 PC(라즈베리파이도 가능), 인터넷 연결
- 아래 패키지를 설치합니다.

```bash
pip install SpeechRecognition gtts feedparser
pip install playsound==1.2.2
```

> ⚠️ `playsound`는 최신 버전(1.3.0)에서 파이썬 3.11 이상과 충돌하는 문제가 있어 **1.2.2로 고정**하는 편이 안전합니다.

마이크를 쓰려면 `PyAudio`가 따로 필요합니다. 운영체제마다 설치 방법이 다릅니다.

| 운영체제 | 설치 명령 |
| --- | --- |
| Windows | `pip install pyaudio` (실패하면 `pip install pipwin` 후 `pipwin install pyaudio`) |
| macOS | `brew install portaudio` 후 `pip install pyaudio` |
| 라즈베리파이·우분투 | `sudo apt install python3-pyaudio` |

준비가 끝났으면 농담으로 읽어 줄 `joke.txt`를 코드와 같은 폴더에 만들어 둡니다. 형식은 **질문,대답** 한 줄씩입니다.

---

## ⚙️ 3. 핵심 동작 원리

### 3-1. 마이크를 열고 백그라운드로 계속 듣기

`recognize_google()`을 반복문 안에서 부르면 말이 끝날 때까지 프로그램이 멈춰 있습니다. 대신 `listen_in_background()`를 쓰면 **별도 스레드**가 마이크를 계속 듣고, 말이 끝날 때마다 콜백 함수를 불러 줍니다.

```python
rec = sr.Recognizer()
mic = sr.Microphone(0)
my_tts("무엇을 도와드릴까요?")
stop_listening = rec.listen_in_background(mic, callback)
while True:
    time.sleep(0.1)
```

`while True`는 프로그램이 끝나지 않게 붙잡아 두는 역할입니다. 실제 작업은 콜백(`callback`)에서 일어납니다.

### 3-2. 콜백에서 문장을 꺼내 라우팅하기

콜백은 인식 결과를 `ai()`에 넘기고, `ai()`가 키워드로 분기합니다.

| 사용자가 말한 단어 | 실행되는 함수 | 하는 일 |
| --- | --- | --- |
| 뉴스 | `my_news()` | 구글 뉴스 RSS에서 제목 5개를 읽는다 |
| 날씨 | `weather_info()` | 네이버 날씨의 현재 기온·체감·습도·미세먼지를 읽는다 |
| 운세 | `fortune()` | 네이버 운세에서 오늘의 문장과 띠별 운세를 읽는다 |
| 농담 | `joke.txt` | 파일에서 무작위로 한 줄을 골라 질문과 대답을 읽는다 |
| 종료 | `stop_listening()` | 듣기를 멈추고 인사한다 |

### 3-3. 음성을 만들고 지우기

`my_tts()`는 문장을 `voice.mp3`로 저장해 재생한 뒤 파일을 삭제합니다. 매번 같은 파일 이름을 쓰므로, 재생이 끝난 파일을 지워 두지 않으면 다음 재생과 겹칩니다.

---

## 💻 4. 전체 코드

아래 코드는 라이브러리가 없으면 스스로 설치를 시도하는 부분까지 포함한 완성본입니다. 그대로 저장해 실행하면 됩니다.

```python

import sys, os, time, random
import requests
from bs4 import BeautifulSoup

# lib install
###############################################################
try :                                                         #
    import speech_recognition as sr                           #
    from gtts import gTTS                                     #
    import feedparser                                         #
    from playsound import playsound                           #
except ImportError :                                          #
    os.system('python.exe -m pip install --upgrade pip')      #
    os.system('pip install SpeechRecognition')                #
    os.system('pip install gtts')                             #
    os.system('pip install feedparser')                       #
    os.system('pip install playsound==1.2.2')                 #
    sys.exit()                                                #
###############################################################

# TTS(Text to Speech)
###############################################################
def my_tts(text) :                                            #
    print('[AI] : ' + text)                                   #
    tts = gTTS(text = text, lang='ko')                        #
    file_name = 'voice.mp3'                                   #
    tts.save(file_name)                                       #
                                                              #
    p = playsound(file_name, True)                            #
    if os.path.exists(file_name) :                            #
        os.remove(file_name)                                  #
                                                              #
###############################################################

# RSS - google news feed
###############################################################
def my_news() :                                               #
    url = "https://news.google.com/rss?hl=ko&gl=KR&ceid=KR:ko"#
    news_data = []                                            #
    news_rss = feedparser.parse(url)                          #
    for title in news_rss.entries :                           #
        news_data.append(title.title)                         #
    return news_data                                          #
###############################################################

# weather
################################################################################################################################
def weather_info() :                                                                                                           #
                                                                                                                               #
    url_weather = 'https://search.naver.com/search.naver?where=nexearch&sm=top_hty&fbm=1&ie=utf8&query=%EB%82%A0%EC%94%A8'     #
    html = requests.get(url_weather)                                                                                           #
    soup = BeautifulSoup(html.text, 'html.parser')                                                                             #
                                                                                                                               #
    #지역                                                                                                                      #
    location = soup.find('div', {'class': 'title_area _area_panel'}).find('h2', 'title').text                                  #
    #날씨 정보                                                                                                                 #
    weather = soup.find('div', {'class': 'weather_info'})                                                                      #
    #현재 온도                                                                                                                 #
    temp = weather.find('div', {'class': 'temperature_text'}).text.strip()[5:-1]                                               #
    #날씨 상태                                                                                                                 #
    status = weather.find('span', {'class':'weather before_slash'}).text                                                       #
    #체감                                                                                                                      #
    term = weather.find('dl',  {'class':'summary_list'}).find('dd', {'class':'desc'})                                          #
    term1 = term.text.strip()[:-1]                                                                                             #
    #습도                                                                                                                      #
    term2 = term.find_next('dd', {'class':'desc'}).text.strip()                                                                #
    #미세먼지                                                                                                                  #
    report = weather.find('ul',  {'today_chart_list'}).text.strip()                                                            #
                                                                                                                               #
    today = "오늘 {0} 날씨입니다. 현재 온도는 {1}도, 체감 온도는 {2}도, 습도 {3} 입니다.".format(location, temp, term1, term2) #
    today = today + report + "입니다. 오늘의 날씨 정보였습니다."                                                               #
                                                                                                                               #
    return today                                                                                                               #
################################################################################################################################

#STT : Speech to Text
########################################################################################
def callback(rec, audio) :                                                             #
                                                                                       #
    try :                                                                              #
                                                                                       #
        speech = rec.recognize_google(audio, language='ko', show_all=True )            #
                                                                                       #
        if speech == [] :                                                              #
            pass                                                                       #
        else :                                                                         #
            speech = str(speech['alternative'][0]['transcript'])                       #
            print("[USER] : " + speech)                                                #
            ai(speech)                                                                 #
                                                                                       #
    except sr.UnknownValueError:                                                       #
        print("Google 음성 인식이 오디오를 이해할 수 없습니다.")                       #
    except sr.RequestError as e:                                                       #
        print("Google 음성 인식 서비스에서 결과를 요청할 수 없습니다.; {0}".format(e)) #
########################################################################################

#fortune
#################################################################################################################################
def fortune() :                                                                                                                 #
    url = 'https://search.naver.com/search.naver?where=nexearch&sm=tab_etc&qvt=0&query=%EB%A7%90%EB%9D%A0%20%EC%9A%B4%EC%84%B8' #
    lst = list()                                                                                                                #
    year = list()                                                                                                               #
    fortune_today = list()                                                                                                      #
    htmls = requests.get(url)                                                                                                   #
                                                                                                                                #
    if htmls.status_code == 200 : # <response [200]> - connected to the Internet!                                               #
        #print(htmls)                                                                                                           #
        #print(htmls.text)                                                                                                      #
        bs = BeautifulSoup(htmls.content, 'html.parser')                                                                        #
                                                                                                                                #
        for meta in bs.find_all('dd'):                                                                                          #
            lst.append(meta.get_text())                                                                                         #
        for meta in bs.find_all('dt'):                                                                                          #
            year.append(meta.get_text())                                                                                        #
        for meta in bs.find_all('p', class_="text _cs_fortune_text"):                                                           #
            fortune_today.append(meta.get_text())                                                                               #
                                                                                                                                #
    else :                                                                                                                      #
        print("Not connected to Internet!")                                                                                     #
                                                                                                                                #
    #title = year[2]                                                                                                            #
    #print(title.center(shutil.get_terminal_size().columns) + '\n')                                                             #
    #print(fortune_today[0]) #오늘 0 : 내일 1 등                                                                                #
    #print(lst[2])                                                                                                              #
                                                                                                                                #
    return fortune_today[0] + lst[2]                                                                                            #
#################################################################################################################################

#####################################################################################
def ai(speech) :                                                                    #
                                                                                    #
    if '뉴스' in speech :                                                           #
        texts = my_news()                                                           #
        my_tts('오늘 주요 뉴스입니다.')                                             #
        for text in texts[0:5] :                                                    #
            my_tts(text)                                                            #
    elif '날씨' in speech :                                                         #
        my_tts(weather_info())                                                      #
    elif '운세' in speech :                                                         #
        my_tts(fortune())                                                           #
    elif '농담' in speech :                                                         #
        f = open("joke.txt", "r", encoding="utf8")                                  #
        lines = f.readlines()                                                       #
        rnd = random.randint(0,len(lines)-1)                                        #
        temp = lines[rnd]                                                           #
        q, a = temp.split(",")                                                      #
        f.close()                                                                   #
        my_tts(q)                                                                   #
        my_tts(a)                                                                   #
    elif '종료' in speech :                                                         # 
        my_tts("다음에 또 만나요")                                                  #
        stop_listening(wait_for_stop=False)                                         #
    else :                                                                          #
        my_tts("다시 한번 말씀해주세요.")                                           #
                                                                                    #
#####################################################################################    

rec = sr.Recognizer()
try :
    mic = sr.Microphone(0)
except :
    os.system('pip install PyAudio')                           
    os.exit()
my_tts("무엇을 도와드릴까요?")
stop_listening = rec.listen_in_background(mic, callback)

while True :
    time.sleep(0.1)

```

---

## 🃏 5. 농담 파일(joke.txt) 준비

`joke.txt`는 아래처럼 **질문,대답**을 쉼표로 구분해 한 줄에 하나씩 넣습니다. 파일이 없으면 `FileNotFoundError`가 나므로, 코드와 같은 폴더에 꼭 만들어 두세요.

```
세상에서 가장 비싼 동물은?,백조
내가 화상통화를 안 하는 이유는?,뜨거워서
자동차가 울면?,잉카
도둑이 제일 좋아하는 아이스크림은?,보석바
반성문을 영어로 쓰면?,글로벌
개가 사람을 가르친다는 네 글자로 하면?,개인지도
아이스크림이 죽은 이유는?,차가와서
많은 사람을 치료하는 것을 영어로 하면?,매니큐어
```

농담을 읽을 때는 `my_tts(q)`와 `my_tts(a)`를 연달아 부릅니다. 중간에 잠깐 쉬고 싶다면 두 줄 사이에 `time.sleep(0.5)`를 넣어 보세요.

---

## ⚠️ 6. 자주 겪는 오류와 해결

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `OSError: No Default Input Device Available` | 마이크를 찾지 못함 | `sr.Microphone.list_microphone_names()`로 목록을 확인하고 `Microphone(인덱스)`를 바꾼다 |
| `AttributeError: 'NoneType' object has no attribute 'find'` | 네이버 화면 구조가 바뀌어 선택자가 빗나감 | 선택자를 다시 확인하거나 날씨 API로 바꾼다 |
| `playsound`에서 `TypeError`·`AppKit` 오류 | 1.3.0 버전과 파이썬 버전 충돌 | `pip install playsound==1.2.2` |
| `sr.UnknownValueError` | 말이 작거나 주변이 시끄러움 | `rec.adjust_for_ambient_noise(mic, duration=1)`로 주변 소음을 보정한다 |
| `gTTS`가 아무 소리도 내지 않음 | 인터넷 차단, 또는 mp3 재생 장치 없음 | 네트워크 확인, 라즈베리파이면 `sudo apt install mpg123` 등 재생기 설치 |
| 인식은 되는데 계속 "다시 한번 말씀해주세요" | 키워드가 문장에 없음 | `ai()`의 키워드 목록에 원하는 단어를 추가한다 |

---

## 🚀 7. 더 나아가기

이 코드는 배우기 좋게 짜인 **입문용 구조**입니다. 실제로 오래 켜 두려면 아래를 손보는 편이 좋습니다.

- **크롤링 대신 API** — 네이버 화면은 자주 바뀌어 날씨·운세 크롤링이 쉽게 깨집니다. 날씨는 OpenWeatherMap 같은 API로 바꾸면 안정적입니다.
- **예외 처리** — 함수 하나가 실패하면 프로그램 전체가 멈추지 않도록 `try/except`로 감싸고, 실패하면 "지금은 정보를 가져올 수 없어요"라고 말하게 합니다.
- **핫워드** — 지금은 주변의 아무 말이나 인식합니다. "헤이 스피커" 같은 시작 단어를 확인한 뒤에만 반응하게 만들면 오작동이 줄어듭니다.
- **로컬 음성 인식** — 구글 인식은 인터넷이 필요합니다. 오프라인에서는 `whisper` 같은 로컬 모델을 검토할 수 있습니다.

---

## 📝 8. 정리

1. `listen_in_background()`로 마이크를 계속 듣고, 콜백에서 인식 결과를 받는다.
2. 인식된 문장에 키워드가 **포함되어 있는지**만 확인하면 간단하게 기능을 나눌 수 있다.
3. `my_tts()`는 mp3를 만들고 재생한 뒤 지우는 세 단계로 동작한다.
4. 크롤링으로 만든 기능은 화면 구조가 바뀌면 깨지므로, 오래 쓸 생각이라면 API로 바꾸는 편이 좋다.

직접 실행해 보고, 나만의 키워드(예: "시간", "타이머")를 하나 추가해 보세요. 그 한 줄이 이 프로그램을 내 것으로 만드는 가장 빠른 방법입니다. 😊
