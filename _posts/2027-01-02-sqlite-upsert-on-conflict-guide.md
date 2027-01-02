---
layout: single
title: "SQLite UPSERT와 ON CONFLICT"
date: 2027-01-02 09:29:17 +0900
excerpt: "SQLite UPSERT 실행 예제: ON CONFLICT DO UPDATE·DO NOTHING, excluded·RETURNING을 직접 돌려 정리했습니다."
classes: wide
toc: true
categories: [Database]
tags: [데이터베이스, SQL, 트러블슈팅]
---

> **한눈에 보기**
> - **있으면 갱신, 없으면 삽입**: `INSERT INTO products(sku, name, price, stock) VALUES ('A-100', '기계식 키보드', 79000, 15) ON CONFLICT(sku) DO UPDATE SET price = excluded.price, stock = excluded.stock;`
> - **충돌하면 건너뛰기**: `ON CONFLICT(sku) DO NOTHING` — 유니크 충돌만 다루며 CHECK·NOT NULL·외래키 위반은 그대로 오류입니다.
> - **조건이 맞을 때만 갱신**: `DO UPDATE SET ... WHERE excluded.price < products.price` — 조건이 거짓이면 아무 일도 일어나지 않습니다.
> - **바뀐 행 돌려받기**: `... RETURNING id, sku, stock` (SQLite 3.35 이상, DO NOTHING으로 건너뛴 행은 반환되지 않음)

안녕하세요! 데이터를 다시 받아 저장할 때 "이미 있으면 UPDATE, 없으면 INSERT"를 한 문장으로 처리하고 싶은 순간이 많습니다. 재고 동기화, 좋아요·조회수 카운터, 설정 값 저장, 외부 데이터 배치 적재가 모두 그렇습니다. SQLite는 3.24.0(2018-06-04)부터 **UPSERT**(`INSERT ... ON CONFLICT ...`)를 지원하고, 3.35.0(2021-03-12)부터는 여러 개의 `ON CONFLICT` 절, 충돌 대상을 생략한 `DO UPDATE`, `RETURNING`까지 쓸 수 있습니다.

이 글은 "SELECT로 있는지 확인한 뒤 분기"하는 코드 대신 UPSERT를 쓰는 방법을 기본부터 실전 예제까지 다룹니다. 중간에 `INSERT OR REPLACE`가 행 ID를 바꾸고 자식 행을 지워 버리는 함정, `excluded`에 들어오는 기본값의 함정처럼 실제로 자주 밟는 지뢰도 모두 실행 결과와 함께 확인합니다. 본문의 모든 SQL과 출력, 오류 문구는 **SQLite 3.46.1 명령줄 도구**(sqlite.org 배포판, 리눅스, `-header -nullvalue NULL -bail`)로 직접 실행한 값이고, 파이썬 예제는 Python 3.12.16의 내장 `sqlite3`(SQLite 3.46.1)로 실행했습니다.

## 1. UPSERT가 필요한 순간

### SELECT 후 INSERT/UPDATE와 비교

"없으면 넣고 있으면 고친다"를 UPSERT 없이 짜면 보통 이런 흐름이 됩니다.

1. `SELECT id FROM products WHERE sku = 'A-100'`
2. 결과가 있으면 `UPDATE products SET ... WHERE id = ?`
3. 없으면 `INSERT INTO products ...`

이 방식은 문장을 두 번 실행하고, 두 문장 사이에 다른 연결이 같은 `sku`를 넣으면 유니크 오류가 나거나 중복 처리됩니다. UPSERT는 **INSERT 한 문장 안에서** 유니크 제약과 충돌하면 UPDATE(또는 아무 일 없음)로 방향을 바꾸므로 한 번의 왕복, 하나의 문장으로 끝납니다.

| 문장 | 충돌이 없을 때 | 유니크 충돌이 있을 때 | 조건 지정 |
|---|---|---|---|
| `INSERT` | 삽입 | 오류 | 없음 |
| `INSERT ... ON CONFLICT DO NOTHING` | 삽입 | 아무 일 없음 | 충돌 대상(선택) |
| `INSERT ... ON CONFLICT DO UPDATE` | 삽입 | 기존 행 갱신 | 충돌 대상, 갱신 조건 `WHERE` |
| `INSERT OR IGNORE` | 삽입 | 조용히 넘어감(유니크·NOT NULL·CHECK) | 없음 |
| `INSERT OR REPLACE` | 삽입 | 기존 행 삭제 후 새로 삽입 | 없음 |

### 문법 한눈에 보기

UPSERT는 `INSERT` 문 뒤에 `ON CONFLICT` 절을 붙인 문장이라고 보면 됩니다. SQLite 공식 문서 기준 문법은 다음과 같습니다.

```text
INSERT INTO table (columns...)
VALUES (...) | SELECT ...
ON CONFLICT (충돌 대상 컬럼) [WHERE 부분 인덱스 조건] DO UPDATE SET 컬럼 = 값 ... [WHERE 갱신 조건]
ON CONFLICT (충돌 대상 컬럼) DO NOTHING
RETURNING 컬럼, ...
```

- `DO NOTHING`은 `WHERE`를 붙이지 못합니다.
- `DO UPDATE`는 `SET`이 필수입니다.
- 충돌 대상은 `ON CONFLICT` 절을 쓴다면 보통 생략하지 않고, 생략할 수 있는 경우는 하나뿐인(또는 마지막) 절입니다. 자세한 규칙은 7절에서 다룹니다.

### 예제 테이블 만들기

이 글은 가상의 쇼핑몰 재고 테이블 `products`를 중심으로 진행합니다.

```sql
CREATE TABLE products (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  sku        TEXT NOT NULL UNIQUE,
  name       TEXT NOT NULL,
  price      INTEGER NOT NULL CHECK (price >= 0),
  stock      INTEGER NOT NULL DEFAULT 0,
  note       TEXT,
  updated_at TEXT NOT NULL DEFAULT '2027-01-01 00:00'
);

INSERT INTO products(sku, name, price, stock, note, updated_at) VALUES
  ('A-100', '기계식 키보드', 89000, 10, '적축', '2027-01-01 09:00'),
  ('A-200', '무선 마우스',   32000, 25, NULL,  '2027-01-01 09:00'),
  ('A-300', 'USB-C 허브',    45000,  7, '7포트', '2027-01-01 09:00');

SELECT id, sku, name, price, stock, note FROM products;
```

```text
id|sku|name|price|stock|note
1|A-100|기계식 키보드|89000|10|적축
2|A-200|무선 마우스|32000|25|NULL
3|A-300|USB-C 허브|45000|7|7포트
```

`sku`에 UNIQUE 제약이 있고 `id`가 기본 키입니다. 이 두 제약이 UPSERT가 "충돌"이라고 인식하는 대상입니다. CHECK·NOT NULL·외래키는 충돌 대상이 아니며, 이 차이는 6절에서 실험과 함께 다시 설명합니다.

## 2. DO NOTHING: 충돌하면 아무 일도 하지 않기

가장 단순한 UPSERT는 `ON CONFLICT(sku) DO NOTHING`입니다. 새 `sku`면 삽입하고, 이미 같은 `sku`가 있으면 문장을 조용히 넘깁니다.

```sql
INSERT INTO products(sku, name, price, stock, updated_at)
VALUES ('A-400', '모니터 암', 58000, 4, '2027-01-02 09:00')
ON CONFLICT(sku) DO NOTHING;

SELECT changes() AS changes, last_insert_rowid() AS last_rowid;
SELECT id, sku, name, price, stock FROM products WHERE sku = 'A-400';
```

```text
changes|last_rowid
1|4
id|sku|name|price|stock
4|A-400|모니터 암|58000|4
```

새 `sku`였기 때문에 행이 삽입됐습니다. `changes()`가 1이고 `last_insert_rowid()`가 새 행의 id를 가리킵니다. 이제 이미 있는 `A-100`으로 같은 문장을 실행해 봅니다.

```sql
INSERT INTO products(sku, name, price, stock, updated_at)
VALUES ('A-100', '기계식 키보드 특가', 59000, 99, '2027-01-02 09:00')
ON CONFLICT(sku) DO NOTHING;

SELECT changes() AS changes;
SELECT id, sku, name, price, stock FROM products WHERE sku = 'A-100';
```

```text
changes
0
id|sku|name|price|stock
1|A-100|기계식 키보드|89000|10
```

`changes()`가 0이고 기존 행(89000원, 재고 10)은 그대로입니다. `INSERT`가 실패한 게 아니라 **아무 일도 하지 않고 성공(종료 코드 0)** 한 것입니다. `RETURNING`을 붙여도 건너뛴 행은 결과에 나오지 않습니다(0행).

### 충돌 대상을 생략한 DO NOTHING

`ON CONFLICT` 뒤의 컬럼 목록을 빼고 `ON CONFLICT DO NOTHING`이라고만 써도 됩니다. 이때는 테이블의 **어떤 유니크 제약(PRIMARY KEY·UNIQUE 제약·유니크 인덱스)** 과 충돌하든 무시합니다.

```sql
INSERT INTO products(sku, name, price, stock, updated_at)
VALUES ('A-100', '기계식 키보드 특가', 59000, 99, '2027-01-02 09:00')
ON CONFLICT DO NOTHING;

SELECT changes() AS changes;
```

```text
changes
0
```

여러 유니크 제약 중 특정 제약의 충돌만 넘기고 싶다면 컬럼을 지정해야 합니다. 예를 들어 `contacts` 테이블에 이메일과 핸들 두 유니크 제약이 있을 때 `ON CONFLICT(email) DO NOTHING`은 이메일 충돌만 넘기고, 핸들 충돌은 오류로 남깁니다.

## 3. DO UPDATE와 excluded: 있으면 갱신하기

이제 존재하는 `A-100`을 실제로 갱신해 봅니다. `DO UPDATE SET` 오른쪽에서 `excluded`는 **"충돌이 없었다면 INSERT 되었을 값"** 을 담은 의사 테이블입니다.

```sql
INSERT INTO products(sku, name, price, stock, updated_at)
VALUES ('A-100', '기계식 키보드', 79000, 15, '2027-01-02 09:30')
ON CONFLICT(sku) DO UPDATE SET
  name       = excluded.name,
  price      = excluded.price,
  stock      = excluded.stock,
  updated_at = excluded.updated_at
RETURNING id, sku, name, price, stock, updated_at;
```

```text
id|sku|name|price|stock|updated_at
1|A-100|기계식 키보드|79000|15|2027-01-02 09:30
```

id는 1 그대로이고 값만 바뀌었습니다. `RETURNING`은 갱신이 끝난 뒤의 행 값을 돌려줍니다. `excluded`를 붙이지 않은 이름은 **원래 행의 값**을 뜻하므로, `price = price + 100`처럼 기존 값을 기준으로 계산할 수도 있습니다. PostgreSQL은 이때 `products.price`처럼 테이블 이름을 붙여야 하지만 SQLite는 둘 다 허용합니다.

### excluded의 기본값 함정

`excluded`에는 INSERT 문에 적지 않은 컬럼도 **기본값**으로 채워져 있습니다. 아래처럼 `stock`을 INSERT 목록에서 빼고 `SET stock = excluded.stock`이라고 쓰면 어떻게 될까요?

```sql
INSERT INTO products(sku, name, price)
VALUES ('A-100', '기계식 키보드', 69000)
ON CONFLICT(sku) DO UPDATE SET
  price = excluded.price,
  stock = excluded.stock
RETURNING id, sku, price, stock;
```

```text
id|sku|price|stock
1|A-100|69000|0
```

재고가 15에서 0으로 날아갔습니다. INSERT 문에 `stock`을 적지 않았으므로 `excluded.stock`은 컬럼 기본값(`DEFAULT 0`)이 되고, 그 0이 그대로 덮어썼기 때문입니다. "값을 안 보내면 기존 값을 유지"하려는 의도라면 **SET 목록에 그 컬럼을 아예 쓰지 않거나**, `COALESCE(excluded.컬럼, 기존컬럼)`을 써야 합니다.

```sql
UPDATE products SET stock = 15 WHERE sku = 'A-100';

INSERT INTO products(sku, name, price)
VALUES ('A-100', '기계식 키보드', 69000)
ON CONFLICT(sku) DO UPDATE SET price = excluded.price
RETURNING id, sku, price, stock;
```

```text
id|sku|price|stock
1|A-100|69000|15
```

이번에는 `price`만 SET 했으므로 `stock` 15가 그대로 남았습니다. 원하는 컬럼만 SET 목록에 적는 것이 UPSERT에서 가장 중요한 습관입니다.

### 기존 값에 누적하기: stock = stock + excluded.stock

`excluded`와 기존 값을 더하면 "들어온 수량만큼 재고를 늘리는" 누적 upsert가 됩니다. INSERT에서 `stock`에 **증감분**을 넣는다는 점이 일반 덮어쓰기와 다릅니다.

```sql
UPDATE products SET stock = 25 WHERE sku = 'A-200';

INSERT INTO products(sku, name, price, stock)
VALUES ('A-200', '무선 마우스', 32000, 5)
ON CONFLICT(sku) DO UPDATE SET
  stock = products.stock + excluded.stock
RETURNING id, sku, stock;
```

```text
id|sku|stock
2|A-200|30
```

`products.stock` 자리에 `stock`만 써도(`stock = stock + excluded.stock`) 같은 결과입니다. INSERT에서 제공한 `stock`은 5, 기존 재고는 25여서 30이 되었습니다.

### 일부만 갱신하기: COALESCE로 기존 값 유지

새 값이 NULL이면 기존 값을 지키고 싶을 때는 `COALESCE`가 간단합니다. 아래 첫 문장은 `note`에 NULL을 보냈으므로 기존 `'적축'`이 남고, 두 번째는 `'청축'`으로 바뀝니다.

```sql
INSERT INTO products(sku, name, price, note)
VALUES ('A-100', '기계식 키보드', 69000, NULL)
ON CONFLICT(sku) DO UPDATE SET note = COALESCE(excluded.note, products.note)
RETURNING sku, note;

INSERT INTO products(sku, name, price, note)
VALUES ('A-100', '기계식 키보드', 69000, '청축')
ON CONFLICT(sku) DO UPDATE SET note = COALESCE(excluded.note, products.note)
RETURNING sku, note;
```

```text
sku|note
A-100|적축
sku|note
A-100|청축
```

`CASE WHEN excluded.note IS NOT NULL THEN excluded.note ELSE products.note END`처럼 명시적으로 써도 같은 뜻이지만, NULL을 "값 없음"으로 쓰는 컬럼이면 `COALESCE`가 짧고 읽기 쉽습니다. 반대로 NULL 자체를 "이 값을 NULL로 지워라"라는 뜻으로 쓰는 컬럼에는 이 방식을 쓰면 안 됩니다.

### 여러 행을 한 번에: VALUES 목록과 ON CONFLICT

`VALUES (...), (...), (...)`처럼 여러 행을 한 문장에 넣으면 **각 행마다** 충돌 판정과 DO UPDATE가 따로 일어납니다. 아래 문장은 `A-200`(기존 행, 재고 누적), `A-500`(새 행), `A-300`(기존 행, 재고 누적)을 한 번에 처리합니다.

```sql
INSERT INTO products(sku, name, price, stock, updated_at) VALUES
  ('A-200', '무선 마우스', 32000, 5, '2027-01-02 10:00'),
  ('A-500', '노트북 거치대', 24000, 8, '2027-01-02 10:00'),
  ('A-300', 'USB-C 허브', 43000, 2, '2027-01-02 10:00')
ON CONFLICT(sku) DO UPDATE SET
  name       = excluded.name,
  price      = excluded.price,
  stock      = products.stock + excluded.stock,
  updated_at = excluded.updated_at
RETURNING id, sku, price, stock;
```

```text
id|sku|price|stock
2|A-200|32000|35
14|A-500|24000|8
3|A-300|43000|9
```

`A-200`은 30+5로 35, `A-300`은 7+2로 9가 되었고 `A-500`이 새로 들어왔습니다. 여기서 눈여겨볼 점은 `A-500`의 id입니다. id 5가 아니라 14가 나왔는데, 이는 `AUTOINCREMENT`가 붙은 테이블에서 **INSERT를 시도했다가 DO UPDATE나 DO NOTHING으로 끝난 행도 번호를 하나씩 소비**하기 때문입니다. 바로 아래에서 자세히 봅니다.

### AUTOINCREMENT와 id 구멍

`INTEGER PRIMARY KEY AUTOINCREMENT`는 한 번 발급한 번호를 다시 쓰지 않으려고 내부 `sqlite_sequence`를 증가시킵니다. UPSERT에서는 최종적으로 UPDATE가 된 행, DO NOTHING이 된 행도 INSERT 시도 단계에서 번호를 하나 가져갑니다. 같은 작업을 `AUTOINCREMENT` 없이(일반 `INTEGER PRIMARY KEY`) 해 보면 차이가 분명합니다.

```sql
CREATE TABLE gapless (id INTEGER PRIMARY KEY, sku TEXT UNIQUE, stock INTEGER);
CREATE TABLE gapful  (id INTEGER PRIMARY KEY AUTOINCREMENT, sku TEXT UNIQUE, stock INTEGER);

INSERT INTO gapless(sku, stock) VALUES ('A', 1);
INSERT INTO gapful(sku, stock)  VALUES ('A', 1);
INSERT INTO gapless(sku, stock) VALUES ('A', 5) ON CONFLICT(sku) DO UPDATE SET stock = excluded.stock;
INSERT INTO gapful(sku, stock)  VALUES ('A', 5) ON CONFLICT(sku) DO UPDATE SET stock = excluded.stock;
INSERT INTO gapless(sku, stock) VALUES ('A', 9) ON CONFLICT(sku) DO NOTHING;
INSERT INTO gapful(sku, stock)  VALUES ('A', 9) ON CONFLICT(sku) DO NOTHING;
INSERT INTO gapless(sku, stock) VALUES ('B', 2);
INSERT INTO gapful(sku, stock)  VALUES ('B', 2);

SELECT 'gapless' AS kind, id, sku, stock FROM gapless
UNION ALL
SELECT 'gapful'  AS kind, id, sku, stock FROM gapful
ORDER BY kind DESC, id;
```

```text
kind|id|sku|stock
gapless|1|A|5
gapless|2|B|2
gapful|1|A|5
gapful|4|B|2
```

`AUTOINCREMENT`이 있는 `gapful`은 UPDATE와 DO NOTHING이 각각 번호를 소비해 `B`가 id 4를 받았습니다. 번호를 미리 쓰지 않은 `gapless`의 `B`는 id 2입니다. "id가 연속이어야 한다"는 요구가 있다면 UPSERT + `AUTOINCREMENT` 조합은 맞지 않습니다. 반대로 id 재사용을 막는 것이 목적이라면 이 동작은 정상입니다.

### 같은 문장 안에 중복 키가 두 번 들어오면

한 INSERT 문 안에 같은 유니크 키가 두 번 나오면, 두 번째 행은 첫 번째 행이 삽입한 행과 충돌하여 DO UPDATE가 실행됩니다.

```sql
CREATE TABLE kv (k TEXT PRIMARY KEY, v INTEGER NOT NULL, note TEXT);

INSERT INTO kv(k, v, note) VALUES
  ('x', 1, '첫 값'),
  ('y', 10, '와이'),
  ('x', 2, '같은 문장 두 번째')
ON CONFLICT(k) DO UPDATE SET
  v = excluded.v,
  note = excluded.note;

SELECT k, v, note FROM kv ORDER BY k;
```

```text
k|v|note
x|2|같은 문장 두 번째
y|10|와이
```

`x`는 마지막 값(2, '같은 문장 두 번째')으로 남았습니다. "행마다 별도로 판정"된다는 규칙이 그대로 적용된 결과입니다.

## 4. WHERE로 갱신 여부 정하기

DO UPDATE 뒤에 `WHERE`를 붙이면 조건이 참일 때만 UPDATE가 실행됩니다. 조건이 거짓이면 **충돌은 인정하되 아무 일도 하지 않는 no-op** 이 됩니다. "더 싼 가격이 들어왔을 때만 반영"하는 예제를 봅니다.

```sql
INSERT INTO products(sku, name, price, stock)
VALUES ('A-300', 'USB-C 허브', 39000, 4)
ON CONFLICT(sku) DO UPDATE SET
  price = excluded.price,
  stock = products.stock + excluded.stock
WHERE excluded.price < products.price
RETURNING id, sku, price, stock;
```

```text
id|sku|price|stock
3|A-300|39000|13
```

기존 가격 43000보다 새 가격 39000이 싸서 갱신됐습니다(재고 9+4=13). 이제 더 비싼 41000원으로 같은 문장을 실행하면 `WHERE`가 거짓이 되어 UPDATE가 건너뛰어집니다.

```sql
INSERT INTO products(sku, name, price, stock)
VALUES ('A-300', 'USB-C 허브', 41000, 4)
ON CONFLICT(sku) DO UPDATE SET
  price = excluded.price,
  stock = products.stock + excluded.stock
WHERE excluded.price < products.price;

SELECT changes() AS changes;
SELECT id, sku, price, stock FROM products WHERE sku = 'A-300';
```

```text
changes
0
id|sku|price|stock
3|A-300|39000|13
```

`changes()`가 0이고 `price` 39000, `stock` 13 그대로입니다. UPDATE 문 자체는 실행되지 않았으므로 UPDATE 트리거도 발동하지 않습니다(10절에서 확인).

### 최신 데이터만 반영하기: updated_at 비교

"낡은 배치 데이터가 새 데이터를 덮어쓰지 않게" 할 때는 타임스탬프 비교가 기본입니다. `A-100`의 `updated_at`은 현재 `'2027-01-02 09:30'`입니다.

```sql
INSERT INTO products(sku, name, price, stock, updated_at)
VALUES ('A-100', '기계식 키보드(구형)', 69000, 1, '2027-01-01 08:00')
ON CONFLICT(sku) DO UPDATE SET
  name = excluded.name,
  stock = excluded.stock,
  updated_at = excluded.updated_at
WHERE excluded.updated_at > products.updated_at;

SELECT changes() AS changes;
SELECT sku, name, stock, updated_at FROM products WHERE sku = 'A-100';
```

```text
changes
0
sku|name|stock|updated_at
A-100|기계식 키보드|15|2027-01-02 09:30
```

더 오래된 시각(`2027-01-01 08:00`)이라 no-op이었습니다. 이제 더 새로운 시각으로 실행합니다.

```sql
INSERT INTO products(sku, name, price, stock, updated_at)
VALUES ('A-100', '기계식 키보드(신형)', 69000, 12, '2027-01-02 12:00')
ON CONFLICT(sku) DO UPDATE SET
  name = excluded.name,
  stock = excluded.stock,
  updated_at = excluded.updated_at
WHERE excluded.updated_at > products.updated_at
RETURNING sku, name, stock, updated_at;
```

```text
sku|name|stock|updated_at
A-100|기계식 키보드(신형)|12|2027-01-02 12:00
```

### WHERE를 쓸 때 주의할 점

- `DO UPDATE`의 `WHERE`는 **충돌한 그 한 행**을 갱신할지 말지를 정합니다. 다른 행을 고르는 용도가 아닙니다. 조건은 UPDATE 직전에 평가되고, 참이면 UPDATE, 거짓이면 아무 일도 하지 않습니다.
- 조건 안에서는 `excluded.컬럼`과 `테이블.컬럼`(기존 값)을 모두 쓸 수 있습니다. `WHERE excluded.stock > 0`처럼 새 값만 보는 조건도 됩니다.
- `WHERE`는 `DO UPDATE`에만 붙습니다. `DO NOTHING` 뒤에 `WHERE`를 쓰면 문법 오류입니다(15절 참고).
- `ON CONFLICT(컬럼) WHERE ...`처럼 **충돌 대상 쪽에 붙는 WHERE**는 부분 유니크 인덱스를 고르는 용도로, `DO UPDATE` 뒤의 `WHERE`와는 완전히 다른 자리입니다. 7.3절에서 다룹니다.

## 5. RETURNING으로 바뀐 행 돌려받기

SQLite 3.35.0부터 `INSERT`·`UPDATE`·`DELETE` 문 끝에 `RETURNING`을 붙여 처리된 행을 결과로 받을 수 있습니다. UPSERT에서는 삽입된 행과 갱신된 행을 모두 돌려주며, DO NOTHING으로 건너뛴 행은 돌려주지 않습니다.

```sql
INSERT INTO products(sku, name, price, stock, updated_at) VALUES
  ('A-100', '기계식 키보드(신형)', 69000, 12, '2027-01-02 12:00'),
  ('A-600', '저소음 스위치 세트', 12000, 6, '2027-01-02 12:30')
ON CONFLICT(sku) DO UPDATE SET
  price      = excluded.price,
  stock      = excluded.stock,
  updated_at = excluded.updated_at
RETURNING id, sku, price, stock, price * stock AS stock_value;
```

```text
id|sku|price|stock|stock_value
1|A-100|69000|12|828000
21|A-600|12000|6|72000
```

`RETURNING`에는 컬럼 이름뿐 아니라 `price * stock` 같은 식, `AS 별칭`, `*`도 쓸 수 있습니다. 위 결과에서 `A-100`은 id 1 그대로 갱신됐고 `A-600`은 새 id로 삽입됐습니다. 여기서 한 가지 기억할 점은 **RETURNING 결과 행의 순서는 보장되지 않는다**는 것입니다(SQLite 공식 문서에도 "임의의 순서"라고 명시). 입력 순서와 같다고 기대하고 짝지어 처리하면 안 됩니다.

### RETURNING을 쓸 때 알아 둘 제약

- `DO NOTHING`으로 건너뛴 행은 결과에 나오지 않습니다. 즉 "이 행이 삽입됐는지 갱신됐는지"를 RETURNING만으로 구분할 수 있는 컬럼이 따로 있지는 않습니다.
- RETURNING은 **최상위 문장**에서만 씁니다. 트리거 안의 DELETE/INSERT/UPDATE에는 쓸 수 없고, `SELECT (INSERT ... RETURNING ...)`처럼 서브쿼리로 감쌀 수도 없습니다.
- RETURNING이 돌려주는 값은 그 문장이 계산한 값이며, 이후 AFTER 트리거가 값을 바꿔도 RETURNING에는 반영되지 않습니다.
- `RETURNING` 결과 전체는 문장이 끝난 뒤에 돌려주므로, 반환 행이 아주 많으면 임시 메모리를 씁니다. 대량 배치에서는 굳이 RETURNING을 붙이지 않는 편이 좋습니다.

## 6. UPSERT가 다루는 충돌과 다루지 않는 충돌

가장 중요한 경계부터 정리합니다. UPSERT는 **유니크 제약(PRIMARY KEY, UNIQUE 제약, 유니크 인덱스) 위반에만** 동작합니다. NOT NULL, CHECK, 외래키(FOREIGN KEY) 위반은 `DO NOTHING`을 붙여도 오류로 남습니다.

| 제약 | UPSERT가 처리? | `ON CONFLICT DO NOTHING`일 때 | 실제 결과 |
|---|---|---|---|
| PRIMARY KEY / UNIQUE 제약 | 예 | 건너뜀 | 정상 동작 |
| 유니크 인덱스(복합·부분·표현식) | 예 | 건너뜀 | 정상 동작 |
| NOT NULL | 아니오 | 오류 | `NOT NULL constraint failed` |
| CHECK | 아니오 | 오류 | `CHECK constraint failed` |
| FOREIGN KEY | 아니오 | 오류 | `FOREIGN KEY constraint failed` |

예를 들어 `products`의 `price`에는 `CHECK (price >= 0)`이 걸려 있습니다. `sku`가 기존 행과 겹치더라도 `price`가 음수인 INSERT는 CHECK 위반으로 먼저 실패합니다.

```sql
INSERT INTO products(sku, name, price, stock)
VALUES ('A-100', '기계식 키보드', -100, 1)
ON CONFLICT(sku) DO NOTHING;
```

```text
Runtime error near line 1: CHECK constraint failed: price >= 0 (19)
```

NOT NULL 위반도 마찬가지입니다.

```sql
INSERT INTO products(sku, name, price, stock)
VALUES ('A-900', NULL, 1000, 1)
ON CONFLICT(sku) DO NOTHING;
```

```text
Runtime error near line 1: NOT NULL constraint failed: products.name (19)
```

### DO UPDATE가 제약을 위반하면 문장 전체가 되돌려진다

`DO UPDATE`에 의한 갱신 결과가 CHECK를 위반하면 그 문장은 실패합니다. SQLite 공식 문서에 따르면 DO UPDATE 부분의 충돌 해소 알고리즘은 항상 ABORT이므로, `INSERT OR IGNORE`를 붙여도 DO UPDATE에서 난 오류는 무시되지 않습니다.

```sql
INSERT INTO products(sku, name, price, stock)
VALUES ('A-100', '기계식 키보드(신형)', 69000, 12)
ON CONFLICT(sku) DO UPDATE SET price = -1;
```

```text
Runtime error near line 1: CHECK constraint failed: price >= 0 (19)
```

이 문장은 실패했고 `A-100`은 바뀌지 않았습니다. 여러 행을 한 문장으로 넣다가 뒤쪽 행의 DO UPDATE가 CHECK를 위반하면 **앞쪽 행의 갱신까지 모두 되돌려집니다**.

```sql
CREATE TABLE price_tags (
  sku   TEXT PRIMARY KEY,
  price INTEGER NOT NULL CHECK (price >= 0)
);
INSERT INTO price_tags VALUES ('A-100', 1000), ('A-200', 2000), ('A-300', 3000);
```

```sql
INSERT INTO price_tags(sku, price) VALUES ('A-100', 1100), ('A-300', -5)
ON CONFLICT(sku) DO UPDATE SET price = excluded.price;
```

```text
Runtime error near line 1: CHECK constraint failed: price >= 0 (19)
```

```sql
SELECT sku, price FROM price_tags ORDER BY sku;
```

```text
sku|price
A-100|1000
A-200|2000
A-300|3000
```

첫 번째 행 `A-100`의 1100 갱신도 사라지고 1000 그대로입니다. 배치를 여러 문장으로 나눠 넣을 때는 `BEGIN ... COMMIT` 트랜잭션 안에서 어느 문장이 실패했는지 확인해야 합니다.

### INSERT OR IGNORE는 너무 조용히 넘어간다

비슷해 보이는 `INSERT OR IGNORE`는 유니크뿐 아니라 NOT NULL·CHECK 위반도 **오류 없이 그 행만 건너뜁니다**. 아래에서 중복 키, 음수 가격, NULL 이름 세 행이 모두 소리 없이 사라집니다.

```sql
CREATE TABLE strict_notes (
  sku   TEXT PRIMARY KEY,
  name  TEXT NOT NULL,
  price INTEGER NOT NULL CHECK (price >= 0)
);

INSERT INTO strict_notes(sku, name, price) VALUES ('OK-1', '정상', 1000);
INSERT OR IGNORE INTO strict_notes(sku, name, price) VALUES ('OK-1', '중복', 2000);
INSERT OR IGNORE INTO strict_notes(sku, name, price) VALUES ('BAD-1', '음수 가격', -1);
INSERT OR IGNORE INTO strict_notes(sku, name, price) VALUES ('BAD-2', NULL, 1000);

SELECT sku, name, price FROM strict_notes;
```

```text
sku|name|price
OK-1|정상|1000
```

데이터가 조용히 사라지는 것이 싫다면 `INSERT OR IGNORE`보다 `ON CONFLICT(키) DO NOTHING`이 낫습니다. 유니크 충돌만 넘기고, CHECK·NOT NULL 같은 진짜 문제는 오류로 드러나기 때문입니다.

### 외래키 위반은 UPSERT가 잡지 못한다

외래키 제약을 켰을 때(`PRAGMA foreign_keys = ON`), 없는 부모 id를 참조하는 INSERT는 `DO NOTHING`으로도 넘어가지 않습니다.

```sql
PRAGMA foreign_keys = ON;
CREATE TABLE clients (
  id    INTEGER PRIMARY KEY,
  email TEXT NOT NULL UNIQUE,
  name  TEXT NOT NULL
);
CREATE TABLE client_notes (
  id        INTEGER PRIMARY KEY,
  client_id INTEGER NOT NULL REFERENCES clients(id),
  body      TEXT NOT NULL
);
INSERT INTO clients(email, name) VALUES ('hana@example.com', '김하늘');
INSERT INTO client_notes(client_id, body) VALUES (1, '첫 메모');
```

```sql
PRAGMA foreign_keys = ON;
INSERT INTO client_notes(client_id, body) VALUES (99, '없는 고객') ON CONFLICT DO NOTHING;
```

```text
Runtime error near line 2: FOREIGN KEY constraint failed (19)
```

DO UPDATE가 외래키 컬럼을 없는 값으로 바꾸는 경우도 같습니다.

```sql
PRAGMA foreign_keys = ON;
INSERT INTO client_notes(id, client_id, body) VALUES (1, 99, '고객 변경')
ON CONFLICT(id) DO UPDATE SET client_id = excluded.client_id;
```

```text
Runtime error near line 2: FOREIGN KEY constraint failed (19)
```

```sql
SELECT id, client_id, body FROM client_notes ORDER BY id;
```

```text
id|client_id|body
1|1|첫 메모
```

외래키 오류는 `PRAGMA foreign_keys`가 꺼져 있으면 아예 검사되지 않으므로(기본값 OFF), 위 오류가 안 보일 때는 먼저 이 설정부터 확인해야 합니다. 외래키 위반은 문장을 준비할 때가 아니라 실행(step) 단계에서 드러나며, 명령줄 도구를 `-bail` 없이 실행하면 `Error: stepping, FOREIGN KEY constraint failed (19)`처럼 표시됩니다.

## 7. 충돌 대상(conflict target)을 정확히 지정하기

`ON CONFLICT` 뒤 괄호 안의 목록을 **충돌 대상**이라고 합니다. UPSERT를 쓰려면 이 목록이 실제 PRIMARY KEY나 UNIQUE 제약·유니크 인덱스와 맞아야 합니다. 맞지 않으면 준비 단계에서 오류가 납니다.

### 7.1 단일 컬럼 UNIQUE와 기본 키

가장 흔한 경우는 `sku TEXT UNIQUE`에 대한 `ON CONFLICT(sku)`입니다. 기본 키도 대상이 됩니다.

```sql
INSERT INTO products(id, sku, name, price, stock, updated_at)
VALUES (1, 'A-100', '기계식 키보드(신형)', 69000, 12, '2027-01-02 12:00')
ON CONFLICT(id) DO UPDATE SET stock = excluded.stock
RETURNING id, sku, stock;
```

```text
id|sku|stock
1|A-100|12
```

### 7.2 복합 UNIQUE와 WITHOUT ROWID

여러 컬럼을 묶은 `PRIMARY KEY (warehouse_id, sku)`나 `UNIQUE (a, b)`도 `ON CONFLICT(warehouse_id, sku)`로 지정할 수 있습니다. `WITHOUT ROWID` 테이블도 동일합니다.

```sql
CREATE TABLE stock_items (
  warehouse_id INTEGER NOT NULL,
  sku          TEXT NOT NULL,
  qty          INTEGER NOT NULL DEFAULT 0,
  updated_at   TEXT NOT NULL,
  PRIMARY KEY (warehouse_id, sku)
) WITHOUT ROWID;

INSERT INTO stock_items(warehouse_id, sku, qty, updated_at) VALUES
  (1, 'A-100', 10, '2027-01-01 09:00'),
  (2, 'A-100',  4, '2027-01-01 09:00'),
  (1, 'A-200', 25, '2027-01-01 09:00');

INSERT INTO stock_items(warehouse_id, sku, qty, updated_at) VALUES (1, 'A-100', 6, '2027-01-02 09:00')
ON CONFLICT(warehouse_id, sku) DO UPDATE SET
  qty = excluded.qty,
  updated_at = excluded.updated_at
RETURNING warehouse_id, sku, qty;

SELECT * FROM stock_items ORDER BY warehouse_id, sku;
```

```text
warehouse_id|sku|qty
1|A-100|6
warehouse_id|sku|qty|updated_at
1|A-100|6|2027-01-02 09:00
1|A-200|25|2027-01-01 09:00
2|A-100|4|2027-01-01 09:00
```

충돌 대상 컬럼의 **순서는 상관없습니다.** `ON CONFLICT(sku, warehouse_id)`라고 써도 같은 제약을 찾습니다. 아래는 순서를 바꿔 쓴 문장입니다.

```sql
INSERT INTO stock_items(warehouse_id, sku, qty, updated_at) VALUES (1, 'A-100', 7, '2027-01-02 10:00')
ON CONFLICT(sku, warehouse_id) DO UPDATE SET qty = excluded.qty;

SELECT warehouse_id, sku, qty FROM stock_items WHERE warehouse_id = 1 AND sku = 'A-100';
```

```text
warehouse_id|sku|qty
1|A-100|7
```

### 7.3 부분 유니크 인덱스: WHERE까지 똑같이 적어야 한다

"삭제되지 않은 행 중에서만 경로가 유일하다" 같은 **부분 유니크 인덱스**(partial unique index)를 쓰면 충돌 대상에도 인덱스와 같은 `WHERE` 조건을 적어야 합니다. 파일 경로가 소프트 삭제(`deleted_at`)되면 같은 경로를 다시 활성화할 수 있는 구조를 예로 듭니다.

```sql
CREATE TABLE files (
  id         INTEGER PRIMARY KEY,
  path       TEXT NOT NULL,
  deleted_at TEXT,
  size       INTEGER NOT NULL
);
CREATE UNIQUE INDEX ux_files_active_path ON files(path) WHERE deleted_at IS NULL;

INSERT INTO files(path, size) VALUES ('docs/a.txt', 100);
INSERT INTO files(path, size) VALUES ('docs/a.txt', 200)
  ON CONFLICT(path) WHERE deleted_at IS NULL DO UPDATE SET size = excluded.size;

SELECT id, path, deleted_at, size FROM files;

UPDATE files SET deleted_at = '2027-01-02' WHERE id = 1;
INSERT INTO files(path, size) VALUES ('docs/a.txt', 300)
  ON CONFLICT(path) WHERE deleted_at IS NULL DO UPDATE SET size = excluded.size;

SELECT id, path, deleted_at, size FROM files ORDER BY id;
```

```text
id|path|deleted_at|size
1|docs/a.txt|NULL|200
id|path|deleted_at|size
1|docs/a.txt|2027-01-02|200
2|docs/a.txt|NULL|300
```

활성 행(id 1)은 size 200으로 갱신되고, 소프트 삭제 후에는 같은 경로라도 새 행(id 2)이 삽입됐습니다. 반대로 충돌 대상에 `WHERE`를 빼고 `ON CONFLICT(path)`라고만 쓰면 인덱스를 찾지 못해 오류가 납니다.

```sql
INSERT INTO files(path, size) VALUES ('docs/b.txt', 50) ON CONFLICT(path) DO UPDATE SET size = excluded.size;
```

```text
Parse error near line 1: ON CONFLICT clause does not match any PRIMARY KEY or UNIQUE constraint
```

### 7.4 표현식 유니크 인덱스: 식을 그대로 적는다

`CREATE UNIQUE INDEX ... ON users(lower(email))`처럼 컬럼이 아닌 식에 만든 유니크 인덱스는 충돌 대상에도 같은 식을 적어야 합니다. `ON CONFLICT(email)`로는 이 인덱스를 찾지 못합니다.

```sql
CREATE TABLE users (id INTEGER PRIMARY KEY, email TEXT NOT NULL);
CREATE UNIQUE INDEX ux_users_email_lower ON users(lower(email));

INSERT INTO users(email) VALUES ('Hana@example.com');
INSERT INTO users(email) VALUES ('hana@example.com') ON CONFLICT(lower(email)) DO NOTHING;
SELECT id, email FROM users;

INSERT INTO users(email) VALUES ('hana@example.com')
  ON CONFLICT(lower(email)) DO UPDATE SET email = excluded.email
RETURNING id, email;
```

```text
id|email
1|Hana@example.com
id|email
1|hana@example.com
```

DO NOTHING은 0행(변화 없음), DO UPDATE는 id 1의 이메일을 소문자로 바꿨습니다. 참고로 `ON CONFLICT(lower(email))` 대신 컬럼 이름만 적은 `ON CONFLICT(email)`로는 이 표현식 인덱스를 찾지 못해 오류가 납니다.

```sql
INSERT INTO users(email) VALUES ('HANA@example.com') ON CONFLICT(email) DO NOTHING;
```

```text
Parse error near line 1: ON CONFLICT clause does not match any PRIMARY KEY or UNIQUE constraint
```

### 7.5 COLLATE NOCASE: 대소문자 무시 유니크

이메일을 대소문자 구분 없이 유일하게 저장하려고 컬럼에 `COLLATE NOCASE`를 붙였다면 충돌 대상도 그 컬럼을 그대로 따릅니다. 아래 두 번째 문장은 대소문자만 다른 `hana@example.com`인데도 id 1과 충돌해 이름을 갱신합니다.

```sql
CREATE TABLE accounts (
  id    INTEGER PRIMARY KEY,
  email TEXT NOT NULL COLLATE NOCASE UNIQUE,
  name  TEXT NOT NULL
);
INSERT INTO accounts(email, name) VALUES ('Hana@example.com', '김하늘');
INSERT INTO accounts(email, name) VALUES ('hana@example.com', '김하늘(갱신)')
ON CONFLICT(email) DO UPDATE SET name = excluded.name
RETURNING id, email, name;
```

```text
id|email|name
1|Hana@example.com|김하늘(갱신)
```

`COLLATE NOCASE`가 컬럼이 아니라 인덱스에만 붙어 있어도 `ON CONFLICT(email)`만으로 그 인덱스를 찾습니다. 아래처럼 `ON CONFLICT(email COLLATE NOCASE)`라고 콜레이션을 함께 적어도 똑같이 동작합니다.

```sql
CREATE TABLE accounts2 (id INTEGER PRIMARY KEY, email TEXT NOT NULL, name TEXT NOT NULL);
CREATE UNIQUE INDEX ux_accounts2_email ON accounts2(email COLLATE NOCASE);
INSERT INTO accounts2(email, name) VALUES ('Hana@example.com', '김하늘');
INSERT INTO accounts2(email, name) VALUES ('hana@example.com', '김하늘(갱신)')
ON CONFLICT(email COLLATE NOCASE) DO UPDATE SET name = excluded.name
RETURNING id, email, name;
```

```text
id|email|name
1|Hana@example.com|김하늘(갱신)
```

### 7.6 여러 개의 ON CONFLICT 절 (3.35 이상)

테이블에 유니크 제약이 여러 개 있으면 `ON CONFLICT` 절을 여러 개 나열할 수 있습니다. 절은 **적혀 있는 순서대로** 검사되고, 한 행에 대해서는 **가장 먼저 맞는 절 하나만** 실행됩니다. 마지막 절에서만 충돌 대상을 생략할 수 있고, 생략한 절은 앞의 절들이 다루지 않은 나머지 유니크 충돌을 모두 받습니다.

`email`과 `handle`이 각각 유니크한 연락처 테이블로 확인합니다.

```sql
CREATE TABLE contacts (
  id         INTEGER PRIMARY KEY,
  email      TEXT NOT NULL UNIQUE,
  handle     TEXT NOT NULL UNIQUE,
  name       TEXT NOT NULL,
  updated_at TEXT NOT NULL
);
INSERT INTO contacts(email, handle, name, updated_at) VALUES
  ('hana@example.com', '@hana', '김하늘', '2027-01-01'),
  ('bada@example.com', '@bada', '이바다', '2027-01-01'),
  ('sori@example.com', '@sori', '박소리', '2027-01-01');

-- 1) email이 겹치면 첫 번째 절이 실행된다
INSERT INTO contacts(email, handle, name, updated_at)
VALUES ('hana@example.com', '@hana_k', '김하늘', '2027-01-02')
ON CONFLICT(email) DO UPDATE SET
  handle = excluded.handle, name = excluded.name, updated_at = excluded.updated_at
ON CONFLICT(handle) DO UPDATE SET
  email = excluded.email, name = excluded.name, updated_at = excluded.updated_at
RETURNING id, email, handle, name;

-- 2) email은 새 값이지만 handle이 겹치면 두 번째 절이 실행된다
INSERT INTO contacts(email, handle, name, updated_at)
VALUES ('bada2@example.com', '@bada', '이바다', '2027-01-03')
ON CONFLICT(email) DO UPDATE SET
  name = excluded.name, updated_at = excluded.updated_at
ON CONFLICT(handle) DO UPDATE SET
  email = excluded.email, name = excluded.name, updated_at = excluded.updated_at
RETURNING id, email, handle, name;
```

```text
id|email|handle|name
1|hana@example.com|@hana_k|김하늘
id|email|handle|name
2|bada2@example.com|@bada|이바다
```

첫 문장은 email 충돌로 첫 절이, 두 번째 문장은 handle 충돌로 둘째 절이 실행됐습니다.

여기서 흔히 겪는 함정이 있습니다. **첫 번째 절의 UPDATE가 다른 유니크 제약을 건드려 충돌하면** 다음 절로 넘어가지 않고 오류로 끝납니다. `ON CONFLICT DO UPDATE`의 충돌 해소 알고리즘이 항상 ABORT이기 때문입니다. 아래는 `hana@example.com`(첫 절 매칭)의 handle을 이미 `@bada`가 쓰는 값으로 바꾸려는 시도입니다.

```sql
INSERT INTO contacts(email, handle, name, updated_at)
VALUES ('hana@example.com', '@bada', '충돌 테스트', '2027-01-04')
ON CONFLICT(email) DO UPDATE SET
  handle = excluded.handle, name = excluded.name, updated_at = excluded.updated_at
ON CONFLICT(handle) DO UPDATE SET
  email = excluded.email, name = excluded.name, updated_at = excluded.updated_at;
```

```text
Runtime error near line 1: UNIQUE constraint failed: contacts.handle (19)
```

두 번째 절이 처리해 줄 것이라 기대하면 안 됩니다. 두 유니크 컬럼을 한 문장에서 서로 엇갈리게 바꾸는 작업은 별도 순서(예: 임시 값으로 먼저 비우기)나 트랜잭션 안의 개별 UPDATE로 풀어야 합니다.

### 7.7 충돌 대상을 생략한 DO UPDATE (3.35 이상)

3.35.0부터는 `ON CONFLICT DO UPDATE SET ...`처럼 충돌 대상을 생략한 DO UPDATE도 허용됩니다. 이 경우 어떤 유니크 제약과 충돌하든 DO UPDATE가 실행됩니다(앞에 대상이 있는 절이 있으면 그 절에 걸리지 않은 충돌에 한해).

```sql
INSERT INTO contacts(email, handle, name, updated_at)
VALUES ('sori@example.com', '@sori_2', '박소리', '2027-01-05')
ON CONFLICT DO UPDATE SET
  handle = excluded.handle, name = excluded.name, updated_at = excluded.updated_at
RETURNING id, email, handle, name;
```

```text
id|email|handle|name
3|sori@example.com|@sori_2|박소리
```

`ON CONFLICT` 절이 여러 개일 때 대상 없는 절은 **마지막에만** 둘 수 있습니다. 중간 절에서 대상을 빼면 문법 오류입니다.

### 7.8 맞지 않는 충돌 대상: 오류로 배우기

유니크가 아닌 컬럼(`name`)을 충돌 대상으로 쓰면 준비 단계에서 바로 오류가 납니다.

```sql
INSERT INTO products(sku, name, price, stock) VALUES ('A-900', '이름 충돌', 1000, 1)
ON CONFLICT(name) DO UPDATE SET price = excluded.price;
```

```text
Parse error near line 1: ON CONFLICT clause does not match any PRIMARY KEY or UNIQUE constraint
```

같은 컬럼을 두 번 적거나(`ON CONFLICT(sku, sku)`), 없는 컬럼을 적어도 실패합니다.

```sql
INSERT INTO products(sku, name, price, stock) VALUES ('A-900', '중복 컬럼', 1000, 1)
ON CONFLICT(sku, sku) DO NOTHING;
```

```text
Parse error near line 1: ON CONFLICT clause does not match any PRIMARY KEY or UNIQUE constraint
```

```sql
INSERT INTO products(sku, name, price, stock) VALUES ('A-900', '없는 컬럼', 1000, 1)
ON CONFLICT(nope) DO NOTHING;
```

```text
Parse error near line 1: no such column: nope
  S ('A-900', '없는 컬럼', 1000, 1) ON CONFLICT(nope) DO NOTHING;
                                      error here ---^
```

### 7.9 충돌 대상이 아닌 다른 유니크 제약과 충돌하면

`ON CONFLICT(code)`를 적어 두어도, 그 절은 **code 충돌만** 다룹니다. 아래처럼 `code`는 새 값이지만 `owner`가 기존 행과 겹치면 충돌 대상이 `code`뿐인 문장은 그 충돌을 처리하지 못하고 오류로 끝납니다.

```sql
CREATE TABLE coupons (code TEXT UNIQUE, owner TEXT UNIQUE, discount INTEGER);
INSERT INTO coupons VALUES ('WELCOME', 'hana', 10);
```

```sql
INSERT INTO coupons(code, owner, discount) VALUES ('SPRING', 'hana', 15) ON CONFLICT(code) DO UPDATE SET discount = excluded.discount;
```

```text
Runtime error near line 1: UNIQUE constraint failed: coupons.owner (19)
```

`owner` 충돌도 처리하려면 `ON CONFLICT(owner) DO UPDATE ...` 절을 추가하거나, 마지막 절을 대상 없는 `ON CONFLICT DO UPDATE ...`로 두면 됩니다.

## 8. INSERT ... SELECT와 ON CONFLICT: WHERE true가 필요한 이유

다른 테이블에서 읽어 UPSERT하는 배치가 실무에서 가장 많이 쓰입니다. 이때 `SELECT` 문 뒤에 바로 `ON CONFLICT`를 붙이면 SQLite 파서가 `ON`을 JOIN의 `ON`으로 해석하려다 혼동합니다. 공식 문서가 안내하는 해법은 **SELECT 문에 `WHERE` 절을 하나 두는 것**(내용이 없으면 `WHERE true`)입니다.

준비 테이블 `incoming_stock`에 새 재고 데이터가 들어왔다고 가정합니다.

```sql
CREATE TABLE incoming_stock (sku TEXT, name TEXT, price INTEGER, qty INTEGER);
INSERT INTO incoming_stock VALUES
  ('A-200', '무선 마우스', 31000, 5),
  ('A-600', '저소음 스위치 세트', 11500, 2),
  ('A-700', '데스크 매트', 18000, 9);
```

먼저 잘못된 모습입니다.

```sql
INSERT INTO products(sku, name, price, stock, updated_at)
SELECT sku, name, price, qty, '2027-01-02 13:00' FROM incoming_stock
ON CONFLICT(sku) DO UPDATE SET
  name = excluded.name, price = excluded.price,
  stock = products.stock + excluded.stock, updated_at = excluded.updated_at;
```

```text
Parse error near line 1: near "DO": syntax error
  01-02 13:00' FROM incoming_stock ON CONFLICT(sku) DO UPDATE SET   name = exclu
                                      error here ---^
```

`WHERE true`를 넣으면 정상 동작합니다.

```sql
INSERT INTO products(sku, name, price, stock, updated_at)
SELECT sku, name, price, qty, '2027-01-02 13:00' FROM incoming_stock
WHERE true
ON CONFLICT(sku) DO UPDATE SET
  name       = excluded.name,
  price      = excluded.price,
  stock      = products.stock + excluded.stock,
  updated_at = excluded.updated_at
RETURNING id, sku, price, stock;
```

```text
id|sku|price|stock
2|A-200|31000|40
21|A-600|11500|8
24|A-700|18000|9
```

`A-200`은 기존 35에 5가 더해져 40, 가격은 31000으로 바뀌었고, `A-600`은 기존 6에 2가 더해져 8, `A-700`은 새 행으로 들어왔습니다. JOIN을 섞은 `INSERT ... SELECT ... FROM a JOIN b ON a.id = b.id`에서도 마찬가지입니다. `ON a.id = b.id` 뒤에 `WHERE true`를 한 번 더 두면 `ON CONFLICT`와 헷갈리지 않습니다.

```sql
SELECT id, sku, price, stock FROM products WHERE sku IN ('A-200', 'A-600', 'A-700') ORDER BY sku;
```

```text
id|sku|price|stock
2|A-200|31000|40
21|A-600|11500|8
24|A-700|18000|9
```

### SELECT 안에서 같은 키가 두 번 나오면

`incoming_stock`에 같은 `sku`가 두 행 있으면 어떻게 될까요? VALUES 목록과 마찬가지로 **앞 행이 먼저 삽입/갱신되고, 뒤 행이 그 행과 충돌해 다시 DO UPDATE**됩니다. 그래서 "누적" 식(`stock = products.stock + excluded.stock`)이면 두 행의 수량이 모두 더해집니다.

```sql
CREATE TABLE incoming_dup (sku TEXT, name TEXT, price INTEGER, qty INTEGER);
INSERT INTO incoming_dup VALUES
  ('A-700', '데스크 매트', 18000, 2),
  ('A-700', '데스크 매트', 18000, 3);

INSERT INTO products(sku, name, price, stock, updated_at)
SELECT sku, name, price, qty, '2027-01-02 13:30' FROM incoming_dup
WHERE true
ON CONFLICT(sku) DO UPDATE SET
  stock = products.stock + excluded.stock
RETURNING id, sku, stock;
```

```text
id|sku|stock
24|A-700|11
24|A-700|14
```

`A-700`은 이전 9에서 시작해 첫 번째 행에서 9+2=11, 두 번째 행에서 11+3=14가 됐습니다. RETURNING 결과에는 같은 id 24로 두 행(11, 14)이 나옵니다. 같은 배치 안의 중복을 먼저 합쳐 두면 왕복을 줄일 수 있습니다.

## 9. INSERT OR REPLACE가 위험한 이유

`INSERT OR REPLACE`(또는 `REPLACE INTO`)는 이름과 달리 **기존 행을 UPDATE하는 것이 아니라 DELETE한 뒤 새로 INSERT**합니다. SQLite 공식 문서도 REPLACE가 유니크·기본 키 충돌 시 기존 행을 삭제하고 새 행을 넣는다고 설명합니다. 그래서 다음이 한꺼번에 일어납니다.

- 행 id(rowid)가 새로 발급됩니다.
- INSERT 목록에 없는 컬럼은 기본값으로 초기화됩니다.
- `ON DELETE CASCADE` 외래키가 걸린 자식 행이 함께 삭제됩니다.
- DELETE 트리거는 `PRAGMA recursive_triggers`가 켜져 있을 때만 발동합니다(기본은 꺼짐).
- `AUTOINCREMENT` 번호를 새로 소비합니다.

### 실험: 고객 1명과 주문 2건, 그리고 감사 로그

`customers`(포인트 보유), `orders`(고객 삭제 시 `ON DELETE CASCADE`), `audit`(고객 삭제 AFTER 트리거가 기록)을 만들고 한 고객의 이메일을 같은 값으로 `INSERT OR REPLACE` 해 봅니다. 의도는 "이름과 포인트를 새 값으로"였습니다.

```sql
PRAGMA foreign_keys = ON;
CREATE TABLE customers (
  id     INTEGER PRIMARY KEY AUTOINCREMENT,
  email  TEXT NOT NULL UNIQUE,
  name   TEXT NOT NULL,
  points INTEGER NOT NULL DEFAULT 0
);
CREATE TABLE orders (
  id          INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
  amount      INTEGER NOT NULL
);
CREATE TABLE audit (id INTEGER PRIMARY KEY AUTOINCREMENT, action TEXT, detail TEXT);
CREATE TRIGGER customers_after_delete AFTER DELETE ON customers
BEGIN
  INSERT INTO audit(action, detail) VALUES ('delete', old.email);
END;

INSERT INTO customers(email, name, points) VALUES ('hana@example.com', '김하늘', 1200);
INSERT INTO orders(customer_id, amount) VALUES (1, 39000), (1, 52000);

SELECT id, email, name, points FROM customers;
SELECT id, customer_id, amount FROM orders;
```

```text
id|email|name|points
1|hana@example.com|김하늘|1200
id|customer_id|amount
1|1|39000
2|1|52000
```

이제 같은 이메일로 `INSERT OR REPLACE`를 실행합니다.

```sql
PRAGMA foreign_keys = ON;
INSERT OR REPLACE INTO customers(email, name, points) VALUES ('hana@example.com', '김하늘', 0);

SELECT id, email, name, points FROM customers;
SELECT count(*) AS orders_left FROM orders;
SELECT count(*) AS audit_rows FROM audit;
SELECT seq FROM sqlite_sequence WHERE name = 'customers';
```

```text
id|email|name|points
2|hana@example.com|김하늘|0
orders_left
0
audit_rows
0
seq
2
```

- 고객 id가 1에서 2로 바뀌었습니다. 이 id를 참조하던 다른 테이블·외부 시스템·URL이 모두 어긋납니다.
- 포인트 1200이 0으로 초기화됐습니다. INSERT에 0을 넣었기 때문입니다.
- 주문 2건이 사라졌습니다(`orders_left` 0). `ON DELETE CASCADE`가 REPLACE의 삭제에 반응한 것입니다.
- `audit_rows`가 0입니다. 기본 설정(`recursive_triggers = 0`)에서는 REPLACE가 만든 DELETE에 AFTER DELETE 트리거가 발동하지 않습니다.
- `sqlite_sequence`가 2로 올라갔습니다.

`PRAGMA recursive_triggers = ON`으로 켜면 감사 로그는 남습니다. 하지만 그때도 행 id 변경과 자식 삭제는 그대로입니다.

```sql
PRAGMA foreign_keys = ON;
PRAGMA recursive_triggers = ON;
INSERT OR REPLACE INTO customers(email, name, points) VALUES ('hana@example.com', '김하늘', 500);

SELECT id, email, points FROM customers;
SELECT action, detail FROM audit;
```

```text
id|email|points
3|hana@example.com|500
action|detail
delete|hana@example.com
```

### 같은 일을 UPSERT로 하면

같은 표를 다시 만들고 원래 데이터를 되돌린 뒤, 이번에는 `ON CONFLICT(email) DO UPDATE`로 실행합니다. 이번에는 `points`를 SET 목록에 일부러 넣지 않았습니다(새 값은 0이지만 기존 포인트를 지키고 싶다고 가정).

```sql
PRAGMA foreign_keys = ON;
DROP TABLE orders;
DROP TABLE customers;
DROP TABLE audit;
CREATE TABLE customers (
  id     INTEGER PRIMARY KEY AUTOINCREMENT,
  email  TEXT NOT NULL UNIQUE,
  name   TEXT NOT NULL,
  points INTEGER NOT NULL DEFAULT 0
);
CREATE TABLE orders (
  id          INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
  amount      INTEGER NOT NULL
);
INSERT INTO customers(email, name, points) VALUES ('hana@example.com', '김하늘', 1200);
INSERT INTO orders(customer_id, amount) VALUES (1, 39000), (1, 52000);

INSERT INTO customers(email, name, points) VALUES ('hana@example.com', '김하늘', 0)
ON CONFLICT(email) DO UPDATE SET name = excluded.name;

SELECT id, email, name, points FROM customers;
SELECT count(*) AS orders_left FROM orders;
```

```text
id|email|name|points
1|hana@example.com|김하늘|1200
orders_left
2
```

id 1 그대로, 포인트 1200 그대로, 주문 2건 그대로입니다. 이것이 `INSERT OR REPLACE`와 UPSERT의 결정적 차이입니다.

### 외래키가 NO ACTION이면 반대로 실패한다

자식 테이블이 `ON DELETE CASCADE`가 아니라 기본값(`NO ACTION`)이고 `PRAGMA foreign_keys = ON`이면, REPLACE는 자식을 지우지도 못한 채 외래키 오류로 실패합니다.

```sql
PRAGMA foreign_keys = ON;
CREATE TABLE authors (id INTEGER PRIMARY KEY, name TEXT NOT NULL UNIQUE);
CREATE TABLE books (
  id        INTEGER PRIMARY KEY,
  author_id INTEGER NOT NULL REFERENCES authors(id),
  title     TEXT NOT NULL
);
INSERT INTO authors(name) VALUES ('김하늘');
INSERT INTO books(author_id, title) VALUES (1, 'SQLite 실전 노트');
```

```sql
PRAGMA foreign_keys = ON;
INSERT OR REPLACE INTO authors(name) VALUES ('김하늘');
```

```text
Runtime error near line 2: FOREIGN KEY constraint failed (19)
```

`PRAGMA foreign_keys = OFF`(기본값)면 REPLACE가 성공하는 대신, 부모 id가 바뀌어 자식이 존재하지 않는 id를 가리키는 **고아 행**이 남습니다.

```sql
PRAGMA foreign_keys = OFF;
INSERT OR REPLACE INTO authors(name) VALUES ('김하늘');

SELECT id, name FROM authors;
SELECT author_id, title FROM books;
PRAGMA foreign_key_check;
```

```text
id|name
2|김하늘
author_id|title
1|SQLite 실전 노트
table|rowid|parent|fkid
books|1|authors|0
```

`PRAGMA foreign_key_check`가 `books`의 1번 행이 `authors`를 가리키는데 깨져 있다고 보고합니다. 반면 같은 상황을 UPSERT로 처리하면 id가 유지되어 고아가 생기지 않습니다.

```sql
DROP TABLE books;
DROP TABLE authors;
CREATE TABLE authors (id INTEGER PRIMARY KEY, name TEXT NOT NULL UNIQUE);
CREATE TABLE books (
  id        INTEGER PRIMARY KEY,
  author_id INTEGER NOT NULL REFERENCES authors(id),
  title     TEXT NOT NULL
);
INSERT INTO authors(name) VALUES ('김하늘');
INSERT INTO books(author_id, title) VALUES (1, 'SQLite 실전 노트');

PRAGMA foreign_keys = ON;
INSERT INTO authors(name) VALUES ('김하늘')
ON CONFLICT(name) DO UPDATE SET name = name;

SELECT id, name FROM authors;
SELECT author_id, title FROM books;
PRAGMA foreign_key_check;
```

```text
id|name
1|김하늘
author_id|title
1|SQLite 실전 노트
```

`DO UPDATE SET name = name`처럼 기존 컬럼을 그대로 대입하는 것도 문법상 유효합니다. "바뀐 게 없으면 아무것도 하지 않는다"는 뜻의 UPDATE가 됩니다.

### INSERT OR REPLACE와 UPSERT 비교표

| 항목 | `INSERT OR REPLACE` | `ON CONFLICT ... DO UPDATE` |
|---|---|---|
| 내부 동작 | 기존 행 DELETE 후 INSERT | 기존 행 UPDATE |
| 행 id(rowid) | 새로 발급 | 유지 |
| INSERT 목록에 없는 컬럼 | 기본값으로 초기화 | 그대로 유지(=SET하지 않은 컬럼) |
| ON DELETE CASCADE 자식 | 함께 삭제 | 영향 없음 |
| NO ACTION 자식(외래키 ON) | 오류 | 영향 없음 |
| DELETE 트리거 | `recursive_triggers=ON`일 때만 발동 | 발동하지 않음 |
| UPDATE 트리거 | 발동하지 않음 | 발동함(DO UPDATE가 실제 실행될 때) |
| AUTOINCREMENT 번호 | 삭제 후 새 번호를 발급하고 행 id도 바뀜 | INSERT 시도마다 번호를 소비할 수 있지만(DO UPDATE·DO NOTHING 포함) 행 id는 유지 |
| 갱신 조건 | 불가 | `WHERE`로 가능 |
| RETURNING | 삽입한 새 행 | 갱신된 기존 행 |

이 비교를 보고 나면 `INSERT OR REPLACE`를 쓸 이유는 거의 없습니다. 자식·트리거·외래키·자동 증가가 전혀 없고 "행을 통째로 새 값으로 갈아끼우는" 캐시 성격의 테이블이 아니라면, UPSERT를 쓰는 것이 안전합니다.

## 10. 트리거와 UPSERT: BEFORE INSERT는 DO UPDATE에서도 발동한다

트리거를 써 두면 UPSERT가 어느 분기로 가느냐에 따라 어떤 트리거가 발동하는지가 달라집니다. 이 동작은 문서만 보고 짐작하기 어려워서 직접 세어 봤습니다.

```sql
CREATE TABLE change_log (id INTEGER PRIMARY KEY AUTOINCREMENT, msg TEXT);
CREATE TABLE items (k TEXT PRIMARY KEY, v INTEGER);

CREATE TRIGGER items_before_insert BEFORE INSERT ON items
BEGIN
  INSERT INTO change_log(msg) VALUES ('BEFORE INSERT ' || NEW.k || '=' || NEW.v);
END;
CREATE TRIGGER items_after_insert AFTER INSERT ON items
BEGIN
  INSERT INTO change_log(msg) VALUES ('AFTER INSERT ' || NEW.k || '=' || NEW.v);
END;
CREATE TRIGGER items_before_update BEFORE UPDATE ON items
BEGIN
  INSERT INTO change_log(msg) VALUES ('BEFORE UPDATE ' || OLD.k || ' ' || OLD.v || '->' || NEW.v);
END;
CREATE TRIGGER items_after_update AFTER UPDATE ON items
BEGIN
  INSERT INTO change_log(msg) VALUES ('AFTER UPDATE ' || NEW.k || '=' || NEW.v);
END;
```

### 분기 1: 새 행으로 삽입될 때

```sql
INSERT INTO items(k, v) VALUES ('a', 1) ON CONFLICT(k) DO UPDATE SET v = excluded.v;
SELECT msg FROM change_log ORDER BY id;
```

```text
msg
BEFORE INSERT a=1
AFTER INSERT a=1
```

`BEFORE INSERT`, `AFTER INSERT`가 평소처럼 발동했습니다.

### 분기 2: 충돌해서 DO UPDATE가 실행될 때

```sql
DELETE FROM change_log;
INSERT INTO items(k, v) VALUES ('a', 2) ON CONFLICT(k) DO UPDATE SET v = excluded.v;
SELECT msg FROM change_log ORDER BY id;
```

```text
msg
BEFORE INSERT a=2
BEFORE UPDATE a 1->2
AFTER UPDATE a=2
```

`BEFORE INSERT`(새 값 a=2로!), `BEFORE UPDATE`, `AFTER UPDATE`가 발동했고 `AFTER INSERT`는 발동하지 않았습니다. INSERT 시도를 시작한 뒤 충돌을 발견해 UPDATE로 방향을 바꾸기 때문에, **BEFORE INSERT 트리거는 UPDATE 분기에서도 실행**됩니다. `AFTER INSERT`만 실제 삽입에 발동합니다.

### 분기 3: DO NOTHING으로 건너뛸 때

```sql
DELETE FROM change_log;
INSERT INTO items(k, v) VALUES ('a', 3) ON CONFLICT(k) DO NOTHING;
SELECT msg FROM change_log ORDER BY id;
```

```text
msg
BEFORE INSERT a=3
```

`BEFORE INSERT`만 발동했습니다. AFTER 트리거는 없습니다.

### 분기 4: DO UPDATE의 WHERE가 거짓일 때

```sql
DELETE FROM change_log;
INSERT INTO items(k, v) VALUES ('a', 2) ON CONFLICT(k) DO UPDATE SET v = excluded.v WHERE excluded.v > items.v;
SELECT count(*) AS log_rows FROM change_log;
```

```text
log_rows
1
```

이때도 `BEFORE INSERT` 한 줄만 남습니다. WHERE가 거짓이면 UPDATE 단계로 넘어가지 않으므로 `BEFORE UPDATE`/`AFTER UPDATE`가 발동하지 않습니다.

| 분기 | BEFORE INSERT | AFTER INSERT | BEFORE UPDATE | AFTER UPDATE |
|---|---|---|---|---|
| 새 행 삽입 | 발동 | 발동 | - | - |
| DO UPDATE 실행 | 발동 | - | 발동 | 발동 |
| DO UPDATE, WHERE 거짓 | 발동 | - | - | - |
| DO NOTHING(충돌) | 발동 | - | - | - |

감사(audit) 트리거를 BEFORE INSERT에 달아 두면 갱신할 때도 로그가 찍혀 "삽입 로그"가 부풀어 오릅니다. 반대로 AFTER INSERT에만 달면 갱신은 기록되지 않습니다. INSERT와 UPDATE 트리거를 역할에 맞게 나누고, BEFORE INSERT 트리거는 부수 효과보다 값 보정 용도로 쓰는 편이 안전합니다. 참고로 SQLite FTS5 외부 콘텐츠 테이블을 `INSERT OR REPLACE`로 갱신하면 DELETE 트리거가 불리지 않아 색인이 깨지는 문제도 있는데, 이 대안으로도 UPSERT가 자주 언급됩니다([SQLite FTS5 전문 검색](/database/sqlite-fts5-full-text-search-guide/) 글 참고).

## 11. 실전 예제: 설정 저장과 조회수 카운터

기본기가 익혔으니 실제로 자주 쓰는 두 가지 패턴을 봅니다.

### 설정 값: 최신 값으로 덮어쓰기 + 같으면 쓰지 않기

`key`가 기본 키인 설정 테이블은 전형적인 UPSERT 대상입니다. 값이 바뀌지 않았을 때 `updated_at`을 불필요하게 갱신하지 않으려면 `WHERE settings.value <> excluded.value`를 붙입니다.

```sql
CREATE TABLE settings (
  key        TEXT PRIMARY KEY,
  value      TEXT NOT NULL,
  updated_at TEXT NOT NULL
);

INSERT INTO settings(key, value, updated_at) VALUES ('site.title', 'IT 노트', '2027-01-01 09:00')
ON CONFLICT(key) DO UPDATE SET value = excluded.value, updated_at = excluded.updated_at
RETURNING key, value, updated_at;

INSERT INTO settings(key, value, updated_at) VALUES ('site.title', 'IT 노트 2호점', '2027-01-02 09:00')
ON CONFLICT(key) DO UPDATE SET value = excluded.value, updated_at = excluded.updated_at
RETURNING key, value, updated_at;

INSERT INTO settings(key, value, updated_at) VALUES ('site.title', 'IT 노트 2호점', '2027-01-03 09:00')
ON CONFLICT(key) DO UPDATE SET value = excluded.value, updated_at = excluded.updated_at
WHERE settings.value <> excluded.value;

SELECT changes() AS changes, key, value, updated_at FROM settings;
```

```text
key|value|updated_at
site.title|IT 노트|2027-01-01 09:00
key|value|updated_at
site.title|IT 노트 2호점|2027-01-02 09:00
changes|key|value|updated_at
0|site.title|IT 노트 2호점|2027-01-02 09:00
```

첫 문장은 새 키라 삽입, 두 번째는 값이 달라 갱신, 세 번째는 값이 같아 WHERE가 거짓이 되어 `changes()` 0이며 `updated_at`도 `'2027-01-02 09:00'` 그대로입니다.

### 조회수 카운터: stock = stock + 1 패턴

`/database/sqlite-upsert/` 경로의 조회수를 셉니다. 페이지를 열 때마다 `views`는 1씩 증가합니다.

```sql
CREATE TABLE page_views (path TEXT PRIMARY KEY, views INTEGER NOT NULL DEFAULT 0);

INSERT INTO page_views(path, views) VALUES ('/database/sqlite-upsert/', 1)
ON CONFLICT(path) DO UPDATE SET views = views + 1
RETURNING path, views;

INSERT INTO page_views(path, views) VALUES ('/database/sqlite-upsert/', 1)
ON CONFLICT(path) DO UPDATE SET views = views + 1
RETURNING path, views;

INSERT INTO page_views(path, views) VALUES ('/database/sqlite-upsert/', 1)
ON CONFLICT(path) DO UPDATE SET views = views + 1
RETURNING path, views;
```

```text
path|views
/database/sqlite-upsert/|1
path|views
/database/sqlite-upsert/|2
path|views
/database/sqlite-upsert/|3
```

첫 호출이 1, 이후 2, 3으로 쌓입니다. 이 패턴이 UPSERT의 교과서적인 예시입니다. `views`가 NULL을 허용한다면 `views = COALESCE(views, 0) + 1`로 시작값을 보정해 줄 수 있습니다.

### 날짜 + 경로 복합 키로 일별 집계

같은 패턴을 `PRIMARY KEY (day, path)`로 확장하면 일별 집계도 됩니다.

```sql
CREATE TABLE daily_hits (
  day  TEXT NOT NULL,
  path TEXT NOT NULL,
  hits INTEGER NOT NULL DEFAULT 0,
  PRIMARY KEY (day, path)
);

INSERT INTO daily_hits(day, path, hits) VALUES ('2027-01-02', '/database/sqlite-upsert/', 1)
ON CONFLICT(day, path) DO UPDATE SET hits = hits + 1
RETURNING day, path, hits;
```

```text
day|path|hits
2027-01-02|/database/sqlite-upsert/|1
```

## 12. 파이썬 sqlite3에서 UPSERT 쓰기

파이썬 내장 `sqlite3`는 SQL을 그대로 전달하므로 `ON CONFLICT` 문장을 그대로 쓰면 됩니다. 다만 `executemany()`와 `RETURNING`의 조합은 주의할 점이 있습니다. 아래는 Python 3.12.16 + SQLite 3.46.1에서 실행한 결과입니다.

### executemany로 배치 누적 upsert

```python
import sqlite3

con = sqlite3.connect("app.db")
con.execute("DROP TABLE IF EXISTS stocks")
con.execute(
    """
    CREATE TABLE stocks (
      sku   TEXT PRIMARY KEY,
      name  TEXT NOT NULL,
      stock INTEGER NOT NULL DEFAULT 0
    )
    """
)
con.execute("INSERT INTO stocks(sku, name, stock) VALUES ('A-100', '기계식 키보드', 10)")
con.commit()
con.close()
```

```python
import sqlite3

con = sqlite3.connect("app.db")
rows = [
    ("A-100", "기계식 키보드", 5),
    ("A-200", "무선 마우스", 12),
    ("A-300", "USB-C 허브", 3),
]
sql = """
INSERT INTO stocks(sku, name, stock) VALUES (?, ?, ?)
ON CONFLICT(sku) DO UPDATE SET stock = stocks.stock + excluded.stock
"""
cur = con.executemany(sql, rows)
print("rowcount:", cur.rowcount)
print("lastrowid:", cur.lastrowid)
con.commit()
for sku, name, stock in con.execute("SELECT sku, name, stock FROM stocks ORDER BY sku"):
    print(f"{sku} {name} {stock}")
con.close()
```

```text
rowcount: 3
lastrowid: None
A-100 기계식 키보드 15
A-200 무선 마우스 12
A-300 USB-C 허브 3
```

`rowcount`는 처리한 행 수(3)를 돌려주고, `executemany()` 뒤의 `lastrowid`는 `None`입니다. `A-100`은 10+5=15, `A-200`·`A-300`은 새로 삽입됐습니다.

### RETURNING은 execute()로 받고, executemany()에는 붙이지 않기

단일 행은 `execute(...).fetchall()`이나 `fetchone()`으로 RETURNING 결과를 받을 수 있습니다. 반면 `executemany()`에 RETURNING을 붙이면 결과를 받을 수 없고, Python 3.12.16에서는 `InterfaceError`가 납니다.

```python
import sqlite3

con = sqlite3.connect("app.db")
cur = con.execute(
    "INSERT INTO stocks(sku, name, stock) VALUES (?, ?, ?) "
    "ON CONFLICT(sku) DO UPDATE SET stock = excluded.stock "
    "RETURNING sku, stock",
    ("A-100", "기계식 키보드", 20),
)
print("RETURNING:", cur.fetchall())

try:
    con.executemany(
        "INSERT INTO stocks(sku, name, stock) VALUES (?, ?, ?) "
        "ON CONFLICT(sku) DO UPDATE SET stock = excluded.stock RETURNING sku, stock",
        [("A-200", "무선 마우스", 1), ("A-300", "USB-C 허브", 1)],
    ).fetchall()
except Exception as e:
    print("executemany + RETURNING:", type(e).__name__, e)
con.commit()
con.close()
```

```text
RETURNING: [('A-100', 20)]
executemany + RETURNING: InterfaceError bad parameter or other API misuse
```

많은 행을 넣고 바뀐 값이 필요 없다면 RETURNING 없이 `executemany()`를 쓰고, 행마다 결과가 필요하면 `execute()`를 반복 호출하거나 RETURNING 없이 넣은 뒤 따로 `SELECT`하는 편이 단순합니다.

### DO NOTHING이면 RETURNING은 빈 목록

```python
import sqlite3

con = sqlite3.connect("app.db")
rows = con.execute(
    "INSERT INTO stocks(sku, name, stock) VALUES (?, ?, ?) "
    "ON CONFLICT(sku) DO NOTHING RETURNING sku, stock",
    ("A-100", "기계식 키보드", 999),
).fetchall()
print("rows:", rows)
con.commit()
con.close()
```

```text
rows: []
```

`rows: []`가 돌아옵니다. "RETURNING 결과가 비었으면 충돌해서 건너뛰었다"고 판단할 수 있지만, WHERE로 UPDATE가 건너뛰어진 경우에도 빈 결과가 나오므로 구분이 필요하면 별도 표시를 두는 편이 좋습니다.

### 트랜잭션으로 묶기

파이썬 `sqlite3`는 기본적으로 DML 전에 암묵적 트랜잭션을 시작합니다. `executemany()` 여러 번을 한 번에 커밋하려면 `with con:` 블록을 쓰거나 `con.commit()`을 한 번만 호출하면 됩니다. 반대로 배치 중간에 예외가 났을 때 전체를 되돌리고 싶다면 `with con:`이 편합니다.

```python
import sqlite3

con = sqlite3.connect("app.db")
with con:
    con.executemany(
        "INSERT INTO stocks(sku, name, stock) VALUES (?, ?, ?) "
        "ON CONFLICT(sku) DO UPDATE SET stock = stocks.stock + excluded.stock",
        [("A-100", "기계식 키보드", 1), ("A-200", "무선 마우스", 1)],
    )
for sku, stock in con.execute("SELECT sku, stock FROM stocks WHERE sku IN ('A-100', 'A-200') ORDER BY sku"):
    print(sku, stock)
con.close()
```

```text
A-100 21
A-200 2
```

## 13. 성능과 동시성을 위한 팁

1. **여러 UPSERT는 한 트랜잭션으로 묶으세요.** SQLite는 문장마다 자동 커밋하므로 1,000번 따로 실행하면 1,000번 디스크 동기화가 일어납니다. `BEGIN;` ... `COMMIT;` 또는 `BEGIN IMMEDIATE;`로 묶으면 훨씬 빠릅니다.

```sql
BEGIN IMMEDIATE;
INSERT INTO page_views(path, views) VALUES ('/database/sql-index/', 1) ON CONFLICT(path) DO UPDATE SET views = views + 1;
INSERT INTO page_views(path, views) VALUES ('/database/sqlite-wal/', 1) ON CONFLICT(path) DO UPDATE SET views = views + 1;
INSERT INTO page_views(path, views) VALUES ('/database/sql-index/', 1) ON CONFLICT(path) DO UPDATE SET views = views + 1;
COMMIT;

SELECT path, views FROM page_views WHERE path IN ('/database/sql-index/', '/database/sqlite-wal/') ORDER BY path;
```

```text
path|views
/database/sql-index/|2
/database/sqlite-wal/|1
```

트랜잭션 안에서 `/database/sql-index/`는 두 번 upsert되어 2, `/database/sqlite-wal/`은 한 번 들어가 1이 됐고 두 행 모두 커밋으로 반영됐습니다.

2. **파이썬에서는 `executemany()` + 한 번의 커밋**이 가장 간단합니다(12절). 행마다 RETURNING이 필요 없으면 `executemany()`가 문장 준비·실행을 한 번에 처리합니다.
3. **같은 값을 다시 쓰지 않도록 `WHERE`를 활용하세요.** 설정 값 예제처럼 "값이 바뀐 경우에만 UPDATE"하면 불필요한 페이지 쓰기와 트리거 발동을 줄입니다.
4. **동시 쓰기가 많다면 WAL과 busy timeout을 함께 보세요.** UPSERT 자체는 유니크 인덱스 조회 한 번으로 처리되지만, 다른 연결이 쓰기 트랜잭션을 잡고 있으면 `database is locked`를 만날 수 있습니다. `PRAGMA journal_mode=WAL;`과 `PRAGMA busy_timeout=5000;`은 [SQLite 데이터베이스 잠김과 WAL](/database/sqlite-database-is-locked-wal-guide/) 글에서 자세히 다뤘습니다.
5. **인덱스는 유니크 제약과 같은 컬럼을 봅니다.** 충돌 대상이 인덱스와 어긋나면 UPSERT는 오류가 나고, 대상이 맞으면 SQLite는 유니크 인덱스로 기존 행을 찾습니다. 인덱스 설계와 실행 계획은 [SQL 인덱스 설계와 실행 계획](/database/sql-index-design-explain-guide/)을 참고하세요.
6. **`AUTOINCREMENT`의 번호 구멍을 허용하세요.** 3절에서 확인했듯 UPSERT는 DO UPDATE/DO NOTHING에서도 번호를 소비할 수 있습니다. id가 연속이어야 한다는 요구가 없다면 `INTEGER PRIMARY KEY`(AUTOINCREMENT 없이)면 충분한 경우가 많습니다.

## 14. PostgreSQL의 ON CONFLICT와 비교

SQLite의 UPSERT는 PostgreSQL 구문을 따르되 몇 가지를 일반화한 것입니다. 다른 DB에서 SQLite로, 또는 반대로 옮길 때 참고할 차이만 정리합니다.

| 항목 | SQLite | PostgreSQL |
|---|---|---|
| 기본 구문 | `ON CONFLICT (키) DO UPDATE SET ... excluded.컬럼` | 동일 |
| `ON CONFLICT DO NOTHING` | 지원 | 지원 |
| `RETURNING` | 3.35.0 이상 | 지원 |
| 여러 개의 `ON CONFLICT` 절 | 지원(3.35.0 이상, SQLite 확장) | 하나만 |
| 충돌 대상 없는 `DO UPDATE` | 지원(3.35.0 이상) | 불가(대상 지정 필요) |
| `INSERT OR REPLACE` / `INSERT OR IGNORE` | 있음(오래된 충돌 해소 알고리즘) | 없음(`ON CONFLICT` 사용) |
| `UPSERT` 지원 시작 | 3.24.0 (2018-06-04) | 9.5부터 |

SQLite에서 `INSERT OR REPLACE`가 동작해도 PostgreSQL로 옮긴 SQL에는 같은 문장이 없습니다. 처음부터 `ON CONFLICT`로 써 두면 이식성에도 도움이 됩니다. 참고로 SQLite 공식 문서는 UPSERT가 가상 테이블(FTS5 등)에서는 동작하지 않는다고 명시하고 있습니다.

```sql
CREATE VIRTUAL TABLE notes_fts USING fts5(body);
```

```sql
INSERT INTO notes_fts(body) VALUES ('SQLite UPSERT 정리') ON CONFLICT DO NOTHING;
```

```text
Parse error near line 1: UPSERT not implemented for virtual table "notes_fts"
```

뷰(view)에 UPSERT를 시도하는 것도 불가능합니다. 뷰에 INSERT를 쓰려면 INSTEAD OF 트리거를 따로 만들고 그 안에서 기본 테이블에 UPSERT를 실행해야 합니다.

```sql
CREATE VIEW product_view AS SELECT sku, name, price FROM products;
```

```sql
INSERT INTO product_view(sku, name, price) VALUES ('A-800', '뷰 상품', 1000) ON CONFLICT(sku) DO UPDATE SET name = excluded.name;
```

```text
Parse error near line 1: cannot modify product_view because it is a view
```

## 15. 자주 만나는 오류와 해결

모두 SQLite 3.46.1에서 실제로 재현한 메시지입니다(명령줄 도구는 보통 `Runtime error near line N:`·`Parse error near line N:` 접두사를 붙이고, 일부 실행 단계 오류는 `Error: stepping,`으로 시작합니다).

| 오류 메시지(핵심) | 원인 | 해결 |
|---|---|---|
| `ON CONFLICT clause does not match any PRIMARY KEY or UNIQUE constraint` | 충돌 대상 컬럼이 유니크 제약·유니크 인덱스와 다름. 부분 인덱스인데 WHERE를 뺐거나, 표현식 인덱스인데 식 대신 컬럼을 씀 | 7절 표대로 인덱스와 똑같이 지정. 복합 인덱스는 컬럼 순서 무관 |
| `near "DO": syntax error` | `INSERT ... SELECT`에 `WHERE`가 없어 `ON`이 JOIN의 ON으로 파싱됨 | SELECT 끝에 `WHERE true` 추가(8절) |
| `near "WHERE": syntax error` | `DO NOTHING` 뒤에 WHERE를 붙임 | DO NOTHING에는 WHERE 불가. 조건부로 건너뛰려면 `DO UPDATE ... WHERE`를 쓰고 no-op로 만듦 |
| `near ";": syntax error` | `DO UPDATE`에 `SET`이 없음 | `DO UPDATE SET 컬럼 = 값` 필수 |
| `no such column: excluded.name` | UPSERT 밖에서 `excluded` 참조 | `excluded`는 `ON CONFLICT ... DO UPDATE` 안에서만 사용 가능 |
| `no such column: nope` | SET·RETURNING·충돌 대상의 컬럼 이름 오타 | 철자 확인, 큰따옴표 필요 여부 확인 |
| `UPSERT not implemented for virtual table "notes_fts"` | 가상 테이블(FTS5 등)에 UPSERT 시도 | 일반 테이블에 UPSERT 후 색인은 트리거나 별도 문장으로 갱신 |
| `cannot modify product_view because it is a view` | 뷰를 직접 수정 | INSTEAD OF 트리거에서 기본 테이블에 UPSERT |
| `CHECK constraint failed: price >= 0 (19)` | CHECK 위반(INSERT 값 또는 DO UPDATE 결과) | UPSERT 대상이 아님. 값을 검증하거나 DO UPDATE WHERE로 막기 |
| `NOT NULL constraint failed: products.name (19)` | NOT NULL 위반 | 위와 같음. INSERT 전에 검사 |
| `FOREIGN KEY constraint failed (19)` | 외래키 위반(INSERT 값 또는 DO UPDATE 결과) | 위와 같음. `PRAGMA foreign_keys` 상태도 확인 |
| `UNIQUE constraint failed: contacts.handle (19)` | DO UPDATE가 다른 행의 유니크 값을 침범 | 7.6절처럼 엇갈리는 갱신은 순서를 나눠 별도 문장으로 |
| `UNIQUE constraint failed: coupons.owner (19)` | 충돌 대상이 아닌 다른 유니크 제약과 충돌 | `ON CONFLICT` 절을 추가하거나 충돌 대상을 모든 유니크 제약에 맞게 설계(7.9절) |

표에 적은 문법 오류를 실제로 실행해 확인합니다. 먼저 `DO NOTHING` 뒤에 `WHERE`를 붙인 경우입니다.

```sql
INSERT INTO products(sku, name, price, stock) VALUES ('A-900', 'x', 1000, 1)
ON CONFLICT(sku) DO NOTHING WHERE price > 0;
```

```text
Parse error near line 1: near "WHERE": syntax error
  A-900', 'x', 1000, 1) ON CONFLICT(sku) DO NOTHING WHERE price > 0;
                                      error here ---^
```

`DO UPDATE`에 `SET`을 빼면 이렇게 됩니다.

```sql
INSERT INTO products(sku, name, price, stock) VALUES ('A-901', 'x', 1000, 1)
ON CONFLICT(sku) DO UPDATE;
```

```text
Parse error near line 1: near ";": syntax error
  ('A-901', 'x', 1000, 1) ON CONFLICT(sku) DO UPDATE;
                                      error here ---^
```

UPSERT 밖에서 `excluded`를 참조하면 `excluded`는 일반 컬럼처럼 보이지 않습니다.

```sql
SELECT excluded.name FROM products;
```

```text
Parse error near line 1: no such column: excluded.name
  SELECT excluded.name FROM products;
         ^--- error here
```

`SET`에 없는 컬럼 이름을 쓰면 `no such column`이 납니다.

```sql
INSERT INTO products(sku, name, price, stock) VALUES ('A-902', 'x', 1000, 1)
ON CONFLICT(sku) DO UPDATE SET nope = 1;
```

```text
Parse error near line 1: no such column: nope
```

## 16. 체크리스트와 마무리

### 발행 전 점검표

- [ ] 충돌 대상은 실제 PRIMARY KEY·UNIQUE 제약·유니크 인덱스와 일치하는가 (복합 인덱스는 컬럼 순서 무관)
- [ ] 부분 유니크 인덱스면 충돌 대상에 `WHERE 조건`을 인덱스와 똑같이 적었는가
- [ ] 표현식 유니크 인덱스면 `ON CONFLICT(lower(email))`처럼 식을 그대로 적었는가
- [ ] `DO UPDATE SET`에 의도한 컬럼만 넣었는가 (빠진 컬럼에 `excluded.컬럼`을 쓰면 기본값으로 덮어씀)
- [ ] 값을 안 보낸 컬럼을 유지하려면 `COALESCE(excluded.컬럼, 기존컬럼)` 또는 SET에서 제외했는가
- [ ] 누적이면 `stock = products.stock + excluded.stock`, 덮어쓰기면 `stock = excluded.stock`인지 구분했는가
- [ ] `INSERT ... SELECT`에는 `WHERE true`(또는 실제 WHERE)를 붙였는가
- [ ] CHECK·NOT NULL·외래키 위반은 UPSERT가 잡지 않는다는 점을 알고, 입력 검증을 따로 두었는가
- [ ] DO UPDATE가 실패하면 문장 전체(배치라면 그 문장의 모든 행)가 되돌려진다는 점을 알고 트랜잭션 경계를 잡았는가
- [ ] `INSERT OR REPLACE`를 쓸 뻔하지 않은가 (id 변경·자식 삭제·트리거 미발동 확인)
- [ ] BEFORE INSERT 트리거가 DO UPDATE에서도 발동한다는 점을 감안해 트리거를 나눴는가
- [ ] 배치 여러 문장은 `BEGIN ... COMMIT`으로 묶었는가
- [ ] `AUTOINCREMENT` 테이블에서 UPSERT가 번호를 소비해도 되는지 확인했는가

### 빠른 참고: 자주 쓰는 세 가지

```sql
-- 1) 있으면 덮어쓰기
INSERT INTO products(sku, name, price, stock) VALUES ('A-100', '기계식 키보드', 69000, 12)
ON CONFLICT(sku) DO UPDATE SET name = excluded.name, price = excluded.price, stock = excluded.stock;

-- 2) 있으면 누적하기
INSERT INTO products(sku, name, price, stock) VALUES ('A-100', '기계식 키보드', 69000, 5)
ON CONFLICT(sku) DO UPDATE SET stock = products.stock + excluded.stock;

-- 3) 더 새로운 데이터일 때만 반영하고 결과 돌려받기
INSERT INTO products(sku, name, price, stock, updated_at) VALUES ('A-100', '기계식 키보드', 69000, 5, '2027-01-03 09:00')
ON CONFLICT(sku) DO UPDATE SET stock = excluded.stock, updated_at = excluded.updated_at
WHERE excluded.updated_at > products.updated_at
RETURNING id, sku, stock, updated_at;
```

```text
id|sku|stock|updated_at
1|A-100|5|2027-01-03 09:00
```

"없으면 넣고 있으면 바꾼다"를 한 문장으로 끝내는 UPSERT는 SQLite에서 강력한 도구입니다. 다만 이 글에서 본 것처럼 `excluded`의 기본값, AUTOINCREMENT 번호 소비, CHECK·외래키 경계, BEFORE INSERT 트리거, `INSERT OR REPLACE`의 DELETE+INSERT 동작까지 알아야 안전하게 쓸 수 있습니다. 새 코드에는 `INSERT OR REPLACE` 대신 `ON CONFLICT ... DO UPDATE`를 기본으로 두고, 위 체크리스트를 한 번씩 훑어보면 실수를 크게 줄일 수 있습니다. SQLite의 JSON 컬럼을 UPSERT로 함께 갱신하는 내용은 [SQLite JSON 함수와 생성 컬럼](/database/sqlite-json-functions-generated-columns-guide/) 글에서, 인덱스 점검은 [SQLite VACUUM과 무결성 검사](/database/sqlite-vacuum-integrity-check-guide/) 글에서 이어서 볼 수 있습니다.

## 참고 자료

- [SQLite 공식 문서: UPSERT](https://sqlite.org/lang_upsert.html)
- [SQLite 공식 문서: RETURNING](https://sqlite.org/lang_returning.html)
- [SQLite 공식 문서: ON CONFLICT conflict resolution](https://sqlite.org/lang_conflict.html)
- [SQLite 공식 문서: INSERT](https://sqlite.org/lang_insert.html)
