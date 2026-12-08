---
layout: single
title: "[SQL 실습 #25] MySQL 미니 프로젝트 2 | MySQL에 이미지 파일 저장하기 (LONGBLOB)"
excerpt: "지난 시간에 만든 빈 이미지 칸에 진짜 사진을 넣습니다. Python으로 rb 모드 읽기, mysql-connector-python 접속, %s 바인딩으로 UPDATE, LENGTH로 확인, wb 모드로 복원까지 전 과정을 실습합니다."
classes: wide
toc: true
toc_sticky: true
categories: [Database]
tags: [데이터베이스, SQL, 파이썬, 코랩]
redirect_from:
  - "/database/sql-practice-14-creature-dex-image-query/"
---

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 24편 생물 도감 DB 설계](/database/sql-practice-24-creature-dex-design/) · **25편 · 이미지 저장 LONGBLOB** · [시리즈 전체 보기](/categories/#database) · [26편 도감 조회 기능 →](/database/sql-practice-26-creature-dex-query-join/)

![이미지 저장을 설명하는 김부장 표지](/assets/images/sql-practice/25-poster.jpg)

*"지난 시간에는 도감에 사진을 붙일 칸을 만들었습니다. 오늘은 진짜 사진을 그 칸에 넣어보는 시간입니다."*

안녕하세요. 영혼이 반쯤 퇴근한 김부장입니다. 😊

지난 글에서는 나만의 생물 도감 DB를 설계했습니다.

| 테이블 | 저장하는 것 |
|---|---|
| `categories` | 생물 분류 |
| `habitats` | 서식지 |
| `creatures` | 생물 기본 정보와 이미지 |
| `traits` | 생물 특징 |
| `creature_traits` | 생물과 특징 연결 |

특히 `creatures`에는 이미지 파일 자체를 저장하기 위해 다음 컬럼을 만들었습니다.

```sql
image_name VARCHAR(100),
image_type VARCHAR(50),
image_data LONGBLOB
```

오늘은 이 중 `image_data` 컬럼을 실제로 사용합니다. 이미지 파일을 Python으로 읽고, MySQL의 `LONGBLOB` 컬럼에 넣은 뒤, 다시 DB에서 꺼내 이미지 파일로 복원합니다.

---

## 오늘의 목표

1. `LONGBLOB` 컬럼의 의미 다시 이해하기
2. Python에서 이미지 파일을 바이너리로 읽기
3. `mysql-connector-python` 설치하기
4. Python으로 MySQL에 접속하기
5. 이미지 파일을 `image_data` 컬럼에 저장하기
6. 이미지가 저장되었는지 확인하기
7. DB에서 이미지 데이터를 꺼내 파일로 복원하기
8. 복원한 이미지를 코랩에서 확인하기
9. 이미지 저장 실습 시 자주 발생하는 오류 정리하기

> **이미지 파일은 글자가 아니라 바이너리 데이터이므로 Python에서 `rb` 모드로 읽고, MySQL의 `LONGBLOB` 컬럼에 저장합니다.**

---

## 1. LONGBLOB 다시 이해하기

```sql
image_name VARCHAR(100),
image_type VARCHAR(50),
image_data LONGBLOB
```

| 컬럼 | 역할 |
|---|---|
| `image_name` | 이미지 파일 이름 (예: `mongsil_rabbit.png`) |
| `image_type` | 이미지 형식 (예: `image/png`, `image/jpeg`) |
| `image_data` | 실제 이미지 파일 데이터 |

`LONGBLOB`은 큰 바이너리 데이터를 저장할 수 있는 자료형입니다. 이미지 파일은 사람이 읽는 글자가 아니라 0과 1로 이루어진 바이너리 데이터입니다. 그래서 이미지 파일 자체를 DB에 저장하려면 `VARCHAR`나 `TEXT`가 아니라 BLOB 계열 자료형을 사용합니다.

김부장식으로 말하면 이렇습니다.

> **"이미지는 글자가 아니라 파일 덩어리입니다. 그래서 글자 칸이 아니라 파일 덩어리를 담는 칸이 필요합니다."**

---

## 2. 오늘 사용할 생물 확인하기

```bash
!sudo service mysql start
!sudo mysql -e "SHOW DATABASES;"
!sudo mysql -e "USE creature_dex; SHOW TABLES;"
```

```bash
%%bash
sudo mysql -e "
USE creature_dex;
SELECT id, name, image_name, image_type
FROM creatures;
"
```

![creature_dex의 생물 목록](/assets/images/sql-practice/25-db-list.png)

*아직 이미지를 넣지 않았기 때문에 image_name, image_type은 NULL로 표시됩니다. 오늘은 몽실토끼에 이미지를 넣어 봅니다.*

---

## 3. 이미지 파일 준비하기

구글 코랩 왼쪽 파일 영역에 이미지 파일을 업로드합니다. 파일 이름은 `mongsil_rabbit.png`로 준비합니다.

```bash
!ls
```

`mongsil_rabbit.png`가 보이면 정상입니다. 파일 이름이 다르다면 뒤에서 사용하는 코드의 파일 이름을 본인 파일에 맞게 수정하면 됩니다.

![업로드한 몽실토끼 이미지](/assets/images/sql-practice/25-rabbit.png)

*도감에 넣을 몽실토끼 그림입니다. 실습에는 300KB 이하의 작은 이미지가 좋습니다.*

---

## 4. Python에서 이미지 파일 읽기

```python
with open("mongsil_rabbit.png", "rb") as f:
    image_data = f.read()
```

`rb`는 다음 뜻입니다.

| 글자 | 뜻 |
|---|---|
| `r` | read, 읽기 |
| `b` | binary, 바이너리 모드 |

즉, 이미지 파일을 글자가 아니라 **바이너리 데이터로** 읽겠다는 뜻입니다.

```python
image_path = "mongsil_rabbit.png"

with open(image_path, "rb") as f:
    image_data = f.read()

print("이미지 데이터 크기:", len(image_data), "bytes")
```

```text
이미지 데이터 크기: 157583 bytes
```

`len(image_data)`는 이미지 파일이 몇 바이트인지 알려줍니다.

김부장식으로 말하면 이렇습니다.

> **"사진 파일을 펼쳐서 보는 게 아니라, DB에 넣을 수 있는 파일 덩어리로 읽어오는 겁니다."**

---

## 5. mysql-connector-python 설치하기

```bash
!pip install mysql-connector-python
```

```python
import mysql.connector
```

오류가 없다면 정상입니다.

![mysql-connector 설치와 import](/assets/images/sql-practice/25-python-conn.png)

*`Successfully installed mysql-connector-python`이 보이면 준비 완료입니다.*

---

## 6. Python으로 MySQL 접속하기

먼저 root 계정의 인증 방식을 맞춰 둡니다. 코랩의 MySQL 8은 기본적으로 `auth_socket`을 쓰기 때문에, Python에서 비밀번호로 접속하려면 계정 인증 방식을 바꿔야 합니다.

```bash
%%bash
sudo mysql -e "
ALTER USER 'root'@'localhost'
IDENTIFIED WITH mysql_native_password
BY '1234';
FLUSH PRIVILEGES;
"
```

```python
import mysql.connector

conn = mysql.connector.connect(
    host="localhost",
    user="root",
    password="1234",
    database="creature_dex"
)

cursor = conn.cursor()
print("MySQL 연결 성공")
```

| 연결 정보 | 뜻 |
|---|---|
| `host="localhost"` | 코랩 환경의 MySQL 서버 |
| `user="root"` | root 사용자 |
| `password="1234"` | 위에서 설정한 비밀번호 |
| `database="creature_dex"` | 사용할 데이터베이스 |

> ⚠️ **비밀번호를 코드에 그대로 쓰는 것은 실습에서만**입니다. 실제 프로젝트에서는 환경 변수나 별도 설정 파일을 쓰고, 가능하면 권한을 `SELECT, INSERT, UPDATE` 정도로 좁혀 주세요.

---

## 7. 이미지 파일을 MySQL에 저장하기

```python
image_path = "/content/drive/MyDrive/mongsil_rabbit.png"
image_name = "mongsil_rabbit.png"
image_type = "image/png"
creature_name = "몽실토끼"

with open(image_path, "rb") as f:
    image_data = f.read()

sql = """
UPDATE creatures
SET image_name = %s,
    image_type = %s,
    image_data = %s
WHERE name = %s
"""
values = (image_name, image_type, image_data, creature_name)

cursor.execute(sql, values)
conn.commit()
print("이미지 저장 완료")
print("수정된 행 수:", cursor.rowcount)

cursor.close()
conn.close()
```

여기서 중요한 부분은 **`%s`** 입니다.

```sql
SET image_name = %s, image_type = %s, image_data = %s
```

문자열을 직접 SQL에 붙이지 않고 값을 따로 전달하는 방식입니다. 이렇게 하면 이미지 같은 바이너리 데이터도 안전하게 전달할 수 있고, SQL 인젝션도 막을 수 있습니다.

> 💡 `f"UPDATE ... WHERE name = '{creature_name}'"`처럼 문자열을 직접 조립하면, 이름에 따옴표가 들어갈 때 오류가 나거나 SQL 인젝션에 노출됩니다. **항상 `%s` 바인딩을 쓰세요.**

---

## 8. 저장 결과 확인하기

이미지 데이터 전체를 화면에 출력하면 너무 길고 복잡합니다. 그래서 `LENGTH()` 함수로 저장된 이미지 데이터의 **크기만** 확인합니다.

```bash
%%bash
sudo mysql -u root -p1234 -e "
USE creature_dex;
SELECT
    id,
    name,
    image_name,
    image_type,
    LENGTH(image_data) AS image_size
FROM creatures
WHERE name = '몽실토끼';
"
```

```text
+----+----------+-------------------+------------+------------+
| id | name     | image_name        | image_type | image_size |
+----+----------+-------------------+------------+------------+
|  1 | 몽실토끼 | mongsil_rabbit.png| image/png  |     157583 |
+----+----------+-------------------+------------+------------+
```

`image_size`가 NULL이 아니고 숫자로 나오면 이미지 데이터가 DB에 저장된 것입니다.

김부장식으로 말하면 이렇습니다.

> **"사진을 화면에 바로 펼쳐 보진 않았지만, DB 안에 몇 바이트짜리 사진이 들어갔는지 확인한 겁니다."**

> 💡 `mysql -u root -p1234`처럼 비밀번호를 명령줄에 쓰면 `Using a password on the command line interface can be insecure` 경고가 나옵니다. 실습에서는 괜찮지만, 실무에서는 설정 파일이나 환경 변수를 씁니다.

---

## 9. DB에서 이미지 꺼내기

DB에 저장된 이미지 데이터를 다시 꺼내 새 파일로 저장합니다.

```python
import mysql.connector

conn = mysql.connector.connect(
    host="localhost",
    user="root",
    password="1234",
    database="creature_dex"
)

cursor = conn.cursor()

sql = """
SELECT image_name, image_type, image_data
FROM creatures
WHERE name = %s
"""

cursor.execute(sql, ("몽실토끼",))
result = cursor.fetchone()

if result is None:
    print("해당 생물을 찾을 수 없습니다.")
else:
    image_name, image_type, image_data = result

    if image_data is None:
        print("저장된 이미지가 없습니다.")
    else:
        output_path = "/content/drive/MyDrive/restored_mongsil_rabbit.png"
        with open(output_path, "wb") as f:
            f.write(image_data)
        print("이미지 복원 완료:", output_path)
        print("원본 파일 이름:", image_name)
        print("이미지 형식:", image_type)

cursor.close()
conn.close()
```

여기서 `wb`가 등장합니다.

| 글자 | 뜻 |
|---|---|
| `w` | write, 쓰기 |
| `b` | binary, 바이너리 모드 |

즉, DB에서 꺼낸 바이너리 데이터를 다시 이미지 파일로 저장하는 것입니다.

---

## 10. 복원한 이미지 확인하기

```bash
!ls /content/drive/MyDrive/*.png
```

```python
from IPython.display import Image, display
display(Image("restored_mongsil_rabbit.png"))
```

![DB에서 복원한 몽실토끼 이미지](/assets/images/sql-practice/25-restored.png)

*이미지가 정상적으로 보이면 DB에 저장했다가 다시 꺼내는 과정이 성공한 것입니다.*

```text
이미지 파일
→ Python에서 rb 모드로 읽기
→ MySQL LONGBLOB 컬럼에 저장
→ SELECT로 image_data 조회
→ Python에서 wb 모드로 파일 복원
→ 이미지 확인
```

김부장식으로 말하면 이렇습니다.

> **"사진을 DB 창고에 넣었다가, 다시 꺼내서 원래 사진 파일로 복원한 겁니다."**

---

## 11. 여러 생물 이미지도 같은 방식으로 저장할 수 있다

몽실토끼 하나만 실습했지만, 같은 방식으로 다른 생물 이미지도 저장할 수 있습니다.

```text
spark_lizard.png, cloud_whale.png, leaf_fox.png, stone_turtle.png, night_owl.png
```

![반짝도마뱀](/assets/images/sql-practice/25-spark-lizard.jpg)

*반짝도마뱀 — 밤이 되면 꼬리가 은은하게 빛나는 생물*

![구름고래](/assets/images/sql-practice/25-cloud-whale.jpg)

*구름고래 — 하늘바다를 천천히 헤엄치는 거대한 생물*

![풀잎여우](/assets/images/sql-practice/25-leaf-fox.jpg)

*풀잎여우 — 풀잎 사이에 숨어 다니는 민첩한 생물*

![돌멩이거북](/assets/images/sql-practice/25-stone-turtle.jpg)

*돌멩이거북 — 바위처럼 단단한 등껍질을 가진 생물*

![밤하늘부엉이](/assets/images/sql-practice/25-night-owl.jpg)

*밤하늘부엉이 — 밤하늘을 조용히 날아다니는 지혜로운 생물*

```python
import mysql.connector
import os

conn = mysql.connector.connect(
    host="localhost",
    user="root",
    password="1234",
    database="creature_dex"
)
cursor = conn.cursor()

image_path = "/content/drive/MyDrive/"

image_list = [
    ("반짝도마뱀", "spark_lizard.png", "image/png"),
    ("구름고래", "cloud_whale.png", "image/png"),
    ("풀잎여우", "leaf_fox.png", "image/png"),
    ("돌멩이거북", "stone_turtle.png", "image/png"),
    ("밤하늘부엉이", "night_owl.png", "image/png")
]

sql = """
UPDATE creatures
SET image_name = %s,
    image_type = %s,
    image_data = %s
WHERE name = %s
"""

for creature_name, file_name, image_type in image_list:
    full_path = os.path.join(image_path, file_name)
    with open(full_path, "rb") as f:
        image_data = f.read()

    values = (file_name, image_type, image_data, creature_name)
    cursor.execute(sql, values)
    print(creature_name, "수정된 행 수:", cursor.rowcount)

conn.commit()
print("여러 생물 이미지 저장 완료")

cursor.close()
conn.close()
```

단, 이 코드는 해당 이미지 파일들이 코랩에 업로드되어 있어야 실행됩니다. 파일이 없으면 `FileNotFoundError`가 납니다.

> 💡 한 건씩 `commit()`하면 느립니다. 반복문에서는 `execute()`만 호출하고 **마지막에 한 번 `commit()`** 하는 것이 효율적입니다.

---

## 12. 이미지 저장 여부 전체 확인하기

```bash
%%bash
sudo mysql -u root -p1234 -e "
USE creature_dex;
SELECT id, name, image_name, image_type, LENGTH(image_data) AS image_size
FROM creatures;
"
```

`image_size`가 숫자로 나오면 해당 생물에 이미지 데이터가 들어간 것입니다.

![전체 생물의 이미지 저장 현황](/assets/images/sql-practice/25-db-list.png)

*이미지가 들어간 생물과 아직 NULL인 생물을 한눈에 비교할 수 있습니다.*

---

## 13. 이미지가 없는 생물만 찾기

```sql
SELECT id, name
FROM creatures
WHERE image_data IS NULL;
```

반대로 이미지가 있는 생물만 찾고 싶다면 `IS NOT NULL`을 사용합니다.

```sql
SELECT id, name, image_name
FROM creatures
WHERE image_data IS NOT NULL;
```

> 💡 `image_data`는 BLOB이라 `WHERE image_data = ''`로는 찾을 수 없습니다. NULL 여부는 반드시 `IS NULL`로 확인하세요(5편).

---

## 14. 이미지 파일 형식 자동 추정하기

앞에서는 직접 `image_type`을 입력했습니다. 파일 확장자를 보고 간단히 추정할 수도 있습니다.

```python
def get_image_type(filename):
    lower_name = filename.lower()

    if lower_name.endswith(".png"):
        return "image/png"
    elif lower_name.endswith(".jpg") or lower_name.endswith(".jpeg"):
        return "image/jpeg"
    elif lower_name.endswith(".webp"):
        return "image/webp"
    else:
        return "application/octet-stream"
```

```python
image_path = "/content/drive/MyDrive/mongsil_rabbit.png"
image_type = get_image_type(image_path)
print(image_type)
```

```text
image/png
```

`application/octet-stream`은 정확한 형식을 모를 때 쓰는 일반적인 바이너리 형식입니다. 초보 단계에서는 png, jpg, webp 정도만 구분해도 충분합니다.

---

## 15. 이미지 데이터를 직접 SELECT 하지 않는 이유

이미지가 저장되었는지 확인하려고 이렇게 실행하고 싶을 수 있습니다.

```sql
SELECT image_data FROM creatures;
```

하지만 이렇게 하면 화면에 이상한 문자나 긴 바이너리 데이터가 표시될 수 있습니다. 이미지 데이터는 사람이 읽는 글자가 아닙니다.

```sql
SELECT LENGTH(image_data) FROM creatures;
SELECT name, image_name, image_type, LENGTH(image_data) FROM creatures;
```

김부장식으로 말하면 이렇습니다.

> **"사진 파일 안쪽 데이터를 눈으로 읽으려고 하면 안 됩니다. 사진은 화면에 보여야 하고, DB에서는 크기와 이름만 확인하면 됩니다."**

---

## 16. 자주 발생하는 오류

| 오류 | 원인 | 해결 |
|---|---|---|
| `FileNotFoundError` | 파일 미업로드 또는 이름 불일치 | `!ls`로 확인, 경로 수정 |
| `Can't connect to MySQL server` | MySQL 서버 중지 | `!sudo service mysql start` |
| `ModuleNotFoundError: No module named 'mysql'` | 커넥터 미설치 | `!pip install mysql-connector-python` |
| `Unknown database 'creature_dex'` | DB 미생성 | 24편 실습 먼저 실행 |
| `Access denied for user 'root'` | 인증 방식 불일치 | `ALTER USER ... mysql_native_password` |
| 수정된 행 수 0 | 생물 이름 불일치 | `SELECT id, name FROM creatures;` |
| `Packet too large` | 이미지가 `max_allowed_packet` 초과 | 작은 이미지 사용 |

```text
권장 → 300KB 이하의 작은 PNG/JPG
비추천 → 수 MB 이상의 고해상도 이미지
```

블로그 실습용이라면 가로 300~600px 정도의 작은 이미지로 충분합니다.

---

## 17. 오늘 실습 코드 전체 정리

```python
# 1. 준비
!pip install mysql-connector-python

# 2. MySQL root 인증 방식 맞추기 (실습용)
%%bash
sudo mysql -e "
ALTER USER 'root'@'localhost'
IDENTIFIED WITH mysql_native_password BY '1234';
FLUSH PRIVILEGES;
"

# 3. 접속
import mysql.connector

conn = mysql.connector.connect(
    host="localhost", user="root",
    password="1234", database="creature_dex"
)
cursor = conn.cursor()

# 4. 이미지 저장
image_path = "/content/drive/MyDrive/mongsil_rabbit.png"
image_name = "mongsil_rabbit.png"
image_type = "image/png"
creature_name = "몽실토끼"

with open(image_path, "rb") as f:
    image_data = f.read()

sql = """
UPDATE creatures
SET image_name = %s, image_type = %s, image_data = %s
WHERE name = %s
"""
cursor.execute(sql, (image_name, image_type, image_data, creature_name))
conn.commit()
print("이미지 저장 완료, 수정된 행 수:", cursor.rowcount)

# 5. 저장 확인 (SQL)
# SELECT id, name, image_name, image_type, LENGTH(image_data)
# FROM creatures WHERE name = '몽실토끼';

# 6. 이미지 복원
cursor.execute(
    "SELECT image_name, image_type, image_data FROM creatures WHERE name = %s",
    ("몽실토끼",)
)
result = cursor.fetchone()

if result and result[2] is not None:
    image_name, image_type, image_data = result
    with open("/content/drive/MyDrive/restored_mongsil_rabbit.png", "wb") as f:
        f.write(image_data)
    print("이미지 복원 완료")

cursor.close()
conn.close()
```

---

## 김부장의 정리

- 이미지 파일은 바이너리 데이터다.
- Python에서 이미지 파일을 읽을 때는 `rb` 모드, DB에서 꺼내 파일로 저장할 때는 `wb` 모드를 사용한다.
- MySQL에 이미지 파일 자체를 저장할 때는 BLOB 계열 자료형을 사용한다. 이 프로젝트에서는 `image_data LONGBLOB`을 쓴다.
- `image_name`에는 원본 파일 이름, `image_type`에는 `image/png` 같은 형식을 저장한다.
- 이미지 저장 여부는 `LENGTH(image_data)`로 확인할 수 있다.
- `image_data`를 직접 SELECT해서 화면에 출력하는 것은 좋지 않다.
- `mysql-connector-python`으로 이미지 데이터를 넣고 꺼낼 수 있다.
- SQL에는 값을 직접 붙이지 말고 `%s`로 바인딩한다.

김부장식으로 다시 정리하면 이렇습니다.

> **이미지를 DB에 넣는다는 것은 사진을 글자로 바꿔 적는 것이 아니라, 사진 파일 덩어리를 그대로 보관하는 것입니다.**

---

## 마무리

오늘 실습의 핵심 흐름은 이랬습니다.

```text
이미지 파일 준비
→ Python에서 rb 모드로 읽기
→ MySQL LONGBLOB 컬럼에 저장
→ LENGTH(image_data)로 저장 확인
→ DB에서 image_data 꺼내기
→ Python에서 wb 모드로 이미지 파일 복원
→ 화면에 이미지 표시
```

핵심 코드 두 줄은 이것입니다.

```python
with open("mongsil_rabbit.png", "rb") as f:
    image_data = f.read()
```

```python
with open("restored_mongsil_rabbit.png", "wb") as f:
    f.write(image_data)
```

`rb`는 읽기용 바이너리, `wb`는 쓰기용 바이너리입니다.

김부장도 오늘은 도감에 사진을 넣으며 말합니다.

> "이제 도감이 진짜 도감 같아졌다. 이름만 있던 생물에게 사진이 생겼다."

> 🗄️ **SQL 실습 시리즈 (전 26편)**
> [← 24편 생물 도감 DB 설계](/database/sql-practice-24-creature-dex-design/) · **25편 · 이미지 저장 LONGBLOB** · [시리즈 전체 보기](/categories/#database) · [26편 도감 조회 기능 →](/database/sql-practice-26-creature-dex-query-join/)

**다음 시간 예고** — [SQL 실습 #26] 생물 도감 조회 기능 만들기. JOIN으로 생물·분류·서식지·특징을 연결해 "내 도감"을 완성합니다.
