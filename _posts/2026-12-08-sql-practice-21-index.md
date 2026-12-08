---
layout: single
title: "[SQL 실습 #21] MySQL INDEX 기초 | 검색 속도를 빠르게 하는 인덱스 이해하기"
excerpt: "인덱스는 책 뒤의 찾아보기입니다. PRIMARY KEY·UNIQUE가 자동으로 만드는 인덱스, CREATE INDEX와 SHOW INDEX, EXPLAIN으로 실행 계획 읽기, 인덱스가 안 타는 대표 사례까지 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 데이터 분석]
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 20편 VIEW](/database/sql-practice-20-view/) · **21편 · INDEX** · [시리즈 전체 보기](/categories/#database) · [22편 트랜잭션 →](/database/sql-practice-22-transaction/)

![INDEX를 설명하는 김부장 표지](/assets/images/sql-practice/21-poster.jpg)

*"인덱스는 책 뒤에 있는 찾아보기입니다. 책을 처음부터 끝까지 넘기지 않고, 원하는 단어가 있는 페이지를 바로 찾는 겁니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 `VIEW`를 배웠습니다. 자주 쓰는 긴 SELECT문을 저장해 두고,

```sql
SELECT * FROM student_score_view;
```

처럼 간단하게 조회할 수 있었습니다. 그런데 데이터베이스를 사용하다 보면 또 다른 질문이 생깁니다.

- "데이터가 많아져도 검색이 빠르게 되려면 어떻게 해야 할까?"
- "`WHERE`로 검색할 때 MySQL은 모든 데이터를 다 뒤질까?"
- "`PRIMARY KEY`는 왜 검색이 빠를까?"

이때 등장하는 개념이 바로 **INDEX, 인덱스**입니다.

> **INDEX는 테이블에서 특정 컬럼의 값을 더 빠르게 찾기 위해 만드는 검색용 구조입니다.**

---

## 오늘의 목표

1. `INDEX`가 무엇인지 이해하기
2. 인덱스가 왜 검색 속도를 빠르게 하는지 알기
3. `PRIMARY KEY`와 인덱스의 관계 이해하기
4. `UNIQUE`와 인덱스의 관계 이해하기
5. `CREATE INDEX`로 인덱스 만들기
6. `SHOW INDEX`로 인덱스 확인하기
7. `EXPLAIN`으로 조회 방식 확인하기
8. `DROP INDEX`로 인덱스 삭제하기
9. 인덱스를 무조건 많이 만들면 안 되는 이유 알기

---

## 1. INDEX란?

인덱스는 데이터를 빠르게 찾기 위한 장치입니다. `students`에 학생이 10명 정도 있다면 이름으로 검색해도 별 문제가 없습니다.

```sql
SELECT * FROM students WHERE name = '김부장';
```

데이터가 적으니까 MySQL이 처음부터 끝까지 훑어도 금방 찾습니다. 하지만 학생이 10만 명, 100만 명이라면 이야기가 달라집니다. 이름으로 검색할 때마다 테이블 전체를 처음부터 끝까지 확인하면 느려질 수 있습니다. 이때 `name` 컬럼에 인덱스를 만들어 두면 MySQL이 더 빠르게 찾을 수 있습니다.

| 상황 | 동작 |
|---|---|
| 인덱스 없음 | 테이블을 처음부터 끝까지 훑을 수 있음 |
| 인덱스 있음 | 정리된 찾아보기를 이용해 더 빠르게 찾음 |

김부장식으로 말하면 이렇습니다.

> **"학생 이름을 찾기 위해 출석부를 처음부터 끝까지 보는 것이 아니라, 가나다순 이름 찾아보기에서 바로 찾는 겁니다."**

---

## 2. 책의 찾아보기로 이해하기

책에서 `JOIN`이라는 단어가 어디에 나오는지 찾는다고 해보겠습니다. 방법은 두 가지입니다.

1. 책 1페이지부터 끝까지 직접 넘기며 찾기 — 느림
2. 책 뒤의 찾아보기에서 `JOIN`을 찾고 해당 페이지로 이동하기 — 빠름

데이터베이스의 인덱스도 비슷합니다.

| 비유 | 데이터베이스 |
|---|---|
| 책을 처음부터 넘기기 | 테이블 전체 검색(Full Scan) |
| 책 뒤의 찾아보기 | 인덱스 검색 |

단, 찾아보기도 그냥 생기지 않습니다. 책 뒤에 찾아보기를 만들려면 단어와 페이지 번호를 따로 정리해야 합니다. 데이터베이스 인덱스도 마찬가지로 **공간과 관리 비용**이 듭니다.

---

## 3. 현재 students 테이블 확인하기

```sql
USE school;

SELECT id, name, grade, class_name FROM students;
```

현재는 데이터가 적습니다. 그래서 인덱스가 있든 없든 속도 차이를 크게 느끼기 어렵습니다. 이번 글의 목적은 **속도 측정보다 인덱스의 개념과 사용법을 이해하는 것**입니다.

![students 테이블 전체 조회](/assets/images/sql-practice/21-students-list.png)

*인덱스가 없어도 데이터가 적으면 금방 조회됩니다. 데이터가 많아질수록 차이가 드러납니다.*

---

## 4. PRIMARY KEY는 이미 인덱스가 있다

```sql
id INT AUTO_INCREMENT PRIMARY KEY
```

`PRIMARY KEY`는 각 행을 구분하는 고유한 번호였습니다. 그런데 `PRIMARY KEY`에는 중요한 특징이 하나 더 있습니다. **MySQL에서는 `PRIMARY KEY`를 만들면 해당 컬럼에 인덱스가 자동으로 만들어집니다.**

```sql
SHOW INDEX FROM students;
```

```text
+----------+------------+----------+--------------+-------------+
| Table    | Non_unique | Key_name | Seq_in_index | Column_name |
+----------+------------+----------+--------------+-------------+
| students |          0 | PRIMARY  |            1 | id          |
+----------+------------+----------+--------------+-------------+
```

`Key_name`이 `PRIMARY`인 인덱스가 보입니다. `PRIMARY KEY` 때문에 자동으로 만들어진 인덱스입니다.

김부장식으로 말하면 이렇습니다.

> **"학생 번호표는 이미 잘 정리된 찾아보기를 가지고 있는 겁니다."**

---

## 5. UNIQUE도 인덱스가 만들어진다

`subjects`를 만들 때 `subject_name`에 `UNIQUE`를 붙였습니다.

```sql
CREATE TABLE subjects (
  id           INT AUTO_INCREMENT PRIMARY KEY,
  subject_name VARCHAR(50) NOT NULL UNIQUE
);
```

`UNIQUE`는 중복을 막는 제약조건입니다. 그런데 MySQL에서는 `UNIQUE`를 만들면 **중복 검사와 빠른 검색을 위해 인덱스가 함께 만들어집니다.**

```sql
SHOW INDEX FROM subjects;
```

```text
+----------+------------+--------------+--------------+
| Table    | Non_unique | Key_name     | Column_name  |
+----------+------------+--------------+--------------+
| subjects |          0 | PRIMARY      | id           |
| subjects |          0 | subject_name | subject_name |
+----------+------------+--------------+--------------+
```

| 인덱스 | 만들어진 이유 |
|---|---|
| `PRIMARY` | `id` 기본키 |
| `subject_name` | `UNIQUE` 제약조건 |

즉, 우리가 직접 `CREATE INDEX`를 쓰지 않아도 **`PRIMARY KEY`와 `UNIQUE`는 자동으로 인덱스를 만듭니다.**

---

## 6. 이름 검색해 보기

```sql
SELECT * FROM students WHERE name = '김부장';

SHOW INDEX FROM students;
```

현재는 `PRIMARY` 인덱스만 보일 가능성이 높습니다.

```text
id   → 인덱스 있음
name → 인덱스 없음
```

그래서 `name`으로 자주 검색한다면 `name` 컬럼에 인덱스를 만들 수 있습니다.

![이름으로 학생 검색](/assets/images/sql-practice/21-name-search.png)

*`WHERE name = '김부장'`으로 한 명을 찾았습니다. 인덱스가 있으면 이 검색이 더 빨라집니다.*

---

## 7. CREATE INDEX로 인덱스 만들기

```sql
CREATE INDEX 인덱스이름
ON 테이블명(컬럼명);
```

```sql
CREATE INDEX idx_students_name
ON students(name);
```

인덱스 이름은 보통 의미 있게 짓습니다. `idx_students_name`은 `idx`(index) + `students`(테이블) + `name`(컬럼)입니다. 꼭 이렇게 지어야 하는 것은 아니지만, 나중에 봐도 알아보기 쉽게 짓는 것이 좋습니다.

---

## 8. 인덱스 확인하기

```sql
SHOW INDEX FROM students;
```

```text
+----------+------------+-------------------+--------------+
| Table    | Non_unique | Key_name          | Column_name  |
+----------+------------+-------------------+--------------+
| students |          0 | PRIMARY           | id           |
| students |          1 | idx_students_name | name         |
+----------+------------+-------------------+--------------+
```

| 값 | 뜻 |
|---|---|
| `Non_unique = 0` | 중복을 허용하지 않는 인덱스(PRIMARY, UNIQUE) |
| `Non_unique = 1` | 중복을 허용하는 일반 인덱스 |

`name`은 동명이인이 있을 수 있으므로 일반 인덱스(`Non_unique = 1`)로 만든 것이 자연스럽습니다.

---

## 9. EXPLAIN으로 실행 계획 확인하기

`EXPLAIN`은 MySQL이 SQL문을 어떻게 실행할지 보여줍니다.

```sql
EXPLAIN SELECT * FROM students
WHERE name = '김부장';
```

결과에는 여러 컬럼이 나옵니다. 처음에는 전부 이해하지 않아도 됩니다. 오늘은 두 가지만 보면 됩니다.

| 컬럼 | 보는 법 |
|---|---|
| `type` | 조회 방식 (`const`, `ref`, `range`, `ALL` 등) |
| `key` | 실제로 사용한 인덱스 이름 |

```text
type: ref
key : idx_students_name
```

이 뜻은 MySQL이 `idx_students_name` 인덱스를 사용해서 `name = '김부장'` 조건을 처리했다는 의미입니다. 인덱스를 사용하지 못하면 `key`가 `NULL`로 나옵니다.

김부장식으로 말하면 이렇습니다.

> **"EXPLAIN은 MySQL에게 '너 이거 어떻게 찾을 건데?' 하고 물어보는 명령입니다."**

> 💡 `type`은 `system < const < eq_ref < ref < range < index < ALL` 순으로 좋습니다. `ALL`이 보이면 전체 스캔입니다. 데이터가 적으면 MySQL이 일부러 `ALL`을 고르기도 하니, `ALL`이 곧 잘못은 아닙니다.

---

## 10. 인덱스 삭제하기

```sql
DROP INDEX idx_students_name
ON students;

SHOW INDEX FROM students;
```

`idx_students_name`이 사라졌다면 정상입니다.

> ⚠️ `PRIMARY KEY` 인덱스는 단순한 일반 인덱스처럼 삭제하면 안 됩니다. 기본키는 테이블의 중요한 구조이기 때문에 일반 실습에서는 함부로 삭제하지 않는 것이 좋습니다.

다시 만들어 둡니다.

```sql
CREATE INDEX idx_students_name
ON students(name);
```

---

## 11. 과목명 검색 인덱스 확인하기

```sql
SELECT * FROM subjects WHERE subject_name = 'SQL';

SHOW INDEX FROM subjects;

EXPLAIN SELECT * FROM subjects
WHERE subject_name = 'SQL';
```

`subject_name`은 `UNIQUE`로 설정되어 있었으므로 이미 인덱스가 있습니다. `EXPLAIN` 결과의 `key`에 `subject_name`이 보이면 인덱스를 사용하고 있다고 이해하면 됩니다.

---

## 12. 외래키 컬럼과 인덱스

```sql
SHOW INDEX FROM scores;
```

`scores`에는 `id`, `student_id`, `subject_id`, `score`가 있었습니다.

| 컬럼 | 인덱스 |
|---|---|
| `id` | `PRIMARY KEY` → 자동 인덱스 |
| `student_id` | 외래키 → 인덱스 필요 |
| `subject_id` | 외래키 → 인덱스 필요 |

MySQL에서는 외래키 제약조건을 만들 때 관련 컬럼에 인덱스가 필요합니다. 그래서 `student_id`, `subject_id`에도 인덱스가 만들어져 있을 수 있습니다.

JOIN에서 연결에 사용되는 컬럼은 다음과 같습니다.

```text
sc.student_id
s.id
sc.subject_id
sub.id
```

이런 컬럼들은 JOIN에서 자주 사용되기 때문에 인덱스와 관련이 깊습니다.

```sql
EXPLAIN SELECT s.name, sub.subject_name, sc.score
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

---

## 13. 인덱스가 항상 좋은 것은 아니다

"그럼 모든 컬럼에 인덱스를 만들면 좋은 것 아닌가?" 그렇지 않습니다. 인덱스에는 비용이 있습니다.

1. 인덱스를 저장할 공간이 필요하다.
2. `INSERT`할 때 인덱스도 함께 정리해야 한다.
3. `UPDATE`할 때 인덱스도 수정될 수 있다.
4. `DELETE`할 때 인덱스도 정리해야 한다.
5. 너무 많은 인덱스는 오히려 관리 비용을 늘린다.

김부장식으로 말하면 이렇습니다.

> **"찾아보기가 많으면 찾을 때는 편하지만, 책 내용을 고칠 때마다 찾아보기도 같이 고쳐야 합니다."**

---

## 14. 어떤 컬럼에 인덱스를 만들면 좋을까?

**인덱스를 만들면 좋은 경우**

- `WHERE` 조건에 자주 사용하는 컬럼
- `JOIN` 연결에 자주 사용하는 컬럼
- `ORDER BY`에 자주 사용하는 컬럼
- 중복을 막아야 하는 컬럼
- 검색 대상 데이터가 많은 컬럼

예를 들면 `students.name`, `subjects.subject_name`, `scores.student_id`, `scores.subject_id`입니다.

**인덱스가 별로 도움이 안 될 수 있는 경우**

- 데이터가 아주 적은 테이블
- 거의 검색하지 않는 컬럼
- 값의 종류가 너무 적은 컬럼(성별 등)
- 자주 수정되는 컬럼

---

## 15. 인덱스가 안 타는 대표 사례

인덱스를 만들어도 아래처럼 쓰면 MySQL이 인덱스를 쓰지 못합니다.

| 사례 | 예 | 이유 |
|---|---|---|
| 앞에 `%`가 붙은 LIKE | `WHERE name LIKE '%김%'` | 시작 위치를 알 수 없음 |
| 컬럼에 함수 적용 | `WHERE YEAR(created_at) = 2026` | 컬럼 값이 변형됨 |
| 타입 불일치 | `WHERE id = '1'` | 묵시적 형변환 |
| 부정 조건 | `WHERE score != 90` | 대부분의 행이 해당될 수 있음 |
| OR 조건 남용 | `WHERE a = 1 OR b = 2` | 각각 인덱스가 없으면 전체 스캔 |

```sql
-- 인덱스를 쓰기 어려움
SELECT * FROM students WHERE name LIKE '%김%';

-- 인덱스를 쓸 수 있음
SELECT * FROM students WHERE name LIKE '김%';
```

> 💡 `LIKE '김%'`처럼 **앞이 고정**되어야 인덱스가 범위를 좁힐 수 있습니다.

---

## 16. 복합 인덱스 맛보기

두 컬럼을 묶은 인덱스도 만들 수 있습니다.

```sql
CREATE INDEX idx_scores_student_subject
ON scores(student_id, subject_id);
```

이 인덱스는 `student_id`로 먼저 정렬하고, 같은 `student_id` 안에서 `subject_id`로 정렬합니다. 그래서 `WHERE student_id = 1`이나 `WHERE student_id = 1 AND subject_id = 2`에는 도움이 됩니다. 하지만 `WHERE subject_id = 2`만으로는 앞 컬럼이 빠져서 도움이 되지 않습니다.

> **복합 인덱스는 컬럼 순서가 중요합니다.** 앞에 오는 컬럼이 "가장 자주 조건으로 쓰는 컬럼"이어야 합니다.

> 💡 복합 인덱스의 컬럼 순서, 카디널리티, 커버링 인덱스는 [인덱스 설계 가이드](/database/sql-index-design-explain-guide/)에서 실무 예제로 다룹니다.

---

## 17. VIEW와 INDEX의 관계

지난 글에서 `VIEW`를 배웠습니다.

```sql
SELECT * FROM student_score_view;
```

"VIEW에도 인덱스를 만들 수 있나요?"라는 질문이 생길 수 있습니다. 일반적인 MySQL VIEW는 실제 데이터를 저장하는 테이블이 아니라 SELECT문을 저장한 가상의 테이블입니다. 그래서 보통은 **VIEW 자체가 아니라 VIEW가 참조하는 원본 테이블에 인덱스를 만듭니다.**

```text
student_score_view  → 실제 데이터 저장 X
students, subjects, scores → 실제 데이터 저장 O → 필요한 컬럼에 인덱스
```

김부장식으로 말하면 이렇습니다.

> **"창문에 찾아보기를 붙이는 게 아니라, 창문 너머 원본 서류철에 찾아보기를 붙이는 겁니다."**

---

## 18. 인덱스 이름 짓기

`idx_테이블명_컬럼명` 형태가 관리하기 좋습니다.

```sql
CREATE INDEX idx_students_name ON students(name);
CREATE INDEX idx_scores_score  ON scores(score);
```

`CREATE INDEX a1 ON students(name);`처럼 대충 지어도 동작은 하지만, 나중에 보면 무슨 인덱스인지 알기 어렵습니다.

---

## 19. score 컬럼에 인덱스 만들어 보기

```sql
CREATE INDEX idx_scores_score
ON scores(score);

SHOW INDEX FROM scores;

EXPLAIN SELECT * FROM scores
WHERE score >= 90;

DROP INDEX idx_scores_score ON scores;

SHOW INDEX FROM scores;
```

`EXPLAIN` 결과의 `key`에 `idx_scores_score`가 보이면 해당 인덱스를 사용한 것입니다.

> 다만 데이터가 아주 적으면 MySQL이 인덱스를 사용하지 않을 수도 있습니다. 데이터가 적을 때는 그냥 전체를 훑는 것이 더 간단할 수 있기 때문입니다.

| 데이터 양 | 인덱스 효과 |
|---|---|
| 적음 | 작을 수 있음 |
| 많음 | 커질 수 있음 |

---

## 20. 인덱스 사용 시 자주 발생하는 실수

| 실수 | 설명 | 해결 |
|---|---|---|
| 모든 컬럼에 인덱스 | 저장 공간·쓰기 비용 증가 | 정말 필요한 컬럼만 |
| 적은 데이터에서 속도 기대 | 차이를 체감하기 어려움 | 데이터가 많을 때 의미 |
| 인덱스 미사용에 당황 | MySQL이 판단해 전체 스캔 | `EXPLAIN`으로 확인 |
| PRIMARY 인덱스 삭제 시도 | 기본키는 핵심 구조 | 함부로 삭제하지 않기 |
| VIEW에 인덱스 시도 | VIEW는 데이터 저장 안 함 | 원본 테이블에 생성 |

---

## 21. 오늘 실습 코드 전체 정리

```sql
USE school;

SELECT id, name, grade, class_name FROM students;

SHOW INDEX FROM students;

SELECT * FROM students WHERE name = '김부장';

CREATE INDEX idx_students_name ON students(name);

SHOW INDEX FROM students;

EXPLAIN SELECT * FROM students WHERE name = '김부장';

DROP INDEX idx_students_name ON students;

SHOW INDEX FROM students;

CREATE INDEX idx_students_name ON students(name);

SHOW INDEX FROM subjects;
SELECT * FROM subjects WHERE subject_name = 'SQL';
EXPLAIN SELECT * FROM subjects WHERE subject_name = 'SQL';

SHOW INDEX FROM scores;

EXPLAIN SELECT s.name, sub.subject_name, sc.score
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;

CREATE INDEX idx_scores_score ON scores(score);

SHOW INDEX FROM scores;

EXPLAIN SELECT * FROM scores WHERE score >= 90;

DROP INDEX idx_scores_score ON scores;

SHOW INDEX FROM scores;
```

---

## 김부장의 정리

- `INDEX`는 데이터를 빠르게 찾기 위한 검색용 구조다.
- 책의 찾아보기와 비슷하게 생각할 수 있다.
- `PRIMARY KEY`를 만들면 인덱스가 자동으로 만들어진다.
- `UNIQUE`를 만들면 중복 검사를 위해 인덱스가 만들어진다.
- `CREATE INDEX`로 직접 인덱스를 만들고, `SHOW INDEX`로 확인한다.
- `EXPLAIN`으로 MySQL이 어떤 방식으로 조회하는지 확인한다.
- `DROP INDEX`로 인덱스를 삭제한다.
- 인덱스는 검색을 빠르게 하지만 저장 공간과 관리 비용이 필요하다.
- 인덱스를 무조건 많이 만드는 것은 좋지 않다.
- 일반 VIEW에는 인덱스를 직접 만들기보다 원본 테이블에 인덱스를 만든다.

김부장식으로 다시 정리하면 이렇습니다.

> **인덱스는 책 뒤의 찾아보기입니다. 원하는 내용을 빨리 찾게 도와주지만, 책 내용이 바뀔 때마다 찾아보기도 같이 관리해야 합니다.**

---

## 마무리

가장 기본적인 인덱스 생성 문장은 이것이었습니다.

```sql
CREATE INDEX idx_students_name
ON students(name);
```

인덱스를 확인할 때는 `SHOW INDEX FROM students;`, 실행 계획을 보고 싶을 때는 `EXPLAIN`을 사용했습니다.

```sql
EXPLAIN SELECT * FROM students WHERE name = '김부장';
```

처음에는 `EXPLAIN` 결과가 어렵게 보일 수 있습니다. 하지만 오늘은 이것만 기억해도 충분합니다.

> **`key` 컬럼에 인덱스 이름이 보이면 MySQL이 그 인덱스를 사용했을 가능성이 있다.**

인덱스는 SQL을 처음 배울 때는 조금 어렵게 느껴질 수 있지만, 데이터가 많아질수록 매우 중요한 개념입니다. 김부장도 오늘은 책 뒤의 찾아보기를 넘기며 말합니다.

> "처음부터 다 찾는 건 힘들지. 빨리 찾으려면 찾아보기가 필요하구나."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 20편 VIEW](/database/sql-practice-20-view/) · **21편 · INDEX** · [시리즈 전체 보기](/categories/#database) · [22편 트랜잭션 →](/database/sql-practice-22-transaction/)

**다음 시간 예고** — [SQL 실습 #22] MySQL 트랜잭션 기초. 잘못 `UPDATE`했을 때 되돌릴 수 있을까요? `START TRANSACTION`, `COMMIT`, `ROLLBACK`으로 데이터 변경을 안전하게 처리하는 방법을 실습합니다.
