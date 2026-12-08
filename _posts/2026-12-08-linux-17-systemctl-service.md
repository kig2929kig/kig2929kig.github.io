---
layout: single
title: "[Linux #17] systemctl 사용법 — 서비스 시작·중지·재시작과 자동 실행"
excerpt: "SSH가 갑자기 Connection refused로 안 될 때, 원인은 서비스가 멈춰 있어서일 수 있습니다. systemctl status·start·stop·restart·enable·disable의 차이, active(running)과 failed 읽는 법, enable --now와 목록 확인까지 김부장과 정리했습니다."
classes: wide
toc: true
toc_sticky: true
date: 2026-12-08 21:16:00 +0900
categories: [Linux]
tags: [리눅스, 서버 구축, 트러블슈팅]
---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **17편 · systemctl** · [← 16편 apt install·remove](/linux/linux-16-apt-install-remove/) · [시리즈 전체 보기](/categories/#linux) · [18편 journalctl →](/linux/linux-18-journalctl-logs/)

![systemctl 서비스 관리 표지](/assets/images/linux-series/17-01-cover.jpg)

*설치한 프로그램이 곧바로 돌아가는 건 아닙니다. 서비스로 켜 줘야 합니다.*

안녕하세요! 영혼이 반쯤 퇴근한 김부장과 함께하는 PI.LOG입니다. 😊

지난 시간에는 `apt install`, `remove`, `purge`, `autoremove`로 리눅스 프로그램을 설치하고 삭제하는 방법을 알아봤습니다. 그런데 프로그램을 설치했다고 해서 모든 프로그램이 곧바로 동작하는 것은 아닙니다. 라즈베리파이를 사용하다 보면 다음과 같은 명령어를 자주 만나게 됩니다.

```bash
sudo systemctl restart smbd
sudo systemctl status ssh
```

지난 편에서도 프로그램을 설치하는 것과 실행하는 것은 다른 이야기라고 예고했습니다. 이번에는 `systemctl`로 백그라운드 서비스를 관리해 보겠습니다.

## 🚨 사건번호 #0017

- **의뢰인**: 김부장

김부장은 노트북에서 라즈베리파이에 접속하기 위해 SSH를 실행했습니다. 그런데 평소에는 잘되던 접속이 오늘은 되지 않습니다.

```bash
ssh: connect to host 192.168.0.20 port 22:
Connection refused
```

혼이가 걱정스러운 표정으로 묻습니다.

> "부장님, 라즈베리파이가 고장 난 거 아니에요?"

김부장은 잠시 생각하다가 터미널에 다음 명령어를 입력했습니다.

```bash
sudo systemctl status ssh
```

화면에는 이런 문구가 보였습니다.

```bash
Active: inactive (dead)
```

김부장이 고개를 끄덕입니다.

> "컴퓨터가 고장 난 게 아니라 SSH 서비스가 멈춰 있었구나."

오늘의 사건은 **리눅스 서비스 관리**입니다.

## 서비스(Service)란 무엇일까요?

일반적인 프로그램은 사용자가 직접 실행하고 종료합니다. 예를 들어 터미널에서 `nano`를 실행하면 편집기가 열리고, 편집기를 종료하면 프로그램도 끝납니다.

하지만 일부 프로그램은 사용자가 화면에서 직접 조작하지 않아도 컴퓨터 뒤편에서 계속 동작해야 합니다.

- `ssh` — 원격 접속 요청을 기다립니다.
- `smbd` — Samba 파일 공유 요청을 처리합니다.
- `cron` — 정해진 시간에 작업을 실행합니다.
- `NetworkManager` — 네트워크 연결을 관리합니다.

이처럼 **백그라운드에서 계속 실행되며 특정 기능을 제공하는 프로그램**을 서비스라고 합니다. 일반 프로그램이 직접 손님을 상대하는 직원이라면, 서비스는 보이지 않는 곳에서 계속 일하는 당직 직원과 비슷합니다.

## systemctl이란?

`systemctl`은 리눅스 서비스를 관리하는 명령어입니다. 서비스의 상태를 확인하거나 다음 작업을 할 수 있습니다.

- 상태 확인
- 시작
- 중지
- 재시작
- 부팅 시 자동 실행 설정
- 부팅 시 자동 실행 해제

```bash
systemctl 동작 서비스명
```

```bash
systemctl status ssh          # 상태 확인 (sudo 없이도 대부분 가능)
sudo systemctl start ssh      # 시작 (관리자 권한 필요)
```

상태 확인은 보통 `sudo` 없이 되고, 서비스를 시작·중지·설정하는 명령에는 `sudo`를 붙입니다.

## 서비스 상태 확인하기 — status

```bash
systemctl status ssh
```

![systemctl status ssh 실행 결과](/assets/images/linux-series/17-02-status.jpg)

*`Active` 줄만 읽어도 절반은 진단이 끝납니다.*

여기서 가장 먼저 살펴볼 부분은 `Active`입니다.

| 표시 | 의미 |
|---|---|
| `active (running)` | 서비스가 정상적으로 실행 중 |
| `inactive (dead)` | 현재 실행되지 않고 있음 |
| `failed` | 실행을 시도했지만 오류 발생 |
| `activating` | 시작 중 |

`failed`가 보인다면 단순히 다시 시작하기보다, 화면 아래쪽에 표시된 오류 메시지도 함께 확인해야 합니다. `status` 화면에서 빠져나오려면 `q`를 누릅니다.

## 서비스를 시작하기 — start

멈춰 있는 SSH 서비스를 시작해 보겠습니다.

```bash
sudo systemctl start ssh
systemctl status ssh
```

명령을 입력해도 성공했다는 문구가 따로 나타나지 않을 수 있습니다. 리눅스 명령어는 정상적으로 처리되면 아무 메시지도 출력하지 않는 경우가 많습니다. 따라서 다시 상태를 확인합니다.

```bash
Active: active (running)
```

간단하게 실행 여부만 확인하려면:

```bash
systemctl is-active ssh
```

```bash
active
```

## 서비스를 중지하기 — stop

```bash
sudo systemctl stop ssh
systemctl status ssh
```

```bash
Active: inactive (dead)
```

> ⚠️ SSH로 원격 접속한 상태에서 SSH 서비스를 중지하면 현재 연결이 끊기거나 다시 접속하지 못할 수 있습니다.

> (혼이) "부장님, SSH로 접속해 놓고 SSH를 끄면 어떻게 해요?"
> (김부장) "그래서 서비스 명령은 입력하기 전에 한 번 더 확인해야 해."

## 서비스를 다시 시작하기 — restart

설정을 변경했거나 동작이 이상할 때는 서비스를 다시 시작합니다.

```bash
sudo systemctl restart ssh
sudo systemctl restart smbd
```

```text
restart = stop → start
```

```bash
systemctl status smbd
systemctl is-active smbd
```

## 설정만 다시 불러오기 — reload

일부 서비스는 완전히 중지하지 않고 설정 파일만 다시 읽어 들일 수 있습니다.

```bash
sudo systemctl reload 서비스명
```

`reload`를 지원하는 서비스라면 연결을 끊지 않고 설정을 다시 적용할 수 있습니다. 모든 서비스가 지원하는 것은 아니므로, 지원하지 않는 서비스에서 실행하면 오류가 납니다. 그럴 때는 `restart`를 씁니다.

## 부팅할 때 자동으로 실행하기 — enable

서비스를 직접 시작했더라도 라즈베리파이를 재부팅한 뒤에는 다시 멈춰 있을 수 있습니다.

```bash
sudo systemctl enable ssh
systemctl is-enabled ssh
```

```bash
enabled
```

## 자동 실행 해제하기 — disable

```bash
sudo systemctl disable ssh
systemctl is-enabled ssh
```

```bash
disabled
```

> ⚠️ `disable`은 **현재 실행 중인 서비스를 즉시 중지하지 않습니다.** 다음 부팅부터 자동 실행되지 않도록 설정할 뿐입니다.

현재 실행 중인 서비스까지 중지하려면 `stop`도 함께 사용합니다.

```bash
sudo systemctl stop ssh
sudo systemctl disable ssh
```

### 한 번에 처리하는 --now

```bash
sudo systemctl enable --now ssh      # 자동 실행 설정 + 즉시 시작
sudo systemctl disable --now ssh     # 자동 실행 해제 + 즉시 중지
```

## 📋 명령어 한눈에 정리

![systemctl 명령어 정리](/assets/images/linux-series/17-03-guide.jpg)

| 명령어 | 기능 |
|---|---|
| `systemctl status ssh` | 서비스 상태 확인 |
| `sudo systemctl start ssh` | 서비스 시작 |
| `sudo systemctl stop ssh` | 서비스 중지 |
| `sudo systemctl restart ssh` | 서비스 재시작 |
| `sudo systemctl reload ssh` | 설정 다시 불러오기 |
| `sudo systemctl enable ssh` | 부팅 시 자동 실행 설정 |
| `sudo systemctl disable ssh` | 부팅 시 자동 실행 해제 |
| `systemctl is-active ssh` | 현재 실행 여부만 확인 |
| `systemctl is-enabled ssh` | 자동 실행 설정 여부 확인 |

## 실행 중인 서비스 목록 확인하기

```bash
systemctl list-units --type=service --state=running
```

목록이 길게 나타나면 방향키나 Page Up/Down으로 이동하고, 종료는 `q`.

설치된 서비스 전체를 확인하려면:

```bash
systemctl list-unit-files --type=service
```

![systemctl list-unit-files 실행 결과](/assets/images/linux-series/17-04-list-units.jpg)

*서비스가 매우 많습니다. 원하는 것을 찾을 때는 grep과 파이프를 함께 씁니다.*

```bash
systemctl list-unit-files --type=service | grep ssh
```

```text
systemctl의 출력 → 파이프(|) → grep으로 ssh 검색
```

이전 시간에 배운 명령어가 다시 등장했습니다. 명령어는 하나씩 따로 존재하는 것이 아니라 서로 연결해서 사용할 수 있습니다([#10 파이프 편](/linux/linux-10-pipe-grep/)).

## ⚠️ 초보자가 자주 밟는 함정

1. **`systemctl start`에 `sudo`를 빼먹음** — `Failed to start ...: Access denied`가 납니다.
2. **`enable`만 하고 서비스가 안 도는 걸로 오해** — `enable`은 다음 부팅부터입니다. 지금 켜려면 `start` 또는 `enable --now`.
3. **`restart` 후 확인을 안 함** — `status`로 `active (running)`을 확인하는 습관이 필요합니다.
4. **`smbd`와 `smb`를 헷갈림** — Samba는 `smbd`입니다. `systemctl status smb`는 실패합니다.
5. **`Failed to restart ...: Unit not found`** — 패키지가 설치되지 않았거나 서비스 이름이 다릅니다. `systemctl list-unit-files | grep 이름`으로 확인하세요.

> 💡 파이썬 앱이나 웹 서버를 24시간 서비스로 등록하는 방법은 별도 글로 정리해 두었습니다. [systemd 유닛 파일로 무중단 서비스 만들기](/linux/linux-systemd-service/)를 참고하세요.

## 👍 다음 이야기

김부장은 멈춰 있던 SSH 서비스를 다시 시작했습니다.

```bash
sudo systemctl restart ssh
```

그런데 이번에는 서비스가 정상적으로 시작되지 않았습니다. 화면에는 짧은 오류 메시지만 표시됩니다.

```bash
Job for ssh.service failed
```

혼이가 걱정스러운 표정으로 묻습니다.

> "부장님, 서비스가 실패한 이유는 어디에서 확인해요?"

김부장이 잠시 터미널을 바라보다 대답합니다.

> "리눅스는 프로그램이 실행되고 멈춘 기록을 로그로 남겨. 그 기록을 확인하면 원인을 찾을 수 있어."

다음 편에서는 `journalctl`로 서비스 로그를 확인하고 오류의 원인을 찾는 방법을 알아보겠습니다. 김부장과 혼이의 리눅스 이야기는 계속됩니다. 😊

---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **17편 · systemctl** · [← 16편 apt install·remove](/linux/linux-16-apt-install-remove/) · [시리즈 전체 보기](/categories/#linux) · [18편 journalctl →](/linux/linux-18-journalctl-logs/)
