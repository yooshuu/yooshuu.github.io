---
title: "Hugging Face Hub, SSH에 양자 내성 암호를 넣고 12월 9일 호스트 키를 교체"
date: 2026-12-09 06:00:00 +0900
description: "Hugging Face가 Git·Spaces·Jobs SSH 접속에 ML-KEM 하이브리드 키 교환과 ML-DSA 하이브리드 키를 도입하고, 12월 9일 호스트 키 교체와 함께 SHA-1 RSA 서명과 DSA 키를 막습니다. 바뀌는 점과 해야 할 일을 정리합니다."
tags: [보안, Hugging Face, SSH]
ai_assisted: true
---

Hugging Face는 2026년 12월 8일 블로그에서 Hub의 SSH 접속에 양자 내성(post-quantum) 암호를 적용한다고 밝혔습니다. 하이브리드 키 교환은 12월 3일부터 이미 쓰이고 있고, 12월 9일 09:00 UTC(한국 시간 18:00)에는 SSH 호스트 키 세 곳이 한꺼번에 바뀝니다. 이 교체 이후에는 SSH 클라이언트가 경고를 띄우므로, SSH로 모델이나 Space를 주고받는 사용자와 CI 설정은 `known_hosts`를 고쳐야 합니다.

<div class="summary" markdown="1">
**한눈에 보기**

- 대상은 `hf.co`(Git over SSH), `ssh.hf.space`(Spaces), `ssh.hf.jobs`(Jobs) 세 곳이며, HTTPS 접속과 토큰은 영향을 받지 않습니다.
- 키 교환 `mlkem768x25519-sha256`은 12월 3일부터 적용되어 있습니다.
- 12월 7일부터 하이브리드 서명 키 `ssh-mldsa44-ed25519`를 계정에 등록할 수 있으며, 등록은 선택 사항입니다.
- 12월 9일 09:00 UTC에 호스트 키가 바뀌고, SHA-1 RSA 서명(`ssh-rsa`)과 DSA(`ssh-dss`) 키는 거부됩니다.
- 사용자는 새 `known_hosts` 줄을 넣어야 하며, DSA 키를 쓰던 사용자는 Ed25519 키로 바꿔야 합니다.
</div>

{% include why.html q="아직 큰 양자 컴퓨터도 없는데 SSH를 왜 지금 바꿀까?" a="Hugging Face가 든 이유는 '지금 저장하고 나중에 해독하기(store now, decrypt later)' 공격입니다. 오늘 오가는 암호화된 통신을 누군가 녹화해 두었다가, 타원 곡선 암호를 깨는 큰 양자 컴퓨터가 나오면 그때 풀어 볼 수 있다는 뜻입니다. Hugging Face에 따르면 대부분의 추정은 그 시점을 2030년대로 봅니다. 키 교환을 미리 양자 내성 방식으로 바꿔 두면, 지금 녹화된 통신도 나중에 풀리지 않게 됩니다." %}

## 1. 새로 들어간 두 가지 하이브리드 알고리즘

Hugging Face가 도입한 알고리즘은 모두 기존 타원 곡선 방식과 NIST 양자 내성 표준을 하나로 묶은 하이브리드입니다.

| 용도 | 알고리즘 이름 | 구성 | 적용 시점 |
| --- | --- | --- | --- |
| 키 교환 | `mlkem768x25519-sha256` | ML-KEM-768(NIST FIPS 203) + X25519 | 2026년 12월 3일부터 |
| 서명 키 | `ssh-mldsa44-ed25519` | ML-DSA-44(NIST FIPS 204) + Ed25519 | 2026년 12월 7일부터 등록 가능 |

키 교환 쪽은 두 방식 가운데 하나만 버텨도 연결이 안전하게 유지됩니다. Hugging Face는 이 구조 덕분에 지금 쓰는 방식보다 약해지는 일은 없다고 설명합니다. 서명 쪽은 반대로 두 부분이 모두 검증되어야 유효한 서명으로 인정됩니다. 키 교환은 통신 내용을 보호하고, ML-DSA 서명은 접속한 양쪽이 누구인지 증명하는 역할을 맡습니다.

양자 내성 서명 키는 필수가 아닙니다. Hugging Face에 따르면 클라이언트가 양자 내성 키 교환으로 협상하기만 하면, 사용자 키의 종류와 상관없이 녹화된 통신을 노린 공격에서 보호됩니다. 이 키를 쓰려면 OpenSSH 10.6 이상이 필요하며, 아래 순서로 만들고 등록합니다.

```bash
ssh-keygen -t mldsa44-ed25519 -C "your_email@example.com"
# ~/.ssh/id_mldsa44_ed25519.pub 내용을 Hugging Face SSH 키 설정에 추가
ssh -v -S none -o IdentitiesOnly=yes -i ~/.ssh/id_mldsa44_ed25519 -T git@hf.co
```

같은 키는 `ssh.hf.space`와 `ssh.hf.jobs`에서도 쓸 수 있습니다.

## 2. 12월 9일에 막히는 것과 계속 되는 것

호스트 키 교체와 함께 오래된 서명 방식 두 가지가 거부됩니다.

- **SHA-1 RSA 서명(`ssh-rsa`)**: 거부됩니다. RSA 키 자체는 크기와 상관없이 계속 쓸 수 있습니다. OpenSSH 7.2(2016년) 이후 클라이언트는 RSA 키를 SHA-2로 서명하므로, 영향을 받는 쪽은 언제나 SHA-1로 서명하는 아주 오래된 클라이언트나 라이브러리입니다.
- **DSA 키(`ssh-dss`)**: 더는 받지 않습니다. 이 키를 쓰던 사용자는 `ssh-keygen -t ed25519`로 새 키를 만들어 계정에 등록해야 합니다.
- **Ed25519, ECDSA, RSA 키**: 그대로 동작합니다.

`hf.co`의 `known_hosts` 줄에 보이는 `ssh-rsa`는 공개 키 종류를 가리키는 문자열이며, SHA-1 서명 알고리즘과는 다른 것입니다. 클라이언트 버전별로 보면 OpenSSH 10.0 이상은 `mlkem768x25519-sha256`을 기본으로 쓰고, 10.1 이상은 양자 내성 키 교환을 쓰지 않는 연결에 경고를 냅니다. 10.6보다 오래된 클라이언트는 `known_hosts`의 `ssh-mldsa44-ed25519` 줄을 무시합니다.

현재 연결이 어떤 키 교환을 쓰는지는 다음 명령으로 확인합니다. 결과에 `mlkem768x25519-sha256`이 나오면 됩니다.

```bash
ssh -v -S none -T git@hf.co 2>&1 | grep "kex: algorithm"
```

## 3. 개인 컴퓨터와 CI에서 해야 할 일

교체 뒤 처음 접속하면 SSH가 `REMOTE HOST IDENTIFICATION HAS CHANGED` 경고를 띄웁니다. 개인 컴퓨터에서는 `ssh-keygen -R hf.co`처럼 세 호스트의 옛 항목을 지우고, 블로그에 공개된 새 `known_hosts` 줄을 넣은 뒤 `StrictHostKeyChecking=yes`로 접속합니다. 새 줄 대신 접속 중에 키를 받아들이려면, 키 종류와 SHA256 지문 전체를 공개된 목록과 비교한 다음에 받아들여야 합니다. 지문이 하나라도 다르면 접속을 멈추고 security@huggingface.co로 알리라고 Hugging Face는 안내합니다.

CI와 자동화 환경은 순서가 다릅니다.

1. 교체 전에 새 `known_hosts` 줄을 옛 줄 옆에 추가합니다. SSH는 여러 줄 가운데 하나만 맞아도 접속을 허용합니다.
2. 교체 후에 옛 줄을 지웁니다. `ssh-keygen -R`은 그 호스트의 줄을 새 줄까지 모두 지우므로, 파일을 직접 고치거나 새 줄을 다시 넣어야 합니다.
3. `StrictHostKeyChecking=yes`를 유지합니다.

`known_hosts`를 `ssh-keyscan`으로 채우는 방법은 쓰지 말아야 합니다. Hugging Face에 따르면 `ssh-keyscan`의 출력은 인증된 결과가 아닙니다. Hub 서버는 OpenSSH의 `UpdateHostKeys` 확장도 지원하지 않아서, 클라이언트가 새 키를 스스로 받아 오지 않습니다. 세 호스트의 키를 한 번에 바꾸는 이유도 사용자가 `known_hosts`를 한 번만 고치면 되도록 하기 위해서입니다.

12월 9일 09:00 UTC 이전에 호스트 키 경고가 뜬다면 상황이 다릅니다. Hugging Face는 그 경고를 공격 가능성으로 보고 접속하지 말라고 안내합니다. Git 원격 주소가 `https://huggingface.co/`로 시작하는 저장소는 이번 변경과 상관이 없습니다.

## 참고 자료

- [Hugging Face 블로그, Post-quantum SSH on the Hub (2026-12-08)](https://huggingface.co/blog/ssh-post-quantum)
