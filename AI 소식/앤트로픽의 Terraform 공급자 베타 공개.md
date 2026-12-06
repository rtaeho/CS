---
title: 앤트로픽의 Terraform 공급자 베타 공개
tags: [AI소식, Terraform, IaC, 관리형에이전트]
status: published
---

앤트로픽이 Claude Platform의 조직 설정과 Managed Agents 리소스를 코드로 관리하는 Terraform 공급자(provider)를 베타로 공개했다.

기준 시점: 2026-12-03

## 무슨 일인가

- **발표.** Claude Platform 릴리스 노트 12월 3일 항목은 Terraform 공급자를 베타로 출시했다고 적었다. Terraform Registry의 소스 주소는 `anthropics/anthropic`이고, 문서는 이것이 유일한 공식 주소라며 다른 주소에서 설치한 공급자는 Anthropic 자격 증명을 읽을 수 있다고 경고한다. 요구 사항은 Terraform 1.11 이상과 `ant` CLI다.
- **관리 대상은 두 갈래다.**
  - 조직 리소스: 워크스페이스와 멤버, 서비스 계정, Workload Identity Federation의 발급자(issuer)·규칙, 암호화 키, OpenTelemetry 전송 대상. 내부적으로 Admin API를 부른다.
  - Managed Agents 리소스: 에이전트, 환경(environment), 볼트와 자격 증명, 스킬, 메모리 저장소와 메모리 문서, 예약 배포(deployment).
  - Claude Platform on AWS, Google Cloud(Anthropic 관리형), Managed Agents on Amazon Bedrock에서는 이 중 일부만 쓸 수 있고, Bedrock에서는 에이전트·메모리 저장소·메모리 세 가지다.
- **에이전트는 바꿀 때마다 새 버전이 된다.** 에이전트를 바꾸는 apply마다 서버에 새 버전이 발행되고 `version` 속성이 1부터 올라간다. 에이전트 ID만 지정한 세션은 최신 버전을, 버전까지 지정한 세션은 그 버전을 쓴다. 서브에이전트 목록과 예약 배포도 같은 방식으로 "참조로 따라가기"와 "버전 고정" 중 하나를 고른다.
- **destroy가 곧 삭제는 아니다.** 에이전트·워크스페이스·서비스 계정은 `terraform destroy` 때 영구 보관(archive) 처리되고, 환경·볼트·메모리는 삭제된다. 일부 리소스에는 기본으로 켜진 `deletion_protection`이 있어, 켜져 있는 동안 destroy나 교체(replace) 계획은 오류로 멈춘다. 이 설정은 state에서 읽으므로 한 번의 apply로 보호를 끄면서 동시에 삭제할 수는 없다고 문서는 설명한다.
- **잘못된 조직을 건드리지 않게 고정한다.** Claude API에서는 공급자 블록에 `organization_id`가 필수이고, plan이나 apply 전에 자격 증명이 그 조직 것인지 확인해 다르면 멈춘다. `workspace_id`로 워크스페이스도 같은 식으로 확인할 수 있다.
- **파이프라인에서는 저장된 키 대신 페더레이션을 쓰라고 한다.** 문서는 자동화에는 Workload Identity Federation을, 터미널에서는 `ant auth login` 프로필을 권한다. 예시는 GitHub Actions의 OIDC 토큰을 짧은 수명의 액세스 토큰으로 바꾸는 규칙을 Terraform으로 만들고, 저장소 이름 대신 `repository_id` 같은 ID 클레임으로 워크로드를 고정하라고 안내한다. `terraform apply`는 plan과 apply로 두 번 접속하는데 GitHub Actions 토큰은 기본적으로 한 번만 받아들여지므로, 환경 변수가 아니라 프로필을 써야 한다고 적었다.
- **state에는 프롬프트가 평문으로 남는다.** 문서는 Terraform이 설정한 값을 state에 평문으로 저장한다고 밝혔다. Managed Agents 쪽 state에는 시스템 프롬프트, 커스텀 툴 스키마, 메모리 내용, `content`로 적은 스킬 파일이 들어간다. 볼트 자격 증명의 비밀값은 예외로 쓰기 전용(write-only) 인자라 API로 보내기만 하고 state와 plan에는 남기지 않는다. 대신 Terraform이 값 변경을 감지하지 못하므로, 비밀을 교체할 때는 짝이 되는 `_wo_version` 값을 올려야 한다.
- **Terraform 밖에서 바뀐 것.** 에이전트가 세션 중에 고치는 메모리 문서를 Terraform으로도 관리하면 에이전트의 수정을 덮어쓸 수 있어, 문서는 `lifecycle { ignore_changes = [content] }`를 붙이라고 권한다. 다른 곳에서 스킬 버전을 발행하면 다음 plan이 경고를 띄우고 선언된 파일로 새 버전을 다시 발행하려 한다.

## 왜 중요한가

- **에이전트 설정도 배포 대상이 됐다.** 시스템 프롬프트·툴 목록·모델·네트워크 범위가 콘솔 클릭이 아니라 코드 리뷰와 `plan`을 거쳐 바뀐다. 프롬프트 한 줄 수정이 다른 인프라 변경과 같은 리뷰 흐름을 탄다는 뜻이다.
- **버전 고정이 운영 수단이다.** 에이전트 설정을 바꿀 때마다 불변 버전이 생기고, 세션·배포·서브에이전트 목록이 그 버전을 따라갈지 고정할지 고를 수 있다. 바꾼 설정을 일부에만 먼저 적용하거나 이전 버전으로 되돌릴 근거가 생긴다.
- **state 파일이 새로운 민감 자산이다.** 비밀 키는 빠지지만 시스템 프롬프트와 메모리 내용은 남는다. 프롬프트가 곧 제품 로직인 에이전트에서는 state 저장소의 접근 통제가 소스 저장소만큼 중요해진다.

## 짚고 갈 개념

- [[Terraform]] — 원하는 상태를 선언하고 state와 비교해 plan·apply로 맞추는 도구. 이번 공급자는 그 대상을 에이전트 설정까지 넓혔다
- [[에이전트 버전 관리]] — 에이전트 설정 변경마다 불변 버전을 발행하고, 세션·배포가 최신을 따를지 특정 버전에 고정할지 고르는 운영 방식

## 내 생각

삭제 보호를 state에서 읽게 해 "보호 끄기와 삭제를 한 번에 못 하게" 만든 설계가 눈에 띈다. 실수로 블록을 지운 PR 하나가 에이전트를 영구 보관 처리해 버리는 사고를 두 단계 변경으로만 가능하게 막은 것으로 보인다.

반면 메모리 문서처럼 에이전트가 스스로 고치는 리소스는 "코드가 진실의 원천"이라는 IaC의 전제와 부딪친다. 문서가 `ignore_changes`를 권하는 것도 결국 선언형 관리가 닿지 않는 영역이 있음을 인정한 것으로 읽힌다. 앞으로 에이전트 운영에서는 사람이 선언하는 설정과 에이전트가 쌓는 상태를 처음부터 나눠 관리하는 것이 기본이 될 것 같다.

## 출처

- https://platform.claude.com/docs/en/release-notes/overview
- https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform
- https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/behavior
- https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/authentication
