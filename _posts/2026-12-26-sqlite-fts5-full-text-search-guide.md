---
layout: single
title: "SQLite FTS5 전문 검색 예제"
excerpt: "SQLite FTS5 전문 검색을 trigram 토크나이저와 bm25 정렬, snippet 하이라이트, 트리거 동기화까지 실측 예제로 정리했습니다."
classes: wide
toc: true
date: 2026-12-26 09:21:04 +0900
categories: [Database]
tags: [데이터베이스, SQL, 트러블슈팅]
---

> **한눈에 보기**
> 1. `CREATE VIRTUAL TABLE docs_fts USING fts5(title, body);`로 전문 검색용 가상 테이블을 만들고, `WHERE docs_fts MATCH '검색'`으로 찾습니다. `ORDER BY bm25(docs_fts)`가 관련도 순(값이 작을수록 더 잘 맞음)입니다.
> 2. 한국어 부분 검색은 `tokenize='trigram'`을 씁니다. 공백이 든 검색어는 큰따옴표로 감싸고(`MATCH '"전문 검색"'`), 두 글자 검색은 trigram이 못 찾으니 LIKE로 대체합니다.
> 3. 기존 테이블이 있으면 `content='posts', content_rowid='id'` 외부 콘텐츠 테이블로 만들고 INSERT·UPDATE·DELETE 트리거로 색인을 맞춥니다.
> 4. 색인이 어긋난 것 같으면 `VALUES('rebuild')`, 점검은 `INSERT INTO posts_fts(posts_fts, rank) VALUES('integrity-check', 1)`, 조각 정리는 `VALUES('optimize')`입니다.

```sql
-- ① trigram 토크나이저로 한국어 부분 검색용 FTS5 테이블 만들기
CREATE VIRTUAL TABLE docs_fts USING fts5(title, body, tokenize='trigram');

-- ② bm25 관련도 순 상위 5건과 주변 문장 스니펫
SELECT rowid, snippet(docs_fts, 1, '[', ']', '…', 8)
  FROM docs_fts WHERE docs_fts MATCH '"전문 검색"'
 ORDER BY bm25(docs_fts) LIMIT 5;

-- ③ 색인 점검과 조각 정리
INSERT INTO docs_fts(docs_fts, rank) VALUES('integrity-check', 1);
INSERT INTO docs_fts(docs_fts) VALUES('optimize');
```

위 코드는 이 글의 결론을 미리 보여 주는 요약입니다. 1장에서는 먼저 기본 토크나이저(unicode61)로 `docs_fts`를 만들고, 4장에서 한국어용 trigram 표 `docs_tri`를 따로 만듭니다.

```text
SQLite FTS5 전문 검색 흐름

  일반 테이블 docs ── content='docs', content_rowid='id' ──> FTS5 docs_fts
        │                                                       │
        │ INSERT / UPDATE / DELETE 트리거로 색인 동기화          │ WHERE docs_fts MATCH '검색'
        ▼                                                       ▼
   (원본 데이터는 한 벌만)                    ORDER BY bm25(docs_fts) → 관련도 순
                                              snippet() / highlight() → 미리보기 강조
```

안녕하세요! 오늘은 SQLite에서 **전문 검색(full-text search)**을 구현할 때 가장 먼저 떠오르는 `LIKE '%검색어%'`의 한계와, SQLite에 내장된 **FTS5** 가상 테이블로 검색을 바꾸는 방법을 정리해 보겠습니다.

게시판·메모 앱·문서 검색처럼 "본문에 이 단어가 들어간 글을 찾아 달라"는 요구는 생각보다 자주 나옵니다. `LIKE '%검색%'`는 한 줄이면 끝나지만 앞에 `%`가 붙는 순간 일반 B-Tree 인덱스를 쓸 수 없어서 **테이블 전체를 훑습니다.** 게다가 한국어에서는 "검색"을 찾았는데 본문에 "검색을"만 있으면 `LIKE`는 찾아 주지만, 단어 단위로 자르는 기본 토크나이저는 못 찾는 차이가 생깁니다. 이 글은 FTS5 테이블 만들기부터 `MATCH` 문법, `bm25()` 관련도 정렬, 한국어 trigram 토크나이저, 기존 테이블과 트리거로 동기화하기, 유지보수 명령까지 **실행한 그대로의 출력**과 함께 따라갑니다.

이 글의 모든 SQL과 파이썬 코드는 **SQLite 3.46.1 명령줄 도구와 파이썬 3.12.16 내장 `sqlite3` 모듈(같은 3.46.1)** 에서 리눅스로 직접 실행한 결과입니다. 예제 데이터는 모두 가상의 게시글 10건입니다. 잠금·WAL 문제는 [SQLite database is locked 해결](/database/sqlite-database-is-locked-wal-guide/), 파일 크기 정리와 손상 점검은 [SQLite VACUUM과 무결성 점검](/database/sqlite-vacuum-integrity-check-guide/), 인덱스와 실행 계획 기초는 [SQL 인덱스 설계와 EXPLAIN 분석](/database/sql-index-design-explain-guide/) 편에서 따로 다뤘고, 이 글은 **검색 기능**에 집중합니다.

## 이 글의 실습 환경

- SQLite 명령줄 도구 3.46.1, 파이썬 3.12.16(내장 `sqlite3` 모듈의 SQLite 3.46.1)
- 리눅스, 로케일 `C.UTF-8`
- 아래 예제는 빈 폴더에서 순서대로 실행한다고 생각하고 `docs.db` 파일 하나를 계속 씁니다.
- 배포판 패키지와 파이썬 내장 `sqlite3`에는 FTS5가 들어 있는 경우가 대부분입니다. 직접 컴파일한 SQLite라면 `ENABLE_FTS5` 옵션을 확인하세요.

```bash
sqlite3 --version | cut -d' ' -f1-2
python3 -c "import sqlite3; print('Python sqlite3 모듈 내장:', sqlite3.sqlite_version)"
sqlite3 :memory: "SELECT 'FTS5 사용 가능: ' || sqlite_compileoption_used('ENABLE_FTS5');"
```

```text
3.46.1 2024-08-13
Python sqlite3 모듈 내장: 3.46.1
FTS5 사용 가능: 1
```

## 1. LIKE '%검색어%'의 한계: 전체 스캔부터 확인하기

먼저 비교 대상부터 만들겠습니다. 가상의 IT 게시글 10건을 `docs` 테이블에 넣습니다.

```bash
rm -f docs.db
sqlite3 docs.db <<'SQL'
CREATE TABLE docs(
  id    INTEGER PRIMARY KEY,
  title TEXT NOT NULL,
  body  TEXT NOT NULL
);
INSERT INTO docs(id, title, body) VALUES
 (1, 'SQLite FTS5 전문 검색 입문', 'SQLite의 FTS5 가상 테이블로 전문 검색을 구현합니다. unicode61 토크나이저와 bm25 관련도 정렬을 설명합니다.'),
 (2, 'SQLite WAL 모드로 잠금 오류 해결', 'database is locked 오류는 WAL 모드와 busy_timeout 설정으로 해결합니다.'),
 (3, '파이썬 pathlib 파일 경로 다루기', 'pathlib의 Path 객체로 파일 경로를 조합하고 탐색하는 방법을 정리합니다.'),
 (4, 'SQLite FTS5 검색 성능 최적화', 'FTS5 검색 성능은 bm25 가중치와 trigram 토크나이저, optimize 명령으로 끌어올립니다.'),
 (5, 'SQLite FTS5 한국어 검색 함정', 'unicode61 토크나이저는 한국어 조사가 붙은 토큰을 분리하지 못합니다. trigram은 세 글자 이상만 색인합니다.'),
 (6, 'Docker 디스크 사용량 정리', 'docker system df로 사용량을 확인하고 prune 명령으로 이미지와 로그를 정리합니다.'),
 (7, 'Nginx 리버스 프록시 설정', 'Nginx로 리버스 프록시를 구성하고 Certbot으로 HTTPS 인증서를 적용합니다.'),
 (8, 'SQLite VACUUM과 무결성 점검', 'VACUUM으로 빈 페이지를 회수하고 integrity_check로 SQLite 파일 손상을 점검합니다.'),
 (9, '검색 엔진 색인 구조 비교', '전문 검색 색인은 역색인 구조로 단어 목록에서 문서 번호를 찾습니다.'),
 (10, 'SQLite 외부 콘텐츠 테이블 연동', 'FTS5 external content 테이블은 기존 테이블을 복사하지 않고 트리거로 색인을 동기화합니다.');
SQL
sqlite3 docs.db "SELECT 'rows=' || count(*) FROM docs;"
```

```text
rows=10
```

이제 `LIKE`로 검색해 보겠습니다.

```bash
echo "[LIKE '%전문 검색%']"
sqlite3 docs.db "SELECT id || ' | ' || title FROM docs WHERE body LIKE '%전문 검색%' ORDER BY id;"
echo "[LIKE '%검색%']"
sqlite3 docs.db "SELECT id || ' | ' || title FROM docs WHERE body LIKE '%검색%' ORDER BY id;"
echo "[실행 계획]"
sqlite3 docs.db "EXPLAIN QUERY PLAN SELECT id FROM docs WHERE body LIKE '%전문 검색%';"
```

```text
[LIKE '%전문 검색%']
1 | SQLite FTS5 전문 검색 입문
9 | 검색 엔진 색인 구조 비교
[LIKE '%검색%']
1 | SQLite FTS5 전문 검색 입문
4 | SQLite FTS5 검색 성능 최적화
9 | 검색 엔진 색인 구조 비교
[실행 계획]
QUERY PLAN
`--SCAN docs
```

`LIKE '%전문 검색%'`는 1번과 9번을 찾았지만 실행 계획은 `SCAN docs`입니다. **테이블 전체를 훑었다**는 뜻입니다. `LIKE` 패턴이 `%`로 시작하면 B-Tree 인덱스의 범위 검색을 쓸 수 없기 때문입니다. 문자열 중간 일치를 인덱스로 바꿀 수 없다는 점은 [SQL 인덱스 설계와 EXPLAIN 분석](/database/sql-index-design-explain-guide/) 편에서 본 그대로입니다.

그러면 FTS5입니다. 기존 `docs` 테이블을 복사하지 않고 `content='docs', content_rowid='id'`로 연결하는 **외부 콘텐츠 테이블**로 만든 뒤, `rebuild` 명령으로 이미 있던 10건을 색인에 넣습니다.

```bash
sqlite3 docs.db <<'SQL'
CREATE VIRTUAL TABLE docs_fts USING fts5(
  title, body,
  content='docs', content_rowid='id'
);
INSERT INTO docs_fts(docs_fts) VALUES('rebuild');
SELECT 'docs_fts count(*) = ' || count(*) FROM docs_fts;
SELECT name FROM sqlite_schema WHERE name LIKE 'docs_fts%' ORDER BY name;
SQL
```

```text
docs_fts count(*) = 10
docs_fts
docs_fts_config
docs_fts_data
docs_fts_docsize
docs_fts_idx
```

`docs_fts` 말고도 `_config`, `_data`, `_docsize`, `_idx`라는 **그림자(shadow) 테이블**이 함께 생겼습니다. FTS5 색인과 문서 크기 같은 내부 데이터가 여기에 들어갑니다.

이제 같은 검색을 `MATCH`로 해 봅니다.

```bash
sqlite3 docs.db "EXPLAIN QUERY PLAN SELECT rowid, title FROM docs_fts WHERE docs_fts MATCH '검색';"
sqlite3 docs.db "SELECT rowid || ' | ' || title FROM docs_fts WHERE docs_fts MATCH '검색' ORDER BY rowid;"
```

```text
QUERY PLAN
`--SCAN docs_fts VIRTUAL TABLE INDEX 0:M2
1 | SQLite FTS5 전문 검색 입문
4 | SQLite FTS5 검색 성능 최적화
5 | SQLite FTS5 한국어 검색 함정
9 | 검색 엔진 색인 구조 비교
```

실행 계획이 `SCAN docs_fts VIRTUAL TABLE INDEX 0:M2`로 바뀌었습니다. 줄에 `SCAN`이라는 단어가 있어도 **가상 테이블의 FTS5 색인(MATCH)** 을 탄 것입니다. 일반 테이블의 전체 스캔과는 다르니 오해하지 마세요.

규모가 커지면 차이가 더 분명해집니다. 20,000건의 가상 게시글(본문 80단어)을 만들고, 본문 한 컬럼에서 '전문 검색'을 찾는 시간을 30회 평균으로 쟀습니다. `dbstat`으로 원본 표와 두 색인의 크기도 함께 봤습니다.

```bash
python3 - <<'PY'
import os, random, sqlite3, time

DB = "bench.db"
if os.path.exists(DB):
    os.remove(DB)
con = sqlite3.connect(DB)
con.executescript("""
CREATE TABLE posts(id INTEGER PRIMARY KEY, title TEXT, body TEXT);
CREATE VIRTUAL TABLE fts_uni USING fts5(title, body, content='posts', content_rowid='id');
CREATE VIRTUAL TABLE fts_tri USING fts5(title, body, content='posts', content_rowid='id', tokenize='trigram');
""")
random.seed(7)
words = ("SQLite FTS5 전문 검색 색인 토크나이저 bm25 트리거 트랜잭션 잠금 WAL 테이블 쿼리 인덱스 성능 최적화 "
         "한국어 조사 구문 접두어 가중치 정렬 스니펫 하이라이트 파이썬 도커 리눅스 서버 보안 네트워크 데이터베이스 "
         "알고리즘 자료구조 컴퓨터 과학 블로그 운영 깃허브 액션 자동화 오류 해결 예제 사용법 가이드").split()
rows = []
for i in range(1, 20001):
    rows.append((i, " ".join(random.choice(words) for _ in range(4)),
                    " ".join(random.choice(words) for _ in range(80))))
con.executemany("INSERT INTO posts VALUES (?,?,?)", rows)
con.commit()
for t in ("fts_uni", "fts_tri"):
    con.execute(f"INSERT INTO {t}({t}) VALUES('rebuild')")
con.commit()

def bench(sql, params, n=30):
    con.execute(sql, params).fetchall()
    t0 = time.perf_counter()
    for _ in range(n):
        r = con.execute(sql, params).fetchall()
    return (time.perf_counter() - t0) / n * 1000, len(r)

print("[쿼리: 본문 1개 컬럼, 30회 평균 · 20,000행]")
for label, sql, params in [
    ("LIKE '%전문 검색%'", "SELECT id FROM posts WHERE body LIKE ?", ("%전문 검색%",)),
    ("unicode61 MATCH '전문 검색'", "SELECT rowid FROM fts_uni WHERE fts_uni MATCH ?", ('body:"전문 검색"',)),
    ("trigram MATCH '전문 검색'", "SELECT rowid FROM fts_tri WHERE fts_tri MATCH ?", ('body:"전문 검색"',)),
    ("trigram LIKE '%전문 검색%'", "SELECT rowid FROM fts_tri WHERE body LIKE ?", ("%전문 검색%",)),
]:
    ms, cnt = bench(sql, params)
    print(f"  {label:<30} {ms:7.2f} ms  ({cnt}행)")

sizes = {}
for name, pgsize in con.execute("SELECT name, sum(pgsize) FROM dbstat GROUP BY name"):
    group = "posts" if name == "posts" else ("unicode61" if name.startswith("fts_uni") else ("trigram" if name.startswith("fts_tri") else "기타"))
    sizes[group] = sizes.get(group, 0) + pgsize
print("[색인 크기 (dbstat)]")
print(f"  원본 posts {sizes['posts']:,} B · unicode61 색인 {sizes['unicode61']:,} B · trigram 색인 {sizes['trigram']:,} B ({sizes['trigram']/sizes['unicode61']:.1f}배)")
print(f"  파일 크기 {os.path.getsize(DB):,} B")
con.close()
PY
```

```text
[쿼리: 본문 1개 컬럼, 30회 평균 · 20,000행]
  LIKE '%전문 검색%'                   27.26 ms  (740행)
  unicode61 MATCH '전문 검색'           1.38 ms  (740행)
  trigram MATCH '전문 검색'             0.56 ms  (740행)
  trigram LIKE '%전문 검색%'            1.97 ms  (740행)
[색인 크기 (dbstat)]
  원본 posts 16,429,056 B · unicode61 색인 5,042,176 B · trigram 색인 24,793,088 B (4.9배)
  파일 크기 48,029,696 B
```

이 VM에서 LIKE는 20ms대 후반, unicode61 MATCH는 1ms대, trigram MATCH는 0.5~0.6ms 수준이었습니다. 같은 740행을 찾는 데 약 20~50배 차이로, 행이 늘수록 격차는 더 벌어집니다. 대신 색인 크기는 unicode61이 약 5.0MB, trigram이 약 24.8MB로 **trigram이 약 4.9배** 큽니다. 절대 시간은 디스크와 CPU에 따라 달라지니 비율 위주로 봐 주세요. 속도를 얻는 대신 저장 공간을 내는 맞바꿈입니다.

## 2. MATCH 기본 검색: 단어·구문·AND/OR/NOT·접두어·NEAR·컬럼 지정

`MATCH`에 넘기는 문자열은 일반 SQL 문자열이 아니라 **FTS5만의 질의 문법**입니다. 자주 쓰는 형태만 정리하면 이렇습니다.

| 형태 | 예 | 뜻 |
|---|---|---|
| 단어 | `검색` | 토큰과 정확히 같은 단어 |
| 구문 | `"전문 검색"` | 두 토큰이 붙어서 순서대로 나타남 |
| 암묵적 AND | `검색 bm25` | 띄어 쓰면 AND (`검색 AND bm25`와 같음) |
| OR / NOT | `검색 OR trigram`, `검색 NOT sqlite` | 이진 논리 연산자 |
| 접두어 | `VACUUM*`, `한국*` | `*`가 붙은 마지막 토큰의 앞부분과 일치 |
| NEAR | `NEAR(bm25 trigram, 1)` | 두 구문 사이 토큰이 N개 이하 (생략하면 10) |
| 컬럼 지정 | `title:검색`, `body:검색` | 지정한 컬럼에서만 |
| 컬럼 제외 | `- {title} : 검색` | 지정한 컬럼을 빼고 |
| 컬럼 첫 토큰 | `^SQLite` | 컬럼의 첫 토큰 위치에 있어야 함 |

이 형태들을 `docs_fts`에서 직접 돌려 보겠습니다. 결과는 문서 번호(rowid) 목록입니다.

```bash
python3 - <<'PY'
import sqlite3

con = sqlite3.connect("docs.db")
QUERIES = [
    ("단어", "검색"),
    ("구문", '"전문 검색"'),
    ("암묵적 AND", "검색 bm25"),
    ("OR", "검색 OR trigram"),
    ("NOT", "검색 NOT sqlite"),
    ("접두어", "VACUUM*"),
    ("접두어 없는 단어(불일치)", "vacuum"),
    ("접두어(한국어)", "한국*"),
    ("NEAR 1칸", "NEAR(bm25 trigram, 1)"),
    ("NEAR 0칸", "NEAR(bm25 trigram, 0)"),
    ("컬럼 지정", "title:검색"),
    ("컬럼 지정(body)", "body:검색"),
    ("컬럼 조합", "title:검색 NOT body:검색"),
    ("컬럼 제외", "- {title} : 검색"),
    ("컬럼 첫 토큰", "^SQLite"),
    ("구문+AND", '"SQLite FTS5"'),
    ("암묵적 AND 2", "SQLite FTS5"),
]
for label, q in QUERIES:
    hits = [r[0] for r in con.execute(
        "SELECT rowid FROM docs_fts WHERE docs_fts MATCH ? ORDER BY rowid", (q,))]
    print(f"{q:<26} -> {hits}   ({label})")
con.close()
PY
```

```text
검색                         -> [1, 4, 5, 9]   (단어)
"전문 검색"                    -> [1, 9]   (구문)
검색 bm25                    -> [1, 4]   (암묵적 AND)
검색 OR trigram              -> [1, 4, 5, 9]   (OR)
검색 NOT sqlite              -> [9]   (NOT)
VACUUM*                    -> [8]   (접두어)
vacuum                     -> []   (접두어 없는 단어(불일치))
한국*                        -> [5]   (접두어(한국어))
NEAR(bm25 trigram, 1)      -> [4]   (NEAR 1칸)
NEAR(bm25 trigram, 0)      -> []   (NEAR 0칸)
title:검색                   -> [1, 4, 5, 9]   (컬럼 지정)
body:검색                    -> [4, 9]   (컬럼 지정(body))
title:검색 NOT body:검색       -> [1, 5]   (컬럼 조합)
- {title} : 검색             -> [4, 9]   (컬럼 제외)
^SQLite                    -> [1, 2, 4, 5, 8, 10]   (컬럼 첫 토큰)
"SQLite FTS5"              -> [1, 4, 5]   (구문+AND)
SQLite FTS5                -> [1, 4, 5, 10]   (암묵적 AND 2)
```

출력을 몇 줄 읽어 보면 규칙이 보입니다.

- `VACUUM*`은 8번을 찾았는데 `vacuum`은 아무것도 못 찾았습니다. 8번 제목이 'SQLite VACUUM과 무결성 점검'이라 토큰이 `vacuum과`로 붙어 있기 때문입니다. 이 조사 문제는 4장에서 자세히 다룹니다.
- `NEAR(bm25 trigram, 1)`은 4번만 찾고 `NEAR(..., 0)`은 못 찾습니다. 4번 본문의 'bm25 가중치와 trigram'은 두 단어 사이에 토큰이 하나 끼어 있기 때문입니다.
- `title:검색 NOT body:검색`은 제목에만 '검색'이 있는 1, 5번을 돌려줍니다. `- {title} : 검색`은 제목을 빼고 본문에서만 찾아 4, 9번입니다.
- `SQLite FTS5`처럼 띄어 쓰면 AND로 동작해 두 단어가 모두 있는 10번까지 나오고, `"SQLite FTS5"`처럼 구문으로 묶으면 1, 4, 5번만 나옵니다.
- `NOT`은 `검색 NOT sqlite`처럼 앞에 피연산자가 있어야 합니다. `AND NOT` 형태는 문법 오류입니다(8장).

## 3. bm25 관련도 정렬과 highlight·snippet

검색 결과가 여러 개면 "더 잘 맞는 글"을 위로 올려야 합니다. FTS5의 기본 관련도 함수가 `bm25()`입니다. 공식 문서의 설명대로 **값이 작을수록(더 음수일수록) 더 잘 맞는 문서**입니다. 보통 BM25 점수는 클수록 좋은데, FTS5는 기본 정렬이 오름차순(ASC)이라 미리 -1을 곱해 둔 것입니다. 그래서 `ORDER BY bm25(테이블)`만 쓰면 좋은 순서가 됩니다.

```bash
python3 - <<'PY'
import sqlite3

con = sqlite3.connect("docs.db")
def rows(sql, params=()):
    return con.execute(sql, params).fetchall()

print("[ORDER BY bm25(docs_fts)  — 기본 ASC]")
for id_, title, score in rows("""
    SELECT d.id, d.title, bm25(docs_fts)
    FROM docs_fts JOIN docs AS d ON d.id = docs_fts.rowid
    WHERE docs_fts MATCH '검색'
    ORDER BY bm25(docs_fts)
"""):
    print(f"  id={id_:<2} score={score: .4f}  {title}")

print("[ORDER BY bm25(docs_fts) DESC — 거꾸로(흔한 실수)]")
print("  ", [r[0] for r in rows("""
    SELECT d.id FROM docs_fts JOIN docs AS d ON d.id = docs_fts.rowid
    WHERE docs_fts MATCH '검색' ORDER BY bm25(docs_fts) DESC
""")])

print("[ORDER BY rank — rank 컬럼은 기본적으로 bm25()]")
for id_, score in rows("""
    SELECT d.id, rank FROM docs_fts JOIN docs AS d ON d.id = docs_fts.rowid
    WHERE docs_fts MATCH '검색' ORDER BY rank
"""):
    print(f"  id={id_:<2} rank={score: .4f}")

print("[컬럼 가중치: bm25(docs_fts, 5.0, 1.0) — title에 5배]")
for id_, score in rows("""
    SELECT d.id, bm25(docs_fts, 5.0, 1.0)
    FROM docs_fts JOIN docs AS d ON d.id = docs_fts.rowid
    WHERE docs_fts MATCH '검색'
    ORDER BY bm25(docs_fts, 5.0, 1.0)
"""):
    print(f"  id={id_:<2} score={score: .4f}")

con.execute("INSERT INTO docs_fts(docs_fts, rank) VALUES('rank', 'bm25(5.0, 1.0)')")
print("[rank 설정 후 ORDER BY rank]")
print("  ", [(r[0], round(r[1], 4)) for r in rows("""
    SELECT d.id, rank FROM docs_fts JOIN docs AS d ON d.id = docs_fts.rowid
    WHERE docs_fts MATCH '검색' ORDER BY rank
""")])
con.execute("INSERT INTO docs_fts(docs_fts, rank) VALUES('rank', 'bm25()')")
con.close()
PY
```

```text
[ORDER BY bm25(docs_fts)  — 기본 ASC]
  id=4  score=-0.5075  SQLite FTS5 검색 성능 최적화
  id=9  score=-0.5075  검색 엔진 색인 구조 비교
  id=1  score=-0.3420  SQLite FTS5 전문 검색 입문
  id=5  score=-0.3420  SQLite FTS5 한국어 검색 함정
[ORDER BY bm25(docs_fts) DESC — 거꾸로(흔한 실수)]
   [1, 5, 4, 9]
[ORDER BY rank — rank 컬럼은 기본적으로 bm25()]
  id=4  rank=-0.5075
  id=9  rank=-0.5075
  id=1  rank=-0.3420
  id=5  rank=-0.3420
[컬럼 가중치: bm25(docs_fts, 5.0, 1.0) — title에 5배]
  id=4  score=-0.6753
  id=9  score=-0.6753
  id=1  score=-0.6354
  id=5  score=-0.6354
[rank 설정 후 ORDER BY rank]
   [(4, -0.6753), (9, -0.6753), (1, -0.6354), (5, -0.6354)]
```

- `ORDER BY bm25(docs_fts)`가 기본 ASC 정렬로 4, 9, 1, 5번 순입니다. `DESC`를 붙이면 [1, 5, 4, 9]로 **거꾸로** 나옵니다. 많이 하는 실수입니다.
- `rank` 컬럼은 기본적으로 `bm25()`와 같은 값입니다. `ORDER BY rank`도 같은 순서입니다.
- `bm25(테이블, 5.0, 1.0)`처럼 테이블 이름 뒤 숫자는 **왼쪽 컬럼부터 차례대로 주는 가중치**입니다. 여기서는 `title`에 5배, `body`에 1배를 줬습니다. 점수가 -0.5075에서 -0.6753처럼 더 커졌습니다(절댓값이 커짐).
- `INSERT INTO docs_fts(docs_fts, rank) VALUES('rank', 'bm25(5.0, 1.0)')`로 기본 rank 식을 바꿔 둘 수도 있습니다. 설정한 뒤 `ORDER BY rank`가 가중치 순서를 따릅니다. 같은 연결에서 `'bm25()'`로 되돌렸습니다.

검색 결과 미리보기에는 `highlight()`와 `snippet()`을 씁니다. 두 함수 모두 테이블 이름을 첫 인자로 받는 **보조 함수**라 `MATCH` 쿼리 안에서만 의미가 있습니다.

```bash
python3 - <<'PY'
import sqlite3

con = sqlite3.connect("docs.db")
print("[highlight(제목 컬럼 0): MATCH 'sqlite AND 검색']")
for (title,) in con.execute("""
    SELECT highlight(docs_fts, 0, '<b>', '</b>')
    FROM docs_fts WHERE docs_fts MATCH 'sqlite AND 검색' ORDER BY rowid
"""):
    print("  ", title)
print("[highlight(본문 컬럼 1): MATCH '\"전문 검색\"']")
for id_, body in con.execute("""
    SELECT d.id, highlight(docs_fts, 1, '<b>', '</b>')
    FROM docs_fts JOIN docs AS d ON d.id = docs_fts.rowid
    WHERE docs_fts MATCH '"전문 검색"' ORDER BY d.id
"""):
    print(f"  id={id_} {body}")
print("[snippet(본문 1, '…', 8토큰): MATCH '검색', bm25 순]")
for id_, snip in con.execute("""
    SELECT d.id, snippet(docs_fts, 1, '[', ']', '…', 8)
    FROM docs_fts JOIN docs AS d ON d.id = docs_fts.rowid
    WHERE docs_fts MATCH '검색' ORDER BY bm25(docs_fts)
"""):
    print(f"  id={id_} {snip}")
print("[snippet(자동 컬럼 -1): MATCH '한국어']")
for row in con.execute("""
    SELECT rowid, snippet(docs_fts, -1, '[', ']', '...', 5)
    FROM docs_fts WHERE docs_fts MATCH '한국어'
"""):
    print("  ", row)
con.close()
PY
```

```text
[highlight(제목 컬럼 0): MATCH 'sqlite AND 검색']
   <b>SQLite</b> FTS5 전문 <b>검색</b> 입문
   <b>SQLite</b> FTS5 <b>검색</b> 성능 최적화
   <b>SQLite</b> FTS5 한국어 <b>검색</b> 함정
[highlight(본문 컬럼 1): MATCH '"전문 검색"']
  id=1 SQLite의 FTS5 가상 테이블로 전문 검색을 구현합니다. unicode61 토크나이저와 bm25 관련도 정렬을 설명합니다.
  id=9 <b>전문 검색</b> 색인은 역색인 구조로 단어 목록에서 문서 번호를 찾습니다.
[snippet(본문 1, '…', 8토큰): MATCH '검색', bm25 순]
  id=4 FTS5 [검색] 성능은 bm25 가중치와 trigram 토크나이저, optimize…
  id=9 전문 [검색] 색인은 역색인 구조로 단어 목록에서 문서…
  id=1 SQLite의 FTS5 가상 테이블로 전문 검색을 구현합니다. unicode61…
  id=5 unicode61 토크나이저는 한국어 조사가 붙은 토큰을 분리하지 못합니다…
[snippet(자동 컬럼 -1): MATCH '한국어']
   (5, 'unicode61 토크나이저는 [한국어] 조사가 붙은...')
```

- `highlight(docs_fts, 컬럼번호, 앞표시, 뒤표시)`는 **컬럼 전체**에 표시를 끼워 돌려줍니다. 컬럼 번호는 왼쪽부터 0입니다.
- `snippet(docs_fts, 컬럼번호, 앞표시, 뒤표시, 말줄임, 토큰수)`는 **짧은 조각**을 잘라 내고 앞뒤에 말줄임을 붙입니다. 컬럼 번호에 `-1`을 주면 맞은 컬럼을 자동으로 고릅니다. 토큰 수는 1~64입니다.
- 본문 1번은 `"전문 검색"`이 **제목**에서 맞은 것이라 본문 컬럼을 `highlight`해도 표시가 없습니다. 맞은 컬럼을 지정해야 강조가 보입니다.
- `snippet`의 '토큰 수'는 그 표의 토크나이저가 자른 토큰 기준입니다. unicode61에서는 공백으로 나뉜 단어(한국어는 조사가 붙은 덩어리)이고, trigram에서는 3글자 토큰이라 같은 숫자여도 잘리는 길이가 훨씬 짧아집니다.

참고로 `MATCH` 없이 부르면 결과가 이렇게 됩니다.

```bash
python3 - <<'PY'
import sqlite3

con = sqlite3.connect("docs.db")
print("rank (MATCH 없음)     :", con.execute("SELECT rowid, rank FROM docs_fts LIMIT 2").fetchall())
print("bm25() (MATCH 없음)   :", con.execute("SELECT bm25(docs_fts) FROM docs_fts LIMIT 2").fetchall())
print("highlight (MATCH 없음):", con.execute("SELECT highlight(docs_fts, 0, '<b>', '</b>') FROM docs_fts LIMIT 1").fetchall())
con.close()
PY
```

```text
rank (MATCH 없음)     : [(1, None), (2, None)]
bm25() (MATCH 없음)   : [(-0.0,), (-0.0,)]
highlight (MATCH 없음): [('SQLite FTS5 전문 검색 입문',)]
```

`rank`는 NULL, `bm25()`는 -0.0, `highlight()`는 표시 없이 원문 그대로입니다. 관련도 정렬과 강조는 **같은 쿼리 안에서 `MATCH` 조건과 함께** 써야 합니다.

## 4. 한국어 검색의 핵심 함정: unicode61과 trigram 토크나이저

### unicode61은 '검색을'과 '검색'을 다른 단어로 본다

FTS5 기본 토크나이저는 `unicode61`입니다. 공백과 문장부호를 구분자로 보고, 한글 음절을 토큰 문자로 취급합니다. 즉 `검색을`처럼 조사가 붙은 말은 통째로 한 토큰이 됩니다. 색인에 실제로 어떤 토큰이 들어갔는지는 `fts5vocab` 가상 테이블로 직접 볼 수 있습니다.

```bash
sqlite3 docs.db <<'SQL'
CREATE VIRTUAL TABLE docs_v USING fts5vocab(docs_fts, 'row');
SELECT 'term=' || term || '  문서=' || doc || '  횟수=' || cnt
FROM docs_v
WHERE term LIKE '검색%' OR term LIKE 'sqlite%' OR term = '전문'
ORDER BY term;
SQL
sqlite3 docs.db "SELECT 'body:검색   -> ' || ifnull(group_concat(rowid, ','), '(없음)') FROM (SELECT rowid FROM docs_fts WHERE docs_fts MATCH 'body:검색' ORDER BY rowid);"
sqlite3 docs.db "SELECT 'body:검색*  -> ' || group_concat(rowid, ',') FROM (SELECT rowid FROM docs_fts WHERE docs_fts MATCH 'body:검색*' ORDER BY rowid);"
sqlite3 docs.db "SELECT 'LIKE %검색% -> ' || group_concat(id, ',') FROM (SELECT id FROM docs WHERE body LIKE '%검색%' ORDER BY id);"
```

```text
term=sqlite  문서=6  횟수=7
term=sqlite의  문서=1  횟수=1
term=검색  문서=4  횟수=6
term=검색을  문서=1  횟수=1
body:검색   -> 4,9
body:검색*  -> 1,4,9
LIKE %검색% -> 1,4,9
```

`sqlite`와 `sqlite의`, `검색`과 `검색을`이 각각 별개 토큰으로 들어 있습니다. 그래서 본문에서 `body:검색`은 4, 9번만 찾고, 접두어를 붙인 `body:검색*`은 1, 4, 9번을 찾습니다. 1번 본문의 '검색을'이 `body:검색`에는 걸리지 않았기 때문입니다. `LIKE '%검색%'`은 1, 4, 9번을 모두 찾았으니, 같은 검색어인데 결과가 달라지는 것입니다.

검색어에 `*`를 붙이면 "이 글자로 시작하는 토큰"이 되어 `body:검색*`처럼 조사가 붙은 `검색을`도 찾을 수 있습니다. 다만 검색어마다 `*`를 붙여야 하고, 활용에 따라 어간 자체가 바뀌는 말은 접두어로도 찾기 어렵습니다. 게다가 `검색`처럼 짧은 한국어 단어는 trigram에서도 3글자 미만이라 못 찾으니, 두 방법 모두 일장일단이 있습니다.

### trigram 토크나이저: 3글자 이상 부분 일치

한국어 부분 검색을 위해 FTS5가 제공하는 것이 **`trigram` 토크나이저**입니다. 공식 문서 그대로 "연속된 세 문자를 하나의 토큰으로" 취급해 일반적인 **부분 문자열 검색**을 지원합니다. 같은 `docs` 테이블로 trigram 색인을 만들어 보겠습니다.

```bash
sqlite3 docs.db <<'SQL'
CREATE VIRTUAL TABLE docs_tri USING fts5(
  title, body,
  content='docs', content_rowid='id',
  tokenize='trigram'
);
INSERT INTO docs_tri(docs_tri) VALUES('rebuild');
CREATE VIRTUAL TABLE docs_tri_v USING fts5vocab(docs_tri, 'row');
SELECT 'unicode61 고유 토큰 ' || (SELECT count(*) FROM docs_v)
    || '개 / trigram 고유 토큰 ' || (SELECT count(*) FROM docs_tri_v) || '개';
SQL
```

```text
unicode61 고유 토큰 124개 / trigram 고유 토큰 506개
```

같은 10건인데 unicode61은 고유 토큰이 124개, trigram은 506개입니다. 글자 3개씩 겹치게 잘라 색인하기 때문에 당연히 크기가 큽니다. 이제 같은 검색어들이 어떻게 달라지는지 보겠습니다.

```bash
python3 - <<'PY'
import sqlite3

con = sqlite3.connect("docs.db")
for q in ['전문 검색', '"전문 검색"', '"검색"', '"검색을"', '"전문검색"',
          '"SQLite"', '"sqlite"', '"SQL"', '"SQLi"', 'title:"전문 검색"',
          '"전문 검색" AND "SQLite"', '"전문 검색" NOT "VACUUM"', '"세 글자"']:
    hits = [r[0] for r in con.execute(
        "SELECT rowid FROM docs_tri WHERE docs_tri MATCH ? ORDER BY rowid", (q,))]
    print(f"{q:<30} -> {hits}")
con.close()
PY
```

```text
전문 검색                          -> []
"전문 검색"                        -> [1, 9]
"검색"                           -> []
"검색을"                          -> [1]
"전문검색"                         -> []
"SQLite"                       -> [1, 2, 4, 5, 8, 10]
"sqlite"                       -> [1, 2, 4, 5, 8, 10]
"SQL"                          -> [1, 2, 4, 5, 8, 10]
"SQLi"                         -> [1, 2, 4, 5, 8, 10]
title:"전문 검색"                  -> [1]
"전문 검색" AND "SQLite"           -> [1]
"전문 검색" NOT "VACUUM"           -> [1, 9]
"세 글자"                         -> [5]
```

출력에서 꼭 기억할 점이 있습니다.

- 따옴표 없는 `전문 검색`은 **빈 결과**입니다. FTS5 질의 문법에서 공백은 AND라서 `전문`(2글자)과 `검색`(2글자) 두 구문으로 나뉘는데, trigram은 **3글자 미만 구문을 색인하지 못하기 때문**입니다. 공백이 든 검색어는 반드시 큰따옴표로 감싸 `"전문 검색"`처럼 한 구문으로 넘겨야 합니다.
- `"검색"`(2글자)도 빈 결과입니다. `"검색을"`(3글자)은 1번을 찾습니다. **trigram은 세 글자 이상부터** 동작합니다.
- `"전문검색"`은 빈 결과입니다. 띄어쓰기도 글자 그대로 비교하기 때문입니다. 띄어쓰기가 다르면 못 찾습니다.
- 대소문자는 기본으로 무시합니다(`"SQLite"`와 `"sqlite"`가 같은 결과). `"SQL"`, `"SQLi"`처럼 3글자면 토큰 경계와 상관없이 부분 일치합니다.
- `title:"전문 검색"`처럼 컬럼 지정, `AND`·`NOT` 같은 논리 연산자도 그대로 쓸 수 있습니다(3글자 이상 구문에만).

trigram 표는 `MATCH` 말고 `LIKE`·`GLOB`에서도 색인을 씁니다.

```bash
sqlite3 docs.db "EXPLAIN QUERY PLAN SELECT rowid FROM docs_tri WHERE body LIKE '%전문 검색%';"
sqlite3 docs.db "SELECT 'LIKE %전문 검색% -> ' || group_concat(rowid, ',') FROM (SELECT rowid FROM docs_tri WHERE body LIKE '%전문 검색%' ORDER BY rowid);"
sqlite3 docs.db "EXPLAIN QUERY PLAN SELECT rowid FROM docs_tri WHERE body GLOB '*전문 검색*';"
sqlite3 docs.db "SELECT 'LIKE %검색% -> ' || group_concat(rowid, ',') FROM (SELECT rowid FROM docs_tri WHERE body LIKE '%검색%' ORDER BY rowid);"
sqlite3 docs.db "SELECT 'GLOB *검색* -> ' || group_concat(rowid, ',') FROM (SELECT rowid FROM docs_tri WHERE body GLOB '*검색*' ORDER BY rowid);"
```

```text
QUERY PLAN
`--SCAN docs_tri VIRTUAL TABLE INDEX 0:L1
LIKE %전문 검색% -> 1,9
QUERY PLAN
`--SCAN docs_tri VIRTUAL TABLE INDEX 0:G1
LIKE %검색% -> 1,4,9
GLOB *검색* -> 1,4,9
```

`body LIKE '%전문 검색%'`의 실행 계획이 `VIRTUAL TABLE INDEX 0:L1`, `GLOB`은 `G1`입니다. 일반 테이블이었다면 전체 스캔(`SCAN`)이었을 텐데 trigram 색인을 탔습니다. 다만 공식 문서의 설명처럼 **3글자 미만 패턴은 색인을 타지 못하고 전체 스캔으로 떨어집니다.** 결과는 맞지만 느립니다. 그래서 뒤의 파이썬 예제(7장)는 두 글자 이하는 `LIKE`, 세 글자 이상은 `MATCH`로 나눠 보냅니다.

### 대소문자 구분과 `case_sensitive`

```bash
rm -f case.db
python3 - <<'PY'
import sqlite3

con = sqlite3.connect("case.db")
con.executescript("""
CREATE TABLE t(id INTEGER PRIMARY KEY, body TEXT);
INSERT INTO t VALUES (1, 'SQLite FTS5'), (2, 'sqlite fts5'), (3, 'SQLite');
CREATE VIRTUAL TABLE t_ci USING fts5(body, content='t', content_rowid='id', tokenize='trigram');
CREATE VIRTUAL TABLE t_cs USING fts5(body, content='t', content_rowid='id', tokenize='trigram case_sensitive 1');
INSERT INTO t_ci(t_ci) VALUES('rebuild');
INSERT INTO t_cs(t_cs) VALUES('rebuild');
""")
def ids(sql, params=()):
    return [r[0] for r in con.execute(sql, params)]
print("[기본 trigram (case_sensitive 0)]")
print('  MATCH "sqlite" ->', ids("SELECT rowid FROM t_ci WHERE t_ci MATCH ?", ('"sqlite"',)),
      ' MATCH "SQLite" ->', ids("SELECT rowid FROM t_ci WHERE t_ci MATCH ?", ('"SQLite"',)))
print("  LIKE '%SQLite%' ->", ids("SELECT rowid FROM t_ci WHERE body LIKE '%SQLite%'"),
      "| EQP:", con.execute("EXPLAIN QUERY PLAN SELECT rowid FROM t_ci WHERE body LIKE '%SQLite%'").fetchall()[0][3])
print("  GLOB '*SQLite*' ->", ids("SELECT rowid FROM t_ci WHERE body GLOB '*SQLite*'"),
      "| EQP:", con.execute("EXPLAIN QUERY PLAN SELECT rowid FROM t_ci WHERE body GLOB '*SQLite*'").fetchall()[0][3])
print("[case_sensitive 1]")
print('  MATCH "sqlite" ->', ids("SELECT rowid FROM t_cs WHERE t_cs MATCH ?", ('"sqlite"',)),
      ' MATCH "SQLite" ->', ids("SELECT rowid FROM t_cs WHERE t_cs MATCH ?", ('"SQLite"',)))
print('  MATCH "FTS5" ->', ids("SELECT rowid FROM t_cs WHERE t_cs MATCH ?", ('"FTS5"',)),
      ' MATCH "fts5" ->', ids("SELECT rowid FROM t_cs WHERE t_cs MATCH ?", ('"fts5"',)))
print("  LIKE '%SQLite%' ->", ids("SELECT rowid FROM t_cs WHERE body LIKE '%SQLite%'"),
      "| EQP:", con.execute("EXPLAIN QUERY PLAN SELECT rowid FROM t_cs WHERE body LIKE '%SQLite%'").fetchall()[0][3])
print("  GLOB '*SQLite*' ->", ids("SELECT rowid FROM t_cs WHERE body GLOB '*SQLite*'"),
      "| EQP:", con.execute("EXPLAIN QUERY PLAN SELECT rowid FROM t_cs WHERE body GLOB '*SQLite*'").fetchall()[0][3])
try:
    con.execute("CREATE VIRTUAL TABLE bad USING fts5(body, tokenize='trigram case_sensitive 1 remove_diacritics 1')")
except sqlite3.OperationalError as e:
    print("  case_sensitive 1 + remove_diacritics 1 ->", type(e).__name__ + ":", e)
con.close()
PY
```

```text
[기본 trigram (case_sensitive 0)]
  MATCH "sqlite" -> [1, 2, 3]  MATCH "SQLite" -> [1, 2, 3]
  LIKE '%SQLite%' -> [1, 2, 3] | EQP: SCAN t_ci VIRTUAL TABLE INDEX 0:L0
  GLOB '*SQLite*' -> [1, 3] | EQP: SCAN t_ci VIRTUAL TABLE INDEX 0:G0
[case_sensitive 1]
  MATCH "sqlite" -> [2]  MATCH "SQLite" -> [1, 3]
  MATCH "FTS5" -> [1]  MATCH "fts5" -> [2]
  LIKE '%SQLite%' -> [1, 2, 3] | EQP: SCAN t_cs VIRTUAL TABLE INDEX 0:
  GLOB '*SQLite*' -> [1, 3] | EQP: SCAN t_cs VIRTUAL TABLE INDEX 0:G0
  case_sensitive 1 + remove_diacritics 1 -> OperationalError: error in tokenizer constructor
```

- 기본 trigram(`case_sensitive 0`)은 `MATCH "sqlite"`와 `"SQLite"`가 같은 결과를 돌려줍니다. `LIKE`와 `GLOB` 모두 색인을 탑니다(`L0`, `G0`).
- `tokenize='trigram case_sensitive 1'`을 주면 `"sqlite"`는 2번만, `"SQLite"`는 1, 3번만 찾습니다. 대신 공식 문서대로 **`LIKE`는 색인을 못 타고**(계획에 `L0`이 없음) `GLOB`만 `G0`으로 색인을 탑니다. 대소문자를 구분해야 하면 `LIKE` 대신 `GLOB`이나 `MATCH`를 쓰세요.
- `case_sensitive 1`과 `remove_diacritics 1`을 같이 주면 오류(`error in tokenizer constructor`)가 납니다. 둘을 동시에 켤 수 없다는 공식 문서의 제약입니다.

### NFC/NFD 정규화 함정

같은 글자라도 한글을 '조합형(NFC)'인 `전문`(2글자)으로 저장하느냐 '분해형(NFD)'인 `ㅈㅓㅁㅜㄴ`(6글자)으로 저장하느냐에 따라 저장 길이와 색인이 달라집니다.

```bash
python3 - <<'PY'
import sqlite3, unicodedata

con = sqlite3.connect(":memory:")
con.executescript("""
CREATE TABLE docs(id INTEGER PRIMARY KEY, title TEXT, body TEXT);
CREATE VIRTUAL TABLE docs_tri USING fts5(title, body, content='docs', content_rowid='id', tokenize='trigram');
CREATE VIRTUAL TABLE docs_fts USING fts5(title, body, content='docs', content_rowid='id');
""")
nfc = unicodedata.normalize("NFC", "전문 검색 NFC 본문입니다.")
nfd = unicodedata.normalize("NFD", "전문 검색 NFD 본문입니다.")
q_nfc = unicodedata.normalize("NFC", "전문 검색")
q_nfd = unicodedata.normalize("NFD", "전문 검색")
con.execute("INSERT INTO docs VALUES (1, 'NFC', ?), (2, 'NFD', ?)", (nfc, nfd))
con.executescript("INSERT INTO docs_tri(docs_tri) VALUES('rebuild'); INSERT INTO docs_fts(docs_fts) VALUES('rebuild');")
print("NFC 문자열 길이:", len(nfc), "| NFD 문자열 길이:", len(nfd))
for tbl in ("docs_tri", "docs_fts"):
    a = [r[0] for r in con.execute(f"SELECT rowid FROM {tbl} WHERE {tbl} MATCH ? ORDER BY rowid", (f'"{q_nfc}"',))]
    b = [r[0] for r in con.execute(f"SELECT rowid FROM {tbl} WHERE {tbl} MATCH ? ORDER BY rowid", (f'"{q_nfd}"',))]
    print(f"{tbl:9} NFC 검색어 -> {a}  NFD 검색어 -> {b}")
con.close()
PY
```

```text
NFC 문자열 길이: 16 | NFD 문자열 길이: 32
docs_tri  NFC 검색어 -> [1]  NFD 검색어 -> [2]
docs_fts  NFC 검색어 -> [1]  NFD 검색어 -> [2]
```

NFC 16글자짜리 문장이 NFD로는 32글자가 됐고, trigram·unicode61 모두 **NFC 검색어는 1번만, NFD 검색어는 2번만** 찾았습니다. 서로 교차해서는 찾지 못합니다. macOS 파일명이나 일부 편집기가 NFD를 쓰므로, 검색할 텍스트를 저장하기 전에 파이썬이라면 `unicodedata.normalize("NFC", text)`로 맞추는 것이 안전합니다.

### unicode61과 trigram, 무엇을 고를까

| 항목 | unicode61 (기본) | trigram |
|---|---|---|
| 자르는 단위 | 공백·문장부호로 나뉜 단어 | 모든 연속 3글자 |
| 부분 문자열 일치 | 접두어 `단어*`만 가능 | 3글자 이상이면 가능 |
| 한국어 조사 | 조사가 붙으면 다른 토큰 | 글자 단위라 영향 없음 |
| 2글자 검색 | 토큰이 일치하면 가능 | 불가(0행) |
| 색인 크기 (20,000건 실측) | 5,042,176 B | 24,793,088 B (약 4.9배) |
| LIKE / GLOB 색인 | 불가 | 기본은 둘 다, `case_sensitive 1`은 GLOB만 |
| 어울리는 일 | 영어·단어 단위 검색, bm25 | 한국어 부분 검색 |

한국어 검색이 핵심이라면 trigram이 현실적인 답입니다. 대신 2글자 검색은 별도로 보완해야 합니다(7장의 LIKE 대체). 영어 위주이거나 단어 단위 질의(`VACUUM*`, `NEAR(...)`)가 중요하면 기본 unicode61이 크기와 품질 면에서 유리합니다.

## 5. 외부 콘텐츠 테이블과 트리거로 기존 테이블과 동기화

1장에서 `docs_fts`를 만들 때 이미 `content='docs', content_rowid='id'`를 썼습니다. 이 **외부 콘텐츠 테이블(external content table)** 은 문서 원본을 따로 복사하지 않고, 값을 읽을 때 `content`로 지정한 테이블에서 `content_rowid`(여기서는 `id`)로 찾아옵니다. 원본 데이터를 한 벌만 유지하니 저장 공간이 절약되고, 원본을 고치면 FTS5가 그 내용을 그대로 보여 줍니다.

다만 **색인을 원본 테이블과 맞춰 주는 일은 사용자 몫**입니다. 공식 문서가 소개하는 표준 방법이 트리거입니다. 게시글 표 `posts`(작성자·작성일은 색인하지 않고 제목·본문만 색인)에 INSERT·DELETE·UPDATE 트리거를 붙여 보겠습니다.

```bash
rm -f posts.db
sqlite3 posts.db <<'SQL'
CREATE TABLE posts(
  id         INTEGER PRIMARY KEY,
  title      TEXT NOT NULL,
  body       TEXT NOT NULL,
  author     TEXT NOT NULL,
  created_at TEXT NOT NULL
);
CREATE VIRTUAL TABLE posts_fts USING fts5(
  title, body,
  content='posts', content_rowid='id',
  tokenize='trigram'
);
CREATE TRIGGER posts_ai AFTER INSERT ON posts BEGIN
  INSERT INTO posts_fts(rowid, title, body) VALUES (new.id, new.title, new.body);
END;
CREATE TRIGGER posts_ad AFTER DELETE ON posts BEGIN
  INSERT INTO posts_fts(posts_fts, rowid, title, body)
  VALUES ('delete', old.id, old.title, old.body);
END;
CREATE TRIGGER posts_au AFTER UPDATE ON posts BEGIN
  INSERT INTO posts_fts(posts_fts, rowid, title, body)
  VALUES ('delete', old.id, old.title, old.body);
  INSERT INTO posts_fts(rowid, title, body)
  VALUES (new.id, new.title, new.body);
END;
INSERT INTO posts(id, title, body, author, created_at) VALUES
 (1, 'SQLite FTS5 전문 검색 입문', 'FTS5 가상 테이블로 전문 검색을 구현합니다.', '작성자A', '2026-12-20'),
 (2, 'SQLite WAL 모드로 잠금 오류 해결', 'database is locked 오류를 WAL로 해결합니다.', '작성자A', '2026-12-21'),
 (3, '파이썬 pathlib 파일 경로', 'Path 객체로 파일 경로를 다룹니다.', '작성자B', '2026-12-22');
SELECT type || ' ' || name FROM sqlite_schema
WHERE tbl_name IN ('posts', 'posts_fts') AND type IN ('table', 'trigger')
ORDER BY type DESC, name;
SQL
```

```text
trigger posts_ad
trigger posts_ai
trigger posts_au
table posts
table posts_fts
```

- `posts_ai`(AFTER INSERT): 새 행을 `posts_fts`에 넣습니다.
- `posts_ad`(AFTER DELETE): `INSERT INTO posts_fts(posts_fts, rowid, title, body) VALUES('delete', ...)` — FTS5의 특수 'delete' 명령으로 옛 토큰을 색인에서 뺍니다. 공식 문서의 표준 트리거 예시가 이 형태입니다.
- `posts_au`(AFTER UPDATE): 옛 값으로 'delete'를 실행한 뒤 새 값으로 다시 넣습니다.

이제 행을 넣고, 고치고, 지우면서 색인이 따라오는지 확인하겠습니다.

```bash
echo "[INSERT 직후] 작은따옴표 안의 큰따옴표 구문으로 검색"
sqlite3 posts.db "SELECT '전문 검색 -> ' || group_concat(rowid, ',') FROM (SELECT rowid FROM posts_fts WHERE posts_fts MATCH '\"전문 검색\"' ORDER BY rowid);"
sqlite3 posts.db "SELECT '잠금 오류 -> ' || group_concat(rowid, ',') FROM (SELECT rowid FROM posts_fts WHERE posts_fts MATCH '\"잠금 오류\"' ORDER BY rowid);"
echo "[UPDATE 후] 글 2 제목을 'SQLite WAL과 busy_timeout 잠금 해결'로 수정"
sqlite3 posts.db "UPDATE posts SET title = 'SQLite WAL과 busy_timeout 잠금 해결' WHERE id = 2;"
sqlite3 posts.db "SELECT '잠금 오류 -> ' || ifnull(group_concat(rowid, ','), '(없음)') FROM (SELECT rowid FROM posts_fts WHERE posts_fts MATCH '\"잠금 오류\"' ORDER BY rowid);"
sqlite3 posts.db "SELECT 'busy_timeout -> ' || group_concat(rowid, ',') FROM (SELECT rowid FROM posts_fts WHERE posts_fts MATCH '\"busy_timeout\"' ORDER BY rowid);"
echo "[DELETE 후] 글 3 삭제"
sqlite3 posts.db "DELETE FROM posts WHERE id = 3;"
sqlite3 posts.db "SELECT 'pathlib -> ' || ifnull(group_concat(rowid, ','), '(없음)') FROM (SELECT rowid FROM posts_fts WHERE posts_fts MATCH '\"pathlib\"' ORDER BY rowid);"
echo "[점검]"
sqlite3 posts.db "INSERT INTO posts_fts(posts_fts) VALUES('integrity-check');" && echo "integrity-check: ok"
sqlite3 posts.db "INSERT INTO posts_fts(posts_fts, rank) VALUES('integrity-check', 1);" && echo "integrity-check(rank=1): ok"
```

```text
[INSERT 직후] 작은따옴표 안의 큰따옴표 구문으로 검색
전문 검색 -> 1
잠금 오류 -> 2
[UPDATE 후] 글 2 제목을 'SQLite WAL과 busy_timeout 잠금 해결'로 수정
잠금 오류 -> (없음)
busy_timeout -> 2
[DELETE 후] 글 3 삭제
pathlib -> (없음)
[점검]
integrity-check: ok
integrity-check(rank=1): ok
```

INSERT 직후 '전문 검색'은 1번, '잠금 오류'는 2번에서 검색됐습니다. 2번 제목을 'SQLite WAL과 busy_timeout 잠금 해결'로 바꾸자 옛 구문 '잠금 오류'는 없어지고 새 제목의 `busy_timeout`이 2번에서 검색됩니다. 3번을 지우자 `pathlib`이 사라졌습니다. 마지막 `integrity-check` 두 줄이 모두 통과했습니다.

### 트리거를 빠뜨리면? — 색인에만 남는 유령 행

트리거 없이 원본만 지우면 어떻게 되는지 직접 봅니다.

```bash
rm -f drift.db
sqlite3 drift.db <<'SQL'
CREATE TABLE posts(id INTEGER PRIMARY KEY, title TEXT, body TEXT);
INSERT INTO posts VALUES
 (1, 'SQLite FTS5 전문 검색', '전문 검색을 구현합니다.'),
 (2, 'Docker 디스크 정리', 'prune 명령으로 정리합니다.');
CREATE VIRTUAL TABLE posts_fts USING fts5(title, body, content='posts', content_rowid='id');
INSERT INTO posts_fts(posts_fts) VALUES('rebuild');
DELETE FROM posts WHERE id = 1;
SQL
echo "[트리거 없이 글 1을 지운 뒤]"
sqlite3 drift.db "SELECT 'MATCH 전문 -> ' || ifnull(group_concat(rowid, ','), '(없음)') FROM (SELECT rowid FROM posts_fts WHERE posts_fts MATCH '전문');"
sqlite3 drift.db "SELECT 'content와 JOIN -> ' || ifnull(group_concat(id, ','), '(없음)') FROM (SELECT p.id FROM posts_fts JOIN posts AS p ON p.id = posts_fts.rowid WHERE posts_fts MATCH '전문');"
sqlite3 drift.db "INSERT INTO posts_fts(posts_fts) VALUES('integrity-check');" && echo "integrity-check(기본): ok"
sqlite3 drift.db "INSERT INTO posts_fts(posts_fts, rank) VALUES('integrity-check', 1);" 2>&1
echo "exit=$?"
sqlite3 drift.db "INSERT INTO posts_fts(posts_fts) VALUES('rebuild');"
sqlite3 drift.db "SELECT 'rebuild 후 MATCH 전문 -> ' || ifnull(group_concat(rowid, ','), '(없음)') FROM (SELECT rowid FROM posts_fts WHERE posts_fts MATCH '전문');"
sqlite3 drift.db "INSERT INTO posts_fts(posts_fts, rank) VALUES('integrity-check', 1);" && echo "rebuild 후 integrity-check(rank=1): ok"
```

```text
[트리거 없이 글 1을 지운 뒤]
MATCH 전문 -> 1
content와 JOIN -> (없음)
integrity-check(기본): ok
Error: stepping, database disk image is malformed (11)
exit=11
rebuild 후 MATCH 전문 -> (없음)
rebuild 후 integrity-check(rank=1): ok
```

1번을 `DELETE`한 뒤인데도 `MATCH '전문'`은 여전히 rowid 1을 돌려줍니다. 색인에는 토큰이 남아 있기 때문입니다. 그런데 `posts`와 JOIN하면 아무 행도 없습니다(본문을 읽을 원본이 없으니). 공식 문서는 이런 불일치를 "결과가 직관과 달라 보일 수 있다"고 경고합니다.

점검 명령의 차이도 드러납니다. 외부 콘텐츠 테이블에서 `integrity-check`는 `rank` 자리에 0(기본)이면 **색인 구조만**, 1이면 **원본 콘텐츠 테이블과 내용까지** 대조합니다(공식 문서). 그래서 기본형은 `ok`를 냈지만 `rank=1`은 명령줄에서 `Error: stepping, database disk image is malformed (11)`과 종료 코드 11로 실패했습니다. 파이썬에서는 이렇게 보입니다.

```bash
python3 - <<'PY'
import sqlite3

con = sqlite3.connect("drift.db")
con.execute("DELETE FROM posts WHERE id = 2")          # 트리거 없이 또 지운다
try:
    con.execute("INSERT INTO posts_fts(posts_fts, rank) VALUES('integrity-check', 1)")
except sqlite3.DatabaseError as e:
    print(type(e).__name__, "|", e, "|", e.sqlite_errorcode, e.sqlite_errorname)
con.close()
PY
```

```text
DatabaseError | database disk image is malformed | 267 SQLITE_CORRUPT_VTAB
```

`SQLITE_CORRUPT_VTAB`(코드 267)입니다. `VALUES('rebuild')`를 실행하면 원본 테이블에서 색인을 통째로 다시 만들기 때문에 불일치가 사라졌고, 이어서 `integrity-check(rank=1)`이 통과했습니다.

### 이미 데이터가 있는 테이블에 FTS5를 나중에 붙였다면

```bash
rm -f lazy.db
sqlite3 lazy.db <<'SQL'
CREATE TABLE notes(id INTEGER PRIMARY KEY, body TEXT);
INSERT INTO notes VALUES (1, 'SQLite FTS5'), (2, 'SQLite WAL');
CREATE VIRTUAL TABLE notes_fts USING fts5(body, content='notes', content_rowid='id');
SELECT 'rebuild 전  count(*) = ' || (SELECT count(*) FROM notes_fts);
SELECT 'rebuild 전  MATCH SQLite = ' || ifnull((SELECT group_concat(rowid) FROM notes_fts WHERE notes_fts MATCH 'SQLite'), '(없음)');
INSERT INTO notes_fts(notes_fts) VALUES('rebuild');
SELECT 'rebuild 후  MATCH SQLite = ' || (SELECT group_concat(rowid) FROM notes_fts WHERE notes_fts MATCH 'SQLite');
SQL
```

```text
rebuild 전  count(*) = 2
rebuild 전  MATCH SQLite = (없음)
rebuild 후  MATCH SQLite = 1,2
```

`content='notes'`로 FTS5를 만든 직후에는 `count(*)`가 원본을 2건 보여 주지만, 색인은 비어 있어 `MATCH 'SQLite'`가 아무것도 못 찾습니다. **`rebuild`를 한 번 실행해야** 1, 2번이 나옵니다. 외부 콘텐츠 테이블은 `SELECT`만 하면 원본을 읽어 오기 때문에 `count(*)`가 정상으로 보이는 것이 함정입니다.

### INSERT OR REPLACE는 DELETE 트리거를 부르지 않는다

```bash
python3 - <<'PY'
import sqlite3

DDL = """
CREATE TABLE posts(id INTEGER PRIMARY KEY, title TEXT, body TEXT);
INSERT INTO posts VALUES (1, 'SQLite FTS5 전문 검색', '전문 검색을 구현합니다.');
CREATE VIRTUAL TABLE posts_fts USING fts5(title, body, content='posts', content_rowid='id');
CREATE TRIGGER posts_ai AFTER INSERT ON posts BEGIN
  INSERT INTO posts_fts(rowid, title, body) VALUES (new.id, new.title, new.body);
END;
CREATE TRIGGER posts_ad AFTER DELETE ON posts BEGIN
  INSERT INTO posts_fts(posts_fts, rowid, title, body) VALUES ('delete', old.id, old.title, old.body);
END;
CREATE TRIGGER posts_au AFTER UPDATE ON posts BEGIN
  INSERT INTO posts_fts(posts_fts, rowid, title, body) VALUES ('delete', old.id, old.title, old.body);
  INSERT INTO posts_fts(rowid, title, body) VALUES (new.id, new.title, new.body);
END;
INSERT INTO posts_fts(posts_fts) VALUES('rebuild');
"""

def match(con, q):
    return [r[0] for r in con.execute("SELECT rowid FROM posts_fts WHERE posts_fts MATCH ?", (q,))]

def integrity1(con):
    try:
        con.execute("INSERT INTO posts_fts(posts_fts, rank) VALUES('integrity-check', 1)")
        return "ok"
    except sqlite3.DatabaseError as e:
        return f"{e.sqlite_errorname} ({e.sqlite_errorcode})"

print("[기본 설정(recursive_triggers=0)에서 INSERT OR REPLACE]")
con = sqlite3.connect(":memory:")
con.executescript(DDL)
print("  PRAGMA recursive_triggers ->", con.execute("PRAGMA recursive_triggers").fetchone()[0])
con.execute("INSERT OR REPLACE INTO posts VALUES (1, '새 제목', '새 본문 SQLite')")
print("  MATCH 전문 ->", match(con, "전문"), "| MATCH SQLite ->", match(con, "SQLite"), "| integrity-check(rank=1):", integrity1(con))
con.close()

print("[PRAGMA recursive_triggers = ON]")
con = sqlite3.connect(":memory:")
con.execute("PRAGMA recursive_triggers = ON")
con.executescript(DDL)
con.execute("INSERT OR REPLACE INTO posts VALUES (1, '새 제목', '새 본문 SQLite')")
print("  MATCH 전문 ->", match(con, "전문"), "| MATCH SQLite ->", match(con, "SQLite"), "| integrity-check(rank=1):", integrity1(con))
con.close()

print("[평범한 UPDATE]")
con = sqlite3.connect(":memory:")
con.executescript(DDL)
con.execute("UPDATE posts SET title = '새 제목', body = '새 본문 SQLite' WHERE id = 1")
print("  MATCH 전문 ->", match(con, "전문"), "| MATCH SQLite ->", match(con, "SQLite"), "| integrity-check(rank=1):", integrity1(con))
con.close()
PY
```

```text
[기본 설정(recursive_triggers=0)에서 INSERT OR REPLACE]
  PRAGMA recursive_triggers -> 0
  MATCH 전문 -> [1] | MATCH SQLite -> [1] | integrity-check(rank=1): SQLITE_CORRUPT_VTAB (267)
[PRAGMA recursive_triggers = ON]
  MATCH 전문 -> [] | MATCH SQLite -> [1] | integrity-check(rank=1): ok
[평범한 UPDATE]
  MATCH 전문 -> [] | MATCH SQLite -> [1] | integrity-check(rank=1): ok
```

기본 설정(`PRAGMA recursive_triggers`가 0)에서 `INSERT OR REPLACE`로 1번을 바꾸자 새 제목과 상관없는 옛 토큰 '전문'이 여전히 검색됐고 `integrity-check(rank=1)`이 `SQLITE_CORRUPT_VTAB (267)`로 실패했습니다. SQLite가 `REPLACE`를 "기존 행 DELETE → 새 행 INSERT"로 처리하는데, 기본값에서는 이 DELETE가 `AFTER DELETE` 트리거를 발동시키지 않기 때문입니다. `PRAGMA recursive_triggers = ON`을 켜거나, `INSERT ... ON CONFLICT DO UPDATE`·일반 `UPDATE`로 고치면 깨끗하게 동기화됩니다.

## 6. 유지보수: integrity-check · optimize · rebuild

FTS5 색인을 관리하는 특수 명령은 가상 테이블에 값을 `INSERT`하는 형태로 실행합니다.

| 명령 | 하는 일 | 언제 |
|---|---|---|
| `INSERT INTO ft(ft) VALUES('integrity-check');` | 색인 구조 점검(외부 콘텐츠는 원본 대조까지 하려면 `(ft, rank)`에 1) | 트리거·수동 작업 후, 배포 후 |
| `INSERT INTO ft(ft) VALUES('optimize');` | 흩어진 색인 조각(b-tree)을 하나로 합침 | 대량 INSERT·DELETE 뒤 |
| `INSERT INTO ft(ft, rank) VALUES('merge', 500);` | optimize를 여러 번에 나눠 조금씩 | 큰 색인을 한 번에 합치기 부담스러울 때 |
| `INSERT INTO ft(ft) VALUES('rebuild');` | 색인을 지우고 원본(또는 콘텐츠 테이블)에서 다시 만듦 | 색인이 어긋났을 때, 스키마 변경 후 |
| `INSERT INTO ft(ft, rank) VALUES('secure-delete', 1);` | 지운 행의 색인 항목을 DB 안에서 실제로 제거(파일 흔적까지 지우려면 `PRAGMA secure_delete=1`도 함께) | 삭제한 내용을 DB 파일에서 재구성하지 못하게 할 때 |

`optimize`가 실제로 무엇을 바꾸는지 2,000건을 한 건씩 커밋해(트리거로 색인) 재 봤습니다.

```bash
rm -f opt.db
python3 - <<'PY'
import os, random, sqlite3

con = sqlite3.connect("opt.db")
con.executescript("""
CREATE TABLE posts(id INTEGER PRIMARY KEY, title TEXT, body TEXT);
CREATE VIRTUAL TABLE posts_fts USING fts5(title, body, content='posts', content_rowid='id');
CREATE TRIGGER posts_ai AFTER INSERT ON posts BEGIN
  INSERT INTO posts_fts(rowid, title, body) VALUES (new.id, new.title, new.body);
END;
""")
random.seed(42)
words = "SQLite FTS5 전문 검색 색인 토크나이저 bm25 트리거 트랜잭션 잠금 WAL 테이블 쿼리 인덱스 성능 최적화 한국어 조사 구문 접두어 가중치 정렬 스니펫 하이라이트".split()
for i in range(1, 2001):
    con.execute("INSERT INTO posts(title, body) VALUES (?, ?)",
                ("글 %d %s" % (i, " ".join(random.choice(words) for _ in range(3))),
                 " ".join(random.choice(words) for _ in range(40))))
con.commit()

def stat(label):
    segs = con.execute("SELECT count(DISTINCT id >> 40) FROM posts_fts_data WHERE id > 10").fetchone()[0]
    blocks, bytes_ = con.execute("SELECT count(*), sum(length(block)) FROM posts_fts_data WHERE id > 10").fetchone()
    pages = con.execute("PRAGMA page_count").fetchone()[0]
    free = con.execute("PRAGMA freelist_count").fetchone()[0]
    print(f"{label:<12} segments={segs} blocks={blocks} block_bytes={bytes_:,} page_count={pages} freelist={free}")

print("2,000건 INSERT 직후 (건마다 커밋 → 조각 4개)")
stat("before")
con.execute("INSERT INTO posts_fts(posts_fts) VALUES('optimize')")
con.commit()
print("'optimize' 실행 후")
stat("after ")
con.execute("INSERT INTO posts_fts(posts_fts) VALUES('integrity-check')")
print("integrity-check: ok | rows:", con.execute("SELECT count(*) FROM posts").fetchone()[0], "| file:", f"{os.path.getsize('opt.db'):,} B")
con.close()
PY
```

```text
2,000건 INSERT 직후 (건마다 커밋 → 조각 4개)
before       segments=4 blocks=74 block_bytes=270,744 page_count=284 freelist=1
'optimize' 실행 후
after        segments=1 blocks=67 block_bytes=267,750 page_count=350 freelist=71
integrity-check: ok | rows: 2000 | file: 1,433,600 B
```

2,000건을 넣는 동안 자동 병합(automerge)이 일부 일해 색인 조각이 4개였는데, `optimize` 뒤에는 1개로 합쳐졌고 블록 바이트도 270,744 → 267,750으로 조금 줄었습니다. 대신 `page_count`는 284 → 350으로 **오히려 늘었고** `freelist_count`가 1 → 71이 됐습니다. 색인을 다시 쓰면서 생긴 빈 페이지가 남기 때문입니다. 파일 크기까지 줄이고 싶다면 [SQLite VACUUM과 무결성 점검](/database/sqlite-vacuum-integrity-check-guide/) 편처럼 이어서 `VACUUM`을 고려하세요(임시 공간 2배·잠금 주의). `integrity-check`는 정상 통과했습니다.

`optimize`는 색인 전체를 다시 합치므로 색인이 크면 오래 걸립니다. 공식 문서는 `merge` 명령으로 작업을 나누는 방법(절댓값이 큰 음수로 시작 → 양수로 반복)도 안내합니다. `rebuild`는 콘텐츠 없는(contentless) 테이블에서는 쓸 수 없다는 점도 함께 기억해 두세요.

## 7. 실전 파이썬 검색 예제: 이스케이프 + bm25 + snippet

지금까지의 내용을 하나의 파이썬 스크립트로 묶어 보겠습니다. 사용자 입력을 `fts_phrase()`로 안전하게 감싸고, 세 글자 이상은 trigram `MATCH` + `bm25()` + `snippet()`으로, 두 글자 이하는 `LIKE`로 찾습니다.

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""FTS5 전문 검색 예제: 입력 이스케이프 + bm25 순위 + snippet"""
import sqlite3

NOTES = [
    (1, "SQLite FTS5 전문 검색 입문", "SQLite의 FTS5 가상 테이블로 전문 검색을 구현합니다. unicode61 토크나이저와 bm25 관련도 정렬을 설명합니다."),
    (2, "SQLite WAL 모드로 잠금 오류 해결", "database is locked 오류는 WAL 모드와 busy_timeout 설정으로 해결합니다."),
    (3, "파이썬 pathlib 파일 경로 다루기", "pathlib의 Path 객체로 파일 경로를 조합하고 탐색하는 방법을 정리합니다."),
    (4, "SQLite FTS5 검색 성능 최적화", "FTS5 검색 성능은 bm25 가중치와 trigram 토크나이저, optimize 명령으로 끌어올립니다."),
    (5, "SQLite FTS5 한국어 검색 함정", "unicode61 토크나이저는 한국어 조사가 붙은 토큰을 분리하지 못합니다. trigram은 세 글자 이상만 색인합니다."),
    (6, "Docker 디스크 사용량 정리", "docker system df로 사용량을 확인하고 prune 명령으로 이미지와 로그를 정리합니다."),
    (7, "Nginx 리버스 프록시 설정", "Nginx로 리버스 프록시를 구성하고 Certbot으로 HTTPS 인증서를 적용합니다."),
    (8, "SQLite VACUUM과 무결성 점검", "VACUUM으로 빈 페이지를 회수하고 integrity_check로 SQLite 파일 손상을 점검합니다."),
    (9, "검색 엔진 색인 구조 비교", "전문 검색 색인은 역색인 구조로 단어 목록에서 문서 번호를 찾습니다."),
    (10, "SQLite 외부 콘텐츠 테이블 연동", "FTS5 external content 테이블은 기존 테이블을 복사하지 않고 트리거로 색인을 동기화합니다."),
    (11, "C++ 문자열 처리 입문", "std::string과 C++ 문자열 연결, 부분 문자열 찾기를 다룹니다."),
    (12, "할인율 100% 계산 예제", "정가와 할인율 100%일 때의 할인가 계산을 정리합니다."),
]


def connect(path=":memory:"):
    """trigram FTS5 외부 콘텐츠 테이블과 동기화 트리거를 만든다."""
    con = sqlite3.connect(path)
    con.executescript(
        """
        CREATE TABLE notes(
          id    INTEGER PRIMARY KEY,
          title TEXT NOT NULL,
          body  TEXT NOT NULL
        );
        CREATE VIRTUAL TABLE notes_fts USING fts5(
          title, body,
          content='notes', content_rowid='id',
          tokenize='trigram'
        );
        CREATE TRIGGER notes_ai AFTER INSERT ON notes BEGIN
          INSERT INTO notes_fts(rowid, title, body)
          VALUES (new.id, new.title, new.body);
        END;
        CREATE TRIGGER notes_ad AFTER DELETE ON notes BEGIN
          INSERT INTO notes_fts(notes_fts, rowid, title, body)
          VALUES ('delete', old.id, old.title, old.body);
        END;
        CREATE TRIGGER notes_au AFTER UPDATE ON notes BEGIN
          INSERT INTO notes_fts(notes_fts, rowid, title, body)
          VALUES ('delete', old.id, old.title, old.body);
          INSERT INTO notes_fts(rowid, title, body)
          VALUES (new.id, new.title, new.body);
        END;
        """
    )
    con.executemany("INSERT INTO notes VALUES (?, ?, ?)", NOTES)
    return con


def fts_phrase(text: str) -> str:
    """사용자 입력을 FTS5 구문(phrase) 하나로 안전하게 감싼다."""
    return '"' + text.replace('"', '""') + '"'


def like_pattern(text: str) -> str:
    """LIKE 패턴에서 %, _, \\ 를 글자 그대로 찾도록 이스케이프한다."""
    escaped = text.replace("\\", "\\\\").replace("%", "\\%").replace("_", "\\_")
    return f"%{escaped}%"


def search(con, keyword: str, limit: int = 5):
    """(id, title, hit, score) 목록을 돌려준다."""
    keyword = keyword.strip()
    if not keyword:
        return []

    if len(keyword) < 3:
        # trigram 토크나이저는 3글자 미만을 색인하지 못한다 → LIKE로 대체
        sql = """
            SELECT id, title,
                   CASE WHEN instr(body, ?1) > 0
                        THEN substr(body, max(instr(body, ?1) - 8, 1), 36)
                        ELSE substr(title, max(instr(title, ?1) - 8, 1), 36) END AS hit,
                   0.0 AS score
            FROM notes
            WHERE title LIKE ?2 ESCAPE '\\' OR body LIKE ?2 ESCAPE '\\'
            ORDER BY id
            LIMIT ?3
        """
        return con.execute(sql, (keyword, like_pattern(keyword), limit)).fetchall()

    sql = """
        SELECT n.id, n.title,
               snippet(notes_fts, 1, '<mark>', '</mark>', '…', 10) AS hit,
               bm25(notes_fts, 5.0, 1.0) AS score
        FROM notes_fts
        JOIN notes AS n ON n.id = notes_fts.rowid
        WHERE notes_fts MATCH ?
        ORDER BY score
        LIMIT ?
    """
    return con.execute(sql, (fts_phrase(keyword), limit)).fetchall()


if __name__ == "__main__":
    con = connect()
    for q in ["전문 검색", "SQLite FTS5", "잠금 오류", "검색", "C++", "100%"]:
        rows = search(con, q)
        print(f"\n검색어 {q!r}: {len(rows)}건")
        for id_, title, hit, score in rows:
            print(f"  #{id_} {title}  (bm25 {score:.4f})")
            print(f"     {hit}")
    con.close()
```

실행 결과입니다.

```bash
python3 note_search.py
```

```text

검색어 '전문 검색': 2건
  #1 SQLite FTS5 전문 검색 입문  (bm25 -2.5334)
     …블로 <mark>전문 검색</mark>을 구현…
  #9 검색 엔진 색인 구조 비교  (bm25 -1.6194)
     <mark>전문 검색</mark> 색인은 역색…

검색어 'SQLite FTS5': 3건
  #4 SQLite FTS5 검색 성능 최적화  (bm25 -1.7393)
     FTS5 검색 성능은 …
  #5 SQLite FTS5 한국어 검색 함정  (bm25 -1.7064)
     unicode61 토크…
  #1 SQLite FTS5 전문 검색 입문  (bm25 -1.6957)
     SQLite의 FTS5…

검색어 '잠금 오류': 1건
  #2 SQLite WAL 모드로 잠금 오류 해결  (bm25 -3.5556)
     database is …

검색어 '검색': 4건
  #1 SQLite FTS5 전문 검색 입문  (bm25 0.0000)
     테이블로 전문 검색을 구현합니다. unicode61 토크나이저와 
  #4 SQLite FTS5 검색 성능 최적화  (bm25 0.0000)
     FTS5 검색 성능은 bm25 가중치와 trigram 토크나이저,
  #5 SQLite FTS5 한국어 검색 함정  (bm25 0.0000)
     TS5 한국어 검색 함정
  #9 검색 엔진 색인 구조 비교  (bm25 0.0000)
     전문 검색 색인은 역색인 구조로 단어 목록에서 문서 번호를 찾습니

검색어 'C++': 1건
  #11 C++ 문자열 처리 입문  (bm25 -3.8538)
     …ng과 <mark>C++</mark> 문자열 …

검색어 '100%': 1건
  #12 할인율 100% 계산 예제  (bm25 -3.9223)
     정가와 할인율 <mark>100%</mark>…
```

- '전문 검색'은 trigram 구문으로 2건을 찾고 bm25 -2.5334, -1.6194 순으로 정렬됐습니다. `snippet()`이 맞은 부분을 `<mark>`로 감쌌습니다.
- '검색'은 두 글자라 trigram이 못 찾으므로 `len(keyword) < 3` 분기를 타서 `LIKE`로 4건을 찾았습니다(점수는 0.0으로 둡니다). `like_pattern()`은 이 `LIKE` 분기에서 `%`·`_`·`\`를 글자 그대로 찾도록 이스케이프합니다(예: 두 글자 검색어 `1%`).
- 'C++'과 '100%'는 3글자 이상이라 trigram `MATCH`로 들어갔습니다. `fts_phrase('C++')`가 `"C++"`라는 **구문**으로 감싸 주기 때문에 8장에서 볼 `fts5: syntax error near "+"`가 나지 않고, 11·12번을 정상적으로 찾았습니다.
- **사용자 입력을 `MATCH`에 그대로 붙이지 마세요.** `fts_phrase()`처럼 큰따옴표로 감싸고 내부의 `"`는 `""`로 두 번 써야 합니다.

## 8. 자주 겪는 오류와 해결

먼저 FTS5 표에 `MATCH`와 `LIKE`를 섞어 쓰는 경우입니다.

```bash
sqlite3 docs.db "SELECT 'MATCH + LIKE -> ' || ifnull(group_concat(rowid, ','), '(없음)') FROM (SELECT rowid FROM docs_fts WHERE docs_fts MATCH '검색' AND body LIKE '%한국어%');"
sqlite3 docs.db "EXPLAIN QUERY PLAN SELECT rowid FROM docs_fts WHERE docs_fts MATCH '검색' AND body LIKE '%한국어%';"
sqlite3 docs.db "SELECT 'unicode61 표에 LIKE만 -> ' || group_concat(rowid, ',') FROM (SELECT rowid FROM docs_fts WHERE body LIKE '%한국어%' ORDER BY rowid);"
sqlite3 docs.db "EXPLAIN QUERY PLAN SELECT rowid FROM docs_fts WHERE body LIKE '%한국어%';"
```

```text
MATCH + LIKE -> 5
QUERY PLAN
`--SCAN docs_fts VIRTUAL TABLE INDEX 0:M2
unicode61 표에 LIKE만 -> 5
QUERY PLAN
`--SCAN docs_fts VIRTUAL TABLE INDEX 0:
```

`MATCH '검색' AND body LIKE '%한국어%'`는 5번을 돌려주고 실행 계획도 `M2`로 색인을 탔습니다. 하지만 **unicode61 표에 `LIKE`만 쓰면** 계획이 `VIRTUAL TABLE INDEX 0:`로 끝나 색인 표시(`M`·`L`·`G`)가 없습니다. 색인을 못 타고 전체를 훑는다는 뜻입니다. `LIKE`를 쓸 거면 trigram 표에서 쓰거나 `MATCH`로 바꾸세요.

다음은 문자열을 그대로 `MATCH`에 넣었을 때 실제로 나는 오류들입니다.

```bash
python3 - <<'PY'
import sqlite3

con = sqlite3.connect("docs.db")
for q in ['C++', 'foo-bar', 'hello:world', '-sqlite', 'AND', 'NOT 검색', '검색 AND',
          '검색 AND NOT sqlite', '100%', 'user@example.com', 'a/b', "O'Reilly", '1.5',
          'C#', '한글(괄호)', '"unterminated', '*']:
    try:
        con.execute("SELECT rowid FROM docs_fts WHERE docs_fts MATCH ?", (q,)).fetchall()
        print(f"{q:<20} -> 오류 없음")
    except sqlite3.OperationalError as e:
        print(f"{q:<20} -> OperationalError: {e}")
for q in ['SELECT id FROM docs_fts WHERE docs_fts MATCH \'검색\'']:
    try:
        con.execute(q).fetchall()
    except sqlite3.OperationalError as e:
        print(f"SELECT id FROM docs_fts -> OperationalError: {e}")
con.close()
PY
```

```text
C++                  -> OperationalError: fts5: syntax error near "+"
foo-bar              -> OperationalError: no such column: bar
hello:world          -> OperationalError: no such column: hello
-sqlite              -> OperationalError: no such column: sqlite
AND                  -> OperationalError: fts5: syntax error near "AND"
NOT 검색               -> OperationalError: fts5: syntax error near "NOT"
검색 AND               -> OperationalError: fts5: syntax error near ""
검색 AND NOT sqlite    -> OperationalError: fts5: syntax error near "NOT"
100%                 -> OperationalError: fts5: syntax error near "%"
user@example.com     -> OperationalError: fts5: syntax error near "@"
a/b                  -> OperationalError: fts5: syntax error near "/"
O'Reilly             -> OperationalError: fts5: syntax error near "'"
1.5                  -> OperationalError: fts5: syntax error near "."
C#                   -> OperationalError: fts5: syntax error near "#"
한글(괄호)               -> OperationalError: fts5: syntax error near "한글"
"unterminated        -> OperationalError: unterminated string
*                    -> OperationalError: unknown special query: 
SELECT id FROM docs_fts -> OperationalError: no such column: id
```

| 메시지 (실측) | 원인 | 해결 |
|---|---|---|
| `fts5: syntax error near "+"` | `C++`처럼 기호가 든 검색어를 그대로 넘김 | 큰따옴표로 구문 처리: `"C++"` |
| `no such column: bar` (`foo-bar`) | `-`가 컬럼 제외 문법으로 해석됨 | 같은 방법: `"foo-bar"` |
| `no such column: hello` (`hello:world`), `no such column: sqlite` (`-sqlite`) | `:`·`-`가 컬럼 필터·제외 연산자 | 같은 방법: `"hello:world"`, `"-sqlite"` |
| `fts5: syntax error near "AND"` / `"NOT"` / `""` | `AND`·`NOT`만 단독으로, 뒤에 피연산자 없음, `검색 AND NOT sqlite` | 연산자도 따옴표로 감싸 글자로 취급 |
| `unterminated string` | 짝 없는 `"` | 내부 `"`를 `""`로 이스케이프 |
| `unknown special query:` | `*` 단독 | 구문으로 감싸기 |
| `no such column: id` | FTS5 표에는 `id` 컬럼이 없고 `rowid`만 있음 | `rowid` 사용, 또는 원본 표와 `JOIN` |
| 오류 없이 0행 | trigram에 2글자 이하 검색어, 또는 공백 구문을 따옴표 없이 넘김 | 3글자 이상·`"전문 검색"`처럼 따옴표 |
| 검색 결과가 거꾸로 | `ORDER BY bm25(...) DESC` | `ORDER BY bm25(...)`(ASC) 또는 `ORDER BY rank` |
| `MATCH`는 결과가 있는데 `JOIN`하면 없음 | 트리거 없는 DELETE로 색인만 남음 | 트리거 추가 후 `rebuild`, `integrity-check(rank=1)`로 확인 |
| `integrity-check` 기본은 `ok`인데 `rank=1`은 실패 | 외부 콘텐츠 대조는 `rank=1`에서만 | `INSERT INTO ft(ft, rank) VALUES('integrity-check', 1)` |
| `SQLITE_CORRUPT_VTAB`(267) / CLI 종료 코드 11 | 외부 콘텐츠 표와 색인이 어긋남 | `VALUES('rebuild')`, 원인(트리거·REPLACE) 고치기 |

## 마무리: FTS5 도입 체크리스트

- [ ] `LIKE '%검색%'`로 찾고 있던 컬럼을 정하고, `CREATE VIRTUAL TABLE ... USING fts5(...)`로 색인을 만든다.
- [ ] 한국어 부분 검색이면 `tokenize='trigram'`, 단어 단위면 기본 unicode61을 고른다(trigram 색인은 약 5배 큼).
- [ ] 검색어는 공백이 있어도 큰따옴표로 한 구문으로 넘기고, 사용자 입력은 `"`와 `""`로 이스케이프한다.
- [ ] 3글자 미만 검색어는 trigram이 못 찾으므로 `LIKE` 대체(이스케이프 포함)를 둔다.
- [ ] 원본 테이블이 있으면 `content=`, `content_rowid=`와 INSERT·UPDATE·DELETE 트리거를 붙인다. `INSERT OR REPLACE`는 피한다.
- [ ] 나중에 붙였다면 `INSERT INTO ft(ft) VALUES('rebuild')`를 한 번 실행한다.
- [ ] 결과는 `ORDER BY bm25(ft)`(ASC)로 정렬하고, 미리보기는 `snippet()`·`highlight()`로 만든다.
- [ ] 대량 변경 뒤에는 `optimize`, 주기적으로 `integrity-check(rank=1)`을 돌린다. 페이지가 남으면 `VACUUM`을 검토한다.

SQLite는 파일 하나로 끝나는 데이터베이스지만, FTS5를 쓰면 검색 품질과 속도를 한 단계 올릴 수 있습니다. 오늘 확인한 핵심은 세 가지입니다. `LIKE`의 앞쪽 `%`는 전체 스캔이라는 것, 한국어에서는 unicode61의 조사 문제와 trigram의 3글자 제한을 함께 알아야 한다는 것, 그리고 외부 콘텐츠 테이블은 트리거와 `integrity-check(rank=1)`로 관리해야 한다는 것입니다. 파일 유지보수는 [SQLite VACUUM과 무결성 점검](/database/sqlite-vacuum-integrity-check-guide/), 동시성 설정은 [SQLite database is locked 해결](/database/sqlite-database-is-locked-wal-guide/) 편을 이어서 보시면 좋습니다.

## 참고

- SQLite 공식 문서, SQLite FTS5 Extension: <https://www.sqlite.org/fts5.html>
- SQLite 공식 문서, FTS5 (fts5vocab 포함): <https://www.sqlite.org/fts5.html#the_fts5vocab_virtual_table_module>
- SQLite 공식 문서, Trigram Tokenizer: <https://www.sqlite.org/fts5.html#the_trigram_tokenizer>
- SQLite 공식 문서, External Content Tables: <https://www.sqlite.org/fts5.html#external_content_tables>
- SQLite 공식 문서, Special INSERT Commands: <https://www.sqlite.org/fts5.html#special_insert_commands>
