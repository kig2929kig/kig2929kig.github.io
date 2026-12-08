---
layout: single
title: "[SQL 실습 #05] ORDER BY·LIMIT·OFFSET과 집계 함수: 정렬, 페이지 나누기, 통계 한 번에"
excerpt: "조회 결과를 원하는 순서로 정렬하고 원하는 개수만 잘라 오는 ORDER BY·LIMIT·OFFSET, 그리고 여러 행을 하나의 숫자로 요약하는 COUNT·SUM·AVG·MAX·MIN을 예제로 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 데이터 분석]
---

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 4편 UPDATE와 DELETE](/database/sql-practice-04-update-delete/) · **5편 · 정렬과 집계** · [시리즈 전체 보기](/categories/#database) · [6편 GROUP BY와 HAVING →](/database/sql-practice-06-group-by-having/)

"최근 가입한 회원 10명만 보여줘", "점수 높은 순으로 3명 뽑아줘", "전체 평균은 얼마야?" — 실무에서 가장 자주 나오는 요청입니다. 앞의 두 개는 **정렬 + 개수 제한**, 마지막은 **집계 함수**로 해결합니다. 이번 편에서 이 세 가지를 한 번에 정리합니다.

먼저 성적을 다룰 수 있도록 점수 컬럼을 추가합니다. (`ALTER TABLE`은 7편에서 자세히 다룹니다.)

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
 ('김부장', 3, '컴퓨터과'), ('혼이', 1, '영혼반'), ('라즈베리', 2, '임베디드반'),
 ('리눅스', 3, '서버반'), ('파이썬', 1, '프로그래밍반'), ('김코딩', 1, '컴퓨터과'),
 ('데이터왕', 2, '데이터베이스반'), ('홍길동', 2, '컴퓨터과'), ('이몽룡', 3, '데이터베이스반'),
 ('정렬이', 1, 'SQL반'), ('제한이', 2, 'SQL반'), ('그룹이', 3, '컴퓨터과'),
 ('정보없음', NULL, NULL);

ALTER TABLE students ADD score INT;

UPDATE students SET score = 85 WHERE name = '김부장';
UPDATE students SET score = 90 WHERE name = '혼이';
UPDATE students SET score = 78 WHERE name = '라즈베리';
UPDATE students SET score = 88 WHERE name = '리눅스';
UPDATE students SET score = 95 WHERE name = '파이썬';
UPDATE students SET score = 82 WHERE name = '김코딩';
UPDATE students SET score = 91 WHERE name = '데이터왕';
UPDATE students SET score = 76 WHERE name = '홍길동';
UPDATE students SET score = 89 WHERE name = '이몽룡';
UPDATE students SET score = 84 WHERE name = '제한이';
UPDATE students SET score = 92 WHERE name = '그룹이';
-- 정렬이와 정보없음은 점수를 넣지 않아 NULL로 남습니다.
```

| id | name | grade | class_name | score |
|---:|---|---:|---|---:|
| 1 | 김부장 | 3 | 컴퓨터과 | 85 |
| 2 | 혼이 | 1 | 영혼반 | 90 |
| 3 | 라즈베리 | 2 | 임베디드반 | 78 |
| 4 | 리눅스 | 3 | 서버반 | 88 |
| 5 | 파이썬 | 1 | 프로그래밍반 | 95 |
| 6 | 김코딩 | 1 | 컴퓨터과 | 82 |
| 7 | 데이터왕 | 2 | 데이터베이스반 | 91 |
| 8 | 홍길동 | 2 | 컴퓨터과 | 76 |
| 9 | 이몽룡 | 3 | 데이터베이스반 | 89 |
| 10 | 정렬이 | 1 | SQL반 | NULL |
| 11 | 제한이 | 2 | SQL반 | 84 |
| 12 | 그룹이 | 3 | 컴퓨터과 | 92 |
| 13 | 정보없음 | NULL | NULL |

![score 컬럼을 추가하고 값을 넣은 students 테이블](/assets/images/sql-practice/05-score-table-null.png)

*`ALTER TABLE students ADD score INT;`로 점수 칸을 만들고 값을 채운 뒤 전체를 조회한 화면입니다. `정렬이`의 `score`가 `NULL`로 보이는 것이 핵심입니다. 이 한 행이 뒤에서 `COUNT(*)`와 `COUNT(score)`를 가르고, `AVG` 값까지 바꿉니다.*

---

## 1. ORDER BY: 정렬

```sql
SELECT id, name, grade, score
FROM students
ORDER BY grade;
```

`ORDER BY`를 쓰지 않으면 **결과 순서는 보장되지 않습니다.** 지금은 `id` 순서로 나오는 것처럼 보이지만, MySQL이 내부 사정에 따라 얼마든지 다른 순서로 돌려줄 수 있습니다. "순서가 중요하면 반드시 `ORDER BY`를 쓴다"가 첫 번째 규칙입니다.

### ASC와 DESC

```sql
SELECT id, name, grade, score FROM students ORDER BY grade ASC;   -- 오름차순(기본)
SELECT id, name, grade, score FROM students ORDER BY grade DESC;  -- 내림차순
```

`ASC`는 생략할 수 있습니다. `ORDER BY grade` = `ORDER BY grade ASC`입니다.

> ⚠️ **NULL의 위치** — MySQL은 `ASC`에서 NULL을 **맨 앞**, `DESC`에서 **맨 뒤**에 놓습니다. "학년 순"으로 정렬했는데 NULL 행이 첫 줄에 오면 당황하지 마세요. NULL을 뒤로 보내고 싶다면 `ORDER BY grade IS NULL, grade` 같은 기법을 씁니다(MySQL에서는 `grade IS NULL`이 0/1로 평가됩니다).

### 여러 기준으로 정렬

```sql
SELECT id, name, grade, score
FROM students
ORDER BY grade ASC, score DESC;
```

| id | name | grade | score |
|---:|---|---:|---:|
| 13 | 정보없음 | NULL | NULL |
| 5 | 파이썬 | 1 | 95 |
| 2 | 혼이 | 1 | 90 |
| 6 | 김코딩 | 1 | 82 |
| 10 | 정렬이 | 1 | NULL |
| 7 | 데이터왕 | 2 | 91 |
| 11 | 제한이 | 2 | 84 |
| 3 | 라즈베리 | 2 | 78 |
| 8 | 홍길동 | 2 | 76 |
| 12 | 그룹이 | 3 | 92 |
| 9 | 이몽룡 | 3 | 89 |
| 4 | 리눅스 | 3 | 88 |
| 1 | 김부장 | 3 | 85 |

정렬 기준은 **왼쪽부터 차례로** 적용됩니다. 먼저 학년으로 묶고, 같은 학년 안에서 점수 내림차순으로 정렬합니다. 각 기준마다 `ASC`/`DESC`를 따로 지정할 수 있습니다.

### 컬럼 순서 대신 별명 사용

```sql
SELECT class_name, ROUND(AVG(score), 1) AS 평균
FROM students
GROUP BY class_name
ORDER BY 평균 DESC;
```

`ORDER BY`에서는 `SELECT`에서 붙인 별명을 그대로 쓸 수 있습니다. (`GROUP BY`는 별명을 쓸 수 없습니다. 다음 편에서 다룹니다.)

---

## 2. LIMIT: 몇 개만 가져오기

```sql
SELECT id, name, score
FROM students
ORDER BY score DESC
LIMIT 3;
```

| id | name | score |
|---:|---|---:|
| 5 | 파이썬 | 95 |
| 12 | 그룹이 | 92 |
| 7 | 데이터왕 | 91 |

"점수 상위 3명"을 뽑았습니다. `LIMIT`은 **정렬한 뒤에** 적용되므로 `ORDER BY`와 함께 써야 의미가 있습니다.

```sql
-- 위험: 정렬이 없으면 "아무 3명"
SELECT id, name FROM students LIMIT 3;
```

이 결과는 지금은 `id` 1~3이 나올 수 있지만, 보장되지 않습니다. **`LIMIT`을 쓸 때는 `ORDER BY`를 함께 쓰는 습관**이 필요합니다.

![ORDER BY id DESC LIMIT 3 실행 결과](/assets/images/sql-practice/05-order-by-limit.png)

*`ORDER BY id DESC LIMIT 3;`를 실행한 화면입니다. `id`가 큰 순서대로 정렬한 뒤 **앞의 3행만** 잘라 보여 줍니다. 게시판의 "최신 글 3개"가 바로 이 모양입니다. 정렬을 빼면 `LIMIT 3`은 "아무 3개"가 되어 버립니다.*

---

## 3. OFFSET: 건너뛰고 가져오기 (페이지 나누기)

게시판의 2페이지, 3페이지를 만들 때 씁니다.

```sql
SELECT id, name
FROM students
ORDER BY id
LIMIT 5 OFFSET 5;
```

| id | name |
|---:|---|
| 6 | 김코딩 |
| 7 | 데이터왕 |
| 8 | 홍길동 |
| 9 | 이몽룡 |
| 10 | 정렬이 |

`OFFSET 5`는 **앞에서 5행을 건너뛰고** 그다음 5행을 가져오라는 뜻입니다.

![LIMIT 3 OFFSET 3 실행 결과](/assets/images/sql-practice/05-limit-offset.png)

*`ORDER BY id ASC LIMIT 3 OFFSET 3;`의 결과입니다. 정렬은 1번부터 되어 있지만, 앞의 3행(1·2·3번)을 건너뛰었기 때문에 **4·5·6번**이 나옵니다. `OFFSET`이 커질수록 시작 지점이 뒤로 밀립니다. 가운데 `3 rows in set`도 그대로 3행입니다.*

### 페이지 번호로 계산하기

```text
OFFSET = (페이지번호 - 1) × 페이지당 개수
```

| 페이지 | LIMIT / OFFSET | 결과 |
|---|---|---|
| 1페이지 | `LIMIT 5 OFFSET 0` | id 1~5 |
| 2페이지 | `LIMIT 5 OFFSET 5` | id 6~10 |
| 3페이지 | `LIMIT 5 OFFSET 10` | id 11~13 (3행) |

```sql
SELECT id, name FROM students ORDER BY id LIMIT 5 OFFSET 10;
```

```text
| id | name     |
| 11 | 제한이   |
| 12 | 그룹이   |
| 13 | 정보없음 |
```

마지막 페이지는 3행만 나옵니다. 정상입니다.

### LIMIT의 다른 표기법

MySQL은 `LIMIT 건너뛸개수, 가져올개수` 형식도 지원합니다.

```sql
-- 아래 두 문장은 같은 뜻
SELECT id, name FROM students ORDER BY id LIMIT 3 OFFSET 6;
SELECT id, name FROM students ORDER BY id LIMIT 6, 3;
```

`LIMIT 6, 3`은 "6개를 건너뛰고 3개"입니다. 순서가 반대라서 헷갈리기 쉽습니다. 이 시리즈에서는 **`LIMIT n OFFSET m`** 형식으로 통일합니다.

> ⚠️ **OFFSET이 커지면 느려집니다.** `LIMIT 5 OFFSET 100000`은 앞의 10만 행을 읽고 버린 뒤 5행을 가져옵니다. 실제 서비스에서는 "마지막으로 본 id보다 큰 값"을 조건으로 쓰는 방식(커서 페이지네이션)을 씁니다.
> ```sql
> SELECT id, name FROM students WHERE id > 10 ORDER BY id LIMIT 5;
> ```

---

## 4. 집계 함수: 여러 행을 하나로

집계 함수는 **여러 행을 계산해 하나의 값**으로 만듭니다.

| 함수 | 뜻 | 예 |
|---|---|---|
| `COUNT` | 개수 | `COUNT(*)` |
| `SUM` | 합계 | `SUM(score)` |
| `AVG` | 평균 | `AVG(score)` |
| `MAX` | 최댓값 | `MAX(score)` |
| `MIN` | 최솟값 | `MIN(score)` |

```sql
SELECT COUNT(*) AS 전체인원,
       COUNT(score) AS 점수입력,
       SUM(score) AS 합계,
       ROUND(AVG(score), 1) AS 평균,
       MAX(score) AS 최고,
       MIN(score) AS 최저
FROM students;
```

| 전체인원 | 점수입력 | 합계 | 평균 | 최고 | 최저 |
|---:|---:|---:|---:|---:|---:|
| 13 | 11 | 950 | 86.4 | 95 | 76 |

### COUNT(*)와 COUNT(컬럼)은 다르다

가장 많이 헷갈리는 부분입니다.

```sql
SELECT COUNT(*) FROM students;       -- 13
SELECT COUNT(score) FROM students;   -- 11
```

| 표현 | 세는 대상 |
|---|---|
| `COUNT(*)` | **행 전체** (NULL 있어도 셈) |
| `COUNT(score)` | `score`가 **NULL이 아닌** 행만 |
| `COUNT(DISTINCT class_name)` | 중복 제거한 값의 개수 |

"출석부에 이름이 몇 명 있는지"와 "점수를 제출한 학생이 몇 명인지"의 차이입니다.

### NULL은 계산에서 빠진다

`SUM`, `AVG`, `MAX`, `MIN` 모두 **NULL 행을 제외**하고 계산합니다.

```text
SUM(score)  = 85+90+78+88+95+82+91+76+89+84+92 = 950
AVG(score)  = 950 ÷ 11 = 86.36…  → 86.4
```

13명인데 11로 나눈 값입니다. 만약 미입력자를 **0점으로 보고** 평균을 내고 싶다면 `IFNULL`로 바꿔 줍니다.

```sql
SELECT ROUND(AVG(IFNULL(score, 0)), 1) AS null포함평균 FROM students;
```

```text
| null포함평균 |
|--------------|
|         73.1 |
```

`950 ÷ 13 = 73.07…`입니다. **"NULL을 제외할 것인가, 0으로 볼 것인가"** 는 통계의 의미를 바꾸는 결정입니다. 점수 미입력자를 0점으로 처리하면 평균이 13점 넘게 떨어집니다. 보고서를 만들 때 이 차이를 반드시 확인하세요.

### ROUND로 보기 좋게

`AVG`는 소수점이 길게 나옵니다. `ROUND(값, 자릿수)`로 정리합니다.

```sql
SELECT ROUND(AVG(score), 1) AS 평균,   -- 소수 첫째 자리까지
       ROUND(AVG(score), 0) AS 정수평균 -- 소수점 없이
FROM students;
```

### WHERE와 함께 쓰기

집계 함수는 `WHERE`로 대상을 좁힌 뒤 계산할 수 있습니다.

```sql
SELECT COUNT(*) AS 팔십점이상 FROM students WHERE score >= 80;
```

```text
| 팔십점이상 |
|-----------|
|         9 |
```

```sql
SELECT MAX(score) AS 최고, MIN(score) AS 최저
FROM students
WHERE grade = 1;
```

| 최고 | 최저 |
|---:|---:|
| 95 | 82 |

`WHERE`가 먼저 행을 고르고, 그 행들에 집계 함수가 적용됩니다. 처리 순서(`FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`)를 기억하면 헷갈리지 않습니다.

---

## 5. 자주 하는 실수

| 실수 | 결과 | 해결 |
|---|---|---|
| `ORDER BY`를 `FROM` 앞에 씀 | `ERROR 1064` | `SELECT … FROM … WHERE … ORDER BY …` |
| `LIMIT`을 `ORDER BY` 앞에 씀 | `ERROR 1064` | 순서 지키기 |
| `OFFSET`만 단독 사용 | `ERROR 1064` | `LIMIT`과 함께 |
| 정렬 없이 `LIMIT` | 결과 순서가 매번 달라짐 | `ORDER BY` 추가 |
| `COUNT(*)`와 `COUNT(col)` 혼동 | 인원 수가 다르게 나옴 | NULL 포함 여부 확인 |
| 문자 컬럼에 `SUM`/`AVG` | 0 또는 경고 | 숫자 컬럼인지 확인 |
| 페이지 계산 오류 | 1페이지와 2페이지에 같은 행 | `(페이지-1) × 개수` |

```sql
-- 자주 하는 실수: OFFSET 단독
SELECT id, name FROM students OFFSET 5;
```

```text
ERROR 1064 (42000): You have an error in your SQL syntax; ...
```

---

## 6. 오늘 실습 전체 코드

```sql
USE school;
SELECT id, name, grade, score FROM students ORDER BY grade ASC, score DESC;
SELECT id, name, score FROM students ORDER BY score DESC LIMIT 3;
SELECT id, name FROM students ORDER BY id LIMIT 5 OFFSET 5;
SELECT id, name FROM students ORDER BY id LIMIT 5 OFFSET 10;
SELECT COUNT(*) AS 전체, COUNT(score) AS 점수입력, SUM(score) AS 합계,
       ROUND(AVG(score), 1) AS 평균, MAX(score) AS 최고, MIN(score) AS 최저
FROM students;
SELECT ROUND(AVG(IFNULL(score, 0)), 1) AS null포함평균 FROM students;
```

---

## 마무리

- `ORDER BY 컬럼 [ASC|DESC], …` — 순서가 중요하면 반드시 쓴다. NULL은 ASC에서 앞, DESC에서 뒤.
- `LIMIT n OFFSET m` — `OFFSET = (페이지-1) × n`. `LIMIT m, n`은 순서가 반대라 헷갈린다.
- 집계 함수는 여러 행을 하나로 요약하며, **NULL은 계산에서 빠진다.**
- `COUNT(*)`는 행 수, `COUNT(컬럼)`은 값이 있는 행 수.
- NULL을 0으로 보려면 `IFNULL(컬럼, 0)`.

다음 편에서는 "학년별 평균", "학과별 인원"처럼 **그룹으로 묶어서 집계하는** `GROUP BY`와, 그 결과에 조건을 거는 `HAVING`을 다룹니다. `WHERE`와 `HAVING`의 차이가 이 시리즈에서 가장 자주 헷갈리는 지점입니다.

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 4편 UPDATE와 DELETE](/database/sql-practice-04-update-delete/) · **5편 · 정렬과 집계** · [시리즈 전체 보기](/categories/#database) · [6편 GROUP BY와 HAVING →](/database/sql-practice-06-group-by-having/)
