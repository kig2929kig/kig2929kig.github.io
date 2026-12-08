---
layout: single
title: "[SQL 실습 #03] MySQL 데이터 입력하기 | INSERT INTO 기초"
excerpt: "서류철을 만들었으니 이제 서류를 끼워 넣을 차례입니다. INSERT INTO 기본 문법부터 한 줄·여러 줄 입력, AUTO_INCREMENT와 NOT NULL 확인, 컬럼 순서 함정과 자주 나는 오류까지 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 2편 데이터베이스와 테이블](/database/sql-practice-02-database-table/) · **3편 · 데이터 입력 INSERT** · [시리즈 전체 보기](/categories/#database) · [4편 데이터 조회 SELECT →](/database/sql-practice-04-select-basics/)

![INSERT INTO를 설명하는 김부장 표지](/assets/images/sql-practice/03-poster.jpg)

*"테이블이라는 서류철을 만들었으니, 이제 실제 서류를 한 장씩 끼워 넣는 과정입니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 `school` 데이터베이스와 `students` 테이블을 만들었습니다.

```sql
CREATE DATABASE school
DEFAULT CHARACTER SET utf8mb4
DEFAULT COLLATE utf8mb4_unicode_ci;

USE school;

CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

큰 보관함도 만들었고, 학생 정보를 넣을 서류철도 만들었습니다. 그렇다면 다음 순서는 당연히 이것입니다.

> "이제 실제 데이터를 넣어야겠죠?"

오늘은 MySQL에서 데이터를 입력할 때 사용하는 **INSERT INTO** 문을 알아보겠습니다.

---

## 오늘의 목표

1. `INSERT INTO` 기본 문법 이해하기
2. `students` 테이블에 데이터 한 줄 입력하기
3. 여러 줄의 데이터를 한 번에 입력하기
4. 입력한 데이터 확인하기
5. `AUTO_INCREMENT` 동작 확인하기
6. `NOT NULL` 오류 확인하기
7. 한글 데이터 입력 확인하기

> **INSERT INTO는 테이블에 새로운 데이터를 추가하는 SQL 명령어입니다.**

---

## 1. 먼저 MySQL 서버 실행하기

구글 코랩 런타임을 새로 시작했다면 서버가 꺼져 있을 수 있습니다.

```bash
sudo service mysql start
sudo mysql
```

![MySQL 접속과 기본 확인](/assets/images/sql-practice/01-version.png)

*`mysql>` 프롬프트가 보이면 SQL을 입력할 준비가 된 것입니다.*

## 2. 사용할 데이터베이스 선택하기

```sql
USE school;
SHOW TABLES;
DESC students;
```

```text
+------------------+
| Tables_in_school |
+------------------+
| students         |
+------------------+
```

`students`가 보이면 준비 완료입니다. 우리가 사용할 테이블 구조는 다음과 같습니다.

| 컬럼 | 역할 |
|---|---|
| `id` | 학생 번호, 자동 증가 |
| `name` | 이름, **반드시 입력** |
| `grade` | 학년 |
| `class_name` | 반 또는 학과 |
| `created_at` | 데이터 입력 시간, 자동 기록 |

---

## 3. INSERT INTO 기본 문법

```sql
INSERT INTO 테이블명 (컬럼1, 컬럼2, 컬럼3)
VALUES (값1, 값2, 값3);
```

조금 쉽게 바꿔 말하면 이렇습니다.

> 어느 테이블에 넣을지 정하고, 어떤 항목에 넣을지 정하고, 실제 값을 순서대로 입력한다.

`students` 테이블에 학생 한 명을 넣으려면 이렇게 작성합니다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과');
```

여기서 주의할 점이 있습니다. **문자 데이터는 작은따옴표(`' '`)로 감싸야** 합니다.

| 값 | 타입 | 표기 |
|---|---|---|
| `'김부장'` | 문자 | 작은따옴표 |
| `3` | 숫자 | 그대로 |
| `'컴퓨터과'` | 문자 | 작은따옴표 |

> 💡 큰따옴표도 되지만, `ANSI_QUOTES` 설정에 따라 컬럼명으로 해석될 수 있습니다. **작은따옴표로 통일**하세요.

---

## 4. 데이터 한 줄 입력하기

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과');
```

```text
Query OK, 1 row affected (0.01 sec)
```

| 메시지 | 뜻 |
|---|---|
| `Query OK` | SQL 명령이 정상적으로 실행됨 |
| `1 row affected` | 1개의 행이 영향을 받음 |

즉, 학생 데이터 한 줄이 `students` 테이블에 추가되었다는 뜻입니다.

혼이가 옆에서 말합니다.

> "부장님, 학생 한 명이 등록됐어요!"

김부장이 대답합니다.

> "이제 데이터베이스가 조금씩 채워지는 거지."

---

## 5. 입력한 데이터 확인하기

```sql
SELECT * FROM students;
```

```text
+----+--------+-------+------------+---------------------+
| id | name   | grade | class_name | created_at          |
+----+--------+-------+------------+---------------------+
|  1 | 김부장 |     3 | 컴퓨터과   | 2026-08-01 13:30:00 |
+----+--------+-------+------------+---------------------+
```

여기서 눈여겨볼 부분은 `id`와 `created_at`입니다. 우리는 두 값을 직접 입력하지 않았는데도 `id`에는 1이, `created_at`에는 현재 시간이 들어갔습니다. 테이블을 만들 때 이렇게 설정했기 때문입니다.

```sql
id         INT AUTO_INCREMENT PRIMARY KEY
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```

| 설정 | 하는 일 |
|---|---|
| `AUTO_INCREMENT` | 번호를 자동으로 1씩 증가 |
| `DEFAULT CURRENT_TIMESTAMP` | 현재 시간을 자동으로 입력 |

---

## 6. 여러 줄의 데이터 한 번에 입력하기

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('혼이',     1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스',   3, '서버반'),
       ('파이썬',   1, '프로그래밍반');
```

```text
Query OK, 4 rows affected (0.01 sec)
Records: 4  Duplicates: 0  Warnings: 0
```

| 항목 | 뜻 |
|---|---|
| `4 rows affected` | 4개 행이 추가됨 |
| `Duplicates: 0` | 중복 문제 없음 |
| `Warnings: 0` | 경고 없음 |

다시 조회합니다.

```sql
SELECT * FROM students;
```

| id | name | grade | class_name | created_at |
|---:|---|---:|---|---|
| 1 | 김부장 | 3 | 컴퓨터과 | 2026-08-01 13:30:00 |
| 2 | 혼이 | 1 | 영혼반 | 2026-08-01 13:31:00 |
| 3 | 라즈베리 | 2 | 임베디드반 | 2026-08-01 13:31:00 |
| 4 | 리눅스 | 3 | 서버반 | 2026-08-01 13:31:00 |
| 5 | 파이썬 | 1 | 프로그래밍반 | 2026-08-01 13:31:00 |

![INSERT와 SELECT 결과 화면](/assets/images/sql-practice/03-insert-query.png)

*한 행씩 넣은 `INSERT` 두 번과 세 행을 한 번에 넣은 `INSERT` 한 번입니다. 응답이 `1 row affected` → `3 rows affected`로 바뀌는 것만 봐도 "한 문장이 몇 개의 행을 건드렸는지"가 그대로 드러납니다.*

> 💡 여러 행을 한 번에 넣으면 MySQL과의 통신이 한 번만 일어나 훨씬 빠릅니다. 수백 건을 넣을 때는 이 방식이 기본입니다.

---

## 7. AUTO_INCREMENT 확인하기

결과를 보면 `id`가 1, 2, 3, 4, 5로 자동 증가했습니다. 학생 번호, 게시글 번호, 주문 번호처럼 데이터를 구분하기 위한 번호를 자동으로 만들 때 자주 씁니다.

김부장식으로 말하면 이렇습니다.

> **"사람이 번호표를 나눠주는 게 아니라, MySQL이 알아서 번호표를 붙여주는 겁니다."**

> 💡 "AUTO_INCREMENT는 삭제된 빈 번호를 채워 준다"는 오해가 많습니다. 아닙니다. **한 번 발급한 번호는 다시 발급하지 않습니다.** 주문번호·게시글번호가 재사용되면 참조가 꼬이기 때문입니다. 이 이야기는 12편에서 자세히 다룹니다.

---

## 8. 컬럼 순서와 값의 순서

`INSERT`에서 중요한 것은 **컬럼 순서와 값의 순서가 맞아야 한다**는 점입니다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('홍길동', 2, '데이터베이스반');
```

이 경우 값은 순서대로 들어갑니다.

```text
name        ← '홍길동'
grade       ← 2
class_name  ← '데이터베이스반'
```

컬럼 순서를 바꾸면 값의 순서도 그에 맞춰야 합니다. 아래는 정상입니다.

```sql
INSERT INTO students (class_name, name, grade)
VALUES ('데이터베이스반', '홍길동', 2);
```

하지만 이런 식으로 쓰면 문제가 생깁니다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES (2, '홍길동', '데이터베이스반');
```

`name` 자리에 숫자 2가, `grade` 자리에 문자 `'홍길동'`이 들어가려고 하므로 의도와 다르게 저장되거나 오류가 납니다. MySQL은 타입을 보고 억지로 변환하려 들기 때문에, 경고만 남기고 통과하는 경우도 있습니다.

> **"컬럼 순서와 값의 순서가 정확히 맞는가?"** — `INSERT`를 쓸 때마다 이 한 줄을 되새기세요.

---

## 9. 컬럼명을 생략할 수도 있을까?

```sql
INSERT INTO students
VALUES (NULL, '정렬이', 2, 'SQL반', NOW());
```

가능은 합니다. 테이블의 모든 컬럼 순서를 그대로 따라가며 값을 넣는 방식입니다.

| 컬럼 | 값 |
|---|---|
| `id` | `NULL` → AUTO_INCREMENT가 번호를 채움 |
| `name` | `'정렬이'` |
| `grade` | `2` |
| `class_name` | `'SQL반'` |
| `created_at` | `NOW()` (현재 시각) |

하지만 초보자에게는 추천하지 않습니다. 테이블 구조가 바뀌면 바로 깨지는 코드이기 때문입니다.

김부장식으로 말하면 이렇습니다.

> **"서류 양식의 칸 순서를 외워서 쓰기보다, 칸 이름을 적고 채우는 게 안전합니다."**

---

## 10. NOT NULL 오류 확인하기

`name`은 `NOT NULL`로 만들었습니다. 이름 없이 데이터를 넣으면 어떻게 될까요?

```sql
INSERT INTO students (grade, class_name)
VALUES (2, '컴퓨터과');
```

```text
ERROR 1364 (HY000): Field 'name' doesn't have a default value
```

이 오류는 "`name` 컬럼은 반드시 값이 필요한데 입력하지 않았고 기본값도 없어서 저장할 수 없다"는 뜻입니다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('이름필수', 2, '컴퓨터과');
```

이렇게 이름을 넣어야 정상입니다.

> ⚠️ **DEFAULT가 있어도 NOT NULL을 대신하지 못합니다.** `name`은 NOT NULL이고 기본값이 없으므로, 넣지 않으면 `ERROR 1364`가 납니다. "기본값이 있으면 안전하다"는 착각은 금물입니다.

---

## 11. 일부 값만 입력하기

모든 컬럼에 값을 넣지 않아도 됩니다. 이름만 입력해 보겠습니다.

```sql
INSERT INTO students (name)
VALUES ('최소입력');
```

`grade`와 `class_name`은 비어 있는 값, 즉 NULL로 들어갑니다.

```text
+----+----------+-------+------------+---------------------+
| id | name     | grade | class_name | created_at          |
+----+----------+-------+------------+---------------------+
|  6 | 최소입력 |  NULL | NULL       | 2026-08-01 13:35:00 |
+----+----------+-------+------------+---------------------+
```

여기서 **NULL은 0도, 빈 문자열도 아닙니다.**

| 값 | 의미 |
|---|---|
| `0` | 숫자 영 |
| `''` | 길이가 0인 문자열 |
| `NULL` | **값이 없음 / 알 수 없음** |

이 차이는 5편에서 `IS NULL`을 배울 때 결정적으로 중요해집니다. `grade = NULL`로는 절대 찾을 수 없습니다.

---

## 12. 한글 데이터 입력 확인하기

데이터베이스를 `utf8mb4`로 만들었기 때문에 한글도 정상적으로 입력·조회됩니다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('김코딩', 1, '데이터베이스기초반');

SELECT * FROM students WHERE name = '김코딩';
```

한글이 깨지지 않고 잘 나오면 정상입니다. `???`로 보인다면 1편의 문자 집합 설정을 확인하세요.

---

## 13. 입력한 데이터 개수와 컬럼만 조회하기

```sql
SELECT COUNT(*) FROM students;
SELECT name, class_name FROM students;
```

`COUNT(*)`는 테이블 안의 전체 행 개수를 셉니다. "students 테이블에 데이터가 몇 줄 들어 있나요?"라고 묻는 것입니다.

| name | class_name |
|---|---|
| 김부장 | 컴퓨터과 |
| 혼이 | 영혼반 |
| 라즈베리 | 임베디드반 |
| 리눅스 | 서버반 |
| 파이썬 | 프로그래밍반 |

데이터 입력 후에는 **항상 `SELECT`로 결과를 확인하는 습관**을 들이는 것이 좋습니다.

---

## 14. 실습 중 테이블을 초기화하고 싶다면

데이터를 잘못 넣었거나 처음부터 다시 하고 싶을 때는 데이터만 비우면 됩니다.

```sql
TRUNCATE TABLE students;
```

| 명령 | 테이블 구조 | 데이터 | AUTO_INCREMENT |
|---|---|---|---|
| `TRUNCATE TABLE` | 남음 | 모두 삭제 | 보통 1부터 다시 시작 |
| `DROP TABLE` | **삭제됨** | 모두 삭제 | 사라짐 |

`TRUNCATE`는 테이블 자체를 삭제하지 않습니다. 구조까지 지우려면 `DROP TABLE`을 씁니다. 두 명령의 차이는 7편에서 더 자세히 다룹니다.

---

## 15. INSERT에서 자주 나는 오류

| 오류 메시지 | 원인 | 해결 |
|---|---|---|
| `ERROR 1046: No database selected` | `USE`를 안 함 | `USE school;` |
| `ERROR 1146: Table 'school.student' doesn't exist` | 테이블명 오타 | `SHOW TABLES;`로 확인 |
| `ERROR 1364: Field 'name' doesn't have a default value` | NOT NULL 컬럼 누락 | 값을 넣기 |
| `ERROR 1136: Column count doesn't match value count` | 컬럼 수와 값 수 불일치 | 개수 맞추기 |
| `ERROR 1062: Duplicate entry '1' for key 'PRIMARY'` | 기본키 중복 | `id`를 직접 넣지 않기 |
| `ERROR 1406: Data too long for column 'name'` | VARCHAR 길이 초과 | 길이 늘리거나 값 줄이기 |
| `ERROR 1054: Unknown column 'nmae'` | 컬럼명 오타 | `DESC`로 확인 |

문자열에 따옴표를 쓰지 않은 경우도 흔합니다.

```sql
-- 오류
INSERT INTO students (name, grade, class_name)
VALUES (김부장, 3, 컴퓨터과);

-- 정상
INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과');
```

---

## 16. 오늘 실습 코드 전체 정리

```sql
USE school;

SHOW TABLES;
DESC students;

INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과');

SELECT * FROM students;

INSERT INTO students (name, grade, class_name)
VALUES ('혼이', 1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스', 3, '서버반'),
       ('파이썬', 1, '프로그래밍반');

SELECT * FROM students;

INSERT INTO students (name)
VALUES ('최소입력');

INSERT INTO students (name, grade, class_name)
VALUES ('김코딩', 1, '데이터베이스기초반');

SELECT COUNT(*) FROM students;
SELECT name, class_name FROM students;
SELECT * FROM students WHERE name = '김코딩';
```

처음부터 다시 실습하고 싶다면 `TRUNCATE TABLE students;`를 먼저 실행하고 다시 `INSERT`하면 됩니다.

---

## 김부장의 정리

오늘은 `students` 테이블에 데이터를 직접 입력해 보았습니다.

- `INSERT INTO`는 테이블에 데이터를 추가하는 명령어다.
- 문자 데이터는 작은따옴표로 감싼다.
- 컬럼 순서와 값의 순서가 맞아야 한다.
- 여러 줄의 데이터를 한 번에 입력할 수 있다.
- `AUTO_INCREMENT` 컬럼은 직접 넣지 않아도 자동 증가한다.
- `NOT NULL` 컬럼은 반드시 값을 입력해야 한다.
- 입력 후에는 `SELECT`로 확인하는 습관이 필요하다.

김부장식으로 다시 정리하면 이렇습니다.

> **데이터베이스는 보관함, 테이블은 서류철, INSERT INTO는 서류철에 실제 기록을 끼워 넣는 작업입니다.**

---

## 마무리

`INSERT INTO` 문장은 길어 보이지만 구조는 단순합니다.

> 어느 테이블에 넣을지 정하고, 어떤 컬럼에 넣을지 정하고, 그 컬럼에 들어갈 값을 순서대로 적는다.

데이터베이스는 테이블을 만드는 것에서 끝나지 않습니다. 실제 데이터를 넣어야 비로소 의미가 생깁니다. 오늘은 그 첫 번째 입력을 해본 시간입니다.

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 2편 데이터베이스와 테이블](/database/sql-practice-02-database-table/) · **3편 · 데이터 입력 INSERT** · [시리즈 전체 보기](/categories/#database) · [4편 데이터 조회 SELECT →](/database/sql-practice-04-select-basics/)

**다음 시간 예고** — [SQL 실습 #04] MySQL 데이터 조회하기. 전체 조회, 특정 컬럼 조회, 조건 조회, 정렬 조회를 차근차근 실습합니다.
