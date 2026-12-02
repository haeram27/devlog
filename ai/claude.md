# claude code 설치 방법

Claude Code CLI(터미널용 명령줄 도구)를 설치

[claude 설치 가이드](https://code.claude.com/docs/ko/quickstart)

```ps1
irm https://claude.ai/install.ps1 | iex
```

- irm : Invoke-RestMethod, 웹 서버나 REST API에 HTTP 요청을 보내고 응답 데이터를 받아오는 명령어
- iex : Invoke-Expression, 일반 문자열(텍스트)로 된 PowerShell 명령어를 실제 코드로 인식하여 실행하는 명령어

## winget을 이용한 설치

이 명령은 **Claude Code CLI**(터미널용 명령줄 도구)를 설치합니다. 데스크톱 앱(`Anthropic.Claude`)은 설치되지 않습니다.

| 항목 | 내용 |
|---|---|
| 설치되는 것 | Claude Code CLI 네이티브 바이너리(`claude.exe`) |
| 실행 파일 위치 | `%USERPROFILE%\.local\bin\claude.exe` |
| 버전 파일 위치 | `%USERPROFILE%\.local\share\claude\` |
| 관리자 권한 | 필요 없음 (현재 사용자 계정에만 설치됨) |
| 업데이트 | 백그라운드에서 자동 업데이트 |
| winget 목록 | 나오지 않음. winget이 아닌 설치 스크립트로 설치했기 때문입니다 |

**명령이 하는 일:**

- `irm`(Invoke-RestMethod)이 `install.ps1` 스크립트를 내려받습니다.
- `iex`(Invoke-Expression)가 그 스크립트를 바로 실행합니다.
- 스크립트가 Claude Code 바이너리를 내려받아 위 경로에 설치합니다.

**보안상 참고할 점:** `irm ... | iex`는 내려받은 스크립트를 내용 확인 없이 곧바로 실행합니다. 사내 PC에서는 먼저 파일로 받아 내용을 확인한 뒤 실행하는 방법을 권장합니다.

```powershell
irm https://claude.ai/install.ps1 -OutFile install.ps1
notepad install.ps1      # 내용 확인
.\install.ps1
```

**데스크톱 앱과 비교:**

| 구분 | 설치 방법 |
|---|---|
| Claude Code CLI | `install.ps1` 또는 `winget install Anthropic.ClaudeCode` |
| Claude 데스크톱 앱 | 공식 사이트 설치 파일 또는 `winget install Anthropic.Claude` |

위 경로와 동작은 공식 문서를 기준으로 했습니다. 버전에 따라 바뀔 수 있으니 설치 후 `claude doctor`로 확인하세요.

Sources: [Claude Code – Advanced setup](https://code.claude.com/docs/en/setup)

## node를 이용한 설치

```ps1
# npm을 이용한 claude 설치
npm install -g @anthropic-ai/claude-code --loglevel verbose

# claude 싫행파일 용량 확인 - length가 0 또는 500이면 비정상 파일
dir "C:\Users\me\.env\nodejs\24.20.0\node_modules\@anthropic-ai\claude-code\bin\claude.exe"

# 비정상 파일인 경우 - 재설치 (arch 맞는 바이너리)
cd "C:\Users\me\.env\nodejs\24.20.0\node_modules\@anthropic-ai\claude-code"
npm install @anthropic-ai/claude-code-win32-x64
node install.cjs

# claude 버전 확인
claude --version
```