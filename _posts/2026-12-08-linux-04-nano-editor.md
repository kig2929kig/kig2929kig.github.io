---
layout: single
title: "[Linux #04] nano 사용법 — 터미널에서 파일 열고 저장·종료까지"
excerpt: "라즈베리파이 OS Lite처럼 화면 없는 터미널에서 텍스트를 쓰는 방법. nano로 파일을 열고 저장·종료하는 단축키(Ctrl+O, Ctrl+X), 저장 깜빡했을 때 대처법, 자주 쓰는 단축키 표와 초보자가 자주 틀리는 함정을 정리했습니다."
classes: wide
toc: true
toc_sticky: true
date: 2026-12-08 21:03:00 +0900
categories: [Linux]
tags: [리눅스, 리눅스 명령어, 개발 환경]
---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **4편 · nano 편집기** · [← 3편 mkdir·touch·tree](/linux/linux-03-mkdir-touch-tree/) · [시리즈 전체 보기](/categories/#linux) · [5편 cat·head·tail →](/linux/linux-05-cat-head-tail/)

![nano 편집기를 소개하는 표지](/assets/images/linux-series/04-01-cover.jpg)

*마우스도, 메모장 아이콘도 없는 세상에서 글을 쓰는 방법.*

안녕하세요! 영혼이 반쯤 퇴근한 김부장과 함께하는 PI.LOG입니다. 😊

지난 시간, 우리는 `mkdir`과 `touch`로 `LinuxStudy`라는 멋진 프로젝트 폴더와 빈 `README.md` 파일을 만들었습니다. 그런데 여기서 아주 결정적인 문제가 하나 생겼습니다.

> 📝 "파일 껍데기만 만들면 뭐 하나요… 이 깜깜한 터미널에서 글자는 어떻게 입력하죠?"

윈도우라면 메모장(Notepad)을 더블클릭해서 글을 쓰면 그만이지만, 화면이 없는 라즈베리파이 OS Lite 환경에서는 마우스를 쓸 수 없죠.

그렇다고 좌절할 필요는 전혀 없습니다! 리눅스 터미널 안에는 윈도우 메모장만큼 가볍고 친절한 '국민 텍스트 편집기' **nano**가 살고 있거든요. 터미널에서 직접 코딩하고 글 쓰는 비법을 마스터해 봅시다!

## 🍓 리눅스의 메모장, nano란?

![nano 편집기의 특징 설명](/assets/images/linux-series/04-02-nano-intro.jpg)

*nano는 '편하게 쓰는 편집기'를 목표로 만들어진 프로그램입니다. 화면 아래에 단축키가 늘 떠 있습니다.*

nano는 리눅스 환경에서 가장 대중적인 텍스트 편집기입니다. 실무에서는 많은 개발자가 Vim이나 Emacs 같은 강력한(하지만 단축키 외우다 머리 터지는 🤯) 편집기를 쓰기도 하는데요, 리눅스 초보자분들에게는 무조건 nano부터 추천합니다. 왜냐고요?

- 🔰 **압도적인 직관성** — 윈도우 메모장처럼 그냥 타이핑하면 글이 써집니다.
- 🔌 **기본 탑재의 미학** — 라즈베리파이 OS를 포함한 거의 모든 리눅스에 기본으로 깔려 있어 따로 설치할 필요가 없습니다.

혹시 정말 안 깔려 있다면 한 줄이면 됩니다.

```bash
sudo apt install nano -y
```

## 🛠️ 1초 만에 파일 열고 글 작성하기

지난번에 만들었던 `LinuxStudy` 폴더로 이동해서 `README.md` 파일을 nano로 열어 보겠습니다. `nano 파일명`만 치면 끝입니다.

```bash
cd ~/LinuxStudy
nano README.md
```

> 💡 `cd ~ /LinuxStudy`처럼 `~`와 `/` 사이에 **공백을 넣으면 안 됩니다.** `~`(홈)와 `/LinuxStudy`(루트 아래 폴더)를 따로 해석해서 "그런 폴더 없다"는 에러가 납니다.

명령어를 치면 화면 전체가 텍스트 편집 창으로 변신합니다. 아래쪽에는 친절하게 단축키 안내판도 나오죠.

![README.md를 nano로 연 화면](/assets/images/linux-series/04-03-nano-open.jpg)

*위쪽이 편집 영역, 아래 두 줄이 단축키 안내입니다. `^`는 Ctrl 키를 뜻합니다.*

여기에 윈도우 메모장에 글을 쓰듯이 키보드로 자유롭게 내용을 입력합니다.

```text
# Linux Study

안녕하세요.
Raspberry Pi Linux 공부를 시작합니다.
```

![nano에서 내용을 입력하는 화면](/assets/images/linux-series/04-04-nano-typing.jpg)

*커서 이동은 방향키, 글자 지우기는 Backspace. 메모장과 똑같습니다.*

## 💾 가장 중요한 '저장'과 '종료' (이것만 알면 끝!)

nano에서는 윈도우의 `Ctrl + S`(저장)가 통하지 않습니다. 대신 아래 두 조합만 기억하면 됩니다.

| 하고 싶은 일 | 단축키 | 화면에 보이는 안내 |
|---|---|---|
| 저장 | `Ctrl + O` | `File Name to Write: README.md` → Enter |
| 종료 | `Ctrl + X` | 편집 화면에서 터미널로 복귀 |
| 저장하고 바로 종료 | `Ctrl + O` → Enter → `Ctrl + X` | |
| 잘라내기(한 줄) | `Ctrl + K` | |
| 붙여넣기 | `Ctrl + U` | |
| 검색 | `Ctrl + W` | `Search:` |
| 줄 번호로 이동 | `Ctrl + _` | `Go to line:` |

### 💾 파일 저장하기: Ctrl + O

`Ctrl + O`를 누르면 화면 아래에 `File Name to Write: README.md`라고 묻습니다. 이때 쿨하게 **Enter를 땅!** 치면 저장 완료입니다.

### ❌ 편집기 탈출하기: Ctrl + X

일을 다 마쳤다면 `Ctrl + X`를 눌러 다시 검은색 터미널 화면으로 빠져나옵니다.

### 🕵️ 김부장의 깜짝 에러 예방 노트

만약 내용을 수정해 놓고 저장을 깜빡한 채 `Ctrl + X`를 누르면, 구원투수처럼 **`Save modified buffer?`**(수정한 거 저장할래?) 하고 물어봅니다. 당황하지 말고 `Y`를 누른 뒤 Enter를 치면 안전하게 저장되면서 종료됩니다.

![저장·종료 안내를 설명하는 그림](/assets/images/linux-series/04-05-save-exit.jpg)

*`Y`는 저장, `N`은 저장하지 않고 나가기, `Ctrl + C`는 취소입니다. 실수로 눌렀다면 `Ctrl + C`로 돌아오세요.*

## 🔍 내가 쓴 글이 잘 저장됐는지 확인하기

편집기에서 무사히 빠져나왔다면, 파일 내용이 제대로 들어 있는지 확인해 봐야겠죠? 터미널에 아래 명령어를 입력합니다.

```bash
cat README.md
```

```text
# Linux Study

안녕하세요.
Raspberry Pi Linux 공부를 시작합니다.
kig2929kig@raspberry3:~/LinuxStudy $
```

![cat으로 README.md 내용을 확인한 화면](/assets/images/linux-series/04-06-cat-verify.jpg)

*nano로 타이핑했던 세 줄이 그대로 출력된다면 대성공입니다. 🎉*

## 📋 nano 단축키 한눈에 보기

![nano 단축키 정리 표](/assets/images/linux-series/04-07-nano-shortcuts.jpg)

*자주 쓰는 것만 익혀도 충분합니다. 나머지는 화면 아래 안내판이 항상 알려줍니다.*

![nano 저장 단축키를 귀여운 그림으로 설명](/assets/images/linux-series/04-08-nano-keys.jpg)

*"저장은 Ctrl + O, 종료는 Ctrl + X" — 이 두 개가 오늘의 핵심입니다.*

### 파일을 열지 않고 바로 만들기

nano는 없는 파일 이름을 주면 **새 파일을 만들어** 엽니다. `touch` 없이도 바로 작성할 수 있습니다.

```bash
nano memo.txt      # memo.txt가 없으면 새로 만들어서 엽니다
```

### 특정 줄로 바로 이동하기

`Ctrl + W`로 검색하거나, `Ctrl + _`를 누르고 줄 번호를 입력하면 긴 설정 파일에서도 빠르게 찾아갑니다.

```bash
sudo nano /etc/hosts       # 시스템 설정 파일도 이렇게 엽니다
```

> ⚠️ `/etc` 아래 파일은 `sudo` 없이 열면 읽기만 되고 저장이 안 됩니다. 저장할 때 `[ Error writing /etc/hosts: Permission denied ]`가 뜨면 `sudo nano`로 다시 여세요. 권한 이야기는 [#11 chmod 편](/linux/linux-11-chmod-basics/)에서 자세히 다룹니다.

## ⚠️ 초보자가 자주 밟는 함정

1. **`Ctrl + S`를 눌렀는데 화면이 멈춤** — 터미널에서는 `Ctrl + S`가 화면 출력을 멈추는(XOFF) 기능입니다. 당황하지 말고 `Ctrl + Q`를 누르면 풀립니다. 저장은 반드시 `Ctrl + O`.
2. **`Ctrl + Z`로 나가려다 편집기가 멈춘 것처럼 보임** — `Ctrl + Z`는 nano를 백그라운드로 보냅니다. `fg`를 입력하면 돌아옵니다. 종료는 `Ctrl + X`.
3. **저장 후에도 파일이 비어 있음** — Enter로 파일 이름을 확정하지 않고 ESC만 누른 경우입니다. 다시 `Ctrl + O` → Enter.
4. **`Error writing ...: Permission denied`** — 내 소유가 아니거나 읽기 전용인 파일입니다. `sudo nano 파일명`으로 엽니다.
5. **붙여넣기가 안 됨** — SSH 터미널에서는 `Shift + Insert` 또는 마우스 오른쪽 클릭 붙여넣기를 쓰는 경우가 많습니다. `Ctrl + V`는 터미널 프로그램에 따라 다르게 동작합니다.

## ☕ 마치며

> "Vim 단축키 외우다 멘탈 터지지 말고, nano로 가볍고 신나게 첫 글을 적어 보자!"

개발 공부를 시작하면 "무조건 Vim을 써야 고수다", "VS Code 원격 연동이 최고다"라며 툴부심을 부리는 경우가 종종 있습니다. 하지만 경험상, 처음부터 너무 어려운 도구를 배우느라 에너지를 쏟는 것보다 **nano처럼 쉽고 확실한 무기 하나를 제대로 다루는 게 훨씬 이득**입니다. nano만 능숙해도 라즈베리파이의 각종 시스템 설정 파일을 수정하거나 간단한 파이썬 프로그램을 짜는 데 아무런 지장이 없습니다.

여기서 자신감을 먼저 얻은 다음, 나중에 필요할 때 Vim이나 VS Code로 시야를 넓혀가도 절대 늦지 않습니다. 😉

다음 시간에는 오늘 살짝 맛보기로 사용한 `cat`을 포함해, 파일 내용을 상황에 따라 기가 막히게 훔쳐보는 텍스트 확인 4대장 **`cat`, `less`, `head`, `tail`** 이야기로 찾아오겠습니다.

---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **4편 · nano 편집기** · [← 3편 mkdir·touch·tree](/linux/linux-03-mkdir-touch-tree/) · [시리즈 전체 보기](/categories/#linux) · [5편 cat·head·tail →](/linux/linux-05-cat-head-tail/)
