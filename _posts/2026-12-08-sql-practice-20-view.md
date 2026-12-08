---
layout: single
title: "[SQL 실습 #20] MySQL VIEW 기초 | 자주 쓰는 SELECT문 저장하기"
excerpt: "긴 3중 JOIN을 매번 치기 싫다면 VIEW로 저장하세요. CREATE VIEW부터 테이블처럼 조회하기, WHERE·ORDER BY·GROUP BY 붙이기, 정의 확인과 수정·삭제, 주의할 점까지 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
redirect_from:
  - "/database/sql-practice-11-view-index/"
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 19편 서브쿼리와 JOIN 비교](/database/sql-practice-19-subquery-vs-join/) · **20편 · VIEW** · [시리즈 전체 보기](/categories/#database) · [21편 INDEX →](/database/sql-practice-21-index/)

![VIEW를 설명하는 김부장 표지](/assets/images/sql-practice/20-poster.jpg)

*"VIEW는 자주 보는 보고서 양식을 저장해 두는 겁니다. 매번 서류철을 새로 펼치지 않아도, 저장된 양식으로 바로 보는 거죠."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 서브쿼리와 `JOIN`을 비교해 봤습니다. 학생 이름, 과목명, 점수를 함께 조회하려면 이런 `JOIN`문을 사용했습니다.

```sql
SELECT
  s.name AS 학생이름,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

그런데 이런 생각이 들 수 있습니다.

- "이 SELECT문을 매번 입력해야 하나?"
- "학생 성적 조회할 때마다 JOIN을 계속 써야 하나?"
- "자주 쓰는 SELECT문을 저장해 둘 수는 없을까?"

가능합니다. 이때 사용하는 것이 바로 **VIEW**입니다.

---

## 오늘의 목표

1. `VIEW`가 무엇인지 이해하기
2. 자주 쓰는 `SELECT`문을 `VIEW`로 저장하기
3. `VIEW`를 테이블처럼 조회하기
4. `VIEW`에 `WHERE`, `ORDER BY` 사용하기
5. `VIEW` 구조 확인하기
6. `VIEW` 수정하기
7. `VIEW` 삭제하기
8. `VIEW` 사용 시 주의할 점 정리하기

> **VIEW는 SELECT문의 결과를 마치 하나의 테이블처럼 사용할 수 있게 해주는 가상의 테이블입니다.**

---

## 1. VIEW란?

VIEW는 **자주 사용하는 SELECT문을 저장해 둔 것**입니다. 우리가 자주 쓰는 3개 테이블 JOIN문이 있습니다.

```sql
SELECT
  s.name AS student_name,
  s.grade,
  s.class_name,
  sub.subject_name,
  sc.score
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

이 SQL문은 유용하지만 매번 입력하기에는 깁니다. 이 SELECT문을 `student_score_view`라는 이름으로 저장해 두면 다음부터는 이렇게 짧게 조회할 수 있습니다.

```sql
SELECT * FROM student_score_view;
```

김부장식으로 말하면 이렇습니다.

> **"긴 보고서 작성 과정을 저장해 두고, 다음부터는 보고서 이름만 불러오는 겁니다."**

---

## 2. VIEW와 TABLE의 차이

VIEW는 테이블처럼 보입니다.

```sql
SELECT * FROM student_score_view;
```

이렇게 조회하면 실제 테이블처럼 결과가 나옵니다. 하지만 VIEW는 **진짜 데이터를 직접 저장하는 테이블이 아닙니다.**

| 구분 | 저장하는 것 |
|---|---|
| `TABLE` | 실제 데이터 |
| `VIEW` | SELECT문 (조회할 때 원본 테이블에서 데이터를 가져옴) |

예를 들어 `student_score_view`는 데이터를 직접 들고 있는 것이 아닙니다. 실제 데이터는 여전히 `students`, `subjects`, `scores`에 있습니다.

김부장식으로 말하면 이렇습니다.

> **"VIEW는 복사본 서류철이 아니라, 원본 서류철을 보기 좋게 펼쳐주는 창문입니다."**

---

## 3. 현재 데이터 확인하기

```sql
USE school;

SELECT
  s.name AS 학생이름,
  s.grade AS 학년,
  s.class_name AS 학과,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

결과는 좋습니다. 하지만 SQL문이 깁니다. 그래서 이 SELECT문을 VIEW로 저장해 보겠습니다.

---

## 4. VIEW 만들기

```sql
CREATE VIEW 뷰이름 AS SELECT문;
```

학생 성적 조회용 VIEW를 만들어 봅니다.

```sql
DROP VIEW IF EXISTS student_score_view;

CREATE VIEW student_score_view AS
SELECT
  s.name AS student_name,
  s.grade,
  s.class_name,
  sub.subject_name,
  sc.score
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

여기서는 컬럼명을 영어로 지정했습니다(`student_name`, `grade`, `class_name`, `subject_name`, `score`). 한글 별칭을 사용해도 되지만, 실습을 계속 이어갈 때는 영어 컬럼명이 더 다루기 편합니다.

![CREATE VIEW 실행 결과](/assets/images/sql-practice/20-view-create.png)

*VIEW가 만들어지면 `Query OK, 0 rows affected`가 나옵니다. 데이터가 만들어진 것이 아니라 SELECT문이 저장된 것입니다.*

---

## 5. VIEW 조회하기

```sql
SELECT * FROM student_score_view;
```

![VIEW 조회 결과](/assets/images/sql-practice/20-view-select.png)

*방금 전 긴 JOIN문과 같은 결과가 나왔지만 SQL문은 훨씬 짧아졌습니다.*

김부장식으로 말하면 이렇습니다.

> **"매번 학생 명단, 과목 목록, 성적표를 펼칠 필요 없이 저장해 둔 종합 성적표를 바로 보는 겁니다."**

---

## 6. VIEW에 WHERE 사용하기

```sql
SELECT * FROM student_score_view
WHERE subject_name = 'SQL';
```

원래라면 3개 테이블 JOIN을 다시 작성해야 했습니다. 하지만 VIEW를 만들면 짧게 조회할 수 있습니다.

![VIEW에 WHERE 조건 붙이기](/assets/images/sql-practice/20-view-where.png)

*VIEW는 저장된 SELECT문이지만, 조회할 때 다시 조건을 붙일 수 있습니다.*

---

## 7. VIEW에 ORDER BY 사용하기

```sql
SELECT * FROM student_score_view
ORDER BY score DESC;
```

특정 과목만 보고 점수 높은 순으로 정렬할 수도 있습니다.

```sql
SELECT * FROM student_score_view
WHERE subject_name = 'SQL'
ORDER BY score DESC;
```

---

## 8. 필요한 컬럼만 조회하기

```sql
SELECT student_name, subject_name, score
FROM student_score_view;
```

```sql
SELECT student_name, score
FROM student_score_view
WHERE subject_name = 'Linux';
```

VIEW는 복잡한 JOIN을 숨겨두고, 겉에서는 간단한 테이블처럼 다룰 수 있게 해줍니다.

---

## 9. VIEW 목록 확인하기

```sql
SHOW FULL TABLES;
```

![SHOW FULL TABLES 결과](/assets/images/sql-practice/20-show-full-tables.png)

*`BASE TABLE`은 실제 테이블, `VIEW`는 가상 테이블입니다. `student_score_view`가 VIEW로 표시됩니다.*

| Table_type | 뜻 |
|---|---|
| `BASE TABLE` | 실제 데이터가 저장된 테이블 |
| `VIEW` | SELECT문이 저장된 가상 테이블 |

## 10. VIEW 구조 확인하기

```sql
DESC student_score_view;
```

실제 테이블처럼 컬럼 목록이 보입니다. 하지만 VIEW는 실제 데이터를 따로 저장하는 테이블이 아닙니다.

![DESC로 확인한 VIEW 구조](/assets/images/sql-practice/20-view-avg.png)

*VIEW의 컬럼과 타입이 보입니다. 원본 컬럼 타입을 그대로 물려받습니다.*

## 11. VIEW 정의 확인하기

```sql
SHOW CREATE VIEW student_score_view;
```

VIEW가 어떤 SELECT문으로 만들어졌는지 확인할 수 있습니다. 결과에 `CREATE ... VIEW ... AS SELECT ...` 문장이 길게 나옵니다. 실습하다가 VIEW가 어떻게 만들어졌는지 헷갈릴 때 유용합니다.

---

## 12. VIEW 수정하기

이미 만든 VIEW를 수정하고 싶을 때가 있습니다. `score` 컬럼 이름을 `point`로 바꾼다고 해보겠습니다.

```sql
CREATE OR REPLACE VIEW student_score_view AS
SELECT
  s.name AS student_name,
  s.grade,
  s.class_name,
  sub.subject_name,
  sc.score AS point
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;

SELECT * FROM student_score_view;
```

> VIEW를 수정할 때는 원본 테이블의 데이터가 바뀌는 것이 아닙니다. **VIEW가 보여주는 모양, 즉 SELECT문이 바뀌는 것**입니다.

김부장식으로 말하면 이렇습니다.

> **"원본 서류를 고치는 게 아니라, 보고서 양식을 바꾸는 겁니다."**

다시 `score` 이름으로 되돌립니다.

```sql
CREATE OR REPLACE VIEW student_score_view AS
SELECT
  s.name AS student_name,
  s.grade,
  s.class_name,
  sub.subject_name,
  sc.score
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

> ⚠️ `CREATE OR REPLACE VIEW`는 기존 VIEW의 **컬럼 이름과 순서를 바꿀 수 있습니다.** 그 VIEW를 참조하는 다른 쿼리나 프로그램이 있다면 함께 확인해야 합니다.

---

## 13. VIEW 삭제하기

```sql
DROP VIEW student_score_view;
```

삭제 후 다시 조회하면 오류가 납니다.

```text
ERROR 1146 (42S02): Table 'school.student_score_view' doesn't exist
```

VIEW를 삭제해도 **원본 테이블 데이터는 삭제되지 않습니다.**

| 명령 | 삭제되는 것 |
|---|---|
| `DROP VIEW` | VIEW(저장된 SELECT문)만 |
| `DROP TABLE` | 실제 테이블과 데이터 |

실습을 계속하려면 다시 VIEW를 만들어 둡니다.

```sql
CREATE VIEW student_score_view AS
SELECT
  s.name AS student_name,
  s.grade,
  s.class_name,
  sub.subject_name,
  sc.score
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

---

## 14. VIEW를 활용한 과목별 조회

```sql
SELECT student_name, subject_name, score
FROM student_score_view
WHERE subject_name = 'Python';
```

원래는 `students`, `subjects`, `scores`를 모두 JOIN해야 했습니다. VIEW 덕분에 간단히 조회할 수 있습니다.

## 15. VIEW를 활용한 평균 점수 조회

```sql
SELECT
  subject_name,
  ROUND(AVG(score), 1) AS avg_score
FROM student_score_view
GROUP BY subject_name;
```

VIEW를 만들면 복잡한 JOIN문을 반복하지 않고, 그 위에서 조건·정렬·집계를 이어서 사용할 수 있습니다.

---

## 16. VIEW 사용 시 주의할 점

**1. 실제 데이터를 저장하는 테이블이 아니다**

VIEW는 원본 데이터를 따로 복사해 저장하지 않습니다. 원본 테이블을 조회하는 SELECT문을 저장해 둔 것입니다.

**2. 원본 테이블이 바뀌면 VIEW 결과도 바뀐다**

```sql
INSERT INTO scores (student_id, subject_id, score)
VALUES (1, 1, 77);

SELECT * FROM student_score_view
WHERE student_name = '김부장';
```

VIEW에 데이터를 직접 넣은 것이 아닙니다. 원본 테이블인 `scores`에 넣은 데이터가 VIEW 조회 결과에 보이는 것입니다.

**3. 복잡한 VIEW는 오히려 헷갈릴 수 있다**

VIEW를 너무 많이 만들거나, VIEW 안에 또 다른 VIEW를 겹치면 오히려 이해하기 어려워집니다. 처음에는 자주 쓰는 조회문 하나 정도만 VIEW로 만들어 보는 것이 좋습니다.

**4. VIEW 수정과 원본 데이터 수정을 구분해야 한다**

`CREATE OR REPLACE VIEW`는 VIEW의 SELECT문을 바꾸는 것입니다. 원본 데이터를 바꾸려면 `INSERT`, `UPDATE`, `DELETE`를 사용해야 합니다.

> 💡 **VIEW로 데이터를 수정할 수 있을까?** 단순한 VIEW(한 테이블, 집계 없음)는 `UPDATE`/`INSERT`가 가능한 경우가 있습니다. 하지만 `JOIN`, `GROUP BY`, `DISTINCT`, 집계 함수가 들어간 VIEW는 **읽기 전용**이 됩니다. 오늘 만든 `student_score_view`는 3중 JOIN이라 수정할 수 없습니다. VIEW는 조회용 창으로 생각하는 것이 안전합니다.

---

## 17. VIEW를 언제 사용하면 좋을까?

1. 자주 사용하는 SELECT문이 길 때
2. 여러 테이블 JOIN문을 반복해서 작성해야 할 때
3. 학생 성적표처럼 자주 보는 조회 결과가 있을 때
4. 복잡한 SQL을 짧고 읽기 쉽게 만들고 싶을 때
5. 특정 컬럼만 보여주는 조회용 화면을 만들고 싶을 때

김부장식으로 말하면 이렇습니다.

> **"VIEW는 자주 보는 화면을 즐겨찾기 해두는 느낌입니다. 원본은 그대로 두고, 보기 좋은 창을 하나 만들어 두는 겁니다."**

---

## 18. 오늘 실습 코드 전체 정리

```sql
USE school;

-- 1. 기존 VIEW가 있다면 삭제
DROP VIEW IF EXISTS student_score_view;

-- 2. 기존 JOIN문 확인
SELECT
  s.name AS 학생이름,
  s.grade AS 학년,
  s.class_name AS 학과,
  sub.subject_name AS 과목명,
  sc.score AS 점수
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;

-- 3. VIEW 만들기
CREATE VIEW student_score_view AS
SELECT
  s.name AS student_name,
  s.grade, s.class_name,
  sub.subject_name,
  sc.score
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;

-- 4. VIEW 조회
SELECT * FROM student_score_view;

-- 5. WHERE
SELECT * FROM student_score_view WHERE subject_name = 'SQL';

-- 6. ORDER BY
SELECT * FROM student_score_view ORDER BY score DESC;

-- 7. 필요한 컬럼만
SELECT student_name, subject_name, score FROM student_score_view;

-- 8. VIEW 목록
SHOW FULL TABLES;

-- 9. VIEW 구조
DESC student_score_view;

-- 10. VIEW 정의
SHOW CREATE VIEW student_score_view;

-- 11. VIEW 수정
CREATE OR REPLACE VIEW student_score_view AS
SELECT
  s.name AS student_name,
  s.grade, s.class_name,
  sub.subject_name,
  sc.score AS point
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;

SELECT * FROM student_score_view;

-- 12. 원래 컬럼명으로 되돌리기
CREATE OR REPLACE VIEW student_score_view AS
SELECT
  s.name AS student_name,
  s.grade, s.class_name,
  sub.subject_name,
  sc.score
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;

-- 13. VIEW로 과목별 평균
SELECT subject_name, ROUND(AVG(score), 1) AS avg_score
FROM student_score_view
GROUP BY subject_name;

-- 14. 원본 테이블에 데이터 추가 후 VIEW에서 확인
INSERT INTO scores (student_id, subject_id, score) VALUES (1, 1, 77);
SELECT * FROM student_score_view WHERE student_name = '김부장';

-- 15. VIEW 삭제와 오류 확인
DROP VIEW student_score_view;
SELECT * FROM student_score_view;   -- 오류가 정상

-- 16. 다시 VIEW 만들기
CREATE VIEW student_score_view AS
SELECT
  s.name AS student_name,
  s.grade, s.class_name,
  sub.subject_name,
  sc.score
FROM scores AS sc
JOIN students AS s ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

---

## 김부장의 정리

- `VIEW`는 SELECT문을 저장해 둔 가상의 테이블이다.
- `VIEW`는 실제 데이터를 직접 저장하지 않는다.
- 원본 데이터는 `students`, `subjects`, `scores` 같은 실제 테이블에 있다.
- `CREATE VIEW`로 만들고, SELECT문처럼 조회한다.
- `VIEW`에도 `WHERE`, `ORDER BY`, `GROUP BY`를 사용할 수 있다.
- `SHOW FULL TABLES`로 목록, `DESC`로 구조, `SHOW CREATE VIEW`로 정의를 확인한다.
- `CREATE OR REPLACE VIEW`로 수정하고, `DROP VIEW`로 삭제한다.
- `VIEW`를 삭제해도 원본 테이블 데이터는 삭제되지 않는다.

김부장식으로 다시 정리하면 이렇습니다.

> **VIEW는 복잡한 SELECT문에 이름을 붙여 둔 것입니다. 원본 데이터는 그대로 두고, 자주 보는 결과 화면만 저장해 두는 느낌입니다.**

---

## 마무리

핵심 SQL은 이것이었습니다.

```sql
CREATE VIEW student_score_view AS
SELECT
  s.name AS student_name,
  s.grade,
  s.class_name,
  sub.subject_name,
  sc.score
FROM scores AS sc
JOIN students AS s   ON sc.student_id = s.id
JOIN subjects AS sub ON sc.subject_id = sub.id;
```

이제부터는 긴 JOIN문을 매번 쓰지 않고 간단히 조회할 수 있습니다.

```sql
SELECT * FROM student_score_view;
```

처음에는 VIEW가 테이블처럼 보일 수 있습니다. 하지만 VIEW는 실제 데이터를 복사해서 저장하는 것이 아니라, 원본 테이블을 기준으로 정해진 SELECT문을 실행해 보여주는 **가상의 테이블**입니다.

김부장도 오늘은 긴 JOIN문을 바라보다가 말합니다.

> "매번 이걸 다 치는 건 너무 힘들지. 자주 보는 화면은 VIEW로 저장해 두자."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 19편 서브쿼리와 JOIN 비교](/database/sql-practice-19-subquery-vs-join/) · **20편 · VIEW** · [시리즈 전체 보기](/categories/#database) · [21편 INDEX →](/database/sql-practice-21-index/)

**다음 시간 예고** — [SQL 실습 #21] MySQL INDEX 기초. 데이터가 많아져도 검색이 빠르게 되는 이유, `PRIMARY KEY`가 빠른 이유, 인덱스를 많이 만들면 무조건 좋은지 알아봅니다.
