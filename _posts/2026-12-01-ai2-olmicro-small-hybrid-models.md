---
title: "Ai2, 275M~2.7B 크기의 완전 공개 하이브리드 언어 모델 Olmicro 공개"
date: 2026-12-01 06:00:00 +0900
description: "Ai2가 같은 구조와 학습법으로 만든 작은 기본 언어 모델 다섯 개 Olmicro를 학습 데이터, 중간 체크포인트, 코드와 함께 내놓았습니다. 4:1 하이브리드 구조와 학습 단계, 성능과 공개 범위를 정리합니다."
tags: [AI, Ai2, Olmicro, Hugging Face]
ai_assisted: true
---

Ai2는 2026년 11월 30일, 275M부터 2.7B 매개변수까지 다섯 크기로 된 기본(base) 언어 모델 모음 Olmicro를 공개했습니다. Ai2에 따르면 Olmicro는 모든 크기가 같은 구조, 같은 데이터, 같은 학습법을 쓰고, 가중치뿐 아니라 학습 데이터와 중간 체크포인트, 학습 코드까지 함께 공개한 "완전 공개" 모델입니다. Ai2는 이번 공개를 "Beyond the Model" 시리즈의 네 가지 공개 가운데 첫 번째라고 소개합니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 275M, 450M, 810M, 1.4B, 2.7B 다섯 크기의 기본 모델을 Apache 2.0 라이선스로 공개했습니다.
- Gated DeltaNet 층 네 개와 전체 어텐션 층 한 개를 번갈아 쌓은 4:1 하이브리드 구조이며, 문맥 길이는 64K입니다.
- 2.7B 모델은 Ai2의 기본 모델 평가 OlmoBaseEval 평균 56.5점으로, 두 배 넘는 토큰으로 학습한 SmolLM3 3B(56.7점)와 비슷합니다.
- 중간 체크포인트 1,707개와 학습 코드, 평가 결과, 기술 보고서를 함께 내놓았습니다.
</div>

{% include why.html q="위치 인코딩 없이도 언어 모델이 단어 순서를 알 수 있는 이유는 무엇일까?" a="Olmicro 기술 보고서에 따르면 Olmicro의 전체 어텐션 층은 RoPE 같은 위치 인코딩을 학습 내내 쓰지 않습니다. 보고서는 두 가지 이유를 듭니다. 첫째, Gated DeltaNet 같은 순환(recurrent) 층은 토큰을 차례로 읽으므로 위치 정보를 이미 담고 있어서 하이브리드 모델에는 따로 위치 인코딩이 필요 없습니다. 둘째, RoPE를 빼면 학습 길이를 넘어설 때 회전 각도가 범위를 벗어나는 문제가 사라져 문맥을 늘리는 단계가 단순해집니다. 그 결과 사전 학습부터 긴 문맥 확장까지 모델 구조가 한 번도 바뀌지 않습니다." %}

## 1. 다섯 크기, 하나의 학습법

Ai2는 Olmicro를 만든 이유로 Pythia 같은 기존 연구용 모델 모음의 한계를 듭니다. 기술 보고서에 따르면 Pythia는 가장 큰 12B 모델도 MMLU에서 무작위 수준에 머물고 문맥 길이가 2,048 토큰뿐이며, 최근 모델이 쓰는 하이브리드 구조나 여러 단계 학습을 갖추지 않았습니다. 보고서는 Olmo 3처럼 데이터까지 공개된 강한 모델은 7B 이상부터 시작해 많은 연구자의 계산 예산으로는 실험하기 어렵다고도 설명합니다.

Olmicro의 다섯 모델은 세 단계를 똑같이 거칩니다.

1. 사전 학습: Olmo 3 32B 데이터 혼합으로, 임베딩을 뺀 매개변수 하나당 2,000토큰을 학습합니다. 보고서는 이 양이 Chinchilla 최적값의 약 100배라고 밝힙니다.
2. 중간 학습(mid-training): Dolma 3 Dolmino Mix로 1,000억 토큰을 더 학습합니다.
3. 긴 문맥 확장: Dolma 3 Longmino Mix로 65,536토큰 길이에서 1,000억 토큰을 학습합니다.

| 모델 | 층 수(GDN / 전체 어텐션) | 사전 학습 토큰 | 전체 학습 토큰 |
| --- | --- | --- | --- |
| 275M | 10 (8 / 2) | 423B | 623B |
| 450M | 15 (12 / 3) | 754B | 954B |
| 810M | 15 (12 / 3) | 1.42T | 1.62T |
| 1.4B | 20 (16 / 4) | 2.59T | 2.79T |
| 2.7B | 30 (24 / 6) | 5.07T | 5.27T |

Ai2 블로그에 따르면 275M 모델의 사전 학습은 NVIDIA B300 GPU 8개짜리 노드 한 대에서 약 하루가 걸리고, 2.7B 모델은 같은 노드 16대에서 약 일주일이 걸립니다.

## 2. 4:1 하이브리드 구조와 긴 문맥 메모리

Olmicro는 Olmo Hybrid를 출발점으로 삼았습니다. Olmo Hybrid는 Gated DeltaNet(GDN) 층과 전체 어텐션 층을 3:1로 섞었고, Olmicro는 이 비율을 4:1로 높였습니다. 보고서에 따르면 전체 어텐션 층의 상태는 시퀀스 길이에 비례해 커지지만 GDN 층의 상태는 크기가 고정되어 있어서, 전체 어텐션 층이 적을수록 추론할 때 들고 있어야 할 상태가 작아집니다.

이 차이는 긴 문맥에서 메모리로 드러납니다. 보고서의 계산으로는 64K 토큰에서 2.7B 모델의 전체 어텐션 층 하나가 키와 값으로 256MiB를 쓰고, GDN 층 하나는 2MiB를 씁니다. Ai2 블로그가 추정한 65,536토큰 기준 문맥 메모리는 다음과 같습니다.

| 모델 | 문맥 메모리 |
| --- | --- |
| Olmicro 2.7B | 1.55GiB |
| 같은 크기의 전체 어텐션 모델(가정) | 7.50GiB |
| SmolLM3 3B | 4.50GiB |
| Llama 3.2 3B | 7.00GiB |

구조에서 달라진 점은 비율 말고도 더 있습니다. 보고서는 Olmo 3에 없던 게이트 어텐션(gated attention)을 넣어 학습을 안정시켰고, 모든 하위 층의 입력과 출력을 함께 정규화했다고 설명합니다. 보고서에 따르면 Olmo 3 방식의 정규화를 쓰면 깊은 층일수록 커진 입력 때문에 2.7B에서 시그모이드 게이트 대부분이 포화되지만, 입력 정규화를 더한 방식에서는 어느 크기에서도 거의 포화되지 않습니다.

## 3. 기본 성능과 후속 학습 결과

Ai2는 Olmicro를 다른 공개 기본 모델 37개와 함께 OlmoBaseEval로 평가했습니다. 2.7B 모델의 평균은 56.5점으로 SmolLM3 3B의 56.7점과 비슷하며, 학습 토큰은 5.27T로 SmolLM3의 11.2T보다 적습니다. 생성형 질의응답 묶음에서는 Olmicro 2.7B가 68.6점으로 SmolLM3 3B(67.8점)와 Qwen2.5 3B(64.5점)보다 높습니다. Ai2는 수학과 코드에 더 힘을 준 일부 모델보다는 점수가 낮다고 함께 밝힙니다.

긴 문맥에서 Ai2는 32,768토큰 기준 HELMET과 RULER에서 Olmicro가 비슷한 크기의 기본 모델 대부분보다 앞선다고 밝힙니다. 종합 점수는 Qwen3.5, Gemma 4, Granite 4.0 H가 더 높지만, 긴 문서 질의응답과 문맥 내 학습에서는 Olmicro 2.7B가 Qwen3.5 4B와 Gemma 4 E4B를 앞섭니다.

후속 학습 실험 결과도 공개되었습니다.

- 지시 학습 없이 바로 수학 강화 학습을 400단계 돌리자 다섯 크기 모두 MATH-500 정확도가 두 배 이상 올랐습니다. 2.7B는 37.4%에서 77.3%로, AIME 2026 pass@1은 1.5%에서 14.5%로 올랐습니다.
- 1.4B 이하 모델의 강화 학습은 GPU 노드 한 대에서 7시간 안에 끝났습니다.
- Olmo 3 추론 학습에 쓴 Dolci 3 Think SFT 데이터로 미세 조정하자 2.7B 모델이 AIME 2026에서 35%에 이르렀습니다. Ai2 블로그가 비교한 Qwen3.5 4B의 점수는 38.9%입니다.

## 4. 공개된 것과 쓰는 법

Ai2가 이번에 공개한 자료는 다음과 같습니다.

- 다섯 모델의 Hugging Face 형식 가중치
- 1,000학습 단계마다 저장한 중간 체크포인트 1,707개와 옵티마이저 상태(Olmo-core 형식). 2.7B보다 작은 모델은 긴 문맥 확장 단계에서 5,000단계마다 저장했습니다.
- 학습 코드와 학습 로그, 평가 결과, 기술 보고서

Hugging Face 모델 카드에는 Apache 2.0 라이선스와 함께 다음 설치 명령이 실려 있습니다.

```
pip install "torch==2.11.0" "transformers>=5.12,<5.16" "flash-linear-attention==0.5.2"
```

모델 카드의 예시는 `AutoModelForCausalLM.from_pretrained("allenai/olmicro-2.7b-base", trust_remote_code=True, dtype=torch.bfloat16)`처럼 `trust_remote_code=True`를 주어 모델을 불러옵니다. 다섯 모델은 모두 지시 학습을 거치지 않은 기본 모델입니다. Ai2는 Olmicro로 검증한 학습법 개선을 앞으로의 Olmo 학습에 반영할 계획이라고 밝혔습니다.

## 참고 자료

- [Hugging Face 블로그(Ai2), "Introducing Olmicro: Small, efficient hybrid models built in the open" (2026-11-30)](https://huggingface.co/blog/allenai/olmicro)
- [Ai2, Olmicro 기술 보고서](https://allenai.org/papers/olmicro)
- [Hugging Face, allenai/olmicro 컬렉션](https://huggingface.co/collections/allenai/olmicro)
- [Hugging Face, allenai/olmicro-2.7b-base 모델 카드](https://huggingface.co/allenai/olmicro-2.7b-base)
