---
title: "Qwen 4 첫 공개 모델 Qwen4-35B-A3B, 1M 토큰 문맥의 멀티모달 MoE"
date: 2026-12-05 06:00:00 +0900
description: "Alibaba Qwen 팀의 Qwen4-35B-A3B가 Apache-2.0으로 공개되었습니다. Gated DeltaNet과 Qwen Sparse Attention을 섞은 구조, 레이어별 n-gram 임베딩, 첫날부터 지원되는 실행 도구와 성능 수치를 정리합니다."
tags: [AI, Qwen, Hugging Face]
ai_assisted: true
---

Hugging Face는 2026년 12월 4일 블로그에서 Alibaba Qwen 팀의 새 모델 Qwen4-35B-A3B를 소개했습니다. 이 모델은 앞서 구조 미리보기로 나온 Qwen3.8-Flash-Next의 차세대 하이브리드 설계를 이어받은 Qwen 4 계열 모델로, 텍스트·이미지·영상을 입력받고 1M 토큰 문맥을 지원합니다. 라이선스는 Apache-2.0이며, 공개 당일부터 Transformers, llama.cpp, vLLM, SGLang 등에서 돌릴 수 있습니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 256개 전문가를 둔 멀티모달 MoE 모델이며, 토큰마다 전문가 8개와 공유 전문가 1개가 계산에 참여합니다.
- 레이어 네 개를 한 묶음으로 열 번 반복하며, 세 개는 Gated DeltaNet, 하나는 Qwen Sparse Attention입니다.
- 두 번째 레이어에 약 20.5B 파라미터의 레이어별 n-gram 임베딩(PLE)이 있습니다.
- 기본 문맥 길이는 1,048,576 토큰이고 출력은 텍스트입니다.
- BF16, FP8, oMLX, GGUF 체크포인트가 함께 나왔고, mlx-lm 공식 저장소 지원은 아직 준비 중입니다.
</div>

{% include why.html q="Qwen 4는 왜 한 종류의 어텐션 대신 Gated DeltaNet과 희소 어텐션을 섞어 쓸까?" a="Hugging Face 블로그에 따르면 Gated DeltaNet은 토큰을 읽을 때마다 크기가 고정된 메모리를 갱신합니다. 문맥이 길어져도 들고 있는 상태가 커지지 않는 대신, 지나간 토큰 하나하나를 그대로 들여다보지는 못합니다. Qwen Sparse Attention은 현재 토큰이 문맥 어디에 있든 개별 토큰을 다시 볼 수 있게 해 주고, 작은 인덱서가 어디를 볼지 고릅니다. 두 방식을 3대 1로 섞어 긴 문맥에서도 가볍게 돌면서 필요한 곳은 정확히 짚도록 만든 구성입니다." %}

## 1. 파라미터와 레이어 구성

Hugging Face 블로그는 이 모델을 주 파라미터 약 35B, 토큰당 활성 파라미터 약 3.8B, 레이어별 n-gram 임베딩 약 20.5B로 소개합니다. 모델 카드에는 "35B 중 3B 활성, n-gram 임베딩 20B, MTP 2B"로 적혀 있어 활성 파라미터 표기가 서로 조금 다릅니다. 모델 카드에 나온 구조를 정리하면 다음과 같습니다.

| 항목 | 내용 |
| --- | --- |
| 레이어 | 40개, 은닉 차원 2,048 |
| 배치 | (Gated DeltaNet→MoE) 3개 + (Qwen Sparse Attention→MoE) 1개, 10번 반복 |
| MoE | 전문가 256개, 라우팅 8개와 공유 1개 활성 |
| 잔차 | 게이트가 붙은 잔차 흐름 4개 |
| 다중 토큰 예측(MTP) | 1개 레이어 |
| 문맥 | 1,048,576 토큰 |

잔차 흐름도 이전 구조와 다릅니다. 블로그에 따르면 각 토큰은 2,048차원 임베딩의 복사본 네 개로 시작하고, 이 네 흐름을 어텐션이나 MoE 블록 앞에서 학습된 게이트가 섞습니다. 블록의 출력을 각 흐름에 얼마나 돌려줄지도 게이트가 정합니다.

## 2. 희소 어텐션과 n-gram 임베딩이 하는 일

Qwen Sparse Attention(QSA)의 인덱서는 토큰을 네 개씩 묶고 묶음 안의 키를 평균 냅니다. 질의마다 이 묶음을 최대 512개 고르므로, 어텐션이 실제로 보는 토큰은 최대 2,048개에 아직 다 차지 않은 마지막 묶음의 토큰 세 개 이하가 더해집니다. 문맥이 1M 토큰이어도 한 번에 보는 범위는 이 예산 안에 머뭅니다.

레이어별 n-gram 임베딩(PLE)은 두 번째 디코더 레이어에 있습니다. 표 자체는 약 20.5B 파라미터로 크지만, 토큰 하나가 읽는 행은 16개뿐입니다.

- 8개는 직전 두 토큰의 조합을 나타냅니다.
- 나머지 8개는 직전 세 토큰의 조합을 나타냅니다.
- 읽어 온 값은 짧은 합성곱으로 주변 패턴과 섞입니다.

이미지 쪽은 비전 트랜스포머가 16×16 패치로 이미지를 읽고, 공간상 2×2 패치를 시각 토큰 하나로 합칩니다. 영상은 초당 2프레임을 뽑아 이어진 프레임을 둘씩 묶어 처리합니다.

## 3. 공개 당일 지원되는 실행 환경

체크포인트는 BF16, FP8, oMLX, GGUF로 나왔습니다. GGUF는 ggml-org 저장소에 Q4_K_M, Q6_K, Q8_0이 있고, GGUF와 oMLX에는 MTP 초안 모델도 함께 제공됩니다. 추론 강도는 `xhigh`, `high`, `low`, `off` 네 단계이며 값을 주지 않으면 `high`로 동작합니다.

llama.cpp에서는 다음처럼 바로 서버를 띄울 수 있습니다.

```bash
llama serve -hf ggml-org/Qwen4-35B-A3B-GGUF:Q6_K
```

블로그에 따르면 `--spec-type draft-mtp --spec-draft-n-max 3`으로 MTP 추측 디코딩을 켜면 Apple Silicon M5에서 Q4 양자화 모델의 생성 속도가 22% 빨라졌습니다. Apple Silicon에서는 oMLX가 QSA와 게이트 잔차용 Metal 커널, 이미지 입력, MTP, PLE의 SSD 오프로딩을 지원합니다. mlx-lm의 언어 모델 지원은 공식 저장소에 들어가는 중이라고 블로그는 밝힙니다.

서버용으로는 vLLM과 SGLang 전용 이미지가 나왔고, 두 레시피 모두 BF16 체크포인트를 NVIDIA H200 141GB 한 장에서 MTP, 도구 호출, 추론 모드를 켜고 돌린 결과입니다.

| 엔진 | 단일 요청 | 첫 토큰까지 | 동시 요청 64개 |
| --- | --- | --- | --- |
| vLLM (`vllm/vllm-openai:qwen4`) | 약 330 토큰/초 | 약 90ms | 약 2,660 출력 토큰/초 |
| SGLang (`lmsysorg/sglang:qwen4`) | 약 260 토큰/초 | 약 80ms | 약 2,180 출력 토큰/초 |

## 4. 클라우드 배포와 미세 조정 예시

블로그는 AWS SageMaker AI에서 Hugging Face vLLM 컨테이너와 FP8 체크포인트를 `ml.p5.4xlarge`(H100 80GB 1장)에 올리는 방법을 안내합니다. 이 구성에서는 LMCache가 하이브리드 어텐션 레이어를 지원하지 않아 꺼 둡니다. Google Cloud에서는 `a3-highgpu-2g`(H100 80GB 2장)에 텐서 병렬 2로 배포하며, Inference Endpoints 카탈로그에도 BF16과 FP8 모델이 올라와 있습니다.

TRL 예시는 `AsyncGRPOTrainer`로 보안 경보 분류용 LoRA 어댑터를 강화 학습합니다. 분류 결과와 근거 인용이 분석가 기준과 맞으면 보상 1을 줍니다. 보류해 둔 CyberDefense Bench 과제 12개에서 기본 모델은 4개, 50번 갱신한 어댑터는 6개, 100번 갱신한 어댑터는 3개를 맞혔습니다. 블로그는 전체 학습 보상이 올라가는 중에도 이 표본에서는 앞선 체크포인트가 가장 좋았다고 적었습니다.

벤치마크 비교표는 모델 카드에 이미지로만 실려 있습니다. 본문 텍스트에 나온 점수는 Deep Swe 61.8, GPQA Diamond 86.9, Terminal Bench 4.1 21.2입니다.

## 참고 자료

- [Hugging Face 블로그, "Welcome Qwen 4: Cutting-edge intelligence on-device" (2026-12-04)](https://huggingface.co/blog/qwen4)
- [Hugging Face, Qwen/Qwen4-35B-A3B 모델 카드](https://huggingface.co/Qwen/Qwen4-35B-A3B)
