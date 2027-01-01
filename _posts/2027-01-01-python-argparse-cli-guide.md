---
layout: single
title: "파이썬 argparse 사용법과 예제"
excerpt: "파이썬 argparse로 옵션·타입 변환·서브커맨드·오류 처리를 갖춘 명령줄 도구를 만드는 방법을 예제로 정리했습니다."
classes: wide
toc: true
date: 2027-01-01 09:21:33 +0900
categories: [Python]
tags: [파이썬, 파이썬 문법, 파이썬 프로젝트, 개발 환경]
---

> **한눈에 보기**
> 1. 뼈대는 세 줄입니다. `parser = argparse.ArgumentParser(prog="todo.py", description="...")` → `parser.add_argument(...)` → `args = parser.parse_args()`.
> 2. 위치 인자는 `add_argument("title")`, 옵션은 `add_argument("-v", "--verbose", action="store_true")`처럼 씁니다. 필수 옵션은 `required=True`, 정수 변환은 `type=int`, 허용값은 `choices=(1, 2, 3)`입니다.
> 3. 서브커맨드는 `sub = parser.add_subparsers(dest="command", required=True)` 다음 `sub.add_parser("add")`로 만들고, 각 하위 파서에 `set_defaults(func=cmd_add)`를 걸어 `args.func(args)`로 실행합니다.
> 4. argparse는 잘못된 인자를 받으면 usage와 오류 메시지를 stderr에 내고 **종료 코드 2**로 끝냅니다. `-h`는 도움말을 stdout에 내고 종료 코드 0입니다.

```text
argparse가 인자를 처리하는 순서

  명령줄:  todo.py --data demo.json add "우유 사기" -p 1
                │
                ▼
   parser.parse_args()           ① 옵션·위치 인자를 읽어 해석
                │
                ├─ type 변환 · choices 검사 · nargs 개수 검사
                ├─ 문제가 있으면 usage + 오류를 stderr로 → 종료 코드 2
                ▼
   Namespace(data=PosixPath('demo.json'), command='add', title='우유 사기', ...)
                │
                ▼
   args.func(args)              ② set_defaults(func=...)로 연결한 함수 실행
                │
                ▼
   반환값 0 또는 1 → sys.exit(main())   ③ 종료 코드
```

안녕하세요! 오늘은 파이썬 표준 라이브러리 `argparse`로 명령줄 도구를 만드는 방법을 정리해 보겠습니다.

파이썬으로 작은 자동화 스크립트를 만들다 보면 "파일 경로를 받고 싶다", "`--dry-run`을 주면 미리보기만 하면 좋겠다", "`add`와 `list`처럼 하위 명령을 나누고 싶다"는 요구가 금방 생깁니다. 이때 `sys.argv`를 직접 잘라 쓰면 코드가 금세 지저분해지고, 도움말도 직접 만들어야 합니다. `argparse`는 인자 해석, 타입 변환, 도움말 생성, 오류 메시지, 종료 코드까지 한 번에 처리해 주는 표준 라이브러리 모듈입니다.

이 글의 모든 코드와 출력은 **Python 3.12.16(리눅스)**에서 실제로 실행한 값입니다. 도움말 출력은 폭 80칸 기준으로 캡처했습니다.

## 1. sys.argv 대신 argparse를 쓰는 이유

`argparse`를 쓰지 않으면 명령줄 인자는 `sys.argv` 리스트에 문자열 그대로 들어옵니다. 아래 스크립트는 받은 값을 그대로 출력만 합니다.

```python
#!/usr/bin/env python3
"""sysargv_demo.py — sys.argv를 그대로 출력한다."""
import sys

print("argv[0]:", sys.argv[0])
print("인자:", sys.argv[1:])
print("개수:", len(sys.argv) - 1)
```

```bash
python3 sysargv_demo.py report.txt --dry-run -n 3
```

```text
argv[0]: sysargv_demo.py
인자: ['report.txt', '--dry-run', '-n', '3']
개수: 4
```

`sys.argv[0]`에는 스크립트 이름이, `sys.argv[1:]`에는 사용자가 적은 토큰이 전부 문자열로 들어옵니다. 여기서 직접 해야 할 일을 생각해 보면 금방 목록이 길어집니다.

| 직접 구현해야 하는 일 | `argparse`를 쓰면 |
|---|---|
| `--dry-run`이 옵션인지 파일 이름인지 구분 | 옵션 정의만 하면 나머지는 위치 인자로 자동 분류 |
| `-n 3`을 정수로 바꾸고, 실패하면 오류 안내 | `type=int`, 실패 시 `invalid int value: '...'` 자동 출력 |
| `-h` 도움말 문구 작성과 줄바꿈 | 정의한 `help` 문자열로 자동 생성 |
| 필수 인자 누락, 모르는 옵션 처리 | usage + 오류 메시지 + 종료 코드 2를 자동 처리 |
| `-v -v` 같은 반복 옵션, `--tag a --tag b` 누적 | `action="count"`, `action="append"` |
| 하위 명령(`add`, `list`) 분기 | `add_subparsers()` |

직접 만든 파서는 처음에는 20줄이면 되지만, 예외 처리와 도움말까지 붙이면 순식간에 백 줄이 넘어가고 버그도 생깁니다. `argparse`는 파이썬에 기본 포함되어 있어 설치할 것이 없다는 점도 큰 장점입니다.

## 2. 가장 작은 argparse 프로그램: greet.py

먼저 이름 하나와 출력 횟수, 큰 글씨 옵션을 받는 `greet.py`를 만들어 보겠습니다.

```python
#!/usr/bin/env python3
"""greet.py — 이름과 횟수를 받아 인사말을 출력한다."""
import argparse


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        prog="greet.py",
        description="이름을 받아 인사말을 출력합니다.",
    )
    parser.add_argument("name", help="인사할 이름")
    parser.add_argument("-c", "--count", type=int, default=1, metavar="N",
                        help="출력 횟수 (기본: %(default)s)")
    parser.add_argument("--shout", action="store_true", help="크게 외치기")
    return parser


def main() -> None:
    args = build_parser().parse_args()
    message = f"Hello, {args.name}"
    if args.shout:
        message = message.upper() + "!!!"
    else:
        message += "!"
    for _ in range(args.count):
        print(message)


if __name__ == "__main__":
    main()
```

여러 방식으로 실행해 보겠습니다.

```bash
python3 greet.py Minsu
python3 greet.py Minsu --count 2 --shout
```

```text
Hello, Minsu!
HELLO, MINSU!!!
HELLO, MINSU!!!
```

잘못 쓰면 어떻게 되는지도 확인해 봅시다. `2>&1`은 오류가 나가는 stderr를 stdout과 합쳐 보여 주기 위한 것이고, `echo "exit=$?"`는 프로그램의 종료 코드를 출력합니다.

```bash
python3 greet.py 2>&1; echo "exit=$?"
python3 greet.py Minsu --count two 2>&1; echo "exit=$?"
```

```text
usage: greet.py [-h] [-c N] [--shout] name
greet.py: error: the following arguments are required: name
exit=2
usage: greet.py [-h] [-c N] [--shout] name
greet.py: error: argument -c/--count: invalid int value: 'two'
exit=2
```

도움말은 `-h` 또는 `--help`로 볼 수 있습니다. `add_argument`에 적은 `help` 문구와 `default`가 그대로 반영됩니다.

```bash
python3 greet.py -h
```

```text
usage: greet.py [-h] [-c N] [--shout] name

이름을 받아 인사말을 출력합니다.

positional arguments:
  name             인사할 이름

options:
  -h, --help       show this help message and exit
  -c N, --count N  출력 횟수 (기본: 1)
  --shout          크게 외치기
```

코드의 흐름을 짚어 보면 다음과 같습니다.

- `argparse.ArgumentParser(prog="greet.py", description=...)`: 파서를 만듭니다. `prog`는 usage와 오류 메시지에 표시할 프로그램 이름이고, `description`은 도움말 첫머리에 나오는 설명입니다. `prog`를 생략하면 `sys.argv[0]`의 파일 이름을 씁니다.
- `parser.add_argument("name", ...)`: 앞에 `-`가 없으므로 **위치 인자**(positional)입니다. 위치 인자는 쓰지 않으면 오류가 납니다.
- `parser.add_argument("-c", "--count", type=int, default=1, metavar="N")`: `-`로 시작하므로 **옵션**(optional)입니다. `type=int`이면 문자열 `"2"`가 정수 `2`로 바뀌고, `default=1`은 옵션을 주지 않았을 때의 값입니다.
- `action="store_true"`: 값을 받지 않는 스위치입니다. 적으면 `True`, 안 적으면 `False`가 됩니다.
- `args = parser.parse_args()`: 명령줄(`sys.argv[1:]`)을 해석해 `Namespace` 객체를 돌려줍니다. 값은 `args.name`, `args.count`, `args.shout`처럼 속성으로 꺼냅니다.

`parse_args()`의 결과는 이런 모양입니다.

```text
Namespace(name='Minsu', count=2, shout=True)
```

`Namespace`는 속성만 담은 단순한 객체입니다. `vars(args)`로 딕셔너리로 바꿀 수도 있습니다.

### `parse_args()`에 리스트를 직접 넘기기

`parse_args()`는 인자를 주지 않으면 `sys.argv[1:]`을 읽지만, 리스트를 직접 넘길 수도 있습니다. 이 기능은 나중에 테스트를 쓸 때 아주 유용합니다.

```python
import argparse

parser = argparse.ArgumentParser(prog="greet.py")
parser.add_argument("name")
parser.add_argument("-c", "--count", type=int, default=1)
parser.add_argument("--shout", action="store_true")

print(parser.parse_args(["Minsu", "-c", "3", "--shout"]))
```

```text
Namespace(name='Minsu', count=3, shout=True)
```

## 3. 위치 인자와 옵션, 그리고 dest 이름 규칙

`add_argument()`에 넘기는 이름에 따라 결과 속성 이름(`dest`)이 자동으로 정해집니다. 규칙을 알아 두면 `args.dry_run`인지 `args.dryrun`인지 헷갈리지 않습니다.

```python
import argparse

p = argparse.ArgumentParser(prog="tool.py")
p.add_argument("--dry-run", action="store_true")
p.add_argument("--log-level", default="info")
p.add_argument("-o", "--output-file", dest="output")
p.add_argument("input_file")

args = p.parse_args(["--dry-run", "--log-level", "debug", "-o", "out.txt", "data.csv"])
print("dry_run   :", args.dry_run)
print("log_level :", args.log_level)
print("output    :", args.output)
print("input_file:", args.input_file)
print("vars keys :", sorted(vars(args)))
```

```text
dry_run   : True
log_level : debug
output    : out.txt
input_file: data.csv
vars keys : ['dry_run', 'input_file', 'log_level', 'output']
```

정리하면 다음과 같습니다.

| 정의 | 만들어진 속성 이름 | 이유 |
|---|---|---|
| `add_argument("input_file")` | `input_file` | 위치 인자는 이름 그대로 |
| `add_argument("--dry-run")` | `dry_run` | 앞의 `--`를 떼고 `-`를 `_`로 바꿈 |
| `add_argument("--log-level")` | `log_level` | 같은 규칙 |
| `add_argument("-o", "--output-file")` | `output_file` | 긴 옵션 이름을 기준으로 함 |
| `add_argument("-v", "--verbose")` | `verbose` | 긴 옵션 이름을 기준으로 함 |
| `add_argument("-v")` | `v` | 긴 이름이 없으면 짧은 이름 그대로 |
| `add_argument("-o", "--output-file", dest="output")` | `output` | `dest`를 주면 그 이름을 씀 |
| `add_argument("--no-cache", action="store_true")` | `no_cache` | `no_`가 앞에 붙은 이름도 그대로 속성 이름이 됨 |

특히 `--dry-run`처럼 하이픈이 들어간 이름은 `args.dry-run`으로 쓸 수 없으므로 `args.dry_run`으로 꺼내야 합니다. 이름이 마음에 들지 않으면 `dest=`로 직접 정하면 됩니다.

### add_argument() 주요 인자

| 인자 | 하는 일 | 예 |
|---|---|---|
| `action` | 값을 어떻게 저장할지 정함 | `"store_true"`, `"append"`, `"count"` |
| `nargs` | 받을 값의 개수 | `2`, `"?"`, `"*"`, `"+"` |
| `type` | 문자열을 다른 타입으로 변환 | `int`, `float`, `Path`, 사용자 함수 |
| `default` | 값이 없을 때 쓸 기본값 | `default=1`, `default=Path(".")` |
| `choices` | 허용할 값 목록 | `choices=(1, 2, 3)` |
| `required` | 옵션인데도 반드시 받아야 함 | `required=True` |
| `help` | 도움말 설명 | `help="출력 횟수"` |
| `metavar` | usage와 도움말에 보일 값 이름 | `metavar="N"` |
| `dest` | 저장할 속성 이름 | `dest="output"` |
| `const` | `nargs="?"`나 `store_const`에서 쓸 고정값 | `const="always"` |

## 4. 자주 쓰는 action 8가지

`action`은 인자가 들어왔을 때 값을 어떻게 저장할지 정합니다. 가장 자주 쓰는 것을 표로 먼저 정리했습니다.

| action | 값을 받나 | 기본값 | 동작 |
|---|---|---|---|
| `"store"` (기본) | 예 | `None` | 받은 값을 그대로 저장 |
| `"store_true"` | 아니요 | `False` | 적으면 `True` |
| `"store_false"` | 아니요 | `True` | 적으면 `False` |
| `"store_const"` | 아니요 | `None` | `const=`에 정한 값을 저장 |
| `"append"` | 예 | `None` | 적을 때마다 리스트에 추가 |
| `"extend"` | 예 | `None` | 리스트 값을 받아 기존 리스트에 이어 붙임 (3.8+) |
| `"count"` | 아니요 | `None` | 적은 횟수만큼 증가 (`-vvv` → 3) |
| `BooleanOptionalAction` | 아니요 | `None` | `--foo`와 `--no-foo`를 동시에 만듦 (3.9+) |
| `"version"` | 아니요 | - | 버전을 출력하고 종료 (`--version`) |

```python
#!/usr/bin/env python3
"""actions_demo.py — 자주 쓰는 action이 값을 어떻게 바꾸는지 출력한다."""
import argparse

parser = argparse.ArgumentParser(prog="actions_demo.py")
parser.add_argument("--force", action="store_true", help="강제 실행")
parser.add_argument("--no-sound", action="store_false", dest="sound", help="소리 끄기")
parser.add_argument("--mode", action="store_const", const="compact", default="normal", help="축약 모드")
parser.add_argument("-v", "--verbose", action="count", default=0, help="반복할수록 자세히")
parser.add_argument("--tag", action="append", default=[], help="태그 추가 (반복 가능)")
parser.add_argument("--pair", action="extend", nargs="+", type=int, default=[], help="정수를 한 목록으로")
parser.add_argument("--color", action=argparse.BooleanOptionalAction, default=True, help="색상 사용")

args = parser.parse_args()
print("force  :", args.force)
print("sound  :", args.sound)
print("mode   :", args.mode)
print("verbose:", args.verbose)
print("tag    :", args.tag)
print("pair   :", args.pair)
print("color  :", args.color)
```

```bash
python3 actions_demo.py --force --no-sound --mode -vv --tag 장보기 --tag 집 --pair 1 2 --pair 3 --no-color
```

```text
force  : True
sound  : False
mode   : compact
verbose: 2
tag    : ['장보기', '집']
pair   : [1, 2, 3]
color  : False
```

아무 옵션도 주지 않으면 `store_true`는 `False`, `store_false`는 `True`, `count`는 `default=0`이 그대로 반영됩니다.

```bash
python3 actions_demo.py -vvv
```

```text
force  : False
sound  : True
mode   : normal
verbose: 3
tag    : []
pair   : []
color  : True
```

`store_const`와 `store_true`는 **값을 받지 않는** 스위치입니다. `--mode` 뒤에 값을 적으면 모르는 인자로 처리됩니다.

```bash
python3 actions_demo.py --mode compact 2>&1; echo "exit=$?"
```

```text
usage: actions_demo.py [-h] [--force] [--no-sound] [--mode] [-v] [--tag TAG]
                       [--pair PAIR [PAIR ...]] [--color | --no-color]
actions_demo.py: error: unrecognized arguments: compact
exit=2
```

`BooleanOptionalAction`은 `--color` 하나만 정의해도 `--no-color`를 자동으로 만들어 줍니다.

```bash
python3 actions_demo.py -h
```

```text
usage: actions_demo.py [-h] [--force] [--no-sound] [--mode] [-v] [--tag TAG]
                       [--pair PAIR [PAIR ...]] [--color | --no-color]

options:
  -h, --help            show this help message and exit
  --force               강제 실행
  --no-sound            소리 끄기
  --mode                축약 모드
  -v, --verbose         반복할수록 자세히
  --tag TAG             태그 추가 (반복 가능)
  --pair PAIR [PAIR ...]
                        정수를 한 목록으로
  --color, --no-color   색상 사용
```

### `--version` 넣기

`action="version"`을 쓰면 버전 옵션을 간단히 넣을 수 있습니다. `%(prog)s`는 프로그램 이름으로 치환됩니다.

```python
#!/usr/bin/env python3
"""version_demo.py — --version 옵션을 추가한다."""
import argparse

parser = argparse.ArgumentParser(prog="version_demo.py")
parser.add_argument("--version", action="version", version="%(prog)s 1.2.0")
parser.add_argument("--verbose", action="store_true")
args = parser.parse_args()
print("verbose:", args.verbose)
```

```bash
python3 version_demo.py --version; echo "exit=$?"
```

```text
version_demo.py 1.2.0
exit=0
```

`--version`은 값을 출력하고 **종료 코드 0**으로 끝납니다. 그래서 뒤에 다른 인자가 있어도 처리되지 않습니다.

## 5. 타입 변환과 검증: type·choices·사용자 함수

명령줄 인자는 항상 문자열로 들어옵니다. 숫자로 쓰려면 `type=`으로 변환을 맡겨야 합니다. `int`, `float`뿐 아니라 `pathlib.Path` 같은 함수도 `type`에 그대로 넣을 수 있습니다.

```python
#!/usr/bin/env python3
"""types_demo.py — type으로 값 변환과 검증을 맡긴다."""
import argparse
from pathlib import Path


def positive_int(text: str) -> int:
    try:
        value = int(text)
    except ValueError:
        raise argparse.ArgumentTypeError(f"정수가 아닙니다: {text!r}")
    if value < 1:
        raise argparse.ArgumentTypeError(f"1 이상의 정수여야 합니다: {value}")
    return value


parser = argparse.ArgumentParser(prog="types_demo.py")
parser.add_argument("--workers", type=positive_int, default=4, help="작업자 수 (기본 %(default)s)")
parser.add_argument("--ratio", type=float, default=0.5, help="비율 (기본 %(default)s)")
parser.add_argument("--level", type=int, choices=(1, 2, 3), default=1, help="레벨")
parser.add_argument("path", type=Path, help="대상 경로")

args = parser.parse_args()
print(f"workers={args.workers!r} ({type(args.workers).__name__})")
print(f"ratio={args.ratio!r} ({type(args.ratio).__name__})")
print(f"level={args.level!r} ({type(args.level).__name__})")
print(f"path={args.path!r} ({type(args.path).__name__})")
```

```bash
python3 types_demo.py --workers 8 --ratio 0.75 --level 2 data/input.csv
```

```text
workers=8 (int)
ratio=0.75 (float)
level=2 (int)
path=PosixPath('data/input.csv') (PosixPath)
```

`type=Path`를 주면 문자열이 `PosixPath('data/input.csv')`로 바뀝니다. 이후 코드에서 `args.path.exists()`나 `args.path.suffix` 같은 `pathlib` 기능을 바로 쓸 수 있습니다.

변환에 실패하면 argparse가 오류를 내고 종료합니다. 사용자 함수에서 `argparse.ArgumentTypeError`를 던지면 그 메시지가 그대로 오류 안내로 나옵니다.

```bash
python3 types_demo.py --workers 0 data/input.csv 2>&1; echo "exit=$?"
python3 types_demo.py --workers abc data/input.csv 2>&1; echo "exit=$?"
python3 types_demo.py --ratio abc data/input.csv 2>&1; echo "exit=$?"
python3 types_demo.py --level 5 data/input.csv 2>&1; echo "exit=$?"
```

```text
usage: types_demo.py [-h] [--workers WORKERS] [--ratio RATIO]
                     [--level {1,2,3}]
                     path
types_demo.py: error: argument --workers: 1 이상의 정수여야 합니다: 0
exit=2
usage: types_demo.py [-h] [--workers WORKERS] [--ratio RATIO]
                     [--level {1,2,3}]
                     path
types_demo.py: error: argument --workers: 정수가 아닙니다: 'abc'
exit=2
usage: types_demo.py [-h] [--workers WORKERS] [--ratio RATIO]
                     [--level {1,2,3}]
                     path
types_demo.py: error: argument --ratio: invalid float value: 'abc'
exit=2
usage: types_demo.py [-h] [--workers WORKERS] [--ratio RATIO]
                     [--level {1,2,3}]
                     path
types_demo.py: error: argument --level: invalid choice: '5' (choose from 1, 2, 3)
exit=2
```

여기서 눈여겨볼 점이 몇 가지 있습니다.

- `--workers 0`처럼 직접 만든 함수가 거부하면 `ArgumentTypeError`의 메시지(`1 이상의 정수여야 합니다: 0`)가 그대로 출력됩니다.
- `--ratio abc`처럼 `int`·`float` 변환이 실패하면 argparse가 `invalid float value: 'abc'` 형식으로 감쌉니다. 사용자 함수에서 `ArgumentTypeError` 대신 일반 `ValueError`·`TypeError`를 던지면 `invalid 함수이름 value: '...'` 형식으로 감쌉니다.
- `--level 5`처럼 `choices`를 벗어나면 `invalid choice: '5' (choose from 1, 2, 3)`이 나옵니다. 값이 정수여도 메시지에는 따옴표가 붙어 보입니다(argparse가 값을 문자열로 바꿔 표시하기 때문입니다).

### type=bool은 쓰지 마세요

파이썬의 `bool("false")`는 `True`입니다. 빈 문자열이 아닌 문자열은 모두 참이기 때문입니다. 그래서 `type=bool`을 쓰면 `--enabled false`가 오히려 `True`가 되는 함정에 빠집니다. 실제로 확인해 보겠습니다.

```python
#!/usr/bin/env python3
"""bool_demo.py — type=bool이 문자열을 어떻게 바꾸는지 확인한다."""
import argparse

parser = argparse.ArgumentParser(prog="bool_demo.py")
parser.add_argument("--enabled", type=bool, default=False)
args = parser.parse_args()
print("args.enabled =", args.enabled)
```

```bash
python3 bool_demo.py --enabled false
python3 bool_demo.py --enabled ""
python3 bool_demo.py
```

```text
args.enabled = True
args.enabled = False
args.enabled = False
```

켜기/끄기만 필요하면 `action="store_true"`, 기본값이 켜짐이어야 하면 `BooleanOptionalAction`이나 `store_false`를 쓰는 것이 안전합니다. 파이썬 공식 문서의 `type` 설명에서도 이 예를 들어 `BooleanOptionalAction`이나 `action='store_true'`를 권합니다.

### argparse.FileType은 참고만

`argparse.FileType("r")`을 `type`에 넣으면 파일을 열어 주는 객체를 바로 받을 수 있습니다. 다만 공식 문서는 뒤의 다른 인자에서 오류가 나면 앞서 연 파일이 자동으로 닫히지 않는다는 한계를 적어 두었고, 3.14 문서에서는 `FileType`이 deprecated로 표시되어 있습니다. 파일은 `type=Path`로 경로만 받고 `parse_args()` 뒤에 `with open(...)`으로 여는 편이 안전합니다.

## 6. nargs: 인자 개수 정하기

`nargs`는 한 인자에 값이 몇 개 붙을 수 있는지 정합니다.

| nargs | 받는 값 개수 | 결과 타입 | 예 |
|---|---|---|---|
| (없음) | 정확히 1개 | 값 하나 | `--level 3` → `3` |
| `2` (정수) | 정확히 그 개수 | 리스트 | `--size 640 480` → `[640, 480]` |
| `"?"` | 0개 또는 1개 | 값 또는 `const` | `--color` → `const` |
| `"*"` | 0개 이상 | 리스트 | `--exclude a b` → `['a', 'b']` |
| `"+"` | 1개 이상 | 리스트 | `files a.txt b.txt` → `['a.txt', 'b.txt']` |
| `REMAINDER` | 나머지 전부 | 리스트 | 뒤 인자를 그대로 넘길 때 |

```python
#!/usr/bin/env python3
"""nargs_demo.py — nargs 형식별로 어떤 값이 들어오는지 출력한다."""
import argparse

parser = argparse.ArgumentParser(prog="nargs_demo.py")
parser.add_argument("files", nargs="+", metavar="FILE", help="하나 이상")
parser.add_argument("--exclude", nargs="*", default=[], metavar="PATTERN", help="0개 이상")
parser.add_argument("--color", nargs="?", const="always", default="auto",
                    choices=("auto", "always", "never"), help="값을 생략하면 always")
parser.add_argument("--size", nargs=2, type=int, metavar=("W", "H"), help="정확히 2개")

print(parser.parse_args())
```

```bash
python3 nargs_demo.py a.txt
python3 nargs_demo.py a.txt b.txt --exclude "*.log" tmp --color
python3 nargs_demo.py a.txt --size 640 480 --color never
```

```text
Namespace(files=['a.txt'], exclude=[], color='auto', size=None)
Namespace(files=['a.txt', 'b.txt'], exclude=['*.log', 'tmp'], color='always', size=None)
Namespace(files=['a.txt'], exclude=[], color='never', size=[640, 480])
```

`--color`처럼 `nargs="?"`인 옵션은 값을 생략하면 `const`의 값(`always`)이 들어가고, 아예 적지 않으면 `default`(`auto`)가 들어갑니다. `nargs=2`에 `metavar=("W", "H")`처럼 튜플을 주면 usage가 `--size W H`로 표시됩니다.

개수가 맞지 않으면 argparse가 오류를 냅니다.

```bash
python3 nargs_demo.py 2>&1; echo "exit=$?"
python3 nargs_demo.py a.txt --size 640 2>&1; echo "exit=$?"
```

```text
usage: nargs_demo.py [-h] [--exclude [PATTERN ...]]
                     [--color [{auto,always,never}]] [--size W H]
                     FILE [FILE ...]
nargs_demo.py: error: the following arguments are required: FILE
exit=2
usage: nargs_demo.py [-h] [--exclude [PATTERN ...]]
                     [--color [{auto,always,never}]] [--size W H]
                     FILE [FILE ...]
nargs_demo.py: error: argument --size: expected 2 arguments
exit=2
```

### nargs="?"에 const를 빼면 None이 들어옵니다

`nargs="?"` 옵션에서 `const`를 생략하면, 값을 적지 않고 옵션만 적었을 때 `None`이 들어옵니다. "값을 생략하면 정해진 값"을 기대했다면 `const=`를 꼭 적어야 합니다.

```python
import argparse

p = argparse.ArgumentParser(prog="tool.py")
p.add_argument("--color", nargs="?", default="auto")
print(p.parse_args([]))
print(p.parse_args(["--color"]))
```

```text
Namespace(color='auto')
Namespace(color=None)
```

### 위치 인자의 순서와 개수

`nargs="+"`나 `"*"`인 위치 인자는 과욕을 부릴 수 있으니 순서를 조심해야 합니다. 아래처럼 `files` 뒤에 `target`을 두면 마지막 인자 하나가 `target`으로 빠집니다.

```python
import argparse

p = argparse.ArgumentParser(prog="tool.py")
p.add_argument("files", nargs="*")
p.add_argument("target")
print(p.parse_args(["a", "b", "c"]))
print(p.parse_args(["c"]))
```

```text
Namespace(files=['a', 'b'], target='c')
Namespace(files=[], target='c')
```

또 `parse_args()`는 옵션과 위치 인자가 섞이면 `a -n 3 b` 같은 순서를 받아 주지 못합니다. 이때는 `parse_intermixed_args()`를 쓰면 되지만, 공식 문서에 적힌 대로 서브커맨드처럼 일부 기능은 지원하지 않습니다.

```python
import argparse
import contextlib
import io

p = argparse.ArgumentParser(prog="tool.py")
p.add_argument("files", nargs="+")
p.add_argument("-n", "--top", type=int)
with contextlib.redirect_stderr(io.StringIO()):
    try:
        p.parse_args(["a", "-n", "3", "b"])
    except SystemExit as e:
        print("parse_args -> SystemExit:", e.code)
print("intermixed ->", p.parse_intermixed_args(["a", "-n", "3", "b"]))
```

```text
parse_args -> SystemExit: 2
intermixed -> Namespace(files=['a', 'b'], top=3)
```

## 7. 도움말(-h) 꾸미기

`-h`는 `add_argument`를 하나도 하지 않아도 자동으로 생깁니다. 도움말은 사전 순서가 아니라 `add_argument`를 호출한 순서대로 나오며, 섹션은 "positional arguments"와 "options"로 나뉩니다. 인자를 그룹으로 묶고 싶으면 `add_argument_group()`을 씁니다.

```python
#!/usr/bin/env python3
"""help_demo.py — help 문구와 포매터를 확인한다."""
import argparse

parser = argparse.ArgumentParser(
    prog="help_demo.py",
    description="""CSV 파일을 읽어 요약을 출력합니다.

첫 줄은 머리글이어야 하고, 쉼표(,)로 구분합니다.""",
    epilog="""예:
  help_demo.py sales.csv --top 5
  help_demo.py sales.csv --format json""",
    formatter_class=argparse.RawDescriptionHelpFormatter,
)
parser.add_argument("csv", metavar="CSV", help="입력 CSV 파일 경로")
parser.add_argument("--top", type=int, default=5, metavar="N",
                    help="상위 몇 개만 출력할지 (기본 %(default)s)")
out = parser.add_argument_group("출력 옵션")
out.add_argument("--format", choices=("table", "json"), default="table",
                 help="출력 형식 (기본 %(default)s)")
out.add_argument("--no-header", action="store_true", help="머리글 줄 숨기기")

parser.parse_args()
```

```bash
python3 help_demo.py -h; echo "exit=$?"
```

```text
usage: help_demo.py [-h] [--top N] [--format {table,json}] [--no-header] CSV

CSV 파일을 읽어 요약을 출력합니다.

첫 줄은 머리글이어야 하고, 쉼표(,)로 구분합니다.

positional arguments:
  CSV                   입력 CSV 파일 경로

options:
  -h, --help            show this help message and exit
  --top N               상위 몇 개만 출력할지 (기본 5)

출력 옵션:
  --format {table,json}
                        출력 형식 (기본 table)
  --no-header           머리글 줄 숨기기

예:
  help_demo.py sales.csv --top 5
  help_demo.py sales.csv --format json
exit=0
```

`-h`는 도움말을 stdout에 출력하고 종료 코드 0으로 끝납니다. 오류가 아니므로 `exit=0`이 찍힌 것을 볼 수 있습니다.

### formatter_class로 도움말 모양 바꾸기

기본 포매터는 `description`과 `epilog`의 줄바꿈을 한 줄로 합쳐 다시 줄바꿈합니다. 여러 줄 설명이나 예시를 그대로 보존하고 싶으면 `RawDescriptionHelpFormatter`를 씁니다. 차이를 직접 비교해 보겠습니다.

```python
import argparse

text = "첫째 줄입니다.\n둘째 줄입니다.\n\n둘째 문단입니다."
for name, cls in [("기본", argparse.HelpFormatter), ("RawDescription", argparse.RawDescriptionHelpFormatter)]:
    p = argparse.ArgumentParser(prog="demo.py", description=text, formatter_class=cls)
    print(f"--- {name}")
    print(p.format_help().rstrip())
```

```text
--- 기본
usage: demo.py [-h]

첫째 줄입니다. 둘째 줄입니다. 둘째 문단입니다.

options:
  -h, --help  show this help message and exit
--- RawDescription
usage: demo.py [-h]

첫째 줄입니다.
둘째 줄입니다.

둘째 문단입니다.

options:
  -h, --help  show this help message and exit
```

| 포매터 | 특징 |
|---|---|
| `HelpFormatter` (기본) | 설명을 폭에 맞춰 다시 줄바꿈 |
| `RawDescriptionHelpFormatter` | `description`·`epilog`의 줄바꿈 그대로 유지 |
| `RawTextHelpFormatter` | 인자별 `help` 문구의 줄바꿈까지 유지 |
| `ArgumentDefaultsHelpFormatter` | `help` 끝에 `(default: 값)`을 자동으로 붙임 |
| `MetavarTypeHelpFormatter` | `metavar`를 주지 않으면 `type` 이름을 표시 |

`ArgumentDefaultsHelpFormatter`를 쓰면 `%(default)s`를 일일이 적지 않아도 됩니다. 다만 `default=None`이나 `store_true`의 `False`까지 붙어 나오므로, 모든 인자에 기본값을 보여 주고 싶을 때만 쓰는 편이 좋습니다.

```python
import argparse

p = argparse.ArgumentParser(prog="tool.py", formatter_class=argparse.ArgumentDefaultsHelpFormatter)
p.add_argument("--top", type=int, default=5, help="상위 개수")
p.add_argument("--out", default=None, help="출력 파일")
p.add_argument("--quiet", action="store_true", help="조용히")
print(p.format_help().rstrip())
```

```text
usage: tool.py [-h] [--top TOP] [--out OUT] [--quiet]

options:
  -h, --help  show this help message and exit
  --top TOP   상위 개수 (default: 5)
  --out OUT   출력 파일 (default: None)
  --quiet     조용히 (default: False)
```

### help 문구에서 쓸 수 있는 치환자

| 치환자 | 바뀌는 값 |
|---|---|
| `%(prog)s` | 프로그램 이름 |
| `%(default)s` | `default=` 값 |
| `%(type)s` | `type=` 이름 |
| `%(choices)s` | `choices=` 목록 |
| `%(metavar)s` | `metavar` 값 |

### help 문구에 %를 쓰면 오류가 납니다

`help` 문자열은 내부적으로 `%` 서식으로 처리됩니다. 그래서 "진행률 %"처럼 `%`를 그대로 쓰면 `format_help()` 시점에 `ValueError`가 납니다. 퍼센트 기호를 보여 주려면 `%%`로 두 번 적어야 합니다.

```python
import argparse

p = argparse.ArgumentParser(prog="tool.py")
p.add_argument("--progress", action="store_true", help="진행률 %를 표시")
try:
    p.format_help()
except ValueError as e:
    print(type(e).__name__ + ":", e)

p2 = argparse.ArgumentParser(prog="tool.py")
p2.add_argument("--progress", action="store_true", help="진행률 %%를 표시 (기본 %(default)s)")
print(p2.format_help().rstrip())
```

```text
ValueError: unsupported format character '?' (0xb97c) at index 5
usage: tool.py [-h] [--progress]

options:
  -h, --help  show this help message and exit
  --progress  진행률 %를 표시 (기본 False)
```

도움말을 아예 숨기고 싶은 인자에는 `help=argparse.SUPPRESS`를 줍니다. 그러면 `-h` 출력에서는 빠지지만 인자 자체는 정상 동작합니다.

## 8. 서브커맨드: git처럼 하위 명령 만들기

`git add`, `git commit`처럼 하위 명령을 나누려면 `add_subparsers()`를 씁니다. 핵심은 세 가지입니다.

1. `sub = parser.add_subparsers(dest="command", required=True)`로 하위 파서 묶음을 만듭니다. `required=True`는 3.7부터 지원되고, 하위 명령을 적지 않으면 오류를 냅니다.
2. `sub.add_parser("init", help="초기화")`로 하위 명령마다 파서를 만듭니다. 하위 파서에도 `add_argument`를 마음껏 붙일 수 있습니다.
3. 각 하위 파서에 `set_defaults(func=cmd_init)`으로 실행할 함수를 연결하고, 마지막에 `args.func(args)`로 호출합니다.

```python
#!/usr/bin/env python3
"""subcmd_demo.py — 서브커맨드의 최소 골격."""
import argparse


def cmd_init(args: argparse.Namespace) -> int:
    print(f"init: name={args.name}")
    return 0


def cmd_run(args: argparse.Namespace) -> int:
    print(f"run: jobs={args.jobs} dry_run={args.dry_run}")
    return 0


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(prog="subcmd_demo.py")
    sub = parser.add_subparsers(dest="command", required=True)
    p_init = sub.add_parser("init", help="초기화")
    p_init.add_argument("name")
    p_init.set_defaults(func=cmd_init)
    p_run = sub.add_parser("run", help="실행")
    p_run.add_argument("--jobs", type=int, default=1)
    p_run.add_argument("--dry-run", action="store_true")
    p_run.set_defaults(func=cmd_run)
    return parser


if __name__ == "__main__":
    args = build_parser().parse_args()
    raise SystemExit(args.func(args))
```

```bash
python3 subcmd_demo.py init shop
python3 subcmd_demo.py run --jobs 4 --dry-run
```

```text
init: name=shop
run: jobs=4 dry_run=True
```

하위 명령을 빼먹으면 `command`가 필수라고 오류를 냅니다.

```bash
python3 subcmd_demo.py 2>&1; echo "exit=$?"
```

```text
usage: subcmd_demo.py [-h] {init,run} ...
subcmd_demo.py: error: the following arguments are required: command
exit=2
```

도움말에는 `help=`에 적은 한 줄 설명이 목록으로 나오고, 하위 명령별 도움말도 따로 있습니다.

```bash
python3 subcmd_demo.py -h
python3 subcmd_demo.py run -h
```

```text
usage: subcmd_demo.py [-h] {init,run} ...

positional arguments:
  {init,run}
    init      초기화
    run       실행

options:
  -h, --help  show this help message and exit
usage: subcmd_demo.py run [-h] [--jobs JOBS] [--dry-run]

options:
  -h, --help   show this help message and exit
  --jobs JOBS
  --dry-run
```

하위 파서를 `dest` 없이 만들면 하위 명령 이름이 `Namespace`에 남지 않으므로, 보통 `dest="command"`를 지정해 `args.command`로 어떤 명령이었는지 알 수 있게 합니다. `args.command`는 별칭(alias)을 적었을 때 **사용자가 적은 별칭 문자열**이 들어갑니다(예: `remove`에 `aliases=["rm"]`을 주고 `rm`으로 실행하면 `command == 'rm'`).

### 상위 옵션은 하위 명령 앞에만 올 수 있습니다

메인 파서에 `--data` 같은 옵션을 두면 `todo.py --data demo.json list`처럼 **하위 명령 앞**에 적어야 합니다. `todo.py list --data demo.json`처럼 뒤에 적으면 `list` 파서는 `--data`를 모르기 때문에 `unrecognized arguments` 오류가 납니다. 이 동작은 9장의 `todo.py`에서 실제로 확인합니다.

양쪽 어디에 적어도 받고 싶다면 `parents=`로 공통 옵션을 복사하되, 하위 파서 쪽 기본값을 `argparse.SUPPRESS`로 두는 방법이 있습니다. 그러면 상위에서 준 값이 하위 파서의 기본값으로 덮이지 않습니다.

```python
import argparse

main_common = argparse.ArgumentParser(add_help=False)
main_common.add_argument("--data", default="todos.json")
sub_common = argparse.ArgumentParser(add_help=False)
sub_common.add_argument("--data", default=argparse.SUPPRESS)

p = argparse.ArgumentParser(prog="todo2.py", parents=[main_common])
sub = p.add_subparsers(dest="command", required=True)
a = sub.add_parser("add", parents=[sub_common])
a.add_argument("title")
for argv in (["--data", "x.json", "add", "우유"],
             ["add", "우유", "--data", "x.json"],
             ["add", "우유"]):
    print(argv, "->", p.parse_args(argv))
```

```text
['--data', 'x.json', 'add', '우유'] -> Namespace(data='x.json', command='add', title='우유')
['add', '우유', '--data', 'x.json'] -> Namespace(data='x.json', command='add', title='우유')
['add', '우유'] -> Namespace(data='todos.json', command='add', title='우유')
```

`parents=`에 같은 옵션을 그냥 복사하면 `--data x.json add 우유`의 값이 하위 파서의 기본값 `todos.json`으로 덮여 버립니다. `SUPPRESS`를 쓴 위 방식과 비교해 보면 차이가 분명합니다.

## 9. 실전 예제: 할 일 관리 CLI todo.py

앞에서 배운 내용을 모아 JSON 파일 하나에 할 일을 저장하는 `todo.py`를 만들어 보겠습니다. 명령은 `add`, `list`, `done`, `remove` 네 가지이고, `remove`에는 `rm` 별칭을 붙였습니다.

| 명령 | 하는 일 | 주요 인자 |
|---|---|---|
| `add` | 할 일 추가 | `title`(위치), `-p/--priority` 1~3, `-t/--tag` 반복 |
| `list` | 목록 출력 | `-a/--all` 완료 포함, `-t/--tag` 태그 필터 |
| `done` | 완료 처리 | `id`(1 이상의 정수) |
| `remove` (`rm`) | 삭제 | `id`(1 이상의 정수) |
| 공통 | 저장 파일 | `--data FILE` (기본 `todos.json`) |

```python
#!/usr/bin/env python3
"""todo.py — JSON 파일 하나에 할 일을 저장하는 명령줄 할 일 관리 도구."""
import argparse
import json
import sys
from pathlib import Path

DEFAULT_DATA = Path("todos.json")


def positive_int(text: str) -> int:
    try:
        value = int(text)
    except ValueError:
        raise argparse.ArgumentTypeError(f"정수가 아닙니다: {text!r}")
    if value < 1:
        raise argparse.ArgumentTypeError(f"1 이상의 정수여야 합니다: {value}")
    return value


def load(path: Path) -> list[dict]:
    if not path.exists():
        return []
    return json.loads(path.read_text(encoding="utf-8"))


def save(path: Path, todos: list[dict]) -> None:
    path.write_text(json.dumps(todos, ensure_ascii=False, indent=2) + "\n", encoding="utf-8")


def find(todos: list[dict], todo_id: int) -> dict | None:
    for todo in todos:
        if todo["id"] == todo_id:
            return todo
    return None


def cmd_add(args: argparse.Namespace) -> int:
    todos = load(args.data)
    next_id = max((t["id"] for t in todos), default=0) + 1
    todo = {"id": next_id, "title": args.title, "priority": args.priority,
            "tags": args.tags, "done": False}
    todos.append(todo)
    save(args.data, todos)
    tag_text = ", ".join(args.tags) or "없음"
    print(f"추가: #{next_id} {args.title} (우선순위 {args.priority}, 태그 {tag_text})")
    return 0


def cmd_list(args: argparse.Namespace) -> int:
    todos = load(args.data)
    if args.tag:
        todos = [t for t in todos if args.tag in t["tags"]]
    if not args.all:
        todos = [t for t in todos if not t["done"]]
    todos.sort(key=lambda t: (t["done"], t["priority"], t["id"]))
    if not todos:
        print("표시할 할 일이 없습니다.")
        return 0
    for t in todos:
        mark = "x" if t["done"] else " "
        tag_text = f" [{', '.join(t['tags'])}]" if t["tags"] else ""
        print(f"[{mark}] #{t['id']} {t['title']} (P{t['priority']}){tag_text}")
    return 0


def cmd_done(args: argparse.Namespace) -> int:
    todos = load(args.data)
    todo = find(todos, args.id)
    if todo is None:
        print(f"오류: #{args.id} 할 일이 없습니다.", file=sys.stderr)
        return 1
    if todo["done"]:
        print(f"오류: #{args.id}는 이미 완료했습니다.", file=sys.stderr)
        return 1
    todo["done"] = True
    save(args.data, todos)
    print(f"완료: #{todo['id']} {todo['title']}")
    return 0


def cmd_remove(args: argparse.Namespace) -> int:
    todos = load(args.data)
    todo = find(todos, args.id)
    if todo is None:
        print(f"오류: #{args.id} 할 일이 없습니다.", file=sys.stderr)
        return 1
    todos.remove(todo)
    save(args.data, todos)
    print(f"삭제: #{todo['id']} {todo['title']}")
    return 0


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        prog="todo.py",
        description="JSON 파일 하나에 할 일을 저장하는 할 일 관리 도구입니다.",
        epilog="예시: todo.py --data demo.json add '우유 사기' -p 1 -t 장보기",
    )
    parser.add_argument("--data", type=Path, default=DEFAULT_DATA, metavar="FILE",
                        help="할 일을 저장할 JSON 파일 (기본: %(default)s)")
    sub = parser.add_subparsers(dest="command", required=True)

    p_add = sub.add_parser("add", help="할 일 추가", description="새 할 일을 추가합니다.")
    p_add.add_argument("title", help="할 일 내용")
    p_add.add_argument("-p", "--priority", type=int, choices=(1, 2, 3), default=2,
                       help="우선순위 1(높음)에서 3(낮음), 기본 %(default)s")
    p_add.add_argument("-t", "--tag", dest="tags", action="append", default=[], metavar="TAG",
                       help="태그 (여러 번 지정 가능)")
    p_add.set_defaults(func=cmd_add)

    p_list = sub.add_parser("list", help="할 일 목록", description="할 일 목록을 출력합니다.")
    p_list.add_argument("-a", "--all", action="store_true", help="완료한 할 일도 표시")
    p_list.add_argument("-t", "--tag", metavar="TAG", help="이 태그가 붙은 할 일만 표시")
    p_list.set_defaults(func=cmd_list)

    p_done = sub.add_parser("done", help="완료 처리", description="할 일을 완료로 표시합니다.")
    p_done.add_argument("id", type=positive_int, help="완료할 할 일 번호")
    p_done.set_defaults(func=cmd_done)

    p_remove = sub.add_parser("remove", aliases=["rm"], help="할 일 삭제",
                              description="할 일을 삭제합니다.")
    p_remove.add_argument("id", type=positive_int, help="삭제할 할 일 번호")
    p_remove.set_defaults(func=cmd_remove)
    return parser


def main(argv: list[str] | None = None) -> int:
    parser = build_parser()
    args = parser.parse_args(argv)
    return args.func(args)


if __name__ == "__main__":
    sys.exit(main())
```

### 도움말 확인

```bash
python3 todo.py -h
```

```text
usage: todo.py [-h] [--data FILE] {add,list,done,remove,rm} ...

JSON 파일 하나에 할 일을 저장하는 할 일 관리 도구입니다.

positional arguments:
  {add,list,done,remove,rm}
    add                 할 일 추가
    list                할 일 목록
    done                완료 처리
    remove (rm)         할 일 삭제

options:
  -h, --help            show this help message and exit
  --data FILE           할 일을 저장할 JSON 파일 (기본: todos.json)

예시: todo.py --data demo.json add '우유 사기' -p 1 -t 장보기
```

하위 명령 `add`의 도움말도 따로 있습니다.

```bash
python3 todo.py add -h
```

```text
usage: todo.py add [-h] [-p {1,2,3}] [-t TAG] title

새 할 일을 추가합니다.

positional arguments:
  title                 할 일 내용

options:
  -h, --help            show this help message and exit
  -p {1,2,3}, --priority {1,2,3}
                        우선순위 1(높음)에서 3(낮음), 기본 2
  -t TAG, --tag TAG     태그 (여러 번 지정 가능)
```

### 추가하고 완료하기

```bash
python3 todo.py --data demo.json add "우유 사기" -p 1 -t 장보기
python3 todo.py --data demo.json add "보고서 쓰기"
python3 todo.py --data demo.json add "은행 방문" -p 3 -t 장보기 -t 오후
python3 todo.py --data demo.json done 2
```

```text
추가: #1 우유 사기 (우선순위 1, 태그 장보기)
추가: #2 보고서 쓰기 (우선순위 2, 태그 없음)
추가: #3 은행 방문 (우선순위 3, 태그 장보기, 오후)
완료: #2 보고서 쓰기
```

`-t`를 두 번 적으면 `action="append"` 덕분에 태그가 리스트로 누적됩니다. `demo.json`이 없으면 빈 목록에서 시작하고, `-t`를 한 번도 적지 않으면 `default=[]`가 그대로 빈 리스트로 들어갑니다.

### 목록 보기와 필터

```bash
python3 todo.py --data demo.json list
echo "--- 완료 포함"
python3 todo.py --data demo.json list --all
echo "--- 태그 필터"
python3 todo.py --data demo.json list --tag 장보기
```

```text
[ ] #1 우유 사기 (P1) [장보기]
[ ] #3 은행 방문 (P3) [장보기, 오후]
--- 완료 포함
[ ] #1 우유 사기 (P1) [장보기]
[ ] #3 은행 방문 (P3) [장보기, 오후]
[x] #2 보고서 쓰기 (P2)
--- 태그 필터
[ ] #1 우유 사기 (P1) [장보기]
[ ] #3 은행 방문 (P3) [장보기, 오후]
```

기본 `list`는 완료한 항목을 숨기고, `--all`을 주면 `[x]` 표시와 함께 보여 줍니다. 우선순위가 높은 것(숫자가 작은 것)이 먼저 오도록 정렬했습니다.

### 저장된 JSON 확인

```bash
cat demo.json
```

```text
[
  {
    "id": 1,
    "title": "우유 사기",
    "priority": 1,
    "tags": [
      "장보기"
    ],
    "done": false
  },
  {
    "id": 2,
    "title": "보고서 쓰기",
    "priority": 2,
    "tags": [],
    "done": true
  },
  {
    "id": 3,
    "title": "은행 방문",
    "priority": 3,
    "tags": [
      "장보기",
      "오후"
    ],
    "done": false
  }
]
```

`json.dump(..., ensure_ascii=False, indent=2)`로 저장해 한글이 그대로 보이고 사람이 읽기 좋게 들여쓰기됩니다.

### 오류 상황과 종료 코드

애플리케이션 오류(없는 번호, 이미 완료한 항목)는 stderr에 메시지를 내고 **종료 코드 1**을 돌려줍니다. 반면 argparse가 잡는 인자 오류는 usage까지 출력하고 **종료 코드 2**로 끝납니다.

```bash
python3 todo.py --data demo.json done 99 2>&1; echo "exit=$?"
python3 todo.py --data demo.json done 2 2>&1; echo "exit=$?"
python3 todo.py --data demo.json done 0 2>&1; echo "exit=$?"
python3 todo.py 2>&1; echo "exit=$?"
```

```text
오류: #99 할 일이 없습니다.
exit=1
오류: #2는 이미 완료했습니다.
exit=1
usage: todo.py done [-h] id
todo.py done: error: argument id: 1 이상의 정수여야 합니다: 0
exit=2
usage: todo.py [-h] [--data FILE] {add,list,done,remove,rm} ...
todo.py: error: the following arguments are required: command
exit=2
```

`done 0`처럼 사용자 함수(`positive_int`)가 거부하면 하위 파서의 usage(`usage: todo.py done [-h] id`)가 출력되는 것도 볼 수 있습니다. 하위 파서가 오류를 내면 오류 메시지의 프로그램 이름도 `todo.py done`처럼 하위 명령까지 붙습니다.

### 상위 옵션 순서와 별칭

```bash
python3 todo.py --data demo.json list --data other.json 2>&1; echo "exit=$?"
python3 todo.py --data demo.json rm 3
python3 todo.py --data demo.json list --all
```

```text
usage: todo.py [-h] [--data FILE] {add,list,done,remove,rm} ...
todo.py: error: unrecognized arguments: --data other.json
exit=2
삭제: #3 은행 방문
[ ] #1 우유 사기 (P1) [장보기]
[x] #2 보고서 쓰기 (P2)
```

첫 줄은 `--data`를 하위 명령 `list` 뒤에 적어서 생긴 `unrecognized arguments: --data other.json` 오류입니다. `--data`는 하위 명령 앞에 적어야 합니다. 두 번째 실행은 `remove`의 별칭 `rm`으로 3번 항목을 지운 것입니다.

## 10. 오류 처리와 종료 코드

argparse의 기본 동작은 아래와 같습니다.

| 상황 | 출력 | 종료 코드 |
|---|---|---|
| 정상 처리 | 없음 | 0 |
| `-h` / `--help` | 도움말(stdout) | 0 |
| `--version` | 버전(stdout) | 0 |
| 인자 오류(누락·타입·선택지·모르는 옵션) | usage + 오류(stderr) | 2 |
| 애플리케이션 오류 (직접 `return 1`) | 원하는 메시지(stderr) | 1 |

### 의미 검증은 parser.error()로

"인자 형식은 맞지만 값의 조합이 잘못된" 경우는 `parse_args()` 이후에 `parser.error("메시지")`를 부르면 됩니다. usage와 메시지를 stderr에 내고 종료 코드 2로 끝납니다.

```python
#!/usr/bin/env python3
"""errors_demo.py — 의미 검증(parser.error)을 확인한다."""
import argparse


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(prog="errors_demo.py", description="번호 범위를 받아 처리합니다.")
    parser.add_argument("--start", type=int, default=1, help="시작 번호 (기본 %(default)s)")
    parser.add_argument("--end", type=int, default=10, help="끝 번호 (기본 %(default)s)")
    parser.add_argument("--dry-run", action="store_true", help="미리보기만")
    return parser


def main() -> int:
    parser = build_parser()
    args = parser.parse_args()
    if args.start > args.end:
        parser.error(f"--start({args.start})가 --end({args.end})보다 큽니다")
    print(f"처리 범위: {args.start}..{args.end} (dry-run={args.dry_run})")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

```bash
python3 errors_demo.py --start 3 --end 7
python3 errors_demo.py --start 9 --end 2 2>&1; echo "exit=$?"
```

```text
처리 범위: 3..7 (dry-run=False)
usage: errors_demo.py [-h] [--start START] [--end END] [--dry-run]
errors_demo.py: error: --start(9)가 --end(2)보다 큽니다
exit=2
```

### exit_on_error=False로 예외 받기

3.9부터 `ArgumentParser(exit_on_error=False)`를 쓰면 인자 오류 시 프로세스를 바로 끝내지 않고 `argparse.ArgumentError`를 던집니다. 라이브러리 안에서 argparse를 쓰거나, 직접 오류를 가공하고 싶을 때 유용합니다. 다만 `-h`는 여전히 `SystemExit(0)`으로 끝난다는 점에 주의하세요.

```python
import argparse

p = argparse.ArgumentParser(prog="tool.py", exit_on_error=False)
p.add_argument("--count", type=int, default=1)
for argv in (["--count", "abc"], ["--bad"]):
    try:
        print(argv, "->", p.parse_args(argv))
    except argparse.ArgumentError as e:
        print(argv, "-> ArgumentError:", e)
try:
    p.parse_args(["-h"])
except SystemExit as e:
    print("-h -> SystemExit:", e.code)
```

```text
['--count', 'abc'] -> ArgumentError: argument --count: invalid int value: 'abc'
['--bad'] -> ArgumentError: unrecognized arguments: --bad
usage: tool.py [-h] [--count COUNT]

options:
  -h, --help     show this help message and exit
  --count COUNT
-h -> SystemExit: 0
```

출력 가운데에 보이는 usage와 options 줄은 `-h`를 넘겼을 때 argparse가 도움말을 출력한 것입니다. 이처럼 `-h`는 `exit_on_error=False`여도 `SystemExit(0)`으로 끝나므로, 직접 오류만 가려내고 싶다면 `argparse.ArgumentError`와 `SystemExit`을 구분해 잡으면 됩니다.

### 모르는 인자는 parse_known_args()로 넘기기

다른 명령을 감싸는 래퍼(wrapper)를 만들 때처럼 "내가 아는 인자만 먹고 나머지는 그대로 넘기고 싶다"면 `parse_known_args()`를 씁니다. 아는 인자와 나머지 리스트를 튜플로 돌려줍니다.

```python
import argparse

p = argparse.ArgumentParser(prog="wrap.py")
p.add_argument("-v", "--verbose", action="store_true")
known, rest = p.parse_known_args(["-v", "run", "--unknown", "x", "-n", "3"])
print("known:", known)
print("rest  :", rest)
```

```text
known: Namespace(verbose=True)
rest  : ['run', '--unknown', 'x', '-n', '3']
```

### main()은 종료 코드를 돌려주게

실무에서는 `main()`이 종료 코드를 정수로 돌려주고 `if __name__ == "__main__": sys.exit(main())`으로 끝내는 패턴이 좋습니다. 이렇게 하면 `main(["list"])`처럼 리스트를 넘겨 테스트하기도 쉽고, 스크립트를 다른 코드에서 불러 쓸 때도 `SystemExit`을 만나지 않습니다.

```python
def main(argv: list[str] | None = None) -> int:
    parser = build_parser()
    args = parser.parse_args(argv)
    return args.func(args)

# 파일 맨 끝: sys.exit(main())으로 종료 코드를 그대로 넘긴다.
```

## 11. argparse 코드 테스트하기

argparse로 만든 CLI는 `parser.parse_args([...])`에 리스트를 직접 넘기면 명령줄 없이도 그대로 테스트할 수 있습니다. 오류를 기대하는 테스트에서는 `SystemExit`을 잡아 종료 코드가 2인지 확인합니다.

아래는 `todo.py`의 파서 설정과 명령 처리를 `unittest`로 확인하는 테스트입니다. `test_todo.py`를 `todo.py`와 같은 폴더에 두고 실행합니다.

```python
#!/usr/bin/env python3
"""test_todo.py — todo.py의 argparse 설정과 명령 처리를 unittest로 확인한다."""
import io
import json
import tempfile
import unittest
from contextlib import redirect_stderr, redirect_stdout
from pathlib import Path

import todo


class TodoCliTest(unittest.TestCase):
    def setUp(self):
        self.tmp = tempfile.TemporaryDirectory()
        self.data = Path(self.tmp.name) / "todos.json"

    def tearDown(self):
        self.tmp.cleanup()

    def run_cli(self, argv):
        out, err = io.StringIO(), io.StringIO()
        with redirect_stdout(out), redirect_stderr(err):
            try:
                code = todo.main(argv)
            except SystemExit as exc:  # argparse가 오류를 내면 여기로 온다
                code = exc.code
        return code, out.getvalue(), err.getvalue()

    def test_add_then_list(self):
        code, out, _ = self.run_cli(
            ["--data", str(self.data), "add", "우유 사기", "-p", "1", "-t", "장보기"])
        self.assertEqual(code, 0)
        self.assertIn("추가: #1 우유 사기 (우선순위 1, 태그 장보기)", out)

        code, out, _ = self.run_cli(["--data", str(self.data), "list"])
        self.assertEqual(code, 0)
        self.assertIn("[ ] #1 우유 사기 (P1) [장보기]", out)

        saved = json.loads(self.data.read_text(encoding="utf-8"))
        self.assertEqual(saved[0]["tags"], ["장보기"])

    def test_done_hides_item_from_default_list(self):
        self.run_cli(["--data", str(self.data), "add", "보고서 쓰기"])
        code, out, _ = self.run_cli(["--data", str(self.data), "done", "1"])
        self.assertEqual(code, 0)
        self.assertIn("완료: #1 보고서 쓰기", out)

        _, out, _ = self.run_cli(["--data", str(self.data), "list"])
        self.assertNotIn("#1", out)
        _, out, _ = self.run_cli(["--data", str(self.data), "list", "--all"])
        self.assertIn("[x] #1 보고서 쓰기", out)

    def test_missing_id_returns_1(self):
        code, _, err = self.run_cli(["--data", str(self.data), "done", "9"])
        self.assertEqual(code, 1)
        self.assertIn("오류: #9 할 일이 없습니다.", err)

    def test_invalid_priority_exits_2(self):
        # argparse 오류는 SystemExit(2)로 끝난다.
        with redirect_stderr(io.StringIO()), self.assertRaises(SystemExit) as cm:
            todo.build_parser().parse_args(["add", "우유", "-p", "9"])
        self.assertEqual(cm.exception.code, 2)

    def test_parser_returns_namespace(self):
        args = todo.build_parser().parse_args(
            ["--data", "x.json", "list", "--tag", "장보기"])
        self.assertEqual(args.command, "list")
        self.assertEqual(args.tag, "장보기")
        self.assertEqual(args.func.__name__, "cmd_list")


if __name__ == "__main__":
    unittest.main()
```

```bash
python3 -m unittest -v test_todo.py 2>&1; echo "exit=$?"
```

```text
test_add_then_list (test_todo.TodoCliTest.test_add_then_list) ... ok
test_done_hides_item_from_default_list (test_todo.TodoCliTest.test_done_hides_item_from_default_list) ... ok
test_invalid_priority_exits_2 (test_todo.TodoCliTest.test_invalid_priority_exits_2) ... ok
test_missing_id_returns_1 (test_todo.TodoCliTest.test_missing_id_returns_1) ... ok
test_parser_returns_namespace (test_todo.TodoCliTest.test_parser_returns_namespace) ... ok

----------------------------------------------------------------------
Ran 5 tests in 0.005s

OK
exit=0
```

테스트에서 확인할 만한 포인트를 정리하면 다음과 같습니다.

- 정상 입력: `parse_args([...])`가 기대한 속성(`command`, `tag`, `func`)을 만드는지
- 오류 입력: `SystemExit`이 나는지, 종료 코드가 2인지
- 직접 만든 타입 함수(`positive_int`)가 0이나 문자를 거부하는지
- `-h` 출력에 빠진 인자나 잘못된 기본값이 없는지 (`parser.format_help()` 문자열 검사)

## 12. 자주 겪는 함정과 해결법

### 함정 1. type=bool은 "false"도 True로 만든다

5장에서 본 것처럼 `bool("false")`는 `True`입니다. `type=bool` 대신 `action="store_true"`, `BooleanOptionalAction`, `store_false`를 씁니다.

### 함정 2. 긴 옵션은 앞부분만 적어도 통한다(축약)

argparse는 기본적으로 긴 옵션의 앞부분만 적어도 받아 줍니다. `--verbose`가 있는데 `--verb`라고 적어도 동작합니다. 하지만 비슷한 옵션이 둘 이상 있으면 "모호하다"며 오류를 냅니다.

```bash
python3 version_demo.py --verb
python3 version_demo.py --ver 2>&1; echo "exit=$?"
```

```text
verbose: True
usage: version_demo.py [-h] [--version] [--verbose]
version_demo.py: error: ambiguous option: --ver could match --version, --verbose
exit=2
```

축약을 아예 막고 싶으면 `ArgumentParser(allow_abbrev=False)`를 씁니다. 그러면 `--verb`도 `unrecognized arguments: --verb`로 거부됩니다.

### 함정 3. 음수와 -로 시작하는 파일 이름

`--offset -5`처럼 음수는 값으로 잘 인식됩니다. 하지만 `-data.txt`처럼 `-`로 시작하는 파일 이름은 옵션인지 값인지 argparse가 구분하지 못해 위치 인자가 빠진 것으로 처리됩니다. 이때는 `--`를 앞에 두면 그 뒤는 전부 위치 인자로 봅니다.

```python
#!/usr/bin/env python3
"""offset_demo.py — 음수 값과 -로 시작하는 파일 이름을 받는다."""
import argparse

parser = argparse.ArgumentParser(prog="offset_demo.py")
parser.add_argument("--offset", type=int, default=0)
parser.add_argument("file")
print(parser.parse_args())
```

```bash
python3 offset_demo.py --offset -5 data.txt
python3 offset_demo.py --offset=-5 data.txt
python3 offset_demo.py -- -data.txt
python3 offset_demo.py -data.txt 2>&1; echo "exit=$?"
```

```text
Namespace(offset=-5, file='data.txt')
Namespace(offset=-5, file='data.txt')
Namespace(offset=0, file='-data.txt')
usage: offset_demo.py [-h] [--offset OFFSET] file
offset_demo.py: error: the following arguments are required: file
exit=2
```

또 `-1`처럼 **숫자로 시작하는 옵션을 정의하면** argparse가 음수를 옵션으로 보게 되어 `--offset -5`가 `expected one argument`로 실패합니다. 이때는 `--offset=-5`처럼 `=`로 붙여 쓰면 됩니다.

```python
#!/usr/bin/env python3
"""negative_demo.py — -1처럼 숫자로 시작하는 옵션이 있으면 음수 처리 방식이 달라진다."""
import argparse

parser = argparse.ArgumentParser(prog="negative_demo.py")
parser.add_argument("-1", dest="oneshot", action="store_true")
parser.add_argument("--offset", type=int, default=0)
print(parser.parse_args())
```

```bash
python3 negative_demo.py -1 --offset 3
python3 negative_demo.py --offset=-5
python3 negative_demo.py --offset -5 2>&1; echo "exit=$?"
```

```text
Namespace(oneshot=True, offset=3)
Namespace(oneshot=False, offset=-5)
usage: negative_demo.py [-h] [-1] [--offset OFFSET]
negative_demo.py: error: argument --offset: expected one argument
exit=2
```

### 함정 4. 스위치 옵션에 값을 붙이면 오류

`action="store_true"`인 옵션에 `--shout=yes`처럼 값을 붙이면 오류가 납니다.

```bash
python3 greet.py Minsu --shout=yes 2>&1; echo "exit=$?"
```

```text
usage: greet.py [-h] [-c N] [--shout] name
greet.py: error: argument --shout: ignored explicit argument 'yes'
exit=2
```

### 함정 5. store_const·store_true는 값을 받지 않는다

4장의 `actions_demo.py --mode compact`처럼 값을 붙이면 그 값이 `unrecognized arguments`로 남습니다. 값을 받게 하려면 `action="store"`와 `choices`를, 고정값만 넣으려면 `action="store_const"`를 값을 붙이지 말고 씁니다.

### 함정 6. nargs="?"에 const가 없으면 None

6장에서 확인했습니다. `--color`만 적었을 때 `None`이 나온다면 `const="always"`를 추가하세요.

### 함정 7. help 문구의 %는 %%로

7장에서 확인했습니다. `ValueError: unsupported format character`가 보이면 `help` 안의 `%`를 `%%`로 바꿉니다.

### 함정 8. 하위 명령 뒤의 상위 옵션

9장의 `todo.py`에서 확인했습니다. 상위 옵션은 하위 명령 앞에 적거나, `parents=`와 `argparse.SUPPRESS` 조합(8장)을 씁니다.

### 함정 9. -h는 이미 예약되어 있다

`-h`를 다른 옵션(예: `--host`의 짧은 이름)으로 쓰려고 하면 충돌합니다. `ArgumentParser`를 만들 때 `ArgumentError`가 나고, `-h`를 쓰고 싶지 않으면 `add_help=False`를 줍니다.

```python
import argparse

try:
    p = argparse.ArgumentParser(prog="tool.py")
    p.add_argument("-h", "--host", default="localhost")
except argparse.ArgumentError as e:
    print(type(e).__name__ + ":", e)
```

```text
ArgumentError: argument -h/--host: conflicting option string: -h
```

### 함정 10. required=True가 아닌 하위 명령: func가 없다

`add_subparsers(dest="command")`만 두고 `required=True`를 빼면 하위 명령 없이도 `parse_args()`가 성공합니다. 이때 `args.command`는 `None`이고 `args.func`는 아예 없어서 `args.func(args)`가 `AttributeError`로 터집니다.

```python
import argparse

p = argparse.ArgumentParser(prog="tool.py")
p.add_argument("--verbose", action="store_true")
sub = p.add_subparsers(dest="command")
sub.add_parser("run")
args = p.parse_args([])
print("namespace:", args)
try:
    args.func(args)
except AttributeError as e:
    print(type(e).__name__ + ":", e)
```

```text
namespace: Namespace(verbose=False, command=None)
AttributeError: 'Namespace' object has no attribute 'func'
```

하위 명령이 꼭 있어야 한다면 `add_subparsers(dest="command", required=True)`로 막고, 선택이어야 한다면 `getattr(args, "func", None)`으로 확인한 뒤 도움말을 출력하게 합니다.

## 13. 알아 두면 좋은 기능: @파일로 인자 읽기

`ArgumentParser(fromfile_prefix_chars="@")`를 주면 `@args.txt`처럼 `@`로 시작하는 인자를 "파일에서 인자를 읽어라"는 뜻으로 해석합니다. 옵션이 많아 명령줄이 길어질 때 유용합니다. 파일 안에는 명령줄에 적을 토큰을 공백·줄바꿈 단위로 적으면 됩니다.

```python
#!/usr/bin/env python3
"""fromfile_demo.py — @파일에서 인자를 읽는다."""
import argparse

parser = argparse.ArgumentParser(prog="fromfile_demo.py", fromfile_prefix_chars="@")
parser.add_argument("--exclude", action="append", default=[])
parser.add_argument("files", nargs="*")
print(parser.parse_args())
```

먼저 `args.txt`에 옵션을 적어 두고 실행합니다.

```bash
printf '%s\n' '--exclude' '*.log' '--exclude' 'tmp' > args.txt
```

```bash
python3 fromfile_demo.py @args.txt report.txt
```

```text
Namespace(exclude=['*.log', 'tmp'], files=['report.txt'])
```

`@args.txt`가 `--exclude *.log --exclude tmp`로 펼쳐진 뒤 `report.txt`가 위치 인자로 들어간 것을 볼 수 있습니다.

## 14. 오류 메시지 빠른 참조

이 글에서 실제로 만난 argparse 오류 메시지를 모았습니다. 오류는 모두 stderr로 나가고 종료 코드는 2입니다.

| 상황 | 메시지 |
|---|---|
| 위치 인자 누락 | `the following arguments are required: FILE` |
| 하위 명령 누락 | `the following arguments are required: command` |
| 필수 옵션 누락 | `the following arguments are required: --out` |
| 정수 변환 실패 | `argument -c/--count: invalid int value: 'two'` |
| 실수 변환 실패 | `argument --ratio: invalid float value: 'abc'` |
| 사용자 타입 함수 거부 | `argument --workers: 1 이상의 정수여야 합니다: 0` |
| 선택지 밖의 값 | `argument --level: invalid choice: '5' (choose from 1, 2, 3)` |
| nargs 개수 불일치 | `argument --size: expected 2 arguments` |
| 값이 필요한데 없음 | `argument --offset: expected one argument` |
| 모르는 인자 | `unrecognized arguments: --data other.json` |
| 모호한 축약 | `ambiguous option: --ver could match --version, --verbose` |
| 스위치에 값 지정 | `argument --shout: ignored explicit argument 'yes'` |
| 옵션 이름 충돌 | `argument -h/--host: conflicting option string: -h` |

`usage:` 줄 다음에 `프로그램이름: error: ...`가 오는 형식이 기본입니다. 하위 파서에서 난 오류는 `todo.py done: error: ...`처럼 하위 명령 이름이 붙습니다.

## 15. 마무리 점검표

- [ ] `ArgumentParser(prog=..., description=...)`로 이름과 설명을 정했는가
- [ ] 위치 인자와 옵션을 구분하고, 옵션 이름은 긴 이름(`--dry-run`)을 하나 이상 정했는가
- [ ] 숫자·경로는 `type=int`, `type=float`, `type=Path`로 변환했는가
- [ ] 켜기/끄기 스위치는 `action="store_true"` 또는 `BooleanOptionalAction`을 썼는가 (`type=bool` 금지)
- [ ] 허용값은 `choices=`로 제한했는가
- [ ] 반복 옵션은 `action="append"`/`"count"`로 처리했는가
- [ ] 하위 명령은 `add_subparsers(dest="command", required=True)`와 `set_defaults(func=...)`로 연결했는가
- [ ] 각 인자에 `help=`와 필요한 `metavar=`를 적었는가 (`%`는 `%%`로)
- [ ] `main(argv=None) -> int`와 `sys.exit(main())` 패턴으로 종료 코드를 돌려주는가
- [ ] `-h` 출력과 오류 종료 코드 2를 테스트로 확인했는가

## 참고 자료

- [argparse — Parser for command-line options, arguments and subcommands (Python 공식 문서)](https://docs.python.org/3/library/argparse.html)
- [Argparse Tutorial (Python 공식 문서)](https://docs.python.org/3/howto/argparse.html)
