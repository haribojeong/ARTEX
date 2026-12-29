> 이 문서는 [deploy/helm/artex/README.md](../../../../../deploy/helm/artex/README.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# ARTEX Helm 차트

ARTEX 패널, PostgreSQL(또는 외부 데이터베이스), Kubernetes 샌드박스 백엔드
(`ARTEX_RUNNER_BACKEND=kubernetes`)를 사용하는 `artex-runner`를 배포합니다. 선택적으로 월드 모델
사이드카도 배포할 수 있습니다(`jepa.enabled`, `docs/jepa.md` 참조). 모든 에이전트 명령은 자체
외부 송신(egress) 프록시 파드 뒤에 있는 작업별 워커 파드에서 실행됩니다. 컨테이너 런타임 소켓은 마운트하지 않습니다.

## 요구 사항

- **Kubernetes 1.31 이상.** 어드미션 정책은 CEL `cidr()` 및 `quantity()` 라이브러리를 사용합니다.
  차트는 이전 버전에서 설치를 거부합니다.
- **`ipBlock` 규칙을 포함해 NetworkPolicy를 적용하는 CNI**(k3s 내장 컨트롤러,
  Calico, Cilium 등). 러너는 첫 명령을 실행하기 전에 각 작업의 정책이 적용되는지 확인합니다.
  정책이 적용되지 않으면 격리 없이 실행하는 대신 작업이 실패합니다.
- **Helm 3 또는 4.** CI는 Helm 4.3으로 차트를 검사합니다.
- **클러스터 범위의 ValidatingAdmissionPolicies와 해당 바인딩을 생성할 권한**
  (`sandbox.runtimeClassName`을 설정한 경우 RuntimeClasses를 조회할 권한도 필요).
  러너 자체에는 릴리스 네임스페이스에만 Role이 부여됩니다.
- **이 릴리스 전용 네임스페이스.** Pod Security는 `baseline` 또는 그보다 완화된 수준이어야
  합니다. 패널과 러너는 몇 가지 capability를 가진 root로 실행되며, 작업 파드는 `restricted`
  요건을 충족합니다. 작업 파드는 이 네임스페이스에서 실행되고, 어드미션 정책이 러너의 다른
  파드 접근을 막습니다.
- **Kubernetes 백엔드가 포함된 이미지.** 0.7.1 이하의 러너 이미지에는 이 백엔드가 없으므로
  기본 태그가 없습니다. `images.tag`를 설정하거나 이미지별 태그 또는 다이제스트를 설정하세요.
  0.7.2는 이 백엔드가 포함된 첫 릴리스이며, 네 가지 이미지가 GHCR에 있습니다. 이미지와 같은
  릴리스 또는 체크아웃에서 차트를 가져오세요. 차트의 어드미션 정책은 해당 버전의 러너가
  생성하는 객체만 허용합니다. 워커 파일 시스템 정책(`sandbox.landlock`)과 월드 모델 사이드카는
  0.7.2 이후에 추가되었습니다. 이를 포함한 릴리스가 나오기 전까지는 이 체크아웃의
  `Dockerfile`, `Dockerfile.runner`, `Dockerfile.worker`, `Dockerfile.egress-proxy` 및 사이드카용
  `Dockerfile.jepa`로 이미지를 빌드해 노드가 가져올 수 있는 레지스트리에 푸시하고,
  `images.<image>.repository`와 태그를 설정하세요.
- **작업 파드가 실행되는 노드의 Landlock.** 워커 파일 시스템 정책을 사용하려면 Linux 5.13 이상에서
  `CONFIG_SECURITY_LANDLOCK`이 활성화되어 있고 LSM 목록에 `landlock`이 있어야 합니다. 파일
  잘라내기는 Linux 6.2부터만 제한됩니다. 각 워커 파드는 자체 노드에서 RuntimeClass에 따라
  정책을 적용합니다(gVisor는 Landlock을 일부 지원합니다). 정책을 적용할 수 없는 곳에서는
  `sandbox.landlock: enforce`(기본값)가 stderr에 경고를 출력하고 각 명령을 제한 없이 실행하며,
  `required`는 종료 코드 126으로 명령 실행을 거부합니다. `off`는 모든 곳에서 정책을
  비활성화합니다. 러너의 상태 정보(`landlock_abi`)는 러너가 실행되는 노드만 설명합니다.
  `docs/LANDLOCK.md`를 참조하세요.
- **kubelet의 `podPidsLimit`.** 파드 API에는 PID 제한이 없으므로 워커의 포크 폭탄은 노드 설정으로만
  제한됩니다.
- **스토리지.** `persistence.sandbox.accessMode: ReadWriteOnce`를 사용하면 패널, 러너, 모든
  작업 파드가 한 노드에서 실행됩니다. `ReadWriteMany`(NFS, CephFS, EFS 등)를 사용하면
  작업 파드를 어느 노드에서든 실행할 수 있습니다. 러너는 각 작업 디렉터리의 소유자를 uid 10001로
  변경하므로 NFS에는 `no_root_squash`가 필요합니다.

## 1. Secret 생성

차트는 Secret을 생성하지 않습니다. 릴리스 네임스페이스에 다음 키를 가진 Secret을 생성하세요.

| 키 | |
|---|---|
| `POSTGRES_PASSWORD` | 내장 또는 외부 데이터베이스의 비밀번호입니다. 필수입니다. |
| `ARTEX_RUNNER_TOKEN` | 패널이 러너에 보내는 토큰입니다. 필수입니다. `$(` 또는 `${`를 포함하면 안 됩니다. |
| `ARTEX_JEPA_TOKEN` | 패널이 월드 모델 사이드카에 보내는 토큰입니다. 16자 이상이어야 하며 `$(` 또는 `${`를 포함하면 안 됩니다. `jepa.enabled`를 사용할 때 필수입니다. |
| `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `ARTEX_SECRET_KEY` | 선택 사항입니다. |

```sh
kubectl create namespace artex
umask 077
printf 'POSTGRES_PASSWORD=%s\nARTEX_RUNNER_TOKEN=%s\n' "$(openssl rand -hex 24)" "$(openssl rand -hex 32)" >artex.env
kubectl -n artex create secret generic artex-secrets --from-env-file=artex.env
rm artex.env
```

파드는 시작할 때 Secret을 읽습니다. Secret을 변경한 뒤에는 Deployment를 다시 시작하세요
(`kubectl -n artex rollout restart deployment`). 내장 PostgreSQL은 데이터베이스를 생성할 때만
`POSTGRES_PASSWORD`를 사용합니다. 키만 변경하면 패널이 데이터베이스에 접속할 수 없게 됩니다.
비밀번호를 변경하려면 먼저 데이터베이스에서 변경한 다음 Secret을 변경하고 패널을 다시 시작하세요.

```sh
NEWPW=$(openssl rand -hex 24)
printf "ALTER ROLE CURRENT_USER PASSWORD '%s';\n" "$NEWPW" |
  kubectl -n artex exec -i artex-postgres-0 -c postgres -- \
    sh -c 'psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"' &&
  printf '{"stringData":{"POSTGRES_PASSWORD":"%s"}}' "$NEWPW" |
  kubectl -n artex patch secret artex-secrets --type merge --patch-file /dev/stdin &&
  kubectl -n artex rollout restart deployment/artex-panel &&
  unset NEWPW
```

각 단계는 앞 단계가 성공한 경우에만 실행됩니다. 데이터베이스를 변경한 뒤 Secret 패치가
실패했다면 `NEWPW`에 새 비밀번호가 남아 있습니다. 패널이 다시 시작되기 전에 이 값으로
Secret을 패치하세요. 외부 데이터베이스를 사용한다면 첫 번째 명령 대신 해당 데이터베이스에서
역할의 비밀번호를 변경하세요.

## 2. 필수 값 확인

| 값 | 설명 |
|---|---|
| `images.tag` | 차트가 속한 ARTEX 릴리스(0.7.2 이상) 또는 이 체크아웃에서 직접 빌드한 이미지의 태그입니다. 다이제스트(`images.<image>.digest`)를 사용하면 정확한 이미지를 고정할 수 있습니다. |
| `existingSecret` | 1단계에서 만든 Secret입니다. |
| `sandbox.clusterCIDRs` | 클러스터의 파드, 서비스, 노드 CIDR입니다. IPv4와 IPv6를 모두 포함합니다. 어떤 작업 범위도 이 주소나 NAT64 형태의 주소에 접근할 수 없으며, 패널의 외부 송신(egress)에서도 제외됩니다. |
| `networkPolicy.apiServerCIDRs` | kubernetes Service IP와 API 서버 엔드포인트 주소입니다. 러너는 이 주소의 443 및 6443 포트에만 접근할 수 있으며, 어떤 작업 범위도 이 주소에 접근할 수 없습니다. |

각 CIDR은 네트워크 주소로 작성하세요(`10.42.0.5/16`이 아닌 `10.42.0.0/16`). 단일 주소는
`/32` 또는 `/128`로 작성하세요. 차트는 호스트 비트가 설정된 주소를 거부합니다. 각 목록에는
최대 8개 항목을 넣을 수 있습니다. 작은 범위를 여러 개 나열하는 대신 이를 포괄하는 범위를
사용하세요.

파드 CIDR(노드별로 할당되므로, 그 기반이 되는 클러스터 전체 범위를 나열):

```sh
kubectl get nodes -o jsonpath='{.items[*].spec.podCIDRs}'
```

서비스 CIDR: 1.33 이상에서는 `kubectl get servicecidrs`를 사용하고, 그 이전 버전에서는
API 서버의 `--service-cluster-ip-range`를 확인하세요. 노드 CIDR: `kubectl get nodes -o wide`의
`INTERNAL-IP` 열에 표시된 주소가 속한 서브넷입니다. 반드시 나열하세요. 빠뜨리면
`172.16.0.0/12` 같은 범위를 통해 모든 노드의 kubelet에 접근할 수 있습니다. 관리형
클러스터에서는 클라우드 제공업체의 클러스터 설명에 파드 및 서비스 범위가 표시됩니다.
파드에 노드 네트워크의 주소를 할당하는 CNI(EKS VPC CNI, 오버레이를 사용하지 않는 Azure CNI)를
사용한다면 VPC 또는 VNet 범위를 나열하세요.

API 서버 주소:

```sh
kubectl get svc kubernetes -n default -o jsonpath='{.spec.clusterIP}'
kubectl get endpointslices -n default -l kubernetes.io/service-name=kubernetes \
  -o jsonpath='{.items[*].endpoints[*].addresses[*]}'
```

kubernetes Service IP는 두 목록 중 하나에 포함되어야 합니다. 포함되지 않으면 러너가 이 IP를
외부 송신(egress) 프록시의 접근 불가 목록에 추가합니다. 그러면 이 목록이 차트에서 계산한
목록과 달라져 어드미션 정책이 모든 외부 송신(egress) 프록시 파드를 거부합니다.

k3s와 k3d 예시(파드 `10.42.0.0/16`, 서비스 `10.43.0.0/16`;
`172.18.0.0/16`은 여기서 k3d docker 네트워크인 노드 네트워크를 나타냅니다):

```yaml
images:
  tag: "0.7.2" # the release of the chart, or the tag of your own build
existingSecret: artex-secrets
sandbox:
  clusterCIDRs: ["10.42.0.0/16", "10.43.0.0/16", "172.18.0.0/16"]
networkPolicy:
  apiServerCIDRs: ["10.43.0.1/32", "172.18.0.2/32"]
```

`values.yaml`에는 그 밖의 모든 값이 설명되어 있습니다. 여기에는 `sandbox.landlock`(`enforce`,
`required` 또는 `off`), `sandbox.worker.cpuLimit`와 `memoryLimit`(기본적으로 워커당 CPU 2개와
2Gi이며, CPU 제한은 워커의 요청량인 100m 이상이어야 합니다. `500m`처럼 밀리코어로 쓰거나
`0.5`처럼 소수점 이하 최대 세 자리의 코어 수로 쓸 수 있습니다), `sandbox.runtimeClassName`,
`jepa`가 포함됩니다. `deploy/helm/test/values/`에 더 많은 예시가 있습니다.

<a id="optional-heavy-workers"></a>

### 선택 사항: 메모리 한도가 높은 워커

짧은 시간 동안 메모리 사용량이 급증하는 작업에는 더 높은 한도를 사용합니다. 예를 들어 다음 값을 설정하면 일반 워커는 128Mi를 요청하고 한도는 2Gi입니다. 메모리 한도가 높은 워커도 128Mi를 요청하지만 최대 6Gi까지 사용할 수 있습니다. 파드가 유휴 상태여도 요청량은 노드 배치 계산에 반영됩니다.

```yaml
sandbox:
  worker:
    memoryLimit: 2Gi
    heavyMemoryMiB: 6144
```

`heavyMemoryMiB`의 기본값은 0(꺼짐)입니다. 활성화하려면 512~32768MiB로 설정하고, `memoryLimit`은 128Mi 이상이면서 그보다 작은 정수 단위의 Mi 또는 Gi 값으로 설정해야 합니다. 스케줄러가 상주하는 메모리 한도가 높은 파드마다 더 많은 메모리를 반영해야 한다면 `sandbox.worker.heavyMemoryRequestMiB`를 별도로 늘립니다. 설정 범위는 128부터 메모리 한도가 높은 워커의 한도까지입니다. 차트는 두 값을 러너에 설정하며, 요청량과 한도가 정확히 일치하는 워커 파드에만 메모리 한도가 높은 워커의 레이블을 허용합니다. 차트와 러너를 함께 업그레이드합니다. 기존 파드는 교체될 때까지 기존 한도를 유지합니다. 요청량을 수용할 노드가 없으면 러너의 `sandbox.podReadyTimeout`이 만료될 때까지 파드가 Pending 상태로 남을 수 있습니다.

중지할 때 러너는 상태를 확인할 수 있는 유휴 상태의 메모리 한도가 높은 워커를 준비된 상태로 유지합니다. 명령이 아직 실행 중이거나 러너 재시작 후 결과를 알 수 없다면, 러너는 슬롯을 해제하기 전에 워커 파드를 제거합니다. 작업 공간 파일은 볼륨에 남습니다.

파드 생성 응답이 유실되면 러너는 파드를 식별하고 UID로 제거를 확인할 때까지 작업과 해당 네트워크 정책을 유지합니다. 목록이 비어 있다는 사실만으로 생성이 뒤늦게 완료될 가능성을 배제할 수는 없습니다. 요청이 끝내 반영되지 않았다면, 새 작업 수용을 중단하고 요청 처리가 끝났으며 작업 파드가 남아 있지 않은지 확인한 다음 러너를 재시작해 인벤토리를 조정합니다.

클라이언트는 [메모리 한도가 높은 프로필](../../../SANDBOX.md#worker-memory-profiles)을 명시적으로 요청해야 합니다. 러너의 한도만 활성화해도 작업이 대기열에 들어가지는 않습니다. 메모리 한도가 높은 작업의 스케줄링을 지원하는 패널만 `panel.env.ARTEX_HEAVY_TASK_CONCURRENCY`를 적용합니다. 해당 패널에서는 활성 상태인 메모리 한도가 높은 작업 수를 제한하려면 이 값을 `"1"`부터 `"100"`까지의 문자열로 설정합니다. 생략하거나 `"0"`으로 설정하면 추가 상한이 비활성화됩니다. 상주 파드, 프록시, 노드 서비스를 위한 메모리를 남겨 둡니다.

## 3. 설치

Helm은 러너의 Role과 Deployment를 만든 뒤 어드미션 정책을 생성합니다(이처럼 알지 못하는 종류의 리소스는 마지막에 설치합니다). 권한 부족 등의 이유로 어드미션 정책 생성이 실패하면 러너에 해당 정책이 없는 상태가 됩니다. 설치가 실패할 경우 롤백되도록 다음과 같이 설치합니다.

```sh
# Helm 4
helm install artex deploy/helm/artex -n artex -f my-values.yaml --rollback-on-failure --timeout 10m
# Helm 3
helm install artex deploy/helm/artex -n artex -f my-values.yaml --atomic --timeout 10m
```

`helm upgrade`에도 같은 플래그를 사용하고 차트와 이미지를 함께 업그레이드합니다. 이전 차트의 어드미션 정책이 새 러너의 파드를 거부할 수 있습니다. 러너는 시작할 때 발견한 작업 파드를 기존 이미지와 환경 그대로 인계받습니다. 실행 중인 작업을 새 이미지나 도달할 수 없는 대역으로 옮기려면 업그레이드 전에 작업을 중지하고 해당 객체를 삭제합니다(Uninstall의 `kubectl delete`). 콘솔을 열고 일회용 설정 토큰을 확인하는 방법은 릴리스 노트에 나와 있습니다.

업그레이드할 때마다 먼저 데이터베이스를 백업합니다(다음 절). 이 플래그는 Kubernetes 객체를 롤백하지만 데이터베이스는 롤백하지 않습니다. 패널은 시작할 때 스키마 마이그레이션을 적용하며, 마이그레이션은 이전 버전으로 되돌릴 수 없습니다. 이전 버전 패널은 자신이 제공하지 않는 마이그레이션이 적용된 데이터베이스에서는 시작을 거부합니다.

## 백업 및 복원

`scripts/backup.sh`와 `docs/OPS.md`의 복원 절차는 Docker Compose를 사용합니다. Kubernetes에서 번들 PostgreSQL을 사용한다면 해당 파드에서 데이터베이스를 덤프하고 패널에서 키를 복사합니다. 다음 블록은 Bash에서 실행합니다(`set -o pipefail`은 모든 `sh`에서 지원되지 않습니다).

```bash
(
  set -eo pipefail
  umask 077
  backup=artex-backup-$(date -u +%Y%m%dT%H%M%SZ)
  mkdir -m 700 "$backup"
  kubectl -n artex exec artex-postgres-0 -c postgres -- \
    sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' | gzip >"$backup/artex-db.sql.gz" ||
    { rm -rf "$backup"; exit 1; }
  kubectl -n artex exec deploy/artex-panel -c artex -- tar -C /app/keys -cf - . >"$backup/artex-keys.tar" ||
    { rm -rf "$backup"; exit 1; }
  echo "backup complete: $backup"
)
```

백업마다 소유자만 열 수 있는 새 디렉터리를 사용하므로 이전 백업을 덮어쓰지 않습니다. `mkdir -m 700`이 직접 권한을 설정하므로 상위 디렉터리의 기본 ACL을 통해 다른 사람이 백업을 열 수 없습니다. 오류가 처음 발생하면 블록이 중단되고 새 디렉터리를 제거합니다. 키가 없으면 세션 토큰을 검증하거나 저장된 비밀 정보를 복호화할 수 없습니다. 디렉터리에 덤프와 동일한 접근 제어를 적용합니다. 덤프는 생성 당시의 키로만 열 수 있으므로 블록이 실행되는 동안 키를 교체하지 않습니다(`docs/OPS.md`의 4절). `existingSecret`이 `ARTEX_SECRET_KEY`를 설정하면 패널은 `/app/keys/secret.key` 대신 그 값을 사용합니다. 백업마다 해당 값의 사본을 보관합니다. 외부 데이터베이스를 사용한다면 자체 도구로 덤프합니다.

마이그레이션이 적용된 업그레이드를 롤백하려면 먼저 이전 차트와 이미지로 돌아갑니다(`--rollback-on-failure` 또는 `--atomic`이 이미 처리한 경우가 아니라면 `helm rollback artex -n artex` 실행). 덤프를 복원할 때까지 이전 패널은 데이터베이스 사용을 거부합니다. 그런 다음 `backup`을 백업 시 출력된 디렉터리로 설정하고 아래의 마지막 블록을 실행합니다. 이 블록은 덤프를 검사하고 패널을 중지한 뒤 파드가 사라질 때까지 기다립니다. 이어서 비어 있는 데이터베이스에 단일 트랜잭션으로 덤프를 복원하고 패널을 다시 시작합니다. 오류가 처음 발생하면 중단하고 패널을 중지된 상태로 둡니다. 블록은 다시 실행할 수 있습니다.

백업 후 키를 교체했다면 동일한 `backup`을 사용해 다음 블록을 먼저 실행합니다. 패널은 시작할 때 저장된 모든 비밀 정보를 열 수 없는 키를 거부합니다. 이 블록은 아카이브에 `secret.key`가 있는지 확인하고, 패널의 Deployment에서 이미지, 키 클레임, 이미지 풀 시크릿, 배치 설정을 읽습니다. 그런 다음 패널을 중지하고 일회성 파드에서 해당 클레임으로 `secret.key`만 풉니다. 현재 `jwt.key`는 유지합니다. 백업의 `jwt.key`를 사용하면 키 교체 시 무효화한 세션이 다시 허용되기 때문입니다. `existingSecret`이 `ARTEX_SECRET_KEY`를 설정한다면 이 블록을 건너뛰고, 대신 백업과 함께 저장한 값을 해당 Secret에 다시 넣습니다. 그다음에만 패널을 시작하는 마지막 블록을 실행합니다.

```bash
(
  set -eo pipefail
  backup=artex-backup-YYYYMMDDTHHMMSSZ   # the directory the backup printed
  tar -xOf "$backup/artex-keys.tar" ./secret.key >/dev/null
  get() { kubectl -n artex get deployment artex-panel -o jsonpath="{.spec.template.spec.$1}"; }
  image=$(get 'containers[?(@.name=="artex")].image')
  claim=$(get 'volumes[?(@.name=="keys")].persistentVolumeClaim.claimName')
  pull=$(get imagePullSecrets)
  nodes=$(get nodeSelector)
  affinity=$(get affinity)
  tolerations=$(get tolerations)
  : "${image:?no panel image}" "${claim:?no keys claim}"
  kubectl -n artex scale deployment/artex-panel --replicas=0
  while :; do
    pods=$(kubectl -n artex get pods -o name \
      -l app.kubernetes.io/instance=artex,app.kubernetes.io/component=panel)
    [ -z "$pods" ] && break
    sleep 2
  done
  kubectl -n artex run artex-keys-restore --rm -i --quiet --restart=Never --image="$image" \
    --overrides='{"spec":{"imagePullSecrets":'"${pull:-null}"',"nodeSelector":'"${nodes:-null}"',
      "affinity":'"${affinity:-null}"',"tolerations":'"${tolerations:-null}"',
      "containers":[{"name":"artex-keys-restore","image":"'"$image"'","stdin":true,"stdinOnce":true,
      "command":["tar","-C","/app/keys","-xf","-","./secret.key"],"securityContext":{"runAsUser":0},
      "volumeMounts":[{"name":"keys","mountPath":"/app/keys"}]}],
      "volumes":[{"name":"keys","persistentVolumeClaim":{"claimName":"'"$claim"'"}}]}}' \
    <"$backup/artex-keys.tar"
)
```

```bash
(
  set -eo pipefail
  backup=artex-backup-YYYYMMDDTHHMMSSZ   # the directory the backup printed
  gzip -t "$backup/artex-db.sql.gz"
  kubectl -n artex scale deployment/artex-panel --replicas=0
  while :; do
    pods=$(kubectl -n artex get pods -o name \
      -l app.kubernetes.io/instance=artex,app.kubernetes.io/component=panel)
    [ -z "$pods" ] && break
    sleep 2
  done
  kubectl -n artex exec artex-postgres-0 -c postgres -- \
    sh -c 'dropdb --if-exists -U "$POSTGRES_USER" "$POSTGRES_DB" && createdb -U "$POSTGRES_USER" "$POSTGRES_DB"'
  gunzip -c "$backup/artex-db.sql.gz" | kubectl -n artex exec -i artex-postgres-0 -c postgres -- \
    sh -c 'psql -1 -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
  kubectl -n artex scale deployment/artex-panel --replicas=1
)
```

## 제거

Helm은 러너가 생성한 작업 객체를 추적하지 않습니다. 먼저 해당 객체를 삭제한 다음 릴리스를 제거합니다.

```sh
kubectl -n artex delete pods,services,networkpolicies -l artex.managed_by=artex-runner
helm uninstall artex -n artex
```

데이터, 키와 샌드박스 클레임, 월드 모델 체크포인트 클레임, PostgreSQL 클레임은 유지됩니다.
데이터를 제거하려면 수동으로 삭제합니다.

## 네트워크 격리

차트의 `tasks-default-deny` 정책(`artex` 릴리스에서는 `artex-tasks-default-deny`)은
`artex.managed_by=artex-runner` 레이블이 붙은 모든 Pod의 트래픽을 차단합니다. 러너는 각 작업의
Pod를 생성하기 전에 정책 두 개를 추가합니다. 워커는 3128과 1080 포트를 통해 자신의 프록시에만
접속할 수 있습니다. 프록시는 자신의 워커에서만 접속을 허용하며, 클러스터 DNS, 차단 범위를
제외한 IPv4 인터넷, 도달 불가 범위를 제외한 해당 작업의 범위 CIDR에 접속할 수 있습니다.
러너 자체는 `apiServerCIDRs`에만 접속할 수 있습니다. `networkPolicy.enabled: true`(기본값)이면
패널, PostgreSQL, 월드 모델 사이드카도 제한됩니다.

**CNI 적용 전의 시간차.** 새 Pod는 CNI가 해당 주소에 정책을 설정하기 전에 Ready 상태가
됩니다. k3s에서는 몇 초가 걸리며, 다른 CNI에서는 소요 시간이 다릅니다. 따라서 러너는 작업의
첫 명령을 실행하기 전에 허용 경로와 차단 경로를 모두 확인합니다(`sandbox/kube.go`의
`waitNetworkReady`). 정상적으로 동작하는 러너는 이 시간차 동안 명령을 실행하지 않습니다.
침해된 러너는 이 시간차 동안 새 Pod를 사용할 수 있습니다. 어떤 어드미션 정책도 이 시간차를
없앨 수 없습니다.

## 어드미션 정책의 적용 범위

이 정책은 러너의 서비스 계정으로 보낸 요청에 적용되며, `sandbox/kube.go`가 만드는 객체만
허용합니다.

- **작업 Pod**(`task-pods`): 워커와 프록시의 구성, 이름, 레이블, 어노테이션(워커의
  `artex.landlock` 값은 `enforce`, `required`, `off` 중 하나); 토큰과 서비스 링크가 없는
  작업 서비스 계정; 호스트 네임스페이스 없음; 설정된 이미지와 명령을 사용하는 컨테이너 하나,
  uid와 gid 10001, 읽기 전용 루트 파일 시스템, 모든 capability 제거, RuntimeDefault seccomp;
  Secret이나 다른 객체에서 가져오는 환경 변수 없음; 워커와 프록시의 환경 변수는 러너가 설정한
  값과 정확히 일치하고, `ARTEX_NEVER_CIDRS`는 차트가 계산한 목록과 일치함(프록시 주소와 범위
  값은 형식만 검사하고, 차단 규칙 `ARTEX_DENY_RULES`는 존재 여부만 검사함); 기본 종료 메시지
  경로; 호스트를 지정하지 않은 프록시의 tcpSocket 준비 상태 프로브 외에는 프로브나 훅 없음;
  CPU와 메모리는 한도 이내이며 다른 리소스는 없음(디바이스 플러그인 리소스 없음); DNS 설정;
  이미지 풀 Secret, 호스트 별칭, 소유자 참조, finalizer 없음; 노드 이름, 스케줄러, 우선순위
  클래스(`sandbox.globalDefaultPriorityClass` 제외), 리소스 클레임 없음; RuntimeClass
  (`task-pods-runtimeclass`) 또는 노드 이름 affinity를 통한 노드 선택만 허용; 볼륨은 샌드박스
  클레임의 해당 작업 하위 디렉터리(작업 공간 또는 외부 송신 로그)만 허용하고, 워커에서는
  백엔드의 메모리 emptyDirs(`/tmp`, 홈 디렉터리, Python 바이트코드 캐시 디렉터리 세 개)를
  각각 크기 제한과 함께 정확히 허용함.
- **모든 호출**(`task-objects`): 생성, 수정, 삭제, exec는 이름과 레이블을 기준으로 러너
  자신의 작업 Pod, 프록시 Service, 작업 정책에만 접근할 수 있습니다. 허용되는 유일한
  하위 리소스는 `pods/exec`입니다. 워커 컨테이너에 실행하거나, 프록시 Pod에서는
  `waitNetworkReady`의 네트워크 프로브 두 개만 실행할 수 있으며, stdin이나 TTY는
  사용할 수 없습니다. Attach, port-forward, proxy, 임시 컨테이너, eviction은 거부됩니다.
- **프록시 Service**(`task-services`): 3128과 1080 포트의 ClusterIP이며, 해당 작업의
  프록시 Pod만 정확히 선택합니다.
- **작업 정책**(`task-networkpolicies`): 두 가지 정책 형태만 허용하며, 비어 있는 peer 또는
  포트 목록은 허용하지 않습니다(빈 목록은 모든 것을 허용합니다). 프록시의 모든 주소 블록은
  도달 불가 범위를 각각 예외로 유지합니다. 여기에는 클러스터와 API 서버 CIDR, 미지정·루프백·
  링크 로컬 주소, 클라우드 메타데이터 주소, CGNAT 범위 `100.64.0.0/10`과 그 NAT64 및 6to4
  형태, `fd7a:115c:a1e0::/48`, 차단된 각 IPv4 범위의 NAT64 형태(`64:ff9b::/96`)가
  포함됩니다.

이 정책은 다음을 다루지 않습니다.

- 클러스터 관리자나 다른 컨트롤러 등 다른 자격으로 보낸 요청.
- 위에서 설명한 CNI 적용 전의 시간차와 설치 순서(`--rollback-on-failure`를 사용하세요).
  API 서버도 새 정책이나 변경된 정책을 잠시 지연된 뒤 적용합니다.
- 읽기 요청: 러너는 해당 네임스페이스의 Pod, Service, NetworkPolicy를 조회하고 목록을
  가져올 수 있습니다(Secret은 제외).
- 작업의 범위와 차단 규칙. 이 값은 작업마다 다르고 패널에서 오므로 프록시의 범위 변수는
  문자 구성만, 차단 규칙은 존재 여부만 검사합니다. 침해된 러너는 도달 불가 범위만 제외하면
  작업에 어떤 범위든 부여하고 차단 규칙을 없앨 수 있습니다. 클러스터 밖의 사설 범위
  (RFC 1918, 멀티캐스트, 예약 범위)는 도달 불가 범위가 아닙니다. 범위 설정으로 이를 열 수
  있고, 프록시 정책에서 인터넷 규칙의 예외 목록에 이를 넣지 않을 수도 있습니다. 그래도
  외부 송신(egress) 프록시는 작업의 범위에서 허용하지 않으면 이를 거부합니다.
- `64:ff9b::/96` 이외의 NAT64 접두사(`64:ff9b:1::/48`, 네트워크별 접두사), CGNAT의
  6to4 형태 이외의 6to4 형태(`2002::/16`), IPv4 매핑 IPv6 블록(`::ffff:0:0/96`).
  CEL `cidr()`는 이를 거부합니다. 매핑된 주소는 Pod에서 IPv4로 나가므로 IPv4 규칙이
  적용됩니다.
- 워커 파일 시스템 정책. 러너는 exec를 실행할 때마다 워커의 래퍼에 모드를 전달합니다.
  정책은 워커 컨테이너의 모든 명령과 어노테이션에 지정된 세 가지 모드 중 어느 것이든
  허용합니다. 따라서 침해된 러너는 `sandbox.landlock` 설정과 관계없이 정책 없이 명령을
  실행할 수 있습니다.
- 작업 Pod가 실행되는 노드. `ReadWriteOnce`를 사용할 때 러너는 작업 Pod를 이름으로
  자신의 노드에 고정합니다. 정책은 이 affinity의 형태만 검사하고 노드 이름은 검사하지
  않습니다. 따라서 침해된 러너는 작업 Pod가 해당 노드의 taint를 허용한다면 어느 노드에든
  배치할 수 있습니다.
- 리소스 사용량: 작업 Pod 수(네임스페이스에 ResourceQuota를 설정하세요), PID 수(kubelet),
  공유 샌드박스 볼륨의 공간.
- 이미지의 내용. 정책은 이미지 참조를 고정합니다. 내용을 고정하려면 다이제스트를
  고정하세요.

## 문제 해결

- **모든 작업이 `create proxy pod`에서 실패하고** 어드미션 메시지에 "외부 송신(egress) 프록시의 ARTEX_NEVER_CIDRS는 차트가 계산한 목록입니다"라고 표시되는 경우: Kubernetes Service IP가 `sandbox.clusterCIDRs`와 `networkPolicy.apiServerCIDRs` 범위 밖에 있습니다. 이를 `apiServerCIDRs`에 추가합니다.
- **모든 작업이 `create worker pod`에서 실패하고** 어드미션 메시지에 "작업 파드 어노테이션은 artex.task이고, 프록시에는 artex.scope_hash도 있습니다"라고 표시되는 경우: 러너가 워커의 파일 시스템 정책 어노테이션을 설정하지만, 이 기능보다 오래된 차트가 이를 거부합니다. 이미지와 함께 차트를 업그레이드합니다.
- **"네트워크 경로 ... 적용되지 않음"**: CNI가 NetworkPolicy를 적용하지 않거나 `sandbox.dns`가 클러스터 DNS 파드와 일치하지 않습니다. NodeLocal DNSCache와 다른 포트에서 실행되는 DNS는 지원하지 않습니다.
- **명령이 "샌드박스 워커가 파일 시스템 정책을 적용할 수 없습니다"라는 메시지와 함께 종료 코드 126으로 끝나거나** 래퍼가 "명령 실행을 거부합니다"라고 표시되는 경우: `sandbox.landlock`이 `required`로 설정되어 있지만 노드의 커널 또는 RuntimeClass가 Landlock을 적용할 수 없습니다. 적용할 수 있는 노드에서 작업 파드를 실행하거나 `enforce`를 사용합니다.
- **"워커 이미지의 artex-exec-wrap이 정책 플래그를 받지 않습니다"** 또는 **"워커 이미지에 artex-exec-wrap이 없습니다"**: 워커 이미지가 러너보다 오래된 버전입니다. 모든 이미지에 동일한 버전을 사용합니다.
- **Cilium: 러너가 API 서버에 연결할 수 없습니다.** `ipBlock` 규칙이 API 서버와 일치하지 않을 수 있습니다(`policy-cidr-match-mode`). CiliumNetworkPolicy의 `toEntities: kube-apiserver`로 연결을 허용합니다.

## 테스트

- `deploy/helm/test/check.sh`는 CI의 `helm` 작업에서 실행되며 클러스터가 필요하지 않습니다(helm, kubeconform, go만 필요합니다). 이 스크립트는 `helm lint`, Kubernetes 1.31부터 1.37까지의 렌더링 및 kubeconform 스키마 검사, 차트가 거부하는 입력값을 검사합니다. 또한 백엔드가 보내는 모든 요청(`sandbox/kube_chart_test.go`의 `TestKubeChartRequests`에 기록됨)과 침해된 러너가 보낼 수 있는 변형 요청에 대해 API 서버의 검증 어드미션 코드로 어드미션 정책을 평가합니다. Role이 백엔드의 API 호출을 허용하는지, 백엔드가 설정하는 필드가 알려진 목록에 있는지도 검사합니다. `sandbox/kube.go`의 변경 사항을 정책이 거부하거나 새 필드 또는 새 API 호출이 생기면, 차트에 해당 변경 사항을 반영할 때까지 이 검사에서 실패합니다.
- `ARTEX_E2E_K3D=1 deploy/helm/test/e2e-k3d.sh`는 이 체크아웃에서 패널, 러너, 워커, 외부 송신(egress) 프록시 이미지를 빌드하고 로컬 k3d 클러스터에 차트를 설치합니다. 그런 다음 러너를 통해 작업 하나를 실행하고(kubectl이 선택한 로컬 포트 사용) 실제 API 서버에서 어드미션 정책을 검사합니다. docker, k3d, kubectl, helm 3.10 이상, curl, jq가 필요하며 CI에서는 실행하지 않습니다.
- `ARTEX_SANDBOX_KUBE_E2E=1 go test ./sandbox/ -run TestKubeSandboxE2E`는 설치된 릴리스의 러너를 구동합니다. `ARTEX_E2E_HELM_RELEASE`를 설정하면 `helm upgrade`로 `sandbox.selinuxLevel`도 변경하고 작업 파드가 교체되는지 확인합니다(`-timeout 60m`을 전달하고 테스트 릴리스를 사용합니다. 패널과 러너는 매번 재시작됩니다). 파일 접근까지 검사하는 것은 SELinux가 강제 적용되는 노드에서만 가능합니다. 변수 목록은 `sandbox/kube_e2e_test.go`에 있습니다.
