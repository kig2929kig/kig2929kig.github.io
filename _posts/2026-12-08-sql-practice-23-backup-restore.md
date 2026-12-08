---
layout: single
title: "[SQL 실습 #23] MySQL 백업과 복원 다시 정리 | mysqldump와 Google Drive 저장하기"
excerpt: "코랩은 임시 책상입니다. mysqldump로 school 데이터베이스를 SQL 파일로 꺼내 Google Drive에 넣고, mysql 명령으로 다시 넣는 복원까지. 방향 기호와 저장 위치의 함정을 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 코랩]
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 22편 트랜잭션](/database/sql-practice-22-transaction/) · **23편 · 백업과 복원** · [시리즈 전체 보기](/categories/#database) · [24편 생물 도감 DB 설계 →](/database/sql-practice-24-creature-dex-design/)

![백업과 복원을 설명하는 김부장 표지](/assets/images/sql-practice/23-poster.jpg)

*"코랩은 임시 책상입니다. 책상 위에만 두면 사라질 수 있으니, 중요한 서류는 Google Drive 서랍에 넣어둬야 합니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 트랜잭션을 배웠습니다. 변경이 맞으면 `COMMIT`, 실수했다면 `ROLLBACK`으로 되돌릴 수 있었습니다.

```sql
START TRANSACTION;
COMMIT;
ROLLBACK;
```

오늘은 또 다른 의미에서 중요한 주제, **백업과 복원**입니다. 구글 코랩에서 MySQL을 실습하다 보면 이런 상황이 생깁니다.

- "어제 만든 테이블이 사라졌어요."
- "런타임이 초기화되니까 MySQL 데이터도 없어졌어요."
- "실습한 내용을 저장해 둘 수 없나요?"

구글 코랩은 실습하기 편하지만, 런타임이 초기화되면 코랩 내부에 설치한 MySQL 서버와 데이터가 사라질 수 있습니다. 그래서 실습 데이터를 오래 보관하려면 **Google Drive에 백업**해 두는 습관이 필요합니다.

> **백업은 mysqldump로 만들고, 복원은 mysql 명령어로 합니다.**

이 부분이 정말 중요합니다.

---

## 오늘의 목표

1. 백업과 복원의 의미 이해하기
2. `mysqldump`가 무엇인지 알기
3. Google Drive를 코랩에 연결하기
4. `school` 데이터베이스를 백업하기
5. 백업 파일이 생성되었는지 확인하기
6. 데이터베이스를 삭제한 뒤 복원해 보기
7. `mysqldump`와 `mysql` 명령어 차이 이해하기
8. 백업할 때 자주 발생하는 실수 정리하기

> 💡 MySQL 안에서 실행하는 SQL(`mysql>`)과 코랩 셀에서 실행하는 리눅스 명령(`!`)은 다릅니다. `mysqldump`는 **코랩 셀(리눅스)** 에서 실행합니다.

---

## 1. 왜 백업이 필요할까?

코랩 런타임은 영구 저장 공간이 아닙니다. 코랩 내부에 MySQL을 설치하고 데이터를 만들었다고 해도 런타임이 종료되거나 초기화되면 실습 환경이 사라질 수 있습니다.

우리는 지금까지 이런 작업을 했습니다.

- 데이터베이스 생성
- 테이블 생성
- 데이터 입력
- JOIN 실습
- VIEW 생성
- INDEX 실습
- 트랜잭션 실습

백업을 하지 않으면 다음에 다시 실습할 때 처음부터 만들어야 할 수 있습니다. 그래서 **중요한 시점마다** 백업을 해두는 것이 좋습니다.

- 실습을 많이 진행한 뒤
- 새로운 주제로 넘어가기 전
- 테이블 구조를 크게 바꾸기 전
- 삭제나 수정 실습을 하기 전

김부장식으로 말하면 이렇습니다.

> **"실습 데이터는 공책 필기와 같습니다. 잃어버리면 다시 쓰는 데 시간이 걸립니다."**

---

## 2. mysqldump란?

`mysqldump`는 MySQL 데이터베이스를 파일로 저장하는 도구입니다. 데이터베이스 안에는 여러 정보가 들어 있습니다.

```text
데이터베이스
테이블 구조
INSERT 데이터
VIEW 정보
INDEX 정보
```

`mysqldump`를 사용하면 이런 내용을 하나의 `.sql` 파일로 저장할 수 있습니다. 이 파일 안에는 다시 데이터베이스를 만들 수 있는 SQL문이 들어 있습니다.

```sql
CREATE TABLE ...
INSERT INTO ...
CREATE VIEW ...
```

즉, 백업 파일은 단순한 엑셀 파일이 아니라 **데이터베이스를 다시 만들 수 있는 SQL 명령어 모음**입니다.

---

## 3. 현재 데이터베이스 확인하기

MySQL에 접속한 상태에서 확인합니다.

```sql
SHOW DATABASES;
USE school;
SHOW TABLES;
```

![school 데이터베이스 확인](/assets/images/sql-practice/23-databases.png)

*system 데이터베이스와 함께 `school`이 보입니다.*

![school 데이터베이스의 테이블 목록](/assets/images/sql-practice/23-tables.png)

*지금까지 만든 테이블과 VIEW가 보입니다. 이 상태를 통째로 백업합니다.*

---

## 4. MySQL에서 빠져나오기

`mysqldump`는 MySQL 안에서 실행하는 SQL문이 아닙니다. 코랩 셀 또는 리눅스 터미널에서 실행하는 명령어입니다.

```sql
EXIT;
```

또는 `QUIT;`도 됩니다.

김부장식으로 말하면 이렇습니다.

> **"MySQL 교실 안에서 하는 명령과 리눅스 복도에서 하는 명령이 다릅니다. mysqldump는 복도에서 실행하는 명령입니다."**

---

## 5. Google Drive 연결하기

백업 파일을 코랩 내부에만 저장하면 런타임 초기화 시 사라질 수 있습니다. 그래서 Google Drive를 연결한 뒤 Drive 안에 백업 파일을 저장합니다.

```python
from google.colab import drive
drive.mount('/content/drive')
```

인증이 끝나면 `/content/drive` 경로를 통해 Google Drive에 접근할 수 있습니다. 보통 내 드라이브는 `/content/drive/MyDrive`입니다.

![Google Drive 마운트 결과](/assets/images/sql-practice/23-drive-mounted.png)

*`Mounted at /content/drive`가 보이면 연결된 것입니다.*

---

## 6. 백업 폴더 만들기

```bash
!mkdir -p /content/drive/MyDrive/mysql_backup
!ls /content/drive/MyDrive
```

`mkdir`은 폴더를 만드는 명령어입니다. `-p` 옵션은 중간 폴더가 없으면 함께 만들고, 이미 폴더가 있어도 오류 없이 넘어가도록 도와줍니다.

---

## 7. school 데이터베이스 백업하기

```bash
!mysqldump -u root school > /content/drive/MyDrive/mysql_backup/school_backup.sql
```

명령의 의미는 다음과 같습니다.

| 부분 | 뜻 |
|---|---|
| `mysqldump` | MySQL 데이터베이스를 SQL 파일로 백업하는 명령 |
| `-u root` | root 사용자로 실행 |
| `school` | 백업할 데이터베이스 이름 |
| `>` | 결과를 파일로 저장 |
| `/content/drive/MyDrive/mysql_backup/school_backup.sql` | 저장할 경로 |

즉, `school` 데이터베이스 전체를 Google Drive의 `mysql_backup` 폴더에 `school_backup.sql`로 저장하는 것입니다.

> 💡 백업 전에 `!mysql -u root -e "CREATE DATABASE IF NOT EXISTS school;"`를 실행해 두면 "Unknown database" 오류를 피할 수 있습니다.

---

## 8. 백업 파일 확인하기

```bash
!ls -lh /content/drive/MyDrive/mysql_backup
```

```text
-rw------- 1 root root 12K Aug  9 12:30 school_backup.sql
```

파일 크기가 0이 아니라면 백업 내용이 들어 있을 가능성이 높습니다.

```bash
!head -30 /content/drive/MyDrive/mysql_backup/school_backup.sql
```

백업 파일 안에는 `CREATE TABLE ...`, `INSERT INTO ...` 같은 문장이 들어 있습니다.

> ⚠️ 백업 파일은 SQL 명령어가 들어 있는 파일입니다. 일반 문서처럼 손으로 자주 수정하는 파일이 아닙니다.

---

## 9. 날짜가 들어간 백업 파일 만들기

매번 같은 이름으로 백업하면 기존 파일이 덮어쓰기 될 수 있습니다. 그래서 날짜와 시간이 들어간 파일명으로 백업하는 것도 좋습니다.

```bash
!bash -lc 'mysqldump -u root school > /content/drive/MyDrive/mysql_backup/school_backup_$(date +%Y%m%d_%H%M%S).sql'
!ls -lh /content/drive/MyDrive/mysql_backup
```

```text
school_backup.sql
school_backup_20260809_123000.sql
```

김부장식으로 말하면 이렇습니다.

> **"백업 파일 이름에 날짜를 붙이면 언제 저장한 서류인지 바로 알 수 있습니다."**

---

## 10. 복원 실습 전 주의사항

복원은 백업 파일을 이용해 데이터베이스를 다시 만드는 작업입니다. 하지만 복원 실습은 기존 데이터에 영향을 줄 수 있습니다. 그래서 이번 글에서는 **복원 연습용 데이터베이스**를 따로 만들어 복원합니다.

| 데이터베이스 | 용도 |
|---|---|
| `school` | 원본 실습 데이터 |
| `school_restore_test` | 복원 연습용 |

이렇게 하면 기존 `school`을 삭제하지 않고도 복원 과정을 안전하게 연습할 수 있습니다.

---

## 11. 복원용 데이터베이스 만들기

```bash
!sudo mysql -e "DROP DATABASE IF EXISTS school_restore_test;"
!sudo mysql -e "CREATE DATABASE school_restore_test;"
!sudo mysql -e "SHOW DATABASES;"
```

`school_restore_test`가 보이면 정상입니다.

---

## 12. 백업 파일 복원하기

복원할 때는 `mysqldump`가 아니라 **`mysql` 명령어**를 사용합니다. 이 부분이 매우 중요합니다.

```bash
!mysql -u root school_restore_test < /content/drive/MyDrive/mysql_backup/school_backup.sql
```

| 부분 | 뜻 |
|---|---|
| `mysql` | MySQL에 SQL 파일을 실행하는 명령 |
| `-u root` | root 사용자로 실행 |
| `school_restore_test` | 복원할 데이터베이스 |
| `<` | 파일 내용을 MySQL로 입력 |
| `school_backup.sql` | 복원에 사용할 백업 파일 |

즉, `school_backup.sql` 안에 들어 있는 SQL문을 `school_restore_test` 데이터베이스에 실행하는 것입니다.

김부장식으로 말하면 이렇습니다.

> **"백업은 서류를 복사해서 파일로 만드는 일이고, 복원은 그 파일을 다시 MySQL에 읽어 넣는 일입니다."**

---

## 13. 복원 결과 확인하기

```bash
!sudo mysql -e "USE school_restore_test; SHOW TABLES;"
!sudo mysql -e "USE school_restore_test; SELECT * FROM students;"
!sudo mysql -e "USE school_restore_test; SELECT * FROM scores;"
!sudo mysql -e "USE school_restore_test; SELECT * FROM student_score_view;"
```

원본 `school`과 같은 테이블·데이터·VIEW가 보이면 복원이 성공한 것입니다.

---

## 14. 기존 school 데이터베이스에 복원하려면?

실제 상황에서는 기존 `school`에 다시 복원하고 싶을 수 있습니다. 이 경우에는 주의가 필요합니다. 이미 같은 테이블이 있으면 복원 중 오류가 나거나, 백업 파일 내용에 따라 기존 테이블이 영향을 받을 수 있습니다.

초보 단계에서는 다음 흐름이 비교적 안전합니다.

```bash
!sudo mysql -e "DROP DATABASE IF EXISTS school;"
!sudo mysql -e "CREATE DATABASE school;"
!mysql -u root school < /content/drive/MyDrive/mysql_backup/school_backup.sql
```

> ⚠️ `DROP DATABASE`는 데이터베이스를 통째로 삭제하는 명령입니다. 테이블·데이터·VIEW가 모두 사라집니다. **복원 전에 현재 상태를 한 번 더 백업**하세요. "복원하려다 최신 데이터를 잃는" 사고가 실제로 가장 흔합니다.

처음에는 `school_restore_test`처럼 복원 연습용 데이터베이스에 복원하는 방식을 추천합니다.

---

## 15. 백업과 복원 명령어 차이

초보자가 가장 많이 헷갈리는 부분입니다.

**백업** — 데이터베이스를 파일로 내보냅니다.

```bash
!mysqldump -u root school > /content/drive/MyDrive/mysql_backup/school_backup.sql
```

```text
MySQL 데이터베이스 → SQL 파일
```

**복원** — SQL 파일을 데이터베이스 안으로 넣습니다.

```bash
!mysql -u root school_restore_test < /content/drive/MyDrive/mysql_backup/school_backup.sql
```

```text
SQL 파일 → MySQL 데이터베이스
```

| 작업 | 명령 | 방향 |
|---|---|---|
| 백업 | `mysqldump` | `>` (밖으로) |
| 복원 | `mysql` | `<` (안으로) |

김부장식으로 외우면 이렇습니다.

> **"덤프는 밖으로 꺼내기, mysql 복원은 안으로 넣기입니다."**

---

## 16. 백업 파일을 어디에 저장해야 할까?

| 저장 위치 | 런타임 초기화 후 |
|---|---|
| `/content/backup.sql` | 사라질 수 있음 |
| `/content/drive/MyDrive/mysql_backup/school_backup.sql` | 남아 있음 |

그래서 백업 파일은 Google Drive 경로에 저장하는 것이 좋습니다.

```bash
!mysqldump -u root school > /content/drive/MyDrive/mysql_backup/school_backup.sql
```

---

## 17. 복원 전 확인해야 할 것

1. MySQL 서버가 실행 중인가?
2. 복원할 데이터베이스가 만들어져 있는가?
3. 백업 파일 경로가 맞는가?
4. 백업 파일 크기가 0이 아닌가?
5. 기존 데이터베이스를 덮어써도 되는가?

```bash
!sudo service mysql start
!ls -lh /content/drive/MyDrive/mysql_backup
!sudo mysql -e "SHOW DATABASES;"
!sudo mysql -e "CREATE DATABASE IF NOT EXISTS school_restore_test;"
!mysql -u root school_restore_test < /content/drive/MyDrive/mysql_backup/school_backup.sql
```

> 💡 운영 서버에서는 `--single-transaction`을 붙여 백업 중에도 서비스가 멈추지 않게 합니다. InnoDB 테이블에서 일관된 스냅샷을 뜨는 옵션입니다.
>
> 💡 저장 프로시저·트리거까지 백업하려면 `--routines --triggers`를 함께 씁니다. `mysqldump`는 기본적으로 테이블과 데이터 중심으로 덤프합니다.

---

## 18. 자주 발생하는 실수

| 실수 | 잘못된 예 | 올바른 예 |
|---|---|---|
| MySQL 안에서 `mysqldump` | `mysql> mysqldump ...` | `!mysqldump ...` |
| 복원에 `mysqldump` 사용 | `!mysqldump ... < backup.sql` | `!mysql ... < backup.sql` |
| 방향 기호 반대 | 백업에 `<`, 복원에 `>` | 백업 `>`, 복원 `<` |
| Drive 연결 없이 Drive 경로 | 바로 `/content/drive/...` | `drive.mount()` 먼저 |
| 복원 DB 미생성 | 바로 `mysql db < file` | `CREATE DATABASE` 먼저 |
| 원본 DB 바로 삭제 | `DROP DATABASE school;` | 테스트 DB에 먼저 복원 |

```sql
-- 잘못된 예: MySQL 프롬프트 안에서 실행
mysql> mysqldump -u root school > backup.sql;
```

---

## 19. 오늘 실습 코드 전체 정리

```python
# 1. Google Drive 연결
from google.colab import drive
drive.mount('/content/drive')
```

```bash
# 2. MySQL 실행, 백업 폴더 생성
!sudo service mysql start
!mkdir -p /content/drive/MyDrive/mysql_backup

# 3. 현재 상태 확인
!sudo mysql -e "SHOW DATABASES;"
!sudo mysql -e "USE school; SHOW TABLES;"

# 4. 백업
!mysqldump -u root school > /content/drive/MyDrive/mysql_backup/school_backup.sql

# 5. 백업 파일 확인
!ls -lh /content/drive/MyDrive/mysql_backup
!head -30 /content/drive/MyDrive/mysql_backup/school_backup.sql

# 6. 복원용 데이터베이스 준비
!sudo mysql -e "DROP DATABASE IF EXISTS school_restore_test;"
!sudo mysql -e "CREATE DATABASE school_restore_test;"

# 7. 복원
!mysql -u root school_restore_test < /content/drive/MyDrive/mysql_backup/school_backup.sql

# 8. 복원 결과 확인
!sudo mysql -e "USE school_restore_test; SHOW TABLES;"
!sudo mysql -e "USE school_restore_test; SELECT * FROM students;"
!sudo mysql -e "USE school_restore_test; SELECT * FROM scores;"
!sudo mysql -e "USE school_restore_test; SELECT * FROM student_score_view;"

# 9. 날짜가 들어간 백업 파일
!bash -lc 'mysqldump -u root school > /content/drive/MyDrive/mysql_backup/school_backup_$(date +%Y%m%d_%H%M%S).sql'
```

---

## 김부장의 정리

- 구글 코랩 런타임은 초기화될 수 있으므로 백업이 필요하다.
- 코랩 내부가 아니라 Google Drive에 백업 파일을 저장하는 것이 좋다.
- `mysqldump`는 데이터베이스를 SQL 파일로 백업하는 명령이다.
- 복원할 때는 `mysqldump`가 아니라 `mysql` 명령어를 사용한다.
- 백업은 `>` 방향 기호를 사용한다.
- 복원은 `<` 방향 기호를 사용한다.
- 복원 전에는 복원할 데이터베이스를 만들어야 한다.
- 처음에는 원본이 아니라 테스트용 데이터베이스에 복원하는 것이 안전하다.
- 백업 파일 이름에 날짜를 넣으면 관리하기 쉽다.

김부장식으로 다시 정리하면 이렇습니다.

> **백업은 MySQL에서 파일로 꺼내는 일, 복원은 파일을 MySQL 안으로 다시 넣는 일입니다. 꺼낼 때는 mysqldump, 넣을 때는 mysql입니다.**

---

## 마무리

가장 중요한 백업 명령은 이것입니다.

```bash
!mysqldump -u root school > /content/drive/MyDrive/mysql_backup/school_backup.sql
```

가장 중요한 복원 명령은 이것입니다.

```bash
!mysql -u root school_restore_test < /content/drive/MyDrive/mysql_backup/school_backup.sql
```

이 두 명령의 차이를 꼭 기억해야 합니다.

| 명령 | 쓰는 때 |
|---|---|
| `mysqldump` | 백업 |
| `mysql` | 복원 |

코랩에서 MySQL을 실습할 때는 백업이 정말 중요합니다. 특히 여러 편의 실습을 이어서 진행하고 있다면 중간중간 Google Drive에 백업해 두는 습관이 좋습니다.

김부장도 오늘은 백업 파일을 확인하며 말합니다.

> "실습은 날아갈 수 있지만, 백업은 나를 배신하지 않는다. 단, 저장 위치를 잘못 잡으면 백업도 같이 날아간다."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 22편 트랜잭션](/database/sql-practice-22-transaction/) · **23편 · 백업과 복원** · [시리즈 전체 보기](/categories/#database) · [24편 생물 도감 DB 설계 →](/database/sql-practice-24-creature-dex-design/)

**다음 시간 예고** — [SQL 실습 #24] MySQL 미니 프로젝트 1. 생물 기본 정보, 분류, 서식지, 특징을 관리하는 **나만의 생물 도감 데이터베이스**를 설계하고 만듭니다.
