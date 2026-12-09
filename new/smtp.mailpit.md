# Mailpit으로 SMTP 서버 실행하기

Mailpit은 개발/테스트 환경에서 SMTP 수신을 확인할 때 유용한 경량 메일 서버다.  
아래 예시는 Docker 컨테이너 기준으로 정리했다.

## Mailpit 이란

- Mailpit은 이메일 송수신을 위한 SMTP, POP3와 웹 UI 및 API 통신을 위한 HTTP/HTTPS, WebSocket 프로토콜을 지원합니다.
- 자세한 네트워크 및 서버 설정 옵션은 [Mailpit 공식 설정 문서](https://mailpit.axllent.org/docs/configuration/)에서 확인할 수 있습니다.

Mail 관련 프로토콜 요약

| 프로토콜 | 주요 역할 | 비유 | 현재 위상 |
|---|---|---|---|
| SMTP(Simple Mail Transfer Protocol) | 메일 발송 및 서버 간 전달 | 우편을 보내는 우체통 | 메일 발송의 절대 표준 (대체 불가) |
| POP3 | 메일 수신 (기기로 다운로드 후 서버에서 삭제) | 우편함에서 편지를 집으로 가져옴 | 백업, 단일 기기 사용, 레거시 시스템 연동용 |
| IMAP | 메일 수신 (서버와 기기 간 실시간 동기화) | 우체국 사서함에 보관하며 언제든 열람 | 스마트폰·PC 다중 기기 환경의 현행 주류 |

Mailpit의 지원 프로토콜 요약

| 프로토콜 | 기본 포트 | 보안 연결 지원 | 주요 용도 |
|---|---|---|---|
| SMTP | 1025 | STARTTLS, SSL/TLS | 애플리케이션에서 보낸 테스트 메일 수집 및 외부 릴레이 |
| POP3 | 1110 | SSL/TLS | 이메일 클라이언트나 프로그램에서 수신된 메일 다운로드 |
| HTTP / HTTPS | 8025 | TLS 인증서 적용 가능 | 웹 메일함(Web UI), REST API 조회/발송, 웹훅(Webhook) 트리거 |
| WebSocket | 8025 (웹 공유) | WSS (HTTPS 적용 시) | 새 메일 도착 시 웹 UI 화면 실시간 자동 갱신 |

부가 연동 기능

- Sendmail 대체 실행. 서버 내장 CLI 명령어를 통해 리눅스/PHP 등의 sendmail 바이너리를 대체하여 로컬 프로세스 메일을 직접 가로챌 수 있습니다.
- 스팸 필터 연동. 외부 스팸 검사기인 SpamAssassin 및 Rspamd와 통신하여 수신된 메일의 스팸 점수를 분석할 수 있습니다.
- 미지원 프로토콜. 앞서 말씀드린 IMAP은 지원하지 않습니다.

## Docker로 Mailpit 실행하기

### 1) 기본 실행 (TLS 없음, 인증 없음)

```bash
docker run --rm -d --name mailpit \
  -p 1025:1025 \
  -p 8025:8025 \
  axllent/mailpit:latest
```

| 포트 | 용도 |
|---|---|
| `1025` | SMTP 서버 포트 (애플리케이션이 메일 전송 시 접속) |
| `8025` | Mailpit 웹 UI 대시보드 |

#### 웹 UI 접속이 방화벽으로 막힌 경우 (SSH 포트포워딩)

```bash
ssh -L 8025:localhost:8025 user@sshserver
```

로컬 브라우저에서 `http://localhost:8025`로 접속한다.

### 2) SMTP TLS(SSL) 활성화

#### 2-1) 테스트용 self-signed 인증서 자동 생성 (`sans:`)

`sans:` 설정은 별도 인증서/키 파일 없이 Mailpit이 컨테이너 내부에서 self-signed 인증서를 자동 생성한다.

```bash
docker run --rm -d \
  --name mailpit \
  -p 1025:1025 \
  -p 8025:8025 \
  -e MP_SMTP_TLS_CERT='sans:localhost,127.0.0.1,172.16.100.100' \
  -e MP_SMTP_TLS_KEY='sans:localhost,127.0.0.1,172.16.100.100' \
  -e MP_SMTP_REQUIRE_TLS=true \
  axllent/mailpit:latest
```

- `MP_SMTP_REQUIRE_TLS=true` : TLS 없는 SMTP는 거부
- `sans:localhost,127.0.0.1,172.16.100.100` : self-signed 인증서의 SAN(Subject Alternative Name) 목록
  - sans는 서버 인증서에 포함되는 인증서 주체(Subject = server)의 address 목록이며, 인증서 생성시 필수 항목
  - `172.16.100.100`는 mailpit이 구동되는 host의 public ip, 결국 localhost, 127.0.0.1와 같은 현재 PC를 가리킴
  - 클라이언트가 `localhost`, `127.0.0.1`, `172.16.100.100`으로 접속할 때 인증서 이름 검증을 통과할 수 있도록 사용
  - 누구나 TCP 접속은 가능하지만, 클라이언트가 TLS 검증을 엄격히 하면 SAN에 없는 이름/IP로는 인증서 불일치로 실패할 수 있음

#### 2-2) 실제 인증서/개인키 파일 사용

서버 인증서(`cert.pem`)와 개인키(`key.pem`)를 마운트해 TLS를 활성화할 수 있다.

```bash
-v /path/cert.pem:/certs/cert.pem:ro \
-v /path/key.pem:/certs/key.pem:ro \
-e MP_SMTP_TLS_CERT=/certs/cert.pem \
-e MP_SMTP_TLS_KEY=/certs/key.pem
```

### 3) SMTP 인증(user/password) 설정

아래 예시는 TLS 없이 SMTP 인증만 적용한다.

```bash
docker run --rm -d \
  --name mailpit \
  -p 1025:1025 \
  -p 8025:8025 \
  -e MP_SMTP_AUTH_ALLOW_INSECURE=true \
  -e MP_SMTP_AUTH_ACCEPT_ANY=false \
  -e MP_SMTP_AUTH_USER=myuser \
  -e MP_SMTP_AUTH_PASS=mypassword \
  axllent/mailpit:latest
```

- `MP_SMTP_AUTH_ALLOW_INSECURE=true` : 평문(비TLS) 인증도 허용
- `MP_SMTP_AUTH_USER/PASS`  + `MP_SMTP_AUTH_ACCEPT_ANY=false` : 지정 계정만 허용

### 4) SMTP 인증 + TLS 설정

아래 예시는 TLS와 SMTP 인증을 함께 적용한다.

```bash
docker run --rm -d \
  --name mailpit \
  -p 1025:1025 \
  -p 8025:8025 \
  -e MP_SMTP_TLS_CERT='sans:localhost,127.0.0.1,172.16.100.100' \
  -e MP_SMTP_TLS_KEY='sans:localhost,127.0.0.1,172.16.100.100' \
  -e MP_SMTP_REQUIRE_TLS=true \
  -e MP_SMTP_AUTH_ALLOW_INSECURE=false \
  -e MP_SMTP_AUTH_ACCEPT_ANY=false \
  -e MP_SMTP_AUTH_USER=myuser \
  -e MP_SMTP_AUTH_PASS=mypassword \
  axllent/mailpit:latest
```

- `MP_SMTP_AUTH_ALLOW_INSECURE=false` : 평문(비TLS) 인증 불가, `REQUIRE_TLS=true` 시 권장

## SMTP 서버 사용처

- SMTP 클라이언트에 `<mailpit-ip>:1025`로 SMTP 서버 등록
- `http/s <mailpit-ip>:8025` 로 브라우저 접속시 mailpit web UI 접속
- MP_SMTP_REQUIRE_TLS 옵션 사용한 경우, SMTP Client 사용 설정에서 SSL Enable 설정 필요

## 참고

- 테스트 자동화 환경에서는 `--rm` 옵션으로 컨테이너 종료 시 자동 삭제되게 유지하면 편리하다.
- 사내망 환경에서는 방화벽/프록시 정책에 따라 8025 접근 및 SMTP 포트 접근 가능 여부를 먼저 확인한다.

## Appendix. SANs(Subject Alternative Names)

- 서버 인증서에 포함된 SANs(Subject Alternative Names) 항목으로써, 인증서 주체(Subject = server)의 address 목록을 값으로 가짐
- SANs에 포함된 address의 형식은 도메인 이름(DNS)과 IP 주소(IPv4, IPv6) 모두 가능하며, 와일드 카드(*) 표현도 가능
- 클라이언트는 TLS 핸드셰이크 과정에서 자신이 접속하려던 도메인/IP 주소와 서버가 보낸 인증서의 SANs 목록을 대조하여 연결의 허용 여부를 결정 (이 과정의 연결 허용 여부를 결정하는 주체는 서버가 아니라 클라이언트)
- >***Self-signed 인증서 발생을 지원해주는 서버 프로그램의 경우 SANs 설정을 하지 않는 경우 인증서 생성 오류가 발생***, 최신 보안 표준(RFC 2818, CA/Browser Forum)과 현대 TLS 클라이언트(브라우저, Go, Java, Python 등)들이 SANs 없는 인증서를 유효하지 않은 것으로 간주하여 거부하기 때문이며 이에따라 서버 인증서 생성시 SANs는 필수(Required)로 강제됨

정확한 동작 원리는 다음과 같습니다.

### 1. 서버의 역할 (SANs 선택 및 전송)

서버는 클라이언트가 보낸 TLS ClientHello 패킷의 SNI(Server Name Indication) 값을 확인합니다.

- SNI(Server Name Indication): 클라이언트가 접속하려는 호스트명(예: https://example.com)을 암호화 전 평문으로 서버에 먼저 알려주는 확장 필드입니다.
- 인증서 선택: 서버는 한 IP에 여러 인증서가 있을 경우, 이 SNI 값과 일치하는 SANs를 가진 인증서를 골라 클라이언트에게 전송합니다. (단일 인증서만 있다면 그냥 그 인증서를 보냅니다.)

### 2. 클라이언트의 역할 (검증 및 연결 허용/차단)

서버가 보낸 인증서(SANs 포함)를 받은 클라이언트(브라우저, curl, 앱 등)가 실제 연결 허용 여부를 결정합니다.

- 대조 대상: 클라이언트가 연결을 시도할 때 사용한 목적지 호스트명(URL의 도메인) 또는 IP 주소입니다.
- 검증 과정: 클라이언트는 자신이 접속하려던 주소(예: https://example.com)가 서버 인증서의 SANs 목록(DNS Name 또는 IP Address)에 포함되어 있는지 확인합니다.
  - 일치할 경우: 신뢰할 수 있는 서버로 판단하고 TLS 연결을 진행합니다.
  - 불일치할 경우: 중간자 공격(MITM)이나 잘못된 서버 접속으로 간주하고 ERR_CERT_COMMON_NAME_INVALID 같은 보안 경고를 띄우며 연결을 차단합니다.