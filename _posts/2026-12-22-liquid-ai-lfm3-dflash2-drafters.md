---
title: "Liquid AI LFM3 DFlash2 드래프터 공개, 노트북과 휴대폰에서 소형 모델 생성 속도를 최대 4.5배 높이는 추측 디코딩"
date: 2026-12-22 06:00:00 +0900
description: "Liquid AI가 2026년 12월 21일 LFM3-1.7B와 LFM3-VL-2B용 추측 디코딩 드래프터 DFlash2를 Hugging Face에 공개했습니다. 드래프트 트리 방식, 기기별 측정 수치, 쓰는 방법을 정리합니다."
tags: [AI, Hugging Face, Liquid AI]
ai_assisted: true
---

Liquid AI는 2026년 12월 21일 Hugging Face 블로그에서 자사 소형 모델 LFM3를 위한 추측 디코딩(speculative decoding) 드래프터 DFlash2를 공개했습니다. 드래프터는 LFM3-1.7B와 LFM3-VL-2B에 하나씩 있으며, Liquid AI가 잰 수치로는 Galaxy S26 Ultra에서 LFM3-1.7B의 생성 속도가 초당 40토큰에서 178토큰으로 4.5배 빨라졌습니다. 클라우드가 아닌 노트북과 휴대폰에서 언어 모델과 비전 언어 모델을 돌리는 쪽을 겨냥한 공개입니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 텍스트용 LFM3-1.7B-DFlash2와 비전 언어용 LFM3-VL-2B-DFlash2가 공개되었고, 크기는 각각 약 0.3B(338.8M 파라미터)입니다.
- DFlash2는 위치마다 후보를 여러 개 두고 "드래프트 트리"를 만들어, 대상 모델이 트리 전체를 한 번에 검증합니다.
- Apple M5 Max에서 3.0~3.4배, Galaxy S26 Ultra에서 3.8~4.5배 빨라졌다고 Liquid AI는 밝혔습니다.
- 여유 연산이 적은 기기를 위한 DSpark 드래프터도 함께 컬렉션에 올라왔습니다.
- 공개 엔진 lfm3-metal은 Metal 4 Neural Accelerator가 있는 칩에서 돌아갑니다.
</div>

{% include why.html q="작은 모델이 먼저 써 둔 토큰을 쓰면 큰 모델 혼자 만든 답과 결과가 달라지지 않을까?" a="Liquid AI 문서에 따르면 추측 디코딩은 **모델의 출력을 바꾸지 않고** 생성 속도만 높이는 방법입니다. 작은 드래프트 모델이 앞으로 나올 토큰 몇 개를 제안하면, 대상 모델이 한 번의 순전파로 그 토큰들을 모두 검사해 동의하는 토큰은 남기고 처음으로 어긋나는 토큰은 고칩니다. 문서는 탐욕적 디코딩(`temperature=0`)에서는 대상 모델 혼자 만든 출력과 똑같고, 샘플링에서는 설정이 같으면 대상 모델과 같은 분포를 따른다고 설명합니다." %}

## 1. 블록 초안에서 드래프트 트리로

Liquid AI 블로그에 따르면 이전 방식인 DFlash는 토큰 한 블록을 한 번의 패스로 초안 작성합니다. DFlash2는 여기서 한 걸음 나아가 위치마다 후보를 여러 개 남기고, 작은 선택기(selector)로 가장 그럴듯한 경로를 고릅니다.

이 후보들은 확률이 높은 것부터 엮여 드래프트 트리가 됩니다. 후보마다 자기까지 이어진 경로 전체의 확률로 점수를 매기므로, 드래프터가 확신할 때는 트리가 한 줄이 되고 확신하지 못할 때는 가지가 갈라집니다. 대상 모델은 트리 전체를 한 번의 순전파로 검증하며, 각 노드는 프롬프트와 자기 조상 노드만 참조합니다.

검증 규칙은 디코딩 방식에 따라 나뉩니다.

- **탐욕적 디코딩**: 대상 모델이 골랐을 토큰과 같을 때만 초안 토큰을 남깁니다.
- **샘플링**: 수정된 거절 샘플링(rejection sampling)으로 출력 분포를 대상 모델 단독 실행과 같게 유지합니다.

## 2. 학습 방식과 4비트 대상 모델

드래프터는 한 번의 패스로 다음 15개 토큰을 초안으로 씁니다(블록 크기 16). 학습 데이터는 LFM3-1.7B와 LFM3-VL-2B의 BF16 버전이 만든 롤아웃이고, 추론은 4비트 대상 모델을 상대로 합니다. Liquid AI는 에폭마다 검증 손실이 아니라 4비트 모델로 잰 수락률을 기준으로 체크포인트를 골랐습니다.

4비트 대상 모델의 형식은 기기마다 다릅니다. M5 Max에서는 공개된 LFM3 Q4_0 QAD 체크포인트를, Galaxy S26 Ultra에서는 Snapdragon NPU용으로 만든 4비트 가중치 형식을 씁니다. 블로그는 드래프터 하나가 두 형식 모두에서 재학습 없이 동작한다고 밝혔습니다.

## 3. 기기별 측정 결과

측정은 Liquid AI 자체 엔진에서 배치 크기 1, 4비트 대상 모델, temperature 0.1, top-k 50, 반복 페널티 1.1로 했습니다. 텍스트는 SpecForge 데이터셋 다섯 개, 비전은 MMSpec 테스트 분할을 같은 비중으로 썼습니다.

| 기기와 트리 크기 | 모델 | 드래프터 없음 | DFlash2 | 배수 |
| --- | --- | --- | --- | --- |
| Apple M5 Max, 트리 15 | LFM3-1.7B | 초당 400토큰 | 초당 1,353토큰 | 3.4배 |
| Apple M5 Max, 트리 15 | LFM3-VL-2B | 초당 426토큰 | 초당 1,283토큰 | 3.0배 |
| Galaxy S26 Ultra, 트리 34 | LFM3-1.7B | 초당 40토큰 | 초당 178토큰 | 4.5배 |
| Galaxy S26 Ultra, 트리 34 | LFM3-VL-2B | 초당 51토큰 | 초당 195토큰 | 3.8배 |

M5 Max에서 탐욕적 디코딩을 쓰면 텍스트는 초당 1,596토큰, 비전은 초당 1,389토큰까지 올라갑니다. Galaxy S26 Ultra 수치는 모든 순전파를 NPU에서 돌리고, 기기가 달궈진 상태에서 지속된 속도입니다. 블로그에 따르면 휴대폰은 메모리 대역폭이 M5 Max의 약 8분의 1이라 더 큰 트리(34)를 쓰며, 검증 한 번에 수락된 텍스트 토큰은 S26 Ultra가 5.4개, M5 Max가 5.1개였습니다.

## 4. 공개된 모델과 쓰는 방법

Hugging Face의 "LFM3 Drafters" 컬렉션에는 모델 8개가 올라와 있습니다. DFlash2와 DSpark 드래프터가 각각 텍스트용과 비전용으로 있고, 그 각각에 GGUF 버전이 따로 있습니다. Liquid AI 문서는 DFlash2가 Apple M5처럼 여유 연산이 있는 칩에서 가장 크게 빨라지고, DSpark는 Apple M4 같은 기기를 위한 대안이라고 안내합니다. DSpark의 속도 수치는 이번 글에 나오지 않습니다.

Mac에서는 Liquid AI가 GitHub에 공개한 참조 엔진 lfm3-metal로 바로 실행할 수 있습니다.

```sh
git clone https://github.com/Liquid4All/lfm3-metal.git
cd lfm3-metal
make
uv run chat.py            # LFM3-1.7B
uv run chat.py --vision   # LFM3-VL-2B, /image 경로로 그림 첨부
```

첫 실행 때 Q4_0 모델과 DFlash2 드래프터를 내려받는 데 1분 정도 걸립니다. 블로그는 lfm3-metal의 요구 사항을 Metal 4 Neural Accelerator가 있는 M5 또는 A19 이상 칩으로 적었고, 문서는 M5 이상 Mac 또는 iOS 27 이상의 iPhone 17·18로 적었습니다. 문서 기준으로 LFM2.5 모델용 DSpark 드래프터는 SGLang, llama.cpp, MLX-VLM에서도 쓸 수 있으며, MLX-VLM은 비전 모델과 탐욕적 샘플링만 지원합니다. 블로그와 컬렉션 페이지에는 드래프터의 라이선스가 따로 적혀 있지 않습니다.

## 참고 자료

- [Hugging Face 블로그(Liquid AI), "Up to 4.5x faster LFM3 on laptops and phones with DFlash2 drafters" (2026-12-21)](https://huggingface.co/blog/LiquidAI/lfm3-dflash2)
- [Liquid AI 문서, Speculative decoding](https://docs.liquid.ai/lfm/key-concepts/speculative-decoding)
- [Hugging Face, LFM3 Drafters 컬렉션](https://huggingface.co/collections/LiquidAI/lfm3-drafters-6b23ec765c7b18808ac4f99a)
