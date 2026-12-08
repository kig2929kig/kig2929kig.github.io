---
layout: single
title: "[SQL 실습 #11] MySQL HAVING 기초 | GROUP BY 결과에 조건 걸기"
excerpt: "WHERE는 바구니에 담기 전에 고르고, HAVING은 바구니에 담은 뒤 결과를 보고 고릅니다. 학과별 평균 85점 이상, 학생 수 2명 이상, 합계 300점 이상 조건을 실습하고 절 순서를 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 데이터 분석]
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 10편 GROUP BY](/database/sql-practice-10-group-by/) · **11편 · HAVING** · [시리즈 전체 보기](/categories/#database) · [12편 기본키와 AUTO_INCREMENT →](/database/sql-practice-12-primary-key-auto-increment/)

![HAVING을 설명하는 김부장 표지](/assets/images/sql-practice/11-poster.jpg)

*"WHERE는 바구니에 담기 전에 골라내는 것이고, HAVING은 바구니에 담은 뒤 결과를 보고 골라내는 겁니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 `GROUP BY`를 배웠습니다.

```sql
SELECT grade, COUNT(*) AS 학생수
FROM students GROUP BY grade;
```

`GROUP BY`는 같은 값을 가진 데이터끼리 묶어서 집계할 때 사용하는 문법이었습니다. 학년별 학생 수, 학과별 평균 점수를 구할 수 있었습니다.

```sql
SELECT
  class_name,
  ROUND(AVG(score), 1) AS 평균점수
FROM students
GROUP BY class_name;
```

그런데 여기서 한 가지 질문이 생깁니다.

> "학과별 평균 점수를 구한 다음, 평균이 85점 이상인 학과만 보고 싶으면 어떻게 할까요?"

처음에는 `WHERE`를 쓰면 될 것 같습니다. 하지만 `GROUP BY`로 묶은 결과에 조건을 걸 때는 `WHERE`가 아니라 **HAVING**을 사용해야 합니다.

---

## 오늘의 목표

1. `HAVING`이 무엇인지 이해하기
2. `WHERE`와 `HAVING`의 차이 알기
3. 평균 점수가 85점 이상인 학과만 조회하기
4. 학생 수가 2명 이상인 학과만 조회하기
5. 학년별 평균 점수에 조건 걸기
6. `HAVING`과 `ORDER BY` 함께 사용하기
7. `WHERE`, `GROUP BY`, `HAVING` 함께 사용하기
8. 자주 발생하는 실수 정리하기

> **WHERE는 그룹으로 묶기 전에 조건을 걸고, HAVING은 GROUP BY로 묶은 결과에 조건을 겁니다.**

---

## 1. HAVING이란?

`HAVING`은 `GROUP BY`로 묶은 결과에 조건을 걸 때 사용합니다.

```sql
SELECT
  class_name,
  ROUND(AVG(score), 1) AS 평균점수
FROM students
GROUP BY class_name
HAVING AVG(score) >= 85;
```

이 SQL은 이렇게 해석합니다.

> students 테이블에서 class_name별로 데이터를 묶고, 각 학과의 평균 점수를 구한 다음, 평균 점수가 85 이상인 학과만 보여줘.

즉, `HAVING`은 **집계 결과를 보고 조건을 거는** 역할을 합니다.

---

## 2. 실습 데이터 준비하기

```sql
USE school;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50),
  score      INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO students (name, grade, class_name, score)
VALUES ('김부장',   3, '컴퓨터과',     85),
       ('혼이',     1, '영혼반',       90),
       ('라즈베리', 2, '임베디드반',   78),
       ('리눅스',   3, '서버반',       88),
       ('파이썬',   1, '프로그래밍반', 95),
       ('김코딩',   1, '컴퓨터과',     82),
       ('데이터왕', 2, '데이터베이스반', 91),
       ('홍길동',   2, '컴퓨터과',     76),
       ('이몽룡',   3, '데이터베이스반', 89),
       ('정렬이',   1, 'SQL반',       NULL),
       ('제한이',   2, 'SQL반',        84),
       ('그룹이',   3, '컴퓨터과',     92);

SELECT id, name, grade, class_name, score FROM students;
```

---

## 3. WHERE와 HAVING의 차이

둘 다 조건을 걸 때 사용하지만, 위치와 목적이 다릅니다.

| 절 | 조건을 거는 시점 | 예 |
|---|---|---|
| `WHERE` | `GROUP BY`로 묶기 **전**, 개별 행 | `WHERE score >= 80` |
| `HAVING` | `GROUP BY`로 묶은 **뒤**, 집계 결과 | `HAVING AVG(score) >= 85` |

점수가 80점 이상인 학생만 먼저 고르고 싶다면 `WHERE`를 사용합니다.

```sql
SELECT * FROM students WHERE score >= 80;
```

이것은 개별 학생 한 명 한 명의 점수를 보고 조건을 거는 것입니다. 반면 학과별 평균을 구한 뒤 평균이 85점 이상인 학과만 보고 싶다면 `HAVING`을 사용합니다.

김부장식으로 말하면 이렇습니다.

> **"WHERE는 학생 한 명 한 명을 보고 거르는 것, HAVING은 학과별 평균표를 만든 뒤 거르는 것입니다."**

---

## 4. 평균 점수가 85점 이상인 학과만 조회하기

먼저 학과별 평균 점수를 전체 조회합니다.

```sql
SELECT
  class_name,
  ROUND(AVG(score), 1) AS 평균점수
FROM students
GROUP BY class_name;
```

![학과별 평균 점수 전체](/assets/images/sql-practice/11-avg.png)

*컴퓨터과 83.8, 영혼반 90.0, 임베디드반 78.0, 서버반 88.0, 프로그래밍반 95.0, 데이터베이스반 90.0, SQL반 84.0입니다.*

이제 평균이 85점 이상인 학과만 조회합니다.

```sql
SELECT
  class_name,
  ROUND(AVG(score), 1) AS 평균점수
FROM students
GROUP BY class_name
HAVING AVG(score) >= 85;
```

![HAVING AVG(score) >= 85 결과](/assets/images/sql-practice/11-having-avg.png)

*컴퓨터과(83.8)와 SQL반(84.0)은 제외되고, 영혼반·서버반·프로그래밍반·데이터베이스반만 남습니다.*

---

## 5. 학생 수가 2명 이상인 학과만 조회하기

```sql
SELECT
  class_name, COUNT(*) AS 학생수
FROM students
GROUP BY class_name
HAVING COUNT(*) >= 2;
```

![HAVING COUNT(*) >= 2 결과](/assets/images/sql-practice/11-having-count.png)

*컴퓨터과 3명, SQL반 2명만 남습니다. `COUNT(*) >= 2`는 그룹 결과에 대한 조건이므로 `WHERE`가 아니라 `HAVING`입니다.*

---

## 6. 학년별 평균 점수가 85점 이상인 학년 조회하기

```sql
SELECT
  grade, ROUND(AVG(score), 1) AS 평균점수
FROM students
GROUP BY grade
HAVING AVG(score) >= 85;
```

```text
+-------+----------+
| grade | 평균점수 |
+-------+----------+
|     1 |     89.0 |
|     3 |     88.5 |
+-------+----------+
```

2학년의 평균은 82.3이므로 결과에서 제외됩니다.

김부장식으로 말하면 이렇습니다.

> **"학년별 성적표를 만든 다음, 평균 85점 이상인 학년만 남기는 겁니다."**

---

## 7. HAVING과 ORDER BY 함께 사용하기

`HAVING`으로 조건을 건 뒤 결과를 정렬할 수도 있습니다.

```sql
SELECT
  class_name, ROUND(AVG(score), 1) AS 평균점수
FROM students
GROUP BY class_name
HAVING AVG(score) >= 85
ORDER BY 평균점수 DESC;
```

![HAVING 뒤 ORDER BY로 정렬한 결과](/assets/images/sql-practice/11-having-order.png)

*프로그래밍반 95.0 → 영혼반 90.0 → 데이터베이스반 90.0 → 서버반 88.0 순입니다.*

SQL의 처리 순서는 이렇게 생각하면 됩니다.

1. `FROM`에서 테이블을 가져온다.
2. `GROUP BY`로 묶는다.
3. `HAVING`으로 그룹 결과를 걸러낸다.
4. `ORDER BY`로 정렬한다.

---

## 8. WHERE, GROUP BY, HAVING 함께 사용하기

점수가 80점 이상인 학생만 대상으로 학과별 평균을 구하고, 그중 평균이 88점 이상인 학과만 보고 싶다고 해보겠습니다.

```sql
SELECT
  class_name,
  COUNT(*) AS 학생수,
  ROUND(AVG(score), 1) AS 평균점수
FROM students
WHERE score >= 80
GROUP BY class_name
HAVING AVG(score) >= 88
ORDER BY 평균점수 DESC;
```

단계별로 이렇게 해석합니다.

1. `students`에서 `score`가 80 이상인 학생만 먼저 고른다.
2. 그 학생들을 `class_name`별로 묶는다.
3. 각 학과별 평균 점수를 계산한다.
4. 평균 점수가 88 이상인 학과만 남긴다.
5. 평균 점수가 높은 순서로 정렬한다.

| 조건 | 역할 |
|---|---|
| `WHERE score >= 80` | 개별 학생 점수를 기준으로 먼저 거른다 |
| `HAVING AVG(score) >= 88` | 학과별 평균을 계산한 뒤 거른다 |

김부장식으로 말하면 이렇습니다.

> **"WHERE는 먼저 학생을 골라내고, GROUP BY는 학과별로 묶고, HAVING은 학과별 결과를 보고 다시 골라내는 겁니다."**

---

## 9. HAVING에서 별명 사용할 수 있을까?

MySQL에서는 `HAVING`에서 `SELECT`의 별명을 사용할 수 있습니다.

```sql
SELECT
  class_name, ROUND(AVG(score), 1) AS 평균점수
FROM students
GROUP BY class_name
HAVING 평균점수 >= 85;
```

동작은 하지만, 초보 단계에서는 집계 함수를 직접 쓰는 방식이 더 명확합니다.

```sql
HAVING AVG(score) >= 85
```

다른 DBMS에서는 별명 사용 가능 여부가 다를 수 있고, 조건이 어떤 계산을 기준으로 하는지 직접 보이는 편이 좋기 때문입니다.

> 💡 `HAVING`에 별명을 쓰는 것은 MySQL에서는 동작하지만 표준 SQL은 아닙니다. 다른 DB로 옮길 가능성이 있다면 `HAVING AVG(score) >= 85`처럼 식을 그대로 쓰는 편이 안전합니다.

---

## 10. HAVING COUNT(*)와 HAVING COUNT(score)

학생 수 조건을 걸 때도 주의해야 합니다.

```sql
SELECT
  class_name,
  COUNT(*) AS 전체학생수,
  COUNT(score) AS 점수입력수
FROM students
GROUP BY class_name;
```

SQL반은 학생이 2명이지만 점수가 입력된 학생은 1명입니다. `정렬이`의 score가 NULL이기 때문입니다.

```sql
-- 전체 학생 수가 2명 이상인 학과
SELECT class_name, COUNT(*) AS 전체학생수
FROM students
GROUP BY class_name
HAVING COUNT(*) >= 2;

-- 점수를 입력한 학생이 2명 이상인 학과
SELECT class_name, COUNT(score) AS 점수입력수
FROM students
GROUP BY class_name
HAVING COUNT(score) >= 2;
```

둘은 결과가 다릅니다.

| 표현 | 세는 것 |
|---|---|
| `COUNT(*)` | 전체 행 개수 |
| `COUNT(score)` | score가 NULL이 아닌 행 개수 |

---

## 11. HAVING으로 합계 조건 걸기

평균뿐 아니라 합계에도 조건을 걸 수 있습니다.

```sql
SELECT grade, SUM(score) AS 점수합계
FROM students
GROUP BY grade
HAVING SUM(score) >= 300;
```

```text
+-------+----------+
| grade | 점수합계 |
+-------+----------+
|     2 |      329 |
|     3 |      354 |
+-------+----------+
```

1학년은 `정렬이`의 점수가 NULL이라 입력된 점수 합계가 267점입니다. 그래서 300점 이상 조건에 포함되지 않습니다.

---

## 12. HAVING으로 최고 점수 조건 걸기

```sql
SELECT class_name, MAX(score) AS 최고점수
FROM students
GROUP BY class_name
HAVING MAX(score) >= 90;
```

![HAVING MAX(score) >= 90 결과](/assets/images/sql-practice/11-having-max.png)

*영혼반 90, 프로그래밍반 95, 데이터베이스반 91, 컴퓨터과 92가 남습니다. HAVING은 COUNT·SUM·AVG·MAX·MIN 모두와 함께 쓸 수 있습니다.*

---

## 13. WHERE로 할 수 있는 조건, HAVING으로 해야 하는 조건

**WHERE로 하는 조건** — 개별 행의 값에 조건을 걸 때.

```sql
SELECT * FROM students WHERE grade = 1;
SELECT * FROM students WHERE score >= 80;
SELECT * FROM students WHERE class_name = '컴퓨터과';
```

한 행 한 행을 보고 판단할 수 있는 조건입니다.

**HAVING으로 해야 하는 조건** — 집계 함수 결과에 조건을 걸 때.

```sql
SELECT class_name, AVG(score) FROM students
GROUP BY class_name HAVING AVG(score) >= 85;

SELECT class_name, COUNT(*) FROM students
GROUP BY class_name HAVING COUNT(*) >= 2;

SELECT grade, SUM(score) FROM students
GROUP BY grade HAVING SUM(score) >= 300;
```

그룹으로 묶고 계산한 뒤에야 판단할 수 있는 조건입니다.

---

## 14. SQL 작성 순서 정리

```sql
SELECT 그룹기준컬럼, 집계함수
FROM 테이블명
WHERE 개별행조건
GROUP BY 그룹기준컬럼
HAVING 그룹결과조건
ORDER BY 정렬기준;
```

```sql
SELECT
  class_name,
  COUNT(*) AS 학생수,
  ROUND(AVG(score), 1) AS 평균점수
FROM students
WHERE score >= 80
GROUP BY class_name
HAVING AVG(score) >= 88
ORDER BY 평균점수 DESC;
```

김부장식으로 순서를 정리하면 이렇습니다.

| 절 | 하는 일 |
|---|---|
| `FROM` | 서류철 가져오기 |
| `WHERE` | 개별 서류 먼저 골라내기 |
| `GROUP BY` | 바구니별로 묶기 |
| `HAVING` | 바구니 결과를 보고 골라내기 |
| `ORDER BY` | 보기 좋게 정렬하기 |

---

## 15. 자주 발생하는 실수

| 실수 | 잘못된 예 | 올바른 예 |
|---|---|---|
| 집계 조건을 `WHERE`에 | `WHERE AVG(score) >= 85` | `HAVING AVG(score) >= 85` |
| 절 순서 바꿈 | `GROUP BY ... WHERE ...` | `WHERE ... GROUP BY ... HAVING ...` |
| `COUNT(*)`·`COUNT(score)` 혼동 | NULL 무시 | 목적에 맞게 선택 |
| `GROUP BY` 없이 `HAVING` | `SELECT COUNT(*) FROM students HAVING ...` | `GROUP BY`와 함께 |

```sql
-- 오류: 집계 함수는 WHERE에서 쓸 수 없음
SELECT class_name, AVG(score) FROM students
WHERE AVG(score) >= 85 GROUP BY class_name;
```

---

## 16. 오늘 실습 코드 전체 정리

```sql
USE school;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  grade INT,
  class_name VARCHAR(50),
  score INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO students (name, grade, class_name, score)
VALUES ('김부장', 3, '컴퓨터과', 85),
       ('혼이', 1, '영혼반', 90),
       ('라즈베리', 2, '임베디드반', 78),
       ('리눅스', 3, '서버반', 88),
       ('파이썬', 1, '프로그래밍반', 95),
       ('김코딩', 1, '컴퓨터과', 82),
       ('데이터왕', 2, '데이터베이스반', 91),
       ('홍길동', 2, '컴퓨터과', 76),
       ('이몽룡', 3, '데이터베이스반', 89),
       ('정렬이', 1, 'SQL반', NULL),
       ('제한이', 2, 'SQL반', 84),
       ('그룹이', 3, '컴퓨터과', 92);

SELECT class_name, ROUND(AVG(score), 1) AS 평균점수 FROM students GROUP BY class_name;

SELECT class_name, ROUND(AVG(score), 1) AS 평균점수
FROM students GROUP BY class_name HAVING AVG(score) >= 85;

SELECT class_name, COUNT(*) AS 학생수
FROM students GROUP BY class_name HAVING COUNT(*) >= 2;

SELECT grade, ROUND(AVG(score), 1) AS 평균점수
FROM students GROUP BY grade HAVING AVG(score) >= 85;

SELECT class_name, ROUND(AVG(score), 1) AS 평균점수
FROM students GROUP BY class_name HAVING AVG(score) >= 85 ORDER BY 평균점수 DESC;

SELECT class_name, COUNT(*) AS 학생수, ROUND(AVG(score), 1) AS 평균점수
FROM students WHERE score >= 80 GROUP BY class_name
HAVING AVG(score) >= 88 ORDER BY 평균점수 DESC;

SELECT class_name, COUNT(*) AS 전체학생수, COUNT(score) AS 점수입력수
FROM students GROUP BY class_name;

SELECT class_name, COUNT(*) AS 전체학생수
FROM students GROUP BY class_name HAVING COUNT(*) >= 2;

SELECT class_name, COUNT(score) AS 점수입력수
FROM students GROUP BY class_name HAVING COUNT(score) >= 2;

SELECT grade, SUM(score) AS 점수합계
FROM students GROUP BY grade HAVING SUM(score) >= 300;

SELECT class_name, MAX(score) AS 최고점수
FROM students GROUP BY class_name HAVING MAX(score) >= 90;
```

---

## 김부장의 정리

- `HAVING`은 `GROUP BY` 결과에 조건을 걸 때 사용한다.
- `WHERE`는 그룹으로 묶기 전에 개별 행을 걸러낸다.
- `HAVING`은 그룹으로 묶은 뒤 집계 결과를 걸러낸다.
- `AVG(score) >= 85`, `COUNT(*) >= 2` 같은 조건은 `HAVING`에 쓴다.
- `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`는 순서가 중요하다.
- `COUNT(*)`와 `COUNT(score)`는 NULL 처리 때문에 결과가 다를 수 있다.

김부장식으로 다시 정리하면 이렇습니다.

> **WHERE는 바구니에 담기 전에 고르는 조건, GROUP BY는 바구니별로 묶는 작업, HAVING은 바구니별 결과를 보고 다시 고르는 조건입니다.**

---

## 마무리

처음에는 `WHERE`와 `HAVING`이 헷갈릴 수 있습니다. 하지만 이렇게 생각하면 조금 쉬워집니다.

> **학생 한 명 한 명을 보고 거르면 WHERE, 학과별 평균처럼 계산한 결과를 보고 거르면 HAVING.**

이제 SQL이 단순 조회를 넘어 데이터를 분석하는 도구처럼 느껴지기 시작합니다. 김부장도 오늘 결과표를 보며 조용히 말합니다.

> "이제는 데이터가 그냥 숫자가 아니라, 조건에 맞춰 걸러지는 통계로 보이는군."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 10편 GROUP BY](/database/sql-practice-10-group-by/) · **11편 · HAVING** · [시리즈 전체 보기](/categories/#database) · [12편 기본키와 AUTO_INCREMENT →](/database/sql-practice-12-primary-key-auto-increment/)

**다음 시간 예고** — [SQL 실습 #12] MySQL 기본키와 AUTO_INCREMENT 다시 이해하기. 처음 테이블을 만들 때 그냥 따라 입력했던 `PRIMARY KEY`, `AUTO_INCREMENT`, `NOT NULL`이 실제로 어떤 의미인지 정확히 알아봅니다.
