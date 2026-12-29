> 이 문서는 [docs/local-systemd-deployment.md](../local-systemd-deployment.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# 로컬 ARTEX systemd 배포

이 가이드는 `docs/examples/artex.service`의 예시 유닛을 사용해 ARTEX를 로컬에서 `systemd`로 배포하는 방법을 설명합니다.

## 자리표시자와 기본값

예시 유닛은 다음 기본값을 사용합니다. 호스트의 경로나 이름이 다르면 바꾸세요.

- 설치 디렉터리(`<install-dir>`): `/opt/artex`(실행 파일은 `/opt/artex/artex`).
- 시스템 사용자 및 그룹(`<artex-user>`): `artex`(root가 아닌 사용자).
- PostgreSQL 서비스 유닛(`<pg-unit>`): 배포판마다 다릅니다. 예를 들어 RHEL/Fedora/Arch에서는 `postgresql.service`, Debian/Ubuntu에서는 `postgresql@<pg-version>-<pg-cluster>.service`입니다(`<pg-version>/<pg-cluster>`는 `pg_lsclusters`에서 확인하며, 예시는 `18/main`입니다).
- 설정: `<install-dir>/config.json`. Git에서 무시하며, 소유자만 접근할 수 있도록 권한을 `0600`으로 설정합니다.
- Web UI: `http://127.0.0.1:8787`; 기록 프록시: `127.0.0.1:8788`.
- 예시 유닛 파일: `docs/examples/artex.service`; 설치 위치는 `/etc/systemd/system/artex.service`입니다.
- 사용자 정의 Python 도구에는 Python 3.11 이상이 필요합니다. 이 도구는 `-P` 옵션으로 실행되며, 3.10 이하 버전은 이 옵션을 허용하지 않습니다. 제공되는 Docker 이미지는 이미 3.11과 3.12를 사용합니다.

## 시스템 사용자와 디렉터리 권한

바이너리를 설치하기 전에 로그인할 수 없는 전용 시스템 사용자와 그룹을 만듭니다.

```bash
sudo useradd --system --user-group --home-dir /opt/artex --shell /usr/sbin/nologin artex
```

설치, 실행 데이터, 키 디렉터리를 만들고 소유권과 권한을 명시적으로 설정합니다.

```bash
sudo install -d -o root -g artex -m 0755 /opt/artex
sudo install -d -o artex -g artex -m 0770 /opt/artex/data
sudo install -d -o artex -g artex -m 0700 /opt/artex/keys
```

디렉터리 소유권과 권한은 다음과 같습니다.

- `<install-dir>`(`/opt/artex`): `root:<artex-user>`, 권한 `0755`(실행 파일 `/opt/artex/artex`의 권한도 `0755`).
- `<install-dir>/data`(`/opt/artex/data`): `<artex-user>:<artex-user>`, 권한 `0770`. 다른 사용자의 접근은 막으면서 서비스 사용자와, executor 그룹을 사용하는 root 실행 배포에서는 해당 그룹이 작업 실행 디렉터리에 쓸 수 있게 합니다.
- `<install-dir>/keys`(`/opt/artex/keys`): `<artex-user>:<artex-user>`, 권한 `0700`. 탐색할 수 있는 `data/` 디렉터리 밖에 `jwt.key`와 `secret.key`를 보관하며, 두 파일의 권한은 `0600`입니다. `docs/examples/artex.service`는 `Environment=ARTEX_JWT_KEY_DIR=/opt/artex/keys`를 설정하므로 root가 아닌 서비스 사용자는 `root` 소유의 `/opt/artex` 대신 이곳에 키 파일을 씁니다(`ARTEX_JWT_KEY_DIR`을 설정하지 않으면 ARTEX는 `<install-dir>/keys`를 사용하고, 키 파일이 이미 `<install-dir>`에 있으면 `<install-dir>` 자체를 사용합니다. `<install-dir>`이 `root:<artex-user>` 소유이고 권한이 `0755`이면 키 파일 생성에 실패합니다).
- `<install-dir>/config.json`(`/opt/artex/config.json`): `<artex-user>:<artex-user>`, 권한 `0600`.

## 데이터베이스와 자격 증명

호스트에 PostgreSQL을 설치하거나 접근 가능한 기존 PostgreSQL 인스턴스를 사용합니다. 역할 생성 권한과 데이터베이스 생성 권한이 없는 전용 로그인 역할 및 데이터베이스를 `artex`라는 이름으로 만듭니다. 이 역할에는 슈퍼유저 권한을 부여하지 않습니다.

Debian/Ubuntu에서는 `pg_lsclusters`로 클러스터 이름(`<pg-version>/<pg-cluster>`)을 확인하고 `<pg-unit>`을 시작한 뒤, 역할과 데이터베이스가 없으면 만듭니다.

```bash
sudo systemctl start <pg-unit>
sudo -u postgres createuser --pwprompt artex
sudo -u postgres createdb --owner=artex artex
```

프롬프트에 고유한 비밀번호를 입력합니다. `<install-dir>/config.json`에서 `database.host`는 `127.0.0.1`, `port`는 `5432`, `user`와 `dbname`은 `artex`, `password`는 방금 입력한 비밀번호, `sslmode`는 `disable`로 설정합니다(TLS 비활성화는 루프백 트래픽에만 적절합니다). 다른 설정은 유지하고 접근을 제한합니다.

```bash
sudo chown artex:artex /opt/artex/config.json
sudo chmod 0600 /opt/artex/config.json
```

systemd 드롭인 재정의에 `ARTEX_PG_DSN`을 설정하면 `config.json`보다 우선합니다. 설정, 자격 증명, 암호화·서명 키, 시작 로그는 절대 커밋하지 마세요.

## 빌드와 설치

`-tags embedui`로 빌드하면 바이너리에 UI가 포함됩니다. 소스 체크아웃에서 UI를 다시 빌드하려면 `web/`에서 `npm ci`와 `npm run build:static`을 실행하고, `mkdir -p server/webui`로 상위 디렉터리를 만든 다음 `server/webui/dist`를 `web/out`으로 교체합니다. 다음 명령으로 바이너리를 빌드합니다.

```bash
CGO_ENABLED=0 go build -tags embedui -trimpath -o artex ./cmd/artex
```

바이너리를 `<install-dir>`에 설치합니다.

```bash
sudo install -o root -g artex -m 0755 artex /opt/artex/artex
```

이미 실행 중인 배포에서는 별도의 준비 경로에 빌드하고, `/opt/artex/artex` 또는 생성된 자산을 교체하기 전에 서비스를 중지합니다. `install.sh`의 프롬프트를 검토하지 않은 채 다시 실행하지 마세요. 이 스크립트는 `config.json`을 다시 생성하고 별도의 프로세스를 시작합니다.

호스트에 설치하기 전에 `docs/examples/artex.service`의 `User`, `Group`, `WorkingDirectory`, `Environment=ARTEX_JWT_KEY_DIR=...`, `ExecStart`를 검토합니다.

```bash
systemd-analyze verify docs/examples/artex.service
sudo install -o root -g root -m 0644 docs/examples/artex.service /etc/systemd/system/artex.service
sudo systemctl daemon-reload
```

### 데이터베이스 의존성과 환경 변수 재정의

`docs/examples/artex.service`는 의도적으로 `After=network.target`만 선언하고, Debian의 `postgresql@<pg-version>-<pg-cluster>.service`처럼 배포판마다 다른 PostgreSQL 유닛을 고정해 넣지 않습니다. 따라서 여러 Linux 배포판과 원격 PostgreSQL 서버에서 사용할 수 있습니다.

PostgreSQL이 같은 호스트에서 로컬로 실행된다면 systemd 드롭인(`sudo systemctl edit artex.service`)을 추가해 ARTEX가 로컬 PostgreSQL 유닛에 의존하고 그 유닛이 시작된 뒤 실행되도록 합니다.

```ini
[Unit]
Requires=<pg-unit>
After=<pg-unit>
```

예를 들어 RHEL/Fedora/Arch에서는 `<pg-unit>`을 `postgresql.service`로, Debian/Ubuntu에서는 `postgresql@<pg-version>-<pg-cluster>.service`로 설정합니다(Debian/Ubuntu에서는 `/etc/postgresql/<pg-version>/<pg-cluster>/start.conf`가 `disabled`가 아닌 `auto`인지도 확인합니다). `ARTEX_JWT_KEY_DIR=/opt/artex/keys`는 이미 `docs/examples/artex.service`에 설정되어 있습니다. ARTEX를 다른 `<install-dir>`에 설치하는 경우에만 드롭인에서 재정의합니다. 드롭인을 편집한 뒤 `sudo systemctl daemon-reload`를 실행합니다.

### 활성화와 시작

ARTEX가 `systemd` 밖에서 실행 중이라면 PID와 실행 파일을 확인하고, 확인된 프로세스에 `SIGTERM`을 보냅니다. 종료되고 포트 `8787`과 `8788`이 해제될 때까지 기다린 뒤 서비스를 활성화합니다.

```bash
ss -ltnp '( sport = :8787 or sport = :8788 )'
sudo systemctl enable --now artex.service
systemctl status artex.service --no-pager
curl --fail --silent --show-error http://127.0.0.1:8787/api/health
```

이 유닛은 별도의 감독 스크립트 없이 `/opt/artex/artex`를 직접 실행합니다. `network.target` 이후에 시작하고, 실패하면 5초 뒤 재시작하며, 정상 종료를 위해 30초를 허용하고, 로그를 저널에 기록합니다. 또한 `UMask=0002`를 사용합니다(`0077`을 사용하면 executor 권한을 낮추는 과정에서 executor 그룹에 대해 umask를 `002`로 설정하는 root 실행 배포에서 그룹 쓰기가 차단됩니다. `config.json`, `keys/jwt.key`, `keys/secret.key` 같은 민감한 파일은 `0600`/`0700` 권한으로 명시적으로 보호합니다). 60초 안에 5번 시작하면 시작 횟수 제한이 적용됩니다.

### 에이전트 격리

`docs/examples/artex.service`는 서버를 root가 아닌 `<artex-user>`(`User=artex`)로 실행하므로 `-exec-uid`/`-exec-gid`로 권한을 낮출 수 없습니다. `ResolveExecPrivilege`는 서버가 root로 실행되지 않으면 권한 낮추기를 비활성화하며, 해당 플래그를 명시적으로 전달하면 오류를 반환합니다. 예시 유닛은 의도적으로 `-exec-uid`/`-exec-gid`를 생략합니다. 따라서 에이전트와 에이전트가 실행한 도구는 별도의 실행자 계정이 아닌 `<artex-user>` 서비스 계정으로 실행됩니다. root 소유 실행 디렉터리 구성과 실행자 그룹 격리는 서버를 root로 실행하면서 `-exec-uid`/`-exec-gid`를 명시한 경우에만 적용됩니다. 비특권 실행자 격리가 필요하다면, 해당 격리 모델을 지원하는 Docker 배포 방식을 사용합니다.

서버는 시작할 때마다 저장소를 열기 전에 에이전트 격리 자체 테스트를 실행합니다. 이 유닛에서는 자체 테스트가 권한 낮추기가 꺼져 있다고 보고하며, 서버는 **격리 수준 저하** 모드로 시작합니다. 별도의 플래그가 필요하지 않으며 유닛을 변경할 필요도 없습니다. 격리 수준이 저하된 상태로 시작하면 다음과 같이 표시됩니다.

- `[isolation] !!!`로 시작하고 `AGENT ISOLATION IS DEGRADED`와 자체 테스트 실패 내용을 포함하는 배너가 로그에 남습니다(`journalctl -u artex.service` 참조).
- 웹 UI의 모든 페이지에 빨간색 배너가 표시됩니다. 이 정보는 로그인한 사용자에게만 반환되는 `GET /api/health`의 `isolation` 필드에서 가져옵니다.

격리 수준 저하 모드에서는 에이전트 셸, 사용자 정의 도구, MCP stdio 서버, 파일 도구가 `config.json`, `keys/`, `data/`의 소유자인 `<artex-user>`로 실행됩니다. 따라서 JWT 서명 키, 비밀 키, 데이터베이스 비밀번호를 읽을 수 있습니다. 실제 대상이나 자격 증명을 보관하는 서버에는 이 배포 방식을 사용하지 마세요.

권한 낮추기를 켜고 root로 실행하는 Linux 서버(Docker 이미지)에는 대신 자체 테스트 결과가 적용됩니다. 이 환경에서 격리가 깨져 있으면 서버는 시작을 거부합니다. `-dev-insecure-no-isolation`을 사용하면 개발 목적으로만 격리 수준이 저하된 상태에서도 시작할 수 있습니다. 같은 규칙에 따라 Windows, macOS, 자신의 사용자 계정으로 실행하는 `dev.sh`도 격리 수준 저하 모드로 실행되며 동일한 배너가 표시됩니다.

## 웹 설정

새 데이터베이스에서는 `http://127.0.0.1:8787/setup`에 접속해 비공개 시작 로그 또는 저널(`journalctl -u artex.service`)에 있는 일회용 설정 토큰을 입력하고, 12자 이상의 고유한 비밀번호를 설정합니다. 사용자 이름은 `ARTEX`입니다. 비밀번호는 디스크의 평문 파일 대신 비밀번호 관리자에 저장합니다.

## 재부팅 후 유지 상태 확인(예시)

재부팅 전 점검으로 ARTEX의 지속적인 활성화 설정, 실행 중인 PostgreSQL 및 ARTEX 서비스, HTTP 200 상태 확인 응답, 인증 초기화를 확인할 수 있습니다. 하지만 이것만으로 재부팅 후에도 유지되는지는 증명할 수 없습니다.

호스트에서 재부팅 후 유지 상태를 확인하려면 재부팅 전에 현재 부팅 ID와 타임스탬프를 `<install-dir>/data/reboot-verification-baseline.json` 같은 무시되는 런타임 파일에 기록하고, 테스트가 끝날 때까지 이 기준값을 덮어쓰지 마세요.

```bash
sudo -u artex python3 -c 'import json, time; from pathlib import Path; Path("/opt/artex/data/reboot-verification-baseline.json").write_text(json.dumps({"boot_id": Path("/proc/sys/kernel/random/boot_id").read_text().strip(), "ts": time.time()}))'
```

재부팅 전에 다른 작업을 저장하세요. 재부팅하면 로컬 및 원격 세션의 연결이 끊깁니다.

```bash
sudo systemctl reboot
```

다시 연결한 뒤에는 자동 시작 여부를 확인하기 전에 ARTEX를 수동으로 시작하지 마세요. 현재 부팅 ID를 저장한 기준값과 비교하고 서비스를 확인합니다.

```bash
cd /opt/artex
python3 -c 'import json; from pathlib import Path; old=json.loads(Path("data/reboot-verification-baseline.json").read_text())["boot_id"]; new=Path("/proc/sys/kernel/random/boot_id").read_text().strip(); print("PASS: a reboot occurred" if old != new else "FAIL: no reboot occurred"); raise SystemExit(0 if old != new else 1)'
systemctl is-enabled artex.service
systemctl is-active <pg-unit> artex.service
curl --fail --silent --show-error http://127.0.0.1:8787/api/health
python3 -c 'import json, urllib.request; r=json.load(urllib.request.urlopen("http://127.0.0.1:8787/api/auth/status", timeout=5)); print("Authentication initialized:", r.get("initialized")); raise SystemExit(0 if r.get("initialized") else 1)'
systemctl show artex.service --no-pager -p ActiveState -p SubState -p MainPID -p ActiveEnterTimestamp
```

성공하려면 부팅 ID가 바뀌고, ARTEX가 활성화 설정을 유지하며, 수동 시작 없이 두 서비스가 모두 실행 중이고, HTTP 200이 반환되며, 인증 초기화 상태가 유지되어야 합니다. PID가 새로 바뀐 것만으로는 재부팅을 증명할 수 없습니다. 시스템이 막 부팅되었다면 시작할 시간을 준 뒤 상태 확인을 반복합니다. 이후 별도의 재부팅 테스트를 실행하기 전에는 기준값을 새로 기록합니다.

### 재부팅 확인 기록 예시

재부팅 후 확인을 완료한 예시입니다. 2026-11-17에 원본 Debian/PostgreSQL 18 참조 배포 환경에서 어느 서비스도 수동으로 시작하거나 재시작하지 않고 기록했습니다.

- 현재 부팅 ID가 저장한 재부팅 전 기준값과 달라 실제로 재부팅되었음을 확인했습니다.
- `artex.service`는 활성화 설정을 유지했고, root가 아닌 서비스 사용자로 `active (running)` 상태였으며 `NRestarts=0`이었습니다.
- 로컬 PostgreSQL 클러스터 서비스는 `active` 상태였습니다.
- `/api/health`가 HTTP 200을 반환했습니다.
- `/api/auth/status`에서 인증 초기화 상태가 유지되었음을 확인했습니다.

관찰된 타임스탬프, PID, 재시작 횟수는 호스트별 예시이며 고정된 설정값이 아닙니다.

## 운영 및 문제 해결

```bash
sudo systemctl restart artex.service
sudo systemctl stop artex.service
sudo systemctl start artex.service
journalctl -b -u artex.service --no-pager
journalctl -u artex.service -f
```

저널 출력에는 민감한 정보가 있을 수 있으므로, 설정 토큰이나 자격 증명을 가리지 않은 채 공유하지 마세요. 시작에 실패하면 PostgreSQL 상태, 데이터베이스 설정, `<install-dir>/config.json`, `<install-dir>/data`, `<install-dir>/keys`의 권한, 포트(`8787`/`8788`) 사용 여부, 저널을 확인합니다. PostgreSQL 의존성 문제로 실패했다면 데이터베이스가 정상화된 후 ARTEX를 명시적으로 재시작합니다. 시작 제한 상태에서 복구하려면 다음을 실행합니다.

```bash
sudo systemctl reset-failed artex.service
sudo systemctl start artex.service
```

업그레이드 전에 PostgreSQL, `<install-dir>/config.json`, `<install-dir>/data`, `<install-dir>/keys`(`jwt.key` 및 `secret.key`)를 안전하게 백업합니다. 애플리케이션은 루프백에서만 접근할 수 있습니다. 원격 접근에는 별도로 검토한 터널 또는 리버스 프록시가 필요합니다.
