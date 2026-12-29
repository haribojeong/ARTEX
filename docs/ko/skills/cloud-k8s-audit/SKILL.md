---
name: cloud-k8s-audit
description: "Kubernetes, 컨테이너 또는 클라우드 계정의 허가된 설정 점검 작업일 때 이 스킬을 사용합니다. RBAC와 최소 권한, Secrets·ConfigMaps·API 서버의 노출, 포드와 컨테이너의 보안 상태(capabilities, hostPath, 마운트된 소켓, seccomp, AppArmor), 네트워크 정책, 클라우드 메타데이터 서비스 설정(IMDSv1 또는 IMDSv2)을 점검합니다."
---

> 이 문서는 [skills/cloud-k8s-audit/SKILL.md](../../../../skills/cloud-k8s-audit/SKILL.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# Kubernetes, 컨테이너 및 클라우드 설정 점검

이 스킬은 클러스터와 그 워크로드, 주변 클라우드 계정의 설정을 검토합니다. 설정을 읽고 최소 권한 원칙과 비교합니다. 점검에 명시된 대상에 사용합니다. 자격 증명을 제공받은 클러스터, 운영자가 제공한 매니페스트나 내보낸 데이터, 또는 범위에 포함된 노출된 컨트롤 플레인 엔드포인트가 대상입니다.

## 경계

- 읽기 전용으로 진행합니다. 어떤 것도 생성, 패치, 삭제, 확장·축소하거나 내부에서 명령을 실행하지 않습니다. 점검에 변경이 필요하다면(예: 테스트 포드), 먼저 운영자에게 요청하고 점검용으로 만든 네임스페이스를 사용합니다.
- 점검에서 제공한 ID만 사용합니다. 점검 중 발견한 토큰이나 키는 노출의 증거입니다. 발견 위치와 읽을 수 있는 주체를 기록하고 사용하지 않습니다.
- 비밀 값은 절대 출력하지 않습니다. 이름, 유형, 키 개수와 읽을 수 있는 주체만으로 충분합니다.
- 클라우드 계정, 클러스터, 각 테넌트 네임스페이스는 별개의 범위입니다. 각각을 읽기 전에 점검 범위에 포함되는지 확인합니다. 제공업체가 소유한 노드나 레지스트리는 대개 포함되지 않습니다.

## 도구

| 도구 | 용도 | 사용 가능한 곳 |
|---|---|---|
| curl, jq | Kubernetes API 및 내보낸 JSON | 두 이미지 모두 |
| python3 with PyYAML | YAML 매니페스트 | 패널 이미지에만 있음. 워커에서는 JSON을 요청합니다. |
| nuclei | 컨트롤 플레인 서비스의 알려진 노출 점검. `nuclei-scan` 참조 | 패널 이미지에만 있음 |
| kubectl, cloud CLIs, trivy, kube-bench | 같은 점검을 더 간단히 수행 | 기본 제공되지 않음. `command -v`로 확인합니다. |

`kubectl`이 없어도 API로 같은 내용을 확인할 수 있습니다. 토큰은 명령줄이 아닌 파일에 보관합니다. 검토 요청은 POST이지만 클러스터에 아무것도 저장하지 않습니다.

```sh
# "kubectl auth can-i --list -n default" for the current identity
curl -sS --cacert ca.crt -H @auth-header.txt -H 'Content-Type: application/json' \
  -d '{"apiVersion":"authorization.k8s.io/v1","kind":"SelfSubjectRulesReview","spec":{"namespace":"default"}}' \
  "$API/apis/authorization.k8s.io/v1/selfsubjectrulesreviews" | jq '.status'
```

`.status.incomplete`가 true라면 목록이 일부만 반환된 것입니다. `SelfSubjectAccessReview`(`kubectl auth can-i <verb> <resource>`)로 동작과 리소스를 하나씩 확인합니다.

## 단계별 점검 목록

### 1단계: 범위와 목록 파악

- [ ] 클러스터 버전, 제공업체, 범위에 포함된 네임스페이스, 점검에 사용하는 ID를 확인합니다.
- [ ] 각 답변의 출처를 확인합니다. 라이브 API, 매니페스트, Helm 값 또는 클라우드 내보내기 데이터가 출처일 수 있습니다. 매니페스트는 의도(intent)를, API는 실제 실행 상태를 보여 줍니다.

### 2단계: RBAC와 최소 권한

- [ ] 제공된 ID의 권한을 네임스페이스별, 클러스터 수준별로 확인합니다.
- [ ] `cluster-admin`에 대한 `ClusterRoleBinding`과 동작, 리소스 또는 API 그룹에 `*`가 있는 역할을 확인합니다.
- [ ] `system:anonymous`, `system:unauthenticated` 또는 `system:authenticated`에 대한 바인딩을 확인합니다. 기본 검색 및 버전 역할은 예상되는 항목이며, 그 외에는 근거가 필요합니다.
- [ ] 표시된 것보다 실제 권한이 더 큰 항목을 확인합니다. `escalate`, `bind`, `impersonate`, `pods`, `pods/exec`, `serviceaccounts/token`에 대한 생성 권한, `nodes/proxy` 접근 권한, 내용을 반환하는 `secrets`의 `list` 또는 `watch` 권한이 해당합니다.
- [ ] ServiceAccounts에서 `default` 사용, API를 호출하지 않는 포드에 켜진 채로 남아 있는 `automountServiceAccountToken`, 장기 유효 토큰 Secrets를 확인합니다.

### 3단계: Secrets, ConfigMaps 및 컨트롤 플레인

- [ ] 2단계의 RBAC 데이터로 Secrets를 읽을 수 있는 주체를 확인합니다. `kubectl get secrets`의 기본 표에는 이름, 유형, 키 개수가 표시됩니다. `-o yaml`, `-o json`, `custom-columns`는 값을 가져오므로 사용하지 않습니다. curl을 사용할 때는 메타데이터만 요청하고(`Accept: application/json;as=PartialObjectMetadataList;g=meta.k8s.io;v=v1`), `jq '.items[] | {name: .metadata.name, namespace: .metadata.namespace}'`처럼 명시적 허용 목록으로 필터링해 `metadata.annotations`(예: `kubectl.kubernetes.io/last-applied-configuration`)에 있는 비밀 값이 출력되지 않도록 합니다.
- [ ] ConfigMaps, 환경 변수, 어노테이션 또는 이미지 레이어에 보관된 자격 증명을 확인합니다. 객체와 키 이름을 보고합니다.
- [ ] 저장된 Secrets의 암호화와 감사 로깅을 확인합니다(API 서버 플래그 또는 제공업체 설정).
- [ ] API 서버에 접근할 필요가 없는 네트워크에서도 접근할 수 있는지, 인증정보 없이 `/version`과 상태 확인 엔드포인트 외에 무엇을 반환하는지 확인합니다.
- [ ] kubelet(10250 및 이전의 읽기 전용 10255), etcd(2379), 대시보드에 인증 없이 한 번 접근해 상태 코드와 응답의 첫 줄을 확인합니다.

### 4단계: 포드 및 컨테이너 보안 상태

- [ ] `privileged`, `allowPrivilegeEscalation`, `runAsNonRoot`, `readOnlyRootFilesystem`을 확인합니다.
- [ ] `capabilities`는 `drop: [ALL]`이 기대되는 설정이며, 추가한 항목마다 근거가 있어야 합니다. `SYS_ADMIN`, `NET_ADMIN`, `SYS_PTRACE`, `SYS_MODULE`은 면밀히 확인합니다.
- [ ] `hostPID`, `hostIPC`, `hostNetwork`, `hostPath` 볼륨을 확인합니다. 특히 쓰기 가능한 볼륨과 시스템 디렉터리를 확인합니다.
- [ ] 컨테이너 런타임 소켓(`docker.sock`, `containerd.sock`)이 포드에 마운트되어 있는지 확인합니다.
- [ ] seccomp 프로필은 `RuntimeDefault` 또는 `Localhost`인지 확인합니다. 프로필이 설정되지 않았다면 kubelet이 `seccompDefault`를 설정한 경우를 제외하고 제한이 없는 상태입니다. 적용 중인 AppArmor 또는 SELinux 프로필도 확인합니다.
- [ ] 네임스페이스별 Pod Security Admission 레이블(`pod-security.kubernetes.io/enforce`) 또는 이를 대체하는 정책 엔진과 예외를 확인합니다.
- [ ] 이미지가 다이제스트로 고정되어 있는지, 레지스트리가 정책상 허용되는지, CPU와 메모리 제한이 있는지 확인합니다.
- [ ] NetworkPolicy에서 네임스페이스별 기본 거부 정책과 이를 적용하는 CNI를 확인합니다.

### 5단계: 클라우드 메타데이터와 워크로드 ID

- [ ] AWS에서는 `HttpTokens`가 `required`(IMDSv2만 허용)인지, 컨테이너가 메타데이터 서비스에 접근하면 안 되는 곳에서 `HttpPutResponseHopLimit`이 1인지 확인합니다. 라이브 요청보다 인스턴스 또는 시작 템플릿 설정을 우선합니다.
- [ ] Azure와 Google Cloud는 요청 헤더를 요구하며 v1/v2 전환 설정이 없습니다. 서비스에 접근할 수 있는 주체와 연결된 ID를 확인합니다.
- [ ] 워크로드가 노드의 역할이 아닌 자체 ID(IRSA, EKS Pod Identity, Workload Identity)를 사용하는지, 노드 역할이 노드에 필요한 권한으로 제한되어 있는지 확인합니다.
- [ ] 점검에서 워크로드 내부의 라이브 확인을 허용한다면, 토큰 없이 `/latest/meta-data/`에 GET 요청을 한 번 보내는 것으로 충분합니다. 200은 IMDSv1이 허용된다는 뜻이고, 401은 거부된다는 뜻입니다. 자격 증명 경로는 절대 요청하지 않습니다.
- [ ] 제공된 내보내기 데이터에서 공개 버킷, 스냅샷, 레지스트리와 동작 또는 리소스에 와일드카드를 사용한 IAM 정책을 확인합니다.

## 보고 기준

- 정확한 설정을 인용합니다. 객체 종류, 네임스페이스, 이름, 필드 경로, 값, 읽은 시각을 포함합니다. 민감 정보를 가린 API 응답이나 매니페스트를 작업 디렉터리에 저장합니다.
- 벤치마크에서 벗어난 것은 구성에 관한 관찰 결과로 `record_fact`에 기록합니다. 어떤 신원이 어떤 경계를 넘어 어떤 리소스에 접근해 무엇을 얻는지 보여줄 수 있을 때만 발견 사항이 됩니다. 검토 API를 사용하면 권한을 행사하지 않고도 그 권한을 입증할 수 있습니다.
- 확인 범위를 명시합니다. 읽지 않은 네임스페이스, 일부만 확인한 규칙 목록, 제공업체가 숨기는 설정을 밝힙니다.
- 수정 방법을 설정으로 제시합니다. 더 좁은 역할, 설정할 필드, 추가할 정책을 명시합니다.

## 완료 전 자체 점검

- [ ] 보고한 모든 설정은 기본값으로 추정하지 않고 대상 또는 제공된 파일에서 읽었습니다.
- [ ] 메모, 사실 기록, 보고서에 비밀 값이 없습니다.
- [ ] 아무것도 생성하거나 변경하지 않았습니다. 운영자가 테스트 객체를 승인한 경우 해당 객체를 제거했습니다.

## 참고 자료

- Kubernetes 문서: RBAC 모범 사례, Pod 보안 표준, 보안 점검표.
- CIS Kubernetes 벤치마크, NSA 및 CISA Kubernetes 보안 강화 가이드.
