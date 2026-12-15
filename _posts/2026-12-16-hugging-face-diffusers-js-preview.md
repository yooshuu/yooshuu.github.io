---
title: "Hugging Face Diffusers.js 프리뷰, 브라우저에서 이미지·영상·음악 생성 모델을 WebGPU로 돌리는 JavaScript 라이브러리"
date: 2026-12-16 06:00:00 +0900
description: "Hugging Face가 2026년 12월 15일 확산(diffusion) 모델을 서버 없이 브라우저의 GPU에서 실행하는 JavaScript 라이브러리 Diffusers.js를 프리뷰로 공개했습니다. 지원 모델 8종, Python Diffusers와 닮은 API, 공개된 속도 측정값과 제약 사항을 정리합니다."
tags: [AI, Hugging Face, JavaScript, WebGPU]
ai_assisted: true
---

Hugging Face는 2026년 12월 15일 공식 블로그에서 확산 모델을 브라우저 안에서 실행하는 JavaScript 라이브러리 Diffusers.js를 공개했습니다. 이미지 생성과 편집, 업스케일, 짧은 영상, 음악 생성까지 사용자의 GPU에서 WebGPU로 처리하며, 서버나 API 키가 필요 없습니다. 현재 상태는 프리뷰이고, npm 패키지 이름은 `@huggingface/diffusers`입니다.

<div class="summary" markdown="1">
**한눈에 보기**

- Diffusers.js는 프리뷰 단계이며, Hugging Face는 릴리스 사이에 API가 바뀔 수 있다고 밝힙니다.
- 이미지 6종, 영상 1종, 음악 1종으로 모두 8개 모델 계열을 지원합니다.
- 모델은 변환 없이 Hub에 올라온 원래 형식 그대로 읽습니다. safetensors, GGUF, MLX, bitsandbytes NF4를 다룹니다.
- 연산은 Hugging Face의 WebGPU 커널 모음 `@huggingface/kernels` 위에서 돌아가며, 이번 릴리스 기준 커널은 257개입니다.
- Apple M4 Max에서 잰 한 단계 처리 시간은 Python Diffusers(PyTorch, MPS)와 같거나 최대 1.18배 빨랐습니다.
</div>

{% include why.html q="확산 모델을 브라우저에서 돌리기는 왜 어려웠을까?" a="Hugging Face 블로그는 세 가지 이유를 듭니다. **확산 모델은 크고**, 모델마다 **다른 형식으로 변환해야** 실행할 수 있었으며, 브라우저가 쓸 수 있는 **GPU 코드가 이미지 한 장에 드는 연산을 감당할 만큼 빠르지 않았습니다.** Diffusers.js는 모델을 JavaScript로 직접 구현해 Python과 같은 체크포인트 파일을 읽고, 최적화된 WebGPU 커널로 이 문제를 풀었다고 설명합니다." %}

## 1. 설치와 기본 사용법

프리뷰 버전은 npm으로 설치하거나, 번들러가 없는 페이지라면 jsDelivr 같은 CDN에서 바로 가져옵니다.

```bash
npm install @huggingface/diffusers@preview
```

Hugging Face는 API가 바뀔 수 있으므로 `--save-exact`처럼 정확한 버전을 고정하라고 권합니다. WebGPU를 지원하는 브라우저가 필요하며, 지금은 Chrome이나 Edge 같은 Chromium 계열을 추천합니다. 첫 실행에서는 보통 수 GB의 모델 가중치를 내려받고, 이후 방문에서는 브라우저 캐시를 씁니다. `chrome://flags/#enable-unsafe-webgpu`를 켜면 가장 빠른 커널이 쓰는 서브그룹 행렬 같은 실험 기능이 열립니다. 이 플래그가 없어도 동작은 하지만 느려집니다.

사용법은 Python Diffusers와 같은 흐름입니다. `from_pretrained`로 체크포인트를 불러온 뒤 파이프라인을 호출합니다.

```js
import { DiffusionPipeline, Generator } from "@huggingface/diffusers";

const model_id = "prism-ml/bonsai-image-ternary-4B-mlx-2bit";
const { ok, reason } = await DiffusionPipeline.checkAvailability(model_id);
if (!ok) throw new Error(reason);

const pipe = await DiffusionPipeline.from_pretrained(model_id);
const { images } = await pipe({
  prompt: "An icy Bonsai tree, in a rainy forest",
  height: 1024,
  width: 1024,
  num_inference_steps: 4,
  generator: new Generator().manual_seed(0),
});
```

`checkAvailability`는 내려받기 전에 이 브라우저와 GPU가 모델을 돌릴 수 있는지 확인합니다. Python에서 옮겨 올 때의 규칙은 세 가지로 정리되어 있습니다. 키워드 인수는 옵션 객체 하나로 묶고, 불러오거나 실행하는 호출에는 `await`를 붙이며, 이름은 Python 표기를 그대로 둡니다. 파이프라인 하나는 한 번에 생성 하나만 처리하고, 다 쓴 뒤에는 `await pipe.dispose()`로 GPU 메모리를 풀어 줍니다.

## 2. 지원하는 모델 8종

첫 릴리스의 모델은 Hugging Face가 직접 고르고 시험한 목록입니다. 모델을 목록에 넣기 전에 같은 시드로 브라우저 실행 결과와 Python Diffusers 파이프라인 결과를 비교했습니다.

| 모델 | 작업 | 형식 | 다운로드 | 라이선스 |
| --- | --- | --- | --- | --- |
| Qwen-Image 2.1 | 이미지 생성, 편집 | GGUF | 9.3GB | Qwen research |
| FLUX.3 Klein | 이미지 생성 | GGUF | 13.1GB | FLUX Kommunity License |
| Ideogram 4.6 | 이미지 생성 | bitsandbytes NF4 | 9.7GB | 비상업용(게이트) |
| DreamLite | 이미지 생성 | safetensors | 3.6GB | CC BY-NC 4.0 |
| Bonsai Image | 이미지 생성 | MLX 2비트 | 3.9GB | Apache 2.0 |
| Kandinsky ImageSR 2.0 | 업스케일(2배, 4배) | GGUF | 4.4GB | MIT |
| Wan 2.1 1.3B | 텍스트→영상 | safetensors + GGUF | 6.7GB | Apache 2.0 |
| ACE-Step 1.5 XL Turbo | 텍스트→음악 | safetensors | 10.8GB | MIT |

라이브러리가 내보내는 `SUPPORTED_MODELS`에는 지원하는 저장소 전체가 들어 있습니다. 여기에는 Qwen-Image 2.1 기본 모델, Bonsai Image 1비트 같은 다른 버전과 LoRA, Qwen-Image 미리보기용 작은 오토인코더도 포함됩니다.

## 3. Python Diffusers와 비교한 속도

Hugging Face는 Apple M4 Max를 단 MacBook Pro에서 모델별 노이즈 제거 한 단계의 시간을 쟀습니다. 비교 대상은 같은 GPU에서 돌린 Python Diffusers(PyTorch 2.14, MPS 백엔드)입니다.

| 모델 | Diffusers.js | PyTorch | 배율 |
| --- | --- | --- | --- |
| Qwen-Image 2.1 Turbo, 1024×1024 | 5.77초 | 6.56초 | 1.14배 |
| FLUX.3 Klein, 1024×1024 | 3.56초 | 4.20초 | 1.18배 |
| DreamLite, 1024×1024 | 276ms | 280ms | 1.01배 |
| Kandinsky ImageSR 2.0, 타일 하나 | 3.77초 | 3.83초 | 1.02배 |
| Wan 2.1 + CausVid LoRA, 33프레임 | 6.63초 | 6.63초 | 1.00배 |
| ACE-Step 1.5 XL Turbo, 60초 곡 | 593ms | 599ms | 1.01배 |

측정에서는 첫 단계를 빼고 나머지 단계의 중앙값을 썼으며, 모델 로딩과 셰이더 컴파일, 프롬프트 인코딩과 디코딩 시간은 포함하지 않았습니다. 두 백엔드는 같은 가중치를 썼지만 계산 정밀도가 다릅니다. Wan을 제외하면 PyTorch는 bfloat16으로, Diffusers.js는 float32로 계산했습니다. WebGPU가 아직 bfloat16을 지원하지 않기 때문입니다. Bonsai Image(2.76초)와 Ideogram 4.6(9.09초)은 Python Diffusers가 같은 가중치를 불러오지 못해 비교 값이 없습니다. 작은 차이는 실행마다 생기는 오차 범위 안일 수 있다는 단서도 붙어 있습니다.

## 4. 주요 기능과 프리뷰의 제약

브라우저 앱에 필요한 Diffusers 기능이 함께 들어왔습니다.

- **LoRA**: `load_lora_weights`로 Hub의 어댑터를 불러오고 `set_adapters`로 강도를 정합니다.
- **CPU 오프로드**: `enable_model_cpu_offload()`는 텍스트 인코더, 디노이저, 디코더 중 하나만 GPU에 올려 메모리가 적은 기기를 돕습니다.
- **재현 가능한 시드**: `new Generator().manual_seed(42)`는 PyTorch CPU 생성기와 같은 초기 노이즈를 만듭니다.
- **진행 상황과 취소**: `progress_callback`이 다운로드와 각 단계를 알려 주고, `AbortSignal`로 단계 사이에서 호출을 멈춥니다.
- **모듈형 파이프라인**: 모든 모델을 Diffusers의 새 조합형 API인 `ModularPipeline`으로도 불러옵니다.

블로그에 적힌 프리뷰의 제약은 네 가지입니다. `from_pretrained`는 `SUPPORTED_MODELS`에 있는 저장소만 받으며, 구조가 같은 다른 체크포인트도 아직 불러오지 못합니다. 첫 실행 때 수 GB를 내려받아야 하고, 브라우저가 GPU 메모리 크기를 알려 주지 않아 가장 큰 모델에는 고성능 GPU가 필요합니다. 호출 한 번은 프롬프트 하나로 결과물 하나만 만듭니다. Ideogram 4.6은 라이선스 동의와 Hugging Face 액세스 토큰이 있어야 쓸 수 있습니다. Hugging Face는 더 많은 모델과 작업을 준비하고 있다고 밝혔으며, 소스 코드는 GitHub의 huggingface/diffusers.js 저장소에 있습니다.

## 참고 자료

- [Hugging Face, Introducing Diffusers.js: local image, video and music generation in your browser (2026-12-15)](https://huggingface.co/blog/diffusersjs)
