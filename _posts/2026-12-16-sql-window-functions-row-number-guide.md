---
layout: single
title: "SQL ROW_NUMBER와 윈도우 함수"
excerpt: "SQL ROW_NUMBER, RANK, 누적합, LAG/LEAD 윈도우 함수 문법과 그룹별 Top-N·프레임 함정 해결 예제를 정리했습니다."
classes: wide
toc: true
date: 2026-12-16 09:16:30 +0900
categories: [Database]
tags: [데이터베이스, SQL, 데이터 분석]
---

> **한눈에 보기**
> 1. `함수() OVER (PARTITION BY ... ORDER BY ...)`를 붙이면 **행을 지우지 않고** 집계·순위를 계산합니다.
> 2. 그룹별 Top-N은 `ROW_NUMBER()`를 CTE나 서브쿼리에서 계산하고, 바깥 `WHERE`에서 `rn = 1`로 자릅니다.
> 3. 누적합은 `SUM(amount) OVER (ORDER BY ...)`, 이동평균은 `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`처럼 프레임을 직접 씁니다.
> 4. `WHERE`에 윈도우 함수를 바로 쓰면 `misuse of window function` 오류가 납니다. 한 단계 감싸면 해결됩니다.

안녕하세요! 오늘은 SQL에서 **한 번 익히면 계속 쓰게 되는** 윈도우 함수(Window Functions)를 정리해 보겠습니다.

"고객별로 가장 최근 주문 한 건만 뽑아 주세요", "부서별 연봉 상위 2명", "월별 누적 매출", "지난 주문 대비 얼마나 늘었는지" — 실무에서 자주 나오는 요청인데, `GROUP BY`만으로는 잘 안 됩니다. `GROUP BY`는 행을 합쳐 버리기 때문에 "원래 행은 그대로 두고 옆에 계산 결과를 붙이는" 일을 못 합니다. 그 자리에 들어가는 것이 윈도우 함수입니다.

처음 배울 때 걸리는 지점은 문법보다 **함정**입니다. `ROW_NUMBER`와 `RANK`를 바꿔 쓰면 결과 행 수가 달라지고, 프레임을 생략하면 동점 행이 몰래 끼어들고, `WHERE`에 그냥 쓰면 오류가 납니다. 이 글은 그 지점들을 실제 실행 결과와 함께 짚어 갑니다. 예제는 전부 실제로 돌려서 나온 출력입니다.

## 이 글의 실습 환경

- **SQLite 3.46.1** (리눅스, 파이썬 3.12.16에 내장된 `sqlite3`)
- 별도 서버 설치 없이 파일 하나로 끝나서, SQL 문법을 확인하기에 가장 가벼운 환경입니다.

```bash
python3 -c "import sqlite3; print(sqlite3.sqlite_version)"
```

```text
3.46.1
```

SQLite는 3.25.0(2018년 9월)부터 윈도우 함수를 지원합니다. 오래된 SQLite가 내장된 프로그램(예: 구형 파이썬·모바일 앱)에서 `near "OVER": syntax error`가 나면 버전이 낮은 것이니 먼저 확인해 보세요. 파일을 직접 열어 보는 습관은 [SQLite database is locked 해결](/database/sqlite-database-is-locked-wal-guide/) 글에서 다룬 `PRAGMA`·백업 이야기와도 이어집니다.

실습용 테이블 두 개를 만들고 데이터를 넣겠습니다. 이름은 모두 가상의 인물이고, 금액도 설명을 위한 값입니다.

```sql
CREATE TABLE orders (
    order_id   INTEGER PRIMARY KEY,
    customer   TEXT    NOT NULL,
    city       TEXT    NOT NULL,
    order_date TEXT    NOT NULL,   -- 'YYYY-MM-DD'
    amount     INTEGER NOT NULL
);

INSERT INTO orders (order_id, customer, city, order_date, amount) VALUES
    (101, '김하늘', '서울', '2026-11-02', 12000),
    (102, '김하늘', '서울', '2026-11-15',  8000),
    (103, '김하늘', '서울', '2026-12-01', 25000),
    (104, '이도윤', '부산', '2026-11-05', 30000),
    (105, '이도윤', '부산', '2026-11-20', 15000),
    (106, '박서연', '서울', '2026-11-08', 10000),
    (107, '박서연', '서울', '2026-11-08', 10000),
    (108, '박서연', '서울', '2026-12-03', 22000),
    (109, '최민준', '대전', '2026-11-11',  5000);

CREATE TABLE employees (
    emp_id INTEGER PRIMARY KEY,
    name   TEXT    NOT NULL,
    dept   TEXT    NOT NULL,
    salary INTEGER NOT NULL
);

INSERT INTO employees (emp_id, name, dept, salary) VALUES
    (1, '강지훈', '개발', 5200),
    (2, '윤소라', '개발', 4800),
    (3, '문태호', '개발', 4800),
    (4, '서예린', '영업', 3900),
    (5, '한도경', '영업', 4300),
    (6, '오세훈', '인사', 4100);
```

`orders`에는 일부러 **같은 날짜(2026-11-08) 주문 두 건**(106, 107)과 **같은 금액(10,000) 주문 두 건**(106, 107)을 넣어 두었습니다. 동점이 있을 때만 드러나는 차이를 보여 주기 위해서입니다.

## 윈도우 함수는 "행을 지우지 않는 집계"입니다

먼저 익숙한 `GROUP BY`로 고객별 합계를 내 보겠습니다.

```sql
SELECT customer, COUNT(*) AS cnt, SUM(amount) AS total
FROM orders
GROUP BY customer
ORDER BY total DESC, customer;
```

| customer | cnt | total |
|---|---|---|
| 김하늘 | 3 | 45000 |
| 이도윤 | 2 | 45000 |
| 박서연 | 3 | 42000 |
| 최민준 | 1 | 5000 |

주문 9건이 4행으로 줄었습니다. 고객별 합계는 알 수 있지만, "각 주문이 그 고객 합계의 몇 %인지"는 알 수 없습니다. 주문 행 자체가 사라졌기 때문입니다.

같은 계산을 윈도우 함수로 하면 이렇게 됩니다.

```sql
SELECT order_id, customer, amount,
       SUM(amount) OVER (PARTITION BY customer) AS customer_total,
       ROUND(100.0 * amount / SUM(amount) OVER (PARTITION BY customer), 1) AS share_pct
FROM orders
ORDER BY customer, order_id;
```

| order_id | customer | amount | customer_total | share_pct |
|---|---|---|---|---|
| 101 | 김하늘 | 12000 | 45000 | 26.7 |
| 102 | 김하늘 | 8000 | 45000 | 17.8 |
| 103 | 김하늘 | 25000 | 45000 | 55.6 |
| 106 | 박서연 | 10000 | 42000 | 23.8 |
| 107 | 박서연 | 10000 | 42000 | 23.8 |
| 108 | 박서연 | 22000 | 42000 | 52.4 |
| 104 | 이도윤 | 30000 | 45000 | 66.7 |
| 105 | 이도윤 | 15000 | 45000 | 33.3 |
| 109 | 최민준 | 5000 | 5000 | 100.0 |

**9행이 그대로 남았고**, 고객별 합계 45,000이 김하늘의 세 행에 똑같이 붙었습니다. 비중 열까지 한 번에 나옵니다. `PARTITION BY customer`는 "고객별로 창을 나눠서 그 안에서 계산하라"는 뜻이고, `GROUP BY`처럼 행을 합치지는 않습니다.

`GROUP BY` 자체가 아직 낯설다면 [SQL 실습 #10 GROUP BY](/database/sql-practice-10-group-by/) 편을 먼저 보면 흐름이 잡힙니다.

## 기본 문법: OVER 안의 세 가지

윈도우 함수의 모양은 하나입니다. `OVER`가 붙으면 윈도우 함수, 안 붙으면 평범한 집계 함수입니다.

```text
함수() OVER (
    PARTITION BY 기준열      -- 창을 나누는 기준 (생략하면 전체가 한 창)
    ORDER BY 정렬열          -- 창 안의 순서 (순위·누적합에 필요)
    ROWS BETWEEN ... AND ... -- 창 안에서 볼 행 범위 (프레임)
)
```

| 구성 요소 | 역할 | 생략하면 |
|---|---|---|
| `PARTITION BY` | 계산을 나눌 그룹 | 전체 결과가 하나의 창 |
| `ORDER BY` | 창 안의 행 순서 | 순서가 없어 순위·누적합이 의미를 잃음 |
| 프레임(`ROWS`/`RANGE`) | 현재 행 기준으로 볼 행 범위 | `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` |

세 요소를 모두 생략한 `SUM(amount) OVER ()`는 "전체 합계"가 되어, 모든 행에 137,000이 붙습니다(뒤에서 다시 나옵니다).

여기서 꼭 기억할 것은 **실행 순서**입니다. SQL은 우리가 쓰는 순서대로 실행되지 않습니다.

```text
FROM/JOIN → WHERE → GROUP BY/HAVING → 윈도우 함수 → SELECT → DISTINCT → ORDER BY → LIMIT
```

윈도우 함수는 `WHERE`와 `GROUP BY`가 끝난 **뒤**에 계산됩니다. 이 순서 하나가 뒤에 나오는 오류와 기능 대부분을 설명합니다.

> **팁**: `OVER (ORDER BY ...)`는 계산 순서를 정하는 것이고, 문장 끝의 `ORDER BY`는 결과를 보여 주는 순서입니다. 둘은 완전히 별개이므로, `OVER` 안에서 정렬했다고 결과까지 정렬되지는 않습니다.

## ROW_NUMBER, RANK, DENSE_RANK 차이

이름이 비슷한 세 함수는 **동점을 어떻게 다루는지**만 다릅니다. 주문을 금액 큰 순서로 줄 세워 보겠습니다(동점이 있으므로 `ROW_NUMBER`에는 주문번호를 보조 정렬 키로 붙였습니다).

```sql
SELECT order_id, amount,
       ROW_NUMBER() OVER (ORDER BY amount DESC, order_id) AS rn,
       RANK()       OVER (ORDER BY amount DESC) AS rnk,
       DENSE_RANK() OVER (ORDER BY amount DESC) AS drnk
FROM orders
ORDER BY amount DESC, order_id;
```

| order_id | amount | rn | rnk | drnk |
|---|---|---|---|---|
| 104 | 30000 | 1 | 1 | 1 |
| 103 | 25000 | 2 | 2 | 2 |
| 108 | 22000 | 3 | 3 | 3 |
| 105 | 15000 | 4 | 4 | 4 |
| 101 | 12000 | 5 | 5 | 5 |
| 106 | 10000 | 6 | 6 | 6 |
| 107 | 10000 | 7 | 6 | 6 |
| 102 | 8000 | 8 | 8 | 7 |
| 109 | 5000 | 9 | 9 | 8 |

10,000원 동점 두 건(106, 107)에서 차이가 갈립니다.

| 함수 | 동점 처리 | 1,1 다음 값 | 주로 쓰는 곳 |
|---|---|---|---|
| `ROW_NUMBER()` | 무조건 1, 2, 3… (순서는 정렬 키로 결정) | 3 | 정확히 N건, 중복 제거, 최신 1건 |
| `RANK()` | 같은 순위, 다음 순위는 건너뜀 | 3 | 공동 1등을 모두 살리는 Top-N |
| `DENSE_RANK()` | 같은 순위, 건너뛰지 않음 | 2 | 등급·구간 나누기 |

- `ROW_NUMBER()`는 **항상 서로 다른 번호**를 줍니다. 대신 동점일 때 누가 6번이 될지는 `ORDER BY`만으로는 보장되지 않습니다. 위 쿼리처럼 `order_id` 같은 유일한 열을 보조 키로 넣어야 결과가 매번 같습니다.
- `RANK()`는 106과 107이 둘 다 6위이고, 그다음 102가 **8위**입니다(7위가 비어 있음).
- `DENSE_RANK()`는 106·107이 6위, 102가 **7위**입니다.

## 그룹별 Top-N 1: 고객별 최근 주문 한 건

가장 많이 쓰는 패턴입니다. "고객마다 마지막 주문 한 건"을 뽑아 보겠습니다.

```sql
WITH ranked AS (
    SELECT order_id, customer, order_date, amount,
           ROW_NUMBER() OVER (
               PARTITION BY customer
               ORDER BY order_date DESC, order_id DESC
           ) AS rn
    FROM orders
)
SELECT customer, order_id, order_date, amount
FROM ranked
WHERE rn = 1
ORDER BY customer;
```

| customer | order_id | order_date | amount |
|---|---|---|---|
| 김하늘 | 103 | 2026-12-01 | 25000 |
| 박서연 | 108 | 2026-12-03 | 22000 |
| 이도윤 | 105 | 2026-11-20 | 15000 |
| 최민준 | 109 | 2026-11-11 | 5000 |

읽는 순서는 두 단계입니다.

1. `WITH ranked AS (...)` 안에서 고객별로 날짜 내림차순 번호를 매깁니다(가장 최근이 1번).
2. 바깥 `WHERE rn = 1`에서 1번만 남깁니다.

`ORDER BY order_date DESC`만 쓰면, 같은 날짜 주문이 둘일 때 어느 쪽이 1번이 될지 엔진이 마음대로 정합니다. 그래서 `order_id DESC`를 덧붙였습니다. **정렬 키가 유일하지 않으면 보조 키를 붙인다** — Top-N에서 결과가 들쭉날쭉할 때 가장 먼저 확인할 부분입니다.

`WITH` 없이 서브쿼리로 감싸도 결과는 같습니다.

```sql
SELECT customer, order_date, amount, rn
FROM (
    SELECT customer, order_date, amount,
           ROW_NUMBER() OVER (
               PARTITION BY customer ORDER BY order_date DESC, order_id DESC
           ) AS rn
    FROM orders
) AS t
WHERE rn = 1
ORDER BY customer;
```

| customer | order_date | amount | rn |
|---|---|---|---|
| 김하늘 | 2026-12-01 | 25000 | 1 |
| 박서연 | 2026-12-03 | 22000 | 1 |
| 이도윤 | 2026-11-20 | 15000 | 1 |
| 최민준 | 2026-11-11 | 5000 | 1 |

> **팁**: 서브쿼리에는 `AS t`처럼 반드시 별칭을 붙입니다. MySQL·PostgreSQL은 별칭이 없으면 오류가 나고, SQLite는 허용하지만 다른 DB로 옮길 때 걸립니다.

## 그룹별 Top-N 2: 부서별 상위 2명 — ROW_NUMBER와 RANK 중 무엇을

이번엔 사원 6명을 부서별로 나눠 연봉 순위를 매겨 보겠습니다. 개발팀에 **연봉 4,800 동점** 두 명(윤소라, 문태호)이 있습니다.

```sql
SELECT dept, name, salary,
       ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC, emp_id) AS rn,
       RANK()       OVER (PARTITION BY dept ORDER BY salary DESC) AS rnk
FROM employees
ORDER BY dept, salary DESC, emp_id;
```

| dept | name | salary | rn | rnk |
|---|---|---|---|---|
| 개발 | 강지훈 | 5200 | 1 | 1 |
| 개발 | 윤소라 | 4800 | 2 | 2 |
| 개발 | 문태호 | 4800 | 3 | 2 |
| 영업 | 한도경 | 4300 | 1 | 1 |
| 영업 | 서예린 | 3900 | 2 | 2 |
| 인사 | 오세훈 | 4100 | 1 | 1 |

여기서 "부서별 상위 2명"을 뽑을 때, 어느 열로 자르느냐에 따라 결과가 달라집니다.

먼저 `RANK()`로 자른 경우입니다.

```sql
WITH ranked AS (
    SELECT dept, name, salary,
           RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT dept, name, salary, rnk
FROM ranked
WHERE rnk <= 2
ORDER BY dept, rnk, name;
```

| dept | name | salary | rnk |
|---|---|---|---|
| 개발 | 강지훈 | 5200 | 1 |
| 개발 | 문태호 | 4800 | 2 |
| 개발 | 윤소라 | 4800 | 2 |
| 영업 | 한도경 | 4300 | 1 |
| 영업 | 서예린 | 3900 | 2 |
| 인사 | 오세훈 | 4100 | 1 |

개발팀이 **3명** 나왔습니다. 2등이 둘이라서 둘 다 살아난 것입니다. 공동 2등을 누락시키면 안 되는 보고서라면 이 결과가 맞습니다.

`ROW_NUMBER()`로 자르면 딱 두 명입니다.

```sql
WITH ranked AS (
    SELECT dept, name, salary,
           ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC, emp_id) AS rn
    FROM employees
)
SELECT dept, name, salary, rn
FROM ranked
WHERE rn <= 2
ORDER BY dept, rn;
```

| dept | name | salary | rn |
|---|---|---|---|
| 개발 | 강지훈 | 5200 | 1 |
| 개발 | 윤소라 | 4800 | 2 |
| 영업 | 한도경 | 4300 | 1 |
| 영업 | 서예린 | 3900 | 2 |
| 인사 | 오세훈 | 4100 | 1 |

문태호가 빠졌습니다. 인원수를 정확히 맞춰야 하는 목록(상여 지급 대상 2명 등)이라면 이쪽이고, 대신 **동점자 중 누가 빠지는지**는 `ORDER BY`로 정한 규칙(여기서는 `emp_id`)에 달립니다.

> **팁**: "Top-N"이라는 말에는 두 가지 뜻이 섞여 있습니다. **행 수를 N개로 맞추기**는 `ROW_NUMBER()`, **N위까지 모두 포함하기**는 `RANK()`입니다. 보고서 요구사항을 먼저 확인하세요.

## 누적합과 전체 대비 비중

`ORDER BY`를 `OVER` 안에 넣으면, 그 순서대로 **현재 행까지의 누적**이 계산됩니다.

```sql
SELECT order_date, order_id, amount,
       SUM(amount) OVER (ORDER BY order_date, order_id) AS running_total
FROM orders
ORDER BY order_date, order_id;
```

| order_date | order_id | amount | running_total |
|---|---|---|---|
| 2026-11-02 | 101 | 12000 | 12000 |
| 2026-11-05 | 104 | 30000 | 42000 |
| 2026-11-08 | 106 | 10000 | 52000 |
| 2026-11-08 | 107 | 10000 | 62000 |
| 2026-11-11 | 109 | 5000 | 67000 |
| 2026-11-15 | 102 | 8000 | 75000 |
| 2026-11-20 | 105 | 15000 | 90000 |
| 2026-12-01 | 103 | 25000 | 115000 |
| 2026-12-03 | 108 | 22000 | 137000 |

마지막 행이 전체 합계 137,000과 같습니다. `PARTITION BY`를 넣으면 고객마다 누적이 다시 시작하고, `OVER ()`를 빈 괄호로 두면 전체 합계를 모든 행에 붙일 수 있습니다. 두 가지를 한 쿼리에 같이 쓰면 "고객별 누적"과 "전체 합계"를 동시에 볼 수 있습니다.

```sql
SELECT customer, order_date, order_id, amount,
       SUM(amount) OVER (
           PARTITION BY customer ORDER BY order_date, order_id
       ) AS customer_running,
       SUM(amount) OVER () AS grand_total
FROM orders
ORDER BY customer, order_date, order_id;
```

| customer | order_date | order_id | amount | customer_running | grand_total |
|---|---|---|---|---|---|
| 김하늘 | 2026-11-02 | 101 | 12000 | 12000 | 137000 |
| 김하늘 | 2026-11-15 | 102 | 8000 | 20000 | 137000 |
| 김하늘 | 2026-12-01 | 103 | 25000 | 45000 | 137000 |
| 박서연 | 2026-11-08 | 106 | 10000 | 10000 | 137000 |
| 박서연 | 2026-11-08 | 107 | 10000 | 20000 | 137000 |
| 박서연 | 2026-12-03 | 108 | 22000 | 42000 | 137000 |
| 이도윤 | 2026-11-05 | 104 | 30000 | 30000 | 137000 |
| 이도윤 | 2026-11-20 | 105 | 15000 | 45000 | 137000 |
| 최민준 | 2026-11-11 | 109 | 5000 | 5000 | 137000 |

이런 쿼리는 매출 리포트에서 "전체에서 차지하는 비중"을 만들 때 그대로 응용됩니다.

## 이동평균과 프레임(ROWS BETWEEN)

"최근 3건 평균"처럼 **현재 행 앞뒤 몇 행만** 보고 싶을 때는 프레임을 명시합니다.

```sql
SELECT order_date, order_id, amount,
       ROUND(AVG(amount) OVER (
           ORDER BY order_date, order_id
           ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
       ), 1) AS avg_3rows
FROM orders
ORDER BY order_date, order_id;
```

| order_date | order_id | amount | avg_3rows |
|---|---|---|---|
| 2026-11-02 | 101 | 12000 | 12000.0 |
| 2026-11-05 | 104 | 30000 | 21000.0 |
| 2026-11-08 | 106 | 10000 | 17333.3 |
| 2026-11-08 | 107 | 10000 | 16666.7 |
| 2026-11-11 | 109 | 5000 | 8333.3 |
| 2026-11-15 | 102 | 8000 | 7666.7 |
| 2026-11-20 | 105 | 15000 | 9333.3 |
| 2026-12-01 | 103 | 25000 | 16000.0 |
| 2026-12-03 | 108 | 22000 | 20666.7 |

첫 행은 앞에 행이 없어 자기 값 하나(12,000)만 평균이고, 세 번째 행부터는 정확히 3행 평균입니다. 2026-11-08의 두 행은 **주문번호까지 정렬 키에 넣었기 때문에** 순서가 고정되고, 각각 다른 평균이 나옵니다.

프레임 표기는 `BETWEEN 시작 AND 끝` 형태이고, 자주 쓰는 조합은 다음과 같습니다.

| 프레임 | 읽는 법 |
|---|---|
| `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` | 창 시작 ~ 현재 행 (누적합) |
| `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` | 현재 행 포함 앞 3행 |
| `ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING` | 앞 1행 ~ 뒤 1행 |
| `ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING` | 현재 행 ~ 창 끝 |
| `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` | 기본값. 값 기준이라 동점은 함께 포함 |

`ROWS`는 **행 개수** 기준, `RANGE`는 **정렬 값** 기준입니다. 이 한 글자 차이가 다음 절의 함정을 만듭니다.

## ROWS와 RANGE: 기본값이 RANGE라는 함정

프레임을 생략하면 기본값이 `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`입니다. SQLite 문서도 기본 프레임을 정확히 이렇게 적고 있습니다. `RANGE`는 "현재 행과 **같은 정렬 값을 가진 행(peer)까지**"를 포함합니다.

누적합을 프레임 없이(=`RANGE`) 계산한 것과 `ROWS`로 명시한 것을 나란히 놓고 보겠습니다.

```sql
SELECT order_date, order_id, amount,
       SUM(amount) OVER (ORDER BY order_date) AS by_range,
       SUM(amount) OVER (
           ORDER BY order_date
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS by_rows
FROM orders
ORDER BY order_date, order_id;
```

| order_date | order_id | amount | by_range | by_rows |
|---|---|---|---|---|
| 2026-11-02 | 101 | 12000 | 12000 | 12000 |
| 2026-11-05 | 104 | 30000 | 42000 | 42000 |
| 2026-11-08 | 106 | 10000 | **62000** | **52000** |
| 2026-11-08 | 107 | 10000 | 62000 | 62000 |
| 2026-11-11 | 109 | 5000 | 67000 | 67000 |
| 2026-11-15 | 102 | 8000 | 75000 | 75000 |
| 2026-11-20 | 105 | 15000 | 90000 | 90000 |
| 2026-12-01 | 103 | 25000 | 115000 | 115000 |
| 2026-12-03 | 108 | 22000 | 137000 | 137000 |

2026-11-08 첫 행에서 값이 갈립니다. `by_range`는 같은 날짜인 107번까지 미리 포함해 62,000이고, `by_rows`는 현재 행까지만 세어 52,000입니다.

- "그날까지의 누적 매출"처럼 **날짜 단위 집계**가 목적이라면 `RANGE` 쪽 결과(같은 날짜는 같은 값)가 자연스럽습니다.
- "들어온 순서대로 한 건씩 누적"이 목적이라면 `ROWS`로 명시하고, 정렬에도 주문번호 같은 유일한 키를 넣어야 합니다.

프레임을 생략한 채 날짜만 `ORDER BY`에 넣으면, 같은 날짜 행이 몇 건이냐에 따라 결과가 달라집니다. 데이터가 늘면 어제와 오늘 리포트 숫자가 달라 보이는 흔한 원인입니다.

## 이전 행·다음 행 비교: LAG와 LEAD

`LAG`는 **이전 행**, `LEAD`는 **다음 행**의 값을 가져옵니다. "직전 주문 대비 얼마나 늘었나"를 계산해 보겠습니다.

```sql
SELECT customer, order_date, order_id, amount,
       LAG(amount) OVER (
           PARTITION BY customer ORDER BY order_date, order_id
       ) AS prev_amount,
       amount - LAG(amount) OVER (
           PARTITION BY customer ORDER BY order_date, order_id
       ) AS diff
FROM orders
ORDER BY customer, order_date, order_id;
```

| customer | order_date | order_id | amount | prev_amount | diff |
|---|---|---|---|---|---|
| 김하늘 | 2026-11-02 | 101 | 12000 | NULL | NULL |
| 김하늘 | 2026-11-15 | 102 | 8000 | 12000 | -4000 |
| 김하늘 | 2026-12-01 | 103 | 25000 | 8000 | 17000 |
| 박서연 | 2026-11-08 | 106 | 10000 | NULL | NULL |
| 박서연 | 2026-11-08 | 107 | 10000 | 10000 | 0 |
| 박서연 | 2026-12-03 | 108 | 22000 | 10000 | 12000 |
| 이도윤 | 2026-11-05 | 104 | 30000 | NULL | NULL |
| 이도윤 | 2026-11-20 | 105 | 15000 | 30000 | -15000 |
| 최민준 | 2026-11-11 | 109 | 5000 | NULL | NULL |

각 고객의 첫 주문은 앞 행이 없어 `NULL`이 나옵니다. 이 `NULL`을 0으로 바꾸고 싶으면 기본값 인자를 씁니다: `LAG(amount, 1, 0)`. 두 번째 인자는 몇 행 앞인지(offset), 세 번째는 없을 때 쓸 값입니다.

날짜끼리 비교하면 주문 간격도 계산할 수 있습니다.

```sql
SELECT order_date, order_id,
       LAG(order_date)  OVER (ORDER BY order_date, order_id) AS prev_date,
       LEAD(order_date) OVER (ORDER BY order_date, order_id) AS next_date,
       CAST(
           julianday(order_date)
           - julianday(LAG(order_date) OVER (ORDER BY order_date, order_id))
       AS INTEGER) AS gap_days
FROM orders
ORDER BY order_date, order_id;
```

| order_date | order_id | prev_date | next_date | gap_days |
|---|---|---|---|---|
| 2026-11-02 | 101 | NULL | 2026-11-05 | NULL |
| 2026-11-05 | 104 | 2026-11-02 | 2026-11-08 | 3 |
| 2026-11-08 | 106 | 2026-11-05 | 2026-11-08 | 3 |
| 2026-11-08 | 107 | 2026-11-08 | 2026-11-11 | 0 |
| 2026-11-11 | 109 | 2026-11-08 | 2026-11-15 | 3 |
| 2026-11-15 | 102 | 2026-11-11 | 2026-11-20 | 4 |
| 2026-11-20 | 105 | 2026-11-15 | 2026-12-01 | 5 |
| 2026-12-01 | 103 | 2026-11-20 | 2026-12-03 | 11 |
| 2026-12-03 | 108 | 2026-12-01 | NULL | 2 |

`julianday()`는 SQLite 전용 함수입니다. MySQL은 `DATEDIFF(나중, 이전)`, PostgreSQL은 `날짜 - 날짜`(정수 일수)를 쓰면 같은 계산이 됩니다.

> **팁**: `LAG`·`LEAD`도 `PARTITION BY`마다 처음(또는 끝)에서 끊깁니다. "고객별 직전 주문"을 원한다면 `PARTITION BY customer`를 빠뜨리지 마세요. 빠뜨리면 다른 고객의 주문과 비교한 엉뚱한 값이 나옵니다.

## WHERE에 윈도우 함수를 쓰면 나는 오류

가장 많이 만나는 오류입니다. "최근 주문 1건"을 `WHERE`에서 바로 자르고 싶어집니다.

```sql
SELECT order_id, customer FROM orders
WHERE ROW_NUMBER() OVER (PARTITION BY customer ORDER BY order_date DESC) = 1;
```

```text
OperationalError: misuse of window function ROW_NUMBER()
```

윈도우 함수는 `WHERE`보다 **나중에** 계산되므로, `WHERE`가 실행되는 시점에는 번호가 아직 없습니다. SQLite 문서도 "윈도우 함수는 SELECT의 결과 목록과 ORDER BY에만 올 수 있다"고 못 박고 있습니다. 같은 이유로 `GROUP BY`·`HAVING`에서도 쓸 수 없습니다.

```sql
SELECT customer, SUM(amount) AS total FROM orders GROUP BY customer
HAVING RANK() OVER (ORDER BY SUM(amount) DESC) <= 2;
```

```text
OperationalError: misuse of window function RANK()
```

별칭으로 우회하려는 시도도 막힙니다.

```sql
SELECT order_id, ROW_NUMBER() OVER (PARTITION BY customer
ORDER BY order_date DESC) AS rn FROM orders WHERE rn = 1;
```

```text
OperationalError: misuse of aliased window function rn
```

SQLite는 이 경우 문구를 따로 준비해 두었습니다. 다른 데이터베이스는 문구가 다릅니다.

| DB | `WHERE`에 윈도우 함수를 썼을 때 |
|---|---|
| SQLite | `misuse of window function ROW_NUMBER()` |
| PostgreSQL | `ERROR: window functions are not allowed in WHERE` |
| MySQL 8 | `ERROR 3593 (HY000): You cannot use the window function 'row_number' in this context.` |

별칭을 쓴 경우 PostgreSQL은 `column "rn" does not exist`, MySQL은 `Unknown column 'rn' in 'where clause'`(1054)로 알려 줍니다. 어느 쪽이든 원인은 같고, 해결책도 같습니다. **한 단계 감싸서 바깥 `WHERE`에서 자르면 됩니다**(앞 절의 CTE·서브쿼리 예제).

`QUALIFY`라는 문법을 본 적이 있다면, 그건 SQLite에는 없는 문법입니다.

```sql
SELECT order_id FROM orders
QUALIFY ROW_NUMBER() OVER (PARTITION BY customer ORDER BY order_date DESC) = 1;
```

```text
OperationalError: near "ROW_NUMBER": syntax error
```

`QUALIFY`는 BigQuery·Snowflake·DuckDB 같은 곳에서 `WHERE` 대신 윈도우 결과를 거르는 절입니다. SQLite·PostgreSQL·MySQL에서는 위처럼 CTE나 서브쿼리로 감싸는 방식이 표준적인 해법입니다.

## GROUP BY 결과에 순위 매기기

윈도우 함수는 `GROUP BY` 뒤에 계산되므로, **집계 결과에 순위를 매기는 것도** 됩니다. 고객별 합계와 그 순위, 전체 대비 비중을 한 번에 뽑아 보겠습니다.

```sql
SELECT customer, SUM(amount) AS total,
       RANK() OVER (ORDER BY SUM(amount) DESC) AS total_rank,
       ROUND(100.0 * SUM(amount) / (SELECT SUM(amount) FROM orders), 1) AS share_pct
FROM orders
GROUP BY customer
ORDER BY total DESC, customer;
```

| customer | total | total_rank | share_pct |
|---|---|---|---|
| 김하늘 | 45000 | 1 | 32.8 |
| 이도윤 | 45000 | 1 | 32.8 |
| 박서연 | 42000 | 3 | 30.7 |
| 최민준 | 5000 | 4 | 3.6 |

`OVER` 안에 `SUM(amount)`가 다시 들어간 점을 눈여겨보세요. `GROUP BY`가 끝난 시점에는 고객별 합계가 이미 계산되어 있으므로, 그 값을 정렬 기준으로 쓸 수 있습니다. 김하늘과 이도윤이 45,000으로 같아 공동 1위, 박서연이 3위가 된 것도 `RANK()`의 동점 처리 그대로입니다.

## 자주 겪는 함정 다섯 가지

### 1. `LAST_VALUE`가 마지막 값이 아니라 현재 값을 돌려준다

`LAST_VALUE`는 이름과 달리 기본 프레임의 **끝**을 봅니다. 기본 프레임이 "현재 행까지"이므로, 마지막 값을 얻으려면 프레임을 끝까지 늘려야 합니다.

```sql
SELECT order_date, order_id, amount,
       LAST_VALUE(amount) OVER (ORDER BY order_date, order_id) AS last_default,
       LAST_VALUE(amount) OVER (
           ORDER BY order_date, order_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
       ) AS last_full
FROM orders
ORDER BY order_date, order_id;
```

| order_date | order_id | amount | last_default | last_full |
|---|---|---|---|---|
| 2026-11-02 | 101 | 12000 | 12000 | 22000 |
| 2026-11-05 | 104 | 30000 | 30000 | 22000 |
| 2026-11-08 | 106 | 10000 | 10000 | 22000 |
| 2026-11-08 | 107 | 10000 | 10000 | 22000 |
| 2026-11-11 | 109 | 5000 | 5000 | 22000 |
| 2026-11-15 | 102 | 8000 | 8000 | 22000 |
| 2026-11-20 | 105 | 15000 | 15000 | 22000 |
| 2026-12-01 | 103 | 25000 | 25000 | 22000 |
| 2026-12-03 | 108 | 22000 | 22000 | 22000 |

프레임을 끝까지 늘린 `last_full`만 모든 행에서 22,000(마지막 주문 금액)을 줍니다. PostgreSQL 문서도 `last_value`·`nth_value`가 기본 프레임에서 "쓸모없는 결과"를 준다고 경고하며 같은 해법을 안내합니다.

### 2. 윈도우 함수에는 `DISTINCT`를 못 쓴다

"고객별로 서로 다른 금액이 몇 가지인지"를 윈도우로 세려 하면 막힙니다.

```sql
SELECT COUNT(DISTINCT amount) OVER (PARTITION BY customer) FROM orders;
```

```text
OperationalError: DISTINCT is not supported for window functions
```

`COUNT(DISTINCT ...)`는 일반 집계로는 되지만 윈도우 함수로는 SQLite가 허용하지 않습니다. 서브쿼리에서 `GROUP BY`로 먼저 세고, 그 결과에 윈도우 함수를 붙이는 식으로 우회합니다.

### 3. 윈도우 함수를 겹쳐 쓸 수 없다

```sql
SELECT SUM(SUM(amount) OVER (PARTITION BY customer)) OVER () FROM orders;
```

```text
OperationalError: misuse of window function SUM()
```

윈도우 결과를 다른 윈도우 함수의 입력으로 바로 넣을 수 없습니다. 이 역시 서브쿼리나 CTE로 단계를 나눠야 합니다.

### 4. `OVER` 안에 `ORDER BY`가 없으면 순위가 모두 1

```sql
SELECT order_id, customer, RANK() OVER (PARTITION BY customer) AS rnk
FROM orders
ORDER BY customer, order_id;
```

| order_id | customer | rnk |
|---|---|---|
| 101 | 김하늘 | 1 |
| 102 | 김하늘 | 1 |
| 103 | 김하늘 | 1 |
| 106 | 박서연 | 1 |
| 107 | 박서연 | 1 |
| 108 | 박서연 | 1 |
| 104 | 이도윤 | 1 |
| 105 | 이도윤 | 1 |
| 109 | 최민준 | 1 |

`ORDER BY`가 없으면 창 안의 모든 행이 동점(peer)이 되어 전부 1위입니다. 순위 함수에는 `ORDER BY`가 사실상 필수입니다.

### 5. 동점에서 `ROW_NUMBER`의 순서는 보장되지 않는다

`ROW_NUMBER() OVER (ORDER BY amount DESC)`만 쓰면 10,000원 두 건 중 누가 6번인지 정해져 있지 않습니다. 실행 계획이나 데이터 위치에 따라 결과가 달라질 수 있으므로, `ORDER BY amount DESC, order_id`처럼 유일한 열을 반드시 덧붙입니다.

## 데이터베이스별 지원과 문법 차이

윈도우 함수 문법 자체는 SQL 표준이라 `OVER (...)` 부분은 거의 그대로 통합니다. 차이는 함수 이름 몇 개와 지원 시점입니다.

| DB | 윈도우 함수 지원 | 이 글 예제 실행 시 바꿀 점 |
|---|---|---|
| SQLite | 3.25.0(2018년 9월) 이상 | 그대로 실행 (실측 3.46.1) |
| PostgreSQL | 8.4(2009년 7월) 이상 | `julianday()` 대신 `날짜 - 날짜` |
| MySQL | 8.0 이상 | `julianday()` 대신 `DATEDIFF()` |
| MariaDB | 10.2 이상 | `julianday()` 대신 `DATEDIFF()` |
| BigQuery·Snowflake·DuckDB | 지원 | `QUALIFY`로 CTE 없이 필터 가능 |

> **팁**: 윈도우 함수는 내부적으로 정렬이 필요합니다. SQLite 실행계획을 보면 `PARTITION BY`만 쓴 쿼리에도 `USE TEMP B-TREE FOR ORDER BY`가 붙습니다. 정렬 키에 인덱스가 있으면 도움이 되고, 인덱스가 없으면 임시 정렬이 디스크까지 갈 수 있습니다. 인덱스 설계는 [SQL 인덱스 설계](/database/sql-index-design-explain-guide/) 편에서 자세히 다뤘습니다.

## 마무리: 실무 체크리스트

정리하면 이렇습니다.

| 하고 싶은 일 | 쓸 문법 |
|---|---|
| 원래 행을 유지한 채 그룹 합계·비중 붙이기 | `SUM(x) OVER (PARTITION BY ...)` |
| 그룹별 최신 1건, 정확히 N건 | `ROW_NUMBER()` + CTE/서브쿼리 + `WHERE rn <= N` |
| 공동 순위까지 포함한 Top-N | `RANK()` + CTE/서브쿼리 + `WHERE rnk <= N` |
| 등급 나누기(1,1,2) | `DENSE_RANK()` |
| 누적합·누적 건수 | `SUM()/COUNT() OVER (ORDER BY ...)` |
| 최근 N행 이동평균 | `AVG() OVER (... ROWS BETWEEN N-1 PRECEDING AND CURRENT ROW)` |
| 직전·다음 행과 비교 | `LAG()`, `LEAD()` (+ `PARTITION BY`) |

발행 전에 스스로 확인할 다섯 가지입니다.

1. 순위 함수의 `OVER` 안에 `ORDER BY`가 있는가.
2. 정렬 키가 유일한가. 아니라면 주문번호·ID 같은 보조 키를 넣었는가.
3. Top-N에서 `ROW_NUMBER`와 `RANK` 중 무엇이 요구사항에 맞는가.
4. 누적합·이동평균에서 프레임을 생략해 `RANGE`가 된 것은 의도인가.
5. 윈도우 결과를 `WHERE`·`HAVING`에서 바로 쓰지 않았는가(CTE로 감쌌는가).

윈도우 함수는 처음 한 번 손에 익으면, 그동안 서브쿼리를 여러 겹 쌓아 만들던 리포트를 한 쿼리로 줄여 줍니다. 오늘 예제의 `orders`·`employees` 테이블을 그대로 만들어 두고 `ROW_NUMBER`의 `ORDER BY`만 바꿔 가며 결과를 비교해 보시면, 동점 처리 감각이 금방 붙습니다.
