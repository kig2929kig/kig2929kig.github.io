---
layout: single
title: "Dockerfile 멀티스테이지 빌드"
excerpt: "Dockerfile 멀티스테이지 빌드로 Go 서버를 scratch 이미지에 담는 COPY --from과 빌드 캐시, 오류 해결을 정리했습니다."
classes: wide
toc: true
date: 2026-12-28 09:21:13 +0900
categories: ["블로그 & DevOps"]
tags: [도커, 서버 구축, 개발 환경, 트러블슈팅]
---

> **한눈에 보기**
> - **빌드 단계**: `FROM golang:1.27-alpine AS builder`에서 `CGO_ENABLED=0 go build`로 정적 바이너리 만들기
> - **실행 단계**: `FROM scratch` + `COPY --from=builder /out/status-api /usr/local/bin/status-api`
> - **빌드·실행**: `docker build -t status-api:1.0.0 .` → `docker run -d -p 8080:8080 status-api:1.0.0`
> - **검사·부분 빌드**: `hadolint Dockerfile` · `docker build --target builder .`

안녕하세요! 오늘은 Dockerfile 안에 **`FROM`을 두 번 쓰는** 멀티스테이지 빌드(multi-stage build)를 정리해 보겠습니다.

도커 입문 글을 따라 하면 대개 `FROM golang:1.27-alpine`처럼 **빌드 도구가 들어 있는 이미지** 하나로 끝까지 갑니다. 그런데 그 이미지를 그대로 운영 서버에 올리면, 실행에 전혀 필요 없는 Go 컴파일러(압축 71.3MB, 풀었을 때 244MB)와 소스 코드, 셸, 빌드 캐시까지 함께 배포됩니다. 멀티스테이지 빌드는 **빌드용 컨테이너와 실행용 컨테이너를 분리**하고, 실행 이미지에는 결과물만 복사하는 기능입니다.

이 글은 **① 단일 스테이지의 문제 → ② Go 상태 API 예제 → ③ 멀티스테이지 Dockerfile 해부 → ④ 빌드·실행과 테스트 단계 → ⑤ 실행 이미지 선택(scratch·distroless·alpine) → ⑥ 빌드 캐시와 .dockerignore → ⑦ 자주 겪는 오류** 순서로 진행합니다.

> **검증 범위를 먼저 밝힙니다.** 이 글의 예제 Go 서버는 **Go 1.27.5(linux/amd64)**로 직접 빌드·실행했고, Dockerfile 5종은 **hadolint 2.17.0**으로 검사했습니다. 기본 이미지의 크기와 포함 파일은 **2026-12-28 기준 Docker Hub·gcr.io 레지스트리의 매니페스트와 레이어를 직접 내려받아 확인**한 값입니다. 다만 이 글을 쓰는 작업 환경에는 도커 데몬이 없어 `docker build` 자체는 실행하지 못했습니다. 그래서 `docker build` 화면 출력을 지어내지 않고, 명령과 동작 원리만 Docker 공식 문서 기준으로 설명하며, 앱 응답·바이너리 크기·오류 메시지는 모두 직접 실행해 확인한 값만 싣습니다.

## 1장. 단일 스테이지 Dockerfile의 문제

먼저 흔히 쓰는 단일 스테이지 Dockerfile입니다. 이 글의 예제 앱은 `status-api`라는 작은 Go HTTP 서버이고, 파일 구성은 2장에서 소개합니다.

```dockerfile
FROM golang:1.27-alpine
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /out/status-api .
EXPOSE 8080
CMD ["/out/status-api"]
```

이 파일은 `hadolint`(3장 뒤에 소개)를 오류 없이 통과합니다. 문법도 깔끔합니다. 그런데 이미지 안을 들여다보면 문제가 있습니다.

| 항목 | 단일 스테이지 결과 | 왜 문제인가 |
|---|---|---|
| 최종 이미지 | `golang:1.27-alpine`(압축 75,426,161 B) + 앱 바이너리 | 베이스만 **71.9MiB**, 빌드 후에는 더 커짐 |
| 들어 있는 것 | Go 1.27.5 툴체인(풀면 244,595,927 B), `/bin/sh`, 소스 `/src`, 빌드 캐시 | 실행에 필요 없는 도구가 그대로 남음 |
| 보안 | 컴파일러·셸·패키지 도구 포함 | 공격 표면(취약점 패키지·셸 명령)이 넓어짐 |
| 캐시 | `COPY . .` 뒤에 `go build` | 소스 한 줄만 고쳐도 `go build` 레이어를 다시 만듦 |
| 사용자 | 기본값 `root` | 앱이 컨테이너 안에서 root 권한으로 실행됨 |

2026-12-28에 Docker Hub 레지스트리에서 `library/golang:1.27-alpine`(linux/amd64) 매니페스트를 확인해 보면 레이어 5개, 압축 크기 합계 **75,426,161 B**입니다. 레이어 구성은 3,873,817 B(Alpine 기본), 244,473 B(CA 인증서 등), **71,307,713 B(Go 툴체인)**, 126 B, 32 B입니다. Go 툴체인 레이어를 풀면 **244,595,927 B**가 되고, 그 안에는 `/usr/local/go/bin/go`(17,304,290 B)와 시간대 압축 파일 `/usr/local/go/lib/time/zoneinfo.zip`(408,467 B)이 들어 있습니다. 그런데 실제로 실행할 때 필요한 파일은 우리 앱 바이너리 하나, 몇 MB뿐입니다.

같은 계열의 `golang:1.27`(Debian 기반)은 레이어 7개, 압축 **317,055,827 B**로 훨씬 큽니다. 빌드 도구를 이미지에서 떼어낼 이유는 충분합니다.

## 2장. 예제 프로젝트: Go 상태 API

이 글에서 만들 앱은 두 개의 엔드포인트를 가진 아주 작은 Go HTTP 서버입니다. 멀티스테이지 빌드를 설명하기 좋은 조건(정적 바이너리, 외부 라이브러리 1개, 시간대·CA 인증서 의존)을 골고루 갖췄습니다.

```text
status-api/
├── main.go
├── main_test.go
├── go.mod
├── go.sum
├── Dockerfile          ← 이 글의 핵심: 멀티스테이지
├── Dockerfile.single   ← 비교용: 단일 스테이지
└── .dockerignore
```

- `GET /healthz` → `{"status":"ok"}`
- `GET /api/info` → 버전, Go 버전, 호스트 이름, `Asia/Seoul` 기준 현재 시각, 요청 ID를 JSON으로 응답

요청 ID를 만들려고 `github.com/google/uuid v1.6.0`을 하나 씁니다. 의존성이 있어야 `go mod download` 레이어 캐시가 실제로 의미가 생깁니다.

### go.mod · go.sum

```text
module example.com/status-api

go 1.27

require github.com/google/uuid v1.6.0
```

```text
github.com/google/uuid v1.6.0 h1:NIvaJDMOsjHA8n1jAhLSgzrAzy1Hgr+hNrb57e+94F0=
github.com/google/uuid v1.6.0/go.mod h1:TIyPZe4MgqvfeYDBFedMoGGpEw/LqOeaOT+nhxU+yHo=
```

`go.mod`의 Go 지시문은 `go 1.27`처럼 주·부 버전까지만 적었습니다. 패치 버전(`go 1.27.5`)까지 적으면 베이스 이미지 안의 Go가 1.27.4처럼 조금 낮을 때 툴체인을 자동으로 내려받게 될 수 있습니다(`golang:1.27-alpine` 이미지는 `GOTOOLCHAIN=local`로 설정되어 있습니다).

### main.go

```go
package main

import (
	"encoding/json"
	"errors"
	"log"
	"net/http"
	"os"
	"runtime"
	"time"
	_ "time/tzdata" // 이미지에 시간대 파일이 없어도 LoadLocation이 동작하도록 내장

	"github.com/google/uuid"
)

// version은 빌드할 때 -ldflags "-X main.version=1.0.0" 처럼 바꿔 넣습니다.
var version = "dev"

type infoResponse struct {
	Status    string `json:"status"`
	Version   string `json:"version"`
	GoVersion string `json:"go_version"`
	Hostname  string `json:"hostname"`
	Time      string `json:"time"`
	Zone      string `json:"zone"`
	RequestID string `json:"request_id"`
}

func main() {
	tz := envOr("APP_TZ", "UTC")
	loc, err := time.LoadLocation(tz)
	if err != nil {
		log.Fatalf("시간대 %q를 불러오지 못했습니다: %v", tz, err)
	}

	addr := ":" + envOr("PORT", "8080")
	srv := &http.Server{
		Addr:              addr,
		Handler:           newHandler(loc, tz),
		ReadHeaderTimeout: 5 * time.Second,
	}
	log.Printf("listening on %s (version=%s, tz=%s)", addr, version, tz)
	if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
		log.Fatal(err)
	}
}

func newHandler(loc *time.Location, tz string) http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, r *http.Request) {
		writeJSON(w, http.StatusOK, map[string]string{"status": "ok"})
	})
	mux.HandleFunc("GET /api/info", func(w http.ResponseWriter, r *http.Request) {
		host, _ := os.Hostname()
		writeJSON(w, http.StatusOK, infoResponse{
			Status:    "ok",
			Version:   version,
			GoVersion: runtime.Version(),
			Hostname:  host,
			Time:      time.Now().In(loc).Format(time.RFC3339),
			Zone:      tz,
			RequestID: uuid.NewString(),
		})
	})
	return mux
}

func envOr(key, fallback string) string {
	if v := os.Getenv(key); v != "" {
		return v
	}
	return fallback
}

func writeJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(status)
	if err := json.NewEncoder(w).Encode(v); err != nil {
		log.Printf("응답 인코딩 실패: %v", err)
	}
}
```

`_ "time/tzdata"`는 화면에 보이지 않는 아주 중요한 한 줄입니다. 빈 이미지(`scratch`)에는 `/usr/share/zoneinfo`가 없어서, 이 줄이 없으면 `time.LoadLocation("Asia/Seoul")`이 실패하고 앱이 시작조차 못 합니다(7장에서 자세히 다룹니다).

### 도커 없이 먼저 빌드해 보기

컨테이너를 만들기 전에 같은 명령을 호스트에서 실행해 두면, 나중에 문제가 생겼을 때 "앱 문제인지 이미지 문제인지"를 가를 수 있습니다.

```bash
go mod tidy
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w -X main.version=1.0.0" -o dist/status-api .
PORT=8080 APP_TZ=Asia/Seoul ./dist/status-api &
```

직접 실행한 응답은 이렇습니다(호스트 이름은 실행 환경마다 다릅니다).

```bash
curl -s http://127.0.0.1:8080/healthz
```

```text
{"status":"ok"}
```

```bash
curl -s http://127.0.0.1:8080/api/info
```

```text
{"status":"ok","version":"1.0.0","go_version":"go1.27.5","hostname":"workspace","time":"2026-12-28T09:20:06+09:00","zone":"Asia/Seoul","request_id":"e03a212a-3643-4747-8ce7-f7b6cef9025e"}
```

`version`이 `dev`가 아니라 `1.0.0`으로 찍히는 것은 `-ldflags "-X main.version=1.0.0"`로 빌드 시점에 변수를 주입했기 때문입니다. `/api/info`는 method 패턴(`GET /api/info`)을 쓰므로 다른 메서드로 부르면 405, 없는 경로는 404를 돌려줍니다.

| 요청 | 상태 코드 |
|---|---|
| `GET /healthz` | 200 |
| `GET /api/info` | 200 |
| `POST /healthz` | 405 |
| `GET /nope` | 404 |

### 빌드 옵션별 바이너리 크기 (실측)

같은 소스를 옵션만 바꿔 빌드해 크기를 재 보았습니다(Go 1.27.5, linux/amd64).

| 빌드 명령 | 크기 | 특징 |
|---|---|---|
| `go build -o dist/server-default .` | 10,219,258 B (9.75MiB) | 디버그 정보 포함, `not stripped` |
| `CGO_ENABLED=0 go build -trimpath -ldflags="-s -w -X main.version=1.0.0" -o dist/status-api .` | **7,037,088 B** (6.71MiB) | `stripped`, `statically linked` |
| 위 바이너리를 `gzip -c`로 압축 | 2,898,970 B (2.77MiB) | 이미지 레이어 전송 크기와 비슷 |
| 바이너리 + CA 인증서를 tar.gz로 묶음 | **3,004,173 B** (2.87MiB) | scratch 이미지 레이어 참고값 |

- `-s -w`는 심볼 테이블과 DWARF 디버그 정보를 빼서 크기를 **3,182,170 B(31.1%)** 줄였습니다.
- `-trimpath`는 빌드한 디렉터리 경로를 바이너리에서 지웁니다. 서로 다른 두 폴더에서 같은 옵션으로 빌드했더니 **sha256이 `1e01282da0861868501e591f034e2b437ee8b586016472826b4f21dbf8e115bc`로 똑같이** 나왔습니다. 재현 가능한 빌드와 캐시 적중에 도움이 됩니다.
- `CGO_ENABLED=0`은 cgo(C 컴파일러)를 끄고 순수 Go로 빌드합니다. `file` 결과는 `statically linked`, `ldd` 결과는 `not a dynamic executable`입니다. 동적 로더와 libc가 없는 `scratch`에서 실행하려면 이 조건이 꼭 필요합니다.

## 3장. 멀티스테이지 Dockerfile 완성본

이제 이 글의 핵심 파일입니다. 위 2장의 앱을 `builder` 단계에서 빌드하고, 결과물만 `scratch` 단계로 복사합니다.

```dockerfile
# syntax=docker/dockerfile:1

# 1단계: 빌드 전용. Go 컴파일러와 소스는 이 단계에만 남는다.
FROM golang:1.27-alpine AS builder
WORKDIR /src

# go.mod·go.sum이 바뀌지 않으면 의존성 다운로드 레이어는 캐시에서 재사용된다
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

# 소스를 복사한 뒤 정적 바이너리를 만든다
COPY . .
RUN --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 go build -trimpath \
      -ldflags="-s -w -X main.version=1.0.0" \
      -o /out/status-api .

# 2단계: 실행 전용. 바이너리와 CA 인증서만 담는다.
FROM scratch
COPY --from=builder /out/status-api /usr/local/bin/status-api
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/ca-certificates.crt
USER 65532:65532
EXPOSE 8080
ENV APP_TZ=Asia/Seoul PORT=8080
ENTRYPOINT ["/usr/local/bin/status-api"]
```

`hadolint Dockerfile` 결과는 **출력 없음, 종료 코드 0**입니다. 한 줄씩 뜯어보겠습니다.

### ① `# syntax=docker/dockerfile:1`

Dockerfile 맨 위에 두는 주석으로, 빌드할 때 쓸 Dockerfile 프런트엔드 문법 버전을 지정합니다. 공식 문서의 캐시 마운트·heredoc 예제들이 모두 이 줄을 붙입니다. Docker Engine과 Docker Desktop의 기본 빌더는 BuildKit이고(윈도우 컨테이너는 예외), 이 줄을 두면 `RUN --mount` 같은 최신 1.x 문법을 일관되게 쓸 수 있습니다.

### ② `FROM golang:1.27-alpine AS builder`

- `FROM`을 한 번 더 쓰는 순간 **새 스테이지(stage)** 가 시작됩니다. `AS builder`로 이름을 붙이면 뒤에서 `COPY --from=builder`, `--target builder`처럼 이름으로 참조할 수 있습니다. 번호(`--from=0`)로 참조할 수도 있지만, 단계 순서를 바꾸면 깨지므로 이름이 안전합니다.
- 실제로 이 이미지(2026-12-28, amd64)의 설정값은 `GOLANG_VERSION=1.27.5`, `GOTOOLCHAIN=local`, `GOPATH=/go`, 기본 작업 폴더 `/go`입니다. 레이어를 확인해 보니 **gcc는 없고**(`usr/bin/gcc`, `usr/bin/cc` 없음), `/bin/sh`와 `/etc/ssl/certs/ca-certificates.crt`(178,791 B)는 있습니다.
- Debian 기반 `golang:1.27`(압축 317.1MB) 대신 Alpine 기반(75.4MB)을 고른 것만으로도 빌드 이미지가 4분의 1 수준이 됩니다. 어차피 실행 이미지에는 안 남을 단계라도 빌드·전송 시간이 줄어듭니다.

### ③ `WORKDIR /src`

작업 폴더를 지정합니다. 이후 `COPY`의 상대 경로 목적지와 `RUN`의 명령이 이 폴더를 기준으로 실행됩니다.

### ④ `COPY go.mod go.sum ./` 다음 `go mod download`

여기가 캐시 최적화의 핵심입니다. 소스 전체(`COPY . .`)보다 **바뀔 일이 적은 파일을 먼저** 복사하고, 그 뒤에 의존성 다운로드를 실행합니다.

- Docker의 빌드 캐시는 `COPY`/`ADD` 레이어마다 복사한 파일의 메타데이터로 체크섬을 계산합니다(수정 시각 mtime은 보지 않음). `go.mod`와 `go.sum`이 그대로라면 `COPY go.mod go.sum ./`과 `go mod download` 레이어는 **캐시에서 재사용**됩니다.
- `RUN --mount=type=cache,target=/go/pkg/mod`는 BuildKit이 빌드 사이에 보관하는 **영구 캐시**를 `/go/pkg/mod`에 붙입니다. 공식 문서 표현대로 이 캐시는 빌드가 거듭될수록 누적되므로, `go.mod`에 패키지를 하나 추가했을 때 **새 모듈만 받고** 나머지는 캐시에서 씁니다.
- 받은 모듈은 이미지 레이어가 아니라 빌더의 캐시에 저장됩니다. 최종 이미지에는 들어가지 않습니다.

### ⑤ `COPY . .` 다음 `go build`

```dockerfile
RUN --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 go build -trimpath \
      -ldflags="-s -w -X main.version=1.0.0" \
      -o /out/status-api .
```

| 부분 | 역할 |
|---|---|
| `COPY . .` | 빌드 컨텍스트(현재 폴더)의 파일을 `/src`로 복사. `.dockerignore`에 적은 파일은 빠짐 |
| `--mount=type=cache,target=/root/.cache/go-build` | Go 컴파일 캐시를 빌드 사이에 유지 |
| `CGO_ENABLED=0` | cgo를 끄고 정적 바이너리 생성. `golang:1.27-alpine`에 gcc가 없으므로 cgo 의존 코드가 있으면 빌드가 실패하는데, 이를 막고 `scratch` 호환성도 얻음 |
| `-trimpath` | 빌드 경로 제거(재현 가능한 빌드) |
| `-ldflags="-s -w -X main.version=1.0.0"` | 디버그 정보 제거 + 버전 변수 주입 |
| `-o /out/status-api .` | 결과물을 소스 폴더 밖 `/out`에 기록. 다음 단계에서 복사하기 좋음 |

`COPY . .` 다음에 `go build`가 오므로 소스를 고치면 `go build` 레이어만 다시 만들어집니다. 의존성 다운로드 레이어는 그대로 캐시에서 옵니다.

### ⑥ `FROM scratch`

`scratch`는 **비어 있는 이미지**입니다. 셸도, libc도, 패키지 관리자도, CA 인증서도, 시간대 파일도, `/etc/passwd`도 없습니다. 여기에 `COPY --from=builder`로 우리가 지정한 파일만 넣습니다. 그래서 이미지 안에는 "실행에 필요한 것" 외에는 아무것도 남지 않습니다.

### ⑦ `COPY --from=builder` 두 줄

```dockerfile
COPY --from=builder /out/status-api /usr/local/bin/status-api
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/ca-certificates.crt
```

- 첫 줄은 1단계에서 만든 정적 바이너리를 복사합니다. `COPY --from=<스테이지 이름>`은 이전 단계의 파일 시스템에서 파일을 가져오는 문법이고, 외부 이미지(`COPY --from=nginx:latest ...`)나 단계 번호(`--from=0`)도 됩니다.
- 둘째 줄은 **CA 인증서 묶음**입니다. `golang:1.27-alpine` 레이어에 실제로 들어 있는 `/etc/ssl/certs/ca-certificates.crt`(178,791 B)를 그대로 가져옵니다. 이 파일이 없으면 앱이 HTTPS로 외부 API를 호출할 때 `x509: certificate signed by unknown authority` 오류가 납니다(7장에서 실제 재현).
- 소유자는 기본값 `0:0`입니다. 바이너리는 읽기·실행만 하면 되므로 별도 `--chown`은 생략했습니다. 필요하면 `COPY --chown=65532:65532 --chmod=755 ...`처럼 한 번에 지정할 수 있습니다.

### ⑧ `USER 65532:65532`, `EXPOSE 8080`, `ENV`, `ENTRYPOINT`

- **`USER 65532:65532`**: root가 아닌 숫자 UID/GID로 실행합니다. `scratch`에는 `/etc/passwd`가 없으므로 `USER app` 같은 이름은 쓸 수 없고 숫자여야 합니다. 일반적인 비루트 UID인 65532를 썼습니다(distroless 이미지의 `nonroot`도 65532입니다).
- **`EXPOSE 8080`**: "이 앱이 8080에서 듣는다"는 **문서화용 메타데이터**입니다. 이 줄만으로는 호스트에서 접속할 수 없고, 실행할 때 `-p 8080:8080`으로 포트를 연결해야 합니다.
- **`ENV APP_TZ=Asia/Seoul PORT=8080`**: 기본값을 이미지에 넣습니다. 실행할 때 `-e`로 덮어쓸 수 있습니다.
- **`ENTRYPOINT ["/usr/local/bin/status-api"]`**: JSON 배열(exec form)입니다. `scratch`에는 `/bin/sh`가 없으므로 `ENTRYPOINT /usr/local/bin/status-api` 같은 셸 형식은 실행되지 않습니다.

### 이미지 크기: 75.4MB → 약 3.0MB

| 이미지 | 압축 크기 | 근거 |
|---|---|---|
| 단일 스테이지: `golang:1.27-alpine` 베이스 | 75,426,161 B (71.9MiB) | Docker Hub 매니페스트 레이어 5개 합계 (앱 레이어는 별도) |
| 멀티스테이지: `scratch` + 바이너리 + CA 인증서 | **3,004,173 B** (2.87MiB) | 같은 파일 구성을 tar.gz로 묶어 측정한 참고값 |
| 비율 | 약 **25분의 1** | 75,426,161 ÷ 3,004,173 = 25.1 |

`golang:1.27`(Debian)을 썼다면 317,055,827 B이니 차이는 약 100배가 됩니다. 도커 데몬이 있는 환경에서 빌드하면 `docker image ls status-api`의 SIZE가 실제 레이어 합계(대략 3MB 안팎)로 표시될 것입니다. 위 표의 3,004,173 B는 `docker build` 출력이 아니라 같은 파일을 압축해 본 참고값이라는 점을 분명히 해 둡니다.

## 4장. 빌드하고 실행하기

프로젝트 폴더(`status-api/`)에서 아래 순서로 실행합니다.

```bash
docker build -t status-api:1.0.0 .
docker image ls status-api
docker run -d --name status-api -p 8080:8080 -e APP_TZ=Asia/Seoul status-api:1.0.0
```

- `docker build -t 이름:태그 .`에서 마지막 `.`은 **빌드 컨텍스트**(현재 폴더)입니다. `COPY`가 접근할 수 있는 파일 범위이자 `.dockerignore`가 적용되는 범위입니다.
- `-d`는 백그라운드 실행, `-p 8080:8080`은 "호스트 8080 → 컨테이너 8080" 포트 연결입니다. `--name status-api`는 컨테이너에 붙이는 이름입니다.
- 앱 내부 기본 포트도 8080이라 `ENV PORT`를 그대로 씁니다.

로그와 응답을 확인합니다.

```bash
docker logs status-api
curl -s http://127.0.0.1:8080/healthz
curl -s http://127.0.0.1:8080/api/info
```

앱이 돌려주는 본문은 호스트에서 실행했을 때와 같습니다(컨테이너 안에서는 `hostname`이 컨테이너 ID로 바뀝니다).

```text
{"status":"ok"}
```

```text
{"status":"ok","version":"1.0.0","go_version":"go1.27.5","hostname":"<컨테이너 ID>","time":"2026-12-28T09:20:06+09:00","zone":"Asia/Seoul","request_id":"e03a212a-3643-4747-8ce7-f7b6cef9025e"}
```

정리할 때는 `docker rm -f status-api`를 씁니다.

> **scratch 이미지에는 셸이 없습니다.** `docker exec -it status-api sh`는 실행되지 않습니다. 안을 들여다보거나 디버깅하려면 1단계에서 멈춘 이미지나 alpine 기반 디버그 스테이지를 만들어 씁니다.

```bash
docker build --target builder -t status-api:builder .
docker run --rm -it status-api:builder sh
```

`--target builder`는 `builder` 단계까지만 빌드합니다. 공식 문서에 따르면 BuildKit은 **선택한 타깃이 의존하는 스테이지만** 빌드하므로, 기본 빌드에서는 마지막 `scratch` 스테이지가 의존하지 않는 아래의 `test` 스테이지를 건너뜁니다.

### 테스트 단계 추가하기

빌드한 `builder` 스테이지를 그대로 상속해 테스트 스테이지를 만들 수 있습니다.

```dockerfile
# (앞의 builder 스테이지 생략)
FROM builder AS test
RUN go test ./...
```

테스트 파일 `main_test.go`는 이렇게 생겼습니다.

```go
package main

import (
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"testing"
	"time"
)

func TestHealthz(t *testing.T) {
	loc := time.UTC
	srv := httptest.NewServer(newHandler(loc, "UTC"))
	defer srv.Close()

	resp, err := http.Get(srv.URL + "/healthz")
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		t.Fatalf("상태 코드 = %d, 기대값 200", resp.StatusCode)
	}

	var body map[string]string
	if err := json.NewDecoder(resp.Body).Decode(&body); err != nil {
		t.Fatal(err)
	}
	if body["status"] != "ok" {
		t.Fatalf("status = %q, 기대값 \"ok\"", body["status"])
	}
}

func TestInfoTimezone(t *testing.T) {
	loc, err := time.LoadLocation("Asia/Seoul")
	if err != nil {
		t.Fatal(err)
	}
	srv := httptest.NewServer(newHandler(loc, "Asia/Seoul"))
	defer srv.Close()

	resp, err := http.Get(srv.URL + "/api/info")
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()

	var info infoResponse
	if err := json.NewDecoder(resp.Body).Decode(&info); err != nil {
		t.Fatal(err)
	}
	if info.Zone != "Asia/Seoul" || info.RequestID == "" {
		t.Fatalf("응답이 기대와 다릅니다: %+v", info)
	}
	if _, err := time.Parse(time.RFC3339, info.Time); err != nil {
		t.Fatalf("time 형식 오류: %v", err)
	}
}
```

호스트에서 실행한 결과는 이렇습니다.

```bash
go test -count=1 -v ./...
```

```text
=== RUN   TestHealthz
--- PASS: TestHealthz (0.00s)
=== RUN   TestInfoTimezone
--- PASS: TestInfoTimezone (0.00s)
PASS
ok  	example.com/status-api	0.004s
```

테스트를 실행만 하고 싶으면 아래처럼 `test` 스테이지를 타깃으로 빌드합니다. 최종 실행 이미지(`scratch`)에는 테스트 파일도 Go 툴체인도 들어가지 않습니다.

```bash
docker build --target test -t status-api:test .
```

## 5장. 실행 이미지 선택: scratch vs distroless vs alpine

실행 단계의 베이스 이미지는 무엇이든 될 수 있습니다. 대표 세 가지를 레지스트리 매니페스트와 레이어에서 직접 확인한 값으로 비교합니다(2026-12-28, linux/amd64).

| 이미지 | 압축 크기 | `/bin/sh` | CA 인증서 | `/usr/share/zoneinfo` | gcc |
|---|---|---|---|---|---|
| `scratch` | 0 B (빈 이미지) | 없음 | 없음(직접 복사) | 없음 | 없음 |
| `gcr.io/distroless/static-debian12:nonroot` | 715,727 B (699KiB, 레이어 12개) | 없음 | 있음 | 있음(`Asia/Seoul` 포함 1,308개 항목) | 없음 |
| `alpine:3.23` | 3,852,589 B (3.67MiB, 레이어 1개) | 있음 | 있음(178,791 B) | **없음** | 없음 |
| `golang:1.27-alpine`(빌드용) | 75,426,161 B (71.9MiB, 레이어 5개) | 있음 | 있음(178,791 B) | **없음**(단, 툴체인에 `zoneinfo.zip` 408,467 B) | 없음 |

- **scratch**: 가장 작고 공격 표면이 최소입니다. 대신 셸이 없어 디버깅이 어렵고, CA 인증서·시간대·`/etc/passwd` 같은 것도 필요하면 직접 복사해야 합니다. 정적 바이너리(Go·Rust 등)에 잘 맞습니다.
- **distroless**: Google이 관리하는 최소 이미지로, amd64 매니페스트 기준 **12개 레이어 715,727 B**밖에 안 됩니다. CA 인증서와 전체 시간대 DB, `/etc/passwd`·`/etc/group`, `/tmp`, `/home/nonroot`가 들어 있고 셸과 패키지 관리자는 없습니다. 기본 설정이 `User: "65532"`, `WorkingDir: /home/nonroot`, `SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt`라서 `scratch`보다 손이 덜 갑니다.
- **alpine**: 셸(`/bin/sh`)과 `apk`가 있어 디버깅이 편하고 CA 인증서도 들어 있습니다. 다만 레이어를 확인해 보니 **`/usr/share/zoneinfo`가 없습니다**. 시간대를 쓰려면 `apk add --no-cache tzdata`로 설치하거나 시간대 DB를 바이너리에 내장해야 합니다.

distroless용 Dockerfile은 이렇게 간단합니다. 기본 사용자가 이미 65532라 `USER`를 따로 적지 않았습니다.

```dockerfile
FROM golang:1.27-alpine AS builder
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/status-api .

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /out/status-api /usr/local/bin/status-api
EXPOSE 8080
ENTRYPOINT ["/usr/local/bin/status-api"]
```

alpine용 Dockerfile은 이렇습니다. 사용자를 숫자 UID/GID로 지정한 점에 주목하세요.

```dockerfile
FROM golang:1.27-alpine AS builder
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/status-api .

FROM alpine:3.23
RUN addgroup -S -g 10001 app && adduser -S -u 10001 -G app app
COPY --from=builder /out/status-api /usr/local/bin/status-api
USER 10001:10001
EXPOSE 8080
ENTRYPOINT ["/usr/local/bin/status-api"]
```

두 파일 모두 `hadolint`를 통과합니다. 참고로 alpine 예제에서 `USER app`처럼 **이름**으로 지정하면 hadolint가 `DL3066 info: Non-numeric user-id may not be resolvable by host system`을 띄웁니다. 숫자로 쓰는 편이 검사 도구와도 잘 맞습니다.

## 6장. 빌드 캐시와 .dockerignore

### 레이어 순서가 캐시 적중을 좌우합니다

Docker 공식 문서의 캐시 무효화 규칙을 요약하면 이렇습니다.

- `COPY`/`ADD`는 복사한 파일의 **메타데이터로 체크섬**을 계산해 캐시를 판단합니다. 파일의 mtime은 계산에 넣지 않습니다.
- `RUN`은 컨테이너 안의 파일이 바뀌었는지 보지 않고 **명령 문자열 자체**로 캐시를 찾습니다. 그래서 "예전에 `apt-get install`한 결과"가 그대로 재사용될 수 있어, 패키지 최신화는 자동으로 되지 않습니다.
- 한 레이어가 무효화되면 **그 뒤의 모든 레이어**가 다시 만들어집니다.

그래서 자주 바뀌지 않는 것부터 배치합니다.

| 순서 | Dockerfile | 바뀌는 빈도 |
|---|---|---|
| 1 | `FROM golang:1.27-alpine AS builder` | 거의 없음 |
| 2 | `COPY go.mod go.sum ./` | 의존성 추가·업데이트 때만 |
| 3 | `RUN go mod download` | 위와 같음 |
| 4 | `COPY . .` | 소스 수정할 때마다 |
| 5 | `RUN go build ...` | 소스 수정할 때마다 |

호스트에서 Go 빌드 캐시의 효과를 직접 재 보았습니다(같은 VM, `GOCACHE` 비움 → 빌드).

| 상황 | 걸린 시간 |
|---|---|
| 캐시 없이 첫 빌드 | 8.43초 |
| 같은 소스로 다시 빌드 | 0.04초 |
| `main.go` 한 줄을 고치고 다시 빌드 | 0.65초 |

컨테이너 안에서도 `--mount=type=cache,target=/root/.cache/go-build`로 같은 효과를 냅니다. 캐시 마운트는 이미지 레이어에 저장되지 않고 빌더가 따로 보관하므로, 이미지에는 컴파일 캐시가 들어가지 않습니다.

### 캐시 마운트 대신 바인드 마운트

공식 문서에는 소스 폴더를 `COPY`하지 않고 빌드 동안에만 잠깐 붙이는 `RUN --mount=type=bind` 예제도 있습니다.

```dockerfile
FROM golang:1.27-alpine AS builder
WORKDIR /build
RUN --mount=type=bind,target=. go build -o /out/status-api .
```

바인드 마운트는 기본이 읽기 전용이라 빌드 결과를 마운트 지점 **바깥**(`/out/status-api`)에 써야 합니다. 마운트한 소스는 최종 이미지나 빌드 캐시에도 남지 않습니다. 소스가 자주 바뀌고 중간 산출물이 필요 없다면 좋은 선택지입니다.

### .dockerignore: 컨텍스트를 작게

`.dockerignore`는 빌드 컨텍스트에서 뺄 파일을 적는 목록입니다. 규칙은 `.gitignore`와 비슷하지만, **Docker는 Docker가 쓰는 패턴 매칭(`github.com/moby/patternmatcher`)을 사용**합니다.

```text
# 버전 관리·에디터 설정
.git
.gitignore
.vscode/
.idea/

# 로컬 빌드 산출물·로그
dist/
**/*.log

# 비밀값 파일: 이미지 레이어에 남으면 안 된다
.env
.env.*

# 문서
**/*.md
```

이 목록을 Docker가 실제로 쓰는 패턴 매처(v0.6.1)로 그대로 돌려 보면 이렇게 나뉩니다.

```text
== .dockerignore 를 적용하면
  제외  .git/HEAD
  제외  .git/config
  제외  .gitignore
  제외  .env
  제외  .env.example
  제외  README.md
  제외  docs/setup.md
  제외  dist/status-api
  제외  tmp/debug.log
  제외  .vscode/settings.json
== 빌드 컨텍스트에 남는 파일
  포함  main.go
  포함  main_test.go
  포함  go.mod
  포함  go.sum
  포함  Dockerfile
  포함  Dockerfile.single
  포함  .dockerignore
```

여기서 꼭 알아 둘 함정이 있습니다. 처음에 패턴을 `*.log`와 `*.md`로만 적었을 때는 **하위 폴더의 `tmp/debug.log`와 `docs/setup.md`가 제외되지 않았습니다**. Docker의 패턴 매칭에서 `*`는 `/`를 넘지 않기 때문입니다. 하위 폴더 어디서든 걸러내려면 `**/*.log`, `**/*.md`처럼 `**`를 붙여야 합니다. 공식 문서에서도 `**`는 "0개 이상의 디렉터리와 일치"한다고 설명합니다.

그 밖의 규칙은 이렇습니다.

- 패턴 앞뒤의 `/`는 무시됩니다(`/foo/bar/`, `foo/bar` 동일).
- `#`으로 시작하는 줄은 주석(단, 1열에 있어야 함)입니다.
- `!README.md`처럼 `!`를 붙이면 예외로 다시 포함할 수 있습니다.
- `.dockerignore`에 `Dockerfile`과 `.dockerignore` 자체를 적어도 빌드에는 필요하므로 빌더로 **전송은 되지만** `COPY`/`ADD`로 이미지에 복사할 수는 없습니다.
- Dockerfile 이름이 여러 개면 `build.Dockerfile.dockerignore`처럼 Dockerfile별 ignore 파일을 따로 둘 수 있고, 이 파일이 루트의 `.dockerignore`보다 우선합니다.

`.env`를 빼는 건 단순한 용량 문제가 아닙니다. `.dockerignore`가 없다면 `COPY . .`가 `.env`를 이미지 레이어에 그대로 넣습니다. 나중에 다른 레이어에서 지워도 **아래 레이어에는 남습니다**. 비밀값은 애초에 컨텍스트에서 빼야 합니다.

### 캐시를 일부러 비우고 최신으로 다시 받으려면

| 목적 | 명령 |
|---|---|
| 베이스 이미지만 새로 받기 | `docker build --pull -t status-api:1.0.0 .` |
| 모든 레이어 캐시 무시 | `docker build --no-cache -t status-api:1.0.0 .` |
| 특정 스테이지만 캐시 무시 | `docker build --no-cache-filter builder -t status-api:1.0.0 .` |
| 빌더 캐시 정리 | `docker builder prune` |

`--no-cache`는 빌드 캐시를 끄는 것이고, `--pull`은 베이스 이미지의 최신 버전을 확인하는 옵션입니다. 둘은 역할이 달라 함께 쓸 수도 있습니다.

## 7장. 자주 겪는 오류와 해결

### 7-1. hadolint로 Dockerfile을 미리 검사하기

`hadolint`는 Dockerfile 전용 정적 분석기입니다. GitHub 릴리스의 단일 실행 파일(`hadolint-linux-x86_64`)을 받아 쓰거나, Docker 이미지(`hadolint/hadolint`)로 실행할 수 있습니다. 이 글에서는 **Haskell Dockerfile Linter 2.17.0**을 썼습니다.

```bash
hadolint Dockerfile
hadolint - < Dockerfile              # 표준 입력으로 검사
hadolint --no-color Dockerfile       # ANSI 색 제거
hadolint --failure-threshold error Dockerfile   # error 이상일 때만 실패(기본값 info)
```

일부러 나쁘게 쓴 Dockerfile을 검사해 봤습니다.

```dockerfile
FROM golang:latest
WORKDIR /src
ADD . /src
RUN apt-get update
RUN apt-get install -y git curl
RUN echo "build" && go build -o /out/status-api .
CMD /out/status-api
```

```text
$ hadolint Dockerfile.bad
Dockerfile.bad:1 DL3007 warning: Using latest is prone to errors if the image will ever update. Pin the version explicitly to a release tag
Dockerfile.bad:3 DL3020 error: Use COPY instead of ADD for files and folders
Dockerfile.bad:4 DL3009 info: Delete the apt lists (/var/lib/apt/lists) after installing something
Dockerfile.bad:5 DL3059 info: Multiple consecutive `RUN` instructions. Consider consolidation.
Dockerfile.bad:5 DL3015 info: Avoid additional packages by specifying `--no-install-recommends`
Dockerfile.bad:5 DL3008 warning: Pin versions in apt get install. Instead of `apt-get install <package>` use `apt-get install <package>=<version>`
Dockerfile.bad:7 DL3025 warning: Use arguments JSON notation for CMD and ENTRYPOINT arguments
```

| 규칙 | 뜻 | 고치는 법 |
|---|---|---|
| DL3007 | `latest` 태그 사용 | `golang:1.27-alpine`처럼 버전 태그 고정 |
| DL3020 | 로컬 파일에 `ADD` 사용 | `COPY` 사용 |
| DL3009 | apt 목록 정리 안 함 | `rm -rf /var/lib/apt/lists/*` |
| DL3059 | `RUN` 연속 사용 | 꼭 필요한 구간은 합치기 |
| DL3015 | 추천 패키지까지 설치 | `--no-install-recommends` |
| DL3008 | apt 패키지 버전 미고정 | `패키지=버전` 형식 |
| DL3025 | CMD/ENTRYPOINT 셸 형식 | `["/경로"]` JSON 배열 |

문법 오류도 잡아줍니다.

```text
$ hadolint Dockerfile.badparse
Dockerfile.badparse:2:12 unexpected end of line. At least two arguments are required for COPY
```

특정 규칙만 예외로 두고 싶으면 **해당 명령의 바로 위 줄**에 주석을 답니다.

```dockerfile
# hadolint ignore=DL3008
RUN apt-get update && apt-get install -y git
```

이렇게 하면 `DL3008`만 무시되고 `DL3009`·`DL3015`는 그대로 보고됩니다. 명령 끝(같은 줄 뒤쪽)에 붙인 주석은 그 규칙을 무시하지 못했습니다. 명령줄에서는 `--ignore DL3008`을 쓸 수도 있습니다.

### 7-2. scratch에서 실행이 안 될 때

**(1) `no such file or directory` / `exec format error`**

- 바이너리에 cgo가 켜져 **동적 링크**되었다면 `scratch`에는 동적 로더(`/lib64/ld-linux-x86-64.so.2` 등)와 libc가 없어 실행 시 `no such file or directory`류 오류가 납니다. 이 글처럼 `CGO_ENABLED=0`으로 빌드하고 `ldd`로 확인하세요.

```bash
file dist/status-api
ldd dist/status-api
```

```text
dist/status-api: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, Go BuildID=..., stripped
	not a dynamic executable
```

(Go BuildID·BuildID 값은 생략했습니다.)

- `exec format error`는 **아키텍처 불일치**일 때 가장 흔합니다. 애플 실리콘(arm64)에서 만든 이미지를 x86 서버(amd64)에서 돌리면 아키텍처가 다릅니다. `docker build --platform linux/amd64 ...`로 대상 플랫폼을 지정하거나, `docker buildx build --platform linux/amd64,linux/arm64`로 여러 플랫폼 이미지를 만듭니다(다중 플랫폼 결과는 보통 레지스트리로 push).

**(2) 셸 형식 ENTRYPOINT/CMD**

`CMD /out/status-api`나 `ENTRYPOINT /app/server`처럼 쓰면 런타임이 `/bin/sh -c ...`로 실행하려는데 `scratch`에는 `/bin/sh`가 없습니다. 반드시 `["/usr/local/bin/status-api"]` JSON 배열 형식으로 쓰세요. hadolint의 DL3025도 이 실수를 잡아줍니다.

**(3) 실행 중 확인이 필요할 때**

`scratch` 이미지에는 셸이 없어 `docker exec -it status-api sh`가 안 됩니다. `builder` 스테이지나 alpine 기반 디버그 스테이지를 따로 만들어 확인합니다.

### 7-3. x509: certificate signed by unknown authority

`scratch`에는 CA 인증서가 없습니다. Go로 HTTPS 요청을 보내는 작은 프로그램으로 실제로 재현해 봤습니다.

```go
resp, err := (&http.Client{Timeout: 10 * time.Second}).Get("https://example.com")
if err != nil {
	fmt.Println("ERR:", err)
	os.Exit(1)
}
fmt.Printf("HTTP %d %s\n", resp.StatusCode, resp.Proto)
```

```bash
# 인증서 묶음이 없는 상태(SSL_CERT_FILE·SSL_CERT_DIR을 비움)
SSL_CERT_FILE=/nonexistent SSL_CERT_DIR=/nonexistent ./httpscheck
```

```text
ERR: Get "https://example.com": tls: failed to verify certificate: x509: certificate signed by unknown authority
```

`golang:1.27-alpine` 레이어에서 꺼낸 CA 인증서 파일을 지정하면 정상 통신합니다.

```bash
SSL_CERT_FILE=ca-certificates.crt SSL_CERT_DIR=/nonexistent ./httpscheck
```

```text
HTTP 200 HTTP/2.0
```

해결은 Dockerfile의 둘째 `COPY --from=builder` 줄입니다. `golang:1.27-alpine`에는 `/etc/ssl/certs/ca-certificates.crt`(178,791 B)가 실제로 들어 있습니다. `alpine:3.23`과 `distroless/static-debian12:nonroot`에는 이미 CA 인증서가 포함되어 있으니 추가 복사가 필요 없습니다.

### 7-4. unknown time zone: 시간대 파일이 없다

Go의 `time.LoadLocation`은 공식 문서대로 다음 순서로 시간대 데이터를 찾습니다.

1. `ZONEINFO` 환경 변수가 가리키는 폴더나 zip 파일
2. 유닉스 시스템 표준 위치(`/usr/share/zoneinfo` 등)
3. `$GOROOT/lib/time/zoneinfo.zip`
4. `time/tzdata` 패키지에 내장된 데이터(import한 경우)

그런데 레이어를 확인해 보면 **`golang:1.27-alpine`과 `alpine:3.23` 모두 `/usr/share/zoneinfo`가 없습니다**. `scratch`는 말할 것도 없고, 실행 시 `GOROOT`도 없습니다. 그래서 시간대 DB를 내장하지 않으면 시간대 이름이 없을 때 Go가 `unknown time zone Asia/Seoul` 오류를 내고, 이 앱은 아래처럼 로그를 찍고 종료합니다(아래는 잘못된 시간대 이름으로 확인한 실제 출력 형식입니다).

```text
2026/12/28 00:16:16 시간대 "Mars/Olympus"를 불러오지 못했습니다: unknown time zone Mars/Olympus
```

해결책은 세 가지입니다.

| 방법 | 설명 | 실측 크기 |
|---|---|---|
| `import _ "time/tzdata"` (이 글의 예제) | Go가 만든 빈 import. 시간대 DB를 바이너리에 내장 | 6,627,488 B → **7,037,088 B** (+409,600 B) |
| `go build -tags timetzdata ...` | 코드 수정 없이 빌드 태그로 내장 | 위와 동일 7,037,088 B |
| 파일 복사 | 빌더의 `/usr/local/go/lib/time/zoneinfo.zip`(408,467 B)을 복사하고 `ZONEINFO=/usr/local/go/lib/time/zoneinfo.zip` 지정, 또는 alpine에서 `apk add --no-cache tzdata` | 이미지에 파일 추가 |
| distroless 사용 | distroless static 이미지에 전체 시간대 DB가 이미 포함 | 추가 작업 없음 |

### 7-5. COPY failed: 파일을 찾지 못함

빌드 컨텍스트 안에 복사할 파일이 없거나 `.dockerignore`가 걸러냈을 때 나는 오류입니다. Docker 공식 문서에 실린 형식은 이렇습니다.

```text
ERROR: failed to solve: failed to compute cache key: failed to calculate checksum of ref ...: "/main.c": not found
```

확인 순서는 이렇습니다.

1. `COPY`의 원본 경로는 **Dockerfile 위치가 아니라 빌드 컨텍스트 루트** 기준입니다. `docker build .`에서 `.`이 `status-api/`라면 `COPY go.mod ./`는 `status-api/go.mod`를 찾습니다. `docker build -f docker/Dockerfile .`처럼 다른 폴더에서 Dockerfile을 지정하면 `.`이 여전히 컨텍스트 루트입니다.
2. `COPY go.mod go.sum ./`에서 `go.sum`이 저장소에 없으면 `go.sum: not found`가 납니다. `go mod tidy`로 `go.sum`을 만든 뒤 커밋했는지 확인하세요.
3. `.dockerignore`가 파일을 걸러냈는지 봅니다. 이 글의 예시에서 `dist/status-api`는 `.dockerignore`의 `dist/` 때문에 컨텍스트에서 빠지므로, `COPY dist/status-api .`는 실패합니다.

### 7-6. 포트가 열리지 않거나 address already in use

- **`EXPOSE 8080`만 해서는 호스트에서 안 열립니다.** `docker run -p 8080:8080`이 필요합니다.
- 호스트 8080을 다른 프로그램이 쓰고 있으면 포트 연결이 실패합니다(`port is already allocated`류 오류). 컨테이너 안 앱이 같은 포트를 두 번 잡으려 하면 앱 로그에 아래처럼 남고 종료합니다(직접 재현한 메시지).

```text
2026/12/28 00:16:16 listening on :18080 (version=1.0.0, tz=UTC)
2026/12/28 00:16:16 listen tcp :18080: bind: address already in use
```

이 앱은 `PORT` 환경 변수를 읽으므로 다른 포트로 옮기면 됩니다.

```bash
docker run -d --name status-api -p 9090:9090 -e PORT=9090 status-api:1.0.0
```

### 7-7. --target과 캐시 관련 실수

**(1) `--target` 이름을 잘못 적었을 때**

BuildKit 소스 기준으로 오류 메시지는 `target stage "이름" could not be found`입니다. `FROM ... AS builder`의 이름과 대소문자까지 똑같이 적었는지 확인하세요.

**(2) 패키지를 올렸는데 이미지가 그대로일 때**

`RUN` 레이어는 명령 문자열이 같으면 캐시를 재사용합니다. 공식 문서대로 `RUN`의 캐시는 자동으로 무효화되지 않으므로, 베이스를 새로 받고 싶으면 `--pull`, 특정 단계를 다시 빌드하려면 `--no-cache-filter builder`, 전체를 다시 빌드하려면 `--no-cache`를 씁니다.

**(3) 테스트가 기본 빌드에서 실행되지 않을 때**

`test` 스테이지를 마지막 `scratch` 스테이지 **뒤에** 두면 최종 이미지에는 영향이 없고, 기본 `docker build`에서는 BuildKit이 타깃이 의존하지 않는 `test` 스테이지를 건너뜁니다. 테스트를 돌리려면 `docker build --target test .`를 따로 실행합니다.

### 7-8. 오류 빠른 참조표

| 증상 | 원인 | 해결 |
|---|---|---|
| `exec /usr/local/bin/app: no such file or directory` | 동적 링크 바이너리를 scratch에서 실행 | `CGO_ENABLED=0`, `ldd`로 확인 |
| `exec format error` | CPU 아키텍처 불일치 | `--platform linux/amd64` 또는 buildx |
| `/bin/sh: no such file or directory` | 셸 형식 CMD/ENTRYPOINT | JSON 배열 형식 |
| `x509: certificate signed by unknown authority` | CA 인증서 없음 | `COPY --from=builder /etc/ssl/certs/ca-certificates.crt ...` |
| `unknown time zone Asia/Seoul` | `/usr/share/zoneinfo` 없음 | `import _ "time/tzdata"` 또는 `-tags timetzdata` |
| `...: "/파일": not found` | 컨텍스트에 파일 없음 | 경로·`go.sum`·`.dockerignore` 확인 |
| `listen tcp :8080: bind: address already in use` | 포트 중복 | `-p 9090:9090 -e PORT=9090` |
| `port is already allocated` | 호스트 포트를 다른 프로세스가 사용 | 호스트 포트 변경 |
| `target stage "x" could not be found` | `--target` 이름 오타 | `AS` 이름 확인 |
| 패키지 최신화가 안 됨 | `RUN` 캐시 재사용 | `--pull --no-cache` |
| hadolint DL3007/DL3020/DL3025 | 태그 `latest`/`ADD`/셸 형식 | 태그 고정, `COPY`, JSON 배열 |

## 8장. 마무리 체크리스트

- [ ] 빌드 단계와 실행 단계를 나누고, 실행 단계에는 결과물만 `COPY --from`으로 복사했다.
- [ ] 단계 이름(`AS builder`)을 붙여 `COPY --from=builder`, `--target builder`로 참조한다.
- [ ] `go.mod`·`go.sum`을 소스보다 먼저 복사해 의존성 레이어를 캐시한다.
- [ ] `CGO_ENABLED=0`, `-trimpath`, `-ldflags="-s -w"`로 정적·재현 가능한 바이너리를 만든다.
- [ ] `file`과 `ldd`로 정적 링크를 확인했다(`statically linked`, `not a dynamic executable`).
- [ ] `scratch`라면 CA 인증서와 시간대 DB(내장 또는 복사)를 챙겼다.
- [ ] `USER`를 root가 아닌 숫자 UID/GID로 지정했다.
- [ ] `ENTRYPOINT`/`CMD`는 JSON 배열(exec form)이다.
- [ ] `.dockerignore`에 `.git`, 빌드 산출물, `.env`를 넣고 하위 폴더 패턴은 `**/`로 적었다.
- [ ] `hadolint Dockerfile`이 통과하고, 테스트는 `--target test`로 돌린다.
- [ ] `EXPOSE`는 문서용일 뿐, `docker run -p`로 포트를 연결해야 한다는 걸 기억한다.

같은 서버를 단일 스테이지로 빌드하면 최소 75.4MB(Go 툴체인 포함)가 되지만, 멀티스테이지로 바꾸면 바이너리와 CA 인증서만 남는 약 3MB 이미지가 됩니다. `docker history`로 레이어를 보면 `COPY` 두 줄이 실질적인 내용물이고, 나머지 `ENV`·`USER`·`EXPOSE`·`ENTRYPOINT`는 설정 메타데이터만 바꿉니다. 이미지가 작아지면 전송·시작이 빨라지고, 컴파일러와 셸이 빠지면서 취약점 표면도 함께 줄어듭니다.

이어서 보면 좋은 글입니다.

- [Docker 개념 3분 정리: 이미지·컨테이너·볼륨](/%EB%B8%94%EB%A1%9C%EA%B7%B8%20&%20devops/docker/)
- [Docker Compose 입문: docker-compose.yml 하나로 Nginx + DB 띄우기](/%EB%B8%94%EB%A1%9C%EA%B7%B8%20&%20devops/docker-compose-guide/)
- [도커 용량 부족: prune 정리법](/%EB%B8%94%EB%A1%9C%EA%B7%B8%20&%20devops/docker-disk-space-prune-log-limit/)
- [깃허브 액션 CI/CD 자동화 예제](/%EB%B8%94%EB%A1%9C%EA%B7%B8%20&%20devops/github-actions-ci-cd-guide/)
- [systemd로 서비스 24시간 유지하기](/linux/linux-systemd-service/)

## 참고

- Docker Docs — Multi-stage builds: <https://docs.docker.com/build/building/multi-stage/>
- Docker Docs — Optimize cache usage in builds: <https://docs.docker.com/build/cache/optimize/>
- Docker Docs — Build cache invalidation: <https://docs.docker.com/build/cache/invalidation/>
- Docker Docs — Build context · .dockerignore: <https://docs.docker.com/build/concepts/context/>
- Docker Docs — Dockerfile reference: <https://docs.docker.com/reference/dockerfile/>
- Docker Docs — Building best practices: <https://docs.docker.com/build/building/best-practices/>
- Docker Docs — BuildKit: <https://docs.docker.com/build/buildkit/>
- hadolint (규칙·릴리스): <https://github.com/hadolint/hadolint>
- Go Packages — time/tzdata: <https://pkg.go.dev/time/tzdata>
- distroless: <https://github.com/GoogleContainerTools/distroless>

## 부록: 이 글을 검증한 방법

- **Go 앱**: Go 1.27.5(linux/amd64)로 `go vet`·`go test -count=1 -v ./...` 통과(2개 테스트), 바이너리 빌드 2종의 크기·`file`·`ldd`·`gzip`·tar.gz 크기, 서로 다른 두 폴더에서 빌드한 바이너리의 sha256 일치(`-trimpath`), 빈 환경(`env -i`)에서 실행 후 `curl` 응답(200/405/404), 포트 중복·잘못된 시간대 오류 메시지를 직접 확인했습니다.
- **HTTPS 인증서 오류**: Go 1.27.5 정적 바이너리로 `SSL_CERT_FILE`/`SSL_CERT_DIR`을 비운 상태와 `golang:1.27-alpine` 레이어에서 꺼낸 `ca-certificates.crt`를 지정한 상태를 비교했습니다.
- **Dockerfile 검사**: hadolint 2.17.0(체크섬 일치 확인)으로 본문의 멀티스테이지·단일 스테이지·테스트 스테이지·alpine·distroless Dockerfile이 오류 없이 통과함을 확인했고, 일부러 나쁘게 쓴 예제와 문법 오류 예제의 출력을 그대로 실었습니다.
- **이미지 크기·포함 파일**: 2026-12-28에 Docker Hub·gcr.io 레지스트리에서 받은 linux/amd64 매니페스트의 압축 레이어 크기 합계를 사용했고, 레이어 tar 파일을 내려받아 `/bin/sh`, `/etc/ssl/certs/ca-certificates.crt`, `/usr/share/zoneinfo`, gcc 존재 여부와 파일 크기를 확인했습니다. `golang:1.27-alpine`의 `/usr/local/go/VERSION`은 `go1.27.5`였습니다.
- **.dockerignore**: Docker가 사용하는 `github.com/moby/patternmatcher` v0.6.1로 실제 매칭 결과를 출력했습니다.
- **한계**: 이 작업 환경에 도커 데몬과 권한(사용자 네임스페이스)이 없어 `docker build`/`docker run`은 실행하지 못했습니다. 도커 명령의 동작 설명은 Docker 공식 문서와 BuildKit 소스 코드로 대조했고, 실행 화면 출력은 넣지 않았습니다.
