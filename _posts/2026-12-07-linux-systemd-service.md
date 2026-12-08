---
layout: single
title: "[Linux] 파이썬·웹 서버를 24시간 무중단 서비스로 등록하기 (systemd 완벽 가이드)"
classes: wide
toc: true
categories: [Linux]
tags: [리눅스, 서버 구축]
excerpt: "nohup으로 띄운 프로세스는 서버가 재부팅되면 사라집니다. systemd 유닛 파일 하나로 파이썬 앱과 웹 서버를 24시간 자동 재시작되는 서비스로 등록하는 방법을 정리했습니다."
---

안녕하세요! 오늘은 라즈베리파이든 클라우드 서버든, **내가 만든 프로그램을 24시간 죽지 않는 서비스로 만드는 방법**을 다뤄보겠습니다.

파이썬으로 봇을 만들거나 웹 서버를 띄웠을 때, 대부분 이렇게 시작합니다.

```bash
nohup python3 app.py &
```

터미널을 닫아도 프로그램이 살아 있어서 처음엔 편합니다. 그런데 며칠 뒤 이런 일이 생깁니다.

- 서버가 재부팅되면? **아무도 다시 띄워주지 않습니다.** 조용히 죽어 있습니다.
- 프로그램에 버그가 있어 종료되면? 마찬가지로 그대로 멈춥니다.
- 로그는? `nohup.out` 한 파일에 무한정 쌓여 언젠가 디스크를 가득 채웁니다.
- "지금 서비스 상태가 어때?" 물어볼 곳이 없습니다.

리눅스에는 이 모든 걸 해결해 주는 표준 도구가 있습니다. 바로 **`systemd`** 입니다. 오늘은 유닛 파일 하나로 파이썬 앱을 등록하고, 자동 재시작·부팅 시 자동 시작·로그 확인까지 끝내겠습니다.

---

[![systemd 서비스의 상태 전이: inactive, activating, active, deactivating, failed](/assets/images/diagrams/systemd-service-lifecycle.png)](/assets/images/diagrams/systemd-service-lifecycle.png)

*start·stop·restart는 상태를 바꾸는 명령이고, Restart=always면 실패해도 systemd가 다시 띄운다.*

## 🧬 1. systemd가 뭔가요?

리눅스가 부팅되면 커널이 가장 먼저 실행하는 프로세스가 있습니다. PID 1번, 바로 **`systemd`** 입니다. 이 녀석이 시스템의 모든 서비스를 관리합니다.

```bash
ps -p 1 -o comm=
# systemd
```

우리가 흔히 쓰는 `systemctl` 명령이 모두 이 systemd와 대화하는 도구입니다.

| nohup / screen | systemd |
|---|---|
| 재부팅 후 자동 시작 ❌ | `enable`로 자동 시작 ✅ |
| 죽으면 끝 ❌ | `Restart=always`로 자동 복구 ✅ |
| 로그 파일이 무한 증가 ❌ | journald가 회전·보관 관리 ✅ |
| 상태 확인이 애매함 ❌ | `systemctl status`로 한눈에 ✅ |
| 실행 계정·환경변수 관리 없음 ❌ | `User=`, `Environment=`로 명시 ✅ |

systemd는 배포판 표준이라 Ubuntu, Debian, 라즈베리파이 OS, CentOS/RHEL, Fedora 어디서나 똑같이 동작합니다.

---

## 📦 2. 예제 앱 준비하기

실습을 위해 아주 단순한 파이썬 웹 앱을 하나 준비하겠습니다. (이미 앱이 있다면 그 경로로 바꿔 읽으세요.)

### ① 전용 계정 만들기

서비스를 root로 돌리는 것은 위험합니다. 앱 전용 계정을 만드는 것이 정석입니다.

```bash
sudo useradd --system --create-home --shell /usr/sbin/nologin myapp
```

- `--system` : 로그인용이 아닌 시스템 계정
- `--shell /usr/sbin/nologin` : 셸 로그인 차단 (보안)

### ② 앱 배치와 가상환경 구성

```bash
sudo mkdir -p /opt/myapp
sudo chown -R myapp:myapp /opt/myapp
cd /opt/myapp

sudo -u myapp python3 -m venv .venv
sudo -u myapp ./.venv/bin/pip install --upgrade pip
sudo -u myapp ./.venv/bin/pip install flask gunicorn
```

앱 코드를 작성합니다.

```python
# /opt/myapp/app.py
from flask import Flask

app = Flask(__name__)

@app.get("/")
def index():
    return "안녕하세요! systemd가 지켜주는 서버입니다."

@app.get("/healthz")
def healthz():
    return "ok"

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=8000)
```

### ③ 먼저 손으로 실행해 보기

**systemd에 등록하기 전에, 명령어가 단독으로 잘 도는지 반드시 확인하세요.** 여기서 실패하면 유닛 파일을 아무리 고쳐도 소용이 없습니다.

```bash
cd /opt/myapp
sudo -u myapp /opt/myapp/.venv/bin/gunicorn \
  --bind 127.0.0.1:8000 --workers 2 app:app
```

다른 터미널에서 확인합니다.

```bash
curl http://127.0.0.1:8000/
# 안녕하세요! systemd가 지켜주는 서버입니다.
```

잘 된다면 `Ctrl + C`로 종료하고 다음 단계로 넘어갑니다.

> 💡 왜 `127.0.0.1`에 바인딩하나요? 외부 공개는 Nginx 같은 리버스 프록시가 담당하게 하고, 앱은 내부에서만 듣게 하는 것이 안전합니다. 80/443 포트를 앱이 직접 잡을 필요도 없어집니다.

---

## 📝 3. 유닛 파일 작성하기

이제 핵심입니다. 아래 파일을 만듭니다.

```bash
sudo nano /etc/systemd/system/myapp.service
```

```ini
[Unit]
Description=My Flask App (gunicorn)
Documentation=https://example.com/myapp
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
Environment="PYTHONUNBUFFERED=1"
Environment="TZ=Asia/Seoul"
EnvironmentFile=-/etc/myapp.env
ExecStart=/opt/myapp/.venv/bin/gunicorn --bind 127.0.0.1:8000 --workers 2 --access-logfile - app:app
ExecReload=/bin/kill -HUP $MAINPID
Restart=always
RestartSec=5
TimeoutStopSec=20
KillSignal=SIGTERM
StandardOutput=journal
StandardError=journal

# 보안 강화 (선택)
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full

[Install]
WantedBy=multi-user.target
```

한 줄씩 뜯어보겠습니다.

### ① `[Unit]` — 이 서비스는 무엇이고, 언제 시작할까

```ini
Description=My Flask App (gunicorn)
After=network-online.target
Wants=network-online.target
```

- `Description` : `systemctl status`에 표시되는 설명입니다. 나중에 볼 사람은 대개 미래의 나이므로 친절하게 쓰세요.
- `After=network-online.target` : 네트워크가 **준비된 뒤에** 시작합니다.
- `Wants=network-online.target` : 네트워크 준비 유닛을 "끌어와서" 기다립니다.

`After`만 쓰면 순서만 정해지고, 그 대상이 실제로 활성화되지 않으면 기다리지 않습니다. **`Wants`와 `After`를 함께 쓰는 이유**가 여기 있습니다. 외부 API를 호출하거나 DB에 붙는 서비스라면 거의 필수입니다.

### ② `[Service]` — 어떻게 실행할까

#### `Type=simple` (가장 흔함)

```ini
Type=simple
ExecStart=/opt/myapp/.venv/bin/gunicorn ...
```

`ExecStart`가 실행되면 **즉시 시작된 것으로 간주**합니다. 포그라운드에서 계속 도는 프로그램(대부분의 파이썬 앱, Node 앱, gunicorn, uvicorn)에 맞습니다.

다른 타입도 알아두면 좋습니다.

| Type | 언제 쓰나 |
|---|---|
| `simple` | 기본. 포그라운드 프로세스 |
| `exec` | `simple`과 비슷하되 실행 성공까지 확인 후 시작됨 |
| `oneshot` | 한 번 실행하고 끝나는 작업 (백업 스크립트 등) |
| `forking` | 스스로 백그라운드로 빠지는 프로그램 (`PIDFile=` 필요) |
| `notify` | `sd_notify`로 준비 완료를 알려주는 프로그램 |

#### `User` / `Group`

```ini
User=myapp
Group=myapp
```

root로 돌리지 마세요. 파일 권한 사고의 90%는 root 실행에서 시작됩니다.

#### `WorkingDirectory`

```ini
WorkingDirectory=/opt/myapp
```

**상대 경로의 기준**입니다. 이걸 빼먹으면 앱이 `config.json`을 못 찾고 죽습니다. "손으로는 되는데 서비스로는 안 돼요"의 단골 원인입니다.

#### `Environment` / `EnvironmentFile`

```ini
Environment="PYTHONUNBUFFERED=1"
EnvironmentFile=-/etc/myapp.env
```

- `PYTHONUNBUFFERED=1`은 파이썬 출력을 버퍼링 없이 즉시 내보내게 합니다. **이게 없으면 로그가 안 보여서 디버깅이 지옥이 됩니다.**
- `EnvironmentFile`의 앞에 붙은 `-`는 "파일이 없어도 에러 내지 마라"는 뜻입니다. 비밀 키는 코드가 아니라 이 파일에 두세요.

```bash
# /etc/myapp.env
SECRET_KEY=change-me
DATABASE_URL=postgresql://user:pass@localhost:5432/mydb
```

```bash
sudo chmod 600 /etc/myapp.env
sudo chown root:root /etc/myapp.env
```

#### `Restart=always`

```ini
Restart=always
RestartSec=5
```

프로세스가 **어떤 이유로든 종료되면** 5초 뒤 다시 띄웁니다. 정상 종료(exit 0)에도 재시작한다는 점이 `on-failure`와 다릅니다. 상시 서비스라면 `always`가 맞습니다.

> ⚠️ `Restart=always`는 버그를 숨길 수 있습니다. 코드 오류로 계속 죽는다면 5초마다 재시작을 반복하며 로그만 쌓입니다. 기본적으로 10초 안에 5번 이상 실패하면 systemd가 **"start request repeated too quickly"** 로 스스로 멈춥니다. 이때는 `systemctl reset-failed myapp` 후 로그를 먼저 보세요.

#### `ExecReload`

```ini
ExecReload=/bin/kill -HUP $MAINPID
```

`systemctl reload myapp`을 눌렀을 때 실행할 명령입니다. gunicorn은 `SIGHUP`을 받으면 워커를 교체하므로, **연결을 끊지 않고** 코드를 반영할 수 있습니다. 무중단 배포의 기본기입니다.

### ③ `[Install]` — 부팅 시 자동 시작

```ini
[Install]
WantedBy=multi-user.target
```

이 섹션이 있어야 `systemctl enable`이 동작합니다. `multi-user.target`은 "일반적인 서버 부팅 완료 상태"를 뜻합니다. 이 줄이 없으면 `enable`이 실패합니다.

---

## ⚙️ 4. 등록하고 켜기

### ① 유닛 파일 문법 검사

```bash
sudo systemd-analyze verify /etc/systemd/system/myapp.service
```

경로 오타나 문법 오류를 미리 잡아줍니다. 아무 출력이 없으면 정상입니다.

### ② 데몬에 알리기 — 잊으면 안 되는 한 줄

```bash
sudo systemctl daemon-reload
```

systemd는 유닛 파일을 **캐시**합니다. 새 파일을 만들거나 수정한 뒤 이 명령을 빼먹으면, 예전 정의로 계속 실행됩니다. "분명히 고쳤는데 왜 그대로지?"의 대부분이 여기서 나옵니다.

### ③ 시작 + 자동 시작 등록

```bash
sudo systemctl enable --now myapp
```

`enable`(부팅 시 자동 시작)과 `start`(지금 시작)를 한 번에 합니다. 풀어 쓰면 아래와 같습니다.

```bash
sudo systemctl enable myapp
sudo systemctl start myapp
```

### ④ 상태 확인

```bash
systemctl status myapp
```

```text
● myapp.service - My Flask App (gunicorn)
     Loaded: loaded (/etc/systemd/system/myapp.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-12-07 09:12:41 KST; 3s ago
   Main PID: 4821 (gunicorn)
      Tasks: 3 (limit: 4915)
     Memory: 42.1M
        CPU: 210ms
     CGroup: /system.slice/myapp.service
             ├─4821 /opt/myapp/.venv/bin/python3 /opt/myapp/.venv/bin/gunicorn ...
             └─4823 /opt/myapp/.venv/bin/python3 /opt/myapp/.venv/bin/gunicorn ...
```

여기서 꼭 봐야 할 세 줄이 있습니다.

- **`Loaded:`** 옆에 `enabled`가 있어야 부팅 시 자동 시작됩니다.
- **`Active:`** 가 `active (running)`이어야 정상입니다.
- **`Main PID:`** 가 0이 아니어야 실제로 살아 있습니다.

### ⑤ 실제 응답 확인

```bash
curl http://127.0.0.1:8000/healthz
# ok
```

systemd가 "실행 중"이라고 하는 것과 **서비스가 실제로 응답하는 것**은 다릅니다. 반드시 엔드포인트까지 확인하세요.

---

## 📜 5. 로그 보기: journalctl

systemd 서비스의 출력은 파일이 아니라 **journald**로 갑니다. `nohup.out`처럼 무한정 쌓이지 않고, 오래된 로그는 자동으로 정리됩니다.

### 자주 쓰는 명령

```bash
# 실시간 추적 (Ctrl+C로 종료)
journalctl -u myapp -f

# 최근 100줄
journalctl -u myapp -n 100 --no-pager

# 오늘 로그만
journalctl -u myapp --since today

# 특정 시각 이후
journalctl -u myapp --since "2026-12-07 09:00:00"

# 에러만
journalctl -u myapp -p err

# 이번 부팅 이후 전체
journalctl -u myapp -b

# 키워드 검색
journalctl -u myapp --grep "Traceback" -n 50
```

`--no-pager`는 `less`를 거치지 않고 바로 출력합니다. 스크립트나 자동화에서 유용합니다.

### 로그가 재부팅 후 사라진다면

기본 설정이 `Storage=auto`인 배포판에서는 `/var/log/journal` 폴더가 없으면 로그를 **메모리에만** 보관합니다. 재부팅하면 사라집니다.

```bash
sudo mkdir -p /var/log/journal
sudo systemctl restart systemd-journald
```

또는 설정 파일에서 명시합니다.

```bash
sudo nano /etc/systemd/journald.conf
```

```ini
[Journal]
Storage=persistent
SystemMaxUse=500M
```

```bash
sudo systemctl restart systemd-journald
journalctl --disk-usage
```

`SystemMaxUse`로 전체 용량을 제한해 두면 디스크가 차는 사고를 막을 수 있습니다. 정리가 필요하면 아래처럼 합니다.

```bash
sudo journalctl --vacuum-time=14d    # 14일 이전 삭제
sudo journalctl --vacuum-size=500M   # 500MB까지만 유지
```

---

## 🔁 6. 서비스 관리 명령 cheat sheet

```bash
sudo systemctl start myapp        # 시작
sudo systemctl stop myapp         # 정지
sudo systemctl restart myapp      # 재시작 (연결 끊김)
sudo systemctl reload myapp       # 설정만 다시 읽기 (연결 유지, ExecReload 필요)
sudo systemctl status myapp       # 상태

sudo systemctl enable myapp       # 부팅 시 자동 시작 등록
sudo systemctl disable myapp      # 해제
sudo systemctl is-enabled myapp   # 등록 여부만 출력
sudo systemctl is-active myapp    # 실행 여부만 출력

systemctl cat myapp               # 적용 중인 유닛 파일 전체 보기
systemctl show myapp -p ExecStart # 특정 항목만 보기
systemctl list-units --failed     # 실패한 유닛만 모아 보기
```

`systemctl list-units --failed`는 서버 점검 때 가장 먼저 치는 명령입니다. 뭔가 이상하다 싶으면 이걸로 시작하세요.

---

## 🌐 7. 웹 서버 사례: Nginx와 함께 쓰기

### ① Nginx는 이미 서비스로 등록되어 있습니다

패키지로 설치한 Nginx는 자동으로 유닛이 생깁니다. 직접 만들 필요가 없습니다.

```bash
systemctl status nginx
sudo systemctl enable --now nginx
```

우리가 만든 앱은 8000번에서 돌고, Nginx가 80/443을 받아 넘기는 구조입니다.

```nginx
# /etc/nginx/sites-available/myapp
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo nginx -t                 # 문법 검사 — 반드시 먼저
sudo systemctl reload nginx
```

`nginx -t`를 빼먹고 reload하면, 설정이 틀렸을 때 Nginx가 **아무 말 없이 죽어서** 사이트 전체가 내려갑니다. 습관처럼 먼저 검사하세요.

### ② 앱이 80번 포트를 직접 써야 한다면

리눅스는 1024번 미만 포트를 root만 열 수 있습니다. root로 돌리는 대신, **해당 서비스에만** 권한을 주는 방법이 있습니다.

```ini
[Service]
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
```

이렇게 하면 앱을 일반 계정으로 돌리면서도 80번을 쓸 수 있습니다. 다만 대부분의 경우 리버스 프록시를 두는 편이 더 낫습니다.

---

## 🧯 8. 자주 겪는 실패와 해결법

`systemctl status`의 빨간 줄에 나오는 `status=...` 코드가 힌트입니다.

### ① `status=203/EXEC` — 실행 자체가 안 됨

원인은 거의 이 셋입니다.

1. **경로 오타**: `ExecStart`의 경로가 실제 파일과 다름
2. **실행 권한 없음**: `chmod +x`가 안 되어 있음
3. **샤뱅(`#!`) 문제**: 스크립트 첫 줄의 인터프리터 경로가 틀림

```bash
ls -l /opt/myapp/.venv/bin/gunicorn      # 존재와 권한 확인
sudo -u myapp /opt/myapp/.venv/bin/gunicorn --version   # 같은 계정으로 실행되는지 확인
```

**가상환경의 `python`을 직접 지정**하는 것도 안전한 방법입니다.

```ini
ExecStart=/opt/myapp/.venv/bin/python /opt/myapp/.venv/bin/gunicorn ...
```

### ② `status=217/USER` — 계정을 찾을 수 없음

`User=myapp`인데 그런 계정이 없는 경우입니다.

```bash
id myapp
```

### ③ `status=200/CHDIR` — 작업 디렉터리로 이동 실패

`WorkingDirectory` 경로가 없거나, 해당 계정이 접근 권한이 없습니다.

```bash
ls -ld /opt/myapp
sudo -u myapp ls /opt/myapp
```

### ④ `status=1/FAILURE` — 프로그램이 스스로 죽음

systemd 문제가 아니라 **앱 문제**입니다. 로그를 보세요.

```bash
journalctl -u myapp -n 80 --no-pager
```

파이썬이라면 대개 `ModuleNotFoundError`(가상환경 경로 문제)나 `ImportError`입니다.

### ⑤ `Unit myapp.service not found`

- 파일 이름과 유닛 이름이 다름 (`my-app.service` vs `myapp.service`)
- `/etc/systemd/system/`이 아닌 곳에 저장함
- `daemon-reload`를 안 함

```bash
ls -l /etc/systemd/system/myapp.service
sudo systemctl daemon-reload
```

### ⑥ `start request repeated too quickly`

`Restart`가 반복되다가 시작 제한(start limit)에 걸린 상태입니다.

```bash
sudo systemctl reset-failed myapp
journalctl -u myapp -n 100 --no-pager
```

먼저 로그로 원인을 찾고, 고친 뒤 다시 시작하세요.

### ⑦ 손으로는 되는데 서비스로는 안 됨

체크리스트 순서대로 확인하세요.

1. `WorkingDirectory`가 맞나?
2. `User` 권한으로 그 파일을 읽을 수 있나? (`sudo -u myapp cat ...`)
3. 환경 변수가 서비스에 들어 있나? (`systemctl show myapp -p Environment`)
4. 상대 경로를 쓰고 있지 않나?
5. `PATH`가 달라서 명령을 못 찾나? (→ 절대 경로 사용)

### ⑧ SELinux가 막는 경우 (RHEL/CentOS/Fedora)

`/opt` 같은 위치의 파일은 SELinux 컨텍스트가 맞지 않아 실행이 거부될 수 있습니다.

```bash
sudo semanage fcontext -a -t bin_t "/opt/myapp/.venv/bin(/.*)?"
sudo restorecon -Rv /opt/myapp/.venv/bin
```

또는 `ausearch -m avc -ts recent`로 거부 로그를 확인합니다.

---

## 🧩 9. 응용: 유닛 파일을 직접 고치지 않고 덮어쓰기

패키지가 제공하는 유닛(예: `nginx.service`)을 수정하고 싶을 때, 원본 파일을 직접 고치면 패키지 업데이트 때 사라집니다. 이때는 **드롭인(drop-in)** 을 씁니다.

```bash
sudo systemctl edit nginx
```

그러면 아래 파일이 열립니다.

```ini
# /etc/systemd/system/nginx.service.d/override.conf
[Service]
LimitNOFILE=65535
```

빈 줄 없이 `[섹션]`부터 쓰는 것이 중요합니다. 저장 후:

```bash
sudo systemctl daemon-reload
sudo systemctl restart nginx
```

`systemctl cat nginx`로 보면 원본과 드롭인이 합쳐진 최종 결과가 나옵니다.

---

## ⏰ 10. 보너스: 정기 작업은 timer로

"매일 새벽 3시 백업" 같은 작업을 `cron` 대신 systemd로 할 수 있습니다. 로그가 journald로 통합되고, 실패 여부를 `systemctl`로 확인할 수 있다는 장점이 있습니다.

```ini
# /etc/systemd/system/myapp-backup.service
[Unit]
Description=MyApp daily backup

[Service]
Type=oneshot
User=myapp
ExecStart=/opt/myapp/backup.sh
```

```ini
# /etc/systemd/system/myapp-backup.timer
[Unit]
Description=Run MyApp backup daily at 03:00

[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp-backup.timer
systemctl list-timers --all
journalctl -u myapp-backup -n 50
```

- `Persistent=true`는 서버가 꺼져 있어 놓친 작업을 **부팅 후 한 번 실행**해 줍니다.
- `OnCalendar` 문법은 `systemd-analyze calendar "*-*-* 03:00:00"`으로 미리 검증할 수 있습니다.

---

## ✅ 11. 배포 체크리스트

새 서비스를 등록할 때 이 순서를 그대로 따르면 시행착오가 크게 줄어듭니다.

1. 전용 계정을 만들고, root로 돌리지 않는다.
2. **먼저 손으로 실행해 본다.** (`sudo -u 계정 절대경로 ...`)
3. `WorkingDirectory`와 `ExecStart`는 **절대 경로**로 쓴다.
4. `PYTHONUNBUFFERED=1`을 넣는다.
5. `systemd-analyze verify` → `daemon-reload` → `enable --now`.
6. `systemctl status`의 `Loaded: enabled`와 `Active: running`을 확인한다.
7. **실제 엔드포인트까지 curl로 확인한다.**
8. 서버를 재부팅해 보고 자동으로 살아나는지 최종 확인한다. (가장 확실한 검증)

8번은 꼭 해보세요. 실제로 재부팅 테스트를 해보면 `After=network-online.target`이 빠져서 앱이 네트워크 없이 시작하다 죽는 문제를 미리 잡을 수 있습니다.

> 💡 도커 컴포즈로 서비스를 운영 중이라면? `restart: unless-stopped`와 함께 **`docker.service`가 부팅 시 활성화**되어 있는지 확인하세요. (`systemctl is-enabled docker`) 대부분의 배포판에서 기본 활성화되어 있지만, 직접 설치한 경우 빠져 있을 수 있습니다. 컴포즈로 Nginx와 DB를 띄우는 방법은 [Docker Compose 입문 가이드](https://kig2929kig.github.io/%EB%B8%94%EB%A1%9C%EA%B7%B8%20&%20devops/docker-compose-guide/)에서 자세히 다뤘습니다.

---

## 📝 마치며

오늘의 핵심을 정리합니다.

- `nohup`은 임시방편입니다. **상시 서비스는 systemd로 등록**하세요.
- 유닛 파일은 `[Unit]` / `[Service]` / `[Install]` 세 블록으로 이루어집니다.
- `User`, `WorkingDirectory`, `ExecStart`(절대 경로), `Restart=always` — 이 네 개가 뼈대입니다.
- **파일을 고쳤으면 `daemon-reload`**, 그리고 `enable --now`.
- 로그는 `journalctl -u 서비스명`. `--since`, `-f`, `-p err`만 알아도 충분합니다.
- 실패 코드 `203/EXEC`, `217/USER`, `200/CHDIR`은 각각 경로, 계정, 디렉터리 문제를 알려줍니다.
- 마지막은 **재부팅 테스트**로 검증하세요.

이제 여러분의 파이썬 스크립트도 서버가 다시 켜질 때마다 조용히 스스로 일어나는, 진짜 '서비스'가 됩니다. 처음 유닛 파일을 쓰면 문법이 낯설게 느껴지지만, 한 번 익히면 모든 리눅스 서버에서 평생 써먹는 기술입니다.

오늘도 즐거운 서버 운영 하세요! 궁금한 점은 언제든 댓글로 남겨주세요. 😊

---

> 🐧 **함께 보면 좋은 글**
> 서비스 상태 확인과 로그 추적의 기본기는 [리눅스 명령어 시리즈 #17 systemctl](/linux/linux-17-systemctl-service/)과 [#18 journalctl](/linux/linux-18-journalctl-logs/)에 정리해 두었습니다. 명령어 기초부터 순서대로 보고 싶다면 [23편 전체 목록](/linux/linux-01-pwd-ls/)에서 시작하세요.
