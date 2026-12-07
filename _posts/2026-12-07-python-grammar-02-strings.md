---
layout: single
title: "[파이썬 문법 #02] 문자열 완전 정복: 인덱싱, 슬라이싱, f-string, 핵심 메서드"
classes: wide
toc: true
categories: [Python]
tags: [파이썬, Python, 파이썬문법, 문자열, f-string, 슬라이싱, 문자열메서드]
excerpt: "파이썬에서 가장 자주 만나는 타입인 문자열을 한 편에 정리했습니다. 인덱싱과 슬라이싱의 규칙, 불변성 때문에 생기는 실수, 실무에서 바로 쓰는 f-string 서식과 핵심 메서드 15가지까지 예제와 출력으로 확인합니다."
---

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 1편 변수와 자료형](/python/python-grammar-01-variables-types-io/) · **2편 · 문자열** · [시리즈 전체 보기](/categories/#python) · [3편 연산자와 조건문 →](/python/python-grammar-03-operators-conditionals/)

안녕하세요! 2편에서는 **문자열(str)** 을 다룹니다.

파이썬 코드를 쓰다 보면 문자열을 만지지 않는 날이 없습니다. 파일 경로, 로그 한 줄, 사용자 입력, JSON 키, 화면에 보여줄 문장까지 전부 문자열입니다. 그런데 문자열은 "그냥 글자"라서 쉬워 보이면서도, **불변(immutable)** 이라는 성질과 **인덱스 규칙** 때문에 입문자가 가장 많이 헤매는 타입이기도 합니다.

이번 편은 세 부분으로 나눠 진행합니다. ① 문자열을 만들고 자르는 법, ② 원하는 모양으로 서식 지정하는 법(f-string), ③ 자주 쓰는 메서드와 실전 패턴입니다. 3편 이후의 모든 예제에 문자열이 등장하므로, 여기서 확실히 잡고 가면 뒤가 편해집니다.

---

## 1. 문자열을 만드는 여러 가지 방법

```python
s1 = "큰따옴표"
s2 = '작은따옴표'
s3 = """여러 줄
문자열"""
s4 = '''이것도
여러 줄'''
print(s1, s2)
print(s3)
```

```text
큰따옴표 작은따옴표
여러 줄
문자열
```

큰따옴표와 작은따옴표는 **완전히 같습니다**. 문자열 안에 따옴표가 들어갈 때 편한 쪽을 고르면 됩니다.

```python
print("He said \"hello\"")     # 이스케이프
print('He said "hello"')       # 바깥을 작은따옴표로
print("It's mine")             # 안쪽에 작은따옴표
```

```text
He said "hello"
He said "hello"
It's mine
```

### 이스케이프 시퀀스

| 표기 | 의미 |
|---|---|
| `\n` | 줄바꿈 |
| `\t` | 탭 |
| `\\` | 역슬래시 하나 |
| `\'` `\"` | 따옴표 |
| `\0` | 널 문자 |

윈도우 경로처럼 역슬래시가 많은 문자열은 **원시 문자열(raw string)** 이 편합니다.

```python
path = r"C:\Users\ingo\Documents\report.txt"
print(path)        # C:\Users\ingo\Documents\report.txt
print(len(path))   # 34
```

`r`을 붙이면 `\n` 같은 이스케이프를 해석하지 않습니다. 정규표현식을 다룰 때도 거의 필수입니다.

> ⚠️ 원시 문자열도 **끝에 역슬래시를 둘 수는 없습니다.** `r"C:\"`는 문법 오류입니다. `r"C:\\"` 또는 `"C:\\"`를 쓰세요.

### 문자열 연결과 반복

```python
print("파이" + "썬")          # 파이썬
print("=" * 20)               # ====================
print("-" * 3 + ">" )         # --->
```

`+`는 문자열끼리만 됩니다. 숫자와 섞으면 `TypeError`입니다.

```python
# print("나이: " + 20)        # TypeError
print("나이: " + str(20))     # 나이: 20
print(f"나이: {20}")          # 나이: 20  ← f-string이 더 편하다
```

---

## 2. 인덱싱: 0부터 시작하고, 뒤에서는 -1부터

문자열은 문자들의 **순서 있는 나열**입니다. 각 문자에는 0부터 시작하는 번호(인덱스)가 붙습니다.

```text
 P  y  t  h  o  n
 0  1  2  3  4  5
-6 -5 -4 -3 -2 -1
```

```python
s = "Python"
print(s[0])      # P
print(s[5])      # n
print(s[-1])     # n
print(s[-6])     # P
print(len(s))    # 6
```

`s[6]`이나 `s[-7]`은 범위를 벗어나므로 `IndexError: string index out of range`가 납니다. **슬라이싱은 예외가 나지 않지만 인덱싱은 난다**는 차이가 중요합니다.

```python
# print(s[6])    # IndexError: string index out of range
print(s[2:100])  # thon  ← 범위를 넘어도 잘린다
```

### 문자열은 불변입니다

```python
s = "Python"
# s[0] = "J"     # TypeError: 'str' object does not support item assignment
s = "J" + s[1:]
print(s)         # Jython
```

문자 하나를 바꾸는 문법은 없습니다. **새 문자열을 만들어 변수에 다시 붙이는** 방식뿐입니다. 이 성질 때문에 문자열 메서드는 모두 **원본을 바꾸지 않고 새 문자열을 반환**합니다.

```python
text = "  hello  "
print(text.strip())      # hello
print(repr(text))        # '  hello  '  ← 원본은 그대로
```

`text.strip()`의 결과를 변수에 담지 않으면 아무 일도 일어나지 않습니다. 초보자가 가장 많이 하는 실수입니다.

```python
text.strip()             # 아무 효과 없음
text = text.strip()      # 이렇게 담아야 한다
```

---

## 3. 슬라이싱: `s[start:stop:step]`

슬라이싱은 **`start` 이상 `stop` 미만**을 잘라냅니다. `stop`은 포함되지 않습니다. 이 규칙 하나만 기억하면 됩니다.

```python
s = "Python"
print(s[0:3])     # Pyt
print(s[2:5])     # tho
print(s[:3])      # Pyt   (start 생략 = 0)
print(s[3:])      # hon   (stop 생략 = 끝)
print(s[:])       # Python (전체 복사)
print(s[1:5:2])   # yh    (한 칸씩 건너뛰기)
```

### 음수 인덱스와 역순

```python
s = "Python"
print(s[-3:])      # hon
print(s[:-3])      # Pyt
print(s[-4:-2])    # th
print(s[::-1])     # nohtyP  ← 문자열 뒤집기
print(s[::-2])     # nhy
```

`[::-1]`은 회문(palindrome) 검사에 그대로 쓸 수 있습니다.

```python
word = "기러기"
print(word == word[::-1])     # True

sentence = "A man a plan a canal Panama".replace(" ", "").lower()
print(sentence == sentence[::-1])   # True
```

### 범위를 벗어나도 안전한 이유

```python
print("abc"[1:100])    # bc
print("abc"[:100])     # abc
print("abc"[100:])     # ''  ← 빈 문자열
print("abc"[3:1])      # ''  ← start가 stop보다 크면 빈 문자열
```

슬라이싱은 내부적으로 "가능한 범위로 잘라낸다"고 동작하기 때문에 `IndexError`가 없습니다. 반면 `s[100]`은 오류입니다.

### `step`에 음수를 쓰면 방향이 뒤집힙니다

```python
s = "abcdef"
print(s[5:1:-1])     # fedc   ← 5에서 시작해 1까지(1 미포함) 거꾸로
print(s[::-1])       # fedcba
```

`step`이 음수일 때 `start`는 `stop`보다 커야 합니다. `s[1:5:-1]`은 빈 문자열입니다.

---

## 4. f-string: 문자열 서식의 표준

파이썬 3.6부터 들어온 f-string은 `f"..."` 안에 **값과 식**을 직접 넣을 수 있습니다. `%` 서식이나 `str.format()`보다 짧고 빠르고 읽기 쉽습니다.

```python
name = "인구"
age = 46
print(f"안녕하세요, {name}님! 내년에는 {age + 1}세가 됩니다.")
```

```text
안녕하세요, 인구님! 내년에는 47세가 됩니다.
```

괄호 안에는 **표현식**이 들어갈 수 있습니다. 함수 호출, 연산, 메서드 호출도 됩니다.

```python
prices = [1200, 3400, 5600]
print(f"총 {len(prices)}건, 합계 {sum(prices):,}원")
print(f"가장 비싼 항목: {max(prices):,}원")
```

```text
총 3건, 합계 10,200원
가장 비싼 항목: 5,600원
```

### 서식 지정자: `{값:형식}`

콜론 뒤에 오는 부분이 서식 지정자입니다. 외우지 말고 표로 두고 찾아 쓰세요.

| 형식 | 예 | 결과 | 설명 |
|---|---|---|---|
| `:,` | `f"{1234567:,}"` | `1,234,567` | 천 단위 구분 |
| `:.2f` | `f"{3.14159:.2f}"` | `3.14` | 소수 둘째 자리까지 |
| `:.1%` | `f"{0.873:.1%}"` | `87.3%` | 퍼센트 |
| `:03d` | `f"{5:03d}"` | `005` | 0으로 채운 정수 3자리 |
| `:>10` | `f"{'abc':>10}"` | `       abc` | 오른쪽 정렬 |
| `:<10` | `f"{'abc':<10}"` | `abc       ` | 왼쪽 정렬 |
| `:^10` | `f"{'abc':^10}"` | `   abc    ` | 가운데 정렬 |
| `:*^10` | `f"{'abc':*^10}"` | `***abc****` | 채움 문자 지정 |
| `:.3` | `f"{3.14159:.3}"` | `3.14` | 유효 숫자 3개 |
| `:e` | `f"{12345:e}"` | `1.234500e+04` | 지수 표기 |
| `:b` `:o` `:x` | `f"{255:x}"` | `ff` | 2·8·16진수 |
| `:#x` | `f"{255:#x}"` | `0xff` | 접두어 포함 |

```python
value = 42
print(f"[{value:>5}]")     # [   42]
print(f"[{value:<5}]")     # [42   ]
print(f"[{value:^5}]")     # [ 42  ]
print(f"[{value:05d}]")    # [00042]
print(f"[{value:+d}]")     # [+42]
```

정렬과 채움은 CLI 표를 만들 때 특히 유용합니다.

```python
rows = [("apple", 1200, 3), ("banana", 800, 10), ("cherry", 4500, 2)]
print(f"{'item':<8}{'price':>8}{'qty':>6}")
print("-" * 22)
for name, price, qty in rows:
    print(f"{name:<8}{price:>8,}{qty:>6}")
print("-" * 22)
print(f"{'total':<8}{sum(p * q for _, p, q in rows):>14,}")
```

```text
item       price   qty
----------------------
apple      1,200     3
banana       800    10
cherry     4,500     2
----------------------
total           20,600
```

> 💡 한글은 터미널에서 영문보다 넓게 그려지기 때문에, 한글과 영문이 섞인 표는 위처럼 완벽하게 정렬되지 않을 수 있습니다. 정확한 폭 정렬이 필요하면 `unicodedata.east_asian_width()`로 넓이를 계산하는 방법을 씁니다. 웹 화면에서는 CSS가 알아서 처리하므로 신경 쓰지 않아도 됩니다.

### 날짜 서식

`datetime` 객체는 f-string 안에서 `strftime` 형식을 그대로 쓸 수 있습니다.

```python
from datetime import datetime, date

now = datetime(2026, 12, 7, 23, 30, 5)
print(f"{now:%Y-%m-%d %H:%M:%S}")     # 2026-12-07 23:30:05
print(f"{now:%Y년 %m월 %d일}")         # 2026년 12월 07일
print(f"{date(2026, 12, 7):%A}")      # Monday
```

### 디버깅용 `=` (파이썬 3.8+)

f-string 끝에 `=`를 붙이면 **식과 값을 함께** 출력합니다. 로그를 찍을 때 아주 편합니다.

```python
count = 3
ratio = 0.873
print(f"{count=}, {ratio=}")
print(f"{count * 2 = }")
```

```text
count=3, ratio=0.873
count * 2 = 6
```

### 따옴표 중첩

f-string 안에서 딕셔너리 키를 쓸 때는 바깥과 다른 따옴표를 써야 합니다(3.11 이하 기준).

```python
data = {"name": "인구", "score": 90}
print(f"{data['name']}님의 점수는 {data['score']}점")
```

```text
인구님의 점수는 90점
```

파이썬 3.12부터는 같은 종류의 따옴표도 쓸 수 있지만, 버전 호환을 위해 **바깥은 큰따옴표, 안쪽은 작은따옴표**를 쓰는 습관이 안전합니다.

### f-string에서 중괄호를 문자로 출력하려면

`{`와 `}`는 두 번 써서 이스케이프합니다.

{% raw %}
```python
print(f"중괄호는 {{ }} 로 표시합니다")
print(f"{{'key': 1}}")
```
{% endraw %}

```text
중괄호는 { } 로 표시합니다
{'key': 1}
```

---

## 5. 꼭 알아야 할 문자열 메서드

메서드는 `문자열.메서드()` 형태로 호출합니다. 아래 표는 실무에서 사용 빈도가 높은 순서대로 정리한 것입니다.

| 메서드 | 하는 일 | 예 → 결과 |
|---|---|---|
| `len(s)` | 길이 (함수) | `len("abc")` → `3` |
| `s.split(sep)` | 구분자로 나눠 리스트로 | `"a,b".split(",")` → `['a', 'b']` |
| `sep.join(리스트)` | 리스트를 하나로 합침 | `"-".join(["a","b"])` → `'a-b'` |
| `s.strip()` | 양끝 공백·개행 제거 | `"  hi \n".strip()` → `'hi'` |
| `s.replace(a, b)` | 문자열 치환 | `"a-b".replace("-", "_")` → `'a_b'` |
| `s.upper()` / `s.lower()` | 대소문자 변환 | `"Ab".lower()` → `'ab'` |
| `s.find(x)` | 위치, 없으면 `-1` | `"abc".find("c")` → `2` |
| `s.index(x)` | 위치, 없으면 `ValueError` | `"abc".index("z")` → 오류 |
| `s.count(x)` | 등장 횟수 | `"banana".count("a")` → `3` |
| `s.startswith(x)` | 접두사 확인 | `"img.png".startswith("img")` → `True` |
| `s.endswith(x)` | 접미사 확인 | `"img.png".endswith(".png")` → `True` |
| `x in s` | 포함 여부 | `"py" in "python"` → `True` |
| `s.zfill(n)` | 앞을 0으로 채움 | `"42".zfill(5)` → `'00042'` |
| `s.center(n)` | 가운데 정렬 | `"hi".center(6, "-")` → `'--hi--'` |
| `s.splitlines()` | 줄 단위로 나눔 | `"a\nb".splitlines()` → `['a', 'b']` |

### `split()`과 `split(" ")`은 다릅니다

가장 많이 헷갈리는 부분입니다.

```python
line = "  사과   바나나  체리 "
print(line.split())         # ['사과', '바나나', '체리']  ← 공백 여러 개를 하나로
print(line.split(" "))      # ['', '', '사과', '', '', '바나나', '', '체리', '']
```

인자 없이 `split()`을 호출하면 **연속된 공백을 하나의 구분자로 취급하고, 앞뒤 공백도 무시**합니다. 반면 `split(" ")`은 공백 하나하나를 구분자로 봅니다. 사용자 입력을 나눌 때는 거의 항상 `split()`이 맞습니다.

몇 번만 나누고 싶을 때는 `maxsplit`을 씁니다.

```python
log = "2026-12-07 10:23:45 ERROR DB timeout"
date, time, level, message = log.split(maxsplit=3)
print(date, time, level, message)
```

```text
2026-12-07 10:23:45 ERROR DB timeout
```

`maxsplit=3`이면 앞에서 3번만 나누므로 마지막 조각에 나머지 전체가 들어갑니다. 로그 레벨 뒤의 메시지에 공백이 많을 때 유용합니다.

### `join()`은 문자열 리스트에만

```python
words = ["파이썬", "문법", "시리즈"]
print(" ".join(words))          # 파이썬 문법 시리즈
print("".join(["a", "b"]))      # ab
print("\n".join(words))
```

```text
파이썬 문법 시리즈
ab
파이썬
문법
시리즈
```

숫자가 섞여 있으면 `TypeError`가 납니다. `map(str, ...)`로 먼저 변환하세요.

```python
nums = [1, 2, 3]
print(", ".join(map(str, nums)))     # 1, 2, 3
```

`+`로 반복 연결하는 것보다 `join()`이 훨씬 빠릅니다. 문자열은 불변이므로 `s += x`를 반복하면 매번 새 문자열을 만들기 때문입니다. 반복문 안에서 수천 개를 이어 붙일 때는 리스트에 모아 `join()`하는 습관을 들이세요.

### `strip()`은 '문자 집합'을 제거합니다

`strip("abc")`는 "abc라는 문자열"을 떼는 것이 아니라 **a, b, c 각각의 문자를 양끝에서 제거**합니다.

```python
print("xxhixx".strip("x"))       # hi
print("abcHelloabc".strip("abc"))  # Hello
print("---제목---".strip("-"))     # 제목
```

접두사/접미사만 정확히 떼고 싶다면 `removeprefix()` / `removesuffix()`(3.9+)를 쓰세요.

```python
print("https://example.com".removeprefix("https://"))   # example.com
print("report.csv".removesuffix(".csv"))                # report
print("aXa".strip("a"))                                 # X
```

### 찾기: `find` vs `index`

```python
s = "hello world"
print(s.find("world"))       # 6
print(s.find("python"))      # -1
print(s.count("o"))          # 2
# print(s.index("python"))   # ValueError: substring not found

if "world" in s:
    print("포함되어 있습니다")
```

존재 여부만 필요하면 `in`이 가장 읽기 좋습니다. 위치가 필요하고 없을 수도 있으면 `find`, 반드시 있어야 한다면 `index`를 씁니다.

### 문자 분류 메서드

```python
print("123".isdigit())      # True
print("12.3".isdigit())     # False  ← 소수점 때문에
print("abc".isalpha())      # True
print("abc123".isalnum())   # True
print("   ".isspace())      # True
print("Hello".istitle())    # True
```

`isdigit()`은 숫자처럼 생긴 유니코드 문자(예: `²`)도 `True`가 될 수 있습니다. 입력 검증에는 `str.isdecimal()`이 더 엄격합니다.

```python
print("²".isdigit())        # True
print("²".isdecimal())      # False
```

---

## 6. 실전 패턴

### ① 로그 한 줄 파싱

```python
line = "2026-12-07 10:23:45|ERROR|결제 실패: 잔액 부족 (code=402)"
stamp, level, message = line.split("|", 2)
print(f"시각: {stamp}")
print(f"레벨: {level}")
print(f"내용: {message}")
```

```text
시각: 2026-12-07 10:23:45
레벨: ERROR
내용: 결제 실패: 잔액 부족 (code=402)
```

### ② 개인정보 마스킹

```python
def mask_name(name):
    if len(name) <= 1:
        return name
    return name[0] + "*" * (len(name) - 1)

def mask_phone(phone):
    digits = phone.replace("-", "")
    return f"{digits[:3]}-****-{digits[-4:]}"

print(mask_name("강인구"))          # 강**
print(mask_phone("010-1234-5678"))  # 010-****-5678
```

### ③ 이메일에서 아이디와 도메인 분리

```python
email = "ingo@example.com"
user, sep, domain = email.partition("@")
print(user)     # ingo
print(domain)   # example.com
print(sep)      # @
```

`partition()`은 구분자가 없어도 **항상 3개의 값을** 돌려줍니다. 구분자가 없으면 `(원본, "", "")`이 됩니다. `split("@")`을 쓰면 구분자가 없을 때 값이 1개뿐이라 언패킹 오류가 납니다.

```python
print("no-at-sign".partition("@"))    # ('no-at-sign', '', '')
```

### ④ 단어 빈도 세기

```python
text = "the quick brown fox jumps over the lazy dog the end"
words = text.split()
counts = {}
for w in words:
    w = w.lower()
    counts[w] = counts.get(w, 0) + 1

top = sorted(counts.items(), key=lambda kv: kv[1], reverse=True)[:3]
print(top)
```

```text
[('the', 3), ('quick', 1), ('brown', 1)]
```

딕셔너리의 `get()`은 5편에서 자세히 다룹니다. 지금은 "없으면 0에서 시작해 1을 더한다" 정도로 읽으면 됩니다.

### ⑤ 문자열 뒤집기와 회문

```python
def is_palindrome(text):
    cleaned = "".join(ch.lower() for ch in text if ch.isalnum())
    return cleaned == cleaned[::-1]

print(is_palindrome("기러기"))                     # True
print(is_palindrome("A man, a plan, a canal: Panama"))  # True
print(is_palindrome("파이썬"))                      # False
```

---

## 7. 자주 하는 실수와 오류 해결

| 오류/증상 | 원인 | 해결 |
|---|---|---|
| `TypeError: 'str' object does not support item assignment` | 문자열 인덱스에 대입 | `s = s[:i] + "x" + s[i+1:]` 또는 리스트로 변환 후 `join` |
| `IndexError: string index out of range` | 인덱스가 길이 이상 | `len(s)` 확인, 슬라이싱 사용 |
| `TypeError: can only concatenate str (not "int") to str` | `+`로 숫자와 연결 | `str()` 또는 f-string |
| `TypeError: sequence item 0: expected str instance, int found` | `join()`에 숫자 | `"".join(map(str, nums))` |
| `strip()` 했는데 값이 안 바뀜 | 불변 타입이라 반환값을 안 받음 | `s = s.strip()` |
| `split(" ")` 결과에 빈 문자열 | 연속 공백을 각각 구분자로 봄 | `split()` (인자 없이) |
| `"10" < "9"`가 `True` | 문자열은 사전순 비교 | `int()`로 변환 후 비교 |
| `find()` 결과가 `-1` | 찾는 문자열이 없음 | `in`으로 먼저 확인 |
| `replace()`가 일부만 바뀜 | 기본은 전체 치환, `count` 인자 확인 | `s.replace(a, b)` 전체 / `s.replace(a, b, 1)` 첫 개만 |
| 한글 길이가 예상과 다름 | `len()`은 글자 수, 바이트 수 아님 | 바이트는 `len(s.encode("utf-8"))` |
| f-string에서 `SyntaxError` | 중괄호 이스케이프 누락 | 중괄호를 두 번 써서 표기 |
| `UnicodeDecodeError` | 파일 인코딩 불일치 (8편) | `encoding="utf-8"` 지정 |

### 문자열 비교는 사전순입니다

```python
print("apple" < "banana")    # True
print("Python" == "python")  # False  ← 대소문자 구분
print("10" < "9")            # True   ← 문자열 비교!
print(int("10") < int("9"))  # False  ← 숫자 비교
```

숫자처럼 생긴 문자열을 비교할 때는 반드시 정수로 바꾸세요. 정렬에서도 같은 함정이 생깁니다.

```python
codes = ["10", "9", "100"]
print(sorted(codes))                 # ['10', '100', '9']
print(sorted(codes, key=int))        # ['9', '10', '100']
```

### 대소문자 구분 없는 비교

```python
a, b = "Hello", "hello"
print(a.lower() == b.lower())        # True
print(a.casefold() == b.casefold())  # True  ← 유니코드까지 고려하면 casefold가 더 정확
```

### `is`로 문자열을 비교하지 마세요

작은 문자열은 파이썬이 내부적으로 재사용하기 때문에 `is`가 `True`로 나올 때가 있습니다. 하지만 보장이 없습니다.

```python
a = "hello"
b = "".join(["hel", "lo"])
print(a == b)     # True
print(a is b)     # False (환경에 따라 다를 수 있음)
```

값 비교는 **항상 `==`** 입니다.

---

## 8. 스스로 점검하기

### 연습 1 — 파일명 정리

`"  Report_Final(2).CSV  "`라는 문자열에서 앞뒤 공백을 지우고, 확장자를 소문자로 바꿔 `report_final(2).csv`를 만드세요. (대소문자는 `lower()`로 통일)

**정답**

```python
name = "  Report_Final(2).CSV  "
cleaned = name.strip().lower()
print(cleaned)      # report_final(2).csv
```

### 연습 2 — 주민번호 마스킹

`"900101-1234567"` 형태의 문자열을 받아 뒤 7자리를 `*******`로 가린 문자열을 만드세요.

**정답**

```python
def mask_rrn(rrn):
    front, _, _ = rrn.partition("-")
    return f"{front}-*******"

print(mask_rrn("900101-1234567"))     # 900101-*******
```

### 연습 3 — 표 만들기

다음 데이터를 f-string 서식으로 정렬해 출력하세요. (품목은 왼쪽 정렬 10칸, 금액은 오른쪽 정렬 10칸에 천 단위 콤마)

```python
items = [("노트북", 1590000), ("마우스", 29000), ("모니터", 349000)]
```

**정답**

```python
items = [("노트북", 1590000), ("마우스", 29000), ("모니터", 349000)]
for name, price in items:
    print(f"{name:<10}{price:>10,}")
```

```text
노트북        1,590,000
마우스           29,000
모니터          349,000
```

> 한글은 영문보다 넓게 그려지므로, 결과가 위처럼 살짝 어긋나 보일 수 있습니다. 브라우저나 엑셀에서는 문제가 되지 않습니다.

---

## 📝 마치며

2편의 핵심을 정리합니다.

- 문자열은 **불변**입니다. 모든 메서드는 새 문자열을 반환하므로 반환값을 변수에 담아야 합니다.
- 인덱스는 0부터, 음수는 뒤에서부터. **인덱싱은 범위를 넘으면 오류, 슬라이싱은 안전**합니다.
- 슬라이싱은 `start` 이상 `stop` 미만입니다. `s[::-1]`은 뒤집기, `s[:]`는 전체 복사입니다.
- f-string은 값·식·서식 지정자를 한 줄에 담는 표준 도구입니다. `:,` `:.2f` `:>10` `:03d` 네 가지만 익혀도 대부분 해결됩니다.
- `split()`(인자 없음)과 `split(" ")`은 다릅니다. 사용자 입력에는 인자 없는 `split()`을 쓰세요.
- `join()`은 문자열 리스트 전용이고, 반복 연결보다 빠릅니다.
- `strip("x")`는 접두사가 아니라 **문자 집합**을 제거합니다. 접두사는 `removeprefix()`를 쓰세요.
- 문자열 비교는 사전순·대소문자 구분입니다. 숫자 비교는 `int()`로 변환하세요.

다음 3편에서는 **연산자와 조건문**을 다룹니다. 파이썬의 `if`가 "비어 있으면 거짓"으로 판단하는 규칙, `and`/`or`가 값을 돌려주는 특성, 그리고 3.10에서 추가된 `match` 문까지 정리합니다. 조건문은 프로그램의 갈림길을 만드는 문법이니, 3편에서 확실히 다져두겠습니다.

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 1편 변수와 자료형](/python/python-grammar-01-variables-types-io/) · **2편 · 문자열** · [시리즈 전체 보기](/categories/#python) · [3편 연산자와 조건문 →](/python/python-grammar-03-operators-conditionals/)

오늘도 즐거운 코딩 하세요! 😊
