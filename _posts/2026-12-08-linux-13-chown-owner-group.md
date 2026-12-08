---
layout: single
title: "[Linux #13] chown 사용법 — 파일 소유자·그룹 변경과 Operation not permitted 해결"
excerpt: "권한을 755로 바꿨는데도 파일이 수정되지 않는 이유는 소유자 때문일 수 있습니다. ls -l로 소유자·그룹 읽는 법, chmod와 chown의 차이, sudo chown으로 소유자 변경, 사용자:그룹 함께 바꾸기, chown -R 주의사항과 두 오류 메시지의 차이를 정리했습니다."
classes: wide
toc: true
toc_sticky: true
date: 2026-12-08 21:12:00 +0900
categories: [Linux]
tags: [리눅스, 리눅스 명령어, 트러블슈팅]
---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **13편 · chown** · [← 12편 chmod 숫자 권한](/linux/linux-12-chmod-numbers/) · [시리즈 전체 보기](/categories/#linux) · [14편 sudo →](/linux/linux-14-sudo/)

![chown으로 파일 주인을 바꾸는 표지](/assets/images/linux-series/13-01-cover.jpg)

*"권한을 755로 바꿨는데도 왜 안 되는 거야?" — 범인은 소유자입니다.*

안녕하세요! 영혼이 반쯤 퇴근한 김부장과 함께하는 PI.LOG입니다. 😊

지난 시간에는 리눅스 파일 권한을 숫자로 표현하는 방법을 알아봤습니다. 처음에는 암호처럼 보였던 755, 644, 600도 `r`·`w`·`x`와 4·2·1의 원리를 알고 나니 조금은 익숙해졌습니다.

그런데 파일 권한을 정확하게 설정했는데도 문제가 해결되지 않는 경우가 있습니다.

```bash
Operation not permitted
```

분명 내 컴퓨터에 있는 파일인데 소유자를 바꿀 수 없다고 합니다.

> "권한을 755로 바꿨는데도 왜 안 되는 거야?"

오늘은 `chmod`로도 해결되지 않는 또 하나의 권한 문제, **파일의 소유자와 그룹**에 관해 알아보겠습니다. 이번 사건의 핵심 명령어는 `chown`입니다.

## 🚨 사건번호 #0013

- **의뢰인**: 김부장
- **사건 내용**: 권한을 바꿨는데도 파일을 수정할 수 없음
- **주요 메시지**: `Permission denied`, `Operation not permitted`
- **핵심 명령어**: `chown`

김부장은 `LinuxStudy` 폴더에서 새로운 실습 파일을 만들었습니다.

```bash
cd ~/LinuxStudy
mkdir -p chown_lab
cd chown_lab
sudo touch owner_test.txt
```

파일이 만들어졌으니 내용을 입력해 보겠습니다.

```bash
echo "Hello Linux" > owner_test.txt
```

```bash
-bash: owner_test.txt: Permission denied
```

> (김부장) "방금 내가 만든 파일인데 왜 수정이 안 되지?"

여기서 중요한 단서가 하나 있습니다. 김부장은 파일을 만들 때 `touch`가 아니라 **`sudo touch`** 를 사용했습니다. `sudo`로 실행한 명령은 관리자 권한으로 처리됩니다. 따라서 이 파일의 소유자는 김부장이 아니라 **root**가 되었습니다.

## 🔍 먼저 파일의 주인을 확인해 봅시다

파일 권한과 소유자는 `ls -l`로 확인할 수 있습니다.

```bash
ls -l owner_test.txt
```

```bash
-rw-r--r-- 1 root root 0 Jul 19 17:30 owner_test.txt
```

지난 시간에는 앞부분의 권한에 집중했습니다.

```bash
-rw-r--r-- 1 root root 0 Jul 19 17:30 owner_test.txt
                │    │
                │    └─ 파일이 속한 그룹
                └────── 파일의 소유자
```

| 표시 | 의미 |
|---|---|
| 첫 번째 `root` | 파일 소유자, Owner |
| 두 번째 `root` | 파일 소유 그룹, Group |

파일 권한은 644이므로 소유자에게는 읽기와 쓰기 권한이 있습니다.

```text
rw- r-- r--
│   │   │
│   │   └─ 다른 사용자는 읽기만 가능
│   └───── 그룹은 읽기만 가능
└───────── 소유자는 읽기와 쓰기 가능
```

문제는 **파일의 소유자가 김부장이 아니라 root**라는 것입니다. 현재 사용자는 Others에 해당하므로 파일을 읽을 수는 있지만 내용을 수정할 수는 없습니다.

![내 파일이 맞는데? — 소유자가 root인 파일](/assets/images/linux-series/13-03-root-owned.jpg)

*"분명 내가 만들었는데" — `sudo`로 만든 순간 주인이 root가 됩니다.*

## 🔐 chmod와 chown은 무엇이 다를까요?

이름이 비슷해 처음에는 혼동하기 쉽습니다. 두 명령어는 전혀 다른 역할을 합니다.

![chmod·chown·chgrp의 역할 비교](/assets/images/linux-series/13-02-chmod-chown.jpg)

| 명령어 | 역할 | 쉽게 표현하면 |
|---|---|---|
| `chmod` | 읽기·쓰기·실행 권한 변경 | 문을 누가 열 수 있는지 정하기 |
| `chown` | 파일의 소유자와 그룹 변경 | 문에 붙은 주인 명패 바꾸기 |
| `chgrp` | 파일의 그룹만 변경 | 담당 부서 바꾸기 |

`chmod`는 **change mode**의 약자입니다. 파일을 누가 읽고, 쓰고, 실행할 수 있는지 변경합니다. `chown`은 **change owner**의 약자입니다. 파일의 주인이 누구인지 변경합니다.

> 권한이 문제라면 `chmod`, 소유자가 문제라면 `chown`을 확인해야 합니다.

## 👤 현재 사용자는 누구일까요?

파일의 소유자를 바꾸기 전에 현재 로그인한 사용자 이름을 확인합니다.

```bash
whoami
```

```bash
kig2929kig
```

현재 사용자의 기본 그룹은 다음 명령어로 확인할 수 있습니다.

```bash
id -gn
```

```bash
kig2929kig
```

사용자와 그룹을 한 번에 자세히 확인하려면 `id`를 사용합니다.

```bash
id
```

```bash
uid=1000(kig2929kig) gid=1000(kig2929kig) groups=1000(kig2929kig),27(sudo)
```

| 항목 | 의미 |
|---|---|
| `uid` | 사용자 번호와 사용자 이름 |
| `gid` | 기본 그룹 번호와 그룹 이름 |
| `groups` | 사용자가 소속된 그룹 목록 |

사용자마다 이름은 다를 수 있으므로 실습할 때는 `whoami`와 `id -gn`으로 자신의 사용자와 그룹을 먼저 확인해야 합니다.

## 🛠️ chown으로 파일 소유자 바꾸기

```bash
chown 새소유자 파일명
```

예를 들어 `owner_test.txt`의 소유자를 `kig2929kig`로 변경하려면:

```bash
chown kig2929kig owner_test.txt
```

```bash
chown: changing ownership of 'owner_test.txt': Operation not permitted
```

> (김부장) "내 파일로 바꾸겠다는데 그것도 허락이 필요하다고?"

리눅스에서 일반 사용자는 파일의 소유자를 마음대로 다른 사용자로 변경할 수 없습니다. 누구나 파일의 소유자를 자유롭게 바꿀 수 있다면, 자신의 파일을 다른 사람의 파일처럼 위장하거나 관리자가 소유한 파일의 상태를 임의로 변경할 수 있기 때문입니다. **파일의 소유자를 변경하려면 일반적으로 관리자 권한이 필요합니다.**

## 🔑 sudo chown으로 소유자 변경하기

```bash
sudo chown kig2929kig owner_test.txt
ls -l owner_test.txt
```

```bash
-rw-r--r-- 1 kig2929kig root 0 Jul 19 17:30 owner_test.txt
```

소유자는 `kig2929kig`로 바뀌었지만 그룹은 여전히 `root`입니다.

```text
kig2929kig root
     │       │
     │       └─ 기존 그룹은 그대로
     └───────── 소유자만 변경
```

`chown` 뒤에 사용자 이름만 입력하면 소유자만 바뀌고 그룹은 변경되지 않습니다.

## 👥 소유자와 그룹을 함께 변경하기

소유자와 그룹을 동시에 변경하려면 사용자 이름과 그룹 이름 사이에 콜론(`:`)을 넣습니다.

```bash
sudo chown 사용자명:그룹명 파일명
```

```bash
sudo chown kig2929kig:kig2929kig owner_test.txt
ls -l owner_test.txt
```

```bash
-rw-r--r-- 1 kig2929kig kig2929kig 0 Jul 19 17:30 owner_test.txt
```

콜론 앞뒤에는 **공백을 넣지 않습니다.**

```text
kig2929kig:kig2929kig
     │            │
     │            └─ 새로운 그룹
     └────────────── 새로운 소유자
```

![소유자·그룹이 함께 바뀐 결과](/assets/images/linux-series/13-04-owner-group-changed.jpg)

*이제 파일의 주인과 그룹이 모두 현재 사용자입니다.*

## ✅ 처음 실패했던 명령을 다시 실행

```bash
echo "Hello Linux" > owner_test.txt
cat owner_test.txt
```

```bash
Hello Linux
```

이번에는 오류 없이 파일에 내용이 저장되었습니다. 파일 권한은 처음과 같은 `644`입니다.

```bash
-rw-r--r-- 1 kig2929kig kig2929kig 14 Jul 19 17:35 owner_test.txt
```

하지만 소유자가 root에서 현재 사용자로 변경되었기 때문에, 소유자에게 주어진 **쓰기 권한**을 사용할 수 있게 된 것입니다.

> 권한 숫자만 보는 것이 아니라, 그 권한이 **누구에게** 적용되는지도 확인해야 합니다.

## 🧩 사용자 이름이 다르다면?

블로그를 보고 실습하는 사람마다 리눅스 사용자 이름이 다릅니다. 사용자 이름을 직접 입력하는 대신 다음 명령어를 사용할 수도 있습니다.

```bash
sudo chown "$(whoami)":"$(id -gn)" owner_test.txt
```

| 부분 | 실행 결과 |
|---|---|
| `$(whoami)` | 현재 사용자 이름 |
| `$(id -gn)` | 현재 사용자의 기본 그룹 |
| `:` | 사용자와 그룹 구분 |

예를 들어 현재 사용자가 `pi`이고 기본 그룹도 `pi`라면 리눅스는 `sudo chown pi:pi owner_test.txt`로 해석합니다.

## 👥 그룹만 변경할 수도 있습니다

소유자는 그대로 두고 그룹만 변경하려면 콜론 앞의 사용자 이름을 생략합니다.

```bash
sudo chown :그룹명 파일명
sudo chown :kig2929kig owner_test.txt
```

그룹 변경 전용 명령어인 `chgrp`를 사용할 수도 있습니다.

```bash
sudo chgrp kig2929kig owner_test.txt
```

두 명령어는 이 경우 같은 역할을 합니다. `chgrp`는 **change group**의 약자입니다.

## 📁 폴더와 내부 파일의 소유자 함께 변경하기

폴더 안에 여러 파일과 하위 폴더가 있다면 `-R` 옵션을 사용합니다. `-R`은 recursive(재귀)의 약자로, 지정한 폴더부터 그 안의 모든 파일과 하위 폴더까지 차례로 적용합니다.

```bash
mkdir -p project/docs project/images
sudo touch project/docs/guide.txt
sudo touch project/images/sample.png

sudo chown -R kig2929kig:kig2929kig project
ls -lR project
```

### ⚠️ chown -R 사용 주의

`-R`은 하위 파일 전체에 적용되므로, 경로를 잘못 입력하면 시스템 파일의 소유권까지 바뀔 수 있습니다. 실행 전에는 반드시 현재 위치와 대상을 확인하세요.

```bash
pwd
ls -ld project
ls -lR project
```

특히 다음과 같이 루트 디렉터리나 시스템 디렉터리를 대상으로 실행해서는 안 됩니다.

```bash
# 절대 실행하지 마세요
sudo chown -R 사용자명:그룹명 /
```

`/etc`, `/usr`, `/var` 같은 시스템 디렉터리도 정확한 목적을 모른다면 소유자를 임의로 변경하지 않는 것이 좋습니다.

## 🆚 Permission denied와 Operation not permitted

| 오류 | 주요 의미 | 대표 상황 |
|---|---|---|
| `Permission denied` | 파일을 읽거나 쓰거나 실행할 권한이 없음 | 다른 사용자가 소유한 644 파일 수정 |
| `Operation not permitted` | 해당 변경 작업을 수행할 권한이 없음 | 일반 사용자가 파일 소유자 변경 |
| `Read-only file system` | 파일시스템 자체가 읽기 전용 | 읽기 전용으로 마운트된 장치 수정 |
| `No such file or directory` | 대상 파일이나 경로가 없음 | 파일 이름 또는 경로 오타 |

오류 메시지는 파일시스템과 작업 상황에 따라 달라질 수 있습니다. `Operation not permitted`는 관리자 권한 부족뿐 아니라 파일에 **immutable 속성**(`chattr +i`)이 설정된 경우에도 나타납니다. 이번 실습에서는 일반 사용자가 파일 소유자를 변경하려 했기 때문에 발생했습니다.

## 📌 chown 명령어 한눈에 정리

| 명령어 | 기능 |
|---|---|
| `whoami` | 현재 사용자 이름 확인 |
| `id` | 사용자와 소속 그룹 확인 |
| `id -gn` | 현재 기본 그룹 확인 |
| `ls -l 파일명` | 파일 권한·소유자·그룹 확인 |
| `chown 사용자 파일명` | 파일 소유자 변경 |
| `chown 사용자:그룹 파일명` | 소유자와 그룹 함께 변경 |
| `chown :그룹 파일명` | 그룹만 변경 |
| `chgrp 그룹 파일명` | 그룹만 변경 |
| `chown -R 사용자:그룹 폴더명` | 폴더 내부까지 소유권 변경 |
| `sudo chown ...` | 관리자 권한으로 소유권 변경 |

## 🖥️ 마치며

오늘은 파일의 소유자와 그룹을 변경하는 `chown`을 알아봤습니다. 처음에는 `Permission denied`와 `Operation not permitted`가 모두 비슷한 오류처럼 보입니다. 하지만 파일 정보를 자세히 살펴보면 원인이 다릅니다.

```text
chmod  → 무엇을 할 수 있는가?
chown  → 누구의 파일인가?
chgrp  → 어느 그룹의 파일인가?
```

김부장이 파일을 수정하지 못했던 이유는 644라는 권한 숫자 때문이 아니었습니다. **파일의 주인이 root였기 때문**입니다.

![왜 내 파일의 주인이 root일까요?](/assets/images/linux-series/13-05-why-root.jpg)

*`sudo`로 만든 파일은 주인이 root가 됩니다. 습관처럼 `sudo`를 붙이면 나중에 이런 일이 생깁니다.*

리눅스 권한 문제를 만났을 때는 숫자만 바꾸기 전에 `ls -l`로 **소유자와 그룹부터** 확인해 보세요. 문제를 해결하는 가장 빠른 방법은 무작정 권한을 넓히는 것이 아니라, 현재 상태를 정확하게 읽는 것입니다. 😊

👉 다음 편에서는 우리가 계속 사용한 `sudo`를 알아봅니다. 단순히 명령어 앞에 붙이는 만능 열쇠일까요? 왜 비밀번호를 입력할 때 화면에는 아무 글자도 나타나지 않을까요?

---

> 🐧 **리눅스 명령어 시리즈 (전 23편)**
> **13편 · chown** · [← 12편 chmod 숫자 권한](/linux/linux-12-chmod-numbers/) · [시리즈 전체 보기](/categories/#linux) · [14편 sudo →](/linux/linux-14-sudo/)
