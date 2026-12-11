---
layout: single
title: "도커 용량 부족: prune 정리법"
excerpt: "도커 용량 부족을 docker system df로 진단하고 prune, 빌드 캐시 삭제, daemon.json 로그 제한으로 디스크를 확보하는 법을 정리했습니다."
classes: wide
toc: true
date: 2026-12-11 09:09:53 +0900
categories: ["블로그 & DevOps"]
tags: [도커, 리눅스, 서버 구축, 트러블슈팅]
---

> **한눈에 보기**
> 1. **진단**: `docker system df -v` 로 이미지·컨테이너·볼륨·빌드 캐시 중 어디가 큰지 먼저 봅니다.
> 2. **정리**: `docker container prune` → `docker image prune` → `docker builder prune` 순서로 좁게 지우고, 급하면 `docker system prune` 을 씁니다.
> 3. **예방**: `daemon.json` 에 `log-opts`(`max-size`, `max-file`)를 넣어 로그가 무한정 자라지 않게 막습니다.
> 4. **확인**: 정리했는데 `df -h` 가 안 줄면, 삭제된 파일을 붙잡고 있는 프로세스(`lsof +L1`)를 찾습니다.

```text
 호스트 디스크 (df -h 가 보여 주는 숫자)
 └─ /var/lib/docker                ← 도커가 쓰는 전체 공간
    ├─ overlay2/                   이미지 레이어 + 컨테이너 쓰기 레이어
    ├─ containers/<id>/            컨테이너 설정 + json-file 로그
    ├─ volumes/                    볼륨 (이름 있는 것 · 익명)
    └─ buildkit/                   빌드 캐시 (BuildKit)

 docker system df  →  Images / Containers / Local Volumes / Build Cache
```

안녕하세요! 오늘은 도커를 쓰다 보면 어느 순간 반드시 만나게 되는 **`no space left on device`(디스크 용량 부족)** 상황을 다뤄 보겠습니다.

도커는 참 편리한 도구인데, 기본값이 **"지우지 않는 쪽"** 으로 맞춰져 있습니다. 공식 문서도 "도커는 이미지·컨테이너·볼륨·네트워크·빌드 캐시를 명시적으로 요청하기 전까지 거의 지우지 않는 보수적인 방식을 쓴다"고 설명합니다. 그 덕분에 실수로 데이터를 날리는 일은 적지만, 대신 몇 달 쓰고 나면 디스크가 조용히 가득 찹니다.

특히 위험한 것은 **로그**입니다. 도커의 기본 로그 드라이버인 `json-file` 은 기본값이 **회전 없음(무제한)** 입니다. 트래픽이 몰리는 컨테이너 하나가 하루에 수십 GB짜리 로그를 만들 수도 있다는 뜻입니다.

이 글은 세 단계로 진행합니다.

1. 어디에 쌓였는지 **정확히 진단**하기 (`docker system df`)
2. 목적별로 **안전하게 지우기** (prune 계열 명령)
3. 다시 안 커지게 **막기** (`daemon.json` 로그 제한, 정기 정리)

중간에 "지웠는데 용량이 안 줄어요"라는 상황도 따로 정리했습니다. 실제로 이게 가장 많이 나오는 질문입니다.

---

## 1. `no space left on device` — 도커가 낸 오류가 아닙니다

먼저 오해를 하나 풀고 가겠습니다. 이 메시지는 도커가 만든 문장이 아니라, **호스트 운영체제가 "디스크에 더 못 쓴다"고 알려 준 것**입니다. 리눅스의 `ENOSPC` 오류가 도커를 거쳐 올라온 것이지요.

그래서 메시지 모양이 상황마다 다릅니다. 대략 이런 형태를 만나게 됩니다.

```text
docker: Error response from daemon: ... : no space left on device
failed to solve: ... no space left on device
Error: failed to create containerd task: ... : no space left on device
```

`docker run` 이 안 될 때도 있고, 이미지는 잘 받아지는데 컨테이너만 안 뜰 때도 있고, 빌드 중반에만 터질 때도 있습니다. 어느 쪽이든 **첫 번째 행동은 같습니다. 호스트에서 디스크를 확인하는 것**입니다.

```bash
df -h
df -i          # inode 고갈도 같은 메시지를 냅니다
```

여기서 두 가지를 봅니다.

- **`/`(루트) 또는 `/var` 의 `Use%` 가 100%에 가까운가** → 공간 부족
- **`df -i` 의 `IUse%` 가 100%인가** → 공간은 남았는데 inode가 없어서 실패하는 경우

`df -h` 는 멀쩡한데 `df -i` 가 100%라면 지울 파일을 찾는 게 아니라 **작은 파일이 너무 많은 디렉터리**(예: 로그 조각, 빌드 캐시)를 찾아야 합니다. 이 경우 `docker system prune` 이 특히 효과가 큽니다.

> **`/var/lib/docker` 가 어디인지 확인하는 명령**
>
> 배포판이나 설정에 따라 도커의 데이터 위치가 다를 수 있습니다. 아래 한 줄로 확인하세요.
>
> ```bash
> docker info --format '{% raw %}{{.DockerRootDir}}{% endraw %}'
> ```
>
> 기본값은 리눅스에서 `/var/lib/docker` 입니다.

---

## 2. 어디에 쌓였는지 먼저 본다: `docker system df`

무작정 지우기 전에 진단입니다. 도커가 스스로 계산한 사용량을 보여 주는 명령이 `docker system df` 입니다.

```bash
docker system df
```

출력은 네 줄입니다(값은 환경마다 다르며, 아래는 구조를 보여 주기 위한 예시입니다).

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          34        10        17.98GB   14.46GB (80%)
Containers      10        9         192.5kB   49.15kB (25%)
Local Volumes   47        8         2.91GB    1.68GB (58%)
Build Cache     87        0         7.45GB    5.12GB
```

읽는 법은 이렇습니다.

| 열 | 의미 |
|---|---|
| `TOTAL` | 해당 종류의 전체 개수 |
| `ACTIVE` | 지금 실제로 쓰이는 개수 (이미지는 컨테이너가 참조 중인 것, 볼륨은 연결된 것) |
| `SIZE` | 차지하는 용량 |
| `RECLAIMABLE` | 지울 수 있는 용량(추정치)과 비율 |

여기서 **`RECLAIMABLE` 이 큰 줄이 범인**입니다. 위 예시라면 이미지 14.46GB와 빌드 캐시 5.12GB가 후보입니다.

> **주의**: `RECLAIMABLE` 은 "지우면 이만큼 비워진다"는 **추정치**입니다. 이미지 레이어를 여러 이미지가 공유하고 있으면, 그 이미지를 지워도 실제로 회수되는 공간은 표시보다 작습니다. 그래서 아래 `-v` 옵션이 필요합니다.

### 2-1. `-v` 로 이미지별 공유/고유 크기 보기

```bash
docker system df -v
```

이 명령은 네 종류를 각각 상세 표로 펼쳐 줍니다. 이미지 표에는 이런 열이 추가됩니다.

```text
Images space usage:

REPOSITORY   TAG      IMAGE ID       CREATED        SIZE      SHARED SIZE   UNIQUE SIZE   CONTAINERS
my-app       latest   b2789dd875bf   6 minutes ago  11MB      11MB          5B            0
alpine       latest   4e38e38c8ce0   9 weeks ago    4.8MB     0B            4.8MB         1
```

- `SHARED SIZE` : 다른 이미지와 **공유하는** 레이어 크기
- `UNIQUE SIZE` : 그 이미지만 쓰는 크기
- `SIZE` : 둘의 합(가상 크기)

`my-app` 을 지우면 `UNIQUE SIZE` 인 5바이트만 회수됩니다. `SHARED` 가 큰 이미지는 지워도 디스크가 거의 안 줄어든다는 뜻이니, **어떤 이미지를 지울지 고를 때 `UNIQUE SIZE` 를 보세요.**

컨테이너 표의 `SIZE` 는 **쓰기 레이어(컨테이너 안에서 바뀐 부분)** 크기입니다. `docker ps -s` 로도 같은 값을 볼 수 있습니다.

### 2-2. `docker system df` 가 못 보는 것

이 명령이 만능은 아닙니다. 두 가지 사각지대가 있습니다.

1. **외부 빌더의 캐시**: `docker buildx create` 로 따로 만든 빌더나 원격 빌더를 쓴다면, 그 캐시는 `/var/lib/docker` 밖에 있을 수 있어 `docker system df` 에 안 잡힙니다. 이때는 `docker buildx du` 로 확인합니다.
2. **컨테이너 로그**: 로그 파일은 `containers/<id>/` 아래에 쌓이는데, 위 네 항목에 별도 줄로 나오지 않습니다. 용량이 안 맞으면 7장의 `du` 방법으로 직접 확인하세요.

---

## 3. 도커가 디스크를 쓰는 곳, 그리고 각각을 지우는 명령

도커가 디스크를 쓰는 곳은 크게 네 군데(이미지 레이어, 컨테이너 쓰기 레이어, 볼륨, 빌드 캐시)이고, 여기에 컨테이너 로그가 더해집니다. **지우는 명령도 각각 다르니** 이 대응 관계만 외우면 절반은 끝납니다.

| 저장 위치 | 무엇이 쌓이나 | 지우는 명령 |
|---|---|---|
| `overlay2/` (이미지 레이어) | pull·build 한 이미지 | `docker image prune` |
| `overlay2/` (쓰기 레이어) | 컨테이너가 만든 변경분 | `docker container prune` |
| `volumes/` | DB 데이터, 업로드 파일 | `docker volume prune` |
| `buildkit/` | 빌드 캐시 | `docker builder prune` |
| `containers/<id>/*.log` | 표준 출력 로그 | 6장의 로그 제한 설정 |

한 번에 훑고 싶으면 `docker system prune` 이 위 항목 중 대부분을 묶어서 처리합니다. 다만 **기본값이 지우지 않는 것**이 있으니, 명령별로 정확히 알아 두겠습니다.

### 3-1. `docker container prune` — 멈춘 컨테이너

컨테이너를 `stop` 해도 자동으로 사라지지 않습니다(`--rm` 으로 실행하지 않았다면). **멈춘 컨테이너의 쓰기 레이어도 디스크를 차지합니다.**

```bash
docker container prune                # 확인 프롬프트가 뜹니다
docker container prune -f             # 프롬프트 없이
docker container prune -f --filter "until=24h"   # 24시간 넘은 것만
```

`--filter until=24h` 는 "지금으로부터 24시간 **이전에 만들어진** 컨테이너"를 뜻합니다(`10m`, `1h30m`, `2017-01-04T00:00:00` 같은 형식 지원).

> **주의**: `docker compose stop` 으로 멈춰 둔 컨테이너도 "멈춘 컨테이너"입니다. prune으로 지우면 다음 `up` 때 새로 만들어지고, **볼륨 밖에만 있던 데이터**(컨테이너 안에 직접 쓴 파일)는 사라집니다. 잠깐 내려 둔 서비스가 있다면 `docker ps -a` 로 먼저 확인하세요.

### 3-2. `docker image prune` — `-a` 의 의미가 중요합니다

```bash
docker image prune          # dangling 이미지만
docker image prune -a       # 컨테이너가 하나도 안 붙은 모든 이미지
```

- **dangling 이미지**: 태그가 없고 어떤 컨테이너도 참조하지 않는 이미지. 새로 빌드하면서 이전 `latest` 가 밀려나면 이렇게 됩니다.
- **`-a`**: "컨테이너가 최소 하나도 연결되지 않은" 이미지를 전부 지웁니다. **태그가 붙은 이미지도 포함**됩니다.

그래서 운영 서버에서 `-a` 를 쓰면 다음 배포 때 이미지를 다시 받아야 합니다(빌드가 오래 걸리는 이미지라면 체감이 큽니다). 또 하나의 함정은, **멈춘 컨테이너도 이미지를 "참조 중"으로 칩니다.** 이미지가 안 지워진다면 `docker ps -a` 로 멈춘 컨테이너를 먼저 확인하고 `container prune` 을 먼저 실행하세요.

기간으로 제한할 수도 있습니다.

```bash
docker image prune -a -f --filter "until=240h"   # 10일 넘은 이미지만
```

### 3-3. `docker volume prune` — 가장 위험한 명령

볼륨은 **DB 데이터·업로드 파일이 실제로 들어 있는 곳**입니다. 공식 문서도 "볼륨은 자동으로 절대 지워지지 않는다. 지우면 데이터가 파괴되기 때문"이라고 못 박고 있습니다.

```bash
docker volume prune            # 익명 볼륨만
docker volume prune -a         # 이름 있는 볼륨까지 (아주 위험)
```

기본 동작이 **익명 볼륨만** 지운다는 점을 기억하세요. `docker run -v /data` 처럼 이름 없이 만든 볼륨이 대상이고, `docker compose` 의 named volume(`db_data` 같은 것)은 기본으로는 **남습니다.** "볼륨을 지웠는데 용량이 그대로다" 싶으면 이 때문입니다.

> **경고**: 이름 있는 볼륨을 지우기 전에 `docker volume ls` 와 `docker volume inspect <이름>` 으로 무엇인지 확인하세요. 그리고 **백업이 있는지** 먼저 확인하는 습관을 권합니다. `docker compose down -v` 도 같은 이유로 위험합니다(`-v` 가 볼륨을 지웁니다).

### 3-4. `docker builder prune` — 빌드 캐시

요즘 도커는 BuildKit이 기본이라 빌드 캐시가 꽤 크게 쌓입니다. 여러 번 빌드한 개발 PC에서는 이게 가장 큰 항목인 경우도 많습니다.

```bash
docker builder prune                    # dangling 캐시
docker builder prune -a                 # 사용 중이 아닌 캐시 전부
docker builder prune -f --filter "until=72h"   # 3일 넘게 안 쓴 것만
```

`docker builder prune` 과 `docker buildx prune` 은 같은 일을 하는 명령입니다(현재 CLI에서 `builder` 하위 명령이 buildx로 연결됩니다). 최근 CLI에서는 용량 기준 옵션도 쓸 수 있습니다.

```bash
docker buildx du                                   # 빌더별 캐시 사용량
docker buildx prune -f --filter "until=24h"
docker buildx prune -f --max-used-space 10gb       # 캐시를 10GB까지만 유지
```

`--max-used-space` 는 "캐시가 이 값을 넘으면 오래 안 쓴 것부터 지운다"는 뜻이고, `--min-free-space` 는 "정리 후 최소 이만큼의 여유 공간을 확보한다"는 뜻입니다. 디스크가 작은 서버에서 유용합니다.

BuildKit에는 자체 정리(GC) 정책도 있습니다. 공식 문서 기준으로 **다시 만들 수 있는 캐시(로컬 소스, git 체크아웃, cache mount)는 48시간, 그 밖의 캐시는 60일**이 지나면 정리 대상이 됩니다. 즉 아주 방치되지는 않지만, 그 전에 디스크가 차면 사람이 손을 대야 합니다.

### 3-5. `docker system prune` — 한 번에, 대신 범위를 알고

```bash
docker system prune                              # 멈춘 컨테이너 + 미사용 네트워크 + dangling 이미지 + 미사용 빌드 캐시
docker system prune -a                           # 위 + 태그된 미사용 이미지까지
docker system prune -a --volumes                 # 위 + 익명 볼륨까지
docker system prune -f --filter "until=24h"      # 24시간 넘은 것만
```

동작을 정리하면 이렇습니다.

- **볼륨은 기본으로 지우지 않습니다.** `--volumes` 를 붙여도 **익명 볼륨만** 지웁니다. 이름 있는 볼륨까지 지우려면 `docker volume prune -a` 를 따로 써야 합니다.
- **빌드 캐시는 항상 정리 대상에 포함**됩니다. `RUN --mount=type=cache` 로 만든 캐시 마운트까지 포함된다고 문서에 적혀 있습니다. 그래서 "빌드 캐시만 지우고 싶다"면 `system prune` 대신 `builder prune` 을 쓰는 게 맞습니다.
- `-a` 를 붙이면 태그된 이미지까지 지웁니다. 개발 PC에서는 편하고, 운영 서버에서는 신중해야 합니다.
- `--filter until` 은 **컨테이너·이미지·네트워크**에만 적용됩니다. 볼륨에는 적용되지 않습니다.

### 3-6. `docker network prune` — 디스크보다는 iptables 정리

네트워크는 디스크를 거의 쓰지 않지만, 미사용 네트워크가 쌓이면 `iptables` 규칙과 브리지 장치가 남습니다. 디스크 정리와는 별개로 가끔 정리해 주면 좋습니다.

```bash
docker network prune -f
```

---

## 4. 안전한 실행 순서 (개발 PC vs 운영 서버)

같은 명령이라도 어디서 쓰느냐에 따라 위험이 다릅니다. 제가 권하는 순서는 **"좁은 것부터"** 입니다.

### 4-1. 개발 PC·개인 서버: 편하게

```bash
# 1) 진단
docker system df

# 2) 안전한 것부터
docker container prune -f
docker image prune -f
docker builder prune -f

# 3) 그래도 부족하면 한 번에
docker system prune -a

# 4) 마지막 수단 (볼륨은 데이터입니다)
docker volume prune -a
```

### 4-2. 운영 서버: 범위를 반드시 제한

운영 서버에서는 `-a` 와 `--volumes` 를 기본값처럼 쓰지 마세요. 대신 **기간 필터**로 제한합니다.

```bash
docker container prune -f --filter "until=72h"
docker image prune -a -f --filter "until=720h"    # 30일 넘은 이미지만
docker builder prune -f --filter "until=168h"     # 7일 넘은 캐시만
```

이렇게 하면 "어제 배포한 이미지"나 "방금 재시작한 컨테이너"는 건드리지 않습니다.

### 4-3. 정기 정리 스크립트

매번 손으로 하기 번거로우니 스크립트로 만들어 두면 좋습니다. 로그를 남기고, 전후 용량을 비교하도록 했습니다.

```bash
#!/usr/bin/env bash
# /usr/local/bin/docker-cleanup.sh
set -euo pipefail

echo "===== $(date '+%Y-%m-%d %H:%M:%S') ====="
df -h /var/lib/docker | tail -n 1
docker system df

docker container prune -f --filter "until=72h"
docker image prune -f                              # dangling 이미지
docker builder prune -f --filter "until=168h"

echo "----- after -----"
docker system df
df -h /var/lib/docker | tail -n 1
```

```bash
sudo chmod +x /usr/local/bin/docker-cleanup.sh
```

cron에 걸려면 이렇게 한 줄 추가합니다(매주 일요일 04:30).

```bash
30 4 * * 0 /usr/local/bin/docker-cleanup.sh >> /var/log/docker-cleanup.log 2>&1
```

cron이 조용히 실패하는 이유와 로그 확인법은 [crontab 실행 안됨: 로그 확인법](/linux/crontab-troubleshooting-log-path-guide/)에 정리 해 두었습니다. systemd 타이머 쪽이 편하시다면 [systemd 서비스 등록 글](/linux/linux-systemd-service/)의 timer 부분을 참고하세요.

---

## 5. 진짜 범인이 로그일 때: `daemon.json` 로그 제한

여기까지 해도 계속 용량이 차오른다면, 원인은 대개 **로그**입니다. 도커 기본 설정은 이렇게 되어 있습니다.

- 기본 로그 드라이버: `json-file`
- `max-size` 기본값: **-1 (무제한)**
- `max-file` 기본값: 1
- 즉, **회전이 전혀 없습니다.** 컨테이너가 뱉는 만큼 그대로 쌓입니다.

공식 문서도 이 점을 명시적으로 경고합니다. "기본 `json-file` 드라이버는 로그 회전을 하지 않아, 출력이 많은 컨테이너가 상당한 디스크를 쓰고 디스크 고갈로 이어질 수 있다."

### 5-1. 설정 파일 고치기

`/etc/docker/daemon.json` 에 아래를 넣습니다(파일이 없으면 새로 만듭니다).

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

이 설정이면 컨테이너 하나의 로그는 **최대 3개 파일 × 10MB = 30MB** 에서 멈춥니다.

적용:

```bash
sudo systemctl restart docker
```

> **숫자도 따옴표로!** `log-opts` 의 값은 **반드시 문자열**이어야 합니다. `"max-file": 3` 처럼 숫자로 쓰면 dockerd가 설정을 읽지 못해 시작에 실패합니다(대표적으로 `json: cannot unmarshal number ...` 오류). `"max-file": "3"` 처럼 따옴표를 붙이세요.

> **적용 범위**: 이 설정은 **새로 만드는 컨테이너부터** 적용됩니다. 이미 실행 중인 컨테이너는 만들 때의 설정을 그대로 유지합니다. 기존 컨테이너에도 적용하려면 그 컨테이너를 **다시 만들어야** 합니다(아래 5-4).

### 5-2. `json-file` vs `local` — 무엇을 고를까

로그를 밖으로 수집하지 않고 `docker logs` 로만 본다면, 요즘은 `local` 드라이버가 더 낫습니다.

```json
{
  "log-driver": "local",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

| 항목 | `json-file` | `local` |
|---|---|---|
| 기본 `max-size` | -1 (무제한) | 20m |
| 기본 `max-file` | 1 | 5 |
| 기본 회전 | 없음 | 있음 (약 100MB/컨테이너) |
| 회전 로그 압축 | `compress` 기본 false | 기본 true |
| 형식 | JSON 텍스트 | 독자 포맷(오버헤드 적음) |

`local` 은 기본값만으로 컨테이너당 약 100MB(20MB × 5개)에서 멈추고 압축도 합니다. 다만 로그를 JSON으로 파싱해 외부로 보내는 파이프라인이 있다면 `json-file` 유지가 맞습니다. 도커 공식 문서도 "디스크 고갈을 막으려면 `local` 을 쓰라"고 권하면서, 호환성 때문에 `json-file` 이 기본으로 남아 있다고 설명합니다.

### 5-3. 컨테이너별로 다르게 주기

컨테이너 하나만 시끄럽다면 그 컨테이너에만 옵션을 줄 수 있습니다.

```bash
docker run -d \
  --log-driver json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  --name web my-app:latest
```

Docker Compose라면 서비스 아래에 이렇게 적습니다.

```yaml
services:
  web:
    image: my-app:latest
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

컴포즈 파일 전체 구조가 궁금하다면 [Docker Compose 입문](/%EB%B8%94%EB%A1%9C%EA%B7%B8%20&%20devops/docker-compose-guide/) 글을 참고하세요.

로그가 아예 필요 없는 컨테이너(헬스체크용 등)라면 `--log-driver none` 도 선택지입니다. 단, 이 경우 `docker logs` 로 아무것도 볼 수 없습니다.

### 5-4. 이미 커진 로그 파일 처리

설정을 바꿔도 기존 파일은 그대로 남아 있습니다. 두 가지 방법이 있습니다.

**(1) 컨테이너를 다시 만들기 — 권장**

```bash
docker compose up -d --force-recreate
```

컴포즈 파일에 `logging` 을 넣어 두었다면 이 명령으로 새 설정이 적용된 컨테이너가 만들어지고, 기존 컨테이너의 로그 파일도 함께 정리됩니다.

**(2) 응급처치: 로그 파일 비우기**

당장 디스크가 꽉 차서 재생성할 여유가 없을 때만 쓰는 방법입니다.

```bash
# 컨테이너 이름이 web 일 때
LOG=$(docker inspect --format '{% raw %}{{.LogPath}}{% endraw %}' web)
sudo truncate -s 0 "$LOG"
```

이렇게 하면 공간은 즉시 회수되고, 도커는 같은 파일에 계속 씁니다.

> **경고**: 도커 공식 문서는 `json-file`·`local` 드라이버의 로그 파일에 대해 "이 파일들은 도커 데몬만 접근하도록 설계되었고, 외부 도구로 건드리면 로깅 시스템이 꼬일 수 있다"고 경고합니다. 그러니 `truncate` 는 **응급처치로만** 쓰고, 곧바로 로그 제한을 건 컨테이너로 다시 만드세요. 로그 파일을 `rm` 으로 지우는 것은 더 나쁩니다(데몬이 이미 열어 둔 파일을 가리키게 됩니다).

### 5-5. 지금 설정이 어떻게 되어 있는지 확인

```bash
# 데몬 기본 드라이버
docker info --format '{% raw %}{{.LoggingDriver}}{% endraw %}'

# 컨테이너별 드라이버와 옵션
docker inspect -f '{% raw %}{{.HostConfig.LogConfig.Type}} {{json .HostConfig.LogConfig.Config}}{% endraw %}' web
```

두 번째 명령의 출력이 `json-file map[]` 처럼 나오면 **로그 제한이 걸려 있지 않다**는 뜻입니다.

---

## 6. 지웠는데 용량이 안 줄 때 — 원인 다섯 가지

`docker system prune` 을 돌렸는데 `df -h` 가 그대로인 경우가 있습니다. 자주 나오는 원인 다섯 가지와, 절대 하면 안 되는 한 가지를 정리했습니다.

### 6-1. 삭제된 파일을 프로세스가 붙잡고 있다

리눅스에서는 **파일을 지워도 그 파일을 열고 있는 프로세스가 있으면 공간이 회수되지 않습니다.** 컨테이너 안에서 큰 로그를 `rm` 했는데 호스트 용량이 그대로인 전형적인 경우입니다.

```bash
sudo lsof +L1 | grep -i docker      # 링크 수가 1 미만 = 삭제된 파일
sudo lsof | grep -i deleted | head
```

특정 프로세스만 보고 싶다면:

```bash
sudo ls -l /proc/<PID>/fd | grep deleted
```

해결은 **그 프로세스를 재시작**하는 것입니다.

```bash
docker restart web
```

### 6-2. 이미지 레이어를 다른 이미지와 공유하고 있다

2장에서 본 `SHARED SIZE` 문제입니다. `docker system df -v` 에서 `UNIQUE SIZE` 가 작은 이미지는 지워도 회수량이 거의 없습니다.

### 6-3. 컨테이너 안에서 지운 파일은 아래 레이어에 그대로 남는다

컨테이너 파일시스템은 이미지 레이어 위에 쓰기 레이어를 얹은 구조입니다. 컨테이너 안에서 파일을 지우면 **"지웠다"는 표시(whiteout)만** 쓰기 레이어에 남고, 원본은 읽기 전용 레이어에 그대로 있습니다. 그래서 컨테이너 안에서 `du` 로 확인해도 용량이 안 줄어 보입니다.

해결은 컨테이너를 **다시 만드는 것**입니다.

```bash
docker compose up -d --force-recreate
```

### 6-4. inode가 고갈됐다

`df -h` 는 여유가 있는데 계속 `no space left on device` 가 난다면 inode를 보세요.

```bash
df -i
```

`IUse%` 가 100%라면 작은 파일을 대량으로 만드는 무언가(로그 회전 조각, 빌드 캐시)를 정리해야 합니다.

### 6-5. Docker Desktop의 가상 디스크

macOS·Windows의 Docker Desktop은 리눅스 VM 안에서 도커를 돌립니다. 내부에서 prune으로 공간을 비워도 **가상 디스크 파일 자체는 바로 줄지 않습니다.** 이 경우 Docker Desktop 설정에서 디스크 이미지를 정리(compact/reset)하거나, `docker system prune` 후 재시작이 필요합니다. 리눅스 서버와 증상이 다르니 헷갈리지 마세요.

### 그리고 절대 하지 말 것: `/var/lib/docker` 직접 삭제

`sudo rm -rf /var/lib/docker/overlay2/*` 같은 명령은 **도커를 깨뜨립니다.** 도커는 이 디렉터리의 메타데이터와 실제 파일이 정확히 맞아떨어져야 동작합니다. 디스크가 꽉 차서 도커가 아예 안 뜨는 최악의 상황이 아니라면, 반드시 위의 prune 명령을 쓰세요.

---

## 7. 근본 대책: 디스크를 옮기고, 자동으로 정리하기

### 7-1. 도커 데이터 위치 옮기기 (`data-root`)

루트 파티션이 작은데 다른 디스크가 남아 있다면, 도커의 데이터 디렉터리를 옮기는 것이 가장 확실합니다.

`/etc/docker/daemon.json`:

```json
{
  "data-root": "/mnt/data/docker"
}
```

절차는 이렇습니다. **반드시 도커를 멈추고** 복사하세요.

```bash
sudo systemctl stop docker docker.socket
sudo mkdir -p /mnt/data/docker
sudo rsync -aHAX /var/lib/docker/ /mnt/data/docker/
# 위 daemon.json 수정 후
sudo systemctl start docker
docker info --format '{% raw %}{{.DockerRootDir}}{% endraw %}'
```

- `-aHAX` 는 하드링크·확장 속성까지 보존합니다. `overlay2` 는 하드링크를 쓰므로 이 옵션이 필요합니다.
- 컨테이너와 이미지가 그대로 보이는지 확인한 뒤에 원래 디렉터리를 지우세요.
- 옮길 곳은 `overlay2` 를 지원하는 파일시스템(ext4, xfs 등)이어야 합니다. NFS나 일부 네트워크 파일시스템은 권장되지 않습니다.

### 7-2. 자동 정리 + 로그 제한 조합

정리만으로는 다시 차오릅니다. **로그 제한(5장) + 기간 필터 정리(4-3)** 를 같이 걸어 두는 것이 답입니다.

정리 요약:

| 증상 | 첫 번째 확인 | 처방 |
|---|---|---|
| 이미지가 많다 | `docker system df` 의 Images | `docker image prune -a --filter "until=720h"` |
| 멈춘 컨테이너가 쌓였다 | `docker ps -a` | `docker container prune` |
| 빌드 캐시가 크다 | `docker buildx du` | `docker builder prune --filter "until=72h"` |
| DB·업로드가 크다 | `docker system df -v` 의 Volumes | 볼륨 백업 후 정리 (신중히) |
| 계속 차오른다 | `du -sh /var/lib/docker/containers` | `daemon.json` 로그 제한 |
| 지웠는데 안 줄어든다 | `df -h` vs `lsof +L1` | 프로세스 재시작 / 컨테이너 재생성 |

---

## 8. 자주 하는 실수 정리

| 실수 | 결과 | 이렇게 하세요 |
|---|---|---|
| 운영 서버에서 `docker system prune -a` | 태그된 이미지까지 삭제, 다음 배포가 느려짐 | `--filter "until=720h"` 로 기간 제한 |
| `docker system prune --volumes` | 익명 볼륨 삭제 | 이름 있는 볼륨까지 지우려면 별도 명령, 백업 먼저 |
| `docker compose down -v` | 볼륨(=DB 데이터) 삭제 | `-v` 없이 `down` |
| `docker image prune` 만 실행 | dangling만 지워서 용량 그대로 | `-a` 또는 컨테이너 정리 먼저 |
| `daemon.json` 에 `"max-file": 3` | dockerd 시작 실패 | `"max-file": "3"` 문자열로 |
| 로그 설정 후 기존 컨테이너 방치 | 계속 무제한으로 쌓임 | `up -d --force-recreate` |
| `/var/lib/docker` 직접 삭제 | 도커 깨짐 | prune 명령만 사용 |
| `docker system df` 만 믿기 | 외부 빌더 캐시·로그를 놓침 | `docker buildx du`, `du -sh` 병행 |

> 참고로 `docker system df` 의 숫자와 `du` 의 숫자가 정확히 일치하지 않는 것은 정상입니다. 같은 레이어를 여러 이미지가 하드링크로 공유하고, 도커는 "객체 크기"를, `du` 는 "파일 크기"를 세기 때문입니다. **추세를 보는 용도**로 쓰세요.

---

## 9. 마무리: 오늘 바로 해볼 체크리스트

정리하면 이렇습니다.

1. `df -h` 와 `df -i` 로 호스트 상태를 확인한다.
2. `docker system df` 로 네 항목 중 범인을 찾는다(이미지·컨테이너·볼륨·빌드 캐시).
3. 좁은 것부터 지운다: `container prune` → `image prune` → `builder prune`.
4. 볼륨은 데이터다. 백업 없이 `-a` 를 쓰지 않는다.
5. `daemon.json` 에 `max-size`·`max-file` 을 넣고, 컨테이너를 다시 만들어 적용한다.
6. 지웠는데 안 줄면 `lsof +L1` 로 삭제된 파일을 붙잡은 프로세스를 찾는다.
7. 정기 정리 스크립트를 cron이나 systemd 타이머에 건다.

도커 용량 문제는 "무엇이 큰지 모른 채 지우는 것"이 가장 위험합니다. 진단 한 번, 좁은 정리 한 번, 로그 제한 한 줄. 이 세 가지면 대부분의 상황이 해결됩니다.

서버 운영과 이어지는 글로는 [systemd로 서비스 24시간 유지하기](/linux/linux-systemd-service/), [crontab 로그 확인법](/linux/crontab-troubleshooting-log-path-guide/), [Docker Compose 입문](/%EB%B8%94%EB%A1%9C%EA%B7%B8%20&%20devops/docker-compose-guide/)을 함께 보시면 좋습니다. 오늘도 쾌적한 서버 생활 되세요!
