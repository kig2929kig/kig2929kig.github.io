---
layout: single
title: "SSH 포트포워딩: 로컬·원격 터널"
excerpt: "ssh -L·-R·-D로 로컬·원격 포트 포워딩과 SOCKS5 터널 여는 법을 ~/.ssh/config·오류 해결과 함께 정리했습니다."
classes: wide
toc: true
date: 2026-12-21 09:16:18 +0900
categories: [Network]
tags: [네트워크, 리눅스, 보안, 서버 구축]
---

> **한눈에 보기**
> 1. **로컬 포워딩(`-L`)**: `ssh -N -L 127.0.0.1:18080:127.0.0.1:8080 lab` → 내 PC의 `18080`으로 접속하면 서버가 `127.0.0.1:8080`에 연결합니다.
> 2. **원격 포워딩(`-R`)**: `ssh -N -R 127.0.0.1:19090:127.0.0.1:8080 lab` → 서버의 `19090`으로 접속하면 내 PC가 `127.0.0.1:8080`에 연결합니다.
> 3. **동적 포워딩(`-D`)**: `ssh -N -D 127.0.0.1:11080 lab` → `127.0.0.1:11080`이 SOCKS5 프록시가 되어 원하는 목적지로 서버를 거쳐 나갑니다.
> 4. 자주 쓰는 터널은 `~/.ssh/config`에 `LocalForward`·`RemoteForward`·`DynamicForward`로 적어 두고 `ssh -N tunnel-lab` 한 줄로 엽니다. 포트가 이미 쓰이고 있으면 `ExitOnForwardFailure yes`로 즉시 실패하게 만드세요.

안녕하세요! 오늘은 SSH의 꽃이라고도 할 수 있는 **SSH 포트 포워딩(SSH 터널링)** 을 정리해 보겠습니다. SSH로 서버에 들어가서 작업만 하다 보면, 조금 더 실무적인 순간이 옵니다. 외부에 열려 있지 않은 데이터베이스에 내 PC의 도구로 접속하고 싶다거나, 공인 IP 뒤에 있는 서버에서 내 PC의 개발 서버로 접속하게 해야 한다거나, 카페·사내 네트워크에서 브라우저 트래픽을 내 서버를 거쳐 보내고 싶을 때가 그렇습니다.

이때 방화벽에 구멍을 뚫거나 새 VPN을 세울 필요 없이, **이미 열려 있는 SSH 연결 하나에 통로를 하나 더 얹는 것**이 포트 포워딩입니다. SSH가 해 주는 암호화·인증을 그대로 쓰기 때문에 설정도 짧습니다. 다만 `-L`과 `-R`의 방향을 헷갈리거나, `GatewayPorts`·`AllowTcpForwarding` 같은 서버 설정에 막히거나, 포트 충돌 메시지를 보고 어디가 문제인지 찾지 못해 시간을 보내기 쉽습니다.

SSH 키 인증과 `~/.ssh/config` 기본 사용법은 [SSH 키 인증과 config 설정](/linux/ssh-key-auth-config-guide/) 글에서 다뤘으니, 이 글은 그 위에 **포워딩을 얹는 방법**에 집중합니다. 글에 나오는 명령과 출력은 모두 **OpenSSH 10.0p2(Debian 13)** 환경에서 실제로 실행해 확인했고, 서버 주소와 계정은 문서용 예시(`127.0.0.1`, `example.com`, `labuser`)만 씁니다.

## SSH 포트 포워딩 한눈에 이해하기

SSH 포트 포워딩은 한마디로 **SSH 클라이언트와 SSH 서버 사이에 이미 있는 암호화된 관을, 다른 서비스가 드나드는 통로로 빌려 쓰는 것**입니다. 관을 여는 쪽(누가 `listen` 하는가)과 실제 목적지에 접속하는 쪽이 누구인지가 핵심이고, 이 조합에 따라 세 가지 모양이 있습니다.

```text
[내 PC (ssh 클라이언트)]                      [서버 (sshd)]
  curl 127.0.0.1:18080 ── -L ──▶  SSH 터널(2230)  ──▶  127.0.0.1:8080 (서버가 접속)
  (서버) 127.0.0.1:19090 ◀── -R ──  SSH 터널(2230)  ◀──  내 PC가 127.0.0.1:8080에 접속
  curl 127.0.0.1:11080 ── -D ──▶  SSH 터널(2230)  ──▶  요청마다 지정한 host:port (서버가 접속)
```

| 구분 | `-L` 로컬 포워딩 | `-R` 원격 포워딩 | `-D` 동적 포워딩 |
|---|---|---|---|
| 명령 모양 | `-L [내주소:]내포트:대상호스트:대상포트` | `-R [서버주소:]서버포트:대상호스트:대상포트` | `-D [내주소:]내포트` |
| 포트를 듣는 곳 | 내 PC의 ssh 클라이언트 | 서버의 sshd | 내 PC의 ssh 클라이언트 |
| 대상에 접속하는 곳 | 서버(sshd) | 내 PC(ssh) | 서버(sshd) |
| 목적지 | 매번 같은 한 곳 | 매번 같은 한 곳 | 접속할 때마다 애플리케이션이 지정 |
| 대표 용도 | 서버 내부 DB·관리 페이지를 내 PC로 | NAT·방화벽 뒤 내 서비스를 서버 쪽에 노출 | 브라우저·앱 전체를 서버 경유 SOCKS5 프록시로 |
| 서버 설정 영향 | `AllowTcpForwarding`, `PermitOpen` | `AllowTcpForwarding`, `GatewayPorts`, `PermitListen` | `AllowTcpForwarding`, `PermitOpen` |

방향을 외우는 팁은 간단합니다. **`-L`은 Local, 내 PC가 듣는다. `-R`은 Remote, 서버가 듣는다.** 그리고 `대상호스트:대상포트`는 듣는 쪽이 아니라 **반대쪽에서 접속할 대상**입니다. `-L 18080:db.internal:5432`라면 "내 PC 18080으로 들어온 연결을 **서버가** `db.internal:5432`로 보내 준다"는 뜻이고, `-R 19090:127.0.0.1:8080`이라면 "서버 19090으로 들어온 연결을 **내 PC가** `127.0.0.1:8080`으로 보내 준다"는 뜻입니다.

## 실습 환경과 예제 표기

이 글의 출력은 **Debian 13 기반 OpenSSH 10.0p2**에서 실제로 실행한 결과입니다.

```bash
ssh -V
```

```text
OpenSSH_10.0p2 Debian-7+deb13u4, OpenSSL 3.5.9 29 Sep 2026
```

실습은 한 대의 리눅스 PC에서 "내 PC"와 "서버"를 둘 다 흉내 내어 구성했습니다.

- `127.0.0.1:2230`에 테스트용 `sshd`를 띄우고, `~/.ssh/config`의 `Host lab`으로 접속합니다(계정 이름은 `labuser`).
- 서버 쪽에서만 접근할 서비스 역할로 `127.0.0.1:8080`에 작은 테스트용 HTTP 서버를 띄웠습니다. 응답 본문이 `hello from web-8080 path=...` 형태라서 어느 백엔드가 답했는지 구분할 수 있습니다.
- 테스트 서버 설정을 바꿔 가며 확인해야 할 때는 `127.0.0.1:2232`·`2234`처럼 포트를 달리한 `sshd`를 하나 더 띄워 재현했고, 어느 서버인지 본문에 함께 적었습니다.

그래서 글의 출력에는 양쪽 주소가 모두 `127.0.0.1`로 보입니다. 실제 서버에 적용할 때는 해당 자리를 본인 환경에 맞게 바꿔 읽어 주세요. 예를 들어 서버 쪽 `127.0.0.1:8080`은 `db.internal:5432`, `192.0.2.10:3306`처럼 **서버에서 접근할 수 있는 주소**가 되고, 접속 대상 `lab`은 `user@server.example.com`이나 `~/.ssh/config`의 별칭이 됩니다.

## 1단계: 로컬 포워딩(-L) — 서버 쪽 서비스를 내 PC로

로컬 포워딩은 가장 많이 쓰는 형태입니다. **내 PC의 특정 포트로 들어온 연결을, SSH 서버가 대신 목적지에 연결해 주는 것**입니다. 서버의 방화벽 안쪽에 있는 데이터베이스(`db.internal:5432`)나 관리 페이지(`192.0.2.10:80`)를 내 PC의 `localhost` 주소처럼 쓰고 싶을 때 씁니다.

문법은 `-L [내_바인드_주소:]내_포트:대상_호스트:대상_포트`입니다. 아래는 내 PC의 `127.0.0.1:18080`을 열어 서버 쪽 `127.0.0.1:8080`으로 연결하는 예입니다.

```bash
ssh -N -f -M -S ~/.ssh/ctl-lab.sock -L 127.0.0.1:18080:127.0.0.1:8080 lab
```

옵션을 하나씩 보면 이렇습니다.

| 옵션 | 하는 일 |
|---|---|
| `-N` | 원격 명령(셸)을 실행하지 않고 포워딩만 합니다. 터널 전용 세션 |
| `-f` | 인증이 끝나면 백그라운드로 물러납니다. 터미널을 계속 쓰고 싶을 때 |
| `-M -S ~/.ssh/ctl-lab.sock` | 제어 소켓(ControlMaster)을 만들어, 이미 열린 이 세션에 `-O check`·`-O exit`이나 추가 포워딩을 보낼 수 있게 합니다 |
| `-L 127.0.0.1:18080:127.0.0.1:8080` | 내 PC `127.0.0.1:18080`으로 들어온 연결을 서버가 `127.0.0.1:8080`으로 보냅니다 |

제어 소켓(`-M -S`)은 없어도 터널은 동작합니다. 다만 백그라운드로 띄운 `ssh`를 나중에 찾아 끄기 어렵기 때문에, 관리용으로 하나 만들어 두면 편합니다(5단계에서 자세히 다룹니다).

실제로 어느 프로세스가 어떤 포트를 듣고 있는지 확인해 봅니다. `ss -ltn`의 `Local Address:Port` 열을 보면 됩니다.

```bash
ss -ltnH 2>/dev/null | grep -E ':(18080|8080) ' | tr -s ' ' | sort -k4
```

```text
LISTEN 0 0 127.0.0.1:18080 0.0.0.0:*
LISTEN 0 0 127.0.0.1:8080 0.0.0.0:*
```

`18080`은 내 PC의 ssh 클라이언트가 새로 연 포트이고, `8080`은 원래부터 테스트용 HTTP 서버가 듣고 있던 포트입니다. 이제 `18080`으로 요청을 보내 보겠습니다.

```bash
curl -sS http://127.0.0.1:18080/hello
```

```text
hello from web-8080 path=/hello
```

```bash
curl -sS -w 'HTTP %{http_code}\n' http://127.0.0.1:18080/admin
```

```text
hello from web-8080 path=/admin
HTTP 200
```

`18080`으로 보낸 `/hello`와 `/admin` 요청이 모두 `web-8080` 백엔드에서 처리됐습니다. 흐름을 따라가 보면 `curl` → 내 PC의 ssh 클라이언트(`18080`) → SSH 터널(`2230`) → 서버의 sshd → `127.0.0.1:8080` 순서입니다. 대상 서비스 입장에서는 sshd가 연결해 온 것으로 보입니다.

실전에서는 목적지와 포트만 바꿔 쓰면 됩니다.

```bash
# 서버 내부 PostgreSQL을 내 PC의 15432로
ssh -N -L 127.0.0.1:15432:db.internal:5432 lab
# 서버에서만 접근되는 관리 페이지(192.0.2.10:80)를 내 PC의 18080으로
ssh -N -L 127.0.0.1:18080:192.0.2.10:80 lab
# 여러 개를 한 번에 열기
ssh -N -L 127.0.0.1:15432:db.internal:5432 -L 127.0.0.1:16379:cache.internal:6379 lab
```

여기서 잊지 말 점은 **대상 호스트 이름은 서버 쪽에서 해석된다**는 것입니다. `db.internal`이라는 이름이 내 PC DNS에는 없어도 서버가 찾을 수 있으면 됩니다. 반대로 내 PC에만 있는 이름을 적으면 서버가 해석하지 못합니다.

### 바인드 주소: 기본은 127.0.0.1, 0.0.0.0은 만능이 아닙니다

`-L`에서 내 주소를 생략하면 루프백(`127.0.0.1`)에만 바인드됩니다. 아래처럼 같은 제어 소켓으로 두 가지 경우를 추가해 비교해 봤습니다.

```bash
ssh -N -f -S ~/.ssh/ctl-lab.sock -L 0.0.0.0:18081:127.0.0.1:8080 lab
ssh -N -f -S ~/.ssh/ctl-lab.sock -L 18082:127.0.0.1:8080 lab
```

```bash
ss -ltnH 2>/dev/null | grep -E ':(18081|18082) ' | tr -s ' ' | sort -k4
```

```text
LISTEN 0 0 0.0.0.0:18081 0.0.0.0:*
LISTEN 0 0 127.0.0.1:18082 0.0.0.0:*
```

- `-L 0.0.0.0:18081:...`처럼 주소를 직접 쓰면 `0.0.0.0:18081`로 **모든 네트워크 인터페이스에 열립니다**. 같은 LAN이나 Wi-Fi에 있는 다른 기기에서도 내 PC의 `18081`에 접속할 수 있게 되는 것이니, 정말 필요할 때만 쓰세요.
- `-L 18082:...`처럼 주소를 생략하면 위처럼 `127.0.0.1:18082`로 **루프백에만** 열립니다. 같은 PC의 다른 사용자나 다른 프로그램만 접근할 수 있습니다.

보안을 생각하면 평소에는 `127.0.0.1:내포트:...`처럼 주소를 명시하는 습관이 좋습니다.

## 2단계: 원격 포워딩(-R) — 내 PC 서비스를 서버 쪽에 노출

원격 포워딩은 반대 방향입니다. **서버의 특정 포트로 들어온 연결을, 터널을 거쳐 내 PC가 목적지에 연결해 주는 것**입니다. 내 PC가 NAT나 방화벽 뒤에 있어서 외부에서 직접 들어올 수 없을 때, 내 PC의 개발 서버(예: `8080`)를 서버의 `19090`으로 접근할 수 있게 만들 때 씁니다. 원격 지원, 웹훅 수신 테스트, 임시 시연에도 유용합니다.

문법은 `-R [서버_바인드_주소:]서버_포트:대상_호스트:대상_포트`입니다. 아래는 서버의 `127.0.0.1:19090`으로 들어온 연결을 내 PC의 `127.0.0.1:8080`으로 보내는 예입니다.

```bash
ssh -N -f -S ~/.ssh/ctl-lab.sock -R 127.0.0.1:19090:127.0.0.1:8080 lab
```

```bash
ss -ltnH 2>/dev/null | grep -E ':19090 ' | tr -s ' ' | sort -k4
```

```text
LISTEN 0 0 127.0.0.1:19090 0.0.0.0:*
```

아까와 반대로 이번에는 `19090`을 듣는 것이 **서버(sshd)** 쪽입니다. (한 대에서 실습하고 있어서 여기서는 주소가 똑같이 `127.0.0.1`로 보이지만, 실제로는 서버의 주소입니다.) 이제 이 포트로 요청을 보내면 터널을 타고 내 PC의 `8080` 백엔드에 닿습니다.

```bash
curl -sS http://127.0.0.1:19090/hello
```

```text
hello from web-8080 path=/hello
```

응답이 `web-8080`에서 왔습니다. 서버의 `19090`으로 들어온 요청이 SSH 터널을 거쳐 내 PC의 `127.0.0.1:8080`에 연결된 것입니다.

### GatewayPorts: 원격 포워딩이 외부에 열리는지 결정하는 서버 설정

원격 포워딩은 **서버의 포트를 여는 일**이기 때문에 sshd가 기본적으로 안전한 쪽으로 제한합니다. `GatewayPorts`의 기본값은 `no`여서, 클라이언트가 `0.0.0.0`이나 `*`를 요청해도 **루프백(`127.0.0.1`)에만 바인드**됩니다. 아래는 `0.0.0.0:19091`을 요청해 본 결과입니다.

```bash
ssh -N -f -S ~/.ssh/ctl-lab.sock -R 0.0.0.0:19091:127.0.0.1:8080 lab
```

```bash
ss -ltnH 2>/dev/null | grep -E ':19091 ' | tr -s ' ' | sort -k4
```

```text
LISTEN 0 0 127.0.0.1:19091 0.0.0.0:*
```

분명히 `0.0.0.0`을 요청했는데 실제로는 `127.0.0.1:19091`로 열렸습니다. 서버 밖에서는 접속할 수 없습니다. 반대로 서버의 `sshd_config`에 `GatewayPorts clientspecified`를 넣은 테스트 서버(`127.0.0.1:2232`)에서는 요청한 주소가 그대로 반영됩니다.

```bash
ssh -N -f -M -S ~/.ssh/ctl-gw.sock -p 2232 -R 0.0.0.0:19093:127.0.0.1:8080 lab
```

```bash
ss -ltnH 2>/dev/null | grep -E ':19093 ' | tr -s ' ' | sort -k4
```

```text
LISTEN 0 0 0.0.0.0:19093 0.0.0.0:*
```

```bash
ssh -S ~/.ssh/ctl-gw.sock -O exit lab
```

```text
Exit request sent.
```

세 가지 값의 차이는 아래와 같습니다.

| `GatewayPorts` | 동작 | 쓰는 경우 |
|---|---|---|
| `no` (기본값) | 원격 포워딩을 서버의 `127.0.0.1`에만 바인드. 클라이언트가 `0.0.0.0`·`*`를 요청해도 무시 | 기본. 서버 안에서만 쓰는 터널 |
| `clientspecified` | 클라이언트가 지정한 주소로 바인드. 주소를 생략하면 루프백 | 정말 필요한 포트만 클라이언트가 골라 외부에 열 때 |
| `yes` | 주소와 관계없이 항상 `0.0.0.0`(모든 인터페이스)에 바인드 | 서버 전체를 터널 게이트웨이로 쓸 때(주의 필요) |

`GatewayPorts yes`나 `clientspecified`로 서버 포트가 `0.0.0.0`에 열리면, 방화벽이나 보안 그룹이 허용한 모든 곳에서 접속을 시도할 수 있습니다. SSH 로그인 권한이 있는 사람이면 누구나 서버의 어떤 주소로든 통로를 열 수 있다는 뜻이기도 합니다. 필요할 때만, 가능하면 `clientspecified`로, 그리고 방화벽에서 허용 대상을 좁혀 두세요.

참고로 `-R 0:127.0.0.1:8080`처럼 포트 자리에 `0`을 적으면 sshd가 빈 포트를 골라 주고, ssh 클라이언트가 `Allocated port <번호> for remote forward to 127.0.0.1:8080` 같은 메시지로 알려 줍니다(실측). 서버에 어떤 포트가 비어 있는지 미리 알기 어려울 때 유용합니다.

## 3단계: 동적 포워딩(-D) — SOCKS5 프록시 하나로

`-L`과 `-R`은 "어디로 보낼지"가 미리 정해져 있습니다. `-D`는 다릅니다. **내 PC에 SOCKS5 프록시 서버를 열고, 애플리케이션이 요청할 때마다 목적지를 골라 SSH 서버가 대신 연결해 주는 것**입니다. 브라우저의 프록시 설정이나 `curl`의 프록시 옵션에 `127.0.0.1:11080`만 넣으면, 그 앱의 트래픽이 SSH 터널을 거쳐 서버에서 나갑니다.

문법은 `-D [바인드_주소:]내포트` 하나뿐입니다.

```bash
ssh -N -f -S ~/.ssh/ctl-lab.sock -D 127.0.0.1:11080 lab
```

```bash
ss -ltnH 2>/dev/null | grep -E ':11080 ' | tr -s ' ' | sort -k4
```

```text
LISTEN 0 0 127.0.0.1:11080 0.0.0.0:*
```

이제 `127.0.0.1:11080`으로 들어온 SOCKS5 요청마다 ssh가 서버에 "이 목적지로 연결해 달라"고 요청합니다. `curl`로 확인해 봅니다.

```bash
curl -sS --socks5-hostname 127.0.0.1:11080 http://127.0.0.1:8080/hello
```

```text
hello from web-8080 path=/hello
```

`curl`이 SOCKS5를 거치는 모습은 `-v`로 볼 수 있습니다.

```bash
curl -sv -o /dev/null --socks5-hostname 127.0.0.1:11080 http://127.0.0.1:8080/probe 2>&1 | grep 'SOCKS5'
```

```text
* SOCKS5 connect to 127.0.0.1:8080 (remotely resolved)
* SOCKS5 request granted.
```

`socks5h`(=`--socks5-hostname`)는 **호스트 이름의 DNS 해석까지 서버 쪽에서** 합니다. `--socks5`(=`socks5://`)는 이름을 내 PC에서 먼저 IP로 바꾼 뒤 서버에 넘깁니다. 사내 DNS에서만 보이는 이름(`intranet.internal` 같은)에 접근하려면 `socks5h`를 쓰세요. 브라우저에서도 Firefox의 경우 SOCKS v5 프록시를 `127.0.0.1:11080`으로 잡고 "SOCKS v5를 사용할 때 프록시 DNS"를 켜면 같은 효과를 냅니다.

주의할 점은 `-D`가 **HTTP 프록시가 아니라 SOCKS 프록시**라는 것입니다. `curl http://127.0.0.1:11080/`처럼 HTTP 프록시인 척 직접 호출하면 실패합니다(실습에서는 `curl: (52) Empty reply from server`). 반드시 `--socks5-hostname 127.0.0.1:11080`이나 `-x socks5h://127.0.0.1:11080`처럼 SOCKS5 용도로 지정하세요.

## 4단계: 백그라운드 세션 관리 — -N·-f·제어 소켓·ExitOnForwardFailure

1~3단계에서는 `-N -f -M -S ~/.ssh/ctl-lab.sock`으로 터널을 백그라운드에 띄웠습니다. `-f`로 백그라운드로 간 `ssh`는 프로세스 ID를 따로 남기지 않기 때문에, 제어 소켓으로 상태를 확인하고 종료합니다.

```bash
ssh -S ~/.ssh/ctl-lab.sock -O check lab
```

```text
Master running (pid=<PID>)
```

`Master running (pid=12345)`처럼 실행 중임을 알려 줍니다. PID 숫자는 실행마다 달라집니다. 터널을 닫을 때는 `-O exit`를 보냅니다.

```bash
ssh -S ~/.ssh/ctl-lab.sock -O exit lab
```

```text
Exit request sent.
```

```bash
ss -ltnH 2>/dev/null | grep -cE ':(18080|18081|18082|19090|19091|11080) '
```

```text
0
```

`grep -c`가 `0`을 출력했으니, 그 세션이 열었던 포워딩 포트(`18080`·`18081`·`18082`·`19090`·`19091`·`11080`)이 모두 닫혔습니다. 이 세션에 추가로 열었던 포워딩도 `-O exit` 한 번에 함께 닫힙니다.

### 포트 충돌과 ExitOnForwardFailure: 조용히 실패하지 않게

터널을 띄울 때 가장 흔한 문제는 **포트가 이미 쓰이고 있는 것**입니다. 일단 같은 포트(`127.0.0.1:18080`)를 쓰는 세션을 다시 띄운 상태에서, 같은 포트로 한 번 더 포워딩을 요청해 봅니다.

```bash
ssh -N -f -M -S ~/.ssh/ctl-lab.sock -L 127.0.0.1:18080:127.0.0.1:8080 lab
```

```bash
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:18080:127.0.0.1:8080 lab
echo "exit=$?"
```

```text
bind [127.0.0.1]:18080: Address already in use
channel_setup_fwd_listener_tcpip: cannot listen to port: 18080
Could not request local forwarding.
exit=255
```

`ExitOnForwardFailure=yes`를 주면 포워딩을 만들지 못한 것을 치명적인 오류로 보고 **즉시 종료(종료 코드 255)** 합니다. 그런데 이 옵션을 주지 않으면 어떻게 될까요?

```bash
timeout 2 ssh -N -L 127.0.0.1:18080:127.0.0.1:8080 lab
echo "exit=$?"
```

```text
bind [127.0.0.1]:18080: Address already in use
channel_setup_fwd_listener_tcpip: cannot listen to port: 18080
Could not request local forwarding.
exit=124
```

메시지는 그대로 `Could not request local forwarding.`까지만 나오고, **ssh 프로세스는 살아 있습니다**. `timeout 2`가 2초 뒤에 강제로 끊어서 종료 코드가 `124`가 된 것입니다. `-N`만 주고 백그라운드로 돌렸다면 아무 일도 하지 않는 빈 세션이 하나 남는 셈입니다. 그래서 스크립트나 systemd에서 터널을 띄울 때는 `-o ExitOnForwardFailure=yes`(또는 `~/.ssh/config`의 `ExitOnForwardFailure yes`)를 꼭 붙이는 편이 좋습니다.

원격 포워딩(`-R`)의 포트 충돌은 조금 다르게 보입니다. 같은 `127.0.0.1:19090`을 먼저 연 뒤 한 번 더 요청해 봤습니다.

```bash
ssh -N -f -S ~/.ssh/ctl-lab.sock -R 127.0.0.1:19090:127.0.0.1:8080 lab
```

```bash
timeout 2 ssh -N -R 127.0.0.1:19090:127.0.0.1:8080 lab
echo "exit=$?"
```

```text
Warning: remote port forwarding failed for listen port 19090
exit=124
```

```bash
ssh -N -o ExitOnForwardFailure=yes -R 127.0.0.1:19090:127.0.0.1:8080 lab
echo "exit=$?"
```

```text
Error: remote port forwarding failed for listen port 19090
exit=255
```

옵션에 따라 `Warning:`으로 경고만 하고 계속 살아 있거나, `Error:`로 바꾸고 255로 끝납니다. `ExitOnForwardFailure`가 없으면 서버가 원격 포워딩을 거부했는데도 세션이 남아 있는 것입니다.

한 가지 알아 둘 점은, 공식 문서가 말하는 것처럼 `ExitOnForwardFailure`는 **포워딩을 설정하는 단계**에만 적용됩니다. 터널이 잘 열린 뒤에 그 포워딩을 통해 들어온 연결이 목적지에 닿지 못하는 것은 이 옵션과 무관하게 ssh를 종료시키지 않습니다.

```bash
ssh -S ~/.ssh/ctl-lab.sock -O exit lab
```

```text
Exit request sent.
```

## 5단계: ~/.ssh/config에 적어 한 줄로 열기

매번 긴 옵션을 치지 않으려면 `~/.ssh/config`의 `Host` 블록에 포워딩을 적어 둡니다. 실습에서 쓴 설정은 아래와 같습니다.

```text
Host lab
    HostName 127.0.0.1
    Port 2230
    User labuser
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

Host tunnel-lab
    HostName 127.0.0.1
    Port 2230
    User labuser
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    LocalForward 127.0.0.1:18080 127.0.0.1:8080
    RemoteForward 127.0.0.1:19090 127.0.0.1:8080
    DynamicForward 127.0.0.1:11080
    ExitOnForwardFailure yes
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

`~/.ssh/config`는 다른 사용자가 읽을 수 있으면 ssh가 아예 읽지 않으니 권한을 `600`으로, `~/.ssh` 폴더는 `700`으로 유지하세요(자세한 내용은 [SSH 키 인증과 config 설정](/linux/ssh-key-auth-config-guide/)). 설정이 제대로 읽혔는지는 접속하지 않고 `ssh -G 별칭`으로 확인할 수 있습니다.

```bash
ssh -G tunnel-lab 2>/dev/null | grep -E '^(localforward|remoteforward|dynamicforward|exitonforwardfailure|serveraliveinterval|serveralivecountmax) '
```

```text
exitonforwardfailure yes
serveralivecountmax 3
serveraliveinterval 30
dynamicforward [127.0.0.1]:11080
localforward [127.0.0.1]:18080 [127.0.0.1]:8080
remoteforward [127.0.0.1]:19090 [127.0.0.1]:8080
```

`localforward [127.0.0.1]:18080 [127.0.0.1]:8080`처럼 주소가 대괄호와 함께 출력되는 것은 IPv6 주소와 구분하기 위한 OpenSSH의 표기입니다. 이제 `tunnel-lab` 한 줄로 세 가지 포워딩이 한꺼번에 열립니다.

```bash
ssh -N -f -M -S ~/.ssh/ctl-tunnel.sock tunnel-lab
```

```bash
ss -ltnH 2>/dev/null | grep -E ':(18080|19090|11080) ' | tr -s ' ' | sort -k4
```

```text
LISTEN 0 0 127.0.0.1:11080 0.0.0.0:*
LISTEN 0 0 127.0.0.1:18080 0.0.0.0:*
LISTEN 0 0 127.0.0.1:19090 0.0.0.0:*
```

```bash
curl -sS http://127.0.0.1:18080/local
curl -sS http://127.0.0.1:19090/remote
curl -sS --socks5-hostname 127.0.0.1:11080 http://127.0.0.1:8080/socks
```

```text
hello from web-8080 path=/local
hello from web-8080 path=/remote
hello from web-8080 path=/socks
```

```bash
ssh -S ~/.ssh/ctl-tunnel.sock -O exit tunnel-lab
```

```text
Exit request sent.
```

`~/.ssh/config`에 쓸 수 있는 주요 포워딩 옵션을 정리하면 아래와 같습니다.

| 옵션 | 대응하는 명령행 옵션 | 예 | 하는 일 |
|---|---|---|---|
| `LocalForward` | `-L` | `LocalForward 127.0.0.1:18080 127.0.0.1:8080` | 로컬 포워딩(여러 줄로 여러 개 가능) |
| `RemoteForward` | `-R` | `RemoteForward 127.0.0.1:19090 127.0.0.1:8080` | 원격 포워딩 |
| `DynamicForward` | `-D` | `DynamicForward 127.0.0.1:11080` | SOCKS5 동적 포워딩 |
| `ExitOnForwardFailure` | `-o ExitOnForwardFailure=yes` | `ExitOnForwardFailure yes` | 포워딩 설정에 실패하면 즉시 종료 |
| `ServerAliveInterval` | `-o ServerAliveInterval=30` | `ServerAliveInterval 30` | 응답이 없으면 초 단위 간격으로 생존 확인 메시지 전송 |
| `ServerAliveCountMax` | `-o ServerAliveCountMax=3` | `ServerAliveCountMax 3` | 응답 없는 생존 확인이 이 횟수를 넘으면 연결 종료(기본값 3) |
| `ClearAllForwardings` | `-o ClearAllForwardings=yes` | `ClearAllForwardings yes` | 설정에 적힌 포워딩을 모두 무시합니다. 셸만 쓰고 싶을 때 |

`ServerAliveInterval 30`에 `ServerAliveCountMax 3`이면 서버가 약 90초 동안 응답하지 않을 때 죽은 연결로 보고 끊습니다(문서의 예: `ServerAliveInterval 15`에 기본값 3이면 약 45초). NAT 공유기나 방화벽이 오래 유휴인 연결을 몰래 끊어 터널이 멈춘 줄도 모르게 되는 경우가 있는데, 이 옵션으로 빨리 감지할 수 있습니다. 유휴 연결 끊김을 줄이려면 간격을 30~60초로 두면 됩니다.

또한 `Host` 패턴은 **위에서 먼저 일치한 값이 이깁니다**. `Host tunnel-lab` 뒤에 `Host *` 블록을 두고 `ServerAliveInterval 60` 같은 공통값을 적어도, `Host tunnel-lab`에 이미 적은 값이 우선합니다. 여러 서버를 함께 쓰다 보면 별칭이 겹치지 않게 관리하세요.

## 6단계: 서버(sshd) 쪽 설정 확인하기

로컬 포워딩이든 원격 포워딩이든, 최종적으로는 **서버의 sshd가 허용해 줘야** 합니다. 서버에서 실제로 적용 중인 값은 `sshd -T`로 확인합니다.

```bash
sudo sshd -T | grep -E '^(allowtcpforwarding|gatewayports|permitopen|permitlisten|disableforwarding) '
```

```text
gatewayports no
allowtcpforwarding yes
disableforwarding no
permitopen any
permitlisten any
```

| 설정 | 이 환경 기본값 | 하는 일 | 쓸 만한 설정 |
|---|---|---|---|
| `AllowTcpForwarding` | `yes` | TCP 포워딩 허용. `no`(전부 금지), `local`(로컬 `-L`만), `remote`(원격 `-R`만), `all`(`yes`와 같음) | 점프 서버처럼 `-L`만 쓸면 `local`, 외부에 열지 않게 `remote` 또는 `no` |
| `GatewayPorts` | `no` | 원격 포워딩(`-R`)을 서버의 어느 주소에 바인드할지. `no`는 `127.0.0.1`만, `yes`는 항상 모든 인터페이스, `clientspecified`는 클라이언트 지정 | 기본 `no` 유지. 필요할 때만 `clientspecified` |
| `PermitOpen` | `any` | 로컬 포워딩(`-L`)과 동적 포워딩(`-D`)이 접속을 허용할 대상 `host:port` 목록 | 허용할 DB·서비스만 나열(예: `PermitOpen 127.0.0.1:5432`) |
| `PermitListen` | `any` | 원격 포워딩(`-R`)이 listen할 수 있는 주소/포트 목록. `any`·`none` 또는 `[host:]port` | 원격 포워딩이 필요 없으면 `none`, 필요하면 특정 포트만 |
| `DisableForwarding` | `no` | X11·ssh-agent·TCP·StreamLocal 포워딩을 모두 금지 | 포워딩을 통째로 끌 때 `yes` |

서버 설정을 바꿔 가며 실제로 어떤 차이가 나는지 확인해 봤습니다.

- **`AllowTcpForwarding no`**: `-L`은 내 PC에 리스너 자체는 만들어지지만, 접속하는 순간 서버가 채널을 거부해 `channel 2: open failed: administratively prohibited: open failed`가 남습니다(`curl`은 빈 응답이나 연결 리셋으로 실패). 원격 포워딩은 설정하는 시점에 거부됩니다. 설정을 `no`로 바꾼 테스트 서버(`127.0.0.1:2234`)로 `-R`을 시도하면 아래처럼 나옵니다.

```bash
timeout 2 ssh -p 2234 -N -R 127.0.0.1:19090:127.0.0.1:8080 lab
echo "exit=$?"
```

```text
Warning: remote port forwarding failed for listen port 19090
exit=124
```

- **`AllowTcpForwarding remote`**: `-R`은 되고 `-L`만 `administratively prohibited`로 거부됩니다. 반대로 `local`은 `-L`만 허용합니다.
- **`PermitOpen 127.0.0.1:8080`**: `-L 18080`으로 `127.0.0.1:8080`에 연결하면 200으로 성공하고, `-L 18081`로 `127.0.0.1:8081`에 연결하면 `channel 3: open failed: administratively prohibited: open failed`로 거부됩니다. `PermitOpen`은 `-D` SOCKS5의 목적지에도 똑같이 적용됩니다(실습에서 8080은 200, 8081은 `channel 2: open failed: administratively prohibited: open failed`).
- **`PermitListen 127.0.0.1:19090`**: `-R 127.0.0.1:19090`은 열리고, `-R 127.0.0.1:19091`은 `Warning: remote port forwarding failed for listen port 19091`로 거부됩니다.

서버를 점프 호스트로만 쓰고 목적지만 몇 곳으로 제한하고 싶다면 sshd 설정 드롭인 파일에 이렇게 적어 볼 수 있습니다.

```text
# /etc/ssh/sshd_config.d/00-forwarding.conf
# 로컬 포워딩만, 목적지는 두 곳으로 제한. 원격 포워딩은 전면 금지.
AllowTcpForwarding local
PermitOpen 127.0.0.1:5432 127.0.0.1:8080
GatewayPorts no
PermitListen none
```

적용 전에는 문법 검사(`sudo sshd -t`)를 하고, 적용 후에는 꼭 `sudo sshd -T`로 최종값을 확인하세요. `sshd_config`는 **먼저 나온 값이 이깁니다** — Ubuntu 클라우드 이미지의 `50-cloud-init.conf`처럼 번호가 앞선 드롭인 파일이 있으면 `00-forwarding.conf`처럼 앞 번호로 두어야 이깁니다. 이 함정은 [SSH 키 인증과 config 설정](/linux/ssh-key-auth-config-guide/) 글에서 실제 실험과 함께 다뤘습니다.

한 가지 알아 둘 점은 OpenSSH 문서의 경고입니다. **`AllowTcpForwarding no`는 사용자가 셸 접근 권한까지 막은 경우가 아니면 보안 효과가 크지 않습니다.** 셸이 있는 사용자는 직접 포워더 프로그램을 띄워 비슷한 일을 할 수 있기 때문입니다. 포워딩을 막는 설정은 "실수로 다른 서비스까지 노출되는 것을 줄이는" 용도로 보고, 계정 권한과 방화벽을 함께 설계하세요.

## 자주 겪는 오류와 해결

앞의 실습에서 직접 재현한 메시지를 중심으로 정리했습니다.

| 증상·메시지 | 원인 | 해결 |
|---|---|---|
| `bind [127.0.0.1]:18080: Address already in use`<br>`channel_setup_fwd_listener_tcpip: cannot listen to port: 18080`<br>`Could not request local forwarding.` | 내 PC(또는 해당 서버)에 이미 같은 포트를 쓰는 프로세스·터널이 있음 | `ss -ltn` 출력에서 `:18080`을 찾아 확인, 기존 터널은 `ssh -S ~/.ssh/ctl-lab.sock -O exit lab`, 다른 포트로 바꾸기. 스크립트에서는 `ExitOnForwardFailure yes` |
| `Warning: remote port forwarding failed for listen port 19090`<br>`Error: remote port forwarding failed for listen port 19090` | 서버에 그 포트를 이미 쓰는 프로세스가 있거나, `AllowTcpForwarding`·`PermitListen`이 막았거나, 1024 미만의 권한 포트를 요청 | 서버에서 `ss -ltn`, `sudo sshd -T`로 확인. 1024 이상 포트 사용. `ExitOnForwardFailure yes`면 `Error:`와 종료 코드 255 |
| `channel 2: open failed: administratively prohibited: open failed` | 서버가 포워딩 채널을 거부: `AllowTcpForwarding`이 `no`이거나 반대 방향만 허용, `PermitOpen` 밖의 목적지, `DisableForwarding yes`, `authorized_keys`의 `no-port-forwarding` | 서버에서 `sshd -T`, `authorized_keys` 옵션 확인, `PermitOpen` 목록에 대상 추가 |
| `channel 2: open failed: connect failed: Connection refused` | 터널은 열렸는데 서버(또는 내 PC)가 목적지에 연결하지 못함: 서비스 꺼짐, 주소·포트 오타, 목적지 방화벽 | **대상 주소는 어느 쪽 기준인지** 먼저 확인. 서버에서 `curl`, `ss -ltn`으로 대상이 살아 있는지 확인 |
| `curl: (52) Empty reply from server`<br>`curl: (56) Recv failure: Connection reset by peer` | 터널 포트로 연결은 됐는데 ssh가 채널을 열지 못하고 연결을 닫음 | 위의 `ssh` 오류 메시지를 함께 확인. `ssh`를 `-f` 없이 포그라운드로 띄우면 메시지가 화면에 보임 |
| `curl: (97) connection to proxy closed` | `-D` SOCKS5의 목적지가 서버에서 거부됨(`PermitOpen` 등) | `PermitOpen` 목록 확인. ssh stderr의 `administratively prohibited` 메시지 확인 |
| `ssh: Could not resolve hostname ...` | `Host` 별칭·호스트 이름 오타, `~/.ssh/config` 밖의 이름 | `ssh -G 별칭`으로 `hostname` 값 확인. 대상 호스트 이름은 서버 쪽 DNS 기준 |
| `Permission denied (publickey)` | SSH 로그인 자체가 실패 | 키 권한(`600`), `authorized_keys`, `ssh -vvv`. [SSH 키 인증과 config 설정](/linux/ssh-key-auth-config-guide/) 참고 |

실습에서 닫힌 포트(`127.0.0.1:9999`)로 포워딩해 접속했을 때 ssh 클라이언트에 남은 메시지는 이렇습니다.

```text
channel 2: open failed: connect failed: Connection refused
```

`-f`로 백그라운드에 보낸 ssh는 이 메시지를 터미널이 아니라 ssh 프로세스의 stderr로 보냅니다. 터널이 열리지 않거나 연결이 안 될 때는 `ssh -N -L ... lab`처럼 **`-f` 없이 포그라운드**로 한 번 띄워 메시지를 눈으로 확인하는 것이 가장 빠릅니다.

### 실패했을 때 확인 순서

1. `ss -ltn`으로 **듣고 있어야 할 포트**가 어느 주소로 열려 있는지 본다(`127.0.0.1:18080`인지 `0.0.0.0:18080`인지).
2. ssh를 포그라운드로 다시 띄워 stderr 메시지를 본다.
3. `ssh -S ~/.ssh/ctl-lab.sock -O check lab`으로 기존 세션이 살아 있는지, `ss`에서 포트를 점유한 게 남아 있는지 본다.
4. 서버에서 `sudo sshd -T`로 `allowtcpforwarding`·`gatewayports`·`permitopen`·`permitlisten`·`disableforwarding` 값을 확인한다.
5. 서버 로그(`/var/log/auth.log` 또는 `journalctl -u ssh`)에서 `channel ... open failed`·`administratively prohibited` 기록을 찾는다.
6. 목적지 주소가 **서버 쪽에서** 접근 가능한지 서버에서 직접 `curl`이나 `ss -ltn`으로 확인한다.

## 보안 주의사항과 운영 팁

SSH 터널은 편리하지만 "SSH에 로그인할 수 있는 사람은 누구나 서버 안쪽으로 통로를 열 수 있다"는 성질을 기억해야 합니다.

- **로컬 바인드 주소를 좁히세요.** `-L 0.0.0.0:포트:...`나 `-L *:포트:...`는 같은 네트워크의 누구나 접근할 수 있게 됩니다. 기본값(`127.0.0.1`)을 유지하고, 필요하면 `127.0.0.1`을 명시하세요.
- **원격 포워딩과 `GatewayPorts`는 최소 권한으로.** 기본 `no`가 가장 안전합니다. 외부 노출이 필요할 때만 `clientspecified`로 두고, 클라이언트도 `127.0.0.1:포트:...`가 아니라 정말 외부에 열어야 할 때만 `0.0.0.0:포트:...`를 요청하세요. 방화벽·보안 그룹에서 허용 대상을 IP로 좁히세요.
- **서버는 `AllowTcpForwarding`·`PermitOpen`·`PermitListen`으로 역할을 나누세요.** 점프 호스트라면 `AllowTcpForwarding local`에 `PermitOpen`으로 허용 목적지만 나열하고 `PermitListen none`, 포워딩을 완전히 금지하려면 `DisableForwarding yes`가 깔끔합니다. 계정별로 다르게 하려면 `Match User`·`Match Group` 블록을 함께 쓰면 됩니다.
- **계정·키 단위로도 제한할 수 있습니다.** `authorized_keys`의 각 키 앞에 `no-port-forwarding`, `permitopen="127.0.0.1:5432"`, `restrict` 같은 옵션을 붙이면 그 키로는 정해진 포워딩만 허용됩니다. 옵션 표기는 [SSH 키 인증과 config 설정](/linux/ssh-key-auth-config-guide/)의 `authorized_keys` 절을 참고하세요.
- **터널이 암호화하는 것은 SSH 구간뿐입니다.** 내 PC ↔ 서버 구간은 안전하지만, 대상 서비스의 인증(DB 비밀번호 등)과 TLS는 별개입니다. 터널을 썼다고 해서 대상 서비스의 비밀번호를 공개 서버에 적어 두면 안 됩니다.
- **로그와 모니터링.** sshd는 기본 설정에서도 포워딩 실패를 로그에 남깁니다. 운영 서버에서는 `sudo sshd -T`·`journalctl -u ssh`로 설정과 로그를 확인하고, 서버에 어떤 포트가 열렸는지 `ss -ltn`으로 주기적으로 점검하세요. `ss` 사용법은 [ss 명령어](/linux/linux-20-ss-port-check/) 글에서 더 자세히 다뤘습니다.
- **정책과 승인.** 회사·학교·카페 같은 공용 네트워크에서 승인 없이 터널을 열면 이용약관이나 보안정책 위반이 될 수 있습니다. 서버 관리자와 용도를 합의하고, 서버 쪽 `AllowTcpForwarding` 설정으로 허용 범위를 문서화해 두는 것이 좋습니다.

### 터널을 항상 살려 두고 싶다면

노트북이 아니라 서버 간에 터널을 상시 유지해야 한다면 systemd 유닛으로 등록하는 방법이 있습니다. 아래는 예시일 뿐이며, 실제 경로와 별칭은 환경에 맞게 바꾸세요. systemd 유닛 작성과 `systemctl` 사용법은 [파이썬·웹 서버를 24시간 무중단 서비스로 등록하기 (systemd)](/linux/linux-systemd-service/) 글에서 다뤘습니다.

```text
# /etc/systemd/system/ssh-tunnel.service
[Unit]
Description=SSH tunnel (local 18080 -> 127.0.0.1:8080)
After=network-online.target
Wants=network-online.target

[Service]
User=user
ExecStart=/usr/bin/ssh -N -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 -o ServerAliveCountMax=3 -L 127.0.0.1:18080:127.0.0.1:8080 lab
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

`ExitOnForwardFailure=yes`를 붙였으므로 포트 충돌이나 서버 설정 때문에 포워딩이 실패하면 ssh가 바로 끝나고, systemd가 `Restart=always`로 다시 시도합니다. `autossh` 같은 별도 도구도 예전부터 쓰이지만, 요즘 OpenSSH는 `ServerAliveInterval`·`ExitOnForwardFailure`만으로 상당 부분을 대신할 수 있습니다.

## 마무리: 한 장 요약

SSH 포트 포워딩의 핵심을 다시 정리하면 이렇습니다.

| 명령 | 종류 | 듣는 곳 | 연결되는 곳 |
|---|---|---|---|
| `ssh -N -L 127.0.0.1:18080:127.0.0.1:8080 lab` | 로컬 `-L` | 내 PC `18080` | 서버가 `127.0.0.1:8080`에 접속 |
| `ssh -N -R 127.0.0.1:19090:127.0.0.1:8080 lab` | 원격 `-R` | 서버 `19090` | 내 PC가 `127.0.0.1:8080`에 접속 |
| `ssh -N -D 127.0.0.1:11080 lab` | 동적 `-D` | 내 PC `11080`(SOCKS5) | 요청마다 지정한 `host:port`에 서버가 접속 |
| `ssh -S ~/.ssh/ctl-lab.sock -O check lab` | 세션 확인 | — | 제어 소켓이 살아 있는지 확인 |
| `ssh -S ~/.ssh/ctl-lab.sock -O exit lab` | 세션 종료 | — | 그 세션의 포워딩을 모두 닫음 |

체크리스트로 마무리합니다.

- [ ] `-L`은 내 PC가 듣고 서버가 목적지에 접속, `-R`은 서버가 듣고 내 PC가 목적지에 접속한다는 방향을 확인했다.
- [ ] 로컬 포워딩은 `127.0.0.1:내포트:대상:포트`처럼 바인드 주소를 `127.0.0.1`로 명시했다(`0.0.0.0`은 필요한 경우에만).
- [ ] 백그라운드 터널은 `-N -f -M -S ~/.ssh/ctl-lab.sock`으로 띄우고, `-O check`·`-O exit`로 관리한다.
- [ ] 스크립트·systemd용 터널에는 `ExitOnForwardFailure yes`와 `ServerAliveInterval`·`ServerAliveCountMax`를 넣었다.
- [ ] 자주 쓰는 포워딩은 `~/.ssh/config`의 `LocalForward`·`RemoteForward`·`DynamicForward`에 적고 `ssh -G 별칭`으로 확인했다.
- [ ] 서버에서 `sudo sshd -T`로 `allowtcpforwarding`·`gatewayports`·`permitopen`·`permitlisten`을 확인했다.
- [ ] `GatewayPorts yes`·`0.0.0.0` 바인드·`AllowTcpForwarding no`의 의미와 한계를 이해하고, 계정·방화벽·정책까지 함께 확인했다.

SSH 터널을 열어 두면 내 PC에서 `curl`로 확인하거나, 원격 포워딩으로 서버가 내 PC의 서비스를 부를 때도 `curl`의 `-v`·`-w` 옵션이 큰 도움이 됩니다. `curl` 사용법은 [curl 사용법: GET·POST·헤더·디버깅](/network/curl-http-request-debug-guide/) 글을 참고하세요. 터널 대신 서버의 웹 서비스를 정식으로 외부에 공개하고 싶다면 [Nginx 리버스 프록시와 HTTPS 인증서 적용](/network/nginx-reverse-proxy-https-certbot-guide/), 보안의 기본 개념이 궁금하다면 [인증·인가·암호화·해시 한눈에 이해하기](/network/security-01-authn-authz-crypto-hash/) 글이 이어집니다.

이 글의 명령과 출력은 OpenSSH 10.0p2(Debian 13) 환경에서 실제로 실행해 확인했습니다. 포트 번호와 계정 이름은 모두 예시이니 본인 환경에 맞게 바꿔 적용해 주세요.
