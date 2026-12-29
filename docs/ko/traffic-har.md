> 이 문서는 [docs/traffic-har.md](../traffic-har.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# 트래픽 HAR 1.2 가져오기 및 내보내기

ARTEX는 캡처한 HTTP 트래픽을 **HAR 1.2** JSON 형식으로 가져오고 내보낼 수 있습니다. 운영자는 브라우저 DevTools나 외부 프록시에서 얻은 캡처를 Traffic 저장소로 가져오고, ARTEX에서 필터링한 일부 트래픽을 내보낼 수 있습니다.

두 경로 모두 `/api/traffic`의 다른 경로와 마찬가지로 표준 관리자 JWT(`Authorization: Bearer <token>`)가 필요하며, 트래픽 저장소를 사용할 수 없으면 `503`을 반환합니다.

---

## 가져오기: `POST /api/traffic/import/har`

### 요청 형식

HAR 1.2 JSON 문서를 HTTP 요청 본문에 그대로 담아 보냅니다(`Content-Type: application/json`). 표준 API JSON 본문 제한인 **32 MiB**가 적용되며, 이를 넘으면 `413 Request Entity Too Large`를 반환합니다.

```bash
curl -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @capture.har \
  http://127.0.0.1:8787/api/traffic/import/har
```

Traffic 페이지에는 **Import HAR** 파일 선택 기능도 있습니다. 이 기능은 `.har` / `.json` 파일을 읽어 같은 엔드포인트로 전송하고, 로딩·오류 상태와 건수 요약을 표시한 뒤 표를 새로고침합니다. 동일한 32 MiB 제한이 적용됩니다.

### 유효성 검사 및 오류 처리

다음 경우에는 이유를 명시한 `400 Bad Request`로 요청을 거부합니다.

- 본문이 비어 있거나 JSON 형식이 잘못된 경우(루트 객체 뒤에 내용이 더 있는 경우 포함),
- `log` 객체가 없는 경우,
- `log.version`이 `"1.2"`가 아닌 경우,
- `log.entries`가 없거나 `null`인 경우,
- `log.entries`가 가져오기 1회당 항목 상한인 `2000`개를 넘는 경우.

개별 항목의 형식이 잘못되어도(유효하지 않은 `startedDateTime`, HTTP(S)가 아닌 URL, 유효하지 않은 HTTP 메서드, CR/LF/NUL이 포함된 헤더·쿠키 이름이나 값, 허용 범위를 벗어난 상태 코드, 유효하지 않은 base64 또는 지원하지 않는 본문 인코딩) 가져오기 전체가 실패하지는 않습니다. 해당 항목은 `failed`에 집계하고 `errors`에 보고하며(오류 상세 정보는 최대 50개), 유효한 항목은 계속 가져옵니다. `:`로 시작하는 HTTP/2 의사 헤더(브라우저 DevTools의 `:authority` 또는 `:method` 등)는 문제없이 건너뜁니다.

### 응답

```json
{
  "imported": 12,
  "skipped": 3,
  "failed": 1,
  "truncated": false,
  "errors": [
    { "index": 4, "url": "notaurl", "reason": "invalid request url \"notaurl\"" }
  ]
}
```

### 결정적 ID, 왕복 변환 충실도 및 멱등성

- **ARTEX 내보내기(`_artexExchangeId`)**: ARTEX가 내보낸 모든 항목에는 저장된 교환 내역의 ID가 HAR 1.2 사용자 정의 필드 `_artexExchangeId`로 들어갑니다. 가져올 때 유효한 `_artexExchangeId`(`[A-Za-z0-9._:-]`, 1~128자)가 있으면 ARTEX는 이를 유지합니다. 따라서 같은 초에 기록된 서로 다른 두 ARTEX 교환 내역의 메서드, URL, 상태 코드, 본문이 모두 같아도 새 저장소로 가져올 때 한 행으로 합쳐지지 않습니다. 내보낸 데이터를 원본 저장소로 다시 가져와도 멱등성이 유지되어 `skipped`로 집계됩니다.
- **외부 HAR(`_artexExchangeId` 없음)**: 각 항목에는 내용을 기반으로 결정되는 ID가 부여됩니다.

```text
har-<hex(sha256(ts_unix_seconds + NUL + METHOD + NUL + canonical_url + NUL + status + NUL + sha256(req_body) + NUL + sha256(resp_body)))>
```

  `ts_unix_seconds`는 `startedDateTime`을 RFC 3339 형식으로 해석하고 UTC Unix 초 단위로 절삭한 값입니다(`exchanges.ts`와 동일). 같은 외부 HAR를 다시 가져오면 기존 ID는 건너뜁니다(`INSERT OR IGNORE`, 기존 핫 행이 항상 우선). 같은 외부 HAR에서 `(ts_unix_seconds, method, canonical_url, status, req_body, resp_body)`가 동일한 항목은 중복 제거됩니다. 첫 항목만 가져오고 중복 항목은 `skipped`에 집계합니다.

### 저장, 본문, 쿠키, `postData.params` 및 사용자 정보

- **URL 사용자 정보**: `request.url`의 `user:pass@` 사용자 정보는 저장, 인덱싱, 목록 표시, 내보내기 또는 오류 보고 전에 제거합니다(ARTEX의 자산 저장소와 동일).
- `host`는 `URL.Hostname()`에서, `url_template`은 `db.TemplatePath(URL.EscapedPath())`에서 생성합니다. `path`는 비워 둡니다.
- **본문 및 base64**: `response.content.text`와 `request.postData.text`는 `encoding`이 비어 있으면 원본 UTF-8 바이트로 저장하고, `"base64"`이면 표준 base64 방식으로 디코딩합니다. `request.postData.text`가 비어 있고 `request.postData.params`에 값이 있으면 ARTEX는 매개변수 순서를 유지하면서 `application/x-www-form-urlencoded` 형식의 본문을 재구성합니다.
- **쿠키 배열**: `request.headers`에 `Cookie` 헤더가 없고 `request.cookies`가 비어 있지 않으면 ARTEX는 `request.cookies`로 `Cookie` 헤더를 생성합니다. 마찬가지로 `response.headers`에 `Set-Cookie` 헤더가 없고 `response.cookies`가 비어 있지 않으면 `response.cookies`로 `Set-Cookie` 헤더를 생성합니다. 헤더가 이미 있으면 중복 생성하지 않고 그대로 유지합니다.
- `req_len`과 `resp_len`에는 실제 디코딩된 바이트 길이를 기록합니다.
- `content_type`은 `response.content.mimeType`에서 가져오며, 값이 없으면 응답의 `Content-Type` 헤더를 사용합니다.
- 본문이 인라인 저장 기준인 256 KiB를 넘으면 콘텐츠 주소 기반 blob 저장소(`_blobs/sha256/...`)에 저장하고 `blob_refs` 행을 만듭니다. 검색 가능한 텍스트 본문은 `ex_fts` 전문 검색 인덱스에 추가합니다. 프록시 캡처 및 `ImportArchive`와 동일합니다.

### 캡처 재작성 규칙은 적용되지 않습니다

HAR 가져오기는 MITM 캡처 프록시를 거치지 않고 트래픽 저장소에 직접 기록합니다. **가져온 교환 내역에는 캡처 재작성 규칙이 적용되지 않으며**, `exchange_rewrites` 행도 생성되지 않습니다. 가져온 행은 항상 `rewritten: false`입니다.

### 가져오기 제한

| 제한 | 기본값 | 초과 시 동작 |
|---|---|---|
| 원본 HTTP 요청 본문 | 32 MiB | `413 Request Entity Too Large` |
| HAR당 항목 수 | 2,000 | `400 Bad Request` |
| 디코딩된 요청·응답 본문의 총 바이트 수 | 32 MiB | 남은 항목 가져오기를 중단하고 `"truncated": true`로 설정합니다. 남은 항목은 `skipped`에 집계하고 `errors`에 설명 항목을 추가합니다. |

---

## 내보내기: `GET /api/traffic/export/har`

### 요청 및 필터

시간순으로 정렬된 `application/json` HAR 1.2 문서를 반환합니다(`Content-Disposition: attachment; filename="artex-traffic.har"`). 같은 초에 발생한 교환 내역은 기록하거나 가져온 순서를 유지합니다.

`GET /api/traffic`과 동일한 필터 파서와 SQL 조건식 생성기를 재사용하며, 다음 항목을 지원합니다.

- `host`, `method`, `path`, `status`, `q`, `body`, `rewritten` (`all` | `rewritten` | `original` | `true` | `false`), `resp_min`, `resp_max`, `since`, `until`.

`since`와 `until`은 선택 사항이며, 캡처 시각을 기준으로 양 끝값을 포함하는 범위입니다. 시간대가 명시된 RFC 3339 형식을 사용합니다. 예를 들면 `2026-06-01T08:00:00Z`입니다. 숫자형 시간대 오프셋은 URL 인코딩해야 합니다(예: `+02:00`을 `%2B02:00`으로 인코딩). 범위 값에는 저장소의 Unix 초 단위 정밀도가 적용되므로 소수점 이하 초는 절삭합니다. 두 값 중 하나만 사용할 수도 있습니다. 빈 값은 무시하고, 형식이 잘못된 타임스탬프는 `400 Bad Request`를 반환하며, 시작 시각이 종료 시각보다 늦으면 일치하는 교환 내역이 없습니다. 이 범위는 다른 필터와 함께 적용되며 목록, 목록의 일치 건수 합계, HAR 내보내기에 반영됩니다.

Traffic 페이지의 **Captured from** 및 **Captured until**
입력란은 브라우저의 현지 시간대를 사용하고 API 요청 시 UTC로 변환합니다.
**Export HAR**는 적용된 동일한 시간 범위를 사용하며, **Clear filters**를 누르면 이 범위가 제거됩니다.

### HAR 1.2 준수 및 알 수 없는 값을 나타내는 자리표시자

- `log.version`은 `"1.2"`이고 `log.creator`는 `{"name": "ARTEX", "version": "<build-version>"}`입니다.
- `startedDateTime`은 `exchanges.ts`를 바탕으로 UTC RFC 3339 형식으로 지정하며, `_artexExchangeId`에는 저장된 교환 ID가 들어갑니다.
- 요청과 응답 헤더는 저장된 원시 헤더(`req_head` / `resp_head`)에서 파싱합니다. ARTEX는 저장소에 없는 `serverIPAddress`나 헤더를 만들어 내지 않습니다.
- ARTEX가 기록하지 않는 필수 HAR 1.2 필드 값에는 측정값을 지어내는 대신 명시적인 **알 수 없음 자리표시자**를 넣습니다.
  - `entry.time`: `0`
  - `entry.cache`: `{}`
  - `entry.timings`: `{"send": -1, "wait": -1, "receive": -1}` (HAR 1.2 기준 알 수 없거나 사용할 수 없음)
  - `request.cookies`, `request.queryString`, `response.cookies`: `[]`
  - `request.headersSize`, `response.headersSize`: `-1` (HAR 1.2 기준 알 수 없음)
  - `response.redirectURL`: `""`
- 본문은 인라인 열이나 별도로 저장된 블롭에서 전체를 읽습니다. NUL 문자가 없고 유효한 UTF-8 본문은 일반 `text`로 내보내며, 바이너리 또는 UTF-8이 아닌 본문은 `encoding: "base64"`를 지정해 내보냅니다.

### 내보내기 제한, 가져오기 호환성 불변 조건 및 잘림 보고

| 제한 | 기본값 | `truncatedReason` |
|---|---|---|
| 내보내는 항목 | 1,000 | `max_entries` |
| 요청 및 응답의 원시 헤더와 본문 총합 | 20 MiB | `max_bytes` |
| 직렬화된 JSON 크기의 최종 제한 | 31 MiB | `max_bytes` |

**크기 제한 불변 조건**: `GET /api/traffic/export/har`가 생성하는 모든 HAR는 `POST /api/traffic/import/har`의 **32 MiB** HTTP 본문 제한(및 Traffic 페이지의 32 MiB 파일 제한) 안에 들어갑니다. 원시 헤더와 본문을 **20 MiB**로 제한하므로 최악의 경우 base64 확장(`4/3x ≈ 26.7 MiB`)에 JSON 구조를 더해도 32 MiB보다 충분히 작습니다. 직렬화된 JSON에도 명시적인 **31 MiB** 제한을 적용하므로 JSON 이스케이프가 많이 적용된 페이로드도 다시 가져올 때 `413` 오류를 일으키지 않습니다.

잘림은 절대 알리지 않고 넘어가지 않습니다. 내보낼 때마다 HTTP 응답 헤더와 HAR 1.2의 사용자 정의(`_` 접두사) `log` 필드 양쪽에 잘림 여부를 보고합니다.

- 헤더:
  - `X-ARTEX-HAR-Truncated: true|false`
  - `X-ARTEX-HAR-Truncated-Reason: max_entries|max_bytes` (잘린 경우)
  - `X-ARTEX-HAR-Exported: <count>`
  - `X-ARTEX-HAR-Matched: <total matching rows>`
- JSON (`log` 객체, 잘리지 않은 경우 생략):
  - `_truncated: true`
  - `_truncatedReason: "max_entries" | "max_bytes"`
  - `_totalMatched: <total matching rows>`
