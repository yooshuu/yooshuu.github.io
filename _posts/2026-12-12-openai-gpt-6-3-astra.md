---
title: "OpenAI GPT-6.3 Astra, 오디오·비디오를 직접 읽고 최대 24시간 추론하는 새 API 모델"
date: 2026-12-12 06:00:00 +0900
description: "OpenAI가 2026년 12월 11일 API에 GPT-6.3 Astra를 내놓고 오디오 직접 입력, 비디오 이해 도구 video_read, 베타 기능인 지속 추론(persistent reasoning)을 함께 추가했습니다. 사양과 사용 방법, GPT-6.2 Astra에서 옮길 때 바꿀 점을 정리합니다."
tags: [AI, AI 에이전트, OpenAI]
ai_assisted: true
---

OpenAI는 2026년 12월 11일 API 변경 이력에 새 모델 GPT-6.3 Astra를 올렸습니다. 이 모델은 Responses API와 Chat Completions에서 바로 쓸 수 있으며, 복잡한 코딩과 시각 디자인, 리서치 작업을 겨냥합니다. 같은 날 오디오 직접 입력, 비디오를 골라 읽는 `video_read` 도구, 한 턴에 최대 24시간을 쓰는 지속 추론 베타가 함께 나와, 모델 하나에 붙은 기능 변화가 큽니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 모델 ID는 `gpt-6.3-astra`이고, 문맥 창은 1,050,000토큰, 최대 출력은 128,000토큰입니다.
- Responses API에서는 오디오를 텍스트로 받아 적지 않고 그대로 넣어 질문할 수 있습니다.
- 새 도구 `video_read`는 모델이 비디오의 어느 구간을 볼지 스스로 골라 프레임과 소리를 읽습니다.
- 지속 추론은 베타이며, 모델에게 목표를 주고 한 턴에 최대 24시간 동안 도구를 쓰며 일하게 합니다.
- GPT-6.3 Astra는 Pro 모드와 Ultrafast 모드를 지원하지 않습니다.
</div>

{% include why.html q="AI 모델에게 한 문제를 24시간이나 붙잡게 하면 무엇이 좋을까?" a="OpenAI 문서에 따르면 지속 추론은 모델이 **자기 가정을 다시 의심하고, 앞선 시도에서 배운 것을 다음 시도에 반영하게** 하려고 만든 기능입니다. 그래서 제약 조건이 있는 일정 짜기, 디자인 다듬기, 요구 사항에 맞춰 수정안 시험하기처럼 모델이 결과를 스스로 확인할 수 있는 일에 어울린다고 설명합니다. 버그 하나를 한 번에 진단하는 식의 짧은 문제는 기존의 고정된 추론 강도가 더 낫다고 문서는 덧붙입니다." %}

## 1. 모델 사양

OpenAI 모델 페이지에 적힌 GPT-6.3 Astra의 주요 사양은 다음과 같습니다.

| 항목 | 내용 |
| --- | --- |
| 문맥 창 | 1,050,000토큰 |
| 최대 입력 | 922,000토큰 |
| 최대 출력 | 128,000토큰 |
| 지식 기준일 | 2026년 5월 18일 |
| 입력 | 텍스트, 이미지, 오디오 |
| 출력 | 텍스트 |
| 추론 강도 | `low`, `medium`, `high`, `xhigh`, `max` |
| 지원 엔드포인트 | Chat Completions, Responses, Batch |

Realtime, Assistants, 미세 조정(fine-tuning), 음성 생성, 받아쓰기 엔드포인트는 지원 목록에 없습니다. Responses API에서 쓸 수 있는 도구로는 웹 검색, 파일 검색, 코드 인터프리터, 컴퓨터 사용, MCP와 함께 새 `video_read`가 올라 있습니다.

## 2. 오디오와 비디오를 직접 읽는 방법

오디오는 `input_audio` 콘텐츠 항목으로 넣습니다. Files API에 `purpose`를 `user_data`로 올린 파일의 `file_id`를 주거나, base64 데이터 URL을 `audio_url`로 줍니다. OpenAI 문서는 받아쓰기를 거치지 않으면 말투의 변화나 배경 소리처럼 글로 옮길 때 빠지는 정보까지 모델이 잡을 수 있다고 설명합니다.

- 지원 형식: WAV, MP3, M4A, WebM, Ogg, PCM
- 녹음 하나는 최대 20분, 업로드 파일은 최대 100MiB
- 한 요청에 들어가는 디코딩된 오디오는 모두 합쳐 최대 64MiB이며, 넘으면 `audio_too_large` 오류가 납니다.
- 문맥에서는 1분에 약 600토큰을 차지합니다.

비디오는 `video_read` 도구로 다룹니다. 서버 모드에서는 Files API에 올린 영상을 `input_video_reference`로 가리키고, 도구의 `execution`을 `"server"`로 둡니다. 클라이언트 모드에서는 앱이 영상을 들고 있다가 모델이 요청하는 구간의 프레임과 오디오를 돌려줍니다. 모델은 요청마다 `start_seconds`, `end_seconds`, 초당 프레임 수, 프레임 크기, 잘라 볼 영역을 정하고, 필요하면 같은 구간을 더 촘촘히 다시 읽습니다. OpenAI는 비슷한 프레임을 묶어 인코딩해 토큰 사용량을 줄인다고 밝혔습니다. 문서 기준으로 이 도구를 지원하는 모델은 GPT-6.3 Astra뿐이며, 별도 상태 표시는 없습니다.

## 3. 베타로 나온 지속 추론

지속 추론은 Responses API 베타 기능이고, 문서에는 API가 바뀔 수 있다는 경고가 붙어 있습니다. 켜려면 세 가지를 지정합니다.

```python
response = client.responses.create(
    model="gpt-6.3-astra",
    background=True,
    input="12개 팀의 11주 리그 일정을 짜 줘...",
    tools=[{"type": "clock"}],
    reasoning={"experimental": {"persistent": {"deadline": "24h"}}},
)
```

`deadline`에 넣을 수 있는 값은 `"24h"` 하나이고, `clock` 도구를 함께 넣어야 합니다. `reasoning.effort`는 비워 둡니다. 고정 추론 강도와 지속 추론은 한 요청에서 같이 쓸 수 없습니다. 긴 작업에는 `background: true`를 권장하는데, 백그라운드 대기열에서 기다린 시간과 도구 결과를 기다린 시간도 24시간에 포함됩니다.

응답의 `output`에는 마감 시각을 담은 `reasoning_deadline` 항목과 현재 시각 알림이 들어갑니다. 다음 단계를 시작하기 전에 마감이 지나면 응답 상태는 `incomplete`가 되고, 이유는 `reasoning_deadline_exceeded`로 표시됩니다. 최종 답 뒤에 새 턴을 시작하거나 `configuration_update` 항목을 보내면 24시간이 새로 주어집니다. Conversations API, `truncation` 매개변수, Responses API의 멀티 에이전트와는 함께 쓸 수 없습니다.

## 4. GPT-6.2 Astra에서 옮길 때

OpenAI 이전 가이드에 따르면 Responses API나 Agents API에서는 `model`을 `gpt-6.2-astra`에서 `gpt-6.3-astra`로 바꾸면 되고, 나머지 설정과 도구, 추론 강도는 그대로 둬도 됩니다. 다만 Pro 모드와 Ultrafast 모드를 쓰던 설정은 손봐야 합니다.

| 쓰던 설정 | 바꿀 내용 |
| --- | --- |
| `reasoning`의 `mode: "pro"` | `mode`를 지웁니다. 표준 모드로 동작합니다. |
| Responses API의 `service_tier: "ultrafast"` | `"fast"`로 바꾸거나 빼서 프로젝트 기본값을 씁니다. |
| Agents API의 Ultrafast 에이전트 | 모델을 바꾸는 같은 요청에서 `service_tier`도 바꿉니다. 빼면 `"ultrafast"`가 남아 업데이트가 실패합니다. |

OpenAI는 새 모델로 옮기기 전에 실제 입력과 비슷한 데이터로 평가(evals)를 돌려 보라고 권합니다.

## 참고 자료

- [OpenAI API Changelog (2026-12-11)](https://developers.openai.com/api/docs/changelog)
- [OpenAI, GPT-6.3 Astra 모델 페이지](https://developers.openai.com/api/docs/models/gpt-6.3-astra)
- [OpenAI, Using the latest model: GPT-6.3 Astra](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.3-astra)
- [OpenAI, Persistent reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning)
- [OpenAI, Video understanding](https://developers.openai.com/api/docs/guides/tools-video-understanding)
- [OpenAI, Audio understanding](https://developers.openai.com/api/docs/guides/audio-understanding)
