---
layout: single
title: "[SQL 실습 #04] MySQL 데이터 조회하기 | SELECT 기초"
excerpt: "넣은 데이터를 꺼내 보는 첫 명령, SELECT. 전체 조회와 컬럼 선택, AS 별명, WHERE 비교 조건, AND·OR·IN, DISTINCT와 COUNT까지 한 번에 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 데이터 분석]
redirect_from:
  - "/database/sql-practice-03-select-where/"
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 3편 데이터 입력 INSERT](/database/sql-practice-03-insert-into/) · **4편 · 데이터 조회 SELECT** · [시리즈 전체 보기](/categories/#database) · [5편 조건 검색 더 깊게 →](/database/sql-practice-05-where-conditions/)

![SELECT 기초를 설명하는 김부장 표지](/assets/images/sql-practice/04-poster.jpg)

*"INSERT가 서류철에 자료를 넣는 일이라면, SELECT는 서류철에서 필요한 자료를 찾아 꺼내 보는 일입니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 `INSERT INTO`로 `students` 테이블에 학생 데이터를 넣었습니다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과');
```

데이터를 넣었다면 이제 당연히 다음 단계가 필요합니다.

> "넣은 데이터를 어떻게 꺼내 볼까요?"

오늘은 MySQL에서 데이터를 조회할 때 사용하는 가장 기본적인 명령어인 **SELECT** 문을 알아보겠습니다.

> **SELECT는 테이블에 저장된 데이터를 꺼내 보는 SQL 명령어입니다.**

---

## 오늘의 목표

1. `SELECT` 기본 문법 이해하기
2. 전체 데이터 조회하기
3. 원하는 컬럼만 조회하기
4. 조건을 걸어 조회하기
5. 정렬해서 조회하기
6. 조회 개수 제한하기
7. 중복 없이 조회하기

---

## 1. 먼저 MySQL 서버 실행하기

```bash
sudo service mysql start
sudo mysql
```

```sql
USE school;
SHOW TABLES;
DESC students;
```

`students` 테이블이 보이면 준비 완료입니다. 구조는 다음과 같습니다.

| 컬럼 | 역할 |
|---|---|
| `id` | 학생 번호 |
| `name` | 이름 |
| `grade` | 학년 |
| `class_name` | 반 또는 학과 |
| `created_at` | 데이터 입력 시간 |

---

## 2. 실습 데이터 준비하기

조회 실습을 위해 데이터를 넣어 두고 시작합니다. 이미 데이터가 있다면 그대로 사용해도 됩니다. 처음부터 깔끔하게 하고 싶다면 테이블을 비운 뒤 다시 넣습니다.

```sql
TRUNCATE TABLE students;

INSERT INTO students (name, grade, class_name)
VALUES ('김부장',   3, '컴퓨터과'),
       ('혼이',     1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스',   3, '서버반'),
       ('파이썬',   1, '프로그래밍반'),
       ('김코딩',   1, '컴퓨터과'),
       ('데이터왕', 2, '데이터베이스반');
```

> 💡 `TRUNCATE TABLE`은 테이블 구조는 그대로 두고 데이터만 모두 삭제합니다. 3편에서 본 것처럼 `DROP TABLE`과는 다릅니다.

---

## 3. SELECT 기본 문법

```sql
SELECT 컬럼명 FROM 테이블명;
```

조금 쉽게 풀면 이렇습니다.

> 어떤 컬럼을 볼지 정하고, 어느 테이블에서 가져올지 정한다.

`students` 테이블에서 이름만 보고 싶다면 이렇게 입력합니다.

```sql
SELECT name FROM students;
```

```text
+----------+
| name     |
+----------+
| 김부장   |
| 혼이     |
| 라즈베리 |
| 리눅스   |
| 파이썬   |
| 김코딩   |
| 데이터왕 |
+----------+
7 rows in set (0.00 sec)
```

> 💡 SQL은 문장을 **FROM → WHERE → SELECT → ORDER BY → LIMIT** 순서로 처리합니다. 우리가 쓰는 순서(`SELECT`가 먼저)와 실제 처리 순서가 다르다는 점이 뒤에서 별명(alias)이나 `HAVING`을 이해할 때 중요해집니다.

---

## 4. 전체 데이터 조회하기

테이블 안의 모든 컬럼을 보고 싶을 때는 `*`를 사용합니다.

```sql
SELECT * FROM students;
```

`*`는 "모든 컬럼"이라는 뜻입니다.

```text
+----+----------+-------+----------------+---------------------+
| id | name     | grade | class_name     | created_at          |
+----+----------+-------+----------------+---------------------+
|  1 | 김부장   |     3 | 컴퓨터과       | 2026-08-01 14:00:00 |
|  2 | 혼이     |     1 | 영혼반         | 2026-08-01 14:00:00 |
|  3 | 라즈베리 |     2 | 임베디드반     | 2026-08-01 14:00:00 |
|  4 | 리눅스   |     3 | 서버반         | 2026-08-01 14:00:00 |
|  5 | 파이썬   |     1 | 프로그래밍반   | 2026-08-01 14:00:00 |
|  6 | 김코딩   |     1 | 컴퓨터과       | 2026-08-01 14:00:00 |
|  7 | 데이터왕 |     2 | 데이터베이스반 | 2026-08-01 14:00:00 |
+----+----------+-------+----------------+---------------------+
7 rows in set (0.00 sec)
```

처음 실습할 때는 `SELECT *`가 편합니다. 하지만 실제로는 필요한 컬럼만 골라 보는 습관이 좋습니다.

김부장식으로 말하면 이렇습니다.

> **"서류철 전체를 책상 위에 다 쏟아놓기보다, 필요한 항목만 꺼내 보는 게 깔끔합니다."**

---

## 5. 원하는 컬럼만 조회하기

```sql
SELECT name, class_name FROM students;
```

```text
+----------+----------------+
| name     | class_name     |
+----------+----------------+
| 김부장   | 컴퓨터과       |
| 혼이     | 영혼반         |
| 라즈베리 | 임베디드반     |
| 리눅스   | 서버반         |
| 파이썬   | 프로그래밍반   |
| 김코딩   | 컴퓨터과       |
| 데이터왕 | 데이터베이스반 |
+----------+----------------+
```

컬럼을 여러 개 조회할 때는 쉼표(`,`)로 구분합니다.

```sql
SELECT name, grade, class_name FROM students;
```

### 컬럼 이름에 별명 붙이기

조회 결과의 컬럼 이름을 보기 좋게 바꿀 수도 있습니다. 이때 사용하는 것이 `AS`입니다.

```sql
SELECT name AS 이름, grade AS 학년, class_name AS 학과
FROM students;
```

```text
+----------+------+----------------+
| 이름     | 학년 | 학과           |
+----------+------+----------------+
| 김부장   |    3 | 컴퓨터과       |
| 혼이     |    1 | 영혼반         |
| 라즈베리 |    2 | 임베디드반     |
| 리눅스   |    3 | 서버반         |
+----------+------+----------------+
```

`AS`는 생략할 수도 있습니다.

```sql
SELECT name 이름, grade 학년, class_name 학과
FROM students;
```

하지만 처음 배울 때는 `AS`를 써 주는 것이 더 명확합니다.

> ⚠️ **별명에 공백이나 한글 특수문자가 들어가면** 백틱으로 감싸야 합니다. `AS '이름'`처럼 작은따옴표를 쓰면 별명이 아니라 문자열로 해석될 수 있으니 주의하세요.

---

## 6. 조건을 걸어 조회하기

모든 데이터를 보는 것도 좋지만, 실제로는 필요한 데이터만 골라 보는 경우가 많습니다. 이때 사용하는 것이 `WHERE`입니다.

```sql
SELECT * FROM students WHERE grade = 3;
```

이 명령은 이렇게 해석합니다.

> students 테이블에서 grade 값이 3인 데이터만 전체 컬럼으로 보여줘.

```text
+----+--------+-------+------------+---------------------+
| id | name   | grade | class_name | created_at          |
+----+--------+-------+------------+---------------------+
|  1 | 김부장 |     3 | 컴퓨터과   | 2026-08-01 14:00:00 |
|  4 | 리눅스 |     3 | 서버반     | 2026-08-01 14:00:00 |
+----+--------+-------+------------+---------------------+
```

문자 데이터를 조건으로 쓸 때는 작은따옴표를 사용합니다.

```sql
SELECT *
FROM students
WHERE class_name = '컴퓨터과';
```

```text
+----+--------+-------+------------+---------------------+
| id | name   | grade | class_name | created_at          |
+----+--------+-------+------------+---------------------+
|  1 | 김부장 |     3 | 컴퓨터과   | 2026-08-01 14:00:00 |
|  6 | 김코딩 |     1 | 컴퓨터과   | 2026-08-01 14:00:00 |
+----+--------+-------+------------+---------------------+
```

숫자는 따옴표 없이, 문자는 작은따옴표로 감싸는 것이 기본입니다.

```sql
grade = 3
class_name = '컴퓨터과'
name = '김부장'
```

> ⚠️ **SQL에서는 `==`가 아니라 `=`입니다.** `WHERE grade == 3`은 문법 오류입니다. C·자바·파이썬을 하던 사람이 가장 먼저 밟는 지뢰입니다.

---

## 7. 비교 연산자 사용하기

`WHERE`에서는 다양한 비교 연산자를 사용할 수 있습니다.

| 연산자 | 뜻 |
|---|---|
| `=` | 같다 |
| `!=` | 같지 않다 |
| `<>` | 같지 않다 |
| `>` | 크다 |
| `>=` | 크거나 같다 |
| `<` | 작다 |
| `<=` | 작거나 같다 |

2학년 이상만 조회하려면 이렇게 합니다.

```sql
SELECT * FROM students WHERE grade >= 2;
```

1학년이 아닌 학생만 조회하려면 둘 중 아무거나 씁니다.

```sql
SELECT * FROM students WHERE grade != 1;
SELECT * FROM students WHERE grade <> 1;
```

---

## 8. 여러 조건 함께 사용하기: AND와 OR

**AND**는 두 조건을 모두 만족해야 합니다.

```sql
SELECT *
FROM students
WHERE grade = 3
AND class_name = '컴퓨터과';
```

> "3학년이면서 컴퓨터과인 학생을 조회해줘."

**OR**은 둘 중 하나만 만족해도 됩니다.

```sql
SELECT *
FROM students
WHERE grade = 1
OR grade = 2;
```

> "1학년이거나 2학년인 학생을 조회해줘."

김부장식으로 말하면 이렇습니다.

> **"AND는 조건을 모두 통과해야 하고, OR은 조건 중 하나만 통과해도 됩니다."**

> ⚠️ `AND`와 `OR`를 섞을 때는 **괄호**가 필요합니다. `WHERE grade = 1 OR grade = 2 AND class_name = '서버반'`은 `AND`가 먼저 계산되어 생각과 다른 결과가 나옵니다. 섞어 쓸 때는 `WHERE (grade = 1 OR grade = 2) AND class_name = '서버반'`처럼 의도를 괄호로 표시하세요. 자세한 함정은 5편에서 다룹니다.

---

## 9. IN으로 여러 값 조회하기

`OR` 조건이 많아지면 SQL문이 길어집니다.

```sql
SELECT *
FROM students
WHERE grade = 1
OR grade = 2;
```

이럴 때는 `IN`을 사용합니다.

```sql
SELECT * FROM students
WHERE grade IN (1, 2);
```

뜻은 같습니다. "grade 값이 1 또는 2인 데이터를 조회한다."

학과명도 여러 개 지정할 수 있습니다.

```sql
SELECT * FROM students
WHERE class_name IN ('컴퓨터과', '서버반');
```

---

## 10. LIKE로 포함된 글자 찾기

이름에 특정 글자가 들어간 데이터를 찾을 때는 `LIKE`를 사용합니다.

```sql
SELECT * FROM students WHERE name LIKE '%김%';
```

여기서 `%`는 아무 글자나 올 수 있다는 뜻입니다.

| 패턴 | 뜻 |
|---|---|
| `'김%'` | 김으로 시작하는 값 |
| `'%김'` | 김으로 끝나는 값 |
| `'%김%'` | 김이 포함된 값 |

```sql
SELECT * FROM students WHERE name LIKE '김%';
```

결과에는 김부장, 김코딩 같은 이름이 나옵니다.

> ⚠️ `LIKE '%김%'`는 인덱스를 쓰기 어렵습니다. 앞이 `%`로 시작하면 MySQL이 어디서 시작하는지 알 수 없어 전체를 훑습니다. 데이터가 커지면 검색 속도가 급격히 느려집니다. 이 이야기는 21편(INDEX)에서 자세히 다룹니다. `LIKE`의 더 많은 패턴은 5편에서 이어집니다.

---

## 11. 정렬해서 조회하기

데이터를 정렬해서 보고 싶을 때는 `ORDER BY`를 사용합니다.

```sql
SELECT * FROM students ORDER BY grade ASC;
```

`ASC`는 오름차순(1 → 2 → 3, 가 → 나 → 다, A → B → C)입니다. 내림차순은 `DESC`입니다.

```sql
SELECT * FROM students ORDER BY grade DESC;
```

정렬 기준을 여러 개 줄 수도 있습니다.

```sql
SELECT * FROM students
ORDER BY grade ASC, name ASC;
```

> 먼저 학년을 오름차순으로 정렬하고, 같은 학년 안에서는 이름을 오름차순으로 정렬한다.

정렬은 8편에서 `NULL`의 위치, `LIMIT`·`OFFSET`과 함께 더 자세히 다룹니다.

---

## 12. 조회 개수 제한하기

데이터가 많을 때는 일부만 보고 싶을 수 있습니다. 이때 사용하는 것이 `LIMIT`입니다.

```sql
SELECT * FROM students LIMIT 3;
```

정렬과 함께 쓰면 더 유용합니다.

```sql
SELECT *
FROM students
ORDER BY id DESC
LIMIT 3;
```

이렇게 하면 최근에 입력된 데이터 3개를 확인할 수 있습니다.

김부장식으로 말하면 이렇습니다.

> **"서류철 전체를 다 뒤지는 게 아니라, 최근 자료 몇 장만 먼저 꺼내 보는 겁니다."**

---

## 13. 중복 없이 조회하기

학과 목록만 보고 싶다고 해보겠습니다.

```sql
SELECT class_name FROM students;
```

같은 학과가 여러 번 나옵니다(컴퓨터과가 두 번). 중복을 제거하고 싶을 때는 `DISTINCT`를 사용합니다.

```sql
SELECT DISTINCT class_name
FROM students;
```

```text
+----------------+
| class_name     |
+----------------+
| 컴퓨터과       |
| 영혼반         |
| 임베디드반     |
| 서버반         |
| 프로그래밍반   |
| 데이터베이스반 |
+----------------+
```

`DISTINCT`는 같은 값을 한 번만 보여줍니다.

---

## 14. 데이터 개수 세기

테이블에 데이터가 몇 줄 있는지 확인하려면 `COUNT(*)`를 사용합니다.

```sql
SELECT COUNT(*) FROM students;
```

```text
+----------+
| COUNT(*) |
+----------+
|        7 |
+----------+
```

조건과 함께 사용하면 1학년 학생이 몇 명인지 알 수 있습니다.

```sql
SELECT COUNT(*) FROM students
WHERE grade = 1;
```

> 💡 `COUNT(*)`와 `COUNT(컬럼)`은 다릅니다. `COUNT(*)`는 행 수를, `COUNT(grade)`는 **grade가 NULL이 아닌 행 수**를 셉니다. 이 차이는 9편(집계 함수)에서 자세히 다룹니다.

---

## 15. 자주 발생하는 오류

| 오류 | 원인 | 해결 |
|---|---|---|
| 아무 반응 없이 `->`가 계속 나옴 | 세미콜론 누락 | `;` 붙이기 |
| `ERROR 1046: No database selected` | `USE` 안 함 | `USE school;` |
| `ERROR 1146: Table 'school.student' doesn't exist` | 테이블명 오타 | `SHOW TABLES;` |
| `ERROR 1054: Unknown column 'nmae'` | 컬럼명 오타 | `DESC students;` |
| `ERROR 1064` 문법 오류 | `==`, 따옴표 누락 | `=`, `'값'`으로 수정 |

```sql
-- 오류: 문자에 따옴표 없음
SELECT * FROM students WHERE name = 김부장;

-- 정상
SELECT * FROM students WHERE name = '김부장';
```

---

## 16. 오늘 실습 코드 전체 정리

```sql
USE school;

SELECT * FROM students;
SELECT name FROM students;
SELECT name, grade, class_name FROM students;

SELECT name AS 이름, grade AS 학년, class_name AS 학과
FROM students;

SELECT * FROM students WHERE grade = 3;
SELECT * FROM students WHERE class_name = '컴퓨터과';
SELECT * FROM students WHERE grade >= 2;

SELECT * FROM students
WHERE grade = 3 AND class_name = '컴퓨터과';

SELECT * FROM students WHERE grade = 1 OR grade = 2;
SELECT * FROM students WHERE grade IN (1, 2);
SELECT * FROM students WHERE name LIKE '김%';

SELECT * FROM students ORDER BY grade ASC;
SELECT * FROM students ORDER BY grade DESC;
SELECT * FROM students ORDER BY grade ASC, name ASC;

SELECT * FROM students LIMIT 3;
SELECT * FROM students ORDER BY id DESC LIMIT 3;

SELECT DISTINCT class_name FROM students;
SELECT COUNT(*) FROM students;
SELECT COUNT(*) FROM students WHERE grade = 1;
```

---

## 김부장의 정리

오늘은 `students` 테이블에 저장된 데이터를 조회해 보았습니다.

- `SELECT`는 데이터를 조회하는 명령어다.
- `*`는 모든 컬럼, 컬럼명을 쓰면 그 컬럼만 나온다.
- `AS`로 컬럼 이름에 별명을 붙일 수 있다.
- `WHERE`로 조건에 맞는 데이터만 골라낸다.
- `AND`는 모두 만족, `OR`은 하나만 만족해도 된다.
- `IN`은 여러 값 중 하나, `LIKE`는 글자 패턴을 찾는다.
- `ORDER BY`는 정렬, `LIMIT`은 개수 제한, `DISTINCT`는 중복 제거다.
- `COUNT(*)`는 행 수를 센다.

김부장식으로 다시 정리하면 이렇습니다.

> **SELECT는 데이터베이스에게 묻는 질문입니다. "어떤 테이블에서, 어떤 항목을, 어떤 조건으로 보여줄래?"**

---

## 마무리

처음에는 단순히 전체 데이터를 보는 것부터 시작했습니다.

```sql
SELECT * FROM students;
```

그리고 점점 조건을 붙여 보았습니다.

```sql
SELECT * FROM students WHERE grade = 3;
```

정렬도 해보고, 개수도 제한해 보았습니다. SQL에서 `SELECT`는 정말 자주 사용하는 명령어입니다. 데이터를 넣는 것보다 더 많이 쓰게 되는 명령어일 수도 있습니다.

데이터베이스 공부의 재미는 여기서부터 시작됩니다. **원하는 데이터를 정확히 꺼내 보는 것.** 그것이 `SELECT`의 핵심입니다.

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 3편 데이터 입력 INSERT](/database/sql-practice-03-insert-into/) · **4편 · 데이터 조회 SELECT** · [시리즈 전체 보기](/categories/#database) · [5편 조건 검색 더 깊게 →](/database/sql-practice-05-where-conditions/)

**다음 시간 예고** — [SQL 실습 #05] MySQL 조건 검색 더 깊게 보기. `WHERE`, `BETWEEN`, `IS NULL`, `NOT`, `LIKE` 응용을 실습합니다.
