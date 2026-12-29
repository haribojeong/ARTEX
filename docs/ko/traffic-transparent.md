> 이 문서는 [docs/traffic-transparent.md](../traffic-transparent.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# 선택적으로 활성화하는 Linux 투명 TCP 인바운드 및 원시 TCP 기록(P4.1b)

ARTEX는 `traffic/`에 **Linux 전용 IPv4 투명 TCP 인바운드 리스너**를 제공합니다. 기본적으로 꺼져 있으며, 활성화하면 `iptables` 또는 `nftables`의 `REDIRECT` 규칙으로 리디렉션된 연결을 받아들입니다. 각 소켓의 원래 IPv4 목적지를 `getsockopt(SOL_IP, SO_ORIGINAL_DST)`로 확인하고, 연결을 시도하기 전에 기존 대상 게이트와 외부 송신(egress) 관리 정책을 적용한 뒤, 연결을 SQLite의 `raw_tcp_streams`에 기록합니다.

## 선택적 설정(기본적으로 꺼짐)

| 환경 변수 | 기본값 | 동작 |
|---|---|---|
| `ARTEX_TRANSPARENT_TCP_ENABLED` | 설정 안 됨(꺼짐) | `1` / `true` / `on` / `yes`로 설정하면 `127.0.0.1:1081`(IPv4 루프백)에서 투명 TCP 리스너를 시작합니다. `0` / `false` / `off` / `no`를 명시하면 `ARTEX_TRANSPARENT_TCP_ADDR`가 설정되어 있어도 리스너를 끕니다. |
| `ARTEX_TRANSPARENT_TCP_ADDR` | `127.0.0.1:1081` | 명시적인 IPv4 TCP 바인드 주소입니다. 비어 있지 않은 값을 설정하면 `ARTEX_TRANSPARENT_TCP_ENABLED`를 명시적으로 false로 설정하지 않은 한 리스너도 활성화됩니다. `0.0.0.0:1081`은 다른 인터페이스에서 들어오는 트래픽을 리디렉션할 때(`PREROUTING`)만 사용하고, 호스트 방화벽으로 해당 포트를 보호합니다. |

- **플래그 꺼짐**: 투명 TCP 리스너를 시작하지 않고, 방화벽 규칙도 건드리지 않으며, HTTP MITM 프록시도 변경되지 않습니다.
- **트래픽 기록기 필요**: 서버는 트래픽 기록기가 활성화된 경우에만 투명 TCP 리스너를 시작합니다(`server/manager.go`의 트래픽 프록시 블록 내부). 트래픽 캡처가 비활성화되어 있다면 이 환경 변수를 설정해도 리스너가 열리지 않습니다.
- **Linux 전용**: Linux가 아닌 운영체제(`windows`, `darwin`)에서 플래그를 끈 상태로 두면 아무 동작도 하지 않습니다. 명시적으로 활성화하면 `ErrTransparentTCPNotLinux`를 로그에 남기고 리스너는 비활성화 상태로 둡니다.
- **IPv4 전용(IPv6 미지원)**: P4.1b는 IPv4 TCP 소켓에 대해서만 `SO_ORIGINAL_DST`(`SOL_IP`, `AF_INET`)로 원래 목적지를 확인합니다. IPv6(`IP6T_SO_ORIGINAL_DST`)는 **지원하지 않으며**, IPv6 바인드 주소와 IPv6 소켓은 거부합니다.
- **ARTEX는 방화벽을 건드리지 않음**: ARTEX는 `iptables`/`nftables` 규칙을 설치, 수정하거나 삭제하지 않습니다. Root 권한 또는 `CAP_NET_ADMIN`은 호스트 리디렉션 규칙을 설치하고 정리하는 운영자에게**만** 필요하며, ARTEX 자체를 실행하는 데는 필요하지 않습니다.

## 방화벽 규칙 및 정리(운영자 관리)

`iptables`와 `nftables` 중 **하나**를 선택합니다. ARTEX 자체의 외부 연결이 투명 리스너로 되돌아와 루프가 생기지 않도록, 로컬 `OUTPUT` 리디렉션 규칙에서 ARTEX를 실행하는 UID(예: `artex`)를 항상 제외합니다.

### 옵션 1: `iptables`(IPv4 로컬 `OUTPUT` REDIRECT)

한 번에 정리할 수 있도록 전용 체인에 설치합니다.

```bash
# Requires root or CAP_NET_ADMIN
sudo iptables -t nat -N ARTEX_TRANSPARENT
# Never redirect ARTEX's own outbound dials or loopback traffic
sudo iptables -t nat -A ARTEX_TRANSPARENT -m owner --uid-owner artex -j RETURN
sudo iptables -t nat -A ARTEX_TRANSPARENT -d 127.0.0.0/8 -j RETURN
# Example: redirect outbound TCP to lab target 198.51.100.0/24 into ARTEX on 127.0.0.1:1081
sudo iptables -t nat -A ARTEX_TRANSPARENT -p tcp -d 198.51.100.0/24 -j REDIRECT --to-ports 1081
sudo iptables -t nat -A OUTPUT -p tcp -j ARTEX_TRANSPARENT
```

정리(정확히 제거):

```bash
sudo iptables -t nat -D OUTPUT -p tcp -j ARTEX_TRANSPARENT
sudo iptables -t nat -F ARTEX_TRANSPARENT
sudo iptables -t nat -X ARTEX_TRANSPARENT
```

*(다른 인터페이스에서 트래픽이 들어오는 경우(예: 컨테이너 또는 라우팅된 VM)에는 `ARTEX_TRANSPARENT_TCP_ADDR=0.0.0.0:1081`로 바인드하고, `ARTEX_TRANSPARENT`를 `OUTPUT` 대신 `PREROUTING`에 연결하며, 리디렉션되지 않고 포트 1081로 직접 들어오는 패킷은 호스트 방화벽에서 차단합니다.)*

### 옵션 2: `nftables`(IPv4 로컬 `OUTPUT` REDIRECT)

명령 하나로 정리할 수 있도록 전용 테이블에 설치합니다.

```bash
# Requires root or CAP_NET_ADMIN
sudo nft -f - <<'NFT'
table ip artex_transparent {
  chain output {
    type nat hook output priority -100; policy accept;
    meta skuid "artex" return
    ip daddr 127.0.0.0/8 return
    ip daddr 198.51.100.0/24 tcp redirect to :1081
  }
}
NFT
```

정리(정확히 제거):

```bash
sudo nft delete table ip artex_transparent
```

## 정책 적용, 루프 방지 및 저장(P4.1a와 공유)

받아들인 모든 TCP 연결에 대해 다음을 수행합니다.

1. **원래 목적지 확인**: `HandshakeTimeout`(기본값 `10s`) 이내에 `getsockopt(SOL_IP, SO_ORIGINAL_DST)`를 읽고 `struct sockaddr_in`을 파싱합니다. 길이가 부족한 버퍼, IPv6를 포함한 `AF_INET` 이외의 주소 체계, 포트 `0`, `0.0.0.0`은 거부합니다. 연결을 시도하기 전에 **자기 자신으로의 리디렉션**(`SO_ORIGINAL_DST`가 리스너 자체의 주소/포트와 같은, 리디렉션되지 않은 직접 연결)도 거부합니다.
2. **외부 송신(egress) 관리 정책(`egress.Do(egress.Current(), ...)`)**: 연결을 시도하기 전에 활성 노이즈 프로필(`PaceTimeout`, 기본값 `30s`)을 적용합니다.
3. **대상 게이트(`intercept.Interceptor.DialSOCKS5` / `intercept.PinnedDialer`)**: 외부 소켓을 열기 전에 전역 자산 차단 규칙과 활성화된 `intercept.TargetScope`의 고정 대상 및 예외를 적용합니다. 투명 리스너는 확인된 목적지 IP만 알고 DNS 호스트 이름은 알지 못하므로, 호스트 이름 기반 차단 또는 허용 규칙은 일치할 수 없습니다. 적용되는 규칙은 IP 및 CIDR 규칙입니다. 거부된 연결은 외부 연결을 시도하거나 저장소에 행을 쓰지 않고 즉시 닫습니다.
4. **중계 및 한도**: P4.1a의 전이중 중계를 재사용합니다. 이 중계는 반쪽 닫기를 인식하며 `CloseWrite`를 사용합니다. 기본값도 재사용합니다(`MaxConcurrent=64`, `MaxBytesPerDir=4 MiB`, `PreviewBytes=8 KiB`, `IdleTimeout=2m`, `HandshakeTimeout=10s`, `DialTimeout=30s`, `PaceTimeout=30s`).
5. **SQLite 저장**: 완료된 연결마다 `raw_tcp_streams`에 행 하나를 기록합니다(`protocol='tcp'`, 임시 파일을 작성한 뒤 원자적으로 이름을 변경하는 `_blobs/sha256/` 스필 + `blob_refs`). HTTP `exchanges` 행은 **0개**이며 **PostgreSQL 마이그레이션도 없습니다**.

`Traffic`을 닫으면 새로운 투명 연결을 받지 않고, 활성 소켓을 닫은 뒤, 모든 핸들러 고루틴이 종료되기를 기다렸다가 SQLite를 닫습니다.
