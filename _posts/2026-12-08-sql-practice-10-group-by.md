---
layout: single
title: "[SQL 실습 #10] MySQL GROUP BY 기초 | 학년별, 학과별로 묶어서 집계하기"
excerpt: "전체 평균 하나로는 부족할 때, 데이터를 학년별·학과별 바구니로 나눠 담는 GROUP BY. 그룹별 개수·평균·최고점, WHERE와 ORDER BY 조합, ONLY_FULL_GROUP_BY 함정까지 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 데이터 분석]
redirect_from:
  - "/database/sql-practice-06-group-by-having/"
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 9편 집계 함수](/database/sql-practice-09-aggregate-functions/) · **10편 · GROUP BY** · [시리즈 전체 보기](/categories/#database) · [11편 HAVING →](/database/sql-practice-11-having/)

![GROUP BY를 설명하는 김부장 표지](/assets/images/sql-practice/10-poster.jpg)

*"서류철 전체를 한꺼번에 세는 것이 아니라, 학년별 서류철·학과별 서류철로 나누어 세는 겁니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 집계 함수를 배웠습니다.

```sql
SELECT COUNT(*), SUM(score), AVG(score), MAX(score), MIN(score)
FROM students;
```

그런데 지난 글에서 구한 값은 대부분 **전체 데이터 기준**이었습니다.

- "전체 학생 수는 몇 명인가요?"
- "전체 평균 점수는 몇 점인가요?"

하지만 실제로 데이터를 분석하다 보면 이렇게 묻고 싶어집니다.

- "1학년, 2학년, 3학년별 학생 수는?"
- "학과별 평균 점수는?"
- "학년별로 점수를 비교해 볼 수 있을까?"

이럴 때 사용하는 것이 바로 **GROUP BY**입니다.

> **GROUP BY는 같은 값을 가진 데이터끼리 묶어서 집계할 때 사용하는 SQL 문법입니다.**

---

## 오늘의 목표

1. `GROUP BY`가 무엇인지 이해하기
2. 학년별 학생 수 구하기
3. 학과별 학생 수 구하기
4. 학년별 평균 점수 구하기
5. 학과별 최고 점수와 최저 점수 구하기
6. `GROUP BY`와 `ORDER BY` 함께 사용하기
7. `WHERE`와 `GROUP BY` 함께 사용하기
8. `GROUP BY` 사용 시 자주 발생하는 실수 정리하기

---

## 1. GROUP BY란?

전체 학생 수를 구할 때는 이렇게 했습니다.

```sql
SELECT COUNT(*) FROM students;
```

학년별 학생 수를 알고 싶다면 `GROUP BY`를 사용합니다.

```sql
SELECT grade, COUNT(*)
FROM students
GROUP BY grade;
```

> students 테이블에서 grade 값이 같은 데이터끼리 묶고, 각 grade별 학생 수를 세어줘.

즉, `GROUP BY grade`는 데이터를 학년별로 묶는 역할을 합니다.

---

## 2. 실습 데이터 준비하기

`score` 컬럼이 있는 데이터로 다시 시작하겠습니다.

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

![GROUP BY 실습 데이터](/assets/images/sql-practice/10-data.png)

*12명의 데이터입니다. 1학년 정렬이의 점수만 NULL입니다.*

---

## 3. 학년별 학생 수 구하기

```sql
SELECT grade, COUNT(*) AS 학생수
FROM students
GROUP BY grade;
```

```text
+-------+--------+
| grade | 학생수 |
+-------+--------+
|     1 |      4 |
|     2 |      4 |
|     3 |      4 |
+-------+--------+
```

이 SQL의 흐름은 이렇습니다.

1. `students` 테이블을 본다.
2. `grade` 값이 같은 데이터끼리 묶는다.
3. 각 묶음마다 `COUNT(*)`로 개수를 센다.

김부장식으로 말하면 이렇습니다.

> **"학생 명단을 한 줄로 쭉 보는 게 아니라, 1학년 바구니, 2학년 바구니, 3학년 바구니로 나눠 담는 겁니다."**

---

## 4. 학과별 학생 수 구하기

```sql
SELECT class_name, COUNT(*) AS 학생수
FROM students
GROUP BY class_name;
```

![학과별 학생 수 GROUP BY 결과](/assets/images/sql-practice/10-class-count.png)

*`class_name` 값이 같은 데이터끼리 묶고, 각 그룹마다 학생 수를 셉니다. SQL반은 2명, 나머지는 1~3명으로 나뉩니다.*

## 5. GROUP BY 기본 문법

```sql
SELECT 그룹기준컬럼, 집계함수
FROM 테이블명
GROUP BY 그룹기준컬럼;
```

| 문법 | 뜻 |
|---|---|
| `GROUP BY grade` | 학년별로 묶기 |
| `GROUP BY class_name` | 학과별로 묶기 |

---

## 6. 학년별 평균 점수 구하기

```sql
SELECT grade, AVG(score) AS 평균점수
FROM students
GROUP BY grade;
```

```text
+-------+----------+
| grade | 평균점수 |
+-------+----------+
|     1 |  89.0000 |
|     2 |  82.2500 |
|     3 |  88.5000 |
+-------+----------+
```

`ROUND`로 보기 좋게 만들 수 있습니다.

```sql
SELECT grade, ROUND(AVG(score), 1) AS 평균점수
FROM students
GROUP BY grade;
```

```text
+-------+----------+
| grade | 평균점수 |
+-------+----------+
|     1 |     89.0 |
|     2 |     82.3 |
|     3 |     88.5 |
+-------+----------+
```

여기서 중요한 점이 있습니다. **1학년 중 정렬이 학생의 score는 NULL**입니다. `AVG(score)`는 NULL 값을 제외하고 평균을 계산합니다. 즉, 점수가 입력된 학생만 평균 계산에 포함됩니다.

---

## 7. 학년별 최고 점수와 최저 점수 구하기

```sql
SELECT grade, MAX(score) AS 최고점수, MIN(score) AS 최저점수
FROM students
GROUP BY grade;
```

```text
+-------+----------+----------+
| grade | 최고점수 | 최저점수 |
+-------+----------+----------+
|     1 |       95 |       82 |
|     2 |       91 |       76 |
|     3 |       92 |       85 |
+-------+----------+----------+
```

> 학년별로 데이터를 묶고, 각 학년에서 가장 높은 점수와 가장 낮은 점수를 구한다.

---

## 8. 여러 집계 함수 한 번에 사용하기

```sql
SELECT
  grade,
  COUNT(*)             AS 학생수,
  COUNT(score)         AS 점수입력수,
  SUM(score)           AS 점수합계,
  ROUND(AVG(score), 1) AS 평균점수,
  MAX(score)           AS 최고점수,
  MIN(score)           AS 최저점수
FROM students
GROUP BY grade;
```

```text
+-------+--------+------------+----------+----------+----------+----------+
| grade | 학생수 | 점수입력수 | 점수합계 | 평균점수 | 최고점수 | 최저점수 |
+-------+--------+------------+----------+----------+----------+----------+
|     1 |      4 |          3 |      267 |     89.0 |       95 |       82 |
|     2 |      4 |          4 |      329 |     82.3 |       91 |       76 |
|     3 |      4 |          4 |      354 |     88.5 |       92 |       85 |
+-------+--------+------------+----------+----------+----------+----------+
```

`COUNT(*)`와 `COUNT(score)`의 차이를 다시 확인할 수 있습니다. 1학년은 전체 4명이지만 점수가 입력된 학생은 3명입니다. `정렬이`의 점수가 NULL이기 때문입니다.

![COUNT(*)와 COUNT(score)의 차이](/assets/images/sql-practice/10-count-star.png)

*전체 학생 수와 점수 입력 수가 다른 이유는 NULL입니다.*

---

## 9. 학과별 평균 점수 구하기

```sql
SELECT
  class_name,
  ROUND(AVG(score), 1) AS 평균점수
FROM students
GROUP BY class_name;
```

![학과별 평균 점수](/assets/images/sql-practice/10-class-avg.png)

*컴퓨터과 83.8, 영혼반 90.0, 임베디드반 78.0, 서버반 88.0, 프로그래밍반 95.0, 데이터베이스반 90.0, SQL반 84.0입니다.*

김부장식으로 말하면 이렇습니다.

> **"전체 평균 하나만 보는 것이 아니라, 학과별 성적표를 따로 보는 겁니다."**

---

## 10. GROUP BY와 ORDER BY 함께 사용하기

집계 결과도 정렬할 수 있습니다.

```sql
SELECT
  grade,
  ROUND(AVG(score), 1) AS 평균점수
FROM students
GROUP BY grade
ORDER BY 평균점수 DESC;
```

```text
+-------+----------+
| grade | 평균점수 |
+-------+----------+
|     1 |     89.0 |
|     3 |     88.5 |
|     2 |     82.3 |
+-------+----------+
```

학과별 학생 수가 많은 순서대로 정렬할 수도 있습니다.

```sql
SELECT
  class_name,
  COUNT(*) AS 학생수
FROM students
GROUP BY class_name
ORDER BY 학생수 DESC;
```

> 💡 `GROUP BY grade`의 결과는 학년 순으로 나오지 않을 수 있습니다. **순서를 원하면 `ORDER BY`를 붙이세요.**

---

## 11. WHERE와 GROUP BY 함께 사용하기

80점 이상인 학생들만 대상으로 학년별 학생 수를 구해 보겠습니다.

```sql
SELECT grade, COUNT(*) AS 팔십점이상학생수
FROM students
WHERE score >= 80
GROUP BY grade;
```

이 SQL은 이렇게 해석합니다.

1. `score`가 80 이상인 데이터만 먼저 고른다.
2. 그 데이터를 `grade`별로 묶는다.
3. 각 학년별 개수를 센다.

```text
WHERE    → 먼저 조건에 맞는 데이터만 고름
GROUP BY → 고른 데이터를 그룹으로 묶음
COUNT    → 각 그룹의 개수를 계산함
```

김부장식으로 말하면 이렇습니다.

> **"먼저 조건에 맞는 서류만 골라내고, 그다음 학년별 바구니에 나눠 담는 겁니다."**

## 12. WHERE와 GROUP BY의 위치

SQL 문장에서는 순서가 중요합니다.

```sql
SELECT 컬럼명, 집계함수
FROM 테이블명
WHERE 조건
GROUP BY 그룹기준
ORDER BY 정렬기준;
```

```text
SELECT → FROM → WHERE → GROUP BY → ORDER BY
```

```sql
SELECT
  class_name,
  COUNT(*) AS 학생수,
  ROUND(AVG(score), 1) AS 평균점수
FROM students
WHERE score >= 80
GROUP BY class_name
ORDER BY 평균점수 DESC;
```

초보자는 `GROUP BY`와 `WHERE`의 위치를 자주 헷갈립니다. `WHERE`가 `GROUP BY`보다 **앞**입니다.

---

## 13. GROUP BY에서 자주 헷갈리는 부분

```sql
SELECT name, grade, COUNT(*)
FROM students
GROUP BY grade;
```

초보자는 "학년별로 묶고 이름도 같이 보여주면 되지 않을까?"라고 생각합니다. 하지만 `GROUP BY grade`를 하면 결과는 학년별로 한 줄씩 나옵니다. 그런데 `name`은 같은 학년 안에 여러 명이 있습니다. 1학년에는 혼이·파이썬·김코딩·정렬이가 있는데, MySQL은 어떤 이름을 보여줘야 할까요?

그래서 `GROUP BY`를 사용할 때는 다음 원칙을 지킵니다.

> **SELECT에 쓰는 컬럼은 1) GROUP BY에 들어간 컬럼이거나 2) COUNT·SUM·AVG 같은 집계 함수 안에 들어가야 한다.**

```sql
-- 안전
SELECT grade, COUNT(*) FROM students GROUP BY grade;
SELECT class_name, ROUND(AVG(score), 1) FROM students GROUP BY class_name;
```

김부장식으로 말하면 이렇습니다.

> **"학년별로 묶었으면 학년별 대표 값만 보여줘야 합니다. 그룹 안의 개별 이름을 아무거나 꺼내면 헷갈립니다."**

> ⚠️ **ONLY_FULL_GROUP_BY** — MySQL 8.0은 기본적으로 이 모드가 켜져 있어, `SELECT name, grade, COUNT(*) ... GROUP BY grade`를 실행하면 `ERROR 1055`가 납니다. "아무 이름이나 나와도 된다"는 결과를 막아 주는 안전장치입니다. 이 오류가 났다면 ① `name`을 `GROUP BY`에 추가하거나 ② `MAX(name)`처럼 집계 함수로 감싸거나 ③ 정말 필요 없다면 `SELECT`에서 빼면 됩니다.

---

## 14. GROUP BY와 COUNT(score)

학과별로 전체 학생 수와 점수 입력 학생 수를 비교해 보겠습니다.

```sql
SELECT
  class_name,
  COUNT(*) AS 전체학생수,
  COUNT(score) AS 점수입력수
FROM students
GROUP BY class_name;
```

SQL반은 학생이 2명이지만 점수가 입력된 학생은 1명입니다. `정렬이`의 점수가 NULL이기 때문입니다. 이렇게 `GROUP BY`를 사용하면 단순한 조회보다 데이터 상태를 더 잘 파악할 수 있습니다.

---

## 15. GROUP BY와 HAVING 예고

"평균 점수가 85점 이상인 학과만 보고 싶으면?" 처음에는 이렇게 쓰고 싶을 수 있습니다.

```sql
-- 오류: WHERE에 집계 함수를 쓸 수 없음
SELECT class_name, AVG(score)
FROM students
WHERE AVG(score) >= 85
GROUP BY class_name;
```

`WHERE`는 그룹으로 묶기 **전에** 개별 행을 필터링할 때 사용합니다. 그룹으로 묶은 뒤의 평균에 조건을 걸려면 `HAVING`을 사용해야 합니다.

```sql
SELECT class_name, ROUND(AVG(score), 1) AS 평균점수
FROM students
GROUP BY class_name
HAVING AVG(score) >= 85;
```

| 절 | 조건을 거는 시점 |
|---|---|
| `WHERE` | 그룹으로 묶기 **전** (개별 행) |
| `HAVING` | 그룹으로 묶은 **후** (그룹 결과) |

`HAVING`은 다음 편에서 자세히 다룹니다.

---

## 16. 자주 발생하는 실수

| 실수 | 잘못된 예 | 올바른 예 |
|---|---|---|
| `GROUP BY` 누락 | `SELECT class_name, AVG(score) FROM students;` | `... GROUP BY class_name` |
| 절 순서 | `ORDER BY grade GROUP BY grade` | `GROUP BY grade ORDER BY grade` |
| `SELECT`에 개별 컬럼 | `SELECT name, grade, COUNT(*) ... GROUP BY grade` | `SELECT grade, COUNT(*) ...` |
| `WHERE`에 집계 함수 | `WHERE AVG(score) >= 85` | `HAVING AVG(score) >= 85` |
| `COUNT(*)`와 `COUNT(컬럼)` 혼동 | NULL 포함 여부 무시 | 목적에 맞게 |

---

## 17. 오늘 실습 코드 전체 정리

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

SELECT id, name, grade, class_name, score FROM students;

SELECT grade, COUNT(*) AS 학생수 FROM students GROUP BY grade;
SELECT class_name, COUNT(*) AS 학생수 FROM students GROUP BY class_name;
SELECT grade, ROUND(AVG(score), 1) AS 평균점수 FROM students GROUP BY grade;
SELECT grade, MAX(score) AS 최고점수, MIN(score) AS 최저점수 FROM students GROUP BY grade;

SELECT
  grade,
  COUNT(*) AS 학생수,
  COUNT(score) AS 점수입력수,
  SUM(score) AS 점수합계,
  ROUND(AVG(score), 1) AS 평균점수,
  MAX(score) AS 최고점수,
  MIN(score) AS 최저점수
FROM students
GROUP BY grade;

SELECT class_name, ROUND(AVG(score), 1) AS 평균점수 FROM students GROUP BY class_name;
SELECT grade, ROUND(AVG(score), 1) AS 평균점수 FROM students GROUP BY grade ORDER BY 평균점수 DESC;
SELECT class_name, COUNT(*) AS 학생수 FROM students GROUP BY class_name ORDER BY 학생수 DESC;
SELECT grade, COUNT(*) AS 팔십점이상학생수 FROM students WHERE score >= 80 GROUP BY grade;
SELECT class_name, COUNT(*) AS 전체학생수, COUNT(score) AS 점수입력수 FROM students GROUP BY class_name;
```

---

## 김부장의 정리

- `GROUP BY`는 같은 값을 가진 데이터끼리 묶는다.
- `COUNT`와 함께 쓰면 그룹별 개수, `AVG`는 그룹별 평균, `SUM`은 그룹별 합계다.
- `MAX`, `MIN`으로 그룹별 최고값·최저값을 구한다.
- `WHERE`는 그룹으로 묶기 **전에** 조건을 건다.
- `ORDER BY`는 그룹 결과를 정렬할 때 사용할 수 있다.
- `SELECT`에는 `GROUP BY` 기준 컬럼이나 집계 함수를 쓰는 것이 안전하다.
- `HAVING`은 그룹 결과에 조건을 걸 때 사용한다.

김부장식으로 다시 정리하면 이렇습니다.

> **GROUP BY는 데이터를 바구니별로 나누는 명령입니다. 학년별 바구니, 학과별 바구니로 나눈 뒤 각 바구니 안의 개수·합계·평균을 구하는 것입니다.**

---

## 마무리

전체 학생 수를 구할 때는 이렇게 했습니다.

```sql
SELECT COUNT(*) FROM students;
```

학년별 학생 수를 구할 때는 이렇게 합니다.

```sql
SELECT grade, COUNT(*) AS 학생수
FROM students GROUP BY grade;
```

이제 데이터가 조금 다르게 보이기 시작합니다. 단순히 "학생이 몇 명인가?"에서 끝나는 것이 아니라, "학년별로 몇 명인가?", "학과별 평균은 어떻게 다른가?"처럼 **데이터를 나누어 해석**할 수 있게 됩니다.

김부장도 이제 표를 보며 조용히 고개를 끄덕입니다.

> "아… 이제 데이터가 줄을 서는 게 아니라, 무리 지어 보이기 시작하는군."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 9편 집계 함수](/database/sql-practice-09-aggregate-functions/) · **10편 · GROUP BY** · [시리즈 전체 보기](/categories/#database) · [11편 HAVING →](/database/sql-practice-11-having/)

**다음 시간 예고** — [SQL 실습 #11] MySQL HAVING 기초. 학과별 평균 85점 이상, 학생 수 2명 이상인 학과만 보기처럼 **그룹 결과에 조건을 거는 방법**을 실습합니다.
