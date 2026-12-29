---
layout: single
title: "find xargs 사용법과 파일 정리"
excerpt: "find xargs로 파일을 찾는 조건과 -print0·-exec 실행 방법, 오래된 로그를 찾아 정리하는 스크립트를 실제 실행 결과로 정리했습니다."
classes: wide
toc: true
date: 2026-12-29 09:28:56 +0900
categories: [Linux]
tags: [리눅스, 리눅스 명령어, 트러블슈팅]
---

> **한눈에 보기**
> 1. 파일 찾기: `find shop -type f -name '*.log'` — 경로 다음에 조건, 조건이 끝나면 동작(`-print`·`-exec`·`-delete`)을 붙입니다.
> 2. 시간·크기 조건: `-mtime +7`은 **8일 이상**, `-size +1M`은 **1,048,577바이트 이상**입니다. `+`는 "그 수보다 큼"이고, `-mtime`은 24시간 단위 버림, `-size`는 단위 올림으로 계산합니다.
> 3. 찾은 파일에 일괄 작업: `find ... -print0 | xargs -0 -r gzip` 또는 `find ... -exec 명령 {} +`. 공백·줄바꿈·따옴표가 든 파일명 때문에 `-print0`과 `-0`은 한 쌍으로 씁니다.
> 4. 지우기 전에는 반드시 `-print`(또는 `-depth -print`)로 미리보기, 실행은 `-delete` 또는 `xargs -0 -r rm --`로 합니다.

```text
find와 xargs가 맡는 역할

  find shop -type f -name '*.log'     경로를 돌며 조건에 맞는 파일을 찾는다
        │
        ├─ -print / -printf           찾은 결과를 출력한다
        ├─ -exec 명령 {} +             찾은 파일을 인자로 명령을 실행한다
        ├─ -delete                    찾은 파일을 지운다
        └─ -print0 | xargs -0 명령     NUL로 구분해 다른 명령에 인자로 넘긴다
```

안녕하세요! 오늘은 리눅스에서 파일을 찾고 한꺼번에 처리할 때 빠지지 않는 **`find`와 `xargs`**를 정리해 보겠습니다.

`find`는 이름·시간·크기·권한 같은 조건으로 파일을 골라내는 도구이고, `xargs`는 파이프로 받은 목록을 명령의 인자로 바꿔 실행하는 도구입니다. 둘을 따로 배우면 `find . -name '*.log'` 정도는 쓸 수 있지만, 막상 실무에서 "7일 넘은 로그를 압축해라", "공백이 든 파일까지 안전하게 지워라", "node_modules는 빼고 찾아라" 같은 일을 하려면 조건과 동작, 그리고 파일명 함정에서 자주 막힙니다.

기본적인 `find` 사용법은 [find·which·whereis](/linux/linux-08-find-which-whereis/) 글에서 다뤘으니, 이 글은 그다음 단계인 **조건 조합 · 시간/크기 경계 · `-exec`와 `-delete` · `xargs -0` 안전한 파이프 · 실전 정리 스크립트**에 집중합니다. 파이프 자체가 낯설다면 [파이프와 grep](/linux/linux-10-pipe-grep/), 텍스트 가공은 [sed와 awk](/linux/linux-sed-awk-text-processing-guide/) 글을 먼저 보시면 좋습니다.

글의 모든 명령과 출력은 아래 실습 환경에서 실제로 실행한 결과를 그대로 옮겼습니다. 예제 데이터는 전부 가상의 쇼핑몰 폴더이고, IP는 로컬 주소(`127.0.0.1`)만 썼습니다.

## 이 글의 실습 환경

```bash
find --version | head -1
xargs --version | head -1
bash --version | head -1
sort --version | head -1
```

```text
find (GNU findutils) 4.10.0
xargs (GNU findutils) 4.10.0
GNU bash, version 5.2.37(1)-release (x86_64-pc-linux-gnu)
sort (GNU coreutils) 9.7
```

| 항목 | 버전·비고 |
|---|---|
| `find` | GNU findutils 4.10.0 |
| `xargs` | GNU findutils 4.10.0 |
| 셸 | GNU bash 5.2.37 |
| 정렬 | GNU coreutils 9.7(`sort`, `paste`) |
| 로케일·시간대 | `C.UTF-8`, `Asia/Seoul` |

macOS의 BSD `find`는 이 실습 환경의 GNU `find`와 옵션이 조금 다릅니다(대표적으로 `-printf`가 없습니다). 이 글은 Debian·Ubuntu 계열의 GNU findutils 기준이며, macOS에서 쓸 명령은 해당 위치에서 따로 적었습니다.

## 1장. find와 xargs는 각각 무엇을 하나

`find`의 문법은 단순합니다.

```text
find [경로…] [조건 표현식…] [동작]
```

- **경로**는 먼저 옵니다. 생략하면 현재 디렉터리(`.`)입니다.
- **조건**은 왼쪽부터 평가합니다. 여러 조건을 쓰면 자동으로 AND(`-a`)로 묶입니다.
- **동작**을 생략하면 찾은 경로를 한 줄에 하나씩 출력(`-print`)합니다.

`xargs`는 표준 입력에서 단어(공백·줄바꿈으로 구분)를 읽어 명령 뒤에 인자로 붙여 실행합니다. `find`가 찾은 목록을 `rm`·`gzip`·`wc`처럼 인자를 받는 명령에 넘길 때 씁니다.

| 상황 | 쓰는 방법 | 특징 |
|---|---|---|
| 찾은 결과만 보고 싶다 | `find ... -print` | 기본 동작, 파이프에 넘기기 좋음 |
| 파일마다 한 번씩 명령 실행 | `find ... -exec 명령 {} \;` | 파일 수만큼 프로세스 생성 |
| 여러 파일을 묶어 명령 실행 | `find ... -exec 명령 {} +` | `xargs`처럼 인자 한도까지 묶음 |
| 파일명이 특이해도 안전하게 넘기기 | `find ... -print0` → `xargs -0 명령` | NUL(`\0`)로 구분 |
| 병렬로 처리 | `find ... -print0` → `xargs -0 -P 4 -n 1 명령` | 순서는 보장되지 않음 |
| 파일 삭제 | `find ... -delete` | 이미 `-depth`(자식 먼저)가 켜짐 |

이제 실습용 폴더를 만들어 두고, 아래 장에서 하나씩 실행해 보겠습니다.

## 2장. 실습용 파일 트리 만들기

`shop/`(가상의 쇼핑몰 서비스 폴더)를 만듭니다. 실제 서버의 로그·사진·백업·캐시가 섞여 있는 모습을 작게 줄였습니다.

```bash
mkdir -p shop/app/__pycache__ shop/app/static shop/logs/archive \
         shop/photos shop/backup shop/docs shop/node_modules/pkg \
         shop/tmp shop/.cache

cat > shop/app/main.py <<'EOF'
from pathlib import Path


def log_files(root: str) -> list[str]:
    return sorted(str(p) for p in Path(root).rglob("*.log"))
EOF

cat > shop/app/config.yaml <<'EOF'
server:
  host: 127.0.0.1
  port: 8080
log_dir: logs
EOF

printf 'console.log("shop front-end");\n' > shop/app/static/app.js
printf 'cached bytecode' > shop/app/__pycache__/main.cpython-312.pyc
ln -s ../logs/access.log shop/app/current.log

cat > shop/logs/access.log <<'EOF'
127.0.0.1 - - [29/Dec/2026:08:54:10 +0900] "GET /healthz HTTP/1.1" 200 2
127.0.0.1 - - [29/Dec/2026:08:54:52 +0900] "GET /api/orders HTTP/1.1" 200 148
127.0.0.1 - - [29/Dec/2026:08:55:03 +0900] "POST /api/orders HTTP/1.1" 201 61
EOF

cat > shop/logs/error.log <<'EOF'
2026-12-28 13:04:58 WARN  slow query: 412 ms
2026-12-28 13:05:01 ERROR upstream timeout after 3000 ms
EOF

for d in 20 27; do
  cat > "shop/logs/app-2026-12-${d}.log" <<EOF
2026-12-${d} 09:15:00 INFO  startup: 3 workers
2026-12-${d} 09:15:02 INFO  listening on 127.0.0.1:8080
EOF
done

cat > 'shop/logs/notes with space.log' <<'EOF'
2026-12-24 09:15:00 INFO  spaces in file names are legal
EOF

cat > shop/logs/archive/old-2026-11-30.log <<'EOF'
2026-11-30 09:15:00 INFO  rotated
EOF

cat > shop/logs/archive/old-2026-12-01.log <<'EOF'
2026-12-01 09:15:00 INFO  rotated
EOF

for f in IMG_0001.JPEG IMG_0002.jpeg 'sunset photo.jpeg'; do
  printf 'fake-jpeg-bytes' > "shop/photos/${f}"
done

printf "INSERT INTO orders VALUES (1, 'PAID');\n" > shop/backup/shop-2026-12-24.sql
truncate -s 1258291 shop/backup/shop-2026-12-24.sql
printf "INSERT INTO orders VALUES (2, 'PAID');\n" > shop/backup/shop-2026-12-28.sql
truncate -s 1572864 shop/backup/shop-2026-12-28.sql

cat > shop/docs/guide.md <<'EOF'
# 운영 메모

- 로그 보관 기간: 7일
- 백업은 매일 03:00에 실행
EOF

printf 'draft: delete me\n' > shop/docs/draft.tmp
: > shop/docs/empty.txt
printf 'module.exports = { version: "1.0.0" };\n' > shop/node_modules/pkg/index.js
printf 'cache entry\n' > shop/.cache/build.tmp
```

파일마다 수정 시각을 정해 둡니다. `touch -t`는 `YYYYMMDDhhmm.ss` 형식이고, 심볼릭 링크의 시각은 `-h`를 붙입니다.

```bash
touch -t 202612282110.00 shop/app/main.py shop/app/__pycache__/main.cpython-312.pyc
touch -t 202612271430.00 shop/app/config.yaml
touch -t 202612261100.00 shop/app/static/app.js
touch -h -t 202612290855.00 shop/app/current.log
touch -t 202612290855.00 shop/logs/access.log
touch -t 202612281305.00 shop/logs/error.log
touch -t 202612200915.00 shop/logs/app-2026-12-20.log
touch -t 202612270915.00 shop/logs/app-2026-12-27.log
touch -t 202612240915.00 'shop/logs/notes with space.log'
touch -t 202611300915.00 shop/logs/archive/old-2026-11-30.log
touch -t 202612010915.00 shop/logs/archive/old-2026-12-01.log
touch -t 202612101620.00 shop/photos/IMG_0001.JPEG
touch -t 202612111005.00 shop/photos/IMG_0002.jpeg
touch -t 202612121840.00 'shop/photos/sunset photo.jpeg'
touch -t 202612240300.00 shop/backup/shop-2026-12-24.sql
touch -t 202612280300.00 shop/backup/shop-2026-12-28.sql
touch -t 202612151000.00 shop/docs/guide.md shop/docs/empty.txt
touch -t 202612290800.00 shop/docs/draft.tmp
touch -t 202611011200.00 shop/node_modules/pkg/index.js
touch -t 202612282200.00 shop/.cache/build.tmp
```

`-mtime`의 경계를 실험할 `age/` 폴더와 `-size` 경계용 `size/` 폴더도 만듭니다. `age/` 파일은 지금 시각 기준으로 23시간 30분 전부터 192시간 30분 전까지, 경계에서 30분씩 떨어뜨려 만들었습니다.

```bash
mkdir age size
for spec in a_23h30m:1410 b_24h30m:1470 c_47h30m:2850 d_48h30m:2910 \
            e_167h30m:10050 f_168h30m:10110 g_191h30m:11490 h_192h30m:11550; do
  name="${spec%%:*}"; minutes="${spec#*:}"
  : > "age/${name}"
  touch -d "${minutes} minutes ago" "age/${name}"
done

truncate -s 0       size/s0.bin
truncate -s 1       size/s1.bin
truncate -s 1048575 size/s_m1.bin
truncate -s 1048576 size/s_exact.bin
truncate -s 1048577 size/s_p1.bin
truncate -s 2097152 size/s_2m.bin
```

만들어진 `shop/` 구조를 확인합니다.

```bash
find shop | sort
```

```text
shop
shop/.cache
shop/.cache/build.tmp
shop/app
shop/app/__pycache__
shop/app/__pycache__/main.cpython-312.pyc
shop/app/config.yaml
shop/app/current.log
shop/app/main.py
shop/app/static
shop/app/static/app.js
shop/backup
shop/backup/shop-2026-12-24.sql
shop/backup/shop-2026-12-28.sql
shop/docs
shop/docs/draft.tmp
shop/docs/empty.txt
shop/docs/guide.md
shop/logs
shop/logs/access.log
shop/logs/app-2026-12-20.log
shop/logs/app-2026-12-27.log
shop/logs/archive
shop/logs/archive/old-2026-11-30.log
shop/logs/archive/old-2026-12-01.log
shop/logs/error.log
shop/logs/notes with space.log
shop/node_modules
shop/node_modules/pkg
shop/node_modules/pkg/index.js
shop/photos
shop/photos/IMG_0001.JPEG
shop/photos/IMG_0002.jpeg
shop/photos/sunset photo.jpeg
shop/tmp
```

`shop` 아래에는 디렉터리 13개, 일반 파일 21개, 심볼릭 링크(`app/current.log`) 1개가 있습니다. 숨김 폴더 `.cache`와 빈 폴더 `tmp`도 `find`가 빠짐없이 보여 줍니다.

## 3장. 자주 쓰는 find 조건

### 3.1 이름으로 찾기 — -name·-iname·-path

가장 자주 쓰는 조건입니다. `-name`은 경로의 마지막 이름(베이스 이름)만 보고 매칭합니다.

```bash
find shop -type f -name '*.log' | sort
```

```text
shop/logs/access.log
shop/logs/app-2026-12-20.log
shop/logs/app-2026-12-27.log
shop/logs/archive/old-2026-11-30.log
shop/logs/archive/old-2026-12-01.log
shop/logs/error.log
shop/logs/notes with space.log
```

대소문자를 무시하려면 `-iname`입니다. 아래처럼 확장자가 대문자인 `IMG_0001.JPEG`는 `-name '*.jpeg'`에 걸리지 않습니다.

```bash
echo '[-name]';  find shop -type f -name '*.jpeg' | sort
echo '[-iname]'; find shop -type f -iname '*.jpeg' | sort
```

```text
[-name]
shop/photos/IMG_0002.jpeg
shop/photos/sunset photo.jpeg
[-iname]
shop/photos/IMG_0001.JPEG
shop/photos/IMG_0002.jpeg
shop/photos/sunset photo.jpeg
```

`-path`는 전체 경로에 패턴을 매칭합니다. 패턴의 `*`가 `/`도 넘어가므로 폴더 단위로 거를 때 편합니다.

```bash
find shop -path '*/archive/*' -type f | sort
```

```text
shop/logs/archive/old-2026-11-30.log
shop/logs/archive/old-2026-12-01.log
```

| 조건 | 매칭 대상 | 예 | 주의 |
|---|---|---|---|
| `-name 패턴` | 마지막 이름 | `-name '*.log'` | 패턴에 `/`를 넣으면 아무것도 매칭 안 됨 |
| `-iname 패턴` | 마지막 이름(대소문자 무시) | `-iname '*.jpeg'` | 조건 비교에서만 대소문자를 무시 |
| `-path 패턴` | 시작 경로를 포함한 전체 경로 | `-path '*/archive/*'` | `*`가 `/`를 넘음 |
| `-ipath 패턴` | 전체 경로(대소문자 무시) | `-ipath '*/photos/*'` | GNU find 확장 |
| `-regex 패턴` | 전체 경로(정규식) | `-regex '.*/[0-9]+\.log'` | GNU find 기준 전체 경로 매칭, `-regextype`로 문법 선택 |

패턴은 반드시 따옴표로 감쌉니다. 셸이 먼저 `*.log`를 현재 폴더의 파일 목록으로 펼쳐 버리면 `find`가 엉뚱한 인자를 받습니다(9장에서 실제 오류를 재현합니다).

### 3.2 종류와 깊이 — -type·-maxdepth·-mindepth

`-type`으로 파일 종류를 고릅니다. 값은 `f`(일반 파일), `d`(디렉터리), `l`(심볼릭 링크), `s`(소켓), `p`(FIFO), `b`/`c`(블록/문자 장치)입니다. 심볼릭 링크는 기본적으로 링크 자체를 보여 주고, 링크가 가리키는 대상은 `%l`로 출력할 수 있습니다.

```bash
find shop -type l -printf '%p -> %l\n'
```

```text
shop/app/current.log -> ../logs/access.log
```

깊이는 `-maxdepth`(최대 깊이)와 `-mindepth`(최소 깊이)로 제한합니다. 경로 바로 아래(`shop` 자신)가 깊이 0입니다.

```bash
echo '[maxdepth 1]'; find shop -maxdepth 1 | sort
echo '[mindepth 2 maxdepth 2, 디렉터리]'; find shop -mindepth 2 -maxdepth 2 -type d | sort
```

```text
[maxdepth 1]
shop
shop/.cache
shop/app
shop/backup
shop/docs
shop/logs
shop/node_modules
shop/photos
shop/tmp
[mindepth 2 maxdepth 2, 디렉터리]
shop/app/__pycache__
shop/app/static
shop/logs/archive
shop/node_modules/pkg
```

시작 경로는 여러 개를 나란히 줄 수 있습니다.

```bash
find shop/logs/archive shop/backup -type f | sort
```

```text
shop/backup/shop-2026-12-24.sql
shop/backup/shop-2026-12-28.sql
shop/logs/archive/old-2026-11-30.log
shop/logs/archive/old-2026-12-01.log
```

### 3.3 시간 조건 — -mtime·-mmin·-newer·-newermt

`-mtime n`은 수정 시각이 지금부터 n×24시간 전인지 찾습니다. 정확한 비교가 아니라 **24시간 단위로 버린 일수**로 비교하고, `+n`은 그보다 **큼**, `-n`은 **작음**, 그리고 `n`만 쓰면 **정확히 같음**입니다. GNU find 매뉴얼에도 "`-atime +1`에 걸리려면 파일이 적어도 이틀 전에 접근돼야 한다"고 적혀 있습니다.

`age/` 폴더로 경계를 직접 확인합니다.

```bash
for expr in '-mtime 0' '-mtime 1' '-mtime 2' '-mtime -1' '-mtime +6' '-mtime +7'; do
  printf '%-10s | ' "$expr"
  find age -type f $expr -printf '%f\n' | sort | paste -sd ' ' -
done
```

```text
-mtime 0   | a_23h30m
-mtime 1   | b_24h30m c_47h30m
-mtime 2   | d_48h30m
-mtime -1  | a_23h30m
-mtime +6  | f_168h30m g_191h30m h_192h30m
-mtime +7  | h_192h30m
```

| 파일 이름 | 지금부터 지난 시간 | 버림 일수 | 일치하는 조건 |
|---|---|---|---|
| `a_23h30m` | 23시간 30분 | 0 | `-mtime 0`, `-mtime -1` |
| `b_24h30m` | 24시간 30분 | 1 | `-mtime 1`, `-mtime +0` |
| `c_47h30m` | 47시간 30분 | 1 | `-mtime 1`, `-mtime +0` |
| `d_48h30m` | 48시간 30분 | 2 | `-mtime 2` |
| `e_167h30m` | 167시간 30분(약 6.98일) | 6 | `-mtime 6` |
| `f_168h30m` | 168시간 30분(약 7.02일) | 7 | `-mtime 7`, `-mtime +6` |
| `g_191h30m` | 191시간 30분(약 7.98일) | 7 | `-mtime 7`, `-mtime +6` |
| `h_192h30m` | 192시간 30분(약 8.02일) | 8 | `-mtime 8`, `-mtime +7` |

그래서 **"7일 지난 파일"을 `-mtime +7`로 찾으면 실제로는 8일(192시간) 이상 된 파일만 걸립니다.** 위 실행에서도 `-mtime +7`에는 8.02일 된 `h_192h30m` 하나만, `-mtime +6`에는 7일대인 `f`, `g`와 8일대 `h`가 함께 걸렸습니다. 정리하면 **7일 이상(7일째 포함)은 `-mtime +6`, 8일 이상은 `-mtime +7`**입니다. 분 단위로 정확히 자르려면 `-mmin +10080`(7일=10,080분)처럼 씁니다. 정책 문장("보관 기간 7일, 7일을 넘긴 파일 삭제")을 먼저 글로 적어 두고 표와 대조하는 게 실수를 줄입니다.

같은 규칙의 분 단위 버전이 `-mmin`, 접근 시각은 `-atime`/`-amin`, inode 변경 시각은 `-ctime`/`-cmin`입니다. `-daystart`를 쓰면 기준을 "지금"이 아니라 "오늘 00:00"으로 바꿉니다.

특정 파일보다 새것을 찾을 때는 `-newer 기준파일`, 날짜 문자열로 비교할 때는 `-newermt`를 씁니다.

```bash
find shop/logs -type f -newer shop/logs/app-2026-12-20.log | sort
```

```text
shop/logs/access.log
shop/logs/app-2026-12-27.log
shop/logs/error.log
shop/logs/notes with space.log
```

`-newermt`는 GNU date가 이해하는 날짜 문자열을 받으므로, 구간 검색은 `! -newermt`(또는 `-not -newermt`)와 조합합니다.

```bash
find shop/logs -type f -newermt '2026-12-05' ! -newermt '2026-12-25' \
  -printf '%TY-%Tm-%Td %TH:%TM  %p\n' | sort
```

```text
2026-12-20 09:15  shop/logs/app-2026-12-20.log
2026-12-24 09:15  shop/logs/notes with space.log
```

### 3.4 크기와 빈 항목 — -size·-empty

`-size`도 경계 규칙이 있습니다. 파일 크기를 지정한 단위로 **올림**해서 비교합니다. 단위는 기본이 512바이트 블록(`b`)이고, `c`(1바이트), `w`(2바이트), `k`(1,024바이트), `M`(1,048,576바이트), `G`(1,073,741,824바이트)를 붙일 수 있습니다.

```bash
for expr in '-size 1M' '-size +1M' '-size -1M' '-size +0' '-size -1048576c' '-empty'; do
  printf '%-17s | ' "$expr"
  find size -type f $expr -printf '%f\n' | sort | paste -sd ' ' -
done
```

```text
-size 1M          | s1.bin s_exact.bin s_m1.bin
-size +1M         | s_2m.bin s_p1.bin
-size -1M         | s0.bin
-size +0          | s1.bin s_2m.bin s_exact.bin s_m1.bin s_p1.bin
-size -1048576c   | s0.bin s1.bin s_m1.bin
-empty            | s0.bin
```

| 파일 | 크기(바이트) | `-size 1M` | `-size +1M` | `-size -1M` | `-size -1048576c` |
|---|---|---|---|---|---|
| `s0.bin` | 0 | 아니오 | 아니오 | 예 | 예 |
| `s1.bin` | 1 | 예 | 아니오 | 아니오 | 예 |
| `s_m1.bin` | 1,048,575 | 예 | 아니오 | 아니오 | 예 |
| `s_exact.bin` | 1,048,576 | 예 | 아니오 | 아니오 | 아니오 |
| `s_p1.bin` | 1,048,577 | 아니오 | 예 | 아니오 | 아니오 |
| `s_2m.bin` | 2,097,152 | 아니오 | 예 | 아니오 | 아니오 |

정리하면 이렇습니다.

- `-size 1M`은 1바이트 파일도 "1MiB로 올림"되어 걸립니다(1바이트 이상 1,048,576바이트 이하). 특정 크기 경계를 정확히 자를 때는 `c` 단위를 쓰는 게 안전합니다.
- `-size +1M`은 1,048,577바이트 이상, `-size -1M`은 0바이트뿐입니다.
- "1MiB 미만"(0바이트 포함)을 찾으려면 `-size -1048576c`, "비어 있지 않은 파일"은 `-size +0`입니다.
- 빈 파일·빈 디렉터리는 `-empty`가 정확합니다. 실습 `shop`에서도 빈 파일 `docs/empty.txt`와 빈 폴더 `tmp`가 걸립니다.

```bash
find shop -empty | sort
```

```text
shop/docs/empty.txt
shop/tmp
```

그 밖에 자주 쓰는 조건은 아래 표와 같습니다.

| 조건 | 뜻 | 예 |
|---|---|---|
| `-perm -u+w` | 사용자 쓰기 권한이 있는 파일(비트 포함) | `find . -type f -perm -u+w` |
| `-perm 644` | 권한이 정확히 644인 파일 | `find . -type f -perm 0644` |
| `-user`, `-group` | 소유자·그룹 | `find . -user "$USER"` |
| `-readable`, `-writable`, `-executable` | 현재 사용자가 읽기·쓰기·실행 가능 | `find . -type f -writable` |
| `-xdev` | 다른 파일 시스템으로 넘어가지 않음 | `find / -xdev -size +100M` |
| `-links n` | 하드 링크 개수 | `find . -type f -links +1` |

### 3.5 조건 조합 — AND·OR·NOT과 괄호

조건을 나란히 쓰면 AND, `-o`는 OR, `!`(또는 `-not`)는 NOT입니다. 우선순위는 괄호 → `!` → `-a`(생략 포함) → `-o` 순이고, 셸에 괄호가 특수문자이므로 `\(` `\)`로 이스케이프합니다.

```bash
find shop -type f \( -name '*.log' -o -name '*.tmp' \) | sort
```

```text
shop/.cache/build.tmp
shop/docs/draft.tmp
shop/logs/access.log
shop/logs/app-2026-12-20.log
shop/logs/app-2026-12-27.log
shop/logs/archive/old-2026-11-30.log
shop/logs/archive/old-2026-12-01.log
shop/logs/error.log
shop/logs/notes with space.log
```


```bash
find shop -type f -name '*.log' -not -path '*/archive/*' | sort
```

```text
shop/logs/access.log
shop/logs/app-2026-12-20.log
shop/logs/app-2026-12-27.log
shop/logs/error.log
shop/logs/notes with space.log
```

### 3.6 특정 폴더 빼고 찾기 — -prune

`node_modules`처럼 안을 뒤질 필요가 없는 폴더는 `-prune`으로 건너뜁니다. `-prune`은 디렉터리에 맞으면 그 하위로 내려가지 않도록 잘라 주는 동작입니다.

```bash
echo '[전체]'; find shop -type f -name '*.js' | sort
echo '[-prune]'; find shop -path '*/node_modules' -prune -o -type f -name '*.js' -print | sort
```

```text
[전체]
shop/app/static/app.js
shop/node_modules/pkg/index.js
[-prune]
shop/app/static/app.js
```

`-path '*/node_modules' -prune`까지가 왼쪽 가지이고 `-o` 오른쪽에는 "폴더를 뺀 나머지에서 `*.js` 파일"을 씁니다. 오른쪽 끝에 `-print`를 꼭 붙여야 하는 이유는 9.5절에서 실제로 보여 드립니다(오른쪽에 `-print`가 없으면 `node_modules` 폴더 자체도 출력됩니다).

## 4장. 결과를 원하는 모양으로 출력하기

기본 출력(`-print`)은 경로를 한 줄에 하나씩 냅니다. 날짜·크기·권한을 함께 보고 싶으면 `-printf`가 편하고, 파일명에 공백·줄바꿈이 있을 때 다른 명령으로 넘기려면 `-print0`을 씁니다.

| 지정자 | 출력 | 예 |
|---|---|---|
| `%p` | 시작 경로를 포함한 경로 | `shop/logs/error.log` |
| `%P` | 시작 경로를 뺀 경로 | `logs/error.log` |
| `%f` | 마지막 이름(베이스 이름) | `error.log` |
| `%h` | 폴더 경로 | `shop/logs` |
| `%s` | 크기(바이트) | `102` |
| `%m` | 권한(8진수) | `644` |
| `%y` | 종류(`f`, `d`, `l` 등) | `f` |
| `%l` | 심볼릭 링크 대상 | `../logs/access.log` |
| `%TY-%Tm-%Td %TH:%TM` | 수정 시각(연-월-일 시:분) | `2026-12-28 13:05` |

`-printf`는 기본적으로 줄바꿈을 붙이지 않으므로 끝에 `\n`을 직접 넣습니다. 폭을 지정할 때는 `%8s`처럼 씁니다.

```bash
find shop/logs -maxdepth 1 -type f -printf '%TY-%Tm-%Td %TH:%TM %8s %p\n' | sort
```

```text
2026-12-20 09:15       99 shop/logs/app-2026-12-20.log
2026-12-24 09:15       57 shop/logs/notes with space.log
2026-12-27 09:15       99 shop/logs/app-2026-12-27.log
2026-12-28 13:05      102 shop/logs/error.log
2026-12-29 08:55      229 shop/logs/access.log
```

여러 지정자를 조합하면 표처럼 보기 좋은 요약도 만들 수 있습니다.

```bash
find shop/logs -maxdepth 1 -type f -name 'error.log' \
  -printf '이름=%f\n폴더=%h\n크기=%s bytes\n권한=%m\n'
```

```text
이름=error.log
폴더=shop/logs
크기=102 bytes
권한=644
```

`-ls`는 `ls -l`과 비슷한 긴 목록(inode, 블록 수, 권한, 링크 수, 소유자, 그룹, 크기, 날짜, 경로)을 출력합니다. 다만 inode·블록 수는 실행 환경마다 달라지고 특수문자를 이스케이프해서 보여 주므로, 스크립트에서 가공할 때는 `-printf`가 다루기 쉽습니다.

`find`의 기본 출력 순서는 디렉터리 순회 순서이지 정렬 순서가 아닙니다. 결과를 비교하거나 파일로 저장할 때는 항상 `sort`를 붙이세요. NUL로 구분한 목록(`-print0`)은 `sort -z`로 정렬합니다.

## 5장. 찾은 파일에 작업 실행하기 — -exec와 -delete

### 5.1 -exec ... \; 와 -exec ... +

찾은 파일마다 명령을 실행할 때는 `-exec`를 씁니다. 끝마다 파일 이름이 대신 들어가는 `{}`를 쓰고, 명령의 끝은 `\;` 또는 `+`로 표시합니다.

```bash
echo '[-exec ... \;]'
find shop/logs -maxdepth 1 -type f -name '*.log' \
  -exec sh -c 'echo "인자 개수: $#"' _ {} \; | sort | uniq -c
echo '[-exec ... +]'
find shop/logs -maxdepth 1 -type f -name '*.log' \
  -exec sh -c 'echo "인자 개수: $#"' _ {} + | sort | uniq -c
```

```text
[-exec ... \;]
      5 인자 개수: 1
[-exec ... +]
      1 인자 개수: 5
```

`\;`는 파일마다 명령을 한 번씩(인자 1개), `+`는 가능한 만큼 한 명령에 인자를 모아(인자 5개) 실행합니다. 파일이 수천 개면 `\;`는 그만큼 프로세스를 띄우므로 느려집니다. 파일마다 결과를 따로 처리해야 하는 경우가 아니라면 `+`를, 그리고 셸 기능이 필요 없다면 `-exec 명령 {} +`를 쓰는 게 간단합니다.

| 형태 | 실행 횟수 | 안전성·특징 |
|---|---|---|
| `-exec 명령 {} \;` | 파일마다 1회 | 셸을 거치지 않아 공백·세미콜론이 안전. 파일 수만큼 프로세스 생성 |
| `-exec 명령 {} +` | 인자 한도까지 묶음 | `xargs`처럼 묶어 실행. `{}`는 반드시 마지막에 한 번만 |
| `-execdir 명령 {} +` | 파일이 있는 폴더별로 묶음 | 실행 위치가 파일이 있는 폴더, 대상은 `./파일` 형태 |
| `-ok 명령 {} \;` | 파일마다 확인 후 | 터미널에서 y를 입력해야 실행 |

`-exec`는 셸을 거치지 않으므로 리다이렉션(`>`), 파이프(`|`), 와일드카드 확장이 필요하면 `sh -c`를 부릅니다. 이때는 5.4절처럼 파일 이름을 **스크립트 글자 안에 넣지 말고** 인자로 넘겨야 합니다.

### 5.2 -execdir — 파일이 있는 폴더에서 실행

`-execdir`은 명령을 시작 폴더가 아니라 **파일이 들어 있는 폴더**에서 실행하고, 대상 경로를 `./이름` 형태로 넘깁니다. 경로가 바뀌는 중에도 안전한 방식이라 보안 관점에서 권장됩니다(GNU find 매뉴얼도 `-exec`보다 `-execdir`을 쓰라고 안내합니다). 단, `PATH`에 `.`이나 빈 항목이 들어 있으면 안 됩니다.

```bash
find shop/logs -maxdepth 1 -type f -name 'error.log' \
  -execdir sh -c 'echo "실행 위치: $(basename "$PWD") / 대상: $1"' _ {} \;
```

```text
실행 위치: logs / 대상: ./error.log
```

### 5.3 -delete — 미리보기 후 삭제

`-delete`는 찾은 파일·디렉터리를 지웁니다. `-delete`를 쓰면 자동으로 `-depth`(하위 항목을 먼저 처리)가 켜지고, 디렉터리는 비어 있을 때만 지워집니다. 그래서 `-type d -empty -delete`처럼 빈 폴더 정리에도 쓸 수 있습니다.

```bash
rm -rf delete-demo && mkdir -p delete-demo/nested
touch delete-demo/a.tmp delete-demo/nested/b.tmp delete-demo/keep.txt
echo '[미리보기]'
find delete-demo -type f -name '*.tmp' -print | sort
echo '[삭제 실행]'
find delete-demo -type f -name '*.tmp' -delete
echo '[남은 파일]'
find delete-demo -type f | sort
```

```text
[미리보기]
delete-demo/a.tmp
delete-demo/nested/b.tmp
[삭제 실행]
[남은 파일]
delete-demo/keep.txt
```

`-delete`는 표현식 안에서 **동작**이고, 동작이 먼저 오면 그 뒤 조건과 상관없이 모든 항목에 적용될 수 있습니다. GNU find 매뉴얼은 "`-delete`를 맨 앞에 두면 시작 경로 아래 전부를 지우게 된다"고 경고하며, 실제 삭제 전에는 `-print`(또는 `-depth -print`)로 테스트하라고 안내합니다. `-delete`는 `-depth`를 켜므로 `-prune`(하위로 내려가지 않기)과 함께 쓸 수 없습니다.

### 5.4 sh -c를 부를 때는 {}를 스크립트 안에 넣지 않기

`find ... -exec sh -c 'echo {}' \;`처럼 `{}`를 작은따옴표 안 스크립트 글자에 넣으면, find가 파일 이름을 글자 그대로 끼워 넣습니다. 파일 이름에 `'`가 있으면 셸 문법이 깨지고, 이름에 `; rm ...` 같은 내용이 있으면 명령이 섞일 수도 있습니다.

```bash
rm -rf quote-demo && mkdir quote-demo && touch "quote-demo/it's.txt"
echo '[잘못된 형태: {}를 스크립트 안에]'
find quote-demo -type f -exec sh -c 'echo {}' \; 2>&1; echo "exit=$?"
echo '[안전한 형태: "$1"로 받기]'
find quote-demo -type f -exec sh -c 'echo "$1"' _ {} \;
```

```text
[잘못된 형태: {}를 스크립트 안에]
sh: 1: Syntax error: Unterminated quoted string
exit=0
[안전한 형태: "$1"로 받기]
quote-demo/it's.txt
```

안전한 형태는 `sh -c '스크립트' _ {}`처럼 `_`(스크립트 이름 자리, `$0`)와 `{}`를 **별도 인자**로 넘기고 스크립트 안에서는 `"$1"`처럼 따옴표로 감싸 쓰는 것입니다. 이때 첫 실행의 `exit=0`은 find가 파일을 처리하는 데는 성공했다는 뜻이라 오류를 놓치기 쉽습니다. `+` 형태나 `xargs`는 명령이 실패하면 종료 코드가 달라지므로 함께 확인하는 습관이 좋습니다.

### 5.5 인자 한도(ARG_MAX)와 + 배치

운영체제는 하나의 명령에 넘길 수 있는 인자·환경 변수 총길이에 한도(`ARG_MAX`)를 둡니다. 이 환경에서는 약 2MB입니다.

```bash
getconf ARG_MAX
```

```text
2097152
```

`-exec ... +`와 `xargs`는 이 한도에 맞춰 명령줄을 자동으로 나눠 실행합니다. 파일이 수만 개여도 "Argument list too long" 오류 없이 처리되는 이유입니다. 반대로 셸에서 `gzip shop/logs/*.log`처럼 와일드카드로 한 번에 넘기면 파일 수에 따라 이 한도에 걸릴 수 있습니다.

## 6장. xargs 기초

`xargs`는 표준 입력에서 항목을 읽어 명령의 인자로 붙여 실행합니다. 기본 명령은 `echo`이고, 입력이 없으면 GNU xargs는 명령을 한 번 실행합니다.

```bash
printf 'one two\nthree\n' | xargs echo
printf '"hello world" ok\n' | xargs -n1 echo
```

```text
one two three
hello world
ok
```

기본 구분자는 공백과 줄바꿈이고, 작은따옴표·큰따옴표·백슬래시는 특별한 의미를 갖습니다. 그래서 짝이 맞지 않는 따옴표가 들어오면 오류로 멈춥니다.

```bash
printf "%s\n" "it's" | xargs echo; echo "exit=$?"
```

```text
xargs: unmatched single quote; by default quotes are special to xargs unless you use the -0 option
exit=1
```

| 옵션 | 뜻 | 예 |
|---|---|---|
| `-n N` | 명령 하나에 인자 N개씩 | `xargs -n 1 명령` |
| `-L N` | 명령 하나에 입력 줄 N개씩 | `xargs -L 2 명령` |
| `-I {}` | `{}`를 입력 항목으로 바꿔 한 항목마다 한 번 실행 | `xargs -I{} echo {}` |
| `-d 문자` | 문자로 구분(따옴표·역슬래시 무시) | `xargs -d '\n' -n1` |
| `-0` | NUL(`\0`)로 구분, 따옴표·역슬래시 무시 | `xargs -0 -n1` |
| `-P N` | 동시에 N개 프로세스 | `xargs -P 4 -n 1` |
| `-r` | 입력이 없으면 실행하지 않음 | `xargs -0 -r gzip` |
| `-t` | 실행할 명령줄을 먼저 출력(표준 오류) | `xargs -t -n1 wc -c` |

`-n`은 **인자 개수**, `-L`은 **줄 개수** 기준입니다. 줄 하나에 단어가 두 개 있으면 결과가 달라집니다.

```bash
printf 'a b\nc d\ne f\n' | xargs -n2 echo
echo '---'
printf 'a b\nc d\ne f\n' | xargs -L2 echo
```

```text
a b
c d
e f
---
a b c d
e f
```

`-I`는 `-L 1`을 포함하도록 동작하며 `{}` 자리를 입력 항목으로 바꿉니다. 경로에 공백이 있어 줄바꿈으로 구분된 목록은 `-d '\n'`, NUL로 구분된 목록은 `-0`을 씁니다.

```bash
printf 'a\nb\n' | xargs -I{} echo "file: {}"
printf 'with space.txt\nplain.txt\n' | xargs -d '\n' -n1 echo
printf 'with space\0plain\0' | xargs -0 -n1 echo
```

```text
file: a
file: b
with space.txt
plain.txt
with space
plain
```

`-t`는 실행 전에 명령줄을 표준 오류로 보여 줘서 디버깅에 유용합니다.

```bash
printf 'shop/logs/error.log\n' | xargs -t -n1 wc -c
```

```text
wc -c shop/logs/error.log
102 shop/logs/error.log
```

입력이 비었을 때 GNU xargs는 명령을 한 번 실행합니다. 스크립트에서는 `-r`(`--no-run-if-empty`)을 붙여 실행되지 않게 하는 게 안전합니다.

```bash
echo '[-r 없음]'; printf '' | xargs echo "명령 실행됨"
echo '[-r 있음]'; printf '' | xargs -r echo "명령 실행됨"
```

```text
[-r 없음]
명령 실행됨
[-r 있음]
```

xargs의 종료 코드는 실행한 명령이 실패하면 그대로 0이 아니게 바뀝니다. 스크립트에서 `if ! ...; then`으로 오류를 잡으려면 아래 값을 알아 두세요.

```bash
printf 'a\nb\n' | xargs -n1 false; echo "exit=$?"
printf 'a\n' | xargs -n1 sh -c 'exit 255'; echo "exit=$?"
printf 'a\n' | xargs not-a-command-xyz; echo "exit=$?"
```

```text
exit=123
xargs: sh: exited with status 255; aborting
exit=124
xargs: not-a-command-xyz: No such file or directory
exit=127
```

| 종료 코드 | 의미(GNU xargs 매뉴얼) |
|---|---|
| 0 | 성공 |
| 123 | 실행한 명령이 0도 255도 아닌 상태로 실패 |
| 124 | 명령이 255로 종료되어 즉시 중단 |
| 125 | 명령이 시그널로 죽음 |
| 126 | 명령을 실행할 수 없음 |
| 127 | 명령을 찾을 수 없음 |
| 1 | 그 밖의 오류(따옴표 불일치 등) |

`-P`로 병렬 실행을 할 수 있습니다. `-n 1`처럼 한 번에 실행할 단위를 정하지 않으면 `-P`를 줘도 명령이 한 번만 실행되므로 함께 씁니다.

```bash
for p in 1 3 6; do
  t0=$(date +%s%N)
  printf '%s\n' 1 2 3 4 5 6 | xargs -n1 -P"$p" sh -c 'sleep 0.2'
  t1=$(date +%s%N)
  awk -v p="$p" -v ns="$((t1 - t0))" 'BEGIN { printf "-P%s: %.1f초\n", p, ns / 1e9 }'
done
```

```text
-P1: 1.2초
-P3: 0.4초
-P6: 0.2초
```

같은 작업 6개를 `-P1`은 차례로(약 1.2초), `-P3`은 3개씩(약 0.4초), `-P6`은 전부 동시에(약 0.2초) 실행합니다. 실행 시점에 따라 소수 첫째 자리는 조금 달라질 수 있습니다. 병렬 실행은 **출력 순서가 보장되지 않으므로** 순서가 중요하면 사용하지 말고, 파일별 결과를 따로 쓰는 작업에만 쓰는 게 안전합니다.

## 7장. find와 xargs를 안전하게 잇기

### 7.1 파일명 함정 확인용 폴더 만들기

공백·따옴표·세미콜론·줄바꿈이 든 파일을 일부러 만듭니다. 마지막 파일은 bash의 `$'...'` 문법으로 이름에 실제 줄바꿈을 넣었습니다.

```bash
rm -rf names names-bad names-good
mkdir names
printf 'alpha\n' > names/normal.txt
printf 'beta\ngamma\n' > 'names/with space.txt'
printf 'delta\n' > "names/quote's.txt"
printf 'eps\n' > 'names/semi;colon.txt'
printf 'zeta\n' > 'names/-dash.txt'
printf 'eta\ntheta\n' > $'names/line1\nline2.txt'
cp -a names names-bad
cp -a names names-good
```

### 7.2 기본 파이프는 공백에서 갈라진다

```bash
echo '[기본 파이프]'
find names -type f \( -name 'normal.txt' -o -name 'with space.txt' \) | sort | xargs -n1 echo
echo '[-print0 | xargs -0]'
find names -type f \( -name 'normal.txt' -o -name 'with space.txt' \) -print0 | sort -z | xargs -0 -n1 echo
```

```text
[기본 파이프]
names/normal.txt
names/with
space.txt
[-print0 | xargs -0]
names/normal.txt
names/with space.txt
```

`with space.txt`가 `with`와 `space.txt` 두 인자로 쪼개졌습니다. `find`의 `-print0`은 경로마다 줄바꿈 대신 NUL(`\0`)을 붙이고, `xargs -0`은 NUL을 구분자로만 봅니다. 중간에 정렬이 필요하면 `sort -z`를 씁니다.

### 7.3 전체 비교 — 특수문자 파일 6개를 gzip으로

같은 폴더를 복사해 기본 파이프와 `-print0 | xargs -0`으로 각각 압축해 봅니다. 결과 개수는 파일명에 줄바꿈이 있어도 정확히 세려고 `-print0 | tr -cd '\0' | wc -c`를 씁니다.

```bash
echo '[기본 파이프]'
find names-bad -type f -name '*.txt' | sort | xargs -n1 gzip 2>&1; echo "exit=$?"
printf '압축된 .gz: '; find names-bad -type f -name '*.txt.gz' -print0 | tr -cd '\0' | wc -c
printf '남은 .txt: '; find names-bad -type f -name '*.txt' -print0 | tr -cd '\0' | wc -c
echo '[-print0 | xargs -0]'
find names-good -type f -name '*.txt' -print0 | sort -z | xargs -0 -n1 gzip 2>&1; echo "exit=$?"
printf '압축된 .gz: '; find names-good -type f -name '*.txt.gz' -print0 | tr -cd '\0' | wc -c
printf '남은 .txt: '; find names-good -type f -name '*.txt' -print0 | tr -cd '\0' | wc -c
```

```text
[기본 파이프]
gzip: line2.txt: No such file or directory
gzip: names-bad/line1: No such file or directory
xargs: unmatched single quote; by default quotes are special to xargs unless you use the -0 option
exit=123
압축된 .gz: 2
남은 .txt: 4
[-print0 | xargs -0]
exit=0
압축된 .gz: 6
남은 .txt: 0
```

기본 파이프는 줄바꿈이 든 파일이 두 조각(`names-bad/line1`, `line2.txt`)으로 쪼개져 gzip 오류가 났고, 따옴표가 든 파일에서 xargs가 멈춰 **6개 중 2개만**(`-dash.txt`, `normal.txt`) 압축하고 4개를 남겼습니다. 반면 `-print0 | xargs -0`은 exit=0으로 6개 모두 압축했습니다.

`find | wc -l`로 파일 수를 세면 어떻게 될까요? 줄바꿈이 든 파일 이름은 한 파일인데 두 줄로 세집니다.

```bash
printf 'find | wc -l:        '; find names -type f | wc -l
printf 'print0 | tr | wc -c:  '; find names -type f -print0 | tr -cd '\0' | wc -c
```

```text
find | wc -l:        7
print0 | tr | wc -c:  6
```

### 7.4 xargs는 셸을 거치지 않는다

xargs는 명령을 셸(`sh -c`)이 아니라 직접 실행(execvp)합니다. 그래서 인자 안의 `;`나 `$(...)`도 그대로 글자로 전달됩니다.

```bash
printf '%s\0' 'report; rm -rf ~' 'plain.txt' | xargs -0 -n1 echo
```

```text
report; rm -rf ~
plain.txt
```

이 안전함은 `xargs`가 명령에 인자를 **직접** 넘길 때만 유지됩니다. `xargs -I{} sh -c '... {} ...'`처럼 셸을 부르면서 `{}`를 스크립트 글자 안에 넣으면 다시 셸이 해석하므로, 5.4절처럼 `sh -c '...' _ {}` 형태로 인자로 넘겨야 합니다.

## 8장. 실전 예제

### 8.1 오래된 로그를 찾아 압축하는 스크립트

7일을 넘긴 `*.log` 파일을 찾아 gzip으로 묶는 스크립트를 만듭니다. 먼저 미리보기(`--dry-run`)로 대상을 확인하고, `--apply`를 줬을 때만 실제로 압축합니다.

```bash
cat > cleanup_logs.sh <<'EOF'
#!/usr/bin/env bash
# 오래된 *.log 파일을 찾아 미리보기(--dry-run) 또는 gzip 압축(--apply)한다.
set -euo pipefail

TARGET="${1:-shop/logs}"
DAYS="${2:-7}"
MODE="${3:---dry-run}"

mapfile -d '' FILES < <(find "$TARGET" -type f -name '*.log' -mtime "+$DAYS" -print0 | sort -z)
echo "대상 파일: ${#FILES[@]}개 (${TARGET}, ${DAYS}일 초과)"

case "$MODE" in
  --dry-run)
    if ((${#FILES[@]} > 0)); then
      printf '  [미리보기] %s\n' "${FILES[@]}"
    fi
    ;;
  --apply)
    if ((${#FILES[@]} > 0)); then
      printf '%s\0' "${FILES[@]}" | xargs -0 -r gzip -v
    else
      echo "압축할 파일이 없습니다."
    fi
    ;;
  *)
    echo "사용법: $0 [대상폴더] [일수] [--dry-run|--apply]" >&2
    exit 2
    ;;
esac
EOF
chmod +x cleanup_logs.sh
```

실습에서는 원본 `shop/logs`를 건드리지 않도록 복사본 `cleanup-demo`에서 실행합니다.

```bash
rm -rf cleanup-demo && cp -a shop/logs cleanup-demo
echo '[미리보기]'; bash cleanup_logs.sh cleanup-demo 7 --dry-run
echo '[압축 실행]'; bash cleanup_logs.sh cleanup-demo 7 --apply 2>&1
echo '[다시 실행]'; bash cleanup_logs.sh cleanup-demo 7 --apply 2>&1
```

```text
[미리보기]
대상 파일: 3개 (cleanup-demo, 7일 초과)
  [미리보기] cleanup-demo/app-2026-12-20.log
  [미리보기] cleanup-demo/archive/old-2026-11-30.log
  [미리보기] cleanup-demo/archive/old-2026-12-01.log
[압축 실행]
대상 파일: 3개 (cleanup-demo, 7일 초과)
cleanup-demo/app-2026-12-20.log:	 20.2% -- replaced with cleanup-demo/app-2026-12-20.log.gz
cleanup-demo/archive/old-2026-11-30.log:	 -5.9% -- replaced with cleanup-demo/archive/old-2026-11-30.log.gz
cleanup-demo/archive/old-2026-12-01.log:	 -5.9% -- replaced with cleanup-demo/archive/old-2026-12-01.log.gz
[다시 실행]
대상 파일: 0개 (cleanup-demo, 7일 초과)
압축할 파일이 없습니다.
```

- `find`의 결과를 `-print0`으로 보내고 `mapfile -d ''`로 NUL 단위 그대로 받기 때문에 공백이 든 `notes with space.log`도 안전합니다.
- 압축할 때는 `printf '%s\0'`으로 다시 NUL 목록을 만들어 `xargs -0 -r gzip -v`에 넘깁니다. 파일이 없으면 `-r` 덕분에 gzip을 실행하지 않습니다.
- `gzip -v`의 압축률이 작은 파일에서 `-5.9%`처럼 **음수**로 나오는 것은 gzip 헤더가 붙어 파일이 오히려 커졌다는 뜻입니다. 작은 로그는 압축해도 이득이 거의 없으니 그대로 두거나 삭제하는 편이 낫습니다.
- `-mtime +7`은 8일 이상(7일을 온전히 넘긴 날)인 파일을 고릅니다. 정책이 "7일 보관 후 삭제"라면 보통 이 값이 맞고, "7일째부터"라면 `+6`으로 조정하세요.
- 매일 돌릴 때는 [crontab 문제 해결](/linux/crontab-troubleshooting-log-path-guide/) 글처럼 절대 경로와 로그 출력을 챙기고, 데몬으로 돌릴 거라면 [systemd 서비스](/linux/linux-systemd-service/)로 등록하는 방법도 있습니다.

### 8.2 사진 확장자 일괄 변경 — .jpeg를 .jpg로

`xargs -0 -I{} sh -c '...' _ {}` 패턴으로 이름을 바꿉니다. `$1`에 파일 경로가 들어오므로 공백이 있어도 안전합니다.

```bash
rm -rf rename-demo && cp -a shop/photos rename-demo
find rename-demo -type f -name '*.jpeg' -print0 | sort -z | \
  xargs -0 -I{} sh -c 'mv -- "$1" "${1%.jpeg}.jpg"' _ {}
find rename-demo -type f | sort
```

```text
rename-demo/IMG_0001.JPEG
rename-demo/IMG_0002.jpg
rename-demo/sunset photo.jpg
```

대문자 `.JPEG`는 `-name '*.jpeg'`에 걸리지 않아 `IMG_0001.JPEG`가 남았습니다. 대소문자를 함께 처리하려면 `-iname '*.jpeg'`와 대괄호 패턴 `${f%.[jJ][pP][eE][gG]}`을 쓰고, 파일 목록이 아주 많지 않으면 `while IFS= read -r -d ''`도 깔끔합니다.

```bash
rm -rf rename-demo2 && cp -a shop/photos rename-demo2
while IFS= read -r -d '' f; do
  mv -- "$f" "${f%.[jJ][pP][eE][gG]}.jpg"
done < <(find rename-demo2 -type f -iname '*.jpeg' -print0)
find rename-demo2 -type f | sort
```

```text
rename-demo2/IMG_0001.jpg
rename-demo2/IMG_0002.jpg
rename-demo2/sunset photo.jpg
```

### 8.3 용량 큰 파일 찾기 — 디스크 점검

`-printf '%s\t%p\n'`로 크기와 경로를 뽑아 `sort -nr`로 내림차순 정렬하면 끝입니다.

```bash
find shop -type f -size +1M -printf '%s\t%p\n' | sort -nr
echo '--- 보기 좋게 ---'
find shop -type f -size +1M -printf '%s\t%p\n' | sort -nr | \
  awk -F'\t' '{ printf "%7.2f MB  %s\n", $1 / 1048576, $2 }'
```

```text
1572864	shop/backup/shop-2026-12-28.sql
1258291	shop/backup/shop-2026-12-24.sql
--- 보기 좋게 ---
   1.50 MB  shop/backup/shop-2026-12-28.sql
   1.20 MB  shop/backup/shop-2026-12-24.sql
```

서버 전체를 점검할 때는 `find / -xdev -type f -size +100M`처럼 `-xdev`를 붙여 다른 파일 시스템(`/proc`, USB 등)으로 넘어가지 않게 하고, 권한 없는 폴더의 오류는 `2>/dev/null`로 정석적으로 버립니다.

### 8.4 빈 폴더 찾기

```bash
find shop -type d -empty -print
```

```text
shop/tmp
```

빈 폴더는 `-delete`로 지울 수 있습니다. `-delete`가 `-depth`를 켜므로 하위 빈 폴더부터 지워져 상위 폴더까지 연쇄적으로 정리됩니다. 실제 실행 전에는 같은 명령에 `-print`만 붙여 대상을 확인하세요.

## 9장. 자주 겪는 오류와 함정

### 9.1 따옴표 없는 패턴 — paths must precede expression

```bash
rm -rf glob-demo && mkdir glob-demo
touch glob-demo/a.txt glob-demo/b.txt glob-demo/c.txt
```


```bash
( cd glob-demo && find . -name *.txt; echo "exit=$?" )
```

```text
find: paths must precede expression: `b.txt'
find: possible unquoted pattern after predicate `-name'?
exit=1
```

셸이 `*.txt`를 `./a.txt ./b.txt ./c.txt`로 먼저 펼쳐 `-name` 뒤에 경로가 여러 개 붙은 상태가 됩니다. 패턴은 `-name '*.txt'`처럼 따옴표로 감싸야 합니다.

### 9.2 조건 오타와 인자 누락

```bash
find glob-demo -foo; echo "exit=$?"
find glob-demo -name; echo "exit=$?"
find glob-demo -size 10x; echo "exit=$?"
```

```text
find: unknown predicate `-foo'
exit=1
find: missing argument to `-name'
exit=1
find: invalid -size type `x'
exit=1
```

`find`는 알 수 없는 조건·빠진 인자·잘못된 단위를 만나면 0이 아닌 종료 코드로 멈춥니다. 스크립트에서는 `find ... || echo 실패`처럼 종료 코드를 꼭 확인하세요.

### 9.3 Permission denied

읽을 권한이 없는 폴더를 일부러 만들어 재현합니다.

```bash
rm -rf locked && mkdir locked && touch locked/secret.txt && chmod 000 locked
find locked -type f; echo "exit=$?"
chmod 755 locked && rm -rf locked
```

```text
find: ‘locked’: Permission denied
exit=1
```

`find: ‘locked’: Permission denied`는 해당 폴더에 들어갈 수 없다는 뜻이고, find 종료 코드는 0이 아니게 됩니다. 전체 검색에서 권한 오류는 `2>/dev/null`로 분리하고, 특정 폴더를 빼려면 3.6절의 `-prune`을 씁니다. `sudo find`로 무조건 뚫기보다는 필요한 권한만 부여하는 게 안전합니다.

### 9.4 -o 우선순위와 -delete — 괄호 필수

`-a`(AND)가 `-o`(OR)보다 우선하므로, 괄호 없이 `-o`와 `-delete`를 섞으면 의도하지 않은 부분만 지워집니다.

```bash
rm -rf trap && mkdir trap && touch trap/a.log trap/b.tmp trap/c.log trap/d.tmp
find trap -type f -name '*.log' -o -name '*.tmp' -delete
echo '[남은 파일]'; find trap -type f | sort
```

```text
[남은 파일]
trap/a.log
trap/c.log
```

위 명령은 `( -type f -a -name '*.log' ) -o ( -name '*.tmp' -a -delete )`로 해석되어 `.tmp`만 지워지고 `.log`는 남았습니다. 두 조건을 모두 지우려면 괄호를 써야 합니다.

```bash
rm -rf trap2 && mkdir trap2 && touch trap2/a.log trap2/b.tmp trap2/c.log trap2/d.tmp
find trap2 -type f \( -name '*.log' -o -name '*.tmp' \) -delete
printf '남은 파일: %s개\n' "$(find trap2 -type f | wc -l)"
```

```text
남은 파일: 0개
```

### 9.5 -prune 썼는데 폴더가 출력된다 — -print 누락

```bash
echo '[print 누락]'; find shop -path '*/node_modules' -prune -o -type f -name '*.js' | sort
echo '[print 포함]'; find shop -path '*/node_modules' -prune -o -type f -name '*.js' -print | sort
```

```text
[print 누락]
shop/app/static/app.js
shop/node_modules
[print 포함]
shop/app/static/app.js
```

`-prune`은 동작이지만 기본 `-print`를 막지 않습니다. 오른쪽에 `-print`가 있으면 "동작이 있는 표현식"이 되어 기본 `-print`가 꺼지고, 오른쪽 `-print`가 참인 항목만 나옵니다. 그래서 왼쪽의 `node_modules` 폴더는 출력에서 빠집니다.

### 9.6 한눈에 보는 함정 표

| 증상 | 원인 | 해결 |
|---|---|---|
| `paths must precede expression` | 셸이 `*.txt`를 먼저 펼침 | 패턴을 따옴표로 `-name '*.txt'` |
| `Permission denied` | 읽을 권한 없는 폴더 | `2>/dev/null`로 분리, `-prune`으로 건너뛰기 |
| `-mtime +7`에 7일 된 파일이 안 걸림 | 버린 일수 > 7(8일 이상) | 7일 이상은 `-mtime +6` |
| 1바이트 파일이 `-size 1M`에 걸림 | 단위 올림 | 바이트 경계는 `c` 단위 `-size -1048576c` |
| `-o ... -delete`가 일부만 지움 | AND가 OR보다 우선 | `\( ... \)`로 묶기 |
| `-prune` 썼는데 폴더 이름이 출력 | 오른쪽 `-print` 누락 | `-prune -o ... -print` |
| `-prune`과 `-delete`를 같이 씀 | `-delete`가 `-depth`를 켜서 `-prune` 무력 | 제외는 `-not -path` 조건으로 |
| `xargs: unmatched single quote` | 기본 구분자가 따옴표를 해석 | `-print0` → `xargs -0` |
| 공백 파일명이 두 인자로 쪼개짐 | 기본 구분자가 공백 | `-print0` → `xargs -0` |
| 입력이 없는데 xargs가 명령 실행 | GNU xargs 기본 동작 | `-r`(`--no-run-if-empty`) |
| `find ...` 결과를 `wc -l`로 셌는데 파일 수보다 큼 | 줄바꿈 파일명 | `-print0` → `tr -cd '\0'` → `wc -c` |
| `sh: Syntax error: Unterminated quoted string` | `{}`를 `sh -c` 스크립트 안에 넣음 | `sh -c '... "$1"' _ {}` |
| xargs 종료 코드 123 | 실행한 명령이 실패 | 명령 종료 코드 확인, `set -e` |
| `find: unknown predicate` | 오타·GNU가 아닌 옵션 | `find --help`, 버전 확인 |

macOS의 BSD `find`는 `-printf`처럼 GNU 확장이 없으므로, macOS에서 이 글의 명령을 쓸 때는 `stat -f`·`xargs`·`sed` 조합으로 바꾸거나 `brew install findutils`로 GNU `find`(`gfind`)를 설치해 쓰세요.

## 10장. 한 줄 치트시트와 마무리 체크리스트

### 10.1 자주 쓰는 find·xargs 한 줄 정리

```bash
# 이름·경로
find shop -type f -name '*.log'
find shop -type f -iname '*.jpeg'
find shop -path '*/archive/*' -type f

# 깊이·종류
find shop -maxdepth 1 -type d
find shop -type l -printf '%p -> %l\n'

# 시간
find age -type f -mtime +7                 # 8일 이상
find age -type f -mtime +6                 # 7일 이상
find shop/logs -type f -newer shop/logs/app-2026-12-20.log
find shop/logs -type f -newermt '2026-12-05' ! -newermt '2026-12-25'

# 크기·빈 항목
find size -type f -size +1M                # 1,048,577바이트 이상
find size -type f -size -1048576c          # 1MiB 미만(0바이트 포함)
find shop -empty

# 조건 조합·제외
find shop -type f \( -name '*.log' -o -name '*.tmp' \)
find shop -type f -name '*.log' -not -path '*/archive/*'
find shop -path '*/node_modules' -prune -o -type f -name '*.js' -print

# 출력
find shop/logs -maxdepth 1 -type f -printf '%TY-%Tm-%Td %TH:%TM %8s %p\n' | sort
find shop -type f -print0 | tr -cd '\0' | wc -c

# 실행·삭제
find shop/logs -type f -name '*.log' -exec 명령 {} +
find shop/logs -type f -name '*.log' -execdir 명령 {} \;
find delete-demo -type f -name '*.tmp' -print      # 미리보기
find delete-demo -type f -name '*.tmp' -delete     # 삭제

# find + xargs
find names -type f -name '*.txt' -print0 | sort -z | xargs -0 -r gzip -v
find names -type f -name '*.txt' -print0 | xargs -0 -n 1 -P 4 명령
find names -type f -name '*.txt' -print0 | xargs -0 -I{} sh -c '명령 "$1"' _ {}
```

### 10.2 마무리 점검표

1. 경로를 조건보다 먼저 쓰고, `*.log` 같은 패턴은 항상 따옴표로 감싼다.
2. 삭제·이동·덮어쓰기 전에는 같은 조건에 `-print`만 붙여 대상을 먼저 확인한다.
3. `-mtime +7`은 8일 이상, `-size +1M`은 1,048,577바이트 이상임을 기억한다(경계는 `age/`·`size/` 실험처럼 직접 확인).
4. `-o`를 쓰면 괄호 `\( ... \)`, `-prune`을 쓰면 오른쪽 끝에 `-print`를 붙인다.
5. 파일명에 공백·따옴표·줄바꿈이 가능하면 `-print0`과 `xargs -0`을 한 쌍으로 쓴다.
6. `xargs`에는 `-r`을 붙이고, 빈 파일 수는 `find ... -print0 | tr -cd '\0' | wc -c`로 센다.
7. `sh -c`를 부를 때는 `{}`를 스크립트 글자 안에 넣지 말고 `sh -c '... "$1"' _ {}`로 인자로 넘긴다.
8. 병렬(`-P`)은 순서가 보장되지 않으므로 출력 순서가 중요한 작업에는 쓰지 않는다.

`find`와 `xargs`는 옵션이 많아 보이지만, 실제로 자주 쓰는 것은 이름·시간·크기 조건과 `-print0`, `-exec`, `-delete` 정도입니다. 오늘 `age/`와 `size/` 폴더로 확인한 것처럼 "`+7`은 8일 이상", "`-size 1M`은 1MiB 이하" 같은 경계 규칙만 익혀 두어도 실수로 최근 로그를 지우는 일을 막을 수 있습니다. 실습처럼 복사본 폴더에서 먼저 연습해 보시고, 텍스트 가공이 이어지면 [sed와 awk 사용법](/linux/linux-sed-awk-text-processing-guide/), 주기 실행은 [crontab 문제 해결](/linux/crontab-troubleshooting-log-path-guide/) 글을 이어 보시면 좋습니다.

### 참고

- GNU findutils 4.10.0 `find(1)` 매뉴얼: https://man7.org/linux/man-pages/man1/find.1.html
- GNU findutils 4.10.0 `xargs(1)` 매뉴얼: https://man7.org/linux/man-pages/man1/xargs.1.html
- GNU Findutils 매뉴얼: https://www.gnu.org/software/findutils/manual/html_mono/find.html

