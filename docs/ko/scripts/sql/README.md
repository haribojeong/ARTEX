> 이 문서는 [scripts/sql/README.md](../../../../scripts/sql/README.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# 온라인 작업 조회용 인덱스

`20261115-task-query-indexes.sql`은 기존 쿼리를 위해 PostgreSQL 인덱스 두 개를 추가합니다.

- `activity(tool_use_id) INCLUDE (is_error) WHERE kind = 'tool_result'`는 `db/commands.go`의 도구 결과 조인(`LEFT JOIN activity r ON r.tool_use_id = u.tool_use_id AND r.kind = 'tool_result'`)을 지원합니다. 이 조인은 결과 행의 탐색 ID를 제한하지 않으므로, 기존 `idx_act_tool_call (exploration_id, tool_use_id, id)`는 선두 키가 맞지 않습니다.
- `llm_usage((COALESCE(task_id, '')), model) INCLUDE (task_id, input_tokens, output_tokens, cache_read, cache_write)`는 `db/llm_usage.go`의 작업별 모델 집계(`TokenByModel`)에 필요한 데이터를 포함합니다. 이 쿼리는 `COALESCE(task_id,'') = $1`로 필터링하고 `model`로 그룹화합니다. 인덱스 표현식은 이 조건과 일치하지만, 기존 `idx_llm_usage_model (task_id, model)`은 이 조건에 사용할 수 없습니다.

## 적용

```sh
psql -X -v ON_ERROR_STOP=1 -d <database> -f scripts/sql/20261115-task-query-indexes.sql
```

트랜잭션 밖에서 실행합니다. `CREATE INDEX CONCURRENTLY`는 트랜잭션 안에서 실행할 수 없으므로 파일을 `BEGIN`/`COMMIT`으로 감싸거나 `psql -1`을 사용하지 마세요. 배포 환경에서 평소 사용하는 PostgreSQL 인증 방식을 사용합니다.

두 인덱스는 모두 `CONCURRENTLY` 방식으로 생성되므로 일반적인 읽기와 쓰기는 계속됩니다. 스크립트는 잠금 제한 시간을 5초, 구문 실행 제한 시간을 10분으로 설정하고 유지 관리 리소스 사용량을 제한합니다. 마지막의 `VACUUM (ANALYZE)`는 일반 vacuum이며 `VACUUM FULL`이 아닙니다. 가시성 정보와 통계를 갱신해 인덱스만 사용하는 스캔에서 해당 인덱스를 활용할 수 있게 합니다.

이 작업은 번호가 붙은 마이그레이션이 아니라 명시적으로 한 번 실행하는 유지 관리 단계입니다. `db/migrate.go`는 각 마이그레이션 파일을 트랜잭션 안에서 실행하며, 그 안에서는 `CONCURRENTLY`를 사용할 수 없습니다. 시작할 때 일반 `CREATE INDEX`를 실행하면 빌드가 끝날 때까지 `activity`에 대한 쓰기가 잠깁니다. 애플리케이션이나 데이터베이스를 재시작할 필요는 없습니다.

## 실행이 중단된 경우

같은 이름의 인덱스가 이미 있으면 스크립트는 의도적으로 실패합니다. 부분적으로 실행됐다면 두 번째 인덱스를 만들기 전에 첫 번째 인덱스가 생성됐을 수 있습니다. 동시 인덱스 빌드가 중단되면 유효하지 않은 인덱스가 남을 수도 있습니다. 다시 시도하기 전에 두 인덱스의 상태를 확인합니다.

```sql
SELECT c.relname, i.indisvalid, i.indisready
FROM pg_index i JOIN pg_class c ON c.oid = i.indexrelid
WHERE c.relname IN ('idx_activity_tool_result_lookup', 'idx_llm_usage_task_model_tokens');
```

두 인덱스 모두 `indisvalid = true`와 `indisready = true`여야 합니다. 유효하지 않거나 준비되지 않은 인덱스는 `DROP INDEX CONCURRENTLY`로 삭제하거나 아래 롤백을 실행한 뒤 스크립트를 다시 실행합니다.

## 롤백

```sh
psql -X -v ON_ERROR_STOP=1 -d <database> -f scripts/sql/20261115-task-query-indexes.rollback.sql
```

롤백은 이 두 인덱스가 존재하는 경우에만 `DROP INDEX CONCURRENTLY` 방식으로 삭제합니다. 테이블 데이터는 유지됩니다. 적용하기 전에 현재 인덱스 정의를 검토합니다. 애플리케이션을 재시작할 필요는 없습니다.

## 선택적 IP 범위 인덱스

호스트 및 커버리지 쿼리는 이 인덱스 없이도 작동합니다. 자산 저장소가 크고
IP/CIDR 규칙의 선택도가 높다면 설치 전후의 쿼리 실행 계획을 비교합니다.
의도한 데이터베이스와 스키마에서 트랜잭션 밖으로 실행합니다.

```sh
psql -X -d <database> -f scripts/sql/asset-ip-inet-index.sql
```

같은 데이터베이스에서 ARTEX 재시작, 업그레이드, 비밀 정보 교체와 겹치지 않도록
빌드를 별도로 예약합니다. 동시 빌드 중에도 일반적인 쓰기는 가능하지만, 이러한
작업은 데이터베이스를 열 때 스키마 DDL을 실행합니다. 이 DDL은 빌드와
교착 상태에 빠지거나 쓰기 작업을 그 뒤에 대기시킬 수 있습니다. 비밀 정보를
긴급히 교체해야 한다면 빌드를 취소하고 종료될 때까지 기다린 다음,
비밀 정보를 교체한 뒤 빌드를 다시 시도합니다.

스크립트를 다시 실행할 때 정의가 일치하는 유효한 인덱스가 있으면 이를 허용하고,
정의가 충돌하거나 빌드가 중단된 상태라면 중지합니다. 설치 프로그램과 동일한
데이터베이스 및 `search_path`를 사용해 확인된 `assets` 테이블의 인덱스를 검사합니다.

```sql
SELECT format('%I.%I', n.nspname, c.relname) AS qualified_index,
       i.indisvalid, i.indisready, pg_get_indexdef(i.indexrelid)
FROM pg_index i
JOIN pg_class c ON c.oid = i.indexrelid
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE i.indrelid = 'assets'::regclass AND c.relname = 'idx_av2_ip_inet';
```

롤백하거나 복구할 때 행이 반환되지 않거나, 빌드가 진행 중이거나, 정의가
`assets USING gist (try_inet(ip) inet_ops) WHERE ip IS NOT NULL`과 다르면 중지합니다.
그렇지 않으면 트랜잭션 밖에서 `DROP INDEX CONCURRENTLY <qualified_index>`를 실행합니다.
위에서 반환된 `qualified_index` 전체 값을 스키마와 따옴표까지 포함해 대입합니다.
실패한 빌드를 다시 시도하려면 스크립트를 다시 실행합니다.
