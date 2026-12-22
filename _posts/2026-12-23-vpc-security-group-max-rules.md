---
title: "Amazon VPC 보안 그룹 MaxRules, 계정 단위였던 규칙 수 한도를 보안 그룹마다 따로 지정"
date: 2026-12-23 06:00:00 +0900
description: "AWS가 2026년 12월 21일 Amazon VPC 보안 그룹마다 인바운드·아웃바운드 규칙 수 한도를 따로 정하는 MaxRules를 추가했습니다. 이전 방식과 달라진 점, 한도 계산법, 기존 네트워크 인터페이스를 옮기는 순서를 정리합니다."
tags: [AWS, VPC, 보안]
ai_assisted: true
---

AWS는 2026년 12월 21일 Amazon VPC에서 보안 그룹마다 인바운드·아웃바운드 규칙 수의 최댓값을 따로 정할 수 있게 했습니다. 지금까지 이 한도는 계정 전체에 하나뿐이어서, 보안 그룹 하나에 규칙을 많이 넣으려면 모든 보안 그룹의 한도를 함께 올려야 했습니다. 새 설정값의 이름은 MaxRules이며, 모든 AWS 리전에서 추가 요금 없이 쓸 수 있습니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 보안 그룹을 만들 때나 만든 뒤에 MaxRules로 그 그룹만의 규칙 수 한도를 정합니다. 설정하지 않으면 지금처럼 계정 할당량(기본 60)을 따릅니다.
- 한 네트워크 인터페이스에 붙은 보안 그룹들의 MaxRules 합은 "네트워크 인터페이스당 보안 그룹 규칙 수" 할당량(기본 300, 최대 1,000)을 넘을 수 없습니다.
- MaxRules가 있는 보안 그룹이 붙은 네트워크 인터페이스에는 보안 그룹을 최대 16개까지 붙일 수 있습니다.
- MaxRules가 있는 그룹과 없는 그룹이 섞여 있으면 각 그룹이 60으로 계산되어, 높은 값을 쓰려면 모든 그룹에 MaxRules를 설정해야 합니다.
- AWS CLI의 `--max-rules` 옵션, SDK, 콘솔의 Edit max rules 메뉴로 설정합니다.
</div>

{% include why.html q="보안 그룹 하나의 규칙 한도를 올리면 왜 네트워크 인터페이스에 붙일 수 있는 보안 그룹 수가 줄어들까?" a="Amazon VPC 할당량 문서에 따르면 MaxRules를 쓰지 않을 때는 **보안 그룹당 규칙 수 할당량과 네트워크 인터페이스당 보안 그룹 수 할당량을 곱한 값이 1,000을 넘을 수 없습니다.** AWS 발표는 규칙이 많이 필요한 그룹이 하나만 있어도 계정 한도를 올려야 했고, 그 결과 인터페이스당 보안 그룹 수가 줄었다고 설명합니다. MaxRules는 이 계산을 그룹별 값의 합으로 바꿉니다." %}

## 1. 계정 할당량 하나에서 그룹별 한도로

이번 변화 전까지 모든 보안 그룹은 "보안 그룹당 인바운드 또는 아웃바운드 규칙 수" 할당량을 똑같이 적용받았습니다. 기본값은 60이고, 이 값을 올리면 계정 안의 모든 보안 그룹에 함께 적용되었습니다. AWS 문서는 이 방식이 일부 보안 그룹에 쓰지 않는 규칙 자리를 남길 수 있다고 적고 있습니다.

MaxRules는 이 한도를 보안 그룹 단위로 내립니다. 문서에 나온 예시는 한 네트워크 인터페이스에 세 그룹을 붙이는 경우입니다.

| 보안 그룹 | 용도 | MaxRules |
| --- | --- | --- |
| A | 데이터베이스 계층 | 150 |
| B | 애플리케이션 계층 | 80 |
| C | 관리용 접근 | 70 |

세 값의 합은 300으로, 네트워크 인터페이스당 보안 그룹 규칙 수 할당량의 기본값과 같습니다. MaxRules는 선택 사항이라 설정하지 않은 보안 그룹은 아무것도 바꾸지 않아도 이전처럼 동작합니다.

## 2. 한도는 이렇게 계산됩니다

MaxRules 값은 1 이상이고, 계정의 "네트워크 인터페이스당 보안 그룹 규칙 수" 할당량을 넘을 수 없습니다. 이 값은 다음 네 범주에 각각 따로 적용됩니다.

- IPv4 인바운드 규칙
- IPv4 아웃바운드 규칙
- IPv6 인바운드 규칙
- IPv6 아웃바운드 규칙

MaxRules를 100으로 정하면 네 범주에 각각 100개까지 규칙을 둘 수 있습니다. 규칙을 세는 방식은 기존 할당량과 같습니다. CIDR 블록이나 다른 보안 그룹을 참조하는 규칙은 1개로 세고, 고객 관리형 접두사 목록을 참조하는 규칙은 그 목록의 최대 항목 수만큼 셉니다. AWS 관리형 접두사 목록은 목록의 가중치만큼 계산됩니다.

Amazon VPC는 보안 그룹을 네트워크 인터페이스에 연결할 때와 MaxRules 값을 바꿀 때 인터페이스에 붙은 그룹들의 MaxRules 합을 검사합니다. 이 검사를 통과하는 한 인터페이스 하나에 보안 그룹을 최대 16개까지 붙일 수 있고, 기존 "네트워크 인터페이스당 보안 그룹 수" 할당량(기본 5)은 적용되지 않습니다. 문서에 따르면 MaxRules를 지원하는 대상은 EC2 인스턴스와 EC2 Auto Scaling 그룹, Amazon EKS, Elastic Load Balancing의 세 가지 로드 밸런서, Amazon RDS, Amazon API Gateway, AWS Client VPN이 쓰는 네트워크 인터페이스입니다.

## 3. 설정하고 바꾸는 방법

새 보안 그룹은 `create-security-group`에 `--max-rules`를 붙여 만듭니다.

```sh
aws ec2 create-security-group \
    --group-name MySecurityGroup \
    --description "My security group" \
    --vpc-id vpc-0abc123456789def0 \
    --max-rules 220
```

기존 그룹의 값은 `modify-security-group-attribute --max-rules`로 바꾸고, `reset-security-group-attribute --attribute maxRules`로 없앱니다. 값 변경은 비동기로 처리됩니다. Amazon VPC가 그룹에 연결된 모든 네트워크 인터페이스를 검증하는 동안 상태는 `modify-in-progress`이고, 끝나면 `modify-complete` 또는 `modify-failed`가 됩니다. 문서는 실패의 가장 흔한 원인으로 새 값 때문에 인터페이스가 할당량을 넘는 경우를 듭니다.

변경에는 몇 가지 제약이 있습니다.

- 기존 그룹의 MaxRules는 네 범주 가운데 가장 많은 규칙 수보다 작게 정할 수 없습니다.
- 한 번에 한 그룹씩만 바꿀 수 있고, 일괄 변경 기능은 없습니다.
- 진행 중인 변경이 끝나기 전에는 같은 그룹에 새 변경을 시작할 수 없습니다.
- 값을 바꾸거나 없애도 규칙이 추가되거나 지워지지는 않습니다.
- `ec2:ModifySecurityGroupAttribute`와 `ec2:ResetSecurityGroupAttribute` 권한이 필요합니다.
- 공유된 보안 그룹은 소유자만 MaxRules를 바꿀 수 있고, 그 값은 참여 계정의 네트워크 인터페이스에도 적용됩니다.

## 4. 기존 네트워크 인터페이스를 옮기는 순서

이미 보안 그룹이 붙어 있는 네트워크 인터페이스는 계정 할당량을 그대로 씁니다. MaxRules가 있는 그룹과 없는 그룹이 한 인터페이스에 섞이면 두 가지 제한이 생깁니다. 어느 그룹의 MaxRules도 보안 그룹당 규칙 수 할당량(기본 60)보다 높을 수 없고, 모든 그룹이 MaxRules 값과 관계없이 60으로 계산됩니다. 기본 할당량에서는 5 × 60 = 300이므로 보안 그룹 5개가 한계입니다.

AWS 문서가 안내하는 이전 순서는 다음과 같습니다.

1. `describe-network-interfaces`로 인터페이스에 붙은 보안 그룹 ID를 확인합니다.
2. 각 그룹의 MaxRules 값을 정합니다. 문서는 가장 간단한 선택으로 기존 할당량 값(기본 60)을 제시합니다.
3. 모든 그룹에 `modify-security-group-attribute --max-rules`를 실행합니다.
4. `describe-security-groups`로 각 그룹의 `MaxRulesUpdate` 상태가 `modify-complete`인지 확인합니다.

모든 그룹에 MaxRules가 설정된 뒤에야 60보다 높은 값을 주거나, 더 큰 값을 가진 새 그룹을 붙일 수 있습니다. 문서에 따르면 `describe-network-interfaces`는 MaxRules를 돌려주지 않으므로 값은 `describe-security-groups`나 콘솔의 Max rules 열에서 확인합니다.

## 참고 자료

- [AWS What's New, "Amazon VPC now supports custom rule limits for individual security groups" (2026-12-21)](https://aws.amazon.com/about-aws/whats-new/2026/12/custom-rule-limits/)
- [Amazon VPC 사용자 가이드, Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)
- [Amazon VPC 사용자 가이드, Set the maximum number of rules for a security group](https://docs.aws.amazon.com/vpc/latest/userguide/set-security-group-max-rules.html)
- [Amazon VPC 사용자 가이드, Create a security group for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/creating-security-groups.html)
- [Amazon VPC 사용자 가이드, Amazon VPC quotas](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)
