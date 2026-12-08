---
layout: single
title: "[SQL 실습 #01] 구글 코랩에서 MySQL 실습 환경 만들기: 설치부터 첫 테이블까지"
excerpt: "내 PC에 아무것도 설치하지 않고 구글 코랩 터미널에서 MySQL 서버를 띄워 SQL을 연습하는 방법을 정리합니다. 서버 설치, 실행, 접속, 데이터베이스·테이블 만들기까지 한 번에 따라 해 봅니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 코랩, 개발 환경]
---

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> **1편 · 코랩 MySQL 실습 환경** · [시리즈 전체 보기](/categories/#database) · [2편 데이터베이스와 테이블 만들기 →](/database/sql-practice-02-database-table/)

SQL을 배우려고 마음먹으면 가장 먼저 부딪히는 벽은 문법이 아니라 **설치**입니다. 책과 강의는 "MySQL을 설치하고 접속한 뒤 실습하세요"로 시작하지만, 막상 해 보면 윈도우에 설치할지 리눅스에 설치할지, 비밀번호는 어떻게 정할지, 서비스가 왜 안 올라오는지, 포트는 왜 충돌하는지에서 며칠을 씁니다. 정작 SQL은 한 줄도 못 써 보고 지치는 경우가 많습니다.

> 📚 **함께 보면 좋은 글**
> 데이터베이스가 무엇인지부터 차분히 알고 싶다면 [엑셀에서 SQL까지: 데이터베이스 입문 가이드](/database/db1/)를, 코랩 세션·드라이브 연동을 더 자세히 보려면 [구글 코랩에서 MySQL 서버 설치 후 실습 환경 만들기](/database/mysql_in_colab/)를 먼저 읽어도 좋습니다.

이 시리즈는 그 벽을 없애고 시작합니다. **구글 코랩(Google Colab)의 터미널에 MySQL 서버를 설치**해서, 브라우저만 있으면 어디서든 SQL을 연습할 수 있는 실습실을 만듭니다. 오늘 만드는 환경을 14편 내내 그대로 사용합니다.

> 💡 이 시리즈의 실습은 **MySQL 8.0 이상** 기준입니다. 코랩에는 Ubuntu 22.04 계열 이미지가 올라오고, `apt`로 설치되는 패키지가 MySQL 8.0입니다.

---

## 1. 왜 로컬 설치 대신 코랩인가

코랩은 원래 파이썬 노트북을 돌리는 서비스지만, 안쪽은 **리눅스(Ubuntu) 컨테이너**입니다. 그래서 터미널을 열면 `apt`로 패키지를 설치하고, 서버 프로그램을 띄우고, 접속까지 할 수 있습니다. SQL 연습에 필요한 것만 놓고 보면 로컬 PC와 크게 다르지 않습니다.

| 항목 | 내 PC에 설치 | 구글 코랩 |
|---|---|---|
| 준비 시간 | 10분~며칠(OS·권한·포트 이슈) | 3~5분 |
| 디스크/메모리 | 내 자원 사용 | 클라우드 자원(무료) |
| 데이터 보관 | 영구 | **런타임 종료 시 사라짐** |
| 접속 방법 | 로컬 클라이언트 | 코랩 터미널 |
| 적합한 용도 | 실무·장기 프로젝트 | **학습·연습** |

마지막 줄이 중요합니다. 코랩은 계속 켜 두는 서버가 아니라 **잠깐 빌린 회의실**입니다. 런타임이 끊기면 설치한 MySQL과 데이터가 함께 사라집니다. 그래서 이 시리즈에서는 연습은 코랩에서 하고, 남겨야 할 데이터는 Google Drive로 백업합니다(12편에서 자세히 다룹니다). 오늘은 마지막에 백업이 왜 필요한지만 맛보기로 확인합니다.

---

## 2. 코랩에서 터미널 열기

1. [colab.research.google.com](https://colab.research.google.com)에서 **새 노트북**을 만듭니다.
2. 왼쪽 위 **런타임 → 런타임 유형 변경**에서 하드웨어 가속은 그대로 두고 저장합니다.
3. 코드 셀 앞에 `!`를 붙이면 리눅스 명령이 실행됩니다. `!` 없이 여러 줄을 실행하고 싶다면 셀 맨 앞에 `%%bash`를 씁니다.

```bash
%%bash
cat /etc/os-release | head -3
```

```text
PRETTY_NAME="Ubuntu 22.04.4 LTS"
NAME="Ubuntu"
VERSION_ID="22.04"
```

`%%bash`는 그 셀 전체를 하나의 셸 스크립트로 실행합니다. 아래 실습은 `%%bash` 셀에 명령을 모아 넣는 방식으로 진행합니다. 명령을 한 줄씩 직접 쳐 보는 것도 좋습니다. 눈으로 보는 것보다 손으로 치는 편이 훨씬 오래 남습니다.

---

## 3. 설치 전에 딱 세 가지만 확인하기

운영 서버라면 메모리·스왑·디스크·계정·커널 파라미터까지 점검해야 하지만, 오늘은 세 가지만 봅니다.

```bash
%%bash
echo "== OS =="
cat /etc/os-release | grep PRETTY_NAME

echo "== 메모리 =="
free -h

echo "== 디스크 =="
df -h /content
```

```text
== OS ==
PRETTY_NAME="Ubuntu 22.04.4 LTS"
== 메모리 ==
               total        used        free      shared  buff/cache   available
Mem:            12Gi       1.1Gi       9.8Gi        12Mi       1.0Gi        10Gi
Swap:             0B          0B          0B
== 디스크 ==
Filesystem      Size  Used Avail Use% Mounted on
overlay          108G   29G   79G  27% /
```

코랩 무료 런타임은 보통 메모리 12GB 안팎, 디스크 100GB 안팎을 줍니다. MySQL 연습에는 차고 넘치는 크기입니다. 여기서 기억할 것은 숫자가 아니라 **"코랩도 평범한 리눅스 서버와 같은 방식으로 점검할 수 있다"**는 사실입니다.

---

## 4. MySQL 서버 설치하고 실행하기

패키지 목록을 갱신하고, MySQL 서버를 설치합니다.

```bash
%%bash
apt-get update -qq
DEBIAN_FRONTEND=noninteractive apt-get install -y -qq mysql-server
```

`-y`는 설치 중 나오는 질문에 자동으로 yes라고 답하는 옵션입니다. `DEBIAN_FRONTEND=noninteractive`를 붙이면 시간대 설정 같은 대화형 질문에서 멈추지 않습니다. 설치에는 1~3분이 걸립니다.

설치가 끝났으면 서버를 실행합니다.

```bash
%%bash
service mysql start
service mysql status
```

```text
 * Starting MySQL database server mysqld
   ...done.
 * /usr/bin/mysqladmin  Ver 8.0.43-0ubuntu0.22.04.1 for Linux on x86_64
...
 /usr/bin/mysqladmin ping
mysqld is alive
```

`mysqld is alive`가 보이면 서버가 살아 있는 것입니다.

> ⚠️ **`systemctl`이 안 되는 이유**
> 일반 리눅스 서버에서는 `systemctl start mysql`을 씁니다. 하지만 코랩 같은 컨테이너 환경에는 systemd가 없어서 `System has not been booted with systemd as init system` 오류가 납니다. 이럴 때는 `service mysql start`를 쓰면 됩니다.

---

## 5. MySQL에 접속하기

```bash
%%bash
mysql -u root -e "SELECT VERSION();"
```

```text
+-----------+
| VERSION() |
+-----------+
| 8.0.43    |
+-----------+
```

> 💡 위 버전 번호(`8.0.43`)는 설치 시점에 따라 달라집니다. `8.0.x`가 나오면 정상입니다.

접속에 성공했습니다. 이제부터는 리눅스 명령이 아니라 **SQL**을 입력합니다. 대화형으로 들어가려면 `sudo mysql`을 실행하고, 프롬프트가 `mysql>`로 바뀌면 준비 완료입니다. SQL 문장 끝에는 반드시 세미콜론(`;`)을 붙입니다.

```bash
%%bash
sudo mysql -e "SELECT NOW();"
```

> 💡 코랩에서 `sudo mysql`을 셀에 그대로 넣으면 대화형 프롬프트가 떠서 셀이 멈춘 것처럼 보입니다. 실습할 때는 `mysql -u root -e "SQL"` 형태로 한 줄씩 실행하거나, `%%bash` 셀에서 `mysql -u root <<'SQL' ... SQL` 형태로 여러 문장을 한 번에 보내는 편이 편합니다. 이 시리즈는 두 방식을 함께 사용합니다.

여러 문장을 한 번에 보내는 기본형은 이렇습니다.

```bash
%%bash
mysql -u root <<'SQL'
SELECT VERSION() AS mysql_version, NOW() AS now;
SQL
```

---

## 6. 데이터베이스 만들기: 문자 집합부터 정하기

실습용 데이터베이스를 만듭니다. 한글과 이모지까지 안전하게 저장하려면 **utf8mb4** 문자 집합을 지정합니다.

```sql
CREATE DATABASE IF NOT EXISTS school
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_unicode_ci;
```

| 옵션 | 역할 | 비유 |
|---|---|---|
| `CHARACTER SET` | 글자를 어떤 코드로 저장할지 | 글자를 적는 **언어 규칙** |
| `COLLATE` | 글자를 어떤 순서로 비교·정렬할지 | 이름표를 줄 세우는 **순서 규칙** |

MySQL 8.0부터는 기본값이 이미 `utf8mb4` / `utf8mb4_0900_ai_ci`라서 생략해도 되지만, **명시적으로 적는 습관**이 좋습니다. 서버 설정이 바뀌거나 다른 서버로 옮겨도 결과가 같아지기 때문입니다.

```sql
SHOW DATABASES;
```

```text
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| school             |
| sys                |
+--------------------+
```

처음부터 보이는 4개(`information_schema`, `mysql`, `performance_schema`, `sys`)는 MySQL이 스스로 쓰는 **시스템 데이터베이스**입니다. 만들지 않았는데 있는 이유는 MySQL이 내부 관리를 위해 처음부터 들고 있기 때문입니다. 실습 중에는 건드리지 않습니다.

```sql
USE school;
```

```text
Database changed
```

---

## 7. 테이블 만들고 구조 확인하기

학생 정보를 담을 `students` 테이블을 만듭니다.

```sql
CREATE TABLE IF NOT EXISTS students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

한 줄씩 읽어 보면 이렇습니다.

| 컬럼 | 타입 | 옵션 | 의미 |
|---|---|---|---|
| `id` | INT | AUTO_INCREMENT, PRIMARY KEY | 학생 번호. 1, 2, 3… 자동 부여 |
| `name` | VARCHAR(50) | NOT NULL | 이름. 빈칸 불가 |
| `grade` | INT | — | 학년. 비워도 됨(NULL) |
| `class_name` | VARCHAR(50) | — | 반·학과. 비워도 됨 |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 입력 시각 자동 기록 |

```sql
DESC students;
```

```text
+------------+-------------+------+-----+-------------------+-------------------+
| Field      | Type        | Null | Key | Default           | Extra             |
+------------+-------------+------+-----+-------------------+-------------------+
| id         | int         | NO   | PRI | NULL              | auto_increment    |
| name       | varchar(50) | NO   |     | NULL              |                   |
| grade      | int         | YES  |     | NULL              |                   |
| class_name | varchar(50) | YES  |     | NULL              |                   |
| created_at | timestamp   | YES  |     | CURRENT_TIMESTAMP | DEFAULT_GENERATED |
+------------+-------------+------+-----+-------------------+-------------------+
```

`DESC` 결과를 읽는 법은 네 가지만 기억하면 됩니다.

- **Field**: 컬럼 이름
- **Type**: 저장할 데이터 종류
- **Null**: YES면 비워 둘 수 있음
- **Key / Extra**: PRI는 기본키, `auto_increment`는 자동 번호

---

## 8. 데이터 넣고 꺼내 보기

이제 SQL의 기본 흐름을 한 번에 맛봅니다. **넣고(INSERT) → 꺼내고(SELECT) → 조건으로 걸러 보기(WHERE)** 입니다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과'),
       ('혼이', 1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스', 3, '서버반'),
       ('파이썬', 1, '프로그래밍반');
```

```text
Query OK, 5 rows affected
Records: 5  Duplicates: 0  Warnings: 0
```

```sql
SELECT * FROM students;
```

| id | name | grade | class_name | created_at |
|---:|---|---:|---|---|
| 1 | 김부장 | 3 | 컴퓨터과 | 2026-12-08 10:01:12 |
| 2 | 혼이 | 1 | 영혼반 | 2026-12-08 10:01:12 |
| 3 | 라즈베리 | 2 | 임베디드반 | 2026-12-08 10:01:12 |
| 4 | 리눅스 | 3 | 서버반 | 2026-12-08 10:01:12 |
| 5 | 파이썬 | 1 | 프로그래밍반 | 2026-12-08 10:01:12 |

`id`와 `created_at`은 직접 넣지 않았는데도 채워졌습니다. 테이블을 만들 때 `AUTO_INCREMENT`와 `DEFAULT CURRENT_TIMESTAMP`를 정해 두었기 때문입니다. 이 두 옵션이 없으면 매번 번호와 시각을 직접 적어야 합니다.

조건을 걸어 조회해 봅니다.

```sql
SELECT name, class_name
FROM students
WHERE grade = 3;
```

| name | class_name |
|---|---|
| 김부장 | 컴퓨터과 |
| 리눅스 | 서버반 |

정리하면 SQL의 기본 흐름은 이렇습니다.

```text
데이터베이스 만들기 → 테이블 만들기 → 데이터 넣기 → 데이터 조회하기
```

---

## 9. 나가기와 다시 접속하기

대화형 프롬프트에서 나갈 때는 `EXIT;` 또는 `QUIT;`을 입력합니다. 다시 들어올 때는 `sudo mysql`입니다. 런타임을 재시작해 서버가 꺼졌다면 먼저 `service mysql start`를 실행합니다.

```bash
%%bash
service mysql status || service mysql start
```

---

## 10. 런타임이 끊기면 데이터는 사라진다

가장 중요한 주의사항입니다. 코랩 런타임이 종료되거나 초기화되면 **설치한 MySQL 서버와 데이터가 함께 사라집니다.** 백업 파일을 `/content` 아래에 만들면 그 파일도 같이 사라집니다.

```text
/content/school_backup.sql          → 런타임과 함께 사라질 수 있음
/content/drive/MyDrive/...          → Google Drive에 남음
```

그래서 백업은 반드시 Google Drive 경로에 저장합니다. 방법은 간단합니다.

```python
from google.colab import drive
drive.mount('/content/drive')
```

```text
Mounted at /content/drive
```

```bash
%%bash
mkdir -p /content/drive/MyDrive/mysql_backup
mysqldump -u root school > /content/drive/MyDrive/mysql_backup/school_backup.sql
ls -lh /content/drive/MyDrive/mysql_backup/
```

```text
total 12K
-rw-r--r-- 1 root root 12K Dec  8 10:05 school_backup.sql
```

드라이브가 연결되어 있으면 런타임을 새로 만들어도 백업 파일은 남아 있습니다. 복원은 `mysql -u root school < 백업파일.sql`로 합니다. 이 과정은 12편에서 트랜잭션과 함께 자세히 다룹니다.

---

## 11. 자주 막히는 곳

| 증상 | 원인 | 해결 |
|---|---|---|
| `mysql: command not found` | 설치 안 됨 | `apt-get install -y mysql-server` |
| `Can't connect to local MySQL server` | 서버 꺼짐 | `service mysql start` |
| `System has not been booted with systemd` | 컨테이너 환경 | `service` 명령 사용 |
| 한글이 `???`로 저장 | 문자 집합 문제 | DB 생성 시 `utf8mb4` 지정 |
| 명령을 쳤는데 아무 반응 없음 | 세미콜론 누락 | 문장 끝에 `;` |
| 런타임 재시작 후 테이블이 없음 | 코랩은 임시 환경 | 드라이브 백업 후 복원 |

> 💡 **한글 깨짐이 의심될 때**는 데이터베이스 생성 정보를 확인해 보세요.
> ```sql
> SHOW CREATE DATABASE school;
> ```
> `DEFAULT CHARACTER SET utf8mb4`가 보이면 정상입니다.

---

## 12. 오늘의 실습 코드 한 번에 실행하기

새 런타임을 열 때마다 아래 블록을 실행하면 오늘 상태로 돌아옵니다.

```bash
%%bash
apt-get update -qq
DEBIAN_FRONTEND=noninteractive apt-get install -y -qq mysql-server
service mysql start

mysql -u root <<'SQL'
CREATE DATABASE IF NOT EXISTS school
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_unicode_ci;
USE school;
DROP TABLE IF EXISTS students;
CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과'),
       ('혼이', 1, '영혼반'),
       ('라즈베리', 2, '임베디드반'),
       ('리눅스', 3, '서버반'),
       ('파이썬', 1, '프로그래밍반');
SELECT * FROM students;
SQL
```

---

## 마무리

오늘 만든 것은 화려하지 않지만, 이 시리즈의 **모든 실습이 돌아가는 바닥**입니다.

- 코랩 터미널은 평범한 우분투 환경이라 `apt`로 MySQL을 설치할 수 있다.
- `service mysql start`로 서버를 올리고 `mysql -u root -e "..."`로 SQL을 실행한다.
- 데이터베이스는 `utf8mb4`로 만들고, 테이블은 컬럼·타입·옵션을 정해 설계한다.
- 코랩 데이터는 사라지므로 Google Drive에 백업한다.

다음 편에서는 오늘 만든 `students` 테이블을 그대로 두고, **데이터베이스와 테이블을 제대로 설계하는 법**(데이터 타입 선택, 이름 짓기, `CREATE TABLE` 읽기)과 **데이터를 넣는 `INSERT`**를 자세히 다룹니다.

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> **1편 · 코랩 MySQL 실습 환경** · [시리즈 전체 보기](/categories/#database) · [2편 데이터베이스와 테이블 만들기 →](/database/sql-practice-02-database-table/)
