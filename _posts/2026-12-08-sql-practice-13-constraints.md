---
layout: single
title: "[SQL 실습 #13] MySQL 제약조건 기초 | UNIQUE, DEFAULT, CHECK 알아보기"
excerpt: "제약조건은 서류 접수창구의 검문소입니다. 이메일 중복을 막는 UNIQUE, 빈칸을 채우는 DEFAULT, 0~100점만 허용하는 CHECK를 실습하며 NULL과의 차이까지 확인합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 12편 기본키와 AUTO_INCREMENT](/database/sql-practice-12-primary-key-auto-increment/) · **13편 · 제약조건** · [시리즈 전체 보기](/categories/#database) · [14편 ALTER TABLE →](/database/sql-practice-14-alter-table/)

![UNIQUE, DEFAULT, CHECK를 설명하는 김부장 표지](/assets/images/sql-practice/13-poster.jpg)

*"제약조건은 서류 접수창구의 검문소입니다. 형식이 맞지 않는 서류는 처음부터 들어오지 못하게 막아줍니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 `PRIMARY KEY`와 `AUTO_INCREMENT`를 다시 살펴봤습니다.

```sql
id INT AUTO_INCREMENT PRIMARY KEY,
name VARCHAR(50) NOT NULL
```

`PRIMARY KEY`는 각 행을 구분하는 고유 번호표, `AUTO_INCREMENT`는 MySQL이 번호표를 자동으로 나눠주는 기능, `NOT NULL`은 값이 반드시 들어가야 한다는 뜻이었습니다.

오늘은 여기서 한 걸음 더 나아갑니다. 데이터베이스에는 데이터를 아무렇게나 넣으면 안 됩니다.

- "같은 이메일이 두 번 들어가면 안 되는데?"
- "학년을 입력하지 않으면 기본값을 1로 넣고 싶은데?"
- "점수는 0점부터 100점까지만 들어가야 하는데?"

이런 규칙을 테이블에 미리 정해두는 것을 **제약조건**이라고 합니다.

> **제약조건은 테이블에 잘못된 데이터가 들어오지 않도록 막아주는 규칙입니다.**

---

## 오늘의 목표

1. 제약조건이 무엇인지 이해하기
2. `UNIQUE`로 중복 값을 막기
3. `DEFAULT`로 기본값 넣기
4. `CHECK`로 입력 가능한 값의 범위 제한하기
5. 제약조건 오류 메시지 확인하기
6. 여러 제약조건을 함께 사용하는 방법 알아보기
7. 자주 발생하는 실수 정리하기

---

## 1. 제약조건이란?

제약조건은 영어로 **CONSTRAINT**라고 합니다. 말 그대로 데이터를 넣을 때 지켜야 하는 조건입니다.

```text
id는 중복되면 안 된다.
name은 반드시 입력해야 한다.
email은 같은 값이 두 번 들어오면 안 된다.
grade를 입력하지 않으면 기본값으로 1을 넣는다.
score는 0점 이상 100점 이하만 허용한다.
```

이런 규칙을 데이터베이스가 직접 검사하게 만들면 실수로 잘못된 데이터를 넣는 일을 줄일 수 있습니다. 이미 우리는 몇 가지 제약조건을 사용해 왔습니다.

```sql
id INT AUTO_INCREMENT PRIMARY KEY,
name VARCHAR(50) NOT NULL
```

여기서 `PRIMARY KEY`와 `NOT NULL`도 제약조건입니다. 오늘은 여기에 더해 세 가지를 알아봅니다.

| 제약조건 | 역할 |
|---|---|
| `UNIQUE` | 중복 값 방지 |
| `DEFAULT` | 기본값 설정 |
| `CHECK` | 조건 검사 |

---

## 2. 실습 테이블 만들기

```sql
USE school;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  email      VARCHAR(100) UNIQUE,
  grade      INT DEFAULT 1,
  score      INT CHECK (score >= 0 AND score <= 100),
  class_name VARCHAR(50) DEFAULT '미정',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

DESC students;
```

![제약조건이 적용된 students 구조](/assets/images/sql-practice/13-create-desc.png)

*email은 `UNI`, grade와 class_name은 `Default` 값이 보입니다. score의 CHECK는 DESC에 직접 표시되지 않으니 `SHOW CREATE TABLE students;`로 확인합니다.*

| 컬럼 | 제약조건 |
|---|---|
| `email` | `UNIQUE` |
| `grade` | `DEFAULT 1` |
| `class_name` | `DEFAULT '미정'` |
| `score` | `CHECK (score >= 0 AND score <= 100)` |

---

## 3. UNIQUE란?

`UNIQUE`는 같은 값이 중복해서 들어오는 것을 막는 제약조건입니다. 이메일은 보통 사람마다 다르게 사용합니다.

```sql
INSERT INTO students (name, email, grade, score, class_name)
VALUES ('김부장', 'kim@example.com', 3, 85, '컴퓨터과');

INSERT INTO students (name, email, grade, score, class_name)
VALUES ('혼이', 'honi@example.com', 1, 90, '영혼반');

SELECT id, name, email, grade, score, class_name FROM students;
```

```text
+----+--------+------------------+-------+-------+--------------+
| id | name   | email            | grade | score | class_name   |
+----+--------+------------------+-------+-------+--------------+
|  1 | 김부장 | kim@example.com  |     3 |    85 | 컴퓨터과      |
|  2 | 혼이   | honi@example.com |     1 |    90 | 영혼반        |
+----+--------+------------------+-------+-------+--------------+
```

---

## 4. UNIQUE 중복 오류 확인하기

이미 사용한 이메일을 다시 넣어 봅니다.

```sql
INSERT INTO students (name, email, grade, score, class_name)
VALUES ('중복학생', 'kim@example.com', 2, 70, 'SQL반');
```

```text
ERROR 1062 (23000): Duplicate entry 'kim@example.com' for key 'students.email'
```

> kim@example.com이라는 이메일이 이미 있는데 또 같은 값을 넣으려고 해서 중복 오류가 발생했다.

김부장식으로 말하면 이렇습니다.

> **"같은 이메일 출입증은 두 장 발급할 수 없습니다."**

---

## 5. UNIQUE와 PRIMARY KEY의 차이

둘 다 중복을 막지만 역할이 다릅니다.

| 구분 | `PRIMARY KEY` | `UNIQUE` |
|---|---|---|
| 역할 | 한 행을 대표하는 고유 식별자 | 특정 컬럼의 중복 방지 |
| 중복 | 불가 | 불가 |
| NULL | **불가** | **허용될 수 있음** |
| 사용 예 | `id` | 이메일, 전화번호, 아이디 |

김부장식으로 말하면 이렇습니다.

> **"PRIMARY KEY는 대표 번호표, UNIQUE는 중복 금지 스티커입니다."**

---

## 6. UNIQUE 컬럼에 NULL은 들어갈까?

이메일 없이 학생을 입력해 보겠습니다.

```sql
INSERT INTO students (name, grade, score, class_name)
VALUES ('이메일없음1', 1, 75, '컴퓨터과');

INSERT INTO students (name, grade, score, class_name)
VALUES ('이메일없음2', 2, 80, '데이터베이스반');

SELECT id, name, email, grade, score, class_name FROM students;
```

![UNIQUE 컬럼에 NULL이 여러 개 들어간 결과](/assets/images/sql-practice/13-unique-null.png)

*email 값이 NULL인 데이터가 여러 개 들어갈 수 있습니다.*

```text
UNIQUE는 같은 실제 값의 중복을 막는다.
NULL은 값이 없다는 뜻이다.
따라서 MySQL에서는 UNIQUE 컬럼에 NULL이 여러 개 들어갈 수 있다.
```

이메일을 반드시 입력하게 만들고 싶다면 `NOT NULL`도 함께 사용해야 합니다.

```sql
email VARCHAR(100) NOT NULL UNIQUE
```

---

## 7. DEFAULT란?

`DEFAULT`는 값을 입력하지 않았을 때 자동으로 들어갈 기본값을 정하는 제약조건입니다.

```sql
grade      INT DEFAULT 1,
class_name VARCHAR(50) DEFAULT '미정'
```

뜻은 이렇습니다.

- `grade`를 입력하지 않으면 1이 들어간다.
- `class_name`을 입력하지 않으면 `'미정'`이 들어간다.

```sql
INSERT INTO students (name, email, score)
VALUES ('기본값학생', 'default@example.com', 88);

SELECT id, name, email, grade, score, class_name
FROM students WHERE name = '기본값학생';
```

```text
+----+--------------+---------------------+-------+-------+------------+
| id | name         | email               | grade | score | class_name |
+----+--------------+---------------------+-------+-------+------------+
|  5 | 기본값학생   | default@example.com |     1 |    88 | 미정       |
+----+--------------+---------------------+-------+-------+------------+
```

김부장식으로 말하면 이렇습니다.

> **"빈칸으로 두면 접수창구 직원이 기본값을 대신 적어주는 겁니다."**

---

## 8. DEFAULT와 NULL은 다르다

중요한 점이 있습니다. `DEFAULT`는 값을 **아예 입력하지 않았을 때** 적용됩니다. 사용자가 직접 NULL을 넣으면 어떻게 될까요?

```sql
INSERT INTO students (name, email, grade, score, class_name)
VALUES ('널기본값', 'null-default@example.com', NULL, 77, NULL);

SELECT id, name, email, grade, score, class_name
FROM students WHERE name = '널기본값';
```

![DEFAULT가 있어도 직접 NULL을 넣으면 NULL이 저장됨](/assets/images/sql-practice/13-null-values.png)

*grade와 class_name에 NULL이 그대로 들어갔습니다.*

| 상황 | 결과 |
|---|---|
| 컬럼을 **생략** | `DEFAULT` 값 적용 |
| 컬럼에 **NULL을 직접** 입력 | NULL 저장 |

NULL도 막고 싶다면 `NOT NULL`을 함께 사용해야 합니다.

```sql
grade INT NOT NULL DEFAULT 1
```

김부장식으로 말하면 이렇습니다.

> **"기본값은 빈칸을 자동으로 채워주는 기능이지, 일부러 NULL이라고 적은 것을 바꾸는 기능은 아닙니다."**

---

## 9. CHECK란?

`CHECK`는 입력되는 값이 특정 조건을 만족하는지 검사하는 제약조건입니다.

```sql
score INT CHECK (score >= 0 AND score <= 100)
```

뜻은 "score는 0 이상 100 이하만 허용한다"입니다.

```sql
INSERT INTO students (name, email, grade, score, class_name)
VALUES ('정상점수', 'score-ok@example.com', 2, 95, 'SQL반');
```

95점이므로 정상적으로 입력됩니다.

## 10. CHECK 오류 확인하기

100점을 넘는 점수를 넣어 봅니다.

```sql
INSERT INTO students (name, email, grade, score, class_name)
VALUES ('이상점수', 'score-error@example.com', 2, 150, 'SQL반');
```

```text
ERROR 3819 (HY000): Check constraint 'students_chk_1' is violated.
```

> score는 0 이상 100 이하만 허용되는데 150을 넣으려고 해서 CHECK 조건을 위반했다.

음수 점수도 마찬가지입니다.

```sql
INSERT INTO students (name, email, grade, score, class_name)
VALUES ('음수점수', 'score-minus@example.com', 2, -10, 'SQL반');
```

김부장식으로 말하면 이렇습니다.

> **"점수 입력칸에는 0점부터 100점까지만 받습니다. 150점이나 -10점은 접수 불가입니다."**

---

## 11. CHECK와 NULL

`score`에 NULL을 넣으면 어떻게 될까요?

```sql
INSERT INTO students (name, email, grade, score, class_name)
VALUES ('점수미입력', 'score-null@example.com', 1, NULL, '미정반');
```

이 데이터는 입력될 수 있습니다. NULL은 "값이 없음"이라는 뜻이고, `score >= 0 AND score <= 100` 같은 숫자 비교와는 다르게 처리되기 때문입니다.

| 제약조건 | 막는 것 |
|---|---|
| `CHECK` | 값이 들어왔을 때 범위·조건 위반 |
| `NOT NULL` | 값이 비어 있는 것 |

점수를 반드시 입력하고 0~100점만 허용하려면 이렇게 씁니다.

```sql
score INT NOT NULL CHECK (score >= 0 AND score <= 100)
```

> 💡 MySQL 8.0.16 이전 버전은 `CHECK`를 문법만 받아들이고 실제로 검사하지 않았습니다. 8.0.16 이상에서만 `ERROR 3819`가 제대로 납니다. 코랩의 8.0.x는 검사합니다.

---

## 12. 여러 제약조건 함께 사용하기

실제 테이블에서는 제약조건을 하나만 쓰는 경우보다 여러 개를 함께 사용합니다.

```sql
email      VARCHAR(100) NOT NULL UNIQUE
score      INT NOT NULL CHECK (score >= 0 AND score <= 100)
grade      INT NOT NULL DEFAULT 1 CHECK (grade BETWEEN 1 AND 3)
```

이렇게 여러 제약조건을 함께 사용하면 데이터를 더 안전하게 관리할 수 있습니다.

---

## 13. 조금 더 엄격한 테이블 만들기

```sql
DROP TABLE IF EXISTS students_strict;

CREATE TABLE students_strict (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  email      VARCHAR(100) NOT NULL UNIQUE,
  grade      INT NOT NULL DEFAULT 1 CHECK (grade BETWEEN 1 AND 3),
  score      INT NOT NULL CHECK (score BETWEEN 0 AND 100),
  class_name VARCHAR(50) NOT NULL DEFAULT '미정',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

| 컬럼 | 규칙 |
|---|---|
| `name` | 반드시 입력 |
| `email` | 반드시 입력, 중복 불가 |
| `grade` | 반드시 입력, 기본값 1, 1~3만 허용 |
| `score` | 반드시 입력, 0~100만 허용 |
| `class_name` | 반드시 입력, 기본값 `'미정'` |

```sql
INSERT INTO students_strict (name, email, score)
VALUES ('엄격학생', 'strict@example.com', 88);

SELECT id, name, email, grade, score, class_name FROM students_strict;
```

```text
+----+----------+--------------------+-------+-------+------------+
| id | name     | email              | grade | score | class_name |
+----+----------+--------------------+-------+-------+------------+
|  1 | 엄격학생 | strict@example.com |     1 |    88 | 미정       |
+----+----------+--------------------+-------+-------+------------+
```

`grade`와 `class_name`은 입력하지 않았지만 기본값이 들어갔습니다.

---

## 14. 엄격한 테이블에서 오류 확인하기

```sql
-- email이 NOT NULL이므로 오류
INSERT INTO students_strict (name, score)
VALUES ('이메일없음', 80);

-- grade는 1~3만 허용
INSERT INTO students_strict (name, email, grade, score)
VALUES ('학년오류', 'grade-error@example.com', 5, 80);

-- score는 0~100만 허용
INSERT INTO students_strict (name, email, grade, score)
VALUES ('점수오류', 'score-error2@example.com', 2, 120);
```

이렇게 제약조건은 잘못된 데이터가 들어오는 것을 막아줍니다.

---

## 15. 제약조건은 왜 중요할까?

제약조건이 없으면 잘못된 데이터도 테이블에 들어갈 수 있습니다.

```text
이메일 중복
학년 9
점수 150
이름 없음
학과 없음
```

처음에는 별문제 없어 보일 수 있습니다. 하지만 나중에 조회, 집계, 분석을 할 때 문제가 됩니다.

- 점수 평균을 구하는데 150점이 들어 있으면 평균이 이상해집니다.
- 학년별 학생 수를 구하는데 9학년이 있으면 분석 결과가 이상해집니다.

그래서 제약조건은 **데이터를 넣을 때부터** 잘못된 값을 막아주는 역할을 합니다.

김부장식으로 말하면 이렇습니다.

> **"나중에 서류를 정리하다가 고생하지 않으려면, 접수할 때부터 규칙을 지켜야 합니다."**

---

## 16. 자주 발생하는 실수

| 실수 | 잘못된 생각 | 올바른 방법 |
|---|---|---|
| `UNIQUE`만 쓰면 필수 입력이라 생각 | 빈 이메일 허용됨 | `NOT NULL UNIQUE` |
| `DEFAULT`가 NULL도 바꾼다 생각 | 직접 NULL은 NULL로 저장 | `NOT NULL DEFAULT 1` |
| `CHECK`가 NULL도 막는다 생각 | NULL은 통과 | `NOT NULL CHECK (...)` |
| `CHECK`를 복잡하게 작성 | 오류 원인 찾기 어려움 | `BETWEEN` 등 단순하게 |

---

## 17. 오늘 실습 코드 전체 정리

> ⚠️ 아래 코드 중 일부는 **일부러 오류를 확인하는 코드**입니다.

```sql
USE school;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  email VARCHAR(100) UNIQUE,
  grade INT DEFAULT 1,
  score INT CHECK (score >= 0 AND score <= 100),
  class_name VARCHAR(50) DEFAULT '미정',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

DESC students;

INSERT INTO students (name, email, grade, score, class_name)
VALUES ('김부장', 'kim@example.com', 3, 85, '컴퓨터과');

INSERT INTO students (name, email, grade, score, class_name)
VALUES ('혼이', 'honi@example.com', 1, 90, '영혼반');

-- UNIQUE 중복 오류
INSERT INTO students (name, email, grade, score, class_name)
VALUES ('중복학생', 'kim@example.com', 2, 70, 'SQL반');

-- UNIQUE 컬럼의 NULL
INSERT INTO students (name, grade, score, class_name)
VALUES ('이메일없음1', 1, 75, '컴퓨터과');
INSERT INTO students (name, grade, score, class_name)
VALUES ('이메일없음2', 2, 80, '데이터베이스반');

-- DEFAULT
INSERT INTO students (name, email, score)
VALUES ('기본값학생', 'default@example.com', 88);

-- DEFAULT와 NULL 차이
INSERT INTO students (name, email, grade, score, class_name)
VALUES ('널기본값', 'null-default@example.com', NULL, 77, NULL);

-- CHECK 오류
INSERT INTO students (name, email, grade, score, class_name)
VALUES ('이상점수', 'score-error@example.com', 2, 150, 'SQL반');
INSERT INTO students (name, email, grade, score, class_name)
VALUES ('음수점수', 'score-minus@example.com', 2, -10, 'SQL반');

-- CHECK와 NULL
INSERT INTO students (name, email, grade, score, class_name)
VALUES ('점수미입력', 'score-null@example.com', 1, NULL, '미정반');

SELECT id, name, email, grade, score, class_name FROM students;

DROP TABLE IF EXISTS students_strict;

CREATE TABLE students_strict (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  email VARCHAR(100) NOT NULL UNIQUE,
  grade INT NOT NULL DEFAULT 1 CHECK (grade BETWEEN 1 AND 3),
  score INT NOT NULL CHECK (score BETWEEN 0 AND 100),
  class_name VARCHAR(50) NOT NULL DEFAULT '미정',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO students_strict (name, email, score)
VALUES ('엄격학생', 'strict@example.com', 88);

SELECT id, name, email, grade, score, class_name FROM students_strict;

-- NOT NULL 오류
INSERT INTO students_strict (name, score) VALUES ('이메일없음', 80);

-- CHECK 오류
INSERT INTO students_strict (name, email, grade, score)
VALUES ('학년오류', 'grade-error@example.com', 5, 80);
INSERT INTO students_strict (name, email, grade, score)
VALUES ('점수오류', 'score-error2@example.com', 2, 120);
```

---

## 김부장의 정리

- 제약조건은 잘못된 데이터 입력을 막는 규칙이다.
- `UNIQUE`는 중복 값을 막는다. 이메일·아이디·전화번호에 사용한다.
- `DEFAULT`는 값을 생략했을 때 기본값을 넣어 준다. `DEFAULT`와 NULL은 다르다.
- `CHECK`는 입력 값이 조건을 만족하는지 검사한다.
- `CHECK`만으로 NULL을 막을 수 없다. NULL을 막으려면 `NOT NULL`을 함께 쓴다.
- 여러 제약조건을 함께 사용하면 데이터를 더 안전하게 저장할 수 있다.

김부장식으로 다시 정리하면 이렇습니다.

> **UNIQUE는 중복 금지 스티커, DEFAULT는 빈칸 자동 입력, CHECK는 입력값 검사관입니다.**

---

## 마무리

테이블을 만들 때 단순히 컬럼 이름과 데이터 타입만 정하는 것이 아닙니다.

```sql
email VARCHAR(100) NOT NULL UNIQUE,
grade INT NOT NULL DEFAULT 1 CHECK (grade BETWEEN 1 AND 3),
score INT NOT NULL CHECK (score BETWEEN 0 AND 100)
```

이렇게 제약조건을 함께 정하면 잘못된 데이터가 들어오는 것을 미리 막을 수 있습니다. SQL을 처음 배울 때는 이런 조건들이 조금 귀찮게 느껴질 수 있습니다. 하지만 데이터가 많아질수록 제약조건은 매우 중요해집니다. **잘못된 데이터가 들어온 뒤에 고치는 것보다, 처음부터 잘못 들어오지 못하게 막는 것이 훨씬 안전**하기 때문입니다.

김부장도 오늘 테이블을 보며 고개를 끄덕입니다.

> "역시 서류는 접수할 때부터 제대로 받아야 나중에 덜 고생하지."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 12편 기본키와 AUTO_INCREMENT](/database/sql-practice-12-primary-key-auto-increment/) · **13편 · 제약조건** · [시리즈 전체 보기](/categories/#database) · [14편 ALTER TABLE →](/database/sql-practice-14-alter-table/)

**다음 시간 예고** — [SQL 실습 #14] MySQL 테이블 구조 수정하기. 컬럼 추가, 이름 변경, 타입 변경, 삭제처럼 이미 만든 테이블의 구조를 바꾸는 `ALTER TABLE`을 실습합니다.
