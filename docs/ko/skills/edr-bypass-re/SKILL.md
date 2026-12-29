---
name: edr-bypass-re
description: "허가받은 적대 행위 시뮬레이션 작업에서 엔드포인트 방어 텔레메트리를 이해하고 평가해야 할 때 이 스킬을 호출합니다. EDR 또는 AV가 실제로 감시하는 대상(사용자 모드 훅, 커널 콜백, ETW 공급자, AMSI)을 파악하고, 메모리에서 설치된 훅을 조사하며, 격리된 실습 환경에서 대응 기법 조합을 평가합니다. MITRE ATT&CK T1562에 매핑됩니다."
---

> 이 문서는 [skills/edr-bypass-re/SKILL.md](../../../../skills/edr-bypass-re/SKILL.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# EDR 우회 리버스 엔지니어링(허가받은 적대 행위 시뮬레이션을 위한 방어 텔레메트리 분석)

먼저 방어 제품의 구현을 리버스 엔지니어링한 다음 대응 기법을 검토합니다. 이 스킬은 리버스 엔지니어링(EDR이 무엇을 감시하고 구성 요소가 어떻게 만들어졌는지)과 평가(격리된 실습 환경에서 검증했을 때 어떤 대응 기법 유형이 어떤 텔레메트리를 무력화하는지)를 다룹니다. MITRE ATT&CK T1562(방어 기능 약화), T1562.001, T1562.006에 매핑되며, T1055와 T1027도 관련됩니다.

출처: [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill)의 `edr-bypass-re` 플레이북(MIT 라이선스)을 바탕으로 수정했습니다.

## 경계 조건(먼저 읽으세요)

- 허가받은 환경에서만 사용합니다. 본인 소유의 실습 장비와 VM, 또는 서면으로 정한 점검 범위(SoW, 테스트 계약, 프로그램 범위 명세)에 포함된 호스트가 해당합니다. 이 내용은 소유하지 않았거나 범위 밖에 있는 시스템에 적용해서는 안 됩니다.
- 결과물은 측정 결과와 보고서입니다. 어떤 텔레메트리 출처가 어떤 기법을 어느 단계에서 얼마나 정확하게 탐지했는지 기록합니다. 발견 사항은 해당 점검의 책임 있는 공개 채널에 전달합니다.
- ARTEX 작업은 Linux 컨테이너에서 실행됩니다. 여기의 모든 단계에는 작업 환경에서 접근할 수 있는, 사용이 허가된 Windows 실습 VM이 필요합니다. 준비된 VM이 없으면 부족한 환경을 보고하고 중단합니다. 관찰하지 않은 결과를 관찰한 것처럼 꾸며서는 안 됩니다.
- 보고서에는 자리표시자 `{target_ip}`, `{hostname}`, `{user}`만 사용합니다. 어떤 정보든 실습 환경 밖으로 내보내기 전에 익명화합니다.

## 적용 가능한 작업 유형

1. 퍼플팀 및 탐지 공백 평가: 배포된 EDR이 실제로 무엇을 탐지하는지 측정합니다.
2. 제품 보안 평가: 자체 엔드포인트 제품을 알려진 기법 유형으로 테스트합니다.
3. 훈련 규칙 안에서 보안이 강화된 호스트에서 실행해야 하는 CTF 또는 훈련 시나리오.

적용되지 않는 경우: 서면 허가 범위 밖의 시스템을 상대로 한 회피, 대량 배포용 악성코드 제작, 측정이 아닌 침입을 목표로 하는 모든 점검.

## 네 가지 텔레메트리 영역과 대응 기법 유형

```text
EDR monitoring surface             countermeasure class (lab evaluation)
──────────────────────             ─────────────────────────────────────
user-mode ntdll inline hooks   ◄─► fresh ntdll copy from disk (unhook)
                                   direct or indirect syscall stubs with
                                   dynamically resolved SSNs
                                   hardware-breakpoint redirection

kernel callbacks (process,     ►─► call-stack spoofing; routing through
thread, image, registry)           legitimate trigger chains instead of
                                   direct invocation

ETW telemetry (Threat-         ◄─► EtwEventWrite patching; provider
Intelligence and others)           teardown via NtTraceControl

AMSI scanning (amsi.dll)       ◄─► AmsiScanBuffer patching; hardware-
                                   breakpoint redirection; loading a
                                   clean amsi.dll copy
```

알아둘 점:

- EDR은 블랙박스가 아닙니다. 사용자 모드 DLL과 공급자를 IDA나 Ghidra에 로드해 다른 바이너리처럼 분석할 수 있으며, rea는 호스트 측 복사본의 정적 구조 분석을 도울 수 있습니다.
- 대응 기법 유형은 조합해야 합니다. 각 영역에 맞는 대응이 필요하고 순서도 중요합니다. 훅을 제거하기 전에 텔레메트리를 중단하면 훅 제거 경고가 먼저 발생하는 일을 피할 수 있습니다.
- 최신 EDR에서는 ETW와 커널 콜백이 핵심 대응 영역입니다. 사용자 모드 훅 제거만으로 대응하는 방식은 오래됐습니다.

## 작업 흐름

**1단계: 실습 호스트의 방어 기능을 확인합니다.**

```powershell
Get-Service | Where-Object {$_.Name -match 'CSAgent|SentinelAgent|elasticendpoint|esets|ekrn|MsMpEng|wdsvc|cyserver|sysmon|aswbidsagent'}
fltmc filters
```

커널 콜백을 열거하려면 커널 디버깅 도구(windbg)나 드라이버 검사 도구가 필요합니다. 관찰할 수 있는 모든 콜백 유형을 기록합니다. 이 목록이 기준 자료입니다.

**2단계: 사용자 모드 훅을 조사합니다.** EDR의 주입된 DLL이 로드된 프로세스에서 메모리상의 `ntdll.dll` `.text` 섹션을 덤프하고, 디스크의 `C:\Windows\System32\ntdll.dll`과 비교한 뒤, 차이가 있는 모든 위치를 훅 위치로 취급합니다. `pe-sieve64.exe /pid <pid> /shellc 3 /modules 3 /dir hooks_dump`로 조사를 자동화할 수 있습니다. 덤프가 결과물이며, 보고서에는 훅 오프셋을 명시합니다.

**3단계: 평가할 대응 기법 조합을 선택합니다.**

| 텔레메트리 영역 | 테스트할 대응 기법 유형 |
|---|---|
| ntdll 인라인 훅 | 동적 SSN 확인을 사용하는 간접 시스템 호출 |
| ETW-TI 공급자 | EtwEventWrite 선두 부분 패치 |
| AMSI (PowerShell, .NET) | AmsiScanBuffer 패치 또는 HWBP 리디렉션 |
| 커널 콜백 | 정상 가젯을 통한 호출 스택 스푸핑 |
| Sysmon ProcessCreate | PPID 스푸핑과 파일에 매핑되지 않은 메모리 |

**4단계: 테스트 하네스에 구현합니다.** 각 기법 유형의 참조 구현은 공개되어 있습니다. 시스템 호출 스텁 생성에는 SysWhispers3, 동적 SSN 확인에는 Hell's Gate와 Halo's Gate 설명 자료, 절전 중 메모리 난독화에는 Ekko를 참조할 수 있습니다. 사용한 자료를 정확히 인용하고, 검증하지 않은 코드를 실습 호스트에 붙여 넣지 않습니다.

**5단계: 격리된 실습 환경에서 검증합니다.** 격리된 VM에 대상 EDR 평가판(기본 기준은 Defender)과 Sysmon을 설치하고 하네스를 실행한 뒤, 경고가 발생한 모든 출처를 기록합니다. 대상은 AMSI, ETW-TI, Sysmon 이벤트 1/7/8/10, EDR 콘솔입니다. 탐지되지 않은 결과도 결과입니다. 기법을 탐지한 텔레메트리도 보고서에 포함합니다.

**6단계: 평가서를 작성합니다.** 관찰된 모든 탐지를 MITRE ATT&CK(T1562.001, T1562.006, T1055, T1027)에 매핑하고 탐지 공백 목록을 점검 책임자에게 전달합니다.

## 도구

| 도구 | 용도 | 설치 |
|---|---|---|
| pe-sieve | 메모리상의 훅과 주입 조사 | github.com/hasherezade/pe-sieve |
| SysWhispers3 | 시스템 호출 스텁 생성 | git clone 후 python 사용 |
| API Monitor | 동적 API 관찰 | 수동 다운로드 |
| windbg 및 IDA 또는 Ghidra | EDR DLL과 드라이버의 정적 분석 | 수동 설치 |
| Sysmon | 실습 환경 텔레메트리의 기준 | 공식 다운로드 |

단계를 수행할 수 있다고 약속하기 전에 실습 환경에서 도구 사용 가능 여부를 확인하고, 확인되지 않은 출처에서 임의로 다운로드하는 대신 부족한 도구를 보고합니다.

## 완료 자체 점검

- [ ] 실습 환경에서 실행한 모든 기법에 대해 텔레메트리 출처를 명시하고, 경보가 발생했는지 여부를 기록했습니다.
- [ ] 보고서에는 자리표시자만 있으며, 실제 호스트 이름이나 IP 주소는 없습니다.
- [ ] 승인된 실습용 가상 머신 밖에서는 아무것도 실행하지 않았습니다.
