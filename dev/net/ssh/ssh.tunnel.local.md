# ssh - Local Port Forwarding

- ssh를 이용해 port-fowarding 하는것을 ssh 터널링 이라고 함
- Local port forwarding(-L)는 내 PC에 터널 입구 소켓(bind port)를 여는 기능

## 사전지식

### loopback 주소

loopback 주소란 **OS 범위에서 내부에서만 접속 가능한(Internal Only) 자기 자신을 가리키는(Self-Reference) 주소**이고, 그 결과로 **OS 내부에서만 접속이 가능합니다.**  
루프백 주소(Loopback Address)는 OS 내부의 가상 인터페이스(lo)를 통해 자기 자신(호스트)에게 되돌아오는 통신용 IP 주소를 의미

- 속성: Internal Only, Self-Reference
- 주소 대역:
  - IPv4: `127.0.0.1`이 가장 대표적이며, 실제로는 `127.0.0.0 ~ 127.255.255.255(127.0.0.0/8)` 전체 대역이 루프백 용도로 예약됨
  - IPv6: `::1` 단 하나의 주소를 사용

#### 왜 외부에서 접속할 수 없나

- 루프백 주소로 보낸 패킷은 **네트워크 카드 밖으로 나가지 않습니다.** OS 안의 가상 인터페이스(`lo`)에서 바로 되돌아옵니다.
- 다른 PC가 `127.0.0.1`로 보내면 **그 PC 자신에게** 도착합니다. 내 PC에 올 방법이 없습니다.
- 라우터도 `127.x.x.x`를 목적지로 하는 패킷은 버리도록 돼 있습니다.

#### 주의할 점

| 상황 | 설명 |
|---|---|
| **같은 PC의 다른 사용자, 프로그램** | 접속할 수 있습니다. 다중 사용자 Linux 서버에서 `-L 127.0.0.1:8080:...` 터널을 열면 **같은 서버의 다른 계정도** 그 터널로 내부 시스템에 접속할 수 있습니다. 공용 서버에서는 주의하세요 |
| **Docker 컨테이너** | 컨테이너마다 루프백이 따로 있습니다. 컨테이너 안의 `localhost`는 호스트 PC가 아니라 **컨테이너 자신**입니다 |
| **VM** | VM도 자체 OS라 루프백이 별개입니다 |
| **WSL2** | 별도 가상 머신이지만, Windows가 `localhost` 포트를 자동으로 연결해 주는 기능이 있어 예외적으로 서로 접속되는 경우가 있습니다 |

**정리하면,** 루프백은 "**같은 OS 안에서만**" 접속할 수 있는 주소입니다. 같은 OS 안이라면 모든 사용자와 프로세스가 접속할 수 있다는 점을 기억해 두세요.

#### 127.0.0.0/8

- 127.0.0.0/8 전체가 루프백 대역임
- IPv4 표준(RFC 1122)은 `127.0.0.0`부터 `127.255.255.255`까지 약 1,600만 개 주소 전부를 루프백(자기 자신)으로 정함
- `127.0.0.1`은 그중 관례적으로 가장 많이 쓰는 주소일 뿐

linux에서 loopback 주소 확인

```bash
$ ip addr show lo
    inet 127.0.0.1/8 scope host lo
```

#### localhost

- localhost는 보통 IPv4 `127.0.0.1`과 IPv6 `::1` 두 주소에 대응
- linux에서 localhost 설정 확인

```plain
# /etc/hosts
127.0.0.1   localhost localhost.localdomain
::1         localhost localhost.localdomai
```

- Windows의 hosts 파일에는 주석으로만 적혀 있고, OS가 localhost를 자체적으로 127.0.0.1과 ::1로 해석
- 표준(RFC 6761): localhost와 *.localhost(예: app.localhost)는 루프백으로 해석해야 한다고 권고하며, Chrome 같은 브라우저는 app.localhost도 자체적으로 루프백으로 처리함

### ssh `-L`의 앞쪽 주소는 "내 PC에서 열 대기 주소"

```text
-L 127.0.3.1:443:10.123.3.1:443
   └─────┬────┘  └──────┬─────┘
   로컬에서 대기할      SSH 서버(nat.proxy)가
   주소와 포트          접속할 대상
```

위 설정은 다음의 포트 포워딩을 생성함

```text
127.0.3.1:443 → 10.123.3.1:443
```

#### ssh `-L` 옵션의 앞쪽 주소(대기 주소) 설정

- `-L` 옵션의 앞쪽 주소(대기 주소)에는 **내 PC가 실제로 가진 IP 주소**만 지정가능
- 대기 주소 생략시 `localhost`로 바인딩 됨
- `localhost(127.0.0.1, ::1)` 이외 `127.0.0.2`와 같은 loopback 주소는 동일한 포트를 여러 개 로컬 PC에서 바인딩 시켜야 할때 사용함

#### ssh `-L` 옵션의 앞쪽 주소(대기 주소) 생략시

- 대기 주소를 생략하면 **`localhost`에 바인딩됩니다.** 실제로는 루프백 주소 **`127.0.0.1`과 `::1`(IPv6)** 두 곳에서 대기합니다. 이 동작은 `GatewayPorts` 설정에 따라 달라집니다.

| `GatewayPorts` (클라이언트 설정) | 대기 주소 | 접속 가능 범위 |
|---|---|---|
| **`no` (기본값)** | `127.0.0.1:443`, `[::1]:443` | **내 PC에서만** |
| `yes` | `0.0.0.0:443`, `[::]:443` (모든 인터페이스) | 같은 네트워크의 다른 PC도 접속 가능 |

즉 기본 설정에서는 다음과 같습니다.

```bash
ssh -L 443:10.123.3.1:443 nat.proxy
# 아래와 사실상 같음
ssh -L localhost:443:10.123.3.1:443 nat.proxy
```

- 시스템에서 IPv6가 꺼져 있으면 `127.0.0.1`에서만 대기합니다.
- `127.0.3.1`처럼 다른 루프백 주소에는 바인딩되지 않습니다. `/8` 대역이 모두 루프백이지만, ssh는 `localhost`가 해석되는 주소에만 소켓을 엽니다.

#### 대기 주소를 명시하는 방법

| 표기 | 대기 주소 |
|---|---|
| `-L 443:...` | localhost (`127.0.0.1`, `::1`) |
| `-L 127.0.0.1:443:...` | IPv4 루프백만 |
| `-L 127.0.3.1:443:...` | 해당 루프백 주소만 |
| `-L 0.0.0.0:443:...` 또는 `-L *:443:...` | 모든 IPv4 인터페이스. 외부 노출 |

`0.0.0.0`이나 `*`로 지정하면 같은 네트워크의 다른 사람도 내 PC를 거쳐 내부 서버(`10.123.3.1`)에 접속할 수 있습니다. 사내 보안 정책상 문제가 될 수 있으니 꼭 필요한 경우가 아니면 루프백 주소를 쓰세요.

#### 바인딩 된 대기 주소 확인 방법

```bash
# Linux
ss -ltnp | grep :443
```

```powershell
# Windows
netstat -ano | findstr :443
```

결과에 `127.0.0.1:443`과 `[::1]:443`이 보이면 루프백에만 바인딩된 것입니다.

**Linux에서 443 포트 주의:** 1024 미만 포트는 기본적으로 root만 바인딩할 수 있습니다. 일반 계정이면 `Privileged ports can only be forwarded by root` 오류가 나니, `8443`처럼 1024 이상 포트를 쓰는 방법도 고려하세요.

## 명령어로 실행

### 실행 - Windows(CMD)

```ps1
start \B "" ssh -N -o StrictHostKeyChecking=no -o ExitOnForwardFailure=yes -o ServerAliveInterval=60 -o ServerAliveCountMax=10 -L 127.0.3.1:443:10.123.3.1:443 nat.proxy
```

### 실행 - Windows(Powershell)

```ps1
$sshArgs = @(
  '-N'
  '-o', 'StrictHostKeyChecking=no'
  '-o', 'ExitOnForwardFailure=yes'
  '-o', 'ServerAliveInterval=60'
  '-o', 'ServerAliveCountMax=10'
  '-L', '127.0.3.1:443:10.123.3.1:443'
  'nat.proxy'
)

$tunnel = Start-Process ssh -ArgumentList $sshArgs -WindowStyle Hidden -PassThru

# 성공 확인
Test-NetConnection 127.0.3.1 -Port 443
```

### 실행 - Linux(bash)

```bash
# 설정
ssh -fN \
  -o StrictHostKeyChecking=no \
  -o ExitOnForwardFailure=yes \
  -o ServerAliveInterval=60 \
  -o ServerAliveCountMax=10 \
  -L 127.0.3.1:443:10.123.3.1:443 \
  nat.proxy

# 성공 확인
nc -zv -w 3 127.0.3.1:443
# -z    : 데이터를 보내지 않고 연결만 확인합니다
# -v    : 결과를 자세히 출력합니다
# -w 3  : 3초가 지나면 타임아웃 처리합니다

```

## config로 설정

하나의 bastion 서버에서 여러 개의 포워딩을 한번에 설정할때 편리

```text
# ~/.ssh/config

# proxy
Host nat.proxy
    HostName 172.0.0.1
    User root
    IdentityFile ~/.ssh/id_ed25519_proxy
    StrictHostKeyChecking no
    ExitOnForwardFailure yes
    ServerAliveInterval 60
    ServerAliveCountMax 10

# tunnel - local port forward through nat.proxy
Host nat-tunnel
    HostName nat.proxy
    StrictHostKeyChecking no
    ExitOnForwardFailure yes
    ServerAliveInterval 60
    ServerAliveCountMax 10
    LocalForward 127.0.3.1:443   10.123.3.1:443
    LocalForward 127.0.3.2:443   10.123.3.2:443
    LocalForward 127.0.3.3:443   10.123.3.3:443
    LocalForward 127.0.3.4:443   10.123.3.4:443
```

### 실행 - Windows(CMD)

```cmd
start \B "" ssh -N nat-tunnel
```

### 실행 - Windows(Powershell)

```ps1
$tunnel = Start-Process ssh -ArgumentList '-N','nat-tunnel' -WindowStyle Hidden -PassThru
```

### 실행 - Linux(bash)

```bash
ssh -fN nat-tunnel
```
