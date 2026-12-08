---
layout: single
title: "[Kodi #08] 리모컨 버튼이 마음대로 동작하지 않을 때 — Keymap Editor·HDMI-CEC·단축키"
excerpt: "Kodi 리모컨이 이상할 때 원인은 두 가지입니다. 신호가 Kodi까지 오지 않거나(HDMI-CEC·USB·Bluetooth), 와도 Keymap이 다르게 묶여 있거나. Keymap Editor 설정, 백업·복구, 그리고 GPIO 적외선 리모컨의 Linux 키맵까지 정리했습니다."
classes: wide
toc: true
toc_sticky: true
date: 2026-12-08 20:47:00 +0900
categories: [Linux]
tags: [라즈베리파이, 하드웨어, 트러블슈팅]
---

> 📺 **라즈베리파이 Kodi 구축·설정 시리즈 (전 8편)**
> [← 7편 한글 자막과 싱크](/linux/kodi-07-korean-subtitle-encoding-sync/) · **8편 · 리모컨과 Keymap Editor** · [시리즈 전체 보기](/categories/#linux) · [1편부터 다시 보기](/linux/kodi-01-raspberrypi-install/)

![리모컨 버튼 문제를 정리한 김부장](/assets/images/kodi-series/08-01-cover.jpg)

*"리모컨이 제멋대로? 해결 방법은 생각보다 단순합니다 — 신호인지 설정인지 나누는 것."*

안녕하세요! PI.LOG 김부장입니다. 😊

지난 편들에서 영상·오디오·자막 문제를 하나씩 정리했습니다.

- 영상 화질·코덱·하드웨어 디코딩 (5편)
- 오디오 채널·다운믹스·패스스루 (6편)
- 한글 자막·인코딩·싱크 (7편)

이번 마지막 편은 **리모컨과 버튼 설정**입니다. 소파에 앉아서 리모컨으로 조작하는 게 Kodi의 목적이니까요.

이런 상황을 한 번쯤 겪습니다.

- TV 리모컨 방향키는 되는데 특정 버튼만 반응이 없습니다.
- 뒤로 가기를 눌렀는데 영상이 안 꺼지고 소리만 계속 납니다.
- 같은 버튼인데 홈 화면과 재생 중 동작이 다릅니다.
- 리모컨에 없는 기능(자막 켜기, 재생 정보)을 버튼에 넣고 싶습니다.
- Keymap Editor로 만지다 꼬였는데 복구를 모르겠습니다.
- Keymap Editor에서 리모컨 버튼을 눌러도 반응이 없습니다.

핵심은 이겁니다.

> 💡 Kodi의 버튼은 '고정된 하나의 기능'이 아니라, **현재 화면과 재생 상태**에 따라 다른 동작을 합니다.

같은 빨간색 버튼이라도 **홈 화면에서는 즐겨찾기**, **영상 재생 중에는 코덱 정보(O)** 로 만들 수 있습니다. 이건 오류가 아니라 Kodi Keymap 시스템의 장점입니다.

---

## 1. 버튼이 처리되는 과정

```text
리모컨 버튼을 누름
        ↓
TV·USB 수신기·Bluetooth가 신호를 받음
        ↓
운영체제 또는 HDMI-CEC가 신호를 Kodi에 전달
        ↓
Kodi Keymap이 버튼과 기능을 연결
        ↓
현재 화면에 맞는 동작 실행
```

그래서 버튼이 안 될 때 원인은 **두 갈래**로 나뉩니다.

### ① Kodi에 신호가 도착하지 않는 경우

- TV가 해당 CEC 버튼을 전달하지 않음
- HDMI-CEC가 비활성화됨
- USB 리모컨 수신기 문제
- Bluetooth 연결 문제
- 리눅스 입력 장치 또는 LIRC 설정 문제

### ② 신호는 오는데 기능이 잘못 묶인 경우

- Keymap 설정 오류
- 다른 화면(scope)에만 기능이 지정됨
- 짧게/길게 누르기 충돌
- 기존 사용자 Keymap과 새 설정 충돌
- 특정 스킨에서 다른 동작

> ⚠️ **Kodi가 받지 못한 신호를 Keymap Editor가 만들어 낼 수는 없습니다.** Keymap Editor가 버튼을 전혀 감지하지 못한다면, Kodi 설정 이전 단계인 HDMI-CEC·USB 수신기·OS 입력 장치를 먼저 봐야 합니다.

---

## 2. Keymap이란?

Kodi의 Keymap은 키보드·리모컨·마우스·게임패드의 버튼과 Kodi 기능을 연결하는 **XML 설정**입니다.

| 입력 | Kodi 동작 |
|---|---|
| Enter / OK | 선택·재생 |
| 방향키 | 메뉴 이동 |
| Esc / Back | 이전 화면 |
| C | 컨텍스트 메뉴 |
| O | 재생 중 영상·음성 정보 |
| T | 자막 켜기/끄기 |
| X | 재생 정지 |
| Space | 재생·일시정지 |

Kodi는 **어느 화면에 있는지**도 함께 봅니다.

```text
Global          → Kodi 전체
Home            → 홈 화면에서만
FullScreenVideo → 전체 화면 영상 재생 중
VideoMenu       → 영상 메뉴에서
Music           → 음악 화면에서
```

Global에 지정한 기능이 기본이지만, **FullScreenVideo에 같은 버튼의 다른 기능이 있으면 재생 중에는 그쪽이 우선**합니다.

---

## 3. 같은 버튼이 화면마다 다르게 동작하는 이유

| 현재 상태 | 뒤로 가기 동작 |
|---|---|
| 설정 화면 | 이전 설정 화면 |
| 영화 목록 | 상위 폴더/이전 메뉴 |
| 재생 정보 창 | 창 닫기 |
| 전체 화면 재생 | 전체 화면 종료 → 메뉴 표시 |
| 배경 재생 상태 | 메뉴로 돌아가지만 영상은 계속 재생 |
| 홈 화면 | 스킨 설정에 따라 다름 |

Kodi에서는 전체 화면에서 빠져나와도 재생이 계속될 수 있습니다. 즉 **뒤로 가기 = 재생 정지가 아니라, 현재 화면을 닫는 것**입니다.

완전히 멈추려면 `stop` 동작이 지정된 버튼을 씁니다. 키보드에서는 보통 **X** 입니다.

---

## 4. 알아 두면 좋은 기본 단축키

**탐색**

| 키 | 기능 |
|---|---|
| 방향키 | 메뉴 이동 |
| Enter | 선택·재생 |
| Esc | 이전 화면·창 닫기 |
| Backspace | 이전 화면 |
| C | 컨텍스트 메뉴 |
| I | 선택 항목 정보 |
| S | 종료·전원 메뉴 |

**재생**

| 키 | 기능 |
|---|---|
| Space | 재생·일시정지 |
| P | 재생 |
| X | 정지 |
| F | 빨리 감기 |
| R | 되감기 |
| M | 재생 제어 메뉴 |
| T | 자막 켜기/끄기 |
| Z | 화면 비율·보기 모드 |
| O | 플레이어 처리 정보 |

**진단**

| 키 | 기능 |
|---|---|
| O | 코덱·해상도·음성 채널 정보 |
| Ctrl + Shift + O | 실시간 디버그 정보 |
| Ctrl + Shift + D | 디버그 로그 표시 |

`O`는 표준 리모컨 버튼이 아니므로, 리모컨으로 쓰려면 **직접 지정**해야 합니다.

---

## 5. 컨텍스트 메뉴가 안 열릴 때

컨텍스트 메뉴에는 중요한 기능이 모여 있습니다. 재생, 정보, 즐겨찾기 추가, 라이브러리에서 삭제, 재생목록 추가, 애드온 설정 등.

여는 방법:

- 키보드: `C`
- 마우스: 오른쪽 버튼
- 리모컨: **OK 길게 누르기**

Kodi 기본 조작 안내에서도 리모컨 OK를 길게 누르면 컨텍스트 메뉴가 열린다고 설명합니다.

> 💡 버튼이 부족한 리모컨에서 **길게 누르기는 새 버튼 하나를 추가하는 효과**가 있습니다. 다만 TV·CEC 조합에 따라 길게 누르기가 전달되지 않을 수 있으니, 그때는 Keymap Editor로 다른 버튼에 지정하는 편이 안정적입니다.

---

## 6. Keymap Editor 설치

```text
설정 → 애드온 → 저장소에서 설치 → Kodi Add-on repository
→ 프로그램 애드온 → Keymap Editor → 설치
```

실행:

```text
애드온 → 프로그램 애드온 → Keymap Editor
```

---

## 7. Keymap Editor로 버튼 바꾸기

기본 순서:

```text
Edit → 기능이 적용될 화면 선택 → 기능 분류 선택
→ 원하는 동작 선택 → Edit key → 리모컨 버튼 누르기 → Save
```

![Keymap Editor에서 화면 범위(scope)를 고르는 창](/assets/images/kodi-series/08-02-keymap-editor.jpg)

*`글로벌`, `전체 화면 비디오`, `홈` 등 **어디서 동작할지**를 먼저 고릅니다. 여기가 가장 중요합니다.*

### 화면 범위별 추천

**글로벌(Global)**

```text
홈 화면 이동
컨텍스트 메뉴
즐겨찾기
음소거
```

**전체 화면 비디오(Fullscreen Video)**

```text
플레이어 처리 정보
자막 켜기·끄기
오디오 트랙 변경
재생 정지
자막 검색
화면 비율 변경
```

**홈(Home)**

```text
영화 메뉴 열기
음악 메뉴 열기
즐겨찾기 열기
설정 화면 열기
```

### 저장 후 재시작

설정을 마치면 반드시 **Save**. 그다음 Kodi를 완전히 종료하고 다시 실행합니다. 사용자 Keymap은 **시작할 때 읽히기** 때문에, XML을 직접 고친 경우에도 재시작이 필요합니다.

---

## 8. 버튼이 적은 리모컨 권장 구성

**일반 화면**

| 버튼 | 기능 |
|---|---|
| 방향키 | 메뉴 이동 |
| OK 짧게 | 선택·재생 |
| OK 길게 | 컨텍스트 메뉴 |
| 뒤로 | 이전 화면 |
| 색상 버튼 1 | 홈 화면 |
| 색상 버튼 2 | 즐겨찾기 |

**영상 재생 화면**

| 버튼 | 기능 |
|---|---|
| OK | 재생 제어 메뉴 |
| 재생/일시정지 | 재생·일시정지 |
| 정지 | 완전 정지 |
| 위/아래 | 재생 정보·자막 선택 |
| 색상 버튼 1 | 플레이어 처리 정보 (O) |
| 색상 버튼 2 | 자막 켜기/끄기 (T) |
| 색상 버튼 3 | 오디오 트랙 변경 |
| OK 길게 | 자막 검색·컨텍스트 메뉴 |

> ⚠️ TV가 색상 버튼이나 재생 버튼을 HDMI-CEC로 전달하지 않으면 Keymap Editor에서 그 버튼을 인식하지 못합니다.

---

## 9. O 키 기능을 리모컨에 지정

```text
Keymap Editor → 편집(Edit) → 전체 화면 비디오(Fullscreen Video)
→ Other → 플레이어 프로세스 정보(Player Process Info)
→ 키 수정(Edit key) → 리모컨 버튼 누르기 → 저장(Save)
```

이렇게 하면 영상 재생 중 버튼 하나로 코덱·해상도·디코더 정보를 볼 수 있습니다. (5편에서 본 그 화면입니다.)

---

## 10. HDMI-CEC

라즈베리파이와 TV를 HDMI로 연결하면 **TV 리모컨으로 Kodi를 조작**할 수 있습니다. 이게 HDMI-CEC입니다. 라즈베리파이에는 CEC 기능이 내장되어 있고, Kodi는 libCEC로 처리합니다.

제조사별 이름:

| 제조사 | CEC 명칭 |
|---|---|
| LG | SimpLink |
| 삼성 | Anynet+ |
| 소니 | BRAVIA Sync |
| 파나소닉 | VIERA Link |
| 필립스 | EasyLink |
| 샤프 | Aquos Link |

Kodi 쪽 설정:

```text
설정 → 시스템 → 입력 → 주변 장치 → CEC Adapter
```

설정 수준이 **고급/전문가**여야 보일 수 있습니다.

---

## 11. 방향키는 되는데 일부 버튼만 안 될 때

이 경우 Keymap보다 **TV의 CEC 전달 제한**일 가능성이 큽니다. 모든 버튼이 HDMI로 전달되지는 않습니다.

**잘 전달되는 버튼**

- 방향키, OK, 뒤로
- 재생, 일시정지, 정지

**전달되지 않을 수 있는 버튼**

- 숫자키, 색상 버튼
- 설정 버튼, 채널 버튼
- 음성 검색, OTT 전용 버튼
- TV 홈 버튼

Keymap Editor에서 `Edit key` 후 버튼을 눌렀는데 반응이 없으면 **Kodi가 신호를 못 받는 것**입니다. 이때 대안:

- 다른 버튼 선택
- OK 길게 누르기 활용
- USB 무선 리모컨
- Bluetooth 리모컨
- 무선 미니 키보드
- **Kodi 공식 원격 앱 Kore** (스마트폰)

---

## 12. USB 리모컨은 키보드로 인식될 수 있습니다

USB 수신기형 무선 리모컨은 리눅스에서 **키보드 입력 장치**로 잡히는 경우가 많습니다.

```text
KEY_ENTER
KEY_BACKSPACE
KEY_LEFT
KEY_RIGHT
KEY_F1
KEY_MEDIA_PLAYPAUSE
```

그래서 USB 리모컨은 `remote.xml`보다 **`keyboard.xml` 규칙**의 영향을 받을 수 있습니다. 다만 일반적인 버튼 변경은 Keymap Editor가 입력 종류를 구분해 처리하므로, 먼저 GUI로 설정하는 것이 좋습니다.

---

## 13. 설정 변경 전에 백업

```bash
mkdir -p ~/.kodi/userdata/keymaps
ls -la ~/.kodi/userdata/keymaps
tar -C ~/.kodi/userdata -czf ~/kodi-keymaps-backup.tar.gz keymaps
ls -lh ~/kodi-keymaps-backup.tar.gz
```

복구:

```bash
mv ~/.kodi/userdata/keymaps ~/.kodi/userdata/keymaps.problem
tar -C ~/.kodi/userdata -xzf ~/kodi-keymaps-backup.tar.gz
```

---

## 14. XML로 직접 지정하기

사용자 Keymap 위치:

```text
~/.kodi/userdata/keymaps/
```

```bash
nano ~/.kodi/userdata/keymaps/custom.xml
```

예: `F8`을 홈 화면 이동, 영상 재생 중 `F9`를 플레이어 정보로.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<keymap>
  <global>
    <keyboard>
      <f8>ActivateWindow(Home)</f8>
    </keyboard>
  </global>

  <FullscreenVideo>
    <keyboard>
      <f9>PlayerProcessInfo</f9>
    </keyboard>
  </FullscreenVideo>
</keymap>
```

저장 후 Kodi를 완전히 종료하고 다시 실행합니다.

> ⚠️ **시스템 Keymap은 직접 수정하지 마세요.** `/usr/share/kodi/system/keymaps/`는 Kodi 기본 설정입니다. 고치면 XML 오류로 여러 버튼이 동시에 망가지고, 업데이트하면 사라집니다. Kodi 공식 문서도 **사용자 keymap에서 필요한 항목만 덮어쓰라**고 권합니다.

---

## 15. 잘못 지정한 버튼 되돌리기

**Keymap Editor에서 초기화**

```text
Keymap Editor → 기본값으로 재설정(Restore default) → Save
```

(버전에 따라 `Reset to default`)

**사용자 Keymap 비활성화**

```bash
mv ~/.kodi/userdata/keymaps ~/.kodi/userdata/keymaps.disabled
mkdir -p ~/.kodi/userdata/keymaps
```

다시 실행했을 때 정상이라면, `keymaps.disabled` 안의 XML 중 하나가 원인이었던 것입니다.

---

## 16. 버튼이 인식되는지 로그로 확인

```text
설정 → 시스템 → 로깅 → 디버그 로깅 사용
```

문제 버튼을 몇 번 누른 뒤:

```bash
grep -iE 'OnKey|HandleKey|CEC' ~/.kodi/temp/kodi.log | tail -n 100
```

새로운 `OnKey` 기록이 나타나면 **신호는 Kodi까지 도착**한 것입니다. 아무 변화도 없다면 확인할 것:

- TV의 HDMI-CEC 설정
- Kodi CEC Adapter 설정
- HDMI 케이블
- USB 수신기·Bluetooth 연결
- OS 입력 장치
- TV가 그 버튼을 전달하는지

확인 후에는 디버그 로깅을 다시 끕니다.

---

## 17. 라즈베리파이 권장 설정 순서

1. **HDMI-CEC 확인** — TV 설정에서 CEC 켜기 (LG면 SimpLink)
2. **Kodi CEC Adapter 확인** — 설정 → 시스템 → 입력 → 주변 장치
3. **기본 버튼 확인** — 방향, OK, 뒤로, 재생, 정지
4. **Keymap Editor 설치**
5. **꼭 필요한 기능만 추가** — 컨텍스트 메뉴, 플레이어 정보, 자막, 정지, 홈
6. **저장 후 Kodi 재시작**

---

## [번외] GPIO 적외선 리모컨은 Linux 키맵부터

여기까지는 TV 리모컨·USB 리모컨 이야기였습니다. 그런데 **GPIO에 적외선(IR) 수신기를 직접 붙이는** 경우는 순서가 다릅니다.

Keymap Editor에서 작업을 고르고 리모컨 버튼을 눌러도 5초 동안 아무 키도 입력되지 않는 경우가 있습니다. 터미널에서 `ir-keytable`로 보면 스캔코드는 나오는데 Kodi는 반응이 없습니다.

이유는 간단합니다. **Keymap Editor는 적외선 리모컨의 원시 스캔코드를 직접 읽는 애드온이 아닙니다.**

```text
리모컨 버튼
 → 적외선 수신기
 → Linux rc-core 스캔코드
 → Linux EV_KEY 키 입력
 → Kodi
 → Keymap Editor
```

터미널에 `EV_MSC`만 보이고 `EV_KEY`가 없다면, **Kodi까지 키 입력이 전달되지 않은 것**입니다.

### 1) 적외선 수신기 확인

제 환경:

```text
라즈베리파이 5
적외선 수신기: VS1838B
신호선: GPIO18 (물리 핀 12번)
프로토콜: NEC
Kodi 입력장치: rc2
```

![VS1838B 적외선 수신기와 GPIO18 배선도](/assets/images/kodi-series/08-03-ir-wiring.jpg)

*OUT → GPIO18(물리 12번), GND → 물리 6번, VCC → 3.3V(물리 1번). 5V에 연결하면 센서가 상할 수 있습니다.*

`/boot/firmware/config.txt`:

```text
dtoverlay=gpio-ir,gpio_pin=18
```

```bash
sudo ir-keytable
sudo ir-keytable -s rc2
```

```text
Name: gpio_ir_recv
Driver: gpio_ir_recv
Default keymap: rc-empty
Input device: /dev/input/event14
LIRC device: /dev/lirc0
```

### 2) 스캔코드 확인

```bash
sudo ir-keytable -s rc2 -c -p nec -t
```

버튼을 짧게 누르면:

```text
lirc protocol(nec): scancode = 0x11
event type EV_MSC: scancode = 0x11
```

길게 누르면 repeat가 여러 번 나오므로 **최초 스캔코드만** 기록합니다.

![측정한 리모컨 스캔코드 표 (상)](/assets/images/kodi-series/08-04-scancode-table.jpg)

![측정한 리모컨 스캔코드 표 (하)](/assets/images/kodi-series/08-05-scancode-table2.jpg)

*스캔코드는 리모컨마다 다릅니다. 위 값을 그대로 쓰지 말고 직접 측정하세요.*

### 3) Linux 키맵 만들기

```bash
sudo mkdir -p /etc/rc_keymaps
sudo nano /etc/rc_keymaps/kodi_remote.toml
```

```toml
[[protocols]]
name = "kodi_remote"
protocol = "nec"
variant = "nec"

[protocols.scancodes]
0x11 = "KEY_UP"
0x04 = "KEY_DOWN"
0x12 = "KEY_LEFT"
0x4d = "KEY_RIGHT"
0x16 = "KEY_ENTER"
0x1d = "KEY_BACK"
0x17 = "KEY_HOME"
0x4c = "KEY_PLAYPAUSE"
0x40 = "KEY_STOP"
0x0d = "KEY_VOLUMEUP"
0x15 = "KEY_VOLUMEDOWN"
0x06 = "KEY_MUTE"
0x1b = "KEY_C"
0x01 = "KEY_M"
```

nano 저장: `Ctrl+O → Enter → Ctrl+X`

```bash
sudo ir-keytable -s rc2 -c -w /etc/rc_keymaps/kodi_remote.toml
```

### 4) EV_KEY 확인

```bash
sudo ir-keytable -s rc2 -t
```

정상:

```text
event type EV_MSC: scancode = 0x11
event type EV_KEY: key_down: KEY_UP
event type EV_KEY: key_up: KEY_UP
```

`EV_MSC`만 나오면 스캔코드는 받았지만 **Linux 키가 연결되지 않은 상태**입니다. 테스트는 `Ctrl+C`로 종료합니다.

자동 로딩:

```bash
sudo nano /etc/rc_maps.cfg
```

맨 위에 추가:

```text
gpio_ir_recv * /etc/rc_keymaps/kodi_remote.toml
```

### 5) 재부팅 후 확인

```bash
sudo reboot
```

부팅 후 Kodi에서 버튼을 시험합니다. 이제서야 Keymap Editor가 키 입력을 인식합니다.

> 💡 **터미널에 스캔코드가 보인다고 Kodi가 키를 받은 것은 아닙니다.** `EV_KEY`와 Kodi 디버그 로그까지 확인해야 합니다.

**김부장의 사용 후기**

적외선 수신기로 Kodi 리모컨을 테스트해 보니, 일반 TV 리모컨처럼 넓은 범위에서 자유롭게 동작하지는 않았습니다. 리모컨을 수신기 방향으로 비교적 정확히 향하고 가까운 거리에서 쓸 때 가장 안정적이었습니다. 각도가 크게 벗어나거나 거리가 멀면 인식되지 않는 경우도 있었습니다.

환경과 리모컨에 따라 다르겠지만, **일반 TV 리모컨과 같은 수신 성능을 기대하기보다는 방향을 맞춰 쓰는 것**이 현실적입니다. 오늘은 생각보다 삽질이 길어졌네요. 😅

---

## 메뉴 경로 한눈에 보기

| 하고 싶은 일 | 경로 |
|---|---|
| Keymap Editor 설치 | 설정 → 애드온 → 저장소에서 설치 → 프로그램 애드온 |
| Keymap Editor 실행 | 애드온 → 프로그램 애드온 → Keymap Editor |
| CEC 설정 | 설정 → 시스템 → 입력 → 주변 장치 → CEC Adapter |
| 디버그 로깅 | 설정 → 시스템 → 로깅 |
| 사용자 Keymap 폴더 | `~/.kodi/userdata/keymaps/` |
| 시스템 Keymap (수정 금지) | `/usr/share/kodi/system/keymaps/` |
| 재생 정보 | 재생 중 `O` |
| 컨텍스트 메뉴 | `C` 또는 리모컨 OK 길게 |

---

## 시리즈를 마치며

Kodi에서 버튼이 이상할 때 무조건 Keymap Editor부터 열면 해결이 안 될 수 있습니다. 먼저 **신호가 Kodi까지 오는지** 나눠야 합니다.

```text
버튼 신호가 도착하지 않음 → HDMI-CEC · USB · Bluetooth · OS 입력 문제
버튼 신호는 도착, 기능이 이상 → Kodi Keymap 설정 문제
```

그리고 같은 버튼이 화면마다 다르게 동작하는 것은 **오류가 아니라 설계**입니다.

> Kodi의 버튼은 '무엇을 눌렀는가'뿐 아니라 **'어느 화면에서 눌렀는가'** 로 기능이 결정됩니다.

리모컨 설정은 기능을 많이 넣는 것보다 **자주 쓰는 기능을 정확히 배치하는 것**이 중요합니다.

여기까지 오면 라즈베리파이3 한 대가 거실 미디어 센터가 됩니다. 설치(1편) → 라이브러리(2편) → 한글·시간(3편) → 포스터(4편) → 화질(5편) → 오디오(6편) → 자막(7편) → 리모컨(8편). 8편을 순서대로 따라오셨다면, 이제 소파에서 리모컨만 들면 됩니다. 🍿

> 📺 **라즈베리파이 Kodi 구축·설정 시리즈 (전 8편)**
> [← 7편 한글 자막과 싱크](/linux/kodi-07-korean-subtitle-encoding-sync/) · **8편 · 리모컨과 Keymap Editor** · [시리즈 전체 보기](/categories/#linux) · [1편부터 다시 보기](/linux/kodi-01-raspberrypi-install/)
