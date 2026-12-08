---
layout: single
title: "[컴퓨터 해결백과 #07] 한글(UTF-8) 파일·웹페이지 글자 깨짐 원인 3가지와 바로 고치는 법"
classes: wide
toc: true
categories: ["CS & 자료구조"]
tags: [컴퓨터 문제해결, 트러블슈팅]
excerpt: "한글이 '???', 'í•œê¸€', 'ÇÑ±Û'처럼 깨지는 이유는 딱 세 가지입니다. 깨진 모양만 보면 원인을 알 수 있고, VS Code·메모장·파이썬·웹서버·DB별로 되돌리는 정확한 방법을 정리했습니다."
---

> 📚 **컴퓨터 해결백과 시리즈 #07** · 이전 글: [블루투스 이어폰·마우스 연결 끊김 완벽 해결 가이드](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-06-bluetooth-audio-disconnect/) · 다음 글: ["포트가 이미 사용 중입니다" 오류 해결](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-08-port-already-in-use/)

한글 파일을 열었더니 **`???`**, **`í•œê¸€`**, **`ÇÑ±Û`** 같은 이상한 글자가 가득합니다. 웹페이지에서는 한글만 네모(□)로 보이거나 물음표로 바뀝니다. 엑셀에서 CSV를 열면 한글이 깨집니다.

이런 증상을 **모지바케(mojibake, 문자화)** 라고 합니다. 무작위로 깨지는 것이 아니라 **정해진 패턴**으로 깨집니다. 그리고 그 패턴을 보면 **어느 쪽 인코딩이 잘못됐는지** 바로 알 수 있습니다.

---

## 🧬 1. 원인은 딱 세 가지

| # | 원인 | 설명 |
|---|---|---|
| **①** | **인코딩 불일치** | 파일은 UTF-8로 저장됐는데 프로그램이 CP949(EUC-KR)로 읽음 (또는 반대) |
| **②** | **선언 누락·불일치** | 웹페이지·서버·DB가 "이 문서는 무슨 인코딩"이라고 알려주지 않거나 잘못 알려줌 |
| **③** | **BOM·변환 사고** | BOM 없는 UTF-8을 구형 프로그램이 ANSI로 오해, 또는 이미 깨진 상태로 다시 저장 |

핵심은 **"쓰는 쪽"과 "읽는 쪽"의 인코딩이 같아야 한다**는 것입니다. 한쪽만 바뀌면 깨집니다.

---

## 🔤 2. 깨진 모양으로 원인 판별하기

이 표가 이 글의 핵심입니다. 화면에 보이는 모양만으로 원인을 특정할 수 있습니다.

| 화면에 보이는 모양 | 실제 상황 | 해결 |
|---|---|---|
| `í•œê¸€` (서구 문자+기호) | **UTF-8 바이트를 ISO-8859-1/Windows-1252로 읽음** | UTF-8로 다시 읽기 |
| `ÇÑ±Û` | **CP949 바이트를 서구 인코딩으로 읽음** | CP949로 다시 읽기 |
| `???`, `` | **CP949 바이트를 UTF-8로 읽음**(변환 불가) 또는 글꼴 없음 | CP949로 다시 읽기, 글꼴 확인 |
| `&amp;#54620;` | HTML 엔티티가 두 번 이스케이프됨 | 코드에서 이스케이프 한 번 제거 |
| `\ud55c\uae00` | JSON/JS 유니코드 이스케이프 | 파서로 읽으면 정상 |
| `한글` → `` (일부만) | 파일 중간에서 인코딩이 섞임 | 원본 재획득 외 방법 없음 |
| 네모 `□□□` | 글꼴에 한글 글리프 없음(인코딩 정상) | 한글 글꼴 지정 |

> 💡 **가장 중요한 구분**: `í•œê¸€`는 **데이터가 살아 있습니다.** UTF-8로 다시 읽으면 100% 복구됩니다. 반면 `???`는 변환 과정에서 **이미 정보가 소실된** 경우가 많아 완전 복구가 어렵습니다. 그래서 "깨진 걸 발견한 즉시, 덮어쓰기 전에" 원본을 복사해 두는 것이 중요합니다.

---

## 🛠️ 3. 텍스트 파일 고치기

### (1) VS Code — 가장 정확

1. 파일을 열고 우측 하단의 인코딩 표시(예: `UTF-8`, `EUC-KR`) 클릭
2. **"Reopen with Encoding"** 선택 → `Korean (EUC-KR)` 또는 `UTF-8`
3. 글자가 정상으로 돌아오면 → 다시 인코딩 표시 클릭 → **"Save with Encoding"** → `UTF-8`

**중요**: "Save with Encoding"을 하기 전에 **원본을 백업**하세요. 잘못된 인코딩으로 다시 저장하면 복구가 불가능해질 수 있습니다.

### (2) 메모장 (윈도우 11)

메모장은 자동 감지가 꽤 좋아졌습니다. 그래도 깨지면 **파일 → 다른 이름으로 저장** → 하단 **인코딩** 드롭다운에서 `UTF-8`(BOM 없음) 또는 `ANSI`를 바꿔 저장합니다.

> ⚠️ **ANSI는 CP949입니다.** 윈도우 한국어 환경에서 "ANSI"로 저장하면 CP949가 되고, 이 파일을 리눅스·웹에서 읽으면 깨집니다. **새 파일은 항상 UTF-8로 저장하세요.**

### (3) Notepad++

**인코딩 → 문자셋 → 한국어 → EUC-KR** 로 다시 읽고, **인코딩 → UTF-8로 변환**으로 저장합니다. 대량 파일은 **"인코딩 → 다중 파일 변환"** 기능을 쓰면 폴더 전체를 한 번에 바꿀 수 있습니다.

### (4) 명령줄에서 변환

```bash
# 파일 인코딩 확인 (리눅스/macOS, WSL)
file -i 파일명.txt
uchardet 파일명.txt

# CP949 → UTF-8
iconv -f CP949 -t UTF-8 원본.txt -o 변환.txt

# UTF-8 BOM 추가 (엑셀이 UTF-8을 인식하게)
# (아래 파이썬 방법을 권장)
```

```powershell
# PowerShell에서 인코딩 지정해 읽고 쓰기
$text = Get-Content .\원본.txt -Encoding Default   # Default = 시스템 ANSI(CP949)
$text | Set-Content .\변환.txt -Encoding UTF8
```

`-Encoding Default`는 한국어 윈도우에서 CP949입니다. 반대로 `-Encoding UTF8`은 **BOM을 붙입니다**(윈도우 PowerShell 5.1 기준). 리눅스·서버로 보낼 파일이라면 BOM이 문제를 일으킬 수 있으니 주의하세요.

```powershell
# BOM 없이 UTF-8로 쓰기 (PowerShell 5.1)
[System.IO.File]::WriteAllText("C:\경로\변환.txt", $text, (New-Object System.Text.UTF8Encoding($false)))
```

### (5) Python

```python
# 인코딩을 명시해서 읽기
with open("원본.txt", "r", encoding="cp949") as f:
    text = f.read()

with open("변환.txt", "w", encoding="utf-8") as f:
    f.write(text)
```

- `encoding=`을 생략하면 **플랫폼 기본값**(한국어 윈도우 = cp949)이 적용됩니다. 이것이 깨짐의 절반입니다.
- 엑셀에서 열 CSV는 `encoding="utf-8-sig"`로 저장하면 BOM이 붙어 엑셀이 한글을 인식합니다.
- 읽을 때 인코딩을 모르겠으면:

```python
import chardet
raw = open("원본.txt", "rb").read()
print(chardet.detect(raw))   # {'encoding': 'EUC-KR', 'confidence': 0.99}
```

---

## 🌐 4. 웹페이지 한글 깨짐

웹에서 깨지는 원인은 **선언(②)** 인 경우가 압도적입니다. 브라우저는 아래 순서로 인코딩을 판단합니다.

1. HTTP 응답 헤더의 `Content-Type: text/html; charset=...`
2. HTML의 `<meta charset="...">`
3. 자동 감지 (최후 수단)

**둘 중 하나만 있어도 되지만, 둘이 서로 다르면 헤더가 이깁니다.** 그래서 파일은 UTF-8인데 서버가 `charset=euc-kr`을 보내면 깨집니다.

### (1) HTML

```html
<head>
  <meta charset="utf-8">
</head>
```

`<meta charset>`은 **`<head>` 안, 가능한 한 위쪽**에 둡니다. 1024바이트 안에 있어야 브라우저가 확실히 인식합니다.

### (2) 서버 헤더

| 서버 | 설정 |
|---|---|
| Apache | `.htaccess`에 `AddDefaultCharset UTF-8` |
| Nginx | `charset utf-8;` (server 또는 http 블록) |
| Express | `res.set('Content-Type', 'text/html; charset=utf-8')` |
| Flask | 기본 UTF-8, 응답 시 `mimetype='text/html; charset=utf-8'` |
| Spring | `server.servlet.encoding.charset=UTF-8`, `force=true` |

Jekyll 블로그라면 `_config.yml`에 `encoding: utf-8`이 있는지 확인하세요. (이 블로그도 UTF-8로 운영됩니다.)

### (3) 이미 깨진 페이지를 보는 방법

브라우저에서 **F12 → Console**에 아래를 입력하면 현재 페이지를 다른 인코딩으로 다시 해석해 볼 수 있습니다(디버깅용).

```javascript
document.characterSet
```

정상이면 `"UTF-8"`입니다. `"windows-1252"`나 `"EUC-KR"`로 나오면 선언이 잘못된 것입니다.

> 💡 크롬 확장 **"Charset"** 을 쓰면 페이지 인코딩을 강제로 바꿔 볼 수 있습니다. 원인 판별에 유용하지만, 근본 해결은 서버·HTML 선언을 고치는 것입니다.

---

## 🗄️ 5. DB·API에서 깨질 때

DB는 **클라이언트 · 연결 · 테이블 · 서버** 네 단계의 문자셋이 모두 맞아야 합니다. 하나라도 다르면 `???`가 저장됩니다.

### MySQL / MariaDB

```sql
-- 서버·DB·테이블 문자셋 확인
SHOW VARIABLES LIKE 'character_set%';
SHOW VARIABLES LIKE 'collation%';

-- 연결 단위로 지정
SET NAMES utf8mb4;

-- DB 생성 시
CREATE DATABASE mydb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

`my.cnf`(또는 `my.ini`)의 `[mysqld]`에:

```ini
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

[client]
default-character-set = utf8mb4
```

- `utf8`이 아니라 **`utf8mb4`** 를 쓰세요. MySQL의 `utf8`은 3바이트까지라 **이모지가 깨집니다.**
- 파이썬 커넥터: `pymysql.connect(charset="utf8mb4", ...)`
- JDBC: `jdbc:mysql://...?useUnicode=true&characterEncoding=UTF-8`

### PostgreSQL

```sql
SHOW server_encoding;
SHOW client_encoding;
SET client_encoding TO 'UTF8';
```

### Oracle

`NLS_LANG` 환경 변수를 `KOREAN_KOREA.AL32UTF8`로 맞춥니다. 클라이언트와 서버가 다르면 한글이 `???`로 들어갑니다.

> ⚠️ **이미 `???`로 저장된 데이터는 SQL로 복구되지 않습니다.** 문자셋을 고치기 전에 **덤프를 백업**하고, 가능하면 애플리케이션에서 다시 입력하는 것이 유일한 방법입니다.

---

## 📊 6. 엑셀 CSV 한글 깨짐 (가장 흔한 문의)

엑셀은 CSV를 열 때 **시스템 ANSI(CP949)** 로 읽습니다. UTF-8 CSV를 더블클릭으로 열면 한글이 깨집니다. 세 가지 해결책이 있습니다.

**(1) BOM을 붙여 저장 (가장 간단)**

```python
import pandas as pd
df.to_csv("결과.csv", index=False, encoding="utf-8-sig")
```

`utf-8-sig`는 파일 맨 앞에 BOM(`EF BB BF`)을 붙입니다. 엑셀이 이를 보고 UTF-8임을 인식합니다. **더블클릭으로 열어도 한글이 정상**입니다.

**(2) 엑셀의 가져오기 기능 사용**

엑셀 → **데이터 → 텍스트/CSV 가져오기** → 파일 선택 → **파일 원본**을 `65001: 유니코드(UTF-8)`로 → 로드.

**(3) CP949로 저장**

국내 사용자만 대상이라면 `encoding="cp949"`로 저장해도 됩니다. 단, **이모지와 특수문자는 저장 자체가 실패**합니다.

| 방법 | 엑셀 더블클릭 | 이모지 | 권장 |
|---|---|---|---|
| `utf-8-sig` | ✅ 정상 | ✅ | **가장 권장** |
| `utf-8` (BOM 없음) | ❌ 깨짐 | ✅ | 서버·API용 |
| `cp949` | ✅ 정상 | ❌ 오류 | 국내 한정 |

---

## 🗃️ 7. 파일명·압축 해제 깨짐

압축 파일 안의 한글 파일명이 깨지는 것은 **압축 프로그램의 코드페이지** 문제입니다.

| 프로그램 | 설정 |
|---|---|
| 반디집 | 설정 → 압축 → **파일명 인코딩**: 자동 / UTF-8 / CP949 |
| 알집 | 환경 설정 → 압축 → 파일명 인코딩 |
| 7-Zip | `-mcp=949` 옵션 (구버전) |
| macOS 기본 압축 해제 | CP949 압축은 깨짐 → 반디집 for Mac 사용 |

**Git에서 한글 파일명이 `\354\235\264...`처럼 보이면**:

```bash
git config --global core.quotepath false
```

이 설정은 표시만 바꾸며, 저장된 파일명은 그대로 유지됩니다.

---

## ⚠️ 8. 윈도우 "베타: 유니코드 UTF-8" 옵션 — 켜지 마세요

**제어판 → 국가 또는 지역 → 관리자 옵션 → 시스템 로캘 변경 → "베타: 유니코드를 사용하여 전 세계 언어 지원"**

이 옵션은 시스템 기본 인코딩을 UTF-8로 바꿉니다. 매력적으로 보이지만 **구형 프로그램(특히 국내 금융·관공서·게임 런처)이 글자 깨짐·설치 실패를 일으킵니다.** 특별한 이유가 없다면 **끄세요.**

되돌리려면 같은 경로에서 체크를 해제하고 재부팅합니다.

---

## 🧯 9. 이미 깨진 파일을 되살리는 원칙

1. **덮어쓰지 마세요.** 원본을 `원본.bak`으로 복사한 뒤 작업합니다.
2. **깨진 모양으로 방향을 정합니다** (2단계 표). `í•œê¸€`면 UTF-8로 다시 읽기, `ÇÑ±Û`면 CP949로 다시 읽기.
3. **한 번만 변환합니다.** 잘못된 변환을 반복하면 정보가 소실됩니다.
4. `???`는 복구가 어렵습니다. **원본 소스(서버·DB·원본 문서)에서 다시 받는 것**이 가장 확실합니다.
5. Git을 쓴다면 **커밋 이력에서 이전 버전을 꺼내세요.** `git log -- 파일명`, `git show 커밋:파일명`.

> 💡 편집기에서 "다시 읽기"를 여러 번 시도해 보세요. `UTF-8 → CP949 → UTF-8`처럼 왕복하면 일부는 돌아옵니다. 단, **저장은 마지막에 한 번만** 하세요.

---

## ❓ 자주 묻는 질문

**Q. 파이썬에서 `UnicodeDecodeError: 'cp949' codec can't decode`가 납니다.**
파일이 UTF-8인데 cp949로 읽은 것입니다. `encoding="utf-8"`을 지정하세요. 반대로 `'utf-8' codec can't decode`가 나면 파일이 CP949입니다. `chardet`로 확인하는 습관을 들이면 좋습니다.

**Q. `utf-8`로 저장했는데 엑셀에서만 깨집니다.**
정상입니다. 엑셀은 BOM 없는 UTF-8을 인식하지 못합니다. `utf-8-sig`로 저장하거나, 엑셀의 **데이터 → 텍스트/CSV 가져오기**로 여세요.

**Q. 웹페이지에서 한글만 네모(□)로 보입니다.**
인코딩이 아니라 **글꼴** 문제일 수 있습니다. 개발자 도구에서 `document.characterSet`이 `UTF-8`인지 확인하세요. UTF-8이면 `<body>`의 `font-family`에 한글 글꼴(`Malgun Gothic`, `Apple SD Gothic Neo`, `Noto Sans KR`)을 추가합니다.

**Q. DB에 `???`로 저장됐습니다. 되살릴 수 있나요?**
거의 불가능합니다. `?`로 변환되는 순간 원래 바이트가 사라집니다. 문자셋을 고친 뒤 **데이터를 다시 입력**해야 합니다. 그래서 문자셋 설정은 **테이블을 만들기 전에** 확인해야 합니다.

**Q. 팀원과 파일을 주고받을 때마다 깨집니다.**
팀 규칙을 **"모든 텍스트는 UTF-8(BOM 없음)"** 으로 정하세요. `.editorconfig`에 `charset = utf-8`을 넣고, Git에 `.gitattributes`로 `* text=auto eol=lf`를 지정하면 편집기·OS 차이를 줄일 수 있습니다.

---

## ✅ 정리

1. **깨진 모양을 본다** — `í•œê¸€`는 UTF-8, `ÇÑ±Û`는 CP949.
2. **원본을 백업**하고 편집기에서 "인코딩을 지정해 다시 열기"로 복구한다.
3. **저장은 UTF-8(BOM 없음)**, 단 엑셀용 CSV는 `utf-8-sig`.
4. **웹은 선언이 전부** — `<meta charset="utf-8">` + 서버 헤더를 일치시킨다.
5. **DB는 `utf8mb4`** — `utf8`은 이모지가 깨진다.
6. **이미 `???`가 된 것은 되돌릴 수 없다** — 원본에서 다시 받아야 한다.

인코딩은 눈에 보이지 않아서 어렵게 느껴지지만, 실제로는 **"쓰는 쪽과 읽는 쪽을 맞춘다"** 는 한 문장으로 정리됩니다.

---

## 📚 시리즈 이어서 보기

- ◀ 이전 글: [블루투스 이어폰·마우스 연결 끊김 완벽 해결 가이드](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-06-bluetooth-audio-disconnect/)
- ▶ 다음 글: ["포트가 이미 사용 중입니다" 오류: 누가 포트를 쓰는지 찾고 종료하기](https://kig2929kig.github.io/cs%20&%20%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0/pc-guide-08-port-already-in-use/)
- 🗂 전체 시리즈: #01부터 #10까지 순서대로 이어집니다.

오늘도 글자 하나 안 깨지는 하루 되세요! 🔤
