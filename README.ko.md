> 이 문서는 [README.md](README.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

<div align="center">

<img src="web/public/logo.svg" width="84" alt="ARTEX logo" />

# ARTEX

**자율적으로 침투 테스트를 수행하고 증거를 남깁니다.**


직접 호스팅하는 다중 에이전트 보안 점검 플랫폼입니다. 플래너가 탐색하고 워커가 실제 도구를 실행하며,
모든 발견 사항은 이를 입증하는 자산 및 HTTP 트래픽과 연결됩니다.

[![릴리스](https://badgen.net/github/release/BaaRai/ARTEX?label=release&color=6b34db)](https://github.com/BaaRai/ARTEX/releases)
[![다운로드](https://img.shields.io/github/downloads/BaaRai/ARTEX/total?color=6b34db)](https://github.com/BaaRai/ARTEX/releases)
[![라이선스](https://img.shields.io/github/license/BaaRai/ARTEX?color=6b34db)](LICENSE)
[![X](web/public/x-badge.svg)](https://x.com/racem_m3lm)
[![CI](https://github.com/BaaRai/ARTEX/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/BaaRai/ARTEX/actions/workflows/ci.yml)
[![Go](https://img.shields.io/github/go-mod/go-version/BaaRai/ARTEX?color=6b34db)](go.mod)
[![Discord](https://img.shields.io/badge/Discord-join%20the%20server-5865F2?logo=discord&logoColor=white)](https://discord.gg/VKyvMTcgXh)

[빠른 시작](#quick-start) · [설치 가이드](INSTALL.ko.md) · [스크린샷](#screenshots) · [작동 방식](#how-it-works) · [설치](#installation) · [설정](#configuration) · [보안](SECURITY.ko.md)

[![Discord에 참여하기](https://img.shields.io/badge/JOIN%20US%20ON-DISCORD-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/VKyvMTcgXh) [![X에서 팔로우하기](web/public/x-badge-big.svg)](https://x.com/racem_m3lm)

</div>

---

ARTEX는 직접 호스팅하는 LLM 기반 침투 테스트 플랫폼입니다. 단순히 스캐너를 채팅으로 감싼 도구가 아닙니다.
플래너가 목표를 의도(intent)로 나누고, 워커가 실제 도구로 이를 실행하며, 결과는 **서로 연결된 두 그래프**에 기록됩니다.
하나는 대상에 대해 파악한 내용을, 다른 하나는 테스트 진행 상황을 담습니다. 모든 발견 사항에는 이를 뒷받침하는
요청과 응답을 캡처해 첨부할 수 있으며, 모든 자율적 동작에는 범위 규칙, 승인 게이트, 예산이 적용됩니다.

- **대화에 그치지 않고 탐색합니다.** 목표 분해, 의도(intent) 전달, 워커 실행, 결과 기록이
  폐쇄 루프를 이루어 목표가 입증될 때까지 계속 진행합니다.
- **두 그래프, 하나의 감사 기록.** 공유 자산 그래프는 *무엇이 존재하는지* 보여주고, 작업별
  탐색 그래프는 *무엇을 시도했고, 어떤 결과가 나왔으며, 왜 시도했는지* 보여줍니다. 앵커가 두 그래프를 연결합니다.
- **증거가 있는 발견 사항.** 기록 기능이 있는 MITM 프록시와 브라우저 확장 프로그램이 실제 트래픽을 캡처합니다.
  발견 사항, 증거 인용문, 재검증은 해당 요청과 응답에 정확히 연결됩니다.
- **제어 장치를 갖춘 자율성.** 사람의 승인, argv 접두사 규칙, 범위/거부 게이트,
  토큰 및 턴 예산, 대상 노이즈 제어기, 도구 출력의 프롬프트 인젝션에 대비한 경계 표시를 제공합니다.
- **직접 호스팅하며 모델에 종속되지 않습니다.** Next.js UI가 내장된 단일 Go 바이너리, PostgreSQL,
  자체 Anthropic/OpenAI 호환 엔드포인트 또는 로컬 Ollama를 사용합니다.

---

> **ARTEX를 처음 설치하나요?** [INSTALL.md](INSTALL.ko.md)에서 세 가지 명령으로 진행하는 Docker
> 설정, 설정 토큰을 이용한 첫 로그인, 흔한 설치 오류의 해결 방법을 확인할 수 있습니다.

<a id="quick-start"></a>

## 빠른 시작

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
cp .env.example .env            # set POSTGRES_PASSWORD, ARTEX_RUNNER_TOKEN (and optionally an LLM key)
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d            # starts PostgreSQL, the panel and the runner
```

`artex-worker`와 `artex-egress-proxy` 이미지는 빌드 전용 서비스입니다. 러너가 작업마다
Docker 소켓을 통해 이들을 생성합니다. 일반적인 `docker compose up -d --build` 명령은
이 이미지들을 빌드하지 않으므로, 새로 설치한 뒤 첫 작업은
`No such image: artex-egress-proxy:local` 오류로 실패합니다(#900).

**http://localhost:8787**을 엽니다. 처음 방문하면 `/setup`에서 시작 시 출력된
일회용 설정 토큰을 입력하라는 메시지가 나타납니다.

```bash
docker compose logs artex | grep "Setup token"
```

> **Windows 또는 macOS용 Docker Desktop에서는** 에이전트 격리를 유지하도록 Desktop 오버레이를 추가합니다.
> 위의 두 빌드 명령을 실행한 다음
> `docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d`로 시작합니다. 오버레이가 없으면
> `artex` 컨테이너가 격리 자체 검사에서 실패해 반복해서 종료됩니다.
> [Windows 및 macOS용 Docker Desktop](#docker-desktop-on-windows-and-macos)을 참조하세요.

> 다중 아키텍처 릴리스 이미지(`linux/amd64`, `linux/arm64`)는 GitHub Container
> Registry의 `ghcr.io/baarai/artex`에 게시됩니다. `0.7.1` 이상은 인증 없이 가져올 수 있습니다.
> 미리 빌드된 이미지를 가져오는 방법과 그 밖의 모든 설치 경로(스크립트, 바이너리, 소스, 릴리스 아카이브)는
> [설치](#installation)를 참조하세요.

---

## 다중 제공자 워커

**System → LLM**에서 사용할 프로필을 설정합니다. 작업을 시작하기 전에 **System → Settings**에서
동시 실행 워커 수를 **2** 이상으로 설정합니다(이 값은 이후에 시작하는 작업에 적용됩니다).
**System → Agents → Worker**에서는 모델이 작업 설정을 따르도록 둡니다. Worker 모델을 고정하면
로테이션보다 우선합니다.

작업을 만들 때 **LLM config chain**에서 두 프로필을 모두 선택하고 순서를 정한 다음
**Enable multi-LLM worker rotation**을 켭니다. 기존 작업에서는 해당 작업의
LLM 설정 컨트롤을 열어 스위치나 프로필 순서를 변경하고 저장합니다.

로테이션은 완료 순서와 관계없이 연속된 워커 의도(intent)에 A, B, A, B를 배정합니다.
서로 다른 의도(intent)는 각기 다른 제공자에서 동시에 실행될 수 있습니다. 각 의도(intent)는
장애 조치가 일어나지 않는 한 선택된 제공자를 유지합니다. 플래너와 제공자가 지정되지 않은 다른 역할은
작업의 현재 프로필을 계속 사용합니다. 로테이션을 끄면 지정된 순서에 따른 작업 수준 장애 조치가
복원됩니다. 제외된 제공자는 건너뛰므로, 소진된 프로필에 고정된 의도(intent)는 해당 프로필을
재시도하지 않고 작업의 현재 프로필로 대체됩니다. 로테이션은 전체 목록을 계속 순회하며,
작동하지 않는 제공자를 고려해 배분을 다시 조정하지 않습니다.
체인을 저장하면 프로필의 실패 상태가 초기화됩니다. 변경 사항은 진행 중인
호출을 중단하지 않습니다. 서버를 다시 시작하면 로테이션 커서는 처음부터 시작하지만,
체인을 저장해도 커서는 초기화되지 않습니다. 프로필 순서와 스위치 설정은 유지됩니다.

작업 생성 API와 `PUT /api/tasks/{id}/llm` API는 순서가 지정된 `llm_profile_ids`와 함께
`llm_rotate: true`를 받습니다. 업데이트할 때 `llm_rotate`를 생략하면 기존 값이 유지됩니다.

<a id="screenshots"></a>

## 스크린샷

| 작업 | 발견 사항 |
| :---: | :---: |
| ![작업](screenshots/tasks.png) | ![발견 사항](screenshots/findings.png) |

| 작업 실행: 세션과 도구 호출 | 탐색 그래프 |
| :---: | :---: |
| ![실행](screenshots/sessions.png) | ![탐색 그래프](screenshots/graph.png) |

| 자산 커버리지 그래프 | 트래픽 기록 |
| :---: | :---: |
| ![자산 커버리지 그래프](screenshots/assets_test.png) | ![트래픽](screenshots/traffic.png) |

| 운영자가 참여하는 채팅 | 가로채기 승인 |
| :---: | :---: |
| ![채팅](screenshots/chat.png) | ![가로채기](screenshots/intercept.png) |

<details>
<summary>스크린샷 더 보기(자산, 에이전트, LLM, 로그)</summary>

| 자산 | 에이전트 관리 |
| :---: | :---: |
| ![자산](screenshots/assets.png) | ![에이전트](screenshots/agents.png) |

| LLM 설정 | 백엔드 로그 |
| :---: | :---: |
| ![LLM](screenshots/llm.png) | ![로그](screenshots/logs.png) |

</details>

---

<a id="how-it-works"></a>

## 작동 방식

### 이중 그래프 구조: 탐색 그래프 + 자산 그래프

ARTEX는 *목표가 무엇인지*와 *점검이 얼마나 진행됐는지*를 앵커로 연결된 두 개의 독립적인 그래프로 분리합니다.

- **자산 그래프(작업 간 공유).** 회사가 소유한 `root_domain / subdomain / ip /
  service / app / endpoint`의 단일 기준 정보입니다. 부모·자식 관계와 중복 제거 키는 프로그램이 계산하며, 에이전트는 가공하지 않은 관찰 결과만 제출합니다.
- **탐색 그래프(작업별).** 작업의 추론과 진행 상황을 나타냅니다. `goal / intent / fact /
  finding / hint` 노드가 `spawns / derived_from / yields / proves` 간선으로 연결되어 계보를 이룹니다.
- **앵커가 두 그래프를 연결합니다.** `exploration_anchors(node_id, asset_id)`는 의도(intent), 사실, 발견 사항을 구체적인 자산과 연결해 어떤 방향에서 어떤 자산을 다뤘는지, 어떤 의도(intent)가 특정 자산을 점검했는지 보여줍니다. **자산 점검 커버리지**와 커버리지 그래프에도 이 정보를 사용합니다.

```mermaid
flowchart LR
  subgraph EG["Exploration graph (per-task · advance chain)"]
    direction TB
    G["goal"]
    I1["intent A"]
    F1["fact"]
    I2["intent B"]
    FD["finding (vulnerability)"]
    G -->|spawns| I1
    I1 -->|yields| F1
    F1 -->|derived_from| I2
    I2 -->|proves| FD
  end
  subgraph AG["Asset graph (globally shared · source of truth)"]
    direction TB
    RD["root_domain"]
    SD["subdomain"]
    SV["service"]
    EP["endpoint"]
    RD --> SD --> SV --> EP
  end
  I1 -. anchor .-> SD
  F1 -. anchor .-> SV
  I2 -. anchor .-> EP
  FD -. anchor .-> EP
```

**플래너**는 탐색 그래프를 읽고 목표를 판단한 뒤, 아직 다루지 않은 방향이 있을 때만 의도(intent)를 배정합니다. **워커**는 의도(intent) 하나를 가져와 실행하고 자산·사실·발견 사항을 두 그래프에 기록한 다음 멈춥니다.

<a id="the-engine-loop"></a>

### 엔진 루프

엔진은 이벤트에 따라 작동합니다. 그래프가 바뀔 때마다 플래너가 깨어나고, 워커가 의도(intent)를 가져와 실행합니다. 기록된 결과가 다음 라운드를 시작하며, `prove_goal`이 작업을 닫을 때까지 반복합니다.

```mermaid
sequenceDiagram
  autonumber
  participant EV as graph-change debounce
  participant P as planner
  participant FR as frontier intent queue
  participant W as worker
  participant PX as recording proxy
  participant DB as dual graphs + activity

  EV-->>P: wake up
  P->>DB: read situation (graph_overview prefetch + coverage/scope)
  P->>FR: dispatch 0..N intents (with asset_ids)
  Note over P,FR: most wake-ups dispatch 0 (no new direction means done)
  W->>FR: claimNext claims one intent
  W->>DB: fetch the raw assets of the intent's asset_ids
  W->>PX: real tool execution (Kali / Bash / HTTP)
  PX-->>W: response (fully traced + CA verified)
  W->>DB: write back fact / asset / finding + per-step activity
  DB-->>EV: graph change
  EV-->>P: wake again (closed loop)
```

### 지속되는 공격 체인과 공유 워커 메모리

실제 공격 체인은 여러 단계로 이루어지며 순서가 중요합니다(인젝션 발견 → 자격 증명 획득 → 측면 이동). 플래너는 **작업별로 유지되는 할 일 목록**을 사용해 체인을 한 번 기록하고, 필요한 선행 조건이 사실로 확인됐을 때만 다음 단계를 배정합니다.

워커는 **서로의 실행 추적 기록을 검색**할 수도 있습니다(`search_all_worker_traces`,
`list_worker_traces`, `get_worker_trace`). 정식 사실로 기록되지 않은 관찰 결과(오류 메시지, 응답 일부, 숨겨진 매개변수)도 다음 워커가 재사용할 수 있습니다. 각 워커의 활동 범위는 자신이 가져온 의도(intent)로 제한됩니다.

---

## 기능

<a id="evidence-not-chat-logs"></a>

### 채팅 로그가 아닌 증거

- 생성된 CA를 사용하는 **기록용 MITM 프록시**(`:8788`): 모든 Bash/HTTP 도구 호출을 추적하며, 요청·응답 증거를 발견 사항에 연결할 수 있습니다. 샌드박스 모드에서는 워커가 프록시를 통해 보내는 HTTP(S) 트래픽도 기록합니다. 작업의 외부 송신(egress) 프록시가 각 요청을 작업 범위와 대조한 뒤 기록용 프록시로 전달합니다([docs/SANDBOX.md](docs/ko/SANDBOX.md#traffic-capture-of-worker-commands)).
- 인증이 필요한 대상을 위한 **브라우저 확장 프로그램**(`extension/`): CAPTCHA, 이메일 OTP, 2FA를 포함해 한 번 로그인하고 세션을 캡처하면 요청과 응답이 같은 트래픽 저장소에 기록됩니다.

  <details>
  <summary>트래픽 캡처 확장 프로그램 사용하기</summary>

  - `extension/`에서 압축 해제된 확장 프로그램을 로드합니다(Chrome/Edge: Developer Mode → Load unpacked).
  - 팝업에서 ARTEX URL과 토큰을 설정한 다음, 탐색 중인 탭에서 **Start capture**를 누릅니다.
  - 사이트를 평소처럼 사용합니다. 텍스트 요청과 응답은 묶어서 설정된 ARTEX 서버의 `POST /api/traffic/ingest`로 전송됩니다(인증 필요). 바이너리 본문(이미지, 글꼴)은 건너뛰고, 본문은 256 KiB에서 잘라내며, 묶음당 항목 수는 최대 50개입니다.
  - 캡처된 요청에는 세션 데이터가 포함될 수 있습니다. 의도한 탭만 캡처하고, System settings에서 Traffic capture를 껐더라도 작업을 마치면 **Stop**을 누릅니다.

  </details>
- **실시간 화면과 제어권 인계를 지원하는 선택적 공유 브라우저**(Function → Browser): 기본적으로 비활성화되어 있습니다(각 에이전트 실행은 전용 헤드리스 브라우저를 시작합니다). `-shared-browser` 또는 `ARTEX_SHARED_BROWSER=true`로 활성화하면 브라우저를 실시간으로 보고 CAPTCHA, 이메일/SMS 코드, 2FA 또는 로그인 과정에 개입할 수 있습니다. 봇 탐지 회피 플래그(`AutomationControlled` 또는 `HeadlessChrome` 사용자 에이전트 변경)는 적용하지 않습니다. 사람의 확인이 필요한 문제가 나타나면 조작 도구의 실행을 거부하고 에이전트가 `ask_operator`를 통해 운영자에게 넘깁니다. **Take over**를 눌러 화면에서 확인을 완료한 뒤 **Hand back**을 누르면 에이전트가 같은 탭에서 계속 진행합니다(유휴 상태의 운영자 잠금이나 `ask_operator` 대기는 `-shared-browser-lock-timeout` / `ARTEX_SHARED_BROWSER_LOCK_TIMEOUT` 이후 자동으로 만료되며, 기본값은 `15m`입니다). 공유 브라우저는 기본적으로 헤드리스 모드로 실행됩니다. 운영자가 실제 브라우저 창이 필요한 대화형 로그인(MFA, SSO, WebAuthn, 자동화 방지 위젯)을 완료할 수 있게 하려면 `-shared-browser-headed` 또는 `ARTEX_BROWSER_HEADED=true`로 ARTEX를 시작하고 서버 호스트에 `DISPLAY`를 제공해야 합니다(X 소켓 마운트 또는 Xvfb + VNC/noVNC 사이드카). 창 표시 모드에서는 `DISPLAY`가 비어 있으면 헤드리스 모드로 전환하지 않고 시작에 실패합니다. 네이티브 창은 ARTEX의 제어권 인계 대기와 별개입니다. 그 창에서 입력해도 대기 시간이 갱신되지 않으며, Hand back을 눌러도 창이 닫히지 않습니다. 네이티브 창에서 조작하는 동안 에이전트를 계속 일시 중지해야 한다면 웹의 Take over 컨트롤을 사용합니다. 프로필은 `<data>/browser-profiles/<scope>` 아래에서 작업 또는 채팅 세션별로 격리됩니다. CDP는 Unix에서 `--remote-debugging-pipe`를 사용하며, 실행별 토큰으로 인증하는 서버 프록시 뒤에 격리되어 에이전트 `Bash`가 Chromium을 직접 제어할 수 없습니다. 트래픽 캡처는 인증서 검증을 비활성화하는 대신 ARTEX 기록용 CA의 SPKI 핀만 신뢰합니다. 남아 있는 위험: Playwright MCP가 에이전트 `Bash`와 같은 실행기 UID로 실행되므로, 실행 중에는 동일 UID의 에이전트 프로세스가 Playwright MCP의 `--cdp-endpoint` argv에 있는 실행별 토큰을 읽을 수 있습니다. 실행이 끝나면 토큰이 즉시 폐기되고, Unix에서 Chromium은 TCP 포트를 열지 않습니다. 또한 서버 CDP 프록시가 모든 HTTP 요청과 WebSocket 메시지에 운영자 대기 상태와 활성 임대를 적용하므로 운영자의 제어권 인계를 우회할 수 없습니다. 알려진 제한 사항: Linux에서 공유 브라우저는 Playwright MCP 및 `playwright-cli`와 마찬가지로 `--no-sandbox`를 사용해 Chromium을 실행합니다. 이미지에는 setuid 샌드박스 도우미가 없고(setuid 비트가 제거되어 있으며 패널은 `no-new-privileges`로 실행됩니다), Docker의 기본 seccomp 프로필은 실행기에 사용자 네임스페이스를 허용하지 않습니다. 따라서 렌더러 취약점을 악용한 공격은 컨테이너와 실행기 uid로만 격리됩니다. 이 uid는 모든 작업의 대화 기록과 워크스페이스를 읽을 수 있으므로, 그 범위에 노출되어도 되는 페이지만 열고 Chromium 보안 릴리스가 적용된 최신 이미지를 유지합니다.
- **검증된 발견 사항**: 발견 사항에는 POE 수준, 검증 상태, 메모가 포함됩니다. 연결된 입증 자료·응답과 증거의 원문 인용이 뒷받침할 때만 발견 사항이 `verified`가 됩니다. 인용을 확인하기 전에 Gzip/deflate 본문을 디코딩합니다. 발견 사항 표에서는 상태를 일괄 업데이트할 수 있으며, 보고서와 내보내기 결과에는 각 발견 사항의 상태 옆에 입증 강도가 표시됩니다.
- **트래픽 재실행**: 캡처된 요청·응답을 열고 트래픽 상세 화면에서 기록된 요청(메서드, URL, 헤더, 저장된 본문)을 다시 실행합니다. 본문 미리 보기만 로드된 상태에서는 재실행이 비활성화됩니다.
- **취약점 재검증 루프**: 전용 `retester` 에이전트가 선택적으로 수정된 버전이나 조건을 적용해 발견 사항을 다시 점검하고, `Still reproducible / Fixed / Cannot confirm`을 기록하며, 발견 사항을 자동으로 `Fixed` 상태로 바꿀 수 있습니다. 원래 증거와 보고서는 보존됩니다.
- **보고서와 내보내기**: 발견 사항, 증거, 작업 아카이브를 제공하며 트래픽 스냅샷은 암호화된 상태로 저장됩니다.

<a id="control-without-slowing-down"></a>

### 속도를 늦추지 않고 통제하기

- **호출 가로채기 게이트**: 모든 도구 호출에 사람의 승인을 요구할 수 있으며, `string`,
  `regex` 또는 **argv 접두사**로 규칙을 설정합니다. argv 규칙은 1~8개 토큰으로 이루어진 JSON 배열입니다(Bash 전용,
  예: `["git","push"]`). 파싱한 접두사가 패턴과 정확히 같은 단일 단순 명령에만 일치합니다.
  파이프, 명령 목록, 리디렉션, 앞에 붙는 변수 할당, 서브셸, 백그라운드 작업,
  래퍼 프로그램, 명령·매개변수 치환에는 일치하지 않습니다. 플래그는 규칙 구조상 무시됩니다
  (`["git","push"]`는 `git push --force`를 포함하지만, `git -C /repo push`에는
  일치하지 않습니다). 각 승인에는 결정 주체가 `human`, `rule`, `model`, `system`, `turbo` 중 하나로 기록됩니다.
- **범위 및 대상 게이트**: 범위 행은 커버리지 계산의 분모를 정의합니다. 선언된 범위 밖의
  자산은 탐색하지 않습니다. 대상 게이트는 연결된 회사나 자산 규칙이 있는 작업에서는
  기본적으로 켜지고, 그 외에는 꺼집니다. 생성 시 또는 작업 개요에서 설정할 수 있으며,
  승인되지 않은 선언 대상은 거부할 수 있습니다. 이 게이트는 도구 호출이 선언한 대상을
  통제합니다. 샌드박스에 있는 워커의 소켓은 샌드박스의 외부 송신(egress) 목록이 결정합니다.
  설정을 전환할 때마다 작업 활동 기록에 운영자, 클라이언트 주소, 이전 설정과 새 설정이 기록됩니다.
- **Turbo 모드**: 작업별로 설정하는 스위치이며, 생성 시 또는 작업 개요에서 설정합니다.
  웹 UI나 `POST /api/tasks`로 만든 작업에서는 기본적으로 켜집니다. 요청을 직접 검토하려면
  양식에서 끄거나 `"turbo": false`를 보냅니다. 번들로 제공되는 MCP 서버는 예외입니다.
  `artex_create_task` 호출에 `turbo: true`를 전달하지 않으면 꺼진 상태로 둡니다.
  켜져 있는 동안에는 해당 작업의 승인 요청(대상 승인과 호출 가로채기 승인)을
  운영자를 기다리지 않고 자동으로 수락합니다. 각 요청은 운영자가 클릭할 때와 같은
  결정 절차를 거치며 `decided_by: turbo`로 기록됩니다. 대상 승인은 클릭했을 때처럼
  작업의 주소를 고정하며, 규칙이나 예외를 만들지 않습니다. Turbo는 대상 게이트 스위치가
  아닙니다. 게이트는 계속 켜져 있고, 차단 또는 거부 규칙이 거부한 대상이나 호출은
  계속 거부됩니다. 샌드박스 외부 송신(egress), 플랫폼 예외 및 다른 모든 네트워크 통제도 바뀌지 않습니다.
  Turbo는 Task Scope 항목이 운영자가 승인한 범위 안에 있을 때만 승인합니다. 승인된
  도메인의 하위 도메인, 승인된 범위 안의 주소나 주소 범위, 운영자가 허용한 회사가
  이에 해당합니다. 에이전트가 그 밖의 항목을 요청하면 운영자를 기다립니다. 에이전트는
  대상이 통제하는 콘텐츠를 읽으므로 점검 범위를 스스로 넓혀서는 안 됩니다.
  두 종류의 요청은 여전히 운영자를 기다립니다. 거부 규칙과 일치하거나 일치할 수 있는
  명령의 승인(승인 요청이 거부 규칙을 대신하거나 그보다 우선하는 경우), 그리고
  영구적인 변경 사항(사용자 지정 도구, MCP 서버, 스킬)에 대한 기본 제공 승인입니다.
  Turbo를 끄면 이후의 자동 결정은 중단됩니다. 이미 기록된 결정과 고정된 주소는
  취소할 때까지 유지됩니다. 스위치를 전환할 때마다 게이트 전환과 마찬가지로 작업 활동 기록에 남습니다.
- **예산**: `ARTEX_TASK_BUDGET_TOKENS` / `ARTEX_TASK_BUDGET_TURNS`는 작업 전체(플래너와
  워커)의 한도를, `ARTEX_INTENT_BUDGET_TOKENS` / `ARTEX_INTENT_BUDGET_TURNS`는 워커 한 번의 실행 한도를 정합니다.
  한도에 가까워지면 작업이 강제 마무리 단계에 들어갑니다. 남은 예산으로 워커 실행을
  감당할 수 없으면 워커를 시작하지 않습니다. 일반적인 플래너 라운드는 남은 예산이
  플래너 예상 사용량과 다음 워커 실행을 모두 감당할 수 있을 때만 시작합니다.
  작업 예산에 예비분을 더한 한도를 넘으면 최종 목표 판단을 건너뛰어 예산을 초과한
  작업이 더 사용하지 못하게 합니다. 재시작 후에는 `llm_usage`에 이미 기록된 사용량을
  복원합니다. 이미 마무리 예비분에 들어간 작업에는 그 예비분만 남아 있으므로,
  다시 시작한 실행은 다른 워커를 시작하지 않고 마무리합니다. 현재 프로세스에서
  워커가 완료되기 전까지 워커별 비용 추정치는 기본값(50,000토큰과 10턴)에서 다시 시작합니다.
- **요청량 조절기**: `ARTEX_NOISE_PROFILE=quiet|balanced|aggressive`는 ARTEX가 대상에 보내는
  요청의 속도를 조절합니다(호스트별 요청 속도, 순간 요청량, 동시 진행 한도, 지터,
  429/503 응답 시 백오프, 단기 GET 캐싱). 프로필을 설정하면 에이전트는 설치된
  스캐너에 사용할 저속·저빈도 플래그도 받습니다.
- **신뢰할 수 없는 출력 경계(기본적으로 켜짐)**: 도구 결과를 일회성 값이 붙은
  표시로 감싸 모델이 이를 지시가 아닌 데이터로 취급하게 합니다.
  `ARTEX_UNTRUSTED_BOUNDARY=0`으로 끌 수 있습니다.

### 자산과 커버리지

- **커버리지 원장과 힘 기반 배치 커버리지 그래프**: 범위 내 자산을 테스트 완료 또는
  미테스트로 강조하고, 각 노드에 연결된 의도(intent), 사실, 발견 사항을 표시합니다.
- **회사별 자산 그래프**: 작업 간에 공유하며 프로그램이 중복을 제거합니다.
  도메인 → 하위 도메인 → 서비스 → 엔드포인트의 포함 관계를 나타냅니다.
- **ScopeSentry 동기화**: [ScopeSentry](https://github.com/Autumn-27/ScopeSentry) 인스턴스에서
  프로젝트 또는 작업별 자산 데이터를 가져옵니다. 회사별 범위를 기준으로 자산 그래프에
  병합하여 에이전트가 탐색할 수 있게 합니다.

  <details>
  <summary>ScopeSentry에서 동기화하기</summary>

  - **Asset Sync** 페이지에서 ScopeSentry 주소와 API 키를 입력합니다.
  - **project** 또는 **task**별로 대상과 자산 유형을 선택합니다(도메인 / 하위 도메인 / IP /
    포트 / 사이트 / 엔드포인트 등).
  - Import: 행이 회사의 자산 범위를 기준으로 병합되어 자산 그래프의 일부가 됩니다.

  </details>
- **작업 범주, 템플릿, 관계 및 아카이브**를 통해 점검을 반복해서 수행할 수 있습니다.

### 플랫폼

- **장애 조치를 지원하는 LLM 프로필**: Anthropic, OpenAI, OpenAI 호환 중계 서비스,
  키가 필요 없는 Ollama를 지원하며, 작업마다 여러 프로필을 설정해 자동으로 장애 조치할 수 있습니다.
- **토큰 사용량 집계**: 작업별·세션별 사용량, 캐시 읽기·쓰기, 모든 호출의 LLM 기록을
  확인할 수 있습니다.
- **MCP 서버, 스킬, 메모리 및 작업 공간**: 원격 도구와 재사용 가능한
  프롬프트·플레이북 자료로 에이전트를 확장합니다.
- **선택적 Ghidra 정적 분석**: 직접 호스팅하는 사이드카가 에이전트에 `ghidra_*` 도구를 제공해
  네이티브 바이너리의 함수를 디컴파일하고, 문자열을 추출하며, 공격 표면의 우선순위를 평가합니다.
  [`docs/ghidra.md`](docs/ko/ghidra.md)를 참조하세요.
- **웹 검색**: 에이전트의 검색 도구는 Brave, Tavily 또는 사용자가 선택해 켜는 Keenable 백엔드를
  사용합니다. **System → Settings**에서 설정하며 키는 저장 시 암호화됩니다. 검색 트래픽은
  자체 프록시를 통해 외부 송신(egress)할 수도 있습니다.
- **단일 바이너리**: Next.js UI가 `go:embed`로 내장되어 있으며, PostgreSQL만 외부
  의존성으로 필요합니다.

---

<a id="installation"></a>

## 설치

> **PostgreSQL**가 필요합니다. 탐색에는 **LLM**이 필요합니다(`ANTHROPIC_API_KEY` 또는
> `OPENAI_API_KEY`, UI에서도 설정할 수 있습니다).

### 옵션 1: 원클릭 설치 스크립트(권장)

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
./install.sh
```

스크립트가 Docker를 감지하거나 설치한 뒤 **① all-Docker**(`.env` 작성, 패널·러너·샌드박스 이미지 빌드, 스택 시작) 또는 **② local build and run**(`config.json` 생성, 내장 바이너리 빌드 및 시작)을 선택할 수 있게 합니다.

**http://localhost:8787**을 엽니다. `/setup`에서 시작 시 출력된 일회용 설정 토큰을 입력해야 합니다
(`docker compose logs artex | grep "Setup token"`).

UI는 기본적으로 `127.0.0.1`에서 연결을 받습니다. 다른 컴퓨터에서 접속하거나 ARTEX가 WSL 안에서 실행될 때 Windows에서 접속하려면 `.env`에 `ARTEX_BIND_ADDR=0.0.0.0`을 설정합니다. 최초 실행 시 등록은 여전히 설정 토큰으로 보호됩니다. 또는 루프백 설정을 유지하고 역방향 프록시나 SSH 터널을 사용합니다.

### 옵션 2: Docker(Compose 체크아웃 빌드 또는 사전 빌드된 GHCR 이미지)

체크아웃한 소스에서 Docker Compose로 빌드합니다.

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
cp .env.example .env            # set POSTGRES_PASSWORD, ARTEX_RUNNER_TOKEN (openssl rand -hex 32), optionally an LLM key
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
# → http://localhost:8787
```

두 빌드 명령이 모두 필요합니다. `artex-worker`와 `artex-egress-proxy`는 러너가 작업마다 생성하는 빌드 전용 서비스이므로, 일반적인 `docker compose up -d --build` 명령은 이들을 건너뜁니다. 그러면 첫 작업이 `No such image: artex-egress-proxy:local` 오류로 실패합니다(#900).

체크아웃 빌드에는 Docker **buildx** 플러그인(BuildKit)이 필요합니다. Docker Desktop과 get.docker.com에는 포함되어 있지만, 배포판 패키지와 Homebrew의 docker CLI(Colima)에는 없을 수 있습니다. `docker buildx version`이 실패하면 `docker-buildx-plugin` 또는 `docker-buildx`를 설치하거나, macOS에서는 `brew install docker-buildx`를 실행합니다. 플러그인이 없으면 빌드가 첫 단계에서 `failed to parse platform` 오류로 중단됩니다.

릴리스 워크플로는 `v*` 태그마다 멀티 아키텍처 이미지(`linux/amd64`, `linux/arm64`)를 GitHub Container Registry에 게시하며, `:latest`, `:v<version>`, `:<version>` 태그를 붙입니다. `0.7.1`이 게시되어 있으며, 아래 `docker pull`은 GHCR 자격증명 없이 작동합니다. 릴리스 워크플로는 게시된 모든 이미지를 익명으로 가져올 수 있는지 확인하고, 그렇지 않으면 작업을 실패 처리합니다.

독립 실행형 컨테이너에는 컨테이너에서 접속할 수 있는 기존 PostgreSQL 데이터베이스가 필요합니다. 아래 `ARTEX_PG_*` 변수를 설정합니다. 예제에서는 Docker Desktop의 `host.docker.internal`을 사용해 호스트의 PostgreSQL에 접속합니다. 네이티브 Linux Docker Engine에서 호스트 데이터베이스에 접속하려면 `docker run`에 `--add-host=host.docker.internal:host-gateway`를 추가하거나, 접속 가능한 데이터베이스 서버의 호스트 이름을 사용합니다.

```bash
docker pull ghcr.io/baarai/artex:latest

mkdir -p data keys
docker run -d --name artex \
  --security-opt no-new-privileges:true \
  -p 127.0.0.1:8787:8787 \
  -p 127.0.0.1:8788:8788 \
  -e ARTEX_PG_HOST=host.docker.internal \
  -e ARTEX_PG_PORT=5432 \
  -e ARTEX_PG_USER=artex \
  -e ARTEX_PG_PASSWORD='yourpass' \
  -e ARTEX_PG_DBNAME=artex \
  -e ARTEX_PG_SSLMODE=disable \
  -e ARTEX_JWT_KEY_DIR=/app/keys \
  -v "$PWD/data:/app/data" \
  -v "$PWD/keys:/app/keys" \
  ghcr.io/baarai/artex:latest
# → http://localhost:8787  (docker logs artex | grep "Setup token")
```

`docker-compose.yml`과 `docker-compose.ghcr.yml`에서는 `POSTGRES_PASSWORD`를 ARTEX에 별도 변수로 전달합니다. 서버가 비밀번호를 연결 URL에 넣을 때 퍼센트 인코딩하므로 비밀번호에 `/`, `?`, `%`, `@`, `:` 또는 공백을 사용할 수 있습니다. `.env`에서는 `#`이 포함된 값을 따옴표로 묶고, 문자 그대로의 `$`는 `$$`로 적습니다. `ARTEX_PG_*` 변수에는 비밀번호를 원문 그대로 전달하므로 셸에서 따옴표로 묶습니다.

이미지에는 스캐너 도구 모음(`nmap`, `nuclei`, `httpx`, `katana`, `ffuf`, `dalfox`,
`sqlmap`, `ripgrep`, `curl`, `npm` 등), 이미지에 포함된 nuclei 템플릿
(`$NUCLEI_TEMPLATES_DIR=/opt/nuclei-templates`), 함께 제공되는 ffuf 단어 목록
(`$WORDLISTS_DIR=/opt/wordlists`: `common.txt`, `api.txt`, `subdomains.txt`,
`params.txt` — `wordlists/README.md` 참조, 더 큰 업스트림 목록은
`wordlists/fetch-seclists.sh`로 가져올 수 있습니다), 내장 `/app/skills`가 포함됩니다. 아래 GHCR Compose 파일은 `./keys`와 `./data`를 영구 저장합니다. 호스트의 `skills/` 디렉터리는 마운트하지 않으므로 이미지에 내장된 스킬을 사용합니다.

<a id="compose-stack-from-the-prebuilt-image"></a>

#### 사전 빌드된 이미지로 Compose 스택 실행

`docker-compose.ghcr.yml`은 체크아웃 빌드 없이 릴리스 이미지로 동일한 ARTEX + PostgreSQL 스택을 실행합니다. `ARTEX_IMAGE_TAG`로 재정의하지 않으면 `0.7.2`로 고정됩니다. 처음 설치할 때 해당 파일과 `.env.example`을 다운로드합니다.

```bash
curl -fsSLO https://raw.githubusercontent.com/BaaRai/ARTEX/main/docker-compose.ghcr.yml
curl -fsSLO https://raw.githubusercontent.com/BaaRai/ARTEX/main/.env.example
cp .env.example .env            # set POSTGRES_PASSWORD, ARTEX_RUNNER_TOKEN (openssl rand -hex 32)
docker compose -f docker-compose.ghcr.yml --profile build-only pull
# --profile build-only also pulls artex-worker and artex-egress-proxy. The runner
# starts them per task; without them the stack looks healthy but the first task fails.
docker compose -f docker-compose.ghcr.yml up -d
# → http://localhost:8787  (docker compose -f docker-compose.ghcr.yml logs artex | grep "Setup token")
```

이미지를 업그레이드하기 전에 대상 릴리스의 `docker-compose.ghcr.yml` 변경 사항을 로컬 사본에 병합합니다. 기존 `.env`와 로컬 재정의 설정은 유지합니다. Landlock을 사용하려면 `artex-runner` 환경에 `ARTEX_LANDLOCK: ${ARTEX_LANDLOCK:-enforce}`가 필요합니다. 이미지만 가져오면 이전 Compose 파일은 바뀌지 않습니다. 러너의 시작 로그에 설정된 모드가 표시됩니다. 워커가 적용 수준 저하를 보고하면 [대화형 결과](docs/ko/LANDLOCK.md#interactive-sessions)에 `landlock_warning`이 포함됩니다. Landlock 없이 워커가 실행되지 않도록 하려면 `ARTEX_LANDLOCK=required`를 설정합니다.

모드를 변경하면 각 작업의 다음 명령을 실행할 때 기존 워커가 교체됩니다. 즉시 적용하려면 업그레이드 중 영향받는 워커를 중지하고 제거합니다. 그렇지 않으면 해당 워커의 백그라운드 프로세스와 대화형 세션에 이전 정책이 계속 적용됩니다. [Landlock 업그레이드 단계](docs/ko/LANDLOCK.md#upgrading)를 참조합니다.

```bash
docker compose -f docker-compose.ghcr.yml --profile build-only pull
# --profile build-only also updates artex-worker and artex-egress-proxy, which the
# runner starts per task; a plain pull leaves the old sandbox images in place.
docker compose -f docker-compose.ghcr.yml up -d
```

`docker-compose.ghcr.yml`에서 `ARTEX_IMAGE_TAG`의 기본값은 `0.7.2`입니다. 게시된 태그로 명시적으로 고정하려면 `ARTEX_IMAGE_TAG=0.7.2`처럼 설정하고, 최신 태그를 따라가려면 `latest`로 설정합니다. 사용자 정의 스킬을 사용하려면 호스트 디렉터리에 복사한 뒤 `artex`의 볼륨에 `- ./skills:/app/skills`를 추가해 내장 `/app/skills`를 덮어쓰고, `artex-runner`의 볼륨에는 `- ./skills:/app/skills:ro`를 추가합니다. 그러면 샌드박스 안에서 실행되는 명령도 동일한 스킬을 읽습니다.

<a id="docker-desktop-on-windows-and-macos"></a>

#### Windows와 macOS의 Docker Desktop

Docker Desktop은 Linux VM 안에서 컨테이너를 실행하고, 프로젝트의 호스트 디렉터리인 `./data`, `./keys`, `./skills`를 서버가 접근 권한을 제한할 수 없는 바인드 마운트로 컨테이너에 제공합니다. 이 때문에 에이전트 격리 자체 검사(실패 시 실행을 차단하는 권한 강하)가 시작을 거부하며, `artex` 컨테이너는 시작할 때 `self-test failed ... Bash can create files in /app/data` 오류를 내고 계속 재시작합니다. 서버는 시작할 때 root로 실행되어 `chown`/`chmod`로 해당 경로의 권한을 설정합니다. 그러면 uid-10001 에이전트 실행기가 그곳에 쓸 수 없지만, Docker Desktop에서는 이 설정이 적용되지 않습니다. Windows/WSL은 바인드 마운트를 모든 사용자가 쓸 수 있는 권한(`0777`)으로 강제하고 `chown`/`chmod`를 무시합니다. macOS는 컨테이너 안에서 `root:root 0755`로 표시되지만 실제로는 이를 강제하지 않는 `fakeowner` 파일시스템으로 제공합니다. 따라서 uid 10001도 파일을 만들 수 있습니다. (이 때문에 `chmod -R go-w` 우회 방법은 WSL에서 도움이 되지만 Mac에서는 효과가 없습니다.)

기본 파일 위에 `docker-compose.desktop.yml`을 적용하면 이 세 호스트 바인드 마운트가 Docker 관리 명명된 볼륨으로 바뀝니다. 볼륨은 서버의 권한 강화 설정이 적용되는 VM 자체 파일시스템에 있으므로, 격리가 **활성화된 상태**로 유지됩니다(`-dev-insecure-no-isolation` 불필요).

Postgres 데이터베이스에 암호화된 비밀 정보가 이미 들어 있는 **기존 바인드 마운트 배포 환경**을 이전한다면, **처음 `up`을 실행하기 전에** 명명된 `keys`와 `data` 볼륨에 기존 데이터를 채우거나 `ARTEX_SECRET_KEY`를 설정합니다. 그렇지 않으면 ARTEX는 봉인된 비밀 정보가 있는 데이터베이스와 빈 `keys` 볼륨을 감지하고 시작을 거부합니다.

```bash
docker compose -f docker-compose.yml -f docker-compose.desktop.yml create artex
docker compose -f docker-compose.yml -f docker-compose.desktop.yml cp ./keys/. artex:/app/keys
docker compose -f docker-compose.yml -f docker-compose.desktop.yml cp ./data/. artex:/app/data
```

그다음 스택을 시작합니다.

```bash
# From this checkout — the build-only sandbox images need an explicit build (#900):
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d
# or, from the prebuilt image (use -f docker-compose.ghcr.yml in the migration commands above too):
docker compose -f docker-compose.ghcr.yml -f docker-compose.desktop.yml up -d
```

이후 모든 `docker compose` 명령(`logs`, `up -d artex`, `down`, `cp`)에도 같은 `-f` 파일 쌍을 사용합니다. 로컬 빌드에는 `-f docker-compose.yml -f docker-compose.desktop.yml`을, 사전 빌드된 GHCR 이미지를 실행할 때는 `-f docker-compose.ghcr.yml -f docker-compose.desktop.yml`을 사용합니다. 명명된 볼륨은 다시 빌드해도 유지되지만, `data`와 `keys`를 더 이상 프로젝트 경로에서 직접 탐색할 수는 없습니다. 내용을 확인하거나 백업하려면 `docker compose -f docker-compose.yml -f docker-compose.desktop.yml cp artex:/app/data ./data`를 사용합니다. `/app/keys`도 같은 방식으로 처리하며, GHCR을 사용한다면 `-f docker-compose.yml`을 `-f docker-compose.ghcr.yml`로 바꿉니다. `/app/skills`는 볼륨을 처음 만들 때 이미지에 포함된 스킬로 채워집니다. 로컬 체크아웃이 있다면 `docker compose -f docker-compose.yml -f docker-compose.desktop.yml cp ./skills/. artex:/app/skills`로 갱신할 수 있습니다. 체크아웃 없이 GHCR만 설치한 경우에는 스택을 중지(`down`)하고 `skills` 볼륨을 제거해 다음 시작 때 새 이미지의 기본 제공 스킬로 다시 채우거나, 사용자 정의 스킬이 있는 호스트 디렉터리를 바인드 마운트할 수 있습니다. **Linux 파일시스템에 설치한 네이티브 Linux 환경에는 이 오버레이가 필요하지 않습니다.** 이 환경에서는 호스트 바인드 마운트가 POSIX 소유권과 권한 모드를 적용하므로, 기본 `docker-compose.yml`만으로도 자체 검사를 통과하고 `./data`, `./keys`, `./skills`를 호스트에 유지합니다. (참고: 저장소가 `/mnt/c` 아래에 있을 때 WSL2 내부의 Docker Engine도 Docker Desktop과 동일한 바인드 마운트 `0777` 제한을 겪습니다. 이 오버레이를 사용하거나 저장소를 WSL2의 네이티브 Linux ext4 파일시스템으로 옮기세요.)

원격 MCP의 경우 시스템 설정에서 `http`(Streamable HTTP) 또는 `sse`(레거시 SSE)를 선택할 수 있습니다. 레거시 SSE 서버는 보통 `GET /sse`로 이벤트 스트림을 열고 `/message?sessionId=...`를 통해 JSON-RPC를 받습니다. URL을 `/sse`로 설정하고 `Authorization: Bearer <token>`을 전송합니다.

### 선택 사항: Ghidra 정적 바이너리 분석

선택 사항인 사이드카는 기본 제공 `ghidra_*` 도구와 `ghidra` 스킬을 통해 Ghidra의 `analyzeHeadless`를 사용할 수 있게 합니다. 실행 디렉터리에서 바이너리를 업로드하고 분석 상태를 확인한 다음, 함수를 디컴파일하고 문자열을 나열하며 공격 표면의 우선순위를 매길 수 있습니다. 바이너리는 분석만 하며 실행하지 않습니다.

```bash
docker compose -f docker-compose.yml -f docker-compose.ghidra.yml up -d
```

선택해서 적용하는 이 오버레이는 다이제스트가 고정된 `ghidra-headless-rest` 이미지를 격리된 `internal: true` Compose 네트워크에서 시작하고(호스트 포트 없음, 외부 송신(egress) 없음, `read_only`, `cap_drop: ALL`, `no-new-privileges`, `pids_limit`/`mem_limit`/`cpus`), `artex`를 `default`와 `ghidra-internal` 양쪽에 연결합니다(`ARTEX_GHIDRA_URL=http://ghidra:9090`). 오버레이를 적용하지 않으면 달라지는 것이 없으며, 어떤 에이전트에도 이 도구가 제공되지 않습니다. 신뢰 경계, 도구 목록, 리소스 사용량, 문제 해결 방법은 [`docs/ghidra.md`](docs/ko/ghidra.md)를 참고하세요.

### 옵션 3: 사전 빌드된 바이너리(Releases)

[Releases](https://github.com/BaaRai/ARTEX/releases)에서 사용 중인 플랫폼의 zip 파일을 다운로드합니다. 파일에는 `artex`, `start.sh`(Windows에서는 `start.bat`), `skills/`, `config.example.json`이 들어 있습니다.

```bash
cp config.example.json config.json   # fill in the database connection
./start.sh                           # → http://localhost:8787
```

`./artex` 대신 `start.sh` / `start.bat`로 시작합니다. 이 데몬 스크립트는 대기 시간을 둔 뒤 프로세스를 다시 시작합니다. 백그라운드에서 계속 실행하려면 `nohup ./start.sh >artex.log 2>&1 &`를 사용합니다.

#### 릴리스 검증

각 릴리스에는 zip 파일과 함께 `SHA256SUMS` 및 CycloneDX SBOM인 `artex-<tag>.cdx.json`이 첨부됩니다. SBOM에는 linux/amd64 바이너리의 Go 모듈, 프런트엔드의 `package-lock.json`, `go.mod`/`go.sum`이 포함됩니다. zip 파일에 대한 GitHub 빌드 출처 증명도 제공됩니다. 이 기능이 추가되기 전에 게시된 릴리스에는 둘 다 없습니다.

```bash
sha256sum -c SHA256SUMS                           # add --ignore-missing if you downloaded only some zips
gh attestation verify <zip> --repo BaaRai/ARTEX   # built by this repository's release workflow
```

Windows에서 검사할 릴리스 ZIP 파일이 있다면, ZIP 파일과 `SHA256SUMS`가 들어 있는 디렉터리에서 PowerShell을 엽니다.

```powershell
$zip = 'artex-<version>-windows-amd64.zip' # replace with the exact downloaded asset filename
Get-FileHash -LiteralPath $zip -Algorithm SHA256
Get-Content -LiteralPath 'SHA256SUMS'
```

`Hash` 값을 `SHA256SUMS`에서 정확히 같은 파일 이름 옆에 적힌 체크섬과 비교합니다(16진수 문자의 대소문자는 관계없습니다). 해당 항목이 없거나 해시가 다르거나 출처 증명 검증에 실패하면, 조사할 때까지 그 압축 파일을 검증되지 않은 것으로 취급합니다.

[릴리스 워크플로](.github/workflows/release.yml)가 생성한 체크섬과 출처 증명은 해당 워크플로에서 빌드한 ZIP 자산에 적용됩니다. GitHub는 별도로 `ARTEX-main.zip` 같은 소스 압축 파일과 릴리스 페이지의 "Source code (zip)" 및 "Source code (tar.gz)"를 생성합니다. 브랜치 스냅샷은 브랜치가 진행됨에 따라 바뀌며, 고정된 커밋의 압축 파일이라도 시간이 지나면 압축된 바이트가 달라질 수 있습니다. [GitHub의 소스 압축 파일 안내](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives)를 참고하세요.

**백신 소프트웨어가 다운로드 파일을 탐지하면**, 탐지된 파일의 사용을 중단하고, 격리되거나 제거된 파일은 그 상태로 두며, 백신 보호 기능을 계속 켜 둡니다. 체크섬 비교는 압축 파일이 게시된 매니페스트와 일치하는지 확인하고, 검증된 출처 증명은 빌드 출처를 확인합니다. 탐지 결과는 별도로 평가해야 합니다. Windows에서는 [Protection History](https://support.microsoft.com/en-us/windows/security/windows-security/protection-history-in-the-windows-security-app) 페이지에서 경고의 세부 정보를 확인할 수 있습니다. 침해가 의심되면 [SECURITY.md](SECURITY.ko.md#reporting-a-vulnerability)에 따라 비공개로 신고합니다. 정확한 다운로드 URL, 알고 있다면 릴리스 태그 또는 커밋, 탐지 이름, 시각, 보안 소프트웨어와 시그니처 버전, 파일을 복원하지 않고도 이미 확인할 수 있는 SHA-256을 포함합니다. 신고하기 전에 민감한 정보는 가립니다.

<a id="option-4-build-the-single-binary-from-source"></a>

### 옵션 4: 소스에서 단일 바이너리 빌드

Node.js >= 20.9(Node 22 LTS 권장, 프런트엔드는 Next.js 16 사용)와 Go가 필요합니다. `./build.sh`는 시작할 때 Node 버전을 확인합니다.

```bash
cd web && npm ci && npm run build:static && cd ..
rm -rf server/webui/dist && mkdir -p server/webui && cp -r web/out server/webui/dist
CGO_ENABLED=0 go build -tags embedui -o artex ./cmd/artex
./start.sh
```

`-tags embedui`를 지정해야 프런트엔드가 바이너리에 포함됩니다.

### 옵션 5: 여러 플랫폼용 릴리스 압축 파일

`build.sh`는 프런트엔드를 빌드해 포함하고 디버그 정보를 제거한 뒤, 기본적으로 Linux
amd64/arm64, macOS amd64/arm64, Windows amd64용 zip 파일을 만듭니다.

```bash
./build.sh --release
# output: dist/artex-<version>-*.zip

ARTEX_TARGETS=linux/amd64,windows/amd64 ./build.sh --release
./build.sh --target linux/amd64 --upx
```

UPX는 기본적으로 비활성화되어 있습니다. 자동 압축 해제 바이너리는 일부 커널,
가상화 환경 또는 보안 정책과 호환되지 않을 수 있습니다. 대상 실행 환경에서
지원하는지 확인한 뒤에만 `--upx`를 지정합니다.

---

<a id="configuration"></a>

## 설정

**데이터베이스** (`config.json`, `ARTEX_PG_DSN` 또는 `ARTEX_PG_*` 환경 변수 — [외부 PostgreSQL](#external-postgresql) 참조):

```json
{
  "database": {
    "host": "127.0.0.1", "port": 5432,
    "user": "artex", "password": "yourpass",
    "dbname": "artex", "sslmode": "disable"
  }
}
```

**LLM**: `export ANTHROPIC_API_KEY=sk-...`(또는 `OPENAI_API_KEY`)을 설정하거나 UI의
"LLM Configuration" 페이지에서 설정합니다. 이 페이지에서는 로컬 Ollama 서버를 키가 필요 없는 제공자로 추가할 수도 있습니다(형식
"Ollama", 기본 Base URL `http://127.0.0.1:11434/v1`). 선택 설정:
`ARTEX_LLM_PROVIDER` (`anthropic | openai | openai-responses | ollama | bedrock-gateway`), `ARTEX_LLM_MODEL`,
`ARTEX_LLM_BASE_URL`, `ARTEX_LLM_PROXY`. 모델 목록 조회와 연결 테스트는 공개 주소에만 접속합니다. 로컬 서버를 테스트하려면 정확한 `host:port`를 `ARTEX_LLM_PRIVATE_ENDPOINTS`에 추가합니다(쉼표로 구분, 예: `host.docker.internal:11434`). 직접 호스팅하는 모델을 사용한다면, 작업을 증거로 완료할 수 있는지를 결정하는 네 가지 설정은 [docs/local-models.md](docs/ko/local-models.md)를 참조합니다.

ARTEX가 저장하는 데이터와 삭제 방법은 [LLM 데이터 보존](docs/ko/llm-data-retention.md)을 참조합니다.

**Base URL 주의 사항**: Anthropic 형식에서는 `/v1`을 **제외한** 호스트를 입력합니다(예:
`https://api.anthropic.com`). ARTEX가 `/v1/messages`를 덧붙입니다. OpenAI 형식 제공자는
`/chat/completions`(`openai-responses`는 `/responses`)를 덧붙이므로 Base URL은 **반드시** `/v1`로 끝납니다
(예: `https://api.openai.com/v1`).

**Responses 추가 인수**: **OpenAI (Responses API)** 프로필에서는 각 요청의 최상위 필드를 추가하려면
**Extra arguments (JSON)**에 JSON 객체를 입력합니다. ARTEX는 `store`와
`prompt_cache_key`를 포함해 자체적으로 제어하는 필드를 거부합니다. 예를 들어 승인받은
[Daybreak Blue](https://developers.openai.com/api/docs/guides/daybreak) 프로젝트에서
`gpt-5.6-sol`을 사용한다면 `{"access_programs":{"cyber":"daybreak_blue"}}`를 입력할 수 있습니다.
모델과 액세스 프로그램 값은 링크된 가이드에 따라 선택합니다. UI는 모델 이름으로
프로그램을 추론하지 않습니다. 프로필을 사용하기 전에 연결을 테스트합니다.

**OpenAI 호환 게이트웨이**: OpenAI 형식의
`/v1/chat/completions` 엔드포인트를 제공하는 모든 제공자는 **OpenAI** 형식으로 사용할 수 있으며, 전용 형식은
필요하지 않습니다. 형식이 **OpenAI**인 프로필을 만들고 **Base URL**을 게이트웨이의 `/v1`
루트로 설정한 뒤 키를 붙여 넣습니다. 그런 다음 *Model* 옆의 **↻** 버튼을 클릭해 제공자의
모델 목록(`GET /v1/models`)을 불러오고 모델을 선택합니다. 제공자가 나중에 추가한 모델은
다음 새로고침 때 나타납니다. 예를 들어 `https://api.example.com/v1`의 게이트웨이는
해당 콘솔에서 발급한 API 키를 사용합니다.

**Bedrock 게이트웨이**: Bedrock의 `InvokeModel` 및 `InvokeModelWithResponseStream` 경로를 제공하고
베어러 토큰 인증을 받는 게이트웨이라면 System → LLM에서 **Bedrock gateway**를 선택합니다.
게이트웨이의 Base URL(예: `https://gateway.example.com/bedrock`)과 전체 Bedrock 모델 ID를 각각 해당 항목에 입력하고, 토큰은 **Bearer token**에 입력합니다. 필요한 경우 **Custom gateway headers**에 정적 헤더를
한 줄에 하나씩 `Name: Value` 형식으로 입력합니다. ARTEX는 `/model/{model}/invoke`(또는
`/invoke-with-response-stream`)를 추가하고 `anthropic_version: bedrock-2023-05-31`을 전송하며
Bedrock의 바이너리 이벤트 스트림을 디코딩합니다. InvokeModel은 Anthropic 메시지 또는
OpenAI 채팅 완료 응답(`choices[].message.content`, 추론 내용은 `message.reasoning`)을 반환할 수 있습니다.
ARTEX는 채팅 완료 응답을 동일한 메시지 형태로 변환하며, `chat.completion.chunk`
프레임으로 도착할 때도 마찬가지입니다. 게이트웨이가 Anthropic 요청 본문을 HTTP 400으로 거부하면 ARTEX는
OpenAI 채팅 완료 요청 본문으로 한 번 재시도하고 이후 요청에도 해당 형식을
사용합니다. 모델 ID는 직접 입력합니다. 이
게이트웨이 형식에는 모델 목록 조회 기능이 없습니다. 토큰과 사용자 지정 헤더
값은 데이터베이스에 암호화되어 저장되며 UI에서는 입력만 할 수 있습니다. 게이트웨이 URL을
수정하려면 토큰을 다시 입력해야 하므로 URL을 변경해 저장된 자격 증명을
다른 호스트로 보낼 수 없습니다. 이 형식은 베어러 인증 게이트웨이용이며,
SigV4 자격 증명을 사용하는 AWS Bedrock 직접 연결은 지원하지 않습니다.

환경 변수로 설정하려면 `ARTEX_LLM_PROVIDER=bedrock-gateway`,
`ARTEX_LLM_BASE_URL`, `ARTEX_LLM_MODEL`, `ARTEX_LLM_API_KEY`를 설정합니다. 선택 사항인
`ARTEX_LLM_CUSTOM_HEADERS`는 동일한 줄바꿈 구분 `Name: Value` 형식을 사용합니다.

**작업 아카이브 저장소**: 기본적으로 로컬 디스크를 사용합니다. 콜드 작업 패키지를
S3 호환 버킷에 저장하고 검증 후 로컬 패키지 공간을 확보하려면
`ARTEX_ARCHIVE_STORAGE=s3`를 설정합니다. 기존 로컬 아카이브도 계속 사용할 수 있습니다.
설정, 권한, 무결성 검사, 임시 디스크 요구 사항 및 복구 방법은
[작업 아카이브 저장소](docs/ko/task-archive-storage.md)를 참조합니다.

**동시 실행**: 작업당 워커 에이전트 수를 "System Settings"에서 설정합니다(기본값 3).

**신뢰할 수 없는 출력 경계(기본적으로 켜짐)**: 워커, 플래너, 채팅 및 메인
에이전트가 받는 도구 결과를 nonce 태그가 붙은 마커 사이에 배치해 모델이 이를 지시가 아닌 데이터로 취급하도록 합니다.
설정하지 않거나 빈 값이면 경계가 켜집니다. 비활성화하려면 `ARTEX_UNTRUSTED_BOUNDARY=0`(또는 `false` / `off` / `no`)으로
설정합니다. 비용은 도구 결과당 약 154바이트와 시스템 메모 하나입니다.

**폴링 및 실패 루프**: 워커가 동일한 읽기 전용 Bash 또는 WebFetch 호출을
호출 사이에 잠시 대기하면서 반복하고 동일한 응답을 받으면 운영자 입력을 기다리며 일시 중지합니다. 같은 보호 기능은
`ExecuteExtraTool`(모든 지연 로드 사용자 지정 도구와 모든 MCP 도구) 및 직접 `mcp__…`
호출에도 적용됩니다. 호출 식별에는 도구 이름과 매개변수의 정규화된 JSON 지문을 사용하므로 키
순서나 공백으로 반복을 숨길 수 없고, Bash 또는 WebFetch 호출을 감싼 경우에는 해당 도구의
기존 규칙이 유지됩니다. 기본적으로 응답이 달라지면 브라우저 읽기에서도 반복 횟수를 새로 셉니다.
자동 분류는 `mcp__<server>__<tool>`에서 도구 부분만 사용해
대기와 쓰기를 식별합니다. `__`가 추가되면 경계가 모호해져 반복 횟수가 초기화됩니다.
쓰기(`click`, `type`, `fill`, `submit` 또는 HTTP
`POST` / `PUT` / `PATCH` / `DELETE` 등)는 반복 흐름을 끊습니다. `SearchExtraTools`, `ask_operator`,
`record_fact` 및 다른 플랫폼 도구도 계속 반복 횟수를 초기화합니다. 기본값은 3회 반복입니다
(`ARTEX_ANTIPOLL_REPEAT`, 정수 2–100; 설정하지 않았거나 유효하지 않으면 3).
추가 도구의 읽기를 호출 식별만으로 계산하려면 `ARTEX_ANTIPOLL_EXTRA_RESPONSE_HASH=0`(또는 `false` / `off` / `no`)으로
설정합니다. 그렇지 않으면 응답도 일치해야 합니다.
`ARTEX_ANTIPOLL_EXTRA_TOOLS`는 `ExecuteExtraTool` 및 `mcp__…` 밖에서 실행되는 도구를 지정하는
쉼표 구분 목록입니다. 정확한 도구 이름이나 `*`로 끝나는 접두사(`browser_*`)를 추가할 수 있습니다.
자동 분류를 재정의하려면 전체 도구 이름을 쉼표로 구분해 나열합니다. 이 목록들은
기본적으로 비어 있고 대소문자를 구분하지 않으며 와일드카드를 허용하지 않습니다. 직접 호출할 때와
`ExecuteExtraTool` 안에서 호출할 때 같은 이름을 사용합니다. 별도의 `ARTEX_ANTIPOLL_EXTRA_TOOLS` 항목은 필요하지 않습니다.

```dotenv
ARTEX_ANTIPOLL_READ_TOOLS=mcp__foo__get_status
ARTEX_ANTIPOLL_WAIT_TOOLS=mcp__foo__wait
ARTEX_ANTIPOLL_MUTATE_TOOLS=mcp__foo__custom_action
```

읽기에는 일반적인 응답 확인 규칙을 적용합니다. 대기는 `Sleep`처럼 작동하므로 결과가 `OK`이거나 빈
문자열이어도 이전 읽기 결과를 대체하지 않습니다. 쓰기는 반복 횟수를 초기화합니다. 이름이 여러
목록에 있으면 쓰기가 대기보다, 대기가 읽기보다 우선합니다. `Bash`,
`WebFetch`, `Sleep` 및 `record_fact`, `knowledge_lookup` 같은 예약된 이름의 고정 규칙도 계속 적용됩니다.

별도의 실패 루프는 동일한
호출이 동일한 오류로 세 번 실패하면 워커를 일시 중지합니다(`ARTEX_FAILLOOP_REPEAT`, 기본값과 범위는 동일).
`ExecuteExtraTool` 또는 MCP 실패는 내부 도구 이름으로 계산합니다. 어느 설정도
Bash 또는 WebFetch의 일치 판정 방식을 바꾸지 않습니다.

**노이즈 프로필(기본적으로 꺼짐)**: `ARTEX_NOISE_PROFILE`은 ARTEX가 대상에 보내는 요청
(WebFetch, HTTP 사용자 지정 도구, 보강 프로브)의 속도를 조절합니다. 설정하지 않거나 `off`이면 현재 동작을 유지합니다. 제한도
캐시도 없습니다. `quiet` = 호스트당 초당 요청 2개(버스트 4개, 동시 진행 1개), `balanced` = 초당 요청 5개(버스트 10개, 동시
진행 2개), `aggressive` = 초당 요청 20개(버스트 40개, 동시 진행 4개)입니다. 프로필은 지터를 추가하고
429/503 응답 시 요청 속도를 낮춥니다(`Retry-After`를 준수하고 재시도 횟수를 제한하며 GET/HEAD/OPTIONS에만 적용).
또한 진행 중인 동일한 GET 요청을 중복 제거하고 잠시 캐시하며(60/30/10초, POST/PUT/PATCH/DELETE는 캐시하지 않음),
매분 호스트별 노이즈 기록을 남깁니다. `ARTEX_TARGET_USER_AGENT`는 User-Agent가 없는 대상 요청에
User-Agent를 설정합니다. 트래픽 캡처가 켜져 있으면 프록시를 사용하는 Bash 명령(curl, wget,
python-requests)도 같은 속도와 지터에 따라 호스트별로 속도가 조절되고 동일한
호스트별 기록에 포함됩니다. 동시 진행 한도, 재시도 및 캐시는 ARTEX 자체 요청에만 적용됩니다. 이는
최선의 노력으로 제공되며 보안 경계는 아닙니다. nmap 같은 원시 스캐너는 속도가 조절되지 않으며
프록시를 우회하는 명령(`--noproxy`, 프록시 변수 제거)도 마찬가지입니다. 캡처가 꺼져 있으면
Bash에서 실행한 어떤 명령도 속도가 조절되지 않습니다. 저속 요청 프롬프트 블록은
모든 경우에 속도 플래그를 제공합니다.
System settings의 **Target noise** 카드에서는 실행 중에 프로필을 설정하고(재시작 불필요)
호스트별 카운터를 확인할 수 있습니다. 이 설정을 저장하면 `ARTEX_NOISE_PROFILE`보다 우선합니다.

**대상 백오프 및 무효 경로 반복 탐색(트래픽 캡처 시 기본적으로 켜짐)**: 노이즈
프로필과 관계없이 호스트가 프록시를 거친 요청에 속도 제한(429, `Retry-After`가 포함된 503,
봇 검사)으로 응답하면 잠시 대기한 뒤(`Retry-After`, 최대 30초) 한 번에 요청 하나씩 보내고,
정상 응답이 돌아오면 다시 최대 속도로 보냅니다. `ARTEX_TARGET_BACKOFF=off`로 끌 수 있습니다. 워커가
호스트의 여러 경로에서 새 경로를 하나도 찾지 못한 채 "not found" 응답을 연속 400회 받으면 Bash 결과에
이를 알리는 문구가 표시됩니다. 1600회에 도달하면 명령이 중지됩니다. 새 경로를 찾으면 횟수를 다시 셉니다. 알 수 없는
모든 경로에 동일한 페이지로 응답하는 호스트도 "not found"로 계산합니다. `ARTEX_NOT_FOUND_STORM`으로 400이라는
기준값을 설정하며, `off`로 탐지를 끌 수 있습니다.

**CTF / 실습 모드(작업별 선택 사항)**: `"task_mode": "ctf"` 또는 작업 양식의 **CTF / lab**을 선택하면
소유한 격리 대상에서 수행하는 작업 하나에 대해 운영 대상용 속도 조절 규칙이 꺼집니다. 범위,
네트워크 정책, 자격 증명 처리 및 샌드박스는 유지됩니다. [docs/ctf-mode.md](docs/ko/ctf-mode.md)를 참조합니다.

**도구 안내(기본 활성화, 트래픽 캡처 포함)**: 워커가 컴파일된 도구와 정확히 같은 작업을 Bash에서 수동으로 수행하면, 명령 결과에 해당 도구의 이름이 표시됩니다. WAF가 한 엔드포인트에서 서로 다른 요청 세 개를 거부하면(403/406) RawHTTP `waf_differential`을 안내합니다. 변경되는 요청 하나를 병렬로 복제하거나 `/redeem`, `/transfer` 같은 경로에 변경되는 요청 세 개를 보내면 RaceHTTP를 안내합니다. 하나의 요청에 충돌하는 프레이밍을 수동으로 작성하면(`Transfer-Encoding`과 `Content-Length`를 함께 사용하거나 둘 중 하나를 두 번 사용하면) RawHTTP `desync_probe`를 안내합니다. 각 안내는 의도(intent)마다 한 번만 제공되며(WAF의 경우 엔드포인트마다 한 번), 명령을 중단하지 않습니다. `ARTEX_BASH_PREEMPT_REPEAT=off`를 설정하면 반복 감지와 함께 이 안내도 꺼집니다.

**DNS 보강 외부 송신(egress)(별도 경계)**: 비동기 보강 엔진은 기록 프록시를 거치지 않고 DNS를 직접 조회합니다. 따라서 HTTP 프록시를 설정해도 이 조회가 프록시를 통과하거나 프록시에 의해 숨겨지지 않습니다. `ARTEX_DNS_RESOLVERS`로 리졸버를 선택합니다. 설정하지 않으면 배포 환경의 `/etc/resolv.conf`를 사용하고, `off`는 DNS 보강을 비활성화하며, `IP`, `IP:port`, `host:port` 항목을 쉼표로 구분해 지정하면 해당 리졸버만 사용합니다. 사용할 수 있는 리졸버가 없으면 공개 리졸버로 전환하지 않고 보강을 비활성 상태로 유지합니다.

**스캐너 User-Agent(작업별 선택 활성화)**는 지원되는 대상 요청에 일정한 ARTEX User-Agent를 추가해 방어 측에서 승인된 점검과 요청을 연관 지을 수 있게 합니다. [설정 및 WAF 분류 가이드](docs/ko/scanner-user-agent.md)를 참조하세요.

**저속·저빈도 에이전트 지침(기본 비활성화)**: 노이즈 프로필을 설정하면 플래너, 워커, 메인 에이전트, 채팅 에이전트에 코드에서 관리하는 프롬프트 블록이 제공됩니다. 이 블록에는 프로필의 호스트별 제한과 설치된 스캐너의 정확한 속도·지연 플래그가 포함됩니다. 한 번에 호스트 하나만 검사하고, 429/503 응답이 오면 속도를 낮추며, 마감에 맞추려고 속도를 높이지 않도록 지시합니다.

**실행 예산(기본 비활성화)**: `ARTEX_TASK_BUDGET_TOKENS` / `ARTEX_TASK_BUDGET_TURNS`는 작업의 총 사용량(플래너 라운드와 워커)을 제한하고, `ARTEX_INTENT_BUDGET_TOKENS` / `ARTEX_INTENT_BUDGET_TURNS`는 워커 실행 한 번을 제한합니다. 설정하지 않거나 `0`으로 설정하면 제한이 없습니다. 남은 작업 예산으로 워커의 예상 비용을 감당할 수 없으면 워커를 시작하지 않습니다. 예상 비용은 완료된 워커의 평균을 사용하며, 완료된 워커가 없으면 토큰 50,000개와 턴 10개를 사용합니다. 마무리용 예비 예산(5%와 토큰 20,000개 중 큰 값, 그리고 턴 2개)에 가까워지면 작업이 강제 마무리 단계로 들어갑니다. 플래너가 요약과 최종 목표 판단을 작성하고, 워커는 결과만 기록할 수 있습니다. 이후 목표를 달성했으면 작업이 `done`, 그렇지 않으면 `timeout`으로 끝납니다. 일반 플래너 라운드는 남은 예산으로 플래너와 다음 워커의 예상 비용을 모두 감당할 수 있을 때만 시작합니다. 사용량이 작업 예산에 예비 예산을 더한 값을 넘으면 최종 플래너 라운드를 건너뛰고, 최종 목표 판단 없이 작업이 `timeout`으로 종료됩니다. 실질적인 하한은 다음과 같습니다. 토큰 50,000개 미만이면 워커가 시작되지 않고, 50,000~70,000개면 대개 워커 한 번 실행 후 마무리 단계로 넘어갑니다. 실제 탐색에는 70,000개보다 충분히 높은 값을 선택하세요. 원장이 생성되면 `llm_usage`의 플래너, 워커, 판단자, 압축기 행이 제한량에 반영됩니다. 이는 재시작 후나 되살린 실행에서 원장을 삭제한 후에도 적용됩니다. 복원된 작업이 이미 마무리용 예비 예산 구간에 있으면 워커를 추가로 실행하지 않습니다. 예비 예산만 남아 있으므로 실행을 마무리합니다. 에이전트 도구(`set_goals`, `add_intent`)를 통한 자동 재개는 시간 초과, 종료 처리 중, 예산 소진 상태의 작업을 거부합니다. 실행 예산이 소진되지 않았다면 운영자가 콘솔이나 채팅에서 재개할 수 있습니다.
채팅, 목표 분해, 부가 질문은 같은 작업에 저장되며 예산에 산입되지 않습니다.
워커별 평균은 복원되지 않습니다(사용량 행에 실행 경계가 없기 때문입니다). 따라서 현재 프로세스에서 워커 하나가 끝날 때까지 예상 비용은 기본값에서 시작합니다.

**월드 모델 사이드카(기본 비활성화)**: `ARTEX_JEPA_MODE`(`off | shadow | active`)를 설정하면 패널이 선택형 `artex-jepa` 사이드카에 작업의 기록 프록시가 캡처한 트래픽의 점수 산정을 요청할 수 있습니다. 이때 비밀 정보가 없는 구조 설명을 사용합니다. 사이드카는 범위를 넓히거나 요청을 금지하지 않으며, 느리거나 작동하지 않아도 작업을 막지 않습니다. 모델은 학습되지 않은 상태로 시작합니다. `ARTEX_JEPA_RECORD=true`로 전이를 기록하고 먼저 학습시키거나, 게시된 체크포인트를 다운로드하세요. `docker-compose.jepa.yml` 오버레이(또는 Helm의 `jepa.enabled`)로 시작합니다. [docs/jepa.md](docs/ko/jepa.md)를 참조하세요.

**공통 플래그**: `./start.sh -addr :8787 -proxy :8788`(`-addr`는 프런트엔드/API, `-proxy`는 트래픽 기록 프록시).

<a id="external-postgresql"></a>

### 외부 PostgreSQL

ARTEX는 이미 외부 PostgreSQL 16+ 인스턴스를 지원합니다. `docker-compose.yml`의 `postgres` 서비스는 함께 제공되는 기본 구성일 뿐입니다. 데이터베이스는 시작 시 설정되며 시스템의 단일 기준 정보원이므로, UI에서 실행 중에 데이터베이스를 전환하는 기능은 없습니다. 다른 인스턴스를 사용하려면 환경 변수를 변경하고 서버를 다시 시작하세요.

전체 연결 문자열이나 개별 항목 중 하나로 연결을 설정하세요.

- **`ARTEX_PG_DSN`**: 전체 PostgreSQL 연결 URL(예: `postgres://artex:pass@db.example.internal:5432/artex?sslmode=require`). 설정하면 `ARTEX_PG_*` 변수보다 우선합니다. 사용자 이름이나 비밀번호에 URL 특수 문자가 있으면 직접 퍼센트 인코딩해야 합니다.
- **`ARTEX_PG_*` 개별 항목**(비밀번호에 `/`, `?`, `%`, `@`, `:`, 공백이 있을 때 권장합니다. ARTEX가 사용자 이름과 비밀번호를 퍼센트 인코딩하고 시작할 때 환경에서 `ARTEX_PG_PASSWORD`를 제거합니다):
  - `ARTEX_PG_HOST` — PostgreSQL 호스트
  - `ARTEX_PG_PORT` — PostgreSQL 포트(기본값 `5432`)
  - `ARTEX_PG_USER` — 데이터베이스 사용자
  - `ARTEX_PG_PASSWORD` — 데이터베이스 비밀번호(URL 인코딩하지 않은 원본 값)
  - `ARTEX_PG_DBNAME` — 데이터베이스 이름
  - `ARTEX_PG_SSLMODE` — TLS 모드(`disable`, `require`, `verify-ca`, `verify-full`)

#### 함께 제공되는 `postgres` 서비스 없이 Compose 사용

Docker Compose에서 외부 PostgreSQL 서버를 사용해 ARTEX를 실행하려면 `docker-compose.yml`에서 `postgres` 서비스, `depends_on` 블록, `pgdata` 볼륨을 제거하고 `artex`가 사용자의 데이터베이스를 가리키도록 설정하세요.

```yaml
services:
  artex:
    image: ghcr.io/baarai/artex:latest
    security_opt:
      - "no-new-privileges:true"
    environment:
      # Option A: individual parts (recommended; percent-encodes special characters)
      ARTEX_PG_HOST: ${ARTEX_PG_HOST:?Set ARTEX_PG_HOST in .env}
      ARTEX_PG_PORT: ${ARTEX_PG_PORT:-5432}
      ARTEX_PG_USER: ${ARTEX_PG_USER:-artex}
      ARTEX_PG_PASSWORD: ${ARTEX_PG_PASSWORD:?Set ARTEX_PG_PASSWORD in .env}
      ARTEX_PG_DBNAME: ${ARTEX_PG_DBNAME:-artex}
      ARTEX_PG_SSLMODE: ${ARTEX_PG_SSLMODE:-require}
      # Option B: full DSN (overrides ARTEX_PG_* when set)
      # ARTEX_PG_DSN: ${ARTEX_PG_DSN}
      ARTEX_JWT_KEY_DIR: /app/keys
    ports:
      - "${ARTEX_BIND_ADDR:-127.0.0.1}:8787:8787"
      - "127.0.0.1:8788:8788"
    volumes:
      - ./data:/app/data
      - ./keys:/app/keys
    restart: unless-stopped
```

#### 로컬 디스크 사용량 (`data/`)

PostgreSQL을 외부 호스트로 옮겨도 런타임 `data/` 디렉터리가 로컬 디스크에서 이동하지는 **않습니다**. `data/`에는 디스크로 넘겨 저장한 HTTP/TCP 트래픽 블롭(`data/traffic/_blobs`), LLM 대화 기록, 작업용 파일, 로컬 작업 아카이브가 계속 저장됩니다. 따라서 `data/`가 작은 볼륨에 있으면 작업량이 많을 때 호스트 디스크가 가득 찰 수 있습니다. `data/`를 충분한 크기의 볼륨에 마운트하고, 오래된 작업 아카이브를 객체 스토리지로 옮기려면 `ARTEX_ARCHIVE_STORAGE=s3` 설정을 고려합니다([작업 아카이브 스토리지](docs/ko/task-archive-storage.md) 참조).

### 리버스 프록시 배포 (HTTPS / 443만 노출)

프런트엔드, API, SSE 스트림은 포트 8787을 함께 사용합니다(바이너리는 기본적으로 `127.0.0.1:8787`에서 수신하고, Docker 컨테이너는 `127.0.0.1`에 포트를 게시합니다). 활동 스트림도 기본적으로 동일 출처를 사용하므로 **`NEXT_PUBLIC_SSE_BASE`를 설정할 필요가 없습니다**. 443만 노출하고 8787은 내부에 둡니다.

SSE는 연결을 오래 유지하며 이벤트를 계속 전송하므로 프록시에서 **버퍼링을 비활성화해야 합니다**. 그렇지 않으면 브라우저가 연결되더라도 이벤트를 받지 못합니다.

북마크에 저장된 `http://` URL이 암호화되지 않은 상태로 앱에 도달하지 않도록 먼저 일반 HTTP를 리디렉션합니다.

```nginx
server {
    listen 80;
    server_name your.domain.com;
    return 301 https://$host$request_uri;
}
```

그다음 TLS 서버를 설정합니다.

```nginx
server {
    listen 443 ssl;
    server_name your.domain.com;
    # ssl_certificate / ssl_certificate_key ...

    location / {
        # 512 MiB combined file limit plus 1 MiB of multipart metadata.
        client_max_body_size 513m;
        proxy_request_buffering off;

        proxy_pass http://127.0.0.1:8787;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # SSE essentials: buffering off, long timeouts, HTTP/1.1
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 3600s;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

**프록시 뒤에서의 로그인 요청 횟수 제한**: 로그인 시도는 클라이언트 IP당 분당 10회까지 허용됩니다. 프록시 뒤에서는 모든 요청이 프록시 주소에서 오므로, 추가 설정이 없으면 모든 사용자가 한도를 공유합니다. 공격자가 로그인을 10회 실패하면 관리자를 포함한 모든 사용자의 로그인이 최대 15분 동안 차단됩니다. `X-Forwarded-For` 줄을 유지하고, `ARTEX_TRUSTED_PROXIES`(쉼표로 구분한 CIDR 목록, 기본값은 비어 있음)를 ARTEX에서 확인되는 프록시 연결 주소로 설정합니다.

- **nginx와 ARTEX가 모두 호스트에서 실행되는 경우**(바이너리, `./start.sh`): 연결 상대는 `127.0.0.1`입니다. `ARTEX_TRUSTED_PROXIES=127.0.0.1/32`로 ARTEX를 시작합니다.
- **nginx는 호스트에서, ARTEX는 Docker에서 실행되는 경우**(`docker-compose.yml`): 연결은 `127.0.0.1`이 아니라 Docker 브리지 게이트웨이(`172.x` 주소)를 거쳐 컨테이너에 도달합니다. `docker network inspect artex_default --format '{{(index .IPAM.Config 0).Gateway}}'`로 게이트웨이를 찾습니다(네트워크 이름은 `<project directory>_default`입니다). `.env`에 `ARTEX_TRUSTED_PROXIES=<gateway>/32`를 넣은 뒤 `docker compose up -d`를 실행합니다.

목록에 있는 연결 상대에 대해서는 ARTEX가 `X-Forwarded-For`를 오른쪽부터 읽고 신뢰하는 프록시가 아닌 첫 번째 주소를 사용합니다. 그 밖의 연결 상대가 보낸 헤더는 무시합니다. 직접 운영하는 프록시만 신뢰 대상으로 지정합니다. 신뢰하는 연결 상대는 어떤 클라이언트 주소든 주장할 수 있습니다.

**보안 헤더**: 모든 응답에 `X-Content-Type-Options: nosniff`, 동일 출처 리퍼러 정책, `frame-ancestors 'self'` CSP가 포함됩니다. 콘솔 문서에는 `Permissions-Policy`와 COOP/CORP도 추가됩니다. `Strict-Transport-Security`는 요청이 HTTPS로 들어온 것으로 확인될 때만 전송됩니다. 즉, TLS로 직접 들어오거나 신뢰하는 프록시가 `X-Forwarded-Proto: https`를 전달한 경우입니다. 위의 동일한 목록으로 이를 활성화할 수 있으므로, nginx가 앞에 있다면 `ARTEX_TRUSTED_PROXIES`를 설정한 뒤 443 서버가 HSTS를 포함해 응답합니다.

**콘솔 임베드**: 제어 플레인에서 콘솔을 iframe으로 표시하려면 `ARTEX_FRAME_ANCESTORS`에 HTTPS 상위 출처(예: `https://console.example.com`)를 쉼표로 구분해 설정합니다. 목록이 비어 있지 않으면 CSP `frame-ancestors`에 해당 출처가 포함되고 `X-Frame-Options`는 생략됩니다. 목록이 비어 있으면(기본값) `frame-ancestors 'self'`와 `X-Frame-Options: SAMEORIGIN`이 유지됩니다. 직접 관리하는 출처만 넣습니다. 해당 출처의 페이지는 로그인한 운영자의 세션을 사용해 콘솔을 프레임에 표시할 수 있습니다. 일반 HTTP는 허용되지 않습니다(CSP가 해당 출처의 HTTPS 업그레이드도 일치 대상으로 처리합니다).

> SSE가 페이지와 다른 출처를 사용해야 할 때만(예: 전용 하위 도메인) **빌드 시** `NEXT_PUBLIC_SSE_BASE`를 설정합니다(`next build` 중 정적 번들에 포함되므로 컨테이너 실행 시 설정해도 효과가 없습니다).

---

## 운영

### 빈 도구 호출 문제 해결

작업의 세션 대화 기록에서 문제가 있는 도구 호출을 펼쳐 **Command**와 **Output**을 비교합니다. `UNTRUSTED_OUTPUT` 표식은 도구 출력의 경계를 나타냅니다. 정상적으로 표시되는 표식이며 문제를 해결하는 동안에도 활성화해 두어야 합니다.

- **Command에 `{}`가 표시되는 경우.** 기록된 도구 입력이 빈 JSON 객체입니다. 명령이 필요한 도구라면 명령 인수가 누락되었다는 뜻입니다. 어떤 모델과 버전이 호출을 생성했는지 확인합니다.
- **Command에 `(empty)` 또는 `(failed to load)`가 표시되는 경우.** 대화 기록에 표시할 입력 세부 정보가 없거나 이를 가져오지 못했습니다. 세션 기록에 명령이 있다면 보고서에 이 불일치를 포함합니다.
- **Output에 `[]`가 표시되는 경우.** 기록된 결과 본문입니다. 무엇이 실행되었는지 결론 내리기 전에 해당 행의 성공·실패 표시와 입력을 각각 확인합니다.

문제가 반복되면 ARTEX 버전 또는 커밋, 모델과 버전, 문제가 있는 입력과 결과에서 민감 정보를 제거한 발췌 내용을 공유합니다. 공유하기 전에 자격 증명, 대상 데이터, 그 밖의 민감한 내용을 삭제합니다.

### 게시된 취약점 권고문 검토

CVE 및 GHSA 검토 절차는 [게시된 취약점 권고문 검토](docs/ko/operator-advisory-review.md)를 참조합니다.

<a id="backups"></a>

### 백업

`scripts/backup.sh`는 Postgres 데이터베이스(선택적으로 데이터 디렉터리도 포함)를 덤프하고, 출력에 타임스탬프를 붙이며 오래된 백업을 정리합니다.

```bash
scripts/backup.sh --with-data          # db dump + host data/ archive, keep 14
scripts/backup.sh --keep 7             # db only, keep 7
```

> **`docker-compose.desktop.yml`을 사용하는 경우(이름이 지정된 볼륨):** `--with-data`는 Docker가 관리하는 `data` 볼륨이 아니라 호스트의 `./data` 디렉터리를 아카이브합니다. `docker compose -f docker-compose.yml -f docker-compose.desktop.yml cp artex:/app/data ./data`로 이름이 지정된 볼륨을 직접 백업하거나(GHCR에서는 `-f docker-compose.ghcr.yml -f docker-compose.desktop.yml` 사용), `docker run --rm -v <project>_data:/from:ro -v "$PWD/backups":/to alpine tar -czf /to/artex-data.tar.gz -C /from .`로 아카이브합니다(여기서 `<project>_data`는 Compose 프로젝트의 `data` 볼륨입니다. `docker compose -f docker-compose.yml -f docker-compose.desktop.yml config --volumes`와 `docker volume ls`로 볼륨 이름을 확인하고, 프로젝트의 `keys` 볼륨도 같은 방식으로 백업합니다).

`postgres` 서비스가 실행 중이고 대상 데이터베이스가 비어 있을 때 덤프를 복원합니다.

```bash
gunzip -c backups/artex-db-<timestamp>.sql.gz | docker compose exec -T postgres \
  sh -c 'exec psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

저장된 비밀 정보(LLM API 키, 프록시 및 게이트웨이 사용자 지정 헤더, MCP 환경 변수, 작업 자격 증명, 알림 채널 설정,
채팅 봇 토큰,
Brave/Tavily 검색 키, 웹 검색 및 전역 프록시, 사용자 지정 도구의 실행 명세,
캡처 프록시 재작성 규칙)는
`keys/secret.key`에 있는 키로 데이터베이스에서 암호화됩니다(이 키는 처음 시작할 때 생성되며, 권한 모드는 0600이고 `jwt.key` 옆에 있습니다). **이 키가 없는 데이터베이스 백업으로는 해당 비밀 정보를 복원할 수 없습니다**. 덤프와 함께 `keys/`를 별도로 백업합니다. 영구 디스크가 없는 배포에서는 `ARTEX_SECRET_KEY`를 설정합니다(32바이트, base64 또는 hex 형식. 예: `openssl rand -base64 32`). 데이터베이스에 암호화된 비밀 정보가 있는데 사용할 수 있는 키가 없으면 ARTEX는 시작을 거부합니다.

일일 cron 예시(03:20, 운영자 crontab):

```
20 3 * * * cd /path/to/ARTEX && scripts/backup.sh --with-data >> backups/backup.log 2>&1
```

### 업데이트 및 업그레이드

> 업그레이드는 프로그램만 교체하며 데이터는 건드리지 않습니다. Postgres 볼륨 `pgdata`, `./data`
> (트래픽 인덱스, 작업 파일, 대화 기록), `./keys` (`jwt.key`, `secret.key`), `./skills`가
> 보존됩니다. **수동으로 데이터베이스를 조작할 필요는 없습니다**. ARTEX는 시작할 때마다 내장된
> `schema.sql` 기준 스키마를 적용한 다음, [대기 중인 마이그레이션](docs/ko/ARCHITECTURE.md#database-migrations)을 의존성 순서대로 각각
> 별도의 트랜잭션에서 적용합니다. 새 바이너리를 재시작하면 업그레이드가 완료됩니다. 업그레이드 전에 `./data`, `keys/`와
> 데이터베이스를 백업합니다.

> **[Docker Desktop 오버레이](#docker-desktop-on-windows-and-macos)(Windows/macOS)에서는** `data`,
> `keys`, `skills`가 호스트 디렉터리가 아닌 이름 있는 볼륨입니다. `data`와 `keys`는
> 업그레이드 후에도 그대로 유지되지만, `skills` 볼륨에는 처음 생성될 때만 이미지의 내용이
> 채워집니다. 따라서 새 이미지에서 업데이트된 내장 스킬은 기존 볼륨에 반영되지 않습니다. 업그레이드한
> 뒤 로컬 체크아웃이 있다면 `docker compose -f docker-compose.yml -f
> docker-compose.desktop.yml cp ./skills/. artex:/app/skills`로 갱신합니다. 체크아웃이 없는 GHCR 설치 환경이라면
> 먼저 스택을 중지한 다음(`docker compose -f docker-compose.ghcr.yml -f
> docker-compose.desktop.yml down`, 로컬 빌드라면 `-f docker-compose.yml`) 볼륨을
> 제거합니다(`docker volume rm <project>_skills`. 프로젝트의 볼륨 이름은 `docker compose ... config --volumes` / `docker volume ls`로 확인합니다). 그러면 다음 시작 시 새
> 이미지의 내장 스킬로 볼륨이 다시 채워집니다. 또는 사용자 지정 스킬이 있는 호스트 디렉터리를 바인드 마운트할 수 있습니다.

**업데이트 배너(선택 기능, 기본적으로 꺼짐)**: `ARTEX_UPDATE_CHECK=1`로 ARTEX를 시작하면
공개 GitHub 릴리스 API에 최신 태그를 조회합니다. 조회는 최대 24시간에 한 번이며 결과는 메모리에 캐시됩니다.
조회에 실패해도 해당 기간에는 재시도하지 않습니다. 새 릴리스가 있으면 웹 UI에
Releases로 연결되는 닫을 수 있는 배너가 표시됩니다. 요청에서 전송하는 정보는 `User-Agent: artex-update-check`뿐입니다.
설정하지 않으면 ARTEX는 업데이트 요청을 보내지 않고 배너도 표시하지 않습니다.

#### 2026-10-23 이전에 만든 클론에서 업그레이드

이날 커밋 메타데이터에서 개인 이메일 주소를 제거하기 위해 저장소 기록을 다시 작성했습니다.
그전에 만든 클론은 fast-forward할 수 없으며, 이제 `./update.sh`는 오래된 코드를
조용히 다시 빌드하는 대신 중지합니다. 한 번 복구한 뒤 평소처럼 업그레이드합니다.

```bash
git stash                 # only if you have local changes
git fetch origin
git reset --hard origin/main
git stash pop             # only if you stashed
```

데이터에는 영향이 없습니다. `./data`, `pgdata` 볼륨, `./skills`는 git 기록에 포함되지 않습니다.

#### 옵션 1: 원클릭 업데이트 스크립트

```bash
cd ARTEX
./update.sh
```

스크립트는 선택에 따라 `git pull`을 실행한 뒤 **① Docker update**(패널, 러너,
샌드박스 이미지를 다시 빌드하고 `artex`와 `artex-runner`를 다시 생성) 또는 **② local build update**(프런트엔드
정적 자산을 다시 빌드하고 `./artex`를 다시 컴파일)를 제시합니다. ②의 변경 사항을 적용하려면 프로세스를 재시작합니다.

#### 옵션 2: Docker(Compose 또는 GHCR 이미지)

```bash
cd ARTEX
git pull
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d artex artex-runner
docker image prune -f            # optional
```

`--profile build-only` 빌드는 `./update.sh`와 마찬가지로 작업별 샌드박스 이미지를
체크아웃과 일치하게 유지합니다. 이 단계가 없으면 `Dockerfile.worker` 또는
`Dockerfile.egress-proxy`가 변경된 코드를 받아와도 실행 중인 스택은 이전 이미지를 계속 사용합니다(#900).

미리 빌드된 `ghcr.io/baarai/artex` 컨테이너를 직접 실행한다면 새 태그를 받습니다(`docker pull
ghcr.io/baarai/artex:latest` 또는 고정된 `:v<version>`). 그런 다음 동일한
`/app/data`와 `/app/keys` 마운트로 컨테이너를 다시 생성합니다. 미리 빌드된 Compose 스택을 실행한다면 다음과 같이 업데이트합니다.

```bash
docker compose -f docker-compose.ghcr.yml --profile build-only pull
docker compose -f docker-compose.ghcr.yml up -d
```

#### 옵션 3: 미리 빌드된 바이너리

새 zip 파일을 다운로드하고 이전 프로세스를 중지합니다. `config.json`과
`data/`는 유지한 채 `artex`와 `skills/`를 덮어쓴 다음 재시작합니다.

```bash
cp -r <extracted dir>/skills ./ && cp <extracted dir>/artex ./
./start.sh
```

#### 옵션 4: 소스에서 빌드

```bash
git pull
cd web && npm ci && npm run build:static && cd ..
rm -rf server/webui/dist && mkdir -p server/webui && cp -r web/out server/webui/dist
CGO_ENABLED=0 go build -tags embedui -o artex ./cmd/artex
# restart ./start.sh
```

---

## 개발

```bash
./dev.sh    # backend(:8787) + traffic proxy(:8788) + frontend next dev(:5173) → http://localhost:5173
```

- 백엔드: `go run ./cmd/artex` (`-tags embedui`가 없으면 프런트엔드가 내장되지 않습니다)
- 프런트엔드: `cd web && npm run dev` (`/api`는 백엔드로 역방향 프록시되며 핫 리로드를 지원합니다)
- 테스트: `go test ./...`
- 빠른 CI 검사를 로컬에서 재현: `./scripts/verify.sh` (`-race`와 정적 웹 빌드를 포함하려면 `--full`, `govulncheck`를 포함하려면 `--security`를 추가합니다)
- 보안 검사: `govulncheck`를 설치하고 `./scripts/verify.sh --security`를 실행합니다(CI는 모든 푸시와 풀 리퀘스트에서 이 검사를 실행합니다)
- 모의 미리보기(백엔드 없음): `cd web && NEXT_PUBLIC_MOCK=1 npm run dev`

---

## 아키텍처

ARTEX는 **LLM 다중 에이전트 기반 자율 침투 테스트 시스템**입니다. Go 단일체
백엔드(Next.js UI 내장)와 PostgreSQL로 구성됩니다. 에이전트 기능은
[`norma`](https://github.com/Autumn-27/norma) SDK(`agentcore` / `tool` / `permission` / `harness` /
`memory` / `transcript`)에서 제공됩니다. 핵심은 **이중 그래프 아키텍처**이며,
여기에 **워커 간 프로세스 수준 정보 교환**과 **플래너의 여러 라운드에 걸친 공유 할 일 목록**이라는 두 가지 자율 실행
메커니즘이 더해집니다.

```mermaid
flowchart TB
  subgraph FE["Frontend Next.js (go:embed embedded single binary)"]
    UI["Dashboard · Tasks · Assets · Coverage graph · Traffic · Workspace · System settings"]
  end
  subgraph SRV["server (Go net/http)"]
    API["REST /api/*  JWT auth  SSE"]
    ENG["engine scheduling loop"]
    MGR["Manager  task/engine/store lifecycle"]
  end
  subgraph AG["agent (norma SDK)"]
    GO["goals  goal decomposition + scope extraction"]
    PL["planner  the planner (sole intent generator)"]
    WK["worker  executor ×N"]
    MA["mainagent  human-in-the-loop"]
  end
  subgraph DB["PostgreSQL"]
    AGRAPH["Asset graph  assets / companies / task_scope"]
    EGRAPH["Exploration graph  exploration_nodes / anchors / activity"]
  end
  subgraph SUB["Supporting subsystems"]
    PROXY["Traffic recording proxy  MITM + CA tracing"]
    GUARD["guard / intercept  tool approval gate"]
    ENR["enrich  DNS / HTTP async enrichment"]
    EXT["MCP · skills · memory · report"]
  end

  UI -->|HTTP| API
  API --> MGR --> ENG
  ENG --> PL
  ENG --> WK
  API --> MA
  API --> GO
  PL --> DB
  WK --> DB
  MA --> DB
  GO --> DB
  WK -->|"Bash / HTTP fully traced"| PROXY
  WK --> GUARD
  WK --> ENR
  PL -.-> EXT
  WK -.-> EXT
  MA -.-> EXT
```

| 계층 | 역할 |
| --- | --- |
| **프런트엔드** | `go:embed`로 내장된 Next.js 정적 내보내기 결과. 작업, 자산, 탐색 그래프와 커버리지 그래프, 트래픽, 사람 참여형 채팅을 제공합니다 |
| **server** | `net/http` 라우팅, JWT 인증, SSE를 담당합니다. `Manager`가 작업, 엔진, DB 저장소를 관리합니다 |
| **engine** | 작업당 하나의 `plannerLoop`와 N개의 워커 고루틴을 실행합니다. 의도(intent) 선점, 시간 초과, 일시 중지, 드레인을 처리합니다 |
| **agent** | goals / planner / worker / mainagent로 구성됩니다. `ToolSet`이 이중 그래프를 LLM 도구로 제공합니다 |
| **db** | PostgreSQL 영속 저장소(pgx)입니다. 시작할 때 내장 스키마와 마이그레이션을 적용합니다 |
| **지원 시스템** | 트래픽을 기록하는 MITM 프록시, 승인 게이트, 비동기 정보 보강, MCP/스킬/메모리/보고서로 구성됩니다 |

코드 수준의 구조(실행 흐름, 신뢰 경계, 설계 결정)는
[docs/ARCHITECTURE.md](docs/ko/ARCHITECTURE.md)를 참조합니다. 시작 절차, 설정 우선순위,
백업, 키 교체는 [docs/OPS.md](docs/ko/OPS.md)를 참조합니다.

---

## 보안

취약점은 GitHub Security Advisories를 통해 비공개로 신고해 주세요. 자세한 내용은
[SECURITY.md](SECURITY.ko.md)를 참조하세요.

운영 환경의 보안 특성:

- **저장된 비밀 정보**: LLM 키·프록시·게이트웨이 헤더, MCP 환경, 작업 자격증명, 알림 설정,
  챗봇 토큰,
  검색 키, 프록시, 사용자 지정 도구 실행 명세, 캡처 프록시 재작성 규칙, 트래픽
  증거 스냅샷은
  `keys/secret.key`(또는 `ARTEX_SECRET_KEY`)를 사용해 AES-256-GCM으로 암호화합니다. 암호화된 데이터가
  있는데 사용할 수 있는 키가 없으면 ARTEX는 시작하지 않습니다.
- **최초 실행 소유권 확인**: `/setup`에는 시작 시 출력되는 일회용 토큰이 필요합니다. UI는 기본적으로
  `127.0.0.1`에 바인딩됩니다.
- **로그인 보호**: 클라이언트 IP당 분당 시도 횟수를 10회로 제한합니다. 리버스 프록시 뒤에서도
  클라이언트 IP를 정확히 식별할 수 있도록 `ARTEX_TRUSTED_PROXIES`를 제공합니다.
- **신뢰할 수 없는 도구 출력**: 기본적으로 모든 에이전트가 이를 데이터로 취급하도록 구분합니다(프롬프트 인젝션 경계).
- **릴리스 무결성**: 릴리스 아카이브에 SHA-256 체크섬, CycloneDX SBOM, GitHub 빌드 출처 증명을
  제공합니다.

---

## 프로젝트 소개

이 저장소는 원래 [Autumn-27](https://github.com/Autumn-27)이 만든 ARTEX를 커뮤니티에서 이어받아 활발히 유지·관리하는 곳입니다. 원본과는 다른 자체 기능과 수정 사항이 있으며, 같은 AGPL-3.0 라이선스 아래 [CHANGELOG.md](docs/ko/CHANGELOG.md)에 기록합니다. 원본 저장소는 더 이상 공개되어 있지 않으므로 링크는 작성자의 프로필로 연결됩니다.

---

## 참고 자료 및 선행 사례

- [Cairn](https://github.com/oritera/Cairn)
- 승인 세부 정보 UI는 [AegisHook](https://github.com/RuoJi6/AegisHook)에서 영감을 받았습니다.

---

## 라이선스 및 면책 조항

### 오픈 소스 라이선스

이 프로젝트에는 **GNU Affero General Public License v3.0 (AGPL-3.0)**이 적용됩니다. 전체 조건은
[LICENSE](LICENSE) 파일을 참조하세요.

누구나 이 프로젝트를 사용·수정·배포할 수 있지만, **파생 저작물도 AGPL-3.0에 따라
오픈 소스로 공개해야 합니다**. 특히 **이 프로젝트를 수정한 뒤 네트워크를 통해
사용자에게 제공한다면(예: 온라인 서비스), 해당 사용자에게 관련된 전체 소스 코드를
제공해야 합니다**.

> **중요**: 오픈 소스 라이선스는 소프트웨어의 사용 방식을 제한하지 않습니다. 아래의 사용
> 제한과 면책 조항은 유지·관리자가 추가한 조건입니다.

**ARTEX는 공격적 보안 도구입니다. 본인이 소유하거나 테스트에 대한 명시적 허가를 받은
시스템에만 사용하세요(본인의 실습 환경, 소속 조직의 자산 또는 공개된 범위와 참여 규칙에
포함된 버그 바운티·취약점 공개 프로그램의 대상). 허가 없이 사용하는 행위는 이 조건을 위반합니다.**

### 허용되는 사용

- 이 프로젝트의 소스 코드를 읽고 배우고 연구합니다.
- 본인이 소유한 시스템이나 격리된 실습 환경에서 실행합니다.
- 허가받은 버그 바운티·취약점 공개 프로그램의 대상을 공개된
  범위와 참여 규칙에 따라 점검합니다.
- 학술 연구와 코드 리뷰에 사용합니다.

### 금지 행위

- 소유자의 명시적 허가 없이 웹사이트, 온라인 서비스 또는 네트워크에 연결된 시스템을
  스캔·탐색·악용·공격합니다.
- 프로그램이 공개한 범위를 벗어나 테스트하거나 참여 규칙을 위반합니다.
- 불법 침입, 데이터 절도, 갈취, 서비스 거부 공격 또는 파괴적이거나 범죄에 해당하는
  활동에 사용합니다.
- 본인의 국가나 지역의 법률 및 규정을 위반하는 방식으로 사용합니다.

### 법규 준수 책임

사용자는 사이버보안, 데이터 보호 및 컴퓨터 범죄에 관한 본인 국가나 지역의 모든 법률과
규정을 준수해야 합니다. **이 도구의 사용으로 발생하는 모든 법적 책임과 결과는
사용자가 부담합니다.**

### 면책 조항

이 프로젝트는 명시적이든 묵시적이든 어떠한 보증도 없이 "있는 그대로" 제공됩니다. 작성자와
기여자는 이 도구의 사용으로 발생한 직접적·간접적 손실, 데이터 손실, 시스템 손상 또는 법적
분쟁에 대해 책임지지 않습니다(올바르게 사용했는지 여부와 관계없음). **이 프로젝트를 다운로드·설치하거나
사용하면 위의 모든 조건을 읽고 이해했으며 이에 동의한 것으로 간주합니다.**

## 컨테이너 샌드박스 (`ARTEX_SANDBOX=required` 기본값)

> **호환성이 깨지는 변경 사항:** `ARTEX_SANDBOX`의 기본값은 `required`입니다. 에이전트 명령
> (`Bash`, shell, 사용자 지정 명령·스크립트 도구)은 패널 컨테이너가 아닌, `artex-runner`를 통해
> 작업별로 생성되는 일회용 `artex-worker` 컨테이너 안에서 실행됩니다.
> `artex-runner`를 사용할 수 없으면 ARTEX는 새 작업의 시작을 거부하고 실행 중인
> 작업을 일시 중지하며, 로컬 실행으로 대체하지 않습니다. 로컬 개발을 위해
> 명시적으로 사용하지 않으려면 `ARTEX_SANDBOX=off`를 설정하세요. 그러면 시작 시 눈에 띄는 배너를 로그에 남기고
> 각 작업의 이벤트 로그에 `sandbox=off`를 기록합니다.

러너, 워커, 프록시 서비스는 `docker-compose.yml`과
GHCR compose 파일에 포함되어 있습니다. `install.sh`와 `update.sh`는 `ARTEX_RUNNER_TOKEN`을 생성하고
세 이미지를 빌드합니다.

```bash
./install.sh          # first install
./update.sh           # existing checkout
```

소스 체크아웃에서 수동으로 설치하는 경우:

```bash
# Set ARTEX_RUNNER_TOKEN in .env once: paste after ARTEX_RUNNER_TOKEN= what the
# next command prints. Compose runs no command it finds in .env.
openssl rand -hex 32
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
```

`.env`에 `ARTEX_RUNNER_TOKEN=$(openssl rand -hex 32)`와 같은 줄을 넣으면 해당
문자들이 그대로 토큰이 되어 모든 설치에서 같은 토큰을 사용하게 됩니다. 패널과
`artex-runner`는 `$(` 또는 `${`가 포함된 토큰으로는 시작하지 않습니다.

공개된 이미지에서 설치하는 경우:

```bash
# ARTEX_RUNNER_TOKEN must be set in .env.
docker compose -f docker-compose.ghcr.yml --profile build-only pull
docker compose -f docker-compose.ghcr.yml up -d
```

`docker-compose.sandbox.yml`은 기존 명령과의 호환성을 위한 오버레이로 남아 있지만
더 이상 필요하지 않습니다.

러너 API, 작업별 내부 네트워크, HTTP/SOCKS5 외부 송신(egress) 허용 목록 프록시,
보안 경계에 관한 내용은 [`docs/SANDBOX.md`](docs/ko/SANDBOX.md)를 참조하세요.
