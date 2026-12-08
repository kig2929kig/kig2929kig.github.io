---
layout: single
title: "[SQL 실습 #12] MySQL 기본키와 AUTO_INCREMENT 다시 이해하기"
excerpt: "2편에서 그냥 따라 입력했던 id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50) NOT NULL. 이제 이 한 줄이 왜 중요한지, 중복·NULL 오류와 번호가 비어 보이는 이유까지 실습으로 확인합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
redirect_from:
  - "/database/sql-practice-07-primary-key-constraints-alter/"
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 11편 HAVING](/database/sql-practice-11-having/) · **12편 · 기본키와 AUTO_INCREMENT** · [시리즈 전체 보기](/categories/#database) · [13편 제약조건 →](/database/sql-practice-13-constraints/)

![기본키와 AUTO_INCREMENT를 설명하는 김부장 표지](/assets/images/sql-practice/12-poster.jpg)

*"PRIMARY KEY는 학생마다 하나씩 붙는 고유 번호표이고, AUTO_INCREMENT는 MySQL이 번호표를 자동으로 나눠주는 기능입니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 `HAVING`으로 `GROUP BY` 결과에 조건을 거는 방법을 배웠습니다.

```sql
SELECT class_name, AVG(score)
FROM students
GROUP BY class_name
HAVING AVG(score) >= 85;
```

지금까지 우리는 데이터를 만들고, 입력하고, 조회하고, 수정하고, 삭제하고, 집계까지 해보았습니다. 그런데 사실 우리는 **2편에서 이미 아주 중요한 문장을 한 번 사용했습니다.**

```sql
id         INT AUTO_INCREMENT PRIMARY KEY,
name       VARCHAR(50) NOT NULL
```

처음에는 그냥 따라 입력했을 수 있습니다. 하지만 이제 SQL을 어느 정도 실습해 봤으니, 이 문장이 왜 중요한지 다시 볼 때가 되었습니다.

---

## 오늘의 목표

1. `PRIMARY KEY`가 무엇인지 이해하기
2. `AUTO_INCREMENT`가 왜 필요한지 알아보기
3. `NOT NULL`의 의미 다시 확인하기
4. id 컬럼이 자동으로 증가하는지 확인하기
5. 기본키에 중복 값을 넣으면 어떻게 되는지 확인하기
6. 기본키에 NULL을 넣으면 어떻게 되는지 확인하기
7. 기본키를 사용할 때 주의할 점 정리하기

> **PRIMARY KEY는 테이블에서 각 행을 구분하는 고유한 값입니다.**

---

## 1. 왜 기본키가 필요할까?

학생 이름만으로 학생을 구분할 수 있을까요? 처음에는 가능해 보입니다.

```text
김부장
혼이
라즈베리
리눅스
```

그런데 같은 이름의 학생이 두 명 있다면 어떻게 될까요?

```text
김코딩
김코딩
```

이름만 보고는 두 학생을 정확히 구분하기 어렵습니다. 그래서 데이터베이스에서는 각 행을 정확히 구분할 수 있는 값이 필요합니다. 그 역할을 하는 것이 바로 **기본키, PRIMARY KEY**입니다.

| 예 | 기본키 역할을 하는 값 |
|---|---|
| 학생 명단 | 학생 번호 |
| 게시판 | 글 번호 |
| 상품 목록 | 상품 번호 |
| 주문 내역 | 주문 번호 |

---

## 2. PRIMARY KEY란?

```sql
CREATE TABLE students (
  id INT PRIMARY KEY,
  name VARCHAR(50),
  grade INT
);
```

이렇게 만들면 `id`는 각 학생을 구분하는 고유 번호가 됩니다. 기본키에는 중요한 특징이 있습니다.

1. 중복될 수 없다.
2. NULL이 될 수 없다.
3. 한 행을 대표해서 구분하는 값이다.

이름은 같을 수 있습니다. 학년도, 학과도 같을 수 있습니다. 하지만 기본키는 같으면 안 됩니다.

---

## 3. 실습 테이블 만들기

```sql
USE school;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

DESC students;
```

![DESC students 결과](/assets/images/sql-practice/12-create-desc.png)

*`id` 행의 `Key`가 `PRI`, `Extra`가 `auto_increment`로 표시됩니다.*

여기서 `id` 행을 보면 중요한 표시가 있습니다.

| 표시 | 뜻 |
|---|---|
| `Key = PRI` | PRIMARY KEY |
| `Extra = auto_increment` | 값이 자동으로 증가 |

---

## 4. AUTO_INCREMENT란?

`AUTO_INCREMENT`는 숫자를 자동으로 증가시켜 주는 기능입니다. 우리가 직접 `id` 값을 입력하지 않아도 MySQL이 알아서 1, 2, 3, 4처럼 번호를 붙여 줍니다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과');

SELECT id, name, grade, class_name FROM students;
```

```text
+----+--------+-------+------------+
| id | name   | grade | class_name |
+----+--------+-------+------------+
|  1 | 김부장 |     3 | 컴퓨터과   |
+----+--------+-------+------------+
```

몇 명을 더 입력합니다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('혼이', 1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스', 3, '서버반');

SELECT id, name, grade, class_name FROM students;
```

![AUTO_INCREMENT로 자동 부여된 id](/assets/images/sql-practice/12-students.png)

*id를 넣지 않았는데 1, 2, 3, 4로 자동 증가했습니다.*

김부장식으로 말하면 이렇습니다.

> **"학생이 들어올 때마다 MySQL이 번호표를 하나씩 나눠주는 겁니다."**

---

## 5. id를 직접 입력할 수도 있을까?

`AUTO_INCREMENT`가 있어도 `id` 값을 직접 입력할 수는 있습니다.

```sql
INSERT INTO students (id, name, grade, class_name)
VALUES (10, '직접입력', 2, 'SQL반');

INSERT INTO students (name, grade, class_name)
VALUES ('다음학생', 1, '컴퓨터과');

SELECT id, name, grade, class_name FROM students;
```

직접 10번을 사용했기 때문에 다음 자동 번호가 11번으로 이어질 수 있습니다. 그래서 특별한 이유가 없다면 `AUTO_INCREMENT` 컬럼은 직접 입력하지 않는 것이 좋습니다.

![직접 입력한 id 뒤로 이어지는 자동 번호](/assets/images/sql-practice/12-auto-ids.png)

*10번을 직접 넣으면 다음 자동 번호는 11이 됩니다. 번호가 비어 보여도 MySQL은 기억하고 있습니다.*

---

## 6. PRIMARY KEY는 중복될 수 없다

이미 `id`가 1인 데이터가 있는데 다시 1로 넣으면 어떻게 될까요?

```sql
INSERT INTO students (id, name, grade, class_name)
VALUES (1, '중복학생', 1, '중복반');
```

```text
ERROR 1062 (23000): Duplicate entry '1' for key 'students.PRIMARY'
```

> 이미 id가 1인 데이터가 있는데 또 id 1을 넣으려고 해서 중복 오류가 발생했다.

김부장식으로 말하면 이렇습니다.

> **"한 교실에 같은 번호표를 가진 학생이 두 명 있으면 안 됩니다."**

---

## 7. PRIMARY KEY는 NULL이 될 수 없다

기본키는 NULL도 될 수 없습니다. 다만 `id`가 `AUTO_INCREMENT`인 경우에는 NULL을 넣으면 MySQL이 자동 번호를 넣어 줍니다.

```sql
INSERT INTO students (id, name, grade, class_name)
VALUES (NULL, '널학생', 2, '테스트반');
```

이 명령은 오류가 아니라 새 번호가 들어갈 수 있습니다. 기본키에 정말 NULL을 넣을 수 있는지 확인하려면 `AUTO_INCREMENT`가 없는 테이블을 만들어 보면 됩니다.

```sql
DROP TABLE IF EXISTS test_pk;

CREATE TABLE test_pk (
  id INT PRIMARY KEY,
  name VARCHAR(50)
);

INSERT INTO test_pk (id, name) VALUES (NULL, '테스트');
```

```text
ERROR 1048 (23000): Column 'id' cannot be null
```

| 규칙 | `PRIMARY KEY` |
|---|---|
| 중복 | 불가 |
| NULL | 불가 |

---

## 8. NOT NULL이란?

```sql
name VARCHAR(50) NOT NULL
```

`NOT NULL`은 이 컬럼에 **반드시 값이 들어가야 한다**는 뜻입니다. 이름 없이 데이터를 넣어 보겠습니다.

```sql
INSERT INTO students (grade, class_name)
VALUES (2, '컴퓨터과');
```

```text
ERROR 1364 (HY000): Field 'name' doesn't have a default value
```

> name 컬럼은 반드시 값이 필요한데, 값을 입력하지 않았고 기본값도 없어서 저장할 수 없다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('이름필수', 2, '컴퓨터과');
```

김부장식으로 말하면 이렇습니다.

> **"번호표도 중요하지만, 이름칸도 비워두면 안 되는 서류입니다."**

---

## 9. PRIMARY KEY와 NOT NULL의 관계

기본키는 자동으로 `NOT NULL` 성격을 가집니다. 각 행을 구분해야 하는데 값이 비어 있으면 구분할 수 없기 때문입니다.

```sql
id INT AUTO_INCREMENT PRIMARY KEY
```

이 문장은 이렇게 이해할 수 있습니다.

| 요소 | 의미 |
|---|---|
| `id` | 정수형 번호 컬럼 |
| `AUTO_INCREMENT` | 값을 직접 넣지 않아도 자동 증가 |
| `PRIMARY KEY` | 각 행을 구분하는 고유한 값, 중복 불가, NULL 불가 |

즉, `id`는 학생 한 명 한 명을 구분하는 대표 번호입니다.

---

## 10. id와 name 중 무엇을 기준으로 수정해야 할까?

`UPDATE`와 `DELETE`를 실습할 때 이름으로 데이터를 찾은 적이 있습니다.

```sql
UPDATE students SET grade = 2 WHERE name = '김부장';
DELETE FROM students WHERE name = '김부장';
```

하지만 이름은 중복될 수 있습니다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 1, '동명이인반');

SELECT id, name, grade, class_name
FROM students WHERE name = '김부장';
```

![동명이인 두 명이 조회된 화면](/assets/images/sql-practice/12-duplicate-name.png)

*이름이 같은 행이 두 개입니다. 이 상태에서 `UPDATE ... WHERE name = '김부장'`을 실행하면 두 행이 모두 수정됩니다.*

정확히 한 명만 수정하려면 `id`를 사용하는 것이 안전합니다.

```sql
UPDATE students SET grade = 2 WHERE id = 1;
DELETE FROM students WHERE id = 13;
```

김부장식으로 말하면 이렇습니다.

> **"이름표만 보고 찾으면 동명이인이 걸릴 수 있습니다. 번호표로 찾는 것이 가장 안전합니다."**

---

## 11. AUTO_INCREMENT 번호는 삭제해도 다시 채워질까?

```sql
SELECT id, name, grade, class_name FROM students;

DELETE FROM students WHERE id = 3;

INSERT INTO students (name, grade, class_name)
VALUES ('새학생', 1, '새로운반');

SELECT id, name, grade, class_name FROM students;
```

삭제된 id 3번이 다시 사용되는 것이 아니라, 기존 번호 뒤에 이어서 새 번호가 붙을 가능성이 높습니다.

![삭제 후에도 이어지는 id](/assets/images/sql-practice/12-id-gap.png)

*3번이 비어 있어도 새 학생은 13번 같은 다음 번호를 받습니다.*

```text
AUTO_INCREMENT
→ 삭제된 번호를 자동으로 다시 채우는 기능이 아니다.
→ 다음 번호를 계속 증가시키는 기능이다.
```

김부장식으로 말하면 이렇습니다.

> **"3번 번호표를 가진 학생이 나갔다고 해서, 다음 학생이 꼭 3번 번호표를 받는 것은 아닙니다."**

---

## 12. TRUNCATE를 하면 번호가 다시 시작될까?

```sql
TRUNCATE TABLE students;

INSERT INTO students (name, grade, class_name)
VALUES ('다시시작', 1, 'SQL반');

SELECT id, name, grade, class_name FROM students;
```

```text
+----+----------+-------+------------+
| id | name     | grade | class_name |
+----+----------+-------+------------+
|  1 | 다시시작 |     1 | SQL반      |
+----+----------+-------+------------+
```

`DELETE`와 `TRUNCATE`는 자동 번호 처리에서도 차이가 납니다.

| 명령 | 데이터 | AUTO_INCREMENT |
|---|---|---|
| `DELETE` | 일부 삭제 가능 | 보통 계속 이어짐 |
| `TRUNCATE` | 전체 비우기 | 다시 시작되는 경우가 많음 |

---

## 13. 기본키는 바꿔도 될까?

기본키 값은 수정할 수 있습니다.

```sql
UPDATE students SET id = 100 WHERE id = 1;
```

하지만 일반적으로 기본키는 함부로 바꾸지 않는 것이 좋습니다. 기본키는 다른 테이블에서 참조할 수도 있기 때문입니다. 나중에 `scores`, `orders`, `comments` 같은 테이블이 생기고, 그 테이블들이 `students.id`를 기준으로 연결될 수 있습니다. 중간에 `id` 값을 바꿔 버리면 연결 관계가 깨집니다.

김부장식으로 말하면 이렇습니다.

> **"번호표를 계속 바꾸면 출석부, 성적표, 상담 기록이 모두 헷갈립니다."**

---

## 14. PRIMARY KEY는 하나만 있어야 할까?

일반적으로 한 테이블에는 기본키가 하나 있습니다. 다만 실제 데이터베이스에서는 두 개 이상의 컬럼을 묶어서 기본키로 사용하는 경우도 있습니다. 예를 들어 학생 번호와 과목 코드를 함께 묶는 방식입니다.

```text
student_id + subject_code
```

이런 것을 **복합 기본키**라고 합니다. 초보 단계에서는 먼저 이렇게 이해하면 충분합니다.

- 대부분의 입문 실습에서는 `id` 컬럼 하나를 기본키로 사용한다.
- `id INT AUTO_INCREMENT PRIMARY KEY` 형태를 자주 사용한다.
- 복합 기본키는 테이블 관계를 다룰 때 다시 살펴본다.

---

## 15. 실무에서는 왜 id를 많이 사용할까?

1. 중복되지 않는다.
2. 자동으로 증가시킬 수 있다.
3. 검색과 연결 기준으로 사용하기 쉽다.
4. 이름이나 제목처럼 바뀔 가능성이 적다.

학생 이름은 바뀔 수 있고, 학과명도, 게시글 제목도 수정될 수 있습니다. 하지만 `id`는 보통 한 번 정해지면 바꾸지 않습니다. 그래서 데이터를 안정적으로 구분하는 기준으로 사용하기 좋습니다.

---

## 16. 자주 발생하는 실수

| 실수 | 설명 | 해결 |
|---|---|---|
| 기본키 값을 직접 입력 | 중복 오류 위험 | `id`는 생략 |
| 이름을 고유값이라 생각 | 동명이인 가능 | `WHERE id = ...` |
| AUTO_INCREMENT가 빈 번호를 채운다고 생각 | 삭제해도 번호는 이어짐 | 정상 동작임을 이해 |
| PRIMARY KEY와 NOT NULL을 따로만 이해 | 기본키는 이미 NULL 불가 | 고유성 + 필수성 |

---

## 17. 오늘 실습 코드 전체 정리

> ⚠️ 아래 코드 중 일부는 **일부러 오류를 확인하는 코드**입니다. 오류 메시지를 보며 기본키와 NOT NULL의 의미를 익히세요.

```sql
USE school;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  grade INT,
  class_name VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

DESC students;

INSERT INTO students (name, grade, class_name) VALUES ('김부장', 3, '컴퓨터과');
SELECT id, name, grade, class_name FROM students;

INSERT INTO students (name, grade, class_name)
VALUES ('혼이', 1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스', 3, '서버반');

INSERT INTO students (id, name, grade, class_name) VALUES (10, '직접입력', 2, 'SQL반');
INSERT INTO students (name, grade, class_name) VALUES ('다음학생', 1, '컴퓨터과');
SELECT id, name, grade, class_name FROM students;

-- 중복 기본키 오류 확인
INSERT INTO students (id, name, grade, class_name) VALUES (1, '중복학생', 1, '중복반');

-- AUTO_INCREMENT id에 NULL을 넣으면 자동 번호
INSERT INTO students (id, name, grade, class_name) VALUES (NULL, '널학생', 2, '테스트반');

DROP TABLE IF EXISTS test_pk;
CREATE TABLE test_pk (id INT PRIMARY KEY, name VARCHAR(50));

-- 기본키 NULL 오류 확인
INSERT INTO test_pk (id, name) VALUES (NULL, '테스트');

-- NOT NULL 오류 확인
INSERT INTO students (grade, class_name) VALUES (2, '컴퓨터과');

-- 동명이인 확인
INSERT INTO students (name, grade, class_name) VALUES ('김부장', 1, '동명이인반');
SELECT id, name, grade, class_name FROM students WHERE name = '김부장';

UPDATE students SET grade = 2 WHERE id = 1;
DELETE FROM students WHERE id = 13;
SELECT id, name, grade, class_name FROM students;

-- DELETE 후 AUTO_INCREMENT
DELETE FROM students WHERE id = 3;
INSERT INTO students (name, grade, class_name) VALUES ('새학생', 1, '새로운반');
SELECT id, name, grade, class_name FROM students;

-- TRUNCATE 후 AUTO_INCREMENT
TRUNCATE TABLE students;
INSERT INTO students (name, grade, class_name) VALUES ('다시시작', 1, 'SQL반');
SELECT id, name, grade, class_name FROM students;
```

---

## 김부장의 정리

- `PRIMARY KEY`는 각 행을 구분하는 고유한 값이다.
- `PRIMARY KEY`는 중복될 수 없고, NULL이 될 수 없다.
- `AUTO_INCREMENT`는 숫자를 자동으로 증가시킨다.
- `id INT AUTO_INCREMENT PRIMARY KEY`는 자주 쓰는 기본키 구조다.
- `NOT NULL`은 반드시 값을 입력해야 한다는 뜻이다.
- 이름은 중복될 수 있으므로 정확한 수정·삭제에는 `id`를 쓴다.
- `DELETE`를 해도 AUTO_INCREMENT 번호가 빈 번호를 채우지는 않는다.
- `TRUNCATE`를 하면 번호가 다시 시작되는 경우가 많다.
- 기본키는 되도록 수정하지 않는다.

김부장식으로 다시 정리하면 이렇습니다.

> **PRIMARY KEY는 고유 번호표, AUTO_INCREMENT는 자동 번호 발급기, NOT NULL은 빈칸 금지 표시입니다.**

---

## 마무리

오늘은 그동안 무심코 사용했던 테이블 생성 문장을 다시 살펴봤습니다.

```sql
id INT AUTO_INCREMENT PRIMARY KEY,
name VARCHAR(50) NOT NULL
```

처음에는 단순히 따라 입력했던 코드였지만, 이제는 조금 다르게 보입니다. `id`는 학생을 구분하는 고유 번호이고, `AUTO_INCREMENT`는 번호를 자동으로 붙여 주며, `PRIMARY KEY`는 그 번호가 중복되거나 비어 있지 않도록 해줍니다. 또 `name VARCHAR(50) NOT NULL`은 이름이 반드시 입력되어야 한다는 뜻입니다.

SQL을 공부하다 보면 처음에는 문법을 따라 치게 됩니다. 하지만 시간이 지나 다시 보면, 처음에 지나쳤던 코드 한 줄 안에 중요한 개념이 들어 있었다는 것을 알게 됩니다.

김부장도 오늘은 예전에 썼던 코드를 다시 보며 조용히 말합니다.

> "아… 그냥 번호가 아니었구나. 이게 데이터를 구분하는 기준이었구나."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 11편 HAVING](/database/sql-practice-11-having/) · **12편 · 기본키와 AUTO_INCREMENT** · [시리즈 전체 보기](/categories/#database) · [13편 제약조건 →](/database/sql-practice-13-constraints/)

**다음 시간 예고** — [SQL 실습 #13] MySQL 제약조건 기초. 중복을 막는 `UNIQUE`, 기본값을 넣는 `DEFAULT`, 입력 범위를 정하는 `CHECK`를 실습합니다.
