---
layout: single
title: "파이썬 pathlib 파일경로 사용법"
excerpt: "파이썬 pathlib로 파일 경로를 다루며 os.path와 비교하고 경로 결합·탐색·읽기·삭제·자주 겪는 오류를 실측으로 정리했습니다."
classes: wide
toc: true
date: 2026-12-25 09:18:29 +0900
categories: [Python]
tags: [파이썬, 파이썬 문법, 개발 환경, 트러블슈팅]
---

> **한눈에 보기**
> 1. `from pathlib import Path` 후 `Path("data") / "raw" / "a.csv"`처럼 `/` 연산자로 경로를 잇습니다. 결과는 문자열이 아닌 `Path` 객체입니다.
> 2. 파일 이름과 확장자는 `p.name`·`p.stem`·`p.suffix`·`p.suffixes`, 폴더는 `p.parent`·`p.parents`·`p.parts`로 꺼냅니다. `.tar.gz`는 `suffix`가 `.gz` 하나뿐이라 `suffixes`를 봐야 합니다.
> 3. 읽기·쓰기는 `p.read_text(encoding="utf-8")`·`p.write_text(글, encoding="utf-8")`, 폴더 생성은 `p.mkdir(parents=True, exist_ok=True)`, 삭제는 `p.unlink(missing_ok=True)`입니다.
> 4. 탐색은 `iterdir()`·`glob()`·`rglob()`·`walk()`(3.12+)로 하고 결과 순서는 보장되지 않으니 `sorted()`로 정렬합니다. 복사·폴더째 삭제는 `shutil`을 씁니다.

```text
os.path (문자열)                      pathlib.Path (객체)
os.path.join("data", "a.csv")    →   Path("data") / "a.csv"
os.path.splitext("a.tar.gz")[0]  →   Path("a.tar.gz").stem       ('.tar'만 떨어짐)
os.path.splitext("a.csv")[1]     →   Path("a.csv").suffix        ('.csv')
os.path.exists("a.csv")          →   Path("a.csv").exists()
os.path.abspath("a.csv")         →   Path("a.csv").resolve()
```

안녕하세요! 오늘은 파이썬에서 파일과 폴더 경로를 다룰 때 가장 편한 표준 라이브러리인 `pathlib`를 실전 기준으로 정리해 보겠습니다.

`os.path.join(...)`을 줄줄이 이어 붙이고 `os.path.splitext(...)[0]`으로 확장자를 떼던 코드를 `Path` 객체 하나로 바꾸면 읽기도 쉬워지고, 경로를 문자열로 착각해서 생기는 실수도 확 줄어듭니다. 다만 `pathlib`에도 함정이 있습니다. `.tar.gz`에서 `stem`이 `.gz`만 떼고 `.tar`을 남긴다든지, `glob()` 결과 순서가 정해져 있지 않다든지, `exist_ok=True`를 줬는데도 파일이 있으면 오류가 난다든지 하는 부분입니다.

이 글의 모든 코드와 출력은 **파이썬 3.12.16, 리눅스(C.UTF-8)** 환경에서 `/tmp/pathlib_lab` 빈 폴더를 만들어 실제로 실행한 결과를 그대로 옮겼습니다. 예제 파일과 폴더는 모두 가상의 것입니다. 파일을 여닫는 `open()`과 `with` 기초는 [파이썬 문법 #08 파일 입출력](/python/python-grammar-08-files-exceptions/) 편에서 따로 다뤘고, 여기서는 **경로 객체로 다루는 법과 자주 겪는 오류**에 집중합니다.

## 1. os.path와 pathlib, 무엇이 다른가

`pathlib`는 3.4부터 들어온 표준 라이브러리입니다. `os.path`가 **문자열**을 받아 문자열을 돌려주는 함수 모음이라면, `pathlib.Path`는 경로 하나를 **객체**로 감싸 메서드와 속성으로 다룹니다. `os.path`가 없어지거나 더 이상 쓰지 말라는 것은 아니며, 기존 코드와 `shutil` 같은 함수에 그대로 넘길 수도 있습니다.

| 하려는 일 | os.path (문자열) | pathlib.Path (객체) |
|---|---|---|
| 경로 잇기 | `os.path.join("a", "b")` | `Path("a") / "b"` |
| 파일 이름 | `os.path.basename(p)` | `p.name` |
| 폴더 부분 | `os.path.dirname(p)` | `p.parent` |
| 확장자 떼기 | `os.path.splitext(p)[0]` | `p.stem` |
| 확장자 | `os.path.splitext(p)[1]` | `p.suffix` |
| 존재 확인 | `os.path.exists(p)` | `p.exists()` |
| 파일·폴더 구분 | `os.path.isfile(p)` | `p.is_file()` |
| 절대 경로 | `os.path.abspath(p)` | `p.resolve()` |
| 목록 | `os.listdir(d)` | `d.iterdir()` |
| 재귀 탐색 | `os.walk(d)` | `d.rglob("*.py")`·`d.walk()` |
| 읽기·쓰기 | `open(p)` | `p.read_text()`·`p.write_text()` |
| 지우기 | `os.remove(p)` | `p.unlink()` |
| 복사 | `shutil.copy2(src, dst)` | 3.12에는 없음(3.14에서 `Path.copy` 추가) |

같은 결과를 내도 돌려주는 타입이 다르다는 점이 핵심입니다.

```python
import os
from pathlib import Path

old = os.path.join("reports", "2026", "12", "sales.csv")
new = Path("reports") / "2026" / "12" / "sales.csv"

print(repr(old), type(old).__name__)
print(repr(new), type(new).__name__)
print(str(new) == old)
```

```text
'reports/2026/12/sales.csv' str
PosixPath('reports/2026/12/sales.csv') PosixPath
True
```

`os.path.join`은 문자열을, `Path`는 `PosixPath` 객체를 돌려줍니다. `str(new)`로 문자열로 바꾸면 같은 값이 됩니다.

## 2. Path 만들고 잇기

### 2-1. `/` 연산자와 인자 여러 개

```python
from pathlib import Path

print(Path("reports") / "2026" / "12" / "sales.csv")
print(Path("reports", "2026", "12", "sales.csv"))
print(Path("reports//2026/./12") / "sales.csv")
print(Path("foo/../bar"))
print(Path("reports").joinpath("2026", "sales.csv"))
```

```text
reports/2026/12/sales.csv
reports/2026/12/sales.csv
reports/2026/12/sales.csv
foo/../bar
reports/2026/sales.csv
```

`//`와 `.`은 정리되지만 `..`은 그대로 둡니다. 문서에 따르면 심볼릭 링크 때문에 의미가 바뀔 수 있어 일부러 남겨 두는 것이고, `..`까지 정리하는 것은 `resolve()`뿐입니다.

### 2-2. 오른쪽에 절대 경로가 오면 앞부분은 버려진다

```python
from pathlib import Path

print(Path("data") / "/etc/hosts")
print(Path("/etc") / "/usr" / "lib64")
print(Path("/tmp/pathlib_lab/data", "a.txt"))
```

```text
/etc/hosts
/usr/lib64
/tmp/pathlib_lab/data/a.txt
```

`os.path.join("data", "/etc/hosts")`와 같은 규칙입니다. 설정 파일에서 경로 조각 중 하나가 `/`로 시작하면 앞의 기준 경로가 통째로 사라지니 주의해야 합니다.

### 2-3. 문자열 더하기와 숫자 섞기는 TypeError

```python
from pathlib import Path

for label, fn in [
    ("Path + str", lambda: Path("data") + "logs"),
    ("Path / int", lambda: Path("data") / 3),
    ("Path + Path", lambda: Path("data") + Path("logs")),
]:
    try:
        fn()
    except TypeError as e:
        print(label, "->", "TypeError:", e)

print(Path("data") / "logs" / "app.log")
print(Path("data") / str(2026) / "app.log")
```

```text
Path + str -> TypeError: unsupported operand type(s) for +: 'PosixPath' and 'str'
Path / int -> TypeError: unsupported operand type(s) for /: 'PosixPath' and 'int'
Path + Path -> TypeError: unsupported operand type(s) for +: 'PosixPath' and 'PosixPath'
data/logs/app.log
data/2026/app.log
```

경로에 숫자가 섞이면 `str()`이나 f-string으로 문자열로 바꿔 `/`로 잇습니다. 문자열끼리 더할 때 구분자 `/`를 빼먹는 실수는 `Path`에서는 `/` 연산자가 알아서 넣어 줍니다.

### 2-4. Path는 문자열이 아니다

```python
import os
from pathlib import Path

p = Path("data") / "a.txt"
d = {p: "파일"}
print("Path == str:", p == "data/a.txt")
print("dict[문자열]:", "data/a.txt" in d, "/ dict[Path]:", p in d)
print(f"{p} / {p.name}")
print("os.fspath:", os.fspath(p), type(os.fspath(p)).__name__)
print("open(Path):", open(p, encoding="utf-8").read().strip())
print("os.listdir(Path):", sorted(os.listdir(Path("data"))))
```

```text
Path == str: False
dict[문자열]: False / dict[Path]: True
data/a.txt / a.txt
os.fspath: data/a.txt str
open(Path): note
os.listdir(Path): ['a.txt', 'raw']
```

`Path("data/a.txt") == "data/a.txt"`는 `False`입니다. 같은 파일을 가리켜도 딕셔너리 키나 집합에서는 서로 다른 값이라, 문자열과 섞어 쓰는 코드에서는 `str(p)`로 타입을 통일해야 합니다. 반대로 `open()`·`os.listdir()`·`shutil` 함수들은 `Path` 객체를 그대로 받아 주므로 굳이 문자열로 바꿀 필요가 없습니다.

### 2-5. 플랫폼별 클래스와 PurePath

```python
from pathlib import Path, PurePosixPath, PureWindowsPath

print(type(Path("a/b")).__name__)
print(PurePosixPath("C:/Users/me/report.txt"))
print(PureWindowsPath("C:/Users/me/report.txt").parts)
print(PureWindowsPath("C:/Users/me/report.txt").parent)
print(PurePosixPath("data/../backup"))
```

```text
PosixPath
C:/Users/me/report.txt
('C:\\', 'Users', 'me', 'report.txt')
C:\Users\me
data/../backup
```

`Path`는 실행하는 OS에 따라 `PosixPath`(리눅스·macOS) 또는 `WindowsPath`(윈도우)가 됩니다. 리눅스에서 윈도우 경로 문자열을 계산만 해 보고 싶다면 `PureWindowsPath`를 쓰면 되고, 반대로 리눅스에서 `WindowsPath("a")`를 직접 만들면 `NotImplementedError: cannot instantiate 'WindowsPath' on your system`이 납니다. `Pure` 경로는 파일 시스템에 접근하지 않고 문자열 규칙만으로 계산합니다.

## 3. 경로 해부하기: name·stem·suffix·parent·parts

```python
from pathlib import Path

p = Path("reports/2026/12/2026-12-25-sales.tar.gz")
print(f"{'name':<12}: {p.name}")
print(f"{'stem':<12}: {p.stem}")
print(f"{'suffix':<12}: {p.suffix!r}")
print(f"{'suffixes':<12}: {p.suffixes}")
print(f"{'parent':<12}: {p.parent}")
print(f"{'parts':<12}: {p.parts}")
print(f"{'anchor':<12}: {p.anchor!r}")
print(f"{'is_absolute':<12}: {p.is_absolute()}")
print("parents:", [str(x) for x in p.parents])
print("parents[0]:", p.parents[0], "/ parents[-1]:", p.parents[-1], "/ len:", len(p.parents))
```

```text
name        : 2026-12-25-sales.tar.gz
stem        : 2026-12-25-sales.tar
suffix      : '.gz'
suffixes    : ['.tar', '.gz']
parent      : reports/2026/12
parts       : ('reports', '2026', '12', '2026-12-25-sales.tar.gz')
anchor      : ''
is_absolute : False
parents: ['reports/2026/12', 'reports/2026', 'reports', '.']
parents[0]: reports/2026/12 / parents[-1]: . / len: 4
```

- `name`은 마지막 이름, `parent`는 그 앞의 폴더입니다.
- `stem`은 **마지막 확장자 하나만** 뗀 이름이라 `.tar.gz`에서는 `.tar`이 남습니다. `.tar.gz` 전체를 떼려면 `suffixes`를 봐야 합니다.
- `parts`는 경로를 조각낸 튜플이고, `parents`는 최상위(`.` 또는 `/`)까지 올라가는 부모 목록입니다. `p.parents[0]`이 `p.parent`와 같습니다.

### 3-1. 확장자 규칙을 파일 이름별로 실측

```python
from pathlib import Path

for name in ["archive.tar.gz", "notes.txt", "Makefile", ".gitignore", "archive.", "data.csv.bak", "v1.2.3.txt", "..hidden"]:
    q = Path(name)
    print(f"{name:<16} stem={q.stem!r:<16} suffix={q.suffix!r:<10} suffixes={q.suffixes}")
```

```text
archive.tar.gz   stem='archive.tar'    suffix='.gz'      suffixes=['.tar', '.gz']
notes.txt        stem='notes'          suffix='.txt'     suffixes=['.txt']
Makefile         stem='Makefile'       suffix=''         suffixes=[]
.gitignore       stem='.gitignore'     suffix=''         suffixes=[]
archive.         stem='archive.'       suffix=''         suffixes=[]
data.csv.bak     stem='data.csv'       suffix='.bak'     suffixes=['.csv', '.bak']
v1.2.3.txt       stem='v1.2.3'         suffix='.txt'     suffixes=['.2', '.3', '.txt']
..hidden         stem='.'              suffix='.hidden'  suffixes=[]
```

이 결과에서 기억할 점이 몇 가지 있습니다.

- `Makefile`, `archive.`은 확장자가 없어 `suffix`가 빈 문자열이고 `suffixes`가 빈 리스트입니다.
- `.gitignore`처럼 점으로 시작하는 파일은 통째로 이름으로 보고 `stem`이 `.gitignore`, `suffix`가 빈 문자열입니다.
- `v1.2.3.txt`는 `suffixes`가 `['.2', '.3', '.txt']`입니다. 점이 들어간 버전 번호를 확장자처럼 잘게 쪼개므로 "모든 확장자 떼기"에 `suffixes`를 무조건 쓰면 안 됩니다.
- `..hidden`은 `stem`이 `.`, `suffix`가 `.hidden`으로 나옵니다.

### 3-2. `.tar.gz`에서 이름만 깔끔하게 떼려면

```python
from pathlib import Path

p = Path("backup/2026-12-25-db.tar.gz")
print("stem          :", p.stem)
print("with_suffix(''):", p.with_suffix(""))
print("suffixes      :", p.suffixes)

base = p.name[:-len("".join(p.suffixes))] if p.suffixes else p.name
print("base          :", base)
print("바꾼 이름     :", p.with_name(base + ".txt"))

for name in ["Makefile", ".gitignore"]:
    q = Path(name)
    wrong = q.name[:-len("".join(q.suffixes))]   # suffixes가 비면 [:-0]이 된다
    right = q.name[:-len("".join(q.suffixes))] if q.suffixes else q.name
    print(f"{name:<11} guard 없음={wrong!r:<12} guard 있음={right!r}")
```

```text
stem          : 2026-12-25-db.tar
with_suffix(''): backup/2026-12-25-db.tar
suffixes      : ['.tar', '.gz']
base          : 2026-12-25-db
바꾼 이름     : backup/2026-12-25-db.txt
Makefile    guard 없음=''           guard 있음='Makefile'
.gitignore  guard 없음=''           guard 있음='.gitignore'
```

`p.name[:-len("".join(p.suffixes))]`은 `suffixes`가 비었을 때 `[:-0]`이 되어 빈 문자열이 됩니다. `if p.suffixes else p.name` 보호구가 꼭 필요합니다. 확장자를 하나만 바꿀 때는 `with_suffix()`가 간단하고, `.tar.gz`처럼 여러 겹이면 이렇게 이름에서 직접 떼어 내는 편이 안전합니다.

### 3-3. parent·parts의 가장자리 값

```python
import os
from pathlib import Path

for s in ["sales.csv", "reports/2026/", "/", "/data/raw/a.csv"]:
    p = Path(s)
    print(f"{s!r:<20} name={p.name!r:<12} parent={str(p.parent)!r:<12} parts={p.parts}")

print("os.path.basename('reports/2026/'):", repr(os.path.basename("reports/2026/")))
print("os.path.dirname('sales.csv'):", repr(os.path.dirname("sales.csv")))
print("Path('sales.csv').parent:", repr(str(Path("sales.csv").parent)))
print("Path('/').parent == Path('/'):", Path("/").parent == Path("/"), "/ Path('/').parents:", list(Path("/").parents))
print("Path('/a/b').parents:", [str(x) for x in Path("/a/b").parents])
```

```text
'sales.csv'          name='sales.csv'  parent='.'          parts=('sales.csv',)
'reports/2026/'      name='2026'       parent='reports'    parts=('reports', '2026')
'/'                  name=''           parent='/'          parts=('/',)
'/data/raw/a.csv'    name='a.csv'      parent='/data/raw'  parts=('/', 'data', 'raw', 'a.csv')
os.path.basename('reports/2026/'): ''
os.path.dirname('sales.csv'): ''
Path('sales.csv').parent: '.'
Path('/').parent == Path('/'): True / Path('/').parents: []
Path('/a/b').parents: ['/a', '/']
```

같은 폴더를 문자열로 다룰 때와 미묘하게 다릅니다. `os.path.basename("reports/2026/")`은 끝의 `/`를 문자열로 처리해 `''`이지만 `Path("reports/2026/").name`은 `'2026'`입니다. `os.path.dirname("sales.csv")`은 `''`인데 `Path("sales.csv").parent`는 현재 폴더 `.`입니다. `Path("/").parent`는 자기 자신이고, 최상위의 `parents`는 비어 있습니다.

## 4. 절대 경로·상대 경로: resolve·relative_to·with_name

### 4-1. resolve()는 cwd 기준 절대 경로로 풀어 준다

```python
from pathlib import Path

print("cwd:", Path.cwd())
p = Path("data/raw/2026/../2026/a.csv")
print("원래 경로   :", p)
print("resolve()   :", p.resolve())
print("없는 경로도 :", Path("no/such/file.txt").resolve())
print("현재 폴더   :", Path(".").resolve())

try:
    Path("no/such/file.txt").resolve(strict=True)
except FileNotFoundError as e:
    print("strict=True ->", type(e).__name__, e)
```

```text
cwd: /tmp/pathlib_lab
원래 경로   : data/raw/2026/../2026/a.csv
resolve()   : /tmp/pathlib_lab/data/raw/2026/a.csv
없는 경로도 : /tmp/pathlib_lab/no/such/file.txt
현재 폴더   : /tmp/pathlib_lab
strict=True -> FileNotFoundError [Errno 2] No such file or directory: 'no'
```

이 글의 예제는 `/tmp/pathlib_lab`에서 실행했으므로 `Path.cwd()`가 그 폴더로 나옵니다. 실제 코드에서는 여러분의 현재 작업 폴더가 기준이 됩니다. `resolve()`는 기본값 `strict=False`라서 없는 경로도 오류 없이 절대 경로로 만들어 주지만, `strict=True`를 주면 없는 경로에서 `FileNotFoundError`가 납니다. 이때 메시지에는 처음으로 없는 경로 조각(`'no'`)이 찍힙니다.

### 4-2. resolve와 absolute, 그리고 심볼릭 링크

```python
from pathlib import Path

p = Path("data/raw/2026/../2026/a.csv")
print("absolute():", p.absolute())
print("resolve() :", p.resolve())

print("link_data  :", Path("link_data").resolve())
print("link_data/a.txt is_file:", (Path("link_data") / "a.txt").is_file())
print("broken_link exists:", Path("broken_link").exists())
print("broken_link exists(follow_symlinks=False):", Path("broken_link").exists(follow_symlinks=False))
print("broken_link is_symlink:", Path("broken_link").is_symlink(), "/ is_file:", Path("broken_link").is_file())
```

```text
absolute(): /tmp/pathlib_lab/data/raw/2026/../2026/a.csv
resolve() : /tmp/pathlib_lab/data/raw/2026/a.csv
link_data  : /tmp/pathlib_lab/data
link_data/a.txt is_file: True
broken_link exists: False
broken_link exists(follow_symlinks=False): True
broken_link is_symlink: True / is_file: False
```

`absolute()`는 앞에 현재 폴더를 붙이기만 하고 `..`을 정리하지 않습니다. 반면 `resolve()`는 `..`을 없애고 **심볼릭 링크도 따라가 실제 대상 경로**로 바꿉니다. `data` 폴더를 가리키는 `link_data` 심볼릭 링크는 `resolve()`에서 `/tmp/pathlib_lab/data`가 되었습니다. 끊어진 심볼릭 링크 `broken_link`는 `exists()`가 `False`지만 `is_symlink()`는 `True`이고, 3.12에서 추가된 `exists(follow_symlinks=False)`를 쓰면 `True`가 됩니다.

### 4-3. Path("~")는 홈 폴더를 펼쳐 주지 않는다

```python
import os
from pathlib import Path

os.environ["HOME"] = "/tmp/pathlib_lab/home"

print("그대로     :", Path("~/notes.txt"))
print("expanduser :", Path("~/notes.txt").expanduser())
print("홈 경로    :", Path("~").expanduser())
print("is_absolute:", Path("~").is_absolute(), "->", Path("~").expanduser().is_absolute())
print("Path.home():", Path.home())
```

```text
그대로     : ~/notes.txt
expanduser : /tmp/pathlib_lab/home/notes.txt
홈 경로    : /tmp/pathlib_lab/home
is_absolute: False -> True
Path.home(): /tmp/pathlib_lab/home
```

`Path("~/notes.txt")`는 글자 그대로 `~`라는 이름의 폴더를 가리키는 상대 경로입니다. 홈 폴더로 펼치려면 `expanduser()`를 호출하거나 처음부터 `Path.home() / "notes.txt"`처럼 만들면 됩니다. 셸에서 넘어온 문자열을 그대로 `Path()`에 넣었다면 이 부분을 꼭 확인하세요.

### 4-4. relative_to와 is_relative_to

```python
from pathlib import Path

p = Path("data/raw/2026/a.csv").resolve()
base = Path("/tmp/pathlib_lab/data").resolve()
print("relative_to:", p.relative_to(base))
print("is_relative_to(data):", p.is_relative_to(base))
print("is_relative_to(logs):", p.is_relative_to("/tmp/pathlib_lab/logs"))

for other in ["/tmp/pathlib_lab/logs", "data"]:
    try:
        p.relative_to(other)
    except ValueError as e:
        print("ValueError:", e)

print("같은 절대 경로끼리:", p.relative_to(base).parts)
print("walk_up=True:", Path("data/raw").relative_to("data/raw/2026/deep", walk_up=True))
```

```text
relative_to: raw/2026/a.csv
is_relative_to(data): True
is_relative_to(logs): False
ValueError: '/tmp/pathlib_lab/data/raw/2026/a.csv' is not in the subpath of '/tmp/pathlib_lab/logs'
ValueError: '/tmp/pathlib_lab/data/raw/2026/a.csv' is not in the subpath of 'data'
같은 절대 경로끼리: ('raw', '2026', 'a.csv')
walk_up=True: ../..
```

`relative_to()`는 기준 경로 밖이면 `ValueError: '...' is not in the subpath of '...'`를 냅니다. 이때 문자열이 아니라 **둘 다 resolve한 절대 경로**를 넣는 것이 안전합니다. 절대 경로와 상대 경로를 섞으면 같은 폴더처럼 보여도 실패할 수 있습니다. 성공 여부만 알고 싶으면 3.9에서 추가된 `is_relative_to()`가 `True/False`를 돌려줍니다. 다만 `is_relative_to()`는 문자열 기준이라 `src/../build/x.py`처럼 `..`이 들어 있으면 실제 위치와 다른 판정을 합니다.

```python
from pathlib import Path

print(Path("src/../build/x.py").is_relative_to("build"))
print(Path("src/../build/x.py").resolve().is_relative_to(Path("build").resolve()))
print(Path("data/raw/2026/a.csv").is_relative_to(Path("data").resolve().parent / "data"))
```

```text
False
True
False
```

둘째 줄처럼 `resolve()`를 양쪽에 걸어 주면 `..`이 정리된 실제 위치로 비교합니다. 반대로 경로를 밖으로 빼는 `walk_up=True`(3.12 추가)를 주면 `../..`처럼 상대 경로를 만들 수 있습니다.

### 4-5. with_name·with_suffix·with_stem으로 이름만 바꾸기

```python
from pathlib import Path

p = Path("reports/2026-12-25-sales.csv")
print("with_suffix('.md') :", p.with_suffix(".md"))
print("with_suffix('')    :", p.with_suffix(""))
print("with_stem(...)     :", p.with_stem("2026-12-26-sales"))
print("with_name(...)     :", p.with_name("summary.csv"))
print("폴더 경로에 with_name:", Path("reports/2026/01/").with_name("index.csv"))
print("확장자 추가        :", Path("Makefile").with_suffix(".bak"))

try:
    p.with_suffix("md")
except ValueError as e:
    print("ValueError:", e)
```

```text
with_suffix('.md') : reports/2026-12-25-sales.md
with_suffix('')    : reports/2026-12-25-sales
with_stem(...)     : reports/2026-12-26-sales.csv
with_name(...)     : reports/summary.csv
폴더 경로에 with_name: reports/2026/index.csv
확장자 추가        : Makefile.bak
ValueError: Invalid suffix 'md'
```

이 메서드들은 새 `Path` 객체를 돌려줄 뿐 파일 시스템을 바꾸지 않습니다. 실제 이름을 바꾸려면 뒤에서 다루는 `rename()`이나 `replace()`에 넘겨야 합니다. `with_suffix("md")`처럼 점을 빼면 `ValueError: Invalid suffix 'md'`가 납니다. 또 `with_name()`은 **마지막 조각 하나만** 바꾸므로 `reports/2026/01/`에 `with_name("index.csv")`를 쓰면 `reports/2026/index.csv`가 되어 `01` 폴더가 사라집니다. 폴더 안에 파일을 더할 때는 `Path("reports/2026/01") / "index.csv"`처럼 `/` 연산자를 쓰세요.

## 5. 존재 확인과 종류: exists·is_file·is_dir·is_symlink

```python
from pathlib import Path

names = ["data", "data/raw/2026/a.csv", "missing.txt", "link_data", "broken_link"]
print(f"{'경로':<24}{'exists':<8}{'is_file':<9}{'is_dir':<8}{'is_symlink':<10}")
for name in names:
    p = Path(name)
    print(f"{name:<24}{p.exists()!s:<8}{p.is_file()!s:<9}{p.is_dir()!s:<8}{p.is_symlink()!s:<10}")

print("broken_link.exists(follow_symlinks=False):", Path("broken_link").exists(follow_symlinks=False))
print("data/raw/2026/a.csv 크기:", Path("data/raw/2026/a.csv").stat().st_size, "바이트")

try:
    Path("missing.txt").stat()
except FileNotFoundError as e:
    print("FileNotFoundError:", e)
```

```text
경로                      exists  is_file  is_dir  is_symlink
data                    True    False    True    False     
data/raw/2026/a.csv     True    True     False   False     
missing.txt             False   False    False   False     
link_data               True    False    True    True      
broken_link             False   False    False   True      
broken_link.exists(follow_symlinks=False): True
data/raw/2026/a.csv 크기: 22 바이트
FileNotFoundError: [Errno 2] No such file or directory: 'missing.txt'
```

`is_file()`과 `is_dir()`은 심볼릭 링크를 따라가서 판단합니다. 그래서 `link_data`는 폴더로, `broken_link`는 어느 쪽도 아닌 `False`입니다. 링크 자체가 있는지만 보려면 `is_symlink()`를 봅니다. `exists()`는 3.12부터 `follow_symlinks=False` 인자를 받아 링크 자체의 존재를 확인할 수 있고, 예전 코드에서는 `os.path.lexists()`가 같은 역할이었습니다. 파일 크기는 `p.stat().st_size`로 읽으며, 없는 경로에 `stat()`을 부르면 `FileNotFoundError`가 납니다.

## 6. 폴더 만들기와 지우기

### 6-1. mkdir(parents=True, exist_ok=True)

```python
from pathlib import Path

Path("build/a/b").mkdir(parents=True, exist_ok=True)
print("생성:", Path("build/a/b").is_dir())
Path("build/a/b").mkdir(parents=True, exist_ok=True)   # 이미 있어도 통과
print("다시 실행해도 통과")

try:
    Path("nope/x").mkdir()
except FileNotFoundError as e:
    print("부모 없이 mkdir -> FileNotFoundError:", e)

try:
    Path("build/a/b").mkdir()
except FileExistsError as e:
    print("이미 있는 폴더 mkdir -> FileExistsError:", e)

Path("build/afile.txt").write_text("x", encoding="utf-8")
try:
    Path("build/afile.txt").mkdir(parents=True, exist_ok=True)
except FileExistsError as e:
    print("파일 경로에 mkdir -> FileExistsError:", e)
```

```text
생성: True
다시 실행해도 통과
부모 없이 mkdir -> FileNotFoundError: [Errno 2] No such file or directory: 'nope/x'
이미 있는 폴더 mkdir -> FileExistsError: [Errno 17] File exists: 'build/a/b'
파일 경로에 mkdir -> FileExistsError: [Errno 17] File exists: 'build/afile.txt'
```

`mkdir -p`에 해당하는 옵션이 `parents=True, exist_ok=True`입니다. 다만 `exist_ok=True`는 **대상이 이미 폴더일 때만** 통과시키고, 같은 이름의 파일이 있으면 여전히 `FileExistsError: [Errno 17] File exists`가 납니다.

### 6-2. touch와 빈 파일 만들기

```python
from pathlib import Path

t = Path("build/touched.txt")
t.touch()
print("touch 후 exists:", t.exists(), "/ size:", t.stat().st_size)
t.touch(exist_ok=True)
print("다시 touch(exist_ok=True): 통과")
try:
    t.touch(exist_ok=False)
except FileExistsError as e:
    print("exist_ok=False -> FileExistsError:", e)
try:
    Path("no_dir/t.txt").touch()
except FileNotFoundError as e:
    print("부모 없음 -> FileNotFoundError:", e)
```

```text
touch 후 exists: True / size: 0
다시 touch(exist_ok=True): 통과
exist_ok=False -> FileExistsError: [Errno 17] File exists: 'build/touched.txt'
부모 없음 -> FileNotFoundError: [Errno 2] No such file or directory: 'no_dir/t.txt'
```

`touch()`는 빈 파일을 만들거나 이미 있는 파일의 수정 시간을 갱신합니다. 기본값이 `exist_ok=True`라서 이미 있는 파일이어도 조용히 통과하고, `exist_ok=False`를 주면 `FileExistsError`가 납니다. 빈 부모 폴더는 만들어 주지 않으므로 먼저 `parent.mkdir(parents=True, exist_ok=True)`를 불러야 합니다.

### 6-3. unlink(missing_ok=True)와 rmdir()

```python
from pathlib import Path
import shutil

p = Path("build/temp.txt")
p.write_text("x", encoding="utf-8")
p.unlink()
print("삭제 후 exists:", p.exists())
p.unlink(missing_ok=True)          # 없어도 조용히 통과
print("missing_ok=True: 통과")

try:
    p.unlink()
except FileNotFoundError as e:
    print("missing_ok 없이 -> FileNotFoundError:", e)

try:
    Path("build").unlink()
except IsADirectoryError as e:
    print("폴더에 unlink -> IsADirectoryError:", e)

Path("build/empty").mkdir()
Path("build/empty").rmdir()
print("빈 폴더 rmdir 후 exists:", Path("build/empty").exists())

try:
    Path("build/a").rmdir()
except OSError as e:
    print("비어 있지 않은 폴더 rmdir -> OSError:", e)

try:
    Path("build/empty").rmdir()
except FileNotFoundError as e:
    print("없는 폴더 rmdir -> FileNotFoundError:", e)

shutil.rmtree("build/a")
print("shutil.rmtree 후 exists:", Path("build/a").exists())
```

```text
삭제 후 exists: False
missing_ok=True: 통과
missing_ok 없이 -> FileNotFoundError: [Errno 2] No such file or directory: 'build/temp.txt'
폴더에 unlink -> IsADirectoryError: [Errno 21] Is a directory: 'build'
빈 폴더 rmdir 후 exists: False
비어 있지 않은 폴더 rmdir -> OSError: [Errno 39] Directory not empty: 'build/a'
없는 폴더 rmdir -> FileNotFoundError: [Errno 2] No such file or directory: 'build/empty'
shutil.rmtree 후 exists: False
```

파일 하나 지우기는 `unlink(missing_ok=True)`, 빈 폴더는 `rmdir()`입니다. `unlink()`는 폴더에 쓰면 `IsADirectoryError`, `rmdir()`는 내용이 있으면 `OSError: [Errno 39] Directory not empty`가 나고, 3.12의 `rmdir()`에는 `missing_ok` 인자가 없어서 없는 폴더에 부르면 `FileNotFoundError`가 납니다. 폴더째 지우려면 `shutil.rmtree()`를 쓰고, 지워도 되는지 먼저 확인한 뒤 `ignore_errors=True`는 정말 필요할 때만 쓰세요.

## 7. 읽고 쓰기: read_text·write_text·read_bytes

### 7-1. 읽기·쓰기 기본

```python
from pathlib import Path

p = Path("notes/hello.txt")
p.parent.mkdir(parents=True, exist_ok=True)
n = p.write_text("안녕하세요\npathlib\n", encoding="utf-8")
print("write_text 반환:", n)
print("read_text:", repr(p.read_text(encoding="utf-8")))
print("파일 크기:", p.stat().st_size, "바이트")
print("덮어쓰기:", p.write_text("새 내용\n", encoding="utf-8"), repr(p.read_text(encoding="utf-8")))
```

```text
write_text 반환: 14
read_text: '안녕하세요\npathlib\n'
파일 크기: 24 바이트
덮어쓰기: 5 '새 내용\n'
```

`write_text()`는 기존 파일을 **덮어쓰고**, 내용을 쓴 글자 수를 돌려줍니다. `write_text()`는 UTF-8로 쓴 `안녕하세요\npathlib\n`이 14글자이므로 14를 돌려주고, 한글은 글자당 3바이트라 파일 크기는 24바이트가 됩니다. `read_text()`는 파일을 열고 읽고 닫는 일을 한 번에 해 줍니다.

### 7-2. 덧붙이기는 open("a")로

```python
from pathlib import Path

p = Path("notes/hello.txt")
with p.open("a", encoding="utf-8") as f:
    f.write("덧붙인 줄\n")

print(repr(p.read_text(encoding="utf-8")))
```

```text
'새 내용\n덧붙인 줄\n'
```

`Path`에는 `append_text()` 같은 메서드는 없습니다. 이럴 때는 `p.open("a", encoding="utf-8")` (또는 `open(p, "a", encoding="utf-8")`)을 `with`와 함께 씁니다. `write_text()`를 반복해서 부르면 매번 내용이 지워지고 새로 써집니다.

### 7-3. 부모 폴더가 없거나 폴더를 읽으려 할 때

```python
from pathlib import Path

try:
    Path("no/such/out.txt").write_text("x", encoding="utf-8")
except FileNotFoundError as e:
    print("write_text -> FileNotFoundError:", e)

try:
    Path("notes").read_text(encoding="utf-8")
except IsADirectoryError as e:
    print("read_text -> IsADirectoryError:", e)

try:
    Path("notes/missing.txt").read_text(encoding="utf-8")
except FileNotFoundError as e:
    print("read_text -> FileNotFoundError:", e)
```

```text
write_text -> FileNotFoundError: [Errno 2] No such file or directory: 'no/such/out.txt'
read_text -> IsADirectoryError: [Errno 21] Is a directory: 'notes'
read_text -> FileNotFoundError: [Errno 2] No such file or directory: 'notes/missing.txt'
```

`write_text()`는 부모 폴더를 만들어 주지 않습니다. 쓰기 전에 `p.parent.mkdir(parents=True, exist_ok=True)`가 필요합니다. 폴더 경로에 `read_text()`를 호출하면 `IsADirectoryError: [Errno 21] Is a directory`가 납니다.

### 7-4. 인코딩을 빼먹으면 경고가 난다

```python
import warnings
from pathlib import Path

with warnings.catch_warnings(record=True) as caught:
    warnings.simplefilter("always")
    Path("notes/no_encoding.txt").write_text("hello\n")
for w in caught:
    print(type(w.message).__name__ + ":", w.message)

print(Path("notes/no_encoding.txt").read_text(encoding="utf-8"))
```

```text
EncodingWarning: 'encoding' argument not specified
hello
```

위 실행은 `PYTHONWARNDEFAULTENCODING=1`을 켜고 실행했습니다. `encoding`을 지정하지 않으면 파이썬은 시스템의 로캘 인코딩을 쓰고, 이때 `EncodingWarning: 'encoding' argument not specified` 경고가 납니다. 윈도우 한글 환경에서는 기본 인코딩이 `cp949`인 경우가 있어, 같은 코드가 리눅스에서는 읽히고 윈도우에서는 깨지는 일이 생깁니다. **텍스트를 읽고 쓸 때는 항상 `encoding="utf-8"`을 적어 주세요.**

### 7-5. UTF-8이 아닌 파일과 바이너리 파일

```python
from pathlib import Path

cp = Path("notes/cp949.txt")
cp.write_bytes("한글 메모\n".encode("cp949"))
print("cp949 원본 바이트:", cp.read_bytes())

try:
    cp.read_text(encoding="utf-8")
except UnicodeDecodeError as e:
    print("utf-8로 읽기 -> UnicodeDecodeError:", e)

print("cp949로 읽기:", repr(cp.read_text(encoding="cp949")))

img = Path("notes/logo.bin")
img.write_bytes(b"\x89PNG\r\n\x1a\n\x00\x00")
print("read_bytes:", img.read_bytes())
try:
    img.read_text(encoding="utf-8")
except UnicodeDecodeError as e:
    print("이미지 read_text -> UnicodeDecodeError:", e)
```

```text
cp949 원본 바이트: b'\xc7\xd1\xb1\xdb \xb8\xde\xb8\xf0\n'
utf-8로 읽기 -> UnicodeDecodeError: 'utf-8' codec can't decode byte 0xc7 in position 0: invalid continuation byte
cp949로 읽기: '한글 메모\n'
read_bytes: b'\x89PNG\r\n\x1a\n\x00\x00'
이미지 read_text -> UnicodeDecodeError: 'utf-8' codec can't decode byte 0x89 in position 0: invalid start byte
```

`UnicodeDecodeError: 'utf-8' codec can't decode byte 0xc7 in position 0: invalid continuation byte`는 파일이 UTF-8이 아니라는 뜻이고, `invalid start byte`는 이미지처럼 텍스트가 아닌 파일을 읽었다는 뜻입니다. 인코딩을 알면 `encoding="cp949"`처럼 지정하고, 이미지·압축 파일은 `read_bytes()`·`write_bytes()`로 다룹니다.

### 7-6. 줄바꿈 변환과 newline 인자

```python
from pathlib import Path

Path("notes/crlf.txt").write_bytes(b"first\r\nsecond\r\n")
print("read_text:", repr(Path("notes/crlf.txt").read_text(encoding="utf-8")))
print("read_bytes:", repr(Path("notes/crlf.txt").read_bytes()))

try:
    Path("notes/crlf.txt").read_text(encoding="utf-8", newline="")
except TypeError as e:
    print("3.12 read_text(newline=) -> TypeError:", e)

with Path("notes/crlf.txt").open(encoding="utf-8", newline="") as f:
    print("open(newline=''):", repr(f.read()))
```

```text
read_text: 'first\nsecond\n'
read_bytes: b'first\r\nsecond\r\n'
3.12 read_text(newline=) -> TypeError: Path.read_text() got an unexpected keyword argument 'newline'
open(newline=''): 'first\r\nsecond\r\n'
```

3.12의 `read_text()`는 파일 안의 `\r\n`을 `\n`으로 바꿔 돌려주고, 원래 바이트를 그대로 보려면 `read_bytes()`를 씁니다. `newline` 인자는 `write_text()`에는 3.10부터, `read_text()`에는 3.14부터 추가된 것이라 3.12에서 `read_text(newline="")`를 부르면 `TypeError: Path.read_text() got an unexpected keyword argument 'newline'`이 납니다. 그럴 때는 `p.open(encoding="utf-8", newline="")`을 쓰면 됩니다.

## 8. 폴더 훑기: iterdir·glob·rglob·walk

여기부터는 아래 같은 가상 프로젝트 폴더를 만들어 실행했습니다.

```text
project/
├── .config/settings.py
├── .env
├── build/out.o, out.py
├── docs/guide.md, notes.txt
├── root.py
└── src/
    ├── app.py, main.py, README.md
    ├── models/user.py
    └── utils/helpers.py
```

### 8-1. iterdir()는 바로 아래 항목만

```python
from pathlib import Path

root = Path("project")
print("iterdir:", sorted(p.name for p in root.iterdir()))
print("폴더만  :", sorted(p.name for p in root.iterdir() if p.is_dir()))
print("파일만  :", sorted(p.name for p in root.iterdir() if p.is_file()))
try:
    list(Path("project/root.py").iterdir())
except NotADirectoryError as e:
    print("파일에 iterdir -> NotADirectoryError:", e)
```

```text
iterdir: ['.config', '.env', 'build', 'docs', 'root.py', 'src']
폴더만  : ['.config', 'build', 'docs', 'src']
파일만  : ['.env', 'root.py']
파일에 iterdir -> NotADirectoryError: [Errno 20] Not a directory: 'project/root.py'
```

`iterdir()`는 하위 폴더 안으로 들어가지 않습니다. 결과는 문서에 "arbitrary order(임의 순서)"라고 적혀 있으므로, 화면에 보여 주거나 파일을 만들 때 순서가 중요하면 반드시 `sorted()`로 정렬하세요. 숨김 파일과 `.config` 같은 점으로 시작하는 폴더도 함께 나옵니다.

### 8-2. glob과 rglob

```python
from pathlib import Path

root = Path("project")
print("glob('*.py'):", sorted(str(p) for p in root.glob("*.py")))
print("glob('*/*.py'):", sorted(str(p) for p in root.glob("*/*.py")))
print("rglob('*.py'):")
for p in sorted(root.rglob("*.py")):
    print(" ", p)
print("rglob('*.md'):", sorted(str(p) for p in root.rglob("*.md")))
print("glob('src/*/'):", sorted(str(p) for p in root.glob("src/*/")))
```

```text
glob('*.py'): ['project/root.py']
glob('*/*.py'): ['project/.config/settings.py', 'project/build/out.py', 'project/src/app.py', 'project/src/main.py']
rglob('*.py'):
  project/.config/settings.py
  project/build/out.py
  project/root.py
  project/src/app.py
  project/src/main.py
  project/src/models/user.py
  project/src/utils/helpers.py
rglob('*.md'): ['project/docs/guide.md', 'project/src/README.md']
glob('src/*/'): ['project/src/models', 'project/src/utils']
```

`glob()`는 `Path`가 가리키는 폴더 기준의 상대 패턴으로 찾고, `rglob("*.py")`는 `glob("**/*.py")`와 같습니다. `*`는 한 단계, `**`는 이 폴더와 모든 하위 폴더를 뜻해 깊이와 관계없이 내려갑니다. `*/`처럼 `/`로 끝내면 폴더만 찾습니다.

### 8-3. glob의 숨김 파일과 순서

```python
from pathlib import Path

root = Path("project")
print("glob('*'):", sorted(p.name for p in root.glob("*")))
print("glob('**/*.py') == rglob:", sorted(root.glob("**/*.py")) == sorted(root.rglob("*.py")))
print("glob('*') 개수:", len(list(root.glob("*"))), "/ rglob('*') 개수:", len(list(root.rglob("*"))))
print("glob('**') (폴더만):", sorted(str(p) for p in root.glob("**")))

raw = [p.name for p in root.rglob("*.py")]
print("정렬 전 순서 예:", raw)
print("정렬 후        :", sorted(p.name for p in root.rglob("*.py")))
```

```text
glob('*'): ['.config', '.env', 'build', 'docs', 'root.py', 'src']
glob('**/*.py') == rglob: True
glob('*') 개수: 6 / rglob('*') 개수: 18
glob('**') (폴더만): ['project', 'project/.config', 'project/build', 'project/docs', 'project/src', 'project/src/models', 'project/src/utils']
정렬 전 순서 예: ['root.py', 'out.py', 'settings.py', 'app.py', 'main.py', 'user.py', 'helpers.py']
정렬 후        : ['app.py', 'helpers.py', 'main.py', 'out.py', 'root.py', 'settings.py', 'user.py']
```

셸의 `*`는 점으로 시작하는 파일을 건너뛰지만, `pathlib`의 `glob("*")`는 `.env`와 `.config`까지 **숨김 항목도 찾습니다**. `**`만 쓴 `glob("**")`은 폴더만 돌려주고, 파일까지 전부 보려면 `rglob("*")`나 `glob("**/*")`를 씁니다. 또 정렬 전 순서는 파일 시스템에 따라 달라지므로, 위 `raw`처럼 결과가 화면이나 파일에 들어간다면 `sorted()`를 꼭 거치세요.

### 8-4. 잘못된 패턴과 case_sensitive

```python
from pathlib import Path

root = Path("project")
try:
    list(root.glob(""))
except ValueError as e:
    print("빈 패턴 -> ValueError:", e)

print("대소문자 구분(기본):", sorted(str(p) for p in root.glob("SRC/*.PY")))
print("case_sensitive=False:", sorted(str(p) for p in root.glob("SRC/*.PY", case_sensitive=False)))
print("'[ram]*.py' 패턴:", sorted(str(p) for p in root.glob("[ram]*.py")))
```

```text
빈 패턴 -> ValueError: Unacceptable pattern: ''
대소문자 구분(기본): []
case_sensitive=False: ['project/src/app.py', 'project/src/main.py']
'[ram]*.py' 패턴: ['project/root.py']
```

`glob("")`처럼 빈 패턴은 `ValueError: Unacceptable pattern: ''`가 납니다. `case_sensitive` 인자는 3.12에서 추가되었고, 리눅스 기본값은 대소문자 구분, 윈도우는 구분 안 함입니다. 패턴 문법은 `fnmatch`와 같아서 `*`, `?`, `[abc]`를 쓸 수 있습니다.

### 8-5. walk()는 3.12부터

```python
from pathlib import Path

root = Path("project")
for dirpath, dirnames, filenames in root.walk():
    dirnames.sort()
    print(dirpath, "/ 폴더:", dirnames, "/ 파일:", sorted(filenames))
```

```text
project / 폴더: ['.config', 'build', 'docs', 'src'] / 파일: ['.env', 'root.py']
project/.config / 폴더: [] / 파일: ['settings.py']
project/build / 폴더: [] / 파일: ['out.o', 'out.py']
project/docs / 폴더: [] / 파일: ['guide.md', 'notes.txt']
project/src / 폴더: ['models', 'utils'] / 파일: ['README.md', 'app.py', 'main.py']
project/src/models / 폴더: [] / 파일: ['user.py']
project/src/utils / 폴더: [] / 파일: ['helpers.py']
```

`Path.walk()`는 3.12에서 추가된 메서드로, `os.walk()`처럼 `(폴더 경로, 하위 폴더 이름들, 파일 이름들)`을 하나씩 내어 줍니다. 다른 점은 `dirpath`가 `Path` 객체이고, 기본값이 `top_down=True`(밑줄 주의 — `topdown`이 아님)라는 점입니다. `dirnames`와 `filenames`는 `Path`가 아닌 문자열이라 `dirpath / name`으로 합쳐 씁니다.

```python
from pathlib import Path

root = Path("project")
print("build 폴더는 건너뛰기:")
for dirpath, dirnames, filenames in root.walk(top_down=True):
    dirnames.sort()
    if "build" in dirnames:
        dirnames.remove("build")       # 이 목록을 제거하면 그 폴더로 내려가지 않는다
    print(" ", dirpath, sorted(filenames))

print("아래에서 위로 (top_down=False):")
for dirpath, dirnames, filenames in root.walk(top_down=False):
    print(" ", dirpath)
```

```text
build 폴더는 건너뛰기:
  project ['.env', 'root.py']
  project/.config ['settings.py']
  project/docs ['guide.md', 'notes.txt']
  project/src ['README.md', 'app.py', 'main.py']
  project/src/models ['user.py']
  project/src/utils ['helpers.py']
아래에서 위로 (top_down=False):
  project/build
  project/.config
  project/docs
  project/src/models
  project/src/utils
  project/src
  project
```

`top_down=True`일 때 `dirnames` 목록을 직접 고치면 그 아래로 내려가지 않습니다. `build`를 지우면 `project/build`와 그 안의 파일은 결과에서 빠집니다. `top_down=False`는 하위 폴더부터 먼저 처리하므로, 폴더를 비운 뒤 지우는 작업에 맞습니다. 3.11 이하에서는 `os.walk()`를 쓰거나 `rglob("*")`로 대신합니다.

## 9. 이름 바꾸기·복사·지우기: rename·replace·shutil

### 9-1. rename과 replace

```python
from pathlib import Path

Path("move_a.txt").write_text("A", encoding="utf-8")
Path("move_b.txt").write_text("B", encoding="utf-8")
result = Path("move_a.txt").replace("move_b.txt")
print("replace:", result, "/ 내용:", Path("move_b.txt").read_text(encoding="utf-8"), "/ 원본 exists:", Path("move_a.txt").exists())

Path("move_c.txt").write_text("C", encoding="utf-8")
Path("move_d.txt").write_text("D", encoding="utf-8")
result = Path("move_c.txt").rename("move_d.txt")
print("rename :", result, "/ 내용:", Path("move_d.txt").read_text(encoding="utf-8"), "/ 원본 exists:", Path("move_c.txt").exists())

Path("move_e.txt").write_text("E", encoding="utf-8")
print("rename 반환:", Path("move_e.txt").rename("move_f.txt"), type(Path("move_f.txt").rename("move_g.txt")).__name__)
```

```text
replace: move_b.txt / 내용: A / 원본 exists: False
rename : move_d.txt / 내용: C / 원본 exists: False
rename 반환: move_f.txt PosixPath
```

둘 다 파일이나 폴더의 이름을 바꾸고 새 `Path`를 돌려줍니다. 차이는 문서에 따르면 이렇습니다. `rename()`은 유닉스(리눅스·macOS)에서 대상이 있으면 조용히 덮어쓰지만 **윈도우에서는 `FileExistsError`**가 납니다. `replace()`는 플랫폼과 관계없이 대상 파일을 덮어씁니다. 리눅스에서 실행한 위 결과처럼 이 환경에서는 둘 다 덮어썼지만, 윈도우에서도 같은 동작을 원하면 `replace()`를 쓰는 편이 안전합니다.

```python
from pathlib import Path

try:
    Path("move_missing.txt").rename("move_target.txt")
except FileNotFoundError as e:
    print("없는 파일 rename -> FileNotFoundError:", e)

Path("old_dir/sub").mkdir(parents=True, exist_ok=True)
Path("old_dir/sub/inner.txt").write_text("inner", encoding="utf-8")
Path("old_dir").rename("new_dir")
print("폴더 이름 변경:", Path("new_dir/sub/inner.txt").read_text(encoding="utf-8"))
```

```text
없는 파일 rename -> FileNotFoundError: [Errno 2] No such file or directory: 'move_missing.txt' -> 'move_target.txt'
폴더 이름 변경: inner
```

폴더에도 `rename()`·`replace()`를 쓸 수 있고, 안의 파일은 그대로 따라옵니다. 원본이 없으면 `FileNotFoundError: [Errno 2] No such file or directory: 'move_missing.txt' -> 'move_target.txt'`처럼 원본과 대상을 함께 보여 줍니다. `Path`에는 `mv`처럼 다른 드라이브를 넘나드는 이동 기능은 없으므로, 다른 디스크로 옮길 때는 `shutil.move()`를 씁니다.

### 9-2. shutil과 함께 쓰는 경우

```python
from pathlib import Path
import shutil

base = Path("shutil_demo")
shutil.rmtree(base, ignore_errors=True)
(base / "src/sub").mkdir(parents=True)
(base / "src/readme.txt").write_text("hello\n", encoding="utf-8")
(base / "src/sub/data.csv").write_text("1,2\n", encoding="utf-8")
(base / "src/readme.txt").write_bytes(b"hello\n")  # 크기를 고정한다

out = base / "copy.txt"
shutil.copy2(base / "src/readme.txt", out)
print("copy2:", out, out.stat().st_size, "바이트")

tree = base / "src_copy"
shutil.copytree(base / "src", tree)
print("copytree:", sorted(p.relative_to(base).as_posix() for p in tree.rglob("*")))

moved = shutil.move(base / "copy.txt", base / "src/sub/moved.txt")
print("shutil.move:", Path(moved).relative_to(base), "/ 원본 exists:", out.exists())

shutil.rmtree(base / "src_copy")
print("rmtree 후 exists:", (base / "src_copy").exists())
print("Path에 copy가 있나:", hasattr(Path("a"), "copy"))
```

```text
copy2: shutil_demo/copy.txt 6 바이트
copytree: ['src_copy/readme.txt', 'src_copy/sub', 'src_copy/sub/data.csv']
shutil.move: src/sub/moved.txt / 원본 exists: False
rmtree 후 exists: False
Path에 copy가 있나: False
```

3.12의 `Path`에는 파일 복사·폴더째 복사·재귀 삭제 메서드가 없습니다. 복사는 `shutil.copy2()`(메타데이터 보존)나 `shutil.copytree()`, 이동은 `shutil.move()`, 내용이 있는 폴더 삭제는 `shutil.rmtree()`를 씁니다. 이런 함수들도 `Path` 객체를 그대로 받습니다. 파이썬 3.14 문서에는 `Path.copy()`·`copy_into()`·`move()`·`move_into()`가 추가된 것으로 나와 있지만, 3.12 환경에서는 위처럼 `shutil`을 써야 합니다.

## 10. 자주 겪는 오류와 함정 실측 정리

| 오류·증상 | 원인 | 해결 |
|---|---|---|
| `TypeError: unsupported operand type(s) for +: 'PosixPath' and 'str'` | `Path + "문자열"` | `Path("a") / "b"` 또는 `str(p) + "/b"` |
| `TypeError: unsupported operand type(s) for /: 'PosixPath' and 'int'` | 경로에 숫자를 그대로 이음 | `p / str(2026)` 또는 f-string |
| `FileNotFoundError: [Errno 2] No such file or directory: 'a/b/c'` | 부모 폴더 없이 `mkdir()`·`write_text()`·`touch()` | `mkdir(parents=True, exist_ok=True)`를 먼저 |
| `FileExistsError: [Errno 17] File exists: '...'` | `mkdir()`에 `exist_ok=True` 없음, 또는 대상이 파일 | 폴더는 `exist_ok=True`, 파일 이름 충돌은 다른 이름 |
| `IsADirectoryError: [Errno 21] Is a directory: 'notes'` | 폴더에 `read_text()`·`unlink()` 호출 | `iterdir()`·`rmdir()` 또는 `shutil.rmtree()` |
| `OSError: [Errno 39] Directory not empty: 'build/a'` | 내용이 있는 폴더에 `rmdir()` | 안을 먼저 비우거나 `shutil.rmtree()` |
| `ValueError: '...' is not in the subpath of '...'` | `relative_to()` 기준 밖 경로, 또는 절대·상대 혼용 | 양쪽을 `resolve()` 후 `relative_to()`, 판정은 `is_relative_to()` |
| `ValueError: Invalid suffix 'md'` | `with_suffix()`에 점 없는 문자열 | `with_suffix(".md")` |
| `ValueError: Unacceptable pattern: ''` | 빈 문자열로 `glob("")` | 패턴 확인, 전체 목록은 `iterdir()` |
| `UnicodeDecodeError: ... invalid continuation byte` | UTF-8이 아닌 파일을 `read_text(encoding="utf-8")`로 읽음 | 실제 인코딩(`cp949` 등) 지정 |
| `UnicodeDecodeError: ... invalid start byte` | 이미지·압축 파일에 `read_text()` | `read_bytes()`·`write_bytes()` |
| `TypeError: Path.read_text() got an unexpected keyword argument 'newline'` | 3.12에는 `read_text(newline=)` 없음(3.14 추가) | `p.open(encoding="utf-8", newline="")` |
| `NotImplementedError: cannot instantiate 'WindowsPath' on your system` | 리눅스에서 `WindowsPath()` 생성 | 계산만 할 땐 `PureWindowsPath()` |
| `TypeError: Path.walk() got an unexpected keyword argument 'topdown'` | `os.walk` 인자 이름 | `Path.walk(top_down=True)` |
| `Path("data/a.txt") == "data/a.txt"`가 `False` | `Path`는 문자열이 아님 | 비교·딕셔너리 키는 `str(p)`로 통일 |
| `.tar.gz`에서 `stem`이 `.tar`까지 남음 | `stem`은 마지막 확장자 하나만 제거 | `suffixes`를 이어 붙여 이름에서 직접 제거 |
| `.gitignore`의 `suffix`가 `''` | 점으로 시작하는 이름은 확장자로 보지 않음 | 숨김 파일 규칙 별도 처리 |
| `suffixes`가 빈 이름에 `name[:-0]` | `[:-0]`은 빈 문자열 | `if p.suffixes else p.name` |
| `glob()`·`iterdir()` 결과 순서가 매번 다름 | 순서 비보장 | `sorted()`로 정렬 |
| `glob("*")`에 `.env`가 포함됨 | pathlib glob은 숨김 항목도 찾음 | 필요 없으면 `p.name.startswith(".")` 제외 |
| `Path("~")`가 홈 폴더로 안 바뀜 | `~` 확장은 자동이 아님 | `expanduser()` 또는 `Path.home()` |
| `is_relative_to("build")`가 `..` 경로에서 `False` | 문자열 기준 판정 | 양쪽에 `resolve()` |
| `resolve()` 결과가 `absolute()`와 다름 | `resolve()`는 `..` 정리와 심볼릭 링크 해석까지 함 | 용도에 맞게 선택 |

표의 메시지는 모두 이 글 앞의 실측 블록에서 그대로 확인한 것입니다. 메시지의 경로·바이트 값은 파일 이름과 인코딩에 따라 달라질 수 있지만, 예외 이름과 원인은 같습니다.

## 11. 실전 예제 1: 폴더별 파일 수와 용량 보고서

앞에서 만든 `project` 폴더를 대상으로, 하위 폴더마다 파일 개수와 바이트 합계를 계산해 `reports/disk_report.txt`에 저장하는 스크립트입니다. `rglob("*")`으로 폴더를 모으고, `iterdir()`로 바로 아래 파일만 세고, `write_text()`로 보고서를 씁니다.

```python
#!/usr/bin/env python3
"""disk_report.py — project 폴더의 하위 폴더별 파일 수와 용량을 보고서로 저장한다."""
from pathlib import Path


def folder_rows(root: Path) -> list[tuple[str, int, int]]:
    folders = [root] + sorted(p for p in root.rglob("*") if p.is_dir())
    rows = []
    for folder in folders:
        files = [p for p in folder.iterdir() if p.is_file()]
        rows.append((folder.as_posix(), len(files), sum(p.stat().st_size for p in files)))
    return rows


def main() -> None:
    root = Path("project")
    report = Path("reports") / "disk_report.txt"
    report.parent.mkdir(parents=True, exist_ok=True)
    lines = ["folder\tfiles\tbytes"]
    for folder, count, size in folder_rows(root):
        lines.append(f"{folder}\t{count}\t{size}")
    report.write_text("\n".join(lines) + "\n", encoding="utf-8")
    print(f"보고서 저장: {report.resolve()}")
    print(report.read_text(encoding="utf-8"), end="")


if __name__ == "__main__":
    main()
```

```bash
python3 disk_report.py
```

```text
보고서 저장: /tmp/pathlib_lab/reports/disk_report.txt
folder	files	bytes
project	2	24
project/.config	1	13
project/build	2	19
project/docs	2	13
project/src	3	33
project/src/models	1	21
project/src/utils	1	11
```

`folder_rows`에서 `rglob("*")`은 폴더뿐 아니라 파일도 돌려주므로 `if p.is_dir()`로 걸렀습니다. 보고서 폴더가 없을 수 있어 `report.parent.mkdir(parents=True, exist_ok=True)`를 먼저 부르고, `report.write_text(..., encoding="utf-8")`로 씁니다. 결과를 다시 확인할 때도 `report.read_text(encoding="utf-8")`를 그대로 쓰면 됩니다.

## 12. 실전 예제 2: 확장자별 폴더로 파일 분류하기

`inbox` 폴더의 파일을 확장자 이름을 딴 폴더(`csv/`, `jpg/` 등)로 옮기는 스크립트입니다. `--dry-run`을 주면 실제로 옮기지 않고 미리보기만 합니다. `Path.suffix`를 소문자로 바꿔 `photo.JPG`와 `photo.jpg`가 같은 `jpg/` 폴더로 가게 하고, 대상 이름이 이미 있으면 `-2`를 붙입니다.

```python
#!/usr/bin/env python3
"""sort_by_suffix.py — 폴더의 파일을 확장자별 하위 폴더로 옮긴다. --dry-run 이면 미리보기만."""
import argparse
from pathlib import Path


def plan_moves(folder: Path) -> list[tuple[Path, Path]]:
    pairs = []
    planned: set[Path] = set()
    for src in sorted(p for p in folder.iterdir() if p.is_file()):
        suffix = src.suffix.lower()
        ext = suffix.lstrip(".") or "no_ext"
        dest_dir = folder / ext
        dest = dest_dir / f"{src.stem}{suffix}"
        n = 2
        while dest.exists() or dest in planned:
            dest = dest_dir / f"{src.stem}-{n}{suffix}"
            n += 1
        planned.add(dest)
        pairs.append((src, dest))
    return pairs


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("folder", type=Path)
    parser.add_argument("--dry-run", action="store_true")
    args = parser.parse_args()

    for src, dest in plan_moves(args.folder):
        if args.dry_run:
            print(f"[미리보기] {src} -> {dest}")
            continue
        dest.parent.mkdir(parents=True, exist_ok=True)
        src.replace(dest)
        print(f"이동: {src} -> {dest}")


if __name__ == "__main__":
    main()
```

테스트용 `inbox` 폴더를 먼저 만듭니다.

```bash
mkdir -p inbox
printf 'id\n1\n' > inbox/data.csv
printf 'memo\n' > inbox/memo.txt
printf '# notes\n' > inbox/notes.md
printf 'readme\n' > inbox/README
printf 'mode\n' > inbox/.env
printf 'jpg1\n' > inbox/photo.JPG
printf 'jpg2\n' > inbox/photo.jpg
```

미리보기부터 실행합니다.

```bash
python3 sort_by_suffix.py inbox --dry-run
```

```text
[미리보기] inbox/.env -> inbox/no_ext/.env
[미리보기] inbox/README -> inbox/no_ext/README
[미리보기] inbox/data.csv -> inbox/csv/data.csv
[미리보기] inbox/memo.txt -> inbox/txt/memo.txt
[미리보기] inbox/notes.md -> inbox/md/notes.md
[미리보기] inbox/photo.JPG -> inbox/jpg/photo.jpg
[미리보기] inbox/photo.jpg -> inbox/jpg/photo-2.jpg
```

`--dry-run`에서는 `mkdir()`과 `replace()`를 부르지 않고 목적지만 출력합니다. 이제 실제로 옮깁니다.

```bash
python3 sort_by_suffix.py inbox
```

```text
이동: inbox/.env -> inbox/no_ext/.env
이동: inbox/README -> inbox/no_ext/README
이동: inbox/data.csv -> inbox/csv/data.csv
이동: inbox/memo.txt -> inbox/txt/memo.txt
이동: inbox/notes.md -> inbox/md/notes.md
이동: inbox/photo.JPG -> inbox/jpg/photo.jpg
이동: inbox/photo.jpg -> inbox/jpg/photo-2.jpg
```

결과 폴더를 확인합니다.

```bash
find inbox -type f | sort
```

```text
inbox/csv/data.csv
inbox/jpg/photo-2.jpg
inbox/jpg/photo.jpg
inbox/md/notes.md
inbox/no_ext/.env
inbox/no_ext/README
inbox/txt/memo.txt
```

`photo.JPG`는 `jpg/photo.jpg`로, 뒤이어 처리된 `photo.jpg`는 이름이 겹쳐 `jpg/photo-2.jpg`가 되었습니다. 확장자가 없는 `README`와 숨김 파일 `.env`는 `no_ext/`로 모였습니다. 이처럼 `src.suffix.lower().lstrip(".")`까지 한 뒤 값이 비면 `or "no_ext"`로 폴더 이름을 정하는 부분을 꼭 넣어야 빈 폴더 이름이 생기지 않습니다. 또 `plan_moves()`는 `dest.exists()`뿐 아니라 이번 실행에서 이미 목적지로 잡아 둔 `planned` 집합까지 확인합니다. 그래야 미리보기에서도 두 번째 `photo.jpg`가 `photo-2.jpg`로 계산되고, `replace()`가 먼저 옮긴 파일을 덮어쓰지 않습니다.

## 13. 마무리: 목적별 한 줄 요약

| 하고 싶은 일 | pathlib 코드 |
|---|---|
| 경로 잇기 | `Path("data") / "raw" / "a.csv"` |
| 현재 폴더 | `Path.cwd()` |
| 절대 경로·링크 해석 | `p.resolve()` |
| 상대 경로 뽑기 | `p.relative_to(base)` |
| 이름·확장자 | `p.name`·`p.stem`·`p.suffix`·`p.suffixes` |
| 폴더·조각 | `p.parent`·`p.parents`·`p.parts` |
| 이름만 바꾼 새 경로 | `p.with_name(...)`·`p.with_suffix(...)`·`p.with_stem(...)` |
| 존재·종류 | `p.exists()`·`p.is_file()`·`p.is_dir()`·`p.is_symlink()` |
| 폴더 만들기 | `p.mkdir(parents=True, exist_ok=True)` |
| 텍스트 읽기·쓰기 | `p.read_text(encoding="utf-8")`·`p.write_text(s, encoding="utf-8")` |
| 이어 쓰기·바이너리 | `p.open("a", encoding="utf-8")`·`p.read_bytes()`·`p.write_bytes()` |
| 목록·탐색 | `p.iterdir()`·`p.glob("*.py")`·`p.rglob("*.py")`·`p.walk()` |
| 이름 변경·이동 | `p.rename(target)`·`p.replace(target)` (다른 디스크는 `shutil.move`) |
| 삭제 | `p.unlink(missing_ok=True)`·`p.rmdir()`·`shutil.rmtree(p)` |
| 복사 | `shutil.copy2(src, dst)`·`shutil.copytree(src, dst)` |

마지막 체크리스트입니다.

1. 텍스트를 읽고 쓸 때는 항상 `encoding="utf-8"`을 적었는가.
2. `write_text()`·`mkdir()` 전에 부모 폴더를 `parents=True, exist_ok=True`로 만들었는가.
3. `iterdir()`·`glob()`·`rglob()`·`walk()` 결과를 `sorted()`로 정렬했는가.
4. `.tar.gz`처럼 확장자가 여러 겹인 파일은 `stem` 대신 `suffixes`를 봤는가.
5. 경로 비교·딕셔너리 키에는 `str(p)`로 타입을 통일했는가.
6. `relative_to()`·`is_relative_to()` 전에 양쪽을 `resolve()` 했는가.
7. 복사·재귀 삭제는 `shutil`, 나머지는 `Path` 메서드로 골랐는가.

파일 입출력의 기본(`with open`, 인코딩 오류, JSON·CSV)은 [파이썬 문법 #08 파일 입출력](/python/python-grammar-08-files-exceptions/) 편을, `.tar.gz` 압축 해제 명령은 [리눅스 tar 압축 풀기와 만들기](/linux/tar-archive-extract-guide/) 편을 함께 보시면 좋습니다. 경로를 객체로 다루기 시작하면 파일 관련 코드가 눈에 띄게 짧아지고, 오류 메시지도 훨씬 읽기 쉬워집니다.
