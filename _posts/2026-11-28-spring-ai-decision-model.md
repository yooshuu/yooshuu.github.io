---
title: "Spring AI 2.1의 DecisionModel, 예·아니오와 선택지를 확률로 돌려주는 새 모델 API"
date: 2026-11-28 06:00:00 +0900
description: "Spring AI 2.1에 정해진 답 가운데 하나를 확률과 함께 고르는 DecisionModel API가 들어왔습니다. 질문 유형과 응답 구조, 지원 제공자, 이를 가드레일과 평가에 쓰는 커뮤니티 라이브러리 Decision Extensions 0.5.0을 정리합니다."
tags: [AI, AI 에이전트, Spring AI, Java]
ai_assisted: true
---

Spring AI 2.1.0은 2026년 11월 20일 정식(GA) 버전으로 나왔고, 새 기능 가운데 하나로 `DecisionModel` API가 들어 있습니다. Spring 블로그는 11월 26일 "Decision Models in Spring AI 2.1: Yes, No, and How Sure"에서 이 API의 쓰임새와 함께, 이를 가드레일과 평가에 쓰는 커뮤니티 라이브러리 Spring AI Decision Extensions 0.5.0을 소개했습니다. `DecisionModel`은 채팅 모델이 아니라, 미리 정한 답 가운데 하나를 확률과 함께 돌려주는 모델 인터페이스입니다.

<div class="summary" markdown="1">
**한눈에 보기**

- Spring AI 2.1.0 GA에 `DecisionModel` API가 들어왔고, Ollama, OpenAI, System One 구현을 제공합니다.
- 질문은 `YesNoQuestion`, `ChoiceQuestion`, `ScoreQuestion` 세 가지이며, 답은 문자열이 아니라 확률이 붙은 타입으로 돌아옵니다.
- 가드레일, 판정(judge), 자체 수정 기능은 커뮤니티 프로젝트인 Decision Extensions 0.5.0에 있고, 첫 릴리스라 API가 바뀔 수 있습니다.
</div>

{% include why.html q="LLM으로 분류를 하려면 채팅 모델에 물어보면 되는데, 따로 결정 모델 API를 두는 이유는 무엇일까?" a="Spring 블로그에 따르면 애플리케이션은 예·아니오, 분류, 점수처럼 정해진 결과 가운데 하나만 필요한 경우가 많습니다. 채팅 모델을 쓰면 자유로운 문장으로 나온 답을 애플리케이션이 다시 그 타입으로 바꿔야 합니다. `DecisionModel`은 정해진 결과와 그 확률을 타입으로 돌려주므로, 문장을 만들거나 해석하는 단계 없이 모델의 출력을 바로 분기 조건에 쓸 수 있습니다. 블로그는 답을 지어내야 하거나 결과가 열려 있는 질문, 여러 단계의 추론, 글로 된 설명이 필요한 일에는 여전히 채팅 모델이 낫다고 밝힙니다." %}

## 1. 질문을 타입으로 정의하는 구조

`DecisionModel`의 입력은 `DecisionPrompt`입니다. 빌더에 판단할 대상과 이름 붙은 질문을 하나 이상 넣고, 필요하면 `DecisionOptions`로 모델 같은 옵션을 정합니다. 판단할 대상은 `text(...)` 같은 일반 텍스트 말고도 필드 묶음이나 대화 메시지 목록으로 줄 수 있습니다.

질문 유형은 세 가지입니다.

| 질문 클래스 | 묻는 것 | 돌아오는 답 |
| --- | --- | --- |
| `YesNoQuestion` | 예 또는 아니오 | `YesNoAnswer` |
| `ChoiceQuestion` | 이름과 설명을 붙인 선택지 가운데 하나 | `ChoiceAnswer` |
| `ScoreQuestion` | 순서가 있는 단계 가운데 어디에 해당하는지 | `ScoreAnswer` |

공식 문서의 예시는 고객 메시지 하나에 "결함을 신고했는가", "어떤 주제인가", "얼마나 만족하는가"라는 세 질문을 한 번의 호출로 묻습니다. 응답인 `DecisionResponse`에서 `getYesNo("defect").isYes()`, `getChoice("topic").getValue()`, `getScore("satisfaction").getNearestLevel()`처럼 질문 이름으로 답을 꺼냅니다. `DecisionQuestion`과 `DecisionAnswer`는 sealed 인터페이스라서 Java의 `switch` 식으로 모든 경우를 빠짐없이 다뤘는지 컴파일러가 확인할 수 있습니다.

모델이 어떤 질문에 답하기를 거부하면 그 답은 `RefusalAnswer`가 되고 `isRefused(name)`가 참을 돌려줍니다. 거부는 호출 전체를 실패로 만들지 않지만, 거부된 질문에 타입별 getter를 부르면 `IllegalStateException`이 납니다.

## 2. 확률과 임계값

답마다 확률이 붙는 것이 이 API의 핵심입니다. `YesNoAnswer.isYes()`는 확률이 0.5 이상이면 참이고, `isYes(double threshold)`로 기준을 직접 정할 수 있습니다. `ChoiceAnswer`는 `getRankedOptions()`로 가능성이 높은 순서의 전체 선택지를 보여 줍니다. `ScoreAnswer`에서는 동작을 정할 때 가장 가능성이 높은 단계를 주는 `getNearestLevel()`을 쓰라고 문서가 안내합니다.

블로그는 확률로 경로를 나누는 예를 듭니다.

- 확률 0.9 이상이면 자동으로 처리합니다.
- 0.4에서 0.9 사이면 사람에게 넘깁니다.

공식 문서는 확률이 정답을 보장하지 않으며, 다른 모델이나 다르게 표현한 질문 사이에서는 서로 비교할 수 없다고 경고합니다. 임계값은 실제 데이터로 시험해 정하고, 실수의 비용이 큰 곳에서는 사람이 검토하거나 안전한 기본값으로 돌아가도록 하라고 권합니다. 선택지 확률이 비슷하게 갈리거나 0.5 근처에 머무르면 질문을 다시 쓰라는 안내도 있습니다.

## 3. 제공자와 Spring AI 안에서의 쓰임

현재 제공되는 구현은 다음과 같습니다.

| 제공자 | 설정 |
| --- | --- |
| Ollama | API 키 없이 로컬에서 실행. Ollama 0.40.4 이상과 `spring-ai-starter-model-ollama` 스타터 필요, 기본 모델 `d1-omni:600m` |
| OpenAI | `spring.ai.openai.decision` 아래에서 설정 |
| System One | `spring.ai.model.decision=systemone`과 API 키 설정 |

스타터를 넣으면 `DecisionModel` 빈이 자동으로 구성됩니다. 결정 호출은 `gen_ai.client.operation` 관측(observation)에 `decision`이라는 작업 이름으로 기록됩니다.

Spring AI는 이 API를 자체 기능에도 씁니다. RAG에서는 `DecisionDocumentReranker`가 검색된 문서의 순서를 다시 매기고, `DecisionDocumentFilter`가 프롬프트 주입, 모순, 관련성을 검사합니다. 도구 검색에서는 `DecisionToolIndex`가 요청에 맞는 도구를 고르며, 맞는 도구가 없다고 알려 줄 수도 있습니다.

## 4. Decision Extensions 0.5.0의 가드레일과 판정

Spring AI Decision Extensions는 `DecisionModel` 위에 만든 커뮤니티 프로젝트이고, 0.5.0이 첫 릴리스입니다.

`DecisionGuardrailAdvisor`는 사용자 입력이 채팅 모델에 가기 전과 모델 출력이 나온 뒤에 내용을 검사합니다. 기본 위험 항목은 탈옥 시도, 신체적 위해, 불법 행위 지원, 자해입니다. 기본 임계값에서는 점수가 0.70을 넘으면 BLOCK 또는 SUPPORT, 0.35를 넘으면 REVIEW로 처리합니다. 블로그는 입력용과 출력용 가드레일을 별도 advisor로 두어 차단된 메시지가 세션 메모리에 남지 않게 하라고 권하며, 어느 구성도 도구 호출 인자와 도구 결과는 검사하지 않는다고 밝힙니다. 차단된 응답에는 Spring AI 2.1에 새로 들어온 `GuardrailRefusal` 표시가 붙어, 뒤따르는 처리에서 거부를 알아볼 수 있습니다.

`DecisionJudge`는 평가 기준마다 타입 있는 질문과 임계값을 두고 한 번의 호출로 평가해, `passed()`와 `feedback()`을 가진 `DecisionVerdict`를 돌려줍니다. `DecisionSelfRefineAdvisor`는 판정에서 떨어진 응답을 피드백과 함께 다시 생성하게 하며, `maxRepeatAttempts`로 재시도 횟수를 제한합니다. 블로그에 따르면 이 피드백은 어느 기준에서 떨어졌는지는 알려 주지만, 채팅 모델 기반 판정처럼 응답의 어느 부분이 틀렸는지 설명하지는 않습니다.

기존 Spring AI TypeSafe 프로젝트는 보관(archive) 처리될 예정이고, 그 기능은 Spring AI 본체와 Decision Extensions로 옮겨졌습니다. 이전 안내에 따르면 `TypeSafeClient`는 `SystemOneDecisionModel`이 되고, `JevJudge` 같은 `Jev*` 클래스는 `DecisionJudge` 같은 `Decision*` 클래스로 이름이 바뀝니다.

## 참고 자료

- [Spring 블로그, "Decision Models in Spring AI 2.1: Yes, No, and How Sure" (2026-11-26)](https://spring.io/blog/2026/11/26/spring-ai-decision-models-guardrails-judges)
- [Spring 블로그, "Spring AI 2.1.0 GA and 2.0.3 GA Available Now" (2026-11-20)](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now)
- [Spring AI 참고 문서, Decision Models](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/models/decision.html)
