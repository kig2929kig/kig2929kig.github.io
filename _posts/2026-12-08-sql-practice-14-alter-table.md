---
layout: single
title: "[SQL 실습 #14] MySQL 테이블 구조 수정하기 | ALTER TABLE 기초"
excerpt: "이미 만든 서류 양식을 고치는 ALTER TABLE. ADD로 칸 추가, MODIFY로 형식 변경, CHANGE·RENAME COLUMN으로 이름 바꾸기, DROP COLUMN으로 칸 삭제, 제약조건 추가·삭제까지 한 번에 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 13편 제약조건](/database/sql-practice-13-constraints/) · **14편 · ALTER TABLE** · [시리즈 전체 보기](/categories/#database) · [15편 테이블 관계와 FOREIGN KEY →](/database/sql-practice-15-foreign-key/)

![ALTER TABLE을 설명하는 김부장 표지](/assets/images/sql-practice/14-poster.jpg)

*"ALTER TABLE은 이미 만든 서류 양식을 고치는 작업입니다. 칸을 추가하고, 칸 이름을 바꾸고, 필요 없는 칸을 지우는 겁니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 `UNIQUE`, `DEFAULT`, `CHECK` 제약조건을 배웠습니다. 그런데 데이터베이스를 만들다 보면 이런 상황이 생깁니다.

- "아, 이메일 컬럼을 빠뜨렸네."
- "점수 컬럼 이름을 `score`에서 `point`로 바꾸고 싶은데?"
- "`VARCHAR(50)`으로 만들었는데 너무 짧은 것 같아."
- "이 컬럼은 이제 필요 없는데 삭제할 수 없을까?"

처음 테이블을 만들 때 완벽하게 설계하면 좋겠지만, 실습을 하다 보면 구조를 바꿔야 할 때가 자주 생깁니다. 이럴 때 사용하는 명령어가 바로 **ALTER TABLE**입니다.

> **ALTER TABLE은 이미 만들어진 테이블의 구조를 수정하는 SQL 명령어입니다.**

---

## 오늘의 목표

1. `ALTER TABLE`이 무엇인지 이해하기
2. `ADD`로 컬럼 추가하기
3. `MODIFY`로 컬럼 타입 변경하기
4. `CHANGE`로 컬럼 이름과 타입 변경하기
5. `RENAME COLUMN`으로 컬럼 이름 바꾸기
6. `DROP COLUMN`으로 컬럼 삭제하기
7. `RENAME TO`로 테이블 이름 바꾸기
8. `ALTER TABLE` 사용 시 주의할 점 정리하기

---

## 1. ALTER TABLE이란?

테이블을 만들 때는 `CREATE TABLE`을 사용했습니다.

```sql
CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  grade INT
);
```

테이블을 만든 뒤 구조를 바꾸고 싶다면, 다시 `CREATE TABLE`을 쓰는 것이 아니라 `ALTER TABLE`을 사용합니다.

```sql
ALTER TABLE 테이블명 수정할내용;
```

`students`에 이메일 컬럼을 추가하려면 이렇게 씁니다.

```sql
ALTER TABLE students ADD email VARCHAR(100);
```

| 명령 | 역할 |
|---|---|
| `CREATE TABLE` | 새 테이블 만들기 |
| `ALTER TABLE` | 이미 만든 테이블 구조 수정하기 |

---

## 2. 실습 테이블 만들기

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

![기본 students 테이블 구조](/assets/images/sql-practice/14-alter-desc.png)

*이제 이 테이블의 구조를 하나씩 수정해 보겠습니다.*

---

## 3. ADD로 컬럼 추가하기

현재 `students`에는 이메일을 저장할 컬럼이 없습니다. 이메일 컬럼을 추가합니다.

```sql
ALTER TABLE students ADD email VARCHAR(100);

DESC students;
```

![email 컬럼이 추가된 구조](/assets/images/sql-practice/14-add-email-desc.png)

*`email`이 마지막 컬럼으로 추가되었습니다.*

김부장식으로 말하면 이렇습니다.

> **"기존 학생 서류 양식에 이메일 칸을 하나 더 추가한 겁니다."**

---

## 4. 컬럼 위치 지정하기

방금 추가한 `email`은 보통 테이블의 마지막에 붙습니다. 특정 위치에 컬럼을 추가하고 싶다면 `AFTER`를 씁니다.

```sql
ALTER TABLE students ADD phone VARCHAR(20) AFTER name;

DESC students;
```

맨 앞에 추가하려면 `FIRST`를 사용합니다.

```sql
ALTER TABLE students ADD student_code VARCHAR(20) FIRST;

DESC students;
```

| 문법 | 결과 |
|---|---|
| `ADD 컬럼명 타입` | 마지막에 추가 |
| `ADD 컬럼명 타입 AFTER 기존컬럼` | 특정 컬럼 뒤에 추가 |
| `ADD 컬럼명 타입 FIRST` | 맨 앞에 추가 |

> 💡 `id`를 맨 앞에 두는 경우가 많아 실습에서는 `FIRST`를 자주 쓰지 않습니다. 컬럼 순서는 `SELECT *`의 결과 순서에도 영향을 줍니다.

---

## 5. MODIFY로 컬럼 타입 변경하기

`name` 컬럼은 `VARCHAR(50)`입니다. 이름을 더 길게 저장하고 싶다면 `VARCHAR(100)`으로 바꿀 수 있습니다.

```sql
ALTER TABLE students
MODIFY name VARCHAR(100) NOT NULL;

DESC students;
```

여기서 중요한 점이 있습니다. 기존 `name`에는 `NOT NULL`이 있었습니다.

```sql
name VARCHAR(50) NOT NULL
```

`MODIFY`로 컬럼을 변경할 때 `NOT NULL`을 빼고 쓰면 **설정이 의도와 다르게 바뀝니다.** 기존 제약조건을 유지하려면 함께 써 줘야 합니다.

김부장식으로 말하면 이렇습니다.

> **"이름 칸의 폭을 넓히면서, '이름은 반드시 작성'이라는 규칙도 같이 유지해야 합니다."**

> ⚠️ **`MODIFY`는 컬럼 정의를 통째로 다시 씁니다.** 기존에 `NOT NULL`이었는데 새 정의에서 빼면 NULL 허용으로 바뀝니다. `DEFAULT`도 마찬가지로 사라집니다. `SHOW CREATE TABLE students;`로 현재 정의를 먼저 확인하세요.

---

## 6. MODIFY로 DEFAULT 추가하기

`grade`는 값을 입력하지 않으면 NULL이 됩니다. 학년을 입력하지 않으면 기본값 1이 들어가게 바꿔 보겠습니다.

```sql
ALTER TABLE students
MODIFY grade INT DEFAULT 1;

DESC students;

INSERT INTO students (name, class_name)
VALUES ('기본학년학생', '컴퓨터과');

SELECT id, name, grade, class_name FROM students;
```

`grade`를 입력하지 않았는데 1이 들어갔다면 `DEFAULT`가 적용된 것입니다.

---

## 7. CHANGE로 컬럼 이름과 타입 함께 변경하기

`class_name`을 `major`로 바꿔 보겠습니다.

```sql
ALTER TABLE students
CHANGE class_name major VARCHAR(100);

DESC students;
```

`class_name`이 사라지고 `major`가 생겼다면 정상입니다.

```sql
ALTER TABLE 테이블명
CHANGE 기존컬럼명 새컬럼명 새데이터타입;
```

> ⚠️ `CHANGE`를 사용할 때는 **새 컬럼 이름뿐 아니라 데이터 타입도 반드시** 함께 써야 합니다. `CHANGE class_name major;`처럼 타입을 빼면 문법 오류가 납니다.

김부장식으로 말하면 이렇습니다.

> **"기존 서류 양식의 '학과명' 칸을 '전공' 칸으로 이름 바꾸는 겁니다."**

---

## 8. RENAME COLUMN으로 컬럼 이름만 바꾸기

MySQL 8.0 이상에서는 `RENAME COLUMN`을 사용할 수 있습니다. 컬럼 이름만 바꾸고 싶다면 이 방식이 더 읽기 쉽습니다.

```sql
ALTER TABLE students
RENAME COLUMN phone TO phone_number;

DESC students;
```

| 명령 | 바꾸는 것 |
|---|---|
| `CHANGE` | 컬럼 이름 + 데이터 타입 |
| `RENAME COLUMN` | 컬럼 이름만 |

처음 배울 때는 `RENAME COLUMN`이 더 직관적입니다. 다만 MySQL 버전이 낮으면 지원되지 않을 수 있습니다.

---

## 9. DROP COLUMN으로 컬럼 삭제하기

처음에 추가했던 `student_code` 컬럼을 삭제합니다.

```sql
ALTER TABLE students
DROP COLUMN student_code;

DESC students;
```

> ⚠️ **컬럼을 삭제하면 그 컬럼에 저장되어 있던 데이터도 함께 사라집니다.**

김부장식으로 말하면 이렇습니다.

> **"서류 양식에서 칸을 없애면, 그 칸에 적혀 있던 내용도 같이 사라집니다."**

---

## 10. RENAME TO로 테이블 이름 바꾸기

```sql
ALTER TABLE students
RENAME TO student_info;

SHOW TABLES;
SELECT * FROM student_info;

ALTER TABLE student_info RENAME TO students;
SHOW TABLES;
```

테이블 이름을 바꾸면 기존 이름으로 조회할 수 없습니다. 조회할 때도 새 이름을 사용해야 합니다.

---

## 11. 제약조건이 있는 컬럼 수정하기

지난 글에서 `NOT NULL`, `UNIQUE`, `DEFAULT`, `CHECK`를 배웠습니다. 테이블 구조를 수정할 때는 이런 제약조건도 함께 생각해야 합니다.

`email` 컬럼을 중복되지 않게 만들고 싶다면 `UNIQUE`를 추가할 수 있습니다.

```sql
ALTER TABLE students ADD UNIQUE (email);
```

이제 같은 이메일을 두 번 넣으면 오류가 납니다.

```sql
INSERT INTO students (name, email) VALUES ('김부장', 'kim@example.com');
INSERT INTO students (name, email) VALUES ('중복학생', 'kim@example.com');
```

```text
ERROR 1062 (23000): Duplicate entry 'kim@example.com' for key 'students.email'
```

> ⚠️ 이미 `email`에 중복 데이터가 들어 있는 상태라면 `UNIQUE`를 추가할 때 오류가 납니다. 추가하기 전에 먼저 확인하세요.

```sql
SELECT email, COUNT(*)
FROM students
GROUP BY email
HAVING COUNT(*) > 1;
```

중복 이메일이 있다면 먼저 정리한 뒤 `UNIQUE`를 추가해야 합니다.

---

## 12. CHECK 제약조건 추가하기

학년은 1부터 3까지만 허용한다고 가정합니다.

```sql
ALTER TABLE students
ADD CONSTRAINT chk_grade
CHECK (grade BETWEEN 1 AND 3);

INSERT INTO students (name, grade, major)
VALUES ('학년오류', 5, '컴퓨터과');
```

`CHECK` 조건 때문에 1~3 범위를 벗어난 값은 들어갈 수 없습니다.

`chk_grade`는 제약조건 이름입니다. 이름을 붙여두면 나중에 삭제하거나 관리할 때 편합니다.

---

## 13. 제약조건 삭제하기

```sql
ALTER TABLE students DROP CHECK chk_grade;
```

MySQL 버전에 따라 다음 형태를 사용할 수도 있습니다.

```sql
ALTER TABLE students DROP CONSTRAINT chk_grade;
```

실습 환경에 따라 동작하는 문법이 다를 수 있으니, 오류가 나면 두 방식 중 가능한 것을 쓰면 됩니다. 제약조건 삭제는 테이블의 안전장치를 제거하는 것이므로 꼭 필요한 경우에만 합니다.

---

## 14. 컬럼 삭제 전 데이터 확인하기

컬럼을 삭제하기 전에는 반드시 데이터를 먼저 확인하는 습관이 좋습니다.

```sql
SELECT id, name, email FROM students;
```

정말 필요 없는 컬럼인지 확인한 뒤 삭제합니다.

```sql
ALTER TABLE students DROP COLUMN email;
```

데이터베이스에서 구조 변경은 되돌리기 어려울 수 있습니다. 중요한 테이블에서는 `ALTER TABLE`을 실행하기 전에 **백업**을 먼저 해두는 것이 좋습니다(23편).

김부장식으로 말하면 이렇습니다.

> **"서류 양식을 고치기 전에 복사본 하나 만들어두는 게 안전합니다."**

---

## 15. ALTER TABLE 사용 순서 정리

```sql
-- 컬럼 추가
ALTER TABLE students ADD email VARCHAR(100);

-- 특정 위치에 컬럼 추가
ALTER TABLE students ADD phone VARCHAR(20) AFTER name;

-- 맨 앞에 컬럼 추가
ALTER TABLE students ADD student_code VARCHAR(20) FIRST;

-- 컬럼 타입 변경
ALTER TABLE students MODIFY name VARCHAR(100) NOT NULL;

-- DEFAULT 추가
ALTER TABLE students MODIFY grade INT DEFAULT 1;

-- 컬럼 이름과 타입 함께 변경
ALTER TABLE students CHANGE class_name major VARCHAR(100);

-- 컬럼 이름만 변경
ALTER TABLE students RENAME COLUMN phone TO phone_number;

-- 컬럼 삭제
ALTER TABLE students DROP COLUMN student_code;

-- 테이블 이름 변경
ALTER TABLE students RENAME TO student_info;

-- UNIQUE 제약조건 추가
ALTER TABLE students ADD UNIQUE (email);

-- CHECK 제약조건 추가
ALTER TABLE students ADD CONSTRAINT chk_grade CHECK (grade BETWEEN 1 AND 3);

-- CHECK 제약조건 삭제
ALTER TABLE students DROP CHECK chk_grade;
```

`ALTER TABLE`은 테이블 구조를 수정하는 여러 작업을 담당합니다.

---

## 16. 자주 발생하는 실수

| 실수 | 잘못된 예 | 올바른 예 |
|---|---|---|
| `MODIFY`에서 기존 제약 누락 | `MODIFY name VARCHAR(100);` | `MODIFY name VARCHAR(100) NOT NULL;` |
| `CHANGE`에서 타입 누락 | `CHANGE class_name major;` | `CHANGE class_name major VARCHAR(100);` |
| 컬럼 삭제를 가볍게 생각 | 바로 `DROP COLUMN` | `SELECT`로 확인 후 삭제 |
| 중복 있는 컬럼에 `UNIQUE` 추가 | 바로 `ADD UNIQUE` | 중복 확인 후 추가 |
| 테이블 이름 변경 후 옛 이름 조회 | `SELECT * FROM students;` | `SELECT * FROM student_info;` |

> ⚠️ **데이터가 있는 표에 `NOT NULL` 컬럼을 추가할 때**는 `DEFAULT`를 함께 주는 것이 안전합니다. 기존 행에 넣을 값이 없으면 MySQL이 암묵적 기본값(0, `''`)을 채우거나 경고를 냅니다. 의도한 값이 아니라면 "NULL 허용으로 추가 → 값 채우기 → `MODIFY`로 `NOT NULL`" 순서를 쓰세요.

> 💡 실습에서는 `ALTER TABLE`을 몇 번이고 되돌릴 수 있지만, 운영 DB에서는 **실행 전에 `SHOW CREATE TABLE`로 현재 정의를 저장**해 두는 습관이 좋습니다. 되돌릴 때 그대로 다시 실행하면 원래 구조로 돌아갑니다.

---

## 17. 오늘 실습 코드 전체 정리

> ⚠️ 아래 코드 중 일부는 **일부러 오류를 확인하는 코드**입니다.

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

ALTER TABLE students ADD email VARCHAR(100);
DESC students;

ALTER TABLE students ADD phone VARCHAR(20) AFTER name;
DESC students;

ALTER TABLE students ADD student_code VARCHAR(20) FIRST;
DESC students;

ALTER TABLE students MODIFY name VARCHAR(100) NOT NULL;
DESC students;

ALTER TABLE students MODIFY grade INT DEFAULT 1;
DESC students;

INSERT INTO students (name, class_name) VALUES ('기본학년학생', '컴퓨터과');
SELECT id, name, grade, class_name FROM students;

ALTER TABLE students CHANGE class_name major VARCHAR(100);
DESC students;

ALTER TABLE students RENAME COLUMN phone TO phone_number;
DESC students;

ALTER TABLE students DROP COLUMN student_code;
DESC students;

ALTER TABLE students RENAME TO student_info;
SHOW TABLES;
SELECT * FROM student_info;

ALTER TABLE student_info RENAME TO students;
SHOW TABLES;

ALTER TABLE students ADD UNIQUE (email);

-- 중복 오류 확인
INSERT INTO students (name, email) VALUES ('김부장', 'kim@example.com');
INSERT INTO students (name, email) VALUES ('중복학생', 'kim@example.com');

ALTER TABLE students ADD CONSTRAINT chk_grade CHECK (grade BETWEEN 1 AND 3);

-- CHECK 오류 확인
INSERT INTO students (name, grade, major) VALUES ('학년오류', 5, '컴퓨터과');

ALTER TABLE students DROP CHECK chk_grade;
```

---

## 김부장의 정리

- `ALTER TABLE`은 이미 만든 테이블 구조를 수정하는 명령어다.
- `ADD`는 컬럼 추가, `MODIFY`는 타입·제약 변경, `CHANGE`는 이름과 타입을 함께 변경한다.
- `RENAME COLUMN`은 컬럼 이름만, `RENAME TO`는 테이블 이름을 바꾼다.
- `DROP COLUMN`은 컬럼과 그 안의 데이터를 함께 삭제한다.
- `ADD UNIQUE`, `ADD CONSTRAINT ... CHECK`로 제약조건을 추가할 수 있다.
- 구조를 수정하기 전에는 기존 데이터를 반드시 확인하는 것이 좋다.

김부장식으로 다시 정리하면 이렇습니다.

> **ALTER TABLE은 서류 양식 수정 도구입니다. ADD는 칸 추가, MODIFY는 칸 형식 변경, CHANGE는 칸 이름과 형식 변경, DROP COLUMN은 칸 삭제입니다.**

---

## 마무리

`ALTER TABLE`은 매우 유용한 명령어입니다. 하지만 동시에 조심해야 하는 명령어이기도 합니다. 테이블 구조를 바꾸면 기존 데이터에 영향을 줄 수 있기 때문입니다. 특히 **컬럼 삭제나 제약조건 추가는 신중**해야 합니다.

김부장도 오늘은 커피를 내려놓고 한 번 더 확인합니다.

> "서류 양식 고치는 건 좋은데, 기존 서류가 망가지면 안 되니까…"

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 13편 제약조건](/database/sql-practice-13-constraints/) · **14편 · ALTER TABLE** · [시리즈 전체 보기](/categories/#database) · [15편 테이블 관계와 FOREIGN KEY →](/database/sql-practice-15-foreign-key/)

**다음 시간 예고** — [SQL 실습 #15] MySQL 테이블 관계 기초. 학생 테이블과 성적 테이블처럼 서로 관련 있는 테이블을 연결하는 `FOREIGN KEY`의 기본 개념을 실습합니다.
