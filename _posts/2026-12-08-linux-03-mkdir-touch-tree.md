---
layout: single
title: "[Linux #03] mkdir·touch·tree — 폴더와 파일 만들고 구조 한눈에 보기"
excerpt: "리눅스에서 새 폴더와 빈 파일을 만드는 mkdir·touch 사용법과 tree로 프로젝트 구조를 시각화하는 방법을 정리했습니다. 여러 폴더 한 번에 만들기, 중첩 경로 만들기 -p 옵션, tree 설치와 자주 쓰는 옵션까지 실습으로 따라 합니다."
classes: wide
toc: true
toc_sticky: true
date: 2026-12-08 21:02:00 +0900
categories: [Linux]
tags: [리눅스, 리눅스 명령어, 개발 환경]
---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **3편 · mkdir·touch·tree** · [← 2편 cd와 경로](/linux/linux-02-cd-path/) · [시리즈 전체 보기](/categories/#linux) · [4편 nano 편집기 →](/linux/linux-04-nano-editor/)

![mkdir·touch·tree로 프로젝트 폴더를 만드는 표지](/assets/images/linux-series/03-01-cover.jpg)

*마우스 오른쪽 클릭 대신, 명령어 세 줄이면 프로젝트 뼈대가 완성됩니다.*

안녕하세요! 영혼이 반쯤 퇴근한 김부장과 함께하는 PI.LOG입니다. 😊

지난 시간, `cd` 명령어로 깜깜한 터미널 세계에서 동에 번쩍 서에 번쩍 축지법을 쓰는 방법을 터득했습니다. 이제 길을 잃을 염려는 없으니 본격적으로 뭔가를 만들어 봐야겠죠?

💻 "김부장님, C언어나 파이썬 프로젝트를 시작하고 싶은데 폴더랑 파일은 어떻게 만드나요?"

윈도우에서는 바탕화면에서 마우스 오른쪽 버튼을 누르고 '새 폴더'를 만들면 그만이지만, 리눅스 터미널에서는 **명령어 몇 줄로 마우스보다 훨씬 구조적이고 깔끔한 뼈대**를 1초 만에 완성할 수 있습니다.

오늘 배울 **`mkdir`, `touch`, `tree`** 삼총사와 함께 멋진 개발 프로젝트 폴더를 뚝딱 짓는 방법을 알아보겠습니다.

## 🎯 오늘의 실습 목표: "찐 개발자 느낌의 프로젝트 구조 짜기"

터미널 명령어만 사용해서 아래처럼 정돈된 소프트웨어 개발용 프로젝트 뼈대를 만들어 볼 겁니다.

```text
LinuxStudy
├── src         (소스 코드가 들어갈 폴더)
├── include     (헤더 파일 등이 들어갈 폴더)
├── docs        (문서 파일이 들어갈 폴더)
└── README.md   (프로젝트 설명서 파일)
```

![LinuxStudy 프로젝트 목표 구조](/assets/images/linux-series/03-02-project-goal.jpg)

*오늘의 목표는 이 구조를 명령어만으로 완성하는 것입니다.*

## 1️⃣ 📁 공사 시작! 새 폴더 만들기 — mkdir

`mkdir`은 **M**a**k**e **Dir**ectory의 약자로, 새로운 폴더를 생성하는 명령어입니다. 먼저 안전한 내 방(홈 디렉터리)으로 이동한 뒤 프로젝트 폴더를 지어 봅시다.

```bash
cd ~              # 내 홈으로 이동
mkdir LinuxStudy  # 새 폴더 생성
ls                # 잘 만들어졌는지 확인
```

```bash
kig2929kig@raspberry3:~ $ mkdir LinuxStudy
kig2929kig@raspberry3:~ $ ls
Desktop  Documents  Downloads  LinuxStudy  Pictures
```

![mkdir로 폴더를 만드는 실습 화면](/assets/images/linux-series/03-03-mkdir-practice.jpg)

*`mkdir 폴더이름` 한 줄이면 끝. 성공하면 아무 말도 하지 않는 것이 리눅스의 예의입니다.*

그다음, 새로 만든 폴더 안으로 쏙 들어갑니다.

```bash
cd LinuxStudy
pwd
```

```bash
kig2929kig@raspberry3:~/LinuxStudy $
```

![cd로 새 폴더에 들어간 화면](/assets/images/linux-series/03-04-cd-into-project.jpg)

*프롬프트의 `~`가 `~/LinuxStudy`로 바뀌면 제대로 들어온 것입니다.*

### 💡 김부장의 한 방 팁: 여러 폴더를 동시에 뚝딱 만들기

실제 프로젝트에서는 폴더를 하나씩 만들면 감질납니다. 리눅스에서는 **한 칸씩 띄어쓰기**만 해주면 여러 폴더를 동시에 생성할 수 있습니다.

```bash
mkdir src include docs
```

단 한 줄로 `src`, `include`, `docs` 폴더가 동시에 생깁니다. 🧙‍♂️

![여러 폴더를 한 번에 만든 화면](/assets/images/linux-series/03-05-multi-mkdir.jpg)

*`mkdir src include docs` — 공백으로 구분하면 나란히 생성됩니다.*

### mkdir 옵션 정리

| 옵션 | 뜻 | 예시 |
|---|---|---|
| `-p` | 상위 폴더까지 한 번에 만들기 (없으면 자동 생성) | `mkdir -p project/src/test` |
| `-v` | 만들 때마다 메시지 출력 | `mkdir -v logs` |
| `-m` | 권한을 지정해서 만들기 | `mkdir -m 700 secret` |

`-p`는 특히 자주 씁니다. `mkdir a/b/c`는 `a`와 `b`가 없으면 **에러**가 나지만, `mkdir -p a/b/c`는 없는 상위 폴더를 전부 만들어 줍니다. 스크립트에서 폴더를 준비할 때 `mkdir -p`를 습관처럼 쓰면 "이미 있음" 에러도 무시할 수 있습니다.

```bash
mkdir -p ~/projects/LinuxStudy/logs
```

## 2️⃣ 📄 빈 도화지(파일) 준비하기 — touch

폴더라는 방을 만들었으니, 이제 글을 쓸 파일을 배치해야겠죠? 이때 쓰는 명령어가 `touch`입니다. 우선 이 프로젝트가 어떤 프로젝트인지 설명해 줄 설명서 파일을 만들어 봅니다.

```bash
touch README.md
```

이어서 소스 폴더 안에도 코딩용 빈 파일을 슥 던져놓아 볼까요?

```bash
touch src/main.c
# 파이썬 개발자라면 touch src/main.py 도 좋습니다!
```

```bash
kig2929kig@raspberry3:~/LinuxStudy $ touch README.md src/main.c
kig2929kig@raspberry3:~/LinuxStudy $ ls -l
-rw-r--r-- 1 kig2929kig kig2929kig  0 Dec  8 10:04 README.md
drwxr-xr-x 2 kig2929kig kig2929kig 4096 Dec  8 10:04 src
```

### 🕵️ 김부장의 명령어 비하인드 스토리

사실 `touch`는 원래 파일의 **생성·수정 날짜와 시간을 변경**하는 명령어입니다. 그런데 입력한 파일 이름이 존재하지 않으면, 컴퓨터가 자동으로 아주 깨끗한 **빈 파일을 새로 생성**해 주는 특성이 있습니다. 그래서 실무에서는 파일 생성용 치트키로 99% 사용됩니다.

```bash
touch -d "2026-12-01 09:00" README.md   # 날짜를 바꾸는 원래 기능
stat README.md                          # 확인
```

> 💡 `touch`로 만든 파일은 **0바이트 빈 파일**입니다. 내용을 채우려면 다음 편의 `nano` 같은 편집기가 필요합니다.

## 3️⃣ 🌳 우리 집 조감도 한눈에 보기 — tree

파일과 폴더를 열심히 만들었는데, 구조가 깊어질수록 `ls`만으로는 전체 모습을 파악하기 힘듭니다. 이럴 때 프로젝트의 계층 구조를 나무처럼 예쁘게 시각화해 주는 구원투수가 바로 `tree`입니다.

Raspberry Pi OS Lite에는 기본 설치가 안 되어 있을 수 있으니, 아래 명령어로 설치합니다.

```bash
sudo apt update
sudo apt install tree -y
```

![tree 설치와 실행 준비 화면](/assets/images/linux-series/03-06-tree-intro.jpg)

*설치가 끝나면 어떤 폴더든 나무 모양으로 펼쳐 볼 수 있습니다.*

설치가 끝났다면, 감격스러운 마음으로 대망의 명령어를 입력합니다.

```bash
tree
```

```text
.
├── docs
├── include
├── README.md
└── src
    └── main.c

4 directories, 4 files
kig2929kig@raspberry3:~/LinuxStudy $
```

![apt install tree로 설치하는 화면](/assets/images/linux-series/03-07-tree-install.jpg)

*처음에 목표로 했던 프로젝트 가지치기 구조가 그대로 펼쳐집니다. 이 맛에 터미널 씁니다. 😎*

![tree 실행 결과](/assets/images/linux-series/03-08-tree-output.jpg)

*폴더 개수와 파일 개수까지 아래에 요약해 줍니다.*

### tree 자주 쓰는 옵션

| 옵션 | 설명 | 예시 |
|---|---|---|
| `-L 2` | 깊이 2단계까지만 | `tree -L 2` |
| `-d` | 폴더만 보기 | `tree -d` |
| `-a` | 숨김 파일 포함 | `tree -a` |
| `-h` | 파일 크기 함께 표시 | `tree -h` |
| `-C` | 색상 강제 출력 (파이프로 넘길 때) | `tree -C \| less -R` |

## ⚠️ 초보자가 자주 밟는 함정

1. **`mkdir: cannot create directory ‘a/b’: No such file or directory`** — 상위 폴더가 없어서 생깁니다. `mkdir -p a/b`로 해결하세요.
2. **`mkdir: cannot create directory ‘LinuxStudy’: File exists`** — 이미 있는 폴더입니다. 지우고 다시 만들기 전에 `ls -l LinuxStudy`로 내용을 확인하세요. 소중한 파일이 들어 있을 수 있습니다.
3. **폴더 이름에 공백** — `mkdir My Project`는 `My`와 `Project` 두 개를 만듭니다. `mkdir "My Project"`처럼 따옴표로 감싸세요.
4. **`tree: command not found`** — 설치가 안 된 것입니다. `sudo apt install tree`로 설치합니다.
5. **`touch`는 파일을 덮어쓰지 않습니다** — 이미 있는 파일에 `touch`를 하면 내용은 그대로 두고 수정 시간만 갱신됩니다. 실수로 지울 걱정은 없습니다.

## ☕ 마치며

> "코드 정리 안 하는 개발자의 폴더는 김부장의 어지러운 책상 서랍과 같다… 미리 정리하자!"

리눅스에서 코딩을 잘하는 비결 중 하나는 **시작하기 전에 폴더 정리부터 예쁘게 해두는 것**입니다. C언어나 파이썬 공부를 시작한다면 오늘 배운 명령어로 `CStudy`나 `PythonStudy` 폴더를 만들고, 그 아래 `src`, `docs`를 미리 분리하는 습관을 들여 보세요. 프로젝트가 수십 개로 늘어나도 길을 잃지 않는 깔끔한 개발자가 됩니다.

`mkdir`, `touch`, `tree`는 앞으로 라즈베리파이로 개인 홈서버를 구축하거나 IoT 센서를 제어하는 프로그램을 짤 때 뼈대를 이루는 필수 명령어입니다. 꼭 손으로 직접 입력해 보세요!

다음 시간에는 오늘 만든 빈 파일(`main.c`, `README.md`) 속에 직접 글을 쓰고 코딩할 수 있게 해주는 리눅스계의 메모장, **텍스트 편집기 nano 완벽 활용법**으로 찾아오겠습니다.

---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **3편 · mkdir·touch·tree** · [← 2편 cd와 경로](/linux/linux-02-cd-path/) · [시리즈 전체 보기](/categories/#linux) · [4편 nano 편집기 →](/linux/linux-04-nano-editor/)
