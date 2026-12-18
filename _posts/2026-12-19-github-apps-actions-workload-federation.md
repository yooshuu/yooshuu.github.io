---
title: "GitHub Apps 워크로드 페더레이션 프리뷰, 개인 키 없이 Actions 워크플로의 OIDC 토큰으로 앱 인증"
date: 2026-12-19 06:00:00 +0900
description: "GitHub가 2026년 12월 18일 GitHub Apps의 워크로드 페더레이션을 퍼블릭 프리뷰로 공개했습니다. 정책에 맞는 Actions 워크플로가 개인 키 대신 OIDC 토큰으로 앱의 설치 액세스 토큰을 받는 방식과 제한 사항을 정리합니다."
tags: [GitHub, GitHub Actions, 보안]
ai_assisted: true
---

GitHub는 2026년 12월 18일 GitHub Apps가 GitHub Actions 워크플로를 자격 증명으로 신뢰하는 워크로드 페더레이션을 퍼블릭 프리뷰로 공개했습니다. 지금까지 워크플로가 GitHub App으로 인증하려면 앱의 개인 키를 Actions 시크릿에 넣어 두고 JWT를 서명해야 했습니다. 이번 기능은 정책에 맞는 워크플로가 OpenID Connect(OIDC) 토큰을 내밀어 짧게 쓰는 설치 액세스 토큰을 받도록 바꿉니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 상태는 퍼블릭 프리뷰이며, 지원하는 발급자는 GitHub Actions 하나입니다.
- 조직 소유이면서 소유 조직에만 설치할 수 있는 비공개 GitHub App이 대상입니다.
- 정책 하나는 한 저장소의 한 브랜치에 있는 워크플로 파일 하나를 신뢰하며, 앱마다 정책은 최대 10개입니다.
- 워크플로는 `actions/create-github-app-token` v3.5.0 이상에서 `private-key` 없이 `client-id`만 넘깁니다.
- 모든 워크플로를 옮긴 뒤에는 Actions 시크릿에서 개인 키를 지울 수 있습니다.
</div>

{% include why.html q="GitHub App 개인 키를 Actions 시크릿에 넣어 두는 방식은 무엇이 부담일까?" a="GitHub 문서에 따르면 개인 키를 시크릿으로 두면 그 키를 **보호하고 주기적으로 교체하는 일**을 계속 해야 합니다. 워크로드 페더레이션에서는 워크플로 실행마다 GitHub Actions가 발급하는 OIDC 토큰이 앱의 자격 증명 역할을 합니다. 이 토큰에는 저장소, 워크플로 파일, 브랜치, 이벤트 같은 실행 정보가 담기므로, 앱은 미리 정한 정책과 맞는 실행에만 토큰을 내줍니다. 저장해 둘 장기 비밀이 사라지는 셈입니다." %}

## 1. 정책으로 신뢰할 워크플로를 정합니다

조직 소유자나 앱 관리자는 앱 설정의 **Credentials** 아래 **Workload federation** 탭에서 정책을 만듭니다. GitHub 문서에 따르면 토큰은 정책의 조건을 모두 만족해야 그 정책과 맞는 것으로 판단되고, 적어도 하나의 정책과 맞아야 인증에 성공합니다. 정책에서 비교하는 항목은 OIDC 토큰의 클레임과 이어집니다.

| 정책 항목 | 비교하는 클레임 | 설명 |
| --- | --- | --- |
| 저장소 | `repository` | 신뢰할 저장소입니다. |
| 브랜치 | `ref` | 신뢰할 브랜치입니다. |
| 워크플로 파일 | `workflow_ref` | 실행을 시작한 최상위 워크플로입니다. 호출된 재사용 워크플로가 아닙니다. |
| 작업 워크플로(선택) | `job_workflow_ref` | 토큰을 요청하는 작업을 정의한 파일로, 특정 재사용 워크플로를 강제할 때 씁니다. |
| 트리거 이벤트 | `event_name` | 모든 이벤트 또는 선택한 이벤트입니다. 문서는 `push`처럼 이벤트를 골라 두라고 권합니다. |
| 추가 클레임 | `environment`, `actor` 등 | 개별 클레임이나 엔터프라이즈 사용자 지정 속성을 조건으로 더합니다. |

발급자(`iss`)의 기본값은 `https://token.actions.githubusercontent.com`입니다. 정책 하나가 워크플로 파일 하나와 브랜치 하나만 다루기 때문에, 여러 워크플로나 브랜치를 신뢰하려면 정책을 그만큼 만들어야 합니다. 재사용 워크플로를 부르는 쪽이 여럿이면 호출하는 워크플로마다 정책이 필요합니다.

## 2. 워크플로에서 토큰을 받는 방법

워크플로 쪽 변경은 크지 않습니다. 앱의 클라이언트 ID를 `APP_CLIENT_ID` 같은 변수로 저장하고, 작업에 `id-token: write` 권한을 줍니다. GitHub 문서의 예시를 줄이면 다음과 같습니다.

```yaml
jobs:
  my-job:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - id: app-token
        uses: actions/create-github-app-token@v3
        with:
          client-id: ${{ vars.APP_CLIENT_ID }}
```

`app-id` 입력은 OIDC를 지원하지 않으므로 `client-id`를 써야 하고, `private-key`는 넣지 않습니다. 실행이 정책과 맞으면 액션이 OIDC 토큰을 설치 액세스 토큰으로 바꿔 `token` 출력으로 돌려줍니다.

권한 범위는 따로 살펴야 합니다. 워크플로의 `permissions` 키는 `GITHUB_TOKEN`에만 적용되고 설치 액세스 토큰에는 영향을 주지 않습니다. 설치 액세스 토큰은 기본으로 설치에 부여된 권한을 모두 가지며, `permission-contents: read`처럼 `permission-*` 입력을 더하면 범위를 좁힐 수 있습니다. 정책이 워크플로에 더 좁은 권한을 강제하지는 못합니다.

REST API를 직접 부를 때는 `$GITHUB_SERVER_URL/login/oauth`를 audience로 OIDC 토큰을 요청하고, 이를 bearer 토큰으로 보내면서 `client_id` 쿼리 매개변수를 붙입니다. 프리뷰에서 OIDC 토큰을 받는 엔드포인트는 설치 액세스 토큰 생성, 인증된 앱 조회, 조직·저장소·사용자 설치 조회의 다섯 가지입니다. 나머지 엔드포인트는 여전히 개인 키로 서명한 JWT가 필요합니다.

## 3. 프리뷰의 제한과 보안 권장 사항

현재 프리뷰에는 다음 제한이 있습니다.

- 앱이 조직 소유이고 비공개여야 하며, 같은 조직의 워크플로만 지원합니다.
- 정책이 있는 앱은 공개로 바꾸거나 소유권을 넘길 수 없고, 소유권 이전이 진행 중인 앱에는 정책을 추가할 수 없습니다.
- 앱의 마지막 개인 키는 지울 수 없습니다.

GitHub는 더 유연한 정책 구성과 다른 신뢰 발급자를 앞으로 지원할 계획이라고 밝혔습니다. 아직 일정은 나오지 않았습니다.

문서는 브랜치 조건만으로는 `pull_request_target`, `issue_comment`, `workflow_run` 같은 이벤트가 걸러지지 않는다고 경고합니다. 이와 함께 권하는 설정은 다음과 같습니다.

- 신뢰할 워크플로 수를 최소로 유지합니다.
- 신뢰한 브랜치를 규칙 세트로 보호해 풀 리퀘스트 리뷰를 요구하고 강제 push를 막습니다.
- 권한이 다른 작업에는 별도의 앱을 씁니다.
- 액션 의존성을 커밋 SHA로 고정합니다.
- 민감한 앱에는 `environment` 클레임과 필수 검토자 같은 배포 보호 규칙을 더합니다.
- 위험이 낮은 워크플로 하나로 먼저 시험합니다.

## 4. 기존 워크플로를 옮기는 순서

GitHub 문서가 안내하는 이전 순서는 다음과 같습니다.

1. 앱 설치와 정책 같은 사전 조건을 확인합니다.
2. 클라이언트 ID를 변수로 저장합니다.
3. 각 워크플로에서 액션을 v3 이상으로 올리고, `id-token: write`를 더하고, `app-id`와 `private-key`를 `client-id`로 바꿉니다.
4. 모든 워크플로를 옮기면 Actions 시크릿에서 개인 키를 지웁니다. 원하면 앱에서도 키를 지울 수 있습니다.

인증이 실패해 `401 Federated credential authentication failed`가 나오면 토큰의 클레임이 어느 정책과도 맞지 않는 상태입니다. 문서는 토큰의 클레임을 확인해 정책과 비교하라고 안내합니다. OIDC 토큰을 받지 못할 때는 작업에 `id-token: write`가 있는지 확인합니다.

## 참고 자료

- [GitHub Changelog, "GitHub Apps now trust Actions workflows as credentials" (2026-12-18)](https://github.blog/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)
- [GitHub Docs, Creating a workload federation policy for a GitHub App](https://docs.github.com/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app)
- [GitHub Docs, Workload federation in GitHub Apps](https://docs.github.com/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps)
