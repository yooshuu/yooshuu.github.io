---
title: "GitHub Actions, 공개 저장소의 pull_request_target 워크플로를 12월 2일부터 기본 차단"
date: 2026-12-03 06:00:00 +0900
description: "GitHub이 2026년 12월 2일부터 영향받는 공개 저장소에서 pull_request_target 이벤트로 시작하는 워크플로를 기본으로 막기 시작했습니다. 막히는 범위와 이벤트가 위험한 이유, 허용하는 방법과 더 안전한 대안을 정리합니다."
tags: [GitHub, GitHub Actions, 보안]
ai_assisted: true
---

GitHub은 2026년 12월 2일부터 GitHub Actions에서 영향받는 공개 저장소의 `pull_request_target` 워크플로를 기본으로 차단하기 시작했습니다. 11월 2일에 예고한 변경이 예정한 날짜에 그대로 적용된 것입니다. 포크에서 온 풀 리퀘스트에 라벨을 달거나 댓글을 남기는 워크플로가 이 이벤트를 많이 쓰므로, 공개 저장소를 운영한다면 워크플로가 멈추지 않았는지 확인할 필요가 있습니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 12월 2일부터 GitHub Free, GitHub Team, GitHub Enterprise Cloud의 영향받는 공개 저장소에서 `pull_request_target` 워크플로가 실행되지 않습니다.
- 비공개·내부 저장소와 GitHub Enterprise Server는 대상이 아니며, 이미 설정해 둔 이벤트 정책이 있으면 그 정책이 우선합니다.
- 꼭 필요한 워크플로는 Actions 이벤트 정책에서 이 이벤트를 명시적으로 허용하고, 허용 범위를 특정 워크플로 파일로 좁힐 수 있습니다.
- GitHub은 가능하면 `pull_request`로 바꾸거나 `pull_request` + `workflow_run` 조합으로 일을 나누라고 안내합니다.
</div>

{% include why.html q="pull_request_target 이벤트는 왜 위험할까?" a="GitHub 문서에 따르면 `pull_request_target` 작업은 기본 저장소의 `GITHUB_TOKEN`과 저장소·조직 시크릿을 받습니다. 협업자만 일으킬 수 있는 `push` 이벤트와 같은 수준의 신뢰입니다. 워크플로 파일 자체는 기본 브랜치에서 가져오지만, 워크플로가 포크의 코드를 체크아웃해서 빌드나 테스트로 실행하면 공격자의 코드가 그 시크릿과 토큰을 쥐고 돌게 됩니다. 문서는 이런 공격을 'pwn request'라고 부르며, 체크아웃만으로는 공격이 되지 않고 실행이 더해질 때 완성된다고 설명합니다." %}

## 1. 언제부터, 어디에 적용되나

GitHub은 `pull_request_target`을 막는 기본 Actions 이벤트 정책을 두고, 처음에는 평가(evaluate) 모드로만 돌렸습니다. 평가 모드에서는 워크플로가 그대로 실행되고, 막혔을 실행만 정책 인사이트(Policy insights)에 기록됩니다. 영구 적용 전에는 실제로 막는 브라운아웃을 두 번 했습니다.

| 날짜 | 내용 |
| --- | --- |
| 2026년 11월 2일 | 기본 차단 예고 |
| 11월 9일 16:00~18:00 UTC | 1차 브라운아웃 |
| 11월 16일 16:00~18:00 UTC | 2차 브라운아웃 |
| 12월 2일 | 영구 차단 시작 |

브라운아웃 동안 막힌 실행은 오류 주석이 달린 실패한 실행으로 남았고, 시간이 끝나면 다시 경고만 보여 주는 평가 모드로 돌아갔습니다. 12월 2일 이후로는 정책으로 허용하지 않는 한 차단이 이어집니다.

대상은 GitHub Free, GitHub Team, GitHub Enterprise Cloud의 공개 저장소입니다. 비공개 저장소, 내부 저장소, GitHub Enterprise Server는 영향을 받지 않습니다. GitHub 문서는 이 기본 정책이 따로 적용되는 Actions 이벤트 정책이 없는 곳에만 쓰이며, 직접 만든 이벤트 정책이 기본 정책보다 우선한다고 밝힙니다.

## 2. 막힌 워크플로를 찾고 허용하는 방법

먼저 Policy insights에서 막힌 실행을 확인합니다. 저장소나 조직은 **Settings** 탭의 **Actions** 아래 **Policies**에서, 엔터프라이즈는 **Policies** 탭의 **Actions** 아래 **Policies**에서 정책을 다루고, 같은 정책 페이지의 **Policy insights**에서 막혔거나 막혔을 실행을 봅니다. 정책은 REST API로도 관리할 수 있습니다.

`pull_request_target`이 꼭 필요하면 Actions 이벤트 정책을 만들거나 고쳐서 이 이벤트를 명시적으로 허용합니다. 정책을 만들 때 다루는 항목은 다음과 같습니다.

- **적용 상태**: 막힐 실행을 기록만 하는 **Evaluate**와 실제로 막는 **Active** 중에서 고릅니다.
- **대상**: 워크플로, 조직, 저장소를 고르며, 저장소 공개 범위나 사용자 지정 속성으로도 정할 수 있습니다.
- **Restrict events**: 대상 워크플로를 시작할 수 있는 이벤트를 정합니다.
- **워크플로 파일 지정**: 정책을 특정 워크플로 경로로 좁혀, 필요한 파일만 허용할 수 있습니다.

정책은 단계별로 겹쳐 적용됩니다. 엔터프라이즈 소유자가 넓은 기준을 정하면, 조직 소유자와 저장소 관리자가 그 위에 더 엄격한 정책을 더하는 구조입니다. GitHub은 워크플로가 시크릿이나 권한 있는 토큰을 가진 채 신뢰할 수 없는 풀 리퀘스트 코드를 실행하지 않는다는 것을 확인한 뒤에만 이벤트를 허용하라고 안내합니다.

## 3. 이벤트를 바꾸거나 일을 나누는 대안

시크릿이 필요 없다면 `pull_request`로 바꾸는 것이 가장 간단합니다. `pull_request`는 풀 리퀘스트의 병합 커밋으로 워크플로를 돌리고, 읽기 전용 `GITHUB_TOKEN`만 주며 다른 시크릿에는 접근하지 못하고, 포크 승인 정책도 적용됩니다.

```yaml
on:
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Test
        run: make test
```

댓글 달기처럼 권한이 필요한 단계가 있으면 워크플로를 둘로 나눕니다. 권한 없는 `pull_request` 워크플로가 풀 리퀘스트 코드를 돌리고 결과를 아티팩트로 올리면, 그 실행이 끝났을 때 시작하는 `workflow_run` 워크플로가 아티팩트를 내려받아 처리합니다. 문서는 권한 있는 쪽이 아티팩트를 데이터로만 읽고 검증해야 하며, 그 안의 내용이나 풀 리퀘스트 코드를 체크아웃하거나 실행해서는 안 된다고 강조합니다. 포크에서 온 아티팩트일 수 있기 때문입니다.

## 4. 이벤트를 계속 쓸 때 함께 걸려 있는 보호 장치

허용 정책을 둔 뒤에도 GitHub은 몇 가지 보호 장치를 유지합니다. `actions/checkout`은 포크 풀 리퀘스트의 head 참조를 체크아웃하는 것을 기본으로 막고, `allow-unsafe-pr-checkout: true`를 넣어야 이 검사를 끌 수 있습니다. 문서는 이 이름을 코드 리뷰에서 눈에 띄도록 일부러 길게 지었다고 설명합니다. 이 보호는 포크 풀 리퀘스트 참조에만 해당하며, `git fetch`, `gh pr checkout`, 내려받은 아티팩트는 막지 않습니다.

캐시에도 제한이 있습니다. `pull_request_target` 워크플로는 기본 브랜치 범위의 캐시를 복원할 수는 있지만 저장하거나 덮어쓸 수는 없고, 저장을 시도하면 경고를 남긴 채 작업이 계속됩니다. 캐시는 `push`처럼 신뢰할 수 있는 이벤트에서 채우라는 것이 GitHub의 안내입니다.

문서가 추가로 권하는 항목은 다음과 같습니다.

- `GITHUB_TOKEN`에 최소 `permissions`만 주고, 필요한 시크릿만 노출합니다.
- 자체 호스팅 러너는 내부 자원에 닿지 못하게 막고, 실행 사이에 재사용하지 않습니다.
- 신뢰할 수 없는 입력으로 인한 명령 주입을 피하고, GitHub Actions용 CodeQL을 켭니다.

같은 위험은 이 이벤트만의 문제가 아닙니다. GitHub 문서에 따르면 `issue_comment`와 `workflow_run`도 포크 코드를 가져와 실행하면 똑같이 위험하므로, 이번 기본 차단과 별개로 이런 워크플로도 함께 점검해야 합니다.

## 참고 자료

- [GitHub Changelog, "pull_request_target enforcement begins December 2" (2026-12-02)](https://github.blog/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/)
- [GitHub Changelog, "pull_request_target blocked by default December 2" (2026-11-02)](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/)
- [GitHub Docs, Securely using pull_request_target](https://docs.github.com/actions/reference/security/securely-using-pull_request_target)
- [GitHub Docs, Control workflow execution](https://docs.github.com/actions/how-tos/administer/control-workflow-execution)
