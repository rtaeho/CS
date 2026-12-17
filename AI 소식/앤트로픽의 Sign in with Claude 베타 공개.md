---
title: 앤트로픽의 Sign in with Claude 베타 공개
tags: [AI소식, 소셜로그인, OIDC, 계정연결]
status: published
---

앤트로픽이 사용자가 Claude 계정으로 다른 서비스에 가입·로그인하게 하는 "Sign in with Claude"를 베타로 공개했다.

기준 시점: 2026-12-16

## 무슨 일인가

- **릴리스 노트의 두 줄.** 2026-12-16 릴리스 노트는 Claude로 로그인하는 기능을 베타로 내놓았고, 사용자가 커넥터·앱·웹사이트에서 Claude 계정으로 가입하거나 로그인할 수 있다고 밝혔다. 같은 날 Claude Console에서 접근 요청 없이 로그인용 앱을 만들 수 있게 했고, 테스트 사용자 최대 10명으로 시험한 뒤 심사를 받아 공개하는 방식이다.
- **표준 OIDC 흐름이다.** 문서는 각 로그인이 PKCE를 쓰는 OpenID Connect 인가 코드 흐름이고 앤트로픽이 OpenID 제공자라고 설명한다. 발급자(`iss`)는 `https://identity.anthropic.com/users`, 인가 엔드포인트는 `auth.claude.com`이다. 스코프는 `openid`·`email`·`profile`·`offline_access` 네 가지다.
- **앱이 받는 것.** 사용자가 승인한 이름과 이메일 주소를 담은 서명된 ID 토큰을 받고, Claude 자격 증명은 받지 않는다. 문서는 로그인을 승인해도 앱이 사용자 대신 Claude를 쓰거나 사용자에게 과금할 수 없다고 적었다. 과금은 Linked billing이라는 별도 기능이다.
- **ID 토큰의 세부.** ID 토큰은 발급 후 10분 뒤 만료되고 기본 서명 알고리즘은 ES256이다. 문서는 OpenID Connect의 기본값인 RS256과 다르다는 점을 예외로 명시했다. `sub`는 앱마다 다른 값(pairwise)이라 같은 사람이라도 앱이 다르면, 같은 회사의 테스트 앱과 운영 앱 사이에서도 `sub`가 다르다. 그래서 로그인은 운영 앱 하나로 유지하라고 경고한다.
- **`email_verified`는 `true`이거나 아예 없다.** `false`로 오지 않으니 없으면 미검증으로 다루라고 한다. Google이 검증한 주소, 조직 SSO의 검증된 도메인, 앤트로픽이 보낸 로그인 링크·코드를 쓴 경우에 `true`가 된다. 갱신으로 받은 ID 토큰에는 `email_verified`가 빠지므로, 로그인 때의 주소와 갱신 때의 주소가 다르면 새 주소는 미검증으로 보라고 했다.
- **로그인할 수 없는 사람도 있다.** Claude Enterprise 조직에만 속하고 그 조직이 이메일 도메인을 검증한 사람은 승인 자체를 못 할 수 있다. 문서는 모든 계정에 다른 로그인 수단을 두라고 했다.

## 왜 중요한가

- **계정을 `sub`로 찾고 이메일로 찾지 말라.** 흐름 문서의 5단계는 계정을 ID 토큰의 `sub`로 찾으라고 한다. `sub`가 처음 보는 값이면 같은 이메일의 기존 계정이 있는지 보고, `email_verified`가 `true`일 때만 그 계정에 바로 연결하며, 없으면 사용자가 그 계정에 한 번 직접 로그인해 자기 것임을 증명하게 하라고 한다. 이메일 비교도 A~Z만 소문자로 바꿔 전체가 같은지 보고, 점이나 `+` 뒤를 지우지 말라고 적었다. DB의 대소문자 무시 비교가 다른 주소를 같다고 판단하면 남의 계정에 들어갈 수 있어서다.
- **`state`는 이 브라우저의 세션에서 읽어야 한다.** 콜백의 `state`로 저장값을 찾아오면, 전달된 링크 하나로 사용자를 다른 사람으로 로그인시킬 수 있다고 했다. `iss`도 리다이렉트가 `auth.claude.com`에서 오더라도 정확히 `https://identity.anthropic.com/users`인지 확인하라고 한다.
- **폴링으로 결과를 넘기지 말라.** 데스크톱·모바일·CLI 앱이 로그인 결과를 백엔드에서 폴링해 받으면, 누군가 로그인을 시작해 그 링크를 다른 사람에게 보내고 상대가 승인하는 순간 그 사람으로 로그인될 수 있다. 문서는 `state`가 맞아도 누가 승인했는지는 보여주지 않는다며, 로그인을 시작한 기기에서 끝내라고 했다.
- **이미 로그인한 계정에 Claude를 붙이는 경로가 따로 있다.** 브라우저가 어떤 계정에 로그인돼 있다는 이유만으로 `sub`를 저장하지 말라고 경고한다. 이메일 로그인 링크 같은 것으로 브라우저가 엉뚱한 계정에 로그인되도록 속일 수 있기 때문이다. 대신 CSRF 토큰으로 보호한 `POST` 폼에서 시작하고, 코드 교환 전에 저장한 계정이 여전히 이 브라우저 세션의 계정인지 다시 확인하라고 한다.

## 짚고 갈 개념

- [[인증과 인가]] — 이번 기능은 "누구인지"만 넘기는 인증이다. 로그인을 승인해도 앱이 사용자 대신 Claude를 쓸 권한(인가)은 생기지 않는다는 점이 문서에 따로 적혀 있다
- [[JWT]] — ID 토큰이 서명된 JWT다. 서명·`exp`뿐 아니라 `iss`·`aud`·`nonce`까지 직접 넘겨 검증하라는 안내가 붙었다
- [[CSRF]] — 로그인된 계정에 Claude를 연결하는 흐름을 CSRF 토큰으로 보호한 `POST` 폼에서 시작하라는 이유다

## 내 생각

기능 자체는 "Google로 로그인"과 같은 소셜 로그인이지만, 문서 분량의 대부분이 계정 연결 실수를 막는 데 쓰인 점이 눈에 띈다. 소셜 로그인 사고는 토큰 검증보다 "이 `sub`를 어느 계정에 붙이느냐"에서 더 자주 나는 것으로 보인다.

pairwise `sub`와 ES256 기본값은 개인정보와 최신 서명 방식을 택한 대가로, 기존 라이브러리 설정을 그대로 쓰면 걸릴 수 있는 지점으로 보인다. 직접 붙인다면 테스트 앱과 운영 앱의 `sub`가 다르다는 점을 처음부터 알고 계정 테이블을 설계하는 게 좋겠다.

## 출처

- https://platform.claude.com/docs/en/release-notes/overview
- https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude
- https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-setup
- https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims
- https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-flow
