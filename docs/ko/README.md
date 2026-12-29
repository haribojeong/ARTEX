# ARTEX 한글 문서

영어 원문은 그대로 두고 한글본을 따로 만들었습니다. 기준 커밋은 `b897785b`입니다. 원문이 바뀌면 한글본이 뒤처질 수 있으며, 내용이 다르면 원문이 우선합니다.

## 수준별 안내서

| 단계 | 읽을 사람 | 분량 |
| --- | --- | --- |
| [1단계 입문](guide/1-입문.md) | 개발·보안을 모르는 사람 | 약 5분 |
| [2단계 실무](guide/2-실무.md) | 설치해서 쓰고 운영하는 사람 | 약 15분 |
| [3단계 심화](guide/3-심화.md) | 코드를 고치거나 보안 구조를 검토하는 사람 | 약 30분 |

아래 표의 "단계"는 어느 수준에서 읽으면 좋은지를 나타냅니다.

## 처음 시작

| 한글본 | 단계 | 내용 | 원문 |
| --- | --- | --- | --- |
| [README.md](../../README.ko.md) | 1–2 | 전체 소개, 설치 방법, 기능, 설정, 환경 변수 | [영어](../../README.md) |
| [INSTALL.md](../../INSTALL.ko.md) | 2 | 설치, 첫 로그인, 업데이트, 설치 오류 해결 | [영어](../../INSTALL.md) |
| [SECURITY.md](../../SECURITY.ko.md) | 2–3 | 보안 정책, 취약점 신고, 격리와 신뢰 경계 | [영어](../../SECURITY.md) |
| [CONTRIBUTING.md](../../CONTRIBUTING.ko.md) | 3 | 기여 방법, 시험과 PR 규칙 | [영어](../../CONTRIBUTING.md) |
| [CHANGELOG.md](CHANGELOG.md) | 2–3 | 버전별 변경 이력 | [영어](../../CHANGELOG.md) |
| [.github/pull_request_template.md](github/pull_request_template.md) | 3 | PR 본문 양식 | [영어](../../.github/pull_request_template.md) |

## 구조와 운영

| 한글본 | 단계 | 내용 | 원문 |
| --- | --- | --- | --- |
| [docs/ARCHITECTURE.md](ARCHITECTURE.md) | 3 | 코드 구조, 실행 흐름, 신뢰 경계 | [영어](../ARCHITECTURE.md) |
| [docs/OPS.md](OPS.md) | 2 | 시작, 설정 우선순위, 백업·복구, 키 교체 | [영어](../OPS.md) |
| [docs/local-systemd-deployment.md](local-systemd-deployment.md) | 2 | systemd로 직접 설치해 운영하기 | [영어](../local-systemd-deployment.md) |
| [deploy/helm/artex/README.md](deploy/helm/artex/README.md) | 3 | Kubernetes 배포용 Helm 차트 | [영어](../../deploy/helm/artex/README.md) |
| [deploy/helm/artex/templates/NOTES.txt](deploy/helm/artex/templates/NOTES.txt) | 2 | Helm 설치 뒤 나오는 안내문 | [영어](../../deploy/helm/artex/templates/NOTES.txt) |
| [docs/task-archive-storage.md](task-archive-storage.md) | 2 | 작업 보관 저장소(로컬 디스크, S3 호환) | [영어](../task-archive-storage.md) |
| [scripts/sql/README.md](scripts/sql/README.md) | 3 | 운영 중 작업 조회 색인 추가 | [영어](../../scripts/sql/README.md) |
| [docs/install-video-script.md](install-video-script.md) | 1 | 설치 영상 대본 | [영어](../install-video-script.md) |

## 격리와 접근 통제

| 한글본 | 단계 | 내용 | 원문 |
| --- | --- | --- | --- |
| [docs/SANDBOX.md](SANDBOX.md) | 3 | 패널과 워커를 나누는 샌드박스 | [영어](../SANDBOX.md) |
| [docs/LANDLOCK.md](LANDLOCK.md) | 3 | 워커 파일 시스템 정책(Landlock) | [영어](../LANDLOCK.md) |
| [docs/MCP-CONTAINERS.md](MCP-CONTAINERS.md) | 3 | 작업별 컨테이너에서 stdio MCP 실행 | [영어](../MCP-CONTAINERS.md) |
| [docs/managed-execution-scope-and-audit.md](managed-execution-scope-and-audit.md) | 3 | 관리형 실행의 범위와 접근 감사 | [영어](../managed-execution-scope-and-audit.md) |
| [docs/network-access.md](network-access.md) | 2 | 에이전트의 명시적 네트워크 접근 요청 | [영어](../network-access.md) |
| [docs/runtime-script-targets.md](runtime-script-targets.md) | 3 | 필수 Docker 모드에서 스크립트 대상 추출 | [영어](../runtime-script-targets.md) |
| [docs/login-guard.md](login-guard.md) | 2 | 비밀번호 오류로 계정이 잠기지 않게 막는 장치 | [영어](../login-guard.md) |
| [docs/bubblewrap-backend-plan.md](bubblewrap-backend-plan.md) | 3 | bubblewrap 계획이 Docker로 대체된 결정 기록 | [영어](../bubblewrap-backend-plan.md) |
| [docs/sandbox-runtime-evaluation.md](sandbox-runtime-evaluation.md) | 3 | 샌드박스 실행 환경 비교와 현재 결정 | [영어](../sandbox-runtime-evaluation.md) |
| [egress-guard/README.md](egress-guard/README.md) | 3 | DNS 기반 외부 송신 허용 목록 | [영어](../../egress-guard/README.md) |
| [hardening/README.md](hardening/README.md) | 2 | 외부 코드를 받기 전에 승인받는 규칙 | [영어](../../hardening/README.md) |

## 점검 기능

| 한글본 | 단계 | 내용 | 원문 |
| --- | --- | --- | --- |
| [docs/ctf-mode.md](ctf-mode.md) | 2 | 격리된 실습 환경용 작업 모드 | [영어](../ctf-mode.md) |
| [docs/android.md](android.md) | 2 | Android 앱 점검 | [영어](../android.md) |
| [docs/ghidra.md](ghidra.md) | 2–3 | Ghidra로 바이너리 정적 분석 | [영어](../ghidra.md) |
| [docs/identity-diff.md](identity-diff.md) | 2–3 | 서로 다른 세션의 응답을 비교해 권한 문제 찾기 | [영어](../identity-diff.md) |
| [docs/injection-probes.md](injection-probes.md) | 3 | 코드로 판정하는 인젝션 검사 | [영어](../injection-probes.md) |
| [docs/clean-room-retest.md](clean-room-retest.md) | 2–3 | 별도 세션에서 발견 사항 다시 확인 | [영어](../clean-room-retest.md) |
| [docs/external-surface-methodology.md](external-surface-methodology.md) | 3 | 외부 공격 표면 점검 방법론 | [영어](../external-surface-methodology.md) |
| [docs/scanner-user-agent.md](scanner-user-agent.md) | 2 | 점검 요청을 알아볼 수 있는 User-Agent | [영어](../scanner-user-agent.md) |
| [docs/operator-advisory-review.md](operator-advisory-review.md) | 2 | 공개된 취약점 권고 검토 방법 | [영어](../operator-advisory-review.md) |
| [docs/vedas-catalog.md](vedas-catalog.md) | 2 | 로컬 VEDAS 카탈로그 조회 | [영어](../vedas-catalog.md) |
| [knowledge/README.md](knowledge/README.md) | 2 | 내장 보안 분류 체계(ATT&CK, WSTG, CWE) | [영어](../../knowledge/README.md) |
| [wordlists/README.md](wordlists/README.md) | 2 | ffuf용 내장 단어 목록 | [영어](../../wordlists/README.md) |
| [scripts/submission_review/README.md](scripts/submission_review/README.md) | 2 | 제출 전 취약점 보고서 검토 | [영어](../../scripts/submission_review/README.md) |

## 트래픽과 증거

| 한글본 | 단계 | 내용 | 원문 |
| --- | --- | --- | --- |
| [docs/vulnerability-traffic-evidence.md](vulnerability-traffic-evidence.md) | 2–3 | 발견 사항에 여러 트래픽을 증거로 묶기 | [영어](../vulnerability-traffic-evidence.md) |
| [docs/traffic-har.md](traffic-har.md) | 2 | HAR 1.2 가져오기와 내보내기 | [영어](../traffic-har.md) |
| [docs/traffic-rewrite-rules.md](traffic-rewrite-rules.md) | 3 | 기록 프록시의 요청·응답 변경 규칙 | [영어](../traffic-rewrite-rules.md) |
| [docs/traffic-tamper-hooks.md](traffic-tamper-hooks.md) | 3 | 제한된 Go 문법으로 쓰는 변조 훅 | [영어](../traffic-tamper-hooks.md) |
| [docs/traffic-socks5.md](traffic-socks5.md) | 3 | SOCKS5 수신과 TCP 기록 | [영어](../traffic-socks5.md) |
| [docs/traffic-socks5-udp.md](traffic-socks5-udp.md) | 3 | SOCKS5 UDP 수신과 기록 | [영어](../traffic-socks5-udp.md) |
| [docs/traffic-transparent.md](traffic-transparent.md) | 3 | Linux 투명 TCP 수신과 기록 | [영어](../traffic-transparent.md) |

## 모델과 기억

| 한글본 | 단계 | 내용 | 원문 |
| --- | --- | --- | --- |
| [docs/local-models.md](local-models.md) | 2 | 직접 운영하는 모델로 ARTEX 쓰기 | [영어](../local-models.md) |
| [docs/llm-data-retention.md](llm-data-retention.md) | 2 | 모델 호출 기록 보관 | [영어](../llm-data-retention.md) |
| [docs/context-telemetry.md](context-telemetry.md) | 3 | 모델 문맥 크기 측정 | [영어](../context-telemetry.md) |
| [docs/maas-cache-affinity.md](maas-cache-affinity.md) | 3 | 모델 제공자의 캐시 라우팅 | [영어](../maas-cache-affinity.md) |
| [docs/jepa.md](jepa.md) | 3 | 선택형 월드 모델 사이드카 | [영어](../jepa.md) |
| [jepa_service/README.md](jepa_service/README.md) | 3 | 월드 모델 사이드카의 구현과 실행 | [영어](../../jepa_service/README.md) |
| [docs/dreamer-settings.md](dreamer-settings.md) | 2 | Dreamer 작업 설정 | [영어](../dreamer-settings.md) |
| [docs/dreamer-background.md](dreamer-background.md) | 3 | Dreamer의 백그라운드 기억 정리 | [영어](../dreamer-background.md) |
| [docs/dreamer-proposal.md](dreamer-proposal.md) | 3 | Dreamer 최초 제안 | [영어](../dreamer-proposal.md) |
| [docs/rsi-lessons.md](rsi-lessons.md) | 3 | 끝난 작업에서 교훈 추출 | [영어](../rsi-lessons.md) |
| [RSI.md](RSI.md) | 3 | 재귀적 자기 개선의 허용 조건 | [영어](../../RSI.md) |

## 연동과 화면

| 한글본 | 단계 | 내용 | 원문 |
| --- | --- | --- | --- |
| [docs/chat-bridge.md](chat-bridge.md) | 2 | Telegram 등 채팅 앱에서 ARTEX 사용 | [영어](../chat-bridge.md) |
| [docs/MCP_SERVER.md](MCP_SERVER.md) | 2–3 | 외부 MCP 클라이언트에 ARTEX 연결 | [영어](../MCP_SERVER.md) |
| [docs/browser-navigation.md](browser-navigation.md) | 3 | 화면 주소와 뒤로 가기 규칙 | [영어](../browser-navigation.md) |
| [sidequestion/README.md](sidequestion/README.md) | 2 | 실행 중 곁질문(`/btw`) | [영어](../../sidequestion/README.md) |
| [sidequestion/CONTEXT_BUDGET.md](sidequestion/CONTEXT_BUDGET.md) | 3 | 곁질문의 문맥 예산 | [영어](../../sidequestion/CONTEXT_BUDGET.md) |
| [sidequestion/VALIDATION.md](sidequestion/VALIDATION.md) | 3 | 곁질문 검증 기록 | [영어](../../sidequestion/VALIDATION.md) |
| [web/src/i18n/README.md](web/src/i18n/README.md) | 3 | 화면 다국어 처리 | [영어](../../web/src/i18n/README.md) |

## 시험과 연구

| 한글본 | 단계 | 내용 | 원문 |
| --- | --- | --- | --- |
| [docs/go-test-isolation.md](go-test-isolation.md) | 3 | Go 전송·대기 시험 반복 실행 | [영어](../go-test-isolation.md) |
| [docs/XBOW_BENCHMARK.md](XBOW_BENCHMARK.md) | 3 | XBOW 벤치마크 실행 | [영어](../XBOW_BENCHMARK.md) |
| [scripts/benchmark/README.md](scripts/benchmark/README.md) | 3 | ARTEX L3 벤치마크 | [영어](../../scripts/benchmark/README.md) |
| [docs/ai-pr-review-technology.md](ai-pr-review-technology.md) | 3 | AI PR 검토 분석과 통합 계획 | [영어](../ai-pr-review-technology.md) |

## 에이전트 스킬

| 한글본 | 단계 | 내용 | 원문 |
| --- | --- | --- | --- |
| [skills/ad-network-audit/SKILL.md](skills/ad-network-audit/SKILL.md) | 3 | Active Directory·내부망 점검 | [영어](../../skills/ad-network-audit/SKILL.md) |
| [skills/ai-app-security/SKILL.md](skills/ai-app-security/SKILL.md) | 3 | AI 웹 애플리케이션 점검 | [영어](../../skills/ai-app-security/SKILL.md) |
| [skills/android-device/SKILL.md](skills/android-device/SKILL.md) | 3 | Android 기기에서의 동적 점검 | [영어](../../skills/android-device/SKILL.md) |
| [skills/android-surface/SKILL.md](skills/android-surface/SKILL.md) | 3 | APK 정적 표면 추출 | [영어](../../skills/android-surface/SKILL.md) |
| [skills/api-recon/SKILL.md](skills/api-recon/SKILL.md) | 3 | 웹사이트 API 엔드포인트 수집 | [영어](../../skills/api-recon/SKILL.md) |
| [skills/api-recon/reference.md](skills/api-recon/reference.md) | 3 | API 수집 참고 자료 | [영어](../../skills/api-recon/reference.md) |
| [skills/api-security/SKILL.md](skills/api-security/SKILL.md) | 3 | API 권한·인증 점검 | [영어](../../skills/api-security/SKILL.md) |
| [skills/bbot-recon/SKILL.md](skills/bbot-recon/SKILL.md) | 3 | BBOT 정찰 | [영어](../../skills/bbot-recon/SKILL.md) |
| [skills/binary-security-review/SKILL.md](skills/binary-security-review/SKILL.md) | 3 | 컴파일된 프로그램 보안 검토 | [영어](../../skills/binary-security-review/SKILL.md) |
| [skills/cloud-k8s-audit/SKILL.md](skills/cloud-k8s-audit/SKILL.md) | 3 | 클라우드·Kubernetes 설정 점검 | [영어](../../skills/cloud-k8s-audit/SKILL.md) |
| [skills/codeaudit/SKILL.md](skills/codeaudit/SKILL.md) | 3 | 소스 코드 감사 | [영어](../../skills/codeaudit/SKILL.md) |
| [skills/edr-bypass-re/SKILL.md](skills/edr-bypass-re/SKILL.md) | 3 | 허가된 모의 공격에서 엔드포인트 방어 평가 | [영어](../../skills/edr-bypass-re/SKILL.md) |
| [skills/electron-fuses/SKILL.md](skills/electron-fuses/SKILL.md) | 3 | Electron 보안 설정 확인 | [영어](../../skills/electron-fuses/SKILL.md) |
| [skills/finding-evidence/SKILL.md](skills/finding-evidence/SKILL.md) | 3 | 발견 사항과 증거 기록 기준 | [영어](../../skills/finding-evidence/SKILL.md) |
| [skills/ghidra/SKILL.md](skills/ghidra/SKILL.md) | 3 | Ghidra 역공학 | [영어](../../skills/ghidra/SKILL.md) |
| [skills/greybox-source/SKILL.md](skills/greybox-source/SKILL.md) | 3 | 웹 소스 표면 추출 | [영어](../../skills/greybox-source/SKILL.md) |
| [skills/gsc-sast/SKILL.md](skills/gsc-sast/SKILL.md) | 3 | GSC MCP 코드 분석 | [영어](../../skills/gsc-sast/SKILL.md) |
| [skills/homoglyph/SKILL.md](skills/homoglyph/SKILL.md) | 3 | 유사 문자 시험값 생성 | [영어](../../skills/homoglyph/SKILL.md) |
| [skills/nuclei-scan/SKILL.md](skills/nuclei-scan/SKILL.md) | 3 | nuclei 템플릿 검사 | [영어](../../skills/nuclei-scan/SKILL.md) |
| [skills/nuclei-scan/reference.md](skills/nuclei-scan/reference.md) | 3 | nuclei 참고 자료 | [영어](../../skills/nuclei-scan/reference.md) |
| [skills/patch-diff/SKILL.md](skills/patch-diff/SKILL.md) | 3 | 패치 비교로 취약점 분석 | [영어](../../skills/patch-diff/SKILL.md) |
| [skills/playwright-cli/SKILL.md](skills/playwright-cli/SKILL.md) | 3 | 브라우저 자동화 | [영어](../../skills/playwright-cli/SKILL.md) |
| [skills/playwright-cli/references/element-attributes.md](skills/playwright-cli/references/element-attributes.md) | 3 | 요소 속성 확인 | [영어](../../skills/playwright-cli/references/element-attributes.md) |
| [skills/playwright-cli/references/playwright-tests.md](skills/playwright-cli/references/playwright-tests.md) | 3 | Playwright 시험 실행 | [영어](../../skills/playwright-cli/references/playwright-tests.md) |
| [skills/playwright-cli/references/request-mocking.md](skills/playwright-cli/references/request-mocking.md) | 3 | 요청 모의 처리 | [영어](../../skills/playwright-cli/references/request-mocking.md) |
| [skills/playwright-cli/references/running-code.md](skills/playwright-cli/references/running-code.md) | 3 | 사용자 Playwright 코드 실행 | [영어](../../skills/playwright-cli/references/running-code.md) |
| [skills/playwright-cli/references/session-management.md](skills/playwright-cli/references/session-management.md) | 3 | 브라우저 세션 관리 | [영어](../../skills/playwright-cli/references/session-management.md) |
| [skills/playwright-cli/references/storage-state.md](skills/playwright-cli/references/storage-state.md) | 3 | 저장소 상태 관리 | [영어](../../skills/playwright-cli/references/storage-state.md) |
| [skills/playwright-cli/references/test-generation.md](skills/playwright-cli/references/test-generation.md) | 3 | 시험 생성과 유지 | [영어](../../skills/playwright-cli/references/test-generation.md) |
| [skills/playwright-cli/references/tracing.md](skills/playwright-cli/references/tracing.md) | 3 | 실행 추적 | [영어](../../skills/playwright-cli/references/tracing.md) |
| [skills/playwright-cli/references/video-recording.md](skills/playwright-cli/references/video-recording.md) | 3 | 영상 기록 | [영어](../../skills/playwright-cli/references/video-recording.md) |
| [skills/rea/SKILL.md](skills/rea/SKILL.md) | 3 | rea MCP 역공학 | [영어](../../skills/rea/SKILL.md) |
| [skills/scopesentry/SKILL.md](skills/scopesentry/SKILL.md) | 3 | ScopeSentry 검사 플랫폼 관리 | [영어](../../skills/scopesentry/SKILL.md) |
| [skills/third-party-code-review/SKILL.md](skills/third-party-code-review/SKILL.md) | 3 | 외부 코드 사용 전 검토 | [영어](../../skills/third-party-code-review/SKILL.md) |

## 용어 대조표

한글본에서 쓰는 용어와 영어 원어입니다.

| 한글 | 영어 원어 | 뜻 |
| --- | --- | --- |
| 작업 | task | 한 번의 점검 목표와 설정을 묶은 단위 |
| 플래너 | planner | 다음 조사 방향을 정하는 역할 |
| 워커 | worker | 도구를 실행하고 결과를 적는 역할 |
| 러너 | runner | 워커의 격리된 실행 환경을 관리하는 구성 요소 |
| 에이전트 | agent | 언어 모델로 움직이는 실행 주체 |
| 목표 | goal | 작업에서 입증하려는 것 |
| 의도 | intent | 워커가 수행할 구체적인 조사 단위 |
| 발견 사항 | finding | 확인한 보안 문제의 기록 |
| 증거 | evidence | 발견 사항을 뒷받침하는 자료 |
| 자산 | asset | 도메인, 주소, 서비스 같은 점검 대상 |
| 자산 그래프 | asset graph | 자산 사이의 관계도 |
| 탐색 그래프 | exploration graph | 무엇을 시도했고 무엇이 나왔는지의 기록 |
| 범위 | scope | 점검이 허용된 대상의 경계 |
| 대상 게이트 | target gate | 도구가 선언한 대상의 승인 여부를 확인하는 장치 |
| 승인 | approval | 실행 전에 운영자가 허락하는 절차 |
| 외부 송신 | egress | 작업 공간 밖으로 나가는 네트워크 연결 |
| 샌드박스 | sandbox | 작업별로 격리한 실행 공간 |
| 트래픽 | traffic | 주고받은 통신 기록 |
| 재검증 | retest | 발견 사항을 다시 시험하는 절차 |
| 커버리지 | coverage | 어디까지 점검했는지 |
| 스킬 | skill | 에이전트가 읽는 작업 지침 |
| 패널 | panel | 화면과 API를 제공하는 서버 |

## 번역하지 않은 파일

- `LICENSE`와 `knowledge/licenses/`: 법적 효력이 있는 원문이라 옮기지 않았습니다.
- `wordlists/*.txt`, `egress-guard/lists/*.txt`: 프로그램이 읽는 자료입니다.
- `*.de.md`, `*.ja.md`, `*.ru.md`, `*.id.md`: 같은 영어 문서의 다른 언어판입니다.

코드 블록은 명령과 주석까지 원문 그대로입니다. 스킬의 한글본은 읽기용이며, 에이전트는 `skills/`의 원문을 사용합니다.
