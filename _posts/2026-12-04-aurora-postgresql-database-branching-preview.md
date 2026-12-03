---
title: "Amazon Aurora PostgreSQL, 운영 데이터로 테스트용 브랜치를 만드는 데이터베이스 브랜치 프리뷰"
date: 2026-12-04 06:00:00 +0900
description: "AWS가 Aurora PostgreSQL에서 운영 클러스터의 데이터를 copy-on-write로 나눠 쓰는 격리된 테스트 환경, 데이터베이스 브랜치를 프리뷰로 내놓았습니다. 브랜치의 구조와 만드는 방법, 클론·블루/그린 배포와의 차이, 프리뷰 한도를 정리합니다."
tags: [AWS, Aurora, PostgreSQL, AI 에이전트]
ai_assisted: true
---

AWS는 2026년 12월 2일, Amazon Aurora PostgreSQL에 데이터베이스 브랜치(database branching)를 프리뷰로 추가했습니다. 데이터베이스 브랜치는 운영 클러스터의 데이터를 바탕으로 만든 격리된 테스트용 데이터베이스로, 개발자와 AI 코딩 에이전트가 마이그레이션 스크립트나 스키마 변경을 운영 데이터에 가까운 환경에서 먼저 돌려 보도록 만든 기능입니다. 브랜치의 구조와 만드는 방법, 기존 복사 방식과의 차이, 프리뷰 한도를 정리합니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 브랜치는 부모 클러스터의 데이터 페이지를 함께 쓰고, 브랜치에서 바뀐 데이터만 따로 저장하는 copy-on-write 방식입니다.
- 브랜치마다 쉴 때 0까지 줄어드는 Aurora Serverless 컴퓨팅과 전용 읽기/쓰기 엔드포인트가 붙습니다.
- 암호화, 데이터베이스 사용자와 역할, 동적 데이터 마스킹 정책을 부모 클러스터에서 그대로 물려받습니다.
- TTL이 필수이며, TTL이 지나면 Aurora가 브랜치를 자동으로 지웁니다.
- 프리뷰는 Aurora PostgreSQL 17 이상, 미국 동부(오하이오)·유럽(프랑크푸르트)·아시아 태평양(뭄바이) 리전에서만 됩니다. 서울은 없습니다.
</div>

{% include why.html q="데이터베이스 브랜치는 큰 운영 데이터베이스를 어떻게 금방 복사할까?" a="Aurora 문서에 따르면 브랜치는 처음에 부모 클러스터의 데이터 페이지를 그대로 함께 씁니다. 데이터를 실제로 복사하지 않고, 브랜치에서 바뀐 데이터만 따로 저장하는 copy-on-write 방식이라 만들 때 빠르고 저장 공간도 적게 듭니다. 브랜치에서 일어난 쓰기는 브랜치 쪽에만 남기 때문에 운영 클러스터나 다른 브랜치의 데이터에는 영향을 주지 않습니다." %}

## 1. 브랜치 하나에 들어 있는 것

AWS 문서는 데이터베이스 브랜치를 copy-on-write 저장소와 격리된 서버리스 컴퓨팅을 합친 것으로 설명합니다. 구성 요소별로 나누면 다음과 같습니다.

| 구성 요소 | 내용 |
| --- | --- |
| 저장소 | 부모의 데이터 페이지를 공유하고 바뀐 데이터만 저장 |
| 컴퓨팅 | 브랜치마다 Aurora Serverless. 인스턴스 유형을 고르지 않으며 쉴 때 0으로 축소 |
| 엔드포인트 | 브랜치 전용 읽기/쓰기 엔드포인트. VPC와 보안 그룹은 부모 설정을 따름 |
| 보안 | 저장·전송 암호화, 사용자와 역할, 동적 데이터 마스킹 정책을 부모에서 상속 |
| 수명 | 필수 TTL이 끝나면 자동 삭제 |

브랜치에서 다시 브랜치를 만들 수도 있지만, 자식 브랜치는 한 단계까지만 허용됩니다. 문서에 따르면 브랜치를 쓰는 개발자와 에이전트는 관리자가 부모 클러스터에 이미 정해 둔 접근 범위 안에서 일하게 됩니다. 부모에 설정한 동적 데이터 마스킹 정책이 브랜치 안에서도 적용되므로, 민감한 데이터는 브랜치에서도 가려진 채로 보입니다.

## 2. 관리자 준비와 브랜치를 만들고 지우는 명령

문서는 쓰는 사람을 둘로 나눕니다. 관리자나 데이터 인프라 엔지니어는 부모 클러스터에 접근 설정을 한 번 해 두고, 개발자와 AI 코딩 에이전트는 그 위에서 브랜치를 만들고 쓰고 지웁니다. 관리자가 할 일은 세 가지입니다.

- 개발자, 에이전트, 파이프라인이 쓰는 역할에 `rds:CreateBranch`, `rds:DeleteBranch`, `rds:DescribeBranches` 권한을 더합니다. Aurora 전체 권한이 있는 역할은 이 권한을 자동으로 갖습니다.
- 브랜치에 접속할 데이터베이스 사용자와 역할을 정합니다. IAM 데이터베이스 인증을 쓰면 브랜치 접근을 IAM 정책으로 다룰 수 있습니다.
- 브랜치에서 보일 데이터를 동적 데이터 마스킹 정책으로 정합니다.

브랜치는 콘솔의 클러스터 화면의 **Branches** 탭이나 AWS CLI, SDK로 만듭니다. CLI에서는 `create-branch`에 브랜치 이름과 원본 클러스터만 주면 됩니다.

```bash
aws rds create-branch \
    --branch-name feature-auth-refactor \
    --source-db-cluster-identifier my-prod-cluster \
    --ttl-seconds 604800 \
    --scaling-configuration MaxCapacity=8,SecondsUntilAutoPause=300
```

다른 브랜치에서 만들 때는 `--source-branch-name`을 더하며, 이때 TTL은 원본 브랜치에 남은 TTL을 넘을 수 없습니다. 목록과 상태는 `describe-branches`로 보고, 다 쓴 브랜치는 `delete-branch --branch-arn`으로 지웁니다. 문서는 쓰지 않는 브랜치 때문에 요금이 계속 나가지 않도록 직접 지우거나 TTL 만료를 기다리라고 안내합니다.

## 3. CI/CD와 에이전트 작업에 붙이는 방식

AWS 문서가 드는 대표적인 쓰임새는 풀 리퀘스트와 브랜치를 짝지우는 것입니다. 풀 리퀘스트가 열리면 AWS API, CLI, Amazon EventBridge 동작으로 브랜치를 만들어 코드와 데이터베이스를 함께 시험하고, 풀 리퀘스트가 닫히면 브랜치를 지웁니다. 테스트가 실패하면 브랜치를 버리기만 하면 되고, 통과하면 파이프라인이 Liquibase나 Flyway 같은 도구로 운영에 마이그레이션을 적용합니다. 문서는 이 흐름을 AWS CodePipeline이나 GitHub Actions와 EventBridge로 자동화할 수 있다고 밝힙니다.

AI 에이전트도 같은 방식으로 씁니다. 에이전트가 백엔드 코드나 마이그레이션을 만들면 자기 브랜치에서 먼저 실행해 확인하고, 브랜치마다 데이터베이스 상태가 따로 있으므로 여러 에이전트가 서로 부딪히지 않고 다른 기능을 동시에 다룰 수 있습니다. What's New 발표에 따르면 콘솔, CLI, SDK와 함께 AWS MCP Server로도 브랜치를 다룰 수 있습니다.

Aurora에는 운영 데이터를 복사하는 방법이 이미 두 가지 있었습니다. 문서는 셋의 역할을 이렇게 나눕니다.

| 방법 | 용도 | 수명 |
| --- | --- | --- |
| 데이터베이스 브랜치 | CI/CD·에이전트 작업에서 애플리케이션과 스키마 변경 시험 | 짧음. TTL로 자동 만료 |
| RDS 블루/그린 배포 | 메이저 엔진 업그레이드 같은 운영 변경을 준비하고 전환 | 검증 후 운영으로 전환 |
| Aurora 클론 | 인스턴스 유형·파라미터·읽기 복제본까지 다루는 독립 사본 | 길게 유지, 직접 삭제 |

브랜치의 컴퓨팅은 운영과 다를 수 있어서, 문서는 부하 테스트나 벤치마크 용도로는 맞지 않는다고 적고 있습니다.

## 4. 프리뷰의 한도와 제약

브랜치에서는 데이터 읽기·쓰기, DDL 실행, 스키마 마이그레이션 시험, CloudWatch Database Insights와 PostgreSQL 통계 뷰를 이용한 모니터링, ACU 범위 설정을 할 수 있습니다. 반면 Aurora가 관리하는 부분은 바꿀 수 없습니다.

- 부모가 프로비저닝 클러스터여도 브랜치는 늘 Aurora Serverless로 돕니다.
- 엔진 버전은 Aurora가 관리하고, 파라미터는 부모의 이후 변경까지 따라갑니다. 읽기 복제본은 추가할 수 없습니다.
- 브랜치는 단일 인스턴스이며 다중 AZ 장애 조치, 자동 백업, SLA가 없습니다.
- 프리뷰 동안에는 만든 뒤 브랜치 설정을 바꿀 수 없습니다.

수치로 정해진 한도는 다음과 같습니다.

| 항목 | 한도 |
| --- | --- |
| 클러스터당 브랜치 | 50개. AWS 프리 티어는 10개 |
| 계정당 브랜치 | 2,000개 |
| 컴퓨팅 | 최소 0 ACU, 기본 최대 16 ACU, 0.5 단위로 64 ACU까지. 프리 티어는 최대 4 ACU |
| TTL | 1시간~90일(1~2,160시간) |

AWS는 프리뷰 기능의 동작, 기본값, 한도가 정식 출시 전에 바뀔 수 있다며 운영 워크로드에는 쓰지 말라고 안내합니다.

## 참고 자료

- [AWS What's New, "Announcing database branching for Amazon Aurora PostgreSQL (Preview)" (2026-12-02)](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/)
- [Amazon Aurora 사용 설명서, Using database branches](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching.html)
- [Amazon Aurora 사용 설명서, How database branches work](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-how-it-works.html)
- [Amazon Aurora 사용 설명서, Getting started with database branches](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-getting-started.html)
- [Amazon Aurora 사용 설명서, Choosing between Aurora clones, Blue/Green Deployments, and database branches](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-choosing.html)
- [Amazon Aurora 사용 설명서, Branch capabilities, limitations, and quotas](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-limitations.html)
