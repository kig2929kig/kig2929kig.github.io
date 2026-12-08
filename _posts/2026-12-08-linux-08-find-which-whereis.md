---
layout: single
title: "[Linux #08] find·which·whereis — 잃어버린 파일과 설치된 프로그램 찾기"
excerpt: "분명 저장했는데 파일이 안 보일 때 쓰는 find 명령어 사용법. 현재 폴더·홈·시스템 전체 검색, 확장자로 찾기, Permission denied가 뜨는 이유와 2>/dev/null로 깔끔하게 결과만 보는 법, which·whereis로 프로그램 위치 확인까지 정리했습니다."
classes: wide
toc: true
toc_sticky: true
date: 2026-12-08 21:07:00 +0900
categories: [Linux]
tags: [리눅스, 리눅스 명령어, 트러블슈팅]
---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **8편 · find·which·whereis** · [← 7편 rm·rmdir](/linux/linux-07-rm-rmdir/) · [시리즈 전체 보기](/categories/#linux) · [9편 grep →](/linux/linux-09-grep/)

![분명 저장했는데 어디 갔지? find 표지](/assets/images/linux-series/08-01-cover.jpg)

*파일이 사라진 게 아니라, 내가 다른 폴더에 있었을 뿐.*

안녕하세요! 영혼이 반쯤 퇴근한 김부장과 함께하는 PI.LOG입니다. 😊

혹시 이런 경험 있으신가요?

분명 어제 저장한 파일인데… 오늘은 아무리 찾아도 보이지 않습니다.

> "README.md… 너 어디 갔니?" 😨

김부장도 리눅스를 처음 배울 때는 이런 일이 정말 많았습니다. 분명 `README.md`를 만들었는데, 다음 날 아무리 `ls`를 입력해도 보이지 않았습니다. 순간 머릿속은 하얘지고,

> "설마 삭제했나?"
> "어제 밤에 `rm`을 잘못 쳤나?"

식은땀까지 흘렸습니다. 하지만 진실은 의외로 간단했습니다. **파일이 사라진 것이 아니라, 제가 다른 폴더에 있었던 것**이었습니다. 😂

오늘은 리눅스 최고의 탐정 **`find`** 와 함께 잃어버린 파일을 찾아보겠습니다.

## 🕵️ 사건 발생!

![사건번호 #0008 — README.md 실종 사건](/assets/images/linux-series/08-02-case-0008.jpg)

*의뢰인: 김부장 / 사건 내용: README.md가 사라졌습니다.*

다행히 리눅스에는 24시간 쉬지 않는 최고의 탐정이 있습니다. 바로 🔍 `find`입니다.

## 🔍 find — 파일 찾기의 끝판왕

가장 많이 사용하는 형태입니다.

```bash
find . -name README.md
```

의미는 **"현재 폴더(`.`)부터 `README.md`라는 파일을 찾아라"** 입니다.

```bash
kig2929kig@raspberry3:~/LinuxStudy $ find . -name README.md
./README.md
./docs/README.md
./backup/README.md
```

![find로 README.md를 찾은 결과](/assets/images/linux-series/08-03-find-basic.jpg)

*파일이 3개나 있었습니다. 안 사라졌네요. 제가 길을 잃었던 거였습니다. 😂*

![find로 찾은 결과 화면](/assets/images/linux-series/08-04-find-result.jpg)

*상대 경로로 위치를 알려줍니다. `./docs/README.md`처럼요.*

### 📂 검색 범위부터 이해하면 쉽습니다

| 명령어 | 검색 범위 |
|---|---|
| `find .` | 현재 폴더 |
| `find ~` | 내 홈 디렉터리 |
| `find /` | 시스템 전체 |
| `find /home -maxdepth 2` | 특정 폴더에서 2단계까지만 |

이 세 가지만 기억해도 대부분의 검색은 해결됩니다.

### 📂 특정 확장자 찾기

파이썬 파일만 찾고 싶다면:

```bash
find . -name "*.py"
```

텍스트 파일이라면:

```bash
find . -name "*.txt"
```

처럼 **와일드카드(`*`)** 를 사용할 수도 있습니다. 와일드카드를 쓰면 특정 이름이 아닌 여러 파일을 한 번에 검색하거나 선택할 수 있습니다.

> 📌 와일드카드는 `cp`, `mv`, `rm`, `grep` 등 다양한 리눅스 명령어에서도 자주 등장합니다.

### 자주 쓰는 find 조건

| 옵션 | 의미 | 예시 |
|---|---|---|
| `-name` | 이름으로 찾기 (대소문자 구분) | `find . -name "*.log"` |
| `-iname` | 이름으로 찾기 (대소문자 무시) | `find . -iname "readme*"` |
| `-type f` / `-type d` | 파일만 / 폴더만 | `find . -type d -name src` |
| `-size +100M` | 100MB보다 큰 파일 | `find / -size +100M 2>/dev/null` |
| `-mtime -1` | 24시간 안에 수정된 파일 | `find . -mtime -1` |
| `-exec` | 찾은 파일에 명령 실행 | `find . -name "*.tmp" -exec rm {} \;` |

> 💡 "디스크가 꽉 찼다" 싶을 때 `find / -size +500M 2>/dev/null`로 큰 파일부터 찾는 것이 가장 빠릅니다. [#22 df 편](/linux/linux-22-df-disk-space/)과 함께 보세요.

## 🌎 시스템 전체 검색

가끔 운영체제 전체에서 검색해야 할 때도 있습니다.

```bash
find / -name README.md
```

그런데 실행해 보면…

```text
find: '/root': Permission denied
find: '/proc/...': Permission denied
find: '/run/...': Permission denied
...

/home/kig2929kig/LinuxStudy/README.md
/home/kig2929kig/LinuxStudy/docs/README.md
/home/kig2929kig/LinuxStudy/backup/README.md
```

갑자기 `Permission denied` 메시지가 화면 가득 쏟아집니다.

> "망했다…"
> "어…? 내가 뭘 잘못 건드렸나?"

초보자는 이렇게 생각합니다. 하지만 아니었습니다. 😂

## 🤔 왜 Permission denied가 나올까요?

![Permission denied가 나오는 이유 설명](/assets/images/linux-series/08-05-permission-denied.jpg)

*오류가 아니라, 리눅스가 "거긴 관리자만 들어갈 수 있습니다"라고 알려주는 것입니다.*

`find /` 명령은 컴퓨터 전체를 검색합니다. 하지만 리눅스에는 일반 사용자가 들어갈 수 없는 공간이 있습니다.

```text
/root
/proc
/sys
/run
/etc/ssl/private
```

이런 시스템 폴더는 관리자(root)만 접근할 수 있습니다. 그래서 리눅스가 친절하게 `Permission denied`라고 알려주는 것입니다.

즉, **오류가 아니라 보안 기능이 정상적으로 동작하는 것**입니다.

## 💡 김부장의 실무 꿀팁

### 방법 ① 관리자 권한으로 검색

```bash
sudo find / -name README.md
```

관리자 권한으로 실행하면 대부분의 `Permission denied`가 사라집니다. 다만 `sudo`는 강력한 만큼 신중하게 써야 합니다([#14 sudo 편](/linux/linux-14-sudo/)).

### 방법 ② 오류 메시지만 숨기기 ⭐⭐⭐

실무에서는 이 방법을 가장 많이 사용합니다.

```bash
find / -name README.md 2>/dev/null
```

```bash
kig2929kig@raspberry3:~ $ find / -name README.md 2>/dev/null
/home/kig2929kig/LinuxStudy/README.md
/home/kig2929kig/LinuxStudy/docs/README.md
/home/kig2929kig/LinuxStudy/backup/README.md
```

![2>/dev/null로 오류를 숨기고 결과만 본 화면](/assets/images/linux-series/08-06-devnull-result.jpg)

*찾은 파일만 깔끔하게 출력됩니다.*

## 🔎 2>/dev/null은 무슨 뜻일까요?

![2>/dev/null 문법 설명](/assets/images/linux-series/08-07-devnull-explained.jpg)

*처음 보면 암호 같지만, 뜻은 아주 간단합니다.*

```text
2      → 오류(stderr)
>      → 다른 곳으로 보내라
/dev/null → 아무것도 저장하지 않는 리눅스의 블랙홀
```

즉,

> "오류 메시지는 버리고 결과만 보여줘!"

라는 의미입니다. 실무에서도 정말 자주 사용하는 리눅스 문법입니다.

| 표기 | 뜻 |
|---|---|
| `1>` 또는 `>` | 표준 출력(정상 결과)을 보냄 |
| `2>` | 표준 오류(에러 메시지)를 보냄 |
| `2>/dev/null` | 에러 메시지를 버림 |
| `&>/dev/null` | 정상 출력까지 모두 버림 |

## ⚡ which — 프로그램은 어디에 설치됐을까?

![which 명령어 설명](/assets/images/linux-series/08-08-which-intro.jpg)

*파일을 찾았다면, 이번에는 프로그램을 찾아보겠습니다.*

```bash
which python3
```

```bash
/usr/bin/python3
```

![which python3 실행 결과](/assets/images/linux-series/08-09-which-python3.jpg)

*`python3` 실행 파일은 `/usr/bin` 안에 설치되어 있다는 뜻입니다.*

`which`는 **PATH 환경변수에 등록된 폴더**에서 실행 파일을 찾습니다. 즉, 내가 `python3`라고 칠 때 실제로 실행되는 파일이 무엇인지 알려줍니다.

```bash
which -a python3     # 같은 이름의 실행 파일을 모두 보기
echo $PATH           # which가 뒤지는 폴더 목록
```

## 📍 whereis — 프로그램의 집까지 알려준다

`which`보다 조금 더 친절한 명령어입니다.

```bash
whereis nano
```

```bash
nano: /usr/bin/nano /usr/share/man/man1/nano.1.gz
```

![whereis nano 실행 결과](/assets/images/linux-series/08-10-whereis-nano.jpg)

*실행 파일뿐 아니라 매뉴얼 위치까지 함께 알려줍니다.*

## 🧐 find와 which의 차이는?

| 명령어 | 찾는 대상 | 언제 사용할까? |
|---|---|---|
| `find` | 파일과 폴더 | 내가 만든 파일 찾기 |
| `which` | 실행 프로그램 | 설치된 프로그램 위치 확인 |
| `whereis` | 실행 파일 + 매뉴얼 | 프로그램 관련 파일 모두 확인 |

## ⚠️ 초보자가 자주 밟는 함정

1. **`find . -name *.txt`가 이상하게 동작** — 셸이 `*`를 먼저 해석해 버립니다. 반드시 `find . -name "*.txt"`처럼 **따옴표**로 감싸세요.
2. **`find /`가 너무 느림** — 시스템 전체를 뒤지기 때문입니다. `-maxdepth 3`으로 범위를 줄이거나 `2>/dev/null`을 붙이세요.
3. **`Permission denied`를 오류로 오해** — 정상 동작입니다. 결과만 보고 싶으면 `2>/dev/null`.
4. **`which`로 안 잡히는 프로그램** — PATH에 없는 폴더에 설치된 경우입니다. `find / -name 프로그램명 2>/dev/null`로 찾거나 `/usr/local/bin` 등을 확인하세요.
5. **`find` 결과가 너무 많음** — `-type f`로 파일만, `-name`으로 이름을 좁히세요. 결과를 `| head`로 잘라 보는 것도 방법입니다([#10 파이프 편](/linux/linux-10-pipe-grep/)).

## 📌 오늘의 핵심 정리

![오늘 배운 명령어 정리](/assets/images/linux-series/08-11-summary.jpg)

- ✅ `find` — 파일과 폴더 찾기
- ✅ `which` — 실행 파일 위치 찾기
- ✅ `whereis` — 실행 파일 + 매뉴얼 찾기
- ✅ `2>/dev/null` — 오류 메시지는 숨기고 결과만 보기

## 🎬 마치며

> "리눅스에서는 파일이 길을 잃는 경우보다, 내가 길을 잃는 경우가 훨씬 많습니다."

리눅스를 배우면서 가장 많이 듣는 질문 중 하나는 "파일이 없어졌어요"입니다. 하지만 대부분은 삭제된 것이 아니라 **우리가 다른 위치에 있을 뿐**입니다. 그리고 시스템 전체를 검색했을 때 `Permission denied`가 나온다면 겁먹지 마세요. 리눅스가 "거긴 관리자만 들어갈 수 있는 곳입니다"라고 알려주는 것뿐입니다.

오늘부터는 당황하지 말고 리눅스 최고의 탐정 `find`에게 먼저 물어보세요. 아마 여러분보다 먼저 파일을 찾아줄 것입니다. 😊

👉 다음 편에서는 리눅스 개발자들이 하루에도 수십 번 사용하는 검색의 끝판왕, **`grep`** 을 알아보겠습니다. 수천 줄의 로그와 코드 속에서 원하는 문장만 순식간에 찾아내는 방법을 함께 살펴보겠습니다.

---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **8편 · find·which·whereis** · [← 7편 rm·rmdir](/linux/linux-07-rm-rmdir/) · [시리즈 전체 보기](/categories/#linux) · [9편 grep →](/linux/linux-09-grep/)
