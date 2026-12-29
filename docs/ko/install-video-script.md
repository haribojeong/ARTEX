> 이 문서는 [docs/install-video-script.md](../install-video-script.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# 설치 영상 대본

시청 대상: Docker는 있지만 ARTEX를 처음 접하는 자체 호스팅 사용자.
길이: 75~90초. 형식: 16:9, 1080p, 터미널과 브라우저, 자막, 선택 사항인 차분한
내레이션. 명령은 [INSTALL.md](../../INSTALL.ko.md)와 일치해야 합니다. 가이드가 바뀌면 같은 풀 리퀘스트에서 이
대본도 업데이트합니다.

## 녹화 전 준비

- 깨끗한 터미널에 어두운 테마와 16 이상의 글꼴 크기를 사용하고, `~/artex-demo`처럼
  `~/artex-demo`처럼 중립적인 프롬프트를 사용합니다.
- 예시 비밀번호는 `change-me-please`를 사용합니다. 실제 설정 토큰, API 키, 쿠키
  또는 대상 데이터는 절대 보여주지 않습니다. 필요하면 후반 작업에서 토큰을 `SETUP-TOKEN`으로 바꿉니다.
- 빌드 장면이 영상의 대부분을 차지하지 않도록 기본 이미지를 미리 받습니다.
- 커서를 신중하게 움직입니다. 대기 시간은 편집으로 줄이되, 시청자가 읽어야 할 텍스트는 빠르게 재생하지 않습니다.

## 장면 목록

| 시간 | 화면 | 화면 문구 | 내레이션 |
| --- | --- | --- | --- |
| 0:00~0:08 | ARTEX 로고와 콘솔 스크린샷 | 세 가지 명령으로 ARTEX 설치 | ARTEX는 직접 호스팅하며 Docker Compose로 설치합니다. |
| 0:08~0:20 | 요구 사항 카드 | Docker Desktop 또는 Docker Engine, Compose v2, buildx. 설치할 때 LLM 키는 선택 사항입니다. | Compose v2와 buildx를 사용할 수 있는 Docker가 필요합니다. PostgreSQL은 스택에 포함되어 있습니다. |
| 0:20~0:38 | 터미널: 복제, 디렉터리 이동, 환경 파일 복사 | `git clone`, `cd ARTEX`, `cp .env.example .env` | 저장소를 복제하고 환경 파일을 만듭니다. |
| 0:38~0:48 | `.env`를 연 편집기, `POSTGRES_PASSWORD`에 놓인 커서 | `POSTGRES_PASSWORD`와 `ARTEX_RUNNER_TOKEN` 설정 | 데이터베이스 비밀번호와 러너 토큰을 설정합니다. LLM 키는 여기서 추가하거나 나중에 UI에서 추가할 수 있습니다. |
| 0:48~1:05 | 터미널: compose 빌드, compose 실행, compose 상태 확인 | `docker compose build artex artex-runner`, `docker compose --profile build-only build artex-worker artex-egress-proxy`, `docker compose up -d`, `docker compose ps` | 스택 이미지를 빌드합니다. 두 번째 명령은 러너가 작업마다 실행하는 샌드박스 이미지를 빌드합니다. ARTEX, 러너, PostgreSQL 컨테이너 세 개가 실행됩니다. |
| 1:05~1:20 | 터미널: 로그 검색 후 localhost:8787을 연 브라우저 | `docker compose logs artex \| grep "Setup token"` | 로그에 일회용 설정 토큰이 출력됩니다. localhost의 8787 포트를 열고 토큰을 붙여 넣습니다. |
| 1:20~1:28 | 브라우저 설정 화면, 가짜 토큰, 비밀번호 입력 양식 | 일회성 설정 후 콘솔 비밀번호 선택 | 콘솔 비밀번호를 정하면 접속할 수 있습니다. |
| 1:28~1:38 | 문제 해결 카드 세 장 | 열리지 않음: `docker compose port artex 8787` 확인. Docker Desktop: 데스크톱 오버레이 추가. 버전이 `dev`로 표시됨: `./update.sh` 실행. | localhost가 응답하지 않으면 포트 매핑을 확인합니다. Docker Desktop에서는 오버레이 파일을 사용합니다. |
| 1:38~1:45 | 마무리 카드 | INSTALL.md, Discord | 전체 가이드와 문제 해결 방법은 INSTALL.md에 있습니다. 질문은 Discord에 남겨 주세요. |

## 녹화할 명령

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
cp .env.example .env
# edit .env: POSTGRES_PASSWORD=change-me-please, and after ARTEX_RUNNER_TOKEN= paste what
# `openssl rand -hex 32` prints in a shell (Compose runs no command it finds in .env)
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
docker compose ps
docker compose logs artex | grep "Setup token"
# open http://localhost:8787
```

문제 해결 카드에 넣을 Docker Desktop 대체 명령입니다(위 빌드가 끝난 뒤 사용합니다. 오버레이는
바인드 마운트를 명명된 볼륨으로 바꾸기만 합니다).

```bash
docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d
```

## 자막 스타일

- 명령은 고정폭 글꼴로 한 줄에 하나씩 표시하고, 플래그 중간에서 줄바꿈하지 않습니다.
- URL을 한 글자씩 읽지 말고 “localhost의 8787 포트”라고 말합니다.
- 토큰은 “비밀번호”가 아니라 “일회용 설정 토큰”이라고 부릅니다.
- 밈 자막이나 과장된 문구는 쓰지 않습니다. 짧고 정확한 설치 시연의 어조를 유지합니다.

## 보여주지 말아야 할 것

- 실제 설정 토큰, 러너 토큰, 데이터베이스 비밀번호, API 키 또는 JWT.
- 실제 대상 이름이나 캡처한 트래픽.
- 공개하고 싶지 않은 사용자 이름이 담긴 터미널 기록이나 셸 프롬프트.
