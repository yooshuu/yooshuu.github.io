---
title: "Kubernetes v1.38 kubectl drain, 노드 드레인 진행 상황을 DrainInProgress·Drained 조건으로 알린다"
date: 2027-01-02 06:00:00 +0900
description: "Kubernetes 블로그가 2026년 12월 31일 v1.38의 알파 기능으로 kubectl drain이 노드 드레인 진행 상황을 Node 조건으로 기록하는 방법을 소개했습니다. 켜는 방법, 조건이 바뀌는 시점과 reason 값, 권한과 실패 처리를 정리합니다."
tags: [Kubernetes, kubectl]
ai_assisted: true
---

Kubernetes 블로그가 2026년 12월 31일 v1.38에서 `kubectl drain`이 드레인 진행 상황을 Node 조건으로 기록하는 알파 기능을 소개했습니다. NVIDIA의 Ryan Hallisey가 쓴 글입니다. 지금까지는 드레인이 진행 중인지, 언제 끝났는지를 명령 출력으로만 알 수 있었고, 이 기능은 그 정보를 `DrainInProgress`와 `Drained` 두 조건으로 Node 상태에 남깁니다. v1.37에서 이름만 정해 둔 Node 수명 주기 조건을 Kubernetes 도구가 직접 쓰는 첫 사례입니다.

<div class="summary" markdown="1">
**한눈에 보기**

- v1.38의 `kubectl drain`은 `DrainInProgress`와 `Drained` 조건으로 드레인 진행 상황을 기록할 수 있으며, 이 기능은 알파이고 기본으로 꺼져 있습니다.
- 켜려면 `KUBECTL_DRAIN_NODE_CONDITIONS=true` 환경 변수를 주고 v1.38 이상의 kubectl을 씁니다.
- 시작, 완료, 실패, 중단, uncordon마다 정해진 `reason` 값이 함께 기록됩니다.
- 조건을 쓰려면 `nodes/status` 하위 리소스에 대한 patch 권한이 필요하며, 기록에 실패해도 드레인 결과는 바뀌지 않습니다.
- `kubectl drain` 라이브러리를 쓰는 프로그램은 조건을 자동으로 쓰지 않으며, `ConditionReporter`를 직접 설정해야 합니다.
</div>

{% include why.html q="Kubernetes는 노드가 드레인 중이라는 사실을 왜 따로 조건으로 남기려 할까?" a="Kubernetes 블로그에 따르면 `Ready` 조건, `unschedulable` 필드, taint, Pod 상태는 각자 쓸모가 있지만 **관리자가 노드를 드레인하고 있다는 사실이나 관리자가 고른 드레인 기준이 충족되었다는 사실을 직접 말해 주지는 않습니다**. v1.37 소개 글은 이 맥락이 없으면 각자 올바르게 동작하는 컴포넌트끼리도 서로 어긋난 결정을 내릴 수 있다고 설명합니다. 예로 든 것은 관리자가 없애려는 노드에서 Job 컨트롤러가 Pod의 종료 단계를 끝없이 기다리는 경우, 드레인이 시작된 뒤에야 스토리지 오퍼레이터가 유지보수를 알게 되는 경우입니다." %}

## 1. v1.37에서 정해 둔 다섯 가지 수명 주기 조건

Kubernetes v1.37은 노드 수명 주기를 나타내는 Node 조건 다섯 가지를 `NodeConditionType` 상수로 예약하고, 기본으로 꺼진 알파 기능 게이트 `NodeLifecycleConditions`를 도입했습니다. v1.37 소개 글에 따르면 이 게이트는 그 릴리스에서 사실상 아무 일도 하지 않으며, 조건을 쓰는 데 게이트를 켤 필요도 없습니다.

| 조건 | 나타내는 상태 |
| --- | --- |
| `DrainInProgress` | 관리자가 고른 드레인 기준에 따라 노드를 드레인하는 중입니다. |
| `Drained` | 관리자가 고른 드레인 기준이 충족되었습니다. |
| `MaintenancePlanned` | 노드에 앞으로 변경이 예정되어 있습니다. |
| `MaintenanceInProgress` | 노드가 유지보수를 받는 중입니다. |
| `GracefulNodeShutdownInProgress` | 노드에서 Graceful Node Shutdown이 진행 중입니다. |

조건의 `status`가 `True`이면 그 상태가 관찰되고 있다는 뜻이고, `False`이면 관찰되지 않는다는 뜻이며, `Unknown`은 판단할 수 없다는 뜻입니다. v1.37까지는 관리자나 관리자가 허가한 컨트롤러가 이 조건을 직접 쓰고 지워야 했습니다. v1.38에서는 드레인에 해당하는 두 조건을 `kubectl`이 대신 기록할 수 있게 되었습니다.

## 2. 켜는 방법과 조건이 바뀌는 시점

이 기능은 알파이며 기본으로 꺼져 있습니다. 켜려면 v1.38 이상의 `kubectl`에 환경 변수를 줍니다.

```bash
KUBECTL_DRAIN_NODE_CONDITIONS=true kubectl drain <node-name>
```

기능을 켜면 `kubectl`은 드레인이 진행되는 동안 두 조건을 함께 갱신합니다. Node 수명 주기 조건 문서에 정리된 동작은 다음과 같습니다.

| 시점 | `DrainInProgress` | `Drained` | `reason` |
| --- | --- | --- | --- |
| 노드 처리 시작 | True | False | `KubectlDrainStarted` |
| 드레인 기준 충족 | False | True | `KubectlDrainCompleted` |
| 실패 또는 시간 초과 | False | False | `KubectlDrainFailed` |
| 중단 처리 | False | False | `KubectlDrainInterrupted` |
| uncordon | False | False | `KubectlUncordoned` |

드레인이 끝난 뒤에는 `kubectl get node <node-name> -o jsonpath=...`로 두 조건만 골라 볼 수 있습니다. 블로그의 예시 출력은 `DrainInProgress=False reason=KubectlDrainCompleted`와 `Drained=True reason=KubectlDrainCompleted` 두 줄입니다.

블로그는 `Drained=True`의 뜻을 일부러 좁게 정했다고 밝혔습니다. 이 값은 해당 `kubectl drain` 실행이 고른 기준이 충족되었다는 뜻일 뿐입니다. 노드에 Pod가 하나도 없다거나, 다른 드레인 도구도 같은 Pod를 골랐을 것이라거나, 노드를 종료해도 된다는 뜻은 아닙니다.

## 3. 노드를 다시 쓰려면

유지보수가 끝나면 평소처럼 `kubectl uncordon`을 실행합니다. `kubectl`이 남긴 조건을 지우려면 uncordon에도 같은 환경 변수를 줍니다.

```bash
KUBECTL_DRAIN_NODE_CONDITIONS=true kubectl uncordon <node-name>
```

이렇게 하면 두 드레인 조건이 모두 `False`가 되고 `reason`은 `KubectlUncordoned`로 기록됩니다. 문서에 따르면 `--dry-run=client`로 실행하면 조건을 갱신하지 않고, `--dry-run=server`로 실행하면 조건 갱신을 서버 dry-run 요청으로 보내 저장하지 않습니다.

## 4. 권한, 실패 처리, 라이브러리 사용

조건 기록은 Node의 status 하위 리소스를 사용합니다. 따라서 `kubectl`을 실행하는 사용자에게 `nodes/status`에 대한 patch 권한이 있어야 합니다. 이 권한은 cordon할 때 필요한 Node 객체 수정 권한과는 별개입니다.

블로그는 조건 기록이 최선 노력 방식이라고 설명합니다. 상태 갱신이 실패하면 `kubectl`은 경고를 출력하고 드레인 결과는 원래대로 유지합니다. 프로세스나 호스트가 비정상 종료되면 `DrainInProgress=True`가 낡은 채로 남을 수 있는데, 이 경우 권한 있는 관리자가 조건의 타임스탬프를 확인해 고치거나 지웁니다.

`kubectl drain` 라이브러리를 가져다 쓰는 프로그램은 이 조건을 자동으로 기록하지 않습니다. 수명 주기 관찰 정보를 남기려면 드레인 도우미의 `ConditionReporter`를 직접 설정해야 합니다.

문서는 핵심 워크로드 컨트롤러가 수명 주기 조건을 보고 동작을 바꾸지 않는다고 밝힙니다. 스케줄링을 막을 때는 여전히 `kubectl cordon`이나 `.spec.unschedulable`을, Pod를 안전하게 내보낼 때는 `kubectl drain`을, 스케줄링과 축출 정책에는 taint와 toleration을 씁니다. 블로그에 따르면 관찰과 정책을 분리해 두어, 컨트롤러와 수명 주기 자동화가 이 신호를 어떻게 쓸지는 앞으로의 작업에서 정합니다. 다음 단계는 KEP-5683(Node Lifecycle Conditions)에서 논의되며, Node Lifecycle Working Group이 이 작업을 맡고 있습니다.

## 참고 자료

- [Kubernetes 블로그, "Kubernetes v1.38: Reporting Node Drain Progress" (2026-12-31)](https://kubernetes.io/blog/2026/12/31/kubernetes-v1-38-kubectl-drain-node-conditions/)
- [Kubernetes 문서, Node lifecycle conditions](https://kubernetes.io/docs/reference/node/node-lifecycle-conditions/)
- [Kubernetes 블로그, "Kubernetes v1.37: Introducing Node Lifecycle Conditions" (2026-09-09)](https://kubernetes.io/blog/2026/09/09/kubernetes-v1-37-node-lifecycle-conditions/)
