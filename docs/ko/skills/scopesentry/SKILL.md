---
name: scopesentry
description: "ScopeSentry MCP를 통해 보안 스캔 플랫폼(프로젝트, 작업, 템플릿, 자산, 노드)을 관리합니다. 스캔 생성, 자산 조회, 스캔 결과 확인 등 ScopeSentry 작업이 필요할 때 이 스킬을 사용합니다."
mcps: ScopeSentry
---

> 이 문서는 [skills/scopesentry/SKILL.md](../../../../skills/scopesentry/SKILL.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# ScopeSentry MCP 사용 가이드

ARTEX의 MCP 통합을 통해 외부 **ScopeSentry 인스턴스**에 연결된 배포 환경을 위한 가이드입니다.

## 1. 준비

### 1.1 서비스에 접속할 수 있는지 확인

- 기본 웹 인터페이스: `http://<host>`
- MCP 엔드포인트: `http://<host>/mcp` (앞단에 리버스 프록시나 프런트엔드 프록시가 있다면 실제 `/mcp` 주소를 사용합니다)

### 1.2 API Key 생성

1. 브라우저에서 ScopeSentry 웹 인터페이스에 로그인합니다
2. **API Key** 관리 페이지에서 키를 생성합니다(또는 관리자가 제공한 엔드포인트를 통해 생성합니다)
3. 반환된 `ssk_...` 문자열을 저장합니다(**한 번만 표시됩니다**)

### 1.3 ARTEX에서 MCP 서버 설정

ARTEX에는 **Asset Sync**와 **System -> MCP**가 공유하는 기본 `ScopeSentry` HTTP MCP 자리표시자가 포함되어 있습니다.
- **UI Asset Sync(스캔을 직접 가져올 때 권장)**: **Asset Sync -> ScopeSentry**를 열고 MCP URL(`http://<your-host>:8082/mcp`)과 `X-API-Key`(`ssk_your-key`)를 입력한 다음 **Save & enable**을 클릭합니다. 그러면 프로젝트와 스캔 작업을 ARTEX Companies/Assets로 바로 가져올 수 있습니다.
- **또는 System -> MCP에서 설정**: 기본 제공 `ScopeSentry` 서버를 수정하거나 HTTP/Streamable HTTP 서버를 추가하고 다음을 입력합니다.
  - **Name**: `ScopeSentry`
  - **URL**: `http://<your-host>:8082/mcp`
  - **Headers**: `X-API-Key: ssk_your-key` (또는 `Authorization: Bearer ssk_your-key`)
- ScopeSentry를 조회할 에이전트에서 이 스킬을 활성화합니다(또는 MCP 서버를 직접 연결합니다).

ARTEX에서는 MCP 도구 이름 앞에 서버 접두사 `mcp__<server>__<tool>`이 붙습니다(기본값은 `mcp__ScopeSentry__<tool>`이며, 예를 들면 `mcp__ScopeSentry__list_assets`와 `mcp__ScopeSentry__list_tasks`입니다. ARTEX의 기본 제공 `list_assets` 또는 `list_tasks` 도구와 혼동하지 마세요).

---

## 2. 도구 개요


| 도구                      | 용도                |
| ---------------------- | ----------------- |
| `mcp__ScopeSentry__list_projects`        | 태그별로 묶인 프로젝트 트리(프로젝트 ID 포함) |
| `mcp__ScopeSentry__list_projects_data`   | 이름으로 검색할 수 있는 페이지별 프로젝트 목록 |
| `mcp__ScopeSentry__get_project`          | 프로젝트 상세 정보 |
| `mcp__ScopeSentry__create_project`       | 프로젝트 생성 |
| `mcp__ScopeSentry__list_tasks`           | 스캔 작업 목록 |
| `mcp__ScopeSentry__get_task`             | 작업 상세 정보 |
| `mcp__ScopeSentry__list_scan_templates`  | 스캔 템플릿 목록 |
| `mcp__ScopeSentry__get_scan_template`    | 템플릿 상세 정보 |
| `mcp__ScopeSentry__list_plugin_modules`  | 스캔 파이프라인 모듈 이름 |
| `mcp__ScopeSentry__list_plugins`         | 사용 가능한 플러그인(해시, 기본 매개변수 포함) |
| `mcp__ScopeSentry__create_scan_template` | 스캔 템플릿 생성 |
| `mcp__ScopeSentry__create_scan_task`     | 스캔 작업 생성 |
| `mcp__ScopeSentry__list_assets`          | 모든 유형의 자산 조회(페이지별 목록) |
| `mcp__ScopeSentry__count_assets`         | 자산 수 집계(`/api/assets/common/total`) |
| `mcp__ScopeSentry__get_asset_detail`     | 자산 또는 취약점 상세 정보 |
| `mcp__ScopeSentry__add_asset_tag`        | 자산에 태그 추가 |
| `mcp__ScopeSentry__list_nodes`           | 스캔 노드 목록 |


매개변수는 각 도구의 MCP 설명(스키마)을 참고합니다. `mcp__ScopeSentry__list_assets`와 `mcp__ScopeSentry__count_assets`는 검색 및 필터 구문이 같으므로, 자산을 조회하기 전에 `mcp__ScopeSentry__list_assets`의 설명을 읽습니다.

전체 개수를 알아야 할 때는 `mcp__ScopeSentry__count_assets`를 사용합니다(웹의 페이지별 전체 개수 엔드포인트에 대응합니다). 개수만 세기 위해 `mcp__ScopeSentry__list_assets`의 모든 페이지를 조회할 필요는 없습니다.

---

## 3. 일반적인 작업 흐름

### 3.1 프로젝트별 자산 조회

사용자나 문맥에 **이미 프로젝트 제약이 있다면**, `filter.project`를 포함해 범위를 좁히고 여러 프로젝트에 걸친 데이터가 너무 많아 응답이 느려지는 일을 피합니다. 프로젝트가 명시되지 않았다면 프로젝트 필터는 필수가 아닙니다.

1. `mcp__ScopeSentry__list_projects` 또는 `mcp__ScopeSentry__list_projects_data`로 대상 프로젝트의 **ObjectID**(`id` / `children[].value`)를 가져옵니다
2. `filter.project`를 `mcp__ScopeSentry__list_assets`에 전달합니다(**프로젝트의 표시 이름이 아닌 ID여야 합니다**)

```json
{
  "asset_type": "asset",
  "pageIndex": 1,
  "pageSize": 20,
  "search": "domain=^example.com",
  "filter": {
    "project": ["<project-ObjectID>"]
  }
}
```

### 3.2 스캔 작업 생성

1. `list_nodes`로 온라인 노드 이름을 가져옵니다
2. `list_scan_templates` 또는 `create_scan_template`로 템플릿 **ObjectID**를 가져옵니다
3. `create_scan_task`: `name`과 `node`는 필수이며, `template`에는 템플릿 이름이 아닌 템플릿 ID를 넣습니다

**대상 출처 `targetSource`(웹 UI와 동일):**

| targetSource | 설명 | 필수 매개변수 |
| --- | --- | --- |
| `general` | 직접 입력한 대상 | `target` |
| `project` | 프로젝트에서 대상 읽기 | `project` (프로젝트 ObjectID 배열) |
| `asset` | 웹 자산 저장소 검색 | `search`; 선택 사항: `project`, `filter`, `targetNumber` |
| `RootDomain` | 루트 도메인 저장소 검색 | `search`; 선택 사항: `project`, `filter`, `targetNumber` |
| `subdomain` | 하위 도메인 저장소 검색 | `search`; 선택 사항: `project`, `filter`, `targetNumber` |
| `UrlScan` | URL 스캔 결과 검색 | `search`; 선택 사항: `project`, `filter`, `targetNumber` |
| `*Source` (예: `subdomainSource`) | 자산 페이지의 "select/search"를 통해 생성 | `targetTp=search`일 때 `search`를 사용하고, `targetTp=select`일 때 `targetIds`를 사용합니다 |

**예시 — 루트 도메인을 직접 스캔:**

```json
{
  "name": "example-subdomain-collection",
  "node": ["node-1"],
  "template": "<template-ObjectID>",
  "targetSource": "general",
  "target": "example.com\nfoo.com",
  "project": ["<project-ObjectID>"]
}
```

**예시 — 하위 도메인 저장소에서 스캔 계속하기(이전 작업 이름으로 필터링):**

```json
{
  "name": "example-port-and-vulnerability",
  "node": ["node-1"],
  "template": "<follow-up-module-template-ObjectID>",
  "targetSource": "subdomain",
  "search": "task==\"example-subdomain-collection\"",
  "project": ["<project-ObjectID>"]
}
```

### 3.3 루트 도메인의 전체 정보 수집(2단계 권장)

입력이 **루트 도메인**이고 **전체 정보 수집**이 필요하면, 전체 파이프라인을 한 번에 실행하지 말고 스캔을 두 번 실행합니다.

**이유:** 분산 작업은 **개별 대상** 단위로 배정됩니다. 루트 도메인이 대상이면, 해당 대상이 배정된 노드가 그 노드에서 발견한 모든 하위 도메인에 후속 모듈을 계속 실행합니다. 이로 인해 부하가 불균형해지고 속도가 느려지거나 오류가 발생하기 쉽습니다.

**권장 방법:**

1. **1단계 — 하위 도메인 수집만 수행**
   - `targetSource`: `general`
   - `target`: 모든 루트 도메인(여러 줄)
   - 템플릿: `SubdomainScan`과 `SubdomainSecurity`만 활성화합니다(하위 도메인 스캔 + 하위 도메인 탈취 점검).
   - `get_task`로 작업이 끝날 때까지 기다립니다.

2. **2단계 — 후속 모듈 실행**
   - `targetSource`: `subdomain`
   - `search`: `task=="<stage-1-task-name>"`(작업 이름과 정확히 일치)
   - 필요하면 `project`로 범위를 좁힙니다.
   - 템플릿: 포트 스캔, 자산 매핑, 취약점 스캔 등(`SubdomainScan`은 생략할 수 있습니다).
   - 하위 도메인이 각각 독립적인 대상으로 노드에 배정되어 병렬 처리 효율이 높아집니다.

웹 UI의 "Subdomain" 자산 페이지에서 작업 이름으로 필터링한 뒤 "Create task from subdomains"를 사용해도 결과는 같습니다.

```mermaid
flowchart LR
  A[Root domain list] --> B[Stage 1: general + SubdomainScan]
  B --> C[Subdomains stored]
  C --> D[Stage 2: subdomain + task==stage-1 task name]
  D --> E[Port/asset/vulnerability modules]
```

### 3.4 스캔 템플릿 만들기

1. `list_plugin_modules` → 모듈 이름 목록
2. `list_plugins`(`module`로 필터링 가능) → 각 플러그인의 `hash`와 기본 `parameter`
3. `create_scan_template`: `modules`를 사용해 "모듈 → 플러그인 해시 배열"을 지정합니다.

---

## 4. 자산 조회(`mcp__ScopeSentry__list_assets` / `mcp__ScopeSentry__count_assets`)

`mcp__ScopeSentry__count_assets`는 `mcp__ScopeSentry__list_assets`와 동일한 `asset_type`, `search`, `filter`를 받습니다. `{ "total": N }`을 반환하며, 웹 엔드포인트 `/api/assets/common/total`에 대응합니다.

```json
{
  "asset_type": "subdomain",
  "search": "task==\"some-task-name\"",
  "filter": {"project": ["<project-ObjectID>"]}
}
```

**성능 팁(`mcp__ScopeSentry__list_assets` / `mcp__ScopeSentry__count_assets` 공통):** 프로젝트 조건이 있으면 `filter.project`로 범위를 좁히는 것이 좋습니다. `search`에서는 인덱스가 적용된 필드에 `==` 일치 또는 `^` 접두어 일치를 사용하고([4.3](#43-search-expressions) 참조), 응답을 느리게 하는 대규모 `=` 퍼지 검색은 피합니다. 프로젝트 정보가 없으면 프로젝트 필터는 필수가 아닙니다.

`filter.project`를 지원하는 유형은 [4.4](#44-filter-exact-filtering)의 표를 참조합니다.

### 4.1 자산 유형 `asset_type`

`asset`, `RootDomain`, `subdomain`, `app`, `mp`, `UrlScan`, `SensitiveResult`, `DirScanResult`, `crawler`, `vulnerability`, `PageMonitoring`, `IPAsset`, `SubdomainTakerResult`

별칭 예: `web`→asset, `vuln`→vulnerability, `ip`→IPAsset, `url`→UrlScan

### 4.2 매개변수


| 매개변수                      | 설명                                      |
| ------------------------ | --------------------------------------- |
| `pageIndex` / `pageSize` | 페이지 구분, 기본값은 1 / 20 |
| `search`                 | 검색 표현식(다음 절 참조) |
| `filter`                 | 정확 일치 필터 JSON(다음 절 참조) |
| `sort`                   | UrlScan과 DirScanResult에서만 `length` 기준 정렬을 지원합니다. |
| `sid`                    | SensitiveResult 전용: 민감 정보 탐지 규칙 이름 |


`search`와 `filter`는 **함께 사용할 수 있습니다**.

<a id="43-search-expressions"></a>

### 4.3 search 표현식

사용자 정의 DSL(**SQL이 아님**):


| 연산자 | 의미 | 인덱스 | 예 |
| ---- | ---- | ---- | --------------------------- |
| `=`  | 퍼지 일치(정규식) | 인덱스 사용 안 함 | `domain=example` |
| `==` | 정확 일치 | **인덱스 사용** | `port==443` |
| `!=` | 제외 | — | `port!="80"` |
| `&&` | AND | — | `domain==example.com && port==443` |
| `||` | OR | — | `title=admin || body=login` |


**인덱스와 연산자:** `domain`, `ip`, `port`, `title` 등의 필드에는 인덱스가 있지만, **`==` 정확 일치** 또는 **값이 `^`로 시작하는 접두어 일치**(예: `domain=^example.com`)만 인덱스를 사용합니다. **`=`는 정규식 퍼지 일치로 처리되어 인덱스를 사용할 수 없으며**, 데이터셋이 크면 느려집니다.

**모든 유형에 공통인 search 필드:** `tag`, `task`(작업 이름), `rootDomain`

**project는 search에 넣을 수 없습니다**(유효하지 않거나 `&&`와 함께 사용하면 오류가 발생합니다). 프로젝트는 `filter.project`로 필터링합니다.

**유형별 주요 search 필드:**


| asset_type           | 필드 |
| -------------------- | ----------------------------------------------------------------------------------- |
| asset                | domain, ip, port, service, app, title, statuscode, icon, banner, type, body, header |
| RootDomain           | domain, icp, company                                                                |
| subdomain            | domain, ip, type, value                                                             |
| app                  | name, icp, company, category, description, url, apk                                 |
| mp                   | name, icp, company, category, description, url                                      |
| UrlScan              | url, input, source, resultId, type                                                  |
| SensitiveResult      | url, sname, body, info, md5                                                         |
| DirScanResult        | url, statuscode, redirect, length                                                   |
| vulnerability        | url, vulname, matched, request, response, level                                     |
| crawler              | url, method, body, resultId                                                         |
| PageMonitoring       | url, hash, diff, response                                                           |
| IPAsset              | ip, domain, port, service, webServer, app                                           |
| SubdomainTakerResult | domain, value, type, response                                                       |


**search 예:**

- `domain==www.example.com && port==443`(정확 일치, 인덱스 사용)
- `domain=^example.com`(접두어 일치, 인덱스 사용)
- `ip==192.168.1.1`
- `task=="some-task-name"`
- `level==high`(vulnerability)
- `statuscode==200`(DirScanResult)

`=`는 `title=admin`처럼 일부 문자열을 포함하는 항목을 퍼지 검색해야 할 때만 사용합니다(인덱스를 사용하지 않으므로 프로젝트 등의 조건과 함께 사용해 범위를 좁히는 것이 좋습니다).

<a id="44-filter-exact-filtering"></a>

### 4.4 filter 정확 필터링

JSON 객체를 사용합니다. 같은 키에 여러 값을 넣으면 **OR**, 서로 다른 키를 사용하면 **AND**로 처리합니다.

**프로젝트가 정해져 있으면 `project`를 우선 사용합니다:** 사용자나 문맥에서 이미 프로젝트를 지정했고 asset_type이 `project`를 지원한다면 범위를 좁히기 위해 포함합니다. 프로젝트 정보가 없으면 필수는 아닙니다.


| 필터 키 | 의미 | 값 참고 사항 |
| ------------ | -------- | -------------------------------------------------------- |
| `project`    | 소유 프로젝트 | **ObjectID**. `mcp__ScopeSentry__list_projects` / `mcp__ScopeSentry__list_projects_data`로 확인합니다 |
| `task`       | 원본 작업 | **작업 이름**. `mcp__ScopeSentry__list_tasks`의 `name`입니다 |
| `port`       | 포트 | 예: `"443"` |
| `service`    | 서비스/프로토콜 | 예: `"https"` |
| `app`        | 애플리케이션 핑거프린트 | 예: `"Nginx"` |
| `icon`       | 아이콘 해시 | |
| `statuscode` | HTTP 상태 코드 | 주로 asset에 사용합니다 |
| `status`     | 상태 | UrlScan/DirScan의 HTTP 코드 또는 취약점/민감 정보의 처리 상태입니다 |
| `level`      | 취약점 심각도 | critical / high / medium / low / info |
| `type`       | 유형 | 예: 하위 도메인 레코드 유형 A, CNAME |
| `color`      | 민감 정보 규칙 색상 | SensitiveResult |
| `sname`      | 민감 정보 규칙 이름 | SensitiveResult |
| `tags`       | 태그 | |


**유형별 사용 가능한 필터 키:**


| asset_type                            | 필터 키 |
| ------------------------------------- | --------------------------------------------------------------- |
| asset                                 | project, port, service, app, icon, statuscode, type, task, tags |
| RootDomain                            | project, tags                                                   |
| subdomain                             | project, type, task, tags                                       |
| app / mp                              | project, tags                                                   |
| UrlScan                               | status, tags                                                    |
| DirScanResult                         | status, tags                                                    |
| SensitiveResult                       | status, color, sname, tags                                      |
| crawler                               | project, task, tags                                             |
| vulnerability                         | project, level, status, task, tags                              |
| PageMonitoring / SubdomainTakerResult | tags                                                            |
| IPAsset                               | project, port, service, app                                     |


**필터 예시:**

```json
{"project": ["<project-ObjectID>"], "port": ["443"]}
```

**결합 쿼리 예시:**

```json
{
  "asset_type": "asset",
  "search": "domain=^baidu && port==443",
  "filter": {"project": ["<project-ObjectID>"]},
  "pageIndex": 1,
  "pageSize": 10
}
```

**참고 사항:**

- 프로젝트 조건이 있으면 지원되는 경우 `filter.project`를 포함합니다. 프로젝트 문맥이 없으면 선택 사항입니다
- `filter.project`에 프로젝트 표시 이름을 넣지 않습니다
- 알려진 값에는 `==`, 접두사에는 `^`를 사용합니다. 큰 테이블에서는 부담이 큰 `=` 퍼지 매칭을 피합니다
- UrlScan의 HTTP 상태는 `filter.status`에 넣습니다. DirScanResult는 search에서 `statuscode==200`을 사용할 수 있습니다
- SensitiveResult를 규칙 이름으로 찾으려면 `search`에 `sname=rule-name`을 사용하거나 `filter.sname`을 사용합니다

### 4.5 정렬(sort)

**UrlScan**과 **DirScanResult**만 지원합니다:

```json
{"length": "ascending"}
```

다른 유형은 `sort`를 무시하고 기본 시간순 정렬을 사용합니다.

---

## 5. 스캔 템플릿 모듈 이름

`TargetHandler`, `SubdomainScan`, `SubdomainSecurity`, `PortScanPreparation`, `PortScan`, `PortFingerprint`, `AssetMapping`, `AssetHandle`, `URLScan`, `WebCrawler`, `URLSecurity`, `DirScan`, `VulnerabilityScan`, `PassiveScan`

---

## 6. 문제 해결


| 증상 | 해결 방법 |
| --------- | -------------------------------------------------- |
| MCP 도구가 없음 | URL과 API Key를 확인하고 ScopeSentry가 실행 중인지 확인합니다 |
| 401 / 403 | API Key를 다시 만들거나 교체합니다 |
| 자산을 찾을 수 없음 | `filter.project`가 ObjectID인지 확인합니다. 프로젝트를 search에 넣지 않습니다 |
| 템플릿/작업 생성 실패 | `template`에는 템플릿 ObjectID를 넣어야 합니다. `node`에는 온라인 노드 이름을 넣습니다 |
| 쿼리가 느리거나 멈춤 | 프로젝트가 있으면 `filter.project`를 추가합니다. search에서는 인덱싱된 필드에 `==` 또는 `^` 접두사를 사용하고 `=`는 제한적으로 사용합니다. `pageSize`를 줄입니다 |


---
