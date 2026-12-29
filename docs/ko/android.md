> 이 문서는 [docs/android.md](../android.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# Android 대상 (android_apk 프로필)

ARTEX는 APK 아티팩트를 대상으로 Android 앱을 점검하는 작업을 지원합니다. 내장 `android_apk` 커버리지 프로필은 이 대상의 위험 영역을 정의합니다. 함께 제공되는 두 워커 스킬인 `android-surface`와 `android-device`, 결정적 추출기 `artex-android-surface`, 수집 도구 `ingest_android_surface`는 APK를 점검할 수 있는 표면으로 만듭니다. 먼저 정적 정보를 수집하고, 다음으로 기기에서 증거를 확보합니다. 패키지의 코드는 실행하지 않으며 추출기는 네트워크에 연결하지 않으므로, 워크플로의 정적 분석 단계는 오프라인에서 완전히 재현할 수 있습니다.

## android_apk 커버리지 프로필

이 프로필에는 두 그룹에 걸쳐 17개 위험 유형이 있습니다.

APK 전용 앱 검토 유형 10개:

- `exported_component`, `deeplink`, `provider_access`, `insecure_config`, `hardcoded_secret`
- `insecure_logging`, `insecure_storage`, `weak_crypto`, `webview`, `native_code`

`web_api`와 공유하는 백엔드 API 유형 7개:

- `route_discovery`, `authn_authz`, `idor_bola`, `injection`, `ssrf`, `business_logic`, `misconfig`

초기 셀 생성은 선언된 범위를 따릅니다.

- APK 전용 유형은 앱 자산에만 생성됩니다. 일반 HTTP/IP 자산의 초기 셀 생성에서는 이 유형을 제외하므로, 웹 엔드포인트에 구성요소나 앱 수준의 모바일 점검 항목이 적용되지 않습니다.
- 백엔드 API 유형은 `web_api` 작업과 동일하게 범위에 포함된 호스트 및 엔드포인트 자산에 생성됩니다.
- 프로필과 사용자 지정 유형을 모두 설정하지 않은 커버리지 모드 작업은 기본적으로 `web_api`를 사용합니다. `android_apk`는 작업을 만들 때 선택합니다.

## 정적 표면: artex-android-surface

`artex-android-surface`는 APK 하나를 읽고 버전이 지정된 JSON 문서(`artex.android_surface.v1`)를 작성합니다. 패키지의 코드를 실행하거나 네트워크에 연결하지 않으므로, 다른 로컬 도구처럼 샌드박스 안에서 실행됩니다. 단일 `.apk` 또는 분할 APK 아카이브(`.apks`, `.xapk`, `.apkm`)를 입력으로 받습니다. 기본 패키지에 속한 파일을 하나의 문서로 합치고 `splits.members`에 나열합니다.

```sh
artex-android-surface -o android_surface.json ./app.apk
jq '{app, permissions, components, network_security_config, hosts}' android_surface.json
```

문서에는 다음 내용이 포함됩니다.

- `app`: 패키지, versionName/versionCode, 최소/대상 SDK, debuggable, allowBackup, usesCleartextTraffic, testOnly, 네트워크 보안 설정 참조, shared_user_id, task_affinity 및 백업 속성.
- `permissions`와 `custom_permissions`: uses-permission 항목과 패키지 자체의 `<permission>` 선언 및 각 선언의 보호 수준과 플래그.
- `components`: activity, activity-alias, service, receiver, provider와 각각의 `exported`(명시적 값), `exported_effective`(`exported` 속성이 있으면 그 명시적 값이며, 없을 때만 인텐트 필터로 인해 exported로 간주), 인텐트 필터(action, category, 데이터 scheme/host/port/path), task_affinity와 launch_mode, provider authority와 읽기/쓰기 권한.
- `provider_paths`와 `backup_rules`: `res/xml`의 FileProvider 경로와 백업/데이터 추출 규칙 및 각 항목의 유형, 이름, 경로, 범위.
- `meta_data`: 이름이 키, 식별자, 엔드포인트 또는 보안 스위치처럼 보이는 애플리케이션 메타데이터. 자격 증명처럼 보이는 값은 원본 값 대신 일부를 가린 미리보기와 SHA-256 지문으로 표시합니다. 다만 8자 미만의 값과 숫자 값은 자격 증명으로 분류하지 않고 변경 없이 출력하므로, 메타데이터를 노트나 채팅에 복사하기 전에 확인하고 가려야 합니다.
- `signing`: 포함된 서명 방식(v1, v2, v3, v3.1), 서명자 인증서, 디버그 인증서 탐지 결과. 존재 여부만 확인하며 서명은 검증하지 않습니다.
- `frameworks`: flutter, react_native, cordova, capacitor, xamarin, unity, hermes 바이트코드와 이를 입증하는 파일. 이를 바탕으로 검토할 아티팩트를 선택합니다. DEX 파일 대신 JavaScript 번들이나 `assets/www`를, Flutter의 경우 `libapp.so`를 검토합니다.
- `network_security_config`: 기본 및 도메인별 평문 통신 플래그, 사용자 CA 신뢰, debug-overrides 신뢰, 인증서 핀.
- `urls`, `hosts`(서드파티 SDK 및 분석 서비스 호스트에 태그 표시), `secrets`(일부를 가린 미리보기와 지문), `native_libs`(경로, 크기, SHA-256), `assets`.
- `code_anchors`: `classes*.dex`의 테이블과 메서드 본문을 읽어 `webview`, `weak_crypto`, `insecure_logging`, `insecure_storage`와 관련된 플랫폼 API를 호출하는 메서드를 나열합니다. 앵커는 살펴볼 위치이지 발견 사항이 아닙니다. 앵커가 없는 위험 영역의 셀도 종료하지 않습니다. 리플렉션, 네이티브 코드 또는 하이브리드 번들에서 이루어지는 호출은 확인할 수 없기 때문입니다.
- `truncated`: 개수 제한이 적용된 목록과 일부만 완료된 분석 단계. 이를 확인하면 누락된 값을 존재하지 않는 값으로 해석하지 않을 수 있습니다. 항목 제한을 초과한 provider 경로 파일은 `provider_paths`를 이 목록에 추가하지 않고 해당 파일의 `paths_truncated` 플래그만 설정하므로, 각 provider 경로 파일의 플래그도 확인합니다.

문서 전체를 컨텍스트에 출력하지 말고 `jq`로 필요한 필드를 읽습니다.

## 수집: ingest_android_surface

`ingest_android_surface`는 표면 문서를 작업 정보와 초기 프런티어 셀로 변환합니다. 추출 후에는 이 경로를 사용하는 것이 좋습니다.

- 앱 자산을 등록하고 APK SHA-256을 기록합니다.
- 서드파티가 아니면서 범위에 포함된 호스트는 `ip` 또는 `subdomain` 자산이 됩니다. 조건에 맞는 내장 URL은 메서드가 `UNKNOWN`인 `endpoint` 자산이 됩니다. URL에서 사용자 정보, 쿼리, 프래그먼트를 제거하므로 쿼리에 포함된 자격 증명이 자산 URL에 들어가지 않습니다.
- 서드파티 SDK와 범위 밖 호스트는 `third_party_intel` 정보로 기록합니다. 중복을 제거한 호스트를 이름순으로 정렬해 처음 500개만 처리합니다. 이 한도를 넘는 호스트는 자산이나 정보로 기록되지 않으며 결과에도 잘림 여부가 표시되지 않으므로, 호스트 목록을 완전한 목록이 아닌 개수 제한이 있는 목록으로 취급합니다.
- 진입 벡터(`activity`, `provider`, `deeplink`, `manifest`, `secret:<kind>`, `static:native`, `runtime:logging`, `runtime:storage`, `static:crypto`, `runtime:webview`, `static:secrets`)와 `requires_device` 플래그를 포함해 프런티어 후보를 생성합니다. 외부에 노출된 구성요소, 딥 링크, provider 셀은 기본적으로 `app:external` 액터를 사용합니다. 백엔드 API 셀은 호스트 또는 엔드포인트 URL을 표면으로 사용하며 벡터는 비워 둡니다.

전제 조건과 제한 사항:

- 작업은 커버리지 모드여야 하며 앱 패키지가 선언된 앱 범위 루트(`task_scope`의 `app` 유형, 예: `com.example.app`)여야 합니다. 앱 범위는 커버리지에만 적용되며 네트워크 외부 송신(egress)을 허용하지 않습니다.
- 도구가 `frontier_skipped`를 반환하면 함께 반환된 이유를 읽습니다. "task is not in coverage mode"는 커버리지 모드 작업으로 전환해야 한다는 뜻이며, 범위를 추가해도 해결되지 않습니다. "app package is not in the task's declared scope"는 플래너나 운영자에게 앱 범위를 선언해 달라고 요청해야 한다는 뜻입니다. 모든 호스트에 대해 범위를 선언하거나 서드파티 패키지를 선언해서는 안 됩니다.
- APK당 한 번 실행합니다. 새 빌드(SHA-256이 다른 빌드)가 나타났거나, `frontier_skipped` 결과 이후 앱 범위 루트가 추가되었거나, 백엔드 범위 루트가 추가되었거나, 프런티어 스키마 또는 생성기가 변경되었거나(프런티어 해시가 달라짐), 엔드포인트 동기화가 완료되지 않았을 때 다시 실행합니다. 그러면 기존 판정은 유지하면서 누락된 프런티어 및 엔드포인트 행만 맞춥니다.
- 일반 앱 수준 셀은 정적 표면에서 관련 매니페스트 아티팩트를 찾지 못했더라도 `insecure_logging`, `insecure_storage`, `weak_crypto`, `webview`, `native_code`(`.so` 라이브러리가 있는 경우), DEX/네이티브 코드에 하드코딩된 비밀정보 검토를 커버합니다. `secrets` 목록이 비어 있다는 이유만으로 `static:secrets`를 종료하지 않습니다.

백엔드 API 셀은 트래픽 또는 재현 증거로 종료합니다. 앱 트래픽에서 새로 발견한 범위 내 엔드포인트는 `record_coverage`로 종료하기 전에 모두 `insert_assets`로 등록해야 합니다. 등록할 때 `type: "endpoint"`, 사용자 정보·쿼리 문자열·프래그먼트를 제거해 정규화한 URL, 메서드, 그리고 호스트가 IP 리터럴인 경우 `service_ip`를 지정합니다. `route_discovery`를 종료하려면 완전한 `discovery_artifact`가 필요합니다. 한 URL의 여러 HTTP 메서드는 하나의 프런티어 셀을 공유합니다. 종료하기 전에 관찰된 모든 메서드를 점검하고, 종료 후 새 메서드가 나타나면 `needs_follow_up`을 기록합니다.

## 기기 절차: android-device 스킬

기기가 필요한 셀(`deeplink`, `provider_access`, `insecure_logging`, `insecure_storage`, `webview`)과 내보낸 컴포넌트의 런타임 확인은 기기가 있어야만 완료할 수 있습니다. 절차는 `android-device` 스킬에 있으며, 모든 단계에 다음 규칙이 적용됩니다.

- 앱 하나, 기기 하나. 작업의 앱 범위로 지정된 패키지만, 작업에 배정된 기기 한 대에서 테스트합니다. 기기는 공유될 수 있으므로 로그를 지우거나, 설정을 바꾸거나, 다른 패키지를 삭제 또는 중지하거나, 기기를 재부팅하지 않습니다.
- 통제 장치는 우회하지 않고 기록합니다. TLS 고정, 루트 또는 에뮬레이터 탐지, 무결성 검사와 디버거 검사는 앱의 통제 장치입니다. 이 중 하나로 테스트가 중단되면 기록하고 해당 셀을 `needs_follow_up` 상태로 열어 둡니다. APK를 패치하거나 다시 서명하지 않고, 검사 결과를 후킹하지 않습니다.
- 증거는 명령과 그 출력을 원문 그대로 기록한 것이며, APK SHA-256과 기기 빌드 정보도 함께 기록합니다. 스크린샷은 사실을 뒷받침하지만 명령 출력을 대신하지는 못합니다.
- 메모, 발견 사항, 채팅에 비밀 값을 남기지 않습니다. 명령 자체에서 토큰, 비밀번호, 개인 정보를 마스킹하고, 마스킹한 줄을 인용하며, 해당 값이 있는 파일이나 로그 줄을 참조합니다.
- 워커의 ADB는 하나의 시리얼(`ARTEX_ADB_SERIAL`)로 고정됩니다. 다른 시리얼은 `device is not allowed for this task` 오류로 거부됩니다. 서버 전체에 영향을 주는 명령(`host:kill`, `host:forward`, 다른 기기 전송 연결)과 안전하지 않은 기기 서비스(`reboot`, `tcpip`)는 거부됩니다. 루프백 포트로 연결하는 `adb forward`는 작동합니다. 러너 설정은 [SANDBOX.md](SANDBOX.md#android-adb-endpoint-worker-and-rea-mcp)에 있습니다. `ARTEX_ADB_ENDPOINTS`의 정확한 `ip:port` 항목은 작업의 외부 송신(egress) 프록시에서 SOCKS5만 허용받으며, CIDR이나 HTTP/HTTPS는 허용되지 않습니다. 첫 번째 항목이 워커의 `ARTEX_ADB_ENDPOINT`가 됩니다.
- 앱 트래픽은 빌드가 사용자 설치 인증서를 신뢰하고(`trust_user_certs`, 디버그 가능한 빌드의 debug-overrides trust, 또는 대상 SDK 23 이하), 기기가 이미 작업 프록시를 통해 트래픽을 보내며, 작업 캡처 인증서가 기기에 사용자 인증서로 설치되어 있을 때만 캡처합니다. 그렇지 않으면 워커에서 재현 요청을 보내고 통제 장치를 기록합니다.

사용할 수 있는 기기가 없다면 정적 분석만으로 기기 셀을 테스트 완료로 표시하지 않습니다. 이유와 함께 `needs_follow_up`을 기록하고 정적 분석 셀을 계속 진행합니다.

## 기본 제공 스킬의 표시 여부

`android-surface`, `android-device`, `api-recon`은 이미지의 `skills/` 디렉터리에 포함된 기본 제공 스킬이며, 침투 테스트 에이전트와 워커 에이전트에 기본적으로 표시됩니다. 시드는 스킬이 없을 때만 삽입되므로 운영자가 표시를 꺼 두면 재시작 후에도 그 설정이 유지됩니다. 스킬을 삭제해야만 재설치 시 다시 시드됩니다. 호스트의 `skills/` 바인드 마운트는 기본 제공 디렉터리보다 우선합니다.

## 전체 흐름

1. `android_apk` 프로필(또는 사용자 지정 위험 분류)을 사용해 커버리지 모드에서 작업을 만들고, APK를 허가된 대상으로 지정합니다.
2. 워커가 APK의 해시를 계산하고 `artex-android-surface`를 실행한 뒤, 빌드마다 한 번씩 `ingest_android_surface`로 문서를 수집합니다.
3. 시드된 셀의 의도(intent)를 전달하고 `record_coverage`로 결과를 기록합니다. 시드된 surface, risk_area, vector, actor는 원문 그대로 재사용합니다.
4. 작업에 배정된 기기에서 `android-device` 스킬로 기기 셀을 완료합니다. 차단된 셀은 `needs_follow_up` 상태로 열어 둡니다.
5. 범위에 포함된 모든 엔드포인트를 먼저 등록한 뒤, 트래픽 또는 재현 요청의 증거로 백엔드 API 셀을 완료합니다.
