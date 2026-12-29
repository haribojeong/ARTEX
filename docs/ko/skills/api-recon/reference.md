> 이 문서는 [skills/api-recon/reference.md](../../../../skills/api-recon/reference.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# api-recon — 참조 설명서

grep 활용 예시, `config.json` 템플릿, 문제 해결 방법을 설명합니다. 모든 grep은 `js/` 디렉터리를 대상으로 실행합니다. 번들이 한 줄로 되어 있다면 먼저 `js-beautify`나 `sed 's/}/}\n/g'`를 실행합니다. 보통은 앞뒤 문맥을 함께 출력하는 grep만으로도 충분합니다.

## 스크립트 참고 사항

`scripts/`의 모든 파일은 **참조 템플릿**이며, 실행 전에 대상 사이트에 맞게 수정해야 합니다. 일반적인 수정 사항은 다음과 같습니다.

| 스크립트 | 일반적인 수정 사항 |
|---|---|
| `harvest_static.py` | 엔드포인트 정규식, webpack/Vite 매니페스트 파싱, 마이크로 프런트엔드 publicPath, 재시도 횟수/동시 실행 수 |
| `runtime_harvest.js` | 필드 이름과 성공 값의 중립화, 스텁 매칭 규칙과 본문 구조, 경로 출처, WS 기록, `waitUntil`/`routeTimeout`/`proxy` |
| `preload.js` | `loginPathRe`, L1 스텁, `neutralize.fields`, `apiPattern`, L3 활성화 여부, `recordDetail`, `observe.*`, `neutralizeVueRouter` |
| `spider_mpa.py` | `--exclude`로 파괴적인 링크 제외, 쿠키, 깊이/최댓값, 동일 도메인 필터링 |
| `extract_route_map.py` | `routeMap` / `routeLink` 정규식, KEY 이름 규칙 |
| `build_perm_tree.py` | `userRouteAuth` 파싱, `ROOTS`/`PREFIX_PARENT` 계층 추정 규칙, 스텁의 최상위 필드 이름 |
| `config.json` | 위의 모든 사이트별 매개변수를 설정하는 단일 진입점 |

수정한 파일은 작업 디렉터리(예: `recon/`)에 넣고, 참조 스크립트와 비교해 구체적으로 무엇을 바꿨는지 보고서에 기록합니다.

---

## A. 세 가지 게이트 역공학

### A1. 렌더링 게이트 — "앱은 로그인 상태를 어떻게 판단합니까?"

```bash
grep -rhoaE '.{0,40}(isLogin|isAuthenticated|loggedIn|hasLogin|requireAuth)\b.{0,80}' js | head
grep -rhoaE 'function (getUser|getToken|getAuth)[0-9]?\([^)]*\)\{.{0,200}' js | head
grep -rhoaE '(localStorage|sessionStorage)\.getItem\("[^"]+"\)' js | sort -u
grep -rhoaE '(Cookies?|cookie)\.(get|load)\("[^"]+"\)' js | sort -u
grep -rhoaE '\batob\(|JSON\.parse\(|jwt|decode' js | head
```

`isLogin = f(getUser())` → `getUser = decode(storage.read(KEY))`로 이어지는 호출 관계를 찾은 뒤, **저장소 키**, **저장 위치**(Cookie 또는 localStorage), **인코딩 방식**을 확인합니다.

| 인코딩 | config에서 위조하는 방법 |
|---|---|
| 일반 텍스트 문자열 / `"1"` / 토큰 | `"value": "anything-truthy"` |
| `JSON.parse(x)` | `"value": "json:{\"id\":1,\"username\":\"admin\"}"` |
| `JSON.parse(atob(x))` | `"value": "b64json:{\"id\":1,\"username\":\"admin\"}"` |
| JWT | 서명되지 않았거나 `alg:none`인 JWT, 또는 번들에서 찾은 키로 서명한 JWT |
| 암호화됨(SM2/AES/RSA) | 하드코딩된 키를 찾습니다. 렌더링 게이트가 디코딩 가능한 데이터만 요구하면 위조할 수 있습니다. 그렇지 않으면 정적 분석으로 전환합니다. |

→ `cookies` / `localStorage`에 입력합니다.

### A2. 인터셉터 게이트 — "무엇이 /login으로의 리다이렉트를 유발합니까?"

```bash
grep -rhoaE '.{0,60}(interceptors\.response|axios|request\.use).{0,120}' js | head
grep -rhoaE '.{0,40}(response_code|errcode|errno|\bcode\b|\bret\b|\bstatus\b)\s*[=!]==?\s*[\-0-9]{1,4}.{0,60}' js | head -20
grep -rhoaE '.{0,40}(not logged in|please log in again|login has expired|unauthorized|login expired|authorized|token.{0,10}invalid).{0,40}' js | head
grep -rhoaE '.{0,30}(location\.href|router\.(push|replace)|navigate)\([^)]*login[^)]*\)' js | head
```

**필드 이름**, **성공 값**(보통 `0` 또는 `200`), **리다이렉트를 유발하는 실패 값**을 확인합니다. 잘못된 세션 값으로 검증합니다.

```bash
curl -sk -X POST -H 'Cookie: <fakekey>=junk' https://target/api/<protected> -d '{}' -H 'Content-Type: application/json'
```

→ `neutralize.fields` + `neutralize.success`에 입력합니다.

### A3. 콘텐츠 게이트 — "메뉴와 권한은 어디에서 가져옵니까?"

```bash
grep -rhoaE '"/api[^"]*(permission|perm|role|menu|acl|resource|nav)[^"]*"' js | sort -u
grep -rhoaE '.{0,30}(menus|permissions|menuList|routeList|authList|role_permissions)\b.{0,120}' js | head
grep -rhoaE 'userRouteAuth|getResultTree|routeMap|routeLink|hasPermission|checkAuth' js | head
grep -rhoaE '([A-Z_][A-Z0-9_]*):\{name:"[^"]*",link:"/[^"]+"\}' js | head
```

**데이터의 두 계층**(일반적인 기업용 백엔드):

| API | 일반적인 페이로드 | 사용처 |
|---|---|---|
| `.../role_permissions` | `{ permissions: string[], role_type }` | 경로 가드, 버튼 수준의 ACL |
| `.../permissions/all` | `tree[{ code, position, children }]` | 사이드바 메뉴 렌더링 |
| 번들 안의 `userRouteAuth` | `{ CODE: { url, name? } }` | 코드 → 프런트엔드 경로 |
| 번들 안의 `routeMap` | `{ KEY: { name, link } }` | 별칭 해석(webpack `o.DASHBOARD`) |

이 데이터를 사용하는 코드를 읽고 `getResultTree(tree, permissions)`가 어떻게 필터링하는지, `v-if` / `hasAuth(code)`가 어느 필드를 확인하는지 검증합니다.

**수동 위조**(소규모 사이트): 제한을 두지 않는 페이로드를 만들어 `stubs`에 넣습니다.

**전체 권한 트리 복원**(사이드바나 하위 모듈이 빈 상태로 남는 대규모 사이트): **I절**을 참조합니다.

---

## B. config.json 템플릿

```json
{
  "baseUrl": "https://target/",
  "runtimeMode": "both",
  "chromium": "/usr/bin/chromium",

  "cookies": [
    { "name": "auth", "value": "b64json:{\"id\":1,\"username\":\"admin\",\"role\":\"admin\",\"func\":{},\"permissions\":[\"*\"]}" }
  ],
  "localStorage": { "token": "faketoken", "isLogin": "1" },

  "neutralize": {
    "fields": ["response_code", "code", "errno", "ret", "status"],
    "success": 0,
    "flags": { "success": true, "message": "ok" }
  },
  "forward": true,
  "loginUrlPattern": "/login",
  "apiPattern": "/api/|/rest/|/graphql",

  "mockTier": "L1+L2",
  "recordDetail": true,
  "observe": {
    "storageReads": false,
    "cookieReads": false,
    "xhrHeaders": true
  },
  "neutralizeVueRouter": true,
  "stubs": [
    {
      "match": "permissions/all|/menu|role_permissions",
      "body": {
        "response_code": 0, "code": 0,
        "data": {
          "permissions": ["*"],
          "menus": [
            { "name": "dashboard", "path": "/dashboard", "show": true, "children": [] },
            { "name": "alert", "path": "/alert", "show": true, "children": [] }
          ]
        }
      }
    }
  ],

  "explore": {
    "clickTabs": true,
    "clickTables": true,
    "pushStateFallback": true,
    "maxMenuItems": 50
  },

  "routes": ["/dashboard", "/alert", "/asset", "/device", "/report", "/config", "/system"],
  "waitMs": 1500, "perRouteMs": 900, "headless": true,
  "waitUntil": "domcontentloaded",
  "routeTimeout": 12000,
  "proxy": "",

  "captureResponses": true, "recordWs": true, "respMax": 600
}
```

필드 참고 사항:
- `runtimeMode`: `depth`(Puppeteer), `coverage`(브라우저 MCP), `both`
- `cookies[].value` 접두사: `b64json:` → base64(JSON), `json:` → 원본 JSON, 접두사 없음 → 입력값 그대로 사용
- `forward: true`는 실제 요청을 전달하고 코드 필드를 다시 씁니다. `false`는 완전한 오프라인 스텁을 뜻합니다.
- `mockTier`: 커버리지 모드에서 preload가 활성화하는 단계입니다. 예: `L1+L2`, `L1+L2+L3`
- `routes`는 `routes.txt`에서 가져옵니다. 메뉴를 위조한 뒤에는 하네스가 `<a href>`를 자동으로 추가합니다.
- `captureResponses` / `recordWs`는 depth 모드에서만 적용됩니다.
- `waitUntil`: 대규모 SPA에서 `networkidle2`를 기다리다 멈추지 않도록 `domcontentloaded`를 사용합니다.
- `routeTimeout`: 경로별 `page.goto` 제한 시간(밀리초)입니다.
- `proxy`: Puppeteer의 `--proxy-server`입니다. `HTTP_PROXY` / `HTTPS_PROXY`를 설정할 수도 있습니다.

### B1. 이중 스텁 템플릿 (role_permissions + permissions/all)

```json
"stubs": [
  {
    "match": "role_permissions",
    "body": {
      "response_code": 0,
      "data": {
        "permissions": ["MONITOR", "MONITOR_ALERT", "THREAT", "ASSETS_RISK"],
        "role_type": "SUPER_ADMIN"
      }
    }
  },
  {
    "match": "permissions/all",
    "body": {
      "response_code": 0,
      "data": [
        {
          "code": "MONITOR",
          "position": 1,
          "children": [
            { "code": "MONITOR_ALERT", "position": 1, "children": [] }
          ]
        }
      ]
    }
  }
]
```

최상위 필드 이름(`response_code` / `code` / `data`)은 A2 인터셉터 게이트와 일치해야 합니다. `permissions`에는 트리의 모든 말단 코드가 포함되어야 합니다.

---

## C. 커버리지 모드: 프리로드 설정

`scripts/preload.js` 맨 위의 `CONFIG` 객체를 수정하거나, CDP 주입 전에 교체합니다.

```javascript
const CONFIG = {
  loginPathRe: /\/(login|signin)(\/|$|\?)/i,
  mockTier: 'L1+L2',
  forward: true,
  recordDetail: true,
  extractUrlsFromResponse: true,
  neutralizeVueRouter: true,
  observe: { storageReads: false, cookieReads: false, xhrHeaders: true },
  neutralize: { fields: ['response_code', 'code'], success: 0 },
  stubs: [ /* same as the config.json stubs */ ],
  apiPattern: /\/(api|apis|v\d+|dev|internal|graphql)\//i,
};
```

`window.__API_RECON_PRELOAD__ === true`이고 경로명이 안정적으로 유지되는지 확인합니다.

기록된 결과를 내보냅니다.

```javascript
JSON.stringify({
  apis: [...window.__API_RECON_LOG__],
  detail: window.__API_RECON_DETAIL__,
  routes: [...(window.__API_RECON_ROUTES__ || [])],
  observe: window.__API_RECON_OBSERVE__,
}, null, 2)
```

---

## D. 프리로드 / 런타임 후크 기능

프리로드(커버리지)와 runtime_harvest(깊이)에 내장된 브라우저 후크 기능과 그 커버리지입니다.

| 후크 기능 | API 탐색에 쓰이는 방식 | 커버리지 |
|---|---|---|
| fetch / XHR.open 후크 | 요청 URL과 메서드 기록 | ✅ `recordDetail` + `__API_RECON_LOG__` |
| XHR.setRequestHeader 후크 | Authorization 같은 헤더 탐색 | ✅ `observe.xhrHeaders` |
| localStorage/cookie 읽기 후크 | 세션 키 이름 확인 | ⚠️ 선택 사항인 `observe.storageReads/cookieReads` |
| Vue 라우트 수집 | frontendRoutes 채우기 | ✅ `__API_RECON_ROUTES__` (이미 로드된 라우트) |
| Vue 라우트 가드 무력화 / 로그인 리디렉션 차단 | 모듈을 열어 API 호출 유도 | ✅ `neutralizeVueRouter` + 네이티브 리디렉션 무력화 |
| React 라우트 수집 | 라우트 채우기 | ⚠️ 정적 분석 + 클릭; 전용 후크 없음 |
| 탐색 차단(로그인 경로) | 분석을 위해 페이지에 머무르기 | ⚠️ 로그인 경로만 차단하므로 업무 페이지 탐색에는 영향 없음 |
| 암호화 라이브러리(CryptoJS/SM 등) 후크 | 암호화된 매개변수 → 평문 API 본문 | ❌ 암호화 함수의 입력을 수동으로 후크해야 함; 결론을 설정에 기록 |
| 디버깅 방지 우회 | 우회하지 않으면 런타임에서 API가 기록되지 않음 | ❌ 수동으로 처리해야 함; 정적 분석은 여전히 작동 |

---

## E. 엔드포인트 추출 정규식(정적 분석 결과가 너무 적을 때)

`harvest_static.py`의 `extract_endpoints` 조건을 완화하거나 직접 추출합니다.

```bash
grep -rhoaE '"/[a-z][A-Za-z0-9_/\-]{3,}"' js | sort -u
grep -rhoaE '/api/[a-zA-Z0-9_./-]+' js | sort -u
```

---

## F. 문제 해결

| 증상 | 원인 → 해결 방법 |
|---|---|
| 정적 분석에서 API가 거의 나오지 않음 | 엔드포인트 표기 방식 불일치 → 정규식 완화(D절) |
| 청크 수가 매니페스트보다 훨씬 적음 | CSS 전용 청크이거나 배포되지 않은 청크입니다. 404는 이미 재시도했습니다 |
| 런타임에서 여전히 로그인 페이지가 표시됨 | 렌더링 게이트가 잘못됨 → A1의 키 이름, 컨테이너, 인코딩, 도메인을 다시 확인 |
| 셸에 들어갔지만 모듈이 비어 있음 | 콘텐츠 게이트 → 메뉴 위조(A3); `routes` 경로가 잘못되었을 수 있음 |
| 라우트마다 부트스트랩/로케일만 보임 | 권한 코드가 불완전함 → I절의 권한 트리 복원; `role_permissions` + `permissions/all` 이중 스텁 확인 |
| 사이드바에 항목이 있지만 하위 페이지가 비어 있음 | 트리에 중간 노드가 빠졌거나 코드가 `userRouteAuth`와 일치하지 않음 |
| 모든 API가 로그인으로 리디렉션됨 | 인터셉터 게이트 → `neutralize` 확인; 중첩 필드에는 확장된 순회 로직이 필요함 |
| WS 프레임이 0개임 | 사용자 상호작용 후에만 구독함; `perRouteMs` 늘리기 |
| 응답 본문이 비어 있음 | 실제 응답은 `forward: true`일 때만 존재함 |
| Chromium이 없음 | chromium을 설치하거나 `config.chromium` / `CHROMIUM` 설정 |
| 모의 응답이 많지만 계속 로그인으로 돌아감 | 후크가 너무 늦게 적용되었거나 `location.href` setter가 빠짐 → document-start + 프리로드 |
| 목록이 모두 비어 있음 | L3의 빈 배열은 정상임; 탭/설정/상세 화면을 계속 클릭 |
| Redux 액션을 라우트로 잘못 판단함 | get/set/change/clear/toggle/upload가 포함된 내부 경로 필터링 |
| Vue가 여전히 로그인으로 리디렉션함 | 프리로드가 document-start에서 실행되지 않음 → 주입 시점 변경; 또는 `neutralizeVueRouter: false`일 때 가드를 수동으로 제거 |
| 응답에는 URL이 있지만 로그에는 없음 | `extractUrlsFromResponse` 활성화; 또는 `__API_RECON_DETAIL__`에서 수동 추출 |
| Authorization 헤더 이름을 알 수 없음 | `observe.xhrHeaders` 활성화 또는 DevTools에서 요청 헤더 확인 |
| 런타임이 매우 느리거나 시간 초과됨 | `waitUntil: domcontentloaded`로 전환; `routeTimeout` 낮추기; `networkidle2` 사용하지 않기 |
| 프록시 연결 실패 | `proxy` / 환경 변수 확인; Puppeteer와 curl은 같은 프록시 포트를 사용해야 함 |

---

## G. 강화된 대상

서버가 세션을 단계별로 검증하는 경우(위조할 수 없는 서명된 쿠키, 스텁으로 대체할 수 없는 서버 렌더링 메뉴), 런타임이 셸에서 멈춥니다. 예상되는 동작은 다음과 같습니다.

- **엔드포인트 열거에는 정적 분석만으로 충분합니다** — 모듈 경로가 코드에 들어 있습니다
- 승인이 허용한다면 **실제 세션**으로 같은 하네스를 실행합니다. `forward: true`로 설정하고, 무력화는 필요하지 않으며, 실제 메서드/매개변수/응답을 수집합니다

---

## H. 단일 작업 체크리스트

1. 승인된 범위를 확인합니다
2. `scripts/harvest_static.py`를 **읽고** → 대상에 맞게 조정하고 → 실행한 뒤 → `api_static.txt`, `routes.txt`를 검토합니다
3. **1b단계**: 경로 앵커 주변 범위 확장 + 바인딩 계층 → `param_candidates.json`(J절)
4. A1/A2/A3를 역공학하여 사이트별 `config.json`을 작성합니다
5. 실행 전에 `runtime_harvest.js` / `preload.js`를 **읽고 조정합니다**
6. `runtimeMode=depth`: `npm ci --ignore-scripts`(`package-lock.json`에 지정된 버전을 설치) → 조정한 수집 스크립트를 실행합니다
7. `runtimeMode=coverage/both`: 조정한 프리로드를 document-start에서 주입 → 브라우저 MCP로 동적 열거 + **매개변수 트리거 매트릭스**
8. 모듈이 렌더링되지 않음 → **I절의 권한 트리 복원** → 스텁 수정 → 재실행
9. 여러 샘플의 매개변수 차이 비교 + 오류를 통한 추론 → `params_merged.json`
10. 병합 → `site_map.json` + `api_merged.txt`, 커버리지와 누락된 부분, 스크립트 변경 사항을 솔직하게 기록합니다

---

## I. 권한 트리 복원(4단계 심화)

간단한 `menus: [{ path, show: true }]`를 위조해도 작동하지 않고 하위 모듈이 여전히 마운트되지 않을 때 사용합니다.

### I1. 인증 모듈 찾기

```bash
grep -l 'userRouteAuth' js/*.js
grep -l 'routeMap\|routeLink' js/*.js
grep -rhoaE 'getResultTree|role_permissions|permissions/all' js | head
```

기록할 항목: **권한 API 경로**, **응답 필드 이름**, **이를 사용하는 청크 파일 이름**.

### I2. routeMap 추출

```bash
python3 scripts/extract_route_map.py recon/js recon/
# produces recon/route_map.json
```

`[!] no routeMap pattern found`가 표시되면 `extract_route_map.py`의 정규식을 완화하거나 수동으로 grep을 실행합니다.

```bash
grep -rhoaE '([A-Z_][A-Z0-9_]*):\{name:"[^"]*",link:"/[^"]+"\}' js | head -20
```

### I3. 권한 트리와 스텁 만들기

```bash
python3 scripts/build_perm_tree.py recon/js recon/ --config recon/config.json
```

스크립트 동작:
1. `userRouteAuth={MONITOR:{url:...},...}`를 파싱합니다(`He=o.DASHBOARD` 같은 webpack 별칭 포함).
2. `route_map.json`으로 별칭을 실제 경로에 연결합니다.
3. 코드 접두사로 부모를 추론합니다(`MONITOR_ALERT` → `MONITOR`).
4. `permissions_tree.json`, `permissions_all_stub.json`, `role_permissions_stub.json`을 출력합니다.
5. `--config`를 사용하면 `config.json`의 `stubs`를 자동으로 작성하고 `routes`를 확장합니다.

**대상에 맞게 조정합니다**(스크립트 상단):
- `DEFAULT_ROOTS`: 최상위 모듈 코드 목록
- `DEFAULT_PREFIX_PARENT`: `PREFIX_` → 부모 매핑
- `DEFAULT_EXTRA_PARENT`: 접두사 관계가 없는 고립 노드

### I4. 스텁 일관성 검증

```bash
# the number of permissions should be ≈ the number of userRouteAuth entries
wc -l recon/perm_codes_all.txt
# routes should cover every link in route_map
python3 -c "import json; m=json.load(open('recon/route_map.json')); r=set(json.load(open('recon/config.json'))['routes']); print('missing', [v['link'] for v in m.values() if v['link'] not in r])"
```

### I5. 런타임을 다시 실행하고 비교

```bash
node recon/runtime_harvest.js recon/config.json
# compare runtime_api.json entry counts before/after forging; check whether module APIs such as /attack and /asset appear
```

| 위조 전 | 위조 후(성공) |
|---|---|
| 경로마다 동일한 부트스트랩 호출 3~5개 | 경로에 따라 서로 다른 모듈 API가 호출됨 |
| `/api/locale/language`만 나타남 | `/api/web/...` 모듈 엔드포인트가 나타남 |
| `routes.txt`의 경로 수가 한 자릿수 | route_map에서 가져온 `routes`가 80~110개 이상 |

### I6. 여전히 실패한다면

- **커버리지 모드**: 사이드바와 탭을 클릭합니다. 상호작용한 뒤에야 권한 확인을 요청할 수 있습니다.
- **스텁 필드**: 실제 API(curl과 실제 세션 사용)의 중첩 구조를 스텁과 비교합니다.
- **추가 가드**: `hasPermission|checkRole|func.` 같은 버튼 수준의 검사를 grep으로 찾아 `role_permissions.permissions`를 확장합니다.
- **정적 분석 대안**: 모듈 API 경로는 여전히 `api_static.txt`에 있습니다. 런타임은 METHOD와 본문만 추가하며, 매개변수는 `param_candidates.json`과 기록된 샘플에 남습니다.

---

## J. 매개변수 역공학(1b / 5b / 5c단계)

**모든 상황에 적용되는 스크립트가 아닌 방법론입니다.** 경로에는 정규식을 사용하고, 매개변수에는 기준 문자열 주변 범위 확장, UI 바인딩 체인, 여러 샘플의 차이 비교, 오류를 통한 추론을 사용합니다.

### J1. 기준 문자열 주변 범위 확장 — 경로에서 페이로드 조립 객체 찾기

```bash
# anchor on a path known from Phase 1
grep -n '"/api/user/list"' js/*.js
grep -rhoaE '.{0,120}("/api[^"]+").{0,200}' js | head
grep -rhoaE '(params|data|body|payload)\s*:\s*\{' js | head
grep -rhoaE '(get|post|put|delete|patch)\([^,]+,\s*\{' js | head
```

### J2. 래퍼 계층과 전송 형식

```bash
# axios / unified request
grep -rhoaE '(axios|request)\.(get|post|put|delete|patch)\(' js | head
grep -rhoaE 'interceptors\.(request|response)' js | head

# GraphQL
grep -rhoaE '(query|mutation)\s+\w+|gql`|graphql\(' js | head
grep -rhoaE '\$[a-zA-Z_]+\s*:\s*(Int|String|Boolean|\[)' js | head

# FormData / multipart
grep -rhoaE 'FormData|\.append\(' js | head

# path parameters
grep -rhoaE 'path:\s*"/[^"]*:[^"]+"' js | head
grep -rhoaE 'useParams|route\.params|\$route\.params' js | head
```

### J3. 유효성 검사 게이트 — 필수 여부 / 형식 / 열거형

```bash
grep -rhoaE '(required|message|pattern|enum|validator)\s*:' js | head
grep -rhoaE 'yup\.|zod\.|async-validator|Form\.Item|a-form-item|el-form-item' js | head
grep -rhoaE 'rules\s*:\s*\[|name:\s*["\'][a-zA-Z_]+["\']' js | head
grep -rhoaE 'label.*value|options\s*:\s*\[' js | head
```

### J4. 바인딩 계층 — 폼 → API

```bash
grep -rhoaE 'onFinish|handleSubmit|getFieldsValue|validateFields' js | head
grep -rhoaE '(pick|omit|transform|dayjs|moment)\(' js | head
```

런타임에서 빈틈을 메우려면 DevTools → Network → 요청 → **Initiator**(호출 스택)로 이동한 뒤, `fetch`/`send`에서 페이로드 조립 함수까지 호출 스택을 거슬러 올라갑니다.

### J5. 암호화된 매개변수

```bash
grep -rhoaE 'encrypt|decrypt|sign|CryptoJS|sm2|sm3|sm4|RSA|AES' js | head
```

**암호문만 보고 필드를 추측하지 않습니다.** 암호화 함수의 **입력**을 후킹해 암호화 전의 평문 페이로드를 기록하고, 결론을 `config.json` / `param_candidates.json`에 작성합니다.

### J6. 매개변수 트리거 매트릭스(3단계 필수)

모듈마다 각 작업을 한 번씩 기록하고 요청 본문과 쿼리의 차이를 비교합니다.

| 작업 | 확인할 항목 |
|---|---|
| 목록 첫 화면 | 페이지네이션 기본값 |
| 검색 | 키워드, 필터 |
| 고급 필터 | 선택적 필드 |
| 생성/편집 | 전체 엔터티 |
| 일괄 처리/내보내기 | `ids[]`, `exportType` |
| 정렬/페이지 이동 | `sortField`, `order` |

결과물은 `param_samples.json`입니다: `[{ "path", "method", "action": "search", "body", "query", "headers" }]`

### J7. 신뢰도 기준

| 신뢰도 | 조건 |
|---|---|
| **높음** | 정적 호출 지점과 일관된 런타임 샘플 2개 이상 |
| **보통** | 정적 분석 결과만 있거나 런타임 샘플이 1개뿐임 |
| **낮음** | 두 번째 검증 없이 응답이나 오류에서 추론함 |
| **트리거 대기** | 필드는 정적 분석으로 확인했지만 UI/권한 경로를 실행한 적이 없음 |

### J8. 시나리오별 빠른 절차

| 시나리오 | 순서 |
|---|---|
| REST 목록 페이지 | J1 페이로드 객체 → J6 차이 비교 4회 → J3 규칙 |
| 생성/편집 폼 | J3 폼 이름 → J4 제출 체인 → 런타임에서 제출하고 일부러 필드를 비워 400 응답 확인 |
| GraphQL | J2 변수 선언 → 런타임에서 작업별 변수 기록 |
| 암호화된 본문 | J5 입력 후킹 → 암호화 전 필드가 실제 매개변수 |

### J9. api-recon 단계와의 대응

| api-recon | 매개변수 조사 |
|---|---|
| 1단계 정적 분석 | J1 앵커 범위 확장 |
| 2단계 A2 인터셉터 | 전역으로 주입되는 필드(tenantId, sign) |
| 3단계 런타임 | J6 트리거 매트릭스 + `param_samples.json` |
| 4단계 권한 트리 | 모듈마다 양식이 다름 → 충분한 권한이 있어야 모든 필드가 나타남 |
| 5단계 병합 | `params_merged.json` + 신뢰도; 단일 샘플만으로 필수/선택 여부를 확정하지 않음 |

### J10. 문제 해결

| 증상 | 해결 방법 |
|---|---|
| 정적 분석에서 찾은 필드 이름이 런타임에는 나타나지 않음 | “트리거 대기”로 표시합니다. 권한 트리를 완성하고, 고급 필터를 클릭하고, 연결된 선택 메뉴의 각 옵션을 시도합니다 |
| 같은 경로에서 본문 형태가 다름 | 정상입니다. `action`마다 항목을 하나씩 기록하고 스키마를 억지로 병합하지 않습니다 |
| 스텁 응답은 가짜지만 매개변수가 필요함 | **외부로 나가는 요청을 확인합니다.** 본문과 헤더를 살펴보고 스텁 응답에서 추론하지 않습니다 |
| 400 오류가 중첩 필드를 가리킴 | 바깥쪽 래퍼인 `data`/`bizData`/`variables`를 확인합니다 |
| GraphQL에 작업 이름만 표시됨 | `variables` JSON을 펼치고 정적 분석으로 `$var: Type`을 찾습니다 |

---
