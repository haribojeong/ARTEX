> 이 문서는 [docs/traffic-socks5.md](../traffic-socks5.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# 선택적으로 활성화하는 SOCKS5 인바운드 프록시 및 원시 TCP 기록 (P4.1a)

ARTEX는 `traffic/`에 선택적으로 활성화할 수 있는 **RFC 1928 SOCKS5 `CONNECT`** 인바운드 리스너를 제공합니다. 이 리스너는 원시 TCP 연결을 HTTP 트래픽과 별도로 기록합니다.

## 선택적 설정 (기본값: 꺼짐)

| 환경 변수 | 기본값 | 동작 |
|---|---|---|
| `ARTEX_SOCKS5_ENABLED` | 설정되지 않음(꺼짐) | `1` / `true` / `on` / `yes`로 설정하면 `127.0.0.1:1080`(루프백)에서 SOCKS5 리스너를 시작합니다. `0` / `false` / `off` / `no`를 명시하면 `ARTEX_SOCKS5_ADDR`가 설정되어 있어도 리스너를 끕니다. |
| `ARTEX_SOCKS5_ADDR` | `127.0.0.1:1080` | TCP 바인드 주소를 명시합니다. 비어 있지 않은 값으로 설정하면 `ARTEX_SOCKS5_ENABLED`를 명시적으로 false로 설정하지 않은 한 리스너도 활성화됩니다. |

- **플래그가 꺼진 경우**: SOCKS5 리스너를 시작하지 않으며, HTTP MITM 기록 프록시는 바이트 단위까지 동일하게 유지됩니다.
- **트래픽 기록기 필요**: 서버는 트래픽 기록기가 활성화된 경우에만 SOCKS5 리스너를 시작합니다(`server/manager.go`의 트래픽 프록시 블록 내부). 트래픽 캡처가 비활성화되어 있으면 `ARTEX_SOCKS5_ENABLED` / `ARTEX_SOCKS5_ADDR`를 설정해도 리스너가 열리지 않습니다.
- **에이전트 설정 유지**: 워커와 도구의 `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY`는 기존 HTTP 프록시를 계속 가리킵니다. ARTEX가 에이전트를 몰래 SOCKS5로 전환하지는 않습니다.
- **루프백 클라이언트만 허용**: RFC 1929 사용자 이름/비밀번호(`0x02`) 방식은 자격 증명을 검증하지 않습니다(사용자 이름에는 속도 조절 표식 `artex-pace`만 담깁니다). 따라서 인증 없음(`0x00`)과 동일하게 루프백 클라이언트에만 제공됩니다. 다른 주소에서 연결한 클라이언트는 어떤 방식을 제시하든 `0xFF`(*허용 가능한 방식 없음*)로 거부됩니다. 따라서 `ARTEX_SOCKS5_ADDR`를 루프백이 아닌 주소에 바인드해도 열린 프록시가 노출되지 않으며, 원격 클라이언트를 전혀 받아들이지 않을 뿐입니다. 허용된 모든 연결에는 대상 게이트와 외부 송신(egress) 조절기가 계속 적용됩니다.

## 프로토콜 범위 (P4.1a)

- **명령**: 기본적으로 `CONNECT`(`0x01`)를 지원합니다. `BIND`(`0x02`)와 알 수 없는 명령에는 RFC 1928 응답 `0x07`(*지원하지 않는 명령*)을 반환합니다. `UDP ASSOCIATE`(`0x03`)도 `ARTEX_SOCKS5_UDP_ENABLED=1`이 설정되지 않은 한 `0x07`을 반환합니다([docs/traffic-socks5-udp.md](traffic-socks5-udp.md) 참조).
- **주소 형식**: IPv4(`0x01`), 도메인 이름(`0x03`), IPv6(`0x04`)를 지원합니다. 알 수 없는 주소 유형에는 `0x08`(*지원하지 않는 주소 유형*)을 반환합니다.
- **인증**:
  - 루프백 피어(`net.IP.IsLoopback()`)는 **인증 없음**(`0x00`) 방식으로 연결할 수 있습니다. `0x00`만 제시하는 비루프백 피어는 `0x05 0xFF`로 거부됩니다.
  - **사용자 이름/비밀번호**(`0x02`, RFC 1929) 방식은 자격 증명을 요구하지 않고 허용됩니다. 클라이언트가 사용자 이름에 속도 조절 표식(`artex-pace`, `egress.PaceUser`)을 전달할 수 있도록 하기 위해서입니다.
- **중계**: 양방향으로 동시에 중계하며, 각 방향에서 EOF가 발생하면 `CloseWrite`로 해당 방향의 쓰기를 종료합니다.

## 연결 전에 적용하는 정책

리스너는 외부 TCP 소켓을 열기 전에 HTTP 경로와 동일한 제어를 적용합니다.

1. **외부 송신(egress) 조절기(`egress.Do(egress.Current(), ...)`)**: 활성 노이즈 프로필을 적용합니다(`off`는 지연 없이 통과시킵니다). 슬롯이나 토큰을 기다리는 시간이 `PaceTimeout`을 넘으면 연결 전에 SOCKS5 응답 `0x02`(*규칙에 따라 연결 허용 안 됨*)로 거부합니다.
2. **대상 게이트(`intercept.Interceptor.DialSOCKS5` / `intercept.PinnedDialer`)**: 전역 자산 차단 규칙을 새 DNS 조회 전후에 적용하고, 활성화된 `intercept.TargetScope`의 고정 대상과 예외를 적용합니다. 검증된 주소에만 연결합니다. 차단된 대상에는 연결 전에 `0x02`를 반환하고, DNS 조회에 실패하면 `0x04`(*호스트에 도달할 수 없음*)를 반환합니다.

## 원시 TCP 저장 (SQLite)

중계가 완료된 각 연결은 SQLite 트래픽 인덱스의 `raw_tcp_streams` 테이블에 한 행으로 기록됩니다(`traffic/traffic.go`, `indexSchema` — PostgreSQL 마이그레이션은 없습니다).

- 열: `id`(`tcp-<ms>-<seq>`), `protocol`(`'tcp'`), `host`, `port`, `started_at`, `ended_at`, `duration_ms`, `c2s_bytes`, `s2c_bytes`, `truncated`, `c2s_preview`, `c2s_blob`, `s2c_preview`, `s2c_blob`.
- **HTTP 교환 행 없음**: 원시 TCP 스트림은 `exchanges`에 행을 삽입하지 않습니다.
- **미리보기와 blob 분리 저장**:
  - 방향별 페이로드가 `PreviewBytes`(기본값 `8 KiB`) 이하이면 `c2s_preview` / `s2c_preview`에 인라인으로 저장됩니다.
  - `PreviewBytes`를 초과하면 앞부분 `PreviewBytes`는 인라인으로 유지하고, 캡처한 바이트(`MaxBytesPerDir` 이하)는 `_blobs/sha256/`에 원자적으로(임시 파일 + 이름 변경) 분리 저장합니다. 참조는 스트림의 `tcp-*` ID로 `blob_refs`에 등록합니다.
  - `MaxBytesPerDir`를 초과하면 `truncated = 1`로 설정하지만, 중계한 전체 `c2s_bytes` / `s2c_bytes`는 계속 정확히 집계합니다.

## 운영 한도

| 매개변수 | 기본값 |
|---|---|
| `MaxConcurrent` | 활성 스트림 `64`개(초과 연결에는 `0x01` 반환) |
| `MaxBytesPerDir` | 방향별 캡처 한도 `4 MiB` |
| `PreviewBytes` | 방향별 인라인 미리보기 `8 KiB` |
| `IdleTimeout` | 방향별 읽기/쓰기 기한 `2m` |
| `HandshakeTimeout` | 인사, 인증, `CONNECT` 요청에 `10s` |
| `DialTimeout` | 외부 TCP 연결 제한 시간 `30s` |
| `PaceTimeout` | 외부 송신(egress) 조절기 대기 한도 `30s` |

`Traffic`을 닫으면 새 SOCKS5 연결을 받지 않고 활성 소켓을 닫습니다. 모든 핸들러 고루틴이 종료될 때까지 기다린 뒤 SQLite를 닫습니다.
