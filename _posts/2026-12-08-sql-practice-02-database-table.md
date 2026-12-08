---
layout: single
title: "[SQL 실습 #02] 데이터베이스와 테이블 설계하기: CREATE DATABASE·CREATE TABLE·INSERT"
excerpt: "데이터베이스와 테이블이 무엇인지, 컬럼마다 데이터 타입을 어떻게 고르는지, 그리고 INSERT로 데이터를 넣는 방법까지. 설계 실수와 자주 나는 오류를 예제로 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
---

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 1편 코랩 MySQL 환경](/database/sql-practice-01-colab-mysql-setup/) · **2편 · 데이터베이스와 테이블** · [시리즈 전체 보기](/categories/#database) · [3편 SELECT와 WHERE →](/database/sql-practice-03-select-where/)

1편에서 코랩에 MySQL을 설치하고 `school` 데이터베이스와 `students` 테이블을 후딱 만들었습니다. 그런데 그때는 "일단 따라 입력"에 가까웠습니다. 이번 편은 그 코드를 한 줄씩 뜯어봅니다. **테이블을 어떻게 설계하느냐가 이후 모든 실습의 편안함을 결정**하기 때문입니다.

돌아보면 SQL이 어려워지는 지점은 문법이 아니라 설계입니다. 컬럼 타입을 잘못 골라서 정렬이 이상해지고, 이름을 대충 지어서 나중에 헷갈리고, NOT NULL을 빼먹어서 빈 값이 섞입니다. 오늘 그 기준을 잡아 둡니다.


> 💡 **비유** — 데이터베이스는 **서류 캐비닛**, 테이블은 캐비닛 안의 **서류철**, 컬럼은 서류 양식의 **항목**, 행은 실제로 작성된 **서류 한 장**입니다.

> 📚 **함께 보면 좋은 글** — 관계형 데이터베이스의 개념(정규화·무결성)을 그림으로 이해하고 싶다면 [엑셀에서 SQL까지: 데이터베이스 입문 가이드](/database/db1/)를 함께 보세요.

---

## 1. 데이터베이스와 테이블의 관계

데이터베이스는 관련 있는 테이블을 모아 두는 큰 보관함입니다. 학교 정보를 관리한다면 이렇게 묶습니다.

```text
school (데이터베이스)
├── students  (학생)
├── subjects  (과목)
├── scores    (성적)
└── teachers  (교사)
```

`school`이라는 데이터베이스 하나 안에 학생·과목·성적 테이블이 함께 있는 이유는 **서로 관계가 있기 때문**입니다. 성적은 학생과 과목이 있어야 의미가 있습니다. 관계가 있는 데이터를 한 데이터베이스에 모아 두면 `JOIN`으로 연결해 조회할 수 있습니다(8편에서 다룹니다).

| 용어 | 뜻 | 엑셀에 비유하면 |
|---|---|---|
| 데이터베이스 | 테이블 묶음 | 파일 하나(시트 여러 개) |
| 테이블 | 행과 열로 된 표 | 시트 하나 |
| 컬럼(열) | 데이터 항목 | 열 머리글 |
| 행(레코드) | 데이터 한 건 | 한 줄 |
| 기본키(PK) | 행을 구분하는 고유 값 | 중복 없는 사번 |

---

## 2. 데이터 타입 고르기: 여기서 실수가 갈린다

테이블을 설계할 때 가장 오래 고민하는 부분이 컬럼 타입입니다. 외울 필요는 없고, **자주 쓰는 다섯 개**만 정확히 알면 됩니다.

| 타입 | 쓰는 곳 | 예 | 주의 |
|---|---|---|---|
| `INT` | 정수 | 학년, 나이, 수량, 점수 | 소수점은 저장 안 됨(반올림) |
| `VARCHAR(n)` | 길이가 변하는 문자열 | 이름, 학과명 | n은 **글자 수**(바이트 아님) |
| `TEXT` | 긴 문자열 | 설명, 게시글 본문 | 인덱스에 그대로 못 씀 |
| `DATE` / `DATETIME` | 날짜 / 날짜+시각 | 생일, 등록일 | 문자열과 비교 시 형식 주의 |
| `DECIMAL(m,d)` | 정확한 소수 | 금액, 단가 | `FLOAT`은 오차 발생 |

### VARCHAR와 CHAR

```sql
CHAR(10)     -- 항상 10칸. 'SQL'을 넣으면 뒤가 공백으로 채워짐
VARCHAR(10)  -- 실제 글자만큼만. 'SQL'은 3칸
```

이름·주소처럼 길이가 들쭉날쭉한 값은 `VARCHAR`, 주민번호 앞자리나 국가 코드처럼 **항상 같은 길이**인 값은 `CHAR`가 맞습니다. 실습에서는 대부분 `VARCHAR`를 씁니다.

### 숫자를 문자열로 저장하면 생기는 일

점수를 `VARCHAR(3)`에 넣으면 `'100'`, `'95'`, `'9'`가 **글자로** 저장됩니다. 그 상태로 `SUM(score)`나 `ORDER BY score DESC`를 하면 `'9'`가 `'100'`보다 뒤에 오는 이상한 결과가 나옵니다. **계산·정렬할 값은 반드시 숫자 타입**으로 만드세요.

> ⚠️ **실무에서 자주 하는 실수** — 전화번호(`010-1234-5678`)를 `INT`로 만들면 앞의 0이 사라지고 `-`도 들어가지 않습니다. 이런 값은 `VARCHAR(20)`이 맞습니다. "숫자처럼 보이는 것"과 "계산할 것"은 다릅니다.

---

## 3. CREATE DATABASE: 문자 집합까지 정해서 만들기

```sql
CREATE DATABASE IF NOT EXISTS school
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_unicode_ci;
```

- `IF NOT EXISTS`: 이미 있으면 오류 없이 넘어갑니다.
- `utf8mb4`: 한글은 물론 이모지까지 저장합니다(MySQL 8.0 기본값).
- `utf8mb4_unicode_ci`: 대소문자·악센트를 구분하지 않는 정렬 규칙(`ci` = case insensitive)입니다.

`IF NOT EXISTS` 없이 이미 있는 이름으로 다시 만들면 이 오류가 납니다.

```text
ERROR 1007 (HY000): Can't create database 'school'; database exists
```

이때는 두 가지 선택지가 있습니다. 이미 있는 DB를 그대로 쓰거나(`USE school;`), 위처럼 `IF NOT EXISTS`를 붙입니다. **실습 스크립트에는 항상 `IF NOT EXISTS`를 붙이는 습관**을 권합니다. 몇 번을 다시 실행해도 안전하기 때문입니다.

> ⚠️ `DROP DATABASE school;`은 캐비닛을 통째로 버리는 명령입니다. 안에 있는 모든 테이블과 데이터가 함께 사라지고, 되돌릴 수 없습니다. 실습에서도 `DROP DATABASE IF EXISTS school;`처럼 쓰고, 실행 전에 한 번 더 확인하세요.

---

## 4. CREATE TABLE 문법 뜯어보기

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
```

한 줄씩 보면 이렇습니다.

| 요소 | 의미 |
|---|---|
| `id INT AUTO_INCREMENT PRIMARY KEY` | 정수, 자동 증가, 기본키 |
| `name VARCHAR(50) NOT NULL` | 최대 50글자, 빈 값 불가 |
| `grade INT` | 정수, NULL 허용 |
| `created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP` | 입력 시각 자동 기록 |

### PRIMARY KEY: 행을 구분하는 번호

기본키는 **행 하나하나를 절대 헷갈리지 않게 구분하는 값**입니다. 동명이인이 둘 있어도 `id`가 다르면 다른 학생입니다. 기본키에는 두 가지 규칙이 있습니다.

1. 중복될 수 없다.
2. NULL이 될 수 없다.

그래서 보통 `id INT AUTO_INCREMENT PRIMARY KEY` 조합을 씁니다. 번호는 MySQL이 1, 2, 3… 자동으로 부여하고, 우리는 이름·학년만 넣으면 됩니다.

### 테이블·컬럼 이름 짓기 규칙

| 좋은 예 | 피할 예 | 이유 |
|---|---|---|
| `students`, `subject_name` | `학생정보`, `student name` | 공백·한글은 다루기 번거로움 |
| `created_at`, `class_name` | `1grade`, `select` | 숫자 시작 불가, 예약어 충돌 |
| 소문자 + `_` (snake_case) | `StudentName` | DB마다 대소문자 취급이 달라짐 |

`SELECT`, `ORDER`, `TABLE`, `GROUP` 같은 단어는 SQL 예약어라서 컬럼명으로 쓰면 매번 백틱(`` ` ``)으로 감싸야 합니다. 처음부터 피하는 게 좋습니다.

---

## 5. 만든 구조 확인하기

```sql
SHOW TABLES;
DESC students;
```

```text
+------------+-------------+------+-----+-------------------+-------------------+
| Field      | Type        | Null | Key | Default           | Extra             |
+------------+-------------+------+-----+-------------------+-------------------+
| id         | int         | NO   | PRI | NULL              | auto_increment    |
| name       | varchar(50) | NO   |     | NULL              |                   |
| grade      | int         | YES  |     | NULL              |                   |
| class_name | varchar(50) | YES  |     | NULL              |                   |
| created_at | timestamp   | YES  |     | CURRENT_TIMESTAMP | DEFAULT_GENERATED |
+------------+-------------+------+-----+-------------------+-------------------+
```

| 열 | 읽는 법 |
|---|---|
| `Null = NO` | 반드시 값이 있어야 함(빈칸 불가) |
| `Key = PRI` | 기본키 |
| `Default = CURRENT_TIMESTAMP` | 값을 안 넣으면 현재 시각 자동 입력 |
| `Extra = auto_increment` | 자동 증가 |

테이블이 꼬였을 때는 지우고 다시 만들면 됩니다.

```sql
DROP TABLE IF EXISTS students;
```

`DROP TABLE`은 테이블 구조와 데이터를 **함께** 지웁니다. 반면 `DELETE FROM students;`는 구조는 두고 데이터만 지웁니다. 이 차이는 4편에서 다시 정리합니다.

---

## 6. INSERT: 데이터 넣기

기본 문법은 네 부분입니다.

```sql
INSERT INTO 테이블명 (컬럼1, 컬럼2, 컬럼3)
VALUES (값1, 값2, 값3);
```

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과');
```

```text
Query OK, 1 row affected (0.01 sec)
```

`1 row affected`는 "1개 행이 추가되었다"는 뜻입니다. 문자는 작은따옴표(`' '`)로 감싸고, 숫자는 그대로 씁니다. 큰따옴표도 되지만, `ANSI_QUOTES` 설정에 따라 컬럼명으로 해석될 수 있으니 **작은따옴표로 통일**하세요.

### 여러 행을 한 번에 넣기

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('혼이', 1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스', 3, '서버반'),
       ('파이썬', 1, '프로그래밍반');
```

```text
Query OK, 4 rows affected (0.01 sec)
Records: 4  Duplicates: 0  Warnings: 0
```

![한 행씩 넣는 INSERT와 여러 행을 한 번에 넣는 INSERT의 응답 차이](/assets/images/sql-practice/02-insert-single-and-multi.png)

*위에서부터 한 행씩 넣은 `INSERT` 두 번, 그리고 세 행을 한 번에 넣은 `INSERT` 한 번입니다. 응답이 `1 row affected` → `1 row affected` → `3 rows affected`로 바뀌는 것만 봐도 "한 문장이 몇 개의 행을 건드렸는지"가 그대로 드러납니다. 마지막 `Records: 3`은 실제로 저장된 행 수입니다.*

한 번에 여러 행을 넣으면 MySQL과의 통신이 한 번만 일어나서 훨씬 빠릅니다. 수백 건을 넣을 때는 이 방식이 기본입니다.

```sql
SELECT * FROM students;
```

| id | name | grade | class_name | created_at |
|---:|---|---:|---|---|
| 1 | 김부장 | 3 | 컴퓨터과 | 2026-12-08 10:31:02 |
| 2 | 혼이 | 1 | 영혼반 | 2026-12-08 10:31:02 |
| 3 | 라즈베리 | 2 | 임베디드반 | 2026-12-08 10:31:02 |
| 4 | 리눅스 | 3 | 서버반 | 2026-12-08 10:31:02 |
| 5 | 파이썬 | 1 | 프로그래밍반 | 2026-12-08 10:31:02 |

`id`도 `created_at`도 넣지 않았는데 채워졌습니다. `AUTO_INCREMENT`와 `DEFAULT CURRENT_TIMESTAMP` 덕분입니다.

![한글 이름을 INSERT한 뒤 SELECT로 확인한 화면](/assets/images/sql-practice/02-insert-select-check.png)

*`INSERT INTO students (name, grade, class_name) VALUES ('김코딩', 1, '데이터베이스초반');`을 실행하고 전체를 조회한 화면입니다. 넣지 않은 `id`는 6번으로 자동 부여되고, `created_at`에는 입력 시각이 저절로 들어갔습니다. `컴퓨터과`·`임베디드반`·`데이터베이스초반` 같은 한글도 깨지지 않고 그대로 보입니다. `한글이 ???로 보인다면` 3절에서 만든 데이터베이스의 문자 집합(`utf8mb4`)을 확인하세요.*

---

## 7. 컬럼 순서와 값 순서는 반드시 맞춘다

`INSERT`에서 가장 흔한 사고입니다.

```sql
-- 올바름: 컬럼 순서 = 값 순서
INSERT INTO students (name, grade, class_name)
VALUES ('홍길동', 2, '데이터베이스반');

-- 이것도 올바름: 컬럼 순서를 바꿨으면 값도 같이 바꿔야 함
INSERT INTO students (class_name, name, grade)
VALUES ('데이터베이스반', '홍길동', 2);

-- 위험: 순서가 어긋남
INSERT INTO students (name, grade, class_name)
VALUES (2, '홍길동', '데이터베이스반');
```

세 번째는 MySQL이 타입을 보고 억지로 변환하려 듭니다. `name`에 `2`가, `grade`에 `'홍길동'`이 들어가면서 엉뚱한 값이 저장되거나 경고만 남고 통과할 수 있습니다. **컬럼명을 항상 적고, 순서를 지키는 것**이 안전합니다.

컬럼명을 아예 생략하는 방법도 있습니다.

```sql
INSERT INTO students
VALUES (NULL, '정렬이', 2, 'SQL반', NOW());
```

테이블의 컬럼 순서를 그대로 따라가며 모든 값을 넣는 방식입니다. `id` 자리에 `NULL`을 넣으면 `AUTO_INCREMENT`가 번호를 채웁니다. 하지만 **테이블 구조가 바뀌면 바로 깨지는 코드**라서 실무에서는 권하지 않습니다.

---

## 8. NOT NULL과 NULL: 빈칸이 허용되는 컬럼

`name`은 `NOT NULL`이라 비울 수 없습니다. 이름 없이 넣어 보면 오류가 납니다.

```sql
INSERT INTO students (grade, class_name)
VALUES (2, '컴퓨터과');
```

```text
ERROR 1364 (HY000): Field 'name' doesn't have a default value
```

반면 `grade`, `class_name`은 NULL을 허용합니다. 이름만 넣어도 저장됩니다.

```sql
INSERT INTO students (name) VALUES ('최소입력');
SELECT * FROM students WHERE name = '최소입력';
```

| id | name | grade | class_name | created_at |
|---:|---|---|---|---|
| 6 | 최소입력 | NULL | NULL | 2026-12-08 10:33:40 |

여기서 **NULL은 0도, 빈 문자열도 아닙니다.**

| 값 | 의미 |
|---|---|
| `0` | 숫자 영 |
| `''` | 길이가 0인 문자열 |
| `NULL` | **값이 없음 / 알 수 없음** |

이 차이는 3편에서 `IS NULL`을 배울 때 결정적으로 중요해집니다. `grade = NULL`로는 절대 찾을 수 없습니다.

---

## 9. INSERT에서 자주 나는 오류

| 오류 메시지 | 원인 | 해결 |
|---|---|---|
| `ERROR 1364: Field 'name' doesn't have a default value` | NOT NULL 컬럼을 빼먹음 | 값을 넣거나 컬럼을 NULL 허용으로 |
| `ERROR 1136: Column count doesn't match value count` | 컬럼 수와 값 수 불일치 | 개수 맞추기 |
| `ERROR 1062: Duplicate entry '1' for key 'PRIMARY'` | 기본키 중복 | id를 직접 넣지 않기 |
| `ERROR 1406: Data too long for column 'name'` | VARCHAR 길이 초과 | 길이 늘리거나 값 줄이기 |
| `ERROR 1054: Unknown column 'nmae'` | 컬럼명 오타 | `DESC`로 확인 |
| `ERROR 1146: Table 'school.student' doesn't exist` | 테이블명 오타 | `SHOW TABLES;`로 확인 |

> 💡 **여러 행을 넣다가 하나가 실패하면?** 기본 설정에서는 그 문장 전체가 취소됩니다. 일부만 들어가는 상황을 피하려면 MySQL 8.0의 `INSERT ... VALUES ... AS new ON DUPLICATE KEY UPDATE` 같은 문법을 쓰지만, 초보 단계에서는 **한 문장에 너무 많이 넣지 않는 것**이 가장 안전합니다.

---

## 10. 오늘 실습 전체 코드

새 런타임에서 아래 블록을 그대로 실행하면 오늘 상태가 됩니다.

```sql
CREATE DATABASE IF NOT EXISTS school
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_unicode_ci;
USE school;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과'),
       ('혼이', 1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스', 3, '서버반'),
       ('파이썬', 1, '프로그래밍반');

INSERT INTO students (name) VALUES ('최소입력');

SELECT * FROM students;
```

```text
+----+----------+-------+-------------+---------------------+
| id | name     | grade | class_name  | created_at          |
+----+----------+-------+-------------+---------------------+
|  1 | 김부장   |     3 | 컴퓨터과    | 2026-12-08 10:31:02 |
|  2 | 혼이     |     1 | 영혼반      | 2026-12-08 10:31:02 |
|  3 | 라즈베리 |     2 | 임베디드반  | 2026-12-08 10:31:02 |
|  4 | 리눅스   |     3 | 서버반      | 2026-12-08 10:31:02 |
|  5 | 파이썬   |     1 | 프로그래밍반| 2026-12-08 10:31:02 |
|  6 | 최소입력 |  NULL | NULL        | 2026-12-08 10:33:40 |
+----+----------+-------+-------------+---------------------+
```

---

## 마무리

오늘 정리한 것은 세 가지입니다.

- **설계**: 컬럼마다 데이터 타입을 정하고, 계산할 값은 숫자 타입으로 만든다.
- **생성**: `CREATE DATABASE IF NOT EXISTS`, `CREATE TABLE`, `DESC`로 확인.
- **입력**: `INSERT INTO ... VALUES`, 컬럼 순서 = 값 순서, NOT NULL과 NULL의 차이.

다음 편에서는 오늘 넣은 데이터를 **꺼내 보고 걸러 내는** 방법, 즉 `SELECT`와 `WHERE`를 다룹니다. 조건 검색은 SQL에서 가장 많이 쓰는 기능이고, `NULL`과 `AND`/`OR` 함정도 여기서 처음 만납니다.

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 1편 코랩 MySQL 환경](/database/sql-practice-01-colab-mysql-setup/) · **2편 · 데이터베이스와 테이블** · [시리즈 전체 보기](/categories/#database) · [3편 SELECT와 WHERE →](/database/sql-practice-03-select-where/)
