# Beyond Compare (bcompare)

## BC4 address line에 사용하는 주소 형식

- lin-local
  - `/home/user/path/to/dir`
- win-local
  - `C:\path\to\dir`
- win-net
  - `\\<host-name>\path\to\dir`
- profile-ftp
  - syntax: `profile:<profile-name>[?<remote-path>]`
  - ex: `profile:my.work.host?workspace/myproject`
- sftp
  - syntax: `sftp://<user>@<host-ip>[/<remote-path>]`
  - ex: `sftp://root@1.2.3.4/workspace/myproject`
