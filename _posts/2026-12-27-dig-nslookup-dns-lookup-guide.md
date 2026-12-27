---
layout: single
title: "dig nslookup 사용법: DNS 조회"
excerpt: "dig와 nslookup으로 DNS 조회를 하며 A·AAAA·MX·TXT 레코드 확인, TTL·네임서버 추적, 전파 점검과 오류 해석을 정리했습니다."
classes: wide
toc: true
date: 2026-12-27 09:30:53 +0900
categories: [Network]
tags: [네트워크, 리눅스 명령어, 트러블슈팅]
---

> **한눈에 보기**
> - **기본 조회**: `dig example.com`(A 레코드) · `dig example.com MX` · `dig +short example.com` · `dig example.com NS`
> - **서버·포트 지정**: `dig @1.1.1.1 example.com` · `dig @127.0.0.1 -p 5353 lab.example.com`
> - **IP로 이름 찾기**: `dig -x 192.0.2.10` · **요약 출력**: `host example.com 1.1.1.1`
> - **윈도우·간단 확인**: `nslookup example.com 1.1.1.1` · `nslookup -type=MX example.com 1.1.1.1`

안녕하세요! 오늘은 서버·네트워크 문제를 볼 때 가장 먼저 치게 되는 **`dig`와 `nslookup` 명령**을 정리해 보겠습니다.

"사이트가 안 열린다"는 연락을 받았을 때, 도메인이 맞는지·IP가 바뀌었는지·네임서버가 응답하는지·방금 바꾼 레코드가 퍼졌는지를 확인하는 데 쓰는 도구입니다. 그런데 막상 터미널을 열면 `dig` 출력의 `flags: qr rd ra ad` 같은 영문이 무슨 뜻인지, `nslookup`에는 왜 TTL이 안 보이는지, `NXDOMAIN`과 `No answer`가 뭐가 다른지 헷갈립니다.

이 글은 **"조회하고(기본 사용법), 읽고(출력 해석), 막혔을 때 원인 찾기(오류·전파 점검)"** 순서로 두 도구를 정리합니다. 글의 모든 출력은 **BIND 9.20.30의 `dig`·`nslookup`·`host`**로 직접 실행한 결과이고, 문서용 도메인 `example.com` 아래에 만든 실습 영역 **`lab.example.com`(로컬 DNS 서버 127.0.0.1:5353)**과 Cloudflare 공개 리졸버 **`1.1.1.1`**을 사용했습니다. 실습용 DNS 서버 스크립트는 [맨 뒤 부록](#부록-실습용-로컬-dns-서버-dns_labpy)에 있습니다.

## 이 글의 실습 환경

먼저 버전을 확인합니다. `dig`·`nslookup`·`host`는 모두 BIND 클라이언트 도구 모음에 들어 있고, 출력에 적히는 형식이 버전마다 조금씩 다릅니다.

```bash
dig -v; nslookup -version; host -V
```

```text
DiG 9.20.30-1~deb13u1-Debian
nslookup 9.20.30-1~deb13u1-Debian
host 9.20.30-1~deb13u1-Debian
```

| 환경 | 설치·실행 방법 |
|---|---|
| Debian·Ubuntu | `sudo apt install bind9-dnsutils` (예전 이름 `dnsutils`도 동작, `host`는 `bind9-host`) |
| Fedora·RHEL 계열 | `sudo dnf install bind-utils` |
| macOS | 기본 포함 (`dig`·`nslookup`·`host`) |
| Windows | `nslookup`은 기본 포함. `dig`는 없으므로 PowerShell의 `Resolve-DnsName` 또는 WSL 사용 |

세 도구의 성격은 이렇게 다릅니다.

| 도구 | 있는 곳 | 강점 | 스크립트에 쓰기 |
|---|---|---|---|
| `dig` | Linux·macOS, 윈도우는 별도 설치 | 헤더·플래그·TTL·권한 섹션까지 전체 표시, 옵션이 가장 많음 | `+short`·`+noall +answer`로 깔끔하게 |
| `nslookup` | Linux·macOS·Windows 모두 기본 포함 | 출력이 간단, 대화형 모드로 여러 질의 가능 | 간단하지만 NXDOMAIN과 "No answer" 구분 주의 |
| `host` | Linux·macOS (BIND 패키지) | A·AAAA·MX를 문장으로 읽기 쉽게 요약 | 한 줄 확인용 |

먼저 알아 둘 구조가 하나 있습니다. 우리가 쓰는 `dig`·`nslookup`은 **스텁 리졸버**로, 보통 `/etc/resolv.conf`에 적힌 **재귀 리졸버**(공유기, 통신사 DNS, `1.1.1.1` 같은 공개 DNS)에게 질문합니다. 재귀 리졸버가 캐시에 없으면 루트 → `.com` → 도메인 권한 서버 순서로 물어 답을 가져오고, 그 결과를 우리에게 돌려줍니다.

```text
내 PC의 dig/nslookup ──질의──▶ 재귀 리졸버 (예: 1.1.1.1) ──▶ 루트 → TLD → 권한 있는 네임서버
                                   │
                                   └─ 캐시에 있으면 TTL이 줄어든 답을 바로 돌려줌
```

`dig @서버`로 질의 대상을 직접 지정할 수 있으니, **공개 리졸버에게 물을지(`@1.1.1.1`), 도메인의 권한 서버에게 직접 물을지(`@ns1...`)**를 구분해서 생각하면 진단이 쉬워집니다.

## 1장. dig 기본 출력 읽는 법

가장 중요한 명령은 `dig @서버 -p 포트 이름 타입` 꼴입니다. 실습용 `lab.example.com`의 A 레코드를 물어보겠습니다.

```bash
dig @127.0.0.1 -p 5353 lab.example.com
```

```text
; <<>> DiG 9.20.30-1~deb13u1-Debian <<>> @127.0.0.1 -p 5353 lab.example.com
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 28045
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0
;; WARNING: recursion requested but not available

;; QUESTION SECTION:
;lab.example.com.		IN	A

;; ANSWER SECTION:
lab.example.com.	300	IN	A	192.0.2.10

;; Query time: 0 msec
;; SERVER: 127.0.0.1#5353(127.0.0.1) (UDP)
;; WHEN: Sun Dec 27 09:30:53 KST 2026
;; MSG SIZE  rcvd: 49
```

줄이 많지만 읽어야 할 곳은 정해져 있습니다.

| 줄 | 의미 |
|---|---|
| `; <<>> DiG 9.20.30 ... <<>> @127.0.0.1 -p 5353 lab.example.com` | 실행한 명령을 되짚어 주는 머리말 |
| `;; global options: +cmd` | 적용된 전역 옵션 |
| `;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: ...` | **응답 코드(status)**와 질의 ID. 정상이면 `NOERROR`, 이름이 없으면 `NXDOMAIN` |
| `;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0` | DNS 헤더 플래그와 섹션별 레코드 개수 |
| `;; WARNING: recursion requested but not available` | 내가 재귀(RD)를 요청했지만 이 서버는 재귀를 제공하지 않음. 권한 서버로서는 정상 |
| `;; QUESTION SECTION:` | 내가 물은 내용(`이름 IN A`) |
| `;; ANSWER SECTION:` | 응답 레코드. **이름 · TTL · 클래스 · 타입 · 값** 다섯 열 |
| `;; Query time: 0 msec` | 응답까지 걸린 시간 |
| `;; SERVER: 127.0.0.1#5353(127.0.0.1) (UDP)` | 실제로 답한 서버, 포트, 전송 방식(UDP/TCP) |
| `;; WHEN: ...` | 조회 시각 |
| `;; MSG SIZE  rcvd: 49` | 받은 DNS 메시지 크기(바이트) |

`id`·`Query time`·`WHEN`·포트 번호처럼 실행할 때마다 달라지는 값도 있지만, **status·flags·TTL·ANSWER 내용**은 원인을 가르는 핵심입니다.

### flags 줄 읽기

| 플래그 | 뜻 | 보통 언제 보이나 |
|---|---|---|
| `qr` | 응답(Query Response) | 응답이면 항상 |
| `aa` | 권한 있는 답(Authoritative Answer) | 도메인의 권한 서버가 직접 답했을 때 |
| `tc` | 잘림(Truncated) | UDP 응답이 한도를 넘어 잘렸을 때. dig는 자동으로 TCP 재시도 |
| `rd` | 재귀 요청(Recursion Desired) | 내가 재귀 리졸버에게 "대신 찾아 줘"라고 요청함 |
| `ra` | 재귀 가능(Recursion Available) | 상대가 재귀 리졸버일 때 |
| `ad` | 인증된 데이터(Authenticated Data) | DNSSEC 검증을 통과한 답 |
| `cd` | 검사 비활성(Checking Disabled) | `+cd`를 붙여 DNSSEC 검증을 끄고 물었을 때 |

실습용 서버는 `aa`가 붙고 `ra`가 빠져 있습니다(권한 서버). 반면 `1.1.1.1` 같은 재귀 리졸버의 답에는 `aa` 대신 `ra`가 붙습니다.

### ANSWER 줄의 다섯 열

`lab.example.com. 300 IN A 192.0.2.10` 을 보면:

- **이름**: `lab.example.com.` (끝의 점은 루트를 뜻하는 정규화 표기)
- **TTL**: `300`초 동안 다른 리졸버가 이 답을 캐시할 수 있음
- **클래스**: `IN`(인터넷)
- **타입**: `A`(IPv4 주소)
- **값**: `192.0.2.10` (RFC 5737 문서용 주소. 실제로는 서버 IP)

### UDP와 TCP, `+tcp`

DNS는 기본이 UDP입니다. 응답이 크면 서버가 `tc` 플래그를 세워 보내고, dig가 TCP로 다시 묻습니다. `+tcp`를 붙이면 처음부터 TCP로 묻고, `SERVER` 줄 뒤에 `(TCP)`가 찍힙니다.

```bash
dig +tcp @127.0.0.1 -p 5353 lab.example.com +noall +answer +stats
```

```text
lab.example.com.	300	IN	A	192.0.2.10
;; Query time: 0 msec
;; SERVER: 127.0.0.1#5353(127.0.0.1) (TCP)
;; WHEN: Sun Dec 27 09:30:53 KST 2026
;; MSG SIZE  rcvd: 49
```

## 2장. 레코드 타입별 조회 — dig

도메인에는 A·AAAA 말고도 여러 레코드가 있습니다. 자주 보는 것만 추려도 아래 열 가지입니다.

| 타입 | 뜻 | 조회 예 |
|---|---|---|
| `A` | IPv4 주소 | `dig example.com A` |
| `AAAA` | IPv6 주소 | `dig example.com AAAA` |
| `CNAME` | 다른 이름으로 가리키는 별칭 | `dig www.example.com CNAME` |
| `MX` | 메일 서버와 우선순위 | `dig example.com MX` |
| `NS` | 도메인을 담당하는 네임서버 | `dig example.com NS` |
| `TXT` | SPF·DKIM·DMARC·도메인 인증 같은 문자열 | `dig example.com TXT` |
| `SOA` | 영역의 기본 정보(주 네임서버·시리얼) | `dig example.com SOA` |
| `CAA` | 인증서를 발급할 수 있는 인증기관 | `dig example.com CAA` |
| `SRV` | 서비스 위치(우선순위·가중치·포트·대상) | `dig _https._tcp.example.com SRV` |
| `PTR` | IP 주소의 역방향 이름 | `dig -x 192.0.2.10` |

타입을 생략하면 `A`만 묻습니다. `+noall +answer`를 붙이면 주석과 통계를 빼고 **ANSWER 섹션만** 보여 줘서 읽기 좋습니다.

### A·AAAA·CNAME

```bash
dig +noall +answer @127.0.0.1 -p 5353 lab.example.com A
```

```text
lab.example.com.	300	IN	A	192.0.2.10
```

```bash
dig +noall +answer @127.0.0.1 -p 5353 lab.example.com AAAA
```

```text
lab.example.com.	300	IN	AAAA	2001:db8::10
```

`www`는 `lab.example.com`을 가리키는 별칭(CNAME)이라, A를 물으면 CNAME과 최종 A를 함께 돌려줍니다.

```bash
dig +noall +answer @127.0.0.1 -p 5353 www.lab.example.com
```

```text
www.lab.example.com.	600	IN	CNAME	lab.example.com.
lab.example.com.	300	IN	A	192.0.2.10
```

### MX·NS

```bash
dig +noall +answer @127.0.0.1 -p 5353 lab.example.com MX
```

```text
lab.example.com.	600	IN	MX	10 mail.lab.example.com.
lab.example.com.	600	IN	MX	20 mail2.lab.example.com.
```

MX는 `우선순위 메일서버` 순서입니다. **숫자가 작을수록 먼저 시도**하므로 `10 mail.lab.example.com.`이 우선이고, 답이 없을 때 `20 mail2.lab.example.com.`으로 넘어갑니다. `example.com`처럼 메일을 받지 않는 도메인은 `0 .`(null MX)로 "메일을 받지 않음"을 명시합니다(RFC 7505). 이 값은 뒤에서 실시간 조회로도 보겠습니다.

```bash
dig +noall +answer @127.0.0.1 -p 5353 lab.example.com NS
```

```text
lab.example.com.	3600	IN	NS	ns1.lab.example.com.
lab.example.com.	3600	IN	NS	ns2.lab.example.com.
```

NS는 이 영역을 담당하는 권한 네임서버 목록입니다. 전파 확인할 때 "권한 서버에 직접 물어보기"의 대상이 됩니다.

### TXT·CAA·SRV

```bash
dig +noall +answer @127.0.0.1 -p 5353 lab.example.com TXT
```

```text
lab.example.com.	300	IN	TXT	"v=spf1 include:_spf.example.com ~all"
```

TXT는 SPF(`v=spf1 ...`), DKIM 공개키, DMARC(`_dmarc.도메인`), 검색엔진·서비스 소유 확인 값 등이 들어갑니다. 값은 큰따옴표로 묶여 나오고, 공백으로 여러 문자열로 나뉘어 보일 수도 있습니다.

```bash
dig +noall +answer @127.0.0.1 -p 5353 lab.example.com CAA
```

```text
lab.example.com.	300	IN	CAA	0 issue "letsencrypt.org"
```

CAA는 "이 도메인 인증서는 어떤 인증기관(CA)이 발급할 수 있는지"를 알려 줍니다. `0 issue "letsencrypt.org"`는 Let's Encrypt만 발급하도록 제한한 예입니다(RFC 8659). [Nginx 리버스 프록시와 HTTPS](/network/nginx-reverse-proxy-https-certbot-guide/) 글처럼 Let's Encrypt 인증서를 발급받는 도메인이라면 한 번 확인해 볼 만합니다.

```bash
dig +noall +answer @127.0.0.1 -p 5353 _https._tcp.lab.example.com SRV
```

```text
_https._tcp.lab.example.com. 300 IN	SRV	10 5 443 www.lab.example.com.
```

SRV는 `_서비스._프로토콜.도메인` 이름으로 묻고, `10 5 443 www.lab.example.com.`은 **우선순위 10, 가중치 5, 포트 443, 대상 `www.lab.example.com.`**을 뜻합니다(RFC 2782).

### SOA와 `+multiline`

```bash
dig +noall +answer @127.0.0.1 -p 5353 lab.example.com SOA
```

```text
lab.example.com.	900	IN	SOA	ns1.lab.example.com. hostmaster.lab.example.com. 2026122701 3600 600 86400 300
```

한 줄은 읽기 어려우니 `+multiline`으로 필드 이름을 붙여 보겠습니다.

```bash
dig +multiline +noall +answer @127.0.0.1 -p 5353 lab.example.com SOA
```

```text
lab.example.com.	900 IN SOA ns1.lab.example.com. hostmaster.lab.example.com. (
				2026122701 ; serial
				3600       ; refresh (1 hour)
				600        ; retry (10 minutes)
				86400      ; expire (1 day)
				300        ; minimum (5 minutes)
				)
```

| 필드 | 값 | 의미 |
|---|---|---|
| `origin`(MNAME) | `ns1.lab.example.com.` | 영역의 주 네임서버 |
| `mail addr`(RNAME) | `hostmaster.lab.example.com.` | 관리자 메일. 첫 점을 `@`로 바꾼 `hostmaster@lab.example.com` |
| `serial` | `2026122701` | 영역 파일 버전. 레코드를 바꾸면 이 숫자를 올려야 보조 네임서버가 갱신을 받음 |
| `refresh` | `3600` | 보조 네임서버가 주 네임서버에 갱신을 확인하는 주기(초) |
| `retry` | `600` | 갱신 실패 시 재시도 간격(초) |
| `expire` | `86400` | 주 네임서버에 오래 닿지 못하면 이 영역을 버리는 시간(초) |
| `minimum` | `300` | 부정 캐시(NXDOMAIN 같은 "없음" 응답) TTL(초). RFC 2308은 SOA 레코드 TTL과 이 값 중 작은 쪽을 캐시 기간으로 씁니다 |

### 역방향 조회 `-x`와 와일드카드

`-x 192.0.2.10`은 주소를 거꾸로 뒤집어 `10.2.0.192.in-addr.arpa`를 PTR로 묻습니다. IPv6는 `ip6.arpa` 아래에 니블 단위로 만듭니다.

```bash
dig +noall +answer @127.0.0.1 -p 5353 -x 192.0.2.10
```

```text
10.2.0.192.in-addr.arpa. 300	IN	PTR	lab.example.com.
```

PTR은 **도메인 소유자가 아니라 IP 주소를 가진 쪽**이 설정하며, 모든 IP에 PTR이 있는 것은 아닙니다. 서버 호스트명·메일 서버 평판 확인에 주로 씁니다.

와일드카드 레코드는 "없는 하위 이름"까지 한 번에 받아 주는 설정입니다. `*.wild.lab.example.com`이 있으면 존재하지 않는 `abc.wild.lab.example.com`을 물었을 때 질문한 이름 그대로 답이 돌아옵니다.

```bash
dig +noall +answer @127.0.0.1 -p 5353 abc.wild.lab.example.com
```

```text
abc.wild.lab.example.com. 300	IN	A	192.0.2.99
```

## 3장. 출력 줄이기: `+short`, `+noall +answer`, `+ttlunits`

사람이 읽을 때는 기본 출력이 좋지만, 스크립트·빠른 확인에는 줄여 쓰는 옵션이 편합니다.

### `+short` — 값만 출력

```bash
dig +short @127.0.0.1 -p 5353 lab.example.com
```

```text
192.0.2.10
```

```bash
dig +short @127.0.0.1 -p 5353 lab.example.com MX
```

```text
10 mail.lab.example.com.
20 mail2.lab.example.com.
```

```bash
dig +short @127.0.0.1 -p 5353 lab.example.com TXT
```

```text
"v=spf1 include:_spf.example.com ~all"
```

TXT는 큰따옴표까지 그대로 나옵니다. CNAME을 따라간 결과는 두 줄로 나옵니다(별칭 이름 → 실제 IP).

```bash
dig +short @127.0.0.1 -p 5353 www.lab.example.com
```

```text
lab.example.com.
192.0.2.10
```

```bash
dig +short @127.0.0.1 -p 5353 -x 192.0.2.10
```

```text
lab.example.com.
```

### `+short`의 함정: NXDOMAIN도 빈 출력, 종료 코드 0

여기가 정말 자주 걸리는 곳입니다. `+short`는 ANSWER 섹션의 값만 출력하므로, **도메인이 존재하지 않아도(NXDOMAIN) 아무것도 출력하지 않고 정상 종료(0)** 합니다.

```bash
dig +short @127.0.0.1 -p 5353 nope.lab.example.com
echo "exit=$?"
```

```text
exit=0
```

"값이 비었다"는 것만으로는 NXDOMAIN인지, 서버 장애인지, 그 타입만 없는 것(NODATA)인지 구분할 수 없습니다. 스크립트에서는 아래처럼 **`+noall +comments`로 status를 확인**하거나 `+noall +answer`를 써서 TTL·레코드 타입까지 남기세요. 이 방법은 뒤의 [실전 점검 스크립트](#9장-실전-레코드-변경-후-전파점검-스크립트)에서 그대로 씁니다.

### `+noall +answer` 와 `+ttlunits`

`+noall +answer`는 이름·TTL·클래스·타입·값만 남깁니다. 스크립트에서 TTL이 필요할 때 좋습니다. `+ttlunits`를 함께 쓰면 TTL을 `1h`처럼 사람이 읽기 쉬운 단위로 바꿔 줍니다.

```bash
dig +ttlunits +noall +answer @127.0.0.1 -p 5353 lab.example.com NS
```

```text
lab.example.com.	1h	IN	NS	ns1.lab.example.com.
lab.example.com.	1h	IN	NS	ns2.lab.example.com.
```

## 4장. 서버 지정(`@`, `-p`)과 전파 점검

### 기본 서버와 `@서버`

서버를 지정하지 않으면 `/etc/resolv.conf`에 적힌 서버에게 묻습니다. 어느 서버가 답했는지는 `+noall +stats`의 `SERVER` 줄로 확인합니다.

```bash
dig example.com +noall +stats
```

```text
;; Query time: 4 msec
;; SERVER: 1.1.1.1#53(1.1.1.1) (UDP)
;; WHEN: Sun Dec 27 09:30:53 KST 2026
;; MSG SIZE  rcvd: 72
```

(이 글의 실습 환경은 `/etc/resolv.conf`에 `1.1.1.1`·`1.0.0.1`을 두었습니다. 실제 PC에서는 그 줄에 통신사·공유기 DNS가 보일 것입니다.)

특정 서버에 직접 묻고 싶으면 `@서버`를 붙입니다. 공개 리졸버에 물으면 캐시된 답을 받고, 도메인의 권한 서버에 물으면 캐시 없이 원본을 받습니다.

```bash
dig @1.1.1.1 example.com A +noall +answer
```

```text
example.com.		67	IN	A	104.20.23.154
example.com.		67	IN	A	172.66.147.243
```

```bash
dig @1.0.0.1 example.com A +noall +answer
```

```text
example.com.		67	IN	A	172.66.147.243
example.com.		67	IN	A	104.20.23.154
```

`-p 5353`처럼 포트를 바꿔 묻을 수도 있습니다. 기본 포트 53이 아닌 DNS 서버(테스트용·컨테이너 안 등)를 확인할 때 씁니다. 이 글의 실습용 서버도 5353 포트에 떠 있어서 모든 실습 명령에 `@127.0.0.1 -p 5353`을 붙였습니다.

### 레코드 변경 후 전파 점검

도메인 레코드를 바꾼 뒤 "왜 아직 옛 IP로 접속되지?"라는 질문의 답은 대개 **TTL 캐시**입니다. 재귀 리졸버는 예전 답을 TTL 동안 저장해 두므로, 여러 리졸버에 같은 질의를 던져 답과 TTL을 비교하는 것이 전파 확인의 기본입니다.

```bash
for ns in 1.1.1.1 1.0.0.1; do
  printf '== %s ==\n' "$ns"
  dig +noall +answer @"$ns" example.com A
done
```

```text
== 1.1.1.1 ==
example.com.		67	IN	A	172.66.147.243
example.com.		67	IN	A	104.20.23.154
== 1.0.0.1 ==
example.com.		18	IN	A	172.66.147.243
example.com.		18	IN	A	104.20.23.154
```

TTL이 서버마다 다르면 각자 다른 시점에 캐시했다는 뜻이고, 답이 다르면 아직 옛 레코드가 남아 있거나 일부 네임서버에 반영되지 않은 것입니다. 실무에서는 이렇게 확인합니다.

1. 바꾸기 전에 **TTL을 줄여 둡니다**(예: 3600 → 300). 적어도 예전 TTL만큼 시간이 지난 뒤에 바꿔야 빨리 퍼집니다.
2. 바꾼 뒤에는 공개 리졸버 여러 곳(`1.1.1.1`, `1.0.0.1`, `8.8.8.8`, `9.9.9.9`)에 `dig +noall +answer @리졸버 도메인 타입`으로 물어봅니다.
3. 필요하면 **권한 네임서버에 직접** 물어봅니다. `dig +short example.com NS`로 네임서버 이름을 구한 뒤 `dig @그_네임서버 도메인 A`처럼 확인하면 캐시를 건너뛰고 실제 영역 파일의 값을 볼 수 있습니다.

## 5장. nslookup 사용법

`nslookup`은 `dig`보다 오래된 도구지만 윈도우에도 기본 포함되어 있어서, "윈도우에서 한 줄로 확인"할 때 특히 편합니다. 문법은 `nslookup [옵션] 이름 [서버]`입니다.

### 기본 조회 — A와 AAAA를 함께 묻는다

```bash
nslookup -port=5353 lab.example.com 127.0.0.1
```

```text
Server:		127.0.0.1
Address:	127.0.0.1#5353

Name:	lab.example.com
Address: 192.0.2.10
Name:	lab.example.com
Address: 2001:db8::10
```

타입을 지정하지 않으면 `nslookup`은 **A를 먼저, 이어서 AAAA를** 묻습니다(man nslookup: "The defaults are A and then AAAA"). 그래서 `lab.example.com`처럼 둘 다 있는 도메인은 IPv4·IPv6 주소가 나란히 나옵니다. 답을 보낸 서버가 권한 서버(`aa`)면 `Non-authoritative answer` 문구가 붙지 않습니다.

반면 공개 리졸버에 물으면 이렇게 나옵니다.

```bash
nslookup example.com 1.1.1.1
```

```text
Server:		1.1.1.1
Address:	1.1.1.1#53

Non-authoritative answer:
Name:	example.com
Address: 172.66.147.243
Name:	example.com
Address: 104.20.23.154
Name:	example.com
Address: 2606:4700:10::6814:179a
Name:	example.com
Address: 2606:4700:10::ac42:93f3
```

`Non-authoritative answer`는 **권한 서버가 아닌 재귀 리졸버(캐시 포함)가 준 답**이라는 표시일 뿐, 오류가 아닙니다. 실제 DNS 캐시·브라우저·앱이 보는 답과 비슷한 쪽은 오히려 이쪽입니다.

### 타입 지정 `-type=`

```bash
nslookup -port=5353 -type=MX lab.example.com 127.0.0.1
```

```text
Server:		127.0.0.1
Address:	127.0.0.1#5353

lab.example.com	mail exchanger = 10 mail.lab.example.com.
lab.example.com	mail exchanger = 20 mail2.lab.example.com.
```

```bash
nslookup -port=5353 -type=NS lab.example.com 127.0.0.1
```

```text
Server:		127.0.0.1
Address:	127.0.0.1#5353

lab.example.com	nameserver = ns1.lab.example.com.
lab.example.com	nameserver = ns2.lab.example.com.
```

```bash
nslookup -port=5353 -type=SOA lab.example.com 127.0.0.1
```

```text
Server:		127.0.0.1
Address:	127.0.0.1#5353

lab.example.com
	origin = ns1.lab.example.com
	mail addr = hostmaster.lab.example.com
	serial = 2026122701
	refresh = 3600
	retry = 600
	expire = 86400
	minimum = 300
```

SOA는 필드별로 이름을 붙여 읽기 쉽게 풀어서 보여 줍니다.

```bash
nslookup -port=5353 -type=TXT lab.example.com 127.0.0.1
```

```text
Server:		127.0.0.1
Address:	127.0.0.1#5353

lab.example.com	text = "v=spf1 include:_spf.example.com ~all"
```

```bash
nslookup -port=5353 -type=SRV _https._tcp.lab.example.com 127.0.0.1
```

```text
Server:		127.0.0.1
Address:	127.0.0.1#5353

_https._tcp.lab.example.com	service = 10 5 443 www.lab.example.com.
```

```bash
nslookup -port=5353 -type=CAA lab.example.com 127.0.0.1
```

```text
Server:		127.0.0.1
Address:	127.0.0.1#5353

lab.example.com	rdata_257 = 0 issue "letsencrypt.org"
```

CAA처럼 BIND nslookup이 이름을 모르는 타입은 `rdata_257`처럼 타입 번호를 붙여 보여 줍니다. 값(`0 issue "letsencrypt.org"`)은 그대로 읽으면 됩니다. 이런 타입은 `dig` 출력이 더 깔끔합니다.

IP로 이름을 찾는 PTR 조회는 이름 자리에 IP 주소를 그대로 넣습니다.

```bash
nslookup -port=5353 192.0.2.10 127.0.0.1
```

```text
10.2.0.192.in-addr.arpa	name = lab.example.com.
```

실시간 예로 `example.com`의 MX를 `1.1.1.1`에 물어보겠습니다.

```bash
nslookup -type=MX example.com 1.1.1.1
```

```text
Server:		1.1.1.1
Address:	1.1.1.1#53

Non-authoritative answer:
example.com	mail exchanger = 0 .

Authoritative answers can be found from:
```

`0 .`은 **null MX**로 "이 도메인은 메일을 받지 않는다"는 공식 표시입니다(RFC 7505). 메일이 안 간다고 할 때 `MX 0 .`이 보이면 설정 실수가 아니라 의도된 "받지 않음"일 수 있습니다. 같은 맥락에서 `example.com`의 TXT에는 `v=spf1 -all`("이 도메인으로는 메일을 보내지 않음")이 들어 있습니다.

### 대화형 모드 `-`

질의를 여러 번 하거나 타입을 바꿔 가며 볼 때는 대화형 모드가 편합니다. 첫 인자로 `-`를 주고 두 번째로 서버를 적으면 대화형으로 들어갑니다.

```bash
printf 'set type=MX\nlab.example.com\nset type=NS\nlab.example.com\nexit\n' | nslookup -port=5353 - 127.0.0.1
```

```text
Server:		127.0.0.1
Address:	127.0.0.1#5353

lab.example.com	mail exchanger = 10 mail.lab.example.com.
lab.example.com	mail exchanger = 20 mail2.lab.example.com.
Server:		127.0.0.1
Address:	127.0.0.1#5353

lab.example.com	nameserver = ns1.lab.example.com.
lab.example.com	nameserver = ns2.lab.example.com.
```

대화형에서 쓰는 명령입니다.

| 명령 | 하는 일 |
|---|---|
| `set type=MX` | 질의 타입 변경 (`A`, `AAAA`, `MX`, `NS`, `TXT`, `SOA`, `PTR`, `ANY` ...) |
| `set port=5353` | 기본 포트 변경 |
| `server 1.1.1.1` | 질의할 서버 변경 |
| `set debug` | 응답 패킷의 자세한 내용과 **TTL** 표시 |
| `set all` | 현재 설정값 한눈에 보기 |
| `exit` | 종료 (또는 Ctrl+D) |

`set all`로 기본값을 확인해 보겠습니다.

```bash
printf 'set all\nexit\n' | nslookup -port=5353 - 127.0.0.1
```

```text
Default server: 127.0.0.1
Address: 127.0.0.1#5353

Set options:
  novc			nodebug		nod2
  search		recurse
  timeout = 2		retry = 2	port = 5353	ndots = 1
  querytype = A       	class = IN
  srchlist = 
```

`timeout = 2`, `retry = 2`, `ndots = 1`, `search`·`recurse`가 기본값입니다. 기본 timeout=2초, retry=2회라 응답이 없으면 꽤 기다리게 되니, 스크립트에서는 `-timeout=1 -retry=1`로 줄이는 편이 좋습니다.

### TTL을 보는 법 — `-debug`

`nslookup` 기본 출력은 TTL을 숨깁니다. TTL이 궁금하면 `-debug`를 붙입니다.

```bash
nslookup -port=5353 -debug -type=A lab.example.com 127.0.0.1
```

```text
Server:		127.0.0.1
Address:	127.0.0.1#5353

------------
    QUESTIONS:
	lab.example.com, type = A, class = IN
    ANSWERS:
    ->  lab.example.com
	internet address = 192.0.2.10
	ttl = 300
    AUTHORITY RECORDS:
    ADDITIONAL RECORDS:
------------
Name:	lab.example.com
Address: 192.0.2.10
```

### 종료 코드: NXDOMAIN은 1, "No answer"는 0

`nslookup`은 실패한 질의가 있으면 종료 코드 1을 돌려준다고 문서에 적혀 있습니다. 실제로 9.20.30에서 확인해 보면 NXDOMAIN은 1, 이름은 있지만 그 타입이 없는 NODATA("No answer")는 **0**으로 나옵니다. 종료 코드만으로는 NODATA를 실패로 구분할 수 없으니 출력 문구도 함께 봐야 합니다.

```bash
nslookup -port=5353 nope.lab.example.com 127.0.0.1
echo "exit=$?"
```

```text
Server:		127.0.0.1
Address:	127.0.0.1#5353

** server can't find nope.lab.example.com: NXDOMAIN

exit=1
```

```bash
nslookup -port=5353 -type=AAAA onlya.lab.example.com 127.0.0.1
echo "exit=$?"
```

```text
Server:		127.0.0.1
Address:	127.0.0.1#5353

*** Can't find onlya.lab.example.com: No answer

exit=0
```

## 6장. host 명령으로 한눈에 보기

`host`는 같은 BIND 패키지에 든 요약 도구입니다. 이름을 주면 A·AAAA·MX를 사람이 읽는 문장으로 정리해 주고, IP를 주면 역방향(PTR)을 자동으로 물어봅니다. `-p`로 포트도 지정할 수 있습니다.

```bash
host -p 5353 lab.example.com 127.0.0.1
```

```text
Using domain server:
Name: 127.0.0.1
Address: 127.0.0.1#5353
Aliases: 

lab.example.com has address 192.0.2.10
lab.example.com has IPv6 address 2001:db8::10
lab.example.com mail is handled by 10 mail.lab.example.com.
lab.example.com mail is handled by 20 mail2.lab.example.com.
```

```bash
host -p 5353 -t TXT lab.example.com 127.0.0.1
```

```text
Using domain server:
Name: 127.0.0.1
Address: 127.0.0.1#5353
Aliases: 

lab.example.com descriptive text "v=spf1 include:_spf.example.com ~all"
```

```bash
host -p 5353 192.0.2.10 127.0.0.1
```

```text
Using domain server:
Name: 127.0.0.1
Address: 127.0.0.1#5353
Aliases: 

10.2.0.192.in-addr.arpa domain name pointer lab.example.com.
```

없는 이름은 실패 이유(3 = NXDOMAIN)와 함께 종료 코드 1을 돌려줍니다. 스크립트에서 성공/실패만 볼 때 편합니다.

```bash
host -p 5353 nope.lab.example.com 127.0.0.1
echo "exit=$?"
```

```text
Using domain server:
Name: 127.0.0.1
Address: 127.0.0.1#5353
Aliases: 

Host nope.lab.example.com not found: 3(NXDOMAIN)
exit=1
```

`host -C 도메인`은 도메인의 여러 권한 네임서버에 SOA를 물어 값이 같은지 비교해 줍니다. 네임서버 간 설정이 어긋났을 때 쓰는 기능입니다.

## 7장. 응답 코드와 자주 겪는 오류

`dig`의 `status:`(RCODE)와 `nslookup`의 마지막 줄이 무엇을 말하는지 표로 정리했습니다.

| 응답/메시지 | 뜻 | 흔한 원인 | 다음에 할 일 |
|---|---|---|---|
| `NOERROR` + ANSWER 있음 | 정상 | — | TTL 확인, 전파 비교 |
| `NOERROR` + ANSWER 0 (`nslookup`에는 `No answer`) | **NODATA**: 이름은 있지만 그 타입이 없음 | AAAA 미설정, MX 미설정, CNAME은 있는데 대상에 해당 타입 없음 | 다른 타입 질의, CNAME 확인, 설정 누락 점검 |
| `NXDOMAIN` (`server can't find ...: NXDOMAIN`) | **이름 자체가 없음** | 도메인 오타, 영역 미등록, 전파 전 | 철자·네임서버(NS)·영역 설정 확인 |
| `SERVFAIL` | 리졸버가 답을 못 얻음 | DNSSEC 검증 실패, 권한 서버 장애 | EDE 줄 확인, 다른 리졸버(`@1.0.0.1`) 시도 |
| `REFUSED` | 이 서버는 그 영역에 답할 권한이 없음 | `@서버`를 잘못 지정, 재귀 꺼진 서버 | 서버 주소 확인, 권한 서버에 직접 묻기 |
| `NOTIMP` | 지원하지 않는 요청 | 일부 리졸버의 `ANY` 거부 | 개별 타입(A·MX·TXT)으로 조회 |
| `connection refused` | 포트가 닫혀 있음(ICMP 거부) | 서버 미실행, 포트 오타 | `-p` 확인, 서버 프로세스·방화벽 확인 |
| `timed out` / `no servers could be reached` | 응답이 없음 | 방화벽이 패킷을 버림, IP·라우팅 문제 | `+time=1 +tries=1`로 빠르게 확인 |
| `couldn't get address for '...': not found` | `@서버` 호스트명을 못 풂 | 서버 이름 오타 | IP로 직접 지정 |

### NXDOMAIN과 NODATA를 사례로 구분하기

실습용 `lab.example.com` 영역에는 이름은 있지만 A 레코드만 있는 호스트(`onlya.lab.example.com`)가 있습니다. 없는 이름 `nope.lab.example.com`과 나란히 물어보겠습니다.

```bash
dig @127.0.0.1 -p 5353 nope.lab.example.com +noall +comments +authority
```

```text
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 51763
;; flags: qr aa rd; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 0
;; WARNING: recursion requested but not available

;; AUTHORITY SECTION:
lab.example.com.	900	IN	SOA	ns1.lab.example.com. hostmaster.lab.example.com. 2026122701 3600 600 86400 300
```

**NXDOMAIN**입니다. `AUTHORITY SECTION`에 영역의 SOA가 함께 오는데, 여기서 `minimum` 값이 "없음" 응답을 캐시할 시간(부정 TTL)이 됩니다.

```bash
dig @127.0.0.1 -p 5353 onlya.lab.example.com AAAA +noall +comments +answer +authority
```

```text
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 40830
;; flags: qr aa rd; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 0
;; WARNING: recursion requested but not available

;; AUTHORITY SECTION:
lab.example.com.	900	IN	SOA	ns1.lab.example.com. hostmaster.lab.example.com. 2026122701 3600 600 86400 300
```

이름은 있지만 AAAA 레코드가 없으므로 **status는 NOERROR, ANSWER는 0**입니다. NXDOMAIN과 달리 "이 이름은 존재한다"는 사실을 알려 주는 답입니다.

### REFUSED — 권한 없는 서버에게 물었을 때

실습용 서버는 `lab.example.com`만 담당하므로, 다른 도메인 `example.org`를 물으면 `REFUSED`를 돌려줍니다.

```bash
dig @127.0.0.1 -p 5353 example.org +noall +comments
```

```text
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 17270
;; flags: qr aa rd; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 0
;; WARNING: recursion requested but not available
```

### 연결 거부·타임아웃·서버 이름 오류

닫힌 포트에 물으면 즉시 `connection refused`, 방화벽이 패킷을 조용히 버리면 `+time`만큼 기다린 뒤 `timed out`이 납니다. 둘 다 종료 코드는 9(`No reply from server`)입니다.

```bash
dig @127.0.0.1 -p 5399 lab.example.com +noall +comments
echo "exit=$?"
```

```text
;; communications error to 127.0.0.1#5399: connection refused
;; communications error to 127.0.0.1#5399: connection refused
;; no servers could be reached
exit=9
```

```bash
dig @127.0.0.1 -p 5398 +time=1 +tries=1 lab.example.com +noall +comments
echo "exit=$?"
```

```text
;; communications error to 127.0.0.1#5398: timed out
;; no servers could be reached
exit=9
```

`@` 뒤에 해석되지 않는 호스트명을 적으면 질의 자체를 보내지 못하고 종료 코드 1로 끝납니다.

```bash
dig @nonexistent.invalid lab.example.com +noall +comments
echo "exit=$?"
```

```text
dig: couldn't get address for 'nonexistent.invalid': not found
exit=1
```

`nslookup`에서 닫힌 포트에 물으면 같은 상황이 이렇게 보이고, 종료 코드는 1입니다.

```bash
nslookup -port=5399 -timeout=1 -retry=1 lab.example.com 127.0.0.1
echo "exit=$?"
```

```text
;; communications error to 127.0.0.1#5399: connection refused
;; no servers could be reached

exit=1
```

### SERVFAIL과 DNSSEC 검증 실패, EDE

DNSSEC 검증이 실패하는 공개 테스트 도메인 `dnssec-failed.org`를 `1.1.1.1`에 물어보겠습니다.

```bash
dig @1.1.1.1 dnssec-failed.org A +noall +comments +answer
```

```text
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL, id: 48226
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; EDE: 9 (DNSKEY Missing): (no SEP matching the DS found for dnssec-failed.org.)
```

`status: SERVFAIL`과 함께 `EDE: 9 (DNSKEY Missing)` 줄이 보입니다. **EDE(Extended DNS Error, RFC 8914)**는 SERVFAIL·REFUSED 같은 응답에 "왜 실패했는지"를 사람이 읽을 수 있는 코드와 문장으로 덧붙이는 EDNS 옵션입니다. 9번은 "부모의 DS는 있는데 자식의 일치하는 DNSKEY를 찾지 못했다"는 뜻입니다.

`+cd`(Checking Disabled)를 붙이면 검증을 끄고 물어 답 자체가 있는지 확인할 수 있습니다. **원인 진단용**으로만 쓰고, 보통 조회에서는 붙이지 않습니다.

```bash
dig +cd @1.1.1.1 dnssec-failed.org A +noall +comments +answer
```

```text
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 34815
;; flags: qr rd ra cd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; EDE: 9 (DNSKEY Missing): (no SEP matching the DS found for dnssec-failed.org.)
;; ANSWER SECTION:
dnssec-failed.org.	300	IN	A	96.99.227.255
```

`SERVFAIL`이 보이면 같은 질의를 다른 리졸버(`@1.0.0.1`)에 던져 보고, EDE 줄을 읽고, `+cd` 결과와 비교해 "레코드는 있는데 검증에서 걸렸는지", "권한 서버가 아예 응답을 못 하는지"를 가릅니다.

### ANY가 NOTIMP로 거절될 때

예전에는 `dig 도메인 ANY`로 모든 레코드를 한 번에 꺼냈지만, 지금은 크기 증폭 공격에 악용된다고 RFC 8482로 ANY 응답을 최소화하는 것이 표준 관행이 됐습니다. `1.1.1.1`은 ANY를 아예 지원하지 않는다고 답합니다.

```bash
dig @1.1.1.1 example.com ANY +noall +comments +answer
```

```text
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOTIMP, id: 26487
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; EDE: 21 (Not Supported)
```

`NOTIMP` + `EDE: 21 (Not Supported)`입니다. 리졸버에 따라 HINFO `"RFC8482"` 레코드를 주거나 일부 레코드만 돌려주기도 합니다. ANY로 한 번에 꺼내려 하지 말고 **타입별로 하나씩** 묻게 되면 이런 답을 만날 일이 없습니다.

### DNSSEC 확인 — `+dnssec`과 `ad` 플래그

`+dnssec`을 붙이면 질의에 DO 비트를 세워 RRSIG(서명)까지 함께 받습니다. 리졸버가 서명을 검증해 통과했다면 헤더에 `ad` 플래그가 붙습니다.

```bash
dig +dnssec @1.1.1.1 cloudflare.com A +noall +comments +answer
```

```text
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 47878
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 3, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags: do; udp: 1232
;; ANSWER SECTION:
cloudflare.com.		300	IN	A	104.16.132.229
cloudflare.com.		300	IN	A	104.16.133.229
cloudflare.com.		300	IN	RRSIG	A 13 2 300 20261228013045 20261225233045 34505 cloudflare.com. lIYpB1udysB28hhFC2p2x+c93O+QtOxmaeoRScm1YRYK4cHfCuNFqF1A jojr6idTxkszB1e30VArTBk9+40crA==
```

`flags`에 `ad`가 있고 `RRSIG` 레코드가 함께 왔습니다. `; EDNS: version: 0, flags: do;`처럼 `do`가 보이는 것도 `+dnssec`의 결과입니다. 반대로 `SERVFAIL`인데 `ad`가 없다면 검증에 실패한 답입니다.

## 8장. 53 포트가 막혔을 때 — DoH(`+https`)

회사·학교·호텔 와이파이처럼 UDP·TCP 53 포트가 막힌 곳에서는 일반 `dig`가 `no servers could be reached`로 끝납니다. 이때 **443 포트 위에 DNS를 얹은 DNS over HTTPS(DoH)**로 물어볼 수 있습니다. BIND 9.18 이상의 `dig`는 `+https` 옵션을 지원합니다.

```bash
dig +https @cloudflare-dns.com example.com A +noall +answer +stats
```

```text
example.com.		65	IN	A	104.20.23.154
example.com.		65	IN	A	172.66.147.243
;; Query time: 8 msec
;; SERVER: 104.16.248.249#443(cloudflare-dns.com) (HTTPS)
;; WHEN: Sun Dec 27 09:30:55 KST 2026
;; MSG SIZE  rcvd: 72
```

`SERVER` 줄이 `#443(cloudflare-dns.com) (HTTPS)`처럼 **443 포트, HTTPS**로 표시됩니다. `@` 뒤에는 DoH를 제공하는 호스트 이름(`cloudflare-dns.com`, `dns.google`)을 적고, 기본 경로는 `/dns-query`입니다. Google Public DNS로도 됩니다.

```bash
dig +https @dns.google example.com A +short
```

```text
104.20.23.154
172.66.147.243
```

`+https-get`은 HTTP GET 방식, `+tls`는 DNS over TLS(기본 853 포트)입니다. 이 실습 환경에서는 853 포트가 막혀 `+tls`는 `connection refused`가 났고, 443을 쓰는 `+https`는 정상 동작했습니다. 브라우저 기본 DoH와 다른 경로로 확인하는 용도로만 쓰고, 일반 진단에서는 `@1.1.1.1` 같은 일반 DNS를 먼저 시도하는 편이 좋습니다.

## 9장. 실전: 레코드 변경 후 전파·점검 스크립트

`dig +short`가 NXDOMAIN에도 빈 출력으로 성공(0)하는 함정과, `dig` 종료 코드 9(응답 없음)를 함께 처리하는 점검 스크립트입니다. 도메인의 A 레코드에 기대한 IP가 들어 있는지 확인하고, 실패 유형별로 다른 종료 코드를 돌려줍니다.

```bash
#!/usr/bin/env bash
# 사용법: ./dns_check.sh 도메인 기대IP [서버] [포트]
set -euo pipefail
domain="${1:?도메인을 지정하세요}"
expected="${2:?기대 IP를 지정하세요}"
server="${3:-1.1.1.1}"
port="${4:-53}"

if ! comments="$(dig +noall +comments @"$server" -p "$port" "$domain" A 2>&1)"; then
  echo "FAIL  $domain  서버에 응답 없음"
  exit 3
fi
if ! grep -q 'status: NOERROR' <<<"$comments"; then
  echo "FAIL  $domain  상태 오류: $(grep -o 'status: [A-Z]*' <<<"$comments" | head -1)"
  exit 2
fi
got="$(dig +short @"$server" -p "$port" "$domain" A | sort | tr '\n' ' ' | sed 's/ $//')"
if [[ " $got " == *" $expected "* ]]; then
  echo "OK    $domain -> $got"
  exit 0
fi
echo "FAIL  $domain  기대=$expected  실제=${got:-없음}"
exit 1
```

실습용 서버로 성공·불일치·NXDOMAIN·서버 무응답 네 가지 경로를 실행해 보겠습니다.

```bash
./dns_check.sh lab.example.com 192.0.2.10 127.0.0.1 5353; echo "exit=$?"
./dns_check.sh lab.example.com 192.0.2.99 127.0.0.1 5353; echo "exit=$?"
./dns_check.sh nope.lab.example.com 192.0.2.10 127.0.0.1 5353; echo "exit=$?"
./dns_check.sh lab.example.com 192.0.2.10 127.0.0.1 5399; echo "exit=$?"
```

```text
OK    lab.example.com -> 192.0.2.10
exit=0
FAIL  lab.example.com  기대=192.0.2.99  실제=192.0.2.10
exit=1
FAIL  nope.lab.example.com  상태 오류: status: NXDOMAIN
exit=2
FAIL  lab.example.com  서버에 응답 없음
exit=3
```

| 종료 코드 | 뜻 |
|---|---|
| 0 | 기대한 IP가 응답에 있음 |
| 1 | 이름은 있지만 기대 IP가 없음(전파 지연·레코드 변경 확인) |
| 2 | NXDOMAIN·REFUSED 같은 상태 오류 |
| 3 | 서버에 응답 없음(네트워크·방화벽·서버 장애) |

cron에 걸어 5분마다 기록해 두면 레코드 변경·도메인 만료·네임서버 장애를 로그로 남길 수 있습니다.

```bash
# crontab -e 로 추가 (경로·도메인·IP는 실제 값으로)
*/5 * * * * /usr/local/bin/dns_check.sh www.example.com 192.0.2.10 1.1.1.1 >> /var/log/dns_check.log 2>&1
```

## 10장. 자주 쓰는 옵션 치트시트

### dig

| 옵션 | 설명 |
|---|---|
| `@서버` | 질의할 DNS 서버 지정 (IP 또는 호스트명) |
| `-p 포트` | 기본 53 대신 다른 포트 |
| `-x IP` | 역방향(PTR) 조회. IPv4는 `in-addr.arpa`, IPv6는 `ip6.arpa` |
| `-t 타입` | 타입을 옵션으로 지정 (`dig -t MX example.com`) |
| `-4` / `-6` | IPv4 / IPv6 전송만 사용 |
| `-f 파일` | 여러 질의를 파일에서 읽어 배치 실행 |
| `+short` | 값만 출력. NXDOMAIN이어도 빈 출력·종료 코드 0 |
| `+noall +answer` | ANSWER 섹션만 출력(TTL 포함) |
| `+noall +comments` | HEADER/QUESTION/OPT 등 주석만 출력(status 확인용) |
| `+stats` | 통계(SERVER·Query time·WHEN) 표시. `+noall +stats`로 통계만 출력 |
| `+ttlunits` | TTL을 `1h`처럼 단위로 표시 |
| `+multiline` | SOA·DNSKEY 등을 필드 이름과 함께 여러 줄로 표시 |
| `+tcp` | UDP 대신 TCP로 질의 |
| `+ignore` | `tc`(잘림)일 때 TCP로 재시도하지 않음 |
| `+time=N` | 질의 타임아웃(초, 기본 5) |
| `+tries=N` | 시도 횟수(기본 3) |
| `+dnssec` | DO 비트를 세워 RRSIG까지 요청 |
| `+cd` | DNSSEC 검증 끄기(진단용) |
| `+https` / `+https-get` | DoH(443 포트)로 질의. BIND 9.18 이상 |
| `+tls` | DoT(853 포트)로 질의. BIND 9.18 이상 |
| `+trace` | 루트부터 위임 경로를 따라가며 추적. 루트·TLD 서버의 53 포트에 직접 닿을 수 있어야 동작 |

### nslookup

| 옵션·명령 | 설명 |
|---|---|
| `nslookup 이름 [서버]` | 비대화형 조회. 타입 생략 시 A와 AAAA를 함께 |
| `-type=MX` / `-query=MX` | 타입 지정 (`set type=MX`와 동일) |
| `-port=5353` | 포트 지정 |
| `-timeout=1 -retry=1` | 응답 대기·재시도 줄이기(기본 2초·2회) |
| `-debug` | 패킷 상세와 TTL 출력 |
| `-vc` | TCP 사용 |
| `nslookup - 서버` | 대화형 모드 |
| `set type=`, `set port=`, `server`, `set all`, `exit` | 대화형 명령 |

### host

| 옵션 | 설명 |
|---|---|
| `-t 타입` | 타입 지정 (`host -t MX example.com`) |
| `-p 포트` | 포트 지정 |
| `-v` | 상세 출력 (`dig`처럼 헤더·플래그까지) |
| `-C` | 권한 네임서버들의 SOA를 서로 비교 |
| `-W 초` | 응답 대기 시간 |

### 윈도우에서는

윈도우에도 `nslookup`이 기본으로 있으므로 대화형에서 `set type=MX` 후 도메인을 입력하거나 `nslookup -type=MX example.com 1.1.1.1`처럼 쓸 수 있습니다. PowerShell에는 같은 목적의 `Resolve-DnsName`이 있습니다.

```powershell
Resolve-DnsName -Name example.com -Type MX -Server 1.1.1.1
```

## 마무리: DNS 조회 체크리스트

- [ ] 도메인 기본 확인은 `dig 도메인` 또는 `dig +short 도메인`. `+short`는 **빈 출력이어도 성공(0)**일 수 있으므로 상태 확인이 필요하면 `+noall +comments`나 `+noall +answer`.
- [ ] 레코드 타입을 지정해 본다: `A`, `AAAA`, `MX`, `NS`, `TXT`, `SOA`, `CAA`, `SRV`. 타입을 생략하면 A만 조회된다.
- [ ] "이름 없음(NXDOMAIN)"과 "타입 없음(NODATA, NOERROR + ANSWER 0)"을 구분한다.
- [ ] `@서버`로 리졸버와 권한 서버를 구분해 묻고, `SERVER` 줄로 어느 서버가 답했는지 확인한다.
- [ ] 레코드를 바꾼 뒤에는 TTL이 지나기를 기다리고, 여러 리졸버에 `+noall +answer`로 TTL·값을 비교한다.
- [ ] `SERVFAIL`에는 EDE 줄을 읽고, 다른 리졸버·`+cd`와 비교해 DNSSEC 검증 실패인지 권한 서버 장애인지 가른다.
- [ ] 53 포트가 막히면 `dig +https @cloudflare-dns.com 도메인 A`로 443 포트 DoH를 시도한다.
- [ ] 윈도우에서는 `nslookup -type=MX 도메인 1.1.1.1` 또는 PowerShell `Resolve-DnsName`을 쓴다.

DNS 조회는 "되는지 안 되는지"보다 **어느 단계에서 왜 멈췄는지**를 가르는 일이 핵심입니다. `status`, `flags`, `TTL`, `EDE` 네 가지만 익숙해지면 `dig` 출력의 대부분이 읽히고, `nslookup`과 `host`로 빠르게 교차 확인할 수 있습니다. HTTP 응답 자체가 이상할 때는 [curl 사용법: GET·POST·헤더·디버깅](/network/curl-http-request-debug-guide/), SSH 터널 경유 DNS·포트 확인은 [SSH 포트포워딩: 로컬·원격 터널](/network/ssh-port-forwarding-tunnel-guide/) 글을 이어서 보시면 좋습니다.

## 부록: 실습용 로컬 DNS 서버 `dns_lab.py`

이 글의 `lab.example.com` 출력을 그대로 재현하려면 아래 파일을 내려 `127.0.0.1:5353`에서 실행하면 됩니다. 외부 DNS 서버가 아니라 **문서용 도메인 `example.com` 아래에 만든 실습 영역**만 응답하는 권한 서버이고, IP는 모두 문서용 주소(`192.0.2.0/24`, `2001:db8::/32`)입니다. `dnslib` 패키지를 사용합니다.

```bash
python3 -m pip install dnslib
python3 dns_lab.py
```

다른 터미널에서 확인합니다.

```bash
dig @127.0.0.1 -p 5353 lab.example.com +short
```

```text
192.0.2.10
```

```python
#!/usr/bin/env python3
"""문서용 도메인(lab.example.com)을 응답하는 실습용 권한 있는 DNS 서버.

실행:
    python3 -m pip install dnslib
    python3 dns_lab.py            # 127.0.0.1:5353 UDP+TCP

DNS 서버 주소는 RFC 5737/3849 문서용 주소(192.0.2.0/24, 2001:db8::/32)만 쓴다.
"""
import threading

from dnslib import RR, QTYPE, A, AAAA, CNAME, MX, NS, TXT, SOA, PTR, CAA, SRV
from dnslib.server import BaseResolver, DNSServer

ZONE = "lab.example.com."
REV = "2.0.192.in-addr.arpa."
SOA_DATA = SOA("ns1.lab.example.com.", "hostmaster.lab.example.com.",
               (2026122701, 3600, 600, 86400, 300))
SOA_RR = RR(ZONE, QTYPE.SOA, rdata=SOA_DATA, ttl=900)

# (이름, 타입, TTL, 값)
RECORDS = [
    ("lab.example.com.", "SOA", 900, SOA_DATA),
    ("lab.example.com.", "NS", 3600, NS("ns1.lab.example.com.")),
    ("lab.example.com.", "NS", 3600, NS("ns2.lab.example.com.")),
    ("lab.example.com.", "A", 300, A("192.0.2.10")),
    ("lab.example.com.", "AAAA", 300, AAAA("2001:db8::10")),
    ("lab.example.com.", "MX", 600, MX("mail.lab.example.com.", 10)),
    ("lab.example.com.", "MX", 600, MX("mail2.lab.example.com.", 20)),
    ("lab.example.com.", "TXT", 300, TXT("v=spf1 include:_spf.example.com ~all")),
    ("lab.example.com.", "CAA", 300, CAA(0, "issue", "letsencrypt.org")),
    ("www.lab.example.com.", "CNAME", 600, CNAME("lab.example.com.")),
    ("ns1.lab.example.com.", "A", 300, A("192.0.2.11")),
    ("ns2.lab.example.com.", "A", 300, A("192.0.2.12")),
    ("mail.lab.example.com.", "A", 300, A("192.0.2.20")),
    ("mail2.lab.example.com.", "A", 300, A("192.0.2.21")),
    ("api.lab.example.com.", "A", 300, A("192.0.2.30")),
    ("onlya.lab.example.com.", "A", 300, A("192.0.2.40")),
    ("_https._tcp.lab.example.com.", "SRV", 300,
     SRV(10, 5, 443, "www.lab.example.com.")),
    ("*.wild.lab.example.com.", "A", 300, A("192.0.2.99")),
    ("2.0.192.in-addr.arpa.", "SOA", 900, SOA_DATA),
    ("2.0.192.in-addr.arpa.", "NS", 3600, NS("ns1.lab.example.com.")),
    ("10.2.0.192.in-addr.arpa.", "PTR", 300, PTR("lab.example.com.")),
    ("20.2.0.192.in-addr.arpa.", "PTR", 300, PTR("mail.lab.example.com.")),
]
INDEX = {}
for name, rtype, ttl, rdata in RECORDS:
    INDEX.setdefault(name, []).append((rtype, ttl, rdata))
NAMES = set(INDEX) | {ZONE, REV}


def in_zone(qname):
    return (qname == ZONE or qname.endswith("." + ZONE) or
            qname == REV or qname.endswith("." + REV))


def lookup(qname, qtype):
    """(rcode, answer 목록, authority 목록)을 돌려준다."""
    qname = qname.lower()
    if not in_zone(qname):
        return 5, [], []  # REFUSED: 이 서버가 권한을 가진 영역이 아니다
    if qname not in NAMES and qname.endswith(".wild.lab.example.com."):
        if qtype == "A":
            return 0, [("*.wild.lab.example.com.", "A", 300, A("192.0.2.99"))], []
        return 0, [], [SOA_RR]
    if qname not in NAMES:
        return 3, [], [SOA_RR]  # NXDOMAIN
    rows = INDEX.get(qname, [])
    answers = [(qname, rtype, ttl, rdata) for rtype, ttl, rdata in rows
               if rtype == qtype]
    if not answers and qtype != "CNAME":
        cname = [row for row in rows if row[0] == "CNAME"]
        if cname:  # CNAME이면 대상 이름까지 한 번 따라간다
            target = str(cname[0][2].label)
            answers.append((qname, "CNAME", cname[0][1], cname[0][2]))
            answers += [(target, rtype, ttl, rdata) for rtype, ttl, rdata in
                        INDEX.get(target.lower(), []) if rtype == qtype]
    if answers:
        return 0, answers, []
    return 0, [], [SOA_RR]  # NODATA


class LabResolver(BaseResolver):
    def resolve(self, request, handler):
        qname = str(request.q.qname).lower()
        qtype = QTYPE[request.q.qtype]
        rcode, answers, authority = lookup(qname, qtype)
        reply = request.reply()
        reply.header.aa = 1
        reply.header.ra = 0
        reply.header.ad = 0
        reply.header.rcode = rcode
        for name, rtype, ttl, rdata in answers:
            if name.startswith("*."):  # 와일드카드는 질의한 이름으로 응답한다
                name = qname
            reply.add_answer(RR(name, rtype=getattr(QTYPE, rtype), rdata=rdata, ttl=ttl))
        for rr in authority:
            reply.add_auth(RR(rr.rname, rr.rtype, rdata=rr.rdata, ttl=rr.ttl))
        return reply


if __name__ == "__main__":
    resolver = LabResolver()
    servers = [
        DNSServer(resolver, address="127.0.0.1", port=5353, tcp=False),
        DNSServer(resolver, address="127.0.0.1", port=5353, tcp=True),
    ]
    for s in servers:
        threading.Thread(target=s.start, daemon=True).start()
    print("lab DNS server on 127.0.0.1:5353 (UDP/TCP). Ctrl+C to stop.", flush=True)
    try:
        threading.Event().wait()
    except KeyboardInterrupt:
        for s in servers:
            s.stop()
```

## 참고

- BIND 9.20 `dig` 매뉴얼 페이지(`man dig`), BIND 9.18 릴리스 노트(`+tls`·`+https` 추가): <https://downloads.isc.org/isc/bind9/9.18.0/doc/arm/html/notes.html>
- Microsoft Learn, `nslookup`: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup>
- Microsoft Learn, `Resolve-DnsName`: <https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname>
- RFC 1035 (DNS 기본): <https://www.rfc-editor.org/rfc/rfc1035.html>
- RFC 2782 (SRV): <https://www.rfc-editor.org/rfc/rfc2782.html>
- RFC 7505 (Null MX): <https://www.rfc-editor.org/rfc/rfc7505.html>
- RFC 8482 (ANY 최소 응답): <https://www.rfc-editor.org/rfc/rfc8482.html>
- RFC 8659 (CAA): <https://www.rfc-editor.org/rfc/rfc8659.html>
- RFC 8914 (Extended DNS Errors): <https://www.rfc-editor.org/rfc/rfc8914.html>

