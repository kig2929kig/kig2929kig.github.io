---
layout: single
title: "[SQL 실습 #02] MySQL 데이터베이스와 테이블 만들기 | CREATE DATABASE와 CREATE TABLE 기초"
excerpt: "데이터베이스는 서류 캐비닛, 테이블은 그 안의 서류철. CREATE DATABASE와 CREATE TABLE 문법을 한 줄씩 뜯어보고, 컬럼 타입·이름을 고르는 기준과 DESC로 구조 확인하는 법까지 정리합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL]
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 1편 코랩 MySQL 환경](/database/sql-practice-01-colab-mysql-setup/) · **2편 · 데이터베이스와 테이블** · [시리즈 전체 보기](/categories/#database) · [3편 데이터 입력 INSERT →](/database/sql-practice-03-insert-into/)

![CREATE DATABASE와 CREATE TABLE을 설명하는 김부장 표지](/assets/images/sql-practice/02-poster.jpg)

*"데이터베이스는 서류 캐비닛, 테이블은 캐비닛 안의 서류철입니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 구글 코랩 터미널에서 MySQL 서버를 설치하고, SQL 실습 환경을 만들었습니다.

```bash
sudo apt update
sudo apt install -y mysql-server
sudo service mysql start
sudo mysql
```

그리고 마지막에 아주 간단하게 `school` 데이터베이스와 `students` 테이블도 만들어 봤습니다. 지난 글의 핵심은 이것이었습니다.

> **내 컴퓨터에 MySQL을 직접 설치하지 않아도, 구글 코랩에서 임시 SQL 실습 환경을 만들 수 있다.**

이번 글에서는 그다음 단계로 넘어갑니다. 오늘의 주제는 **데이터베이스와 테이블 만들기**입니다.

지난 글에서는 일단 따라 입력해 보는 데 집중했다면, 이번 글에서는 명령어 안에 들어 있는 의미를 하나씩 풀어보겠습니다.

> **데이터베이스는 자료를 담는 큰 보관함이고, 테이블은 그 안에서 실제 데이터를 정리해 넣는 표입니다.**

---

## 오늘의 목표

1. `CREATE DATABASE` — 데이터베이스를 만드는 명령
2. `CREATE TABLE` — 테이블을 만드는 명령
3. `DESC` — 만든 구조를 확인하는 명령

---

## 1. 먼저 MySQL 서버 실행하기

구글 코랩 런타임을 새로 시작했다면 MySQL 서버가 꺼져 있을 수 있습니다. 먼저 서버를 실행합니다.

```bash
sudo service mysql start
sudo mysql
```

김부장은 왼쪽 코딩 창에 코드를 적어 두고 필요할 때 실행 버튼을 누르는 방법을 즐깁니다. 이 방법이 조금 더 편리하지만, **처음 배우는 분들은 직접 여러 번 반복해서 명령어를 입력해 보시기 바랍니다.** 예전부터 컴퓨터 업계에는 이런 말이 있습니다.

> **백문이 불여일타** — 백 번 보는 것보다 한 번 치는 것이 낫다.

![드라이브 연결과 백업 폴더를 확인하는 화면](/assets/images/sql-practice/02-drive-check.png)

*1편에서 Google Drive 연결과 `mysql_backup` 폴더 만들기를 마쳤다면 이 과정은 건너뛰어도 됩니다. 아직 안 했다면 [1편 13절](/database/sql-practice-01-colab-mysql-setup/)을 먼저 보고 오세요.*

---

## 2. 현재 데이터베이스 목록 확인하기

MySQL 안에 어떤 데이터베이스가 있는지 확인해 봅니다.

```sql
SHOW DATABASES;
```

처음 실행하면 보통 다음과 같은 기본 데이터베이스들이 보입니다.

```text
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
```

여기서 초보자가 가장 먼저 궁금해합니다.

> "어? 나는 만든 적이 없는데 왜 데이터베이스가 이미 있지?"

이 데이터베이스들은 MySQL이 내부 관리를 위해 기본으로 가지고 있는 **시스템 데이터베이스**입니다.

| 데이터베이스 | 담고 있는 것 |
|---|---|
| `information_schema` | 데이터베이스 구조 정보(테이블·컬럼 목록) |
| `mysql` | 사용자 계정과 권한 정보 |
| `performance_schema` | 성능 관련 정보 |
| `sys` | 관리하기 쉽게 정리된 시스템 뷰 |

처음 SQL을 배울 때는 이 시스템 데이터베이스를 **건드리지 않는 것**이 좋습니다. 우리는 실습용 데이터베이스를 따로 만들어 사용합니다.

---

## 3. 데이터베이스란?

데이터베이스는 데이터를 저장하고 관리하는 공간입니다. 조금 더 쉽게 표현하면 **관련 있는 테이블들을 모아두는 큰 보관함**입니다.

학교 정보를 관리한다고 생각해 보겠습니다.

```text
school (데이터베이스)
├── students  (학생)
├── teachers  (교사)
├── subjects  (과목)
└── scores    (성적)
```

이렇게 하나의 데이터베이스 안에 여러 개의 테이블이 들어갈 수 있습니다. `school`이라는 이름을 정했다면, 그 안에는 학생·교사·과목·성적처럼 **서로 관계 있는 데이터**를 넣습니다. 성적은 학생과 과목이 있어야 의미가 있으니, 한 데이터베이스에 모아 두고 `JOIN`으로 연결해 조회합니다(16편).

> 💡 **비유** — 데이터베이스는 **서류 캐비닛**, 테이블은 캐비닛 안의 **서류철**, 컬럼은 서류 양식의 **항목**, 행은 실제로 작성된 **서류 한 장**입니다.

---

## 4. CREATE DATABASE 기본 문법

데이터베이스를 만들 때 사용하는 명령어는 `CREATE DATABASE`입니다.

```sql
CREATE DATABASE 데이터베이스명;
```

`school`이라는 데이터베이스를 만들고 싶다면 이렇게 입력합니다.

```sql
CREATE DATABASE school;
```

하지만 실습에서는 한글 데이터도 다루게 될 가능성이 높습니다. 그래서 문자 집합을 함께 지정하는 것이 좋습니다.

```sql
CREATE DATABASE school
DEFAULT CHARACTER SET utf8mb4
DEFAULT COLLATE utf8mb4_unicode_ci;
```

MySQL 공식 문서에 따르면 `CREATE DATABASE`에서 `CHARACTER SET`과 `COLLATE` 절을 사용해 데이터베이스의 기본 문자 집합과 정렬 방식을 지정할 수 있습니다.

---

## 5. CHARACTER SET과 COLLATE는 무엇일까?

처음 보면 이 부분이 조금 어렵습니다. 두 줄만 나눠서 보면 됩니다.

```sql
DEFAULT CHARACTER SET utf8mb4
DEFAULT COLLATE utf8mb4_unicode_ci
```

**CHARACTER SET은 문자를 어떤 방식으로 저장할지** 정하는 설정입니다. 쉽게 말하면 "한글, 영어, 숫자, 이모지 같은 문자를 어떤 규칙으로 저장할까?"입니다. `utf8mb4`는 한글뿐 아니라 다양한 유니코드 문자와 이모지까지 저장할 수 있는 문자 집합입니다(1~4바이트 사용).

**COLLATE는 문자를 비교하고 정렬하는 규칙**입니다. 이름을 가나다순으로 정렬하거나, 영어 대소문자를 비교할 때 어떤 기준을 적용할지 정합니다.

| 설정 | 결정하는 것 | 예 |
|---|---|---|
| `CHARACTER SET` | 문자를 저장하는 방식 | `utf8mb4` |
| `COLLATE` | 문자를 비교·정렬하는 방식 | `utf8mb4_unicode_ci` (`ci` = 대소문자 무시) |

김부장식으로 말하면 이렇습니다.

> **"문자 집합은 글자를 저장하는 언어 규칙, 정렬 방식은 이름표를 어떤 순서로 줄 세울지 정하는 규칙입니다."**

---

## 6. 실습용 데이터베이스 만들기

```sql
CREATE DATABASE school
DEFAULT CHARACTER SET utf8mb4
DEFAULT COLLATE utf8mb4_unicode_ci;
```

```text
Query OK, 1 row affected (0.01 sec)
```

목록을 다시 확인합니다.

```sql
SHOW DATABASES;
USE school;
```

```text
Database changed
```

![school 데이터베이스 생성과 USE 결과](/assets/images/sql-practice/01-create-db.png)

*`school`이 목록에 보이고 `Database changed`가 나오면 성공입니다. 이제 만드는 테이블은 모두 `school` 안에 생성됩니다.*

### 이미 데이터베이스가 있다고 나오는 경우

1편을 따라 했다면 이미 `school`이 있을 수 있습니다. 그 상태에서 다시 실행하면 오류가 납니다.

```text
ERROR 1007 (HY000): Can't create database 'school'; database exists
```

두 가지 방법이 있습니다. 이미 있는 데이터베이스를 그대로 쓰거나(`USE school;`), 없을 때만 만들도록 하는 것입니다.

```sql
CREATE DATABASE IF NOT EXISTS school
DEFAULT CHARACTER SET utf8mb4
DEFAULT COLLATE utf8mb4_unicode_ci;
```

`IF NOT EXISTS`는 이런 뜻입니다.

> "school 데이터베이스가 없으면 만들고, 이미 있으면 오류를 내지 말고 넘어가 주세요."

**실습 스크립트에는 항상 `IF NOT EXISTS`를 붙이는 습관**을 권합니다. 몇 번을 다시 실행해도 안전하기 때문입니다.

---

## 7. 테이블을 만들기 전에: 데이터 타입 고르기

테이블 설계에서 가장 오래 고민하는 부분이 컬럼 타입입니다. 외울 필요는 없고, **자주 쓰는 다섯 개**만 정확히 알면 됩니다.

| 타입 | 쓰는 곳 | 예 | 주의 |
|---|---|---|---|
| `INT` | 정수 | 학년, 나이, 수량, 점수 | 소수점은 저장 안 됨 |
| `VARCHAR(n)` | 길이가 변하는 문자열 | 이름, 학과명 | n은 **글자 수**(바이트 아님) |
| `TEXT` | 긴 문자열 | 설명, 게시글 본문 | 인덱스에 그대로 못 씀 |
| `DATE` / `DATETIME` | 날짜 / 날짜+시각 | 생일, 등록일 | 문자열과 비교 시 형식 주의 |
| `DECIMAL(m,d)` | 정확한 소수 | 금액, 단가 | `FLOAT`은 오차 발생 |

### VARCHAR와 CHAR

```sql
CHAR(10)     -- 항상 10칸. 'SQL'을 넣으면 뒤가 공백으로 채워짐
VARCHAR(10)  -- 실제 글자만큼만. 'SQL'은 3칸
```

이름·주소처럼 길이가 들쭉날쭉한 값은 `VARCHAR`, 주민번호 앞자리나 국가 코드처럼 **항상 같은 길이**인 값은 `CHAR`가 맞습니다. 실습에서는 대부분 `VARCHAR`를 씁니다.

### 숫자를 문자열로 저장하면 생기는 일

점수를 `VARCHAR(3)`에 넣으면 `'100'`, `'95'`, `'9'`가 **글자로** 저장됩니다. 그 상태로 `SUM(score)`나 `ORDER BY score DESC`를 하면 `'9'`가 `'100'`보다 뒤에 오는 이상한 결과가 나옵니다. **계산·정렬할 값은 반드시 숫자 타입**으로 만드세요.

> ⚠️ **실무에서 자주 하는 실수** — 전화번호(`010-1234-5678`)를 `INT`로 만들면 앞의 0이 사라지고 `-`도 들어가지 않습니다. 이런 값은 `VARCHAR(20)`이 맞습니다. "숫자처럼 보이는 것"과 "계산할 것"은 다릅니다.

---

## 8. 테이블이란?

테이블은 실제 데이터가 저장되는 표입니다. 엑셀 표를 떠올리면 이해하기 쉽습니다.

```text
students 테이블
+----+----------+-------+-------------+
| id | name     | grade | class_name  |
+----+----------+-------+-------------+
| 1  | 김부장   | 3     | 컴퓨터과    |
| 2  | 혼이     | 1     | 영혼반      |
+----+----------+-------+-------------+
```

| 용어 | 뜻 |
|---|---|
| 행(row) | 실제 데이터 한 건 |
| 열(column) | 데이터의 항목(필드) |
| 테이블(table) | 행과 열로 구성된 데이터 저장 공간 |

학생 한 명의 정보가 한 줄로 들어가고, 이름·학년·반 이름 같은 항목이 열이 됩니다.

---

## 9. CREATE TABLE 기본 문법

```sql
CREATE TABLE 테이블명 (
  컬럼명 데이터타입 옵션,
  컬럼명 데이터타입 옵션,
  컬럼명 데이터타입 옵션
);
```

학생 정보를 저장할 `students` 테이블은 이렇게 만듭니다.

```sql
CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  grade      INT,
  class_name VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

한 줄씩 나눠 보겠습니다.

| 정의 | 뜻 |
|---|---|
| `id INT AUTO_INCREMENT PRIMARY KEY` | 정수, 자동 증가, 기본키 |
| `name VARCHAR(50) NOT NULL` | 최대 50글자, 빈 값 불가 |
| `grade INT` | 정수, NULL 허용 |
| `class_name VARCHAR(50)` | 최대 50글자, NULL 허용 |
| `created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP` | 입력 시각 자동 기록 |

**기본키(Primary Key)**는 행 하나하나를 절대 헷갈리지 않게 구분하는 값입니다. 동명이인이 둘 있어도 `id`가 다르면 다른 학생입니다. 그래서 기본키에는 두 가지 규칙이 있습니다.

1. 중복될 수 없다.
2. NULL이 될 수 없다.

**AUTO_INCREMENT**는 번호를 1, 2, 3… 자동으로 부여합니다. **NOT NULL**은 이름 없이 학생을 등록할 수 없도록 한 장치입니다. **DEFAULT CURRENT_TIMESTAMP**는 값을 넣지 않아도 현재 시각을 자동으로 기록합니다.

---

## 10. 테이블 만들기 실습

먼저 사용할 데이터베이스를 선택합니다.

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

SHOW TABLES;
DESC students;
```

![students 테이블 DESC 결과](/assets/images/sql-practice/01-desc.png)

*`DESC students;`는 만든 양식 종이의 칸 항목(설계도)을 다시 꺼내 점검하는 명령입니다.*

`DESC` 결과를 읽는 법은 간단합니다.

| 열 | 읽는 법 |
|---|---|
| `Field` | 컬럼 이름 |
| `Type` | 데이터 타입 |
| `Null = NO` | 반드시 값이 있어야 함(빈칸 불가) |
| `Key = PRI` | 기본키 |
| `Default = CURRENT_TIMESTAMP` | 값을 안 넣으면 현재 시각 자동 입력 |
| `Extra = auto_increment` | 자동 증가 |

예를 들어 `id` 행은 "정수형이고, 비워둘 수 없으며, 기본키이고, 자동 증가가 적용되어 있다"는 뜻입니다. `grade`·`class_name`은 `Null = YES`라 비워둘 수 있고, `created_at`은 기본값이 현재 시간이라 직접 입력하지 않아도 채워집니다.

---

## 11. 테이블·컬럼 이름 정할 때 주의할 점

처음 SQL을 배울 때는 이름 짓기가 별것 아닌 것처럼 보입니다. 하지만 데이터베이스에서는 이름을 잘 정하는 것이 중요합니다.

| 좋은 예 | 피할 예 | 이유 |
|---|---|---|
| `students`, `subject_name` | `학생정보`, `student name` | 공백·한글은 다루기 번거로움 |
| `created_at`, `class_name` | `1grade`, `select` | 숫자 시작 불가, 예약어 충돌 |
| 소문자 + `_` (snake_case) | `StudentName` | DB마다 대소문자 취급이 달라짐 |

특히 `SELECT`, `ORDER`, `TABLE`, `GROUP` 같은 단어는 SQL에서 이미 사용하는 **예약어**입니다. 컬럼명으로 쓰면 매번 백틱으로 감싸야 하니 처음부터 피하는 게 좋습니다.

---

## 12. 테이블을 잘못 만들었을 때

실습하다 보면 테이블을 잘못 만들 수 있습니다. 그럴 때는 삭제하고 다시 만듭니다.

```sql
DROP TABLE students;
```

이 명령은 테이블 안의 데이터까지 모두 삭제합니다. 그래서 실습에서는 안전하게 다음처럼 씁니다.

```sql
DROP TABLE IF EXISTS students;
```

> "students 테이블이 있으면 삭제하고, 없으면 오류 없이 넘어가 주세요."

데이터베이스 자체를 지울 수도 있습니다.

```sql
DROP DATABASE IF EXISTS school;
```

> ⚠️ `DROP DATABASE`는 캐비닛 하나를 통째로 버리는 명령입니다. 안에 든 서류(테이블과 데이터)도 같이 사라지고 되돌릴 수 없습니다. 실습에서도 실행 전에 한 번 더 확인하세요.

---

## 13. 한 번에 실행하는 실습 코드

처음부터 다시 실습하고 싶다면 아래 순서대로 실행하면 됩니다.

```sql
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

SHOW TABLES;
DESC students;
```

---

## 김부장의 정리

오늘은 MySQL에서 데이터베이스와 테이블을 만드는 방법을 알아봤습니다.

- `CREATE DATABASE`는 데이터베이스를 만든다.
- `USE`는 사용할 데이터베이스를 선택한다.
- `CREATE TABLE`은 테이블을 만든다.
- 테이블은 행과 열로 구성된다.
- 컬럼마다 데이터 타입과 옵션을 지정해야 한다.
- `PRIMARY KEY`는 행을 구분하는 고유 값, `AUTO_INCREMENT`는 번호 자동 증가다.
- `NOT NULL`은 빈 값을 허용하지 않고, `DEFAULT CURRENT_TIMESTAMP`는 현재 시간을 자동 기록한다.
- `DESC`는 테이블 구조를 확인한다.

김부장식으로 다시 정리하면 이렇습니다.

> **데이터베이스는 큰 보관함, 테이블은 그 안의 서류철, 컬럼은 서류 양식의 항목, 행은 실제로 작성된 한 장의 기록입니다.**

---

## 마무리

처음에는 `CREATE TABLE students (...)`가 낯설게 보일 수 있습니다. 하지만 하나씩 나누어 보면 그렇게 어렵지 않습니다.

- 어떤 이름의 테이블을 만들지 정하고,
- 어떤 항목을 저장할지 정하고,
- 각 항목에 어떤 데이터가 들어갈지 정하는 것.

이것이 `CREATE TABLE`의 핵심입니다.

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 1편 코랩 MySQL 환경](/database/sql-practice-01-colab-mysql-setup/) · **2편 · 데이터베이스와 테이블** · [시리즈 전체 보기](/categories/#database) · [3편 데이터 입력 INSERT →](/database/sql-practice-03-insert-into/)

**다음 시간 예고** — [SQL 실습 #03] MySQL 데이터 입력하기. 오늘 만든 `students` 테이블에 한 줄씩 넣는 방법, 여러 줄을 한 번에 넣는 방법, 넣은 뒤 확인하는 방법까지 살펴봅니다.
