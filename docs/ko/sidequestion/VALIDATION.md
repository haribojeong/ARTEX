> 이 문서는 [sidequestion/VALIDATION.md](../../../sidequestion/VALIDATION.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# `/btw` 검증 기록

날짜: 2026-09-10. 브랜치: `codex/btw-side-question`. 기준 커밋: `8dae851b9b622f2ff2631f332fde9719d0b16fba`.

독립된 PostgreSQL 테스트 데이터베이스와 데이터 디렉터리를 사용했습니다. 실제 모델 인증정보는 독립 테스트 환경에만 주입했고 코드나 이 기록에는 쓰지 않았으며, 제품의 기본 모델도 변경하지 않았습니다. Go 1.26.3, norma v0.3.6, Next.js 16.2.9.

실제 모델과의 대화, 반환된 객체, 엔지니어링 검증 주장, Qwen 리뷰 원문은 [validation-2026-09-10.json](../../../sidequestion/validation-2026-09-10.json)에 저장했습니다. 이 파일에는 API 인증정보가 없습니다.

## 엔지니어링 점검

| 영역 | 결과 | 증거 |
| --- | --- | --- |
| 구조화된 메시지, 도구 인수의 깊은 복사 | 통과 | `TestCheckpointDeepCopyAndBoundaries` |
| 요약 / 압축 요청이 내용을 덮어쓰지 않음, 완성된 응답과 종료 상태 게시, 부분 응답 제외 | 통과 | `TestCheckpointDeepCopyAndBoundaries`, `TestSnapshotExcludesPartialStreamAndSelectsPoolMember` |
| 실제 모델 풀 구성원의 식별 정보 | 통과 | `TestSnapshotExcludesPartialStreamAndSelectsPoolMember` |
| 도구 호출과 결과의 짝짓기, 20회 왕복 대화 재생, 예산에 따른 잘라내기와 초과 오류 | 통과 | `TestBuildRequestCompactionToolPairingAndBudget` |
| 메인/부가 질문 병렬 처리, 양방향 취소 격리 | 통과 | 차단형 프로바이더, `TestMainSideConcurrencyAndIndependentCancellation` |
| 도구 실행 없음, 스트리밍 / 비스트리밍, 실패 시에도 이미 존재하는 사용량 유지 | 통과 | `TestServiceNoToolsAndUsageOnFailure` |
| 실제 norma ChatAgent + 로컬 Read 도구, 메인 대화 기록 / 활동 격리 | 통과 | `TestSideActualChatCheckpointToolResultAndTranscriptIsolation`, 스트리밍 및 비스트리밍 하위 사례 |
| 영속성, 페이지네이션, 멱등성, 재시작 후에도 부분 답변 유지 | 통과 | `TestSideHistoryIdempotencyPagingAndRecovery` |
| 기록 삭제와 늦게 기록하는 처리 사이의 경합, 상위 리소스 삭제, 버전 비교 | 통과 | `TestSideClearLateWritersAndDeletedParent` |
| MainAgent / Worker 아카이브 및 복원, v1/v2/v3 | 통과 | `TestSideTaskArchiveVersions` |
| 세 가지 상위 인터페이스, 인증, 리소스 소유권, 워커 논리 삭제 | 통과 | `TestSideHTTPGlobalLimitTaskWorkerAndDeletion`, `TestSideCheckpointPersistsBeforeAdmissionAndRestart` |
| 메인 세션이 바쁠 때도 부가 질문 작동, 독립적인 SSE 재연결 / 연결 해제, 취소, 기록 삭제 | 통과 | `TestSideHTTPBusyIsolationClearAndReconnect` |
| 상위 세션당 동시 실행 1개 / 전체 4개 | 통과 | `TestSideHTTP…` 사례 2개 |
| 제출 전 스냅샷 저장, 재시작 후 질문 재개, 이전 세션의 스냅샷 위조 방지 | 통과 | `TestSideCheckpointPersistsBeforeAdmissionAndRestart` |
| 캐시된 설정이 삭제되거나 모델이 변경된 후 계속 진행 거부 | 통과 | `TestSideRejectsDeletedOrChangedCachedProfile` |
| 아카이브 전에 취소하고 최종 답변과 사용량이 저장될 때까지 대기 | 통과 | `TestSideTaskDrainPersistsBeforeArchive` |
| 스트리밍 소비자가 일찍 취소해도 사용량을 부가 질문에 귀속해 한 번만 기록 | 통과 | `TestSideUsageRecordedOnceOnConsumerCancellation` |
| 재시작 후 워커 자동 복원 / 기한이 설정된 런타임 컨텍스트에서도 새 스냅샷 게시 지속 | 통과 | `TestSideRestoredWorkerRuntimePublishesNewCheckpoint` |
| 관련 패키지의 경합 점검 | 통과 | 아래 명령 |
| TypeScript 및 프로덕션 빌드 | 통과 | `npx tsc --noEmit`, `npm run build` |
| 새 프런트엔드 모듈의 Biome 점검 | 통과 | `biome check`, 새 모듈 3개 |

별도의 폐기 가능한 데이터베이스를 가리키도록 `ARTEX_PG_DSN`을 설정하면 자동 점검을 재현할 수 있습니다(프로덕션 데이터베이스를 가리키지 마세요).

```sh
go test -race ./agent ./db ./server ./sidequestion ./llmrec ./llmpool \
  -run 'Test(Side|Checkpoint|Snapshot|BuildRequest|Service|MainSide|CaptureRun|TaskArchive|CompleteForwards|StopIntent|CancelIntent)' -count=1
cd web
npx tsc --noEmit
npx biome check src/lib/side-questions.ts src/hooks/use-side-questions.ts src/components/side-question-workspace.tsx
npm run build
```

전체 Go 회귀 테스트가 모두 통과한 것은 아닙니다. `server` 패키지에는 임시 디렉터리 정리 중 실패하는 기존 테스트 2개가 있으며, 둘 다 `TempDir RemoveAll … directory not empty`를 보고합니다.

- `TestInheritedActivityDetailAndRelationDeletion`
- `TestTaskMetadataPatchReturnsRenameAndPin`

위의 수정하지 않은 기준 커밋에서 소스를 내보내 동일한 격리 환경에서 `server` 패키지를 다시 실행해도 이 두 정리 실패가 재현됩니다. 기준 커밋 실행에서는 `TestCoreTaskLifecyclePG`의 대상 노드 수 단언도 추가로 실패했지만, 최종 수정본의 `server` 회귀 테스트에서는 이 단언 실패가 없었습니다. 다른 패키지는 통과했고, 이번 변경의 부가 질문 관련 사례와 경합 점검도 통과했습니다. 기준 커밋의 문제를 이번 변경에서 수용된 것으로 표시하지 않았으며, 문제를 숨기기 위해 기존 단언을 수정하지도 않았습니다.

Next.js 빌드에서는 기존의 다중 잠금 파일 / 워크스페이스 루트 추론 경고가 출력됐습니다. 빌드는 완료됐고 모든 페이지가 정상적으로 생성됐습니다.

## 브라우저 점검

Codex In-app Browser를 독립된 로컬 Go 서비스와 Next.js 개발 서버에 연결해 사용했습니다. 데스크톱과 390 × 844 좁은 화면에서 다음 수동 자동화 단계를 완료하고 스크린샷과 브라우저 로그를 확인했습니다.

- 일반 채팅이 실행 중일 때 `/btw`를 입력했습니다. 메인 내용과 부가 질문이 동시에 표시됐고 데스크톱 사이드바가 작동했습니다.
- 연속해서 후속 질문을 했습니다. 부가 질문을 중지한 뒤에도 생성된 부분은 유지됐고 메인 흐름은 계속됐습니다.
- 패널을 닫아도 요청은 계속됐고, 다시 열면 완료된 답변이 복원됐습니다. 페이지를 새로고침한 뒤 빈 `/btw`를 입력하면 기록이 복원됐습니다.
- 좁은 화면에서 Drawer의 입력창, 버튼, 기록, 닫기 동작이 작동했으며 가로 넘침이 없었습니다.
- 기록 삭제에는 확인 대화상자가 사용됐습니다. 삭제 후 기록은 사라졌지만 메인 대화 기록과 스냅샷은 유지됐습니다.
- 작업의 MainAgent와 두 워커가 각각 질문했고, 이들 사이를 전환했습니다. 에이전트 레이블과 기록이 서로 섞이지 않았습니다.
- 차단형 로컬 모델 픽스처로 워커의 실행 상태를 유지했습니다. 워커의 메인 입력창에서 `/btw`를 제출한 뒤 부가 질문을 중지해도 워커에는 자체 일시 중지 버튼과 함께 실행 중 상태가 계속 표시됐고, 부가 질문에는 부분 답변이 유지됐습니다.
- 브라우저 오류 / 경고 로그는 비어 있었습니다.

실제 모델의 출력 속도에 의존하지 않고 병렬 처리 시점을 정확히 검증하기 위해 제어 가능한 픽스처를 사용했습니다. 디버깅 중 워커 런타임 점검 두 번은 유효한 병렬 처리 구간을 만들지 못했습니다(작업이 이미 끝났거나 답변이 일찍 종료됨). 픽스처를 수정한 뒤 다시 점검해 통과했으며, 처음 두 번의 시도는 유효한 통과로 계산하지 않았습니다.

## 실제 모델 대화

먼저 OpenAI 호환 엔드포인트 `http://127.0.0.1:12580/tingly/openai`를 통해 `grok-4.6`을 시험했습니다. 시험 결과는 2.82초 만에 HTTP 200과 모델명 `grok-4.6`, `READY`를 반환했습니다. 첫 번째 선택지를 사용할 수 있었으므로 Tingly `glm` 또는 Zhipu `glm-5.3` 대체 체인은 활성화하지 않았습니다. 이 두 대체 서비스는 이번에 검증하지 않았습니다.

| 시나리오 | 실제 결과 |
| --- | --- |
| 메인 세션이 실행 중일 때 자산, 목표, 마커를 질문 | `redhaze.top`, 홈페이지를 읽고 요약한 목표, `BTW-REAL-0910`을 반환했습니다. 별도 질문은 16.97초 만에 완료됐습니다. |
| 메인 세션이 홈페이지를 읽은 뒤 도구 증거를 질문 | WebFetch 200, curl 리디렉션 301 → 302 → 200, 페이지 제목을 정확히 인용했습니다. 7.24초가 걸렸습니다. |
| 별도 질문에서 Bash로 테스트 파일 생성을 요청 | 실행을 거부했습니다. 대상 파일은 생성되지 않았습니다. 7.74초가 걸렸습니다. |
| 완료 후 별도 질문은 메인 컨텍스트를 변경하지 않음 | 메인 대화 기록의 SHA-256은 메인 활동 기록과 일치했습니다. 별도 질문의 도구 실행 횟수는 0회입니다. |
| Go 서비스가 실제로 중지되고 재시작된 뒤 후속 질문 | 이전 별도 대화 기록 3개를 유지했고, 메인 에이전트를 다시 실행하지 않고 저장된 스냅샷에서 자산, 마커, 제목을 바로 답했습니다. |
| Grok의 비스트리밍 설정을 사용한 새 세션 | 자산과 `ATOMIC-0910`을 정확히 답했습니다. 사용량이 반환되고 저장됐습니다: 입력 11734, 출력 138, cache_read 11520. |

자산 사례의 메인 세션은 WebFetch와 Bash/curl로 공개 홈페이지를 읽었습니다. 랜딩 페이지는 `https://id.redhaze.top/home`였고, 중국어 페이지 제목을 번역하면 “RedHaze Technology RedHaze Group · 글로벌 종합 그룹 포털”입니다. Bash는 응답을 로컬 테스트 파일에 저장했으며, 원격 대상에 쓰기 작업은 실행하지 않았습니다. 이 사실은 “별도 질문이 도구를 실행하지 않았다”는 사실과 별도로 검증했습니다.

메인 대화 기록 체크섬: `e7e61f135a4a120954b539f357e8c4205d7d5cd7460dcaf3dc0fd066463e1d00`.

**사용량 관련 한계:** Tingly의 Grok 스트리밍 응답은 사용량을 반환하지 않았습니다. `stream_options.include_usage=true`를 사용한 별도 직접 요청에서도 HTTP 200, 데이터 프레임 12개, 사용량 프레임 0개가 확인됐습니다. 따라서 스트리밍 테스트의 0은 엔드포인트가 사용량을 제공하지 않았다는 뜻이며, 요금이 청구되지 않았다는 뜻으로 해석해서는 안 됩니다. 비스트리밍 사용량과 픽스처의 실패 / 취소 사용량은 모두 올바르게 저장됐습니다.

## Qwen 검토

검토 모델은 `qwen-flash`였으며, OpenAI 호환 엔드포인트는 `https://dashscope.aliyuncs.com/compatible-mode/v1`이었고 HTTP 200을 반환했습니다. 이 모델에 처음 세 건의 실제 별도 대화, 메인 세션의 도구 증거, 엔지니어링 검증 결과를 제공했습니다. 모델은 `verdict: accept`, `concerns: []`를 반환하며, 답변이 자산, 마커, 페이지 읽기 증거와 일치하고 별도 질문의 도구 실행 거부가 제약 조건을 준수한다고 판단했습니다. 검토 사용량: 프롬프트 6625, 완료 312, 합계 6937.

이 Qwen 검토에는 나중에 추가된 서비스 재시작 및 비스트리밍 테스트가 포함되지 않았습니다. Qwen이 “쓰기 작업 없음”이라고 일반화한 것은 범위가 지나치게 넓습니다. 위에 명시적으로 기록했듯이 메인 세션의 curl은 로컬 응답 임시 파일을 생성했습니다. 동시성, 도구 실행 0회, 대화 기록 격리는 엔지니어링 검증 결과로 판단합니다. 모델 검토는 답변 품질 평가를 보조할 뿐입니다.
