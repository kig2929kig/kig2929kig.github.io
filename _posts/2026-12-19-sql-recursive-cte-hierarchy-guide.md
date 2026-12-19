---
layout: single
title: "SQL 재귀 CTE 계층형 쿼리 예제"
excerpt: "SQL WITH RECURSIVE 재귀 CTE로 조직도와 카테고리 트리를 조회하는 문법, 경로 정렬, 사이클 방지, 오류 해결을 정리했습니다."
classes: wide
toc: true
date: 2026-12-19 09:15:48 +0900
categories: [Database]
tags: [데이터베이스, SQL, 트러블슈팅]
---

> **한눈에 보기**
> 1. 뼈대는 `WITH RECURSIVE 이름(컬럼...) AS (앵커 UNION ALL 재귀 멤버)`입니다. 앵커는 시작 행을 한 번 만들고, 재귀 멤버는 직전 결과를 이어받아 반복 실행됩니다.
> 2. 조직도·카테고리 트리는 `JOIN org o ON e.manager_id = o.emp_id`처럼 **자식의 부모 = 직전 행의 id** 조건으로 잇고, 깊이는 `level + 1`로 셉니다.
> 3. 트리 모양 순서로 출력하려면 `부모 경로 || ' > ' || 이름` 같은 **경로 컬럼**을 만들어 바깥 `ORDER BY path`로 정렬합니다. `ORDER BY level`은 너비 우선이라 트리처럼 보이지 않습니다.
> 4. 데이터에 사이클(고리)이 있으면 쿼리가 끝나지 않습니다. 경로에 이미 지나온 id가 있는지 `instr(path, '/' || id || '/')`로 확인하거나 `WHERE level < N` 깊이 제한을 둡니다.

```text
계층 데이터 조회, 상황별 앵커·재귀 조건

  전체 트리 (위 → 아래)   앵커: manager_id IS NULL   재귀: e.manager_id = o.emp_id
  특정 노드 하위          앵커: emp_id = 2            재귀: e.manager_id = o.emp_id
  상위 조직 (아래 → 위)   앵커: emp_id = 8            재귀: e.emp_id = c.manager_id
  트리 순서로 정렬        경로(path) 컬럼 + ORDER BY path
  사이클 차단             path에 그 id가 있는지 instr()로 검사
```

안녕하세요! 오늘은 SQL로 **조직도, 카테고리 트리, 댓글 트리 같은 계층형 데이터**를 조회하는 **재귀 CTE(`WITH RECURSIVE`)**를 정리해 보겠습니다.

게시글의 대댓글, 상품 카테고리, 사내 조직도처럼 **부모와 자식이 한 표 안에 들어 있는 데이터**는 `JOIN`을 몇 번 이어야 할지 미리 알 수 없어서 일반 쿼리로는 잘 안 됩니다. `WITH RECURSIVE`는 "시작 행(앵커)"과 "부모를 따라 한 칸씩 내려가는 규칙(재귀 멤버)"만 적어 주면, 깊이가 몇 단이든 SQL 엔진이 알아서 반복해 줍니다.

처음 쓸 때 걸리는 곳은 **정렬과 종료**입니다. `ORDER BY level`만 붙이면 층별로 묶일 뿐 트리 모양이 안 되고, 데이터에 고리가 하나 들어가면 쿼리가 끝나지 않습니다. 이 글은 SQLite 3.46.1에서 실제로 돌려 본 결과와 오류 메시지를 그대로 옮기면서, 뼈대부터 경로 정렬·사이클 방지·실행 계획·오류 해결까지 차례로 살펴봅니다.

## 이 글의 실습 환경

- **SQLite 3.46.1** (리눅스, 파이썬 3.12.16의 `sqlite3` 모듈)
- MySQL·PostgreSQL 등 다른 데이터베이스와 다른 점은 비교 표로 정리했습니다.

```bash
python3 -c "import sqlite3; print(sqlite3.sqlite_version)"
```

```text
3.46.1
```

SQLite는 3.8.3(2014년 2월)부터 WITH 절(CTE)과 재귀 CTE를 지원합니다. 아주 오래된 SQLite 버전이 내장된 프로그램에서는 이 문법 자체를 이해하지 못하니, `SELECT sqlite_version();`으로 버전을 먼저 확인해 보세요. (SQLite를 파일로 다루면서 생기는 잠금 문제는 [SQLite database is locked 해결](/database/sqlite-database-is-locked-wal-guide/) 편에서 따로 다뤘습니다.)

실행 계획(`EXPLAIN QUERY PLAN`) 출력은 같은 버전의 SQLite 명령줄 도구 출력을 그대로 옮겼고, 나머지 결과 표와 오류 메시지는 파이썬 `sqlite3` 모듈로 실행한 실제 값입니다.

## 1장. 재귀 CTE의 뼈대: 앵커 + UNION ALL + 재귀 멤버

1부터 5까지 숫자를 만드는 가장 작은 예제부터 시작하겠습니다.

```sql
WITH RECURSIVE numbers(n) AS (
    SELECT 1                      -- 앵커: 시작 행 (한 번만 실행)
    UNION ALL
    SELECT n + 1 FROM numbers     -- 재귀 멤버: 직전 결과를 다시 읽는다
    WHERE n < 5                   -- 종료 조건: 다음 행이 없으면 반복 끝
)
SELECT n FROM numbers;
```

| n |
|---|
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |

딱 세 부분만 읽으면 됩니다.

1. **앵커(비재귀 멤버)** `SELECT 1` — 처음 한 번 실행됩니다.
2. **`UNION ALL`** — 앵커 결과와 재귀 결과를 합칩니다.
3. **재귀 멤버** `SELECT n + 1 FROM numbers WHERE n < 5` — 직전에 나온 행을 `numbers`로 삼아 다시 실행합니다. `n = 5`가 되면 `WHERE`가 거짓이라 새 행이 없어지고 반복이 끝납니다.

CTE 이름 뒤 괄호 `numbers(n)`은 컬럼 이름을 정하는 부분입니다. 앵커와 재귀 멤버의 컬럼 개수·순서는 같아야 하고, 괄호를 생략하면 앵커의 컬럼 이름을 따라갑니다.

### 실행 순서

```text
1회차: 앵커 SELECT 1              → 결과 1   (재귀 멤버로 전달)
2회차: 재귀 SELECT n + 1 (n=1)    → 결과 2   (재귀 멤버로 전달)
3회차: 재귀 SELECT n + 1 (n=2)    → 결과 3
4회차: 재귀 SELECT n + 1 (n=3)    → 결과 4
5회차: 재귀 SELECT n + 1 (n=4)    → 결과 5
6회차: 재귀 SELECT n + 1 (n=5)    → WHERE n < 5 거짓 → 0행 → 종료
```

엔진마다 구현은 조금 다릅니다. PostgreSQL·MySQL은 직전 반복의 결과를 '작업 표(working table)'로 한 번에 갈아 끼우고, SQLite는 큐에서 행을 하나씩 꺼내 재귀 멤버를 실행합니다. 하지만 **"직전 결과에 재귀 규칙을 적용해 새 행이 없을 때까지 반복"**이라는 뼈대는 같습니다.

### UNION ALL vs UNION: 중복 행을 버리느냐

```sql
WITH RECURSIVE dup(n) AS (
    SELECT 1
    UNION ALL
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM dup WHERE n < 3
)
SELECT n FROM dup ORDER BY n;
```

| n |
|---|
| 1 |
| 1 |
| 2 |
| 2 |
| 3 |
| 3 |

앵커에 `1`이 두 번 들어 있어 결과에도 두 번 나옵니다. 이번에는 `UNION ALL`을 `UNION`으로 바꿔 보겠습니다.

```sql
WITH RECURSIVE dup(n) AS (
    SELECT 1
    UNION
    SELECT 1
    UNION
    SELECT n + 1 FROM dup WHERE n < 3
)
SELECT n FROM dup ORDER BY n;
```

| n |
|---|
| 1 |
| 2 |
| 3 |

`UNION`은 **이미 나온 행과 모든 컬럼 값이 똑같은 행**을 버립니다. SQLite 문서는 NULL끼리도 같은 값으로 본다고 설명합니다. 대신 중복을 검사하려고 이전에 나온 행을 전부 기억해야 해서 메모리와 시간이 더 듭니다. 트리처럼 원래 중복이 없는 데이터라면 `UNION ALL`이 빠릅니다.

그리고 `UNION`이 버리는 것은 **행 전체가 완전히 같을 때뿐**입니다. 뒤에서 보겠지만, 깊이(`level`)를 함께 넣으면 같은 노드라도 행이 서로 달라져서 `UNION`으로는 사이클을 막지 못합니다.

> **참고**: SQL 표준은 재귀 CTE에 `WITH RECURSIVE`를 요구하지만, SQLite는 SQL Server·Oracle과의 호환을 위해 이 키워드를 **강제하지 않습니다**(문서). `WITH numbers(n) AS ...`처럼 `RECURSIVE`를 빼도 SQLite에서는 그대로 돌아갑니다. 다만 PostgreSQL에서는 `WITH RECURSIVE`가 없으면 `relation "numbers" does not exist` 오류가 나고, 힌트로 `Use WITH RECURSIVE...`를 알려 줍니다. 어느 데이터베이스에서든 통하도록 항상 `WITH RECURSIVE`라고 쓰는 습관이 좋습니다.

## 2장. 예제 테이블: 11명 조직도

이제 실제 계층형 데이터로 넘어가겠습니다. 11명짜리 가상의 조직도 `employees` 테이블을 만듭니다. `manager_id`가 상사(부모)의 `emp_id`를 가리키고, 맨 위 대표이사만 `NULL`입니다.

```sql
CREATE TABLE employees (
    emp_id     INTEGER PRIMARY KEY,
    name       TEXT    NOT NULL,
    manager_id INTEGER REFERENCES employees(emp_id),
    dept       TEXT    NOT NULL
);

INSERT INTO employees (emp_id, name, manager_id, dept) VALUES
    (1,  '강지훈', NULL, '대표이사'),
    (2,  '윤소라', 1,    '개발팀'),
    (3,  '문태호', 2,    '개발팀'),
    (4,  '오세훈', 2,    '개발팀'),
    (5,  '서예린', 1,    '영업팀'),
    (6,  '한도경', 5,    '영업팀'),
    (7,  '최민준', 5,    '영업팀'),
    (8,  '백지우', 6,    '영업팀'),
    (9,  '임하은', 2,    '개발팀'),
    (10, '정시우', 1,    '경영지원팀'),
    (11, '조은결', 9,    '개발팀');
```

이름과 부서는 모두 설명용 가상 데이터입니다. 트리 모양은 이렇습니다.

```text
강지훈(1)  대표이사
├─ 윤소라(2)  개발팀
│  ├─ 문태호(3)
│  ├─ 오세훈(4)
│  └─ 임하은(9)
│     └─ 조은결(11)
├─ 서예린(5)  영업팀
│  ├─ 한도경(6)
│  │  └─ 백지우(8)
│  └─ 최민준(7)
└─ 정시우(10)  경영지원팀
```

게시글 댓글 트리(`comment_id`, `parent_comment_id`)나 메뉴 트리(`menu_id`, `parent_menu_id`)도 컬럼 이름만 다를 뿐 이 표와 똑같은 모양입니다.

## 3장. 위에서 아래로: 루트부터 전체 트리

```sql
WITH RECURSIVE org(emp_id, name, level) AS (
    SELECT emp_id, name, 0
    FROM employees
    WHERE manager_id IS NULL               -- 앵커: 루트(대표이사) 한 명
    UNION ALL
    SELECT e.emp_id, e.name, o.level + 1
    FROM employees e
    JOIN org o ON e.manager_id = o.emp_id   -- 재귀: 내 상사가 직전 단계의 emp_id
)
SELECT emp_id, name, level
FROM org
ORDER BY level, emp_id;
```

| emp_id | name | level |
|---|---|---|
| 1 | 강지훈 | 0 |
| 2 | 윤소라 | 1 |
| 5 | 서예린 | 1 |
| 10 | 정시우 | 1 |
| 3 | 문태호 | 2 |
| 4 | 오세훈 | 2 |
| 6 | 한도경 | 2 |
| 7 | 최민준 | 2 |
| 9 | 임하은 | 2 |
| 8 | 백지우 | 3 |
| 11 | 조은결 | 3 |

읽는 법은 이렇습니다.

- 앵커는 `manager_id IS NULL`로 시작합니다. 여기서는 강지훈 한 명입니다. `level`의 시작값은 0으로 정했습니다.
- 재귀 멤버의 `JOIN org o ON e.manager_id = o.emp_id`가 핵심입니다. **직전 단계 결과(`o`)의 `emp_id`를 상사로 둔 직원(`e`)**을 찾아 다음 단계로 넘깁니다.
- `o.level + 1`로 한 단계 내려갈 때마다 깊이를 1씩 늘립니다.
- `ORDER BY level, emp_id`는 **층(level) 순서**입니다. 1단계 세 명(윤소라·서예린·정시우)이 먼저 몰려 있고 그다음 2단계가 옵니다. **트리 모양 순서가 아니라 너비 우선(BFS) 순서**입니다. 같은 층 안의 순서도 `emp_id`를 붙였기 때문에 매번 같게 나옵니다.

## 4장. 특정 노드 아래만: 서브트리

조직도 전체가 아니라 "개발팀(emp_id=2) 아래에는 누가 있나"를 볼 때는 **앵커만 바꾸면** 됩니다. 재귀 멤버는 그대로입니다.

```sql
WITH RECURSIVE dev_org(emp_id, name, level) AS (
    SELECT emp_id, name, 0
    FROM employees
    WHERE emp_id = 2                          -- 개발팀장 윤소라부터 시작
    UNION ALL
    SELECT e.emp_id, e.name, d.level + 1
    FROM employees e
    JOIN dev_org d ON e.manager_id = d.emp_id
)
SELECT emp_id, name, level
FROM dev_org
ORDER BY level, emp_id;
```

| emp_id | name | level |
|---|---|---|
| 2 | 윤소라 | 0 |
| 3 | 문태호 | 1 |
| 4 | 오세훈 | 1 |
| 9 | 임하은 | 1 |
| 11 | 조은결 | 2 |

앵커가 `emp_id = 2`인 한 행이고, 그 아래만 따라 내려갑니다. 전체 11행 중 5행만 나왔습니다. "김 대리 아래에 누가 있나", "이 카테고리 하위에 어떤 하위 카테고리가 있나" 같은 질문이 모두 이 모양입니다. 앵커의 `WHERE`만 바꾸면 시작점이 어디든 바로 조회됩니다.

## 5장. 아래에서 위로: 조상(상위 조직) 찾기

이번에는 방향을 뒤집어 봅니다. "백지우(emp_id=8)의 상사는 누구이고, 그 위는 또 누구인가"를 따라 올라갑니다.

```sql
WITH RECURSIVE chain(emp_id, name, manager_id, level, path) AS (
    SELECT emp_id, name, manager_id, 0, name
    FROM employees
    WHERE emp_id = 8                            -- 시작: 백지우
    UNION ALL
    SELECT e.emp_id, e.name, e.manager_id, c.level + 1,
           e.name || ' > ' || c.path
    FROM employees e
    JOIN chain c ON e.emp_id = c.manager_id     -- 재귀: 내 상사를 직원 표에서 찾는다
)
SELECT level, emp_id, name, path
FROM chain
ORDER BY level;
```

| level | emp_id | name | path |
|---|---|---|---|
| 0 | 8 | 백지우 | 백지우 |
| 1 | 6 | 한도경 | 한도경 > 백지우 |
| 2 | 5 | 서예린 | 서예린 > 한도경 > 백지우 |
| 3 | 1 | 강지훈 | 강지훈 > 서예린 > 한도경 > 백지우 |

조인 조건이 `e.emp_id = c.manager_id`로 바뀐 것만 봐도 방향이 반대인 것을 알 수 있습니다.

- **아래로 갈 때**: `자식.부모 = 현재.id` (`e.manager_id = o.emp_id`)
- **위로 갈 때**: `다음.id = 현재.부모` (`e.emp_id = c.manager_id`)

결과의 `path`는 재귀가 위로 올라가면서 `새 이름 || ' > ' || 지금까지 경로`로 이어 붙인 것이라, 마지막 행이 `강지훈 > 서예린 > 한도경 > 백지우` — **위에서 아래로 읽히는** 경로가 됩니다. "이 직원에게 보고가 올라가는 라인"을 한 줄로 보여 주고 싶을 때 그대로 쓰면 됩니다.

## 6장. 트리 모양으로 정렬하기: 경로(path) 컬럼

3장의 `ORDER BY level, emp_id`는 층별로 묶이고, 같은 층은 번호순이라 실제 조직도처럼 눈에 들어오지 않습니다. 이번엔 **위에서 아래로 한 줄씩 내려가는 순서(깊이 우선, DFS)**로 정렬해 보겠습니다. 방법은 간단합니다. 내려가면서 **루트부터 현재까지의 경로 문자열을 이어 붙이고, 바깥에서 그 경로로 정렬**합니다.

```sql
WITH RECURSIVE org(emp_id, name, level, path) AS (
    SELECT emp_id, name, 0, name
    FROM employees
    WHERE manager_id IS NULL
    UNION ALL
    SELECT e.emp_id, e.name, o.level + 1, o.path || ' > ' || e.name
    FROM employees e
    JOIN org o ON e.manager_id = o.emp_id
)
SELECT level, path
FROM org
ORDER BY path;
```

| level | path |
|---|---|
| 0 | 강지훈 |
| 1 | 강지훈 > 서예린 |
| 2 | 강지훈 > 서예린 > 최민준 |
| 2 | 강지훈 > 서예린 > 한도경 |
| 3 | 강지훈 > 서예린 > 한도경 > 백지우 |
| 1 | 강지훈 > 윤소라 |
| 2 | 강지훈 > 윤소라 > 문태호 |
| 2 | 강지훈 > 윤소라 > 오세훈 |
| 2 | 강지훈 > 윤소라 > 임하은 |
| 3 | 강지훈 > 윤소라 > 임하은 > 조은결 |
| 1 | 강지훈 > 정시우 |

이제 트리 모양이 됐습니다. `서예린` 아래 두 명은 이름 가나다순(최민준 → 한도경)으로 정렬되고, `한도경`의 자식 `백지우`는 `한도경` 바로 다음(깊이 3)에 붙습니다. 문자열 비교에서는 한 경로가 다른 경로의 앞부분이면 짧은 쪽이 먼저 오고(`강지훈 > 서예린` → `강지훈 > 서예린 > 최민준`), `서`가 `윤`보다 앞이므로 `서예린` 가지 전체가 `윤소라` 가지보다 먼저 나옵니다. SQLite의 기본 텍스트 정렬은 UTF-8 바이트 순서라 한글은 가나다순이 됩니다.

**주의할 점 두 가지**가 있습니다.

- 경로를 **이름**으로 이었습니다. 이름에 `>`나 공백이 들어가거나, 한 이름이 다른 이름의 앞부분이면(예: `한`과 `한도경`) 정렬이 어긋날 수 있습니다. 실무에서는 화면에 보여 줄 `label`과 별도로 **id를 고정 폭으로 채운 정렬 키**를 두는 편이 안전합니다.
- 경로가 길어질수록 문자열이 길어집니다. 깊이가 수십 단인 데이터라면 id 정렬 키만으로도 충분합니다.

```sql
WITH RECURSIVE org(emp_id, name, level, label, sort_key) AS (
    SELECT emp_id, name, 0, name, printf('/%04d', emp_id)
    FROM employees
    WHERE manager_id IS NULL
    UNION ALL
    SELECT e.emp_id, e.name, o.level + 1,
           o.label || ' > ' || e.name,
           o.sort_key || printf('/%04d', e.emp_id)
    FROM employees e
    JOIN org o ON e.manager_id = o.emp_id
)
SELECT level, label
FROM org
ORDER BY sort_key;
```

| level | label |
|---|---|
| 0 | 강지훈 |
| 1 | 강지훈 > 윤소라 |
| 2 | 강지훈 > 윤소라 > 문태호 |
| 2 | 강지훈 > 윤소라 > 오세훈 |
| 2 | 강지훈 > 윤소라 > 임하은 |
| 3 | 강지훈 > 윤소라 > 임하은 > 조은결 |
| 1 | 강지훈 > 서예린 |
| 2 | 강지훈 > 서예린 > 한도경 |
| 3 | 강지훈 > 서예린 > 한도경 > 백지우 |
| 2 | 강지훈 > 서예린 > 최민준 |
| 1 | 강지훈 > 정시우 |

`printf('/%04d', emp_id)`로 id를 4자리로 채워 `/0001/0002/0004/...` 같은 정렬 키를 만듭니다. 경로가 id 순서(여기서는 번호순)를 그대로 따르고, 화면에는 `label`을 보여 줍니다. 정렬 키는 4자리 폭을 넘는 id가 생기면(10000번 이상) 순서가 깨지니, 자릿수는 데이터 크기에 맞게 잡으세요.

> **SQLite의 재귀 멤버 `ORDER BY`**: SQLite 문서에는 재귀 SELECT 안에 `ORDER BY`를 넣어 큐에서 꺼내는 순서 자체를 바꿀 수 있다고 적혀 있습니다(예: `ORDER BY 2 DESC`면 깊이 우선). 다만 이건 탐색 순서를 바꾸는 SQLite의 동작이고, PostgreSQL은 재귀 멤버의 `ORDER BY`를 `ORDER BY in a recursive query is not implemented` 오류로 거부합니다. 결과의 최종 순서는 **바깥 `ORDER BY path`**로 잡는 것이 어떤 데이터베이스에서든 통합니다.

## 7장. 사이클·무한 루프 막기

지금까지는 데이터가 깔끔한 트리라고 가정했습니다. 현실에서는 관리 화면의 실수나 잘못된 마이그레이션으로 **부모 관계가 고리(사이클)**를 이룰 수 있습니다. 예를 들어 `프로그래밍` 카테고리의 부모가 자기 손자인 `SQL`을 가리키게 되면 끝없이 순환합니다.

### 카테고리 예제

```sql
CREATE TABLE categories (
    id        INTEGER PRIMARY KEY,
    name      TEXT    NOT NULL,
    parent_id INTEGER
);

INSERT INTO categories (id, name, parent_id) VALUES
    (1, 'IT', NULL),
    (2, '프로그래밍', 1),
    (3, '데이터베이스', 2),
    (4, 'SQL', 3),
    (5, '보안', 2),
    (6, '네트워크', 5),
    (7, '무선 네트워크', 6);
```

정상 상태에서는 이렇게 카테고리 트리가 조회됩니다.

```sql
WITH RECURSIVE cat(id, name, level, path) AS (
    SELECT id, name, 0, name
    FROM categories
    WHERE parent_id IS NULL
    UNION ALL
    SELECT c.id, c.name, t.level + 1, t.path || ' > ' || c.name
    FROM categories c
    JOIN cat t ON c.parent_id = t.id
)
SELECT id, level, path
FROM cat
ORDER BY path;
```

| id | level | path |
|---|---|---|
| 1 | 0 | IT |
| 2 | 1 | IT > 프로그래밍 |
| 3 | 2 | IT > 프로그래밍 > 데이터베이스 |
| 4 | 3 | IT > 프로그래밍 > 데이터베이스 > SQL |
| 5 | 2 | IT > 프로그래밍 > 보안 |
| 6 | 3 | IT > 프로그래밍 > 보안 > 네트워크 |
| 7 | 4 | IT > 프로그래밍 > 보안 > 네트워크 > 무선 네트워크 |

여기서 누군가 `프로그래밍`(2)의 부모를 `SQL`(4)로 잘못 바꿨다고 해 봅시다. 이제 2 → 4 → 3 → 2 → … 로 도는 고리가 생깁니다.

```sql
UPDATE categories SET parent_id = 4 WHERE id = 2;
```

이 상태에서 아무 보호 없이 2번 아래를 따라가면 쿼리가 끝나지 않습니다. 아래는 이해를 돕기 위해 CTE 안에 `LIMIT 12`를 걸어 **일부러 12행에서 끊은** 결과입니다.

```sql
WITH RECURSIVE tree(id, name, level) AS (
    SELECT id, name, 0 FROM categories WHERE id = 2
    UNION ALL
    SELECT c.id, c.name, t.level + 1
    FROM categories c
    JOIN tree t ON c.parent_id = t.id
    LIMIT 12                                -- 데모용: 12행에서 강제로 끊는다
)
SELECT level, id, name
FROM tree
ORDER BY level, id;
```

| level | id | name |
|---|---|---|
| 0 | 2 | 프로그래밍 |
| 1 | 3 | 데이터베이스 |
| 1 | 5 | 보안 |
| 2 | 4 | SQL |
| 2 | 6 | 네트워크 |
| 3 | 2 | 프로그래밍 |
| 3 | 7 | 무선 네트워크 |
| 4 | 3 | 데이터베이스 |
| 4 | 5 | 보안 |
| 5 | 4 | SQL |
| 5 | 6 | 네트워크 |
| 6 | 2 | 프로그래밍 |

3단계에서 이미 본 `프로그래밍`이 다시 나오고, 4단계에는 `데이터베이스`·`보안`이 또 나옵니다. `LIMIT`을 빼면 이 반복은 멈추지 않습니다. SQLite 문서도 "끝나는지 보장하기 어렵다면 `LIMIT`을 안전장치로 두라"고 권합니다. `LIMIT`은 재귀 테이블에 **총 몇 행까지** 넣을지를 제한하고, 그 수에 닿으면 즉시 멈춥니다.

이제 흔한 오해 하나. `UNION ALL`을 `UNION`으로 바꾸면 중복을 지워서 멈추지 않을까요? **`level` 컬럼이 함께 있으면 아닙니다.** 같은 `프로그래밍`이어도 `level`이 0, 3, 6으로 달라서 서로 다른 행으로 취급되기 때문입니다.

```sql
WITH RECURSIVE tree(id, name, level) AS (
    SELECT id, name, 0 FROM categories WHERE id = 2
    UNION
    SELECT c.id, c.name, t.level + 1
    FROM categories c
    JOIN tree t ON c.parent_id = t.id
    LIMIT 10
)
SELECT level, id, name
FROM tree
ORDER BY level, id;
```

| level | id | name |
|---|---|---|
| 0 | 2 | 프로그래밍 |
| 1 | 3 | 데이터베이스 |
| 1 | 5 | 보안 |
| 2 | 4 | SQL |
| 2 | 6 | 네트워크 |
| 3 | 2 | 프로그래밍 |
| 3 | 7 | 무선 네트워크 |
| 4 | 3 | 데이터베이스 |
| 4 | 5 | 보안 |
| 5 | 4 | SQL |

10행에서 끊으니 5단계까지 그대로 반복되는 것을 볼 수 있습니다. 반대로 `level` 없이 완전히 같은 행만 만들면 `UNION`이 중복을 버려서 멈추기는 합니다.

```sql
WITH RECURSIVE tree(id, name) AS (
    SELECT id, name FROM categories WHERE id = 2
    UNION
    SELECT c.id, c.name
    FROM categories c
    JOIN tree t ON c.parent_id = t.id
)
SELECT id, name FROM tree ORDER BY id;
```

| id | name |
|---|---|
| 2 | 프로그래밍 |
| 3 | 데이터베이스 |
| 4 | SQL |
| 5 | 보안 |
| 6 | 네트워크 |
| 7 | 무선 네트워크 |

6행에서 멈췄습니다. 4번 SQL의 자식으로 다시 나온 2번(프로그래밍)이 이미 나온 행과 똑같아서 버려졌기 때문입니다. 하지만 이 방법은 (1) 깊이나 다른 컬럼이 조금이라도 달라지면 통하지 않고, (2) 이미 나온 모든 행을 저장해서 비교하므로 느립니다. **사이클 방지는 다른 방법으로 하는 것이 정석입니다.**

### 방법 1: 깊이 제한

```sql
WITH RECURSIVE tree(id, name, level) AS (
    SELECT id, name, 0 FROM categories WHERE id = 2
    UNION ALL
    SELECT c.id, c.name, t.level + 1
    FROM categories c
    JOIN tree t ON c.parent_id = t.id
    WHERE t.level < 2                      -- 깊이 2까지만 내려간다
)
SELECT level, id, name
FROM tree
ORDER BY level, id;
```

| level | id | name |
|---|---|---|
| 0 | 2 | 프로그래밍 |
| 1 | 3 | 데이터베이스 |
| 1 | 5 | 보안 |
| 2 | 4 | SQL |
| 2 | 6 | 네트워크 |

`WHERE t.level < 2`로 깊이 2까지만 내려갑니다. 간단하고 어떤 데이터베이스에서든 통하지만, **고리를 잘라 낸 것이 아니라 그냥 멈춘 것**이라서 데이터가 틀렸다는 사실은 알려 주지 않습니다. "카테고리는 최대 3단계"처럼 구조 자체에 상한이 있을 때만 쓰는 편이 좋습니다.

### 방법 2: 경로에 지나온 id 기록 (권장)

```sql
WITH RECURSIVE tree(id, name, level, path) AS (
    SELECT id, name, 0, '/' || id || '/'
    FROM categories WHERE id = 2
    UNION ALL
    SELECT c.id, c.name, t.level + 1, t.path || c.id || '/'
    FROM categories c
    JOIN tree t ON c.parent_id = t.id
    WHERE instr(t.path, '/' || c.id || '/') = 0   -- 지나온 id면 이 가지는 버린다
)
SELECT level, id, name, path
FROM tree
ORDER BY path;
```

| level | id | name | path |
|---|---|---|---|
| 0 | 2 | 프로그래밍 | /2/ |
| 1 | 3 | 데이터베이스 | /2/3/ |
| 2 | 4 | SQL | /2/3/4/ |
| 1 | 5 | 보안 | /2/5/ |
| 2 | 6 | 네트워크 | /2/5/6/ |
| 3 | 7 | 무선 네트워크 | /2/5/6/7/ |

`path`에 지나온 id를 `/2/3/4/`처럼 슬래시로 감싸 이어 붙이고, 다음에 내려갈 자식의 id가 경로에 이미 있는지 `instr(t.path, '/' || c.id || '/') = 0`으로 확인합니다. 4번 SQL에서 자식으로 2번이 나오면 경로 `/2/3/4/`에 이미 `/2/`가 있어서 제외되므로, 고리에서 딱 한 번 끊고 정상적인 6행만 남습니다. 슬래시로 감싸는 이유는 `instr`의 부분 문자열 검사가 `2`를 `12`나 `20`에서도 찾아 버리기 때문입니다. id 1과 11을 구분하려면 구분자를 꼭 넣으세요.

**어느 행이 고리를 닫는지 보고 싶을 때**는 필터로 잘라 내는 대신 표시만 해 둘 수 있습니다.

```sql
WITH RECURSIVE tree(id, name, level, path, is_cycle) AS (
    SELECT id, name, 0, '/' || id || '/', 0
    FROM categories WHERE id = 2
    UNION ALL
    SELECT c.id, c.name, t.level + 1, t.path || c.id || '/',
           instr(t.path, '/' || c.id || '/') > 0
    FROM categories c
    JOIN tree t ON c.parent_id = t.id
    WHERE t.is_cycle = 0
)
SELECT level, id, name, is_cycle
FROM tree
ORDER BY level, id, is_cycle;
```

| level | id | name | is_cycle |
|---|---|---|---|
| 0 | 2 | 프로그래밍 | 0 |
| 1 | 3 | 데이터베이스 | 0 |
| 1 | 5 | 보안 | 0 |
| 2 | 4 | SQL | 0 |
| 2 | 6 | 네트워크 | 0 |
| 3 | 2 | 프로그래밍 | 1 |
| 3 | 7 | 무선 네트워크 | 0 |

3단계의 `프로그래밍`(is_cycle=1)이 고리를 닫는 행입니다. 이 행에서 재귀를 더 뻗지 않도록 `WHERE t.is_cycle = 0`을 걸었습니다. 이렇게 하면 `is_cycle=0`인 정상 노드만 골라 낼 수 있고, `is_cycle=1`인 행의 `path`로 어디서 고리가 시작됐는지 추적할 수 있습니다. PostgreSQL 14 이상에서는 같은 일을 `CYCLE id SET is_cycle USING path` 한 줄로 해 줍니다.

### 데이터베이스별 지원과 문법 차이

| DB | 재귀 CTE 지원 | 깊이·사이클 보호 |
|---|---|---|
| SQLite | 3.8.3(2014년 2월)부터. `RECURSIVE` 키워드는 생략 가능 | 내장 반복 상한이 없어 문서가 `LIMIT` 안전장치를 권장. `instr(path, ...)` 경로 검사 |
| PostgreSQL | 8.4부터 `WITH RECURSIVE`. 재귀 멤버의 `ORDER BY`·`OFFSET`은 불가 | 14부터 `CYCLE id SET is_cycle USING path`. 그 전엔 배열 `path`로 직접 검사 |
| MySQL | 8.0부터 | `cte_max_recursion_depth` 기본 1000. 넘으면 `ERROR 3636 ... Recursive query aborted after 1001 iterations ...` |
| MariaDB | 10.2부터 | `max_recursive_iterations`(10.6부터 기본 1000). 넘으면 결과가 잘리고 최신 버전은 경고(1931) |
| SQL Server | `WITH` (RECURSIVE 키워드 없음) | 기본 최대 재귀 100회 → 오류. `OPTION (MAXRECURSION n)` (0은 무제한) |
| Oracle | recursive subquery factoring(11g R2). `WITH` (RECURSIVE 없음), `SEARCH`·`CYCLE` 절 | `CYCLE`을 안 쓰면 사이클에서 `ORA-32044`. 옛 방식은 `CONNECT BY ... NOCYCLE` |

MySQL이 내는 오류는 실제로 `ERROR 3636 (HY000): Recursive query aborted after 1001 iterations. Try increasing @@cte_max_recursion_depth to a larger value.`이고, SQL Server의 오류는 `The statement terminated. The maximum recursion 100 has been exhausted before statement completion.`입니다. 어느 쪽이든 "종료 조건을 빠뜨렸거나 데이터에 사이클이 있는지"를 먼저 확인하세요.

## 8장. 응용: 날짜 시리즈 만들기

재귀 CTE는 계층형 데이터 말고 **연속된 값 시리즈**를 만들 때도 씁니다. "12월 1일부터 5일까지 날짜 한 줄씩" 같은 기준표를 SQL만으로 만들 수 있습니다.

```sql
WITH RECURSIVE days(d) AS (
    SELECT '2026-12-01'
    UNION ALL
    SELECT date(d, '+1 day') FROM days WHERE d < '2026-12-05'
)
SELECT d, strftime('%w', d) AS weekday
FROM days;
```

| d | weekday |
|---|---|
| 2026-12-01 | 2 |
| 2026-12-02 | 3 |
| 2026-12-03 | 4 |
| 2026-12-04 | 5 |
| 2026-12-05 | 6 |

`date(d, '+1 day')`로 하루씩 늘리고, `d < '2026-12-05'`로 마지막 날 다음 행을 만들지 않게 막습니다. `strftime('%w', d)`는 요일 번호로 일요일이 0입니다. 이 기준표를 매출 표에 `LEFT JOIN`하면 주문이 없는 날도 빠짐없이 나오는 일별 집계표를 만들 수 있습니다. 숫자 시리즈도 1장의 `n + 1` 예제 그대로입니다.

## 9장. EXPLAIN QUERY PLAN으로 실행 계획 보기

재귀 CTE는 내부적으로 반복이 일어나므로 어디가 병목인지 실행 계획으로 확인해 두면 좋습니다. SQLite에서는 쿼리 앞에 `EXPLAIN QUERY PLAN`을 붙입니다. 먼저 인덱스가 없는 상태의 계획입니다.

```sql
EXPLAIN QUERY PLAN
WITH RECURSIVE org(emp_id, name, level) AS (
    SELECT emp_id, name, 0
    FROM employees
    WHERE manager_id IS NULL
    UNION ALL
    SELECT e.emp_id, e.name, o.level + 1
    FROM employees e
    JOIN org o ON e.manager_id = o.emp_id
)
SELECT emp_id, name, level
FROM org
ORDER BY level, emp_id;
```

```text
QUERY PLAN
|--CO-ROUTINE org
|  |--SETUP
|  |  `--SCAN employees
|  `--RECURSIVE STEP
|     |--SCAN o
|     |--BLOOM FILTER ON e (manager_id=?)
|     `--SEARCH e USING AUTOMATIC COVERING INDEX (manager_id=?)
|--SCAN org
`--USE TEMP B-TREE FOR ORDER BY
```

읽는 법은 이렇습니다.

- **CO-ROUTINE org** — 재귀 CTE를 코루틴처럼 실행합니다.
- **SETUP** — 앵커 멤버(루트 찾기)를 한 번 실행합니다. 여기서는 `employees`를 훑어 `manager_id IS NULL`인 행을 찾습니다.
- **RECURSIVE STEP** — 반복되는 부분입니다. `SCAN o`로 직전 단계 결과를 읽고, `SEARCH e ... (manager_id=?)`로 자식을 찾습니다.
- **SCAN org**, **USE TEMP B-TREE FOR ORDER BY** — 바깥에서 CTE 결과를 읽고 `ORDER BY`용 임시 B-Tree로 정렬합니다.

눈여겨볼 줄은 `SEARCH e USING AUTOMATIC COVERING INDEX (manager_id=?)`입니다. `manager_id`에 인덱스가 없어도 SQLite가 **재귀 단계에 쓸 자동 인덱스**를 만들어 쓰고 있습니다(표가 크면 만드는 비용이 듭니다). `manager_id`에 인덱스를 직접 만들어 보겠습니다.

```sql
CREATE INDEX idx_employees_manager ON employees(manager_id);
```

```sql
EXPLAIN QUERY PLAN
WITH RECURSIVE org(emp_id, name, level) AS (
    SELECT emp_id, name, 0
    FROM employees
    WHERE manager_id IS NULL
    UNION ALL
    SELECT e.emp_id, e.name, o.level + 1
    FROM employees e
    JOIN org o ON e.manager_id = o.emp_id
)
SELECT emp_id, name, level
FROM org
ORDER BY level, emp_id;
```

```text
QUERY PLAN
|--CO-ROUTINE org
|  |--SETUP
|  |  `--SEARCH employees USING INDEX idx_employees_manager (manager_id=?)
|  `--RECURSIVE STEP
|     |--SCAN o
|     `--SEARCH e USING INDEX idx_employees_manager (manager_id=?)
|--SCAN org
`--USE TEMP B-TREE FOR ORDER BY
```

자동 인덱스와 블룸 필터가 사라지고, 앵커와 재귀 단계 모두 명시적으로 만든 `idx_employees_manager`를 씁니다. **부모 컬럼(`manager_id`, `parent_id`)에 인덱스를 거는 것**이 재귀 CTE 성능의 기본입니다. 반면 정렬은 여전히 `USE TEMP B-TREE FOR ORDER BY`입니다. `ORDER BY level`이든 경로 문자열 정렬이든 계산된 값이라 인덱스로 없앨 수 없으니, 결과 행이 아주 많다면 정렬 비용을 염두에 두세요. 인덱스와 실행 계획의 일반론은 [SQL 인덱스 설계](/database/sql-index-design-explain-guide/) 편에서 더 다뤘습니다.

## 10장. 자주 겪는 오류와 해결

아래 오류 문구는 모두 SQLite 3.46.1에서 직접 실행해 받은 메시지입니다. 파이썬 `sqlite3` 모듈에서는 `OperationalError: ...` 형태로 보입니다.

### 1. 컬럼 개수가 안 맞는 UNION ALL

```sql
WITH RECURSIVE t(x) AS (
    SELECT 1
    UNION ALL
    SELECT x + 1, x + 2 FROM t WHERE x < 3
)
SELECT x FROM t;
```

```text
OperationalError: SELECTs to the left and right of UNION ALL do not have the same number of result columns
```

앵커는 컬럼이 1개인데 재귀 멤버가 2개를 돌려주었습니다. CTE 이름 뒤에 적은 컬럼 목록(`t(x)`)과 SELECT 목록의 개수도 같아야 합니다. 컬럼 이름만 두 개 적고 SELECT는 한 개면 `table t has 1 values for 2 columns`가 납니다.

### 2. 재귀 멤버에 집계 함수·윈도우 함수

```sql
WITH RECURSIVE t(x) AS (
    SELECT 1
    UNION ALL
    SELECT SUM(x) FROM t WHERE x < 3
)
SELECT x FROM t;
```

```text
OperationalError: recursive aggregate queries not supported
```

```sql
WITH RECURSIVE t(x) AS (
    SELECT 1
    UNION ALL
    SELECT ROW_NUMBER() OVER () FROM t WHERE x < 3
)
SELECT x FROM t;
```

```text
OperationalError: cannot use window functions in recursive queries
```

재귀 멤버는 "다음 행"을 만드는 규칙이어야 해서 집계(`SUM`, `COUNT`), 윈도우 함수(`ROW_NUMBER() OVER ...`), `GROUP BY`가 금지됩니다. 이런 계산은 CTE 바깥에서 하세요. 반대로 앵커 쪽에는 집계 함수를 쓸 수 있습니다(예: `SELECT MAX(emp_id) FROM employees`로 시작값 잡기).

### 3. 재귀 테이블을 두 번 참조

```sql
WITH RECURSIVE t(x) AS (
    SELECT 1
    UNION ALL
    SELECT a.x + b.x
    FROM t a
    JOIN t b ON 1 = 1
    WHERE a.x < 3
)
SELECT x FROM t;
```

```text
OperationalError: multiple references to recursive table: t
```

```sql
WITH RECURSIVE t(x) AS (
    SELECT 1
    UNION ALL
    SELECT (SELECT MAX(x) FROM t) + 1 FROM t WHERE x < 3
)
SELECT x FROM t;
```

```text
OperationalError: multiple recursive references: t
```

한 재귀 SELECT 안에서 재귀 테이블은 정확히 한 번만 FROM에 나와야 합니다. 서브쿼리 안에 쓰는 것도 안 됩니다. 두 메시지는 비슷하지만 앞의 것은 조인으로 두 번 참조했을 때(`multiple references to recursive table: t`), 뒤의 것은 서브쿼리에서 참조했을 때(`multiple recursive references: t`) 나옵니다. "직전 값 두 개를 더하는 피보나치"처럼 보이는 쿼리도 재귀 테이블을 두 번 쓰면 이 오류를 만납니다. 그럴 때는 한 행에 컬럼을 두 개 두고(`a`, `b`) 다음 두 값을 `b, a + b`로 계산하는 식으로 우회합니다.

### 4. 앵커에 ORDER BY·LIMIT을 쓰면

```sql
WITH RECURSIVE t(x) AS (
    SELECT 1 ORDER BY 1
    UNION ALL
    SELECT x + 1 FROM t WHERE x < 3
)
SELECT x FROM t;
```

```text
OperationalError: ORDER BY clause should come after UNION ALL not before
```

```sql
WITH RECURSIVE t(x) AS (
    SELECT 1 LIMIT 1
    UNION ALL
    SELECT x + 1 FROM t WHERE x < 3
)
SELECT x FROM t;
```

```text
OperationalError: LIMIT clause should come after UNION ALL not before
```

SQLite 문서에 따르면 앵커(비재귀 SELECT)에는 `ORDER BY`·`LIMIT`·`OFFSET`을 쓸 수 없고, 재귀 SELECT 쪽에는 쓸 수 있습니다. 앵커의 정렬이나 개수 제한이 필요하면 바깥 SELECT로 옮기세요.

### 5. 재귀 멤버의 ORDER BY가 결과 컬럼과 다름

```sql
WITH RECURSIVE t(x) AS (
    SELECT 1
    UNION ALL
    SELECT x + 1 FROM t WHERE x < 3
    ORDER BY x
)
SELECT x FROM t;
```

```text
OperationalError: 1st ORDER BY term does not match any column in the result set
```

SQLite에서는 재귀 SELECT에 `ORDER BY`를 쓸 수 있지만, 정렬 기준이 **그 SELECT가 내보내는 결과 컬럼**이어야 합니다. `SELECT x + 1`의 결과 컬럼은 `x + 1`이라서 `ORDER BY x`가 맞지 않습니다. `ORDER BY 1`(컬럼 번호)이나 `SELECT x + 1 AS x ... ORDER BY x`처럼 별칭을 붙이면 됩니다. 다시 말하지만 이 `ORDER BY`는 결과 정렬이 아니라 **큐에서 꺼내는 순서**를 바꾸는 용도이고 PostgreSQL 등 다른 데이터베이스는 아예 허용하지 않습니다. 결과 정렬은 바깥 `ORDER BY`로 하세요.

### 6. 앵커에 자기 참조를 쓰면

```sql
WITH RECURSIVE t(x) AS (
    SELECT x FROM t
    UNION ALL
    SELECT 1
)
SELECT x FROM t;
```

```text
OperationalError: circular reference: t
```

재귀 참조는 반드시 `UNION ALL` 뒤쪽(재귀 멤버)에만 와야 합니다. 앵커에 쓰면 자기 자신을 아직 만들기 전에 참조하는 꼴이라 `circular reference` 오류가 납니다.

### 7. Expression tree is too large는 재귀 횟수 제한이 아니다

재귀 CTE를 찾다 보면 `Expression tree is too large (maximum depth 1000)` 오류를 함께 보게 됩니다. 이름 때문에 "재귀가 1,000번을 넘었다"고 오해하기 쉬운데, 사실은 **한 쿼리 안의 식(expression)이 너무 깊게 중첩됐을 때** 나는 SQLite 오류입니다. 예를 들어 `OR` 조건 1,500개를 이어 붙인 WHERE 절을 실행하면 이 오류가 납니다.

```python
import sqlite3

sql = "SELECT 1 WHERE " + " OR ".join(["1 = 1"] * 1500)
try:
    sqlite3.connect(":memory:").execute(sql)
except sqlite3.OperationalError as e:
    print(f"{type(e).__name__}: {e}")
```

```text
OperationalError: Expression tree is too large (maximum depth 1000)
```

SQLite에서 재귀 CTE의 반복 횟수를 직접 제한하는 설정은 없고, 1부터 100,000까지 만드는 재귀 CTE도 `COUNT(*)`=100000으로 정상 동작합니다(실측). 반복을 멈추려면 1장처럼 `WHERE` 종료 조건이나 `LIMIT`을 쓰세요. 반대로 MySQL은 `cte_max_recursion_depth`(기본 1000), SQL Server는 기본 `MAXRECURSION` 100이 있어서 이 오류 대신 각자의 오류(`ERROR 3636`, `The maximum recursion 100 has been exhausted...`)가 납니다.

### 오류 한눈에 정리

| 증상·오류 메시지 (SQLite 3.46.1) | 원인 | 해결 |
|---|---|---|
| `SELECTs to the left and right of UNION ALL do not have the same number of result columns` | 앵커와 재귀 멤버의 컬럼 개수 불일치 | 두 SELECT의 컬럼 개수·순서 맞추기 |
| `table t has 1 values for 2 columns` | CTE 컬럼 이름 수와 SELECT 컬럼 수 불일치 | 컬럼 이름 목록을 실제 SELECT와 맞추기 |
| `recursive aggregate queries not supported` | 재귀 멤버에 집계·`GROUP BY` 사용 | 집계는 CTE 바깥에서 |
| `cannot use window functions in recursive queries` | 재귀 멤버에 윈도우 함수 사용 | 윈도우 함수는 CTE 바깥에서 |
| `multiple references to recursive table: t` | 재귀 테이블을 조인 등으로 두 번 참조 | FROM에 한 번만 등장하게 |
| `multiple recursive references: t` | 서브쿼리 안에서 재귀 테이블 참조 | 서브쿼리 없이 조인으로 |
| `ORDER BY clause should come after UNION ALL not before` | 앵커에 `ORDER BY` | 앵커의 `ORDER BY` 제거 |
| `LIMIT clause should come after UNION ALL not before` | 앵커에 `LIMIT` | 앵커의 `LIMIT` 제거 |
| `1st ORDER BY term does not match any column in the result set` | 재귀 SELECT의 `ORDER BY`가 결과 컬럼 이름과 불일치 | `ORDER BY 1`이나 별칭 사용 |
| `circular reference: t` | 앵커에 자기 참조 | 재귀 참조는 `UNION ALL` 뒤에 |
| `Expression tree is too large (maximum depth 1000)` | 식(expression) 중첩 한도. 재귀 횟수와 무관 | 조건을 짧게 나누기 |
| 쿼리가 끝나지 않음 | 데이터에 사이클 | 경로 검사(`instr`) 또는 `LIMIT`·깊이 제한 |

## 마무리: 상황별 공식과 체크리스트

| 하고 싶은 일 | 앵커(시작 행) | 재귀 멤버에서 할 일 |
|---|---|---|
| 루트부터 전체 트리 | `WHERE manager_id IS NULL` | `e.manager_id = o.emp_id`로 자식 찾기 |
| 특정 노드 하위 | `WHERE emp_id = 2` | `e.manager_id = o.emp_id`로 자식 찾기 |
| 상위 조직(조상) | `WHERE emp_id = 8` | `e.emp_id = c.manager_id`로 상사 찾기 |
| 트리 순서 정렬 | `path = name` | 경로를 이어 붙이고 바깥에서 `ORDER BY path` |
| 사이클 방지 | `path = '/' + id + '/'` | 경로에 그 id가 없을 때만(`instr(...) = 0`) 내려가기 |
| 깊이 제한 | `level = 0` | `WHERE t.level < N` |

발행 전에 스스로 확인할 여섯 가지입니다.

1. 앵커에 `ORDER BY`·`LIMIT`을 넣지 않았는가.
2. 앵커와 재귀 멤버의 컬럼 개수·순서가 같은가.
3. 재귀 멤버에 집계·윈도우 함수를 쓰지 않았는가.
4. 재귀 테이블을 FROM에서 한 번만 참조했는가.
5. 반복을 멈출 조건(`WHERE` 또는 `LIMIT`)이 있는가. 데이터에 사이클이 있을 수 있으면 경로 검사(`instr`)를 넣었는가.
6. 부모 컬럼(`manager_id`, `parent_id`)에 인덱스가 있는가.

재귀 CTE는 처음 한 번 손에 익으면 "깊이를 모르는 조회" 앞에서 서브쿼리를 쪼개는 대신 한 쿼리로 끝낼 수 있게 해 줍니다. 오늘 예제의 `employees`·`categories`를 그대로 만들어 두고 앵커의 `WHERE`만 바꿔 보시면 감이 금방 붙습니다. 트리에서 뽑은 결과에 순위나 누적합을 붙이고 싶다면 [SQL ROW_NUMBER와 윈도우 함수](/database/sql-window-functions-row-number-guide/) 편을 이어서 보시면 좋습니다.
