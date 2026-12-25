---
title: "Kubernetes v1.38 Pod별 PID 한도 알파, spec.resources.limits.pids로 Pod마다 프로세스 수 제한"
date: 2026-12-26 06:00:00 +0900
description: "Kubernetes v1.38에 Pod마다 프로세스 ID 한도를 따로 정하는 알파 기능 PerPodPIDLimit이 들어왔습니다. 노드 한도와 어떻게 맞물리는지, 쓸 수 있는 값과 조건, 알파 단계의 한계와 베타 계획을 정리합니다."
tags: [Kubernetes, cgroup]
ai_assisted: true
---

Kubernetes 블로그는 2026년 12월 23일 v1.38에 들어간 알파 기능 하나를 소개했습니다. 개별 Pod가 `spec.resources.limits.pids`로 자기 프로세스 ID(PID) 한도를 정하는 기능입니다. 지금까지는 kubelet의 `podPidsLimit` 하나가 노드의 모든 Pod에 똑같이 적용되었고, 이번 기능으로 Pod마다 더 낮은 한도를 따로 걸 수 있게 되었습니다.

<div class="summary" markdown="1">
**한눈에 보기**

- v1.38에서 알파이며, `PerPodPIDLimit` 기능 게이트를 kube-apiserver와 kubelet 양쪽에서 켜야 합니다.
- kubelet은 Pod의 `limits.pids`와 노드의 `podPidsLimit` 가운데 낮은 값을 적용합니다.
- 값은 128에서 16384 사이의 정수이고, Pod 수준 `limits`에만 쓸 수 있습니다.
- cgroup v2를 쓰는 Linux 노드에서만 동작합니다.
- v1.39 베타에서 기본 활성화와 LimitRange 지원을 목표로 합니다.
</div>

{% include why.html q="Kubernetes는 왜 Pod가 쓰는 프로세스 수까지 제한할까?" a="Kubernetes 문서에 따르면 PID는 노드의 기본 자원이고, **다른 자원 한도에 닿기 전에 프로세스 수 한도에 먼저 닿기 쉬워** 호스트 전체가 불안정해질 수 있습니다. PID가 바닥나면 kubelet, kube-proxy, 컨테이너 런타임 같은 호스트 데몬이 새 프로세스를 띄우지 못합니다. 문서는 PID 제한이 단순한 포크 폭탄이 클러스터 전체 운영에 영향을 주는 것을 막는다고 설명합니다." %}

## 1. 노드 하나에 한도 하나였던 구조

kubelet 설정 `podPidsLimit`은 Kubernetes 1.14부터 있던 기능으로, 한 Pod가 노드에서 쓸 수 있는 PID 수의 상한을 정합니다. 이 값은 노드에 올라온 모든 Pod에 똑같이 적용됩니다. 블로그는 요즘 클러스터에 PID 요구량이 크게 다른 두 부류의 워크로드가 함께 돈다고 짚습니다.

- **제한해야 할 워크로드**: 믿을 수 없는 코드를 돌리는 AI 에이전트 샌드박스, 단일 목적 마이크로서비스
- **여유가 필요한 인프라 Pod**: 모니터링 에이전트, 로그 수집기, 서비스 메시 프록시

인프라 Pod에 맞춰 `podPidsLimit`을 올리면 믿을 수 없는 워크로드의 한도까지 함께 느슨해집니다. 반대로 값을 낮추면 정상적인 인프라 Pod가 PID 부족을 겪을 수 있습니다. 블로그는 Pod 단위 설정이 없어서 관리자가 안전과 기능 가운데 하나를 골라야 했다고 설명합니다.

## 2. limits.pids가 동작하는 방식

새 필드는 컨테이너가 아니라 Pod 수준의 `spec.resources.limits` 아래에 씁니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: agent-sandbox
spec:
  resources:
    limits:
      pids: "512"
  containers:
  - name: agent
    image: sandbox-agent:latest
```

kubelet은 Pod가 요청한 값과 노드의 `podPidsLimit` 중 낮은 쪽을 Pod cgroup의 `pids.max`로 정합니다. Pod는 자기 한도를 더 좁힐 수만 있고 노드 관리자가 정한 상한을 넘을 수는 없습니다.

| 노드 `podPidsLimit` | Pod `limits.pids` | 실제 `pids.max` |
| --- | --- | --- |
| 4096 | 512 | 512 |
| 4096 | 8192 | 4096, `PIDLimitCapped` 경고 이벤트 발생 |
| -1 (노드 상한 없음) | 512 | 512 |
| 4096 | 지정 안 함 | 기존 노드 동작 그대로 |

블로그가 든 예시에서 로그 수집기는 `limits.pids` 없이 노드 한도 4096을 그대로 쓰고, 같은 노드의 에이전트 샌드박스는 512에 묶입니다. 샌드박스가 512개를 넘는 프로세스를 띄우려 하면 커널이 막아 `fork: retry: Resource temporarily unavailable` 오류가 납니다.

## 3. 쓸 수 있는 값과 조건

`pids`는 swap처럼 한도만 있는 자원입니다. 블로그가 정리한 성질은 다음과 같습니다.

- `spec.resources.requests.pids`와 컨테이너 수준 `resources.limits.pids`는 API 서버가 거부합니다.
- Pod 안의 모든 컨테이너가 같은 PID 풀을 나눠 씁니다.
- QoS 클래스는 여전히 CPU와 메모리로만 정해집니다.
- 스케줄러는 빈 패킹 계산에 `limits.pids`를 쓰지 않습니다.
- 실행 중인 Pod의 인플레이스 리사이즈로 `limits.pids`를 바꿀 수 없습니다.
- `hostPID: true`인 Pod에도 cgroup 한도가 그대로 적용됩니다.

값은 128에서 16384 사이 정수여야 합니다. 블로그에 따르면 최솟값 128은 exec 프로브와 PreStop 훅이 있는 다중 컨테이너 Pod의 PID 사용량을 측정해 정했고, 최댓값 16384는 관리형 환경에서 관찰된 상한입니다. 16384보다 많은 PID가 필요한 워크로드는 노드 수준 `podPidsLimit`만 써야 합니다.

이 기능은 cgroup v2를 쓰는 Linux 노드가 필요합니다. cgroup v1 노드의 kubelet은 `limits.pids`가 있는 Pod를 승인 단계에서 거부하고, Windows 노드는 기능 게이트 상태와 상관없이 거부합니다. 기능 게이트를 켜면 kubelet이 `node.status.declaredFeatures`에 `PerPodPIDLimit`을 알리고, 스케줄러는 이 값을 보고 지원하는 노드에만 해당 Pod를 배치합니다.

## 4. 알파의 한계와 베타 계획

블로그는 알파 단계에서 알려진 한계를 다음처럼 밝힙니다.

1. **cgroup 버전 미확인.** 스케줄러는 기능 게이트 선언만 보고 cgroup 버전은 보지 않습니다. 게이트를 켠 cgroup v1 노드로 Pod가 배치된 뒤 kubelet에서 거부될 수 있습니다.
2. **LimitRange 미지원.** 네임스페이스 기본값이나 최댓값을 LimitRange로 정할 수 없습니다. 블로그는 그동안 어드미션 웹훅이나 ValidatingAdmissionPolicy로 대신하라고 안내합니다.
3. **상태 미보고.** 노드 한도 때문에 실제 적용 값이 요청 값과 달라도 `status.resources`에는 나타나지 않습니다.
4. **`cgroupsPerQOS: false` 환경.** Pod 수준 cgroup이 만들어지지 않아 Pod는 승인되지만 한도는 조용히 적용되지 않습니다.
5. **게이트를 끌 때의 영향.** 게이트를 끄고 kubelet을 다시 시작하면 `limits.pids`가 있는 실행 중인 Pod가 거부되어 Failed가 됩니다. 운영 클러스터에서 켜기 전에 이 상황을 대비해야 합니다.

적용 결과는 노드에서 Pod cgroup의 `pids.max` 파일을 읽어 확인하고, 상한에 걸려 값이 깎였는지는 `reason=PIDLimitCapped` 이벤트로 봅니다. v1.39를 목표로 한 베타에서는 기능 게이트 기본 활성화, LimitRange 지원, `status.resources`에 실제 적용 값 보고가 계획되어 있습니다. cgroup v2를 Node Declared Features 요구 조건으로 표현해 맞지 않는 노드를 스케줄링 단계에서 거르는 방안도 검토 대상입니다. 설계 내용은 SIG Node가 맡은 KEP-6063에 있습니다.

## 참고 자료

- [Kubernetes 블로그, "Kubernetes v1.38: Per-Pod PID Limits in Alpha" (2026-12-23)](https://kubernetes.io/blog/2026/12/23/kubernetes-v1-38-per-pod-pid-limits/)
- [Kubernetes 문서, Process ID Limits And Reservations](https://kubernetes.io/docs/concepts/policy/pid-limiting/)
