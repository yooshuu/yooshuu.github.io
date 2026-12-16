---
title: "Kubernetes v1.38 출시, Pod 수준 리소스 정식화와 실행 중인 Pod에 컨테이너를 더하는 Dynamic Pods 알파"
date: 2026-12-17 06:00:00 +0900
description: "Kubernetes v1.38이 2026년 12월 16일 개선 사항 69개를 담아 나왔습니다. 정식이 된 기능 12개, 베타와 알파로 들어온 주요 기능, 업그레이드 전에 확인할 IP 검증 강화와 제거된 API를 정리합니다."
tags: [Kubernetes, kubectl]
ai_assisted: true
---

Kubernetes 릴리스 팀은 2026년 12월 16일 v1.38을 내놓았습니다. 릴리스 이름은 남인도의 바닥 문양 콜람에서 따온 "The Lotus of the Heart"이며, 개선 사항(enhancement) 69개가 들어 있습니다. 지난 11월 미리보기에서 예고한 기능 대부분이 예정대로 정식이 되었고, 실행 중인 Pod에 컨테이너를 더하고 빼는 Dynamic Pods가 알파로 새로 들어왔습니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 개선 사항 69개 가운데 12개가 정식(Stable), 28개가 베타, 29개가 알파입니다.
- Pod 수준 리소스와 Pod 수준 리소스의 무중단 조정, DRA partitionable devices, kuberc, 스트리밍 목록 조회가 정식이 되었습니다.
- 알파로 들어온 Dynamic Pods는 새 `pods/dynamic` 하위 리소스로 실행 중인 Linux Pod에 일반 컨테이너를 더하거나 뺍니다.
- 앞에 0이 붙은 IPv4 주소 같은 모호한 IP·CIDR 값은 이제 API가 거부합니다.
- `metrics.k8s.io/v1alpha1`, `apidiscovery.k8s.io/v2beta1` API가 제거되었고, kubectl은 `/openapi/v2`를 더 이상 쓰지 않습니다.
</div>

{% include why.html q="IP 주소 앞에 0을 붙여 쓰면 왜 위험할까?" a="Kubernetes 블로그에 따르면 같은 문자열을 프로그램마다 다르게 읽기 때문입니다. `012.000.001.002`를 Go 1.17 이전 버전은 `12.0.1.2`로, libc를 쓰는 코드는 8진수로 보고 `10.0.1.2`로 읽습니다. 검사하는 쪽과 실제로 연결하는 쪽이 서로 다른 주소를 보게 되는 이 차이가 CVE-2021-29923의 원인이었습니다. v1.38은 이런 값을 처음부터 받지 않도록 검증을 정식으로 강화했습니다." %}

## 1. 정식이 된 기능

정식 기능 12개 가운데 사용자가 직접 체감할 만한 항목은 아래와 같습니다.

| 기능 | 거쳐 온 단계 | 달라진 점 |
| --- | --- | --- |
| Pod 수준 리소스 | v1.32 알파, v1.34 베타 | `spec.resources`로 Pod 전체의 CPU, 메모리, hugepages 요청과 한도를 정하고 컨테이너끼리 나눠 씁니다. Linux 노드에서 기본으로 켜집니다. |
| Pod 수준 리소스의 무중단 조정 | v1.35 알파, v1.36 베타 | Pod를 다시 만들지 않고 CPU와 메모리 값을 바꿉니다. 런타임이 `UpdatePodSandboxResources`를 지원해야 하며, containerd와 CRI-O가 지원합니다. |
| 스트리밍 목록 조회 | v1.27 알파, v1.32 베타 | informer가 etcd를 페이지 단위로 읽지 않고 API 서버의 watch 캐시에서 기존 객체를 스트림으로 받습니다. |
| SPDY에서 WebSocket으로 전환 | v1.29 알파 | `kubectl exec`, `attach`, `cp`, `port-forward`가 WebSocket을 먼저 시도합니다. API 서버와 kubelet의 기능 게이트는 켜진 상태로 고정됩니다. |
| kuberc | v1.33 알파, v1.34 베타 | 정식 API 버전은 `kubectl.config.k8s.io/v1`입니다. v1alpha1과 v1beta1 파일도 읽지만 폐기 상태입니다. |

스트리밍 목록 조회에 대해 릴리스 팀은 압축을 켠 5,000노드 규모 시험에서 Pod 목록 조회의 P99 지연이 60초에서 약 30초로 줄었다고 밝혔습니다. 60초는 히스토그램이 기록할 수 있는 최댓값입니다.

DRA(동적 리소스 할당) 기능 세 가지도 함께 정식이 되었습니다. partitionable devices는 GPU 한 장을 통째로 또는 겹칠 수 있는 조각으로 나눠 광고하고, 스케줄러는 서로 충돌하는 조각을 동시에 내주지 않습니다. consumable capacity는 서로 관계없는 Pod의 ResourceClaim이 같은 장치의 용량을 나눠 갖게 합니다. device binding conditions는 재프로그래밍이 필요한 FPGA처럼 준비 시간이 드는 장치가 준비를 마칠 때까지 Pod 바인딩을 미룹니다.

## 2. 베타와 알파로 들어온 기능

워크로드 인식 스케줄링(Workload-aware scheduling)은 분산 학습처럼 여러 Pod를 함께 배치해야 하는 작업을 위한 기능입니다. v1.38에서는 토폴로지 인식 스케줄링, `CompositePodGroup` API, Job 연동이 베타가 되어 Job의 `spec.scheduling` 필드에서 요구 사항을 적을 수 있습니다. 이 기능은 여전히 직접 켜야 쓸 수 있습니다. Deployment에 같은 필드를 넣는 연동은 알파로 따로 들어왔으며, 이 단계에서 갱 스케줄링은 `Recreate` 전략에서만 동작합니다.

Dynamic Pods는 알파입니다. 릴리스 팀은 짧은 작업마다 새 컨테이너를 띄우는 AI 에이전트 같은 워크로드가 매번 Pod를 새로 만들지 않고 기존 Pod를 다시 쓰도록 이 기능을 넣었다고 설명합니다. 기능 게이트는 두 개입니다.

- `DynamicContainers`: 조건에 맞는 실행 중인 Linux Pod에 일반 컨테이너를 더하거나 뺍니다.
- `DynamicNodeLocalEphemeralVolumes`: 같은 동작을 `emptyDir`, `configMap`, `secret` 같은 노드 로컬 임시 볼륨까지 넓힙니다.

이 밖에 새로 들어온 알파 기능은 다음과 같습니다.

- **컨테이너별 ulimits**: `SecurityContext`의 `ulimits` 필드로 `nofile`, `nproc`, `memlock` 같은 한도를 컨테이너마다 지정합니다.
- **admission webhook 인증**: kube-apiserver가 webhook 설정에 묶인 수명이 짧은 서비스 계정 토큰을 제시해, webhook이 요청을 보낸 쪽이 진짜 API 서버인지 확인할 수 있습니다.
- **EvictionRequest API**: Pod의 `.spec.evictionResponders`에 적힌 응답자가 종료 전에 데이터 이전 같은 일을 마치도록 조율합니다.
- **리더 선출 복구**: 컨트롤러 매니저가 리스 갱신에 실패해도 종료하지 않고 쓰기 요청만 막았다가, 다시 리더가 되면 캐시를 그대로 둔 채 이어서 동작합니다.

kubelet 인증서의 키 알고리즘을 고르는 필드도 새로 생겼습니다. ECDSA P-256과 P-384, RSA, 양자 내성 알고리즘 ML-DSA 가운데 고를 수 있고, 기본값은 ECDSA P-256 그대로입니다.

## 3. 업그레이드 전에 확인할 변화

IP·CIDR 검증 강화(`StrictIPCIDRValidation`)가 정식이 되어 아래 값을 거부합니다.

- 앞에 0이 붙은 IPv4 주소
- `::ffff:1.2.3.4` 같은 IPv4 매핑 IPv6 주소
- 네트워크 주소가 와야 할 자리의 `192.12.2.8/24` 같은 모호한 CIDR

이미 저장된 객체는 그대로 동작하지만 새로 쓰거나 고치는 값은 올바른 형식이어야 합니다. 릴리스 팀은 API 서버 경고와 Helm 차트, `dnsConfig.nameservers`, `hostAliases`, `loadBalancerSourceRanges` 같은 필드를 미리 살펴보라고 안내합니다. 잘못된 값이 들어 있는 DaemonSet 템플릿은 Pod를 다시 만들지 못합니다.

미리보기에서 예고한 대로 kubectl의 WebSocket 끄기 환경 변수 두 개와 kuberc 허용 목록의 `name` 필드가 없어졌습니다. 이 밖에 제거된 항목은 다음과 같습니다.

| 대상 | 대신 쓸 것 |
| --- | --- |
| `metrics.k8s.io/v1alpha1` API | `metrics.k8s.io/v1` |
| `apidiscovery.k8s.io/v2beta1` API | `apidiscovery.k8s.io/v2` |
| kubectl의 `/openapi/v2` 사용 | `/openapi/v3`와 서버 측 검증 |
| 오래전에 정식이 된 기능의 게이트 | 설정에서 지우기 |

제거된 게이트에는 `DynamicResourceAllocation`, `NodeSwap`, `PodSchedulingReadiness` 등이 포함됩니다. 기능은 그대로 남고 스위치만 사라졌으므로, `--feature-gates`나 설정 파일에 이 이름이 남아 있다면 업그레이드 전에 지워야 합니다. cgroup v2의 `LimitedSwap` 노드에서 Pod 수준 메모리 요청과 한도가 같은 Pod가 swap을 전혀 받지 못하는 변화도 그대로 들어갔습니다.

## 참고 자료

- [Kubernetes 블로그, "Kubernetes v1.38: The Lotus of the Heart" (2026-12-16)](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/)
