# Proxy

- [Proxy](#proxy)
  - [개요](#개요)
  - [Proxy란](#proxy란)
  - [Proxy 의미](#proxy-의미)
  - [Proxy 종류](#proxy-종류)
  - [SOCKS5 Proxy와 HTTP Proxy 비교](#socks5-proxy와-http-proxy-비교)
  - [주요 Proxy용 프로그램](#주요-proxy용-프로그램)
  - [주의사항](#주의사항)
  - [검증 방법](#검증-방법)
  - [참고 자료](#참고-자료)
  - [ssh로 socks5 proxy 생성하기](#ssh로-socks5-proxy-생성하기)
    - [windows](#windows)
    - [linux](#linux)
    - [autossh 예제 (linux/macOS)](#autossh-예제-linuxmacos)
    - [운영 시 추가 고려 사항](#운영-시-추가-고려-사항)

## 개요

- 무엇인지: Proxy는 클라이언트와 목적지 서버 사이에서 요청/응답을 중계하는 중간 계층이다.
- 언제 쓰는지: 접근 제어, 로깅, 캐시, 우회 라우팅, 트래픽 분석, 내부망 보호가 필요할 때 사용한다.
- 한계/주의: 잘못 구성하면 성능 저하, 인증 누락, 원본 IP 손실, 보안 취약점(오픈 프록시) 문제가 생길 수 있다.

## Proxy란

- Proxy는 네트워크 통신의 **직접 연결을 대리**하는 구성 요소다.
- 클라이언트는 목적지 서버에 직접 붙지 않고 Proxy에 연결하고, Proxy가 목적지로 재연결해 데이터를 전달한다.
- 중계 과정에서 인증, 헤더 조작, 접근 정책, 로깅, 캐시, 트래픽 필터링을 적용할 수 있다.

```mermaid
flowchart LR
    C[Client Application] --> P[Proxy]
    P --> S[Target Server]
    S --> P
    P --> C
```

## Proxy 의미

- Proxy의 핵심 의미는 **통신 경로를 제어 가능한 지점으로 전환**하는 것이다.
- Proxy 사용처 = **application에서 사용함**
  - 브라우저, 패키지 매니저, 런타임(Java/Python/Node), CLI(curl/git), IDE가 대표적인 설정 지점이다.
  - 예: `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY`, `NO_PROXY` 환경 변수 또는 애플리케이션별 프록시 설정.

## Proxy 종류

- Forward Proxy: 내부 사용자 대신 외부로 요청을 보낸다. (기업망 아웃바운드 제어)
- Reverse Proxy: 외부 요청을 내부 서비스로 분배한다. (로드밸런싱/TLS 종료/WAF)
- Transparent Proxy: 클라이언트 설정 없이 네트워크 구간에서 강제 중계한다.
- HTTP Proxy(L7): HTTP 계층 기준으로 요청/응답을 중계한다.
- SOCKS Proxy(SOCKS4/5, L4): TCP(및 SOCKS5의 경우 UDP) 연결 자체를 중계하며, 전송 내용(payload) 자체를 해석/처리하지 않는 것이 기본 동작이다.

## SOCKS5 Proxy와 HTTP Proxy 비교

| 항목 | SOCKS5 Proxy | HTTP Proxy |
|---|---|---|
| 동작 계층 | **L4** 연결(소켓) 중계 중심 | **L7** HTTP 요청/응답 중계 중심 |
| 프로토콜 지원 | TCP + UDP(구현/설정 의존) | HTTP/HTTPS 중심 |
| 애플리케이션 인지 | 상대적으로 낮음(범용 터널) | 높음(헤더/메서드/URL 처리 용이) |
| 전송 내용(payload) 관여 | 낮음(내용 자체는 신경쓰지 않고 전달) | 높음(헤더/URL/메서드 기반 제어 가능) |
| HTTPS 처리 | 터널링 기반(주로 CONNECT 유사) | CONNECT 또는 TLS 종료 기반 |
| 주 사용 시나리오 | 범용 트래픽 우회, 게임/메신저 등 비HTTP 포함 | 기업 웹 트래픽 통제, 캐시, 감사 |

## 주요 Proxy용 프로그램

| 분류 | 프로그램 | 특징 |
|---|---|---|
| HTTP Forward/Reverse | Squid | 전통적인 HTTP 프록시/캐시, ACL 정책 지원 |
| HTTP 경량 Forward | Tinyproxy | 설정이 단순하고 경량 |
| 디버깅/분석용 HTTP | mitmproxy | 인터셉트/리라이트/스크립팅에 강점 |
| L4/L7 프록시/리버스 프록시 | HAProxy | 고성능 로드밸런싱, 헬스체크 |
| 클라우드 네이티브 프록시 | Envoy | 서비스 메시/고급 라우팅/관측성 |
| SSH 동적 포트 포워딩(SOCKS5) | OpenSSH(`ssh -D`) | 개발 환경에서 로컬 SOCKS5 프록시를 빠르게 생성할 때 자주 사용 |
| SOCKS5 | Dante | 서버/클라이언트 모드 제공, 접근 제어 지원 |
| 멀티 프로토콜 | 3proxy | HTTP/SOCKS 등 다중 프록시 지원 |

## 주의사항

- 오픈 프록시로 노출되지 않도록 IP/인증/ACL을 반드시 제한한다.
- 감사 추적이 필요하면 `X-Forwarded-For`, `Forwarded` 헤더 정책을 표준화한다.
- TLS 종료 지점(Proxy vs Origin)을 명확히 정하고 인증서/키 보관 정책을 분리한다.
- `NO_PROXY` 예외 목록(내부 도메인, 메타데이터 IP 등)을 누락하지 않는다.

## 검증 방법

- 연결 확인: `curl -I https://example.com` 실행 시 Proxy 로그에 요청이 기록되는지 확인
- 우회 확인: `curl --noproxy "*" -I https://example.com` 결과와 비교해 경로 차이를 확인
- IP 확인: Proxy 사용 전/후의 공인 IP 조회 결과가 의도대로 바뀌는지 확인
- 정책 확인: 차단 대상 도메인/포트 접근 시 명시적 거부 로그가 남는지 확인

## 참고 자료

- RFC 1928: SOCKS Protocol Version 5
- MDN: Proxy servers and tunneling
- Squid 공식 문서: https://www.squid-cache.org/Doc/
- Envoy 공식 문서: https://www.envoyproxy.io/docs

## ssh로 socks5 proxy 생성하기

- OpenSSH의 `-D` 옵션은 로컬에 SOCKS5 프록시를 생성한다.
- SSH 기반 SOCKS5는 L4 터널링이므로 HTTPS payload를 해석하지 않고 전달한다.

### windows

```batch
@echo off
set "LOCAL_PORT=1001"
set "REMOTE_HOST=remote.sshd"

@rem 이미 포트가 사용 중이면 생성하지 않음
netstat -ano | findstr ":%LOCAL_PORT% " >nul
if %errorlevel%==0 goto :eof

@rem start /B를 쓸 때는 ssh -f를 중복 사용하지 않음
start "" /B ssh -N ^
  -o ExitOnForwardFailure=yes ^
  -o ServerAliveInterval=60 ^
  -o ServerAliveCountMax=10 ^
  -D 127.0.0.1:%LOCAL_PORT% ^
  %REMOTE_HOST%

@rem proxy test (원격 DNS 포함)
@rem curl -kvx socks5h://127.0.0.1:%LOCAL_PORT% https://github.com
```

### linux

```bash
LOCAL_PORT=1001
REMOTE_HOST=remote.sshd

# 이미 리슨 중이면 생성하지 않음
if ! ss -ltn "( sport = :${LOCAL_PORT} )" | tail -n +2 | grep -q .; then
  ssh -fN \
    -o ExitOnForwardFailure=yes \
    -o ServerAliveInterval=60 \
    -o ServerAliveCountMax=10 \
    -D 127.0.0.1:${LOCAL_PORT} \
    "${REMOTE_HOST}"
fi

# proxy test (원격 DNS 포함)
curl -kvx socks5h://127.0.0.1:${LOCAL_PORT} https://github.com
```

### autossh 예제 (linux/macOS)

autossh는 `-M` 모니터링이나 `SSH keepalive` 옵션을 사용해 ssh가 상태 이상인 경우 ssh 프로세스를 종료(exit)되도록 만들고, 그 종료 상태를 감지해 ssh 프로세스를 재시작한다.

```bash
LOCAL_PORT=1001
REMOTE_HOST=user@remote.sshd

autossh -M 0 -f -N \
  -o ExitOnForwardFailure=yes \
  -o ServerAliveInterval=60 \
  -o ServerAliveCountMax=10 \
  -D 127.0.0.1:${LOCAL_PORT} \
  "${REMOTE_HOST}"

# proxy test (원격 DNS 포함)
curl -kvx socks5h://127.0.0.1:${LOCAL_PORT} https://github.com
```

- `-M 0`: 별도 모니터 포트 없이 SSH keepalive 기반으로 재연결 감시
- `-f -N`: 백그라운드 실행, 원격 명령 미실행
- 연결이 끊기면 autossh가 SSH 프로세스를 재시작해 터널을 복구한다.

### 운영 시 추가 고려 사항

- 종료 시에는 프로세스명(`ssh.exe`) 전체 종료보다 PID 기반 종료를 사용한다.
- 장시간 유지가 필요하면 `autossh`를 고려한다.
- `127.0.0.1` 바인딩을 유지해 외부 노출을 막는다.
- `StrictHostKeyChecking`/known_hosts 정책을 명확히 해 MITM 리스크를 줄인다.