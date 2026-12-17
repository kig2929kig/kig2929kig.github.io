---
layout: single
title: "SSH 키 인증과 config 설정"
excerpt: "ssh-keygen·authorized_keys·~/.ssh/config로 ed25519 키 인증, ProxyJump, 자주 겪는 오류 해결을 정리했습니다."
classes: wide
toc: true
date: 2026-12-17 09:15:20 +0900
categories: [Linux]
tags: [리눅스, 리눅스 명령어, 보안, 트러블슈팅]
---

> **한눈에 보기**
> 1. `ssh-keygen -t ed25519 -C "user@example.com"` → `~/.ssh/id_ed25519`(개인키)와 `id_ed25519.pub`(공개키)가 만들어집니다.
> 2. `ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server.example.com` 또는 서버의 `~/.ssh/authorized_keys`에 공개키 한 줄을 추가합니다.
> 3. `~/.ssh/config`에 `Host 별칭`과 `HostName`·`User`·`Port`·`IdentityFile`을 적으면 `ssh 별칭` 한 번으로 접속합니다.
> 4. `Permission denied (publickey)`는 `ssh -vvv`로 어떤 키가 거절됐는지 보고, 권한(`chmod 600`)과 `authorized_keys`를 확인합니다.

안녕하세요! 오늘은 서버를 다루다 보면 반드시 한 번은 설정하게 되는 **SSH 키 인증**과 **`~/.ssh/config` 설정**을 정리해 보겠습니다.

비밀번호로 로그인하던 서버를 키 인증으로 바꾸면, 첫째로 훨씬 안전해지고 둘째로 매번 비밀번호를 입력하지 않아도 됩니다. 그런데 막상 해 보면 작은 곳에서 자주 막힙니다. `Permission denied (publickey)`가 뜨거나, 키 파일 권한이 너무 열려 있다는 경고가 나오거나, 서버를 재설치했더니 `REMOTE HOST IDENTIFICATION HAS CHANGED!`가 나오는 식입니다.

이 글은 명령어 나열보다 **왜 그렇게 되는지와 어디서 틀리기 쉬운지**에 초점을 맞춥니다. 글에 나오는 명령과 출력은 OpenSSH 10.0p2 환경에서 실제로 실행해 확인한 내용을 바탕으로 했고, 서버 주소와 사용자 이름은 모두 문서용 예시(`server.example.com`, `203.0.113.10`, `user`)로 바꿔 적었습니다.

## SSH 키 인증, 왜 비밀번호보다 안전할까

SSH 키 인증은 한마디로 **자물쇠(공개키)는 서버에 두고, 열쇠(개인키)는 내 PC에만 두는 방식**입니다.

1. 내 PC에서 키 쌍을 만듭니다. 개인키(`id_ed25519`)와 공개키(`id_ed25519.pub`)가 짝을 이룹니다.
2. 공개키를 서버의 `~/.ssh/authorized_keys`에 넣어 둡니다.
3. 접속할 때 서버가 "이 키를 가진 사람인지 증명해 보세요"라고 요청하면, 내 PC의 SSH 클라이언트가 **개인키로 서명**해서 보냅니다.
4. 서버는 미리 받아 둔 공개키로 그 서명을 검증합니다. 맞으면 로그인 성공입니다.

중요한 점은 **개인키가 네트워크를 통해 서버로 전송되지 않는다**는 것입니다. 서버에는 공개키만 있으므로, 서버가 털리더라도 내 개인키가 바로 새어 나가지는 않습니다. 반대로 비밀번호 로그인은 비밀번호 자체를 서버에 보내야 하고, 서버의 비밀번호 목록이 유출되면 다른 서버에도 같은 비밀번호를 쓰는 경우 위험이 이어집니다.

| 구분 | 비밀번호 로그인 | SSH 키 로그인 |
|---|---|---|
| 서버로 보내는 것 | 비밀번호 | 개인키로 만든 서명 |
| 서버가 저장하는 것 | 비밀번호 해시 | 공개키 |
| 무차별 대입 공격 | 비밀번호만 맞히면 성공 | 개인키 없이는 통과 불가 |
| 자동화·스크립트 | 매번 입력이 걸림 | 키 파일로 바로 접속 |
| 관리 포인트 | 비밀번호 정책 | 키 권한·`authorized_keys` 관리 |

SSH 키 인증에서 등장하는 파일은 딱 다섯 가지입니다. 먼저 전체 지도를 그려 두면 헷갈리지 않습니다.

| 파일 | 위치 | 역할 | 권장 권한 |
|---|---|---|---|
| `~/.ssh/id_ed25519` | 내 PC | 개인키. **절대 외부에 공유하거나 복사하지 않습니다.** | `600` |
| `~/.ssh/id_ed25519.pub` | 내 PC | 공개키. 서버에 등록할 한 줄짜리 텍스트 | `644` |
| `~/.ssh/config` | 내 PC | 접속 별칭·포트·키 경로 같은 클라이언트 설정 | `600` |
| `~/.ssh/known_hosts` | 내 PC | 접속한 서버의 호스트 키(지문) 기록 | `644` |
| `~/.ssh/authorized_keys` | 서버 | 로그인을 허용할 공개키 목록 | `600` |

## 실습 환경과 예제 표기

이 글의 출력은 **Debian 13 기반 OpenSSH 10.0p2** 환경에서 실제로 실행해 확인했습니다.

```bash
ssh -V
```

```text
OpenSSH_10.0p2 Debian-7+deb13u4, OpenSSL 3.5.9 29 Sep 2026
```

같은 환경에서 테스트용 `sshd`를 띄워 실제 키 인증 접속, 권한 오류, 호스트 키 변경, `ProxyJump` 접속까지 재현했습니다. 글의 예시는 다음과 같은 문서 전용 주소를 씁니다.

- `server.example.com`, `bastion.example.com` — 예시 도메인
- `203.0.113.10`, `198.51.100.20` — 문서용으로 예약된 대역의 IP
- `/home/user` — 일반 사용자 계정의 홈 디렉터리

실제 서버에 적용할 때는 이 값들을 본인 환경에 맞게 바꿔 읽어 주세요.

## 1단계: ssh-keygen으로 ed25519 키 만들기

내 PC의 터미널에서 아래 명령을 실행합니다.

```bash
ssh-keygen -t ed25519 -C "user@example.com"
```

`-t ed25519`는 키 종류, `-C`는 키 끝에 붙는 **주석(comment)** 입니다. 주석은 인증에는 영향이 없고, 나중에 어떤 기기·용도로 만든 키인지 알아보는 표지 역할을 합니다. 보통 `user@example.com`이나 `laptop-2026`처럼 적습니다.

실행하면 이렇게 나옵니다.

```text
Generating public/private ed25519 key pair.
Enter passphrase for "/home/user/.ssh/id_ed25519" (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/user/.ssh/id_ed25519
Your public key has been saved in /home/user/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:<키마다 다른 지문> user@example.com
The key's randomart image is:
+--[ED25519 256]--+
|   ...생략...    |
+----[SHA256]-----+
```

이미 같은 경로에 키가 있으면 덮어쓸지 물어봅니다. 기존 키가 있다면 `-f ~/.ssh/id_ed25519_web`처럼 다른 파일 이름을 주는 편이 안전합니다.

### 키 종류 선택: Ed25519와 RSA 비교

새 키를 만든다면 **Ed25519를 먼저 고려**하면 됩니다. 다만 상세한 호환성 문제가 있어, RSA를 골라야 하는 경우도 있습니다.

| 구분 | Ed25519 | RSA |
|---|---|---|
| 키 종류 이름 | `ssh-ed25519` | `ssh-rsa` |
| 키 크기 | 256비트 고정 | `ssh-keygen -t rsa` 기본 3072비트, `-b 4096`으로 지정 가능 |
| 속도와 크기 | 서명·검증이 빠르고 공개키 문자열이 짧음 | 키와 서명이 상대적으로 큼 |
| 호환성 | 최신 OpenSSH·리눅스·macOS·Windows는 대부분 지원 | 아주 오래된 장비·펌웨어에서도 지원 |
| 추천 용도 | 새로 만드는 개인·서버 접속 키 | Ed25519를 지원하지 않는 구형 장비 |

이 환경에서 RSA 4096 키를 만들면 지문이 `4096 ... (RSA)`로, Ed25519 키는 `256 ... (ED25519)`로 표시됩니다.

```bash
ssh-keygen -t rsa -b 4096 -C "user@example.com" -f ~/.ssh/id_rsa_legacy
```

참고로 최신 OpenSSH(이 실습 환경 10.0p2)에서 `ssh-keygen -t dsa`를 실행하면 `unknown key type dsa` 오류가 납니다. DSA 키는 더 이상 만들지 말고, 이미 있다면 Ed25519나 RSA로 교체하는 것이 좋습니다. 또한 RSA 키는 서명 방식에 SHA-1을 쓰는 `ssh-rsa`가 오래전부터 기본에서 빠지고 SHA-2 계열(`rsa-sha2-256`, `rsa-sha2-512`)이 기본입니다. 아주 오래된 서버에서 RSA 키가 거절된다면 서버 쪽 OpenSSH를 올리는 것을 우선으로 생각하세요.

### 암호(passphrase) 설정과 변경

키를 만들 때 묻는 passphrase는 **개인키를 암호화하는 비밀번호**입니다. 비워 두고 만들 수도 있지만, 노트북을 잃어버렸을 때를 생각하면 설정하는 편이 안전합니다. passphrase를 걸어 두면 개인키 파일을 누가 가져가도 바로 쓸 수 없습니다.

- passphrase가 있는 키는 사용할 때마다 물어봅니다. 반복 입력이 귀찮으면 뒤에서 다루는 `ssh-agent`로 한 번만 입력하게 할 수 있습니다.
- passphrase를 바꾸려면 아래 명령을 씁니다. 현재 passphrase를 확인한 뒤 새 값을 두 번 입력합니다.

```bash
ssh-keygen -p -f ~/.ssh/id_ed25519
```

```text
Key has comment 'user@example.com'
Your identification has been saved with the new passphrase.
```

- passphrase를 잊어버리면 되돌릴 방법이 없습니다. 새 키를 만들어 서버에 등록하고 기존 키를 지우면 됩니다.
- 잘못된 passphrase를 넣으면 `Load key "/home/user/.ssh/id_ed25519": incorrect passphrase supplied to decrypt private key` 같은 메시지가 나옵니다.
- 자동화 스크립트용으로 `-N ""`(passphrase 없음)을 쓸 수도 있지만, 개인 PC의 로그인 키에는 권장하지 않습니다. 꼭 필요하다면 파일 권한 `600`과 서버의 접속 제한을 함께 걸어 두세요.

### 파일 위치와 권한 확인

키가 만들어지면 `~/.ssh` 폴더에 두 파일이 생깁니다. 권한을 확인해 봅니다.

```bash
ls -l ~/.ssh/id_ed25519*
```

```text
-rw------- 1 user user 411 ... /home/user/.ssh/id_ed25519
-rw-r--r-- 1 user user 101 ... /home/user/.ssh/id_ed25519.pub
```

개인키는 소유자만 읽고 쓸 수 있는 `600`(`-rw-------`), 공개키는 `644`(`-rw-r--r--`)면 됩니다. 혹시 개인키 권한이 넓어졌다면 바로 좁힙니다.

```bash
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 700 ~/.ssh
```

개인키 권한이 `600`이 아니면 SSH 클라이언트가 경고를 내고 그 키를 아예 무시합니다. 이 오류는 뒤의 "자주 겪는 SSH 오류"에서 실제 메시지와 함께 다시 다룹니다. 리눅스 권한 표기(`755`·`644`·`600`)가 낯설다면 [chmod 숫자 권한](/linux/linux-12-chmod-numbers/) 글을 먼저 보면 도움이 됩니다.

### 지문(fingerprint) 확인하기

공개키가 진짜 내 키가 맞는지, 서버에 등록된 키와 같은 키인지 확인할 때는 **지문(fingerprint)** 을 비교합니다.

```bash
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

```text
256 SHA256:<키마다 다른 지문> user@example.com (ED25519)
```

- `-E md5`를 붙이면 예전 형식인 MD5 지문(`256 MD5:ab:cd:...`)을 볼 수 있습니다.
- `-lv`를 붙이면 지문과 함께 무작위 그림(randomart)이 나옵니다. 눈으로 빠르게 대조할 때 편합니다.
- `ssh-keygen -lf`는 공개키뿐 아니라 **개인키 파일**에도 쓸 수 있고, 이때는 passphrase를 묻지 않습니다(공개 부분만 읽기 때문).
- 개인키에서 공개키를 다시 뽑아 확인하려면 `ssh-keygen -y -f ~/.ssh/id_ed25519`를 씁니다. 이 명령은 passphrase가 걸린 키라면 passphrase를 물어봅니다.

```bash
ssh-keygen -y -f ~/.ssh/id_ed25519
```

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... user@example.com
```

## 2단계: 서버에 공개키 등록하기 (authorized_keys)

이제 내 PC에서 만든 **공개키(`.pub`)** 를 서버의 `~/.ssh/authorized_keys`에 넣습니다. 개인키(`.pub`가 아닌 파일)를 서버로 보내면 안 됩니다.

### ssh-copy-id로 한 번에 등록

가장 간단한 방법은 `ssh-copy-id`입니다. 아직 비밀번호 로그인이 열려 있는 서버라면, 비밀번호를 한 번 입력해 공개키를 복사해 줍니다.

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server.example.com
```

SSH 포트가 22가 아니면 `-p`로 지정합니다.

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2222 user@server.example.com
```

`ssh-copy-id`는 서버에 `~/.ssh` 폴더를 만들고 권한을 맞춘 뒤, 공개키를 `authorized_keys` 끝에 추가합니다. 이미 같은 키가 등록되어 있으면 아래처럼 안내하고 끝납니다.

```text
INFO: Source of key(s) to be installed: "/home/user/.ssh/id_ed25519.pub"
INFO: attempting to log in with the new key(s), to filter out any that are already installed
WARNING: All keys were skipped because they already exist on the remote system.
        (if you think this is a mistake, you may want to use -f option)
```

`-n`을 붙이면 실제로 복사하지 않고 무엇을 추가할지 미리 보여 줍니다.

```bash
ssh-copy-id -n -i ~/.ssh/id_ed25519.pub user@server.example.com
```

```text
=-=-=-=-=-=-=-=
Would have added the following key(s):

ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... user@example.com
=-=-=-=-=-=-=-=
```

주의할 점은 `ssh-copy-id`도 SSH 접속이 필요하다는 것입니다. 서버에서 이미 `PasswordAuthentication no`로 바꿔서 비밀번호 로그인이 막혀 있다면 `ssh-copy-id`는 비밀번호를 넣을 기회를 얻지 못합니다. 그럴 때는 서버 콘솔·클라우드 관리 화면에 들어가 아래 수동 방법으로 등록하세요.

### 수동으로 authorized_keys에 추가하기

이미 다른 키로 로그인할 수 있거나 서버 콘솔에 접근할 수 있다면 직접 추가해도 됩니다. 내 PC에서 공개키 한 줄을 파이프로 보내는 방법은 아래와 같습니다.

```bash
cat ~/.ssh/id_ed25519.pub | ssh user@server.example.com \
  'mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys'
```

서버 콘솔에서 직접 편집할 때는 공개키 파일 내용을 복사한 뒤 아래처럼 한 줄을 추가합니다.

```bash
# 서버에서 실행 (공개키 한 줄을 작은따옴표로 감쌉니다)
mkdir -p ~/.ssh
chmod 700 ~/.ssh
echo 'ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... user@example.com' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

`~/.ssh/authorized_keys`는 **한 줄에 공개키 하나**입니다. 여러 기기에서 접속하려면 줄을 여러 개 넣으면 됩니다. 공개키 문자열 중간에서 줄바꿈이 생기면 인식되지 않으니, 복사할 때 한 줄 전체를 그대로 옮겨야 합니다.

Windows 클라이언트라면 공개키 파일은 `C:\Users\user\.ssh\id_ed25519.pub`에 있고, 서버 쪽 경로는 서버 사용자의 홈 디렉터리 아래 `.ssh\authorized_keys`입니다. Windows의 OpenSSH Server를 쓰는 경우 관리자 PowerShell에서 `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`으로 설치할 수 있다는 점만 참고로 적어 둡니다(서버 설정은 배포판마다 다릅니다).

등록한 뒤 한 번 접속해 봅니다.

```bash
ssh -i ~/.ssh/id_ed25519 user@server.example.com
```

비밀번호를 묻지 않고 로그인되면 키 인증이 성공한 것입니다. 여기서 성공을 확인한 다음에야 서버의 비밀번호 로그인을 끄는 순서로 진행하세요.

### 서버 쪽 권한과 StrictModes

키를 분명히 넣었는데도 `Permission denied (publickey)`가 난다면, 서버의 sshd가 **권한 문제로 `authorized_keys`를 무시**하고 있을 수 있습니다. sshd는 기본적으로 `StrictModes yes`로 동작하며, 홈 디렉터리나 `~/.ssh`, `authorized_keys`가 다른 사용자에게 쓰기 가능하면 그 파일을 거부합니다.

서버에서 아래처럼 권한을 맞춥니다.

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod go-w ~
```

실제로 테스트해 보면 `authorized_keys`가 `666`(누구나 쓰기 가능)일 때 거절되고, `600`이나 `644`(쓰기 권한 없음)는 통과합니다. `~/.ssh`가 `777`이면 디렉터리 권한 문제로 거절됩니다. 이때 서버 로그에는 아래와 같은 줄이 남습니다.

```text
Authentication refused: bad ownership or modes for file /home/user/.ssh/authorized_keys
Authentication refused: bad ownership or modes for directory /home/user/.ssh
```

SELinux를 쓰는 배포판(RHEL·Rocky·Fedora 등)에서는 권한이 맞아도 보안 컨텍스트 때문에 거부될 수 있습니다. 그런 경우 `restorecon -Rv ~/.ssh`로 컨텍스트를 복원해 보세요. 서버 로그 확인 명령은 뒤에서 다시 정리합니다.

### authorized_keys 한 줄의 구조와 옵션

`authorized_keys`의 한 줄은 보통 세 부분입니다.

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... user@example.com
```

| 부분 | 의미 |
|---|---|
| `ssh-ed25519` | 키 종류(알고리즘) |
| `AAAAC3...` | 키 본문(Base64) |
| `user@example.com` | 주석. 인증에는 쓰이지 않고 사람이 구분하는 용도 |

키 앞에 **옵션**을 붙여 이 키의 권한을 제한할 수 있습니다. 옵션은 키 종류 앞에 쉼표로 이어 붙입니다.

```text
restrict,from="203.0.113.10" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... user@example.com
```

| 옵션 | 효과 |
|---|---|
| `from="203.0.113.10"` | 이 IP에서 들어오는 접속에만 이 키를 허용 |
| `restrict` | 포워딩·PTY 등 부가 기능을 대부분 끔 |
| `command="/usr/local/bin/backup.sh"` | 접속하면 지정한 명령만 실행 |
| `no-port-forwarding` | 포트 포워딩 금지 |
| `no-agent-forwarding` | 에이전트 포워딩 금지 |
| `no-pty` | 터미널(PTY) 할당 금지 |

예를 들어 백업 서버에 접속하는 자동화용 키라면 `restrict,from="203.0.113.10",command="/usr/local/bin/backup.sh"`처럼 범위를 좁혀 둘 수 있습니다. 다만 옵션을 잘못 걸면 정상 접속도 막히니, 평소 키로 먼저 접속이 되는지 확인한 뒤 하나씩 추가하는 것이 안전합니다.

## 3단계: ~/.ssh/config로 접속 명령 줄이기

서버가 여러 대면 `ssh -i ~/.ssh/id_ed25519 -p 2222 deploy@203.0.113.10`처럼 긴 명령을 매번 입력하게 됩니다. 이때 `~/.ssh/config`에 별칭을 적어 두면 `ssh web-prod` 한 번으로 끝납니다. 파일이 없으면 새로 만듭니다.

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/config
```

### 기본 설정 예제

```text
# 중간 서버(점프 호스트)
Host bastion
    HostName bastion.example.com
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

# 점프 호스트를 거쳐 들어가는 내부 서버
Host app-internal
    HostName 198.51.100.20
    User app
    ProxyJump bastion
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

# 가장 흔한 웹 서버 예시
Host web-prod
    HostName 203.0.113.10
    User deploy
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    ServerAliveInterval 60
    ServerAliveCountMax 3

# 모든 호스트에 적용하는 기본값 (맨 아래에 둡니다)
Host *
    AddKeysToAgent yes
    ServerAliveInterval 60
```

`Host` 뒤에 오는 이름(`web-prod`, `app-internal`, `bastion`)이 바로 **별칭**입니다. 이제 아래처럼 짧게 접속합니다.

```bash
ssh web-prod
ssh app-internal
```

자주 쓰는 옵션만 정리하면 아래와 같습니다.

| 옵션 | 하는 일 | 예 |
|---|---|---|
| `HostName` | 실제 서버 주소 | `203.0.113.10` |
| `User` | 로그인할 계정 | `deploy` |
| `Port` | SSH 포트 | `2222` |
| `IdentityFile` | 사용할 개인키 경로 | `~/.ssh/id_ed25519` |
| `IdentitiesOnly` | 지정한 키만 시도 | `yes` |
| `ProxyJump` | 거쳐 갈 점프 호스트 | `bastion` |
| `ServerAliveInterval` | 응답 없을 때 keepalive 보낼 간격 | `60` |
| `ServerAliveCountMax` | 응답 없는 횟수 제한 | `3` |
| `AddKeysToAgent` | 처음 사용한 키를 에이전트에 등록 | `yes` |

`IdentitiesOnly yes`는 **에이전트에 다른 키가 많이 있어도 `IdentityFile`로 지정한 키만 시도**하게 합니다. 이 옵션이 없으면 엉뚱한 키를 먼저 내밀다가 `Too many authentication failures`로 끊기는 일이 생깁니다.

### ssh -G로 설정이 제대로 읽혔는지 확인

작성한 설정이 문법 오류 없이 잘 읽히는지, 실제로 어떤 값이 적용되는지 확인하려면 **접속하지 않고** `ssh -G`로 결과를 출력해 볼 수 있습니다.

```bash
ssh -G web-prod | grep -E '^(hostname|user|port|identityfile|identitiesonly|proxyjump) '
```

```text
user deploy
hostname 203.0.113.10
port 2222
identitiesonly yes
identityfile ~/.ssh/id_ed25519
```

`ssh -G app-internal`로 확인하면 `proxyjump bastion`도 함께 보입니다. 설정을 고치고 접속이 안 되면 `ssh -G 별칭`으로 먼저 의도한 값이 들어갔는지 확인하는 습관이 좋습니다.

`~/.ssh/config`는 다른 사용자가 쓸 수 있게 열려 있으면 SSH가 읽지 않습니다. 예를 들어 권한이 `666`이면 아래 오류가 납니다.

```text
Bad owner or permissions on /home/user/.ssh/config
```

```bash
chmod 600 ~/.ssh/config
```

Windows에서는 `C:\Users\user\.ssh\config`에 같은 형식으로 적으면 됩니다. 설정 파일이 커지면 `Include ~/.ssh/config.d/*.conf`로 파일을 나눠 관리할 수도 있습니다. 이 경우에도 `~/.ssh` 폴더와 포함된 파일의 권한은 사용자만 쓰게 유지하세요.

### 와일드카드와 첫 일치 규칙

`Host`에는 `*` 같은 패턴을 쓸 수 있습니다. 예를 들어 `Host web-*`라고 쓰면 `web-01`, `web-prod`처럼 `web-`으로 시작하는 모든 별칭에 적용됩니다.

여기서 가장 중요한 규칙은 **위에서부터 읽어 처음 일치한 값이 이긴다**는 것입니다. 아래처럼 `Host web-*`를 먼저 두고 `Host web-01`에서 `Port 2200`을 지정해도 앞의 `Port 2222`가 이깁니다.

```text
Host web-*
    User deploy
    Port 2222

Host web-01
    HostName 203.0.113.10
    Port 2200
```

실제로 `ssh -G web-01`을 실행하면 `user deploy`, `hostname 203.0.113.10`, `port 2222`가 나옵니다. `Port 2200`은 적용되지 않습니다. 그래서 **구체적인 Host를 위에, 공통 설정(`Host *`)을 맨 아래에** 두는 것이 기본입니다. 반대로 공통값을 먼저 쓰고 특정 호스트에서 덮어쓰고 싶다면, 순서를 바꾸지 말고 `Host *`를 맨 끝에 둔 상태에서 개별 블록을 위쪽에 배치하세요.

### ProxyJump로 중간 서버 거쳐 접속하기

내부망 서버(`198.51.100.20`)처럼 외부에서 바로 갈 수 없는 서버는 **점프 호스트(jump host)** 를 거쳐 접속합니다. 예전에는 `ProxyCommand ssh bastion nc ...` 같은 명령을 썼지만, 요즘 OpenSSH(7.3 이상)는 `ProxyJump`로 간단히 해결합니다. 점프 호스트에 `nc`가 없어도 SSH 연결 자체를 터널로 씁니다.

위의 `~/.ssh/config` 예제처럼 `Host app-internal` 블록에 `ProxyJump bastion`을 적어 두면 아래 한 줄이면 됩니다.

```bash
ssh app-internal
```

명령줄에서 일회성으로 쓰고 싶다면 `-J` 옵션을 씁니다.

```bash
ssh -J ubuntu@bastion.example.com app@198.51.100.20
```

점프 호스트를 두 단계 거칠 때는 쉼표로 이어 붙입니다.

```bash
ssh -J user1@host1.example.com,user2@host2.example.com user3@203.0.113.20
```

`ProxyJump`를 쓰려면 **점프 호스트에 내 공개키가 등록되어 있어야 하고**, 최종 목적지 서버에도 내 공개키가 등록되어 있어야 합니다. 목적지 서버의 `authorized_keys`에는 점프 호스트가 아니라 **내 PC의 공개키**를 넣으면 됩니다. 테스트 환경에서도 점프 역할의 sshd와 목적지 sshd를 각각 띄우고 `ssh app-internal` 한 번으로 두 홉을 통과해 접속되는 것을 확인했습니다.

## 4단계: ssh-agent와 ssh-add로 암호 입력 줄이기

passphrase가 걸린 개인키는 사용할 때마다 암호를 묻습니다. `ssh-agent`는 한 번 푼 키를 메모리에 기억해 두었다가 대신 서명해 주는 프로그램입니다. `ssh-add`로 키를 에이전트에 넣습니다.

```bash
eval "$(ssh-agent -s)"
```

```text
SSH_AUTH_SOCK=/tmp/ssh-XXXXXXXXXXXX/agent.1234; export SSH_AUTH_SOCK;
SSH_AGENT_PID=1234; export SSH_AGENT_PID;
echo Agent pid 1234;
```

그다음 키를 등록합니다. passphrase를 한 번 물어봅니다.

```bash
ssh-add ~/.ssh/id_ed25519
```

```text
Enter passphrase for /home/user/.ssh/id_ed25519:
Identity added: /home/user/.ssh/id_ed25519 (user@example.com)
```

제대로 들어갔는지 확인합니다.

```bash
ssh-add -l
```

```text
256 SHA256:<키마다 다른 지문> user@example.com (ED25519)
```

에이전트가 비어 있으면 `The agent has no identities.`가 나오고 종료 코드는 1입니다. `ssh-add -L`은 공개키 전체를 출력합니다.

| 명령 | 하는 일 |
|---|---|
| `ssh-add ~/.ssh/id_ed25519` | 키를 에이전트에 추가 |
| `ssh-add -l` | 등록된 키의 지문 목록 보기 |
| `ssh-add -L` | 등록된 공개키 전체 출력 |
| `ssh-add -d ~/.ssh/id_ed25519` | 특정 키만 제거 |
| `ssh-add -D` | 모든 키 제거 (`All identities removed.`) |
| `ssh-add -t 1h ~/.ssh/id_ed25519` | 1시간 뒤 자동 만료 |
| `ssh-add -c ~/.ssh/id_ed25519` | 사용할 때마다 확인 창(또는 터미널 확인) 띄움 |
| `ssh-agent -k` | 에이전트 종료 |

리눅스 데스크톱 중에는 로그인할 때 `ssh-agent`가 이미 실행되어 `SSH_AUTH_SOCK`이 잡혀 있는 경우도 많습니다. 먼저 `echo "$SSH_AUTH_SOCK"`으로 확인하고, 비어 있을 때만 `eval "$(ssh-agent -s)"`를 실행하세요. `~/.ssh/config`의 `Host *`에 `AddKeysToAgent yes`를 적어 두면 키를 처음 사용할 때 자동으로 에이전트에 등록됩니다(이 환경의 `ssh -G`에서 `addkeystoagent true`로 확인되는 옵션입니다). macOS에서는 키체인과 연동하는 `ssh-add --apple-use-keychain` 옵션을 함께 쓰는 경우도 있습니다.

한 가지 주의할 점은 **에이전트 포워딩(`ssh -A`)** 입니다. 포워딩을 켜면 원격 서버에서 내 에이전트 소켓을 쓸 수 있게 되는데, 그 서버의 root 권한을 가진 사람은 접속 중인 내 키로 다른 서버에 들어갈 수도 있습니다. 신뢰하는 점프 서버가 아니라면 `-A`를 쓰지 말고, 내부 서버에 갈 때는 `ProxyJump`를 쓰는 편이 안전합니다.

## 자주 겪는 SSH 오류와 해결

### Permission denied (publickey)

```text
user@server.example.com: Permission denied (publickey).
```

키 인증이 거절됐다는 뜻입니다. 서버가 "공개키 인증밖에 안 받는다"고 했는데 내가 제시한 키 중에 통과한 키가 없다는 의미입니다. 당황하지 말고 아래 순서로 좁혀 갑니다.

1. **계정 이름이 맞는지** 확인합니다. `ssh user@server.example.com`에서 `user`가 다르면 서버의 다른 홈 디렉터리의 `authorized_keys`를 보게 됩니다.
2. **어떤 키를 제시했는지** `ssh -vvv`로 봅니다. 출력이 많으니 아래 키워드만 골라 보면 편합니다.

```bash
ssh -vvv user@server.example.com 2>&1 | grep -E "Offering public key|Server accepts key|Authentications that can continue|No more authentication methods|Authenticated to"
```

실패할 때는 이런 흐름이 보입니다.

```text
debug1: Authentications that can continue: publickey
debug1: Offering public key: /home/user/.ssh/id_ed25519 ED25519 SHA256:<지문> explicit
debug1: Authentications that can continue: publickey
debug1: No more authentication methods to try.
user@server.example.com: Permission denied (publickey).
```

성공할 때는 `Offering public key` 다음에 `Server accepts key`가 나오고 `Authenticated to ... using "publickey"`로 이어집니다. `Offering public key` 자체가 보이지 않는다면 클라이언트가 키를 아예 읽지 못한 것이니 `IdentityFile` 경로와 권한을 봅니다.

3. **서버에 키가 들어갔는지** 확인합니다. 서버에서 아래 명령으로 등록된 키의 지문을 볼 수 있습니다.

```bash
ssh-keygen -lf ~/.ssh/authorized_keys
```

```text
256 SHA256:<지문> user@example.com (ED25519)
```

4. **권한을 확인합니다.** 내 PC의 개인키 `600`, 서버의 `~/.ssh` `700`, `authorized_keys` `600`입니다. `StrictModes`에 걸리면 서버 로그에 `Authentication refused: bad ownership or modes for ...`가 남습니다.
5. **서버 sshd 설정을 확인합니다.** `PubkeyAuthentication yes`인지, 계정이 `AllowUsers` 등으로 막히지 않았는지 봅니다. 서버에서 `sudo sshd -T | grep -E 'pubkeyauthentication|allowusers'`로 실제 적용값을 확인할 수 있습니다.
6. **다른 키가 먼저 끼어들지 않게** 테스트합니다.

```bash
ssh -i ~/.ssh/id_ed25519 -o IdentitiesOnly=yes user@server.example.com
```

서버 쪽 로그는 Debian·Ubuntu라면 `/var/log/auth.log`, RHEL 계열이라면 `/var/log/secure`에 남고, `journalctl -u ssh`로도 볼 수 있습니다. 실패한 시도는 아래처럼 기록됩니다.

```text
Failed publickey for user from 203.0.113.10 port 51234 ssh2: ED25519 SHA256:<지문>
Connection closed by authenticating user user 203.0.113.10 port 51234 [preauth]
```

### WARNING: UNPROTECTED PRIVATE KEY FILE!

개인키 파일 권한이 너무 열려 있으면 SSH가 키를 무시하고 접속을 거부합니다.

```text
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0644 for '/home/user/.ssh/id_ed25519' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
Load key "/home/user/.ssh/id_ed25519": bad permissions
user@server.example.com: Permission denied (publickey).
```

원인은 파일을 복사하거나 압축을 풀면서 권한이 `644` 등으로 바뀐 경우가 대부분입니다. 고치는 방법은 간단합니다.

```bash
chmod 600 ~/.ssh/id_ed25519
ls -l ~/.ssh/id_ed25519
```

```text
-rw------- 1 user user 411 ... /home/user/.ssh/id_ed25519
```

`~/.ssh` 폴더나 상위 디렉터리가 다른 사용자에게 열려 있는 경우도 있으니 `~/.ssh`는 `700`으로 맞춥니다.

### REMOTE HOST IDENTIFICATION HAS CHANGED!

서버에 처음 접속할 때 SSH는 서버의 **호스트 키**를 `~/.ssh/known_hosts`에 저장합니다. 그 뒤 같은 이름의 서버가 전과 다른 호스트 키를 보내면 아래처럼 크게 경고합니다.

```text
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the ED25519 key sent by the remote host is
SHA256:<새 지문>.
...
Host key for server.example.com has changed and you have requested strict checking.
Host key verification failed.
```

이 경고는 두 가지 경우에 나옵니다. 서버를 새로 설치했거나 호스트 키를 교체한 경우(정상적인 변경), 또는 누군가 중간에서 접속을 가로채는 경우(위험)입니다. **확인 없이 무조건 지우지 말고**, 먼저 서버 관리자나 서버 콘솔에서 실제 호스트 키 지문을 확인하세요.

```bash
# 서버에서 실행
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

지문이 예상한 값과 맞으면 내 PC의 `known_hosts`에서 옛 기록을 지웁니다.

```bash
ssh-keygen -R server.example.com
```

```text
# Host server.example.com found: line 3
known_hosts updated.
Original contents retained as known_hosts.old
```

22번이 아닌 포트로 접속했다면 `known_hosts`에는 `[server.example.com]:2222` 형태로 저장되므로, `ssh-keygen -R '[server.example.com]:2222'`처럼 대괄호와 포트를 함께 넘깁니다. `ssh-keygen -R`은 해시로 저장된 `known_hosts` 항목도 함께 처리하고, 원본은 `known_hosts.old`로 남겨 둡니다. 지운 뒤 다시 접속해서 새 지문을 확인하세요.

처음 접속하는 서버인데 `Host key verification failed.`가 나는 경우도 있습니다. 스크립트처럼 확인 창을 띄울 수 없는 환경에서 `StrictHostKeyChecking=yes`를 걸어 두면, 모르는 호스트에 대해 `No ED25519 host key is known for ... and you have requested strict checking.` 메시지와 함께 실패합니다. 이때는 한 번 대화형으로 접속해 지문을 확인하거나, 아래처럼 서버가 제공하는 호스트 키의 지문을 미리 확인해 두고 `known_hosts`에 추가합니다.

```bash
ssh-keyscan -t ed25519 server.example.com | ssh-keygen -lf -
```

```text
256 SHA256:<서버 호스트 키 지문> server.example.com (ED25519)
```

이 지문을 서버 관리자에게 받은 값과 대조해 확인한 뒤에만 신뢰하세요.

### Too many authentication failures

에이전트에 키가 여러 개 있을 때 이런 메시지로 끊기는 경우가 있습니다.

```text
Received disconnect from 203.0.113.10 port 22:2: Too many authentication failures
Disconnected from 203.0.113.10 port 22
```

원인은 SSH 클라이언트가 에이전트에 든 키를 **하나씩 모두 시도하다가** 서버의 `MaxAuthTries`(이 실습 환경 기본값 6)를 넘겼기 때문입니다. 해결은 `~/.ssh/config`에서 해당 호스트에 `IdentityFile`과 `IdentitiesOnly yes`를 지정해 필요한 키만 시도하게 하는 것입니다.

```text
Host server
    HostName 203.0.113.10
    User deploy
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

임시로는 `ssh-add -D`로 에이전트를 비운 뒤 다시 추가해 보거나, `ssh -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519 user@server.example.com`처럼 실행하면 됩니다. 테스트에서도 에이전트에 키 4개를 넣고 `MaxAuthTries=2`인 sshd에 접속했을 때는 위 메시지로 끊겼지만, `IdentitiesOnly yes`와 `IdentityFile`을 지정한 같은 명령은 바로 성공했습니다.

### Bad owner or permissions on ~/.ssh/config

앞서 `~/.ssh/config` 권한을 다룰 때 본 오류입니다.

```text
Bad owner or permissions on /home/user/.ssh/config
```

SSH는 설정 파일이 다른 사용자에게 쓰기 가능하면 그 파일을 무시하고 오류를 냅니다. `chmod 600 ~/.ssh/config`로 고치고, 파일 소유자가 현재 사용자(`user`)인지도 `ls -l`로 확인하세요. `sudo`로 만든 파일이라 소유자가 root로 바뀐 경우라면 `chown user:user ~/.ssh/config`로 되돌립니다.

### 연결 자체가 안 될 때 (Connection refused·timeout)

인증 메시지가 나오기도 전에 연결이 안 되는 경우는 대개 서버 쪽 문제입니다.

| 증상 | 흔한 원인 | 확인할 것 |
|---|---|---|
| `ssh: connect to host ... port 22: Connection refused` | sshd가 중지됐거나 다른 포트에서 동작 | 서버에서 `systemctl status ssh`, `ss -tlnp` |
| 연결 시간 초과(timeout) | 방화벽·클라우드 보안 그룹이 포트를 막음, IP/포트 오타 | 보안 그룹 인바운드 규칙, 서버 방화벽(ufw·firewalld) |
| `No route to host` | 네트워크 경로가 없음, 서버가 내려감 | 서버 상태, 같은 네트워크인지 확인 |
| `Connection closed by ... [preauth]` | sshd 접속 제한(`AllowUsers`·`MaxStartups`·방화벽) | 서버 sshd 로그 |
| `Host key verification failed.` | 위의 호스트 키 경고 또는 미등록 호스트 | `known_hosts`, `ssh-keyscan` |

서버에서 `ss -tlnp`로 실제로 어느 포트를 sshd가 듣고 있는지 확인하는 방법은 [ss 명령어](/linux/linux-20-ss-port-check/) 글에서 더 자세히 다뤘습니다. `sshd`가 왜 멈췄는지 찾을 때는 [journalctl 사용법](/linux/linux-18-journalctl-logs/)이 유용합니다.

## 서버 보안 강화: PasswordAuthentication no 안전하게 적용하기

키 인증이 잘 되는 것을 확인했다면 이제 서버에서 비밀번호 로그인을 끌 차례입니다. 비밀번호 로그인을 열어 두면 아무리 키를 잘 만들어도 비밀번호 무차별 대입 공격이 계속 시도됩니다.

### sshd_config 설정 예시

Ubuntu·Debian 계열은 `/etc/ssh/sshd_config.d/`에 설정 파일을 넣어 두는 방식이 일반적입니다. 아래는 강화 설정 예시입니다.

```text
# /etc/ssh/sshd_config.d/00-hardening.conf
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
MaxAuthTries 3
```

각 줄의 의미는 다음과 같습니다.

| 설정 | 의미 | 이 환경 sshd 기본값 |
|---|---|---|
| `PubkeyAuthentication yes` | 공개키 인증 허용 | `yes` |
| `PasswordAuthentication no` | 비밀번호 로그인 금지 | `yes` |
| `KbdInteractiveAuthentication no` | 키보드 대화형 인증(PAM 인증 포함) 금지 | `yes` |
| `PermitRootLogin no` | root 직접 로그인 금지 | `without-password`(키만 허용) |
| `MaxAuthTries 3` | 인증 시도 횟수 제한 | `6` |

기본값은 이 실습 환경(Debian 13, OpenSSH 10.0p2)의 `sshd -T` 출력에서 확인한 값입니다. 배포판이나 버전에 따라 약간 다를 수 있으니 서버에서 `sudo sshd -T`로 직접 확인하세요. `PermitRootLogin`은 `no`로 완전히 막거나, root 키 접속이 필요하면 `prohibit-password`(기본값)로 두고 일반 계정으로 접속한 뒤 `sudo`를 쓰는 편이 좋습니다.

여기서 중요한 함정이 하나 있습니다. **sshd_config는 먼저 나온 값이 이깁니다.** Ubuntu 클라우드 이미지에는 `/etc/ssh/sshd_config.d/50-cloud-init.conf`에 `PasswordAuthentication yes`가 들어 있는 경우가 있는데, 그보다 늦은 번호의 파일(예: `99-hardening.conf`)에 `PasswordAuthentication no`를 써도 앞의 `yes`가 이깁니다. 테스트에서도 `50-cloud-init.conf`의 `yes`가 `99-hardening.conf`의 `no`를 덮어썼고, `00-hardening.conf`로 번호를 앞에 두었을 때 `no`가 적용됐습니다. 그래서 파일 이름을 `00-hardening.conf`처럼 앞 번호로 두거나, 기존 설정 파일의 값을 직접 고친 뒤 **반드시 `sshd -T`로 최종값을 확인**해야 합니다.

또한 `/etc/ssh/sshd_config`에 `Include /etc/ssh/sshd_config.d/*.conf` 줄이 있는지도 확인하세요. 이 줄이 없으면 드롭인 파일이 읽히지 않습니다.

```bash
grep -i '^Include' /etc/ssh/sshd_config
```

### 문법 검사와 적용

설정 파일을 고친 뒤에는 **적용 전에 문법을 검사**합니다. `sshd -t`는 문제가 없으면 아무것도 출력하지 않고 종료 코드 0으로 끝납니다.

```bash
sudo sshd -t
```

값을 잘못 적으면 아래처럼 위치와 함께 알려 줍니다.

```text
/etc/ssh/sshd_config.d/00-hardening.conf line 2: unsupported option "maybe".
```

문법 검사가 통과하면 실제 값을 확인합니다.

```bash
sudo sshd -T | grep -E '^(passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication|permitrootlogin|maxauthtries) '
```

```text
maxauthtries 3
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
```

그다음 서버에 설정을 다시 읽으라고 알립니다. `reload`는 새 연결부터 설정을 적용하고 기존 접속은 유지하므로 `restart`보다 안전합니다.

```bash
# Debian·Ubuntu
sudo systemctl reload ssh
# RHEL·Rocky·Fedora 계열
sudo systemctl reload sshd
```

### 잠기지 않도록 하는 순서

`PasswordAuthentication no`를 잘못 적용하면 새 접속이 모두 막혀 서버에 들어가지 못할 수 있습니다. 아래 순서를 지키면 잠기는 사고를 크게 줄일 수 있습니다.

1. **이미 키로 로그인된 터미널을 그대로 열어 둡니다.** 설정을 되돌릴 수 있는 생명줄입니다.
2. 설정 파일을 고치고 `sudo sshd -t`로 문법을 검사합니다.
3. `sudo systemctl reload ssh`로 적용합니다.
4. **창을 닫지 말고 새 터미널에서** 다른 SSH 세션으로 접속을 시도합니다. `ssh user@server.example.com`으로 키 로그인이 되는지, `sudo sshd -T`가 의도한 값인지 확인합니다.
5. 새 터미널 접속이 성공하면 그때 기존 터미널을 닫습니다.
6. 실패했다면 위에서 열어 둔 기존 터미널에서 설정 파일을 되돌리고 다시 `reload`합니다.

클라우드 서버라면 서비스 제공자의 **웹 콘솔(직렬 콘솔·VNC)** 에 접근할 수 있는지 미리 확인해 두세요. SSH가 막혔을 때 콘솔로 들어가 설정을 되돌리는 것이 최후의 안전장치입니다. 또 서버 앞단의 보안 그룹·방화벽에서 SSH 포트를 내 IP로만 제한해 두면 비밀번호 인증을 끄지 못한 상황에서도 공격 노출을 크게 줄일 수 있습니다. SSH 포트를 다른 번호로 바꾸는 것은 자동화된 스캔을 줄이는 정도의 효과만 있으니, 그것만으로 보안이 된다고 생각하지 말고 키 인증과 방화벽을 기본으로 삼으세요.

### 키 관리 체크리스트

- [ ] 개인키에 passphrase를 걸었다.
- [ ] 개인키 파일 권한이 `600`, `~/.ssh`가 `700`이다.
- [ ] 기기마다 키를 따로 만들고 주석(`-C`)으로 구분했다(예: `laptop-2026@example.com`).
- [ ] 잃어버린 노트북의 공개키는 서버 `authorized_keys`에서 그 줄을 삭제했다.
- [ ] 개인키를 Git 저장소·클라우드 공유 폴더·메신저에 올리지 않았다(`id_ed25519`는 `.gitignore` 대상).
- [ ] 서버에서 `PasswordAuthentication no`와 `PermitRootLogin no`(또는 `prohibit-password`)를 확인했다.
- [ ] 호스트 키 지문을 관리자에게 받은 값과 대조하는 절차를 마련했다.
- [ ] `~/.ssh/config`에는 필요한 호스트만 적고, `IdentityFile`·`IdentitiesOnly yes`로 키를 명시했다.

## 마무리: 한 장 요약

SSH 키 인증의 전체 흐름을 다시 정리하면 이렇습니다.

| 단계 | 내 PC(클라이언트) | 서버 |
|---|---|---|
| 키 만들기 | `ssh-keygen -t ed25519 -C "user@example.com"` | — |
| 공개키 등록 | `ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server.example.com` | `~/.ssh/authorized_keys` (권한 `600`) |
| 접속 설정 | `~/.ssh/config`의 `Host 별칭` + `HostName`·`User`·`Port`·`IdentityFile` | `sshd_config`에서 `PubkeyAuthentication yes` |
| 반복 암호 입력 줄이기 | `ssh-agent` + `ssh-add ~/.ssh/id_ed25519` | — |
| 비밀번호 로그인 끄기 | — | `PasswordAuthentication no` 적용 후 새 터미널로 확인 |

처음 세팅할 때는 꼭 이 순서대로 하세요. **키를 만들고 → 공개키를 서버에 등록하고 → 키로 접속이 되는 것을 확인한 뒤에 → 비밀번호 로그인을 끈다.** 이 순서만 지키면 서버에 잠기는 일도, `Permission denied (publickey)`에 막혀 헤매는 일도 훨씬 줄어듭니다.

오류가 났을 때는 `ssh -vvv`로 클라이언트 쪽에서 어떤 키를 제시했는지 보고, 서버 로그에서 왜 거절했는지 확인하는 것이 가장 빠른 길입니다. 키 파일 권한(`600`), `~/.ssh` 권한(`700`), `authorized_keys` 권한(`600`) 세 가지는 가장 흔한 원인이니 먼저 의심해 보세요.

이 글의 명령과 출력은 OpenSSH 10.0p2(Debian 13) 환경에서 실제로 실행해 확인했습니다. 서버 보안의 기본 개념(인증·인가·암호화)을 더 넓게 보고 싶다면 [보안 기초 #01](/network/security-01-authn-authz-crypto-hash/) 글도 함께 읽어 보시길 권합니다.
