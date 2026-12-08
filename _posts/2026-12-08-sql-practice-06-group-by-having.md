---
layout: single
title: "[SQL 실습 #06] GROUP BY와 HAVING: 학년별·학과별로 묶어서 집계하기"
excerpt: "같은 값을 가진 행끼리 묶어 통계를 내는 GROUP BY, 그리고 그 결과에 조건을 거는 HAVING을 정리합니다. WHERE와 HAVING의 차이, NULL 그룹, ONLY_FULL_GROUP_BY 오류까지 예제로 확인합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 데이터 분석]
---

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 5편 정렬과 집계](/database/sql-practice-05-order-by-limit-aggregate/) · **6편 · GROUP BY와 HAVING** · [시리즈 전체 보기](/categories/#database) · [7편 키와 제약조건 →](/database/sql-practice-07-primary-key-constraints-alter/)

5편에서 `AVG(score)`로 전체 평균을 구했습니다. 그런데 실무에서 더 자주 필요한 것은 **"학년별 평균"**, **"학과별 인원"** 처럼 **그룹별 통계**입니다. 이때 쓰는 것이 `GROUP BY`이고, 그 결과에 조건을 거는 것이 `HAVING`입니다.

두 문법은 어렵지 않지만, `WHERE`와 `HAVING`을 헷갈리면 결과가 조용히 틀어집니다. 이번 편에서 확실히 갈라 둡니다.

5편의 데이터를 그대로 씁니다. 아직 만들지 않았다면 아래 블록을 먼저 실행하세요.

```sql
USE school;
DROP TABLE IF EXISTS students;
CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50),
  score      INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
INSERT INTO students (name, grade, class_name, score) VALUES
 ('김부장', 3, '컴퓨터과', 85), ('혼이', 1, '영혼반', 90), ('라즈베리', 2, '임베디드반', 78),
 ('리눅스', 3, '서버반', 88), ('파이썬', 1, '프로그래밍반', 95), ('김코딩', 1, '컴퓨터과', 82),
 ('데이터왕', 2, '데이터베이스반', 91), ('홍길동', 2, '컴퓨터과', 76), ('이몽룡', 3, '데이터베이스반', 89),
 ('정렬이', 1, 'SQL반', NULL), ('제한이', 2, 'SQL반', 84), ('그룹이', 3, '컴퓨터과', 92),
 ('정보없음', NULL, NULL, NULL);
```

---

## 1. GROUP BY의 사고방식

`GROUP BY`는 **"같은 값을 가진 행끼리 상자에 담는다"**고 생각하면 쉽습니다.

```sql
SELECT grade, COUNT(*) AS 학생수
FROM students
GROUP BY grade;
```

```text
1. students 테이블을 본다
2. grade 값이 같은 행끼리 묶는다  → [NULL] [1학년 4명] [2학년 4명] [3학년 4명]
3. 각 묶음마다 COUNT(*)를 센다
```

| grade | 학생수 |
|---|---:|
| NULL | 1 |
| 1 | 4 |
| 2 | 4 |
| 3 | 4 |

`SELECT`에 적은 `grade`는 **그룹의 대표값**이고, `COUNT(*)`는 **그룹 안의 행 수**입니다. 이 역할 분담이 `GROUP BY`의 전부입니다.

---

## 2. 기본 문법과 여러 집계

```sql
SELECT   그룹기준컬럼, 집계함수(...)
FROM     테이블
GROUP BY 그룹기준컬럼;
```

집계 함수는 여러 개를 한 번에 쓸 수 있습니다.

```sql
SELECT grade,
       COUNT(*)              AS 인원,
       COUNT(score)          AS 점수입력,
       SUM(score)            AS 합계,
       ROUND(AVG(score), 1)  AS 평균,
       MAX(score)            AS 최고,
       MIN(score)            AS 최저
FROM students
GROUP BY grade
ORDER BY grade;
```

| grade | 인원 | 점수입력 | 합계 | 평균 | 최고 | 최저 |
|---|---:|---:|---:|---:|---:|---:|
| NULL | 1 | 0 | NULL | NULL | NULL | NULL |
| 1 | 4 | 3 | 267 | 89.0 | 95 | 82 |
| 2 | 4 | 4 | 329 | 82.3 | 91 | 76 |
| 3 | 4 | 4 | 354 | 88.5 | 92 | 85 |

여기서 세 가지를 확인할 수 있습니다.

1. **`COUNT(*)`와 `COUNT(score)`가 다릅니다.** 1학년은 4명인데 점수는 3명만 있습니다(정렬이 NULL).
2. **평균은 점수가 있는 행만으로 계산합니다.** 1학년 평균 89.0은 `(90+95+82)÷3`입니다.
3. **NULL 그룹**이 따로 생깁니다. 학년이 비어 있는 정보없음 1명이 `grade = NULL` 그룹으로 묶였습니다. 집계할 값이 없으니 결과도 NULL입니다.

![학과별 COUNT(*)와 COUNT(score)를 나란히 비교한 화면](/assets/images/sql-practice/06-count-star-vs-count-col.png)

*`COUNT(*) AS 전체학생수, COUNT(score) AS 점수입력수`를 학과별로 계산한 화면입니다. 대부분의 학과는 두 숫자가 같지만, 맨 아래 **SQL반만 2 / 1**로 다릅니다. 점수가 비어 있는 학생이 한 명 있다는 뜻입니다. 이 두 숫자가 벌어지는 곳을 찾으면 "입력이 빠진 데이터"가 바로 드러납니다.*

> 💡 `GROUP BY grade`의 결과는 학년 순으로 나오지 않을 수 있습니다. **순서를 원하면 `ORDER BY`를 붙이세요.**

---

## 3. 학과별로 묶어 보기

```sql
SELECT class_name, COUNT(*) AS 인원
FROM students
GROUP BY class_name
ORDER BY 인원 DESC, class_name;
```

| class_name | 인원 |
|---|---:|
| 컴퓨터과 | 4 |
| SQL반 | 2 |
| 데이터베이스반 | 2 |
| NULL | 1 |
| 서버반 | 1 |
| 영혼반 | 1 |
| 임베디드반 | 1 |
| 프로그래밍반 | 1 |

학과별 평균도 같은 방식입니다.

![학과별 인원을 센 화면](/assets/images/sql-practice/06-group-by-class-count.png)

*`SELECT class_name, COUNT(*) AS 학생수 FROM students GROUP BY class_name;`의 결과입니다. 학과 이름이 같은 학생끼리 묶여 7행이 나왔고, `컴퓨터과`만 4명으로 가장 많습니다. 본문 표에는 학과가 비어 있는 학생 1명이 `NULL` 그룹으로 한 행 더 있습니다. `GROUP BY`를 쓰지 않았다면 “13명” 한 줄만 나왔을 것입니다.*

```sql
SELECT class_name, ROUND(AVG(score), 1) AS 평균
FROM students
GROUP BY class_name
ORDER BY 평균 DESC;
```

| class_name | 평균 |
|---|---:|
| 프로그래밍반 | 95.0 |
| 영혼반 | 90.0 |
| 데이터베이스반 | 90.0 |
| 서버반 | 88.0 |
| SQL반 | 84.0 |
| 컴퓨터과 | 83.8 |
| 임베디드반 | 78.0 |
| NULL | NULL |

`ORDER BY 평균 DESC`에서 NULL 그룹이 맨 뒤로 갔습니다(5편에서 본 DESC의 NULL 위치). 인원이 1명뿐인 학과의 평균은 그 학생의 점수와 같으므로, **인원이 적은 그룹의 평균은 해석에 주의**해야 합니다.

![학과별 평균 점수를 구한 화면](/assets/images/sql-practice/06-group-by-class-avg.png)

*`ROUND(AVG(score), 1) AS 평균점수`로 학과별 평균을 구한 화면입니다. `프로그래밍반 95.0`은 학생이 1명뿐이라 그 학생의 점수와 같고, `컴퓨터과 83.8`은 4명의 점수를 합쳐 나눈 값입니다. 같은 “평균”이라도 뒤에 몇 명이 있는지를 함께 봐야 합니다.*

---

## 4. WHERE와 GROUP BY를 함께 쓰기

`WHERE`는 **그룹으로 묶기 전에** 행을 고릅니다. "2학년 이하만 대상으로 학과별 평균" 같은 요청입니다.

```sql
SELECT class_name, ROUND(AVG(score), 1) AS 평균
FROM students
WHERE grade <= 2
GROUP BY class_name
ORDER BY 평균 DESC;
```

| class_name | 평균 |
|---|---:|
| 프로그래밍반 | 95.0 |
| 데이터베이스반 | 91.0 |
| 영혼반 | 90.0 |
| SQL반 | 84.0 |
| 컴퓨터과 | 79.0 |
| 임베디드반 | 78.0 |

처리 순서는 `FROM → WHERE → GROUP BY → 집계 → HAVING → SELECT → ORDER BY → LIMIT`입니다. `WHERE`가 먼저 행을 줄이고, 남은 행으로 그룹을 만듭니다.

---

## 5. HAVING: 그룹 결과에 조건 걸기

"인원이 4명 이상인 학년만"처럼 **집계 결과**에 조건을 걸 때는 `HAVING`을 씁니다.

```sql
SELECT grade, COUNT(*) AS 인원
FROM students
GROUP BY grade
HAVING COUNT(*) >= 4;
```

| grade | 인원 |
|---|---:|
| 1 | 4 |
| 2 | 4 |
| 3 | 4 |

평균이 85 이상인 학년만 보고 싶다면 이렇게 합니다.

```sql
SELECT grade, ROUND(AVG(score), 1) AS 평균
FROM students
GROUP BY grade
HAVING AVG(score) >= 85;
```

| grade | 평균 |
|---|---:|
| 1 | 89.0 |
| 3 | 88.5 |

![HAVING으로 걸러낸 뒤 ORDER BY까지 붙인 화면](/assets/images/sql-practice/06-having-avg-order.png)

*`GROUP BY class_name HAVING AVG(score) >= 85 ORDER BY 평균점수 DESC`를 실행한 화면입니다. 학과 7개 중 평균이 85 이상인 4개만 남았고, 그 안에서 다시 높은 순서로 정렬되었습니다. `WHERE`가 아니라 `HAVING`을 쓴 이유는 **조건이 “평균”이라는 집계 결과**에 걸려 있기 때문입니다.*

### WHERE로는 왜 안 되나?

```sql
SELECT grade, AVG(score) FROM students WHERE AVG(score) >= 85 GROUP BY grade;
```

```text
ERROR 1111 (HY000): Invalid use of group function
```

`WHERE`가 실행되는 시점에는 아직 그룹이 만들어지지 않았고 평균도 계산되지 않았습니다. **"행에 대한 조건은 WHERE, 그룹 결과에 대한 조건은 HAVING"** 입니다.

| 구분 | WHERE | HAVING |
|---|---|---|
| 대상 | 개별 행 | 그룹(집계 결과) |
| 실행 시점 | GROUP BY **전** | GROUP BY **후** |
| 집계 함수 | 사용 불가 | 사용 가능 |
| 예 | `WHERE grade = 1` | `HAVING COUNT(*) >= 4` |

둘을 함께 쓸 수도 있습니다. "1·2학년 중에서, 2명 이상인 학과의 평균"처럼요.

```sql
SELECT class_name, COUNT(*) AS 인원, ROUND(AVG(score), 1) AS 평균
FROM students
WHERE grade <= 2
GROUP BY class_name
HAVING COUNT(*) >= 2
ORDER BY 평균 DESC;
```

| class_name | 인원 | 평균 |
|---|---:|---:|
| SQL반 | 2 | 84.0 |
| 컴퓨터과 | 2 | 79.0 |

---

## 6. GROUP BY에서 자주 나는 오류

### ONLY_FULL_GROUP_BY

MySQL 8.0의 기본 설정(`sql_mode`)에는 `ONLY_FULL_GROUP_BY`가 들어 있습니다. 그래서 **그룹 기준에 없는 컬럼을 `SELECT`에 그냥 쓰면 오류**가 납니다.

```sql
SELECT grade, name, COUNT(*)
FROM students
GROUP BY grade;
```

```text
ERROR 1055 (42000): Expression #2 of SELECT list is not in GROUP BY clause
and contains nonaggregated column 'school.students.name' which is not
functionally dependent on columns in GROUP BY clause; this is incompatible
with sql_mode=only_full_group_by
```

의미는 이렇습니다. "1학년 그룹에는 4명이 있는데, `name`에 그중 **누구의 이름**을 넣어야 하는가?" 답이 없으므로 MySQL이 거부합니다.

해결책은 세 가지입니다.

```sql
-- 1) 그룹 기준에 넣는다
SELECT grade, name, COUNT(*) FROM students GROUP BY grade, name;

-- 2) 집계 함수로 감싼다
SELECT grade, MIN(name) AS 예시이름, COUNT(*) FROM students GROUP BY grade;

-- 3) 정말 필요하면 sql_mode를 바꾼다(권장하지 않음)
SELECT @@sql_mode;
SET SESSION sql_mode = 'STRICT_TRANS_TABLES,NO_ENGINE_SUBSTITUTION';
```

> ⚠️ 3번은 "아무 이름이나 나와도 된다"는 뜻이 되어 결과를 신뢰할 수 없게 만듭니다. **1번이나 2번으로 해결**하세요. 이 오류는 오히려 잘못된 쿼리를 잡아 주는 안전장치입니다.

### 그 밖의 실수

| 실수 | 증상 | 해결 |
|---|---|---|
| `GROUP BY`를 빼고 집계 | 전체 1행만 나옴 | 그룹 기준 컬럼 추가 |
| `ORDER BY`를 `GROUP BY`보다 앞에 씀 | `ERROR 1064` | 순서 지키기 |
| `HAVING`에 별명 사용 | MySQL은 허용(Oracle 등은 불가) | 표준은 집계식 그대로 쓰기 |
| `WHERE`에 집계 함수 | `ERROR 1111` | `HAVING`으로 옮기기 |

> 💡 `HAVING`에 별명을 쓰는 것은 MySQL에서는 동작하지만 표준 SQL은 아닙니다. 다른 DB로 옮길 가능성이 있다면 `HAVING AVG(score) >= 85`처럼 식을 그대로 쓰는 편이 안전합니다.

---

## 7. 실전 패턴: 순위 매기기

"학과별 평균을 구해서 높은 순으로 3개만" 같은 요청은 `GROUP BY → HAVING → ORDER BY → LIMIT`의 조합입니다.

```sql
SELECT class_name, COUNT(*) AS 인원, ROUND(AVG(score), 1) AS 평균
FROM students
WHERE score IS NOT NULL
GROUP BY class_name
HAVING COUNT(*) >= 2
ORDER BY 평균 DESC
LIMIT 3;
```

| class_name | 인원 | 평균 |
|---|---:|---:|
| 데이터베이스반 | 2 | 90.0 |
| 컴퓨터과 | 4 | 83.8 |

`WHERE score IS NOT NULL`로 점수 없는 행을 먼저 제외했기 때문에 NULL 그룹이 사라졌고, `HAVING COUNT(*) >= 2`가 점수가 1건뿐인 SQL반(84.0)까지 걸러 냈습니다. `LIMIT 3`을 붙였지만 조건에 맞는 그룹이 2개라 2행만 나옵니다. **집계 전에 무엇을 제외할지(WHERE), 집계 후 무엇을 남길지(HAVING)** 를 구분하는 것이 핵심입니다.

---

## 8. 자주 쓰는 응용 세 가지

### 1) 그룹별 비율 구하기

"1학년이 전체의 몇 %인가"는 분모를 서브쿼리로 가져와 계산합니다.

```sql
SELECT grade,
       COUNT(*) AS 인원,
       ROUND(COUNT(*) * 100 / (SELECT COUNT(*) FROM students), 1) AS 비율
FROM students
GROUP BY grade
ORDER BY grade;
```

| grade | 인원 | 비율 |
|---|---:|---:|
| NULL | 1 | 7.7 |
| 1 | 4 | 30.8 |
| 2 | 4 | 30.8 |
| 3 | 4 | 30.8 |

`COUNT(*)`를 두 번 쓰는 것이 어색해 보이지만, 하나는 그룹의 인원이고 다른 하나는 전체 인원입니다. 비율의 합이 100이 되지 않을 수 있는 것은 반올림 때문입니다.

### 2) 그룹 안의 이름 모아 보기

`GROUP BY`를 하면 이름은 사라집니다. 이때 `GROUP_CONCAT`으로 한 줄에 모을 수 있습니다.

```sql
SELECT grade,
       GROUP_CONCAT(name ORDER BY id SEPARATOR ', ') AS 학생들
FROM students
GROUP BY grade
ORDER BY grade;
```

| grade | 학생들 |
|---|---|
| NULL | 정보없음 |
| 1 | 혼이, 파이썬, 김코딩, 정렬이 |
| 2 | 라즈베리, 데이터왕, 홍길동, 제한이 |
| 3 | 김부장, 리눅스, 이몽룡, 그룹이 |

> ⚠️ `GROUP_CONCAT`의 결과는 기본 최대 길이(`group_concat_max_len`, 1024바이트)를 넘으면 **조용히 잘립니다.** 이름이 많다면 `SET SESSION group_concat_max_len = 100000;`처럼 늘려야 합니다. 리포트용으로만 쓰고, 프로그램에서 처리할 데이터라면 행으로 받는 편이 좋습니다.

### 3) 소계와 총계: WITH ROLLUP

```sql
SELECT grade, COUNT(*) AS 인원, ROUND(AVG(score), 1) AS 평균
FROM students
GROUP BY grade WITH ROLLUP;
```

| grade | 인원 | 평균 |
|---|---:|---:|
| NULL | 1 | NULL |
| 1 | 4 | 89.0 |
| 2 | 4 | 82.3 |
| 3 | 4 | 88.5 |
| NULL | 13 | 86.4 |

마지막 행이 **전체 총계**입니다. 편리하지만 함정이 있습니다. **원래 `grade`가 NULL인 그룹과 총계 행이 똑같이 NULL로 보입니다.** MySQL 8.0에서는 `GROUPING()` 함수로 구분할 수 있습니다.

```sql
SELECT grade, COUNT(*) AS 인원, GROUPING(grade) AS is_total
FROM students
GROUP BY grade WITH ROLLUP;
```

`is_total`이 `1`이면 총계 행입니다. 초보 단계에서는 "ROLLUP을 쓰면 NULL이 두 종류로 섞인다"는 사실만 기억해도 충분합니다.

---

## 9. 오늘 실습 전체 코드

```sql
USE school;
SELECT grade, COUNT(*) AS 인원 FROM students GROUP BY grade;
SELECT class_name, COUNT(*) AS 인원 FROM students GROUP BY class_name ORDER BY 인원 DESC;
SELECT grade, COUNT(*) AS 인원, ROUND(AVG(score), 1) AS 평균, MAX(score) AS 최고, MIN(score) AS 최저
FROM students GROUP BY grade ORDER BY grade;
SELECT class_name, ROUND(AVG(score), 1) AS 평균
FROM students WHERE grade <= 2 GROUP BY class_name ORDER BY 평균 DESC;
SELECT grade, COUNT(*) AS 인원 FROM students GROUP BY grade HAVING COUNT(*) >= 4;
SELECT grade, ROUND(AVG(score), 1) AS 평균 FROM students GROUP BY grade HAVING AVG(score) >= 85;
SELECT class_name, COUNT(*) AS 인원, ROUND(AVG(score), 1) AS 평균
FROM students WHERE score IS NOT NULL GROUP BY class_name
HAVING COUNT(*) >= 2 ORDER BY 평균 DESC LIMIT 3;
```

---

## 마무리

- `GROUP BY 컬럼`은 같은 값을 가진 행을 묶고, 집계 함수는 그룹마다 계산한다.
- `SELECT`에는 그룹 기준 컬럼과 집계 함수만 쓴다(`ONLY_FULL_GROUP_BY`).
- **행 조건은 `WHERE`(GROUP BY 전), 그룹 조건은 `HAVING`(GROUP BY 후).**
- NULL도 하나의 그룹이 된다. 필요하면 `WHERE … IS NOT NULL`로 미리 제외한다.
- 순서: `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`.

다음 편에서는 지금까지 이름만 봐 온 **기본키와 제약조건**, 그리고 테이블 구조를 바꾸는 `ALTER TABLE`을 다룹니다. "테이블을 잘못 만들었을 때 다시 만들지 않고 고치는 법"이 여기 있습니다.

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 5편 정렬과 집계](/database/sql-practice-05-order-by-limit-aggregate/) · **6편 · GROUP BY와 HAVING** · [시리즈 전체 보기](/categories/#database) · [7편 키와 제약조건 →](/database/sql-practice-07-primary-key-constraints-alter/)
