---
layout: single
title: "[python] 외부라이브러리 자동 설치"
excerpt: "스크립트가 필요한 라이브러리를 스스로 확인하고 설치하게 만드는 방법입니다. ModuleNotFoundError를 줄이는 코드와 자동 설치 시 주의할 점을 함께 정리했습니다."
classes: wide
categories: [Python]
toc: true
tags:
  - python
  - pip
  - subprocess
  - 패키지
description: "파이썬 스크립트가 실행될 때 필요한 외부 라이브러리를 스스로 확인하고 설치하도록 만드는 방법과 주의할 점을 정리했습니다."
---

## 왜 자동 설치가 필요한가

코드를 다른 사람에게 건네거나, 여러 PC에서 같은 스크립트를 돌릴 때 가장 자주 나는 오류는 `ModuleNotFoundError`입니다. "pip install 해 주세요"라고 안내하는 대신, 스크립트가 스스로 확인하고 설치하게 만들 수 있습니다.

다만 자동 설치는 편한 만큼 조심할 점이 있습니다. 뒤에서 함께 정리합니다.

## 1. 동작 원리

1. `__import__()`로 모듈을 불러 본다.
2. 성공하면 이미 설치되어 있으니 넘어간다.
3. `ImportError`가 나면 pip로 설치한다.
4. pip 자체가 오래되었으면 먼저 업그레이드한다.

## 2. 기본 예제

```python
import sys
import subprocess

# 설치가 필요한 라이브러리를 리스트에 추가
package_list = ["yt_dlp", "moviepy"]


# pip 업그레이드
def upgrade_pip():
    subprocess.call([sys.executable, "-m", "pip", "install", "--upgrade", "pip"])


# 외부 라이브러리를 설치
def install(package):
    subprocess.call([sys.executable, "-m", "pip", "install", package])


def main(package_list):
    upgrade_pip()

    for package in package_list:
        try:
            __import__(package)
            print(f"'{package}' 모듈이 설치되어 있습니다.")
        except ImportError:
            print(f"'{package}' 모듈이 설치되어 있지 않습니다.")
            print(f"'{package}' 모듈을 설치합니다.")
            install(package)


if __name__ == "__main__":
    main(package_list)
```

`sys.executable`을 쓰는 것이 중요합니다. 그냥 `"pip"`를 쓰면 현재 파이썬이 아닌 다른 파이썬에 설치될 수 있습니다. 특히 여러 버전의 파이썬이 깔린 PC에서 자주 생기는 문제입니다.

## 3. import 이름과 패키지 이름이 다를 때

가장 많이 걸리는 부분입니다. `pip install`에 쓰는 이름과 코드에서 `import`하는 이름이 다른 경우가 있습니다.

| pip 패키지 이름 | import 이름 |
| --- | --- |
| `yt-dlp` | `yt_dlp` |
| `Pillow` | `PIL` |
| `opencv-python` | `cv2` |
| `beautifulsoup4` | `bs4` |
| `scikit-learn` | `sklearn` |
| `python-dateutil` | `dateutil` |
| `SpeechRecognition` | `speech_recognition` |

이런 패키지는 `__import__`에 import 이름을, `install`에 패키지 이름을 넣어야 합니다.

```python
packages = {
    "yt_dlp": "yt-dlp",
    "PIL": "Pillow",
    "cv2": "opencv-python",
    "bs4": "beautifulsoup4",
}

for module, package in packages.items():
    try:
        __import__(module)
        print(f"{module}: 설치됨")
    except ImportError:
        print(f"{package} 설치 중...")
        subprocess.call([sys.executable, "-m", "pip", "install", package])
```

## 4. requirements.txt를 쓰는 방법

설치할 것이 여러 개라면 파일로 관리하는 편이 깔끔합니다.

```
yt-dlp
moviepy
requests
```

```python
import subprocess
import sys

subprocess.call([sys.executable, "-m", "pip", "install", "-r", "requirements.txt"])
```

또는 사용자에게 명령 한 줄만 안내하면 됩니다.

```bash
pip install -r requirements.txt
```

## 5. pip가 없는 환경

일부 리눅스 배포판은 파이썬과 pip를 따로 설치합니다.

```bash
sudo apt install python3-pip
```

가상환경을 쓰는 경우에는 `python -m venv .venv`로 만든 뒤 활성화하고 설치합니다.

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

## 6. 조심할 점

- **관리자 권한으로 설치하지 않기** — `sudo pip install`은 시스템 파이썬을 망가뜨릴 수 있습니다. 가상환경이나 `--user`를 씁니다.
- **설치 실패를 확인하지 않음** — `subprocess.call()`은 실패해도 예외를 던지지 않습니다. 반환값(0이면 성공)을 확인하거나 `check=True`를 씁니다.

```python
result = subprocess.call([sys.executable, "-m", "pip", "install", package])
if result != 0:
    print(f"{package} 설치에 실패했습니다. pip 버전과 네트워크를 확인하세요.")
```

- **매번 pip를 업그레이드함** — 실행할 때마다 업그레이드하면 느리고, 네트워크가 없으면 실패합니다. 필요할 때만 실행합니다.
- **인터넷이 없는 환경** — 사내망이나 폐쇄된 서버에서는 자동 설치가 실패합니다. 미리 wheel 파일을 받아 두고 `pip install --no-index --find-links=./wheels 패키지`로 설치합니다.
- **자동 설치를 습관으로 삼음** — 배포하는 프로그램이라면 자동 설치보다 `requirements.txt`와 설치 안내가 정석입니다. 사용자 환경을 예고 없이 바꾸지 않는 편이 좋습니다.

## 정리

- `try: __import__` → `except ImportError: pip install` 패턴이 기본입니다.
- `sys.executable -m pip`를 써서 현재 인터프리터에 설치합니다.
- import 이름과 패키지 이름이 다른 경우를 표로 관리합니다.
- 여러 개라면 `requirements.txt`가 더 낫습니다.
