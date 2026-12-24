---
layout: single
title: "SQLite VACUUM과 무결성 점검"
excerpt: "SQLite VACUUM과 integrity_check로 크기 회수·손상 점검, auto_vacuum 설정까지 실측으로 정리했습니다."
classes: wide
toc: true
date: 2026-12-24 09:15:58 +0900
categories: [Database]
tags: [데이터베이스, SQL, 트러블슈팅]
---

> **한눈에 보기**
> 1. 행을 지워도 파일이 안 줄면 `PRAGMA freelist_count`로 빈 페이지 수를 확인하고, `VACUUM;` 한 번으로 파일을 새로 씁니다. (이 글 실측 4,575,232바이트 → 466,944바이트)
> 2. 상태 점검은 `PRAGMA quick_check;`(빠른 점검) → `PRAGMA integrity_check;`(정밀 점검) → `PRAGMA foreign_key_check;`(외래키 위반) 순서로 보고, 손상이 있으면 `.recover`로 긁어냅니다.
> 3. 원본은 건드리지 않고 정리된 사본·백업을 만들려면 `VACUUM INTO 'backup.db';`를 씁니다. 대상 파일이 이미 있으면 오류가 납니다.
> 4. 삭제할 때마다 파일이 줄어들길 바라면 `PRAGMA auto_vacuum = INCREMENTAL;`과 `VACUUM`을 같은 연결에서 실행해 모드를 바꾸고, `PRAGMA incremental_vacuum(50);`처럼 조금씩 회수합니다.

```text
SQLite 파일 정리·점검 흐름

  PRAGMA quick_check      매일/자주, O(N) 빠른 점검 ── ok가 아니면 즉시 백업·복구
        │
  PRAGMA integrity_check  주 1회/배포 전, 인덱스까지 정밀 점검
        │
  VACUUM INTO '백업.db'   원본 그대로, 최소 크기 스냅샷(열려 있는 DB도 안전)
        │
  VACUUM                  빈 페이지 회수, 파일 크기 축소(임시 공간 최대 2배)
```

안녕하세요! 오늘은 SQLite 파일이 슬그머니 불어나고, 어느 날 갑자기 `database disk image is malformed` 같은 무서운 문장을 만났을 때 무엇부터 해야 하는지 정리해 보겠습니다.

SQLite는 설정 없이 파일 하나로 끝나는 고마운 데이터베이스지만, 운영하다 보면 꼭 두 가지 질문을 만나게 됩니다. 하나는 "**지운 행이 분명히 많은데 파일은 왜 그대로 크지?**"이고, 다른 하나는 "**이 파일이 아직 멀쩡한지 어떻게 확인하고, 망가졌으면 어떻게 살리지?**"입니다. 오늘은 이 두 질문을 `VACUUM`과 `PRAGMA` 무결성 점검, `VACUUM INTO`, `.recover`로 하나씩 풀어 보겠습니다.

이 글의 모든 명령과 출력은 **SQLite 3.46.1 CLI와 파이썬 3.12.16 내장 sqlite3 모듈(3.46.1)** 로 리눅스에서 실제로 실행한 결과를 그대로 옮겼습니다. 예제 데이터는 모두 가상의 메모·고객 데이터입니다. 잠금과 WAL 동시성 문제는 [SQLite database is locked 해결](/database/sqlite-database-is-locked-wal-guide/) 편에서 따로 다뤘고, 이 글은 **파일 크기 회수·손상 진단·복구**에 집중합니다.

## 이 글의 실습 환경

- SQLite 명령줄 도구 3.46.1, 파이썬 3.12.16(내장 `sqlite3` 모듈의 SQLite 3.46.1)
- 리눅스, 로케일 `C.UTF-8`
- 아래 예제는 모두 빈 디렉터리에서 순서대로 실행한다고 생각하고 따라오시면 됩니다. 앞에서 만든 DB 파일을 뒤에서 그대로 다시 사용합니다.

```bash
sqlite3 --version | cut -d' ' -f1-2
python3 -c "import sqlite3; print('Python sqlite3 모듈 내장:', sqlite3.sqlite_version)"
```

```text
3.46.1 2024-08-13
Python sqlite3 모듈 내장: 3.46.1
```

## 1. DELETE해도 파일이 줄지 않는 이유

먼저 상황을 직접 만들어 보겠습니다. `notes` 테이블에 20,000행을 넣습니다. `printf('%-200s', ...)`로 본문을 200바이트 정도로 채워 파일이 몇 MB 되게 했습니다.

```bash
rm -f notes.db
sqlite3 notes.db <<'SQL'
CREATE TABLE notes(
  id    INTEGER PRIMARY KEY,
  title TEXT NOT NULL,
  body  TEXT NOT NULL
);
WITH RECURSIVE seq(n) AS (
  SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 20000
)
INSERT INTO notes(title, body)
SELECT 'note-' || n, printf('%-200s', 'body ' || n) FROM seq;
SQL
```

파일 크기와 페이지 수, 프리리스트를 봅니다.

```bash
stat -c 'bytes=%s' notes.db
sqlite3 notes.db "SELECT 'pages=' || (SELECT page_count FROM pragma_page_count) || ' freelist=' || (SELECT freelist_count FROM pragma_freelist_count) || ' rows=' || (SELECT count(*) FROM notes);"
```

```text
bytes=4575232
pages=1117 freelist=0 rows=20000
```

이제 18,000행(대부분)을 지웁니다. 그리고 다시 크기를 봅니다.

```bash
sqlite3 notes.db "DELETE FROM notes WHERE id > 2000;"
stat -c 'bytes=%s' notes.db
sqlite3 notes.db "SELECT 'pages=' || (SELECT page_count FROM pragma_page_count) || ' freelist=' || (SELECT freelist_count FROM pragma_freelist_count) || ' rows=' || (SELECT count(*) FROM notes);"
```

```text
bytes=4575232
pages=1117 freelist=1003 rows=2000
```

행은 2,000개로 줄었는데 **파일 크기는 1바이트도 줄지 않았고**, 대신 `freelist`가 0에서 1003으로 늘었습니다. 이제 `VACUUM`을 실행하고 같은 값을 봅니다.

```bash
sqlite3 notes.db "VACUUM;"
stat -c 'bytes=%s' notes.db
sqlite3 notes.db "SELECT 'pages=' || (SELECT page_count FROM pragma_page_count) || ' freelist=' || (SELECT freelist_count FROM pragma_freelist_count) || ' rows=' || (SELECT count(*) FROM notes);"
```

```text
bytes=466944
pages=114 freelist=0 rows=2000
```

숫자를 표로 정리하면 이렇습니다.

| 단계 | 파일 크기 | page_count | freelist_count | 행 수 |
|---|---:|---:|---:|---:|
| 20,000행 입력 직후 | 4,575,232 B | 1,117 | 0 | 20,000 |
| 18,000행 DELETE 직후 | 4,575,232 B | 1,117 | 1,003 | 2,000 |
| `VACUUM` 직후 | 466,944 B | 114 | 0 | 2,000 |

왜 이럴까요? SQLite는 데이터를 4,096바이트(page_size) 크기의 **페이지** 단위로 저장합니다. `DELETE`는 행이 있던 페이지를 파일에서 잘라내는 대신 "비어 있음"으로 표시해 **프리리스트(freelist)** 에 넣어 둡니다. 그 페이지들은 다음 `INSERT`가 재사용하므로 공간이 "낭비"되는 것은 아니지만, 그동안 파일 크기는 그대로입니다. 이번에는 1,117페이지 중 1,003페이지(약 89.8%)가 빈 페이지가 되었습니다.

`VACUUM`은 DB 전체를 임시 파일에 다시 써 넣고 원본을 덮어쓰는 방식으로, 흩어진 행을 앞쪽 페이지로 모으고 꼬리의 빈 페이지를 잘라냅니다. 그래서 페이지 수가 1,117에서 114로 줄고, 파일은 4.58MB에서 0.47MB(약 1/10)로 작아졌습니다. `freelist_count`는 **파일을 줄여야 할 신호**로 읽으면 됩니다.

> **실전 팁**: "지운 뒤 파일이 안 줄어요"라는 질문에는 먼저 `PRAGMA page_count;`와 `PRAGMA freelist_count;`를 물어보세요. freelist가 0에 가깝다면 VACUUM으로 얻을 것이 별로 없습니다.

## 2. VACUUM의 원리와 지켜야 할 것

공식 문서(lang_vacuum.html, 2025-07-12 갱신) 기준으로 `VACUUM`의 동작은 이렇습니다.

- DB 내용을 **임시 데이터베이스 파일**에 복사한 뒤 원본 파일을 그 내용으로 덮어씁니다. 임시 파일과 원본이 동시에 존재하므로 **원본 크기의 최대 2배에 해당하는 여유 디스크 공간**이 필요합니다.
- 지운 내용의 흔적도 함께 지워집니다. "삭제한 데이터를 복구하지 못하게" 하려는 목적이라면 `VACUUM` 또는 `PRAGMA secure_delete=ON`이 방법입니다.
- **열린 트랜잭션이 있는 연결에서는 실패**합니다. 커서를 닫지 않아 읽기 트랜잭션이 남아 있어도 마찬가지입니다.
- 명시적인 `INTEGER PRIMARY KEY`가 없는 테이블은 **ROWID가 바뀔 수 있습니다.** 다른 테이블이 rowid를 값으로 참조하고 있다면 `INTEGER PRIMARY KEY`를 두는 것이 안전합니다.
- WAL 모드에서도 `VACUUM`은 동작하지만, WAL 모드에서는 `page_size`를 바꾸는 용도로는 쓸 수 없습니다(공식 문서: WAL 모드에서는 `auto_vacuum` 속성만 바꿀 수 있음).

트랜잭션 안에서 실행하면 어떻게 되는지 직접 봅시다.

```bash
sqlite3 notes.db <<'SQL'
BEGIN;
VACUUM;
COMMIT;
SQL
echo "exit=$?"
```

```text
Runtime error near line 2: cannot VACUUM from within a transaction
exit=1
```

파이썬에서도 같은 오류가 `sqlite3.OperationalError`로 올라옵니다.

```bash
python3 - <<'PY'
import sqlite3
con = sqlite3.connect("notes.db")
con.execute("BEGIN")
try:
    con.execute("VACUUM")
except sqlite3.OperationalError as e:
    print(f"{type(e).__name__}: {e}")
con.rollback()
con.close()
PY
```

```text
OperationalError: cannot VACUUM from within a transaction
```

그래서 VACUUM은 **트랜잭션 밖에서, 다른 쓰기 작업이 없는 시간에** 실행해야 합니다. 다른 연결이 쓰기 잠금을 잡고 있으면 `database is locked`로 실패할 수 있고, 반대로 VACUUM이 도는 동안에는 다른 쓰기가 기다립니다. 서비스 중이라면 사용량이 적은 새벽 시간대에 짧게 실행하는 것이 좋습니다. 잠금·WAL 설정은 [SQLite database is locked 해결](/database/sqlite-database-is-locked-wal-guide/) 편을 참고하세요.

## 3. auto_vacuum: NONE·FULL·INCREMENTAL

`VACUUM`을 직접 돌리지 않아도 파일이 줄어들게 하는 설정이 `PRAGMA auto_vacuum`입니다. 값은 세 가지입니다.

- `0` / `NONE`: 기본값. 빈 페이지는 프리리스트에 남고 파일은 줄지 않습니다.
- `1` / `FULL`: 트랜잭션이 커밋될 때마다 빈 페이지를 파일 끝으로 옮기고 파일을 자릅니다. 삭제할 때마다 파일이 줄어듭니다.
- `2` / `INCREMENTAL`: auto-vacuum에 필요한 구조(포인터 맵)는 만들어 두지만 자동으로 자르지 않습니다. `PRAGMA incremental_vacuum(N);`을 실행할 때 N페이지씩 회수합니다.

세 모드를 같은 데이터·같은 조작으로 비교해 보겠습니다. 5,000행을 넣고 4,500행을 지웁니다.

```bash
rm -f av_none.db
sqlite3 av_none.db <<'SQL'
PRAGMA auto_vacuum;
CREATE TABLE t(id INTEGER PRIMARY KEY, body TEXT NOT NULL);
WITH RECURSIVE seq(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 5000)
INSERT INTO t(body) SELECT printf('%-200s', 'row ' || n) FROM seq;
SELECT 'before', (SELECT page_count FROM pragma_page_count), (SELECT freelist_count FROM pragma_freelist_count);
DELETE FROM t WHERE id > 500;
SELECT 'after_delete', (SELECT page_count FROM pragma_page_count), (SELECT freelist_count FROM pragma_freelist_count);
SQL
```

```text
0
before|266|0
after_delete|266|237
```

첫 줄 `0`은 기본값이 `NONE`이라는 뜻이고, 삭제 후에도 266페이지를 그대로 유지하며 freelist만 237로 늘었습니다. 이제 `FULL`로 만든 DB입니다.

```bash
rm -f av_full.db
sqlite3 av_full.db <<'SQL'
PRAGMA auto_vacuum = FULL;
CREATE TABLE t(id INTEGER PRIMARY KEY, body TEXT NOT NULL);
WITH RECURSIVE seq(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 5000)
INSERT INTO t(body) SELECT printf('%-200s', 'row ' || n) FROM seq;
SELECT 'before', (SELECT page_count FROM pragma_page_count), (SELECT freelist_count FROM pragma_freelist_count);
DELETE FROM t WHERE id > 500;
SELECT 'after_delete', (SELECT page_count FROM pragma_page_count), (SELECT freelist_count FROM pragma_freelist_count);
SQL
```

```text
before|267|0
after_delete|30|0
```

같은 `DELETE` 문인데 커밋과 동시에 267페이지에서 30페이지로 줄었고, freelist는 0입니다. `INCREMENTAL`은 어떨까요?

```bash
rm -f av_incr.db
sqlite3 av_incr.db <<'SQL'
PRAGMA auto_vacuum = INCREMENTAL;
CREATE TABLE t(id INTEGER PRIMARY KEY, body TEXT NOT NULL);
WITH RECURSIVE seq(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 5000)
INSERT INTO t(body) SELECT printf('%-200s', 'row ' || n) FROM seq;
SELECT 'before', (SELECT page_count FROM pragma_page_count), (SELECT freelist_count FROM pragma_freelist_count);
DELETE FROM t WHERE id > 500;
SELECT 'after_delete', (SELECT page_count FROM pragma_page_count), (SELECT freelist_count FROM pragma_freelist_count);
PRAGMA incremental_vacuum(50);
SELECT 'incremental_50', (SELECT page_count FROM pragma_page_count), (SELECT freelist_count FROM pragma_freelist_count);
PRAGMA incremental_vacuum;
SELECT 'incremental_all', (SELECT page_count FROM pragma_page_count), (SELECT freelist_count FROM pragma_freelist_count);
SQL
```

```text
before|267|0
after_delete|267|237
incremental_50|217|187
incremental_all|30|0
```

삭제 직후에는 `FULL`과 달리 267페이지 그대로이고, `PRAGMA incremental_vacuum(50)`을 실행하자 217페이지(freelist 187)로, 인자 없이 `PRAGMA incremental_vacuum;`을 실행하자 30페이지(freelist 0)로 줄었습니다. 인자를 생략하면 freelist 전체를 비웁니다.

세 모드를 표로 비교하면 이렇습니다.

| 모드 | 값 | 파일이 줄어드는 시점 | 추가 구조 | 어울리는 경우 |
|---|---|---|---|---|
| `NONE` | 0 | `VACUUM`을 직접 실행할 때만 | 없음 | 기본값, 평소엔 빈 페이지를 재사용 |
| `FULL` | 1 | 커밋할 때마다 자동 | 포인터 맵 1페이지 | 삭제가 잦고 파일 크기를 늘 작게 유지 |
| `INCREMENTAL` | 2 | `PRAGMA incremental_vacuum(N)`을 실행할 때 | 포인터 맵 1페이지 | 원하는 시점에 원하는 만큼 조금씩 회수 |

표의 "포인터 맵 1페이지"가 실제 숫자에도 보입니다. 같은 5,000행인데 `NONE`은 266페이지, `FULL`·`INCREMENTAL`은 267페이지로 1페이지 차이가 납니다. auto-vacuum은 페이지마다 "누가 나를 가리키는지"를 기록하는 포인터 맵을 저장해야 해서 그만큼 페이지가 더 필요합니다. 공식 문서는 auto-vacuum이 페이지를 옮기면서 **단편화를 오히려 심하게 만들 수 있고**, 부분적으로 채워진 페이지를 정리하는 `VACUUM`만큼 깔끔하게 모아 주지는 못한다고 설명합니다.

### 기존 DB에서 모드를 바꿀 때의 함정

`auto_vacuum`은 **테이블을 만들기 전에** 설정해야 저장됩니다. 이미 테이블이 있는 DB는 `PRAGMA auto_vacuum = ...`만 실행해서는 바뀌지 않고, 공식 문서대로 **`VACUUM`을 이어서 실행**해야 합니다. 그런데 실행 방식에 따라 결과가 달라서 직접 확인해 보았습니다.

```bash
rm -f av_trap.db
cp av_none.db av_trap.db
sqlite3 av_trap.db "PRAGMA auto_vacuum = INCREMENTAL; PRAGMA auto_vacuum;"
sqlite3 av_trap.db "PRAGMA auto_vacuum;"
sqlite3 av_trap.db "PRAGMA auto_vacuum = INCREMENTAL; VACUUM; PRAGMA auto_vacuum;"
```

```text
0
0
2
```

- 첫째 줄 `0`: `NONE`으로 만들어진 DB에 `INCREMENTAL`을 "설정"했지만, 그 연결에서 바로 다시 물어보면 아직 `0`입니다. 값은 `VACUUM`이 끝나야 DB 헤더에 반영됩니다.
- 둘째 줄 `0`: 설정만 하고 연결을 닫으면 **그 설정은 사라집니다.** 다음에 새 연결로 열면 여전히 `0`입니다.
- 셋째 줄 `2`: `PRAGMA auto_vacuum = INCREMENTAL;`과 `VACUUM;`을 **같은 실행(같은 연결)에서** 이어서 실행하니 `2`로 바뀌었습니다.

그래서 기존 DB의 모드를 바꿀 때는 반드시 아래처럼 한 번에 실행하세요.

```sql
PRAGMA auto_vacuum = INCREMENTAL;
VACUUM;
```

이때도 `VACUUM`이 도는 만큼 임시 공간과 잠금이 필요합니다. 그리고 `NONE`으로 되돌리는 것도 `VACUUM`이 필요합니다(공식 문서). 반대로 `FULL`과 `INCREMENTAL` 사이는 연결 단위로 언제든 바꿀 수 있다고 문서에 적혀 있습니다.

## 4. VACUUM INTO: 원본은 그대로, 정리된 사본·백업 만들기

"VACUUM을 돌리기 전에 백업부터"라는 말이 나오는 순간이 바로 `VACUUM INTO`의 쓰임새입니다. `VACUUM INTO '파일명'`은 원본을 건드리지 않고, **내용은 같지만 빈 페이지를 모아 최소 크기로 정리된 새 DB 파일**을 만듭니다. 백업 API와 달리 삭제한 내용의 흔적도 새 파일에는 남지 않습니다.

빈 페이지가 있는 DB(`live.db`)로 직접 해 보겠습니다.

```bash
rm -f live.db backup.db
sqlite3 live.db <<'SQL'
CREATE TABLE notes(
  id    INTEGER PRIMARY KEY,
  title TEXT NOT NULL,
  body  TEXT NOT NULL
);
WITH RECURSIVE seq(n) AS (
  SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 20000
)
INSERT INTO notes(title, body)
SELECT 'note-' || n, printf('%-200s', 'body ' || n) FROM seq;
DELETE FROM notes WHERE id > 2000;
SQL
```

```bash
stat -c 'original bytes=%s' live.db
sqlite3 live.db "VACUUM INTO 'backup.db';"
stat -c 'backup bytes=%s' backup.db
sqlite3 backup.db "SELECT 'pages=' || (SELECT page_count FROM pragma_page_count) || ' freelist=' || (SELECT freelist_count FROM pragma_freelist_count) || ' rows=' || (SELECT count(*) FROM notes);"
```

```text
original bytes=4575232
backup bytes=466944
pages=114 freelist=0 rows=2000
```

원본 `live.db`는 4,575,232바이트 그대로이고, 새로 만들어진 `backup.db`는 466,944바이트로 최소 크기이며 2,000행이 모두 들어 있습니다. 즉 "VACUUM 결과를 다른 파일로 받는" 셈입니다.

### 대상 파일이 이미 있으면 오류

공식 문서는 INTO 대상 파일이 **아직 없거나 빈 파일**이어야 한다고 명시합니다. 같은 파일명으로 다시 실행하면 이렇게 됩니다.

```bash
sqlite3 live.db "VACUUM INTO 'backup.db';"
echo "exit=$?"
```

```text
Error: stepping, output file already exists
exit=1
```

파이썬에서 문장을 실행할 때도 같은 `sqlite3.OperationalError`가 납니다. 이때 경로는 SQL 문자열에 직접 붙이지 말고 `?` 자리표시자로 넘길 수 있습니다.

```bash
python3 - <<'PY'
import sqlite3
con = sqlite3.connect("live.db")
try:
    con.execute("VACUUM INTO ?", ("backup.db",))
except sqlite3.OperationalError as e:
    print(f"{type(e).__name__}: {e}")
con.close()
PY
```

```text
OperationalError: output file already exists
```

반대로 **빈 파일**을 미리 만들어 두면 그 파일에 써 줍니다.

```bash
rm -f empty.db
touch empty.db
sqlite3 live.db "VACUUM INTO 'empty.db';"
echo "exit=$?"
stat -c 'empty->%s bytes' empty.db
```

```text
exit=0
empty->466944 bytes
```

그래서 백업 파일 이름에는 날짜·시각을 붙여 매번 새 파일이 되게 하는 것이 편합니다. 이 글 뒤쪽의 자동 점검 스크립트도 그렇게 만들었습니다.

### WAL 모드에서 "살아 있는 DB"의 스냅샷

WAL 모드에서는 최근 커밋이 `-wal` 파일에만 들어 있고 본 파일에는 아직 합쳐지지 않았을 수 있습니다. 이때 **본 파일만 복사하면 데이터가 비어 보입니다.** `VACUUM INTO`는 다른 연결이 열려 있어도 커밋된 내용까지 포함한 일관된 스냅샷을 만들어 줍니다.

```bash
rm -f wal.db wal.db-wal wal.db-shm wal_copy.db wal_into.db
python3 - <<'PY'
import shutil, sqlite3
con = sqlite3.connect("wal.db")
con.execute("PRAGMA journal_mode=WAL")
con.execute("CREATE TABLE t(id INTEGER PRIMARY KEY, v TEXT)")
con.executemany("INSERT INTO t(v) VALUES (?)", [(f"row {i}",) for i in range(1, 501)])
con.commit()
shutil.copy("wal.db", "wal_copy.db")             # 파일만 그대로 복사
con2 = sqlite3.connect("wal.db")
con2.execute("VACUUM INTO ?", ("wal_into.db",))  # 열려 있는 DB의 스냅샷
for label, path in [("plain copy  ", "wal_copy.db"), ("VACUUM INTO ", "wal_into.db")]:
    try:
        n = sqlite3.connect(path).execute("SELECT count(*) FROM t").fetchone()[0]
        print(label, "->", n, "rows")
    except sqlite3.DatabaseError as e:
        print(label, "->", type(e).__name__, e)
con2.close()
con.close()
PY
```

```text
plain copy   -> OperationalError no such table: t
VACUUM INTO  -> 500 rows
```

파일만 복사한 `wal_copy.db`는 테이블조차 보이지 않아(`no such table: t`) 500행을 잃었지만, `VACUUM INTO`로 만든 `wal_into.db`는 500행이 그대로 있습니다. WAL 파일을 포함해 복사하는 방법과 잠금 이야기는 [SQLite database is locked 해결](/database/sqlite-database-is-locked-wal-guide/) 편에서 더 다뤘습니다.

한 가지 주의할 점은, `VACUUM INTO`가 도중에 전원이 나가거나 강제 종료되면 **출력 파일이 미완성·손상 상태로 남을 수 있다**는 것입니다(공식 문서). 원본 `synchronous`가 `NORMAL` 또는 `FULL`이면 완료 직후 `fsync`하므로 완료 뒤에는 안전합니다. 백업 파일을 만든 뒤에는 다음 장의 `PRAGMA integrity_check`로 한 번 확인해 두면 더 좋습니다.

## 5. 무결성 점검 3종: integrity_check·quick_check·foreign_key_check

SQLite는 파일 상태를 확인하는 PRAGMA를 세 가지 제공합니다. 먼저 고객·주문 테이블과 인덱스가 있는 `app.db`를 만들어 정상 상태부터 확인하겠습니다.

```bash
rm -f app.db
sqlite3 app.db <<'SQL'
CREATE TABLE customers(
  id    INTEGER PRIMARY KEY,
  name  TEXT NOT NULL,
  email TEXT NOT NULL UNIQUE
);
CREATE TABLE orders(
  id          INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES customers(id),
  amount      INTEGER NOT NULL,
  memo        TEXT NOT NULL
);
CREATE INDEX idx_orders_customer ON orders(customer_id);
WITH RECURSIVE seq(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 1000)
INSERT INTO customers(name, email)
SELECT 'customer-' || n, 'user' || n || '@example.com' FROM seq;
WITH RECURSIVE seq(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 5000)
INSERT INTO orders(customer_id, amount, memo)
SELECT (n % 1000) + 1, (n * 7) % 50000, printf('%-120s', 'order memo ' || n) FROM seq;
SQL
```

```bash
echo "integrity_check: $(sqlite3 app.db 'PRAGMA integrity_check;')"
echo "quick_check: $(sqlite3 app.db 'PRAGMA quick_check;')"
echo "foreign_key_check rows: $(sqlite3 app.db 'PRAGMA foreign_key_check;' | wc -l)"
```

```text
integrity_check: ok
quick_check: ok
foreign_key_check rows: 0
```

정상이면 `integrity_check`와 `quick_check`는 각각 한 줄 `ok`를, `foreign_key_check`는 **아무 행도 출력하지 않습니다**(위반이 0건). 표로 차이를 정리하면 이렇습니다.

| PRAGMA | 무엇을 보나 | 못 잡는 것 | 비용 | 언제 쓰나 |
|---|---|---|---|---|
| `quick_check` | 페이지 구조, 레코드 형식, freelist, 중복 사용 페이지 등 | UNIQUE 제약, 인덱스와 테이블 내용 일치 | O(N), 빠름 | 매일 또는 자주 |
| `integrity_check` | 위 항목 전부 + UNIQUE·CHECK·NOT NULL 제약 + 인덱스와 테이블 내용 일치 | 외래키(REFERENCES) 위반 | O(N log N), 느림 | 주 1회, 배포 전, 복구 후 |
| `foreign_key_check` | REFERENCES 위반만 | 그 밖의 모든 손상 | 위반 행만 찾으면 됨 | 데이터 이관·복구 후, FK를 껐다 켠 경우 |

공식 문서(PRAGMA quick_check)는 `quick_check`가 `integrity_check`에서 **UNIQUE 제약 검사와 인덱스 내용-테이블 내용 일치 검사만 빼고** 나머지를 똑같이 본다고 설명합니다. 그래서 평소에는 `quick_check`로 빠르게 훑고, 의심되거나 중요한 시점(백업 직후, 복구 직후, 배포 전)에는 `integrity_check`를 돌리는 조합이 실용적입니다. `integrity_check`는 문제를 최대 N개(기본 100개)까지 보고한 뒤 멈추고, `integrity_check(N)`처럼 개수를 제한할 수 있습니다. `integrity_check(테이블명)`처럼 특정 테이블과 그 인덱스만 보는 **부분 점검**은 SQLite 3.33.0(2020-08-14)에 추가되었습니다.

```bash
sqlite3 app.db "PRAGMA integrity_check(orders);"
sqlite3 app.db "PRAGMA quick_check(customers);"
```

```text
ok
ok
```

### 외래키 위반은 foreign_key_check로 따로 본다

`PRAGMA integrity_check`는 **외래키 위반을 찾지 않습니다.** 공식 문서에도 "integrity_check does not find FOREIGN KEY errors. Use the PRAGMA foreign_key_check command"라고 못 박혀 있습니다. 일부러 외래키 위반을 하나 만들어 보겠습니다.

```bash
rm -f fk.db
sqlite3 fk.db <<'SQL'
PRAGMA foreign_keys = ON;
CREATE TABLE customers(id INTEGER PRIMARY KEY, name TEXT NOT NULL);
CREATE TABLE orders(
  id          INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES customers(id),
  amount      INTEGER NOT NULL
);
INSERT INTO customers VALUES (1, '고객 A'), (2, '고객 B');
INSERT INTO orders VALUES (1, 1, 1000), (2, 2, 2000), (3, 2, 3000);
PRAGMA foreign_keys = OFF;
INSERT INTO orders VALUES (4, 99, 4000);
PRAGMA foreign_keys = ON;
SQL
```

```bash
echo "integrity_check: $(sqlite3 fk.db 'PRAGMA integrity_check;')"
echo "foreign_key_check:"
sqlite3 fk.db "PRAGMA foreign_key_check;"
echo "foreign_key_check(orders):"
sqlite3 fk.db "PRAGMA foreign_key_check(orders);"
```

```text
integrity_check: ok
foreign_key_check:
orders|4|customers|0
foreign_key_check(orders):
orders|4|customers|0
```

`orders|4|customers|0`의 네 값은 차례로 **테이블(orders), rowid(4), 참조 대상(customers), 외래키 제약 번호(0)** 입니다. `integrity_check`는 `ok`를 출력하지만 `foreign_key_check`는 위반 행을 정확히 짚어 줍니다. 테이블명을 주면 그 테이블의 외래키만 봅니다.

참고로 SQLite의 외래키 **강제**(`PRAGMA foreign_keys=ON`)는 기본값이 OFF이고 **연결마다** 설정해야 합니다. 위반 행을 넣으려고 일부러 OFF로 바꾼 뒤 99번 고객을 참조하는 행을 넣었습니다. 다시 ON으로 켜고 넣으면 이렇게 거부됩니다.

```bash
sqlite3 fk.db <<'SQL'
PRAGMA foreign_keys = ON;
INSERT INTO orders VALUES (5, 99, 5000);
SQL
echo "exit=$?"
```

```text
Runtime error near line 2: FOREIGN KEY constraint failed (19)
exit=1
```

정리하면 이렇습니다. `foreign_keys=ON`은 "앞으로 **들어오는** 잘못된 행을 막는" 설정이고, `PRAGMA foreign_key_check`는 "**이미 들어 있는** 위반 행을 찾는" 점검입니다. 둘은 별개이므로, FK를 잠시 끄고 대량 작업을 했다면 반드시 `foreign_key_check`를 돌려야 합니다.

## 6. 손상은 이렇게 나타난다: 인덱스 손상과 테이블 손상

이제 DB 파일을 일부러 망가뜨려 보겠습니다. 실제 사고 원인은 정전 중 펌웨어 버그, 디스크 불량, 잘못된 파일 복사, 두 프로세스의 동시 쓰기 등 다양하지만(공식 문서 howtocorrupt.html 참고), 여기서는 파일의 정해진 바이트 하나를 뒤집는 방법으로 재현합니다. 이건 파일 손상을 재현하는 실습용이므로 절대 실제 데이터로는 하지 마세요.

### 인덱스 페이지만 손상된 경우

`app.db`의 39번 페이지는 `idx_orders_customer` 인덱스의 리프 페이지입니다(`dbstat`으로 확인). 이 페이지의 마지막 바이트 1비트만 뒤집습니다.

```bash
cp app.db corrupt_index.db
python3 - <<'PY'
page, offset = 39, 4094          # 39번 페이지(인덱스 리프)의 마지막 바이트
with open("corrupt_index.db", "r+b") as f:
    f.seek((page - 1) * 4096 + offset)
    b = f.read(1)
    f.seek(-1, 1)
    f.write(bytes([b[0] ^ 0x01]))
PY
echo "quick_check: $(sqlite3 corrupt_index.db 'PRAGMA quick_check;')"
echo "integrity_check:"
sqlite3 corrupt_index.db "PRAGMA integrity_check;"
echo "data query: $(sqlite3 corrupt_index.db 'SELECT count(*), sum(amount) FROM orders;')"
```

```text
quick_check: ok
integrity_check:
row 1000 missing from index idx_orders_customer
data query: 5000|87517500
```

재미있는 결과입니다. 인덱스 키 값이 조금 바뀌었는데도 **`quick_check`는 `ok`** 라고 합니다. `quick_check`는 인덱스 내용이 테이블과 맞는지 보지 않기 때문입니다. 반면 **`integrity_check`는 `row 1000 missing from index idx_orders_customer`를 보고** 합니다. 테이블 데이터 자체는 멀쩡해서 `SELECT count(*), sum(amount)`도 정상 값을 돌려줍니다.

이 경우처럼 **인덱스만 손상**되었다면 인덱스를 다시 만들면 됩니다.

```bash
cp corrupt_index.db fix_index.db
sqlite3 fix_index.db "REINDEX idx_orders_customer; PRAGMA integrity_check;"
```

```text
ok
```

`REINDEX`로 인덱스를 다시 만들자 `integrity_check`가 `ok`로 돌아왔습니다. `quick_check`가 `ok`라고 해도 안심하지 말고 주기적으로 `integrity_check`를 돌려야 하는 이유가 바로 이 실험입니다.

### 테이블 페이지가 손상된 경우

이번에는 24번 페이지(`orders` 테이블의 리프 페이지)에 있는 **셀 포인터** 하나를 뒤집습니다. 셀 포인터는 "이 행이 페이지 어디에 있는지"를 가리키는 값입니다.

```bash
cp app.db corrupt_table.db
python3 - <<'PY'
page, offset = 24, 20            # 24번 페이지(orders 테이블 리프)의 셀 포인터 하나
with open("corrupt_table.db", "r+b") as f:
    f.seek((page - 1) * 4096 + offset)
    b = f.read(1)
    f.seek(-1, 1)
    f.write(bytes([b[0] ^ 0xFF]))
PY
echo "sum(amount) query:"
sqlite3 corrupt_table.db "SELECT sum(amount) FROM orders;" 2>&1
echo "exit=$?"
echo "integrity_check:"
sqlite3 corrupt_table.db "PRAGMA integrity_check;"
```

```text
sum(amount) query:
Error: stepping, database disk image is malformed (11)
exit=11
integrity_check:
*** in database main ***
Tree 4 page 24 cell 6: Offset 62315 out of range 154..4092
database disk image is malformed
```

이번에는 조회 자체가 **`database disk image is malformed`** 로 실패합니다. 이 문구가 나오는 이유는 SQLite가 페이지의 셀 포인터가 가리키는 위치가 페이지 범위를 벗어나는 것을 발견했기 때문입니다. `integrity_check`는 어느 트리(여기서는 `Tree 4`)의 몇 번 페이지 몇 번째 셀이 깨졌는지까지 알려 줍니다. `quick_check`도 이번에는 같은 오류를 보고합니다.

파이썬에서는 이 오류가 `sqlite3.DatabaseError`로 오고, `sqlite_errorcode`/`sqlite_errorname`으로 숫자 코드와 이름도 볼 수 있습니다.

```bash
python3 - <<'PY'
import sqlite3
con = sqlite3.connect("corrupt_table.db")
try:
    con.execute("SELECT sum(amount) FROM orders").fetchall()
except sqlite3.DatabaseError as e:
    print(type(e).__name__, "|", e, "|", e.sqlite_errorcode, e.sqlite_errorname)
con.close()
PY
```

```text
DatabaseError | database disk image is malformed | 11 SQLITE_CORRUPT
```

`SQLITE_CORRUPT`는 코드 11입니다. 참고로 SQLite 명령줄 도구는 손상된 조회에서 **종료 코드 11**을 돌려주었고, `integrity_check`는 오류를 출력해도 종료 코드는 0이었습니다. 스크립트에서 점검 결과를 판정할 때는 종료 코드만 믿지 말고 **출력이 정확히 `ok`인지**를 확인해야 하는 이유입니다. 이 글 뒤쪽의 `db_maintenance.py`도 그렇게 판정합니다.

증상별로 무엇이 깨졌는지 정리하면 이렇습니다.

| 출력 | 의미 | 할 일 |
|---|---|---|
| `ok` | 점검 통과 | 다음 예정된 `integrity_check`까지 대기 |
| `row N missing from index X` | 테이블과 인덱스 내용 불일치 | `REINDEX X;` 후 `integrity_check` 재실행 |
| `*** in database main ***` + `Tree N page P cell C` | 해당 트리의 페이지 P, 셀 C가 구조적으로 깨짐 | 원본 복사본 보관 후 `.recover` |
| `database disk image is malformed` | 파일 구조 손상(`SQLITE_CORRUPT`, 코드 11) | 위와 같음. 원인 조사 전에는 원본 덮어쓰기 금지 |
| `no such table` (복사본에서) | WAL의 `-wal` 파일을 빼고 복사 | `VACUUM INTO` 또는 `backup` API 사용 |

## 7. 복구: .dump는 멈추고 .recover는 이어서 긁는다

손상된 `corrupt_table.db`로 `.dump`와 `.recover`를 각각 실행해 비교해 보겠습니다. 먼저 `.dump`입니다.

```bash
sqlite3 corrupt_table.db ".dump" > broken_dump.sql
echo "dump exit=$?"
echo "dumped orders INSERTs: $(grep -c '^INSERT INTO orders' broken_dump.sql)"
tail -n 2 broken_dump.sql
rm -f from_dump.db
sqlite3 from_dump.db < broken_dump.sql
echo "restored objects: $(sqlite3 from_dump.db 'SELECT count(*) FROM sqlite_schema;')"
```

```text
dump exit=0
dumped orders INSERTs: 4999
CREATE INDEX idx_orders_customer ON orders(customer_id);
ROLLBACK; -- due to errors
restored objects: 0
```

`.dump`는 SQL 인터페이스로 데이터를 읽습니다. 정상 행 4,999개를 INSERT 문으로 뽑아내다가 손상된 페이지에서 멈추고 `ROLLBACK; -- due to errors`를 마지막 줄에 남깁니다. 트랜잭션이 롤백되므로 이 파일을 복원해도 **아무 객체도 남지 않습니다**(restored objects: 0). 게다가 명령줄 종료 코드는 0이라 성공처럼 보입니다. 손상된 DB를 `.dump`로 백업하려는 시도는 위험합니다.

이제 `.recover`입니다.

```bash
rm -f recovered.db broken_recover.sql
sqlite3 corrupt_table.db ".recover" > broken_recover.sql
sqlite3 recovered.db < broken_recover.sql
echo "customers: $(sqlite3 recovered.db 'SELECT count(*) FROM customers;')"
echo "orders: $(sqlite3 recovered.db 'SELECT count(*) FROM orders;')"
echo "integrity_check: $(sqlite3 recovered.db 'PRAGMA integrity_check;')"
```

```text
customers: 1000
orders: 4976
integrity_check: ok
```

`.recover`는 SQL 인터페이스가 아니라 **페이지를 직접 훑어** 읽을 수 있는 데이터를 최대한 다시 조립합니다(공식 CLI 문서). 손상된 페이지에 있던 24행은 잃었지만 orders 5,000행 중 **4,976행**과 customers 1,000행을 되찾았고, 복구된 DB는 `integrity_check`를 통과합니다. 귀속할 테이블을 알 수 없는 행이 나오면 `lost_and_found` 테이블로 모아 주기 때문에, 복구 후에는 `sqlite_schema`에 그런 테이블이 생겼는지도 확인해 보세요.

### 손상 복구 순서

1. **원본 보관**: 손상된 DB와 `-wal`·`-shm`이 있으면 함께 복사해 둡니다. 그 상태에서 쓰기 작업을 하지 않습니다.
2. **점검**: 복사본에 `PRAGMA quick_check;`, `PRAGMA integrity_check;`를 실행해 손상 범위를 기록합니다.
3. **복구**: `sqlite3 broken.db ".recover" > recover.sql` 그리고 `sqlite3 new.db < recover.sql`을 실행합니다.
4. **검증**: 새 DB에 `PRAGMA integrity_check;`와 `PRAGMA foreign_key_check;`를 실행하고, 주요 테이블의 건수와 합계를 원본의 정상 시점 값과 비교합니다.
5. **전환**: 앱을 새 DB 파일로 돌리고, 원본은 원인 분석이 끝날 때까지 보관합니다.
6. **재발 방지**: `VACUUM INTO` 기반 정기 백업을 걸고, 원인(디스크 오류·정전·잘못된 복사 등)을 점검합니다.

`.recover`가 항상 만능은 아닙니다. 여러 페이지가 광범위하게 깨져 있으면 복구되는 양이 적을 수 있고, 외래키 관계가 끊긴 행이 `lost_and_found`로 빠질 수도 있습니다. 그래서 가장 좋은 복구 전략은 **미리 `VACUUM INTO`로 백업해 두는 것**입니다.

## 8. ANALYZE와 PRAGMA optimize

크기 정리(`VACUUM`)를 하면 페이지 배치가 바뀝니다. 그런데 쿼리 최적화기가 참고하는 통계(`sqlite_stat1`)도 함께 갱신해 두면 좋습니다. `ANALYZE;`가 통계를 만들고, `PRAGMA optimize;`는 필요할 때만 `ANALYZE`를 실행해 주는 편의 명령입니다.

```bash
rm -f an.db
cp app.db an.db
sqlite3 an.db "ANALYZE;"
sqlite3 an.db "SELECT tbl, idx, stat FROM sqlite_stat1 ORDER BY tbl, idx;"
sqlite3 an.db "VACUUM; SELECT count(*) FROM sqlite_stat1;"
```

```text
customers|sqlite_autoindex_customers_1|1000 1
orders|idx_orders_customer|5000 5
2
```

`sqlite_stat1`에는 테이블·인덱스별로 "전체 행 수와 인덱스 열의 평균 선택도"가 한 줄씩 저장됩니다. 여기서는 customers의 UNIQUE 인덱스(1,000행)와 `idx_orders_customer`(5,000행, 값이 1,000개 안팎이라 평균 5행)가 기록되었습니다. 이 통계 덕분에 SQLite는 무엇을 인덱스로 찾고 무엇을 훑을지 정합니다. 통계와 실행 계획 분석은 [SQL 인덱스 설계와 EXPLAIN 분석](/database/sql-index-design-explain-guide/) 편에서 더 다뤘습니다. `VACUUM` 뒤에도 `sqlite_stat1`이 그대로 2행 남아 있는 것을 확인했습니다.

`PRAGMA optimize`는 실제로 무엇을 할지 미리 보여 주는 디버그 모드(`PRAGMA optimize(-1);`, 마스크 0x00001)가 있습니다.

```bash
rm -f opt.db
cp app.db opt.db
echo "would run:"
sqlite3 opt.db "PRAGMA optimize(-1);"
sqlite3 opt.db "PRAGMA optimize;"
echo "stat1 rows: $(sqlite3 opt.db 'SELECT count(*) FROM sqlite_stat1;')"
```

```text
would run:
ANALYZE "main"."orders"
ANALYZE "main"."customers"
stat1 rows: 2
```

디버그 모드가 "orders와 customers를 ANALYZE하겠다"고 알려 주고, 뒤이은 `PRAGMA optimize;`가 실제로 통계를 2행 만들었습니다. 공식 문서의 권장 방식은 이렇습니다.

- **짧게 열고 닫는 연결**이라면 연결을 닫기 직전에 `PRAGMA optimize;` 한 번.
- **오래 열어 두는 연결**이라면 연결을 처음 열 때 `PRAGMA optimize=0x10002;`, 이후 주기적으로(하루 또는 시간마다) `PRAGMA optimize;`.
- 스키마 변경, 특히 `CREATE INDEX` 뒤에는 바로 `PRAGMA optimize;`.

`PRAGMA optimize`는 보통 거의 아무 일도 안 하고 매우 빠르지만, 필요하면 자체 분석 한도를 걸어 오래 걸리지 않게 `ANALYZE`를 실행합니다. `opt.db`에서처럼 통계가 아예 없거나 오래된 경우에만 실제로 `ANALYZE`가 돕니다. 그래서 "VACUUM 전후에 `PRAGMA optimize;` 한 줄"을 습관처럼 붙이면 비용 부담이 거의 없습니다.

## 9. 매일 자동 점검: 무결성 확인 → 백업 → 정리 스크립트

지금까지의 내용을 하나의 파이썬 스크립트로 묶어 보겠습니다. 점검(`quick_check`, `integrity_check`, `foreign_key_check`) → 필요하면 통계 갱신(`PRAGMA optimize`) → `VACUUM INTO` 백업 → 선택적으로 `VACUUM` 순서입니다. 손상이 발견되면 **백업을 중단하고 종료 코드 1**로 끝나게 했습니다.

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""SQLite 정기 점검: 무결성 확인 -> VACUUM INTO 백업 -> optimize -> (선택) VACUUM"""
import os
import sqlite3
import sys
from datetime import datetime


def flat(rows, limit=2):
    out = []
    for row in rows[:limit]:
        out.append(" ".join(str(col) for col in row).replace("\n", " "))
    return " | ".join(out)


def main():
    if len(sys.argv) < 2:
        print("사용법: python3 db_maintenance.py DB파일 [백업폴더] [--vacuum]")
        return 2
    db = sys.argv[1]
    args = [a for a in sys.argv[2:] if not a.startswith("--")]
    backup_dir = args[0] if args else "backups"
    stamp = os.environ.get("STAMP") or datetime.now().strftime("%Y%m%d-%H%M%S")

    con = sqlite3.connect(db)
    quick = con.execute("PRAGMA quick_check").fetchall()
    print("quick_check:", "ok" if quick == [("ok",)] else flat(quick))
    if quick != [("ok",)]:
        print("손상이 발견되어 백업을 중단합니다.")
        con.close()
        return 1

    full = con.execute("PRAGMA integrity_check").fetchall()
    print("integrity_check:", "ok" if full == [("ok",)] else flat(full))
    fk = con.execute("PRAGMA foreign_key_check").fetchall()
    print("foreign_key_check:", "위반 없음" if not fk else flat(fk))

    con.execute("PRAGMA optimize")              # 통계가 오래됐으면 ANALYZE 실행
    os.makedirs(backup_dir, exist_ok=True)
    out = os.path.join(backup_dir, "app-" + stamp + ".db")
    con.execute("VACUUM INTO ?", (out,))        # 원본은 그대로, 최소 크기 스냅샷
    con.close()
    print("backup:", out, os.path.getsize(out), "bytes")

    if "--vacuum" in sys.argv:
        before = os.path.getsize(db)
        con = sqlite3.connect(db)
        con.execute("VACUUM")
        con.close()
        print("vacuum:", before, "->", os.path.getsize(db), "bytes")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

`app.db`에서 주문 절반을 지워 빈 페이지가 있는 `maint.db`를 만들고, 스크립트를 실행해 보겠습니다. `STAMP`는 로그 파일명이 매번 달라지지 않도록 고정했지만, 실제 cron에서는 지정하지 않고 현재 시각을 쓰게 됩니다.

```bash
rm -f maint.db
cp app.db maint.db
sqlite3 maint.db "DELETE FROM orders WHERE id > 2500;"
```

```bash
rm -rf backups
STAMP=20261224-0300 python3 db_maintenance.py maint.db backups --vacuum
```

```text
quick_check: ok
integrity_check: ok
foreign_key_check: 위반 없음
backup: backups/app-20261224-0300.db 462848 bytes
vacuum: 835584 -> 462848 bytes
```

원본 835,584바이트였던 `maint.db`가 `VACUUM`으로 462,848바이트로 줄었고, 백업 파일은 그 전에 이미 같은 462,848바이트로 최소 크기였습니다(백업에는 `PRAGMA optimize`가 만든 통계까지 포함됨). 이제 손상된 DB에 같은 스크립트를 돌리면 어떻게 될까요?

```bash
rm -rf backups_broken
STAMP=20261224-0300 python3 db_maintenance.py corrupt_table.db backups_broken
echo "exit=$?"
echo "backup dir exists: $([ -d backups_broken ] && echo yes || echo no)"
```

```text
quick_check: *** in database main *** Tree 4 page 24 cell 6: Offset 62315 out of range 154..4092 | database disk image is malformed
손상이 발견되어 백업을 중단합니다.
exit=1
backup dir exists: no
```

`quick_check` 단계에서 손상을 알아채고 **백업 폴더를 만들지 않은 채** 종료 코드 1로 끝났습니다. 손상된 DB를 백업이라며 덮어 두는 사고를 막는 것이 목적입니다. 참고로 종료 코드 0이면 정상, 1이면 손상 발견, 2면 인자 오류입니다.

cron 등록은 이렇게 한 줄이면 됩니다.

```bash
# 매일 새벽 3시: 점검 -> 백업 -> 정리 (로그에 누적)
0 3 * * * cd /opt/db-maint && /usr/bin/python3 db_maintenance.py /srv/app/app.db /srv/backup/sqlite --vacuum >> /var/log/db-maint.log 2>&1
```

주의할 점은 `VACUUM`이 최대 원본 크기의 2배만큼 임시 공간을 쓰고 실행 중 쓰기를 잠근다는 것입니다. 서비스 중인 DB라면 사용량이 적은 시각에 돌리세요. 백업 폴더는 날짜별 파일이 쌓이므로 오래된 파일을 지우는 규칙(예: 14일 지난 것 삭제)도 함께 두면 좋습니다. 실행 권한이 없거나 파일을 읽기 전용으로 열었다면 `attempt to write a readonly database (8)`로 실패합니다.

## 10. 자주 겪는 오류와 해결

| 오류 문구 | 언제 나오나 | 해결 |
|---|---|---|
| `cannot VACUUM from within a transaction` | `BEGIN` 상태이거나 커서를 닫지 않아 트랜잭션이 열려 있을 때 | `COMMIT`·`ROLLBACK` 후, 또는 새 연결에서 실행 |
| `output file already exists` | `VACUUM INTO` 대상 파일이 이미 있을 때 | 날짜·시각을 붙인 새 파일명 사용, 또는 빈 파일·없는 경로 지정 |
| `database disk image is malformed` | 파일 구조 손상(`SQLITE_CORRUPT`, 코드 11) | 원본 복사본 보관 → `.recover` → `integrity_check` |
| `database is locked` | 다른 연결이 쓰기 잠금을 잡고 있을 때 | `busy_timeout` 설정, 트랜잭션을 짧게 (링크 참고) |
| `attempt to write a readonly database (8)` | DB 파일이나 디렉터리가 읽기 전용일 때 | 파일·디렉터리 권한 확인, 백업은 쓰기 가능한 경로로 |
| `FOREIGN KEY constraint failed (19)` | `foreign_keys=ON`에서 참조 대상이 없는 행을 넣을 때 | 참조 행 먼저 삽입, 기존 위반은 `PRAGMA foreign_key_check`로 확인 |
| `no such table: t` (복사본에서) | WAL 모드에서 `-wal` 파일을 빼고 복사했을 때 | `VACUUM INTO` 또는 백업 API 사용 |

## 마무리: 정기 점검 체크리스트

- [ ] 행을 지운 뒤 `PRAGMA freelist_count;`가 크면 `VACUUM;`을 계획한다(임시 공간 2배, 트랜잭션 밖, 쓰기 적은 시간).
- [ ] 삭제가 잦은 DB는 `auto_vacuum` 모드를 검토한다(기존 DB는 같은 연결에서 `PRAGMA auto_vacuum=...; VACUUM;`).
- [ ] 매일 `PRAGMA quick_check;`, 주 1회·배포 전·복구 후에는 `PRAGMA integrity_check;`를 돌린다.
- [ ] 외래키를 끄고 작업했다면 `PRAGMA foreign_key_check;`를 돌린다(FK 강제는 연결마다 ON).
- [ ] 백업은 파일 복사 대신 `VACUUM INTO '백업.db';`로 만들고, 만든 백업에 `integrity_check`를 한 번 돌린다.
- [ ] 손상이 의심되면 원본을 보관한 뒤 `.dump`가 아니라 `.recover`로 복구한다.
- [ ] 정리·백업 후에는 `PRAGMA optimize;`로 통계를 갱신한다.

SQLite는 파일 하나로 끝나는 만큼, 파일의 상태를 직접 챙겨 주는 습관이 중요합니다. 오늘 실측에서 본 것처럼 `quick_check`가 `ok`여도 인덱스가 어긋나 있을 수 있고, `.dump`는 종료 코드 0으로 조용히 실패할 수 있습니다. `freelist_count` 확인 → `VACUUM`, `integrity_check` → `VACUUM INTO` 백업 → `.recover`까지 한 줄씩 손에 익혀 두면, "파일이 왜 안 줄지"와 "망가졌을 때 어떻게 살릴지" 모두 당황하지 않고 처리할 수 있습니다. 잠금·WAL 동시성은 [SQLite database is locked 해결](/database/sqlite-database-is-locked-wal-guide/), 인덱스와 실행 계획은 [SQL 인덱스 설계와 EXPLAIN 분석](/database/sql-index-design-explain-guide/) 편을 이어서 보시면 좋습니다.
