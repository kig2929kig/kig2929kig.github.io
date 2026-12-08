---
layout: single
title: "[SQL 실습 #07] 기본키·제약조건·ALTER TABLE: 데이터가 틀어지지 않게 표를 설계하고 고치기"
excerpt: "PRIMARY KEY와 AUTO_INCREMENT의 동작 원리, UNIQUE·DEFAULT·CHECK로 잘못된 값 막기, 그리고 ALTER TABLE로 컬럼을 추가·변경·삭제하는 법을 한 번에 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
---

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 6편 GROUP BY와 HAVING](/database/sql-practice-06-group-by-having/) · **7편 · 키와 제약조건** · [시리즈 전체 보기](/categories/#database) · [8편 외래키와 JOIN →](/database/sql-practice-08-foreign-key-join/)

여기까지 `PRIMARY KEY`, `NOT NULL`, `DEFAULT` 같은 단어를 계속 써 왔지만, 정확히 무슨 일을 하는지는 짚지 않았습니다. 이번 편에서 그 부분을 채웁니다. **제약조건은 "잘못된 데이터가 들어오는 것을 DB가 직접 막아 주는 장치"** 입니다. 애플리케이션 코드로 검사하는 것보다 훨씬 확실합니다. 프로그램은 여러 개고, 사람은 실수하고, 배치는 새벽에 돕니다. DB의 규칙만이 마지막 방어선입니다.

그리고 표를 잘못 만들었을 때 처음부터 다시 만들지 않아도 되도록, 구조를 고치는 `ALTER TABLE`도 함께 정리합니다.

---

## 1. PRIMARY KEY 다시 보기

```sql
CREATE TABLE students (
  id   INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  grade INT
);
```

기본키는 **행을 유일하게 구분하는 컬럼**입니다. 세 가지 성질이 있습니다.

1. **중복 불가** — 같은 id가 두 번 들어갈 수 없습니다.
2. **NULL 불가** — 비워 둘 수 없습니다.
3. **테이블에 하나만** — 여러 컬럼을 묶어 복합키로 만들 수는 있습니다(13편).

### AUTO_INCREMENT의 규칙

| 상황 | 결과 |
|---|---|
| 값을 넣지 않음 | 마지막 번호 + 1 |
| `NULL`을 넣음 | 마지막 번호 + 1 |
| 값을 직접 넣음 | 그 값이 들어감(비어 있으면 이후 번호가 이어짐) |
| 중복 값 | `ERROR 1062: Duplicate entry` |
| `DELETE` 후 | 번호가 이어짐 |
| `TRUNCATE` 후 | 1부터 다시 시작 |

![AUTO_INCREMENT로 번호가 자동 부여된 students 테이블](/assets/images/sql-practice/07-auto-increment-ids.png)

*이름·학년·학과만 넣었는데 `id`가 1, 2, 3, 4로 채워졌습니다. `AUTO_INCREMENT`가 행을 넣을 때마다 번호를 발급했기 때문입니다. 다음에 또 넣으면 5번이 붙습니다.*

```sql
-- 1) 값을 직접 넣을 수는 있다
INSERT INTO students (id, name) VALUES (100, '직접번호');

-- 2) 같은 번호를 또 넣으면?
INSERT INTO students (id, name) VALUES (100, '중복번호');
```

```text
ERROR 1062 (23000): Duplicate entry '100' for key 'students.PRIMARY'
```

AUTO_INCREMENT가 없는 테이블이라면 NULL을 넣을 때 이런 오류가 납니다.

```sql
DROP TABLE IF EXISTS test_pk;
CREATE TABLE test_pk (
  id   INT PRIMARY KEY,          -- AUTO_INCREMENT 없음
  name VARCHAR(50)
);
INSERT INTO test_pk (id, name) VALUES (NULL, '테스트');
```

```text
ERROR 1048 (23000): Column 'id' cannot be null
```

> 💡 "AUTO_INCREMENT는 삭제된 빈 번호를 채워 준다"는 오해가 많습니다. 아닙니다. **한 번 발급한 번호는 다시 발급하지 않습니다.** 주문번호·게시글번호가 재사용되면 참조가 꼬이기 때문입니다.

---

## 2. UNIQUE: 중복만 막기

`UNIQUE`는 중복을 막지만, 기본키와 달리 **테이블에 여러 개** 만들 수 있습니다.

```sql
DROP TABLE IF EXISTS students;
CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  email      VARCHAR(100) UNIQUE,
  grade      INT DEFAULT 1,
  score      INT CHECK (score BETWEEN 0 AND 100),
  class_name VARCHAR(50) DEFAULT '미정',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

| 제약 | 역할 | 위반 시 |
|---|---|---|
| `PRIMARY KEY` | 행 식별(중복·NULL 불가) | 1062 / 1048 |
| `UNIQUE` | 중복 금지(NULL 허용) | 1062 |
| `NOT NULL` | 빈 값 금지 | 1364 |
| `DEFAULT` | 값이 없을 때 자동 입력 | — |
| `CHECK` | 조건 검사 | 3819 |

![UNIQUE·DEFAULT·CHECK를 붙여 만든 테이블과 DESC 결과](/assets/images/sql-practice/07-create-table-constraints.png)

*`email VARCHAR(100) UNIQUE`, `grade INT DEFAULT 1`, `score INT CHECK (score >= 0 AND score <= 100)`, `class_name ... DEFAULT '미정'`을 붙여 만든 테이블입니다. 아래 `DESC`를 보면 `email`의 `Key`에 **UNI**, `grade`와 `class_name`의 `Default`에 **1과 미정**이 찍혀 있습니다. 제약이 문법으로만 있는 게 아니라 **테이블 정의에 실제로 저장**된다는 증거입니다.*

### PRIMARY KEY와 UNIQUE의 결정적 차이: NULL

```sql
INSERT INTO students (name, email) VALUES ('학생1', NULL);
INSERT INTO students (name, email) VALUES ('학생2', NULL);
```

**둘 다 성공합니다.** MySQL의 `UNIQUE`는 NULL을 "값이 없음"으로 보고 중복 검사에서 제외합니다. 반면 기본키는 NULL 자체를 허용하지 않습니다.

![이메일이 NULL인 행 두 개가 그대로 들어간 화면](/assets/images/sql-practice/07-unique-null-email.png)

*`이메일없음1`, `이메일없음2` 두 행의 `email`이 모두 `NULL`인데 입력이 거부되지 않았습니다. 같은 이메일을 두 번 넣으면 `ERROR 1062`가 나지만, NULL은 “값이 없다”로 처리되어 중복 검사 대상에서 빠집니다. 이 규칙을 모르면 “이메일은 필수”라고 설계해 놓고 빈 이메일이 들어오는 이유를 못 찾게 됩니다.*

즉, `email UNIQUE`만으로는 "이메일은 반드시 있어야 하고 중복도 없어야 한다"를 보장하지 못합니다. 그럴 때는 두 제약을 함께 씁니다.

```sql
email VARCHAR(100) NOT NULL UNIQUE
```

## 3. DEFAULT: 값이 없을 때 채워 주는 기본값

```sql
INSERT INTO students (name, email) VALUES ('김부장', 'kim@example.com');
SELECT id, name, email, grade, score, class_name FROM students;
```

| id | name | email | grade | score | class_name |
|---:|---|---|---:|---:|---|
| 1 | 김부장 | kim@example.com | 1 | NULL | 미정 |

`grade`는 넣지 않았는데 `1`, `class_name`은 `'미정'`이 들어갔습니다. `DEFAULT` 덕분입니다. `score`는 기본값이 없어 NULL입니다.

![DEFAULT로 채워진 값과 CHECK를 통과한 값을 함께 보여 주는 화면](/assets/images/sql-practice/07-default-values.png)

*`class_name`을 생략한 `기분좋학생`은 `미정`, `grade`를 생략한 `널기분좋아`는 `1`이 채워졌습니다. 반대로 `정상점수`는 95점이라 `CHECK (score BETWEEN 0 AND 100)`을 통과해 그대로 저장되었습니다. `DEFAULT`는 **넣지 않은 컬럼**에만 작동하고, `CHECK`는 **넣은 값**을 검사한다는 차이가 한 화면에 보입니다.*

> ⚠️ **DEFAULT가 있어도 `NOT NULL`을 대신하지 못합니다.** `name`은 `NOT NULL`이고 기본값이 없으므로, 넣지 않으면 `ERROR 1364`가 납니다. "기본값이 있으면 안전하다"는 착각은 금물입니다.

### UNIQUE 위반 확인

```sql
INSERT INTO students (name, email) VALUES ('김코딩', 'kim@example.com');
```

```text
ERROR 1062 (23000): Duplicate entry 'kim@example.com' for key 'students.email'
```

## 4. CHECK: 값의 범위 제한

```sql
INSERT INTO students (name, email, score) VALUES ('점수왕', 'score@example.com', 120);
```

```text
ERROR 3819 (HY000): Check constraint 'students_chk_1' is violated.
```

`CHECK (score BETWEEN 0 AND 100)`이 120점을 막았습니다. MySQL은 8.0.16부터 `CHECK`를 실제로 강제합니다. 그 이전 버전이나 일부 다른 DB에서는 문법만 받아들이고 무시하는 경우가 있으니, 버전을 확인하세요.

```sql
SELECT VERSION();
```

### 제약에 이름 붙이기

오류 메시지의 `students_chk_1`은 MySQL이 자동으로 붙인 이름입니다. 나중에 찾기 쉽도록 직접 이름을 붙일 수 있습니다.

```sql
DROP TABLE IF EXISTS students_strict;
CREATE TABLE students_strict (
  id       INT AUTO_INCREMENT PRIMARY KEY,
  name     VARCHAR(50)  NOT NULL,
  email    VARCHAR(100) NOT NULL,
  score    INT          NOT NULL,
  grade    TINYINT      NOT NULL DEFAULT 1,
  CONSTRAINT uq_students_email  UNIQUE (email),
  CONSTRAINT ck_students_score  CHECK (score BETWEEN 0 AND 100),
  CONSTRAINT ck_students_grade  CHECK (grade BETWEEN 1 AND 6)
);
```

```text
ERROR 3819 (HY000): Check constraint 'ck_students_score' is violated.
```

이름이 있으면 "어떤 규칙에 걸렸는지"가 메시지에 바로 나옵니다. 실무에서는 **제약 이름을 붙이는 것이 기본**입니다.

### 구조를 한눈에 보기

```sql
SHOW CREATE TABLE students_strict\G
```

`DESC`는 컬럼 정보만 보여 주지만, `SHOW CREATE TABLE`은 **제약조건·인덱스까지 포함한 전체 정의**를 보여 줍니다. 테이블을 다른 곳에 복제하거나 문서화할 때 유용합니다.

---

## 5. ALTER TABLE: 표 구조 고치기

구조를 바꿀 때는 `CREATE TABLE`을 다시 쓰는 게 아니라 `ALTER TABLE`을 씁니다.

```sql
ALTER TABLE 테이블명 수정할내용;
```

### 컬럼 추가 (ADD)

```sql
ALTER TABLE students ADD email VARCHAR(100);
```

| 옵션 | 의미 |
|---|---|
| `ADD 컬럼 타입` | 맨 뒤에 추가 |
| `ADD 컬럼 타입 AFTER 기존컬럼` | 지정한 컬럼 **뒤**에 추가 |
| `ADD 컬럼 타입 FIRST` | **맨 앞**에 추가 |

```sql
ALTER TABLE students ADD phone VARCHAR(20) AFTER name;
ALTER TABLE students ADD student_code VARCHAR(20) FIRST;
DESC students;
```

```text
+--------------+--------------+------+-----+-------------------+-------------------+
| Field        | Type         | Null | Key | Default           | Extra             |
+--------------+--------------+------+-----+-------------------+-------------------+
| student_code | varchar(20)  | YES  |     | NULL              |                   |
| id           | int          | NO   | PRI | NULL              | auto_increment    |
| name         | varchar(50)  | NO   |     | NULL              |                   |
| phone        | varchar(20)  | YES  |     | NULL              |                   |
| email        | varchar(100) | YES  | UNI | NULL              |                   |
| grade        | int          | YES  |     | 1                 |                   |
| score        | int          | YES  |     | NULL              |                   |
| class_name   | varchar(50)  | YES  |     | 미정              |                   |
| created_at   | timestamp    | YES  |     | CURRENT_TIMESTAMP | DEFAULT_GENERATED |
+--------------+--------------+------+-----+-------------------+-------------------+
```

> ⚠️ **데이터가 있는 표에 `NOT NULL` 컬럼을 추가할 때**는 `DEFAULT`를 함께 주는 것이 안전합니다. 기존 행에 넣을 값이 없으면 MySQL이 암묵적 기본값(0, `''`)을 채우거나 경고를 냅니다. 의도한 값이 아니라면 "NULL 허용으로 추가 → 값 채우기 → `MODIFY`로 `NOT NULL`" 순서를 쓰세요.

### 컬럼 타입 변경 (MODIFY)

```sql
ALTER TABLE students MODIFY name VARCHAR(100) NOT NULL;
```

> ⚠️ **`MODIFY`는 컬럼 정의를 통째로 다시 씁니다.** 기존에 `NOT NULL`이었는데 새 정의에서 빼면 **NULL 허용으로 바뀝니다.** 제약을 유지하려면 새 정의에도 그대로 적어야 합니다.
> ```sql
> -- 잘못된 예: NOT NULL이 사라진다
> ALTER TABLE students MODIFY name VARCHAR(100);
> ```

`MODIFY`로 기본값을 붙일 수도 있습니다.

```sql
ALTER TABLE students MODIFY grade INT DEFAULT 1;
```

### 컬럼 이름과 타입을 함께 변경 (CHANGE)

```sql
ALTER TABLE students CHANGE class_name major VARCHAR(100);
```

`CHANGE`는 **옛 이름, 새 이름, 새 타입**을 모두 적습니다. 이름만 바꾸고 싶다면 MySQL 8.0의 `RENAME COLUMN`이 더 간단합니다.

```sql
ALTER TABLE students RENAME COLUMN student_code TO code;
```

| 명령 | 이름 변경 | 타입 변경 | 문법 |
|---|---|---|---|
| `MODIFY` | ✗ | ✓ | `MODIFY 컬럼 새타입` |
| `CHANGE` | ✓ | ✓ | `CHANGE 옛이름 새이름 새타입` |
| `RENAME COLUMN` | ✓ | ✗ | `RENAME COLUMN 옛이름 TO 새이름` |

### 컬럼 삭제 (DROP COLUMN)

```sql
ALTER TABLE students DROP COLUMN phone;
```

**데이터도 함께 사라집니다.** 삭제 전에 `SELECT`로 값을 확인하고, 필요한 값은 백업하거나 다른 컬럼으로 옮겨 두세요.

### 테이블 이름 변경 (RENAME TO)

```sql
ALTER TABLE students RENAME TO students_old;
```

```sql
RENAME TABLE students_old TO students;   -- 이것도 가능
```

### 제약 추가·삭제

```sql
ALTER TABLE students ADD CONSTRAINT uq_students_code UNIQUE (code);
ALTER TABLE students DROP INDEX uq_students_code;              -- UNIQUE는 인덱스로 지운다
ALTER TABLE students_strict DROP CONSTRAINT ck_students_score;  -- CHECK는 이름으로 지운다
```

`UNIQUE`는 내부적으로 인덱스라서 `DROP INDEX`로 지웁니다(이야기는 11편 INDEX에서 이어집니다).

---

## 6. ALTER TABLE 주의사항

| 주의 | 설명 |
|---|---|
| 운영 중인 큰 테이블 | 컬럼 타입 변경은 테이블을 다시 쓰는 작업이라 오래 걸리고 잠금이 생길 수 있습니다 |
| `MODIFY`의 제약 | 적지 않은 제약은 사라집니다 |
| `DROP COLUMN` | 데이터가 함께 사라집니다 |
| `NOT NULL` 추가 | 기존 행에 채울 값이 필요합니다 |
| 백업 | 구조 변경 전에는 `mysqldump`로 백업합니다(12편) |

> 💡 실습에서는 `ALTER TABLE`을 몇 번이고 되돌릴 수 있지만, 운영 DB에서는 **실행 전에 `SHOW CREATE TABLE`로 현재 정의를 저장**해 두는 습관이 좋습니다. 되돌릴 때 그대로 다시 실행하면 원래 구조로 돌아갑니다.

---

## 7. 오늘 실습 전체 코드

```sql
USE school;
DROP TABLE IF EXISTS students;
CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  email      VARCHAR(100) UNIQUE,
  grade      INT DEFAULT 1,
  score      INT CHECK (score BETWEEN 0 AND 100),
  class_name VARCHAR(50) DEFAULT '미정',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO students (name, email) VALUES ('김부장', 'kim@example.com');
INSERT INTO students (name, email, score) VALUES ('김코딩', 'coding@example.com', 82);

-- 중복 이메일 → ERROR 1062
INSERT INTO students (name, email) VALUES ('중복', 'kim@example.com');

-- 점수 범위 초과 → ERROR 3819
INSERT INTO students (name, email, score) VALUES ('범위초과', 'over@example.com', 120);

ALTER TABLE students ADD phone VARCHAR(20) AFTER name;
ALTER TABLE students MODIFY name VARCHAR(100) NOT NULL;
ALTER TABLE students CHANGE class_name major VARCHAR(100);
ALTER TABLE students RENAME COLUMN phone TO mobile;
ALTER TABLE students DROP COLUMN mobile;
ALTER TABLE students RENAME TO students_old;
RENAME TABLE students_old TO students;

SHOW CREATE TABLE students\G
SELECT * FROM students;
```

---

## 마무리

- `PRIMARY KEY`는 행을 유일하게 식별하며 중복·NULL을 모두 막는다.
- `AUTO_INCREMENT`는 번호를 자동 발급하고, 삭제된 번호를 재사용하지 않는다.
- `UNIQUE`는 중복만 막고 **NULL은 여러 개 허용**한다. 필수라면 `NOT NULL UNIQUE`.
- `DEFAULT`는 값을 생략할 때만 적용되고, `NOT NULL`을 대신하지 못한다.
- `CHECK`는 값의 범위를 DB가 강제한다(MySQL 8.0.16+). 제약에는 이름을 붙이자.
- 구조 변경은 `ALTER TABLE` — `ADD`, `MODIFY`, `CHANGE`, `RENAME`, `DROP`. `MODIFY`는 제약을 통째로 다시 쓴다.

다음 편에서는 드디어 **테이블 두 개를 연결**합니다. `FOREIGN KEY`로 관계를 맺고, `JOIN`으로 학생 명단과 성적표를 한 화면에 붙여 보는 실습을 합니다. "왜 테이블을 나누는가"에 대한 답이 여기 있습니다.

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 6편 GROUP BY와 HAVING](/database/sql-practice-06-group-by-having/) · **7편 · 키와 제약조건** · [시리즈 전체 보기](/categories/#database) · [8편 외래키와 JOIN →](/database/sql-practice-08-foreign-key-join/)
