---
layout: single
title: "[파이썬 문법 #08] 파일 입출력과 예외 처리: with open, JSON/CSV, try/except/else/finally"
classes: wide
toc: true
categories: [Python]
tags: [파이썬, Python, 파이썬문법, 파일입출력, 예외처리, JSON, CSV, with]
excerpt: "파일을 안전하게 읽고 쓰는 with open의 원리부터 인코딩 오류, JSON·CSV 다루기, try/except/else/finally의 실행 순서, 직접 만든 예외 클래스까지 정리했습니다. 실무에서 가장 자주 만나는 FileNotFoundError와 UnicodeDecodeError 해결법도 담았습니다."
---

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 7편 모듈과 가상환경](/python/python-grammar-07-modules-packages-venv/) · **8편 · 파일 입출력과 예외 처리** · [시리즈 전체 보기](/categories/#python) · [9편 객체지향 →](/python/python-grammar-09-oop/)

안녕하세요! 8편에서는 **파일 입출력과 예외 처리**를 다룹니다.

프로그램이 메모리 안에서만 돌아가면 결과가 사라집니다. 파일에 저장해야 다음에 다시 쓸 수 있고, 다른 프로그램과 데이터를 주고받을 수 있습니다. 그리고 파일은 언제나 "없을 수도, 깨져 있을 수도, 권한이 없을 수도" 있기 때문에 **예외 처리**가 함께 따라옵니다.

이번 편은 ① `with open`으로 파일을 안전하게 다루는 법, ② JSON·CSV 같은 실무 형식, ③ `try/except/else/finally`의 정확한 동작 순서입니다. 특히 인코딩(`UnicodeDecodeError`)과 `FileNotFoundError`는 초보자가 가장 많이 만나는 오류이니, 원인과 해결법을 함께 익혀 두세요.

---

## 1. 파일 열기의 기본: `open()`과 `with`

```python
with open("memo.txt", "w", encoding="utf-8") as f:
    f.write("첫 번째 줄\n")
    f.write("두 번째 줄\n")

with open("memo.txt", "r", encoding="utf-8") as f:
    content = f.read()

print(content)
```

```text
첫 번째 줄
두 번째 줄
```

`open()`은 파일 객체를 돌려주고, `with` 블록을 벗어나면 **자동으로 닫아** 줍니다. 파일을 닫지 않으면 쓰기 내용이 디스크에 반영되지 않거나, 다른 프로그램이 파일을 열지 못할 수 있습니다.

```python
# with 없이 쓰면 직접 close() 해야 한다
f = open("memo.txt", "w", encoding="utf-8")
try:
    f.write("내용")
finally:
    f.close()
```

`with`를 쓰면 `close()`를 잊을 일이 없고, 예외가 나도 닫힙니다. **파일을 열 때는 항상 `with`** 를 기억하세요.

### 모드 정리

| 모드 | 의미 | 파일이 없을 때 | 기존 내용 |
|---|---|---|---|
| `"r"` | 읽기 (기본값) | `FileNotFoundError` | 유지 |
| `"w"` | 쓰기 | 새로 만듦 | **전부 삭제** |
| `"a"` | 추가 | 새로 만듦 | 끝에 이어 씀 |
| `"x"` | 새 파일 쓰기 | 새로 만듦 | 이미 있으면 `FileExistsError` |
| `"b"` | 바이너리 | — | `rb`, `wb`로 조합 |
| `"+"` | 읽기+쓰기 | — | `r+`, `w+` 등 |

```python
# 'w'는 기존 내용을 지운다
with open("memo.txt", "w", encoding="utf-8") as f:
    f.write("새 내용")

with open("memo.txt", encoding="utf-8") as f:
    print(f.read())      # 새 내용
```

`"a"`는 기존 내용 뒤에 붙입니다. 로그 파일처럼 계속 추가할 때 씁니다.

```python
with open("log.txt", "a", encoding="utf-8") as f:
    f.write("2026-12-07 실행\n")
```

> ⚠️ `"w"` 모드는 **확인 없이 기존 파일을 지웁니다.** 중요한 파일을 다룰 때는 먼저 백업하거나, 새 파일에 쓴 뒤 교체하는 방식을 쓰세요.

### 인코딩은 항상 명시하세요

`encoding`을 생략하면 운영체제 기본 인코딩을 씁니다. 윈도우에서는 `cp949`, 리눅스·맥에서는 `utf-8`인 경우가 많아, 같은 코드가 OS에 따라 다르게 동작합니다.

```python
# ✅ 항상 명시
with open("memo.txt", "w", encoding="utf-8") as f:
    f.write("한글")
```

엑셀에서 만든 CSV를 읽을 때는 `utf-8-sig`를 씁니다. 엑셀이 파일 앞에 붙이는 BOM(보이지 않는 문자)을 제거해 줍니다.

```python
with open("data.csv", encoding="utf-8-sig") as f:
    print(f.readline())
```

---

## 2. 파일 읽기: 상황별 방법

### ① 전체를 한 번에: `read()`

```python
with open("memo.txt", encoding="utf-8") as f:
    text = f.read()

print(repr(text))
```

작은 파일이면 가장 간단합니다. 하지만 수백 MB 파일에서는 메모리를 모두 사용하므로 위험합니다.

### ② 한 줄씩: `readline()`

```python
with open("memo.txt", encoding="utf-8") as f:
    line1 = f.readline()
    line2 = f.readline()

print(repr(line1))     # '첫 번째 줄\n'
print(repr(line2))     # '두 번째 줄\n'
```

`readline()`은 줄바꿈 문자 `\n`을 **포함해서** 돌려줍니다. 그래서 `print(line1)`을 하면 빈 줄이 하나 더 생깁니다.

### ③ 줄 리스트로: `readlines()`

```python
with open("memo.txt", encoding="utf-8") as f:
    lines = f.readlines()

print(lines)          # ['첫 번째 줄\n', '두 번째 줄\n']
```

### ④ 가장 권장되는 방식: `for line in f`

```python
with open("memo.txt", encoding="utf-8") as f:
    for line in f:
        print(line.rstrip())
```

```text
첫 번째 줄
두 번째 줄
```

파일 객체는 **한 줄씩 메모리에 올리는 반복자**입니다. 큰 파일도 메모리를 적게 쓰면서 처리할 수 있어, 실무에서는 이 방식이 기본입니다.

`rstrip()`은 오른쪽의 공백과 개행을 제거합니다. `strip()`을 쓰면 왼쪽 공백까지 지워지므로, 들여쓰기를 보존해야 할 때는 `rstrip("\n")`처럼 개행만 지우세요.

```python
with open("memo.txt", encoding="utf-8") as f:
    for line in f:
        clean = line.rstrip("\n")
        print(f"[{clean}]")
```

```text
[첫 번째 줄]
[두 번째 줄]
```

### 빈 줄 거르기

```python
with open("memo.txt", encoding="utf-8") as f:
    for line in f:
        line = line.strip()
        if not line:
            continue
        print(line)
```

---

## 3. 파일 쓰기

```python
rows = ["사과,1200", "바나나,800", "체리,4500"]

with open("fruits.csv", "w", encoding="utf-8") as f:
    for row in rows:
        f.write(row + "\n")
```

`write()`는 **문자열만** 받습니다. 숫자를 쓰려면 `str()`이나 f-string으로 변환해야 합니다.

```python
with open("numbers.txt", "w", encoding="utf-8") as f:
    for n in [1, 2, 3]:
        f.write(f"{n}\n")
```

`print()`를 파일에 쓰고 싶다면 `file` 인자를 씁니다.

```python
with open("output.txt", "w", encoding="utf-8") as f:
    print("첫 줄", file=f)
    print("둘째 줄", file=f)
```

`print()`는 자동으로 줄바꿈을 붙여 주므로 편합니다.

### `writelines()`의 함정

```python
lines = ["a\n", "b\n", "c\n"]

with open("letters.txt", "w", encoding="utf-8") as f:
    f.writelines(lines)
```

`writelines()`는 **줄바꿈을 붙여주지 않습니다.** 리스트 요소에 `\n`이 없으면 전부 한 줄로 붙습니다.

```python
with open("bad.txt", "w", encoding="utf-8") as f:
    f.writelines(["a", "b", "c"])     # → "abc"
```

---

## 4. `pathlib`로 더 편하게

`pathlib.Path`는 경로를 객체로 다룹니다. `open()`보다 짧고, OS 차이도 처리해 줍니다.

```python
from pathlib import Path

p = Path("memo.txt")

p.write_text("pathlib으로 쓴 내용\n", encoding="utf-8")
print(p.read_text(encoding="utf-8"))     # pathlib으로 쓴 내용
print(p.exists())                        # True
print(p.stat().st_size)                  # 바이트 크기
```

폴더도 만들 수 있습니다.

```python
from pathlib import Path

out = Path("output") / "2026" / "12"
out.mkdir(parents=True, exist_ok=True)     # 중간 폴더까지, 이미 있어도 오류 없음

file = out / "report.txt"
file.write_text("보고서", encoding="utf-8")
print(file)                                # output/2026/12/report.txt
```

파일 목록을 가져올 때도 편합니다.

```python
from pathlib import Path

for path in Path(".").glob("*.py"):
    print(path.name)

for path in Path(".").rglob("*.txt"):     # 하위 폴더까지
    print(path)
```

`glob("*.py")`는 현재 폴더, `rglob("*.txt")`는 재귀적으로 찾습니다. `os.listdir()`보다 읽기 좋습니다.

### 파일 삭제와 이름 변경

```python
from pathlib import Path

p = Path("temp.txt")
p.write_text("임시", encoding="utf-8")

p.rename("renamed.txt")     # 이름 변경
Path("renamed.txt").unlink()  # 삭제 (없으면 FileNotFoundError)
```

`unlink(missing_ok=True)`를 쓰면 파일이 없어도 오류가 나지 않습니다.

---

## 5. JSON 다루기

JSON은 설정 파일, API 응답, 데이터 교환에 가장 널리 쓰이는 형식입니다. 파이썬의 딕셔너리·리스트와 거의 1:1로 대응됩니다.

```python
import json

data = {
    "name": "인구",
    "age": 46,
    "skills": ["Python", "SQL"],
    "active": True,
    "score": None,
}

text = json.dumps(data, ensure_ascii=False, indent=2)
print(text)
```

```text
{
  "name": "인구",
  "age": 46,
  "skills": [
    "Python",
    "SQL"
  ],
  "active": true,
  "score": null
}
```

`ensure_ascii=False`를 빼면 한글이 `\uc778\uad6c`처럼 이스케이프되어 저장됩니다. 사람이 읽을 파일이라면 꼭 넣으세요.

### 파일로 저장하고 읽기

```python
import json

config = {"theme": "dark", "font_size": 14}

with open("config.json", "w", encoding="utf-8") as f:
    json.dump(config, f, ensure_ascii=False, indent=2)

with open("config.json", encoding="utf-8") as f:
    loaded = json.load(f)

print(loaded)          # {'theme': 'dark', 'font_size': 14}
print(loaded["theme"]) # dark
```

- `dumps`/`loads`: **문자열** 대상
- `dump`/`load`: **파일 객체** 대상

`s`가 붙으면 string, 안 붙으면 file이라고 기억하면 됩니다.

### JSON에 없는 타입

`datetime`, `Decimal`, `set`은 그대로 JSON으로 바꿀 수 없습니다.

```python
import json
from datetime import datetime

data = {"created": datetime(2026, 12, 7)}

# json.dumps(data)     # TypeError: Object of type datetime is not JSON serializable

# ✅ 문자열로 변환
data["created"] = data["created"].isoformat()
print(json.dumps(data, ensure_ascii=False))
```

```text
{"created": "2026-12-07T00:00:00"}
```

읽을 때는 `datetime.fromisoformat()`으로 되돌립니다.

### JSON 오류

```python
import json

try:
    json.loads('{"name": "인구",}')
except json.JSONDecodeError as e:
    print("JSON 형식 오류:", e)
```

```text
JSON 형식 오류: Expecting property name enclosed in double quotes: line 1 column 15 (char 14)
```

메시지의 "line 1 column 15"가 문제 위치를 알려줍니다. JSON은 **작은따옴표, 마지막 쉼표, 주석**을 허용하지 않는다는 점도 기억하세요(파이썬 딕셔너리와 다릅니다).

---

## 6. CSV 다루기

CSV는 쉼표로 구분된 표 형식입니다. 직접 `split(",")`으로 자르면 **따옴표 안의 쉼표**를 처리하지 못하므로, `csv` 모듈을 쓰세요.

### 읽기: `csv.reader`

```python
import csv

with open("fruits.csv", newline="", encoding="utf-8") as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)
```

```text
['사과', '1200']
['바나나', '800']
['체리', '4500']
```

`newline=""`는 윈도우에서 줄바꿈이 중복되는 문제를 막습니다. CSV를 열 때는 **꼭** 붙이세요.

### 헤더가 있을 때: `csv.DictReader`

```text
name,price
사과,1200
바나나,800
```

```python
import csv

with open("prices.csv", newline="", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["name"], row["price"])
```

```text
사과 1200
바나나 800
```

`DictReader`는 첫 줄을 헤더로 사용해 각 행을 딕셔너리로 줍니다. 열 순서가 바뀌어도 이름으로 접근할 수 있어 안전합니다.

### 쓰기: `csv.writer`

```python
import csv

rows = [
    ["name", "price", "qty"],
    ["사과", 1200, 3],
    ["바나나", 800, 10],
]

with open("out.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerows(rows)
```

`writerow()`는 한 행, `writerows()`는 여러 행을 씁니다. 숫자를 넣어도 알아서 문자열로 변환해 줍니다.

`DictWriter`를 쓰면 딕셔너리 리스트를 쓸 수 있습니다.

```python
import csv

rows = [
    {"name": "사과", "price": 1200},
    {"name": "바나나", "price": 800},
]

with open("out2.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "price"])
    writer.writeheader()
    writer.writerows(rows)
```

### 엑셀에서 열리게 하려면

한글이 깨지지 않게 하려면 `utf-8-sig`로 저장하세요.

```python
with open("excel.csv", "w", newline="", encoding="utf-8-sig") as f:
    csv.writer(f).writerows([["이름", "점수"], ["김", 90]])
```

엑셀은 `utf-8`의 BOM을 보고 "UTF-8 파일"임을 인식합니다. `utf-8-sig`가 그 BOM을 붙여 줍니다.

---

## 7. 예외 처리: `try` / `except`

파일이 없거나, 형식이 깨졌거나, 0으로 나누는 상황은 언제든 생깁니다. 예외 처리는 "프로그램을 죽이지 않고 대응하는" 방법입니다.

```python
try:
    number = int("abc")
except ValueError:
    print("숫자로 바꿀 수 없습니다")
```

```text
숫자로 바꿀 수 없습니다
```

### 여러 예외 처리

```python
def read_number(text):
    try:
        return int(text)
    except ValueError:
        return "숫자가 아님"

print(read_number("42"))     # 42
print(read_number("사십이"))  # 숫자가 아님
```

예외 종류별로 다르게 처리할 수도 있습니다.

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("0으로 나눌 수 없습니다")
except TypeError:
    print("타입이 잘못되었습니다")
```

한 줄에 여러 예외를 묶을 수도 있습니다.

```python
try:
    value = int("abc")
except (ValueError, TypeError) as e:
    print(f"변환 실패: {e}")
```

`as e`로 예외 객체를 받으면 메시지를 확인할 수 있습니다.

```python
try:
    open("없는파일.txt", encoding="utf-8")
except FileNotFoundError as e:
    print(type(e).__name__)     # FileNotFoundError
    print(e)                    # [Errno 2] No such file or directory: '없는파일.txt'
```

### 예외 계층 구조

파이썬의 모든 예외는 `BaseException` 아래에 있습니다. 실무에서 주로 만나는 것은 `Exception`의 하위 클래스입니다.

```text
BaseException
├── SystemExit
├── KeyboardInterrupt
└── Exception
    ├── ValueError
    ├── TypeError
    ├── KeyError
    ├── IndexError
    ├── OSError
    │   ├── FileNotFoundError
    │   └── PermissionError
    └── ...
```

`except Exception:`은 대부분의 예외를 잡습니다. `except:`(클래스 생략)는 `KeyboardInterrupt`까지 잡아서 `Ctrl+C`를 막을 수 있으므로 **쓰지 마세요.**

```python
# ❌ Ctrl+C도 삼킨다
try:
    work()
except:
    pass

# ✅
try:
    work()
except Exception as e:
    print(f"오류: {e}")
```

### `else`와 `finally`

```python
def divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        print("0으로 나눌 수 없습니다")
    else:
        print(f"결과: {result}")      # 예외가 없을 때만
    finally:
        print("계산 종료")             # 항상

divide(10, 2)
divide(10, 0)
```

```text
결과: 5.0
계산 종료
0으로 나눌 수 없습니다
계산 종료
```

| 블록 | 실행 시점 |
|---|---|
| `try` | 항상 |
| `except` | 해당 예외가 발생했을 때 |
| `else` | 예외가 **없었을 때만** |
| `finally` | **항상** (예외가 나도, `return`을 만나도) |

`finally`는 파일 닫기, 연결 해제, 임시 파일 삭제처럼 **반드시 실행해야 하는 정리 작업**에 씁니다. `with`가 이 역할을 대신해 주는 경우가 많지만, 직접 자원을 다룰 때는 `finally`가 필요합니다.

```python
def risky():
    try:
        return "성공"
    finally:
        print("finally는 return보다 먼저 실행됩니다")

print(risky())
```

```text
finally는 return보다 먼저 실행됩니다
성공
```

---

## 8. 예외를 직접 발생시키고 만들기

### `raise`로 예외 발생

```python
def set_age(age):
    if age < 0:
        raise ValueError(f"나이는 0 이상이어야 합니다: {age}")
    return age

try:
    set_age(-1)
except ValueError as e:
    print(e)      # 나이는 0 이상이어야 합니다: -1
```

입력 검증에서 "잘못된 값이면 여기서 멈춰라"를 명확히 표현할 수 있습니다.

### 사용자 정의 예외

도메인에 맞는 예외를 만들면, 호출하는 쪽에서 "어떤 종류의 실패인지" 구분할 수 있습니다.

```python
class InsufficientBalance(Exception):
    """잔액이 부족할 때 발생합니다."""

def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientBalance(f"잔액 {balance}원, 요청 {amount}원")
    return balance - amount

try:
    withdraw(1000, 5000)
except InsufficientBalance as e:
    print(f"출금 실패: {e}")
```

```text
출금 실패: 잔액 1000원, 요청 5000원
```

`Exception`을 상속하면 됩니다. `pass`만 써도 되지만 docstring을 남기면 의미가 분명해집니다.

### 예외를 다시 던지기

```python
import json

def load_config(path):
    try:
        with open(path, encoding="utf-8") as f:
            return json.load(f)
    except FileNotFoundError:
        print(f"설정 파일이 없습니다: {path}")
        raise            # 잡은 예외를 그대로 다시 던짐
```

`raise`만 쓰면 현재 예외를 다시 발생시킵니다. "로그는 남기되, 호출한 쪽이 실패를 알 수 있게" 할 때 유용합니다.

원인을 함께 전달하려면 `raise ... from e`를 씁니다.

```python
def parse_config(text):
    try:
        return json.loads(text)
    except json.JSONDecodeError as e:
        raise ValueError("설정 형식이 잘못되었습니다") from e
```

```python
try:
    parse_config("{bad json}")
except ValueError as e:
    print(e)
    print(type(e.__cause__).__name__)
```

```text
설정 형식이 잘못되었습니다
JSONDecodeError
```

---

## 9. 좋은 예외 처리의 원칙

### ① 넓게 잡지 말고, 좁게 잡으세요

```python
# ❌ 무엇이 잘못됐는지 알 수 없음
try:
    process(data)
except Exception:
    pass

# ✅ 예상한 예외만
try:
    process(data)
except (KeyError, ValueError) as e:
    logger.error("데이터 처리 실패: %s", e)
```

`except Exception: pass`는 오류를 숨깁니다. 당장은 돌아가는 것처럼 보이지만, 나중에 원인을 찾기 훨씬 어려워집니다.

### ② 조용히 넘기지 마세요

```python
# ❌ 파일이 없어도 아무도 모른다
try:
    with open("config.json", encoding="utf-8") as f:
        config = json.load(f)
except Exception:
    config = {}
```

"없으면 기본값"이 정말 의도된 동작이라면 괜찮습니다. 하지만 **로그를 남기거나, 최소한 주석으로 이유를** 밝히세요.

```python
try:
    with open("config.json", encoding="utf-8") as f:
        config = json.load(f)
except FileNotFoundError:
    config = {}          # 첫 실행: 기본 설정 사용
```

### ③ `with`로 자원을 정리하세요

```python
# ✅ 예외가 나도 파일이 닫힌다
with open("data.txt", encoding="utf-8") as f:
    process(f.read())
```

### ④ 예외 메시지에 맥락을 담으세요

```python
# ❌ 무엇이 실패했는지 모름
raise ValueError("invalid")

# ✅
raise ValueError(f"사용자 ID는 양수여야 합니다: {user_id}")
```

---

## 10. 자주 하는 실수와 오류 해결

| 오류 | 원인 | 해결 |
|---|---|---|
| `FileNotFoundError` | 경로 오타, 상대 경로 기준 착각 | 절대 경로 확인, `Path.cwd()`, `exists()` |
| `PermissionError` | 파일이 열려 있거나 권한 없음 | 엑셀 등 프로그램 종료, 권한 확인 |
| `IsADirectoryError` | 폴더를 파일로 열음 | 경로 확인 |
| `UnicodeDecodeError: 'cp949' codec can't decode...` | 인코딩 불일치 | `encoding="utf-8"` 또는 `"utf-8-sig"` |
| `UnicodeEncodeError` | 저장 시 인코딩 불가 문자 | `encoding="utf-8"` |
| `json.JSONDecodeError` | 형식 오류(작은따옴표, 마지막 쉼표) | `json.loads`, 오류 위치 확인 |
| `TypeError: write() argument must be str` | 숫자를 `write()` | `str()` 또는 f-string |
| `FileExistsError` | `"x"` 모드로 기존 파일 | 다른 이름, `"w"` 사용 |
| `csv.Error: line contains NUL` | 바이너리 파일을 텍스트로 읽음 | `"rb"` + `io.TextIOWrapper` |
| CSV가 한 줄로 붙음 | `writelines()`에 `\n` 누락 | 요소에 `\n` 추가 |
| 윈도우에서 CSV 줄이 두 번 띄어짐 | `newline=""` 누락 | `newline=""` 지정 |
| 엑셀에서 한글 깨짐 | BOM 없는 UTF-8 | `encoding="utf-8-sig"` |

### `UnicodeDecodeError` 해결 순서

1. 파일을 만든 프로그램이 무엇인지 확인 (엑셀 → `cp949` 또는 `utf-8-sig`)
2. `encoding="utf-8"`로 시도
3. 실패하면 `encoding="cp949"` 시도
4. 그래도 안 되면 `errors="replace"`로 일단 읽고 원인 조사

```python
with open("unknown.txt", encoding="utf-8", errors="replace") as f:
    print(f.read())
```

`errors="replace"`는 깨진 글자를 ``로 바꿔 읽습니다. 데이터를 살릴 수는 있지만 원본이 손상되므로, 마지막 수단으로만 쓰세요.

### 경로의 기준을 확인하세요

상대 경로는 **현재 작업 디렉터리**를 기준으로 합니다. 스크립트 파일의 위치가 아닙니다.

```python
from pathlib import Path

print(Path.cwd())              # 현재 작업 디렉터리
print(Path(__file__).parent)   # 이 스크립트가 있는 폴더
```

스크립트 기준으로 파일을 찾으려면 `Path(__file__).parent / "data.txt"`처럼 씁니다. 어디서 실행해도 같은 파일을 가리키게 하려면 이 방식이 안전합니다.

---

## 11. 스스로 점검하기

### 연습 1 — 줄 수와 단어 수 세기

`memo.txt`를 읽어 전체 줄 수와 단어 수를 출력하세요. 빈 줄은 세지 않습니다.

**정답**

```python
line_count = 0
word_count = 0

with open("memo.txt", encoding="utf-8") as f:
    for line in f:
        if not line.strip():
            continue
        line_count += 1
        word_count += len(line.split())

print(f"줄 {line_count}개, 단어 {word_count}개")
```

### 연습 2 — JSON 설정 읽기

`config.json`이 없으면 기본값 `{"theme": "light", "font_size": 14}`를 사용하고, 있으면 읽어서 `theme`을 출력하세요. 형식이 깨졌을 때도 기본값으로 대체하세요.

**정답**

```python
import json

DEFAULT = {"theme": "light", "font_size": 14}

def load_config(path):
    try:
        with open(path, encoding="utf-8") as f:
            return json.load(f)
    except FileNotFoundError:
        return DEFAULT.copy()
    except json.JSONDecodeError:
        print("설정 파일 형식이 잘못되어 기본값을 사용합니다")
        return DEFAULT.copy()

config = load_config("config.json")
print(config["theme"])
```

### 연습 3 — CSV를 JSON으로

`prices.csv`(name,price 헤더)를 읽어 `prices.json`으로 저장하세요. 가격은 정수로 변환합니다.

**정답**

```python
import csv
import json

rows = []
with open("prices.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        rows.append({"name": row["name"], "price": int(row["price"])})

with open("prices.json", "w", encoding="utf-8") as f:
    json.dump(rows, f, ensure_ascii=False, indent=2)

print(rows)
```

```text
[{'name': '사과', 'price': 1200}, {'name': '바나나', 'price': 800}]
```

### 연습 4 — 안전한 나눗셈

두 수를 입력받아 나눗셈 결과를 출력하되, 0으로 나누거나 숫자가 아닌 입력이 들어오면 안내 메시지를 출력하세요.

**정답**

```python
try:
    a = int(input("첫 번째 수: "))
    b = int(input("두 번째 수: "))
    print(f"결과: {a / b}")
except ValueError:
    print("숫자를 입력해 주세요")
except ZeroDivisionError:
    print("0으로 나눌 수 없습니다")
```

---

## 📝 마치며

8편의 핵심을 정리합니다.

- 파일은 **항상 `with open(...)`** 으로 열어 자동으로 닫히게 하세요.
- `"r"`은 읽기, `"w"`는 **기존 내용 삭제**, `"a"`는 추가, `"x"`는 새 파일만입니다.
- `encoding="utf-8"`을 명시하세요. 엑셀 CSV는 `utf-8-sig`가 안전합니다.
- 큰 파일은 `for line in f`로 한 줄씩 읽으세요. `read()`는 전체를 메모리에 올립니다.
- `pathlib.Path`는 경로를 객체로 다뤄 `read_text`, `glob`, `mkdir`을 간결하게 해 줍니다.
- JSON은 `dumps`/`loads`(문자열), `dump`/`load`(파일)입니다. 한글은 `ensure_ascii=False`.
- CSV는 `csv` 모듈을 쓰고, 열 때 `newline=""`를 꼭 넣으세요.
- `try/except/else/finally`에서 `else`는 예외가 없을 때만, `finally`는 항상 실행됩니다.
- `except Exception: pass`는 오류를 숨깁니다. **좁게 잡고, 맥락을 남기세요.**
- 직접 만든 예외는 `Exception`을 상속합니다. `raise ... from e`로 원인을 연결할 수 있습니다.

다음 9편에서는 **객체지향 프로그래밍**을 다룹니다. `class`와 `__init__`, 상속과 합성, `@property`, 매직 메서드(`__str__`, `__eq__`, `__len__`), 그리고 `@dataclass`까지 정리합니다. 8편에서 만든 파일 처리 코드를 클래스로 묶으면 어떻게 달라지는지도 함께 보여 드리겠습니다.

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 7편 모듈과 가상환경](/python/python-grammar-07-modules-packages-venv/) · **8편 · 파일 입출력과 예외 처리** · [시리즈 전체 보기](/categories/#python) · [9편 객체지향 →](/python/python-grammar-09-oop/)

오늘도 즐거운 코딩 하세요! 😊
