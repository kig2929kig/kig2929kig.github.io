---
layout: single
title: "[Linux #23] file·stat 사용법 — 확장자만 보고 파일을 판단하면 안 되는 이유"
excerpt: "photo.jpg의 이름만 바꿨다고 사진이 되지는 않습니다. 파일의 실제 형식을 알려주는 file 명령어와 크기·권한·소유자·시간까지 보여주는 stat 사용법, Access·Modify·Change 시간의 차이, 내려받은 파일이 안 열릴 때 점검 순서를 정리했습니다."
classes: wide
toc: true
toc_sticky: true
date: 2026-12-08 21:22:00 +0900
categories: [Linux]
tags: [리눅스, 리눅스 명령어, 컴퓨터 문제해결]
---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **23편 · file·stat (마지막)** · [← 22편 df](/linux/linux-22-df-disk-space/) · [시리즈 전체 보기](/categories/#linux) · [1편 pwd·ls로 돌아가기](/linux/linux-01-pwd-ls/)

![file과 stat 명령어를 소개하는 표지](/assets/images/linux-series/23-01-cover.jpg)

*확장자는 주장이고, `file`의 결과는 증거입니다.*

파일 이름이 `photo.jpg`라면 당연히 사진 파일일까요? 확장자만 바꾸면 어떨까요?

```bash
mv document.txt photo.jpg
```

이름은 JPG 파일처럼 보이지만, 파일 안의 내용까지 사진으로 바뀌지는 않습니다. 리눅스에서는 파일 이름보다 **파일 안에 실제로 무엇이 들어 있는지**가 중요합니다.

이번 글에서는 다음 두 명령어를 알아보겠습니다.

- **`file`** — 파일의 실제 형식을 확인
- **`stat`** — 파일의 크기, 권한, 소유자, 시간 정보를 자세히 확인

## 1. 확장자는 파일의 정체가 아니다

윈도우에서는 파일 형식을 확장자로 구분하는 경우가 많습니다.

```text
.jpg  이미지
.txt  텍스트
.pdf  PDF 문서
.zip  압축 파일
```

하지만 확장자는 파일 이름의 일부일 뿐입니다. 누구나 바꿀 수 있습니다.

```bash
mv memo.txt memo.jpg
```

이렇게 해도 텍스트 파일이 이미지 파일로 변환되는 것은 아닙니다. 확장자는 바뀌었지만 파일 내부의 데이터는 그대로이기 때문입니다.

> 파일 이름은 명찰이고, 파일 내용이 진짜 신분입니다.

리눅스의 `file` 명령어는 명찰이 아니라 실제 내용을 확인합니다.

## 2. file 명령어로 실제 파일 형식 확인하기

```bash
file 파일명
```

텍스트 파일을 확인해 보겠습니다.

```bash
file memo.txt
```

```bash
memo.txt: Unicode text, UTF-8 text
```

이 파일은 UTF-8 방식으로 저장된 텍스트 파일입니다. 이미지 파일이라면 다음처럼 표시될 수 있습니다.

```bash
file photo.jpg
```

```bash
photo.jpg: JPEG image data, 1920x1080
```

PDF 파일은 다음과 같습니다.

```bash
file manual.pdf
```

```bash
manual.pdf: PDF document, version 1.7
```

`file`은 단순히 확장자를 읽는 것이 아니라 **파일 내부의 특징(매직 넘버)** 을 분석해 형식을 판단합니다.

## 3. 확장자를 속여도 file은 알아챈다

```bash
echo "Linux 명령어 공부" > memo.txt
mv memo.txt memo.jpg
file memo.jpg
```

```bash
memo.jpg: Unicode text, UTF-8 text
```

파일 이름은 `.jpg`이지만 실제로는 텍스트 파일이라는 것을 정확히 보여 줍니다.

이 기능은 다음 상황에서 유용합니다.

- 내려받은 파일이 열리지 않을 때
- 확장자가 없는 파일을 확인할 때
- 수상한 첨부파일을 점검할 때
- 압축파일인지 실행파일인지 구분할 때
- 웹에서 받은 파일의 실제 형식을 확인할 때

> ⚠️ `file` 명령어만으로 파일의 안전성을 완전히 판단할 수 있는 것은 아닙니다. 실제 형식을 확인하는 **첫 번째 점검 도구**로 생각하세요.

## 4. 여러 파일을 한꺼번에 확인하기

```bash
file *
```

```text
manual.pdf: PDF document, version 1.7
memo.jpg: Unicode text, UTF-8 text
photo.png: PNG image data, 800 x 600
script.sh: Bourne-Again shell script, UTF-8 text executable
```

확장자가 없거나 파일 종류가 섞여 있을 때 특히 편리합니다.

```bash
file *.jpg
```

## 5. MIME 형식으로 확인하기

프로그램이나 웹 서버에서는 `text/plain`, `image/jpeg` 같은 MIME 형식을 많이 사용합니다.

```bash
file --mime-type memo.jpg
```

```bash
memo.jpg: text/plain
```

```bash
file --mime-type photo.jpg
```

```bash
photo.jpg: image/jpeg
```

파일의 문자 인코딩까지 확인하려면:

```bash
file --mime-encoding memo.txt
```

```bash
memo.txt: utf-8
```

한글 문서가 깨질 때 파일 인코딩을 확인하는 용도로도 쓸 수 있습니다. `euc-kr`이나 `iso-8859-1`로 나오면 변환이 필요할 수 있습니다.

## 6. stat 명령어로 파일의 상세 정보 확인하기

`file`이 파일의 실제 종류를 알려준다면, `stat`은 파일의 세부 정보를 보여 줍니다.

```bash
stat memo.txt
```

```text
File: memo.txt
Size: 24            Blocks: 8          IO Block: 4096   regular file
Device: 8,2         Inode: 131221      Links: 1
Access: (0644/-rw-r--r--)  Uid: (1000/user)   Gid: (1000/user)
Access: 2026-08-05 21:10:03.000000000 +0900
Modify: 2026-08-05 21:09:40.000000000 +0900
Change: 2026-08-05 21:09:40.000000000 +0900
 Birth: 2026-08-05 21:09:30.000000000 +0900
```

처음 보면 복잡해 보이지만 핵심은 몇 가지뿐입니다.

## 7. stat 출력에서 확인할 핵심 항목

### Size

```text
Size: 24
```

파일의 실제 크기입니다. 기본 단위는 바이트입니다.

```bash
stat -c %s memo.txt
```

```bash
24
```

### Inode

```text
Inode: 131221
```

inode는 리눅스 파일시스템에서 파일을 관리하기 위한 고유 번호입니다. 파일 이름과 실제 파일 정보는 분리되어 있으며, 파일 이름은 inode를 가리키는 역할을 합니다.

### Links

```text
Links: 1
```

해당 inode를 가리키는 하드 링크의 개수입니다. 일반 파일은 보통 1로 표시됩니다.

### Access 권한

```text
Access: (0644/-rw-r--r--)
```

| 대상 | 권한 |
|---|---|
| 소유자 | 읽기·쓰기 |
| 그룹 | 읽기 |
| 그 외 사용자 | 읽기 |

권한 변경은 [#11 chmod 편](/linux/linux-11-chmod-basics/)에서 다뤘습니다.

### Uid와 Gid

```text
Uid: (1000/user)
Gid: (1000/user)
```

파일의 소유자와 소유 그룹입니다. 소유자를 변경하려면 `chown`, 그룹을 변경하려면 `chgrp`를 사용합니다([#13 chown 편](/linux/linux-13-chown-owner-group/)).

## 8. Access·Modify·Change 시간의 차이

`stat`에서 가장 헷갈리는 부분은 세 가지 시간입니다.

| 항목 | 의미 |
|---|---|
| `Access` | 파일을 마지막으로 **읽은** 시간 |
| `Modify` | 파일 **내용**이 마지막으로 바뀐 시간 |
| `Change` | 내용이나 **권한·소유자 정보**가 바뀐 시간 |
| `Birth` | 파일이 처음 만들어진 시간 (파일시스템에 따라 표시 안 될 수 있음) |

### Access

파일 내용을 마지막으로 읽은 시간입니다.

```bash
cat memo.txt
```

파일시스템 설정(`noatime` 등)에 따라 Access 시간이 갱신되지 않을 수도 있습니다.

### Modify

파일 내용이 마지막으로 변경된 시간입니다.

```bash
echo "내용 추가" >> memo.txt
```

파일 안의 데이터가 바뀌면 Modify 시간이 변경됩니다.

### Change

파일의 내용 또는 **메타데이터**가 마지막으로 변경된 시간입니다. 권한을 바꿔도 Change 시간이 달라집니다.

```bash
chmod 600 memo.txt
stat memo.txt | grep Change
```

파일 내용은 그대로지만 권한 정보가 바뀌었기 때문입니다.

> ⚠️ 리눅스의 `Change`는 **파일 생성 시간이 아니라 상태 변경 시간**입니다. 윈도우의 '만들어진 날짜'와 혼동하기 쉬운 부분입니다.

## 9. 원하는 정보만 골라서 출력하기

`stat`은 `-c` 옵션으로 필요한 정보만 출력할 수 있습니다.

```bash
stat -c %n memo.txt          # 파일 이름
stat -c %s memo.txt          # 크기(바이트)
stat -c %A memo.txt          # 문자 권한 (-rw-r--r--)
stat -c %a memo.txt          # 숫자 권한 (644)
stat -c "%U %G" memo.txt     # 소유자 그룹
stat -c %y memo.txt          # 수정 시간
```

한 번에 정리할 수도 있습니다.

```bash
stat -c "파일:%n 크기:%s 권한:%A 소유자:%U 그룹:%G" memo.txt
```

```bash
파일:memo.txt 크기:24 권한:-rw-r--r-- 소유자:user 그룹:user
```

셸 스크립트에서 파일 정보를 확인할 때 유용합니다.

## 10. ls -l과 stat의 차이

```bash
ls -l memo.txt
```

```bash
-rw-r--r-- 1 user user 24 Aug 5 21:09 memo.txt
```

`ls -l`도 크기, 권한, 소유자, 수정 시간을 보여 주지만 요약된 형태입니다. 더 자세한 정보가 필요하면 `stat`을 사용합니다.

| 명령어 | 용도 |
|---|---|
| `ls -l` | 여러 파일의 정보를 빠르게 비교 |
| `stat` | 파일 하나의 상세 정보 확인 |
| `file` | 파일의 실제 형식 확인 |

세 명령어는 경쟁 관계가 아니라 역할이 다릅니다.

## 11. 실전 점검 순서

내려받은 파일이 열리지 않는다고 가정해 보겠습니다.

**① 파일이 존재하는지 확인**

```bash
ls -l download.pdf
```

**② 실제 파일 형식 확인**

```bash
file download.pdf
```

```bash
download.pdf: HTML document, UTF-8 text
```

PDF를 내려받은 것이 아니라 **오류 안내 웹페이지가 저장된 것**입니다. 로그인이 필요하거나 다운로드 링크가 만료된 경우에 자주 생깁니다.

**③ 크기와 수정 시간 확인**

```bash
stat download.pdf
```

```text
ls -l → file → stat
```

- 파일이 있는가?
- 실제 파일 형식은 무엇인가?
- 크기·권한·소유자·시간 정보는 정상인가?

## 12. 자주 사용하는 명령어 정리

```bash
file 파일명                    # 파일의 실제 형식
file *                       # 현재 폴더 전체
file --mime-type 파일명         # MIME 형식
file --mime-encoding 파일명     # 문자 인코딩
stat 파일명                    # 상세 정보
stat -c %s 파일명              # 크기만
stat -c %A 파일명              # 권한만
stat -c "%U %G" 파일명         # 소유자·그룹
stat -c %y 파일명              # 수정 시간
```

## 마무리

파일의 확장자는 사용자가 얼마든지 바꿀 수 있습니다. 하지만 이름을 바꾼다고 파일의 실제 내용까지 바뀌지는 않습니다.

- `file 파일명`은 파일이 **무엇인지** 알려주고,
- `stat 파일명`은 파일이 **어떤 상태인지** 알려줍니다.

파일이 열리지 않거나 정체를 알 수 없을 때 무작정 프로그램부터 설치하지 마세요. 먼저 터미널에서 확인하면 됩니다.

> 확장자는 주장이고, `file`의 결과는 증거입니다.

## 🐧 23편을 마치며

pwd·ls로 시작한 리눅스 명령어 시리즈가 여기서 끝납니다. 돌아보면 23편 모두 같은 흐름이었습니다.

```text
지금 상태를 확인한다  (pwd, ls, df, ss, stat)
무엇이 문제인지 좁힌다 (find, grep, journalctl, lsof)
필요한 만큼만 바꾼다  (chmod, chown, systemctl, apt)
```

명령어를 다 외울 필요는 없습니다. **"이 상황에서는 무엇을 확인해야 하지?"** 라는 질문이 떠오르면, 그때 이 시리즈를 다시 찾아오세요.

| 구간 | 편 |
|---|---|
| 기초 다지기 | [#01 pwd·ls](/linux/linux-01-pwd-ls/) · [#02 cd](/linux/linux-02-cd-path/) · [#03 mkdir·touch·tree](/linux/linux-03-mkdir-touch-tree/) · [#04 nano](/linux/linux-04-nano-editor/) |
| 파일 다루기 | [#05 cat·head·tail](/linux/linux-05-cat-head-tail/) · [#06 cp·mv](/linux/linux-06-cp-mv/) · [#07 rm·rmdir](/linux/linux-07-rm-rmdir/) |
| 찾기 | [#08 find·which·whereis](/linux/linux-08-find-which-whereis/) · [#09 grep](/linux/linux-09-grep/) · [#10 파이프](/linux/linux-10-pipe-grep/) |
| 권한 | [#11 chmod 기초](/linux/linux-11-chmod-basics/) · [#12 chmod 숫자](/linux/linux-12-chmod-numbers/) · [#13 chown](/linux/linux-13-chown-owner-group/) · [#14 sudo](/linux/linux-14-sudo/) |
| 서버 운영 | [#15 apt update·upgrade](/linux/linux-15-apt-update-upgrade/) · [#16 apt install·remove](/linux/linux-16-apt-install-remove/) · [#17 systemctl](/linux/linux-17-systemctl-service/) · [#18 journalctl](/linux/linux-18-journalctl-logs/) · [#19 cron](/linux/linux-19-cron-crontab/) |
| 네트워크·저장소 | [#20 ss](/linux/linux-20-ss-port-check/) · [#21 lsof](/linux/linux-21-lsof/) · [#22 df](/linux/linux-22-df-disk-space/) · [#23 file·stat](/linux/linux-23-file-stat/) |

다음 시리즈에서는 하드 링크와 심볼릭 링크(`ln`), 그리고 `du`로 폴더별 용량을 추적하는 방법을 다룰 예정입니다. 그때 또 만나요! 🍓💻

---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **23편 · file·stat (마지막)** · [← 22편 df](/linux/linux-22-df-disk-space/) · [시리즈 전체 보기](/categories/#linux) · [1편 pwd·ls로 돌아가기](/linux/linux-01-pwd-ls/)
