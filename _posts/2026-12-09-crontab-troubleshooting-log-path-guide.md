---
layout: single
title: "crontab 실행 안됨: 로그 확인법"
excerpt: "crontab 실행이 안 될 때 원인을 찾는 순서를 정리했습니다. cron 로그 확인, PATH 함정, 출력 리다이렉션, flock 중복 방지 명령을 담았습니다."
classes: wide
toc: true
date: 2026-12-09 20:11:00 +0900
categories: [Linux]
tags: [리눅스, 리눅스 명령어, 트러블슈팅]
---

> **한눈에 보기**
> 1. 실행 여부는 `grep CRON /var/log/syslog` 또는 `journalctl -u cron`의 `CMD (...)` 줄로 확인합니다. 기록이 없으면 시간 표현과 등록된 사용자를 봅니다.
> 2. 걸리는 절반은 환경 차이입니다. cron의 `PATH`는 `/usr/bin:/bin`, 셸은 `/bin/sh`, 작업 디렉터리는 `$HOME`입니다.
> 3. 그래도 모르겠으면 cron과 같은 환경에서 직접 실행해 오류를 눈으로 봅니다: `env -i HOME=$HOME PATH=/usr/bin:/bin /bin/sh -c '/home/user/bin/job.sh'`

```text
분  시  일  월  요일   명령
 *   *   *   *   *     /home/user/bin/job.sh >> /home/user/logs/job.log 2>&1
 │   │   │   │   └── 0~7 (0 또는 7 = 일요일)
 │   │   │   └────── 1~12
 │   │   └────────── 1~31
 │   └────────────── 0~23
 └────────────────── 0~59
```

안녕하세요! 오늘은 서버를 쓰다 보면 한 번은 꼭 만나게 되는 **crontab이 조용히 실패하는 문제**를 다뤄 보겠습니다.

cron은 참 얌전한 도구입니다. 잘 돌면 아무 말도 하지 않고, **못 돌아도 아무 말도 하지 않습니다.** 터미널 앞에 앉아 있으면 "왜 안 돼?"를 외치게 되지만, 사실 cron은 나름대로 열심히 일하고 있을 때가 많습니다. 명령을 실행했는데 환경이 달라서 실패했거나, 실행은 했는데 출력이 어딘가로 사라진 것뿐입니다.

이 글은 **실행 기록 확인 → 환경 재현 → 문법·권한 점검 → 중복 실행 방지** 순서로, "안 될 때 어디부터 보면 되는지"를 정리했습니다. 본문의 명령과 스크립트는 실제로 실행해 확인했고, 오류 메시지도 실제 출력을 그대로 옮겼습니다.

---

## 🧭 1. cron은 왜 조용한가

cron은 명령을 실행하면서 나온 출력(표준 출력·표준 오류)을 **메일로 보내려고** 합니다. 그런데 요즘 서버에는 메일 서버(MTA)가 없는 경우가 대부분이라, 출력은 보내지 못하고 로그 한 줄만 남깁니다.

```text
(CRON) info (No MTA installed, discarding output)
```

이 문장은 "메일 서버가 없어서 출력을 버렸다"는 뜻입니다. **오류가 아니고, 정상 동작입니다.** 문제는 그다음입니다. 버려진 출력 속에 우리가 찾던 오류 메시지가 같이 들어 있다는 것이죠.

그래서 순서가 중요합니다.

1. **실행 기록이 있는가** — cron이 그 시각에 작업을 시작했는가
2. **환경이 같은가** — 실행은 했는데 명령이 실패했는가
3. **문법·권한·경로가 맞는가** — 아예 등록이 안 됐거나 실행 자체가 막혔는가

---

## 🔍 2. 3분 점검: 실행 기록부터

### cron 서비스가 살아 있는지

```bash
systemctl status cron     # Ubuntu, Debian 계열
systemctl status crond    # RHEL, Fedora, CentOS 계열
```

`Active: active (running)`이면 정상입니다. 멈춰 있으면 시작하고 부팅 시 자동 실행을 걸어 둡니다.

```bash
sudo systemctl enable --now cron
```

### 실행 기록 찾기

```bash
# Ubuntu, Debian 계열
grep CRON /var/log/syslog | tail -20

# systemd 저널
journalctl -u cron --since "30 min ago"

# RHEL, Fedora 계열
sudo grep CRON /var/log/cron | tail -20
```

정상적으로 실행된 작업은 이런 줄로 남습니다.

```text
Dec  9 03:00:01 raspberrypi CRON[1842]: (pi) CMD (/home/pi/bin/backup.sh >> /home/pi/logs/backup.log 2>&1)
```

읽는 법은 간단합니다. `(pi)`가 **어느 사용자의 crontab인지**, `CMD (...)`가 **실제로 실행한 명령**입니다.

| 로그에 보이는 것 | 해석 | 다음에 볼 곳 |
|---|---|---|
| `CMD (...)` 줄이 없음 | 그 시각에 작업을 시작하지 않음 | 시간 표현, 사용자 crontab, 서비스 상태 |
| `CMD (...)` 줄은 있음 | 실행은 했음. 결과가 없거나 실패 | 명령 환경, 경로, 권한 (3~6절) |
| `No MTA installed` | 출력을 메일로 못 보내 버림 | 출력 리다이렉션 (5절) |
| `Syntax error, this crontab file will be ignored` | 파일 문법 오류로 **전체 작업 무시** | 6절 문법 오류 |

> 💡 Debian/Ubuntu의 cron은 기본적으로 **작업 시작 시점**만 기록합니다. `cron -L 15`처럼 로그 레벨을 올리면 종료·실패까지 남길 수 있지만, 대개는 위 로그와 함께 출력 리다이렉션을 걸어 두는 편이 확인하기 쉽습니다.

---

## 📅 3. 시간 표현은 다섯 칸

cron은 매분 깨어나 crontab을 훑고, 지금 시각과 맞는 줄을 실행합니다. 시간은 다섯 칸입니다.

| 칸 | 의미 | 값 |
|---|---|---|
| 1 | 분 | 0~59 |
| 2 | 시 | 0~23 |
| 3 | 일 | 1~31 |
| 4 | 월 | 1~12 (jan~dec) |
| 5 | 요일 | 0~7 (0 또는 7이 일요일, sun~sat) |

각 칸에는 `*`(전부), `1-5`(범위), `1,15`(목록), `*/10`(간격)을 쓸 수 있습니다. 월·요일은 세 글자 이름도 됩니다(`sun`, `jan`). 단, 이름에는 **목록이나 범위를 쓸 수 없습니다**(`mon-fri`는 구현에 따라 거부됩니다. `1-5`를 쓰세요).

자주 쓰는 표현과 실제 다음 실행 시각입니다(2026-12-09 20:10 기준으로 계산해 확인).

| 표현 | 뜻 | 다음 실행 |
|---|---|---|
| `*/10 * * * *` | 10분마다 | 20:20, 20:30, 20:40 |
| `0 3 * * *` | 매일 03:00 | 12-10 03:00 |
| `30 9 * * 1-5` | 평일 09:30 | 12-10 09:30 |
| `0 4 * * 0` | 일요일 04:00 | 12-13 04:00 |
| `0 0 1 * *` | 매월 1일 00:00 | 01-01 00:00 |
| `5 4 * * sun` | 일요일 04:05 | 12-13 04:05 |
| `0 6,18 * * *` | 매일 06:00, 18:00 | 12-10 06:00 |

`@daily`, `@hourly`, `@weekly`, `@monthly`, `@reboot` 같은 축약형도 있습니다. 다만 배포판의 cron 구현에 따라 문서 표기가 다르니, 낯선 서버라면 `man 5 crontab`으로 한 번 확인하는 편이 안전합니다.

### 함정: 일과 요일을 둘 다 쓰면 OR

`man 5 crontab`에 명확히 적혀 있는 내용입니다. **일(day of month)과 요일(day of week)을 둘 다 제한하면, 둘 중 하나만 맞아도 실행됩니다.**

```text
30 4 1,15 * 5    # 매월 1일, 15일 + 그리고 매주 금요일
```

"1일과 15일이면서 금요일일 때"가 아니라, **1일·15일·매주 금요일 전부**입니다. 매월 1일이면서 금요일인 날만 실행하려면 `cron`만으로는 안 되고, 스크립트 안에서 날짜를 확인해야 합니다.

---

## ⚙️ 4. cron의 실행 환경: 여기서 절반이 갈린다

cron은 내 로그인 셸을 빌려 쓰지 않습니다. `man 5 crontab` 기준으로 자동 설정되는 값은 이 정도뿐입니다.

| 항목 | 값 |
|---|---|
| `SHELL` | `/bin/sh` |
| `PATH` | `/usr/bin:/bin` |
| `HOME` | `/etc/passwd`에 적힌 홈 디렉터리 |
| `LOGNAME` | crontab 소유자 (변경 불가) |
| 작업 디렉터리 | `$HOME` |

여기서 `.bashrc`, `.profile`은 읽지 않습니다. 그래서 터미널에서 잘 되던 명령이 cron에서는 안 되는 일이 생깁니다. 실제로 재현해 보겠습니다.

```bash
# cron과 같은 최소 환경에서 python3를 찾아보기
env -i HOME=$HOME PATH=/usr/bin:/bin /bin/sh -c 'command -v python3 || echo "python3: not found"'
```

```text
python3: not found
```

이 환경에서 `python3`의 실제 위치는 `/usr/local/bin/python3`였습니다. cron의 `PATH`에 `/usr/local/bin`이 없으니, crontab에 `python3 job.py`라고 적으면 **`python3: not found`로 실패**합니다. 터미널에서는 멀쩡히 돌던 명령입니다.

같은 이유로 상대 경로도 위험합니다.

```bash
# $HOME에서 ./crondemo/job.sh를 실행 (파일은 다른 곳에 있음)
env -i HOME=$HOME PATH=/usr/bin:/bin /bin/sh -c 'cd "$HOME" && ./crondemo/job.sh'
```

```text
/bin/sh: 1: ./crondemo/job.sh: not found
```

### 해결 1: crontab 위에 환경을 적는다

crontab은 **위에서 아래로** 읽히므로, 환경 설정은 사용할 명령보다 위에 있어야 합니다.

```text
SHELL=/bin/bash
PATH=/usr/local/bin:/usr/bin:/bin
MAILTO=""
```

- `SHELL=/bin/bash` — `[[ ]]`, `source` 같은 bash 문법을 스크립트에서 쓸 때 필요합니다.
- `PATH` — `command -v python3`, `command -v node`로 실제 위치를 확인하고, 그 디렉터리를 앞에 넣습니다.
- `MAILTO=""` — 출력 메일을 끕니다. MTA가 없는 서버에서 로그 소음을 줄이는 용도입니다.

주의할 점이 하나 있습니다. **환경 설정 값 안의 변수 참조는 확장되지 않습니다.** `PATH=$HOME/bin:$PATH` 같은 줄은 기대대로 동작하지 않으니, 값을 직접 적으세요.

### 해결 2: 절대 경로로 적는다

```text
# 이렇게 쓰면 실패할 수 있습니다
0 3 * * * python3 backup.py

# 이렇게
0 3 * * * /usr/local/bin/python3 /home/user/bin/backup.py
```

가상환경을 쓴다면 그 안의 실행 파일을 그대로 적습니다.

```text
*/10 * * * * /home/user/app/.venv/bin/python /home/user/app/job.py >> /home/user/logs/job.log 2>&1
```

### 해결 3: cron의 환경을 직접 들여다본다

지금 cron이 어떤 환경을 보는지 확인하고 싶다면, 1분짜리 작업으로 덤프를 떠 봅니다.

```text
* * * * * env > /tmp/cron_env.txt 2>&1
```

1~2분 뒤 파일을 열어 보세요. `PATH`, `HOME`, `SHELL`, `LANG`이 어떻게 들어오는지 한눈에 보입니다. 확인이 끝나면 그 줄은 지웁니다.

```bash
cat /tmp/cron_env.txt
```

필요한 변수(예: `TZ`, `LANG`)가 없다면 crontab 위에 직접 추가하면 됩니다. 시간대가 어긋나 보일 때는 시스템 쪽도 함께 확인합니다.

```bash
timedatectl
date
```

> 💡 cron은 로그인 셸의 환경변수를 물려받지 않습니다. 로그에 찍힌 시각이 UTC로 보인다면 crontab에 `TZ=Asia/Seoul`을 추가하거나, `timedatectl set-timezone Asia/Seoul`로 시스템 시간대를 맞춰 두세요.

---

## 📝 5. 출력을 남기는 방법

cron이 뱉은 출력은 기본적으로 메일로 향합니다. `MAILTO=""`이거나 MTA가 없으면 사라집니다. **로그를 남기려면 직접 리다이렉션을 걸어야 합니다.**

| 표기 | 의미 |
|---|---|
| `> /path/file` | 매번 새로 씀(이전 내용 사라짐) |
| `>> /path/file` | 뒤에 추가 |
| `2>&1` | 표준 오류를 표준 출력이 가는 곳으로 합침 |
| `>/dev/null 2>&1` | 출력을 모두 버림 |

### 순서가 중요합니다

`> 파일 2>&1`과 `2>&1 > 파일`은 결과가 다릅니다. 셸은 리다이렉션을 **왼쪽에서 오른쪽으로** 처리하기 때문입니다.

```bash
# 표준 출력을 파일로 보낸 뒤, 표준 오류도 그 파일로
ls /nope > out.log 2>&1      # out.log에 오류 메시지가 남음

# 표준 오류를 지금의 표준 출력(터미널)으로 보낸 뒤, 표준 출력만 파일로
ls /nope 2>&1 > out.log      # 오류는 터미널, out.log는 비어 있음
```

실제로 실행해 보면 두 번째 경우 `out.log`가 비어 있고 오류가 화면에 출력됩니다. cron에서는 그 오류가 메일로 가거나 버려지니, **반드시 `>> 파일 2>&1` 순서**로 적으세요.

### 로그가 커질 때

매분 도는 작업에 `>>`를 걸면 로그가 무한히 자랍니다. 오래된 파일을 정리하는 줄을 하나 같이 두면 편합니다.

```bash
find /home/user/logs -name '*.log' -mtime +14 -delete
```

14일이 지난 `.log` 파일을 지웁니다. 운영 서버라면 `logrotate`를 쓰는 편이 더 정석입니다.

```text
/var/log/backup.log {
    weekly
    rotate 4
    compress
    missingok
    notifempty
}
```

---

## 🚨 6. 실행 안 될 때 흔한 실수 7가지

### ① 상대 경로

작업 디렉터리가 `$HOME`이라, `./backup.sh`나 `data/input.csv` 같은 경로는 엉뚱한 곳을 가리킵니다. crontab에는 절대 경로를 적고, 스크립트 안에서도 기준 디렉터리를 직접 잡아 주세요.

```bash
cd "$(dirname "$0")" || exit 1
```

### ② PATH에 없는 명령

4절에서 본 그대로입니다. `command -v`로 위치를 확인하고 절대 경로로 적거나, crontab 위에 `PATH`를 추가합니다. `docker`, `node`, `aws`처럼 `/usr/local/bin`에 설치되는 도구에서 자주 걸립니다.

### ③ 실행 권한과 셔뱅

```text
/bin/sh: 1: /home/user/bin/job.sh: Permission denied
```

이 메시지가 보이면 권한이나 실행 형식 문제입니다.

```bash
chmod +x /home/user/bin/job.sh
head -1 /home/user/bin/job.sh    # #!/bin/bash 인지 확인
```

cron은 `SHELL=/bin/sh`로 실행하므로, 스크립트 첫 줄의 셔뱅(#!/bin/bash)이 bash 문법을 지켜 줍니다.

### ④ 퍼센트 기호 `%`

`man 5 crontab`에 적힌 규칙입니다. **crontab 명령 부분의 `%`는 이스케이프하지 않으면 줄바꿈으로 바뀌고, 첫 `%` 뒤는 표준 입력으로 넘어갑니다.** 그래서 아래 줄은 의도대로 동작하지 않습니다.

```text
0 3 * * * date +%F >> /home/user/logs/date.log
```

실제로는 `date +`까지만 실행되고, `%F >> ...`는 표준 입력이 됩니다. `date +`만 실행하면 빈 줄이 출력되므로, 로그에는 빈 줄만 쌓입니다. 해결은 두 가지입니다.

```text
# 방법 1: %를 이스케이프
0 3 * * * date +\%F >> /home/user/logs/date.log

# 방법 2: 스크립트 안에서 처리 (권장)
0 3 * * * /home/user/bin/daily.sh
```

### ⑤ 문법 오류

crontab은 저장할 때 문법을 검사합니다. 틀린 줄이 있으면 저장이 거부되고 이전 crontab이 그대로 남습니다.

```text
crontab: installing new crontab
"/tmp/crontab.gLfS38/crontab":10: bad minute
errors in crontab file, can't install.
Do you want to retry the same edit? (y/n)
```

`bad minute`, `bad hour`, `bad day-of-week`는 **필드 개수나 범위**가 틀렸다는 뜻입니다. 빠진 칸이 있으면 뒤 칸이 한 칸씩 밀려서 엉뚱한 필드 이름이 오류로 나오기도 합니다.

- 분 0~59, 시 0~23, 일 1~31, 월 1~12, 요일 0~7
- `*/0`처럼 0 간격은 거부됩니다
- 이미 저장된 파일에 문제가 있으면 cron이 `Syntax error, this crontab file will be ignored`를 남기고 **그 파일의 작업을 전부 무시**합니다

### ⑥ 마지막 줄에 개행이 없음

crontab 파일은 **마지막 줄이 개행으로 끝나야** 합니다. 편집기에서 마지막 줄을 붙여 넣다가 개행이 빠지면 `premature EOF` 같은 오류가 납니다. `crontab -e`로 편집하면 대개 안전하지만, 파일을 직접 만들어 `crontab 파일명`으로 설치할 때 자주 걸립니다.

### ⑦ 사용자 crontab과 시스템 crontab을 헷갈림

| 위치 | 형식 | 실행 사용자 | 편집 |
|---|---|---|---|
| `crontab -e` | 5칸 + 명령 | crontab 소유자 | `crontab -e` |
| `sudo crontab -e` | 5칸 + 명령 | root | `sudo crontab -e` |
| `/etc/cron.d/이름` | 5칸 + **사용자** + 명령 | 6번째 칸의 사용자 | 파일 직접 편집 |
| `/etc/crontab` | 5칸 + **사용자** + 명령 | 6번째 칸의 사용자 | 파일 직접 편집 |

`sudo crontab -e`는 **root의 crontab**이며 내 사용자 crontab과 완전히 별개입니다. root로 등록해 놓고 일반 사용자로 `crontab -l`을 하면 아무것도 안 보입니다.

`/etc/cron.d/` 파일은 다음 조건을 지켜야 합니다.

- root 소유
- 그룹·기타 사용자 쓰기 권한 없음
- 6번째 칸에 실행할 사용자 이름

```text
# /etc/cron.d/backup
SHELL=/bin/bash
PATH=/usr/local/bin:/usr/bin:/bin

30 2 * * * root /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

---

## 🔒 7. 중복 실행 방지: flock

5분마다 도는 작업이 10분 걸리면, 다음 작업이 앞 작업을 밟고 시작합니다. 파일이 깨지거나 부하가 몰리는 흔한 원인입니다. 이때 `flock`으로 잠금을 걸면 **이미 돌고 있으면 새 작업은 조용히 건너뜁니다.**

```text
*/5 * * * * flock -n -E 0 /home/user/run/job.lock /home/user/bin/job.sh >> /home/user/logs/job.log 2>&1
```

- `-n` — 잠금을 못 잡으면 기다리지 않고 바로 종료
- `-E 0` — 잠금 충돌 시 종료 코드를 0으로 (실패 메일·오류 로그 방지)
- **옵션은 잠금 파일보다 앞에** 와야 합니다

마지막 항목은 실제로 확인한 내용입니다. `flock -n 파일 -E 0 명령`처럼 쓰면 `flock: failed to execute -E: No such file or directory`가 납니다. 옵션은 잠금 파일 앞에 두세요.

동작도 확인했습니다. 잠금이 잡혀 있을 때 일반 `flock -n`은 **종료 코드 1**, `-E 0`을 붙이면 **종료 코드 0**으로 끝나고 명령은 실행되지 않습니다.

---

## 🛠️ 8. 실전 예제: 매일 3시 백업

지금까지의 내용을 한 파일에 모아 보겠습니다. 스크립트는 실행 테스트를 마친 것입니다.

```bash
#!/bin/bash
set -euo pipefail

SRC="$HOME/data"
DEST="$HOME/backup"
STAMP=$(date +%Y%m%d-%H%M)

mkdir -p "$DEST"
tar -czf "$DEST/data-$STAMP.tar.gz" -C "$SRC" .
find "$DEST" -name 'data-*.tar.gz' -mtime +14 -delete

echo "[$(date '+%F %T')] backup ok: data-$STAMP.tar.gz"
```

`set -euo pipefail`를 넣은 이유는, 중간 명령이 실패했을 때 조용히 넘어가지 않고 그 자리에서 멈추게 하기 위해서입니다. 실패는 로그에 남고, 다음 실행 때 원인을 찾을 수 있습니다.

crontab은 이렇게 됩니다.

```text
SHELL=/bin/bash
PATH=/usr/local/bin:/usr/bin:/bin
MAILTO=""

# 매일 03:00 백업
0 3 * * * /home/user/bin/backup.sh >> /home/user/logs/backup.log 2>&1

# 5분마다 상태 점검 (겹치면 건너뜀)
*/5 * * * * flock -n -E 0 /home/user/run/health.lock /home/user/bin/health.sh >> /home/user/logs/health.log 2>&1
```

스크립트를 cron과 같은 환경에서 먼저 실행해 보세요. 여기서 통과하면 cron에서도 대부분 통과합니다.

```bash
env -i HOME=/home/user PATH=/usr/bin:/bin SHELL=/bin/sh /bin/sh -c '/home/user/bin/backup.sh'
```

실행 결과는 로그 한 줄로 남습니다.

```text
[2026-12-10 03:00:02] backup ok: data-20261210-0300.tar.gz
```

### 1분짜리 테스트

등록이 제대로 됐는지 확인하는 가장 빠른 방법입니다.

```text
* * * * * date >> /home/user/logs/cron-test.log 2>&1
```

1~2분 뒤 파일을 열어 보고, 확인이 끝나면 그 줄을 지웁니다.

```bash
cat /home/user/logs/cron-test.log
```

### 편집 전 백업

`crontab -r`은 확인 없이 전부 지웁니다. 편집 전에 한 번 떠 두면 마음이 편합니다.

```bash
crontab -l > ~/crontab-$(date +%F).bak
```

---

## ⏱️ 9. cron과 systemd timer, 무엇을 쓸까

| 항목 | cron | systemd timer |
|---|---|---|
| 설정 | crontab 한 줄 | `.service` + `.timer` 두 파일 |
| 로그 | syslog, journal | `journalctl -u 이름` |
| 놓친 실행 보충 | 없음 | `Persistent=true` |
| 초 단위 실행 | 불가 (분 단위) | 가능 |
| 실행 환경 | 최소 환경 | 유닛에서 직접 지정 |
| 의존성 관리 | 없음 | `After=`, `Requires=` |

정리하면 이렇습니다.

- **간단한 반복 작업, 기존 서버, 라즈베리파이** → cron
- **정확한 시각 보장, 부팅 후 놓친 실행 보충, 서비스 의존성** → systemd timer

systemd 유닛 작성법은 [파이썬·웹 서버를 systemd 서비스로 등록하기](/linux/linux-systemd-service/)에, 로그 확인은 [journalctl 사용법](/linux/linux-18-journalctl-logs/)에 정리해 두었습니다. cron의 기본 문법부터 다시 보고 싶다면 [cron·crontab 입문](/linux/linux-19-cron-crontab/)을 먼저 읽으시면 됩니다.

---

## ✅ 마무리: 체크리스트

실행이 안 될 때 위에서부터 하나씩 확인해 보세요.

- [ ] `systemctl status cron` — 서비스가 실행 중인가
- [ ] `crontab -l` — **내 사용자**의 crontab에 등록돼 있는가 (`sudo crontab -l`과 다름)
- [ ] `grep CRON /var/log/syslog` — 그 시각에 `CMD (...)` 줄이 있는가
- [ ] `env -i HOME=$HOME PATH=/usr/bin:/bin /bin/sh -c '명령'` — 같은 환경에서 직접 실행되는가
- [ ] 절대 경로인가, `PATH`에 실행 파일이 있는가
- [ ] 실행 권한과 셔뱅이 있는가
- [ ] `%`를 이스케이프했는가
- [ ] `>> 파일 2>&1` 순서로 출력을 남겼는가
- [ ] 겹쳐 도는 작업은 `flock`으로 막았는가

cron 문제는 대개 **"실행이 안 됐다"가 아니라 "실행은 됐는데 내가 기대한 환경이 아니었다"**입니다. 로그에서 `CMD` 줄을 찾고, 같은 환경에서 직접 실행해 오류를 눈으로 보는 것, 이 두 가지면 대부분의 원인이 드러납니다.

읽어 주셔서 감사합니다!
