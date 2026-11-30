---
title: "S3 Tables, 행을 Iceberg 테이블에 바로 써 넣는 PutRows API 추가"
date: 2026-11-30 06:00:00 +0900
description: "Amazon S3 Tables가 API 호출 한 번으로 행을 Apache Iceberg 테이블에 써 넣는 PutRows를 내놓았습니다. 데이터가 커밋되는 과정과 채널, 권한, 지원하지 않는 테이블과 재시도 규칙을 정리합니다."
tags: [AWS, S3, Iceberg, 데이터엔지니어링]
ai_assisted: true
---

AWS는 2026년 11월 29일, Amazon S3 Tables에 행을 Apache Iceberg 테이블로 바로 써 넣는 PutRows API를 추가했다고 발표했습니다. AWS에 따르면 PutRows를 쓰면 수집 인프라를 따로 운영하지 않아도 되고, 스키마 검증과 Parquet 변환, 파일 압축은 S3 Tables가 맡습니다. 같은 발표는 실시간에 가까운 작업에서 수집 인프라를 직접 만들어 운영할 때보다 비용을 최대 80%까지 줄일 수 있다고 밝힙니다.

<div class="summary" markdown="1">
**한눈에 보기**

- PutRows 요청 하나로 줄 단위 JSON이나 Avro OCF 형식의 행을 Iceberg 테이블에 씁니다.
- 받아들인 행은 보통 1분 안에, 처리량이 많은 테이블에서는 10초 만에도 조회됩니다.
- 여러 생산자가 같은 테이블에 동시에 써도 서로 조율하거나 커밋 충돌을 처리할 필요가 없습니다.
- 행을 덧붙이기만 하며, 같은 요청이 두 번 기록될 수 있는 최소 1회 전달 방식입니다.
</div>

{% include why.html q="재시도한 PutRows 요청이 같은 행을 두 번 기록할 수 있는 이유는 무엇일까?" a="S3 Tables 문서에 따르면 PutRows는 최소 1회(at-least-once) 전달을 보장하고, 재시도한 요청의 중복을 걸러 내지 않습니다. 원래 요청이 받아들여지지 않았다면 재시도가 행을 처음으로 씁니다. 원래 요청은 받아들여졌는데 응답만 받지 못했다면 재시도가 같은 행을 한 번 더 씁니다. 문서는 이렇게 생긴 중복을 고유 키 열을 두고 조회할 때 걸러 내라고 안내합니다." %}

## 1. 행이 테이블에 들어가는 과정

S3 Tables 문서는 PutRows의 쓰기 경로를 다섯 단계로 설명합니다.

1. 생산자가 행을 담은 PutRows 요청을 보냅니다.
2. PutRows가 모든 행을 테이블의 현재 Iceberg 스키마와 대조합니다. 한 행이라도 맞지 않으면 요청 전체를 거부합니다.
3. 받아들인 행을 내구성 있게 저장합니다.
4. 모든 생산자의 행을 모아 Parquet 파일로 씁니다.
5. 파일을 테이블에 커밋하며, 이때부터 행이 조회됩니다.

성공 응답은 그 요청의 행이 모두 테이블에 커밋된다는 뜻입니다. 커밋 시점은 모인 데이터가 테이블의 목표 파일 크기에 가까워질 때와 대략 1분이 지났을 때 중 먼저 오는 쪽입니다. 목표 파일 크기는 기본 512MB이고 `PutTableMaintenanceConfiguration`으로 64MB에서 512MB 사이로 정하며, 압축(compaction)도 같은 값을 씁니다. 30초마다 목표 크기만큼 데이터가 들어오는 테이블은 처음부터 목표 크기의 파일이 만들어집니다. 그보다 적게 들어오는 테이블에는 작은 파일이 커밋되고, S3 Tables 유지 관리가 나중에 이를 합칩니다.

파티션 설계도 처리량에 영향을 줍니다. 문서에 따르면 파티션마다 별도 파일에 쓰이므로 행이 걸친 파티션이 많을수록 처리량은 줄고 파일은 작아집니다. 문서는 시간 단위 대신 일 단위로 나누고, 고유 값이 많은 열로 파티션을 나누지 말라고 권합니다.

## 2. 채널과 쓰기 권한

PutRows는 행을 테이블의 채널로 보냅니다. 테이블마다 `default`라는 채널 하나만 있고, 첫 PutRows 요청이 이 채널을 만듭니다. `GetChannel`을 부르면 채널 상태와 아직 커밋되지 않은 행의 대략적인 수를 돌려줍니다.

| 상태 | 뜻 |
| --- | --- |
| `active` | 행을 받고 커밋도 정상으로 진행됨 |
| `failing` | 행은 받지만 지금은 커밋하지 못함 |
| `failed` | 채널이 멈춰 행을 받지 않음 |
| `deleting`, `deleted` | 테이블 삭제 등으로 채널이 지워지는 중이거나 지워짐 |

`failing` 상태에서 함께 오는 오류 코드가 `kms_key_disabled`처럼 KMS 문제라면 사용자가 키를 다시 켜거나 접근 권한을 되돌려야 합니다. `internal_error`는 S3 Tables가 커밋을 자동으로 다시 시도합니다.

호출하는 IAM 주체에는 `s3tables:PutTableData`, `s3tables:GetTableData`, `s3tables:GetTableMetadataLocation`, `s3tables:UpdateTableMetadataLocation` 권한이 필요하고, `GetChannel`을 쓰려면 `s3tables:GetChannel`도 있어야 합니다. SSE-KMS로 암호화한 테이블이라면 PutRows 서비스 주체 `putrows.s3tables.amazonaws.com`이 테이블의 KMS 키에 대해 `kms:GenerateDataKey`와 `kms:Decrypt`를 쓸 수 있어야 합니다. AWS CLI로는 다음처럼 씁니다.

```
aws s3tables put-rows \
  --table-arn $TABLE_ARN \
  --payload-format JSON \
  --payload fileb://rows.ndjson
```

JSON 행은 배열로 감싸지 않고 한 줄에 하나씩 적으며, 응답에는 받아들인 행 수가 `acceptedRows`로 옵니다.

## 3. 쓸 수 없는 테이블과 막히는 작업

문서에 정리된 제한 가운데 테이블 설계에 영향을 주는 항목은 다음과 같습니다.

- 행 추가만 지원합니다. 수정과 삭제는 Athena나 Spark 같은 Iceberg 엔진으로 합니다.
- Iceberg 형식 버전 1 테이블과 Iceberg 테이블 암호화를 쓰는 테이블에는 쓸 수 없습니다.
- 스키마가 정의되지 않은 테이블로 보낸 요청은 실패합니다.
- Avro는 쓰기 스키마를 포함한 OCF만 받고, Confluent 와이어 형식이나 별도 스키마 레지스트리에 기대는 레코드는 받지 않습니다.
- 테이블 메타데이터 파일은 45MB까지 지원하며, 문서는 스냅샷 관리를 켜고 매니페스트를 주기적으로 다시 쓰라고 권합니다.

커밋되지 않은 행이 남아 있는 동안 S3 Tables는 그 테이블의 스키마 변경을 막습니다. Iceberg REST 엔드포인트를 거친 다른 작성자의 커밋과 테이블 형식 업그레이드도 이때는 막힙니다. 문서가 안내하는 스키마 변경 순서는 생산자를 멈추고, 남은 행이 커밋되기를 기다린 뒤, 스키마를 바꾸고 생산자를 새 스키마에 맞춰 다시 켜는 것입니다. 새 열은 선택 열로 추가하거나 쓰기 기본값을 줘야 하며, 그렇지 않으면 그 열이 없는 행이 거부됩니다.

## 4. 오류와 재시도, 사용 가능한 리전

PutRows 오류는 다시 보내도 되는 것과 고쳐서 보내야 하는 것으로 나뉩니다. 400 계열의 `ValidationException`과 `SchemaValidationException`은 요청이나 행을 고친 뒤 다시 보내야 합니다. 409, 429, 500, 503은 재시도 대상이고, AWS SDK는 이 가운데 429, 500, 503을 표준 설정으로 자동 재시도합니다. 409 `InvalidStateException`은 애플리케이션이 직접 다시 보내야 합니다.

수집 상태는 CloudWatch 지표로 살펴보며, 테이블 버킷의 요청 지표를 따로 켜지 않아도 PutRows가 쓰는 모든 테이블에 지표가 나옵니다. 요청 기록은 CloudTrail 데이터 이벤트와 서버 액세스 로그에 남습니다. 문서에 실린 사용 가능한 리전은 서울과 도쿄를 포함해 20곳이며, 조회는 Athena, Redshift, Apache Spark, DuckDB 같은 Iceberg 호환 엔진으로 합니다.

## 참고 자료

- [AWS What's New, "Amazon S3 Tables now support writing rows directly into Apache Iceberg tables at up to 80% lower cost" (2026-11-29)](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-tables-direct-streaming-ingestion/)
- [Amazon S3 사용 설명서, Directly ingest data into S3 Tables using PutRows](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-putrows.html)
- [Amazon S3 사용 설명서, How PutRows works](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-putrows-how-it-works.html)
- [Amazon S3 사용 설명서, Setting up PutRows](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-putrows-setting-up.html)
- [Amazon S3 사용 설명서, Writing rows with PutRows](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-putrows-writing.html)
- [Amazon S3 사용 설명서, Best practices, monitoring, and troubleshooting PutRows](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-putrows-monitoring.html)
