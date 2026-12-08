---
layout: single
title: "[Kodi #03] Kodi 한글 설정과 한국 시간 맞추기 — 처음 설치하면 꼭 해야 하는 설정"
excerpt: "Kodi 메뉴를 한국어로 바꾸고, 한글이 네모로 깨지는 문제를 fonts-nanum과 심볼릭 링크로 해결합니다. 문자 집합·키보드 배열·시간대(Asia/Seoul)·화면·오디오까지 처음 설치 직후 점검할 항목을 순서대로 정리했습니다."
classes: wide
toc: true
toc_sticky: true
date: 2026-12-08 20:42:00 +0900
categories: [Linux]
tags: [라즈베리파이, 리눅스, 트러블슈팅]
---

> 📺 **라즈베리파이 Kodi 구축·설정 시리즈 (전 8편)**
> [← 2편 Samba로 영화 폴더 공유](/linux/kodi-02-samba-movie-library/) · **3편 · 한글 설정과 한국 시간** · [시리즈 전체 보기](/categories/#linux) · [4편 영화 포스터·스크래퍼 →](/linux/kodi-04-scraper-poster-filename/)

![Kodi 한글 설정과 한국 시간 맞추기를 정리한 김부장](/assets/images/kodi-series/03-01-cover.jpg)

*메뉴는 한글, 시계는 서울 시간. 이 두 개만 맞으면 일단 편해집니다.*

안녕하세요. 영혼이 반쯤 퇴근한 김부장과 함께 소소한 일상과 기술을 기록하는 PI.LOG입니다. 😊

지난 글에서 Windows PC의 영화 폴더를 Samba로 공유하고, 라즈베리파이 Kodi에서 **영화 라이브러리**까지 만들었습니다. 포스터도 나오고 줄거리도 나오니 이제 편하게 보면 될 것 같았습니다.

그런데 화면을 자세히 보니 자잘한 불편이 눈에 들어옵니다.

- 메뉴가 영어입니다.
- 한글 영화 제목이 **네모(□)** 나 빈칸으로 보입니다.
- 오른쪽 위 시계가 실제 시간과 다릅니다. (9시간 차이)
- 설정 메뉴가 너무 단순해서 인터넷에서 본 항목이 없습니다.

Kodi 설치는 끝났지만, 아직 **한국에서 쓰기 좋은 상태**는 아니었던 것입니다. 이번 글에서 그 부분을 정리합니다.

---

## 오늘의 목표

- ✅ Kodi 메뉴를 한국어로 바꾸기
- ✅ 한글 글꼴 깨짐 해결하기
- ✅ 문자 집합을 Korean으로 맞추기
- ✅ 날짜·시간을 한국 기준으로 표시하기
- ✅ 키보드 배열 확인하기
- ✅ 설정 수준을 표준 또는 전문가로 올리기

---

## 1. Kodi 언어를 한국어로

```text
Settings → Interface → Regional → Language
```

`Language`에서 **Korean**을 선택합니다. 처음 고르면 언어 파일을 내려받기 때문에 잠깐 멈춘 것처럼 보입니다.

![설정 → 인터페이스 → 지역 화면에서 언어를 Korean으로 바꾼 상태](/assets/images/kodi-series/03-02-language-setting.jpg)

*한국어를 고르면 `언어`, `문자 집합`, `지역 기본 형식`, `시간대`가 한 화면에 모여 있습니다.*

조금 기다리면 메뉴가 바뀝니다.

| 영어 | 한글 |
|---|---|
| Movies | 영화 |
| TV shows | TV 프로그램 |
| Music | 음악 |
| Settings | 설정 |
| System | 시스템 |

---

## 2. 한국어로 바꾸자 글자가 네모로 깨진다면

메뉴가 이렇게 나올 수 있습니다.

```text
□□
□□□
□□□□
```

이건 **언어 파일 문제가 아니라 글꼴 문제**입니다. Kodi 기본 스킨인 **Estuary**가 쓰는 글꼴에 한글 글리프가 없으면 이렇게 됩니다.

먼저 Kodi 안에서 글꼴을 바꿔 봅니다.

```text
설정 → 인터페이스 → 스킨 → 글꼴
```

![스킨 설정에서 글꼴을 Arial 기반으로 바꾸는 화면](/assets/images/kodi-series/03-03-skin-font.jpg)

*`글꼴` 항목에서 `Arial 기반`(버전에 따라 `Arial`, `Arial based`)을 선택합니다.*

이 단계에서 해결되는 경우도 있지만, **Raspberry Pi OS Lite**에서는 다음 단계까지 가야 하는 경우가 많습니다.

---

## 3. Arial 기반으로 바꿔도 깨진다면: 나눔고딕 설치

Kodi를 종료하고 터미널에서 실행합니다.

```bash
sudo apt update
sudo apt install fonts-nanum -y
```

설치된 글꼴 위치를 확인합니다.

```bash
find /usr/share/fonts -type f \
  \( -name "NanumGothic.ttf" -o -name "NanumGothicBold.ttf" \)
```

![나눔고딕 파일 위치를 확인한 터미널](/assets/images/kodi-series/03-04-find-font.jpg)

*`/usr/share/fonts/truetype/nanum/NanumGothic.ttf` 두 줄이 나오면 정상입니다.*

```bash
sudo fc-cache -fv
```

Kodi를 다시 실행하고 `설정 → 인터페이스 → 스킨 → 글꼴`에서 다시 `Arial 기반`을 선택합니다. 대부분 여기서 해결됩니다.

### 그래도 깨질 때: 심볼릭 링크

Lite 환경에서는 스킨이 기대하는 `arial.ttf` 파일이 **아예 없을 수 있습니다.** 이때는 나눔고딕을 그 이름으로 연결합니다.

```bash
ls -l /usr/share/kodi/addons/skin.estuary/fonts/
```

```bash
sudo ln -sf \
/usr/share/fonts/truetype/nanum/NanumGothic.ttf \
/usr/share/kodi/addons/skin.estuary/fonts/arial.ttf

sudo ln -sf \
/usr/share/fonts/truetype/nanum/NanumGothicBold.ttf \
/usr/share/kodi/addons/skin.estuary/fonts/arialbd.ttf
```

```bash
ls -l /usr/share/kodi/addons/skin.estuary/fonts/arial*
```

`arial.ttf -> ...NanumGothic.ttf`처럼 화살표가 보이면 성공입니다. Kodi를 다시 시작합니다.

> 💡 이 방법은 **기본 Estuary 스킨** 기준입니다. 다른 스킨은 글꼴 폴더와 파일명이 다를 수 있습니다.

---

## 4. 문자 집합을 Korean으로

메뉴 언어와 **문자 집합은 다른 설정**입니다. 메뉴는 한글인데 파일명이나 자막의 한글이 깨진다면 이쪽을 봐야 합니다.

```text
설정 → 인터페이스 → 지역
```

| 항목 | 값 |
|---|---|
| 언어 | Korean |
| 문자 집합 | Korean |
| 지역 기본 형식 | Korea(24h) |
| Timezone country | Korea(South) |
| Timezone | Asia/Seoul |

버전에 따라 `문자 집합`의 이름이 조금 다르게 보일 수 있습니다.

---

## 5. 키보드 배열 확인

영화 검색이나 애드온 검색에서 화면 키보드를 자주 씁니다.

```text
설정 → 인터페이스 → 지역 → 키보드 배열
```

영문만 필요하면 `English QWERTY`를 유지합니다. 한국어 배열을 추가할 수 있으면 `Korean`을 넣습니다.

> ⚠️ Kodi의 **화면 키보드**와 라즈베리파이에 꽂은 **실제 USB 키보드**는 다르게 동작합니다. Lite에서 실제 한글 입력을 하려면 OS에 한글 입력기를 따로 설치해야 합니다. 여기서 설정하는 Korean은 주로 **메뉴 표시·화면 키보드 배열·검색 입력 환경**에 영향을 줍니다.

---

## 6. 날짜·시간 형식

```text
설정 → 인터페이스 → 지역
```

| 항목 | 값 |
|---|---|
| 지역 기본 형식 | Korea(24h) |
| 날짜 형식 | 원하는 표기(예: 2026-12-08) |
| 시간 형식 | 24시간제 |

---

## 7. 시간이 계속 틀린다면 (9시간 차이)

시간대를 `Asia/Seoul`로 맞췄는데도 9시간이 어긋나면, 대개 **시스템 시간대가 UTC**이거나 **NTP 동기화가 꺼져** 있는 경우입니다.

![timedatectl로 시간대와 NTP 상태를 확인한 터미널](/assets/images/kodi-series/03-05-timedatectl.jpg)

*`Time zone: Asia/Seoul (KST, +0900)`, `NTP service: active`면 정상입니다.*

```bash
timedatectl status
```

UTC로 되어 있다면:

```bash
sudo timedatectl set-timezone Asia/Seoul
```

> 💡 라즈베리파이는 모델에 따라 **배터리로 유지되는 실시간 시계(RTC)가 없습니다.** 그래서 전원을 켠 뒤 인터넷에 붙기 전까지는 시간이 틀릴 수 있습니다. 부팅 직후 몇 초~몇 분은 어긋나는 게 정상입니다.

---

## 8. 설정 수준을 올려야 메뉴가 보입니다

인터넷 글에서 본 항목이 안 보인다면 **설정 수준** 때문일 가능성이 큽니다. 설정 화면 **왼쪽 아래**를 보면 `기본`이라고 적혀 있습니다.

```text
기본 → 표준 → 고급 → 전문가
```

해당 글자를 누를 때마다 단계가 바뀝니다.

| 수준 | 쓰는 사람 |
|---|---|
| 기본 | 설치 직후 |
| 표준 | 대부분의 사용자 (권장 시작점) |
| 고급 | 자막·오디오 세부 설정 |
| 전문가 | 애드온 개발, 세밀한 튜닝 |

---

## 9. 오디오 출력 장치 확인

영상은 나오는데 소리가 없다면 여기부터 봅니다.

```text
설정 → 시스템 → 오디오
```

![설정 → 시스템 → 오디오에서 HDMI 출력 장치를 고른 화면](/assets/images/kodi-series/03-06-audio-setting.jpg)

*`오디오 출력 장치`가 HDMI 계열인지, `채널 수`가 TV에 맞는지 확인합니다.*

HDMI로 TV에 연결했다면 출력 장치에서 HDMI가 들어간 항목을 고릅니다. 표시 이름은 OS와 Kodi 버전에 따라 다릅니다.

```text
vc4-hdmi
HDMI
ALSA HDMI
```

스피커 채널은 일반 TV 기준으로 `2.0`이 무난합니다. (채널 수와 다운믹스 이야기는 6편에서 자세히 다룹니다.)

---

## 10. Kodi를 안전하게 종료하기

```text
전원 옵션 → 시스템 종료
```

화면이 꺼지고 라즈베리파이 동작이 멈춘 뒤 전원 케이블을 뽑습니다.

전원을 갑자기 차단하면 다음 문제가 생길 수 있습니다.

- SD카드 파일 시스템 손상
- Kodi 설정 파일 손상
- 라이브러리 정보 손실
- 다음 부팅 실패

> ⚠️ 리모컨이나 키보드로 **시스템 종료**를 실행하는 습관을 들이는 것만으로 SD카드 수명이 크게 달라집니다.

---

## 메뉴 경로 한눈에 보기

| 하고 싶은 일 | 경로 |
|---|---|
| 언어 변경 | 설정 → 인터페이스 → 지역 → 언어 |
| 글꼴 변경 | 설정 → 인터페이스 → 스킨 → 글꼴 |
| 문자 집합 | 설정 → 인터페이스 → 지역 → 문자 집합 |
| 키보드 배열 | 설정 → 인터페이스 → 지역 → 키보드 배열 |
| 날짜·시간 형식 | 설정 → 인터페이스 → 지역 |
| 설정 수준 | 설정 화면 왼쪽 아래 `기본` 클릭 |
| 오디오 출력 | 설정 → 시스템 → 오디오 |
| 자막 글꼴 | 설정 → 플레이어 → 자막 |

---

## 설정 후 확인 체크리스트

- ✅ 메뉴가 한국어로 표시된다
- ✅ 한글 영화 제목이 깨지지 않는다
- ✅ 한글 자막이 정상 표시된다
- ✅ 날짜와 시간이 한국 기준이다
- ✅ 시간대가 `Asia/Seoul`이다
- ✅ 화면 해상도가 TV에 맞다
- ✅ HDMI로 소리가 난다
- ✅ 설정 수준을 표준/전문가로 바꿀 수 있다
- ✅ 시스템 종료가 정상 동작한다

---

## 자주 겪는 문제

**1. Korean을 선택했는데 영어로 돌아옵니다**

언어팩 다운로드가 끝나기 전에 Kodi를 껐을 수 있습니다. 인터넷 연결을 확인하고 다시 선택합니다.

**2. 메뉴는 한글인데 글자가 네모입니다**

`글꼴 → Arial 기반`으로 바꾸고, 그래도 안 되면 `fonts-nanum` 설치 후 캐시를 갱신합니다.

```bash
sudo apt install fonts-nanum -y
sudo fc-cache -fv
```

**3. 영화 제목은 정상인데 자막만 깨집니다**

자막 전용 글꼴 설정이 따로 있습니다.

```text
설정 → 플레이어 → 자막 → 글꼴
```

한글을 지원하는 글꼴(예: NanumGothic)을 고릅니다. 필요하면 설정 수준을 **전문가**로 올립니다.

**4. 시간이 9시간 차이 납니다**

```bash
timedatectl
```

시간대가 UTC라면:

```bash
sudo timedatectl set-timezone Asia/Seoul
```

**5. 설명에 나온 메뉴가 안 보입니다**

설정 화면 왼쪽 아래의 설정 수준을 확인합니다. 고급 항목은 **고급/전문가**에서만 나타납니다.

---

## 마무리

Kodi는 설치만으로 끝나는 프로그램이 아닙니다. **언어·글꼴·문자 집합·시간대·화면·오디오**를 환경에 맞춰야 비로소 편한 미디어 센터가 됩니다.

특히 Raspberry Pi OS Lite에서는 한글 글꼴이 기본으로 없을 수 있어서, Korean으로 바꾼 직후 **네모 깨짐**을 만나기 쉽습니다. 그때는 당황하지 말고 `fonts-nanum` 설치 → `arial.ttf` 심볼릭 링크 순서로 가면 됩니다.

다음 편에서는 영화 목록에서 가장 답답한 문제, **포스터가 안 나오거나 엉뚱한 영화가 나오는 이유**를 파일명과 스크래퍼 설정으로 풀어 보겠습니다.

> 📺 **라즈베리파이 Kodi 구축·설정 시리즈 (전 8편)**
> [← 2편 Samba로 영화 폴더 공유](/linux/kodi-02-samba-movie-library/) · **3편 · 한글 설정과 한국 시간** · [시리즈 전체 보기](/categories/#linux) · [4편 영화 포스터·스크래퍼 →](/linux/kodi-04-scraper-poster-filename/)
