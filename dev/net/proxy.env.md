# Proxy 설정 방법

Proxy의 사용 여부는 Application이 결정한다.

Application이 Proxy를 설정을 참조하는 방법은 대체로 다음 두 가지가 있다.

- OS 환경변수 참조 (HTTP_PROXY, HTTPS_PROXY, NO_PROXY)
- 각 어플리케이션의 설정 파일

네트워크를 사용하는 대부분의 어플리케이션은 환경변수(Windows, Linux 모두)를 참조한다.
그외에 어플리케이션 설정 파일이 지정하는 방식을 지원한다.

## PROXY 환경 변수 설정 및 주의사항

| 환경변수      | 용도                                                                |
| ------------- | ------------------------------------------------------------------- |
| `HTTP_PROXY`  | 목적지 URL이 `http://` 인 요청을 보낼 때 경유할 Proxy 주소          |
| `HTTPS_PROXY` | 목적지 URL이 `https://` 인 요청을 보낼 때 경유할 Proxy 주소         |
| `NO_PROXY`    | Proxy를 거치지 않고 직접(DIRECT) 연결할 목적지 목록 (콤마 `,` 로 구분)      |

- ***Linux와 Windows의 Shell에서 모두 설정이 필요하다.*** Application이 사용하는 환경 변수 이므로 OS로부터 독립적인 성격의 설정이다.
- `HTTP_PROXY` / `HTTPS_PROXY` 의 구분 기준은 **목적지(접속 대상) URL의 scheme** 이다.
  - Proxy 서버 자체와의 통신 방식을 의미하지 않는다.
  - HTTPS 요청은 대부분 Proxy에 `CONNECT` 로 터널을 연 뒤 TLS를 주고받으므로, ⚠️ **`HTTPS_PROXY` 값도 보통 `http://proxy:port` 로 지정한다.**
  - `HTTPS_PROXY` 만 설정하고 `HTTP_PROXY` 를 빠뜨리면 `http://` 요청(예: APT 저장소)은 Proxy를 타지 않는다. 둘 다 설정하는 것이 안전하다.
- `NO_PROXY` 작성 규칙
  - 루프백 주소(**`localhost,127.0.0.1,127.0.0.0/8,::1,.local`**)는 반드시 포함한다. (로컬 서버 접속이 Proxy로 빠지는 문제 방지)
  - `.example.com` 은 `example.com` 의 하위 도메인 전체에 매칭된다. (어플리케이션에 따라 앞의 `.` 없이도 하위 도메인 매칭)
  - 여러 항목을 지정하는 경우 구분자로 comma(`,`) 사용
  - CIDR 표기(`172.21.0.0/16`), 와일드카드(`*`) 지원 여부는 어플리케이션마다 다르다. 미지원 시 해당 항목은 무시된다.
  - 주소내 와일드카드 표현(`*.domain.com,172.21.*`)은 대부분 도구가 지원하지 않음
  - 단독 asterik(`*`) 표현(`NO_PROXY=*` 와 같이)의 경우, 모든 목적 호스트에서 대해서 프록시를 적용하지 않음(OFF)을 의미. 대부분의 도구가 지원함. 사실상 asterik(`*`)을 사용하는 유일한 경우임
  - 포트 지정, 공백 포함은 피한다.
  - curl 기준 `NO_PROXY` 작성 규칙
    - 참조 변수: `no_proxy` → `NO_PROXY` 순으로 확인한다. (`HTTP_PROXY` 와 달리 `NO_PROXY` 는 대문자도 인식)
    - 명령행 `--noproxy <list>` 옵션을 주면 환경변수 값보다 우선한다. (`--noproxy ""` 는 환경변수 무시)
    - 구분자는 comma(`,`)이며, 각 항목 앞뒤 공백은 무시된다.
    - 호스트명 매칭은 **도메인 접미사(suffix) 매칭**이며 대소문자를 구분하지 않는다.
      - `example.com` → `example.com`, `www.example.com` 매칭 / `myexample.com`, `example.com.org` 는 미매칭 (라벨 경계 기준)
      - `.example.com` → 앞의 `.` 은 무시되어 `example.com` 과 동일하게 동작 (`example.com`, `www.example.com` 모두 매칭)
    - 와일드카드는 단독 `*` ("모든 호스트" 의미) 사용만 지원한다. `*.example.com`, `172.21.*` 와 같은 표현은 지원하지 않으므로 `.example.com`, CIDR 로 대체한다.
    - CIDR 표기(`172.21.0.0/16`, `fd00::/8`)는 **curl 7.86.0 이상**에서 지원한다. 이전 버전은 IP 문자열 접두사로 비교되므로 정확한 IP를 적는다.
    - IPv6 주소는 대괄호 없이 적는다. (`::1` O, `[::1]` X)
    - 포트는 지정할 수 없다. (`host:8080` 형태는 매칭되지 않음)
    - ⚠️ **DNS 해석을 하지 않는다.** URL에 적힌 호스트 문자열 그대로 비교하므로, IP/CIDR 항목은 URL이 IP로 적힌 경우에만 매칭된다. (`intra.example.com` 이 `172.21.x.x` 로 해석되어도 `172.21.0.0/16` 으로는 제외되지 않음 → 도메인도 함께 등록)
    - 확인 방법: `curl -v` 출력에서 프록시 경유 시 `Uses proxy env variable ...` / `Connected to <proxy>` , 제외 시 대상 호스트로 직접 `Connected to <host>` 가 표시된다.
    - 대부분의 어플리케이션은 curl의 기준을 수용한다.

    ```sh
    # NO_PROXY 매칭 여부 확인 (프록시 경유 여부를 -v 로 확인)
    curl -v -o /dev/null https://www.example.com 2>&1 | grep -Ei 'proxy|Connected to'

    # 환경변수 대신 명령행으로 일회성 지정
    curl --noproxy "localhost,127.0.0.1,127.0.0.0/8,::1,.local" https://intra.example.com
    ```

- 대소문자
  - 표준이 없어 어플리케이션마다 참조하는 이름이 다를수 있다.
  - 예: `curl` 은 보안상(httpoxy 취약점) 대문자 `HTTP_PROXY` 를 무시하고 소문자 `http_proxy` 만 참조한다.
  - Linux에서는 대문자/소문자를 모두 같은 값으로 설정한다. (Windows 환경변수는 curl이 대소문자를 구분하지 않음)
- 인증 정보
  - `id:pwd` 에 `@`, `:`, `#` 등 특수문자가 있으면 URL 인코딩한다. (예: `@` → `%40`)
  - 환경변수의 계정 정보는 같은 사용자의 모든 프로세스와 로그/`env` 출력에 노출될 수 있으므로 주의한다.

## Windows

- 시스템 환경변수

```ps1
# 현재 세션에만 적용
$env:HTTP_PROXY = "http://[id[:pwd]@]ip|hostname[:port]"
$env:HTTPS_PROXY = "http://[id[:pwd]@]ip|hostname[:port]"
$env:NO_PROXY = "localhost,127.0.0.1,::1,.local,.noproxy.com,172.21.0.0/16"

# 사용자 환경변수로 영구 적용 (새 창부터 반영)
[Environment]::SetEnvironmentVariable("HTTP_PROXY", "http://[id[:pwd]@]ip|hostname[:port]", "User")
[Environment]::SetEnvironmentVariable("HTTPS_PROXY", "http://[id[:pwd]@]ip|hostname[:port]", "User")
[Environment]::SetEnvironmentVariable("NO_PROXY", "localhost,127.0.0.1,127.0.0.0/8,::1,.local,.noproxy.com,172.21.0.0/16", "User")
```

## Linux

```bash
# sudo vi /etc/profile.d/proxy.sh
# vi ~/.bashrc
export HTTP_PROXY=http://[id[:pwd]@]ip|hostname[:port]
export HTTPS_PROXY=http://[id[:pwd]@]ip|hostname[:port]
export NO_PROXY="localhost,127.0.0.1,127.0.0.0/8,::1,.local,.noproxy.com,172.21.0.0/16"
export http_proxy="$HTTP_PROXY"
export https_proxy="$HTTPS_PROXY"
export no_proxy="$NO_PROXY"

# vi /etc/environment - 상수 값만 가능, 쉘 확장 표현 사용 불가
HTTP_PROXY=http://proxy.사내도메인:8080
HTTPS_PROXY=http://proxy.사내도메인:8080
NO_PROXY=localhost,127.0.0.1,127.0.0.0/8,::1,.local,.사내도메인
http_proxy=http://proxy.사내도메인:8080
https_proxy=http://proxy.사내도메인:8080
no_proxy=localhost,127.0.0.1,127.0.0.0/8,::1,.local,.사내도메인
```

### 설정 위치 비교

| 항목 | `/etc/environment` | `/etc/profile.d/proxy.sh` |
|---|---|---|
| 읽는 주체 | PAM (로그인할 때 시스템이 읽음) | 셸 (bash, sh) |
| 문법 | `KEY=value`만 가능. `export`, 변수 참조(`$VAR`), 조건문 불가 | 셸 스크립트라 무엇이든 가능 |
| SSH 로그인, 콘솔 로그인 | 적용 | 적용 |
| `ssh host 'command'`처럼 원격으로 명령만 실행 | 적용 | **적용 안 될 수 있음** |
| zsh 같은 다른 셸 | 적용 | 셸에 따라 다름 |
| cron, systemd 서비스 | 적용 안 됨 | 적용 안 됨 |
| 반영 시점 | 다시 로그인 | 다시 로그인 또는 `source` |

- 권장 구성은 시스템 공통 값을 `/etc/environment`에 두고, Claude Code는 `settings.json`에도 함께 지정
- 사용자 별로 제한적으로 사용한다면, `~/.bashrc`에 설정
- 서버의 공통 설정 파일을 바꾸면 다른 사용자와 서비스에도 영향이 있으므로, 운영 서버라면 서버 관리 담당자와 사내 변경 절차를 반드시 거칠것

## Application

### git

```bash
# set
git config --global http.proxy http://[id[:pwd]@]ip|hostname[:port]
git config --global https.proxy http://[id[:pwd]@]ip|hostname[:port]

# get
git config --global --get http.proxy
git config --global --get https.proxy

# Bypass SSL Authentication
git config http.sslVerify "false"
```

### Anthropic ClaudeCode

- win: %USERPROFILE%\.claude\settings.json
- lin: ~/.claude/settings.json

```json
{
  "env": {
    "HTTPS_PROXY": "http://id:pass@my.proxy.com:3128",
    "HTTP_PROXY": "http://id:pass@my.proxy.com:3128",
    "NO_PROXY": "localhost,127.0.0.1,127.0.0.0/8,::1,.local,.noproxy.com,172.21.0.0/16"
  }
}
```

### Ubuntu - APT

```bash
$ vi /etc/apt/apt.conf.d/80http-proxy
Acquire::http::Proxy "http://id:pass@my.proxy.com:3128";
Acquire::http::Proxy::local.company.com DIRECT;
```
