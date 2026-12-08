---
layout: single
title: "[SQL 실습 #01] 구글 코랩 터미널에서 MySQL 서버 설치하기"
excerpt: "내 PC에 아무것도 설치하지 않고 구글 코랩 터미널에서 MySQL 서버를 띄워 SQL 실습실을 만듭니다. 설치 점검부터 서버 실행, 접속, 데이터베이스·테이블 만들기, 첫 데이터 조회까지 김부장과 함께 따라 합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 코랩, 개발 환경]
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> **1편 · 코랩 MySQL 실습 환경** · [시리즈 전체 보기](/categories/#database) · [2편 데이터베이스와 테이블 만들기 →](/database/sql-practice-02-database-table/)

![영혼이 반쯤 퇴근한 김부장이 코랩 터미널에서 MySQL을 설치하는 표지](/assets/images/sql-practice/01-poster.jpg)

*표지의 김부장은 오늘도 야근 직전입니다. 그래도 MySQL 설치는 5분이면 끝납니다.*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

SQL을 공부하려고 하면 처음부터 막히는 부분이 있습니다. 바로 **DBMS 설치**입니다. 책이나 강의는 보통 이렇게 시작합니다.

> "MySQL을 설치하고 접속한 뒤 실습을 진행하세요."

그런데 막상 직접 해보면 생각보다 쉽지 않습니다. 윈도우에 설치해야 할지, 리눅스에 설치해야 할지, 비밀번호는 어떻게 정해야 할지, 서비스는 왜 실행되지 않는지, 포트는 왜 충돌나는지…… SQL을 배우기도 전에 설치 과정에서 지칠 때가 있습니다.

그래서 이번 시리즈는 조금 가볍게 시작합니다. **구글 코랩(Google Colab)의 터미널을 이용해 MySQL 서버를 설치하고, SQL 실습 환경을 만드는 방법**입니다. 브라우저만 있으면 되고, 내 PC는 하나도 건드리지 않습니다.

> 💡 이 시리즈는 **MySQL 8.0 이상** 기준입니다. 코랩에는 Ubuntu 22.04 계열 이미지가 올라오고, `apt`로 설치되는 패키지가 MySQL 8.0입니다.

---

## 오늘의 목표

1. 구글 코랩에서 터미널 열기
2. 실습 환경 확인하기
3. MySQL 서버 설치하기
4. MySQL 서버 실행하기
5. MySQL 접속하기
6. 데이터베이스 만들기
7. 테이블 만들기
8. 데이터 입력하고 조회하기

오늘의 핵심은 이것입니다.

> **내 컴퓨터에 MySQL을 직접 설치하지 않아도, 구글 코랩에서 임시 SQL 실습 환경을 만들 수 있다.**

---

## 1. 구글 코랩에서 MySQL을 설치하는 이유

코랩은 원래 파이썬 실습을 많이 하는 공간입니다. 하지만 내부적으로는 **리눅스(Ubuntu) 환경**을 사용합니다. 그래서 터미널 명령어를 이용하면 패키지를 설치하고, 간단한 서버 프로그램도 실행할 수 있습니다.

Ubuntu 공식 문서에서도 MySQL 서버 설치 명령으로 `sudo apt install mysql-server`를 안내하고 있으며, MySQL 서버가 실행 중이 아닐 때는 `sudo service mysql start` 방식으로 시작할 수 있다고 설명합니다.

즉, 코랩에서도 다음과 같은 방식으로 실습 환경을 만들 수 있습니다.

```bash
sudo apt update
sudo apt install -y mysql-server
sudo service mysql start
```

다만 구글 코랩은 일반 서버처럼 계속 켜져 있는 공간이 아닙니다. 런타임이 종료되면 설치한 프로그램과 데이터가 사라질 수 있습니다. 그래서 코랩의 MySQL은 **운영용 서버가 아니라, SQL 명령어를 연습하는 임시 실습실**로 생각하는 것이 좋습니다. 추후 구글 드라이브와 연동해 이 문제를 조금이나마 해결합니다(오늘 마지막에 맛보고, 23편에서 제대로 다룹니다).

김부장식으로 말하면 이렇습니다.

> **"회사 건물은 아니고, 잠깐 빌린 회의실입니다."**

| 항목 | 내 PC에 설치 | 구글 코랩 |
|---|---|---|
| 준비 시간 | 10분~며칠(OS·권한·포트 이슈) | 3~5분 |
| 디스크/메모리 | 내 자원 사용 | 클라우드 자원(무료) |
| 데이터 보관 | 영구 | **런타임 종료 시 사라짐** |
| 적합한 용도 | 실무·장기 프로젝트 | **학습·연습** |

---

## 2. 코랩에서 터미널 열기

1. [colab.research.google.com](https://colab.research.google.com)에서 **새 노트북**을 만듭니다.
2. 코드 셀 앞에 `!`를 붙이면 리눅스 명령이 실행됩니다. `!` 없이 여러 줄을 실행하고 싶다면 셀 맨 앞에 `%%bash`를 씁니다.

```bash
%%bash
cat /etc/os-release | head -3
```

```text
PRETTY_NAME="Ubuntu 22.04.4 LTS"
NAME="Ubuntu"
VERSION_ID="22.04"
```

![코랩 터미널에서 cat /etc/os-release로 우분투 버전 확인](/assets/images/sql-practice/01-os-release.png)

*코랩도 결국 우분투 리눅스입니다. 이 한 줄이 보이면 오늘 실습의 절반은 끝난 셈입니다.*

> 💡 코랩에는 "터미널" 메뉴가 따로 없습니다. 코드 셀에 `!명령어`를 쓰는 것이 곧 터미널입니다. `sudo` 같은 대화형 명령은 `%%bash` 셀에서 실행하면 편합니다.

---

## 3. DBMS 설치 전 간단 점검하기

실제 운영 서버라면 메모리, 스왑, 하드디스크 공간, 운영체제, 패키지, 사용자 계정, 커널 파라미터, 디렉터리까지 점검해야 합니다. 하지만 오늘은 코랩 실습 환경이므로 **세 가지만** 확인합니다.

```bash
cat /etc/os-release
free -h
df -h
```

![free -h와 df -h로 메모리·디스크 확인](/assets/images/sql-practice/01-free-df.png)

*코랩 터미널은 RAM 약 11GiB, 디스크 약 88GiB가 확보된 쾌적한 상태입니다. 대용량 데이터 처리나 모델 파인튜닝에도 충분한 자원입니다.*

여기서 중요한 것은 완벽한 서버 점검이 아닙니다.

- "아, 코랩도 리눅스 환경이구나."
- "설치 전에 메모리와 저장 공간을 확인할 수 있구나."

이 정도를 이해하면 충분합니다.

---

## 4. 패키지 목록 업데이트하기

MySQL을 설치하기 전에 패키지 목록을 업데이트합니다.

```bash
sudo apt update
```

이 명령어는 현재 설치 가능한 프로그램 목록을 최신 상태로 가져옵니다. 쉽게 말하면 **"지금 설치할 수 있는 프로그램 목록을 새로 확인해 줘"**라는 뜻입니다. 리눅스에서 프로그램을 설치하기 전에 자주 사용하는 기본 명령어입니다.

![apt update 실행 화면](/assets/images/sql-practice/01-apt-update.png)

*`Hit`·`Get`·`Reading package lists`가 지나가면 정상입니다. 중간에 `404`가 보여도 대부분 오래된 미러 주소 때문이고, 설치는 계속 진행됩니다.*

---

## 5. MySQL 서버 설치하기

이제 MySQL 서버를 설치합니다.

```bash
sudo apt install -y mysql-server
```

여기서 `-y` 옵션은 설치 과정에서 나오는 질문에 자동으로 yes라고 답하는 옵션입니다. 설치가 완료될 때까지 잠시 기다립니다.

![apt install -y mysql-server 설치 과정](/assets/images/sql-practice/01-apt-install.png)

*`Setting up mysql-server-8.0`이 보이면 설치가 끝난 것입니다. 1~2분 정도 걸립니다.*

---

## 6. MySQL 서버 실행하기

설치만 했다고 바로 사용할 수 있는 것은 아닙니다. MySQL 서버를 실행해야 합니다.

```bash
sudo service mysql start
```

정상적으로 실행되었는지 확인합니다.

```bash
sudo service mysql status
```

![service mysql start와 status로 실행 상태 확인](/assets/images/sql-practice/01-service-status.png)

*`Active: active (running)`이 보이면 서버가 살아 있는 것입니다.*

일반 리눅스 서버에서는 `systemctl`을 많이 사용합니다.

```bash
sudo systemctl status mysql
```

하지만 구글 코랩 같은 컨테이너 환경에서는 `systemctl`이 제대로 동작하지 않을 수 있습니다. 그래서 이번 글에서는 `service` 명령어를 사용합니다.

> ⚠️ **`systemctl`이 안 되는 이유** — 코랩은 systemd 없이 도는 컨테이너입니다. `System has not been booted with systemd as init system`이라는 메시지가 나와도 고장이 아닙니다. 그냥 `sudo service mysql start`를 쓰세요.

---

## 7. MySQL 접속하기

이제 MySQL에 접속해 보겠습니다.

```bash
sudo mysql
```

정상적으로 접속되면 프롬프트가 `mysql>`로 바뀝니다. 이제부터는 리눅스 명령어가 아니라 **SQL 명령어**를 입력하는 상태입니다. 먼저 버전을 확인합니다.

```sql
SELECT VERSION();
```

```text
+-----------+
| VERSION() |
+-----------+
| 8.0.43    |
+-----------+
```

![sudo mysql 접속 후 SELECT VERSION() 결과](/assets/images/sql-practice/01-version.png)

*명령어 끝에는 세미콜론(`;`)을 붙여야 합니다. `8.0.x`가 나오면 접속 성공입니다.*

> 💡 위 버전 번호는 설치 시점에 따라 달라집니다. `8.0.x`면 정상입니다.
>
> 💡 코랩 셀에서 `sudo mysql`만 입력하면 대화형 프롬프트가 떠서 셀이 멈춘 것처럼 보입니다. 실습할 때는 `mysql -u root -e "SQL"` 형태로 한 줄씩 실행하거나, `%%bash` 셀에서 `mysql -u root <<'SQL' ... SQL` 형태로 여러 문장을 한 번에 보내는 편이 편합니다. 이 시리즈는 두 방식을 함께 씁니다.

---

## 8. 데이터베이스 만들기: 문자 집합부터 정하기

MySQL 실습에서는 한글뿐 아니라 다양한 기호와 이모지까지 문제없이 저장하기 위해 `utf8mb4` 문자 집합을 사용하는 것이 좋습니다.

MySQL 공식 문서에 따르면, 데이터베이스를 만들 때 지정하는 두 핵심 옵션은 다음과 같습니다.

- **CHARACTER SET(문자 집합)**: 데이터베이스에 문자를 어떤 코드로 인코딩해 저장할 것인가. `utf8mb4`는 한글·영문·이모지를 포함한 모든 유니코드 문자를 표현합니다.
- **COLLATE(정렬 규칙)**: 저장된 문자를 비교하고 정렬(`ORDER BY`)할 때 어떤 기준을 적용할 것인가. 대소문자 구분 여부, 언어별 정렬 순서 등을 정합니다.

참고로 MySQL 8.0 이상(8.4 포함)은 별도로 지정하지 않으면 기본 서버 문자 집합이 `utf8mb4`, 기본 정렬 규칙이 `utf8mb4_0900_ai_ci`입니다. 그래도 실습에서는 **직접 지정하는 습관**을 들이는 편이 좋습니다. 다른 서버로 옮겨도 한글이 깨지지 않기 때문입니다.

```sql
CREATE DATABASE school
DEFAULT CHARACTER SET utf8mb4
DEFAULT COLLATE utf8mb4_unicode_ci;
```

```text
Query OK, 1 row affected (0.01 sec)
```

생성된 데이터베이스 목록을 확인합니다.

```sql
SHOW DATABASES;
```

![CREATE DATABASE와 SHOW DATABASES 결과](/assets/images/sql-practice/01-create-db.png)

*system 계열 4개와 새로 만든 `school`이 함께 보이면 성공입니다.*

```sql
USE school;
```

```text
Database changed
```

> 💡 `SHOW DATABASES;`는 서버에 있는 모든 데이터베이스(서류함) 목록을 보여 줍니다. `USE school;`은 작업할 대상 데이터베이스를 `school`로 지정합니다. 이제부터 만드는 모든 테이블과 데이터는 `school` 안에 저장됩니다.

---

## 9. 테이블 만들기

테이블은 행과 칼럼으로 구성되는 가장 기본적인 데이터베이스 객체입니다. 데이터베이스 안의 모든 데이터는 테이블을 통해 저장됩니다.

학생 정보를 저장할 간단한 테이블을 만들어 보겠습니다.

```sql
CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

| 요소 | 의미 |
|---|---|
| `id INT AUTO_INCREMENT PRIMARY KEY` | 자동으로 1씩 늘어나는 학생 번호(기본키) |
| `name VARCHAR(50) NOT NULL` | 최대 50글자 이름, 빈칸 불가 |
| `grade INT` | 학년(숫자) |
| `class_name VARCHAR(50)` | 반 또는 학과 |
| `created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP` | 입력 시각 자동 기록 |

테이블이 만들어졌는지 확인합니다.

```sql
SHOW TABLES;
DESC students;
```

![DESC students 결과와 각 컬럼 설명](/assets/images/sql-practice/01-desc.png)

*`Field`는 컬럼 이름, `Type`은 데이터 종류, `Null`은 빈칸 허용 여부, `Key`의 `PRI`는 기본키, `Extra`의 `auto_increment`는 번호 자동 증가를 뜻합니다.*

![students 테이블의 컬럼 구조를 한눈에 정리한 그림](/assets/images/sql-practice/01-columns.png)

*id는 학번 같은 고유 번호, name은 이름, grade·class_name은 학년과 반, created_at은 등록 일시입니다. 기본키(Primary Key)는 동명이인이 있어도 학생 한 명 한 명을 절대 헷갈리지 않게 구분해 주는 가장 중요한 식별자입니다.*

---

## 10. 데이터 입력하기

이제 데이터를 입력합니다. 이름·학년·반만 넣으면 `id`와 `created_at`은 MySQL이 알아서 채웁니다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('김부장', 3, '컴퓨터과');
```

```text
Query OK, 1 row affected (0.01 sec)
```

```sql
INSERT INTO students (name, grade, class_name)
VALUES ('혼이', 1, '영혼반');
```

여러 데이터를 한 번에 넣을 수도 있습니다.

```sql
INSERT INTO students (name, grade, class_name)
VALUES
  ('라즈베리', 2, '임베디드반'),
  ('리눅스', 3, '서버반'),
  ('파이썬', 1, '프로그래밍반');
```

```text
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0
```

![INSERT 후 students 테이블 확인](/assets/images/sql-practice/01-insert.png)

*`Query OK, 1 row affected`는 명령이 성공해 1개 행이 추가되었다는 뜻입니다. 여러 행을 한 번에 넣으면 `3 rows affected`처럼 바뀝니다.*

> 💡 `INSERT INTO` 기본형은 `INSERT INTO 테이블명 (컬럼1, 컬럼2, ...) VALUES (값1, 값2, ...);`입니다. 문자는 작은따옴표로 감싸고 숫자는 그대로 씁니다. **컬럼 순서와 값 순서는 반드시 맞춰야** 합니다. 자세한 이야기는 3편에서 이어집니다.

---

## 11. 데이터 조회하기

입력한 데이터를 조회합니다.

```sql
SELECT * FROM students;
```

```text
+----+----------+-------+-------------+---------------------+
| id | name     | grade | class_name  | created_at          |
+----+----------+-------+-------------+---------------------+
|  1 | 김부장   |     3 | 컴퓨터과    | 2026-07-31 04:20:49 |
|  2 | 혼이     |     1 | 영혼반      | 2026-07-31 04:21:00 |
|  3 | 라즈베리 |     2 | 임베디드반  | 2026-07-31 04:21:22 |
|  4 | 리눅스   |     3 | 서버반      | 2026-07-31 04:21:22 |
|  5 | 파이썬   |     1 | 프로그래밍반| 2026-07-31 04:21:22 |
+----+----------+-------+-------------+---------------------+
5 rows in set (0.00 sec)
```

혼이가 말합니다.

> "부장님, 진짜 데이터가 들어갔어요!"

김부장이 대답합니다.

> "이제 SQL 실습실 문을 연 거지."

이제 조건을 걸어 조회해 보겠습니다. 3학년 학생만 보고 싶다면 이렇게 합니다.

```sql
SELECT * FROM students WHERE grade = 3;
```

이름과 학과만 보고 싶다면 다음처럼 입력합니다.

```sql
SELECT name, class_name FROM students;
```

SQL의 기본 흐름은 결국 이렇습니다.

> 데이터베이스 만들기 → 테이블 만들기 → 데이터 넣기 → 데이터 조회하기

오늘은 그 첫 번째 실습 환경을 만든 셈입니다.

---

## 12. MySQL에서 나가기, 그리고 다시 접속하기

```sql
EXIT;
```

또는 `QUIT;`도 됩니다. 그러면 다시 리눅스 터미널 화면으로 돌아옵니다.

MySQL 서버가 계속 실행 중이라면 다시 접속할 수 있습니다.

```bash
sudo mysql
```

만약 서버가 꺼져 있다면(`ERROR 2002` 등) 다시 실행합니다.

```bash
sudo service mysql start
sudo mysql
```

---

## 13. 런타임이 끊기면 데이터는 사라진다

구글 코랩은 임시 실습 환경입니다. 런타임이 종료되거나 초기화되면 설치한 MySQL 서버와 데이터가 사라질 수 있습니다.

여기서 중요한 점이 있습니다. 백업 명령을 실행하면 파일이 생기지만, **그 파일이 코랩 런타임 안에 있으면 함께 사라집니다.**

```bash
mysqldump -u root school > school_backup.sql
```

```text
/content/school_backup.sql   → 런타임과 함께 사라질 수 있음
/content/drive/MyDrive/...   → Google Drive에 남음
```

계속 보관하려면 Google Drive를 연결한 뒤 그 안에 저장해야 합니다.

```python
from google.colab import drive
drive.mount('/content/drive')
```

```text
Mounted at /content/drive
```

![코랩에서 Google Drive 마운트](/assets/images/sql-practice/01-drive-mount.png)

*왼쪽 파일 창에 `drive` 폴더와 그 안의 `MyDrive`가 보이면 연결된 것입니다.*

```bash
!mkdir -p /content/drive/MyDrive/mysql_backup
!mysqldump -u root school > /content/drive/MyDrive/mysql_backup/school_backup.sql
```

![드라이브에 저장한 백업 파일을 열어 본 화면](/assets/images/sql-practice/01-mysqldump.png)

*백업 파일을 열면 `CREATE TABLE`과 `INSERT` 문이 그대로 들어 있습니다. 이 파일만 있으면 언제든 같은 상태로 되돌릴 수 있습니다.*

![백업과 복원의 전체 흐름을 정리한 그림](/assets/images/sql-practice/01-poster-backup.jpg)

*김부장식으로 정리하면 이렇습니다. "백업은 만들었다고 끝이 아닙니다. 사라지지 않는 곳에 저장해야 진짜 백업입니다."*

복원은 반대 순서입니다. MySQL을 다시 설치·실행하고, 데이터베이스를 만든 뒤 백업 파일을 넣습니다.

```bash
sudo apt update
sudo apt install -y mysql-server
sudo service mysql start
sudo mysql -e "CREATE DATABASE IF NOT EXISTS school DEFAULT CHARACTER SET utf8mb4 DEFAULT COLLATE utf8mb4_unicode_ci;"
mysql -u root school < /content/drive/MyDrive/mysql_backup/school_backup.sql
```

> 💡 백업·복원은 23편에서 `mysqldump` 옵션과 복원 순서까지 제대로 다룹니다. 오늘은 "코랩 안의 파일은 같이 사라진다"는 사실만 기억하면 됩니다.

---

## 14. 자주 막히는 곳

| 증상 | 원인 | 해결 |
|---|---|---|
| `mysql: command not found` | 설치 안 됨 | `sudo apt install -y mysql-server` |
| 접속이 안 됨 | 서버가 꺼져 있음 | `sudo service mysql status` → `start` |
| `systemctl` 오류 | 코랩은 systemd가 없음 | `sudo service mysql start` |
| 한글이 `???`로 보임 | 문자 집합이 latin1 | DB를 `utf8mb4`로 다시 만들기 |
| `Can't connect to local MySQL server` | 서버 중지/소켓 문제 | 서버 재시작 후 재접속 |

한글 깨짐이 의심될 때는 생성 정보를 확인합니다.

```sql
SHOW CREATE DATABASE school;
```

![SHOW CREATE DATABASE로 문자 집합 확인](/assets/images/sql-practice/01-show-create-db.png)

*`CHARACTER SET utf8mb4`가 보이면 정상입니다.*

---

## 15. 오늘의 실습 코드 한 번에 실행하기

새 런타임에서 아래를 순서대로 실행하면 오늘 상태가 됩니다.

```bash
%%bash
sudo apt update
sudo apt install -y mysql-server
sudo service mysql start
```

```sql
CREATE DATABASE IF NOT EXISTS school
DEFAULT CHARACTER SET utf8mb4
DEFAULT COLLATE utf8mb4_unicode_ci;

USE school;

CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO students (name, grade, class_name)
VALUES
  ('김부장', 3, '컴퓨터과'),
  ('혼이', 1, '영혼반'),
  ('라즈베리', 2, '임베디드반'),
  ('리눅스', 3, '서버반'),
  ('파이썬', 1, '프로그래밍반');

SELECT * FROM students;
SELECT * FROM students WHERE grade = 3;
```

---

## 김부장의 정리

DBMS 설치와 간단한 데이터베이스 생성 실습을 구글 코랩 환경에 맞게 가볍게 재구성했습니다. 실제 서버 환경이라면 메모리, 스왑, 디스크, 계정, 권한, 커널 파라미터, 백업까지 꼼꼼하게 점검해야 합니다.

하지만 SQL을 처음 배우는 단계라면 너무 무겁게 시작할 필요는 없습니다. 일단 실행해 보고, 데이터베이스를 만들고, 테이블을 만들고, 데이터를 넣고, 조회 결과를 확인해 보는 것이 중요합니다.

> **"운영 서버는 아니지만, SQL 연습장으로는 충분하다."**

---

## 마무리

오늘 배운 핵심은 다음과 같습니다.

- 구글 코랩에서도 리눅스 터미널 명령어를 사용할 수 있다.
- `apt`로 MySQL 서버를 설치하고 `service`로 실행할 수 있다.
- `sudo mysql`로 접속하고 `CREATE DATABASE`·`CREATE TABLE`로 공간을 만든다.
- `INSERT`와 `SELECT`로 데이터를 넣고 조회한다.
- 코랩은 임시 환경이므로 남길 데이터는 Google Drive에 백업한다.

SQL 공부에서 가장 중요한 것은 완벽한 설치 환경이 아니라 **직접 실행해 보는 경험**입니다.

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> **1편 · 코랩 MySQL 실습 환경** · [시리즈 전체 보기](/categories/#database) · [2편 데이터베이스와 테이블 만들기 →](/database/sql-practice-02-database-table/)

**다음 시간 예고** — [SQL 실습 #02] MySQL 데이터베이스와 테이블 만들기. `CREATE DATABASE`와 `CREATE TABLE`을 한 줄씩 뜯어보고, 컬럼 타입과 이름을 어떻게 고르는지 정리합니다.
