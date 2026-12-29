> 이 문서는 [docs/ARCHITECTURE.md](../ARCHITECTURE.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# ARTEX 아키텍처(코드 수준 해설)

README의 [아키텍처](https://github.com/BaaRai/ARTEX#architecture) 절에는 구성 요소 다이어그램과 전체적인 개요가 있습니다. 이 문서는 각 패키지를 따로 읽으면 놓치기 쉬운 코드 수준의 구성, 실행 흐름, 신뢰 경계를 기록합니다.

<a id="1-the-two-graphs"></a>

## 1. 두 그래프

ARTEX는 서로 연결된 두 그래프를 PostgreSQL(`db/schema.sql`)에 저장합니다.

| 그래프 | 답하는 질문 | 주요 테이블 | 코드 |
| --- | --- | --- | --- |
| **자산 그래프** | *무엇이 존재하는가?* | `companies`, `company_scope`, `assets`, `task_scope` | `db/assets.go`, `db/companies.go`, `db/company_scope.go`, `db/task_assets.go` |
| **탐색 그래프** | *무엇을 시도했고, 결과는 무엇이며, 이유는 무엇인가?* | `explorations`, `exploration_nodes`, `activity`, `intent_*`, `coverage_*` | `db/exploration.go`, `db/coverage_ledger.go`, `db/finding_assets.go` |

앵커는 발견 사항을 그 근거가 되는 자산에 연결합니다(`db/finding_assets.go`). 트래픽 스냅샷은 별도로 보관하고 발견 사항에서 참조합니다(`db/finding_traffic.go`, `db/finding_traffic_archive.go`, `traffic/archive.go`).

<a id="database-migrations"></a>

### 데이터베이스 마이그레이션

`db.Open`은 시작할 때마다 여러 번 적용해도 결과가 같은 `schema.sql`을 적용합니다. 이어서 같은 어드바이저리 잠금 아래 대기 중인 마이그레이션을 실행하며, 각 마이그레이션과 해당 `schema_migrations` 행을 하나의 트랜잭션에서 처리합니다. 공개된 파일은 변경할 수 없습니다. 수정이 필요하면 새 파일로 후속 변경을 적용합니다.

설명적인 고유 이름의 `db/migrations/lower_case.sql` 파일을 추가합니다. 이름은 문자로 시작하고 소문자, 숫자, 밑줄만 사용합니다. 서로 독립적인 변경 사항은 어느 순서로 실행해도 동작해야 합니다. 선행 조건은 `.sql`을 뺀 파일명으로 선언합니다. 각 선행 조건을 SQL이나 블록 주석보다 앞에 오는 별도의 행 주석에 적습니다.

```sql
-- depends-on: task_budget
ALTER TABLE task_budget ADD COLUMN note text;
```

번호가 없는 마이그레이션은 해당 트랜잭션에서 `standard_conforming_strings = on`으로 실행하므로 PostgreSQL과 의존성 스캐너가 따옴표를 동일하게 해석합니다. 일반 문자열 안의 작은따옴표는 두 번 쓰고, 백슬래시 이스케이프에는 `E'...'`를 사용합니다. 번호가 있는 마이그레이션은 세션의 문자열 설정을 유지합니다.

버전 0001부터 0049까지는 고정된 번호를 유지합니다. 이 범위에서 적용된 버전보다 낮은 번호의 항목이 빠져 있으면 시작을 거부합니다. 이전 빌드는 0049 다음에 0056이 오는 식으로 0049보다 큰 번호를 건너뛰어 기록할 수 있었습니다. 그런 기록은 원래 번호를 유지합니다.

이후 파일은 전체 파일명을 식별자로 사용하므로 서로 다른 두 `0050_*.sql` 파일이 공존할 수 있습니다. 번호가 있는 모든 파일은 원래의 주석 해석 방식을 유지합니다. 번호가 있는 파일에 대한 의존성을 포함해, 의존성을 선언할 수 있는 파일은 번호가 없는 파일뿐입니다. 아직 공개하지 않은 마이그레이션에 선행 조건이 필요하거나 번호가 0001–0049와 충돌한다면, 병합 전에 고유한 번호 없는 이름을 부여하고 테스트를 수정합니다. 적용된 마이그레이션의 이름은 절대 바꾸지 않습니다.

새로 설치할 때는 선행 조건이 충족된 파일 중 파일명 사전순으로 첫 번째 파일을 선택합니다. 업그레이드할 때는 적용된 모든 버전을 유지하고 누락된 파일만 추가합니다. 0050부터는 실행 번호가 다를 수 있으므로 데이터베이스를 파일명과 SHA-256으로 비교합니다. 선행 조건 누락, 순환 의존성, 잘못된 이력, 변경된 체크섬이 있으면 대기 중인 파일을 실행하기 전에 마이그레이션을 중단합니다. 이전 버전의 바이너리도 자신에게 포함되지 않은 파일이 적용된 데이터베이스를 거부합니다.

<a id="2-package-map"></a>

## 2. 패키지 구성

| 패키지 | 역할 | 참고 |
| --- | --- | --- |
| `cmd/artex` | 프로세스 진입점 | 플래그(`-addr`, `-data`, `-proxy`), 시작 시 설정 스냅샷, 신호 처리, 정상적인 작업 종료 |
| `config` | 설정 파일과 환경 변수 해석 | `Path`, `Load`, `PostgresDSN`, `SkillDir`, `KeyDir`, `Redact`. 환경 변수가 파일보다 우선합니다 |
| `db` | 모든 영속 데이터 처리 | `DB`, `Manager`와 독립적인 저장소; `secrets.go`의 AES-256-GCM 비밀 정보 열 |
| `agent` | LLM 역할과 도구 | `goals`, `planner`, `worker`, `mainagent`, `retester`; `tools.go`의 `ToolSet`; `toolcatalog.go`의 도구 목록 |
| `server` | HTTP API와 오케스트레이션 | `net/http` 멀티플렉서(약 270개 경로), `Manager`, `Engine`, JWT 인증, SSE 브로드캐스터 |
| `traffic` | 트래픽 기록 프록시 | `go-mitmproxy` 기반 MITM 프록시, 재실행, 재작성 규칙, 본문 보관 |
| `evidence` | 증거 저장소 | 발견 사항에 사용하는 영속 저장된 요청/응답 스냅샷 |
| `intercept` | 승인 게이트 | 판정기, argv 문법, 대상 게이트, 핀, 위험 점수 산정(`PreToolUse` 훅) |
| `guard` | 훅 연결 | `intercept`의 결정을 Norma의 훅 레지스트리에 연결; 플래너/메인 에이전트용 `NewTargetOnly` |
| `egress` | 노이즈 조절기 | 호스트별 토큰 버킷, 지터, 동시 실행 제한, 429/503 백오프; 기본 프로필은 엄격한 패스스루 |
| `llmpool` / `llmrec` | 제공자 풀 / 기록기 | 순환 사용, 상태, 사용량 및 원시 통신 내용 캡처 |
| `mcphttp` | MCP 클라이언트 | 설정된 MCP 서버용 HTTP/SSE 전송 |
| `notify` | 외부 알림 | 마스킹과 SSRF 방어 기능을 갖춘 이메일, 웹훅, Telegram, Slack, Microsoft Teams, Feishu, DingTalk, WeCom |
| `report` | 결과물 | 발견 사항을 Markdown, CSV, JSON으로 렌더링 |
| `sidequestion` | 운영자 질의응답 | 실행 중 사람에게 질문하고 답변을 받을 때까지 의도(intent)를 일시 중단 |
| `skills/` | 스킬 정의 | 하위 디렉터리마다 `SKILL.md` 하나씩 두며 `SkillDir()`에서 로드 |

프런트엔드는 `web/`에 있으며(Next.js 16, React 19), `-tags embedui`로 빌드하면 `server/webui_embed.go`를 통해 Go 바이너리에 포함됩니다.

<a id="3-end-to-end-flow-goal--finding-with-evidence"></a>

## 3. 처음부터 끝까지의 흐름: 목표 → 증거가 있는 발견 사항

1. **작업 생성.** `server.createTask` → `Manager.CreateTaskWithOptions`가 작업, 범위, 초기 목표를 기록하고 탐색 그래프를 생성합니다(`db/tasks.go`).
2. **루프 시작.** `Engine.Run`(`server/engine.go`)은 작업 범위의 컨텍스트에서 플래너 루프와 N개의 워커 고루틴을 시작합니다. 루프가 존재하는 데 LLM 설정은 필요하지 않으며, LLM이 설정될 때까지 대기합니다.
3. **분해.** `goals` 역할은 `set_goals` / `set_constraints`를 통해 목표와 작업 제약을 기록합니다(`agent/toolcatalog.go`, `agent/tools.go`).
4. **계획.** `Planner.Plan`(`agent/planner.go`)은 경로를 읽고 자산 그래프를 조회하며 목표를 평가한 뒤 의도(intent)를 생성합니다(`addOneIntent`). 모든 의도(intent)는 탐색 노드이므로 다른 활동과 마찬가지로 감사할 수 있습니다.
5. **실행.** `Worker.Execute`(`agent/worker.go`)는 의도(intent)를 선점하고 가드 훅이 연결된 도구를 실행한 뒤 관찰된 사실을 탐색 그래프에 기록합니다.
6. **도구와 트래픽.** 셸과 HTTP/WebFetch 호출은 기록 프록시와 외부 송신(egress) 조절기를 거칩니다. 플랫폼 자체 HTTP 클라이언트는 `intercept.PinnedDialer`와 `intercept.RedirectCheck`를 사용하므로 리디렉션이나 직접 재시도는 연결 시점에 다시 검사합니다. 호출의 트래픽이 프록시를 거치면 게이트는 핀을 이름으로만 검사합니다. 프록시가 외부 연결을 맺으므로 IP 바인딩을 보장할 수 없습니다. 이 판단은 검사할 때마다 내리며 핀에 저장하지 않습니다. 플랫폼이 직접 여는 연결(`PinnedDialer`: 대상 지문, 자산 정보 보강, 프록시 없는 http 도구)은 프록시 설정과 관계없이 비교한 주소로만 연결됩니다.
7. **발견 사항.** `addFinding`(`agent/tools.go`)은 심각도, 분류, 신뢰도, 자산 참조를 기록합니다. `db/findings.go`는 중복을 제거하고 상태 워크플로를 유지합니다. 증거는 캡처한 트래픽에 연결됩니다(`traffic/evidence.go`, `db/finding_traffic.go`).
8. **완료.** `prove_goal`은 목표가 달성되었음을 표시합니다. 마지막 목표까지 달성되면 작업이 완료됩니다. `goal_met`은 목표별 증명을 우회하므로 기본적으로 의도적으로 바인딩하지 않습니다.

<a id="traffic-retention"></a>

### 트래픽 보존

기록된 교환 내역은 디스크 용량을 초과할 수 있지만, 발견 사항에 연결된 증거는 그렇지 않습니다.
`traffic_retention_days` 설정(System → Settings, `0` = 영구 보존, 기본값)에 따라 서버가 매시간 정리 작업을 실행하며, 필요할 때는 `POST /api/traffic/retention/run`("Prune now")으로 즉시 실행할 수도 있습니다. 정리 작업은 `traffic.DeleteOlderThan(cutoff)`(`server/traffic_retention.go`)을 호출합니다. 이 함수는 수동 삭제에 사용되는 단계적 호스트 트리 삭제, blob GC, 점진적 인덱스 공간 회수를 재사용합니다. 증거 스냅샷은 증거 저장소에 남아 영향을 받지 않으므로, 원본 캡처가 삭제된 뒤에도 발견 사항의 증빙 자료는 유지됩니다.

<a id="4-execution-control"></a>

## 4. 실행 제어

- **작업별 컨텍스트:** 일시 중지·취소·강제 종료는 `context.WithCancelCause`로 원인을 명시해, 활동 추적 기록에 누가 중지를 시작했는지 남깁니다.
- **의도(intent)별 제어:** UI에서 의도(intent) 하나를 일시 중지하거나 취소할 수 있습니다. `steerBox`는 플래너의 방향 수정 요청을 대기열에 넣고, 워커의 `PreToolUse` 훅은 다음 도구 호출 전에 이를 꺼내 처리합니다. 실행을 종료하지 않고 다시 계획합니다.
- **삭제 차단막:** `Engine.BeginDelete`는 차단막 설치와 진행 중인 작업 등록을 원자적으로 처리합니다. 이 함수가 반환된 뒤에는 해당 작업의 새로운 쓰기를 허용하지 않으며, 기존 쓰기가 끝나면 작업 컨텍스트를 취소합니다.
- **Quiet mode:** 열려 있는 목표의 지문이 바뀌지 않으면 작업이 진행 중인 동안 불필요한 계획 라운드를 생략합니다. 완료된 워커가 빈 슬롯을 남겼지만 준비된 의도(intent)가 없거나, 새로운 사실 또는 발견 사항이 생기면 해당 워커는 다시 계획 라운드를 받습니다.

<a id="5-trust-boundaries"></a>

## 5. 신뢰 경계

| 경계 | 구현 |
| --- | --- |
| 도구 출력 → 모델 | Norma의 신뢰할 수 없는 출력 경계: 도구 결과를 난스가 표시된 마커로 감쌉니다. 기본적으로 켜져 있으며 `ARTEX_UNTRUSTED_BOUNDARY=0`으로 끌 수 있습니다. `agent/untrusted_boundary.go`를 참조하세요 |
| 명령 → 호스트 | 허용 규칙은 정확한 접두사가 일치하는 Bash 단순 명령 하나에 적용됩니다. 파이프라인, 리디렉션, 래퍼(`env`, `sudo`, `xargs`, `find -exec`, 셸 `-c`), 치환 또는 확장은 허용 규칙을 물려받지 않습니다. 거부 규칙과 승인 요청 규칙은 래퍼, 명령 목록, 파이프라인 안의 모든 단순 명령도 검사합니다. `ArgvPrefixOf`는 사람이 읽을 수 있는 접두사를 추출합니다 |
| URL → 네트워크 | 대상 게이트 + `PinnedDialer` + `RedirectCheck`: 접속 시점에 DNS를 새로 조회해 범위 판단을 다시 하며, 대상에 직접 접속하는 클라이언트는 비교에 사용한 주소로만 연결합니다. 프록시를 거치는 트래픽은 이름으로만 검사합니다 |
| 비밀정보 → 디스크/로그 | `db/secrets.go`는 API 키, 프록시 자격증명, MCP env, 작업 자격증명, 캡처된 인증 헤더를 AES-256-GCM으로 암호화합니다. 값마다 난스를 사용하고 AAD는 `table.column`입니다. JWT 키는 탐색 가능한 데이터 디렉터리가 아닌 `KeyDir()`에 보관합니다. 부팅 스냅샷은 `config.Redact(dsn)`만 로그에 남깁니다 |
| 승인 → 감사 기록 | 모든 결정에 승인자, 출처, 결정 내용을 기록합니다. 패널이나 API에서 내린 결정의 승인자는 요청 주체의 사용자 이름입니다(`server/principal.go`의 `requestPrincipal`). 채팅 브리지는 채팅 앱과 그 앱에서의 사용자 ID를 기록합니다. Turbo 결정은 결정 주체를 `turbo`로 기록하며 승인자는 기록하지 않습니다. 이력은 `/api/intercept/history`와 `/api/intercept/history/{id}`에서 조회할 수 있고, 감사 세부 정보는 뒤에 `/execution`을 붙인 경로에서 확인할 수 있습니다. `/api/tasks/{id}/intercept-rules`는 이력이 아닌 규칙을 관리합니다 |

## 6. 결정 사항

- **ADR-001 — 난스가 표시된 신뢰할 수 없는 출력.** 모델이 지시와 데이터를 구분할 것이라고 가정하는 대신, 실행마다 생성된 난스로 도구 출력을 감쌉니다.
- **ADR-002 — 접속 시점에 주소 고정.** URL에 대한 판단만으로는 충분하지 않습니다. 훅 실행과 실제 연결 사이에 DNS가 바뀔 수 있으므로, 다이얼러가 DNS를 다시 조회하고 비교에 사용한 주소로만 연결합니다.
- **ADR-003 — 열별 AAD를 사용하는 AES-GCM.** 암호화된 값은 해당 테이블과 열에 묶이고, 설정 값은 해당 키에 묶입니다. 따라서 암호문을 다른 필드로 옮길 수 없습니다.

## 7. 다음에 볼 문서

- 시작, 설정 우선순위, 백업, 키 교체는 `docs/OPS.md`를 참조하세요.
- 발견 사항의 증빙 자료가 어떻게 유지되는지는 `docs/vulnerability-traffic-evidence.md`를 참조하세요.
- 재작성 엔진은 `docs/traffic-rewrite-rules.md`를 참조하세요.
- CI 검사를 로컬에서 재현하려면 `scripts/verify.sh`를 참조하세요.
