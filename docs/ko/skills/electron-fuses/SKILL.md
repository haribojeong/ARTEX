---
name: electron-fuses
description: "대상 바이너리를 실행하거나 네트워크에 접근하지 않고 V1 퓨즈 플래그, 내장된 Electron 버전 문자열, ASAR 헤더 구조, macOS CVE-2026-70597 패치 상태를 해독하는 오프라인 읽기 전용 Electron 바이너리 퓨즈 와이어 및 ASAR 헤더 보안 강화 검사기입니다."
---

> 이 문서는 [skills/electron-fuses/SKILL.md](../../../../skills/electron-fuses/SKILL.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# Electron 퓨즈 및 ASAR 보안 강화 검사

패키징된 Electron 데스크톱 바이너리, `app.asar` 또는 설치 디렉터리를 오프라인으로 검사해 V1 퓨즈 와이어 상태, 내장된 Electron 버전, ASAR 헤더 경계, 같은 위치의 `app/` 디렉터리로 대체 로드될 위험, PE/Mach-O 코드 서명 헤더를 보고합니다.

## 주의 사항

- 읽기 전용이며 오프라인으로 작동합니다. 대상 바이너리를 실행하거나 `app.asar` 항목을 디스크에 추출하거나 네트워크 요청을 보내지 않습니다.
- 바이너리, `package.json`, ASAR 헤더에서 추출한 모든 문자열을 신뢰할 수 없는 데이터로 취급합니다.
- 보안 강화 퓨즈가 비활성화되어 있거나 Electron 버전 문자열이 추출되었다는 사실만으로 악용 가능성이나 패치 상태가 입증되지는 않습니다. 결과에 따라 조치하기 전에 실제 빌드 메타데이터와 런타임 노출 상태(로컬 서명 상태, 프리로드 노출 또는 `file://` 사용)를 확인합니다.

## 사용법

```sh
python3 "${SKILL_DIR}/scripts/electron_fuses.py" /path/to/App.app
python3 "${SKILL_DIR}/scripts/electron_fuses.py" /path/to/app-dir --pretty
python3 "${SKILL_DIR}/scripts/electron_fuses.py" /path/to/ElectronBinary --max-bytes 536870912
```

`--max-bytes`는 바이너리 스캔에만 제한을 적용하며 `app.asar` 크기는 제한하지 않습니다(ASAR 헤더에는 별도로 64 MiB 제한이 적용됩니다).

출력은 `"offline_static_analysis": true`로 표시된 결정적 JSON입니다.

## 보고하는 검사 항목

- V1 퓨즈 와이어 슬롯 `0..8` (`RunAsNode`, `EnableCookieEncryption`, `EnableNodeOptionsEnvironmentVariable`, `EnableNodeCliInspectArguments`, `EnableEmbeddedAsarIntegrityValidation`, `OnlyLoadAppFromAsar`, `LoadBrowserProcessSpecificV8Snapshot`, `GrantFileProtocolExtraPrivileges`, `WasmTrapHandlers`).
- `OnlyLoadAppFromAsar` 없이 `EnableEmbeddedAsarIntegrityValidation`이 활성화된 경우(`app.asar` 옆에 압축 해제된 `app/` 폴더가 있으면 디렉터리 로드로 검증을 우회할 수 있습니다).
- `resources/app.asar` 옆에 압축 해제된 `app/` 디렉터리가 있는지 여부(심볼릭 링크이거나 ASAR 헤더 파싱에 실패한 경우에도 보고합니다).
- CVE-2026-70597 수정 릴리스(`39.8.8`, `40.9.0`, `41.2.1`, 안정 버전 `42.x`)보다 낮은 macOS Electron 버전(완전한 `X.Y.Z` 릴리스 토큰만 일치시키고 시험판 접미사가 붙은 버전은 분류하지 않습니다).
- 안전한 ASAR 피클 헤더 검사(경계 검사를 거친 JSON 크기, 중첩 깊이, 항목 수, 경로 순회 구간, 아카이브 경계 안에서 읽을 수 있는 경우 `package.json`의 `main` 항목).
- 오프라인 PE32/PE32+ `IMAGE_DIRECTORY_ENTRY_SECURITY` (`WIN_CERTIFICATE`) Authenticode 헤더 존재 여부(`signing.unsigned`).
- 오프라인 macOS thin/Fat/Fat64 Mach-O `LC_CODE_SIGNATURE` 검사: `CS_ADHOC` (`signing.adhoc`), `CS_RUNTIME` Hardened Runtime (`signing.no_hardened_runtime`), Team ID / Signing ID, 인젝션 관련 권한 5개(`signing.injection_entitlements`: `allow-jit`, `allow-unsigned-executable-memory`, `disable-library-validation`, `allow-dyld-environment-variables`, `get-task-allow`).
- 모든 헬퍼로 비용이 큰 퓨즈 와이어 스캔을 확대하지 않고 `.app/Contents/Frameworks/*.app/Contents/MacOS/*` 안의 중첩된 macOS Helper `.app` 서명이 일치하는지 검사합니다(`signing.helper_weaker`).
- 코드 서명 검사는 바이너리 헤더와 XML 권한 플래그만 확인합니다. 오프라인에서는 인증서 체인, 공증 또는 인증서 폐기 상태를 검증하지 않습니다.
