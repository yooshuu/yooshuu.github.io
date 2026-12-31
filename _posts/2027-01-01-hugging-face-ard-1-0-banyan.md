---
title: "Agentic Resource Discovery 1.0과 Banyan, 에이전트가 공개 데이터 12만 5천여 개 변수를 검색으로 찾는다"
date: 2027-01-01 06:00:00 +0900
description: "Hugging Face 블로그가 2026년 12월 30일 에이전트용 검색 프로토콜 ARD 1.0과 이를 쓰는 데이터 검색 서비스 Banyan을 소개했습니다. ARD 1.0에서 정리된 세 가지 구성, 데이터 설명 형식 OKF, Banyan의 동작과 측정 결과를 정리합니다."
tags: [AI, AI 에이전트, Hugging Face, MCP]
ai_assisted: true
---

Hugging Face 블로그가 2026년 12월 30일 Agentic Resource Discovery(ARD) 1.0과 데이터 검색 서비스 Banyan을 소개했습니다. ARD는 에이전트가 MCP 서버, Agent Skill 같은 외부 기능을 실행 중에 검색해 찾도록 정한 프로토콜이고, 1.0에서 이 검색 대상이 데이터까지 넓어졌습니다. Banyan은 SEC, World Bank, Eurostat, US Census 등의 공개 변수 12만 5천여 개를 설명해 두고, 에이전트가 숫자는 발행처에서 직접 가져오게 하는 서비스입니다.

<div class="summary" markdown="1">
**한눈에 보기**

- ARD 명세 v1.0은 2026년 12월 17일 자로 상태가 Release이며, Hugging Face 블로그는 12월 30일 1.0 도달을 알렸습니다.
- 1.0은 AI Catalog 항목 모델, JSON-LD로 여는 어휘, 출처를 남기는 연합 검색이라는 세 가지 구성으로 정리되었습니다.
- 데이터는 Open Knowledge Format(OKF)으로 설명하며, 변수가 무엇을 재는지, 단위와 주의점, 출처, 조회 방법을 Markdown과 frontmatter로 적습니다.
- Banyan은 Hugging Face Space로 올라왔고 기존 Hugging Face Discover 엔드포인트와 연합되었으며, MCP 주소는 API 키 없이 쓸 수 있습니다.
- 18개 질문 측정에서 평균 소요 시간이 65%, 토큰이 56%, 평균 추론 비용이 50% 줄었다고 Hugging Face가 밝혔습니다.
</div>

{% include why.html q="에이전트가 쓸 도구를 설정 파일에 미리 적어 두지 않고 검색으로 찾는 이유는 무엇일까?" a="ARD 명세에 따르면 지금은 대부분의 LLM이 **모든 도구 설명을 컨텍스트 창에 넣고 고르는데, 이 방식은 규모가 커지면 버티지 못합니다**. 에이전트가 수천, 수백만 개로 늘어나면 하나하나 설치하거나 하드코딩할 수도 없습니다. ARD는 고르는 일을 LLM 바깥의 검색 서비스로 옮겨, 대표 질의나 발행자 정보 같은 신호를 컨텍스트 토큰을 쓰지 않고 활용하게 합니다." %}

## 1. ARD 1.0에서 정리된 세 가지 구성

Hugging Face는 2026년 6월 `hf discover`와 함께 ARD를 처음 소개했고, 이번 1.0에서 프로토콜을 다음 세 가지 구성으로 안정화했습니다.

| 구성 | 내용 |
| --- | --- |
| 하나의 항목 모델 | 모든 ARD 항목과 검색 결과가 AI Catalog(`ai-catalog.json`) 항목입니다. 발행자에 묶인 `urn:air` 식별자, 여러 버전 해석, 기여자 신원·출처·준수 증명을 담는 `trustManifests`를 공유합니다. |
| JSON-LD로 여는 어휘 | 기본 형식은 간결하게 두고, `@context`로 통계표와 재무 개념을 위한 `okf:*` 같은 분야별 필드를 붙입니다. 레지스트리는 핵심 명세를 바꾸지 않고 이 필드로 색인하고 거릅니다. |
| 출처를 남기는 연합 | 레지스트리는 기본으로 HTTP `POST /search`를 제공하고, 상위 서비스로 질의를 넘기면서 `source` 표시를 유지하며 자격 증명은 경계마다 따로 둡니다. |

명세는 항목의 `type`을 미디어 타입 문자열로 정합니다. `application/mcp-server-card+json`, `application/a2a-agent-card+json`, `application/agent-skills+md` 등이 표준으로 인정되는 값이고, 명세는 이 타입들의 IANA 정식 등록이 아직 진행 중이라고 적었습니다. 연합 방식은 검색 요청의 `federation` 값으로 고릅니다. 기본값 `auto`는 상위 레지스트리 결과를 합쳐 돌려주고, `referrals`는 다른 레지스트리 목록을 함께 주며, `none`은 자기 색인만 찾습니다. 결과의 `score`는 0~100의 관련도이며, 명세는 이 값을 신뢰나 안전 등급으로 해석하면 안 된다고 못박았습니다.

## 2. 데이터를 설명하는 OKF

항목이 미디어 타입으로 구분되므로, MCP 서버를 찾아 주는 같은 검색 계층이 데이터셋도 찾아 줄 수 있습니다. 블로그는 MCP가 도구를, Skill이 지시를 설명하듯 OKF는 데이터를 설명한다고 소개합니다. 블로그에 실린 SEC 레코드 예시는 frontmatter에 `taxonomy: us-gaap`, `concept: ResearchAndDevelopmentExpense`, 단위, 대표 질의를 적고, 본문에 조회 URL 템플릿과 주의점을 둡니다. 주의점에는 CIK를 10자리로 0을 채우라는 것, 회계연도가 달력과 다른 회사는 `frame` 대신 10-K·20-F 보고서를 고르라는 것이 들어 있습니다.

블로그의 시연 질문은 "Apple이 2023년에 스페인 전체보다 R&D에 더 많이 썼는가"입니다. 에이전트는 SEC나 World Bank 연결 도구 없이 Banyan의 `search_datasets` 도구로 OKF 레코드를 받은 뒤, SEC XBRL API와 World Bank API를 직접 호출했습니다. 결과는 Apple 2023 회계연도 R&D 299억 1,500만 달러, 스페인은 GDP 1조 6,190억 달러의 1.49%인 약 242억 달러로, 차이는 약 57억 달러였습니다.

## 3. Banyan의 구성과 측정 결과

블로그는 Banyan을 텍스트 구절 대신 데이터 출처의 설명을 가져오는 검색 증강 생성이라고 설명합니다. `huggingface/banyan-search` Space는 12만 5천여 개 문서 색인 전체를 일반 CPU Space에서 돌리며, `BAAI/bge-small-en-v1.5`와 미리 계산한 float16 벡터를 메모리에 올려 MCP 도구와 ARD `POST /search`를 함께 제공합니다. 외부 API 키가 필요 없고 질의는 Space 밖으로 나가지 않습니다. 원래 배포처인 banyan.neuralweb.dev는 같은 ARD 1.0 프로토콜에 작은 리랭커를 더해 정밀도를 높였습니다.

Hugging Face가 밝힌 측정은 공개 데이터를 다루는 다단계 질문 18개를 모델마다 5번씩, 설정별 720회 시도한 결과입니다.

| 항목 | 검색 없음 | Banyan 사용 |
| --- | --- | --- |
| 평균 소요 시간 | 130.8초 | 45.9초 |
| 캐시되지 않은 입력과 출력 토큰 | 4만 1,200개 | 1만 8,300개 |
| 평균 추론 비용 | 4.30센트 | 2.15센트 |

여러 턴에 걸친 누적 입력 토큰은 83% 줄었고, 시험한 모든 모델에서 정확도가 같거나 올라갔다고 블로그는 적었습니다. 블로그에 따르면 효과는 작은 오픈 가중치 모델에서 더 큽니다. 어느 발행처가 어떤 지표를 어떤 표 코드로 갖고 있는지를 모델 가중치에 담아 둘 필요가 없고, 새 출처를 넣을 때 다시 학습하지 않아도 되기 때문입니다.

## 4. 담긴 데이터와 쓰는 방법

현재 Banyan의 변수는 US Census 48,299개, 여러 나라 통계청 20,623개, Census 사업체 통계 15,668개, Data Commons 15,097개, SEC EDGAR 8,000여 개, Eurostat 7,559개 순으로 많습니다. NOAA ERDDAP 해양 데이터, World Bank, UN SDG, Federal Reserve G.17, US Treasury도 들어 있습니다.

블로그가 안내한 사용 방법은 세 가지입니다.

- **MCP로 연결**: `https://huggingface-banyan-search.hf.space/mcp`를 원격 Streamable HTTP 서버로 추가합니다. 연합 검색이나 CLI는 `hf discover` 또는 `POST /search`로 ARD 1.0을 직접 부릅니다.
- **파일로 사용**: `huggingface/banyan-okf` 버킷의 OKF Markdown 파일을 내려받아 로컬 코딩 에이전트에 넘기거나 직접 색인합니다.
- **자체 카탈로그 운영**: 사내 데이터의 OKF를 만들어 방화벽 안에 호출자별 권한을 적용하는 ARD 1.0 엔드포인트를 두고, Banyan과 Hugging Face Discover로 연합합니다.

블로그는 현재 규모에서는 버킷을 디스크에 동기화하는 것만으로도 잘 동작한다고 밝혔습니다. 카탈로그가 커지거나 브라우저, 모바일, 원격 MCP 클라이언트처럼 로컬 디스크를 못 읽는 환경이라면 ARD 서비스가 그 한계를 맡습니다.

## 참고 자료

- [Hugging Face 블로그, "Agentic Resource Discovery 1.0 and Banyan: Connecting Agents to the World's Open Data" (2026-12-30)](https://huggingface.co/blog/agentic-resource-discovery)
- [Agentic Resource Discovery Specification v1.0 (2026-12-17)](https://agenticresourcediscovery.org/spec/)
- [AgenticResourceDiscovery.org](https://agenticresourcediscovery.org/)
