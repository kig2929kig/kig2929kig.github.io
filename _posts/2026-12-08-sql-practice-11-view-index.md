---
layout: single
title: "[SQL 실습 #11] VIEW와 INDEX: 자주 쓰는 조회를 저장하고, 검색을 빠르게 만들기"
excerpt: "복잡한 JOIN 문을 VIEW로 저장해 테이블처럼 쓰는 법과, PRIMARY KEY·UNIQUE가 자동으로 만드는 인덱스, CREATE INDEX와 EXPLAIN으로 효과 확인하기, 인덱스가 안 타는 대표 사례까지 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
---

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 10편 서브쿼리](/database/sql-practice-10-subquery/) · **11편 · VIEW와 INDEX** · [시리즈 전체 보기](/categories/#database) · [12편 트랜잭션과 백업 →](/database/sql-practice-12-transaction-backup/)

9편에서 3개 테이블 JOIN을 배웠습니다. 그런데 그 SQL을 매일 아침 보고서에 쓴다면? 8줄짜리 조인 문을 매번 복사해 붙이는 건 낭비입니다. 이때 **VIEW**로 이름을 붙여 저장합니다.

그리고 데이터가 커지면 "조회는 잘 되는데 점점 느려진다"는 문제가 옵니다. 이때 필요한 것이 **INDEX**입니다. 이번 편에서 두 가지를 함께 봅니다. 하나는 **쓰는 사람의 편의**(VIEW), 다른 하나는 **조회 속도**(INDEX)입니다.

11편부터는 9편의 `students`·`subjects`·`scores` 데이터를 그대로 사용합니다.

```sql
USE school;
DROP VIEW IF EXISTS student_score_view;
DROP TABLE IF EXISTS scores;
DROP TABLE IF EXISTS subjects;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  grade INT,
  class_name VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
INSERT INTO students (name, grade, class_name) VALUES
 ('김부장', 3, '컴퓨터과'), ('혼이', 1, '영혼반'), ('라즈베리', 2, '임베디드반'),
 ('리눅스', 3, '서버반'), ('파이썬', 1, '프로그래밍반');

CREATE TABLE subjects (
  id INT AUTO_INCREMENT PRIMARY KEY,
  subject_name VARCHAR(50) NOT NULL UNIQUE
);
INSERT INTO subjects (subject_name) VALUES ('SQL'), ('Linux'), ('Python'), ('Java');

CREATE TABLE scores (
  id INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  subject_id INT NOT NULL,
  score INT,
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (subject_id) REFERENCES subjects(id)
);
INSERT INTO scores (student_id, subject_id, score) VALUES
 (1,1,85), (1,2,90), (1,3,88), (2,1,95), (2,4,92), (3,3,88), (4,2,92), (4,1,80);
```

---

# 1부. VIEW — 자주 쓰는 SELECT에 이름 붙이기

## 1. VIEW란

VIEW는 **SELECT 문을 저장해 둔 가상의 테이블**입니다. 실제 데이터를 복사해 두는 것이 아니라, "이 이름으로 조회하면 이 SELECT를 실행하라"는 정의만 저장합니다.

```sql
CREATE VIEW student_score_view AS
SELECT s.name        AS 학생,
       sub.subject_name AS 과목,
       sc.score      AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

```text
Query OK, 0 rows affected
```

이제 8줄짜리 조인 대신 이름 하나로 조회합니다.

![VIEW로 만든 student_score_view를 조회한 화면](/assets/images/sql-practice/11-view-select.png)

*`SELECT * FROM student_score_view;` 한 줄로 8행이 나왔습니다. 안에서는 아까 만든 3개 테이블 JOIN이 그대로 실행됐지만, 쓰는 사람은 그 사실을 몰라도 됩니다. **매일 쓰는 복잡한 조회를 이름 하나로 줄여 두는 것**이 VIEW의 목적입니다.*

```sql
SELECT * FROM student_score_view;
```

| 학생 | 과목 | 점수 |
|---|---|---:|
| 김부장 | SQL | 85 |
| 김부장 | Linux | 90 |
| 김부장 | Python | 88 |
| 혼이 | SQL | 95 |
| 혼이 | Java | 92 |
| 라즈베리 | Python | 88 |
| 리눅스 | Linux | 92 |
| 리눅스 | SQL | 80 |

## 2. VIEW와 테이블의 차이

| 항목 | 테이블 | VIEW |
|---|---|---|
| 데이터 저장 | 실제로 저장 | 저장하지 않음(정의만) |
| 디스크 사용 | 데이터 크기만큼 | 정의만(거의 0) |
| 데이터 갱신 | `INSERT`/`UPDATE`/`DELETE` | 제한적(아래 설명) |
| 원본 변경 반영 | — | **자동 반영** |

VIEW의 가장 큰 장점은 **원본이 바뀌면 자동으로 따라간다**는 점입니다. 새 성적을 넣으면 VIEW 조회 결과에도 바로 나타납니다.

```sql
INSERT INTO scores (student_id, subject_id, score) VALUES (5, 3, 91);
SELECT * FROM student_score_view WHERE 학생 = '파이썬';
```

| 학생 | 과목 | 점수 |
|---|---|---:|
| 파이썬 | Python | 91 |

## 3. VIEW에 WHERE·ORDER BY 쓰기

VIEW를 조회할 때도 일반 테이블처럼 조건과 정렬을 붙일 수 있습니다.

```sql
SELECT * FROM student_score_view
WHERE 점수 >= 90
ORDER BY 점수 DESC;
```

| 학생 | 과목 | 점수 |
|---|---|---:|
| 혼이 | SQL | 95 |
| 혼이 | Java | 92 |
| 리눅스 | Linux | 92 |
| 파이썬 | Python | 91 |

`GROUP BY`도 됩니다.

![VIEW에 GROUP BY를 붙여 학생별 평균을 구한 화면](/assets/images/sql-practice/11-view-group-by.png)

*VIEW를 일반 테이블처럼 `GROUP BY`의 재료로 쓴 화면입니다. 원본 테이블에서 직접 조인해도 같은 결과가 나오지만, VIEW를 씌우면 `FROM` 절이 짧아져 진짜 계산(평균)에만 집중할 수 있습니다.*

```sql
SELECT 학생, ROUND(AVG(점수), 1) AS 평균
FROM student_score_view
GROUP BY 학생
ORDER BY 평균 DESC;
```

| 학생 | 평균 |
|---|---:|
| 혼이 | 93.5 |
| 파이썬 | 91.0 |
| 라즈베리 | 88.0 |
| 김부장 | 87.7 |
| 리눅스 | 86.0 |

## 4. VIEW 확인·수정·삭제

```sql
SHOW FULL TABLES WHERE Table_type = 'VIEW';
```

```text
+---------------------+------------+
| Tables_in_school    | Table_type |
+---------------------+------------+
| student_score_view  | VIEW       |
+---------------------+------------+
```

정의를 보고 싶다면 `SHOW CREATE VIEW`를 씁니다.

![SHOW FULL TABLES로 VIEW와 테이블을 구분한 화면](/assets/images/sql-practice/11-show-full-tables.png)

*`SHOW FULL TABLES;`의 `Table_type` 열을 보면 `VIEW`와 `BASE TABLE`이 구분됩니다. 앞에서 만든 `student_score_view`가 `VIEW`, 나머지가 실제 데이터를 가진 `BASE TABLE`입니다. **이름만으로는 테이블과 VIEW가 구분되지 않으니** 이 명령으로 확인하는 습관이 좋습니다.*

```sql
SHOW CREATE VIEW student_score_view\G
```

정의를 바꿀 때는 `CREATE OR REPLACE VIEW`를 씁니다. `DROP` 후 다시 만들 필요가 없습니다.

```sql
CREATE OR REPLACE VIEW student_score_view AS
SELECT s.name AS 학생, sub.subject_name AS 과목, sc.score AS 점수
FROM scores sc
JOIN students s   ON sc.student_id = s.id
JOIN subjects sub ON sc.subject_id = sub.id
WHERE sc.score IS NOT NULL;
```

삭제는 `DROP VIEW`입니다.

```sql
DROP VIEW IF EXISTS student_score_view;
```

## 5. VIEW를 쓸 때 주의할 점

### 1) 성능이 좋아지는 것은 아니다

VIEW는 **편의 기능**이지 성능 기능이 아닙니다. `SELECT * FROM student_score_view`는 결국 안쪽의 JOIN을 실행합니다. "VIEW로 만들었으니 빨라지겠지"는 오해입니다.

### 2) 갱신 가능한 VIEW는 조건이 까다롭다

단순한 VIEW(한 테이블에서 `SELECT`, 집계 없음)는 `UPDATE`도 가능합니다. 하지만 **JOIN·집계·`DISTINCT`·`GROUP BY`가 들어간 VIEW는 읽기 전용**입니다.

```sql
UPDATE student_score_view SET 점수 = 100 WHERE 학생 = '김부장';
```

```text
ERROR 1288 (HY000): The target table student_score_view of the UPDATE is not updatable
```

읽기 전용 VIEW를 고치려면 원본 테이블을 직접 수정해야 합니다. "VIEW는 조회 전용"으로 기억해도 실무에서 크게 문제되지 않습니다.

### 3) VIEW가 VIEW를 참조하면 추적이 어려워진다

여러 단계로 겹치면 문제가 생겼을 때 원인을 찾기 힘듭니다. 한두 단계로 유지하고, 이름에 목적을 드러내세요(`v_student_score` 처럼 `v_` 접두어를 쓰는 팀도 많습니다).

---

# 2부. INDEX — 검색을 빠르게

## 6. 인덱스가 필요한 이유

두꺼운 책에서 "정규화"를 찾는다고 해봅시다.

- **색인이 없을 때**: 1페이지부터 끝까지 넘기며 찾습니다 → **전체 테이블 스캔(Full Scan)**
- **색인이 있을 때**: 뒤쪽 색인에서 쪽수를 찾고 그 페이지만 폅니다 → **인덱스 스캔**

DB도 같습니다. 인덱스가 없으면 조건에 맞는 행을 찾기 위해 **모든 행을 읽습니다.** 100만 건이면 100만 번 비교합니다. 인덱스가 있으면 B-Tree를 따라 몇 번의 비교로 위치를 찾습니다.

## 7. 이미 만들어진 인덱스: PRIMARY KEY와 UNIQUE

인덱스는 우리가 만들지 않아도 자동으로 생기는 것이 있습니다.

```sql
SHOW INDEX FROM subjects;
```

```text
+----------+------------+--------------+--------------+-------------+
| Table    | Non_unique | Key_name     | Seq_in_index | Column_name |
+----------+------------+--------------+--------------+-------------+
| subjects |          0 | PRIMARY      |            1 | id          |
| subjects |          0 | subject_name |            1 | subject_name|
+----------+------------+--------------+--------------+-------------+
```

| Key_name | 어디서 생겼나 |
|---|---|
| `PRIMARY` | 기본키 |
| `subject_name` | `UNIQUE` 제약 |

`UNIQUE`는 중복 검사를 빠르게 하려고 인덱스를 만듭니다. 즉 **기본키와 UNIQUE 컬럼은 이미 인덱스가 있는 컬럼**입니다. 반면 `students.name`은 아무 제약이 없으니 인덱스도 없습니다.

```sql
SHOW INDEX FROM students;
```

```text
| Table    | Non_unique | Key_name | Column_name |
|----------|------------|----------|-------------|
| students |          0 | PRIMARY  | id          |
```

`id`만 있습니다. 이름으로 자주 검색한다면 인덱스가 필요합니다.

## 8. 인덱스 만들기

```sql
CREATE INDEX 인덱스이름 ON 테이블명(컬럼명);
```

```sql
CREATE INDEX idx_students_name ON students(name);
```

이름은 `idx_테이블_컬럼` 규칙으로 짓습니다. 나중에 `SHOW INDEX`로 봤을 때 무슨 인덱스인지 바로 알 수 있습니다.

```sql
SHOW INDEX FROM students;
```

```text
| Table    | Non_unique | Key_name          | Column_name |
|----------|------------|-------------------|-------------|
| students |          0 | PRIMARY           | id          |
| students |          1 | idx_students_name | name        |
```

`Non_unique`가 `1`이면 중복을 허용하는 인덱스(일반 인덱스), `0`이면 유일해야 하는 인덱스(기본키·UNIQUE)입니다.

## 9. 효과를 EXPLAIN으로 확인하기

`EXPLAIN`은 **MySQL이 이 쿼리를 어떻게 실행할지** 보여 줍니다.

```sql
EXPLAIN SELECT * FROM students WHERE name = '김부장';
```

인덱스를 만들기 전:

```text
+----+-------------+----------+------+---------------+------+---------+------+------+-------------+
| id | select_type | table    | type | possible_keys | key  | key_len | ref  | rows | Extra       |
+----+-------------+----------+------+---------------+------+---------+------+------+-------------+
|  1 | SIMPLE      | students | ALL  | NULL          | NULL | NULL    | NULL |    5 | Using where |
+----+-------------+----------+------+---------------+------+---------+------+------+-------------+
```

인덱스를 만든 후:

```text
+----+-------------+----------+------+-------------------+-------------------+---------+-------+------+-------+
| id | select_type | table    | type | possible_keys     | key               | key_len | ref   | rows | Extra |
+----+-------------+----------+------+-------------------+-------------------+---------+-------+------+-------+
|  1 | SIMPLE      | students | ref  | idx_students_name | idx_students_name |     203 | const |    1 | NULL  |
+----+-------------+----------+------+-------------------+-------------------+---------+-------+------+-------+
```

| 항목 | 전 | 후 | 의미 |
|---|---|---|---|
| `type` | `ALL` | `ref` | 전체 스캔 → 인덱스로 찾기 |
| `key` | NULL | `idx_students_name` | 사용한 인덱스 |
| `rows` | 5 | 1 | 읽어야 할 행 수 예상치 |

지금은 데이터가 5건이라 차이가 작습니다. 하지만 100만 건이면 `rows`가 5에서 1이 되는 것이 아니라 **100만에서 1**이 됩니다. 그래서 인덱스가 중요합니다.

> 💡 `type`은 `system < const < eq_ref < ref < range < index < ALL` 순으로 좋습니다. `ALL`이 보이면 전체 스캔입니다.
> EXPLAIN 읽는 법과 복합 인덱스 설계는 별도 글로 더 깊게 정리해 두었습니다 → [SQL 인덱스 설계 완벽 가이드](/database/sql-index-design-explain-guide/)

## 10. 인덱스가 안 타는 대표 사례

인덱스를 만들었다고 항상 쓰이는 것은 아닙니다.

### 1) 앞이 `%`인 LIKE

```sql
SELECT * FROM students WHERE name LIKE '%부장%';   -- 인덱스 사용 어려움
SELECT * FROM students WHERE name LIKE '김%';      -- 인덱스 사용 가능
```

"어디서 시작하는지"를 모르면 색인을 펼 수 없습니다.

### 2) 컬럼에 함수·연산을 씌운 경우

```sql
SELECT * FROM students WHERE YEAR(created_at) = 2026;   -- 인덱스 못 씀
SELECT * FROM students WHERE created_at >= '2026-01-01'
                       AND created_at <  '2027-01-01'; -- 인덱스 사용
```

컬럼을 가공하면 인덱스의 정렬 순서를 쓸 수 없습니다. **조건은 컬럼 그대로 두고, 비교 값을 가공**하세요.

### 3) 서로 다른 컬럼을 OR로 묶은 경우

```sql
SELECT * FROM students WHERE name = '김부장' OR grade = 1;
```

`name` 인덱스와 `grade` 인덱스를 각각 만들어 두면 MySQL이 둘을 합쳐 처리(인덱스 병합)할 수는 있지만, 항상 그렇게 하지는 않습니다. 한 컬럼만으로 좁힐 수 있는 조건이라면 `AND`로 나누는 편이 확실합니다.

### 4) 인덱스가 너무 많은 경우

인덱스는 **쓰기 비용**이 있습니다. `INSERT`/`UPDATE`/`DELETE` 때마다 인덱스도 함께 갱신해야 하기 때문입니다. 인덱스 10개짜리 테이블은 쓰기가 눈에 띄게 느려집니다. **자주 조회하는 조건에만** 만드세요.

## 11. 인덱스 관리

```sql
SHOW INDEX FROM students;                  -- 목록 확인
DROP INDEX idx_students_name ON students;  -- 삭제
```

```sql
-- 테이블에 걸린 인덱스와 크기 확인 (MySQL 8.0)
SELECT index_name, column_name, cardinality
FROM information_schema.statistics
WHERE table_schema = 'school' AND table_name = 'students';
```

## 12. 복합 인덱스 맛보기

자주 쓰는 조건이 두 개라면 순서가 중요합니다.

```sql
CREATE INDEX idx_students_grade_name ON students(grade, name);
```

이 인덱스는 **`grade`로 먼저 정렬되고, 같은 grade 안에서 `name`으로 정렬**됩니다. 그래서 `WHERE grade = 1`은 잘 타지만, `WHERE name = '김부장'`만으로는 타지 않습니다. 전화번호부가 "성 → 이름" 순으로 정렬되어 있을 때 이름만으로 찾기 어려운 것과 같습니다.

> 💡 복합 인덱스의 컬럼 순서, 카디널리티, 커버링 인덱스는 [인덱스 설계 가이드](/database/sql-index-design-explain-guide/)에서 실무 예제로 다룹니다.

---

## 13. 오늘 실습 전체 코드

```sql
USE school;

CREATE OR REPLACE VIEW student_score_view AS
SELECT s.name AS 학생, sub.subject_name AS 과목, sc.score AS 점수
FROM scores sc
JOIN students s   ON sc.student_id = s.id
JOIN subjects sub ON sc.subject_id = sub.id;

SELECT * FROM student_score_view;
SELECT 학생, ROUND(AVG(점수), 1) AS 평균 FROM student_score_view GROUP BY 학생 ORDER BY 평균 DESC;

SHOW INDEX FROM students;
CREATE INDEX idx_students_name ON students(name);
EXPLAIN SELECT * FROM students WHERE name = '김부장';

SELECT * FROM students WHERE name LIKE '%부장%';
SELECT * FROM students WHERE name LIKE '김%';
```

---

## 마무리

- VIEW는 SELECT 문에 이름을 붙여 테이블처럼 쓰는 기능이다. 데이터는 저장하지 않는다.
- 원본이 바뀌면 VIEW 결과도 자동으로 바뀐다. 성능이 좋아지는 것은 아니다.
- JOIN·집계가 들어간 VIEW는 읽기 전용이다.
- `PRIMARY KEY`와 `UNIQUE`는 인덱스를 자동으로 만든다. `SHOW INDEX`로 확인한다.
- 인덱스는 `CREATE INDEX`, 효과는 `EXPLAIN`으로 확인한다.
- 앞이 `%`인 LIKE, 컬럼 가공, 타입 불일치는 인덱스를 못 타게 만든다.

다음 편에서는 **트랜잭션**과 **백업**을 다룹니다. 송금처럼 "둘 다 성공하거나 둘 다 실패해야 하는" 작업을 `START TRANSACTION`·`COMMIT`·`ROLLBACK`으로 다루고, `mysqldump`로 코랩 밖에 데이터를 남기는 법을 정리합니다.

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 10편 서브쿼리](/database/sql-practice-10-subquery/) · **11편 · VIEW와 INDEX** · [시리즈 전체 보기](/categories/#database) · [12편 트랜잭션과 백업 →](/database/sql-practice-12-transaction-backup/)
