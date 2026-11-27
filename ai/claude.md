# claude

[claude 설치 가이드](https://code.claude.com/docs/ko/quickstart)

```ps1
irm https://claude.ai/install.ps1 | iex
```

- irm : Invoke-RestMethod, 웹 서버나 REST API에 HTTP 요청을 보내고 응답 데이터를 받아오는 명령어
- iex : Invoke-Expression, 일반 문자열(텍스트)로 된 PowerShell 명령어를 실제 코드로 인식하여 실행하는 명령어

## node를 이용한 설치

```ps1
# npm을 이용한 claude 설치
npm install -g @anthropic-ai/claude-code

# claude 싫행파일 용량 확인 - length가 0 또는 500이면 비정상 파일
dir "C:\Users\me\.env\nodejs\24.20.0\node_modules\@anthropic-ai\claude-code\bin\claude.exe"

# 비정상 파일인 경우 - 재설치 (arch 맞는 바이너리)
cd "C:\Users\me\.env\nodejs\24.20.0\node_modules\@anthropic-ai\claude-code"
npm install @anthropic-ai/claude-code-win32-x64
node install.cjs

# claude 버전 확인
claude --version
```