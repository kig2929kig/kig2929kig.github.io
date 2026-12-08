---
layout: single
title: "[SQL 실습 #12] 트랜잭션과 백업: COMMIT·ROLLBACK, mysqldump로 코랩 밖에 데이터 남기기"
excerpt: "송금처럼 '둘 다 성공하거나 둘 다 실패해야 하는' 작업을 START TRANSACTION·COMMIT·ROLLBACK으로 다루는 법과, mysqldump로 Google Drive에 백업하고 복원하는 절차를 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 코랩]
---

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 11편 VIEW와 INDEX](/database/sql-practice-11-view-index/) · **12편 · 트랜잭션과 백업** · [시리즈 전체 보기](/categories/#database) · [13편 생물 도감 설계 →](/database/sql-practice-13-creature-dex-design/)

여기까지 배운 `INSERT`·`UPDATE`·`DELETE`는 실행 즉시 반영됩니다. 그런데 **두 개의 변경이 반드시 함께 성공해야 하는** 경우가 있습니다. 대표가 송금입니다.

```text
김부장 -10,000   (출금)
혼이   +10,000   (입금)
```

출금은 성공했는데 입금이 실패하면 1만 원이 사라집니다. 이 둘을 **하나의 작업 단위**로 묶는 것이 트랜잭션입니다. 그리고 코랩은 런타임이 끝나면 모든 것이 사라지므로, 데이터를 남기는 백업도 함께 다룹니다.

---

## 1. 트랜잭션이란

트랜잭션은 **"전부 성공하거나, 전부 실패한다"** 는 약속입니다. 네 가지 성질(ACID)을 들어 보셨을 텐데, 지금 단계에서는 두 가지만 기억하면 됩니다.

- **원자성**: 쪼갤 수 없다. 중간까지만 반영되는 일은 없다.
- **되돌릴 수 있음**: `COMMIT` 전까지는 `ROLLBACK`으로 취소할 수 있다.

```text
START TRANSACTION;   -- 여기서부터 하나의 작업 단위
...                  -- 여러 개의 INSERT/UPDATE/DELETE
COMMIT;              -- 확정
-- 또는
ROLLBACK;            -- 전부 취소
```

## 2. 실습용 계좌 테이블

```sql
USE school;
DROP TABLE IF EXISTS accounts;
CREATE TABLE accounts (
  id      INT AUTO_INCREMENT PRIMARY KEY,
  name    VARCHAR(50) NOT NULL,
  balance INT NOT NULL
);
INSERT INTO accounts (name, balance) VALUES ('김부장', 50000), ('혼이', 30000);
SELECT * FROM accounts;
```

| id | name | balance |
|---:|---|---:|
| 1 | 김부장 | 50000 |
| 2 | 혼이 | 30000 |

![accounts 테이블을 만들고 초기 잔액을 넣은 화면](/assets/images/sql-practice/12-accounts-init.png)

*`accounts` 테이블을 만들고 두 사람의 잔액을 넣은 화면입니다. 합계는 80,000원입니다. 이 숫자를 기억해 두세요. 트랜잭션이 제대로 동작하면 이체를 여러 번 해도 **합계는 변하지 않아야** 합니다.*

## 3. 자동 커밋(autocommit)

MySQL은 기본적으로 **문장 하나가 끝날 때마다 자동으로 확정**합니다. 이 설정을 자동 커밋이라고 합니다.

```sql
SELECT @@autocommit;
```

```text
| @@autocommit |
|--------------|
|            1 |
```

`1`이면 자동 커밋이 켜져 있습니다. 그래서 지금까지 `UPDATE`를 실행하면 바로 반영됐던 것입니다. `START TRANSACTION`을 실행하면 그 시점부터는 자동 커밋이 잠시 멈추고, `COMMIT` 또는 `ROLLBACK`을 직접 해야 합니다.

> 💡 자동 커밋을 끄는 `SET autocommit = 0;`도 있지만, 실습에서는 `START TRANSACTION`이 더 명확합니다. "여기서부터 여기까지가 한 덩어리"라는 경계가 눈에 보이기 때문입니다.

## 4. 송금 성공: COMMIT

김부장이 혼이에게 10,000원을 보냅니다.

```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 10000 WHERE name = '김부장';
UPDATE accounts SET balance = balance + 10000 WHERE name = '혼이';

SELECT * FROM accounts;
```

| id | name | balance |
|---:|---|---:|
| 1 | 김부장 | 40000 |
| 2 | 혼이 | 40000 |

합계는 80,000원으로 그대로입니다. 문제가 없으니 확정합니다.

![이체 직후의 계좌 잔액](/assets/images/sql-practice/12-transfer-committed.png)

*이체 직후 `SELECT * FROM accounts;`로 확인한 화면입니다. 출금자와 입금자가 모두 `40000`이 되었고, 합계는 여전히 80,000원입니다. 두 개의 `UPDATE`가 **한 묶음으로** 적용되어 중간 상태(예: 40,000/30,000)가 보이지 않았습니다.*

```sql
COMMIT;
```

```text
Query OK, 0 rows affected
```

이제 이 변경은 되돌릴 수 없습니다. `ROLLBACK`을 실행해도 소용없습니다.

## 5. 실패한 송금: ROLLBACK

이번에는 잔액보다 큰 금액을 검사 없이 보내 봅니다. 현재 잔액은 김부장 40,000원입니다.

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 60000 WHERE name = '김부장';
```

```text
Query OK, 1 row affected
Rows matched: 1  Changed: 1  Warnings: 0
```

```sql
SELECT * FROM accounts;
```

| id | name | balance |
|---:|---|---:|
| 1 | 김부장 | **-20000** |
| 2 | 혼이 | 40000 |

`INT`는 음수도 저장하므로 **DB는 아무 불평 없이 -20,000원을 받아들였습니다.** 송금 시스템이라면 사고입니다. 트랜잭션 안이므로 아직 되돌릴 수 있습니다.

```sql
ROLLBACK;
SELECT * FROM accounts;
```

| id | name | balance |
|---:|---|---:|
| 1 | 김부장 | 40000 |
| 2 | 혼이 | 40000 |

원래대로 돌아왔습니다. 이제 **잔액 검사를 조건에 넣어** 실패를 감지하는 방식으로 다시 해 봅니다.

![롤백으로 잔액이 원상복구된 화면](/assets/images/sql-practice/12-rollback-restore.png)

*트랜잭션 안에서 이체를 실행한 뒤 `ROLLBACK;`을 입력한 화면입니다. 롤백 직전에는 잔액이 `35000`·`45000`으로 바뀌어 있었지만, `ROLLBACK` 후 다시 조회하니 **`40000`·`40000`으로 돌아왔습니다.** `COMMIT`을 하지 않았다면 이렇게 전부 취소할 수 있습니다.*

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 60000
WHERE name = '김부장' AND balance >= 60000;

SELECT ROW_COUNT() AS 출금된행수;
```

```text
| 출금된행수 |
|------------|
|          0 |
```

`WHERE balance >= 60000` 조건 때문에 아무 행도 바뀌지 않았습니다. `ROW_COUNT()`가 0이면 "출금 실패"로 판단하고 입금을 하지 않은 채 롤백합니다.

```sql
ROLLBACK;
SELECT * FROM accounts;
```

| id | name | balance |
|---:|---|---:|
| 1 | 김부장 | 40000 |
| 2 | 혼이 | 40000 |

잔액이 그대로입니다. **애플리케이션에서는 `ROW_COUNT()`나 예외를 확인해 `COMMIT`/`ROLLBACK`을 결정**합니다. 파이썬에서는 `try/except`로 감싸는 형태가 일반적입니다.

```python
import mysql.connector

conn = mysql.connector.connect(host="localhost", user="root", password="1234", database="school")
cursor = conn.cursor()

try:
    conn.start_transaction()
    cursor.execute("UPDATE accounts SET balance = balance - 10000 WHERE name = '김부장' AND balance >= 10000")
    if cursor.rowcount == 0:
        raise ValueError("잔액 부족")
    cursor.execute("UPDATE accounts SET balance = balance + 10000 WHERE name = '혼이'")
    conn.commit()
    print("송금 완료")
except Exception as e:
    conn.rollback()
    print("송금 취소:", e)
finally:
    cursor.close()
    conn.close()
```

> 💡 `balance INT` 대신 `balance INT UNSIGNED`로 만들면 음수 자체가 들어가지 않습니다. 다만 이 경우에도 "잔액 부족"을 오류로 처리해야 하므로, 애플리케이션의 검사와 트랜잭션을 함께 쓰는 것이 정석입니다.

## 6. SAVEPOINT: 부분 되돌리기

트랜잭션 안에서 **일부만 되돌리고** 싶을 때 씁니다.

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 1000 WHERE name = '김부장';
SAVEPOINT after_withdraw;
UPDATE accounts SET balance = balance + 1000 WHERE name = '혼이';

ROLLBACK TO SAVEPOINT after_withdraw;   -- 입금만 취소
COMMIT;                                  -- 출금은 확정
```

`ROLLBACK TO SAVEPOINT`는 그 지점까지만 되돌리고 트랜잭션은 계속 유지합니다. 초보 단계에서는 자주 쓰지 않지만, "일부만 실패했을 때 전체를 버리지 않아도 된다"는 점을 알아 두면 좋습니다.

## 7. 트랜잭션이 필요한 다른 장면

- **주문**: 주문 생성 + 재고 차감 + 결제 기록
- **게시글 삭제**: 게시글 + 댓글 + 첨부 파일
- **일괄 갱신**: 1,000건을 `UPDATE`하는데 중간에 오류가 나면 전부 취소해야 함

`DELETE`나 `UPDATE`를 대량으로 실행하기 전에 `START TRANSACTION`으로 감싸 두면, 결과를 확인하고 되돌릴 수 있습니다(4편에서 본 습관입니다).

> ⚠️ **`TRUNCATE`와 `DROP`은 사실상 롤백되지 않습니다.** 암묵적으로 커밋이 일어나기 때문입니다. 되돌리고 싶은 작업은 `DELETE`로 하세요.

## 8. 백업: 왜 필요한가

코랩의 MySQL은 **런타임이 끝나면 서버와 데이터가 함께 사라집니다.** 그리고 트랜잭션이 아무리 안전해도, `DROP TABLE`이나 잘못된 `DELETE`는 막지 못합니다. 백업만이 마지막 안전장치입니다.

백업은 두 가지를 기억하면 됩니다.

```text
백업: mysqldump  (DB → 파일)
복원: mysql      (파일 → DB)
```

`mysqldump`는 MySQL **안에서** 실행하는 SQL이 아니라, **터미널(셸)에서** 실행하는 프로그램입니다.

## 9. Google Drive 연결하기

코랩 런타임 안(`/content`)에 저장한 백업은 런타임과 함께 사라집니다. Google Drive에 저장해야 남습니다.

```python
from google.colab import drive
drive.mount('/content/drive')
```

```text
Mounted at /content/drive
```

![코랩에서 구글 드라이브를 연결한 화면](/assets/images/sql-practice/12-drive-mounted.png)

*`drive.mount('/content/drive')`가 성공하면 `Mounted at /content/drive`가 나오고, 왼쪽 파일 창에 `drive → MyDrive` 폴더가 생깁니다. 이제 `/content/drive/MyDrive`에 저장하는 파일은 런타임이 끝나도 남습니다.*

백업 폴더를 만듭니다.

```bash
%%bash
mkdir -p /content/drive/MyDrive/mysql_backup
ls -d /content/drive/MyDrive/mysql_backup
```

## 10. 백업 파일 만들기

```bash
%%bash
mysqldump -u root school > /content/drive/MyDrive/mysql_backup/school_backup.sql
ls -lh /content/drive/MyDrive/mysql_backup/school_backup.sql
```

```text
-rw-r--r-- 1 root root 12K Dec  8 12:10 /content/drive/MyDrive/mysql_backup/school_backup.sql
```

12K 정도의 텍스트 파일이 만들어졌습니다. 열어 보면 이런 SQL이 들어 있습니다.

```text
-- 일부 발췌
CREATE TABLE `students` (
  `id` int NOT NULL AUTO_INCREMENT,
  `name` varchar(50) NOT NULL,
  ...
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `students` VALUES (1,'김부장',3,'컴퓨터과',...);
```

즉 **백업 파일은 "다시 실행하면 원래대로 돌아가는 SQL 문 모음"** 입니다. 그래서 복원이 `mysql < 파일` 한 줄로 끝납니다.

### 날짜를 붙여 파일 이름 만들기

백업은 여러 개 쌓이므로 날짜를 붙이는 것이 좋습니다.

```bash
%%bash
STAMP=$(date +%Y%m%d_%H%M)
mysqldump -u root school > "/content/drive/MyDrive/mysql_backup/school_${STAMP}.sql"
ls -1 /content/drive/MyDrive/mysql_backup/
```

```text
school_20261208_1215.sql
school_backup.sql
```

> 💡 운영 서버에서는 `--single-transaction`을 붙여 백업 중에도 서비스가 멈추지 않게 합니다. InnoDB 테이블에서 일관된 스냅샷을 뜨는 옵션입니다.
> ```bash
> mysqldump -u root --single-transaction school > backup.sql
> ```

## 11. 복원하기

복원은 `mysqldump`가 아니라 `mysql`로 합니다. 방향도 반대입니다.

```text
백업:  mysqldump  DB  >  파일
복원:  mysql      DB  <  파일
```

먼저 데이터베이스가 있어야 합니다. `mysqldump` 파일에는 `CREATE DATABASE`가 들어 있지 않습니다.

```bash
%%bash
mysql -u root -e "DROP DATABASE IF EXISTS school_restore;"
mysql -u root -e "CREATE DATABASE school_restore DEFAULT CHARACTER SET utf8mb4;"
mysql -u root school_restore < /content/drive/MyDrive/mysql_backup/school_backup.sql
mysql -u root -e "SELECT COUNT(*) AS 학생수 FROM school_restore.students;"
```

```text
| 학생수 |
|--------|
|      5 |
```

복원이 끝났습니다. 실제 운영에서는 기존 DB를 지우고 그 자리에 복원하기도 합니다.

```bash
# 기존 DB를 지우고 같은 이름으로 복원 (주의!)
mysql -u root -e "DROP DATABASE IF EXISTS school;"
mysql -u root -e "CREATE DATABASE school DEFAULT CHARACTER SET utf8mb4;"
mysql -u root school < /content/drive/MyDrive/mysql_backup/school_backup.sql
```

> ⚠️ `DROP DATABASE`는 되돌릴 수 없습니다. **복원 전에 현재 상태를 한 번 더 백업**하세요. "복원하려다 최신 데이터를 잃는" 사고가 실제로 가장 흔합니다.

## 12. 자주 하는 실수

| 실수 | 증상 | 해결 |
|---|---|---|
| `mysqldump`를 `mysql>` 프롬프트에서 실행 | `ERROR 1064` | 셸로 나가서(`EXIT;`) 실행 |
| 백업을 `/content`에 저장 | 런타임 종료 시 소실 | `/content/drive/MyDrive/…`에 저장 |
| `mysql < 파일`에서 DB 이름 생략 | `ERROR 1046` | `mysql -u root school < 파일` |
| 복원 전 DB 미생성 | `Unknown database` | `CREATE DATABASE` 먼저 |
| 비밀번호를 명령줄에 노출 | 보안 사고 | `-p`만 쓰고 입력 프롬프트 사용 |
| 트랜잭션 `COMMIT` 후 `ROLLBACK` | 아무 일도 안 일어남 | 되돌리려면 백업 복원 |

## 13. 오늘 실습 전체 코드

```sql
USE school;
DROP TABLE IF EXISTS accounts;
CREATE TABLE accounts (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  balance INT NOT NULL
);
INSERT INTO accounts (name, balance) VALUES ('김부장', 50000), ('혼이', 30000);

-- 성공하는 송금
START TRANSACTION;
UPDATE accounts SET balance = balance - 10000 WHERE name = '김부장';
UPDATE accounts SET balance = balance + 10000 WHERE name = '혼이';
COMMIT;

-- 실패하는 송금 (잔액 부족)
START TRANSACTION;
UPDATE accounts SET balance = balance - 60000
WHERE name = '김부장' AND balance >= 60000;
SELECT ROW_COUNT() AS 출금된행수;
ROLLBACK;

SELECT * FROM accounts;
```

```bash
%%bash
mysqldump -u root school > /content/drive/MyDrive/mysql_backup/school_backup.sql
mysql -u root -e "CREATE DATABASE IF NOT EXISTS school_restore DEFAULT CHARACTER SET utf8mb4;"
mysql -u root school_restore < /content/drive/MyDrive/mysql_backup/school_backup.sql
mysql -u root -e "SHOW TABLES FROM school_restore;"
```

---

## 마무리

- 트랜잭션은 "전부 성공 또는 전부 실패"를 보장한다. `START TRANSACTION` → `COMMIT`/`ROLLBACK`.
- `@@autocommit = 1`이면 문장마다 자동 확정된다. 트랜잭션은 그것을 잠시 멈춘다.
- 잔액 부족 같은 실패는 `ROW_COUNT()`나 예외로 감지해 `ROLLBACK`한다.
- `TRUNCATE`·`DROP`은 롤백되지 않는다.
- 백업은 `mysqldump DB > 파일`, 복원은 `mysql DB < 파일`. 백업 파일은 Google Drive에 둔다.
- 코랩 데이터는 언젠가 사라진다. **백업은 "만들었다"가 아니라 "사라지지 않는 곳에 있다"가 완료 조건**이다.

다음 편부터는 **미니 프로젝트**입니다. 지금까지 배운 것을 모두 모아 "나만의 생물 도감 DB"를 설계합니다. 외래키·복합키·`LONGBLOB`(이미지 저장)까지 등장하는, 이 시리즈의 종합 실습입니다.

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 11편 VIEW와 INDEX](/database/sql-practice-11-view-index/) · **12편 · 트랜잭션과 백업** · [시리즈 전체 보기](/categories/#database) · [13편 생물 도감 설계 →](/database/sql-practice-13-creature-dex-design/)
