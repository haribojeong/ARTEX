---
name: greybox-source
description: "허가받은 대상 저장소에서 애플리케이션 코드를 실행하지 않고 HTTP 경로, 인증 단서, 개수에 상한을 두고 비밀 값을 가린 정적 싱크(sqli, rce, ssrf, path_traversal, deserialization, ssti, open_redirect, xss, hardcoded_secret)를 결정적인 방식으로 추출한 뒤, ingest_source_surface로 ARTEX 커버리지 프런티어 셀을 생성합니다."
---

> 이 문서는 [skills/greybox-source/SKILL.md](../../../../skills/greybox-source/SKILL.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# greybox-source: 오프라인 웹 소스 표면 추출

허가받은 웹 대상의 소스 코드가 워커 작업 공간에 있다면, 파일을 수동으로 읽기 전에 간결하고 결정적인 `artex.source_surface.v1` JSON 문서를 추출한 뒤 `ingest_source_surface`에 전달합니다.

## 작업 절차

1. 작업 공간의 소스 디렉터리에서 외부 의존성이 없는 오프라인 추출 스크립트를 실행합니다. 이 스크립트는 대상 코드를 실행하지 않고, 빌드 및 의존성 디렉터리(`.git`, `node_modules`, `vendor`, `dist`, `build`, `.venv`, `__pycache__`, `target`)를 건너뛰며, 소스 루트 밖을 가리키는 심볼릭 링크를 거부하고, 파일·경로·싱크 수에 상한을 두며, 일치하는 비밀 값은 `[REDACTED]`로 가립니다.

```sh
python3 "${SKILL_DIR}/scripts/extract_source_surface.py" ./src -o source_surface.json
jq '{repo_name, languages, stats, routes_count: (.routes | length), sinks_count: (.sinks | length)}' source_surface.json
```

2. 실행 중인 대상의 `target_host`(선언된 작업 범위에 이미 포함된 호스트 이름 또는 `http(s)` 기본 URL)와 다음 입력 중 정확히 하나를 지정해 `ingest_source_surface`를 호출합니다.
   - 추출한 `artex.source_surface.v1` JSON 문서를 전달할 `surface_json`(패널 호스트가 샌드박스 파일을 직접 읽을 수 없는 워커 컨테이너에서 실행할 때 권장) 또는 작업 공간 기준 상대 `path`.
   - 또는 Python 스크립트를 실행해 JSON 파일을 만드는 대신, 소스 디렉터리에 도구 호스트가 직접 접근할 수 있다면 작업 공간 기준 상대 `source_dir`을 전달합니다(Go 추출기를 직접 실행합니다).

   - `target_host`는 선언된 작업 범위를 기준으로 확인하며, 확인에 실패하면 처리를 중단합니다. `ingest_source_surface`는 `task_scope` 행을 추가하거나 범위를 확장하지 않습니다.
   - 발견한 경로, 인증으로 보호되지 않은 경로, 개수에 상한을 두고 내용을 가린 `file:line` 싱크를 요약하는 `source_surface` 사실 하나를 기록합니다.
   - 커버리지 모드에서는 정적 싱크에 대한 `source:<kind>` 벡터와 엔드포인트에 대한 경로 단위 셀을 ARTEX의 표준 위험 영역(`injection`, `ssrf`, `authn_authz`, `idor_bola`, `business_logic`, `misconfig`, `secrets_leakage`)에 매핑해 `coverage_frontier` 셀을 생성하며, 기존에 완료된 모든 판정은 유지합니다.
   - 동일한 `(target_host, base_url, surface_hash, actor)`를 다시 수집할 때 사실이 이미 기록되어 있고 대기 중인 프런티어 셀 생성 작업이 없다면, `already_ingested: true`를 반환하고 처리를 끝냅니다. 커버리지 모드에서 아직 생성되지 않은 프런티어 후보가 남아 있다면(예: 앞서 커버리지 모드가 아닌 상태에서 실행했거나, 상한이 적용된 실행에서 `frontier_hash`를 기록하지 않은 채 일부 후보를 제외한 경우), 도구를 다시 호출하면 처리를 끝내는 대신 남은 셀의 생성을 시도합니다.

3. 기록된 `source_surface` 사실과 생성된 프런티어 셀을 활용해 코드 검토와 실제 대상 검증에 집중합니다.
   - 인증으로 보호되지 않은 경로(`auth_hint != "protected"`)와 객체 매개변수가 있는 경로(`idor_bola`, `authn_authz`)를 살펴봅니다.
   - 실제 대상을 테스트하기 전에 신뢰할 수 없는 입력에서 싱크까지 데이터가 흐르는지 확인하도록, `sinks`에 표시된 특정 `file:line` 위치만 엽니다.
   - 생성된 셀의 `surface`, `risk_area`, `vector`, `actor` 값을 정확히 그대로 사용해 `record_coverage`로 결과를 기록합니다.

## 안전과 증거

- 비밀 값 원문을 메모, 사실 또는 발견 사항에 붙여 넣지 않습니다. 모든 `hardcoded_secret` 코드 조각은 `[REDACTED]`로 대체합니다. `file:line` 위치와 심볼 이름만 인용합니다.
- 허가받은 점검에 속한 소스 트리에서만 추출기를 실행합니다.
- 정적 싱크는 우선 검토할 단서로 취급하며, 확인된 발견 사항으로 간주하지 않습니다. 발견 사항을 보고하기 전에 해당 싱크에 도달할 수 있는지와 그 영향을 검증합니다.
