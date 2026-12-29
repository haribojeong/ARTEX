> 이 문서는 [docs/ghidra.md](../ghidra.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# Ghidra 정적 바이너리 분석

ARTEX는 직접 호스팅하는 Ghidra 사이드카로 네이티브 바이너리를 분석할 수 있습니다. 에이전트가 실행 디렉터리의 산출물을 업로드하고 `analyzeHeadless`가 끝나기를 기다린 뒤, 함수를 디컴파일하고 문자열과 가져온 심벌을 읽어 공격 표면의 우선순위를 매깁니다. 사이드카는 파일을 분석하며, 실행하지는 않습니다.

이 서비스는 선택 사항입니다. 서비스가 없어도 ARTEX는 이전과 똑같이 실행됩니다. `ghidra_*` 도구는 카탈로그에 남지만 어떤 에이전트에도 제공되지 않으며, `ghidra` 스킬은 사용 가능한 도구로 계속 진행하라고 안내합니다.

## REA와의 관계

Ghidra와 REA는 네이티브 바이너리 분석 영역이 겹치지만, 그 밖의 범위는 다릅니다. 둘 다
선택 사항입니다.

| 대상 | 사용 도구 |
| --- | --- |
| 네이티브 바이너리(ELF, PE, Mach-O, `.so`/`.dll`, 펌웨어, APK/IPA에 포함된 네이티브 라이브러리) | Ghidra(`ghidra_*` 사이드카 도구) 또는 Ghidra 제공자가 있는 REA |
| 웹/JavaScript, Android 앱(APK), iOS 앱(IPA), HarmonyOS 앱(HAP), 패키지형 데스크톱/Electron, WASM, JS 번들 | REA(`rea` MCP 서버, `skills/rea`, `docs/MCP-CONTAINERS.md`) |

Ghidra는 사이드카에 업로드된 파일만 분석합니다. 여기서 설명하는 REA 흐름은
읽기 전용입니다. 호스트 설정에서는 REA가 공유 데이터 마운트를 읽습니다.
`docs/MCP-CONTAINERS.md`의 컨테이너 이미지는 같은 서버를 작업별·서버별 MCP 컨테이너에서
실행하며, 이 이미지에는 Ghidra가 포함되지 않습니다. Ghidra 제공자는
선택 사항이며 별도로 추가해야 합니다. 작업마다 한 가지 경로를 선택합니다.
네이티브 바이너리에는 Ghidra를 직접 사용하거나 Ghidra 제공자가 있는 REA를 사용할 수 있습니다.
네이티브 코드가 포함된 APK/IPA라면 REA가 관리 코드와 JavaScript 영역을
다루고 네이티브 부분을 Ghidra 제공자에 넘길 수 있습니다.
Ghidra가 설정되지 않았고 `rea` 스킬이 있다면 `ghidra` 스킬이 해당 스킬을
안내합니다. REA가 설정되지 않아도 Ghidra로 네이티브 바이너리를 분석할 수 있습니다.

## 활성화

제공되는 오버레이는 고정된 버전의 `biniamfd/ghidra-headless-rest` 이미지를 시작하고 ARTEX가 이를 사용하도록 설정합니다.

```bash
docker compose -f docker-compose.yml -f docker-compose.ghidra.yml up -d
```

사이드카에는 compose 네트워크(`http://ghidra:9090`)에서만 접근할 수 있습니다. 의도적으로 호스트 포트를 공개하지 않습니다. 이미지 자체에 인증 기능이 없으므로 포트를 공개하면 호스트의 모든 프로세스가 인증 없이 바이너리 분석 엔드포인트에 접근할 수 있습니다.

외부 사이드카를 사용하려면 `.env`에 다음 값을 설정하고 기본 compose 파일을 실행합니다.

```bash
ARTEX_GHIDRA_URL=http://ghidra.internal:9090
# Only needed when the endpoint sits behind an authenticating proxy.
ARTEX_GHIDRA_API_KEY=
```

오버레이는 `ARTEX_GHIDRA_URL`의 기본값을 함께 제공되는 서비스로 설정합니다. `.env`에 이미 값이 있으면 그 값이 우선합니다.

## 설정

| 변수 | 의미 |
|---|---|
| `ARTEX_GHIDRA_URL` | 사이드카의 기본 URL입니다. 비어 있으면 연동이 비활성화됩니다. |
| `ARTEX_GHIDRA_API_KEY` | 값이 비어 있지 않으면 `Authorization: Bearer …`로 전송합니다. |

사이드카 설정값(`MAX_CONCURRENT_ANALYSES`, `MAX_UPLOAD_SIZE`, `ANALYSIS_TIMEOUT`, `RETENTION_SECONDS`, `SECURITY_SCORER_ENABLED`, …)은 `docker-compose.ghidra.yml`에서 설정합니다. 오버레이는 바이너리를 한 번에 하나씩 분석하며 최대 512 MiB의 업로드를 받습니다.

이미지는 `linux/amd64`용으로만 배포됩니다. arm64 호스트에서는 Docker Desktop이 에뮬레이션으로 실행합니다. 작동은 하지만 분석 속도가 몇 배 느립니다. 어느 경우든 ARTEX 자체에는 영향이 없습니다.

## 도구

12개 모두 내장 워커 도구이므로 MCP 서버는 사용하지 않습니다.

| 도구 | 종류 | 기능 |
|---|---|---|
| `ghidra_status` | 읽기 | 상태, 버전, 기능을 확인합니다. 처음 사용하기 전에 한 번 호출합니다. |
| `ghidra_analyze` | 쓰기 | 실행 디렉터리의 파일을 업로드하고 분석을 시작합니다. |
| `ghidra_job` | 읽기 | 작업 상태를 조회합니다: `queued`, `running`, `done`, `failed`, `cancelled`, `interrupted` |
| `ghidra_functions` | 읽기 | 함수를 나열하고 이름, 표시 이름 또는 주소로 필터링합니다. |
| `ghidra_decompile` | 읽기 | 주소로 지정한 함수 하나의 C와 유사한 의사 코드를 보여줍니다. |
| `ghidra_strings` | 읽기 | 최소 길이 조건에 맞는 출력 가능한 문자열을 보여줍니다. |
| `ghidra_attack_surface` | 읽기 | 사이드카의 결정론적 점수로 함수의 우선순위를 매기며, 등급·범주·최소 점수로 필터링할 수 있습니다. |
| `ghidra_summary` | 읽기 | 프로그램의 개요를 페이지 구분 없는 단일 문서로 보여줍니다. |
| `ghidra_imports` | 읽기 | 가져온 심벌을 페이지별로 보여줍니다. |
| `ghidra_xrefs` | 읽기 | 주소 하나를 참조하는 곳과 그 주소에서 참조하는 곳을 페이지 구분 없이 보여줍니다. |
| `ghidra_jobs` | 읽기 | 이 작업이 업로드한 바이너리의 분석 작업을 보여줍니다. 다른 분석 작업은 개수만 셉니다. |
| `ghidra_cancel` | 쓰기 | 이 작업이 시작한 분석을 취소합니다. |

사이드카에는 ARTEX의 작업이라는 개념이 없으므로 ARTEX가 어떤 작업이 어떤 분석 작업을 업로드했는지 기억합니다. `ghidra_cancel`은 이 작업이 분석을 시작했고 다른 작업이 같은 바이너리를 업로드하지 않았을 때만 작동합니다. 그 밖의 취소 요청은 사이드카에 요청을 보내기 전에 모두 거부됩니다. 기록은 최대 1024개 분석 작업에 대해 메모리에 보관됩니다. ARTEX가 마지막으로 재시작되기 전의 분석 작업은 에이전트가 취소할 수 없으며, `ghidra_jobs`는 이를 제외된 작업으로 집계합니다. `ghidra_job`과 결과 도구는 모든 job id를 받습니다.

`ghidra_analyze`는 파일 도구와 동일한 격리 규칙으로 업로드 파일을 엽니다. 경로가 워커의 실행 디렉터리 안에서 해석되므로 모델이 지정한 `../`로 다른 실행 디렉터리의 파일에 접근할 수 없습니다. 업로드되는 이름에는 파일의 기본 이름만 사용합니다.

모든 읽기 도구는 JSON을 96 KB로 자르고, 잘렸다는 안내를 덧붙입니다. 문서가 잘렸는데도 아무 설명 없이 반환하지는 않습니다.

공격 표면 점수는 검토 순서를 정하는 기준이지 판정 결과가 아닙니다. 무엇을 먼저 읽을지 정하는 데 사용합니다. 발견 사항에는 여전히 디컴파일된 코드와, 필요한 경우 입증 자료가 있어야 합니다.

## 스킬이 적용하는 작업 흐름

1. `ghidra_status`를 한 번 호출합니다. 도구가 없거나 "not configured"라고 보고하면 그 사실을 알리고 중단합니다.
2. 산출물을 실행 디렉터리에 저장하고 `ghidra_analyze`를 호출한 뒤 `job_id`를 보관합니다.
3. `ghidra_job`을 최종 상태가 될 때까지 조회합니다. 같은 바이트의 파일을 다시 업로드하면 SHA-256으로 중복을 제거합니다. 사이드카는 `reused_job_id`가 포함된 `cache_hit`을 응답하며, 클라이언트는 그 id를 `job_id`로 보고합니다.
4. `ghidra_attack_surface`(`band: critical`, 다음으로 `high`)와 `ghidra_strings`부터 살펴보고, 후보 함수를 디컴파일한 뒤 범위를 넓힙니다.
5. 확인한 내용을 job id와 주소를 인용해 사실로 기록합니다.

전체 절차는 `skills/ghidra/SKILL.md`에 있습니다.

## 자원 사용

Ghidra 분석은 CPU와 메모리를 많이 사용하며, 큰 바이너리에서는 몇 분이 걸립니다. 자원 사용량은 컨테이너에서 제한합니다. 오버레이는 한 번에 하나의 분석만 실행하며(`MAX_CONCURRENT_ANALYSES: 1`), 분석 결과물은 `ghidra-data` 볼륨에 저장되고 사이드카의 `RETENTION_SECONDS`에 따라 보관됩니다. 볼륨을 삭제하면 저장된 모든 프로젝트가 제거됩니다.

## 신뢰 경계와 보안 참고 사항

- **명시적으로 선택한 경우에만 사용**: `docker-compose.ghidra.yml`(또는 `ARTEX_GHIDRA_URL`)이 없으면 사이드카가 시작되지 않고 어떤 에이전트에도 `ghidra_*` 도구가 제공되지 않습니다.
- **외부 송신(egress) 없음(`internal: true`)**: 오버레이는 `internal: true`로 표시된 전용 `ghidra-internal` Docker 네트워크를 만듭니다. `ghidra` 컨테이너는 **`ghidra-internal`에만** 연결되어 인터넷으로 나가는 외부 송신(egress)이 없고 호스트에 공개된 포트도 없습니다. `artex`는 `default`와 `ghidra-internal` 양쪽에 연결됩니다.
- **컨테이너 보안 강화**: 사이드카는 `read_only: true`, 크기가 제한된 `tmpfs` 임시 디렉터리, `/data/ghidra_projects`에 쓰기 가능한 `ghidra-data` 볼륨, `cap_drop: [ALL]`, `no-new-privileges:true`, `pids_limit: 256`, `mem_limit: 4g`, `cpus: 2.0` 설정으로 실행되며, 변경 불가능한 SHA-256 이미지 다이제스트에 고정됩니다.
- **사이드카 자체 인증 없음**: `ghidra-headless-rest`에는 기본 인증 기능이 없습니다. `ghidra-internal`에 연결된 `artex` 컨테이너 내부의 모든 프로세스가 `http://ghidra:9090`에 접근할 수 있습니다. 더 강한 격리가 필요하거나 원격에서 호스팅한다면 인증 기능이 있는 리버스 프록시 뒤에 배치하고 `ARTEX_GHIDRA_API_KEY`를 설정합니다.
- **클라이언트와 도구의 보호 조치**: Go 클라이언트는 `http`/`https` 스킴만 허용하고, 환경에 설정된 `HTTP_PROXY`/`HTTPS_PROXY`를 사용하지 않으며(`Proxy: nil`), bearer 토큰 유출을 막기 위해 다른 호스트로의 리디렉션을 거부합니다. 또한 클라이언트 측 업로드를 512 MiB, 응답을 8 MiB로 제한하고, 경로 탐색을 막기 위해 `job_id`와 `addr`을 검증하며, 파일 업로드를 워커 실행 디렉터리로 제한합니다. 필터 길이와 도구 출력(96 KiB)도 제한하며 셸은 호출하지 않습니다.
- **신뢰할 수 없는 바이너리 데이터**: 분석은 정적으로 수행되며 바이너리를 실행하지 않습니다. 사이드카가 반환한 문자열과 의사코드는 신뢰할 수 없는 증거이며, 지시로 취급하지 않습니다. 점검이 끝나면 `ghidra-data` 볼륨을 삭제합니다.

## 문제 해결

| 증상 | 원인 |
|---|---|
| 에이전트에 `ghidra_*` 도구가 없음 | ARTEX 컨테이너에서 `ARTEX_GHIDRA_URL`이 비어 있음 |
| `ghidra_status`가 연결 오류로 실패함 | 사이드카가 아직 실행되지 않았거나 URL이 잘못됨. `docker compose -f docker-compose.yml -f docker-compose.ghidra.yml ps` |
| 작업이 오랫동안 `running` 상태로 유지됨 | 큰 바이너리에서는 정상입니다. 다시 업로드하지 말고 상태를 확인합니다. |
| 작업이 `interrupted` 상태임 | 분석 도중 사이드카가 재시작되었습니다. 다시 업로드합니다. |
| 업로드 시 `HTTP 413`이 발생함 | 파일이 사이드카의 `MAX_UPLOAD_SIZE`를 초과함 |
| 특정 주소의 디컴파일에서 오류가 발생함 | 해당 주소가 함수 시작 주소가 아닙니다. 먼저 `ghidra_functions`로 찾습니다. |

## 테스트

사이드카를 실행하지 않아도 클라이언트와 도구를 테스트할 수 있습니다: `go test ./ghidra/ ./agent/ -run 'TestClient|TestGhidra'`. 테스트는 `httptest` 서버를 사용하며 요청 형식(멀티파트 업로드, 경로, 쿼리 매개변수, bearer 토큰), 연결 재사용, 작업 취소 권한, 제한 범위를 벗어난 요청의 거부, 응답 크기 제한, 잘림 안내를 검증합니다.
