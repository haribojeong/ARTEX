> 이 문서는 [egress-guard/README.md](../../../egress-guard/README.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# egress-guard

ARTEX 컨테이너를 위한 DNS 기반 외부 송신(egress) 허용 목록입니다. 자산 탐색을 방해하지 않으면서 데이터가 임의의 호스트로 나가는 것을 막습니다. 예를 들어 악성 PoC가 키를 공격자에게 보내는 것을 차단합니다. 범위에 포함된 도메인의 하위 도메인은 DNS 조회로 주소가 확인되는 즉시 자동으로 허용됩니다.

선택해서 사용하는 기능이며 Linux에서만 지원합니다. 별도의 compose 파일을 사용하고 `NET_ADMIN`이 필요합니다. 호스트 방화벽을 수정하므로 활성화하기 전에 이 문서를 읽으세요.

## 작동 방식
1. ARTEX는 `172.31.250.1`(이 서비스의 dnsmasq)을 DNS 서버로 사용합니다. 다른 서버로 보내는 DNS 질의(dnsx, bbot, `dig @8.8.8.8`)는 모두 이곳으로 리디렉션됩니다.
2. `lists/base-domains.txt` 또는 `lists/scope-domains.txt`의 접미사와 일치하는 이름은 확인된 IP가 `artex_allow` ipset에 추가됩니다. 마지막 질의로부터 6시간이 지나면 만료됩니다.
3. `DOCKER-USER` 체인에서는 ARTEX 네트워크와 브리지 인터페이스(기본값은 `br-artex`, `ARTEX_GATEWAY`로 자동 검색하거나 `ARTEX_BRIDGE`로 재정의)에서 나가는 트래픽을 먼저 스푸핑 방지 차단 규칙(`DOCKER-USER`와 `INPUT`의 `! -s $ARTEX_SUBNET`) 및 강제 차단 ipset인 `artex_never`(루프백, 미지정 주소, 링크 로컬/IMDS, CGNAT, 클라우드 메타데이터 엔드포인트)와 대조합니다. 그다음 목적지가 `artex_allow` 또는 `lists/scope-cidrs.txt`에 있을 때만 허용합니다. 그 밖의 트래픽은 모두 커널 로그에 기록되며(`ARTEX-EGRESS-*`), `enforce` 모드에서는 거부됩니다.
4. 기본적으로 `dnsmasq`는 `stop-dns-rebind`를 활성화해 실행합니다. 따라서 허용된 도메인이 RFC1918/사설/루프백/링크 로컬 주소로 확인되어 `artex_allow`에 추가되는 일을 막습니다. 의도적으로 접근할 내부 대상에는 `lists/scope-cidrs.txt`를 사용하거나, 운영자가 신뢰하는 내부 도메인에만 `rebind-domain-ok`가 적용되도록 `EGRESS_REBIND_DOMAINS`를 쉼표로 구분해 설정합니다. `EGRESS_ALLOW_DNS_REBIND=1`을 설정하면 `stop-dns-rebind`가 비활성화됩니다. 권장하지 않으며, 이 경우에도 `artex_never`는 루프백, 링크 로컬, CGNAT, 클라우드 메타데이터를 차단합니다.

## 모드(`.env`의 `EGRESS_MODE`)
| 모드 | 효과 |
|---|---|
| `enforce` (**범위 목록에 항목이 있을 때 기본값**) | 허용 목록을 적용해 `scope-domains.txt` / `scope-cidrs.txt` / `base-domains.txt`에 없는 대상으로 나가는 트래픽을 차단합니다 |
| `monitor` (범위 목록이 비어 있을 때만 대체 모드) | **관찰만 합니다** — 눈에 띄는 경고를 기록하고 아무것도 차단하지 않습니다 |
| `off` | 방화벽 규칙을 적용하지 않고 DNS만 리디렉션합니다(눈에 띄는 경고를 기록합니다) |

**`lists/scope-domains.txt` 또는 `lists/scope-cidrs.txt`에 항목이 하나라도 있으면 `EGRESS_MODE=enforce`가 기본값입니다.** 범위 목록을 채운 뒤에는 `EGRESS_MODE`를 설정하지 않은 상태로 두거나 `EGRESS_MODE=enforce`를 명시적으로 설정하세요. `EGRESS_MODE=monitor`는 조정하는 동안에만 임시로 설정하세요. `enforce` 모드에서는 설정에 **실패하면 차단 상태를 유지합니다**. 허용 목록을 만들기 전에 모든 트래픽을 차단하는 규칙을 설치하므로, 설정에 실패하면 가드가 정상적으로 재시작할 때까지 ARTEX 컨테이너의 외부 연결이 끊깁니다(DNS 제외).

## 운영
- 새 점검 작업: `lists/scope-domains.txt`와 `lists/scope-cidrs.txt`를 수정하거나 생성한 뒤(「ARTEX에서 범위 목록 생성하기」 참조), `docker compose -f docker-compose.yml -f docker-compose.egress.yml restart egress-guard`를 실행합니다.
- 조정: `sudo egress-guard/report.sh`를 실행합니다(또는 `"48 hours ago"`를 전달합니다). 허용 목록 밖의 연결과 확인된 이름을 나열합니다.
- 차단 켜기: `.env`에서 `EGRESS_MODE=enforce`를 설정하고 서비스를 다시 올립니다.
- 서비스를 중지하면 규칙이 제거됩니다. dnsmasq만 자체적으로 종료되면 규칙은 유지됩니다(차단 상태 유지).

## ARTEX에서 범위 목록 생성하기
`export-scope.sh`는 목록을 직접 작성하는 대신 ARTEX 데이터베이스에서 `lists/scope-domains.txt`와 `lists/scope-cidrs.txt`를 생성합니다. 따라서 오버레이의 범위가 운영자가 승인한 범위와 달라지지 않습니다.

```bash
egress-guard/export-scope.sh            # every task that is not finished
egress-guard/export-scope.sh --tasks 12,15
docker compose -f docker-compose.yml -f docker-compose.egress.yml restart egress-guard
```

- **샌드박스 외부 송신(egress) 프록시와 같은 출처를 사용합니다.** 내보내기는 작업별 `artex-egress-proxy` 정책을 만드는 데 사용되는 범위 도출 절차를 실행합니다(`docs/SANDBOX.md` 참조). 여기에는 운영자가 승인한 작업 범위(`approved_by_operator = true`), 승인 시점에 확정된 회사 권한, 활성화된 운영자 작업 허용 규칙이 포함됩니다. 에이전트가 추가하거나, 자동으로 추가되거나, 확장된 행은 커버리지에만 사용되며 내보내지 않습니다.
- **모든 작업에 허용 목록 하나를 적용합니다.** 오버레이는 ARTEX 네트워크 전체를 필터링하므로 목록에는 내보낸 모든 작업의 항목이 합쳐집니다. 작업별 프록시처럼 작업을 구분할 수는 없습니다. `base-domains.txt`는 수정하지 않습니다.
- **실패하면 기존 목록을 유지합니다.** 전체 내보내기에 성공한 경우에만 목록을 교체합니다(데이터베이스 읽기, 모든 항목 분석, 출력 완료). 내보내기에 실패하거나 형식이 잘못되면 어느 파일도 변경하지 않습니다. 성공하면 각 파일을 차례로 이름 변경을 통해 교체합니다. 항목이 없는 내보내기는 `--allow-empty`를 지정하지 않으면 거부합니다. `EGRESS_MODE`를 설정하지 않았고 범위 목록이 비어 있으면 가드가 `monitor`로 전환되기 때문입니다. 목록을 생성할 때 `EGRESS_MODE=enforce`를 명시적으로 설정하세요.
- **실시간으로 반영되지 않습니다.** 가드는 시작할 때 목록을 읽습니다. 범위를 승인하거나 철회한 뒤, 또는 작업이 시작되거나 끝난 뒤에는 내보내기를 다시 실행하고 가드를 재시작하세요. `enforce` 모드에서 재시작하면 `artex_allow`를 비우고, `ARTEX_SUBNET`(및 `ARTEX_SUBNET6`)에서 시작된 활성 conntrack 흐름을 비운 뒤, 새 허용 목록을 즉시 적용합니다. 게시된 UI 포트 같은 외부에서 들어온 연결의 응답 방향 `ESTABLISHED,RELATED` 패킷만 조기에 반환됩니다. 컨테이너에서 시작된 흐름에는 ipset보다 앞서 적용되는 `ESTABLISHED,RELATED` 예외가 없습니다.
- **IPv4만 지원하며 DNS 리바인딩을 방지합니다.** IPv6 범위 항목은 보고하고 건너뜁니다(알려진 공백 참조). 기본적으로 `dnsmasq`는 `stop-dns-rebind`를 활성화해 실행되며, `ARTEX-EGRESS`는 `artex_allow`와 `artex_scope`보다 먼저 `artex_never`(루프백, 미지정 주소, 링크 로컬/IMDS, CGNAT, 클라우드 메타데이터)를 차단합니다. 의도적으로 접근할 내부 RFC1918 대상은 해당 CIDR을 `lists/scope-cidrs.txt`에 추가하거나 신뢰할 수 있는 내부 도메인 이름을 `EGRESS_REBIND_DOMAINS`에 나열하세요.
- 이 스크립트는 `docker compose exec -T artex /app/artex -export-egress-guard-scope`를 실행합니다. 다른 compose 호출이나 컨테이너 밖의 바이너리(`ARTEX_PG_DSN` 설정 필요)를 사용하려면 `--` 뒤에 다른 명령을 전달하세요. 이 명령은 서버와 같은 방식으로 데이터베이스를 열고 스키마와 마이그레이션을 적용하므로, 해당 바이너리는 실행 중인 서버와 버전이 같아야 합니다.

## 알려진 공백
- **IPv6에는 허용 목록 필터가 적용되지 않습니다.** 허용 목록은 IPv4만 지원합니다(ipset
  `hash:ip`/`hash:net`). ARTEX 네트워크를 IPv4 전용으로 유지하세요(`enable_ipv6`를 설정하지 마세요). `enforce`는 `ARTEX_SUBNET6`가 설정되지 않았을 때 ARTEX 브리지로 들어오는 IPv6 트래픽도 차단하며, 설정되었을 때는 `ARTEX_SUBNET6`와 브리지에서 발신지를 위조한 IPv6 트래픽을 차단합니다.
- **브리지 스푸핑 방지와 `rp_filter`.** `enforce` 모드에서 가드는 ARTEX 브리지 인터페이스를 찾습니다. 또는 `ARTEX_BRIDGE`를 사용하며, `ARTEX_GATEWAY`와 일치하는 브리지가 없으면 차단 상태로 실패합니다. 그리고 해당 브리지로 들어오는 패킷의 발신지가 `ARTEX_SUBNET` 밖이면 `DOCKER-USER`와 `INPUT` 모두에서 차단합니다. 심층 방어를 위해 호스트에서 엄격한 역방향 경로 필터링(`net.ipv4.conf.<bridge>.rp_filter=1`)을 활성화하는 것도 권장합니다.
- **호스트/게이트웨이로 향하는 트래픽은 필터를 우회합니다.** 컨테이너→게이트웨이 트래픽은 `DOCKER-USER`(`FORWARD`)가 아니라 호스트의 `INPUT` 체인을 통과하므로, 게이트웨이 IP에 바인딩된 프록시에 접근할 수 있습니다. 게이트웨이에서 포워드 프록시를 실행하지 마세요. 또는 `EGRESS_FILTER_GATEWAY=1`을 설정하면 `enforce`가 DNS를 제외하고 서브넷/브리지에서 게이트웨이로 향하는 모든 트래픽을 차단하는 `INPUT` 규칙을 추가합니다. 기본값은 꺼짐이며, 이 설정은 호스트의 `INPUT` 체인을 수정합니다.
- **비사설 IP 또는 명시적으로 허용한 리바인딩 도메인으로의 DNS 리바인딩.** `stop-dns-rebind`와 `artex_never`는 기본적으로 RFC1918/루프백/링크 로컬/CGNAT/클라우드 메타데이터로의 리바인딩을 차단합니다. 하지만 `EGRESS_REBIND_DOMAINS`에 명시적으로 나열된 도메인은 `artex_never`에 없는 RFC1918 주소로 해석될 수 있습니다. `EGRESS_ALLOW_DNS_REBIND=1`을 설정한 실행에서도 마찬가지입니다.
- 허용된 대상(GitHub gist, OAST 서버, 공격자가 제어하는 범위 내 호스트)을 통한 데이터 유출.
- DNS 쿼리에 숨긴 데이터(속도는 느리며 `logs/dnsmasq.log`에서 확인할 수 있습니다).
- CDN 공유 IP: 한 이름을 허용하면 같은 IP를 쓰는 다른 사이트에도 해당 IP가 허용됩니다.
