---
layout: single
title: "curl 사용법: GET·POST·헤더·디버깅"
excerpt: "curl 명령어로 GET·POST 요청과 JSON 전송, 헤더·리다이렉트·타임아웃·상태코드 디버깅까지 실제 실행 예제로 정리했습니다."
classes: wide
toc: true
date: 2026-12-14 09:14:50 +0900
categories: [Network]
tags: [네트워크, 리눅스 명령어, 개발 환경, 트러블슈팅]
---

> **한눈에 보기**
> 1. **GET 요청**: `curl -sS "https://example.com/api/items?page=2"` — 주소만 주면 GET입니다. 헤더까지 보려면 `-i`, 헤더만 보려면 `-I`.
> 2. **POST JSON**: `curl -sS --json '{"name":"demo"}' https://example.com/api/items` — `Content-Type` 과 `Accept` 를 알아서 붙여 줍니다.
> 3. **파일 업로드**: `curl -sS -F "file=@report.csv" https://example.com/upload` — `@` 를 붙여야 파일로 읽습니다.
> 4. **실패 판정**: `curl -sS -f -o /dev/null -w "%{http_code}\n" https://example.com/health` — 4xx·5xx면 종료코드 22로 실패합니다.

안녕하세요! 오늘은 서버를 다루는 사람이라면 하루에도 몇 번씩 치게 되는 **`curl` 명령**을 정리해 보겠습니다.

브라우저에서는 잘 열리는 API가 파이썬 스크립트에서는 401이 나오고, 배포 직후 "응답이 이상하다"는 연락을 받으면 결국 터미널에서 `curl` 한 줄을 치게 됩니다. 그런데 막상 치려고 하면 `-d` 인지 `-F` 인지, 왜 `-L` 을 붙였더니 POST가 사라졌는지, `-f` 를 붙였더니 응답 본문이 안 보이는지 헷갈립니다.

이 글은 **"보내고(GET·POST), 확인하고(헤더·상태코드), 막혔을 때 원인을 찾는(디버깅)"** 세 가지 목적에 맞춰 `curl` 을 정리합니다. 모든 명령과 출력은 글 아래에 소개하는 **로컬 테스트 서버**를 띄워 직접 실행한 결과이므로, 그대로 따라 하면 같은 화면을 보게 됩니다. 지금 막힌 오류가 있다면 [14장](#14장-자주-겪는-오류와-해결)의 표부터 보셔도 됩니다.

## 이 글의 실습 환경

`curl` 은 리눅스·macOS에는 기본으로 들어 있고, 윈도우 10 이후에도 `curl.exe` 가 함께 설치됩니다. 버전은 이렇게 확인합니다.

```bash
curl --version | head -1
```

```text
curl 8.14.1 (x86_64-pc-linux-gnu) libcurl/8.14.1 OpenSSL/3.5.7 zlib/1.3.1 brotli/1.1.0 zstd/1.5.7 libidn2/2.3.8 libpsl/0.21.2 libssh2/1.11.1 nghttp2/1.64.0 nghttp3/1.8.0 librtmp/2.3 OpenLDAP/2.6.10
```

첫 줄만 봐도 쓸 수 있는 기능이 보입니다. `libcurl` 버전, **TLS 백엔드(여기서는 OpenSSL)**, `zstd`·`brotli` 압축 지원, HTTP/2(`nghttp2`) 지원 여부입니다. 나중에 인증서 오류가 났을 때 "이 시스템이 어떤 TLS 구현을 쓰는지"를 확인하는 데 이 정보가 필요합니다.

실습용 서버는 파이썬 표준 라이브러리만으로 만든 아래 파일 하나면 충분합니다. `demo_server.py` 로 저장하고 실행하세요.

```python
# demo_server.py: curl 실습용 최소 HTTP 서버 (파이썬 표준 라이브러리만 사용)
import json
import time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs, urlparse


class Demo(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"

    def _read_body(self):
        length = int(self.headers.get("Content-Length") or 0)
        return self.rfile.read(length) if length else b""

    def _reply(self, code, payload, headers=None):
        body = payload if isinstance(payload, bytes) else json.dumps(payload, ensure_ascii=False).encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        for key, value in (headers or {}).items():
            self.send_header(key, value)
        self.end_headers()
        if self.command != "HEAD":
            self.wfile.write(body)

    def _handle(self):
        url = urlparse(self.path)
        query = {k: v[0] for k, v in parse_qs(url.query).items()}
        body = self._read_body()

        if url.path == "/get":
            self._reply(200, {"method": self.command, "query": query})
        elif url.path == "/post":          # JSON만 받는 API라고 가정
            if not self.headers.get("Content-Type", "").startswith("application/json"):
                return self._reply(415, {"error": "unsupported_media_type"})
            try:
                return self._reply(200, {"json": json.loads(body or b"null")})
            except ValueError:
                return self._reply(400, {"error": "invalid_json"})
        elif url.path == "/form":
            form = {k: v[0] for k, v in parse_qs(body.decode()).items()}
            self._reply(200, {"form": form})
        elif url.path == "/upload":
            ctype = self.headers.get("Content-Type", "")
            files = []
            if "boundary=" in ctype:
                boundary = ctype.split("boundary=")[1].encode()
                for part in body.split(b"--" + boundary):
                    if b'filename="' in part:
                        name = part.split(b'name="')[1].split(b'"')[0].decode()
                        filename = part.split(b'filename="')[1].split(b'"')[0].decode()
                        size = len(part.split(b"\r\n\r\n", 1)[1][:-2])
                        files.append({"name": name, "filename": filename, "size": size})
            self._reply(200, {"files": files})
        elif url.path == "/redirect":
            self._reply(302, {"moved": True}, {"Location": "/get?from=redirect"})
        elif url.path == "/slow":
            time.sleep(float(query.get("delay", "3")))
            self._reply(200, {"slept": query.get("delay")})
        elif url.path == "/headers":
            self._reply(200, {"headers": dict(self.headers)})
        elif url.path == "/auth":
            if self.headers.get("Authorization", "").startswith("Bearer "):
                self._reply(200, {"ok": True})
            else:
                self._reply(401, {"error": "unauthorized"})
        elif url.path == "/echo":
            self._reply(200, {"bytes": len(body), "body": body.decode("utf-8", "replace")})
        elif url.path == "/error":
            self._reply(500, {"error": "internal"})
        elif url.path == "/flaky":           # 두 번은 503, 세 번째는 200
            self.server.hits = getattr(self.server, "hits", 0) + 1
            self._reply(200 if self.server.hits > 2 else 503, {"attempt": self.server.hits})
        elif url.path == "/status":
            self._reply(int(query.get("code", "200")), {"code": query.get("code")})
        else:
            self._reply(404, {"error": "not_found"})

    do_GET = _handle
    do_POST = _handle
    do_HEAD = _handle

    def log_message(self, *args):   # 접근 로그는 끈다
        pass


if __name__ == "__main__":
    print("http://127.0.0.1:8000 에서 대기 중 (Ctrl+C 로 종료)")
    ThreadingHTTPServer(("127.0.0.1", 8000), Demo).serve_forever()
```

```bash
python3 demo_server.py
```

```text
http://127.0.0.1:8000 에서 대기 중 (Ctrl+C 로 종료)
```

이 서버는 `/get`(쿼리 돌려주기), `/post`(JSON만 받고 아니면 415), `/form`, `/upload`(멀티파트 파일), `/redirect`(302), `/slow`(지연), `/headers`(받은 헤더), `/auth`(Bearer 필요), `/echo`(본문 그대로 돌려주기), `/error`(500), `/flaky`(두 번 503 뒤 성공), `/status?code=`(원하는 코드)를 제공합니다. 실제 API처럼 **일부러 까다롭게** 만들어 두었으니, 아래 예제의 오류를 직접 재현해 볼 수 있습니다.

참고로 예제의 `http://127.0.0.1:8000` 자리에 실제 서비스 주소를 넣으면 그대로 실무에 쓸 수 있습니다. 실제 주소는 `https://example.com` 처럼 자리표시자로만 적었습니다.

## 1장. curl은 무엇을 확인할 때 쓰는가

`curl` 은 **URL 하나로 HTTP 요청을 만들어 보내고, 받은 응답을 그대로 보여 주는 도구**입니다. 브라우저와 결정적으로 다른 점은, 브라우저가 알아서 해 주는 일(리다이렉트 따라가기, 쿠키 저장, 헤더 자동 추가, 인증서 예외 처리)을 `curl` 은 **시키지 않으면 하지 않는다**는 것입니다.

그래서 문제 원인을 찾을 때 `curl` 이 유용합니다.

- 브라우저에서는 되는데 스크립트에서는 안 될 때: 브라우저가 붙이던 헤더·쿠키가 없어서일 수 있습니다.
- 401·403이 날 때: 어떤 인증 헤더가 실제로 나갔는지 `-v` 로 확인합니다.
- 리다이렉트가 의심될 때: `-L` 없이 호출해 302를 확인합니다.
- "응답이 이상하다"는 말을 들었을 때: 상태코드와 본문을 그대로 받아 봅니다.

## 2장. 기본 GET: 응답 확인하고 저장하기

가장 기본형은 주소만 주는 것입니다. `-s`(진행률 숨김)와 `-S`(오류는 표시)는 거의 항상 같이 붙입니다.

```bash
curl -sS "http://127.0.0.1:8000/get?name=curl"
```

```text
{"method": "GET", "query": {"name": "curl"}}
```

`-s` 만 붙이면 실패했을 때 **아무 말도 하지 않고** 조용히 끝납니다. 자동화 스크립트에서 "왜 아무 일도 안 일어나지"의 절반은 이 조용한 실패입니다. `-sS` 로 오류 메시지는 남기세요.

### 응답 헤더까지 보기: `-i`

```bash
curl -sS -i "http://127.0.0.1:8000/get?name=curl"
```

```text
HTTP/1.1 200 OK
Server: BaseHTTP/0.6 Python/3.12.16
Date: Mon, 14 Dec 2026 00:08:59 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 44

{"method": "GET", "query": {"name": "curl"}}
```

### 헤더만 보기: `-I`

```bash
curl -sS -I "http://127.0.0.1:8000/get"
```

```text
HTTP/1.1 200 OK
Server: BaseHTTP/0.6 Python/3.12.16
Date: Mon, 14 Dec 2026 00:08:59 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 31
```

`-I` 는 **HEAD 요청**입니다. 본문을 받지 않으니 파일이 큰지, 리다이렉트가 걸렸는지, 캐시 헤더가 무엇인지 빠르게 볼 때 좋습니다. 반대로 `-i` 는 **GET 요청에 헤더를 덧붙여** 보여 줍니다. 서버가 HEAD를 막아 두었다면 `-I` 는 405가 날 수 있으니, 그럴 때는 `-i` 를 쓰세요.

| 옵션 | 요청 | 출력 | 쓰는 상황 |
|---|---|---|---|
| (없음) | GET | 본문만 | 응답 내용만 필요할 때 |
| `-i` | GET | 헤더 + 본문 | 헤더와 본문을 함께 볼 때 |
| `-I` | HEAD | 헤더만 | 존재 확인, 크기·캐시·리다이렉트 확인 |
| `-o 파일` | GET | 파일로 저장 | 결과를 남길 때 |
| `-O` | GET | URL의 파일명으로 저장 | 내려받기 |

### 파일로 저장: `-o` 와 `-O`

```bash
curl -sS -o work/answer.json "http://127.0.0.1:8000/get?name=save" && cat work/answer.json
```

```text
{"method": "GET", "query": {"name": "save"}}
```

`-O`(대문자)는 **URL 마지막 조각을 파일명으로** 씁니다. 저장 위치를 바꾸려면 `--output-dir` 를 함께 씁니다.

```bash
curl -sS -O --output-dir work "http://127.0.0.1:8000/status?code=200" && ls work/status
```

```text
work/status
```

`-o` 는 `-o -` 처럼 쓰면 표준 출력으로 내보냅니다. 파이프로 다른 명령에 넘길 때 유용합니다.

## 3장. 쿼리 파라미터: `-G --data-urlencode`

검색어처럼 **한글·공백·특수문자**가 들어가는 파라미터는 직접 URL에 붙이면 깨지기 쉽습니다. 이때 `-G`(데이터를 쿼리로)와 `--data-urlencode`(값을 인코딩)를 씁니다.

```bash
curl -sS -G "http://127.0.0.1:8000/get" --data-urlencode "q=리눅스 curl" --data-urlencode "page=2"
```

```text
{"method": "GET", "query": {"q": "리눅스 curl", "page": "2"}}
```

서버는 **디코딩된 값**을 받습니다. 실제로 나간 URL을 확인하고 싶다면 `-w "%{url_effective}"` 로 볼 수 있습니다.

```text
http://127.0.0.1:8000/get?q=%eb%a6%ac%eb%88%85%ec%8a%a4+curl&page=2
```

### `-G` 를 빼먹으면 GET이 아니라 POST가 됩니다

여기가 가장 흔한 함정입니다. `--data-urlencode` 와 `-d` 는 **"본문을 보내라"** 는 뜻이라, `-G` 가 없으면 메서드가 POST로 바뀌고 값은 쿼리가 아니라 본문으로 나갑니다.

```bash
curl -sS "http://127.0.0.1:8000/get" --data-urlencode "q=리눅스 curl"
```

```text
{"method": "POST", "query": {}}
```

"쿼리를 붙였는데 서버가 파라미터를 못 받는다"면 십중팔구 `-G` 가 빠진 것입니다.

## 4장. POST로 JSON 보내기

요즘 API는 대부분 JSON을 받습니다. 필요한 것은 세 가지입니다. **메서드(POST), 본문, `Content-Type` 헤더.**

```bash
curl -sS -X POST "http://127.0.0.1:8000/post" -H "Content-Type: application/json" -d '{"title":"curl 실습","count":3}'
```

```text
{"json": {"title": "curl 실습", "count": 3}}
```

`-d` 는 `--data` 의 짧은 형태로, **POST로 보내고 `Content-Type: application/x-www-form-urlencoded` 를 기본으로 붙입니다.** 그래서 JSON을 보낼 때는 `-H` 로 타입을 반드시 바꿔 줘야 합니다.

### 본문이 길면 파일로: `-d @파일`

```bash
curl -sS -X POST "http://127.0.0.1:8000/post" -H "Content-Type: application/json" -d @work/body.json
```

```text
{"json": {"title": "파일에서 읽은 본문", "count": 5}}
```

`@` 로 시작하면 그 뒤를 파일 이름으로 읽습니다. 셸 따옴표 지옥에서 벗어나는 가장 좋은 방법입니다.

### 더 짧게: `--json`

curl 7.82 이후에는 `--json` 한 줄이면 위의 세 가지를 대신합니다.

```bash
curl -sS --json '{"title":"--json 옵션","count":7}' "http://127.0.0.1:8000/post"
```

```text
{"json": {"title": "--json 옵션", "count": 7}}
```

`--json` 은 내부적으로 `--data-binary` 에 `Content-Type: application/json` 과 `Accept: application/json` 을 붙인 것과 같습니다. 다만 **보내는 데이터가 진짜 JSON인지 검사하지는 않습니다.** 문법 오류는 서버가 판단합니다.

### `Content-Type` 을 빼먹으면? (415)

```bash
curl -sS -i -X POST "http://127.0.0.1:8000/post" -d '{"title":"헤더 없음"}'
```

```text
HTTP/1.1 415 Unsupported Media Type
Server: BaseHTTP/0.6 Python/3.12.16
Date: Mon, 14 Dec 2026 00:13:24 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 35

{"error": "unsupported_media_type"}
```

본문은 멀쩡한 JSON인데 서버가 **"지원하지 않는 형식"** 이라고 답합니다. `-H "Content-Type: application/json"` 한 줄이 빠진 것입니다. 실무에서 415를 만나면 본문보다 헤더를 먼저 보세요.

### 따옴표를 잘못 감싸면? (400)

JSON은 큰따옴표를 쓰는데, 셸에서 큰따옴표로 전체를 감싸면 **셸이 따옴표를 먼저 먹어 버립니다.**

```bash
curl -sS -i -X POST "http://127.0.0.1:8000/post" -H "Content-Type: application/json" -d "{"title":"ok"}"
```

```text
HTTP/1.1 400 Bad Request
Server: BaseHTTP/0.6 Python/3.12.16
Date: Mon, 14 Dec 2026 00:13:24 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 25

{"error": "invalid_json"}
```

서버가 받은 본문은 `{title:ok}` 가 됩니다. **JSON은 작은따옴표로 감싸고, 안쪽은 큰따옴표**를 쓰는 것이 원칙입니다. 본문이 길면 `-d @파일` 이 답입니다.

## 5장. 폼 데이터와 본문 그대로 보내기

`-d` 는 기본이 `application/x-www-form-urlencoded` 입니다. 로그인 폼, 간단한 설정 전송은 이 형식으로 충분합니다.

```bash
curl -sS -X POST "http://127.0.0.1:8000/form" -d "user=ingu&memo=hello"
```

```text
{"form": {"user": "ingu", "memo": "hello"}}
```

### 한글·특수문자가 들어가면 `--data-urlencode`

```bash
curl -sS -X POST "http://127.0.0.1:8000/form" --data-urlencode "user=강인구" --data-urlencode "memo=안녕하세요 & 반가워요"
```

```text
{"form": {"user": "강인구", "memo": "안녕하세요 & 반가워요"}}
```

같은 값을 그냥 `-d` 로 보내면 어떻게 될까요? 값 안의 `&` 를 **필드 구분자로 해석**해 버립니다.

```bash
curl -sS -X POST "http://127.0.0.1:8000/form" -d "memo=안녕하세요 & 반가워요"
```

```text
{"form": {"memo": "안녕하세요 "}}
```

`&` 뒤가 잘려 나갔습니다. 값에 `&`, `=`, `+`, 공백, 한글이 들어가면 `--data-urlencode` 를 쓰세요.

### 개행을 살려야 하면 `--data-binary`

`-d @파일` 은 파일을 읽으면서 **개행(CR·LF)을 제거**합니다. 본문을 바이트 그대로 보내야 하면 `--data-binary` 입니다.

```bash
printf 'line1\nline2\n' > work/raw.txt
curl -sS -X POST "http://127.0.0.1:8000/echo" -d @work/raw.txt; echo
curl -sS -X POST "http://127.0.0.1:8000/echo" --data-binary @work/raw.txt; echo
```

```text
{"bytes": 10, "body": "line1line2"}
{"bytes": 12, "body": "line1\nline2\n"}
```

같은 12바이트 파일인데 `-d` 는 10바이트, `--data-binary` 는 12바이트로 나갑니다. 서명(signature) 검증이나 JSON 파일을 그대로 보낼 때 이 차이가 문제를 만듭니다.

### 표준입력으로: `-d @-`

```bash
echo '{"a":1}' | curl -sS -X POST "http://127.0.0.1:8000/post" -H "Content-Type: application/json" -d @-
```

```text
{"json": {"a": 1}}
```

앞 명령의 출력을 그대로 넘기는 파이프라인에서 자주 씁니다.

## 6장. 파일 업로드: `-F`

파일은 `-d` 가 아니라 **`-F`(멀티파트)** 로 보냅니다. `@` 를 붙여야 "파일로 읽어라"는 뜻입니다.

```bash
printf 'id,name\n1,demo\n' > work/data.csv
curl -sS -X POST "http://127.0.0.1:8000/upload" -F "file=@work/data.csv"
```

```text
{"files": [{"name": "file", "filename": "data.csv", "size": 15}]}
```

파일 이름과 타입은 `;` 로 덧붙입니다. 서버가 확장자 대신 MIME 타입을 보는 경우에 필요합니다.

```bash
curl -sS -X POST "http://127.0.0.1:8000/upload" -F "file=@work/data.csv;filename=report-2026.csv;type=text/csv"
```

```text
{"files": [{"name": "file", "filename": "report-2026.csv", "size": 15}]}
```

필드와 파일을 함께 보낼 때는 `-F` 를 여러 번 씁니다.

```bash
curl -sS -X POST "http://127.0.0.1:8000/upload" -F "file=@work/data.csv" -F "memo=테스트 업로드"
```

```text
{"files": [{"name": "file", "filename": "data.csv", "size": 15}]}
```

### 값이 `@` 로 시작하면 파일로 오해됩니다

`-F "memo=@work/data.csv"` 는 메모가 아니라 **파일 업로드**가 됩니다. 값이 `@` 로 시작하는 문자열을 보내야 하면 `--form-string` 을 쓰세요.

```bash
curl -sS -X POST "http://127.0.0.1:8000/upload" --form-string "memo=@work/data.csv"
```

```text
{"files": []}
```

파일이 하나도 없으니(`files` 가 빈 배열) 문자열로 들어간 것을 알 수 있습니다. 반대로 `-F` 였다면 위에서처럼 `data.csv` 파일이 딸려 갔습니다.

## 7장. 헤더 다루기

커스텀 헤더는 `-H` 입니다. 여러 개면 `-H` 를 반복합니다.

```bash
curl -sS "http://127.0.0.1:8000/headers" -H "X-Request-Id: demo-1234" -H "Accept-Language: ko-KR"
```

```text
{"headers": {"Host": "127.0.0.1:8000", "User-Agent": "curl/8.14.1", "Accept": "*/*", "X-Request-Id": "demo-1234", "Accept-Language": "ko-KR"}}
```

헤더가 많아지면 파일로 빼 둘 수 있습니다. 한 줄에 `이름: 값` 형태로 적습니다.

```bash
curl -sS "http://127.0.0.1:8000/headers" -H @work/headers.txt
```

```text
{"headers": {"Host": "127.0.0.1:8000", "User-Agent": "curl/8.14.1", "Accept": "*/*", "X-Request-Id": "from-file", "Accept-Language": "ko-KR"}}
```

### 기본 헤더를 지우려면 이름 뒤에 콜론만

curl이 자동으로 붙이는 `Accept`, `User-Agent` 등을 없애고 싶을 때는 **값 없이 이름 뒤에 콜론만** 적습니다.

```bash
curl -sS "http://127.0.0.1:8000/headers" -H "Accept:" -H "User-Agent: demo"
```

```text
{"headers": {"Host": "127.0.0.1:8000", "User-Agent": "demo"}}
```

보시는 것처럼 `Accept` 가 사라지고 `User-Agent` 는 바뀌었습니다. "서버가 `Accept` 헤더 때문에 다른 응답을 준다"는 의심이 들 때 이 방법으로 확인합니다.

## 8장. 인증: `-u` 와 Bearer 토큰

### Basic 인증: `-u 아이디:비밀번호`

`-u` 는 `Authorization: Basic ...` 헤더를 만들어 줍니다. 실제로 어떤 헤더가 나가는지는 `-v` 로 확인합니다.

```bash
curl -sS -u "demo:change-me" -v "http://127.0.0.1:8000/headers" -o /dev/null 2>&1 | grep Authorization
```

```text
> Authorization: Basic ZGVtbzpjaGFuZ2UtbWU=
```

Basic 인증은 **비밀번호를 base64로 감싼 것뿐**이라 암호화가 아닙니다. 반드시 HTTPS에서만 쓰세요. 비밀번호를 명령줄에 적으면 셸 기록과 프로세스 목록에 남으므로, 실제로는 `-u "$USER:$PASS"` 처럼 환경변수를 쓰는 편이 낫습니다. `-u 아이디` 처럼 비밀번호를 빼면 입력 프롬프트가 뜹니다.

### Bearer 토큰

```bash
curl -sS -H "Authorization: Bearer $TOKEN" "http://127.0.0.1:8000/auth"
```

```text
{"ok": true}
```

토큰이 없으면 401입니다.

```bash
curl -sS -o /dev/null -w "%{http_code}\n" "http://127.0.0.1:8000/auth"
```

```text
401
```

토큰은 **절대 글·스크립트·깃허브에 그대로 적지 마세요.** `export TOKEN=...` 로 환경변수에 넣거나, 비밀 관리 도구를 쓰고, 본문·로그에는 `CHANGE_ME_TOKEN` 같은 자리표시자만 남기는 습관이 좋습니다.

## 9장. 리다이렉트: `-L` 과 메서드가 바뀌는 함정

`curl` 은 기본적으로 **리다이렉트를 따라가지 않습니다.** 302를 그대로 보여 줍니다.

```bash
curl -sS -o /dev/null -w "%{http_code} %{redirect_url}\n" "http://127.0.0.1:8000/redirect"
```

```text
302 http://127.0.0.1:8000/get?from=redirect
```

따라가려면 `-L`(또는 `--location`)을 붙입니다.

```bash
curl -sS -L "http://127.0.0.1:8000/redirect"
```

```text
{"method": "GET", "query": {"from": "redirect"}}
```

### POST에 `-L` 을 붙이면 메서드가 GET으로 바뀔 수 있습니다

여기가 실무에서 자주 사고가 나는 지점입니다. `-d` 로 POST를 보냈는데 서버가 302로 답하면, curl은 그 리다이렉트를 **GET으로 바꿔서** 따라갑니다. 본문도 사라집니다.

```bash
curl -sS -L "http://127.0.0.1:8000/redirect" -d '{"a":1}' -H "Content-Type: application/json"
```

```text
{"method": "GET", "query": {"from": "redirect"}}
```

응답의 `method` 가 `GET` 입니다. POST 데이터는 어디에도 없습니다. 예전에는 `http://` 로 시작하는 주소가 `https://` 로 리다이렉트되는 일이 흔했는데, 그때 POST가 조용히 GET이 되어 "데이터가 저장되지 않는다"는 버그가 생겼습니다.

| 응답 코드 | `-d` 로 보낸 POST + `-L` 일 때 curl 기본 동작 | 메서드·본문 유지 방법 |
|---|---|---|
| 301 | GET으로 바뀜 | `--post301` |
| 302 | GET으로 바뀜 | `--post302` |
| 303 | GET으로 바뀜 (303은 원래 그 용도) | `--post303` |
| 307 | POST 유지, 본문 유지 | 기본이 유지 |
| 308 | POST 유지, 본문 유지 | 기본이 유지 |

한 가지 더, **`-X POST` 를 쓰면 `-L` 을 붙여도 메서드는 바뀌지 않습니다.** 대신 302 뒤에 본문은 버려집니다. "메서드는 POST인데 본문이 없다"는 이상한 상황이 되니, `-X POST` 는 정말 필요한 경우(예: GET으로 보내야 하는 DELETE 같은 특수한 API)에만 쓰고, 평소에는 `-d` 에 맡기는 편이 안전합니다.

따라가다 너무 많이 튀면 curl이 멈춥니다. 기본 한도는 **50회**이고 `--max-redirs` 로 조절합니다. 최종 주소와 상태코드는 `-w` 로 확인합니다.

```bash
curl -sS -L -o /dev/null -w "%{http_code} %{url_effective}\n" "http://127.0.0.1:8000/redirect"
```

```text
200 http://127.0.0.1:8000/get?from=redirect
```

## 10장. 성공·실패 판정: `-f` 와 `--fail-with-body`

기본적으로 `curl` 은 **서버가 500을 줘도 성공(종료코드 0)** 입니다. HTTP 통신 자체는 이루어졌기 때문입니다. 스크립트에서 이걸 성공으로 오해하면 장애를 놓칩니다.

```bash
curl -sS -o /dev/null -w "%{http_code}\n" "http://127.0.0.1:8000/error"
```

```text
500
```

`-f`(=`--fail`)를 붙이면 400 이상에서 **종료코드 22**로 실패합니다.

```bash
curl -sS -f "http://127.0.0.1:8000/error"; echo "exit=$?"
```

```text
curl: (22) The requested URL returned error: 500
exit=22
```

`-f` 의 단점은 **응답 본문을 버린다**는 것입니다. 서버가 `{"error": "internal", "detail": "..."}` 처럼 원인을 알려 줘도 볼 수 없습니다. 그럴 때는 `--fail-with-body`(curl 7.76 이후)를 씁니다.

```bash
curl -sS --fail-with-body "http://127.0.0.1:8000/error"; echo "exit=$?"
```

```text
curl: (22) The requested URL returned error: 500
{"error": "internal"}exit=22
```

본문은 받고, 종료코드는 22입니다. **API 오류 메시지를 로그에 남기면서 실패로 처리하고 싶다면 이 옵션**이 정답입니다.

| 목적 | 명령 | 4xx·5xx일 때 |
|---|---|---|
| 상태코드만 확인 | `-sS -o /dev/null -w "%{http_code}\n"` | 종료코드 0, 코드 출력 |
| 실패로 처리, 본문 불필요 | `-sS -f` | 종료코드 22, 본문 없음 |
| 실패로 처리, 본문 필요 | `-sS --fail-with-body` | 종료코드 22, 본문 있음 |

`-o /dev/null` 은 본문을 버리는 것이고, `-w` 는 마지막에 원하는 값을 찍는 옵션입니다. 이 조합은 상태 점검 스크립트의 표준형입니다.

## 11장. 타임아웃과 재시도

자동화에서 가장 위험한 것은 **끝나지 않는 요청**입니다. curl은 기본적으로 오래 기다립니다.

- `--connect-timeout 3`: **연결**까지만 3초
- `--max-time 10`: 전체(연결+전송) 10초
- `--retry 2`: 일시적 오류면 2회 더 시도

```bash
curl -sS --max-time 1 "http://127.0.0.1:8000/slow?delay=3"; echo "exit=$?"
```

```text
curl: (28) Operation timed out after 1001 milliseconds with 0 bytes received
exit=28
```

`--max-time` 은 이름 그대로 **전체 시간**입니다. 서버가 3초 동안 응답을 주지 않으면 1초에서 끊고 종료코드 28을 냅니다.

### `--retry` 가 재시도하는 오류

curl이 말하는 "일시적 오류"는 정해져 있습니다.

| 구분 | 재시도 대상 |
|---|---|
| HTTP 상태코드 | 408, 429, 500, 502, 503, 504, 522, 524 |
| 시간 초과 | 요청 타임아웃 |
| 연결 오류 | 기본은 아님 (`--retry-connrefused` 로 포함) |
| 4xx (400·401·403·404 등) | 기본은 아님 |

대기 시간은 **1초에서 시작해 두 배씩 늘어나 최대 10분**입니다. `--retry-delay` 를 주면 이 지수 백오프를 끄고 고정 간격이 됩니다. 서버가 `Retry-After` 헤더로 "몇 초 뒤에 다시 오라"고 알려 주면 curl이 그 값을 존중합니다.

```bash
curl -sS --retry 3 --retry-delay 1 "http://127.0.0.1:8000/flaky"; echo "exit=$?"
```

```text
{"attempt": 1}{"attempt": 2}{"attempt": 3}exit=0
```

두 번 503, 세 번째에 200이 와서 결국 성공했습니다. 그런데 출력이 **세 번 찍혔습니다.** 재시도 전에 실패한 응답 본문을 지우지 못하기 때문입니다(표준 출력으로 받을 때). 그래서 **재시도와 함께 쓸 때는 반드시 `-o 파일` 로 받으세요.** 파일이면 curl이 실패한 시도의 내용을 지우고 다시 씁니다. 그리고 전체 재시도 시간을 제한하려면 `--retry-max-time` 을 함께 씁니다. `--max-time` 은 재시도할 때마다 다시 세어지기 때문입니다.

## 12장. 디버깅: `-v` 와 `--trace-ascii` 읽는 법

"요청이 어떻게 나갔는지"를 보는 가장 빠른 방법은 `-v`(verbose)입니다.

```bash
curl -sS -v "http://127.0.0.1:8000/get?name=verbose"
```

```text
*   Trying 127.0.0.1:8000...
* Connected to 127.0.0.1 (127.0.0.1) port 8000
* using HTTP/1.x
> GET /get?name=verbose HTTP/1.1
> Host: 127.0.0.1:8000
> User-Agent: curl/8.14.1
> Accept: */*
>
* Request completely sent off
< HTTP/1.1 200 OK
< Server: BaseHTTP/0.6 Python/3.12.16
< Date: Mon, 14 Dec 2026 00:09:03 GMT
< Content-Type: application/json; charset=utf-8
< Content-Length: 47
<
{ [47 bytes data]
* Connection #0 to host 127.0.0.1 left intact
{"method": "GET", "query": {"name": "verbose"}}
```

읽는 법은 접두사 세 개만 알면 됩니다.

| 접두사 | 의미 |
|---|---|
| `*` | curl 내부 정보 (연결, DNS, TLS 협상, HTTP 버전) |
| `>` | 내가 **보낸** 요청 헤더와 요청 줄 |
| `<` | 서버가 **보낸** 응답 헤더 |
| `{ [n bytes data]` | 본문을 받는 중이라는 표시 |

여기서 확인할 것은 세 가지입니다. **요청 메서드와 경로가 맞는지**(`> GET /get?name=verbose`), **`Host` 가 맞는지**, **`Authorization` 같은 인증 헤더가 실제로 실렸는지**. 401이 날 때 `>` 줄에 `Authorization` 이 없다면 curl이 아니라 내 명령이 문제입니다.

HTTPS에서는 `*` 줄에 TLS 정보가 함께 나옵니다. `ALPN: curl offers h2,http/1.1` 은 HTTP/2 협상 시도, `TLSv1.3 (IN), TLS handshake` 는 핸드셰이크 단계입니다. 인증서 오류가 나면 이 구간에서 끊깁니다.

### 더 자세히: `--trace-ascii`

`-v` 는 본문을 생략하지만, `--trace-ascii` 는 **보내고 받은 바이트까지** 보여 줍니다. `-` 를 주면 표준 출력으로 나옵니다.

```bash
curl -sS --trace-ascii - "http://127.0.0.1:8000/get?name=trace"
```

```text
== Info:   Trying 127.0.0.1:8000...
== Info: Connected to 127.0.0.1 (127.0.0.1) port 8000
== Info: using HTTP/1.x
=> Send header, 92 bytes (0x5c)
0000: GET /get?name=trace HTTP/1.1
001e: Host: 127.0.0.1:8000
0034: User-Agent: curl/8.14.1
004d: Accept: */*
005a:
== Info: Request completely sent off
<= Recv header, 17 bytes (0x11)
0000: HTTP/1.1 200 OK
...
```

`=>` 가 보낸 것, `<=` 가 받은 것입니다. 숫자는 바이트 오프셋이라 "어디까지 실제로 나갔는지"를 볼 때 유용합니다. `--trace-time` 을 붙이면 각 줄에 시각이 붙어 **어느 구간에서 지연되는지** 알 수 있습니다.

```text
09:07:54.525814 == Info:   Trying 127.0.0.1:8123...
09:07:54.525920 => Send header, 82 bytes (0x52)
```

이 두 옵션은 출력이 많으니, **파일로 남기고** 원하는 부분만 `grep` 하는 편이 좋습니다.

```bash
curl -sS --trace-ascii trace.log --trace-time "https://example.com/" -o /dev/null
grep "<= Recv header" trace.log | head -3
```

```text
09:13:29.029191 <= Recv header, 13 bytes (0xd)
09:13:29.029208 <= Recv header, 37 bytes (0x25)
09:13:29.029217 <= Recv header, 40 bytes (0x28)
```

### `-w` 로 뽑을 수 있는 값들

`-w`(write-out)는 응답이 끝난 뒤 원하는 값을 찍습니다. 디버깅과 모니터링에 특히 유용한 것들입니다.

| 변수 | 의미 |
|---|---|
| `%{http_code}` | HTTP 상태코드 (200, 404 …) |
| `%{content_type}` | 응답 Content-Type |
| `%{size_download}` | 받은 본문 바이트 수 |
| `%{time_total}` | 전체 소요 시간(초) |
| `%{time_connect}` | 연결까지 걸린 시간 |
| `%{redirect_url}` | 리다이렉트될 주소 |
| `%{url_effective}` | 리다이렉트까지 거친 최종 주소 |
| `%{num_redirects}` | 거친 리다이렉트 횟수 |

```bash
curl -sS -o /dev/null -w "http=%{http_code} type=%{content_type} size=%{size_download} time=%{time_total}\n" "http://127.0.0.1:8000/get"
```

```text
http=200 type=application/json; charset=utf-8 size=30 time=0.000535
```

`\n` 을 빠뜨리면 다음 출력과 붙어 버리니 꼭 넣으세요.

## 13장. 스크립트에서 쓰는 안전한 기본형

지금까지의 내용을 한 곳에 모으면, 상태 점검 스크립트는 이렇게 됩니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

URL="http://127.0.0.1:8000/get"
BODY="/tmp/health.json"

code=$(curl -sS --fail-with-body -o "$BODY" -w "%{http_code}" \
  --connect-timeout 3 --max-time 10 \
  --retry 2 --retry-delay 1 --retry-max-time 20 \
  "$URL") || { echo "curl 실패(종료코드 $?)" >&2; exit 1; }

if [ "$code" != "200" ]; then
  echo "상태코드 $code, 본문: $(cat "$BODY")" >&2
  exit 1
fi

echo "정상: $code"
```

```text
정상: 200
```

포인트는 네 가지입니다. **`-sS`** 로 조용히 실패하지 않게, **`-f`(또는 `--fail-with-body`)** 로 4xx·5xx를 실패로, **`-o 파일`** 로 재시도 시 본문이 섞이지 않게, **`--max-time`+`--retry-max-time`** 으로 전체 시간을 제한하는 것입니다.

cron에 넣을 때는 `PATH` 가 다르다는 점도 잊지 마세요. [crontab 실행 안됨: 로그 확인법](/linux/crontab-troubleshooting-log-path-guide/)에서 자세히 다뤘습니다.

## 14장. 자주 겪는 오류와 해결

아래 메시지는 모두 이 글의 테스트 서버와 실제 HTTPS 서버에서 재현한 것입니다.

| 메시지 | 의미 | 해결 |
|---|---|---|
| `curl: (6) Could not resolve host: this-host-does-not-exist.invalid` | DNS 조회 실패 | 도메인 오타, 사내 DNS, `/etc/hosts`, 프록시 설정 확인 |
| `curl: (7) Failed to connect to 127.0.0.1 port 9 after 0 ms: Could not connect to server` | 연결 거부 | 서버가 안 떠 있음, 포트·방화벽·바인딩 주소 확인 |
| `curl: (22) The requested URL returned error: 404` | `-f` 로 4xx·5xx를 실패 처리 | 경로 확인, 본문이 필요하면 `--fail-with-body` |
| `curl: (28) Operation timed out after 1001 milliseconds with 0 bytes received` | `--max-time` 초과 | 서버 지연 확인, 값을 늘리거나 `--connect-timeout` 분리 |
| `curl: (52) Empty reply from server` | 연결은 됐는데 응답이 없음 | 서버 크래시, 잘못된 포트에 HTTP가 아닌 서비스, TLS를 HTTP 포트에 시도 |
| `curl: (60) SSL certificate problem: self-signed certificate` | 자체 서명 인증서 | 사내 CA를 `--cacert` 로 지정, 임시 확인만 `-k` |
| `curl: (60) SSL: no alternative certificate subject name matches target ipv4 address` | 인증서 이름과 접속 주소 불일치 | 도메인으로 접속, 인증서 SAN 확인 |
| `curl: (35) SSL connect error` | TLS 핸드셰이크 자체 실패 | 프로토콜·암호화 설정, 중간 장비(프록시) 확인 |

종료코드는 이 정도만 외워 두면 원인을 빨리 좁힐 수 있습니다.

| 코드 | 뜻 |
|---|---|
| 0 | 성공 |
| 6 | 호스트 이름을 풀 수 없음 |
| 7 | 연결 실패 |
| 22 | HTTP 400 이상 (`-f`·`--fail-with-body` 사용 시) |
| 28 | 타임아웃 |
| 35 | TLS 연결 오류 |
| 52 | 서버가 아무것도 보내지 않음 |
| 56 | 수신 중 연결 끊김 |
| 60 | 인증서 검증 실패 |

### 자주 하는 실수 다섯 가지

1. **`-G` 없이 `--data-urlencode`** → GET이 아니라 POST가 되고 쿼리는 비어 있습니다.
2. **`Content-Type` 없이 JSON 전송** → 415. `-H` 또는 `--json`.
3. **큰따옴표로 JSON 감싸기** → 셸이 따옴표를 먹어 400. 작은따옴표 또는 `-d @파일`.
4. **POST에 `-L`** → 302를 만나면 GET으로 바뀌어 본문이 사라집니다. 307·308이거나 `--post302`.
5. **`-f` 만 쓰고 본문을 기대** → 오류 내용이 사라집니다. `--fail-with-body`.

## 마무리

오늘 내용을 다섯 줄로 줄이면 이렇습니다.

1. **보내기**: GET은 주소만, 쿼리는 `-G --data-urlencode`, JSON은 `-H "Content-Type: application/json" -d` 또는 `--json`, 파일은 `-F "file=@경로"`.
2. **확인하기**: `-i`(헤더+본문), `-I`(헤더만), `-o`(저장), `-O`(원래 이름으로 저장).
3. **판정하기**: `-sS -f -o /dev/null -w "%{http_code}\n"` 로 상태코드를 뽑고, 오류 본문이 필요하면 `--fail-with-body`.
4. **기다리기**: `--connect-timeout`·`--max-time`·`--retry`(408·429·5xx만) · 재시도 시에는 `-o 파일`.
5. **원인 찾기**: `-v` 의 `>`(보낸 것)와 `<`(받은 것)를 보고, 바이트까지 필요하면 `--trace-ascii`.

`curl` 은 "브라우저가 해 주던 일을 하나도 해 주지 않는 도구"라서, 처음에는 불편하지만 그만큼 **무엇이 실제로 오갔는지** 정확히 보여 줍니다. API가 이상할 때 브라우저 개발자 도구보다 먼저 `curl -v` 한 줄을 치는 습관이 문제 해결을 가장 빠르게 만듭니다.

HTTPS 쪽으로 더 들어가고 싶다면 [Nginx 리버스 프록시와 HTTPS 인증서 적용](/network/nginx-reverse-proxy-https-certbot-guide/), 인증 방식 자체가 궁금하다면 [인증·인가·암호화·해시 한눈에 이해하기](/network/security-01-authn-authz-crypto-hash/)를 함께 보시면 좋습니다.
