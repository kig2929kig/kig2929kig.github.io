---
layout: single
title: "[SQL 실습 #08] FOREIGN KEY와 JOIN: 두 테이블을 연결해서 조회하기"
excerpt: "테이블을 나눠 저장하는 이유부터 FOREIGN KEY로 관계를 맺는 법, INNER JOIN·LEFT JOIN으로 학생 명단과 성적표를 한 화면에 붙이는 법까지. 조인 조건을 빼먹었을 때 벌어지는 일도 확인합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
---

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 7편 키와 제약조건](/database/sql-practice-07-primary-key-constraints-alter/) · **8편 · 외래키와 JOIN** · [시리즈 전체 보기](/categories/#database) · [9편 3개 테이블 JOIN →](/database/sql-practice-09-three-table-join/)

지금까지는 테이블 하나만 다뤘습니다. 그런데 현실의 데이터는 대부분 **나눠서 저장**합니다. 학생 정보와 성적을 한 표에 몰아넣으면 같은 학생의 이름·학년·학과가 성적마다 반복되고, 학과명을 바꿀 때 여러 행을 고쳐야 하며, 한 곳만 틀리면 데이터가 서로 어긋납니다.

그래서 **학생은 `students`에, 성적은 `scores`에** 따로 두고, 성적표에는 "누구의 성적인지"만 번호로 적습니다. 이때 두 표를 연결해 주는 장치가 `FOREIGN KEY`(외래키)이고, 연결해서 조회하는 명령이 `JOIN`입니다.

---

## 1. 왜 테이블을 나눌까

학생과 성적을 한 표에 넣으면 이렇게 됩니다.

| name | grade | class_name | subject | score |
|---|---|---:|---|---:|
| 김부장 | 3 | 컴퓨터과 | SQL | 85 |
| 김부장 | 3 | 컴퓨터과 | Linux | 90 |
| 김부장 | 3 | 컴퓨터과 | Python | 88 |

문제가 보입니다.

1. **중복** — 김부장의 학년·학과가 과목 수만큼 반복됩니다.
2. **불일치 위험** — 어느 한 행의 학과만 `컴퓨토과`로 오타가 나도 DB는 모릅니다.
3. **수정 비용** — 학과명이 바뀌면 관련 행을 전부 고쳐야 합니다.

나누면 이렇게 됩니다.

```text
students (학생)                 scores (성적)
id | name  | grade | class      id | student_id | subject | score
1  | 김부장 | 3     | 컴퓨터과    1  | 1          | SQL     | 85
2  | 혼이   | 1     | 영혼반      2  | 1          | Linux   | 90
```

`scores.student_id`가 `students.id`를 가리킵니다. **이 연결 고리가 외래키**입니다.

---

## 2. FOREIGN KEY: 참조 무결성

```sql
USE school;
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
);
```

`FOREIGN KEY (student_id) REFERENCES students(id)`의 뜻은 하나입니다.

> **`scores.student_id`에는 `students.id`에 실제로 존재하는 값만 넣을 수 있다.**

이 규칙을 **참조 무결성**이라고 합니다. 덕분에 "존재하지 않는 학생의 성적" 같은 유령 데이터가 생기지 않습니다.

![students.id를 scores.student_id가 참조하는 관계를 그린 그림](/assets/images/sql-practice/08-foreign-key-diagram.png)

*외래키를 그림으로 그리면 이렇습니다. 위쪽 `students` 테이블의 기본키 `id`(1번 김부장, 2번 혼이)를 아래 `scores` 테이블의 `student_id`가 화살표로 가리킵니다. 그래서 `student_id`에 1이나 2는 넣을 수 있지만, **존재하지 않는 3번은 넣을 수 없습니다.** 맨 아래 `다음은 불가능합니다`가 바로 그 이유입니다.*

```sql
INSERT INTO scores (student_id, subject, score) VALUES (99, 'SQL', 90);
```

```text
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails
(`school`.`scores`, CONSTRAINT `scores_ibfk_1` FOREIGN KEY (`student_id`)
REFERENCES `students` (`id`))
```

### 부모와 자식, 생성·삭제 순서

| 역할 | 테이블 | 이유 |
|---|---|---|
| 부모(parent) | `students` | 참조당하는 쪽 |
| 자식(child) | `scores` | 참조하는 쪽 |

- **만들 때**: 부모 → 자식
- **지울 때**: 자식 → 부모

부모를 먼저 지우려 하면 오류가 납니다.

```sql
DROP TABLE students;
```

```text
ERROR 3730 (HY000): Cannot drop table 'students' referenced by a foreign key
constraint 'scores_ibfk_1' on table 'scores'.
```

```sql
DROP TABLE IF EXISTS scores;      -- 자식 먼저
DROP TABLE IF EXISTS students;    -- 그다음 부모
```

---

## 3. ON DELETE: 부모가 지워지면 자식은?

부모 행이 삭제될 때 자식 행을 어떻게 할지 정할 수 있습니다.

| 옵션 | 동작 | 비유 |
|---|---|---|
| `RESTRICT` / `NO ACTION`(기본) | 자식이 있으면 삭제 거부 | "성적표가 남아 있어 퇴학 불가" |
| `CASCADE` | 자식도 함께 삭제 | "학생이 사라지면 성적표도 정리" |
| `SET NULL` | 자식의 외래키를 NULL로 | "학생이 사라지면 '익명' 성적만 남김" |

```sql
DROP TABLE IF EXISTS scores;
CREATE TABLE scores (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT,
  subject    VARCHAR(50) NOT NULL,
  score      INT,
  FOREIGN KEY (student_id) REFERENCES students(id)
    ON DELETE CASCADE
);
```

`SET NULL`을 쓰려면 **외래키 컬럼이 NULL을 허용**해야 합니다(`NOT NULL`을 빼야 함).

> ⚠️ `CASCADE`는 편리하지만 무섭습니다. 부모 한 행을 지웠는데 자식 수백 행이 함께 사라질 수 있습니다. 실무에서는 기본값(`RESTRICT`)을 두고, 정말 함께 지워야 하는 관계에만 `CASCADE`를 씁니다.

---

## 4. 데이터 준비

```sql
DROP TABLE IF EXISTS scores;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50)
);
INSERT INTO students (name, grade, class_name) VALUES
 ('김부장', 3, '컴퓨터과'),
 ('혼이', 1, '영혼반'),
 ('라즈베리', 2, '임베디드반'),
 ('리눅스', 3, '서버반'),
 ('파이썬', 1, '프로그래밍반');

CREATE TABLE scores (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  subject    VARCHAR(50) NOT NULL,
  score      INT CHECK (score BETWEEN 0 AND 100),
  FOREIGN KEY (student_id) REFERENCES students(id)
);
INSERT INTO scores (student_id, subject, score) VALUES
 (1, 'SQL', 85), (1, 'Linux', 90), (1, 'Python', 88),
 (2, 'SQL', 95), (2, 'Java', 92),
 (3, 'Python', 88),
 (4, 'Linux', 92), (4, 'SQL', 80);
```

`파이썬` 학생은 일부러 성적을 넣지 않았습니다. `LEFT JOIN`을 설명할 때 쓰입니다.

---

## 5. INNER JOIN: 양쪽에 있는 것만

`scores` 테이블만 보면 이름이 없습니다. 학생 번호만 덩그러니 있지요.

![학생 번호만 보이는 scores 테이블](/assets/images/sql-practice/08-scores-only-ids.png)

*`scores` 테이블을 조회한 화면입니다. `student_id`가 1, 1, 2, 3으로 되어 있지만 이것이 누구인지는 이 표 안에 없습니다. `students`로 가서 1번・2번을 찾아보아야 이름을 알 수 있습니다. **JOIN은 이 번거로운 과정을 한 번에 해결하는 도구**입니다.*

```sql
SELECT s.name, sc.subject, sc.score
FROM students AS s
INNER JOIN scores AS sc
  ON s.id = sc.student_id;
```

| name | subject | score |
|---|---|---:|
| 김부장 | SQL | 85 |
| 김부장 | Linux | 90 |
| 김부장 | Python | 88 |
| 혼이 | SQL | 95 |
| 혼이 | Java | 92 |
| 라즈베리 | Python | 88 |
| 리눅스 | Linux | 92 |
| 리눅스 | SQL | 80 |

문법을 뜯어보면 이렇습니다.

| 부분 | 의미 |
|---|---|
| `FROM students AS s` | 학생 표에 `s`라는 별명 |
| `INNER JOIN scores AS sc` | 성적 표를 옆에 붙임 |
| `ON s.id = sc.student_id` | **붙이는 기준**(학생 번호 = 성적의 학생 번호) |
| `SELECT s.name, …` | 두 표의 컬럼을 자유롭게 골라 씀 |

`INNER JOIN`은 **양쪽 조건이 맞는 행만** 남깁니다. 그래서 성적이 없는 `파이썬` 학생은 결과에 나오지 않습니다. 8행이 나온 이유는 성적이 8건이기 때문입니다.

### 별명(alias)은 거의 필수

두 표에 모두 `id`가 있습니다. 별명 없이 `id`라고 쓰면 MySQL이 어느 표의 것인지 몰라 오류를 냅니다.

```sql
SELECT id, name, subject
FROM students JOIN scores ON students.id = scores.student_id;
```

```sql
-- 별명을 쓰면 짧고 명확합니다
SELECT s.name, sc.subject
FROM students AS s JOIN scores AS sc ON s.id = sc.student_id;
```

```text
ERROR 1052 (23000): Column 'id' in field list is ambiguous
```

### WHERE·ORDER BY와 함께

`JOIN`으로 붙인 뒤에는 한 표처럼 `WHERE`, `ORDER BY`, `GROUP BY`를 모두 쓸 수 있습니다.

```sql
SELECT s.name, sc.subject, sc.score
FROM students AS s
JOIN scores AS sc ON s.id = sc.student_id
WHERE s.grade = 3
ORDER BY sc.score DESC;
```

| name | subject | score |
|---|---|---:|
| 리눅스 | Linux | 92 |
| 김부장 | Linux | 90 |
| 김부장 | Python | 88 |
| 김부장 | SQL | 85 |
| 리눅스 | SQL | 80 |

학생별 평균도 이렇게 구합니다.

```sql
SELECT s.name AS 학생, ROUND(AVG(sc.score), 1) AS 평균
FROM students AS s
JOIN scores AS sc ON s.id = sc.student_id
GROUP BY s.id, s.name
ORDER BY 평균 DESC;
```

| 학생 | 평균 |
|---|---:|
| 혼이 | 93.5 |
| 라즈베리 | 88.0 |
| 김부장 | 87.7 |
| 리눅스 | 86.0 |

`GROUP BY`에 `s.id`를 넣은 이유는 6편의 `ONLY_FULL_GROUP_BY` 때문입니다. 기본키로 묶으면 이름도 함께 쓸 수 있습니다(함수적 종속).

---

## 6. LEFT JOIN: 왼쪽은 다 보여 주기

성적이 없는 학생까지 보고 싶다면 `LEFT JOIN`을 씁니다.

```sql
SELECT s.name, sc.subject, sc.score
FROM students AS s
LEFT JOIN scores AS sc ON s.id = sc.student_id
ORDER BY s.id;
```

| name | subject | score |
|---|---|---:|
| 김부장 | SQL | 85 |
| 김부장 | Linux | 90 |
| 김부장 | Python | 88 |
| 혼이 | SQL | 95 |
| 혼이 | Java | 92 |
| 라즈베리 | Python | 88 |
| 리눅스 | Linux | 92 |
| 리눅스 | SQL | 80 |
| 파이썬 | NULL | NULL |

`파이썬`이 나오고, 성적 칸은 NULL입니다. **왼쪽 표(`students`)는 모두 남기고, 오른쪽에 없으면 NULL로 채웁니다.**

![LEFT JOIN에서 성적이 없는 학생이 NULL로 나오는 화면](/assets/images/sql-practice/08-left-join-null.png)

*`LEFT JOIN`을 실행한 화면입니다. 맨 아래 `파이썬` 행이 핵심입니다. `students`에는 있지만 `scores`에는 성적이 한 건도 없어서 `과목`과 `점수`가 `NULL`로 채워졌습니다. `INNER JOIN`이었다면 이 행은 아예 사라졌을 것입니다. 그래서 “아직 성적을 입력하지 않은 학생”을 찾을 때 `LEFT JOIN`을 씁니다.*

이 성질을 이용하면 "성적이 하나도 없는 학생"을 정확히 찾을 수 있습니다.

```sql
SELECT s.name
FROM students AS s
LEFT JOIN scores AS sc ON s.id = sc.student_id
WHERE sc.id IS NULL;
```

| name |
|---|
| 파이썬 |

> 💡 `WHERE sc.student_id IS NULL` 대신 `sc.id IS NULL`을 쓰는 이유는, 외래키 컬럼이 NULL일 수도 있기 때문입니다. **자식 표의 기본키**로 판단하는 것이 정확합니다.

| 종류 | 결과 |
|---|---|
| `INNER JOIN` | 양쪽에 모두 있는 행만 |
| `LEFT JOIN` | 왼쪽 전부 + 오른쪽 일치하는 것(없으면 NULL) |
| `RIGHT JOIN` | 오른쪽 전부 + 왼쪽 일치(없으면 NULL) |
| `CROSS JOIN` | 모든 조합(거의 쓰지 않음) |

`RIGHT JOIN`은 `LEFT JOIN`에서 표 순서만 바꾼 것이라, 실무에서는 `LEFT JOIN`으로 통일하는 편이 읽기 쉽습니다.

---

## 7. JOIN에서 자주 하는 실수

### 1) ON을 빼먹으면?

```sql
SELECT COUNT(*)
FROM students AS s
JOIN scores AS sc;
```

```text
| COUNT(*) |
|---------|
|       40 |
```

학생 5명 × 성적 8건 = **40행**이 나왔습니다. 이것을 **카티션 곱(교차 조인)** 이라고 합니다. 조인 조건이 없으면 모든 조합을 만들고, 그중 필요한 것만 걸러 내지 못합니다. 데이터가 커지면 결과가 폭발합니다.

```sql
-- MySQL에서는 ON 대신 WHERE에 조인 조건을 써도 같은 결과가 나온다
SELECT s.name, sc.subject
FROM students s, scores sc
WHERE s.id = sc.student_id;
```

예전 방식(암시적 조인)입니다. 결과는 같지만 **조인 조건을 빼먹으면 카티션 곱이 되고, 실수인지 의도인지 구분이 안 됩니다.** `JOIN … ON …` 형식을 쓰세요.

### 2) 컬럼 이름이 겹치는데 별명을 안 씀

`ERROR 1052: Column 'id' in field list is ambiguous` — 위에서 본 그대로입니다.

### 3) 조인 방향을 반대로

```sql
-- 잘못된 조인: 학생 번호와 성적 번호를 비교
SELECT s.name, sc.subject
FROM students s JOIN scores sc ON s.id = sc.id;
```

문법은 맞고 결과도 나올 수 있지만, **의미가 완전히 다릅니다.** "김부장(1번)의 1번 성적"과 "혼이(2번)의 2번 성적"을 짝지어 버립니다. `ON`에는 반드시 **외래키 컬럼과 참조 대상 기본키**를 적습니다.

### 4) LEFT JOIN에 WHERE를 잘못 붙임

```sql
-- LEFT JOIN이 INNER JOIN처럼 되어 버리는 예
SELECT s.name, sc.subject
FROM students s LEFT JOIN scores sc ON s.id = sc.student_id
WHERE sc.score >= 90;
```

`WHERE`가 `sc.score >= 90`을 요구하므로, 성적이 NULL인 `파이썬` 행이 걸러집니다. **오른쪽 표에 조건을 걸면 `LEFT JOIN`의 효과가 사라집니다.** 왼쪽 표를 모두 유지하면서 오른쪽 조건을 걸려면 조건을 `ON` 절로 옮깁니다.

```sql
SELECT s.name, sc.subject, sc.score
FROM students s LEFT JOIN scores sc
  ON s.id = sc.student_id AND sc.score >= 90;
```

---

## 8. 오늘 실습 전체 코드

```sql
USE school;
DROP TABLE IF EXISTS scores;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  grade INT,
  class_name VARCHAR(50)
);
INSERT INTO students (name, grade, class_name) VALUES
 ('김부장', 3, '컴퓨터과'), ('혼이', 1, '영혼반'), ('라즈베리', 2, '임베디드반'),
 ('리눅스', 3, '서버반'), ('파이썬', 1, '프로그래밍반');

CREATE TABLE scores (
  id INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  subject VARCHAR(50) NOT NULL,
  score INT CHECK (score BETWEEN 0 AND 100),
  FOREIGN KEY (student_id) REFERENCES students(id)
);
INSERT INTO scores (student_id, subject, score) VALUES
 (1,'SQL',85), (1,'Linux',90), (1,'Python',88),
 (2,'SQL',95), (2,'Java',92), (3,'Python',88),
 (4,'Linux',92), (4,'SQL',80);

SELECT s.name, sc.subject, sc.score
FROM students s JOIN scores sc ON s.id = sc.student_id
ORDER BY s.id, sc.id;

SELECT s.name, sc.subject, sc.score
FROM students s LEFT JOIN scores sc ON s.id = sc.student_id
ORDER BY s.id, sc.id;

SELECT s.name FROM students s
LEFT JOIN scores sc ON s.id = sc.student_id
WHERE sc.id IS NULL;
```

---

## 마무리

- 테이블을 나누면 중복과 불일치가 줄고, 수정 비용이 낮아진다.
- `FOREIGN KEY`는 자식 컬럼이 부모의 실제 값만 참조하도록 강제한다.
- 부모는 먼저 만들고, 자식은 먼저 지운다. `ON DELETE CASCADE`/`SET NULL`로 동작을 정한다.
- `INNER JOIN`은 양쪽에 있는 행만, `LEFT JOIN`은 왼쪽 전부 + 없으면 NULL.
- `ON`을 빼먹으면 카티션 곱이 된다. 별명을 쓰고, 조인 방향을 확인하자.

다음 편에서는 표를 **세 개** 연결합니다. 학생·과목·성적처럼 "가운데 연결 표"가 있는 구조에서 `JOIN`을 두 번 이어 붙이는 법을 다룹니다. 과목명을 따로 관리하는 이유(정규화의 시작)도 함께 봅니다.

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 7편 키와 제약조건](/database/sql-practice-07-primary-key-constraints-alter/) · **8편 · 외래키와 JOIN** · [시리즈 전체 보기](/categories/#database) · [9편 3개 테이블 JOIN →](/database/sql-practice-09-three-table-join/)
