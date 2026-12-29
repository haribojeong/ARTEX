> 이 문서는 [jepa_service/README.md](../../../jepa_service/README.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# artex-jepa

ARTEX 패널의 선택적 사이드카입니다. 작은 예측 세계 모델(JEPA 방식, PyTorch)이 대상 웹 애플리케이션의 요청 응답을 점수로 평가합니다. Go 패널(패키지 `jepa`)은 HTTP 교환을 정규화해 설명한 데이터를 보내고 숫자 값을 돌려받습니다.

다음과 같은 기능은 없습니다.

- 점수만 매깁니다. 숫자로 응답하며 텍스트로는 응답하지 않습니다.
- URL, 헤더 값, 본문, 자격 증명을 보지 않습니다. 패널은 형태, 해시, 정해진 단어만 보냅니다.
- 서비스는 어떤 종류의 발신 연결도 열지 않습니다. 공개된 가중치를 다운로드하는 작업은 별도의 일회성 명령(`fetch_weights`)으로 수행하며, 서비스는 이 명령을 실행하지 않습니다.

**모델은 학습되지 않은 상태로 시작하며, 패널이 기록한 전이 데이터로 학습하거나 공개된 가중치를 제공하기 전에는 쓸모가 없습니다.** 체크포인트가 없거나 PyTorch가 없으면 서비스는 `"model":"untrained"`, `"trained":false`와 모든 값이 0인 응답을 반환하며, 패널은 이를 바탕으로 동작하지 않습니다.

## 구성

- `src/jepa_service/features.py`: 검증 및 특징 추출기(numpy만 사용).
- `src/jepa_service/model.py`: 모델(PyTorch).
- `src/jepa_service/train.py`: 오프라인 학습기.
- `src/jepa_service/serve.py`: 추론만 수행하는 HTTP 서비스.
- `src/jepa_service/fetch_weights.py`: 공개된 체크포인트를 일회성으로 다운로드하는 도구(표준 라이브러리만 사용).

통신 규약(버전 1)은 Go 클라이언트 테스트와 이 테스트가 공유하는 `../jepa/testdata/wire/`의 픽스처로 고정됩니다.

## 서비스 환경

| 변수 | 기본값 | 의미 |
| --- | --- | --- |
| `ARTEX_JEPA_TOKEN` | (필수) | 16자 이상의 Bearer 토큰입니다. 값이 없거나 `$(` 또는 `${`가 들어 있으면 서비스는 시작을 거부합니다(종료 코드 2). 두 문자열은 확장되지 않은 명령 또는 변수를 나타냅니다. |
| `ARTEX_JEPA_ADDR` | `127.0.0.1:8790` | 수신 대기할 TCP `host:port`입니다. |
| `ARTEX_JEPA_UDS` | 설정되지 않음 | Unix 소켓 경로입니다. 설정하면 TCP 대신 사용합니다. 해당 경로의 오래된 소켓은 교체하지만 다른 파일이 있으면 거부합니다. 소켓은 권한 모드 0600으로 생성됩니다. |
| `ARTEX_JEPA_CHECKPOINT` | `/data/jepa/model.safetensors` | 시작 시와 다시 불러올 때 로드할 체크포인트입니다. |
| `ARTEX_JEPA_DEVICE` | `cpu` | Torch 장치입니다. `cpu`, `cuda`, `mps`(Apple Silicon) 또는 `auto`를 사용할 수 있습니다. `auto`는 `cuda`, `mps`, `cpu` 순서로 선택합니다. 로그에는 제공 중인 모델과 함께 장치가 표시됩니다. 머신에 없는 장치를 지정하면 체크포인트가 로드되지 않고 서비스는 학습되지 않은 상태로 남습니다. |

`/v1/health`를 포함한 모든 경로에 `Authorization: Bearer <token>`이 필요합니다.

## 학습

기록 기능을 켠 패널은 패널 사용자만 접근할 수 있는 `<data dir>/jepa/transitions-YYYYMMDD.jsonl` 파일을 하루에 하나씩 추가합니다. 해당 사용자로 학습기를 실행하거나 디렉터리의 비공개 복사본에서 실행합니다.

```
python -m jepa_service.train --data <data dir>/jepa --out <data dir>/jepa/model.safetensors
```

옵션: `--resume PATH`, `--epochs N` (30), `--batch-size N` (256),
`--lr F` (0.001), `--seed N` (0), `--per-host-cap N` (20000),
`--device auto|cpu|cuda|mps` (`cpu`), `--allow-collapsed`,
`--eval-only CHECKPOINT`.

- `--data` 바로 아래에 있는 `transitions-*.jsonl`이라는 이름의 일반 파일만 읽습니다. 링크는 따라가지 않습니다. 파싱이나 검증에 실패한 줄은 건너뛰고 개수를 셉니다.
- 호스트마다 최대 `--per-host-cap`개의 전이만 유지합니다(저수지 표본 추출). 따라서 하나의 대규모 대상이 데이터를 지배할 수 없습니다.
- (작업, 자산, 행위자, 엔드포인트)로 이루어진 셀 약 열 개 중 하나를 안정적인 해시로 검증용으로 따로 둡니다. 전이가 너무 적어 이렇게 분할할 수 없으면 학습기는 종료 코드 2로 끝납니다.
- 마지막에 진단 정보가 담긴 JSON 한 줄을 출력합니다. 여기에는 `min_dim_std`, `val_latent_loss`, `auroc_block`, `auroc_noop`(해당 클래스가 없으면 null), 보정 상수가 포함됩니다.
- 같은 줄에는 모델이 넘어야 할 기준과 모델이 동작을 반영하는지에 관한 정보도 담깁니다. 이 정보는 체크포인트에 저장되지 않습니다.
  - `identity_latent_loss`는 아무것도 변하지 않는다고 예측했을 때의 검증 손실입니다. 관측값의 대상 잠재 표현을 예측값으로 사용하며, `val_latent_loss`와 함께 읽습니다. `val_latent_loss_changed`와 `identity_latent_loss_changed`는 `noop` 라벨이 false인 `validation_changed` 전이에서 계산한 두 손실입니다. 이때 응답 상태, 골격 또는 헤더 지문이 바뀌었습니다. `noop`이 true인 전이에서는 이 판정 기준상 응답이 변하지 않은 것으로 보이므로, “아무것도 변하지 않는다”는 강력한 기준입니다.
  - `baseline_auroc_block`과 `baseline_auroc_noop`는 원시 관측값과 동작 특징에 대한 로지스틱 회귀의 값입니다. 학습용 분할 데이터로 적합하며, 각각 `auroc_block`과 `auroc_noop` 옆에서 비교합니다.
  - `action_move_latent`, `action_move_p_block`, `action_move_p_noop`은 검증 전이의 관측값은 유지하고 다른 전이의 동작을 주었을 때 예측 잠재 표현과 두 확률이 얼마나 움직이는지 나타냅니다. `obs_move_*`는 동작을 유지하고 관측값을 바꾼 경우의 같은 값입니다. 잠재 표현의 이동량은 `shift_p50` 단위입니다. 관측값을 바꿨을 때의 이동량에 비해 동작을 바꿨을 때의 이동량이 0에 가까우면 모델이 관측값만으로 예측한다는 뜻입니다.
- `--eval-only CHECKPOINT`는 학습이나 파일 쓰기 없이 기존 체크포인트의 해당 JSON 줄을 출력합니다. 이때 `--out`은 필요하지 않으며, 지정해도 무시합니다. `--data`의 검증용 분할 데이터를 사용하며, 이는 같은 아카이브에서 동일한 `--seed`와 `--per-host-cap`으로 학습할 때와 같은 셀입니다. 로지스틱 회귀는 나머지 데이터로 적합합니다.
- 붕괴 방지 검사: 검증 잠재 표현의 차원별 표준편차 중 최솟값인 `min_dim_std`가 0.01 미만이면 학습기는 종료 코드 3으로 끝나고 체크포인트를 쓰지 않습니다. 단, `--allow-collapsed`를 지정한 경우는 예외입니다.
- 체크포인트는 권한 모드 0600으로 원자적으로 기록됩니다. 학습기와 다른 사용자로 실행되는 서비스는 이 상태의 파일을 읽을 수 없습니다. `docker-compose.jepa.yml`의 `jepa-train` 작업은 서비스의 그룹에서 실행되며 마지막에 `chmod 0640`을 수행합니다.
- `--device mps`는 Apple Silicon Mac의 GPU에서, `cuda`는 NVIDIA GPU에서 학습합니다. `auto`는 사용 가능하면 `cuda`, 아니면 `mps`, 그마저 없으면 `cpu`를 선택하며 JSON 줄에 사용한 장치를 표시합니다. 체크포인트는 학습에 사용한 장치에 종속되지 않습니다. 서비스는 자체 장치에서 이를 로드합니다. `mps`를 사용하려면 macOS 자체에서 실행해야 합니다. Mac의 컨테이너는 Linux이므로 해당 장치가 없으며, 이미지에는 PyTorch의 CPU 빌드가 들어 있습니다.

## 체크포인트

체크포인트는 하나의 safetensors 파일입니다. 모델의 텐서와 `artex_jepa`라는 메타데이터 항목 하나가 들어 있습니다. 이 항목은 형식 버전(2), 모델 ID, 두 입력 크기, 보정 상수, 학습 진단 정보를 담은 JSON 텍스트입니다.

여기서는 피클 데이터를 역직렬화하지 않습니다. 패키지에는 `torch.load`, `torch.save`, pickle import가 없으며, `tests/test_no_pickle.py`가 이를 확인합니다. pickle과 PyTorch 아카이브를 포함해 다른 형식의 파일은 내용을 해석하지 않고 거부합니다. 로더는 버전, 크기, 모델 ID, 보정 상수도 확인하고, 모델의 텐서와 정확히 일치하지 않는 텐서는 거부하며, 512 MiB를 넘는 파일은 열지 않습니다. 사용자는 자신이 학습하지 않은 가중치를 불러오기도 하므로 체크포인트는 데이터로만 남아야 합니다.

## 공개된 가중치

```
python -m jepa_service.fetch_weights --url URL --sha256 HEX --out PATH [--force]
```

공개된 체크포인트를 다운로드하고 SHA-256이 `HEX`와 일치하면 `PATH`에 설치합니다. 서비스는 이 명령을 호출하지 않습니다. 별도의 단기 실행 프로세스로 실행합니다(`docker-compose.jepa.yml`의 `jepa-fetch` 서비스, Helm 차트의 `jepa.weights` Job).

- URL과 모든 리다이렉트에는 `https://`만 허용하며(최대 5회), URL에 인증 정보가 없어야 합니다. 이 명령은 다른 스킴을 처리하지 않습니다.
- 최대 크기는 512 MiB이며, 알려진 크기와 실제로 받은 바이트 수를 모두 확인합니다. 바이트를 받지 못한 상태가 30초 이어지거나 총 실행 시간이 15분에 이르면 종료합니다.
- 받은 바이트는 연결하기 전에 권한을 0600으로 설정해 `PATH` 옆에 만든 임시 파일에 저장합니다. 다이제스트가 일치할 때만 권한을 0640으로 바꾸고 파일 이름을 `PATH`로 변경합니다. 그렇지 않으면 아무것도 설치하지 않습니다. 이전 실행이 강제 종료되면서 남긴 임시 파일은 다음 실행에서 제거합니다.
- `PATH`에 이미 파일이 있으면 유지합니다. 다이제스트가 같으면 다운로드하지 않고, 다르면 교체할 때 `--force`가 필요합니다.
- 체크포인트가 설치되었거나, 이미 있거나, 유지된 경우 종료 코드는 0입니다. 거부되거나 다운로드에 실패하면 1, 사용법 오류가 있으면 2입니다. 출력하는 한 줄에는 URL이 포함되지 않습니다.

온라인 학습은 늘어난 아카이브를 대상으로 `--resume`을 사용해 트레이너를 다시 실행한 다음 `/v1/reload`를 호출하는 것입니다. 그 외에 할 일은 없습니다.

## 서비스 실행

```
ARTEX_JEPA_TOKEN=... python -m jepa_service.serve
```

경로: `GET /v1/health`, `POST /v1/score_batch`, `POST /v1/observe`, `POST /v1/reload`. 호출당 항목은 최대 32개, 본문은 최대 4 MiB입니다. POST에는 `Content-Length`가 필요합니다.

학습 후 다시 불러오려면:

```
curl -s -X POST -H "Authorization: Bearer $ARTEX_JEPA_TOKEN" -d '{}' http://127.0.0.1:8790/v1/reload
```

새 체크포인트를 불러오지 못하면 이전 모델이 그대로 유지되고 응답은 500 `{"error":"reload_failed"}`입니다.

로그에는 요청마다 메서드, 경로, 상태를 담은 한 줄이 기록됩니다. 토큰, 헤더, 본문은 기록되지 않습니다.

## 수치의 의미

- `p_block`: 대상이 요청을 거부할 확률입니다(요청 속도 제한, 필터, 사용 불가).
- `p_noop`: 아무것도 바뀌지 않을 확률입니다.
- `shift`: 예측된 다음 상태가 현재 상태에서 얼마나 떨어져 있는지를 검증 데이터의 상태 전이 중앙값으로 나눈 값입니다. 1은 일반적인 변화량입니다.
- `uncertainty`: 네 앙상블 헤드의 예측 차이를 검증 데이터에서의 중앙값으로 나눈 값입니다. 1은 일반적인 불확실성이고, 이보다 훨씬 크면 모델이 이 쌍과 비슷한 사례를 본 적이 없다는 뜻입니다.
- `surprise` (`observe`에만 해당): 실제 다음 상태가 예측에서 얼마나 떨어져 있는지를 검증 데이터의 95백분위수로 나눈 값입니다. 1 이상이면 가장 놀라운 상위 20분의 1에 해당합니다.

모든 값은 0 이상이고 1e6을 넘지 않으며, NaN이나 무한대가 되지 않습니다. 학습되지 않은 서비스는 0을 반환합니다.

<a id="dependencies-and-locks"></a>

## 의존성과 잠금 파일

프로젝트는 `uv`(`pyproject.toml`)로 관리합니다. 실행 시에는 `numpy`가 필요합니다. `model` 추가 의존성은 `torch`와 `safetensors`를, `dev` 그룹은 `pytest`를 추가합니다.

두 잠금 파일을 커밋합니다.

- `uv.lock`은 모든 플랫폼용입니다. Linux에서만 `torch`는 PyTorch의 CPU 인덱스에서 가져옵니다(`pyproject.toml`의 `sys_platform == 'linux'`). 기본 Linux wheel에는 CPU 전용 서비스가 전혀 사용하지 않는 수 기가바이트의 CUDA 라이브러리가 포함되어 있습니다. 다른 플랫폼은 패키지 인덱스의 wheel을 그대로 사용하므로 Apple Silicon Mac에서 `uv sync --extra model`을 실행하면 Metal(MPS)을 지원하는 빌드가 설치됩니다.
- `requirements.lock`은 `uv.lock`에서 내보낸 해시 고정 파일이며, `Dockerfile.jepa`가 `pip install --require-hashes`로 설치합니다.

`pyproject.toml`을 변경한 뒤에는 네트워크에 연결된 상태에서 CI 작업이 고정한 `uv` 버전(`.github/workflows/ci.yml`의 `UV_VERSION`)으로 두 파일을 다시 생성합니다.

```
uv lock
uv export --frozen --no-dev --extra model --no-emit-project --no-header --format requirements-txt -o requirements.lock
```

어느 파일이든 일치하지 않으면 CI의 `jepa` 작업이 실패합니다.

## 테스트

```
uv sync --extra model
uv run pytest
```

또는 의존성이 이미 설치된 인터프리터에서는 다음을 실행합니다.

```
PYTHONDONTWRITEBYTECODE=1 python -m pytest -p no:cacheprovider
```

PyTorch가 필요한 테스트(`test_model.py`, `test_checkpoint.py`, `test_train.py`의 두 학습 실행)는 PyTorch가 없으면 건너뜁니다.
