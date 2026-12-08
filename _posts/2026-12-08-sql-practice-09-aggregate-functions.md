---
layout: single
title: "[SQL 실습 #09] MySQL 집계 함수 기초 | COUNT, SUM, AVG, MAX, MIN"
excerpt: "서류를 한 장씩 보는 대신 서류철 전체를 숫자로 요약하는 집계 함수. COUNT(*)와 COUNT(컬럼)의 차이, NULL이 평균에서 빠지는 이유, ROUND와 IFNULL 활용까지 실습합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 데이터 분석]
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 8편 정렬과 개수 제한](/database/sql-practice-08-order-by-limit/) · **9편 · 집계 함수** · [시리즈 전체 보기](/categories/#database) · [10편 GROUP BY →](/database/sql-practice-10-group-by/)

![집계 함수를 설명하는 김부장 표지](/assets/images/sql-practice/09-poster.jpg)

*"서류를 한 장씩 보는 것이 아니라, 서류철 전체를 훑어서 숫자로 요약하는 겁니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 데이터를 정렬하고 필요한 개수만 조회하는 방법을 배웠습니다.

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY id DESC
LIMIT 5;
```

`ORDER BY`는 줄 세우기, `LIMIT`은 몇 개만 가져오기, `OFFSET`은 앞의 몇 개를 건너뛰기였습니다.

그런데 데이터를 다루다 보면 단순히 목록을 보는 것에서 끝나지 않습니다. 이런 질문이 생깁니다.

- "학생이 모두 몇 명이지?"
- "점수의 합계는 얼마지?"
- "평균 점수는 몇 점이지?"
- "가장 높은 점수는? 가장 낮은 점수는?"

이럴 때 사용하는 것이 바로 **집계 함수**입니다.

---

## 오늘의 목표

1. 집계 함수가 무엇인지 이해하기
2. `COUNT`로 데이터 개수 세기
3. `SUM`으로 합계 구하기
4. `AVG`로 평균 구하기
5. `MAX`로 최댓값 찾기
6. `MIN`으로 최솟값 찾기
7. `WHERE`와 집계 함수 함께 사용하기
8. NULL 값이 집계 함수에서 어떻게 처리되는지 확인하기

> **집계 함수는 여러 개의 데이터를 하나의 결과로 요약해 주는 함수입니다.**

---

## 1. 집계 함수란?

지금까지는 데이터를 한 줄씩 조회했습니다.

```sql
SELECT * FROM students;
```

이렇게 하면 테이블 안의 데이터가 여러 줄로 나옵니다. 하지만 여러 줄의 데이터를 **하나의 값으로 요약**하고 싶을 때가 있습니다. 학생 수를 알고 싶다면 이름을 모두 볼 필요 없이 전체 인원 수만 알면 됩니다.

```sql
SELECT COUNT(*) FROM students;
```

이런 식으로 여러 행을 계산해 하나의 결과를 만들어 주는 함수를 집계 함수라고 합니다.

| 함수 | 하는 일 |
|---|---|
| `COUNT` | 개수 세기 |
| `SUM` | 합계 구하기 |
| `AVG` | 평균 구하기 |
| `MAX` | 가장 큰 값 찾기 |
| `MIN` | 가장 작은 값 찾기 |

---

## 2. 실습 데이터 준비하기

집계 함수를 실습하려면 숫자 컬럼이 필요합니다. 기존 `students` 테이블에 `score` 컬럼을 추가합니다.

```sql
USE school;
TRUNCATE TABLE students;

INSERT INTO students (name, grade, class_name)
VALUES ('김부장',   3, '컴퓨터과'),
       ('혼이',     1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스',   3, '서버반'),
       ('파이썬',   1, '프로그래밍반'),
       ('김코딩',   1, '컴퓨터과'),
       ('데이터왕', 2, '데이터베이스반'),
       ('홍길동',   2, '컴퓨터과'),
       ('이몽룡',   3, '데이터베이스반'),
       ('정렬이',   1, 'SQL반');

ALTER TABLE students ADD score INT;

DESC students;
```

`score` 컬럼이 추가되었다면 정상입니다. 이제 학생별 점수를 입력합니다.

```sql
UPDATE students SET score = 85 WHERE name = '김부장';
UPDATE students SET score = 90 WHERE name = '혼이';
UPDATE students SET score = 78 WHERE name = '라즈베리';
UPDATE students SET score = 88 WHERE name = '리눅스';
UPDATE students SET score = 95 WHERE name = '파이썬';
UPDATE students SET score = 82 WHERE name = '김코딩';
UPDATE students SET score = 91 WHERE name = '데이터왕';
UPDATE students SET score = 76 WHERE name = '홍길동';
UPDATE students SET score = 89 WHERE name = '이몽룡';

SELECT id, name, grade, class_name, score FROM students;
```

일부러 `정렬이` 학생의 점수는 입력하지 않았습니다. `score`가 NULL로 남아 있습니다.

![점수 입력 후 students 전체 조회](/assets/images/sql-practice/09-score-null.png)

*맨 아래 `정렬이`의 score가 NULL입니다. 오늘 이 NULL이 집계 결과를 어떻게 바꾸는지가 핵심입니다.*

> 💡 `ALTER TABLE`은 14편에서 자세히 다룹니다. 지금은 "컬럼을 하나 추가하는구나" 정도만 알고 넘어가세요.

---

## 3. COUNT로 데이터 개수 세기

```sql
SELECT COUNT(*) FROM students;
```

```text
+----------+
| COUNT(*) |
+----------+
|       10 |
+----------+
```

학생 데이터가 10개 있으므로 결과가 10입니다.

김부장식으로 말하면 이렇습니다.

> **"서류철 안에 서류가 몇 장 있는지 세는 겁니다."**

---

## 4. COUNT(*)와 COUNT(컬럼명)의 차이

```sql
SELECT COUNT(score) FROM students;
```

```text
+--------------+
| COUNT(score) |
+--------------+
|            9 |
+--------------+
```

왜 10이 아니라 9일까요? `정렬이` 학생의 `score` 값이 NULL이기 때문입니다.

| 표현 | 세는 것 |
|---|---|
| `COUNT(*)` | **전체 행** 개수 (NULL이 있어도 행은 센다) |
| `COUNT(score)` | **score 값이 있는 행만** (NULL 제외) |

김부장식으로 말하면 이렇습니다.

> **"COUNT(*)는 출석부에 이름이 몇 명 있는지 세는 것이고, COUNT(score)는 점수를 제출한 학생만 세는 것입니다."**

---

## 5. SUM으로 합계 구하기

```sql
SELECT SUM(score) FROM students;
```

```text
+------------+
| SUM(score) |
+------------+
|        774 |
+------------+
```

점수가 입력된 학생들의 총합이 774점이라는 뜻입니다. `SUM`은 숫자 컬럼에 사용합니다. 문자 컬럼에는 일반적으로 쓰지 않습니다.

---

## 6. AVG로 평균 구하기

```sql
SELECT AVG(score) FROM students;
```

```text
+------------+
| AVG(score) |
+------------+
|    86.0000 |
+------------+
```

평균 점수가 86점입니다. 여기서도 **NULL 값은 평균 계산에서 제외**됩니다. 즉, `정렬이` 학생은 평균 계산에 포함되지 않습니다.

> ⚠️ 774 ÷ 9 = 86.0입니다. 만약 NULL을 0점으로 보고 774 ÷ 10을 계산하면 77.4가 됩니다. **"미제출자를 계산에서 뺄 것인가, 0점으로 볼 것인가"** 는 분석 목적에 따라 달라지는 결정입니다.

---

## 7. ROUND로 평균 보기 좋게 출력하기

평균 결과가 소수점까지 길게 나올 수 있습니다. 이럴 때 `ROUND`를 함께 사용합니다.

```sql
SELECT ROUND(AVG(score), 1) FROM students;
```

```text
+----------------------+
| ROUND(AVG(score), 1) |
+----------------------+
|                 86.0 |
+----------------------+
```

컬럼 이름을 보기 좋게 바꾸고 싶다면 `AS`를 사용합니다.

```sql
SELECT ROUND(AVG(score), 1) AS average_score FROM students;
SELECT ROUND(AVG(score), 1) AS 평균점수 FROM students;
```

---

## 8. MAX로 가장 큰 값 찾기

```sql
SELECT MAX(score) FROM students;
```

```text
+------------+
| MAX(score) |
+------------+
|         95 |
+------------+
```

점수 중 가장 큰 값이 95입니다.

## 9. MIN으로 가장 작은 값 찾기

```sql
SELECT MIN(score) FROM students;
```

```text
+------------+
| MIN(score) |
+------------+
|         76 |
+------------+
```

가장 작은 값이 76입니다.

---

## 10. 여러 집계 함수 한 번에 사용하기

```sql
SELECT
  COUNT(*)                    AS 전체학생수,
  COUNT(score)                AS 점수입력수,
  SUM(score)                  AS 점수합계,
  ROUND(AVG(score), 1)        AS 평균점수,
  MAX(score)                  AS 최고점수,
  MIN(score)                  AS 최저점수
FROM students;
```

```text
+------------+------------+----------+----------+----------+----------+
| 전체학생수 | 점수입력수 | 점수합계 | 평균점수 | 최고점수 | 최저점수 |
+------------+------------+----------+----------+----------+----------+
|         10 |          9 |      774 |     86.0 |       95 |       76 |
+------------+------------+----------+----------+----------+----------+
```

이렇게 하면 학생 데이터를 한눈에 요약할 수 있습니다.

김부장식으로 말하면 이렇습니다.

> **"서류를 한 장씩 넘기지 않아도, 전체 현황표를 한 번에 보는 겁니다."**

---

## 11. WHERE와 집계 함수 함께 사용하기

집계 함수는 `WHERE`와 함께 사용할 수 있습니다.

```sql
SELECT COUNT(*) AS 일학년학생수
FROM students
WHERE grade = 1;

SELECT ROUND(AVG(score), 1) AS 일학년평균
FROM students
WHERE grade = 1;

SELECT MAX(score) AS 이학년최고점수
FROM students
WHERE grade = 2;

SELECT MIN(score) AS 삼학년최저점수
FROM students
WHERE grade = 3;
```

> 💡 별명을 `1학년학생수`처럼 숫자로 시작하면 SQL이 열 이름으로 해석하지 못할 수 있습니다. 실습에서는 `일학년학생수`처럼 숫자를 피하거나 백틱으로 감싸세요.

즉, `WHERE`로 먼저 대상을 고르고, 그 대상에 대해 집계 함수를 적용합니다.

```text
WHERE      → 계산할 대상을 먼저 고른다.
집계 함수   → 고른 데이터들을 하나의 값으로 요약한다.
```

---

## 12. 학과별 집계는 어떻게 할까?

"컴퓨터과 평균, 서버반 평균, 데이터베이스반 평균을 각각 구할 수는 없을까?" 가능합니다. 이때는 `GROUP BY`가 필요합니다.

```sql
SELECT class_name, ROUND(AVG(score), 1) AS 평균점수
FROM students
GROUP BY class_name;
```

`GROUP BY`는 다음 편에서 자세히 다룹니다. 오늘은 이렇게만 기억하면 됩니다.

| 목적 | 필요한 것 |
|---|---|
| 전체 합계·평균·개수 | 집계 함수만 |
| 학년별·학과별·반별 통계 | `GROUP BY` + 집계 함수 |

김부장식으로 말하면 이렇습니다.

> **"오늘은 전체 현황표를 보는 날이고, 다음 시간에는 반별로 나눠서 보는 법을 배웁니다."**

---

## 13. NULL과 집계 함수

이번 실습에서 `정렬이` 학생의 `score`는 NULL입니다.

```sql
SELECT * FROM students WHERE score IS NULL;
```

```text
+----+--------+-------+------------+-------+
| id | name   | grade | class_name | score |
+----+--------+-------+------------+-------+
| 10 | 정렬이 |     1 | SQL반      |  NULL |
+----+--------+-------+------------+-------+
```

이 상태에서 두 결과를 비교해 보세요.

```sql
SELECT COUNT(*) FROM students;      -- 10
SELECT COUNT(score) FROM students;   -- 9
```

| 함수 | NULL 처리 |
|---|---|
| `COUNT(*)` | 전체 행 개수 |
| `COUNT(컬럼)` | NULL이 아닌 값의 개수 |
| `SUM(컬럼)` | NULL을 제외하고 합계 |
| `AVG(컬럼)` | NULL을 제외하고 평균 |
| `MAX(컬럼)` | NULL을 제외하고 최댓값 |
| `MIN(컬럼)` | NULL을 제외하고 최솟값 |

> 💡 **모든 값이 NULL인 컬럼**에 `SUM`을 적용하면 0이 아니라 **NULL**이 나옵니다. `AVG`도 NULL입니다. "데이터가 없음"과 "합계가 0"은 다르기 때문입니다. 리포트를 만들 때 이 차이가 버그로 이어집니다.

---

## 14. NULL을 0으로 보고 계산하고 싶다면?

경우에 따라 NULL을 0점으로 보고 평균을 내고 싶을 수도 있습니다. 그럴 때는 `IFNULL`을 사용합니다.

```sql
SELECT AVG(IFNULL(score, 0)) FROM students;
```

```text
score가 NULL이면 0으로 바꾸고, 그 값으로 평균을 계산한다.
```

소수 첫째 자리까지 보기 좋게 표시하면 이렇게 씁니다.

```sql
SELECT ROUND(AVG(IFNULL(score, 0)), 1) AS NULL포함평균
FROM students;
```

```text
+--------------+
| NULL포함평균 |
+--------------+
|         77.4 |
+--------------+
```

단, 이 방식은 조심해야 합니다. 점수가 아직 입력되지 않은 학생을 0점으로 처리하면 평균이 크게 낮아질 수 있습니다. 실제 데이터 분석에서는 이렇게 생각해야 합니다.

> **NULL을 제외할 것인가? NULL을 0으로 볼 것인가?**

김부장식으로 말하면 이렇습니다.

> **"미제출을 계산에서 뺄 것인지, 0점으로 볼 것인지는 상황에 따라 다릅니다."**

> 💡 표준 SQL의 `COALESCE(score, 0)`도 같은 역할을 합니다. MySQL에서는 `IFNULL`이 더 짧고, 다른 DB로 옮길 가능성이 있으면 `COALESCE`가 안전합니다.

---

## 15. 조건을 붙여 점수 통계 보기

```sql
SELECT COUNT(*) AS 컴퓨터과학생수
FROM students WHERE class_name = '컴퓨터과';

SELECT ROUND(AVG(score), 1) AS 컴퓨터과평균
FROM students WHERE class_name = '컴퓨터과';

SELECT COUNT(*) AS 팔십점이상학생수
FROM students WHERE score >= 80;

SELECT MAX(score) AS 구십점이상최고점수
FROM students WHERE score >= 90;

SELECT COUNT(*) AS 점수미입력학생수
FROM students WHERE score IS NULL;
```

이렇게 집계 함수와 `WHERE`를 함께 사용하면 원하는 조건에 맞는 통계를 쉽게 구할 수 있습니다.

---

## 16. 자주 발생하는 실수

| 실수 | 설명 | 해결 |
|---|---|---|
| `COUNT(*)`와 `COUNT(컬럼)`을 같은 것으로 생각 | NULL 포함 여부가 다름 | 목적에 맞게 선택 |
| `AVG`가 NULL을 제외하는 줄 모름 | 미입력자가 빠진 평균 | `IFNULL` 또는 `COALESCE` |
| 문자 컬럼에 `SUM`/`AVG` | `AVG(name)`은 의미 없음 | 숫자 컬럼 사용 |
| 학과별 평균에 `GROUP BY` 누락 | 전체 평균 하나만 나옴 | `GROUP BY class_name` |
| 집계 함수를 `WHERE`에 사용 | `WHERE COUNT(*) > 5`는 오류 | `HAVING` (11편) |

```sql
-- 잘못된 예: WHERE에 집계 함수
SELECT class_name FROM students WHERE COUNT(*) > 5;
```

집계 결과에 조건을 걸 때는 `HAVING`을 씁니다. 11편에서 자세히 다룹니다.

---

## 17. 오늘 실습 코드 전체 정리

```sql
USE school;
TRUNCATE TABLE students;

INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과'),
       ('혼이', 1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스', 3, '서버반'),
       ('파이썬', 1, '프로그래밍반'),
       ('김코딩', 1, '컴퓨터과'),
       ('데이터왕', 2, '데이터베이스반'),
       ('홍길동', 2, '컴퓨터과'),
       ('이몽룡', 3, '데이터베이스반'),
       ('정렬이', 1, 'SQL반');

ALTER TABLE students ADD score INT;

UPDATE students SET score = 85 WHERE name = '김부장';
UPDATE students SET score = 90 WHERE name = '혼이';
UPDATE students SET score = 78 WHERE name = '라즈베리';
UPDATE students SET score = 88 WHERE name = '리눅스';
UPDATE students SET score = 95 WHERE name = '파이썬';
UPDATE students SET score = 82 WHERE name = '김코딩';
UPDATE students SET score = 91 WHERE name = '데이터왕';
UPDATE students SET score = 76 WHERE name = '홍길동';
UPDATE students SET score = 89 WHERE name = '이몽룡';

SELECT id, name, grade, class_name, score FROM students;

SELECT COUNT(*) FROM students;
SELECT COUNT(score) FROM students;
SELECT SUM(score) FROM students;
SELECT AVG(score) FROM students;
SELECT ROUND(AVG(score), 1) AS 평균점수 FROM students;
SELECT MAX(score) FROM students;
SELECT MIN(score) FROM students;

SELECT
  COUNT(*) AS 전체학생수,
  COUNT(score) AS 점수입력수,
  SUM(score) AS 점수합계,
  ROUND(AVG(score), 1) AS 평균점수,
  MAX(score) AS 최고점수,
  MIN(score) AS 최저점수
FROM students;

SELECT COUNT(*) AS 일학년학생수 FROM students WHERE grade = 1;
SELECT ROUND(AVG(score), 1) AS 일학년평균 FROM students WHERE grade = 1;
SELECT COUNT(*) AS 점수미입력학생수 FROM students WHERE score IS NULL;
SELECT ROUND(AVG(IFNULL(score, 0)), 1) AS NULL포함평균 FROM students;
```

---

## 김부장의 정리

- `COUNT`는 개수를 센다. `COUNT(*)`는 전체 행, `COUNT(컬럼)`은 NULL이 아닌 값의 개수다.
- `SUM`은 합계, `AVG`는 평균, `MAX`는 최댓값, `MIN`은 최솟값이다.
- 집계 함수는 `WHERE`와 함께 사용할 수 있다.
- NULL은 집계 함수에서 보통 제외된다.
- NULL을 0으로 보고 싶다면 `IFNULL`을 사용할 수 있다.

김부장식으로 다시 정리하면 이렇습니다.

> **COUNT는 몇 개인지 세기, SUM은 모두 더하기, AVG는 평균 내기, MAX는 가장 큰 값 찾기, MIN은 가장 작은 값 찾기입니다.**

---

## 마무리

처음에는 전체 학생 수를 세어 보았습니다.

```sql
SELECT COUNT(*) FROM students;
```

그다음에는 점수 합계와 평균을 구했습니다.

```sql
SELECT SUM(score), AVG(score) FROM students;
```

최고 점수와 최저 점수도 찾았습니다.

```sql
SELECT MAX(score), MIN(score) FROM students;
```

데이터베이스는 단순히 데이터를 저장하는 공간이 아닙니다. 저장된 데이터를 계산하고, 요약하고, 의미 있는 정보로 바꿔 주는 도구입니다. 오늘 배운 집계 함수는 그 첫걸음입니다. 김부장도 이제 학생 데이터를 보며 혼잣말을 합니다.

> "음… 이제 표가 아니라 통계가 보이기 시작하는군."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 8편 정렬과 개수 제한](/database/sql-practice-08-order-by-limit/) · **9편 · 집계 함수** · [시리즈 전체 보기](/categories/#database) · [10편 GROUP BY →](/database/sql-practice-10-group-by/)

**다음 시간 예고** — [SQL 실습 #10] MySQL GROUP BY 기초. 전체 평균이 아니라 학년별 평균, 학과별 학생 수, 반별 최고 점수처럼 **그룹으로 묶어 계산하는 방법**을 알아봅니다.
