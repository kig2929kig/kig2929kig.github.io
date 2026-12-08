---
layout: single
title: "[컴퓨터 해결백과 #08] '포트가 이미 사용 중입니다' — 점유 프로세스 찾아 종료하기"
classes: wide
toc: true
categories: ["CS & 자료구조"]
tags: [컴퓨터 문제해결, 개발 환경]
redirect_from:
  - "/network/pc-guide-08-port-already-in-use/"
excerpt: "EADDRINUSE, 10048, 'Port 8080 was already in use'는 모두 같은 뜻입니다. netstat과 Get-NetTCPConnection으로 점유 프로세스를 찾아 안전하게 종료하는 법, PID 4·Hyper-V 예약 포트처럼 함부로 죽일 수 없는 경우의 해결법까지 정리했습니다."
---

> 📚 **컴퓨터 해결백과 시리즈 #08** · 이전 글: [한글(UTF-8) 파일·웹페이지 글자 깨짐 원인 3가지](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-07-utf8-encoding-garbled/) · 다음 글: [크롬·엣지가 느려지고 광고창이 뜰 때](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-09-browser-slow-ads-cache-dns/)

```
Error: listen EADDRINUSE: address already in use :::3000
OSError: [Errno 98] Address already in use
java.net.BindException: Address already in use: bind
```

개발자라면 하루에 한 번은 만나는 오류입니다. 서버를 다시 켰는데 **"포트가 이미 사용 중"** 이라고 합니다. 방금 전에 껐는데도요.

이유는 간단합니다. **이전 프로세스가 완전히 죽지 않았거나**, **다른 프로그램이 그 포트를 이미 쓰고 있기** 때문입니다. 문제는 "누가" 쓰고 있는지 모르면 아무것도 못 한다는 점입니다. 이 글은 **찾고 → 확인하고 → 안전하게 정리하는** 3단계를 다룹니다.

---

## 🧭 1. "포트가 이미 사용 중"의 네 가지 경우

| 경우 | 설명 | 난이도 |
|---|---|---|
| **A. 이전 프로세스가 살아 있음** | 서버를 껐다고 생각했지만 좀비로 남음 | 쉬움 |
| **B. 다른 프로그램이 점유** | IIS, VMware, 다른 개발 서버, 게임 | 보통 |
| **C. 예약된 포트 대역** | Hyper-V·WSL·Docker가 포트를 선점 | 어려움 |
| **D. `TIME_WAIT` 잔여** | 연결이 닫혔지만 커널이 잠시 붙잡음 | 기다리면 됨 |

대부분은 A입니다. 먼저 확인하세요.

---

## 🔍 2. 1단계: 누가 쓰는지 찾기 (윈도우)

### (1) `netstat` — 기본 중의 기본

```bat
netstat -ano | findstr :8080
```

출력 예시:

```
  TCP    0.0.0.0:8080           0.0.0.0:0              LISTENING       12345
  TCP    [::]:8080              [::]:0                 LISTENING       12345
```

맨 오른쪽 숫자 **`12345`가 PID**(프로세스 ID)입니다. `LISTENING` 상태인 줄만 보세요. `TIME_WAIT`나 `ESTABLISHED`는 점유가 아닙니다.

### (2) PID로 프로세스 이름 확인

```bat
tasklist /FI "PID eq 12345"
```

```
이미지 이름      PID 세션 이름   세션#  메모리 사용
node.exe        12345 Console     1     58,432 K
```

여기서 `node.exe`가 나오면 **아까 끄지 못한 Node 서버**입니다.

### (3) PowerShell — 더 정확하고 편함

```powershell
# 포트를 LISTEN 중인 프로세스
Get-NetTCPConnection -LocalPort 8080 -State Listen |
  Select-Object LocalAddress, LocalPort, State, OwningProcess

# PID로 프로세스 상세 (실행 경로·명령줄까지)
Get-CimInstance Win32_Process -Filter "ProcessId=12345" |
  Select-Object ProcessId, Name, ExecutablePath, CommandLine
```

`CommandLine`이 결정적입니다. 같은 `java.exe`라도 **어떤 프로젝트를 띄운 것인지** 알려줍니다. 엉뚱한 서비스를 죽이는 사고를 막아줍니다.

한 줄로 한 번에 보려면:

```powershell
Get-NetTCPConnection -State Listen |
  Where-Object LocalPort -in 80,443,3000,3306,5432,8080 |
  ForEach-Object {
    $p = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    [PSCustomObject]@{
      Port = $_.LocalPort
      PID  = $_.OwningProcess
      Name = $p.ProcessName
      Path = $p.Path
    }
  } | Sort-Object Port
```

### (4) 리눅스·macOS·WSL

```bash
ss -ltnp | grep :8080
lsof -i :8080
```

`ss`가 없으면 `netstat -tulpn`을 씁니다.

---

## 🛠️ 3. 2단계: 종료하기 (안전한 순서)

### (1) 정상 종료 먼저

```powershell
# 정상 종료 요청 (SIGTERM과 유사)
Stop-Process -Id 12345
```

```bat
:: 윈도우
taskkill /PID 12345
```

대부분 이걸로 끝납니다. 서버가 종료 신호를 처리하며 포트를 반납합니다.

### (2) 그래도 안 되면 강제 종료

```powershell
Stop-Process -Id 12345 -Force
```

```bat
taskkill /PID 12345 /F /T
```

`/F`는 강제, `/T`는 **자식 프로세스까지** 종료합니다. Node·Java는 워커 프로세스를 따로 띄우므로 `/T`가 필요할 때가 많습니다.

### (3) 이름으로 한 번에 (여러 개일 때)

```bat
taskkill /IM node.exe /F
```

> ⚠️ **이 명령은 실행 중인 모든 Node 프로세스를 죽입니다.** 다른 프로젝트의 서버가 함께 죽습니다. `netstat`으로 PID를 먼저 확인하는 습관을 들이세요.

### (4) 서비스라면 서비스로 중지

프로세스가 **윈도우 서비스**로 등록돼 있으면 `taskkill`로 죽여도 자동으로 다시 살아납니다.

```powershell
Get-CimInstance Win32_Service -Filter "ProcessId=12345" |
  Select-Object Name, DisplayName, StartMode

Stop-Service -Name "서비스이름"
Set-Service -Name "서비스이름" -StartupType Manual   # 자동 시작 해제
```

예: IIS(`W3SVC`), Apache(`Apache2.4`), Tomcat 서비스, MySQL(`MySQL80`).

---

## 🚫 4. 함부로 죽이면 안 되는 경우: PID 4

`netstat` 결과의 PID가 **`4`** 라면 주의하세요. PID 4는 **`System`** 프로세스이며, 윈도우 커널입니다.

```
  TCP    0.0.0.0:80    0.0.0.0:0    LISTENING    4
```

이때 포트를 잡고 있는 것은 커널이 아니라 **HTTP.sys 드라이버**이고, 그 뒤에 IIS·SQL Server Reporting Services·WinRM·일부 원격 관리 도구가 있습니다.

```bat
:: 어떤 서비스가 HTTP.sys를 쓰는지 확인
netsh http show servicestate

:: URL 예약 목록
netsh http show urlacl
```

**해결**

1. IIS 관리자(`inetmgr`)에서 해당 사이트 중지
2. `Get-Service W3SVC, WAS` 상태 확인 후 중지
3. 위 명령으로 범인 서비스를 찾아 중지

> ⚠️ **`net stop http`는 절대 습관적으로 쓰지 마세요.** HTTP.sys를 통째로 내리면 IIS·WinRM·일부 백신 웹 보호가 함께 멈추고, 재부팅 전까지 복구가 안 될 수 있습니다. `System`(PID 4)을 `taskkill`로 죽이는 것도 불가능하며, 시도하면 시스템이 불안정해집니다.

---

## 🧱 5. Hyper-V·WSL·Docker가 포트를 선점한 경우 (가장 당황스러운 경우)

`netstat`에 아무것도 안 나오는데 **"이미 사용 중"** 이라고 하는 경우가 있습니다. 이것이 C입니다.

### (1) 예약 포트 대역 확인

```bat
netsh int ipv4 show excludedportrange protocol=tcp
```

```
프로토콜 tcp 관리 포트 제외 범위
시작 포트    끝 포트
---------  --------
      1024       1123
      1240       1339
      5357       5357
      ...
```

여기에 **내가 쓰려는 포트(예: 8080)** 가 포함돼 있으면, 어떤 프로그램도 아닌 **윈도우가 예약**한 것입니다. Hyper-V, WSL2, Docker Desktop이 동적 포트를 예약하면서 생깁니다.

### (2) 해결 1: 예약을 잠깐 풀고 고정

```bat
:: 관리자 명령 프롬프트
net stop winnat
:: 내 포트를 명시적으로 예약해서 Hyper-V가 가져가지 않게
netsh int ipv4 add excludedportrange protocol=tcp startport=8080 numberofports=1
net start winnat
```

`winnat`(Windows NAT 드라이버)을 멈추면 예약이 풀리고, 내 포트를 먼저 잡아둔 뒤 다시 시작합니다. **Docker·WSL을 쓴다면 `net stop winnat` 직후 컨테이너 네트워크가 잠깐 끊깁니다.**

### (3) 해결 2: 동적 포트 범위를 옮기기

```bat
netsh int ipv4 show dynamicport tcp
:: 기본은 49152부터 16384개

netsh int ipv4 set dynamicport tcp start=50000 num=10000
```

동적 범위를 높은 쪽으로 밀면 8080 같은 낮은 포트가 예약에서 빠집니다.

### (4) 해결 3: 그냥 다른 포트를 쓴다

가장 현실적입니다. Spring이면 `server.port=8081`, Node면 `PORT=3001`, Django면 `runserver 8001`. **예약 대역과 싸우는 것보다 포트를 바꾸는 편이 빠릅니다.**

---

## 🕐 6. `TIME_WAIT` 때문에 안 되는 것처럼 보일 때

서버를 끈 직후 다시 켜면 아래처럼 보일 수 있습니다.

```
  TCP    127.0.0.1:8080    127.0.0.1:54321    TIME_WAIT    0
```

`TIME_WAIT`는 **정상적인 종료 절차**입니다. 커널이 늦게 도착할 패킷을 처리하기 위해 30초~2분(윈도우 기본 120초) 유지합니다. 이 상태에서는 **같은 로컬 포트로 바인딩이 실패**할 수 있습니다.

**해결**

- **30초~2분 기다립니다.** 가장 안전합니다.
- 서버 코드에서 **`SO_REUSEADDR`** 를 켭니다(Python `socketserver`는 기본, Node는 기본, Java `setReuseAddress(true)`).
- 윈도우에서 `TIME_WAIT`를 줄이려면 레지스트리 `TcpTimedWaitDelay`를 조정할 수 있지만 **권장하지 않습니다.** 네트워크 동작에 부작용이 생깁니다.

---

## 📋 7. 자주 막히는 포트와 범인

| 포트 | 흔한 점유자 | 비고 |
|---|---|---|
| **80** | IIS, HTTP.sys(PID 4), Skype(구버전), Apache | PID 4면 4장 |
| **443** | IIS, HTTP.sys, VPN·보안 프로그램 | 위와 동일 |
| **3000** | Node/React/Next.js 개발 서버 | 가장 흔한 A 케이스 |
| **3306** | MySQL, MariaDB | 서비스로 등록됨 |
| **5432** | PostgreSQL | |
| **6379** | Redis (WSL/Docker) | |
| **8080** | Tomcat, Spring Boot, 프록시 | Hyper-V 예약과 겹치기 쉬움 |
| **27017** | MongoDB | |
| **25565** | Minecraft 서버 | |
| **9222** | Chrome 원격 디버깅 | 크롬이 백그라운드로 남음 |
| **5357** | WSD(네트워크 프린터) | 예약 대역에 자주 포함 |

---

## 🧰 8. 앱별 빠른 처방

| 상황 | 명령·설정 |
|---|---|
| **Node** `EADDRINUSE` | `npx kill-port 3000` 또는 `Get-NetTCPConnection -LocalPort 3000 -State Listen` → `Stop-Process` |
| **Spring Boot** | `server.port=8081`로 변경, 또는 이전 JVM 확인 (`jps -l`) |
| **Tomcat** | `shutdown.bat`이 안 먹으면 `taskkill /IM java.exe /F` (다른 Java 주의) |
| **Django** | `python manage.py runserver 8001` |
| **Docker** | `docker ps` → `PORTS` 열 확인, `docker compose down` |
| **WSL** | `wsl --shutdown` 후 재시작 |
| **IIS** | `iisreset /stop`, `Stop-Service W3SVC` |
| **PostgreSQL** | `Stop-Service postgresql-x64-16` |

`jps`가 없다면 `Get-Process java | Select Id, Path`로 확인합니다.

---

## 🧪 9. 확인: 정말 비었는지 검증

종료 후 반드시 확인하세요.

```bat
netstat -ano | findstr :8080
```

아무것도 안 나오면 비었습니다. `TIME_WAIT`만 남아 있다면 조금 기다리면 사라집니다.

```powershell
# LISTEN 상태만 정확히 보기
Get-NetTCPConnection -LocalPort 8080 -State Listen -ErrorAction SilentlyContinue

# 포트가 열려 있는지 원격에서 확인
Test-NetConnection -ComputerName localhost -Port 8080
```

`Test-NetConnection`의 `TcpTestSucceeded`가 `True`면 누군가 아직 잡고 있습니다.

---

## ⚠️ 10. 안전 수칙

| 하지 말 것 | 이유 |
|---|---|
| PID 4(`System`) 강제 종료 | 커널 프로세스, 시스템 불안정 |
| `taskkill /IM node.exe /F` 습관적 사용 | 다른 프로젝트 서버까지 종료 |
| `net stop http` 남용 | IIS·WinRM·백신 웹 보호 중단 |
| 출처 불명 "포트 정리" 유틸 | 애드웨어 가능성 |
| 운영 서버에서 확인 없이 종료 | 서비스 중단 |

**운영 서버**라면 `taskkill` 전에 반드시 `CommandLine`과 서비스 이름을 확인하고, 가능하면 **서비스 중지 절차**를 따르세요. 프로세스를 강제 종료하면 처리 중이던 트랜잭션이 깨질 수 있습니다.

---

## ❓ 자주 묻는 질문

**Q. `netstat`에 아무것도 안 나오는데 "이미 사용 중"이라고 합니다.**
5장의 **예약 포트 대역**을 확인하세요. `netsh int ipv4 show excludedportrange protocol=tcp`에 해당 포트가 있으면 Hyper-V·WSL·Docker의 예약입니다. 포트를 바꾸거나 예약을 조정해야 합니다.

**Q. PID가 0으로 나옵니다.**
PID 0은 유휴 프로세스이며, `TIME_WAIT` 같은 커널 상태에서 표시됩니다. 실제 점유가 아니므로 기다리면 됩니다.

**Q. 서버를 껐는데 자꾸 다시 살아납니다.**
서비스로 등록돼 있거나(`StartMode: Auto`), `nodemon`·`devtools` 같은 **자동 재시작 도구**가 원인입니다. 서비스라면 `Stop-Service` + `StartupType Manual`, 개발 도구라면 해당 프로세스(부모)를 종료하세요.

**Q. `taskkill`이 "액세스가 거부되었습니다"라고 합니다.**
관리자 권한이 필요합니다. **터미널을 관리자로 실행**하세요. 그래도 안 되면 그 프로세스가 보호된 서비스이므로 `Stop-Service`를 써야 합니다.

**Q. 리눅스 서버에서는 어떻게 하나요?**
`ss -ltnp | grep :8080`으로 PID를 찾고 `kill -15 PID`(정상), 안 되면 `kill -9 PID`(강제)입니다. `lsof -i :8080`도 같은 정보를 줍니다.

---

## ✅ 정리: 3단계면 끝

1. **찾기** — `netstat -ano | findstr :8080` → 마지막 숫자가 PID. PowerShell은 `Get-NetTCPConnection -LocalPort 8080 -State Listen`.
2. **확인** — `Get-CimInstance Win32_Process -Filter "ProcessId=PID"`로 **이름과 실행 경로**를 본다. PID 4면 손대지 않는다.
3. **종료** — `Stop-Process -Id PID`(정상) → `-Force`(강제) → 서비스면 `Stop-Service`.

그리고 아무것도 안 보이는데 오류가 나면 **예약 포트 대역**을 의심하세요. 이 세 가지만 알면 "포트가 이미 사용 중"은 더 이상 시간을 잡아먹지 않습니다.

---

## 📚 시리즈 이어서 보기

- ◀ 이전 글: [한글(UTF-8) 파일·웹페이지 글자 깨짐 원인 3가지](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-07-utf8-encoding-garbled/)
- ▶ 다음 글: [크롬·엣지 브라우저가 느려지고 광고창이 뜰 때](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-09-browser-slow-ads-cache-dns/)
- 🗂 전체 시리즈: #01부터 #10까지 순서대로 이어집니다.

막힘없는 개발 환경 되세요! 🔌
