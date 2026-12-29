> 이 문서는 [docs/traffic-socks5-udp.md](../traffic-socks5-udp.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# 선택적으로 활성화하는 SOCKS5 UDP ASSOCIATE 및 원시 UDP 기록 (P4.1c)

ARTEX는 선택적으로 활성화하는 SOCKS5 수신 리스너에 **RFC 1928 `UDP ASSOCIATE` (`0x03`)**를 추가합니다. **IPv4를 우선 지원**하며, 데이터그램마다 목적지 정책을 적용하고 전달된 데이터그램을 HTTP 트래픽과 별도로 SQLite에 기록합니다. 투명 UDP(`IP_RECVORIGDSTADDR`)는 이 범위에 포함되지 않으며 별도로 계획되어 있습니다(C2).

## 선택적 설정 (기본적으로 꺼짐)

| 환경 변수 | 기본값 | 동작 |
|---|---|---|
| `ARTEX_SOCKS5_UDP_ENABLED` | 설정되지 않음(꺼짐) | `1` / `true` / `on` / `yes`로 설정하면 SOCKS5 리스너에서 RFC 1928 `UDP ASSOCIATE`를 활성화합니다. `ARTEX_SOCKS5_ENABLED`를 명시적으로 `0`/`false`/`off`/`no`로 설정하지 않았다면 `ARTEX_SOCKS5_ADDR` 또는 `127.0.0.1:1080`에서 SOCKS5 리스너를 시작합니다. |
| `ARTEX_SOCKS5_ENABLED` | 설정되지 않음(꺼짐) | 명시적으로 `0` / `false` / `off` / `no`로 설정하면 `ARTEX_SOCKS5_UDP_ENABLED`가 설정되어 있어도 SOCKS5 리스너 전체(TCP와 UDP)를 비활성화합니다. |
| `ARTEX_SOCKS5_ADDR` | `127.0.0.1:1080` | SOCKS5 TCP 제어 리스너의 바인드 주소입니다. 각 연결의 IPv4 UDP 릴레이 소켓은 같은 로컬 IPv4 인터페이스의 임시 포트(`:0`)에 바인드합니다. |

- **플래그가 꺼져 있으면 리스너가 시작되지 않습니다**:
  - 모든 SOCKS5 플래그가 설정되지 않았거나 꺼져 있으면 SOCKS5 리스너와 UDP 릴레이 소켓을 시작하지 않습니다.
  - SOCKS5 TCP가 활성화되고 `ARTEX_SOCKS5_UDP_ENABLED`가 꺼져 있으면 `UDP ASSOCIATE` (`0x03`)를 RFC 1928 응답 `0x07`(*지원하지 않는 명령*)로 거부하며 UDP 소켓을 열지 않습니다.
- **트래픽 기록기가 필요합니다**: P4.1a 및 P4.1b와 마찬가지로, 서버는 트래픽 기록기가 활성화된 경우에만 SOCKS5 리스너를 시작합니다(`server/manager.go`의 트래픽 프록시 블록 내부).
- **루프백 클라이언트만 허용합니다**: [docs/traffic-socks5.md](traffic-socks5.md)에 설명된 대로, `UDP ASSOCIATE`를 요청하는 제어 연결은 제시하는 인증 방법과 관계없이 루프백 클라이언트에서 온 경우에만 수락합니다.

## 프로토콜 범위와 연결 수명

- **IPv4 우선**:
  - `UDP ASSOCIATE`는 IPv4(`0x01`)와 도메인(`0x03`) 요청을 수락합니다(RFC 1928 §4에 따른 `0.0.0.0:0` 포함). IPv6(`0x04`) `UDP ASSOCIATE` 요청에는 `0x08`(*지원하지 않는 주소 유형*)을 반환하며, 목적지가 IPv6인 UDP 데이터그램은 폐기합니다.
  - 각 클라이언트 UDP 데이터그램 헤더(`RSV=0x0000`, `FRAG=0x00`, `ATYP=0x01` IPv4 또는 IPv4로 확인된 `ATYP=0x03` 도메인)를 개별적으로 파싱합니다.
- **조각 재조립 없음**:
  - RFC 1928 §7에 따라 `FRAG != 0`인 데이터그램은 재조립하지 않고 폐기합니다.
  - 전달된 각 `FRAG == 0` 데이터그램과 각 업스트림 응답 데이터그램은 도착할 때마다 데이터그램 간 재조립 없이 기록합니다.
- **클라이언트 출발지 고정**:
  - 임시 릴레이 포트로 들어오는 클라이언트 UDP 데이터그램은 예상한 IPv4 클라이언트 주소에서 온 경우에만 수락합니다. 이 주소는 `UDP ASSOCIATE`에 제공된 `DST.ADDR`/`DST.PORT`이거나, 첫 번째 유효한 데이터그램에서 고정한 TCP 제어 연결의 피어 IP입니다.
  - 업스트림 응답 데이터그램은 해당 연결이 이전에 허용된 데이터그램을 전달했던 목적지(`ip:port`)에서 온 경우에만 수락합니다.
- **TCP 제어 연결에 종속됨**:
  - SOCKS5 TCP 제어 연결이 닫히면 두 UDP 소켓을 즉시 닫고 연결을 종료합니다.
  - `UDPIdleTimeout`, `UDPMaxDatagrams`, `UDPMaxBytes`를 초과하거나 `Traffic.Close()`를 호출해도 연결과 해당 TCP 제어 연결을 정상적으로 닫습니다.

## 데이터그램 목적지별 정책 적용

클라이언트에서 서버로 가는 **모든** UDP 데이터그램을 `(host, port)`로 전달하기 전에 다음을 수행합니다.

1. **대상 게이트(`intercept.Interceptor.ResolveUDP4` / `intercept.PinnedUDP4Resolver`)**: 전역 자산 차단 규칙(도메인, IP, CIDR)을 새로운 IPv4 DNS 조회 전후에 적용하고, 활성화된 `intercept.TargetScope`의 고정 대상과 예외도 적용한 뒤 검증된 IPv4 `*net.UDPAddr`를 반환합니다.
2. **외부 송신(egress) 조정기(`egress.Do(egress.Current(), ...)`)**: 전송 전에 활성 노이즈 프로필(`PaceTimeout`, 기본값 `30s`)을 적용합니다.
3. **실패 시 차단하여 폐기(묵시적 통과 없음)**: 대상 게이트가 목적지를 거부하거나, DNS/IPv4 확인에 실패하거나, 외부 송신(egress) 조정기가 거부한 데이터그램은 업스트림으로 바이트를 보내거나 전달된 데이터그램으로 기록하지 않고 **폐기**합니다. 같은 연결의 이후 허용된 데이터그램은 정상적으로 계속 처리합니다.

## 원시 UDP 저장 (SQLite)

전달된 데이터그램마다 SQLite 트래픽 인덱스의 `raw_udp_datagrams` 테이블에 행 하나를 기록합니다(`traffic/traffic.go`, `indexSchema` — PostgreSQL 마이그레이션 없음).

- 열: `id` (`udp-<ms>-<seq>`), `association_id` (`udpa-<ms>-<seq>`), `protocol` (`'udp'`), `host`, `port`, `direction` (`'c2s'` | `'s2c'`), `ts`(유닉스 밀리초), `size`, `preview`, `blob`.
- **HTTP 교환 행 없음**: 원시 UDP 데이터그램은 `exchanges`에 삽입되지 않습니다.
- **미리보기 및 원자적 블롭 분리 저장**:
  - `UDPPreviewBytes`(기본값 `8 KiB`) 이하인 페이로드는 `preview`에 인라인으로 보관합니다.
  - `UDPPreviewBytes`를 초과하는 페이로드는 앞부분의 `UDPPreviewBytes`를 인라인으로 보관하고, 데이터그램의 전체 페이로드를 `_blobs/sha256/`에 원자적으로 분리 저장합니다(임시 파일 생성 후 이름 변경). 참조는 데이터그램의 `udp-*` ID로 `blob_refs`에 등록합니다.

## 운영 제한

| 매개변수 | 기본값 |
|---|---|
| `MaxConcurrent` | 활성 TCP 스트림과 UDP 연결을 합쳐 `64`개 |
| `UDPMaxDatagrams` | 연결당 전달된 데이터그램(`c2s` + `s2c`) `1000`개 |
| `UDPMaxBytes` | 연결당 전달된 페이로드 바이트(`c2s` + `s2c`) `4 MiB` |
| `UDPPreviewBytes` | 블롭으로 분리 저장하기 전 데이터그램당 인라인 미리보기 `8 KiB` |
| `UDPIdleTimeout` | 연결당 비활성 시간 제한 `2m` |
| `HandshakeTimeout` | 인사, 인증, `UDP ASSOCIATE` 요청에 `10s` |
| `DialTimeout` | 데이터그램당 대상 게이트 / DNS 조회 시간 제한 `30s` |
| `PaceTimeout` | 데이터그램당 외부 송신(egress) 조정기 대기 시간 제한 `30s` |
