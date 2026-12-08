---
layout: single
title: "[Kodi #01] 라즈베리파이3에 Kodi 설치하기 — Raspberry Pi OS Lite에서도 OK"
excerpt: "Raspberry Pi OS Lite에 Kodi를 설치하고 첫 화면까지 띄우는 전 과정을 정리했습니다. 설치 명령부터 IPTV·InputStream·Samba 애드온, 첫 실행 때 나오는 경고 메시지 해석, 한글 글꼴 깨짐 해결까지 한 번에 따라 합니다."
classes: wide
toc: true
toc_sticky: true
date: 2026-12-08 20:40:00 +0900
categories: [Linux]
tags: [라즈베리파이, 리눅스, 개발 환경]
---

> 📺 **라즈베리파이 Kodi 구축·설정 시리즈 (전 8편)**
> **1편 · 라즈베리파이3에 Kodi 설치** · [시리즈 전체 보기](/categories/#linux) · [2편 Samba로 영화 폴더 공유 →](/linux/kodi-02-samba-movie-library/)

![라즈베리파이3와 TV 앞에서 Kodi 설치를 준비하는 김부장](/assets/images/kodi-series/01-01-cover.jpg)

*거실 한쪽, 라즈베리파이3 한 대와 TV만 있으면 오늘부터 미디어 센터가 됩니다.*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

집에 굴러다니는 **라즈베리파이3 B+**가 하나 있습니다. 예전에 서버 테스트한다고 사 두고, 요즘은 전원만 꽂힌 채 먼지만 맞고 있었습니다.

"이거 버리기 아깝지 않나?"

혼이(제 옆에서 늘 반쯤 떠 있는 그 아이입니다)가 한마디 합니다.

> (혼이) "부장님, 그거 TV에 붙이면 미디어 플레이어 되는데요. Kodi라고, 예전에 XBMC라고 불리던 거요."

그래서 시작했습니다. **라즈베리파이3 B+ + Raspberry Pi OS Lite + Kodi 21 Omega**. 화면이 없는 Lite 버전에서도 Kodi는 충분히 잘 돌아갑니다. 오히려 필요 없는 데스크톱을 빼서 메모리를 아낄 수 있습니다.

이번 시리즈는 8편입니다. 설치부터 시작해서 라이브러리, 한글 설정, 자막·화질·오디오·리모컨까지 — 하나씩 막히는 지점을 풀어 가겠습니다.

---

## 오늘의 목표

1. 라즈베리파이 OS를 최신으로 업데이트하기
2. Kodi 21 설치하고 버전 확인하기
3. 영상 재생에 필요한 애드온 미리 깔아 두기(IPTV·InputStream·FFmpeg Direct·Samba)
4. 처음 실행하면 나오는 경고 메시지 뜻 알기
5. 한글로 바꾸고, 글꼴이 깨지면 해결하기
6. 시간대·화면·오디오까지 기본 세팅 끝내기

> 💡 이 글은 **라즈베리파이3 B+ / Raspberry Pi OS Lite (Debian Bookworm 기반)** 에서 실제로 진행한 내용입니다. Kodi는 Debian 패키지로 설치되는 **21.3** 버전입니다.

---

## 1. 시스템 업데이트부터

먼저 OS를 최신 상태로 맞춥니다. 라즈베리파이는 SD카드에 OS가 들어 있어서, 오래된 패키지를 그대로 두고 Kodi를 설치하면 의존성 문제가 생기기 쉽습니다.

```bash
sudo apt update
sudo apt full-upgrade -y
sudo reboot
```

![시스템 업데이트 명령과 각 줄의 의미를 정리한 그림](/assets/images/kodi-series/01-02-update.jpg)

*`apt update`는 목록 갱신, `apt full-upgrade -y`는 질문 없이 업그레이드, `reboot`은 재부팅입니다.*

| 명령 | 하는 일 |
|---|---|
| `sudo apt update` | 패키지 목록을 최신으로 갱신 |
| `sudo apt full-upgrade -y` | 설치된 패키지를 모두 최신으로 (의존성 변경까지) |
| `sudo reboot` | 재부팅 |

> ⚠️ 업데이트는 한 번에 10~20분 걸릴 수 있습니다. SSH로 붙어 있다면 재부팅 때 연결이 끊기므로, 다시 접속될 때까지 1~2분 기다립니다.

---

## 2. Kodi 설치하기

이제 본체를 설치합니다. Lite 버전에는 데스크톱이 없지만 Kodi는 자체적으로 화면을 띄우는 프로그램이라 문제없습니다.

```bash
sudo apt install kodi -y
```

![Kodi 설치 명령과 첫 실행 흐름을 설명한 그림](/assets/images/kodi-series/01-03-first-boot.jpg)

*라즈베리파이3에서는 설치에 **10~15분** 정도 걸립니다. SD카드 속도에 따라 더 걸릴 수 있습니다.*

설치가 끝나면 버전을 확인합니다.

```bash
kodi --version
```

정상이라면 다음과 비슷하게 나옵니다.

```text
Kodi from Debian Media Center 21.3 Debian package version: 3:21.3+dfsg-1+rpt2
Copyright (C) 2005-2025 Team Kodi from Debian - http://kodi.tv
```

여기서 `21.3`이 보이면 Kodi 21 Omega 계열이 제대로 설치된 것입니다.

---

## 3. 필요한 애드온은 미리 깔아 두기

Kodi를 켠 다음 GUI에서 하나씩 설치해도 되지만, **터미널에서 미리 설치하는 편이 훨씬 빠릅니다.** 나중에 영상을 재생하다가 "포맷을 지원하지 않습니다" 같은 메시지를 보는 일을 줄일 수 있습니다.

### 3-1. IPTV (PVR)

```bash
sudo apt install kodi-pvr-iptvsimple -y
```

IPTV(M3U 재생목록), 라이브 TV, EPG(편성표)를 쓰려면 필요합니다. **IPTV를 쓸 계획이 있다면 지금 같이 설치**하는 것이 좋습니다.

### 3-2. InputStream Adaptive

```bash
sudo apt install kodi-inputstream-adaptive -y
```

DASH, HLS 같은 스트리밍 프로토콜을 처리하는 Kodi 구성 요소입니다. 유튜브나 OTT 계열 애드온을 붙이면 대부분 이걸 요구합니다.

### 3-3. FFmpeg Direct

```bash
sudo apt install kodi-inputstream-ffmpegdirect -y
```

일부 네트워크 스트림이나 인터넷 미디어를 재생할 때 사용하는 입력 스트림 모듈입니다.

### 3-4. Samba

```bash
sudo apt install samba samba-common-bin -y
```

Windows 탐색기에서 라즈베리파이의 파일을 관리하고 싶을 때 씁니다. 2편에서 Windows의 영화 폴더를 Kodi에 물릴 때도 SMB를 쓰게 됩니다.

| 애드온 | 패키지 | 쓰임 |
|---|---|---|
| IPTV(PVR) | `kodi-pvr-iptvsimple` | M3U·라이브 TV·EPG |
| InputStream | `kodi-inputstream-adaptive` | DASH·HLS 스트리밍 |
| FFmpeg Direct | `kodi-inputstream-ffmpegdirect` | 네트워크 스트림 입력 |
| Samba | `samba samba-common-bin` | 파일 공유 |

---

## 4. Kodi 실행하기

SSH 세션에서 그냥 실행하면 됩니다.

```bash
kodi
```

잠시 뒤 TV(또는 HDMI 모니터)에 Kodi 홈 화면이 나타납니다. 처음에는 Estuary 스킨의 기본 화면이고, 메뉴가 전부 영어입니다.

![처음 켠 Kodi 홈 화면](/assets/images/kodi-series/01-04-harmless-logs.jpg)

*홈 화면이 떴다면 설치의 90%는 끝난 것입니다. 남은 건 세팅입니다.*

---

## 5. 첫 실행 때 나오는 메시지, 무서워하지 마세요

터미널에서 `kodi`를 실행하면 화면이 넘어가기 전에 로그가 쏟아집니다. 처음 보면 뭔가 크게 잘못된 것 같지만, **대부분은 정보 메시지**입니다.

![PipeWire·libva·font_clock 메시지의 의미를 정리한 그림](/assets/images/kodi-series/01-05-kodi-log.jpg)

*초보자가 가장 놀라는 세 줄: PipeWire, libva, font_clock. 셋 다 "치명적이지 않음"입니다.*

### 5-1. PipeWire 경고

```text
[W] pw.conf | can't load config client.conf
[E] pw.conf | can't load config client.conf
```

PipeWire 설정 파일(`client.conf`)을 찾지 못했다는 뜻입니다.

- Kodi 실행에는 큰 영향이 없는 경우가 많습니다.
- **Raspberry Pi OS Lite에서는 자주 보이는 메시지**입니다.
- 판단 기준은 간단합니다. **소리가 나면 무시**, 소리가 안 나면 오디오 설정을 봅니다.

### 5-2. libva 메시지

```text
libva info: VA-API version 1.22.0
Trying to open vc4_drv_video.so
va_openDriver() returns -1
```

Kodi가 "혹시 VA-API 하드웨어 가속을 쓸 수 있나?" 하고 확인해 본 흔적입니다. 라즈베리파이는 VA-API를 쓰지 않고 **DRM, V4L2, (구버전은) MMAL**을 씁니다. 그래서 `va_openDriver() returns -1`은 라즈베리파이에서 **거의 정상**입니다.

### 5-3. 폰트 메시지

```text
GUIFontManager::LoadTTF:
Couldn't load font name: font_clock(roboto-thin.ttf),
trying arial.ttf
```

스킨(Estuary)이 `roboto-thin.ttf`를 찾지 못해 **`arial.ttf`로 대체해서 쓴다**는 뜻입니다. 이것 자체는 심각한 오류가 아니지만, 뒤에서 설명할 **한글 글꼴 깨짐**의 원인이 됩니다.

### 정말 확인해야 할 것은 따로 있습니다

위 로그는 전부 "정보"입니다. 진짜 중요한 건 두 가지입니다.

1. Kodi가 **실행되었는가?**
2. 아니면 **바로 종료되었는가?**

검은 화면에서 곧바로 꺼진다면 그때는 로그를 봐야 합니다.

```bash
tail -50 ~/.kodi/temp/kodi.log
```

이 마지막 50줄에 `Segmentation fault`, `ERROR:` 같은 줄이 있는지 확인합니다.

---

## 6. 메뉴를 한글로 바꾸기

기본 설치는 영어입니다. 경로는 다음과 같습니다.

```text
Settings → Interface → Regional → Language
```

목록에서 **Korean**을 선택합니다. 처음 고르면 언어팩을 내려받느라 잠깐 멈춘 것처럼 보입니다. 조금 기다리면 메뉴가 한글로 바뀝니다.

![한국어 언어 선택 화면](/assets/images/kodi-series/01-06-language.jpg)

*`Interface → Regional → Language`에서 Korean을 고르면 언어팩을 자동으로 받아 옵니다.*

| 영어 | 한글 |
|---|---|
| Movies | 영화 |
| TV shows | TV 프로그램 |
| Music | 음악 |
| Settings | 설정 |
| System | 시스템 |

---

## 7. 한글이 네모(□)로 깨질 때

언어를 바꿨는데 메뉴가 이렇게 나옵니다.

```text
□□ □□□
□□□□□
```

![한글이 네모로 표시되는 증상과 원인](/assets/images/kodi-series/01-07-broken-font.jpg)

*네모는 인코딩 문제가 아니라 **글꼴에 한글 글리프가 없어서** 생깁니다.*

원인은 위에서 본 폰트 메시지와 같습니다. Estuary 스킨은 `arial.ttf`를 쓰도록 되어 있는데, Raspberry Pi OS Lite에는 그 파일이 없습니다(정확히는 Kodi가 기대하는 경로에 없습니다). 그래서 한글을 그릴 글꼴 자체가 없는 상태가 됩니다.

### 7-1. 먼저 한글 글꼴 설치

Kodi를 종료하고(ESC를 몇 번 눌러 왼쪽 위 전원 아이콘이 보이면 종료) 터미널에서 실행합니다.

```bash
sudo apt install fonts-nanum -y
sudo apt install fonts-noto-cjk -y
fc-cache -fv
```

### 7-2. 글꼴 파일 위치 확인

```bash
find /usr/share/fonts -type f \( -iname "NanumGothic.ttf" -o -iname "NanumGothicBold.ttf" \)
```

보통 다음처럼 나옵니다.

```text
/usr/share/fonts/truetype/nanum/NanumGothic.ttf
/usr/share/fonts/truetype/nanum/NanumGothicBold.ttf
```

### 7-3. Estuary가 찾는 이름으로 연결하기

Kodi는 `arial.ttf`를 찾으므로, 나눔고딕을 그 이름으로 **심볼릭 링크**해 줍니다. 파일을 복사하지 않아도 되고, 글꼴을 업데이트해도 자동으로 따라갑니다.

```bash
sudo ln -s /usr/share/fonts/truetype/nanum/NanumGothic.ttf \
  /usr/share/kodi/addons/skin.estuary/fonts/arial.ttf

sudo ln -s /usr/share/fonts/truetype/nanum/NanumGothicBold.ttf \
  /usr/share/kodi/addons/skin.estuary/fonts/arialbd.ttf
```

확인합니다.

```bash
ls -l /usr/share/kodi/addons/skin.estuary/fonts/arial*
```

정상이라면 `->` 로 원본을 가리키는 줄이 두 개 보입니다.

![arial.ttf가 나눔고딕을 가리키는 것을 확인한 터미널](/assets/images/kodi-series/01-08-font-link-check.jpg)

*`lrwxrwxrwx ... arial.ttf -> /usr/share/fonts/truetype/nanum/NanumGothic.ttf` 이렇게 보이면 성공입니다.*

![심볼릭 링크로 글꼴을 연결하는 과정을 정리한 그림](/assets/images/kodi-series/01-09-font-link.jpg)

*굵은 글꼴(`arialbd.ttf`)도 같이 연결해야 제목이 깨지지 않습니다.*

### 7-4. Kodi에서 글꼴 한 번 더 지정

```text
설정 → 인터페이스 → 스킨 → 글꼴 → Arial
```

Kodi를 다시 실행하면 한국어 메뉴가 정상으로 보입니다.

> 💡 이 방법은 **기본 Estuary 스킨** 기준입니다. 다른 스킨을 쓰면 글꼴 폴더와 파일 이름이 다를 수 있습니다.

---

## 8. 시간대·화면·오디오까지 한 번에

여기까지 하면 "일단 보인다" 상태입니다. 이제 한국에서 쓰기 좋게 마무리합니다.

### 8-1. 지역 설정

```text
설정 → 인터페이스 → 지역
```

| 항목 | 값 |
|---|---|
| 언어 | Korean |
| 문자 집합 | Korean |
| 가상 키보드 레이아웃 | Korean ㄱㄴㄷ |
| 지역 기본 형식 | Korea(24h) |
| Timezone country | Korea(South) |
| Timezone | Asia/Seoul |

### 8-2. 화면 해상도

```text
설정 → 시스템 → 화면
```

해상도, 주사율, 전체 화면 사용 여부를 확인합니다. HDMI 모니터·TV에서는 보통 자동 인식되며, `1920 × 1080 60Hz`처럼 나오면 정상입니다.

### 8-3. 오디오

```text
설정 → 시스템 → 오디오
```

출력 장치에서 **HDMI**가 포함된 장치를 고릅니다. 제 환경에서는 `vc4-hdmi`였고, TV 이름이 붙어 `GSM LG TV SSCR2 on HDMI`처럼 표시되기도 합니다.

소리가 안 나오면 **여기부터** 보세요. 화질·자막을 건드리기 전에 출력 장치가 HDMI인지 확인하는 것이 순서입니다.

### 8-4. 종료는 메뉴로

```text
전원 아이콘 → 전원 옵션 → 시스템 종료
```

SD카드에 OS가 있으므로, 전원을 그냥 뽑으면 파일 시스템이 깨질 수 있습니다. **종료는 반드시 메뉴로** 하는 습관을 들입니다.

---

## 9. 설정 수준과 시스템 정보

### 9-1. 설정 수준

설정 화면 **왼쪽 아래**에 `기본`이라고 적혀 있습니다. 누를 때마다 `기본 → 표준 → 고급 → 전문가`로 바뀝니다.

인터넷 글에서 본 메뉴가 안 보인다면 십중팔구 설정 수준 때문입니다. 애드온을 개발하거나 세부 설정을 자주 만진다면 **전문가**로 올려 두는 편이 편합니다.

### 9-2. 애드온 저장소 확인

```text
설정 → 애드온
```

`저장소에서 설치 → 모든 저장소`를 열면 자막, 날씨, 게임 같은 애드온이 보입니다. 비어 있다면 저장소가 정상 등록되지 않은 것이므로 인터넷 연결부터 확인합니다.

### 9-3. 시스템 정보

```text
설정 → 시스템 정보
```

| 항목 | 확인할 수 있는 것 |
|---|---|
| 하드웨어 | CPU 사용률, 메모리 |
| 저장 공간 | SD카드 여유 |
| 네트워크 | IP 주소 |
| Kodi | 버전 |

문제가 생겼을 때 **가장 먼저 들어가는 메뉴**입니다. 나중에 화질·자막 문제를 볼 때도 여기서 버전과 IP를 확인합니다.

---

## 메뉴 경로 한눈에 보기

| 하고 싶은 일 | 경로 |
|---|---|
| 언어 바꾸기 | 설정 → 인터페이스 → 지역 → 언어 |
| 글꼴 바꾸기 | 설정 → 인터페이스 → 스킨 → 글꼴 |
| 시간대 | 설정 → 인터페이스 → 지역 → 시간대 |
| 해상도 | 설정 → 시스템 → 화면 |
| 오디오 출력 | 설정 → 시스템 → 오디오 |
| 설정 난이도 | 설정 화면 왼쪽 아래 `기본` 클릭 |
| 애드온 설치 | 설정 → 애드온 → 저장소에서 설치 |
| 시스템 정보 | 설정 → 시스템 정보 |
| 종료 | 전원 아이콘 → 시스템 종료 |

---

## 자주 겪는 문제

**1. `kodi`를 실행했는데 아무것도 안 나옵니다**

SSH로 붙어 있다면 화면이 TV로 나가고 있을 수 있습니다. HDMI 케이블과 TV 입력 소스를 확인하고, TV에 아무것도 안 나오면 로그를 봅니다.

```bash
tail -50 ~/.kodi/temp/kodi.log
```

**2. 메뉴가 영어로 돌아옵니다**

언어팩 다운로드가 끝나기 전에 Kodi를 껐을 수 있습니다. 인터넷 연결을 확인하고 다시 Korean을 선택합니다.

**3. 설치가 너무 느립니다**

라즈베리파이3 + SD카드 조합에서 10~15분은 정상입니다. 30분이 넘어가면 SD카드 상태나 전원(5V 2.5A 이상)을 의심합니다.

**4. 소리만 안 나옵니다**

`설정 → 시스템 → 오디오`에서 출력 장치가 HDMI인지 확인합니다. 그다음 TV 입력 소스와 TV 음소거를 봅니다.

---

## 설치 후 체크리스트

- ✅ Kodi가 정상적으로 실행된다
- ✅ 메뉴가 한글로 표시된다
- ✅ 시간이 정확하다 (Asia/Seoul)
- ✅ HDMI 화면이 TV에 맞게 출력된다
- ✅ 소리가 HDMI로 나온다
- ✅ 시스템 종료가 정상 동작한다

![설치 후 확인할 네 가지와 마무리 체크리스트](/assets/images/kodi-series/01-10-checklist.jpg)

*이 네 가지만 확인되면 설치 단계는 끝입니다.*

---

## 마무리

Kodi는 **설치보다 초기 설정이 훨씬 중요합니다.** 언어·시간·화면·오디오만 제대로 잡아 두면 기본 사용 환경은 거의 완성입니다.

그리고 오늘 배운 것 중 가장 쓸모 있는 건 아마 이 두 가지일 겁니다.

- **경고 로그를 읽는 법**: PipeWire, libva는 대부분 무시해도 됩니다. Kodi가 실행되었는지가 핵심입니다.
- **네모 깨짐의 정체**: 인코딩이 아니라 글꼴 문제입니다. 나눔고딕을 `arial.ttf`로 연결하면 끝납니다.

다음 편에서는 이 라즈베리파이에 **Windows PC의 영화 폴더를 Samba로 물려서, 포스터가 나오는 영화 라이브러리**를 만듭니다. 파일을 복사하지 않고도 거실에서 영화 목록을 넘길 수 있게 됩니다.

> 📺 **라즈베리파이 Kodi 구축·설정 시리즈 (전 8편)**
> **1편 · 라즈베리파이3에 Kodi 설치** · [시리즈 전체 보기](/categories/#linux) · [2편 Samba로 영화 폴더 공유 →](/linux/kodi-02-samba-movie-library/)
