# SAN(Subject Alternative Name) 설명과 사용 예시

## 1) SAN이란 무엇인가

SAN(Subject Alternative Name)은 TLS/X.509 인증서의 표준 확장 필드다.  
인증서가 어떤 도메인/호스트명/IP에 대해 유효한지를 정의한다.

**TLS 클라이언트는 서버 인증서를 검증할 때, 접속한 대상 서버의 hostname 또는 IP가 서버 인증서의 SAN 필드에 명시된 이름에 포함되어 있는지 확인**한다.

- 포함되어 있으면: 이름 검증 통과 가능
- 포함되어 있지 않으면: 이름 불일치 경고/실패 가능

즉, SAN는 HTTPS, SMTP, Kafka 등 TLS를 쓰는 서비스 전반에서 공통으로 사용된다.

SANs(Subject Alternative Names)라는 표현은 SAN 항목에 Subject(인증서 주체)의 주소 여러개를 포함할수 있기때문에 복수형으로 나타낸것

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

## 2) SAN과 ACL(접속 허용)의 차이

SAN은 **인증서의 이름 검증 범위**를 정의하는 값이다.  
방화벽/보안그룹처럼 접속 자체를 허용/차단하는 ACL 기능이 아니다.

- SAN: "이 인증서가 어떤 이름/IP에 유효한가?"
- ACL/방화벽: "누가 어떤 포트로 접속 가능한가?"

## 3) 서버 어플리케이션 SANS 설정 예제

### Mailpit에서 SAN 사용 예시

```bash
MP_SMTP_TLS_CERT='sans:localhost,127.0.0.1,172.16.100.100'
MP_SMTP_TLS_KEY='sans:localhost,127.0.0.1,172.16.100.100'
MP_SMTP_REQUIRE_TLS=true
```

- `sans:`는 Mailpit 에서 self-singed 인증서 생성 및 SANS 값 설정을 쉽게 지원하기 위한 특수 문법이다. `sans:` 구문 자체가 어떤 표준은 아니고, **SAN이라는 표준 필드를 설정하기 위한 Mailpit에서의 편의 문법**이다.
- 위 예시는 self-signed 인증서 생성 시 SAN에 `localhost`, `127.0.0.1`, `172.16.100.100`을 포함한다.
- `MP_SMTP_REQUIRE_TLS=true`는 TLS 없는 SMTP를 거부한다.

### Nginx에서 SAN 사용 예시

Nginx는 `sans:` 문법을 직접 쓰지 않는다.  
대신 SAN이 포함된 인증서를 `ssl_certificate`로 로드해 사용한다.

```nginx
server {
    listen 443 ssl;
    server_name app.example.com;

    ssl_certificate     /etc/nginx/ssl/app.example.com.fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/app.example.com.key;
}
```

핵심은 인증서 파일 내부 SAN에 `app.example.com`(또는 필요한 DNS/IP)이 포함되어 있어야 한다는 점이다.

### Kafka에서 SAN 사용 예시

Kafka도 TLS hostname verification을 사용하므로 브로커 인증서 SAN이 중요하다.

- 브로커 접속 주소가 `broker1.example.com`이면 SAN에 `DNS:broker1.example.com` 필요
- IP로 접속하면 SAN에 해당 `IP:<address>` 필요

OpenSSL CSR 예시:

```ini
[ req ]
distinguished_name = dn
req_extensions = req_ext

[ dn ]
CN = broker1.example.com

[ req_ext ]
subjectAltName = @alt_names

[ alt_names ]
DNS.1 = broker1.example.com
IP.1 = 10.0.0.21
```
