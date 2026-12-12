---
title: "CloudNativePG 1.31, 데이터 손실 없는 스위치오버와 Pod 무중단 리소스 조정을 넣은 PostgreSQL 오퍼레이터"
date: 2026-12-13 06:00:00 +0900
description: "Kubernetes용 PostgreSQL 오퍼레이터 CloudNativePG가 2026년 12월 10일 1.31.0과 1.30.3을 내놓았습니다. 장애 조치와 스위치오버 개선, OpenTelemetry 로그 내보내기, Pod 리소스 즉시 조정, 보안 권고와 업그레이드 전에 볼 기본값 변화를 정리합니다."
tags: [Kubernetes, PostgreSQL, CloudNativePG]
ai_assisted: true
---

CloudNativePG 커뮤니티는 2026년 12월 10일 CloudNativePG 1.31.0과 유지보수 릴리스 1.30.3을 공개했습니다. CloudNativePG는 Kubernetes에서 PostgreSQL 클러스터의 생성, 고가용성, 백업과 복구를 관리하는 오픈소스 오퍼레이터이고, 1.31.0은 이 프로젝트가 CNCF 인큐베이팅 프로젝트가 된 뒤 처음 나온 마이너 릴리스입니다. 50명이 커밋 479개를 보탠 큰 릴리스이며, 업그레이드하면 모든 클러스터가 한 번씩 롤링 업데이트됩니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 스위치오버는 새 프라이머리가 이전 프라이머리의 데이터를 모두 받을 때까지 승격을 미룹니다. 장애 조치(failover)는 미루지 않습니다.
- `.spec.resourcesUpdateStrategy: inPlace`를 쓰면 CPU·메모리만 바뀐 Pod를 재시작 없이 조정합니다. Kubernetes 1.33 이상이 필요합니다.
- 오퍼레이터와 인스턴스 매니저의 로그를 OTLP로 OpenTelemetry 수집기에 바로 보냅니다.
- PostgreSQL 19를 지원하고, 이미지를 지정하지 않은 새 클러스터의 기본 이미지는 `19.0-system-trixie`입니다.
- 두 릴리스 모두 가져오기(import) 중 비밀번호 검증 값이 로그에 남던 보안 권고 GHSA-725c-v6f3-3fwv를 고칩니다.
</div>

{% include why.html q="PostgreSQL 복제본을 프라이머리로 올릴 때 왜 Kubernetes Lease 객체가 필요할까?" a="CloudNativePG 문서에 따르면 Lease는 **한 번에 최대 한 인스턴스만 스스로 프라이머리로 올라가게** 하려고 씁니다. 보관된 WAL을 읽던 복제본은 아직 보관되지 않은 구간을 스트림의 끝으로 오해할 수 있고, 그 상태로 승격하면 이전 프라이머리가 확인해 준 마지막 쓰기가 사라집니다. 인스턴스는 Lease를 얻어야만 승격할 수 있으므로, 이전 프라이머리가 Lease를 놓을 때까지 승격이 기다립니다. 문서는 Lease만으로는 API 서버와 끊긴 채 계속 도는 프라이머리를 막지 못하므로 격리 검사와 함께 켜 두라고 권합니다." %}

## 1. 장애 조치와 스위치오버

1.31은 1.30에서 들어온 프라이머리 Lease를 바탕으로 장애 조치 동작을 다듬었습니다. 프라이머리가 네트워크에서 끊겼는데 복제 연결은 열려 있는 경우, 복제본은 선출이 끝난 뒤가 아니라 장애 조치가 시작될 때부터 Lease 시간(`leaseDurationSeconds`)을 잽니다. 격리된 프라이머리가 멈추는 데 걸리는 시간도 `.spec.primaryLease` 설정을 따르게 되었습니다. 문서에 적힌 기본값은 다음과 같습니다.

| 항목 | 기본값 | 역할 |
| --- | --- | --- |
| `leaseDurationSeconds` | 15 | 바뀌지 않은 Lease를 가져오기 전까지 기다리는 시간 |
| `renewDeadlineSeconds` | 10 | 프라이머리가 갱신을 포기하기 전까지 재시도하는 시간 |
| `retryPeriodSeconds` | 2 | Lease 획득·갱신 재시도 간격 |

스위치오버에서는 이전 프라이머리가 종료하며 마지막 WAL 위치를 Lease의 `cnpg.io/position` 주석에 남깁니다. 새 프라이머리 후보는 자기 위치를 이 값과 비교해, 모자라면 승격을 미루고 `PromotionHeldBack` 이벤트를 남깁니다. 비동기 복제에서 뒤처진 복제본이 승격돼 데이터가 빠지는 일을 막기 위한 동작입니다. 운영자가 고를 수 있는 길은 세 가지입니다.

- 기다립니다. 문서는 대개 기다리면 해결된다고 설명합니다.
- Lease에서 `cnpg.io/position` 주석을 지워 바로 승격합니다. 이전 프라이머리에만 있던 데이터는 빠집니다.
- 이전 프라이머리에 `kubectl cnpg promote --force`를 실행해 스위치오버를 취소합니다.

타임라인이 갈라진 복제본은 읽기 서비스, 선출, 장애 조치 정족수에서 빠지고, `Cluster` 상태와 `ReplicaDiverged` 이벤트, `cnpg_collector_replicas_diverged` 지표로 드러납니다.

## 2. 운영 기능: 로그, 리소스, 권한

오퍼레이터, 인스턴스 매니저, PgBouncer 인스턴스 매니저는 이제 OTLP(gRPC 또는 HTTP)로 로그를 OpenTelemetry 수집기에 보냅니다. 표준 `OTEL_*` 환경 변수로 켜므로 `Cluster`마다 다른 수집기를 둘 수 있고, PostgreSQL과 PGAudit 기록은 구조화된 속성으로 나갑니다.

`.spec.resourcesUpdateStrategy`의 기본값은 `recreate`입니다. `inPlace`로 바꾸면 컨테이너 리소스만 달라진 Pod를 `pods/resize` 하위 리소스로 조정해 재시작도 스위치오버도 일어나지 않습니다. 제자리 조정이 불가능한 변경이면 Pod를 다시 만듭니다.

선언형 관리도 넓어졌습니다. `DatabaseRole`에 `password` 항목을 넣으면 오퍼레이터가 비밀번호를 만들고 교체하며, `Database` 리소스의 `.spec.permissions`로 데이터베이스의 `CONNECT`, `CREATE`, `TEMPORARY` 권한을, 스키마의 `permissions`로 `USAGE`와 `CREATE` 권한을 부여하거나 회수합니다. 동기 복제에는 `podFailureDomainKeys`와 `nodeFailureDomainKeys`가 생겨, 프라이머리와 다른 가용 영역의 인스턴스만 동기 대기 서버로 고를 수 있습니다.

## 3. 업그레이드 전에 확인할 변화

릴리스 노트의 중요 변경 가운데 기존 운영 방식에 영향을 줄 수 있는 항목은 다음과 같습니다.

| 바뀐 점 | 내용 |
| --- | --- |
| 데이터베이스 접속 권한 | 오퍼레이터가 만드는 데이터베이스에서 `PUBLIC`의 `CONNECT`를 회수합니다. 기존 데이터베이스는 그대로입니다. |
| 서비스 계정 토큰 | 인스턴스 Pod에서 `automountServiceAccountToken`을 끕니다. 자동 마운트에 기대던 사이드카를 점검해야 합니다. |
| 부트스트랩 | `Job` 대신 인스턴스 Pod의 init 컨테이너가 처리합니다. |
| 볼륨 스냅숏 백업 | 온라인 백업에 전용 WAL 볼륨이 빠지므로, 복구할 때 WAL 아카이브가 필요합니다. |
| `smartShutdownTimeout` | 새 클러스터의 기본값이 180초에서 0초가 됩니다. |
| 인증서 키 | 새 클러스터는 ECDSA P-384를 씁니다. 기존 클러스터는 P-256을 유지합니다. |
| 상태 포트 | 항상 TLS를 쓰며 HTTP 대체 경로가 사라졌습니다. |

기존 `minSyncReplicas`, `maxSyncReplicas`, `syncReplicaElectionConstraint` 설정은 지원 중단 상태이며 1.33.0에서 제거될 예정입니다. 내장 Barman Cloud 지원은 1.31이 마지막으로, 1.32.0부터 빠지므로 그 전에 Barman Cloud 플러그인으로 옮겨야 합니다.

## 4. 보안 권고와 지원 기간

GHSA-725c-v6f3-3fwv는 `monolith` 방식의 `bootstrap.initdb.import`에 `roles` 목록을 주면, 원본 데이터베이스 사용자 역할들의 SCRAM-SHA-256 또는 md5 비밀번호 검증 값이 가져오기 로그에 남던 문제입니다. 1.31.0과 1.30.3은 이 값을 더 이상 기록하지 않습니다. 영향받는 버전으로 이런 가져오기를 했고 로그를 보관했다면 원본과 대상의 해당 역할 비밀번호를 바꾸고 로그를 지우라고 공지는 안내합니다.

1.30.3은 PostgreSQL 19 지원, 아키텍처별 이미지 매니페스트의 Cosign 서명, Pooler 설정 강화, 이 보안 수정과 다른 수정 14건을 1.30 계열로 가져왔습니다. 공지에 따르면 1.30.x는 2027년 3월 10일까지, 1.31.x는 2027년 6월 무렵까지 지원되며, 프로젝트는 모든 사용자에게 업그레이드를 권합니다.

## 참고 자료

- [PostgreSQL News, CloudNativePG 1.31.0 and 1.30.3 Released! (2026-12-10)](https://www.postgresql.org/about/news/cloudnativepg-1310-and-1303-released-3480/)
- [CloudNativePG 1.31 릴리스 노트](https://cloudnative-pg.io/docs/1.31/release_notes/v1.31/)
- [CloudNativePG 문서, Failover](https://cloudnative-pg.io/docs/1.31/failover/)
