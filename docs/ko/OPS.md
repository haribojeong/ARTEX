> 이 문서는 [docs/OPS.md](../OPS.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# ARTEX 운영

## 1. 시작

Docker(권장):

```bash
cp .env.example .env          # set POSTGRES_PASSWORD and ARTEX_RUNNER_TOKEN; optionally an LLM key
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
docker compose logs artex | grep "Setup token"
```

`--profile build-only` 빌드는 필수입니다. `artex-worker`와 `artex-egress-proxy`는 러너가 작업마다 생성하는 빌드 전용 서비스이므로, 일반적인 `docker compose up -d --build` 명령은 이들을 건너뜁니다. 그러면 첫 작업이 `No such image: artex-egress-proxy:local` 오류로 실패합니다(#900).

`http://localhost:8787`을 엽니다. `/setup`에 처음 접속하면 서버의 시작 콘솔(stderr)에 출력된 일회용 설정 토큰을 입력하라는 메시지가 표시됩니다. 위의 Compose 명령으로 이 출력 스트림을 확인할 수 있습니다. 영구 저장되는 애플리케이션 로그에는 토큰이 발급되었다는 사실만 기록됩니다. 시작 로그나 스크린샷을 공유하기 전에 토큰이 포함된 줄을 삭제합니다.

소스에서 실행(내장 UI 없음):

```bash
go run ./cmd/artex                       # backend only, 127.0.0.1:8787
cd web && npm run dev                    # UI on :5173, /api proxied to the backend
# or: ./dev.sh                           # both, plus the traffic proxy on :8788
```

프로세스는 시작할 때 `[config] snapshot {...}` 한 줄을 출력합니다. 이 줄은 실제 적용된 설정의 기준 기록입니다. 설정 경로, DSN 출처와 **민감 정보가 가려진** DSN, 데이터·스킬·키 디렉터리, 수신 주소, 프록시, 노이즈 프로필, 신뢰할 수 없는 출력의 경계, 신뢰할 수 있는 프록시가 포함됩니다. 비밀번호나 토큰 값은 이 줄에 기록되지 않습니다.

<a id="2-configuration-precedence"></a>

## 2. 설정 우선순위

| 설정 | 적용 순서 | 코드 |
| --- | --- | --- |
| 설정 파일 | `ARTEX_CONFIG` → `./config.json` → 바이너리 옆의 `config.json` | `config.Path` |
| PostgreSQL DSN | `ARTEX_PG_DSN` → `ARTEX_PG_HOST` / `ARTEX_PG_PORT` / `ARTEX_PG_USER` / `ARTEX_PG_PASSWORD` / `ARTEX_PG_DBNAME` / `ARTEX_PG_SSLMODE` → `database.dsn` → `host/port/user/password/dbname`을 조합한 값 | `config.PostgresDSN` |
| 스킬 디렉터리 | `ARTEX_SKILL_DIR` → `skill_dir` → `<binary dir>/skills` | `config.SkillDir` |
| JWT / 비밀 키 디렉터리 | `ARTEX_JWT_KEY_DIR` → `jwt.key` 또는 `secret.key`가 이미 있을 경우 `<binary dir>`(`keys/`가 기본값이 되기 전의 설치 환경) → `<binary dir>/keys`(탐색 가능한 데이터 디렉터리는 사용하지 않음) | `config.KeyDir` |
| 비밀 정보 암호화 키 | `ARTEX_SECRET_KEY` → `<key dir>/secret.key` → 새로 생성한 키 파일 | `db.InitSecrets` |
| 노이즈 프로필 | `ARTEX_NOISE_PROFILE`(기본값 `off`; `quiet`, `balanced`, `aggressive`), UI에서도 설정 가능 | `egress.ProfileFromEnv` |
| 신뢰할 수 없는 출력의 경계 | 기본적으로 켜져 있으며, `ARTEX_UNTRUSTED_BOUNDARY=0\|false\|off\|no`로 끌 수 있음 | `agent/untrusted_boundary.go` |
| 워커의 지속형 Python(`py_exec`) | 기본적으로 켜져 있으며, `ARTEX_PY_EXEC=0\|false\|off\|no`로 도구를 제거할 수 있음. 패널의 **Tools** 페이지(`PUT /api/tools/py_exec`)에서도 이 도구를 끄거나, 이 도구를 사용할 수 있는 유일한 에이전트인 워커에서 제거할 수 있음 | `agent/py_exec.go` |
| 로그인 속도 제한에 사용할 신뢰할 수 있는 프록시 | `ARTEX_TRUSTED_PROXIES`(쉼표로 구분한 IP/CIDR 목록; 비어 있으면 신뢰하는 프록시 없음) | `server.ParseTrustedProxies` |
| 대상 사용자 에이전트 | `ARTEX_TARGET_USER_AGENT`(`off`가 아닌 노이즈 프로필에서 적용) | `egress.ProfileByName` |
| 대상 요청 간격 늘리기 | 트래픽 캡처 시 기본적으로 켜져 있으며, `ARTEX_TARGET_BACKOFF=0\|false\|off\|no`로 끌 수 있음 | `egress.NewBackoff` |
| 찾을 수 없음 응답 폭증 | `ARTEX_NOT_FOUND_STORM`(기본값 `400`; `0` 또는 `off`로 끌 수 있음) | `traffic.NotFoundStorm` |
| 플래너 하트비트 하한 | `ARTEX_MIN_PLAN_HEARTBEAT_S`(기본값 `600`, 최솟값 `60`): 작업에 적용할 수 있는 가장 짧은 `plan_heartbeat_seconds`입니다. 작업에서 값을 설정하지 않으면 600이 유지됨 | `db.MinPlanHeartbeatSeconds` |
| 실패한 증명에 대한 복구 컨텍스트 | `ARTEX_POC_REPAIR_STEPS`(기본값이자 최댓값 `4`, `0` = 끔): 인용된 증명이 주장을 뒷받침하지 못할 때, 의도(intent)의 실행 한 번에서 정상 응답과 짧게 비교하는 횟수입니다. 주장별(유형, 호스트, 경로)로 세며, 실행 전체의 한도는 그 세 배임 | `agent/poc_repair.go` |
| 가설 토너먼트 | 기본적으로 꺼져 있음. 작업의 `hypothesis_branches`(`0` = 해당 작업에서 끔, `2` 또는 `3`) -> `ARTEX_HYPOTHESIS_TOURNAMENT`(`off`, `on` = 3, `2`, `3`). 플래너의 최신 지시가 정체되면 워커 두세 개가 하나의 목표를 서로 다른 관점(프로토콜, 신원과 로직, 계산과 소스)에서 추적합니다. 정체란 해당 호스트에서 마지막 `ARTEX_ESCALATION_AFTER_STALLS`개의 완료된 의도(intent)가 결과를 내지 못했거나, 마지막 계획 수립 라운드에서 같은 입력으로 작업을 대기열에 넣지 못했거나, 명령 실행 또는 관리자 세션에 한 단계만 남은 검증된 능력이 계획 수립 라운드 후에도 사용되지 않은 경우를 말합니다. 연결된 증명 트래픽이 있고 미해결 의문이 없는 발견 사항을 낸 첫 분기, 또는 달성한 목표의 증명을 낸 첫 분기가 다른 분기를 중단시킵니다. 보고 후 증명이 연결되면 약 15초 안에 감지됩니다. 목표당 토너먼트는 하나만 실행하며, 플래너가 같은 지시를 다시 대기열에 넣어도 마찬가지입니다. 미결정 토너먼트는 한 번에 하나만 두고, 분기 수는 워커 슬롯 수를 넘지 않습니다. 분기는 일반 의도(intent)이므로 범위, 승인, 예산, 임대가 적용됩니다. `ARTEX_HYPOTHESIS_LLM_PROFILES`는 분기 A, B, C에 각각 모델 프로필을 지정합니다(ID 또는 정확한 이름을 쉼표로 구분하며, 빈 값 또는 `0`은 일반 프로필을 뜻함) | `server/tournament.go` |
| 정체 시 상향 전환 | 기본적으로 꺼져 있음. 작업의 `escalation_llm_profile_id`(`0` = 해당 작업에서 끔) -> `ARTEX_ESCALATION_LLM_PROFILE`(프로필 ID, 없으면 정확한 이름). 대상 호스트에서 마지막 `ARTEX_ESCALATION_AFTER_STALLS`개(기본값 `2`, 범위 `1`~`20`)의 완료된 의도(intent)가 검증된 사실이나 능력도, 발견 사항도 내지 못하면, 해당 호스트의 새 워커 실행은 다시 성과를 내는 의도(intent)가 나올 때까지 이 프로필을 사용합니다. 횟수는 대상 호스트별로 셉니다. 호스트를 지정하지 않은 의도(intent)는 모든 호스트의 횟수에 포함되며, 그 의도(intent) 자체는 작업 전체의 횟수를 기준으로 판단합니다. 플래너에도 적용됩니다. 같은 입력으로 작업을 대기열에 넣지 못한 계획 수립 라운드가 이 횟수만큼 연속되거나(최대 2회), 개요에 `hypothesis_reassessment`가 포함된 라운드가 이 횟수만큼 이어지면(이때 횟수를 다시 세기 시작함), 다음 라운드에 해당 프로필을 사용합니다. 따라서 정체된 작업은 워커뿐 아니라 단일 계획 수립 라운드에도 이 프로필의 비용을 지불합니다. 프로필이 없거나, 냉각 중이거나, 실패하면 실행에 일반 프로필을 유지합니다. 변경할 때마다 작업에 `llm_switch` 활동이 기록됨 | `server/stall_escalation.go` |
| 준비된 작업의 순서 | 기본적으로 켜져 있으며, `ARTEX_PUCT_SCHEDULER=0\|false\|off\|no`로 끌 수 있음. 끄면 준비된 의도(intent)와 먼저 표시할 커버리지 셀을 우선순위와 생성 시점만으로 정합니다. 켜면 이전 의도(intent)가 호스트나 경로에서 얻은 성과, 수동 신호, 소스 단서, 그리고 `active` 모드에서는 월드 모델이 감지한 예상 밖의 결과에 따라 모델 호출 없이 작업 순서가 앞뒤로 바뀝니다. 이러한 정보가 전혀 없는 작업에는 기본 순서를 유지하며, 완료된 의도(intent) 다섯 개마다 기본 순서에도 차례를 주어 작업이 무기한 기다리지 않게 합니다. 플래너가 대기열에 넣지 않은 의도(intent)(사람이 요청했거나 작업 시작 시부터 있던 의도)는 기본 순서에서의 자리를 유지합니다. 그 앞에 있는 작업만 순위를 매김 | `db.PuctSchedulerEnabled` |
| 예산 | `ARTEX_TASK_BUDGET_TOKENS` / `_TURNS`, `ARTEX_INTENT_BUDGET_TOKENS` / `_TURNS` | `agent/budget.go` |
| 월드 모델 사이드카 | `ARTEX_JEPA_MODE`(기본값 `off`; `shadow`, `active`; 다른 값은 시작 오류), `ARTEX_JEPA_URL`과 `ARTEX_JEPA_TOKEN`(`off`가 아니면 필수이며, 토큰에 `$(` 또는 `${`가 있으면 시작 오류), `ARTEX_JEPA_TIMEOUT`(`25ms`, 범위 `1ms`~`1s`), `ARTEX_JEPA_TAU_SURPRISE`(`1`) / `ARTEX_JEPA_TAU_UNCERTAIN`(`0.5`); `docs/jepa.md` 참조 | `jepa.FromEnv` |
| 월드 모델 전이 기록 보관소 | `ARTEX_JEPA_RECORD`(기본값 `false`; `true`이면 `<data dir>/jepa/transitions-YYYYMMDD.jsonl`에 추가하며, 명시적으로 설정한 경우 `off`를 포함한 모든 모드에서 적용) | `jepa.FromEnv` |
| 도구 투영(tool RAG) | `ctf`를 포함한 모든 작업 모드에서 기본적으로 꺼져 있으며, `ARTEX_TOOL_RAG=1\|true\|on\|yes`로 켤 수 있음. 그러면 도구가 20개 이상인 워커 또는 플래너에는 필수 도구와 실행 도구, 지연 로딩 도구와 MCP 도구, 모든 사용자 정의 도구, 그리고 목표와 의도(intent)에 가장 잘 맞는 내장 도구 `ARTEX_TOOL_RAG_TOPK`개(기본값 `12`)가 제공됩니다. 매 턴 입력 토큰을 절약하며, 관련성이 낮은 내장 도구는 해당 실행에서 보이지 않음 | `agent/toolrag.go` |
| 지연 로딩 내장 도구 | `ctf`를 포함한 모든 작업 모드에서 기본적으로 꺼져 있으며, `ARTEX_DEFERRED_BUILTIN_TOOLS=1\|true\|on\|yes`로 켤 수 있음. 설정은 워커를 실행할 때마다 읽습니다. 그러면 워커는 다음 전문 내장 도구의 이름만 받고, 필요할 때 MCP 도구처럼 스키마를 불러옵니다: `ghidra_*`, `ingest_bbot`, `ingest_scan_output`, `ingest_android_surface`, `ingest_source_surface`, `traffic_object_flow`, `traffic_blind_diff`, `traffic_ai_surface`, `diff_identity`, `cve_lookup`, `knowledge_lookup`. 다른 모든 내장 도구는 계속 표시되고, 사용자 정의 도구에는 자체 지연 로딩 설정이 적용됩니다. 이때 Tool RAG는 워커에 적용되지 않으므로 목록이 의도(intent)에 따라 달라지지 않습니다. 플래너에는 Tool RAG가 계속 적용됩니다. Tool RAG를 꺼도 한 작업의 모든 워커는 어차피 같은 목록을 받으며, 이 옵션은 목록을 더 안정적으로 만드는 것이 아니라 더 짧게 만듭니다. MCP 서버와 사용자 정의 도구가 없는 워커 요청에서는 보유한 Ghidra 도구 수에 따라 약 115 KB 중 13~20 KB가 줄었고, 프롬프트는 약 1 KB 늘었습니다. 그 대가로 해당 도구를 처음 사용할 때 불러오기에 한 턴이 더 필요하며, `ExecuteExtraTool`을 통한 호출은 한 번에 하나씩 실행됨 | `agent/deferred_builtin.go` |
| OpenTelemetry 추적 | `OTEL_EXPORTER_OTLP_ENDPOINT` 또는 `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`가 설정된 경우에만 켜짐(Compose는 `.env`에서 이 값을 전달함). `OTEL_SDK_DISABLED=true`가 항상 우선합니다. OTLP/HTTP만 지원합니다(`http/protobuf`, 보통 포트 4318). gRPC 엔드포인트(포트 4317, `OTEL_EXPORTER_OTLP_PROTOCOL=grpc`)는 작동하지 않습니다. LLM 호출마다 `chat {model}` span 하나, 카탈로그 도구 호출마다 `execute_tool {tool}` span 하나를 내보냅니다. `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_RESOURCE_ATTRIBUTES`, `OTEL_SERVICE_NAME`(`artex`)은 평소와 같이 적용됩니다. 응답 텍스트와 도구 인수·결과는 `OTEL_INSTRUMENTATION_GENAI_CAPTURE_CONTENT=SPAN_ONLY` 또는 `SPAN_AND_EVENT`일 때만 포함됩니다(기본값 `NO_CONTENT`). 모델의 추론 내용까지 포함하려면 `ARTEX_OTEL_CAPTURE_REASONING=true`도 필요합니다. 속성 값의 길이는 `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT`로 제한합니다(설정하지 않았거나 유효하지 않으면 `16384`) | `telemetry.Init` |
| 실제 모델 평가자 테스트 | `ARTEX_REVIEW_LIVE_CONFIG`(선택적으로 실행하는 통합 테스트에만 사용) | `server/intercept_live_test.go` |

에이전트 프로필, 제공자, 알림 및 기타 런타임 설정은 데이터베이스에 저장되며, `config.json`이 아닌 **System → LLM / Settings / Notify**에서 편집합니다.

<a id="3-backup-and-restore"></a>

## 3. 백업 및 복원

```bash
scripts/backup.sh                       # database dump only, 14 rotations
scripts/backup.sh --with-data --keep 30 # also archive the data/ bind mount
```

스크립트는 출력 디렉터리 아래의 비공개 임시 디렉터리 `.artex-backup.lock`에서 압축 파일을 검사합니다. 이 잠금 디렉터리가 있는 동안 같은 디렉터리를 대상으로 다시 실행하면 종료됩니다. 강제 중단 후 남은 잠금 디렉터리와 그 내용을 삭제하기 전에는 실행 중인 백업이 없는지 확인합니다.

`--with-data`를 사용하면 스크립트가 데이터 아카이브를 먼저 저장하고 데이터베이스 덤프를 마지막에 저장합니다. 덤프를 먼저 선택한 다음 타임스탬프로 짝이 맞는 아카이브를 찾습니다. 순환 보관 시에는 짝이 없는 아카이브보다 보관 대상 덤프에 해당하는 아카이브를 우선 보관합니다. 두 파일의 이름을 바꾸는 사이에 강제 중단되어 남은 아카이브도 짝이 없는 아카이브에 포함됩니다.

덤프는 `postgres` compose 서비스 안에서 실행되므로 호스트에 `psql`이 필요하지 않습니다. 빈 데이터베이스에 복원합니다.

```bash
gunzip -c backups/artex-db-<ts>.sql.gz | docker compose exec -T postgres \
  sh -c 'exec psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

키 디렉터리도 백업합니다. 키 디렉터리가 없으면 JWT를 검증하거나 암호화된 비밀 정보를 복호화할 수 없습니다. 데이터베이스 백업과 별도로 보관하되 동일한 접근 제어를 적용합니다.

스키마 마이그레이션은 정방향으로만 진행됩니다(`db/migrations/`, 규칙은 `db/db.go` 참조). 되돌리는 마이그레이션은 없습니다. 이전 버전 바이너리는 자체적으로 제공하지 않는 마이그레이션이 적용된 데이터베이스로 시작하지 않습니다. 업그레이드를 롤백하려면 업그레이드 전에 덤프를 만들고, 그 덤프를 빈 데이터베이스에 복원한 뒤 이전 릴리스를 시작합니다.

v0.7.0에서 복원을 연습할 때 복원된 작업과 연동 기능을 실행하지 않아야 한다면 ARTEX 서버를 중지한 상태로 둡니다. 이 릴리스에는 읽기 전용 콘솔 모드가 없습니다. 서버는 시작하면서 스케줄러를 시작하고, 실행 가능한 작업을 복원하며, 도구 캐시가 비어 있는 활성화된 MCP 서버의 도구 탐색을 시작합니다. 이런 작업을 시작하지 않고 저장된 레코드를 확인하려면 복원된 PostgreSQL 복사본을 읽기 전용 트랜잭션에서 살펴봅니다.

## 4. 키 교체

- **`jwt.key`** — 유효 기간이 7일인 HS256 세션 토큰의 서명 키입니다. 키를 교체하면 기존 세션이 모두 무효화되므로 모든 사용자가 다시 로그인해야 합니다. 서버 시작 시 기존 키 파일을 덮어쓰지 않습니다(`loadOrCreateJWTKey`).
- **`secret.key`**(또는 `ARTEX_SECRET_KEY`) — API 키, MCP 환경 변수, 작업 자격 증명, 캡처된 인증 헤더에 사용하는 AES-256-GCM 키입니다. 서버 시작 시 기존 키를 덮어쓰지 않습니다. 키가 바뀌면 이전 키로 암호화한 값을 복호화할 수 없습니다(코드는 암호문을 평문으로 노출하는 대신 오류를 반환합니다). UI에서 해당 비밀 정보를 다시 입력하거나 마이그레이션이 끝날 때까지 이전 키를 사용할 수 있게 유지합니다.

어느 키를 교체하든 짧은 점검 시간을 계획합니다.

## 5. 진단 및 로컬 검증

- `GET /api/health` — 서비스 작동 여부, 빌드 버전, 제공자 상태를 확인합니다.
- `GET /api/logs`, `GET /api/logs/stream` — 실시간 백엔드 로그 저장소입니다. UI에서는 **System → Logs**에 표시됩니다. 시작 시 기록되는 스냅샷 줄도 여기에 있습니다.
- 시작 시 로그 저장소는 마지막 100개 행을 복원하는 데 최대 5초를 허용합니다. stderr에 `[logsink] db restore`가 표시되어도 실시간 스트림은 계속 작동하고 기록기는 대기열의 항목을 계속 처리합니다. 각 데이터베이스 삽입에는 별도의 5초 제한 시간이 적용됩니다. 같은 프로세스에서 `[logsink] db write: timeout seq=…` 또는 `[logsink] db write: failed seq=…`의 `seq`를 실시간 항목의 `seq`와 대조합니다. 재시작 후에도 유지되는 것은 `db_id`뿐입니다. 시간이 초과된 삽입은 이미 커밋되었을 수 있으므로 기록기는 중복 행을 피하기 위해 재시도하지 않습니다. 대기열이 가득 차거나 종료되는 경우에도 영구 저장된 기록에 누락이 생길 수 있습니다.
- `GET /api/logs/history`는 영구 저장된 항목을 오래된 순서대로 반환합니다. `has_more`가 참인 동안 첫 번째 항목의 `db_id`를 `before`로 사용해 그보다 오래된 다음 페이지를 읽습니다. 데이터베이스 읽기에는 연결을 기다리는 시간을 포함해 5초 제한 시간이 적용됩니다. HTTP 504는 시간 초과를 뜻합니다. HTTP 500이 발생하면 서버 stderr에서 `[logsink] history read`를 확인합니다. 연결이 끊기면 읽기가 취소됩니다.
- `scripts/verify.sh` — CI 검사를 로컬에서 재현합니다(gofmt, 빌드, vet, 테스트, 웹 타입 검사와 단위 테스트, shellcheck, Python 검사). `--full`은 `-race`와 웹 정적 빌드를 추가하고, `--go-only` / `--web-only`는 실행 범위를 좁힙니다.
- `./scripts/backup.sh --help` — 백업 옵션을 표시합니다.

Postgres가 설정되지 않았으면 데이터베이스가 필요한 테스트는 자동으로 건너뜁니다. 이는 예상된 동작입니다. 해당 테스트를 실행하려면 `ARTEX_PG_DSN`을 설정합니다. 테스트 패키지들이 하나의 Postgres 서비스를 공유하고 패키지별로 접미사를 붙인 데이터베이스를 사용하므로(`SuffixTestDatabase`), CI는 `go test -p 1 ./...`를 사용합니다.

## `jwt.key`와 `secret.key` 교체

키 자료가 노출되었을 가능성이 있으면, 예를 들어 격리되지 않은 환경에서 실행했거나 사고가 발생한 뒤에는 `scripts/rotate-secrets.sh`를 실행합니다.

```bash
# With PostgreSQL (re-encrypts all enc:v1:* rows and bumps auth.password_version atomically):
ARTEX_PG_DSN="$ARTEX_PG_DSN" scripts/rotate-secrets.sh --key-dir ./keys

# Inside Docker Compose:
docker compose exec artex /app/scripts/rotate-secrets.sh --key-dir /app/keys --dsn "$ARTEX_PG_DSN" --artex-bin /app/artex
docker compose restart artex
```

스크립트가 수행하는 작업:
1. `--key-dir`의 권한을 `0700`으로 강화하고, 같은 디렉터리에 `umask 077`(`0600`)을 적용해 새 `jwt.key`와 `secret.key` 파일을 임시로 준비합니다.
2. `secret.key`를 교체하기 **전에** 단일 데이터베이스 트랜잭션 안에서 PostgreSQL의 암호화된 모든 열과 비밀 설정을 이전 `secret.key`에서 새 `secret.key`로 재암호화하고 `auth.password_version`을 증가시킵니다. 데이터베이스 트랜잭션이 실패하면 두 키 파일 모두 바뀌지 않습니다.
3. `mv`로 `secret.key`와 `jwt.key`를 원자적으로 교체하고 디렉터리에 `fsync`를 실행합니다.
4. `jwt.key` 교체와 `auth.password_version` 증가를 통해 기존 JWT 세션을 모두 무효화합니다. 실행 중인 서버가 새 키를 로드하도록 곧바로 ARTEX를 재시작합니다.
