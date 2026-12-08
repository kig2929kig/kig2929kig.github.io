---
layout: single
title: "[SQL 실습 #15] MySQL 테이블 관계 기초 | FOREIGN KEY 알아보기"
excerpt: "학생 명단과 성적표를 따로 두는 이유, PRIMARY KEY와 FOREIGN KEY의 차이, 부모·자식 테이블, 존재하지 않는 학생 번호가 막히는 원리, ON DELETE CASCADE와 SET NULL까지 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
redirect_from:
  - "/database/sql-practice-08-foreign-key-join/"
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 14편 ALTER TABLE](/database/sql-practice-14-alter-table/) · **15편 · 테이블 관계 FOREIGN KEY** · [시리즈 전체 보기](/categories/#database) · [16편 JOIN 기초 →](/database/sql-practice-16-join-basics/)

![FOREIGN KEY를 설명하는 김부장 표지](/assets/images/sql-practice/15-poster.jpg)

*"FOREIGN KEY는 서류철과 서류철을 연결하는 끈입니다. 학생 명단의 번호표와 성적표의 학생 번호를 연결해 주는 겁니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 `ALTER TABLE`로 테이블 구조를 수정하는 방법을 배웠습니다.

```sql
ALTER TABLE students ADD email VARCHAR(100);
```

이제 우리는 테이블 하나를 만들고 다루는 기본 방법을 꽤 많이 배웠습니다. 그런데 실제 데이터베이스에서는 테이블 하나만 사용하는 경우보다 **여러 테이블을 연결해서 사용하는 경우가 훨씬 많습니다.**

학교 데이터를 생각해 보겠습니다.

```text
학생 정보 → students 테이블
성적 정보 → scores 테이블
```

학생 정보와 성적 정보를 하나의 테이블에 모두 넣을 수도 있습니다. 하지만 학생 이름, 학년, 학과, 과목, 점수, 입력일 등을 계속 한 테이블에 넣다 보면 데이터가 복잡해지고 중복도 많아집니다. 그래서 보통은 역할에 따라 테이블을 나누고, 나눈 테이블을 서로 연결합니다. 이때 사용하는 것이 바로 **FOREIGN KEY, 외래키**입니다.

---

## 오늘의 목표

1. 테이블 관계가 무엇인지 이해하기
2. `PRIMARY KEY`와 `FOREIGN KEY`의 차이 알기
3. `students` 테이블과 `scores` 테이블 만들기
4. `FOREIGN KEY`로 두 테이블 연결하기
5. 존재하지 않는 학생 번호로 성적을 넣으면 어떻게 되는지 확인하기
6. 부모 테이블과 자식 테이블 개념 이해하기
7. `ON DELETE` 옵션 맛보기
8. `FOREIGN KEY` 사용 시 자주 발생하는 실수 정리하기

> **FOREIGN KEY는 다른 테이블의 PRIMARY KEY를 참조해서 테이블 사이의 관계를 만들어 주는 키입니다.**

---

## 1. 왜 테이블을 나눌까?

학생 데이터를 하나의 테이블에 모두 넣는다고 생각해 보겠습니다.

| 학생이름 | 학년 | 학과 | 과목 | 점수 |
|---|---|---:|---|---:|
| 김부장 | 3 | 컴퓨터과 | SQL | 85 |
| 김부장 | 3 | 컴퓨터과 | Java | 90 |
| 김부장 | 3 | 컴퓨터과 | Linux | 88 |

같은 학생 정보가 계속 반복됩니다. 김부장이 과목을 5개 듣는다면 이름·학년·학과가 5번 반복됩니다.

그래서 역할에 따라 나눕니다.

| 테이블 | 저장하는 것 |
|---|---|
| `students` | 학생의 기본 정보 |
| `scores` | 학생의 과목별 점수 |

이렇게 하면 학생 정보는 `students`에 한 번만 저장하고, 성적은 `scores`에 여러 개 저장할 수 있습니다.

김부장식으로 말하면 이렇습니다.

> **"학생 명단은 학생 명단대로, 성적표는 성적표대로 따로 보관하는 겁니다."**

---

## 2. PRIMARY KEY와 FOREIGN KEY

지난 글에서 `PRIMARY KEY`를 배웠습니다.

```sql
id INT AUTO_INCREMENT PRIMARY KEY
```

`PRIMARY KEY`는 한 테이블에서 각 행을 구분하는 고유한 값입니다. `students`에서 `id`는 학생 한 명을 구분하는 번호입니다.

`scores`에도 학생 번호가 필요합니다. 어떤 학생의 성적인지 알아야 하기 때문입니다. 이때 `scores.student_id`가 `students.id`를 가리키게 만듭니다.

| 키 | 역할 |
|---|---|
| `PRIMARY KEY` | 자기 테이블에서 행을 구분하는 대표 번호 |
| `FOREIGN KEY` | 다른 테이블의 대표 번호를 참조하는 연결 번호 |

---

## 3. 부모 테이블과 자식 테이블

| 테이블 | 역할 | 이유 |
|---|---|---|
| `students` | **부모 테이블** | `id`를 자식이 참조함 |
| `scores` | **자식 테이블** | `student_id`가 `students.id`를 참조함 |

```text
students.id
     ↑
scores.student_id
```

성적 데이터는 반드시 실제 존재하는 학생과 연결되어야 합니다. 학생 명단에 없는 학생 번호로 성적을 입력하면 안 됩니다.

김부장식으로 말하면 이렇습니다.

> **"학생 명단에 없는 학생의 성적표가 있으면 이상하겠죠. FOREIGN KEY는 그런 이상한 성적표가 들어오지 못하게 막아줍니다."**

---

## 4. 실습 테이블 만들기

> ⚠️ 외래키 관계가 있는 테이블은 보통 **자식 테이블을 먼저 삭제**해야 합니다.

```sql
USE school;

DROP TABLE IF EXISTS scores;
DROP TABLE IF EXISTS students;
```

부모 테이블인 `students`를 먼저 만듭니다.

```sql
CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

그다음 자식 테이블인 `scores`를 만듭니다.

```sql
CREATE TABLE scores (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  subject    VARCHAR(50) NOT NULL,
  score      INT CHECK (score BETWEEN 0 AND 100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (student_id) REFERENCES students(id)
);
```

가장 중요한 부분은 이 문장입니다.

```sql
FOREIGN KEY (student_id) REFERENCES students(id)
```

> scores 테이블의 student_id는 students 테이블의 id를 참조한다.

즉, `scores.student_id`에는 `students.id`에 실제로 존재하는 값만 들어갈 수 있습니다.

---

## 5. 테이블 구조 확인하기

```sql
SHOW TABLES;
DESC students;
DESC scores;
```

```text
+------------------+
| Tables_in_school |
+------------------+
| scores           |
| students         |
+------------------+
```

`scores`에는 `student_id` 컬럼이 있습니다. 이 컬럼이 `students.id`와 연결됩니다.

```sql
SHOW CREATE TABLE scores;
```

`SHOW CREATE TABLE`을 실행하면 `CONSTRAINT ... FOREIGN KEY ... REFERENCES ...` 문장이 그대로 보입니다. `DESC`에는 외래키가 잘 드러나지 않으므로, 관계를 확인할 때는 `SHOW CREATE TABLE`이 더 확실합니다.

---

## 6. 학생 데이터 입력하기

먼저 부모 테이블인 `students`에 학생 데이터를 넣습니다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과'),
       ('혼이', 1, '영혼반'),
       ('라즈베리', 2, '임베디드반');

SELECT id, name, grade, class_name FROM students;
```

현재 존재하는 학생 번호는 1, 2, 3입니다.

![학생 데이터 입력 결과](/assets/images/sql-practice/15-fk-insert.png)

*학생 번호 1~3이 부여되었습니다. 이 번호가 성적표에서 참조할 값입니다.*

---

## 7. 성적 데이터 입력하기

```sql
INSERT INTO scores (student_id, subject, score)
VALUES (1, 'SQL',    85),
       (1, 'Linux',  90),
       (2, 'SQL',    95),
       (3, 'Python', 88);

SELECT id, student_id, subject, score FROM scores;
```

![scores 테이블에 입력된 성적](/assets/images/sql-practice/15-fk-scores.png)

*scores에는 이름이 없고 student_id만 있습니다. 이 번호로 학생을 찾습니다.*

`student_id = 1`은 `students.id` 1번 학생, 즉 김부장입니다. `scores`만 보면 이름은 없지만, `student_id`를 통해 어떤 학생의 성적인지 연결할 수 있습니다.

---

## 8. 존재하지 않는 학생 번호를 넣으면?

`students`에 `id`가 999인 학생이 없는데 아래처럼 입력하면 어떻게 될까요?

```sql
INSERT INTO scores (student_id, subject, score)
VALUES (999, 'SQL', 100);
```

```text
ERROR 1452 (23000): Cannot add or update a child row:
a foreign key constraint fails
```

> scores.student_id에 999를 넣으려고 했지만, students.id에 999번 학생이 없어서 입력할 수 없다.

이것이 `FOREIGN KEY`의 중요한 역할입니다. 잘못 연결된 데이터가 들어오지 못하게 막아줍니다.

김부장식으로 말하면 이렇습니다.

> **"학생 명단에 없는 학생의 성적표는 접수할 수 없습니다."**

---

## 9. 부모 데이터를 삭제하면 어떻게 될까?

`students`에서 `id`가 1인 김부장을 삭제하려고 합니다. 먼저 김부장의 성적이 있는지 확인합니다.

```sql
SELECT * FROM scores WHERE student_id = 1;
```

김부장의 성적이 있습니다(SQL 85, Linux 90). 이 상태에서 학생 데이터를 삭제하면,

```sql
DELETE FROM students WHERE id = 1;
```

```text
ERROR 1451 (23000): Cannot delete or update a parent row:
a foreign key constraint fails
```

> scores에서 student_id = 1인 성적 데이터가 students.id = 1을 참조하고 있기 때문에 부모 데이터를 삭제할 수 없다.

김부장식으로 말하면 이렇습니다.

> **"성적표가 남아 있는데 학생 명단만 지우면, 성적표가 누구 것인지 알 수 없게 됩니다."**

---

## 10. 자식 데이터 먼저 삭제하기

부모 데이터를 삭제하려면 먼저 자식 데이터를 정리해야 합니다.

```sql
DELETE FROM scores WHERE student_id = 1;
DELETE FROM students WHERE id = 1;

SELECT id, name, grade, class_name FROM students;
SELECT id, student_id, subject, score FROM scores;
```

> 자식 테이블 데이터가 부모 테이블을 참조 중이면 부모 데이터를 먼저 삭제하기 어렵다.
> 삭제하려면 보통 자식 데이터부터 삭제한다.

---

## 11. ON DELETE CASCADE란?

매번 자식 데이터를 먼저 삭제하는 것이 번거로울 수 있습니다. 그래서 외래키를 만들 때 삭제 규칙을 정할 수 있습니다. 대표적인 옵션이 `ON DELETE CASCADE`입니다.

> 부모 데이터가 삭제되면 그 부모를 참조하는 자식 데이터도 함께 삭제한다.

```sql
DROP TABLE IF EXISTS scores;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50)
);

CREATE TABLE scores (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  subject    VARCHAR(50) NOT NULL,
  score      INT CHECK (score BETWEEN 0 AND 100),
  FOREIGN KEY (student_id) REFERENCES students(id)
    ON DELETE CASCADE
);

INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과'),
       ('혼이', 1, '영혼반');

INSERT INTO scores (student_id, subject, score)
VALUES (1, 'SQL', 85),
       (1, 'Linux', 90),
       (2, 'SQL', 95);

DELETE FROM students WHERE id = 1;

SELECT * FROM scores;
```

김부장의 성적 데이터도 함께 삭제되었다면 `ON DELETE CASCADE`가 적용된 것입니다.

김부장식으로 말하면 이렇습니다.

> **"학생 명단에서 빠지면, 그 학생의 성적표도 함께 정리되는 방식입니다."**

> ⚠️ `CASCADE`는 편리하지만 무섭습니다. 부모 한 행을 지웠는데 자식 수백 행이 함께 사라질 수 있습니다. 실무에서는 기본값(`RESTRICT`)을 두고, 정말 함께 지워야 하는 관계에만 `CASCADE`를 씁니다.

---

## 12. ON DELETE SET NULL 맛보기

또 다른 방식으로 `ON DELETE SET NULL`이 있습니다.

> 부모 데이터가 삭제되면 자식 테이블의 외래키 값을 NULL로 바꾼다.

이 방식을 사용하려면 자식 테이블의 외래키 컬럼이 NULL을 허용해야 합니다.

```sql
CREATE TABLE scores (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT,
  subject    VARCHAR(50) NOT NULL,
  score      INT CHECK (score BETWEEN 0 AND 100),
  FOREIGN KEY (student_id) REFERENCES students(id)
    ON DELETE SET NULL
);
```

`student_id INT`에 `NOT NULL`을 쓰지 않았습니다. 부모 학생이 삭제되면 `scores.student_id`가 NULL이 되어야 하기 때문입니다.

| 옵션 | 부모 삭제 시 자식 |
|---|---|
| `ON DELETE CASCADE` | 자식 데이터도 함께 삭제 |
| `ON DELETE SET NULL` | 자식의 외래키 값을 NULL로 변경 |
| 기본(`RESTRICT`) | 삭제 거부 |

---

## 13. 테이블 관계를 그림처럼 생각하기

![students와 scores의 외래키 관계도](/assets/images/sql-practice/15-erd.png)

*`scores.student_id`가 `students.id`를 바라보고 있습니다. 그래서 `scores.student_id`에는 `students.id`에 존재하는 값만 들어갈 수 있습니다.*

이 관계 덕분에 데이터가 더 안전해집니다.

---

## 14. FOREIGN KEY와 JOIN의 관계

"scores에는 student_id만 있는데, 학생 이름까지 같이 보려면 어떻게 하지?"라는 생각이 들 수 있습니다.

```sql
SELECT * FROM scores;
```

결과에는 학생 이름이 아니라 `student_id`만 나옵니다. 이 `student_id`를 이용해 `students`의 이름과 연결해 보여주는 문법이 바로 **JOIN**입니다.

```sql
SELECT students.name, scores.subject, scores.score
FROM students
JOIN scores ON students.id = scores.student_id;
```

| 개념 | 역할 |
|---|---|
| `FOREIGN KEY` | 테이블 사이의 관계를 안전하게 유지하는 규칙 |
| `JOIN` | 관계가 있는 테이블을 연결해서 함께 조회하는 방법 |

김부장식으로 말하면 이렇습니다.

> **"FOREIGN KEY가 서류철 사이를 묶어두는 끈이라면, JOIN은 묶인 서류철을 펼쳐서 한 번에 보는 방법입니다."**

---

## 15. FOREIGN KEY 사용 시 자주 발생하는 실수

| 실수 | 설명 | 해결 |
|---|---|---|
| 자식 테이블을 먼저 만들기 | 참조 대상이 없어 오류 | 부모 → 자식 순서 |
| 없는 부모 키 입력 | `ERROR 1452` | 부모 데이터 먼저 확인 |
| 부모 데이터 먼저 삭제 | `ERROR 1451` | 자식 먼저 삭제 또는 CASCADE |
| 타입 불일치 | `INT` ↔ `VARCHAR` | 같은 타입으로 맞추기 |
| 테이블 삭제 순서 | 부모 먼저 삭제 시 오류 | 자식 → 부모 순서 |

```sql
-- 잘못된 흐름: students가 없는데 scores부터 만들기
CREATE TABLE scores (
  student_id INT,
  FOREIGN KEY (student_id) REFERENCES students(id)
);
```

> 💡 `FOREIGN KEY`를 걸려면 참조 대상 컬럼에 인덱스가 있어야 합니다. `PRIMARY KEY`에는 자동으로 인덱스가 생기므로 `students.id`는 문제없습니다. 참조 대상이 `UNIQUE`가 아닌 일반 컬럼이면 오류가 날 수 있습니다.

---

## 16. 오늘 실습 코드 전체 정리

> ⚠️ 아래 코드 중 일부는 **일부러 오류를 확인하는 코드**입니다.

```sql
USE school;

DROP TABLE IF EXISTS scores;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  grade INT,
  class_name VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE scores (
  id INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  subject VARCHAR(50) NOT NULL,
  score INT CHECK (score BETWEEN 0 AND 100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (student_id) REFERENCES students(id)
);

SHOW TABLES;
DESC students;
DESC scores;
SHOW CREATE TABLE scores;

INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과'),
       ('혼이', 1, '영혼반'),
       ('라즈베리', 2, '임베디드반');

INSERT INTO scores (student_id, subject, score)
VALUES (1, 'SQL', 85),
       (1, 'Linux', 90),
       (2, 'SQL', 95),
       (3, 'Python', 88);

SELECT id, student_id, subject, score FROM scores;

-- 존재하지 않는 학생 번호: 오류
INSERT INTO scores (student_id, subject, score) VALUES (999, 'SQL', 100);

-- 부모 데이터 삭제: 오류
DELETE FROM students WHERE id = 1;

-- 자식 먼저 삭제 후 부모 삭제
DELETE FROM scores WHERE student_id = 1;
DELETE FROM students WHERE id = 1;

-- ON DELETE CASCADE 실습
DROP TABLE IF EXISTS scores;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  grade INT,
  class_name VARCHAR(50)
);

CREATE TABLE scores (
  id INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  subject VARCHAR(50) NOT NULL,
  score INT CHECK (score BETWEEN 0 AND 100),
  FOREIGN KEY (student_id) REFERENCES students(id) ON DELETE CASCADE
);

INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과'), ('혼이', 1, '영혼반');

INSERT INTO scores (student_id, subject, score)
VALUES (1, 'SQL', 85), (1, 'Linux', 90), (2, 'SQL', 95);

DELETE FROM students WHERE id = 1;
SELECT * FROM scores;

-- JOIN 맛보기
SELECT students.name, scores.subject, scores.score
FROM students
JOIN scores ON students.id = scores.student_id;
```

---

## 김부장의 정리

- `FOREIGN KEY`는 다른 테이블의 `PRIMARY KEY`를 참조하는 키다.
- `PRIMARY KEY`는 자기 테이블의 대표 번호, `FOREIGN KEY`는 다른 테이블과 연결하는 번호다.
- 참조되는 테이블이 부모, 참조하는 테이블이 자식이다.
- 자식에는 부모에 존재하는 값만 넣을 수 있다.
- 자식이 참조 중인 부모 데이터는 함부로 삭제할 수 없다.
- `ON DELETE CASCADE`는 부모 삭제 시 자식도 삭제, `ON DELETE SET NULL`은 자식의 외래키를 NULL로 바꾼다.
- `FOREIGN KEY`는 테이블 관계를 안전하게 유지하는 규칙이다.

김부장식으로 다시 정리하면 이렇습니다.

> **PRIMARY KEY는 학생 명단의 번호표, FOREIGN KEY는 성적표에 적힌 학생 번호입니다. 두 번호가 연결되어야 성적표가 누구 것인지 알 수 있습니다.**

---

## 마무리

오늘은 `students`와 `scores`를 `FOREIGN KEY`로 연결해 보았습니다. 핵심 문장은 이것이었습니다.

```sql
FOREIGN KEY (student_id) REFERENCES students(id)
```

이 문장 하나로 `scores.student_id`는 `students.id`에 존재하는 값만 참조할 수 있게 됩니다. 그래서 존재하지 않는 학생 번호로 성적을 입력하면 오류가 납니다.

이런 오류는 불편해 보일 수 있지만, 사실은 **데이터베이스가 잘못된 데이터를 막아주는 것**입니다. 데이터베이스는 단순히 데이터를 저장하는 공간이 아닙니다. 데이터 사이의 관계를 지키고, 잘못된 연결을 막고, 나중에 안전하게 조회할 수 있도록 도와주는 구조입니다.

김부장도 오늘은 학생 명단과 성적표를 번갈아 보며 말합니다.

> "아… 성적표만 따로 있으면 안 되는구나. 누구 성적인지 연결되어 있어야 진짜 데이터구나."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 14편 ALTER TABLE](/database/sql-practice-14-alter-table/) · **15편 · 테이블 관계 FOREIGN KEY** · [시리즈 전체 보기](/categories/#database) · [16편 JOIN 기초 →](/database/sql-practice-16-join-basics/)

**다음 시간 예고** — [SQL 실습 #16] MySQL JOIN 기초. 학생 번호만 보이는 성적표가 아니라, 학생 이름·과목·점수를 한 번에 보여주는 방법을 실습합니다.
