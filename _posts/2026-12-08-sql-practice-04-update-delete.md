---
layout: single
title: "[SQL 실습 #04] UPDATE·DELETE·TRUNCATE: 데이터를 고치고 지우는 법과 안전 수칙"
excerpt: "이미 들어간 데이터를 수정하는 UPDATE, 골라서 지우는 DELETE, 통째로 비우는 TRUNCATE의 차이를 정리합니다. WHERE를 빼먹었을 때 벌어지는 일과 되돌리는 방법까지 실습합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
---

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 3편 SELECT와 WHERE](/database/sql-practice-03-select-where/) · **4편 · UPDATE와 DELETE** · [시리즈 전체 보기](/categories/#database) · [5편 정렬과 집계 →](/database/sql-practice-05-order-by-limit-aggregate/)

조회는 실수를 해도 데이터가 그대로입니다. 하지만 **수정과 삭제는 다릅니다.** 잘못 고치면 원래 값을 기억해야 되돌릴 수 있고, 잘못 지우면 데이터 자체가 사라집니다. 그래서 이번 편은 문법보다 **안전 수칙**에 무게를 둡니다.

> 💡 **비유**
> `UPDATE`는 이미 작성된 서류의 **한 칸을 고치는 일**, `DELETE`는 서류철에서 **몇 장을 골라 버리는 일**, `TRUNCATE`는 서류철을 **통째로 비우는 일**, `DROP TABLE`은 **서류철 자체를 없애는 일**입니다.

먼저 오늘 실습할 표를 준비합니다.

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
```

---

## 1. UPDATE의 기본 문법

```sql
UPDATE 테이블명
SET    컬럼 = 새값
WHERE  조건;
```

```sql
UPDATE students
SET grade = 2
WHERE name = '김코딩';
```

```text
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0
```

`Rows matched`는 조건에 맞은 행 수, `Changed`는 실제로 값이 바뀐 행 수입니다. 둘이 다를 수 있다는 점을 5절에서 다시 봅니다.

---

## 2. 습관: SELECT → UPDATE → SELECT

수정 전에 **같은 조건으로 먼저 조회**하는 습관이 가장 중요합니다.

```sql
-- 1) 대상 확인
SELECT id, name, grade, class_name FROM students WHERE name = '김코딩';
```

| id | name | grade | class_name |
|---:|---|---:|---|
| 6 | 김코딩 | 1 | 컴퓨터과 |

```sql
-- 2) 수정
UPDATE students SET grade = 2 WHERE name = '김코딩';
```

```sql
-- 3) 결과 확인
SELECT id, name, grade, class_name FROM students WHERE name = '김코딩';
```

| id | name | grade | class_name |
|---:|---|---:|---|
| 6 | 김코딩 | 2 | 컴퓨터과 |

이 3단계를 손에 익히면 사고의 절반은 막을 수 있습니다. 요령은 **1단계에서 쓴 `WHERE`를 그대로 복사해 2단계에 붙이는 것**입니다.

---

## 3. 여러 컬럼을 한 번에 수정하기

`SET` 뒤에 쉼표로 이어 씁니다.

```sql
UPDATE students
SET grade = 3,
    class_name = '임베디드공학반'
WHERE name = '라즈베리';
```

```text
Query OK, 1 row affected
Rows matched: 1  Changed: 1  Warnings: 0
```

두 컬럼이 한 문장으로 바뀌었습니다. NULL을 채우는 것도 같은 방법입니다.

```sql
UPDATE students
SET class_name = '미정반'
WHERE name = '정보없음';
```

```sql
SELECT id, name, grade, class_name FROM students WHERE name = '정보없음';
```

| id | name | grade | class_name |
|---:|---|---:|---|
| 13 | 정보없음 | NULL | 미정반 |

`class_name`만 채웠으므로 `grade`는 여전히 NULL입니다. **`SET`에 적지 않은 컬럼은 그대로 둡니다.**

---

## 4. 조건에 맞는 여러 행 수정하기

`UPDATE`는 한 행만 고치는 명령이 아닙니다. **조건에 맞는 모든 행**을 고칩니다.

```sql
SELECT id, name, class_name FROM students WHERE class_name = '컴퓨터과';
```

| id | name | class_name |
|---:|---|---|
| 1 | 김부장 | 컴퓨터과 |
| 6 | 김코딩 | 컴퓨터과 |
| 8 | 홍길동 | 컴퓨터과 |
| 12 | 그룹이 | 컴퓨터과 |

```sql
UPDATE students
SET class_name = '컴퓨터공학과'
WHERE class_name = '컴퓨터과';
```

```text
Query OK, 4 rows affected
Rows matched: 4  Changed: 4  Warnings: 0
```

4명이 한 번에 바뀌었습니다. 편리한 동시에 위험한 이유입니다. 조건을 조금만 넓게 쓰면 수십, 수백 행이 바뀝니다.

### 조건은 기본키(id)로 거는 것이 가장 안전

이름은 동명이인이 있을 수 있고, 학과명은 여러 명이 공유합니다. **정확히 한 행만 바꾸려면 기본키를 쓰세요.**

![같은 이름을 가진 두 행이 조회된 화면](/assets/images/sql-practice/04-duplicate-names.png)

*`WHERE name = '김부장'`으로 조회했더니 두 행이 나왔습니다. `id 1`은 3학년 컴퓨터과, `id 13`은 1학년 동명이인반입니다. 이름은 같지만 다른 사람입니다. 이 상태에서 `UPDATE students SET grade = 1 WHERE name = '김부장';`을 실행하면 **둘 다 바뀝니다.** 한 사람만 고치려면 `WHERE id = 1`처럼 기본키를 써야 합니다.*

```sql
UPDATE students
SET class_name = '컴퓨터공학과'
WHERE id = 1;
```

---

## 5. WHERE를 빼먹으면? (가장 위험한 실수)

표를 막 만든 상태에서 아래 문장을 실행해 봅니다. 실습이니까 트랜잭션으로 감싸 두고, 결과를 본 뒤 되돌리겠습니다.

```sql
START TRANSACTION;
UPDATE students SET grade = 1;
SELECT id, name, grade FROM students ORDER BY id;
ROLLBACK;
```

```text
Query OK, 9 rows affected
Rows matched: 13  Changed: 9  Warnings: 0
```

`SELECT` 결과는 **모든 학생의 학년이 1**입니다. `ROLLBACK`을 실행하면 원래대로 돌아옵니다.

`Rows matched: 13`인데 `Changed: 9`인 이유는 이렇습니다. 이미 1학년이던 4명(혼이, 파이썬, 김코딩, 정렬이)은 값이 그대로라 세지 않고, 2·3학년 8명과 NULL이던 1명이 실제로 바뀌었습니다.

여기서 NULL의 성질을 하나 더 알 수 있습니다. `SET grade = 1`처럼 **값을 직접 대입하면 NULL도 그 값으로 채워집니다.** 반면 6절처럼 `grade = grade + 1`로 **계산하면 NULL은 그대로 NULL**입니다. "빈칸을 채우는 것"과 "계산하는 것"은 다릅니다.

이런 사고를 막는 방법은 세 가지입니다.

| 방법 | 설명 |
|---|---|
| `SELECT`로 먼저 확인 | 같은 `WHERE`로 조회해 대상이 몇 행인지 본다 |
| 트랜잭션으로 감싸기 | `START TRANSACTION` → `UPDATE` → 확인 → `COMMIT` 또는 `ROLLBACK` (12편) |
| `LIMIT` 붙이기 | `UPDATE … LIMIT 1` 처럼 한 행만 고치도록 제한 |

> ⚠️ 단, **자동 커밋(autocommit)이 켜진 상태에서 `COMMIT`까지 끝난 변경은 `ROLLBACK`으로 되돌릴 수 없습니다.** 되돌리려면 백업에서 복원해야 합니다(12편).

---

## 6. 기존 값을 활용해 수정하기

`SET` 오른쪽에 현재 값을 쓸 수 있습니다.

```sql
-- 1학년만 학년을 하나 올린다 (ROLLBACK으로 되돌린 상태 기준)
UPDATE students
SET grade = grade + 1
WHERE grade = 1;
```

```text
Query OK, 4 rows affected
```

```sql
-- 전교생 학년을 하나 올린다 (NULL은 그대로 NULL)
UPDATE students
SET grade = grade + 1;
```

```text
Query OK, 12 rows affected
Rows matched: 13  Changed: 12  Warnings: 0
```

| name | grade(전) | grade(후) |
|---|---:|---:|
| 김부장 | 3 | 4 |
| 정보없음 | NULL | NULL |

문자열을 이어 붙일 때도 같은 방식입니다.

```sql
UPDATE students
SET class_name = CONCAT(class_name, ' 심화반')
WHERE class_name = 'SQL반';
```

```text
Query OK, 2 rows affected
Rows matched: 2  Changed: 2  Warnings: 0
```

---

## 7. DELETE: 골라서 지우기

`DELETE` 실습을 위해 표를 원래 상태로 되돌립니다. 번호까지 1부터 다시 시작하도록 `TRUNCATE`를 씁니다.

```sql
TRUNCATE TABLE students;
INSERT INTO students (name, grade, class_name) VALUES
 ('김부장', 3, '컴퓨터과'), ('혼이', 1, '영혼반'), ('라즈베리', 2, '임베디드반'),
 ('리눅스', 3, '서버반'), ('파이썬', 1, '프로그래밍반'), ('김코딩', 1, '컴퓨터과'),
 ('데이터왕', 2, '데이터베이스반'), ('홍길동', 2, '컴퓨터과'), ('이몽룡', 3, '데이터베이스반'),
 ('정렬이', 1, 'SQL반'), ('제한이', 2, 'SQL반'), ('그룹이', 3, '컴퓨터과'),
 ('정보없음', NULL, NULL);
```

```sql
DELETE FROM 테이블명
WHERE 조건;
```

```sql
-- 삭제 전 확인
SELECT * FROM students WHERE name = '홍길동';

-- 삭제
DELETE FROM students WHERE name = '홍길동';

-- 확인 (0 rows)
SELECT * FROM students WHERE name = '홍길동';
```

```text
Query OK, 1 row affected
```

여러 행도 삭제됩니다.

```sql
SELECT id, name, grade FROM students WHERE grade = 1;
```

| id | name | grade |
|---:|---|---:|
| 2 | 혼이 | 1 |
| 5 | 파이썬 | 1 |
| 6 | 김코딩 | 1 |
| 10 | 정렬이 | 1 |

```sql
DELETE FROM students WHERE grade = 1;
```

```text
Query OK, 4 rows affected
```

```sql
SELECT COUNT(*) FROM students;
```

```text
+----------+
| COUNT(*) |
+----------+
|        8 |
+----------+
```

13행에서 홍길동 1명, 1학년 4명을 지워 8행이 남았습니다.

---

## 8. WHERE 없는 DELETE

```sql
DELETE FROM students;
```

```text
Query OK, 8 rows affected
```

테이블은 남고 **모든 데이터가 사라집니다.** `DELETE`는 행 단위로 지우고 로그도 남기기 때문에, 트랜잭션 안에서 실행했다면 `ROLLBACK`으로 되돌릴 수 있습니다. 하지만 자동 커밋 상태라면 그대로 끝입니다.

### DELETE와 AUTO_INCREMENT

`DELETE`로 행을 지워도 **자동 증가 번호는 되감기지 않습니다.** 마지막 번호 다음부터 이어집니다.

![삭제 후 남은 행들의 id에 빈 번호가 생긴 화면](/assets/images/sql-practice/04-id-gaps-after-delete.png)

*여러 행을 지우고 다시 입력한 뒤의 `students` 테이블입니다. `id`가 1, 2, 4, 10, 11, 12, 13, 14로 **중간중간 비어 있습니다.** 3·5~9번은 이미 지워진 행의 번호입니다. MySQL은 지워진 번호를 다시 쓰지 않고 그다음 번호를 새로 발급합니다. `혼이`는 2번, `리눅스`는 4번인데 그 사이 3번이 없는 것이 그 증거입니다.*

```sql
INSERT INTO students (name, grade, class_name) VALUES ('새학생', 1, 'SQL반');
SELECT id, name FROM students;
```

| id | name |
|---:|---|
| 14 | 새학생 |

빈 번호(1~13)를 채우지 않고 14번을 받습니다. `AUTO_INCREMENT`는 "빈 번호 채우기"가 아니라 **"한 번 쓴 번호는 다시 쓰지 않기"** 기능입니다. 주문 번호·게시글 번호가 중복되면 안 되기 때문에 이 동작이 옳습니다.

---

## 9. TRUNCATE: 테이블을 통째로 비우기

```sql
TRUNCATE TABLE students;
```

```text
Query OK, 0 rows affected
```

`TRUNCATE`는 테이블 구조는 그대로 두고 **모든 행을 한 번에 비웁니다.** `DELETE FROM students;`와 결과는 같아 보이지만 차이가 있습니다.

| 항목 | `DELETE FROM t;` | `TRUNCATE TABLE t;` |
|---|---|---|
| 조건(`WHERE`) | 사용 가능 | **사용 불가** |
| 삭제 단위 | 행 하나씩 | 페이지 단위로 통째 |
| 속도 | 느림(대량일수록) | 빠름 |
| AUTO_INCREMENT | 이어짐 | **1부터 다시 시작** |
| 트랜잭션 롤백 | 가능 | 사실상 불가(암묵적 커밋) |
| 흔한 용도 | 일부 삭제 | 테스트 데이터 초기화 |

```sql
TRUNCATE TABLE students;
INSERT INTO students (name, grade, class_name) VALUES ('다시시작', 1, 'SQL반');
SELECT id, name FROM students;
```

| id | name |
|---:|---|
| 1 | 다시시작 |

`TRUNCATE` 뒤에는 번호가 1부터 다시 시작합니다. 실습에서 데이터를 깔끔하게 초기화할 때 자주 쓰는 이유입니다.

> ⚠️ `TRUNCATE TABLE students WHERE grade = 1;`은 **문법 오류**입니다. `TRUNCATE`에는 조건을 붙일 수 없습니다. 일부만 지우려면 `DELETE`를 써야 합니다.

---

## 10. DELETE · TRUNCATE · DROP 비교

| 명령 | 지우는 대상 | 테이블 구조 | 되돌리기 |
|---|---|---|---|
| `DELETE FROM t WHERE …` | 조건에 맞는 행 | 유지 | 트랜잭션 안이면 가능 |
| `TRUNCATE TABLE t` | 모든 행 | 유지 | 어려움 |
| `DROP TABLE t` | 테이블 자체 | **사라짐** | 백업 필요 |

`DROP TABLE`은 구조까지 없어지므로, 다시 쓰려면 `CREATE TABLE`부터 해야 합니다. 실습 중 "테이블을 잘못 만들었다"면 `DROP TABLE IF EXISTS` 후 다시 만드는 것이 일반적입니다.

---

## 11. 안전 수칙 정리

1. **항상 같은 조건으로 `SELECT`를 먼저 실행**한다.
2. 조건은 가능하면 **기본키(`id`)**로 건다.
3. 대량 변경은 **트랜잭션으로 감싸고** 결과를 확인한 뒤 `COMMIT`한다.
4. `WHERE` 없는 `UPDATE`/`DELETE`는 **연습용 테이블에서만** 실행한다.
5. 중요한 데이터는 작업 전에 **백업**한다(12편).

> 💡 MySQL Workbench나 DBeaver 같은 도구는 `DELETE`/`UPDATE`에 `WHERE`가 없으면 경고를 띄웁니다. CLI에서는 그 경고가 없으니 더 조심해야 합니다.

---

## 12. 오늘 실습 전체 코드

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

-- 한 행 수정
UPDATE students SET grade = 2 WHERE name = '김코딩';

-- 여러 컬럼 수정
UPDATE students SET grade = 3, class_name = '임베디드공학반' WHERE name = '라즈베리';

-- 여러 행 수정
UPDATE students SET class_name = '컴퓨터공학과' WHERE class_name = '컴퓨터과';

-- 삭제
DELETE FROM students WHERE name = '홍길동';

-- 확인
SELECT * FROM students ORDER BY id;
```

---

## 마무리

- `UPDATE 테이블 SET 컬럼 = 값 WHERE 조건` — `SET`은 여러 개를 쉼표로 나열할 수 있다.
- `SELECT → UPDATE → SELECT` 3단계를 습관으로 만든다.
- `DELETE`는 조건에 맞는 행만 지우고, `TRUNCATE`는 조건 없이 전부 비우며 번호를 1부터 다시 시작한다.
- `DROP TABLE`은 구조까지 지운다.
- `DELETE` 후에도 `AUTO_INCREMENT` 번호는 이어진다.

다음 편에서는 결과를 **정렬하고 원하는 개수만 잘라 보는** 방법(`ORDER BY`, `LIMIT`, `OFFSET`)과, 여러 행을 **하나의 숫자로 요약하는** 집계 함수(`COUNT`, `SUM`, `AVG`, `MAX`, `MIN`)를 다룹니다. 게시판 목록과 페이지 나누기가 여기서 시작됩니다.

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 3편 SELECT와 WHERE](/database/sql-practice-03-select-where/) · **4편 · UPDATE와 DELETE** · [시리즈 전체 보기](/categories/#database) · [5편 정렬과 집계 →](/database/sql-practice-05-order-by-limit-aggregate/)
