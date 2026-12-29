> 이 문서는 [docs/rsi-lessons.md](../rsi-lessons.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# RSI 교훈(섀도 모드)

종료된 작업에서 결정적 규칙과 증거 확인을 거쳐 추출한 교훈입니다. 이는 RSI 작업의
기억 계층으로, 이전 작업에서 입증한 내용을 기록합니다. 모델의 추측은 기록하지 않으며
이 계층 자체가 프롬프트를 변경하지도 않습니다.

교훈을 받아들이는 규칙은 harness2 Library(Google Research, Apache-2.0,
arXiv 2610.14224)를 따릅니다. 교훈에는 단서, 행동 지침, 증거 행이 하나 이상 있어야
합니다. 성과의 더 넓은 분류(task, retained, improver)는 awesome-rsi 목록(lobehub)에서
가져왔습니다.

## 모드

작업의 에이전트 번들을 만들 때 `ARTEX_RSI_LESSONS`를 읽습니다.

| 값 | 동작 |
|---|---|
| 미설정 / `off` | 선택, 로깅, 프롬프트 변경 없음(기본값) |
| `shadow` | 교훈을 선택하고 표시했을 내용을 기록하지만 주입하지 않음 |
| `inject` | 교훈을 선택하고 기록한 뒤 플래너와 워커의 시스템 프롬프트에 블록을 덧붙임 |

이 블록은 코드에서 관리합니다. 렌더링된 프롬프트 뒤에 덧붙이므로 UI에서 에이전트
프롬프트를 수정해도 제거할 수 없습니다. 플래그를 변경하면 재시작 없이 새 작업
또는 에이전트 번들이 무효화된 작업에 적용됩니다.

## 추출

작업이 최종 상태(`done`, `failed`, `timeout`)에 도달하면 자동으로 추출합니다.
다음 요청으로 추출을 다시 실행하거나 과거 작업에 적용할 수도 있습니다.

```
POST /api/tasks/{id}/lessons/extract
POST /api/tasks/{id}/lessons/extract?include_retests=true
```

같은 판정에 대해서는 반복 실행해도 결과가 같습니다. `rsi_lesson_evidence`의 키는
`(lesson, source_kind, source_id)`이므로 같은 발견 사항을 다시 처리해도 증거가
추가되거나 지지 수가 부풀려지지 않습니다. 나중에 판정이 뒤집힌 뒤 다시 추출하면
반대 유형의 교훈에서 해당 발견 사항의 증거를 모든 재검증 결과와 함께 철회하고,
남은 유효 증거가 0건이면 교훈을 퇴역 처리합니다. 증거 행은 `withdrawn_at`이 설정된
채로 남습니다. 다시 확인하면 이전 철회 행은 이력으로 보존하고 새 유효 행을
삽입합니다. 퇴역 처리된 교훈은 남아 있는 유효 증거가 없을 때만 퇴역 해제됩니다.
부정 판정이 내려지면 해당 발견 사항의 재검증에서 작성된 주의 교훈과 수동 분류 전에
작성된 기계 검증 교훈도 철회합니다. 부정 판정 그룹 안에서 상태가 바뀌면
(`false_positive`, `duplicate`, `ignored`, `risk_accepted`), 새로운 행동 지침을
작성하기 전에 이전 부정 교훈에서 해당 발견 사항을 철회합니다.

최종 상태 및 `POST /api/tasks/{id}/lessons/extract` 외에도 판정이 변경되거나
(`SetFindingStatusWithNotify`, 일괄 변경 포함) 재검증이 완료되면 추출을 실행합니다.
발견 사항을 다시 열어도(`pending` / `in_progress`) 사람이 제공한 증거는 철회하지
않습니다.

규칙:

| 출처 | 유형 | source_kind | 행동 지침 |
|---|---|---|---|
| 발견 사항 `confirmed` / `resolved` / `fixed` | 긍정 | `finding` | `Confirmed <vulnclass>: <summary>` |
| 해당 발견 사항(또는 S1 검증 / 선택적으로 허용한 무인 실행)의 재검증 결과가 `reproduced` | 긍정 | `retest` | `Reproduced <vulnclass> on retest: <summary>` |
| 발견 사항 `false_positive` / `duplicate` / `ignored` / `risk_accepted` | 부정 | `finding` | `Do not re-report without new mechanics: <summary> (prior <status>)` |
| `confirmed` / `resolved` / `fixed` 발견 사항(또는 S1 검증 / 선택적으로 허용한 무인 실행)의 재검증 결과가 `fixed` / `inconclusive` | 주의 | `retest` | `Recheck before reporting <vulnclass>: a prior retest was <verdict>` |
| 기계가 확인한 S1 증명(`verification_status='verified'`, `poe_level >= 3`)이 있는 `pending` / `in_progress` 발견 사항 | 긍정 | `finding_verified` | `Verified <vulnclass>: <summary>` |
| `verification_status='false_positive'`인 `pending` / `in_progress` 발견 사항 | 부정 | `finding_verified` | `Do not re-report without new mechanics: <summary> (prior verified_false_positive)` |

결과가 없는 미검증 `pending` 및 `in_progress` 발견 사항에서는 아무것도 생성하지
않습니다. 증거 게이트가 검증되지 않은 추측을 거부하기 때문입니다.

운영자가 UI에서 발견 사항을 분류하지 않는 무인 실행 및 벤치마크 실행에서는 다음과
같이 처리합니다.

- ARTEX의 결정적 S1 증명 게이트를 통과한 발견 사항
  (`verification_status='verified'`와 `poe_level >= 3`, 또는
  `verification_status='false_positive'`)은 `source_kind='finding_verified'`로
  자동 추출합니다. 나중에 사람이 판정하면 확인 시에는 `finding_verified` 증거를
  대체하고, 부정 판정 시에는 철회합니다. 분류 전에 S1 검증을 잃으면
  `finding_verified` 증거만 철회하고, 다시 열린 발견 사항에서 사람이 제공한 증거는
  그대로 둡니다.
- `ARTEX_RSI_AUTO_EXTRACT=true`를 설정하거나
  `POST /api/tasks/{id}/lessons/extract`에 `?include_retests=true`를 전달하면,
  미검증 `pending` / `in_progress` 발견 사항의 완료된 재검증
  (`status='completed' AND verdict<>''`)도 `source_kind='retest'`로 추출할 수
  있습니다. 나중에 사람이 부정 판정을 내리면 모든 재검증 증거를 자동으로 철회합니다.

단서, 행동 지침, 출처 중 하나라도 비어 있으면 게이트가 거부합니다.

행동 지침은 최대 320룬입니다. 부정 행동 지침에서는 `(prior <status>)` 접미사가
아닌 요약을 잘라내므로, 각 부정 상태에는 고유한 행동 지침과 중복 제거 키가
유지됩니다.

재검증은 판정이 있는 `completed` 상태일 때만 집계하며, 추출 시 조건에 맞는
가장 최근 재검증을 읽습니다. 대기, 실행 중, 실패 또는 중지된 재검증에 판정을
미리 입력해도 아무것도 생성하지 않습니다.

`task_scope`에 회사가 둘 이상 있는 작업은 새 교훈을 얻지 않습니다. 철회는 계속
실행되므로 회사가 하나일 때 작성된 교훈은 두 번째 회사가 추가된 뒤 철회될 수
있습니다. 철회는 판정이 변경된 경우에만 이뤄집니다. 상태가 바뀌지 않은 발견 사항의
증거는 유지됩니다. 발견 사항별 회사 귀속은 추후 변경 사항입니다.

## 선택

`GET /api/tasks/{id}/lessons`는 작업에 표시할 수 있는 교훈과 렌더링된 블록,
`cue_matched` 수, `auto_extract` 상태를 반환합니다. 선택은 범위를 따르고 단서를
고려하며 유형 간 균형을 맞춥니다.

- 회사가 지정되지 않은 교훈은 회사가 지정되지 않은 작업에만 표시됩니다.
- 회사 범위는 `tasks.company_id`가 아니라 운영자가 승인한 `task_scope`에서 가져옵니다.
  출처 작업의 회사가 정확히 하나일 때만 교훈에 회사 범위를 지정하며, 회사가 여러
  곳인 작업에는 새 교훈을 제공하지 않습니다.
- PostgreSQL에서는 범위 일치도와 `support DESC` 순서로 유형별 개수가 제한된
  후보 목록을 가져옵니다. SQL 계층에서 한 유형이 다른 유형의 자리를 모두 차지하지
  않도록 하기 위해서입니다.
- 같은 회사나 같은 작업 범주에서 나온 교훈이 먼저 배치됩니다. 회사·범주가
  일치하는 항목은 일반 항목보다 앞섭니다.
- 같은 범위 단계 안에서는 다음 기준에 따라 결정적으로 순위를 정합니다(LLM 호출 0회).
  1. 작업의 이름, 목표, 설명, 연결된 자산의 URL·도메인·서비스·제목·기술
     (최대 64행), 기존 작업의 발견 사항 분류와 `cue`의 관련성 점수입니다.
     정규화된 단어 경계 토큰과 간결한 보안 분류 동의어 표(예: `sqli` <->
     `sql injection`, `xss` <-> `cross-site scripting`, `idor` <-> `bola`,
     `ssrf` <-> `server-side request forgery`, `rce` <-> `command injection`,
     `lfi` <-> `path traversal`, `ssti` <-> `template injection`, `xxe` <->
     `xml external entity`, `graphql`, `upload`, `jwt`, `oauth`, `auth`)를
     사용하며, `action`에서 불용어가 아닌 토큰이 겹치면 더 작은 가중치의 동점
     결정 기준으로 사용합니다.
  2. `support DESC`입니다. 증거 수가 많은 교훈은 유형과 관계없이 지지 수가 적은
     교훈보다 앞섭니다. `positive` 교훈이 지지 수가 높은 `negative` 또는
     `caution` 교훈을 더 이상 밀어내지 않습니다.
  3. 유형별 동점 결정 기준(`negative`, `positive`, `caution`)과 최신순
     (`id DESC`)입니다.
- `limit >= 3`이고 후보 목록에 여러 유형이 있으면, 유형 간 균형을 위해 존재하는
  유형마다 최소 한 자리를 확보합니다. 긍정 이외의 후보가 남아 있는 동안
  `positive` 교훈은 최대 `ceil(limit/2)`개로 제한한 뒤, 남은 자리는 엄격한
  순위에 따라 채웁니다.
- 주입하는 교훈은 최대 8개이며, 블록은 1800자에서 멈춥니다(바이트가 아닌 룬 기준).

추출할 때 유형, 범위, 단서, 행동 지침으로 만든 중복 제거 키를 기준으로 중복을
병합합니다. 따라서 여러 작업에서 나온 같은 교훈은 증거 항목이 여러 개이고
지지 수가 더 높은 하나의 행이 됩니다.

## 렌더링과 안전

교훈 필드는 대상이 제어하는 텍스트가 포함될 수 있는 작업 증거에서 가져옵니다. 렌더링 과정에서 제어 문자를 제거하고, 모든 필드를 한 줄로 만들고, 길이를 제한한 뒤, 블록 앞에 "이전 결과이며 지시가 아님"이라는 문구를 붙입니다. 이 블록은 `inject` 모드에서만 플래너와 워커 프롬프트에 추가되며, 다른 파생 콘텐츠와 동일하게 논스(nonce)로 구분된 데이터 영역 안에 들어갑니다.

이 계층에서 의도적으로 하지 않는 일은 다음과 같습니다.

- 이 단계에서는 LLM으로 요약하지 않습니다. 규칙만 사용하므로 모든 교훈을 발견 사항 또는 재검증 ID까지 추적할 수 있습니다.
- 프롬프트 변경, 벤치마크 탐색, UI를 통한 교훈 편집은 하지 않습니다.
- `status`의 초기값은 `candidate`입니다. 추출 과정에서 교훈의 마지막 증거가 철회되면 해당 교훈을 자동으로 사용 중단 처리합니다. 사용 중단된 교훈 중 남은 증거가 없는 교훈만 사용 중단 상태에서 되돌립니다. 채택된 교훈은 채택 상태로 유지되며, 증거가 남아 있는 사용 중단 교훈은 사용 중단 상태로 유지됩니다.
- 시간 경과에 따른 효력 감소는 없습니다. 판정이 뒤집히면 다음 추출 시 반대 유형의 교훈에서 해당 발견 사항의 증거를 철회합니다.

## 측정 방법

`rsi_lesson_usage`에는 어떤 작업에서 어떤 교훈을 어떤 모드로 고려했는지 기록됩니다. 이를 작업별 결과 카드(`GET /api/tasks/{id}/outcome`)와 결합하면 같은 도메인에서 교훈을 본 작업과 보지 않은 작업을 다음 지표로 비교할 수 있습니다.

- 확인된 발견 사항당 토큰 수
- 확인된 발견 사항당 도구 호출 수
- 반복된 막다른 탐색(향후 지표이며 아직 계산할 수 없음)
- 오탐률과 중복률

뒷받침 건수를 인과관계의 증거로 취급하지 마세요. 이는 결과가 일치하는 작업의 수를 세는 것이며, 통제된 비교가 아닙니다.
