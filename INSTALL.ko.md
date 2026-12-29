> 이 문서는 [INSTALL.md](INSTALL.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# ARTEX 설치

[영어](INSTALL.ko.md) · [인도네시아어](INSTALL.id.md) · [독일어](INSTALL.de.md) · [일본어](INSTALL.ja.md) · [러시아어](INSTALL.ru.md)

ARTEX는 직접 호스팅해서 사용합니다. 지원되는 설치 방법은 ARTEX와 PostgreSQL을 함께 시작하는 Docker Compose입니다. 탐색에는 LLM API 키가 필요하지만, 키가 없어도 콘솔은 시작되며 나중에 UI에서 추가할 수 있습니다.

| 방법 | 필요한 것 | 사용 시점 |
| --- | --- | --- |
| 원클릭 스크립트 | Compose v2가 있는 Docker 또는 Go 1.26과 Node 22 | 스크립트가 Docker와 로컬 빌드 중 하나를 선택하게 하고 싶을 때 |
| Docker Compose | Docker Engine 28+ 또는 Docker Desktop, Compose v2, buildx | 모든 단계를 확인하고 제어하고 싶을 때 |
| 미리 빌드된 바이너리 또는 소스 빌드 | Go 1.26, Node 22, 기존 PostgreSQL, 루트로 시작한 Linux | Docker를 실행할 수 없거나 단일 바이너리를 원할 때 |

<a id="requirements"></a>

## 요구 사항

- Compose v2 플러그인과 buildx 플러그인이 있는 Docker Engine이 필요합니다. Docker Desktop에는 둘 다 포함되어 있습니다.
  buildx가 없으면 체크아웃에서 빌드할 때 `failed to parse platform` 오류로 중단됩니다.
- API 소켓에 Unix 소켓으로 접근할 수 있으면 루트리스 Podman을 컨테이너 엔진으로 사용할 수 있습니다.
  러너는 컨테이너 안에서 항상 `/var/run/docker.sock`에 연결하며, Compose는 `ARTEX_DOCKER_SOCK`에 지정된
  호스트 측 소켓을 마운트합니다. `install.sh`와 `update.sh`는 루트리스 Podman 소켓을 확인하고
  (`podman info`) 검증한 뒤 `.env`에 기록합니다. 다른 엔진 경로를 사용한다면 `ARTEX_DOCKER_SOCK`을
  직접 설정하세요. 루트리스 Podman에서의 작업 네트워킹, cgroup 제한, 포트 게시, 워크스페이스 소유권은
  아직 검증되지 않았으므로(#799, #742의 후속 작업), 스크립트는 완전한 지원을 보장하는 대신 경고를 표시합니다.
- Compose 파일은 PostgreSQL 16을 시작합니다. 로컬 바이너리나 독립 실행형 컨테이너에는
  기존 데이터베이스가 필요합니다.
- 탐색에 사용할 Anthropic 또는 OpenAI 호환 API 키가 필요합니다. `.env`에서 설정하거나 나중에
  **System, LLM**에서 설정할 수 있습니다.
- 호스트에서 포트 8787(콘솔)과 8788(녹화 프록시)을 사용할 수 있어야 합니다.

<a id="option-1-one-click-script-recommended"></a>

## 옵션 1: 원클릭 스크립트, 권장

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
./install.sh
```

**1) all-Docker**를 선택하세요. 스크립트가 `.env`를 만들고 스택을 시작한 뒤 URL을 출력합니다. 지원되는 Linux 배포판에는 Docker도 설치할 수 있습니다.

<http://localhost:8787>을 여세요. 처음 방문하면 `/setup`에서 시작 시 출력된 일회용 설정 토큰을 요청합니다.

```bash
docker compose logs artex | grep "Setup token"
```

<a id="option-2-docker-compose-manual"></a>

## 옵션 2: Docker Compose 수동 설치

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
[ -f .env ] || cp .env.example .env   # set POSTGRES_PASSWORD, optionally an LLM key
# set ARTEX_RUNNER_TOKEN too: Compose refuses to start while it is empty
# (openssl rand -hex 32)
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
docker compose logs artex | grep "Setup token"
```

`.env.example`의 `ARTEX_RUNNER_TOKEN`은 의도적으로 비워 두었습니다. 패널과 러너가 공유하는 비밀 값이므로 설치할 때마다 고유한 값을 사용해야 합니다. 첫 번째 `docker compose` 명령을 실행하기 전에 `openssl rand -hex 32`의 출력값을 `ARTEX_RUNNER_TOKEN=` 뒤에 붙여 넣으세요. `cp`와 `openssl`이 없을 수 있는 PowerShell에서는 같은 두 단계를 다음과 같이 수행합니다.

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }   # keeps an existing .env
$b = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b)
-join ($b | ForEach-Object { $_.ToString('x2') })   # paste the output after ARTEX_RUNNER_TOKEN=
```

두 빌드 명령이 모두 필요합니다. `artex-worker`와 `artex-egress-proxy`는 러너가 작업마다 생성하는 빌드 전용 서비스이므로, 일반적인 `docker compose up -d --build`는 이들을 건너뜁니다. 그러면 첫 작업이 `No such image: artex-egress-proxy:local` 오류로 실패합니다(#900).

<http://localhost:8787>을 열어 설정 토큰을 붙여 넣은 다음 콘솔 비밀번호를 선택하세요.

스택을 확인합니다.

```bash
docker compose ps
docker compose port artex 8787
curl -sS http://127.0.0.1:8787/api/health
```

`/api/health`는 세션 없이 `{"ok":true}`를 반환합니다. `docker compose port`에는 `127.0.0.1:8787`이 표시되어야 합니다.

<a id="docker-desktop-on-windows-and-macos"></a>

### Windows와 macOS의 Docker Desktop

Docker Desktop은 호스트 바인드 마운트를 제공하는 방식 때문에 에이전트 격리 자체 테스트가 실패합니다. 따라서 `artex` 컨테이너가 `self-test failed`를 표시하며 반복해서 재시작될 수 있습니다. 이름 붙은 볼륨 파일을 추가로 적용하세요.

```bash
# From this checkout — the build-only sandbox images need an explicit build (#900):
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d
```

이후 명령(`logs`, `up -d artex`, `down`)에도 같은 `-f` 쌍을 사용하세요. Windows에서 `./install.sh`(Git Bash)는 `.env`에 `COMPOSE_FILE`을 설정해 오버레이를 직접 적용합니다. 이후의 `docker compose` 명령과 `./update.sh`도 이 설정을 사용합니다. `./keys`에 바인드 마운트 배포의 키가 이미 있다면 `COMPOSE_FILE`을 설정하지 않습니다. 아래 README 섹션의 설명대로 볼륨에 데이터를 먼저 넣은 다음 설정하세요. 저장소가 `/mnt/c` 아래에 있을 때 WSL2 내부의 Docker Engine에서도 같은 문제가 발생합니다. 오버레이를 사용하거나 체크아웃을 WSL2 기본 파일시스템으로 옮기세요. 기존 `keys`와 `data` 디렉터리를 이전하는 방법은 README의 [Windows와 macOS의 Docker Desktop](README.ko.md#docker-desktop-on-windows-and-macos) 섹션을 참고하세요.

<a id="access-from-another-machine"></a>

### 다른 컴퓨터에서 접속

콘솔은 기본적으로 `127.0.0.1`에 바인딩됩니다. ARTEX가 WSL에서 실행될 때 Windows에서 접속하거나, 원격 서버 또는 다른 호스트에서 접속하려면 루프백 바인딩을 유지하고 터널을 사용하세요.

```bash
ssh -L 8787:127.0.0.1:8787 user@server
```

그런 다음 자신의 컴퓨터에서 <http://localhost:8787>을 열거나, 의도적으로 외부에 노출하세요.

```bash
# .env
ARTEX_BIND_ADDR=0.0.0.0
```

```bash
docker compose up -d artex
```

방화벽이나 리버스 프록시 뒤에서만 노출하세요. 설정 토큰은 첫 실행 시 설정 권한을 보호하지만, 이후 콘솔을 보호하지는 않습니다.

## 다른 설치 방법

- 미리 빌드된 바이너리와 릴리스 아카이브: [설치](README.ko.md#installation)의 옵션 3과 5를 참고하세요.
- 소스에서 바이너리 빌드: 같은 섹션의 옵션 4를 참고하세요.
- 미리 빌드된 GHCR 이미지: `0.7.1` 이상 버전은 게시되어 있으며 익명으로 가져올 수 있습니다.
  [미리 빌드된 이미지로 Compose 스택 구성](README.ko.md#compose-stack-from-the-prebuilt-image)을 참고하세요.
- Kubernetes: [`deploy/helm/artex`](docs/ko/deploy/helm/artex/README.md)의 Helm 차트는 패널, PostgreSQL,
  Kubernetes 백엔드를 사용하는 샌드박스 러너를 실행합니다. 각 작업은 자체 pod들에서 실행되며,
  컨테이너 런타임 소켓은 마운트하지 않습니다. Kubernetes 1.31 이상, NetworkPolicy를 적용하는 CNI,
  0.7.2 이상 버전의 이미지가 필요합니다.

<a id="troubleshooting"></a>

## 문제 해결

### `required variable ARTEX_RUNNER_TOKEN is missing a value`

`.env`가 없거나 `ARTEX_RUNNER_TOKEN=` 줄에 값이 없으면 Compose는 빌드하거나 시작하기 전에 멈춥니다. `.env.example`에는 토큰이 들어 있지 않으며, 토큰은 `install.sh`와 `update.sh`만 생성합니다. 체크아웃 디렉터리에서 Compose를 실행하고, `.env`가 없으면 만든 뒤 [옵션 2](#option-2-docker-compose-manual)에 나온 대로 토큰을 설정합니다. Windows용 PowerShell 명령도 해당 절에 있습니다. 출력된 값 자체를 붙여 넣으세요. Compose는 `.env`에 적힌 명령을 실행하지 않으므로 `ARTEX_RUNNER_TOKEN=$(openssl rand -hex 32)` 같은 줄은 시작할 때 거부됩니다.

`.env`에 토큰이 있는데도 메시지가 계속 나오면 셸 자체에 빈 `ARTEX_RUNNER_TOKEN`이 설정된 것입니다. Compose는 `.env`보다 셸 값을 먼저 읽습니다. `unset ARTEX_RUNNER_TOKEN`으로 제거하거나 PowerShell에서는 `Remove-Item Env:ARTEX_RUNNER_TOKEN`을 사용합니다.

### `http://localhost:8787`이 응답하지 않습니다

1. `docker compose ps`에서 `postgres`와 `artex`가 재시작 중이 아니라 실행 중으로 표시되어야 합니다.
2. `docker compose port artex 8787`에 포트 매핑이 표시되어야 합니다. 아무것도 출력되지 않으면 다른 Compose 파일로 시작했거나 오버라이드에서 포트 설정을 제거한 것입니다.
3. Docker 호스트에서 `curl -sS http://127.0.0.1:8787/api/health`를 실행합니다. `{"ok":true}`가 반환되면 ARTEX는 실행 중이며, 네트워크나 브라우저에 문제가 있습니다.
4. 시작 로그를 확인합니다: `docker compose logs --tail=120 artex`. 설정 토큰은 공유하지 마세요.
5. 브라우저가 Docker 호스트와 다른 컴퓨터에 있다면 [다른 컴퓨터에서 접속](#access-from-another-machine)을 참조하세요.

### `artex` 컨테이너가 계속 재시작됩니다

로그에서 `self-test failed` 또는 `crash`를 찾습니다. Docker Desktop을 사용하거나 WSL2의 `/mnt/c`에서 Docker Engine을 사용한다면 [Desktop 오버레이](#docker-desktop-on-windows-and-macos)를 사용합니다. 네이티브 Linux에서는 `./data`, `./keys`, `./skills`가 Windows 또는 9p 마운트가 아닌, POSIX 소유권을 적용하는 파일 시스템에 있는지 확인합니다.

### SELinux가 `./data`, `./keys` 또는 `./skills` 접근을 거부합니다

SELinux가 강제 모드인 Fedora, RHEL, Rocky 또는 Alma에서는 바인드 마운트에 레이블이 필요합니다. 선택적으로 적용하는 오버레이를 함께 사용하세요. 이 오버레이는 `./data`와 `./keys`에 전용 `:Z` 레이블을 적용해 ARTEX 컨테이너만 키를 읽을 수 있게 하고, 샌드박스 워커도 읽는 `./skills`에는 공유 `:z` 레이블을 적용합니다.

```bash
docker compose -f docker-compose.yml -f docker-compose.selinux.yml up -d
```

`./data`나 `./keys`에 `:z`를 추가하지 마세요. 공유 레이블을 사용하면 호스트의 다른 컨테이너도 암호화 키를 읽을 수 있습니다. 같은 이유로 `./skills`에는 비밀 정보를 넣지 마세요. 공유 레이블을 사용하면 다른 컨테이너의 프로세스도 파일 권한이 허용하는 경우 `./skills`에 쓸 수 있습니다.

`./skills`의 파일에 샌드박스 워커가 읽을 수 없는 레이블이 붙을 수도 있습니다. 패널에서 만든 스킬(새 스킬 또는 기존 스킬의 새 파일)에는 패널 컨테이너의 전용 레이블이 붙을 수 있습니다. 호스트에서 `./skills`로 옮긴 파일은 이전 레이블을 유지합니다(`mv`와 `cp -a`는 레이블을 유지하며, 기존 파일 위에 복사해도 마찬가지입니다. 그곳에 새로 만들거나 복사한 파일에만 공유 레이블이 붙습니다). 컨테이너를 재시작해도 이 문제가 확실히 해결되지는 않습니다. Podman은 이미 레이블을 다시 지정한 볼륨을 건너뜁니다. 호스트에서 디렉터리 트리의 레이블을 다시 지정한 뒤(`-H`는 `./skills`가 심볼릭 링크일 때 링크를 따라갑니다), 파일에 `container_file_t:s0`가 표시되는지 확인합니다.

```bash
sudo chcon -R -H -t container_file_t -l s0 ./skills
ls -RZ ./skills/
```

### `docker buildx version`이 실패합니다

buildx 플러그인을 설치합니다.

- Debian/Ubuntu: `sudo apt-get install docker-buildx-plugin`
- Fedora: `sudo dnf install docker-buildx-plugin`
- Colima를 사용하는 macOS: `brew install docker-buildx`

### 로컬 빌드가 `agent isolation self-test failed`와 함께 중단됩니다

Docker 밖에서 시작한 바이너리(`./install.sh`의 옵션 2, `./start.sh`, `./artex`)는 권한이 없는 실행자(uid 10001)로 에이전트 프로세스를 실행합니다. 이 격리 상태를 확인할 수 없으면 시작 단계에서 실행을 차단합니다.

- `the server is not root` 또는 `the privilege drop is off`: ARTEX를 root로 시작합니다. 예: `sudo ./start.sh`.
- `the probe did not run through the Bash shim: exit status 126 ... Permission denied`: 키 디렉터리가 `artex` 바이너리가 있는 디렉터리이며, 서버가 이 디렉터리의 권한을 0700으로 설정했기 때문에 실행자가 바이너리를 실행할 수 없습니다. 이 체크아웃에서 만든 빌드는 기본적으로 바이너리 옆의 `keys/`를 사용합니다. 이전 빌드라면 기존 `jwt.key`와 `secret.key`를 `keys/`로 옮긴 뒤 `ARTEX_JWT_KEY_DIR="$PWD/keys"`를 설정해 시작하고, 바이너리가 있는 디렉터리에 `chmod 755`를 한 번 실행합니다. `secret.key`가 없으면 저장된 비밀 정보를 복호화할 수 없습니다.

### `fork/exec /usr/bin/bash: no such file or directory`

에이전트의 Bash 도구는 명령을 실행하기 전에 `bash`를 시작하므로, 사용자의 명령은 실행되지 않았습니다. 명령 오류가 아니라 호스트 또는 이미지의 문제입니다. 컨테이너 내부나 호스트에서 다음을 실행합니다.

```bash
ls -l /usr/bin/bash /bin/bash /bin/sh
file /usr/bin/bash
ldd /usr/bin/bash
```

bash가 없다면 설치합니다(Debian/Ubuntu에서는 `apt-get install -y bash`, Alpine에서는 `apk add bash`). `/bin/bash`만 있다면 root로 `ln -s /bin/bash /usr/bin/bash`를 실행해 예상 경로를 만들거나, bash가 포함된 공식 Docker 이미지를 사용합니다. 수정 후 ARTEX를 재시작합니다.

### 오른쪽 상단에 `dev`가 표시됩니다

`dev`는 빌드에 버전 정보가 기록되지 않았다는 뜻이며, 다른 브랜치라는 뜻은 아닙니다. 현재 main에서 `install.sh` 또는 `update.sh`를 통해 체크아웃을 빌드하면 `git describe`의 값이 `ARTEX_VERSION`에, `git rev-parse HEAD`의 값이 `ARTEX_REVISION`에 기록됩니다. 이전 로컬 빌드를 식별하려면 해당 빌드의 원본 체크아웃에서 `git describe
--tags --always --dirty` 또는 `git rev-parse HEAD`를 실행합니다. 체크아웃이 남아 있지 않다면 이미지 ID와 빌드 날짜만 식별 정보로 남습니다.

### 포트 8787 또는 8788이 이미 사용 중입니다

포트를 사용하는 프로세스를 중지하거나(`ss -ltnp | grep 8787`) `docker-compose.yml`에서 매핑의 호스트 쪽 포트를 변경합니다. 컨테이너 쪽 포트는 8787로 유지합니다.

### 설정 토큰을 잃어버렸습니다

토큰은 시작할 때 출력됩니다. 현재 컨테이너 로그에서 다시 확인합니다.

```bash
docker compose logs artex | grep -i "setup token"
```

첫 실행 설정을 이미 마쳤다면 콘솔 비밀번호를 사용합니다. 스택을 재시작해도 기존 비밀번호는 초기화되지 않습니다.

### GHCR 이미지를 가져올 수 없습니다

`ghcr.io/baarai/artex:0.7.2`는 GHCR 인증 정보 없이 가져올 수 있습니다. `denied` 오류가 나면 태그의 철자가 틀렸거나 첫 게시 이전의 태그라는 뜻입니다. `ARTEX_IMAGE_TAG`를 게시된 태그(`0.7.2` 또는 `latest`)로 설정하거나 [옵션 2](#option-2-docker-compose-manual)의 체크아웃 빌드를 사용합니다.

<a id="update-and-back-up"></a>

## 업데이트 및 백업

체크아웃 빌드는 `./update.sh`로 업데이트합니다. 또는 `git pull` 후 [옵션 2](#option-2-docker-compose-manual)의 `docker compose … build` 명령 두 개로 이미지를 다시 빌드하고(`--profile build-only` 명령은 작업별 샌드박스 이미지도 다시 빌드합니다), `docker compose up -d`를 실행합니다. PostgreSQL, `./data`, `./keys`를 백업합니다. [백업](README.ko.md#backups)을 참고하세요. `keys/secret.key`가 없으면 데이터베이스 덤프만으로 암호화된 비밀 정보를 복원할 수 없습니다.

## 도움받기

설치 관련 이슈를 열고 OS, Docker 설정, 설치 방법, `docker compose ps` 출력, 정확한 오류 메시지, 마지막 로그 120줄을 기재합니다. 먼저 설정 토큰, 비밀번호, API 키, 대상 데이터를 제거합니다. 이슈 양식은 OS, Docker 설정, 설치 방법, `docker compose ps` 출력, 정확한 오류 메시지, 마지막 로그 120줄을 요청합니다.
