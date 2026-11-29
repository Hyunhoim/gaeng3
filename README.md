<h1><img src="docs/readme/ai-festival-logo.webp" width="150" alt="미래에셋증권 AI Festival 로고" valign="middle" /> 금융상품 AI Agent · gaeng3</h1>

## Overview

미래에셋증권 AI Festival에 제출한 **금융상품 검색 Agent**입니다. 자연어로 질문하면 국내채권, 국내·해외 ETF·ETN, 공모펀드를 찾아 비교하거나 집계합니다. 답변에는 어떤 데이터를 썼는지와 그 기준일을 함께 표시합니다.

## Features & Demo

### 자연어로 순위 검색과 비교

“국내 ETF를 순자산 큰 순으로 2개 보여줘”라고 물으면 상품군과 정렬 기준, 결과 개수를 먼저 정한 뒤 조회합니다. 조건에 맞는 상품을 찾거나 여러 상품의 지표를 비교·집계할 수도 있습니다.

![국내 ETF 순자산 검색의 요청, 답변, 데이터 기준일과 검증 단계](docs/readme/api-response.webp)

*제출용 API 명세에서 가져온 예시입니다. `GET /answer`의 답변과 근거, 실행 기록을 볼 수 있습니다.*

### 출처가 확인되는 답변

상품 데이터에서 구할 수 있는 수치는 SQLite와 Python으로 계산한 뒤 독립 검증기로 확인합니다. 구성종목이나 테마를 물으면 승인 문서를 찾아보고, 문서에 나온 상품 ID를 공식 DB와 대조합니다. 조회 조건이 빠졌다면 먼저 필요한 내용을 되묻습니다. [API 명세](docs/평가용_API_서버_정보.md)

## Architecture

```mermaid
flowchart TD
    subgraph PLAN["1. 요청 검사와 질의 계획"]
      A["GET /answer · 질문 ID와 질문"] --> B{"요청 형식·지원 범위 검사"}
      B -->|"형식 오류"| Z["입력 오류 응답"]
      B -->|"지원 범위 밖"| U["미지원 응답"]
      B -->|"처리 대상"| C["상품군·코드·수치·기간 등 명시 조건 고정"]
      C --> D["HCX-007이 의도와 의미 구조 제안"]
      D --> E["서버가 원문과 지원 필드에 대조"]
      E -->|"허용된 미해결 표현"| K["KURE-v1 스키마 검색으로 지원 필드 연결"]
      E --> Y{"실행에 필요한 조건이 확정됐는가?"}
      K --> Y
      Y -->|"아니요"| Q["조건을 되묻는 응답"]
      Y -->|"예"| T["서버가 타입이 정의된 QueryPlan 확정"]
    end

    subgraph SEARCH["2. 검색과 근거 확인"]
      T --> S["SQLite·Python으로 공식 상품 조회·비교·집계"]
      T -->|"문서 근거 필요"| P["KURE-v1·BM25로 승인 문서 검색"]
      P --> I["문서 후보와 공식 DB 상품 ID 대조"]
      S --> V{"상품·수치·기간·출처 검증"}
      I --> V
      V -->|"검증 완료·일치 상품 없음"| N["검색 결과 없음"]
      V -->|"근거가 충분하지 않음"| F["확인 불가"]
    end

    subgraph RESPONSE["3. 답변 확정"]
      V -->|"검증된 결과 있음"| R["서버가 상품·수치·출처를 담은 본문 확정"]
      R --> H["본문 해시와 모델이 덧붙일 문구 검증"]
      H --> O["답변·근거·실행 기록 반환"]
      U --> O
      Q --> O
      N --> O
      F --> O
    end
```

위 흐름도는 HCX-007과 승인 문서 색인을 켠 제출 환경을 기준으로 그렸습니다. [Agent 처리 순서](src/fastapi_backend/README.md#4-답변-처리-순서)

## Tech Stack

| 영역 | 기술 |
| --- | --- |
| API·실행 | Python 3.12, FastAPI, Pydantic, SQLite |
| 질의 해석 | HyperCLOVA X HCX-007, 타입이 정의된 QueryPlan |
| 근거 검색 | KURE-v1, BM25, SQLite FTS, RDF/Turtle |
| 배포·검증 | Docker Compose, pytest, SHA-256 릴리스 매니페스트 |

## How to Run

Ubuntu 22.04/24.04 x86_64, Docker Engine 24 이상, Docker Compose v2, 주최 측 원천 XLSX 8개가 필요합니다. 원천 XLSX는 따로 준비해야 합니다.

```bash
git clone https://github.com/Hyunhoim/gaeng3.git
cd gaeng3
cp src/fastapi_backend/.env.example src/fastapi_backend/.env
# .env의 FINANCE_RAW_DATA_DIR에 원천 XLSX 디렉터리를 지정합니다.
./compose.sh up --detach --wait
curl --fail http://127.0.0.1:18001/health
```

```bash
curl --get http://127.0.0.1:18001/answer \
  --data-urlencode 'question_id=Q-001' \
  --data-urlencode 'question=국내 ETF를 순자산 큰 순으로 2개 보여줘'
```

제출 때처럼 LLM과 승인 문서 색인을 켜려면 재현 가이드의 절차를 따릅니다. [평가 환경 재현 가이드](src/fastapi_backend/README.md#62-평가-구성-실행)

## Appendix

### 제출용 내부 검증

기술제안서 3.6절에 실은 팀 내부 QA 결과입니다. **Outcome Exact**는 처리 상태와 결과 상품 집합이 모두 맞은 비율입니다. **상품 micro F1**은 전체 문항의 상품 단위 판정을 모아 계산합니다.

| 검증 구간 | 문항 | Outcome Exact | 상품 micro F1 |
| --- | ---: | ---: | ---: |
| Phase 3 최초 블라인드 | 600 | 59.17% | 72.84% |
| Phase 3 동일 세트 회귀 | 600 | 87.17% | 90.23% |
| Phase 4 최초 블라인드 | 1,000 | 14.80% | 11.44% |
| Phase 4 동일 세트 회귀 | 1,000 | 89.38% | 86.20% |
| Phase 5 최초 블라인드 | 105 | 78.29% | 77.14% |
| Phase 6 최초 블라인드 | 150 | 95.33% | 90.78% |

Phase마다 문항 구성과 난도가 다릅니다. 동일 세트 회귀는 정답 공개 후 고친 기능을 같은 문항으로 다시 확인한 결과입니다. 평가에는 2026-08-24에 배포된 공식 상품 데이터를 썼습니다. 외부 근거로는 12개 발행 주체의 승인 문서 258건을 사용했습니다.

[기술제안서 PDF](docs/기술_제안서.pdf) · [데이터·재현 부록](docs/기술_제안서_부록.md) · [Agent 개발 문서](src/finance_agent/README.md) · [제출 원본 커밋](https://github.com/Hyunhoim/gaeng3/tree/065f179e3d2f54e5f991b6ed5dabd47262b36b96)
