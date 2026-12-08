---
layout: single
title: "[Linux #16] apt install·remove — 설치·삭제·purge·autoremove 차이 한 번에"
excerpt: "tree: command not found가 떴을 때 쓰는 apt install부터 remove·purge·autoremove의 차이까지 정리했습니다. 여러 프로그램 한 번에 설치, -y 옵션, 설치 확인 방법(which·--version·dpkg -l), 라즈베리파이 새로 세팅할 때 까는 필수 프로그램 4종까지 담았습니다."
classes: wide
toc: true
toc_sticky: true
date: 2026-12-08 21:15:00 +0900
categories: [Linux]
tags: [리눅스, 리눅스 명령어, 개발 환경]
---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **16편 · apt install·remove** · [← 15편 apt update·upgrade](/linux/linux-15-apt-update-upgrade/) · [시리즈 전체 보기](/categories/#linux) · [17편 systemctl →](/linux/linux-17-systemctl-service/)

![apt install·remove·purge·autoremove 표지](/assets/images/linux-series/16-01-cover.jpg)

*설치는 쉽습니다. 지울 때 무엇이 남는지가 진짜 차이입니다.*

안녕하세요! 영혼이 반쯤 퇴근한 김부장과 함께하는 PI.LOG입니다. 😊

지난 시간에는 리눅스에서 프로그램을 최신 상태로 유지하는 방법을 알아봤습니다.

```bash
sudo apt update
sudo apt upgrade
```

이제 프로그램 목록도 최신이고, 설치된 프로그램도 최신 버전입니다. 그런데… 혼이가 갑자기 물었습니다.

> "부장님… 새로운 프로그램은 어떻게 설치해요?"

맞습니다. 업데이트는 했지만 아직 새로운 프로그램을 설치하는 방법은 배우지 않았습니다. 오늘은 리눅스에서 프로그램을 설치하고 삭제하는 방법을 알아보겠습니다.

## 🚨 사건번호 #0016

- **의뢰인**: 김부장

김부장은 디렉터리 구조를 보기 위해 다음 명령을 입력했습니다.

```bash
tree
```

```bash
tree: command not found
```

> (혼이) "프로그램이 없는 것 같은데요?"
> (김부장) "그렇다면 설치하면 되겠네."

오늘의 사건은 **프로그램 설치와 삭제**입니다.

## apt install이란?

새로운 프로그램을 설치할 때 사용하는 명령입니다.

```bash
sudo apt update                      # 먼저 목록 갱신
sudo apt install tree
```

설치 여부를 묻는 화면이 나타납니다.

```bash
Do you want to continue? [Y/n]
```

`Y`를 입력하면 설치가 진행됩니다.

## 설치가 되었는지 확인해 봅시다

```bash
tree
```

```bash
.
├── Documents
├── Downloads
└── Pictures
```

정상적으로 실행됩니다. 다음 명령으로도 확인할 수 있습니다.

```bash
which tree
```

```bash
/usr/bin/tree
```

`/usr/bin/tree`가 출력되면 설치가 완료된 것입니다. `which`와 `whereis`는 [#08 편](/linux/linux-08-find-which-whereis/)에서 다룹니다.

## 여러 프로그램을 한 번에 설치하기

`apt`는 여러 개를 동시에 설치할 수 있습니다.

```bash
sudo apt install tree git vim htop
```

`tree`, `git`, `vim`, `htop`이 한 번에 설치됩니다.

## remove는 무엇일까요?

설치한 프로그램이 필요 없어졌다면:

```bash
sudo apt remove tree
```

프로그램은 삭제됩니다. 하지만 **설정 파일 일부는 남아 있습니다.** 나중에 다시 설치했을 때 이전 설정을 그대로 사용할 수 있도록 하기 위해서입니다.

## purge는 무엇일까요?

조금 더 강한 삭제입니다.

```bash
sudo apt purge tree
```

프로그램뿐 아니라 **설정 파일까지** 함께 삭제합니다. 즉 완전히 처음 상태로 되돌리는 것입니다.

## autoremove는 무엇일까요?

혼이가 또 질문합니다.

> "부장님, 프로그램은 지웠는데 왜 용량이 그대로예요?"

좋은 질문입니다. 프로그램을 설치하면 다른 프로그램도 함께 설치되는 경우가 있습니다. 이를 **의존성(Dependency)** 이라고 합니다.

예를 들어 A 프로그램을 설치하려면 B와 C도 필요할 수 있습니다. 그런데 A를 삭제해도 B와 C는 그대로 남아 있을 수 있습니다. 이때 사용하는 명령이:

```bash
sudo apt autoremove
```

더 이상 필요하지 않은 의존 패키지를 정리합니다.

![apt install·remove·purge·autoremove 차이 정리](/assets/images/linux-series/16-02-difference.jpg)

| 명령 | 프로그램 본체 | 설정 파일 | 의존 패키지 |
|---|---|---|---|
| `apt install` | 설치 | 생성 | 함께 설치 |
| `apt remove` | 삭제 | **남음** | 남음 |
| `apt purge` | 삭제 | **삭제** | 남음 |
| `apt autoremove` | — | — | 필요 없는 것 정리 |

## 설치 여부 확인하기

```bash
which tree
tree --version
dpkg -l | grep tree
```

앞의 두 명령이 초보자에게 가장 많이 쓰이는 방법입니다.

```bash
kig2929kig@raspberry3:~ $ dpkg -l | grep tree
ii  tree   2.1.1-2   amd64   displays an indented directory tree
```

맨 앞 `ii`는 "설치됨(installed)"을 뜻합니다.

## -y 옵션은 무엇일까요?

설치할 때마다 `Do you want to continue?`를 묻는 것이 번거로울 수 있습니다.

```bash
sudo apt install tree -y
```

`-y` 옵션을 붙이면 자동으로 Yes를 선택합니다. 하지만 무엇을 설치하는지 충분히 확인한 뒤 사용하는 습관이 좋습니다.

## 🔍 찾기: 설치 전에 어떤 패키지인지 확인하려면

```bash
apt search 이미지편집          # 이름·설명으로 검색
apt show gimp                # 패키지 정보(버전·크기·의존성) 보기
apt list --installed | grep git   # 설치된 패키지 중 git 관련
```

`apt search`로 정확한 패키지 이름을 먼저 확인하면 엉뚱한 프로그램을 설치하는 일을 줄일 수 있습니다.

## 🧰 김부장의 실무 팁: 새 라즈베리파이에 먼저 까는 4종

새로운 라즈베리파이를 세팅하면 저는 보통 다음 프로그램부터 설치합니다.

```bash
sudo apt update
sudo apt install tree git vim htop -y
```

| 프로그램 | 용도 |
|---|---|
| `tree` | 폴더 구조 보기 |
| `git` | Git 사용 |
| `vim` | 편집기 (nano가 편하면 생략 가능) |
| `htop` | 시스템 상태 확인 (CPU·메모리·프로세스) |

실습용 라즈베리파이라면 거의 필수 프로그램입니다.

## ⚠️ 초보자가 자주 밟는 함정

1. **`apt install`에 `sudo`를 빼먹음** — `Permission denied`가 납니다. 설치·삭제는 시스템 영역을 건드립니다([#14 sudo 편](/linux/linux-14-sudo/)).
2. **`E: Unable to locate package`** — 목록이 오래됐거나 패키지 이름이 틀렸습니다. `sudo apt update` 후 `apt search`로 이름을 확인하세요.
3. **remove 했는데 용량이 안 줄어듦** — 설정 파일과 의존 패키지가 남아 있습니다. `purge`와 `autoremove`를 함께 쓰세요.
4. **`autoremove`가 예상보다 많이 지움** — 화면에 나오는 삭제 목록을 꼭 읽으세요. 필요한 패키지가 포함될 수 있습니다.
5. **업데이트 중 `Could not get lock`** — 다른 `apt` 작업이 실행 중입니다. 기다리거나 해당 프로세스를 확인하세요.

## 👍 다음 이야기

이제 새로운 프로그램을 설치하고, 필요 없어진 프로그램을 삭제하는 것까지 할 수 있게 되었습니다. 그런데 라즈베리파이를 사용하다 보면 이런 명령을 자주 보게 됩니다.

```bash
sudo systemctl restart smbd
sudo systemctl status ssh
```

혼이가 고개를 갸우뚱합니다.

> "부장님, 프로그램은 설치했는데 systemctl은 또 뭔가요?"

김부장이 미소를 지으며 대답합니다.

> "프로그램을 설치하는 것과 실행하는 것은 또 다른 이야기야."

예를 들어 SSH는 원격 접속을 기다리고, Samba는 파일 공유를 담당하며, Kodi는 미디어 센터를 실행합니다. 이처럼 컴퓨터가 백그라운드에서 계속 동작하는 프로그램을 리눅스에서는 **서비스(Service)** 라고 부릅니다.

다음 편에서는 `systemctl`로 서비스를 시작하고, 중지하고, 다시 시작하는 방법을 함께 알아보겠습니다.

---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **16편 · apt install·remove** · [← 15편 apt update·upgrade](/linux/linux-15-apt-update-upgrade/) · [시리즈 전체 보기](/categories/#linux) · [17편 systemctl →](/linux/linux-17-systemctl-service/)
