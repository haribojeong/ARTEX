> 이 문서는 [docs/MCP_SERVER.md](../MCP_SERVER.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# ARTEX MCP 표준 입출력 서버 (`artex-mcp-server`)

`cmd/artex-mcp-server`는 실행 중인 ARTEX 인스턴스를 Model Context Protocol(MCP)의 JSON-RPC 2.0 표준 입출력 전송 방식으로 제공합니다. 외부 MCP 클라이언트와 IDE는 ARTEX의 인증된 HTTP API를 통해 회사, 작업, 커버리지, 발견 사항, 외부 송신(egress) 상태, 보고서를 조회하거나 작업과 발견 사항 재검증을 시작할 수 있습니다.

## 빌드

```bash
go build -trimpath -o artex-mcp-server ./cmd/artex-mcp-server
```

## 설정

| 환경 변수 | 필수 | 설명 |
| --- | --- | --- |
| `ARTEX_URL` | 예 | ARTEX 서버의 기본 `http://` 또는 `https://` URL입니다(예: `http://127.0.0.1:8787`). URL에 포함된 자격 증명은 거부합니다. |
| `ARTEX_TOKEN` | 권장 | `Authorization: Bearer <token>`으로 전송하는 운영자 Bearer JWT입니다. 로그나 오류 메시지에 절대 기록하거나 표시하지 않습니다. |

## 보안 경계

- **승인 결정 도구를 제공하지 않으며 Turbo는 기본적으로 꺼져 있습니다**: `artex-mcp-server`는 대상 게이트나 명령 가로채기의 결정 엔드포인트를 제공하지 않습니다. 호출자가 `turbo: true`를 전달하지 않는 한 `artex_create_task`는 `"turbo": false`를 명시적으로 전송합니다. 따라서 대상 게이트 요청, 명령 가로채기, 에이전트가 발견한 범위 추가 사항은 기본적으로 운영자가 Web UI에서 처리할 때까지 대기합니다. 운영자 인증이 필요한 `POST /api/tasks` API로 `company_ids`를 연결하면 `target_gate`가 활성화되고 운영자가 연결한 회사 범위가 기록됩니다. `turbo: true`를 전달하면 `HumanOnly`가 아닌 승인 요청의 Turbo 자동 수락과 범위 내에서 에이전트가 발견한 범위 추가 사항의 자동 승격을 사용합니다.
- **리디렉션을 따르지 않습니다**: Bearer 토큰이 다른 출처로 유출되지 않도록 HTTP 리디렉션을 거부합니다.
- **엄격한 인수 검증**: API 요청을 만들기 전에 `task_id`, `finding_id`, `company_id`, `company_ids`의 각 항목(서로 다른 ID 최대 32개)이 양의 정수인지 확인합니다. `artex_list_companies`, `artex_list_tasks`, `artex_create_task`, `artex_list_finding_retests`, `artex_list_active_retests`, `artex_set_finding_status`는 JSON 객체를 요구하며, 대소문자를 정확히 구분하는 필드 이름에 중복이 없어야 합니다. 요청을 보내기 전에 알 수 없는 인수와 뒤따르는 JSON을 거부합니다(`artex_set_finding_status`는 `status`도 서버의 정확한 분류 상태 열거형에 맞춰 검증합니다).
- **페이로드 크기 제한**: JSON-RPC 입력 줄은 1 MiB, HTTP 응답은 512 KiB로 제한합니다(`artex_list_companies`, `artex_list_finding_retests`, `artex_list_active_retests`는 응답이 512 KiB를 초과하면 잘린 JSON을 반환하는 대신 `isError: true`를 반환합니다).

## 사용 가능한 도구

- 읽기 전용: `artex_health`, `artex_list_companies`, `artex_list_tasks`(선택적 `company_id` 필터), `artex_get_task`, `artex_list_findings`, `artex_get_task_coverage`, `artex_get_task_frontier`, `artex_get_task_egress`, `artex_get_task_report`, `artex_list_finding_retests`, `artex_list_active_retests`
- 운영자 작업: `artex_create_task`(선택적으로 `company_ids`와 `turbo`를 지원하며 기본값은 `turbo: false`), `artex_start_finding_retest`, `artex_set_finding_status`

### 발견 사항 재검증 (`artex_list_finding_retests`, `artex_list_active_retests`)

- `artex_list_finding_retests`는 `GET /api/exploration/findings/{id}/retests`를 호출하고 `{"retests": [...]}`를 최신순(`id DESC`)으로 반환합니다. 여기에는 `id`, `finding_id`(JSON 정수), `conversation_id`, `status`, `verdict`, `notes`, `summary`, `evidence`, `error`, `created_at`, `started_at`, `finished_at`이 포함됩니다. 서버는 내부 에이전트의 `snapshot` 페이로드를 제외합니다. 알 수 없는 `finding_id`에는 `HTTP 404`를 반환하고, 응답이 512 KiB 제한을 초과하면 `isError: true`를 반환합니다.
- `artex_list_active_retests`는 `GET /api/exploration/findings/retests/active`를 호출합니다. 연결된 `conversation_id`가 있고 상태가 `pending` 또는 `running`인 모든 발견 사항 재검증에 대해 `{"retests": [...]}`를 반환합니다. 모든 작업의 발견 사항과 독립형/분리된 발견 사항을 포함하며, 재검증 ID 오름차순으로 정렬합니다. 각 항목에는 간결한 상태 필드(`id`, `/api/exploration/findings`와 일치하는 JSON 문자열 형식의 `finding_id`, `conversation_id`, `status`)가 들어 있습니다. 인수를 받지 않으며, 생략된 `arguments`는 `{}`로 정규화합니다. 명시적으로 전달한 객체가 아닌 값(`null` 포함)과 예상하지 않은 필드(예: `task_id`, `finding_id`)는 조용히 무시하지 않고 클라이언트 측에서 거부합니다. 응답이 512 KiB 제한을 초과하면 `isError: true`를 반환합니다.

### 발견 사항 분류 (`artex_set_finding_status`)

`artex_set_finding_status`는 운영자 Bearer 토큰을 사용해 `{"status": "<value>"}`와 함께 `PATCH /api/exploration/findings/{id}`를 호출합니다. 허용되는 값은 ARTEX의 분류 상태(`pending`, `in_progress`, `confirmed`, `resolved`, `fixed`, `false_positive`, `ignored`, `duplicate`, `risk_accepted`)와 일치합니다.

서버는 하나의 트랜잭션에서 독립형 발견 사항 행을 갱신하고, 최초 탐색 노드가 있으면 그 노드에도 상태를 반영합니다. 알 수 없는 `finding_id`에는 `HTTP 404`를 반환합니다. 같은 트랜잭션에서 상태 변경 알림 등록도 가능한 범위에서 시도합니다. 알림 등록에 실패해도 상태 갱신은 커밋되며, 동일한 상태를 다시 제출해도 이벤트를 재등록하지 않습니다. 분류 상태 `false_positive`, `duplicate`, `ignored`는 생성된 작업 보고서(`artex_get_task_report`)에서 해당 발견 사항을 제외하고, 그 발견 사항만으로 입증된 작업 목표를 다시 엽니다. `fixed`와 `risk_accepted`는 작업 보고서와 목표 입증에서 해당 발견 사항을 유효한 발견 사항으로 계속 집계합니다. 명시적으로 전달한 객체가 아닌 값(`null` 포함), 중복되거나 대소문자만 다른 필드 이름, 뒤따르는 JSON, 알 수 없는 필드(예: `note`)는 조용히 무시하지 않고 클라이언트 측에서 거부합니다.
