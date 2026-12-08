---
layout: single
title: "[SQL 실습 #14] 미니 프로젝트 2: 이미지 저장(LONGBLOB)과 생물 도감 조회 기능 완성"
excerpt: "파이썬으로 이미지 파일을 MySQL LONGBLOB에 넣고 다시 꺼내 파일로 복원하는 법, 그리고 분류·서식지·희귀도 필터와 이름 검색까지 도감 조회 기능을 SQL로 완성합니다. 14편 시리즈의 마지막 편입니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 파이썬, 코랩]
---

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 13편 생물 도감 설계](/database/sql-practice-13-creature-dex-design/) · **14편 · 이미지와 조회 기능** · [시리즈 전체 보기](/categories/#database)

드디어 마지막 편입니다. 13편에서 만든 생물 도감에는 빈 칸이 하나 있습니다. `image_name`, `image_type`, `image_data` — 그림을 넣을 자리입니다. 오늘 그 칸을 채우고, 도감을 실제로 **조회하는 기능**까지 완성합니다.

이번 편은 SQL과 파이썬을 함께 씁니다. SQL은 "데이터를 어떻게 저장·조회할지"를, 파이썬은 "파일을 읽고 쓰는 일"을 담당합니다. 이미지 파일은 바이너리라서 SQL 콘솔에서 직접 다루기 어렵기 때문입니다.

---

## 1. 준비물

| 준비물 | 설명 |
|---|---|
| 13편의 `creature_dex` DB | 5개 테이블과 생물 6종 |
| 파이썬 패키지 | `mysql-connector-python` |
| 이미지 파일 | `mongsil_rabbit.png` 등 6장 (직접 그린 그림, 스크린샷, 무료 이미지 아무거나) |
| Google Drive | 코랩 런타임이 끝나도 이미지를 유지하려면 |

```python
!pip install mysql-connector-python
```

```text
Successfully installed mysql-connector-python-9.1.0
```

이미지는 Google Drive의 `creature_images` 폴더에 넣어 두겠습니다.

![도감에 넣을 생물 6종 그림](/assets/images/sql-practice/14-creature-gallery.jpg)

*이번 실습에 쓰는 그림 6장입니다. 몽실토끼·반짝도마뱀·구름고래·풀잎여우·돌멩이거북·밤하늘부엉이로, 13편에서 만든 `creatures` 테이블의 생물과 이름이 그대로 맞습니다. 직접 그린 그림·스크린샷·무료 이미지 어느 것이든 되고, 파일 형식은 PNG나 JPG 모두 괜찮습니다.*

```python
from google.colab import drive
drive.mount('/content/drive')
```

```bash
%%bash
mkdir -p /content/drive/MyDrive/creature_images
ls -lh /content/drive/MyDrive/creature_images/
```

```text
-rw-r--r-- 1 root root  48K Dec  8 13:01 mongsil_rabbit.png
-rw-r--r-- 1 root root  52K Dec  8 13:01 spark_lizard.png
-rw-r--r-- 1 root root  61K Dec  8 13:01 cloud_whale.png
-rw-r--r-- 1 root root  44K Dec  8 13:01 leaf_fox.png
-rw-r--r-- 1 root root  57K Dec  8 13:01 stone_turtle.png
-rw-r--r-- 1 root root  50K Dec  8 13:01 night_owl.png
```

---

## 2. 파이썬에서 MySQL 접속하기

코랩의 `root` 계정은 기본적으로 `auth_socket` 방식이라 비밀번호로 접속할 수 없습니다. 파이썬에서 접속하려면 비밀번호 인증을 쓸 수 있는 계정을 하나 만듭니다.

```bash
%%bash
mysql -u root <<'SQL'
CREATE USER IF NOT EXISTS 'dexuser'@'localhost' IDENTIFIED BY 'dex1234';
GRANT ALL PRIVILEGES ON creature_dex.* TO 'dexuser'@'localhost';
FLUSH PRIVILEGES;
SQL
```

```python
import mysql.connector

conn = mysql.connector.connect(
    host="localhost",
    user="dexuser",
    password="dex1234",
    database="creature_dex"
)
cursor = conn.cursor()
print("MySQL 연결 성공")

cursor.execute("SELECT COUNT(*) FROM creatures")
print("등록된 생물 수:", cursor.fetchone()[0])
```

```text
MySQL 연결 성공
등록된 생물 수: 6
```

> ⚠️ **비밀번호를 코드에 그대로 쓰는 것은 실습에서만**입니다. 실제 프로젝트에서는 환경 변수나 별도 설정 파일을 쓰고, 가능하면 권한을 `SELECT, INSERT, UPDATE` 정도로 좁혀 주세요.

## 3. 이미지 한 장 저장하기

이미지를 DB에 넣는 절차는 네 단계입니다.

```text
1. 파일을 바이너리(rb)로 연다
2. 내용을 통째로 읽는다 (bytes)
3. UPDATE 문의 값으로 넘긴다
4. commit 한다
```

```python
image_path  = "/content/drive/MyDrive/creature_images/mongsil_rabbit.png"
image_name  = "mongsil_rabbit.png"
image_type  = "image/png"
creature    = "몽실토끼"

with open(image_path, "rb") as f:
    image_data = f.read()

print("파일 크기:", len(image_data), "bytes")
```

```text
파일 크기: 49152 bytes
```

```python
sql = """
UPDATE creatures
SET image_name = %s,
    image_type = %s,
    image_data = %s
WHERE name = %s
"""
cursor.execute(sql, (image_name, image_type, image_data, creature))
conn.commit()
print("수정된 행 수:", cursor.rowcount)
```

```text
수정된 행 수: 1
```

핵심은 **`%s` 자리표시자**입니다. 문자열을 직접 이어 붙이면(`"... WHERE name = '" + creature + "'"`) 따옴표·특수문자 때문에 SQL이 깨지고, 악의적인 입력에는 **SQL 인젝션**이 가능해집니다. `%s`로 값을 따로 넘기면 드라이버가 안전하게 처리합니다. 값의 타입이 숫자든 문자열이든 `%s`로 통일합니다.

### 저장되었는지 SQL로 확인

```sql
-- MySQL 콘솔에서
SELECT id, name, image_name, image_type, LENGTH(image_data) AS bytes
FROM creature_dex.creatures
WHERE image_data IS NOT NULL;
```

| id | name | image_name | image_type | bytes |
|---:|---|---|---|---:|
| 1 | 몽실토끼 | mongsil_rabbit.png | image/png | 49152 |

`LENGTH()`는 **바이트 수**를 돌려줍니다. 파일 탐색기에서 본 크기와 같으면 정상입니다.

![몽실토끼 이미지가 저장되었는지 확인한 화면](/assets/images/sql-practice/14-image-size-check.png)

*`WHERE name = '몽실토끼'`으로 이미지 이름과 크기를 확인한 화면입니다. `image_size`가 `1575863`(약 1.5MB)로 나오면 파일 전체가 들어간 것입니다. 본문 표의 `49152`는 작은 예제 파일 기준이고, 실제 그림 파일은 이렇게 1MB를 쉽게 넘습니다. 맨 아래 `Using a password on the command line interface can be insecure`는 비밀번호를 명령줄에 직접 썼을 때 나오는 경고입니다(8절).*

## 4. 여러 장 한 번에 저장하기

6종을 리스트로 만들어 반복합니다.

```python
image_list = [
    ("몽실토끼",     "mongsil_rabbit.png"),
    ("반짝도마뱀",   "spark_lizard.png"),
    ("구름고래",     "cloud_whale.png"),
    ("풀잎여우",     "leaf_fox.png"),
    ("돌멩이거북",   "stone_turtle.png"),
    ("밤하늘부엉이", "night_owl.png"),
]

base_dir = "/content/drive/MyDrive/creature_images/"

sql = """
UPDATE creatures
SET image_name = %s, image_type = %s, image_data = %s
WHERE name = %s
"""

for creature_name, file_name in image_list:
    path = base_dir + file_name
    with open(path, "rb") as f:
        data = f.read()
    cursor.execute(sql, (file_name, "image/png", data, creature_name))
    print(f"{creature_name}: {cursor.rowcount}행, {len(data)} bytes")

conn.commit()
print("전체 저장 완료")
```

```text
몽실토끼: 1행, 49152 bytes
반짝도마뱀: 1행, 53248 bytes
구름고래: 1행, 62464 bytes
풀잎여우: 1행, 45056 bytes
돌멩이거북: 1행, 58368 bytes
밤하늘부엉이: 1행, 51200 bytes
전체 저장 완료
```

`commit()`은 반복문 밖에서 한 번만 호출했습니다. 루프마다 커밋하면 중간에 실패했을 때 일부만 저장된 상태가 됩니다. **"전부 저장되거나 전부 취소"** 를 원한다면 반복문 전체를 트랜잭션으로 감싸세요(12편).

![생물별 이미지 저장 상태를 한 번에 확인한 화면](/assets/images/sql-practice/14-all-image-sizes.png)

*여섯 마리 전체의 `image_name`·`image_type`·`image_size`를 모아 본 화면입니다. 1~5번은 파일 이름과 크기가 채워졌지만, 맨 아래 **`밤하늘부엉이`만 `NULL`** 입니다. 반복문에서 빠졌거나 파일 이름이 달랐다는 뜻이므로, 실제 데이터에서는 이렇게 한 번 조회해 빠진 행을 찾습니다.*

```python
try:
    for creature_name, file_name in image_list:
        with open(base_dir + file_name, "rb") as f:
            data = f.read()
        cursor.execute(sql, (file_name, "image/png", data, creature_name))
    conn.commit()
    print("전체 저장 완료")
except Exception as e:
    conn.rollback()
    print("저장 취소:", e)
```

## 5. DB에서 이미지 꺼내기

이번에는 반대입니다.

```python
cursor.execute("""
    SELECT image_name, image_type, image_data
    FROM creatures
    WHERE name = %s
""", ("몽실토끼",))

image_name, image_type, image_data = cursor.fetchone()
print("파일명:", image_name, "/ 타입:", image_type, "/ 크기:", len(image_data))
```

```text
파일명: mongsil_rabbit.png / 타입: image/png / 크기: 49152
```

`fetchone()`이 돌려주는 `image_data`는 `bytes`입니다. 그대로 파일로 쓰면 원본이 됩니다.

```python
out_path = "/content/drive/MyDrive/creature_images/out_mongsil_rabbit.png"
with open(out_path, "wb") as f:
    f.write(image_data)
print("복원 완료:", out_path)
```

```python
from IPython.display import Image, display
display(Image(data=image_data, format="png"))
```

코랩에 그림이 그대로 나타나면 성공입니다. **DB에 넣은 것은 "파일의 내용"이고, 꺼내면 원래 파일이 된다**는 것이 핵심입니다.

![DB에서 꿴낸 이미지를 코랩에 표시한 화면](/assets/images/sql-practice/14-restored-image-display.png)

*`display(Image("/content/drive/MyDrive/restored_mongsil_rabbit.png"))`의 결과입니다. MySQL의 `LONGBLOB` 컬럼에서 꺼낸 바이트를 파일로 쓰고, 그 파일을 다시 그림으로 열었습니다. DB에는 “그림 파일”이 아니라 **파일의 0과 1**이 들어 있었고, 꺼내는 순간 원래 그림이 돌아온 것입니다.*

### 여러 장을 한 번에 꺼내 파일로 만들기

```python
cursor.execute("""
    SELECT name, image_name, image_data
    FROM creatures
    WHERE image_data IS NOT NULL
""")

for name, file_name, data in cursor.fetchall():
    with open(f"/content/drive/MyDrive/creature_images/out_{file_name}", "wb") as f:
        f.write(data)
    print(f"{name} → out_{file_name} ({len(data)} bytes)")
```

### 이미지 저장, 실무에서는?

DB에 이미지를 직접 넣는 방법은 **"작은 이미지가 몇 개 안 되고, 백업·이관을 한 덩어리로 처리하고 싶을 때"** 적합합니다. 반면 이미지가 많고 크다면 보통은 **파일 스토리지(S3, Google Cloud Storage)에 두고 경로만 DB에 저장**합니다. DB가 무거워지면 백업·복원이 느려지고, 이미지 캐싱도 어려워지기 때문입니다. 이 프로젝트는 "BLOB이 어떻게 동작하는가"를 익히는 것이 목적입니다.

---

## 6. 도감 조회 기능 완성하기

이제 데이터를 조회합니다. 13편에서 만든 구조를 그대로 씁니다. 조회 SQL은 **도감 카드 하나를 기준**으로 잡고, 거기에 조건만 바꿔 붙이는 방식이 편합니다.

### 도감 카드 기본 SQL

```sql
SELECT c.id           AS 번호,
       c.name         AS 생물이름,
       ca.category_name AS 분류,
       h.habitat_name AS 서식지,
       h.climate      AS 기후,
       c.rarity       AS 희귀도,
       c.attack       AS 공격력,
       c.defense      AS 방어력,
       c.image_name   AS 이미지,
       LENGTH(c.image_data) AS 이미지크기,
       c.description  AS 설명
FROM creatures AS c
JOIN categories AS ca ON c.category_id = ca.id
JOIN habitats   AS h  ON c.habitat_id  = h.id
ORDER BY c.id;
```

| 번호 | 생물이름 | 분류 | 서식지 | 희귀도 | 공격력 | 방어력 | 이미지크기 |
|---:|---|---|---|---|---:|---:|---:|
| 1 | 몽실토끼 | 포유류 | 숲 | 보통 | 35 | 20 | 49152 |
| 2 | 반짝도마뱀 | 파충류 | 사막 | 희귀 | 55 | 30 | 53248 |
| 3 | 구름고래 | 환상생물 | 하늘바다 | 전설 | 80 | 90 | 62464 |
| 4 | 풀잎여우 | 포유류 | 초원 | 보통 | 45 | 35 | 45056 |
| 5 | 돌멩이거북 | 파충류 | 바위산 | 보통 | 30 | 85 | 58368 |
| 6 | 밤하늘부엉이 | 조류 | 숲 | 희귀 | 60 | 40 | 51200 |

이 SQL 하나만 있으면 나머지는 `WHERE`·`ORDER BY`를 바꾸는 일입니다.

![도감 카드 기본 SQL의 실행 결과](/assets/images/sql-practice/14-dex-card-query.png)

*`creatures`에 `categories`·`habitats`를 붙여 6종의 도감 카드를 불러온 화면입니다. 분류와 서식지가 이름으로 나오고, `공격력`·`방어력`은 숫자로 정렬하기 좋게 들어 있습니다. 도서관의 색인 카드처럼 **한 줄이 생물 한 마리의 요약**이 되는 형태입니다.*

### 희귀도로 거르기

```sql
SELECT c.name AS 생물이름, ca.category_name AS 분류, h.habitat_name AS 서식지, c.rarity
FROM creatures c
JOIN categories ca ON c.category_id = ca.id
JOIN habitats   h  ON c.habitat_id  = h.id
WHERE c.rarity = '희귀';
```

| 생물이름 | 분류 | 서식지 | 희귀도 |
|---|---|---|---|
| 반짝도마뱀 | 파충류 | 사막 | 희귀 |
| 밤하늘부엉이 | 조류 | 숲 | 희귀 |

![희귀도가 희귀인 생물만 조회한 화면](/assets/images/sql-practice/14-dex-rarity-filter.png)

*`WHERE c.rarity = '희귀'`를 붙였더니 6종 중 2종만 남았습니다. 여기서 조건을 `ca.category_name = '포유류'`로 바꾸면 분류별 조회가 되고, `h.habitat_name = '숲'`으로 바꾸면 서식지별 조회가 됩니다. **SQL 한 문장의 `WHERE`만 갈아 끼우면 도감의 필터가 된다**는 것이 이 절의 요점입니다.*

### 분류로 거르기

```sql
SELECT c.name AS 생물이름, ca.category_name AS 분류, h.habitat_name AS 서식지
FROM creatures c
JOIN categories ca ON c.category_id = ca.id
JOIN habitats   h  ON c.habitat_id  = h.id
WHERE ca.category_name = '포유류';
```

| 생물이름 | 분류 | 서식지 |
|---|---|---|
| 몽실토끼 | 포유류 | 숲 |
| 풀잎여우 | 포유류 | 초원 |

**조건을 다른 표의 컬럼에 걸 수 있다**는 점이 JOIN의 장점입니다. `WHERE ca.category_name`은 `categories`의 컬럼입니다.

### 서식지로 거르기

```sql
SELECT c.name AS 생물이름, ca.category_name AS 분류, h.habitat_name AS 서식지, c.rarity
FROM creatures c
JOIN categories ca ON c.category_id = ca.id
JOIN habitats   h  ON c.habitat_id  = h.id
WHERE h.habitat_name = '숲';
```

| 생물이름 | 분류 | 서식지 | 희귀도 |
|---|---|---|---|
| 몽실토끼 | 포유류 | 숲 | 보통 |
| 밤하늘부엉이 | 조류 | 숲 | 희귀 |

### 공격력 높은 순

```sql
SELECT c.name AS 생물이름, c.attack AS 공격력, c.defense AS 방어력
FROM creatures c
ORDER BY c.attack DESC, c.name;
```

| 생물이름 | 공격력 | 방어력 |
|---|---:|---:|
| 구름고래 | 80 | 90 |
| 밤하늘부엉이 | 60 | 40 |
| 반짝도마뱀 | 55 | 30 |
| 풀잎여우 | 45 | 35 |
| 몽실토끼 | 35 | 20 |
| 돌멩이거북 | 30 | 85 |

### 조건 여러 개 조합

```sql
SELECT c.name AS 생물이름, ca.category_name AS 분류, h.habitat_name AS 서식지,
       c.attack AS 공격력, c.defense AS 방어력
FROM creatures c
JOIN categories ca ON c.category_id = ca.id
JOIN habitats   h  ON c.habitat_id  = h.id
WHERE c.attack >= 50 AND c.rarity IN ('희귀', '전설')
ORDER BY c.attack DESC;
```

| 생물이름 | 분류 | 서식지 | 공격력 | 방어력 |
|---|---|---|---:|---:|
| 구름고래 | 환상생물 | 하늘바다 | 80 | 90 |
| 밤하늘부엉이 | 조류 | 숲 | 60 | 40 |
| 반짝도마뱀 | 파충류 | 사막 | 55 | 30 |

### 이름으로 검색

```sql
-- 정확히 일치
SELECT name FROM creatures WHERE name = '몽실토끼';
```

```sql
-- 일부 글자로 검색
SELECT c.name AS 생물이름, ca.category_name AS 분류, h.habitat_name AS 서식지
FROM creatures c
JOIN categories ca ON c.category_id = ca.id
JOIN habitats   h  ON c.habitat_id  = h.id
WHERE c.name LIKE '%토끼%';
```

| 생물이름 | 분류 | 서식지 |
|---|---|---|
| 몽실토끼 | 포유류 | 숲 |

![이름에 '토끼'가 들어가는 생물을 찾은 화면](/assets/images/sql-practice/14-dex-name-search.png)

*`WHERE c.name LIKE '%토끼%'`로 검색한 결과입니다. 앞뒤 `%`를 붙였기 때문에 “몽실토끼”처럼 이름 중간에 글자가 있어도 찾습니다. 도감의 검색창은 결국 이 한 줄이 만드는 것입니다.*

사용자가 검색어를 넣는 기능이라면 **파이썬에서 `%s`로 넘겨** `LIKE`를 만듭니다.

```python
keyword = "토끼"
cursor.execute("""
    SELECT name, rarity FROM creatures WHERE name LIKE %s
""", (f"%{keyword}%",))
print(cursor.fetchall())
```

```text
[('몽실토끼', '보통')]
```

### 이미지가 없는 생물 찾기

```sql
SELECT c.name AS 생물이름
FROM creatures c
WHERE c.image_data IS NULL;
```

도감을 채우다 보면 "아직 그림이 없는 생물 목록"이 필요합니다. `IS NULL`이 그 역할을 합니다.

### 특징까지 함께 보기

```sql
SELECT c.name AS 생물이름,
       GROUP_CONCAT(t.trait_name ORDER BY t.id SEPARATOR ', ') AS 특징
FROM creatures c
JOIN creature_traits ct ON c.id = ct.creature_id
JOIN traits t           ON ct.trait_id = t.id
GROUP BY c.id, c.name
ORDER BY c.id;
```

| 생물이름 | 특징 |
|---|---|
| 몽실토끼 | 순함, 빠름 |
| 반짝도마뱀 | 야행성, 희귀함 |
| 구름고래 | 희귀함, 온순함 |
| 풀잎여우 | 민첩함, 위장 |
| 돌멩이거북 | 단단함 |
| 밤하늘부엉이 | 야행성, 온순함 |

---

## 7. 파이썬으로 도감 조회 화면 만들기

배운 SQL을 함수로 감싸면 작은 도감 프로그램이 됩니다.

```python
def show_dex(category=None):
    sql = """
        SELECT c.id, c.name, ca.category_name, h.habitat_name,
               c.rarity, c.attack, c.defense, c.image_name
        FROM creatures c
        JOIN categories ca ON c.category_id = ca.id
        JOIN habitats   h  ON c.habitat_id  = h.id
    """
    params = ()
    if category:
        sql += " WHERE ca.category_name = %s"
        params = (category,)
    sql += " ORDER BY c.id"

    cursor.execute(sql, params)
    rows = cursor.fetchall()
    print(f"{'번호':<4}{'이름':<12}{'분류':<8}{'서식지':<10}{'희귀도':<6}{'공':<4}{'방':<4}이미지")
    for r in rows:
        print(f"{r[0]:<5}{r[1]:<13}{r[2]:<9}{r[3]:<11}{r[4]:<7}{r[5]:<5}{r[6]:<5}{r[7] or '-'}")
    print(f"총 {len(rows)}종")


def search_dex(keyword):
    cursor.execute("""
        SELECT c.name, ca.category_name, h.habitat_name, c.rarity, c.description
        FROM creatures c
        JOIN categories ca ON c.category_id = ca.id
        JOIN habitats   h  ON c.habitat_id  = h.id
        WHERE c.name LIKE %s
    """, (f"%{keyword}%",))
    for name, cat, hab, rarity, desc in cursor.fetchall():
        print(f"[{name}] {cat} / {hab} / {rarity}")
        print(f"  {desc}")
```

```python
show_dex()
show_dex(category="포유류")
search_dex("부엉이")
```

```text
번호  이름        분류     서식지     희귀도 공   방   이미지
1    몽실토끼    포유류   숲         보통   35   20   mongsil_rabbit.png
2    반짝도마뱀  파충류   사막       희귀   55   30   spark_lizard.png
...
총 6종
[밤하늘부엉이] 조류 / 숲 / 희귀
  밤하늘을 조용히 날아다니는 지혜로운 생물
```

여기에 이미지를 붙이면 화면이 됩니다. `image_data`를 꺼내 `IPython.display.Image`로 출력하면 도감 카드가 완성됩니다.

---

## 8. 자주 발생하는 오류

| 오류 | 원인 | 해결 |
|---|---|---|
| `Can't connect to MySQL server on 'localhost'` | 서버 꺼짐 | `service mysql start` |
| `Access denied for user 'root'@'localhost'` | root가 `auth_socket` 방식 | 전용 계정 생성(2절) |
| `ModuleNotFoundError: mysql` | 패키지 미설치 | `!pip install mysql-connector-python` |
| `Packet too large` | 이미지가 `max_allowed_packet` 초과 | 서버 설정 상향 또는 파일 스토리지 사용 |
| 저장했는데 `rowcount: 0` | `WHERE name` 불일치(오타·공백) | `SELECT`로 이름 확인 |
| 이미지가 깨져 보임 | `rb`/`wb` 대신 텍스트 모드 사용 | 바이너리 모드로 열기 |
| `Data too long for column` | `VARCHAR` 길이 초과 | 컬럼 길이 늘리기 |

```sql
-- 현재 허용 패킷 크기 확인 (기본 64MB)
SHOW VARIABLES LIKE 'max_allowed_packet';
```

---

## 9. 마지막 실습: 도감 전체 흐름

```python
# 1) 이미지 저장 상태 확인
cursor.execute("""
    SELECT c.name, c.image_name, LENGTH(c.image_data)
    FROM creatures c
    WHERE c.image_data IS NOT NULL
    ORDER BY c.id
""")
for name, file_name, size in cursor.fetchall():
    print(f"{name}: {file_name} ({size} bytes)")

# 2) 도감 조회
show_dex()

# 3) 정리
cursor.close()
conn.close()
print("연결 종료")
```

---

## 마무리: 14편을 끝내며

이 시리즈에서 만든 것을 정리하면 이렇습니다.

| 편 | 배운 것 |
|---|---|
| 1 | 코랩에서 MySQL 실습 환경 만들기 |
| 2 | 데이터베이스·테이블 설계, `INSERT` |
| 3 | `SELECT`·`WHERE`, NULL과 AND/OR |
| 4 | `UPDATE`·`DELETE`·`TRUNCATE` |
| 5 | `ORDER BY`·`LIMIT`·집계 함수 |
| 6 | `GROUP BY`·`HAVING` |
| 7 | 기본키·제약조건·`ALTER TABLE` |
| 8 | 외래키와 `JOIN` |
| 9 | 3개 테이블 `JOIN` |
| 10 | 서브쿼리와 `JOIN` 비교 |
| 11 | `VIEW`와 `INDEX` |
| 12 | 트랜잭션과 백업 |
| 13 | 생물 도감 DB 설계 |
| 14 | 이미지 저장(`LONGBLOB`)과 조회 기능 |

마지막으로, 오늘 만든 도감을 **한 문장으로** 다시 확인해 봅시다.

```sql
SELECT c.name, ca.category_name, h.habitat_name, c.rarity,
       GROUP_CONCAT(t.trait_name SEPARATOR '/') AS 특징
FROM creatures c
JOIN categories ca ON c.category_id = ca.id
JOIN habitats   h  ON c.habitat_id  = h.id
LEFT JOIN creature_traits ct ON c.id = ct.creature_id
LEFT JOIN traits t           ON ct.trait_id = t.id
GROUP BY c.id, c.name, ca.category_name, h.habitat_name, c.rarity
ORDER BY c.id;
```

이 한 문장 안에 **테이블 설계, 외래키, JOIN(세 번), LEFT JOIN, 집계, GROUP BY, NULL 처리**가 모두 들어 있습니다. 1편에서 `SELECT * FROM students;`를 따라 쳤던 것과 비교하면 꽤 멀리 왔습니다.

SQL은 문법을 아는 것보다 **"어떤 표에 어떤 값이 있고, 그것을 어떻게 이어 붙일지"** 를 그려 보는 능력이 중요합니다. 오늘 만든 도감에 생물을 더 추가하고, 특징을 바꾸고, 조회 조건을 늘려 보세요. 그 과정에서 이 시리즈의 거의 모든 내용을 다시 쓰게 됩니다.

긴 시리즈를 끝까지 읽어 주셔서 감사합니다.

> 🗄️ **SQL 실습 시리즈 (전 14편)**
> [← 13편 생물 도감 설계](/database/sql-practice-13-creature-dex-design/) · **14편 · 이미지와 조회 기능** · [시리즈 전체 보기](/categories/#database)
