# sudoers

- 리눅스의 사용자를 특정 그룹에 포함시키면 사용자가 sudo 명령을 사용할 수 있다
  - redhat = wheel
  - ubuuntu = sudo

- 일반 사용자에 sudo 명령을 NOPASSWD로 실행하게 하려면 다음과 같이 설정한다.

```sh
# /etc/sudoers.d/90-additional-users
username ALL=(ALL) NOPASSWD:ALL
```


Ubuntu - /etc/sudoers

```sh
# User privilege specification
root    ALL=(ALL:ALL) ALL

# Members of the admin group may gain root privileges
%admin ALL=(ALL) ALL

# Allow members of group sudo to execute any command
%sudo   ALL=(ALL:ALL) ALL
```


Rocky - /etc/sudoers
```sh
## Allows people in group wheel to run all commands
%wheel  ALL=(ALL)       ALL

## Same thing without a password
# %wheel        ALL=(ALL)       NOPASSWD: ALL

## Allows members of the users group to mount and unmount the
## cdrom as root
# %users  ALL=/sbin/mount /mnt/cdrom, /sbin/umount /mnt/cdrom

## Allows members of the users group to shutdown this system
# %users  localhost=/sbin/shutdown -h now
```

## sudoers 규칙 형식

```text
%sudo    ALL  =  (ALL:ALL)  ALL
  ①       ②         ③       ④
```

| 위치 | 표기 | 의미 | 상세 설명 |
| --- | --- | --- | --- |
| ① 대상 사용자/그룹 | `%sudo` | sudo 그룹 전체 | 앞에 `%` 기호가 붙으면 개별 사용자가 아니라 그룹을 뜻한다. (`%`가 없으면 특정 사용자 계정 의미) |
| ② 허용 호스트 | `ALL` | 모든 호스트(서버) | 이 설정 파일이 적용되는 모든 컴퓨터/터미널에서 규칙이 유효함을 뜻한다. (여러 서버가 하나의 sudoers 파일을 공유할 때 특정 서버만 제한하는 용도) |
| ③ 실행 권한 (User:Group) | `(ALL:ALL)` | 모든 사용자 및 모든 그룹 권한 | 앞의 `ALL`은 전환 가능한 사용자(예: `sudo -u www-data`), 콜론(`:`) 뒤의 `ALL`은 전환 가능한 그룹(예: `sudo -g dev`)을 의미한다. 생략하면 기본값은 `root`이다. |
| ④ 허용 명령어 | `ALL` | 모든 명령어 | 실행할 수 있는 프로그램이나 명령어에 제한이 없음을 뜻한다. (특정 명령어만 허용하려면 `/usr/bin/apt`처럼 절대 경로를 적는다.) |

### `(ALL)` 과 `(ALL:ALL)` 의 차이

③ 실행 권한(Runas_Spec)은 `(Runas_User:Runas_Group)` 형식이며, 콜론(`:`) 뒤의 그룹 부분 지정 여부에 따라 `sudo -g` 사용 가능 여부가 달라진다.

| 표기 | 전환 가능 사용자 (`-u`) | 전환 가능 그룹 (`-g`) | 비고 |
| --- | --- | --- | --- |
| (생략) | `root` 만 | 불가 | 예: `%sudo ALL=ALL` |
| `(ALL)` | 모든 사용자 | 불가 | Rocky/RHEL `wheel` 기본값 |
| `(ALL:ALL)` | 모든 사용자 | 모든 그룹 | Ubuntu `sudo` 기본값 |
| `(:ALL)` | 자기 자신(호출한 사용자)만 | 모든 그룹 | 사용자는 그대로 두고 그룹만 전환 |
| `(www-data)` | `www-data` 만 | 불가 | 특정 사용자로만 실행 허용 |

```sh
# (ALL), (ALL:ALL) 모두 가능
sudo whoami                      # root 로 실행
sudo -u www-data whoami          # www-data 로 실행

# (ALL:ALL) 에서만 가능 - (ALL) 이면 권한 없음 오류
sudo -g dev id                   # 그룹을 dev 로 바꿔 실행
sudo -u www-data -g dev id       # 사용자 www-data, 그룹 dev 로 실행
```

- 일반적인 `sudo <명령>` (root로 실행) 사용에서는 두 표기의 차이가 없다.
- 차이는 `-g` 옵션으로 **그룹을 지정해 실행**하는 경우에만 나타난다.
- 현재 사용자에게 허용된 Runas 규칙은 `sudo -l` 로 확인할 수 있다.

### `ALL` 과 `NOPASSWD: ALL` 의 차이

④ 허용 명령어 앞에는 태그(Tag_Spec)를 붙일 수 있으며, `NOPASSWD:` 는 비밀번호 확인을 생략하는 태그이다.

| 표기 | 비밀번호 입력 | 예시 |
| --- | --- | --- |
| `ALL` | 필요 (sudo 실행 사용자 **본인** 비밀번호, root 비밀번호 아님) | `%sudo ALL=(ALL:ALL) ALL` |
| `NOPASSWD: ALL` | 불필요 | `%wheel ALL=(ALL) NOPASSWD: ALL` |
| `NOPASSWD: <명령 경로>` | 지정한 명령만 불필요 | `deploy ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx` |

- `ALL` 은 기본값인 `PASSWD:` 가 적용된 것과 같다.
  - 한 번 인증하면 일정 시간(`timestamp_timeout`, 기본 5분 / 배포판 설정에 따라 다름) 동안은 같은 터미널에서 다시 묻지 않는다.
  - `sudo -k` 로 인증 캐시를 즉시 만료시킬 수 있다.
- `NOPASSWD:ALL` 처럼 콜론 뒤 공백은 없어도 된다.
- 태그는 뒤따르는 명령 목록 전체에 적용되며, 중간에 `PASSWD:` 로 되돌릴 수 있다.

```sh
# /usr/bin/systemctl 은 비밀번호 없이, /usr/bin/apt 는 비밀번호 필요
deploy ALL=(root) NOPASSWD: /usr/bin/systemctl, PASSWD: /usr/bin/apt
```

- 같은 사용자에 여러 규칙이 매칭되면 **마지막에 매칭된 규칙**이 적용된다.
  - 예: 사용자가 `%sudo` 그룹에 속해 있을 때 개별 `NOPASSWD` 규칙은 `%sudo` 규칙보다 **뒤에** 있어야 한다.
  - `/etc/sudoers` 끝의 `@includedir /etc/sudoers.d` 로 읽히는 파일은 뒤에 위치하므로, 개별 규칙은 `/etc/sudoers.d/` 아래에 두는 것이 일반적이다.

```sh
# 편집은 반드시 visudo 로 (저장 시 문법 검사)
sudo visudo -f /etc/sudoers.d/deploy
```

- ⚠️ 보안 주의
  - `NOPASSWD: ALL` 은 해당 계정이 탈취되면 비밀번호 없이 즉시 root 권한까지 넘어가므로, 자동화 계정 등 꼭 필요한 경우에만 사용한다.
  - 가능하면 `NOPASSWD:` 는 필요한 명령의 **절대 경로**로만 한정한다.
  - `vi`, `less`, `find`, `bash` 처럼 쉘을 띄울 수 있는 명령을 허용하면 사실상 `ALL` 과 같아진다.
