---
name: gsc-sast
description: 대상 소스 코드, Git 저장소, 의존성 매니페스트 또는 빌드 산출물이 노출되면 GSC MCP를 호출해 SAST/SCA/시크릿 스캔을 수행하고, PoC로 검증할 수 있는 코드 수준의 발견 사항을 생성합니다.
---

> 이 문서는 [skills/gsc-sast/SKILL.md](../../../../skills/gsc-sast/SKILL.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# GSC SAST — 정적 코드 스캔

**GSC 인스턴스를 배포한** 사용자를 위한 문서입니다. GSC를 MCP로 연결하면 ARTEX 에이전트가 침투 테스트 중 발견한 **코드 자산**을 정적 보안 스캔할 수 있습니다. 이를 통해 외부 표면(recon/DAST)과 코드 내부 문제 사이의 공백을 메웁니다.

`GSC_ALLOWED_ROOTS`는 스캔할 수 있는 경로를 제한하며, `scan_repo`는 그 아래의 디렉터리만 허용합니다. 설정하지 않으면 GSC의 기본 정책이 적용됩니다. 프로덕션에서는 명시적으로 설정합니다.

## 0. 사전 요구 사항

GSC는 공개 Docker 이미지(엔진 + MCP 서비스 + PoC 샌드박스)로 제공됩니다. 이미지를 통해 배포하며, 소스 체크아웃이나 추가 샌드박스 이미지는 필요하지 않습니다.

- **이미지**: `ghcr.io/poliakarmai/gsc-scanner`, **다이제스트로 고정**합니다(`:latest`나 `:v1`처럼 변경 가능한 태그는 사용하지 않습니다).
  ```bash
  IMAGE=ghcr.io/poliakarmai/gsc-scanner@sha256:d56381e83e300dcbca06ad17475d877a648a0f59263f45330da9d7d4c4c3bf05
  docker pull "$IMAGE"
  ```
- **상태 볼륨**: `scan_repo`는 발견 사항을 SQLite(`/app/.hermes/state`)에 저장합니다. 쓰기 가능한 볼륨을 마운트합니다: `-v gsc-state:/app/.hermes/state`.
- **샌드박스(bwrap)**: `verify_finding`은 bubblewrap 샌드박스(마운트/pid/net/user 네임스페이스, 빈 환경 변수, 읽기 전용 시스템 트리) 안에서 PoC를 실행합니다. 다음 두 컨테이너 플래그가 필요합니다.
  ```bash
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined
  ```
  이 플래그가 없으면 커널이 사용자 네임스페이스를 거부하고 `verify_finding`이 `status: "unavailable"`을 반환합니다. 이는 “PoC가 실행되지 않았다”는 뜻이지 “취약점이 발견되지 않았다”는 뜻이 아닙니다.

`unavailable`은 PoC가 **실행되지 않았음**을 뜻합니다. `verified` / `not_reproducible`만 코드에 대한 검증 결과입니다. `GSC_ALLOW_HOST_POC=1`은 절대 사용하지 않습니다. 이 설정은 격리 없이 호스트에서 PoC를 실행합니다. `docker.sock`도 절대 마운트하지 않습니다. PoC에 격리 환경이 아닌, 루트와 동등한 호스트 데몬 접근 권한을 부여하기 때문입니다.

## 1. 설정

### 1.1 GSC MCP 배포

GSC의 MCP 서비스는 Streamable HTTP(SSE 응답)를 사용하며, 기본 엔드포인트는 `/mcp`입니다. 동일 호스트 배포(ARTEX와 GSC를 한 컴퓨터에서 실행)에서는 호스트의 루프백에만 바인딩합니다. 토큰이 일반 HTTP로 전송되므로 네트워크에 절대 노출하지 않습니다.

```bash
IMAGE=ghcr.io/poliakarmai/gsc-scanner@sha256:d56381e83e300dcbca06ad17475d877a648a0f59263f45330da9d7d4c4c3bf05
docker run --rm \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -p 127.0.0.1:8001:8001 \
  -v /data/targets:/data:ro \
  -v gsc-state:/app/.hermes/state \
  -e GSC_MCP_TOKEN=<random-token> \
  -e GSC_ALLOWED_ROOTS=/data \
  "$IMAGE" mcp --transport http --host 0.0.0.0 --port 8001
```

`--host 0.0.0.0`을 지정하면 서버가 Docker 브리지를 통해 들어오는 연결을 받을 수 있습니다. `-p 127.0.0.1:8001:8001`은 호스트 측 바인딩을 루프백으로 제한하므로, 포트가 네트워크에 노출되지 않습니다.

GSC와 ARTEX가 서로 다른 컴퓨터에 있다면 토큰과 일반 HTTP를 사용하면서 `--host 0.0.0.0`을 지정하지 않습니다. TLS 종단이나 역방향 프록시(HTTPS 연결을 받아 루프백으로 전달하는 nginx/caddy)를 사용하거나, SSH 터널로 원격 포트를 로컬 루프백에 연결합니다.

### 1.2 ARTEX MCP 설정

ARTEX에서 **System → MCP → Add Server**를 열고 양식을 작성합니다.

- **Transport**: `http (remote)`
- **Name**: `gsc`
- **URL**: `http://127.0.0.1:8001/mcp`
- **Request headers** (한 줄에 `KEY=VALUE` 하나씩):
  ```
  Authorization=Bearer <GSC_MCP_TOKEN>
  ```

저장한 뒤 다시 로드합니다. 도구 목록에 `mcp__gsc__scan_repo`, `mcp__gsc__verify_finding` 등이 있는지 확인합니다.

---

## 2. 도구

| 도구 | 용도 |
| --- | --- |
| `mcp__gsc__scan_repo` | 로컬 저장소 경로를 GSC로 스캔하고 심각도 요약과 주요 발견 사항을 반환합니다 |
| `mcp__gsc__scan_diff` | git 기준 브랜치 대비 변경된 파일만 스캔합니다(PR 리뷰) |
| `mcp__gsc__list_findings` | 다시 스캔하지 않고 GSC 데이터베이스의 최근 발견 사항을 빠르게 조회합니다 |
| `mcp__gsc__verify_finding` | 샌드박스에서 발견 사항의 PoC를 다시 실행하고 여전히 악용 가능한지 보고합니다 |
| `mcp__gsc__get_finding` | 발견 사항 하나의 상세 정보(규칙, 위치, 수정 방법, 신뢰도)를 가져옵니다 |
| `mcp__gsc__list_detectors` | 사용 가능한 스캔 엔진 탐지기(규칙 ID와 언어)를 나열합니다 |

모든 도구는 읽기 전용입니다. 대상 코드를 수정하거나 자동으로 고치거나 PR을 열지 않습니다. 발견 사항은 사람이 확인해야 합니다. `mcp__gsc__verify_findings`(일괄 검증), `mcp__gsc__verify_fix`, `mcp__gsc__get_poc`, `mcp__gsc__doctor`(샌드박스, 볼륨, 루트 권한 강등 자체 점검)도 사용할 수 있습니다.

---

## 3. 일반적인 작업 흐름

### 3.1 소스/저장소 발견 → 정적 스캔

정찰 과정에서 노출된 소스(`.git` 유출, 공개 저장소, 소스 tarball, 프런트엔드 번들의 `.map` 파일, `package.json` / `requirements.txt` 같은 의존성 매니페스트)를 발견하면 다음을 수행합니다.

1. 소스를 로컬 디렉터리에 둡니다(`GSC_ALLOWED_ROOTS` 아래여야 합니다).
2. `mcp__gsc__scan_repo(repo_path=<path>)`
3. `top` 목록에서 CRITICAL/HIGH 발견 사항의 `rule_id` / `file` / `line`을 읽습니다.

### 3.2 발견한 시크릿/자격 증명을 다음 단계에 활용

하드코딩된 키, DB 연결 문자열, JWT 시크릿, 클라우드 제공업체 키, 내부 주소에 대한 GSC 발견 사항은 그 자체로 취약점이 아니라 **공격 표면의 단서**(인증 우회, 권한 상승, 내부 네트워크를 향한 SSRF)로 취급합니다. 항상 먼저 `mcp__gsc__verify_finding`을 실행합니다.

### 3.3 발견 사항을 악용할 수 있는지 검증

`mcp__gsc__verify_finding(repo_path=<path>, finding_key=<key>)`는 샌드박스에서 PoC를 실행하고 `verified` / `not_reproducible`을 반환합니다. 보고서에는 `verified`인 발견 사항만 포함합니다. 정적 규칙에 탐지된 결과는 확인된 취약점이 아닙니다.

---

## 4. 제한 및 참고 사항

- **읽기 전용**: GSC MCP는 대상에 쓰거나 자동으로 수정하거나 PR을 열지 않습니다. 발견 사항은 사람이 확인하는 용도로만 사용합니다.
- **허가**: 허가받은 대상만 스캔합니다. 프로젝트 범위와 요청 속도 제한을 준수합니다.
- **경로**: `scan_repo`는 `GSC_ALLOWED_ROOTS` 밖의 경로를 거부합니다.
- **의미**: GSC는 **정적**(소스 수준) 스캔 도구로, ARTEX의 동적 표면(recon/DAST/트래픽)을 보완합니다. 발견 사항은 교차 검증에 사용하며, 동적 확인을 대신하는 수단으로 사용하지 않습니다.
