---
title: 앤트로픽의 Terraform 공급자 깨지는 변경
tags: [AI소식, Terraform, IaC, 관리형에이전트]
status: published
---

앤트로픽의 Terraform 공급자 0.2.0에서 문자열이던 설정 몇 개가 객체로 바뀌었다. 고치지 않은 문자열 비교는 오류 없이 항상 거짓이 되어, plan이 리소스를 지우는 쪽으로 나올 수 있다.

기준 시점: 2026-12-15

## 무슨 일인가

- **발표.** Claude Platform 릴리스 노트 12월 15일 항목은 최신 Terraform 공급자 릴리스에 깨지는 변경(breaking change)이 있다고 알렸다. 일부 인자·속성이 객체가 되어 문자열로 쓰면 `terraform plan`이 멈추고, **문자열과 비교하면 오류 없이 Terraform이 리소스를 변경·삭제·생성할 수 있다**고 적었다.
- **무엇이 바뀌었나.** 공급자 변경 기록(CHANGELOG)의 0.2.0(2026-12-15) 항목에 따르면 `effort = "high"`는 `effort = { high = {} }`가 되고, `permission_policy = "always_ask"`는 `permission_policy = { always_ask = {} }`가 된다. 중괄호 안의 이름이 예전 값을 소문자로 쓴 것이다.
  - 대상: `anthropic_beta_agent`·`anthropic_beta_bedrock_agent`의 `model.effort`와 모든 `permission_policy`, Claude Tag Slack 채널·워크스페이스의 `guest_policy`·`reply_mode`, `anthropic_compliance_settings`의 `state` 등이다. 읽기 전용 속성 몇 개와 데이터 소스도 함께 바뀌었다.
- **업그레이드 절차는 세 단계다.**
  1. 설정을 고친다. 고치기 전까지 `validate`와 `plan`은 "object required, but have string"을 낸다.
  2. 그 값을 읽는 표현식과 출력(output)을 고친다. `model.effort == "high"`는 `model.effort.high != null`이 된다. 값을 넘기는 출력은 타입이 바뀌므로 `terraform_remote_state`로 읽는 다른 설정도 영향을 받는다.
  3. **첫 plan을 읽고 나서 apply한다.** 고치지 않은 문자열 비교는 `validate`도 `plan`도 오류를 내지 않는다. `model.effort == "high"`는 이제 항상 `false`, `model.effort != "low"`는 항상 `true`다. 그래서 `count = model.effort == "high" ? 1 : 0`은 자기가 붙은 리소스를 삭제하는 plan을 만든다.
- **되돌릴 수 없다.** state는 공급자가 스스로 올려 주지만, 새 버전으로 apply한 뒤에는 0.1.0으로 돌아갈 방법이 없으니 state 파일 사본을 남기라고 했다. 첫 apply에는 `-refresh=false`를 쓰지 말라고도 했다.
- **빠진 줄이 이제 "기본값"이 된다.** 같은 0.2.0에서, 툴셋의 `permission_policy`를 설정에 적지 않으면 기본값으로 계획하게 바뀌었다. 기본값은 `agent_toolset_20260401`이 `always_allow`, `mcp_toolset`이 `always_ask`다. 예전에는 지운 줄이 서버에 그대로 남아 있었고, 이후 `tools`를 고치면 plan에 드러나지 않은 채 정책이 초기화됐다고 한다. 업그레이드 후 적지 않은 정책이 기본값과 다르면 한 번의 업데이트가 계획되는데, **`agent_toolset_20260401`이면 그 업데이트가 정책을 `always_allow`로 느슨하게 만든다.** 정책을 지키려면 업그레이드 전에 설정에 직접 적거나 `ignore_changes`에 넣으라고 했다.
- **후속 릴리스.** 0.4.0(2026-12-18)은 Compliance API 끄기, 모든 워크스페이스의 프롬프트·응답 내보내기, 예산 없는 예약 배포처럼 놓치기 쉬운 변경을 plan에서 경고하도록 했다. 베타 리소스를 정식 타입으로 옮길 때는 `moved` 블록(Terraform 1.8 이상)을 쓰고 다른 변경보다 먼저 apply하라고 안내했다.

## 왜 중요한가

- **타입이 바뀌면 비교가 조용히 거짓이 된다.** 문자열을 객체로 바꾼 것 자체는 설정에서 곧바로 오류가 나므로 금방 드러난다. 위험한 것은 그 값을 **읽는** 쪽이다. 변경 기록이 든 예처럼 객체와 문자열의 `==`는 오류가 아니라 `false`로 평가되므로, 조건식에 걸린 `count`나 `for_each`가 아무 경고 없이 리소스를 0개로 만든다.
- **에이전트 권한이 업그레이드로 바뀔 수 있다.** 권한 정책은 에이전트가 어떤 툴을 승인 없이 쓰는지 정한다([[권한 모델과 승인 루프]]). 공급자 버전 하나를 올리는 PR이, 설정 파일에는 한 줄의 변화도 없이 내장 툴셋을 `always_allow`로 여는 plan을 만들 수 있다는 뜻이다. 리뷰어가 diff만 보고 plan을 읽지 않으면 놓친다.
- **"plan을 읽어라"가 공식 절차가 됐다.** [[Terraform]]은 plan과 apply를 나눠 사람이 변경을 확인하게 만든 도구인데, plan 결과를 사람이 보지 않고 곧바로 apply까지 이어가는 파이프라인이라면, 이번 변경 기록이 그 확인 단계를 건너뛸 때 무엇이 지워지는지를 구체적으로 보여 준다.

## 짚고 갈 개념

- [[Terraform]] — 원하는 상태를 선언하고 state와 비교해 plan·apply로 맞추는 도구. 이번 일은 공급자 스키마 변경이 plan 결과를 조용히 바꾸는 경우다
- [[권한 모델과 승인 루프]] — 툴 호출마다 자동 허용·승인 요청·거부를 정하는 구조. 업그레이드가 기본값을 통해 이 정책을 느슨하게 만들 수 있다
- 시맨틱 버저닝 — MAJOR.MINOR.PATCH로 깨지는 변경을 표시하는 버전 규칙. 이번 공급자는 0.x 단계에서 MINOR 번호를 올리며 깨지는 변경을 냈다

## 내 생각

릴리스 노트가 "plan이 멈춘다"보다 "오류 없이 삭제할 수 있다"를 더 강조한 점이 눈에 띈다. 빨리 실패하는 변경보다 조용히 통과하는 변경이 훨씬 위험하다는 판단으로 보인다. 공급자 버전을 `~>`로 느슨하게 잡아 두고 의존성 봇이 올려 주는 구성이라면, 0.x 단계에서는 MINOR 업데이트도 사람이 plan을 읽는 단계로 묶어 두는 편이 맞아 보인다.

권한 정책을 "적지 않으면 기본값"으로 바꾼 것은 선언형 관리 원칙에는 더 맞는 방향으로 보인다. 다만 그 기본값이 내장 툴셋에서 `always_allow`라는 점이 걸린다. 0.4.0의 plan 경고 목록에 권한 완화가 들어 있지 않은 것을 보면, 에이전트를 Terraform으로 관리하는 팀은 `permission_policy`를 모두 명시적으로 적고, plan에서 `always_allow`로 바뀌는 줄을 찾아 실패시키는 정책 검사를 따로 두는 것이 안전할 것 같다.

## 출처

- https://platform.claude.com/docs/en/release-notes/overview
- https://github.com/anthropics/terraform-provider-anthropic/blob/main/CHANGELOG.md
