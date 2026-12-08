---
layout: single
title: "[Network] Nginx 리버스 프록시와 HTTPS(Let's Encrypt) 무료 SSL 인증서 적용 완벽 가이드"
excerpt: "Nginx 리버스 프록시 설정부터 proxy 헤더·WebSocket 처리, Certbot으로 Let's Encrypt 무료 SSL 발급과 자동 갱신, 502·413·리다이렉트 루프 해결까지 실무 순서대로 정리합니다."
classes: wide
toc: true
categories: [Network]
tags: [네트워크, 서버 구축, 보안]
---

안녕하세요! 오늘은 서버를 직접 운영한다면 반드시 한 번은 마주치게 되는 조합, **Nginx 리버스 프록시 + HTTPS(Let's Encrypt) 적용**을 다뤄보겠습니다.

파이썬으로 만든 웹 앱을 `uvicorn`이나 `flask run`으로 띄워 봤는데, 외부에서 접속하려면 `:8000`을 붙여야 하고, 브라우저 주소창에는 "주의 요함"이 뜨고, 로그인 쿠키는 `Secure` 옵션 때문에 동작하지 않습니다. 이때 필요한 것이 **앞단에 세우는 Nginx**입니다.

이 글은 **Ubuntu 22.04 / 24.04(Debian 계열)** 기준으로, Nginx 설치 → 리버스 프록시 설정 → 문법 검사 → 무중단 반영 → Certbot으로 무료 SSL 발급 → 자동 갱신 확인 → 자주 겪는 오류 4가지 순서로 진행합니다. 명령어는 전부 표준 패키지 기준이고, 버전에 따라 달라지는 부분은 그 자리에서 짚어 드립니다.

---

[![Nginx 리버스 프록시와 HTTPS 구조: 브라우저, Nginx, 파이썬 앱, DB의 관계](/assets/images/diagrams/nginx-reverse-proxy-https.png)](/assets/images/diagrams/nginx-reverse-proxy-https.png)

*브라우저는 Nginx와만 HTTPS로 이야기하고, Nginx가 뒤쪽 앱(127.0.0.1:8000)으로 요청을 넘긴다.*

## 🧭 1. 리버스 프록시가 필요한 이유

### 프록시, 그중에서도 "리버스"

프록시(proxy)는 "대신 처리해 주는 것"입니다.

- **포워드 프록시**: 클라이언트 대신 서버에 요청합니다. (사내에서 외부 인터넷을 나갈 때 거치는 프록시)
- **리버스 프록시**: 서버 대신 클라이언트의 요청을 받습니다. (사용자는 Nginx만 보고, 실제 앱은 뒤에 숨습니다)

```
[사용자 브라우저] ──HTTPS:443──> [ Nginx (리버스 프록시) ] ──HTTP:8000──> [ 파이썬 앱 (uvicorn/gunicorn) ]
                                        │
                                        ├── /static/*  → 파일 시스템에서 직접
                                        └── /api/*     → 앱 서버로 전달
```

### 리버스 프록시를 쓰면 좋은 점

| 상황 | 프록시 없이 | Nginx 리버스 프록시를 두면 |
|---|---|---|
| 포트 노출 | 앱 포트(8000, 3000…)를 그대로 공개 | **80/443 단일 진입점**만 열면 됨 |
| HTTPS | 앱마다 SSL 설정을 따로 구현 | Nginx에서 **TLS 종료(termination)** 한 번만 |
| 정적 파일 | 파이썬/Node가 파일까지 서빙(느림) | Nginx가 `sendfile`로 직접 서빙(빠름) |
| 여러 서비스 | 도메인마다 서버 대수 필요 | 도메인·경로별로 **한 서버에서 분기** |
| 앱 재시작 | 접속 중인 사용자 끊김 | Nginx는 살아 있어 **502 페이지만 잠깐** |
| 보안 | 앱이 직접 인터넷에 노출 | 앱은 `127.0.0.1`에만 바인딩해 **외부 차단** |

특히 마지막 항목이 실무에서 큽니다. 앱을 `--host 0.0.0.0`으로 띄우면 인터넷 어디서든 그 포트로 접근할 수 있습니다. 앱을 `127.0.0.1:8000`에만 묶고 Nginx만 밖으로 내보내면, **앱 서버는 외부에서 직접 닿을 수 없는 위치**로 들어갑니다.

> 💡 "그냥 앱에서 SSL 붙이면 안 되나요?" — 됩니다. 하지만 인증서 갱신, HTTP→HTTPS 리다이렉트, 정적 파일 캐시 헤더, gzip 압축을 앱마다 다시 구현해야 합니다. Nginx에 한 번 모아두면 앱은 "HTTP로 받아서 응답"만 하면 되고, 앱을 파이썬에서 Node로 바꿔도 앞단 설정은 그대로 둘 수 있습니다.

### 시작 전 준비물

1. **도메인** — `example.com` 같은 실제 도메인 (무료 도메인도 됩니다)
2. **DNS A 레코드** — 도메인이 서버 공인 IP를 가리켜야 합니다
3. **80, 443 포트 개방** — Let's Encrypt의 HTTP-01 검증은 **80 포트**로 들어옵니다
4. **sudo 권한** — 설정 파일은 `/etc/nginx/` 아래에 있습니다

DNS는 미리 확인해 두세요. 여기서 어긋나 있으면 뒤의 Certbot 단계가 100% 실패합니다.

```bash
# 도메인이 서버 IP로 풀리는지 확인
dig +short example.com

# 서버의 공인 IP 확인
curl -s ifconfig.me; echo
```

두 결과가 같아야 합니다. 다르면 DNS 전파를 기다리거나 A 레코드를 고치고 다시 확인하세요. (전파에 몇 분~몇 시간 걸릴 수 있습니다.)

---

## 🛠️ 2. Nginx 설치와 기본 설정

### 설치

```bash
sudo apt update
sudo apt install -y nginx
```

설치하면 서비스가 자동으로 시작됩니다. 상태와 버전을 확인합니다.

```bash
nginx -v
sudo systemctl status nginx --no-pager
```

브라우저에서 `http://서버IP`로 접속해 "Welcome to nginx!" 페이지가 보이면 성공입니다.

### 설정 파일 구조

Debian/Ubuntu의 Nginx는 설정을 **조각으로 나눠** 관리합니다.

```
/etc/nginx/
├── nginx.conf                  # 전역 설정 (http 블록, gzip, log 등)
├── sites-available/            # 사이트 설정 "보관소"
│   ├── default
│   └── myapp.conf              # ← 우리가 만들 파일
├── sites-enabled/              # 실제로 적용되는 설정 (보통 심볼릭 링크)
│   └── myapp.conf -> ../sites-available/myapp.conf
├── conf.d/                     # *.conf 자동 include
└── snippets/                   # 재사용 조각 (fastcgi-params 등)
```

`sites-available`에 파일을 만들고, `sites-enabled`에 **심볼릭 링크**를 걸면 적용됩니다. 파일을 지우지 않고 링크만 끊으면 비활성화되므로, 되돌리기가 쉽습니다.

```bash
# 기본 사이트 비활성화 (도메인 연결 시 기본 페이지가 먼저 잡히는 것을 방지)
sudo rm -f /etc/nginx/sites-enabled/default

# 새 사이트 설정 작성
sudo nano /etc/nginx/sites-available/myapp.conf

# 활성화
sudo ln -s /etc/nginx/sites-available/myapp.conf /etc/nginx/sites-enabled/
```

### 최소 리버스 프록시 설정

아래는 `example.com`으로 들어온 요청을 `127.0.0.1:8000`의 앱으로 넘기는 가장 기본형입니다.

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name example.com www.example.com;

    # 접속 로그 (서비스별로 분리해 두면 장애 분석이 쉬워집니다)
    access_log /var/log/nginx/myapp.access.log;
    error_log  /var/log/nginx/myapp.error.log;

    # 업로드 용량 제한 (기본값 1m — 사진·문서 업로드 시 413의 원인)
    client_max_body_size 20m;

    location / {
        proxy_pass http://127.0.0.1:8000;

        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host  $host;
    }
}
```

이 다섯 줄의 헤더가 **리버스 프록시의 핵심**입니다. 하나씩 보겠습니다.

### proxy 헤더, 왜 필요한가

프록시를 거치면 앱 입장에서 "요청을 보낸 사람"은 **Nginx**입니다. 그래서 앱이 보는 접속 정보가 전부 틀어집니다. 헤더로 원래 정보를 되돌려 줘야 합니다.

| 헤더 | 없으면 생기는 일 |
|---|---|
| `Host` | 앱이 자기 도메인을 모름 → 잘못된 리다이렉트, 멀티도메인 서비스 오작동 |
| `X-Real-IP` | 앱 로그·접속자 IP가 전부 `127.0.0.1` |
| `X-Forwarded-For` | IP 화이트리스트·요청 제한(rate limit)이 무력화 |
| `X-Forwarded-Proto` | 앱이 요청을 "http"로 인식 → **HTTPS인데도 http로 리다이렉트 → 무한 루프** |
| `X-Forwarded-Host` | 외부 링크 생성 시 내부 주소가 박힘 |

`Host $host`에서 `$host`는 **요청의 Host 헤더(없으면 server_name)** 를 뜻합니다. `$http_host`도 자주 쓰이는데, `$http_host`는 포트를 포함하고 `$host`는 제거합니다. 리버스 프록시 뒤에서 포트가 섞이지 않게 하려면 `$host`가 무난합니다.

`X-Forwarded-For`에 쓰는 `$proxy_add_x_forwarded_for`는 **기존 X-Forwarded-For 값에 `$remote_addr`을 덧붙이는** 변수입니다. 프록시가 여러 단(예: Cloudflare → Nginx)일 때 앞단 IP를 보존합니다.

> ⚠️ 단, `X-Forwarded-For`는 **클라이언트가 임의로 조작할 수 있는 값**입니다. "가장 앞에 있는 IP를 믿는다"는 식으로 접근 제어를 만들면 우회됩니다. 신뢰할 수 있는 프록시(Nginx 자신, Cloudflare 대역)에서 온 경우에만 앞단 값을 신뢰하도록 설계하세요.

### 정적 파일은 Nginx가 직접

파이썬 앱이 CSS·이미지까지 서빙하면 느립니다. `location`을 나눠 Nginx가 파일 시스템에서 바로 읽게 합니다.

```nginx
    # 정적 파일: Nginx가 직접 서빙
    location /static/ {
        alias /srv/myapp/static/;
        expires 30d;
        access_log off;
        add_header Cache-Control "public, immutable";
    }

    location /media/ {
        alias /srv/myapp/media/;
        expires 7d;
        access_log off;
    }
```

`root`와 `alias`의 차이도 자주 헷갈립니다.

- `root /srv/myapp;` + `location /static/` → `/srv/myapp/static/파일`을 찾습니다 (경로를 **붙입니다**)
- `alias /srv/myapp/static/;` → `/srv/myapp/static/파일`을 찾습니다 (location 경로를 **치환합니다**)

`alias`는 끝에 `/`를 꼭 붙이세요. 빼면 경로가 어긋나 404가 납니다.

### WebSocket도 같은 포트로

실시간 알림, 채팅, 개발 서버의 HMR(핫 리로드)은 WebSocket을 씁니다. WebSocket은 HTTP로 시작해 같은 연결을 업그레이드하는 방식이라, 프록시에 **업그레이드 헤더를 넘겨야** 합니다.

먼저 `http` 블록(전역)에 `map`을 하나 정의합니다. `/etc/nginx/nginx.conf`의 `http { ... }` 안, 혹은 `conf.d/websocket.conf`로 따로 두어도 됩니다.

```nginx
# /etc/nginx/conf.d/websocket.conf
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}
```

그다음 `location`에서 이 변수를 씁니다.

```nginx
    location /ws/ {
        proxy_pass http://127.0.0.1:8000;

        proxy_http_version 1.1;                          # WebSocket은 HTTP/1.1 필요
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_read_timeout 3600s;   # 유휴 연결이 60초에 끊기지 않게
        proxy_send_timeout 3600s;
    }
```

포인트는 세 가지입니다.

1. **`proxy_http_version 1.1`** — 기본값은 1.0이고, WebSocket 업그레이드는 1.1에서만 동작합니다.
2. **`Connection`에 `"upgrade"` 하드코딩 대신 `map`** — 일반 HTTP 요청까지 `Connection: upgrade`가 붙는 부작용을 막습니다.
3. **`proxy_read_timeout`** — 기본 60초라, 조용한 채팅방은 1분마다 끊겼다 다시 붙습니다.

`map`은 `http` 컨텍스트에서만 정의할 수 있습니다. `server` 블록 안에 넣으면 `"map" directive is not allowed here` 오류가 납니다.

### location 매칭 순서 (알아두면 편합니다)

여러 `location`을 쓸 때 Nginx는 다음 순서로 고릅니다.

1. `location = /path` (정확히 일치) — 최우선
2. `location ^~ /static/` (접두어 일치, 정규식 검사 생략)
3. `location ~ \.php$` (정규식, 위에서부터 첫 매칭)
4. `location /` (일반 접두어, **가장 긴 것**)

`/api/`를 앱으로 보내고 `/static/`을 파일로 보내는 식으로 겹쳐 쓸 때, 의도한 블록이 선택되는지 `nginx -T`로 최종 설정을 확인하는 습관이 좋습니다.

---

## ✅ 3. 문법 검증과 무중단 반영

설정을 저장했다고 바로 적용되는 것은 아닙니다. **반드시 검사 → 리로드** 순서로 갑니다.

```bash
# 1) 문법 검사 (적용 전 필수)
sudo nginx -t
```

정상이면 이렇게 나옵니다.

```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

오류가 있으면 **파일명과 줄 번호**를 알려줍니다.

```
nginx: [emerg] unknown directive "proxy_passs" in /etc/nginx/sites-enabled/myapp.conf:18
nginx: configuration file /etc/nginx/nginx.conf test failed
```

이 상태에서 `restart`를 하면 Nginx가 뜨지 못하고 **사이트 전체가 내려갑니다.** 그래서 `nginx -t`가 실패하면 절대 다음 단계로 넘어가지 마세요.

```bash
# 2) 반영: reload (권장) — 기존 연결을 유지한 채 새 설정으로 교체
sudo systemctl reload nginx

# 변경이 크거나 reload가 안 먹을 때만 restart
# sudo systemctl restart nginx
```

### reload와 restart의 차이

| | reload | restart |
|---|---|---|
| 동작 | 새 워커 프로세스를 띄우고 기존 워커는 처리 후 종료 | 전부 죽이고 다시 시작 |
| 진행 중 요청 | **끊기지 않음** | 끊김 |
| 설정 문법 오류 시 | 기존 설정으로 계속 서비스 | **서비스 중단** |
| 쓰는 때 | 99%의 설정 변경 | 바이너리 업그레이드, reload 실패 시 |

`reload`는 **SIGHUP** 시그널을 보내는 것과 같습니다. 앱을 배포할 때도 "Nginx는 reload만, 앱 프로세스는 무중단 교체"가 기본 패턴입니다.

```bash
# 적용된 전체 설정을 한 번에 보고 싶을 때 (디버깅에 유용)
sudo nginx -T | less
```

`-T`는 include된 파일까지 **전부 펼쳐서** 출력합니다. "내가 쓴 설정이 실제로 어디에 들어갔는지" 확인할 때 가장 확실합니다.

### 여기서 한 번 확인

HTTPS를 붙이기 **전에** HTTP로 먼저 정상 동작을 확인하세요. 인증서 문제와 프록시 문제를 동시에 디버깅하면 원인을 못 찾습니다.

```bash
# 헤더까지 확인 (Host 헤더를 명시해야 server_name 매칭이 됩니다)
curl -I -H "Host: example.com" http://127.0.0.1/

# 앱이 응답하는지 직접 확인
curl -I http://127.0.0.1:8000/
```

첫 번째는 200, 두 번째도 200이어야 합니다. 두 번째가 실패하면 **Nginx 문제가 아니라 앱 문제**입니다.

---

## 🔒 4. Certbot으로 무료 SSL 인증서 발급

Let's Encrypt 인증서는 **90일**짜리이고, 무료이며, 자동 갱신을 전제로 합니다. 갱신은 Certbot이 설치한 **systemd 타이머**가 하루 두 번 시도합니다.

### 설치 — apt와 snap 중 하나만

Certbot은 두 가지 방법으로 설치할 수 있습니다. **둘 다 설치하면 갱신 타이머가 두 개 생겨** 나중에 예상치 못한 쪽이 동작합니다. 하나만 고르세요.

**① apt (Ubuntu 저장소, 간단함)**

```bash
sudo apt update
sudo apt install -y certbot python3-certbot-nginx
```

Ubuntu 24.04 기준 Certbot 2.x가 들어오고, `certbot.timer`와 nginx 플러그인이 함께 설치됩니다. snapd를 따로 관리하지 않아도 되어 서버가 단순해집니다.

**② snap (EFF 공식 권장, 최신 버전)**

```bash
sudo apt remove -y certbot python3-certbot-nginx   # 기존 패키지가 있으면 먼저 제거
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/local/bin/certbot
```

최신 기능이나 snap으로만 배포되는 DNS 플러그인이 필요할 때 선택합니다.

버전을 확인해 두세요. 명령 옵션이 조금씩 다릅니다.

```bash
certbot --version
```

### 발급

`--nginx` 플러그인은 **이미 동작하는 Nginx 설정을 읽어서** 인증서를 발급하고, TLS 설정까지 자동으로 넣어 줍니다. Nginx를 잠깐 내릴 필요가 없습니다.

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

진행 중에 세 가지를 물어봅니다.

1. **이메일 주소** — 만료·긴급 공지 수신용. 실제 쓰는 주소를 넣으세요.
2. **약관 동의** — `A`(Agree)
3. **HTTP → HTTPS 리다이렉트** — 실습이 아니라면 **2번(Redirect)** 을 선택하세요.

완료되면 Certbot이 설정 파일에 대략 이런 내용을 추가합니다.

```nginx
server {
    server_name example.com www.example.com;

    listen 443 ssl; # managed by Certbot
    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;   # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf;                     # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;                       # managed by Certbot

    # ... 기존 location 블록들 ...
}

server {
    if ($host = www.example.com) { return 301 https://$host$request_uri; }
    if ($host = example.com)     { return 301 https://$host$request_uri; }

    listen 80;
    server_name example.com www.example.com;
    return 404; # managed by Certbot
}
```

`# managed by Certbot` 주석이 붙은 줄은 **Certbot이 관리**합니다. 손으로 고치면 다음 갱신에서 덮어써질 수 있으니 그대로 두세요. 커스터마이즈는 주석이 없는 부분에 하면 됩니다.

### HTTP/2 켜기 (버전 주의)

HTTPS를 켜면 HTTP/2도 함께 쓰고 싶어집니다. 문법이 nginx 버전에 따라 다릅니다.

```nginx
# nginx 1.25.1 이상 (권장)
listen 443 ssl;
http2 on;

# nginx 1.25.1 미만
listen 443 ssl http2;
```

1.25.1부터 `listen ... http2`는 **deprecated**되어 경고가 나옵니다. `nginx -v`로 버전을 확인하고 맞는 문법을 쓰세요. (Ubuntu 24.04의 nginx는 1.24 계열이라 후자, 1.25.1 이상을 쓰신다면 전자입니다.)

### 리다이렉트를 수동으로 넣고 싶다면

발급할 때 "No redirect"를 골랐거나, 나중에 직접 제어하고 싶다면 80 포트 server 블록을 이렇게 바꿉니다.

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name example.com www.example.com;

    # Let's Encrypt 갱신 검증 경로는 반드시 열어 둡니다
    location /.well-known/acme-challenge/ {
        root /var/www/html;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}
```

> ⚠️ `/.well-known/acme-challenge/`를 301로 막아버리면 **갱신이 실패**합니다. 리다이렉트를 걸 때 이 예외를 빠뜨리는 경우가 정말 많습니다. (Certbot의 `--nginx`는 이 경로를 자동으로 예외 처리합니다.)

### 자동 갱신 확인

인증서가 90일짜리이므로, **갱신이 되는지 확인하는 것**이 발급보다 중요합니다. `--dry-run`은 실제 발급 없이 전체 과정을 시뮬레이션합니다.

```bash
sudo certbot renew --dry-run
```

마지막에 이런 메시지가 나오면 성공입니다.

```
Congratulations, all simulated renewals succeeded:
  /etc/letsencrypt/live/example.com/fullchain.pem (success)
```

갱신 타이머가 살아 있는지도 확인합니다.

```bash
# apt로 설치한 경우
systemctl list-timers | grep -i certbot
sudo systemctl status certbot.timer --no-pager

# snap으로 설치한 경우
sudo systemctl status snap.certbot.renew.timer --no-pager
```

남은 유효기간은 이렇게 확인합니다.

```bash
sudo certbot certificates
```

실제로 서버가 내보내는 인증서를 확인하려면 `openssl`을 씁니다. SNI 때문에 `-servername`을 꼭 붙이세요.

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

```
subject=CN = example.com
issuer=C = US, O = Let's Encrypt, CN = R11
notBefore=Dec  8 03:12:00 2026 GMT
notAfter=Mar  8 03:11:59 2027 GMT
```

> 💡 발급을 여러 번 반복하다 실패하면 **Let's Encrypt 요청 제한**(같은 도메인 중복 인증서 주당 5개 등)에 걸릴 수 있습니다. 설정을 시험하는 중이라면 `--staging`(또는 `--dry-run`)으로 **스테이징 환경**에서 먼저 테스트하세요. 스테이징 인증서는 브라우저가 신뢰하지 않으므로 실제 서비스에는 쓰면 안 됩니다.

### 발급 후 반드시 확인할 것

```bash
# 1) 문법 재검사
sudo nginx -t

# 2) HTTPS 응답과 리다이렉트
curl -I https://example.com/
curl -I http://example.com/    # 301 + Location: https://... 여야 함

# 3) 인증서 체인 (중간 인증서 포함 여부)
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | grep -E "Verify return code|subject="
```

`Verify return code: 0 (ok)`가 나오면 체인이 정상입니다.

---

## 🚨 5. 실무에서 자주 겪는 오류 4가지

### ① 502 Bad Gateway

**가장 많이 만나는 오류**입니다. Nginx는 살아 있는데 **뒤의 앱에 연결하지 못한** 상태입니다. Nginx 자체는 정상이고, 원인은 거의 다음 중 하나입니다.

```bash
# 원인 확인: error log를 먼저 봅니다
sudo tail -n 50 /var/log/nginx/myapp.error.log
```

| 로그 메시지 | 원인 | 해결 |
|---|---|---|
| `connect() failed (111: Connection refused)` | 앱이 안 떠 있거나 **포트가 다름** | 앱 실행 확인, `proxy_pass` 포트 확인 |
| `connect() failed (113: No route to host)` | 방화벽/네트워크 격리 | 내부 방화벽·도커 네트워크 확인 |
| `no live upstreams` | upstream 전부 다운 | 앱 프로세스 상태 확인 |
| `upstream timed out (110: Connection timed out)` | 앱이 응답을 안 줌(무한 루프·DB 대기) | 앱 로그, `proxy_read_timeout` 조정 |

**가장 흔한 함정: `localhost`와 IPv6.** 앱이 `127.0.0.1:8000`에만 바인딩되어 있는데 `proxy_pass http://localhost:8000;`으로 쓰면, Nginx가 `localhost`를 `::1`(IPv6)로 먼저 풀어서 **연결 거부**가 날 수 있습니다.

```nginx
# ❌ 환경에 따라 IPv6(::1)로 풀려 502가 날 수 있음
proxy_pass http://localhost:8000;

# ✅ 명시적으로 IPv4 루프백 지정
proxy_pass http://127.0.0.1:8000;
```

**도커를 쓴다면** `127.0.0.1`이 아니라 **컨테이너 이름**(또는 컨테이너 IP)을 써야 합니다. Nginx가 호스트에서 돌고 앱이 컨테이너 안에 있으면, 컨테이너의 `127.0.0.1`은 Nginx 입장에서 자기 자신입니다.

```nginx
# Nginx도 같은 도커 네트워크에 있을 때
proxy_pass http://myapp:8000;
```

응답이 늦게 오는 API(리포트 생성, 외부 API 중계)는 타임아웃도 함께 조정합니다. 기본 `proxy_read_timeout`은 60초입니다.

```nginx
proxy_connect_timeout 10s;
proxy_send_timeout    120s;
proxy_read_timeout    120s;
```

### ② 413 Request Entity Too Large

파일 업로드에서 만나는 오류입니다. Nginx의 `client_max_body_size` **기본값이 1MB**라서, 요즘 휴대폰 사진 한 장(3~5MB)도 바로 막힙니다.

```
<html>
<head><title>413 Request Entity Too Large</title></head>
<body>
<center><h1>413 Request Entity Too Large</h1></center>
<hr><center>nginx/1.24.0 (Ubuntu)</center>
```

해결은 `client_max_body_size`를 올리는 것입니다. **적용 범위**를 잘 고르세요.

```nginx
# http 블록 (전역, 모든 사이트)
client_max_body_size 20m;

# server 블록 (이 사이트만)
server {
    client_max_body_size 20m;
    ...
}

# location 블록 (업로드 경로만, 가장 안전)
location /api/upload/ {
    client_max_body_size 50m;
    proxy_pass http://127.0.0.1:8000;
    proxy_request_buffering off;   # 대용량은 디스크 버퍼링 생략
    proxy_read_timeout 300s;
}
```

> ⚠️ Nginx만 올린다고 끝나지 않습니다. **앱 쪽 제한**도 함께 봐야 합니다. Django의 `DATA_UPLOAD_MAX_MEMORY_SIZE`/`FILE_UPLOAD_MAX_MEMORY_SIZE`, Spring의 `spring.servlet.multipart.max-file-size`, Express의 `body-parser` limit 등이 각각 따로 있습니다. Nginx는 통과했는데 앱이 400을 주면 이쪽입니다.

### ③ 리다이렉트 무한 루프와 혼합 콘텐츠

**증상 A: `ERR_TOO_MANY_REDIRECTS`** — 브라우저가 "리다이렉트가 너무 많습니다"라고 합니다.

원인은 대개 이 조합입니다.

1. Nginx가 80 → 443으로 301
2. 앱이 요청을 "http"로 인식해서 (프록시 헤더가 없어서) 다시 http로 301
3. 무한 반복

해결은 **`X-Forwarded-Proto`를 넘기는 것**입니다.

```nginx
proxy_set_header X-Forwarded-Proto $scheme;
```

그리고 앱이 이 헤더를 신뢰하도록 설정해야 합니다. 프레임워크마다 다릅니다.

- **Django**: `SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")`
- **Flask**: `ProxyFix` 미들웨어 (`werkzeug.middleware.proxy_fix.ProxyFix`) 적용
- **Express**: `app.set("trust proxy", 1)`
- **Spring Boot**: `server.forward-headers-strategy=framework`
- **WordPress**: `wp-config.php`에 `if (isset($_SERVER['HTTP_X_FORWARDED_PROTO']) && $_SERVER['HTTP_X_FORWARDED_PROTO'] === 'https') { $_SERVER['HTTPS'] = 'on'; }`

**Cloudflare를 쓴다면** SSL/TLS 모드도 확인하세요. "Flexible"은 Cloudflare→원서버 구간을 **http로** 보냅니다. 이때 원서버가 https로 강제 리다이렉트하면 루프가 됩니다. 원서버에 인증서를 설치했다면 모드를 **Full (strict)** 로 두는 것이 정석입니다.

**증상 B: 혼합 콘텐츠(mixed content)** — 자물쇠는 뜨는데 콘솔에 "Mixed Content" 경고가 쏟아지고 이미지·스크립트가 깨집니다. HTTPS 페이지 안에서 `http://` 리소스를 불러오는 경우입니다.

원인은 대개 **앱이 절대 URL을 `http://`로 생성**하는 것입니다. 위의 `X-Forwarded-Proto` 설정이 1차 해결책이고, 그래도 남는 하드코딩된 외부 리소스는 다음으로 처리합니다.

```nginx
# 남아 있는 http:// 링크를 브라우저가 https로 승격 (최후의 수단)
add_header Content-Security-Policy "upgrade-insecure-requests" always;
```

이 헤더는 **브라우저가** http 요청을 https로 바꿔 시도합니다. 근본 해결은 앱의 URL 생성 로직을 고치는 것이고, 이건 임시 방편으로만 쓰세요.

### ④ 방화벽에서 80/443이 막힌 경우

**증상: 브라우저에서 계속 로딩만 되다 타임아웃**, 혹은 Certbot이 `Timeout during connect (likely firewall problem)`으로 실패.

```bash
# 서버 안에서 리스닝 상태 확인
sudo ss -tlnp | grep -E ':80|:443'
```

`0.0.0.0:443`이 보이면 Nginx는 정상입니다. 그렇다면 **서버 밖에서** 막힌 것입니다. 세 곳을 차례로 확인하세요.

1. **서버 방화벽 (ufw)**
   ```bash
   sudo ufw status verbose
   sudo ufw allow 'Nginx Full'      # 80, 443 동시에 허용
   # 개별로 열려면: sudo ufw allow 80/tcp && sudo ufw allow 443/tcp
   ```

2. **클라우드 보안 그룹** — AWS Security Group, GCP 방화벽 규칙, Azure NSG, 네이버클라우드 ACG 등에서 인바운드 80/443이 열려 있어야 합니다. **여기가 가장 많이 빠집니다.** 서버 안에서 아무리 열어도 클라우드 단에서 막혀 있으면 소용없습니다.

3. **앞단 프록시/CDN** — Cloudflare를 쓴다면 DNS가 **프록시(주황 구름)** 로 되어 있는지, SSL 모드가 맞는지 확인합니다.

외부에서 확인하는 가장 확실한 방법은 다른 네트워크(휴대폰 LTE 등)에서 접속해 보는 것입니다. 내부에서는 되는데 밖에서 안 되면 방화벽입니다.

```bash
# 외부에서 포트가 열려 있는지 (서버 밖에서 실행)
nc -zv example.com 443
```

> 💡 `ufw`를 켜면서 SSH(22)를 열지 않아 서버에 못 들어가는 사고도 흔합니다. `sudo ufw allow OpenSSH`를 먼저 실행하고 `sudo ufw enable` 하세요.

---

## 📋 6. 핵심 요약 체크리스트

### 세팅 순서

- [ ] 도메인 A 레코드가 서버 IP를 가리키는가 (`dig +short`)
- [ ] 80/443이 **서버 방화벽 + 클라우드 보안 그룹** 양쪽에서 열려 있는가
- [ ] Nginx 설치 후 기본 사이트(`sites-enabled/default`)를 정리했는가
- [ ] 앱은 `127.0.0.1`(또는 도커 내부 이름)에만 바인딩했는가
- [ ] `proxy_pass` 주소와 포트가 실제 앱과 일치하는가 (`localhost` 대신 `127.0.0.1` 권장)
- [ ] **HTTP에서 먼저 200을 확인**한 뒤 HTTPS로 넘어갔는가

### 프록시 헤더

- [ ] `Host $host`
- [ ] `X-Real-IP $remote_addr`
- [ ] `X-Forwarded-For $proxy_add_x_forwarded_for`
- [ ] `X-Forwarded-Proto $scheme` ← 리다이렉트 루프 예방의 핵심
- [ ] WebSocket 경로에 `proxy_http_version 1.1` + `Upgrade`/`Connection`(map 사용)
- [ ] 앱 쪽에서 프록시 헤더를 신뢰하도록 설정 (Django `SECURE_PROXY_SSL_HEADER`, Express `trust proxy` 등)

### HTTPS

- [ ] Certbot은 **apt 또는 snap 중 하나만** 설치했는가
- [ ] `sudo nginx -t` 통과 후 `systemctl reload nginx`로 반영했는가
- [ ] `certbot --nginx -d 도메인`으로 발급, 리다이렉트 옵션 선택했는가
- [ ] 80 포트에서 `/.well-known/acme-challenge/`를 막지 않았는가
- [ ] `certbot renew --dry-run`이 성공하는가
- [ ] 갱신 타이머(`certbot.timer` 또는 `snap.certbot.renew.timer`)가 살아 있는가
- [ ] `curl -I http://...`가 301, `curl -I https://...`가 200인가

### 운영

- [ ] 사이트별 `access_log`/`error_log`를 분리했는가
- [ ] 업로드 경로에 `client_max_body_size`와 앱 쪽 제한을 함께 맞췄는가
- [ ] 정적 파일은 Nginx가 직접 서빙하고 `expires` 캐시 헤더를 주는가
- [ ] 설정 변경은 **`nginx -t` → `reload`** 순서를 지키는가

---

## 📝 마치며

정리하겠습니다.

- **리버스 프록시는 "앱 앞에 세우는 단일 진입점"** 입니다. 80/443만 열면 되고, 앱은 외부에서 직접 닿지 않는 `127.0.0.1`로 숨길 수 있습니다.
- 설정은 `sites-available`에 쓰고 `sites-enabled`에 링크합니다. 파일을 지우지 않고 링크만 끊어 되돌릴 수 있습니다.
- **핵심은 다섯 개의 `proxy_set_header`** 입니다. 특히 `X-Forwarded-Proto`가 없으면 HTTPS 환경에서 리다이렉트 루프가 납니다.
- WebSocket은 `proxy_http_version 1.1` + `map`으로 만든 `$connection_upgrade`로 통과시킵니다.
- 변경은 **`nginx -t` → `systemctl reload`**. `restart`는 문법 오류 시 사이트를 내리므로 최후의 수단입니다.
- Certbot `--nginx`는 **Nginx를 내리지 않고** 인증서 발급과 TLS 설정 주입까지 한 번에 합니다. Certbot은 **apt든 snap이든 하나만** 설치하세요.
- 인증서는 90일이라 **`certbot renew --dry-run`으로 갱신을 미리 검증**하는 것이 발급보다 중요합니다.
- 자주 겪는 오류는 **502(앱 연결 실패·`localhost`의 IPv6 함정), 413(`client_max_body_size`), 리다이렉트 루프(`X-Forwarded-Proto`), 방화벽(클라우드 보안 그룹)** 네 가지로 정리됩니다.

Nginx와 HTTPS는 처음엔 설정 파일이 많아 보이지만, 결국 **"요청을 어디로 보낼지(`proxy_pass`)"** 와 **"원래 정보를 어떻게 전달할지(헤더)"** 두 가지입니다. 이 구조가 잡히면 여러 서비스를 한 서버에 올리고 도메인으로 나누는 일이 훨씬 쉬워집니다.

다음 글에서는 이렇게 만든 서버 위에 **여러 도메인을 한 Nginx에 올리는 멀티 사이트 구성**(server 블록 분리, `include`로 설정 나누기, certbot 멀티 도메인 관리)을 다뤄보겠습니다. 컨테이너로 서비스를 띄우는 쪽이 궁금하시다면 [Docker Compose 입문: Nginx + DB 한 번에 띄우기](https://kig2929kig.github.io/%EB%B8%94%EB%A1%9C%EA%B7%B8%20&%20devops/docker-compose-guide/)를, 서비스를 24시간 자동 재시작으로 관리하려면 [systemd 완벽 가이드](https://kig2929kig.github.io/linux/linux-systemd-service/)를 함께 읽어 보세요. 오늘도 즐거운 서버 생활 하세요! 🌐
