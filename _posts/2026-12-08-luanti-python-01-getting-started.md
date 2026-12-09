---
layout: single
title: "[루안티 파이썬 #01] Luanti 설치하고 파이썬으로 첫 코드 실행하기"
classes: wide
toc: true
categories: [Python]
tags: [파이썬, 게임 개발, 코딩 교육, 트러블슈팅]
date: 2026-12-08 21:10:00 +0900
last_modified_at: 2026-12-09 16:18:00 +0900
lastmod: 2026-12-09 16:18:00 +0900
excerpt: "루안티와 miney를 uv로 설치해 파이썬으로 게임을 조작합니다. ContentDB가 SSL 오류로 막힐 때 GitHub ZIP으로 해결하는 법까지 정리했습니다."
---

> 🧱 **루안티(Luanti)로 배우는 파이썬**
> **1편 · 설치와 첫 코드** · [2편 변수와 자료형 →](/python/luanti-python-02-variables-chat/) · [3편 좌표와 if 조건문 →](/python/luanti-python-03-if-trap-treasure/) · [시리즈 전체 보기](/categories/#python)

안녕하세요! 오늘부터 **루안티(Luanti)와 파이썬을 연결해서 노는** 연재를 시작합니다.

파이썬을 배울 때 가장 오래 붙잡게 되는 것은 결국 **눈에 보이는 결과**입니다. 콘솔에 `Hello`만 찍히는 예제보다, 내가 쓴 세 줄이 게임 속 세상을 실제로 바꾸는 경험이 훨씬 오래 남습니다. 루안티는 그 경험을 **돈 한 푼 안 들이고** 할 수 있게 해 주는 몇 안 되는 도구입니다.

이번 1편의 목표는 단 하나입니다.

> **오늘 안에 내 컴퓨터에서 루안티를 켜고, 파이썬으로 채팅 한 줄과 시간 변경 한 번을 성공시킨다.**

코드는 세 줄이면 됩니다. 대신 설치에서 막히지 않도록, 2026년 현재 최신 방식(miney 0.7.0 + uv)을 기준으로 순서대로 정리했습니다.

이 글은 윈도우 11 PC에서 **실제로 처음부터 설치하며 겪은 일**을 그대로 담았습니다. 루안티 본체는 잘 설치됐는데 **ContentDB에서 게임을 받는 단계에서 SSL 오류**가 났고, 그 해결법(6번)까지 넣었습니다. 같은 자리에서 막히셨다면 6번만 보셔도 됩니다.

![복셀 섬 위의 캐릭터와 파이썬 뱀 일러스트](/assets/images/luanti-python/luanti-01-hero.png)

*1편의 무대: 블록으로 만든 작은 세상. 오늘 이 세상에 파이썬으로 인사를 보냅니다.*

---

## 📌 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 무엇을 만드나 | 내 PC에서 도는 복셀 게임(루안티) + 파이썬 연결 |
| 준비물 | 윈도우·맥·리눅스 PC, 인터넷(첫 설치에만), 여유 공간 약 1GB |
| 비용 | **0원** (게임·모드·파이썬 전부 무료) |
| 걸리는 시간 | 처음 설치 10~20분 (다운로드 속도에 따라 다름) |
| 쓸 명령 | `uv venv` → `uv pip install miney` → `uv run miney start` → `uv run world.py` |
| 오늘의 첫 코드 | `lt.chat.send_to_all("Hello from Python!")`, `lt.time_of_day = 0.5` |
| 이 글의 실습 환경 | 윈도우 11 · Luanti 5.18.1 · miney 0.7.0 · Python 3.12 |
| 끝낼 때 | `uv run miney stop` |

명령이 네 줄뿐이라는 게 핵심입니다. 예전처럼 게임 본체와 파이썬을 따로 내려받아 설정 파일을 고칠 필요가 없습니다.

---

## 🧱 1. 루안티(Luanti)가 뭔가요?

**루안티는 복셀(voxel) 게임을 만들기 위한 게임 엔진**입니다. 마인크래프트처럼 블록을 캐고 쌓으며 노는 3D 세상을, 누구나 무료로 만들고 고칠 수 있습니다.

| 항목 | 루안티(Luanti) |
| --- | --- |
| 정체 | 복셀 게임 엔진 + 기본 게임(Minetest Game) |
| 가격 | **무료** (광고 없음, 인앱 결제 없음) |
| 라이선스 | 엔진 LGPL 2.1+, 그래픽 CC BY-SA 3.0 |
| 계정 | **필요 없음** (오프라인 실행 가능) |
| 실행 환경 | 윈도우 · 맥 · 리눅스 |
| 최신 버전 | 5.18.1 (2026년 12월 1일 배포, 이 글의 실습 버전) |
| 확장 | Lua 모드 + ContentDB의 무료 게임·모드 수천 개 |
| 이름 유래 | 핀란드어 *luonti*(창조) + 게임에 쓰는 언어 *Lua* |

> 🕰️ **이름이 바뀐 이야기**
> 2024년 10월 13일, 'Minetest'가 **루안티(Luanti)** 로 이름을 바꿨습니다. "마인크래프트 클론"이라는 이미지에서 벗어나, 복셀 게임 전반을 만드는 플랫폼임을 알리기 위해서였습니다. 그래서 예전 글·강좌에는 여전히 Minetest라는 이름이 많이 보입니다. **같은 프로그램**입니다.

### 마인크래프트와 무엇이 다른가요?

파이썬 교육용으로 많이 쓰는 마인크래프트 에듀케이션과 비교해 봤습니다.

| 구분 | 루안티 + miney | 마인크래프트 에듀케이션 |
| --- | --- | --- |
| 가격 | 무료 | 유료(학교·개인 라이선스) |
| 설치 | 명령 네 줄 | 스토어 설치 + 계정 + 코드 연결 프로그램 |
| 파이썬 연결 | `pip install miney` 후 바로 접속 | Code Connection / MakeCode 등 별도 도구 |
| 실행 환경 | 윈도우·맥·리눅스 | 주로 윈도우·아이패드 |
| 결과 확인 | 코드 실행 즉시 게임 화면에 반영 | 동일 |
| 확장 | 모드·게임을 직접 만들 수 있음 | 제한적 |

집에서 아이와 함께, 또는 회사 점심시간에 가볍게 시작하기에는 루안티 쪽이 문턱이 확실히 낮습니다. 참고로 마인크래프트 에듀케이션으로 파이썬을 다루는 연재는 따로 정리해 두었습니다. ([마인크래프트 파이썬 #01](/python/mc-python-01-say-first-command/))

### 용어 정리 (이것만 알면 됩니다)

| 이름 | 정체 | 한 줄 설명 |
| --- | --- | --- |
| **루안티(Luanti)** | 게임 엔진 | 블록 세상이 돌아가는 무대 |
| **Minetest Game** | 기본 게임 | 루안티 위에서 돌아가는 '평범한 블록 세상' |
| **노드(node)** | 블록 | 루안티는 블록을 노드라고 부릅니다. 1×1×1m |
| **miney** | 파이썬 라이브러리 | 파이썬에서 루안티를 조종하는 통로 |
| **uv** | 파이썬 도구 | 파이썬·라이브러리·가상환경을 한 번에 관리 |
| **.venv** | 가상환경 폴더 | 이 프로젝트 전용 파이썬. 다른 프로젝트를 망치지 않음 |

---

## 🔄 2. 2026년에는 설치 방법이 완전히 달라졌습니다

이 블로그에도 2024년에 쓴 [Minetest + 파이썬 입문 1편](/python/minetest-1/), [2편](/python/minetest-2/)이 있습니다. 그 글은 **런처와 `miney.Minetest()`를 쓰던 시절**의 방식이라, 지금 그대로 따라 하면 중간에 막힙니다(0.7.0에는 `miney.Minetest`가 아예 없습니다). 무엇이 달라졌는지 먼저 짚고 가겠습니다.

| 구분 | 2024년 방식 (옛 글) | 2026년 현재 (miney 0.7.0) |
| --- | --- | --- |
| 게임 내려받기 | 배포 zip을 직접 받아 압축 해제 | `uv run miney start`가 알아서 다운로드 |
| 실행 | `Miney_launcher.exe` 더블클릭 | 터미널에서 `uv run miney start` |
| 파이썬 설치 | 배포판에 포함된 파이썬 사용 | `uv`가 필요하면 자동으로 받아옴 |
| 연결 방식 | `mineysocket` 커스텀 빌드 | 루안티 프로토콜로 직접 접속 (0.5부터 제거) |
| 코드 첫 줄 | `miney.Minetest()` (당시 이름) | `miney.Luanti()` |
| 파이썬 최소 버전 | 3.6 | **3.10** |

정리하면 **"다운로드해서 런처 누르기"에서 "명령 네 줄"로** 바뀌었습니다. 오히려 훨씬 쉬워졌습니다. 옛 글은 당시 환경을 기억하는 용도로만 봐 주세요.

### 왜 uv를 쓰나요?

파이썬 입문자가 첫날 좌절하는 지점은 대부분 코드가 아니라 **설치**입니다. `uv`는 그 지점을 없애 줍니다.

- **파이썬이 없어도 됩니다.** `uv`가 사용자 폴더에 알아서 받아옵니다. 관리자 권한도 필요 없습니다.
- **`externally-managed-environment` 오류가 없습니다.** 최신 리눅스·맥(Homebrew)에서 `pip install`이 막히는 문제를 피해 갑니다.
- **가상환경을 켜고 끌 필요가 없습니다.** `uv run`이 알아서 `.venv`를 찾습니다.

> 💡 이미 파이썬을 잘 쓰신다면 uv 없이 `python -m venv .venv` + `pip install miney`로도 됩니다. 그 경우 이 글의 `uv run`을 전부 `python`으로 바꿔 읽으시면 됩니다.

---

## 🧰 3. 1단계 — uv 설치하기

터미널(윈도우는 PowerShell)을 열고 아래 한 줄을 붙여 넣습니다.

**윈도우 (PowerShell)**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**리눅스 · 맥 (터미널)**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

> ⚠️ **설치가 끝나면 창을 반드시 닫고 새로 여세요.**
> 설치 프로그램이 `uv`를 PATH에 추가하지만, 이미 열려 있던 창은 그 변경을 모릅니다. 새 창에서 아래를 쳐서 버전이 나오면 성공입니다.

```bash
uv --version
```

```text
uv 0.9.x (예시)
```

버전 숫자는 시점에 따라 다릅니다. **숫자가 보이면 통과**입니다. 여기서 `command not found`나 `'uv'은(는) 내부 또는 외부 명령...`이 나오면, 99%는 창을 새로 열지 않은 경우입니다. (11번 항목에 증상별 해결법을 모아 두었습니다.)

---

## 📁 4. 2단계 — 작업 폴더와 가상환경 만들기

이제 코드를 담을 폴더를 만들고, 그 안에 miney를 설치합니다.

```bash
mkdir miney-world
cd miney-world
uv venv
uv pip install miney
```

| 명령 | 하는 일 |
| --- | --- |
| `mkdir miney-world` | 코드 폴더 생성 (이름은 자유) |
| `cd miney-world` | 폴더로 이동 |
| `uv venv` | `.venv` 가상환경 생성. 파이썬이 없으면 이때 자동으로 받아옵니다 |
| `uv pip install miney` | miney 설치 (서버에 넣을 모드 파일도 패키지에 들어 있습니다) |
| `uv pip show miney` | 설치된 miney 버전과 위치 확인 |

설치가 끝나면 폴더 구조는 이렇게 됩니다.

```text
miney-world/
├── .venv/      ← 이 프로젝트 전용 파이썬과 miney
└── (앞으로 world.py를 여기에 만듭니다)
```

> 💡 **경로에 한글이 들어가도 되나요?** 요즘은 대부분 문제없지만, 예전 습관대로 `C:\miney-world`처럼 **영문 경로**에 두면 돌발 변수를 줄일 수 있습니다.

---

## 🌍 5. 3단계 — 루안티 실행하기

이제 한 줄로 게임까지 준비됩니다.

```bash
uv run miney start
```

**첫 실행에서만** 어떤 게임으로 세계를 만들지 물어봅니다. **`1`을 누르거나 그냥 Enter**를 치면 됩니다. (Minetest Game — 이 글의 모든 예제가 이 게임 기준입니다.)

```text
Which game should your world use?

1) Minetest Game
2) VoxeLibre (mineclone2)

Enter 1 or 2 [1]:
```

`2`는 마인크래프트와 비슷한 VoxeLibre입니다. 다만 **블록 이름이 다릅니다**(`mcl_core:dirt` 식). 이 글의 예제는 전부 Minetest Game 기준이므로, 처음에는 `1`로 시작하세요. 나중에 바꾸려면 `uv run miney start --game mineclone2`처럼 게임을 지정해 실행하면 됩니다.

| 게임 | 특징 | 이 글에서 |
| --- | --- | --- |
| Minetest Game | 단순한 블록 세계, 문서 예제가 모두 이 게임 기준 | 기본(1번), 예제 그대로 실행 |
| VoxeLibre (mineclone2) | 몬스터·배고픔·제작 등 마인크래프트에 가까운 요소 | 블록 이름이 달라 예제 수정 필요 |

그다음은 알아서 진행됩니다. 이 PC에서 실제로 나온 로그는 이렇습니다.

```text
No Luanti found. Downloading it into C:\Users\<사용자명>\Luanti...
Luanti 5.18.1 is ready.
Downloading Minetest Game from ContentDB...
Environment ready in .miney.
Started Luanti server for 'minetest_game' on port 30000.
Opened your client as 'miney'.
Your world is open. The server keeps running in the background,
so closing the game window does not stop it.
Stop it when you are done: uv run miney stop
```

*(버전 숫자와 문구는 시점에 따라 조금 다를 수 있습니다. 경로의 `<사용자명>`은 각자 PC의 윈도우 계정 이름입니다.)*

> ⚠️ **여기서 `Could not reach https://content.luanti.org/...` 같은 SSL 오류가 나온다면** 바로 아래 6번으로 가세요. 루안티와 파이썬 환경은 이미 정상이고, 게임 하나만 못 받은 상태입니다.

중요한 점 세 가지입니다.

1. **루안티는 `~/Luanti` 폴더에 한 번만 받습니다.** 다른 프로젝트를 만들어도 다시 받지 않습니다.
2. **세계(월드)는 지금 만든 `miney-world/.miney` 안에 생깁니다.** 이 폴더를 지우면 세계도 사라집니다.
3. **서버는 백그라운드에서 계속 돕니다.** 게임 창을 닫아도 서버는 살아 있습니다. 그래서 파이썬이 접속할 수 있습니다.

### 게임 조작 키 (기본값)

| 키 | 기능 |
| --- | --- |
| `W` `A` `S` `D` | 이동 |
| `Space` | 점프 |
| `Shift` | 웅크리기 |
| 마우스 왼쪽 | 블록 캐기(부수기) |
| 마우스 오른쪽 | 블록 놓기 · 상자 같은 것 사용 |
| `I` | 인벤토리(가방) |
| `T` | 채팅창 열기 |
| `F5` | 좌표·디버그 정보 표시 |
| `F2` | 채팅 기록 보이기/숨기기 |
| `F10` | 콘솔 열기 |
| `F11` | 전체 화면 전환 |
| `Esc` | 메뉴, 게임 나가기 |

> 💡 인벤토리는 마인크래프트의 `E`가 아니라 **`I`** 입니다. 루안티에서 `E`는 Aux1(달리기 보조) 키라서, `E`를 눌러도 가방이 안 열립니다. 이 글의 예제에서 `F5`로 좌표를 눈으로 확인하는 습관을 들이면 좋습니다.

### 기억해 둘 miney 명령

| 명령 | 하는 일 |
| --- | --- |
| `uv run miney start` | 서버 시작 + 게임 창 열기 |
| `uv run miney stop` | 서버 정지 + 창 닫기 |
| `uv run miney status` | 설치·실행 상태 확인 |
| `uv run miney check` | 파이썬↔루안티 연결 진단 (문제가 생기면 1순위) |
| `uv run miney logs -f` | 서버 로그 실시간 보기 |
| `uv run miney upgrade` | miney·루안티 업데이트 |
| `uv run miney start --game minetest_game` | 게임을 지정해서 실행 |
| `uv run miney start --help` | 실행 명령의 전체 옵션 보기 |

### 게임 창과 코드 창을 나란히 두기

루안티를 실행하면 **마우스 포인터가 게임 창 안에 고정**됩니다. 코드를 고치려면 `Esc`로 메뉴를 여는 게 아니라, 창 전환으로 빠져나오면 됩니다.

```text
Alt + Tab          # VS Code ↔ 루안티 전환
```

코드를 실행하면서 결과를 바로 보려면 두 창을 좌우로 붙여 두는 게 편합니다.

```text
┌─────────────────┬─────────────────┐
│    VS Code      │     Luanti      │
│  world.py       │   게임 화면      │
│  실행 터미널     │   실행 결과      │
└─────────────────┴─────────────────┘
```

1. 루안티에서 `F11`을 눌러 창 모드로 바꿉니다.
2. VS Code 창을 선택하고 `Windows` + `←` 로 왼쪽에 붙입니다.
3. 루안티 창에서 `Windows` + `→` 로 오른쪽에 붙입니다.

> 💡 **다른 창으로 넘어가면 게임이 멈추나요?**
> 루안티는 기본적으로 포커스를 잃으면 일시정지 메뉴를 띄웁니다. 설정에서 `Pause on lost window focus`를 검색해 끄면, 코드를 고치는 동안에도 세계가 계속 돌아갑니다. 설정 파일을 직접 고친다면 아래 세 줄이면 됩니다.
>
> ```ini
> fullscreen = false
> pause_on_lost_focus = false
> fps_max_unfocused = 30
> ```
>
> `fps_max_unfocused`는 창이 뒤에 있을 때의 최대 FPS입니다. 기본값이 낮게 잡혀 있어서, 값을 올려 두면 코드 실행 결과가 더 부드럽게 보입니다.

---

## ⚠️ 6. ContentDB에서 게임을 못 받을 때 — SSL 오류 해결

설치가 한 번에 끝나는 경우가 대부분이지만, **실제 윈도우 11 PC에서 첫 설치 중에 막혔던 지점**이 있어 그대로 적어 둡니다. 게임을 고르고 나서 이런 메시지가 나왔습니다.

```text
PS C:\Users\<사용자명>\miney-world> uv run miney start

Which game should your world use?

Enter 1 or 2 [1]: 1

No Luanti found. Downloading it into C:\Users\<사용자명>\Luanti...
Luanti 5.18.1 is ready.

Downloading Minetest Game from ContentDB...

Could not reach https://content.luanti.org/packages/Luanti/minetest_game/download/:

<urlopen error [SSL: UNEXPECTED_EOF_WHILE_READING]
EOF occurred in violation of protocol (_ssl.c:1082)>
```

**중요한 것은 앞부분입니다.** `Luanti 5.18.1 is ready.` — 루안티 본체와 파이썬 환경은 이미 정상으로 설치됐습니다. 못 받은 것은 **게임(Minetest Game) 하나뿐**입니다. 그러니 uv·파이썬·miney를 지우고 처음부터 다시 설치할 필요가 전혀 없습니다.

### 6-1. 왜 나는 오류인가요

`SSL: UNEXPECTED_EOF_WHILE_READING`은 HTTPS로 파일을 받는 도중 **연결이 예기치 않게 끊겼다**는 뜻입니다. 원인으로 생각해 볼 수 있는 것은 이 정도입니다.

- 학교·회사 네트워크의 방화벽이나 보안 장비가 큰 파일 다운로드를 끊는 경우
- 프록시 서버, 백신의 SSL 검사 기능과 SSL 통신이 부딪치는 경우
- ContentDB 쪽 또는 다운로드 경로의 일시적 장애

이 환경에서 정확히 어느 장비가 연결을 끊었는지까지는 확인하지 못했습니다. 다만 **받는 경로를 바꾸면 해결된다**는 것은 확인했습니다.

> ⚠️ **절대 하지 마세요**
> `verify=False`, `--trusted-host`, "SSL 인증서 검증 무시" 같은 우회입니다. 원인은 그대로인데 보안만 약해집니다. 아래처럼 공식 GitHub 저장소에서 받는 것이 정답입니다.

### 6-2. 해결 — GitHub ZIP을 `games` 폴더에 직접 넣기 (권장)

**① Minetest Game ZIP 받기**

[minetest_game GitHub 저장소](https://github.com/luanti-org/minetest_game)에 접속해 `Code` → `Download ZIP`을 누릅니다. 바로 받으려면 [이 링크(minetest_game master ZIP)](https://github.com/luanti-org/minetest_game/archive/refs/heads/master.zip)를 쓰면 됩니다. 파일 이름은 `minetest_game-master.zip`입니다.

**② 압축을 풀고 폴더 이름 바꾸기**

압축을 풀면 `minetest_game-master` 폴더가 생깁니다. 이름을 `minetest_game`으로 바꿉니다.

**③ Luanti 폴더의 `games` 안에 넣기**

윈도우 탐색기 주소창에 `%USERPROFILE%\Luanti`를 입력합니다(예: `C:\Users\<사용자명>\Luanti`). 안에 `games` 폴더가 있으면 그 안에, 없으면 `games` 폴더를 만들어 그 안에 `minetest_game` 폴더를 넣습니다.

![올바른 game.conf 위치와 폴더가 한 겹 더 들어간 경우 비교](/assets/images/luanti-python/luanti-01-games-folder.png)

*핵심은 폴더 이름이 아니라 `game.conf`의 위치입니다. 압축을 두 번 풀어 폴더가 겹치면 게임이 설치되지 않은 것으로 보입니다.*

**④ 제대로 들어갔는지 확인**

PowerShell에서 확인합니다.

```powershell
Test-Path "$HOME\Luanti\games\minetest_game\game.conf"
```

```text
True
```

`True`가 나오면 정상입니다. `False`라면 `game.conf`가 한 겹 더 깊은 폴더에 들어가 있는 경우가 대부분입니다.

**⑤ 다시 실행**

```powershell
cd "$HOME\miney-world"
uv run miney start --game minetest_game
```

이미 설치된 게임은 다시 내려받지 않으므로 ContentDB를 거치지 않습니다. 실제로 이 방법으로 다운로드 오류를 해결했습니다. 한 번 맞춰 두면 그다음부터는 `uv run miney start`만 치면 됩니다.

### 6-3. PowerShell 명령으로 한 번에 설치하기

탐색기로 받고 압축을 푸는 것이 번거롭다면, 아래를 그대로 붙여 넣어도 됩니다. 이미 설치되어 있으면 아무것도 건드리지 않습니다.

```powershell
$games = "$HOME\Luanti\games"
$conf  = "$games\minetest_game\game.conf"

if (Test-Path $conf) {
    "이미 설치되어 있습니다: $conf"
} else {
    $zip = "$env:TEMP\minetest_game.zip"
    New-Item -ItemType Directory -Force $games | Out-Null

    Invoke-WebRequest `
      -Uri "https://github.com/luanti-org/minetest_game/archive/refs/heads/master.zip" `
      -OutFile $zip
    Expand-Archive -Path $zip -DestinationPath $games -Force
    Rename-Item "$games\minetest_game-master" -NewName "minetest_game"

    Test-Path $conf
}
```

마지막 결과가 `True`라면 바로 실행합니다.

```powershell
uv run miney start --game minetest_game
```

> ⚠️ 이미 `minetest_game` 폴더가 있는데 위 스크립트가 아닌 방법으로 이름을 바꾸려 하면 "이미 같은 이름의 항목이 있습니다" 오류가 납니다. 기존 폴더를 먼저 확인하세요. 위 스크립트는 `game.conf`가 있으면 그냥 건너뜁니다.

---

## 🐍 7. 4단계 — 첫 파이썬 코드

`miney-world` 폴더 안에 `world.py` 파일을 만들고 아래를 그대로 적습니다. (메모장, VS Code, 아무 편집기나 좋습니다.)

```python
import miney

lt = miney.Luanti()

lt.chat.send_to_all("Hello from Python!")
lt.time_of_day = 0.5
```

실행은 이렇게 합니다.

```bash
uv run world.py
```

`uv run python world.py`처럼 파이썬을 명시해도 됩니다. 중요한 것은 **`python world.py`로 직접 실행하지 않는 것**입니다(이유는 11번 항목에).

게임 화면을 보세요. **채팅창에 `Hello from Python!`이 떠 있고, 하늘이 정오로 바뀌었을 겁니다.** (`T`를 눌러 채팅 기록을 확인할 수 있습니다.)

> ⚠️ **처음 연결할 때 `Access denied`가 길게 나온다면** 놀라지 마세요. 처음 한 번 플레이어를 자동 등록하는 과정에서 나오는 정상 메시지입니다. 로그의 마지막이 `Successfully registered and connected as new user 'miney'.`인지 확인하세요. 전문과 대처법은 11번 항목에 있습니다.

### 한 줄씩 뜯어보기

| 코드 | 의미 |
| --- | --- |
| `import miney` | miney 라이브러리를 불러옵니다 |
| `lt = miney.Luanti()` | 실행 중인 루안티에 접속하고, 그 연결을 `lt`라는 변수에 담습니다 |
| `lt.chat.send_to_all("...")` | 서버의 모든 플레이어에게 채팅을 보냅니다 |
| `lt.time_of_day = 0.5` | 게임 속 시각을 정오로 바꿉니다 |

`lt`는 그냥 변수 이름입니다. **L**uan**t**i의 줄임말로 관례처럼 쓰는 것뿐이고, `world = miney.Luanti()`라고 해도 똑같이 동작합니다.

> 💡 **세계가 꺼져 있어도 괜찮습니다.**
> `miney.Luanti()`는 실행 중인 세계가 없으면 **알아서 하나 켜고 접속**합니다. 다만 먼저 `uv run miney start`로 창을 띄워 두면, 내 코드가 세상을 바꾸는 장면을 눈으로 볼 수 있어 훨씬 재미있습니다.

### 게임 속 시간표

`time_of_day`는 **하루를 1로 본 비율**입니다. 0.0과 1.0은 같은 자정입니다.

| 값 | 게임 속 시각 | 분위기 |
| --- | --- | --- |
| `0.0` | 자정 (00:00) | 캄캄한 밤 |
| `0.25` | 아침 (06:00) | 해 뜨는 시간 |
| `0.5` | 정오 (12:00) | 가장 밝음 |
| `0.75` | 저녁 (18:00) | 노을 |
| `1.0` | 다음 날 자정 | 0.0과 같음 |

해가 지는 장면을 보고 싶다면 이렇게 해 보세요.

```python
import time
import miney

lt = miney.Luanti()

for i in range(20):
    lt.time_of_day = 0.65 + i * 0.015
    time.sleep(0.5)
```

---

## 🧭 8. 좌표와 블록 확인하기

시간과 채팅만으로는 2% 부족합니다. 게임이니까 **블록**을 다뤄 봐야죠. 여기서 필요한 개념이 **좌표**와 **노드**입니다.

- **x**는 동쪽, **y**는 위, **z**는 북쪽입니다. 1 단위가 대략 1미터입니다.
- 좌표는 `Point(x, y, z)` 객체로 다룹니다. 소수점 없는 정수는 **블록의 중심**입니다.

> ⚠️ 플레이어의 `position`은 소수(float)로 나옵니다(예: `y=6.7`). 그대로 넘겨도 엔진이 내림 처리하지만, 처음에는 `floor()`로 **정수로 맞춰 두면** 결과를 예상하기 쉬워집니다. 여기서 `round()`를 쓰면 반올림 때문에 한 칸 위 블록을 집게 될 수 있으니 `floor()`를 쓰세요.

아래는 **내 위치를 출력하고, 발밑 블록 이름을 확인한 뒤, 옆에 돌 하나를 놓는** 예제입니다.

```python
from math import floor

import miney
from miney import Node, Point

lt = miney.Luanti()

pos = lt.players.miney.position
print("내 위치:", pos)

x, y, z = floor(pos.x), floor(pos.y), floor(pos.z)

below = lt.nodes.get(Point(x, y - 1, z))
print("발밑 블록:", below.name)

lt.nodes.set(Node(x + 2, y, z, name="default:stone"))
print("옆 블록:", lt.nodes.get(Point(x + 2, y, z)).name)
```

실행 결과는 이런 식입니다.

```text
내 위치: <Luanti Point(x=-145.0, y=6.0, z=-243.0)>
발밑 블록: default:dirt_with_grass
옆 블록: default:stone
```

*(좌표와 블록 이름은 세계마다 다릅니다. 풀밭 위면 `default:dirt_with_grass`, 모래 위면 `default:sand`, 돌 위면 `default:stone`이 나옵니다.)*

| 코드 | 의미 |
| --- | --- |
| `lt.players.miney.position` | 기본 플레이어(`miney`)의 좌표를 `Point`로 가져옵니다 |
| `lt.nodes.get(Point(...))` | 그 좌표의 블록을 `Node` 객체로 읽습니다 (`.name`에 종류) |
| `lt.nodes.set(Node(...))` | 블록을 놓습니다 (`Node`에는 x·y·z와 `name`이 필요) |

> ⚠️ **miney 0.7.0의 변경점**: `lt.nodes.set()`에 블록 **이름 문자열만** 넘기거나, `Point`가 섞인 리스트를 넘기면 예전에는 조용히 아무 일도 안 했지만 **지금은 `TypeError`가 납니다.** 반드시 `Node(x, y, z, name="...")` 형태로 넘기세요. 에러가 나는 편이 오히려 낫습니다. "되는 것처럼 보였는데 안 되는 코드"가 사라졌으니까요.

> 💡 **블록 이름 찾기**
> 기본 게임의 블록 이름은 `default:stone`, `default:dirt`, `default:glass`처럼 `게임:이름` 꼴입니다.
> 터미널에서 `uv run python`을 실행한 뒤 `lt.nodes.names.`까지 치고 **Tab**을 누르면 쓸 수 있는 이름이 자동완성됩니다. 대화형 셸에서 `lt.players.`+Tab처럼 탐색하는 재미도 있습니다.

Minetest Game에서 자주 쓰는 블록 이름만 모아 두었습니다.

| 블록 이름 | 무엇 |
| --- | --- |
| `default:stone` | 돌 |
| `default:dirt` | 흙 |
| `default:dirt_with_grass` | 잔디 블록 |
| `default:wood` | 나무 판자 |
| `default:glass` | 유리 |
| `default:brick` | 벽돌 |
| `default:sand` | 모래 |
| `air` | 공기 (부순 자리처럼 비어 있는 칸) |

> 🧱 **많은 블록을 한 번에**
> 0.7.0에는 `lt.nodes.fill(시작점, 끝점, "이름")`도 추가되었습니다. 벽·바닥처럼 같은 블록을 넓게 깔 때 압도적으로 빠릅니다(초당 약 470만 블록). 상자·문처럼 **동작하는 블록**은 `set()`을 써야 한다는 차이가 있습니다. 자세한 활용은 3편에서 직접 써 보겠습니다.

### 대화형 셸에서 직접 만져 보기

파일을 저장하지 않고 **한 줄씩 실험**하는 방법도 있습니다. miney는 이 대화형 사용을 염두에 두고 만들어져서, Tab 자동완성이 특히 편합니다.

```bash
uv run python
```

```python
>>> import miney
>>> lt = miney.Luanti()
>>> lt
<Luanti server "127.0.0.1:30000">
>>> lt.players.miney.position
<Luanti Point(x=-145.0, y=6.0, z=-243.0)>
>>> lt.nodes.names.default.stone     # 블록 이름 자동완성
'default:stone'
```

`lt.players.`까지 치고 Tab을 누르면 접속 중인 플레이어 목록이, `lt.nodes.names.`에서 Tab을 누르면 쓸 수 있는 블록 이름이 쏟아집니다. **"이런 블록이 있었어?"** 하는 발견이 코딩 공부의 재미입니다. 나올 때는 `exit()`를 칩니다.

---

## ⏹️ 9. 끝낼 때 — 서버 정지

파이썬 실행이 끝나도 **서버는 계속 돌고 있습니다.** 게임 창을 닫았다고 꺼진 게 아닙니다. 다음에 켤 때까지 자원을 잡고 있으니, 작업이 끝나면 정리해 주세요.

```bash
uv run miney stop
```

다시 시작할 때는 `uv run miney start` 한 줄이면 됩니다. 두 번째부터는 다운로드 없이 바로 열립니다.

---

## 🩺 10. 뭔가 이상할 때 — `miney check`

"코드는 맞는 것 같은데 안 된다" 싶으면 이 명령부터 치세요. 파이썬과 루안티 사이의 **모든 층을 하나씩 점검**하고, 어디가 끊겼는지 알려 줍니다.

```bash
uv run miney check
```

```text
✅ Miney       0.7.0 on Python 3.12.x
✅ Luanti      5.18.1 (bundled)
✅ World       'minetest_game' (Minetest Game)
✅ Miney mod   installed and up to date
✅ Server      running on port 30000
✅ Connection  talking to Luanti 5.18.1
✅ Privilege   'miney' has the 'miney' privilege
✅ Content     412 node types, 34 tool types

Everything is ready. Your Python scripts can drive this world.
```

각 줄은 위 줄 위에 쌓인 층입니다. 예를 들어 `❌ Server not running`이면 서버만 안 켜진 것이고, `❌ Miney mod`이면 모드 버전이 안 맞는 것입니다. 필요하면 고치는 명령을 알려 주고 **실행 전에 물어봅니다.**

---

## ⚠️ 11. 초보자가 가장 많이 겪는 오류 12가지

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `uv: command not found` / `'uv'은(는) 내부 또는 외부 명령…` | 설치 후 터미널을 새로 열지 않음 | 창을 닫고 새로 열기 → `uv --version` 확인 |
| `ModuleNotFoundError: No module named 'miney'` | `python world.py`로 실행 | **`uv run world.py`** 로 실행 |
| 윈도우에서 `python`을 치면 Microsoft Store가 열림 | 윈도우의 가짜 `python.exe` | 그냥 `uv run`을 쓰세요. uv가 받은 파이썬을 직접 찾아 씁니다 |
| `error: externally-managed-environment` | 시스템 파이썬에 직접 설치 | `uv venv` + `uv pip install miney` (또는 uv 사용) |
| 첫 실행에서 게임을 고르라고 멈춤 | 최초 1회 질문 | `1` 또는 Enter (Minetest Game) |
| `SSL: UNEXPECTED_EOF_WHILE_READING` / `Could not reach https://content.luanti.org/...` | ContentDB 다운로드 중 연결이 끊김 | 6번: GitHub ZIP을 `games` 폴더에 직접 넣기 |
| 게임이 설치되지 않았다고 나옴 | `game.conf`가 한 겹 더 깊은 폴더에 있음 | 6번: `Luanti\games\minetest_game\game.conf` 위치 맞추기 |
| `Access denied` 긴 메시지 | 첫 접속 때 플레이어 자동 등록 | 마지막 줄 `Successfully registered…` 확인 → `uv run miney check` |
| `miney check`에서 `Privilege` 줄만 ❌ | `miney` 권한이 없음 | 게임 채팅에서 `/grant miney miney` |
| `The Miney mod on the server has to be updated` | 파이썬 쪽만 업데이트되어 모드 버전 불일치 | 세계를 `uv run miney stop`으로 끄고 `uv run miney upgrade` |
| `TypeError` — `nodes.set()` | 블록 이름 문자열만, 또는 `Point` 섞인 리스트를 넘김 (0.7.0 변경) | `Node(x, y, z, name="default:stone")` 형태로 |
| 코드는 도는데 게임에 아무 변화가 없음 | 다른 세계·다른 포트에 접속, 또는 게임 창이 뒤에 있음 | `uv run miney check`로 확인, 6번의 창 배치 설정도 확인 |

몇 가지는 조금 더 설명하겠습니다.

### ① `uv`가 인식되지 않는다

설치 직후 **같은 창**에서 명령을 치면 100% 이 오류가 납니다. 설치 프로그램은 PATH를 바꾸지만, 실행 중인 창은 시작할 때의 PATH를 계속 기억하기 때문입니다. **창을 닫고 새로 여는 것**이 유일한 해결책입니다. (VS Code 터미널이라면 VS Code 자체를 한 번 껐다 켜야 할 수 있습니다.)

### ② `ModuleNotFoundError: No module named 'miney'`

miney는 `.venv` 안에 설치되어 있습니다. **`uv run`만이 그 폴더를 압니다.** `python world.py`로 실행하면 컴퓨터의 다른 파이썬이 돌아가고, 그 파이썬은 miney를 본 적이 없습니다.

```bash
python world.py      # ❌ ModuleNotFoundError
uv run world.py      # ✅
```

### ③ 모드 버전 불일치

miney는 **파이썬 라이브러리**와 **서버에 설치되는 Lua 모드**, 두 부품으로 나뉘어 있고 버전이 같아야 합니다. `pip install -U miney`로 파이썬 쪽만 올리면 이 오류가 납니다. 세계를 끄고 `uv run miney upgrade`를 실행하면 둘 다 맞춰집니다. (남의 서버에 붙는 경우라면 그 서버 관리자가 ContentDB에서 모드를 갱신해야 합니다.)

### ④ 첫 접속에서 `Access denied`가 길게 나온다

설치를 마치고 파이썬으로 처음 연결할 때, 실제로 이런 메시지가 나왔습니다.

```text
Access denied: Your client sent something the server didn't expect.

Try reconnecting and register your player name!

Login failed for user 'miney'.
The server suggests registration.
Attempting to register as a new user.

Successfully registered and connected as new user 'miney'.

This new user might not have the required 'miney' privilege.
```

`Access denied`로 시작해서 무섭게 길지만, **마지막 줄까지 읽는 게 중요합니다.**

- `Login failed for user 'miney'.` → 아직 등록된 적 없는 플레이어라 한 번 실패한 것
- `Successfully registered and connected as new user 'miney'.` → **새 플레이어로 등록하고 접속까지 성공**

즉 처음 한 번만 나오는 정상 절차입니다. 이 메시지만 보고 프로그램을 다시 설치할 필요는 없습니다. 다만 마지막 문장이 사실일 수 있으니 `uv run miney check`로 `Privilege` 줄을 확인하세요. ❌라면 게임에서 `T`를 눌러 `/grant miney miney`를 입력하면 됩니다. 앞의 `miney`는 플레이어 이름, 뒤의 `miney`는 권한 이름입니다.

### ⑤ 수동으로 게임을 넣었는데도 "게임이 없다"고 한다

6번 방법을 따라 했는데도 안 된다면, 십중팔구 압축을 두 번 풀어 `minetest_game` 안에 `minetest_game-master`가 또 들어가 있는 경우입니다. `Test-Path "$HOME\Luanti\games\minetest_game\game.conf"`가 `True`인지 다시 확인하세요. `False`라면 안쪽 폴더의 내용을 한 칸 위로 옮기면 됩니다.

---

## ✅ 12. 오늘 한 일 정리

- [x] `uv` 설치하고 **새 터미널**에서 버전 확인
- [x] `miney-world` 폴더 + `.venv` + miney 설치
- [x] `uv run miney start`로 루안티·Minetest Game·miney 모드까지 한 번에 준비
- [x] 게임 창과 코드 창을 나란히 두고, 다른 창을 봐도 안 멈추게 설정
- [x] `world.py`에서 채팅 보내고 시간 바꾸기
- [x] 좌표 읽고, 발밑 블록 확인하고, 블록 하나 놓기
- [x] ContentDB 오류가 나면 GitHub ZIP을 `games` 폴더에 직접 넣기
- [x] `uv run miney stop`으로 정리

여기까지 왔다면 **"파이썬 코드가 3D 세상을 바꾼다"** 는 감각을 이미 얻으신 겁니다. 이 감각이 문법 공부를 버티게 해 줍니다.

### 스스로 해볼 미션 4개

2편으로 넘어가기 전에 손을 풀어 두면 좋습니다. 정답은 없고, 에러가 나도 괜찮습니다.

| 미션 | 힌트 |
| --- | --- |
| 1. 채팅에 내 이름을 넣어 인사하기 | `lt.chat.send_to_all("안녕하세요, 강인구입니다!")` |
| 2. 내 발밑 블록을 유리로 바꾸기 | `lt.nodes.set(Node(x, y - 1, z, name="default:glass"))` |
| 3. 시간을 0.25 → 0.5 → 0.75로 3초 간격으로 바꾸기 | `time.sleep()`과 `for` 반복문 |
| 4. 유리벽 10칸 세우기 | `for i in range(10):` + `Node(x + i, y, z + 2, name="default:glass")` (8번 예제의 x, y, z 사용) |

> 💡 2번의 유리는 투명하지만 **단단한 블록**이라 캐릭터가 떨어지지 않습니다. 발밑이 뚫린 듯 보이는 화면이 재미있습니다. (공기(`"air"`)로 바꾸면 정말 떨어집니다.)

파이썬 기본기가 아직이라면, 이 블로그의 [파이썬 문법 12편](/categories/#python)을 옆에 두고 필요할 때 찾아보는 방식이 가장 효율적입니다.

---

## 🔜 13. 2편 예고 — 변수와 자료형으로 게임 속 세상 바꾸기

1편에서는 채팅과 시간만 바꿨습니다. 2편에서는 **변수와 자료형**으로 내 캐릭터의 속도·중력·비행 권한까지 다룹니다.

- `int`(속도·점프 배수) · `float`(중력·하루 시각) · `bool`(비행 권한) · `str`(채팅) 네 가지를 게임 속성과 1:1로 연결
- 달 중력(16%) 점프 체험과 지구 복귀
- 3·2·1 변신 카운트다운과 낮밤 타임랩스
- `input()`과 f-string으로 '오늘의 영웅' 공지 만들기

[2편 변수와 자료형으로 속도·중력·낮밤·채팅 바꾸기 →](/python/luanti-python-02-variables-chat/)

그다음 [3편](/python/luanti-python-03-if-trap-treasure/)에서는 **좌표와 if 조건문**으로 밟으면 반응하는 발판(트램펄린·워프·함정)을 만듭니다. 4편에서 그 좌표를 반복문과 묶어 **3D 집**을 짓습니다. 반복문이 아직 낯설다면 [파이썬 문법 #04 for·while 반복문](/python/python-grammar-04-loops/)을 먼저 훑어보세요. 30분이면 충분합니다.

---

## 🧾 참고 링크

- miney 공식 문서 — [Quickstart](https://miney.readthedocs.io/en/latest/getting_started/quickstart.html) · [설치 상세](https://miney.readthedocs.io/en/latest/getting_started/installation.html) · [기본 개념](https://miney.readthedocs.io/en/latest/getting_started/basics.html)
- [miney PyPI (0.7.0)](https://pypi.org/project/miney/)
- [루안티 공식 문서](https://docs.luanti.org/about/luanti/) · [기본 조작키](https://docs.luanti.org/for-players/controls/) · [ContentDB (게임·모드)](https://content.luanti.org/)
- [루안티 5.18.1 릴리스 노트](https://github.com/luanti-org/luanti/releases/tag/5.18.1)
- [Minetest Game GitHub (ZIP 다운로드)](https://github.com/luanti-org/minetest_game)
- [uv 공식 사이트](https://docs.astral.sh/uv/)

> 본문의 설치 명령과 API는 **miney 0.7.0 문서(2026년 12월 기준)** 를 따랐고, 버전 표기와 6·11번 항목의 오류 메시지는 **윈도우 11에서 Luanti 5.18.1을 직접 설치하며 확인한 것**입니다. miney는 아직 베타라 판올림에 따라 동작이 바뀔 수 있으니, 오류가 나면 `uv run miney status`로 버전을 먼저 확인해 보세요.

> 🧱 **루안티(Luanti)로 배우는 파이썬**
> **1편 · 설치와 첫 코드** · [2편 변수와 자료형 →](/python/luanti-python-02-variables-chat/) · [3편 좌표와 if 조건문 →](/python/luanti-python-03-if-trap-treasure/) · [시리즈 전체 보기](/categories/#python)
