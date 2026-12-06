---
title: "GitHub, 2027년 1월 5일부터 새 GitHub App과 OAuth 앱에 만료되는 사용자 토큰만 허용"
date: 2026-12-07 06:00:00 +0900
description: "2027년 1월 5일부터 새로 등록하는 GitHub App과 OAuth 앱은 만료되지 않는 사용자 액세스 토큰을 고를 수 없습니다. 바뀌는 점, 토큰 수명과 갱신 흐름, 기존 앱이 미리 준비할 일을 정리합니다."
tags: [GitHub, 보안, OAuth]
ai_assisted: true
---

GitHub은 2026년 12월 4일 Changelog에서, 2027년 1월 5일부터 새로 등록하는 GitHub App과 OAuth 앱은 만료되는 사용자 액세스 토큰만 지원한다고 발표했습니다. 지금까지는 앱을 등록할 때 토큰 만료를 끄고 영구 토큰을 발급할 수 있었지만, 이 선택지가 사라집니다. 새 앱을 만드는 개발자는 등록 전에 리프레시 토큰으로 토큰을 갱신하는 흐름을 갖춰야 합니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 2027년 1월 5일부터 새로 등록하는 GitHub App과 OAuth 앱은 사용자 토큰 만료를 끌 수 없습니다(예정).
- 적용 범위는 GitHub.com과 GHE.com이며, 그 전에 발급된 토큰과 기존 앱의 동작은 바뀌지 않습니다.
- 사용자 액세스 토큰은 8시간 뒤 만료되고, 함께 받은 리프레시 토큰으로 사용자 재로그인 없이 새 토큰을 받습니다.
- 리프레시 토큰은 6개월 동안 유효하며, 한 번 쓰면 이전 액세스 토큰과 함께 무효가 됩니다.
</div>

{% include why.html q="GitHub은 왜 사용자 토큰에 만료 시간을 두도록 강제할까?" a="GitHub Changelog에 따르면 만료되지 않는 토큰은 폐기하기 전까지 계속 유효하므로, 한 번 유출되면 공격자가 기한 없이 쓸 수 있습니다. 모든 새 앱의 토큰에 만료를 두면 유출된 토큰을 쓸 수 있는 기간이 짧아집니다. OAuth 앱 문서도 만료 토큰의 목적을 정기적인 토큰 교체를 강제하고 탈취된 토큰의 피해를 줄이는 것이라고 설명합니다." %}

## 1. 무엇이 바뀌는가

GitHub Changelog에 따르면 새 앱에는 이미 만료 토큰이 기본으로 켜져 있었습니다. 다만 등록 과정에서 이 설정을 끄면 만료되지 않는 사용자 토큰을 발급할 수 있었습니다. 2027년 1월 5일부터는 새 GitHub App이나 OAuth 앱을 등록할 때 토큰 만료를 끄는 설정이 나타나지 않습니다.

| 구분 | 2027년 1월 5일 이전 | 2027년 1월 5일 이후 |
| --- | --- | --- |
| 새 앱의 기본값 | 만료 토큰 | 만료 토큰 |
| 등록 시 만료 끄기 | 가능 | 불가능 |
| 이미 발급된 토큰 | 영향 없음 | 영향 없음 |

이 변경은 사용자 대신 동작하는 사용자 액세스 토큰에 관한 것입니다. Changelog는 이미 발급된 토큰은 영향을 받지 않는다고 밝히고 있어, 기존 앱이 지금 쓰는 영구 토큰이 이날 갑자기 끊기지는 않습니다.

## 2. 토큰 수명과 갱신 흐름

GitHub 문서 "Refreshing user access tokens"에 따르면 만료 토큰을 쓰는 앱은 토큰을 두 가지 받습니다.

| 토큰 | 접두사 | 수명 | 응답 필드 값 |
| --- | --- | --- | --- |
| 사용자 액세스 토큰 | `ghu_` | 8시간 | `expires_in`: `28800` |
| 리프레시 토큰 | `ghr_` | 6개월 | `refresh_token_expires_in`: `15897600` |

액세스 토큰이 만료되면 앱은 `https://github.com/login/oauth/access_token`에 `POST` 요청을 보내 새 토큰 쌍을 받습니다. 필요한 매개변수는 다음과 같습니다.

- `client_id`: 앱의 클라이언트 ID이며, 앱 ID와 다릅니다.
- `client_secret`: 앱의 클라이언트 시크릿이며, 디바이스 흐름으로 받은 토큰이면 필요하지 않습니다.
- `grant_type`: 반드시 `refresh_token`입니다.
- `refresh_token`: 앞서 받은 리프레시 토큰입니다.

```bash
curl -X POST "https://github.com/login/oauth/access_token" \
  -d client_id=CLIENT_ID \
  -d client_secret=CLIENT_SECRET \
  -d grant_type=refresh_token \
  -d refresh_token=ghr_xxx
```

리프레시 토큰은 한 번만 쓸 수 있습니다. 사용하는 순간 그 리프레시 토큰과 이전 액세스 토큰은 더 이상 동작하지 않으므로, 앱은 응답으로 받은 새 리프레시 토큰을 저장해 두어야 합니다. OAuth 앱 문서에 따르면 잘못되었거나 만료된 리프레시 토큰을 보내면 `bad_refresh_token` 오류가 돌아옵니다. 리프레시 토큰까지 만료된 경우에는 사용자가 웹 애플리케이션 흐름이나 디바이스 흐름으로 다시 인증해야 합니다. 갱신 요청에 `scope`를 넣어 권한을 바꿀 수는 없고, 새 토큰의 범위는 이전 토큰과 같습니다.

## 3. 기존 앱이 미리 시험하고 전환하는 방법

GitHub 문서는 영구 토큰을 쓰는 기존 앱이 만료 토큰으로 옮기는 두 가지 방법을 안내합니다.

- **로그인 단위로 시험하기**: 인증 요청에 `offline_access` 범위를 넣으면, 앱이 만료 토큰으로 설정되지 않았어도 해당 로그인에서 만료 액세스 토큰과 리프레시 토큰을 받습니다. 이 범위는 다른 권한을 더하지 않습니다.
- **앱 전체에 켜기**: 계정이나 조직 설정의 Developer settings에서 GitHub App의 Edit를 누른 뒤 Optional Features로 들어가 "User-to-server token expiration" 옆의 Opt-in을 누릅니다.

OAuth 앱 문서는 먼저 앱이 리프레시 토큰을 처리하도록 고친 다음 만료를 켜라고 안내합니다. 만료를 켜도 이미 발급된 영구 토큰은 그대로 동작합니다. 이 토큰을 정리하려면 `DELETE /applications/CLIENT_ID/token` API로 지우거나 사용자가 다시 인증하도록 해야 합니다.

GitHub.com과 GitHub Enterprise Server를 함께 지원하는 앱은 주의가 필요합니다. OAuth 앱 문서에 따르면 Enterprise Server는 아직 만료 토큰을 지원하지 않을 수 있어, 앱이 만료되지 않는 토큰만 받고 리프레시 토큰은 받지 못할 수 있습니다. 문서는 앱이 리프레시 토큰이 항상 온다고 가정하지 말라고 적고 있습니다. Changelog 역시 새 앱을 등록하기 전에 앱이나 인증 SDK가 리프레시 토큰 흐름을 지원하는지 확인하라고 권합니다.

## 참고 자료

- [GitHub Changelog, New GitHub Apps and OAuth apps require expiring user tokens (2026-12-04)](https://github.blog/changelog/2026-12-04-require-expiring-user-tokens-for-new-github-apps-and-oauth-apps-ga-ga/)
- [GitHub Docs, Refreshing user access tokens](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/refreshing-user-access-tokens)
- [GitHub Docs, Authorizing OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps)
- [GitHub Docs, Generating a user access token for a GitHub App](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-a-user-access-token-for-a-github-app)
