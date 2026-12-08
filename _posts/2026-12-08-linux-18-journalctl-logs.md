---
layout: single
title: "[Linux #18] journalctl 사용법 — 서비스가 왜 멈췄는지 로그로 찾기"
excerpt: "systemctl status에 failed가 떴을 때 원인을 찾는 journalctl 사용법. -u로 서비스 로그, -xeu로 상세 오류, -f로 실시간 감시, --since로 시간대 지정, -b로 부팅 단위 구분, -p err로 오류만 골라보기, 디스크 사용량 확인과 정리까지 정리했습니다."
classes: wide
toc: true
toc_sticky: true
date: 2026-12-08 21:17:00 +0900
categories: [Linux]
tags: [리눅스, 서버 구축, 트러블슈팅]
---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **18편 · journalctl** · [← 17편 systemctl](/linux/linux-17-systemctl-service/) · [시리즈 전체 보기](/categories/#linux) · [19편 cron·crontab →](/linux/linux-19-cron-crontab/)

![journalctl로 오류 로그를 확인하는 표지](/assets/images/linux-series/18-01-cover.jpg)

*서비스가 멈춘 건 알겠는데, 도대체 왜?*

안녕하세요. 영혼이 반쯤 퇴근한 김부장과 함께 소소한 일상과 기술을 기록하는 PI.LOG입니다. 😊

지난 글에서는 `systemctl`로 리눅스 서비스를 확인하고 제어해 보았습니다.

```bash
systemctl status ssh
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
```

그런데 서비스를 시작했을 때 다음과 같은 결과가 나타난다면 어떻게 해야 할까요?

```bash
Active: failed
```

`systemctl status` 화면 아래쪽에는 최근 오류가 몇 줄 표시되지만, 그것만으로 원인을 찾기 어려울 때가 있습니다.

> "서비스가 멈춘 건 알겠는데, 도대체 왜 멈춘 거지?"

이때 사용하는 명령어가 바로 `journalctl`입니다.

## 오늘 배울 내용

- 리눅스 로그란 무엇인가?
- `systemctl`과 `journalctl`의 차이
- 전체 시스템 로그 확인하기
- 특정 서비스의 로그만 확인하기
- 최근 로그부터 확인하기
- 실시간으로 로그 감시하기
- 오늘 발생한 오류만 확인하기
- 현재 부팅과 이전 부팅 로그 구분하기
- 오류 등급으로 필터링하기
- 라즈베리파이 문제 발생 시간 추적하기

## 1. 리눅스 로그란 무엇일까?

컴퓨터에서 실행되는 서비스와 프로그램은 작동 과정에서 여러 기록을 남깁니다.

- 서비스 시작·종료 시간
- 설정 파일 오류
- 네트워크 연결 실패
- 사용자 로그인 기록
- 저장 장치 오류
- 권한 부족
- 프로그램 충돌
- 시스템 부팅 과정

이러한 기록을 **로그(Log)** 라고 합니다. 로그는 문제가 발생한 뒤 원인을 추적할 때 매우 중요합니다. 사람의 기억은 시간이 지나면 흐려지지만, 로그에는 당시 발생한 사건과 시간이 남아 있습니다.

> 로그는 리눅스가 매일 작성하는 업무일지입니다.

## 2. systemctl과 journalctl의 차이

| 명령어 | 주요 역할 |
|---|---|
| `systemctl` | 서비스 상태 확인·시작·중지·재시작 |
| `journalctl` | 서비스와 시스템이 남긴 로그 검색 |

쉽게 비유하면 다음과 같습니다.

> `systemctl`은 현재 상태를 보여주는 **계기판**이고, `journalctl`은 사고 전후를 기록한 **블랙박스**입니다.

`systemctl`에서 `failed`를 발견했다면, 다음 단계는 `journalctl`로 원인을 찾는 것입니다.

## 3. 전체 시스템 로그 확인하기

```bash
sudo journalctl
```

```bash
Jul 27 09:14:31 raspberrypi systemd[1]: Starting ssh.service...
Jul 27 09:14:31 raspberrypi sshd[712]: Server listening on 0.0.0.0 port 22.
Jul 27 09:14:31 raspberrypi systemd[1]: Started ssh.service.
```

한 줄에는 일반적으로 다음 정보가 들어 있습니다.

```text
날짜와 시간 / 컴퓨터 이름 / 서비스 또는 프로세스 이름 / 발생한 내용
```

로그가 많으면 `less`와 비슷한 화면으로 표시됩니다.

| 키 | 기능 |
|---|---|
| `↑`, `↓` | 한 줄씩 이동 |
| Page Up / Page Down | 이전 / 다음 페이지 |
| `G` | 가장 마지막으로 이동 |
| `/단어` | 단어 검색 |
| `n` | 다음 검색 결과 |
| `q` | 종료 |

전체 로그는 양이 매우 많기 때문에 처음부터 모두 읽기보다 **서비스·시간·오류 등급으로 범위를 좁히는 것**이 좋습니다.

## 4. 최근 로그부터 확인하기

`journalctl`은 기본적으로 오래된 로그부터 보여줍니다. 최근 발생한 문제를 확인할 때는 `-r` 옵션을 사용합니다.

```bash
sudo journalctl -r
```

가장 최근 기록이 화면 위쪽에 나타나므로 방금 발생한 오류를 찾기 편합니다.

![journalctl 최근 로그를 확인하는 화면](/assets/images/linux-series/18-03-journal-tail.jpg)

*최근 로그부터 보면 "방금 무슨 일이 있었는지"가 가장 먼저 눈에 들어옵니다.*

```bash
sudo journalctl -n 20     # 최근 20줄
sudo journalctl -n 50     # 최근 50줄
```

## 5. 특정 서비스의 로그만 확인하기

```bash
sudo journalctl -u ssh
```

```bash
sudo journalctl -u ssh -n 30
sudo journalctl -u smbd
sudo journalctl -u cron
```

`-u`는 systemd의 특정 유닛(Unit)을 선택한다는 의미입니다. 서비스 이름이 정확히 기억나지 않는다면 먼저 확인합니다.

```bash
systemctl list-units --type=service
systemctl list-unit-files --type=service | grep ssh
```

## 6. systemctl에서 journalctl로 바로 연결하기

```bash
systemctl status ssh
```

`Active: failed`가 보이면 해당 서비스의 상세 로그를 확인합니다.

```bash
sudo journalctl -xeu ssh
```

| 옵션 | 의미 |
|---|---|
| `-x` | 로그에 보충 설명이 있으면 함께 표시 |
| `-e` | 로그의 마지막 부분으로 이동 |
| `-u ssh` | SSH 서비스 로그만 선택 |

> `systemctl status`에서 이상을 발견하고, `journalctl -xeu`로 원인을 찾는 것이 기본 흐름입니다.

![journalctl -xe로 오류 로그를 확인하는 화면](/assets/images/linux-series/18-02-journal-error.jpg)

*빨간 줄만 보지 말고, 그 위아래 몇 줄을 함께 읽어야 원인이 보입니다.*

## 7. 실시간으로 로그 확인하기

```bash
sudo journalctl -f
```

새 로그가 발생할 때마다 화면 아래쪽에 계속 추가됩니다. 이 기능은 이전에 배운 `tail -f 파일명`과 비슷합니다.

```bash
sudo journalctl -u ssh -f
sudo journalctl -u smbd -f
```

실시간 확인을 종료할 때는 `Ctrl + C`를 누릅니다.

## 8. 오늘 발생한 로그만 확인하기

```bash
sudo journalctl --since today
sudo journalctl --since yesterday
sudo journalctl --since "1 hour ago"
sudo journalctl --since "2026-07-27 19:00:00"
```

시작과 종료 시간을 함께 지정할 수도 있습니다.

```bash
sudo journalctl \
  --since "2026-07-27 19:00:00" \
  --until "2026-07-27 20:00:00"
```

특정 서비스에 시간 조건을 추가할 수도 있습니다.

```bash
sudo journalctl -u ssh --since today
sudo journalctl -u smbd --since "30 minutes ago"
```

> 문제가 발생한 시간을 알고 있다면 로그 전체를 읽지 말고 그 시간 주변부터 확인하세요. 이것만으로도 원인을 찾는 시간이 크게 줄어듭니다.

## 9. 현재 부팅 이후의 로그만 확인하기

라즈베리파이를 여러 번 재부팅했다면 이전 부팅 기록과 현재 기록이 섞일 수 있습니다.

```bash
sudo journalctl -b        # 현재 부팅
sudo journalctl -b -u ssh # 현재 부팅의 SSH 로그
sudo journalctl -b -1     # 이전 부팅
sudo journalctl -b -2     # 두 번 전 부팅
```

저장된 부팅 기록 목록은 다음 명령으로 확인합니다.

```bash
sudo journalctl --list-boots
```

```text
-2 5eaf... Sat 2026-07-25 09:12:18 KST
-1 3bc1... Sun 2026-07-26 14:30:42 KST
 0 9ad7... Mon 2026-07-27 19:05:13 KST
```

여기서 `0`은 현재 부팅, `-1`은 이전 부팅을 의미합니다.

### 이전 부팅 로그가 중요한 이유

시스템이 갑자기 멈추거나 재부팅됐다면 현재 부팅 로그에는 사고 이전 상황이 남아 있지 않을 수 있습니다.

```bash
sudo journalctl -b -1 -e
```

> 현재 부팅 로그는 사고 현장이고, 이전 부팅의 마지막 로그는 사고 직전 블랙박스입니다.

## 10. 오류 메시지만 골라 보기

```bash
sudo journalctl -p err
sudo journalctl -b -p err
sudo journalctl -b -p warning
```

| 등급 | 의미 |
|---|---|
| `emerg` | 시스템 사용이 어려운 긴급 상태 |
| `alert` | 즉시 조치가 필요한 상태 |
| `crit` | 치명적인 오류 |
| `err` | 일반적인 오류 |
| `warning` | 경고 |
| `notice` | 확인할 필요가 있는 알림 |
| `info` | 일반 정보 |
| `debug` | 디버깅 정보 |

처음 점검할 때는 `sudo journalctl -b -p err`가 유용합니다. 다만 오류가 표시됐다고 해서 모두 현재 문제의 직접적인 원인은 아닙니다. 부팅 과정에서 일시적으로 발생했다가 정상 복구된 기록도 있을 수 있습니다. 오류 한 줄만 보고 바로 설정을 변경하기보다는 발생 시간과 앞뒤 로그를 함께 확인해야 합니다.

## 11. 특정 단어가 포함된 로그 찾기

```bash
sudo journalctl -u ssh | grep -i failed
sudo journalctl -b | grep -i error
sudo journalctl -b | grep -i denied
```

`-i`는 대소문자를 구분하지 않고 검색합니다. 하지만 오류가 반드시 `error`라는 단어를 포함하는 것은 아닙니다. 따라서 우선 `-p err`로 오류 등급을 확인하고, 필요한 경우 `grep`으로 특정 단어를 찾는 것이 좋습니다.

## 12. 페이지 화면 없이 바로 출력하기

`journalctl`은 로그가 많으면 페이지 화면으로 보여줍니다. 파이프나 다른 명령어와 함께 사용할 때는 `--no-pager`가 편리합니다.

```bash
sudo journalctl -u ssh --no-pager
sudo journalctl -u ssh -n 20 --no-pager
sudo journalctl -u ssh -n 20 -o short-iso
```

복사하거나 블로그 실습 결과를 정리할 때 유용합니다.

## 13. 로그가 저장 공간을 얼마나 사용하는지 확인하기

```bash
sudo journalctl --disk-usage
```

```bash
Archived and active journals take up 96.0M in the file system.
```

라즈베리파이는 SD카드 용량이 제한적이므로 로그가 지나치게 커지지 않았는지 가끔 확인하면 좋습니다.

```bash
sudo journalctl --vacuum-time=7d     # 최근 7일만 남기기
sudo journalctl --vacuum-size=100M   # 최대 100MB로 정리
```

> ⚠️ `--vacuum-*`는 오래된 로그를 **실제로 삭제**합니다. 문제를 분석하고 있거나 보관해야 할 기록이 있다면 먼저 필요한 로그를 확인한 뒤 실행해야 합니다. 초보 실습에서는 용량 확인까지만 해도 충분합니다.

## 14. 로그를 파일로 저장하기

```bash
sudo journalctl -b -p err --no-pager > boot_errors.txt
sudo journalctl -u ssh -n 100 --no-pager > ssh_log.txt
```

> ⚠️ 로그에는 사용자 이름, IP 주소, 파일 경로 등 공개하기 곤란한 정보가 포함될 수 있습니다. 블로그나 게시판에 올리기 전에는 개인정보와 네트워크 정보를 확인해야 합니다.

## 15. 오늘 배운 명령어 정리

![journalctl 명령어 정리](/assets/images/linux-series/18-04-summary.jpg)

| 명령어 | 기능 |
|---|---|
| `sudo journalctl` | 전체 로그 확인 |
| `sudo journalctl -r` | 최근 로그부터 역순으로 확인 |
| `sudo journalctl -n 20` | 최근 20줄 확인 |
| `sudo journalctl -u ssh` | SSH 서비스 로그 확인 |
| `sudo journalctl -xeu ssh` | SSH의 최근 상세 오류 확인 |
| `sudo journalctl -f` | 전체 로그 실시간 감시 |
| `sudo journalctl -u ssh -f` | SSH 로그 실시간 감시 |
| `sudo journalctl --since today` | 오늘 로그 확인 |
| `sudo journalctl -b` | 현재 부팅 로그 확인 |
| `sudo journalctl -b -1` | 이전 부팅 로그 확인 |
| `sudo journalctl -b -p err` | 현재 부팅의 오류 확인 |
| `sudo journalctl --disk-usage` | 로그 사용 용량 확인 |

## 마무리

지난 글에서 배운 `systemctl`은 서비스가 현재 실행 중인지 알려주었습니다. 하지만 서비스가 실패한 이유까지 자세히 알고 싶다면 `journalctl`이 필요합니다.

> `systemctl`로 이상을 발견하고, `journalctl`로 사건을 추적합니다.

리눅스에서 오류 메시지는 단순히 실패를 알리는 문장이 아닙니다. 발생한 시간과 서비스 이름, 앞뒤 기록을 차근차근 따라가면 문제의 원인에 가까워질 수 있습니다. 처음부터 전체 로그를 모두 읽으려고 하지 마세요.

```bash
systemctl status <서비스명>
sudo journalctl -xeu <서비스명>
```

이 두 명령어부터 기억하면 됩니다.

---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **18편 · journalctl** · [← 17편 systemctl](/linux/linux-17-systemctl-service/) · [시리즈 전체 보기](/categories/#linux) · [19편 cron·crontab →](/linux/linux-19-cron-crontab/)
