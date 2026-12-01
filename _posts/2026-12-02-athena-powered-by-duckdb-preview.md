---
title: "Amazon Athena, DuckDB 엔진으로 쿼리를 돌리는 프리뷰 공개"
date: 2026-12-02 06:00:00 +0900
description: "AWS가 서버리스 쿼리 서비스 Amazon Athena에서 오픈소스 분석 데이터베이스 DuckDB로 SQL을 실행하는 기능을 프리뷰로 내놓았습니다. 엔진을 고르는 방법과 쿼리가 여러 작업자로 나뉘는 조건, 로컬 DuckDB 확장, 기존 엔진과 달라지는 점을 정리합니다."
tags: [AWS, Athena, DuckDB, Iceberg, 데이터엔지니어링]
ai_assisted: true
---

AWS는 2026년 12월 1일, Amazon Athena에서 오픈소스 분석 데이터베이스 DuckDB로 쿼리를 실행하는 "Amazon Athena, powered by DuckDB"를 프리뷰로 공개했습니다. AWS에 따르면 큰 데이터에서 쿼리가 Athena 엔진 버전 3보다 최대 2배 빠르게 돌고 비용은 최대 50% 줄어듭니다. Trino 문법을 쓰는 엔진 버전 3과 SQL 문법이 다른 엔진이 하나 더 생긴 것이라, 엔진을 고르는 방법과 달라지는 점을 정리합니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 워크그룹의 엔진 버전을 `DuckDB`로 정하거나, 쿼리 하나만 DuckDB로 돌리도록 엔진을 바꿔 실행합니다.
- 쿼리 하나를 여러 작업자(worker)에 나눠 돌려, 수십 TB 데이터에서도 몇 초 만에 결과를 돌려준다고 AWS는 밝힙니다.
- 결과를 Apache Arrow로 받는 `GetQueryResultStream` API와 ADBC 드라이버, 로컬 DuckDB에서 Athena를 부르는 오픈소스 확장이 함께 나왔습니다.
- Apache Iceberg v3 테이블을 읽을 수 있습니다. 프리뷰 리전은 미국 세 곳과 아일랜드, 도쿄이며 서울은 없습니다.
</div>

{% include why.html q="DuckDB는 어떻게 분석 쿼리를 빠르게 처리할까?" a="Athena 문서에 따르면 DuckDB는 데이터를 열 단위로 다루는 컬럼형 저장 방식과, 값을 한 줄씩이 아니라 묶음 단위로 계산하는 벡터화 실행을 씁니다. 이 두 방식 덕분에 분석 쿼리에서 자주 나오는 스캔, 조인, 집계를 효율적으로 처리합니다. AWS는 AI 에이전트가 질문 하나에 답하기 전에 탐색용 쿼리를 여러 번 던지는 경우가 많아, 이런 쿼리가 빠르고 싸지면 에이전트도 답에 더 빨리 다다른다고 설명합니다." %}

## 1. 엔진을 고르는 두 가지 방법

DuckDB 엔진은 워크그룹 단위로 고릅니다. 콘솔에서 워크그룹을 만들 때 엔진 버전을 **DuckDB**로 고르거나, AWS CLI에서 `EngineVersion.SelectedEngineVersion`을 `DuckDB`로 지정합니다.

```bash
aws athena create-work-group \
  --name my-duckdb-workgroup \
  --configuration '{ "EngineVersion": { "SelectedEngineVersion": "DuckDB" } }' \
  --region us-east-1
```

엔진 버전을 지정하지 않고 만든 워크그룹은 자동 엔진 선택을 쓰는데, 문서는 자동 선택이 DuckDB를 고르지 않는다고 밝힙니다. 새 DuckDB 워크그룹은 기본으로 관리형 쿼리 결과(managed query results)에 결과를 저장하므로 결과를 담을 S3 위치를 따로 정하지 않아도 됩니다. 계정에서 처음 DuckDB 워크그룹을 만들 때는 서비스 연결 역할 `AWSServiceRoleForAmazonAthena`가 생기므로 `iam:CreateServiceLinkedRole` 권한이 필요합니다.

워크그룹을 통째로 옮기기 전에 쿼리 하나만 시험해 볼 수도 있습니다. 엔진 버전 3 워크그룹에서 `start-query-execution`에 `--engine-version DuckDB`를 붙이면 그 쿼리만 DuckDB에서 돕니다. 이 옵션은 2026년 12월 1일 이후 나온 AWS CLI와 SDK에만 있습니다. 워크그룹에 Override client-side settings가 켜져 있거나, IAM Identity Center를 쓰거나, 용량 예약(Capacity Reservation)에 묶여 있으면 엔진을 바꿀 수 없습니다.

Athena는 두 엔진 사이에서 SQL을 번역하지 않습니다. DuckDB로 보내는 쿼리는 DuckDB 문법으로 써야 합니다. 문서의 예를 보면 엔진 버전 3의 `date_format`, `approx_distinct`는 DuckDB에서 `strftime`, `approx_count_distinct`로 바꿔야 하고, `UNLOAD`는 `COPY ... TO`로 대신합니다. 이 작업을 돕도록 AWS는 마이그레이션 에이전트를 함께 내놓았습니다. 마이그레이션 에이전트는 워크그룹의 최근 쿼리를 최대 50,000개까지 읽어 호환성을 평가하고, 쿼리를 DuckDB 문법으로 고쳐 쓴 뒤, DuckDB에서 실행해 결과의 행 수와 스키마를 원래 쿼리와 비교합니다.

## 2. 쿼리가 여러 작업자로 나뉘는 조건

Athena 문서에 따르면 DuckDB는 쿼리를 작업자 한 대에서 돌리거나 여러 대에 나눠 돌리며, 어느 쪽이든 결과는 같습니다. 여러 작업자로 나뉠 수 있는 것은 AWS Glue 데이터 카탈로그에 등록된 Iceberg 테이블이나 Parquet로 저장된 Hive 테이블을 읽기만 하는 쿼리입니다. 자원 단위로 보면 다음과 같습니다.

| 실행 방식 | 쓰는 자원 |
| --- | --- |
| 작업자 한 대 | 최대 4 DPU. DPU 한도를 4보다 높여도 달라지지 않음 |
| 여러 작업자 | 4 DPU를 넘게 쓸 수 있고, 작업자가 하나 늘 때마다 4 DPU씩 추가 |

여러 작업자로 나누려면 `max-dpu-count`가 8 DPU 이상이거나 설정되어 있지 않아야 합니다. 반대로 다음 쿼리는 늘 작업자 한 대에서 돕니다.

- `SELECT`가 아닌 문장: `CREATE TABLE AS SELECT`, `INSERT`, `UPDATE`, `DELETE`, `COPY ... TO`, DDL 등
- `read_parquet`, `read_csv`, `FROM 's3://...'`처럼 S3 경로로 파일을 직접 읽는 쿼리
- 뷰를 읽거나, CSV·JSON·Avro로 저장된 Hive 테이블을 읽는 쿼리
- `ASOF JOIN`, `UNPIVOT`, `WITH RECURSIVE` 같은 일부 문법을 쓰는 쿼리

## 3. 노트북의 DuckDB에서 Athena 부르기

함께 나온 Athena 확장은 로컬 DuckDB 세션에 Athena 워크그룹을 카탈로그로 붙여 줍니다. AWS는 데이터 엔지니어가 노트북에서 변환 쿼리를 만들어 보고, 데이터가 커지면 같은 쿼리를 Athena에서 돌리는 쓰임새를 예로 듭니다. 문서 기준으로 DuckDB 2.0.1 클라이언트가 필요하고, 지원 플랫폼은 x86-64와 ARM64 Linux, Apple silicon macOS, x86-64 Windows입니다. Linux는 glibc 2.34 이상이어야 해서 Amazon Linux 2에서는 쓸 수 없습니다.

```sql
CREATE EXTENSION REPOSITORY aws.amazon.com;
INSTALL athena FROM aws.amazon.com;

ATTACH 'athena://us-west-2' AS ath_db
    (TYPE athena, WorkGroup 'my-duckdb-workgroup',
     Database 'my_database', Secret 'athena_creds');
SELECT * FROM ath_db.my_table LIMIT 10;
```

확장을 붙이면 Athena에서 돌릴 수 있는 부분은 Athena 컴퓨팅에서 실행되고, 로컬 데이터와의 조인 같은 작업은 내 컴퓨터의 DuckDB에 남습니다. `Catalog` 옵션에 `s3tablescatalog/버킷 이름`을 주면 S3 Tables의 테이블 버킷도 붙일 수 있습니다. 문서는 원격 필터 없이 테이블을 읽으면 테이블 전체가 내려올 수 있다고 주의를 줍니다.

결과를 받는 방식도 늘었습니다. 새 `GetQueryResultStream` API는 결과 전체를 열마다 원래 자료형을 유지한 Apache Arrow IPC 스트림 하나로 돌려줍니다. 이 API는 관리형 쿼리 결과를 쓰는 워크그룹에서만 됩니다. 기존 `GetQueryResults`는 지금처럼 모든 값을 문자열로 돌려줍니다. JDBC와 ODBC 드라이버로 DuckDB 결과를 읽으려면 4.0.0 이상이 필요합니다.

## 4. 프리뷰에서 아직 안 되는 것

엔진 버전 3에 맞춰 둔 애플리케이션은 결과 형식부터 달라집니다. 열 자료형 이름이 `varchar` 같은 Trino 이름이 아니라 `VARCHAR` 같은 DuckDB 이름으로 오고, 이름 없는 열은 `_col0` 대신 `(1 + 1)`처럼 식 그대로 이름이 붙습니다. `SHOW`, `DESCRIBE`, `EXPLAIN`은 일반 텍스트가 아니라 머리글 행이 있는 표 형태로 결과를 돌려줍니다.

문서가 밝힌 프리뷰의 주요 제약은 다음과 같습니다.

- AWS Lake Formation에 S3 위치가 등록된 테이블은 어떤 문장이든 실패합니다.
- DynamoDB, PostgreSQL 같은 외부 데이터 소스에 대한 연합 쿼리, 다른 계정의 카탈로그를 쓸 수 없습니다.
- Delta Lake, Apache Hudi, ORC 테이블과 구체화된 뷰, `OPTIMIZE`, `VACUUM`, `MSCK REPAIR TABLE`을 지원하지 않습니다.
- Iceberg는 브랜치·태그 읽기, 증분 읽기, v1 테이블 쓰기, 압축 같은 유지 관리 프로시저를 지원하지 않습니다.
- 쿼리당 스캔량 한도 `BytesScannedCutoffPerQuery`는 받아들이지만 적용하지 않습니다. 문서는 DPU 한도와 CloudWatch 경보로 쿼리 규모를 제한하라고 안내합니다.
- `StartQueryExecution`은 SQL이 잘못되어도 성공 응답을 돌려주므로, `GetQueryExecution`으로 쿼리 상태를 확인해야 합니다.

두 엔진은 같은 Glue 데이터 카탈로그를 쓰므로 같은 테이블이 양쪽에 보입니다. 문서는 DuckDB에서 안 되는 문장은 엔진 버전 3 워크그룹에서 실행하라고 안내합니다. 프리뷰는 미국 동부(버지니아 북부, 오하이오), 미국 서부(오리건), 유럽(아일랜드), 아시아 태평양(도쿄) 리전에서 쓸 수 있습니다.

## 참고 자료

- [AWS What's New, "Amazon Athena powered by DuckDB, now available in preview" (2026-12-01)](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb)
- [Amazon Athena 사용 설명서, Use Amazon Athena, powered by DuckDB](https://docs.aws.amazon.com/athena/latest/ug/use-duckdb.html)
- [Amazon Athena 사용 설명서, Regions and availability](https://docs.aws.amazon.com/athena/latest/ug/duckdb-availability.html)
- [Amazon Athena 사용 설명서, Workgroups and query controls](https://docs.aws.amazon.com/athena/latest/ug/duckdb-workgroups.html)
- [Amazon Athena 사용 설명서, Override the engine for a single query](https://docs.aws.amazon.com/athena/latest/ug/duckdb-engine-override.html)
- [Amazon Athena 사용 설명서, Query execution](https://docs.aws.amazon.com/athena/latest/ug/duckdb-query-execution.html)
- [Amazon Athena 사용 설명서, Install the extension](https://docs.aws.amazon.com/athena/latest/ug/connect-with-duckdb-extension-download-and-install.html)
- [Amazon Athena 사용 설명서, Connect to Athena with ATTACH](https://docs.aws.amazon.com/athena/latest/ug/connect-with-duckdb-extension-attach.html)
- [Amazon Athena 사용 설명서, Read query results](https://docs.aws.amazon.com/athena/latest/ug/duckdb-query-results-read.html)
- [Amazon Athena 사용 설명서, Differences from Athena engine version 3 for query results](https://docs.aws.amazon.com/athena/latest/ug/duckdb-query-results-differences.html)
- [Amazon Athena 사용 설명서, SQL differences from Athena v3](https://docs.aws.amazon.com/athena/latest/ug/duckdb-functions-and-schemas.html)
- [Amazon Athena 사용 설명서, Migrate from Athena engine version 3 to DuckDB](https://docs.aws.amazon.com/athena/latest/ug/duckdb-migration-agent.html)
- [Amazon Athena 사용 설명서, Considerations and limitations](https://docs.aws.amazon.com/athena/latest/ug/duckdb-considerations-limitations.html)
