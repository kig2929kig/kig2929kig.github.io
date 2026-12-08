---
layout: single
title: "[SQL 실습 #18] MySQL 서브쿼리 기초 | SELECT 안에 SELECT 사용하기"
excerpt: "기준을 먼저 계산하고 그 기준으로 다시 조회하는 서브쿼리. 전체 평균보다 높은 점수, 최고점 학생, SQL 과목 평균보다 높은 점수, IN 서브쿼리와 다중 중첩까지 초보 눈높이로 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 데이터 분석]
redirect_from:
  - "/database/sql-practice-10-subquery/"
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 17편 3개 테이블 JOIN](/database/sql-practice-17-three-table-join/) · **18편 · 서브쿼리 기초** · [시리즈 전체 보기](/categories/#database) · [19편 서브쿼리와 JOIN 비교 →](/database/sql-practice-19-subquery-vs-join/)

![서브쿼리를 설명하는 김부장 표지](/assets/images/sql-practice/18-poster.jpg)

*"먼저 기준을 계산하고, 그 기준을 가지고 다시 조회하는 겁니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 `JOIN`과 집계 함수를 함께 사용해서 학생별 평균, 과목별 평균처럼 여러 테이블의 데이터를 묶어 통계를 내는 방법을 배웠습니다.

```sql
SELECT
  sub.subject_name AS 과목명,
  ROUND(AVG(sc.score), 1) AS 평균점수
FROM scores AS sc
JOIN subjects AS sub ON sc.subject_id = sub.id
GROUP BY sub.id, sub.subject_name;
```

이제 SQL을 조금 더 깊게 사용해 보겠습니다. 오늘의 주제는 **서브쿼리**입니다. 서브쿼리는 말 그대로 **SQL 안에 들어가는 또 다른 SQL**입니다.

이런 질문이 있다고 해보겠습니다.

- 전체 평균 점수보다 높은 점수를 받은 학생은 누구일까?
- SQL 과목 평균보다 높은 점수는 무엇일까?
- 가장 높은 점수를 받은 학생은 누구일까?
- 특정 과목을 수강한 학생은 누구일까?

이런 문제는 한 번에 바로 답을 구하기 어렵습니다. 먼저 평균을 구하고, 그 평균보다 높은 점수를 다시 찾아야 합니다. 이때 사용하는 것이 바로 서브쿼리입니다.

---

## 오늘의 목표

1. 서브쿼리가 무엇인지 이해하기
2. `SELECT` 안에 `SELECT`가 들어가는 구조 이해하기
3. 전체 평균보다 높은 점수 조회하기
4. 최고 점수와 같은 점수 조회하기
5. 특정 과목 평균보다 높은 점수 조회하기
6. `IN`을 사용하는 서브쿼리 알아보기
7. `JOIN`과 서브쿼리를 함께 사용하는 방법 맛보기
8. 서브쿼리 사용 시 자주 발생하는 실수 정리하기

> **서브쿼리는 바깥쪽 SQL이 실행되기 전에 안쪽 SQL을 먼저 실행해서 그 결과를 바깥쪽 SQL에서 사용하는 문법입니다.**

---

## 1. 서브쿼리란?

가장 기본 형태는 다음과 같습니다.

```sql
SELECT 컬럼명
FROM 테이블명
WHERE 컬럼명 > (
  SELECT 값 FROM 테이블명
);
```

괄호 안에 있는 SQL이 서브쿼리입니다. 보통 서브쿼리는 괄호 `()` 안에 작성합니다.

전체 평균 점수를 구하는 SQL은 이렇습니다.

```sql
SELECT AVG(score) FROM scores;
```

이 결과가 88.75라고 해보겠습니다. 평균보다 높은 점수를 찾으려면 이렇게 쓸 수 있습니다.

```sql
SELECT * FROM scores WHERE score > 88.75;
```

그런데 평균은 데이터가 추가되면 달라집니다. 그래서 숫자 88.75를 직접 쓰는 대신, **평균을 구하는 SQL을 안에 넣습니다.**

```sql
SELECT * FROM scores WHERE score > (
  SELECT AVG(score) FROM scores
);
```

이것이 서브쿼리입니다.

김부장식으로 말하면 이렇습니다.

> **"평균 점수를 손으로 계산해서 넣는 게 아니라, SQL에게 먼저 평균을 구하게 한 다음 그 값을 바로 사용하는 겁니다."**

---

## 2. 현재 데이터 확인하기

```sql
USE school;

SELECT id, student_id, subject_id, score FROM scores;
```

![scores 테이블의 숫자 데이터](/assets/images/sql-practice/18-subquery-avg.png)

*숫자만 보면 누가 어떤 과목에서 몇 점을 받았는지 바로 알기 어렵습니다.*

지난 글에서 배운 3개 테이블 JOIN을 사용하면 이렇게 볼 수 있습니다.

```sql
SELECT
  s.name AS 학생이름,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

| 학생이름 | 과목명 | 점수 |
|---|---|---:|
| 김부장 | SQL | 85 |
| 김부장 | Linux | 90 |
| 김부장 | Python | 88 |
| 혼이 | SQL | 95 |
| 혼이 | Java | 92 |
| 라즈베리 | Python | 88 |
| 리눅스 | Linux | 92 |
| 리눅스 | SQL | 80 |

오늘은 이 데이터를 기준으로 서브쿼리를 실습합니다.

---

## 3. 전체 평균 점수 구하기

```sql
SELECT AVG(score) FROM scores;
```

```text
+------------+
| AVG(score) |
+------------+
|    88.7500 |
+------------+
```

평균 점수는 88.75점입니다. 보기 좋게 반올림하면 이렇게 씁니다.

```sql
SELECT ROUND(AVG(score), 1) AS 전체평균 FROM scores;
```

```text
+----------+
| 전체평균 |
+----------+
|     88.8 |
+----------+
```

---

## 4. 평균보다 높은 점수 찾기

평균이 88.75라면 이렇게 쓸 수 있습니다.

```sql
SELECT * FROM scores WHERE score > 88.75;
```

하지만 이 방식은 좋지 않습니다. 평균이 바뀌면 SQL문도 직접 수정해야 하기 때문입니다. 그래서 평균을 구하는 SQL을 안에 넣습니다.

```sql
SELECT *
FROM scores
WHERE score > (
  SELECT AVG(score) FROM scores
);
```

여기서 **안쪽 SQL이 먼저 실행**됩니다.

```sql
SELECT AVG(score) FROM scores;
```

그 결과가 바깥쪽 SQL의 조건으로 사용됩니다.

```sql
WHERE score > 평균점수
```

![평균보다 높은 점수 조회 결과](/assets/images/sql-practice/18-subquery-join.png)

*88.75보다 높은 90, 95, 92, 92가 조회됩니다.*

---

## 5. 평균보다 높은 점수를 이름과 과목명으로 보기

방금 결과는 숫자 ID만 보여서 불편합니다. `JOIN`과 서브쿼리를 함께 사용합니다.

```sql
SELECT
  s.name AS 학생이름,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sc.score > (
  SELECT AVG(score) FROM scores
);
```

```text
+----------+--------+------+
| 학생이름 | 과목명 | 점수 |
+----------+--------+------+
| 김부장   | Linux  |   90 |
| 혼이     | SQL    |   95 |
| 혼이     | Java   |   92 |
| 리눅스   | Linux  |   92 |
+----------+--------+------+
```

김부장식으로 말하면 이렇습니다.

> **"먼저 전체 평균을 계산하고, 그 평균보다 높은 성적표만 골라낸 뒤, 학생 이름과 과목명을 붙여서 보여주는 겁니다."**

---

## 6. 가장 높은 점수 찾기

```sql
SELECT MAX(score) FROM scores;
```

```text
+------------+
| MAX(score) |
+------------+
|         95 |
+------------+
```

최고 점수와 같은 점수를 받은 데이터를 조회합니다.

```sql
SELECT *
FROM scores
WHERE score = (
  SELECT MAX(score) FROM scores
);
```

```text
+----+------------+------------+-------+
| id | student_id | subject_id | score |
+----+------------+------------+-------+
|  4 |          2 |          1 |    95 |
+----+------------+------------+-------+
```

JOIN으로 학생 이름과 과목명까지 붙여 보겠습니다.

```sql
SELECT
  s.name AS 학생이름,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sc.score = (
  SELECT MAX(score) FROM scores
);
```

> ⚠️ **`WHERE score = (SELECT MAX(score) ...)`는 최고점이 여러 명일 때 모두 나옵니다.** 1등을 한 명만 뽑고 싶다면 `ORDER BY ... LIMIT 1`을 쓰거나 별도 기준을 정해야 합니다. 오히려 "공동 1등을 모두 보여준다"는 점이 장점일 때도 많습니다.

---

## 7. 특정 과목 평균보다 높은 점수 찾기

질문은 이렇습니다.

> SQL 과목 평균보다 높은 점수는 무엇일까?

먼저 SQL 과목의 평균을 구해야 합니다. 과목명은 `subjects`에, 점수는 `scores`에 있으므로 안쪽 SQL에서 `JOIN`을 사용합니다.

```sql
SELECT AVG(sc.score)
FROM scores AS sc
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sub.subject_name = 'SQL';
```

이 SQL을 서브쿼리로 넣습니다.

```sql
SELECT
  s.name AS 학생이름,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sc.score > (
  SELECT AVG(sc2.score)
  FROM scores AS sc2
  JOIN subjects AS sub2 ON sc2.subject_id = sub2.id
  WHERE sub2.subject_name = 'SQL'
);
```

| 위치 | 별칭 |
|---|---|
| 바깥쪽 `scores` | `sc` |
| 안쪽 `scores` | `sc2` |
| 바깥쪽 `subjects` | `sub` |
| 안쪽 `subjects` | `sub2` |

이렇게 별칭을 다르게 쓰면 헷갈림을 줄일 수 있습니다.

> 💡 안쪽 서브쿼리의 `sc2.score`를 `sc.score`로 잘못 쓰면, MySQL이 바깥쪽 `sc`를 참조해 버려서 결과가 이상해집니다. **서브쿼리 안에서는 안쪽 별칭만 쓰는 습관**이 중요합니다.

---

## 8. IN을 사용하는 서브쿼리

`IN`은 여러 값 중 하나에 포함되는지 확인할 때 사용합니다. SQL 또는 Java 과목 번호를 먼저 찾는다고 해보겠습니다.

```sql
SELECT id FROM subjects
WHERE subject_name IN ('SQL', 'Java');
```

```text
+----+
| id |
+----+
|  1 |
|  4 |
+----+
```

이 결과를 이용해 SQL 또는 Java 과목의 성적을 조회합니다.

```sql
SELECT
  s.name AS 학생이름,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sc.subject_id IN (
  SELECT id FROM subjects
  WHERE subject_name IN ('SQL', 'Java')
);
```

서브쿼리는 여러 개의 값(1, 4)을 반환합니다. 그래서 `=`이 아니라 `IN`을 사용합니다.

| 서브쿼리 결과 | 사용할 연산자 |
|---|---|
| 값 하나 | `=`, `>`, `<` |
| 값 여러 개 | `IN` |

김부장식으로 말하면 이렇습니다.

> **"과목 번호 하나만 찾는 게 아니라, SQL과 Java에 해당하는 번호 목록을 먼저 만든 뒤 그 목록에 포함되는 성적표를 찾는 겁니다."**

---

## 9. 특정 과목을 수강한 학생 찾기

SQL 과목을 수강한 학생을 찾아보겠습니다.

```sql
SELECT name FROM students
WHERE id IN (
  SELECT student_id FROM scores
  WHERE subject_id = (
    SELECT id FROM subjects
    WHERE subject_name = 'SQL'
  )
);
```

조금 길어 보이지만 천천히 보면 됩니다.

| 단계 | SQL | 결과 |
|---|---|---|
| 1 | `SELECT id FROM subjects WHERE subject_name = 'SQL'` | SQL 과목 번호 |
| 2 | `SELECT student_id FROM scores WHERE subject_id = ...` | SQL을 수강한 학생 번호 |
| 3 | `SELECT name FROM students WHERE id IN (...)` | 학생 이름 |

```text
+--------+
| name   |
+--------+
| 김부장 |
| 혼이   |
| 리눅스 |
+--------+
```

이런 경우는 `JOIN`으로도 작성할 수 있습니다.

> 💡 **서브쿼리가 여러 값을 돌려줄 때 `=`를 쓰면** `ERROR 1242 (21000): Subquery returns more than 1 row`가 납니다. 이 오류를 보면 `IN`으로 바꾸면 됩니다.

---

## 10. 서브쿼리는 어디에 쓸 수 있을까?

서브쿼리는 여러 위치에서 사용할 수 있습니다.

**WHERE 절** — 조건에 사용할 값을 먼저 계산합니다.

```sql
SELECT * FROM scores
WHERE score > (SELECT AVG(score) FROM scores);
```

**SELECT 절** — 행마다 계산된 값을 컬럼처럼 보여줍니다.

```sql
SELECT
  s.name,
  s.grade,
  (SELECT ROUND(AVG(score), 1) FROM scores) AS 전체평균
FROM students AS s;
```

**FROM 절** — 조회 결과를 임시 테이블처럼 사용합니다(파생 테이블).

```sql
SELECT *
FROM (
  SELECT student_id, AVG(score) AS avg_score
  FROM scores
  GROUP BY student_id
) AS student_avg;
```

```text
WHERE 안의 서브쿼리 → 조건에 사용할 값을 먼저 계산한다.
FROM 안의 서브쿼리  → 조회 결과를 임시 테이블처럼 사용한다.
```

> ⚠️ 파생 테이블에는 **반드시 별명**이 필요합니다. `AS student_avg`를 빼면 `ERROR 1248 (42000): Every derived table must have its own alias`가 납니다.

---

## 11. EXISTS 맛보기

"존재하는지"만 확인할 때는 `EXISTS`를 씁니다.

```sql
SELECT s.name
FROM students AS s
WHERE EXISTS (
  SELECT 1 FROM scores AS sc
  WHERE sc.student_id = s.id
    AND sc.score >= 90
);
```

`scores`에 90점 이상 성적이 하나라도 있는 학생만 나옵니다. `IN`과 비슷해 보이지만, `EXISTS`는 조건에 맞는 행이 **하나라도 있으면 즉시 멈추므로** 대량 데이터에서 유리한 경우가 있습니다.

---

## 12. 서브쿼리와 JOIN의 차이 맛보기

| 도구 | 느낌 |
|---|---|
| `JOIN` | 테이블을 옆으로 붙여서 함께 조회한다 |
| 서브쿼리 | 먼저 어떤 결과를 구하고, 그 결과를 조건으로 사용한다 |

같은 문제를 두 방식으로 풀어 보겠습니다.

**서브쿼리 방식**

```sql
SELECT name FROM students
WHERE id IN (
  SELECT student_id FROM scores
  WHERE subject_id = (
    SELECT id FROM subjects WHERE subject_name = 'SQL'
  )
);
```

**JOIN 방식**

```sql
SELECT s.name
FROM students AS s
JOIN scores AS sc ON s.id = sc.student_id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sub.subject_name = 'SQL';
```

둘 다 결과는 비슷합니다. 처음에는 이렇게 생각하면 됩니다.

> 여러 테이블의 컬럼을 함께 보고 싶다 → **JOIN**
> 어떤 값을 먼저 구해서 조건으로 쓰고 싶다 → **서브쿼리**

---

## 13. 서브쿼리 사용 시 자주 발생하는 실수

| 실수 | 잘못된 예 | 올바른 예 |
|---|---|---|
| 괄호 누락 | `WHERE score > SELECT AVG(score) ...` | `WHERE score > (SELECT ...)` |
| 여러 값에 `=` | `subject_id = (SELECT id FROM subjects)` | `subject_id IN (...)` |
| 컬럼명 오타 | `WHERE subject = 'SQL'` | `WHERE subject_name = 'SQL'` |
| 별칭 혼동 | 안쪽에서 `sc.score` | 안쪽은 `sc2.score` |
| 너무 깊은 중첩 | 3중·4중 서브쿼리 | 1~2단계부터 익히기 |

```sql
-- 오류: 서브쿼리가 여러 행을 돌려줌
SELECT * FROM scores WHERE subject_id = (
  SELECT id FROM subjects
);

-- 정상
SELECT * FROM scores WHERE subject_id IN (
  SELECT id FROM subjects
);
```

김부장식으로 말하면 이렇습니다.

> **"서브쿼리는 편리하지만, 너무 깊게 넣으면 작성한 사람도 다음 날 보면 헷갈립니다."**

---

## 14. 오늘 실습 코드 전체 정리

```sql
USE school;

SELECT id, student_id, subject_id, score FROM scores;

SELECT
  s.name AS 학생이름,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;

SELECT ROUND(AVG(score), 1) AS 전체평균 FROM scores;

SELECT * FROM scores
WHERE score > (SELECT AVG(score) FROM scores);

SELECT s.name AS 학생이름, sub.subject_name AS 과목명, sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sc.score > (SELECT AVG(score) FROM scores);

SELECT MAX(score) FROM scores;

SELECT * FROM scores
WHERE score = (SELECT MAX(score) FROM scores);

SELECT s.name AS 학생이름, sub.subject_name AS 과목명, sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sc.score = (SELECT MAX(score) FROM scores);

SELECT AVG(sc.score)
FROM scores AS sc
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sub.subject_name = 'SQL';

SELECT s.name AS 학생이름, sub.subject_name AS 과목명, sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sc.score > (
  SELECT AVG(sc2.score)
  FROM scores AS sc2
  JOIN subjects AS sub2 ON sc2.subject_id = sub2.id
  WHERE sub2.subject_name = 'SQL'
);

SELECT s.name AS 학생이름, sub.subject_name AS 과목명, sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sc.subject_id IN (
  SELECT id FROM subjects WHERE subject_name IN ('SQL', 'Java')
);

SELECT name FROM students
WHERE id IN (
  SELECT student_id FROM scores
  WHERE subject_id = (
    SELECT id FROM subjects WHERE subject_name = 'SQL'
  )
);

SELECT s.name
FROM students AS s
JOIN scores AS sc ON s.id = sc.student_id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sub.subject_name = 'SQL';
```

---

## 김부장의 정리

- 서브쿼리는 SQL 안에 들어가는 또 다른 SQL이다.
- 서브쿼리는 보통 괄호 안에 작성한다.
- 안쪽 `SELECT`가 먼저 실행되고, 그 결과를 바깥쪽 `SELECT`가 사용한다.
- 평균보다 높은 점수처럼 **기준값이 필요한 조회**에 유용하다.
- `MAX`, `AVG` 같은 집계 함수 결과를 조건으로 사용할 수 있다.
- 서브쿼리 결과가 하나면 `=`, `>`, `<`, 여러 개면 `IN`을 사용한다.
- `JOIN`과 서브쿼리를 함께 사용할 수도 있다.
- 여러 테이블의 컬럼을 함께 보려면 `JOIN`, 먼저 값을 구해 조건으로 쓰려면 서브쿼리가 편하다.

김부장식으로 다시 정리하면 이렇습니다.

> **서브쿼리는 "먼저 계산한 값"을 바깥쪽 SQL에서 다시 사용하는 방법입니다. 기준을 먼저 정하고, 그 기준에 맞는 데이터를 찾는 겁니다.**

---

## 마무리

가장 중요한 SQL은 이것이었습니다.

```sql
SELECT * FROM scores
WHERE score > (
  SELECT AVG(score) FROM scores
);
```

전체 평균 점수를 먼저 구한 뒤, 그 평균보다 높은 점수만 조회합니다. 처음 보면 괄호 안에 SQL이 또 있어서 어렵게 느껴질 수 있습니다. 하지만 흐름은 단순합니다.

1. 안쪽 `SELECT`가 먼저 실행된다.
2. 그 결과가 바깥쪽 `SELECT`의 조건으로 들어간다.
3. 바깥쪽 `SELECT`가 최종 결과를 조회한다.

김부장도 오늘은 평균 점수를 계산하다가 말합니다.

> "아… 기준을 먼저 구하고, 그 기준보다 높은 데이터를 찾는 거구나. SELECT 안에 SELECT, 생각보다 괜찮네."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 17편 3개 테이블 JOIN](/database/sql-practice-17-three-table-join/) · **18편 · 서브쿼리 기초** · [시리즈 전체 보기](/categories/#database) · [19편 서브쿼리와 JOIN 비교 →](/database/sql-practice-19-subquery-vs-join/)

**다음 시간 예고** — [SQL 실습 #19] MySQL 서브쿼리와 JOIN 비교. "SQL 과목을 수강한 학생 찾기"를 서브쿼리로도, JOIN으로도 작성해 보며 **언제 무엇을 쓰면 좋은지** 정리합니다.
