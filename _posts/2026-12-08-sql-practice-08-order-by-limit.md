---
layout: single
title: "[SQL 실습 #08] MySQL 정렬과 개수 제한 더 깊게 보기 | ORDER BY, LIMIT, OFFSET 기초"
excerpt: "ORDER BY는 줄 세우기, LIMIT은 몇 장만 꺼내기, OFFSET은 앞의 몇 장 건너뛰기입니다. ASC·DESC, 여러 기준 정렬, 페이지 나누기 공식과 NULL 정렬 함정까지 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
redirect_from:
  - "/database/sql-practice-05-order-by-limit-aggregate/"
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 7편 데이터 삭제 DELETE](/database/sql-practice-07-delete-truncate/) · **8편 · 정렬과 개수 제한** · [시리즈 전체 보기](/categories/#database) · [9편 집계 함수 →](/database/sql-practice-09-aggregate-functions/)

![ORDER BY, LIMIT, OFFSET을 설명하는 김부장 표지](/assets/images/sql-practice/08-poster.jpg)

*"서류를 가나다순으로 정리하고, 앞에서 몇 장만 꺼내고, 필요하면 몇 장 건너뛰고 보는 겁니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 데이터를 삭제하는 `DELETE`와 `TRUNCATE`를 배웠습니다. 이제 우리는 데이터를 만들고, 입력하고, 조회하고, 수정하고, 삭제하는 기본 흐름을 경험했습니다. 그런데 데이터를 조회하다 보면 이런 생각이 듭니다.

- "학년 순서대로 보고 싶어요."
- "최근에 입력한 데이터만 보고 싶어요."
- "전체 말고 3개만 보고 싶어요."
- "게시판처럼 1페이지, 2페이지로 나눠서 보고 싶어요."

이럴 때 사용하는 것이 바로 `ORDER BY`, `LIMIT`, `OFFSET`입니다.

---

## 오늘의 목표

1. `ORDER BY` 기본 문법 이해하기
2. `ASC`와 `DESC` 차이 알기
3. 여러 기준으로 정렬하기
4. `LIMIT`으로 조회 개수 제한하기
5. `ORDER BY`와 `LIMIT` 함께 사용하기
6. `OFFSET`으로 원하는 위치부터 조회하기
7. 게시판 페이지처럼 데이터 나눠 보기
8. 자주 발생하는 실수 정리하기

> **ORDER BY는 데이터의 순서를 정하고, LIMIT은 가져올 개수를 제한하고, OFFSET은 건너뛸 개수를 정합니다.**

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

> 💡 코랩에서 MySQL을 처음 연동한다면 [1편 실습 환경 만들기](/database/sql-practice-01-colab-mysql-setup/)를 먼저 보고 오세요.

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
       ('이몽룡',   3, '데이터베이스반'),
       ('정렬이',   1, 'SQL반'),
       ('제한이',   2, 'SQL반'),
       ('페이지',   3, '웹개발반');

SELECT id, name, grade, class_name FROM students;
```

![정렬 실습용 students 데이터 조회 화면](/assets/images/sql-practice/08-colab-browser.png)

*12명의 데이터가 준비되었습니다. 이제 이 표를 원하는 순서로 줄 세워 봅니다.*

---

## 3. ORDER BY란?

`ORDER BY`는 조회 결과를 원하는 기준으로 정렬할 때 사용합니다.

```sql
SELECT 컬럼명
FROM 테이블명
ORDER BY 정렬기준;
```

학생 데이터를 학년 순서대로 보고 싶다면 이렇게 입력합니다.

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY grade;
```

방향을 쓰지 않으면 기본은 **오름차순**입니다.

---

## 4. ASC 오름차순 정렬

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY grade ASC;
```

`ASC`는 ascending의 줄임말입니다. "올라가는 순서"입니다.

| 종류 | 순서 |
|---|---|
| 숫자 | 1 → 2 → 3 |
| 문자 | 가 → 나 → 다 |
| 영어 | A → B → C |

김부장식으로 말하면 이렇습니다.

> **"낮은 번호부터 차례대로 줄 세우는 겁니다."**

## 5. DESC 내림차순 정렬

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY grade DESC;
```

`DESC`는 descending의 줄임말입니다.

| 종류 | 순서 |
|---|---|
| 숫자 | 3 → 2 → 1 |
| 문자 | 다 → 나 → 가 |
| 영어 | C → B → A |

김부장식으로 말하면 이렇습니다.

> **"높은 번호부터 거꾸로 줄 세우는 겁니다."**

> ⚠️ **NULL의 위치** — MySQL은 `ASC`에서 NULL을 **맨 앞**, `DESC`에서 **맨 뒤**에 놓습니다. "학년 순"으로 정렬했는데 NULL 행이 첫 줄에 오면 당황하지 마세요. NULL을 뒤로 보내고 싶다면 `ORDER BY grade IS NULL, grade` 같은 기법을 씁니다(MySQL에서 `grade IS NULL`은 0/1로 평가됩니다).

---

## 6. 여러 기준으로 정렬하기

먼저 학년 순서로 정렬하고, 같은 학년 안에서는 이름 순서로 정렬하고 싶다고 해보겠습니다.

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY grade ASC, name ASC;
```

> 먼저 grade를 오름차순으로 정렬하고, grade가 같은 데이터끼리는 name을 오름차순으로 정렬한다.

정렬 우선순위는 **앞에 적은 컬럼부터** 적용됩니다.

```text
ORDER BY grade ASC, name ASC
→ 1순위: grade → 2순위: name
```

정렬 기준마다 방향을 다르게 줄 수도 있습니다.

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY grade DESC, name ASC;
```

김부장식으로 말하면 이렇습니다.

> **"먼저 큰 기준으로 줄 세우고, 같은 줄 안에서는 작은 기준으로 다시 정리하는 겁니다."**

---

## 7. 최근 데이터부터 보기

게시판이나 블로그 글 목록은 보통 최근 글이 위에 나옵니다. 우리 테이블에서는 `id`가 뒤로 갈수록 나중에 입력된 데이터입니다.

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY id DESC;
```

`id`가 큰 데이터부터 12 → 11 → 10 → … → 1 순으로 나옵니다. 블로그 글, 게시판 글, 주문 내역, 댓글 목록처럼 최근 데이터가 중요한 경우에 자주 사용합니다.

---

## 8. LIMIT이란?

`LIMIT`은 조회할 데이터의 개수를 제한할 때 사용합니다.

```sql
SELECT 컬럼명
FROM 테이블명
LIMIT 개수;
```

```sql
SELECT id, name, grade, class_name
FROM students
LIMIT 3;
```

앞에서부터 3개의 데이터만 출력됩니다.

김부장식으로 말하면 이렇습니다.

> **"서류철을 전부 펼쳐보는 게 아니라, 앞에서 세 장만 꺼내 보는 겁니다."**

---

## 9. ORDER BY와 LIMIT 함께 사용하기

`LIMIT`은 단독으로도 사용할 수 있지만, 보통은 `ORDER BY`와 함께 사용할 때 더 의미가 있습니다. 최근에 입력된 학생 3명만 보고 싶다면 이렇게 합니다.

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY id DESC
LIMIT 3;
```

```text
+----+----------+-------+----------------+
| id | name     | grade | class_name     |
+----+----------+-------+----------------+
| 12 | 페이지   |     3 | 웹개발반       |
| 11 | 제한이   |     2 | SQL반          |
| 10 | 정렬이   |     1 | SQL반          |
+----+----------+-------+----------------+
3 rows in set (0.00 sec)
```

![ORDER BY id DESC LIMIT 3 결과](/assets/images/sql-practice/08-order-limit.png)

*정렬이 먼저, 개수 제한이 나중입니다. 순서를 바꾸면 원하는 결과가 나오지 않습니다.*

> 여기서 순서가 중요합니다. **1) `ORDER BY`로 먼저 정렬, 2) `LIMIT`으로 개수 제한.**

---

## 10. OFFSET이란?

`OFFSET`은 앞의 데이터를 몇 개 건너뛸지 정할 때 사용합니다.

```sql
SELECT 컬럼명
FROM 테이블명
LIMIT 개수 OFFSET 건너뛸개수;
```

앞의 3개를 건너뛰고 그다음 3개를 보고 싶다면 이렇게 합니다.

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY id ASC
LIMIT 3 OFFSET 3;
```

```text
+----+----------+-------+--------------+
| id | name     | grade | class_name   |
+----+----------+-------+--------------+
|  4 | 리눅스   |     3 | 서버반       |
|  5 | 파이썬   |     1 | 프로그래밍반 |
|  6 | 김코딩   |     1 | 컴퓨터과     |
+----+----------+-------+--------------+
3 rows in set (0.00 sec)
```

![OFFSET 3 결과](/assets/images/sql-practice/08-offset.png)

*4번째, 5번째, 6번째 데이터가 출력됩니다.*

김부장식으로 말하면 이렇습니다.

> **"앞의 서류 3장은 넘기고, 그다음 서류 3장만 꺼내 보는 겁니다."**

---

## 11. 게시판 페이지처럼 나눠 보기

한 페이지에 5개씩 보여준다고 해보겠습니다.

```sql
-- 1페이지: 앞에서 0개 건너뛰고 5개
SELECT id, name, grade, class_name
FROM students
ORDER BY id ASC
LIMIT 5 OFFSET 0;

-- 2페이지: 5개 건너뛰고 5개
SELECT id, name, grade, class_name
FROM students
ORDER BY id ASC
LIMIT 5 OFFSET 5;

-- 3페이지: 10개 건너뛰고 5개
SELECT id, name, grade, class_name
FROM students
ORDER BY id ASC
LIMIT 5 OFFSET 10;
```

## 12. 페이지 번호와 OFFSET 계산하기

| 페이지 | OFFSET |
|---|---|
| 1페이지 | 0 |
| 2페이지 | 5 |
| 3페이지 | 10 |
| 4페이지 | 15 |

규칙이 보입니다.

> **OFFSET = (페이지번호 - 1) × 한 페이지당 개수**

한 페이지에 5개씩 보여줄 때 3페이지라면 `(3 - 1) × 5 = 10`입니다.

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY id ASC
LIMIT 5 OFFSET 10;
```

이 개념은 실제 웹 게시판, 블로그 목록, 쇼핑몰 상품 목록에서 많이 사용됩니다.

---

## 13. LIMIT 다른 문법

MySQL에서는 `LIMIT 개수 OFFSET 건너뛸개수` 대신 아래 방식도 사용할 수 있습니다.

```sql
LIMIT 건너뛸개수, 가져올개수
```

아래 두 SQL은 같은 의미입니다.

```sql
SELECT id, name, grade, class_name FROM students
ORDER BY id ASC LIMIT 3 OFFSET 6;

SELECT id, name, grade, class_name FROM students
ORDER BY id ASC LIMIT 6, 3;
```

둘 다 "앞의 6개를 건너뛰고 그다음 3개를 가져온다"는 뜻입니다. 초보자에게는 `LIMIT 3 OFFSET 6` 형태가 더 읽기 쉽습니다.

---

## 14. 상위 몇 개만 조회하기

정렬과 제한을 함께 사용하면 "상위 몇 개"를 쉽게 조회할 수 있습니다.

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY grade DESC
LIMIT 3;
```

다만 같은 학년 학생이 여러 명이라면 순서가 애매할 수 있습니다. 그래서 보통은 보조 정렬 기준을 함께 넣습니다.

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY grade DESC, id ASC
LIMIT 3;
```

이렇게 하면 학년이 높은 순서로 먼저 정렬하고, 같은 학년 안에서는 `id`가 작은 순서로 정렬합니다.

---

## 15. 최신 데이터 몇 개만 조회하기

가장 자주 사용하는 패턴 중 하나입니다.

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY id DESC
LIMIT 5;
```

```text
ORDER BY id DESC → 최신 글부터 정렬
LIMIT 5         → 최신 글 5개만 보기
```

실제 웹 서비스에서 매우 자주 사용하는 구조입니다.

---

## 16. 정렬 기준이 없으면 결과 순서를 믿지 않기

```sql
SELECT id, name, grade, class_name
FROM students LIMIT 5;
```

데이터 5개가 나오기는 하지만, **"어떤 순서의 5개인지"** 명확하지 않습니다. 실습에서는 입력 순서처럼 보일 수 있지만, 실제 데이터베이스에서는 항상 원하는 순서로 나온다고 믿으면 안 됩니다.

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY id ASC
LIMIT 5;
```

김부장식으로 말하면 이렇습니다.

> **"앞에서 5장을 가져오라고 하기 전에, 먼저 어떤 순서로 쌓을지 정해야 합니다."**

---

## 17. 자주 발생하는 실수

| 실수 | 잘못된 예 | 올바른 예 |
|---|---|---|
| 절 순서 바꿈 | `SELECT ... ORDER BY grade FROM students` | `FROM students ORDER BY grade` |
| `LIMIT`을 `ORDER BY` 앞에 | `LIMIT 5 ORDER BY id DESC` | `ORDER BY id DESC LIMIT 5` |
| `OFFSET` 단독 사용 | `OFFSET 5` | `LIMIT 5 OFFSET 5` |
| 페이지 계산 오류 | 3페이지(10개씩)에 `OFFSET 30` | `OFFSET 20` |
| `LIMIT`에 `ORDER BY` 생략 | `LIMIT 5` | `ORDER BY id LIMIT 5` |

> 💡 **OFFSET이 커지면 느려집니다.** `LIMIT 5 OFFSET 100000`은 앞의 10만 행을 읽고 버린 뒤 5행을 가져옵니다. 실제 서비스에서는 "마지막으로 본 id보다 큰 값"을 조건으로 쓰는 방식(커서 페이지네이션)을 씁니다.

---

## 18. 오늘 실습 코드 전체 정리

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
       ('이몽룡', 3, '데이터베이스반'),
       ('정렬이', 1, 'SQL반'),
       ('제한이', 2, 'SQL반'),
       ('페이지', 3, '웹개발반');

SELECT id, name, grade, class_name FROM students;
SELECT id, name, grade, class_name FROM students ORDER BY grade ASC;
SELECT id, name, grade, class_name FROM students ORDER BY grade DESC;
SELECT id, name, grade, class_name FROM students ORDER BY grade ASC, name ASC;
SELECT id, name, grade, class_name FROM students ORDER BY grade DESC, name ASC;
SELECT id, name, grade, class_name FROM students ORDER BY id DESC;

SELECT id, name, grade, class_name FROM students LIMIT 3;
SELECT id, name, grade, class_name FROM students ORDER BY id DESC LIMIT 3;
SELECT id, name, grade, class_name FROM students ORDER BY id ASC LIMIT 3 OFFSET 3;
SELECT id, name, grade, class_name FROM students ORDER BY id ASC LIMIT 5 OFFSET 0;
SELECT id, name, grade, class_name FROM students ORDER BY id ASC LIMIT 5 OFFSET 5;
SELECT id, name, grade, class_name FROM students ORDER BY id ASC LIMIT 5 OFFSET 10;
SELECT id, name, grade, class_name FROM students ORDER BY grade DESC, id ASC LIMIT 3;
SELECT id, name, grade, class_name FROM students ORDER BY id DESC LIMIT 5;
```

---

## 김부장의 정리

- `ORDER BY`는 조회 결과를 정렬할 때 사용한다.
- `ASC`는 오름차순, `DESC`는 내림차순이다.
- 여러 컬럼을 기준으로 정렬할 수 있다.
- `LIMIT`은 조회할 데이터 개수를 제한한다.
- `OFFSET`은 앞에서 몇 개를 건너뛸지 정한다.
- `ORDER BY`와 `LIMIT`을 함께 쓰면 최근 데이터 몇 개를 조회할 수 있다.
- `LIMIT`과 `OFFSET`은 게시판 페이지 나누기에 자주 사용된다.
- `LIMIT`을 사용할 때는 `ORDER BY`를 함께 쓰는 것이 안전하다.

김부장식으로 다시 정리하면 이렇습니다.

> **ORDER BY는 줄 세우기, LIMIT은 몇 장만 꺼내기, OFFSET은 앞의 몇 장을 건너뛰기입니다.**

---

## 마무리

단순히 전체 데이터를 보는 것은 쉽습니다.

```sql
SELECT * FROM students;
```

하지만 실제로는 **원하는 순서와 개수**가 중요합니다. 최근 데이터만 보고 싶다면 이렇게 하고,

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY id DESC
LIMIT 5;
```

게시판처럼 2페이지 데이터를 보고 싶다면 이렇게 합니다.

```sql
SELECT id, name, grade, class_name
FROM students
ORDER BY id ASC
LIMIT 5 OFFSET 5;
```

데이터를 잘 조회한다는 것은 단순히 데이터를 꺼내는 것에서 끝나지 않습니다. **원하는 순서로, 필요한 개수만, 정확한 위치에서 가져오는 것.** 이것이 오늘 배운 내용의 핵심입니다.

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 7편 데이터 삭제 DELETE](/database/sql-practice-07-delete-truncate/) · **8편 · 정렬과 개수 제한** · [시리즈 전체 보기](/categories/#database) · [9편 집계 함수 →](/database/sql-practice-09-aggregate-functions/)

**다음 시간 예고** — [SQL 실습 #09] MySQL 집계 함수 기초. 개수를 세고, 합계를 구하고, 평균을 계산하는 `COUNT`, `SUM`, `AVG`, `MAX`, `MIN`을 실습합니다.
