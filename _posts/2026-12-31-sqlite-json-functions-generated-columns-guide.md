---
layout: single
title: "SQLite JSON 함수와 생성 컬럼"
excerpt: "SQLite에서 JSON 값을 꺼내고 고치는 json_extract·JSONB·json_each 사용법과 생성 컬럼·인덱스 실행 계획을 실측으로 정리했습니다."
classes: wide
toc: true
date: 2026-12-31 09:20:53 +0900
categories: [Database]
tags: [데이터베이스, SQL]
---

> **한눈에 보기**
> 1. 값 꺼내기: `json_extract(payload, '$.customer.tier')` 또는 `payload ->> '$.customer.tier'`. `->`는 따옴표가 붙은 JSON 조각(`"gold"`)을, `->>`는 SQL 값(`gold`)을 돌려주므로 비교·정렬에는 `->>`나 `json_extract`를 씁니다.
> 2. 배열 펼치기: `FROM orders AS o, json_each(o.payload, '$.items') AS i`. 수정은 `json_set`·`json_remove`·`json_patch`, 저장 크기를 줄이려면 3.45+의 `jsonb()`로 BLOB(JSONB)에 넣습니다.
> 3. 생성 컬럼: `ALTER TABLE orders ADD COLUMN customer_tier TEXT GENERATED ALWAYS AS (json_extract(payload, '$.customer.tier')) VIRTUAL;`로 값을 꺼내 두고 `CREATE INDEX`를 걸면 실행 계획이 `SEARCH ... USING INDEX`로 바뀝니다. 기존 테이블에는 `STORED` 컬럼을 `ALTER TABLE`로 추가할 수 없어 `VIRTUAL`만 가능합니다.
> 4. 인덱스는 쿼리 표현식과 같은 식이어야 탑니다. `EXPLAIN QUERY PLAN`으로 `SCAN`인지 `SEARCH ... USING INDEX`인지 매번 확인하세요.

안녕하세요! 오늘은 SQLite에 저장한 JSON을 SQL로 꺼내고, 고치고, 인덱스로 빠르게 찾는 방법을 정리해 보겠습니다.

주문·상품·설정처럼 필드가 자주 늘고 바뀌는 데이터는 컬럼을 하나하나 만들기보다 JSON 한 컬럼에 넣는 경우가 많습니다. SQLite는 3.38.0부터 JSON 함수와 `->`·`->>` 연산자를 기본으로 내장했고, 3.31.0부터 다른 컬럼에서 값을 계산하는 생성 컬럼(generated column), 3.45.0부터 내부 표현을 그대로 BLOB에 저장하는 JSONB를 지원합니다. 문제는 기능이 있다는 것보다 **어떻게 꺼내야 타입이 맞고, 어떻게 인덱스를 태우느냐**입니다. `->`로 꺼낸 값을 숫자와 비교했더니 조건이 조용히 전부 참이 되는 일, 인덱스를 만들었는데 실행 계획은 여전히 `SCAN`인 일도 실제로 자주 겪습니다.

이 글의 모든 SQL과 출력은 **SQLite 3.46.1 명령줄 도구(sqlite3)** 를 리눅스에서 직접 실행한 결과를 그대로 옮겼습니다. 예제 데이터는 가상의 쇼핑몰 주문 6건(번호 1001~1006)이고, 이름·이메일은 가명과 `example.com`만 썼습니다. JSON을 TEXT로 저장하는 기본부터 JSONB, 생성 컬럼, 실행 계획까지 같은 데이터베이스 파일 하나로 차례대로 따라가 봅니다. 인덱스와 실행 계획의 기초는 [SQL 인덱스 설계와 EXPLAIN 분석](/database/sql-index-design-explain-guide/) 편을 먼저 보시면 좋고, SQLite 파일 점검은 [SQLite VACUUM과 무결성 점검](/database/sqlite-vacuum-integrity-check-guide/), 전문 검색은 [SQLite FTS5 전문 검색 예제](/database/sqlite-fts5-full-text-search-guide/) 편에서 따로 다뤘습니다.

## 이 글의 실습 환경

```bash
sqlite3 --version
```

```text
3.46.1 2024-08-13 09:16:08 c9c2ab54ba1f5f46360f1b4f35d849cd3f080e6fc2b6c60e91b16c63f69a1e33 (64-bit)
```

```bash
sqlite3 :memory: "SELECT sqlite_version();"
```

```text
3.46.1
```

| 항목 | 값 |
|---|---|
| SQLite | 3.46.1 (2024-08-13) |
| 명령줄 도구 | `sqlite3` (sqlite.org 배포판) |
| 운영체제 | 리눅스 |
| 로케일·시간대 | `C.UTF-8`, `Asia/Seoul` |
| 예제 데이터베이스 | `shop.db` (가상 주문 6건) |

이 글의 SQL 블록은 위에서부터 차례대로 같은 `shop.db` 파일에 실행합니다. 출력은 sqlite3 명령줄 도구에서 머리글을 켜고(`-header`, 대화형에서는 `.headers on`) SQL NULL을 `NULL`로 보이게 한(`-nullvalue NULL`) 모습입니다. 그래서 JSON의 `null`은 소문자 문자열 `null`로, SQL NULL은 대문자 `NULL`로 서로 다르게 보입니다.

버전별로 새로 생긴 기능은 아래와 같습니다. 이 글의 예제는 모두 3.46.1에서 확인했습니다.

| 기능 | 최소 버전 | 비고 |
|---|---|---|
| JSON 함수·`->`·`->>` 기본 내장 | 3.38.0 (2022-02-22) | 그 전에는 JSON1 확장을 따로 켬 |
| 생성 컬럼 `GENERATED ALWAYS AS` | 3.31.0 (2020-01-22) | `VIRTUAL`·`STORED` |
| JSON5 입력, `json_error_position()` | 3.42.0 (2023-05-16) | `json_valid(X, 2)` |
| 집계 함수 안 `ORDER BY` | 3.44.0 (2023-11-01) | `json_group_array(... ORDER BY ...)` |
| JSONB(`jsonb()`, `jsonb_set` 등) | 3.45.0 (2024-01-15) | BLOB 저장, `json_valid(X, 4)` |
| `json_pretty()` | 3.46.0 (2024-05-23) | 들여쓰기 출력 |

## 1. 예제 테이블 만들기 — TEXT 컬럼과 CHECK

주문 하나를 JSON 객체 하나로 저장하는 `orders` 테이블을 만듭니다. `payload`는 `TEXT`이고, `CHECK (json_valid(payload))`로 잘못된 JSON이 들어오는 것을 막습니다.

```sql
CREATE TABLE orders (
  id      INTEGER PRIMARY KEY,
  payload TEXT NOT NULL CHECK (json_valid(payload))
);
```

가상의 주문 6건을 넣습니다. `items`는 상품 배열, `shipping`은 우편번호 키에 공백이 있는 객체(`"zip code"`)라서 경로를 쓸 때 따옴표가 필요한 예로도 씁니다. 1002번은 `memo` 키가 아예 없고, 1004번은 `"memo": null`로 키만 있고 값이 JSON null입니다.

```sql
INSERT INTO orders (id, payload) VALUES
 (1001, '{"customer":{"name":"김하늘","email":"haneul@example.com","tier":"gold"},"status":"paid","total":42000,"items":[{"sku":"KB-01","name":"기계식 키보드","qty":1,"price":39000},{"sku":"CB-02","name":"USB-C 케이블","qty":1,"price":3000}],"coupon":null,"memo":"문 앞에 놓아 주세요","shipping":{"zip code":"15011","city":"안산"}}'),
 (1002, '{"customer":{"name":"이바다","email":"bada@example.com","tier":"silver"},"status":"paid","total":18000,"items":[{"sku":"MS-10","name":"무선 마우스","qty":1,"price":18000}],"coupon":"WELCOME","shipping":{"zip code":"15809","city":"시흥"}}'),
 (1003, '{"customer":{"name":"박소리","email":"sori@example.com","tier":"gold"},"status":"refund","total":86000,"items":[{"sku":"MN-27","name":"27인치 모니터","qty":1,"price":86000}],"coupon":null,"memo":"환불 요청","shipping":{"zip code":"15011","city":"안산"}}'),
 (1004, '{"customer":{"name":"최보람","email":"boram@example.com","tier":"bronze"},"status":"pending","total":12500,"items":[{"sku":"CB-02","name":"USB-C 케이블","qty":2,"price":3000},{"sku":"PB-05","name":"보조배터리","qty":1,"price":6500}],"coupon":null,"memo":null,"shipping":{"zip code":"15809","city":"시흥"}}'),
 (1005, '{"customer":{"name":"정다온","email":"daon@example.com","tier":"silver"},"status":"shipped","total":23500,"items":[{"sku":"HP-03","name":"헤드셋","qty":1,"price":21000},{"sku":"MP-01","name":"마우스 패드","qty":1,"price":2500}],"coupon":"WELCOME","memo":"선물 포장","shipping":{"zip code":"15011","city":"안산"}}'),
 (1006, '{"customer":{"name":"한가온","email":"gaon@example.com","tier":"gold"},"status":"paid","total":39000,"items":[{"sku":"KB-01","name":"기계식 키보드","qty":1,"price":39000}],"coupon":null,"memo":"기사님께 전화","shipping":{"zip code":"15011","city":"안산"}}');
```

6건이 잘 들어갔는지 유효성, 바이트 크기, 최상위 타입을 확인합니다. `length(CAST(payload AS BLOB))`은 UTF-8 바이트 수입니다(한글 이름·주소가 들어 있어 `length()` 글자 수보다 큽니다).

```sql
SELECT id,
       json_valid(payload) AS valid,
       length(CAST(payload AS BLOB)) AS bytes,
       json_type(payload) AS root
  FROM orders
 ORDER BY id;
```

```text
id|valid|bytes|root
1001|1|344|object
1002|1|247|object
1003|1|267|object
1004|1|318|object
1005|1|329|object
1006|1|272|object
```

모두 `valid`가 1이고 최상위 타입은 `object`입니다. 이제 일부러 망가진 JSON을 넣어 CHECK가 막아 주는지 봅니다.

```sql
INSERT INTO orders (id, payload) VALUES (1007, '{oops}');
```

```text
Runtime error near line 1: CHECK constraint failed: json_valid(payload) (19)
```

CHECK가 없었다면 잘못된 JSON이 그대로 저장되고, 그 행을 읽는 순간 `malformed JSON` 오류가 납니다. 괄호 안의 19는 SQLite 제약 조건 위반 코드(`SQLITE_CONSTRAINT`)입니다.

한 가지 더. SQLite 3.42부터 JSON 함수는 JSON5 문법(따옴표 없는 키, 끝 쉼표 등)도 읽어서 표준 JSON으로 바꿔 줍니다. 다만 기본 `json_valid()`는 엄격한 RFC 8259 텍스트만 1로 봅니다.

```sql
SELECT json('{tier: "gold",}') AS canonical,
       json_valid('{tier: "gold",}') AS strict,
       json_valid('{tier: "gold",}', 2) AS json5;
```

```text
canonical|strict|json5
{"tier":"gold"}|0|1
```

저장할 때는 `json()`을 거친 표준 JSON이 안전합니다. `json_valid(X, 2)`는 JSON5 텍스트를, `json_valid(X, 1)`은 엄격한 JSON 텍스트만 통과시킵니다.

## 2. 값 꺼내기 — json_extract, `->`, `->>`

`json_extract(JSON, 경로)`가 가장 기본입니다. 경로는 `$`(전체)로 시작하고, 객체 키는 `.키`, 배열 요소는 `[번호]`로 이어 붙입니다.

```sql
SELECT id,
       json_extract(payload, '$.customer.name') AS name,
       json_extract(payload, '$.customer.tier') AS tier,
       json_extract(payload, '$.total')       AS total
  FROM orders
 ORDER BY id;
```

```text
id|name|tier|total
1001|김하늘|gold|42000
1002|이바다|silver|18000
1003|박소리|gold|86000
1004|최보람|bronze|12500
1005|정다온|silver|23500
1006|한가온|gold|39000
```

경로가 가리키는 값이 문자열이면 따옴표 없는 TEXT, 숫자면 INTEGER, `true`/`false`는 정수 1/0, JSON `null`과 없는 경로는 둘 다 SQL NULL로 돌아옵니다. 객체·배열이면 JSON 텍스트 그대로 돌아옵니다.

```sql
SELECT json_extract('{"gift":true,"canceled":false}', '$.gift')   AS gift,
       json_extract('{"gift":true,"canceled":false}', '$.canceled') AS canceled,
       json_type('{"gift":true,"canceled":false}', '$.gift')      AS gift_type;
```

```text
gift|canceled|gift_type
1|0|true
```

### 2-1. `->`와 `->>`는 무엇이 다른가

`->`는 고른 값을 **JSON 표현 그대로**(문자열이면 큰따옴표 포함) 돌려주고, `->>`는 **SQL 값으로**(따옴표 없는 텍스트, 숫자는 숫자) 돌려줍니다.

```sql
SELECT '{"tier":"gold","total":42000}' -> '$.tier'   AS arrow,
       '{"tier":"gold","total":42000}' ->> '$.tier'  AS arrow2,
       '{"tier":"gold","total":42000}' -> '$.total'  AS arrow_total,
       '{"tier":"gold","total":42000}' ->> '$.total' AS arrow2_total,
       typeof('{"tier":"gold","total":42000}' -> '$.total')  AS arrow_type,
       typeof('{"tier":"gold","total":42000}' ->> '$.total') AS arrow2_type;
```

```text
arrow|arrow2|arrow_total|arrow2_total|arrow_type|arrow2_type
"gold"|gold|42000|42000|text|integer
```

`->`의 문자열 결과는 `"gold"`처럼 따옴표가 붙은 TEXT라서 `= 'gold'`가 거짓이 됩니다. `->`의 숫자 결과도 TEXT('42000')라서 숫자 `42000`과는 같지 않습니다.

```sql
SELECT '{"tier":"gold"}' -> '$.tier' = 'gold'  AS arrow_eq,
       '{"tier":"gold"}' ->> '$.tier' = 'gold' AS arrow2_eq,
       '{"total":42000}' -> '$.total' = 42000  AS arrow_total_eq,
       '{"total":42000}' ->> '$.total' = 42000 AS arrow2_total_eq;
```

```text
arrow_eq|arrow2_eq|arrow_total_eq|arrow2_total_eq
0|1|0|1
```

더 위험한 것은 크기 비교입니다. SQLite는 `NULL < 숫자 < 텍스트 < BLOB` 순으로 타입을 비교하므로, TEXT인 `'100'`은 숫자 `40000`보다 항상 큽니다. `->`로 거른 `WHERE` 조건이 아무 오류 없이 전부 참이 됩니다.

```sql
SELECT '{"total":100}' -> '$.total' >= 40000  AS arrow_ge,
       '{"total":100}' ->> '$.total' >= 40000 AS arrow2_ge;
```

```text
arrow_ge|arrow2_ge
1|0
```

정리하면 `WHERE`·`ORDER BY`·집계에는 `->>`나 `json_extract`를 쓰고, `->`는 결과를 다시 JSON 함수에 넘길 때나 JSON 조각이 그대로 필요할 때만 씁니다.

### 2-2. 배열과 특수한 키

`[0]`은 첫 요소, `[#-1]`은 마지막 요소, `[#]`은 배열 끝(추가할 위치)입니다. 공백이나 특수문자가 들어간 키는 큰따옴표로 감쌉니다.

```sql
SELECT id,
       json_extract(payload, '$.items[0].sku')   AS first_sku,
       json_extract(payload, '$.items[#-1].sku') AS last_sku,
       json_extract(payload, '$.items[0]')       AS first_item,
       json_extract(payload, '$."shipping"."zip code"') AS zip
  FROM orders
 WHERE id IN (1001, 1005)
 ORDER BY id;
```

```text
id|first_sku|last_sku|first_item|zip
1001|KB-01|CB-02|{"sku":"KB-01","name":"기계식 키보드","qty":1,"price":39000}|15011
1005|HP-03|MP-01|{"sku":"HP-03","name":"헤드셋","qty":1,"price":21000}|15011
```

`->`는 연산자라서 `->` 오른쪽에 정수 인덱스를 바로 줄 수도 있고(PostgreSQL 스타일), 앞의 결과에 이어서 다시 `->`를 붙일 수도 있습니다.

```sql
SELECT '{"tags":["fast","cheap"]}' -> '$.tags' -> 1  AS tag2_json,
       '{"tags":["fast","cheap"]}' -> '$.tags' ->> 1 AS tag2;
```

```text
tag2_json|tag2
"cheap"|cheap
```

## 3. 없는 키와 null 구분 — json_type

JSON에서는 `"memo": null`(키는 있고 값이 null)과 키가 아예 없는 것이 다릅니다. 그런데 `json_extract`는 둘 다 SQL NULL로 돌려줍니다. 이때 `json_type(JSON, 경로)`가 구분해 줍니다. 없는 경로면 SQL NULL, 값이 JSON null이면 문자열 `'null'`입니다.

```sql
SELECT id,
       json_type(payload, '$.memo')   AS memo_type,
       json_extract(payload, '$.memo') AS memo_value,
       json_type(payload, '$.coupon') AS coupon_type,
       json_type(payload, '$.missing') AS missing_type
  FROM orders
 WHERE id IN (1001, 1002, 1004)
 ORDER BY id;
```

```text
id|memo_type|memo_value|coupon_type|missing_type
1001|text|문 앞에 놓아 주세요|null|NULL
1002|NULL|NULL|text|NULL
1004|null|NULL|null|NULL
```

- 1001: `memo`는 text이고 값이 보입니다. `coupon`은 JSON null(`null` 타입), `missing`은 없는 키(SQL NULL).
- 1002: `memo` 키가 없어 타입·값 모두 SQL NULL. `coupon`은 text.
- 1004: `memo`는 `'null'` 타입(키는 있음)이고 값은 SQL NULL.

전체 주문을 "키 없음 / JSON null / 값 있음"으로 나눠 보면 이렇게 됩니다.

```sql
SELECT id,
       CASE WHEN json_type(payload, '$.memo') IS NULL THEN '키 없음'
            WHEN json_type(payload, '$.memo') = 'null' THEN 'JSON null'
            ELSE '값 있음' END AS memo_state
  FROM orders
 ORDER BY id;
```

```text
id|memo_state
1001|값 있음
1002|키 없음
1003|값 있음
1004|JSON null
1005|값 있음
1006|값 있음
```

여기서 실수하기 쉬운 것이 `json_type(json_extract(payload, '$.memo'))`처럼 `json_extract` 결과를 다시 `json_type`에 넣는 것입니다. `json_extract`는 이미 문자열을 따옴표 없는 일반 텍스트(`문 앞에 놓아 주세요`)로 돌려주므로, `json_type`이 그 텍스트를 JSON으로 다시 읽으려다 실패합니다.

```sql
SELECT json_type(json_extract('{"memo":"문 앞"}', '$.memo'));
```

```text
Runtime error near line 1: malformed JSON
```

해결은 원본 JSON과 경로를 `json_type`에 직접 넘기는 것입니다.

```sql
SELECT json_type('{"memo":"문 앞"}', '$.memo') AS type_from_path,
       json_type('{"memo":"문 앞"}', '$.missing') AS type_missing;
```

```text
type_from_path|type_missing
text|NULL
```

## 4. 배열 펼치기 — json_each, json_tree, 집계

주문 안의 `items` 배열을 상품 한 줄씩으로 펼치려면 `json_each(JSON, 경로)`를 테이블처럼 조인합니다. `FROM orders AS o, json_each(o.payload, '$.items') AS i`는 각 주문 행마다 `items` 개수만큼 행을 만들어 줍니다.

```sql
SELECT o.id AS order_id,
       i.key AS idx,
       json_extract(i.value, '$.sku')   AS sku,
       json_extract(i.value, '$.qty')   AS qty,
       json_extract(i.value, '$.price') AS price,
       json_extract(i.value, '$.qty') * json_extract(i.value, '$.price') AS line_total
  FROM orders AS o,
       json_each(o.payload, '$.items') AS i
 ORDER BY o.id, i.key;
```

```text
order_id|idx|sku|qty|price|line_total
1001|0|KB-01|1|39000|39000
1001|1|CB-02|1|3000|3000
1002|0|MS-10|1|18000|18000
1003|0|MN-27|1|86000|86000
1004|0|CB-02|2|3000|6000
1004|1|PB-05|1|6500|6500
1005|0|HP-03|1|21000|21000
1005|1|MP-01|1|2500|2500
1006|0|KB-01|1|39000|39000
```

`key`는 배열에서는 0부터 시작하는 인덱스, 객체에서는 키 이름입니다. `value`는 요소 하나하나이며, 요소가 객체·배열이면 JSON 텍스트입니다. 펼친 금액의 합이 주문별 `total`의 합과 같은지 교차 확인도 해 봅니다.

```sql
SELECT (SELECT SUM(json_extract(payload, '$.total')) FROM orders) AS sum_total,
       SUM(json_extract(i.value, '$.qty') * json_extract(i.value, '$.price')) AS sum_lines
  FROM orders AS o,
       json_each(o.payload, '$.items') AS i;
```

```text
sum_total|sum_lines
221000|221000
```

두 값이 221000으로 같습니다. 이제 결제 완료·배송중(`paid`, `shipped`) 주문만 골라 상품별 판매 수량을 냅니다.

```sql
SELECT json_extract(i.value, '$.sku') AS sku,
       SUM(json_extract(i.value, '$.qty')) AS qty_sold
  FROM orders AS o,
       json_each(o.payload, '$.items') AS i
 WHERE json_extract(o.payload, '$.status') IN ('paid', 'shipped')
 GROUP BY sku
 ORDER BY qty_sold DESC, sku;
```

```text
sku|qty_sold
KB-01|2
CB-02|1
HP-03|1
MP-01|1
MS-10|1
```

여러 행을 다시 JSON 배열·객체 하나로 모으려면 집계 함수 `json_group_array`·`json_group_object`를 씁니다. SQLite 3.44.0부터는 집계 함수 안에 `ORDER BY`를 쓸 수 있어서, 배열 안 요소 순서를 정할 수 있습니다.

```sql
SELECT o.id AS order_id,
       json_group_array(json_extract(i.value, '$.sku') ORDER BY i.key) AS skus,
       json_group_object(json_extract(i.value, '$.sku'), json_extract(i.value, '$.qty')) AS qty_by_sku
  FROM orders AS o,
       json_each(o.payload, '$.items') AS i
 GROUP BY o.id
 ORDER BY o.id;
```

```text
order_id|skus|qty_by_sku
1001|["KB-01","CB-02"]|{"KB-01":1,"CB-02":1}
1002|["MS-10"]|{"MS-10":1}
1003|["MN-27"]|{"MN-27":1}
1004|["CB-02","PB-05"]|{"CB-02":2,"PB-05":1}
1005|["HP-03","MP-01"]|{"HP-03":1,"MP-01":1}
1006|["KB-01"]|{"KB-01":1}
```

`ORDER BY`를 집계 안에 쓰지 않으면 입력 순서는 보장되지 않습니다.

### 4-1. json_each가 돌려주는 컬럼들

`json_each`는 키·값 말고도 타입·원시값·전체 경로·부모 경로를 줍니다. `atom`은 배열·객체가 아닌 원시값일 때만 값이 들어갑니다.

```sql
SELECT key, value, type, atom, fullkey, path
  FROM json_each('{"customer":{"tier":"gold"},"items":[{"sku":"KB-01","qty":2}]}');
```

```text
key|value|type|atom|fullkey|path
customer|{"tier":"gold"}|object|NULL|$.customer|$
items|[{"sku":"KB-01","qty":2}]|array|NULL|$.items|$
```

`json_tree`는 하위 구조를 끝까지 재귀로 훑습니다. `type NOT IN ('object','array')`로 잎(원시값)만 남기면 전체 구조를 경로와 함께 한눈에 볼 수 있습니다.

```sql
SELECT fullkey, type, atom
  FROM json_tree('{"customer":{"tier":"gold"},"items":[{"sku":"KB-01","qty":2}]}')
 WHERE type NOT IN ('object', 'array')
 ORDER BY fullkey;
```

```text
fullkey|type|atom
$.customer.tier|text|gold
$.items[0].qty|integer|2
$.items[0].sku|text|KB-01
```

배열에 바로 `json_each`를 쓰면 `key`가 정수 인덱스, `value`가 요소가 됩니다. `json_array_length`는 배열 길이를 돌려주고, 경로가 배열이 아니면 0, 없는 경로면 NULL입니다.

```sql
SELECT key, value, type FROM json_each('[{"sku":"A"},{"sku":"B"}]');
```

```text
key|value|type
0|{"sku":"A"}|object
1|{"sku":"B"}|object
```

```sql
SELECT json_array_length(payload, '$.items')      AS item_count,
       json_array_length(payload, '$.items[0]')    AS first_item_len,
       json_array_length(payload, '$.items[0].sku') AS sku_len
  FROM orders
 WHERE id = 1001;
```

```text
item_count|first_item_len|sku_len
2|0|0
```

## 5. JSON 고치기 — json_set·json_insert·json_replace·json_remove·json_patch

수정 함수 다섯 개는 "이미 있는 키"와 "없는 키"를 어떻게 다루는지가 다릅니다.

| 함수 | 이미 있는 키 | 없는 키 | 비고 |
|---|---|---|---|
| `json_insert()` | 그대로 둠 | 추가 | 기존 값은 절대 덮지 않음 |
| `json_replace()` | 바꿈 | 추가 안 함 | 있는 키만 바꿈 |
| `json_set()` | 바꿈 | 추가 | 가장 흔히 씀 |
| `json_remove()` | 경로를 삭제 | 무시 | `$`를 주면 NULL |
| `json_patch()` | RFC 7396 병합 | 추가 | `null`은 키 삭제, 배열은 통째로 교체 |

```sql
WITH o(payload) AS (VALUES ('{"status":"paid","coupon":null}'))
SELECT json_set(payload, '$.status', 'shipped', '$.memo', '문 앞')     AS set_result,
       json_insert(payload, '$.status', 'shipped', '$.memo', '문 앞')  AS insert_result,
       json_replace(payload, '$.status', 'shipped', '$.memo', '문 앞') AS replace_result
  FROM o;
```

```text
set_result|insert_result|replace_result
{"status":"shipped","coupon":null,"memo":"문 앞"}|{"status":"paid","coupon":null,"memo":"문 앞"}|{"status":"shipped","coupon":null}
```

`status`와 `memo` 두 쌍을 한 번에 적용했습니다. `json_insert`는 이미 있는 `status`를 그대로 두고 없는 `memo`만 추가했고, `json_replace`는 있는 `status`만 바꾸고 없는 `memo`는 추가하지 않았습니다. `json_set`은 둘 다 했습니다. 편집은 왼쪽부터 차례대로 적용되므로 앞의 편집이 뒤의 경로에 영향을 줄 수 있습니다.

값 자리에 SQL NULL을 주면 키가 사라지는 것이 아니라 JSON `null`이 됩니다.

```sql
SELECT json_set('{"coupon":"WELCOME"}', '$.coupon', NULL) AS set_null,
       json_type(json_set('{"coupon":"WELCOME"}', '$.coupon', NULL), '$.coupon') AS null_type,
       json_set('{"coupon":"WELCOME"}', '$.memo', '문 앞') AS set_new;
```

```text
set_null|null_type|set_new
{"coupon":null}|null|{"coupon":"WELCOME","memo":"문 앞"}
```

### 5-1. 객체를 넣었는데 문자열이 되는 함정

값 인자에 그냥 TEXT를 주면, 그 텍스트가 JSON처럼 생겼어도 **따옴표로 감싼 문자열**로 들어갑니다. 배열 끝에 객체를 추가하려면 `json()`으로 감싸거나 `->` 결과(또는 다른 JSON 함수의 결과)를 넘겨야 JSON 구조 그대로 들어갑니다.

```sql
SELECT json_insert('{"items":[{"sku":"KB-01"}]}', '$.items[#]', '{"sku":"CB-02"}') AS string_arg,
       json_insert('{"items":[{"sku":"KB-01"}]}', '$.items[#]', json('{"sku":"CB-02"}')) AS json_arg,
       json_insert('{"items":[{"sku":"KB-01"}]}', '$.items[#]', '{"items":[{"sku":"KB-01"}]}' -> '$.items[0]') AS arrow_arg;
```

```text
string_arg|json_arg|arrow_arg
{"items":[{"sku":"KB-01"},"{\"sku\":\"CB-02\"}"]}|{"items":[{"sku":"KB-01"},{"sku":"CB-02"}]}|{"items":[{"sku":"KB-01"},{"sku":"KB-01"}]}
```

반대로 `->>` 결과는 늘 TEXT로 취급되므로 객체를 넣는 데 쓰면 문자열이 됩니다. 구조를 살려 넣을 때는 `json(...)` 또는 `->`만 기억하면 됩니다.

### 5-2. 지우기와 병합 패치

`json_remove`는 경로를 여러 개 줄 수 있고, 배열 요소를 지우면 뒤 요소가 당겨집니다.

```sql
SELECT json_remove('{"status":"paid","coupon":null,"memo":"문 앞","items":[{"sku":"KB-01"},{"sku":"CB-02"}]}',
                   '$.coupon', '$.memo', '$.items[0]') AS removed;
```

```text
removed
{"status":"paid","items":[{"sku":"CB-02"}]}
```

`json_patch(원본, 패치)`는 RFC 7396 JSON Merge Patch입니다. 객체는 재귀적으로 합쳐지고, 패치에 `null`이 있으면 그 키를 지웁니다.

```sql
SELECT json_patch('{"status":"paid","coupon":"WELCOME","memo":"문 앞"}',
                  '{"status":"refund","coupon":null,"note":"고객 요청"}') AS patched;
```

```text
patched
{"status":"refund","memo":"문 앞","note":"고객 요청"}
```

```sql
SELECT json_patch('{"customer":{"name":"김하늘","tier":"gold"},"total":42000}',
                  '{"customer":{"tier":"silver"},"total":null}') AS nested_patch;
```

```text
nested_patch
{"customer":{"name":"김하늘","tier":"silver"}}
```

중첩 객체 `customer`는 안쪽 키만 바꾸고 `name`은 남았습니다. 다만 `json_patch`는 배열을 통째로 하나의 값으로 봅니다. 배열에 요소 하나를 더하거나 특정 요소만 바꾸는 데는 쓸 수 없어서, 배열 편집은 `json_set`·`json_insert`·`json_remove`로 해야 합니다.

### 5-3. 테이블 행에 적용하기 — UPDATE ... RETURNING

지금까지 함수만 보여 드렸으니 실제 행에 적용합니다. 1001번 주문의 상태를 `paid`에서 `shipped`로 바꾸고, `RETURNING`으로 바뀐 결과를 바로 확인합니다.

```sql
UPDATE orders
   SET payload = json_set(payload, '$.status', 'shipped')
 WHERE id = 1001
 RETURNING id, json_extract(payload, '$.status') AS status, json_type(payload, '$.status') AS status_type;
```

```text
id|status|status_type
1001|shipped|text
```

```sql
SELECT json_extract(payload, '$.status') AS status, COUNT(*) AS orders
  FROM orders
 GROUP BY status
 ORDER BY status;
```

```text
status|orders
paid|2
pending|1
refund|1
shipped|2
```

이제 1001번은 `shipped`라서 `paid`가 2건(1002, 1006), `shipped`가 2건(1001, 1005)입니다. 애플리케이션에서 수정할 때는 `BEGIN`으로 묶어 여러 행이 함께 바뀌게 하고, 다른 사람이 동시에 같은 행을 고치지 않았는지 `WHERE id = ? AND json_extract(payload, '$.status') = ?`처럼 이전 값을 조건에 넣는 방법도 함께 쓰면 좋습니다.

## 6. JSONB — 3.45부터 생긴 BLOB 저장

SQLite 3.45.0부터 JSON을 SQLite 내부의 이진 표현 그대로 BLOB에 저장하는 **JSONB**가 생겼습니다. JSON 함수는 TEXT든 JSONB BLOB이든 똑같이 받아 주지만, JSONB는 파싱 단계를 건너뛰어 처리 속도가 더 빠르고(공식 문서는 "몇 배 빠를 수 있다"고 설명합니다) 저장 공간도 조금 덜 씁니다. 단, SQLite 내부용 형식이라 문서는 JSONB를 밖에서 해석하거나 형식을 역설계하지 말라고 합니다. 읽을 때는 `json()`으로 텍스트로 돌려줍니다.

```sql
SELECT typeof(jsonb('{"a":1}')) AS type,
       length(jsonb('{"a":1}')) AS jsonb_bytes,
       length(CAST('{"a":1}' AS BLOB)) AS text_bytes;
```

```text
type|jsonb_bytes|text_bytes
blob|5|7
```

우리 주문 6건으로 텍스트 저장과 JSONB 저장의 바이트 수를 비교해 봅니다. 이 글의 데이터 기준으로 JSONB가 텍스트의 79~83% 크기입니다.

```sql
SELECT id,
       length(CAST(payload AS BLOB)) AS text_bytes,
       length(jsonb(payload)) AS jsonb_bytes,
       100 * length(jsonb(payload)) / length(CAST(payload AS BLOB)) AS jsonb_pct
  FROM orders
 ORDER BY id;
```

```text
id|text_bytes|jsonb_bytes|jsonb_pct
1001|347|287|82
1002|247|202|81
1003|267|217|81
1004|318|254|79
1005|329|270|82
1006|272|222|81
```

### 6-1. 기존 TEXT 컬럼을 JSONB로 바꾸려다 만나는 CHECK

자연스럽게 `UPDATE`로 컬럼을 JSONB로 바꿔 보면,

```sql
UPDATE orders SET payload = jsonb(payload);
```

```text
Runtime error near line 1: CHECK constraint failed: json_valid(payload) (19)
```

CHECK 위반이 납니다. `json_valid(payload)`의 기본값은 flags=1, 즉 **엄격한 RFC 8259 JSON 텍스트만** 1로 보기 때문입니다. JSONB BLOB에는 0을 돌려줍니다. 그래서 `json_valid(jsonb('{"a":1}'), 6)`처럼 flags를 줘야 통과합니다.

| flags | 1로 보는 입력 |
|---|---|
| 1 (기본) | 엄격한 RFC 8259 JSON 텍스트 |
| 2 | JSON5 텍스트 |
| 4 | JSONB로 보이는 BLOB(겉포장만 확인, 빠름) |
| 6 | JSON5 텍스트 또는 JSONB — 대부분 이 값을 권함 |
| 8 | 엄격한 JSONB BLOB(내부까지 검사) |
| 9 | RFC 8259 텍스트 또는 엄격한 JSONB |
| 10 | JSON5 텍스트 또는 엄격한 JSONB |

기존 테이블의 CHECK는 `ALTER TABLE`로 바꿀 수 없습니다. 그래서 새 테이블을 `CHECK (json_valid(payload, 6))`으로 만들어 복사하고, 이름을 바꾸는 순서로 옮깁니다. 실제 서비스 데이터라면 먼저 백업하고, 외래키가 걸려 있으면 SQLite 문서의 테이블 재작성 절차를 따르세요.

```sql
CREATE TABLE orders_new (
  id      INTEGER PRIMARY KEY,
  payload BLOB NOT NULL CHECK (json_valid(payload, 6))
);
```

```sql
INSERT INTO orders_new (id, payload)
SELECT id, jsonb(payload) FROM orders;
```

```sql
DROP TABLE orders;
ALTER TABLE orders_new RENAME TO orders;
```

이제 `payload`의 타입과 크기를 다시 봅니다.

```sql
SELECT id, typeof(payload) AS type, length(payload) AS bytes
  FROM orders
 ORDER BY id;
```

```text
id|type|bytes
1001|blob|287
1002|blob|202
1003|blob|217
1004|blob|254
1005|blob|270
1006|blob|222
```

모두 `blob`, 바이트 수가 텍스트일 때보다 45~64바이트(약 17~20%) 줄었습니다. JSON 함수는 JSONB도 그대로 받으므로 앞에서 쓴 쿼리들이 그대로 동작합니다.

```sql
SELECT id,
       json_extract(payload, '$.customer.tier') AS tier,
       payload ->> '$.total' AS total,
       json_type(payload, '$.memo') AS memo_type
  FROM orders
 WHERE id IN (1001, 1002, 1004)
 ORDER BY id;
```

```text
id|tier|total|memo_type
1001|gold|42000|text
1002|silver|18000|NULL
1004|bronze|12500|null
```

`json_valid`도 확인해 둡니다. 같은 BLOB인데 flags에 따라 결과가 다릅니다.

```sql
SELECT json_valid(payload) AS v_default,
       json_valid(payload, 4) AS v_jsonb,
       json_valid(payload, 6) AS v_json5_or_jsonb
  FROM orders
 WHERE id = 1001;
```

```text
v_default|v_jsonb|v_json5_or_jsonb
0|1|1
```

### 6-2. CHECK(json_valid(payload, 6))은 텍스트 JSON도 통과시킨다

flags 6은 JSON5 텍스트도 허용하므로, JSONB 컬럼에 일반 텍스트 JSON을 그냥 넣어도 CHECK를 통과합니다.

```sql
INSERT INTO orders (id, payload) VALUES (1099, '{"status":"paid"}')
RETURNING id, typeof(payload) AS type;
```

```text
id|type
1099|text
```

```sql
DELETE FROM orders WHERE id = 1099;
```

BLOB(JSONB)만 받고 싶다면 `CHECK (typeof(payload) = 'blob' AND json_valid(payload, 8))`처럼 타입까지 확인합니다. 섞여 들어온 텍스트 JSON도 JSON 함수가 읽어 주므로 조회는 되지만, 저장 크기 이점은 사라집니다.

### 6-3. JSONB를 텍스트로, 수정은 jsonb_ 함수로

JSONB BLOB을 텍스트로 바꿀 때는 `json()`을 씁니다. `CAST(... AS TEXT)`는 BLOB 바이트를 글자로 읽어 버려 JSON 문자열이 되지 않습니다.

```sql
SELECT CAST(jsonb('{"a":1}') AS TEXT) = '{"a":1}' AS cast_ok,
       json(jsonb('{"a":1}')) = '{"a":1}' AS json_ok,
       typeof(json(jsonb('{"a":1}'))) AS json_type;
```

```text
cast_ok|json_ok|json_type
0|1|text
```

수정할 때 주의할 점이 있습니다. `json_` 접두사 함수는 입력이 JSONB여도 **텍스트 JSON**을 돌려주고, `jsonb_` 접두사 함수가 JSONB BLOB을 돌려줍니다. 3.46.1에서 직접 확인한 결과입니다.

```sql
SELECT typeof(json_set(jsonb('{"status":"paid"}'), '$.status', 'shipped')) AS json_set_type,
       typeof(jsonb_set(jsonb('{"status":"paid"}'), '$.status', 'shipped')) AS jsonb_set_type,
       json(jsonb_set(jsonb('{"status":"paid"}'), '$.status', 'shipped')) AS back_to_text;
```

```text
json_set_type|jsonb_set_type|back_to_text
text|blob|{"status":"shipped"}
```

JSONB 컬럼을 고칠 때는 `jsonb_set`·`jsonb_insert`·`jsonb_replace`·`jsonb_remove`·`jsonb_patch`를 쓰거나, `jsonb(json_set(payload, ...))`처럼 결과를 다시 `jsonb()`로 감싸 BLOB을 유지합니다.

읽기용으로 들여쓰기 출력이 필요하면 3.46.0부터 생긴 `json_pretty()`를 씁니다. 두 번째 인자로 들여쓰기 문자열을 정할 수 있습니다.

```sql
SELECT json_pretty('{"status":"paid","total":42000}') AS pretty;
```

```text
pretty
{
    "status": "paid",
    "total": 42000
}
```

## 7. 생성 컬럼과 인덱스 — 자주 찾는 값은 꺼내 두기

`json_extract(payload, '$.customer.tier') = 'gold'` 같은 조건을 쓸 때마다 SQLite는 행마다 `payload`를 파싱합니다. 자주 필터·정렬하는 값은 **생성 컬럼(generated column)** 으로 꺼내 두면, 일반 컬럼처럼 읽고 인덱스를 걸 수 있습니다. 생성 컬럼은 같은 행의 다른 컬럼에서 계산되는 읽기 전용 컬럼이고 SQLite 3.31.0부터 지원합니다.

- `VIRTUAL`: 읽을 때 계산합니다. 저장 공간을 쓰지 않고, 쓰기는 빠릅니다.
- `STORED`: 행을 쓸 때 계산해 컬럼에 저장합니다. 읽기는 그냥 값을 읽고, 쓰기 때 계산·저장 비용이 듭니다.
- `VIRTUAL`/`STORED`를 생략하면 `VIRTUAL`이 기본입니다.
- 식에는 결정적(deterministic) 함수만 쓸 수 있습니다. `json_extract` 같은 JSON 함수는 결정적이라 그대로 쓸 수 있지만, 서브쿼리·집계·윈도우 함수·테이블 함수는 쓸 수 없습니다.

기존 `orders` 테이블에 네 개의 VIRTUAL 생성 컬럼을 추가합니다.

```sql
ALTER TABLE orders ADD COLUMN customer_tier TEXT    GENERATED ALWAYS AS (json_extract(payload, '$.customer.tier')) VIRTUAL;
ALTER TABLE orders ADD COLUMN status        TEXT    GENERATED ALWAYS AS (json_extract(payload, '$.status'))        VIRTUAL;
ALTER TABLE orders ADD COLUMN total         INTEGER GENERATED ALWAYS AS (json_extract(payload, '$.total'))         VIRTUAL;
ALTER TABLE orders ADD COLUMN item_count    INTEGER GENERATED ALWAYS AS (json_array_length(payload, '$.items'))    VIRTUAL;
```

반면 `STORED`는 `ALTER TABLE ... ADD COLUMN`으로 추가할 수 없습니다.

```sql
ALTER TABLE orders ADD COLUMN customer_email TEXT GENERATED ALWAYS AS (json_extract(payload, '$.customer.email')) STORED;
```

```text
Runtime error near line 1: cannot add a STORED column
```

`STORED` 컬럼이 필요하면 새 테이블을 만들 때 `CREATE TABLE` 안에 선언하고 데이터를 복사해야 합니다(뒤에서 예를 듭니다). 생성 컬럼은 `PRAGMA table_info`에는 나오지 않고 `PRAGMA table_xinfo`에만 나옵니다. `hidden` 값이 2면 VIRTUAL, 3이면 STORED입니다.

```sql
SELECT COUNT(*) AS table_info_cols FROM pragma_table_info('orders');
```

```text
table_info_cols
2
```

```sql
SELECT cid, name, type, hidden
  FROM pragma_table_xinfo('orders')
 ORDER BY cid;
```

```text
cid|name|type|hidden
0|id|INTEGER|0
1|payload|BLOB|0
2|customer_tier|TEXT|2
3|status|TEXT|2
4|total|INTEGER|2
5|item_count|INTEGER|2
```

```sql
SELECT id, customer_tier, status, total, item_count
  FROM orders
 ORDER BY id;
```

```text
id|customer_tier|status|total|item_count
1001|gold|shipped|42000|2
1002|silver|paid|18000|1
1003|gold|refund|86000|1
1004|bronze|pending|12500|2
1005|silver|shipped|23500|2
1006|gold|paid|39000|1
```

### 7-1. 인덱스를 걸고 실행 계획 보기

먼저 `customer_tier`와 `status`에 인덱스를 만듭니다.

```sql
CREATE INDEX idx_orders_tier ON orders (customer_tier);
CREATE INDEX idx_orders_status ON orders (status);
```

이제 실행 계획(`EXPLAIN QUERY PLAN`)을 봅니다. `SEARCH ... USING INDEX`면 인덱스를 탄 것이고, `SCAN`이면 테이블 전체를 훑은 것입니다.

```sql
EXPLAIN QUERY PLAN
SELECT id, total FROM orders WHERE customer_tier = 'gold';
```

```text
QUERY PLAN
`--SEARCH orders USING INDEX idx_orders_tier (customer_tier=?)
```

```sql
EXPLAIN QUERY PLAN
SELECT id FROM orders WHERE json_extract(payload, '$.customer.tier') = 'gold';
```

```text
QUERY PLAN
`--SCAN orders
```

```sql
EXPLAIN QUERY PLAN
SELECT id FROM orders WHERE payload ->> '$.customer.tier' = 'gold';
```

```text
QUERY PLAN
`--SCAN orders
```

같은 조건인데 첫 번째만 인덱스를 탑니다. 인덱스는 `json_extract(...)` 식이 아니라 **생성 컬럼 `customer_tier`** 에 걸려 있으므로, 쿼리도 그 컬럼을 써야 합니다. 생성 컬럼 없이 추출식 자체에 인덱스를 거는 **표현식 인덱스**도 쓸 수 있습니다.

```sql
CREATE INDEX idx_orders_email_expr ON orders (json_extract(payload, '$.customer.email'));
```

```sql
EXPLAIN QUERY PLAN
SELECT id FROM orders WHERE json_extract(payload, '$.customer.email') = 'haneul@example.com';
```

```text
QUERY PLAN
`--SEARCH orders USING INDEX idx_orders_email_expr (<expr>=?)
```

```sql
EXPLAIN QUERY PLAN
SELECT id FROM orders WHERE payload ->> '$.customer.email' = 'haneul@example.com';
```

```text
QUERY PLAN
`--SCAN orders
```

표현식 인덱스는 쿼리 식과 **같은 식**이어야 매칭됩니다(공백이 조금 달라도 되지만 연산자와 경로 표기가 다르면 다른 식입니다). `json_extract`로 만든 인덱스는 `json_extract` 쿼리에만, `->>`로 만든 인덱스는 `->>` 쿼리에만 쓰입니다. 경로를 `$."customer"."email"`처럼 따옴표를 넣어도 다른 식으로 봅니다. 그래서 식이 길고 바뀌기 쉬우면 생성 컬럼으로 이름을 붙여 두는 편이 안전합니다.

### 7-2. 정렬까지 인덱스로 — 복합 인덱스

`WHERE status = 'paid' ORDER BY total DESC`처럼 거르고 정렬하는 쿼리를 봅니다.

```sql
EXPLAIN QUERY PLAN
SELECT id, total FROM orders WHERE status = 'paid' ORDER BY total DESC;
```

```text
QUERY PLAN
|--SEARCH orders USING INDEX idx_orders_status (status=?)
`--USE TEMP B-TREE FOR ORDER BY
```

인덱스로 `paid`만 찾고, 정렬은 임시 B-트리(`USE TEMP B-TREE FOR ORDER BY`)로 따로 합니다. `(status, total DESC)` 복합 인덱스를 만들면 정렬까지 인덱스 순서로 끝납니다.

```sql
CREATE INDEX idx_orders_status_total ON orders (status, total DESC);
```

```sql
EXPLAIN QUERY PLAN
SELECT id, total FROM orders WHERE status = 'paid' ORDER BY total DESC;
```

```text
QUERY PLAN
`--SEARCH orders USING INDEX idx_orders_status_total (status=?)
```

`customer_tier`도 마찬가지로 `(customer_tier, total DESC)` 인덱스를 만들면 정렬용 임시 B-트리가 사라집니다.

```sql
CREATE INDEX idx_orders_tier_total ON orders (customer_tier, total DESC);
```

```sql
EXPLAIN QUERY PLAN
SELECT id, total FROM orders WHERE customer_tier = 'gold' ORDER BY total DESC;
```

```text
QUERY PLAN
`--SEARCH orders USING INDEX idx_orders_tier_total (customer_tier=?)
```

복합 인덱스는 왼쪽 컬럼만 쓰는 조건에도 쓰입니다(왼쪽 접두사 규칙). 그래서 단일 컬럼 인덱스 `idx_orders_tier`, `idx_orders_status`는 이제 사실상 겹칩니다. 지워도 조건 쿼리가 계속 복합 인덱스를 타는지 확인합니다.

```sql
DROP INDEX idx_orders_tier;
DROP INDEX idx_orders_status;
```

```sql
EXPLAIN QUERY PLAN
SELECT id FROM orders WHERE customer_tier = 'gold';
```

```text
QUERY PLAN
`--SEARCH orders USING INDEX idx_orders_tier_total (customer_tier=?)
```

```sql
SELECT name FROM sqlite_master WHERE type = 'index' AND tbl_name = 'orders' ORDER BY name;
```

```text
name
idx_orders_email_expr
idx_orders_status_total
idx_orders_tier_total
```

### 7-3. payload를 고치면 생성 컬럼도 따라 바뀐다

생성 컬럼은 직접 `UPDATE`할 수 없고, 원본 `payload`를 바꾸면 자동으로 다시 계산됩니다. 1004번 고객 등급을 `bronze`에서 `vip`로 바꿔 봅니다.

```sql
UPDATE orders
   SET payload = jsonb_set(payload, '$.customer.tier', 'vip')
 WHERE id = 1004
 RETURNING id, customer_tier, typeof(payload) AS type;
```

```text
id|customer_tier|type
1004|vip|blob
```

```sql
UPDATE orders SET customer_tier = 'vip' WHERE id = 1004;
```

```text
Parse error near line 1: cannot UPDATE generated column "customer_tier"
```

생성 컬럼을 직접 바꾸려 하면 오류가 납니다. 다시 `bronze`로 되돌려 원래 데이터로 맞춰 둡니다.

```sql
UPDATE orders
   SET payload = jsonb_set(payload, '$.customer.tier', 'bronze')
 WHERE id = 1004
 RETURNING id, customer_tier, typeof(payload) AS type;
```

```text
id|customer_tier|type
1004|bronze|blob
```

### 7-4. STORED 생성 컬럼이 필요할 때

기존 테이블에 추가할 수는 없지만, 새 테이블을 만들 때는 `STORED`를 쓸 수 있습니다. `orders_stored`라는 비교용 테이블에 `customer_tier`와 `total`을 STORED로 선언하고, `orders`의 JSONB를 그대로 복사합니다.

```sql
CREATE TABLE orders_stored (
  id            INTEGER PRIMARY KEY,
  payload       BLOB NOT NULL CHECK (json_valid(payload, 6)),
  customer_tier TEXT    GENERATED ALWAYS AS (json_extract(payload, '$.customer.tier')) STORED,
  total         INTEGER GENERATED ALWAYS AS (json_extract(payload, '$.total'))         STORED
);
INSERT INTO orders_stored (id, payload) SELECT id, payload FROM orders;
CREATE INDEX idx_orders_stored_tier ON orders_stored (customer_tier);
```

```sql
SELECT name, type, hidden FROM pragma_table_xinfo('orders_stored') ORDER BY cid;
```

```text
name|type|hidden
id|INTEGER|0
payload|BLOB|0
customer_tier|TEXT|3
total|INTEGER|3
```

```sql
SELECT id, customer_tier, total
  FROM orders_stored
 WHERE customer_tier = 'gold'
 ORDER BY total DESC;
```

```text
id|customer_tier|total
1003|gold|86000
1001|gold|42000
1006|gold|39000
```

두 방식의 차이를 정리하면 이렇습니다.

| 항목 | VIRTUAL | STORED |
|---|---|---|
| 계산 시점 | 읽을 때 | INSERT·UPDATE로 행을 쓸 때 |
| 저장 공간 | 쓰지 않음 | 컬럼만큼 추가로 사용 |
| 읽기 | 식을 다시 계산 | 저장된 값을 그대로 읽음 |
| 쓰기 | 계산 비용 없음 | 계산·저장 비용 있음 |
| 기존 테이블에 `ALTER TABLE ADD COLUMN` | 가능 | 불가(`cannot add a STORED column`) |
| 인덱스 | 가능(내부적으로 표현식 인덱스) | 일반 컬럼 인덱스 |
| `PRAGMA table_xinfo`의 hidden 값 | 2 | 3 |

자주 읽고 거의 안 바뀌는 값이면 STORED + 인덱스가 유리하고, 조금씩 자주 바뀌거나 테이블에 나중에 추가해야 하면 VIRTUAL이 편합니다. 어느 쪽이든 JSON 경로 추출이 인덱스 식과 정확히 같아야 인덱스를 탄다는 점은 같습니다. 이 글의 나머지 예제는 `orders`(VIRTUAL) 테이블로 이어 갑니다.

## 8. 실전 예제 — 주문 대시보드 쿼리

이제 생성 컬럼과 `json_each`를 섞어 실제로 볼 법한 조회를 만듭니다.

### 8-1. 상태별 주문 수와 금액

```sql
SELECT status, COUNT(*) AS orders, SUM(total) AS amount
  FROM orders
 GROUP BY status
 ORDER BY status;
```

```text
status|orders|amount
paid|2|57000
pending|1|12500
refund|1|86000
shipped|2|65500
```

`status`와 `total`이 생성 컬럼이라 `payload`를 파싱하지 않고 일반 컬럼처럼 집계합니다. 생성 컬럼이 없었다면 `json_extract(payload, '$.status')`를 세 번 반복해 써야 했을 식입니다.

### 8-2. 유효 주문의 등급별 매출

`paid`와 `shipped`만 유효 주문으로 보고 등급별로 묶습니다.

```sql
SELECT customer_tier AS tier,
       COUNT(*) AS orders,
       SUM(total) AS revenue
  FROM orders
 WHERE status IN ('paid', 'shipped')
 GROUP BY customer_tier
 ORDER BY revenue DESC;
```

```text
tier|orders|revenue
gold|2|81000
silver|2|41500
```

### 8-3. 베스트 상품 — 배열을 펼쳐 집계

```sql
SELECT json_extract(i.value, '$.sku') AS sku,
       json_extract(i.value, '$.name') AS name,
       SUM(json_extract(i.value, '$.qty')) AS qty,
       SUM(json_extract(i.value, '$.qty') * json_extract(i.value, '$.price')) AS revenue
  FROM orders AS o,
       json_each(o.payload, '$.items') AS i
 WHERE o.status IN ('paid', 'shipped')
 GROUP BY sku, name
 ORDER BY revenue DESC, sku;
```

```text
sku|name|qty|revenue
KB-01|기계식 키보드|2|78000
HP-03|헤드셋|1|21000
MS-10|무선 마우스|1|18000
CB-02|USB-C 케이블|1|3000
MP-01|마우스 패드|1|2500
```

### 8-4. 쿠폰을 쓴 주문 — key가 있는지와 값이 null인지 구분

`coupon` 값이 문자열인 주문만 찾으므로 `json_type(payload, '$.coupon') = 'text'`로 거릅니다. `coupon`이 `null`이거나 키가 없는 주문은 여기서 빠집니다.

```sql
SELECT id, json_extract(payload, '$.coupon') AS coupon, total
  FROM orders
 WHERE json_type(payload, '$.coupon') = 'text'
 ORDER BY id;
```

```text
id|coupon|total
1002|WELCOME|18000
1005|WELCOME|23500
```

### 8-5. 생성 컬럼과 실제 배열 길이 대조

생성 컬럼 `item_count`가 실제 `items` 길이와 어긋난 행이 몇 개인지 셉니다.

```sql
SELECT COUNT(*) AS mismatched
  FROM orders
 WHERE item_count <> json_array_length(payload, '$.items');
```

```text
mismatched
0
```

결과가 0이면 생성 컬럼과 `payload`가 모두 맞게 유지되고 있다는 뜻입니다.

## 9. 자주 겪는 오류와 해결

| 메시지·증상 | 원인 | 해결 |
|---|---|---|
| `malformed JSON` | JSON 함수에 잘못된 JSON 텍스트를 줬거나, `json_extract`가 돌려준 일반 텍스트를 다시 JSON 함수(`json_type(json_extract(...))` 등)에 넣음 | 입력을 `CHECK (json_valid(payload))`로 막고, `json_type(JSON, 경로)`처럼 원본 JSON과 경로를 직접 넘김 |
| `bad JSON path: '$a'` | 경로가 `$`로 시작하지 않거나 형식이 틀림(`$[1:3]` 같은 슬라이스는 없음) | `$.a`, `$.items[0]`, `$."zip code"` 형식으로 씀 |
| `CHECK constraint failed: json_valid(payload) (19)` | TEXT JSON만 허용하는 CHECK에 JSONB BLOB을 넣음(또는 잘못된 JSON) | JSONB용 테이블은 `CHECK (json_valid(payload, 6))`, BLOB만 강제하려면 `typeof(payload) = 'blob'`도 확인 |
| `cannot add a STORED column` | `ALTER TABLE ... ADD COLUMN`으로 STORED 생성 컬럼을 추가함 | VIRTUAL로 추가하거나, 새 테이블에 STORED로 선언하고 데이터를 복사 |
| `cannot UPDATE generated column "customer_tier"` | 생성 컬럼을 직접 UPDATE | 원본 `payload`를 `json_set`·`jsonb_set`으로 고침 |
| `non-deterministic functions prohibited in generated columns` | 생성 컬럼 식에 `random()` 같은 비결정 함수를 씀 | 결정적 함수만 사용 |
| `->` 비교가 0 또는 조건이 전부 참 | `->`는 따옴표 붙은 JSON 텍스트를 돌려줌(TEXT는 숫자보다 큼) | 비교·정렬·집계에는 `->>` 또는 `json_extract` |
| 배열에 객체를 넣었는데 문자열이 됨 | 값 인자 TEXT는 JSON처럼 생겼어도 문자열로 들어감 | `json('...')`, `json_object(...)`, `->` 결과를 넘김(`->>` 결과는 TEXT) |
| 인덱스를 만들었는데 계획이 `SCAN` | 쿼리 식이 인덱스·생성 컬럼과 다름(다른 연산자, 다른 경로 표기, 생성 컬럼 대신 `json_extract`) | 쿼리가 생성 컬럼을 쓰거나, 인덱스와 같은 식을 씀. `EXPLAIN QUERY PLAN`으로 확인 |
| `json_valid(jsonb(...))`가 0 | 기본 flags=1은 엄격한 JSON 텍스트만 봄 | JSONB는 `json_valid(X, 4)`·`6`·`8` |
| `json_error_position('{"a":1,}')`가 0 | 이 함수는 JSON5도 유효로 봄(끝 쉼표 허용) | 엄격 검사는 `json_valid(X, 1)`. `json_error_position`은 3.42+ |
| JSON null과 없는 키가 둘 다 NULL | `json_extract`는 둘 다 SQL NULL로 돌려줌 | `json_type(JSON, 경로)`로 구분(SQL NULL 대 `'null'`) |
| `json_set` 뒤 저장 타입이 text로 바뀜 | `json_` 함수는 입력이 JSONB여도 텍스트 JSON을 반환 | `jsonb_set`·`jsonb_patch` 등 `jsonb_` 함수 또는 `jsonb(json_set(...))` |

`json_error_position`은 1부터 세는 오류 위치를 돌려줍니다. 끝 쉼표는 JSON5라서 0이 나오고, 값이 빠지면 6, 닫는 괄호가 없으면 문자열 길이+1(7)이 나옵니다.

```sql
SELECT json_error_position('{"a":1,}') AS trailing_comma,
       json_error_position('{"a":}') AS no_value,
       json_error_position('{"a":1') AS no_brace,
       json_error_position('{"a":1}') AS ok;
```

```text
trailing_comma|no_value|no_brace|ok
0|6|7|0
```

## 10. 마무리 — 하려는 일별 한 줄과 점검표

### 10-1. 하려는 일별 SQL 한 줄

| 하려는 일 | SQL |
|---|---|
| 문자열·숫자 값 꺼내기 | `json_extract(payload, '$.customer.tier')` 또는 `payload ->> '$.customer.tier'` |
| JSON 조각(따옴표 포함) 꺼내기 | `payload -> '$.items'` |
| 배열 첫·마지막 요소 | `json_extract(payload, '$.items[0]')`, `json_extract(payload, '$.items[#-1]')` |
| 공백 있는 키 | `json_extract(payload, '$."shipping"."zip code"')` |
| 키 없음과 JSON null 구분 | `json_type(payload, '$.memo') IS NULL`, `json_type(payload, '$.memo') = 'null'` |
| 배열 펼치기 | `FROM orders AS o, json_each(o.payload, '$.items') AS i` |
| 배열 길이 | `json_array_length(payload, '$.items')` |
| 배열·객체로 모으기 | `json_group_array(x ORDER BY key)`, `json_group_object(k, v)` |
| 값 바꾸기·추가 | `json_set(payload, '$.status', 'shipped')` |
| 없는 키만 추가 / 있는 키만 바꾸기 | `json_insert(...)`, `json_replace(...)` |
| 객체 추가(문자열 아님) | `json_set(payload, '$.items[#]', json('{"sku":"CB-02"}'))` |
| 키 삭제 | `json_remove(payload, '$.memo')`, `json_patch(payload, '{"memo":null}')` |
| 병합 패치 | `json_patch(payload, '{"status":"refund"}')` |
| JSONB로 저장 | `jsonb(payload)`, 수정은 `jsonb_set`·`jsonb_patch` |
| JSONB를 텍스트로 | `json(payload)` |
| JSON 유효성 검사 | `json_valid(payload)`, JSONB 포함은 `json_valid(payload, 6)` |
| 생성 컬럼 추가(기존 테이블) | `ALTER TABLE t ADD COLUMN tier TEXT GENERATED ALWAYS AS (json_extract(payload, '$.tier')) VIRTUAL;` |
| 생성 컬럼 인덱스 | `CREATE INDEX idx_t ON t (tier);` |
| 실행 계획 확인 | `EXPLAIN QUERY PLAN SELECT ...` |

### 10-2. 발행 전에 내 쿼리 점검표

1. JSON 컬럼에 `CHECK (json_valid(payload))`를 걸었는가(JSONB를 섞는다면 `json_valid(payload, 6)`).
2. `WHERE`·`ORDER BY`·집계에 `->`를 쓰지 않고 `->>` 또는 `json_extract`를 썼는가.
3. 문자열 키에 공백·특수문자가 있으면 `$."키"`로 감쌌는가.
4. "키 없음"과 "JSON null"을 구분해야 하는 곳에 `json_type(JSON, 경로)`를 썼는가.
5. `json_set`·`json_insert`에 객체를 넣을 때 `json(...)`이나 `->` 결과를 넘겼는가.
6. JSONB 컬럼을 고칠 때 `jsonb_` 함수로 결과 타입이 BLOB으로 유지되는가.
7. 자주 거르는 JSON 값은 생성 컬럼으로 꺼냈는가. 기존 테이블에는 `VIRTUAL`만 추가 가능한가.
8. 쿼리가 생성 컬럼(또는 인덱스 식)을 글자까지 똑같이 쓰는지 `EXPLAIN QUERY PLAN`으로 확인했는가.
9. 정렬까지 인덱스로 처리하려면 `(조건 컬럼, 정렬 컬럼 DESC)` 복합 인덱스를 고려했는가.
10. 생성 컬럼은 직접 UPDATE하지 않고 원본 `payload`를 고치는가.

JSON을 SQLite에 넣으면 스키마를 자주 바꾸지 않고도 필드를 늘릴 수 있지만, 값을 꺼내는 순간부터는 타입과 인덱스가 일반 컬럼과 똑같이 중요해집니다. 오늘 확인한 핵심은 세 가지입니다. 비교에는 `->>`·`json_extract`를 쓰고 `->`는 JSON 조각용으로만 쓸 것, 자주 찾는 값은 생성 컬럼으로 꺼내 인덱스와 식을 정확히 맞출 것, 그리고 JSONB와 생성 컬럼은 `CHECK`·`ALTER TABLE` 제약을 함께 확인할 것입니다. 실제 배포 전에는 `EXPLAIN QUERY PLAN`과 `PRAGMA integrity_check`로 한 번 더 확인해 보세요.

### 참고

- SQLite 공식 문서 — JSON Functions And Operators: https://sqlite.org/json1.html
- SQLite 공식 문서 — Generated Columns: https://sqlite.org/gencol.html
- SQLite 공식 문서 — Indexes On Expressions: https://sqlite.org/expridx.html
- SQLite 공식 문서 — Built-In Aggregate Functions: https://sqlite.org/lang_aggfunc.html
- SQLite 공식 문서 — ALTER TABLE: https://sqlite.org/lang_altertable.html
