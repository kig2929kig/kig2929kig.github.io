---
layout: single
title: "[컴퓨터 해결백과 #02] 컴퓨터가 갑자기 느려졌을 때: 작업 관리자 CPU·디스크 100% 원인 7가지"
classes: wide
toc: true
categories: ["CS & 자료구조"]
tags: [컴퓨터 문제해결, 트러블슈팅]
excerpt: "작업 관리자에 CPU 100%·디스크 100%가 찍혀 있다면 원인은 대개 일곱 가지 중 하나입니다. 어떤 프로세스가 범인인지 3분 만에 특정하고, 프로세스별로 안전하게 조치하는 순서와 절대 건드리면 안 되는 시스템 프로세스를 정리했습니다."
---

> 📚 **컴퓨터 해결백과 시리즈 #02** · 이전 글: [와이파이 '연결됨, 인터넷 없음' 5분 체크리스트](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-01-wifi-connected-no-internet/) · 다음 글: [C드라이브 용량 부족 한 번에 정리하기](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-03-c-drive-space-cleanup/)

"어제까지 잘 쓰던 컴퓨터가 오늘 아침부터 부팅만 해도 5분이 걸리고, 마우스 커서가 끊기고, 크롬 탭 하나 여는 데도 팬이 미친 듯이 돕니다."

이때 **작업 관리자(`Ctrl + Shift + Esc`)의 성능 탭**을 열면 대개 CPU나 디스크가 100%에 붙어 있습니다. 문제는 그다음입니다. 범인을 모른 채 "최적화 프로그램"부터 돌리면 증상은 잠깐 좋아졌다가 더 나빠지기 일쑤입니다.

이 글은 **어떤 프로세스가 원인인지 먼저 특정하고, 그 프로세스에 맞는 조치만 하는** 방법을 다룹니다. 원인은 놀랄 만큼 좁습니다. 실제로 100%를 만드는 것은 아래 일곱 가지 중 하나인 경우가 거의 전부입니다.

---

## 🔍 1. 3분 만에 범인 찾기: 도구 세 개

### (1) 작업 관리자 — 1차 스크리닝

`Ctrl + Shift + Esc` → **세부 정보** 탭 → `CPU` 열, `디스크` 열 헤더를 각각 클릭해 내림차순 정렬.

- 숫자는 **누적이 아니라 현재 순간값**입니다. 2~3초 간격으로 두 번 봐서 계속 1위인 프로세스를 범인으로 봅니다.
- **세부 정보** 탭의 이름(`chrome.exe`, `MsMpEng.exe`)이 **프로세스** 탭의 표시 이름("Google Chrome", "Antimalware Service Executable")보다 정확합니다.

### (2) 리소스 모니터 — 디스크 100%의 진짜 원인

`Win + R` → `resmon` → **디스크** 탭.

작업 관리자는 "디스크 사용률 100%"만 보여주지만, 리소스 모니터는 **파일 단위**로 어느 파일을 읽느라고 그런지 보여줍니다. 그리고 결정적인 숫자가 하나 있습니다.

- **응답 시간(ms)**: 20ms 이하 = 정상, **100ms 이상 = 병목**, 1000ms 이상 = 사실상 멈춤
- **총 바이트/초**: 1~5MB/s인데 사용률 100%라면 **느린 저장장치**가 원인입니다(HDD 노후 또는 SSD 수명 저하).

이 조합이 중요합니다. 대역폭은 낮은데 사용률이 100%면 소프트웨어가 아니라 **하드웨어(디스크) 문제**입니다.

### (3) PowerShell — 스냅샷과 시작 프로그램

```powershell
# CPU를 많이 쓰는 상위 10개 프로세스
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 Name, Id, CPU, WS

# 시작 프로그램 목록 (레지스트리 + 시작 폴더 전부)
Get-CimInstance Win32_StartupCommand | Select-Object Name, Command, Location

# 디스크 상태
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, HealthStatus, OperationalStatus

# 시스템 오류 로그 최근 30건
Get-WinEvent -LogName System -MaxEvents 200 |
  Where-Object { $_.LevelDisplayName -eq "Error" } |
  Select-Object -First 30 TimeCreated, Id, ProviderName, Message
```

`Get-PhysicalDisk`의 `MediaType`이 `HDD`이고 `HealthStatus`가 `Warning`이면 그 자체가 답입니다. `SSD`인데 `Warning`이면 수명(마모) 경고입니다.

---

## 🧭 2. 증상으로 원인 좁히기

| 증상 | 가장 흔한 원인 | 이동 |
|---|---|---|
| 부팅 직후 3~10분만 100%, 이후 잠잠 | Windows Update 설치, 시작 프로그램 | 원인 1, 4 |
| 하루 중 특정 시간(새벽·점심)마다 | 예약 검사·인덱싱·백업 | 원인 2, 3 |
| 디스크만 100%, CPU는 한가함 | HDD 노후, SSD 여유 공간 부족 | 원인 6 |
| 크롬 탭 여러 개에서만 | 브라우저 렌더러·확장 | 원인 5 |
| 팬이 계속 돌고 발열, 유휴에도 CPU 30% 이상 | 악성코드·채굴, 드라이버 | 원인 7, 부록 |
| 파일 복사·압축 풀 때만 | 정상 동작(백신 검사 포함) | 원인 3 |
| `System`, `ntoskrnl.exe`가 1위 | 드라이버·하드웨어 | 부록 |

---

## 1️⃣ 원인 1: Windows Update가 백그라운드에서 설치 중

가장 흔하고, 가장 정상적인 원인입니다. 업데이트 다운로드·압축 해제·설치가 겹치면 CPU와 디스크가 동시에 100%가 됩니다.

**확인** — 프로세스 이름에 `TiWorker.exe`, `MoUsoCoreWorker.exe`, `TrustedInstaller.exe`, `wuauserv`가 보이는지. **설정 → Windows 업데이트**에 "설치 중" 또는 "다운로드 중"이 떠 있는지.

**조치**

1. **끄지 말고 기다립니다.** 설치 중 강제 종료하면 `TrustedInstaller`가 남아 다음 부팅에서 더 오래 돕니다.
2. 급하면 **설정 → Windows 업데이트 → 일시 중지**로 1~5주 미룹니다(이미 설치 중인 항목은 멈추지 않습니다).
3. **활성 시간**을 설정해 두면 재부팅이 업무 시간에 끼어들지 않습니다.
4. 업데이트가 끝났는데도 `TiWorker.exe`가 계속 돈다면 `net stop wuauserv` 후 `SoftwareDistribution` 폴더 정리가 도움이 됩니다([#03편](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-03-c-drive-space-cleanup/) 참고).

> 💡 노트북을 항상 **절전 모드로만** 쓰면 업데이트가 영영 끝나지 않고 매번 재개됩니다. 주 1회는 "종료"로 끄세요.

---

## 2️⃣ 원인 2: Windows Search 인덱싱 (`SearchIndexer.exe`)

인덱서는 파일 내용을 미리 읽어 검색을 빠르게 만듭니다. 대량의 파일을 새로 넣었거나(외장하드 연결, 대용량 다운로드), 인덱스 DB가 깨지면 몇 시간씩 디스크를 붙잡습니다.

**확인** — `SearchIndexer.exe`가 디스크 상위, 리소스 모니터에서 `Windows.edb` 파일 접근이 보임.

**조치 (일시적)**

```powershell
# 관리자 PowerShell
Stop-Service WSearch
Set-Service WSearch -StartupType Disabled
```

**조치 (근본)**

1. **인덱싱 대상 축소** — `인덱싱 옵션`(`control /name Microsoft.IndexingOptions`) → **수정** → 문서·다운로드 등 필요한 폴더만 남깁니다. 외장하드·네트워크 드라이브는 해제하세요.
2. **인덱스 재작성** — 인덱싱 옵션 → **고급** → **다시 작성**. 몇 시간 걸리지만 한 번이면 정리됩니다.
3. **고급 → 파일 형식**에서 `.pdf`, `.zip` 같은 무거운 형식의 "파일 내용 인덱싱"을 끕니다.

> ⚠️ `WSearch`를 영구히 끄면 **시작 메뉴 검색과 Outlook 검색이 느려집니다**. 노트북이라면 특히 체감이 큽니다. 일시 중지 후 재작성으로 해결하는 편이 낫습니다.

---

## 3️⃣ 원인 3: 백신 실시간 검사 (`MsMpEng.exe`, Antimalware Service Executable)

윈도우 기본 백신(Defender)은 파일을 열고 쓸 때마다 검사합니다. 대용량 압축 해제, 게임 설치, 대량 파일 복사 중에는 정상적으로 CPU·디스크를 독점합니다.

**확인** — `MsMpEng.exe`. 정상 프로세스이며 **절대 강제 종료하면 안 됩니다**(종료해도 권한 문제로 다시 살아나고, 보호가 꺼집니다).

**조치**

1. **작업 폴더를 예외로 등록** — Windows 보안 → 바이러스 및 위협 방지 → 설정 관리 → **제외 항목 추가** → 폴더. 게임 설치 폴더, 개발 프로젝트 폴더, VM 이미지 폴더를 넣으면 체감이 큽니다.
2. **검사 일정 조정** — 같은 화면의 **예약 검사**에서 "사용자 컴퓨터가 유휴 상태일 때만" 또는 시각을 야간으로.
3. **CPU 사용률 제한** — `gpedit.msc`(프로 버전) → 컴퓨터 구성 → 관리 템플릿 → Windows 구성 요소 → Microsoft Defender 바이러스 백신 → **예약된 검사의 CPU 사용률 제한**을 20~30%로.
4. 서드파티 백신이 두 개 이상 설치돼 있으면 **하나만 남기세요.** 실시간 감시가 겹치면 파일 하나 열 때 두 번 검사합니다.

---

## 4️⃣ 원인 4: SysMain(Superfetch)과 시작 프로그램

`SysMain`은 자주 쓰는 프로그램을 미리 메모리에 올려 실행을 빠르게 합니다. **HDD에서는 효과가 크지만, SSD에서는 이득이 적고 디스크를 100%로 만들기도 합니다.** 특히 4GB 이하 RAM이나 오래된 노트북에서 그렇습니다.

**조치**

```powershell
# 관리자 PowerShell — SSD 사용자에게 권장
Stop-Service SysMain
Set-Service SysMain -StartupType Disabled
```

되돌리려면 `Set-Service SysMain -StartupType Automatic` 후 `Start-Service SysMain`.

**시작 프로그램 정리** — 작업 관리자 → **시작 앱** 탭 → 상태가 "높음"인 항목 중 불필요한 것(게임 런처, 업데이터, 클라우드 동기화)을 **사용 안 함**으로. 삭제가 아니라 시작만 막으므로 안전합니다.

| 흔한 시작 프로그램 | 판단 |
|---|---|
| `OneDrive`, `Dropbox`, `Google Drive` | 필요하면 유지, 안 쓰면 중지 |
| `Steam`, `Epic`, `Battle.net` | 업데이터만 도는 경우 많음 → 중지 |
| `Adobe Updater`, `Java Update` | 중지 권장 |
| 제조사 유틸(LG Smart Assistant 등) | 중지 가능 |
| 백신·보안 에이전트 | **유지** |

---

## 5️⃣ 원인 5: 브라우저 탭과 확장 프로그램

크롬은 탭마다 프로세스를 띄웁니다. 탭 30개에 광고 차단기·번역기·VPN 확장이 겹치면 CPU 100%는 자연스러운 결과입니다.

**진단**

1. 크롬 주소창에 `chrome://performance` 입력 → **메모리 절약 / 에너지 절약** 모드 활성화.
2. `Shift + Esc`로 **브라우저 내장 작업 관리자**를 열어 탭별 CPU·메모리를 확인합니다. 여기서만 보이는 GPU·네트워크 프로세스도 있습니다.
3. `chrome://extensions`에서 사용하지 않는 확장을 **사용 중지**.

**조치**

- 탭을 **그룹으로 묶고 잠자기**(`chrome://settings/performance`의 메모리 절약).
- 하드웨어 가속 문제라면 `chrome://settings/system` → "그래픽 가속 사용"을 끄고 비교. GPU 드라이버가 오래된 경우 오히려 끄는 편이 빠릅니다.
- 엣지는 `edge://settings/system`에서 같은 항목을 조정합니다.

---

## 6️⃣ 원인 6: 노후 HDD와 SSD 여유 공간 부족 (하드웨어)

리소스 모니터에서 **응답 시간이 수백 ms**인데 총 바이트/초는 낮다면 소프트웨어 최적화로는 해결되지 않습니다.

**HDD 진단**

```powershell
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, HealthStatus, OperationalStatus

# 재할당 섹터·대기 섹터 확인 (SMART)
Get-CimInstance -Namespace root\wmi -ClassName MSStorageDriver_FailurePredictStatus
```

`HealthStatus`가 `Warning`이거나, 소음이 늘고 부팅이 느려졌다면 **디스크 교체 시기**입니다. HDD는 수명이 다하면 배드 섹터 재시도 때문에 디스크 사용률이 100%로 고정됩니다.

```bat
:: 관리자 명령 프롬프트, 재부팅 후 검사 (수 시간 소요)
chkdsk C: /f /r
```

**SSD 여유 공간** — SSD는 **전체 용량의 10~20%를 비워야** 쓰기 성능이 유지됩니다(웨어 레벨링·TRIM 여유 공간). 250GB SSD의 여유가 5GB라면 100% 증상은 정상입니다. [#03편](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-03-c-drive-space-cleanup/)의 정리 방법으로 20% 이상 확보하세요.

**TRIM 확인**

```bat
fsutil behavior query DisableDeleteNotify
```

결과가 `DisableDeleteNotify = 0`이면 TRIM 활성(정상), `1`이면 꺼진 상태입니다.

---

## 7️⃣ 원인 7: 악성코드·채굴 프로그램

유휴 상태에서도 CPU 30~100%, 팬 소음, 발열, 전기요금 증가가 함께 나타나면 채굴 악성코드를 의심해야 합니다. 작업 관리자에서 이름을 위장하는 경우도 많습니다(`svch0st.exe`, `chrome_updater.exe`, `WindowsSecurity.exe` 등).

**확인 포인트**

- 작업 관리자에서 **마우스 우클릭 → 파일 위치 열기**로 실행 파일 경로 확인. `C:\Users\...\AppData\Local\Temp`나 `ProgramData` 아래에 있으면 수상합니다.
- **속성 → 디지털 서명** 탭이 없거나 서명이 이상하면 위험.
- `Get-Process | Where-Object { $_.Path -like "*Temp*" } | Select Name, Path`

**조치**

1. **Windows 보안 → 바이러스 및 위협 방지 → 검사 옵션 → Microsoft Defender 오프라인 검사** (재부팅 후 부팅 전에 검사, 15분 내외).
2. 작업 관리자 → 시작 앱에서 정체불명 항목 중지, `C:\ProgramData`·`AppData\Roaming`의 의심 폴더 확인.
3. 브라우저 확장은 [#09편](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-09-browser-slow-ads-cache-dns/)을 참고해 전수 점검.

> ⚠️ 의심 프로세스는 **삭제 전에 이름과 경로를 메모**해 두세요. 시스템 파일을 지우면 부팅이 안 될 수 있습니다. 확신이 없으면 `sfc /scannow`로 시스템 파일 무결성을 먼저 복구하세요.

---

## 🧱 부록: `System`·`ntoskrnl.exe`·`WMI Provider Host`가 1위일 때

이 세 개는 **윈도우 커널과 드라이버가 대신 일하는 모습**입니다. 프로세스를 죽일 수 없고, 죽여서도 안 됩니다. 원인은 대개 아래입니다.

| 프로세스 | 실제 원인 후보 | 조치 |
|---|---|---|
| `System` (PID 4) | 디스크 드라이버(StorAHCI, Intel RST), 네트워크 드라이버, 백신 필터 | 드라이버 업데이트, 백신 예외 설정 |
| `ntoskrnl.exe` | 드라이버 충돌, 메모리 오류 | `sfc /scannow`, `DISM`, 메모리 진단 |
| `WMI Provider Host` | 다른 프로그램의 WMI 질의 폭주 | 해당 시각에 실행된 앱 확인, 이벤트 로그 |
| `Service Host: ...` 다수 | 정상. 그룹화된 시스템 서비스 | 무시 |

```bat
:: 관리자 명령 프롬프트
sfc /scannow
DISM /Online /Cleanup-Image /RestoreHealth
```

`System`이 디스크를 붙잡고 있으면 장치 관리자에서 **IDE ATA/ATAPI 컨트롤러**의 `Intel RST` 드라이버를 **표준 AHCI 컨트롤러**로 교체해 보는 것이 고전적인 해결책입니다. 단, 부팅 드라이브 설정을 바꾸는 작업이므로 **시스템 복원 지점을 먼저 만드세요**.

---

## 🧪 클린 부팅: 범인이 안 보일 때 마지막 수단

프로세스 이름으로 판별이 안 되면 **서드파티 서비스를 모두 끄고 하나씩 되살립니다**.

1. `msconfig` → **서비스** 탭 → "모든 Microsoft 서비스 숨기기" 체크 → **모두 사용 안 함**
2. **시작 프로그램**은 작업 관리자에서 정리
3. 재부팅 → 증상이 사라졌는지 확인
4. 사라졌다면 서비스를 절반씩 켜며 이분 탐색

테스트가 끝나면 **반드시 "모두 사용"으로 되돌리고 재부팅**하세요. 그대로 두면 백신·업데이트·프린터가 동작하지 않습니다.

---

## ⚠️ 절대 하지 말아야 할 것

| 하지 말 것 | 이유 |
|---|---|
| "PC 최적화", "레지스트리 클리너" 프로그램 설치 | 광고·애드웨어가 함께 설치되는 경우가 많고 실제 이득은 거의 없음 |
| `MsMpEng.exe`, `System`, `csrss.exe`, `winlogon.exe` 강제 종료 | 보호가 꺼지거나 시스템이 즉시 다운됨 |
| `taskkill /F /IM explorer.exe` 남용 | 셸이 죽어 화면이 사라짐(복구는 가능하지만 불필요) |
| 페이지 파일(`pagefile.sys`) 삭제 | 메모리 부족 시 프로그램이 강제 종료됨 |
| 시스템 예약 파티션 삭제 | 부팅 불가 |
| 출처 불명 "무료 램 정리" 유틸 | 캐시를 비워 오히려 느려짐 |

---

## ❓ 자주 묻는 질문

**Q. 부팅하고 10분은 100%인데 그 뒤로는 괜찮습니다. 고장인가요?**
정상입니다. 시작 프로그램과 인덱서, 백신 초기 검사가 겹치는 구간입니다. 10분 이상 지속되거나 30분 넘게 이어지면 4단계(시작 앱 정리)와 2단계(인덱싱)를 점검하세요.

**Q. 디스크 100%인데 작업 관리자에는 아무것도 안 보입니다.**
리소스 모니터(`resmon`)의 디스크 탭을 보세요. 작업 관리자는 일부 시스템 I/O를 합산해 보여주지 못합니다. 리소스 모니터에서는 파일 경로까지 나옵니다.

**Q. SSD인데도 디스크 100%가 뜹니다.**
여유 공간이 10% 미만이거나, `SysMain`·인덱서·백신이 겹친 경우입니다. `Get-PhysicalDisk`로 `HealthStatus`를 확인하고, 여유 공간을 20% 이상 확보한 뒤 4단계를 적용하세요.

**Q. 메모리 사용률도 90%가 넘습니다. 램을 늘려야 하나요?**
작업 관리자 → 성능 → 메모리에서 **"압축 메모리"** 와 **"커밋"** 을 봅니다. 커밋이 물리 메모리의 1.5배를 넘고 디스크 스왑이 계속 발생하면 램 증설이 효과적입니다. 8GB에서 크롬+오피스만 쓴다면 16GB로 늘리는 것만으로 체감이 크게 달라집니다.

**Q. `sfc /scannow`에서 "손상된 파일을 찾았지만 복구할 수 없습니다"가 나옵니다.**
`DISM /Online /Cleanup-Image /RestoreHealth`를 먼저 실행한 뒤 `sfc /scannow`를 다시 돌립니다. 순서가 중요합니다. DISM이 복구 소스를 채워 주면 sfc가 고칠 수 있습니다.

---

## ✅ 정리: 순서대로 하면 대부분 해결됩니다

1. **세부 정보 탭**에서 CPU·디스크 1위 프로세스 이름을 확인한다.
2. **리소스 모니터**로 디스크 응답 시간과 파일을 본다.
3. `TiWorker`·`MoUsoCoreWorker` → **업데이트 완료를 기다린다.**
4. `SearchIndexer` → 인덱싱 범위를 줄이고 재작성.
5. `MsMpEng` → **예외 폴더** 등록, 검사 일정 야간으로.
6. `SysMain` + 시작 앱 → SSD면 SysMain 중지, 시작 앱 정리.
7. 브라우저 → 탭·확장 정리, 하드웨어 가속 비교.
8. 응답 시간 수백 ms + 낮은 처리량 → **디스크 교체/용량 확보**.
9. 유휴에도 CPU 30% 이상 → **오프라인 검사**.
10. 판별 불가 → **클린 부팅**으로 이분 탐색.

느려진 컴퓨터의 90%는 "고장"이 아니라 **겹친 백그라운드 작업**입니다. 범인을 먼저 찾고, 그 하나만 다루면 됩니다.

---

## 📚 시리즈 이어서 보기

- ◀ 이전 글: [와이파이 '연결됨, 인터넷 없음' 5분 체크리스트](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-01-wifi-connected-no-internet/)
- ▶ 다음 글: [C드라이브 용량 부족 한 번에 정리하기](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-03-c-drive-space-cleanup/)
- 🗂 전체 시리즈: #01부터 #10까지 순서대로 이어집니다.

오늘도 쾌적한 PC 생활 되세요! 😊
