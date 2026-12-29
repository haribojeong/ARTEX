---
name: android-surface
description: "허가받은 대상의 Android APK에서 매니페스트 구성요소(액티비티, 서비스, 리시버, 프로바이더), 외부 공개 플래그, 의도(intent) 필터와 딥 링크, 권한, 네트워크 보안 설정, 포함된 호스트·URL·비밀정보와 네이티브 라이브러리를 정해진 방식으로 정적 추출합니다. 앱을 실행하거나 네트워크를 사용하지 않습니다. 작업에 APK 파일이 있고 공격 표면을 열거하거나 Android 테스트 계획을 세워야 할 때 사용합니다."
---

> 이 문서는 [skills/android-surface/SKILL.md](../../../../skills/android-surface/SKILL.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# android-surface: 오프라인 APK 공격 표면 추출

`artex-android-surface`는 정해진 방식으로 동작하는 오프라인 워커 보조 도구입니다. APK 하나를 읽고 버전이 지정된 JSON 문서(`artex.android_surface.v1`)를 작성합니다. 패키지 코드를 실행하거나 네트워크에 연결하지 않으므로 다른 로컬 도구처럼 샌드박스 안에서 실행됩니다.

```sh
# Run from your current working directory (the worker workspace, e.g. /workspace/i123).
artex-android-surface -o android_surface.json ./app.apk
jq '{app, permissions, components, network_security_config, hosts}' \
  android_surface.json
```

JSON에는 다음 항목이 들어 있습니다.

- `app`: 패키지, versionName/versionCode, 최소/대상 SDK, 디버그 가능 여부, allowBackup, usesCleartextTraffic, testOnly, 네트워크 보안 설정 참조, `shared_user_id`, `task_affinity`(매니페스트에 선언된 경우에만 표시되며 비어 있을 수 있음), 백업 속성 `full_backup_content`, `data_extraction_rules`, `full_backup_only`, `backup_agent`입니다. 두 규칙 속성에는 원래 값이 담깁니다. 이 값은 불리언이거나 해석되지 않은 리소스 참조(컴파일된 매니페스트에서는 `@0x7f...`)입니다.
- `permissions`: uses-permission 항목입니다.
- `custom_permissions`: 패키지의 `<permission>` 선언과 해당 `protection_level`의 기본 수준 및 플래그입니다. 예를 들면 `signature|privileged`입니다. 이 속성이 없는 선언은 `normal`입니다. `normal` 권한으로 보호되는 구성요소에는 모든 앱이 접근할 수 있고, `dangerous` 권한으로 보호되는 구성요소에는 사용자가 권한을 부여한 뒤 접근할 수 있습니다.
- `components`: 액티비티, activity-alias, 서비스, 리시버, 프로바이더와 각 구성요소의 `exported`(명시적 선언), `exported_effective`(이전 버전의 기본 동작: 의도(intent) 필터가 있으면 외부에 공개됨), `has_intent_filter`, `permission`, 프로바이더의 `authorities`/`read_permission`/`write_permission`, `intent_filters`(`actions`, `categories`, `data`의 스킴·호스트·포트·경로)입니다. `task_affinity`와 `launch_mode`(작업 하이재킹 검토), 프로바이더의 `grant_uri_permissions`, `uri_grant_paths`, `path_permissions`, 구성요소의 관련 `meta_data`, 각 의도(intent) 필터의 `auto_verify`와 `web_link`도 포함됩니다. `web_link`는 http 또는 https에 대한 VIEW 및 BROWSABLE 필터를 표시합니다. `auto_verify`는 App Link 검증을 요청하는 매니페스트 설정이며, Android가 도메인 연결을 검증했다는 증거는 아닙니다. 기기에서 `pm get-app-links <pkg>`로 실제 상태를 확인합니다.
- `provider_paths`: 루트 요소가 `<paths>`인 모든 `res/xml` 파일(FileProvider 경로)과 각 항목의 `type`, `name`, `path`, `broad`입니다. `broad`는 `root-path`이거나 경로가 비어 있거나 `.`, `/`일 때 true입니다.
- `backup_rules`: 루트 요소가 `<full-backup-content>` 또는 `<data-extraction-rules>`인 모든 `res/xml` 파일과 섹션별 포함·제외 규칙입니다.
- `meta_data`: 이름이 키, 식별자, 엔드포인트 또는 보안 스위치처럼 보이는 애플리케이션의 `<meta-data>` 항목입니다. 자격증명처럼 보이는 값이나 사용자 이름 또는 비밀번호가 포함된 URL은 `redacted`와 `value_sha256`가 있는 가려진 미리보기로 대체하며, 원문 그대로 출력하지 않습니다.
- `signing`: 존재하는 서명 `schemes`(`v1`, `v2`, `v3`, `v3.1`), 서명자의 `certificates`(주체, 발급자, SHA-256, 유효기간), 그중 Android 디버그 인증서가 있을 때의 `debug_certificate`입니다. 존재 여부만 확인하며 서명을 검증하지는 않습니다. `certificates_truncated`는 제한 때문에 인증서가 목록에서 빠졌음을 나타냅니다.
- `frameworks`: 포함된 파일로 식별한 애플리케이션 프레임워크(`flutter`, `react_native`, `cordova`, `capacitor`, `xamarin`, `unity`)와 이를 입증하는 파일, React Native 번들의 `hermes_bytecode`입니다. 이를 사용해 검토할 파일을 선택합니다. DEX 파일 대신 JavaScript 번들이나 `assets/www`를 검토하거나 Flutter의 경우 `libapp.so`를 검토합니다.
- `splits`: 분할 APK의 분할 속성입니다. 이 도구는 분할 APK 아카이브(`.apks`, `.xapk`, `.apkm`)도 받습니다. 기본 패키지의 구성원을 하나의 문서로 병합하고 `splits.members`에 나열하며, 나머지는 `members_skipped`에 개수로 기록합니다. 구성원에서 가져온 모든 경로 앞에는 `<member>!/`를 붙입니다.
- `truncated`: 상한에 도달한 최상위 목록의 이름(`assets`, `urls`, `custom_permissions`, `meta_data`, `provider_paths`, `backup_rules`)과 구성요소별 목록이 공유하는 상한에 도달했을 때의 `component_facts`입니다. 구성요소에 `facts_truncated`가 있거나 파일에 `paths_truncated` 또는 `rules_truncated`가 있으면 해당 목록 중 하나가 잘린 것입니다. 패키지에서 복사한 문자열은 512바이트에서 잘리고 끝에 `...`가 붙습니다.
- `network_security_config`: 기본 설정과 도메인별 평문 통신 플래그, `trust_user_certs`(기본/도메인 설정에서 사용자가 설치한 CA 신뢰), `debug_trust_user_certs`(`debug-overrides`에서 사용자 CA 신뢰, 디버그 가능한 빌드에서만 활성화), 인증서 핀이 포함된 파싱된 `res/xml/*` 설정입니다. 기본/도메인 설정이 사용자 CA를 신뢰하거나 디버그 가능한 빌드가 debug-overrides를 통해 사용자 CA를 신뢰하면 `insecure_config`의 초기 후보가 생성됩니다.
- `urls`, `hosts`(알려진 SDK/분석/XML 호스트에 붙는 `third_party: true` 표시와 각 호스트를 언급하는 파일), `secrets`(확신도가 높은 패턴을 원본 값 대신 가려진 `preview`와 `sha256` 지문으로 출력하고 출처 파일을 함께 기록), `native_libs`(경로, 크기, SHA-256), `assets`입니다.
- `apk`: 경로, SHA-256, 크기입니다.

리소스 파일은 네트워크 보안 설정처럼 `res/xml/` 아래에 있는 루트 요소로 식별합니다. 리소스 축소 도구가 리소스 경로를 줄인 패키지는 매니페스트 정보는 유지하지만 `provider_paths`와 `backup_rules`는 잃습니다.

## 작업 흐름

1. 범위에 포함된 출처에서 APK를 현재 작업 디렉터리로 가져온 다음 해시를 구하고(`sha256sum`), 위와 같이 `artex-android-surface -o android_surface.json ./app.apk`를 실행합니다. 경로는 현재 디렉터리를 기준으로 상대 경로를 사용합니다. 샌드박스는 의도(intent)마다 작업 디렉터리를 바꾸며, 수집 도구는 절대 경로나 작업 디렉터리 밖을 가리키는 `..`를 거부합니다.
2. `path: "android_surface.json"`으로 `ingest_android_surface`를 호출합니다. 이 방법을 우선 사용합니다. 이 도구는 앱 자산을 등록하고, 제3자 호스트가 아닌 호스트와 범위에 포함된 내장 `urls`를 선언된 도메인/IP 루트 안에 있을 때만 등록합니다. `urls`는 메서드가 `UNKNOWN`인 `endpoint` 자산으로 등록하며 사용자 정보, 쿼리, 프래그먼트를 제거합니다. 제3자 SDK와 범위 밖의 모든 호스트는 `third_party_intel` 사실로 기록합니다. 또한 진입 벡터(`activity`, `provider`, `deeplink`, `manifest`, `secret:<kind>`, `native_libs`가 비어 있지 않을 때의 `static:native`, `runtime:logging`, `runtime:storage`, `static:crypto`, `runtime:webview`, `static:secrets`)와 `requires_device` 플래그가 있는 프런티어 후보를 생성합니다. `android_apk` 프로필은 범위에 포함된 호스트 및 엔드포인트 자산에 백엔드 API 위험 영역(`route_discovery`, `authn_authz`, `idor_bola`, `injection`, `ssrf`, `business_logic`, `misconfig`)도 부여합니다. 앱 수준의 일반 셀은 정적 공격 표면에서 해당 매니페스트 항목을 찾지 못해도 `insecure_logging`, `insecure_storage`, `weak_crypto`, `webview`, `native_code`(`.so` 라이브러리가 있을 때), DEX/네이티브 코드에 하드코딩된 비밀정보 검토를 포함합니다. `secrets` 목록이 비어 있다는 사실만으로 `static:secrets`가 완료되지는 않습니다. 이 도구는 `task_scope` 행을 추가하지 않습니다.
   - 작업에서 APK마다 `ingest_android_surface`는 한 번만 실행하면 됩니다. 작업의 사실이나 생성된 프런티어 셀에 이 APK를 수집한 기록이 이미 있거나 `ingest_android_surface`가 `already_ingested: true`를 반환했고 엔드포인트 동기화가 완료되었다면, 새 APK 빌드(SHA-256이 다름)가 나타나거나, `frontier_skipped` 결과가 나온 뒤 앱 범위 루트가 추가되거나, 새 백엔드 범위 루트가 추가되거나, 엔드포인트 동기화가 완료되지 않은 경우가 아니면 같은 APK에 대해 `artex-android-surface`를 다시 실행하거나 다시 수집하지 않습니다. 이 도구는 기존 판정을 버리지 않고 누락된 엔드포인트를 맞춰 등록합니다.
   - 프런티어 후보는 앱 패키지가 선언된 앱 범위 루트(`task_scope kind=app`, 예: `com.example.app`; 앱 범위는 커버리지에만 사용되며 네트워크 외부 송신(egress)을 허용하지 않음)이고 작업이 커버리지 모드일 때만 생성됩니다. 도구가 `frontier_skipped`를 반환하면 플래너나 운영자에게 앱 범위를 선언해 달라고 요청합니다. 모든 호스트에 대해 직접 범위를 선언하지 말고, 제3자 패키지는 절대 선언하지 않습니다.
   - 수동으로 수집한다면 같은 규칙을 따릅니다. 호스트 후보는 범위가 아니며, 제3자 SDK 호스트는 참고 정보로만 취급합니다. JSON의 모든 호스트에 대해 `add_task_scope`를 호출하지 않습니다.
3. 생성된 셀의 의도(intent)를 배정하고 `record_coverage`로 결과를 기록합니다. 사용자 지정 공격 표면이나 행위자 변형을 만들지 말고, 생성된 커버리지 프런티어 블록의 `surface`, `risk_area`, `vector`, `actor`를 정확히 그대로 사용합니다. 외부 공개 구성요소/딥 링크/프로바이더 셀은 기본적으로 `app:external`을 사용합니다. 백엔드 API 셀은 벡터가 비어 있는 호스트 URL을 `surface`로 사용하거나, 생성된 `http:<method>` 벡터와 함께 엔드포인트 URL을 사용합니다.
   명시적인 `exported` 플래그 없이 `exported_effective`가 true인 의도(intent) 필터는 특히 Android 12+ 빌드에서 확인할 가치가 있습니다.
   백엔드 API 셀에는 트래픽 또는 재생 증거가 필요합니다. 앱 트래픽에서 새로 확인된 범위 내 엔드포인트는 모두 `insert_assets`로 등록해야 합니다(`type: "endpoint"`, 사용자 정보·쿼리 문자열·프래그먼트를 제거한 `url`, `method`, 호스트가 IP 주소일 때 URL의 IP 리터럴로 설정한 `service_ip`). 그래야 위험 영역 셀이 나타납니다. 이후 해당 URL에서 관찰된 모든 HTTP 메서드를 테스트한 뒤 `record_coverage`로 완료 처리합니다. `route_discovery` 완료 처리에는 완전한 `discovery_artifact`가 필요합니다. 같은 URL의 여러 메서드는 프런티어 셀 하나를 공유하므로, 완료 처리 후 새 메서드가 나타나면 `needs_follow_up`을 기록하고 재검증합니다.
4. `rea` 스킬(또는 사용 가능한 다른 정적 도구)을 사용해 관심 있는 구성요소의 클래스를 디컴파일합니다. APK 전체를 읽는 대신 이 JSON을 보고 디컴파일 대상을 선택합니다.
5. 이 공격 표면은 정적 정보만 담습니다. `deeplink`와 `provider_access` 셀에는 기기가 필요합니다. 기기 증거 없이 테스트 완료로 표시하지 않습니다. 실제 기기나 에뮬레이터가 필요한 항목(런타임 의도(intent) 전달, 프로바이더 접근, WebView 동작, 로깅, 저장소)은 기기가 필요한 검토 방향입니다. 각 셀에 필요한 절차와 증거는 `android-device` 스킬을 따릅니다. 해당 스킬을 사용할 수 없다면 `ask_operator`로 운영자에게 에이전트에서 스킬을 활성화해 달라고 요청하고 기기 관련 셀은 열어 둡니다. TLS 피닝과 루트 또는 에뮬레이터 탐지는 우회하지 않고 관찰된 통제 수단으로 기록합니다.

## 안전 및 증거

- 비밀 값을 메모, 발견 사항 또는 채팅에 붙여 넣지 마세요. 대신
  `secrets[].sources` 파일과 교환 증거를 참조하고, 비밀이 범위에 포함되며
  보고 대상일 때만 발견 사항으로 보고합니다.
- JSON 파일은 현재 작업 디렉터리에 남겨 둡니다. 문서 전체를 컨텍스트에
  출력하는 대신 `jq`로 필요한 필드만 읽습니다.
- 허가받은 점검 범위에 속한 APK에만 도구를 실행합니다.

## 코드 참조 위치

`code_anchors`는 디컴파일러 없이 앱 수준의 네 가지 검토 항목을 확인할 코드
위치를 알려줍니다. 도구는 `classes*.dex` 파일의 테이블과 메서드 본문을 읽고,
`webview`, `weak_crypto`, `insecure_logging`, `insecure_storage`와 관련된 플랫폼
API를 호출하는 메서드를 나열합니다. `classes*.dex`가 없는 패키지에는
`code_anchors`가 없습니다.

```sh
jq '.code_anchors | {dex_files, classes_scanned, methods_scanned, classes_unread, methods_unread, truncated, dex_skipped}' android_surface.json
jq -r '.code_anchors.anchors[]? | [.risk_area, .api, .call_sites, .caller_methods] | @tsv' android_surface.json
jq '.code_anchors.anchors[]? | select(.risk_area == "weak_crypto")' android_surface.json
```

- 합계는 실제로 읽은 부분을 기준으로 합니다. `dex_skipped`에는 읽지 못한
  파일과 각각의 사유가 나열됩니다(DEX 파일이 아님, 읽기 제한보다 큼,
  여러 파일이 들어 있는 DEX 컨테이너, 32개 파일 제한 초과, 패키지에서
  읽을 수 없음). `truncated`는 제한으로 인해 끝까지 처리하지 못했음을
  나타내며, `classes_unread`와 `methods_unread`는 끝까지 탐색할 수 없었던
  클래스 데이터와 메서드 본문의 수를 나타냅니다. 이 중 하나라도 설정되어
  있다면 앵커가 없다는 사실의 의미는 줄어듭니다.
- 각 앵커에는 `risk_area`, `api`, `call_sites`(호출 명령어),
  `caller_methods`(해당 명령어가 들어 있는 메서드 정의), `callers`가
  있습니다. `callers`에는 해당 메서드 중 최대 25개가 `class`, `method`,
  `descriptor`(오버로드를 구별하는 프로토타입), `source_file`, `dex`와
  함께 나열되며, 잘 알려진 라이브러리 네임스페이스의 클래스
  (`library: true`)보다 애플리케이션 코드가 먼저 나옵니다.
  `callers_truncated`는 목록이 잘렸음을 나타냅니다. 두 합계는 잘리지
  않습니다. `methods_scanned`는 코드 유무와 관계없이 메서드 정의를 셉니다.
- `string_args`는 보통 리터럴을 사용하는 인수에 전달된 문자열 상수를
  셉니다. 예를 들면 `Cipher.getInstance`의 변환 방식,
  `MessageDigest.getInstance`의 알고리즘, 환경설정 파일 이름,
  `WebView.loadUrl`의 URL입니다. 호출 직전 몇 개의 명령어 안에서 상수가
  해당 인수의 레지스터에 로드되고, 그사이에 그 레지스터에 다른 값을 쓰지
  않았을 때만 셉니다. 이는 데이터 흐름 분석이 아닙니다. 런타임에
  구성되거나 변수를 거쳐 전달된 값은 나열되지 않으므로 디컴파일한
  메서드에서 확인합니다. 자격증명처럼 보이는 값은 나열하지 않습니다.
  전체를 검사할 수 없는 1024바이트 초과 상수도 나열하지 않습니다.
  `string_args_truncated`는 목록이 일부만 제공되었음을 나타냅니다.
- 앵커는 살펴볼 위치이지 발견 사항이 아닙니다. `AES/ECB/PKCS5Padding`을
  사용하는 `Cipher.getInstance`, `WebView.addJavascriptInterface` 옆의
  `WebSettings.setJavaScriptEnabled`, `SslErrorHandler.proceed`, 또는
  자격증명을 처리하는 클래스의 `Log.d`는 `rea` 스킬로 디컴파일할 클래스와
  기기에서 먼저 시험할 동작을 알려줍니다.
- 코드가 자체 하위 클래스를 통해 `Context`와 `WebView`의 메서드를
  호출하므로, 이러한 메서드는 모든 클래스에서 이름으로 일치 여부를
  확인합니다. 따라서 이름이 같은 관련 없는 클래스의 메서드도 나타날 수
  있습니다.
- 위험 영역에 앵커가 없더라도 해당 검토 항목이 완료되는 것은 아닙니다.
  리플렉션, 네이티브 코드, 하이브리드 앱의 JavaScript 또는 Dart 번들,
  래퍼 라이브러리를 통한 호출은 포착되지 않습니다.
