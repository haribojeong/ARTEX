> 이 문서는 [wordlists/README.md](../../../wordlists/README.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# ARTEX에 포함된 ffuf 워드리스트

작고 엄선된 오프라인 우선 워드리스트입니다. 런타임에 SecLists를 다운로드하지 않아도 모든 배포 환경(Docker 이미지, 릴리스 zip, 로컬 체크아웃)에서 `ffuf`를 바로 사용할 수 있습니다.

| 파일 | 용도 | 이미지 경로 | 체크아웃 경로 |
|---|---|---|---|
| `common.txt` | 웹 콘텐츠 탐색 (`/FUZZ`) | `/opt/wordlists/common.txt` | `./wordlists/common.txt` |
| `api.txt` | API 경로 구성 요소 (`/api/FUZZ`) | `/opt/wordlists/api.txt` | `./wordlists/api.txt` |
| `subdomains.txt` | 가상 호스트 퍼징 (`Host: FUZZ.target`) | `/opt/wordlists/subdomains.txt` | `./wordlists/subdomains.txt` |
| `params.txt` | 매개변수 이름 (`?FUZZ=test`) | `/opt/wordlists/params.txt` | `./wordlists/params.txt` |

이미지에서 `WORDLISTS_DIR` / `FFUF_WORDLISTS_DIR`은 `/opt/wordlists`를 가리킵니다.
로컬에서 실행할 때(Docker를 사용하지 않을 때) 같은 파일은 `./wordlists/`에 있습니다.

## 이미지 용량과 라이선스

포함된 워드리스트 4개는 ARTEX를 위해 내부에서 선별한 자료입니다(재배포하는
제3자 파일이 아닙니다). 라이선스는 ARTEX와 같은 **AGPL-3.0**입니다.

| 파일 | 항목 수 | 크기(바이트) | 라이선스 | 출처 |
|---|---:|---:|---|---|
| `common.txt` | 391 | 3,091 | AGPL-3.0 | ARTEX 자체 선별 |
| `api.txt` | 964 | 10,121 | AGPL-3.0 | ARTEX 자체 선별 |
| `subdomains.txt` | 453 | 3,160 | AGPL-3.0 | ARTEX 자체 선별 |
| `params.txt` | 949 | 9,641 | AGPL-3.0 | ARTEX 자체 선별 |
| **워드리스트 소계** | **2,757** | **26,013** | | |

목록 파일에는 항목만 있고 주석 헤더는 없습니다. ffuf는 `#`만 있는 줄을 포함해
모든 줄을 시도할 단어로 읽습니다.

`Dockerfile`의 `COPY wordlists/ /opt/wordlists/`는 `fetch-seclists.sh`
(약 17 KB, AGPL-3.0)와 이 `README.md`(약 7 KB, AGPL-3.0)도 복사합니다.
`.dockerignore`는 `.cache/`, `upstream/`, `seclists/`를 제외합니다. Docker
이미지에 추가되는 전체 용량은 **약 50 KB**입니다(워드리스트 26,013바이트).

### 필요할 때 다운로드하는 원본 자료의 라이선스 (`fetch-seclists.sh`)

원본 커뮤니티 목록은 저장소, 릴리스 zip, Docker 이미지 어디에도 포함되지
않습니다. `fetch-seclists.sh`는 필요할 때 이를 다운로드해 git에서 무시하고
`.dockerignore`에서 제외하는 임시 작업 공간에 저장합니다.

| 원본 자료 | 라이선스 |
|---|---|
| `danielmiessler/SecLists` | MIT |
| `chrislockard/api_wordlist` | MIT |
| `n0kovo/n0kovo_subdomains` | GPL-3.0 |
| Assetnote (`wordlists-cdn.assetnote.io`) | Apache-2.0 (`commonspeak2-wordlists` / Assetnote 공개 워드리스트) |
| `six2dez/OneListForAll` | 원본에 라이선스 파일 없음 |
| `jhaddix` gists | 원본에 라이선스 헤더 없음 |

## 빠른 실행 예시

```bash
# 1. content discovery (fast default: first 200 lines for a deadline-safe pass)
head -n 200 /opt/wordlists/common.txt > /tmp/common-fast.txt
ffuf -u https://target/FUZZ -w /tmp/common-fast.txt \
  -mc 200,301,302,307,308,401,403 -fc 404 \
  -rate 50 -t 20 -of json -o ffuf.json

# 2. full curated run
ffuf -u https://target/FUZZ -w /opt/wordlists/common.txt \
  -mc 200,301,302,307,308,401,403 \
  -rate 50 -t 20 -of json -o ffuf.json

# 3. API surface
ffuf -u https://target/api/FUZZ -w /opt/wordlists/api.txt \
  -mc 200,201,301,302,401,403 -e .json \
  -rate 50 -t 20 -of json -o ffuf-api.json

# 4. vhost / subdomain
ffuf -u http://target -H "Host: FUZZ.target" -w /opt/wordlists/subdomains.txt \
  -mc 200,301,302 -rate 50 -t 20 -of json -o ffuf-vhost.json

# 5. parameter discovery
ffuf -u "https://target/page?FUZZ=test" -w /opt/wordlists/params.txt \
  -mc 200 -rate 50 -t 20 -of json -o ffuf-param.json
```

원시 출력을 붙여 넣지 말고 항상 `ingest_scan_output`(`ffuf-json`)으로 수집하며,
작업의 노이즈 프로필(프롬프트에 지정된 `-rate`/`-t` 옵션)을 준수합니다.

## 필요할 때 사용하는 커뮤니티 목록 단계 (`fetch-seclists.sh`)

포함된 파일은 의도적으로 작게 만들었습니다. 더 큰 규모의 점검에서는
SecLists, Assetnote, Jhaddix gists, OneListForAll, n0kovo,
chrislockard/api_wordlist의 커뮤니티 목록을 가져옵니다. 목록은 버킷별로
원래 순서를 유지하며 **중복을 제거**해 병합합니다.

```bash
./wordlists/fetch-seclists.sh --list    # inventory with sizes, no download
./wordlists/fetch-seclists.sh --check   # HEAD-check every URL, no download
./wordlists/fetch-seclists.sh --small   # fast tier, default (<1 MB)
./wordlists/fetch-seclists.sh --medium  # standard engagement tier (~55 MB)
./wordlists/fetch-seclists.sh --full    # deep tier (~400 MB: best-dns, 2m-subs, OLFA short, dir-list-big)
```

| 단계 | 콘텐츠 | API | DNS | 매개변수 |
|---|---|---|---|---|
| `--small` | seclists common + raft-small-dirs | seclists api-endpoints + api-seen-in-wild + mazen160 + apilist (objects/actions/paths/seen-in-wild) | seclists top-5k | burp-parameter-names |
| `--medium` | + raft-large-dirs/files, OLFA micro, Jhaddix content_discovery | + assetnote apiroutes (날짜가 붙은 파일) | + top-20k, n0kovo-small, Jhaddix all | + assetnote parameters (날짜가 붙은 파일) |
| `--full` | + dir-list-2.3-medium/big, OLFA short | — | + n0kovo medium/large/huge, best-dns 10M, 2m-subs, assetnote subdomains (날짜가 붙은 파일) | — |

출력 파일(임시 작업 공간에 있으며 git에서 무시됩니다. 스크립트가 다시 생성하며 커밋하지 않습니다):

- `wordlists/.cache/<tier>/<bucket>/*.txt` — 다운로드한 원본 파일
- `wordlists/upstream/<bucket>.txt` — 병합한 ffuf용 목록 (`content/api/dns/params.txt`)
- `wordlists/upstream/MANIFEST.txt` — 단계, 날짜, 고정된 리비전, 모든 원본의 URL과
  sha256, 버킷별 입력 항목 수·고유 항목 수·제거한 중복 항목 수

### 고정된 원본 자료

모든 단계의 모든 원본 자료는 스크립트에 저장된 sha256으로 검증하며,
고정된 해시가 없는 원본은 거부합니다. 따라서 실행 결과는 항상 같은 바이트로
생성되거나 `checksum mismatch` 오류로 실패합니다. 원본 데이터가 조용히
바뀌는 일은 없습니다.

- GitHub 원본(SecLists, OneListForAll, n0kovo, chrislockard)은 커밋에 고정되어 있습니다.
- Jhaddix gist 2개는 gist 리비전에 고정되어 있습니다.
- Assetnote의 `automated` 피드는 날짜가 붙은 CDN 파일(`2026_08_27`)에 고정되어 있습니다.
- Assetnote의 `manual` 파일 2개(`best-dns-wordlist.txt`, `2m-subdomains.txt`)에는
  원본의 버전 정보가 없습니다. 원본에서 파일 하나를 교체하면 새 내용을 사용하는
  대신 체크섬 검사에서 실행이 실패하며, 다른 항목은 영향을 받지 않습니다.

더 새로운 원본 데이터를 사용하려면 스크립트에서 리비전이나 파일을 해시와
함께 변경합니다(파일을 다운로드한 뒤 `sha256sum`을 실행합니다). 고정된 파일이
원본에서 사라지면 실행이 실패하고 어떤 파일인지 알려줍니다.

모든 결과는 준비 디렉터리에서 생성하며, 다운로드·체크섬 검사·병합이 모두
성공한 뒤에만 `wordlists/upstream/`으로 옮깁니다. 실행에 실패하면 이전 목록과
`MANIFEST.txt`가 그대로 유지되므로 둘은 항상 일치합니다.

```bash
ffuf -u https://target/FUZZ -w wordlists/upstream/content.txt -mc 200,301,302,401,403 -of json -o ffuf.json
```

### 고유 항목 + 대소문자 정책 (ffuf에서 병합 결과가 올바르게 유지되는 이유)

- **고유 항목은 대소문자를 구분해 정확히 일치하는 경우에만 중복으로 처리합니다**: `Admin`, `ADMIN`, `admin`은 서로 다른 세 항목이므로 모두 유지합니다. 대상은 대소문자를 구분하며(`/Admin`과 `/admin`이 서로 다른 리소스일 수 있습니다), 병합할 때는 **어느 버킷에서도 소문자 변환이나 대소문자를 무시한 통합을 하지 않습니다**.
- **처음 나온 항목을 유지하고 순서를 보존합니다**: 빈도순으로 정렬된 소스(raft, assetnote, n0kovo)의 순위가 유지되므로 일치 항목을 일찍 찾을 수 있습니다. 뒤에 오는 소스는 빠진 항목만 채우며, 중복 항목은 추가하지 않고 보고합니다.
- 정규화는 CRLF 제거, 앞뒤 공백 제거, 빈 줄 및 `#` 주석 제거로 제한합니다. 실행할 때마다 감사할 수 있도록 버킷별 `in / unique / dupes-removed (%)`와 MANIFEST를 출력합니다.
