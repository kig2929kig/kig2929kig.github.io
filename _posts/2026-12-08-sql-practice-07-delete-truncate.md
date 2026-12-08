---
layout: single
title: "[SQL 실습 #07] MySQL 데이터 삭제하기 | DELETE와 TRUNCATE 차이"
excerpt: "DELETE는 서류 몇 장을 골라 버리는 일, TRUNCATE는 서류철은 두고 안을 비우는 일, DROP은 서류철째 버리는 일입니다. WHERE 없는 DELETE의 위험과 AUTO_INCREMENT 번호가 이어지는 이유까지 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 6편 데이터 수정 UPDATE](/database/sql-practice-06-update-set/) · **7편 · 데이터 삭제 DELETE** · [시리즈 전체 보기](/categories/#database) · [8편 정렬과 개수 제한 →](/database/sql-practice-08-order-by-limit/)

![DELETE와 TRUNCATE 차이를 설명하는 김부장 표지](/assets/images/sql-practice/07-poster.jpg)

*"DELETE는 서류철에서 특정 서류를 골라 버리는 일이고, TRUNCATE는 서류철은 그대로 두고 안의 서류를 전부 비우는 일입니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 데이터를 수정하는 `UPDATE`를 배웠습니다.

```sql
UPDATE students
SET grade = 2
WHERE name = '김코딩';
```

`UPDATE`는 이미 저장된 데이터를 고치는 명령어였습니다. 그런데 데이터베이스를 사용하다 보면 수정이 아니라 **아예 삭제해야 할 때**도 있습니다.

- "잘못 입력한 학생 데이터를 지워야 해요."
- "테스트용 데이터를 삭제하고 다시 실습하고 싶어요."
- "테이블은 남기고 안에 있는 데이터만 비우고 싶어요."

이럴 때 사용하는 명령어가 바로 **DELETE**와 **TRUNCATE**입니다.

---

## 오늘의 목표

1. `DELETE` 기본 문법 이해하기
2. `WHERE`로 삭제할 대상 고르기
3. 한 개의 데이터 삭제하기
4. 조건에 맞는 여러 데이터 삭제하기
5. `WHERE` 없이 `DELETE`를 실행하면 왜 위험한지 확인하기
6. `TRUNCATE TABLE`로 테이블 비우기
7. `DELETE`와 `TRUNCATE` 차이 이해하기
8. 삭제 전 `SELECT`로 먼저 확인하는 습관 들이기

> **DELETE는 조건에 맞는 데이터를 삭제하는 명령어이고, TRUNCATE는 테이블 안의 데이터를 한 번에 비우는 명령어입니다.**

---

## 1. 서버 실행과 데이터베이스 선택

```bash
sudo service mysql start
sudo mysql
```

```sql
USE school;
SHOW TABLES;
```

## 2. 실습 데이터 준비하기

```sql
TRUNCATE TABLE students;

INSERT INTO students (name, grade, class_name)
VALUES ('김부장',   3, '컴퓨터과'),
       ('혼이',     1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스',   3, '서버반'),
       ('파이썬',   1, '프로그래밍반'),
       ('김코딩',   1, '컴퓨터과'),
       ('데이터왕', 2, '데이터베이스반'),
       ('홍길동',   2, '컴퓨터과'),
       ('이몽룡',   3, '데이터베이스반');

SELECT * FROM students;
```

```text
+----+----------+-------+----------------+---------------------+
| id | name     | grade | class_name     | created_at          |
+----+----------+-------+----------------+---------------------+
|  1 | 김부장   |     3 | 컴퓨터과       | 2026-08-01 21:00:00 |
|  2 | 혼이     |     1 | 영혼반         | 2026-08-01 21:00:00 |
|  3 | 라즈베리 |     2 | 임베디드반     | 2026-08-01 21:00:00 |
|  4 | 리눅스   |     3 | 서버반         | 2026-08-01 21:00:00 |
|  5 | 파이썬   |     1 | 프로그래밍반   | 2026-08-01 21:00:00 |
|  6 | 김코딩   |     1 | 컴퓨터과       | 2026-08-01 21:00:00 |
|  7 | 데이터왕 |     2 | 데이터베이스반 | 2026-08-01 21:00:00 |
|  8 | 홍길동   |     2 | 컴퓨터과       | 2026-08-01 21:00:00 |
|  9 | 이몽룡   |     3 | 데이터베이스반 | 2026-08-01 21:00:00 |
+----+----------+-------+----------------+---------------------+
9 rows in set (0.00 sec)
```

---

## 3. DELETE 기본 문법

```sql
DELETE FROM 테이블명 WHERE 조건;
```

조금 쉽게 풀면 이렇습니다.

> 어느 테이블에서 삭제할지 정하고, 어떤 데이터를 삭제할지 조건으로 고른다.

이름이 홍길동인 학생을 삭제하려면 이렇게 작성합니다.

```sql
DELETE FROM students WHERE name = '홍길동';
```

여기서 중요한 부분은 `WHERE`입니다. `WHERE name = '홍길동'` 조건이 있기 때문에 **이름이 홍길동인 데이터만** 삭제됩니다.

---

## 4. 삭제 전에는 SELECT로 먼저 확인하기

삭제는 수정보다 더 조심해야 합니다. 수정은 잘못 고쳤을 때 다시 고칠 가능성이 있지만, 삭제는 데이터를 잃어버릴 수 있기 때문입니다.

```sql
SELECT * FROM students WHERE name = '홍길동';
```

```text
+----+--------+-------+------------+---------------------+
| id | name   | grade | class_name | created_at          |
+----+--------+-------+------------+---------------------+
|  8 | 홍길동 |     2 | 컴퓨터과   | 2026-08-01 21:00:00 |
+----+--------+-------+------------+---------------------+
```

정말 삭제할 대상이 맞는지 확인한 다음 삭제합니다.

```sql
DELETE FROM students WHERE name = '홍길동';
```

```text
Query OK, 1 row affected (0.00 sec)
```

다시 확인합니다.

```sql
SELECT * FROM students WHERE name = '홍길동';
```

결과가 나오지 않으면 삭제된 것입니다.

김부장식으로 말하면 이렇습니다.

> **"버리기 전에 한 번 확인하고, 버린 뒤에도 정말 사라졌는지 다시 확인해야 합니다."**

---

## 5. id로 삭제하기

이름이 같은 사람이 있을 수 있으므로, 데이터를 정확히 삭제할 때는 `id`처럼 고유한 값을 사용하는 것이 더 안전합니다.

```sql
SELECT id, name, grade, class_name FROM students;

SELECT * FROM students WHERE id = 5;
DELETE FROM students WHERE id = 5;
SELECT * FROM students WHERE id = 5;
```

김부장식으로 말하면 이렇습니다.

> **"이름으로 찾는 것보다 번호로 찾는 게 더 안전합니다. 동명이인이 있을 수 있으니까요."**

---

## 6. 조건에 맞는 여러 데이터 삭제하기

`DELETE`는 한 행만 삭제하는 것이 아닙니다. 조건에 맞는 여러 행을 한 번에 삭제할 수도 있습니다. 1학년 학생 데이터를 모두 삭제해 보겠습니다.

```sql
SELECT * FROM students WHERE grade = 1;

DELETE FROM students WHERE grade = 1;

SELECT * FROM students WHERE grade = 1;
```

```text
Query OK, 2 rows affected (0.00 sec)
```

조건에 맞는 데이터 2행이 삭제되었다는 뜻입니다.

---

## 7. WHERE 없이 DELETE를 실행하면?

가장 중요한 주의사항입니다. 아래 SQL을 보세요.

```sql
DELETE FROM students;
```

**매우 위험합니다.** `WHERE` 조건이 없기 때문에 MySQL은 이렇게 이해합니다.

> students 테이블에서 **모든 행**을 삭제해라.

즉, 테이블 안의 모든 데이터가 삭제됩니다.

```text
WHERE 없음 → 삭제 대상을 제한하지 않음 → 테이블 전체 데이터 삭제
```

실습에서도 이해를 위해 설명만 하고, 실제로 실행하지 않는 것이 좋습니다.

김부장식으로 말하면 이렇습니다.

> **"삭제할 서류를 지정하지 않으면, 서류철 안의 모든 서류가 사라질 수 있습니다."**

> ⚠️ MySQL CLI는 기본이 자동 커밋입니다. `DELETE FROM students;`를 실행한 뒤에는 `ROLLBACK`으로 되돌릴 수 없습니다. 지우기 전에 백업(23편)을 떠 두는 이유가 여기 있습니다.

---

## 8. 안전한 DELETE 습관

```sql
-- 1. 삭제할 대상 확인
SELECT * FROM students WHERE id = 7;

-- 2. 같은 조건으로 삭제
DELETE FROM students WHERE id = 7;

-- 3. 다시 확인
SELECT * FROM students WHERE id = 7;
```

> **SELECT → DELETE → SELECT**

김부장식으로 말하면 이렇습니다.

> **"삭제는 확인이 생명입니다. 지우기 전에도 확인, 지운 뒤에도 확인입니다."**

---

## 9. DELETE와 AUTO_INCREMENT

`DELETE`로 데이터를 삭제하면 행은 사라집니다. 하지만 `AUTO_INCREMENT` 번호가 항상 다시 1부터 시작하는 것은 아닙니다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('새학생', 1, '컴퓨터과');

SELECT * FROM students;
```

새로 들어간 데이터의 `id`가 1이 아니라 10처럼 이어질 수 있습니다.

```text
DELETE → 데이터는 삭제됨 → AUTO_INCREMENT 번호는 보통 계속 이어짐
```

김부장식으로 말하면 이렇습니다.

> **"번호표를 받은 사람이 나가도, 이미 나눠준 번호표가 다시 처음부터 시작되지는 않습니다."**

이 "번호가 비어 보이는" 현상은 12편에서 자세히 다룹니다.

---

## 10. TRUNCATE TABLE이란?

`TRUNCATE TABLE`은 테이블 안의 데이터를 한 번에 모두 비우는 명령어입니다.

```sql
TRUNCATE TABLE students;
```

테이블 구조는 남아 있습니다. `students` 테이블 자체가 사라지는 것은 아닙니다.

```text
TRUNCATE TABLE students;
→ 테이블 구조는 남음
→ 테이블 안의 데이터는 모두 삭제됨
```

```sql
SHOW TABLES;      -- students 가 그대로 보임
SELECT * FROM students;   -- 결과는 비어 있음
```

---

## 11. TRUNCATE 후 AUTO_INCREMENT 확인하기

`TRUNCATE TABLE`은 데이터를 모두 비우면서 `AUTO_INCREMENT` 번호도 다시 시작되는 경우가 많습니다.

```sql
TRUNCATE TABLE students;

INSERT INTO students (name, grade, class_name)
VALUES ('다시시작', 1, 'SQL반');

SELECT * FROM students;
```

```text
+----+----------+-------+------------+---------------------+
| id | name     | grade | class_name | created_at          |
+----+----------+-------+------------+---------------------+
|  1 | 다시시작 |     1 | SQL반      | 2026-08-01 21:10:00 |
+----+----------+-------+------------+---------------------+
```

`id`가 다시 1부터 시작했습니다.

> 💡 MySQL 8.0의 InnoDB에서 `TRUNCATE`는 내부적으로 테이블을 새로 만들어 `AUTO_INCREMENT`를 초기화합니다. 반면 `DELETE`는 번호를 기억합니다. 이 차이가 "실습을 처음부터 다시 하고 싶을 때 `TRUNCATE`를 쓰는" 이유입니다.

---

## 12. DELETE와 TRUNCATE 차이

| 항목 | `DELETE` | `TRUNCATE` |
|---|---|---|
| 조건(`WHERE`) | 사용 가능 | **사용 불가** |
| 삭제 범위 | 일부 또는 전체 | 항상 전체 |
| 테이블 구조 | 남음 | 남음 |
| `AUTO_INCREMENT` | 보통 이어짐 | 다시 시작되는 경우가 많음 |
| 속도 | 느림(행 단위) | 빠름 |
| 롤백 | 트랜잭션 안이면 가능 | 사실상 불가 |

조금 더 쉽게 정리하면 이렇습니다.

> **DELETE는 골라서 삭제, TRUNCATE는 통째로 비우기**

김부장식으로 말하면 이렇습니다.

> **"DELETE는 특정 서류 몇 장을 골라 버리는 것, TRUNCATE는 서류철 안을 한 번에 싹 비우는 것입니다."**

> ⚠️ `TRUNCATE TABLE students WHERE grade = 1;`은 **문법 오류**입니다. `TRUNCATE`에는 조건을 붙일 수 없습니다. 일부만 지우려면 `DELETE`를 써야 합니다.

---

## 13. DROP TABLE과도 헷갈리지 말기

```sql
DROP TABLE students;
```

이 명령은 데이터만 삭제하는 것이 아닙니다. **테이블 자체를 삭제**합니다.

| 명령 | 데이터 | 테이블 구조 |
|---|---|---|
| `DELETE` | 일부/전체 삭제 | 남음 |
| `TRUNCATE` | 전체 삭제 | 남음 |
| `DROP TABLE` | 전체 삭제 | **사라짐** |

김부장식으로 말하면 이렇습니다.

> **"DELETE는 서류를 버리는 것, TRUNCATE는 서류철을 비우는 것, DROP은 서류철 자체를 버리는 것입니다."**

---

## 14. 실습 데이터를 다시 복구하기

앞에서 `TRUNCATE`를 실행했다면 데이터가 모두 사라졌을 수 있습니다. 다음 실습을 위해 다시 넣어 둡니다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과'),
       ('혼이', 1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스', 3, '서버반'),
       ('파이썬', 1, '프로그래밍반'),
       ('김코딩', 1, '컴퓨터과'),
       ('데이터왕', 2, '데이터베이스반');

SELECT * FROM students;
```

---

## 15. 자주 발생하는 실수

| 실수 | 잘못된 예 | 올바른 예 |
|---|---|---|
| `WHERE` 누락 | `DELETE FROM students;` | `DELETE FROM students WHERE id = 3;` |
| 확인 없이 삭제 | 바로 `DELETE` | `SELECT` → `DELETE` |
| 문자열 따옴표 누락 | `WHERE name = 김부장` | `WHERE name = '김부장'` |
| `TRUNCATE`에 `WHERE` | `TRUNCATE ... WHERE grade = 1` | `DELETE ... WHERE grade = 1` |
| `DELETE`와 `DROP` 혼동 | `DROP TABLE students;` | 필요할 때만 신중히 |

---

## 16. 오늘 실습 코드 전체 정리

```sql
USE school;

TRUNCATE TABLE students;

INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과'),
       ('혼이', 1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스', 3, '서버반'),
       ('파이썬', 1, '프로그래밍반'),
       ('김코딩', 1, '컴퓨터과'),
       ('데이터왕', 2, '데이터베이스반'),
       ('홍길동', 2, '컴퓨터과'),
       ('이몽룡', 3, '데이터베이스반');

SELECT * FROM students;

SELECT * FROM students WHERE name = '홍길동';
DELETE FROM students WHERE name = '홍길동';
SELECT * FROM students WHERE name = '홍길동';

SELECT * FROM students WHERE id = 5;
DELETE FROM students WHERE id = 5;
SELECT * FROM students WHERE id = 5;

SELECT * FROM students WHERE grade = 1;
DELETE FROM students WHERE grade = 1;
SELECT * FROM students WHERE grade = 1;

INSERT INTO students (name, grade, class_name) VALUES ('새학생', 1, '컴퓨터과');
SELECT * FROM students;

TRUNCATE TABLE students;
SHOW TABLES;
SELECT * FROM students;

INSERT INTO students (name, grade, class_name) VALUES ('다시시작', 1, 'SQL반');
SELECT * FROM students;
```

---

## 김부장의 정리

- `DELETE`는 데이터를 삭제하는 명령어다.
- `DELETE`는 `WHERE`로 일부만 삭제할 수 있다.
- `WHERE` 없이 실행하면 **전체 데이터가 삭제**된다.
- 삭제 전에는 `SELECT`로 먼저 확인하는 습관이 중요하다.
- `TRUNCATE TABLE`은 테이블 안의 데이터를 한 번에 모두 비운다.
- `TRUNCATE`는 `WHERE`를 사용할 수 없다.
- `DELETE`는 골라서 삭제, `TRUNCATE`는 통째로 비우기다.
- `DROP TABLE`은 테이블 자체를 삭제하므로 둘과 다르다.

김부장식으로 다시 정리하면 이렇습니다.

> **DELETE는 서류 몇 장을 골라 버리는 명령, TRUNCATE는 서류철 안을 한 번에 비우는 명령, DROP은 서류철 자체를 버리는 명령입니다.**

---

## 마무리

가장 중요한 것은 명령어 자체보다 **습관**입니다. 삭제하기 전에는 반드시 먼저 확인해야 합니다.

```sql
SELECT * FROM students WHERE id = 5;
DELETE FROM students WHERE id = 5;
```

데이터베이스에서 삭제는 신중해야 합니다. 한 번 지운 데이터는 쉽게 돌아오지 않을 수 있기 때문입니다. 김부장도 오늘은 커피를 내려놓고 한 번 더 확인합니다.

> **"삭제 버튼은 누르기 전에 한 번 더 봐야 한다."**

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 6편 데이터 수정 UPDATE](/database/sql-practice-06-update-set/) · **7편 · 데이터 삭제 DELETE** · [시리즈 전체 보기](/categories/#database) · [8편 정렬과 개수 제한 →](/database/sql-practice-08-order-by-limit/)

**다음 시간 예고** — [SQL 실습 #08] MySQL 정렬과 개수 제한 더 깊게 보기. `ORDER BY`, `LIMIT`, `OFFSET`으로 최근 데이터 보기, 상위 몇 개만 보기, 페이지 나누기를 실습합니다.
