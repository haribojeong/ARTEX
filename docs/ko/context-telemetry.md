> 이 문서는 [docs/context-telemetry.md](../context-telemetry.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# LLM 컨텍스트 크기 텔레메트리 (P3.5 단계 A)

모든 `llmrec` `Stream` 및 `Complete` 호출에서 호출별 크기 전용 텔레메트리가 실행됩니다. **기본적으로 켜져 있습니다.** `ARTEX_CONTEXT_TELEMETRY=0|false|off|no`로 명시적으로 끌 수 있으며, 끄면 요청 크기를 측정하지 않고 PostgreSQL에도 행을 기록하지 않습니다.

이 단계에서는 프롬프트, 압축 정책, 모델 동작을 바꾸지 않고 컨텍스트 구성을 측정합니다. 이를 통해 먼저 실제 수치를 확보한 뒤 단계 B(`ARTEX_BOUNDED_CONTEXT`)와 C(`ARTEX_CACHE_PREFIX` / `ARTEX_COMPACTION_MEMO`)를 평가할 수 있습니다.

---

## 설정

| 환경 변수 | 값 | 기본값 |
|---|---|---|
| `ARTEX_CONTEXT_TELEMETRY` | `0`, `false`, `off`, `no`는 비활성화합니다(대소문자 구분 없음). 그 밖의 값이나 미설정 상태에서는 활성화됩니다. | 켜짐 |

텔레메트리는 `llm_record`(`recordBodies`)와 독립적으로 실행됩니다. 요청과 응답의 전체 본문 기록을 꺼도 텔레메트리는 계속 실행되며, **프롬프트, 도구, 메시지 내용은 저장하지 않습니다.** 바이트 길이, 개수, 토큰 사용량, 메타데이터만 저장합니다.

### 중지, 보존 기간 및 쓰기 비용

텔레메트리가 켜져 있는 동안(기본값), 각 LLM 호출은 `llm_context`에 가벼운 `INSERT`를 한 번 수행합니다(인덱스 항목을 제외하고 행당 약 200바이트, 본문 없음). 따라서 완료 호출마다 테이블에 행이 하나씩 늘어납니다. 측정 작업이 끝나면 `ARTEX_CONTEXT_TELEMETRY=0`으로 설정하고 재시작해 모든 쓰기와 크기 측정을 중지하거나, 오래된 행을 주기적으로 삭제합니다.

```sql
DELETE FROM llm_context WHERE ts < now() - interval '30 days';
```

---

## 측정 방식 (`llmrec.MeasureContext`)

활성화된 모든 `Stream` 및 `Complete` 호출은 조립된 `llm.CompletionRequest`를 내부 제공자에게 전달하기 직전에 측정합니다. 호출이 완료되거나 오류가 발생하면 `llm_context`에 행 하나를 저장합니다(마이그레이션 `0009_llm_context.sql`).

- **`system_static_bytes` 및 `system_dynamic_bytes`**:
  - `norma`의 `CompletionRequest.System`은 세그먼트 슬라이스입니다. `llm.joinSystem`은 각 세그먼트의 앞뒤 공백을 제거하고(`strings.TrimSpace`), 빈 세그먼트는 버린 뒤 빈 줄(`"\n\n"`)로 연결합니다. `MeasureContext`는 각 슬라이스에 정확히 같은 공백 제거, 빈 세그먼트 제외, `"\n\n"` 연결 규칙을 적용합니다.
  - `DynamicBoundary > 0`이면 `b = min(DynamicBoundary, len(System))` 위치에서 `System`을 나눕니다. `System[:b]`는 `system_static_bytes`로, `System[b:]`는 `system_dynamic_bytes`로 측정합니다.
  - `DynamicBoundary <= 0`이면 제공자에 표시되는 캐시 분할이 없습니다. 따라서 전체 `System` 슬라이스를 하나의 블록으로 측정해 `system_static_bytes`에 넣고, `system_dynamic_bytes`는 `0`으로 둡니다.
  - **이렇게 정한 이유**: 분할되지 않은 단일 블록을 `system_static_bytes`에 넣으면 `system_static_bytes + system_dynamic_bytes`가 항상 전체 시스템 바이트와 같아지고, `system_dynamic_bytes`는 캐시 분기점 뒤에 있는 부분만 측정합니다. 경계는 에이전트의 모든 세그먼트를 포함합니다(`agent/deferred.go`는 `len(system)`을 설정하고, 목표 분해기는 단일 세그먼트에 대해 1을 설정합니다). 플래너, 워커, 채팅 및 메인 에이전트는 신뢰할 수 없는 출력 경계를 켭니다(기본적으로 켜짐). 따라서 경계 뒤에 있는 세그먼트 하나는 `norma`가 덧붙이는 고정 안내문(약 270바이트)입니다. 목표 분해기는 이 경계를 켜지 않으므로 `system_dynamic_bytes`가 0입니다. 선택적으로 켜는 `ARTEX_CACHE_PREFIX` 워커 분할도 의도(intent)별 뒷부분을 경계 뒤로 옮깁니다.
- **`tool_count` 및 `tools_bytes`**: `len(req.Tools)`와 `len(json.Marshal(req.Tools))`입니다(도구가 없으면 `0`). Go의 `encoding/json`은 맵 키를 결정적인 순서로 정렬합니다.
- **`message_count`, `messages_user_bytes`, `messages_assistant_bytes`, `messages_other_bytes`, `last_message_bytes`**: 각 `llm.Message`를 `len(json.Marshal(msg))`로 측정하고 역할별(`user`, `assistant`, 기타)로 합산합니다. `last_message_bytes`는 마지막 메시지를 직렬화했을 때의 바이트 크기입니다.
- **`tool_result_bytes`**: 메시지 안에 있는 `tool_result` 콘텐츠 블록의 직렬화된 바이트 길이입니다. `messages_user_bytes`의 **참고용 부분집합**으로 보고하며, 중복 집계를 피하기 위해 분할 비율의 분모에는 더하지 않습니다.

### 비례 배분 방식의 토큰 귀속

제공자별 토크나이저를 배포하는 대신, 각 구간이 실제 `input_tokens`에서 차지하는 비율을 호출별 바이트 비율로 계산합니다.

```text
total_bytes(call) = system_static_bytes + system_dynamic_bytes + tools_bytes
                  + messages_user_bytes + messages_assistant_bytes + messages_other_bytes

share(section) = SUM(input_tokens * (section_bytes / total_bytes))
               / SUM(input_tokens)          -- over calls with total_bytes > 0 and input_tokens > 0
```

여섯 분할 비율의 합은 `1.0`입니다. `cache_read_ratio = SUM(cache_read) / NULLIF(SUM(input_tokens), 0)`입니다(ARTEX/Norma에서는 `input_tokens`에 캐시된 토큰이 이미 포함됩니다).

---

## 조회 및 집계

### HTTP 엔드포인트(관리자 JWT 필요, 단계 A에는 UI 없음)

```text
GET /api/llm/context/summary?days=30&top=20&task=<optional-task-id>
```

`enabled`, `by_worker_model`(호출 수, 합계, `cache_read_ratio`, `input_p50`/`p90`/`p99`/`max`, 도구·메시지·마지막 메시지의 평균 크기, 비례 배분한 `shares`), 총 `input_tokens` 순으로 정렬한 `top_tasks`를 반환합니다.

### 독립 실행 SQL 쿼리(`psql`)

```sql
WITH base AS (
    SELECT *,
           (system_static_bytes + system_dynamic_bytes + tools_bytes
            + messages_user_bytes + messages_assistant_bytes + messages_other_bytes) AS total_bytes
    FROM llm_context
    WHERE ts >= now() - interval '30 days'
)
SELECT COALESCE(NULLIF(worker,''), '(unknown)') AS worker,
       COALESCE(NULLIF(model,''), '(unknown)')  AS model,
       COUNT(*)                                  AS calls,
       SUM(input_tokens)                         AS input_tokens,
       ROUND((SUM(cache_read)::numeric / NULLIF(SUM(input_tokens), 0))::numeric, 3) AS cache_read_ratio,
       PERCENTILE_CONT(0.50) WITHIN GROUP (ORDER BY input_tokens) AS p50_input,
       PERCENTILE_CONT(0.90) WITHIN GROUP (ORDER BY input_tokens) AS p90_input,
       PERCENTILE_CONT(0.99) WITHIN GROUP (ORDER BY input_tokens) AS p99_input,
       ROUND((SUM(CASE WHEN total_bytes > 0 AND input_tokens > 0 THEN input_tokens * (system_static_bytes::double precision / total_bytes) ELSE 0 END)
             / NULLIF(SUM(CASE WHEN total_bytes > 0 AND input_tokens > 0 THEN input_tokens::double precision ELSE 0 END), 0))::numeric, 3) AS share_sys_static,
       ROUND((SUM(CASE WHEN total_bytes > 0 AND input_tokens > 0 THEN input_tokens * (system_dynamic_bytes::double precision / total_bytes) ELSE 0 END)
             / NULLIF(SUM(CASE WHEN total_bytes > 0 AND input_tokens > 0 THEN input_tokens::double precision ELSE 0 END), 0))::numeric, 3) AS share_sys_dynamic,
       ROUND((SUM(CASE WHEN total_bytes > 0 AND input_tokens > 0 THEN input_tokens * (tools_bytes::double precision / total_bytes) ELSE 0 END)
             / NULLIF(SUM(CASE WHEN total_bytes > 0 AND input_tokens > 0 THEN input_tokens::double precision ELSE 0 END), 0))::numeric, 3) AS share_tools,
       ROUND((SUM(CASE WHEN total_bytes > 0 AND input_tokens > 0 THEN input_tokens * (messages_user_bytes::double precision / total_bytes) ELSE 0 END)
             / NULLIF(SUM(CASE WHEN total_bytes > 0 AND input_tokens > 0 THEN input_tokens::double precision ELSE 0 END), 0))::numeric, 3) AS share_user,
       ROUND((SUM(CASE WHEN total_bytes > 0 AND input_tokens > 0 THEN input_tokens * (tool_result_bytes::double precision / total_bytes) ELSE 0 END)
             / NULLIF(SUM(CASE WHEN total_bytes > 0 AND input_tokens > 0 THEN input_tokens::double precision ELSE 0 END), 0))::numeric, 3) AS share_tool_result_subset,
       ROUND((SUM(CASE WHEN total_bytes > 0 AND input_tokens > 0 THEN input_tokens * (messages_assistant_bytes::double precision / total_bytes) ELSE 0 END)
             / NULLIF(SUM(CASE WHEN total_bytes > 0 AND input_tokens > 0 THEN input_tokens::double precision ELSE 0 END), 0))::numeric, 3) AS share_assistant
FROM base
GROUP BY 1, 2
ORDER BY input_tokens DESC;
```

---

## A 단계 기준 보고서 및 B·C 단계 권고 사항

> **측정 범위 참고**: 이 로컬 검증 환경에서는 실제 운영 LLM 실행을 수행하지 않았습니다. 아래 수치는 `db/llm_context_test.go`의 재현 가능한 대표 픽스처(`TestLLMContextRepresentativeFixtureReport`)에서 나왔습니다. 이 픽스처는 ARTEX의 실제 `plannerSystem`(약 12.5 KiB), `workerSystem`(약 11 KiB), 도구 스키마 집합(도구 14~16개, 약 9~10.5 KiB), 플래너 5라운드(각 2턴), 워커 의도(intent) 2개(각 10턴, Bash/도구 출력 3.5~8.5 KiB)를 바탕으로 매개변수를 설정했습니다. 여기에 `agent/planner.go`, `agent/worker.go`, `agent/prompt.go`, `agent/deferred.go`의 정적 감사를 결합했습니다. 운영자는 B·C 단계를 기본으로 켜기 전에 `ARTEX_CONTEXT_TELEMETRY=1`로 실제 작업 3~5개의 데이터를 수집해야 합니다.

### 대표 픽스처 분석

| 경로 / 모델 | 호출 수 | 총 입력 | p50 / p90 / 최대 | 캐시 읽기 비율 | `sys_static` | `sys_dynamic` | `tools` | `user` (`tool_result` 부분집합) | `assistant` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `worker` / `claude-sonnet-4` | 20 | 299,000 | 15,075 / 21,535 / 22,525 | 84.9% | 18.4% | 0.0% | 17.6% | 57.3% (`46.4%`) | 6.8% |
| `planner` / `claude-sonnet-4` | 10 | 79,060 | 7,906 / 8,971 / 9,387 | 48.5% | 39.5% | 0.0% | 29.1% | 29.2% (`0.7%`) | 2.2% |

### 명시적 권고 사항

#### B 단계 — 제한된 컨텍스트 (`ARTEX_BOUNDED_CONTEXT`)
- **권고: 진행합니다. 먼저 선택적으로 적용하며, 실행이 긴 `worker`에서 투자 대비 효과가 가장 큽니다.**
- **예상 효과**: 대표 워커 실행에서 `messages_user`는 전체 입력 토큰의 **57.3%**를 차지하며, **`tool_result` 출력만으로도 46.4%**를 차지합니다. 긴 Bash/스캐너 세션에서는 턴이 늘수록 이 출력이 제곱으로 증가합니다. 워커의 오래된 도구 출력에 제한을 두거나 압축하면(최근 턴은 원문 그대로 유지하고 오래된 `tool_result` 내용은 요약하거나 잘라내면) 가장 큰 단일 토큰 소비처를 줄일 수 있습니다. 10~30턴 워커에서는 입력 토큰을 현실적으로 25~45% 줄이고 p90/p99 지연 시간도 낮출 수 있습니다.
- **위험**: 이전 도구 출력을 과도하게 잘라내면 공격 연계나 증거 연결에 필요한 자격 증명, 엔드포인트 또는 정확한 오류 줄이 사라질 수 있습니다. 또한 진행 중인 다중 턴 세션에서 이전 메시지를 변경하면 **프롬프트 캐시 접두부가 무효화됩니다**. 너무 자주 발생하면 저렴한 `cache_read` 턴에서 캐시 없이 접두부를 다시 처리해야 합니다. 명시적인 압축 경계에서만 제한을 적용하거나, 큰 `tool_result` 본문이 캐시된 접두부에 들어가기 전에 삽입 시점에 분리 저장해야 합니다.

#### C 단계 — 캐시 접두부 안정화 (`ARTEX_CACHE_PREFIX` / `ARTEX_COMPACTION_MEMO`)
- **권고: `worker` 접두부를 정밀하게 분리하는 `ARTEX_CACHE_PREFIX`는 진행합니다. `planner`의 라운드 간 캐시 동작과 `ARTEX_COMPACTION_MEMO`는 실제 `ARTEX_CONTEXT_TELEMETRY=1` 데이터로 확인한 뒤 변경합니다.**
- **경로별 실제 시스템 프롬프트 변동 요소(기본 제공 프롬프트)**:

  운영 환경에서 `system_dynamic`에는 신뢰할 수 없는 출력에 관한 고정 안내문(이 경계를 켠 경로에서 약 270바이트)만 들어갑니다. `agent/deferred.go`가 항상 `DynamicBoundary = len(system)`으로 설정하기 때문입니다. 선택적으로 적용하는 `ARTEX_CACHE_PREFIX`의 워커 분할은 이를 1로 설정하고 의도(intent)별 후반부를 그 뒤로 옮깁니다. 표의 0.0%는 `system_dynamic`을 모델링하지 않는 대표 픽스처(`TestLLMContextRepresentativeFixtureReport`)에서 나온 값입니다. `agent/worker.go`와 `agent/planner.go`의 기본 제공 템플릿 및 조립 과정을 감사하면 실제로 무엇이 달라지는지 확인할 수 있습니다.

  | 경로 | 작업별로 일정한 부분 | 의도(intent) / 라운드별로 달라지는 부분 |
  |---|---|---|
  | `worker` | 기본 `workerDefaultTmpl`(`ProxyAddr`, `DataDir`), `untrustedContentTail`, `workerTrafficBlock`, `noiseProfileBlock`, `frameLessonsBlock`(작업 수준), `constraintBlock`(작업 수준이며 운영자가 제약 조건을 수정하지 않는 한 일정함), `def.FindingGuidance`, `<available-deferred-tools>` | `workerArtifactSpec(runDir)`(`tasks/<id>/i<intentID>`), `renderIntentTask(intent)`, 의도(intent)의 대상 자산 JSON 블록, 마지막 실행 지시문 |
  | `planner` | `plannerSystem`(`goal`, `dataDir`, `workDir`/`taskDir`, `untrustedDataRules`, `artifactSpec(taskDir)`, `noiseProfileBlock`), `frameLessonsBlock`, `def.FindingGuidance`, `<available-deferred-tools>` | `constraintBlock(ts)`는 라운드마다 다시 계산됩니다(운영자가 제약 조건을 변경하지 않는 한 일정하며, 상황별 그래프 개요는 이미 사용자 턴에 있음). |
  | 사용자 지정 프롬프트에만 해당 | — | `{{.Now}}`(`agent/prompt.go:46`, 1초 단위). 기본 제공 템플릿은 `{{.Now}}`를 참조하지 않습니다(Go의 `text/template`은 사용하지 않는 `Now` 필드를 무시합니다). `{{.Now}}`를 명시적으로 사용하는 운영자 맞춤 프롬프트에만 영향을 줍니다. |

- **예상 효과**:
  - **`worker` 첫 턴 캐시 재사용(코드로 확인됨)**: 현재는 `workerArtifactSpec(runDir)`가 `noiseProfileBlock`, 교훈, 제약 조건, `renderIntentTask(intent)`, 대상 자산 블록보다 앞에서 단일 `sysBody`에 이어 붙습니다. 따라서 같은 작업에서 다른 워커가 생성될 때마다 `runDir` 이후의 프롬프트 캐시가 무효화됩니다. C 단계에서 제공하는 최소한의 `ARTEX_CACHE_PREFIX=1` 분할은 `workerArtifactSpec(runDir)` 앞의 접두부(`body` + `untrustedContentTail` + `workerTrafficBlock`)를 **`DynamicBoundary = 1` 앞**(`system_static`)에 두고, `workerArtifactSpec(runDir)`부터의 모든 부분(`workerArtifactSpec(runDir)` + `noiseProfileBlock` + 교훈 + 제약 조건 + `renderIntentTask(intent)` + 대상 자산 JSON + 마지막 실행 지시문 + `def.FindingGuidance` + `<available-deferred-tools>`)은 **`DynamicBoundary = 1` 뒤**(`system_dynamic`)에 원래 순서 그대로 둡니다. 이렇게 하면 이어 붙여 표시되는 프롬프트의 바이트가 원본과 완전히 같고, 의도(intent)가 `System` 내에서 압축되지 않도록 보호하면서도 같은 작업의 워커들이 첫 턴에 캐시된 `system_static + tools` 접두부를 공유할 수 있습니다. 픽스처에서 `system + tools`는 워커 전체 입력의 36.0%, 첫 턴 입력의 약 76.8%(21.5 KiB / 28.0 KiB)를 차지합니다. 다만 픽스처는 의도(intent)별 접미부를 분리하지 않으므로, 실제로 공유할 수 있는 접두부의 정확한 비율은 실측해야 합니다. 작업별로 일정한 나머지 블록(`noiseProfileBlock`, 교훈, 제약 조건, `def.FindingGuidance`, `<available-deferred-tools>`)을 경계 앞으로 옮기려면 `workerArtifactSpec(runDir)`을 기준으로 섹션 순서를 바꿔야 합니다. 이는 이 PR 범위 밖의 향후 최적화 가능성으로 남깁니다.
  - **`planner`의 라운드 간 캐시 비율(검증되지 않은 가설)**: 위 픽스처는 모든 플래너 라운드의 첫 턴에서 캐시가 적중하지 않는다고 가정해 48.5%라는 결과를 냈습니다. 하지만 `plannerSystem`은 작업별로 일정하므로, 기본 제공 코드만으로는 이 가정이 입증되지 않습니다. 제공자 캐시의 TTL이 라운드 사이에 만료되거나, 제약 조건이 수정되거나, 도구 RAG의 도구 목록이 바뀌면 실제로 라운드 간 캐시가 적중하지 않을 수 있습니다. 플래너 캐시로 얻는 이익은 입증된 절감 효과가 아닌 가설로 보고, 실제 작업에서 `ARTEX_CONTEXT_TELEMETRY=1`로 측정해야 합니다.
- **위험**: `worker`의 `ARTEX_CACHE_PREFIX` 분할은 위험이 낮습니다(`norma`의 기존 `DynamicBoundary` 계약을 사용해 경계만 분리하며 텍스트 순서는 전혀 바꾸지 않습니다. `{{.Now}}`를 사용하는 사용자 지정 프롬프트는 명시적인 예외 사례로 남습니다). `ARTEX_COMPACTION_MEMO`의 위험은 중간 수준입니다(압축 메모를 주입하면 모델 추론의 연속성이 달라지고, 압축이 반복해서 발생하는 작업에서만 효과가 있으므로 먼저 실제 `ARTEX_CONTEXT_TELEMETRY=1` 데이터로 확인해야 합니다).

---

## 단계 C: 워커 캐시 접두부 분할 (`ARTEX_CACHE_PREFIX`)

`ARTEX_CACHE_PREFIX`는 **기본적으로 켜져 있습니다**. 사용하지 않으려면 대소문자 구분 없이 `0`, `false`, `off`, `no` 중 하나로 설정합니다. 이 설정은 **`worker`** 레인에만 최소한의 시스템 프롬프트 분할을 적용합니다. 순서나 모델에 보이는 텍스트는 바꾸지 않으면서, 같은 작업의 워커들이 캐시할 수 있는 정적 접두부를 공유하게 합니다.

- **정적 세그먼트 (`System[0]`, `DynamicBoundary = 1` 이전)**: `body + untrustedContentTail + workerTrafficBlock`.
- **동적 세그먼트 (`System[1]`, `DynamicBoundary = 1` 이후)**: `workerArtifactSpec(runDir) + noiseProfileBlock + lessons + constraints + renderIntentTask(intent) + target assets + launch instruction + FindingGuidance + <available-deferred-tools>`(원래 순서 그대로). 제공자가 세그먼트를 `"\n\n"`로 연결하므로 `workerArtifactSpec` 앞의 `"\n\n"`는 연결 과정에 흡수됩니다. 따라서 `strings.Join(System, "\n\n")`의 바이트는 기존의 분할되지 않은 프롬프트와 완전히 같습니다.
- **사용하지 않을 때 / 변경 없음**: `ARTEX_CACHE_PREFIX=0`으로 설정하면 기존의 분할되지 않은 세그먼트와 `DynamicBoundary`가 복원됩니다. 플래그 설정과 관계없이 `planner`, `mainagent`, `chat`, `goals`는 전혀 바뀌지 않습니다.
- **사용자 지정 프롬프트 주의 사항**: 분할은 `workerArtifactSpec(runDir)`에서 시작하는 기본 제공 접미부에만 적용됩니다. 운영자가 데이터베이스의 `worker` 프롬프트에 `{{.Now}}`(1초 단위)를 넣어 사용자 지정했다면, 해당 타임스탬프는 `System[0]`에 남아 워커가 생성될 때마다 정적 접두부가 계속 달라집니다.
- **실제 효과 측정**: 실제 작업에서 `ARTEX_CONTEXT_TELEMETRY=1`을 활성화하고 `GET /api/llm/context/summary`를 통해 `system_static` / `system_dynamic`의 비중과 `cache_read_ratio`를 비교합니다.
