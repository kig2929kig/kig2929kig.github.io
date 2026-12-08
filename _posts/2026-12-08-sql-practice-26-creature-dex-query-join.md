---
layout: single
title: "[SQL 실습 #26] MySQL 미니 프로젝트 3 | 생물 도감 조회 기능 만들기"
excerpt: "생물·분류·서식지·특징을 JOIN으로 한 장의 도감 카드로 합칩니다. 이미지 크기까지 함께 조회하고, 희귀도·분류·서식지 필터와 공격력 정렬, 이름 검색까지 붙여 26편 시리즈를 완성합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 데이터 분석]
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 25편 이미지 저장](/database/sql-practice-25-creature-dex-image-blob/) · **26편 · 도감 조회 기능** · [시리즈 전체 보기](/categories/#database) · **완결**

![도감 조회 기능을 설명하는 김부장 표지](/assets/images/sql-practice/26-poster.jpg)

*"생물 이름은 생물 서랍에, 분류 이름은 분류 서랍에, 서식지 이름은 서식지 서랍에 있습니다. 오늘은 이 서랍들을 한 화면에 펼쳐보는 시간입니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 MySQL의 `LONGBLOB` 컬럼에 이미지 파일을 직접 저장하고 다시 꺼내는 실습을 했습니다.

```python
with open("mongsil_rabbit.png", "rb") as f:
    image_data = f.read()
```

```sql
SELECT id, name, image_name, image_type, LENGTH(image_data) AS image_size
FROM creatures;
```

이번 글에서는 생물 도감 DB의 정보를 보기 좋게 조회해 보겠습니다. 지금 생물 정보는 여러 테이블에 나뉘어 저장되어 있습니다.

| 테이블 | 저장하는 것 |
|---|---|
| `creatures` | 생물 기본 정보 |
| `categories` | 생물 분류 |
| `habitats` | 서식지 |

도감처럼 보기 좋게 출력하려면 이 테이블들을 `JOIN`으로 연결해야 합니다.

---

## 오늘의 목표

1. `creatures`의 숫자 외래키 다시 이해하기
2. `categories`, `habitats` 테이블 확인하기
3. `JOIN`으로 생물과 분류 연결하기
4. `JOIN`으로 생물과 서식지 연결하기
5. 세 테이블을 한 번에 `JOIN`하기
6. 이미지 파일 이름과 이미지 크기 함께 조회하기
7. `WHERE`로 조건 검색하기
8. `ORDER BY`로 정렬하기
9. 별칭 `AS`로 결과를 도감처럼 보기 좋게 만들기
10. 자주 쓰는 조회 SQL 정리하기

> **creatures에는 분류명과 서식지명이 직접 들어 있는 것이 아니라 `category_id`, `habitat_id`라는 번호가 들어 있습니다. 사람이 읽기 좋은 이름으로 보려면 JOIN이 필요합니다.**

---

## 1. 현재 creatures 테이블 확인하기

```bash
!sudo service mysql start
!sudo mysql -u root -p1234 -e "USE creature_dex; SHOW TABLES;"
```

```sql
SELECT id, name, category_id, habitat_id, rarity, attack, defense
FROM creatures;
```

![creatures 테이블의 숫자 외래키](/assets/images/sql-practice/26-creatures.png)

*`category_id`와 `habitat_id`가 숫자로만 보입니다. 무슨 분류인지, 어디 사는지 바로 알기 어렵습니다.*

```text
category_id → 이 생물이 어떤 분류에 속하는지 나타내는 번호
habitat_id  → 이 생물이 어떤 서식지에 사는지 나타내는 번호
```

그래서 `categories`, `habitats` 테이블과 연결해야 합니다.

---

## 2. categories 테이블 확인하기

```sql
SELECT * FROM categories;
```

```text
+----+-------------+------------------------------------------+
| id | category_name | description                            |
+----+-------------+------------------------------------------+
|  1 | 포유류      | 털이 있고 새끼를 돌보는 생물 분류       |
|  2 | 파충류      | 비늘이 있거나 단단한 피부를 가진 생물 분류 |
|  3 | 조류        | 날개와 깃털을 가진 생물 분류            |
|  4 | 환상생물    | 상상 속에서 만들어진 특별한 생물 분류    |
+----+-------------+------------------------------------------+
```

![분류 테이블](/assets/images/sql-practice/26-categories.png)

*`category_id = 1`은 포유류, 2는 파충류, 3은 조류, 4는 환상생물입니다.*

## 3. habitats 테이블 확인하기

```sql
SELECT * FROM habitats;
```

| id | habitat_name | climate |
|---:|---|---|
| 1 | 숲 | 온화함 |
| 2 | 사막 | 건조함 |
| 3 | 하늘바다 | 신비로움 |
| 4 | 초원 | 온화함 |
| 5 | 바위산 | 건조함 |

---

## 4. JOIN 없이 조회하면 어떤 모습일까?

```sql
SELECT name, category_id, habitat_id, rarity FROM creatures;
```

데이터베이스 입장에서는 괜찮습니다. 하지만 사람이 보기에는 불편합니다.

> "몽실토끼는 category_id 1이고 habitat_id 1입니다."

보다는

> "몽실토끼는 포유류이고 숲에 삽니다."

가 훨씬 자연스럽습니다. 이때 사용하는 것이 `JOIN`입니다.

---

## 5. creatures와 categories 연결하기

```sql
SELECT
  c.name,
  ca.category_name
FROM creatures AS c
JOIN categories AS ca
ON c.category_id = ca.id;
```

핵심은 이 부분입니다.

```sql
ON c.category_id = ca.id
```

> creatures의 category_id와 categories의 id가 같은 행끼리 연결한다.

이제 숫자 대신 분류명이 보입니다.

김부장식으로 말하면 이렇습니다.

> **"생물 카드에 적힌 분류 번호를 보고, 분류표에서 실제 이름을 찾아 붙인 겁니다."**

---

## 6. creatures와 habitats 연결하기

```sql
SELECT
  c.name,
  h.habitat_name
FROM creatures AS c
JOIN habitats AS h
ON c.habitat_id = h.id;
```

```sql
ON c.habitat_id = h.id
```

> creatures의 habitat_id와 habitats의 id가 같은 행끼리 연결한다.

---

## 7. 세 테이블 한 번에 JOIN하기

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

![세 테이블 JOIN으로 만든 도감 표](/assets/images/sql-practice/26-join.png)

*이제 진짜 도감처럼 보이기 시작합니다.*

---

## 8. AS 별칭으로 결과를 보기 좋게 만들기

```sql
c.name AS 생물이름
```

뜻은 "`c.name` 컬럼을 결과 화면에서는 `생물이름`으로 보여준다"입니다.

| 원래 컬럼 | 결과 화면 |
|---|---|
| `name` | 생물이름 |
| `category_name` | 분류 |
| `habitat_name` | 서식지 |

블로그나 수업 자료에서는 `AS`를 사용하면 결과를 훨씬 읽기 좋게 만들 수 있습니다.

---

## 9. 이미지 정보 함께 조회하기

지난 글에서 이미지를 저장했다면 이미지 관련 정보도 함께 조회할 수 있습니다.

```sql
SELECT
  c.name           AS 생물이름,
  ca.category_name AS 분류,
  h.habitat_name   AS 서식지,
  c.rarity         AS 희귀도,
  c.image_name     AS 이미지파일,
  c.image_type     AS 이미지형식,
  LENGTH(c.image_data) AS 이미지크기
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats AS h    ON c.habitat_id = h.id;
```

```text
+--------------+----------+----------+--------+-------------------+------------+------------+
| 생물이름     | 분류     | 서식지   | 희귀도 | 이미지파일        | 이미지형식 | 이미지크기 |
+--------------+----------+----------+--------+-------------------+------------+------------+
| 몽실토끼     | 포유류   | 숲       | 보통   | mongsil_rabbit.png| image/png  |     157583 |
| 반짝도마뱀   | 파충류   | 사막     | 희귀   | spark_lizard.png  | image/png  |     155013 |
| 구름고래     | 환상생물 | 하늘바다 | 전설   | cloud_whale.png   | image/png  |     155407 |
| 풀잎여우     | 포유류   | 초원     | 보통   | leaf_fox.png      | image/png  |     162268 |
| 돌멩이거북   | 파충류   | 바위산   | 보통   | stone_turtle.png  | image/png  |     165965 |
| 밤하늘부엉이 | 조류     | 숲       | 희귀   | night_owl.png     | image/png  |     165071 |
+--------------+----------+----------+--------+-------------------+------------+------------+
```

> ⚠️ `image_data` 자체를 직접 출력하지 않고 `LENGTH(image_data)`로 크기만 확인했습니다. 이미지 데이터는 바이너리라서 화면에 직접 출력하면 알아보기 어렵습니다.

김부장식으로 말하면 이렇습니다.

> **"사진 파일을 글자로 읽으려 하지 말고, 파일 이름과 크기만 확인하면 됩니다."**

---

## 10. 이미지가 저장된 생물만 조회하기

```sql
SELECT
  c.name AS 생물이름,
  ca.category_name AS 분류,
  h.habitat_name AS 서식지,
  c.image_name AS 이미지파일,
  LENGTH(c.image_data) AS 이미지크기
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats AS h    ON c.habitat_id = h.id
WHERE c.image_data IS NOT NULL;
```

반대로 아직 그림이 없는 생물만 찾고 싶다면 `IS NULL`을 사용합니다.

```sql
SELECT
  c.name AS 생물이름,
  ca.category_name AS 분류,
  h.habitat_name AS 서식지
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats AS h    ON c.habitat_id = h.id
WHERE c.image_data IS NULL;
```

이 SQL은 도감에서 아직 그림이 등록되지 않은 생물을 찾을 때 유용합니다.

---

## 11. 희귀도별로 조회하기

```sql
SELECT
  c.name AS 생물이름,
  ca.category_name AS 분류,
  h.habitat_name AS 서식지,
  c.rarity AS 희귀도
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats AS h    ON c.habitat_id = h.id
WHERE c.rarity = '희귀';
```

![희귀 생물만 조회](/assets/images/sql-practice/26-filter.png)

*JOIN으로 테이블을 연결한 뒤, 그 결과에서 조건에 맞는 행만 골라냅니다.*

## 12. 분류별로 조회하기

```sql
SELECT c.name AS 생물이름, ca.category_name AS 분류, h.habitat_name AS 서식지, c.rarity AS 희귀도
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats AS h    ON c.habitat_id = h.id
WHERE ca.category_name = '포유류';
```

조건은 `categories` 테이블의 컬럼을 기준으로 걸었습니다. **JOIN을 하면 다른 테이블의 컬럼도 조건에 사용할 수 있습니다.**

## 13. 서식지별로 조회하기

```sql
SELECT c.name AS 생물이름, ca.category_name AS 분류, h.habitat_name AS 서식지, c.rarity AS 희귀도
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats AS h    ON c.habitat_id = h.id
WHERE h.habitat_name = '숲';
```

이 SQL은 이런 질문에 답할 수 있습니다.

- 숲에는 어떤 생물이 살까?
- 사막에는 어떤 생물이 살까?
- 하늘바다에는 어떤 생물이 살까?

도감 조회 기능에 아주 잘 어울리는 조건 검색입니다.

---

## 14. 공격력이 높은 생물 조회하기

```sql
SELECT
  c.name AS 생물이름,
  ca.category_name AS 분류,
  h.habitat_name AS 서식지,
  c.attack AS 공격력,
  c.defense AS 방어력
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats AS h    ON c.habitat_id = h.id
WHERE c.attack >= 50;
```

## 15. 방어력이 높은 순서로 정렬하기

```sql
SELECT
  c.name AS 생물이름,
  ca.category_name AS 분류,
  h.habitat_name AS 서식지,
  c.attack AS 공격력,
  c.defense AS 방어력
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats AS h    ON c.habitat_id = h.id
ORDER BY c.defense DESC;
```

`DESC`는 내림차순입니다. 작은 값부터 보려면 `ASC`를 사용합니다.

```sql
ORDER BY c.defense ASC;
```

---

## 16. 희귀도와 공격력 기준으로 정렬하기

희귀도를 문자 그대로 정렬하면 `보통, 전설, 희귀`처럼 원하는 순서가 나오지 않을 수 있습니다. 그래서 간단히 공격력 기준으로 정렬해 보겠습니다.

```sql
SELECT c.name AS 생물이름, ca.category_name AS 분류, h.habitat_name AS 서식지,
       c.rarity AS 희귀도, c.attack AS 공격력
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats AS h    ON c.habitat_id = h.id
ORDER BY c.attack DESC;
```

```text
구름고래 80 → 밤하늘부엉이 60 → 반짝도마뱀 55 → 풀잎여우 45 → 몽실토끼 35 → 돌멩이거북 30
```

도감 조회 기능에서는 이런 정렬이 자주 사용됩니다.

- 공격력 높은 순
- 방어력 높은 순
- 이름 가나다순
- 서식지별 정렬

> 💡 희귀도를 `보통 < 희귀 < 전설` 순으로 정렬하고 싶다면 `ORDER BY FIELD(c.rarity, '보통', '희귀', '전설')`을 쓰거나, 희귀도 테이블을 따로 두는 것이 깔끔합니다. 문자열 정렬은 사전순이라 `보통, 전설, 희귀`가 됩니다.

---

## 17. 이름으로 검색하기

```sql
SELECT
  c.name AS 생물이름,
  ca.category_name AS 분류,
  h.habitat_name AS 서식지,
  c.rarity AS 희귀도,
  c.attack AS 공격력,
  c.defense AS 방어력,
  c.image_name AS 이미지파일
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats AS h    ON c.habitat_id = h.id
WHERE c.name = '몽실토끼';
```

실제 도감에서 검색창을 만들 때의 기본 구조입니다.

> 사용자가 몽실토끼 검색 → `WHERE c.name = '몽실토끼'` → 해당 생물 정보 출력

## 18. 이름 일부로 검색하기

```sql
SELECT c.name AS 생물이름, ca.category_name AS 분류, h.habitat_name AS 서식지, c.rarity AS 희귀도
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats AS h    ON c.habitat_id = h.id
WHERE c.name LIKE '%토끼%';
```

![이름 일부로 검색](/assets/images/sql-practice/26-search.png)

*`%`는 여러 글자가 올 수 있다는 뜻입니다.*

---

## 19. 도감 조회용 기본 SQL 만들기

오늘 실습의 핵심 SQL을 하나로 정리합니다. 앞으로 도감 조회의 기본이 됩니다.

```sql
SELECT
  c.id             AS 번호,
  c.name           AS 생물이름,
  ca.category_name AS 분류,
  h.habitat_name   AS 서식지,
  h.climate        AS 기후,
  c.rarity         AS 희귀도,
  c.attack         AS 공격력,
  c.defense        AS 방어력,
  c.image_name     AS 이미지파일,
  c.image_type     AS 이미지형식,
  LENGTH(c.image_data) AS 이미지크기,
  c.description    AS 설명
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats AS h    ON c.habitat_id = h.id
ORDER BY c.id;
```

번호, 생물이름, 분류, 서식지, 기후, 희귀도, 공격력, 방어력, 이미지파일, 이미지형식, 이미지크기, 설명이 한 줄에 나옵니다. 도감 카드처럼 활용할 수 있습니다.

김부장식으로 말하면 이렇습니다.

> **"여러 서랍에 흩어져 있던 생물 정보를 도감 카드 한 장으로 합친 겁니다."**

---

## 20. 보너스: 특징까지 한 줄로 모으기

생물 하나에 특징이 여러 개 붙어 있으니, `GROUP_CONCAT`으로 한 줄에 모을 수 있습니다.

```sql
SELECT
  c.name AS 생물이름,
  GROUP_CONCAT(t.trait_name ORDER BY t.id SEPARATOR ', ') AS 특징
FROM creatures AS c
JOIN creature_traits AS ct ON c.id = ct.creature_id
JOIN traits AS t           ON ct.trait_id = t.id
GROUP BY c.id, c.name
ORDER BY c.id;
```

```text
+--------------+------------------+
| 생물이름     | 특징             |
+--------------+------------------+
| 몽실토끼     | 순함, 빠름       |
| 반짝도마뱀   | 야행성, 희귀함   |
| 구름고래     | 온순함, 희귀함   |
| 풀잎여우     | 민첩함, 위장     |
| 돌멩이거북   | 단단함           |
| 밤하늘부엉이 | 야행성, 온순함   |
+--------------+------------------+
```

> ⚠️ `GROUP_CONCAT`의 결과는 기본 최대 길이(`group_concat_max_len`, 1024바이트)를 넘으면 **조용히 잘립니다.** 특징이 많다면 `SET SESSION group_concat_max_len = 100000;`처럼 늘려야 합니다.

---

## 21. LEFT JOIN도 살짝 이해하기

지금까지는 `JOIN`(INNER JOIN)을 사용했습니다. 연결되는 데이터가 있어야 결과에 나옵니다. 생물은 있는데 분류나 서식지 연결이 비어 있는 상황까지 보고 싶다면 `LEFT JOIN`을 사용합니다.

```sql
SELECT
  c.name AS 생물이름,
  ca.category_name AS 분류,
  h.habitat_name AS 서식지
FROM creatures AS c
LEFT JOIN categories AS ca ON c.category_id = ca.id
LEFT JOIN habitats AS h    ON c.habitat_id = h.id;
```

현재 `category_id`, `habitat_id`는 `NOT NULL`이고 외래키가 걸려 있어서 분류와 서식지가 반드시 있습니다. 그래도 개념 이해를 위해 기억해 두세요.

| JOIN | 결과 |
|---|---|
| `JOIN`(INNER) | 연결되는 데이터가 있는 행 중심 |
| `LEFT JOIN` | 왼쪽 테이블의 데이터를 최대한 살림 |

---

## 22. 자주 발생하는 실수

| 실수 | 잘못된 예 | 올바른 예 |
|---|---|---|
| `ON` 조건 누락 | `JOIN categories AS ca;` | `... ON c.category_id = ca.id` |
| 별칭 없이 컬럼 사용 | `SELECT id, name ...` | `c.id`, `c.name` |
| 외래키 방향 혼동 | `ON c.id = ca.category_id` | `ON c.category_id = ca.id` |
| 이미지 직접 출력 | `SELECT image_data` | `LENGTH(image_data)` |
| 긴 한 줄 명령 | `!sudo mysql -e "...한 줄..."` | 여러 줄 SQL로 읽기 좋게 |

```sql
-- 잘못된 예: ON 조건이 없음
SELECT * FROM creatures AS c
JOIN categories AS ca;

-- 올바른 예
SELECT * FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id;
```

> 💡 여러 테이블에 `id`, `description` 같은 컬럼이 겹칩니다. `c.id`, `ca.category_name`, `h.habitat_name`처럼 **어느 테이블의 컬럼인지 항상 표시**하는 습관이 중요합니다.

---

## 23. 김부장의 정리

- `creatures`에는 생물 기본 정보가 저장된다.
- `categories`에는 생물 분류, `habitats`에는 서식지가 저장된다.
- `creatures.category_id`는 `categories.id`를, `creatures.habitat_id`는 `habitats.id`를 참조한다.
- `JOIN`을 사용하면 숫자 ID 대신 사람이 읽기 좋은 이름으로 조회할 수 있다.
- `AS`를 사용하면 결과 컬럼명을 보기 좋게 바꿀 수 있다.
- `WHERE`로 희귀도·분류·서식지별 검색을 할 수 있다.
- `ORDER BY`로 공격력·방어력 기준 정렬을 할 수 있다.
- 이미지 데이터는 직접 출력하지 않고 `LENGTH(image_data)`로 크기를 확인하는 것이 좋다.

김부장식으로 다시 정리하면 이렇습니다.

> **creatures는 생물 카드, categories는 분류표, habitats는 서식지표입니다. JOIN은 이 세 장의 자료를 한 장의 도감 카드로 합쳐주는 역할을 합니다.**

---

## 마무리: 26편을 끝내며

처음에는 `category_id`, `habitat_id`처럼 숫자만 보여서 도감처럼 보이지 않았습니다. 하지만 `JOIN`을 사용하니 생물 이름·분류·서식지·희귀도·공격력·방어력·이미지 정보까지 한 번에 조회할 수 있었습니다.

김부장도 오늘은 도감 조회 결과를 보며 말합니다.

> "이제 숫자표가 아니라 진짜 도감처럼 보인다. 데이터는 나눠서 저장하고, 볼 때는 JOIN으로 합치면 되는구나."

### 시리즈 전체 목록

| 편 | 주제 |
|---|---|
| [#01](/database/sql-practice-01-colab-mysql-setup/) | 코랩 MySQL 실습 환경 |
| [#02](/database/sql-practice-02-database-table/) | 데이터베이스와 테이블 |
| [#03](/database/sql-practice-03-insert-into/) | 데이터 입력 INSERT |
| [#04](/database/sql-practice-04-select-basics/) | 데이터 조회 SELECT |
| [#05](/database/sql-practice-05-where-conditions/) | 조건 검색 |
| [#06](/database/sql-practice-06-update-set/) | 데이터 수정 UPDATE |
| [#07](/database/sql-practice-07-delete-truncate/) | 데이터 삭제 DELETE·TRUNCATE |
| [#08](/database/sql-practice-08-order-by-limit/) | 정렬과 개수 제한 |
| [#09](/database/sql-practice-09-aggregate-functions/) | 집계 함수 |
| [#10](/database/sql-practice-10-group-by/) | GROUP BY |
| [#11](/database/sql-practice-11-having/) | HAVING |
| [#12](/database/sql-practice-12-primary-key-auto-increment/) | 기본키와 AUTO_INCREMENT |
| [#13](/database/sql-practice-13-constraints/) | 제약조건 |
| [#14](/database/sql-practice-14-alter-table/) | ALTER TABLE |
| [#15](/database/sql-practice-15-foreign-key/) | FOREIGN KEY |
| [#16](/database/sql-practice-16-join-basics/) | JOIN 기초 |
| [#17](/database/sql-practice-17-three-table-join/) | 3개 테이블 JOIN |
| [#18](/database/sql-practice-18-subquery-basics/) | 서브쿼리 기초 |
| [#19](/database/sql-practice-19-subquery-vs-join/) | 서브쿼리와 JOIN 비교 |
| [#20](/database/sql-practice-20-view/) | VIEW |
| [#21](/database/sql-practice-21-index/) | INDEX |
| [#22](/database/sql-practice-22-transaction/) | 트랜잭션 |
| [#23](/database/sql-practice-23-backup-restore/) | 백업과 복원 |
| [#24](/database/sql-practice-24-creature-dex-design/) | 생물 도감 DB 설계 |
| [#25](/database/sql-practice-25-creature-dex-image-blob/) | 이미지 저장 LONGBLOB |
| **#26** | **도감 조회 기능 (이 글)** |

이제 단순한 SQL 문법 연습을 넘어, 작은 데이터베이스 프로젝트 하나를 완성한 셈입니다.

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 25편 이미지 저장](/database/sql-practice-25-creature-dex-image-blob/) · **26편 · 도감 조회 기능** · [시리즈 전체 보기](/categories/#database) · **완결**
