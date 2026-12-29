> 이 문서는 [knowledge/README.md](../../../knowledge/README.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# 지식 팩

ARTEX 바이너리에 내장된 소규모 보안 분류 체계 팩으로, 버전이 관리됩니다. 플래너와 워커가 계획을 세우고 발견 사항과 사실을 기록할 때 참조할 수 있는 안정적인 식별자를 제공합니다.

- **attack**: MITRE ATT&CK Enterprise 기법(706개 항목).
- **wstg**: OWASP Web Security Testing Guide 테스트(133개 항목).
- **cwe**: MITRE Common Weakness Enumeration 약점(956개 항목).

각 항목에는 ID, 이름, 분류(전술, WSTG 범주 또는 CWE 추상화 수준), 빌드 스크립트에서 길이를 제한한 짧은 설명, 설명이 잘렸는지를 나타내는 `truncated` 플래그, 공식 URL이 포함됩니다.

## 출처와 라이선스

데이터 파일은 공식 출처에서 생성되며 각각의 라이선스를 따릅니다. 저장소의 AGPL-3.0 라이선스는 이 파일에 적용되지 않습니다.

| 출처 | 라이선스 | 출처 |
|---|---|---|
| attack | MITRE ATT&CK Terms of Use | https://github.com/mitre-attack/attack-stix-data |
| wstg | CC-BY-SA-4.0 | https://github.com/OWASP/wstg |
| cwe | MITRE CWE Terms of Use | https://cwe.mitre.org/data/csv/1000.csv |

출처 표시와 라이선스 전문은 [NOTICE](../../../knowledge/NOTICE)와 [licenses/](../../../knowledge/licenses/)를 참조하세요. WSTG 설명은 줄였지만 ID, 이름, 참조 정보는 그대로입니다.

## 파일

- `data/attack.json`, `data/wstg.json`, `data/cwe.json`: 내장되는 항목.
- `data/sources.json`: 각 파일의 출처 URL, 라이선스, 가져온 날짜, 출처 SHA-256, 항목 수.
- `licenses/`: 라이선스 전문.
- `../scripts/knowledge/build.py`: 생성 스크립트.

## 다시 빌드하기

```sh
python3 scripts/knowledge/build.py
```

이 스크립트는 공식 출처에서 파일을 다운로드하고, 세 JSON 파일과 `sources.json`을 다시 작성하며, 라이선스 파일을 갱신합니다. 생성된 데이터는 커밋되므로 바이너리는 실행 중 네트워크가 필요하지 않습니다. 커밋 전에 변경 내용을 검토하세요. 결과물은 새 팩 버전이 됩니다.

## 사용 방법

읽기 전용 `knowledge_lookup` 도구를 플래너와 워커가 사용할 수 있습니다. 이 도구는 `source`, `query`(`T1190`, `WSTG-ATHN-01`, `CWE-79` 같은 ID 또는 키워드), 선택 사항인 `limit`(기본값 5, 최댓값 20)을 받아 일치하는 항목을 반환합니다. 네트워크에 접속하지 않고 내장된 팩을 읽습니다.

## 포함하지 않는 것

- 학습용 말뭉치, 파인튜닝 데이터셋, RAG 데이터 덤프가 아닙니다.
- 익스플로잇 코드, 수집한 실습 환경 해설, 특정 업체의 자료는 없습니다.
- 수시로 갱신되는 피드(CISA KEV, NVD, OSV)를 넣는 곳이 아닙니다. 이런 피드는 매일 바뀌므로 커밋된 팩이 아니라 실행 시 가져오는 계층에서 다뤄야 합니다.
- 도구 출력에 맞게 설명 길이를 제한했습니다. 전문은 해당 항목의 URL을 여세요.
