---
title: Fail-open과 Fail-closed
tags: [AI에이전트, 안전과통제, 가드레일, 장애처리]
status: published
---

Fail-open과 Fail-closed는 가드레일·승인 서버·검사 훅 같은 안전 장치가 판정을 내놓지 못할 때 요청을 그냥 통과시킬지(fail-open) 막을지(fail-closed)를 미리 정해 두는 설계 선택이다.

기준 시점: 2026-12

## 왜 필요한가

안전 장치는 "허용"과 "거부"만 생각하고 만들기 쉽다. 그런데 실제 운영에서는 세 번째 결과가 자주 나온다. **판정이 없는 경우**다.

- 검사 서버가 죽었거나 느려서 제한 시간을 넘겼다.
- 응답이 왔지만 형식이 깨져 해석할 수 없다.
- 검사 모델이 판정 대신 거절하거나 엉뚱한 답을 냈다.
- 검사 대상이 장치가 모르는 새 종류의 입력이다.

이때 무엇을 할지 정하지 않으면 **코드의 기본 동작이 곧 정책이 된다.** 예외를 잡아 로그만 남기고 넘어가는 코드라면 fail-open이고, 예외가 위로 올라가 요청 전체가 실패하는 코드라면 fail-closed다. 어느 쪽이든 누가 고른 것이 아니라 우연히 정해진 것이다. [[가드레일]] 노트에서 "판정이 없는 경우를 정한다"를 주의사항으로 든 것도 이 때문이다.

## 두 선택의 의미

```
                 안전 장치 호출
                      │
        ┌─────────────┼──────────────┐
        ▼             ▼              ▼
     allow          deny        판정 없음(타임아웃·오류·모르는 입력)
        │             │              │
     실행           차단     ┌───────┴────────┐
                             ▼                ▼
                        fail-open         fail-closed
                      검사 없이 실행         차단
                    (가용성을 지킨다)    (안전을 지킨다)
```

| | Fail-open | Fail-closed |
|---|---|---|
| 장치가 죽었을 때 | 서비스는 계속 돈다 | 서비스도 같이 멈춘다 |
| 잃는 것 | 그 시간 동안의 검사 | 그 시간 동안의 가용성 |
| 공격자 입장 | 장치를 느리게 만들면 검사를 건너뛸 수 있다 | 장치를 느리게 만들면 서비스를 멈출 수 있다 |
| 맞는 경우 | 검사가 "있으면 좋은" 품질·편의 장치일 때 | 새면 되돌릴 수 없는 것(기밀 데이터, 돈, 삭제)을 지킬 때 |

어느 쪽도 공짜가 아니다. fail-closed는 안전해 보이지만, 안전 장치 하나가 [[SPOF]]가 되어 조직 전체의 작업을 멈출 수 있다. fail-open은 편하지만 장애 시간이 그대로 검사 공백이 된다.

## 실제 사례에서 보는 기본값

### Claude Code 훅 — 기본은 fail-open

Claude Code 훅 문서는 실패한 훅을 기본적으로 **non-blocking error**로 다루고 동작이 계속된다고 적는다. 막는 것은 exit code 2이거나 `onFailure: "block"`을 명시했을 때뿐이다.

- exit 0인데 JSON이 깨졌으면 → non-blocking error, 동작은 진행
- exit 1(2가 아닌 다른 코드)이면 → non-blocking error, 동작은 진행
- `PreToolUse` 훅이 타임아웃이면 → 툴 호출을 막지 않고 일반 권한 흐름으로 넘어간다

문서는 이를 두고 "멈춘 훅을 관문으로 믿지 말라(don't count on a stalled hook to act as a gate)"고 경고한다. 정책을 강제하려면 `exit 2`를 쓰거나, 훅이 시작조차 못 하는 경우까지 막고 싶으면 `onFailure: "block"`을 설정한다.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "node",
            "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/check-command.js"],
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

여기서 배울 점은 **스크립트 오류와 정책 거부를 구분해야 한다**는 것이다. 검사 스크립트에서 예외가 나 `exit 1`로 끝나면, 작성자는 "막았다"고 생각해도 실제로는 통과다.

### Inference hooks — 관리자가 고르되 기본은 fail-open

앤트로픽의 Inference hooks는 조직의 AI 보안 서버가 판정을 내지 못할 때의 처리를 **Failure handling** 설정으로 노출한다([[앤트로픽의 Inference hooks 정식 출시]]).

- **Block the request** — 판정이 없으면 추론을 멈춘다(fail closed).
- **Allow the request** — 검사 없이 모델로 보낸다(fail open).
- 엔드포인트를 처음 저장할 때 기본값은 Allow the request, 판정 제한 시간은 5,000ms다.
- 제한 시간보다 늦은 판정은 "서버에 닿지 못함"과 똑같이 취급된다.

같은 문서에 기본값만으로는 보이지 않는 함정이 여럿 적혀 있다.

- **샘플링 밖은 무조건 통과.** 검사 비율(Requests inspected %)을 100 미만으로 두면, 표본에서 빠진 요청은 Block the request여도 검사 없이 진행된다. fail-closed 설정이 "검사 대상인 요청"에만 걸린다는 뜻이다.
- **"모르는 것은 허용" 규칙.** 프로토콜이 서버에게 모르는 프레임 유형은 `allow`로 답하라고 정해 두었기 때문에, 파일 프레임을 모르는 서버는 Failure handling 설정과 상관없이 모든 파일을 허용한다([[앤트로픽의 Inference hooks 파일 검사 베타 공개]]). 전방 호환 규칙이 사실상의 fail-open이 된다.
- **크기 제한 초과.** 파일 크기 제한을 넘는 파일을 "Allow with no check"로 두면, 구성원이 파일을 크게 만드는 것만으로 검사를 건너뛸 수 있다고 문서가 직접 적는다.
- **기록 공백.** 판정 없이 통과한 요청은 Allow the request 모드에서만 개별 활동 기록(`endpoint_timeout`, `endpoint_error`, `internal_error`)으로 남고, 서킷 브레이커가 끊긴 동안에는 요청별 기록 없이 끊긴 사건 하나만 남는다.

## 전환 위험을 줄이는 방법

fail-closed로 바로 켜면, 정책이 지나치게 엄격하거나 서버가 실제 부하를 못 버틸 때 첫날부터 조직 전체가 막힌다. 그래서 단계적으로 들어간다.

```
 꺼짐 ──▶ 섀도 모드 ──▶ 일부 비율 적용 ──▶ 전체 적용(fail-open) ──▶ 전체 적용(fail-closed)
          판정은 받되      표본만 실제로        서버 안정성 확인        장애 = 차단을
          아무것도 안 막음  막는다              차단율 관찰            감수할 준비가 됐을 때
```

- **섀도 모드.** 판정을 실제 트래픽에 받아 보되 아무것도 막지 않는다. Inference hooks 문서는 섀도 모드에서 서버가 거부하거나 닿지 않아도 요청이 진행되고, 어떤 오류도 서킷 브레이커에 세지 않는다고 설명한다. "켰다면 무엇이 막혔을까"를 로그로 본 뒤 정책을 다듬는다.
- **비율 적용.** 검사 비율을 낮게 시작해 올린다. 배포의 [[Canary 배포]]와 같은 발상이다. 다만 위에서 본 것처럼 비율 밖의 요청은 통과한다는 점을 잊지 않는다.
- **역할·대상 한정.** 일부 사용자 집단에만 먼저 건다. Inference hooks는 선택한 사용자 정의 역할만 검사하는 설정을 둔다.
- **[[서킷 브레이커]]와 함께 설계한다.** 실패가 이어지면 매 요청마다 타임아웃을 기다리지 않고 회로를 끊어 실패 처리를 바로 적용한다. fail-closed라면 회로가 끊긴 동안 모두가 막히므로, 끊김을 알리는 경보와 복구 절차가 필수다. Inference hooks는 끊긴 지 3분 뒤부터 약 1분에 한 번 백그라운드 시험 요청을 보내 자동 복구를 시도한다.

## 구현

직접 만드는 [[가드레일]] 호출부에서는 판정 없음을 명시적인 분기로 둔다.

```python
import asyncio
from enum import Enum

class FailMode(Enum):
    OPEN = "open"
    CLOSED = "closed"

class Verdict(Enum):
    ALLOW = "allow"
    DENY = "deny"

async def check(request, checker, *, mode: FailMode, timeout_s: float, audit) -> Verdict:
    try:
        verdict = await asyncio.wait_for(checker(request), timeout=timeout_s)
    except Exception as e:          # 타임아웃·네트워크·파싱 오류 모두
        audit.record("no_verdict", request_id=request.id, reason=type(e).__name__, mode=mode.value)
        return Verdict.ALLOW if mode is FailMode.OPEN else Verdict.DENY

    if verdict not in (Verdict.ALLOW, Verdict.DENY):   # 모르는 판정값
        audit.record("unknown_verdict", request_id=request.id, value=str(verdict))
        return Verdict.ALLOW if mode is FailMode.OPEN else Verdict.DENY
    return verdict
```

핵심은 세 가지다.

1. 예외를 삼키는 `except`가 곧 정책이므로, 그 자리에서 모드를 보고 결정한다.
2. 모르는 판정값도 "판정 없음"으로 같은 경로를 탄다.
3. fail-open으로 통과시킨 요청은 반드시 따로 기록해 나중에 무엇이 검사 없이 지나갔는지 추적할 수 있게 한다.

## 트레이드오프

- **보호 대상의 되돌림 가능성으로 고른다.** 잘못 막은 요청은 다시 보내면 되지만, 새어 나간 기밀이나 실행된 삭제는 되돌릴 수 없다. 되돌릴 수 없는 피해를 막는 장치일수록 fail-closed 쪽으로 기운다.
- **장치마다 다르게 둘 수 있다.** 하나의 정책으로 통일할 필요는 없다. 응답 품질 검사는 fail-open, 외부 송금·파일 삭제 같은 툴 호출 검사는 fail-closed처럼 위험도에 따라 나눈다. [[권한 모델과 승인 루프]]에서 툴마다 승인 수준을 다르게 두는 것과 같은 원리다.
- **fail-closed는 가용성 요구를 안전 장치에도 지운다.** 검사 서버가 본 서비스만큼 튼튼해야 한다. 이중화, 짧은 제한 시간, [[헬스체크]]가 같이 따라와야 한다.
- **fail-open은 관측 비용을 요구한다.** 통과시킨 만큼 기록하고 경보를 걸어야 공백을 알 수 있다.

## 주의사항

- **기본값을 확인한다.** 많은 도구가 가용성을 위해 fail-open을 기본으로 둔다. Claude Code 훅의 non-blocking error, Inference hooks의 Allow the request 기본값이 그 예다. 보안 목적으로 도입했다면 기본값을 그대로 두는 순간 장애가 곧 우회 경로가 된다.
- **"판정 없음"을 공격자가 만들 수 있는지 본다.** 입력을 거대하게 만들거나, 압축·암호화로 검사기가 읽지 못하게 하거나, 일부러 타임아웃을 유도할 수 있다면 fail-open 장치는 우회된다.
- **장애가 다른 검사로 번지는지 본다.** 여러 종류의 검사가 서킷 브레이커 하나를 공유하면 무거운 검사의 실패가 가벼운 검사까지 끊는다. fail-closed라면 그 범위 전체가 멈춘다.
- **새 입력 유형이 생길 때마다 다시 본다.** 프로토콜이나 제품에 새 이벤트·파일 형식이 추가되면, 기존 검사기가 그것을 어떻게 다루는지(모르면 허용? 모르면 거부?)부터 확인한다.
- **스크립트 오류와 정책 거부를 섞지 않는다.** 거부는 명시적인 신호(예: `exit 2`, `deny`)로 내고, 오류는 실패 처리 설정을 따르게 한다.

## 핵심 정리

- 안전 장치에는 허용·거부 말고 **판정 없음**이라는 세 번째 결과가 있고, 그때의 동작을 정하지 않으면 코드의 기본 동작이 정책이 된다.
- fail-open은 가용성을, fail-closed는 안전을 지킨다. 지키려는 피해가 되돌릴 수 있는지로 고른다.
- 많은 도구의 기본값은 fail-open이다. 보안 목적이면 명시적으로 바꾸고, 샘플링 밖·모르는 입력·크기 초과처럼 설정과 상관없이 통과되는 경로도 따로 확인한다.
- 섀도 모드 → 비율 적용 → 전체 적용 순으로 들어가고, [[서킷 브레이커]]와 감사 기록을 함께 설계한다.

## 참고

- https://code.claude.com/docs/en/hooks — 훅 실패 시 non-blocking error 기본 동작, exit code 의미, `PreToolUse` 타임아웃이 호출을 막지 않는 점, `onFailure: "block"` 설정
- https://platform.claude.com/docs/en/manage-claude/inference-hooks-configuration — Failure handling(Block/Allow the request)과 기본값, 판정 제한 시간, 섀도 모드, 검사 비율과 비율 밖 요청의 처리, 서킷 브레이커와 자동 복구, 판정 없이 통과한 요청의 감사 기록

→ [[가드레일]]
