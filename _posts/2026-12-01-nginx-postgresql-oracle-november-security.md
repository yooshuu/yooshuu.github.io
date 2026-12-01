---
title: "nginx, PostgreSQL, Oracle 11월 보안 업데이트 정리"
date: 2026-12-01 12:00:00 +0900
description: "2026년 11월 nginx는 11건, PostgreSQL은 52건의 취약점을 고쳤고, Oracle은 월간 보안 패치로 655개의 패치를 내놓았습니다. 제품별로 고친 버전과 눈여겨볼 취약점, 업데이트 뒤에 할 일을 정리합니다."
tags: [보안, nginx, PostgreSQL, Oracle]
ai_assisted: true
---

2026년 11월에는 웹 서버와 데이터베이스에서 보안 업데이트가 몰려 나왔습니다. PostgreSQL은 11월 12일 지원 중인 모든 버전에서 취약점 52건을 고쳤고, Oracle은 11월 17일 월간 보안 패치를 냈습니다. nginx는 11월 18일과 23일 두 번에 걸쳐 취약점 11건을 고쳤습니다. 세 제품 모두 서버 한가운데에서 돌아가는 소프트웨어라, 어떤 버전으로 올려야 하는지 제품별로 정리합니다.

<div class="summary" markdown="1">
**한눈에 보기**

- nginx: 1.30.8(stable)과 1.31.10(mainline)이 11월 기준 최신 보안 버전입니다. HTTP/2, HTTP/3, resolver, 메일 프록시 등에서 11건을 고쳤습니다.
- PostgreSQL: 18.7, 17.12, 16.16, 15.20, 14.25에서 52건을 고쳤습니다. 52건 중 38건이 CVSS 7.0 이상이고, PostgreSQL 14는 이번이 마지막 업데이트입니다.
- Oracle: 11월 월간 보안 패치에 655개의 새 패치가 들어 있습니다. Oracle Database Server에는 CVSS 9.9짜리 3건을 포함해 7건이 있습니다.
</div>

{% include why.html q="Oracle은 원래 분기마다 패치를 내는데, 11월에 나온 패치는 뭐야?" a="Oracle은 1·4·7·10월 셋째 화요일에 분기 패치(Critical Patch Update)를 냅니다. 2026년 5월부터는 그 사이의 달에도 월간 보안 패치(Critical Security Patch Update)를 냅니다. Oracle은 이 월간 패치가 급한 보안 수정만 더 작게 묶어, 적용하기 쉽고 서비스 중단을 줄이도록 만든 것이라고 설명합니다." %}

## 1. nginx: 두 번의 업데이트로 11건

nginx는 11월 18일 1.30.7(stable)과 1.31.9(mainline)를 내며 취약점 10건을 고쳤습니다. 닷새 뒤인 11월 23일에는 1.30.8과 1.31.10으로 1건을 더 고쳤습니다. nginx 보안 권고 페이지에 올라온 2026년 취약점은 이로써 37건이 되었습니다.

11월에 고친 취약점은 다음과 같습니다.

| 영역 | 취약점 | 영향받는 버전 |
| --- | --- | --- |
| TLS 1.3 | `ssl_early_data` 사용 시 CPU 과다 사용 (CVE-2026-132779) | 1.21.4 ~ 1.31.9 |
| resolver | 응답 처리 중 해제된 메모리 사용 (CVE-2026-123634) | 0.6.18 ~ 1.31.8 |
| HTTP/2 | 흐름 제어 메모리 손상 (CVE-2026-123007) | 1.9.5 ~ 1.31.8 |
| HTTP/2 | 해제된 메모리 사용 (CVE-2026-123633) | 1.19.7 ~ 1.31.8 |
| HTTP/3 | 해제된 메모리 사용 (CVE-2026-121810) | 1.25.0 ~ 1.31.8 |
| TLS 1.3 | 요청 본문을 읽다 무한 반복 (CVE-2026-118899) | 1.13.0 ~ 1.31.8 |
| 메일 프록시 | 해제된 메모리 사용 (CVE-2026-113425) | 0.5.33 ~ 1.31.8 |
| PROXY 프로토콜 v2 | 널 포인터 역참조 (CVE-2026-120993) | 1.31.4 ~ 1.31.8 |
| `alias`와 `try_files` | 버퍼 오버플로 (CVE-2026-125283) | 0.9.6 ~ 1.31.8 |
| stream | 클라이언트 인증서 검증 때 SNI 우회 (CVE-2026-120967) | 1.25.5 ~ 1.31.8 |
| stream `ssl_preread` | 검증 부족 (CVE-2026-123640) | 1.15.2 ~ 1.31.8 |

눈에 띄는 점은 영향 범위입니다. resolver와 `alias`·`try_files` 취약점은 10년도 더 된 0.x 버전부터 1.31.8까지 모두 해당합니다. HTTP/2, HTTP/3, TLS 1.3처럼 요즘 웹 서버가 기본으로 켜는 기능도 여럿 들어 있습니다. 1.30.x(stable)를 쓴다면 1.30.8 이상, 1.31.x(mainline)를 쓴다면 1.31.10 이상으로 올리면 11월 취약점이 모두 고쳐집니다.

## 2. PostgreSQL: 한 번에 52건, 14 버전은 지원 종료

PostgreSQL은 11월 12일 18.7, 17.12, 16.16, 15.20, 14.25를 내놓았습니다. 공식 발표에 따르면 이 업데이트는 보안 취약점 52건과 버그 140여 건을 고칩니다. 공식 보안 페이지의 표를 보면 52건 중 38건이 CVSS 7.0 이상이고, 가장 높은 점수는 8.8입니다.

8.8점을 받은 취약점 대부분은 "임의 코드 실행(executes arbitrary code)"으로 이어지는 메모리 문제입니다. 해제된 메모리를 다시 쓰거나(use-after-free) 자료형을 잘못 해석하는(type confusion) 경우로, plperl, pltcl, dblink, 논리 복제 같은 기능에 흩어져 있습니다. 이런 취약점은 대부분 데이터베이스에 로그인할 수 있는 일반 사용자 권한이 있어야 공격할 수 있습니다. 반대로 로그인 없이도 위험한 경우가 있습니다. 믿을 수 없는 백업 파일을 `pg_restore`로 복원하거나(CVE-2026-116314), `pg_dump`가 만든 tar 파일의 `restore.sql`을 실행하는 경우(CVE-2026-116330)입니다.

PostgreSQL 14는 14.25가 마지막 릴리스입니다. 앞으로는 보안 수정도 나오지 않으므로, 공식 발표는 운영 환경에서 14를 쓴다면 새 버전으로 옮길 계획을 세우라고 안내합니다.

마이너 업데이트라 데이터를 덤프했다가 다시 넣을 필요는 없고, 서버를 멈춘 뒤 실행 파일만 바꾸면 됩니다. 다만 공식 발표는 상황에 따라 업데이트 뒤에 할 일을 적어 두었습니다.

- 길이를 지정하지 않은 `bpchar` 열에 B-tree 인덱스가 있으면 다시 만듭니다. `char(n)` 열은 해당하지 않습니다.
- `pg_trgm`을 쓴다면 `gist_trgm_ops`를 쓰는 GiST 인덱스를 다시 만듭니다.
- GIN 인덱스가 손상되었다고 의심되거나 `missing chunk number` 오류가 보이면 `REINDEX`를 실행합니다.
- 증분 백업을 쓴다면 업데이트 뒤에 전체 백업을 새로 받아 기준으로 삼습니다.

## 3. Oracle: 월간 패치 655개, Database Server는 7건

Oracle은 11월 17일 월간 보안 패치를 내며 새 보안 패치 655개를 공개했습니다. 대상은 Database, MySQL, Java SE, Fusion Middleware를 포함한 여러 제품군입니다. 패치는 유효한 지원 계약이 있는 고객이 받을 수 있습니다.

Oracle Database Server에 해당하는 패치는 7건이고, 그중 3건은 인증 없이 네트워크로 공격할 수 있습니다. 점수가 가장 높은 3건은 모두 CVSS 9.9입니다.

| CVE | 구성 요소 | 필요한 권한 | 점수 |
| --- | --- | --- | --- |
| CVE-2026-114819 | Oracle Text | Create Session | 9.9 |
| CVE-2026-114848 | Oracle Text | Create Session | 9.9 |
| CVE-2026-114822 | RDBMS | Create Session | 9.9 |

세 취약점은 데이터베이스에 접속할 수 있는 권한(Create Session)만 있으면 공격할 수 있고, 영향이 다른 구성 요소로 번지는(Scope: Changed) 유형입니다. 영향받는 버전은 19.3 ~ 19.33, 21.3 ~ 21.24, 23.4.0 ~ 23.26.4 사이입니다. 같은 패치에는 MySQL 10건(3건은 인증 없이 원격 공격 가능)과 Java SE 11건(모두 인증 없이 원격 공격 가능)도 들어 있습니다.

정기 패치를 기다릴 수 없는 취약점은 따로 보안 경고(Security Alert)로 나옵니다. Oracle은 10월 21일, 24일, 25일에 보안 경고를 냈고, 이 중 CVE-2026-109618과 CVE-2026-109619는 "PHP2Shell"로 불리는 PHP의 인증 없는 원격 코드 실행 취약점입니다. Oracle은 11월 월간 패치와 함께 이 경고들의 패치도 적용하라고 안내합니다. 다음 월간 패치는 12월 15일, 다음 분기 패치는 2027년 1월 19일에 나옵니다.

## 참고 자료

- [nginx 보안 권고 목록](https://nginx.org/en/security_advisories.html)
- [nginx 공식 사이트 소식 (2026-11-18, 2026-11-23)](https://nginx.org/)
- [PostgreSQL, "PostgreSQL 18.7, 17.12, 16.16, 15.20, 14.25, and 19 RC 2 Released!" (2026-11-12)](https://www.postgresql.org/about/news/postgresql-187-1712-1616-1520-1425-and-19-rc-2-released-3442/)
- [PostgreSQL 보안 정보](https://www.postgresql.org/support/security/)
- [Oracle Critical Security Patch Update Advisory - November 2026 (2026-11-17)](https://www.oracle.com/security-alerts/cspunov2026.html)
- [Oracle Security Alert Advisory - CVE-2026-109618](https://www.oracle.com/security-alerts/alert-cve-2026-109618.html)
- [Oracle Critical Patch Updates, Security Alerts and Bulletins](https://www.oracle.com/security-alerts/)
