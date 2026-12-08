---
layout: single
title: "[SQL 실습 #19] MySQL 서브쿼리와 JOIN 비교 | 같은 결과를 다른 방식으로 조회하기"
excerpt: "같은 결과를 JOIN으로도, 서브쿼리로도 만들 수 있습니다. SQL 과목 수강생, 평균보다 높은 점수, 최고점 학생, SQL 또는 Java 수강생을 두 방식으로 풀며 언제 무엇이 읽기 쉬운지 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 데이터 분석]
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 18편 서브쿼리 기초](/database/sql-practice-18-subquery-basics/) · **19편 · 서브쿼리와 JOIN 비교** · [시리즈 전체 보기](/categories/#database) · [20편 VIEW →](/database/sql-practice-20-view/)

![서브쿼리와 JOIN 비교를 설명하는 김부장 표지](/assets/images/sql-practice/19-poster.jpg)

*"JOIN은 서류철을 옆으로 펼쳐서 같이 보는 방식이고, 서브쿼리는 먼저 필요한 값을 찾아놓고 그 결과로 다시 찾는 방식입니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 서브쿼리를 배웠습니다.

```sql
SELECT * FROM scores
WHERE score > (
  SELECT AVG(score) FROM scores
);
```

안쪽 `SELECT`가 먼저 평균 점수를 구하고, 바깥쪽 `SELECT`가 그 평균보다 높은 점수를 조회했습니다. 그런데 지난 글 마지막에 이런 이야기를 했습니다.

> 같은 결과를 JOIN으로도 조회할 수 있고, 서브쿼리로도 조회할 수 있다.

처음 SQL을 배울 때 여기서 많이 헷갈립니다.

- "이건 JOIN으로 해야 하나?"
- "이건 서브쿼리로 해야 하나?"
- "결과가 같으면 아무거나 써도 되나?"

오늘은 같은 문제를 JOIN 방식과 서브쿼리 방식으로 각각 풀어보면서 두 문법의 차이를 비교해 보겠습니다.

---

## 오늘의 목표

1. `JOIN`과 서브쿼리의 차이 이해하기
2. 같은 결과를 `JOIN` 방식으로 조회하기
3. 같은 결과를 서브쿼리 방식으로 조회하기
4. SQL 과목을 수강한 학생 찾기
5. 평균보다 높은 점수를 받은 학생 찾기
6. 최고 점수를 받은 학생 찾기
7. `JOIN`이 더 어울리는 경우 이해하기
8. 서브쿼리가 더 어울리는 경우 이해하기
9. 사용 시 자주 발생하는 실수 정리하기

> **JOIN은 여러 테이블의 컬럼을 함께 보고 싶을 때 좋고, 서브쿼리는 어떤 값을 먼저 구해서 조건으로 사용하고 싶을 때 좋습니다.**

---

## 1. 먼저 현재 데이터 확인하기

```sql
USE school;

SELECT id, name, grade, class_name FROM students;
SELECT id, subject_name FROM subjects;
SELECT id, student_id, subject_id, score FROM scores;
```

![JOIN 결과로 확인하는 학생·과목·성적](/assets/images/sql-practice/19-join-result.png)

*scores만 보면 숫자가 많습니다. student_id = 1, subject_id = 1, score = 85. 이 숫자를 사람이 이해하기 쉬운 이름으로 바꾸려면 students, subjects와 연결해야 합니다.*

---

## 2. JOIN과 서브쿼리의 기본 차이

**JOIN**은 테이블을 옆으로 붙여서 함께 조회합니다.

```text
students + scores + subjects
```

이런 결과를 만들 때 좋습니다.

| 학생이름 | 과목명 | 점수 |
|---|---|---:|
| 김부장 | SQL | 85 |
| 혼이 | SQL | 95 |

즉, **여러 테이블의 컬럼을 한 화면에서 같이 보고 싶을 때** JOIN이 어울립니다.

**서브쿼리**는 먼저 어떤 값을 구한 뒤, 그 값을 바깥쪽 SQL에서 조건으로 사용합니다. 이런 질문에 어울립니다.

- 전체 평균보다 높은 점수는?
- 최고 점수와 같은 점수는?
- SQL 과목 번호는 무엇이고, 그 과목을 들은 학생은?

즉, **먼저 기준이 되는 값을 구하고 그 결과로 다시 조회할 때** 서브쿼리가 어울립니다.

김부장식으로 정리하면 이렇습니다.

| 도구 | 비유 |
|---|---|
| `JOIN` | 서류철을 옆으로 펼쳐놓고 같이 보기 |
| 서브쿼리 | 먼저 기준을 찾아놓고 그 기준으로 다시 찾기 |

---

## 3. 문제 1: SQL 과목을 수강한 학생 찾기

### JOIN 방식

```sql
SELECT
  s.name AS 학생이름,
  sub.subject_name AS 과목명
FROM students AS s
JOIN scores AS sc   ON s.id = sc.student_id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sub.subject_name = 'SQL';
```

```text
+----------+--------+
| 학생이름 | 과목명 |
+----------+--------+
| 김부장   | SQL    |
| 혼이     | SQL    |
| 리눅스   | SQL    |
+----------+--------+
```

세 테이블을 연결한 뒤 과목명이 SQL인 데이터만 골라냅니다. 학생 이름과 과목명을 함께 보여주므로 결과를 읽기 좋습니다.

### 서브쿼리 방식

```sql
SELECT name AS 학생이름
FROM students
WHERE id IN (
  SELECT student_id FROM scores
  WHERE subject_id = (
    SELECT id FROM subjects
    WHERE subject_name = 'SQL'
  )
);
```

결과는 비슷합니다. 하지만 SQL을 읽는 방식은 다릅니다. 가장 안쪽부터 보면 됩니다.

| 단계 | SQL | 결과 |
|---|---|---|
| 1 | `SELECT id FROM subjects WHERE subject_name = 'SQL'` | SQL → `subject_id 1` |
| 2 | `SELECT student_id FROM scores WHERE subject_id = 1` | 학생 번호 `1, 2, 4` |
| 3 | `SELECT name FROM students WHERE id IN (1, 2, 4)` | 김부장, 혼이, 리눅스 |

김부장식으로 말하면 이렇습니다.

> **"JOIN은 서류철을 한 번에 펼쳐 보는 느낌이고, 서브쿼리는 안쪽 서랍부터 차례대로 열어 찾는 느낌입니다."**

### 문제 1 비교 정리

둘 다 사용할 수 있지만, **학생 이름과 과목명을 함께 보여주는 문제이므로 JOIN이 더 직관적**입니다.

> 여러 테이블의 컬럼을 같이 보여주고 싶다 → JOIN이 자연스럽다.

---

## 4. 문제 2: 전체 평균보다 높은 점수 찾기

이 문제는 서브쿼리가 아주 잘 어울립니다. 먼저 전체 평균을 구해야 하기 때문입니다.

```sql
SELECT AVG(score) FROM scores;
```

### 서브쿼리 방식

```sql
SELECT id, student_id, subject_id, score
FROM scores
WHERE score > (
  SELECT AVG(score) FROM scores
);
```

![평균보다 높은 점수](/assets/images/sql-practice/19-subquery-avg.png)

*평균 88.75보다 높은 점수만 조회됩니다.*

```text
1. 안쪽 SELECT가 전체 평균을 구한다.
2. 바깥쪽 SELECT가 평균보다 높은 점수를 찾는다.
```

평균 점수가 바뀌어도 SQL을 수정할 필요가 없습니다.

### 이름과 과목명까지 함께 보기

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

여기서는 JOIN과 서브쿼리를 **함께** 사용했습니다.

| 도구 | 역할 |
|---|---|
| `JOIN` | 학생 이름과 과목명을 붙여서 보여주기 |
| 서브쿼리 | 전체 평균이라는 기준값 구하기 |

즉, JOIN과 서브쿼리는 경쟁 관계가 아닙니다. 함께 사용할 수 있습니다.

김부장식으로 말하면 이렇습니다.

> **"서류철을 펼쳐서 이름을 붙이고, 평균이라는 기준은 안쪽 계산식으로 따로 구한 겁니다."**

---

## 5. 문제 2를 JOIN만으로 풀 수 있을까?

"평균보다 높은 점수" 문제는 JOIN만으로도 억지로 풀 수는 있지만, 초보자 단계에서는 서브쿼리가 훨씬 이해하기 쉽습니다. 문제 자체가 이 구조이기 때문입니다.

```text
먼저 평균을 구한다.
그 평균보다 높은 점수를 찾는다.
```

```sql
WHERE score > ( SELECT AVG(score) FROM scores )
```

이런 문제는 서브쿼리의 흐름과 잘 맞습니다.

---

## 6. 문제 3: 최고 점수를 받은 학생 찾기

먼저 최고 점수를 구합니다.

```sql
SELECT MAX(score) FROM scores;
```

그다음 그 점수와 같은 데이터를 찾습니다.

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

이 SQL도 JOIN과 서브쿼리를 함께 사용했습니다.

| 도구 | 역할 |
|---|---|
| 서브쿼리 | 최고 점수 구하기 |
| `JOIN` | 최고 점수를 받은 학생 이름과 과목명 보여주기 |

---

## 7. 문제 4: Java 과목을 들은 학생 찾기

### JOIN 방식

```sql
SELECT
  s.name AS 학생이름,
  sub.subject_name AS 과목명
FROM students AS s
JOIN scores AS sc   ON s.id = sc.student_id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sub.subject_name = 'Java';
```

### 서브쿼리 방식

```sql
SELECT name AS 학생이름
FROM students
WHERE id IN (
  SELECT student_id FROM scores
  WHERE subject_id = (
    SELECT id FROM subjects WHERE subject_name = 'Java'
  )
);
```

결과는 같습니다. 학생 이름과 과목명을 함께 보여주려면 JOIN 방식이 더 읽기 좋습니다.

---

## 8. 문제 5: SQL 또는 Java 과목을 들은 학생 찾기

조건이 두 개입니다.

### JOIN 방식

```sql
SELECT DISTINCT s.name AS 학생이름
FROM students AS s
JOIN scores AS sc   ON s.id = sc.student_id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sub.subject_name IN ('SQL', 'Java');
```

`DISTINCT`는 중복된 이름을 한 번만 보여주기 위해 사용했습니다. 어떤 학생이 SQL과 Java를 모두 들었다면 같은 이름이 두 번 나올 수 있기 때문입니다.

### 서브쿼리 방식

```sql
SELECT name AS 학생이름
FROM students
WHERE id IN (
  SELECT student_id FROM scores
  WHERE subject_id IN (
    SELECT id FROM subjects
    WHERE subject_name IN ('SQL', 'Java')
  )
);
```

이 경우에는 서브쿼리 방식도 꽤 자연스럽습니다.

```text
1. SQL 또는 Java 과목 번호를 찾는다.
2. 그 과목을 들은 학생 번호를 찾는다.
3. 그 학생 이름을 찾는다.
```

![IN 서브쿼리로 과목 번호 목록을 먼저 구하기](/assets/images/sql-practice/19-in-subquery.png)

*서브쿼리가 돌려주는 값이 여러 개일 때는 `=`이 아니라 `IN`을 씁니다.*

김부장식으로 말하면 이렇습니다.

> **"여러 과목 번호 목록을 먼저 만들고, 그 목록에 해당하는 성적표를 찾은 다음, 학생 이름을 가져오는 겁니다."**

---

## 9. JOIN이 더 어울리는 경우

- 여러 테이블의 컬럼을 한 결과표에 함께 보여주고 싶을 때
- 학생 이름, 과목명, 점수처럼 옆으로 붙여 보고 싶을 때
- 결과에 여러 테이블의 정보가 동시에 필요할 때

```sql
SELECT
  s.name AS 학생이름,
  s.grade AS 학년,
  s.class_name AS 학과,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

이런 결과는 JOIN이 훨씬 자연스럽습니다.

---

## 10. 서브쿼리가 더 어울리는 경우

- 평균보다 높은 값 찾기
- 최고값과 같은 데이터 찾기
- 특정 조건에 해당하는 ID 목록을 먼저 구한 뒤 조회하기
- 기준값을 먼저 계산해서 조건으로 사용하기

```sql
SELECT * FROM scores
WHERE score > ( SELECT AVG(score) FROM scores );
```

이 경우는 서브쿼리의 흐름이 매우 자연스럽습니다.

---

## 11. JOIN과 서브쿼리 선택 기준

| 하고 싶은 일 | 선택 |
|---|---|
| 결과표에 여러 테이블의 컬럼을 함께 | `JOIN` |
| 먼저 값을 계산해 조건으로 | 서브쿼리 |
| 학생 이름·과목명·점수를 옆으로 | `JOIN` |
| 평균보다 높은 점수, 최고 점수 | 서브쿼리 |
| 둘 다 필요 | `JOIN` + 서브쿼리 |

김부장식으로 말하면 이렇습니다.

> **"이름표를 붙여서 보여줘야 하면 JOIN, 기준값을 먼저 구해야 하면 서브쿼리입니다."**

---

## 12. 성능은 어느 쪽이 더 좋을까?

초보 단계에서는 **성능보다 읽기 쉬운 SQL**이 더 중요합니다. 물론 데이터가 많아지면 JOIN이 더 효율적인 경우도 있고, 서브쿼리가 더 편한 경우도 있습니다. 하지만 처음부터 성능을 너무 걱정하면 SQL을 배우기 어렵습니다.

지금 단계에서는 이렇게 생각하면 충분합니다.

1. 내가 무엇을 구하려는지 먼저 생각한다.
2. 여러 테이블의 정보를 같이 보여줘야 하면 JOIN을 쓴다.
3. 먼저 계산할 기준값이 필요하면 서브쿼리를 쓴다.
4. SQL이 너무 복잡하면 더 읽기 쉬운 쪽으로 바꿔 본다.

> 💡 MySQL 8.0은 서브쿼리를 내부적으로 최적화하는 경우가 많아, 단순한 `IN` 서브쿼리가 항상 느리다고 단정할 수는 없습니다. 성능과 실행 계획은 21편(INDEX)과 `EXPLAIN`에서 다시 다룹니다.

---

## 13. 자주 발생하는 실수

| 실수 | 잘못된 예 | 올바른 예 |
|---|---|---|
| JOIN으로 풀 문제를 서브쿼리로 복잡하게 | 이름·과목명·점수를 서브쿼리만으로 | `JOIN` 사용 |
| 여러 값에 `=` | `WHERE id = (SELECT student_id FROM scores)` | `WHERE id IN (...)` |
| JOIN 조건 오류 | `ON s.id = sc.id` | `ON s.id = sc.student_id` |
| `DISTINCT` 누락 | SQL·Java 모두 들은 학생이 두 번 | `SELECT DISTINCT` |
| 결과가 같다고 같은 SQL이라 생각 | 읽는 방식 무시 | 문제 성격에 맞게 선택 |

```sql
-- 오류: 서브쿼리가 여러 행을 돌려줌
SELECT name FROM students
WHERE id = ( SELECT student_id FROM scores );

-- 정상
SELECT name FROM students
WHERE id IN ( SELECT student_id FROM scores );
```

> ⚠️ `DISTINCT`를 무조건 붙이는 습관은 좋지 않습니다. **중복이 왜 생기는지 먼저 이해**한 뒤 사용해야 합니다. 위 경우는 학생이 두 과목을 모두 들어서 생긴 정상적인 중복입니다.

---

## 14. 오늘 실습 코드 전체 정리

```sql
USE school;

SELECT id, name, grade, class_name FROM students;
SELECT id, subject_name FROM subjects;
SELECT id, student_id, subject_id, score FROM scores;

-- 문제 1: SQL 과목 수강생 (JOIN)
SELECT s.name AS 학생이름, sub.subject_name AS 과목명
FROM students AS s
JOIN scores AS sc ON s.id = sc.student_id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sub.subject_name = 'SQL';

-- 문제 1: SQL 과목 수강생 (서브쿼리)
SELECT name AS 학생이름 FROM students
WHERE id IN (
  SELECT student_id FROM scores
  WHERE subject_id = (
    SELECT id FROM subjects WHERE subject_name = 'SQL'
  )
);

-- 문제 2: 전체 평균보다 높은 점수 (서브쿼리)
SELECT id, student_id, subject_id, score FROM scores
WHERE score > ( SELECT AVG(score) FROM scores );

-- 문제 2: 이름·과목명까지 (JOIN + 서브쿼리)
SELECT s.name AS 학생이름, sub.subject_name AS 과목명, sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sc.score > ( SELECT AVG(score) FROM scores );

-- 문제 3: 최고 점수 학생
SELECT s.name AS 학생이름, sub.subject_name AS 과목명, sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sc.score = ( SELECT MAX(score) FROM scores );

-- 문제 4: Java 수강생 (JOIN)
SELECT s.name AS 학생이름, sub.subject_name AS 과목명
FROM students AS s
JOIN scores AS sc ON s.id = sc.student_id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sub.subject_name = 'Java';

-- 문제 4: Java 수강생 (서브쿼리)
SELECT name AS 학생이름 FROM students
WHERE id IN (
  SELECT student_id FROM scores
  WHERE subject_id = (
    SELECT id FROM subjects WHERE subject_name = 'Java'
  )
);

-- 문제 5: SQL 또는 Java 수강생 (JOIN + DISTINCT)
SELECT DISTINCT s.name AS 학생이름
FROM students AS s
JOIN scores AS sc ON s.id = sc.student_id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sub.subject_name IN ('SQL', 'Java');

-- 문제 5: SQL 또는 Java 수강생 (서브쿼리)
SELECT name AS 학생이름 FROM students
WHERE id IN (
  SELECT student_id FROM scores
  WHERE subject_id IN (
    SELECT id FROM subjects WHERE subject_name IN ('SQL', 'Java')
  )
);

-- 여러 테이블 컬럼을 함께
SELECT
  s.name AS 학생이름,
  s.grade AS 학년,
  s.class_name AS 학과,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

---

## 김부장의 정리

- `JOIN`은 여러 테이블을 연결해서 함께 조회하는 방식이다.
- 서브쿼리는 SQL 안에 들어가는 또 다른 SQL이다.
- `JOIN`은 여러 테이블의 컬럼을 한 결과표에 함께 보여줄 때 좋다.
- 서브쿼리는 먼저 어떤 값을 구하고 그 값을 조건으로 사용할 때 좋다.
- 같은 결과를 `JOIN`과 서브쿼리로 모두 만들 수 있는 경우도 있다.
- 결과가 같아도 SQL을 읽는 방식은 다르다.
- `JOIN`과 서브쿼리는 함께 사용할 수도 있다.
- 서브쿼리 결과가 여러 개면 `IN`을 사용하는 경우가 많다.
- `JOIN` 조건은 서로 의미가 맞는 컬럼끼리 연결해야 한다.
- 초보 단계에서는 성능보다 읽기 쉬운 SQL을 먼저 고민하는 것이 좋다.

김부장식으로 다시 정리하면 이렇습니다.

> **JOIN은 서류철을 옆으로 펼쳐서 같이 보는 방식입니다. 서브쿼리는 먼저 필요한 값을 계산한 뒤, 그 값을 기준으로 다시 찾는 방식입니다.**

---

## 마무리

같은 결과를 `JOIN`과 서브쿼리로 각각 조회해 보았습니다. 둘 다 맞습니다. 하지만 느낌은 다릅니다.

| 방식 | 느낌 |
|---|---|
| `JOIN` | 연결해서 보여주기 |
| 서브쿼리 | 먼저 찾고, 그 결과로 다시 찾기 |

처음에는 "정답 SQL" 하나만 찾으려고 하기 쉽습니다. 하지만 SQL에는 같은 결과를 얻는 여러 방법이 있습니다. 중요한 것은 이겁니다.

- 내가 구하려는 결과가 무엇인지
- 어떤 방식이 더 읽기 쉬운지
- 데이터의 흐름이 자연스러운지

김부장도 오늘은 SQL문 두 개를 나란히 놓고 말합니다.

> "결과는 같은데 길이 다르군. 이건 길 찾기랑 비슷하네. 큰길로 갈 수도 있고, 골목으로 갈 수도 있고."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 18편 서브쿼리 기초](/database/sql-practice-18-subquery-basics/) · **19편 · 서브쿼리와 JOIN 비교** · [시리즈 전체 보기](/categories/#database) · [20편 VIEW →](/database/sql-practice-20-view/)

**다음 시간 예고** — [SQL 실습 #20] MySQL VIEW 기초. 매번 쓰기 긴 JOIN 문을 `VIEW`로 저장해 두고, 마치 하나의 테이블처럼 짧게 조회하는 방법을 실습합니다.
