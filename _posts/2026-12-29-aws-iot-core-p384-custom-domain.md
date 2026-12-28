---
title: "AWS IoT Core 사용자 지정 도메인, ECDSA P-384 서버 인증서 지원"
date: 2026-12-29 06:00:00 +0900
description: "AWS IoT Core가 2026년 12월 28일부터 사용자 지정 도메인에 ECDSA P-384 서버 인증서를 받습니다. 지원 키 알고리즘의 변화, ACM에서 P-384 인증서를 받아 도메인 구성에 연결하는 과정, 장치 쪽에서 확인할 점을 정리합니다."
tags: [AWS, AWS IoT Core, 보안]
ai_assisted: true
---

AWS는 2026년 12월 28일 AWS IoT Core의 사용자 지정 도메인이 ECDSA P-384 키를 쓰는 서버 인증서를 지원한다고 발표했습니다. 사용자 지정 도메인은 장치가 AWS 기본 엔드포인트 대신 회사 소유의 도메인 이름으로 IoT Core에 접속하게 하는 기능입니다. 지금까지 이 도메인에 걸 수 있던 서버 인증서는 RSA 2048과 ECDSA P-256 두 종류였고, 이번에 한 단계 강한 P-384가 더해졌습니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 사용자 지정 도메인의 서버 인증서 키로 RSA 2048, ECDSA P-256에 이어 ECDSA P-384를 쓸 수 있습니다.
- AWS에 따르면 보안 강도는 RSA 2048이 112비트, P-256이 128비트, P-384가 192비트입니다.
- AWS Certificate Manager(ACM)에서 `EC_secp384r1` 키로 인증서를 받아 도메인 구성에 연결합니다.
- 바꾸기 전에 장치의 TLS 라이브러리가 P-384를 지원하는지 확인해야 합니다.
- IoT Core를 제공하는 모든 AWS 리전에서 쓸 수 있고, 추가 요금은 없습니다.
</div>

{% include why.html q="P-384 인증서는 P-256보다 무엇이 더 강할까?" a="ACM 문서가 NIST 자료를 옮겨 실은 표에 따르면 **ECDSA 384비트 키는 192비트 보안 강도**에 해당하며, 같은 강도를 RSA로 얻으려면 7680비트 키가 필요합니다. 보안 강도 128비트는 키를 알아내는 데 최대 2<sup>128</sup>번의 추측이 필요하다는 뜻입니다. AWS는 이번 발표에서 P-384를 요구하는 보안·규정 준수 기준을 맞추는 데 도움이 된다고 밝혔습니다." %}

## 1. 사용자 지정 도메인에서 달라진 점

AWS IoT Core 개발자 안내서는 사용자 지정 도메인의 서버 인증서에 몇 가지 요구 사항을 둡니다. 현재 문서에 적힌 조건은 다음과 같습니다.

| 항목 | 요구 사항 |
| --- | --- |
| 키 알고리즘 | RSA 2048(`RSA_2048`), ECDSA 256(`EC_prime256v1`), ECDSA 384(`EC_secp384r1`) |
| 확장 키 용도 | 리프 인증서에 `serverAuth`가 있어야 함 |
| 체인 깊이 | 최대 5개 인증서 |
| 체인 크기 | 최대 16KB |

이번 발표로 표의 첫 줄에 `EC_secp384r1`이 들어갔습니다. 나머지 조건은 그대로이며, ACM에서 직접 요청한 인증서에는 `serverAuth` 확장이 자동으로 붙습니다. 인증서 종류는 세 가지 경로로 준비할 수 있습니다.

- ACM이 발급하는 공개 인증서
- 공개 CA가 서명해 ACM으로 가져온 외부 인증서
- 사설 CA가 서명한 외부 인증서. 이 경우 도메인 소유를 증명할 검증용 공개 인증서를 ACM에서 따로 받아야 합니다.

## 2. ACM에서 P-384 인증서 받기

ACM의 `RequestCertificate` API는 `KeyAlgorithm` 매개변수로 키 종류를 고릅니다. 기본값은 `RSA_2048`이고, 새 인증서를 요청할 때 고를 수 있는 값은 `RSA_2048`, `EC_prime256v1`, `EC_secp384r1` 세 가지입니다. `RSA_3072`, `EC_secp521r1` 같은 나머지 값은 가져온 인증서에만 쓰입니다.

```bash
aws acm request-certificate \
    --domain-name iot.example.com \
    --validation-method DNS \
    --key-algorithm EC_secp384r1
```

ACM 문서에 따르면 공개 인증서는 도메인 검증(DV) 인증서이고 DNS 검증을 권장합니다. 발급받은 인증서의 ARN은 IoT Core 도메인 구성을 만들 때 그대로 씁니다.

## 3. 도메인 구성에 연결하고 DNS 잇기

도메인 구성은 `CreateDomainConfiguration` API로 만듭니다. 서버 인증서는 `serverCertificateArns`에 넣으며, IoT Core는 현재 서버 인증서를 하나만 받습니다. ACM이 발급했거나 공개 CA가 서명한 인증서라면 `validationCertificateArn`은 생략할 수 있습니다.

```bash
aws iot create-domain-configuration \
    --domain-configuration-name "my-p384-domain" \
    --service-type "DATA" \
    --domain-name "iot.example.com" \
    --server-certificate-arns <P-384 인증서 ARN>
```

도메인 구성을 만든 뒤 IoT Core가 새 서버 인증서를 내보내기까지 최대 60분이 걸릴 수 있습니다. 그다음 `aws iot describe-endpoint --endpoint-type iot:Data-ATS`로 얻은 엔드포인트를 가리키는 `CNAME` 레코드를 사용자 지정 도메인에 만듭니다. 적용 여부는 `DescribeDomainConfiguration`이나 콘솔의 서버 인증서 상태로 확인하고, 실제로 내보내는 인증서는 다음 명령으로 볼 수 있습니다.

```bash
openssl s_client -connect iot.example.com:8883 -showcerts -servername iot.example.com
```

인증서가 유효하지 않으면 IoT Core는 마지막으로 유효했던 인증서를 계속 내보냅니다. 같은 ARN의 인증서를 ACM에서 교체하면 IoT Core가 이를 자동으로 다시 적용합니다.

## 4. 장치 쪽에서 확인할 점

AWS는 P-384로 바꾸기 전에 장치의 TLS 라이브러리가 P-384를 지원하는지 먼저 확인하라고 안내합니다. ACM 문서도 ECDSA 키가 같은 강도의 RSA 키보다 작고 계산이 효율적이지만, 모든 네트워크 클라이언트가 ECDSA를 지원하지는 않는다고 적고 있습니다.

연결 방식에서도 지켜야 할 조건이 있습니다.

- **SNI 필수**: 사용자 지정 도메인을 쓰려면 장치가 TLS 연결 때 SNI 확장을 보내고, 도메인 구성의 도메인 이름과 똑같은 서버 이름을 넘겨야 합니다.
- **보안 정책**: 도메인 구성의 TLS 보안 정책은 새로 만들면 `IoTSecurityPolicy_TLS13_1_2_2022_10`이 기본값입니다(AWS GovCloud (US) 제외). 전송 보안 문서의 표에서 `ECDHE-ECDSA`로 시작하는 TLS 1.2 암호 모음은 TLS 1.2를 허용하는 정책에 들어 있고, TLS 1.3만 허용하는 `IoTSecurityPolicy_TLS13_1_3_2022_10`에는 TLS 1.3 암호 모음만 있습니다.
- **와일드카드 인증서**: `*.iot.example.com` 같은 인증서 하나로 여러 FQDN을 덮을 수 있지만, FQDN마다 도메인 구성은 따로 만들어야 합니다.

## 참고 자료

- [AWS What's New, "AWS IoT Core now supports P-384 server certificates for custom domains" (2026-12-28)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iot-core-p384-custom-domain/)
- [AWS IoT Core 개발자 안내서, Creating and configuring customer managed domains](https://docs.aws.amazon.com/iot/latest/developerguide/iot-custom-endpoints-configurable-custom.html)
- [AWS IoT Core 개발자 안내서, Configuring TLS settings in domain configurations](https://docs.aws.amazon.com/iot/latest/developerguide/iot-endpoints-tls-config.html)
- [AWS IoT Core 개발자 안내서, Transport security in AWS IoT Core](https://docs.aws.amazon.com/iot/latest/developerguide/transport-security.html)
- [ACM 사용자 안내서, Public certificate characteristics and limitations](https://docs.aws.amazon.com/acm/latest/userguide/acm-certificate-characteristics.html)
- [ACM API 참조, RequestCertificate](https://docs.aws.amazon.com/acm/latest/APIReference/API_RequestCertificate.html)
