---
layout: single
title: "SQLite database is locked 해결"
excerpt: "database is locked가 나는 세 가지 원인과 WAL·busy_timeout·BEGIN IMMEDIATE 처방 코드를 실측 숫자와 함께 정리했습니다."
classes: wide
toc: true
date: 2026-12-10 09:13:00 +0900
categories: [Database]
tags: [데이터베이스, SQL, 트러블슈팅, 파이썬]
---

> **한눈에 보기**
> 1. `database is locked`는 SQL 문법 오류가 아니라 **잠금을 기다리다 시간이 다 된 오류(SQLITE_BUSY, 코드 5)**입니다. 먼저 `PRAGMA busy_timeout` 값을 확인하세요.
> 2. 읽기와 쓰기가 동시에 일어나는 앱이라면 `PRAGMA journal_mode=WAL` 한 줄로 "읽는 쪽이 쓰는 커밋을 막는" 문제가 사라집니다.
> 3. 그래도 즉시 실패한다면 읽기 트랜잭션을 쓰기로 승격하는 코드입니다. 쓰기 작업은 `BEGIN IMMEDIATE`로 시작하고, 커밋은 짧게 유지하세요.

```text
 한 번에 쓸 수 있는 연결은 1개, 읽는 연결은 여러 개(같은 호스트 안에서만)

   ┌───────────────┐          ┌────────────────┐
   │ writer (1개)  │          │ reader (여러 개)│
   └───────┬───────┘          └───────┬────────┘
           │ WAL 모드                  │ WAL 모드
           ▼                           ▼
     -wal 파일에 덧붙임        자기 시점(end mark) 스냅샷 읽기
           │                           │
           └──────── 체크포인트 ────────┘
             (WAL 내용을 본 파일로 옮김, 읽는 중이면 거기서 멈춤)
```

> **실전 팁**: 새 프로젝트라면 연결을 만들 때 아래 세 줄을 습관처럼 붙이세요. 이 글에서 설명하는 오류 대부분이 이 세 줄로 예방됩니다.
>
> ```python
> con = sqlite3.connect("app.db", timeout=5.0)   # busy_timeout 5초
> con.execute("PRAGMA journal_mode=WAL")
> con.execute("PRAGMA synchronous=NORMAL")
> ```

안녕하세요! 오늘은 SQLite를 쓰다 보면 한 번은 꼭 만나는 **`database is locked`** 오류를 다뤄 보겠습니다.

SQLite는 파이썬 표준 라이브러리에 들어 있어서 `import sqlite3` 한 줄로 시작할 수 있는 참 고마운 데이터베이스입니다. 그런데 스레드를 하나 늘리거나, 웹 요청을 동시에 두 개 받거나, 백그라운드 작업을 하나 붙이는 순간부터 이 무서운 한 줄이 나타납니다.

```text
sqlite3.OperationalError: database is locked
```

처음 만나면 "DB가 잠겼다니, 어디서 잠갔지?" 싶고, 재시도 코드를 넣으면 될 것 같아서 `try/except`로 감싸고 넘어가게 됩니다. 하지만 이 오류는 **원인이 세 가지로 갈리고, 원인마다 처방이 완전히 다릅니다.** 오늘은 그 세 갈래를 직접 재현해 보면서, 어떤 설정이 실제로 몇 밀리초를 벌어 주는지 숫자로 확인해 보겠습니다.

이 글의 모든 실측은 **SQLite 3.46.1(파이썬 3.12.16에 내장), 리눅스 VM** 환경에서 돌린 결과입니다. 절대 시간은 디스크와 파일시스템에 따라 크게 달라지니, 비율과 경향 위주로 봐 주세요.

이 글의 실습 코드는 모두 같은 `app.db` 파일에 `orders` 테이블 하나를 두고 진행합니다. 아래를 한 번만 실행해 두면 1장부터 12장까지 코드를 그대로 복사해 돌릴 수 있습니다. (이미 파일이 있다면 `IF NOT EXISTS` 덕분에 그대로 지나갑니다.)

```python
import sqlite3

con = sqlite3.connect("app.db")
con.execute("CREATE TABLE IF NOT EXISTS orders (id INTEGER PRIMARY KEY, memo TEXT)")
con.commit()
con.close()
```

## 1. 먼저 오류의 정체부터: SQLITE_BUSY

파이썬이 보여 주는 `database is locked`는 SQLite의 결과 코드 `SQLITE_BUSY`(숫자 5)를 번역한 메시지입니다. 파이썬 3.11부터는 예외 객체에 코드가 같이 담겨서, 잠금 문제인지 다른 문제인지 바로 구분할 수 있습니다.

```python
import sqlite3

try:
    con.execute("INSERT INTO orders (memo) VALUES ('x')")
except sqlite3.OperationalError as e:
    print(e)                     # database is locked
    print(e.sqlite_errorcode)    # 5
    print(e.sqlite_errorname)    # SQLITE_BUSY
```

핵심은 이게 **"누군가 잠그고 있어서 못 썼다"**는 뜻이라는 점입니다. 문법이 틀린 것도, 파일이 깨진 것도 아닙니다. 그래서 처방도 "SQL을 고친다"가 아니라 **"기다리게 한다"** 또는 **"잠금 구조를 바꾼다"**가 됩니다.

여기서 한 가지 함정이 있습니다. SQLite C API의 기본 busy handler는 **NULL**입니다. 즉 기다리지 않고 바로 `SQLITE_BUSY`를 돌려줍니다. 그런데 파이썬 `sqlite3` 모듈은 기본 `timeout=5.0`을 걸어 주기 때문에, 파이썬에서는 **5초까지는 조용히 기다립니다.** 이 차이를 모르면 "C로 짠 프로그램은 왜 즉시 실패하지?"에서 헤매게 됩니다.

| 언어·드라이버 | 기본 대기 시간 | 확인 방법 |
|---|---|---|
| SQLite C API | 0 (busy handler 없음) | `sqlite3_busy_timeout()`으로 설정 |
| 파이썬 `sqlite3` | 5.0초 | `sqlite3.connect(":memory:").execute("PRAGMA busy_timeout").fetchone()` → `5000` |
| SQLite CLI | 0 (`.timeout`으로 지정) | `.timeout 5000` |

## 2. 직접 재현: 0.005초 만에 실패하는 경우와 1.5초를 기다리는 경우

말로만 하면 와닿지 않으니 재현해 봅시다. 연결 하나가 쓰기 트랜잭션을 열어 둔 상태에서, 다른 연결이 쓰기를 시도하는 가장 흔한 상황입니다.

```python
import sqlite3, time

DB = "app.db"

holder = sqlite3.connect(DB, timeout=0)
holder.execute("BEGIN IMMEDIATE")
holder.execute("INSERT INTO orders (memo) VALUES ('first writer')")

for timeout in (0, 1.5):
    con = sqlite3.connect(DB, timeout=timeout)
    con.execute("PRAGMA busy_timeout=%d" % int(timeout * 1000))
    t0 = time.perf_counter()
    try:
        con.execute("INSERT INTO orders (memo) VALUES ('second writer')")
        con.commit()
        print("timeout=%s: 성공 (%.3f초)" % (timeout, time.perf_counter() - t0))
    except sqlite3.OperationalError as e:
        print("timeout=%s: %s (%.3f초)" % (timeout, e, time.perf_counter() - t0))
    con.close()

holder.rollback()
holder.close()
```

실행 결과입니다.

```text
timeout=0  : database is locked (0.005초)
timeout=1.5: database is locked (1.507초)
```

두 경우 모두 실패했지만 성격이 다릅니다. 첫 줄은 **기다리지 않아서**, 둘째 줄은 **1.5초를 기다렸는데도 상대가 안 끝나서** 실패했습니다. 실무에서 자주 마주치는 쪽은 둘째 줄입니다. 즉 "대기 시간이 부족"하거나 "상대 트랜잭션이 너무 길다"는 뜻입니다.

그래서 진단 순서는 이렇게 잡는 게 좋습니다.

1. **누가 오래 잡고 있나** — 내 코드가 `commit()`을 빼먹고 있지는 않은가
2. **얼마나 기다리게 하고 있나** — `busy_timeout`이 0은 아닌가
3. **읽기와 쓰기가 서로를 막고 있나** — 저널 모드가 `delete`는 아닌가

세 번째가 바로 다음 이야기입니다.

## 3. 해결 1: WAL 모드로 읽기와 쓰기를 분리하기

SQLite의 기본 저널 모드는 `DELETE`입니다. 이 모드에서는 쓰기가 커밋되는 순간 **잠깐 모든 읽기를 막아야** 합니다. 원본 파일을 덮어쓰기 전에 짧은 배타 잠금이 필요하기 때문입니다. 읽기 트랜잭션이 길게 열려 있으면 그 사이 커밋이 계속 밀립니다.

`WAL`(Write-Ahead Logging)은 방향을 뒤집습니다. 변경 내용을 본 파일이 아니라 `-wal` 파일에 덧붙이고, 커밋은 "여기까지 유효하다"는 표시를 WAL에 추가하는 것으로 끝냅니다. 본 파일은 그대로 두니 **읽는 쪽이 쓰는 쪽을 막지 않고, 쓰는 쪽이 읽는 쪽을 막지도 않습니다.**

실제로 확인해 봤습니다. 읽기 트랜잭션을 열어 둔 채 다른 연결이 `UPDATE` 후 커밋하는 시나리오입니다.

| 상황 (같은 코드, 저널 모드만 다름) | DELETE 모드 | WAL 모드 |
|---|---|---|
| 오래 읽는 트랜잭션이 있는데 다른 연결이 커밋 | 1.007초 기다린 뒤 `database is locked` | **0.012초에 커밋 성공** |
| 쓰기 트랜잭션 중 다른 연결의 `SELECT` | 가능(커밋 전 값) | 가능(커밋 전 값) |
| 쓰기 트랜잭션 중 다른 연결의 `INSERT` | 1.0초 대기 후 실패 | 0.001초 만에 즉시 실패 |
| 읽기 트랜잭션을 쓰기로 승격 | 0.000초 만에 즉시 실패 | 0.000초 만에 즉시 실패 |

읽기 트랜잭션을 열어 두고 다른 연결이 커밋하는 상황은, 웹 프레임워크에서 목록을 조회하는 동안 다른 요청이 저장을 하는 아주 흔한 모양입니다. DELETE 모드에서는 이것만으로 커밋이 1초 넘게 막혔고, WAL 모드에서는 12밀리초에 끝났습니다.

WAL로 바꾸는 방법은 한 줄입니다. 파이썬이라면 연결 직후에 실행하면 됩니다.

```python
import sqlite3

con = sqlite3.connect("app.db", timeout=5.0)
mode = con.execute("PRAGMA journal_mode=WAL").fetchone()[0]
print(mode)   # wal 이 나오면 성공, delete 가 나오면 실패(지원하지 않는 파일시스템)
```

몇 가지 알아 둘 점이 있습니다.

- **WAL은 영구 설정입니다.** 한 번 바꾸면 파일 헤더에 기록되어, 다시 연결해도 `wal`로 열립니다. 코드를 고치지 않고 CLI에서 한 번만 실행해도 됩니다. (다른 모드는 이렇게 유지되지 않습니다.)
- **파일이 세 개가 됩니다.** `app.db`, `app.db-wal`, `app.db-shm`입니다. 마지막 연결이 닫히면 WAL은 체크포인트되고 삭제됩니다.
- **같은 컴퓨터 안에서만 됩니다.** WAL은 프로세스끼리 공유 메모리(`-shm`)를 써야 해서, 공식 문서도 **네트워크 파일시스템에서는 동작하지 않는다**고 명시합니다. NAS나 클라우드 동기화 폴더에 DB를 두면 `disk I/O error`나 잠금 오류가 꼬리에 꼬리를 물게 됩니다.
- **읽기 전용 위치에서는 함정이 있습니다.** WAL DB를 디렉터리에 쓰기 권한이 없는 곳에 두면 `-shm`을 만들 수 없어서 읽기조차 실패합니다. 실제로 재현해 보니 `attempt to write a readonly database`가 났습니다. 배포 이미지처럼 읽기 전용으로 구워야 한다면 WAL을 풀고 `DELETE` 모드로 돌려 두는 편이 안전합니다.

그리고 버전 이야기를 하나 빼먹을 수 없습니다. 2026년 3월, SQLite 개발팀이 **WAL-reset 버그**를 발견해 3.51.3(2026-03-13)에서 고쳤습니다. 영향 범위는 3.7.0부터 3.51.2까지로 꽤 넓고, 조건은 "WAL 모드에서 두 개 이상의 연결이 같은 순간에 쓰기나 체크포인트를 시도할 때"입니다. 드문 타이밍이라 실제로 맞을 확률은 낮지만, WAL을 켜고 여러 프로세스로 쓴다면 `sqlite3.sqlite_version`을 확인해 3.51.3 이상(또는 백포트판 3.44.6, 3.50.7)인지 봐 두는 게 좋습니다. 이 글을 쓴 환경의 3.46.1은 영향 범위 안이고, 공식 사이트의 최신 배포판은 3.55.0입니다.

## 4. 해결 2: busy_timeout을 제대로 걸기

WAL로 바꿔도 **쓰기는 여전히 한 번에 하나**입니다. 두 요청이 동시에 쓰면 한쪽은 기다려야 합니다. 이때 기다리는 시간을 정하는 게 `busy_timeout`입니다.

파이썬에서는 두 가지 방법이 있고, 결과는 같습니다.

```python
import sqlite3

# 방법 1: connect의 timeout 인자 (초 단위)
con = sqlite3.connect("app.db", timeout=5.0)

# 방법 2: PRAGMA로 직접 (밀리초 단위)
con.execute("PRAGMA busy_timeout=5000")
print(con.execute("PRAGMA busy_timeout").fetchone()[0])   # 5000
```

실무에서 자주 하는 실수는 **연결마다 따로 설정해야 한다**는 걸 잊는 것입니다. `busy_timeout`은 데이터베이스가 아니라 **연결(커넥션)에 붙는 설정**입니다. 커넥션 풀을 쓴다면 풀에서 연결을 만들 때 한 번 실행해 두어야 하고, `connect(timeout=...)`를 쓰면 자동으로 걸립니다.

그리고 앞의 표에서 이상한 줄을 눈치채셨을 겁니다. **읽기 트랜잭션을 쓰기로 승격하는 경우에는 `busy_timeout`이 아무 도움이 되지 않습니다.** 5초를 걸어 두어도 0.000초 만에 실패했습니다.

공식 문서가 이유를 설명합니다. 한쪽은 읽기 잠금을 쓰기 잠금으로 올리려 하고, 다른 쪽은 이미 쓰기 잠금을 잡고 있는 상태라면, 둘 다 기다리기만 하면 서로 영원히 못 나아갑니다. 그래서 SQLite는 **데드락을 피하려고 busy handler를 부르지 않고 곧바로 `SQLITE_BUSY`를 돌려줍니다.** 즉 승격 상황의 오류는 "기다리면 되는 오류"가 아니라 **"코드를 고쳐야 하는 오류"**입니다.

그래서 다음 처방이 필요합니다.

```text
읽기(SELECT) → 그 사이 다른 요청이 커밋 → 이어서 쓰기(INSERT)
   : 이 모양이 승격이다. busy_timeout을 아무리 늘려도 안 된다.
```

## 5. 해결 3: 트랜잭션 경계 잡기 — BEGIN IMMEDIATE

승격 문제를 없애는 가장 단순한 방법은 **읽기와 쓰기를 같은 트랜잭션에 섞지 않는 것**입니다. 그리고 쓰기 트랜잭션은 처음부터 쓰기 잠금을 잡고 시작하는 `BEGIN IMMEDIATE`로 엽니다. 그러면 상대가 잠금을 놓을 때까지 `busy_timeout`이 정상적으로 기다려 줍니다.

실측으로도 확인됩니다. 두 연결이 동시에 쓰기를 시도할 때, 지연 `BEGIN`(그냥 `BEGIN`)은 **0.000초에 즉시 실패**했고, `BEGIN IMMEDIATE`는 **0.4초 기다렸다가 성공**했습니다.

```python
import random, sqlite3, time

def write_with_retry(con, sql, params=(), retries=5):
    """쓰기 전용 짧은 트랜잭션 + 지수 백오프 재시도"""
    for attempt in range(retries):
        try:
            con.execute("BEGIN IMMEDIATE")     # 처음부터 쓰기 잠금 요청
            con.execute(sql, params)
            con.commit()
            return
        except sqlite3.OperationalError as e:
            con.rollback()
            if "locked" not in str(e) or attempt == retries - 1:
                raise
            time.sleep(0.05 * (2 ** attempt) + random.random() * 0.05)
```

여기에 파이썬만의 함정이 하나 더 있습니다. `sqlite3` 모듈은 기본값(`isolation_level=""`)에서 **`INSERT`/`UPDATE`/`DELETE` 직전에 자동으로 `BEGIN`을 넣습니다.** 그래서 내가 `BEGIN IMMEDIATE`를 직접 쓰려면 이 자동 트랜잭션을 꺼야 합니다.

```python
import sqlite3

# 자동 BEGIN 끄기 -> 내가 트랜잭션을 직접 관리
con = sqlite3.connect("app.db", isolation_level=None, timeout=5.0)
```

파이썬 3.12부터는 `autocommit` 인자로 의도를 더 분명히 적을 수 있습니다. 직접 실행해 본 동작 차이는 다음과 같습니다.

| `autocommit` 값 | 연결 직후 | `SELECT` 후 | `INSERT` 후 |
|---|---|---|---|
| `True` | 트랜잭션 없음 | 트랜잭션 없음 | 트랜잭션 없음(문장마다 즉시 반영) |
| `False` | **이미 트랜잭션 시작** | 유지 | 유지 |
| `sqlite3.LEGACY_TRANSACTION_CONTROL`(기본) | 트랜잭션 없음 | 트랜잭션 없음 | **암묵적 `BEGIN`** |

`autocommit=False`는 "SQLAlchemy처럼 내가 커밋 시점을 정한다"는 뜻이고, `True`는 "한 문장 한 문장이 곧 커밋"입니다. 어느 쪽을 고르든 **트랜잭션을 짧게 유지하는 원칙**은 같습니다. 커밋 안 하고 오래 열어 둔 연결 하나가 다른 모든 쓰기를 막는다는 사실은 모드와 상관없이 변하지 않습니다.

## 6. 해결 4: 커넥션 관리 — 스레드와 재사용

다음으로 자주 걸리는 부분이 커넥션 공유입니다. 파이썬 커넥션은 기본적으로 **만든 스레드에서만** 쓸 수 있습니다.

```python
import sqlite3, threading

con = sqlite3.connect("app.db")

def worker():
    con.execute("SELECT 1")      # 다른 스레드에서 쓰면?

threading.Thread(target=worker).start()
```

실행하면 이렇게 됩니다.

```text
sqlite3.ProgrammingError: SQLite objects created in a thread can only be used in that same thread.
```

`check_same_thread=False`로 막을 수는 있지만, 그건 **검사를 끄는 것**이지 동시성을 해결해 주는 것이 아닙니다. SQLite는 한 번에 하나의 쓰기만 허용하므로, 결국 어딘가에서 줄을 세워야 합니다. 실무에서는 보통 다음 중 하나를 고릅니다.

- **스레드마다 커넥션을 하나씩** 만든다 (`threading.local()` 활용)
- **작업 큐 하나**에 쓰기를 모아 단일 스레드가 처리한다 (가장 단순하고 예측 가능)
- FastAPI·Flask 같은 프레임워크라면 **요청 단위로 열고 닫되**, 커넥션 풀로 재사용한다

재사용이 중요한 이유도 숫자로 나옵니다. 이 환경에서 커넥션을 열고 닫는 데는 **69.84밀리초**, 열어 둔 커넥션에 `SELECT` 한 번은 **0.034밀리초**가 걸렸습니다. 열고 닫기가 2,000배 비쌉니다. 마지막 연결이 닫힐 때 SQLite가 체크포인트와 파일 정리를 하기 때문입니다. 요청마다 새로 연결하는 코드는 그 비용을 매번 치르는 셈입니다.

> 물론 이 69.84밀리초는 이 VM의 파일시스템 특성입니다. 다만 "열고 닫기가 재사용보다 훨씬 비싸다"는 방향은 어디서나 같습니다.

## 7. 숫자로 보는 차이: 커밋 1,000번

설정을 바꾸면 실제로 얼마나 달라지는지, 커밋을 1,000번 하는 코드로 재 봤습니다.

| 설정 | 1,000건 커밋 | 커밋 1건당 |
|---|---|---|
| DELETE 모드 (기본) | 40.19초 | 40.19 ms |
| WAL + `synchronous=FULL`(2) | 9.96초 | 9.96 ms |
| WAL + `synchronous=NORMAL`(1) | 0.23초 | 0.23 ms |

`WAL + synchronous=NORMAL` 조합이 압도적인데, 여기에는 **대가**가 있습니다. `NORMAL`에서는 체크포인트 때만 디스크 동기화(fsync)를 하므로, **정전이나 강제 종료가 나면 최근 커밋 몇 개가 날아갈 수 있습니다.** 데이터베이스가 깨지는 것은 아니지만 마지막 트랜잭션이 사라질 수 있습니다. 로그·캐시·수집 데이터처럼 "조금 잃어도 다시 만들 수 있는" 데이터에 쓰고, 돈이나 주문처럼 반드시 남아야 하는 데이터라면 `FULL`을 유지하세요.

```python
import sqlite3

con = sqlite3.connect("app.db", timeout=5.0)
con.execute("PRAGMA journal_mode=WAL")
con.execute("PRAGMA synchronous=NORMAL")   # 기본값은 2(FULL)
```

## 8. WAL의 대가: 체크포인트와 -wal 파일

WAL을 켜면 `-wal` 파일이 자라납니다. SQLite는 기본적으로 **WAL이 1,000페이지(페이지 4,096바이트 기준 약 4MB)**를 넘으면 커밋할 때 자동으로 체크포인트를 합니다. 그래서 대부분은 신경 쓸 필요가 없습니다.

문제는 **읽기 트랜잭션이 끝나지 않을 때**입니다. 체크포인트는 읽는 쪽의 스냅샷을 넘어서 내용을 옮길 수 없어서, 진행하다 멈춥니다. 직접 재현해 봤습니다.

```text
읽기 트랜잭션 열린 채 체크포인트 -> (busy=1, log=5, checkpointed=4), -wal 20,632 -> 20,632 bytes
읽는 쪽을 닫은 뒤 재시도         -> (busy=0, log=0, checkpointed=0), -wal 0 bytes
```

`PRAGMA wal_checkpoint(TRUNCATE)`의 반환값은 `(busy, log, checkpointed)` 세 숫자입니다. 첫 숫자가 `1`이면 **"다른 연결이 읽는 중이라 끝까지 못 했다"**는 뜻이고, `-wal` 파일도 줄지 않습니다. 읽는 쪽이 사라지자 0바이트로 정리됐습니다.

긴 읽기가 계속 겹치면 WAL이 계속 자라서 읽기 성능까지 떨어집니다(공식 문서의 "checkpoint starvation"). 처방은 다음과 같습니다.

- 읽기 트랜잭션을 오래 열어 두지 않는다. `SELECT` 후 바로 `fetchall()`로 결과를 받고 끝낸다(제너레이터로 커서를 오래 붙잡지 않는다).
- 배치 작업처럼 오래 읽어야 한다면, 읽는 사이사이 짧은 틈을 만들어 체크포인트가 숨 쉴 수 있게 한다.
- 필요하면 `PRAGMA journal_size_limit`으로 `-wal` 최대 크기를 정해 둔다.

## 9. 백업할 때 생기는 함정

WAL을 켠 뒤로 가장 위험한 실수는 **`app.db` 파일만 복사하는 것**입니다. `-wal`에 아직 옮겨지지 않은 커밋이 남아 있을 수 있기 때문입니다. 직접 확인해 봤습니다.

```python
import shutil, sqlite3

# -wal 에만 있는 커밋 100건이 있는 상태에서 본 파일만 복사
shutil.copyfile("app.db", "copy.db")   # copy.db 에는 -wal 이 없다
```

```text
원본 행 수 101 / 본 파일만 복사한 사본 행 수 1
VACUUM INTO 로 만든 사본 행 수 101 (integrity ok)
backup() API 로 만든 사본 행 수 101
```

101건 중 100건이 사라졌습니다. 심한 경우에는 테이블 자체가 없는 것처럼 보이기도 합니다(테이블 생성도 WAL에만 있었던 경우). 안전한 방법은 두 가지입니다.

```python
import sqlite3

con = sqlite3.connect("app.db", timeout=5.0)

# 방법 1: VACUUM INTO (SQLite 3.27 이상, 파일 하나로 깔끔하게)
con.execute("VACUUM INTO 'backup-2026-12-10.db'")

# 방법 2: backup() API (실행 중에도 일관된 사본)
dst = sqlite3.connect("backup-api.db")
con.backup(dst)
dst.close()
```

파일 복사로 백업해야 하는 상황이라면 **반드시 `-wal`과 `-shm`도 함께** 복사하거나, 먼저 마지막 연결을 모두 닫아 체크포인트가 끝난 뒤에 복사하세요. MySQL의 `mysqldump` 감각을 그대로 가져오면 안 되는 지점입니다. (MySQL 백업 절차는 [SQL 실습 #23 백업과 복원](/database/sql-practice-23-backup-restore/)에서 다뤘습니다.)

## 10. 자주 겪는 오류 모음

| 메시지 | 실제 원인 | 처방 |
|---|---|---|
| `database is locked` (SQLITE_BUSY, 5) | 다른 연결이 쓰기 중, 대기 시간 초과 | `busy_timeout` 늘리기, 트랜잭션 줄이기, WAL 켜기 |
| `database is locked` (즉시, 0.000초) | 읽기 트랜잭션을 쓰기로 승격 | `BEGIN IMMEDIATE`로 쓰기 시작, 읽기와 쓰기 분리 |
| `attempt to write a readonly database` | WAL DB인데 디렉터리에 쓰기 권한 없음(`-shm` 생성 실패) | 디렉터리 권한 확인, 읽기 전용 배포라면 `DELETE` 모드로 |
| `cannot start a transaction within a transaction` | `BEGIN` 중첩, 또는 암묵 `BEGIN`과 충돌 | `isolation_level=None`으로 자동 트랜잭션 끄기 |
| `no such table` / 행 수가 이상함 (사본에서) | `-wal`을 빼고 본 파일만 복사 | `VACUUM INTO`, `backup()`, 또는 세 파일 함께 복사 |
| `SQLite objects created in a thread can only be used in that same thread` | 커넥션을 다른 스레드에서 사용 | 스레드별 커넥션, 작업 큐로 직렬화 |
| `disk I/O error` (간헐적) | 네트워크 드라이브·동기화 폴더에 DB 배치 | 로컬 디스크로 옮기기(WAL은 네트워크 FS 미지원) |

## 11. 30초 진단 스크립트

문제가 생겼을 때 가장 먼저 돌려 볼 스크립트입니다. 열 개 숫자만 보면 원인의 절반은 좁혀집니다.

```python
import os, sqlite3

def diagnose(path):
    con = sqlite3.connect(path, timeout=3.0)
    print("sqlite_version :", sqlite3.sqlite_version)
    print("journal_mode   :", con.execute("PRAGMA journal_mode").fetchone()[0])
    print("busy_timeout   :", con.execute("PRAGMA busy_timeout").fetchone()[0], "ms")
    print("synchronous    :", con.execute("PRAGMA synchronous").fetchone()[0], "(2=FULL, 1=NORMAL)")
    print("page_size      :", con.execute("PRAGMA page_size").fetchone()[0])
    wal = path + "-wal"
    print("-wal 파일      :", os.path.getsize(wal) if os.path.exists(wal) else "없음")
    print("wal_checkpoint :", con.execute("PRAGMA wal_checkpoint(PASSIVE)").fetchone(),
          "(busy, log, checkpointed)")
    print("integrity_check:", con.execute("PRAGMA integrity_check").fetchone()[0])
    con.close()

diagnose("app.db")
```

읽는 방법은 간단합니다.

- `journal_mode`가 `delete`라면 WAL을 검토할 차례입니다.
- `busy_timeout`이 `0`이면 기다리지 않는 설정입니다.
- `wal_checkpoint`의 첫 숫자가 `1`이면 **누군가 읽기 트랜잭션을 오래 잡고 있다**는 신호입니다.
- `integrity_check`가 `ok`가 아니면 잠금 문제가 아니라 손상 문제이니 백업부터 뜨세요.

## 12. 정리: 순서대로 점검하기

`database is locked`를 만났을 때의 순서를 정리하면 이렇습니다.

1. **오류 코드를 본다.** `e.sqlite_errorname`이 `SQLITE_BUSY`인지 확인합니다.
2. **`busy_timeout`을 확인한다.** 0이면 기다리지 않는 설정입니다. 파이썬은 기본 5초입니다.
3. **트랜잭션이 길지 않은지 본다.** `commit()`을 빼먹은 연결, 루프 안에서 열어 둔 트랜잭션을 찾습니다.
4. **읽기와 쓰기가 섞였는지 본다.** 읽고 나서 같은 트랜잭션에서 쓰면 승격 문제가 됩니다. `BEGIN IMMEDIATE`로 바꿉니다.
5. **WAL을 켠다.** 읽기가 쓰기를 막는 구조 자체를 없앱니다. 단, 같은 호스트 안에서만.
6. **버전을 확인한다.** WAL을 여러 프로세스로 쓴다면 3.51.3 이상인지 봅니다.
7. **백업 방식을 바꾼다.** `-wal`을 빼고 복사하지 않습니다.

SQLite는 "서버가 필요 없다"는 장점이 동시성 설정을 대신 해 주지는 않는다는 점만 기억하면 됩니다. 설정 세 줄(`timeout`, `journal_mode=WAL`, `synchronous`)과 트랜잭션 경계 습관 하나로, 이 오류의 대부분은 사라집니다.

잠금이 사라지면 다음 관심사는 속도입니다. 인덱스를 어떻게 설계하고 실행 계획을 어떻게 읽는지는 [SQL 인덱스 설계와 EXPLAIN 분석](/database/sql-index-design-explain-guide/)에서 정리해 두었고, 이 데이터베이스를 API 뒤에 두는 방법은 [FastAPI REST API 만들기](/python/fastapi-rest-api-crud-guide/)에서 이어집니다.

읽어 주셔서 고맙습니다. 오늘 설정한 `PRAGMA` 세 줄이 내일의 오류 알림을 하나쯤 줄여 주길 바랍니다.

## 참고

- SQLite 공식 문서, Write-Ahead Logging: <https://www.sqlite.org/wal.html>
- SQLite 공식 문서, Register A Callback To Handle SQLITE_BUSY Errors: <https://www.sqlite.org/c3ref/busy_handler.html>
- SQLite 공식 문서, Set A Busy Timeout: <https://www.sqlite.org/c3ref/busy_timeout.html>
- SQLite 공식 문서, Download(최신 버전 확인): <https://www.sqlite.org/download.html>
