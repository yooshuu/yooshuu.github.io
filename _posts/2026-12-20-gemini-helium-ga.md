---
title: "Gemini Helium 정식 출시, 1M 토큰 통합 문맥과 다섯 단계 사고 수준을 갖춘 Gemini API 모델"
date: 2026-12-20 06:00:00 +0900
description: "Google이 2026년 12월 18일 Gemini API에 gemini-helium을 정식 출시했습니다. 입력·사고·출력이 함께 쓰는 1M 토큰 문맥, 새 minimal 사고 수준, 영상과 PDF 처리 기본값의 변화, 옮길 때 고칠 코드를 정리합니다."
tags: [AI, AI 에이전트, Gemini]
ai_assisted: true
---

Google은 2026년 12월 18일 Gemini API 변경 이력에 새 모델 Gemini Helium(`gemini-helium`)의 정식 출시(GA)를 올렸습니다. 이 모델은 `gemini-4-hydrogen`의 뒤를 잇고, 무료 등급과 유료 등급 모두에서 Interactions API와 `generateContent`로 부를 수 있습니다. 모델 이름만 바꾸면 되는 부분도 있지만, 영상과 PDF를 다루는 기본값과 일부 요청 매개변수가 달라져 코드를 함께 살펴야 합니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 상태는 정식 출시(Stable)이며, 모델 코드는 `gemini-helium` 하나입니다.
- 입력·사고·출력 토큰이 1,048,576토큰 문맥 하나를 함께 씁니다. 요청당 기본 출력 한도는 65,536토큰입니다.
- 사고 수준은 `minimal`부터 `xhigh`까지 다섯 단계이고, 기본값은 `high`입니다.
- 영상은 기본으로 `"auto"` 처리되어 짧은 영상은 정적, 긴 영상은 에이전트 방식으로 읽습니다.
- 명시적 캐싱과 `temperature`·`top_p`·`top_k` 설정은 지원하지 않습니다.
</div>

{% include why.html q="긴 영상을 모델에 넣을 때 모든 프레임을 한꺼번에 넣지 않는 이유는 무엇일까?" a="Gemini API 문서에 따르면 정적 처리는 영상을 **초당 1프레임**으로 잘라 한 번에 문맥에 넣습니다. 영상이 길수록 문맥이 그만큼 많이 찹니다. 에이전트 처리는 모델이 먼저 자막을 확인한 뒤 질문에 필요한 구간의 화면만 골라 불러옵니다. 문서는 이 방식이 영상 입력 토큰을 **최대 88%** 줄이면서 문맥 창을 채우지 않고, 긴 영상에서 품질이 약 7% 높다고 설명합니다. 다만 짧은 영상이나 넓은 질문에서는 지연과 토큰이 오히려 늘 수 있어서, 길이에 따라 방식을 나누는 `auto` 모드가 생겼습니다." %}

## 1. Helium이 맡는 자리와 기본 사양

Google 문서는 Helium을 대량 작업, 병렬 하위 에이전트, 컴퓨터 사용, 코딩, 지식 작업을 위한 모델로 소개합니다. Hydrogen을 바탕으로 만들었고, 속도와 출력 효율을 높였다고 밝혔습니다. 다만 이 개선을 보여 주는 벤치마크 수치는 문서에 없습니다.

| 항목 | 내용 |
| --- | --- |
| 입력 | 텍스트, 이미지, 영상, 오디오, 문서(PDF, Office, OpenDocument) |
| 출력 | 텍스트 |
| 문맥 창 | 입력과 출력을 합쳐 1,048,576토큰 |
| 지원 기능 | 코드 실행, 컴퓨터 사용, 파일 검색, 함수 호출, 구조화된 출력, Google 검색·지도 그라운딩, URL 컨텍스트 |
| 프리뷰 기능 | 도구 검색(Tool retrieval) |
| 지원하지 않는 기능 | 오디오 생성, 이미지 생성, Live API |

문서는 쓰임새에 따라 다른 모델과 나눠 쓰라고 안내합니다. 어려운 설계와 디버깅에는 Gemini Carbon, 복잡한 소프트웨어 엔지니어링에는 Gemini Neon, 1초 미만 지연이 필요한 분류와 라우팅에는 Gemini 3.5 Flash-Lite를 권합니다. 한 세션 안에서 계획 단계는 Neon이나 Carbon에, 실행 단계는 Helium에 맡기고 `previous_interaction_id`로 잇는 구성도 예로 듭니다.

## 2. 하나로 합친 토큰 창과 다섯 단계 사고 수준

Helium에서는 입력, 사고, 출력 토큰이 1,048,576토큰짜리 창 하나를 나눠 씁니다. Gemini 3.8 Flash까지는 입력 1M, 출력 64K 예산이 따로 있었습니다. 출력의 기본값이자 상한은 스트리밍과 비스트리밍 모두 65,536토큰이며, 더 긴 출력이 필요하면 `background`를 `true`로 두고 `max_output_tokens`를 65,536보다 크게 잡습니다. 최신 SDK에서는 클라이언트 쪽 이어 쓰기도 쓸 수 있습니다.

사고 수준은 `generation_config`의 `thinking_level`로 정합니다.

| 값 | 용도 |
| --- | --- |
| `minimal` | 새로 추가된 단계입니다. 사고를 거의 끄고 지연을 가장 줄여 대화, 추출, 분류에 씁니다. |
| `low` | 비용과 지연에 민감한 대량 처리에 씁니다. |
| `medium` | 대화형 코딩, UI 시제품, 도구 호출처럼 빠른 응답이 필요할 때 씁니다. |
| `high` | 기본값입니다. 복잡한 코딩과 에이전트 작업을 포함한 대부분의 작업에 권장됩니다. |
| `xhigh` | 가장 깊게 추론하며, 지연과 토큰이 더 듭니다. |

Gemini 3.8 Flash에서 옮겨 오는 경우 기본 사고 수준이 `medium`에서 `high`로 바뀐다는 점도 문서에 적혀 있습니다.

## 3. 영상과 PDF를 읽는 기본값의 변화

동기 요청에서 영상 파트의 `processing`을 비워 두면 이제 `"auto"`가 기본입니다. 서버가 길이를 보고 짧은 영상은 정적 처리로, 긴 영상은 에이전트 처리로 보내므로 클라이언트가 영상 길이를 따질 필요가 없습니다. 몇 분을 기준으로 나누는지는 문서에 나와 있지 않습니다. 직접 고르려면 `"static"`이나 `"agentic"`을 지정합니다. `background: true` 요청, 직접 REST 호출, 오래된 SDK에서 값을 비우면 `"static"`으로 처리되므로 `"auto"`를 명시해야 합니다.

PDF는 처리 옵션을 비우면 288 DPI로 렌더링한 페이지 이미지(`page_image`)만 보내고, 따로 뽑은 텍스트는 넣지 않습니다. 문서에 따르면 모델은 렌더링된 이미지에서 글자를 시각적으로 읽습니다. 추출 텍스트도 함께 넣으려면 `content_layers`를 `["page_image", "page_text"]`로 지정하며, 이때 추출 텍스트 토큰이 과금됩니다.

## 4. 옮길 때 고쳐야 할 코드

Gemini 4 계열(Hydrogen, Carbon, Neon, Argon)에서 옮길 때는 요청 스키마가 같아 모델 ID만 바꾸면 됩니다. 다음 항목은 모든 사용자가 확인해야 합니다.

- **명시적 캐싱 제거**: `cached_content` 필드와 `cachedContents`, `caches.create` 호출을 지웁니다. 4,096토큰 이상인 프롬프트에는 암시적 캐싱이 기본으로 적용되고, 캐시 적중 시 입력 토큰이 95% 할인됩니다.
- **샘플링 매개변수 제거**: 범위 안의 `temperature`와 `top_p` 값은 무시되고, 범위를 벗어나면 `400` 오류가 납니다. `top_k`는 Interactions API에서 값과 관계없이 `400` 오류를 돌려줍니다.
- **도구 호출 방식**: 선언된 도구 없이 JSON 형태의 도구 호출을 텍스트로 출력하게 하면 `MALFORMED_FUNCTION_CALL`이 날 수 있습니다. 네이티브 함수 호출이나 구조화된 출력을 씁니다.
- **상태 유지**: 상태 없는 `step_list` 세션에서는 `thought`, `processing_call`, `processing_result` 단계를 다음 턴에 그대로 다시 보내거나, 상태 유지 모드에서 `previous_interaction_id`를 씁니다.

Gemini 3.8 Flash 이하에서 옮기는 경우에는 `max_output_tokens`를 낮게 잡아 둔 코드를 없애거나 65,536으로 올리라고 문서는 안내합니다. 이전 모델의 지원 종료 일정은 이번 문서에 나와 있지 않습니다.

## 참고 자료

- [Gemini API, Release notes (2026-12-18)](https://aistudio.google.com/docs/changelog)
- [Gemini API, What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium)
- [Gemini API, Gemini Helium 모델 페이지](https://aistudio.google.com/docs/models/gemini-helium)
- [Gemini API, Video understanding](https://aistudio.google.com/docs/video-understanding)
