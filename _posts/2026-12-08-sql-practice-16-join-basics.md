---
layout: single
title: "[SQL 실습 #16] MySQL JOIN 기초 | 두 테이블을 연결해서 조회하기"
excerpt: "학생 명단과 성적표를 책상 위에 펼쳐 같은 번호끼리 맞추는 JOIN. INNER JOIN과 ON 조건, 테이블 별칭, WHERE·ORDER BY 조합, LEFT JOIN으로 성적 없는 학생 찾기까지 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 데이터 분석]
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 15편 테이블 관계 FOREIGN KEY](/database/sql-practice-15-foreign-key/) · **16편 · JOIN 기초** · [시리즈 전체 보기](/categories/#database) · [17편 3개 테이블 JOIN →](/database/sql-practice-17-three-table-join/)

![JOIN을 설명하는 김부장 표지](/assets/images/sql-practice/16-poster.jpg)

*"JOIN은 학생 명단과 성적표를 책상 위에 함께 펼쳐놓고, 같은 학생 번호끼리 맞춰 보는 작업입니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 `FOREIGN KEY`로 두 테이블 사이의 관계를 만드는 방법을 배웠습니다.

```sql
FOREIGN KEY (student_id) REFERENCES students(id)
```

`students`에는 학생 정보가, `scores`에는 성적 정보가 있었습니다. 그런데 문제가 하나 있었습니다. **`scores`만 조회하면 학생 이름이 보이지 않고 `student_id`만 보입니다.**

```text
student_id = 1
```

이 숫자가 누구를 의미하는지 알려면 `students`를 다시 봐야 합니다. 이럴 때 사용하는 것이 바로 **JOIN**입니다.

---

## 오늘의 목표

1. `JOIN`이 무엇인지 이해하기
2. 두 테이블을 나누어 저장하는 이유 복습하기
3. `students`와 `scores` 테이블 만들기
4. `INNER JOIN`으로 연결된 데이터 조회하기
5. `ON` 조건의 의미 이해하기
6. 테이블 별칭 사용하기
7. `WHERE`와 `JOIN` 함께 사용하기
8. `ORDER BY`와 `JOIN` 함께 사용하기
9. `LEFT JOIN` 맛보기
10. `JOIN` 사용 시 자주 발생하는 실수 정리하기

> **JOIN은 관계가 있는 두 테이블을 연결해서 필요한 컬럼을 한 번에 조회하는 SQL 문법입니다.**

---

## 1. JOIN이 왜 필요할까?

학생 정보와 성적 정보를 하나의 테이블에 모두 넣을 수도 있습니다.

| 학생이름 | 학년 | 학과 | 과목 | 점수 |
|---|---|---:|---|---:|
| 김부장 | 3 | 컴퓨터과 | SQL | 85 |
| 김부장 | 3 | 컴퓨터과 | Linux | 90 |
| 혼이 | 1 | 영혼반 | SQL | 95 |

보기에는 편합니다. 하지만 같은 학생 정보가 계속 반복됩니다. 김부장이 과목을 5개 듣는다면 이름·학년·학과가 5번 반복됩니다.

그래서 보통은 테이블을 나눕니다.

```text
students → 학생 정보 저장
scores   → 성적 정보 저장
```

하지만 나누어 저장하면 조회할 때 다시 연결해야 합니다. 그때 사용하는 것이 `JOIN`입니다.

---

## 2. 실습 테이블 만들기

외래키 관계가 있을 수 있으므로 자식 테이블인 `scores`를 먼저 삭제합니다.

```sql
USE school;
DROP TABLE IF EXISTS scores;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50)
);

CREATE TABLE scores (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  subject    VARCHAR(50) NOT NULL,
  score      INT CHECK (score BETWEEN 0 AND 100),
  FOREIGN KEY (student_id) REFERENCES students(id)
);
```

핵심은 이 부분입니다.

```sql
FOREIGN KEY (student_id) REFERENCES students(id)
```

`scores.student_id`가 `students.id`를 참조한다는 뜻입니다.

---

## 3. 실습 데이터 입력하기

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('김부장',   3, '컴퓨터과'),
       ('혼이',     1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스',   3, '서버반'),
       ('파이썬',   1, '프로그래밍반');

SELECT id, name, grade, class_name FROM students;

INSERT INTO scores (student_id, subject, score)
VALUES (1, 'SQL',    85),
       (1, 'Linux',  90),
       (2, 'SQL',    95),
       (3, 'Python', 88),
       (4, 'Linux',  92);

SELECT id, student_id, subject, score FROM scores;
```

![학생 데이터](/assets/images/sql-practice/16-select-data.png)

*학생 5명이 등록되었습니다.*

![성적 데이터](/assets/images/sql-practice/16-scores.png)

*scores에는 학생 이름이 없고 student_id만 있습니다.*

이제 이 `student_id`를 이용해 학생 이름과 성적을 함께 조회해 보겠습니다.

---

## 4. INNER JOIN 기본 문법

```sql
SELECT 컬럼명
FROM 테이블1
INNER JOIN 테이블2
ON 테이블1.컬럼 = 테이블2.컬럼;
```

```sql
SELECT students.name, scores.subject, scores.score
FROM students
INNER JOIN scores
ON students.id = scores.student_id;
```

![INNER JOIN 결과](/assets/images/sql-practice/16-join-result.png)

*학생 이름, 과목, 점수가 함께 나옵니다.*

이제 `student_id` 숫자만 보이는 것이 아니라 학생 이름·과목·점수를 함께 볼 수 있습니다.

김부장식으로 말하면 이렇습니다.

> **"성적표에 적힌 학생 번호를 보고, 학생 명단에서 이름을 찾아 붙인 겁니다."**

---

## 5. ON 조건 이해하기

`JOIN`에서 가장 중요한 부분은 `ON`입니다.

```sql
ON students.id = scores.student_id
```

> students 테이블의 id와 scores 테이블의 student_id가 같은 행끼리 연결한다.

```text
students.id = 1  →  김부장
scores.student_id = 1  →  SQL 85, Linux 90
```

`ON` 조건을 잘못 쓰면 엉뚱한 데이터가 연결될 수 있습니다.

> 💡 `ON`에 `WHERE` 조건을 같이 쓰면 `INNER JOIN`에서는 결과가 같지만, `LEFT JOIN`에서는 의미가 달라집니다. 오늘 뒤에서 다시 다룹니다.

---

## 6. INNER JOIN은 연결되는 데이터만 보여준다

`students`에는 파이썬 학생(`id = 5`)이 있습니다. 하지만 `scores`에는 `student_id = 5`인 성적이 없습니다. 그래서 `INNER JOIN` 결과에는 파이썬이 나오지 않습니다.

```text
INNER JOIN → 양쪽 테이블에서 연결 조건이 맞는 데이터만 조회한다.
```

김부장식으로 말하면 이렇습니다.

> **"학생 명단에도 있고 성적표에도 있는 학생만 결과에 나타나는 겁니다."**

---

## 7. 테이블 별칭 사용하기

테이블 이름이 길면 SQL문이 복잡해 보입니다. 이럴 때 별칭을 붙입니다.

```sql
SELECT s.name, sc.subject, sc.score
FROM students AS s
INNER JOIN scores AS sc
ON s.id = sc.student_id;
```

`AS`는 생략할 수도 있습니다(예: `FROM students s`). 처음 배울 때는 `AS`를 쓰는 편이 더 명확합니다.

![별칭을 쓴 JOIN](/assets/images/sql-practice/16-join-alias.png)

*별칭을 쓰면 컬럼이 어느 테이블 소속인지 짧게 표시할 수 있습니다.*

---

## 8. 원하는 컬럼만 보기 좋게 출력하기

```sql
SELECT
  s.name       AS 학생이름,
  s.grade      AS 학년,
  s.class_name AS 학과,
  sc.subject   AS 과목,
  sc.score     AS 점수
FROM students AS s
INNER JOIN scores AS sc
ON s.id = sc.student_id;
```

```text
+----------+------+--------------+--------+------+
| 학생이름 | 학년 | 학과         | 과목   | 점수 |
+----------+------+--------------+--------+------+
| 김부장   |    3 | 컴퓨터과     | SQL    |   85 |
| 김부장   |    3 | 컴퓨터과     | Linux  |   90 |
| 혼이     |    1 | 영혼반       | SQL    |   95 |
| 라즈베리 |    2 | 임베디드반   | Python |   88 |
| 리눅스   |    3 | 서버반       | Linux  |   92 |
+----------+------+--------------+--------+------+
```

---

## 9. WHERE와 JOIN 함께 사용하기

SQL 과목 성적만 보고 싶다면 이렇게 합니다.

```sql
SELECT
  s.name AS 학생이름,
  sc.subject AS 과목,
  sc.score AS 점수
FROM students AS s
INNER JOIN scores AS sc
ON s.id = sc.student_id
WHERE sc.subject = 'SQL';
```

점수가 90점 이상인 데이터만 조회할 수도 있습니다.

```sql
SELECT
  s.name AS 학생이름,
  sc.subject AS 과목,
  sc.score AS 점수
FROM students AS s
INNER JOIN scores AS sc
ON s.id = sc.student_id
WHERE sc.score >= 90;
```

김부장식으로 말하면 이렇습니다.

> **"먼저 학생 명단과 성적표를 연결하고, 그중 필요한 조건만 골라 보는 겁니다."**

---

## 10. ORDER BY와 JOIN 함께 사용하기

```sql
SELECT
  s.name AS 학생이름,
  sc.subject AS 과목,
  sc.score AS 점수
FROM students AS s
INNER JOIN scores AS sc
ON s.id = sc.student_id
ORDER BY sc.score DESC;
```

학생 이름순으로 정렬하고, 같은 학생 안에서는 점수 높은 순서로 정렬할 수도 있습니다.

```sql
ORDER BY s.name ASC, sc.score DESC
```

> 💡 `ORDER BY`에 `s.name`처럼 테이블 별칭을 붙이면 "어느 테이블의 name인지"가 분명해집니다. 두 테이블에 같은 이름의 컬럼이 있을 때 특히 중요합니다.

---

## 11. LEFT JOIN 맛보기

`INNER JOIN`은 양쪽에 연결되는 데이터만 보여줍니다. 그래서 성적이 없는 파이썬 학생은 결과에 나오지 않았습니다. 하지만 **학생 명단은 모두 보여주고, 성적이 있으면 붙이고 없으면 NULL로 표시**하고 싶을 때가 있습니다.

```sql
SELECT
  s.name AS 학생이름,
  sc.subject AS 과목,
  sc.score AS 점수
FROM students AS s
LEFT JOIN scores AS sc
ON s.id = sc.student_id;
```

![LEFT JOIN 결과](/assets/images/sql-practice/16-left-join.png)

*파이썬 학생은 과목과 점수가 NULL로 나옵니다.*

```text
LEFT JOIN
→ 왼쪽 테이블의 데이터는 모두 보여준다.
→ 오른쪽 테이블에 연결되는 데이터가 있으면 붙인다.
→ 없으면 NULL로 표시한다.
```

여기서 왼쪽 테이블은 `FROM` 뒤에 먼저 쓴 테이블입니다.

김부장식으로 말하면 이렇습니다.

> **"학생 명단은 전부 펼쳐두고, 성적표가 있는 학생은 옆에 붙이고, 없는 학생은 빈칸으로 남겨두는 겁니다."**

---

## 12. INNER JOIN과 LEFT JOIN 차이

| JOIN | 보여주는 행 |
|---|---|
| `INNER JOIN` | 양쪽에 연결되는 데이터만 |
| `LEFT JOIN` | 왼쪽 테이블 전부, 오른쪽은 있으면 붙이고 없으면 NULL |

학생 중 성적이 없는 학생까지 확인하고 싶다면 `LEFT JOIN`, 성적이 있는 학생만 보고 싶다면 `INNER JOIN`이 맞습니다.

---

## 13. 성적이 없는 학생만 찾기

`LEFT JOIN`을 활용하면 성적이 없는 학생만 찾을 수 있습니다.

```sql
SELECT
  s.id,
  s.name,
  s.grade,
  s.class_name
FROM students AS s
LEFT JOIN scores AS sc
ON s.id = sc.student_id
WHERE sc.id IS NULL;
```

> students는 모두 조회한다. scores와 연결되는 데이터가 있으면 붙인다. 그런데 scores.id가 NULL인 데이터만 찾는다. 즉, 성적 데이터가 없는 학생만 찾는다.

결과에는 파이썬 학생이 나옵니다.

김부장식으로 말하면 이렇습니다.

> **"학생 명단에는 있는데 성적표가 없는 학생을 찾는 겁니다."**

> 💡 `WHERE sc.student_id IS NULL` 대신 `sc.id IS NULL`을 쓰는 이유는, 외래키 컬럼이 NULL일 수도 있기 때문입니다. **자식 표의 기본키**로 판단하는 것이 정확합니다.

---

## 14. JOIN과 집계 함수 함께 사용하기

학생별 평균 점수를 구해 보겠습니다.

```sql
SELECT
  s.name AS 학생이름,
  ROUND(AVG(sc.score), 1) AS 평균점수
FROM students AS s
INNER JOIN scores AS sc
ON s.id = sc.student_id
GROUP BY s.id, s.name;
```

![JOIN 후 학생별 평균](/assets/images/sql-practice/16-join-avg.png)

*김부장 87.5, 혼이 95.0, 라즈베리 88.0, 리눅스 92.0입니다.*

`GROUP BY s.id, s.name`은 학생별로 묶어 평균을 구한다는 뜻입니다. 성적이 없는 학생까지 포함하고 싶다면 `LEFT JOIN`을 사용합니다.

```sql
SELECT
  s.name AS 학생이름,
  ROUND(AVG(sc.score), 1) AS 평균점수
FROM students AS s
LEFT JOIN scores AS sc
ON s.id = sc.student_id
GROUP BY s.id, s.name;
```

이 경우 성적이 없는 학생의 평균점수는 NULL로 나옵니다.

> 💡 `GROUP BY`에 `s.id`까지 같이 쓰는 이유는 **동명이인 문제**를 막기 위해서입니다. `s.name`만 쓰면 MySQL은 두 명의 김부장을 같은 사람처럼 묶을 수 있습니다. 이름표만 보고 묶으면 동명이인이 섞일 수 있으니, 학생 번호표까지 같이 봐야 정확합니다.

---

## 15. JOIN 사용 시 자주 발생하는 실수

| 실수 | 잘못된 예 | 올바른 예 |
|---|---|---|
| `ON` 조건 누락 | `INNER JOIN scores;` | `... ON s.id = sc.student_id` |
| 엉뚱한 컬럼 연결 | `ON s.id = sc.id` | `ON s.id = sc.student_id` |
| 같은 이름 컬럼 방치 | `SELECT id, name ...` | `s.id`, `sc.id` |
| `INNER`/`LEFT` 혼동 | 성적 없는 학생 누락 | 목적에 맞게 선택 |
| `LEFT JOIN` 뒤 `WHERE` | `WHERE sc.score >= 90` | `WHERE sc.score >= 90 OR sc.score IS NULL` |

### LEFT JOIN 뒤 WHERE 조건 주의

```sql
-- 성적이 없는 학생이 다시 빠진다
SELECT s.name, sc.subject, sc.score
FROM students AS s
LEFT JOIN scores AS sc
ON s.id = sc.student_id
WHERE sc.score >= 90;
```

`WHERE sc.score >= 90`은 NULL 행을 걸러내므로, `LEFT JOIN`으로 데려온 성적 없는 학생이 사라집니다.

```sql
-- 성적 없는 학생까지 유지
SELECT s.name, sc.subject, sc.score
FROM students AS s
LEFT JOIN scores AS sc
ON s.id = sc.student_id
WHERE sc.score >= 90 OR sc.score IS NULL;
```

> 이 부분은 처음에는 조금 어렵게 느껴질 수 있습니다. 오늘은 이렇게만 기억해도 충분합니다. **LEFT JOIN으로 NULL이 나올 수 있는데, WHERE 조건을 잘못 걸면 그 NULL 행이 다시 제외될 수 있다.**

---

## 16. 오늘 실습 코드 전체 정리

```sql
USE school;
DROP TABLE IF EXISTS scores;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  grade INT,
  class_name VARCHAR(50)
);

CREATE TABLE scores (
  id INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  subject VARCHAR(50) NOT NULL,
  score INT CHECK (score BETWEEN 0 AND 100),
  FOREIGN KEY (student_id) REFERENCES students(id)
);

INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과'),
       ('혼이', 1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스', 3, '서버반'),
       ('파이썬', 1, '프로그래밍반');

INSERT INTO scores (student_id, subject, score)
VALUES (1, 'SQL', 85),
       (1, 'Linux', 90),
       (2, 'SQL', 95),
       (3, 'Python', 88),
       (4, 'Linux', 92);

SELECT id, name, grade, class_name FROM students;
SELECT id, student_id, subject, score FROM scores;

-- INNER JOIN 기본
SELECT students.name, scores.subject, scores.score
FROM students
INNER JOIN scores
ON students.id = scores.student_id;

-- 별칭 사용
SELECT s.name, sc.subject, sc.score
FROM students AS s
INNER JOIN scores AS sc ON s.id = sc.student_id;

-- 보기 좋은 컬럼명
SELECT
  s.name AS 학생이름,
  s.grade AS 학년,
  s.class_name AS 학과,
  sc.subject AS 과목,
  sc.score AS 점수
FROM students AS s
INNER JOIN scores AS sc
ON s.id = sc.student_id;

-- SQL 과목만
SELECT s.name AS 학생이름, sc.subject AS 과목, sc.score AS 점수
FROM students AS s
INNER JOIN scores AS sc ON s.id = sc.student_id
WHERE sc.subject = 'SQL';

-- 90점 이상
SELECT s.name AS 학생이름, sc.subject AS 과목, sc.score AS 점수
FROM students AS s
INNER JOIN scores AS sc ON s.id = sc.student_id
WHERE sc.score >= 90;

-- 점수 높은 순서
SELECT s.name AS 학생이름, sc.subject AS 과목, sc.score AS 점수
FROM students AS s
INNER JOIN scores AS sc ON s.id = sc.student_id
ORDER BY sc.score DESC;

-- LEFT JOIN
SELECT s.name AS 학생이름, sc.subject AS 과목, sc.score AS 점수
FROM students AS s
LEFT JOIN scores AS sc ON s.id = sc.student_id;

-- 성적이 없는 학생
SELECT s.id, s.name, s.grade, s.class_name
FROM students AS s
LEFT JOIN scores AS sc ON s.id = sc.student_id
WHERE sc.id IS NULL;

-- 학생별 평균
SELECT s.name AS 학생이름, ROUND(AVG(sc.score), 1) AS 평균점수
FROM students AS s
INNER JOIN scores AS sc ON s.id = sc.student_id
GROUP BY s.id, s.name;

-- 성적 없는 학생까지 포함한 평균
SELECT s.name AS 학생이름, ROUND(AVG(sc.score), 1) AS 평균점수
FROM students AS s
LEFT JOIN scores AS sc ON s.id = sc.student_id
GROUP BY s.id, s.name;
```

---

## 김부장의 정리

- `JOIN`은 관계가 있는 두 테이블을 연결해서 조회하는 문법이다.
- `FOREIGN KEY`로 관계를 만들고, `JOIN`으로 함께 조회한다.
- `INNER JOIN`은 양쪽에 연결되는 데이터만 보여준다.
- `LEFT JOIN`은 왼쪽 테이블의 데이터를 모두 보여준다.
- `ON`은 두 테이블을 어떤 기준으로 연결할지 정하는 조건이다.
- 테이블 별칭을 사용하면 SQL문이 짧고 읽기 쉬워진다.
- `JOIN` 결과에도 `WHERE`, `ORDER BY`, `GROUP BY`를 사용할 수 있다.
- 연결 데이터가 없는 행을 찾을 때는 `LEFT JOIN` + `IS NULL`이 유용하다.

김부장식으로 다시 정리하면 이렇습니다.

> **FOREIGN KEY는 테이블을 연결하는 끈이고, JOIN은 그 끈을 따라가며 두 서류철을 함께 펼쳐 보는 방법입니다.**

---

## 마무리

처음에는 `student_id` 숫자만 보였습니다. 하지만 `JOIN`을 사용하니 그 숫자가 어떤 학생을 의미하는지 이름과 함께 볼 수 있습니다. 또 `LEFT JOIN`으로 성적이 없는 학생까지 확인할 수 있습니다.

```sql
SELECT s.name, sc.subject, sc.score
FROM students AS s
LEFT JOIN scores AS sc
ON s.id = sc.student_id;
```

데이터베이스에서 테이블을 나누는 이유는 데이터를 더 깔끔하고 안전하게 관리하기 위해서입니다. 그리고 나눈 테이블을 다시 의미 있게 연결해서 보는 방법이 바로 `JOIN`입니다.

김부장도 오늘은 학생 명단과 성적표를 나란히 펼쳐놓고 말합니다.

> "이제야 성적표에 이름이 붙는군. 숫자만 보던 데이터가 사람처럼 보이기 시작하네."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 15편 테이블 관계 FOREIGN KEY](/database/sql-practice-15-foreign-key/) · **16편 · JOIN 기초** · [시리즈 전체 보기](/categories/#database) · [17편 3개 테이블 JOIN →](/database/sql-practice-17-three-table-join/)

**다음 시간 예고** — [SQL 실습 #17] MySQL 3개 테이블 JOIN. 학생·과목·성적 테이블을 연결해 "누가 어떤 과목에서 몇 점"을 한 번에 조회합니다.
