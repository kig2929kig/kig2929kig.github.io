---
layout: single
title: "깃허브 액션 CI/CD 자동화 예제"
excerpt: "GitHub Actions로 push할 때 ruff와 pytest를 자동 실행하고, 태그를 달면 패키지 빌드까지 하는 워크플로 2개를 정리했습니다."
classes: wide
toc: true
categories: ["블로그 & DevOps"]
tags: [깃허브 블로그, 개발 환경, 트러블슈팅]
date: 2026-12-09 14:05:00 +0900
---

> **한눈에 보기**
> 1. 저장소에 `.github/workflows/ci.yml` 파일 하나만 추가하면 push·PR마다 린트와 테스트가 자동으로 실행됩니다.
> 2. 뼈대는 `actions/checkout@v7` → `actions/setup-python@v7`(cache: pip) → `pip install -e ".[dev]"` → `ruff check .` → `pytest` 순서입니다.
> 3. 태그를 push하면 sdist·wheel을 빌드해 GitHub Release에 붙이는 `release.yml`까지 붙이면 CI/CD가 완성됩니다.
> 4. 아래 워크플로 2개는 actionlint 1.7.12 문법 검사를 통과했고, 명령은 Python 3.12·pytest 9.2.0·ruff 0.17.6에서 직접 실행해 확인했습니다.

안녕하세요! 오늘은 "내 컴퓨터에서는 되는데?"를 기계가 대신 확인해 주게 만드는 이야기, **GitHub Actions**입니다.

혼자 만드는 작은 프로젝트라면 테스트를 안 돌려도 그럴듯합니다. 그런데 코드가 조금씩 늘고, 파이썬 버전을 하나 올리고, 라이브러리를 하나 바꾸는 순간부터는 이야기가 달라집니다. 어제까지 초록불이던 테스트가 오늘 빨간불이 되는데, 그 사실을 **일주일 뒤에** 알게 되는 것이 가장 아픕니다.

GitHub Actions는 그 확인을 사람이 아니라 저장소가 하게 만듭니다. 코드를 push하면 정해진 컴퓨터가 알아서 파이썬을 설치하고, 린트를 돌리고, 테스트를 돌리고, 결과를 알려 줍니다. 이 글은 그 첫 파일을 만드는 데서 시작해서, 태그를 달면 패키지까지 자동으로 올라가는 단계까지 한 번에 정리합니다.

---

## 🧭 1. GitHub Actions는 무엇을 자동으로 해 주나

용어가 많아서 처음엔 어렵게 느껴지지만, 실제로 외울 것은 다섯 개뿐입니다.

| 용어 | 뜻 | 이 글의 예 |
|---|---|---|
| 워크플로(workflow) | 자동화 한 벌. YAML 파일 하나가 워크플로 하나 | `ci.yml`, `release.yml` |
| 이벤트(event, `on`) | 워크플로를 깨우는 사건 | push, pull_request, 태그 push |
| 잡(job) | 독립된 컴퓨터 한 대에서 도는 작업 묶음 | `test`, `build` |
| 스텝(step) | 잡 안에서 순서대로 실행되는 한 줄 한 줄 | 체크아웃, 설치, 테스트 |
| 러너(runner) | 잡을 실제로 실행하는 컴퓨터 | `ubuntu-latest` |

여기에 **액션(action)** 이 하나 더 있습니다. 액션은 남이 미리 만들어 둔 스텝 묶음이고, `uses:` 뒤에 `이름@버전` 형태로 씁니다. `actions/checkout@v7`은 "저장소 코드를 러너로 가져오는 액션"입니다.

기억할 규칙은 세 가지입니다.

- 워크플로 파일은 반드시 저장소 루트의 **`.github/workflows/`** 폴더에 두고, 확장자는 `.yml` 또는 `.yaml`이어야 합니다.
- 그 파일이 **기본 브랜치(main 또는 master)에 올라가 있어야** 저장소의 Actions 탭에 워크플로 이름이 보입니다. `workflow_dispatch`(수동 실행) 버튼도 같은 조건입니다.
- 공개 저장소는 표준 러너 사용량이 무료이고, 비공개 저장소는 플랜마다 포함 시간이 정해져 있습니다. 남용하지 않을 만큼만 돌리면 되고, 사용량은 저장소의 Settings → Billing에서 확인할 수 있습니다.

> 💡 참고: 이 글은 2026년 12월 기준 최신 메이저 버전인 `actions/checkout@v7`, `actions/setup-python@v7`, `actions/upload-artifact@v7`을 씁니다. 액션은 꾸준히 메이저 버전이 올라가므로, 오래된 블로그 예제의 `@v3`·`@v4`를 그대로 복사하면 "Node.js 20 is deprecated" 같은 경고를 만나게 됩니다.

---

## 🧱 2. CI가 검사할 예제 프로젝트

빈 폴더에 워크플로만 붙이면 검사할 것이 없습니다. 부가세를 계산하는 아주 작은 패키지를 하나 준비하겠습니다. 이름은 `pricetag`입니다.

```text
pricetag/
├── pyproject.toml
├── src/pricetag/
│   ├── __init__.py
│   └── core.py
└── tests/
    └── test_core.py
```

`pyproject.toml`은 빌드 설정과 테스트·린트 도구 설정을 함께 담습니다.

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "pricetag"
version = "0.1.0"
description = "부가세 계산 예제 패키지"
requires-python = ">=3.11"

[project.optional-dependencies]
dev = ["pytest", "pytest-cov", "ruff", "build"]

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-q"

[tool.ruff]
line-length = 100
src = ["src", "tests"]

[tool.ruff.lint]
select = ["E", "F", "I"]
```

`[project.optional-dependencies]`의 `dev`가 중요합니다. 이렇게 적어 두면 `pip install -e ".[dev]"` 한 줄로 패키지 본체와 테스트 도구가 함께 설치됩니다. 로컬에서 쓰는 명령과 CI에서 쓰는 명령을 똑같이 맞추는 것이, 나중에 "CI에서만 실패하는" 상황을 줄이는 가장 싼 방법입니다.

계산 코드는 `decimal`을 씁니다. 원 단위 반올림에서 `float`를 쓰면 1원이 어긋나는 일이 생기기 때문입니다.

```python
"""부가세 계산과 금액 표시를 담당하는 작은 모듈."""

from decimal import ROUND_HALF_UP, Decimal

VAT_RATE = Decimal("0.1")


def with_vat(price: int, rate: float | Decimal = VAT_RATE) -> int:
    """공급가에 부가세를 더한 금액을 원 단위로 반올림해 돌려준다."""
    if price < 0:
        raise ValueError("금액은 0원 이상이어야 합니다")
    decimal_rate = rate if isinstance(rate, Decimal) else Decimal(str(rate))
    total = Decimal(price) * (Decimal(1) + decimal_rate)
    return int(total.quantize(Decimal("1"), rounding=ROUND_HALF_UP))


def format_krw(amount: int) -> str:
    """1234567 -> '1,234,567원' 처럼 세 자리마다 쉼표를 넣는다."""
    return f"{amount:,}원"
```

`from pricetag.core import VAT_RATE, format_krw, with_vat`를 `__init__.py`에서 다시 내보내 두면, 테스트에서 `from pricetag import with_vat`처럼 짧게 쓸 수 있습니다.

테스트는 경계값 위주로 다섯 가지를 확인합니다.

```python
import pytest

from pricetag import format_krw, with_vat


@pytest.mark.parametrize(
    ("price", "expected"),
    [
        (0, 0),
        (1000, 1100),
        (1090, 1199),
        (9995, 10995),
    ],
)
def test_with_vat(price, expected):
    assert with_vat(price) == expected


def test_with_vat_custom_rate():
    assert with_vat(10000, rate=0.05) == 10500


def test_with_vat_rejects_negative():
    with pytest.raises(ValueError):
        with_vat(-1)


def test_format_krw():
    assert format_krw(1234567) == "1,234,567원"
```

`9995`를 넣은 이유는 `9995 × 1.1 = 10994.5`가 되기 때문입니다. 반올림 규칙이 `ROUND_HALF_UP`이 아니면 여기서 10994가 나오고, 테스트가 그 차이를 잡아냅니다. 이렇게 **일부러 경계를 찌르는 테스트**를 하나 넣어 두면 CI가 단순한 형식 확인을 넘어 의미 있는 검사가 됩니다.

로컬에서 돌려 보면 이렇게 나옵니다.

```bash
$ python -m pip install -e ".[dev]"
$ pytest --cov=pricetag --cov-report=term-missing
.......                                                                  [100%]
================================ tests coverage ================================
Name                       Stmts   Miss  Cover   Missing
--------------------------------------------------------
src/pricetag/__init__.py       2      0   100%
src/pricetag/core.py          10      0   100%
--------------------------------------------------------
TOTAL                         12      0   100%
7 passed in 0.42s
```

테스트 함수는 4개인데 `parametrize`가 4개의 경우를 만들기 때문에 `7 passed`가 됩니다. 이 숫자를 기억해 두세요. CI 로그에 같은 숫자가 보이면 "내가 로컬에서 본 것과 같은 검사가 돌았다"는 뜻입니다.

---

## ✅ 3. 짧은 첫 워크플로

`.github/workflows/ci.yml`을 만들고 아래 내용을 넣습니다.

{% raw %}
```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.12"
      - run: python -m pip install -e ".[dev]"
      - run: pytest
```
{% endraw %}

줄마다 무슨 일이 일어나는지 보겠습니다.

- `name: CI` — Actions 탭과 PR 체크 목록에 보이는 이름입니다.
- `on: [push, pull_request]` — push할 때, 그리고 PR이 열리거나 갱신될 때 실행합니다.
- `jobs.test` — `test`는 내가 붙인 잡 이름입니다. 이름은 자유롭게 정할 수 있습니다.
- `runs-on: ubuntu-latest` — GitHub가 제공하는 우분투 러너에서 실행합니다.
- `steps` — 위에서부터 차례로 실행되는 목록입니다. 하나라도 실패하면 그 뒤 스텝은 건너뛰고 잡은 실패로 끝납니다.
- `uses:` — 액션을 부릅니다. `with:`는 그 액션에 넘기는 입력값입니다.
- `run:` — 러너의 셸에서 명령을 직접 실행합니다.

한 가지 규칙만 주의하면 됩니다. **한 스텝에는 `uses`와 `run` 중 하나만** 쓸 수 있습니다. 둘을 같이 쓰면 워크플로가 유효하지 않다고 판정됩니다.

이 파일을 커밋해 push하면, 몇 초 뒤 저장소 Actions 탭에 `CI`가 나타나고 노란 점이 초록 체크로 바뀝니다. 여기까지가 "돌아는 간다" 단계입니다. 이제 실제로 쓸 만하게 다듬겠습니다.

---

## 🧩 4. 실전 ci.yml: 매트릭스·캐시·아티팩트

아래가 이 글의 본편입니다. 파일 하나에 파이썬 3개 버전 검사, 의존성 캐시, 커버리지 리포트 보관까지 담았습니다.

{% raw %}
```yaml
name: CI

on:
  push:
    branches: [main, master]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    name: 테스트 (Python ${{ matrix.python-version }})
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.11", "3.12", "3.13"]
    steps:
      - name: 저장소 받기
        uses: actions/checkout@v7

      - name: 파이썬 준비
        uses: actions/setup-python@v7
        with:
          python-version: ${{ matrix.python-version }}
          cache: pip
          cache-dependency-path: pyproject.toml

      - name: 의존성 설치
        run: |
          python -m pip install --upgrade pip
          pip install -e ".[dev]"

      - name: 린트와 포맷 검사
        run: |
          ruff check .
          ruff format --check .

      - name: 테스트
        run: pytest --cov=pricetag --cov-report=term-missing --cov-report=xml

      - name: 커버리지 리포트 첨부
        if: matrix.python-version == '3.12'
        uses: actions/upload-artifact@v7
        with:
          name: coverage-xml
          path: coverage.xml
          retention-days: 7
```
{% endraw %}

### 4.1 트리거: 무엇이 이 워크플로를 깨우는가

`push`에 `branches: [main, master]`를 적으면 두 이름 중 하나로 올라오는 커밋에서만 돕니다. 기본 브랜치 이름이 `develop`이라면 여기에 `develop`을 넣어야 합니다. `pull_request`는 브랜치를 지정하지 않았으므로 모든 PR에서 실행됩니다.

`workflow_dispatch:`는 Actions 탭에서 **Run workflow** 버튼으로 손수 실행할 수 있게 해 줍니다. "이번엔 왜 안 돌았지?"를 확인할 때, 또는 배포 전에 한 번 더 돌려 보고 싶을 때 요긴합니다.

### 4.2 권한: `permissions: contents: read`

워크플로는 `GITHUB_TOKEN`이라는 임시 토큰을 자동으로 받습니다. 저장소 설정에 따라 이 토큰의 기본 권한이 읽기 전용일 수도, 쓰기까지 가능할 수도 있습니다. 그래서 **필요한 만큼만 명시**하는 편이 안전하고 예측 가능합니다. CI는 코드를 읽기만 하면 되니 `contents: read`입니다. 5장의 릴리스 워크플로는 반대로 `contents: write`가 필요합니다.

### 4.3 concurrency: 연속 push로 실행이 쌓이는 것 막기

{% raw %}
```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```
{% endraw %}

같은 브랜치에 3초 간격으로 커밋 두 개를 올리면, 예전에는 두 실행이 동시에 돌아 러너 시간을 두 배로 썼습니다. 위 설정은 그룹 이름을 브랜치(`github.ref`)로 묶고, 새 실행이 시작되면 이전 실행을 취소합니다. PR을 여러 번 고쳐 올리는 습관이 있다면 이 두 줄이 가장 큰 절약입니다.

### 4.4 매트릭스: 파이썬 3개 버전을 한 번에

```yaml
strategy:
  fail-fast: false
  matrix:
    python-version: ["3.11", "3.12", "3.13"]
```

잡 하나가 3개로 복제되어 병렬로 돕니다. `fail-fast: false`를 빼면 한 버전이 실패하는 순간 나머지가 취소되어, "3.11에서는 되고 3.13에서는 안 된다" 같은 정보를 잃습니다. 반대로 러너 시간을 아끼고 싶다면 `fail-fast: true`(기본값)가 낫습니다. 어느 쪽이든 잡 이름에 `{% raw %}${{ matrix.python-version }}{% endraw %}`을 넣어 두면 PR 체크 목록에서 어느 버전이 깨졌는지 바로 보입니다.

### 4.5 캐시: `cache: pip` 두 줄의 효과

{% raw %}
```yaml
with:
  python-version: ${{ matrix.python-version }}
  cache: pip
  cache-dependency-path: pyproject.toml
```
{% endraw %}

`actions/setup-python`은 `cache: pip`만 적으면 pip 캐시 디렉터리를 알아서 보관하고 복원합니다. 캐시 키에는 의존성 파일의 해시가 들어가고, 파일을 찾는 기본 순서는 `requirements.txt`, `pyproject.toml`입니다. 이 프로젝트는 `requirements.txt`가 없으므로 `pyproject.toml`을 쓴다고 `cache-dependency-path`로 알려 준 것입니다.

주의할 점이 하나 있습니다. 키에 해시가 들어간다는 건 **의존성을 바꾸면 캐시를 새로 만든다**는 뜻입니다. 즉 "pyproject.toml을 고쳤는데 캐시가 miss"는 고장이 아니라 정상 동작입니다. 반대로 파일을 안 건드렸는데도 매번 miss라면 `cache-dependency-path`가 실제 파일 경로와 다른 경우가 많습니다.

### 4.6 아티팩트: 커버리지 리포트를 남기기

```yaml
- name: 커버리지 리포트 첨부
  if: matrix.python-version == '3.12'
  uses: actions/upload-artifact@v7
  with:
    name: coverage-xml
    path: coverage.xml
    retention-days: 7
```

`pytest`에 `--cov-report=xml`을 주었으므로 실행 폴더에 `coverage.xml`이 생깁니다. 이 파일을 아티팩트로 올려 두면 실행 화면 아래에서 내려받을 수 있습니다. `if:`를 붙인 이유는 간단합니다. 세 버전이 각각 올리면 같은 이름의 아티팩트가 충돌하므로, 대표 버전 하나만 올립니다.

`if:` 안에는 `{% raw %}${{ }}{% endraw %}`를 쓰지 않아도 됩니다. 워크플로의 `if:`는 이미 표현식으로 해석되기 때문에, 위처럼 `matrix.python-version == '3.12'`만 적는 편이 읽기 좋습니다.

---

## 🚀 5. CD: 태그를 push하면 릴리스까지

CI가 "검사"라면 CD는 "내보내기"입니다. 여기서는 `v0.1.0` 같은 태그를 push했을 때 패키지를 빌드하고 GitHub Release에 파일을 붙이는 워크플로를 만듭니다. `.github/workflows/release.yml`입니다.

{% raw %}
```yaml
name: Release

on:
  push:
    tags: ["v*"]

permissions:
  contents: write

jobs:
  build:
    name: 패키지 빌드와 릴리스
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-python@v7
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: pyproject.toml

      - name: 빌드 도구 설치
        run: |
          python -m pip install --upgrade pip
          pip install build

      - name: sdist와 wheel 만들기
        run: python -m build

      - name: 빌드 결과 보관
        uses: actions/upload-artifact@v7
        with:
          name: dist
          path: dist/

      - name: GitHub Release에 파일 첨부
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh release create "$GITHUB_REF_NAME" dist/* --generate-notes --title "$GITHUB_REF_NAME"
```
{% endraw %}

핵심은 마지막 스텝입니다.

- `gh release create <태그> <파일들>`은 그 태그에 대한 릴리스를 만들고 파일을 자산으로 붙입니다. 태그는 이미 push되어 있으니 새로 만들지 않고 그대로 씁니다.
- `--generate-notes`는 이전 릴리스 이후의 커밋과 PR을 모아 릴리스 노트를 자동으로 만들어 줍니다. `--title`을 생략하면 태그 이름으로 제목이 자동 생성됩니다.
- `GH_TOKEN`에는 `{% raw %}${{ github.token }}{% endraw %}`을 넣습니다. 이 토큰으로 릴리스를 만들려면 `permissions: contents: write`가 반드시 있어야 합니다. 이 한 줄이 없으면 7장에서 다루는 `Resource not accessible by integration` 오류를 만납니다.

`python -m build`는 `dist/` 폴더에 sdist(`pricetag-0.1.0.tar.gz`)와 wheel(`pricetag-0.1.0-py3-none-any.whl`) 두 개를 만듭니다. 로컬에서 미리 돌려 보면 이렇게 확인됩니다.

```bash
$ python -m build
Successfully built pricetag-0.1.0.tar.gz and pricetag-0.1.0-py3-none-any.whl
$ ls dist/
pricetag-0.1.0-py3-none-any.whl
pricetag-0.1.0.tar.gz
```

이제 태그를 만들어 push하면 됩니다.

```bash
git tag -a v0.1.0 -m "첫 배포"
git push origin v0.1.0
```

태그를 잘못 달았다면 지우고 다시 달면 됩니다. 다만 이미 릴리스가 만들어졌다면 태그만 지워서는 정리가 안 되므로, Releases 화면에서 릴리스부터 지우세요.

```bash
# 아직 push하지 않았을 때
git tag -d v0.1.0

# push까지 했을 때 (원격 태그 삭제)
git push origin --delete v0.1.0
```

> 💡 참고: 이 글의 릴리스 워크플로는 GitHub Release에 파일을 붙이는 데까지만 합니다. PyPI에 올리려면 Trusted Publishing(OIDC) 설정이 따로 필요하고, 그때는 `permissions`에 `id-token: write`를 추가합니다. 처음에는 "빌드가 되고, 파일이 남는다"까지만 자동화해도 충분합니다.

---

## 🔒 6. 검사가 통과해야 머지되게 만들기

워크플로를 붙였는데 실패해도 머지가 된다면 절반만 온 것입니다. 저장소 Settings → Branches(또는 Rules)에서 기본 브랜치 보호 규칙을 만들고 **Require status checks to pass**를 켜면, 체크가 초록이 되기 전에는 PR의 Merge 버튼이 잠깁니다.

이때 목록에 보이는 이름이 4.4에서 정한 잡 이름입니다. `테스트 (Python 3.11)`, `테스트 (Python 3.12)`, `테스트 (Python 3.13)` 세 개가 각각 체크로 나타나므로, 셋 다 선택해야 세 버전 모두 통과해야 머지됩니다. 매트릭스에 버전을 추가하면 체크 이름도 늘어나니, 버전을 바꿀 때 이 설정도 한 번씩 확인하세요.

---

## ⚠️ 7. 자주 겪는 오류와 해결

여기 나오는 메시지는 실제로 재현한 출력입니다. 같은 문구가 보이면 해당 항목부터 보면 됩니다.

### 7.1 워크플로가 Actions 탭에 아예 안 보인다

- 파일 경로가 `.github/workflows/`인지 확인하세요. `.github/workflow/`(단수)나 저장소 루트의 `workflows/`는 인식되지 않습니다.
- 확장자가 `.yml` 또는 `.yaml`인지 확인하세요. `.yaml.txt`처럼 메모장이 붙인 확장자는 소용없습니다.
- 그 파일이 **기본 브랜치**에 있어야 목록에 뜹니다. 기능 브랜치에만 있으면 Actions 탭에 보이지 않습니다. PR을 열면 그때는 실행됩니다.
- 저장소 Actions 기능이 꺼져 있으면 파일이 있어도 돌지 않습니다. Settings → Actions → General에서 허용 상태를 확인하세요.

### 7.2 YAML 들여쓰기: did not find expected '-' indicator

스텝 목록의 들여쓰기가 한 칸 어긋나면 나오는 오류입니다.

```text
bad.yml:6:6: could not parse as YAML: did not find expected '-' indicator [syntax-check]
  |
6 |     steps:
  |      ^~~~~
```

`steps:` 아래 항목은 `-`로 시작해야 하는데, 그 아래 줄이 `-` 없이 시작했거나 들여쓰기가 어긋난 경우입니다. YAML은 탭을 쓰면 안 되고 스페이스만 써야 합니다. 에디터에서 "탭을 스페이스 2칸으로 변환"을 켜 두면 이 실수의 절반이 사라집니다.

### 7.3 unexpected key "step" for "job" section

키 이름을 하나 빠뜨리거나 오타가 나면 이렇게 됩니다.

```text
bad.yml:8:5: unexpected key "step" for "job" section. expected one of
"concurrency", "container", "continue-on-error", "defaults", "env", "environment",
"if", "name", "needs", "outputs", "permissions", "runs-on", "secrets", "services",
"snapshot", "steps", "strategy", "timeout-minutes", "uses", "with" [syntax-check]
```

`step`이 아니라 `steps`입니다. 오류 메시지가 "쓸 수 있는 키 목록"을 그대로 알려 주니, 이 목록만 봐도 대부분의 오타를 잡을 수 있습니다.

이런 문법 오류는 push하기 전에 로컬에서 미리 잡는 편이 빠릅니다. 이 글의 워크플로 2개도 아래 도구로 검사했습니다.

```bash
$ actionlint .github/workflows/ci.yml .github/workflows/release.yml
# 아무 출력이 없고 종료 코드 0이면 문법 문제 없음
```

actionlint는 7.2, 7.3 같은 메시지를 그대로 만들어 주는 도구이고, GitHub Actions용 YAML을 검사하는 사실상의 표준입니다. Homebrew라면 `brew install actionlint`, 그 외에는 릴리스 페이지에서 바이너리를 받아 쓰면 됩니다.

### 7.4 ModuleNotFoundError: No module named 'pricetag'

가장 흔한 실패입니다. 테스트는 분명히 있는데 import 단계에서 죽습니다.

```text
tests/test_core.py:3: in <module>
    from pricetag import format_krw, with_vat
E   ModuleNotFoundError: No module named 'pricetag'
```

원인은 하나입니다. **패키지를 설치하지 않고 `pytest`만 실행**했습니다. `src/` 레이아웃에서는 현재 폴더가 자동으로 import 경로에 들어가지 않습니다. 해결은 설치 스텝을 추가하는 것입니다.

```yaml
- name: 의존성 설치
  run: |
    python -m pip install --upgrade pip
    pip install -e ".[dev]"
```

`pip install -e`(editable)는 코드를 복사하지 않고 현재 폴더를 가리키게 설치하므로, 테스트가 방금 checkout한 코드를 그대로 검사합니다. `pip install .`로 해도 되지만, 그 경우에는 빌드된 사본을 검사하게 되어 "고친 줄이 반영되지 않은 것처럼" 보일 수 있습니다.

### 7.5 린트는 통과했는데 포맷 검사에서 실패

`ruff check .`는 통과하는데 `ruff format --check .`만 빨간불이 되는 경우입니다. 이 둘은 보는 것이 다릅니다. `check`는 오류 가능성(미사용 import, 정렬 등)을, `format`은 줄바꿈과 띄어쓰기 같은 모양을 봅니다.

```text
unformatted: File would be reformatted
 --> src/pricetag/core.py:1:5
  |
  - def  add(a,b):
1 + def add(a, b):
2 |     return a + b
  |

1 file would be reformatted
```

해결은 로컬에서 한 번 돌려 주는 것입니다.

```bash
ruff format .          # 실제로 고침
ruff format --check .  # 고칠 게 없는지 확인
```

CI에서는 `--check`를, 로컬에서는 그냥 `ruff format .`을 쓰는 조합이 편합니다. 커밋 전에 `ruff check . --fix && ruff format .`을 습관으로 만들면 이 실패는 거의 사라집니다.

### 7.6 캐시가 매번 miss라고 나온다

- `cache-dependency-path`에 적은 파일이 실제로 있는지 확인하세요. `requirements.txt`를 적었는데 `pyproject.toml`만 있는 경우가 흔합니다.
- 의존성을 바꿨다면 miss가 정상입니다. 해시가 키에 들어가기 때문입니다.
- PR 실행은 기본 브랜치에서 만들어진 캐시를 복원합니다. 새 저장소라 기본 브랜치에서 한 번도 성공한 적이 없다면, 첫 PR은 캐시 없이 돕니다.
- 캐시는 같은 키에 대해 **먼저 저장한 쪽이 이깁니다.** 키에 `{% raw %}${{ github.sha }}{% endraw %}`처럼 매번 달라지는 값을 넣으면 영원히 miss가 나니 넣지 마세요.

### 7.7 Resource not accessible by integration

권한 부족입니다. 릴리스나 코멘트 작성처럼 쓰기 작업을 하는데 토큰이 읽기 전용일 때 나옵니다.

```text
gh: Resource not accessible by integration (HTTP 403)
```

해결은 워크플로 상단에 필요한 권한을 명시하는 것입니다.

```yaml
permissions:
  contents: write
```

CI처럼 읽기만 하면 되는 워크플로는 `contents: read`로 두세요. 권한을 하나도 안 적으면 저장소 설정의 기본값을 따르는데, 그 기본값은 저장소마다 다를 수 있어 "내 저장소에서는 되고 남의 저장소에서는 안 되는" 혼란이 생깁니다.

### 7.8 실행이 Cancelled로 끝나거나 Queued에서 멈춘다

- **Cancelled** — 4.3의 `cancel-in-progress: true`가 이전 실행을 취소한 것입니다. 같은 브랜치에 연속으로 push했다면 정상 동작입니다.
- **Queued가 오래 지속** — 같은 concurrency 그룹의 실행이 아직 돌고 있거나, 러너가 부족하거나, 비공개 저장소의 포함 사용량을 다 쓴 경우입니다. Settings → Billing에서 사용량을 확인하세요.
- **스케줄 실행이 안 돎** — `on: schedule`의 cron은 UTC 기준입니다. 한국 시간 아침 9시에 돌리고 싶다면 `0 0 * * *`입니다. 또한 저장소에 60일간 커밋이 없으면 스케줄 워크플로가 자동으로 중지됩니다.

---

## 🧪 8. 로컬에서 먼저 검사하는 습관

CI의 값어치는 "내가 잊어도 확인된다"에 있습니다. 그렇다고 CI에서 처음 오류를 만나면 왕복 시간이 아깝습니다. 순서를 이렇게 잡아 보세요.

1. 코드를 고친 뒤 로컬에서 CI와 **같은 명령**을 돌립니다: `ruff check . && ruff format --check . && pytest`.
2. 워크플로 YAML을 고쳤다면 `actionlint`로 문법을 확인합니다.
3. 그래도 CI에서만 실패한다면, 파이썬 버전 차이를 의심합니다. 로컬이 3.12인데 CI 매트릭스에 3.10이 있으면 `match`문이나 `X | Y` 타입 표기에서 걸립니다. 이런 차이를 미리 잡는 것이 매트릭스의 목적입니다.

`nektos/act`라는 도구로 워크플로를 로컬 도커에서 실행할 수도 있습니다. 다만 실제 러너 환경과 100% 같지는 않으므로, "문법과 흐름 확인용"으로 쓰고 최종 판정은 GitHub에서 하는 편이 안전합니다.

파이썬으로 YAML을 읽어 확인하는 방법도 있는데, 한 가지 함정이 있습니다. PyYAML은 YAML 1.1 규칙을 따르기 때문에 `on:` 키를 논리값 `True`로 읽습니다.

```python
import yaml

data = yaml.safe_load(open(".github/workflows/ci.yml"))
print(list(data.keys()))
# ['name', True, 'permissions', 'concurrency', 'jobs']
```

`on`이 `True`로 보이는 것은 문법 오류가 아니라 PyYAML의 해석 차이입니다. GitHub 쪽 해석과 다르니 이 출력만 보고 "키 이름이 틀렸다"고 판단하지 마세요. 이런 확인은 actionlint에 맡기는 편이 정확합니다.

---

## 📋 9. 마무리: 오늘 붙인 것 정리

- `.github/workflows/ci.yml` — push·PR마다 파이썬 3.11·3.12·3.13에서 린트·포맷·테스트를 실행하고, 3.12 결과의 커버리지 리포트를 아티팩트로 남깁니다.
- `.github/workflows/release.yml` — `v*` 태그를 push하면 sdist·wheel을 빌드해 GitHub Release에 붙입니다.
- `permissions`는 워크플로마다 필요한 만큼만: CI는 `contents: read`, 릴리스는 `contents: write`.
- `concurrency`와 `cancel-in-progress`로 연속 push의 중복 실행을 정리했습니다.
- `cache: pip`와 `cache-dependency-path`로 매 실행마다 의존성을 새로 받는 시간을 줄였습니다.

처음부터 이 전부를 붙일 필요는 없습니다. **3장의 최소 워크플로 → 4장의 ci.yml → 5장의 release.yml** 순서로 하나씩 늘려 가면, 어느 단계에서 문제가 생겼는지도 훨씬 쉽게 찾을 수 있습니다.

다음 단계로 확장하기 좋은 주제는 세 가지입니다.

- **도커 이미지 빌드·푸시** — `docker/build-push-action`으로 GHCR에 올리기
- **GitHub Pages 배포** — `actions/upload-pages-artifact`와 `actions/deploy-pages`로 정적 사이트 자동 배포
- **의존성 자동 업데이트** — Dependabot 설정으로 라이브러리 버전을 PR로 받기

관련해서 서버에서 서비스를 계속 살려 두는 방법은 [systemd 서비스 등록 글](/linux/linux-systemd-service/)에, 여러 컨테이너를 한 번에 띄우는 방법은 [Docker Compose 입문 글](/%EB%B8%94%EB%A1%9C%EA%B7%B8%20&%20devops/docker-compose-guide/)에서 이어서 볼 수 있습니다.

오늘 만든 두 파일은 복사해서 저장소에 넣고 `actionlint`만 한 번 돌려 보세요. 그다음 커밋 하나를 push해 초록 체크를 보는 순간, "내 컴퓨터에서는 되는데"라는 말을 쓸 일이 확실히 줄어듭니다. 감사합니다!
