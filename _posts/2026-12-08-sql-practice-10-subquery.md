---
layout: single
title: "[SQL 실습 #10] 서브쿼리와 JOIN 비교: 같은 결과를 두 가지 방식으로 조회하기"
excerpt: "SELECT 안에 SELECT를 넣는 서브쿼리의 기본부터 스칼라·IN·EXISTS 활용, 그리고 같은 문제를 JOIN으로 푸는 방법까지. 언제 서브쿼리가 낫고 언제 JOIN이 나은지 기준을 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
---

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 9편 3개 테이블 JOIN](/database/sql-practice-09-three-table-join/) · **10편 · 서브쿼리** · [시리즈 전체 보기](/categories/#database) · [11편 VIEW와 INDEX →](/database/sql-practice-11-view-index/)

"전체 평균보다 높은 점수를 받은 학생"을 조회한다고 해봅시다. 평균을 먼저 구하고(`SELECT AVG(score)`), 그 값을 다시 조건에 넣어야 합니다. 이렇게 **한 문제 안에서 두 번 질문해야 하는 경우**가 있습니다. 이때 쓰는 것이 서브쿼리입니다.

이번 편은 서브쿼리의 기본기를 잡고, 이어서 **같은 문제를 JOIN으로 푸는 방법**과 비교합니다. 둘 다 할 줄 알면 상황에 맞게 고를 수 있습니다.

9편의 데이터를 그대로 씁니다.

```sql
USE school;
DROP TABLE IF EXISTS scores;
DROP TABLE IF EXISTS subjects;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  grade INT,
  class_name VARCHAR(50)
);
INSERT INTO students (name, grade, class_name) VALUES
 ('김부장', 3, '컴퓨터과'), ('혼이', 1, '영혼반'), ('라즈베리', 2, '임베디드반'),
 ('리눅스', 3, '서버반'), ('파이썬', 1, '프로그래밍반');

CREATE TABLE subjects (
  id INT AUTO_INCREMENT PRIMARY KEY,
  subject_name VARCHAR(50) NOT NULL UNIQUE
);
INSERT INTO subjects (subject_name) VALUES ('SQL'), ('Linux'), ('Python'), ('Java');

CREATE TABLE scores (
  id INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  subject_id INT NOT NULL,
  score INT CHECK (score BETWEEN 0 AND 100),
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (subject_id) REFERENCES subjects(id)
);
INSERT INTO scores (student_id, subject_id, score) VALUES
 (1,1,85), (1,2,90), (1,3,88), (2,1,95), (2,4,92), (3,3,88), (4,2,92), (4,1,80);
```

성적 8건, 평균은 88.75점입니다.

---

## 1. 서브쿼리란

서브쿼리는 **SELECT 문 안에 들어가는 또 다른 SELECT 문**입니다. 괄호로 감쌉니다.

```sql
SELECT 컬럼명
FROM 테이블
WHERE 컬럼 > (SELECT 값 FROM 테이블 WHERE 조건);
```

실행 순서는 **안쪽부터**입니다.

```text
1. (SELECT AVG(score) FROM scores)  →  88.75
2. SELECT * FROM scores WHERE score > 88.75
```

```sql
SELECT * FROM scores WHERE score > (SELECT AVG(score) FROM scores);
```

| id | student_id | subject_id | score |
|---:|---:|---:|---:|
| 2 | 1 | 2 | 90 |
| 4 | 2 | 1 | 95 |
| 5 | 2 | 4 | 92 |
| 7 | 4 | 2 | 92 |

평균을 따로 계산해서 상수로 넣은 것과 같은 결과입니다. 하지만 **평균이 바뀌어도 SQL을 고칠 필요가 없다**는 점이 다릅니다. 이게 서브쿼리의 가장 큰 장점입니다.

![WHERE score > (SELECT AVG(score) FROM scores) 실행 결과](/assets/images/sql-practice/10-subquery-above-avg.png)

*괄호 안의 서브쿼리가 먼저 실행되어 평균을 구하고, 그 값을 기준으로 바깥 쿼리가 점수를 걸러 냅니다. 결과는 4행입니다. `id` 2·4·5·7번이 평균보다 높은 성적이고, 나머지 4건(85·88·88·80)은 걸러졌습니다. `WHERE` 절에 숫자 하나를 쓰는 자리에 **쿼리를 통째로** 넣었다고 생각하면 됩니다.*

---

## 2. 서브쿼리가 돌려주는 값의 종류

| 종류 | 반환 | 쓰이는 곳 | 예 |
|---|---|---|---|
| 스칼라 서브쿼리 | 값 1개 | `=`, `>`, `SELECT` 절 | `(SELECT AVG(score) FROM scores)` |
| 다중 행 서브쿼리 | 값 여러 개 | `IN`, `ANY`, `ALL` | `(SELECT student_id FROM scores)` |
| 다중 컬럼 서브쿼리 | 행 여러 개 | `IN`, `EXISTS` | `(SELECT a, b FROM …)` |

### 스칼라 서브쿼리는 값 하나만

```sql
SELECT * FROM scores WHERE score = (SELECT subject_id FROM scores);
```

```text
ERROR 1242 (21000): Subquery returns more than 1 row
```

`=`는 값 하나를 기대합니다. 서브쿼리가 여러 행을 돌려주면 오류가 납니다. 여러 개를 비교하려면 `IN`을 씁니다.

---

## 3. IN: 여러 값 중 하나

"SQL 과목을 들은 학생"의 이름을 구하려면, 먼저 SQL의 과목 번호를 찾고 그 번호로 성적을 찾고, 다시 학생을 찾아야 합니다. 서브쿼리는 이 사슬을 한 문장으로 만듭니다.

```sql
SELECT name
FROM students
WHERE id IN (
  SELECT student_id
  FROM scores
  WHERE subject_id = (SELECT id FROM subjects WHERE subject_name = 'SQL')
);
```

| name |
|---|
| 김부장 |
| 혼이 |
| 리눅스 |

안쪽부터 읽으면 이렇습니다.

```text
(SELECT id FROM subjects WHERE subject_name='SQL')   → 1
(SELECT student_id FROM scores WHERE subject_id = 1) → 1, 2, 4
SELECT name FROM students WHERE id IN (1, 2, 4)
```

### 최고 점수 학생 찾기

```sql
SELECT name
FROM students
WHERE id IN (
  SELECT student_id FROM scores
  WHERE score = (SELECT MAX(score) FROM scores)
);
```

| name |
|---|
| 혼이 |

`MAX(score)`가 95이고, 그 점수를 받은 `student_id`가 2, 그 학생이 혼이입니다.

> ⚠️ **`WHERE score = (SELECT MAX(score) …)`는 최고점이 여러 명일 때 모두 나옵니다.** 1등을 한 명만 뽑고 싶다면 `ORDER BY … LIMIT 1`을 쓰거나 별도 기준을 정해야 합니다.

---

## 4. EXISTS: 있는지만 확인

`EXISTS`는 서브쿼리의 결과가 **한 행이라도 있으면 참**입니다.

```sql
SELECT s.name
FROM students AS s
WHERE EXISTS (
  SELECT 1 FROM scores AS sc
  WHERE sc.student_id = s.id AND sc.score >= 90
);
```

| name |
|---|
| 김부장 |
| 혼이 |
| 리눅스 |

이 형태를 **상관 서브쿼리(correlated subquery)** 라고 합니다. 안쪽 쿼리가 바깥쪽의 `s.id`를 참조하기 때문에, 바깥 행마다 한 번씩 실행됩니다.

`EXISTS`는 값 자체가 아니라 **존재 여부**만 보므로 `SELECT 1`이라고 씁니다(무엇을 쓰든 결과는 같습니다). 반대는 `NOT EXISTS`입니다.

```sql
-- 성적이 하나도 없는 학생
SELECT s.name
FROM students AS s
WHERE NOT EXISTS (SELECT 1 FROM scores sc WHERE sc.student_id = s.id);
```

| name |
|---|
| 파이썬 |

---

## 5. SELECT 절에도 서브쿼리를 쓸 수 있다

```sql
SELECT s.name,
       sc.score,
       (SELECT subject_name FROM subjects WHERE id = sc.subject_id) AS 과목
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
ORDER BY sc.score DESC
LIMIT 4;
```

| name | score | 과목 |
|---|---:|---|
| 혼이 | 95 | SQL |
| 혼이 | 92 | Java |
| 리눅스 | 92 | Linux |
| 김부장 | 90 | Linux |

`SELECT` 절의 서브쿼리는 **행마다 값 하나**를 돌려줘야 합니다. 두 행 이상이 나오면 `ERROR 1242`입니다. 이 방식은 편하지만, 행마다 서브쿼리가 실행되어 데이터가 많으면 느립니다. 같은 일은 `JOIN`이 더 효율적입니다.

---

## 6. 같은 문제를 JOIN으로 풀어 보기

### 문제: SQL 과목을 들은 학생

```sql
-- JOIN 방식
SELECT DISTINCT s.name
FROM students AS s
JOIN scores AS sc   ON s.id = sc.student_id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sub.subject_name = 'SQL';
```

```sql
-- 서브쿼리 방식
SELECT name FROM students
WHERE id IN (
  SELECT student_id FROM scores
  WHERE subject_id = (SELECT id FROM subjects WHERE subject_name = 'SQL')
);
```

결과는 두 방식 모두 `김부장, 혼이, 리눅스`로 같습니다. 차이는 이렇습니다.

![JOIN 방식으로 SQL 과목을 들은 학생을 조회한 화면](/assets/images/sql-practice/10-same-result-join.png)

*`JOIN` 방식입니다. 세 테이블을 붙인 뒤 `WHERE sub.subject_name = 'SQL'`로 과목을 걸렀습니다. 결과는 3행입니다. 성적이 8건인데도 3행만 나온 것은 `SQL`을 들은 학생이 세 명뿐이기 때문입니다.*

![서브쿼리 방식으로 같은 학생을 조회한 화면](/assets/images/sql-practice/10-same-result-subquery.png)

*똑같은 질문을 서브쿼리로 푼 화면입니다. 안쪽부터 `SQL`의 `id`를 찾고 → 그 과목을 들은 `student_id`를 모으고 → 그 번호에 속한 학생을 골랐습니다. **결과는 위 JOIN과 완전히 같은 3행**입니다. 문제는 같고 푸는 방법이 다를 뿐입니다.*

| 관점 | JOIN | 서브쿼리 |
|---|---|---|
| 읽는 방향 | 왼쪽에서 오른쪽으로 표를 붙여 감 | 안쪽에서 바깥쪽으로 좁혀 감 |
| 결과에 다른 표의 컬럼을 쓰는가 | 자유롭게 가능 | 바깥 `SELECT`에는 제한적 |
| 중복 | `DISTINCT` 필요할 수 있음 | `IN`이 자동으로 중복 제거 |
| 옵티마이저 | 보통 더 유리하게 변환 | 상황에 따라 |

### 문제: 평균보다 높은 점수

```sql
-- JOIN 방식: 평균을 구하는 표를 하나 더 붙인다
SELECT s.name, sc.score
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN (SELECT AVG(score) AS avg_score FROM scores) AS a
  ON sc.score > a.avg_score
ORDER BY sc.score DESC;
```

```sql
-- 서브쿼리 방식: 훨씬 짧다
SELECT s.name, sc.score
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
WHERE sc.score > (SELECT AVG(score) FROM scores)
ORDER BY sc.score DESC;
```

| name | score |
|---|---:|
| 혼이 | 95 |
| 혼이 | 92 |
| 리눅스 | 92 |
| 김부장 | 90 |

"전체 평균"처럼 **한 값만 필요한 경우**는 서브쿼리가 훨씬 읽기 쉽습니다. 굳이 표를 하나 더 붙일 이유가 없습니다.

![JOIN과 서브쿼리를 함께 써서 평균보다 높은 성적을 조회한 화면](/assets/images/sql-practice/10-join-with-subquery.png)

*학생 이름을 붙이는 데는 `JOIN`을, 평균보다 큰지 비교하는 데는 서브쿼리를 썼습니다. 결과는 `김부장 Linux 90`, `혼이 SQL 95`, `혼이 Java 92`, `리눅스 Linux 92` 4행입니다. JOIN과 서브쿼리는 양자택일이 아니라는 점을 보여 줍니다.*

---

## 7. FROM 절 서브쿼리: 파생 테이블

`FROM` 뒤에도 서브쿼리를 쓸 수 있습니다. **"쿼리 결과를 하나의 표처럼 취급"** 하는 방식이고, 파생 테이블(derived table)이라고 부릅니다.

학생별 평균을 먼저 구하고, 그 결과에서 90점 이상만 고릅니다.

```sql
SELECT t.name AS 학생, t.avg AS 평균
FROM (
  SELECT s.id, s.name, ROUND(AVG(sc.score), 1) AS avg
  FROM scores AS sc
  JOIN students AS s ON sc.student_id = s.id
  GROUP BY s.id, s.name
) AS t
WHERE t.avg >= 90
ORDER BY t.avg DESC;
```

| 학생 | 평균 |
|---|---:|
| 혼이 | 93.5 |

안쪽 쿼리가 만든 표(이름·평균)에 `t`라는 별명을 붙이고, 바깥에서 `WHERE`를 겁니다. `GROUP BY` 결과에 조건을 걸 때 `HAVING`(6편)을 써도 되지만, **파생 테이블로 나누면 "집계 → 필터 → 정렬"이 단계별로 보여** 읽기 쉬워집니다.

같은 결과를 `HAVING`으로 쓰면 이렇게 됩니다.

```sql
SELECT s.name AS 학생, ROUND(AVG(sc.score), 1) AS 평균
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
GROUP BY s.id, s.name
HAVING AVG(sc.score) >= 90
ORDER BY 평균 DESC;
```

둘 다 결과는 같습니다. **한 번만 집계하면 되는 경우는 `HAVING`, 집계 결과를 여러 번 재사용하거나 다른 표와 다시 조인해야 할 때는 파생 테이블**이 편합니다.

> ⚠️ 파생 테이블에는 **반드시 별명**이 필요합니다. `AS t`를 빼면 `ERROR 1248 (42000): Every derived table must have its own alias`가 납니다.

### 서브쿼리 위치별 정리

| 위치 | 이름 | 돌려주는 값 | 예 |
|---|---|---|---|
| `WHERE` | 스칼라/다중 행 | 값 1개 또는 여러 개 | `score > (SELECT AVG(score) …)` |
| `SELECT` | 스칼라 | 행마다 값 1개 | `(SELECT subject_name …)` |
| `FROM` | 파생 테이블 | 표 | `FROM (SELECT …) AS t` |

---

## 8. 무엇을 고를까: 판단 기준

| 상황 | 추천 |
|---|---|
| 결과에 여러 표의 컬럼을 함께 보여야 함 | **JOIN** |
| "평균보다 큰", "최고점과 같은" — 값 하나가 기준 | **서브쿼리** |
| "~한 학생이 존재하는가" | **EXISTS** |
| 중복 제거가 귀찮다 | **IN** (자동 중복 제거) |
| 성능이 중요하고 데이터가 큼 | 실행 계획(`EXPLAIN`)으로 비교 |

실무에서는 이렇게 정리합니다. **"여러 표의 정보를 나란히 보여줄 때는 JOIN, 한 표의 값을 조건으로 쓸 때는 서브쿼리."** 둘 다 가능한 경우에는 읽기 쉬운 쪽을 고르면 됩니다. 요즘 MySQL 옵티마이저는 `IN` 서브쿼리를 조인으로 바꿔 실행하는 경우도 많아서, 성능 차이가 크지 않습니다.

---

## 9. 서브쿼리의 함정

### 1) NOT IN과 NULL

가장 위험한 함정입니다. 서브쿼리 결과에 NULL이 하나라도 섞이면 `NOT IN`은 **아무 행도 반환하지 않습니다.**

```sql
SELECT name FROM students
WHERE id NOT IN (SELECT student_id FROM scores);
```

지금은 `scores.student_id`가 `NOT NULL`이라 안전합니다. 하지만 서브쿼리가 NULL을 돌려줄 수 있는 구조라면 결과가 0행이 되어도 이상하지 않습니다. 이유는 `x NOT IN (1, 2, NULL)`이 "x ≠ 1 AND x ≠ 2 AND x ≠ NULL"로 해석되고, `x ≠ NULL`이 참이 될 수 없기 때문입니다.

**해결**: `NOT EXISTS`를 쓰거나 서브쿼리에 `WHERE 컬럼 IS NOT NULL`을 붙입니다.

```sql
SELECT s.name FROM students s
WHERE NOT EXISTS (SELECT 1 FROM scores sc WHERE sc.student_id = s.id);
```

### 2) 상관 서브쿼리의 성능

```sql
SELECT s.name,
       (SELECT COUNT(*) FROM scores sc WHERE sc.student_id = s.id) AS 과목수
FROM students s;
```

학생 5명이면 5번 실행됩니다. 학생이 100만 명이면 100만 번 실행됩니다. 같은 결과를 조인+`GROUP BY`로 구하면 한 번에 끝납니다.

```sql
SELECT s.name, COUNT(sc.id) AS 과목수
FROM students s
LEFT JOIN scores sc ON s.id = sc.student_id
GROUP BY s.id, s.name;
```

`LEFT JOIN`을 쓴 이유는 성적이 없는 학생도 `0`으로 나오게 하기 위해서입니다.

### 3) 서브쿼리 별명 누락

`FROM` 절에 서브쿼리를 쓰면 **별명이 필수**입니다.

```sql
SELECT * FROM (SELECT name FROM students) AS t;   -- OK
SELECT * FROM (SELECT name FROM students);        -- ERROR 1248
```

---

## 10. 오늘 실습 전체 코드

```sql
USE school;

SELECT * FROM scores WHERE score > (SELECT AVG(score) FROM scores);

SELECT name FROM students
WHERE id IN (SELECT student_id FROM scores
             WHERE subject_id = (SELECT id FROM subjects WHERE subject_name = 'SQL'));

SELECT name FROM students
WHERE id IN (SELECT student_id FROM scores
             WHERE score = (SELECT MAX(score) FROM scores));

SELECT s.name FROM students s
WHERE EXISTS (SELECT 1 FROM scores sc WHERE sc.student_id = s.id AND sc.score >= 90);

SELECT s.name FROM students s
WHERE NOT EXISTS (SELECT 1 FROM scores sc WHERE sc.student_id = s.id);

SELECT s.name, sc.score,
       (SELECT subject_name FROM subjects WHERE id = sc.subject_id) AS 과목
FROM scores sc JOIN students s ON sc.student_id = s.id
ORDER BY sc.score DESC LIMIT 4;
```

---

## 마무리

- 서브쿼리는 `SELECT` 안의 `SELECT`이고, **안쪽부터** 실행된다.
- 값 하나면 `=`, 여러 값이면 `IN`, 존재 여부면 `EXISTS`.
- 바깥 행을 참조하는 서브쿼리를 상관 서브쿼리라고 하며, 행마다 실행된다.
- 값 하나를 조건으로 쓰는 문제는 서브쿼리가, 여러 표의 컬럼을 나란히 보여주는 문제는 JOIN이 읽기 쉽다.
- `NOT IN`에 NULL이 섞이면 결과가 0행이 된다 → `NOT EXISTS`를 쓴다.

다음 편에서는 **자주 쓰는 SELECT 문에 이름을 붙여 저장하는 `VIEW`** 와, 검색 속도를 바꾸는 **`INDEX`** 를 다룹니다. 3개 테이블 JOIN을 매번 쓰지 않아도 되는 방법이 여기 있습니다.

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 9편 3개 테이블 JOIN](/database/sql-practice-09-three-table-join/) · **10편 · 서브쿼리** · [시리즈 전체 보기](/categories/#database) · [11편 VIEW와 INDEX →](/database/sql-practice-11-view-index/)
