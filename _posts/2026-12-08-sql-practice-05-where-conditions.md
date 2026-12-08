---
layout: single
title: "[SQL 실습 #05] MySQL 조건 검색 더 깊게 보기 | WHERE, BETWEEN, IS NULL, NOT, LIKE 응용"
excerpt: "WHERE는 서류철에서 조건에 맞는 서류만 골라내는 필터입니다. BETWEEN 범위 검색, NOT·NOT IN, IS NULL, LIKE와 NOT LIKE, AND·OR 괄호 함정까지 실습 문제와 함께 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 4편 데이터 조회 SELECT](/database/sql-practice-04-select-basics/) · **5편 · 조건 검색** · [시리즈 전체 보기](/categories/#database) · [6편 데이터 수정 UPDATE →](/database/sql-practice-06-update-set/)

![WHERE 조건 검색을 설명하는 김부장 표지](/assets/images/sql-practice/05-poster.jpg)

*"서류철 전체를 다 뒤지는 게 아니라, 조건에 맞는 서류만 골라서 꺼내 보는 겁니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 `SELECT`로 데이터를 꺼내 보는 방법을 배웠습니다.

```sql
SELECT * FROM students;
SELECT * FROM students WHERE grade = 3;
```

`SELECT`가 데이터를 꺼내 보는 명령어라면, `WHERE`는 그중에서 **필요한 데이터만 골라내는 필터**입니다. 오늘은 이 `WHERE`를 조금 더 깊게 살펴보겠습니다.

---

## 오늘의 목표

1. `WHERE` 기본 복습하기
2. 비교 연산자 다시 정리하기
3. `BETWEEN`으로 범위 검색하기
4. `NOT`으로 조건 반대로 검색하기
5. `IS NULL`로 비어 있는 값 찾기
6. `IS NOT NULL`로 값이 있는 데이터 찾기
7. `LIKE`로 문자 검색 응용하기
8. `AND`와 `OR`를 함께 사용할 때 괄호 쓰기
9. 조건 검색 실습 문제 풀기

> **WHERE는 테이블에서 원하는 조건에 맞는 데이터만 골라내는 SQL 필터입니다.**

---

## 1. 서버 실행과 데이터베이스 선택

```bash
sudo service mysql start
sudo mysql
```

```sql
USE school;
SHOW TABLES;
```

## 2. 실습 데이터 준비하기

조건 검색을 정확히 확인하기 위해 데이터를 새로 넣고 시작합니다.

```sql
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
       ('이몽룡',   3, '데이터베이스반');

INSERT INTO students (name) VALUES ('정보없음');
```

마지막 데이터는 `name`만 입력했기 때문에 `grade`와 `class_name`이 NULL로 들어갑니다.

```sql
SELECT * FROM students;
```

```text
+----+----------+-------+----------------+---------------------+
| id | name     | grade | class_name     | created_at          |
+----+----------+-------+----------------+---------------------+
|  1 | 김부장   |     3 | 컴퓨터과       | 2026-08-01 19:00:00 |
|  2 | 혼이     |     1 | 영혼반         | 2026-08-01 19:00:00 |
|  3 | 라즈베리 |     2 | 임베디드반     | 2026-08-01 19:00:00 |
|  4 | 리눅스   |     3 | 서버반         | 2026-08-01 19:00:00 |
|  5 | 파이썬   |     1 | 프로그래밍반   | 2026-08-01 19:00:00 |
|  6 | 김코딩   |     1 | 컴퓨터과       | 2026-08-01 19:00:00 |
|  7 | 데이터왕 |     2 | 데이터베이스반 | 2026-08-01 19:00:00 |
|  8 | 홍길동   |     2 | 컴퓨터과       | 2026-08-01 19:00:00 |
|  9 | 이몽룡   |     3 | 데이터베이스반 | 2026-08-01 19:00:00 |
| 10 | 정보없음 |  NULL | NULL           | 2026-08-01 19:00:00 |
+----+----------+-------+----------------+---------------------+
10 rows in set (0.00 sec)
```

이제 조건 검색을 시작해 보겠습니다.

---

## 3. WHERE 기본 복습하기

```sql
SELECT 컬럼명 FROM 테이블명 WHERE 조건;
```

3학년 학생만 조회하려면 이렇게 입력합니다.

```sql
SELECT * FROM students WHERE grade = 3;
```

```text
+----+--------+-------+----------------+---------------------+
| id | name   | grade | class_name     | created_at          |
+----+--------+-------+----------------+---------------------+
|  1 | 김부장 |     3 | 컴퓨터과       | 2026-08-01 19:00:00 |
|  4 | 리눅스 |     3 | 서버반         | 2026-08-01 19:00:00 |
|  9 | 이몽룡 |     3 | 데이터베이스반 | 2026-08-01 19:00:00 |
+----+--------+-------+----------------+---------------------+
```

이 명령은 이렇게 해석합니다.

> students 테이블에서 grade 값이 3인 데이터만 전체 컬럼으로 보여줘.

---

## 4. 비교 연산자 다시 정리하기

| 연산자 | 뜻 |
|---|---|
| `=` | 같다 |
| `!=` | 같지 않다 |
| `<>` | 같지 않다 |
| `>` | 크다 |
| `>=` | 크거나 같다 |
| `<` | 작다 |
| `<=` | 작거나 같다 |

```sql
SELECT * FROM students WHERE grade >= 2;
SELECT * FROM students WHERE grade != 1;
SELECT * FROM students WHERE grade <> 1;
```

`!=`와 `<>`는 둘 다 "같지 않다"는 의미입니다.

> ⚠️ 다만 여기서 주의할 점이 있습니다. **NULL은 일반적인 값이 아니기 때문에 `!=`, `<>` 같은 비교 연산자로 제대로 찾을 수 없습니다.** `grade != 1`의 결과에 `정보없음`(grade NULL)이 나오지 않는 이유입니다. NULL은 따로 `IS NULL`, `IS NOT NULL`을 사용해야 합니다.

---

## 5. BETWEEN으로 범위 검색하기

1학년부터 2학년까지 조회하고 싶다면 이렇게 쓸 수 있습니다.

```sql
SELECT * FROM students WHERE grade >= 1 AND grade <= 2;
```

범위를 나타낼 때는 `BETWEEN`이 더 보기 쉽습니다.

```sql
SELECT * FROM students WHERE grade BETWEEN 1 AND 2;
```

> grade 값이 1 이상 2 이하인 데이터를 조회한다.

즉, `BETWEEN 1 AND 2`에는 **1과 2가 모두 포함**됩니다.

김부장식으로 말하면 이렇습니다.

> **"1번부터 2번까지 서류를 가져오라고 하면, 1번과 2번 서류도 포함해서 가져오는 겁니다."**

---

## 6. BETWEEN 날짜 검색 예시

`created_at`은 데이터가 입력된 시간입니다. 날짜 범위를 검색할 때도 `BETWEEN`을 사용할 수 있습니다.

```sql
SELECT * FROM students
WHERE created_at BETWEEN '2026-08-01 00:00:00'
                     AND '2026-08-01 23:59:59';
```

2026년 8월 1일 하루 동안 입력된 데이터를 찾는 예시입니다. 날짜나 시간도 문자처럼 작은따옴표로 감쌉니다.

| 종류 | 예 |
|---|---|
| 숫자 범위 | `grade BETWEEN 1 AND 2` |
| 날짜 범위 | `created_at BETWEEN 시작시간 AND 끝시간` |

> 💡 날짜 컬럼이 `DATE` 타입이면 `BETWEEN '2026-08-01' AND '2026-08-01'`처럼 써도 되지만, `DATETIME`이면 시각까지 포함해야 합니다. "8월 1일 하루"를 정확히 잡으려면 `>= '2026-08-01' AND < '2026-08-02'` 형태가 더 안전합니다. 끝 시각을 `23:59:59`로 두면 그 사이 1초 미만 값이 빠질 수 있기 때문입니다.

---

## 7. NOT으로 조건 반대로 검색하기

`NOT`은 조건을 반대로 바꿀 때 사용합니다.

```sql
SELECT * FROM students WHERE NOT grade = 1;
```

> grade가 1인 조건이 아닌 데이터, 즉 1학년이 아닌 학생.

같은 의미로 이렇게 쓸 수도 있습니다.

```sql
SELECT * FROM students WHERE grade != 1;
SELECT * FROM students WHERE grade <> 1;
```

그러면 2학년, 3학년 학생들이 조회됩니다. 하지만 **grade가 NULL인 학생은 결과에 나오지 않을 수 있습니다.** NULL은 "값이 없음"이라는 특수한 상태이기 때문입니다.

---

## 8. NOT IN 사용하기

여러 값에 해당하지 않는 데이터를 찾고 싶을 때는 `NOT IN`을 사용합니다.

```sql
SELECT * FROM students WHERE grade NOT IN (1, 2);
```

> grade 값이 1도 아니고 2도 아닌 데이터를 조회한다. 즉 3학년 학생들.

| 연산자 | 뜻 |
|---|---|
| `IN` | 여러 값 중 하나에 해당 |
| `NOT IN` | 여러 값 중 어느 것에도 해당하지 않음 |

---

## 9. IS NULL로 비어 있는 값 찾기

3편에서 NULL은 0이나 빈 문자열과 다르다고 했습니다.

| 값 | 의미 |
|---|---|
| `0` | 숫자 0 |
| `''` | 빈 문자열 |
| `NULL` | 값이 없음 / 알 수 없음 |

`정보없음` 학생은 `name`만 입력했기 때문에 `grade`와 `class_name`이 NULL입니다. 학년 정보가 비어 있는 데이터를 찾아보겠습니다.

```sql
SELECT * FROM students WHERE grade IS NULL;
```

```text
+----+----------+-------+------------+---------------------+
| id | name     | grade | class_name | created_at          |
+----+----------+-------+------------+---------------------+
| 10 | 정보없음 |  NULL | NULL       | 2026-08-01 19:00:00 |
+----+----------+-------+------------+---------------------+
```

여기서 중요한 점이 있습니다. NULL은 아래처럼 찾으면 **안 됩니다.**

```sql
-- 잘못된 방식: 결과가 나오지 않음
SELECT * FROM students WHERE grade = NULL;
```

NULL은 `=`로 비교하지 않고, 반드시 `IS NULL`을 사용합니다.

김부장식으로 말하면 이렇습니다.

> **"빈칸은 숫자나 글자가 아니라, 비어 있는 상태로 따로 확인해야 합니다."**

---

## 10. IS NOT NULL로 값이 있는 데이터 찾기

학년 정보가 입력된 학생만 조회해 보겠습니다.

```sql
SELECT * FROM students WHERE grade IS NOT NULL;
```

`정보없음` 학생처럼 학년 정보가 없는 데이터는 제외됩니다. 학과 정보가 있는 데이터만 찾고 싶다면 이렇게 합니다.

```sql
SELECT * FROM students WHERE class_name IS NOT NULL;
```

실제 데이터에서 NULL을 찾는 것은 중요합니다. 데이터가 비어 있는 상태를 확인해야 수정하거나 보완할 수 있기 때문입니다.

> 💡 `WHERE grade != 1`과 `WHERE grade IS NULL OR grade != 1`은 다릅니다. **NULL을 포함해서 "1학년이 아닌 모든 학생"을 찾으려면 `WHERE grade IS NULL OR grade <> 1`처럼 NULL을 따로 챙겨야** 합니다.

---

## 11. LIKE로 문자 검색 응용하기

이름이 김으로 시작하는 학생을 찾아보겠습니다.

```sql
SELECT * FROM students WHERE name LIKE '김%';
```

| 패턴 | 뜻 |
|---|---|
| `'김%'` | 김으로 시작하는 값 |
| `'%김'` | 김으로 끝나는 값 |
| `'%김%'` | 김이 포함된 값 |

```sql
SELECT * FROM students WHERE name LIKE '%김%';
SELECT * FROM students WHERE class_name LIKE '%반%';
```

학과명에 `반`이 들어간 데이터를 찾으면 영혼반, 임베디드반, 서버반, 프로그래밍반, 데이터베이스반이 나옵니다.

### LIKE와 NOT LIKE

특정 글자가 포함되지 않은 데이터를 찾을 때는 `NOT LIKE`를 사용합니다.

```sql
SELECT * FROM students WHERE class_name NOT LIKE '%반%';
```

결과에는 `컴퓨터과`처럼 `반`이 들어가지 않은 학과명이 나옵니다. 하지만 여기서도 `class_name`이 NULL인 데이터는 `LIKE`/`NOT LIKE` 비교에서 예상과 다르게 빠집니다. NULL까지 함께 고려하려면 조건을 추가합니다.

```sql
SELECT * FROM students
WHERE class_name NOT LIKE '%반%'
   OR class_name IS NULL;
```

> ⚠️ `LIKE '%반%'`처럼 앞에 `%`가 붙으면 인덱스를 타지 못합니다. 데이터가 커지면 느려지므로, 자주 검색하는 값은 21편에서 배우는 인덱스 설계를 함께 고민해야 합니다.

---

## 12. AND와 OR 함께 사용할 때 주의하기

조건을 여러 개 연결할 때 `AND`와 `OR`를 함께 사용할 수 있습니다. 그런데 이때는 주의해야 합니다.

```sql
SELECT * FROM students
WHERE grade = 1 OR grade = 2
AND class_name = '컴퓨터과';
```

처음 보는 사람은 이렇게 생각합니다.

> 1학년 또는 2학년이면서 컴퓨터과인 학생

하지만 SQL은 **`AND`를 `OR`보다 먼저** 처리합니다. 실제 의미는 이렇게 해석됩니다.

> grade = 1 이거나, (grade = 2 이면서 class_name = '컴퓨터과')인 데이터

의도와 다르게 결과가 나옵니다. 이럴 때는 괄호를 사용합니다.

```sql
SELECT * FROM students
WHERE (grade = 1 OR grade = 2)
AND class_name = '컴퓨터과';
```

이제 의미가 분명해졌습니다.

> 1학년 또는 2학년 중에서 컴퓨터과인 학생을 조회한다.

김부장식으로 말하면 이렇습니다.

> **"조건이 여러 개일 때는 괄호로 묶어줘야 MySQL이 내 마음을 오해하지 않습니다."**

---

## 13. 괄호 없는 조건과 괄호 있는 조건 비교하기

```sql
-- 괄호 없음: grade = 3 이 섞여 나올 수 있음
SELECT * FROM students
WHERE grade = 1 OR grade = 2 AND class_name = '컴퓨터과';

-- 괄호 있음: 1·2학년 중 컴퓨터과만
SELECT * FROM students
WHERE (grade = 1 OR grade = 2) AND class_name = '컴퓨터과';
```

두 결과를 직접 비교해 보세요. SQL 조건문에서는 "대충 이 뜻이겠지"라고 생각하면 안 됩니다. 조건이 복잡해질수록 괄호로 의도를 분명히 표현하는 습관이 좋습니다.

---

## 14. 조건 검색 실습 문제

| 문제 | 정답 쿼리 |
|---|---|
| 1. 2학년 학생만 | `SELECT * FROM students WHERE grade = 2;` |
| 2. 2학년 이상 | `SELECT * FROM students WHERE grade >= 2;` |
| 3. 1~2학년 | `SELECT * FROM students WHERE grade BETWEEN 1 AND 2;` |
| 4. 학년 정보가 없는 학생 | `SELECT * FROM students WHERE grade IS NULL;` |
| 5. 학과 정보가 있는 학생 | `SELECT * FROM students WHERE class_name IS NOT NULL;` |
| 6. 이름이 김으로 시작 | `SELECT * FROM students WHERE name LIKE '김%';` |
| 7. 학과명에 '데이터' 포함 | `SELECT * FROM students WHERE class_name LIKE '%데이터%';` |
| 8. 1·2학년 중 컴퓨터과 | `SELECT * FROM students WHERE (grade = 1 OR grade = 2) AND class_name = '컴퓨터과';` |

---

## 15. 자주 발생하는 실수

| 실수 | 잘못된 예 | 올바른 예 |
|---|---|---|
| NULL을 `=`로 비교 | `WHERE grade = NULL` | `WHERE grade IS NULL` |
| 문자열 따옴표 누락 | `WHERE class_name = 컴퓨터과` | `WHERE class_name = '컴퓨터과'` |
| `%` 위치 혼동 | 김이 포함: `LIKE '김%'` | `LIKE '%김%'` |
| `AND`/`OR` 괄호 생략 | `a OR b AND c` | `(a OR b) AND c` |
| `BETWEEN` 경계 오해 | "1과 2 사이"를 1,2 제외로 생각 | 1과 2 **포함** |

---

## 16. 오늘 실습 코드 전체 정리

```sql
USE school;

SELECT * FROM students WHERE grade = 3;
SELECT * FROM students WHERE grade BETWEEN 1 AND 2;
SELECT * FROM students WHERE NOT grade = 1;
SELECT * FROM students WHERE grade NOT IN (1, 2);
SELECT * FROM students WHERE grade IS NULL;
SELECT * FROM students WHERE grade IS NOT NULL;
SELECT * FROM students WHERE name LIKE '김%';
SELECT * FROM students WHERE name LIKE '%김%';
SELECT * FROM students WHERE class_name LIKE '%반%';
SELECT * FROM students WHERE class_name NOT LIKE '%반%' OR class_name IS NULL;
SELECT * FROM students WHERE (grade = 1 OR grade = 2) AND class_name = '컴퓨터과';
```

---

## 김부장의 정리

- `WHERE`는 조건에 맞는 데이터만 조회할 때 사용한다.
- `BETWEEN A AND B`는 **A 이상 B 이하**다.
- `NOT`, `NOT IN`은 조건을 반대로 바꾼다.
- NULL은 `=`로 비교하지 않고 `IS NULL`로 찾는다.
- 값이 있는 데이터는 `IS NOT NULL`로 찾는다.
- `LIKE`의 `%`는 아무 글자나 올 수 있다는 뜻이다.
- `AND`와 `OR`를 함께 쓸 때는 괄호를 쓰는 것이 안전하다.

김부장식으로 다시 정리하면 이렇습니다.

> **WHERE는 필터입니다. BETWEEN은 범위 필터, IS NULL은 빈칸 찾기, LIKE는 글자 찾기, 괄호는 조건의 뜻을 분명하게 만드는 안전장치입니다.**

---

## 마무리

지난 시간에는 단순히 이런 정도로 사용했습니다.

```sql
SELECT * FROM students WHERE grade = 3;
```

오늘은 여기서 한 걸음 더 나아갔습니다.

```sql
SELECT * FROM students WHERE grade BETWEEN 1 AND 2;
SELECT * FROM students WHERE grade IS NULL;
SELECT * FROM students WHERE name LIKE '김%';
SELECT * FROM students WHERE (grade = 1 OR grade = 2) AND class_name = '컴퓨터과';
```

SQL은 단순히 데이터를 저장하는 도구가 아닙니다. **필요한 데이터를 정확히 찾아내는 도구**입니다. 그리고 그 시작에 `WHERE`가 있습니다.

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 4편 데이터 조회 SELECT](/database/sql-practice-04-select-basics/) · **5편 · 조건 검색** · [시리즈 전체 보기](/categories/#database) · [6편 데이터 수정 UPDATE →](/database/sql-practice-06-update-set/)

**다음 시간 예고** — [SQL 실습 #06] MySQL 데이터 수정하기. 이미 입력된 데이터를 안전하게 고치는 `UPDATE`·`SET`·`WHERE`를 실습합니다.
