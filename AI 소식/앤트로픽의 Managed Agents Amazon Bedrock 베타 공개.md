---
title: 앤트로픽의 Managed Agents Amazon Bedrock 베타 공개
tags: [AI소식, 에이전트, 인프라, 클라우드]
status: published
---

앤트로픽이 Claude Managed Agents를 Amazon Bedrock에서 베타로 열었고, 이 경로에서는 AWS가 서비스를 운영·과금하며 접근은 AWS IAM으로 통제한다.

기준 시점: 2026-12-01

## 무슨 일인가

- **발표.** Claude Platform 릴리스 노트 12월 1일 항목은 "Claude Managed Agents를 Amazon Bedrock에서 베타로 출시했다. AWS가 운영하고 사용량을 과금하며, AWS IAM이 접근을 통제한다"고 적었다.
- **Managed Agents가 뭔가.** 개요 문서에 따르면 Managed Agents는 에이전트 루프·툴 실행·런타임을 직접 만들지 않고 쓰는, 미리 만들어진 에이전트 하네스다. 에이전트(모델·시스템 프롬프트·툴·MCP 서버·스킬), 환경(세션이 도는 샌드박스 설정), 세션(실행 중인 에이전트 인스턴스), 이벤트(앱과 에이전트가 주고받는 메시지) 네 개념으로 이뤄진다. 모든 엔드포인트에 `managed-agents-2026-04-01` 베타 헤더가 필요하다.
- **Bedrock에서 달라지는 점.** Bedrock 문서에 따르면 요청은 Amazon Bedrock으로 보내고 AWS 자격 증명으로 서명한다. 에이전트의 내장 툴은 고객의 AWS 계정이나 고객 머신에서 돈다.
  - 내장 툴이 고객 계정의 Amazon Bedrock AgentCore Runtime에서 돌면 **세션마다 별도 컨테이너**가 붙는다.
  - 에이전트는 Amazon Bedrock AgentCore Gateway를 거쳐 MCP 툴에 닿고, Gateway는 고객이 정의한 IAM 역할로 접근을 통제한다.
  - Amazon EventBridge로 에이전트를 일정에 맞춰 돌릴 수 있다.
  - 사용 가능한 리전은 서울(`ap-northeast-2`)·도쿄·버지니아 북부 등 14곳으로 나열돼 있다. 설정 방법과 Anthropic 호스팅 서비스와의 API 차이는 AWS 문서를 보라고 안내한다.
- **인증 방식.** 같은 문서는 Bedrock 호출 인증으로 서비스 역할(권장), IAM 역할 위임(STS 임시 자격 증명, 세션 최대 12시간), 베어러 토큰 세 가지를 든다. 베어러 토큰은 AWS도 가장 덜 권장하며, 관리자가 IAM 정책·SCP로 장기 토큰 사용을 막을 수 있다고 설명한다.
- **아직 안 되는 것.** Bedrock의 Messages API 쪽에서는 Files API, 서버 측 툴(코드 실행·웹 검색·웹 페치·advisor), Agent Skills·MCP 커넥터·프로그래매틱 툴 호출, 서버 측 폴백 등이 지원되지 않는다고 적혀 있다.
- **데이터 보존.** 개요 문서는 Managed Agents가 세션 기록·샌드박스 상태를 서버에 저장하는 상태 있는(stateful) 서비스라 ZDR 대상이 아니며, 셀프호스팅 Managed Agents만 예외라고 밝힌다. Bedrock 경로의 데이터 처리는 Amazon Bedrock 정책을 따른다고 Bedrock 문서는 적었다.

## 왜 중요한가

- **"누가 운영하나"의 선택지가 하나 더 생겼다.** 지금까지 Managed Agents는 앤트로픽이 운영하는 호스팅형과, 서비스 전체를 고객 환경에 두는 셀프호스팅형([[앤트로픽의 Managed Agents 전체 셀프호스팅 공개]])이 있었다. Bedrock 경로는 그 사이에서 **클라우드 사업자가 운영하는** 형태다. 고객은 하네스를 직접 운영하지 않으면서도 계약·과금·권한을 이미 쓰는 AWS 안에서 처리할 수 있다.
- **접근 통제가 API 키에서 IAM으로 옮겨간다.** 앤트로픽 API는 키 하나로 호출하지만, Bedrock 경로는 요청을 AWS 자격 증명으로 서명하고 MCP 툴 접근도 IAM 역할로 묶는다. 에이전트가 어떤 툴에 닿을 수 있는지를 기존 클라우드 권한 체계로 관리할 수 있다는 뜻이다.
- **세션 단위 격리가 명시됐다.** 세션마다 컨테이너를 따로 띄운다는 것은, 한 세션에서 에이전트가 만든 파일·프로세스가 다른 세션으로 새지 않게 하는 경계를 기본값으로 둔다는 의미다.
- **같은 이름이라도 기능 차이를 확인해야 한다.** 개요 문서가 직접 "이 플랫폼들에서는 일부 기능과 세션 동작이 Claude API와 다르다"고 적었다. 앤트로픽 API에서 짠 에이전트를 그대로 옮기면 웹 검색 같은 서버 측 툴이나 서버 측 폴백에 기대던 부분이 깨질 수 있다.

## 짚고 갈 개념

- [[샌드박스 실행]] — 에이전트가 만든 코드·명령을 격리해 돌리는 환경. 이번 발표에서는 AgentCore Runtime에서 세션마다 컨테이너를 따로 띄우는 방식으로 나타났다
- [[MCP]] — 에이전트가 외부 툴에 닿는 프로토콜. Bedrock에서는 AgentCore Gateway가 그 앞에서 IAM 역할로 접근을 거른다
- [[인증과 인가]] — 누가 호출하는지(서명된 AWS 자격 증명)와 무엇을 할 수 있는지(IAM 정책)를 나눠 다루는 구조

## 내 생각

같은 하네스를 앤트로픽 호스팅·셀프호스팅·클라우드 사업자 운영 세 가지로 내놓는 흐름은, 에이전트 플랫폼 선택이 모델 성능보다 "권한·데이터·과금을 어느 경계 안에 두느냐"의 문제로 옮겨 가고 있음을 보여 주는 것으로 보인다.

다만 지원되지 않는 기능 목록이 짧지 않아, 당장은 "같은 API"라기보다 "같은 개념 모델에 플랫폼별 차이가 있는 API"로 보는 편이 안전해 보인다. 여러 플랫폼에 배포할 에이전트라면 서버 측 툴에 기대는 부분을 직접 구현한 툴로 감싸 두는 것이 이식성을 지키는 방법이 될 것 같다.

## 출처

- https://platform.claude.com/docs/en/release-notes/overview
- https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock
- https://platform.claude.com/docs/en/managed-agents/overview
