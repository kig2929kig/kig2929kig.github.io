---
layout: single
title: "[컴퓨터 해결백과 #03] C드라이브 용량 부족 정리: 지워도 되는 폴더와 숨은 용량"
classes: wide
toc: true
categories: ["CS & 자료구조"]
tags: [컴퓨터 문제해결, 트러블슈팅]
excerpt: "C드라이브가 빨간색이 됐는데 어디서 용량이 줄었는지 모르겠다면, 60GB를 숨은 파일이 먹고 있을 수 있습니다. 안전하게 지워도 되는 폴더와 절대 건드리면 안 되는 파일을 구분하고, 디스크 정리·저장 공간 센스·WSL/Docker 정리까지 순서대로 정리했습니다."
---

> 📚 **컴퓨터 해결백과 시리즈 #03** · 이전 글: [컴퓨터가 갑자기 느려졌을 때: CPU·디스크 100% 원인 7가지](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-02-computer-slow-cpu-disk-100/) · 다음 글: [DNS 서버가 응답하지 않습니다: CMD 3줄 복구법](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-04-dns-server-not-responding/)

"저장 공간이 부족합니다" 창이 뜨고, 탐색기의 C드라이브가 빨간 막대가 됐습니다. 다운로드 폴더를 조금 지워 봐도 몇 GB 줄 뿐이고, 며칠 지나면 다시 빨개집니다.

C드라이브가 차는 것은 대개 **내가 만든 파일 때문이 아닙니다.** 윈도우 업데이트 캐시, 최대 절전 파일, 복원 지점, 이전 버전 백업, 브라우저·앱 캐시가 **보이지 않는 곳에서 수십 GB**를 차지합니다. 이 글은 **어디에 얼마가 있는지 먼저 찾고, 안전한 것만 골라 지우는** 순서를 다룹니다.

> ⚠️ 먼저 한 줄: **`C:\Windows`, `C:\Program Files`, `pagefile.sys`, `System Volume Information`은 직접 삭제하지 마세요.** 지워야 할 때도 반드시 이 글의 "공식 도구"로 지웁니다.

---

## 🔍 1. 3분 만에 "어디에 얼마가 있는지" 찾기

### (1) 윈도우 기본 화면

**설정 → 시스템 → 저장 공간** (윈도우 11) 또는 **설정 → 시스템 → 저장소** (윈도우 10)

여기서 `앱 및 기능`, `임시 파일`, `문서`, `사진` 항목별 용량이 보입니다. "임시 파일"을 눌러보면 **이전 Windows 설치**, **Windows 업데이트 정리**, **배달 최적화 파일**, **휴지통**이 따로 표시되고, 체크해서 바로 지울 수 있습니다. **가장 먼저 눌러볼 곳**입니다.

### (2) 폴더별 정밀 스캔 (무료 도구)

윈도우 기본 화면은 `C:\Windows` 내부나 AppData를 세부적으로 보여주지 않습니다. 아래 중 하나를 쓰세요.

| 도구 | 장점 | 비고 |
|---|---|---|
| **WizTree** | MFT를 직접 읽어 **수 초**에 전체 스캔 | 가장 빠름, 무료(개인) |
| **TreeSize Free** | 폴더 트리 탐색이 편리 | 무료 |
| **WinDirStat** | 오래된 표준, 시각화 우수 | 스캔이 느림 |

설치 후 **관리자 권한으로 실행**해야 `System Volume Information` 같은 보호 폴더 크기까지 나옵니다. 상위 20개만 봐도 범인은 거의 나옵니다.

### (3) PowerShell로 직접 합계 내기

도구를 설치하기 싫다면 관리자 PowerShell에서:

```powershell
Get-ChildItem C:\ -Directory -Force -ErrorAction SilentlyContinue | ForEach-Object {
  $sum = (Get-ChildItem $_.FullName -Recurse -Force -ErrorAction SilentlyContinue |
          Measure-Object -Property Length -Sum).Sum
  [PSCustomObject]@{ Folder = $_.Name; GB = [math]::Round($sum / 1GB, 2) }
} | Sort-Object GB -Descending | Select-Object -First 15
```

사용자 폴더 안을 보고 싶다면 경로만 `C:\Users\본인계정`으로 바꿔 같은 명령을 실행합니다. (수 분 걸릴 수 있습니다.)

---

## 📊 2. C드라이브를 실제로 먹고 있는 것들

일반적인 윈도우 11 PC에서 **내 파일을 제외한** 용량 분포입니다.

| 위치 | 흔한 크기 | 정체 | 지워도 되나 |
|---|---|---|---|
| `C:\Windows\WinSxS` | 5~15GB | 구성 요소 저장소(업데이트 롤백용) | ❌ 직접 삭제 금지, DISM으로만 |
| `C:\Windows\Installer` | 2~10GB | MSI 설치 캐시(복구·제거에 필요) | ❌ 직접 삭제 금지 |
| `C:\Windows.old` | 10~30GB | 이전 윈도우 백업(업그레이드 후 10일) | ✅ 디스크 정리로 |
| `hiberfil.sys` | RAM의 40~75% | 최대 절전 이미지 | ⚠️ 기능을 끄면 자동 삭제 |
| `pagefile.sys` | RAM의 1~1.5배 | 가상 메모리 | ❌ 삭제 금지, 설정으로 이동 |
| `swapfile.sys` | 수백 MB | 스토어 앱 스왑 | ❌ 삭제 금지 |
| `System Volume Information` | 3~20GB | 복원 지점·섀도 복사본 | ⚠️ 복원 지점 설정으로만 |
| `C:\Windows\SoftwareDistribution\Download` | 1~10GB | 업데이트 다운로드 캐시 | ✅ 서비스 중지 후 |
| `C:\Windows\Temp` | 0.5~5GB | 설치·압축 임시 파일 | ✅ |
| `%LOCALAPPDATA%\Temp` | 0.5~10GB | 사용자 임시 파일 | ✅ |
| `C:\Windows\Logs`, `CBS` | 0.5~5GB | 로그 | ✅ (최신 것 제외) |
| `C:\ProgramData\Package Cache` | 1~5GB | Visual Studio·런타임 설치 캐시 | ⚠️ 재설치 시 필요 |
| `AppData\Local\Packages` | 1~20GB | 스토어 앱 데이터(카카오톡·Xbox 등) | ⚠️ 앱별로 |
| `AppData\Local\Docker` / WSL `ext4.vhdx` | 5~100GB | 도커 이미지, 리눅스 배포판 | ✅ 도구로 압축 |
| `C:\Users\...\Downloads` | 1~50GB | 내려받은 파일 | ✅ 확인 후 |
| `C:\Users\...\AppData\Local\Microsoft\Windows\INetCache` | 0.5~5GB | 브라우저·윈도우 캐시 | ✅ |

대부분의 PC는 **위 항목 중 3~4개**가 원인입니다. 대개는 `Windows.old` + `hiberfil.sys` + `SoftwareDistribution` + 다운로드 폴더 조합입니다.

---

## 🧹 3. 1단계: 디스크 정리 (가장 안전, 5~30GB 회수)

`cleanmgr`은 마이크로소프트가 만든 도구라 **지워도 되는 것만** 목록에 올려 줍니다. 윈도우에서 가장 안전한 방법입니다.

1. `Win + R` → `cleanmgr` → 드라이브 **C:** 선택
2. **시스템 파일 정리** 버튼을 누릅니다 (관리자 권한 요청)
3. 다시 스캔이 끝나면 목록이 늘어납니다. 아래 항목을 체크하세요.

| 체크할 항목 | 설명 |
|---|---|
| Windows 업데이트 정리 | 이전 업데이트 백업. **최근 업데이트를 롤백할 수 없게 됨** |
| 이전 Windows 설치 | `Windows.old` 삭제 |
| 배달 최적화 파일 | 다른 PC에 업데이트를 나눠주던 캐시 |
| 휴지통 | 비운 뒤에는 복구 불가 |
| 임시 파일 | `%TEMP%`, `C:\Windows\Temp` |
| 썸네일 | 다시 생성되므로 안전 |
| 시스템 오류 메모리 덤프 파일 | 블루스크린 덤프([#05편](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-05-bluescreen-bsod-code/) 참고, **원인 분석 전에는 보관**) |
| DirectX 셰이더 캐시 | 게임 첫 실행이 조금 느려짐 |

**체크하지 말 것**: "다운로드" (내 파일일 수 있음), "문서" (절대 금지).

매번 같은 항목을 체크하기 귀찮다면:

```bat
:: 관리자 명령 프롬프트
cleanmgr /sageset:1
:: 원하는 항목만 체크 (한 번만)
cleanmgr /sagerun:1
```

이후에는 `cleanmgr /sagerun:1` 한 줄로 같은 설정이 실행됩니다. 작업 스케줄러에 월 1회 등록해 두면 편합니다.

---

## 🗂️ 4. 2단계: 숨은 대용량 파일 직접 다루기

### (1) `Windows.old` — 10일 뒤 자동 삭제되지만, 급하면 지금

윈도우를 업그레이드하면 이전 OS 전체가 `C:\Windows.old`로 남습니다. 10일이 지나면 자동 삭제되므로 **급하지 않으면 기다리세요.** 급하면 3단계의 디스크 정리에서 "이전 Windows 설치"를 체크합니다.

> ⚠️ 탐색기에서 `Windows.old` 폴더를 **우클릭 삭제하지 마세요.** 권한 문제로 오류가 나고 일부만 지워져 더 꼬입니다. 반드시 디스크 정리 또는 **설정 → 시스템 → 저장 공간 → 임시 파일**로 지웁니다.

### (2) `hiberfil.sys` — 최대 절전 모드 끄기

노트북 RAM 16GB면 이 파일이 **6~12GB**입니다. 최대 절전 모드(`hibernate`)를 쓰지 않는다면 끄는 것이 가장 빠른 방법입니다.

```bat
:: 관리자 명령 프롬프트
powercfg /h off
```

되돌리려면 `powercfg /h on`. 끄면 `hiberfil.sys`가 즉시 삭제되고, **"빠른 시작"도 함께 꺼집니다.**

> 💡 노트북을 덮어도 전원이 계속 들어가는 모델이라면 최대 절전 모드가 필요합니다. 데스크톱이거나 늘 종료 버튼을 쓰는 노트북이라면 꺼도 무방합니다.

### (3) `pagefile.sys` — 삭제가 아니라 "이동"

가상 메모리는 **끄면 안 됩니다.** 대신 다른 드라이브(D:)가 있다면 그쪽으로 옮겨 C드라이브에서 수 GB를 회수할 수 있습니다.

**시스템 속성(`sysdm.cpl`) → 고급 → 성능 [설정] → 고급 → 가상 메모리 [변경]**

- C드라이브: **"페이징 파일 없음"**
- D드라이브: **"시스템이 관리하는 크기"**
- [설정] → 재부팅

> ⚠️ D드라이브가 **HDD**라면 추천하지 않습니다. 가상 메모리를 HDD로 옮기면 전체 시스템이 느려집니다. 물리 RAM이 8GB 이하라면 그냥 C드라이브에 두세요.

### (4) `SoftwareDistribution\Download` — 업데이트 캐시

```bat
:: 관리자 명령 프롬프트
net stop wuauserv
net stop bits
rmdir /s /q C:\Windows\SoftwareDistribution\Download
net start wuauserv
net start bits
```

업데이트 이력은 그대로 남고, 다운로드 캐시만 비웁니다. 수 GB가 회수되는 경우가 많습니다.

### (5) 로그·덤프 정리

```powershell
# 관리자 PowerShell
# 임시 파일
Remove-Item "$env:LOCALAPPDATA\Temp\*" -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item "C:\Windows\Temp\*" -Recurse -Force -ErrorAction SilentlyContinue

# 크래시 덤프 (블루스크린 원인 분석이 끝난 뒤에만)
Remove-Item "$env:LOCALAPPDATA\CrashDumps\*" -Force -ErrorAction SilentlyContinue

# 윈도우 오류 보고 대기열
Remove-Item "C:\ProgramData\Microsoft\Windows\WER\ReportQueue\*" -Recurse -Force -ErrorAction SilentlyContinue
```

`Remove-Item`은 **휴지통을 거치지 않고** 즉시 삭제합니다. 경로를 꼭 확인하고 실행하세요.

---

## 💾 5. 3단계: 사용자 데이터 — 진짜 큰 용량은 여기 있다

### (1) 다운로드·바탕화면·문서 정리

`C:\Users\본인계정\Downloads`는 수십 GB가 쌓이기 쉽습니다. **크기 순 정렬**로 보고, 설치 파일(`.exe`, `.msi`, `.zip`)은 대개 다시 받을 수 있으니 과감히 지워도 됩니다.

```powershell
# 다운로드 폴더에서 200MB 넘는 파일 찾기
Get-ChildItem "$env:USERPROFILE\Downloads" -Recurse -File -ErrorAction SilentlyContinue |
  Where-Object Length -gt 200MB |
  Sort-Object Length -Descending |
  Select-Object Name, @{N="MB";E={[math]::Round($_.Length/1MB)}}, LastWriteTime
```

### (2) 클라우드 동기화 — "온라인 전용"으로

OneDrive·드롭박스가 모든 파일을 로컬에 내려받아 두면 C드라이브가 금방 찹니다.

**OneDrive**: 설정 → 동기화 및 백업 → **파일 주문형(Files On-Demand)** 켜기. 탐색기에서 폴더 우클릭 → **"이 장치에서 항상 사용 가능"** 해제하면 파일은 클라우드에만 남습니다.

### (3) 브라우저·앱 캐시

| 앱 | 캐시 위치 | 정리 방법 |
|---|---|---|
| 크롬·엣지 | `AppData\Local\Google\Chrome\User Data\Default\Cache` | 설정 → 개인정보 → 인터넷 사용 기록 삭제 (캐시만) |
| 카카오톡 | `AppData\Local\KakaoTalk` | 앱 설정 → 채팅방 → 대화 내용·파일 정리 |
| Adobe | `AppData\Roaming\Adobe\Common\Media Cache Files` | Premiere/After Effects 종료 후 삭제 |
| 스팀 | `Steam\steamapps` | 라이브러리 폴더를 D드라이브로 이동 |

### (4) 개발자라면: WSL·Docker가 범인인 경우가 많다

WSL2의 `ext4.vhdx`는 **줄여도 파일 크기가 자동으로 줄지 않습니다.** 삭제한 만큼이 그대로 남아 50~100GB를 차지합니다.

```powershell
# 도커가 차지한 용량 확인
docker system df

# 안 쓰는 이미지·컨테이너·볼륨 정리 (주의: 사용 중이 아닌 것 전부 삭제)
docker system prune -a --volumes

# WSL 종료 후 가상 디스크 압축
wsl --shutdown

# 최신 WSL에서는 배포판을 sparse로 전환
wsl --manage Ubuntu --set-sparse true
```

구버전 WSL이라면 `diskpart`로 압축합니다.

```bat
diskpart
:: diskpart 프롬프트에서 한 줄씩
select vdisk file="C:\Users\본인계정\AppData\Local\Packages\Ubuntu\LocalState\ext4.vhdx"
attach vdisk readonly
compact vdisk
detach vdisk
exit
```

> ⚠️ `compact vdisk`는 수십 분 걸릴 수 있고 진행 중 종료하면 이미지가 손상될 수 있습니다. **WSL은 반드시 `wsl --shutdown`으로 먼저 끄세요.**

### (5) iOS 백업·가상머신

- 아이폰 백업: `C:\Users\본인계정\AppData\Roaming\Apple Computer\MobileSync\Backup` — 한 번에 30~100GB
- Hyper-V/VMware/VirtualBox 이미지: `문서\Virtual Machines`, `VirtualBox VMs`
- 두 경우 모두 **외장하드나 D드라이브로 옮기는 것**이 정답입니다.

---

## 🔒 6. 절대 지우면 안 되는 것 (꼭 읽어주세요)

| 대상 | 이유 | 올바른 방법 |
|---|---|---|
| `C:\Windows\WinSxS` | 구성 요소 저장소. 지우면 업데이트·복구 불가 | `DISM`으로만 정리 |
| `C:\Windows\Installer` | 프로그램 제거·복구에 필요 | 건드리지 않음 |
| `C:\Windows\System32` | OS 핵심 | 절대 |
| `pagefile.sys`, `swapfile.sys` | 시스템이 사용 중 | 설정에서 이동 |
| `System Volume Information` | 복원 지점 | 복원 설정에서 축소 |
| `C:\ProgramData` 전체 삭제 | 백신·드라이버·라이선스 정보 포함 | 앱별로 판단 |
| `AppData\Roaming` 전체 삭제 | 앱 설정·프로필 소실 | 앱별로 판단 |
| `bootmgr`, EFI 파티션 | 부팅 불가 | 절대 |
| 사용자 폴더의 `.ssh`, `.gitconfig` | 인증 키 | 백업 후 |

`System Volume Information`이 20GB씩 차지한다면 **시스템 보호** 설정에서 조정합니다.

**시스템 속성(`sysdm.cpl`) → 시스템 보호 → C: 선택 → [구성] → 최대 사용량을 5~10%로**

> 💡 복원 지점은 **드라이버·업데이트 사고 시 유일한 구명줄**입니다([#05편](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-05-bluescreen-bsod-code/), [#10편](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-10-windows-update-driver-audio-printing/) 참고). 완전히 끄지 말고 5% 정도만 남기세요.

---

## 🧰 7. WinSxS는 DISM으로만

`WinSxS`가 15GB라고 해서 폴더를 지우면 안 됩니다. 대신 마이크로소프트가 제공하는 정리 명령을 씁니다.

```bat
:: 관리자 명령 프롬프트 — 먼저 분석
DISM /Online /Cleanup-Image /AnalyzeComponentStore

:: 정리 (교체된 이전 구성 요소 제거)
DISM /Online /Cleanup-Image /StartComponentCleanup

:: 더 공격적으로 (모든 업데이트 롤백 불가)
DISM /Online /Cleanup-Image /StartComponentCleanup /ResetBase
```

`/ResetBase`는 **설치된 업데이트를 제거할 수 없게** 만듭니다. 문제가 생겨도 롤백이 안 되므로, **시스템이 안정적일 때만** 쓰세요. 보통 수 GB가 회수됩니다.

---

## 🔁 8. 재발 방지: 저장 공간 센스

**설정 → 시스템 → 저장 공간 → 저장 공간 센스** 켜기.

- 임시 파일 자동 삭제: **1주**
- 휴지통: **30일**
- 다운로드 폴더: **60일** (필요한 파일이 지워질 수 있으니 신중히)
- 클라우드 콘텐츠: **사용하지 않는 경우**

이 설정 하나로 "3개월마다 빨간 막대"가 사라집니다.

추가로 **새 콘텐츠가 저장되는 위치**를 D드라이브로 바꿔두면 근본적으로 C드라이브가 차지 않습니다. (설정 → 시스템 → 저장 공간 → 고급 저장 공간 설정 → 새 콘텐츠 저장 위치)

---

## 📈 9. 그래도 부족하면: 파티션 확장

물리 디스크에 **미할당 공간**이 있거나 D드라이브를 줄일 수 있다면 C드라이브를 넓힐 수 있습니다.

1. `Win + X` → **디스크 관리**
2. D드라이브 우클릭 → **볼륨 축소** (뒤쪽에 할당되지 않은 공간 생성)
3. C드라이브 우클릭 → **볼륨 확장**

> ⚠️ **C드라이브 바로 오른쪽에** 미할당 공간이 붙어 있어야 확장할 수 있습니다. 사이에 복구 파티션이 끼어 있으면 윈도우 기본 도구로는 불가능하고, 서드파티 도구나 백업 후 재설치가 필요합니다. **파티션 작업 전에는 반드시 중요 파일을 백업하세요.**

---

## ❓ 자주 묻는 질문

**Q. 20GB를 지웠는데 하루 만에 다시 5GB가 찼습니다.**
임시 파일이 아니라 **재생성되는 파일**을 지운 경우입니다. `SoftwareDistribution`(업데이트 재다운로드), 브라우저 캐시, `pagefile.sys`가 대표적입니다. WizTree로 다시 스캔해 **어떤 폴더가 다시 커졌는지** 비교하면 원인이 보입니다.

**Q. `hiberfil.sys`를 지우면 절전 모드도 못 쓰나요?**
아니요. `powercfg /h off`는 **최대 절전 모드(hibernate)** 만 끕니다. 일반 절전(Sleep)과 종료는 그대로 동작합니다. 다만 "빠른 시작"이 꺼져 부팅이 1~2초 느려질 수 있습니다.

**Q. `Windows.old`가 10일이 지났는데도 남아 있습니다.**
업데이트 후 10일이 지나면 자동 삭제되지만, 디스크 공간이 부족하면 윈도우가 먼저 지우기도 합니다. 남아 있다면 디스크 정리의 "이전 Windows 설치"로 직접 지우세요.

**Q. SSD 수명이 걱정됩니다. 자주 지워도 되나요?**
오히려 **여유 공간을 확보하는 것이 수명에 좋습니다.** SSD는 빈 블록이 있어야 쓰기 증폭이 줄어듭니다. 다만 디스크 조각 모음(Defrag)은 SSD에서 하지 마세요. 윈도우가 자동으로 TRIM을 실행합니다.

**Q. C드라이브가 128GB인데 계속 부족합니다.**
윈도우 11 + 오피스 + 크롬만으로도 60GB를 넘습니다. 128GB는 현실적으로 부족합니다. **NVMe SSD 500GB는 5만 원대**이므로, 교체하거나 외장 SSD로 사용자 폴더를 옮기는 것이 스트레스가 적습니다.

---

## ✅ 정리: 이 순서면 30~60GB는 회수됩니다

1. **설정 → 저장 공간**에서 항목별 용량을 본다.
2. **WizTree**로 큰 폴더 20개를 확인한다.
3. `cleanmgr` + **시스템 파일 정리**로 안전한 것부터 지운다. (5~30GB)
4. `powercfg /h off`로 `hiberfil.sys`를 없앤다. (RAM의 40~75%)
5. `SoftwareDistribution\Download`를 비운다. (1~10GB)
6. `Windows.old`가 있으면 디스크 정리로 지운다. (10~30GB)
7. 다운로드·iOS 백업·VM 이미지를 **다른 드라이브로 옮긴다.**
8. WSL·Docker를 쓴다면 `prune` + `compact`로 압축한다. (수십 GB)
9. `WinSxS`는 **DISM으로만** 정리한다.
10. **저장 공간 센스**를 켜서 재발을 막는다.

C드라이브 정리의 핵심은 "무엇을 지울까"가 아니라 **"무엇이 큰지 아는 것"** 입니다. 큰 폴더 세 개만 찾으면 나머지는 자동으로 따라옵니다.

---

## 📚 시리즈 이어서 보기

- ◀ 이전 글: [컴퓨터가 갑자기 느려졌을 때: CPU·디스크 100% 원인 7가지](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-02-computer-slow-cpu-disk-100/)
- ▶ 다음 글: [DNS 서버가 응답하지 않습니다: CMD 3줄 복구법](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-04-dns-server-not-responding/)
- 🗂 전체 시리즈: #01부터 #10까지 순서대로 이어집니다.

깔끔한 드라이브로 쾌적한 하루 되세요! 😊
