> 이 문서는 [docs/ai-pr-review-technology.md](../ai-pr-review-technology.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# AI PR 리뷰: REA 분석과 ARTEX 통합 계획

상태: 조사 + 설계. 여기에는 참조 제품의 소스 코드, 프롬프트 또는 독점 자산을 재현하지 않았습니다. 이 분석은 REA로 관찰한 공개 클라이언트 번들, 체험 조직의 인증된 UI, 공급업체의 공개 문서와 마케팅 페이지를 바탕으로 합니다. 아래 필드명과 열거형 이름은 생성된 클라이언트 스키마에서 가져왔으며, 서버 코드를 복사한 것이 아니라 통신 및 데이터 모델의 증거입니다.

날짜: 2026-10-22
대상: 참조 웹 애플리케이션
사용 도구: REA 6.7.0 (`analyze-web-bundle`, `analyze-javascript-application`, `capture-web-screenshot`, `list-browser-targets`), CDP를 통한 Chrome 155, 공급업체의 공개 문서.

## 1. 요약

참조 제품의 PR 점검은 단일한 “LLM이 diff를 리뷰한다”는 프롬프트가 아닙니다. 클라이언트 데이터 모델에는 다음과 같이 구분되는 단계의 파이프라인이 드러납니다.

1. **웹훅으로 시작하고 정책에 따라 실행되는 PR 스캔** — PR/MR이 열리거나 업데이트되면 실행하며, 초안·포크·외부 기여자의 PR은 건너뜁니다. 변경 파일은 최대 500개로 제한하고 저장소 설정과 제외 규칙을 따릅니다.
2. **저장소 컨텍스트 구성** — 저장소 인덱싱(심볼, 호출 그래프, 토큰 수), 자동 생성된 위협 모델, 업로드된 컨텍스트 문서, 저장소 규칙을 사용합니다.
3. **후보 발견** — 정적 데이터 흐름·오염 전파 분석과 LLM 리뷰 에이전트를 사용합니다. 발견 사항에는 `taint_path`, `affected_code`, `affected_file`, `cwe_id`, `owasp_category`가 포함됩니다.
4. **검증** — 검증 에이전트가 `verified_claims` / `unverified_claims`를 생성하며, 선택적으로 샌드박스에서 동적 검증을 수행해 `dynamic_verdict`와 `dynamic_evidence`를 남길 수 있습니다.
5. **중복 제거 및 분류** — 지문·임베딩을 바탕으로 중복을 처리하고 `detection_count`를 기록하며, `true_positive`, `false_positive`, `accepted_risk`, `resolved` 같은 상태를 관리합니다.
6. **GitHub 결과 게시** — PR의 해당 코드에 댓글을 달고, 주석이 포함되거나 상태만 표시되는 검사 실행 결과를 게시합니다. `fail_on.severity`가 설정되어 있고 미해결·유효한 발견 사항이 그 기준에 해당할 때만 검사가 실패합니다.
7. **수정** — 에이전트가 악용 가능성을 검증하고, 최소한의 수정 사항을 작성하고, 테스트를 실행하고, 회귀 테스트를 추가한 뒤 PR을 엽니다. 이후 재검증을 통해 수정 상태를 `verified_fixed` 또는 `not_fixed`로 표시합니다.

ARTEX에 가장 가치 있는 추가 기능은 **PR 적격성 판단 및 diff 계층**, **코드 컨텍스트 인덱스와 오염 전파 후보**, **검증 단계**, **중복 제거·분류 수명 주기**, **검사 실행 결과 게시 기능**입니다. 자율 침투 테스트 그래프와 기존 발견 사항·재검증 기능은 중복 구현하지 않고 재사용할 수 있습니다.

### 1.1 플랫폼 배경

공급업체의 공개 홈페이지는 세 가지 제품을 소개합니다. PR 점검은 그중 첫 번째일 뿐이며, 나머지 두 제품도 발견 사항, 분류, 검증 모델을 공유하므로 중요합니다.

| 영역 | 제품 | 공개된 내용 |
| --- | --- | --- |
| 코드 보안 | PR 리뷰 | 모든 PR/MR을 리뷰하고 병합 전에 취약점을 검증하며, 해당 코드에 댓글을 달고 검사 결과를 게시합니다. 이 문서는 이 기능을 재구성합니다. |
| 제품 보안 | 화이트박스 침투 테스트 | 저장소 컨텍스트와 대상 URL 및 인증 지침에 따른 능동 테스트를 결합합니다. 무료 재검증 1회를 제공하며 동적 검증을 더 많이 사용합니다. |
| 조직 보안 | 지속적 레드팀 활동 | “지속적으로 활동하는 공격자를 시뮬레이션”합니다. 제품 영역으로 홍보하지만, 일정, 범위, 에이전트 또는 결과물을 설명하는 공개 기술 문서는 없습니다. |

홈페이지는 제품 전반에 적용되는 두 가지 순환 과정도 홍보합니다. 발견 사항을 검증하고 테스트를 거친 수정 사항을 준비하는 자동 분류·자동 수정, 그리고 분류 피드백을 바탕으로 개선되는 위협 모델입니다. 두 과정 모두 클라이언트 스키마 및 아래의 수정 워크플로와 일치하지만, 레드팀 활동의 내부 작동 방식은 공개 증거로 확인할 수 없습니다.

## 2. 증거와 확신 수준

| 증거 | 확인할 수 있는 내용 |
| --- | --- |
| 인증된 앱에 대한 REA `analyze_web_bundle`(스크립트 135개, 경로 64개), 증거 `ev_455acd3a8b10796167f2499ac63b1e131a63e48e9696065a8b6633c6f9a47b3b` | 경로 지도, 스크립트 목록, 인증된 앱의 기본 화면, 설정 및 화면 문구 |
| REA `analyze_javascript_application`(파일 127개, 발견 사항 6,877개), 증거 `ev_f0d14c017237436a907624c1d8f4db8b7a81ee9309cfa2eb9cead52f6e9dcf9b` | 정적 모듈 그래프와 엔드포인트·저장소 관련 관찰 결과 |
| `_nuxt/ba334sRx.js`에 있는 생성된 protobuf-es 파서·직렬화기 | 발견 사항, 스캔, PR 점검, 수정, 검증, 저장소 인덱싱에 대한 전체 클라이언트 측 통신 모델 |
| 공개 문서: `code-review/overview`, `code-review/config`, `code-review/rules`, `code-review/findings-feedback`, `platform/automations/remediation`, `white-box-pentest/overview`, `api-reference/scans/create-scan` | 실행 조건, 게이트 적용 방식, 리뷰 제한, 수정 단계, 스캔 요청 필드 |
| 인증된 UI의 화면 문구 | 빈 상태 문구, 설정, 분류·수정·재검증 작업, 인증 지침 처리 |
| 공급업체의 마케팅 홈페이지(영어/프랑스어) | 지속적 레드팀 활동을 포함한 세 가지 제품 영역, 제품 전반의 자동 분류·자동 수정 및 개선되는 위협 모델에 관한 주장. 레드팀 활동의 내부 작동 방식은 공개되지 않음 |

**입증됨:** 경로와 필드의 존재, 열거형과 상태 이름, 문서에 명시된 PR 점검·댓글·게이트 동작, 수정 단계, 파일 500개 제한, 설정·규칙 동작, 검증·동적 검증 필드.

**추론됨:** 정적 오염 전파 분석, LLM 프롬프트 처리, 검증의 정확한 순서와 구현 방식, 모든 PR 스캔에서 동적 테스트를 수행하는지 여부, 서버 측에서 사용하는 파싱·정적 분석 엔진.

**알 수 없음:** 서버 구현, 모델 제공업체, 프롬프트 문구, 규칙 엔진의 내부 구조, 내부 점수·순위 계산식, 지속적 레드팀 활동 파이프라인(일정, 범위, 에이전트 구성, 결과물). 클라이언트에는 공급업체 이름이 아닌 `Default` / `Legacy` 모델 세트와 비용·토큰 집계만 드러납니다.

## 3. PR 점검의 동작

### 3.1 실행 조건과 적격성

- GitHub에서는 GitHub App으로 연동합니다. GitLab/Bitbucket/Azure DevOps에도 이에 해당하는 흐름이 있습니다. PR/MR이 열리거나 업데이트되면 웹훅이 전달됩니다. UI에는 전달 상태 모델(`Webhooks delivering` / `failing` / `Webhook status unavailable`)이 표시됩니다.
- PR Review는 저장소별로 활성화합니다. 초안과 포크 또는 외부 기여자의 PR은 댓글 없이 건너뛸 수 있습니다. 그 밖의 이유로 건너뛸 때는 댓글이 활성화되어 있으면 PR에 이유를 게시합니다.
- 각 PR/MR 스캔은 **변경 파일 최대 500개**를 지원하며, 이보다 큰 PR은 건너뜁니다(공개 문서).
- 강제 리뷰 멘션 명령(예: PR 댓글에서 봇 멘션)을 사용하면 설정상 제외될 PR도 강제로 리뷰합니다.
- 점검 기록에는 `checkRunId`, `headSha`, `installationId`, `prNumber`, 저장소 소유자와 이름, PR 작성자 식별 정보, `prReviewReactionId`, 그리고 `pending / in_progress / completed / failed / cancelled / skipped` 상태 열거형이 포함됩니다.

### 3.2 설정과 게이트 조건

저장소 설정 파일은 PR이 자신의 규칙을 바꾸지 못하도록 **기본 브랜치**에서 읽습니다. 다음을 지원합니다.

- `exclude.{branches,labels,keywords,paths,authors}`와 `include.{branches,labels,...}`. 경로 제외는 변경된 파일이 **모두** 조건에 일치할 때만 적용됩니다.
- `fail_on.severity`: `critical | high | medium | low | info`. 이 값이 없으면 스캔이 완료될 때 검사는 통과 상태로 유지되고, 발견 사항은 댓글로만 남습니다. 값이 있으면 **열려 있거나 유효성이 확인된** 발견 사항의 심각도가 임계값 이상일 때 검사가 실패합니다.
- 범주별로 저장소 설정이 우선합니다. 설정하지 않은 범주는 조직 기본값을 상속하며, `[]`는 조직 기본값을 지웁니다.
- 잘못된 설정은 검사를 막지 않습니다. 누락되거나 형식이 잘못된 설정은 무시하고, 알 수 없는 키는 건너뛰며, 자료형이 맞지 않으면 파일 전체를 버립니다.

저장소 규칙 파일은 범위 설정과 별개입니다. 신뢰할 수 있는 서비스, 인가 패턴, 위험 영역, 범위가 지정된 제외 항목처럼 앱에 특화된 맥락을 제공해 오탐을 줄입니다.

트리아지 결과는 검사에 즉시 반영됩니다. 게이트 조건에 해당하는 발견 사항을 `false_positive` 또는 `accepted_risk`로 표시하면 검사가 통과할 수 있고, 다시 열면 검사가 다시 실패합니다. GitHub/GitLab의 피드백 명령에는 `!fp`, `!accepted_risk`, `!valid`, `!fixed`가 있습니다.

### 3.3 검토 결과

- 기본적으로 영향받는 코드에 인라인 댓글을 게시합니다.
- GitHub 검사 결과 모드는 `annotations` 또는 `status-only`입니다.
- 발견 사항은 PR 댓글로 게시합니다. 소스 관리 시스템의 댓글을 끄면 발견 사항은 플랫폼에 남고, 스캔과 검사 상태는 계속 업데이트됩니다.
- 공개 저장소에서는 diff 밖의 발견 사항에 포함된 민감한 세부 정보(제목, 설명, PoC, 파일 위치)를 숨깁니다. 변경된 코드의 인라인 발견 사항은 계속 보입니다.
- 스캔 기록은 `pr_number`, `pr_url`, `pr_lines_added`, `pr_lines_removed`, `scan_type`(`pr` 또는 `full`)을 추적합니다.

### 3.4 다른 제품 영역과의 관계

- **Whitebox pentest**는 동일한 발견 사항 및 검증 용어(`scan_type: full`, 대상 URL, 인증 지침, `dynamic_verdict`, `dynamic_evidence`, 재검증)를 사용합니다. PR 검사는 같은 플랫폼에서 지속적으로 실행되며 diff로 범위를 한정한 경로로 볼 수 있습니다.
- **Continuous red teaming**은 “지속적인 공격자를 시뮬레이션”한다고 홍보하지만, 공개 기술 문서는 없습니다. 발견 사항, 트리아지, 위협 모델에 관한 모델을 공유할 수는 있으나 확인되지 않았습니다. 구현할 때 스캐너나 일정 관리 모델이 같다고 가정해서는 안 됩니다.
- 공통 순환 과정은 발견 사항 -> 트리아지 피드백 -> 위협 모델 업데이트 -> 더 나은 검토/침투 테스트 신호입니다. 클라이언트에는 위협 모델의 타임스탬프와 트리아지 활동이 표시되지만, 업데이트 알고리즘은 공개되지 않습니다.

## 4. 재구성한 취약점 탐지 파이프라인

```mermaid
flowchart TB
  W["GitHub/GitLab webhook<br/>PR opened / updated"] --> E{"Eligibility<br/>draft? fork? excluded? >500 files?"}
  E -->|skip| SK["Check: skipped<br/>(reason in status)"]
  E -->|run| CTX["Assemble context<br/>diff @ head SHA + repo index<br/>+ threat model + rules.md + prior triage"]
  CTX --> SA["Static analysis<br/>symbols, call graph,<br/>taint/data-flow rules"]
  CTX --> LLM["LLM review agents<br/>changed hunks + repository context"]
  CTX --> DEP["Dependency verdicts<br/>known-malicious / OSV feeds"]
  SA --> CAND["Candidate findings<br/>file, code, taint path, CWE/OWASP"]
  LLM --> CAND
  DEP --> CAND
  CAND --> VAL["Validator agent<br/>verified/unverified claims"]
  VAL --> DYN{"requires verification<br/>and auth/target available?"}
  DYN -->|yes| DVER["Sandbox/browser verification<br/>confirmed / partial / not reproduced / blocked"]
  DYN -->|no| DEDUP
  DVER --> DEDUP["Dedup + fingerprint<br/>detection_count, duplicate_of, similarity"]
  DEDUP --> PUB["Publish<br/>inline comments + check run<br/>(annotations or status-only)"]
  PUB --> GATE{"fail_on severity<br/>and open/valid finding?"}
  GATE -->|yes| RED["Check: failure"]
  GATE -->|no| GREEN["Check: success"]
  PUB --> TRIAGE["Triage / feedback<br/>!valid !fp !accepted_risk !fixed"]
  TRIAGE --> PUB
  TRIAGE --> FIX["Remediation agent<br/>validate → minimal fix → tests → PR"]
  FIX --> RETEST["Retest<br/>verified_fixed / not_fixed"]
```

### 4.1 맥락 구성

스캔 기록과 클라이언트 모델에는 `symbol_count`, `total_repo_tokens`, `unsupported_languages`, `commit_sha`, `from_cache`, 예상 비용, 제공자/상태 필드를 포함한 저장소 인덱싱 정보가 나타납니다. 스캔의 호출 그래프를 별도로 다운로드하는 기능도 있습니다. 저장소에서 PR을 처음 검토할 때(또는 맥락 문서를 업로드할 때) 위협 모델이 자동 생성되며, 여러 저장소에 걸쳐 애플리케이션 수준에서 종합할 수도 있습니다. 검토에는 저장소 규칙 파일과 이전 트리아지 피드백도 사용됩니다.

추정되는 목적은 검토자에게 저장소 원문 전체 대신 변경된 코드의 간결한 의미 기반 인덱스와 도달 가능성에 관한 맥락(호출 그래프, 위협 모델)을 제공하는 것입니다.

### 4.2 정적 분석을 통한 후보 발견

발견 사항 스키마는 데이터 흐름 분석이 사용된다는 가장 강력한 증거입니다.

- `affected_file`, `affected_code`
- `taint_path`(순서가 있는 모음)
- `cwe_id`, `owasp_category`
- `category`, `title`, `description`, `recommendation`
- `proof_of_concept`
- `scan_pr_number`, `scan_pr_url`, `scan_type`

`taint_path`와 다운로드 가능한 호출 그래프는 단순한 패턴 매칭을 넘어 출발점에서 도착점까지 데이터 흐름을 추적한다는 것을 시사합니다. 정확한 규칙 엔진은 공개되지 않았습니다. 후보는 내장 규칙, 저장소 규칙, LLM 검토에서 나올 수 있습니다.

### 4.3 LLM 검토와 검증

클라이언트 문자열과 스키마에는 다음이 나타납니다.

- "Review agent", "Agents", "Delegating to subagent", "Delegated to subagent".
- "Starting validation agent...", "View validation activity", "Validated during triage".
- 검증 객체: `verified_claims`, `unverified_claims`, `evidence_summary`, `validation_output`, `blocker_detail`.
- `conclusion`, `riskRating`, `riskRationale`, `narrativeMarkdown`, `nextSteps`, `severityCounts`, `model`이 포함된 검토 요약.

가장 신중한 재구성은 2단계 설계입니다. **검토자**가 diff와 저장소 맥락을 바탕으로 발견 사항을 제안하고, **검증자**가 코드와 증거를 대조해 각 주장을 반증하거나 확인하려고 시도합니다. 검증된 주장만 게이트 조건에 적용될 수 있습니다.

### 4.4 선택적 동적 검증

스캔 모델에는 `requires_verification`, `has_auth_instructions`, `auth_verification_status`, `auth_verification_failure_reason`가 있습니다. 발견 사항에는 `dynamic_verdict` (`confirmed`, `partially_confirmed`, `not_reproduced`, `blocked`)와 `dynamic_evidence`가 포함됩니다. UI 문구는 인증 지침이 테스트를 위해 AI 에이전트와 공유된다고 알리고 테스트 환경 사용을 권장합니다.

이는 샌드박스/브라우저 검증 단계입니다. 선택 사항이며 화이트박스 침투 테스트에서 더 중요하게 다루지만, PR 스캔 스키마에서도 지원합니다.

### 4.5 중복 제거와 분류

발견 사항 기록에는 `detection_count`, `duplicate_of`, `first_seen_at`, `last_seen_at`, `first_seen_scan_id`, `state`, `verification_status`, `latest_state_change`가 포함됩니다. 한 변형에는 `embedding`과 `similarity`도 있어 의미 기반 중복 판별을 나타냅니다. 상태는 다음과 같습니다.

- 발견 사항 상태: `open`, `true_positive`, `false_positive`, `accepted_risk`, `resolved`, `closed`.
- 분류 검증: `pending`, `approved`, `rejected`.
- 동적 판정: `confirmed`, `partially_confirmed`, `not_reproduced`, `blocked`.

### 4.6 수정

수정 문서와 수정 스키마의 절차는 일치합니다.

1. 발견 사항을 검증합니다. 악용 가능성을 테스트하고, 도달할 수 없거나 안전하다면 패치하는 대신 `false_positive`로 표시합니다.
2. 올바른 최소한의 수정을 적용합니다.
3. 저장소의 테스트 모음을 실행하고 관련 회귀 테스트를 추가한 뒤 수정을 검증합니다.
4. 수정 브랜치에 커밋하고 PR/MR을 엽니다.

수정 기록: `base_commit_sha`, `unified_diff`, `commit_message`, `pr_title`, `pr_body`, `reason`, `summary`, `cost_usd`, `task_id_cli`, 검증 정보 `{notes, reproduced, regression_test_added, test_command, test_output}`. 수정 상태: `dispatched`, `pr_created`, `no_fix`, `false_positive`, `failed`, `stopped_cap_exceeded`, `pr_closed`. 검증 상태: `not_requested`, `pending`, `verified_fixed`, `not_fixed`.

## 5. ARTEX에 반영할 만한 데이터 모델

다음은 클라이언트 필드 이름이며 서버 스키마는 아닙니다. 그래도 참고할 만한 목표 모델입니다.

| 개념 | 주요 필드 |
| --- | --- |
| PR 검사 작업 | `checkRunId`, `headSha`, `installationId`, `prNumber`, `repositoryOwner`, `repositoryName`, `pr_author_login`, `prReviewReactionId`, `status` |
| 스캔 | `scan_type` (`pr`/`full`), `pr_number`, `pr_url`, `branch`, `commit`, `current_step`, `display_status`, `model` (`default`/`legacy`), `requires_verification`, `has_auth_instructions`, `triage_enabled`, `findings_summary`, `credits_used`, `pr_lines_added/removed` |
| 발견 사항 | `affected_file`, `affected_code`, `taint_path[]`, `cwe_id`, `owasp_category`, `severity`, `category`, `title`, `description`, `recommendation`, `proof_of_concept`, `detection_count`, `duplicate_of`, `state`, `verification_status`, `dynamic_verdict`, `dynamic_evidence`, `scan_pr_number/url`, `first_seen_at`, `last_seen_at`, `resolved_at` |
| 검증 | `verified_claims[]`, `unverified_claims[]`, `evidence_summary`, `validation_output`, `blocker_detail` |
| 리뷰 요약 | `conclusion`, `riskRating`, `riskRationale`, `narrativeMarkdown`, `nextSteps`, `severityCounts`, `model` |
| 저장소 인덱싱 | `symbol_count`, `total_repo_tokens`, `unsupported_languages[]`, `provider`, `from_cache`, `commit_sha`, 예상 비용의 상한과 하한 |
| 수정 | `fix{base_commit_sha, unified_diff}`, `pr_title`, `pr_body`, `commit_message`, `status`, `verification{reproduced, regression_test_added, test_command, test_output, notes}` |

관찰된 스캔 상태 값: `pending`, `running`, `completed`, `failed`, `stopped`, `cancelled`, `skipped`, `pending_verification`, `pending_triage`, `draft`, `estimating`, `estimated`.

## 6. 검사의 통과·실패 결정 방식

검사는 기본적으로 **권고용**입니다. 완료된 스캔은 성공으로 표시되며 발견 사항이 있어도 차단하지 않습니다. `fail_on.severity`를 설정하면 게이트가 적용됩니다. 열린 상태이거나 유효하다고 확인된 발견 사항만 집계합니다. 분류 결과가 나오면 검사를 즉시 다시 계산하며, 설정은 기본 브랜치에서 읽습니다.

ARTEX의 검사 러너는 다음을 분리해야 합니다.

- **스캔 결과**(완료/실패/취소/건너뜀)와
- **게이트 결과**(정책과 현재 발견 사항의 처리 상태에 따른 성공/실패).

둘을 독립적으로 유지하면 스캐너가 비정상 종료됐다는 이유로 검사를 실패 처리하거나, 플랫폼에서 발견 사항을 기각한 뒤 다시 계산하지 않았는데도 통과 처리하는 흔한 실수를 피할 수 있습니다.

## 7. ARTEX 통합 설계안

현재 ARTEX는 Go 백엔드, Next.js UI, PostgreSQL, 이중 그래프(자산 + 탐색), 플래너/워커 에이전트, 트래픽 프록시, 발견 사항, 재검증 기능을 갖춘 자율 침투 테스트 시스템입니다. GitHub PR 리뷰 하위 시스템은 **없습니다**. 다음 설계는 ARTEX를 첫날부터 완전한 정적 분석 플랫폼으로 만들지 않으면서 이 기능을 추가합니다.

### 7.1 설계 원칙

- 발견 사항, 재검증, 알림을 재사용하고 별도의 취약점 모델을 만들지 않습니다.
- 저장소 콘텐츠와 PR 텍스트를 신뢰할 수 없는 입력으로 취급합니다(프롬프트 인젝션, 비밀 정보).
- 결정적 게이트(적격성, 설정, fail_on)와 확률적 탐지(LLM/정적 분석 후보)를 분리합니다.
- `(repository, head_sha)`를 기준으로 모든 스캔에 멱등성을 보장합니다.
- 검사는 기본적으로 권고용으로 유지하고, 게이트 적용은 명시적 정책으로 정합니다.
- 신뢰할 수 없는 저장소 코드를 호스트에서 실행하지 않습니다. 동적 검증은 기존 샌드박스/프록시 경계 안에서 실행합니다.

### 7.2 제안하는 패키지 구조

```
codereview/
  webhook.go      GitHub/GitLab webhook verification and event normalization
  model.go        Scan, CheckRun, PullRequest, Finding, FixRun, enums
  diff.go         unified-diff parsing, hunk→file mapping, 500-file cap
  config.go       .artex/config.yaml (repository policy)
  index.go        repository snapshot + symbol/call-graph index
  rules.go        .artex/rules.md, org/repo rules, path/author/label filters
  analyze.go      deterministic rules + taint candidate extraction
  review.go       LLM reviewer agent (diff + context)
  validate.go     validator agent (claims, reachability, false-positive checks)
  dynamic.go      optional verification through ARTEX target/traffic tooling
  dedup.go        fingerprints + embeddings + duplicate_of
  publish.go      GitHub check run + inline annotations/comments
  fix.go          remediation run and fix-PR creation
  retest.go       post-fix verification and state transitions
```

각 패키지는 전역 상태 대신 인터페이스를 제공해야 합니다. 그래야 파이프라인을 기존 엔진이나 별도 워커에서 실행할 수 있습니다.

### 7.3 저장

`findings`에 여러 용도를 몰아넣는 대신 작은 코드 리뷰 스키마를 추가합니다.

- `cr_repositories`: 제공자, 설치 ID, 소유자/이름, 활성화 여부, 기본 브랜치, 설정 해시, 인덱스 상태.
- `cr_pull_requests`: 저장소 ID, 번호, head SHA, base SHA, 작성자, 초안/포크 플래그, 상태, `check_run_id`, `check_conclusion`, `check_output_mode`, `last_event_at`.
- `cr_scans`: PR ID, head SHA, 상태, 현재 단계, 모델 집합, 토큰/비용 카운터, 시작/종료 시각, 오류.
- `cr_findings`: 스캔 ID, 지문, 파일, 줄 범위, 오염 경로 JSONB, CWE, OWASP, 심각도, 제목, 설명, 권고 사항, PoC, 탐지 횟수, duplicate_of, 상태, 검증 상태, 동적 판정/증거, resolved_at.
- `cr_fix_runs`: 발견 사항 ID, 상태, 기준 커밋, 통합 diff, 테스트 명령/출력, 재현/회귀 플래그, PR URL, 비용.
- `cr_feedback`: 발견 사항 ID, 행위자, 명령/상태, 이유, created_at, 체크 recomputed_at.

또는 `findings`에 null을 허용하는 `source`, `file`, `line`, `fingerprint`, `cwe`, `owasp`, `taint_path`를 추가할 수 있습니다. 하지만 별도 테이블을 쓰면 침투 테스트의 발견 사항과 코드의 발견 사항을 명확히 구분할 수 있고, 기존 API 계약도 바꾸지 않아도 됩니다.

### 7.4 API 구성

- `POST /api/webhooks/github` — `X-Hub-Signature-256`을 검증하고, `pull_request` 이벤트를 정규화해 큐에 넣습니다.
- `POST /api/codereview/pull-requests/{id}/review` — 리뷰를 강제로 시작합니다(PR 댓글에서 봇을 멘션하는 것과 동일).
- `GET /api/codereview/pull-requests/{id}` — 상태, 체크, 발견 사항을 조회합니다.
- `GET /api/codereview/findings` — 저장소, PR, 심각도, 상태, CWE/OWASP로 필터링합니다.
- `PATCH /api/codereview/findings/{id}` — 분류 상태, 심각도, 이유를 변경하고 체크를 다시 계산합니다.
- `POST /api/codereview/findings/{id}/fix` — 수정 작업을 시작합니다(멱등).
- `POST /api/codereview/findings/{id}/retest` — 수정 후 재검증합니다.
- `GET /api/codereview/repos/{id}/index` — 인덱스 통계와 지원하지 않는 언어를 조회합니다.

ARTEX의 서버 라우트는 Go 1.22+의 `mux.HandleFunc("METHOD /path/{id}", ...)`를 사용합니다. 이 방식을 따릅니다.

### 7.5 PR 생명주기

1. 웹훅 서명을 검증하고, 전달 ID를 이용해 재전송된 요청을 거부합니다.
2. `(repo, number)`를 기준으로 `cr_pull_requests`를 삽입하거나 갱신합니다. 이미 스캔한 `head_sha`의 이벤트는 무시합니다.
3. **기준/기본 브랜치**에서 설정을 불러옵니다. 포함/제외 조건을 평가하고, 초안·포크·외부 기여자는 건너뛰며, 변경 파일 수 상한을 적용합니다.
4. 상태가 `pending`인 `cr_scan`을 만듭니다. 고정된 `details_url`을 사용해 체크를 `in_progress`로 설정합니다.
5. diff와 기준/head 메타데이터를 가져옵니다. 헝크를 파싱하고 발견 사항을 변경된 줄 범위에 매핑합니다.
6. 저장소 인덱스를 구축하거나 갱신합니다(커밋별 증분 처리, `(repo, commit)` 기준 캐시).
7. 결정적 규칙과 오염 경로 추출을 실행한 뒤 LLM 리뷰어를 실행합니다. 지문을 기준으로 후보를 병합합니다.
8. 각 후보를 검증합니다. 도달할 수 없거나 잘못된 후보는 제외하고, 선택적으로 동적 검증을 실행합니다.
9. 중복을 제거하고 표시용 ID를 부여한 뒤 발견 사항을 저장합니다.
10. 공개 저장소의 정보 가림 규칙을 지키며 인라인 댓글을 게시하고, 체크 실행을 게시합니다(`annotations` 또는 `status-only`).
11. 정책과 유효한 미해결 발견 사항을 바탕으로 게이트 결과를 계산하고, 체크를 `completed`로 전환합니다.
12. 발견 사항을 분류할 때 게이트를 다시 계산하고, 선택적으로 오래된 댓글을 삭제하거나 수정합니다.
13. `!fixed` 또는 새 커밋이 있으면 재검증을 예약합니다. `verified_fixed`가 되면 `resolved`로 표시합니다.

### 7.6 에이전트 역할과 프롬프트

- **리뷰어** (`codereview/review.go`): 입력 = 변경된 헝크 + 파일 요약 + 호출 그래프의 인접 영역 + 위협 모델 + 규칙. 출력 = 파일/줄, 범주, 심각도, 추정 CWE/OWASP, 증거, 제안하는 오염 경로가 포함된 발견 사항 후보.
- **검증자** (`codereview/validate.go`): 입력 = 후보 + 주변 코드 + 도달 가능성 정보 + 이전 피드백. 출력 = `verified_claims`, `unverified_claims`, `evidence_summary`, `validation_output`, `blocker_detail`, 최종 처리 방안 제안. 검증자는 "악용할 수 없음"이라고 판단하고 발견 사항을 제외할 수 있어야 합니다.
- **수정자** (`codereview/fix.go`): 입력 = 검증된 발견 사항 + 저장소 스냅샷. 출력 = 최소한의 통합 diff, 커밋 메시지, PR 제목/본문, 테스트 명령, 검증 메모.
- **재검증자** (`codereview/retest.go`): 수정된 커밋에서 재현 절차나 관련 테스트를 다시 실행하고 `verified_fixed` 또는 `not_fixed`를 출력합니다.

제공자 선택, 실행별 토큰 예산, 재시도, 사용량 기록에는 ARTEX의 기존 `llmpool`을 사용합니다. 참조 제품의 `LLM calls` / `Tokens (in/out)` 표시 수준에 맞춰 스캔별 모델/제공자 메타데이터와 비용을 저장합니다.

### 7.7 Go 코드베이스의 정적 분석

실용적인 첫 단계는 다음과 같습니다.

- 지원하는 언어에 **Tree-sitter** 파서를 사용하고 심벌, import, 호출 연결을 저장합니다.
- 정의와 참조를 바탕으로 **호출 그래프**를 만듭니다(먼저 저장소 내부부터 처리하고, 해결되지 않은 동적 디스패치는 unknown으로 표시합니다).
- 흔한 출처와 싱크(HTTP 핸들러, SQL, 템플릿 렌더링, 명령 실행, 파일 경로, 역직렬화)에 **오염 분석 규칙**을 적용하고, 정화 함수를 명시합니다.
- `.artex/rules.md`와 저장소 설정에서 **사용자 정의 규칙**을 가져옵니다. 경로/레이블/작성자 기준 제외를 허용합니다.
- **의존성 판정**: 선택적으로 OSV/보안 권고를 조회하고 악성으로 알려진 패키지 피드를 확인하며, 결과를 별도의 발견 사항 범주로 표시합니다.

호출 그래프가 부분적일 때 프로그램 전체의 도달 가능성을 확인했다고 주장하지 않습니다. 해결되지 않은 연결은 `unknown`으로 기록합니다. 이는 참조 제품의 `unsupported_languages`와 호출 그래프의 한계를 반영합니다.

### 7.8 체크 게시자

- GitHub Checks API를 사용하며 `name`, `head_sha`, `status`, `conclusion`, `output.title`, `output.summary`와 어노테이션(파일, start_line, end_line, annotation_level, message)을 설정합니다.
- `status-only` 모드에서는 어노테이션을 생략하고 요약과 체크 상태만 보고합니다.
- `fail_on.severity`를 게이트에 매핑합니다. 심각도 순서는 `critical > high > medium > low > info`입니다.
- 건너뛸 때 댓글이 활성화되어 있으면 이유와 함께 `conclusion: skipped`를 게시합니다.
- 공개 저장소에서는 diff 밖에 있는 발견 사항의 제목/설명/PoC/파일 위치를 가립니다. 변경된 줄의 인라인 발견 사항은 계속 표시합니다.
- 스캔 완료 시뿐 아니라 발견 사항을 분류할 때도 체크를 다시 계산합니다.

### 7.9 수정 및 재검증

- 검증된 발견 사항만 수정 대상이 됩니다.
- 전용 브랜치를 만들고, 기본적으로 PR의 head에는 푸시하지 않습니다.
- 샌드박스에서 저장소의 기존 테스트 명령을 실행합니다. 저장소에 명확한 테스트 관례가 있을 때만 회귀 테스트를 추가합니다.
- 통합 diff, 테스트 명령/출력, 재현 결과를 저장합니다. 발견 사항과 증거로 연결되는 본문을 넣어 PR/MR을 엽니다.
- 실행 도중 원본 PR이 병합되면 수정 대상을 기본 브랜치로 변경합니다(공급업체가 문서화한 동작).
- 재검증에서는 재현 절차/테스트를 다시 실행합니다. `verified_fixed`이면 발견 사항을 해결됨으로 표시하고, `not_fixed`이면 증거와 함께 열린 상태로 둡니다.

### 7.10 보안, 비용, 제한 사항

- **프롬프트 인젝션**: 저장소 파일, PR 설명, 규칙은 신뢰할 수 없습니다. 시스템 지침을 덮어쓰게 해서는 안 됩니다. 모델에 보내기 전에 비밀 정보를 제거합니다.
- **코드 실행**: 검증은 ARTEX의 기존 샌드박스/프록시 경계 안에서 실행합니다. 서버 호스트에서 저장소 코드를 실행하지 않습니다.
- **공개 저장소**: 댓글을 게시하기 전에 민감 정보를 가립니다. 공개 댓글은 취약점을 유출할 수 있습니다.
- **멱등성**: `(repo, head_sha)`가 스캔 키입니다. 분류 명령은 발견 사항과 상태를 기준으로 멱등성을 보장합니다.
- **비용 관리**: PR별 토큰 및 크레딧 예산을 적용합니다. 예산이 소진되면 부분적으로 스캔하고 오해를 부르는 검사 결과를 게시하는 대신 `skipped`로 처리합니다.
- **설정 신뢰**: `.artex/config.yaml`은 PR의 최신 커밋이 아닌 기본 브랜치에서 읽습니다. 잘못된 설정은 차단하지 않고 통과시킵니다.
- **감사**: 검사 결론, 정책 임계값, 발견 사항의 처리 결과, 재계산 시각을 저장합니다.

### 7.11 ARTEX 재사용 구성도

| ARTEX 구성 요소 | 재사용 방식 |
| --- | --- |
| `db/findings.go`, `findings` 테이블 | 상태 용어, 목록, 그룹화, 알림에 사용합니다. 기존 구조를 확장하거나 `cr_findings`에 같은 구조를 구현합니다. |
| `db/finding_retests.go`, `agent/retester.go` | 재검증 절차와 `reproduced`/`fixed`/`inconclusive` 판정에 사용합니다. |
| `server/finding_workflow.go` | 에이전트가 발견 사항을 업데이트할 수 있도록 도구를 연결합니다. |
| `llmpool`, `agent/provider.go` | 모델 선택, 재시도, 할당량, 토큰 집계에 사용합니다. |
| `traffic/`, `intercept/` | 동적 검증 증거와 HTTP 재현에 사용합니다. |
| `notify/` | 게이트에 걸린 새 발견 사항에 대한 Slack/이메일 알림에 사용합니다. |
| `guard/` | 도구 승인과 실행 경계에 사용합니다. |
| `web/` | 새 Code Review 페이지와 PR 상세 화면에 사용합니다. |

### 7.12 단계별 제공

**0단계 — 수집 및 게시(탐지 없음).**
GitHub App/웹훅, 저장소 설정, 검사 대상 판별, diff 파싱, `skipped`/`in_progress`/`completed` 상태의 검사 실행, 최신 커밋 SHA 기준 멱등성을 구현합니다. 인수 기준: 발견 사항이 없는 PR은 녹색 검사를 받습니다. 제외된 PR은 사유와 함께 `skipped`로 표시됩니다. 중복 웹훅은 두 번째 스캔을 만들지 않습니다.

**1단계 — 결정적 규칙과 댓글.**
Tree-sitter 인덱스, 소규모 오염 추적 규칙 모음, 코드 줄에 연결된 주석, `fail_on` 게이트, 분류 결과 재계산을 구현합니다. 인수 기준: 취약점을 심어 둔 핸들러가 올바른 파일과 줄에서 표시됩니다. `false_positive`로 분류하면 검사가 녹색으로 바뀝니다. `fail_on: critical` 정책은 critical/high에만 실패합니다.

**2단계 — LLM 검토 에이전트와 검증기.**
검토 에이전트가 후보를 제안하고 검증기가 검증된 주장과 미검증 주장을 구분합니다. 지문으로 병합하고 비용과 토큰을 집계합니다. 인수 기준: 잘못된 후보를 검증기가 제외합니다. 스캔은 녹색을 유지합니다. 스캔별 토큰 사용량이 기록됩니다.

**3단계 — 중복 제거, 피드백, 운영.**
임베딩/지문 기반 중복 제거, `detection_count`, 중복 링크, 피드백 명령(`!fp`, `!valid`, `!accepted_risk`, `!fixed`), Slack 알림, 대시보드를 구현합니다. 인수 기준: 여러 커밋에 걸쳐 같은 발견 사항이 중복 제거됩니다. 피드백은 재스캔 후에도 유지됩니다. 대시보드에 수정률과 제외율이 표시됩니다.

**4단계 — 수정 및 재검증.**
수정 에이전트, 통합 diff, 테스트 실행, 수정 PR, 재검증을 구현합니다. 인수 기준: 검증된 발견 사항에 대해 회귀 테스트가 포함된 PR이 생성됩니다. 재검증에서 `verified_fixed`로 표시됩니다. 수정에 실패하면 테스트 출력과 함께 발견 사항이 열린 상태로 유지됩니다.

**5단계 — 동적 검증.**
대상 URL과 인증 지침, 브라우저 검증, 동적 판정과 증거, 공개 저장소의 민감 정보 가리기를 구현합니다. 인수 기준: 표시된 SSRF/SQLi 후보를 샌드박스 대상에서 확인하거나 반박합니다. 증거가 첨부됩니다. 비밀 정보가 댓글에 유출되지 않습니다.

### 7.13 "PR 검사가 작동한다"의 인수 기준

- 웹훅을 받은 뒤 정해진 시간 안에 검사가 시작되며, 재시도는 멱등성을 보장합니다.
- 검사는 기본적으로 권고 수준이며, `fail_on`만 차단 조건입니다.
- 발견 사항은 실제 변경된 줄에 연결되고 파일, 심각도, 범주, 증거를 포함합니다.
- 플랫폼에 방문하지 않고 GitHub에서 오탐을 기각할 수 있으며, 검사 결과가 업데이트됩니다.
- 공개 댓글은 diff 밖의 발견 사항에 대한 PoC나 비밀 정보를 공개하지 않습니다.
- 모든 스캔은 사용한 모델, 토큰/비용, 커밋, 정책을 기록합니다.
- 어떤 저장소 코드도 샌드박스 밖에서 실행되지 않습니다.
- 모든 상태 전환을 확인하고 감사할 수 있습니다.

## 8. 대응 관계: 참조 동작 → ARTEX 구현

| 참조 동작 | ARTEX 구현 |
| --- | --- |
| GitHub App 웹훅 + 검사 실행 | 새 `codereview/webhook.go` + `publish.go`. GitHub App 설치 정보를 `cr_repositories`에 저장합니다. |
| 저장소 인덱싱 + 호출 그래프 | `codereview/index.go`. Tree-sitter 심볼과 호출 관계를 `cr_symbols`/`cr_call_edges`에 저장합니다. |
| 위협 모델 + 규칙 | ARTEX 컨텍스트 문서/작업 컨텍스트를 재사용하고 `.artex/rules.md` 로더를 추가합니다. |
| 오염 추적 발견 사항 | `codereview/analyze.go`의 오염 추적 규칙을 사용하고 `taint_path`를 JSONB로 저장합니다. |
| 검토/검증 에이전트 | `codereview/review.go` + `validate.go`. `llmpool`을 재사용합니다. |
| 동적 검증 | `codereview/dynamic.go`. `traffic`/intercept와 샌드박스를 재사용합니다. |
| 분류 상태 머신 | 기존 `findings` 상태 용어를 재사용하거나 같은 상태를 가진 `cr_findings`를 사용합니다. |
| 수정 | `codereview/fix.go`. 브랜치/PR을 생성하고 샌드박스에서 테스트를 실행합니다. |
| 재검증 | `finding_retests` 패턴을 재사용하고 `verified_fixed`/`not_fixed`를 추가합니다. |
| Slack 알림 | `notify`를 재사용합니다. |

## 9. 열린 질문

- 참조 제품은 서버 측에서 어떤 정적 분석 엔진을 사용합니까? 클라이언트에서 오염 추적/호출 그래프 데이터는 확인되지만 엔진은 확인되지 않습니다.
- PR 스캔에는 항상 LLM 검토가 포함됩니까, 아니면 정적 분석 후보가 있을 때만 포함됩니까? 모델 및 에이전트 필드를 보면 LLM 검토가 일반적인 절차로 보입니다.
- 저장소 임베딩은 어떻게 저장하고 갱신합니까? 발견 사항의 한 형태에 `embedding`/`similarity`가 있지만 인덱스 내부 구조는 알려지지 않았습니다.
- PR 위험도의 정확한 순위/점수 산정 공식은 무엇입니까? `riskRating`, `severityCounts`, 검토 서술만 노출됩니다.
- 동적 검증은 고객 앱에 어떻게 인증합니까? `auth_instructions`(최대 2,000자)와 `auth_verification_status`는 노출되지만 브라우저 자동화 방식은 노출되지 않습니다.
- `Default`/`Legacy` 뒤에서 사용하는 모델 제공업체는 어디입니까? 클라이언트 번들에는 없습니다.
- 지속적인 레드팀 점검은 어떻게 실행 일정을 정하고 범위를 선택하며 발견 사항을 분류 절차로 넘깁니까? 홈페이지에서는 이를 홍보하지만 공개 문서나 클라이언트 화면에는 설명이 없습니다.

## 10. 출처

- REA 증거: `ev_455acd3a8b10796167f2499ac63b1e131a63e48e9696065a8b6633c6f9a47b3b` (인증된 번들), `ev_f0d14c017237436a907624c1d8f4db8b7a81ee9309cfa2eb9cead52f6e9dcf9b` (정적 앱 그래프), `ev_bb2c67fec41a43f211b557d91c9aff64e11b349cf641ca34ebbcc624a81d2d99` (대시보드 스크린샷).
- 공급업체 문서: `code-review/overview`, `/code-review/config`, `/code-review/rules`, `/code-review/findings-feedback`, `/platform/automations/remediation`, `/white-box-pentest/overview`, `/api-reference/scans/create-scan`, `/api-reference/hfw/get-package-verdict`.
- 클라이언트 번들: 앱의 `_nuxt/ba334sRx.js` 번들과 관련 청크에서 생성된 메시지 필드와 열거형을 정적으로 추출했습니다. 난독화 과정에서 짧게 변환된 함수 이름은 원래의 타입 이름이 아닙니다.

## 11. 라이선스와 사용

이 문서는 상호 운용성과 연구를 위한 독자적인 분석입니다. 참조 제품은 독점 소프트웨어이므로 코드, 프롬프트 또는 자산을 복사하지 마세요. 재구성한 필드 이름은 공개 클라이언트 스키마에서 관찰한 사실입니다. ARTEX 구현은 이 동작 명세를 바탕으로 독립적으로 작성해야 하며, 재배포 전에 라이선스 및 법적 적합성을 검토해야 합니다. 지속적인 레드팀 활동은 세 번째 서비스로 홍보되지만 공개된 기술 문서가 없습니다. 따라서 이 문서는 내부 구현을 알 수 없는 것으로 보고 범위에서 제외합니다.
