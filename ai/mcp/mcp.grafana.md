# mcp-grafana 설치

## Official Page

[mcp-grafana](https://github.com/grafana/mcp-grafana) 공식사이트

### bin downlaod

- [grafana/mcp-grafana Releases](https://github.com/grafana/mcp-grafana/releases) 에서 Windows용 zip(mcp-grafana_Windows_x86_64.zip 형태)을 받아 압축을 해제. 아래 예시는 `~/.local/bin`에 풀었다고 가정.

```ps1
~/.local/bin/mcp-grafana.exe --version   # 실행 확인
```

## Claude Cli에 설치

### mcp 설치 명령어

```ps1
# mcp 등록
claude mcp add grafana -s user

# mcp 등록 내용 보기
claude mcp get grafana

# mcp 삭제
claude mcp remove grafana -s user

# 등록한 mcp 보기
cat ~/.claude.json
```

### windows powershell

시스템 환경 변수에 grafana auth용 변수 등록

```text
GRAFANA_URL=https://grafana.local.com
GRAFANA_SERVICE_ACCOUNT_TOKEN=passwd
```

claude cli에서 mcp 등록

```ps1
claude mcp add -s user grafana -- "$env:USERPROFILE\.local\bin\mcp-grafana.exe" --tls-skip-verify
```

`~/.claude.json`에 저장된 값

```json
{
  "grafana": {
    "type": "stdio",
    "command": "C:\\Users\\me\\.local\\bin\\mcp-grafana.exe",
    "args": [
      "--tls-skip-verify"
    ]
  }
}
```

접속 정보를 별도의 OS 환경변수로 등록하지 않고 직접 설정에 추가해 주는 방법도 있지만, 보안을 고려하면 지양함

```ps1
claude mcp add `
  -s user `
  grafana `
  -e "GRAFANA_URL=https://grafana.local.com" `
  -e "GRAFANA_SERVICE_ACCOUNT_TOKEN=passwd" `
  -- "$env:USERPROFILE\.local\bin\mcp-grafana.exe" `
  --tls-skip-verify
```

## mcp-grafana로 할 수 있는 일

> 실제로 사용 가능한 기능은 Grafana 버전, 설치된 플러그인(Incident, OnCall, Image Renderer 등), 서비스 계정 토큰의 권한에 따라 달라짐

### 대시보드 / 폴더

- 대시보드 검색, UID로 조회, 요약 정보(패널 목록, 변수 등) 확인
- 대시보드의 특정 속성만 추출(JSONPath), 패널별 쿼리와 데이터소스 추출
- 대시보드 생성/수정, 버전 이력 조회
- 폴더 검색 및 생성
- 패널 또는 대시보드 전체를 PNG 이미지로 렌더링 (Image Renderer 플러그인 필요)
- 스냅샷 목록 조회, 생성, 삭제
- 대시보드/패널/Explore 쿼리로 바로 가는 딥링크 URL 생성

| 도구 | 설명 |
| --- | --- |
| `search_dashboards`, `search_folders` | 대시보드/폴더 검색 |
| `get_dashboard_by_uid`, `get_dashboard_summary`, `get_dashboard_property` | 대시보드 조회 |
| `get_dashboard_panel_queries` | 패널 쿼리 추출 |
| `update_dashboard`, `list_dashboard_versions` | 대시보드 생성·수정, 버전 이력 |
| `create_folder` | 폴더 생성 |
| `get_panel_image` | 패널/대시보드 이미지 렌더링 |
| `list_snapshots`, `get_snapshot`, `create_snapshot`, `delete_snapshot` | 스냅샷 관리 |
| `generate_deeplink` | 딥링크 생성 |

### 데이터소스

- 데이터소스 목록 및 상세 조회, 상태(health) 점검
- 데이터소스 생성/수정

| 도구 | 설명 |
| --- | --- |
| `list_datasources`, `get_datasource` | 데이터소스 조회 |
| `check_datasources_health` | 데이터소스 상태 점검 |
| `create_datasource`, `update_datasource` | 데이터소스 생성·수정 |
| `render_grafana_app` | 임의 데이터소스 쿼리 결과를 차트로 렌더링 |

### 메트릭 (Prometheus)

- PromQL 쿼리 실행(instant/range), 히스토그램 분위수 쿼리
- 메트릭 이름, 메타데이터, 라벨 이름/값 탐색

| 도구 | 설명 |
| --- | --- |
| `query_prometheus`, `query_prometheus_histogram` | PromQL 쿼리 |
| `list_prometheus_metric_names`, `list_prometheus_metric_metadata` | 메트릭 탐색 |
| `list_prometheus_label_names`, `list_prometheus_label_values` | 라벨 탐색 |

### 로그 (Loki)

- LogQL 쿼리로 로그 조회, 로그 스트림 통계 확인
- 로그 패턴 자동 추출, 라벨 분석
- 라벨 강제(label enforcement)용 Alloy 설정 스니펫 생성

| 도구 | 설명 |
| --- | --- |
| `query_loki_logs`, `query_loki_stats` | 로그 조회·통계 |
| `query_loki_patterns` | 로그 패턴 추출 |
| `list_loki_label_names`, `list_loki_label_values`, `analyze_loki_labels` | 라벨 탐색·분석 |
| `suggest_loki_alloy_label_config` | Alloy 설정 제안 |

### 트레이스 (Tempo)

- TraceQL로 트레이스 검색, 트레이스 기반 메트릭 계산
- 에러 스팬의 예외(exception) 그룹핑
- 트레이스 단건 조회 및 두 트레이스 비교(diff)
- 트레이스 속성 이름/값 탐색, TraceQL 문서 조회

| 도구 | 설명 |
| --- | --- |
| `search_tempo_traces`, `get_tempo_trace` | 트레이스 검색·조회 |
| `query_tempo_metrics`, `query_tempo_exceptions` | 트레이스 메트릭, 예외 그룹 |
| `diff_tempo_traces` | 트레이스 비교 |
| `list_tempo_attribute_names`, `list_tempo_attribute_values` | 속성 탐색 |
| `get_tempo_traceql_docs` | TraceQL 문서 |

### 프로파일링 (Pyroscope)

- 프로파일 타입, 라벨 이름/값 탐색
- 프로파일 데이터 조회

| 도구 | 설명 |
| --- | --- |
| `list_pyroscope_profile_types` | 프로파일 타입 목록 |
| `list_pyroscope_label_names`, `list_pyroscope_label_values` | 라벨 탐색 |
| `query_pyroscope` | 프로파일 조회 |

### 알림 (Alerting)

- 알림 규칙 조회/생성/수정
- 알림 라우팅(notification policy), 컨택 포인트 조회 및 관리
- 사일런스(silence) 조회/생성

| 도구 | 설명 |
| --- | --- |
| `alerting_rules_read`, `alerting_rules_write` | 알림 규칙 |
| `alerting_manage_routing`, `alerting_routing_write` | 라우팅·컨택 포인트 |
| `alerting_silences_read`, `alerting_silences_write` | 사일런스 |

### 인시던트 / 온콜 (Grafana Incident, OnCall)

- 인시던트 목록·상세 조회, 생성, 수정, 활동(타임라인) 추가
- 온콜 스케줄, 시프트, 팀, 사용자 조회 및 현재 온콜 담당자 확인
- 알림 그룹(alert group) 조회 및 상태 변경(acknowledge/resolve 등)

| 도구 | 설명 |
| --- | --- |
| `list_incidents`, `get_incident`, `create_incident`, `update_incident` | 인시던트 관리 |
| `add_activity_to_incident`, `list_incident_custom_fields` | 인시던트 활동, 커스텀 필드 |
| `list_oncall_schedules`, `get_oncall_shift`, `get_current_oncall_users` | 온콜 스케줄 |
| `list_oncall_teams`, `list_oncall_users` | 온콜 팀·사용자 |
| `list_alert_groups`, `get_alert_group`, `update_alert_group` | 알림 그룹 |

### 어노테이션

- 대시보드 어노테이션 조회/생성/수정/삭제, 태그 조회

| 도구 | 설명 |
| --- | --- |
| `get_annotations`, `get_annotation_tags` | 어노테이션 조회 |
| `create_annotation`, `update_annotation`, `delete_annotation` | 어노테이션 관리 |

### 기타

- Asserts 기반 assertion(이상 징후) 데이터 조회
- 플러그인 설치 여부 확인, 상세 조회, 설치
- 임의의 Grafana HTTP API 호출 (jq 스타일 응답 필터링 지원)
- 프로비저닝 저장소(git-sync 등) 목록 조회, 프로비저닝 파일 검증
- Grafana 공식 문서 검색/조회
- 현재 토큰의 사용자 정보, 권한, 접근 가능한 조직 확인

| 도구 | 설명 |
| --- | --- |
| `get_assertions` | Asserts 데이터 조회 |
| `get_plugin`, `search_plugin_information`, `install_plugin` | 플러그인 |
| `grafana_api_request` | 임의 API 호출 |
| `list_provisioning_repositories`, `validate_provisioning_file` | 프로비저닝 |
| `search_docs`, `get_doc` | 문서 검색 |
| `user_info` | 사용자/권한 확인 |

### 활용 예시 (프롬프트)

```text
# 대시보드 탐색
"서비스 A 관련 대시보드 찾아서 패널별로 어떤 쿼리를 쓰는지 정리해줘"

# 장애 분석
"지난 1시간 동안 api 서버의 5xx 비율을 Prometheus로 확인하고, 같은 시간대 Loki에서 error 로그 패턴을 뽑아줘"

# 트레이스 분석
"checkout 서비스에서 1초 이상 걸린 트레이스를 찾아서 느린 스팬을 알려줘"

# 알림 점검
"현재 firing 중인 알림 규칙 목록과 연결된 컨택 포인트를 보여줘"

# 온콜 확인
"지금 온콜 담당자가 누구인지 알려줘"
```

> 쓰기 계열 도구(대시보드 수정, 알림 규칙/데이터소스 변경, 플러그인 설치 등)는 운영 환경에 직접 반영되므로, 서비스 계정 토큰에는 필요한 최소 권한만 부여하는 것을 권장
