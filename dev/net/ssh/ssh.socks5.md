# ssh

## socks5 proxy

### windows

```cmd
@echo off
@rem C:\Users\<user-name>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup
@rem netstat -ano | findstr ":<PORT>" | findstr LISTENING
@rem tasklist /fi "PID eq <PID>"
@rem Get-CimInstance Win32_Process -Filter "ProcessId=<PID>" | Select Name,CommandLine
@rem tasklist /fi "IMAGENAME eq ssh.exe"
@rem taskkill /f /t /im ssh.exe


@rem socks5 - socks5h://PROXY_IP:PORT
@rem proxytest = curl -kvx socks5h://PROXY_IP:PORT https://github.com
@rem start "" /B ssh -N -D localhost:<local-port> remote.sshd -o ExitOnForwardFailure=yes -o ServerAliveInterval=60 -o ServerAliveCountMax=10
start "" /B ssh -N -D localhost:9999 remote.sshd -o ExitOnForwardFailure=yes -o ServerAliveInterval=60 -o ServerAliveCountMax=10


@rem http.fwd.proxy - http://PROXY_IP:PORT
@rem proxytest = curl -kvx PROXY_IP:PORT https://github.com
@rem start "" /B ssh -N -L <local-port>>:<squid-host-ip>:<squid-port> remote.sshd -o ExitOnForwardFailure=yes -o ServerAliveInterval=60 -o ServerAliveCountMax=10
start "" /B ssh -N -L 9913:10.101.10.0:34254 remote.sshd -o ExitOnForwardFailure=yes -o ServerAliveInterval=60 -o ServerAliveCountMax=10
```

### linux

```bash
# how to check ports using ssh
## ss -ltnp | grep -E 'ssh|sshd'

## socks5 proxy
## curl -kvx 127.0.0.1:9913 https://github.com
# if ! ss -ltn "( sport = :<local-port> )" | tail -n +2 | grep -q .; then
#   ssh -fN -D localhost:<local-port> remote.sshd \
#     -o ExitOnForwardFailure=yes \
#     -o ServerAliveInterval=60 \
#     -o ServerAliveCountMax=10
# fi


## http.fwd.proxy
## curl -kvx 127.0.0.1:9913 https://github.com
# if ! ss -ltn "( sport = :<local-port> )" | tail -n +2 | grep -q .; then
#   ssh -fN -L <local-port>:<squid-host-ip>:<squid-port> remote.sshd \
#     -o ExitOnForwardFailure=yes \
#     -o ServerAliveInterval=60 \
#     -o ServerAliveCountMax=10
# fi
if ! ss -ltn "( sport = :9913 )" | tail -n +2 | grep -q .; then
  ssh -fN -L 9913:10.101.10.0:34254 remote.sshd \
    -o ExitOnForwardFailure=yes \
    -o ServerAliveInterval=60 \
    -o ServerAliveCountMax=10
fi
```