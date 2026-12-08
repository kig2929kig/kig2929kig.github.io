---
layout: single
title: "[Linux #15] apt update와 apt upgrade의 차이 — 왜 둘 다 실행해야 할까요?"
excerpt: "sudo apt update를 했는데 왜 239개 패키지가 업그레이드 대기 중일까요? update는 최신 프로그램 목록만 받아오고, upgrade는 실제 프로그램을 교체합니다. 마트 전단지 비유로 Repository·update·upgrade·full-upgrade의 차이를 정리했습니다."
classes: wide
toc: true
toc_sticky: true
date: 2026-12-08 21:14:00 +0900
categories: [Linux]
tags: [리눅스, 리눅스 명령어, 개발 환경]
---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **15편 · apt update·upgrade** · [← 14편 sudo](/linux/linux-14-sudo/) · [시리즈 전체 보기](/categories/#linux) · [16편 apt install·remove →](/linux/linux-16-apt-install-remove/)

![Repository 창고를 설명하는 표지](/assets/images/linux-series/15-01-cover.jpg)

*update는 전단지를 받아오는 일, upgrade는 실제로 장을 보는 일.*

안녕하세요! 영혼이 반쯤 퇴근한 김부장과 함께하는 PI.LOG입니다. 😊

지난 시간에는 리눅스에서 관리자 권한을 사용하는 `sudo`를 알아봤습니다. 그리고 글 마지막에 이런 명령어가 등장했죠.

```bash
sudo apt update
```

리눅스를 처음 배우면 대부분 이 명령어를 가장 먼저 입력합니다. 그런데 조금 지나면 또 다른 명령어를 보게 됩니다.

```bash
sudo apt upgrade
```

혼이는 고개를 갸우뚱했습니다.

> "부장님, 둘 다 업데이트 아닌가요?"

정말 많이 하는 질문입니다. 오늘은 `apt update`와 `apt upgrade`의 차이를 쉽게 알아보겠습니다.

## 🚨 사건번호 #0015

- **의뢰인**: 김부장
- **사건 내용**: "업데이트가 끝났는데 왜 또 업그레이드할 패키지가 239개나 남았어요?"
- **주요 메시지**: `239 packages can be upgraded.`
- **핵심 명령어**: `apt update && apt upgrade`

김부장은 라즈베리파이를 켜고 평소처럼 입력했습니다.

```bash
sudo apt update
```

잠시 후

```bash
239 packages can be upgraded.
```

라는 메시지가 나타났습니다.

> (혼이) "업데이트가 끝났는데 왜 또 업그레이드할 패키지가 239개나 남아 있어요?"
> (김부장) "그러게… update 했는데 아직 업데이트가 안 된 건가?"

오늘의 사건은 **update와 upgrade의 차이**입니다.

## 먼저 apt가 무엇일까요?

많은 사람이 `apt`를 하나의 명령어라고 생각합니다. 사실 `apt`는 **프로그램을 관리하는 도구**입니다. 윈도우에는 Microsoft Store가 있고, 안드로이드에는 Play Store, 아이폰에는 App Store가 있습니다. 리눅스에는 **APT**라는 패키지 관리자가 있습니다. 프로그램 설치, 삭제, 업데이트, 검색을 모두 담당합니다.

## 🍎 마트 쇼핑으로 생각하면 쉽습니다

혼이가 마트에 장을 보러 갑니다. 마트 입구에는 오늘 판매하는 상품 목록이 있습니다.

```text
🍎 사과
🥛 우유
🍞 빵
🥚 계란
```

그런데 며칠 전에 받은 전단지를 가지고 쇼핑하면 어떻게 될까요? 품절된 상품도 있고, 가격도 바뀌었고, 새로운 상품도 생겼습니다. 그래서 가장 먼저 해야 하는 일은 **최신 전단지를 가져오는 것**입니다. 리눅스도 똑같습니다.

## apt update는 무엇을 할까요?

`sudo apt update`는 프로그램을 설치하지 않습니다. 업데이트도 하지 않습니다. 삭제도 하지 않습니다. 하는 일은 단 하나입니다.

> 최신 프로그램 목록을 서버에서 받아옵니다.

즉, 마트에서 최신 전단지를 받아오는 것과 같습니다.

```text
기존 목록 ❌
   ↓
최신 목록 ⭕
```

그래서 `update`를 실행해도 컴퓨터에는 아무 프로그램도 바뀌지 않습니다.

## Repository란 무엇일까요?

프로그램은 어디에서 받아오는 걸까요? 바로 **Repository(저장소)** 입니다. 리눅스 프로그램들이 모여 있는 창고라고 생각하면 됩니다.

```text
Repository
📦 Python
📦 Vim
📦 Nano
📦 Tree
📦 Git
📦 GCC
```

리눅스는 이 창고에서 최신 목록을 받아옵니다. 바로 이것이 `sudo apt update`입니다.

## apt upgrade는 무엇을 할까요?

이제 최신 목록을 받았습니다. 하지만 아직 내 컴퓨터는 아무것도 바뀌지 않았습니다. 실제로 프로그램을 최신 버전으로 바꾸려면:

```bash
sudo apt upgrade
```

```text
update  → 목록만 갱신
upgrade → 실제 프로그램 교체
```

설치된 프로그램을 최신 버전으로 교체합니다.

## upgrade만 먼저 하면?

가능은 하지만 좋은 습관이 아닙니다. 오래된 목록을 가지고 업데이트를 시도할 수 있기 때문입니다. 그래서 대부분의 리눅스 사용자는 항상 다음 순서로 실행합니다.

```bash
sudo apt update
sudo apt upgrade
```

한 줄로 이어 붙이면 업데이트 목록을 받아온 뒤 바로 업그레이드할 수 있습니다.

```bash
sudo apt update && sudo apt upgrade -y
```

`&&`는 앞 명령이 성공했을 때만 뒤 명령을 실행합니다. `-y`는 중간 확인 질문에 자동으로 `y`를 답합니다.

## upgrade와 full-upgrade는 무엇이 다를까요?

```bash
sudo apt full-upgrade
```

| 명령 | 동작 |
|---|---|
| `apt upgrade` | 가능한 업데이트만 진행. 다른 패키지를 **삭제해야 하는 경우에는 업데이트하지 않음** |
| `apt full-upgrade` | 필요하면 패키지를 삭제하거나 새로운 의존성을 설치하면서까지 업데이트 진행 |

`full-upgrade`는 커널이나 라이브러리처럼 의존성이 얽힌 패키지를 다룰 때 필요하지만, 패키지가 제거될 수 있으므로 내용을 확인하고 실행하는 것이 좋습니다.

## 📌 오늘의 핵심 정리

![apt update와 upgrade의 차이 정리](/assets/images/linux-series/15-02-summary.jpg)

- ✅ `apt`는 리눅스 프로그램 관리자입니다.
- ✅ Repository는 프로그램 창고입니다.
- ✅ `apt update`는 최신 프로그램 목록만 받아옵니다.
- ✅ `apt upgrade`는 실제 프로그램을 업데이트합니다.
- ✅ 보통은 `update → upgrade` 순서로 실행합니다.

## ⚠️ 초보자가 자주 밟는 함정

1. **`apt-update`처럼 하이픈 사용** — `apt update`는 하이픈이 아니라 띄어 씁니다. `apt-get update`는 예전 방식이고 지금도 동작합니다.
2. **`sudo` 없이 실행** — 목록을 쓰는 권한이 없어 `Permission denied`가 납니다([#14 sudo 편](/linux/linux-14-sudo/)).
3. **`apt update`만 하고 "업데이트 끝!"** — 프로그램은 그대로입니다. `apt upgrade`까지 해야 실제로 바뀝니다.
4. **업데이트 중 `Could not get lock`** — 다른 `apt` 작업이나 자동 업데이트가 실행 중입니다. 잠시 기다리거나 `sudo systemctl stop unattended-upgrades` 후 다시 시도하세요.
5. **디스크 부족으로 실패** — 업데이트는 공간을 씁니다. `df -h`로 확인하세요([#22 df 편](/linux/linux-22-df-disk-space/)).

## 👉 다음 이야기

프로그램을 업데이트하는 방법은 알게 되었습니다. 그렇다면 새로운 프로그램은 어떻게 설치할까요? `tree`, `git`, `vim`, `htop` 같은 프로그램은 어떻게 설치할까요?

다음 편에서는 `apt install`과 `apt remove`로 프로그램을 설치하고 삭제하는 방법을 알아보겠습니다. `remove`, `purge`, `autoremove`의 차이도 함께 살펴보겠습니다. 김부장과 혼이의 리눅스 이야기는 계속됩니다. 😊

---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **15편 · apt update·upgrade** · [← 14편 sudo](/linux/linux-14-sudo/) · [시리즈 전체 보기](/categories/#linux) · [16편 apt install·remove →](/linux/linux-16-apt-install-remove/)
