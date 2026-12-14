---
title: "npm, 2FA 우회 토큰으로 바로 배포하는 방식을 2027년 2월 28일에 끝낼 계획"
date: 2026-12-15 06:00:00 +0900
description: "GitHub가 2026년 12월 14일 npm에서 2단계 인증(2FA)을 건너뛰는 세분화 액세스 토큰으로 패키지를 바로 배포하는 기능을 2027년 2월 28일 종료 목표로 발표했습니다. 영향받는 토큰과 대안인 신뢰할 수 있는 게시, 단계적 게시를 정리합니다."
tags: [보안, npm, GitHub]
ai_assisted: true
---

GitHub는 2026년 12월 14일 변경 이력에서 npm이 2단계 인증(2FA)을 건너뛰는 세분화 액세스 토큰(granular access token, GAT)으로 패키지를 바로 배포하는 기능을 끝낸다고 밝혔습니다. 목표일은 2027년 2월 28일이며, 이날 2FA 우회 설정과 바로 배포 권한을 함께 가진 토큰은 모두 자동으로 만료됩니다. CI에서 토큰 하나로 `npm publish`를 돌리던 저장소라면 그 전에 배포 방식을 바꿔야 합니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 종료 대상은 2FA 우회(Bypass 2FA)가 켜져 있고 바로 배포 권한이 있는 세분화 액세스 토큰입니다.
- 목표일은 2027년 2월 28일이며, 이날 해당 토큰은 자동으로 만료될 예정입니다.
- CI에서 바로 배포하려면 OIDC 기반의 신뢰할 수 있는 게시(trusted publishing)로 옮기라고 안내합니다.
- 2FA 우회 토큰을 계속 쓰려면 단계적 게시(staged publishing)로 바꾸고, 관리자가 릴리스마다 2FA로 승인해야 합니다.
- 사람이 2FA를 거쳐 바로 배포하는 방식은 그대로 남습니다.
</div>

{% include why.html q="CI에 오래 두는 배포 토큰은 무엇이 위험할까?" a="npm의 신뢰할 수 있는 게시 문서에 따르면 오래 쓰는 토큰은 **CI 로그나 설정 파일에 실수로 노출될 수 있고**, 사람이 직접 교체하고 관리해야 합니다. 토큰이 유출되면 **취소될 때까지 계속 쓸 수 있고**, 필요보다 넓은 권한을 갖는 경우도 많습니다. 신뢰할 수 있는 게시는 이 토큰 대신 워크플로마다 새로 발급되는 짧은 수명의 서명된 자격 증명을 씁니다." %}

## 1. 무엇이 끝나고 무엇이 남는가

세분화 액세스 토큰은 npm에서 지원하는 유일한 토큰 종류입니다. npm 문서에 따르면 레거시 토큰은 2025년 11월에 제거되었습니다. 쓰기 권한이 있는 세분화 토큰에는 2FA 우회 옵션이 있고, 이 옵션은 만들 때 기본으로 꺼져 있습니다. 옵션을 켜면 계정이나 패키지에 2FA가 요구되어 있어도 토큰만으로 배포할 수 있습니다.

12월 14일 발표로 정리되는 것은 이 조합, 곧 2FA 우회와 바로 배포 권한을 함께 가진 토큰입니다. 배포 경로별로 바뀌는 점은 다음과 같습니다.

| 배포 방식 | 2027년 2월 28일 이후 |
| --- | --- |
| 2FA 우회 토큰으로 바로 배포 | 종료, 해당 토큰 자동 만료 |
| 2FA 우회 토큰으로 단계적 게시 | 계속 사용, 릴리스마다 관리자가 2FA로 승인 |
| 신뢰할 수 있는 게시(OIDC) | 계속 사용, CI에서 바로 배포 가능 |
| 사람이 2FA를 거쳐 바로 배포 | 계속 사용 |

npm 토큰 문서에는 세분화 토큰의 바로 배포 기능이 2027년 1월에 제거된다고 적혀 있습니다. 12월 14일 변경 이력은 2월 28일을 목표일로 제시합니다. 이에 앞서 2026년 8월부터 2FA 우회 토큰은 이메일과 비밀번호 변경, 토큰 관리, 관리자 추가와 삭제 같은 계정·조직 관리 작업을 할 수 없게 되었고, 이런 작업에는 대화형 2FA가 필요합니다.

## 2. CI에서 바로 배포하는 길, 신뢰할 수 있는 게시

신뢰할 수 있는 게시는 OpenID Connect(OIDC)로 CI와 npm 사이에 신뢰 관계를 맺는 방식입니다. npm 문서는 이를 OpenSSF의 신뢰할 수 있는 게시자 표준을 따르는 방식으로 소개하며, PyPI와 RubyGems도 같은 방식을 씁니다. 지원하는 CI는 다음 세 곳입니다.

- GitHub Actions의 GitHub 호스팅 러너
- GitLab.com 공유 러너의 GitLab CI/CD
- CircleCI 클라우드

자체 호스팅 러너는 아직 지원하지 않으며, 문서는 앞으로 지원할 계획이라고 밝힙니다. 필요한 버전은 npm CLI 11.5.1 이상과 Node.js 22.14.0 이상입니다. 설정은 npmjs.com의 패키지 설정에서 저장소와 워크플로 파일 이름을 등록한 뒤, GitHub Actions라면 워크플로에 `id-token: write` 권한을 주고 `npm publish`를 실행하는 순서입니다.

```yaml
permissions:
  id-token: write
```

등록 정보는 저장할 때 검증되지 않고, 대소문자까지 맞아야 합니다. 새로 등록한 설정은 2일 안에 한 번 배포에 성공하지 못하면 만료됩니다. 공개 저장소의 공개 패키지를 GitHub Actions나 GitLab CI/CD에서 OIDC로 배포하면 출처 증명(provenance)이 자동으로 만들어집니다.

## 3. 사람이 승인하는 길, 단계적 게시

단계적 게시는 패키지를 바로 공개하지 않고 대기 영역에 올린 뒤 관리자가 2FA로 승인해야 공개되는 방식입니다. npm CLI 11.15.0 이상과 Node.js 22.14.0 이상이 필요합니다.

| 명령 | 하는 일 |
| --- | --- |
| `npm stage publish` | 패키지를 대기 영역에 올립니다. 2FA가 필요 없습니다. |
| `npm stage list` | 접근할 수 있는 대기 패키지를 나열합니다. |
| `npm stage download <stage-id>` | 대기 중인 tarball을 내려받아 확인합니다. |
| `npm stage approve <stage-id>` | 2FA를 거쳐 실제 레지스트리에 공개합니다. |

npmjs.com의 **Staged Packages** 탭에서도 같은 승인을 할 수 있습니다. 일괄 승인은 버전을 최대 100개까지 묶어 2FA 한 번으로 처리하며, 문서에 따르면 아직 계정별로 차례대로 배포되는 중입니다. 단계적 게시는 신뢰할 수 있는 게시와 함께 쓸 수 있어서, CI가 OIDC로 올리고 관리자가 2FA로 승인하는 구성도 가능합니다.

## 4. 옮기는 순서

npm 문서가 권하는 이전 순서는 세 단계입니다.

1. 신뢰할 수 있는 게시자를 등록하고 실제 배포가 되는지 확인합니다.
2. 패키지의 Publishing access에서 "Require two-factor authentication and disallow tokens"를 골라 토큰 배포를 막습니다. 이 설정은 OIDC를 쓰는 신뢰할 수 있는 게시에는 영향을 주지 않습니다.
3. 더 이상 쓰지 않는 자동화 토큰을 취소합니다.

비공개 의존성을 설치하는 `npm ci`나 `npm install`에는 신뢰할 수 있는 게시를 쓸 수 없으므로, 읽기 전용 세분화 토큰을 따로 둡니다. GitHub는 단계적 게시와 신뢰할 수 있는 게시의 개선 계획, 이전을 막는 문제를 공유할 곳으로 GitHub Community의 npm 이전 로드맵 토론을 안내합니다.

## 참고 자료

- [GitHub Changelog, npm to end direct publishing with bypass-2FA tokens (2026-12-14)](https://github.blog/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/)
- [npm Docs, Trusted publishing for npm packages](https://docs.npmjs.com/trusted-publishers)
- [npm Docs, Staged publishing](https://docs.npmjs.com/staged-publishing)
- [npm Docs, About access tokens](https://docs.npmjs.com/about-access-tokens)
