---
layout: single
title: "pytest 사용법과 fixture 예제"
excerpt: "pytest 테스트 작성부터 fixture 스코프, parametrize, tmp_path, monkeypatch 예제와 자주 겪는 오류 해결까지 정리했습니다."
classes: wide
toc: true
date: 2026-12-15 09:20:14 +0900
categories: [Python]
tags: [파이썬, 파이썬 프로젝트, 개발 환경, 트러블슈팅]
---

> **한눈에 보기**
> 1. 파일은 `test_*.py`, 함수는 `test_*` 규칙을 지켜야 수집됩니다. 어기면 `collected 0 items`만 보게 됩니다.
> 2. 검증은 `assert`, 예외는 `with pytest.raises(ValueError, match="메시지")`로 합니다.
> 3. 같은 테스트를 여러 입력으로 돌릴 때는 `@pytest.mark.parametrize`, 준비·정리는 `@pytest.fixture`(+`yield`)입니다.
> 4. 공통 fixture는 `conftest.py`, 임시 파일은 `tmp_path`, 환경 변수·함수 교체는 `monkeypatch`입니다.

안녕하세요! 오늘은 파이썬 테스트 도구 **pytest**를 처음 붙이는 분이 실제로 막히는 지점까지 한 번에 정리해 보겠습니다.

파이썬에는 표준 라이브러리 `unittest`가 있지만, 실무에서 대부분 pytest를 쓰는 데는 이유가 있습니다. `assert` 문을 그대로 쓸 수 있고, 실패하면 **어떤 값이 왜 틀렸는지**를 알아서 풀어서 보여 줍니다. 준비·정리 코드를 `fixture`로 빼낼 수 있고, 같은 테스트를 여러 입력으로 돌리는 `parametrize`도 한 줄입니다.

문제는 그 편리함이 **약속된 이름 규칙** 위에 서 있다는 점입니다. 파일 이름이 조금 다르면 테스트를 하나도 못 찾고, `tests/` 폴더로 옮기면 갑자기 `ModuleNotFoundError`가 나고, `fixture`는 "not found"라고만 말합니다. 이 글은 그 지점들을 실제 실행 결과와 함께 짚어 갑니다.

## 이 글의 실습 환경

- 파이썬 3.12.16, **pytest 9.2.0** (리눅스)
- 설치: `pip install pytest` 하나면 끝입니다.

```bash
python3 -m venv .venv
source .venv/bin/activate        # 윈도우는 .venv\Scripts\activate
pip install pytest
pytest --version
```

```text
pytest 9.2.0
```

> 아래 출력에 나오는 `/workspace/pytest-lab`은 제가 실습한 폴더 경로입니다. 여러분 화면에는 각자 만든 폴더 경로가 찍힙니다. 나머지 숫자와 메시지는 실행 환경이 같으면 거의 그대로 나옵니다.

## 1. 가장 짧은 테스트부터

테스트할 함수를 하나 만들고, 같은 폴더에 테스트 파일을 하나 둡니다.

```python
# calc.py
def add(a, b):
    return a + b


def divide(a, b):
    if b == 0:
        raise ValueError("0으로 나눌 수 없습니다")
    return a / b


def average(values):
    return sum(values) / len(values)
```

```python
# test_calc.py
from calc import add


def test_add():
    assert add(1, 2) == 3
```

이제 `pytest`만 실행하면 됩니다.

```bash
pytest
```

```text
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-9.2.0, pluggy-1.7.0
rootdir: /workspace/pytest-lab
collected 1 item

test_calc.py .                                                           [100%]

============================== 1 passed in 0.01s ===============================
```

읽는 법은 네 줄이면 충분합니다.

| 줄 | 뜻 |
|---|---|
| `rootdir` | pytest가 기준으로 삼은 프로젝트 루트 폴더 |
| `collected 1 item` | 찾아낸 테스트 개수 |
| `test_calc.py .` | 파일별 결과. `.`은 통과, `F`는 실패, `E`는 에러, `s`는 건너뜀, `x`는 예상된 실패 |
| `1 passed` | 요약과 걸린 시간 |

`-v`(verbose)를 붙이면 테스트 이름이 그대로 보입니다.

```bash
pytest -v
```

```text
test_calc.py::test_add PASSED                                            [100%]

============================== 1 passed in 0.00s ===============================
```

### 이름 규칙을 어기면 조용히 0개가 됩니다

pytest는 파일을 스캔해서 "테스트처럼 생긴 것"만 모읍니다. 기본 규칙은 세 가지입니다.

| 대상 | 기본 규칙 | 되는 예 | 안 되는 예 |
|---|---|---|---|
| 파일 | `test_*.py`, `*_test.py` | `test_calc.py`, `calc_test.py` | `mycalc.py`, `tests_calc.py` |
| 함수 | `test`로 시작 | `test_add` | `check_add`, `add_test` |
| 클래스 | `Test`로 시작하고 `__init__` 없음 | `TestCalc` | `Tests`, `TestHelper`(`__init__` 있음) |

`mycalc.py`에 `test_add()`를 넣고, `test_second.py`에 `check_add()`를 넣고, `TestHelper`에 `__init__`을 둔 채로 `naming` 폴더를 실행해 보겠습니다.

```bash
pytest naming
```

```text
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-9.2.0, pluggy-1.7.0
rootdir: /workspace/pytest-lab
collected 0 items

=============================== warnings summary ===============================
naming/test_cls.py:1
  /workspace/pytest-lab/naming/test_cls.py:1: PytestCollectionWarning: cannot collect test class 'TestHelper' because it has a __init__ constructor (from: naming/test_cls.py)
    class TestHelper:

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
============================== 1 warning in 0.01s ==============================
```

파일은 세 개나 있는데 테스트는 0개입니다. 원인은 늘 위의 세 줄 중 하나이고, 클래스 문제는 이렇게 경고로 알려 줍니다. 지금 어떤 테스트가 잡히는지 실행 없이 확인만 하려면 `--collect-only`(`--co`)를 씁니다. 파일을 고칠 때마다 전체를 돌리지 않아도 되니 습관을 들이면 좋습니다(예시는 폴더 구조를 정리한 뒤 7절에 있습니다).

## 2. 검증은 assert 하나면 됩니다

pytest는 `assert` 문을 **다시 써서(assertion rewriting)** 실패 순간의 값을 풀어 보여 줍니다. 그래서 `self.assertEqual(a, b)` 같은 메서드를 외울 필요가 없습니다.

일부러 틀린 값을 넣어 보겠습니다.

```python
# asserts/test_fail.py
from calc import add


def test_add_fail():
    assert add(1, 2) == 4
```

```text
asserts/test_fail.py F                                                   [100%]

=================================== FAILURES ===================================
________________________________ test_add_fail _________________________________

    def test_add_fail():
>       assert add(1, 2) == 4
E       assert 3 == 4
E        +  where 3 = add(1, 2)

asserts/test_fail.py:5: AssertionError
=========================== short test summary info ============================
FAILED asserts/test_fail.py::test_add_fail - assert 3 == 4
============================== 1 failed in 0.02s ===============================
```

`3 == 4`만 보여 주는 게 아니라 `+ where 3 = add(1, 2)`로 **값이 어디서 나왔는지**까지 붙습니다. 리스트나 딕셔너리는 어느 위치가 다른지 짚어 줍니다.

```python
# asserts/test_list.py
def test_list():
    result = [1, 2, 4]
    assert result == [1, 2, 3]
```

```text
    def test_list():
        result = [1, 2, 4]
>       assert result == [1, 2, 3]
E       assert [1, 2, 4] == [1, 2, 3]
E         At index 2 diff: 4 != 3
E         Use -v to get more diff
```

`At index 2 diff: 4 != 3` — 리스트가 길 때는 이 한 줄이 디버깅 시간을 거의 다 줄여 줍니다.

### `return`으로 결과를 돌려주면 검증되지 않습니다

테스트 함수는 **아무것도 돌려주지 않아야** 합니다. 값을 `return`하면 pytest는 통과로 처리하되 경고를 남깁니다.

```python
# asserts/test_return.py
def test_returns_instead_of_assert():
    return 1 + 1 == 2
```

```text
=============================== warnings summary ===============================
asserts/test_return.py::test_returns_instead_of_assert
  /workspace/pytest-lab/.venv/lib/python3.12/site-packages/_pytest/python.py:191: PytestReturnNotNoneWarning: Test functions should return None, but asserts/test_return.py::test_returns_instead_of_assert returned <class 'bool'>.
  Did you mean to use `assert` instead of `return`?

========================= 1 passed, 1 warning in 0.01s =========================
```

`1 passed, 1 warning`으로 끝나기 때문에 초록색만 보고 넘어가면 **검증이 아예 없는 테스트**를 쌓게 됩니다. 경고가 보이면 그 자리에서 고치는 게 좋습니다.

실패 메시지를 직접 붙이고 싶으면 `assert` 뒤에 쉼표로 설명을 넣습니다. pytest가 그 문장과 값 비교를 **둘 다** 보여 줍니다.

```python
# asserts/test_message.py
def test_with_message():
    value = 3
    assert value == 4, f"기대값 4, 실제값 {value}"
```

```text
>       assert value == 4, f"기대값 4, 실제값 {value}"
E       AssertionError: 기대값 4, 실제값 3
E       assert 3 == 4
```

## 3. 예외는 pytest.raises로 검증합니다

"이 입력에서는 `ValueError`가 나야 한다"는 것도 테스트 대상입니다. `try/except`로 직접 잡지 않고 `pytest.raises`를 씁니다.

```python
# raises/test_raise.py
import pytest

from calc import divide


def test_divide_by_zero():
    with pytest.raises(ValueError):
        divide(1, 0)


def test_message():
    with pytest.raises(ValueError, match="0으로 나눌 수 없습니다"):
        divide(1, 0)


def test_exc_info():
    with pytest.raises(ValueError) as exc_info:
        divide(1, 0)
    assert "0으로" in str(exc_info.value)
```

```text
raises/test_raise.py ...                                                 [100%]

============================== 3 passed in 0.01s ===============================
```

세 가지 형태를 기억해 두면 됩니다.

| 쓰임 | 코드 |
|---|---|
| 타입만 확인 | `with pytest.raises(ValueError):` |
| 메시지까지 확인 | `with pytest.raises(ValueError, match="0으로 나눌 수 없습니다"):` |
| 예외 객체를 꺼내 쓰기 | `with pytest.raises(ValueError) as exc_info:` → `exc_info.value` |

### 예외가 안 나면 `DID NOT RAISE`

예외가 나지 않으면 그 자리에서 실패합니다. 메시지가 아주 직관적입니다.

```python
# raises/test_no_exception.py
def test_no_exception():
    with pytest.raises(ValueError):
        divide(4, 2)
```

```text
    def test_no_exception():
>       with pytest.raises(ValueError):
             ^^^^^^^^^^^^^^^^^^^^^^^^^
E       Failed: DID NOT RAISE ValueError

raises/test_no_exception.py:7: Failed
```

### `match`는 정규식입니다

`match`에 넣은 문자열은 그대로 비교하는 게 아니라 **정규식으로 검색**합니다. 그래서 `.`이나 `(` 같은 글자가 들어가면 뜻이 달라집니다. 그리고 틀렸을 때는 기대한 패턴과 실제 메시지를 나란히 보여 줍니다.

```python
# raises/test_match_fail.py
def test_match_fail():
    with pytest.raises(ValueError, match="나누기 실패"):
        divide(1, 0)
```

```text
    def test_match_fail():
>       with pytest.raises(ValueError, match="나누기 실패"):
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E       AssertionError: Regex pattern did not match.
E         Expected regex: '나누기 실패'
E         Actual message: '0으로 나눌 수 없습니다'

raises/test_match_fail.py:7: AssertionError
```

정규식 기호가 들어간 메시지를 그대로 찾고 싶다면 `re.escape("...")`로 감싸면 됩니다.

## 4. parametrize로 같은 테스트를 여러 번

입력만 바꿔 가며 같은 검증을 반복할 때 for 문을 쓰면 **첫 실패에서 멈춰** 나머지 경우를 못 봅니다. `parametrize`는 입력마다 테스트를 따로 만들어 주고, 실패한 조합만 정확히 알려 줍니다.

```python
# param/test_param.py
import pytest

from calc import add


@pytest.mark.parametrize(
    "a, b, expected",
    [(1, 2, 3), (10, -10, 0), (0.1, 0.2, 0.3)],
    ids=["one", "cancel", "float"],
)
def test_add(a, b, expected):
    assert add(a, b) == pytest.approx(expected)
```

```bash
pytest param/test_param.py -v
```

```text
param/test_param.py::test_add[one] PASSED                                [ 33%]
param/test_param.py::test_add[cancel] PASSED                             [ 66%]
param/test_param.py::test_add[float] PASSED                              [100%]

============================== 3 passed in 0.01s ===============================
```

- 첫 인자 `"a, b, expected"`는 쉼표로 구분한 **인자 이름**이고, 함수의 매개변수 이름과 같아야 합니다.
- `ids`를 주지 않으면 값으로 이름을 만듭니다(`test_add[1-2-3]`).
- `0.1 + 0.2`처럼 부동소수점 오차가 있는 값은 `pytest.approx()`로 비교합니다. 이걸 빼먹으면 `0.30000000000000004`와 `0.3`을 그대로 비교해 실패합니다.

### 한글 id는 이스케이프되어 보입니다

`ids`에 한글을 넣으면 pytest 9.2.0에서는 이렇게 나옵니다.

```text
param/test_korean.py::test_add[\uc591\uc218] PASSED                      [ 33%]
param/test_korean.py::test_add[\uc0c1\uc1c4] PASSED                      [ 66%]
param/test_korean.py::test_add[\uc18c\uc218] PASSED                      [100%]
```

터미널이 깨지지 않도록 **노드 id의 비ASCII 문자를 이스케이프**하는 기본 동작 때문입니다. 문제는 `-k`로 골라낼 때도 이스케이프된 형태를 기준으로 매칭된다는 점입니다.

```bash
pytest param/test_korean.py -k "양수"
```

```text
collected 3 items / 3 deselected / 0 selected

============================ 3 deselected in 0.01s =============================
```

한글 키워드로는 하나도 선택되지 않습니다. 이스케이프된 조각을 넣으면 찾힙니다.

```bash
pytest param/test_korean.py -k "uc591"
```

```text
collected 3 items / 2 deselected / 1 selected

param/test_korean.py .                                                   [100%]

======================= 1 passed, 2 deselected in 0.01s ========================
```

읽기 좋게 쓰고 싶으면 ini 설정 한 줄로 끌 수 있습니다.

```toml
[tool.pytest.ini_options]
disable_test_id_escaping_and_forfeit_all_rights_to_community_support = true
```

```text
param/test_korean.py::test_add[양수] PASSED                              [100%]

======================= 1 passed, 2 deselected in 0.01s ========================
```

옵션 이름이 아주 길고 무섭게 생겼지만, pytest가 "이스케이프를 끄면 여러분이 직접 책임지라"고 붙여 둔 이름입니다. 저는 한글 id를 그대로 보는 편이 디버깅에 낫다고 판단해서 켜 두었습니다. **처음이라면 id는 영문으로 두는 편이 무난합니다.** CI 로그를 다른 도구가 읽을 때도 안전합니다.

### parametrize는 겹쳐 쌓을 수 있습니다

데코레이터를 두 개 붙이면 **곱집합**으로 테스트가 만들어집니다. 경우의 수가 폭발하지 않도록 2~3개 수준에서 쓰는 게 좋습니다.

```python
# param/test_stack.py
@pytest.mark.parametrize("x", [1, 2, 3])
@pytest.mark.parametrize("y", ["a", "b"])
def test_stack(x, y):
    assert x > 0 and y in "ab"
```

```text
param/test_stack.py::test_stack[a-1] PASSED                              [ 16%]
param/test_stack.py::test_stack[a-2] PASSED                              [ 33%]
param/test_stack.py::test_stack[a-3] PASSED                              [ 50%]
param/test_stack.py::test_stack[b-1] PASSED                              [ 66%]
param/test_stack.py::test_stack[b-2] PASSED                              [ 83%]
param/test_stack.py::test_stack[b-3] PASSED                              [100%]

============================== 6 passed in 0.01s ===============================
```

### 특정 조합만 표시하기: `pytest.param`

"이 입력은 지금 고장 나 있는 걸 압니다"를 테스트에 적어 둘 수 있습니다. `pytest.param`으로 `xfail` 마크를 붙입니다.

```python
# param/test_marks.py
@pytest.mark.parametrize(
    "value, expected",
    [
        (2, 4),
        (3, 9),
        pytest.param(0, 1, marks=pytest.mark.xfail(reason="0의 제곱은 1이 아니다")),
    ],
)
def test_square(value, expected):
    assert value ** 2 == expected
```

```text
param/test_marks.py ..x                                                  [100%]

========================= 2 passed, 1 xfailed in 0.02s =========================
```

`x`가 하나 찍히고 `1 xfailed`로 집계됩니다. **버그를 숨기는 용도가 아니라, 알려진 실패를 기록해 두는 용도**로만 쓰세요. 나중에 고치면 `xfail`이 `xpass`로 바뀌면서 알려 줍니다.

### 인자 개수가 안 맞으면 수집 단계에서 멈춥니다

```python
# param/test_wrong.py
@pytest.mark.parametrize("a, b", [(1, 2, 3)])
def test_wrong(a, b):
    assert a + b
```

```text
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-9.2.0, pluggy-1.7.0
rootdir: /workspace/pytest-lab
collected 0 items / 1 error

==================================== ERRORS ====================================
_____________________ ERROR collecting param/test_wrong.py _____________________
param/test_wrong.py::test_wrong: in "parametrize" the number of names (2):
  ['a', 'b']
must be equal to the number of values (3):
  (1, 2, 3)
=========================== short test summary info ============================
ERROR param/test_wrong.py - Failed: param/test_wrong.py::test_wrong: in "para...
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 0.08s ===============================
```

`collected 0 items / 1 error`로 끝나고 **다른 테스트도 실행되지 않습니다**(`Interrupted`). 오타 하나로 전체가 멈추니, parametrize를 새로 쓸 때는 `pytest --co`로 먼저 확인하는 습관이 좋습니다.

## 5. fixture로 준비 작업을 분리합니다

여러 테스트가 같은 준비물을 쓴다면 `@pytest.fixture`로 함수 밖으로 빼냅니다. 테스트는 **인자 이름만 적으면** pytest가 그 fixture를 찾아 넣어 줍니다.

```python
# fixtures/test_fixture.py
import pytest


@pytest.fixture
def sample():
    return {"name": "테스트용", "score": 90}


def test_name(sample):
    assert sample["name"] == "테스트용"


def test_score(sample):
    assert sample["score"] >= 0
```

```text
fixtures/test_fixture.py ..                                              [100%]

============================== 2 passed in 0.01s ===============================
```

### 정리(teardown)는 `yield` 뒤에 씁니다

DB 연결, 임시 서버, 파일 핸들처럼 **닫아야 하는 것**은 `return` 대신 `yield`로 넘기고 그 아래에 정리 코드를 씁니다. 테스트가 실패해도 `yield` 아래가 실행됩니다.

```python
# fixtures/test_yield.py
@pytest.fixture
def db():
    print("DB 연결")
    yield {"rows": [1, 2, 3]}
    print("DB 연결 닫기")


def test_rows(db):
    assert len(db["rows"]) == 3
```

```bash
pytest fixtures/test_yield.py -s
```

```text
fixtures/test_yield.py DB 연결
.DB 연결 닫기


============================== 1 passed in 0.01s ===============================
```

`-s`는 pytest가 잡아 두는 출력(capture)을 끄고 `print`를 그대로 보여 주는 옵션입니다. **순서 확인용**으로만 쓰고, 실제 테스트 판정은 `assert`로 하세요. `print`는 통과/실패에 아무 영향이 없습니다.

### 스코프: 몇 번 준비할 것인가

기본 스코프는 `function`이라 테스트마다 fixture가 새로 만들어집니다. 비싼 준비물은 스코프를 넓혀 재사용합니다.

```python
# fixtures/test_scope.py
calls = []


@pytest.fixture(scope="session")
def session_fixture():
    calls.append("session")
    print("[setup] session")
    yield calls
    print("[teardown] session")


@pytest.fixture
def function_fixture():
    print("[setup] function")


def test_a(session_fixture, function_fixture):
    assert "session" in calls


def test_b(session_fixture, function_fixture):
    assert len(calls) == 1
```

```bash
pytest fixtures/test_scope.py -s
```

```text
fixtures/test_scope.py [setup] session
[setup] function
.[setup] function
.[teardown] session


============================== 2 passed in 0.01s ===============================
```

`[setup] session`은 **한 번**, `[setup] function`은 **두 번**, 마지막에 `[teardown] session`이 한 번 실행됐습니다.

| 스코프 | 만들어지는 횟수 |
|---|---|
| `function`(기본) | 테스트 함수마다 |
| `class` | 테스트 클래스마다 |
| `module` | 파일(test_*.py)마다 |
| `package` | 패키지(폴더)마다 |
| `session` | pytest 실행 1회당 한 번 |

주의할 점이 하나 있습니다. 스코프가 넓은 fixture가 좁은 fixture를 부를 수는 없습니다. `session` fixture가 `function` 스코프 fixture를 인자로 받으면 `ScopeMismatch` 에러가 납니다.

```text
ScopeMismatch: You tried to access the function scoped fixture small with a session scoped request object.
```

반대 방향(좁은 쪽이 넓은 쪽을 부르는 것)은 문제없습니다.

### 모든 테스트에 자동 적용: `autouse=True`

매번 인자로 적기 싫은 공통 준비(로그 설정, 경고 필터)는 `autouse=True`로 자동 실행합니다.

```python
# fixtures/test_auto.py
@pytest.fixture(autouse=True)
def announce():
    print("[autouse] 테스트 시작")


def test_one():
    assert True


def test_two():
    assert True
```

```text
fixtures/test_auto.py [autouse] 테스트 시작
.[autouse] 테스트 시작
.

============================== 2 passed in 0.01s ===============================
```

편하지만 **어디서 실행되는지 안 보이는** fixture라서, 남의 코드에 `autouse`를 추가할 때는 이유를 주석으로 남기는 게 좋습니다.

## 6. tests/ 폴더로 옮기면 생기는 import 오류

테스트가 늘면 `tests/` 폴더로 모으게 됩니다. 그 순간 잘 돌던 테스트가 갑자기 이렇게 됩니다.

```bash
pytest tests
```

```text
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-9.2.0, pluggy-1.7.0
rootdir: /workspace/pytest-lab
collected 3 items / 1 error

==================================== ERRORS ====================================
_____________________ ERROR collecting tests/test_calc.py ______________________
ImportError while importing test module '/workspace/pytest-lab/tests/test_calc.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
/usr/local/lib/python3.12/importlib/__init__.py:90: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
tests/test_calc.py:1: in <module>
    from calc import add, average, divide
E   ModuleNotFoundError: No module named 'calc'
=========================== short test summary info ============================
ERROR tests/test_calc.py
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 0.08s ===============================
```

원인은 **sys.path**입니다. `tests/`에 `__init__.py`가 없으면 pytest는 테스트 파일이 있는 폴더(`tests/`)를 `sys.path`에 넣습니다. `calc.py`가 있는 프로젝트 루트는 들어가지 않아서 `from calc import ...`가 실패합니다. 파일은 멀쩡한데 위치만 바뀌었을 뿐인데 말이죠.

해결은 세 가지 중 하나입니다.

**① `python -m pytest`로 실행합니다.** `python -m`으로 실행하면 현재 폴더가 `sys.path`에 들어갑니다. 가장 빠른 확인 방법입니다.

```bash
python -m pytest tests
```

```text
tests/test_api.py .                                                      [ 16%]
tests/test_calc.py ...                                                   [ 66%]
tests/test_user.py ..                                                    [100%]

============================== 6 passed in 0.01s ===============================
```

**② `pyproject.toml`에 `pythonpath`를 적습니다.** `pytest` 명령을 그대로 쓰고 싶을 때 좋습니다.

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["."]
```

**③ 패키지로 설치합니다.** 프로젝트를 `pyproject.toml`로 패키징하고 `pip install -e .`로 설치하면 `src/` 레이아웃이든 어디든 import 경로가 정리됩니다. 실무 프로젝트라면 결국 이 형태로 갑니다.

`testpaths`는 "인자 없이 `pytest`를 쳤을 때 볼 폴더"입니다. 없으면 프로젝트 전체를 훑기 때문에 예제 폴더나 가상환경까지 뒤지다 느려집니다. ②처럼 `pythonpath`와 함께 두는 걸 권합니다.

## 7. conftest.py에 공통 fixture를 모읍니다

`conftest.py`는 **pytest가 자동으로 읽는 설정 파일**입니다. 여기 둔 fixture는 같은 폴더와 그 하위 폴더의 테스트에서 import 없이 바로 쓸 수 있습니다.

```python
# tests/conftest.py
import pytest


@pytest.fixture
def sample_user():
    return {"id": 1, "name": "테스트용", "grade": "gold"}


@pytest.fixture(scope="session")
def api_base_url():
    return "https://api.example.com"
```

```python
# tests/test_user.py
def test_grade(sample_user):
    assert sample_user["grade"] == "gold"


def test_name(sample_user):
    assert len(sample_user["name"]) > 0
```

```python
# tests/test_api.py
def test_base_url(api_base_url):
    assert api_base_url.startswith("https://")
```

```bash
pytest tests/test_user.py -v
```

```text
tests/test_user.py::test_grade PASSED                                    [ 50%]
tests/test_user.py::test_name PASSED                                     [100%]

============================== 2 passed in 0.01s ===============================
```

`test_user.py`에는 `sample_user`를 만드는 코드가 없는데도 잘 돕니다. **파일 하나만 지정해서 실행해도 `conftest.py`는 함께 로드**되기 때문입니다.

이제 `--co`로 어떤 테스트가 잡히는지 봅니다. pytest가 자동으로 읽은 테스트 목록이 그대로 나옵니다.

```bash
pytest tests --co -q
```

```text
tests/test_api.py::test_base_url
tests/test_calc.py::test_add
tests/test_calc.py::test_divide_by_zero
tests/test_calc.py::test_average
tests/test_user.py::test_grade
tests/test_user.py::test_name

6 tests collected in 0.01s
```

`conftest.py`에서 자주 하는 실수는 위치입니다. `tests/`에 둔 fixture는 `tests/` 아래에서만 보입니다. 프로젝트 루트의 테스트도 같은 fixture를 쓰려면 루트에 `conftest.py`를 두거나, fixture를 별도 모듈로 빼서 import 해야 합니다.

## 8. tmp_path로 파일 다루는 코드를 테스트합니다

파일을 쓰는 코드는 진짜 파일이 필요합니다. `tmp_path`는 **테스트마다 새로 만들어지는 임시 폴더**를 `pathlib.Path`로 넘겨 줍니다. 뒤처리는 pytest가 알아서 합니다.

```python
# io/test_files.py
def test_write_report(tmp_path):
    path = tmp_path / "report.txt"
    path.write_text("첫 줄\n둘째 줄\n", encoding="utf-8")
    print(path)
    assert path.read_text(encoding="utf-8").splitlines() == ["첫 줄", "둘째 줄"]
```

```bash
pytest io/test_files.py -s
```

```text
io/test_files.py /tmp/pytest-of-unknown/pytest-0/test_write_report0/report.txt
.

============================== 1 passed in 0.01s ===============================
```

`pytest-0` 아래에 테스트 이름별 폴더(`test_write_report0`)가 생깁니다. 직접 `./out.txt` 같은 경로를 쓰면 **테스트끼리 파일을 덮어쓰고, 저장소에 쓰레기 파일이 남습니다.** `tmp_path`를 쓰면 그런 일이 없습니다.

| fixture | 주는 것 |
|---|---|
| `tmp_path` | 테스트별 임시 폴더(`pathlib.Path`) |
| `tmp_path_factory` | 세션 스코프에서 여러 임시 폴더를 만들 때 |
| `tmpdir` | 예전 방식(`py.path.local`). 새 코드는 `tmp_path` |

## 9. monkeypatch로 환경 변수·함수를 바꿉니다

환경 변수나 외부 API 호출처럼 **테스트 중에만 바꿔야 하는 값**은 `monkeypatch`로 바꿉니다. 테스트가 끝나면 자동으로 원래대로 돌아옵니다.

```python
# mp/test_mp.py
import os

import pytest

import calc


def test_setenv(monkeypatch):
    monkeypatch.setenv("MYAPP_ENV", "test")
    assert os.environ["MYAPP_ENV"] == "test"


def test_env_restored():
    assert "MYAPP_ENV" not in os.environ


def test_patch_function(monkeypatch):
    monkeypatch.setattr(calc, "divide", lambda a, b: 0)
    assert calc.divide(1, 0) == 0


def test_function_restored():
    with pytest.raises(ValueError):
        calc.divide(1, 0)
```

```text
mp/test_mp.py::test_setenv PASSED                                        [ 25%]
mp/test_mp.py::test_env_restored PASSED                                  [ 50%]
mp/test_mp.py::test_patch_function PASSED                                [ 75%]
mp/test_mp.py::test_function_restored PASSED                             [100%]

============================== 4 passed in 0.01s ===============================
```

`test_env_restored`와 `test_function_restored`는 **되돌림을 확인하는 테스트**입니다. 앞 테스트에서 바꾼 값이 다음 테스트로 새지 않는다는 것을 실제로 보여 줍니다.

자주 쓰는 메서드는 네 개입니다.

| 메서드 | 하는 일 |
|---|---|
| `monkeypatch.setenv(이름, 값)` | 환경 변수 설정 |
| `monkeypatch.delenv(이름, raising=False)` | 환경 변수 삭제(없어도 에러 없이) |
| `monkeypatch.setattr(객체, "속성", 값)` | 속성·함수 교체 |
| `monkeypatch.chdir(경로)` | 작업 폴더 변경 |

### setattr는 "쓰는 쪽"을 바꿔야 합니다

이건 제가 실제로 틀렸던 부분입니다.

```python
from calc import divide


def test_patch_function(monkeypatch):
    monkeypatch.setattr("calc.divide", lambda a, b: 0)
    assert divide(1, 0) == 0        # 여전히 ValueError
```

`from calc import divide`는 **import 하는 순간 이름을 복사**해 옵니다. 나중에 `calc.divide`를 바꿔도 이미 복사된 `divide`는 그대로입니다. 그래서 패치가 안 먹고 원래 코드가 실행됩니다.

```text
E           ValueError: 0으로 나눌 수 없습니다
```

`import calc` 후 `calc.divide(...)`로 부르거나, 패치 대상과 호출 대상을 같은 이름으로 맞춰야 합니다. **테스트 대상 코드가 어느 이름으로 그 함수를 부르는지**를 기준으로 패치하세요.

## 10. 자주 쓰는 실행 옵션

| 옵션 | 하는 일 |
|---|---|
| `pytest -v` | 테스트 이름까지 출력 |
| `pytest -q` | 요약만 간단히 |
| `pytest tests/test_calc.py::test_add` | 테스트 하나만 |
| `pytest -k "add"` | 이름에 `add`가 들어간 것만 |
| `pytest -m "not slow"` | 마커로 걸러내기 |
| `pytest -x` | 첫 실패에서 멈춤(`--maxfail=1`) |
| `pytest --lf` | 지난번 실패한 것만 재실행 |
| `pytest --co` | 실행 없이 수집 결과만 |
| `pytest -s` | `print` 출력을 그대로 |
| `pytest --tb=short` | 짧은 트레이스백 |
| `pytest --durations=5` | 느린 테스트 5개 |

`--lf`(last failed)는 반복 작업에서 특히 편합니다. 실패한 것만 다시 돌립니다.

```text
collecting ... collected 1 item
run-last-failure: rerun previous 1 failure

demo_fail/test_demo.py::test_broken FAILED                               [100%]
```

`-x`는 실패 하나에서 멈추므로 로그가 길어지는 걸 막아 줍니다.

```text
demo_fail/test_demo.py .F

=========================== short test summary info ============================
FAILED demo_fail/test_demo.py::test_broken - assert 2 == 3
!!!!!!!!!!!!!!!!!!!!!!!!!! stopping after 1 failures !!!!!!!!!!!!!!!!!!!!!!!!!!!
========================= 1 failed, 1 passed in 0.02s ==========================
```

마커는 `pyproject.toml`에 등록해 두어야 경고가 안 납니다.

```toml
[tool.pytest.ini_options]
markers = [
    "slow: 시간이 오래 걸리는 테스트",
    "network: 외부 네트워크가 필요한 테스트",
]
```

등록하지 않으면 `PytestUnknownMarkWarning: Unknown pytest.mark.slow - is this a typo?`가 따라붙습니다. 마커 이름 오타를 잡아 주는 장치이니 경고를 끄기보다 등록하는 편이 낫습니다.

### 종료 코드로 CI에서 판정하기

자동화에서는 출력 문장이 아니라 **종료 코드**를 봅니다.

| 코드 | 뜻 |
|---|---|
| 0 | 모두 수집·통과 |
| 1 | 실행했지만 실패 있음 |
| 2 | 사용자가 중단 |
| 3 | 내부 오류(플러그인이 import 중 예외) |
| 4 | 명령줄 사용 오류(`conftest.py` import 실패 포함) |
| 5 | 수집된 테스트가 없음 |
| 6 | 경고가 `--max-warnings` 한도를 넘음 |

테스트가 0개일 때도 **실패(1)가 아니라 5**라는 점이 중요합니다.

```text
rootdir: /workspace/pytest-lab
configfile: pyproject.toml
collected 0 items

============================ no tests ran in 0.00s =============================
```

CI 스크립트에서 "테스트가 0개면 성공으로 볼지"는 팀 규칙으로 정해야 합니다. 최소한 `pytest`의 종료 코드가 5라는 사실은 알고 있어야, 테스트를 하나도 못 찾은 빌드가 초록불로 지나가는 일을 막을 수 있습니다.

## 11. 자주 겪는 오류와 해결

| 메시지 | 원인 | 해결 |
|---|---|---|
| `No module named pytest` | pytest가 없는 인터프리터로 실행 | `python -m pytest`, `which pytest`로 경로 확인 |
| `ModuleNotFoundError: No module named 'calc'` | `tests/` 이동 후 sys.path 불일치 | `python -m pytest`, `pythonpath = ["."]`, 패키지 설치 |
| `collected 0 items` | 파일·함수·클래스 이름 규칙 위반 | `test_*.py`, `test_*`, `Test*` |
| `PytestCollectionWarning: ... has a __init__ constructor` | 테스트 클래스에 `__init__` | `__init__` 제거, 준비는 fixture로 |
| `fixture 'db' not found` | fixture 미정의·이름 오타·`conftest.py` 위치 | `pytest --fixtures`로 목록 확인 |
| `DID NOT RAISE ValueError` | 예외가 나지 않음 | 입력·분기 확인 |
| `Regex pattern did not match` | `match` 불일치(정규식) | 실제 메시지 확인, `re.escape` |
| `in "parametrize" the number of names (2) ... values (3)` | 인자 이름과 값 개수 불일치 | 튜플·이름 맞추기 |
| `PytestReturnNotNoneWarning` | `assert` 대신 `return` | `assert`로 바꾸기 |
| `PytestUnknownMarkWarning` | 마커 미등록 | `markers`에 등록 |
| `no tests ran`(exit 5) | 수집 0개 | `--co`로 확인 후 경로·이름 점검 |

`fixture 'db' not found`는 메시지에 **쓸 수 있는 fixture 목록**까지 붙여 줍니다.

```text
____________________ ERROR at setup of test_missing_fixture ____________________
file /workspace/pytest-lab/io/test_missing.py, line 1
  def test_missing_fixture(db):
E       fixture 'db' not found
>       available fixtures: cache, capfd, capfdbinary, caplog, capsys, capsysbinary, capteesys, doctest_namespace, monkeypatch, pytestconfig, record_property, record_testsuite_property, record_xml_attribute, recwarn, subtests, tmp_path, tmp_path_factory, tmpdir, tmpdir_factory
>       use 'pytest --fixtures [testpath]' for help on them.
```

목록에 `db`가 없다면 정의가 안 된 것이고, 있다면 **테스트 함수의 인자 이름이 틀린 것**입니다.

## 마무리

오늘 내용을 다섯 줄로 줄이면 이렇습니다.

1. **찾기**: 파일 `test_*.py`, 함수 `test_*`, 클래스 `Test*`. 안 되면 `--co`로 확인합니다.
2. **검증**: `assert` 하나, 예외는 `pytest.raises`, 근사값은 `pytest.approx`입니다.
3. **반복**: `@pytest.mark.parametrize`로 입력을 늘리고, 알려진 실패는 `pytest.param(..., marks=xfail)`입니다.
4. **준비**: `@pytest.fixture`(+`yield`)로 준비·정리, 공통은 `conftest.py`, 스코프로 재사용합니다.
5. **환경**: `tmp_path`(파일), `monkeypatch`(환경 변수·함수), `--lf`·`-x`·`-k`로 실행을 좁힙니다.

pytest는 **테스트 코드를 짧게 만드는 도구**입니다. `unittest`처럼 클래스와 메서드를 외우지 않아도 되고, 실패하면 값까지 풀어 보여 줍니다. 대신 이름 규칙과 `sys.path`라는 두 가지 약속을 알고 있어야 삽질이 줄어듭니다. 이 글의 오류 표가 그 삽질을 조금이라도 줄여 주면 좋겠습니다.

테스트를 붙일 대상으로는 [FastAPI REST API 만들기 예제](/python/fastapi-rest-api-crud-guide/)가 좋습니다. API 엔드포인트는 입출력이 명확해서 테스트를 붙이기 쉽습니다. 만든 테스트를 자동으로 돌리고 싶다면 [깃허브 액션 CI/CD 자동화 예제](/%EB%B8%94%EB%A1%9C%EA%B7%B8%20%26%20devops/github-actions-ci-cd-guide/)에서 워크플로에 테스트를 넣는 부분을 참고하시고, 가상환경 개념이 헷갈린다면 [모듈, 패키지, 가상환경](/python/python-grammar-07-modules-packages-venv/)을 먼저 보시면 좋습니다.
