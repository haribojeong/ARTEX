---
name: android-device
description: "허가받은 Android 대상을 대상으로 하는 android_apk 워크플로의 기기 절차입니다. 외부에 공개된 액티비티·서비스·리시버 실행, 딥 링크와 의도(intent) 추가 데이터 전달, 콘텐츠 프로바이더 조회, logcat 읽기, 앱 저장소와 공유 환경설정 검사, 사용자 인증서를 신뢰하거나 디버그 빌드인 앱의 트래픽 캡처를 다룹니다. android-surface가 커버리지 경계를 설정하고 작업에 기기가 할당된 뒤 호출하여, 기기가 필요한 항목을 증거와 함께 완료합니다. TLS 고정과 루트 또는 에뮬레이터 탐지는 관찰된 통제로 기록하며 우회하지 않습니다."
---

> 이 문서는 [skills/android-device/SKILL.md](../../../../skills/android-device/SKILL.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# android-device: android_apk 워크플로의 기기 절차

`android-surface` 스킬은 APK의 정적 표면을 추출하고
`ingest_android_surface`는 이를 바탕으로 커버리지 경계를 설정합니다. 먼저 그 스킬을
따르세요. 이 스킬은 그다음 단계인 `[device]` 표시 항목
(`deeplink`, `provider_access`, `insecure_logging`, `insecure_storage`,
`webview`)과 외부에 공개된 컴포넌트의 런타임 확인을 다룹니다. 추출이나 수집 규칙을
반복하지 않습니다.

아래 명령은 셸 변수 두 개와 필터 하나를 사용합니다. 호출 사이에 셸 상태가
유지되지 않는다면 매 명령줄을 시작할 때 설정하세요.

```sh
PKG=$(jq -r .app.package android_surface.json)
APK_SHA=$(jq -r .apk.sha256 android_surface.json)
# the number rule is there twice: one pass skips every second number of a list
mask() { sed -E -e 's#[A-Za-z0-9._%+-]+@[A-Za-z0-9-]+(\.[A-Za-z0-9-]+)+#[email]#g' \
  -e 's#(^|[^A-Za-z0-9_+=-])((card|pin|phone|tel|mobile|msisdn|account|acct|user|username|id|num|number|iban|ssn|cvv|cvc|otp|email|pass|password|token|secret|key)=)?[0-9]{9,}($|[^A-Za-z0-9_+=-])#\1\2[digits]\4#g' \
  -e 's#(^|[^A-Za-z0-9_+=-])((card|pin|phone|tel|mobile|msisdn|account|acct|user|username|id|num|number|iban|ssn|cvv|cvc|otp|email|pass|password|token|secret|key)=)?[0-9]{9,}($|[^A-Za-z0-9_+=-])#\1\2[digits]\4#g' \
  -e 's#([A-Za-z0-9_-]{4})[A-Za-z0-9_+=-]{12,}#\1...#g' -e 's#[0-9]{9,}#[digits]#g'; }
```

각 의도(intent)에는 별도의 작업 디렉터리가 있으므로 수집 의도(intent)의 파일이
현재 디렉터리에 없을 수 있습니다. 작업의 다른 실행 디렉터리에서 찾거나
APK로 문서를 다시 만드세요. 문서를 다시 만드는 것은 새로운 수집이 아닙니다.
`ingest_android_surface`를 다시 호출하지 마세요.

```sh
ls ../*/android_surface.json ../*/*.apk ../main/uploads/*.apk 2>/dev/null
cp ../<run directory>/<file>.apk ./app.apk
sha256sum ./app.apk
artex-android-surface -o android_surface.json ./app.apk
```

한 작업에 같은 패키지의 빌드가 둘 이상 있을 수 있습니다. 문서를 다시 만들거나
파일을 설치하기 전에 해당 파일의 SHA-256을 수집 사실의 값(`apk_sha256`)과
비교하세요. 설정된 항목은 그 빌드만 설명합니다. 작업에 그 해시와 일치하는
파일이 없거나 APK가 작업 어디에도 없다면, 설정된 항목(`android:<package>`)에서
패키지를 확인하고 설치가 필요한 단계를 시작하기 전에 운영자에게 파일을 요청하세요.

## 1. 모든 단계에 적용되는 규칙

- **앱 하나, 기기 하나.** 작업의 앱 범위로 선언된 패키지만, 작업에 할당된
  기기 한 대에서 테스트하세요. 그 기기를 다른 작업과 공유할 수 있습니다.
  로그를 지우거나 설정을 바꾸거나 다른 패키지를 제거·중지하거나 재부팅하지 마세요.
- **통제는 기록하며 우회하지 않습니다.** TLS 고정, 루트 탐지, 에뮬레이터 탐지,
  무결성 검사, 디버거 검사는 앱의 통제입니다. 이 중 하나가 테스트를 막으면
  이를 기록하고(12절) 항목을 열린 상태로 두세요. APK를 패치하거나 다시 서명하지
  마세요. 신뢰, 고정, 루트, 에뮬레이터, 무결성 또는 디버거 검사의 결과를
  후킹하거나 바꾸지 마세요. 루트를 숨기거나 이를 통과하려고 기기 속성을
  바꾸지 마세요.
- **증거는 명령과 그 출력입니다.** 모든 결과를 정확한 명령, 이를 입증하는
  출력 원문, APK SHA-256, 기기 빌드와 함께 `record_fact`에 기록하세요.
  스크린샷은 사실을 뒷받침하지만 명령 출력을 대신하지는 않습니다.
- **비밀 값은 남기지 않습니다.** 명령 자체에서 토큰, 비밀번호, 개인 데이터를
  마스킹하고(`... | mask`), 마스킹된 줄을 인용한 뒤 값이 들어 있는 파일이나
  로그 줄을 밝히세요. 인용문을 손으로 고치지 마세요. 기록된 명령 출력과 다른
  인용문은 검증되지 않은 추론 사실로 저장됩니다. `mask`는 이메일 주소를
  `[email]`로 바꿉니다. 단독으로 있거나 알려진 소문자 필드 이름과 `=` 뒤에
  오는 9자리 이상의 숫자(`card=`, `pin=`, `phone=`, `account=`, `token=` 등)는
  `[digits]`가 됩니다. 그런 다음 필터는 영문자, 숫자, `_`, `-`, `+`, `=`로
  이루어진 16자 이상 연속 문자열의 첫 네 글자만 남깁니다. 마지막으로 남아 있는
  9자리 이상 연속 숫자를 바꿉니다. 호스트 이름과 경로는 읽을 수 있는 상태로
  유지됩니다. 숫자 규칙이 먼저 적용되므로 카드 번호가 단독으로 있거나 `card=`
  뒤에 있으면 토큰으로 처리되지 않고 `[digits]`로 표시됩니다. 반면 `=`가
  들어 있는 토큰(`AbCdEfGhIjKlM=1234567890`)은 `=`에서 나뉘지 않고 하나의
  토큰으로 마스킹됩니다. 이 필터는 이름, 주소, 짧은 비밀 값, 공백으로 묶어 쓴
  숫자(`4111 1111 1111 1111`)를 알아보지 못합니다. 인용하기 전에 마스킹된
  출력을 확인하고, 키 이름만으로 충분하다면 값 대신 키 이름을 출력하세요.
- **마커는 숨겨진 값을 뜻합니다.** `[digits]`, `[email]`, `abcd...`는 각각
  필터가 숨긴 값을 나타냅니다. 해당 줄 자체에서 타임스탬프, 크기, 빌드 번호
  등 무엇인지 확인할 수 없다면 민감한 값으로 취급하세요. 판단할 수 없으면
  `needs_follow_up`을 기록하세요. 확인하려고 원본 값을 출력하지 마세요.
- **상태 변경은 직접 만든 테스트 데이터에만 허용됩니다.** `content insert`,
  `update`, `delete`, `call`과 계정 상태를 바꾸는 모든 의도(intent)는
  이 테스트를 위해 만든 객체에만 사용하세요.

## 2. 기기와 빌드의 전제 조건

기기 항목을 진행하기 전에 다음을 확인하세요. 하나라도 실패하면 13절로
이동하세요.

```sh
adb devices                      # one line: <serial> device
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.sdk
adb shell getprop ro.build.type  # user, userdebug or eng
adb shell getprop ro.product.cpu.abilist
```

- **시리얼.** 작업의 `adb`는 하나의 시리얼(`ARTEX_ADB_SERIAL`)에 고정되어
  있습니다. 이미 선택되어 있으므로 `-s`를 전달하지 마세요. 다른 시리얼은
  `device is not allowed for this task`로 거부됩니다. `adb devices`에
  헤더만 표시되거나 `no Android device endpoint is configured for this task`가
  나오면 작업에 기기가 없는 것입니다.
- **상태.** 기기 줄은 `device`로 끝나야 합니다. `offline`이나
  `unauthorized`는 운영자가 처리할 문제입니다. 작업에서 해결하려고 하지 마세요.
- **설계상 거부되는 명령.** `adb reboot`, `adb tcpip`, `adb usb`, `adb reverse`,
  `adb reconnect`, `adb backup`, `adb jdwp` 및 다른 모든 시리얼은 거부됩니다.
  `adb forward tcp:<port> tcp:<port>`와
  `adb forward tcp:<port> localabstract:<name>`은 작동하며 작업 컨테이너
  내부의 루프백에서 수신합니다.
- **SDK 수준.** `ro.build.version.sdk`는 `app.min_sdk` 이상이어야 합니다.
  앱에 네이티브 코드가 포함되어 있다면 기기 ABI 목록에 `native_libs`의
  ABI가 하나 이상 있어야 합니다.
- **루트.** 루트는 `userdebug`와 `eng` 이미지(Play Store가 없는 에뮬레이터
  이미지)에만 있습니다. `adb shell su 0 id`가 `uid=0`을 출력하면
  `adb shell su 0 <command>`를 사용하세요. 이 명령은 adbd를 건드리지
  않습니다. `adb root`와 `adb unroot`는 기기를 공유하는 모든 작업의
  adbd를 다시 시작하므로, 운영자가 이 기기를 해당 작업에만 사용한다고
  확인한 뒤에만 사용하세요. 먼저 상태를 기록하고(`adb shell id -u`)
  그 상태로만 복원하세요. 처음부터 루트 상태였던 기기에서는 절대로
  `adb unroot`를 실행하지 마세요. `user` 이미지에서 `adb root`는
  `adbd cannot run as root in production builds`를 출력합니다. 이 경우
  저장소 검사는 디버그 가능 빌드의 `run-as`로 제한됩니다.
- **호출자 신원.** 각 기기 항목을 진행하기 전에 `adb shell id -u`를
  확인하세요. `2000`은 아래 절차에서 전제하는 일반 `shell` 사용자이고,
  `0`은 adbd가 이미 루트라는 뜻입니다. `0`이 출력될 때 일반
  `adb shell`은 루트로 실행되므로 외부 앱에서 실행할 수 없는 비공개
  컴포넌트를 실행하거나 접근할 수 없는 프로바이더를 열 수 있습니다.
  따라서 성공하더라도 이는 권한이 있는 상태에서 관찰한 결과이지,
  설정된 `app:external` 행위자의 결과가 아닙니다. 앱을 대상으로 하는
  명령은 `adb shell su 2000 id`가 `uid=2000`을 출력한 경우에만
  `adb shell su 2000 <command>`로 `shell` 사용자 권한에서 실행하세요.
  이 방법을 사용할 수 없다면 설정된 항목을 열린 상태로 두고,
  권한이 있는 상태에서 관찰한 결과를 행위자 `root`로 별도 기록하세요.
- **설치와 동일성.** 분석한 파일을 설치하고 기기에서 같은 빌드가 실행되는지
  입증하세요.

  ```sh
  adb install -r ./app.apk
  base=$(adb shell pm path "$PKG" | sed -n 's/^package://p' | grep '/base.apk' | tr -d '\r')
  adb shell sha256sum "$base"      # compare with $APK_SHA
  adb shell dumpsys package "$PKG" | grep -E 'versionName|versionCode|pkgFlags'
  ```

  분할 설치 파일을 전달할 때는 모든 분할 파일에 `adb install-multiple`을
  사용하세요. 그런 다음 `pm path`가 출력하는 모든 경로의 해시를 구해
  설치한 각 분할 파일과 비교하세요. `base.apk`가 일치해도 코드가 들어 있는
  기능 분할 파일까지 일치한다는 뜻은 아닙니다. 정적 표면은 동일한 파일
  집합(아카이브 또는 모든 분할 파일)을 포함해야 합니다. 설치된 빌드가
  분석한 빌드와 다르면 중지하세요. 설치가 실패해 이전 빌드가 남았거나,
  앱이 다른 파일에서 왔거나, 분할 파일 중 하나가 다르거나 분석되지 않은
  경우가 여기에 해당합니다. 설정된 항목은 다른 빌드를 설명합니다.
  기기 항목에 해시와 함께 `needs_follow_up`을 기록하고, 이 기기에서 얻은
  결과로는 어느 항목도 완료하지 마세요.

  ```sh
  for f in $(adb shell pm path "$PKG" | sed -n 's/^package://p' | tr -d '\r'); do adb shell sha256sum "$f"; done
  ```
- **디버그 가능 여부.** 표면 JSON의 `app.debuggable`을
  `adb shell run-as "$PKG" id`로 확인하세요. 디버그할 수 없는 빌드는
  `run-as: package not debuggable`이라고 응답합니다.

## 3. 시드된 각 셀을 닫는 증거

시드된 `surface`, `risk_area`, `vector`, `actor`를 `record_coverage`에 그대로 사용합니다. 모든 결과에는 기록된 내용으로 확인할 수 있는 `evidence`가 필요합니다. 표면을 명시하고 도구 출력을 인용한 관찰 사실의 `fact <id>` 또는 통신의 트래픽 ID를 사용합니다. `ruled_out`과 `not_applicable`에는 `reason`도 필요하며, 발견 사항에는 `reported`를 사용합니다. 이것이 없으면 셀은 열린 상태로 남습니다.

| 시드된 셀 (risk_area, vector) | 셀을 닫는 테스트 | 절 |
|---|---|---|
| `exported_component`, 구성 요소 유형 | 정적 셀입니다. 기기에서 실행하면 외부에서 시작했을 때 구성 요소가 하는 일을 추가로 확인합니다. | 4 |
| `deeplink`, `deeplink` | 구성 요소 필터의 모든 스킴, 호스트, 경로를 한 번씩 전달하고, WebView, 파일 경로, 리디렉션 또는 계정 작업에 도달하는 매개변수를 테스트합니다. | 5 |
| `provider_access`, `provider` | 알려진 각 경로에서 쿼리와 읽기를 시도하고, 거부 메시지 또는 공개 데이터만 담긴 행을 확인하며, 인젝션과 경로 탐색을 시험합니다. | 6 |
| `insecure_logging`, `runtime:logging` | 앱 로그를 수집하고 검색하면서 로그인, 주요 기능, 오류 경로 하나를 실행합니다. | 7 |
| `insecure_storage`, `runtime:storage` | 같은 흐름을 실행한 뒤 환경설정, 파일, 데이터베이스, 외부 디렉터리의 목록과 내용을 검토합니다. | 8 |
| `webview`, `runtime:webview` | 실행한 흐름에 WebView가 있는지, 무엇을 불러오는지, 외부 입력이 WebView에 도달하는지 확인합니다. | 9 |
| 범위에 포함된 호스트 또는 엔드포인트 자산의 `route_discovery`, `authn_authz`, `idor_bola`, `injection`, `ssrf`, `business_logic`, `misconfig` (vector는 비어 있음) | 앱 트래픽이나 워커의 재실행을 통해 백엔드를 테스트합니다. 관찰된 범위 내 모든 엔드포인트를 `insert_assets`로 등록하고(`type: "endpoint"`, URL, 메서드), 각 위험 영역을 통신/사실 증거 및 행위자와 함께 기록합니다. | 11 |

기기가 없거나, 흐름에 작업에서 사용할 수 없는 계정이 필요하거나, `user` 이미지에서 저장소에 접근하려면 루트 권한이 필요하거나, 관찰된 통제 조치가 테스트를 막으면 셀은 `needs_follow_up` 상태로 열린 채 남습니다.

## 4. 내보낸 액티비티, 서비스, 리시버

`adb shell id -u`가 `2000`을 출력할 때에만 `adb shell`이 uid 2000(`shell`)으로 실행됩니다. 먼저 호출자 ID를 확인합니다(2절). `shell` 사용자에게는 일반 앱에 없는 플랫폼 권한이 있습니다. uid 2000으로 `permission` 속성이 없는 내보낸 구성 요소를 성공적으로 실행했다면, 시드된 `app:external` 행위자에 대해 유효합니다. 루트(`uid=0`)로 실행한 결과는 루트 접근만 입증합니다. 행위자를 `root`로 지정해 별도로 기록하고 시드된 셀은 열린 채 둡니다. 구성 요소에 권한이 선언되어 있으면 먼저 권한 수준을 확인합니다.

```sh
adb shell pm list permissions -f | grep -A5 'permission:<permission name>'
```

`normal` 수준은 모든 앱에서 접근할 수 있습니다. `dangerous`, `signature` 및 그보다 높은 수준은 `shell`이 할 수 있었던 일을 행위자 `shell`의 별도 항목으로 기록하고 시드된 셀은 열린 채 둡니다.

```sh
adb shell am start -W -n "$PKG/<component name>"
adb shell am start -W -n "$PKG/<component name>" -a <action> \
    --es <key> <string> --ei <key> <int> --ez <key> <true|false>
adb shell dumpsys activity activities | grep -i -m3 resumed
adb exec-out screencap -p > activity.png
adb shell am startservice -n "$PKG/<service name>" --es <key> <value>
adb shell am broadcast -n "$PKG/<receiver name>" -a <action> --es <key> <value>
```

- 내보내지 않은 구성 요소에는 `Permission Denial: ... not exported from uid`가 예상되는 응답입니다. 이를 증거로 인용합니다. 응답을 받은 호출자를 알 수 있도록 기록된 증거에 `adb shell id
  -u`(또는 `su 2000 id` 결과)를 포함합니다.
- 로그인하지 않았는데 시작된 액티비티가 계정 데이터, 설정 화면 또는 디버그 메뉴를 보여 주면 발견 사항입니다. 액티비티가 읽은 extras를 기록합니다.
- 실행할 때마다 앱이 충돌했는지 확인합니다(`adb logcat -d -b crash -t 20`). 외부 의도(intent)로 발생한 충돌은 앱을 더 취약한 상태로 만들지 않는 한 심각도가 낮은 발견 사항입니다.
- 브로드캐스트에는 명시적인 구성 요소 이름(`-n`)을 사용합니다. Android 8부터 대부분의 암시적 브로드캐스트는 매니페스트에 선언된 리시버에 도달하지 않습니다.

## 5. 딥 링크와 의도(intent)의 extras

표면 JSON에서 구성 요소의 각 `intent_filters[].data` 항목을 가져와 한 번씩 전달합니다. 기기 셸에서 URI를 따옴표로 묶습니다.

```sh
adb shell "am start -W -a android.intent.action.VIEW \
    -c android.intent.category.BROWSABLE \
    -d '<scheme>://<host>/<path>?<name>=<value>' $PKG"
adb shell dumpsys activity activities | grep -i -m3 resumed
adb shell pm get-app-links "$PKG"          # Android 12 and later
```

- 링크를 처리한 액티비티와 각 매개변수로 무엇을 했는지 기록합니다. 그런 다음 URL, 경로, 식별자 또는 플래그처럼 보이는 매개변수를 테스트합니다. 테스트 값에는 범위에 포함된 호스트의 URL, 앱 자체 데이터 디렉터리 안의 경로, 테스트를 위해 생성한 다른 사용자의 식별자를 사용합니다.
- `http` 및 `https` 링크에서는 `pm get-app-links`로 각 호스트가 `verified` 상태인지 확인할 수 있습니다. 검증되지 않은 호스트는 다른 앱이 가져갈 수 있습니다. 출력과 함께 기록합니다.
- MIME 유형만 선언한 필터에는 만들 URI가 없습니다. 해당 action과 type을 구성 요소에 전달하고, 핸들러가 문서를 예상한다면 데이터 URI를 추가합니다.

  ```sh
  adb shell am start -W -n "$PKG/<component name>" -a <action> -t '<mime type>'
  adb shell am start -W -n "$PKG/<component name>" -a <action> -t '<mime type>' -d 'content://<authority>/<path>'
  ```
- 작업 범위 밖 호스트의 URL은 테스트 값으로 절대 사용하지 않습니다.

## 6. 콘텐츠 프로바이더

```sh
adb shell content query --uri content://<authority>/<path>
adb shell "content query --uri content://<authority>/<path> --projection '<col1>:<col2>' --where '<col>=<value>'"
adb shell content read --uri content://<authority>/<file path>
```

- 경로는 디컴파일한 프로바이더의 `UriMatcher` 또는 패키지 안의 `content://` 문자열에서 가져옵니다. authority만으로도 첫 쿼리를 수행할 수 있습니다.
- `Permission Denial: opening provider ... that is not exported` 또는 `requires <permission>`는 예상되는 거부 응답입니다. 2절에서 확인한 호출자 ID와 함께 인용합니다. 4절의 `shell` ID에 관한 설명은 `read_permission`과 `write_permission`에도 적용됩니다. 루트(`uid=0`)가 읽은 프로바이더는 `app:external` 행위자에 해당하지 않으며 셀을 닫지 않습니다.
- 반환된 행에 다른 사용자의 데이터, 자격증명 또는 토큰이 있으면 발견 사항입니다. 공개 데이터만 있는 행은 문제가 없는 것으로 셀을 닫습니다.
- 쿼리에 인젝션을 한 번, 파일 경로에 경로 탐색을 한 번 시험한 뒤 중단합니다.

  ```sh
  adb shell "content query --uri content://<authority>/<path> --projection \"* FROM sqlite_master --\""
  adb shell content read --uri "content://<authority>/..%2F..%2Fshared_prefs%2F<file>.xml"
  ```

## 7. Logcat

버퍼를 지우는 대신 시작 시각을 기록하고, 점검할 흐름을 실행한 다음,
그 시간 동안 앱이 사용한 모든 프로세스의 로그를 보관합니다. 흐름을 실행하는
도중 앱이 다시 시작될 수 있으며, 첫 번째 프로세스의 로그도 그만큼 중요합니다.

```sh
start=$(adb shell "date '+%m-%d %H:%M:%S.000'" | tr -d '\r')
before=$(adb shell pidof "$PKG" | tr -d '\r')
# sign in, use the main feature, trigger one error
adb logcat -d -t "$start" > logcat-all.txt
after=$(adb shell pidof "$PKG" | tr -d '\r')
started=$(sed -n "s/.*Start proc \([0-9][0-9]*\):$PKG[:\/].*/\1/p" logcat-all.txt)
for p in $(echo $before $after $started | tr ' ' '\n' | sort -u); do
  awk -v p="$p" '$3 == p' logcat-all.txt
done > logcat-app.txt
wc -l logcat-all.txt logcat-app.txt
grep -n -i -E 'passw|token|secret|authorization|bearer|cookie|session|api[_-]?key|otp|iban|card' logcat-app.txt | mask | head -50
```

- `logcat-app.txt`가 비어 있거나, 버퍼가 순환해 `logcat-all.txt`의 첫 줄 시각이
  `$start`보다 늦다면 수집이 불완전합니다. 문제없음으로 기록하지 말고
  `needs_follow_up`으로 기록합니다.
- 키워드 검색은 출발점일 뿐 증거는 아닙니다. 개인 데이터는 이런 단어 옆에
  있는 경우가 드물고, `head`는 목록을 잘라냅니다. 문제없음으로 기록하기 전에
  전체 수집 내용을 필터에 통과시켜 읽습니다(`mask < logcat-app.txt`).
  내용이 길면 나누어 읽습니다.
- 릴리스 빌드의 로그에 자격증명, 세션 토큰 또는 개인 데이터가 있으면
  발견 사항입니다. 마스킹한 줄을 인용합니다.
- 민감한 값이 없는 상세 로그는 해당 셀을 문제없음으로 종결할 수 있습니다.
  명령, 실행한 흐름, 줄 수가 담긴 사실 기록을 인용합니다. 필터 표시가 있는
  줄은 그 표시가 무엇을 숨기는지 알기 전까지 문제없음으로 판단하지 않습니다
  (위 규칙 참조).
- `adb bugreport`는 필요하지 않으며 기기 전체의 데이터를 수집합니다.
  사용하지 않습니다.

## 8. 앱 저장소와 공유 환경설정

앱이 상태를 기록하도록 먼저 7절의 흐름을 실행합니다.

```sh
# debuggable build
adb shell run-as "$PKG" ls -laR . | head -200
adb shell run-as "$PKG" cat shared_prefs/<file>.xml | grep -o -E '<[a-z]+ name="[^"]*"'   # key names and types, never a value
adb shell run-as "$PKG" cat shared_prefs/<file>.xml | mask                                # values, masked
adb exec-out run-as "$PKG" cat databases/<name>.db > app.db

# non-debuggable build on a userdebug or eng image (see Root in section 2)
adb shell su 0 ls -laR "/data/data/$PKG" | head -200
adb shell su 0 cat "/data/data/$PKG/shared_prefs/<file>.xml" | mask

# external storage, any build
adb shell ls -laR "/sdcard/Android/data/$PKG" | head -100
```

추출한 데이터베이스는 Python 표준 라이브러리로 읽습니다.

```sh
python3 -c "import sqlite3,sys; c=sqlite3.connect(sys.argv[1]); [print(r) for r in c.execute('select type,name from sqlite_master')]" app.db
```

- `shared_prefs`, `files`, `databases`에 자격증명, 토큰, 개인 데이터가 평문으로
  있는지 확인합니다. 다른 사용자가 읽을 수 있는 파일(권한의 마지막 세 자리
  중 `r`이 있는 파일)과 외부 저장소의 민감한 파일도 확인합니다.
- 비공개 디렉터리에 평문으로 저장된 비밀 값은 발견 사항이며, 그 영향에는
  루트 권한, 백업 또는 물리적 접근이 필요하다는 점을 명시합니다. 같은 데이터가
  누구나 읽을 수 있거나 외부 저장소에 있다면 더 심각합니다.
- `androidx.security.crypto` 환경설정이나 Android Keystore에 보관된 키는
  보안 통제입니다. 관찰한 대로 기록합니다.
- `adb backup`은 허용되지 않으므로 `allow_backup`은 정적 분석 결과만으로
  판단합니다.

## 9. WebView

```sh
adb shell dumpsys activity top | grep -i -m5 webview
adb shell "cat /proc/net/unix" | grep -a webview_devtools_remote
adb forward tcp:9222 localabstract:webview_devtools_remote_<pid>
curl -s --noproxy '*' http://127.0.0.1:9222/json/list | jq -r '.[] | .url'
```

- 첫 번째 명령은 현재 화면에 `android.webkit.WebView`가 있는지 보여줍니다.
  실행한 모든 흐름에서 WebView가 없고 정적 검토에서도 WebView 클래스가
  없다면, 그 이유를 적고 셀을 `not_applicable`로 종결합니다.
- `webview_devtools_remote_<pid>` 소켓은 웹 콘텐츠 디버깅이 켜져 있다는
  뜻이며, 포트를 포워딩하면 WebView가 불러온 페이지 목록을 볼 수 있습니다.
  디버깅 가능한 빌드나 `userdebug` 또는 `eng` 이미지에서는 앱이 요청하지
  않아도 소켓이 존재할 수 있습니다. 따라서 `user` 이미지의 디버깅 불가능한
  빌드에서만 발견 사항으로 취급하고, 그 밖에는 관찰 사항으로 기록합니다.
- 외부 입력이 WebView에 도달하는지 시험합니다. 4절과 5절의 딥 링크 또는
  extra에 범위 내 `https` URL을 넣어 전달한 뒤, 앱 자체 데이터 디렉터리
  안의 `file://` 경로, 이어서 `javascript:` URL로 시험합니다. 페이지 목록이나
  스크린샷으로 무엇이 로드되었는지 확인합니다. 외부 입력을 통해 임의의 URL,
  로컬 파일 또는 스크립트가 로드되면 발견 사항입니다.
- WebView가 불러온 평문 페이지(`http://`)는 URL과 함께 기록합니다.

## 10. Frida, 관찰 전용

워커에는 버전이 고정된 Frida 클라이언트가 있습니다. 기기의 서버는
운영자가 준비하며, 작업에서 서버를 다운로드할 수 없습니다.

```sh
frida --version
adb shell "ps -A | grep -i frida"
adb forward tcp:27042 tcp:27042
frida-ps -H 127.0.0.1:27042 | head
```

- 클라이언트와 서버의 주 버전은 같아야 하고, 전체 버전도 같은 것이 좋습니다.
  버전이 맞지 않으면 `frida-ps`에서 프로토콜 또는 버전 오류가 나타납니다.
  서버가 없거나 중지되었거나 버전이 다르면 운영자에게 요청하고
  (`ask_operator`) 셀을 열린 상태로 둡니다.
- 스크립트는 앱 자체 호출의 인수와 결과를 기록할 수 있습니다. 예를 들어
  WebView가 로드하는 URL이나 암호화 객체를 생성할 때 쓰는 알고리즘을
  기록할 수 있습니다. 원래 함수를 호출하고 그 결과를 바꾸지 않은 채
  반환해야 합니다.

  ```js
  Java.perform(function () {
    var WebView = Java.use("android.webkit.WebView");
    WebView.loadUrl.overload("java.lang.String").implementation = function (url) {
      console.log("WebView.loadUrl " + url);
      return this.loadUrl(url);
    };
  });
  ```

- 스크립트는 신뢰, 인증서 고정, 루트, 에뮬레이터, 무결성 또는 디버거 검사의
  결과를 절대 바꾸면 안 됩니다. 인증서를 고정한 빌드의 트래픽을 읽는 데도
  사용하면 안 됩니다.

## 11. 앱 트래픽

워커에서 `curl`로 재전송하는 요청은 작업 프록시를 거치며, 범위 내 호스트만
응답합니다. 이는 앱 백엔드의 트래픽 증거를 얻는 기본 방법입니다. 정적 분석
결과나 앱 자체 로그에서 엔드포인트를 찾고, 디버깅 가능한 빌드에서는 저장소에서
세션 값을 읽습니다(8절).

재전송은 해당 작업의 트래픽 수집이 켜져 있을 때만 통신 내역으로 기록됩니다.
이때 `traffic_search` 도구를 사용할 수 있고 워커에
`/etc/artex-capture/ca.pem`이 존재합니다. 수집이 꺼져 있어도 재전송은 작동하지만
통신 내역은 남지 않습니다. 이 사실을 사실 기록에 명시하고, 증거에 통신 내역
ID가 필요하면 운영자에게 수집을 켜 달라고 요청합니다.

앱 자체의 트래픽은 다음 조건이 모두 충족될 때만 수집됩니다.

1. 빌드가 사용자가 설치한 인증서를 신뢰합니다. `network_security_config`에서
   `trust_user_certs`가 true이거나, 디버깅 가능한 빌드에서
   `debug_trust_user_certs`가 true이거나, `app.target_sdk`가 23 이하입니다.
2. 기기가 이미 작업 프록시를 통해 트래픽을 보냅니다
   (`adb shell settings get global http_proxy`에 운영자가 설정한 호스트와
   포트가 표시됩니다). 외부 기기는 작업 프록시에 접근할 수 없고
   `adb reverse`도 허용되지 않습니다. 따라서 프록시를 직접 설정하거나
   기기가 작업 외부의 프록시를 가리키게 해서는 안 됩니다.
3. 작업의 수집 인증서(`/etc/artex-capture/ca.pem`, 트래픽 수집이 켜져 있을
   때만 존재)가 기기에 사용자 인증서로 설치되어 있습니다. 설치되어 있지
   않다면 운영자에게 요청합니다. 시스템 신뢰 저장소에는 쓰지 않습니다.

이 조건을 충족하면 앱을 사용한 뒤 `traffic_search`에서 호스트별 통신 내역을
읽고 해당 ID를 인용합니다. 연결이 실패하면 앱 로그를 읽습니다.
`Trust anchor for certification path not found`는 빌드가 인증서를 신뢰하지 않아
조건 1을 충족하지 못했다는 뜻이고, `Certificate pinning failure`는 앱이
인증서를 고정한다는 뜻입니다. 어느 경우든 시도를 끝내고 보안 통제를
기록한 뒤(12절) 워커에서 재전송하는 방식으로 돌아갑니다.

- API 위험 분류가 있는 작업에서는 정적 데이터 수집이 범위 내 각 호스트와
  내장된 URL에 대한 백엔드 API 셀을 생성합니다(정적 엔드포인트의 메서드는
  `UNKNOWN`이며, 실제 메서드는 트래픽에서 확인합니다). 이 업데이트 전에
  생성된 기존 `android_apk` 작업은 저장된 위험 분류를 유지하므로, API 분류를
  추가하거나 업데이트된 프로필로 새 작업을 만들지 않으면 API 셀이 생성되지
  않습니다. 앱 트래픽에서 새로 발견한 범위 내 엔드포인트는 커버리지를
  기록하기 전에 `insert_assets`로 등록합니다(`type: "endpoint"`, `url`은
  사용자 정보, 쿼리 문자열, 프래그먼트를 제거한 `scheme://host[:port]/path`
  형식으로 정규화해 쿼리의 자격증명이 `assets.url`에 들어가지 않게 하고,
  확인 가능한 경우 `method`, `params`도 등록합니다). 그래야 해당 엔드포인트의
  `route_discovery`, `authn_authz`, `idor_bola`, `injection`, `ssrf`,
  `business_logic`, `misconfig` 셀이 존재합니다. 같은 URL에 여러 HTTP 메서드
  (`GET`, `POST` 등)가 있어도 URL 기반 프런티어 키를 공유합니다. 따라서
  셀을 `no_issue_found` 또는 `ruled_out`으로 종결하기 전에 관찰한 모든
  메서드를 시험하고, 종결 후 새 메서드가 관찰되면 `needs_follow_up`으로
  기록하거나 재검증합니다.
- 이 API 셀은 생성된 호스트 또는 엔드포인트 URL을 `surface`로, 위험 영역을
  `risk_area`로, 빈 값을 `vector`로, 생성된 `actor`를 해당 값으로 사용해
  `record_coverage`로 종결합니다(작업에 테스트 계정이 있으면 인증/IDOR 셀은
  행위자별로 구분하므로 `anon`과 각 계정을 시험합니다). `route_discovery` 셀을
  `no_issue_found` 또는 `ruled_out`으로 종결하려면 완전한
  `discovery_artifact`가 필요합니다. 탐색이 불완전하면 대신
  `needs_follow_up`으로 기록합니다. 통신 내역 ID 또는 사실 기록 ID를
  인용합니다. 서드파티 SDK 호스트와 선언된 범위 밖의 호스트는 참고 정보로만
  남깁니다.

## 12. 관찰된 제어 기능

각 제어 기능을 `record_fact`로 한 번씩 기록합니다(결과 `blocked`, 신뢰도
`observed`). 앱이 무엇을 했는지, 어느 단계에서 발생했는지, 로그 줄이나 스크린샷,
APK SHA-256, 기기 빌드를 기록합니다.

- **TLS 핀닝**: `network_security_config`의 `pins` 또는 로그의 핀닝 실패 기록.
- **루팅 또는 에뮬레이터 탐지**: 앱이 이 기기에서 경고를 표시하거나, 종료되거나, 기능을 숨깁니다. 로그 줄을 인용하거나 스크린샷을 첨부합니다.
- **무결성 또는 디버거 검사**: 파일에서 설치한 뒤 앱이 실행을 거부하거나, 디버거 또는 계측 도구가 연결되면 종료됩니다.

제어 기능에 막힌 셀은 `needs_follow_up` 상태로 열어 두고 사실 ID를
증거로 남깁니다. 운영자에게 해당 검사가 없는 빌드를 요청합니다. 허가받은
평가에서는 이것이 일반적인 방식입니다.

## 13. 사용할 수 있는 기기가 없는 경우

정적 분석만으로 기기 셀을 테스트 완료로 표시하지 않습니다. 이유(엔드포인트 없음,
기기 오프라인, SDK 버전이 너무 낮음, `user` 이미지에서 루트 권한 없음,
서버 버전 불일치)를 적어 `needs_follow_up`으로 기록하고 정적 분석 셀을
계속 진행합니다. 운영자는 기기 셀을 면제하거나 나중에 기기를 제공할 수 있습니다.
