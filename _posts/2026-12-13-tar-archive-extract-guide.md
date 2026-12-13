---
layout: single
title: "리눅스 tar 압축 풀기와 만들기"
excerpt: "tar.gz를 풀고 만드는 법을 옵션 조합, 폴더 제외, 다른 경로에 풀기, 자주 나는 오류 해결까지 정리했습니다."
classes: wide
toc: true
date: 2026-12-13 09:16:04 +0900
categories: [Linux]
tags: [리눅스, 리눅스 명령어, 트러블슈팅]
---

> **한눈에 보기**
> 1. **풀기**: `tar -xzf 파일.tar.gz` — 다른 폴더에 풀려면 `-C 폴더` 를 붙입니다.
> 2. **만들기**: `tar -czf backup.tar.gz 폴더` — `-c` 묶기, `-z` gzip 압축, `-f` 파일 이름.
> 3. **확인**: `tar -tzf 파일.tar.gz` 로 풀기 전에 목록부터 봅니다.
> 4. **오류는 대부분 세 갈래**입니다. 압축 옵션과 파일 형식이 다름, `-f` 뒤의 이름 자리 실수, 아카이브 안의 경로와 내가 적은 경로가 다름.

```text
  원본 폴더                tar (묶기)                        gzip (압축)
  site/          →   site.tar  (권한·소유자·시각까지 보존)  →   site.tar.gz
  여러 파일               파일 하나로 묶음                        용량까지 줄임
```

안녕하세요! 오늘은 리눅스에서 파일을 주고받을 때 가장 자주 쓰는 **`tar` 명령**을 정리해 보겠습니다.

서버에서 로그를 백업하거나, 프로젝트 폴더를 통째로 다른 PC로 옮기거나, GitHub에서 받은 소스가 `.tar.gz` 로 도착했을 때 결국 손이 가는 명령이 `tar` 입니다. 그런데 처음 배울 때 꼭 한 번씩은 이 화면을 보게 됩니다.

```text
tar: This does not look like a tar archive
tar: Exiting with failure status due to previous errors
```

또는 이런 것도 자주 만납니다.

```text
gzip: stdin: not in gzip format
tar: Child returned status 1
```

이 글은 **"압축을 풀고, 만들고, 확인하는"** 세 가지 목적에 맞춰 `tar` 를 정리합니다. 마지막에는 실제로 재현한 오류 메시지와 해결법을 표로 모았으니, 지금 막힌 상황이 있다면 [14장](#14장-자주-겪는-오류와-해결)부터 보셔도 됩니다.

## 이 글의 실습 환경

- **GNU tar 1.35**, bash, 일반 사용자 계정(UID 1000) 리눅스
- 본문의 출력 결과는 모두 **실제로 실행한 화면**을 그대로 옮겼습니다. 다만 계정 이름·UID·날짜는 환경마다 다르게 보입니다(예: `1000/1000`).
- Ubuntu·Debian에서는 처음부터 설치되어 있습니다. 없는 환경이라면 `sudo apt install tar` 로 설치합니다.

## 1장. tar는 압축이 아니라 '묶기'입니다

이름부터 짚고 가겠습니다. `tar` 는 **Tape ARchive** 의 줄임말로, 원래는 테이프에 파일을 순서대로 기록하던 도구입니다. 그래서 `tar` 가 하는 일은 **여러 파일을 하나로 묶는 것**이고, **용량을 줄이는 일(압축)은 하지 않습니다.**

압축은 `gzip`, `bzip2`, `xz`, `zstd` 같은 별도 프로그램이 담당합니다. `tar` 는 그 프로그램에 결과를 넘겨줄 뿐입니다. 그래서 확장자가 두 가지로 나뉩니다.

| 확장자 | 뜻 | 압축 여부 |
|---|---|---|
| `.tar` | 파일을 하나로 묶기만 함 | 압축 안 함 |
| `.tar.gz`, `.tgz` | 묶은 뒤 gzip으로 압축 | 압축함 |
| `.tar.bz2`, `.tbz2` | 묶은 뒤 bzip2로 압축 | 압축함 |
| `.tar.xz`, `.txz` | 묶은 뒤 xz로 압축 | 압축함 |
| `.tar.zst` | 묶은 뒤 zstd로 압축 | 압축함 |

리눅스에서 굳이 `zip` 대신 `tar` 를 쓰는 이유는 **파일의 속성까지 같이 담기기** 때문입니다. `tar` 아카이브에는 파일 이름과 내용만이 아니라 **권한(mode), 소유자·그룹, 수정 시각, 디렉터리 구조, 심볼릭 링크** 가 함께 저장됩니다. 서버를 옮기거나 설정 파일을 백업할 때 이 차이가 큽니다.

```text
$ tar -tvf site-backup.tar.gz
drwxr-xr-x 1000/1000         0 2026-12-13 09:09 site/
-rw-r--r-- 1000/1000         6 2026-12-13 09:09 site/index.html
```

왼쪽의 `drwxr-xr-x`, `-rw-r--r--` 가 권한이고, 가운데 `1000/1000` 이 소유자 UID/GID, 그 옆이 크기와 시각입니다. `zip` 으로 묶으면 이 정보는 대부분 사라집니다.

## 2장. 옵션 세 개만 외우면 대부분 해결됩니다

`tar` 옵션이 많아 보이는 이유는 **"무엇을 할지"** 와 **"어떻게 할지"** 를 한 줄에 같이 적기 때문입니다. 무엇을 할지는 딱 세 가지입니다.

| 옵션 | 하는 일 | 기억할 말 |
|---|---|---|
| `-c` | 새 아카이브 **만들기** (create) | 압축한다 |
| `-x` | 아카이브 **풀기** (extract) | 압축을 푼다 |
| `-t` | 내용 **목록 보기** (list) | 안을 들여다본다 |

여기에 붙는 보조 옵션이 몇 개 있습니다.

| 옵션 | 뜻 |
|---|---|
| `-f 파일` | 아카이브 파일 이름을 지정. **이 옵션 뒤에 이름이 와야 하므로 보통 맨 뒤에 씁니다** |
| `-v` | 처리하는 파일을 하나씩 화면에 출력 |
| `-z` | gzip으로 압축하거나 풀기 (`.tar.gz`) |
| `-j` | bzip2 (`.tar.bz2`) |
| `-J` | xz (`.tar.xz`) |
| `--zstd` | zstd (`.tar.zst`) |
| `-C 폴더` | 그 폴더로 이동한 뒤 작업 |
| `-p`, `--same-permissions` | 권한을 그대로 복원 |

그래서 `tar -czf backup.tar.gz site` 는 이렇게 읽습니다.

```text
tar  -c   -z   -f backup.tar.gz   site
     │    │    │                  └─ 대상(묶을 폴더)
     │    │    └─ 아카이브 파일 이름
     │    └─ gzip으로 압축
     └─ 새로 만들기
```

참고로 오래된 표기법이라 **하이픈 없이 `tar czf backup.tar.gz site`** 로 써도 똑같이 동작합니다. 인터넷 예제에 두 가지가 섞여 있는 이유입니다. 어느 쪽을 쓰든 상관없지만, 한 글 안에서는 한 가지로 통일하는 편이 읽기 좋습니다.

## 3장. 목적별 명령 조합

자주 쓰는 조합만 표로 모았습니다. 이 표 하나로 대부분의 상황이 끝납니다.

| 하려는 일 | 명령 |
|---|---|
| 폴더를 gzip으로 묶기 | `tar -czf backup.tar.gz 폴더` |
| `.tar.gz` 풀기 | `tar -xzf backup.tar.gz` |
| 안을 풀지 않고 목록만 보기 | `tar -tzf backup.tar.gz` |
| 풀면서 파일 이름 보기 | `tar -xzvf backup.tar.gz` |
| 다른 폴더에 풀기 | `tar -xzf backup.tar.gz -C /srv/restore` |
| 압축 없이 묶기 | `tar -cf backup.tar 폴더` |
| bzip2로 묶기 | `tar -cjf backup.tar.bz2 폴더` |
| xz로 묶기 | `tar -cJf backup.tar.xz 폴더` |
| zstd로 묶기 | `tar --zstd -cf backup.tar.zst 폴더` |
| 목록을 파일로 저장 | `tar -tzf backup.tar.gz > list.txt` |

마지막 줄은 백업 전후로 "무엇이 들어 있는지" 기록을 남길 때 씁니다. 나중에 복원이 잘 됐는지 비교할 때 유용합니다.

## 4장. 직접 묶어 보기

연습용 폴더를 하나 만들고 그대로 따라 해 보겠습니다.

```bash
mkdir -p site/assets site/logs site/tmp
echo "hello" > site/index.html
echo "css" > site/assets/style.css
echo "log1" > site/logs/app.log
echo "log2" > site/logs/error.log
echo "tmp" > site/tmp/temp.txt
```

```text
site/
├── index.html
├── assets/
│   └── style.css
├── logs/
│   ├── app.log
│   └── error.log
└── tmp/
    └── temp.txt
```

이제 묶습니다.

```bash
tar -czf site-backup.tar.gz site
ls -l site-backup.tar.gz
```

```text
-rw-r--r-- 1 1000 1000 302 Dec 13 09:09 site-backup.tar.gz
```

302바이트입니다. 파일 5개를 합친 것보다 오히려 작아졌는데, 내용이 짧아서 gzip이 잘 줄였기 때문입니다. 반대로 아주 작은 파일 몇 개만 묶으면 **아카이브가 원본보다 커지는 일도 흔합니다.** `tar` 는 파일마다 헤더를 붙이고, 기본적으로 **10KiB 블록 단위**로 기록하기 때문입니다(그래서 아래에서 보게 될 `-cfz` 실수 파일도 10240바이트로 만들어집니다).

## 5장. 풀기 전에 목록부터 보기 (-t)

받은 파일을 바로 푸는 습관은 위험합니다. 엉뚱한 위치에 수백 개 파일이 풀릴 수 있기 때문입니다. 그래서 **`-t` 로 먼저 확인**합니다.

```bash
tar -tzf site-backup.tar.gz
```

```text
site/
site/tmp/
site/tmp/temp.txt
site/logs/
site/logs/error.log
site/logs/app.log
site/index.html
site/assets/
site/assets/style.css
```

디렉터리는 이름 끝에 `/` 가 붙어 나옵니다. 여기에 `-v` 를 더하면 권한·소유자·크기·시각까지 보입니다.

```bash
tar -tvzf site-backup.tar.gz
```

```text
drwxr-xr-x 1000/1000         0 2026-12-13 09:09 site/
drwxr-xr-x 1000/1000         0 2026-12-13 09:09 site/tmp/
-rw-r--r-- 1000/1000         4 2026-12-13 09:09 site/tmp/temp.txt
drwxr-xr-x 1000/1000         0 2026-12-13 09:09 site/logs/
-rw-r--r-- 1000/1000         5 2026-12-13 09:09 site/logs/error.log
-rw-r--r-- 1000/1000         5 2026-12-13 09:09 site/logs/app.log
-rw-r--r-- 1000/1000         6 2026-12-13 09:09 site/index.html
drwxr-xr-x 1000/1000         0 2026-12-13 09:09 site/assets/
-rw-r--r-- 1000/1000         4 2026-12-13 09:09 site/assets/style.css
```

`1000/1000` 처럼 숫자만 보이면 그 UID/GID에 해당하는 계정 이름이 이 시스템의 `/etc/passwd` 에 없다는 뜻입니다. 다른 서버에서 만든 아카이브를 받으면 흔히 이렇게 보입니다.

> **목록 순서가 뒤죽박죽인 이유**: `tar` 는 파일을 이름순으로 정렬하지 않고, 디렉터리에서 읽히는 순서대로 담습니다. 그래서 실행할 때마다 순서가 조금씩 달라 보일 수 있는데, 정상입니다.

## 6장. 풀기: 기본과 `-C`

가장 단순한 형태는 현재 폴더에 그대로 푸는 것입니다.

```bash
tar -xzf site-backup.tar.gz
```

하지만 실무에서는 **다른 폴더에 풀어야 하는 경우**가 대부분입니다. 이때 `-C` 를 씁니다.

```bash
mkdir restore
tar -xzf site-backup.tar.gz -C restore
find restore -type f | sort
```

```text
restore/site/assets/style.css
restore/site/index.html
restore/site/logs/app.log
restore/site/logs/error.log
restore/site/tmp/temp.txt
```

`-C` 에서 가장 자주 나는 실수는 **대상 폴더를 미리 만들지 않는 것**입니다. `tar` 는 `-C` 폴더를 새로 만들어 주지 않습니다.

```bash
tar -xzf site-backup.tar.gz -C nope
```

```text
tar: nope: Cannot open: No such file or directory
tar: Error is not recoverable: exiting now
```

`mkdir` 을 먼저 하거나, `mkdir -p nope && tar ...` 처럼 한 줄로 붙여 쓰면 됩니다.

참고로 **GNU tar는 풀 때 압축 형식을 자동으로 알아냅니다.** `.tar.gz` 인데 `-z` 를 빼고 `tar -xf` 로 풀어도 대부분 그대로 풀립니다. 다만 **만들 때는 `-z` 를 빼면 압축되지 않은 `.tar` 가 되므로**, 헷갈리지 않으려면 풀 때도 `-xzf` 로 짝을 맞춰 쓰는 편이 안전합니다.

## 7장. 일부만 풀기: 파일·폴더 지정과 `--strip-components`

아카이브 전체가 아니라 **필요한 것만** 꺼낼 수 있습니다. 이때 적는 경로는 **아카이브 안에 저장된 이름 그대로** 여야 합니다. `site/index.html` 을 꺼내려면 앞의 `site/` 까지 포함해서 적습니다.

```bash
mkdir restore2
tar -xzf site-backup.tar.gz -C restore2 site/index.html
find restore2 -type f
```

```text
restore2/site/index.html
```

디렉터리를 지정하면 그 안이 통째로 풀립니다.

```bash
mkdir sub
tar -xzf site-backup.tar.gz -C sub site/logs
find sub -type f | sort
```

```text
sub/site/logs/app.log
sub/site/logs/error.log
```

패턴으로 고르고 싶다면 `--wildcards` 가 필요합니다. 이 옵션 없이 `*` 를 쓰면 `tar` 가 친절하게 알려 줍니다.

```bash
tar -xzf site-backup.tar.gz -C restore3 'site/logs/*.log'
```

```text
tar: Pattern matching characters used in file names
tar: Use --wildcards to enable pattern matching, or --no-wildcards to suppress this warning
tar: site/logs/*.log: Not found in archive
tar: Exiting with failure status due to previous errors
```

`--wildcards` 를 붙이면 됩니다.

```bash
tar -xzf site-backup.tar.gz -C restore3 --wildcards 'site/logs/*.log'
find restore3 -type f | sort
```

```text
restore3/site/logs/app.log
restore3/site/logs/error.log
```

### 한 단계 벗겨서 풀기: `--strip-components`

배포용 압축 파일은 보통 `project-1.2.3/` 같은 폴더 하나를 감싸고 있습니다. 그 폴더를 벗기고 바로 현재 위치에 풀고 싶을 때 `--strip-components=N` 을 씁니다. **앞에서부터 N단계 경로를 잘라냅니다.**

```bash
mkdir stripped
tar -xzf site-backup.tar.gz -C stripped --strip-components=1
find stripped -type f | sort
```

```text
stripped/assets/style.css
stripped/index.html
stripped/logs/app.log
stripped/logs/error.log
stripped/tmp/temp.txt
```

`site/` 가 사라지고 그 안의 내용만 남았습니다. 웹 루트에 바로 풀어 넣을 때 자주 쓰는 방법입니다.

### 덮어쓰기 제어

같은 위치에 다시 풀면 **기존 파일을 물어보지 않고 조용히 덮어씁니다.** 이게 편할 때도 있지만, 설정 파일을 날리는 사고의 원인이기도 합니다.

| 옵션 | 동작 |
|---|---|
| (기본) | 기존 파일을 덮어씀 |
| `--keep-old-files` | 기존 파일이 있으면 **건너뛰지 않고 오류로 중단** |
| `--skip-old-files` | 기존 파일이 있으면 **조용히 건너뜀** |

`--keep-old-files` 를 쓰면 이런 메시지가 나옵니다.

```text
tar: site/index.html: Cannot open: File exists
tar: site/assets/style.css: Cannot open: File exists
tar: Exiting with failure status due to previous errors
```

"덮어쓰면 안 되는 파일이 섞여 있다"는 것을 확인하는 용도로는 `--keep-old-files`, "없는 것만 채워 넣고 싶다"는 용도로는 `--skip-old-files` 가 맞습니다.

## 8장. 빼고 묶기: `--exclude`, `-X`

백업할 때 `node_modules`, `.git`, 로그 파일은 대개 필요 없습니다. 이때 `--exclude` 를 씁니다.

```bash
tar -czf no-tmp.tar.gz --exclude='site/tmp' site
tar -tzf no-tmp.tar.gz
```

```text
site/
site/logs/
site/logs/error.log
site/logs/app.log
site/index.html
site/assets/
site/assets/style.css
```

`tmp/` 가 통째로 빠졌습니다. 패턴으로도 됩니다.

```bash
tar -czf no-log.tar.gz --exclude='*.log' site
tar -tzf no-log.tar.gz
```

```text
site/
site/logs/
site/index.html
site/assets/
site/assets/style.css
```

`*.log` 하나로 `site/logs/app.log` 와 `site/logs/error.log` 가 **둘 다** 빠졌습니다. 여기가 `--exclude` 의 중요한 성질입니다.

- 패턴은 **아카이브에 들어가는 이름 전체**와 비교됩니다.
- `*` 는 **`/` 도 넘어갑니다.** 그래서 `*.log` 가 하위 폴더의 로그까지 잡습니다.
- 이름 한 조각만 적어도 그 조각과 일치합니다. `--exclude='tmp'` 로도 `site/tmp` 가 빠집니다.

### 함정: 아카이브 안의 이름과 똑같이 적어야 합니다

아래 두 명령은 **다른 결과**를 냅니다. 아카이브에 들어가는 이름이 다르기 때문입니다.

```bash
# 1) 폴더 이름을 그대로 넣는 경우 → 멤버 이름은 'site/tmp'
tar -czf ex-a.tar.gz --exclude='site/tmp' site

# 2) -C 로 폴더 안에 들어가서 '.'을 묶는 경우 → 멤버 이름은 './tmp'
tar -czf dot.tar.gz --exclude='./tmp' -C site .
```

반대로, 멤버 이름이 `site/tmp` 인데 `--exclude='./tmp'` 라고 적으면 **아무것도 제외되지 않습니다.** 직접 확인한 결과입니다.

```bash
tar -czf ex-a.tar.gz --exclude='./tmp' site
tar -tzf ex-a.tar.gz
```

```text
site/
site/tmp/
site/tmp/temp.txt
site/logs/
...
```

`./tmp` 라는 이름이 아카이브에 없으니 매치될 것이 없습니다. **"내가 넣은 이름 그대로 제외 패턴을 적는다"** 만 기억하면 됩니다. 헷갈릴 때는 `tar -tzf` 로 목록을 먼저 확인하는 것이 가장 빠릅니다.

### 여러 개를 파일로 관리하기: `-X`

제외 목록이 길어지면 파일로 빼 두는 편이 깔끔합니다. 한 줄에 패턴 하나씩 적습니다.

```bash
printf '*.log\n*/tmp\nnode_modules\n.git\n' > exclude.txt
tar -czf ex-from.tar.gz -X exclude.txt site
tar -tzf ex-from.tar.gz
```

```text
site/
site/logs/
site/index.html
site/assets/
site/assets/style.css
```

`*.log` 와 `*/tmp` 가 모두 적용돼 로그 파일과 `tmp/` 폴더가 빠졌습니다. 백업 스크립트에서 `-X` 를 쓰면 "무엇을 빼는지"를 스크립트 밖에서 관리할 수 있습니다.

## 9장. 절대 경로, `..`, 그리고 안전장치

아카이브를 만들 때 경로를 어떻게 적었는지에 따라 안에 저장되는 이름이 달라집니다. 그리고 그 차이가 **풀 때의 안전** 문제로 이어집니다.

### 'Removing leading /' 경고

```bash
tar -czf abs.tar.gz /workspace/lab/tar/site
```

```text
tar: Removing leading `/' from member names
```

경고가 나오지만 **정상 동작**입니다. `tar` 가 앞의 `/` 를 떼고 `workspace/lab/tar/site/` 처럼 **상대 경로로 저장**하기 때문입니다. 이렇게 해야 나중에 다른 서버에서 풀 때 엉뚱한 시스템 경로를 덮어쓰지 않습니다.

```bash
tar -tzf abs.tar.gz
```

```text
workspace/lab/tar/site/
workspace/lab/tar/site/tmp/
...
```

정말로 절대 경로를 유지해야 한다면 `-P`(`--absolute-names`)를 씁니다. 다만 이 옵션으로 만든 아카이브를 풀면 **원래 위치에 그대로 덮어쓸 수 있으니** 특별한 이유가 없다면 쓰지 않는 편이 좋습니다.

### `..` 가 들어간 아카이브는 거부됩니다

악성 아카이브가 `../../etc/passwd` 같은 경로로 시스템 파일을 덮어쓰는 공격을 **tar 슬립(tar slip)** 이라고 합니다. GNU tar는 이런 멤버를 만나면 추출을 거부합니다.

```bash
tar -cf evil.tar --transform='s|^site|../site|' site
tar -tf evil.tar
tar -xvf evil.tar -C safe
```

```text
tar: Removing leading `../' from member names
../site/
../site/tmp/
...
tar: ../site/index.html: Member name contains '..'
tar: Exiting with failure status due to previous errors
```

그래서 **출처를 모르는 아카이브는 `-t` 로 먼저 목록을 보고**, `..` 나 `/` 로 시작하는 이름이 있는지 확인하는 습관이 좋습니다. 필요하면 `--no-same-owner` 도 함께 기억해 두세요. root로 풀 때 아카이브에 적힌 소유자로 파일 주인이 바뀌는 것을 막아 줍니다.

## 10장. 압축 형식과 '외부 프로그램'

`.tar.gz` 는 `gzip`, `.tar.bz2` 는 `bzip2`, `.tar.xz` 는 `xz`, `.tar.zst` 는 `zstd` 가 실제로 압축합니다. **이 프로그램이 설치되어 있지 않으면 `tar` 도 실패합니다.** 최소 설치한 서버에서 자주 겪는 일입니다.

```bash
tar -cjf a.tar.bz2 site
```

```text
tar: Child returned status 127
tar: Error is not recoverable: exiting now
```

환경에 따라 그 위에 `/bin/sh: 1: bzip2: not found` 처럼 **어떤 프로그램이 없는지** 알려 주는 줄이 함께 나옵니다. `status 127` 은 "명령을 찾을 수 없다"는 뜻입니다. 해결은 간단합니다.

```bash
sudo apt install bzip2      # .tar.bz2
sudo apt install xz-utils   # .tar.xz
sudo apt install zstd       # .tar.zst
```

형식별로 어느 옵션을 쓰는지 다시 정리하면 이렇습니다.

| 형식 | 만들기 | 풀기 |
|---|---|---|
| `.tar` | `tar -cf a.tar 폴더` | `tar -xf a.tar` |
| `.tar.gz` | `tar -czf a.tar.gz 폴더` | `tar -xzf a.tar.gz` |
| `.tar.bz2` | `tar -cjf a.tar.bz2 폴더` | `tar -xjf a.tar.bz2` |
| `.tar.xz` | `tar -cJf a.tar.xz 폴더` | `tar -xJf a.tar.xz` |
| `.tar.zst` | `tar --zstd -cf a.tar.zst 폴더` | `tar --zstd -xf a.tar.zst` |

풀 때는 `tar -xf a.tar.xz` 처럼 압축 옵션을 생략해도 GNU tar가 형식을 알아서 판별합니다. 다만 **만들 때 생략하면 압축되지 않은 `.tar` 가 되므로**, `.tar.gz` 라는 이름만 보고 압축됐다고 믿으면 안 됩니다. 이름과 실제 형식이 다르면 14장에서 정리한 `gzip: stdin: not in gzip format` 같은 오류가 그대로 나옵니다.

## 11장. 중간 파일 없이 파이프로 옮기기

디스크가 부족하거나, 서버에서 서버로 바로 옮길 때는 **파일을 만들지 않고 파이프로** 넘길 수 있습니다. `-f -` 가 "표준 입출력"을 뜻합니다.

```bash
# 현재 폴더의 내용을 다른 폴더로 그대로 복사
tar -cf - . | (cd /srv/restore && tar -xf -)

# 압축해서 원격 서버로 바로 전송 (user@example.com 은 자리표시자)
tar -czf - site | ssh user@example.com 'cat > ~/site.tar.gz'
```

첫 줄은 `cd` 가 별도 셸에서 일어나도록 **괄호로 감싸야** 합니다. 괄호가 없으면 파이프 앞뒤가 같은 디렉터리에서 실행되어 의도한 결과가 나오지 않습니다.

또 하나, `-f -` 로 아카이브를 표준 출력에 쓰면서 `-v` 를 붙이면 **파일 이름은 표준 에러로** 나갑니다(아카이브가 깨지지 않도록 tar가 알아서 갈라 줍니다). 실제로 `tar -cvf - site 2>/dev/null` 의 출력은 딱 10240바이트, 즉 아카이브뿐이었습니다. 다만 화면에 이름이 잔뜩 찍혀 로그가 지저분해지므로, 스크립트에서는 `-v` 를 빼는 편이 보기 좋습니다.

## 12장. 매일 도는 백업 스크립트

앞의 내용을 모으면 실무용 백업 스크립트가 됩니다. `set -euo pipefail` 로 오류를 놓치지 않게 하고, 제외 규칙과 보관 기간을 넣었습니다.

```bash
#!/bin/bash
# 사용법: ./backup.sh [백업할 디렉터리] [백업을 저장할 디렉터리]
set -euo pipefail

SRC="${1:-$HOME/project}"
DEST="${2:-$HOME/backups}"
STAMP="$(date +%Y%m%d-%H%M%S)"
ARCHIVE="$DEST/backup-$STAMP.tar.gz"

mkdir -p "$DEST"

tar -czf "$ARCHIVE" \
  --exclude='*.log' \
  --exclude='node_modules' \
  --exclude='.git' \
  -C "$(dirname "$SRC")" "$(basename "$SRC")"

# 7일이 지난 백업은 지운다
find "$DEST" -maxdepth 1 -name 'backup-*.tar.gz' -mtime +7 -delete

echo "완료: $ARCHIVE ($(du -h "$ARCHIVE" | cut -f1))"
```

실행해 보면 이렇게 나옵니다.

```bash
chmod +x backup.sh
./backup.sh bktest/proj bktest/out
```

```text
완료: bktest/out/backup-20261213-091055.tar.gz (4.0K)
```

아카이브 안을 확인하면 `node_modules`, `.git`, `*.log` 가 빠져 있고 원본 폴더 구조는 그대로입니다.

```text
proj/
proj/src/
proj/src/main.py
```

`find ... -mtime +7 -delete` 는 7일이 지난 백업만 지웁니다. 실제로 10일 전 파일을 만들어 두고 돌려 보니 그 파일만 사라졌습니다. 이 스크립트를 **매일 새벽에 자동 실행**하려면 cron에 등록하면 되고, 등록 방법과 로그 확인은 [cron·crontab 사용법](/linux/linux-19-cron-crontab/) 과 [crontab 실행 안됨: 로그 확인법](/linux/crontab-troubleshooting-log-path-guide/) 에 정리해 두었습니다.

## 13장. tar vs zip, 어느 쪽을 쓸까

둘 다 "여러 파일을 하나로 묶는다"는 목적은 같습니다. 선택 기준은 **어디로 보내느냐**입니다.

| 기준 | tar.gz | zip |
|---|---|---|
| 리눅스 기본 설치 | 있음 | 보통 없음(`unzip` 설치 필요) |
| 윈도우에서 바로 열기 | 최신 윈도우는 지원, 예전 버전은 도구 필요 | 기본 지원 |
| 권한·소유자 보존 | 보존함 | 대부분 보존하지 않음 |
| 심볼릭 링크 | 보존함 | 링크를 지원하지 않음 |
| 스트리밍(파이프) | 가능 | 어려움 |
| 전체 압축률 | 대체로 좋음(형식에 따라 다름) | 보통 |

정리하면 **리눅스·서버 사이의 이동과 백업은 `tar.gz`**, **윈도우 사용자에게 파일을 보낼 때는 `zip`** 이 편합니다. 윈도우로 보낸 `.tar.gz` 는 받는 사람이 한 번 더 손을 써야 할 수 있고, `zip` 은 인코딩 차이로 한글 파일명이 깨지는 경우가 있어 어느 쪽이든 **받는 사람 환경을 먼저 생각하는 것**이 좋습니다.

## 14장. 자주 겪는 오류와 해결

지금까지 본 메시지와, 자주 만나는 것들을 표로 모았습니다.

| 메시지 | 원인 | 해결 |
|---|---|---|
| `This does not look like a tar archive` | `.zip` 등 다른 형식이거나 파일 손상 | `file 파일명` 으로 형식 확인, `unzip` 으로 풀기 |
| `gzip: stdin: not in gzip format` | `-z` 를 붙였는데 실제로는 압축 안 된 `.tar` | `tar -xf` 로 풀거나 `file` 로 형식 확인 |
| `gzip: stdin: unexpected end of file` | 다운로드 중단·용량 부족으로 파일이 잘림 | 크기 비교 후 다시 받기 |
| `Cannot open: No such file or directory` (아카이브) | 파일 이름 오타, `-f` 자리 실수 | 14장 첫 번째 항목 참고 |
| `Cowardly refusing to create an empty archive` | 묶을 대상이 없음 | 대상 경로·와일드카드 확인 |
| `Cannot open: Permission denied` | 읽기 권한 없는 파일 포함 | `sudo` 필요 여부 확인 |
| `Not found in archive` | 멤버 이름이 아카이브 내부 경로와 다름 | `tar -tzf` 로 정확한 이름 확인 |
| `Pattern matching characters used in file names` | `*` 를 썼는데 `--wildcards` 없음 | `--wildcards` 추가 |
| `file changed as we read it` (종료 코드 1) | 백업 중 파일이 수정됨 | 아카이브는 생성됨, 필요하면 다시 |
| `Cannot update compressed archives` | 압축된 아카이브에 `-r` 로 추가 시도 | 압축을 풀고 다시 묶기 |
| `Member name contains '..'` | 경로 조작(`..`)이 든 아카이브 | 안전장치, 필요하면 신뢰 출처 재확인 |
| `Child returned status 127` | 압축 프로그램 미설치 | 10장 참고 |

몇 가지는 실제 출력과 함께 더 자세히 보겠습니다.

### ① `Cannot open` + `-f` 자리 실수

가장 많이 하는 실수입니다. `-f` 바로 뒤에 오는 것이 **아카이브 파일 이름**입니다. 그래서 옵션을 `-cfz` 처럼 f 뒤에 z를 붙이면, `z` 가 파일 이름으로 소비되어 버립니다.

```bash
tar -cfz wrong.tar.gz site
```

```text
tar: wrong.tar.gz: Cannot stat: No such file or directory
tar: Exiting with failure status due to previous errors
```

`ls` 로 확인하면 **이름이 `z` 인 10240바이트 파일**이 생겨 있습니다. `-f` 는 항상 맨 뒤에 쓰는 습관을 들이면 이 실수가 사라집니다.

```text
-rw-r--r-- 1 1000 1000 10240 Dec 13 09:09 z
```

### ② `Cannot open: No such file or directory` (아카이브)

```bash
tar -xzf ghost.tar.gz
```

```text
tar (child): ghost.tar.gz: Cannot open: No such file or directory
tar (child): Error is not recoverable: exiting now
tar: Child returned status 2
tar: Error is not recoverable: exiting now
```

파일 이름 오타이거나, `-C` 로 다른 폴더를 지정해서 그 안에서 찾기 때문입니다. `ls` 로 현재 위치를 먼저 확인하세요.

### ③ `gzip: stdin: not in gzip format`

`-z` 를 붙였는데 파일이 gzip이 아닐 때 나옵니다.

```bash
tar -cf plain.tar site/index.html
tar -xzf plain.tar -C restore
```

```text
gzip: stdin: not in gzip format
tar: Child returned status 1
tar: Error is not recoverable: exiting now
```

이때는 `tar -xf plain.tar -C restore` 로 압축 옵션 없이 풀면 됩니다. 반대 경우(압축된 파일에 `-xf` 만)는 tar가 알아서 처리합니다.

### ④ `Cowardly refusing to create an empty archive`

묶을 대상이 하나도 없을 때 나옵니다.

```bash
tar -czf empty.tar.gz
```

```text
tar: Cowardly refusing to create an empty archive
Try 'tar --help' or 'tar --usage' for more information.
```

경로 오타이거나, `*.log` 같은 와일드카드가 아무것도 못 찾은 경우입니다. `ls` 로 대상이 실제로 있는지 확인합니다.

### ⑤ `Permission denied` 와 `Exiting with failure status`

읽을 수 없는 파일이 섞이면 그 파일만 실패하고 나머지는 아카이브에 들어가며, **종료 코드 2**로 끝납니다. 스크립트에서 백업 성공 여부를 판단한다면 이 코드를 꼭 확인해야 합니다.

```bash
chmod 000 perm/locked.txt
tar -czf perm.tar.gz perm
```

```text
tar: perm/locked.txt: Cannot open: Permission denied
tar: Exiting with failure status due to previous errors
```

`sudo` 로 실행하거나, 해당 파일을 제외(`--exclude`)하거나, 권한을 고친 뒤 다시 실행합니다. 백업 스크립트에서는 `set -e` 덕분에 이 실패가 바로 드러납니다.

### ⑥ `file changed as we read it` (종료 코드 1)

로그가 계속 쓰이는 폴더를 백업하면 나옵니다. **아카이브는 정상적으로 만들어지고**, 종료 코드만 1이 됩니다.

```text
tar: big/data.bin: file changed as we read it
```

종료 코드의 의미는 GNU tar 매뉴얼에 정리되어 있습니다. `0` 은 성공, `1` 은 "일부 파일이 다름"(작성 중 파일이 바뀐 경우 등), `2` 는 치명적 오류입니다. 백업 스크립트에서 `1` 을 실패로 볼지 말지는 운영 판단입니다. 로그 파일을 제외하면 이 메시지 자체가 사라집니다.

### ⑦ 잘린 파일과 손상된 아카이브

다운로드가 중간에 끊기면 이렇게 됩니다.

```bash
head -c 200 site-backup.tar.gz > broken.tar.gz
tar -tzf broken.tar.gz
```

```text
site/
site/tmp/
site/tmp/temp.txt
site/logs/
site/logs/error.log
gzip: stdin: unexpected end of file
tar: Child returned status 1
tar: Error is not recoverable: exiting now
```

**앞부분은 목록이 나오다가 갑자기 끊깁니다.** 이게 더 위험합니다. 목록이 일부 보인다고 정상 파일로 착각할 수 있기 때문입니다. `ls -l` 로 원본과 크기를 비교하고, `wget -c` 나 `curl -C -` 로 이어받는 것이 좋습니다.

바이트가 깨진 경우에는 다른 메시지가 나옵니다.

```text
gzip: stdin: invalid compressed data--crc error
gzip: stdin: invalid compressed data--length error
tar: Skipping to next header
tar: Child returned status 1
tar: Error is not recoverable: exiting now
```

이 경우는 복구보다 **다시 받는 것**이 빠릅니다.

## 15장. 풀었더니 권한이 달라졌다면

아카이브에는 권한이 저장되어 있지만, **일반 사용자로 풀면 umask가 적용**됩니다. 즉 777로 저장된 파일이 755로, 666이 644로 풀릴 수 있습니다.

```bash
# 원본: 777, 666
tar -czf frac.tar.gz frac
mkdir frac-out
tar -xzf frac.tar.gz -C frac-out
ls -l frac/all.sh frac-out/frac/all.sh
```

```text
-rwxrwxrwx 1 1000 1000 2 Dec 13 09:10 frac/all.sh
-rwxr-xr-x 1 1000 1000 2 Dec 13 09:10 frac-out/frac/all.sh
```

권한을 **그대로** 살려야 한다면 `-p` 또는 `--same-permissions` 를 씁니다.

```bash
tar -xzf frac.tar.gz -C frac-out2 --same-permissions
```

```text
-rwxrwxrwx 1 1000 1000 2 Dec 13 09:10 frac-out2/frac/all.sh
```

실행 파일이 실행 권한을 잃어 "분명히 풀었는데 실행이 안 된다"는 상황이 생기면, 이 옵션과 함께 **아카이브에 원래 권한이 어떻게 저장됐는지**(`tar -tvzf`)를 확인하세요. `tar -tvzf` 에서 `-rw-r--r--` 로 보이면 원본부터 실행 권한이 없었던 것입니다.

## 마무리

오늘 내용을 다섯 줄로 줄이면 이렇습니다.

1. `tar` 는 **묶기**, `gzip` 등이 **압축**입니다. `.tar` 와 `.tar.gz` 를 구분하세요.
2. **만들기 `-czf`, 풀기 `-xzf`, 목록 `-tzf`** 세 개면 대부분 해결됩니다.
3. `-f` 뒤에는 아카이브 이름이 오므로 **맨 뒤에** 쓰고, 다른 폴더에 풀 때는 **`-C` 폴더를 미리 만들기**.
4. 일부만 풀 때는 **아카이브 안의 이름 그대로** 적고, 패턴을 쓰려면 `--wildcards`, `--exclude` 패턴도 **아카이브에 들어가는 이름 기준**입니다.
5. 오류는 **형식 불일치 · `-f` 자리 · 경로 불일치** 세 갈래가 대부분입니다. 풀기 전에 `-t` 로 목록을 보는 습관이 사고를 막습니다.

백업 자동화로 이어 가고 싶다면 [cron·crontab 사용법](/linux/linux-19-cron-crontab/) 과 [crontab 실행 안됨: 로그 확인법](/linux/crontab-troubleshooting-log-path-guide/) 을, 디스크가 부족해 백업을 못 만드는 상황이라면 [df 명령어 — 디스크 용량이 왜 부족할까](/linux/linux-22-df-disk-space/) 를 함께 보시면 좋습니다.
