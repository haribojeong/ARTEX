> 이 문서는 [docs/maas-cache-affinity.md](../maas-cache-affinity.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# 제공자 캐시 어피니티

제공자 계층은 엔드포인트별 캐시 라우팅 힌트를 결정하고, 만료된 TokenHub 라우팅 바인딩을 복구할 수 있습니다. 프로필 API와 연결 테스트 API는 정규화된 설정을 `agent.Config.Options`를 통해 전달합니다. 환경 변수 폴백은 어피니티를 활성화하지 않고 기존 동작을 유지합니다. 새 옵션을 생략한 직접 호출자도 기존 동작을 유지합니다.

## 설정 규약

`agent.Config`에서 제로값인 `llmpolicy.Options{}`는 기존 제공자 경로를 유지합니다. `SessionHeaderKey`가 비어 있으면 헤더를 보내지 않고, 값이 있으면 해당 헤더에 논리적 세션 ID를 담습니다. 본문 캐시 키나 만료된 바인딩의 복구는 추가하지 않습니다. `Config.CachePolicy()`도 동일한 기존 정책을 반환합니다.

호출자는 엔드포인트 기본값을 명시적으로 활성화할 수 있습니다.

```go
cfg.Options = llmpolicy.Options{
    SessionHeaderMode:   llmpolicy.Auto,
    SessionRecoveryMode: llmpolicy.Auto,
    PromptCacheKeyMode:  llmpolicy.Auto,
}
```

정책을 명시적으로 선택한 경우, 생략한 모드는 `off`로 정규화됩니다. 다만 기존 헤더 이름에 값이 있고 헤더 모드를 생략했다면 `custom`이 선택됩니다. 지원하는 모드는 다음과 같습니다.

- `SessionHeaderMode`: `auto`, `custom`, `off` 중 하나이며, `SessionHeaderKey`는 사용자 지정 헤더의 이름을 지정합니다.
- `SessionRecoveryMode`: `auto` 또는 `off`이며, 자동 복구는 아래의 TokenHub 응답으로 제한됩니다.
- `PromptCacheKeyMode`: `auto`, `session`, `off` 중 하나이며, 명시적인 세션 키에는 Chat Completions 또는 Responses 전송 형식이 필요합니다.

이 설정들은 서로 독립적입니다. 헤더를 끄면 헤더 기반 복구가 비활성화되지만, 본문 키나 제공자 자체의 암묵적 캐시는 꺼지지 않습니다. `llmpolicy.Resolve`와 `Config.CachePolicy()`는 DNS 조회나 제공자 요청 없이 정책을 결정합니다. 반환 결과에는 자격증명, 프롬프트, 세션 식별자 값이 포함되지 않습니다.

## 프로필 설정

프로필은 `session_header_mode`, `session_recovery_mode`, `prompt_cache_key_mode`를 저장합니다. 기존 사용자 지정 헤더에 값이 있으면 `custom`으로, 비어 있으면 `off`로 마이그레이션합니다. 새 행과 읽기 폴백을 포함해 복구와 캐시 키의 기본값은 `off`입니다. 마이그레이션은 반복 실행할 수 있으며, `auto`를 포함해 명시적으로 설정한 모드를 보존합니다. API는 활성 프로필, 프로필에 연결된 제공자, 연결 테스트에 동일하게 정규화된 정책을 적용합니다.

설정을 생략하면 저장된 값을 유지합니다. 저장된 프로필이 없으면 생략한 모드는 `off`입니다. 다만 기존 헤더를 제공하면 `custom`이 선택됩니다. 캐시 키 모드만 설정해도 헤더 라우팅이나 복구가 활성화되지는 않습니다. 새 프로필 양식의 기본값은 `off`이며, 환경 변수 폴백은 어피니티를 활성화하지 않습니다. 사용하려면 프로필에서 모드를 명시적으로 선택해야 합니다. 이전 버전 클라이언트가 모드 없이 빈 `session_header_key`를 명시적으로 보내면 헤더가 비활성화됩니다. `auto`를 명시적으로 선택하면 엔드포인트 기본값이 활성화됩니다. 기존 `POST /api/llm` 업데이트는 저장된 정책과 출력 토큰 한도를 유지하고, 호환되는 프로토콜 변경인지 저장 전에 검증하며, 저장된 프로필 전체를 바탕으로 런타임을 다시 구성합니다.

## 설정 미리보기

LLM 설정 드로어에는 헤더, 복구, 본문 키 모드가 표시됩니다. 엔드포인트, API 형식 또는 옵션이 바뀌면 결정된 정책을 미리 보여 줍니다. 비활성화된 힌트와 지원되지 않는 자동 기본값을 구분합니다. 인식된 플랫폼이라고 해서 캐시 적중이 보장되지는 않습니다.

인증이 필요하고 읽기 전용인 `POST /api/llm/policy` 엔드포인트는 런타임과 동일한 정책 결정기와 SDK URL 기본값을 사용합니다. 자격증명을 불러오거나, 데이터베이스에 접근하거나, DNS를 조회하거나, 제공자에 연락하거나, 프로필을 저장하지 않습니다. 초안에서 생략한 모드는 런타임 옵션과 마찬가지로 `off`로 정규화됩니다. UI는 선택한 모드를 명시적으로 제출합니다. UI는 입력이 잠시 멈출 때까지 요청을 지연하고 이전 입력에 대한 응답을 무시합니다. 초안의 변경 사항을 적용하려면 여전히 Save가 필요합니다.

## 기본값과 증거

자동 매칭에는 HTTPS, 파싱한 호스트 이름의 정확한 일치, 기본 포트 또는 443, 일치하는 경로 세그먼트, 지원되는 API 형식이 필요합니다. 일치하는 경로가 길수록 우선합니다. 호스트 이름의 일부 문자열, DNS 별칭, 모델 이름을 바탕으로 한 추측, 인식되지 않은 사설 프록시는 기본값을 적용하지 않습니다.

| 엔드포인트 / 경로 접두사 | API 형식 | 자동 헤더 | 자동 본문 키 / 복구 | 증거 |
| --- | --- | --- | --- | --- |
| `tokenhub.tencentmaas.com/v1` | Chat | `X-Session-ID` | 키; 만료된 바인딩 복구 1회 | [캐싱](https://cloud.tencent.com/document/product/1823/131410), [Chat 필드](https://cloud.tencent.com/document/product/1823/135872), [오류 코드](https://cloud.tencent.com/document/product/1823/131595) |
| `openrouter.ai/api` | Chat, Responses, Messages | `x-session-id` | 둘 다 없음 | [고정 라우팅](https://openrouter.ai/docs/guides/best-practices/prompt-caching), [Messages](https://openrouter.ai/docs/api/api-reference/anthropic-messages/create-a-message) |
| `api.fireworks.ai/inference/v1` | Chat | `x-session-affinity` | 둘 다 없음 | [프롬프트 캐싱](https://docs.fireworks.ai/guides/prompt-caching) |
| `api.modelarts-maas.com`, `api-ap-southeast-1.modelarts-maas.com` | Chat, Messages | `X-Session-ID` | 둘 다 없음 | [MaaS 캐싱 가이드](https://support.huaweicloud.com/bestpractice-maas/bestpractice_maas_0027_02.html) |
| `opencode.ai/inference/openai`, `/inference/go/openai` | Chat, Responses | `x-opencode-session` | 둘 다 없음 | [하네스 연동](https://opencode.ai/docs/console/harnesses/) |
| `opencode.ai/inference/anthropic`, `/inference/go/anthropic` | Messages | `x-opencode-session` | 둘 다 없음 | [하네스 연동](https://opencode.ai/docs/console/harnesses/) |
| `ark.cn-beijing.volces.com/api/v3` | Chat, Responses | 없음 | 키만 있음 | [컨텍스트 캐싱](https://console.volcengine.com/ark/region:cn-beijing/docs/context-cache) |
| `api.openai.com/v1` | Chat, Responses | 없음 | 둘 다 없음; 명시적 세션 키 사용 가능 | 보수적인 기본값; 사용자가 명시적으로 활성화할 수 있음 |

라우팅 필드를 지원한다고 해서 모든 모델이 캐싱하거나 특정 요청이 캐시에 적중한다는 뜻은 아닙니다. 모델 지원 여부, 접두사의 길이와 안정성, 캐시 축출, 부하도 영향을 줍니다. TokenHub Responses/Anthropic 자동 어피니티, Ark Messages 메타데이터, Gemini 캐시 리소스, 알려지지 않은 게이트웨이는 의도적으로 이 초기 표에서 제외했습니다. OpenRouter는 사용할 수 없는 제공자를 자체적으로 다시 라우팅할 수 있습니다. ARTEX는 다른 플랫폼에 범용 클라이언트 측 세션 재설정을 임의로 적용하지 않습니다.

## 요청 및 복구 동작

기존 논리적 대화 기록 세션 ID는 유지됩니다. 이 기능을 사용하도록 설정한 경우, 요청별 `prompt_cache_key`는 해당 ID의 64자 SHA-256 다이제스트입니다. 프롬프트, 자격 증명 또는 호출마다 새로 생성한 식별자는 포함하지 않습니다. 전송 계층은 세션 ID가 있는 적격 Chat 및 Responses 생성 요청에만 이 키를 추가합니다. 토큰 제한과 도구 데이터를 포함한 다른 JSON 값은 원본 JSON 그대로 유지됩니다. Anthropic 직렬화는 변경되지 않습니다.

명시적으로 선택한 정책에서는 생성 POST 요청에만 헤더를 적용합니다. TokenHub 복구에는 HTTP 410, 구조화된 코드 `410001`, 실제 `X-Session-ID` 헤더, 다시 전송할 수 있는 본문, 활성 컨텍스트, 아직 사용하지 않은 호출당 복구 예산이 모두 필요합니다. 복구 시 라우팅 헤더만 바꾸고 동일한 본문과 마감 시각으로 한 번 재시도하며, 논리적 대화와 본문 캐시 키, 출력 토큰 제한을 유지합니다. 래퍼는 0을 포함해 `MaxTokens`를 변경 없이 전달합니다(0이면 SDK/제공자가 선택하도록 둡니다). 설정된 상한을 낮추거나 선택된 토큰 제한 필드를 바꾸지 않습니다. 복구 예산은 SDK의 HTTP 재시도 전체에서 공유됩니다. 일반적인 410 응답, 429/5xx, 통상적인 네트워크 오류, 캐시 누락은 세션을 교체하지 않습니다.

교체된 바인딩은 제공자 인스턴스와 출처/논리적 세션별로 보관하며, 동시 호출에 맞춰 동기화합니다. 최대 4096개 항목을 보관하고, 24시간 동안 사용하지 않은 항목은 만료됩니다. 프로세스 재시작이나 항목 축출로 인해 복구 가능한 410이 다시 발생할 수 있습니다. 출처 간 리디렉션은 계속 차단하며, 기존의 더 엄격한 리디렉션 정책도 유지합니다. 복구 로그에는 플랫폼, 상태, 코드만 기록하고 헤더 값은 절대 기록하지 않습니다.

## 통합 및 의존성

제공자, 프로필/API, 설정 UI 변경 사항은 각각 별도의 검토 단위입니다. 프로필 및 초안 미리보기 입력은 제공자를 생성하거나 확인하기 전에 옵션을 정규화합니다. 이전 클라이언트에서는 필드 생략과 명시적인 헤더 삭제의 의미가 그대로 유지됩니다.

이는 main과 동일한 공식 `github.com/BaaRai/Norma v0.4.13` 릴리스를 사용합니다. 요청 범위의 캐시 키는 ARTEX 전송 계층에서 적용합니다. 엔드포인트 대체 동작은 고정된 해당 SDK 릴리스를 따르며 SDK에 명시적으로 전달됩니다. 개인 포크나 미출시 SDK가 사전 조건으로 필요하지 않습니다.
