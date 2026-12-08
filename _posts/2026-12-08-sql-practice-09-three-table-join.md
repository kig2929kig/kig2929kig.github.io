---
layout: single
title: "[SQL 실습 #09] 3개 테이블 JOIN: 학생·과목·성적을 한 번에 연결하기"
excerpt: "과목을 별도 테이블로 분리하는 이유(정규화)부터 scores가 가운데에서 두 테이블을 잇는 구조, JOIN을 두 번 이어 붙여 '누가 어떤 과목에서 몇 점'을 조회하는 법까지 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
---

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 8편 외래키와 JOIN](/database/sql-practice-08-foreign-key-join/) · **9편 · 3개 테이블 JOIN** · [시리즈 전체 보기](/categories/#database) · [10편 서브쿼리 →](/database/sql-practice-10-subquery/)

8편에서는 학생과 성적, 두 표를 붙였습니다. 그런데 그때 성적 표에는 과목 이름을 **글자로** 넣었습니다.

```text
scores
student_id | subject | score
1          | SQL     | 85
1          | Linux   | 90
2          | SQL     | 95
```

이 방식은 간단하지만 문제가 있습니다. 누군가는 `SQL`, 누군가는 `MySQL`, 또 누군가는 `sql`로 입력하면 **같은 과목이 세 개로 갈라집니다.** 과목 이름을 바꾸려면 성적 행을 전부 고쳐야 하고, 오타 하나가 통계를 망칩니다.

그래서 과목을 `subjects` 테이블로 분리하고, 성적에는 **과목 번호**만 저장합니다. 이렇게 하면 표가 세 개가 되고, 조회할 때 `JOIN`을 두 번 이어 붙여야 합니다. 이번 편이 그 이야기입니다.

---

## 1. 세 테이블의 역할

| 테이블 | 저장하는 것 | 주요 컬럼 |
|---|---|---|
| `students` | 학생 기본 정보 | `id`, `name`, `grade`, `class_name` |
| `subjects` | 과목 목록 | `id`, `subject_name` |
| `scores` | 누가 어떤 과목에서 몇 점 | `student_id`, `subject_id`, `score` |

```text
students (1) ──┐
               ├──< scores >──┐
subjects (1) ──┘              │
   scores.student_id → students.id
   scores.subject_id → subjects.id
```

`scores`가 **가운데 연결 표** 역할을 합니다. 학생도 과목도 아닌 "관계" 자체를 저장하는 표입니다. 학생 한 명이 여러 과목을 듣고, 한 과목을 여러 학생이 듣기 때문에 이런 구조(다대다)가 필요합니다.

이렇게 중복을 줄이고 관계로 표현하는 것을 **정규화**라고 부릅니다. 지금은 "과목명을 한 곳에서만 관리한다" 정도로 이해하면 충분합니다.

---

## 2. 테이블 만들기 (부모 → 자식 순서)

```sql
USE school;
DROP TABLE IF EXISTS scores;
DROP TABLE IF EXISTS subjects;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50)
);

CREATE TABLE subjects (
  id           INT AUTO_INCREMENT PRIMARY KEY,
  subject_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE scores (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  subject_id INT NOT NULL,
  score      INT CHECK (score BETWEEN 0 AND 100),
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (subject_id) REFERENCES subjects(id)
);
```

세 가지를 확인하세요.

1. `scores`에는 **외래키가 두 개** 있습니다. 각각 학생과 과목을 가리킵니다.
2. `subjects.subject_name`에 `UNIQUE`를 붙였습니다. 같은 과목명이 두 번 등록되지 않습니다.
3. 삭제 순서는 `scores → subjects → students`입니다. 자식이 먼저입니다.

![세 테이블의 구조를 DESC로 확인한 화면](/assets/images/sql-practice/09-three-tables-desc.png)

*`DESC`로 세 테이블을 차례로 확인한 화면입니다. `subjects.subject_name`의 `Key`가 **UNI**인 것(중복 금지)과, `scores`의 `student_id`·`subject_id`가 **MUL**인 것을 눈여겨보세요. `MUL`은 “여러 행이 같은 값을 가질 수 있는 컬럼”, 즉 외래키가 걸린 컬럼을 뜻합니다. 기본키인 `id`가 **PRI**인 것과 대비됩니다.*

---

## 3. 데이터 넣기

```sql
INSERT INTO students (name, grade, class_name) VALUES
 ('김부장', 3, '컴퓨터과'),
 ('혼이', 1, '영혼반'),
 ('라즈베리', 2, '임베디드반'),
 ('리눅스', 3, '서버반'),
 ('파이썬', 1, '프로그래밍반');

INSERT INTO subjects (subject_name) VALUES
 ('SQL'), ('Linux'), ('Python'), ('Java');
```

| id | subject_name |
|---:|---|
| 1 | SQL |
| 2 | Linux |
| 3 | Python |
| 4 | Java |

```sql
INSERT INTO scores (student_id, subject_id, score) VALUES
 (1, 1, 85), (1, 2, 90), (1, 3, 88),
 (2, 1, 95), (2, 4, 92),
 (3, 3, 88),
 (4, 2, 92), (4, 1, 80);
```

| id | student_id | subject_id | score |
|---:|---:|---:|---:|
| 1 | 1 | 1 | 85 |
| 2 | 1 | 2 | 90 |
| 3 | 1 | 3 | 88 |
| 4 | 2 | 1 | 95 |
| 5 | 2 | 4 | 92 |
| 6 | 3 | 3 | 88 |
| 7 | 4 | 2 | 92 |
| 8 | 4 | 1 | 80 |

숫자만 보면 "1번 학생의 2번 과목이 90점"이라는 것만 알 수 있습니다. 사람이 읽기 좋은 형태로 바꾸려면 조인이 필요합니다.

![과목 번호만 저장된 scores 테이블](/assets/images/sql-practice/09-scores-number-only.png)

*성적 8건을 넣고 조회한 화면입니다. `student_id`와 `subject_id`가 모두 숫자라서, 이 표만 보고는 “누가 무슨 과목을 몇 점 받았는지”를 알 수 없습니다. 그래서 `students`와 `subjects`를 붙이는 `JOIN`이 필요합니다.*

---

## 4. JOIN 두 번 이어 붙이기

```sql
SELECT s.name   AS 학생,
       sub.subject_name AS 과목,
       sc.score AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
ORDER BY s.id, sub.id;
```

| 학생 | 과목 | 점수 |
|---|---|---:|
| 김부장 | SQL | 85 |
| 김부장 | Linux | 90 |
| 김부장 | Python | 88 |
| 혼이 | SQL | 95 |
| 혼이 | Java | 92 |
| 라즈베리 | Python | 88 |
| 리눅스 | SQL | 80 |
| 리눅스 | Linux | 92 |

읽는 순서는 이렇습니다.

```text
1. scores(성적)를 기준으로 시작
2. student_id로 students를 붙인다      → 학생 이름을 알 수 있다
3. subject_id로 subjects를 붙인다      → 과목 이름을 알 수 있다
4. 결과는 "이름 / 과목 / 점수" 한 줄씩
```

**어느 표를 기준(`FROM`)으로 삼아도 결과는 같습니다.** 다만 성적 8건이 중심이므로 `scores`를 기준으로 두면 "성적 기준"이라는 의도가 드러납니다. 학생을 기준으로 두고 싶다면 `students`부터 시작해도 됩니다.

![3개 테이블을 JOIN한 결과 화면](/assets/images/sql-practice/09-three-table-join.png)

*`JOIN`을 두 번 이은 결과입니다. 왼쪽부터 `학생이름`(students) · `과목명`(subjects) · `점수`(scores)로, 세 테이블의 정보가 한 줄에 모였습니다. 맨 아래 `8 rows in set`은 성적 8건이 모두 짝을 찾았다는 뜻입니다. JOIN 조건 중 하나라도 빠뜨리면 이 숫자가 폭발합니다.*

```sql
SELECT s.name, sub.subject_name, sc.score
FROM students AS s
JOIN scores AS sc   ON s.id = sc.student_id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

## 5. 3개 테이블 JOIN으로 답할 수 있는 질문

### 과목별 평균

```sql
SELECT sub.subject_name AS 과목,
       COUNT(*) AS 응시인원,
       ROUND(AVG(sc.score), 1) AS 평균
FROM scores AS sc
JOIN subjects AS sub ON sc.subject_id = sub.id
GROUP BY sub.id, sub.subject_name
ORDER BY 평균 DESC;
```

| 과목 | 응시인원 | 평균 |
|---|---:|---:|
| Java | 1 | 92.0 |
| Linux | 2 | 91.0 |
| Python | 2 | 88.0 |
| SQL | 3 | 86.7 |

`GROUP BY`에 `sub.id`를 넣으면 `ONLY_FULL_GROUP_BY`(6편)를 만족하면서 과목명도 쓸 수 있습니다.

![과목별 평균 점수를 구한 화면](/assets/images/sql-practice/09-subject-avg.png)

*`scores`와 `subjects`만 붙여 과목별 평균을 낸 화면입니다. `Java 92.0`은 응시자가 1명이라 그 학생의 점수이고, `SQL 86.7`은 3명(85·95·80)의 평균입니다. 이번에는 `students`를 붙일 필요가 없었습니다. **질문에 필요한 표만 붙이는 것**이 3개 테이블 JOIN을 다루는 요령입니다.*

### SQL 과목을 들은 학생

```sql
SELECT s.name AS 학생, sc.score AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sub.subject_name = 'SQL'
ORDER BY sc.score DESC;
```

| 학생 | 점수 |
|---|---:|
| 혼이 | 95 |
| 김부장 | 85 |
| 리눅스 | 80 |

### 두 과목 이상 들은 학생

```sql
SELECT s.name AS 학생, COUNT(*) AS 과목수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
GROUP BY s.id, s.name
HAVING COUNT(*) >= 2
ORDER BY 과목수 DESC;
```

| 학생 | 과목수 |
|---|---:|
| 김부장 | 3 |
| 혼이 | 2 |
| 리눅스 | 2 |

`students`와 `scores`만 있으면 되므로 `subjects`는 붙이지 않았습니다. **필요한 표만 붙이는 것**이 성능과 가독성에 좋습니다.

### 상위 3건

```sql
SELECT s.name AS 학생, sub.subject_name AS 과목, sc.score AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
ORDER BY sc.score DESC, s.id
LIMIT 3;
```

| 학생 | 과목 | 점수 |
|---|---|---:|
| 혼이 | SQL | 95 |
| 혼이 | Java | 92 |
| 리눅스 | Linux | 92 |

점수가 같을 때(92점 두 건) 순서가 흔들리지 않도록 `s.id`를 두 번째 기준으로 넣었습니다. **`LIMIT`을 쓸 때의 정렬 기준은 항상 유일하게** 만드는 습관이 좋습니다.

---

## 6. 실전: 성적 리포트 만들기

세 테이블을 붙이는 가장 흔한 목적은 **리포트**입니다. 학생별 총점·평균·과목 수를 한 번에 뽑아 봅니다.

```sql
SELECT s.name              AS 학생,
       COUNT(*)            AS 과목수,
       SUM(sc.score)       AS 총점,
       ROUND(AVG(sc.score), 1) AS 평균
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
GROUP BY s.id, s.name
ORDER BY 평균 DESC;
```

| 학생 | 과목수 | 총점 | 평균 |
|---|---:|---:|---:|
| 혼이 | 2 | 187 | 93.5 |
| 라즈베리 | 1 | 88 | 88.0 |
| 김부장 | 3 | 263 | 87.7 |
| 리눅스 | 2 | 172 | 86.0 |

여기에 **전체 평균과의 차이**를 붙이면 리포트다워집니다. 전체 평균은 서브쿼리로 한 값을 구해 뺍니다(10편에서 자세히).

```sql
SELECT s.name AS 학생,
       ROUND(AVG(sc.score), 1) AS 평균,
       ROUND(AVG(sc.score) - (SELECT AVG(score) FROM scores), 1) AS 전체평균차
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
GROUP BY s.id, s.name
ORDER BY 평균 DESC;
```

| 학생 | 평균 | 전체평균차 |
|---|---:|---:|
| 혼이 | 93.5 | 4.8 |
| 라즈베리 | 88.0 | -0.8 |
| 김부장 | 87.7 | -1.1 |
| 리눅스 | 86.0 | -2.8 |

전체 평균이 88.75점이므로, 혼이만 평균을 웃돌고 나머지는 아래입니다. `-0.8` 같은 음수 차이는 "평균보다 조금 낮다"는 뜻이고, 반올림 때문에 합이 0이 되지 않을 수 있습니다.

### 과목별 1등 뽑기

"과목별 최고점"은 `GROUP BY`로 최댓값만 구하면 **누가** 받았는지 알 수 없습니다. 이럴 때 상관 서브쿼리를 씁니다.

```sql
SELECT sub.subject_name AS 과목, s.name AS 학생, sc.score AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id
WHERE sc.score = (
  SELECT MAX(x.score) FROM scores AS x WHERE x.subject_id = sc.subject_id
)
ORDER BY sub.id;
```

| 과목 | 학생 | 점수 |
|---|---|---:|
| SQL | 혼이 | 95 |
| Linux | 리눅스 | 92 |
| Python | 김부장 | 88 |
| Python | 라즈베리 | 88 |
| Java | 혼이 | 92 |

Python은 88점이 두 명이라 두 행이 나옵니다. **동점 처리**는 SQL이 알아서 해 주지 않으니, "한 명만" 필요하면 `ORDER BY`와 `LIMIT`을 쓰거나 별도 기준을 정해야 합니다.

---

## 7. SELF JOIN: 같은 표를 두 번 조인하기

조인 상대가 다른 표일 필요는 없습니다. 같은 표에 별명을 두 개 붙이면 **자기 자신과 비교**할 수 있습니다. "같은 과목에서 나보다 점수가 높은 학생"을 찾아봅니다.

```sql
SELECT me.name   AS 학생,
       other.name AS 비교대상,
       sub.subject_name AS 과목,
       me_sc.score   AS 내점수,
       other_sc.score AS 비교점수
FROM scores AS me_sc
JOIN scores AS other_sc
  ON me_sc.subject_id = other_sc.subject_id
 AND me_sc.score < other_sc.score
JOIN students AS me    ON me.id = me_sc.student_id
JOIN students AS other ON other.id = other_sc.student_id
JOIN subjects AS sub   ON sub.id = me_sc.subject_id
ORDER BY sub.id, me.name;
```

| 학생 | 비교대상 | 과목 | 내점수 | 비교점수 |
|---|---|---|---:|---:|
| 김부장 | 혼이 | SQL | 85 | 95 |
| 리눅스 | 김부장 | SQL | 80 | 85 |
| 리눅스 | 혼이 | SQL | 80 | 95 |
| 김부장 | 리눅스 | Linux | 90 | 92 |

`ON me_sc.score < other_sc.score`가 핵심입니다. **조인 조건에 부등호를 쓰는 것**이 SELF JOIN의 특징이고, 이 조건이 없으면 모든 쌍이 나옵니다. "1등 구하기", "앞뒤 데이터 비교하기", "조직도에서 상사 찾기" 같은 문제가 모두 이 형태입니다.

> 💡 SELF JOIN은 같은 표를 두 번 읽으므로 데이터가 크면 느립니다. 필요한 컬럼만 `SELECT`하고, `WHERE`로 먼저 범위를 좁히세요.

---

## 8. 한눈에 보는 조인 순서

```text
FROM scores sc                          -- 성적 8건
  JOIN students s   ON sc.student_id = s.id    -- 학생 정보 붙임
  JOIN subjects sub ON sc.subject_id = sub.id  -- 과목 정보 붙임
WHERE ...                               -- 행 거르기
GROUP BY ...                            -- 묶기
HAVING ...                              -- 그룹 거르기
ORDER BY ...                            -- 정렬
LIMIT ...                               -- 개수 제한
```

`JOIN`은 `FROM` 바로 뒤에 오고, `WHERE`보다 먼저 처리됩니다. 그래서 `WHERE`에서는 이미 붙은 표의 컬럼을 자유롭게 쓸 수 있습니다.

---

## 9. 자주 하는 실수

| 실수 | 증상 | 해결 |
|---|---|---|
| `ON` 하나를 빼먹음 | 행 수가 갑자기 늘어남(카티션 곱) | 각 `JOIN`마다 `ON` 확인 |
| 별명 없이 `id` 사용 | `ERROR 1052: ambiguous` | `s.id`, `sub.id`처럼 명시 |
| 조인 방향 반대 | 결과가 엉뚱하게 섞임 | 외래키 → 참조 기본키 |
| `GROUP BY`에 기준 컬럼 누락 | `ERROR 1055` | 그룹 기준 추가 |
| `subjects` 없이 과목명 조회 | 컬럼 없음 오류 | `JOIN subjects` 추가 |

### 행 수로 이상을 감지하기

조인을 잘못하면 **결과 행 수가 원본보다 갑자기 늘어납니다.** 이때 가장 빠른 확인법은 개수 비교입니다.

```sql
SELECT COUNT(*) FROM scores;   -- 8 (원본)
SELECT COUNT(*)
FROM scores sc
JOIN students s ON sc.student_id = s.id
JOIN subjects sub ON sc.subject_id = sub.id;   -- 8이어야 정상
```

조인 조건이 정확하면 성적 1건당 1행이므로 8입니다. 40이나 320처럼 나오면 조인 조건이 빠졌거나 잘못된 것입니다.

---

## 10. 오늘 실습 전체 코드

```sql
USE school;
DROP TABLE IF EXISTS scores;
DROP TABLE IF EXISTS subjects;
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

CREATE TABLE subjects (
  id INT AUTO_INCREMENT PRIMARY KEY,
  subject_name VARCHAR(50) NOT NULL UNIQUE
);
INSERT INTO subjects (subject_name) VALUES ('SQL'), ('Linux'), ('Python'), ('Java');

CREATE TABLE scores (
  id INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  subject_id INT NOT NULL,
  score INT CHECK (score BETWEEN 0 AND 100),
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (subject_id) REFERENCES subjects(id)
);
INSERT INTO scores (student_id, subject_id, score) VALUES
 (1,1,85), (1,2,90), (1,3,88), (2,1,95), (2,4,92), (3,3,88), (4,2,92), (4,1,80);

SELECT s.name AS 학생, sub.subject_name AS 과목, sc.score AS 점수
FROM scores sc
JOIN students s   ON sc.student_id = s.id
JOIN subjects sub ON sc.subject_id = sub.id
ORDER BY s.id, sub.id;

SELECT sub.subject_name AS 과목, COUNT(*) AS 인원, ROUND(AVG(sc.score), 1) AS 평균
FROM scores sc JOIN subjects sub ON sc.subject_id = sub.id
GROUP BY sub.id, sub.subject_name ORDER BY 평균 DESC;
```

---

## 마무리

- 과목처럼 반복되는 값은 별도 테이블로 분리하고, 연결 표에는 **번호(외래키)** 만 저장한다.
- 3개 테이블 조인은 `JOIN … ON …`을 **필요한 만큼 이어 붙이면** 된다.
- 외래키가 두 개인 표(`scores`)가 가운데에서 두 표를 잇는다.
- 조인 후 행 수가 원본보다 늘면 조인 조건을 의심한다.
- 필요한 표만 조인한다. 다 붙일 필요는 없다.

다음 편에서는 **서브쿼리**를 다룹니다. "전체 평균보다 높은 점수"처럼 **조회 결과를 조건으로 다시 쓰는** 방법이고, 10편에서는 같은 문제를 `JOIN`과 서브쿼리로 각각 풀어 보며 언제 무엇이 나은지 비교합니다.

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 8편 외래키와 JOIN](/database/sql-practice-08-foreign-key-join/) · **9편 · 3개 테이블 JOIN** · [시리즈 전체 보기](/categories/#database) · [10편 서브쿼리 →](/database/sql-practice-10-subquery/)
