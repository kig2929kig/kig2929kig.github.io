---
layout: single
title: "[컴퓨터 해결백과 #04] DNS 서버가 응답하지 않습니다: 인터넷 갑자기 안 될 때 CMD 3줄 복구법"
classes: wide
toc: true
categories: ["CS & 자료구조"]
tags: [컴퓨터 문제해결, 네트워크]
redirect_from:
  - "/network/pc-guide-04-dns-server-not-responding/"
excerpt: "인터넷은 살아 있는데 'DNS 서버가 응답하지 않습니다'나 'DNS_PROBE_FINISHED_NO_INTERNET'이 뜬다면 이름 풀이만 죽은 상태입니다. CMD 세 줄과 DNS 서버 교체로 5분 안에 복구하는 방법, 그리고 진짜 원인을 구분하는 ping·nslookup 진단법을 정리했습니다."
---

> 📚 **컴퓨터 해결백과 시리즈 #04** · 이전 글: [C드라이브 용량 부족 한 번에 정리하기](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-03-c-drive-space-cleanup/) · 다음 글: [블루스크린(BSOD) 원인 코드 찾는 법](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-05-bluescreen-bsod-code/)

크롬을 켜면 **`DNS_PROBE_FINISHED_NO_INTERNET`**, 엣지에서는 **"서버 IP 주소를 찾을 수 없습니다"**, 윈도우 네트워크 문제 해결사는 **"DNS 서버가 응답하지 않습니다"** 라고 합니다. 그런데 카카오톡은 되고, 게임도 되고, 심지어 어떤 사이트는 열립니다.

이건 인터넷이 끊긴 것이 아니라 **도메인 이름을 IP 주소로 바꿔주는 전화번호부(DNS)가 죽은** 상태입니다. 그래서 이미 IP를 알고 있는 앱(카톡·게임 서버)은 되고, 새 주소를 물어봐야 하는 브라우저만 실패합니다.

이 글은 **원인을 구분하는 진단 2분 + 복구 3분**으로 구성했습니다. 먼저 아래 세 줄부터.

---

## ⚡ 1. 일단 이 세 줄 (관리자 명령 프롬프트)

`Win + X` → **터미널(관리자)** 또는 **Windows PowerShell(관리자)**. 명령 프롬프트(cmd)로 하려면 `Win + R` → `cmd` → `Ctrl + Shift + Enter`.

```bat
ipconfig /flushdns
netsh winsock reset
netsh int ip reset
```

그리고 **재부팅**합니다. 이 세 줄이 하는 일은 각각 다릅니다.

| 명령 | 하는 일 | 재부팅 필요 |
|---|---|---|
| `ipconfig /flushdns` | DNS 캐시(잘못된 주소 기억) 삭제 | 아니요 |
| `netsh winsock reset` | 소켓 계층 초기화(VPN·백신 필터 꼬임 해소) | **예** |
| `netsh int ip reset` | TCP/IP 스택과 인터페이스 설정 초기화 | **예** |

> ⚠️ `netsh int ip reset`은 **수동으로 넣은 IP·DNS 설정을 지웁니다.** 회사·학교 PC라면 실행 전에 `ipconfig /all` 결과를 메모장에 복사해 두세요. 보안 정책상 금지된 곳도 많으니 IT 부서에 먼저 확인하는 편이 안전합니다.

**가벼운 버전** — 관리자 권한이 없거나 회사 PC라면 이 세 줄만으로도 대부분 해결됩니다.

```bat
ipconfig /release
ipconfig /renew
ipconfig /flushdns
```

---

## 🧠 2. DNS가 뭔지 30초만

`www.naver.com`은 사람이 읽기 좋은 이름이고, 실제 통신은 `223.130.200.104` 같은 IP로 합니다. DNS는 이 둘을 이어주는 **전화번호부**입니다.

그래서 DNS가 죽으면:

- 주소를 **이미 아는** 연결(카톡, 게임 런처, 이미 열려 있던 스트리밍)은 계속 동작합니다.
- **새로** 이름을 물어봐야 하는 브라우저·앱은 실패합니다.
- `ping 8.8.8.8`은 되는데 `ping google.com`만 안 됩니다.

이 마지막 문장이 **DNS 문제인지 아닌지를 가르는 결정적 신호**입니다.

---

## 🔍 3. 2분 진단: DNS만 죽었는지 확인

```bat
ping 8.8.8.8
ping google.com
nslookup google.com
nslookup google.com 1.1.1.1
```

| 결과 | 의미 | 조치 |
|---|---|---|
| `8.8.8.8` 성공, `google.com` 실패 | **DNS만 문제** (가장 흔함) | 4~6단계 |
| 둘 다 실패 | 회선·공유기 문제 | [#01편](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-01-wifi-connected-no-internet/) 6단계 |
| `nslookup`은 실패, `nslookup ... 1.1.1.1`은 성공 | **설정된 DNS 서버가 죽음** | 4단계에서 DNS 교체 |
| 둘 다 성공인데 브라우저만 실패 | 브라우저 캐시·DoH | 7단계 |

`nslookup`은 DNS 서버에 직접 질의하는 도구라, 서버를 지정해 성공하면 **PC 설정의 DNS 주소만 바꾸면 끝**이라는 뜻입니다.

PowerShell을 쓴다면 더 자세히 볼 수 있습니다.

```powershell
# 현재 DNS 서버 설정
Get-DnsClientServerAddress -AddressFamily IPv4 |
  Select-Object InterfaceAlias, ServerAddresses

# DNS 캐시 확인 (최근 조회 기록)
Get-DnsClientCache | Select-Object -First 20 Entry, RecordName, Data

# 서버 지정 질의
Resolve-DnsName www.naver.com -Server 1.1.1.1
Resolve-DnsName www.naver.com -Server 168.126.63.1
```

두 서버 중 하나만 성공하면 **현재 쓰는 DNS 서버가 불량**입니다.

---

## 🎯 4. 처방 1: DNS 서버 교체 (가장 효과적)

인터넷 회선은 멀쩡한데 통신사 DNS나 공유기 DNS가 응답하지 않는 경우입니다. **DNS 서버를 신뢰할 수 있는 공용 DNS로 바꾸면 즉시 해결**됩니다.

### GUI로 바꾸기

**설정 → 네트워크 및 인터넷 → Wi-Fi(또는 이더넷) → 하드웨어 속성 → DNS 서버 할당 [편집] → 수동 → IPv4 켜기**

- 기본 DNS: `1.1.1.1`
- 보조 DNS: `8.8.8.8`
- **DNS over HTTPS: 끄기** (일단 끄고 테스트, 아래 7단계 참고)

### 명령으로 바꾸기

어댑터 이름을 먼저 확인합니다.

```bat
netsh interface show interface
:: 또는
netsh wlan show interfaces
```

보통 이름은 `Wi-Fi` 또는 `이더넷`입니다. 그 이름으로:

```bat
:: 관리자 명령 프롬프트
netsh interface ip set dns "Wi-Fi" static 1.1.1.1
netsh interface ip add dns "Wi-Fi" 8.8.8.8 index=2
ipconfig /flushdns
```

되돌리기: `netsh interface ip set dns "Wi-Fi" dhcp`

### 어떤 DNS를 쓸까

| DNS | 주소 | 특징 |
|---|---|---|
| Cloudflare | `1.1.1.1` / `1.0.0.1` | 빠르고 개인정보 정책이 깔끔. 해외 CDN 최적 |
| Google | `8.8.8.8` / `8.8.4.4` | 가장 무난, 장애가 드묾 |
| Quad9 | `9.9.9.9` / `149.112.112.112` | 악성 도메인 차단 |
| KT | `168.126.63.1` / `168.126.63.2` | 국내 사이트 응답이 빠름 |
| SK브로드밴드 | `210.220.163.82` / `219.250.36.130` | SK 사용자 |
| LG유플러스 | `164.124.101.2` / `203.248.252.2` | LG 사용자 |

> 💡 국내 쇼핑·금융·정부 사이트 위주라면 통신사 DNS가 체감상 더 빠른 경우도 있습니다. 하지만 **"복구"가 목적**이라면 `1.1.1.1`이 가장 확실합니다. 나중에 속도가 아쉬우면 통신사 DNS로 되돌리세요.

---

## 🧩 5. 처방 2: 그래도 안 되면 — 여섯 가지 원인

DNS를 바꿨는데도 실패한다면, DNS 주소 문제가 아닙니다. 아래를 순서대로 확인하세요.

### (1) VPN·보안 프로그램의 가상 어댑터

VPN을 쓰다 끄면 가상 어댑터에 DNS가 남아 트래픽을 잡는 경우가 있습니다.

- **설정 → 네트워크 및 인터넷 → 어댑터 옵션**에서 `TAP`, `WireGuard`, `OpenVPN`, `WAN Miniport`가 아닌 이름(VPN 이름)의 어댑터를 **사용 안 함**으로.
- VPN 프로그램을 **완전히 제거**하고 재부팅해 테스트.
- 프록시가 남았는지도 확인합니다.

```bat
netsh winhttp show proxy
```

`직접 액세스(프록시 서버 없음)`이 아니면 **설정 → 네트워크 및 인터넷 → 프록시**에서 자동 설정을 켜고 수동 프록시를 끕니다.

### (2) hosts 파일

광고 차단기·크랙 프로그램이 `hosts` 파일을 수정해 두면 특정 도메인이 엉뚱한 주소로 갑니다.

`C:\Windows\System32\drivers\etc\hosts`를 **관리자 권한 메모장**으로 열어 봅니다. 정상이라면 `127.0.0.1 localhost` 외에는 거의 없어야 합니다. 수상한 줄이 있으면 앞에 `#`을 붙여 주석 처리하거나, **수정 전에 `hosts.bak`으로 복사**해 두세요.

### (3) DNS Client 서비스

```bat
sc query dnscache
net stop dnscache
net start dnscache
```

`dnscache`가 `STOPPED`이면 DNS 캐시 서비스가 죽은 것입니다. 시작 유형이 **자동**인지도 확인합니다(`services.msc` → `DNS Client`).

### (4) IPv6 DNS가 우선순위를 잡는 경우

IPv6가 켜져 있는데 IPv6 DNS만 불량이면, 윈도우는 IPv6를 먼저 시도하다 실패하고 지연됩니다. 어댑터 속성에서 **인터넷 프로토콜 버전 6(TCP/IPv6)** 을 잠시 끄고 테스트해 보세요.

> ⚠️ IPv6를 영구히 끄는 것은 권장하지 않습니다. 테스트 후 문제가 없으면 다시 켜 두세요.

### (5) 캡티브 포털 (호텔·카페·공항)

와이파이는 잡혔는데 로그인 페이지가 안 뜨는 경우입니다. 브라우저 주소창에 `http://neverssl.com` 또는 `http://captive.apple.com`을 입력해 **HTTP 페이지**를 열어 보세요. 로그인 화면으로 리디렉션되면 인증만 하면 됩니다.

### (6) 공유기의 DNS 리바인드 보호 / 자녀 보호

공유기 관리자 페이지에서 **DNS 리바인드 보호**, **스마트 DNS**, **자녀 보호(패밀리 세이프)** 가 켜져 있으면 특정 도메인이 차단됩니다. 이 기능이 켜진 공유기에서 `nslookup`은 되는데 브라우저만 안 되는 패턴이 나옵니다.

---

## 🌐 6. 처방 3: 공유기에서 DNS 바꾸기 (집 전체가 문제일 때)

PC마다 DNS를 바꾸는 대신 공유기에서 한 번에 바꾸면 모든 기기가 혜택을 봅니다.

1. 브라우저에서 `192.168.0.1` 또는 `192.168.1.1` 접속
2. **인터넷 설정 / WAN** 또는 **DHCP 서버** 메뉴
3. **DNS 서버** 항목을 `1.1.1.1`, `8.8.8.8`로
4. 저장 후 공유기 재부팅

> ⚠️ 공유기 관리자 비밀번호를 모른다면 초기화하지 마세요. 인터넷 회선 인증 정보(PPPoE ID/PW)가 함께 지워져 인터넷이 완전히 끊길 수 있습니다.

---

## 🔐 7. 브라우저의 보안 DNS(DoH)가 원인일 때

크롬·엣지·파이어폭스는 자체적으로 DNS over HTTPS를 켤 수 있습니다. 이 기능이 켜져 있으면 **윈도우 DNS 설정을 바꿔도 브라우저는 자기 DNS를 씁니다.**

| 브라우저 | 확인 경로 | 조치 |
|---|---|---|
| 크롬 | `chrome://settings/security` → "보안 DNS 사용" | 끄고 비교 |
| 엣지 | `edge://settings/privacy` → "보안 DNS 사용" | 끄고 비교 |
| 파이어폭스 | 설정 → 개인 정보 및 보안 → DNS over HTTPS | 끄기 |
| 윈도우 11 | 설정 → 네트워크 → DNS → **DNS over HTTPS** | 자동/끔 |

크롬은 DNS 캐시도 따로 들고 있습니다. `chrome://net-internals/#dns` → **Clear host cache**.

---

## 📋 증상 → 원인 → 해결 한눈에

| 증상 | 원인 | 해결 |
|---|---|---|
| `DNS_PROBE_FINISHED_NO_INTERNET` | DNS 캐시 오염, 서버 불량 | 1단계 3줄 + 4단계 |
| "서버 IP 주소를 찾을 수 없습니다" | 같은 원인 | 1단계, 4단계 |
| IP로는 접속되고 이름으로만 실패 | DNS | 4단계 |
| 특정 사이트만 안 열림 | hosts, 공유기 차단, DoH | 5단계 (2)(6), 7단계 |
| VPN 끈 뒤로 계속 실패 | 가상 어댑터·프록시 | 5단계 (1) |
| 호텔·카페 와이파이만 실패 | 캡티브 포털 | 5단계 (5) |
| 재부팅하면 잠깐 되다 실패 | DNS Client 서비스, DHCP | 5단계 (3), [#01편](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-01-wifi-connected-no-internet/) |
| `nslookup`은 되는데 브라우저만 | DoH, 확장 프로그램 | 7단계 |

---

## ❓ 자주 묻는 질문

**Q. DNS를 바꾸면 인터넷이 빨라지나요?**
체감 차이는 크지 않습니다. DNS는 "이름 → IP" 한 번의 조회이고, 페이지 로딩 시간의 대부분은 실제 데이터 전송입니다. 다만 통신사 DNS가 느리거나 불량이면 체감이 확 납니다. **속도보다 안정성**을 위한 설정이라고 생각하세요.

**Q. `1.1.1.1`로 바꿨는데 오히려 특정 사이트가 안 열립니다.**
국내 일부 사이트(특히 금융·공공)는 통신사 DNS에서만 정상 응답하는 경우가 드물게 있습니다. 이때는 통신사 DNS를 기본으로, `1.1.1.1`을 보조로 두거나 반대로 설정하세요.

**Q. `ipconfig /flushdns`를 아무리 해도 안 됩니다.**
캐시가 원인이 아닙니다. `nslookup google.com 1.1.1.1`이 성공하는지 확인하세요. 성공하면 PC의 DNS 설정이 적용되지 않은 것이므로, 어댑터에 DNS가 **두 개 이상 중복**으로 들어가 있는지 `Get-DnsClientServerAddress`로 확인합니다.

**Q. 회사 PC인데 DNS를 바꿔도 되나요?**
대개 안 됩니다. 사내 DNS가 내부 시스템·인트라넷 주소를 해석하므로, 외부 DNS로 바꾸면 사내 사이트가 안 열립니다. 회사에서 DNS 오류가 나면 **IT 부서에 문의**하는 것이 유일한 정답입니다.

**Q. `netsh winsock reset` 후에 백신이 경고를 띄웁니다.**
정상입니다. 네트워크 필터(LSP)가 초기화되어 백신이 재등록을 요청하는 것입니다. 백신을 재시작하거나 재부팅하면 사라집니다.

---

## ✅ 정리

1. DNS 문제인지 확인: `ping 8.8.8.8`은 되고 `ping google.com`은 실패 → **DNS**.
2. **세 줄**: `ipconfig /flushdns` → `netsh winsock reset` → `netsh int ip reset` → 재부팅.
3. 안 되면 **DNS 교체**: `1.1.1.1` / `8.8.8.8`.
4. `nslookup google.com 1.1.1.1`로 **서버 자체가 죽었는지** 판별.
5. VPN·프록시·hosts·IPv6·캡티브 포털 순으로 확인.
6. 브라우저는 **DoH**를 끄고 비교.

DNS 오류는 "인터넷이 안 된다"는 공포를 주지만, 실제로는 가장 빨리 고칠 수 있는 고장입니다. 세 줄이면 대부분 끝납니다.

---

## 📚 시리즈 이어서 보기

- ◀ 이전 글: [C드라이브 용량 부족 한 번에 정리하기](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-03-c-drive-space-cleanup/)
- ▶ 다음 글: [블루스크린(BSOD) 떴을 때 당황하지 않고 원인 코드 찾는 법](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-05-bluescreen-bsod-code/)
- 🗂 전체 시리즈: #01부터 #10까지 순서대로 이어집니다.

오늘도 막힘없는 인터넷 되세요! 🌐
