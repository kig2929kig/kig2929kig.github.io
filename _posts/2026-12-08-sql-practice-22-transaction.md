---
layout: single
title: "[SQL 실습 #22] MySQL 트랜잭션 기초 | COMMIT과 ROLLBACK 이해하기"
excerpt: "계좌 이체는 반만 성공하면 안 됩니다. START TRANSACTION으로 여러 변경을 한 묶음으로 만들고, COMMIT으로 확정하고 ROLLBACK으로 되돌리는 법, 자동 커밋과 COMMIT 후 롤백 불가까지 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
redirect_from:
  - "/database/sql-practice-12-transaction-backup/"
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 21편 INDEX](/database/sql-practice-21-index/) · **22편 · 트랜잭션** · [시리즈 전체 보기](/categories/#database) · [23편 백업과 복원 →](/database/sql-practice-23-backup-restore/)

![트랜잭션을 설명하는 김부장 표지](/assets/images/sql-practice/22-poster.jpg)

*"트랜잭션은 임시로 작성한 서류를 바로 제출하지 않고, 확인한 뒤 최종 제출하거나 찢어버릴 수 있게 해주는 장치입니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 `INDEX`를 배웠습니다. 인덱스는 책 뒤의 찾아보기처럼 데이터를 더 빠르게 찾도록 도와주는 검색용 구조였습니다.

```sql
CREATE INDEX idx_students_name
ON students(name);
```

이번 글에서는 조금 다른 주제로 넘어갑니다. 지금까지 우리는 데이터를 입력하고, 수정하고, 삭제했습니다.

```sql
INSERT INTO students ...
UPDATE students ...
DELETE FROM students ...
```

그런데 이런 상황을 생각해 보겠습니다.

- "UPDATE를 잘못 실행했는데 되돌릴 수 있을까?"
- "여러 작업 중 하나가 실패하면 앞의 작업도 취소할 수 있을까?"
- "데이터 변경을 안전하게 처리하려면 어떻게 해야 할까?"

이때 사용하는 개념이 바로 **트랜잭션(Transaction)**입니다.

> **트랜잭션은 여러 데이터 변경 작업을 하나로 묶어 모두 성공하면 확정하고, 문제가 있으면 되돌릴 수 있게 해주는 기능입니다.**

---

## 오늘의 목표

1. 트랜잭션이 무엇인지 이해하기
2. `START TRANSACTION` 사용하기
3. `COMMIT`으로 변경 내용 확정하기
4. `ROLLBACK`으로 변경 내용 되돌리기
5. 여러 SQL을 하나의 작업처럼 묶기
6. 자동 커밋 개념 이해하기
7. 트랜잭션 사용 시 자주 발생하는 실수 정리하기

---

## 1. 트랜잭션이 왜 필요할까?

은행 계좌 이체를 생각해 보겠습니다. 김부장이 혼이에게 10,000원을 보낸다고 해보겠습니다. 이 작업은 사실 두 단계입니다.

1. 김부장 계좌에서 10,000원 빼기
2. 혼이 계좌에 10,000원 더하기

```sql
UPDATE accounts
SET balance = balance - 10000
WHERE name = '김부장';

UPDATE accounts
SET balance = balance + 10000
WHERE name = '혼이';
```

그런데 첫 번째 SQL은 성공했는데 두 번째 SQL이 실패하면 어떻게 될까요?

```text
김부장 계좌에서는 돈이 빠졌는데,
혼이 계좌에는 돈이 들어가지 않음
```

큰 문제입니다. 그래서 두 작업은 반드시 함께 성공하거나, 문제가 생기면 둘 다 취소되어야 합니다.

| 결과 | 처리 |
|---|---|
| 둘 다 성공 | 확정 |
| 하나라도 실패 | 전체 취소 |

김부장식으로 말하면 이렇습니다.

> **"계좌 이체는 반만 성공하면 안 됩니다. 빠질 거면 들어가야 하고, 못 들어가면 빠진 것도 되돌려야 합니다."**

---

## 2. 실습 테이블 만들기

```sql
USE school;
DROP TABLE IF EXISTS accounts;

CREATE TABLE accounts (
  id      INT AUTO_INCREMENT PRIMARY KEY,
  name    VARCHAR(50) NOT NULL,
  balance INT NOT NULL
);

INSERT INTO accounts (name, balance)
VALUES ('김부장', 50000),
       ('혼이', 30000);

SELECT * FROM accounts;
```

![accounts 테이블 초기 데이터](/assets/images/sql-practice/22-accounts-init.png)

*김부장 50,000원, 혼이 30,000원입니다.*

> 💡 `balance INT UNSIGNED`로 만들면 음수 자체가 들어가지 않습니다. 다만 이 경우에도 "잔액 부족"을 오류로 처리해야 하므로, 애플리케이션의 검사와 트랜잭션을 함께 쓰는 것이 정석입니다.

---

## 3. 자동 커밋이란?

MySQL은 기본적으로 SQL을 실행하면 변경 내용이 바로 저장되는 경우가 많습니다. 이것을 **자동 커밋, AUTOCOMMIT**이라고 합니다.

```sql
SELECT @@autocommit;
```

```text
+--------------+
| @@autocommit |
+--------------+
|            1 |
+--------------+
```

`1`이면 자동 커밋이 켜져 있다는 뜻입니다. 이 상태에서는 `UPDATE`를 실행하는 순간 변경이 바로 확정됩니다.

| 상태 | 동작 |
|---|---|
| 자동 커밋 ON | SQL 실행 즉시 저장 |
| `START TRANSACTION` | `COMMIT` 전까지 임시 변경 상태 |

실습을 깔끔하게 하기 위해 데이터를 다시 초기화합니다.

```sql
UPDATE accounts SET balance = 50000 WHERE name = '김부장';
UPDATE accounts SET balance = 30000 WHERE name = '혼이';

SELECT * FROM accounts;
```

---

## 4. START TRANSACTION 사용하기

```sql
START TRANSACTION;
```

이제부터 실행하는 변경 작업은 바로 최종 확정되지 않고 트랜잭션 안에서 처리됩니다. 김부장이 혼이에게 10,000원을 보내는 상황을 실습해 보겠습니다.

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 10000
WHERE name = '김부장';

UPDATE accounts
SET balance = balance + 10000
WHERE name = '혼이';

SELECT * FROM accounts;
```

김부장은 10,000원이 줄었고, 혼이는 10,000원이 늘었습니다. 하지만 **아직 최종 확정은 하지 않았습니다.**

---

## 5. COMMIT으로 확정하기

변경 내용이 맞다면 `COMMIT`을 실행합니다.

```sql
COMMIT;

SELECT * FROM accounts;
```

`COMMIT`은 트랜잭션 안에서 실행한 변경 내용을 최종 저장하는 명령입니다.

```text
START TRANSACTION → 임시 변경 시작
UPDATE            → 데이터 변경
COMMIT            → 변경 내용 확정
```

김부장식으로 말하면 이렇습니다.

> **"COMMIT은 결재 도장입니다. 임시로 작성한 변경 내용을 최종 제출하는 겁니다."**

---

## 6. ROLLBACK으로 되돌리기

이번에는 변경 내용을 되돌려 보겠습니다. 김부장이 혼이에게 5,000원을 보내려다가 실수했다고 생각해 보겠습니다.

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 5000
WHERE name = '김부장';

UPDATE accounts
SET balance = balance + 5000
WHERE name = '혼이';

SELECT * FROM accounts;
```

그런데 생각해 보니 이체 금액이 잘못되었습니다. 아직 `COMMIT`을 하지 않았다면 되돌릴 수 있습니다.

```sql
ROLLBACK;

SELECT * FROM accounts;
```

![ROLLBACK 후 원래 잔액으로 돌아온 화면](/assets/images/sql-practice/22-accounts.png)

*롤백 전 상태로 돌아왔습니다.*

```text
START TRANSACTION → 임시 변경 시작
UPDATE            → 데이터 변경
ROLLBACK          → 변경 내용 취소
```

김부장식으로 말하면 이렇습니다.

> **"ROLLBACK은 제출 전 찢어버리기입니다. 결재 도장 찍기 전이라면 없던 일로 만들 수 있습니다."**

---

## 7. COMMIT 후에는 ROLLBACK이 안 된다

중요한 점이 있습니다. **`COMMIT`을 실행한 뒤에는 그 트랜잭션의 변경 내용을 `ROLLBACK`으로 되돌릴 수 없습니다.**

```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 3000 WHERE name = '김부장';
UPDATE accounts SET balance = balance + 3000 WHERE name = '혼이';

COMMIT;

ROLLBACK;

SELECT * FROM accounts;
```

결과는 `COMMIT` 전으로 돌아가지 않습니다.

| 시점 | 롤백 |
|---|---|
| `COMMIT` 전 | 가능 |
| `COMMIT` 후 | **불가** |

김부장식으로 말하면 이렇습니다.

> **"결재 도장을 찍기 전에는 찢을 수 있지만, 이미 제출한 서류는 그냥 찢을 수 없습니다."**

---

## 8. 실수한 UPDATE 되돌리기

트랜잭션의 장점을 더 직접적으로 느껴보겠습니다. 실수로 모든 사람의 잔액을 0원으로 바꿨다고 가정해 보겠습니다.

```sql
START TRANSACTION;

UPDATE accounts SET balance = 0;

SELECT * FROM accounts;
```

```text
+----+--------+---------+
| id | name   | balance |
+----+--------+---------+
|  1 | 김부장 |       0 |
|  2 | 혼이   |       0 |
+----+--------+---------+
```

아찔합니다. 하지만 아직 `COMMIT`을 하지 않았습니다. 바로 되돌립니다.

```sql
ROLLBACK;

SELECT * FROM accounts;
```

원래 값으로 돌아왔습니다. 이것이 트랜잭션의 큰 장점입니다. 특히 `UPDATE`, `DELETE`를 실행할 때 트랜잭션을 사용하면 실수를 줄일 수 있습니다.

---

## 9. DELETE도 ROLLBACK할 수 있다

```sql
START TRANSACTION;

DELETE FROM accounts WHERE name = '혼이';

SELECT * FROM accounts;

ROLLBACK;

SELECT * FROM accounts;
```

혼이 데이터가 다시 보이면 정상입니다.

## 10. INSERT도 ROLLBACK할 수 있다

```sql
START TRANSACTION;

INSERT INTO accounts (name, balance)
VALUES ('라즈베리', 20000);

SELECT * FROM accounts;

ROLLBACK;

SELECT * FROM accounts;
```

라즈베리 계좌가 사라졌다면 정상입니다.

| 명령 | `COMMIT` 전 롤백 |
|---|---|
| `INSERT` | 가능 |
| `UPDATE` | 가능 |
| `DELETE` | 가능 |

> ⚠️ **`TRUNCATE`와 `DROP`은 사실상 롤백되지 않습니다.** 암묵적으로 커밋이 일어나기 때문입니다. 되돌리고 싶은 작업은 `DELETE`로 하세요.

---

## 11. 여러 작업을 하나의 작업처럼 묶기

트랜잭션의 핵심은 여러 작업을 하나로 묶는 것입니다. 계좌 이체는 두 개의 `UPDATE`로 이루어져 있지만 의미상으로는 하나의 작업입니다.

```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 10000 WHERE name = '김부장';
UPDATE accounts SET balance = balance + 10000 WHERE name = '혼이';

COMMIT;
```

문제가 있으면 이렇게 취소할 수 있습니다.

```sql
ROLLBACK;
```

김부장식으로 말하면 이렇습니다.

> **"한 세트로 움직여야 하는 일은 한 봉투에 넣어서 처리해야 합니다."**

---

## 12. 트랜잭션의 기본 흐름

1. `START TRANSACTION`
2. `INSERT`, `UPDATE`, `DELETE` 실행
3. `SELECT`로 결과 확인
4. 맞으면 `COMMIT`
5. 틀리면 `ROLLBACK`

```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 10000 WHERE name = '김부장';
UPDATE accounts SET balance = balance + 10000 WHERE name = '혼이';

SELECT * FROM accounts;

COMMIT;
```

실습할 때는 `COMMIT`하기 전에 꼭 `SELECT`로 결과를 확인하는 습관을 들이면 좋습니다. **변경 전 확인, 변경 후 확인, COMMIT 전 확인.** 이 습관 하나만으로도 실수를 많이 줄일 수 있습니다.

---

## 13. 자동 커밋 끄기 맛보기

```sql
SELECT @@autocommit;

SET autocommit = 0;

UPDATE accounts SET balance = balance + 1000 WHERE name = '김부장';

SELECT * FROM accounts;

ROLLBACK;

SELECT * FROM accounts;

SET autocommit = 1;
```

자동 커밋을 끄면 직접 `COMMIT`하기 전까지 확정되지 않습니다. 다만 초보 단계에서는 `START TRANSACTION`을 명시적으로 사용하는 방식을 추천합니다. **"여기부터 트랜잭션 시작"과 "COMMIT 또는 ROLLBACK으로 종료"** 가 눈에 잘 보이기 때문입니다.

> 💡 자동 커밋을 끈 채로 실습을 끝내면, 다음에 실행한 `INSERT`가 확정되지 않아 사라진 것처럼 보일 수 있습니다. 실습 후에는 `SET autocommit = 1;`로 되돌리세요.

---

## 14. SAVEPOINT: 부분 되돌리기

트랜잭션 안에서 일부만 되돌리고 싶을 때는 `SAVEPOINT`를 씁니다.

```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 1000 WHERE name = '김부장';

SAVEPOINT after_first;

UPDATE accounts SET balance = balance - 5000 WHERE name = '김부장';

ROLLBACK TO SAVEPOINT after_first;

COMMIT;
```

첫 번째 변경은 남고, 두 번째 변경만 취소됩니다. 복잡한 작업을 여러 단계로 나눌 때 유용합니다.

---

## 15. 트랜잭션과 테이블 엔진

MySQL에서 트랜잭션을 사용하려면 테이블 엔진이 트랜잭션을 지원해야 합니다. 보통 MySQL에서는 **InnoDB** 엔진을 사용합니다.

```sql
SHOW TABLE STATUS LIKE 'accounts';
```

결과에서 `Engine` 항목이 `InnoDB`라면 트랜잭션을 사용할 수 있습니다.

```text
Engine: InnoDB
```

> 💡 예전 `MyISAM` 엔진은 트랜잭션을 지원하지 않습니다. 요즘 MySQL은 InnoDB가 기본 엔진이지만, 오래된 테이블을 다룰 때는 확인해 볼 필요가 있습니다.

---

## 16. 트랜잭션 사용 시 자주 발생하는 실수

| 실수 | 잘못된 예 | 올바른 예 |
|---|---|---|
| `COMMIT`을 너무 빨리 | `UPDATE ...; COMMIT; ROLLBACK;` | 확인 후 `COMMIT` |
| `COMMIT` 후 롤백 기대 | `COMMIT; ROLLBACK;` | 롤백은 `COMMIT` 전에만 |
| `WHERE` 없는 `UPDATE` | `UPDATE accounts SET balance = 0;` | `WHERE name = '김부장'` |
| 삭제 후 바로 `COMMIT` | `DELETE; COMMIT;` | `SELECT`로 확인 후 `COMMIT` |
| 자동 커밋 상태 모름 | 그냥 실행 | `SELECT @@autocommit;` |

```sql
-- 위험: 모든 행이 0이 됩니다
UPDATE accounts SET balance = 0;

-- 안전: 대상을 지정
UPDATE accounts SET balance = 0 WHERE name = '김부장';
```

---

## 17. 오늘 실습 코드 전체 정리

```sql
USE school;

DROP TABLE IF EXISTS accounts;

CREATE TABLE accounts (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  balance INT NOT NULL
);

INSERT INTO accounts (name, balance)
VALUES ('김부장', 50000), ('혼이', 30000);

SELECT * FROM accounts;
SELECT @@autocommit;

-- 1. COMMIT 실습
START TRANSACTION;
UPDATE accounts SET balance = balance - 10000 WHERE name = '김부장';
UPDATE accounts SET balance = balance + 10000 WHERE name = '혼이';
SELECT * FROM accounts;
COMMIT;
SELECT * FROM accounts;

-- 2. ROLLBACK 실습
START TRANSACTION;
UPDATE accounts SET balance = balance - 5000 WHERE name = '김부장';
UPDATE accounts SET balance = balance + 5000 WHERE name = '혼이';
SELECT * FROM accounts;
ROLLBACK;
SELECT * FROM accounts;

-- 3. COMMIT 후 ROLLBACK 불가
START TRANSACTION;
UPDATE accounts SET balance = balance - 3000 WHERE name = '김부장';
UPDATE accounts SET balance = balance + 3000 WHERE name = '혼이';
COMMIT;
ROLLBACK;
SELECT * FROM accounts;

-- 4. 실수 UPDATE 되돌리기
START TRANSACTION;
UPDATE accounts SET balance = 0;
SELECT * FROM accounts;
ROLLBACK;
SELECT * FROM accounts;

-- 5. DELETE 되돌리기
START TRANSACTION;
DELETE FROM accounts WHERE name = '혼이';
SELECT * FROM accounts;
ROLLBACK;
SELECT * FROM accounts;

-- 6. INSERT 되돌리기
START TRANSACTION;
INSERT INTO accounts (name, balance) VALUES ('라즈베리', 20000);
SELECT * FROM accounts;
ROLLBACK;
SELECT * FROM accounts;

-- 7. 자동 커밋 끄기 맛보기
SET autocommit = 0;
UPDATE accounts SET balance = balance + 1000 WHERE name = '김부장';
SELECT * FROM accounts;
ROLLBACK;
SELECT * FROM accounts;
SET autocommit = 1;

-- 테이블 엔진 확인
SHOW TABLE STATUS LIKE 'accounts';
```

---

## 김부장의 정리

- 트랜잭션은 여러 데이터 변경 작업을 하나로 묶는 기능이다.
- `START TRANSACTION`으로 시작한다.
- `COMMIT`은 변경 내용을 최종 확정한다.
- `ROLLBACK`은 `COMMIT` 전 변경 내용을 취소한다.
- `COMMIT` 후에는 같은 트랜잭션을 `ROLLBACK`으로 되돌릴 수 없다.
- `INSERT`, `UPDATE`, `DELETE`는 트랜잭션 안에서 되돌릴 수 있다.
- `UPDATE`와 `DELETE` 전에는 `WHERE` 조건을 꼭 확인해야 한다.
- 자동 커밋이 켜져 있으면 SQL 실행 후 바로 확정될 수 있다.
- 트랜잭션을 제대로 사용하려면 보통 InnoDB 엔진을 사용한다.
- `COMMIT` 전에는 `SELECT`로 변경 결과를 확인하는 습관이 좋다.

김부장식으로 다시 정리하면 이렇습니다.

> **START TRANSACTION은 임시 작업 시작, COMMIT은 최종 제출, ROLLBACK은 제출 전 취소입니다.**

---

## 마무리

핵심 SQL은 세 가지였습니다.

```sql
START TRANSACTION;
COMMIT;
ROLLBACK;
```

트랜잭션은 특히 `UPDATE`, `DELETE`처럼 데이터를 직접 바꾸는 작업에서 중요합니다. 실수로 조건을 빼먹고 실행했을 때도 아직 `COMMIT` 전이라면 `ROLLBACK`으로 되돌릴 수 있습니다.

```sql
START TRANSACTION;
UPDATE accounts SET balance = 0;
ROLLBACK;
```

하지만 `COMMIT` 후에는 되돌릴 수 없으므로 최종 확정 전에 반드시 확인해야 합니다.

김부장도 오늘은 계좌 테이블을 보며 말합니다.

> "수정하고 바로 확정하지 말자. 먼저 확인하고, 맞으면 COMMIT. 틀리면 ROLLBACK."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 21편 INDEX](/database/sql-practice-21-index/) · **22편 · 트랜잭션** · [시리즈 전체 보기](/categories/#database) · [23편 백업과 복원 →](/database/sql-practice-23-backup-restore/)

**다음 시간 예고** — [SQL 실습 #23] MySQL 백업과 복원. 코랩 런타임이 초기화되면 데이터가 사라집니다. `mysqldump`로 백업하고 Google Drive에 저장한 뒤 다시 복원하는 흐름을 정리합니다.
