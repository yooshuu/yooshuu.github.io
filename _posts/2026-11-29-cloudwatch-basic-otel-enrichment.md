---
title: "CloudWatch, AWS 서비스 지표를 PromQL로 묻게 하는 기본 OpenTelemetry 보강 추가"
date: 2026-11-29 06:00:00 +0900
description: "Amazon CloudWatch가 AWS 서비스 지표를 OpenTelemetry 데이터 포인트로 바꿔 PromQL로 조회하게 하는 기본 보강(basic enrichment)을 내놓았습니다. 두 보강 단계의 차이와 붙는 라벨, 켜는 방법, 필터 규칙을 정리합니다."
tags: [AWS, CloudWatch, OpenTelemetry, PromQL]
ai_assisted: true
---

Amazon CloudWatch는 2026년 11월 27일, AWS 서비스가 보내는 지표에 기본 OpenTelemetry 보강(basic enrichment)을 추가 요금 없이 적용할 수 있게 했다고 발표했습니다. 이 기능을 켜면 EC2, Lambda, RDS 같은 서비스의 기존 CloudWatch 지표가 OpenTelemetry 데이터 포인트로 바뀌어 PromQL로 조회됩니다. 리소스 태그까지 라벨로 붙이는 보강은 별도 단계로 남아 있어, 두 단계의 차이를 알고 켜는 것이 중요합니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 기본 보강은 AWS 서비스 지표에 리소스 ARN, 리전, 계정 ID, 출처 서비스 정보를 붙여 PromQL로 조회하게 합니다.
- 리소스 태그를 PromQL 라벨로 붙이는 리소스 태그 보강은 별도 단계이며, 시작할 때 단계를 정하지 않으면 이쪽이 기본값입니다.
- 원래 CloudWatch 지표는 그대로 남고, 네임스페이스와 지표 이름 단위로 보강 대상을 고를 수 있습니다.
</div>

{% include why.html q="CloudWatch PromQL에서 라벨 이름을 따옴표로 감싸야 하는 경우가 있는 이유는 무엇일까?" a="CloudWatch 문서에 따르면 OpenTelemetry 표준 속성 이름은 `service.name`처럼 점을 씁니다. 예전에는 Prometheus로 옮길 때 이 점을 밑줄로 바꿨고, 그 탓에 OpenTelemetry에서 정한 이름과 PromQL에서 조회하는 이름이 서로 달랐습니다. Prometheus 3의 PromQL은 지표와 라벨 이름에 UTF-8 문자를 그대로 쓸 수 있어 원래 이름을 유지합니다. 다만 `http.server.active_requests`처럼 점이 든 이름은 중괄호 안에서 따옴표로 감싸야 올바른 PromQL이 됩니다." %}

## 1. 기본 보강과 리소스 태그 보강

CloudWatch 문서는 OpenTelemetry 보강을 두 단계로 나눕니다.

| 단계 | 더하는 정보 | 비용 |
| --- | --- | --- |
| 기본 보강 | 리소스 속성과 계측 범위(instrumentation scope). 리소스 태그는 붙지 않음 | 추가 요금 없음 |
| 리소스 태그 보강 | 기본 보강의 정보에 각 리소스의 AWS 태그를 PromQL 라벨로 추가 | OTel Vended Metric Enrichment로 과금 |

보강 대상은 AWS 서비스가 기존 네임스페이스와 차원 구조로 CloudWatch에 올리는 지표입니다. EC2 `CPUUtilization`처럼 `InstanceId` 같은 리소스 식별 차원이 있는 지표가 OpenTelemetry 데이터 포인트로 바뀝니다. 문서에 따르면 일부 서비스는 처음부터 OpenTelemetry 형식으로 지표를 보내며, 그런 지표는 보강 없이도 PromQL로 조회됩니다.

공식 발표에 따르면 CloudWatch Omni를 설정하면 기본 보강이 기본으로 켜집니다. 다른 계정은 CloudWatch 콘솔, AWS CLI, AWS SDK로 켤 수 있고, CloudWatch OpenTelemetry 지표를 지원하는 모든 리전에서 쓸 수 있습니다. 원래 CloudWatch 지표는 바뀌지 않으며 기존 CloudWatch API로 계속 조회됩니다.

## 2. 보강된 지표에 붙는 라벨

보강된 지표는 대부분 원래 CloudWatch 지표 이름을 그대로 씁니다. 일부는 차원 구성을 드러내도록 이름이 바뀌는데, API Gateway의 `Method` 차원이 붙은 `4XXError`는 `4XXErrorByMethod`로 올라갑니다. 원래 차원은 데이터 포인트 속성이 됩니다. 문서가 든 EC2 인스턴스 예시의 라벨은 다음과 같습니다.

| PromQL 라벨 | 뜻 |
| --- | --- |
| `InstanceId` | 원래 CloudWatch 차원 |
| `"@resource.cloud.resource_id"` | 리소스 전체 ARN |
| `"@resource.cloud.region"`, `"@resource.cloud.account.id"` | 지표가 나온 리전과 계정 |
| `"@instrumentation.@name"` | 출처 서비스, 예: `cloudwatch.aws/ec2` |
| `"@aws.tag.Environment"` | 리소스 태그. 리소스 태그 보강에서만 붙음 |

계측 범위 라벨은 같은 이름의 지표를 구분할 때 쓰입니다. 문서는 RDS가 아닌 EC2의 `CPUUtilization`만 고르는 예를 보여 줍니다.

```
histogram_avg({CPUUtilization, "@instrumentation.@name"="cloudwatch.aws/ec2"})
```

지원 지표 문서에 따르면 보강된 지표는 모두 Delta temporality를 씁니다. PromQL 문서는 Delta 히스토그램에 `rate`나 `increase`를 쓰면 경고 없이 틀린 값이 나온다고 밝히고, `sum_over_time`으로 구간 합계를 더한 뒤 구간 길이로 나누는 방식을 안내합니다. ARN 라벨은 지표가 특정 리소스로 이어질 때만 붙고, API Gateway Stage처럼 지원하지 않는 리소스도 있습니다.

## 3. 켜는 방법과 단계 바꾸기

보강을 시작하려면 `cloudwatch:StartOTelEnrichment` 권한이 필요합니다. 단계는 `EnableTagEnrichment` 매개변수로 정하며, 이 값을 빼고 시작하면 CloudWatch는 과금되는 리소스 태그 보강을 씁니다. 기본 보강만 원하면 값을 `false`로 명시해야 합니다.

```
aws cloudwatch start-otel-enrichment --no-enable-tag-enrichment
```

리소스 태그 보강을 쓰려면 먼저 계정에서 텔레메트리 리소스 태그를 켜야 하고, CLI에서는 `aws observabilityadmin start-telemetry-enrichment`로 켭니다. 설정은 리전 단위이므로 여러 리전에 적용하려면 리전마다 API를 호출하거나 같은 CloudFormation, Terraform 리소스를 만들어야 합니다.

이미 보강이 돌고 있는 계정에서 `StartOTelEnrichment`를 다시 부르면 아무 일도 일어나지 않고 `EnableTagEnrichment`도 무시됩니다. 단계를 바꿀 때는 `UpdateOTelEnrichment`를 씁니다. 기본 보강으로 내리면 약 6분 안에 새 데이터에서 태그 라벨이 빠지고, 이미 저장된 데이터는 태그 라벨을 유지합니다. 태그 라벨로 거르거나 묶던 쿼리, 대시보드, 경보는 새 데이터와 맞지 않을 수 있습니다.

## 4. 보강 대상을 고르는 필터

보강은 기본적으로 지원하는 모든 네임스페이스에 적용되며, 문서의 지원 목록에는 `AWS/EC2`, `AWS/Lambda`, `AWS/EKS`, `AWS/Kafka`, `AWS/Bedrock` 등이 있습니다. 범위는 `IncludeFilters`와 `ExcludeFilters`로 좁힙니다. 두 필터의 규칙은 다음과 같습니다.

- 포함 필터를 먼저 적용하고 제외 필터에 걸린 지표를 뺍니다. 둘 다 걸리면 보강하지 않습니다.
- 이름은 대소문자를 구분해 정확히 일치해야 하며 와일드카드는 없습니다.
- 두 목록의 선택자는 합쳐서 100개까지입니다.

`UpdateOTelEnrichment`는 필터를 합치지 않고 통째로 바꿉니다. 요청에서 뺀 필터 목록은 지워지므로, 바꿀 때마다 원하는 필터 전체를 보내야 합니다. 문서는 필터를 바꾸려고 보강을 멈췄다 다시 시작하지 말라고 권하는데, 다시 시작하면 `CreatedAt`이 초기화되고 그 사이 보강이 비기 때문입니다.

## 참고 자료

- [AWS What's New, "Amazon CloudWatch announces basic OpenTelemetry enrichment at no additional cost" (2026-11-27)](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-opentelemetry-enrichment/)
- [Amazon CloudWatch 사용 설명서, AWS vended metrics in OpenTelemetry format](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTelEnrichment.html)
- [Amazon CloudWatch 사용 설명서, Filtering enrichment by namespace and metric](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTelEnrichment-Filtering.html)
- [Amazon CloudWatch 사용 설명서, Supported AWS resources and metrics for OpenTelemetry enrichment](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTelEnrichment-SupportedMetrics.html)
- [Amazon CloudWatch 사용 설명서, PromQL querying](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-PromQL-Querying.html)
- [Amazon CloudWatch 사용 설명서, Enable resource tags on telemetry](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/EnableResourceTagsOnTelemetry.html)
