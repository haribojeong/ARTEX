---
name: api-recon
description: 웹사이트의 API 엔드포인트를 수집할 때 이 스킬을 호출합니다.
---

> 이 문서는 [skills/api-recon/SKILL.md](../../../../skills/api-recon/SKILL.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# API 정찰(프런트엔드 API 조사)

**승인된** 보안 점검에서는 **백엔드 API**(경로, 메서드, 매개변수, 응답 본문), **프런트엔드 경로**, **UI 기능을 실행하는 지점**(탭, 모달, 표의 작업 등)을 가능한 한 빠짐없이 찾아냅니다.

---

<a id="boundaries-and-prohibitions-agents-must-read--violation-means-going-out-of-bounds"></a>

## 경계와 금지 사항(에이전트 필독 · 위반하면 범위를 벗어남)

이 스킬은 **API와 매개변수 표면 조사만 수행**합니다. 취약점을 찾거나 악용하는 단계가 아닙니다.

### 작업 경계

| 범위 | 허용 | 금지 |
|---|---|---|
| **대상** | 경로, 메서드, 매개변수, 프런트엔드 경로, UI 실행 지점 열거 | SQLi/XSS/권한 상승/무차별 대입/퍼징 취약점 탐색, 변조된 패킷을 이용한 공격, 파괴적 작업 |
| **인증** | 훅과 스텁/모의 응답으로 **클라이언트 측** 로그인 게이트 우회 | 사용자에게 자격 증명을 요청하거나 추측하기, 실제 로그인 양식 제출 시도 |
| **실행 환경** | 자격 증명 없이 엔드포인트를 후킹하고 모의 응답으로 SPA가 로그인 후 셸에 진입하도록 하기 | 계속 진행하려면 실제 백엔드 세션이 필요한 흐름 |

### 자격 증명 없는 동적 분석(3단계 기본 방식)

1. `preload.js` / `runtime_harvest.js`로 로그인, 권한, 메뉴 같은 초기 구동 엔드포인트를 **가로채고 스텁 처리**합니다.
2. 업무 조회 엔드포인트에는 **구조가 올바르고, 성공을 나타내는 업무 코드를 포함하며, 데이터는 비어 있어도 되는** 모의 응답 본문을 반환합니다.
3. 백엔드가 없거나 401 응답이 발생해도 프런트엔드가 로그인 후 페이지를 계속 렌더링하도록 하여 더 많은 XHR/fetch/WebSocket 트래픽을 유발합니다.
4. **빈 데이터, 비어 있는 표, 자리 표시자 UI는 모두 예상되는 결과입니다.** 이를 이유로 실제 로그인이나 취약점 테스트로 전환하지 않습니다.

**한 문장으로 말하면** 모의 응답으로 프런트엔드 경로를 열고 컴포넌트를 마운트한 뒤 **외부로 나가는 요청만 기록**합니다. 백엔드의 응답 내용은 중요하지 않습니다. 중요한 것은 **프런트엔드가 추가로 어떤 엔드포인트를 호출하는지**입니다.

### 절차상 엄격한 금지 사항

| 금지 | 대신 할 일 |
|---|---|
| 1단계가 끝나기 전에 메인 진입 파일 `index-*.js`를 grep/curl/Read로 읽어 API 경로 추출 | `OUTDIR/harvest_static.py` 실행 |
| `extract_apis.py` 같은 수집 대체 스크립트를 직접 작성 | `OUTDIR/harvest_static.py`를 수정하고 다시 실행 |
| 2회 이상 실패한 뒤에도 같은 grep/명령 반복 | 전략 전환: tool_logs를 읽고, 수집 방식을 조정하고, 참고 문서 확인 |
| A/B 게이트를 건너뛰고 `scripts/`의 원본을 바로 실행 | OUTDIR에 복사하고 대상에 맞게 조정 |
| 실제 사용자 이름/비밀번호, OTP, OAuth 및 기타 인증 | 스텁/모의 응답 사용(위 참조) |
| “실제 데이터를 얻기 위해” 스텁을 건너뛰고 권한 상승/인젝션 테스트 실행 | 외부로 나가는 요청만 기록. 이것이 정찰의 경계 |
| 삭제, 민감 데이터 내보내기, 대량 쓰기 같은 되돌릴 수 없는 작업 | 커버리지를 위한 클릭에도 동일하게 적용 |
| 실행 시 수집과 동적 열거가 완료되기 전에 모든 페이지와 엔드포인트를 확보했다고 주장 | “완료 기준”을 따르거나 한계를 명시 |
| 매개변수 트리거 매트릭스와 차이 비교를 마치기 전에 모든 매개변수를 파악했다고 주장 | 3b단계 매트릭스 + 5단계 차이 비교 |
| 실행 시 얻은 단일 표본만으로 필수/선택 여부 추론 | 여러 표본의 차이 비교 또는 유효성 검사 규칙 / 오류 기반 추론 |

---

## 2계층 모델 + 실행 모드

| 계층 | 결과물 | 한계 |
|---|---|---|
| **정적**(JS 번들) | 전체 엔드포인트 경로, 경로 초안, 페이로드 구성 필드 후보 | HTTP 메서드 정보가 없음. 매개변수에는 1b단계가 필요함. 실행 시 조합되는 URL은 놓침 |
| **실행 시**(라이브 세션) | 메서드 + 본문 + 응답 + 동적 URL + WS/SSE. 여러 표본의 차이 비교로 매개변수를 보완 | 요청이 발생하려면 페이지가 실제로 렌더링되어야 함. 단일 표본으로는 필수/선택 여부를 확정할 수 없음 |

| 실행 모드 | 엔진 | 적합한 용도 |
|---|---|---|
| **depth** | `runtime_harvest.js` (Puppeteer) | API 목록, METHOD/매개변수/응답 본문, WS/SSE, 재현 가능한 일괄 실행 |
| **coverage** | 브라우저 + `preload.js` | 탭/모달/표를 클릭해 더 깊은 기능까지 확인 |
| **both** | depth 실행 후 coverage 실행 | 가장 포괄적이지만 시간이 가장 많이 듦 |

**매개변수 조사 방법**(모든 대상에 통하는 단일 스크립트는 없음): 경로는 수집/정규식으로 찾고, 매개변수는 **기준점 주변 구간 확장 + UI 바인딩 연결 관계 + 여러 표본의 차이 비교 + 오류 기반 추론**으로 찾습니다(grep 사용법은 [reference.md](reference.md)의 J절 참조).

---

## 완료 기준

다음 조건을 모두 충족해야 정찰 완료를 선언할 수 있습니다.

- [ ] **정적**: 1단계 수집으로 `api_static.txt`, `routes.txt`, `js/` 생성
- [ ] **실행 시**: depth 또는 coverage 중 하나 이상 수행. coverage/both에는 **작동하는 훅 + 동적 열거 반복 절차**가 필요
- [ ] **셸 내부**: 업무 경로를 방문해도 `/login`으로 이동하지 않음(해시 라우팅에 주의)
- [ ] **매개변수**: coverage/both에서 매개변수 트리거 매트릭스와 `param_samples.json`을 완료하고, 5단계에서 `params_merged.json`으로 병합
- [ ] **깊이**(모듈 페이지가 비어 있는 경우): 4단계에서 권한 트리를 복원하고 **모듈 수준 API**가 나타날 때까지 다시 실행(locale/초기 구동 API만으로는 부족)
- [ ] **전달**: 5단계 결과물을 모두 완성(5단계 결과물 표 참조). `insert_assets`가 서비스와 엔드포인트 자산을 기록

---

<a id="scripts-and-gates"></a>

## 스크립트와 게이트

`scripts/`는 참고용 템플릿일 뿐입니다. **원본을 직접 실행하고 그 결과를 최종 결과로 취급하는 것은 금지**합니다.

**규칙**: 먼저 읽기 → 대상에 맞게 조정 → `OUTDIR`(예: `recon/`)에 작성 → `CHANGES.md`에 기록. 맞지 않으면 조사 방법에 따라 다시 작성하고 구조만 참고합니다.

| 게이트 | 시점 | 참고 스크립트 → OUTDIR 복사본 | 일반적으로 필요한 수정 |
|---|---|---|---|
| **A (정적)** | 0단계 이후, **첫** 수집/스파이더 실행 전 | `harvest_static.py` / `spider_mpa.py` | **대부분의 사이트는 기본 정규식으로 잘 작동합니다.** 매니페스트/형식이 맞지 않을 때만 엔드포인트 정규식, webpack/Vite `publicPath` 또는 MPA 제외 항목/쿠키를 조정 |
| **B (실행 시)** | 2단계 이후, depth/coverage 실행 전 | `runtime_harvest.js` / `preload.js` + `config.json` | 쿠키/localStorage 키, 성공으로 처리할 값, 스텁, 로그인 정규식, API 접두사, 해시/히스토리 라우팅 |

**SPA 필수 순서**(바꿀 수 없음. “먼저 탐색하고 나중에 스크립트 실행”보다 단계 번호가 우선):

| 단계 | 필수 | 금지 |
|---|---|---|
| 0단계 이후 | 다음 Bash 명령 = `python3 OUTDIR/harvest_static.py <URL> OUTDIR` | 메인 진입 파일 `index-*.js`(대개 500KB 초과)를 curl/grep/Read로 읽기 |
| A 게이트 | 스크립트 복사 → 필요하면 조금 수정 → **즉시 실행** | 먼저 API를 수작업으로 추출한 뒤 수집 여부 결정 |
| 1단계 완료 전 | `wc -l`로 결과물 확인. 404가 발생하면 수집 방식을 수정하고 재시도 | 추출 스크립트 직접 작성, 다운로드되지 않은 URL을 반복해서 grep |
| 1b단계부터 | `OUTDIR/js/*.js`만 grep | 수집 결과 대신 메인 번들 사용 |

- ✅ `harvest_static.py` 복사 → 정규식 (필요하면) 조정 → **즉시 실행**
- ❌ 메인 번들을 curl로 가져오기 → 반복해서 grep → 임시 추출 스크립트 작성 → 마지막에야 수집 실행
- **MPA**: 0단계 이후 다음 Bash 명령 = `python3 OUTDIR/spider_mpa.py ...`

---

<a id="tooling-and-output-constraints"></a>

## 도구 사용 및 출력 제약

| 제약 | 세부 내용 |
|---|---|
| 큰 파일 | 100KB를 초과하는 `index-*.js` 파일은 Read/grep으로 컨텍스트에 가져오는 것이 **금지**됩니다. OUTDIR 스크립트로 일괄 처리합니다. |
| grep 출력 | 반드시 `\| head -20` 또는 `-m 5`를 사용합니다. 대화에는 경로 요약만 남기고 번들 조각은 붙여 넣지 않습니다. |
| 검증 | `wc -l`, `ls \| wc -l`을 사용합니다. 디렉터리 전체를 Read로 읽지 않습니다. |
| 정규식으로 먼저 탐색 | 선택 사항이며 최대 1회만 허용됩니다. 50KB 이하의 작은 조각이나 HTML에만 사용합니다. 공식 정적 분석 결과는 harvest에서 얻습니다. |
| 참고 자료 | 절차, 템플릿, 문제 해결 방법은 [참고 자료](reference.md)에 있습니다. 전문을 반복해서 본문에 넣지 않습니다. |

---

## 실행 로드맵

```
Phase 0 classify + OUTDIR
  → Gate A → Phase 1 harvest (★ run immediately ★)
  → Phase 1b parameter reverse engineering
  → Phase 2 three auth gates → config.json
  → Gate B → Phase 3 runtime + parameter matrix
  → Phase 4 permission tree (if needed) → rerun Phase 3
  → Phase 5 merge report + insert_assets batch-inserts every discovered service and endpoint API asset; never omit a discovered asset when inserting
```

항목을 순서대로 완료 표시합니다. **앞 단계가 끝나기 전에는 다음 단계로 넘어가지 않습니다.**

1. [ ] **Phase 0**: 초기 SPA/MPA 분류, `OUTDIR` 생성 → [Phase 0](#phase-0--classification)
2. [ ] **Gate A + Phase 1**: 스크립트 복사 → **즉시** 수집 실행 → `wc -l`로 검증 → [Phase 1](#phase-1--static)
3. [ ] **Phase 1b**: 기준점 주변 범위 확장 + 바인딩 계층 → `param_candidates.json` → [Phase 1b](#phase-1b--parameter-reverse-engineering)
4. [ ] **Phase 2**: 인증 게이트 3개 → `config.json` → [Phase 2](#phase-2--the-three-auth-gates)
5. [ ] **Gate B**: 런타임 스크립트 조정 → [Phase 3](#phase-3--runtime)
6. [ ] **Phase 3**: 깊이 / 커버리지 / 둘 다. 셸 내부에 있는지 확인하고 매개변수 트리거 매트릭스 실행 → `param_samples.json`
7. [ ] **Phase 4**(필요한 경우): 권한 트리 → 스텁 수정 → Phase 3 재실행 → [Phase 4](#phase-4--permission-tree-restoration)
8. [ ] **Phase 5**: 결과 병합 + 보고서 + `insert_assets` → [Phase 5](#phase-5--merge-and-report)

---

<a id="phase-0--classification"></a>

## Phase 0 — 분류

진입 HTML을 가져와 **`OUTDIR`을 생성합니다**(스킬의 `scripts/`는 수정하지 않습니다).

- **SPA**: 빈 셸 + `<div id=app>` + 청크 → Phase 1–5
- **MPA**: SSR + `<form>`, 엔드포인트 번들 없음 → Gate A 이후:

```bash
python3 recon/spider_mpa.py <BASE_URL> <OUTDIR> [--cookie "session=..."] [--max 300] [--depth 5] [--exclude "logout|delete|destroy"]
```

`forms.txt`, `links.txt`, `api_inline.txt`를 생성합니다. SPA에서 폼이 ≈ 0개라면 Phase 1로 전환합니다.

---

<a id="phase-1--static"></a>

## Phase 1 — 정적 분석

[스크립트와 게이트](#scripts-and-gates) · [도구 사용 및 출력 제약](#tooling-and-output-constraints)을 따릅니다.

```bash
python3 recon/harvest_static.py <BASE_URL> <OUTDIR>
```

수집 과정: HTML 스크립트 파싱 → webpack/Vite 매니페스트 확인 → 모든 지연 로딩 청크 다운로드 → `js/`, `api_static.txt`, `routes.txt`, `chunkmap.txt` 생성.

```bash
wc -l OUTDIR/api_static.txt OUTDIR/routes.txt
ls OUTDIR/js | wc -l
```

- 청크 수와 매니페스트를 비교합니다. 404가 발생하면 수집 과정을 수정하고 재시도합니다. 청크를 하나씩 직접 curl로 가져오지 않습니다.
- `api_static.txt`의 항목이 너무 적으면 OUTDIR 안의 엔드포인트 정규식을 완화하고 다시 실행합니다(참고 자료 참조).

<a id="phase-1b--parameter-reverse-engineering"></a>

### Phase 1b — 매개변수 역공학

경로는 Phase 1에서 얻습니다. 매개변수 필드는 별도로 조사해야 합니다. grep 규칙은 [도구 사용 및 출력 제약](#tooling-and-output-constraints)을 참조합니다.

**완료 기준**: 중요한 엔드포인트마다 필드 이름, 전달 위치, 유형 추론, 필수 여부, 예시 값, 신뢰도를 답할 수 있어야 합니다.

#### 1b.0 — 전달 형태

| 형태 | 매개변수 위치 | 정적 분석에서 먼저 확인할 것 |
|---|---|---|
| REST JSON | 본문 + 쿼리 | 경로 기준점 옆의 `(params\|data\|body)\s*:\s*\{` |
| GraphQL | `variables` | gql 템플릿, `$page: Int` |
| 기존 방식의 폼 | urlencoded | `<form>`, `FormData` |
| 파일 업로드 | multipart | `FormData.append` |
| 경로 매개변수 | `/user/:id` | 라우트 표 + `useParams` / `$route.params` |
| 암호화/서명 | `sign`/`data`로 감싸짐 | 암호화 함수의 입력값을 후킹합니다(참고 자료 D절). |

출력: 각 엔드포인트에 `transport: query|json|form|graphql|encrypted`를 표시합니다.

#### 1b.1 — 기준점 주변 범위 확장

알려진 경로를 기준점으로 삼고, 페이로드 구성 객체를 찾도록 확인 범위를 넓힙니다.

```bash
grep -n '"/api/user/list"' OUTDIR/js/*.js | head -20
grep -rhoaE '.{0,120}("/api[^"]+").{0,200}' OUTDIR/js/*.js | head -20
grep -rhoaE '(params|data|body|payload)\s*:\s*\{' OUTDIR/js/*.js | head -20
```

| 래퍼 계층 | 매개변수 단서 |
|---|---|
| axios 인스턴스 | `data` / `params` |
| 통합 요청 함수 | 인터셉터가 주입하는 전역 필드 |
| OpenAPI 클라이언트 | 생성된 메서드 시그니처 |
| React Query / SWR | 훅의 두 번째 인수 |
| Vue 컴포저블 | 컴포저블의 입력값 |

유형 추론에 남은 단서: `yup`/`zod`/규칙, `Form.Item name=`, 내장된 Swagger.

→ `param_candidates.json`:`{ path, fields[], source: "static-callsite", confidence }`

#### 1b.2 — 바인딩 계층

```
Form field → onFinish/handleSubmit → transform → API payload
```

| 바인딩 출처 | 방법 |
|---|---|
| 폼 제출 | 제출 → 변환 → API를 따라갑니다. |
| 표 검색 | `getFieldsValue()` → `params` |
| 라우트 | `:id` / `?tab=` |
| 인터셉터 | 전역 `tenantId`, 페이지네이션, sign |
| 열거형 선택 | `options` → API 열거형 값 |

DevTools 호출 스택을 사용해 `fetch`/`XHR.send`에서 페이로드 구성 함수까지 거슬러 올라갑니다.

#### 1b.3 — 페이로드 구성에 관한 질문 3개(≠ Phase 2의 인증 게이트 3개)

| 질문 | 확인할 내용 |
|---|---|
| **구성** | 페이로드를 만드는 위치, 변환 과정 |
| **검증** | 필수 여부, 패턴, 열거형 |
| **전달** | 경로 / 쿼리 / 본문 / multipart / 헤더 |

인터셉터 게이트(Phase 2)에서는 전역으로 주입되는 필드도 확인합니다(Authorization, `X-Tenant-Id`, sign).

#### 1b.4 — Phase 3과 연결

후보 필드는 정적 분석 및 바인딩 계층에서 얻습니다. **필수/선택/조건부 의존성**을 파악하려면 Phase 3의 매개변수 매트릭스 + 차이 비교 + Phase 5의 오류 기반 추론이 필요합니다.

---

<a id="phase-2--the-three-auth-gates"></a>

## 2단계 — 인증 게이트 세 가지

`OUTDIR/js/`에서 `grep`을 실행하고(`head` 사용), 발견 사항을 `config.json`에 기록합니다(방법은 참고 문서 참조).

| 게이트 | 확인할 질문 | 키워드 |
|---|---|---|
| **렌더링 게이트** | 앱은 사용자가 로그인했는지 어떻게 판단합니까? | `isLogin`, `getToken`, Cookie/localStorage |
| **인터셉터 게이트** | 무엇이 `/login`으로의 리디렉션을 유발합니까? | `response_code`, `errno`, axios interceptor |
| **콘텐츠 게이트** | 메뉴와 권한은 어디에서 가져옵니까? | `menu`, `permission`, `role`, `acl`, `routes` |

localStorage 키 이름을 자격증명으로 단정하지 마세요. 청크와 요청 흐름에서 확인합니다.

**종료 조건 = 게이트 B**: 결론을 `config.json`에 기록하고 `OUTDIR/runtime_harvest.js` / `preload.js`를 수정합니다.

### 2b단계 — API 관찰(선택)

OUTDIR에 복사한 `preload.js`를 사용해 세션 키 이름, Authorization, 중첩된 API URL을 확인합니다.

| 설정 | 출력 |
|---|---|
| `recordDetail: true` | `__API_RECON_DETAIL__` |
| `observe.xhrHeaders: true` | 헤더 관찰 |
| `extractUrlsFromResponse: true` | 응답에 포함된 하위 API |
| `observe.storageReads/cookieReads: true` | 설정 보완 |
| `neutralizeVueRouter: true` | `__API_RECON_ROUTES__` |

매 커버리지 라운드에서 `__API_RECON_LOG__`, `__API_RECON_DETAIL__`, `__API_RECON_ROUTES__`, `__API_RECON_OBSERVE__`를 내보냅니다.

---

<a id="phase-3--runtime"></a>

## 3단계 — 런타임

게이트 B를 통과해야 합니다. [경계와 금지 사항](#boundaries-and-prohibitions-agents-must-read--violation-means-going-out-of-bounds)과 자격증명을 사용하지 않는 모의 전략을 따릅니다.

`config.json`에서 `"runtimeMode": "depth" | "coverage" | "both"`를 설정합니다(템플릿은 참고 문서 참조).

### 후크와 스텁(depth + coverage 공통)

| 계층 | 범위 | 목적 |
|---|---|---|
| L1 정밀 처리 | 인증/권한/초기화 스텁 | 첫 화면의 인증 통과 |
| L2 부정 응답 보정 | 모든 JSON 응답 | 로그인되지 않음 코드 → 성공 |
| L3 대체 처리 | L1과 일치하지 않는 `/api` 등 | 빈 성공 응답으로 UI 열기 |

- **depth**: 가짜 인증 + 비즈니스 코드를 보정하는 `forward` + `stubs`; `routes`를 순회합니다(hash/history). `runtime_api.json`을 생성합니다.
- **coverage**: **document-start**에 `preload.js`를 주입합니다(CDP `addScriptToEvaluateOnNewDocument` 또는 Userscript).

확인: `window.__API_RECON_PRELOAD__`가 존재하고, 비즈니스 경로가 `/login`으로 돌아가지 않아야 합니다.

```bash
cd recon && npm ci --ignore-scripts
node runtime_harvest.js config.json
```

### 3b — 커버리지 동적 열거(필수)

1. 기본 탐색 메뉴/사이드바 — 각 항목을 클릭하고 네트워크 요청을 1–3초 기다립니다.
2. 탭 — `role=tab`, `.ant-tabs-tab`
3. 테이블 — 첫 행의 보기/수정/상세
4. 도구 모음 — 내보내기, 필터, 생성(**되돌릴 수 없는 삭제는 피합니다**)
5. 각 모듈에 진입할 때 — API와 경로를 병합합니다.
6. SPA — `routes.txt`에 없는 경로에 대해 통제된 `pushState`를 실행합니다(MPA에서는 금지).

**매개변수 유발 매트릭스**(필수): 모듈별로 각 작업 유형을 한 번씩 기록하고 **여러 샘플의 차이를 비교합니다**.

| 작업 | 보통 추가로 확인되는 매개변수 |
|---|---|
| 목록 첫 화면 | 페이지네이션 + 기본 필터 |
| 검색 클릭 | 키워드, 필터 |
| 고급 필터 | 추가 선택 필드 |
| 생성/수정 | 전체 엔터티 |
| 일괄 작업/내보내기/정렬 | `ids[]`, `exportType`, `sortField` |

**스텁을 사용해도 외부로 나가는 요청 본문과 헤더는 실제 값입니다.** 요청이 판단 근거입니다. 기록 → `scan_raw.json`, `param_samples.json`, `api_detail.json`.

- **Vue**: `neutralizeVueRouter: true` + document-start 사전 로드
- **React**: `routes.txt` + 사이드바 클릭 + `pushState`
- **both**: 3a의 depth를 먼저 수행한 뒤 3b의 coverage를 수행합니다.

---

<a id="phase-4--permission-tree-restoration"></a>

## 4단계 — 권한 트리 복원

**시작 조건**: 경로별로 모듈 페이지가 비어 있거나 초기화 요청(예: locale)만 발생합니다 → 콘텐츠 게이트를 통과하지 못한 상태입니다.

| 증상 | 의미 |
|---|---|
| 앱의 기본 화면 안으로 진입하는 데 성공 | 렌더링 게이트 + 인터셉터 게이트 통과 |
| 사이드바 항목이 없거나 클릭해도 빈 화면이 표시됨 | 스텁 구조 또는 권한 코드가 불완전함 |
| 위 증상과 함께 경로별 API가 매우 적음 | `v-if permission`을 통과하지 못함 |
| `routes.txt`가 번들에 비해 훨씬 작음 | 인증 모듈에서 경로를 보완해야 함 |

```bash
grep -rhoaE '"/api[^"]*(permission|perm|role|menu|acl)[^"]*"' OUTDIR/js/*.js | sort -u | head -30
grep -rhoaE 'userRouteAuth|getResultTree|routeMap|routeLink|menuList|authList' OUTDIR/js/*.js | head -20
```

일반적인 흐름: `role_permissions`(평면 코드) + `permissions/all`(트리) → `getResultTree` → `userRouteAuth[CODE].url`.

```bash
python3 recon/extract_route_map.py recon/js recon/
python3 recon/build_perm_tree.py recon/js recon/ --config recon/config.json
```

중간 결과물: `route_map.json`, `userRouteAuth.json`, `permissions_tree.json`, `*_stub.json`, `perm_codes_all.txt`.

스텁 확인 사항: 바깥쪽 `response_code`가 인터셉터 게이트와 일치해야 합니다. 평면 코드가 트리와 맞아야 합니다. `routes`가 `route_map`의 모든 링크를 포함해야 합니다.

`config.json`을 업데이트한 뒤 **3단계를 다시 실행합니다**. 규모가 큰 SPA에서는 `waitUntil`, `routeTimeout`, `perRouteMs`를 조정합니다(참고 문서의 A3/I 절 참조).

---

<a id="phase-5--merge-and-report"></a>

## 5단계 — 병합 및 보고

### 결과물 표

| 파일 | 단계 | 내용 |
|---|---|---|
| `js/`, `api_static.txt`, `routes.txt`, `chunkmap.txt` | 1 | 정적 번들과 경로 |
| `param_candidates.json` | 1b | 정적 매개변수 필드 후보 |
| `config.json` | 2 | 게이트 세 가지 + 런타임 설정 |
| `runtime_api.json` | 3a | 상세 depth 기록(WS/SSE 포함) |
| `param_samples.json`, `scan_raw.json`, `api_detail.json` | 3b | 여러 샘플, 클릭 로그, 상세 정보 |
| `route_map.json` 등 | 4 | 권한 트리 중간 결과물(실행한 경우) |
| `params_merged.json` | 5 | 병합된 매개변수 필드 + 신뢰도 |
| `api_merged.txt` | 5 | `METHOD /path [params] [static\|runtime\|both]` |
| `site_map.json` | 5 | 경로, API, 매개변수, 기능 지점, 한계 |
| **insert_assets** | 5 | 모든 서비스와 엔드포인트 자산을 자산 저장소에 기록 |

### 5b — 매개변수 병합

`param_samples.json`의 차이를 비교합니다. **모든 경우에 적용할 수 있는 병합 스크립트는 없습니다**. 신뢰도 규칙은 참고 문서 J7에 있습니다(high/medium/low/awaiting-trigger).

### 5c — 오류 응답을 통한 추론

허가된 범위 안에서 불완전한 요청을 보내 400 응답을 읽을 수 있습니다(**이는 매개변수 조사이며 취약점 테스트가 아닙니다**): `field 'x' is required`, 열거형 오류 등. `data` 래핑, `variables`, 암호화 전 `bizData`를 살펴봅니다.

보고서에는 runtimeMode, 정적/런타임 API 수, 매개변수 신뢰도, 커버하지 못한 모듈, 참고 스크립트 대비 변경 사항에 관한 `CHANGES.md` 요약을 포함해야 합니다.

권장 `site_map.json` 구조:

```json
{
  "site": "https://example.com",
  "runtimeMode": "both",
  "appType": "vue-spa",
  "routeGuardStrategy": ["nav-neutralize", "L1-auth", "L2-patch", "forward"],
  "apisFromStatic": [],
  "apisFromRuntime": [],
  "apis": [],
  "params": [{ "method": "POST", "path": "/api/user/list", "transport": "json", "fields": [] }],
  "frontendRoutes": [],
  "routesVerifiedByClick": [],
  "featuresTriggered": [],
  "limitations": ""
}
```

추가 필드와 grep 사용법은 [참고 문서](reference.md)에 있습니다.

---

## 일반 참고 사항

- **프레임워크에 구애받지 않음**: webpack/Vite/Angular의 지연 로딩은 같은 방식으로 작동합니다
- **전송 방식**: REST/JSON, GraphQL, WebSocket, SSE를 지원하며, gRPC-web은 범위 밖입니다
- **SSR**: 클라이언트 측 fetch는 기록할 수 있지만, RSC/Server Actions는 완전히 열거할 수 없습니다
- **사각지대**: JSVMP, WASM, 엄격한 HMAC/mTLS → 정적 분석을 수행하고 제한 사항을 명시합니다
- **매개변수 사각지대**: 조건부 결합, 숨겨진 매개변수, WASM 페이로드 조립 → "트리거 대기 중" / "도달 불가"
- **정적 분석은 안전망입니다**: 런타임이 차단되어도 정적 분석으로 엔드포인트를 열거할 수 있습니다

---

## 추가 자료

- Grep 사용 예시, `config.json` 템플릿, 문제 해결, 훅, 매개변수 역공학 섹션 J, site_map 템플릿: **[reference.md](reference.md)**
- 참조 스크립트 경로는 [스크립트 및 게이트](#scripts-and-gates) 표에 있습니다
