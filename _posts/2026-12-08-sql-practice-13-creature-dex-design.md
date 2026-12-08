---
layout: single
title: "[SQL 실습 #13] 미니 프로젝트 1: 나만의 생물 도감 DB 설계하기"
excerpt: "지금까지 배운 외래키·제약조건·복합키를 모두 사용해 5개 테이블짜리 생물 도감 데이터베이스를 설계합니다. 관계도(ERD) 그리는 법부터 시드 데이터 입력, JOIN으로 도감 확인까지."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 코랩]
---

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 12편 트랜잭션과 백업](/database/sql-practice-12-transaction-backup/) · **13편 · 생물 도감 설계** · [시리즈 전체 보기](/categories/#database) · [14편 이미지와 도감 조회 →](/database/sql-practice-14-creature-dex-image-query/)

12편까지 배운 것을 한 곳에 모읍니다. 주제는 **"나만의 생물 도감"** 입니다. 학생·성적 예제를 벗어나 직접 만든 가상의 생물을 저장하는 DB를 설계합니다. 여기에는 지금까지 나온 거의 모든 요소가 들어갑니다.

| 배운 것 | 이 프로젝트에서 |
|---|---|
| 테이블 설계·데이터 타입 (2편) | 5개 테이블, `TEXT`·`VARCHAR`·`LONGBLOB` |
| 기본키·AUTO_INCREMENT (7편) | 모든 표의 `id`, 그리고 **복합키** |
| 외래키 (8편) | 분류·서식지·특징 연결 |
| JOIN (8·9편) | 도감 조회 |
| 제약조건 (7편) | `UNIQUE`, `CHECK`, `DEFAULT` |

---

## 1. 요구사항 정리

만들기 전에 "무엇을 저장하고, 무엇을 물어볼 것인가"를 먼저 적습니다.

**저장할 것**

- 생물: 이름, 분류, 서식지, 희귀도, 공격력, 방어력, 설명, 그림(이미지)
- 분류: 포유류, 파충류, 조류, 환상생물 …
- 서식지: 숲, 사막, 하늘바다 … (기후 정보 포함)
- 특징: 순함, 야행성, 위장 … (한 생물이 여러 개 가질 수 있음)

**물어볼 것(조회)**

- 숲에 사는 생물은?
- 희귀한 생물만 보기
- 공격력 높은 순으로 정렬
- 이름으로 검색
- 생물의 특징 함께 보기

여기서 두 가지가 눈에 띕니다. **분류·서식지는 하나의 값**이므로 외래키로 연결하고, **특징은 여러 개**이므로 별도의 연결 테이블이 필요합니다.

---

## 2. 관계도(ERD) 그리기

```text
categories (분류)                 habitats (서식지)
  id (PK)                           id (PK)
  category_name (UNIQUE)            habitat_name (UNIQUE)
  description                       climate
        │                           description
        │                                  │
        └──────────┐        ┌──────────────┘
                   ▼        ▼
                 creatures (생물)
                   id (PK)
                   name
                   category_id  → categories.id
                   habitat_id   → habitats.id
                   rarity, attack, defense
                   image_name, image_type, image_data
                   description
                        │
                        │ 1 : N
                        ▼
              creature_traits (연결)
                   creature_id → creatures.id  ┐ 복합 PK
                   trait_id    → traits.id     ┘
                        ▲
                        │
                 traits (특징)
                   id (PK)
                   trait_name (UNIQUE)
```

읽는 법은 간단합니다. **선이 닿은 쪽이 부모(1), 화살표가 모인 쪽이 자식(N)** 입니다. 분류 하나에 여러 생물이 속하므로 `categories 1 : N creatures`입니다.

`creature_traits`는 생물과 특징의 **다대다 관계를 푸는 연결 테이블**입니다. 생물 하나에 특징이 여러 개, 특징 하나가 여러 생물에 붙을 수 있기 때문입니다.

![categories·creatures·habitats의 외래키 관계를 그린 그림](/assets/images/sql-practice/13-erd-fk.png)

*가운데 `creatures`를 기준으로 양쪽이 `1 : N`으로 연결됩니다. 분류 1개에 여러 생물이, 서식지 1개에 여러 생물이 속합니다. `creatures.category_id`와 `habitat_id`가 `FK`(외래키)라는 점, 그리고 `category_name`·`habitat_name`이 `UNIQUE`라는 점을 눈여겨보세요. 맨 아래 예시처럼 “몽실토끼는 포유류이고, 숲에 사는 생물”이라고 읽히는 것이 목표입니다.*

![creatures·creature_traits·traits의 다대다 관계를 그린 그림](/assets/images/sql-practice/13-erd-many-to-many.png)

*생물과 특징은 서로 직접 연결되지 않습니다. **가운데 `creature_traits`가 다리 역할**을 합니다. 생물 1개에 여러 특징이, 특징 1개가 여러 생물에 붙을 수 있기 때문입니다. 예시의 `몽실토끼(id 1)`는 `trait_id 2`를 통해 `빠름`이라는 특징을 가집니다. 이 구조를 이해하면 §6의 3중 JOIN이 자연스럽게 읽힙니다.*

---

## 3. 설계 결정 세 가지

### 1) 데이터베이스 분리

```sql
CREATE DATABASE IF NOT EXISTS creature_dex
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_unicode_ci;
USE creature_dex;
SELECT DATABASE();
```

```text
| DATABASE()   |
|--------------|
| creature_dex |
```

학교 예제(`school`)와 섞지 않고 별도 DB를 씁니다. 프로젝트 단위로 DB를 나누면 백업·복원도 편합니다.

### 2) 이미지는 `LONGBLOB`

```sql
image_name VARCHAR(100),
image_type VARCHAR(50),
image_data LONGBLOB
```

이미지 파일은 0과 1로 된 **바이너리**입니다. 문자열 컬럼에는 넣을 수 없습니다.

| 타입 | 최대 크기 | 용도 |
|---|---|---|
| `BLOB` | 64KB | 작은 아이콘 |
| `MEDIUMBLOB` | 16MB | 일반 사진 |
| `LONGBLOB` | 4GB | 큰 이미지 |

`image_data`만 저장하면 나중에 어떤 파일인지 알 수 없으므로 **파일 이름과 MIME 타입(`image/png`)을 함께** 저장합니다. 실제로 이미지를 넣고 꺼내는 작업은 다음 편에서 파이썬으로 합니다.

### 3) 연결 테이블은 복합키

```sql
CREATE TABLE creature_traits (
  creature_id INT NOT NULL,
  trait_id    INT NOT NULL,
  PRIMARY KEY (creature_id, trait_id),
  ...
);
```

`id` 컬럼을 따로 두지 않고 **두 컬럼을 묶어 기본키**로 만들었습니다. 이렇게 하면 "몽실토끼 - 순함"이 두 번 들어가는 것을 DB가 막습니다. 별도 `id`가 필요 없는 전형적인 연결 테이블 형태입니다.

---

## 4. 테이블 만들기 (부모 → 자식 순서)

```sql
USE creature_dex;

DROP TABLE IF EXISTS creature_traits;
DROP TABLE IF EXISTS creatures;
DROP TABLE IF EXISTS traits;
DROP TABLE IF EXISTS habitats;
DROP TABLE IF EXISTS categories;

CREATE TABLE categories (
  id            INT AUTO_INCREMENT PRIMARY KEY,
  category_name VARCHAR(50) NOT NULL UNIQUE,
  description   TEXT
);

CREATE TABLE habitats (
  id           INT AUTO_INCREMENT PRIMARY KEY,
  habitat_name VARCHAR(50) NOT NULL UNIQUE,
  climate      VARCHAR(50),
  description  TEXT
);

CREATE TABLE creatures (
  id          INT AUTO_INCREMENT PRIMARY KEY,
  name        VARCHAR(50) NOT NULL,
  category_id INT NOT NULL,
  habitat_id  INT NOT NULL,
  rarity      VARCHAR(20) DEFAULT '보통',
  attack      INT CHECK (attack  BETWEEN 0 AND 100),
  defense     INT CHECK (defense BETWEEN 0 AND 100),
  image_name  VARCHAR(100),
  image_type  VARCHAR(50),
  image_data  LONGBLOB,
  description TEXT,
  created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (category_id) REFERENCES categories(id),
  FOREIGN KEY (habitat_id)  REFERENCES habitats(id)
);

CREATE TABLE traits (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  trait_name VARCHAR(50) NOT NULL UNIQUE,
  description TEXT
);

CREATE TABLE creature_traits (
  creature_id INT NOT NULL,
  trait_id    INT NOT NULL,
  PRIMARY KEY (creature_id, trait_id),
  FOREIGN KEY (creature_id) REFERENCES creatures(id) ON DELETE CASCADE,
  FOREIGN KEY (trait_id)    REFERENCES traits(id)    ON DELETE CASCADE
);

SHOW TABLES;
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

`creature_traits`에 `ON DELETE CASCADE`를 붙였습니다. 생물을 지우면 그 생물의 특징 연결도 함께 사라져야 하기 때문입니다. 연결만 남으면 "없는 생물의 특징"이 되어 무결성이 깨집니다.

---

## 5. 시드 데이터 넣기

분류·서식지·특징부터 넣습니다(부모 먼저).

```sql
INSERT INTO categories (category_name, description) VALUES
 ('포유류',  '털이 있고 새끼를 돌보는 생물 분류'),
 ('파충류',  '비늘이 있거나 단단한 피부를 가진 생물 분류'),
 ('조류',    '날개와 깃털을 가진 생물 분류'),
 ('환상생물','상상 속에서 만들어진 특별한 생물 분류');

INSERT INTO habitats (habitat_name, climate, description) VALUES
 ('숲',      '온화함',  '나무와 풀이 많은 조용한 지역'),
 ('사막',    '건조함',  '모래와 바위가 많은 뜨거운 지역'),
 ('하늘바다','신비로움','구름과 바다가 이어진 상상 속 지역'),
 ('초원',    '온화함',  '넓은 풀밭이 펼쳐진 지역'),
 ('바위산',  '건조함',  '바위가 많고 경사가 심한 산악 지역');

INSERT INTO traits (trait_name, description) VALUES
 ('순함',  '공격성이 낮고 사람을 잘 따르는 특징'),
 ('빠름',  '이동 속도가 빠른 특징'),
 ('야행성','밤에 주로 활동하는 특징'),
 ('희귀함','쉽게 발견되지 않는 특징'),
 ('단단함','방어력이 높은 특징'),
 ('온순함','성격이 부드럽고 안정적인 특징'),
 ('민첩함','움직임이 날렵한 특징'),
 ('위장',  '주변 환경에 잘 숨어드는 특징');
```

```sql
SELECT * FROM categories;
SELECT * FROM habitats;
```

| id | category_name | description |
|---:|---|---|
| 1 | 포유류 | 털이 있고 새끼를 돌보는 생물 분류 |
| 2 | 파충류 | 비늘이 있거나 단단한 피부를 가진 생물 분류 |
| 3 | 조류 | 날개와 깃털을 가진 생물 분류 |
| 4 | 환상생물 | 상상 속에서 만들어진 특별한 생물 분류 |

| id | habitat_name | climate |
|---:|---|---|
| 1 | 숲 | 온화함 |
| 2 | 사막 | 건조함 |
| 3 | 하늘바다 | 신비로움 |
| 4 | 초원 | 온화함 |
| 5 | 바위산 | 건조함 |

이제 생물을 넣습니다. 이미지 컬럼은 다음 편에서 채우므로 `NULL`로 둡니다.

```sql
INSERT INTO creatures
 (name, category_id, habitat_id, rarity, attack, defense, description)
VALUES
 ('몽실토끼',     1, 1, '보통', 35, 20, '몽실몽실한 털을 가진 숲속 생물'),
 ('반짝도마뱀',   2, 2, '희귀', 55, 30, '밤이 되면 꼬리가 은은하게 빛나는 생물'),
 ('구름고래',     4, 3, '전설', 80, 90, '하늘바다를 천천히 헤엄치는 거대한 생물'),
 ('풀잎여우',     1, 4, '보통', 45, 35, '풀잎 사이에 숨어 다니는 민첩한 생물'),
 ('돌멩이거북',   2, 5, '보통', 30, 85, '바위처럼 단단한 등껍질을 가진 생물'),
 ('밤하늘부엉이', 3, 1, '희귀', 60, 40, '밤하늘을 조용히 날아다니는 지혜로운 생물');
```

```sql
SELECT id, name, category_id, habitat_id, rarity, attack, defense FROM creatures;
```

| id | name | category_id | habitat_id | rarity | attack | defense |
|---:|---|---:|---:|---|---:|---:|
| 1 | 몽실토끼 | 1 | 1 | 보통 | 35 | 20 |
| 2 | 반짝도마뱀 | 2 | 2 | 희귀 | 55 | 30 |
| 3 | 구름고래 | 4 | 3 | 전설 | 80 | 90 |
| 4 | 풀잎여우 | 1 | 4 | 보통 | 45 | 35 |
| 5 | 돌멩이거북 | 2 | 5 | 보통 | 30 | 85 |
| 6 | 밤하늘부엉이 | 3 | 1 | 희귀 | 60 | 40 |

생물과 특징을 연결합니다.

```sql
INSERT INTO creature_traits (creature_id, trait_id) VALUES
 (1, 1), (1, 2),        -- 몽실토끼: 순함, 빠름
 (2, 3), (2, 4),        -- 반짝도마뱀: 야행성, 희귀함
 (3, 6), (3, 4),        -- 구름고래: 온순함, 희귀함
 (4, 7), (4, 8),        -- 풀잎여우: 민첩함, 위장
 (5, 5),                -- 돌멩이거북: 단단함
 (6, 3), (6, 6);        -- 밤하늘부엉이: 야행성, 온순함
```

같은 조합을 한 번 더 넣어 보면 복합키가 막아 줍니다.

```sql
INSERT INTO creature_traits (creature_id, trait_id) VALUES (1, 1);
```

```text
ERROR 1062 (23000): Duplicate entry '1-1' for key 'creature_traits.PRIMARY'
```

---

## 6. 만든 구조 검증하기

### 생물 + 분류 + 서식지

```sql
SELECT c.name        AS 생물이름,
       ca.category_name AS 분류,
       h.habitat_name   AS 서식지,
       c.rarity     AS 희귀도,
       c.attack     AS 공격력,
       c.defense    AS 방어력
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats   AS h  ON c.habitat_id  = h.id
ORDER BY c.id;
```

| 생물이름 | 분류 | 서식지 | 희귀도 | 공격력 | 방어력 |
|---|---|---|---:|---:|---:|
| 몽실토끼 | 포유류 | 숲 | 보통 | 35 | 20 |
| 반짝도마뱀 | 파충류 | 사막 | 희귀 | 55 | 30 |
| 구름고래 | 환상생물 | 하늘바다 | 전설 | 80 | 90 |
| 풀잎여우 | 포유류 | 초원 | 보통 | 45 | 35 |
| 돌멩이거북 | 파충류 | 바위산 | 보통 | 30 | 85 |
| 밤하늘부엉이 | 조류 | 숲 | 희귀 | 60 | 40 |

숫자로 저장했던 `category_id`, `habitat_id`가 사람이 읽는 이름으로 바뀌었습니다. **외래키 + JOIN이 실제로 값을 만드는 순간**입니다.

![생물·분류·서식지를 JOIN한 도감 조회 결과](/assets/images/sql-practice/13-join-creature-habitat.png)

*`creatures`에 `categories`와 `habitats`를 붙인 결과입니다. 6마리가 모두 나오고, `분류`와 `서식지`가 포유류·숲·전설 같은 **사람이 읽는 말**로 채워졌습니다. `category_id`·`habitat_id`를 하나라도 JOIN에서 빼먹으면 이 컬럼들은 나오지 않습니다.*

### 생물 + 특징

```sql
SELECT c.name AS 생물이름, t.trait_name AS 특징
FROM creatures AS c
JOIN creature_traits AS ct ON c.id = ct.creature_id
JOIN traits AS t           ON ct.trait_id = t.id
ORDER BY c.id, t.id;
```

| 생물이름 | 특징 |
|---|---|
| 몽실토끼 | 순함 |
| 몽실토끼 | 빠름 |
| 반짝도마뱀 | 야행성 |
| 반짝도마뱀 | 희귀함 |
| 구름고래 | 희귀함 |
| 구름고래 | 온순함 |
| 풀잎여우 | 민첩함 |
| 풀잎여우 | 위장 |
| 돌멩이거북 | 단단함 |
| 밤하늘부엉이 | 야행성 |
| 밤하늘부엉이 | 온순함 |

한 생물이 여러 행으로 나오는 것이 정상입니다. 1:N 관계를 펼치면 그렇습니다. 한 줄로 모으고 싶다면 `GROUP_CONCAT`을 씁니다.

![생물과 특징을 연결 테이블로 JOIN한 결과](/assets/images/sql-practice/13-join-traits.png)

*`creatures` → `creature_traits` → `traits`로 이어 붙인 결과입니다. `몽실토끼`가 `순함`·`빠름` 두 행으로 나오는 것처럼, 한 생물이 특징 수만큼 행을 반복합니다. 11행이 나온 것은 생물 6마리에 붙은 특징이 모두 11개이기 때문입니다.*

```sql
SELECT c.name AS 생물이름,
       GROUP_CONCAT(t.trait_name ORDER BY t.id SEPARATOR ', ') AS 특징
FROM creatures AS c
JOIN creature_traits AS ct ON c.id = ct.creature_id
JOIN traits AS t           ON ct.trait_id = t.id
GROUP BY c.id, c.name;
```

| 생물이름 | 특징 |
|---|---|
| 몽실토끼 | 순함, 빠름 |
| 반짝도마뱀 | 야행성, 희귀함 |
| 구름고래 | 희귀함, 온순함 |
| 풀잎여우 | 민첩함, 위장 |
| 돌멩이거북 | 단단함 |
| 밤하늘부엉이 | 야행성, 온순함 |

### 분류별 개체 수

```sql
SELECT ca.category_name AS 분류, COUNT(*) AS 개체수
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
GROUP BY ca.id, ca.category_name
ORDER BY 개체수 DESC;
```

| 분류 | 개체수 |
|---|---:|
| 포유류 | 2 |
| 파충류 | 2 |
| 조류 | 1 |
| 환상생물 | 1 |

---

## 7. 설계를 점검하는 질문 다섯 개

DB 설계가 끝나면 스스로에게 물어보세요.

1. **같은 값이 여러 번 저장되는 곳이 있나?** → 분류·서식지·특징을 분리해 해결.
2. **한 컬럼에 여러 값이 들어가나?** → `traits`를 쉼표로 나열하지 않고 연결 테이블로 해결.
3. **값이 없어도 되는 컬럼인가?** → 이미지·설명은 NULL 허용, 이름·분류는 `NOT NULL`.
4. **중복되면 안 되는 값은?** → `category_name`, `habitat_name`, `trait_name`에 `UNIQUE`.
5. **지워지면 함께 사라져야 하는 것은?** → `creature_traits`에 `ON DELETE CASCADE`.

이 다섯 개에 답할 수 있으면 실무 테이블도 대부분 읽을 수 있습니다.

---

## 8. 오늘 실습 전체 코드

새 환경에서 아래를 실행하면 13편 상태가 됩니다. (14편은 이 데이터를 그대로 이어 씁니다.)

```sql
CREATE DATABASE IF NOT EXISTS creature_dex
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_unicode_ci;
USE creature_dex;

DROP TABLE IF EXISTS creature_traits;
DROP TABLE IF EXISTS creatures;
DROP TABLE IF EXISTS traits;
DROP TABLE IF EXISTS habitats;
DROP TABLE IF EXISTS categories;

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
  FOREIGN KEY (creature_id) REFERENCES creatures(id) ON DELETE CASCADE,
  FOREIGN KEY (trait_id) REFERENCES traits(id) ON DELETE CASCADE
);

INSERT INTO categories (category_name, description) VALUES
 ('포유류','털이 있고 새끼를 돌보는 생물 분류'),
 ('파충류','비늘이 있거나 단단한 피부를 가진 생물 분류'),
 ('조류','날개와 깃털을 가진 생물 분류'),
 ('환상생물','상상 속에서 만들어진 특별한 생물 분류');
INSERT INTO habitats (habitat_name, climate, description) VALUES
 ('숲','온화함','나무와 풀이 많은 조용한 지역'),
 ('사막','건조함','모래와 바위가 많은 뜨거운 지역'),
 ('하늘바다','신비로움','구름과 바다가 이어진 상상 속 지역'),
 ('초원','온화함','넓은 풀밭이 펼쳐진 지역'),
 ('바위산','건조함','바위가 많고 경사가 심한 산악 지역');
INSERT INTO traits (trait_name, description) VALUES
 ('순함','공격성이 낮고 사람을 잘 따르는 특징'),
 ('빠름','이동 속도가 빠른 특징'),
 ('야행성','밤에 주로 활동하는 특징'),
 ('희귀함','쉽게 발견되지 않는 특징'),
 ('단단함','방어력이 높은 특징'),
 ('온순함','성격이 부드럽고 안정적인 특징'),
 ('민첩함','움직임이 날렵한 특징'),
 ('위장','주변 환경에 잘 숨어드는 특징');
INSERT INTO creatures (name, category_id, habitat_id, rarity, attack, defense, description) VALUES
 ('몽실토끼',1,1,'보통',35,20,'몽실몽실한 털을 가진 숲속 생물'),
 ('반짝도마뱀',2,2,'희귀',55,30,'밤이 되면 꼬리가 은은하게 빛나는 생물'),
 ('구름고래',4,3,'전설',80,90,'하늘바다를 천천히 헤엄치는 거대한 생물'),
 ('풀잎여우',1,4,'보통',45,35,'풀잎 사이에 숨어 다니는 민첩한 생물'),
 ('돌멩이거북',2,5,'보통',30,85,'바위처럼 단단한 등껍질을 가진 생물'),
 ('밤하늘부엉이',3,1,'희귀',60,40,'밤하늘을 조용히 날아다니는 지혜로운 생물');
INSERT INTO creature_traits (creature_id, trait_id) VALUES
 (1,1),(1,2),(2,3),(2,4),(3,6),(3,4),(4,7),(4,8),(5,5),(6,3),(6,6);
```

---

## 마무리

- 설계는 **요구사항(무엇을 저장·조회할지) → 관계도 → 테이블** 순서로 한다.
- 반복되는 값(분류·서식지·특징)은 분리하고, 연결은 외래키로 한다.
- 다대다 관계는 연결 테이블 + **복합 기본키**로 푼다.
- 이미지는 `LONGBLOB`에, 파일 이름·타입과 함께 저장한다.
- 부모 테이블을 먼저 만들고, 자식부터 지운다.

다음 편이 이 시리즈의 마지막입니다. **파이썬으로 이미지 파일을 DB에 넣고 꺼내는 법**과, 지금 만든 구조로 **도감 조회 기능**(분류·서식지·희귀도 필터, 이름 검색, 정렬)을 완성합니다.

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 12편 트랜잭션과 백업](/database/sql-practice-12-transaction-backup/) · **13편 · 생물 도감 설계** · [시리즈 전체 보기](/categories/#database) · [14편 이미지와 도감 조회 →](/database/sql-practice-14-creature-dex-image-query/)
