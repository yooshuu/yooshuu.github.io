---
title: "Kubernetes v1.38 API 서버 쓰기 처리량, 메모리 할당을 줄여 건강한 쓰기 한계를 초당 4,800건으로"
date: 2026-12-31 06:00:00 +0900
description: "Kubernetes 블로그가 2026년 12월 29일 v1.38에서 kube-apiserver의 쓰기 처리량을 높인 작업을 소개했습니다. 요청마다 할당하는 메모리를 줄인 방법과 벤치마크 수치, 기본으로 켜진 기능 게이트를 정리합니다."
tags: [Kubernetes, kube-apiserver]
ai_assisted: true
---

Kubernetes 블로그가 2026년 12월 29일 v1.38에서 `kube-apiserver`의 쓰기 처리량을 끌어올린 작업을 소개했습니다. Google의 Marek Siarkowicz와 Jeffrey Ying이 쓴 글로, 요청 하나를 처리할 때 할당하는 메모리를 줄여 Go 가비지 컬렉션 부담을 낮춘 것이 핵심입니다. 글에 따르면 운영자는 v1.38로 올리기만 하면 이 효과를 그대로 얻습니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 쓰기 한 건당 할당량이 v1.36의 4,550KiB에서 v1.38의 1,627KiB로 줄었습니다.
- GC가 포화되기 전까지 버티는 쓰기 한계가 v1.36 초당 1,800건에서 v1.38 초당 4,800건으로 올라갔습니다.
- 목록을 스트리밍으로 받는 watch list(KEP-3157)가 v1.38에서 GA가 되었습니다.
- `ConsistentGetFromCache` 기능 게이트가 베타가 되어 `WatchCacheStallResume`과 함께 기본으로 켜집니다.
- 5,000노드 확장성 테스트는 전체 Pod 리소스 4.5GB까지 다루게 되어 v1.37의 세 배가 되었습니다.
</div>

{% include why.html q="Kubernetes API 서버는 왜 작은 변경에도 메모리를 많이 쓸까?" a="Kubernetes 블로그에 따르면 객체를 수정할 때 API 서버는 **객체 전체를 디코딩하고 변환하고 병합한 뒤 다시 인코딩**합니다. 스케줄러가 `spec.nodeName` 하나만 바꿔도 마찬가지여서, 원래 객체 크기의 최대 150배에 이르는 바이트를 할당합니다. 실제 Pod는 수십 KB까지 커졌기 때문에 작은 상태 변경 하나가 수 MB의 할당으로 이어집니다. 글은 디스크 여유만 있으면 `etcd`는 큰 클러스터를 버티지만 `kube-apiserver`가 Go GC의 벽에 먼저 부딪힌다고 설명합니다." %}

## 1. 부하가 몰릴 때 처리량이 반으로 떨어지던 문제

글은 순간적으로 요청이 몰릴 때의 신뢰성 문제도 짚습니다. 한계 근처에서 `kube-apiserver`가 메모리를 더 쓰는 복구 경로로 빠지면 처리량이 절반으로 떨어지고, 외부 요청이 2~3배 줄어들 때까지 그 상태에서 벗어나지 못했습니다. 부하를 키운 복구 경로는 세 가지입니다.

| 복구 경로 | 일어나는 일 |
| --- | --- |
| etcd 직접 조회 | watch 캐시가 3초 넘게 뒤처지거나 페이지 스냅샷이 없으면 list가 캐시를 건너뜁니다. |
| 충돌 재시도 | `GuaranteedUpdate`가 충돌하면 객체를 다시 읽고 디코딩해 같은 일을 몇 배로 합니다. |
| watcher 강제 종료 | 느린 watcher를 끊으면 클라이언트가 다시 watch하거나 list합니다. |

v1.38은 이 세 경로를 각각 손봤습니다. 쓰기 충돌이 나면 API 서버는 watch 캐시가 필요한 리비전에 이를 때까지 기다린 뒤, 이미 디코딩된 객체를 캐시의 불변 B-tree 스냅샷에서 읽습니다. 이 방식은 트랜잭션 지연을 늘리는 대신 처리량을 안정시킵니다. 변경 전에는 테스트 사이에 충돌 비율이 5%에서 100%로 치솟아 지속 처리량이 반으로 줄었고, 변경 후에는 요청량을 더 늘려도 충돌 비율이 15% 정도로 유지되었습니다.

느린 watcher는 `WatchCacheStallResume` 기능 게이트(KEP-6268)로 다룹니다. API 서버의 watch 캐시가 `etcd`의 synced·unsynced watcher 모델을 따르게 되어, 버퍼가 찬 watcher는 끊기지 않고 unsynced로 표시됩니다. 이 watcher는 같은 연결에서 캐시 이력을 따라잡은 뒤 실시간 흐름에 다시 합류하고, 재개 위치가 이력 범위를 벗어났을 때만 `410 Gone`을 받습니다. 글에 따르면 watcher 종료 빈도는 100분의 1로 줄었습니다.

## 2. 요청마다 할당을 줄인 방법

할당 감소는 여러 영역의 작은 변경이 모여 만든 결과입니다.

- **watch list**: watch 이벤트 전달의 방어적 `DeepCopy`를 없애고 캐시 반복자를 스트리밍으로 바꿨습니다. 초기 상태를 스트리밍으로 받는 방식이 일반 list보다 빨라져 KEP-3157이 GA가 되었습니다.
- **Server-Side Apply와 managedFields**: 불필요한 실시간 변환을 건너뛰어 update 할당을 20% 가까이 줄였고, strategic merge patch에서는 패치된 최상위 필드만 변환해 30% 가까이 줄였습니다. `managedFields` 문자열은 Go 문자열 인터닝으로 공유되며, KEP-5958로 클라이언트와 informer가 `managedFields`를 아예 받지 않을 수 있습니다.
- **검증과 어드미션**: 선언적 검증의 무복사 변환으로 update·patch 바이트를 10% 줄였고, CEL `ObjectVal` 수정으로 ValidatingAdmissionPolicy의 할당 바이트를 20% 줄였습니다.

## 3. 벤치마크로 본 변화

글은 30KB Pod와 클러스터 전체 watcher 10개를 두고 초당 1,000건을 쓰는 조건의 비용을 비교합니다.

| 릴리스 | 쓰기당 할당 | 할당 속도 | API 서버 CPU | patch P50 / P99 |
| --- | --- | --- | --- | --- |
| v1.36 | 4,550KiB | 4.66GB/s | 15.6코어 | 33 / 98ms |
| v1.37 | 2,776KiB | 2.88GB/s | 10.6코어 | 23 / 92ms |
| v1.38 | 1,627KiB | 1.69GB/s | 7.1코어 | 14 / 51ms |

GC가 포화되는 지점에서 잰 건강한 쓰기 한계는 v1.36 초당 1,800건, v1.37 초당 3,000건, v1.38 초당 4,800건입니다. 글은 최대 쓰기 처리량이 쓰기 한 건당 할당량에 반비례한다고 보고, 측정에 쓴 `c4d-standard-96` VM과 `GOGC=100` 조건에서 할당 한계를 약 8GB/s로 잡았습니다.

동사별 벤치마크 `BenchmarkRequestCost`에서는 v1.37 대비 Protobuf watch 할당이 73.2%, Protobuf patch가 38.6%, Protobuf update가 37.3% 줄었습니다. 쓰기 경로가 가벼워지면서 SIG Scalability는 5,000노드 테스트를 20KB Pod에 이어 30KB Pod로 올렸고, API 지연과 watch 상태 SLO를 지키면서 전체 Pod 리소스 4.5GB를 다뤘습니다.

## 4. 기본값과 남은 과제

v1.38에서 `ConsistentGetFromCache`는 베타가 되어 `WatchCacheStallResume`과 함께 `kube-apiserver`에서 기본으로 켜집니다. 글은 운영자가 업그레이드만으로 메모리 압박과 CPU 사용이 줄고 쓰기 한계가 높아지는 효과를 얻는다고 밝혔습니다. 클라이언트 쪽에서는 재개 위치가 이력 범위를 벗어났을 때 오는 `410 Gone`을 처리해야 합니다.

글에 따르면 `kube-apiserver`는 여전히 작은 변경에도 객체 전체를 디코딩하고 인코딩하므로 개선 여지가 크게 남아 있습니다. KEP-6404는 `status`나 `spec.nodeName`처럼 일부만 바뀔 때 객체 전체를 다시 처리하지 않는 방법과 `managedFields` 제거를 앞으로의 확장으로 적어 두었습니다. 5,000노드 테스트에서 다음 병목으로 꼽힌 것은 clusterloader2 자체, etcd 저장 용량, gzip을 쓰는 클러스터 전체 list 지연, 복잡한 Pod affinity 규칙에 따른 kube-scheduler 부담입니다.

## 참고 자료

- [Kubernetes 블로그, "Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations" (2026-12-29)](https://kubernetes.io/blog/2026/12/29/kubernetes-v1-38-api-server-write-throughput/)
