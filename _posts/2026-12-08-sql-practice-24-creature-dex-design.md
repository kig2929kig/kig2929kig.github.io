---
layout: single
title: "[SQL 실습 #24] MySQL 미니 프로젝트 1 | 나만의 생물 도감 DB 만들기"
excerpt: "학생 성적표를 벗어나 나만의 생물 도감을 만듭니다. 분류·서식지·생물·특징 테이블로 나누고 다대다 관계를 연결 테이블로 풀며, 이미지 파일을 담을 LONGBLOB 컬럼까지 설계합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 코랩]
redirect_from:
  - "/database/sql-practice-13-creature-dex-design/"
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 23편 백업과 복원](/database/sql-practice-23-backup-restore/) · **24편 · 생물 도감 DB 설계** · [시리즈 전체 보기](/categories/#database) · [25편 이미지 저장 →](/database/sql-practice-25-creature-dex-image-blob/)

![생물 도감 DB 설계를 설명하는 김부장 표지](/assets/images/sql-practice/24-poster.jpg)

*"이제는 학생 성적표를 벗어나서, 나만의 도감 책을 데이터베이스로 만들어 보는 겁니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글까지는 MySQL의 기본 문법을 하나씩 배웠습니다.

```text
CREATE TABLE, INSERT, SELECT, WHERE, JOIN, GROUP BY,
HAVING, VIEW, INDEX, 트랜잭션, 백업과 복원
```

그리고 대부분의 실습은 `students`, `subjects`, `scores`처럼 학생 성적 데이터를 기준으로 진행했습니다. 이제부터는 작은 미니 프로젝트를 시작합니다. 주제는 **나만의 생물 도감 데이터베이스**입니다.

실제 캐릭터나 유명 IP가 아니라, 직접 만든 가상의 생물을 저장합니다.

```text
몽실토끼, 반짝도마뱀, 구름고래, 풀잎여우, 돌멩이거북, 밤하늘부엉이
```

생물의 이름·분류·서식지·희귀도·공격력·방어력뿐 아니라 **이미지 파일 자체**를 MySQL에 저장할 수 있도록 테이블을 설계합니다.

---

## 오늘의 목표

1. 생물 도감 DB 구조 이해하기
2. `creature_dex` 데이터베이스 만들기
3. `categories` 테이블 만들기
4. `habitats` 테이블 만들기
5. `creatures` 테이블 만들기
6. 이미지 저장용 `LONGBLOB` 컬럼 이해하기
7. `traits` 테이블 만들기
8. `creature_traits` 연결 테이블 만들기
9. 기본 생물 데이터 입력하기
10. 테이블 관계 확인하기

> **생물 도감 DB는 생물·분류·서식지·특징을 각각 테이블로 나누고, 필요한 곳에 외래키로 관계를 연결합니다.**

---

## 1. 생물 도감 DB는 어떤 구조일까?

도감에는 이런 정보가 들어갑니다.

```text
생물 이름, 분류, 서식지, 희귀도, 공격력, 방어력,
특징, 이미지, 설명, 등록일
```

이걸 하나의 테이블에 모두 넣을 수도 있습니다.

| 생물이름 | 분류 | 서식지 | 특징1 | 특징2 | 특징3 | 이미지 | 설명 |
|---|---|---|---|---|---|---|---|

하지만 포유류라는 분류가 여러 생물에 반복되고, 숲이라는 서식지도 반복됩니다. 그래서 테이블을 역할별로 나눕니다.

| 테이블 | 저장하는 것 |
|---|---|
| `categories` | 생물 분류 |
| `habitats` | 서식지 |
| `creatures` | 생물 기본 정보 |
| `traits` | 생물 특징 |
| `creature_traits` | 생물과 특징 연결 |

김부장식으로 말하면 이렇습니다.

> **"도감 책 한 권을 만들더라도 생물 명단, 분류표, 서식지표, 특징표를 따로 정리해 두는 겁니다."**

---

## 2. 이번 프로젝트의 테이블 관계

![생물 도감 DB의 전체 구조](/assets/images/sql-practice/24-concept.png)

*생물 도감의 개념도입니다. 생물을 가운데 두고 분류·서식지·특징이 연결됩니다.*

```text
categories
     ↑
creatures
     ↓
habitats
```

```text
categories.id ← creatures.category_id
habitats.id   ← creatures.habitat_id
```

즉, `creatures`는 분류 테이블과 서식지 테이블을 참조합니다. 그리고 생물과 특징은 조금 다르게 연결합니다.

```text
creatures
     ↑
creature_traits
     ↓
traits
```

왜 중간에 `creature_traits`가 필요할까요? 하나의 생물은 여러 특징을 가질 수 있습니다. 예를 들어 몽실토끼는 **순함, 빠름, 작음**을 가질 수 있습니다. 반대로 순함이라는 특징은 여러 생물에게 붙을 수 있습니다(몽실토끼, 구름고래, 풀잎여우).

이런 관계를 **다대다 관계**라고 합니다. 그래서 생물과 특징 사이에는 연결 테이블이 필요합니다.

김부장식으로 말하면 이렇습니다.

> **"몽실토끼에게 '순함' 스티커를 두 번 붙일 필요는 없습니다. 한 번만 붙이면 됩니다."**

---

## 3. 이미지 파일은 어떻게 저장할까?

이번 프로젝트에서는 이미지 파일 경로가 아니라 **이미지 파일 자체**를 DB에 저장합니다. 이를 위해 `creatures`에 다음 컬럼을 넣습니다.

```sql
image_name VARCHAR(100),
image_type VARCHAR(50),
image_data LONGBLOB
```

| 컬럼 | 역할 |
|---|---|
| `image_name` | 원본 이미지 파일 이름 (예: `mongsil_rabbit.png`) |
| `image_type` | 이미지 형식 (예: `image/png`) |
| `image_data` | 실제 이미지 파일 데이터 (`LONGBLOB`) |

`BLOB`은 **Binary Large Object**의 줄임말입니다. 이미지 파일은 글자가 아니라 바이너리 데이터입니다. 그래서 `VARCHAR`나 `TEXT`가 아니라 BLOB 계열 자료형을 사용합니다.

김부장식으로 말하면 이렇습니다.

> **"이미지 파일은 글자로 된 설명문이 아니라 그림 파일 그 자체입니다. 그래서 일반 글자 칸이 아니라, 큰 파일을 담는 별도 보관함이 필요합니다."**

---

## 4. 실무에서는 어떻게 할까?

잠깐 중요한 이야기를 하겠습니다. 실무에서는 이미지 파일 자체를 DB에 저장하기보다 **이미지는 파일 저장소에 두고 DB에는 경로만 저장**하는 경우도 많습니다.

| 방식 | 장점 | 단점 |
|---|---|---|
| 파일 저장소 + 경로 | DB 가볍고 빠름, CDN 연동 | 파일과 DB가 따로 관리됨 |
| DB에 직접 저장(BLOB) | 백업이 한 번에, 정합성 쉬움 | DB·백업 용량이 커짐, 입출력은 Python 필요 |

이번 프로젝트에서는 학습 목적상 이미지 자체를 MySQL에 저장하는 방법을 실습합니다.

- DB 안에 이미지까지 함께 보관되는 구조를 이해할 수 있다.
- BLOB 자료형을 직접 사용해 볼 수 있다.
- 백업 시 이미지 데이터까지 함께 포함되는 것을 확인할 수 있다.

단점도 있습니다.

- DB 용량이 커질 수 있다.
- 백업 파일 크기가 커질 수 있다.
- 이미지 입출력은 SQL만으로 다루기보다 Python 같은 언어와 함께 쓰는 것이 편하다.

그래서 오늘은 **이미지를 저장할 수 있는 테이블 구조를 먼저 설계**하고, 다음 글에서 Python으로 실제 이미지를 넣고 꺼냅니다.

---

## 5. creature_dex 데이터베이스 만들기

```sql
DROP DATABASE IF EXISTS creature_dex;
CREATE DATABASE creature_dex;

USE creature_dex;

SELECT DATABASE();
```

```text
+--------------+
| DATABASE()   |
+--------------+
| creature_dex |
+--------------+
```

이제 생물 도감 프로젝트를 위한 전용 데이터베이스가 준비되었습니다.

> 💡 `DROP DATABASE IF EXISTS`는 같은 이름의 기존 DB를 통째로 지웁니다. 실습을 처음부터 다시 할 때만 쓰고, 다른 데이터가 있다면 쓰지 마세요.

---

## 6. categories 테이블 만들기

```sql
CREATE TABLE categories (
  id            INT AUTO_INCREMENT PRIMARY KEY,
  category_name VARCHAR(50) NOT NULL UNIQUE,
  description   TEXT
);
```

| 컬럼 | 의미 |
|---|---|
| `id` | 분류 번호 |
| `category_name` | 분류 이름 (포유류, 파충류, 조류, 환상생물) |
| `description` | 분류 설명 |

`category_name`에는 `UNIQUE`를 붙였습니다. 같은 분류명이 중복으로 들어가지 않게 하기 위해서입니다. 포유류가 두 번 들어가면 도감 관리가 헷갈릴 수 있습니다.

## 7. habitats 테이블 만들기

```sql
CREATE TABLE habitats (
  id           INT AUTO_INCREMENT PRIMARY KEY,
  habitat_name VARCHAR(50) NOT NULL UNIQUE,
  climate      VARCHAR(50),
  description  TEXT
);
```

| 컬럼 | 의미 |
|---|---|
| `id` | 서식지 번호 |
| `habitat_name` | 서식지 이름 (숲, 사막, 하늘바다, 초원, 바위산) |
| `climate` | 기후 (온화함, 건조함, 습함) |
| `description` | 서식지 설명 |

---

## 8. creatures 테이블 만들기

```sql
CREATE TABLE creatures (
  id          INT AUTO_INCREMENT PRIMARY KEY,
  name        VARCHAR(50) NOT NULL,
  category_id INT NOT NULL,
  habitat_id  INT NOT NULL,
  rarity      VARCHAR(20) DEFAULT '보통',
  attack      INT CHECK (attack BETWEEN 0 AND 100),
  defense     INT CHECK (defense BETWEEN 0 AND 100),
  image_name  VARCHAR(100),
  image_type  VARCHAR(50),
  image_data  LONGBLOB,
  description TEXT,
  created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (category_id) REFERENCES categories(id),
  FOREIGN KEY (habitat_id)  REFERENCES habitats(id)
);
```

| 컬럼 | 의미 |
|---|---|
| `id` | 생물 번호 |
| `name` | 생물 이름 |
| `category_id` | 분류 번호 |
| `habitat_id` | 서식지 번호 |
| `rarity` | 희귀도 |
| `attack` / `defense` | 공격력 / 방어력 |
| `image_name` / `image_type` | 이미지 이름 / 형식 |
| `image_data` | 실제 이미지 데이터 |
| `description` | 생물 설명 |
| `created_at` | 등록일 |

핵심 관계는 다음 두 줄입니다.

```sql
FOREIGN KEY (category_id) REFERENCES categories(id),
FOREIGN KEY (habitat_id)  REFERENCES habitats(id)
```

즉, 생물은 반드시 **등록된 분류와 등록된 서식지**를 가져야 합니다.

> 💡 `attack`과 `defense`에 `CHECK`를 걸어 0~100 범위를 강제했습니다. 게임 데이터에서 150 같은 값이 들어오면 통계가 망가지기 때문입니다(13편).

---

## 9. image_data LONGBLOB 다시 보기

`LONGBLOB`은 큰 바이너리 데이터를 저장할 수 있는 자료형입니다. 이미지 파일은 내부적으로 0과 1로 이루어진 데이터입니다. PNG, JPG, WEBP 파일 자체를 DB에 넣으려면 문자열 컬럼이 아니라 바이너리 컬럼이 필요합니다.

또 이미지 데이터만 저장하면 나중에 어떤 파일인지 알기 어렵습니다. 그래서 `image_name`, `image_type`도 함께 저장합니다.

```text
image_name → mongsil_rabbit.png
image_type → image/png
image_data → 실제 이미지 데이터
```

김부장식으로 말하면 이렇습니다.

> **"사진만 덜렁 보관하면 나중에 무슨 파일인지 헷갈립니다. 파일 이름표와 파일 형식표를 같이 붙여두는 겁니다."**

---

## 10. traits 테이블 만들기

```sql
CREATE TABLE traits (
  id          INT AUTO_INCREMENT PRIMARY KEY,
  trait_name  VARCHAR(50) NOT NULL UNIQUE,
  description TEXT
);
```

예를 들어 순함, 빠름, 야행성, 희귀함, 단단함, 온순함, 민첩함, 위장 같은 특징이 들어갑니다. 특징 이름도 중복되지 않도록 `UNIQUE`를 사용했습니다.

---

## 11. creature_traits 연결 테이블 만들기

```sql
CREATE TABLE creature_traits (
  creature_id INT NOT NULL,
  trait_id    INT NOT NULL,
  PRIMARY KEY (creature_id, trait_id),
  FOREIGN KEY (creature_id) REFERENCES creatures(id),
  FOREIGN KEY (trait_id)    REFERENCES traits(id)
);
```

이 테이블에는 `id` 컬럼을 따로 만들지 않았습니다. 대신 두 컬럼을 묶어서 기본키로 사용했습니다.

```sql
PRIMARY KEY (creature_id, trait_id)
```

이 뜻은 "같은 생물과 같은 특징 조합은 한 번만 저장한다"입니다. 몽실토끼에게 순함이라는 특징을 두 번 넣을 필요는 없습니다.

![생물과 특징의 다대다 관계](/assets/images/sql-practice/24-erd-many.png)

*생물 하나에 여러 특징, 특징 하나에 여러 생물. 그래서 중간에 연결 테이블이 필요합니다.*

---

## 12. 전체 테이블 확인하기

```sql
SHOW TABLES;

DESC categories;
DESC habitats;
DESC creatures;
DESC traits;
DESC creature_traits;
```

```text
+------------------------+
| Tables_in_creature_dex |
+------------------------+
| categories             |
| creature_traits        |
| creatures              |
| habitats               |
| traits                 |
+------------------------+
```

`creatures`에서 `image_name`, `image_type`, `image_data`가 보이면 이미지 저장 준비가 된 것입니다.

![생물과 분류·서식지의 관계도](/assets/images/sql-practice/24-erd.png)

*`creatures.category_id`가 `categories.id`를, `creatures.habitat_id`가 `habitats.id`를 가리킵니다.*

---

## 13. 분류 데이터 입력하기

```sql
INSERT INTO categories (category_name, description)
VALUES ('포유류',   '털이 있고 새끼를 돌보는 생물 분류'),
       ('파충류',   '비늘이 있거나 단단한 피부를 가진 생물 분류'),
       ('조류',     '날개와 깃털을 가진 생물 분류'),
       ('환상생물', '상상 속에서 만들어진 특별한 생물 분류');

SELECT * FROM categories;
```

## 14. 서식지 데이터 입력하기

```sql
INSERT INTO habitats (habitat_name, climate, description)
VALUES ('숲',       '온화함',   '나무와 풀이 많은 조용한 지역'),
       ('사막',     '건조함',   '모래와 바위가 많은 뜨거운 지역'),
       ('하늘바다', '신비로움', '구름과 바다가 이어진 상상 속 지역'),
       ('초원',     '온화함',   '넓은 풀밭이 펼쳐진 지역'),
       ('바위산',   '건조함',   '바위가 많고 경사가 심한 산악 지역');

SELECT * FROM habitats;
```

## 15. 특징 데이터 입력하기

```sql
INSERT INTO traits (trait_name, description)
VALUES ('순함',   '공격성이 낮고 사람을 잘 따르는 특징'),
       ('빠름',   '이동 속도가 빠른 특징'),
       ('야행성', '밤에 주로 활동하는 특징'),
       ('희귀함', '쉽게 발견되지 않는 특징'),
       ('단단함', '방어력이 높은 특징'),
       ('온순함', '성격이 부드럽고 안정적인 특징'),
       ('민첩함', '움직임이 날렵한 특징'),
       ('위장',   '주변 환경에 잘 숨어드는 특징');

SELECT * FROM traits;
```

---

## 16. 생물 데이터 입력하기

오늘은 테이블 구조 설계가 목적이므로 이미지 파일 자체는 아직 넣지 않습니다. 이미지 관련 컬럼은 NULL로 둡니다.

```sql
INSERT INTO creatures (
  name, category_id, habitat_id,
  rarity, attack, defense,
  image_name, image_type, image_data, description)
VALUES
('몽실토끼',     1, 1, '보통', 35, 20, NULL, NULL, NULL, '몽실몽실한 털을 가진 숲속 생물'),
('반짝도마뱀',   2, 2, '희귀', 55, 30, NULL, NULL, NULL, '밤이 되면 꼬리가 은은하게 빛나는 생물'),
('구름고래',     4, 3, '전설', 80, 90, NULL, NULL, NULL, '하늘바다를 천천히 헤엄치는 거대한 생물'),
('풀잎여우',     1, 4, '보통', 45, 35, NULL, NULL, NULL, '풀잎 사이에 숨어 다니는 민첩한 생물'),
('돌멩이거북',   2, 5, '보통', 30, 85, NULL, NULL, NULL, '바위처럼 단단한 등껍질을 가진 생물'),
('밤하늘부엉이', 3, 1, '희귀', 60, 40, NULL, NULL, NULL, '밤하늘을 조용히 날아다니는 지혜로운 생물');

SELECT id, name, category_id, habitat_id, rarity, attack, defense
FROM creatures;
```

![생물 데이터 입력 결과](/assets/images/sql-practice/24-creatures.png)

*6마리의 생물이 등록되었습니다. image_* 컬럼은 아직 NULL입니다.*

---

## 17. 생물과 특징 연결하기

```sql
SELECT id, name FROM creatures;
SELECT id, trait_name FROM traits;

INSERT INTO creature_traits (creature_id, trait_id)
VALUES (1, 1), (1, 2),
       (2, 3), (2, 4),
       (3, 6), (3, 4),
       (4, 7), (4, 8),
       (5, 5),
       (6, 3), (6, 6);

SELECT * FROM creature_traits;
```

| 생물 | 특징 |
|---|---|
| 몽실토끼 | 순함, 빠름 |
| 반짝도마뱀 | 야행성, 희귀함 |
| 구름고래 | 온순함, 희귀함 |
| 풀잎여우 | 민첩함, 위장 |
| 돌멩이거북 | 단단함 |
| 밤하늘부엉이 | 야행성, 온순함 |

---

## 18. JOIN으로 생물 도감 확인하기

```sql
SELECT
  c.name           AS 생물이름,
  ca.category_name AS 분류,
  h.habitat_name   AS 서식지,
  c.rarity         AS 희귀도,
  c.attack         AS 공격력,
  c.defense        AS 방어력
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats AS h    ON c.habitat_id = h.id;
```

```text
+--------------+----------+----------+--------+--------+--------+
| 생물이름     | 분류     | 서식지   | 희귀도 | 공격력 | 방어력 |
+--------------+----------+----------+--------+--------+--------+
| 몽실토끼     | 포유류   | 숲       | 보통   |     35 |     20 |
| 반짝도마뱀   | 파충류   | 사막     | 희귀   |     55 |     30 |
| 구름고래     | 환상생물 | 하늘바다 | 전설   |     80 |     90 |
| 풀잎여우     | 포유류   | 초원     | 보통   |     45 |     35 |
| 돌멩이거북   | 파충류   | 바위산   | 보통   |     30 |     85 |
| 밤하늘부엉이 | 조류     | 숲       | 희귀   |     60 |     40 |
+--------------+----------+----------+--------+--------+--------+
```

![생물·분류·서식지를 JOIN한 도감](/assets/images/sql-practice/24-join.png)

*숫자로 저장된 category_id, habitat_id가 사람이 읽기 좋은 분류명과 서식지명으로 바뀌었습니다.*

---

## 19. 이미지 컬럼 상태 확인하기

```sql
SELECT id, name, image_name, image_type, image_data
FROM creatures;
```

현재는 이미지 파일을 아직 넣지 않았으므로 NULL이 보입니다. 이것은 정상입니다. 오늘은 이미지를 넣는 날이 아니라 **이미지를 넣을 수 있는 그릇을 만드는 날**입니다.

| 컬럼 | 그릇 |
|---|---|
| `image_name` | 이미지 파일 이름 |
| `image_type` | 이미지 형식 |
| `image_data` | 실제 이미지 데이터 |

다음 글에서 이 빈칸에 실제 이미지 데이터를 넣어 봅니다.

---

## 20. 생물 특징까지 JOIN으로 확인하기

```sql
SELECT
  c.name       AS 생물이름,
  t.trait_name AS 특징
FROM creatures AS c
JOIN creature_traits AS ct ON c.id = ct.creature_id
JOIN traits AS t           ON ct.trait_id = t.id
ORDER BY c.id;
```

![생물별 특징 조회](/assets/images/sql-practice/24-traits.png)

*하나의 생물이 여러 특징을 가질 수 있기 때문에 같은 생물 이름이 여러 번 나오는 것이 정상입니다.*

김부장식으로 말하면 이렇습니다.

> **"도감 생물 하나에 스티커가 여러 장 붙어 있는 겁니다. 몽실토끼에게는 '순함' 스티커와 '빠름' 스티커가 붙어 있는 거죠."**

---

## 21. 설계를 점검하는 질문 다섯 개

테이블을 만들고 끝내지 말고, 설계가 맞는지 스스로 물어보세요.

1. **분류가 바뀌면?** `categories` 한 행만 고치면 `creatures`는 자동으로 새 분류를 가리킵니다.
2. **같은 생물에 같은 특징을 두 번 붙이면?** `PRIMARY KEY (creature_id, trait_id)`가 막습니다.
3. **없는 서식지를 가진 생물을 넣으면?** 외래키가 `ERROR 1452`로 막습니다.
4. **분류를 지우면?** 그 분류를 쓰는 생물이 있으면 `ERROR 1451`로 막습니다(기본 `RESTRICT`).
5. **이미지가 100MB면?** `LONGBLOB`은 최대 4GB까지 가능하지만, `max_allowed_packet` 설정에 걸릴 수 있습니다.

---

## 22. 오늘 실습 코드 전체 정리

```sql
DROP DATABASE IF EXISTS creature_dex;
CREATE DATABASE creature_dex;
USE creature_dex;

CREATE TABLE categories (
  id INT AUTO_INCREMENT PRIMARY KEY,
  category_name VARCHAR(50) NOT NULL UNIQUE,
  description TEXT
);

CREATE TABLE habitats (
  id INT AUTO_INCREMENT PRIMARY KEY,
  habitat_name VARCHAR(50) NOT NULL UNIQUE,
  climate VARCHAR(50),
  description TEXT
);

CREATE TABLE creatures (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  category_id INT NOT NULL,
  habitat_id INT NOT NULL,
  rarity VARCHAR(20) DEFAULT '보통',
  attack INT CHECK (attack BETWEEN 0 AND 100),
  defense INT CHECK (defense BETWEEN 0 AND 100),
  image_name VARCHAR(100),
  image_type VARCHAR(50),
  image_data LONGBLOB,
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (category_id) REFERENCES categories(id),
  FOREIGN KEY (habitat_id) REFERENCES habitats(id)
);

CREATE TABLE traits (
  id INT AUTO_INCREMENT PRIMARY KEY,
  trait_name VARCHAR(50) NOT NULL UNIQUE,
  description TEXT
);

CREATE TABLE creature_traits (
  creature_id INT NOT NULL,
  trait_id INT NOT NULL,
  PRIMARY KEY (creature_id, trait_id),
  FOREIGN KEY (creature_id) REFERENCES creatures(id),
  FOREIGN KEY (trait_id) REFERENCES traits(id)
);

SHOW TABLES;

INSERT INTO categories (category_name, description)
VALUES ('포유류', '털이 있고 새끼를 돌보는 생물 분류'),
       ('파충류', '비늘이 있거나 단단한 피부를 가진 생물 분류'),
       ('조류', '날개와 깃털을 가진 생물 분류'),
       ('환상생물', '상상 속에서 만들어진 특별한 생물 분류');

INSERT INTO habitats (habitat_name, climate, description)
VALUES ('숲', '온화함', '나무와 풀이 많은 조용한 지역'),
       ('사막', '건조함', '모래와 바위가 많은 뜨거운 지역'),
       ('하늘바다', '신비로움', '구름과 바다가 이어진 상상 속 지역'),
       ('초원', '온화함', '넓은 풀밭이 펼쳐진 지역'),
       ('바위산', '건조함', '바위가 많고 경사가 심한 산악 지역');

INSERT INTO traits (trait_name, description)
VALUES ('순함', '공격성이 낮고 사람을 잘 따르는 특징'),
       ('빠름', '이동 속도가 빠른 특징'),
       ('야행성', '밤에 주로 활동하는 특징'),
       ('희귀함', '쉽게 발견되지 않는 특징'),
       ('단단함', '방어력이 높은 특징'),
       ('온순함', '성격이 부드럽고 안정적인 특징'),
       ('민첩함', '움직임이 날렵한 특징'),
       ('위장', '주변 환경에 잘 숨어드는 특징');

INSERT INTO creatures (
  name, category_id, habitat_id, rarity, attack, defense,
  image_name, image_type, image_data, description)
VALUES
('몽실토끼', 1, 1, '보통', 35, 20, NULL, NULL, NULL, '몽실몽실한 털을 가진 숲속 생물'),
('반짝도마뱀', 2, 2, '희귀', 55, 30, NULL, NULL, NULL, '밤이 되면 꼬리가 은은하게 빛나는 생물'),
('구름고래', 4, 3, '전설', 80, 90, NULL, NULL, NULL, '하늘바다를 천천히 헤엄치는 거대한 생물'),
('풀잎여우', 1, 4, '보통', 45, 35, NULL, NULL, NULL, '풀잎 사이에 숨어 다니는 민첩한 생물'),
('돌멩이거북', 2, 5, '보통', 30, 85, NULL, NULL, NULL, '바위처럼 단단한 등껍질을 가진 생물'),
('밤하늘부엉이', 3, 1, '희귀', 60, 40, NULL, NULL, NULL, '밤하늘을 조용히 날아다니는 지혜로운 생물');

INSERT INTO creature_traits (creature_id, trait_id)
VALUES (1, 1), (1, 2), (2, 3), (2, 4),
       (3, 6), (3, 4), (4, 7), (4, 8),
       (5, 5), (6, 3), (6, 6);

SELECT c.name AS 생물이름, ca.category_name AS 분류, h.habitat_name AS 서식지,
       c.rarity AS 희귀도, c.attack AS 공격력, c.defense AS 방어력
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats AS h ON c.habitat_id = h.id;

SELECT id, name, image_name, image_type, image_data FROM creatures;

SELECT c.name AS 생물이름, t.trait_name AS 특징
FROM creatures AS c
JOIN creature_traits AS ct ON c.id = ct.creature_id
JOIN traits AS t ON ct.trait_id = t.id
ORDER BY c.id;
```

---

## 김부장의 정리

- `creature_dex`는 생물 도감 프로젝트용 데이터베이스다.
- `categories`는 생물 분류, `habitats`는 서식지를 저장한다.
- `creatures`는 생물 기본 정보를 저장한다.
- `traits`는 생물 특징, `creature_traits`는 생물과 특징을 연결한다.
- `creatures.category_id`는 `categories.id`를, `creatures.habitat_id`는 `habitats.id`를 참조한다.
- `creature_traits`는 다대다 관계를 표현하기 위한 연결 테이블이다.
- `image_name`은 파일 이름, `image_type`은 형식, `image_data LONGBLOB`은 실제 이미지 데이터를 저장한다.

김부장식으로 다시 정리하면 이렇습니다.

> **생물 도감 DB는 도감 책을 서랍별로 나누어 정리한 것입니다. 분류 서랍, 서식지 서랍, 생물 서랍, 특징 서랍을 따로 만들고, 필요할 때 번호표로 연결해서 보는 구조입니다.**

---

## 마무리

그동안 사용했던 학생 성적 예제에서 벗어나, 직접 만든 생물 도감 데이터베이스를 설계했습니다. 특히 이미지 파일 자체를 DB에 저장하기 위해 `LONGBLOB` 컬럼을 준비했습니다.

```sql
image_data LONGBLOB
```

오늘은 이미지가 들어갈 그릇만 만들었습니다. 실제 이미지 파일을 MySQL에 넣으려면 파일을 바이너리 데이터로 읽어서 DB에 저장해야 합니다. 이 작업은 SQL만으로 설명하기보다 **Python과 함께 실습하는 것이 훨씬 이해하기 쉽습니다.**

김부장도 오늘은 빈 이미지 칸을 보며 말합니다.

> "도감 틀은 만들었다. 이제 다음 시간에는 진짜 그림을 넣어보자."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 23편 백업과 복원](/database/sql-practice-23-backup-restore/) · **24편 · 생물 도감 DB 설계** · [시리즈 전체 보기](/categories/#database) · [25편 이미지 저장 →](/database/sql-practice-25-creature-dex-image-blob/)

**다음 시간 예고** — [SQL 실습 #25] MySQL에 이미지 파일 저장하기. Python으로 `LONGBLOB` 컬럼에 이미지를 넣고 다시 꺼내 파일로 복원하는 흐름을 실습합니다.
