---
title: "Kubernetes v1.38 미리보기, kubelet이 cgroup 드라이버를 런타임에게서 받아 오는 변화"
date: 2026-11-25 06:00:00 +0900
description: "Kubernetes 릴리스 팀이 12월 16일 나올 v1.38에서 달라질 점을 미리 공개했습니다. 사라지는 kubectl 설정, 업그레이드 전에 확인할 cgroup 드라이버와 swap 변화, 정식 기능이 될 예정인 기능을 정리합니다."
tags: [Kubernetes, kubectl, cgroup]
ai_assisted: true
---

Kubernetes 릴리스 팀은 2026년 11월 23일 블로그에 "Kubernetes v1.38 Sneak Peek"를 올렸습니다. 이 글은 2026년 12월 16일 수요일로 예정된 v1.38에서 없어지거나 동작이 바뀌는 항목과 추가될 기능을 미리 알려 줍니다. 릴리스 팀은 이 내용이 현재 진행 상황을 바탕으로 하며 실제 출시 전에 바뀔 수 있다고 밝혔습니다.

<div class="summary" markdown="1">
**한눈에 보기**

- v1.38의 kubelet은 기본적으로 컨테이너 런타임에게서 cgroup 드라이버를 받아 옵니다. 런타임이 이를 알려 주지 못하면 kubelet은 노드를 등록하기 전에 오류로 종료합니다.
- kubectl의 WebSocket 끄기 환경 변수 두 개와 kuberc 허용 목록의 `name` 필드가 사라집니다.
- kuberc, Pod 수준 리소스, DRA partitionable devices는 정식(stable) 기능이 될 예정이고, EvictionRequest API는 알파로 들어올 예정입니다.
</div>

{% include why.html q="kubelet이 cgroup 드라이버를 직접 설정하지 않고 컨테이너 런타임에게 물어보는 이유는 무엇일까?" a="KEP-4033에 따르면 Linux cgroup 관리는 kubelet과 컨테이너 런타임이 나눠 맡고 있어, 두 쪽이 같은 cgroup 드라이버를 쓰도록 맞춰야 합니다. 드라이버가 서로 다르면 원인을 알기 어려운 실패나 노드의 일관되지 않은 리소스 할당이 생길 수 있습니다. 같은 것을 두 곳에서 따로 설정하는 구조가 흔한 사용자 실수의 원인이었기 때문에, KEP-4033은 런타임이 kubelet에게 쓸 드라이버를 알려 주어 설정의 출처를 하나로 만들자고 제안합니다." %}

## 1. 업그레이드 전에 확인할 동작 변화

릴리스 팀이 "Breaking changes"로 분류한 항목은 두 가지입니다.

첫 번째는 cgroup 드라이버 설정 방식입니다. v1.37까지의 kubelet은 cgroup 드라이버를 설정 파일로 지정하는 예전 방식을 지원했습니다. 지금 권장하는 방식은 CRI의 `RuntimeConfig` RPC로, 컨테이너 런타임이 쓰기를 권하는 cgroup 드라이버를 kubelet에게 알려 줍니다. v1.38에서는 이 변화가 다음과 같이 적용될 예정입니다.

| 대상 | v1.38에서 예정된 변화 |
| --- | --- |
| kubelet | 예전 설정 방식을 기본으로 허용하지 않습니다. 재시도 후에도 런타임에게서 드라이버를 받지 못하면 노드 등록 전에 오류로 종료합니다. |
| kubelet 설정 파일의 `cgroupDriver` | 폐기(deprecated)되며, 임시 기능 게이트 `LegacyCgroupDriverFallback`을 켜지 않으면 kubelet이 이 값을 거부합니다. |
| kubeadm | `cgroupDriver`를 더 이상 기본으로 `systemd`로 설정하지 않고, 런타임이 이 RPC를 지원하지 않으면 사전 점검(preflight)에서 오류를 냅니다. |

블로그는 이 변화로 v1.38 노드에서는 kubelet이 시작되기 전에 컨테이너 런타임이 실행 중이어야 한다고 설명합니다. 오래되어 호환되지 않는 런타임을 쓰는 노드가 있다면 v1.38 공식 릴리스 노트의 업그레이드 안내를 따르라고 권합니다.

두 번째는 swap 동작입니다. cgroup v2를 쓰고 `LimitedSwap`으로 설정한 Linux 노드에서 Pod 수준 리소스를 쓰면, v1.38의 kubelet은 Pod 수준 메모리 설정을 기준으로 swap 한도를 적용합니다. Pod 수준 메모리 요청(request)과 한도(limit)가 같은 Pod는 컨테이너 하나가 요청을 한도보다 낮게 잡았더라도 Pod와 모든 컨테이너가 swap을 전혀 받지 못합니다. 블로그는 swap에 기대는 워크로드를 업그레이드 전에 점검하라고 안내합니다.

## 2. kubectl에서 사라지는 설정

kubectl은 v1.30부터 `kubectl exec`, `attach`, `cp`에, v1.31부터 `kubectl port-forward`에 SPDY 대신 WebSocket을 기본으로 써 왔습니다. 이 동작을 끄는 환경 변수 `KUBECTL_REMOTE_COMMAND_WEBSOCKETS`와 `KUBECTL_PORT_FORWARD_WEBSOCKETS`는 v1.38에서 없어집니다. 이후 kubectl은 언제나 WebSocket을 먼저 시도하고 필요할 때 SPDY로 넘어가는데, 지금의 기본 동작과 같습니다. 스크립트나 CI에 이 변수를 넣어 두었다면 아무 효과가 없어지므로 지워도 됩니다.

kuberc는 별칭, 기본 옵션 같은 사용자 설정을 kubeconfig의 클러스터 인증 정보와 따로 두는 kubectl 설정 파일입니다. 이 파일에는 kubectl이 실행해도 되는 인증 플러그인 허용 목록도 들어 있습니다. 베타 API `kubectl.config.k8s.io/v1beta1`에서는 허용 목록 항목에 `command` 대신 `name`을 쓸 수 있었고, `name`은 v1.36부터 폐기 상태였습니다. kuberc가 v1.38에서 정식 기능이 될 예정이며, 새 `kubectl.config.k8s.io/v1` API에는 `name`이 들어가지 않습니다. 블로그는 `name`을 쓰는 항목을 지금 `command`로 바꾸라고 권합니다.

## 3. 이미 진행 중인 변화

cgroup v1 지원은 단계적으로 줄어들고 있습니다. v1.35부터 kubelet은 kubelet 설정에 `failCgroupV1: false`를 넣지 않으면 cgroup v1 노드에서 시작하지 않습니다. 이 옵션은 v1.38에도 남아 있지만, 이후 릴리스에서 cgroup v1 지원을 없앨 계획이므로 블로그는 단기 해결책으로만 쓰고 cgroup v2 이전을 계획하라고 안내합니다.

admission webhook 쪽 변화도 이어집니다. v1.37부터 `ExcludeAdmissionWebhookVirtualResources` 기능 게이트가 기본으로 켜져 있어, validating·mutating admission webhook은 다음 리소스에 대한 가상 쓰기 요청을 받지 않습니다.

- `TokenReview`, `SelfSubjectReview`
- `SubjectAccessReview`, `SelfSubjectAccessReview`, `LocalSubjectAccessReview`
- `SelfSubjectRulesReview`

이 리소스를 규칙에 넣은 webhook 설정을 만들거나 고치면 폐기 경고가 나오고, API 서버는 시작할 때 영향을 받는 기존 설정을 로그로 남깁니다. 이 요청을 webhook으로 받아야 한다면 당분간 기능 게이트를 끌 수 있지만, 이 기능이 정식이 되면 게이트는 켜진 상태로 고정될 예정입니다.

## 4. v1.38에 들어올 예정인 기능

릴리스 팀은 아래 기능이 v1.38에 들어갈 가능성이 높지만 확정은 아니라고 밝혔습니다.

| 기능 | 예정 단계 | 내용 |
| --- | --- | --- |
| kuberc | stable | kubectl 사용자 설정 파일 |
| Pod 수준 리소스 | stable | Pod 전체 단위로 CPU, 메모리, hugepages의 요청과 한도 지정 |
| DRA partitionable devices | stable | GPU 같은 장치를 통째로, 또는 작은 조각으로 나눠 광고하고 물리 장치 안에 맞는 조합만 할당. `DRAPartitionableDevices` 게이트는 켜진 상태로 고정 |
| EvictionRequest API | alpha | Pod를 내보내기 전에 애플리케이션이 준비할 시간을 주는 API |

EvictionRequest API에서는 노드를 비우거나 Pod를 다른 노드로 옮겨야 할 때 컨트롤러가 EvictionRequest를 만듭니다. eviction request 컨트롤러는 Pod에 설정된 응답자(responder)와 협의하고, 응답자는 Pod가 종료되기 전에 진행 중인 작업 마무리, 리소스 정리, 데이터 이전 같은 일을 합니다. 응답자가 없거나 끝까지 처리하지 못하면 Kubernetes는 PodDisruptionBudget(PDB)을 지키는 기존 API 방식의 eviction으로 돌아갑니다. 블로그는 이 API가 PDB를 대체하지 않는다고 밝혔습니다. 알파 기능이므로 `EvictionRequestAPI` 기능 게이트와 관련 알파 API 그룹을 켜야 하며, 정확한 조건은 v1.38 릴리스 노트와 문서가 나오면 확인하라고 안내합니다.

## 참고 자료

- [Kubernetes 블로그, "Kubernetes v1.38 Sneak Peek" (2026-11-23)](https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek/)
- [KEP-4033: Discover cgroup driver from CRI](https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/sig-node/4033-group-driver-detection-over-cri/README.md)
