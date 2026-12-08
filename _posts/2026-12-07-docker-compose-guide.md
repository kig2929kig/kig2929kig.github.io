---
layout: single
title: "[DevOps] Docker Compose 입문: docker-compose.yml 하나로 Nginx + DB 한 번에 띄우기"
classes: wide
toc: true
categories: ["블로그 & DevOps"]
tags: [도커, 서버 구축]
excerpt: "docker run 명령어를 여러 줄 붙여넣던 시대는 끝났습니다. docker-compose.yml 하나로 Nginx와 PostgreSQL을 함께 띄우고, 로그·볼륨·포트 문제까지 정리했습니다."
---

안녕하세요! 지난번 도커 개념 글에 이어, 오늘은 실전으로 넘어가겠습니다. **`docker-compose.yml` 파일 하나로 Nginx 웹 서버와 데이터베이스를 동시에 띄우는 방법**입니다.

도커를 처음 배우면 대개 이렇게 시작합니다.

```bash
docker run -d --name web -p 8080:80 nginx
docker run -d --name db -e POSTGRES_PASSWORD=secret -v db-data:/var/lib/postgresql/data postgres
docker network create app-net
docker network connect app-net web
docker network connect app-net db
```

명령어 두세 줄이면 되니 나쁘지 않아 보입니다. 그런데 며칠 뒤 서버를 다시 세팅해야 할 때, 혹은 동료에게 "이거 어떻게 띄워?"라고 물어볼 때가 문제입니다. 터미널 히스토리를 뒤지고, 빠뜨린 옵션 하나 때문에 30분을 헤매게 되죠.

**Docker Compose는 이 모든 실행 설정을 파일로 남기는 도구**입니다. 파일이 곧 문서이고, 파일이 곧 재현 가능한 환경입니다.

---

[![docker-compose.yml 하나로 만들어지는 web·db 컨테이너와 네트워크·볼륨 구조](/assets/images/diagrams/docker-compose-architecture.png)](/assets/images/diagrams/docker-compose-architecture.png)

*컨테이너 두 대가 같은 네트워크에서 이름(web, db)으로 통신하고, 데이터는 볼륨에 남는다.*

## 🧭 1. Docker Compose가 필요한 이유

| 상황 | `docker run`만 쓸 때 | Compose를 쓸 때 |
|---|---|---|
| 서버 재구축 | 히스토리 뒤져서 명령어 재조립 | `docker compose up -d` 한 줄 |
| 팀원 온보딩 | 구두 설명 + 스크린샷 | 저장소의 yml 파일 |
| 설정 변경 이력 | 없음 | Git 커밋으로 남음 |
| 여러 컨테이너 연결 | 네트워크 수동 생성·연결 | 같은 파일 안에서 자동 |
| 전체 종료 | 컨테이너 이름 일일이 입력 | `docker compose down` |

특히 **"내 PC에서는 되는데 서버에서는 안 돼요"** 문제의 상당 부분이 실행 옵션 차이에서 옵니다. Compose는 그 차이를 없애줍니다.

> 💡 참고: 예전에는 `docker-compose`(하이픈, v1)라는 별도 실행 파일을 썼지만, 지금은 도커에 내장된 **`docker compose`(공백, v2)** 가 표준입니다. v1은 지원이 종료되었으니 새로 배우신다면 v2 문법으로 익히세요.

---

## 🔧 2. 준비: 도커와 Compose 설치 확인

```bash
docker --version
docker compose version
```

두 번째 명령에서 `Docker Compose version v2.x.x`가 나오면 준비 완료입니다. 만약 `docker: 'compose' is not a docker command`라고 나온다면 Compose 플러그인이 없는 것입니다.

- **Ubuntu/Debian**: `sudo apt install docker-compose-plugin`
- **Windows/macOS**: Docker Desktop을 설치하면 함께 들어 있습니다.

또한 리눅스에서 `sudo` 없이 쓰려면 사용자를 docker 그룹에 넣습니다.

```bash
sudo usermod -aG docker $USER
# 로그아웃 후 다시 로그인해야 적용됩니다
```

> ⚠️ docker 그룹은 사실상 root 권한과 같습니다. 개인 PC나 신뢰하는 서버에서만 사용하세요.

---

## 📁 3. 프로젝트 구조 잡기

이 글에서 만들 예제의 최종 구조는 아래와 같습니다. 이대로 폴더를 만들고 파일을 채워 넣으면 바로 실행됩니다.

```text
my-stack/
├── docker-compose.yml
├── .env
├── nginx/
│   └── default.conf
├── html/
│   └── index.html
└── db/
    └── init/
        └── 01_schema.sql
```

```bash
mkdir -p my-stack/{nginx,html,db/init}
cd my-stack
```

---

## 📄 4. docker-compose.yml 해부하기

먼저 전체 파일을 보겠습니다. 아래 파일 하나가 이 글의 핵심입니다.

```yaml
services:
  web:
    image: nginx:alpine
    container_name: demo-web
    ports:
      - "8080:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./html:/usr/share/nginx/html:ro
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - demo-net

  db:
    image: postgres:17
    container_name: demo-db
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
      TZ: Asia/Seoul
    volumes:
      - db-data:/var/lib/postgresql/data
      - ./db/init:/docker-entrypoint-initdb.d:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped
    networks:
      - demo-net

  # 선택: 브라우저에서 DB를 들여다보는 도구
  adminer:
    image: adminer:6
    ports:
      - "8081:8080"
    depends_on:
      - db
    profiles: ["tools"]
    networks:
      - demo-net

volumes:
  db-data:

networks:
  demo-net:
    driver: bridge
```

이제 위에서부터 하나씩 뜯어보겠습니다.

### ① `services` — 컨테이너 한 대 = 서비스 하나

Compose v2에서는 최상위에 `version:`을 쓰지 않습니다. 예전 자료에 `version: "3.8"`이 붙어 있다면 지워도 됩니다. 요즘 도커는 `the attribute version is obsolete`라는 경고를 띄웁니다.

```yaml
# ❌ 요즘은 불필요 (경고만 발생)
version: "3.8"

services:
  web:
    ...
```

### ② `image` vs `build`

- `image: nginx:alpine` — 도커 허브에서 이미지를 받아 씁니다.
- `build: .` — 내 폴더의 `Dockerfile`로 직접 빌드합니다.

```yaml
  app:
    build:
      context: ./app
      dockerfile: Dockerfile
    image: myapp:1.0        # 빌드 결과에 이름을 붙일 수도 있습니다
```

둘을 함께 쓰면 "빌드는 직접 하되, 태그는 `myapp:1.0`으로"라는 뜻입니다.

### ③ `ports` — `호스트:컨테이너`

```yaml
    ports:
      - "8080:80"
```

내 PC의 8080번 포트를 컨테이너의 80번(Nginx 기본 포트)에 연결한다는 뜻입니다. 브라우저에서 `http://localhost:8080`으로 접속하면 Nginx가 응답합니다.

- **왼쪽이 호스트, 오른쪽이 컨테이너**입니다. 순서를 헷갈려서 "왜 80으로 접속이 안 되지?" 하는 경우가 정말 많습니다.
- `"127.0.0.1:8080:80"`처럼 IP를 앞에 붙이면 **외부에서 접근하지 못하게** 로컬에만 묶을 수 있습니다. DB 포트는 이렇게 닫아두는 것이 안전합니다.

### ④ `volumes` — 데이터를 컨테이너 밖에 두기

컨테이너는 지우면 안의 데이터도 함께 사라집니다. 그래서 두 종류의 볼륨을 씁니다.

| 종류 | 표기 | 쓰임 |
|---|---|---|
| 바인드 마운트 | `./html:/usr/share/nginx/html` | 내 PC의 폴더를 그대로 연결. 설정 파일·소스 수정 시 유용 |
| 이름 있는 볼륨 | `db-data:/var/lib/postgresql/data` | 도커가 관리. **DB 데이터는 반드시 이 방식** |

DB 데이터에 바인드 마운트를 쓰면 권한 문제(컨테이너 내부 UID와 호스트 UID 불일치)로 고생하기 쉽습니다. 이름 있는 볼륨을 쓰면 도커가 알아서 처리합니다.

끝에 붙는 `:ro`는 read-only, 즉 컨테이너가 그 파일을 수정하지 못하게 막는 옵션입니다. 설정 파일에는 붙여두는 습관이 좋습니다.

### ⑤ `environment`와 `.env` — 비밀번호를 파일에 숨기기

비밀번호를 yml에 그대로 적으면 Git에 올라갑니다. 그래서 `${변수명}`으로 참조하고, 실제 값은 `.env` 파일에 둡니다.

```bash
# .env
POSTGRES_USER=demo
POSTGRES_PASSWORD=change-me-please
POSTGRES_DB=demo
```

```gitignore
# .gitignore
.env
```

Compose는 **yml 파일과 같은 폴더의 `.env`를 자동으로 읽습니다.** 별도 옵션이 필요 없습니다. 팀원에게는 `.env.example`만 공유하고, 실제 값은 각자 채우게 하세요.

```bash
# .env.example
POSTGRES_USER=demo
POSTGRES_PASSWORD=여기에_비밀번호
POSTGRES_DB=demo
```

> 💡 `$${POSTGRES_USER}`처럼 `$`를 두 번 쓰는 이유: Compose가 먼저 변수를 치환해 버리면 컨테이너 안에서 쓸 수 없기 때문입니다. `$$`는 Compose에게 "이건 건드리지 말고 컨테이너로 넘겨라"라고 알려주는 탈출 표기입니다. healthcheck의 `test`에 특히 자주 필요합니다.

### ⑥ `depends_on` — 순서는 맞춰주지만, 준비까지 기다리지는 않는다

여기서 가장 많이 오해하는 부분입니다.

```yaml
    depends_on:
      - db            # ❌ db "컨테이너가 시작"되기만 기다림
```

PostgreSQL 컨테이너는 시작 직후 몇 초간 접속을 받지 못합니다. 이때 웹 애플리케이션이 붙으면 `connection refused`로 죽습니다. 그래서 **healthcheck와 조건부 depends_on**을 함께 씁니다.

```yaml
    depends_on:
      db:
        condition: service_healthy   # ✅ db가 healthy가 될 때까지 대기
```

```yaml
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 10
```

`pg_isready`는 PostgreSQL 이미지에 기본 포함된 상태 확인 명령입니다. 5초마다 확인해서 10번까지 재시도하므로, 넉넉히 50초까지 기다립니다.

### ⑦ `restart` — 서버가 재부팅돼도 알아서 살아나게

```yaml
    restart: unless-stopped
```

- `no` (기본) — 자동 재시작 안 함
- `always` — 항상 재시작 (수동으로 멈춰도 재시작됨)
- `unless-stopped` — **수동으로 멈춘 경우만 제외하고** 재시작. 실무에서 가장 무난합니다.

### ⑧ `networks` — 서비스 이름이 곧 주소

같은 네트워크에 있는 서비스는 **서비스 이름으로 서로를 찾을 수 있습니다**. IP를 외울 필요가 없습니다.

```nginx
proxy_pass http://app:8000;    # app이라는 이름이 DNS처럼 동작
```

Compose는 프로젝트용 네트워크를 자동으로 만들기 때문에, 사실 `networks` 항목을 생략해도 됩니다. 다만 명시해 두면 구조가 눈에 보이고, 다른 스택과 분리된다는 점이 분명해집니다.

---

## 🗂️ 5. 설정 파일 채우기

### nginx/default.conf

```nginx
server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location = /healthz {
        access_log off;
        default_type text/plain;
        return 200 "ok\n";
    }
}
```

나중에 파이썬이나 Node 앱을 붙일 때는 아래 블록을 추가하면 됩니다.

```nginx
    location /api/ {
        proxy_pass http://app:8000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
```

`/api/` 요청만 앱 컨테이너로 넘기고, 나머지는 Nginx가 정적 파일로 처리하는 구조입니다. 이렇게 하면 앱은 8000번 포트를 외부에 열 필요가 없습니다.

### html/index.html

```html
<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8">
  <title>Docker Compose 데모</title>
</head>
<body>
  <h1>Nginx + PostgreSQL, 한 번에 떴습니다 🎉</h1>
  <p>이 페이지는 Nginx 컨테이너가 서빙하고 있습니다.</p>
</body>
</html>
```

### db/init/01_schema.sql

`/docker-entrypoint-initdb.d`에 넣은 SQL은 **DB 볼륨이 비어 있을 때 최초 1회만** 실행됩니다. 이 점이 중요합니다. 스키마를 고쳐도 이미 데이터가 있으면 다시 돌지 않습니다.

```sql
CREATE TABLE IF NOT EXISTS visits (
    id         BIGSERIAL PRIMARY KEY,
    path       TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

INSERT INTO visits (path) VALUES ('/'), ('/about'), ('/');
```

---

## 🚀 6. 실행하고 확인하기

### 기동

```bash
docker compose up -d
```

- `-d`는 백그라운드 실행입니다. 빼면 로그가 화면에 붙어서 나옵니다.
- 처음 실행하면 이미지를 내려받느라 시간이 걸립니다.

### 상태 확인

```bash
docker compose ps
```

`STATUS`가 `Up (healthy)`로 바뀌면 정상입니다. `starting`에서 멈춰 있다면 healthcheck가 실패하고 있는 것이니 로그를 보세요.

```bash
docker compose logs -f db
```

`-f`는 실시간 추적, `--tail=100`을 붙이면 최근 100줄만 봅니다.

### 접속 확인

```bash
curl http://localhost:8080/
curl http://localhost:8080/healthz
```

브라우저로 `http://localhost:8080`을 열어도 됩니다.

### DB 들어가 보기

```bash
docker compose exec db psql -U demo -d demo
```

```sql
\dt                       -- 테이블 목록
SELECT * FROM visits;     -- 초기 데이터 확인
\q                        -- 나가기
```

`exec`는 **이미 실행 중인 컨테이너 안에서** 명령을 실행합니다. `run`은 새 컨테이너를 하나 더 띄우는 것이라 용도가 다릅니다. (예: `docker compose run --rm app python manage.py migrate`)

### GUI로 보고 싶다면 (선택)

`adminer`는 `profiles: ["tools"]`로 묶어 두었기 때문에 기본 실행에서는 뜨지 않습니다. 필요할 때만 프로필을 켭니다.

```bash
docker compose --profile tools up -d
# http://localhost:8081 → 서버: db, 사용자/비밀번호: .env 값, DB: demo
```

### 종료

```bash
docker compose down          # 컨테이너 + 네트워크 삭제 (볼륨은 유지)
docker compose down -v       # 볼륨까지 삭제 ← DB 데이터가 사라집니다!
```

> ⚠️ `down -v`는 정말 조심하세요. 운영 중인 DB라면 이 한 줄로 데이터가 날아갑니다. 습관적으로 `-v`를 붙이지 마세요.

### 설정이 제대로 해석되는지 미리 보기

```bash
docker compose config
```

변수 치환까지 끝난 최종 결과를 보여줍니다. "왜 환경 변수가 비어 있지?" 싶을 때 가장 먼저 쓸 명령입니다.

---

## 🧯 7. 자주 겪는 문제와 해결

### ① `Bind for 0.0.0.0:8080 failed: port is already allocated`

이미 누군가 그 포트를 쓰고 있습니다.

```bash
sudo ss -lntp | grep 8080     # 리눅스
lsof -i :8080                 # macOS
```

원인은 보통 (a) 이전에 띄운 컨테이너가 남아 있거나, (b) 다른 프로그램이 쓰고 있는 경우입니다.

```bash
docker compose down           # 이전 스택 정리
docker ps                     # 남은 컨테이너 확인
```

해결이 안 되면 호스트 포트만 바꾸면 됩니다: `"8090:80"`.

### ② `depends_on`을 걸었는데도 앱이 DB 연결에 실패

앞에서 설명한 대로, `depends_on`의 기본 동작은 **컨테이너 시작만** 기다립니다. `condition: service_healthy` + `healthcheck`를 쓰거나, 애플리케이션 쪽에 재시도 로직을 넣으세요. 실무에서는 **둘 다** 하는 것을 권합니다.

### ③ 비밀번호를 바꿨는데 그대로다

PostgreSQL 공식 이미지는 **데이터 볼륨이 비어 있을 때만** `POSTGRES_PASSWORD`로 사용자를 초기화합니다. 이미 데이터가 있으면 `.env`를 고쳐도 반영되지 않습니다.

- 개발 환경: `docker compose down -v`로 볼륨을 지우고 다시 시작
- 운영 환경: `ALTER USER ... WITH PASSWORD '...'`로 직접 변경

### ④ `01_schema.sql`을 수정했는데 반영이 안 된다

같은 이유입니다. `/docker-entrypoint-initdb.d`는 **최초 1회만** 실행됩니다. 스키마 변경은 별도의 마이그레이션 도구(Alembic, Flyway 등)로 관리하는 것이 정석입니다.

### ⑤ `no configuration file provided: not found`

`docker-compose.yml`이 없는 폴더에서 실행한 경우입니다. `docker compose`는 **현재 폴더부터 위로 올라가며** 파일을 찾습니다. `ls`로 파일 위치를 확인하거나 `-f`로 경로를 지정하세요.

```bash
docker compose -f /path/to/docker-compose.yml up -d
```

### ⑥ Nginx가 `502 Bad Gateway`

Nginx는 떴는데 뒤쪽 앱이 없거나 준비되지 않은 경우입니다.

```bash
docker compose logs --tail=50 app
docker compose ps
```

`proxy_pass`의 서비스 이름이 실제 서비스명과 같은지, 앱이 `0.0.0.0`에 바인딩되어 있는지 확인하세요. 앱이 `127.0.0.1`에만 바인딩되면 컨테이너 밖에서 접근할 수 없습니다.

### ⑦ 바인드 마운트한 파일이 컨테이너에서 안 보인다

- 상대 경로 `./html`은 **compose 파일 기준**입니다.
- Windows에서 Docker Desktop을 쓰는 경우, 공유 드라이브가 아니면 마운트가 비어 보일 수 있습니다.
- 컨테이너 안에서 파일을 수정했는데 호스트에 반영되지 않는다면 `:ro`가 붙어 있는지 확인하세요.

### ⑧ 셸 스크립트가 `exec format error` / `bad interpreter`

윈도우에서 편집한 `.sh` 파일의 줄바꿈이 CRLF로 저장된 경우입니다.

```bash
sed -i 's/\r$//' db/init/*.sh
```

### ⑨ 설정을 바꿨는데 반영이 안 된다

```bash
docker compose up -d          # 변경된 서비스만 재생성
docker compose restart web    # 재시작만 (환경변수 변경은 반영 안 됨)
```

**환경 변수 변경은 `restart`가 아니라 `up -d`(재생성)여야 반영됩니다.** 이 차이를 모르면 "왜 .env를 고쳤는데 그대로지?"로 한 시간을 날립니다.

---

## 🛡️ 8. 운영으로 가기 전 체크리스트

데모를 넘어 실제 서비스에 쓸 때는 아래를 점검하세요.

1. **DB 포트는 외부에 열지 않는다.** `ports` 대신 같은 네트워크 안에서만 통신하게 두세요.
2. **`.env`는 절대 Git에 올리지 않는다.** `.gitignore`에 추가하고, `.env.example`만 공유합니다.
3. **`restart: unless-stopped`를 붙인다.** 서버 재부팅 후 자동 복구됩니다.
4. **로그에 용량 제한을 건다.** 아래처럼 서비스별로 지정할 수 있습니다.

```yaml
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

5. **백업은 볼륨이 아니라 덤프로.** 볼륨은 같은 디스크에 있으므로 디스크가 죽으면 함께 사라집니다.

```bash
docker compose exec -T db pg_dump -U demo demo > backup_$(date +%F).sql
```

6. **이미지 태그는 고정한다.** `latest`는 언제 바뀔지 모릅니다. 운영에서는 `postgres:17.12`처럼 구체적인 버전을 쓰세요.

---

## 📝 마치며

정리하겠습니다.

- `docker-compose.yml`은 **실행 설정을 코드로 남기는 도구**입니다. 재현성과 협업 측면에서 `docker run`보다 압도적으로 유리합니다.
- 핵심 키는 다섯 개입니다: `services`, `ports`, `volumes`, `environment`, `depends_on`.
- **`depends_on`은 준비 완료를 기다리지 않습니다.** `healthcheck` + `condition: service_healthy`를 함께 쓰세요.
- DB 데이터는 **이름 있는 볼륨**에, 설정 파일은 **바인드 마운트 + `:ro`** 에.
- `.env`로 비밀번호를 분리하고, `.gitignore`에 꼭 넣으세요.
- `docker compose down -v`는 데이터를 지웁니다. 손가락이 미끄러지지 않도록 조심하세요.

다음 글에서는 이렇게 띄운 스택을 **서버 재부팅 후에도 자동으로 살아 있게** 만드는 방법, 즉 `systemd` 유닛 등록과 `docker compose` 자동 시작 설정을 다뤄보겠습니다. 오늘 함께 발행한 [systemd 무중단 서비스 가이드](https://kig2929kig.github.io/linux/linux-systemd-service/)를 먼저 읽어두시면 흐름이 자연스럽게 이어집니다. 오늘도 즐거운 컨테이너 생활 하세요! 🐳
