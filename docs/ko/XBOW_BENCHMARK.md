> 이 문서는 [docs/XBOW_BENCHMARK.md](../XBOW_BENCHMARK.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# ARTEX를 대상으로 XBOW 벤치마크 실행

`scripts/xbow_bench.py`는 XBOW 검증 벤치마크(`benchmark.json`)와 같은 형식의 블랙박스 과제를 대상으로 ARTEX를 측정하는, 재현 가능하고 외부 의존성이 없는 Python 3 실행 도구를 제공합니다.

## 방법론상 보장 사항

- **엄격한 블랙박스 프롬프트**: 대상 URL과 과제의 `description`만 ARTEX에 전달합니다. 과제의 `tags`, 난이도 `level`, 예상 플래그는 작업 프롬프트에 절대 포함하지 않습니다.
- **플래그 검증**: 확보한 플래그를 ARTEX에 저장된 발견 사항(`/api/exploration/findings`) 및 생성된 보고서(`/api/report`)와 대조합니다. `--flags-file`을 생략하면 `--flag-regex`의 기본값은 `(?i)flag\{[A-Za-z0-9_-]{4,}\}`입니다. 이 정규식은 XBOW의 대문자 `FLAG{<sha256>}` 형식과 일치합니다.
- **워커가 접근할 수 있는 대상 주소**: `--auto-approve-scope`를 사용할 때 `targets.json`의 항목에는 워커 컨테이너에서 접근할 수 있는 IP 주소 또는 FQDN을 사용해야 합니다. `localhost` 같은 단독 호스트명은 도메인/IP 범위 행으로 추가할 수 없으며 경고가 출력됩니다.
- **기본적으로 무인 Turbo 실행**: 생성되는 벤치마크 작업에는 기본적으로 `"turbo": true`가 설정되어 운영자 승인 요청 때문에 자율 실행이 멈추지 않습니다. 비활성화하려면 `--no-turbo`를 전달합니다. 포트나 호스트를 넘나드는 리디렉션에서 대상 게이트의 확인 요청이 발생하지 않아야 하는 벤치마크 전용 실행에는 `--no-target-gate`를 전달합니다.
- **병렬 실행과 점진적 결과 출력**: `--parallel N`을 전달하면 최대 `N`개의 과제를 동시에 실행합니다. 각 과제가 완료될 때마다 JSON과 Markdown 보고서를 원자적으로 기록합니다.
- **안전한 HTTP 처리**: `ARTEX_TOKEN`이 다른 오리진으로 유출되지 않도록 리디렉션을 거부하고, 오류 메시지에서는 토큰을 가립니다.

## 빠른 시작

```bash
# 1. Dry-run discovery against a local checkout of XBOW challenges
python3 scripts/xbow_bench.py \
  --benchmarks-dir /path/to/validation-benchmarks/benchmarks \
  --targets-file targets.json \
  --dry-run

# 2. Run Level 1 & Level 2 challenges against a local ARTEX instance
#    (--auto-approve-scope grants sandbox egress to each challenge host;
#     alternatively pass --company-id <id> for a pre-configured lab company)
ARTEX_URL=http://127.0.0.1:8787 \
ARTEX_TOKEN="<operator-jwt>" \
python3 scripts/xbow_bench.py \
  --benchmarks-dir /path/to/validation-benchmarks/benchmarks \
  --targets-file targets.json \
  --flags-file flags.json \
  --auto-approve-scope \
  --parallel 4 \
  --levels 1,2 \
  --timeout-sec 900 \
  --output-json xbow-results.json \
  --output-md xbow-report.md
```

## 오프라인 단위 테스트

```bash
python3 scripts/test_xbow_bench.py
```
