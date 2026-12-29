> 이 문서는 [docs/vedas-catalog.md](../vedas-catalog.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# 로컬 VEDAS 카탈로그 탐색

선택적으로 사용하는 운영자 CLI는 시그니처 출처를 나열하고, 파일 다이제스트를 검사하며, 일부 Nuclei 메타데이터를 읽습니다. 중복된 템플릿 ID는 별도 항목으로 유지하고 충돌을 표시합니다. 카탈로그는 일회성 명령으로 실행되며 ARTEX 서버를 시작하지 않습니다.

검토를 마친 VEDAS Git 리비전을 ARTEX 데이터 디렉터리, 작업 공간, 공식 템플릿 경로 밖에 스테이징합니다. 신뢰할 수 있는 로컬 VEDAS 체크아웃에서 새 스테이징 디렉터리와 검토를 마친 전체 커밋 SHA를 사용합니다.

```sh
revision=3a39c1dc807a3330fb3f2748fe734d0527304bc1
snapshot="$CATALOG_ROOT/$revision"
mkdir "$snapshot"
git -C "$VEDAS_CHECKOUT" archive "$revision" LICENSE NOTICE nuclei suricata |
  tar -x -C "$snapshot"
(
  cd "$snapshot"
  printf '%s\n' "$revision" > .revision
  find nuclei suricata -type f \( -name '*.yaml' -o -name '*.yml' -o -name '*.rules' \) -print |
    LC_ALL=C sort | xargs -r -d '\n' sha256sum > SHA256SUMS
)
artex -vedas-catalog-root "$CATALOG_ROOT" -vedas-revision "$revision" \
  -vedas-query CVE-2026 -vedas-limit 20
```

스테이징한 트리의 소유자는 운영자로 유지하고, 이를 탐색하는 프로세스에는 읽기 전용 권한만 부여합니다. 컨테이너에서는 별도의 일회성 실행에서 읽기 전용으로 바인드 마운트합니다. 장기 실행 패널과 워커의 마운트에는 포함하지 않습니다. 새 리비전을 선택하기 전에 새 디렉터리에 스테이징합니다. 롤백하려면 이전 리비전을 선택합니다. 각 스냅샷에 VEDAS의 MIT LICENSE와 NOTICE를 보존합니다. ARTEX에는 업스트림 시그니처가 포함되지 않습니다.

매니페스트에는 소문자 SHA-256 값과 상대 경로가 공백 두 칸으로 구분되고 경로순으로 정렬되어 나열됩니다. 매니페스트는 운영자가 준비한 다이제스트를 기준으로 스테이징된 바이트를 검증합니다. 출처 확인은 신뢰할 수 있는 로컬 체크아웃과 스테이징 절차에 달려 있습니다. 매니페스트 형식이 잘못되었거나 소스가 없거나 리비전이 호환되지 않으면 명령이 실패합니다. 읽을 수 없거나 형식이 잘못된 개별 파일은 검증 상태와 함께 보고됩니다. 반환된 `next_offset`을 동일한 쿼리 및 스냅샷과 함께 사용합니다. Suricata 레코드는 파일 수준 메타데이터입니다. 카탈로그 상태에는 다이제스트 검사와 메타데이터 파싱 결과가 기록됩니다. VEDAS는 생성된 콘텐츠에 논리적 테스트와 사람의 검토가 필요하다고 경고합니다.

격리된 워커에는 해당 작업 공간만 제공됩니다. ARTEX에는 워커가 강제 적용하는 템플릿별 승인 기록이 없으므로, 이 카탈로그에는 시그니처를 가져오거나 활성화하는 기능이 없습니다. 번들로 제공되는 공식 템플릿을 계속 사용하려면 카탈로그 플래그 없이 ARTEX를 평소처럼 실행합니다.

## 독립적인 MCP 서비스 연결

ARTEX는 기존 System MCP 설정을 통해 독립적으로 배포된 MCP 서버도 지원합니다. HTTP 전송 방식을 선택하고 서비스의 비공개 Streamable HTTP 엔드포인트를 입력합니다. 필요한 베어러 인증 헤더는 기존 비밀 정보 처리 방식으로 설정합니다. 패널이 사설 네트워크에서 서비스에 접근할 수 있고, 서비스가 패널의 Host 헤더를 허용하는지 확인합니다. 서비스 운영자의 인증 및 TLS 지침을 따릅니다.

기존 루프백 예외 `ARTEX_MCP_ALLOW_LOCAL=1`은 패널의 모든 MCP 연결에 영향을 주므로 신중하게 활성화해야 합니다. 일반적인 ARTEX 도구 승인, 작업 범위, 워커 격리는 계속 적용됩니다. 카탈로그 조회와 MCP 연결은 서로 독립적이며, 어느 쪽도 시그니처를 가져오거나 활성화하지 않습니다.
