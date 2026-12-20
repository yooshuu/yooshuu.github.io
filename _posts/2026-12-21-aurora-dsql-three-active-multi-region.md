---
title: "Aurora DSQL, 세 리전 모두에서 읽고 쓰는 3-액티브 멀티 리전 클러스터 지원"
date: 2026-12-21 06:00:00 +0900
description: "AWS가 2026년 12월 18일 Amazon Aurora DSQL에 세 피어 리전으로 이루어진 멀티 리전 클러스터를 추가했습니다. 기존 증인 리전 구성과 무엇이 다른지, 만드는 방법과 지울 때 주의할 점을 정리합니다."
tags: [AWS, Aurora, Aurora DSQL, PostgreSQL]
ai_assisted: true
---

AWS는 2026년 12월 18일 서버리스 분산 SQL 데이터베이스 Amazon Aurora DSQL이 세 리전을 피어로 묶는 3-액티브 멀티 리전 클러스터를 지원한다고 발표했습니다. 지금까지 Aurora DSQL의 멀티 리전 클러스터는 읽기와 쓰기를 받는 피어 리전 두 곳과 엔드포인트가 없는 증인(witness) 리전 한 곳으로 이루어졌습니다. 새 구성에서는 세 리전이 모두 엔드포인트와 데이터 전체 사본을 가지므로, 세 리전의 애플리케이션이 강한 일관성을 갖춘 하나의 데이터베이스를 함께 읽고 씁니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 멀티 리전 클러스터 구성에 "피어 리전 세 곳"이 추가되었고, 이 구성에는 증인 리전이 없습니다.
- 세 리전 모두 리전 엔드포인트와 데이터 전체 사본을 가지며 읽기와 쓰기를 받습니다.
- 구성 방식은 클러스터를 만들 때 고르며, 만든 뒤에는 클러스터 수명 내내 바꿀 수 없습니다.
- Aurora DSQL이 멀티 리전 클러스터를 지원하는 모든 리전에서 쓸 수 있습니다.
- 같은 날 Aurora DSQL은 PostgreSQL 트리거 지원도 함께 발표했습니다.
</div>

{% include why.html q="데이터를 저장하지도 않는 증인 리전은 멀티 리전 데이터베이스에서 무슨 일을 할까?" a="Aurora DSQL 문서에 따르면 증인 리전은 암호화된 트랜잭션 로그를 **제한된 기간만큼만** 저장해 멀티 리전 클러스터의 내구성과 가용성을 높입니다. 쓰기 트랜잭션 로그만 받고 사용자 데이터 저장소는 쓰지 않으며, 암호화 키를 보관하지 않고 엔드포인트도 없어서 사용자가 이곳의 데이터에 접근할 수 없습니다. 문서는 증인 리전에 장애가 나도 클러스터 가용성에는 영향이 없고, 복구될 때까지 쓰기 지연이 잠시 늘 수 있다고 설명합니다. 늘어나는 폭은 클러스터에 속한 리전끼리의 지리적 거리에 따라 달라집니다." %}

## 1. 두 가지 멀티 리전 구성 비교

Aurora DSQL 사용자 가이드는 이제 멀티 리전 클러스터 구성을 두 가지로 나눕니다. 두 구성 모두 피어 리전마다 자기 클러스터, 리전 엔드포인트, 데이터 전체 사본을 둡니다.

| 항목 | 피어 2 + 증인 1 | 피어 3 |
| --- | --- | --- |
| 피어 리전 수 | 2 | 3 |
| 증인 리전 | 1곳 | 없음 |
| 리전 엔드포인트 | 피어 리전마다 1개 | 피어 리전마다 1개 |
| `GetCluster`의 `witnessRegion` 값 | 있음 | 없음 |

AWS 문서에 따르면 Aurora DSQL은 멀티 리전 클러스터의 활성 리전 사이에서 쓰기를 동기식으로 커밋합니다. 쓰기 지연은 리전 사이의 지리적 거리에 따라 정해지고, 리전을 멀리 떨어뜨릴수록 장애 영역은 더 잘 분리되지만 쓰기 지연은 커집니다. 문서가 밝힌 가용성 목표는 단일 리전 클러스터 99.99%, 멀티 리전 클러스터 99.999%입니다. 3-액티브 구성만의 가용성이나 지연 수치는 이번 발표와 문서에 따로 나와 있지 않습니다.

## 2. 세 리전 클러스터 만들기

세 리전 클러스터는 각 리전에 클러스터를 하나씩 만든 뒤 서로 피어링해서 구성합니다. 첫 단계에서는 증인 리전이나 피어를 지정하지 않고 `multiRegionEnabled`만 켭니다.

```sh
aws dsql create-cluster \
    --region us-east-1 \
    --multi-region-properties multiRegionEnabled=true
```

같은 명령을 `us-east-2`, `us-west-2`에서도 실행하면 세 클러스터가 모두 `PENDING_SETUP` 상태가 됩니다. 다음 단계로 각 리전에서 `update-cluster`를 실행하는데, 세 명령 모두 자기 자신을 포함한 세 클러스터 ARN 목록을 똑같이 넘깁니다.

```sh
aws dsql update-cluster \
    --region us-east-1 \
    --identifier '<us-east-1 클러스터 ID>' \
    --multi-region-properties '{"clusters": ["<us-east-1 ARN>","<us-east-2 ARN>","<us-west-2 ARN>"]}'
```

세 클러스터를 모두 갱신하면 상태가 `PENDING_SETUP`에서 `CREATING`을 거쳐 `ACTIVE`로 바뀝니다. 문서는 `get-cluster` 응답에서 `status`가 `ACTIVE`이고, `clusters`에 ARN 세 개가 있으며, `witnessRegion` 필드가 없으면 세 리전 클러스터가 준비된 것이라고 안내합니다.

기존 피어 2 + 증인 1 구성은 지금처럼 `create-cluster`에 `{"witnessRegion":"us-west-2"}` 같은 값을 주고 두 클러스터를 서로의 ARN으로 피어링해 만듭니다.

## 3. 리전 선택과 운영할 때 주의할 점

세 리전 클러스터는 다른 멀티 리전 클러스터와 같은 리전 목록과 고려 사항을 따릅니다. 문서의 멀티 리전 지원 리전은 북미 5곳, 아시아 태평양 8곳, 유럽 6곳이며, 아시아 태평양에는 서울, 도쿄, 오사카, 싱가포르 등이 들어 있습니다. 옵트인 리전을 쓰려면 먼저 계정에서 그 리전을 켜야 합니다.

운영할 때 확인할 점은 다음과 같습니다.

- **구성 고정**: 구성 방식은 클러스터를 만들 때 정하고 수명 내내 바뀌지 않습니다. 기존 피어 2 + 증인 1 클러스터를 그대로 세 피어 구성으로 바꾸는 방법은 문서에 없습니다.
- **피어링하지 않은 클러스터**: `multiRegionEnabled`로 만든 뒤 피어링하지 않은 클러스터는 계속 `PENDING_SETUP`에 머물고, 지울 때까지 멀티 리전 클러스터 할당량을 차지합니다.
- **삭제 순서**: 각 리전에서 삭제 보호를 끄고(`--no-deletion-protection-enabled`) `delete-cluster`를 실행합니다. 한 리전에서 지운 클러스터는 `PENDING_DELETE`를 거쳐 `DELETING`으로 바뀌고, 세 피어 리전에서 모두 지울 때까지 `DELETING`에 머뭅니다.

같은 날 AWS는 Aurora DSQL의 PostgreSQL 트리거 지원도 발표했습니다. 이 기능으로 `INSERT`, `UPDATE`, `DELETE` 전후에 행 단위나 문장 단위로 PL/pgSQL 함수를 실행할 수 있고, 뷰에 대한 `INSTEAD OF` 트리거와 트랜잭션 끝으로 미루는 제약 트리거도 쓸 수 있습니다. 트리거 기능은 Aurora DSQL을 제공하는 모든 리전에서 추가 비용 없이 쓸 수 있습니다.

## 참고 자료

- [AWS What's New, "Amazon Aurora DSQL now supports three-active multi-Region cluster peering" (2026-12-18)](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-three-active-multi-region-cluster-peering/)
- [AWS What's New, "Amazon Aurora DSQL now supports PostgreSQL triggers" (2026-12-18)](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-triggers/)
- [Aurora DSQL 사용자 가이드, Multi-Region cluster topologies](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/multi-region-topologies.html)
- [Aurora DSQL 사용자 가이드, Using AWS CLI](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/multi-region-aws-cli.html)
- [Aurora DSQL 사용자 가이드, Resilience in Amazon Aurora DSQL](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/disaster-recovery-resiliency.html)
- [Aurora DSQL 사용자 가이드, What is Amazon Aurora DSQL?](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/what-is-aurora-dsql.html)
