> 이 문서는 [docs/traffic-tamper-hooks.md](../traffic-tamper-hooks.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# 제약된 Go 변조 훅 (P4.2 — PR1 백엔드, API 및 추적)

ARTEX는 제약된 결정적 Go 하위 집합으로 작성한 HTTP 변조 훅을 선택적으로 지원합니다. 훅은 **운영자만** 사용할 수 있으며, **Python 런타임**이나 **외부 인터프리터 의존성**이 없습니다. 훅은 각 단계(`request` 또는 `response`)에서 선언적 재작성 규칙이 적용된 뒤 캡처 프록시 안에서 실행됩니다. 오류가 나면 변경 전 메시지를 그대로 통과시키고, 필드 단위 변경 내역을 SQLite `exchange_rewrites`에 기록합니다.

## 비활성화 스위치와 권한

- **비활성화 스위치(`ARTEX_TAMPER_HOOKS_ENABLED=1`, 기본값 꺼짐)**: 설정되지 않았거나 false이면 캡처 프록시에 로드되는 훅은 **0개**이며, 프록시는 변경되지 않은 기본 경로를 따릅니다.
- **운영자 전용**: 훅은 `/api/traffic/hooks*`를 통해서만 관리하는 전역 관리자 설정이며, **에이전트 도구로 노출되지 않습니다**.
- **생성 시 비활성화**: 모든 훅은 `enabled: false`로 생성되며, 토글이나 업데이트로 명시적으로 활성화해야 합니다.
- **저장 시 암호화**: 훅에 하드코딩된 서명 키나 토큰이 들어갈 수 있으므로, `traffic_tamper_hooks`와 `traffic_tamper_hook_versions`(마이그레이션 `0011_traffic_tamper_hooks.sql`)의 `source`와 `matchers`는 `db/secrets.go`(AES-256-GCM)를 사용해 저장 시 암호화합니다.

## 실행 순서, 오류 처리 방식 및 제한

- **순서**: 각 단계에서 (`priority ASC, id ASC`) **선언적 재작성 규칙이 먼저 실행**되고, **변조 훅**은 규칙이 적용된 메시지를 받습니다.
- **매처 사전 필터링**: 훅은 `traffic/rewrite`와 정확히 같은 매처(`methods`, `host`, `url_regex`, `headers`, `body_regex`, `status`, `resp_headers`, `resp_body_regex`)를 재사용합니다. 일치하지 않는 교환에서는 VM을 실행하지 않습니다.
- **오류 시 원본 통과만 허용(0.7)**: 반환된 오류, 패닉, 시간 초과, 단계 제한, 메모리 제한 또는 금지된 HTTP 변경이 발생하면 **해당 훅의 모든 변경을 원자적으로 롤백**하고, 훅 실행 전 메시지를 변경 없이 통과시킵니다. 또한 사유(`panic`, `timeout`, `step_limit`, `memory_limit`, `forbidden_mutation`, `forbidden_method`, `invalid_url`, `invalid_status`, `forbidden_header`, `invalid_header`, `body_too_large`, `hook_error`)와 함께 `exchange_rewrites`에 `outcome='error'` 추적 행을 기록하고, 메모리 내 `last_error`(`class`, `at`, `count`)를 업데이트합니다.
- **건너뛰는 메시지**:
  - **0.7에서는 바이너리 본문을 변경하지 않습니다**(`not rewritten: binary`).
  - **1 MiB**보다 큰 본문(`not rewritten: body too large`), 압축된 본문(`identity`가 아닌 `Content-Encoding`), WebSocket 업그레이드, SSE 응답 본문, 5 MiB 이상인 응답(`StreamLargeBodies`)은 건너뜁니다.
- **민감 표시된 필드는 계속 마스킹**: 해당 단계에서 `sensitive: true` 재작성 규칙이 앞서 필드에 값을 썼다면, 이후 그 필드의 훅 추적 행에는 키를 사용한 HMAC 지문만 기록하며 평문 `after_inline`/`after_blob`은 저장하지 않습니다.

### 리소스 및 저장 한도

| 제한 | 기본값 |
|---|---|
| 훅당 실제 경과 시간 제한 | `25 ms` |
| 단계당 누적 훅 시간 제한 | `100 ms` |
| 호출당 CPU 단계 예산 | `100,000`단계 |
| 호출당 메모리 할당 예산 | `4 MiB` |
| 호출 깊이 | `32` |
| 정규식 패턴 크기 | `1 KiB` (RE2) |
| 소스 크기 | `64 KiB` |
| 본문 크기 | `1 MiB` |
| 저장된 훅 / 활성화된 훅 | 총 `50`개 / 활성화 `20`개 |
| 보관하는 버전 기록 | 훅당 최신 버전 `20`개 |

## Go 하위 집합 명세

훅은 Go 표준 `go/parser`로 파싱하며 `package hook`을 선언해야 합니다. **일반적인 Go 전체를 지원하지는 않습니다**. 아래에 명시된 구문, 필드, 가상 표준 라이브러리 함수만 지원합니다.

### 진입점

- 요청 단계(`phase: "request"`):
  ```go
  package hook
  func OnRequest(req *Request) error
  ```
- 응답 단계(`phase: "response"`):
  ```go
  package hook
  func OnResponse(req *Request, resp *Response) error
  ```
  `OnResponse`에서 `req`에는 대상에 전송된 요청의 격리된 복사본이 들어 있습니다. 필드 할당(`req.Method`, `req.Path`, `req.RawQuery`, `req.Body`, `req.Headers`)과 변경 메서드(`req.SetHeader`, `req.AddHeader`, `req.DelHeader`)는 `forbidden_mutation`으로 실패합니다. 반면 직접적인 맵·슬라이스 요소 쓰기(`req.Headers[k] = ...`, `delete(req.Headers, k)`, `req.Body[0] = ...` 등)는 VM 복사본만 변경하며, 실제 교환이나 추적에는 영향을 주지 않고 폐기됩니다.

### 허용되는 구문

- 패키지 수준의 `import`, `const`(기본 리터럴 / bool / 단항 `-`), 보조 `func` 정의(리시버, `init()`, 패키지 수준 `var`, `type` 선언은 허용하지 않음).
- 문: `:=`, `=`, `+=`, `-=`, `++`, `--`, 지역 `var`, `if` / `else if` / `else`, `for`(C 스타일, 조건식만 있는 형태, 무한 `for {}`, **맵 키를 사전순으로 정렬하는** `for k, v := range ...`), `break`, `continue`, `return`.
- 식: 리터럴(`int`, `float`, `string`, `rune`, `bool`, `nil`), 단항 연산(`!`, `-`, `+`), 이항 연산(`+`, `-`, `*`, `/`, `%`, `==`, `!=`, `<`, `<=`, `>`, `>=`, `&&`, `||`), 인덱싱(`x[i]`, `m[k]`, comma-ok 형식의 `v, ok := m[k]`), 슬라이싱(`x[lo:hi]`), 복합 리터럴(`[]byte{...}`, `[]any{...}`, `map[string]any{...}`), 형 변환(`[]byte(s)`, `string(b)`, `int(x)`, `int64(x)`, `float64(x)`, `byte(x)`), 타입 단언(`string`, `bool`, `int`/`int64`, `float64`, `[]byte`, `[]any`, `map[string]any`에 대한 `v, ok := x.(T)`).
- 컬렉션: `[]byte`, `[]any`, `map[string]any`(`Headers`와 `url.ParseQuery`를 위한 `map[string][]string`도 포함).
- 허용되는 내장 함수: `len`, `cap`, `append`, `make`, `delete`, `string`, `int`, `int64`, `float64`, `byte`, `panic`.

### 금지된 구성 요소(검증 시 HTTP 400으로 거부)

- 금지된 임포트: `os`, `io`, `io/fs`, `net`, `net/http`, `os/exec`, `syscall`, `unsafe`, `reflect`, `time`, `math/rand`, `crypto/rand`, `fmt`, `sort` 또는 아래의 제한된 허용 목록에 없는 모든 패키지. 점(`.`) 임포트와 빈 식별자(`_`) 임포트도 금지합니다.
- 금지된 구문: `go`(고루틴), `chan` / `select`, `defer`, `goto`, `switch`, `func(...)` 익명 리터럴, `&`(주소 연산자), `init()`, 패키지 수준 `var`, 사용자 정의 `type` / 메서드.
- 금지된 내장 함수: `recover`, `print`, `println`, `close`, `complex`, `real`, `imag`, `new`.

### `Request`와 `Response` API

| 타입 | 필드 / 메서드 | 접근 | 참고 |
|---|---|---|---|
| `*Request` | `Scheme`, `Host`, `Port` (`string`) | **읽기 전용** | 할당을 시도하면 원자적으로 실패합니다(`forbidden_mutation`) |
| `*Request` | `Method`, `Path`, `RawQuery` (`string`) | 읽기/쓰기(`OnRequest`), 읽기 전용(`OnResponse`) | `CONNECT`는 거부됩니다. `Path`는 `/`로 시작해야 합니다 |
| `*Request` | `Headers` (`map[string][]string`) | 읽기/쓰기(`OnRequest`), 읽기 전용(`OnResponse`) | 금지된 헤더(`Host`, `Content-Length`, `Transfer-Encoding`, `Connection`, `Keep-Alive`, `TE`, `Trailer`, `Expect`, `Upgrade`, `Proxy-*`, `X-ARTEX-Replay-Nonce`)와 CRLF/NUL 값은 원자적으로 거부됩니다 |
| `*Request` | `Body` (`[]byte`) | 읽기/쓰기(`OnRequest`), 읽기 전용(`OnResponse`) | 최대 1 MiB입니다. 변경하면 `Content-Length`, `ETag`, `Content-MD5`, `Content-Encoding`을 제거합니다 |
| `*Request` / `*Response` | `GetHeader(name) string`, `SetHeader(name, val)`, `AddHeader(name, val)`, `DelHeader(name)` | 메서드 | 헤더 키를 표준 형식으로 정규화합니다 |
| `*Response` | `Status` (`int`) | 읽기/쓰기(`OnResponse`) | `204`와 `304`를 제외한 `200..599`여야 합니다 |
| `*Response` | `Headers` (`map[string][]string`), `Body` (`[]byte`) | 읽기/쓰기(`OnResponse`) | 동일한 헤더 및 1 MiB 본문 제약 조건이 적용됩니다 |

### 허용되는 가상 표준 라이브러리 패키지와 함수

- `strings`: `Contains`, `HasPrefix`, `HasSuffix`, `Index`, `TrimPrefix`, `TrimSuffix`, `ToLower`, `ToUpper`, `TrimSpace`, `ReplaceAll`, `Split`(문자열로 이루어진 `[]any`를 반환), `Join`, `Repeat`.
- `bytes`: `Contains`, `HasPrefix`, `HasSuffix`, `Equal`, `Index`, `TrimSpace`, `ToLower`, `ToUpper`, `ReplaceAll`, `Repeat`.
- `encoding/json`: `Decode(b []byte) (any, error)`, `Marshal(v any) ([]byte, error)`(객체 키를 항상 같은 순서로 정렬합니다).
- `encoding/base64`: `EncodeToString`, `DecodeString`, `URLEncodeToString`, `URLDecodeString`.
- `encoding/hex`: `EncodeToString`, `DecodeString`.
- `net/url`: `QueryEscape`, `QueryUnescape`, `ParseQuery`, `EncodeQuery`.
- `regexp`: `MatchString`, `FindString`, `ReplaceAllString`(RE2, 패턴 길이 ≤ 1 KiB).
- `crypto/sha256`: `Sum256`, `Sum256Hex`.
- `crypto/hmac`: `SHA256(key, data)`, `SHA256Hex(key, data)`.
- `strconv`: `Atoi`, `Itoa`, `ParseBool`, `FormatBool`.
- `errors`: `New`.

## 관리자 API와 SQLite 추적 기록

모든 경로에 관리자 토큰이 필요합니다.

| 경로 | 동작 |
|---|---|
| `GET /api/traffic/hooks` | 훅을 실행 순서(`priority ASC, id ASC`)대로 나열하며 `version`, `load_error`, `last_error`, `enabled_by_env`를 포함합니다. |
| `POST /api/traffic/hooks` | AST와 매처를 검증하고(오류 시 400), 비활성화된 훅(`version: 1`)을 생성합니다. |
| `PUT /api/traffic/hooks/{id}` | 훅을 검증하고 업데이트하며, `version`을 증가시키고 `traffic_tamper_hook_versions`에 기록을 추가합니다. |
| `DELETE /api/traffic/hooks/{id}` | 훅을 삭제하고 해당 버전 기록도 연쇄 삭제합니다. |
| `POST /api/traffic/hooks/{id}/toggle` | 본문은 `{"enabled": true|false}`입니다. |
| `GET /api/traffic/hooks/{id}/versions` | 저장된 리비전을 최신순으로 나열합니다. |
| `POST /api/traffic/hooks/{id}/rollback` | 본문은 `{"version": N}`입니다. 리비전 `N`을 복원하되, 새 버전 번호는 이전보다 크게 부여합니다. |
| `POST /api/traffic/hooks/dry-run` | 실제 트래픽에 영향을 주지 않고 저장된 훅(`hook_id`) 또는 인라인 훅(`phase`, `matchers`, `source`)을 모의 `request`/`response`에 실행합니다. |

SQLite에서 `exchange_rewrites`에는 `source_kind`(`'rule'` \| `'hook'`), `hook_id`, `hook_version`이 추가됩니다. 훅 추적 행은 간결한 메타데이터 JSON(`{"kind":"hook","id":...,"name":...,"version":...,"sha256":...}`)을 `rule_snapshot`에 저장하며(교환 건별 전체 소스는 저장하지 않습니다), `exchanges`/`exchange_bodies`에는 원본 클라이언트/대상 데이터를 보존합니다.
