---
layout: single
title: "[SQL 실습 #06] MySQL 데이터 수정하기 | UPDATE와 SET 기초"
excerpt: "이미 끼워 넣은 서류의 잘못된 칸을 고쳐 쓰는 UPDATE. SET으로 값 지정, WHERE로 대상 고르기, 여러 컬럼 한 번에 고치기, WHERE를 빼먹었을 때 벌어지는 일까지 안전 수칙과 함께 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
redirect_from:
  - "/database/sql-practice-04-update-delete/"
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 5편 조건 검색](/database/sql-practice-05-where-conditions/) · **6편 · 데이터 수정 UPDATE** · [시리즈 전체 보기](/categories/#database) · [7편 데이터 삭제 DELETE →](/database/sql-practice-07-delete-truncate/)

![UPDATE와 SET을 설명하는 김부장 표지](/assets/images/sql-practice/06-poster.jpg)

*"서류철에 이미 끼워 넣은 서류를 꺼내서, 잘못 적힌 내용을 고쳐 쓰는 작업입니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 `WHERE`로 조건에 맞는 데이터를 검색하는 방법을 배웠습니다.

```sql
SELECT * FROM students WHERE grade = 3;
```

`WHERE`는 필요한 데이터만 골라내는 필터였습니다. 그런데 데이터베이스를 사용하다 보면 조회만으로는 부족합니다. **이미 입력된 데이터를 수정해야 할 때**가 있습니다.

- "학생의 학년을 잘못 입력했어요."
- "학과명이 바뀌었어요."
- "비어 있던 정보를 나중에 채워 넣어야 해요."

이럴 때 사용하는 명령어가 바로 **UPDATE**입니다.

---

## 오늘의 목표

1. `UPDATE` 기본 문법 이해하기
2. `SET`으로 수정할 값 지정하기
3. `WHERE`로 수정할 대상 고르기
4. 한 개의 데이터 수정하기
5. 여러 컬럼을 한 번에 수정하기
6. NULL 값을 실제 값으로 수정하기
7. `WHERE` 없이 `UPDATE`를 실행하면 왜 위험한지 확인하기
8. 수정 전 `SELECT`로 먼저 확인하는 습관 들이기

> **UPDATE는 테이블에 이미 저장된 데이터를 수정하는 SQL 명령어입니다.**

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

INSERT INTO students (name) VALUES ('정보없음');

SELECT * FROM students;
```

```text
+----+----------+-------+----------------+---------------------+
| id | name     | grade | class_name     | created_at          |
+----+----------+-------+----------------+---------------------+
|  1 | 김부장   |     3 | 컴퓨터과       | 2026-08-01 20:00:00 |
|  2 | 혼이     |     1 | 영혼반         | 2026-08-01 20:00:00 |
|  3 | 라즈베리 |     2 | 임베디드반     | 2026-08-01 20:00:00 |
|  4 | 리눅스   |     3 | 서버반         | 2026-08-01 20:00:00 |
|  5 | 파이썬   |     1 | 프로그래밍반   | 2026-08-01 20:00:00 |
|  6 | 김코딩   |     1 | 컴퓨터과       | 2026-08-01 20:00:00 |
|  7 | 데이터왕 |     2 | 데이터베이스반 | 2026-08-01 20:00:00 |
|  8 | 정보없음 |  NULL | NULL           | 2026-08-01 20:00:00 |
+----+----------+-------+----------------+---------------------+
8 rows in set (0.00 sec)
```

이제 데이터를 수정해 보겠습니다.

---

## 3. UPDATE 기본 문법

```sql
UPDATE 테이블명
SET 컬럼명 = 새값
WHERE 조건;
```

조금 쉽게 풀면 이렇습니다.

> 어느 테이블을 수정할지 정하고, 어떤 컬럼을 어떤 값으로 바꿀지 정하고, 어떤 행을 수정할지 조건으로 고른다.

`students` 테이블에서 김코딩 학생의 학년을 2학년으로 바꾸려면 이렇게 씁니다.

```sql
UPDATE students
SET grade = 2
WHERE name = '김코딩';
```

여기서 중요한 부분은 `WHERE`입니다. `WHERE name = '김코딩'` 조건이 있기 때문에 **이름이 김코딩인 학생만** 수정됩니다.

---

## 4. 수정 전에는 SELECT로 먼저 확인하기

`UPDATE`를 실행하기 전에 먼저 수정할 대상을 확인하는 습관이 중요합니다.

```sql
SELECT * FROM students
WHERE name = '김코딩';
```

```text
+----+--------+-------+------------+---------------------+
| id | name   | grade | class_name | created_at          |
+----+--------+-------+------------+---------------------+
|  6 | 김코딩 |     1 | 컴퓨터과   | 2026-08-01 20:00:00 |
+----+--------+-------+------------+---------------------+
```

결과를 보고 정말 수정할 대상이 맞는지 확인한 다음 수정합니다.

```sql
UPDATE students
SET grade = 2
WHERE name = '김코딩';
```

```text
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0
```

| 항목 | 뜻 |
|---|---|
| `Rows matched: 1` | 조건에 맞는 행이 1개 있었다 |
| `Changed: 1` | 실제로 변경된 행이 1개 있었다 |
| `Warnings: 0` | 경고 없음 |

다시 확인합니다.

```sql
SELECT * FROM students
WHERE name = '김코딩';
```

`grade`가 2로 바뀌었다면 성공입니다.

김부장식으로 말하면 이렇습니다.

> **"고치기 전에 먼저 서류를 확인하고, 고친 뒤에 다시 확인해야 마음이 편합니다."**

---

## 5. 한 개의 컬럼 수정하기

혼이의 학과명을 바꿔 보겠습니다.

```sql
SELECT * FROM students WHERE name = '혼이';

UPDATE students
SET class_name = '데이터베이스반'
WHERE name = '혼이';

SELECT * FROM students WHERE name = '혼이';
```

```text
+----+------+-------+----------------+---------------------+
| id | name | grade | class_name     | created_at          |
+----+------+-------+----------------+---------------------+
|  2 | 혼이 |     1 | 데이터베이스반 | 2026-08-01 20:00:00 |
+----+------+-------+----------------+---------------------+
```

이렇게 하나의 컬럼 값만 수정할 수 있습니다.

---

## 6. 여러 컬럼을 한 번에 수정하기

`정보없음` 학생의 비어 있는 정보를 채워 보겠습니다.

```sql
SELECT * FROM students WHERE name = '정보없음';

UPDATE students
SET grade = 2, class_name = '컴퓨터과'
WHERE name = '정보없음';

SELECT * FROM students WHERE name = '정보없음';
```

여러 컬럼을 수정할 때는 `SET` 뒤에 쉼표로 구분합니다.

```sql
SET grade = 2, class_name = '컴퓨터과'
```

비어 있던 값이 채워졌습니다.

> ⚠️ `SET` 뒤에 쉼표를 빠뜨리면 `ERROR 1064` 문법 오류가 납니다. 컬럼이 셋 이상이면 줄을 바꿔 적는 편이 읽기 좋습니다.

---

## 7. WHERE 조건에 id 사용하기

지금까지는 이름으로 데이터를 찾았습니다.

```sql
WHERE name = '김코딩'
```

하지만 실제로는 **이름이 중복될 수 있습니다.** 같은 이름의 학생이 두 명 있을 수도 있습니다. 그래서 데이터를 정확히 수정할 때는 `id`처럼 고유한 값을 사용하는 것이 더 안전합니다.

```sql
SELECT * FROM students WHERE id = 4;

UPDATE students
SET class_name = '리눅스서버반'
WHERE id = 4;

SELECT * FROM students WHERE id = 4;
```

이렇게 하면 `id`가 4인 행만 정확히 수정됩니다.

김부장식으로 말하면 이렇습니다.

> **"이름표만 보고 찾으면 동명이인이 있을 수 있습니다. 학생 번호로 찾는 게 더 정확합니다."**

---

## 8. 조건에 맞는 여러 행 수정하기

`UPDATE`는 한 행만 수정하는 것이 아닙니다. 조건에 맞는 여러 행을 한 번에 수정할 수도 있습니다.

```sql
SELECT * FROM students WHERE class_name = '컴퓨터과';

UPDATE students
SET class_name = '컴퓨터공학과'
WHERE class_name = '컴퓨터과';

SELECT * FROM students
WHERE class_name = '컴퓨터공학과';
```

```text
Query OK, 3 rows affected (0.01 sec)
Rows matched: 3  Changed: 3  Warnings: 0
```

조건에 맞는 행이 3개였고, 실제로 3개가 수정되었다는 뜻입니다.

---

## 9. WHERE 없이 UPDATE를 실행하면?

가장 중요한 주의사항입니다. 아래 SQL을 보세요.

```sql
UPDATE students SET grade = 1;
```

이 명령은 **매우 위험합니다.** 조건이 없기 때문에 `students` 테이블의 **모든 행**에 적용됩니다. 즉, 모든 학생의 학년이 1학년으로 바뀝니다.

```text
WHERE 없음 → 수정 대상을 제한하지 않음 → 테이블 전체가 수정됨
```

실습에서도 이해를 위해 설명만 하고, 실제로 실행하지 않는 것이 좋습니다.

김부장식으로 말하면 이렇습니다.

> **"수정할 서류를 지정하지 않고 고치라고 하면, 서류철 안의 모든 서류가 한꺼번에 고쳐질 수 있습니다."**

> ⚠️ 자동 커밋(autocommit)이 켜진 상태에서 `COMMIT`까지 끝난 변경은 `ROLLBACK`으로 되돌릴 수 없습니다. 되돌리려면 백업에서 복원해야 합니다(22·23편). MySQL CLI는 기본이 자동 커밋이라, `UPDATE` 한 줄이 곧바로 확정됩니다.

---

## 10. 안전한 UPDATE 습관

`UPDATE`를 사용할 때는 아래 흐름을 습관처럼 쓰면 좋습니다.

```sql
-- 1. 수정할 대상 확인
SELECT * FROM students WHERE id = 6;

-- 2. 같은 조건으로 수정
UPDATE students
SET grade = 3
WHERE id = 6;

-- 3. 다시 확인
SELECT * FROM students WHERE id = 6;
```

> **SELECT → UPDATE → SELECT**

김부장식으로 말하면 이렇습니다.

> **"고칠 대상 확인하고, 조심스럽게 고치고, 제대로 고쳐졌는지 다시 확인합니다."**

MySQL Workbench나 DBeaver 같은 도구는 `UPDATE`에 `WHERE`가 없으면 경고를 띄웁니다. CLI에서는 그 경고가 없으니 더 조심해야 합니다.

---

## 11. NULL 값을 수정하기

`grade`나 `class_name`이 비어 있는 행을 찾으려면 `IS NULL`을 씁니다.

```sql
SELECT * FROM students
WHERE grade IS NULL OR class_name IS NULL;

INSERT INTO students (name) VALUES ('미정학생');

SELECT * FROM students WHERE name = '미정학생';

UPDATE students
SET grade = 1, class_name = '미정반'
WHERE name = '미정학생';

SELECT * FROM students WHERE name = '미정학생';
```

이렇게 비어 있던 NULL 값을 실제 값으로 채울 수 있습니다.

> ⚠️ `UPDATE students SET grade = 1 WHERE grade IS NULL;`은 **grade가 비어 있는 모든 행**을 수정합니다. 수정 대상이 여러 개일 수 있으므로 먼저 `SELECT`로 확인하세요.

---

## 12. 기존 값을 활용해서 수정하기

`UPDATE`에서는 기존 값을 활용해 수정할 수도 있습니다. 모든 학생의 학년을 1씩 올리는 명령은 이렇습니다.

```sql
UPDATE students
SET grade = grade + 1;
```

하지만 이 명령은 모든 학생에게 적용되므로 매우 조심해야 합니다. 실습에서는 조건을 붙여 봅니다.

```sql
SELECT * FROM students WHERE id = 1;

UPDATE students
SET grade = grade + 1
WHERE id = 1;

SELECT * FROM students WHERE id = 1;
```

`grade = grade + 1`은 기존 grade 값에서 1을 더한 값으로 수정한다는 뜻입니다.

> ⚠️ **grade가 NULL이면 `NULL + 1`도 NULL입니다.** 계산식이 NULL을 만나면 결과도 NULL이 되므로, 비어 있는 값이 있는지 먼저 확인하세요.

---

## 13. 문자열 값 바꾸기

```sql
SELECT * FROM students
WHERE class_name = '컴퓨터공학과';

UPDATE students
SET class_name = '컴퓨터과'
WHERE class_name = '컴퓨터공학과';

SELECT * FROM students
WHERE class_name = '컴퓨터과';
```

특정 문자열 값을 다른 문자열로 변경할 수 있습니다.

> 💡 문자열 일부만 바꾸고 싶다면 `REPLACE()` 함수를 씁니다. 예: `SET class_name = REPLACE(class_name, '공학', '')`. 실습 범위를 넘으니 "이런 방법도 있다" 정도만 기억해 두세요.

---

## 14. 자주 발생하는 실수

| 실수 | 잘못된 예 | 올바른 예 |
|---|---|---|
| `WHERE` 누락 | `UPDATE students SET grade = 1;` | `... WHERE id = 6;` |
| 문자열 따옴표 누락 | `SET class_name = 컴퓨터과` | `SET class_name = '컴퓨터과'` |
| `==` 사용 | `WHERE grade == 3` | `WHERE grade = 3` |
| NULL을 `=`로 비교 | `WHERE grade = NULL` | `WHERE grade IS NULL` |
| 컬럼명 오타 | `SET gradee = 3` | `DESC students;`로 확인 |

---

## 15. 오늘 실습 코드 전체 정리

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
       ('데이터왕', 2, '데이터베이스반');

INSERT INTO students (name) VALUES ('정보없음');

SELECT * FROM students;

SELECT * FROM students WHERE name = '김코딩';
UPDATE students SET grade = 2 WHERE name = '김코딩';
SELECT * FROM students WHERE name = '김코딩';

UPDATE students SET class_name = '데이터베이스반' WHERE name = '혼이';
SELECT * FROM students WHERE name = '혼이';

UPDATE students SET grade = 2, class_name = '컴퓨터과' WHERE name = '정보없음';
SELECT * FROM students WHERE name = '정보없음';

SELECT id, name, grade, class_name FROM students;
UPDATE students SET class_name = '리눅스서버반' WHERE id = 4;
SELECT * FROM students WHERE id = 4;

SELECT * FROM students WHERE class_name = '컴퓨터과';
UPDATE students SET class_name = '컴퓨터공학과' WHERE class_name = '컴퓨터과';
SELECT * FROM students WHERE class_name = '컴퓨터공학과';

INSERT INTO students (name) VALUES ('미정학생');
UPDATE students SET grade = 1, class_name = '미정반' WHERE name = '미정학생';
SELECT * FROM students WHERE name = '미정학생';

SELECT * FROM students WHERE id = 1;
UPDATE students SET grade = grade + 1 WHERE id = 1;
SELECT * FROM students WHERE id = 1;
```

---

## 김부장의 정리

- `UPDATE`는 기존 데이터를 수정하는 명령어다.
- `SET`은 어떤 컬럼을 어떤 값으로 바꿀지 지정한다.
- `WHERE`는 수정할 대상을 고르는 조건이다.
- `WHERE` 없이 실행하면 **전체 행**이 수정될 수 있다.
- 수정 전에는 `SELECT`로 먼저 확인하고, 수정 후에도 다시 확인한다.
- 여러 컬럼을 한 번에, NULL 값도 실제 값으로 바꿀 수 있다.
- `grade = grade + 1`처럼 기존 값을 활용할 수 있다.

김부장식으로 다시 정리하면 이렇습니다.

> **UPDATE는 이미 작성된 서류를 고치는 명령입니다. SET은 고칠 내용, WHERE는 고칠 서류를 고르는 조건입니다.**

---

## 마무리

오늘은 `students` 테이블의 데이터를 수정해 보았습니다. 한 명의 학년을 바꾸고, 여러 컬럼을 한 번에 고치고, 가장 중요한 주의사항도 확인했습니다.

```sql
UPDATE students SET grade = 1;   -- 실행하지 마세요. 전체가 바뀝니다.
```

그래서 오늘의 가장 중요한 습관은 이것입니다.

> **UPDATE 전에는 SELECT로 먼저 확인하기.**

데이터베이스는 편리하지만, 한 번 잘못 수정하면 되돌리기 어려울 수 있습니다. 그러니 김부장처럼 조금 피곤하더라도, 수정 전 확인은 꼭 하고 넘어가야겠습니다. 😊

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 5편 조건 검색](/database/sql-practice-05-where-conditions/) · **6편 · 데이터 수정 UPDATE** · [시리즈 전체 보기](/categories/#database) · [7편 데이터 삭제 DELETE →](/database/sql-practice-07-delete-truncate/)

**다음 시간 예고** — [SQL 실습 #07] MySQL 데이터 삭제하기. 특정 행만 지우는 `DELETE`, 테이블 전체를 비우는 `TRUNCATE`, 실수로 전체를 지우지 않기 위한 주의사항까지 살펴봅니다.
