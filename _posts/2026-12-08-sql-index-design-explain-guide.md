---
layout: single
title: "[Database] SQL 인덱스 설계: 느린 쿼리를 빠르게 만드는 원리와 EXPLAIN"
excerpt: "B-Tree 인덱스 동작 원리부터 복합 인덱스 컬럼 순서, EXPLAIN 실행계획 읽는 법, 인덱스가 안 타는 대표적인 실수까지 실무 예제로 정리합니다."
classes: wide
toc: true
categories: [Database]
tags: [데이터베이스, SQL]
---

안녕하세요! 오늘은 데이터베이스 실무에서 가장 자주 만나는 주제, **인덱스(Index)** 입니다.

처음에는 잘 돌아가던 서비스가 어느 순간부터 느려집니다. 회원 테이블 5만 건일 때 0.01초 걸리던 로그인 쿼리가, 200만 건이 되니 3초를 넘깁니다. 이때 대부분의 원인은 서버 사양이 아니라 **"인덱스 하나가 없어서"** 입니다. 그리고 반대로, 인덱스를 너무 많이 만들었다가 INSERT가 느려지는 경우도 흔합니다.

이 글에서는 인덱스가 **왜** 빠른지(B-Tree 구조), **어떻게** 설계하는지(카디널리티, 복합 인덱스 컬럼 순서), 그리고 **왜 내 인덱스가 안 타는지**(EXPLAIN 읽는 법과 5가지 단골 실수)를 실무 예제로 정리하겠습니다. 예제는 MySQL 8.0 기준이고, PostgreSQL과 다른 점은 필요한 곳에서 짚어 드립니다.

---

## 🚦 1. 인덱스가 필요한 이유: Full Table Scan vs Index Scan

[![인덱스가 없을 때와 있을 때 읽는 페이지 수 비교](/assets/images/diagrams/index-full-scan-vs-index-scan.png)](/assets/images/diagrams/index-full-scan-vs-index-scan.png)

*같은 1행을 찾아도 인덱스가 없으면 1,000페이지, 있으면 4페이지를 읽는다.*

### 책 뒤의 색인을 떠올려 봅시다

두꺼운 책에서 "정규화"라는 단어를 찾는다고 해봅시다.

- **색인이 없을 때**: 1페이지부터 끝까지 한 장씩 넘기며 찾습니다. 이것이 **Full Table Scan**(전체 테이블 스캔)입니다.
- **색인이 있을 때**: 뒤쪽 색인에서 "정규화 ... 132p, 208p"를 찾고 그 페이지만 폅니다. 이것이 **Index Scan**입니다.

DB도 똑같습니다. 인덱스가 없으면 조건에 맞는 행을 찾기 위해 **테이블의 모든 행을 읽습니다.** 인덱스가 있으면 조건에 해당하는 위치를 곧바로 계산해서 그 근처만 읽습니다.

```sql
-- 인덱스가 없다면? → 200만 행을 전부 읽는다
SELECT id, email, name
FROM users
WHERE email = 'kang@example.com';
```

### 순차 읽기와 랜덤 읽기, 그리고 왜 B-Tree인가

여기서 한 가지 짚고 갑시다. 테이블은 디스크(또는 버퍼 풀)에 **페이지(page, InnoDB 기본 16KB)** 단위로 저장됩니다. Full Table Scan은 페이지를 **순서대로** 읽습니다. 순차 읽기는 디스크가 가장 잘하는 일이라 꽤 빠릅니다. 문제는 **읽는 양**입니다.

| 구분 | 읽는 페이지 | 디스크 접근 방식 | 건수가 늘면 |
|---|---|---|---|
| Full Table Scan | 테이블 전체 페이지 | 순차 | 행 수에 **비례**해서 느려짐 |
| Index Scan | 인덱스 경로 + 해당 행 | 랜덤(일부) | 조건에 맞는 행 수에 비례 |

그래서 인덱스의 목표는 **"읽을 페이지 수를 줄이는 것"** 입니다. 전체 200만 건 중 1건을 찾는데 200만 건을 읽는 것은 낭비이니까요.

> 💡 반대로, 전체 행의 상당 부분(대략 20~30% 이상)을 읽어야 하는 쿼리라면 인덱스를 타는 것이 오히려 손해일 수 있습니다. 인덱스로 위치를 찾아 한 행씩 랜덤하게 접근하는 비용이, 그냥 순차로 쭉 읽는 비용보다 커지기 때문입니다. 옵티마이저가 이 판단을 하고, 그래서 `WHERE created_at > '2000-01-01'` 같은 조건은 인덱스가 있어도 전체 스캔을 택하기도 합니다.

### B-Tree 인덱스의 구조 (직관적으로)

[![B-Tree 인덱스 탐색 흐름: 루트에서 브랜치, 리프로 내려가 행을 찾는다](/assets/images/diagrams/index-btree-lookup.png)](/assets/images/diagrams/index-btree-lookup.png)

*루트 → 브랜치 → 리프로 내려가며 범위를 좁히고, 마지막에 실제 행을 한 번 더 읽는다.*

MySQL InnoDB의 기본 인덱스는 **B+Tree**입니다. 이름은 어렵지만 구조는 단순합니다.

```
                 [ 500 | 1500 ]              ← 루트 노드 (구간 안내)
                /      |       \
        [100|300]   [700|1100]  [1800|2200]  ← 중간 노드
        /   |   \    /   |   \    /   |   \
     리프 노드들: 정렬된 (키, 행 위치) 목록 + 옆 노드와 연결된 링크
```

핵심 성질 네 가지만 기억하면 됩니다.

1. **항상 정렬되어 있습니다.** 그래서 `=` 뿐 아니라 범위(`>`, `<`, `BETWEEN`)와 정렬(`ORDER BY`)에도 쓸 수 있습니다.
2. **균형 잡힌 트리입니다.** 어떤 값을 찾아도 루트에서 리프까지 깊이가 같습니다. 100만 건이라도 깊이가 3~4단계면 도달합니다. (대략 1,000 × 1,000이면 100만이니, 3단계로 충분합니다. 실제 깊이는 페이지 크기와 키 길이에 따라 달라집니다.)
3. **리프 노드끼리 연결되어 있습니다.** 범위 조회 시 리프를 따라 옆으로 이동하면 됩니다.
4. **InnoDB는 리프에 "행 위치"가 아니라 "기본키 값"을 저장합니다.** 왜냐하면 InnoDB의 테이블 자체가 기본키 순서로 정렬된 **클러스터형 인덱스(clustered index)** 이기 때문입니다.

이 4번이 실무에서 중요합니다. 보조 인덱스로 `email`을 찾으면, 리프에서 **기본키(id)를 얻고**, 그 id로 클러스터형 인덱스를 다시 찾아 실제 행을 읽습니다. 이 과정을 **"북마크 룩업"** 또는 "테이블 룩업"이라고 부릅니다. 인덱스 스캔 + 행마다 한 번씩 랜덤 접근이 일어나는 것이죠. 그래서 실행계획의 `Extra`에 `Using index`(커버링 인덱스)가 뜨는지가 그렇게 중요합니다. 뒤에서 다시 다룹니다.

---

## 🧱 2. CREATE INDEX 기본 문법과 카디널리티

### 가장 기본 형태

```sql
-- 단일 컬럼 인덱스
CREATE INDEX idx_users_email ON users (email);

-- 유니크 인덱스 (중복을 막는 제약 + 인덱스)
CREATE UNIQUE INDEX uq_users_email ON users (email);

-- 이름 붙이지 않고 테이블 정의에 함께
ALTER TABLE users ADD INDEX idx_users_email (email);

-- 인덱스 확인 (Cardinality도 함께 나옵니다)
SHOW INDEX FROM users;

-- 인덱스 삭제
DROP INDEX idx_users_email ON users;
```

> ⚠️ MySQL 8.0에서는 기본적으로 `CREATE INDEX`가 **온라인**으로 동작해(`ALGORITHM=INPLACE`) 대부분의 DML을 막지 않습니다. 하지만 대용량 테이블에서는 여전히 시간이 걸리고, 락과 부하가 생길 수 있습니다. 운영 DB에 인덱스를 추가할 때는 트래픽이 적은 시간대에 하고, 먼저 스테이징에서 소요 시간을 재 보세요. PostgreSQL은 `CREATE INDEX CONCURRENTLY`를 쓰면 쓰기 락 없이 만들 수 있습니다(단, 트랜잭션 블록 안에서는 실행 불가).

### 카디널리티(Cardinality)란?

`SHOW INDEX FROM users;`를 실행하면 `Cardinality`라는 열이 나옵니다.

| Table | Key_name | Column_name | Cardinality |
|---|---|---|---|
| users | PRIMARY | id | 2001432 |
| users | idx_users_email | email | 1998870 |
| users | idx_users_gender | gender | 2 |
| users | idx_users_city | city | 37 |

**카디널리티는 "그 컬럼에 서로 다른 값이 몇 개 있는가"** 입니다.

- `email`: 200만 행에 거의 200만 가지 값 → **높은 카디널리티**
- `gender`: 남/여 2가지 값 → **낮은 카디널리티**

인덱스는 **카디널리티가 높은 컬럼**에서 효과가 큽니다. `gender = 'M'`이라는 조건은 전체의 절반을 고르는 조건이니, 인덱스로 절반을 찾아 절반을 랜덤 접근하는 것보다 그냥 전체를 순차로 읽는 게 빠릅니다. 반면 `email = '...'`은 200만 건 중 1건으로 좁혀 주니 극적으로 빠릅니다.

> 📌 `Cardinality` 값은 **정확한 값이 아니라 통계 추정치**입니다. InnoDB는 인덱스 페이지 일부를 샘플링해서 어림합니다. 그래서 실제와 다를 수 있고, 데이터가 크게 바뀐 뒤에는 `ANALYZE TABLE users;`로 통계를 갱신해 주면 옵티마이저가 더 나은 판단을 합니다. (PostgreSQL은 autovacuum/autoanalyze가 통계를 관리합니다.)

### 선택도(Selectivity)로 판단하기

카디널리티를 행 수로 나눈 값이 **선택도**입니다.

```
선택도 = Cardinality / 전체 행 수
```

- `email`: 1,998,870 / 2,001,432 ≈ **0.999** → 매우 좋음
- `city`: 37 / 2,001,432 ≈ **0.00002** → 단독으로는 나쁨

실무 규칙으로는 **선택도가 0.1(10%)보다 훨씬 높은**, 즉 결과가 전체의 몇 % 이내로 좁혀지는 컬럼을 인덱스 후보로 봅니다. 다만 이건 경험칙일 뿐이고, 최종 판단은 데이터 분포와 옵티마이저의 비용 계산이 합니다. `city`처럼 선택도가 낮아도 `WHERE city = '서울' AND status = 'active'`처럼 **다른 컬럼과 묶으면** 충분히 유용해집니다. 이게 복합 인덱스 이야기입니다.

### 어떤 컬럼을 후보로 볼까

1. **WHERE 절에 자주 등장하는 컬럼**
2. **JOIN의 연결 키** (외래 키 컬럼 — MySQL은 FK를 만들면 인덱스가 자동 생성됩니다)
3. **ORDER BY / GROUP BY에 자주 쓰는 컬럼**
4. **카디널리티가 높은 컬럼**

그리고 **자주 실행되는 쿼리**부터 보세요. 하루에 한 번 도는 배치 쿼리보다, 초당 수백 번 도는 로그인 쿼리에 인덱스 하나를 거는 것이 효과가 훨씬 큽니다. MySQL에서는 `performance_schema`나 슬로우 쿼리 로그(`slow_query_log`)로 실제 느린 쿼리를 먼저 찾는 것이 순서입니다.

```sql
-- MySQL: 슬로우 쿼리 켜기
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;   -- 1초 넘는 쿼리를 기록
```

---

## 🧩 3. 복합 인덱스(Composite Index)의 컬럼 순서

### 두 개 이상의 컬럼을 한 인덱스에

```sql
CREATE INDEX idx_orders_user_status_created
  ON orders (user_id, status, created_at);
```

복합 인덱스는 **전화번호부**와 같습니다. 성씨로 정렬하고, 같은 성씨 안에서 이름으로 정렬한 구조죠. 그래서 **앞에서부터 순서대로**만 쓸 수 있습니다. 이것을 **선두 컬럼 규칙(leftmost prefix rule)** 이라고 합니다.

`(user_id, status, created_at)` 인덱스가 있을 때:

| WHERE 조건 | 인덱스 사용 가능? | 설명 |
|---|---|---|
| `user_id = 7` | ✅ | 선두 컬럼 사용 |
| `user_id = 7 AND status = 'PAID'` | ✅ | 앞 두 개 사용 |
| `user_id = 7 AND status = 'PAID' AND created_at > '2026-12-01'` | ✅ | 세 개 모두 사용 |
| `status = 'PAID'` | ❌ | 선두 컬럼이 빠짐 |
| `status = 'PAID' AND created_at > '...'` | ❌ | 선두 컬럼이 빠짐 |
| `created_at > '...'` | ❌ | 선두 컬럼이 빠짐 |

`status`만으로 검색하는 쿼리가 많다면, `(user_id, status, ...)` 인덱스로는 도움이 안 됩니다. 그때는 `(status, ...)`로 시작하는 별도 인덱스가 필요합니다. **"인덱스는 쿼리가 아니라 쿼리 패턴에 맞춰 만든다"** 는 말이 여기서 나옵니다.

### 순서를 정하는 3가지 규칙

**규칙 1. `=` 조건 컬럼을 앞에, 범위 조건 컬럼을 뒤에.**

```sql
-- 이 쿼리에는 (status, created_at) 순서가 좋습니다
SELECT * FROM orders
WHERE status = 'PAID'
  AND created_at >= '2026-12-01';
```

이유는 이렇습니다. 인덱스에서 `status = 'PAID'`로 좁힌 뒤, 그 안에서 `created_at`이 정렬되어 있으면 범위를 한 번에 잘라낼 수 있습니다. 반대로 `(created_at, status)` 순서라면 `created_at` 범위를 먼저 훑으면서 각각의 `status`를 확인해야 하고, 뒤쪽 컬럼은 **정렬된 구간 탐색**에 쓰이지 못합니다.

**규칙 2. 범위 조건 뒤의 컬럼은 "탐색"에는 못 쓰지만, 완전히 버려지지는 않습니다.**

`(user_id, created_at, status)` 인덱스에 `WHERE user_id = 7 AND created_at > '2026-12-01' AND status = 'PAID'`를 실행하면, `status`는 범위 뒤에 있어 인덱스 탐색 범위를 좁히는 데는 쓰이지 못합니다. 대신 MySQL 8.0은 **인덱스 조건 푸시다운(ICP, Index Condition Pushdown)** 으로 인덱스 페이지 안에서 `status`를 미리 걸러, 불필요한 행 룩업을 줄입니다. 실행계획의 `Extra`에 `Using index condition`이 뜨면 이 동작입니다. 도움은 되지만, **컬럼 순서를 잘못 잡은 것을 완전히 만회하지는 못합니다.**

**규칙 3. 모든 조건이 `=`이라면, 그들 사이의 순서는 크게 중요하지 않습니다.**

```sql
WHERE user_id = 7 AND status = 'PAID'
-- (user_id, status)든 (status, user_id)든 둘 다 동등하게 사용됩니다
```

`=`로 값이 고정되면 그 다음 컬럼으로 바로 넘어갈 수 있기 때문입니다. 다만 **카디널리티가 높은 컬럼을 앞에** 두는 것이 통상 유리하고(더 빨리 좁혀짐), 무엇보다 **`ORDER BY`와 `GROUP BY`를 함께 고려**해야 합니다.

### ORDER BY까지 생각한 순서

```sql
SELECT id, total_price, created_at
FROM orders
WHERE user_id = 7 AND status = 'PAID'
ORDER BY created_at DESC
LIMIT 20;
```

이 쿼리에 `(user_id, status, created_at)` 인덱스가 있으면, `user_id`와 `status`가 고정된 상태에서 `created_at`이 이미 정렬되어 있습니다. 그래서 **정렬 작업 없이** 앞의 20건만 읽고 끝낼 수 있습니다. 실행계획에서 `Using filesort`가 사라집니다. 이것이 "인덱스가 정렬까지 대신 해 주는" 경우입니다.

> 💡 정렬 방향이 섞이면(`ORDER BY a ASC, b DESC`) 예전 MySQL에서는 인덱스를 못 썼지만, **MySQL 8.0부터는 내림차순 인덱스**를 지원합니다. `CREATE INDEX idx ON t (a ASC, b DESC);`처럼 만들 수 있습니다. PostgreSQL도 `CREATE INDEX ... (a ASC, b DESC)`를 지원합니다.

### 카디널리티가 낮은 컬럼도 복합 인덱스에서는 살아난다

앞에서 `gender`는 인덱스로 별로라고 했습니다. 하지만 이런 쿼리라면 이야기가 달라집니다.

```sql
SELECT id, name, created_at
FROM users
WHERE gender = 'F' AND city = '서울' AND created_at > '2026-01-01'
ORDER BY created_at DESC
LIMIT 50;
```

`(gender, city, created_at)`는 `gender`로 절반을, `city`로 다시 좁히고, `created_at` 범위와 정렬까지 처리합니다. 단독으로는 힘든 컬럼들이 **조합되면 충분히 쓸 만해집니다.** 복합 인덱스의 진짜 가치가 여기에 있습니다.

### 커버링 인덱스(Covering Index)

쿼리가 필요로 하는 컬럼이 **모두 인덱스 안에 있으면**, 테이블 룩업 없이 인덱스만 읽고 끝낼 수 있습니다.

```sql
-- 인덱스: (user_id, status, created_at)
SELECT created_at FROM orders WHERE user_id = 7 AND status = 'PAID';
```

`Extra`에 **`Using index`** 가 뜨면 커버링 인덱스가 동작한 것입니다. 랜덤 I/O가 사라지므로 큰 폭의 개선이 생깁니다. 목록 화면처럼 "많이 조회되지만 컬럼은 몇 개뿐"인 쿼리에 특히 효과적입니다.

> ⚠️ InnoDB에서는 보조 인덱스에 기본키가 자동 포함되므로, `SELECT id`는 커버링이 됩니다. 반대로 `SELECT *`는 절대 커버링이 될 수 없습니다. `SELECT *`를 습관적으로 쓰지 말라는 이유 중 하나입니다.

---

## 🔍 4. EXPLAIN 실행계획 읽는 법

이제 실제로 인덱스가 타는지 확인하는 방법입니다. 쿼리 앞에 `EXPLAIN`만 붙이면 됩니다.

```sql
EXPLAIN
SELECT id, email, name
FROM users
WHERE email = 'kang@example.com';
```

출력 예시(값은 상황에 따라 달라집니다):

| id | select_type | table | type | possible_keys | key | key_len | ref | rows | filtered | Extra |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | SIMPLE | users | const | uq_users_email | uq_users_email | 202 | const | 1 | 100.00 | Using index |

컬럼이 많아 보이지만, 실무에서 보는 것은 사실 **다섯 개**입니다: `type`, `key`, `rows`, `filtered`, `Extra`.

### `type`: 접근 방식 (가장 중요)

`type`은 "이 테이블을 어떻게 읽을 것인가"입니다. 좋은 순서대로 나열하면 다음과 같습니다.

| type | 의미 | 비유 |
|---|---|---|
| `system` | 테이블에 행이 1개뿐 | 특수한 경우 |
| `const` | 유니크/기본키로 **최대 1건** 조회, 쿼리 시작 시 값이 고정됨 | 색인에서 딱 한 줄 |
| `eq_ref` | 조인에서 **상대 테이블의 1건**을 유니크 인덱스로 찾음 | 1:1 연결 |
| `ref` | 인덱스로 **여러 건**을 찾음 (`=` 조건, 유니크하지 않음) | 색인에서 몇 줄 |
| `range` | 인덱스로 **범위** 조회 (`>`, `<`, `BETWEEN`, `IN`, `LIKE 'abc%'`) | 색인에서 구간 |
| `index` | **인덱스 전체**를 순서대로 스캔 (테이블은 안 읽음) | 얇은 책 통독 |
| `ALL` | **테이블 전체** 스캔 | 두꺼운 책 통독 |

기억할 점:

- **`ALL`이 보이면 일단 의심하세요.** 특히 큰 테이블에서 `ALL` + 큰 `rows`는 느린 쿼리의 전형입니다. (단, 작은 테이블이나 결과가 대부분인 쿼리에서는 `ALL`이 정답일 수 있습니다.)
- **`index`는 `ALL`보다는 낫지만 여전히 전체 스캔입니다.** 인덱스가 테이블보다 작아서 조금 빠를 뿐입니다. "인덱스를 탔다"고 안심할 단계가 아닙니다.
- **`range`는 나쁘지 않습니다.** 범위 조건에서 정상적인 결과입니다.
- **`ref`, `const`, `eq_ref`는 좋습니다.** 좁은 범위로 찾아간 상태입니다.
- `type`이 `NULL`이면 "테이블에 접근하지 않음"입니다. `SELECT 1`이나 `MIN(id)`처럼 인덱스만으로 답이 나오는 경우입니다.

### `key`, `key_len`, `rows`, `filtered`

- **`key`**: 실제로 선택된 인덱스 이름. `NULL`이면 **인덱스를 안 탔다는 뜻**입니다. `possible_keys`에 후보가 있는데 `key`가 `NULL`이면, 옵티마이저가 "안 타는 게 낫다"고 판단한 것입니다(통계가 오래되었을 수 있습니다).
- **`key_len`**: 인덱스에서 **몇 바이트를 사용했는가**. 복합 인덱스에서 **어디까지 썼는지** 알려 줍니다. 예를 들어 `(user_id, status)`에서 `key_len`이 `user_id` 하나만큼이면, `status`는 탐색에 쓰이지 않은 것입니다. 이걸 보면 "컬럼 순서가 잘못됐구나"를 진단할 수 있습니다.
- **`rows`**: 조건을 처리하기 위해 **읽을 것으로 예상하는 행 수** (추정치). 작을수록 좋습니다. 실제 행 수와 크게 다르면 `ANALYZE TABLE`로 통계를 갱신해 보세요.
- **`filtered`**: 읽은 행 중 **조건을 통과할 비율(%)** 추정치. `rows` × `filtered`가 최종 결과 행 수에 가깝습니다. `rows`가 10,000인데 `filtered`가 1%라면, 10,000건을 읽고 100건만 남긴다는 뜻이니 인덱스로 더 좁힐 여지가 있다는 신호입니다.

### `Extra`: 여기에 답이 있다

`Extra`는 실행계획의 "비고"인데, 실무에서는 가장 많은 정보를 줍니다.

| Extra 값 | 의미 | 판단 |
|---|---|---|
| `Using index` | **커버링 인덱스** — 테이블 룩업 없이 인덱스만 읽음 | 👍 매우 좋음 |
| `Using where` | 읽은 행에 WHERE 조건을 적용 | 보통 (나쁘지 않음) |
| `Using index condition` | 인덱스 조건 푸시다운(ICP)으로 미리 걸러냄 | 👍 좋음 |
| `Using filesort` | **정렬을 위해 별도 작업** 필요 | ⚠️ 데이터가 많으면 느림 |
| `Using temporary` | 임시 테이블 사용 (주로 GROUP BY, DISTINCT) | ⚠️ 주의 |
| `Using join buffer` | 조인 시 버퍼 사용 (연결 키에 인덱스 없음) | ⚠️ 인덱스 검토 |
| `Using MRR` | Multi-Range Read 최적화 | 👍 좋음 |
| `Impossible WHERE` | 조건이 항상 거짓이라 아무것도 안 읽음 | 확인 필요 |

특히 **`Using filesort`** 를 주목하세요. 이름 때문에 "파일 정렬"로 오해하기 쉽지만, **메모리에서 하든 디스크에서 하든 "인덱스 순서로 정렬되지 않아 별도 정렬 단계를 거친다"** 는 뜻입니다. `ORDER BY`를 인덱스 순서와 맞추면 이 항목이 사라집니다.

### 더 정확하게: EXPLAIN ANALYZE

`EXPLAIN`은 **예측**입니다. 실제로 얼마나 걸렸는지, 예측이 맞았는지는 `EXPLAIN ANALYZE`로 확인합니다.

```sql
-- MySQL 8.0.18 이상
EXPLAIN ANALYZE
SELECT id, email FROM users WHERE email = 'kang@example.com';
```

실제 실행 시간과 실제 행 수가 함께 나옵니다. **"예상 rows는 1인데 실제로 50만 건을 읽었다"** 같은 불일치를 발견하면, 그게 바로 통계 문제이거나 조건이 인덱스를 못 타는 이유입니다.

```sql
-- PostgreSQL
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, email FROM users WHERE email = 'kang@example.com';
```

PostgreSQL의 `EXPLAIN`은 `Seq Scan`(전체 스캔), `Index Scan`, `Index Only Scan`(커버링), `Bitmap Index Scan` 같은 노드 이름으로 나오고, `EXPLAIN ANALYZE`는 **실제 실행 시간**까지 보여 줍니다. 개념은 MySQL과 같으니, 노드 이름만 바꿔 읽으시면 됩니다.

> 🚨 `EXPLAIN ANALYZE`는 **쿼리를 실제로 실행**합니다. `UPDATE`/`DELETE`에 붙이면 정말로 데이터가 바뀝니다. 반드시 `BEGIN; ... ROLLBACK;`으로 감싸거나, SELECT로 바꿔서 확인하세요.

### 실행계획을 읽는 순서 (요약)

1. `type`이 `ALL`인가? → 큰 테이블이면 인덱스 후보 검토
2. `key`가 `NULL`인가? → 왜 안 탔는지 5번 항목의 실수를 점검
3. `rows`가 예상보다 큰가? → 조건이 인덱스를 충분히 활용하지 못함 (`key_len` 확인)
4. `Extra`에 `Using filesort`/`Using temporary`가 있는가? → 인덱스 순서를 쿼리 패턴에 맞추기
5. `Using index`(커버링)로 바꿀 수 있는가? → `SELECT *`를 필요한 컬럼만으로

---

## 🚫 5. 인덱스를 만들어도 타지 않는 대표적인 5가지 실수

인덱스를 열심히 만들었는데 `type: ALL`이 나온다면, 십중팔구 아래 다섯 가지 중 하나입니다. **공통 원리는 하나입니다: 인덱스는 "컬럼의 원래 값"으로 정렬되어 있는데, 쿼리가 그 값을 변형하거나 비교를 방해하면 정렬을 이용할 수 없습니다.**

### 실수 1. 컬럼에 함수나 연산을 적용

```sql
-- ❌ 인덱스 (created_at)를 못 탑니다
SELECT * FROM orders
WHERE YEAR(created_at) = 2026 AND MONTH(created_at) = 12;

SELECT * FROM users
WHERE UPPER(email) = 'KANG@EXAMPLE.COM';
```

`created_at`이 아니라 `YEAR(created_at)`라는 **새로운 값**으로 비교하니, 인덱스의 정렬 순서를 쓸 수 없습니다.

```sql
-- ✅ 범위 조건으로 바꾸기 (인덱스 사용 가능)
SELECT * FROM orders
WHERE created_at >= '2026-12-01' AND created_at < '2027-01-01';

-- ✅ 정규화해서 저장하고 원본 값으로 비교하기
SELECT * FROM users WHERE email = LOWER('KANG@EXAMPLE.COM');
-- 또는 저장 시점에 소문자로 정규화
```

MySQL 8.0.13+ / PostgreSQL에서는 **함수 기반 인덱스**도 가능합니다.

```sql
-- MySQL 8.0.13+
CREATE INDEX idx_users_lower_email ON users ((LOWER(email)));
SELECT * FROM users WHERE LOWER(email) = 'kang@example.com';  -- 이제 인덱스를 탑니다

-- PostgreSQL
CREATE INDEX idx_users_lower_email ON users (LOWER(email));
```

다만 함수 인덱스는 **쿼리를 똑같이 써야만** 사용됩니다. `LOWER(email)` 인덱스는 `UPPER(email)`에는 쓰이지 않습니다. 가능하면 함수를 쓰지 않는 형태로 쿼리를 고치는 쪽이 낫습니다.

### 실수 2. 묵시적 형변환 (Implicit Conversion)

이건 정말 조용히 일어나서 가장 찾기 어렵습니다.

```sql
-- phone은 VARCHAR(20)인데, 숫자로 비교했습니다
SELECT * FROM users WHERE phone = 01012345678;   -- ❌ 인덱스 못 탐
```

MySQL은 문자열 컬럼과 숫자를 비교할 때, **문자열을 숫자로 바꿔서** 비교합니다. 즉 `CAST(phone AS DOUBLE) = 1012345678`이 되어 **컬럼에 함수를 적용한 것과 같아집니다.** 인덱스를 못 탑니다.

```sql
-- ✅ 문자열로 비교 (따옴표!)
SELECT * FROM users WHERE phone = '01012345678';
```

주의할 점:

- **컬럼 타입과 같은 타입으로 비교**하세요. `VARCHAR` 컬럼은 문자열로, `INT` 컬럼은 숫자로.
- **조인 컬럼의 타입이 다르면** 조인에도 인덱스를 못 탑니다. `users.id`(INT)와 `orders.user_id`(VARCHAR)를 조인하면 매 행마다 형변환이 일어납니다. **외래 키 컬럼 타입은 반드시 부모 키와 일치**시켜야 합니다.
- 콜레이션(collation)이 다르면 문자열 비교도 인덱스를 못 탈 수 있습니다. 테이블/컬럼의 문자셋과 콜레이션을 통일하세요.

> 💡 확인 방법: `SHOW CREATE TABLE users;`로 컬럼 타입을 확인하고, 파라미터 바인딩을 쓸 때 애플리케이션에서 **문자열로 넘겨야 할 값을 숫자로 넘기지 않았는지** 점검하세요. ORM을 쓴다면 특히 자주 발생합니다.

### 실수 3. 앞에 와일드카드가 붙은 LIKE

```sql
-- ❌ '%'로 시작 → 인덱스 못 탐 (전체 스캔)
SELECT * FROM posts WHERE title LIKE '%인덱스%';

-- ✅ 뒤에만 '%' → 인덱스 사용 가능 (range)
SELECT * FROM posts WHERE title LIKE '인덱스%';
```

이유는 정렬 순서 때문입니다. `'인덱스%'`는 "인덱스로 시작하는" 값들이 인덱스에서 **연속된 구간**을 이룹니다. 반면 `'%인덱스%'`는 "중간에 인덱스가 있는" 모든 값이라, 어디에 있을지 알 수 없어 전체를 확인해야 합니다.

전문 검색이 필요하다면 인덱스로 해결하려 하지 말고 **전문 검색 기능**을 쓰세요.

- MySQL: `FULLTEXT` 인덱스 + `MATCH ... AGAINST` (InnoDB는 5.6+ 지원, 한국어는 n-gram 파서 설정 필요)
- PostgreSQL: `pg_trgm` 확장의 GIN 인덱스(`LIKE '%...%'`도 인덱스 사용 가능), 또는 `tsvector` 전문 검색
- 규모가 크다면 Elasticsearch / OpenSearch 같은 검색 엔진

```sql
-- PostgreSQL: pg_trgm으로 중간 검색도 인덱스 태우기
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_posts_title_trgm ON posts USING gin (title gin_trgm_ops);
SELECT * FROM posts WHERE title LIKE '%인덱스%';   -- Bitmap Index Scan 사용
```

### 실수 4. OR 조건

```sql
-- ❌ email에 인덱스가 있어도, phone에 없으면 전체 스캔이 됩니다
SELECT * FROM users
WHERE email = 'kang@example.com' OR phone = '01012345678';
```

`OR`는 "둘 중 하나라도 맞으면"입니다. 한쪽 조건이 인덱스를 못 타면, 나머지 한쪽만으로는 답을 확정할 수 없어 결국 **전체를 읽어야** 합니다.

```sql
-- ✅ 양쪽 컬럼에 각각 인덱스를 만들면 index merge가 가능
CREATE INDEX idx_users_email ON users (email);
CREATE INDEX idx_users_phone ON users (phone);
-- type: index_merge 로 처리될 수 있습니다
```

`index_merge`는 MySQL이 두 인덱스의 결과를 합치는 방식입니다. 다만 항상 최선은 아니고, 옵티마이저가 판단합니다.

```sql
-- ✅ 더 확실한 방법: UNION ALL로 나누기
SELECT * FROM users WHERE email = 'kang@example.com'
UNION ALL
SELECT * FROM users WHERE phone = '01012345678' AND email <> 'kang@example.com';
-- (중복 제거가 필요하면 UNION, 성능이 중요하면 UNION ALL + 애플리케이션 중복 처리)

-- ✅ 또는 IN으로 바꿀 수 있는 형태인지 검토
```

**설계 단계에서 `OR`를 피하는 것이 가장 좋습니다.** "이메일 또는 전화번호로 로그인" 같은 기능은 두 컬럼에 각각 인덱스를 두고 애플리케이션에서 두 번 조회하는 편이 예측 가능합니다.

### 실수 5. 부정형 조건 (`!=`, `<>`, `NOT IN`, `NOT LIKE`, `IS NOT NULL`)

```sql
-- ❌ 대부분 인덱스를 못 타거나, 타도 효과가 없습니다
SELECT * FROM orders WHERE status != 'CANCELED';
SELECT * FROM users WHERE id NOT IN (1, 2, 3);
SELECT * FROM posts WHERE title NOT LIKE '테스트%';
SELECT * FROM users WHERE deleted_at IS NOT NULL;
```

부정형 조건은 "**해당하지 않는 것**"을 찾습니다. 인덱스는 "값이 있는 곳"을 빠르게 찾는 도구인데, 부정형은 "**나머지 전부**"를 요구합니다. 전체의 대부분이 조건에 해당하면 인덱스를 탈 이유가 없고, 옵티마이저도 전체 스캔을 택합니다.

```sql
-- ✅ 긍정형으로 바꾸기: 상태를 열거
SELECT * FROM orders WHERE status IN ('PAID', 'SHIPPED', 'DELIVERED');

-- ✅ 삭제 여부는 부분 인덱스/불리언으로
-- MySQL: 삭제 안 된 행만 인덱싱하는 부분 인덱스는 없으므로, deleted_at을 포함한 복합 인덱스 고려
CREATE INDEX idx_users_deleted_created ON users (deleted_at, created_at);

-- PostgreSQL: 부분 인덱스가 아주 유용합니다
CREATE INDEX idx_users_active_email ON users (email) WHERE deleted_at IS NULL;
SELECT * FROM users WHERE deleted_at IS NULL AND email = 'kang@example.com';  -- 작은 인덱스 사용
```

> 📌 `NOT IN`은 **NULL 때문에 결과가 비는** 함정도 있습니다. `NOT IN (1, NULL)`은 항상 UNKNOWN이 되어 아무 행도 반환하지 않습니다. 성능 이전에 정확성 문제이니, `NOT EXISTS`나 `LEFT JOIN ... IS NULL` 패턴을 권합니다.

### 보너스: 인덱스가 안 타는 다른 흔한 원인

- **복합 인덱스의 선두 컬럼을 건너뜀** — 3번 항목에서 다룬 선두 컬럼 규칙.
- **`SELECT *`** — 커버링 인덱스가 불가능해집니다.
- **통계가 오래됨** — `ANALYZE TABLE`로 갱신.
- **인덱스가 있어도 옵티마이저가 손해라고 판단** — 결과가 테이블의 대부분인 경우. 이건 정상 동작입니다.
- **`UNION` 대신 `OR`**, **`DISTINCT` 남용**, **`GROUP BY`에 인덱스 없는 컬럼** — 임시 테이블과 정렬이 생깁니다.

---

## ⚖️ 6. 인덱스 남용의 대가와 체크리스트

### 인덱스는 공짜가 아닙니다

인덱스는 **읽기를 빠르게 하는 대신 쓰기를 느리게** 만듭니다.

| 작업 | 인덱스가 있을 때 |
|---|---|
| `SELECT` (조건 조회) | 🚀 빨라짐 |
| `INSERT` | 🐢 느려짐 — 인덱스마다 키를 끼워 넣고, 필요하면 페이지 분할 발생 |
| `UPDATE` | 🐢 느려짐 — 인덱스 컬럼이 바뀌면 인덱스에서 삭제 + 재삽입 |
| `DELETE` | 🐢 느려짐 — 인덱스에서도 삭제 |
| 저장 공간 | 📦 인덱스마다 추가 공간 (대략 테이블의 10~30% 수준이 흔하지만, 컬럼 수와 키 길이에 따라 크게 달라집니다) |
| 백업/복구 시간 | ⏱️ 늘어남 |

특히 **INSERT가 많은 테이블**(로그, 이벤트, 주문)에 인덱스를 5개, 10개 걸면 쓰기 성능이 눈에 띄게 떨어집니다. 그리고 키가 무작위로 들어오는 인덱스(예: UUID)는 페이지 분할을 자주 일으켜 더 불리합니다.

### 중복·불필요 인덱스 정리하기

같은 역할을 하는 인덱스가 여러 개 있으면, 쓰기 비용만 두 배가 됩니다.

```
(a)                 ← 있음
(a, b)              ← (a)로 충분히 커버되는 경우가 많음 → (a)는 중복일 수 있음
(a, b, c)           ← 위와 중복
```

`(a, b)`가 있으면 `(a)`는 대개 불필요합니다. 반대로 `(a, b)`가 필요한 쿼리를 `(a)`로는 커버하지 못합니다. **가장 긴(컬럼이 많은) 인덱스가 짧은 인덱스의 역할을 대부분 대신합니다.** 단, `key_len`과 커버링 여부, 정렬 요구사항에 따라 다르니 실제 쿼리로 확인하세요.

운영 중인 인덱스를 지울 때는 조심해야 합니다. MySQL 8.0의 **보이지 않는 인덱스(invisible index)** 를 쓰면 안전합니다.

```sql
-- 인덱스를 지우지 않고 옵티마이저에게만 안 보이게
ALTER TABLE users ALTER INDEX idx_users_city INVISIBLE;

-- 문제가 없으면 실제로 삭제
DROP INDEX idx_users_city ON users;

-- 문제가 생기면 되돌리기
ALTER TABLE users ALTER INDEX idx_users_city VISIBLE;
```

"지우기 전에 숨겨서 며칠 관찰한다"는 이 습관 하나로 운영 사고를 크게 줄일 수 있습니다.

### 인덱스 설계 체크리스트

새 인덱스를 만들기 전에, 그리고 느린 쿼리를 만났을 때 확인하세요.

**① 쿼리부터 본다**

- [ ] 느린 쿼리를 **실제 로그로** 확인했는가 (추측이 아니라)
- [ ] 그 쿼리가 **얼마나 자주** 실행되는가 (빈도 × 개선폭이 우선순위)
- [ ] `EXPLAIN`으로 `type`, `key`, `rows`, `Extra`를 확인했는가
- [ ] `EXPLAIN ANALYZE`로 **예상과 실제**를 비교했는가

**② 인덱스를 설계한다**

- [ ] WHERE, JOIN, ORDER BY, GROUP BY에 쓰이는 컬럼을 모았는가
- [ ] 카디널리티가 높은 컬럼을 우선했는가 (`SHOW INDEX`의 Cardinality 확인)
- [ ] 복합 인덱스에서 **`=` 조건을 앞, 범위 조건을 뒤**에 두었는가
- [ ] 선두 컬럼 규칙을 만족하는가 (`status` 단독 검색이 필요하면 별도 인덱스)
- [ ] `ORDER BY` 순서까지 맞춰 `Using filesort`를 없앨 수 있는가
- [ ] 커버링 인덱스로 만들 수 있는가 (`SELECT *` 대신 필요한 컬럼만)

**③ 인덱스가 안 타는 원인을 점검한다**

- [ ] 컬럼에 함수/연산을 적용하지 않았는가
- [ ] **묵시적 형변환**이 없는가 (컬럼 타입과 파라미터 타입 일치, 문자열은 따옴표)
- [ ] `LIKE '%...'`로 시작하지 않는가
- [ ] `OR`, `!=`, `NOT IN`, `IS NOT NULL` 같은 부정형이 섞여 있지 않은가
- [ ] 통계가 오래되지 않았는가 (`ANALYZE TABLE`)

**④ 남용하지 않는다**

- [ ] 이 인덱스가 **쓰기 성능**에 미치는 영향을 고려했는가
- [ ] 기존 인덱스와 **중복**되지 않는가
- [ ] 지울 때는 **invisible**로 먼저 숨겨 봤는가
- [ ] 인덱스 추가 후 INSERT/UPDATE 성능을 **실제로 측정**했는가

---

## 📝 마치며

정리하겠습니다.

- **인덱스는 "읽을 페이지 수를 줄이는" 도구**입니다. B-Tree는 항상 정렬되어 있어 `=`, 범위, 정렬에 모두 쓸 수 있습니다.
- InnoDB의 보조 인덱스는 리프에 **기본키**를 저장하므로, 커버링 인덱스(`Using index`)가 아니면 행 룩업이 한 번 더 일어납니다.
- **카디널리티가 높은 컬럼**이 좋은 후보입니다. 단, 낮은 컬럼도 복합 인덱스에서 조합되면 살아납니다.
- 복합 인덱스는 **선두 컬럼 규칙**을 따르고, **`=` 조건을 앞, 범위 조건을 뒤**에 둡니다. `ORDER BY`까지 맞추면 정렬 비용도 사라집니다.
- `EXPLAIN`에서는 **`type` → `key` → `rows` → `Extra`** 순서로 보세요. `ALL`, `key: NULL`, `Using filesort`는 점검 신호입니다.
- 인덱스가 안 타는 대표 원인은 **컬럼 가공, 묵시적 형변환, 앞 와일드카드, `OR`, 부정형 조건** 다섯 가지입니다. 공통 원리는 "**컬럼의 원래 값으로 비교하지 않았다**"입니다.
- 인덱스는 **쓰기 비용과 저장 공간**을 대가로 합니다. 중복 인덱스를 정리하고, 지울 때는 invisible로 먼저 확인하세요.

인덱스는 "만들면 빨라진다"가 아니라, **"쿼리 패턴을 이해하고 맞춰야 빨라진다"** 는 것이 핵심입니다. 오늘 배운 `EXPLAIN` 읽는 법만 손에 익혀도, 느린 쿼리를 만났을 때 어디서부터 손댈지 훨씬 빨리 감이 오실 겁니다.

다음 글에서는 **실행계획을 실제로 비교하며 인덱스를 하나씩 개선하는 과정**(같은 쿼리를 다섯 번 고쳐 보기)을 다뤄보겠습니다. 데이터베이스 기초부터 다시 보고 싶으시다면 [엑셀에서 SQL까지: 데이터베이스 입문 가이드](https://kig2929kig.github.io/database/db1/)를 먼저 읽어 보세요. 오늘도 즐거운 SQL 생활 하세요! 🗄️
