---
layout: single
title: "[파이썬 문법 #07] 모듈, 패키지, 가상환경: import 원리부터 venv와 pip까지"
classes: wide
toc: true
categories: [Python]
tags: [파이썬, Python, 파이썬문법, 모듈, 패키지, import, venv, pip, 가상환경]
excerpt: "코드가 길어지면 파일을 나눠야 하고, 파일이 늘면 환경을 분리해야 합니다. import의 탐색 순서와 캐시, if __name__ == \"__main__\"의 의미, 패키지 구조, venv와 pip로 프로젝트별 환경을 관리하는 법을 정리했습니다."
---

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 6편 함수와 스코프](/python/python-grammar-06-functions-scope/) · **7편 · 모듈과 가상환경** · [시리즈 전체 보기](/categories/#python) · [8편 파일 입출력과 예외 처리 →](/python/python-grammar-08-files-exceptions/)

안녕하세요! 7편에서는 **모듈, 패키지, 가상환경**을 다룹니다.

6편까지는 한 파일 안에서 코드를 정리하는 법을 배웠습니다. 하지만 프로젝트가 커지면 한 파일로는 감당이 안 됩니다. 파일을 나누고, 남이 만든 라이브러리를 가져다 쓰고, 프로젝트마다 다른 버전의 라이브러리를 설치해야 합니다. 이 모든 일의 중심에 `import`와 `venv`가 있습니다.

이번 편은 세 부분입니다. ① `import`가 실제로 무엇을 하는지, ② `if __name__ == "__main__"`이 왜 필요한지, ③ `venv`와 `pip`로 환경을 분리하는 법입니다. 파이썬을 조금 써본 분들이 가장 많이 부딪히는 `ModuleNotFoundError`의 원인도 여기서 대부분 설명됩니다.

---

## 1. 모듈: 파이썬 파일 하나

**모듈은 `.py` 파일 하나**입니다. 파일 이름이 곧 모듈 이름이 됩니다.

```text
myproject/
├── main.py
└── calculator.py
```

`calculator.py`에 함수를 정의하고, `main.py`에서 가져다 씁니다.

```python
# calculator.py
def add(a, b):
    return a + b

def multiply(a, b):
    return a * b

PI = 3.14159
```

```python
# main.py
import calculator

print(calculator.add(3, 4))         # 7
print(calculator.multiply(3, 4))    # 12
print(calculator.PI)                # 3.14159
```

`import calculator`는 파일을 실행해서 **모듈 객체**를 만들고, 그 안의 이름들을 `calculator.`로 접근하게 해줍니다.

### `import`의 여러 형태

```python
import math                      # math.sqrt(...)
import math as m                 # m.sqrt(...)
from math import sqrt            # sqrt(...)
from math import sqrt, pi        # 여러 개
from math import sqrt as root    # 이름 바꾸기
```

| 형태 | 장점 | 단점 |
|---|---|---|
| `import math` | 출처가 명확 | 이름이 길어짐 |
| `from math import sqrt` | 짧게 씀 | 어디서 온 함수인지 흐려짐 |
| `from math import *` | 전부 가져옴 | **이름 충돌 위험, 사용 지양** |

`from math import *`는 `math`의 모든 이름을 현재 네임스페이스에 풀어놓습니다. 내가 정의한 `sqrt`와 충돌할 수 있고, 어떤 이름이 어디서 왔는지 알 수 없게 됩니다. **라이브러리 코드에서도 권장되지 않습니다.**

```python
from math import sqrt
print(sqrt(16))       # 4.0
```

### 모듈은 한 번만 실행됩니다

같은 모듈을 여러 번 `import`해도 **최초 한 번만 실행**되고, 이후에는 `sys.modules` 캐시에서 가져옵니다.

```python
# hello.py
print("hello 모듈이 로드되었습니다")

def greet():
    return "안녕하세요"
```

```python
# main.py
import hello
import hello       # 두 번째 import는 실행되지 않음
print(hello.greet())
```

```text
hello 모듈이 로드되었습니다
안녕하세요
```

이 동작 덕분에 모듈 최상위에 실행 코드를 두면 예상치 못한 시점에 실행될 수 있습니다. 그래서 보통 **정의만 두고, 실행은 함수로 감싸거나 `__main__` 블록에** 넣습니다.

### `import`는 어디를 찾는가

`import`는 다음 순서로 모듈을 찾습니다.

1. **현재 실행 중인 스크립트의 디렉터리** (또는 `-m`으로 실행하면 현재 작업 디렉터리)
2. `PYTHONPATH` 환경 변수에 지정된 경로
3. **표준 라이브러리** 디렉터리
4. **site-packages** (pip로 설치한 외부 패키지)

`sys.path`로 실제 목록을 확인할 수 있습니다.

```python
import sys

for path in sys.path:
    print(path)
```

여기에 없는 위치의 모듈은 `ModuleNotFoundError`가 납니다. 반대로 **내가 만든 파일 이름이 표준 라이브러리와 같으면** 내 파일이 먼저 잡혀서 엉뚱하게 동작합니다.

```text
myproject/
├── random.py       ← ❌ 표준 라이브러리 random을 가림
└── main.py
```

`main.py`에서 `import random`을 하면 표준 라이브러리가 아니라 내 `random.py`가 import됩니다. 그래서 `random.randint`가 없다는 `AttributeError`가 납니다. **`random.py`, `json.py`, `email.py`, `test.py` 같은 이름은 피하세요.**

---

## 2. `if __name__ == "__main__":`

파이썬 파일에는 `__name__`이라는 내장 변수가 있습니다.

- 파일을 **직접 실행**하면 `__name__`은 `"__main__"`
- 다른 파일에서 **import**하면 `__name__`은 **모듈 이름**

```python
# greet.py
def main():
    print("직접 실행되었습니다")

print(f"__name__ = {__name__}")

if __name__ == "__main__":
    main()
```

```bash
python greet.py
```

```text
__name__ = __main__
직접 실행되었습니다
```

```python
# other.py
import greet
```

```text
__name__ = greet
```

`main()`은 실행되지 않습니다. 이 구조의 장점은 **import해도 실행되지 않고, 직접 실행할 때만 동작**한다는 것입니다. 라이브러리로도 쓰고 실행 파일로도 쓰는 모듈에 필수입니다.

```python
# calc.py
def add(a, b):
    return a + b

def _self_test():
    assert add(1, 2) == 3
    print("테스트 통과")

if __name__ == "__main__":
    _self_test()
```

> 💡 `__name__`은 모듈 이름을 담는 변수일 뿐, 특별한 문법이 아닙니다. `if __name__ == "__main__":`은 "이 파일이 메인 프로그램으로 실행되었는가"를 묻는 관용구입니다.

---

## 3. 패키지: 모듈을 담는 디렉터리

**패키지는 모듈을 담은 디렉터리**입니다. 전통적으로 `__init__.py`가 있어야 패키지로 인식되었습니다(3.3+부터는 없어도 되는 네임스페이스 패키지가 있지만, 일반 프로젝트에서는 `__init__.py`를 두는 편이 명확합니다).

```text
shop/
├── __init__.py
├── cart.py
├── payment.py
└── utils/
    ├── __init__.py
    └── format.py
```

```python
# shop/cart.py
def total(items):
    return sum(items)

# shop/payment.py
def pay(amount):
    return f"{amount:,}원 결제 완료"

# shop/utils/format.py
def won(amount):
    return f"{amount:,}원"
```

```python
# main.py
from shop.cart import total
from shop.payment import pay
from shop.utils.format import won

print(total([1000, 2000]))     # 3000
print(pay(3000))               # 3,000원 결제 완료
print(won(3000))               # 3,000원
```

### `__init__.py`의 역할

`__init__.py`는 패키지가 import될 때 실행됩니다. 빈 파일이어도 되고, 패키지의 공개 API를 정리하는 데 쓸 수 있습니다.

```python
# shop/__init__.py
from .cart import total
from .payment import pay

__all__ = ["total", "pay"]
```

이렇게 하면 사용하는 쪽이 짧아집니다.

```python
import shop
print(shop.total([1, 2]))      # 3
```

`__all__`은 `from shop import *` 했을 때 가져갈 이름을 정합니다. 그리고 `__init__.py`에 무거운 import를 넣으면 패키지를 import하는 것만으로 모든 하위 모듈이 로드되어 느려질 수 있으니, 필요한 것만 넣으세요.

### 상대 import

패키지 안에서는 `.`과 `..`으로 상대 경로 import를 쓸 수 있습니다.

```python
# shop/order.py
from .cart import total          # 같은 패키지
from .utils.format import won    # 하위 패키지
```

```python
# shop/utils/format.py
from ..payment import pay        # 한 단계 위 패키지
```

상대 import는 **패키지로 실행될 때만** 동작합니다. `python shop/order.py`처럼 파일을 직접 실행하면 `ImportError: attempted relative import with no known parent package`가 납니다. 이때는 `python -m shop.order`로 실행하세요.

### `python file.py` vs `python -m package.module`

| 실행 방식 | `sys.path[0]` | 상대 import | `__name__` |
|---|---|---|---|
| `python shop/main.py` | `shop/` | 불가 | `__main__` |
| `python -m shop.main` | 현재 디렉터리 | 가능 | `__main__` |

패키지 내부에서 상대 import를 쓴다면 **`-m`으로 실행**하는 것이 정답입니다.

---

## 4. 표준 라이브러리 둘러보기

파이썬에는 "설치 없이 바로 쓰는" 강력한 라이브러리가 함께 옵니다. 자주 쓰는 것만 표로 정리합니다.

| 모듈 | 용도 | 대표 함수 |
|---|---|---|
| `math` | 수학 | `sqrt`, `ceil`, `floor`, `pi` |
| `random` | 난수 | `random`, `randint`, `choice`, `shuffle` |
| `datetime` | 날짜·시간 | `datetime.now`, `timedelta`, `strftime` |
| `pathlib` | 파일 경로 | `Path`, `glob`, `read_text` |
| `os` | 운영체제 | `getenv`, `listdir`, `makedirs` |
| `json` | JSON | `loads`, `dumps`, `load`, `dump` |
| `csv` | CSV | `reader`, `DictReader`, `writer` |
| `collections` | 자료구조 확장 | `Counter`, `defaultdict`, `deque`, `namedtuple` |
| `itertools` | 반복 도구 | `chain`, `combinations`, `groupby` |
| `re` | 정규표현식 | `search`, `findall`, `sub` |
| `statistics` | 통계 | `mean`, `median`, `stdev` |
| `time` | 시간 측정 | `time`, `sleep`, `perf_counter` |

간단한 예를 몇 개 보겠습니다.

```python
from datetime import datetime, timedelta

now = datetime.now()
print(now.strftime("%Y-%m-%d %H:%M:%S"))
print((now + timedelta(days=7)).strftime("%Y-%m-%d"))
```

```python
from pathlib import Path

p = Path(".") / "data" / "sample.txt"
print(p)                  # data/sample.txt
print(p.suffix)           # .txt
print(p.stem)             # sample
```

`pathlib`는 문자열 연결(`+`) 대신 `/` 연산자로 경로를 만듭니다. 윈도우와 리눅스의 구분자 차이를 알아서 처리해 주므로, 요즘은 `os.path`보다 `pathlib`을 권장합니다.

---

## 5. 가상환경(venv): 프로젝트별 방

라이브러리는 **프로젝트마다 다른 버전**이 필요할 수 있습니다. A 프로젝트는 `requests 2.x`, B 프로젝트는 `requests 3.x`를 써야 한다면, 한 컴퓨터의 전역 환경에 둘 다 설치할 수는 없습니다. 그래서 **프로젝트마다 독립된 파이썬 환경**을 만듭니다.

### 생성

```bash
cd myproject
python3 -m venv .venv
```

`python3 -m venv .venv`는 `.venv` 폴더에 파이썬 실행 파일과 `pip`를 포함한 독립 환경을 만듭니다. 폴더 이름은 `.venv`가 관례입니다(편집기들이 자동 인식).

### 활성화

| OS / 셸 | 명령 |
|---|---|
| macOS / Linux (bash, zsh) | `source .venv/bin/activate` |
| Windows (cmd) | `.venv\Scripts\activate.bat` |
| Windows (PowerShell) | `.venv\Scripts\Activate.ps1` |
| Windows (Git Bash) | `source .venv/Scripts/activate` |

활성화되면 프롬프트 앞에 `(.venv)`가 붙습니다.

```text
(.venv) $ python -m pip list
```

PowerShell에서 스크립트 실행이 막혀 있다면 실행 정책을 바꿔야 합니다.

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### 설치와 기록

```bash
python -m pip install requests
python -m pip list
python -m pip freeze > requirements.txt
```

`requirements.txt`에는 현재 환경에 설치된 패키지와 버전이 기록됩니다.

```text
requests==2.32.3
urllib3==2.2.3
certifi==2024.8.30
charset-normalizer==3.3.2
idna==3.10
```

다른 컴퓨터나 서버에서는 이 파일로 같은 환경을 재현합니다.

```bash
python -m pip install -r requirements.txt
```

### `pip` 대신 `python -m pip`을 쓰는 이유

`pip` 명령은 **어느 파이썬에 설치되는지**가 PATH에 따라 달라질 수 있습니다. `python -m pip`는 "지금 이 파이썬의 pip"를 확실히 지정하므로, 엉뚱한 환경에 설치되는 사고를 줄여줍니다.

```bash
which python        # 어떤 파이썬인지 확인
python -m pip install requests
```

### 나가기

```bash
deactivate
```

### `.gitignore`에 꼭 넣으세요

`.venv` 폴더는 수천 개의 파일이고, 컴퓨터마다 다시 만들 수 있습니다. Git에 올리면 안 됩니다.

```text
# .gitignore
.venv/
__pycache__/
*.pyc
.env
```

`requirements.txt`는 반대로 **반드시 커밋**합니다. 그래야 다른 사람이 같은 환경을 만들 수 있습니다.

---

## 6. 프로젝트 구조 예시

```text
myproject/
├── .venv/                 ← Git 제외
├── .gitignore
├── requirements.txt
├── README.md
├── src/
│   └── myapp/
│       ├── __init__.py
│       ├── main.py
│       ├── config.py
│       └── services/
│           ├── __init__.py
│           └── report.py
└── tests/
    └── test_report.py
```

```bash
# 실행
python -m myapp.main
```

`src/` 레이아웃은 "설치된 패키지"와 "개발 중인 소스를 구분"해 주는 방식입니다. 소규모 프로젝트라면 최상위에 패키지 폴더를 두어도 충분합니다.

### 패키지로 설치하기

`pyproject.toml`을 두고 `pip install -e .`로 개발 모드 설치를 하면, 어디서든 `import myapp`이 가능해집니다.

```toml
[project]
name = "myapp"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = ["requests>=2.32"]
```

```bash
python -m pip install -e .
```

`-e`(editable)는 소스를 수정하면 설치된 패키지에도 바로 반영되는 개발용 모드입니다. 패키징은 이 시리즈의 범위를 넘으므로, "이런 것도 있다" 정도로만 알아두세요.

---

## 7. 자주 하는 실수와 오류 해결

| 오류/증상 | 원인 | 해결 |
|---|---|---|
| `ModuleNotFoundError: No module named 'requests'` | 설치 안 됨, 다른 환경 | `python -m pip install requests`, venv 활성화 확인 |
| `ModuleNotFoundError: No module named 'myapp'` | 실행 위치가 잘못됨 | 프로젝트 루트에서 `python -m myapp.main` |
| `ImportError: attempted relative import with no known parent package` | 파일을 직접 실행 | `python -m package.module` |
| `ImportError: cannot import name 'x' from partially initialized module` | 순환 import | 공통 부분을 별도 모듈로 분리, 함수 안에서 import |
| `AttributeError: module 'random' has no attribute 'randint'` | 내 파일이 표준 모듈을 가림 | 파일명 변경 (`random.py` 삭제) |
| `PermissionError`로 pip 설치 실패 | 전역 환경 권한 | venv 사용 |
| `pip`가 다른 파이썬에 설치됨 | PATH의 pip | `python -m pip` 사용 |
| `__pycache__`가 Git에 올라감 | `.gitignore` 누락 | `__pycache__/`, `*.pyc` 추가 |
| `if __name__ == "__main__"`이 실행 안 됨 | import로 실행됨 | 직접 실행 또는 `-m` 사용 |
| `ModuleNotFoundError`인데 설치되어 있음 | IDE가 다른 인터프리터 사용 | VS Code/PyCharm의 인터프리터를 `.venv`로 지정 |

### 순환 import

`a.py`가 `b.py`를 import하고, `b.py`가 다시 `a.py`를 import하면 순환 참조가 됩니다.

```python
# a.py
from b import b_func

def a_func():
    return "a"

# b.py
from a import a_func      # 순환!

def b_func():
    return a_func()
```

해결 방법은 세 가지입니다.

1. **공통 부분을 제3의 모듈로 분리** (가장 좋음)
2. **함수 안에서 import** (지연 import)
3. **모듈 전체를 import하고 속성으로 접근** (`import a; a.a_func()`)

```python
# b.py
def b_func():
    from a import a_func    # 호출 시점에 import
    return a_func()
```

순환 import는 설계가 얽혔다는 신호인 경우가 많습니다. "왜 서로가 서로를 필요로 하지?"를 먼저 생각해 보세요.

---

## 8. 스스로 점검하기

### 연습 1 — 모듈 만들어 쓰기

`calculator.py`에 `add`, `sub`, `mul`, `div`를 정의하고, `main.py`에서 `from calculator import add, div`로 가져와 `add(3, 4)`와 `div(10, 0)`의 결과를 출력하세요. `div`는 0으로 나누면 `"0으로 나눌 수 없습니다"`를 반환해야 합니다.

**정답**

```python
# calculator.py
def add(a, b):
    return a + b

def sub(a, b):
    return a - b

def mul(a, b):
    return a * b

def div(a, b):
    if b == 0:
        return "0으로 나눌 수 없습니다"
    return a / b
```

```python
# main.py
from calculator import add, div

print(add(3, 4))       # 7
print(div(10, 0))      # 0으로 나눌 수 없습니다
print(div(10, 2))      # 5.0
```

### 연습 2 — `__main__` 블록

`greet.py`에 `hello(name)` 함수와, 직접 실행할 때만 `hello("인구")`를 호출하는 블록을 작성하세요. 그리고 `main.py`에서 `import greet`했을 때는 아무것도 출력되지 않는지 확인하세요.

**정답**

```python
# greet.py
def hello(name):
    print(f"안녕하세요, {name}님!")

if __name__ == "__main__":
    hello("인구")
```

```bash
python greet.py     # 안녕하세요, 인구님!
python main.py      # (아무 출력 없음)
```

### 연습 3 — 가상환경 만들기

새 프로젝트 폴더에서 다음을 순서대로 실행해 보세요.

1. `.venv` 생성
2. 활성화
3. `requests` 설치
4. `requirements.txt` 만들기
5. `pip list`로 설치된 패키지 확인

**정답**

```bash
mkdir myproject && cd myproject
python3 -m venv .venv
source .venv/bin/activate          # Windows는 .venv\Scripts\activate
python -m pip install requests
python -m pip freeze > requirements.txt
python -m pip list
cat requirements.txt
deactivate
```

---

## 📝 마치며

7편의 핵심을 정리합니다.

- 모듈은 `.py` 파일 하나이고, `import`는 그 파일을 한 번 실행해 모듈 객체를 만듭니다. 두 번째 import는 캐시를 씁니다.
- `from 모듈 import *`는 이름 충돌과 출처 불명 문제로 권장하지 않습니다.
- `import`는 현재 디렉터리 → `PYTHONPATH` → 표준 라이브러리 → site-packages 순으로 찾습니다. **내 파일 이름이 표준 모듈과 겹치면** 엉뚱한 모듈이 잡힙니다.
- `if __name__ == "__main__":`은 "직접 실행되었을 때만" 동작하는 블록입니다.
- 패키지는 모듈을 담은 디렉터리이고, 상대 import는 패키지 안에서만 동작합니다. `python -m package.module`로 실행하세요.
- `venv`는 프로젝트별 독립 환경입니다. `.venv`는 Git에 올리지 않고, `requirements.txt`는 반드시 커밋합니다.
- `pip` 대신 `python -m pip`을 쓰면 "어느 파이썬에 설치되는지"가 확실해집니다.
- 순환 import는 설계를 점검하라는 신호입니다. 공통 부분을 분리하는 것이 근본 해결입니다.

다음 8편에서는 **파일 입출력과 예외 처리**를 다룹니다. `with open`으로 파일을 안전하게 읽고 쓰는 법, JSON과 CSV 다루기, `try/except/else/finally`의 정확한 동작 순서, 그리고 직접 만든 예외 클래스까지 정리합니다. 실무에서 가장 많이 쓰는 문법 중 하나입니다.

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 6편 함수와 스코프](/python/python-grammar-06-functions-scope/) · **7편 · 모듈과 가상환경** · [시리즈 전체 보기](/categories/#python) · [8편 파일 입출력과 예외 처리 →](/python/python-grammar-08-files-exceptions/)

오늘도 즐거운 코딩 하세요! 😊
