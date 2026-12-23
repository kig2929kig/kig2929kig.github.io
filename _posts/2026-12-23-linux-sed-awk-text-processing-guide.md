---
layout: single
title: "리눅스 sed와 awk 기초 예제"
excerpt: "리눅스 sed 치환·삭제와 awk 열 추출·합계·로그 집계를 실전 예제와 자주 겪는 오류 대처법까지 정리했습니다."
classes: wide
toc: true
date: 2026-12-23 09:14:41 +0900
categories: [Linux]
tags: [리눅스, 리눅스 명령어, 트러블슈팅]
---

> **한눈에 보기**
> 1. 문자열 바꾸기는 `sed 's/old/new/g' 파일`, 파일을 직접 고치려면 `sed -i 's/old/new/g' 파일`을 씁니다. macOS에서는 `sed -i '' 's/old/new/g' 파일`이고, 양쪽에서 같이 쓰려면 `sed -i.bak 's/old/new/g' 파일`처럼 백업 접미사를 붙입니다.
> 2. CSV에서 열을 꺼내 계산할 때는 `awk -F, 'NR > 1 {print $1, $4 * $5}' sales.csv`, 합계는 `awk -F, 'NR > 1 {s += $4 * $5} END {print s}' sales.csv`입니다.
> 3. 로그 집계는 `awk '{cnt[$9]++} END {for (k in cnt) print k, cnt[k]}' access.log | sort -k1,1n`처럼 연관 배열에 세고 `sort`로 정렬합니다.
> 4. `grep`은 찾기만, `sed`는 줄 안의 글자를 바꾸고 지우기, `awk`는 칸(필드)을 골라 계산·집계할 때 씁니다.

```text
텍스트 처리 도구 선택 기준

  한 줄 안에서 문자열이 있는지 찾기만 한다      →  grep
  한 줄 안의 문자열을 바꾸거나 지우고 뽑는다    →  sed
  칸(필드)을 골라 계산하고 그룹별로 집계한다    →  awk
```

안녕하세요! 오늘은 리눅스에서 로그와 CSV를 다룰 때마다 등장하는 두 도구, **`sed`(스트림 편집기)와 `awk`(필드 처리 언어)** 를 기본 예제부터 로그 요약 파이프라인까지 정리해 보겠습니다.

`grep`으로 원하는 줄을 찾는 데까지는 왔는데, 그다음에 막히는 순간이 있습니다. "IP 주소만 뽑아서 몇 번씩 접속했는지 세고 싶다", "CSV의 가격과 수량을 곱해서 카테고리별 합계를 내고 싶다", "설정 파일에서 주석을 지우고 포트 번호만 바꾸고 싶다" 같은 작업입니다. `sed`와 `awk`는 딱 이럴 때 쓰라고 만든 도구입니다.

줄 찾기는 [grep 사용법](/linux/linux-09-grep/)과 [파이프 사용법](/linux/linux-10-pipe-grep/) 글에서 다뤘으니, 이 글은 그다음 단계인 **치환·삭제(sed)와 열 추출·계산·집계(awk)** 에 집중합니다.

글에 나오는 모든 명령과 출력은 GNU sed 4.9, mawk 1.3.4가 설치된 리눅스 환경에서 실제로 실행한 결과를 그대로 옮겼습니다. 예제 데이터는 가상의 접속 로그와 매출 CSV입니다.

## 이 글의 실습 환경

- GNU sed 4.9, awk 1.3.4(mawk, Debian 기본), GNU coreutils 9.7(sort·uniq·cat), GNU bash 5.2.37
- 로케일 `C.UTF-8`, 시간대 `Asia/Seoul`

```bash
sed --version | head -1
awk -W version 2>&1 | head -2
sort --version | head -1
```

```text
sed (GNU sed) 4.9
mawk 1.3.4 20250131
Copyright 2008-2024,2025, Thomas E. Dickey
sort (GNU coreutils) 9.7
```

리눅스에서 `awk` 명령은 배포판에 따라 구현이 다릅니다. Debian·Ubuntu 계열은 `mawk`, Fedora·RHEL 계열은 `gawk`이 기본이고, macOS는 BSD awk입니다(위의 `awk -W version`은 mawk 기준이고, gawk에서는 `awk --version`으로 확인합니다). 이 글의 예제는 gawk 전용 기능(`gensub`, `asort`, `length(배열)`, `--csv` 등)을 쓰지 않고 표준 awk 문법만 사용해 mawk·gawk·BSD awk에서 모두 쓸 수 있습니다. 다만 이 글의 출력은 위 버전(mawk 1.3.4)에서 실행한 것이고, 구현에 따라 달라질 수 있는 부분(한글 `printf` 폭 등)은 해당 위치에서 따로 짚었습니다.

macOS의 BSD sed·awk는 이 실습 환경에 없어 직접 실행하지 못했고, 6장에서 BSD 문서 기준의 차이만 정리했습니다.

## 1장. grep·sed·awk는 각각 언제 쓸까

세 도구는 경쟁 관계가 아니라 파이프(`|`)로 이어 쓰는 역할 분담 관계입니다.

| 도구 | 하는 일 | 잘하는 것 | 못하는 것 | 대표 명령 |
|---|---|---|---|---|
| `grep` | 조건에 맞는 **줄** 찾기 | 빠른 검색, 재귀 검색 | 줄 안의 일부만 바꾸기, 계산 | `grep -n error app.log` |
| `sed` | 줄을 읽어 **편집** | 치환·삭제·삽입, 파일 직접 수정 | 필드 계산, 합계·집계 | `sed 's/old/new/g' file` |
| `awk` | **필드(열)** 단위 처리 | 열 추출, 조건 계산, 그룹 집계 | 대화형 편집(파일 저장은 출력 재지정) | `awk -F, '{print $1, $4 * $5}' sales.csv` |

판단 기준은 간단합니다.

- 줄에서 무언가를 **찾기만** 하면 `grep`
- 줄 안의 글자를 **바꾸거나 지우거나 뽑아내면** `sed`
- 칸으로 나눠서 **숫자를 계산하거나 그룹별로 세면** `awk`

실무에서는 셋을 한 줄로 잇습니다. 예를 들어 "4xx·5xx 오류만 골라 경로별로 세기"는 `awk`로 거르고 `sort`·`uniq -c`로 세는 식입니다(5장).

## 2장. 실습 데이터 만들기

이 글에서 사용할 파일 세 개를 현재 디렉터리에 만듭니다. 모두 가상의 데이터이고 IP는 문서용 대역(`203.0.113.x`, `198.51.100.x`)만 썼습니다.

### 2.1 access.log — 웹 서버 접근 로그 14줄

```bash
cat > access.log <<'EOF'
203.0.113.10 - - [22/Dec/2026:09:12:03 +0900] "GET /index.html HTTP/1.1" 200 5120 "https://example.com/" "Mozilla/5.0"
203.0.113.24 - - [22/Dec/2026:09:12:07 +0900] "GET /products/101 HTTP/1.1" 200 8420 "-" "curl/8.5.0"
203.0.113.10 - - [22/Dec/2026:09:12:15 +0900] "POST /api/login HTTP/1.1" 401 128 "-" "Mozilla/5.0"
198.51.100.7 - - [22/Dec/2026:09:13:01 +0900] "GET /index.html HTTP/1.1" 200 5120 "-" "Mozilla/5.0"
203.0.113.24 - - [22/Dec/2026:09:13:22 +0900] "GET /products/102 HTTP/1.1" 404 96 "-" "curl/8.5.0"
198.51.100.7 - - [22/Dec/2026:09:14:00 +0900] "GET /admin HTTP/1.1" 403 64 "-" "Mozilla/5.0"
203.0.113.55 - - [22/Dec/2026:09:14:19 +0900] "POST /api/login HTTP/1.1" 401 128 "-" "Mozilla/5.0"
198.51.100.7 - - [22/Dec/2026:09:14:42 +0900] "GET /api/orders HTTP/1.1" 500 256 "-" "Mozilla/5.0"
203.0.113.10 - - [22/Dec/2026:09:15:05 +0900] "GET /products/102 HTTP/1.1" 200 8420 "-" "Mozilla/5.0"
203.0.113.55 - - [22/Dec/2026:09:15:30 +0900] "GET /admin HTTP/1.1" 403 64 "-" "Mozilla/5.0"
203.0.113.24 - - [22/Dec/2026:09:15:48 +0900] "GET /index.html HTTP/1.1" 200 5120 "-" "curl/8.5.0"
198.51.100.7 - - [22/Dec/2026:09:16:02 +0900] "GET /api/orders HTTP/1.1" 500 256 "-" "Mozilla/5.0"
203.0.113.10 - - [22/Dec/2026:09:16:20 +0900] "GET /api/orders HTTP/1.1" 200 1840 "-" "Mozilla/5.0"
203.0.113.55 - - [22/Dec/2026:09:16:44 +0900] "GET /index.html HTTP/1.1" 200 5120 "-" "Mozilla/5.0"
EOF
wc -l access.log
```

```text
14 access.log
```

한 줄은 이런 구조입니다.

| 필드 | 예시 값 | 의미 |
|---|---|---|
| `$1` | `203.0.113.10` | 클라이언트 IP |
| `$4` | `[22/Dec/2026:09:12:03` | 요청 날짜·시각(`[`가 붙어 있음) |
| `$5` | `+0900]` | 시간대 |
| `$6` | `"GET` | HTTP 메서드(앞에 큰따옴표) |
| `$7` | `/index.html` | 요청 경로 |
| `$8` | `HTTP/1.1"` | 프로토콜(뒤에 큰따옴표) |
| `$9` | `200` | HTTP 상태 코드 |
| `$10` | `5120` | 응답 바이트 수 |
| `$11` | `"https://example.com/"` | Referer |
| `$12` | `"Mozilla/5.0"` | User-Agent |

공백으로 구분되어 있어 `awk`의 기본 필드 구분자(공백)로 `$1`부터 `$12`까지 바로 꺼낼 수 있습니다. 큰따옴표가 필드 값에 붙어 있는 점만 기억하면 됩니다.

### 2.2 sales.csv — 매출 CSV 12건

```bash
cat > sales.csv <<'EOF'
date,category,item,price,qty
2026-12-01,전자,키보드,45000,2
2026-12-01,전자,마우스,18000,3
2026-12-02,생활,수세미,1500,10
2026-12-02,식품,원두,12000,2
2026-12-03,전자,모니터,250000,1
2026-12-03,생활,세제,9000,4
2026-12-04,식품,차,8000,3
2026-12-04,전자,키보드,45000,1
2026-12-05,생활,수세미,1500,20
2026-12-05,식품,원두,12000,5
2026-12-06,전자,마우스,18000,2
2026-12-06,생활,세제,9000,2
EOF
wc -l sales.csv
```

```text
13 sales.csv
```

쉼표로 구분된 일반 CSV입니다. 1행은 헤더이고, `가격 × 수량`으로 행별 금액을 계산할 수 있게 만들었습니다.

### 2.3 config.ini — 설정 파일

```bash
cat > config.ini <<'EOF'
# WEB SERVER CONFIG
[server]
host = 203.0.113.10
port = 8080

# LOG SETTINGS
log_path = /var/log/app/access.log
backup_path = /var/log/app/backup
rotate_files = /var/log/app/access.log /var/log/app/error.log
max_size = 100M

# BACKUP
base_url = http://example.com/api/v1
EOF
wc -l config.ini
```

```text
13 config.ini
```

`sed`의 치환·삭제·주석 처리 예제에 쓸 설정 파일입니다. 주석과 빈 줄이 섞여 있습니다.

## 3장. sed 기초: 찾아서 바꾸고 지우는 스트림 편집기

`sed`는 파일을 한 줄씩 읽어 명령을 적용하고 결과를 출력합니다. 기본 형태는 `sed '명령' 파일`입니다. 원본 파일은 그대로 두고 **결과만 출력**하는 것이 기본 동작이라는 점을 먼저 기억하세요.

### 3.1 기본 치환 — `s/찾을것/바꿀것/`

`config.ini`의 포트 `8080`을 `9090`으로 바꿔 화면에 출력합니다.

```bash
sed 's/8080/9090/' config.ini
```

```text
# WEB SERVER CONFIG
[server]
host = 203.0.113.10
port = 9090

# LOG SETTINGS
log_path = /var/log/app/access.log
backup_path = /var/log/app/backup
rotate_files = /var/log/app/access.log /var/log/app/error.log
max_size = 100M

# BACKUP
base_url = http://example.com/api/v1
```

`port = 8080` 줄만 `port = 9090`으로 바뀌었고 나머지 줄은 그대로입니다. `config.ini` 파일 자체는 아직 바뀌지 않았습니다.

### 3.2 g 플래그 — 한 줄에 여러 번 나오면

`sed 's/찾을것/바꿀것/'`은 줄마다 **첫 번째 일치 한 곳만** 바꿉니다. 같은 줄에 여러 번 나오는 문자열을 모두 바꾸려면 끝에 `g`(global)를 붙입니다.

```bash
echo 'error: error found' | sed 's/error/warn/'
echo 'error: error found' | sed 's/error/warn/g'
sed 's|/var/log/app|/data/logs|' config.ini | sed -n '9p'
sed 's|/var/log/app|/data/logs|g' config.ini | sed -n '9p'
```

```text
warn: error found
warn: warn found
rotate_files = /data/logs/access.log /var/log/app/error.log
rotate_files = /data/logs/access.log /data/logs/error.log
```

첫 두 줄은 `echo`로 만든 문자열 `error: error found`에서 첫 `error`만 바뀐 결과와 전체가 바뀐 결과입니다. 아래 두 줄은 `config.ini`의 `rotate_files` 줄(9번째 줄)입니다. 같은 줄에 `/var/log/app`이 두 번 나오는데, `g`가 없으면 첫 번째만, `g`가 있으면 두 번째까지 모두 바뀌는 것을 볼 수 있습니다. 줄마다 한 번씩만 나오는 `log_path`·`backup_path` 줄은 `g` 없이도 바뀝니다.

### 3.3 구분자 바꾸기 — 경로에 `/`가 들어갈 때

치환 명령의 기본 구분자는 `/`입니다. 그래서 `/var/log/app` 같은 경로를 치환하려고 하면 구분자와 충돌합니다.

```bash
sed 's//var/log/app//data/logs/' config.ini
```

```text
sed: -e expression #1, char 8: unknown option to `s'
```

이 오류는 "치환 구분자 `/`가 너무 많다"는 뜻입니다. 해결 방법은 두 가지입니다.

```bash
sed 's/\/var\/log\/app/\/data\/logs/g' config.ini | sed -n '7p'
```

```text
log_path = /data/logs/access.log
```

1. **구분자를 바꾼다**: `/` 대신 `|`나 `#`처럼 문자열에 없는 문자를 구분자로 쓰면 `s|/var/log/app|/data/logs|g`처럼 이스케이프 없이 읽기 좋게 쓸 수 있습니다(앞의 3.2 예제가 이 방식입니다).
2. **슬래시를 이스케이프한다**: `\/`로 씁니다. 위 결과처럼 동작하지만 경로가 길수록 지저분해집니다.

### 3.4 줄 번호·패턴으로 범위 정하기와 삭제

`-n` 옵션은 기본 출력을 끄고, `p` 명령으로 지정한 줄만 출력하게 합니다.

```bash
sed -n '2,4p' config.ini
```

```text
[server]
host = 203.0.113.10
port = 8080
```

줄 번호 대신 패턴으로 범위를 지정할 수도 있습니다. `시작패턴,끝패턴`은 시작 패턴이 나온 줄부터 끝 패턴이 나온 줄까지를 뜻합니다.

```bash
sed -n '/^# LOG/,/max_size/p' config.ini
```

```text
# LOG SETTINGS
log_path = /var/log/app/access.log
backup_path = /var/log/app/backup
rotate_files = /var/log/app/access.log /var/log/app/error.log
max_size = 100M
```

패턴이 들어간 줄 하나만 뽑을 때는 이렇게 씁니다.

```bash
sed -n '/^log_path/p' config.ini
```

```text
log_path = /var/log/app/access.log
```

`d` 명령은 해당 줄을 삭제합니다. 주석(`#`)과 빈 줄을 빼고 설정값만 보고 싶을 때 자주 씁니다.

```bash
sed '/^#/d; /^$/d' config.ini
```

```text
[server]
host = 203.0.113.10
port = 8080
log_path = /var/log/app/access.log
backup_path = /var/log/app/backup
rotate_files = /var/log/app/access.log /var/log/app/error.log
max_size = 100M
base_url = http://example.com/api/v1
```

`;`로 여러 명령을 한 줄에 이어 쓸 수 있습니다. `sed '/^#/d' config.ini | sed '/^$/d'`처럼 파이프로 이어도 결과는 같습니다.

### 3.5 파일을 직접 고치기 — `sed -i`와 백업, macOS 차이

지금까지는 결과만 화면에 출력했습니다. 원본 파일을 직접 고치려면 `-i`(in-place)를 붙입니다. 실수에 대비해 먼저 `work.ini`에 복사한 뒤 실습합니다.

```bash
cp config.ini work.ini
sed -i 's/8080/9090/' work.ini
grep -n '^port' work.ini
```

```text
4:port = 9090
```

`grep -n '^port'` 결과가 `4:port = 9090`으로 바뀌었습니다. 파일이 실제로 수정됐다는 뜻입니다.

`-i` 뒤에 문자열을 붙이면 그 문자열을 확장자로 하는 **백업 파일**을 남깁니다. `-i.bak`처럼 붙여 써야 합니다.

```bash
sed -i.bak 's/100M/200M/' work.ini
ls work.ini work.ini.bak
grep max_size work.ini work.ini.bak
```

```text
work.ini
work.ini.bak
work.ini:max_size = 200M
work.ini.bak:max_size = 100M
```

`work.ini`는 `200M`으로 바뀌었고, 백업 `work.ini.bak`에는 원래 값 `100M`이 남아 있습니다. 되돌리고 싶으면 `mv work.ini.bak work.ini` 하면 됩니다.

이제 macOS(BSD sed)와의 차이입니다. macOS의 `sed -i`는 백업 접미사 인자를 **반드시** 받아서 `sed -i '' 's/.../' 파일`처럼 빈 문자열을 따로 씁니다. GNU sed에서는 이 표기가 통하지 않습니다.

```bash
sed -i '' 's/100M/300M/' work.ini
echo "exit=$?"
```

```text
sed: can't read s/100M/300M/: No such file or directory
exit=2
```

GNU sed는 `-i`에 붙은 값만 백업 접미사로 인식합니다. 그래서 `-i`와 `''`를 띄어 쓰면 `''`가 스크립트 자리로, `s/100M/300M/`이 파일 이름으로 해석되어 `can't read` 오류가 납니다(종료 코드 2). 정리하면 이렇습니다.

| 환경 | 명령 | 비고 |
|---|---|---|
| GNU(리눅스) | `sed -i 's/old/new/' 파일` | 백업 없음. `-i.bak`처럼 붙여 쓰면 백업 생성 |
| macOS(BSD) | `sed -i '' 's/old/new/' 파일` | `-i` 뒤 인자가 필수 |
| 양쪽 공통 | `sed -i.bak 's/old/new/' 파일` | 백업 파일이 함께 생김 |

macOS는 이 환경에서 직접 실행하지 못해 BSD sed 문서 기준으로 적었습니다. 어느 쪽이든 결과를 확인하기 전에 원본을 백업하는 습관이 안전합니다.

### 3.6 확장 정규식 `-E`와 캡처 그룹

기본 정규식(BRE)에서는 그룹을 `\( \)`, 반복 횟수를 `\{ \}`로 써야 해서 읽기 불편합니다. `-E` 옵션을 쓰면 확장 정규식(ERE)으로 `( )`, `{ }`, `+`, `?`, `|`를 그대로 쓸 수 있습니다.

```bash
echo "2026-12-23" | sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3.\2.\1/'
echo "2026-12-23" | sed 's/\([0-9]\{4\}\)-\([0-9]\{2\}\)-\([0-9]\{2\}\)/\3.\2.\1/'
```

```text
23.12.2026
23.12.2026
```

두 명령 모두 `2026-12-23`을 `23.12.2026`으로 바꿉니다. 위가 `-E`를 쓴 확장 정규식, 아래가 기본 정규식입니다. `\1`·`\2`·`\3`은 순서대로 괄호 그룹에 잡힌 문자열을 가리킵니다.

캡처 그룹은 로그 줄을 필요한 값만 남기도록 재배열할 때 특히 유용합니다. 접근 로그 한 줄에서 `상태코드 메서드 경로 IP`만 뽑아 보겠습니다.

```bash
sed -E 's/^([0-9.]+) .*"([A-Z]+) ([^ ]+) HTTP[^"]*" ([0-9]{3}) [0-9]+ .*/\4 \2 \3 \1/' access.log | head -4
```

```text
200 GET /index.html 203.0.113.10
200 GET /products/101 203.0.113.24
401 POST /api/login 203.0.113.10
200 GET /index.html 198.51.100.7
```

`&`는 일치한 문자열 전체를 가리킵니다. 바꿀 문자열에 `&`를 그대로 넣고 싶으면 `\&`로 이스케이프합니다.

```bash
echo 'host01' | sed 's/host/[&]/'
echo 'host01' | sed 's/host/a\&b/'
```

```text
[host]01
a&b01
```

### 3.7 sed의 한계

`sed`는 **줄 단위 문자열 편집기**입니다. 필드를 숫자로 바꿔 더하거나, 그룹별 합계를 내거나, 조건에 따라 다른 계산을 하는 일은 잘하지 못합니다. 그런 작업은 다음 장의 `awk`에 맡깁니다.

## 4장. awk 기초: 열을 꺼내고 계산하고 집계한다

`awk`는 입력을 레코드(기본은 한 줄)와 필드(기본은 공백으로 나눈 칸)로 나누고, `패턴 { 동작 }` 규칙에 따라 처리합니다. 파일을 지정하지 않으면 표준 입력(파이프)에서 읽습니다.

### 4.1 기본 구조 — `awk -F, '패턴 { 동작 }' 파일`

`-F,`는 필드 구분자를 쉼표로 지정합니다. `sales.csv`에서 카테고리와 상품명(2·3번째 필드)을 꺼내 봅니다.

```bash
awk -F, '{print $2, $3}' sales.csv | head -5
```

```text
category item
전자 키보드
전자 마우스
생활 수세미
식품 원두
```

첫 줄 `category item`은 헤더가 그대로 출력된 것입니다. 헤더를 건너뛰려면 `NR > 1`(줄 번호가 1보다 클 때) 패턴을 붙입니다. 필드끼리 곱셈도 바로 됩니다.

```bash
awk -F, 'NR > 1 {print $1, $3, $4 * $5}' sales.csv | head -5
```

```text
2026-12-01 키보드 90000
2026-12-01 마우스 54000
2026-12-02 수세미 15000
2026-12-02 원두 24000
2026-12-03 모니터 250000
```

`$4 * $5`가 가격 × 수량으로 계산되어 행별 금액(`90000`, `54000`, …)이 나옵니다.

### 4.2 필드와 내장 변수 — `$1`, `$NF`, `NR`, `NF`

`access.log`에서 IP·경로·상태코드·바이트를 꺼냅니다.

```bash
awk '{print $1, $7, $9, $10}' access.log | head -3
```

```text
203.0.113.10 /index.html 200 5120
203.0.113.24 /products/101 200 8420
203.0.113.10 /api/login 401 128
```

`$NF`는 마지막 필드, `$(NF-3)`는 마지막에서 세 칸 앞 필드입니다. `access.log`는 필드가 12개라서 `$(NF-3)`이 9번째 필드(상태코드)가 됩니다. `$NF`(User-Agent)는 `sort | uniq -c`로 세고, `$(NF-3)`은 상태코드만 뽑아 봅니다.

```bash
awk '{print $NF}' access.log | sort | uniq -c
awk '{print $(NF-3)}' access.log | head -3
```

```text
     11 "Mozilla/5.0"
      3 "curl/8.5.0"
200
200
401
```

위 세 줄이 `$NF`로 센 User-Agent(`"Mozilla/5.0"` 11건, `"curl/8.5.0"` 3건), 아래 세 줄이 `$(NF-3)`으로 뽑은 상태코드(200·200·401)입니다.

`$0`은 줄 전체, `NF`는 필드 개수, `NR`은 지금까지 읽은 레코드(줄) 번호입니다.

```bash
awk -F, 'NR == 1 {print "헤더:", $0; print "컬럼 수:", NF}' sales.csv
awk 'END {print NR "줄"}' access.log
```

```text
헤더: date,category,item,price,qty
컬럼 수: 5
14줄
```

### 4.3 조건으로 행 고르기

패턴 자리에 비교식을 쓰면 조건을 만족하는 줄만 동작을 실행합니다. 상태코드가 400 이상인 줄만 골라 봅니다.

```bash
awk '$9 >= 400 {print $1, $7, $9}' access.log
```

```text
203.0.113.10 /api/login 401
203.0.113.24 /products/102 404
198.51.100.7 /admin 403
203.0.113.55 /api/login 401
198.51.100.7 /api/orders 500
203.0.113.55 /admin 403
198.51.100.7 /api/orders 500
```

여러 조건을 조합할 수도 있습니다. `&&`(그리고), `||`(또는), `!`(아님)을 씁니다. 패턴 자리에 `/정규식/`을 쓰면 줄 전체가 정규식과 일치하는 줄만 처리합니다.

```bash
awk '$9 >= 500 {print $1, $7, $9}' access.log
awk '$9 == 200 && $10 > 8000 {print $7, $10}' access.log
awk '/api\/orders/ {print NR, $9}' access.log
```

```text
198.51.100.7 /api/orders 500
198.51.100.7 /api/orders 500
/products/101 8420
/products/102 8420
8 500
12 500
13 200
```

- `$9 >= 500`: 서버 오류(5xx)만 2건
- `$9 == 200 && $10 > 8000`: 성공 응답 중 8000바이트보다 큰 요청
- `/api\/orders/`: 경로에 `api/orders`가 들어간 줄의 줄 번호와 상태코드

정규식 안의 `/`는 `\/`로 이스케이프합니다. 또는 `$7 ~ /api\/orders/`처럼 필드 하나만 검사할 수도 있습니다.

### 4.4 BEGIN·END와 합계·평균 — printf 서식

`BEGIN { }`는 첫 줄을 읽기 전에, `END { }`는 모든 줄을 읽은 뒤에 한 번 실행됩니다. 합계·평균은 보통 `END`에서 계산합니다.

```bash
awk '{bytes += $10} END {printf "요청 %d건, 총 %d바이트, 평균 %.1f바이트\n", NR, bytes, bytes / NR}' access.log
```

```text
요청 14건, 총 40152바이트, 평균 2868.0바이트
```

`access.log` 14건의 응답 바이트 합계는 40152, 평균은 2868.0바이트입니다. `sales.csv`에서는 헤더를 빼고 `가격 × 수량`을 더할 수 있습니다.

```bash
awk -F, 'NR > 1 {total += $4 * $5; qty += $5} END {printf "총 판매액 %d원, 총 수량 %d개, 평균 단가 %d원\n", total, qty, total / qty}' sales.csv
```

```text
총 판매액 682000원, 총 수량 55개, 평균 단가 12400원
```

`BEGIN`으로 제목을 먼저 출력할 수도 있습니다.

```bash
awk -F, 'BEGIN {print "=== 매출 집계 ==="} NR > 1 {total += $4 * $5} END {print "합계:", total, "원"}' sales.csv
```

```text
=== 매출 집계 ===
합계: 682000 원
```

`print`는 값을 공백(OFS)으로 이어 출력하고 소수는 기본 서식("%.6g"에 해당)으로 보여 줍니다. 자릿수와 정렬을 정하려면 `printf`를 씁니다. `%d`는 정수, `%.1f`는 소수 첫째 자리, `%s`는 문자열, `%-15s`는 왼쪽 정렬(폭 15), `%6d`는 오른쪽 정렬(폭 6)입니다.

```bash
awk '{printf "%-15s %-4s %6d\n", $1, $9, $10}' access.log | head -5
```

```text
203.0.113.10    200    5120
203.0.113.24    200    8420
203.0.113.10    401     128
198.51.100.7    200    5120
203.0.113.24    404      96
```

입력 구분자 `-F,`와 별개로 **출력** 구분자는 `OFS`입니다. `BEGIN {OFS=","}`로 바꾸면 `print`가 쉼표로 값을 이어 CSV를 만들어 줍니다.

```bash
awk -F, 'BEGIN {OFS=","} NR > 1 {print $1, $2, $4 * $5}' sales.csv | head -5
```

```text
2026-12-01,전자,90000
2026-12-01,전자,54000
2026-12-02,생활,15000
2026-12-02,식품,24000
2026-12-03,전자,250000
```

한글 열에 `%-6s` 같은 폭 지정을 쓰면 주의가 필요합니다.

```bash
awk 'BEGIN {printf "[%-6s]\n[%-6s]\n", "web", "전자"}'
```

```text
[web   ]
[전자]
```

이 환경의 mawk 1.3.4는 `%s` 폭을 **바이트 수**로 계산합니다. `web`(3바이트)은 6폭에 맞춰 공백 3개가 붙지만, `전자`(UTF-8 6바이트)는 이미 6바이트라 공백이 붙지 않습니다. awk 구현에 따라 문자 수 기준으로 세는 경우도 있어 결과가 달라질 수 있으니, 한글이 섞인 열은 `printf` 폭에 기대지 말고 탭(`\t`)으로 정렬하거나 숫자 열에만 폭을 주는 편이 안전합니다.

### 4.5 연관 배열로 그룹별 집계 — 상태코드·IP·카테고리

`awk`의 배열은 인덱스가 문자열인 **연관 배열**입니다. `cnt[$9]++`처럼 쓰면 `$9` 값을 키로 개수를 셉니다. 먼저 0으로 초기화하지 않아도 알아서 0에서 시작합니다.

```bash
awk '{cnt[$9]++} END {for (s in cnt) printf "%s %d\n", s, cnt[s]}' access.log | sort -k1,1n
```

```text
200 7
401 2
403 2
404 1
500 2
```

`END`에서 `for (키 in 배열)`로 전체 키를 돌며 출력하고, 파이프로 `sort -k1,1n`에 넘겨 상태코드 순으로 정렬했습니다.

IP별 요청 수는 이렇게 셉니다.

```bash
awk '{cnt[$1]++} END {for (ip in cnt) print cnt[ip], ip}' access.log | sort -rn
```

```text
4 203.0.113.10
4 198.51.100.7
3 203.0.113.55
3 203.0.113.24
```

숫자가 앞에 오는 형식(`print cnt[ip], ip`)으로 출력해서 `sort -rn`(숫자 내림차순)만으로 많은 순 정렬이 됩니다. CSV에서는 카테고리별 매출 합계를 구합니다.

```bash
awk -F, 'NR > 1 {sum[$2] += $4 * $5} END {for (c in sum) printf "%s %d원\n", c, sum[c]}' sales.csv | sort -k2,2nr -k1,1
```

```text
전자 475000원
식품 108000원
생활 99000원
```

경로별 요청 수는 이렇게 됩니다.

```bash
awk '{cnt[$7]++} END {for (p in cnt) print cnt[p], p}' access.log | sort -k1,1nr -k2,2
```

```text
4 /index.html
3 /api/orders
2 /admin
2 /api/login
2 /products/102
1 /products/101
```

키를 두 개 이상 섞고 싶으면 문자열을 이어 붙여 하나의 키로 만듭니다. `$1 " " $9`(IP + 상태코드) 조합으로 4xx·5xx만 세어 보겠습니다.

```bash
awk '$9 >= 400 {cnt[$1 " " $9]++} END {for (k in cnt) print cnt[k], k}' access.log | sort -k1,1nr -k2,2
```

```text
2 198.51.100.7 500
1 198.51.100.7 403
1 203.0.113.10 401
1 203.0.113.24 404
1 203.0.113.55 401
1 203.0.113.55 403
```

### 4.6 셸 변수를 awk로 넘기기 — `-v`

awk 프로그램은 보통 작은따옴표로 감싸기 때문에 셸 변수가 그대로는 전달되지 않습니다. `-v 이름=값`으로 넘깁니다.

```bash
min=400
awk -v min="$min" '$9 >= min {print $1, $9}' access.log
```

```text
203.0.113.10 401
203.0.113.24 404
198.51.100.7 403
203.0.113.55 401
198.51.100.7 500
203.0.113.55 403
198.51.100.7 500
```

`min=400`을 `-v min="$min"`으로 넘겼기 때문에 상태코드 400 이상인 줄 7건만 출력됩니다. `-v`를 빼먹으면 어떻게 되는지도 직접 확인해 보겠습니다.

```bash
min=400
awk '$9 >= min {print $1, $9}' access.log | wc -l
col=7
awk '{print $col}' access.log | head -2
awk -v col="$col" '{print $col}' access.log | head -2
```

```text
14
203.0.113.10 - - [22/Dec/2026:09:12:03 +0900] "GET /index.html HTTP/1.1" 200 5120 "https://example.com/" "Mozilla/5.0"
203.0.113.24 - - [22/Dec/2026:09:12:07 +0900] "GET /products/101 HTTP/1.1" 200 8420 "-" "curl/8.5.0"
/index.html
/products/101
```

- `min=400; awk '$9 >= min ...'`는 14줄 전부를 출력합니다. 작은따옴표 안의 `$9`·`min`은 셸이 건드리지 않고 awk가 보는데, `min`은 awk 입장에서 초기화되지 않은 변수라 숫자 0으로 취급됩니다. 그래서 `$9 >= 0`이 되어 모든 줄이 통과합니다.
- 같은 원리로 `col=7; awk '{print $col}'`은 `col`이 빈 문자열이라 `$0`을 출력해 줄 전체가 나옵니다. `-v col="$col"`로 넘기면 7번째 필드(경로)만 나옵니다.

## 5장. sed·awk·sort·uniq를 잇는 실전 로그 요약 파이프라인

지금까지 배운 조각을 파이프로 이어 보겠습니다. 파이프는 왼쪽에서 오른쪽으로 데이터가 흐릅니다.

### 5.1 분 단위 요청 수 — sed로 뽑고 sort | uniq -c

`access.log`의 시각(`09:12:03`)에서 분(`09:12`)만 캡처 그룹으로 뽑아 분당 요청 수를 셉니다.

```bash
sed -E 's/^.*:([0-9]{2}:[0-9]{2}):[0-9]{2} .*$/\1/' access.log | sort | uniq -c
```

```text
      3 09:12
      2 09:13
      3 09:14
      3 09:15
      3 09:16
```

`sort`가 같은 줄을 붙여 놓아야 `uniq -c`가 연속된 같은 줄을 셀 수 있습니다. `sort` 없이 `uniq -c`만 쓰면 같은 값이 떨어져 있을 때 따로 세어지므로 순서를 지켜야 합니다.

### 5.2 IP 마스킹 후 상위 IP — sed로 가리고 awk로 세고 sort

로그를 외부에 공유할 때 IP 마지막 옥텟을 가리는 경우가 많습니다. `sed`로 마지막 옥텟을 `x`로 바꾼 뒤 `awk`로 세고 `sort -rn`으로 정렬합니다.

```bash
sed -E 's/([0-9]+\.[0-9]+\.[0-9]+)\.[0-9]+/\1.x/' access.log | awk '{cnt[$1]++} END {for (ip in cnt) print cnt[ip], ip}' | sort -rn
```

```text
10 203.0.113.x
4 198.51.100.x
```

마지막 옥텟이 가려져 `203.0.113.x` 대역 10건, `198.51.100.x` 대역 4건으로 집계됐습니다.

### 5.3 4xx·5xx 경로별 건수 — awk 필터 + sort + uniq -c

연관 배열 대신 `sort | uniq -c`로 세는 방법도 자주 씁니다. 짧은 파이프라인에서는 이쪽이 읽기 편합니다.

```bash
awk '$9 >= 400 {print $9, $7}' access.log | sort -k1,1n -k2,2 | uniq -c
```

```text
      2 401 /api/login
      2 403 /admin
      1 404 /products/102
      2 500 /api/orders
```

### 5.4 하루 요약 보고서 스크립트

지금까지의 명령을 하나의 스크립트 파일로 묶어 봅니다. `<<'EOF'`로 감싸면 스크립트 안의 `$9` 같은 문자열이 셸에 의해 먼저 확장되지 않고 그대로 파일에 기록됩니다.

```bash
cat > daily_report.sh <<'EOF'
#!/usr/bin/env bash
# 하루치 접근 로그와 매출 CSV를 요약합니다.
echo "=== 일일 접근 로그 요약 ==="
echo "[상태 코드별 건수]"
awk '{cnt[$9]++} END {for (s in cnt) printf "%s %d\n", s, cnt[s]}' access.log | sort -k1,1n
echo "[요청 많은 IP Top 3]"
awk '{cnt[$1]++} END {for (ip in cnt) print cnt[ip], ip}' access.log | sort -rn | head -3
echo "[4xx·5xx 요청 경로]"
awk '$9 >= 400 {print $9, $7}' access.log | sort -k1,1n -k2,2 | uniq -c
echo "[카테고리별 매출 합계]"
awk -F, 'NR > 1 {sum[$2] += $4 * $5} END {for (c in sum) printf "%s %d원\n", c, sum[c]}' sales.csv | sort -k2,2nr
EOF
chmod +x daily_report.sh
```

```bash
./daily_report.sh
```

```text
=== 일일 접근 로그 요약 ===
[상태 코드별 건수]
200 7
401 2
403 2
404 1
500 2
[요청 많은 IP Top 3]
4 203.0.113.10
4 198.51.100.7
3 203.0.113.55
[4xx·5xx 요청 경로]
      2 401 /api/login
      2 403 /admin
      1 404 /products/102
      2 500 /api/orders
[카테고리별 매출 합계]
전자 475000원
식품 108000원
생활 99000원
```

이 스크립트를 cron에 등록하면 매일 아침 로그 요약을 받아 볼 수 있습니다. 로그 파일을 오래 보관할 때는 [tar 압축 풀기와 만들기](/linux/tar-archive-extract-guide/) 글처럼 묶어서 보관하고, 시스템 로그는 [journalctl 로그](/linux/linux-18-journalctl-logs/) 글의 옵션으로 함께 확인하면 편합니다.

## 6장. 자주 겪는 함정과 해결법

### 6.1 작은따옴표 vs 큰따옴표 — `$1`이 셸에 먹히는 문제

awk 프로그램을 큰따옴표로 감싸면 셸이 먼저 `$1`을 변수로 확장합니다. 스크립트 안이라면 첫 번째 인자, 터미널에서 바로 실행하면 빈 문자열로 바뀌어 awk 프로그램은 `{print }`가 되고, 결과는 줄 전체 출력입니다.

```bash
awk "{print $1}" access.log | head -2
awk '{print $1}' access.log | head -2
```

```text
203.0.113.10 - - [22/Dec/2026:09:12:03 +0900] "GET /index.html HTTP/1.1" 200 5120 "https://example.com/" "Mozilla/5.0"
203.0.113.24 - - [22/Dec/2026:09:12:07 +0900] "GET /products/101 HTTP/1.1" 200 8420 "-" "curl/8.5.0"
203.0.113.10
203.0.113.24
```

위 두 줄이 전체 줄, 아래 두 줄이 IP만 나온 이유가 바로 따옴표 차이입니다. sed·awk 프로그램은 **작은따옴표**로 감싸고, 셸 변수는 `-v`로 넘기세요.

### 6.2 CRLF(`\r`)가 남아 비교가 안 되는 문제

Windows나 엑셀에서 저장한 CSV는 줄 끝이 `\r\n`(CRLF)입니다. 리눅스는 `\n`만 줄 끝으로 보고 `\r`를 필드의 일부로 남겨 둡니다. `cat -A`로 확인해 봅니다.

```bash
printf 'item,price\r\nkeyboard,45000\r\nmouse,18000\r\n' > crlf.csv
awk -F, '{print $2}' crlf.csv | cat -A
awk -F, '$2 == "price"' crlf.csv | wc -l
sed -i 's/\r$//' crlf.csv
awk -F, '$2 == "price"' crlf.csv
```

```text
price^M$
45000^M$
18000^M$
0
item,price
```

`cat -A`에서 줄 끝의 `^M$`가 `\r`(CR)입니다. `$2`가 `price`처럼 보여도 실제 값은 `price\r`라서 `$2 == "price"` 조건에 0건이 걸립니다. `sed -i 's/\r$//'`로 줄 끝 `\r`를 지우면 다시 1건이 잡힙니다. 참고로 macOS의 BSD cat에는 `-A` 옵션이 없어 `cat -vet`(=`-v -e -t`)을 씁니다. BSD sed에서는 `\r` 이스케이프 처리가 다를 수 있으니, 이식성이 필요하면 `tr -d '\r' < in.csv > out.csv`가 더 확실합니다.

### 6.3 탐욕(greedy) 정규식 — `.*`가 너무 많이 먹는다

`.*`는 가능한 한 **많이** 일치합니다. 그래서 `s/.*=//`는 첫 `=`가 아니라 마지막 `=` 이후를 남깁니다.

```bash
echo 'id=1;name=2;role=3' | sed 's/.*=//'
echo 'a=1;b=2' | sed -E 's/(.*)=.*/\1/'
echo 'a=1;b=2' | sed -E 's/^([^=]*)=.*/\1/'
```

```text
3
a=1;b
a
```

`a=1;b=2`에서 `(.*)=.*`의 `.*`가 마지막 `=` 앞까지 먹어 `a=1;b`가 남습니다. 첫 구분자 앞에서 멈추게 하려면 `[^=]*`(역 문자 클래스)를 씁니다. 마지막 줄처럼 `^([^=]*)=`로 쓰면 첫 `=` 앞의 `a`만 잡힙니다.

### 6.4 awk는 부동소수점 — 정수 나눗셈과 큰 정수

awk의 숫자는 배정도 부동소수점입니다. `print`는 기본 서식(`%.6g`)으로 보여 주기 때문에 `0.1 + 0.2`가 `0.3`처럼 보이지만, 정밀하게 찍으면 오차가 드러납니다.

```bash
awk 'BEGIN {print 0.1 + 0.2}'
awk 'BEGIN {printf "%.2f\n", 0.1 + 0.2}'
awk 'BEGIN {printf "%.17g\n", 0.1 + 0.2}'
awk 'BEGIN {print 7 / 2}'
awk 'BEGIN {printf "%d\n", 7 / 2}'
awk 'BEGIN {print 9007199254740993}'
```

```text
0.3
0.30
0.30000000000000004
3.5
3
9007199254740992
```

- `0.1 + 0.2`는 내부적으로 `0.30000000000000004`입니다. 화면에 보이려면 `printf "%.2f"`로 자릿수를 정하세요.
- `7 / 2`는 `3.5`이지만 `printf "%d"`는 소수점 이하를 잘라내(0 방향 절삭) `3`이 됩니다. 반올림하려면 `printf "%.0f"`을 씁니다. 금액을 다룰 때는 원 단위를 정수로 유지하고 소수 연산을 피하는 편이 안전합니다.
- 2의 53제곱(9007199254740992)을 넘는 정수는 정확히 표현되지 않습니다. 위처럼 `9007199254740993`이 `9007199254740992`로 출력됩니다. 큰 정수 합계·ID 계산은 파이썬이나 SQL 같은 도구에 맡기세요.

### 6.5 공백 구분자와 빈 필드

기본 필드 구분자(공백)는 연속 공백을 하나로 뭉치고 빈 필드를 만들지 않습니다. 쉼표 구분 `-F,`는 빈 필드를 그대로 유지합니다.

```bash
printf 'a,,b\n' | awk -F, '{print NF, "[" $2 "]"}'
printf 'a  b\n' | awk '{print NF}'
```

```text
3 []
2
```

`a,,b`는 `-F,` 기준으로 3개 필드이고 `$2`는 빈 문자열입니다. 반면 `a  b`를 기본 구분자로 읽으면 공백 2개가 하나로 뭉쳐 2개 필드가 됩니다. 콤마 CSV를 기본 구분자로 읽으면 한 줄 전체가 `$1`이 되니 `-F,`를 꼭 붙이세요.

### 6.6 `sort`의 숫자 정렬

`sort`는 기본적으로 문자열을 사전순으로 비교합니다. 숫자 줄을 그대로 정렬하면 `100`이 `20`보다 앞에 옵니다.

```bash
printf '9\n100\n20\n' | sort
printf '9\n100\n20\n' | sort -n
```

```text
100
20
9
9
20
100
```

숫자로 정렬하려면 `sort -n`, 내림차순은 `sort -rn`, 특정 필드 기준은 `sort -k2,2n`처럼 씁니다. `awk`의 `for (키 in 배열)`은 출력 순서를 보장하지 않으므로, 집계 결과는 항상 파이프로 `sort`에 넘겨 정렬해 출력하세요.

### 6.7 `p`만 쓰고 `-n`을 빼먹으면 줄이 두 번 나온다

`p`는 지정한 줄을 추가로 출력하는 명령인데, `-n`이 없으면 sed가 모든 줄을 기본으로 출력합니다. 그래서 파일 전체에 지정한 줄이 한 번 더 붙습니다.

```bash
sed '2,3p' config.ini | wc -l
sed -n '2,3p' config.ini | wc -l
```

```text
15
2
```

`config.ini`는 13줄이라 `sed '2,3p'`(13 + 2줄)는 15줄, `sed -n '2,3p'`는 2줄입니다. `p`를 쓸 때는 `-n`을 함께 쓰는 습관을 들이세요.

### 6.8 한눈에 정리하는 함정 표

| 증상 | 원인 | 해결 |
|---|---|---|
| `awk "{print $1}"`가 줄 전체를 출력 | 큰따옴표 안 `$1`을 셸이 먼저 확장 | 작은따옴표로 감싸고 셸 값은 `-v` |
| `unknown option to 's'` 오류 | 치환 구분자 `/`와 경로의 `/`가 충돌 | 구분자를 `#` 등으로 바꾸거나 `\/`로 이스케이프 |
| `sed -i ''`가 `can't read` 오류 (GNU) | GNU sed는 `-i`에 붙은 값만 백업 접미사로 인식 | GNU는 `-i`, macOS는 `-i ''`, 공통은 `-i.bak` |
| `-F,`로 비교했는데 0건 | CRLF의 `\r`가 필드 끝에 붙음 | `sed -i 's/\r$//'` 또는 `tr -d '\r'` |
| `s/.*=//`가 마지막 `=` 뒤만 남김 | `.*` 탐욕 매칭 | `[^=]*` 역 문자 클래스 사용 |
| 소수 오차, `%d`에서 값이 잘림 | 배정도 부동소수점, `%d`는 절삭 | `printf "%.2f"`, 반올림은 `%.0f`, 큰 정수는 다른 도구 |
| `a,,b`가 한 필드로 보임 | 기본 공백 구분자는 연속 공백을 합침 | CSV는 `-F,` 명시 |
| `sort` 숫자 정렬이 100, 20, 9 순 | 문자열 사전순 비교 | `sort -n`, `sort -rn`, `sort -k2,2n` |
| 집계 결과 순서가 매번 달라 보임 | `for (키 in 배열)` 순서 미보장 | 항상 파이프로 `sort`에 넘겨 정렬 |
| `sed '2,3p'`가 파일 전체 + 중복 출력 | `-n` 없이는 기본 출력이 켜져 있음 | `sed -n '2,3p'` |
| 한글 열 정렬이 틀어짐 | `printf` 폭 계산이 바이트/문자 기준 | 탭 정렬 또는 숫자 열에만 폭 지정 |
| `min=400; awk '$9>=min'`가 전체 통과 | 작은따옴표는 셸 확장을 막음, 미정의 변수는 0 | `-v min="$min"` |
| `\d`, `\s`, `\+`가 기본 sed에서 안 됨 | GNU 확장 문법 | `[0-9]`, `[[:space:]]`, `-E`에서 `+` |
| `length(배열)`·`asort`·`gensub`·`--csv`가 안 됨 | gawk 전용 확장 | 표준 awk 문법만 사용, 복잡하면 파이썬 |

### 6.9 macOS(BSD)와 GNU 차이 요약

| 항목 | GNU(이 글에서 실습한 환경) | macOS(BSD) |
|---|---|---|
| `sed -i` | `sed -i 's/old/new/' 파일` | `sed -i '' 's/old/new/' 파일` |
| 백업 포함(공통) | `sed -i.bak 's/old/new/' 파일` | `sed -i.bak 's/old/new/' 파일` |
| 확장 정규식 | `-E`(별칭으로 `-r`도 가능) | `-E` |
| `awk` 구현 | mawk(Debian 계열) 또는 gawk | BSD awk(one-true-awk) |
| gawk 확장(`gensub`, `asort`, `length(배열)`, `--csv`) | gawk에서 동작 | 미지원 |
| `\d`·`\s`·`\+`·`\?` 같은 GNU 확장 | 동작 | 이식성 없음. `[0-9]`·`[[:space:]]`·`-E`의 `+` 사용 |

## 7장. 한 줄 치트시트와 마무리 체크리스트

### 7.1 자주 쓰는 sed·awk 한 줄 정리

| 목적 | 명령 |
|---|---|
| 문자열 모두 바꾸기 | `sed 's/old/new/g' file` |
| 파일 직접 수정 | `sed -i 's/old/new/g' file` |
| 백업 남기고 수정 | `sed -i.bak 's/old/new/g' file` |
| 특정 줄만 출력 | `sed -n '2,5p' file` |
| 특정 줄만 치환 | `sed '2,5s/old/new/' file` |
| 주석·빈 줄 삭제 | `sed '/^#/d; /^$/d' file` |
| 패턴 구간 출력 | `sed -n '/START/,/END/p' file` |
| 캡처 그룹으로 재배열 | `sed -E 's/([0-9]{4})-([0-9]{2})/\2-\1/' file` |
| CRLF 제거 | `sed 's/\r$//' file` 또는 `tr -d '\r' < in > out` |
| CSV 열 추출 | `awk -F, '{print $1, $3}' sales.csv` |
| 조건으로 행 거르기 | `awk '$9 >= 400 {print $1, $7}' access.log` |
| 마지막 필드 | `awk '{print $NF}' file` |
| 합계와 평균 | `awk '{s += $1} END {printf "%d %.1f\n", s, s / NR}' file` |
| 그룹별 합계 | `awk -F, 'NR > 1 {s[$2] += $4 * $5} END {for (k in s) print k, s[k]}' sales.csv` |
| 그룹별 건수 | `awk '{c[$1]++} END {for (k in c) print c[k], k}' access.log` |
| 셸 변수 넘기기 | `awk -v min=400 '$9 >= min' access.log` |
| 출력 구분자 바꾸기 | `awk -F, 'BEGIN {OFS=","} {print $1, $2}' sales.csv` |
| 필드 구분자 여러 개 | `awk -F'[,;]' '{print $2}' file` |

집계 결과를 정렬할 때는 명령 뒤에 파이프로 `sort -k2,2nr`(필드 2 숫자 내림차순)나 `sort -rn`을 붙입니다.

### 7.2 마무리 점검표

1. 찾기만 하면 `grep`, 줄 안의 글자를 바꾸면 `sed`, 칸을 나눠 계산·집계하면 `awk`
2. sed·awk 프로그램은 항상 작은따옴표, 셸 값은 `-v`
3. `sed -i` 전에는 백업(`-i.bak`) 또는 git 이력 확인
4. 정규식 `.*`는 탐욕, 첫 구분자 앞에서 멈추려면 `[^문자]*`
5. 집계 결과는 파이프로 `sort`에 넘겨 정렬, 숫자는 `sort -n`·`-rn`
6. CRLF가 의심되면 `cat -A`로 `^M` 확인 후 `\r` 제거
7. macOS까지 써야 하면 `-i.bak`, `-E`, 표준 문자 클래스, gawk 확장 회피
8. 금액 정밀 계산·큰 정수는 파이썬·SQL에 맡기기

`sed`와 `awk`는 처음에는 옵션과 따옴표 기호가 낯설게 느껴지지만, 로그 한 줄에서 필요한 값만 뽑고 세는 일을 직접 해 보면 금방 손에 붙습니다. 오늘은 작은 `access.log`와 `sales.csv`로 시작했지만, 실제 서버 로그에 그대로 적용하는 순간 수천 줄을 눈으로 읽던 시간이 몇 초로 줄어듭니다. 다른 리눅스 명령어가 궁금하다면 [grep 사용법](/linux/linux-09-grep/)과 [파이프 사용법](/linux/linux-10-pipe-grep/) 글부터 이어 보시면 좋습니다.
