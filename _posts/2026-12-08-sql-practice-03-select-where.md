---
layout: single
title: "[SQL 실습 #03] SELECT와 WHERE: 원하는 데이터만 정확히 골라내는 조건 검색"
excerpt: "SELECT의 기본 구조부터 비교 연산자, BETWEEN, IN, LIKE, IS NULL, AND/OR 우선순위까지. 초보자가 가장 많이 틀리는 NULL 비교와 괄호 실수를 실제 결과로 비교합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
---

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 2편 데이터베이스와 테이블](/database/sql-practice-02-database-table/) · **3편 · SELECT와 WHERE** · [시리즈 전체 보기](/categories/#database) · [4편 UPDATE와 DELETE →](/database/sql-practice-04-update-delete/)

데이터베이스에 데이터를 넣는 일보다 **꺼내 보는 일**이 훨씬 많습니다. 실제 업무에서 SQL을 쓸 때 90%는 "이 조건에 맞는 데이터 좀 보여줘"입니다. 그 90%를 담당하는 명령이 `SELECT`이고, 그 안에서 조건을 거는 부분이 `WHERE`입니다.

이번 편은 두 단계로 갑니다. 먼저 `SELECT`로 데이터를 꺼내는 기본기를 잡고, 그다음 `WHERE`로 원하는 행만 정확히 골라내는 법을 봅니다. 특히 **NULL 비교**와 **AND/OR 우선순위**는 초보자가 거의 반드시 한 번은 틀리는 부분이라, 결과를 나란히 비교해 확인합니다.

> 💡 **비유** — `SELECT`는 사서에게 "이 책 보여주세요"라고 말하는 일, `WHERE`는 "그중에서 2020년 이후에 나온 것만"처럼 **조건을 붙이는 일**입니다.

---

## 1. SELECT의 기본 구조

`SELECT` 문은 크게 세 덩어리입니다.

```sql
SELECT   보고 싶은 컬럼
FROM     테이블
WHERE    행을 고르는 조건;
```

실제 문장은 이렇게 생겼습니다.

```sql
SELECT name, grade, class_name
FROM students
WHERE grade = 3;
```

| name | grade | class_name |
|---|---:|---|
| 김부장 | 3 | 컴퓨터과 |
| 리눅스 | 3 | 서버반 |
| 이몽룡 | 3 | 데이터베이스반 |
| 그룹이 | 3 | 컴퓨터과 |

`WHERE`를 빼면 모든 행이 나옵니다. `SELECT`는 "무엇을 볼지", `WHERE`는 "어떤 행을 볼지"를 정합니다.

> 💡 SQL은 문장을 **FROM → WHERE → SELECT → ORDER BY → LIMIT** 순서로 처리합니다. 우리가 쓰는 순서(`SELECT`가 먼저)와 실제 처리 순서가 다르다는 점이 뒤에서 별명(alias)이나 `HAVING`을 이해할 때 중요해집니다.

---

## 2. 컬럼 고르기: `*` 대신 이름을 쓰는 습관

```sql
SELECT * FROM students;
```

`*`는 모든 컬럼을 뜻합니다. 연습할 때는 편하지만, 실무에서는 **필요한 컬럼만 적는 것**이 좋습니다.

![students 테이블 전체를 조회한 화면](/assets/images/sql-practice/03-select-all-students.png)

*`SELECT id, name, grade, class_name FROM students;`를 실행한 화면입니다. 위쪽 `mysql>` 프롬프트에 내가 쓴 명령이, 그 아래에 결과 표가 이어집니다. 마지막 줄 `5 rows in set (0.00 sec)`은 "5개 행을 찾았고 0.00초 걸렸다"는 뜻입니다. 결과 표에서 **세로줄은 컬럼, 가로줄은 행**이라고 생각하면 읽기 쉽습니다.*

- 네트워크로 옮기는 데이터가 줄어 빠릅니다.
- 컬럼 순서가 바뀌어도 프로그램이 깨지지 않습니다.
- `TEXT`나 `BLOB`(이미지) 컬럼이 섞여 있으면 `*`는 특히 위험합니다.

```sql
SELECT name, class_name FROM students;
```

### 별명(alias) 붙이기

조회 결과의 컬럼 이름을 바꾸고 싶을 때 `AS`를 씁니다.

```sql
SELECT name AS 이름,
       grade AS 학년,
       class_name AS 학과
FROM students
LIMIT 3;
```

| 이름 | 학년 | 학과 |
|---|---:|---|
| 김부장 | 3 | 컴퓨터과 |
| 혼이 | 1 | 영혼반 |
| 라즈베리 | 2 | 임베디드반 |

`AS`는 생략할 수 있습니다(`name 이름`). 다만 생략하면 가독성이 떨어지고 오타로 컬럼을 잘못 해석하기 쉬워서, **`AS`를 붙이는 습관**을 권합니다. 한글 별명은 결과를 보기 좋게 만들지만, 프로그램에서 받아 쓸 때는 영문 별명이 다루기 편합니다.

### 중복 제거: DISTINCT

```sql
SELECT DISTINCT class_name FROM students;
```

| class_name |
|---|
| 컴퓨터과 |
| 영혼반 |
| 임베디드반 |
| 서버반 |
| 프로그래밍반 |
| 데이터베이스반 |
| SQL반 |
| NULL |

`DISTINCT`는 **결과에서 중복된 행을 하나로** 합칩니다. 전체 학생이 13명인데 학과는 7개(+NULL)라는 것을 한눈에 볼 수 있습니다.

---

## 3. WHERE와 비교 연산자

```sql
SELECT * FROM students
WHERE grade = 3;
```

| 연산자 | 뜻 | 예 |
|---|---|---|
| `=` | 같다 | `grade = 3` |
| `!=` 또는 `<>` | 같지 않다 | `grade != 1` |
| `>` `>=` `<` `<=` | 크다/이상/작다/이하 | `grade >= 2` |
| `BETWEEN a AND b` | a 이상 b 이하 | `grade BETWEEN 1 AND 2` |
| `IN (…)` | 목록 중 하나 | `grade IN (1, 2)` |
| `LIKE` | 패턴 일치 | `name LIKE '김%'` |
| `IS NULL` | 값이 없음 | `grade IS NULL` |

> ⚠️ **SQL에서는 `==`가 아니라 `=`입니다.** `WHERE grade == 3`은 문법 오류입니다. C·자바·파이썬을 하던 사람이 가장 먼저 밟는 지뢰입니다.

문자열은 작은따옴표로 감쌉니다. `class_name = 컴퓨터과`처럼 쓰면 MySQL이 컬럼명으로 해석하려 해서 `ERROR 1054 (42S22): Unknown column '컴퓨터과' in 'where clause'`가 납니다.

```sql
SELECT * FROM students WHERE class_name = '컴퓨터과';
```

![WHERE name = '김부장' 조건으로 한 행만 조회한 화면](/assets/images/sql-practice/03-where-single-row.png)

*`WHERE name = '김부장'`을 붙였더니 결과가 5행에서 1행으로 줄었습니다. 맨 아래 `1 row in set`이 그 증거입니다. `WHERE`는 "표 전체를 보여 주는 명령"이 아니라 **행을 골라내는 필터**라는 점을 이 한 장이 잘 보여 줍니다.*

---

## 4. 여러 조건 묶기: AND, OR, IN

```sql
-- 3학년이면서 컴퓨터과
SELECT * FROM students
WHERE grade = 3 AND class_name = '컴퓨터과';
```

| name | grade | class_name |
|---|---:|---|
| 김부장 | 3 | 컴퓨터과 |
| 그룹이 | 3 | 컴퓨터과 |

```sql
-- 1학년이거나 2학년
SELECT * FROM students
WHERE grade = 1 OR grade = 2;
```

같은 뜻을 `IN`으로 줄여 쓸 수 있습니다.

```sql
SELECT * FROM students
WHERE grade IN (1, 2);
```

```text
같은 결과, 8행
```

`OR`을 여러 번 쓰는 것보다 `IN`이 짧고 읽기 쉽습니다. 세 개 이상일 때 특히 그렇습니다.

```sql
SELECT * FROM students
WHERE class_name IN ('컴퓨터과', '서버반');
```

| name | grade | class_name |
|---|---:|---|
| 김부장 | 3 | 컴퓨터과 |
| 리눅스 | 3 | 서버반 |
| 김코딩 | 1 | 컴퓨터과 |
| 홍길동 | 2 | 컴퓨터과 |
| 그룹이 | 3 | 컴퓨터과 |

---

## 5. BETWEEN: 범위로 찾기

```sql
-- 아래 두 문장은 같은 뜻
SELECT * FROM students WHERE grade >= 1 AND grade <= 2;
SELECT * FROM students WHERE grade BETWEEN 1 AND 2;
```

`BETWEEN a AND b`는 **a와 b를 포함**합니다. `grade=1`, `grade=2` 모두 결과에 들어옵니다.

날짜에도 쓸 수 있습니다. 다만 `DATE` 타입과 `DATETIME` 타입의 차이를 주의해야 합니다.

```sql
-- created_at이 DATETIME일 때: 2026-12-08 하루
SELECT * FROM students
WHERE created_at >= '2026-12-08 00:00:00'
  AND created_at <  '2026-12-09 00:00:00';
```

```sql
-- BETWEEN으로 쓰면 끝 시각을 직접 정해야 함
SELECT * FROM students
WHERE created_at BETWEEN '2026-12-08 00:00:00' AND '2026-12-08 23:59:59';
```

두 번째 방식은 `23:59:59.500`처럼 소수점 초가 있는 값을 놓칩니다. **날짜 범위는 "이상 ~ 미만"(`>= 시작 AND < 다음날`)이 안전**합니다.

---

## 6. LIKE: 글자 패턴으로 찾기

| 패턴 | 뜻 |
|---|---|
| `'김%'` | 김으로 **시작** |
| `'%김'` | 김으로 **끝** |
| `'%김%'` | 김을 **포함** |
| `'_김%'` | 첫 글자 아무거나 + 김으로 시작(총 2글자 이상) |

```sql
SELECT * FROM students WHERE name LIKE '김%';
```

| name | class_name |
|---|---|
| 김부장 | 컴퓨터과 |
| 김코딩 | 컴퓨터과 |

```sql
SELECT * FROM students WHERE class_name LIKE '%반%';
```

`%`는 "아무 글자나 0개 이상", `_`는 "아무 글자나 정확히 1개"입니다. `_`는 자릿수를 맞춰야 할 때 씁니다.

```sql
-- 이름이 정확히 두 글자인 학생
SELECT * FROM students WHERE name LIKE '__';
```

> ⚠️ **`LIKE '%김%'`는 인덱스를 쓰기 어렵습니다.** 앞이 `%`로 시작하면 MySQL이 어디서 시작하는지 알 수 없어 전체를 훑습니다. 데이터가 커지면 검색 속도가 급격히 느려집니다. 이 이야기는 11편(INDEX)에서 자세히 다룹니다.

---

## 7. NULL: 값이 없는 상태

여기가 이번 편의 핵심입니다. `NULL`은 `0`도, 빈 문자열 `''`도 아닙니다. **"값이 없음"**이라는 별도의 상태입니다.

```sql
SELECT * FROM students WHERE grade IS NULL;
```

| id | name | grade | class_name |
|---:|---|---|---|
| 13 | 정보없음 | NULL | NULL |

```sql
SELECT * FROM students WHERE grade = NULL;
```

```text
Empty set (0.00 sec)
```

`= NULL`로는 **절대 찾을 수 없습니다.** SQL에서 `NULL`과의 비교는 `=`, `!=`, `>` 어느 것을 써도 결과가 `NULL`(알 수 없음)이 되고, `WHERE`는 그것을 참으로 보지 않습니다. 반드시 `IS NULL` / `IS NOT NULL`을 씁니다.

```sql
SELECT * FROM students WHERE grade IS NOT NULL;
```

```text
12 rows in set
```

### NULL이 결과를 흔드는 세 가지 장면

| 상황 | 결과 |
|---|---|
| `NOT grade = 1` | grade가 NULL인 행은 **빠짐** |
| `grade NOT IN (1, 2)` | grade가 NULL인 행은 **빠짐** |
| `class_name NOT LIKE '%반%'` | class_name이 NULL인 행은 **빠짐** |

```sql
SELECT * FROM students WHERE class_name NOT LIKE '%반%';
```

| name | class_name |
|---|---|
| 김부장 | 컴퓨터과 |
| 김코딩 | 컴퓨터과 |
| 홍길동 | 컴퓨터과 |
| 그룹이 | 컴퓨터과 |

`정보없음`(class_name이 NULL)은 "반이 포함되지 않은" 게 아니라 **비교 자체가 불가능**해서 빠집니다. NULL까지 포함하려면 조건을 하나 더 붙여야 합니다.

```sql
SELECT * FROM students
WHERE class_name NOT LIKE '%반%'
   OR class_name IS NULL;
```

```text
5 rows in set   -- 컴퓨터과 4명 + 정보없음
```

이건 SQL의 버그가 아니라 논리입니다. "모르는 값이 '반'을 포함하지 않는다"고 단정할 수 없기 때문입니다.

---

## 8. AND와 OR: 우선순위와 괄호

가장 많이 틀리는 부분입니다. 아래 두 문장의 결과가 어떻게 다른지 보세요.

```sql
SELECT * FROM students
WHERE grade = 1 OR grade = 2 AND class_name = '컴퓨터과';
```

| name | grade | class_name |
|---|---:|---|
| 혼이 | 1 | 영혼반 |
| 파이썬 | 1 | 프로그래밍반 |
| 김코딩 | 1 | 컴퓨터과 |
| 홍길동 | 2 | 컴퓨터과 |
| 정렬이 | 1 | SQL반 |

5행이 나왔습니다. 1학년이 전부 나왔기 때문입니다. SQL은 **`AND`를 `OR`보다 먼저** 처리합니다. 그래서 위 문장은 이렇게 해석됩니다.

```text
grade = 1  OR  (grade = 2 AND class_name = '컴퓨터과')
```

의도가 "1·2학년 중 컴퓨터과"였다면 괄호가 필요합니다.

```sql
SELECT * FROM students
WHERE (grade = 1 OR grade = 2) AND class_name = '컴퓨터과';
```

| name | grade | class_name |
|---|---:|---|
| 김코딩 | 1 | 컴퓨터과 |
| 홍길동 | 2 | 컴퓨터과 |

2행입니다. **`AND`와 `OR`를 함께 쓸 때는 항상 괄호를 쓰세요.** 우선순위를 외우는 것보다 괄호를 쓰는 습관이 훨씬 안전합니다. `IN`으로 바꾸면 더 명확합니다.

```sql
SELECT * FROM students
WHERE grade IN (1, 2) AND class_name = '컴퓨터과';
```

---

## 9. 자주 나는 오류

| 오류 / 증상 | 원인 | 해결 |
|---|---|---|
| 아무 반응 없이 프롬프트가 `->`로 바뀜 | 세미콜론 누락 | `;` 입력 |
| `ERROR 1046: No database selected` | `USE` 안 함 | `USE school;` |
| `ERROR 1146: Table 'school.student' doesn't exist` | 테이블명 오타 | `SHOW TABLES;` |
| `ERROR 1054: Unknown column '컴퓨터과'` | 문자열에 따옴표 누락 | `'컴퓨터과'` |
| `ERROR 1064: You have an error in your SQL syntax` | `==` 사용, 절 순서 오류 | `=`로, `SELECT … FROM … WHERE` 순서 확인 |
| 결과가 비어 있음 | `= NULL`로 비교 | `IS NULL` |

```sql
-- 절 순서를 지켜야 합니다
SELECT name FROM students WHERE grade = 3;     -- OK
SELECT name WHERE grade = 3 FROM students;     -- ERROR 1064
```

---

## 10. 연습 문제

배운 것을 손으로 확인해 봅니다. 먼저 정답을 보지 말고 직접 작성해 보세요. (아래 데이터 기준)

**1) 2학년 학생의 이름과 학과를 조회하세요.**

```sql
SELECT name, class_name FROM students WHERE grade = 2;
```

```text
4 rows: 라즈베리/임베디드반, 데이터왕/데이터베이스반, 홍길동/컴퓨터과, 제한이/SQL반
```

**2) '컴퓨터과'가 아닌 학생을 조회하세요.**

```sql
SELECT name, class_name FROM students WHERE class_name <> '컴퓨터과';
```

```text
8 rows
```

여기서 **9행이 아니라 8행**이라는 점이 함정입니다. `class_name`이 NULL인 `정보없음`은 `<>` 비교에서 빠지기 때문입니다. NULL까지 포함하려면 조건을 더해야 합니다.

```sql
SELECT name, class_name FROM students
WHERE class_name <> '컴퓨터과' OR class_name IS NULL;
```

```text
9 rows
```

**3) 이름이 '이'로 끝나는 학생을 조회하세요.**

```sql
SELECT name FROM students WHERE name LIKE '%이';
```

```text
4 rows: 혼이, 정렬이, 제한이, 그룹이
```

**4) 학년 또는 학과가 비어 있는 학생을 조회하세요.**

```sql
SELECT name FROM students WHERE grade IS NULL OR class_name IS NULL;
```

```text
1 row: 정보없음
```

**5) 1학년이면서 SQL반인 학생을 조회하세요.**

```sql
SELECT name FROM students WHERE grade = 1 AND class_name = 'SQL반';
```

```text
1 row: 정렬이
```

**6) 학과별 학생 수를 많은 순으로 조회하세요.** (6편 예고)

```sql
SELECT class_name, COUNT(*) AS 인원
FROM students
GROUP BY class_name
ORDER BY 인원 DESC;
```

정답을 맞히는 것보다, **틀렸을 때 왜 틀렸는지**를 확인하는 편이 오래 남습니다. 특히 2번처럼 NULL이 끼어드는 문제는 실무에서도 자주 사고를 냅니다.

---

## 11. 오늘 실습 전체 코드

새 환경에서 아래를 실행하면 이번 편 실습 상태가 됩니다.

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

INSERT INTO students (name, grade, class_name) VALUES
 ('김부장', 3, '컴퓨터과'),
 ('혼이', 1, '영혼반'),
 ('라즈베리', 2, '임베디드반'),
 ('리눅스', 3, '서버반'),
 ('파이썬', 1, '프로그래밍반'),
 ('김코딩', 1, '컴퓨터과'),
 ('데이터왕', 2, '데이터베이스반'),
 ('홍길동', 2, '컴퓨터과'),
 ('이몽룡', 3, '데이터베이스반'),
 ('정렬이', 1, 'SQL반'),
 ('제한이', 2, 'SQL반'),
 ('그룹이', 3, '컴퓨터과'),
 ('정보없음', NULL, NULL);

SELECT * FROM students;
SELECT name, class_name FROM students WHERE grade = 3;
SELECT * FROM students WHERE class_name = '컴퓨터과';
SELECT * FROM students WHERE grade BETWEEN 1 AND 2;
SELECT * FROM students WHERE grade IN (1, 2);
SELECT * FROM students WHERE name LIKE '김%';
SELECT * FROM students WHERE class_name LIKE '%반%';
SELECT * FROM students WHERE grade IS NULL;
SELECT * FROM students WHERE class_name NOT LIKE '%반%' OR class_name IS NULL;
SELECT * FROM students
 WHERE (grade = 1 OR grade = 2) AND class_name = '컴퓨터과';
SELECT COUNT(*) FROM students;
```

---

## 마무리

- `SELECT 컬럼 FROM 테이블 WHERE 조건`이 조회의 기본형이다.
- `BETWEEN`은 양끝을 포함하고, 날짜 범위는 "이상 ~ 미만"이 안전하다.
- `LIKE`의 `%`는 0글자 이상, `_`는 정확히 1글자다.
- `NULL`은 `=`로 비교할 수 없고 `IS NULL`을 써야 한다. `NOT`, `NOT IN`, `NOT LIKE`에서 NULL 행은 조용히 빠진다.
- `AND`가 `OR`보다 먼저 처리되므로, 섞어 쓸 때는 **괄호**를 쓴다.

다음 편에서는 데이터를 **고치고 지우는** 방법(`UPDATE`, `DELETE`, `TRUNCATE`)을 다룹니다. `WHERE`를 빼먹으면 테이블 전체가 바뀌는 무서운 명령이라, "먼저 `SELECT`로 확인하기"라는 안전 수칙을 함께 익힙니다.

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 2편 데이터베이스와 테이블](/database/sql-practice-02-database-table/) · **3편 · SELECT와 WHERE** · [시리즈 전체 보기](/categories/#database) · [4편 UPDATE와 DELETE →](/database/sql-practice-04-update-delete/)
