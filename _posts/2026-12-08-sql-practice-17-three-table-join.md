---
layout: single
title: "[SQL 실습 #17] MySQL 3개 테이블 JOIN 기초 | 학생·과목·성적 테이블 연결하기"
excerpt: "과목명을 성적표에 직접 적으면 왜 문제가 될까요. 과목을 별도 테이블로 분리하고, 외래키 두 개를 가진 scores를 가운데 두고 JOIN을 두 번 이어 '누가 어떤 과목에서 몇 점'을 조회합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 데이터 분석]
redirect_from:
  - "/database/sql-practice-09-three-table-join/"
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 16편 JOIN 기초](/database/sql-practice-16-join-basics/) · **17편 · 3개 테이블 JOIN** · [시리즈 전체 보기](/categories/#database) · [18편 서브쿼리 기초 →](/database/sql-practice-18-subquery-basics/)

![3개 테이블 JOIN을 설명하는 김부장 표지](/assets/images/sql-practice/17-poster.jpg)

*"학생 명단, 과목 목록, 성적표를 따로 보관하되, 필요할 때는 번호표를 맞춰 한 장의 종합표처럼 보는 겁니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 `JOIN`으로 두 테이블을 연결해 조회했습니다.

```sql
SELECT s.name, sc.subject, sc.score
FROM students AS s
INNER JOIN scores AS sc
ON s.id = sc.student_id;
```

그런데 지난 글의 구조에는 한 가지 아쉬운 점이 있었습니다. **`scores`에 과목명이 직접 들어가 있었습니다.**

| student_id | subject | score |
|---:|---|---:|
| 1 | SQL | 85 |
| 1 | Linux | 90 |
| 2 | SQL | 95 |

처음 실습할 때는 괜찮습니다. 하지만 데이터가 많아지면 문제가 생깁니다.

- 누군가는 `SQL`, 누군가는 `sql`, 또 누군가는 `MySQL`로 입력하면 **같은 과목이 세 개로 갈라집니다.**
- 과목 설명·담당 교사·과목 코드 같은 정보가 필요해지면 `scores`가 점점 복잡해집니다.
- 과목명을 바꾸려면 성적 행을 전부 고쳐야 하고, 오타 하나가 통계를 망칩니다.

그래서 이번 글에서는 테이블을 하나 더 나눕니다.

```text
students → 학생 정보
subjects → 과목 정보
scores   → 학생별 과목 점수
```

오늘은 이 세 개의 테이블을 `JOIN`으로 연결해서 조회해 보겠습니다.

---

## 오늘의 목표

1. 3개 테이블로 나누는 이유 이해하기
2. `students` 테이블 만들기
3. `subjects` 테이블 만들기
4. `scores` 테이블 만들기
5. 두 개의 `FOREIGN KEY` 이해하기
6. `students`, `subjects`, `scores` 3개 테이블 JOIN하기
7. 학생 이름, 과목명, 점수를 한 번에 조회하기
8. 특정 학생의 성적 조회하기
9. 특정 과목의 성적 조회하기
10. 3개 테이블 JOIN에서 자주 발생하는 실수 정리하기

> **3개 테이블 JOIN은 여러 테이블에 나누어 저장된 데이터를 공통된 키를 기준으로 연결해서 하나의 결과처럼 조회하는 방법입니다.**

---

## 1. 왜 과목 테이블을 따로 만들까?

지난 글에서는 `scores`에 과목명을 직접 넣었습니다.

```sql
CREATE TABLE scores (
  id INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  subject VARCHAR(50) NOT NULL,
  score INT
);
```

단순해서 이해하기 쉽습니다. 하지만 과목명이 반복됩니다(`SQL`, `SQL`, `SQL`, `Linux`, `Linux`…). 반복되면 이런 문제가 생깁니다.

1. 같은 과목명이 여러 번 저장된다.
2. 오타가 생길 수 있다.
3. 과목 정보를 따로 관리하기 어렵다.
4. 과목명이 바뀌면 여러 데이터를 수정해야 할 수 있다.

그래서 과목 정보를 따로 관리하는 `subjects` 테이블을 만듭니다. `scores`에는 과목명 대신 **과목 번호(`subject_id`)** 를 저장합니다.

| 구분 | 저장하는 것 |
|---|---|
| `subjects` | 과목 번호, 과목명 |
| `scores` | 학생 번호, 과목 번호, 점수 |

이렇게 하면 과목명은 `subjects`에서 **한 번만** 관리하면 됩니다.

> 💡 이런 설계를 **정규화**라고 합니다. 같은 값을 한 곳에서만 관리해 중복과 불일치를 줄이는 것이 목적입니다. 자세한 개념은 [엑셀에서 SQL까지: 데이터베이스 입문 가이드](/database/db1/)를 참고하세요.

---

## 2. 세 테이블의 역할

| 테이블 | 저장하는 것 | 주요 컬럼 |
|---|---|---|
| `students` | 학생 기본 정보 | `id`, `name`, `grade`, `class_name` |
| `subjects` | 과목 목록 | `id`, `subject_name` |
| `scores` | 누가 어떤 과목에서 몇 점 | `student_id`, `subject_id`, `score` |

```text
students (1) ──┐
                ├── scores (N) ── subjects (1)
subjects (1) ──┘
```

`scores.student_id`는 `students.id`를, `scores.subject_id`는 `subjects.id`를 가리킵니다. 즉, **`scores`는 학생과 과목을 이어주는 연결 테이블** 역할을 합니다.

김부장식으로 말하면 이렇습니다.

> **"성적표에는 학생 번호와 과목 번호가 적혀 있고, 그 번호를 보고 학생 명단과 과목 목록을 찾아가는 겁니다."**

---

## 3. 기존 테이블 삭제하기

외래키 관계가 있을 수 있으므로 자식 테이블인 `scores`를 먼저 삭제합니다.

```sql
USE school;

DROP TABLE IF EXISTS scores;
DROP TABLE IF EXISTS subjects;
DROP TABLE IF EXISTS students;
```

> 자식 `scores` 삭제 → 부모 `subjects` 삭제 → 부모 `students` 삭제 순서입니다. 부모를 먼저 지우면 외래키 때문에 오류가 납니다.

---

## 4. students 테이블 만들기

```sql
CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50)
);
```

`id`는 학생을 구분하는 기본키입니다.

## 5. subjects 테이블 만들기

```sql
CREATE TABLE subjects (
  id           INT AUTO_INCREMENT PRIMARY KEY,
  subject_name VARCHAR(50) NOT NULL UNIQUE
);
```

`subject_name`에는 `UNIQUE`를 붙였습니다. 같은 과목명이 중복해서 들어오는 것을 막습니다. `SQL` 과목을 두 번 넣으려고 하면 오류가 납니다.

김부장식으로 말하면 이렇습니다.

> **"과목 목록표에 같은 과목 이름이 두 번 올라가지 않게 막는 겁니다."**

---

## 6. scores 테이블 만들기

```sql
CREATE TABLE scores (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  subject_id INT NOT NULL,
  score      INT CHECK (score BETWEEN 0 AND 100),
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (subject_id) REFERENCES subjects(id)
);
```

가장 중요한 부분은 **외래키가 두 개**라는 점입니다.

```sql
FOREIGN KEY (student_id) REFERENCES students(id),
FOREIGN KEY (subject_id) REFERENCES subjects(id)
```

- `scores.student_id`는 `students.id`를 참조한다.
- `scores.subject_id`는 `subjects.id`를 참조한다.

즉, `scores`에는 실제로 존재하는 학생 번호와 과목 번호만 넣을 수 있습니다.

---

## 7. 테이블 구조 확인하기

```sql
SHOW TABLES;
DESC students;
DESC subjects;
DESC scores;
```

![세 테이블 구조](/assets/images/sql-practice/17-desc.png)

*scores에 `student_id`, `subject_id`가 있으면 3개 테이블 JOIN 준비가 된 것입니다.*

---

## 8. 학생 데이터 입력하기

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('김부장',   3, '컴퓨터과'),
       ('혼이',     1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스',   3, '서버반'),
       ('파이썬',   1, '프로그래밍반');

SELECT id, name, grade, class_name FROM students;
```

## 9. 과목 데이터 입력하기

```sql
INSERT INTO subjects (subject_name)
VALUES ('SQL'), ('Linux'), ('Python'), ('Java');

SELECT id, subject_name FROM subjects;
```

![과목 목록](/assets/images/sql-practice/17-subjects.png)

*이제 과목도 번호로 관리할 수 있습니다. SQL → 1, Linux → 2, Python → 3, Java → 4.*

## 10. 성적 데이터 입력하기

학생 이름이나 과목명을 직접 넣지 않고, **학생 번호와 과목 번호**를 넣습니다.

```sql
INSERT INTO scores (student_id, subject_id, score)
VALUES (1, 1, 85),
       (1, 2, 90),
       (1, 3, 88),
       (2, 1, 95),
       (2, 4, 92),
       (3, 3, 88),
       (4, 2, 92),
       (4, 1, 80);

SELECT id, student_id, subject_id, score FROM scores;
```

숫자만 보면 조금 불편합니다.

```text
student_id = 1
subject_id = 1
score = 85
```

이것이 누구의 어떤 과목 점수인지 바로 알기 어렵습니다. 그래서 이제 3개 테이블을 JOIN합니다.

---

## 11. 3개 테이블 JOIN 기본

```sql
SELECT
  s.name          AS 학생이름,
  sub.subject_name AS 과목명,
  sc.score        AS 점수
FROM scores AS sc
JOIN students AS s
  ON sc.student_id = s.id
JOIN subjects AS sub
  ON sc.subject_id = sub.id;
```

```text
+----------+--------+------+
| 학생이름 | 과목명 | 점수 |
+----------+--------+------+
| 김부장   | SQL    |   85 |
| 김부장   | Linux  |   90 |
| 김부장   | Python |   88 |
| 혼이     | SQL    |   95 |
| 혼이     | Java   |   92 |
| 라즈베리 | Python |   88 |
| 리눅스   | Linux  |   92 |
| 리눅스   | SQL    |   80 |
+----------+--------+------+
```

![3개 테이블 JOIN 결과](/assets/images/sql-practice/17-three-join.png)

*숫자로만 보이던 성적표가 이해하기 쉬운 형태가 되었습니다.*

김부장식으로 말하면 이렇습니다.

> **"성적표의 학생 번호와 과목 번호를 보고, 학생 명단과 과목 목록에서 이름을 찾아 붙인 겁니다."**

---

## 12. JOIN 흐름 이해하기

```text
1. scores 테이블을 기준으로 본다.
2. scores.student_id와 students.id가 같은 학생 정보를 붙인다.
3. scores.subject_id와 subjects.id가 같은 과목 정보를 붙인다.
4. 학생 이름, 과목명, 점수를 출력한다.
```

여기서 `scores`가 중심 역할을 합니다. `scores` 안에 학생 번호와 과목 번호가 **모두** 들어 있기 때문입니다.

```text
scores.student_id → students.id
scores.subject_id → subjects.id
```

---

## 13. 테이블 별칭 다시 보기

| 별칭 | 테이블 |
|---|---|
| `s` | `students` |
| `sub` | `subjects` |
| `sc` | `scores` |

```sql
SELECT s.name, sub.subject_name, sc.score
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

별칭은 처음에는 낯설지만, JOIN이 길어질수록 꼭 필요해집니다.

김부장식으로 말하면 이렇습니다.

> **"학생 명단은 s, 과목 목록은 sub, 성적표는 sc라고 짧은 별명을 붙여두는 겁니다."**

---

## 14. 학년과 학과까지 함께 조회하기

```sql
SELECT
  s.name           AS 학생이름,
  s.grade          AS 학년,
  s.class_name     AS 학과,
  sub.subject_name AS 과목명,
  sc.score         AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

| 가져온 곳 | 컬럼 |
|---|---|
| `students` | 학생이름, 학년, 학과 |
| `subjects` | 과목명 |
| `scores` | 점수 |

이제 세 테이블의 정보가 하나의 결과표처럼 보입니다.

---

## 15. 특정 학생의 성적 조회하기

```sql
SELECT
  s.name AS 학생이름,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE s.name = '김부장';
```

`WHERE s.name = '김부장'`은 JOIN 결과 중 학생 이름이 김부장인 데이터만 보여달라는 뜻입니다. 하지만 실제 데이터에서는 이름이 중복될 수 있습니다. 더 정확하게 조회하려면 `id`를 사용하는 것이 안전합니다.

```sql
WHERE s.id = 1
```

---

## 16. 특정 과목의 성적 조회하기

```sql
SELECT
  s.name AS 학생이름,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sub.subject_name = 'SQL';
```

![SQL 과목 성적만 조회](/assets/images/sql-practice/17-three-join-where.png)

*김부장 85, 혼이 95, 리눅스 80입니다.*

과목명도 중복될 수 없도록 `subjects.subject_name`에 `UNIQUE`를 걸어두었기 때문에 과목 이름 기준 조회가 비교적 안전합니다. 그래도 내부적으로는 과목 번호인 `subject_id`를 기준으로 연결됩니다.

---

## 17. 점수 높은 순서로 정렬하기

```sql
SELECT
  s.name AS 학생이름,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
ORDER BY sc.score DESC;
```

학생 이름순으로 정렬하고, 같은 학생 안에서는 점수가 높은 순서로 정렬할 수도 있습니다.

```sql
ORDER BY s.name ASC, sc.score DESC
```

---

## 18. 과목별 평균 점수 맛보기

```sql
SELECT
  sub.subject_name AS 과목명,
  ROUND(AVG(sc.score), 1) AS 평균점수
FROM scores AS sc
JOIN subjects AS sub ON sc.subject_id = sub.id
GROUP BY sub.id, sub.subject_name;
```

![과목별 평균 점수](/assets/images/sql-practice/17-avg-by-subject.png)

*Java 92.0, Linux 91.0, Python 88.0, SQL 86.7입니다.*

`GROUP BY sub.id, sub.subject_name`을 사용한 이유는 과목별로 정확히 묶기 위해서입니다. 과목명만으로 묶을 수도 있어 보이지만, 데이터베이스에서는 고유 번호인 `sub.id`를 기준으로 묶는 것이 더 안전합니다.

김부장식으로 말하면 이렇습니다.

> **"과목 이름표만 보는 것보다, 과목 번호표까지 같이 봐야 더 정확합니다."**

---

## 19. 보너스: SELF JOIN 맛보기

같은 표를 두 번 조인하는 것도 가능합니다. 예를 들어 학생의 반 친구를 찾는다면 이렇게 씁니다.

```sql
SELECT
  a.name AS 학생,
  b.name AS 같은반친구
FROM students AS a
JOIN students AS b
  ON a.class_name = b.class_name
 AND a.id <> b.id;
```

같은 `students` 테이블을 `a`, `b` 두 별칭으로 나눠 붙이는 방식입니다. `a.id <> b.id`를 빼면 자기 자신도 결과에 나옵니다.

> 💡 SELF JOIN은 같은 표를 두 번 읽으므로 데이터가 크면 느립니다. 필요한 컬럼만 `SELECT`하고, `WHERE`로 먼저 범위를 좁히세요.

---

## 20. 3개 테이블 JOIN에서 자주 발생하는 실수

| 실수 | 잘못된 예 | 올바른 예 |
|---|---|---|
| JOIN 조건을 하나만 | `JOIN subjects AS sub;` | `... ON sc.subject_id = sub.id` |
| 연결 컬럼 혼동 | `ON sc.id = s.id` | `ON sc.student_id = s.id` |
| `id` 구분 없이 사용 | `SELECT id ...` | `s.id`, `sub.id`, `sc.id` |
| 이름으로 연결 | `ON s.name = ...` | `ON s.id = ...` |
| 숫자 ID만 보고 해석 | `student_id = 1` | JOIN으로 이름 확인 |

```sql
-- 잘못된 예: subjects 연결 조건이 없음
SELECT s.name, sub.subject_name, sc.score
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub;
```

세 테이블 모두 `id` 컬럼을 가지고 있습니다. 그래서 그냥 `id`라고 쓰면 어느 테이블의 `id`인지 헷갈릴 수 있습니다. 반드시 `s.id`, `sub.id`, `sc.id`처럼 구분해서 쓰세요.

> ⚠️ 이름이나 과목명으로 직접 연결할 수도 있어 보이지만, 실제로는 `id`로 연결하는 것이 안전합니다. 이름은 중복될 수 있고, 과목명은 변경될 수 있습니다. `id`는 고유한 기준으로 사용하기 좋습니다.

---

## 21. 오늘 실습 코드 전체 정리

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

CREATE TABLE subjects (
  id INT AUTO_INCREMENT PRIMARY KEY,
  subject_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE scores (
  id INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  subject_id INT NOT NULL,
  score INT CHECK (score BETWEEN 0 AND 100),
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (subject_id) REFERENCES subjects(id)
);

SHOW TABLES;
DESC students;
DESC subjects;
DESC scores;

INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과'),
       ('혼이', 1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스', 3, '서버반'),
       ('파이썬', 1, '프로그래밍반');

INSERT INTO subjects (subject_name)
VALUES ('SQL'), ('Linux'), ('Python'), ('Java');

INSERT INTO scores (student_id, subject_id, score)
VALUES (1, 1, 85),
       (1, 2, 90),
       (1, 3, 88),
       (2, 1, 95),
       (2, 4, 92),
       (3, 3, 88),
       (4, 2, 92),
       (4, 1, 80);

SELECT id, name, grade, class_name FROM students;
SELECT id, subject_name FROM subjects;
SELECT id, student_id, subject_id, score FROM scores;

-- 3개 테이블 JOIN 기본
SELECT
  s.name AS 학생이름,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;

-- 학년, 학과까지
SELECT
  s.name AS 학생이름,
  s.grade AS 학년,
  s.class_name AS 학과,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;

-- 특정 학생
SELECT s.name AS 학생이름, sub.subject_name AS 과목명, sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE s.name = '김부장';

-- 특정 과목
SELECT s.name AS 학생이름, sub.subject_name AS 과목명, sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sub.subject_name = 'SQL';

-- 점수 높은 순서
SELECT s.name AS 학생이름, sub.subject_name AS 과목명, sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
ORDER BY sc.score DESC;

-- 학생 이름순, 같은 학생 안에서는 점수 높은 순
SELECT s.name AS 학생이름, sub.subject_name AS 과목명, sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
ORDER BY s.name ASC, sc.score DESC;

-- 과목별 평균
SELECT sub.subject_name AS 과목명, ROUND(AVG(sc.score), 1) AS 평균점수
FROM scores AS sc
JOIN subjects AS sub ON sc.subject_id = sub.id
GROUP BY sub.id, sub.subject_name;
```

---

## 김부장의 정리

- `students`는 학생 정보, `subjects`는 과목 정보, `scores`는 학생별 과목 점수를 저장한다.
- `scores.student_id`는 `students.id`를, `scores.subject_id`는 `subjects.id`를 참조한다.
- 3개 테이블 JOIN은 `JOIN`을 두 번 사용해 연결한다.
- `ON` 조건은 테이블을 어떤 기준으로 연결할지 정한다.
- 숫자 ID만 있는 성적표도 JOIN하면 학생 이름과 과목명으로 볼 수 있다.
- 테이블이 3개 이상이면 별칭을 사용하는 것이 좋다.
- `s.id`, `sub.id`, `sc.id`처럼 어느 테이블의 컬럼인지 구분해서 쓰는 것이 안전하다.

김부장식으로 다시 정리하면 이렇습니다.

> **students는 학생 명단, subjects는 과목 목록, scores는 성적표입니다. JOIN은 이 세 서류철을 번호표 기준으로 맞춰 보는 작업입니다.**

---

## 마무리

처음에는 `scores`에 숫자만 보였습니다.

```text
student_id = 1
subject_id = 1
score = 85
```

하지만 3개 테이블을 JOIN하니 의미 있는 결과가 되었습니다.

```text
김부장  SQL  85점
```

관계형 데이터베이스에서는 데이터를 한 테이블에 모두 몰아넣기보다 역할에 따라 나누어 저장합니다. 그리고 나누어 저장된 데이터를 다시 연결해서 보는 방법이 `JOIN`입니다.

김부장도 오늘은 학생 명단, 과목 목록, 성적표를 나란히 펼쳐놓고 말합니다.

> "아… 이제 진짜 데이터베이스처럼 보이기 시작하는군. 따로 보관하고, 필요할 때 연결해서 보는 거였어."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 16편 JOIN 기초](/database/sql-practice-16-join-basics/) · **17편 · 3개 테이블 JOIN** · [시리즈 전체 보기](/categories/#database) · [18편 서브쿼리 기초 →](/database/sql-practice-18-subquery-basics/)

**다음 시간 예고** — [SQL 실습 #18] MySQL 서브쿼리 기초. "전체 평균보다 높은 점수를 받은 학생은?"처럼 **SELECT 안에 SELECT를 넣는 방법**을 실습합니다.
