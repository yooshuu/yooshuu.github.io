---
title: "Hugging Face, 에이전트 하네스에 맞춰 모델을 다듬는 harness adapter 공개"
date: 2026-11-23 06:00:00 +0900
description: "Hugging Face가 Qwen3.8-27B를 pi, OpenCode, Hermes Agent 세 하네스 안에서 강화학습으로 다듬은 LoRA 어댑터와 그 학습 방법을 공개했습니다. 학습 구조와 과제 데이터, 벤치마크 결과, 세 어댑터를 합친 super-adapter를 정리합니다."
tags: [AI, AI 에이전트, Hugging Face, LoRA]
ai_assisted: true
---

에이전트 하네스는 모델에 도구를 쥐여 주고 명령 실행과 파일 수정을 반복하게 하는 실행 틀입니다. Hugging Face는 2026년 11월 20일 블로그에서 "harness adapter"를 소개했습니다. harness adapter는 특정 모델과 특정 하네스 조합에 맞춰 강화학습(RL)으로 학습한 LoRA 어댑터입니다. Hugging Face는 Qwen3.8-27B용 어댑터 세 개와 이를 합친 어댑터 하나, 학습에 쓴 과제와 전체 방법을 함께 공개했습니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 기반 모델 Qwen3.8-27B의 가중치는 그대로 두고, pi, OpenCode, Hermes Agent 하네스마다 LoRA 어댑터를 하나씩 학습했습니다.
- 각 어댑터는 자기 하네스 안에서 SWE-bench Pro 어려운 문제 51개와 Terminal-Bench 2.1 모두에서 기반 모델보다 높은 점수를 냈고, 함께 푼 과제에서 도구 호출이 53~72% 줄었습니다.
- 세 어댑터를 하나로 합친 super-adapter, GGUF 파일, RL 과제, safeagents 플러그인이 Hugging Face 컬렉션으로 공개되어 있습니다.
</div>

{% include why.html q="범용 모델을 쓰면 되는데, 하네스마다 따로 어댑터를 학습하는 이유는 무엇일까?" a="Hugging Face에 따르면 모델은 모든 하네스와 작업에 최적화되어 있지 않고, 두루 잘하는 것을 목표로 만들어집니다. 그래서 모델과 하네스를 짝지어 쓰면 실제로 하는 작업에서 성능과 효율을 다 끌어내지 못합니다. 내 작업 분포로 내 하네스 안에서 RL을 하면 그 조합에서 더 정확하고 효율적인 모델을 얻을 수 있다는 것이 이 작업의 출발점입니다. 예로 든 pi 하네스의 Terminal-Bench 2.1 점수는 39%에서 55%로 올랐고, 과제당 평균 토큰은 약 2.9K에서 1.5K로 줄었습니다." %}

## 1. 하네스를 그대로 돌리며 학습하는 구조

블로그는 대부분의 RL 프레임워크가 에이전트 루프를 프레임워크 자체 인터페이스로 다시 구현해 학습한다고 설명합니다. 이번 작업은 하네스를 배포된 모습 그대로 실행합니다. 하네스와 vLLM 사이에 프록시를 두고, 모델이 실제로 만든 토큰을 기록해 그 토큰으로 학습합니다.

학습 환경은 다음과 같습니다.

| 항목 | 내용 |
| --- | --- |
| 하네스 버전 | Pi 1.5.2, OpenCode 2.2.7, Hermes Agent v0.22.6 (Docker 이미지에 미리 설치) |
| 학습 도구 | TRL의 `AsyncGRPOTrainer`, OpenEnv, Harbor |
| 어댑터 | Qwen/Qwen3.8-27B에 `all-linear` 설정으로 LoRA 부착 |
| 보상 | 검증기의 정답 여부 + 도구 효율 보너스 0.1 |
| 학습률 | 2e-5 |
| 장비 | 어댑터마다 NVIDIA B200 2장 (vLLM 서버 1장, 학습 1장) |

`AsyncGRPOTrainer`는 모든 롤아웃이 끝나기를 기다리지 않고 다음 최적화 단계로 넘어갑니다. 롤아웃 단계에서는 효율을 위해 thinking 모드를 껐습니다. 학습률은 50단계짜리 짧은 실험에서 5e-5만 뚜렷하게 나아졌지만, 더 길게 돌리자 롤아웃 길이가 무너지고 엔트로피가 오르는 불안정 신호가 보여 최종 학습에는 2e-5를 썼습니다. 학습 중에는 safeagents 도구가 수상한 도구 호출을 막았고, 세 학습을 합쳐 130만 건을 검사해 647건을 차단했습니다.

## 2. 배울 거리가 있는 과제만 고르기

학습 과제는 세 출처에서 모았습니다.

- **SWE-smith**: 실제 Python과 Go 저장소에 버그를 심고, 그 버그를 잡는 테스트를 과제의 테스트로 씁니다.
- **SWE-Gym(TaskTrove)**: 실제 GitHub 이슈와 병합된 수정을 과제로 바꿉니다.
- **Tasksmith**: Repo2RLEnv의 파이프라인으로, 병합된 PR에서 과제를 만듭니다.

모든 과제는 `openenv validate`로 검사합니다. 정답 풀이가 최고 보상을 받는지, 아무것도 하지 않으면 확실히 낮은 점수가 나오는지, 같은 풀이를 다시 돌려도 같은 보상이 나오는지를 확인합니다. Hub 후보 1,127개 가운데 858개가 통과했습니다.

검증을 통과한 과제도 배울 거리가 없을 수 있습니다. GRPO는 같은 과제의 여러 시도를 서로 비교해 점수를 매기므로, 모든 시도가 성공하거나 모두 실패하는 과제에서는 학습 신호가 생기지 않습니다. 기반 모델이 점수를 매긴 442개 과제 가운데 151개는 매번 풀었고 120개는 한 번도 풀지 못했습니다. 가끔만 푼 171개가 GRPO 학습용 과제가 되었습니다. 정리된 데이터셋 `harness-hub/agentic-coding-envs`에는 35개 저장소의 과제 871개가 들어 있고, 최종 학습에는 이 계열 과제 750개와 Termgrade 과제 300개를 섞어 썼습니다.

## 3. 벤치마크 결과

평가는 각 어댑터를 학습한 하네스 안에서 thinking을 끄고, 과제마다 한 번씩 시도해 진행했습니다. 블로그는 하네스마다 기본 설정이 달라 하네스끼리는 비교할 수 없고, 같은 하네스 안에서만 비교하라고 밝힙니다.

| 하네스 | 벤치마크 | 기반 모델 | 전용 어댑터 |
| --- | --- | --- | --- |
| pi | SWE-bench Pro (hard 51) | 39.2% | 64.7% |
| hermes | SWE-bench Pro (hard 51) | 29.4% | 43.1% |
| opencode | SWE-bench Pro (hard 51) | 35.3% | 51.0% |

Terminal-Bench 2.1 전체 89개 과제에서는 pi가 16.3%p, hermes가 14.1%p, opencode가 6.0%p 올랐습니다. 기반 모델과 어댑터가 함께 푼 과제에서 도구 호출은 SWE-bench Pro에서 56~72%, Terminal-Bench 2.1에서 53~70% 줄었습니다.

pi 어댑터를 다른 하네스에서 돌린 결과도 실렸습니다. OpenCode에서는 Terminal-Bench 2.1 점수가 44.8%에서 54.0%로 올라 OpenCode 전용 어댑터의 52.4%와 비슷했습니다. Hermes에서는 전용 어댑터가 얻은 향상의 약 3분의 2를 유지했습니다. 하네스 밖 업무 자동화 과제인 AutomationBench 300개에서는 어댑터들이 기반 모델 23.0% 근처에 머물렀고, 블로그는 hermes 어댑터(17.7%)를 빼면 차이가 오차 범위 안이라고 설명합니다.

## 4. 세 어댑터를 합친 super-adapter

세 어댑터의 가중치 변화량은 층별 코사인 유사도가 0.01~0.02로, 서로 거의 직교하는 방향이었습니다. Hugging Face는 이를 병합하기 가장 좋은 경우로 보고, PEFT의 `combination_type="cat"`으로 세 LoRA를 rank 방향으로 이어 붙였습니다. 합친 어댑터는 rank 96(3 × 32)이고, 각 변화량에 같은 가중치를 곱해 더합니다.

| 가중치 | 세 하네스 평균 (Terminal-Bench 2.1) | 과제당 도구 호출 |
| --- | --- | --- |
| 기반 모델 | 43.3% | 49.2 |
| ⅓ | 49.2% | 35.6 |
| ½ | 52.5% | 25.9 |
| 1 | 50.0% | 13.4 |

최종 super-adapter는 가중치 ½로 만들었습니다. thinking을 끈 상태에서 여섯 개 하네스·벤치마크 조합의 평균 pass@1이 39.5%에서 49.0%로 올랐습니다. thinking을 켜고 학습한 적이 없는데도, 같은 effort로 thinking을 켠 기반 모델과 비교하면 평균이 55.5%에서 63.5%로 올랐습니다. 블로그는 하네스 하나만 쓰고 thinking을 끈다면 그 하네스의 전용 어댑터를 쓰라고 권합니다.

블로그는 남은 질문도 적었습니다. thinking을 끈 어댑터가 도구 호출 전에 추론처럼 보이는 짧은 글을 쓰는 "reasoning leakage"가 관찰되었습니다. Hugging Face는 같은 토큰 예산에서 결과가 유효하다고 보면서도, 순수 thinking 모델과 thinking·non-thinking 혼합 학습에 같은 방법을 적용하는 후속 작업을 예고했습니다. 이 후속 작업은 아직 결과가 나오지 않은 계획입니다.

## 참고 자료

- [Hugging Face 블로그, "Introducing harness adapters: adapt your favorite model to your harness to improve performance and cost" (2026-11-20)](https://huggingface.co/blog/harness-adapters-at-scale)
