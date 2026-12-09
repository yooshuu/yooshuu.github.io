---
title: "BigQuery 연속 쿼리, 실시간 스트림에 기준 테이블을 붙이는 스트림-테이블 조인 프리뷰"
date: 2026-12-10 06:00:00 +0900
description: "Google Cloud가 BigQuery 연속 쿼리에 SNAPSHOT 함수 기반의 스트림-테이블 조인과 여러 TUMBLE 집계를 하나로 묶는 UNION ALL을 프리뷰로 추가했습니다. 동작 방식과 문법, 제약을 정리합니다."
tags: [Google Cloud, BigQuery, 데이터엔지니어링]
ai_assisted: true
---

Google Cloud는 2026년 12월 9일 BigQuery 릴리스 노트에서 연속 쿼리(continuous query)에 스트림-테이블 조인을 프리뷰로 추가했다고 밝혔습니다. 실시간으로 들어오는 이벤트에 사용자 프로필이나 상품 정보 같은 기준 테이블을 붙여, 보강된 결과를 바로 테이블에 쓸 수 있게 된 것입니다. 같은 날 여러 `TUMBLE` 집계 결과를 `UNION ALL`로 한 쿼리 안에서 합치는 기능도 프리뷰로 함께 나왔습니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 연속 쿼리에서 스트림과 천천히 바뀌는 기준 테이블(dimension table)을 조인할 수 있으며, 상태는 프리뷰입니다.
- 기준 테이블은 새 테이블 값 함수 `SNAPSHOT`으로 감싸고, `max_staleness`로 스냅샷의 최대 허용 나이를 정합니다. 최솟값은 5분입니다.
- 지원 조인은 `INNER JOIN`과 `LEFT OUTER JOIN`이며, 스트림은 반드시 왼쪽에 둡니다.
- 서로 다른 그룹 키나 집계 함수를 쓰는 여러 `TUMBLE` 집계 결과를 `UNION ALL`로 합칠 수 있으며, 이 기능도 프리뷰입니다.
- 같은 날 BigQuery에는 형식 보존 암호화(FPE) 함수와 비트 집계 함수의 `BYTES` 지원이 정식(GA)으로 추가되었습니다.
</div>

{% include why.html q="실시간 이벤트에 자주 바뀌지 않는 정보를 붙이는 일은 왜 까다로울까?" a="이벤트는 끊임없이 들어오는데, 붙여야 할 기준 정보도 가끔씩 바뀌기 때문입니다. Google Cloud 릴리스 노트는 이번 기능 덕분에 **조회용 캐시를 따로 만들거나, 기준 데이터가 바뀔 때마다 쿼리를 다시 시작하지 않아도 된다**고 설명합니다. BigQuery가 기준 테이블의 스냅샷을 잡아 두고 뒤에서 알아서 새로 고치므로, 사용자는 데이터가 얼마나 오래되어도 괜찮은지만 정하면 됩니다." %}

## 1. 연속 쿼리와 두 가지 조인

BigQuery 문서에 따르면 연속 쿼리는 BigQuery에 들어오는 데이터를 실시간으로 분석하도록 계속 실행되는 SQL 문입니다. 결과는 BigQuery 테이블과 Iceberg 관리형 테이블에 `INSERT`로 쓰거나, `EXPORT DATA`로 Pub/Sub, Bigtable, Spanner에 내보냅니다. 조인과 집계, 창(window) 처리, `UNION ALL`은 연속 쿼리 안에서 상태를 저장하는 연산으로 분류되며, 모두 프리뷰 단계입니다.

조인은 이제 두 종류가 됩니다.

| 구분 | 스트림-스트림 조인 | 스트림-테이블 조인 (12월 9일 추가) |
| --- | --- | --- |
| 양쪽 입력 | `APPENDS`로 읽는 스트림 두 개 이상 | 스트림 하나와 `SNAPSHOT`으로 감싼 기준 테이블 |
| 시간 조건 | `_CHANGE_TIMESTAMP`로 구간을 제한하는 조건이 반드시 필요 | 시간 구간 조건이 필요 없음 |
| 지원 조인 | `INNER`, `LEFT`, `RIGHT`, `FULL OUTER` | `INNER`, `LEFT OUTER` |
| 주요 용도 | 두 이벤트 흐름의 상관관계 찾기 | 이벤트에 프로필, 상품 같은 속성 붙이기 |

스트림-스트림 조인은 상대편 이벤트를 얼마나 기다릴지 시간 구간으로 정해야 하고, 구간이 길수록 저장할 상태가 늘어 슬롯 사용량과 비용이 커집니다. 스트림-테이블 조인은 이 시간 조건 없이 처리 시점의 기준 테이블과 맞춰 봅니다.

## 2. SNAPSHOT 함수와 스냅샷 갱신 방식

스트림-테이블 조인의 핵심은 기준 테이블에 씌우는 `SNAPSHOT` 테이블 값 함수입니다. 출력은 입력 테이블과 같은 열과 데이터 형식을 가집니다.

```sql
INSERT INTO mydataset.enriched_events
SELECT e.event_id, e.user_id, p.country, p.plan
FROM APPENDS(TABLE mydataset.events,
             CURRENT_TIMESTAMP() - INTERVAL 10 MINUTE) AS e
LEFT OUTER JOIN SNAPSHOT(TABLE mydataset.user_profiles,
                         max_staleness => INTERVAL 1 HOUR) AS p
ON e.user_id = p.user_id;
```

위 예시는 문서의 첫 번째 예제와 같은 구조를 줄여 옮긴 것입니다. `LEFT OUTER JOIN`이므로 기준 테이블에 짝이 없는 이벤트도 결과에 남고, 프로필 열만 `NULL`이 됩니다.

BigQuery 문서가 설명하는 갱신 흐름은 다음과 같습니다.

1. 쿼리가 시작되면 BigQuery가 기준 테이블의 첫 스냅샷을 잡습니다.
2. 각 이벤트는 그 시점의 스냅샷과 바로 맞춰 봅니다.
3. BigQuery는 기준 테이블을 주기적으로 확인하고 백그라운드에서 스냅샷을 새로 고칩니다. 테이블이 바뀌지 않았으면 다시 읽지 않습니다.
4. 갱신이 늦어져 스냅샷이 `max_staleness` 한도에 닿으면, 새 스냅샷이 준비될 때까지 들어오는 이벤트를 잠시 버퍼에 쌓습니다.

기준 테이블이 바뀌어도 이미 조인된 결과는 고쳐지지 않습니다. 변경 내용은 다음 갱신 이후에 처리되는 이벤트에만 반영됩니다.

## 3. 쓸 수 있는 형태와 제약

`SNAPSHOT`에 넣을 수 있는 대상은 BigQuery 기본 테이블과 Apache Iceberg 관리형 테이블입니다. 뷰, 구체화된 뷰, 하위 쿼리, Pub/Sub 외부 테이블은 받지 않습니다. `max_staleness`는 5분 이상인 상수 `INTERVAL`이어야 하며 연, 월, 나노초 단위는 쓸 수 없습니다.

조인을 짤 때는 아래 규칙을 지켜야 합니다.

- 스트림은 왼쪽, `SNAPSHOT` 테이블은 오른쪽에 둡니다. `RIGHT OUTER JOIN`과 `FULL OUTER JOIN`은 지원하지 않습니다.
- 스냅샷 쪽에는 `WHERE`, `SELECT`, `UNNEST`, `EXISTS`와 `NOT EXISTS` 하위 쿼리를 쓸 수 있습니다. 집계나 스냅샷 안에서 기준 테이블끼리 조인하는 것은 허용되지 않습니다.
- 기준 테이블이 여러 개라면 `SNAPSHOT` 조인을 차례로 이어 붙입니다. 문서의 두 번째 예제는 주문 스트림에 활성 상품 스냅샷과 매장 스냅샷을 순서대로 조인합니다.
- `SNAPSHOT`은 연속 쿼리에서만 동작하며, 일반 쿼리에서 쓰면 오류가 납니다.
- 쿼리가 참조하는 열을 지우는 등 기준 테이블 스키마를 호환되지 않게 바꾸면 연속 쿼리가 취소됩니다.
- 변경 데이터 캡처(CDC) 테이블과 조인하면, 백그라운드 작업이 아직 반영하지 않은 최근 행 변경은 결과에 들어가지 않습니다.

문서는 워터마크가 주기적으로 밀린다면 `max_staleness`를 늘리거나, 스냅샷 입력을 줄이거나, 슬롯을 늘리라고 안내합니다.

## 4. 함께 나온 UNION ALL과 TUMBLE 집계

`TUMBLE`은 각 행을 BigQuery 커밋 시각(`_CHANGE_TIMESTAMP`) 기준의 겹치지 않는 고정 구간에 넣는 창 집계 함수입니다. 구간 크기는 최대 24시간이며, 결과는 구간이 닫힌 뒤에 나옵니다. 12월 9일부터는 한 연속 쿼리 안에서 여러 `TUMBLE` 집계 결과를 `UNION ALL`로 합칠 수 있고, 그룹 키나 집계 함수가 서로 달라도 됩니다.

문서의 예제는 서비스 경보 테이블 하나에 두 갈래의 결과를 함께 씁니다.

| 갈래 | 입력 | 1분 구간 집계 |
| --- | --- | --- |
| `ERROR_SPIKE` | `ERROR` 등급 애플리케이션 로그 | 서비스별 건수, 100건 초과만 남김 |
| `HIGH_LATENCY` | 지연 시간 2,000ms 초과 요청 추적 | 엔드포인트별 고유 요청 ID 수 |

두 갈래의 출력 열이 같으므로 하나의 테이블로 합쳐집니다. 스트림-테이블 조인 문서의 세 번째 예제처럼, 광고 클릭 스트림을 캠페인 스냅샷과 조인한 뒤 5분 `TUMBLE` 구간으로 캠페인별 클릭 수와 고유 사용자 수를 내는 식으로 조인과 창 집계를 함께 쓸 수도 있습니다.

## 참고 자료

- [BigQuery release notes, December 09, 2026](https://docs.cloud.google.com/bigquery/docs/release-notes)
- [BigQuery 문서, Stream-to-table joins in continuous queries](https://docs.cloud.google.com/bigquery/docs/continuous-query-stream-to-table-joins)
- [BigQuery 문서, Introduction to continuous queries](https://docs.cloud.google.com/bigquery/docs/continuous-queries-introduction)
- [BigQuery 문서, Stream-to-stream joins in continuous queries](https://docs.cloud.google.com/bigquery/docs/continuous-query-joins)
- [BigQuery 문서, Windowed aggregations](https://docs.cloud.google.com/bigquery/docs/window-aggregations)
