# Platform Capability 통합 설계: Entitlement · Usage/Billing · Shared AI Agent Runtime

- 상태: **Proposed (초안, Proposed PR)**. 이 문서는 어떤 구현·배포도 승인하지 않는다.
- 작성일: 2026-12-22
- 기준: `harness-foundation-docs` `origin/dev` 26791f6, `platform-services` `origin/dev`
- 범위 밖: 가격, 플랜 이름, 무료 제공량, Trial 기간, 결제 Provider 선택. 이 값들은 Owner 제품 결정이며 공개 저장소에 적지 않는다.
- 선행 정본: ADR-0012·0017·0020(Commerce 경계와 구현 유예·미승인 상태), ADR-0018(Shared AI 배치), ADR-0023(SQS), ADR-0024(Membership·Role은 제품, 상업 Entitlement는 Commerce. 검토 중이며 발효 전), ADR-0025·0026(Relational-first 설계, DynamoDB-first Runtime, Proposed), shared-ai-architecture ADR-0001~0009.
- 이 계약이 필요 없는 것: 사용자가 자기 AI로 부르는 Dev AI 커스텀 MCP의 일반 도구는 이 계약을 기다리지 않는다. 플랫폼이 모델 비용을 내는 도구를 열 때만 선행 조건이다.

### 절별 효력

지금은 모든 절이 제안이다. 아래 표는 각 ADR이 발효된 뒤 어느 절이 효력을 갖는지 정한다. 발효는 ADR의 문서 상태가 accepted로 바뀌고 그 내용이 `main`에 병합된 때다. 발효 뒤에도 이 문서는 구현 위임, AWS 리소스 생성, 유료 호출을 승인하지 않는다.

| 효력 조건 | 절 |
|---|---|
| ADR-0028 발효 | §5 전체(`GateRef`·`GateRequest`·`GateOutcome`·`NormalizedUsage`·`CloseOutcome` 값 형식을 포함한다. `UsageGatePort` 선언과 Runtime이 이 포트를 부르는 순서는 제외, §5.1은 L3·L4만), §6의 Commerce 표와 그 아래 Commerce 규칙, §7.1, §9.2, §9.4의 예약 행(사용자 몫·원가 기록·Commerce 회수 규칙), §9.5의 예약·되돌림 행, §14.1, §14.2, §14.3의 예약·사용량·원가 행, §14.10 전체(변환 코드는 Shared AI가 소유한다) |
| ADR-0029 발효 때까지 제안 | §5의 `UsageGatePort` 선언(인터페이스와 함수 4개. 값 형식은 윗줄)과 Runtime이 이 포트를 부르는 순서, §5.1의 나머지, §6의 `ai_*` 표와 그 아래 실행 규칙, §7.2, §8의 Shared AI v2, §9.1, §9.5의 접수·재조회 행, §9.6, §14.3의 실행 행과 요청 키·실행 항목·결과 본문의 보관 규칙 |
| 두 ADR로도 효력이 생기지 않음 | §8의 Commerce 내부 HTTP(첫 범위에서 열지 않는다), Credit·구독·Webhook 항목, §14.9, §14.11 |

표에 없는 절은 배경과 설명이다. 표에 있는 절과 다르면 표에 있는 절을 따른다.

## 0. 결론

**해결할 문제.** 서버가 비용을 내는 AI 기능을 세 제품(Dev AI, Finance, Carelog)에 열려면 세 가지가 필요한데 지금은 없다.

1. 누가 어떤 고비용 기능을 쓸 수 있는지 판정하는 공통 정본(Entitlement).
2. 약속한 횟수·잔액을 넘기지 않고, 결과를 못 받으면 차감하지 않고, 두 번 차감하지 않는 기록(Usage·Quota·Credit).
3. 중복 요청·크래시·응답 유실에도 "실행됐는지, 비용이 나갔는지"를 답할 수 있는 실행 상태(Agent Runtime).

**제안.**

- 새 서비스·저장소·프레임워크를 만들지 않는다. `platform-core` 안에 Gradle 모듈 `:commerce`를 추가하고 기존 `:shared-ai`를 확장한다.
- DynamoDB 테이블은 2개다. Commerce용 1개, 실행 상태용 1개. 큐는 추가하지 않는다.
- 모든 허용·차감 판정은 DynamoDB 조건부 트랜잭션으로 동기 처리한다. Outbox와 SQS는 판정 경로에 넣지 않는다.
- 첫 구현 대상은 Finance 일반 분석 1건이고, 사용 단위는 횟수(Quota)다. Credit 원장은 같은 틀에 나중에 추가한다.
- 기존 Dev AI `GRANTED`는 그대로 둔다. Commerce로 복사하거나 옮기지 않는다.

**버리는 것.** 자동 재시도로 얻는 성공률, 캐시로 얻는 판정 지연 단축, 제품 간 공용 지갑(Owner가 정하기 전까지).

**발효 전 상태.** Owner는 2026-12-22에 첫 구현 범위와 유예 부분 해제 후보의 작성을 승인했다. 유예를 실제로 푸는 ADR-0028은 아직 제안이다. ADR-0028이 발효되고 구현이 위임되기 전에는 `:commerce` 코드를 시작하지 않는다(§12).

## 1. 현재 상태와 Gap

| 영역 | 분류 | 사실 |
|---|---|---|
| Dev AI 접근 자격(`devAiAccess=GRANTED`) | 구현 완료 | DynamoDB `account_status`가 정본. 이메일 인증을 마칠 때와 Google 신규 가입 때 자동 부여한다(DEC-182, `platform-services` dev 54b39f2). 인증 전에 회수한 계정은 인증해도 자격을 얻지 않는다(5db629b). 운영자 부여는 예외 복구와 재부여에 쓴다. DEV 배포 여부는 확인하지 않았다. 계약 정본은 인증 계약 §3.10 |
| Dev AI 자격 운영 절차 | 부분 구현 | 부여·회수 운영 절차의 보완 사항은 별도 티켓으로 다룬다 |
| 상업 Entitlement | 설계만 존재 | ADR-0012·0024에 소유 경계만 있다. 코드·테이블 없음 |
| Usage 기록 | 부분 구현 | 모델 호출 1건의 토큰 수(`ModelUsage`)만 있다. 계정별 기록 없음 |
| Quota·Credit·구독·결제 | 미구현 | Finance 제품 정책 초안만 있다 |
| Shared AI 실행 | 부분 구현 | 동기 1회 호출, Skill Registry, 근거 구조. 상태 저장·중복 방지·취소·Tool 승인 없음 |
| 공통 DynamoDB 트랜잭션 모듈 | 구현 완료 | `:foundation-dynamo`. 공통 Outbox 모듈(`:foundation-outbox`)만 쓴다. 앱과 기능 모듈은 아직 쓰지 않는다 |
| 공통 Outbox | 부분 구현 | 공통 모듈(`:foundation-outbox`)에 발행 중계 실행기(`OutboxRelayRunner`)와 실패 건(DEAD) 조회·운영자 재처리(`listDead`·`requeueDead`)가 있다(RPL-599, `platform-services` dev 5db629b에서 확인). 자동 재처리는 없다. 앱(`:app`)에는 연결되지 않았다. 앱 연결, 재처리 운영 절차, SQS 연결은 후속이다. 그 전에는 소비자 연결을 완료로 보지 않는다 |
| SQS | 부분 구현 | Audit용 Terraform만 있고 기본 꺼짐 |
| oh-my-ai-fe, AWS 실제 배포 상태 | 확인 불가 | 저장소 미부착, 조회 권한 밖 |

기존 계약과 어긋나는 곳:

| # | 내용 | 처리 |
|---|---|---|
| C1 | Commerce 구현은 유예가 현행(ADR-0017) | 새 ADR(Proposed)과 Owner 승인이 먼저 |
| C2 | DEC-119(Aurora 정본)는 현행이 아니다. 현행은 DynamoDB `account_status` | 이 문서는 현행만 인용. DEC-119·DEC-154 표기 정리는 별도 문서 정리 작업 |
| C3 | 두 번째 제품 자격의 저장 형태가 DEC-120과 전환 설계 문서에서 다르다 | DEC-120 우선. 상업 Entitlement는 `account_status`에 넣지 않는다 |
| C4 | Shared AI 실행 위치(ECS·Lambda)가 ADR-0026에 비어 있다 | 전용 Lambda 후보 우선, ECS는 로컬·회귀용(§12, ADR-0029 §2.5) |
| C5 | 공통 모델은 "항상 있는 기본 권한"을 전제하지 않는다 | 기본 자격을 코드에 넣지 않고 Grant로만 부여. 제품 정책과의 정합은 제품 문서에서 확인 |
| C7 | ADR-0024는 상업 Entitlement를 "개인 BillingSubject 기반"으로 적는다. 이 설계는 자격 키를 계정으로 둔다 | 이 설계의 제안이다. 두 문장을 잇는 규칙은 ADR-0028 §3.3이 정본이다 |
| C6 | Finance v1 클라이언트는 응답 필드가 정확히 일치해야 받는다 | 새 필드는 HTTP v2 계약에만 추가 |

## 2. 요구사항과 사용 사례

기능 요구:

- R1. 가입·이메일 인증·로그인만으로는 어떤 고비용 기능도 열리지 않는다. Commerce 기능 이용 자격에 대한 요구다. Dev AI 제품 이용 자격은 이메일 인증 뒤 자동 부여되는 다른 자격이다(ADR-0028 §3.2).
- R2. 자격은 계정·제품·기능 단위로 부여·만료·회수되고, 모든 변경에 행위자와 사유가 남는다.
- R3. 서버가 비용을 내는 실행은 시작 전에 몫을 예약하고, 결과가 저장되면 정산, 결과가 없으면 해제한다.
- R4. 같은 요청은 한 번만 실행되고 한 번만 차감된다.
- R5. 사용자 사용량(건수)과 내부 원가(토큰·통화)는 다른 기록이다.
- R6. 사용자가 자기 AI 구독으로 MCP를 부르는 경로는 예약·원가 기록을 만들지 않는다. 호출 수만 근사 집계한다.
- R7. 저장소 장애 때 고비용 기능은 거부하고, 비용이 없는 기존 기능은 유지한다.

비기능 요구:

- 판정은 강한 일관성 읽기와 조건부 쓰기로만 한다. 캐시 없음.
- 상시 서버를 전제하지 않는다. 실행과 데이터, 회수 작업 모두 Lambda와 DynamoDB On-demand가 기준이다. 현행 ECS는 로컬·회귀 확인용이다(§4).
- 관계형 모델로 먼저 설계하고 DynamoDB 물리 모델로 옮긴다. 나중에 관계형으로 이전할 수 있게 원장은 추가 전용으로 둔다.

첫 사용 사례:

| 순서 | 사례 | 비용 주체 | 사용 단위 |
|---|---|---|---|
| 1 | Finance 일반 분석 | 플랫폼 | 완료된 분석 1건 |
| 2 | Dev AI 고비용 도구(예: 벡터 검색) | 플랫폼 | 호출 1건 |
| 3 | Dev AI 일반 MCP 도구(사용자 자기 AI) | 사용자 구독 | 집계만, 예약 없음 |
| 보류 | Carelog AI | — | 실제 환자 데이터 사용은 금지 유지 |

## 3. Capability Map과 책임

| 책임 | 답하는 질문 | 소유·정본 | 하면 안 되는 일 |
|---|---|---|---|
| Identity 계정 상태 | 계정이 살아 있는가 | Identity `account_status` | 요금·한도 판단 |
| 제품 접근·Membership·Role | 이 제품·조직·자료에 들어올 수 있는가 | 각 제품. Dev AI만 Identity `devAiAccess` | 유료 여부로 역할 부여 |
| Entitlement | 이 고비용 기능을 지금 쓸 자격이 있는가 | `:commerce` entitlement | 제품 접근 허용, 자료 소유권 판단, 남은 횟수 계산 |
| Usage 예약·Quota·Credit | 이번 실행 몫이 남았는가 | `:commerce` usage·credit | 자격 부여, "분석 완료" 판단 |
| Subscription·Payment | 약정이 살아 있는가, 돈을 받았는가 | `:commerce` subscription(나중). 결제 사실은 Provider | 요청 시점의 허용 판단 |
| 실행 상태 | 실행됐는가, 모델에 보냈는가, 결과가 있는가 | `:shared-ai` 포트, `:app` DynamoDB 어댑터 | 사용자 차감 규칙, Credit 환산 |
| 토큰 사용량 | 호출 1건에 몇 토큰인가 | `:shared-ai` 호출 기록 | 통화 환산의 확정 |
| 원가 | 우리가 얼마를 냈는가(계산값) | `:commerce` 원가 기록. 확정액은 Provider 청구서 | 사용자 차감 |
| 감사 | 누가 무엇을 바꿨는가 | 변경과 같은 트랜잭션의 감사 항목 | 판정 입력 |

## 4. 시스템 구조

```text
[Product BE / Dev AI MCP Lambda]
   1 토큰 검증 · 2 계정 ACTIVE · 3 제품 접근/Role · 4 자료 소유권     (제품 소유)
        │  accountId, productId, tenantRef, requestId
        ▼
[Shared AI Runtime]  ── 포트 ──▶ [:app 어댑터] ──▶ [:commerce]
   5 실행 접수(요청 키 중복 판정)
   6 Usage 예약  = 자격 판정 + Quota/Credit 예약 (한 트랜잭션)
   7 모델 호출 직전 재확인(취소 요청, 남은 시간, 다단계면 계정·제품 접근·자격)
   8 호출 허가(CALL_PERMITTED) 선기록 → 모델 호출 → 결과 확정 + "정산 대기" 동시 기록
   9 정산 또는 해제 (멱등), 원가 기록
        ▼
  10 (소비자가 생기면) Outbox 이벤트 → 알림·리포트
```

단계별 저장소·트랜잭션·정본·복구:

| 단계 | 저장소 | 쓰기 단위 | 정본 | 실패 시 |
|---|---|---|---|---|
| 1~4 인증·계정·제품 접근·소유권 | Identity, 각 제품 | 없음(읽기) | Identity, 제품 | 거부. 확인 불가도 거부 |
| 5 접수 | 실행 상태 테이블 | 트랜잭션 1회(요청 키 + 실행 항목) | 실행 상태 | 성공으로 확인되지 않으면 답하기 전에 항상 요청 키를 강한 일관성으로 읽는다. 있으면 그 기록으로 답한다. 읽지 못하거나 결과를 모르는 쓰기가 남으면 503 `ACCEPTANCE_UNKNOWN`. 키가 없고 이번 쓰기가 명시 거절일 때만 503 `NOT_ACCEPTED`. 저장소 SDK 재시도 0회(§9.6) |
| 6 예약 | Commerce 테이블 | 트랜잭션 1회(§9.2의 동작 5개) | Commerce | 거절이면 `REJECTED`. 응답 불명이면 실행하지 않고 해제 대기 |
| 7 재확인 | 실행 상태(읽기), 다단계면 Commerce 판정 | 없음 | 각 소유자 | 실행하지 않고 해제 |
| 8 호출 | 실행 상태 테이블 | 조건부 트랜잭션 2회(호출 허가, 확정). 허가는 실행 항목 갱신과 `CALL#1` 생성, 확정은 실행 항목·`CALL#1` 갱신과 결과 항목 생성을 각각 한 트랜잭션으로 한다 | 실행 상태 | 호출 허가 뒤 응답을 모르면 결과 불명. 재호출 없음. 확정 쓰기의 응답을 잃으면 실행 항목을 다시 읽어 답한다. `INDETERMINATE`는 저장소에 그 상태가 기록된 것을 확인했을 때만 답한다(§9.6) |
| 9 정산·해제·원가 | Commerce 테이블 | 예약 닫기와 원가 기록은 각각 멱등. 둘 다 확인한 뒤에만 완료로 답한다(§5) | Commerce | 회수 작업이 같은 `usage`로 다시 부른다 |
| 10 이벤트 | 발행자 자신의 테이블 Outbox | 각 이벤트의 원인이 된 쓰기와 같은 트랜잭션 | 발행자 | 최소 한 번 전달. 판정에 쓰지 않는다 |

5·6·8·9는 서로 다른 API 호출이고 서로 다른 트랜잭션이다. 전체를 하나의 원자적 처리로 보지 않는다. 사이의 어긋남은 §9의 멱등 호출과 회수 작업이 메운다.

- `:shared-ai`와 `:commerce`는 서로 의존하지 않는다. `platform-core`의 경계 검사가 기능 모듈 간 의존을 막는다. `:shared-ai`가 자기 포트를 선언하고 `:app`이 Commerce 구현을 끼운다.
- 6단계가 자격과 한도의 유일한 허용 판정이다. 별도의 "자격 조회 후 실행"은 화면 안내용이고 실행 허가로 쓰지 않는다. 두 번의 호출로 나누면 그 사이에 회수가 끼어든다.
- 접수(5)를 예약(6)보다 먼저 한다. 예약 뒤 크래시해도 접수 기록이 남아 회수기가 예약을 찾는다.
- 재전송은 접수(5)에서 기존 상태·결과를 돌려주고 끝난다. 단, 인증된 주체와 요청 지문(Skill·범위·주체·계정·발급 시각·질문의 salt 포함 해시)이 저장된 값과 모두 같을 때만이다. 하나라도 다르면 409 `IDEMPOTENCY_CONFLICT`로 거부하고 결과를 주지 않는다. 이미 만들어진 결과는 자격이 끝나도 조회할 수 있으므로 재전송에는 1~4단계만 다시 적용한다. 재전송은 발급 시각부터 24시간까지만 받고, 지나면 저장소를 읽기 전에 `REQUEST_EXPIRED`로 거절한다(§9.6).
- 비동기·다단계 실행을 열면 비용이 드는 단계마다 2·3단계와 자격을 다시 확인한다. 접수 때의 허용을 저장해 재사용하지 않는다.

큐와 Outbox:

- 첫 구현에는 새 SQS 큐가 없다. ADR-0023의 사용 사례별 원칙에 따라, 소비자가 실제로 생길 때 큐를 따로 판단한다. Audit·Notification 큐와 합치지 않는다.
- Outbox는 리포트·알림 이벤트에만 쓴다. 잔액과 한도의 정확성은 Outbox에 의존하지 않는다.
- 만료 회수는 EventBridge 일정 → Lambda다. 이것은 새 인프라이므로 운영 승인 대상이다. **회수 작업이 돌기 전에는 새 접수·예약 스위치를 켜지 않는다.** 횟수 제한만 있는 1단계에도 적용한다. 회수 작업은 같은 `platform-core` 산출물을 쓰는 별도 실행 단위다. 새 서비스나 저장소는 아니다.

배치:

- 1단계는 기존 `:app` 산출물에 포함하고 기능 스위치 기본값을 꺼짐으로 둔다. 같은 산출물이 Identity Lambda에도 쓰이므로 필수다.
- 스위치는 둘로 나눈다. "새 접수" 스위치와 "회수·정산" 스위치다. 끌 때는 새 접수만 끄고 회수·정산·조회·거부 통보는 계속 돌린다. 함께 끄면 예약이 묶인다. 예약만 건너뛰고 실행하는 우회 설정은 두지 않는다.
- Dev AI MCP(Node Lambda)와 제품 BE는 테이블을 직접 읽지 않고 내부 HTTP API를 부른다.
- Shared AI의 목표 실행 위치는 Identity와 분리된 Shared AI 전용 Lambda 후보다(Owner 결정 2026-12-22). 저장소와 모듈, 산출물은 그대로 쓰고 실행 단위만 나눈다. 새 서비스·저장소를 만들지 않는다. 현행 Platform Core(ECS)에서의 실행은 로컬·회귀 확인용으로만 둔다. 운영 접수는 ECS에서 열지 않는다. 확정 기준과 ADR-0018과의 관계는 ADR-0029 §2.5에 있다.
- 정산은 어느 실행 환경에서도 "응답 뒤 같은 프로세스가 이어서 한다"에 기대지 않는다. Lambda는 응답 뒤 동결되고 ECS는 유휴 정지로 종료될 수 있다. 보장은 영속 상태, 멱등 정산, 회수 작업 세 가지다. 응답 뒤 즉시 정산은 지연을 줄이는 최적화일 뿐이다.
- 실행이 제한 시간·종료·크래시로 끊기면 `CALL_PERMITTED` 전은 `FAILED`(모델 호출이 허가되지 않았고 호출 항목도 없다), `CALL_PERMITTED` 뒤는 결과 불명으로 회수기가 끝내고 예약을 해제한다. ECS에서는 진행 중 실행을 유휴 판정에 반영하고 ADR-0018 §10의 격리 조건(AI 전용 제한 executor, 동시성 한도, Identity readiness 분리)을 지킨다. 전용 Lambda에서는 함수 제한 시간과 예약 동시성이 그 역할을 한다.
- Provider 제한 시간은 앞단 통합 제한 시간보다 짧게 잡는다. 지금은 둘 다 30초 근처라 결과 불명이 가장 자주 생기는 구성이다.
- 호출은 AWS SDK 직접 Invoke(제품별 Lambda alias)로 한다. Function URL은 쓰지 않는다(Owner 결정 2026-12-22, ADR-0029 §2.8). 서명은 AWS SDK Invoke가 쓰는 SigV4다. 기존 서비스 간 비밀값은 재사용하지 않는다(ADR-0019). Invoke 권한의 IAM 정책 변경은 운영 세션이 하며 별도 승인 대상이다.
- 서비스 인증은 "어느 서비스가 불렀는가"만 증명한다. 사용자·테넌트·제품 권한은 호출한 제품이 확인한 뒤 실행 맥락(`ExecutionContext`)으로 넘기고, 함수는 alias 고정표로 제품 입구와 `context.product`를 대조하고, 호출자 인증과 허가는 IAM이 한다. 서비스 인증이 통과했다는 사실로 사용자 권한을 추정하지 않는다.

### 4.1 호출 순서와 Provider 토큰 (소스 확인, 실행 확인 전)

순서: **접수 → 예약 → 호출 허가(`CALL_PERMITTED`) → SDK 호출(토큰 확보 → 모델 요청) → 기계 검증 → 확정 → 정산.**

- 토큰 준비 단계는 SDK의 공개 API가 아니다. 토큰은 모델 호출 안에서 확보된다. 그래서 `CALL_PERMITTED`는 "이제 나갈 수 있다"는 표시다.
- 전송 여부는 어댑터가 주입하는 공개 `HttpClient` 인터페이스의 감싸개에서 판정한다. 토큰 교환 요청과 모델 요청이 모두 이 객체를 지난다. 모델 요청을 넘기기 직전에 "나감"을 메모리에 표시한다.
  - 표시 전에 실패가 확정되면 호출 항목을 `disposition=NOT_SENT`, 원가 0으로 적는다.
  - 표시 뒤 응답이 없으면 `disposition=UNKNOWN`, 결과 불명이다.
  - 토큰 확보 중 프로세스가 죽어 표시를 잃으면 결과 불명으로 본다. 0을 추정하지 않는다.
- 401·403 판정은 예외 형식이 아니라 감싸개가 본 요청 종류와 상태 코드로 한다.
  - 모델 요청의 401은 SDK가 상태 코드 없는 예외로 바꾼다. 현재 매퍼로는 토큰 교환 실패와 모델 거부를 가를 수 없다.
  - 토큰 교환의 401은 상태 코드가 있는 예외다.
- SDK 재시도 기본값은 클라이언트를 직접 조립할 때 2회다. 동기·비동기 클라이언트 모두 재시도 0회를 명시하고 시험으로 고정한다(§9.1, ADR-0029 §2.10).
- 토큰 갱신 여유(`refreshBufferSeconds`)는 반드시 명시한다. 기본값은 1200초다. 토큰 수명이 그보다 짧으면 매 호출마다 다시 교환한다.
- 불변식: **실행 전체 제한 시간 < 토큰 갱신 여유 < 교환된 토큰의 실제 수명.** 실제 수명은 미확인이고 DEV에서 한 번 확인한다. 값은 `<설정>`이다.
- 캐시는 실행 환경의 메모리뿐이다. 파일·테이블·실행 상태에 저장하지 않는다.
- Lambda 호출(AWS SDK Invoke) 자체의 재시도는 0회다(ADR-0029 §2.8). 신원 토큰 발급의 세부 경로는 Provider 어댑터 설계에서 정한다.

## 5. 모듈과 포트

```text
platform-core/
  commerce/                 (신규, 기능 모듈. 의존은 :foundation-* 만)
    entitlement/            카탈로그, Grant, 판정
    usage/                  예약 상태 기계, Quota, 원가 기록
    credit/                 원장, 계정 (나중)
    subscription/           구독, Webhook (나중)
  shared-ai/                (확장) 실행 상태 기계, 포트 선언
  app/                      DynamoDB 어댑터, :shared-ai ↔ :commerce 연결 어댑터
```

`:shared-ai`가 선언하는 포트(Commerce 타입을 노출하지 않는다):

```kotlin
interface UsageGatePort {
    fun reserve(request: GateRequest): GateOutcome
    fun settle(ref: GateRef, executionId: String, usage: List<NormalizedUsage>): CloseOutcome
    fun release(ref: GateRef, executionId: String, reason: ReleaseReason, usage: List<NormalizedUsage>): CloseOutcome
    fun reverse(ref: GateRef, executionId: String, reasonCode: String, usage: List<NormalizedUsage>): CloseOutcome
}
// GateRef(accountId, productId, featureKey?)  -- 실행 식별자와 함께 예약을 찾는다. 예약이 있으면 기능 키는 저장된 값을 쓴다. featureKey는 예약이 없을 때 닫힘 표식을 만드는 데 쓴다
// GateRequest(executionId, accountId, productId, featureKey, tenantRef, modelRef, provider, worstCaseInputTokens, worstCaseOutputTokens, expiresAt)
// GateOutcome : Reserved | NotEntitled | Exhausted(reason?: PERIOD | CONCURRENCY | ABUSE, resetAt?) | ModelNotPriced | AlreadyClosed | Unavailable
// NormalizedUsage : callSeq, modelRef, provider, billingScopeRef, disposition(NOT_SENT·RESPONDED·UNKNOWN), 측정 상태(확인됨·미확정), 과금 칸 4개(inputUncached, inputCacheRead, inputCacheWrite, output), 참고 합계. 금액 필드 없음. 호출 항목이 있으면 토큰 수를 몰라도 원소 1개다. 첫 기능은 0~1개
// CloseOutcome: Done | AlreadyDone | AlreadyClosed | Mismatch | Unavailable
//   Done·AlreadyDone·AlreadyClosed는 예약이 닫혔고 usage의 모든 호출 항목이 원가 기록에 있음을 확인한 뒤에만 돌려준다
// reasonCode는 코드 열거형만 받는다(자유 문장 금지)
```

`:commerce`가 제공하는 포트:

```java
interface EntitlementDecisionPort { Decision decide(AccountId a, ProductId p, FeatureKey f); }   // Allowed | Denied | Unavailable
interface EntitlementCommandPort  { GrantResult grant(GrantCommand c); RevokeResult revoke(...); }
interface UsageReservationPort    { reserve / settle / release / reverse }   // extend(예약 연장)는 첫 범위에서 제외
interface ModelCostRecorder       { void record(ModelCallCost cost); }
interface ExecutionOutcomePort    { ExecutionOutcome find(String executionId); }   // Commerce → 실행 상태 조회, :app이 연결
```

통합에서 정한 규칙:

- `featureKey`는 서버가 `skillId`에서 찾는다. 호출자가 보낸 값을 쓰지 않는다.
- 예약 수량은 Commerce의 정책이 정한다. Runtime은 금액이 아니라 모델 정보와 최악 토큰 수(입력 상한·출력 상한)를 넘기고, 그 토큰 수로 최악 원가를 추정하는 일은 Commerce가 한다.
- Commerce는 `modelRef`·`provider`로 단가 버전을 찾는다. 단가표의 키는 설정된 모델명과 같다. 찾은 단가 버전은 예약에 `price_version`으로 고정하고, 원가 계산은 그 값을 쓴다.
- 단가표에 없는 모델은 `ModelNotPriced`로 거부한다. 예약을 만들지 않고 실행은 `REJECTED`, 정산은 `DONE`으로 끝낸다. 제품에는 `EXECUTION_FAILED`를 주고, 내부에는 설정 오류 경보를 남긴다. 차감과 원가는 없다.
- 기동 때 설정된 모델과 단가표를 대조해 빠진 모델을 미리 찾는다. 예약 뒤에 단가가 사라지면 정산은 성공으로 끝내고 원가는 `UNSETTLED_UNKNOWN`으로 남긴다.
- Runtime은 토큰 수만 넘긴다. 단가 버전 적용과 통화 환산은 Commerce가 한다.
- `Unavailable`은 `NotEntitled`와 다른 값이다. 둘 다 실행을 거부하지만 사용자 안내와 경보가 다르다.
- 호출 항목이 있으면 토큰 수를 몰라도 `NormalizedUsage` 원소 1개를 넘긴다. 측정 상태가 미확정이면 원가 항목은 `UNSETTLED_UNKNOWN`이다. 빈 목록은 호출 항목 자체가 없다는 뜻이고 원가 항목을 만들지 않는다. 전송되지 않은 것이 확인된 호출(`NOT_SENT`)은 원소 1개를 넘기고 0원 확정(`KNOWN`) 1건으로 남긴다. 확인되지 않은 0을 추정하지 않는다.
- `settle`은 사용자 몫을 차감으로 확정한다. `SUCCEEDED`일 때만 부른다. 그 밖의 종료는 `release`를 부르고, 발생한 토큰은 `release`의 `usage`로 넘겨 원가만 기록한다(§9.4 표).
- `reverse`도 `usage`를 받는다. 원가는 `(execution_id, call_seq)` 기준으로 한 번만 기록한다. 정산 전에 온 되돌림은 원가를 빠뜨리지 않고, 정산 뒤에 온 되돌림은 이미 기록된 같은 항목을 다시 쓰지 않는다(§14.7).
- 원가 기록은 예약 상태 변경과 별개로 멱등이다. 예약이 이미 닫혀 있어도 없는 호출 항목은 기록한다. 이미 있는 항목 때문에 정산·해제·되돌림이 실패하지 않는다(§9.6).
- `Done`·`AlreadyDone`·`AlreadyClosed`는 두 가지를 확인한 뒤에만 돌려준다. 예약이 닫혔고, 넘겨받은 `usage`의 모든 호출 항목이 원가 기록에 있다. 금액은 `UNSETTLED_UNKNOWN`이어도 된다.
- 원가 쓰기가 실패하면 예약이 닫혔어도 `Unavailable`을 돌려준다. 실행은 정산 대기로 남고 회수기가 같은 `usage`로 다시 부른다.
- 닫힘 표식처럼 저장된 `price_version`이 없으면 금액을 추정하지 않고 `UNSETTLED_UNKNOWN`으로 남긴다. `NOT_SENT`의 0원 확정은 그대로다.
- `Mismatch`는 호출한 내용과 저장된 예약이 맞지 않아 자동으로 고칠 수 없다는 뜻이다. 예약이 없는데 정산을 부른 경우와 `SETTLED`인데 해제를 부른 경우다. 차감과 횟수는 바꾸지 않고 경보를 남긴다. 넘겨받은 원가 항목은 같은 규칙으로 기록한다. 재시도 상한(`<설정>`)까지 풀리지 않으면 자동 호출을 멈추고 운영자가 처리한다.
- 기능 키는 `ai_execution`에 따로 저장하지 않는다. `reservationId`가 결제 주체·제품·실행 식별자로 만들어져(§7.1) 기능 키 없이 예약을 찾을 수 있고, 기능 키는 이미 예약에 저장돼 있기 때문이다. 넘겨받은 `featureKey`가 저장값과 다르면 저장값을 쓰고 경보를 남긴다.
- 정산·해제·되돌림에서 `skillId`로 기능 키를 찾지 못하면 `featureKey`를 비운다. 대응을 못 찾아도 닫기 호출은 한다. 이때 만드는 닫힘 표식의 기능 키도 비울 수 있다. 예약할 때는 기능 키가 필수다.

### 5.1 제한 시간의 순서 (값은 설정, 초 단위 수치는 측정 뒤 정한다)

| 구간 | 의미 | 값 |
|---|---|---|
| T1 | 토큰 준비(신원 토큰 발급 + 교환) | `<설정>`. 넘으면 호출 전 실패. T3 안에서 쓴다 |
| T2 | 모델 호출 1회 | `<설정>`. 실제 값은 T3의 남은 시간에서 확정 쓰기 여유를 뺀 값 이하. 넘으면 결과 불명 |
| T3 | 실행 전체(접수·예약·T1·T2·확정 포함). 넘으면 작업자가 스스로 멈춘다 | `<설정>` |
| T4 | 함수 제한 시간 | `<설정>`. T3 + 종료 유예 |
| T5 | 제품 서버 → Shared AI 호출 전체 | `<설정>`. SDK Invoke 1회의 전체 제한(시도 1회) |
| T6 | 제품 서버의 사용자 요청 처리 | `<설정>`. 앞단 제한 시간 안 |
| T7 | 사용자 화면 | `<설정>`. 끊기 전에 "확인 중"으로 넘어간다 |
| L1 | 실행 임대 | `<설정>`. T3 + 종료 유예 + 시계 오차보다 길게 |
| L2 | 회수 주기 | `<설정>`. 회수 실행 단위 1개가 실행 회수 → 예약 회수 순서로 돈다 |
| L3 | 예약 만료 | `<설정>`. L1보다 길게 |
| L4 | 예약 확인 기한(`UNKNOWN → EXPIRED`). `UNKNOWN`에 들어간 시각부터 센다 | `<설정>`. 회수 재시도 구간보다 길게 |
| L5 | 제품의 조회 폴링 상한 | `<설정>`. L1 + L2보다 길게 |
| L6 | 결과 재조회·거부 통보 기한(`result_expires_at`) | 확정 시각부터 24시간. 민감정보 제품은 더 짧게 |
| W1 | 재전송 허용 기간. `requestIssuedAt`부터 센다 | 24시간 고정(Owner 결정 2026-12-22) |
| W2 | 허용 시계 오차 | `<설정>` |
| W3 | 요청 키 보존 기간. 정산 완료(`DONE`)부터 센다 | `<설정>`. W1 + W2 + T3보다 길게 |

- 설정 검증으로 고정할 순서: `T1 < T2 < T3 < T4 < T5 < T6 < T7`, `T3 < L1 < L3`, `L1 + L2 < L5 < L6`, `T3 < 토큰 갱신 여유`, `W1 + W2 + T3 < W3`, `L6 < 실행 항목 보존 기간 ≤ W3`. T3를 더하는 이유는 발급 시각을 확인한 뒤 접수 쓰기까지 걸리는 시간도 덮기 위해서다. 이 순서를 어기는 설정은 기동을 거부한다.
- 결과 불명 뒤 새 요청이 막히는 기간은 L1 + L2 정도다. 화면은 "확인 중"에서 새 요청 버튼을 막는다.
- 확정 뒤 T3에 시간이 남으면 응답 전에 정산을 한 번 시도한다. 실패하거나 시간이 없으면 정산 대기로 두고 응답한다. 응답 뒤에 일을 남기지 않는다.

## 6. 논리 데이터 모델 (관계형 기준)

```text
entitlement_grant(grant_id PK, account_id, product_id, feature_key, source_type, source_ref,
                  limit_policy_key, valid_from, valid_until NULL, status, revoked_at, revoked_reason, version)
  UNIQUE(account_id, product_id, source_type, source_ref, feature_key)
entitlement_audit(audit_id PK, account_id, product_id, grant_id, action, operator_ref, reason_code, at)

billing_subject(billing_subject_id PK, account_id UNIQUE, type)   -- 첫 범위는 개인뿐

usage_reservation(reservation_id PK, billing_subject_id, product_id, feature_key, window_id, unit, amount, price_version, origin,
                  execution_id, request_hash, state, close_reason NULL, tombstone, entitlement_revision, expires_at, unknown_since NULL, closed_at)
-- 닫힘 표식(tombstone)은 window_id·price_version이 비어 있고, feature_key도 비어 있을 수 있다
quota_window(billing_subject_id, product_id, feature_key, window_id, used, held, occupied, starts, indeterminate, reversals)  PK(앞 4개)
-- occupied = used + held (§7.1·§9.2와 같다)
concurrency_slot(billing_subject_id, product_id, feature_key, in_flight)  PK(앞 3개)   -- 기간 없음. 물리 키 INFLIGHT#<featureKey>, 논리 이름 concurrency_slot
model_call_cost(execution_id, call_seq, cost_kind, model_ref, provider, billing_scope_ref, input_uncached, input_cache_read, input_cache_write, output,
                reference_total NULL, price_version, cost_pico NULL, cost_status, disposition, cost_bearer, channel, reconciled_at NULL)  PK(execution_id, call_seq)
-- reconciled_at: 청구 기간 대사를 마감한 시각. 보존 기간은 이때부터 센다(§14.3)
-- cost_kind: LLM | KNOWLEDGE | TOOL. call_seq는 cost_kind와 무관하게 실행 안에서 유일하다(§14.6)
-- 과금 칸 넷은 서로 겹치지 않는다(§14.10). billing_scope_ref는 비밀이 아닌 프로젝트 식별 코드다
-- cost_status: KNOWN | UNSETTLED_UNKNOWN | ADJUSTED_KNOWN | ADJUSTED_ZERO. UNSETTLED_UNKNOWN에서만 한 방향으로 보정한다. ZERO_REJECTED는 과금 근거를 확인하기 전까지 쓰지 않는다

credit_account(billing_subject_id, product_id, available, reserved, ledger_seq, version)      -- 나중
credit_ledger(billing_subject_id, product_id, seq, type, delta, balance_after, ref, actor, reason)  -- 추가 전용
subscription(provider, provider_subscription_id PK, billing_subject_id, product_id, state, period_end)  -- 나중

ai_execution(execution_id PK, product_id, tenant_ref, principal_ref, account_id, skill_id, request_key_hash UNIQUE,
             request_issued_at, request_salt, request_hash,
             state, call_phase, settlement, product_rejected, fence, lease_until, usage_status,
             mismatch_retry_count, result_expires_at, created_at, closed_at)
ai_request_key(request_key_hash PK, execution_id, account_id, principal_ref, request_salt, request_hash, created_at)
-- 실행 항목이 먼저 지워져도 같은 요청인지 대조할 값을 요청 키에 함께 둔다
ai_model_call(execution_id, call_seq, model_ref, provider, billing_scope_ref, input_uncached NULL, input_cache_read NULL, input_cache_write NULL, output NULL,
              reference_total NULL, measure_status, disposition)
ai_result(execution_id PK, payload, expires_at)
```

- `ai_model_call`은 `NormalizedUsage`를 다시 만들 수 있는 열을 가진다(`measure_status`는 확인됨·미확정). 회수기는 이 기록으로 정산·해제·되돌림 호출의 usage를 만든다(§5).
- 자격 키는 `account_id`다. 운영자·베타 부여에는 결제 주체가 없다.
- 사용량·잔액 키는 `billing_subject_id`다. 첫 범위는 개인 결제 주체뿐이고 계정과 1:1로 둔다. 1:1은 이 설계의 제안이다(ADR-0024는 논리 참조라고만 적는다). 조직 결제는 범위 밖이다.
- 계정과 결제 주체의 연결은 `billing_subject` 매핑이 정본이다. `account_id` 유일 조건으로 한 번만 만들고, 예약 전에 강한 일관성으로 읽는다. 운영자·베타 부여로 시작한 계정도 첫 예약 전에 같은 방식으로 만든다. 동시에 두 요청이 와도 조건부 생성에서 하나만 이기므로 한도 항목이 둘로 갈라지지 않는다. 해제나 되돌림이 예약보다 먼저 와서 매핑이 없으면 같은 조건부 생성으로 만든 뒤 닫힘 표식을 쓴다.
- 요청 키는 재전송 허용 기간(24시간)과 허용 시계 오차, 실행 전체 제한 시간(T3)을 더한 것보다 길게 보관하고(§5.1), 삭제 기한을 실행 항목보다 이르게 두지 않는다. 실행 항목과 요청 키는 정산 완료 기준으로 삭제 기한을 붙이고, 예약과 원가 기록은 대사 완료 기준으로 붙인다(§14.3).
- 겹치는 Grant는 더하지 않는다. 무효한 Grant(회수됨, 유효 구간 밖)를 먼저 뺀다. 남은 것 중 한도 정책의 명시적 순위가 가장 높은 하나를 쓰고, 순위가 같으면 `grantId` 순으로 앞선 것을 쓴다.
- 모든 닫기·되돌림은 예약에 저장된 `window_id`·`feature_key`·`amount`만 쓴다. 닫는 시각이나 그때의 설정으로 다시 계산하지 않는다.
- `window_id`의 월은 한국 시간(KST) 달력월이고 기준 시각은 예약 시각이다(Owner 결정 2026-12-22). 저장 키라 나중에 바꾸기 어렵다.
- 회수는 되돌리지 않는다. 다시 부여하려면 새 출처 번호로 새 Grant를 만든다.
- 단위는 모두 정수다. 원가는 pico-USD와 단가 버전으로 적는다.
- 질문 원문은 저장하지 않는다. 결과 보관은 §14.3을 따른다(기본 24시간).

## 7. DynamoDB 물리 설계

### 7.1 `<env>-platform-commerce` (On-demand, PITR, 삭제 방지)

| 항목 | pk | sk |
|---|---|---|
| 자격 HEAD | `ENT#<accountId>#<productId>` | `HEAD` (`revision`) |
| Grant | 위와 같음 | `GRANT#<featureKey>#<grantId>` |
| 출처 유일성 | 위와 같음 | `SRC#<sourceType>#<sourceRef>#<featureKey>` |
| 자격 감사 | 위와 같음 | `AUDIT#<시각>#<auditId>` |
| 결제 주체 매핑 | `ACCT#<accountId>` | `BS` (`billingSubjectId`, 생성 조건 `attribute_not_exists(pk)`) |
| Quota | `BS#<billingSubjectId>#P#<productId>` | `QUOTA#<featureKey>#<windowId>` (`used`, `held`, `occupied`, `starts`, `indeterminate`, `reversals`) |
| 동시 실행 | 위와 같음 | `INFLIGHT#<featureKey>` (`in_flight`). 기간 없음 |
| 예약 | 위와 같음 | `RSV#<reservationId>` |
| Credit 계정·원장·업무 키 (나중) | 위와 같음 | `CREDIT` / `LED#<seq>` / `OP#<operationId>` |
| 원가 | `COST#<executionId>` | `CALL#<callSeq>` |
| 구독·Webhook (나중) | `SUB#…` / `WH#…` | `META` |

- GSI는 희소 `due-index` 1개다. 회수할 예약, 처리할 Webhook, 일별 원가, (발행 중계가 생긴 뒤) Outbox 대기를 접두사로 나눈다.
- `reservationId`는 길이를 붙인 `billingSubjectId`·`productId`·멱등 키의 SHA-256이다. Runtime을 거치는 실행은 멱등 키로 `executionId`를 쓴다. Runtime을 거치지 않는 호출자는 자기 `requestId`를 쓴다.
- 조건식은 산술을 지원하지 않는다. Quota는 `occupied`(used+held)를, Credit은 `available`을 저장해 비교한다.
- TTL로 자격 만료를 처리하지 않는다. TTL 삭제는 시각을 보장하지 않는다.
- 백업 시점 복원을 하면 그 뒤의 회수가 사라진다. 복원 절차는 트래픽 차단 → 복원 → 감사 기록 기준으로 회수 재적용 → 재개 순서다. 회수 기록의 사본을 테이블 밖에도 둔다.
- `ClientRequestToken`은 10분만 유효하므로 업무 멱등에 쓰지 않는다. 항목 존재 조건으로 보장한다.
- 자격 확인과 예약을 한 트랜잭션으로 묶을 수 있는 조건: 같은 AWS 계정·리전의 테이블, 동작 100개 이하, 요청 4MB 이하, 한 항목에 동작 1개, 인덱스가 아닌 기본 키로 지정. 예약 트랜잭션에서 자격 HEAD는 확인만 하고 고치지 않는다. 부여·회수 트랜잭션은 HEAD의 `revision`을 올린다(§9.3 회수 경합 방어의 근거). 전역 테이블 간에는 묶을 수 없다.
- 원가 단위 pico-USD의 근거: 단가는 "토큰 100만 개당 USD"로 공시되므로 토큰 1개 단가는 `USD × 1,000,000` pico-USD 정수가 된다. 공시 단가가 소수 6자리 이하이면 손실이 없다. 호출 1건(토큰 1천만 개 가정)의 원가는 부호 있는 64비트 정수 한도에 3자릿수 이상 여유가 있다. 기간 합계는 약 920만 USD에서 넘치므로 합계는 임의 정밀도(DynamoDB Number 38자리, 코드는 BigInteger)로 계산하고 곱셈은 넘침 검사를 한다. JavaScript에서는 문자열이나 BigInt로 다룬다. 실제 단가표는 구현 때 Provider 공시와 대조해 단가 버전으로 고정한다.

### 7.2 `<env>-platform-ai-execution` (On-demand, 삭제 방지)

| 항목 | pk | sk |
|---|---|---|
| 실행 | `EXEC#<executionId>` | `META` |
| 모델 호출 | 위와 같음 | `CALL#<seq>` |
| 결과 | 위와 같음 | `RESULT` |
| 요청 키 | `REQ#<sha256(productId, tenantRef, requestId)>` | `REQ` |

- 희소 GSI `due-index` 1개(`KEYS_ONLY`). 진행 중이거나 정산이 남은 실행만 들어간다.
- 계정별 목록·통계 인덱스는 만들지 않는다. 리포트는 Commerce 기록에서 만든다.
- `RESULT`의 크기는 확정 쓰기 전에 검사한다. DynamoDB 항목 한도(400KB)를 넘으면 자르지 않고 `FAILED`로 끝낸다(§9.6).
- 백업 시점으로 복원하면 그 뒤의 요청 키가 사라진다. 새 접수를 끈 채 Commerce의 예약·원가 기록과 대조하고, 접수를 끈 시각부터 W1 + W2 + T3가 지난 뒤에만 접수를 다시 연다. 그 전에 열면 키가 사라진 요청이 다시 실행될 수 있다.

두 테이블을 한 트랜잭션으로 묶지 않는다. Shared AI가 Commerce 테이블 구조를 알게 되고 나중에 분리할 수 없기 때문이다. 어긋남은 §9의 복구 규칙으로 메운다.

## 8. API와 이벤트 계약

내부 HTTP(제품 BE, Dev AI MCP Lambda → Platform):

| API | 용도 | 비고 |
|---|---|---|
| `POST /internal/commerce/v1/entitlement-decisions` | 화면 표시·사전 안내 | 조회. 실행 허가가 아니다. 첫 범위에서는 열지 않음(§14.4) |
| `POST /internal/commerce/v1/usage-reservations` | Runtime을 거치지 않는 고비용 기능의 예약 | 자격 판정 포함. 아래 중복 응답 표를 따른다. 첫 범위에서는 열지 않음(§14.4) |
| `POST /internal/commerce/v1/usage-reservations/{id}/settle` · `/release` | 정산·해제 | 멱등. 첫 범위에서는 열지 않음(§14.4) |
| Shared AI 실행 HTTP v2 | 접수·실행·재조회·제품 거부 통보 | v1은 그대로 유지. 새 필드는 v2에만. 거부 통보는 실행이 `SUCCEEDED`이고 결과 보관 기간 안일 때만 접수한다(§9.5) |

예약 API의 중복 응답(Runtime을 거치지 않는 호출자 계약):

| 기존 예약 | 응답 | 호출자의 실행 |
|---|---|---|
| 없음 | `Reserved` | **이때만 실행한다** |
| 요청 지문이 다름 | `IDEMPOTENCY_CONFLICT` | 안 함 |
| 진행 중, 같은 `executionId` | `OWNED` | 같은 프로세스가 예약 응답을 못 받아 재시도한 경우에만 계속 |
| 진행 중, 다른 `executionId` | `IN_PROGRESS` | 안 함 |
| 정산됨 | `ALREADY_SETTLED` | 안 함. 저장된 결과를 준다 |
| 해제·만료됨 | `ALREADY_CLOSED` | 안 함. 새 `requestId`가 필요하다 |

- 호출자는 시도마다 새 `executionId`를 만든다. `requestId`를 `executionId`로 재사용하지 않는다. 재전송이 `OWNED`로 보여 두 번 실행되는 일을 막기 위해서다.
- 프로세스 재시작 뒤의 `OWNED`는 "아직 유료 호출을 안 했다"는 뜻이 아니다. 호출 여부를 기록하지 않는 호출자는 `OWNED`에서도 실행하지 않는다.

- `decision`이 정확히 `ALLOW`일 때만 허용한다. 시간 초과·해석 불가는 거부다.
- 사용자에게는 `FEATURE_NOT_ENTITLED`만 준다. 상세 사유와 `revision`은 내보내지 않는다.
- MCP에서는 자격 거부에 HTTP 401을 쓰지 않는다. 401은 재인증 신호다. 도구 결과의 오류로 돌려준다.
- 호출자가 다른 제품의 기능을 물으면 거부한다. 호출자 신원에서 제품을 정하고 요청 본문을 믿지 않는다.

Shared AI 실행 HTTP v2 (경로 접두 `/internal/shared-ai/v2`; v1은 local/test 회귀 기준으로 그대로 둔다):

- 호출은 AWS SDK 직접 Invoke(제품별 alias)이며 Function URL은 쓰지 않는다(Owner 결정 2026-12-22). 호출 인증·제품 식별·검증 책임은 ADR-0029 §2.8이 정본이다. 아래는 본문 계약만 정한다. Invoke의 `StatusCode` 200은 함수 성공이 아니다. 판정 순서는 SDK 예외 → `FunctionError` → 응답 봉투 해석 → 봉투의 `statusCode`다. 봉투가 없거나 해석할 수 없으면 확인 중이다. 숫자 상태 코드는 봉투의 `statusCode` 값이다.
- Invoke 본문은 `{operation, body}`다. 경로가 없으므로 대상 번호도 본문에 넣는다. 아래 HTTP 경로는 로컬·회귀 시험에서 쓰는 같은 작업의 이름이다.

| `operation` | `body` 필수 필드 | 하는 일 |
|---|---|---|
| `EXECUTE` | `requestId`, `requestIssuedAt`, `skillId`, `input`, `context{contextVersion, product, accountId, tenantRef, principalRef}` | 접수와 실행 |
| `LOOKUP` | `requestId`, `context{contextVersion, product, accountId, tenantRef, principalRef}` | 조회만 |
| `REJECT` | `executionId`, `reasonCode`, `context{contextVersion, product, accountId, tenantRef, principalRef}` | 제품 거부 통보 |

- 필수 필드가 없거나 형식이 틀리거나 `contextVersion`이 지원하지 않는 값이면 저장소를 읽기 전에 400 `INVALID_REQUEST`로 거절한다. 표에 없는 `operation`도 같다.
- 실행 요청 `EXECUTE`(`POST /executions`)
  - 본문: `requestId`, `requestIssuedAt`, `skillId`, `input`, `context{contextVersion, product, accountId, tenantRef, principalRef, authorityRef?, resourceRefs?}`, `resultRetentionSeconds?`(기본보다 짧게만).
  - `requestIssuedAt`은 UTC 시각이다. 제품 서버가 요청 번호를 처음 만들 때 한 번 정하고 함께 저장한다. 다시 보낼 때 새로 찍지 않고 처음 값을 보낸다. 새로 찍으면 지문이 달라 409로 거절된다. 요청 키가 지워진 뒤에는 서버가 새로 찍은 시각을 알아낼 수 없다. 그래서 처음 값을 보내는 것은 제품이 반드시 지킬 조건이고, 연결 전에 제품 쪽 시험으로 확인한다.
  - 본문에 넣지 않는 것: 기능 키, 한도, 플랜, 비용 주체, 모델 이름, 사용자 토큰.
  - `context.product`와 `context.accountId`는 필수다. 함수가 alias 고정표로 정한 제품과 `context.product`를 대조한다. `principalRef`는 불투명 참조로 둔다.
  - 응답 200: `executionId`, `requestId`, `status`, `result?`, `resultState`(`SUCCEEDED`일 때만), `resultExpiresAt?`, `errorCode?`, `replayed`.
  - 24시간 안에 같은 요청 번호의 실행 요청이 다시 와도 새로 실행하지 않는다. 기존 기록을 `replayed=true`로 답한다. 24시간이 지나면 `REQUEST_EXPIRED`로 거절한다.
- 조회 전용 `LOOKUP`(`POST /executions/lookup`)
  - 본문: 위 표와 같다. 실행 입력은 보내지 않는다. 이 API가 복구의 유일한 수단이다. `GET /executions/{id}`는 만들지 않는다.
  - 어떤 경우에도 실행·예약을 만들지 않는다. 응답 모양은 실행 요청과 같다.
  - 판정 순서: alias 고정표 → 저장된 제품·테넌트·주체·계정 일치(다르거나 요청 키가 없으면 404) → 실행 항목 없음(`EXPIRED`) → 거부 표시(`WITHHELD`) → 기한(`EXPIRED`) → 결과.
  - 제품은 조회 전에 계정 상태·워크스페이스 소속·자료 접근권·보관 기간을 매번 확인한다. 이용 자격은 다시 보지 않는다(§12).
- 제품 거부 통보 `REJECT`(`POST /executions/rejection`)
  - 본문: 위 표와 같다. `executionId`는 본문으로 받는다. `reasonCode`는 코드 열거형만 받는다.
  - 응답 200 `REJECTION_ACCEPTED`(처음이든 재전송이든). 사유가 다른 재전송도 첫 사유를 유지하고 200으로 답한다. 이미 접수된 거부의 재전송은 결과 보관 기간과 무관하게 200으로 답한다.
  - 409 `EXECUTION_NOT_FINAL`·`REJECTION_NOT_APPLICABLE`·`REJECTION_WINDOW_CLOSED`, 404(없음·주체 불일치).
  - 접수는 한 번의 트랜잭션이다. 실행 상태가 `SUCCEEDED`이고 결과 보관 기간 안일 때만 접수하며, 결과 항목(`RESULT`)을 같은 트랜잭션에서 지운다. 대조는 제품·테넌트·주체·계정 넷이다.
- 결과 가용성 `resultState`: `AVAILABLE | EXPIRED | WITHHELD`. 실행 상태(`status`)와 따로 둔다. `resultState`는 실행이 `SUCCEEDED`일 때만 준다. 예외는 하나다. 요청 키만 있고 실행 항목이 없으면 `status` 없이 `resultState=EXPIRED`("결과 만료")로 답하고 실행하지 않는다.
- 제품에 주는 `errorCode`: `FEATURE_NOT_ENTITLED`, `QUOTA_EXHAUSTED`(`resetAt` 가능), `CONCURRENCY_LIMITED`, `ABUSE_LIMITED`, `EXECUTION_FAILED`, `EXECUTION_INDETERMINATE`, `RESULT_UNCONFIRMED`(상태 `RUNNING`과 함께, 확정 쓰기 응답을 잃고 다시 읽기도 실패한 경우, §9.6). `ModelNotPriced`와 사유를 정하지 못한 한도 거부는 `REJECTED`와 함께 `EXECUTION_FAILED`를 준다. 봉투의 `statusCode`는 `RUNNING` 답의 기존 값과 같은 200이다. Provider 인증·모델 실패의 세부 코드는 저장과 경보에만 쓰고 제품 응답에는 `EXECUTION_FAILED` 하나만 준다.
- Shared AI가 실행 기록이나 요청 키를 근거로 답하면 봉투의 `statusCode`는 항상 200이고 `status`와 `errorCode`로 판정을 말한다. 200 밖의 `statusCode`는 접수 전 거절과 `REJECT` 거절에만 쓴다(아래 표).

접수 전 거절(응답 봉투의 `statusCode`; AWS SDK 오류는 별도 표기):

| 응답 | 만든 쪽 | 뜻 | 호출 서비스 행동 |
|---|---|---|---|
| 403 (AWS SDK 오류) | AWS | 호출 권한 없음(IAM) | 그 호출 1건만 실행 전 거절(시도 1회일 때만 단정). 재시도 안 함. 설정 장애 경보 |
| 429 (AWS SDK 오류) | AWS | 함수 동시성 제한 | 그 호출 1건만 실행 전 거절(시도 1회일 때만 단정). 재시도 안 함. "잠시 후 다시" |
| 403 `SERVICE_PRODUCT_NOT_ALLOWED` | Shared AI | 이 입구(alias)는 이 제품의 입구가 아니다(고정표 불일치) | 경보 |
| 404 `FEATURE_DISABLED` 또는 대상 없음 | Shared AI | 기능 꺼짐 / 조회 대상 없음·주체 불일치(구분 안 함) | 조회 중이면 §9.6의 조회 규칙 |
| 400 `INVALID_REQUEST` | Shared AI | 필수 필드 누락·형식 오류·지원하지 않는 `contextVersion` | 버그로 취급. 재시도 안 함 |
| 410 `REQUEST_EXPIRED` | Shared AI | `requestIssuedAt`이 24시간보다 오래됐거나 허용 시계 오차를 넘는 미래. 저장소를 읽지 않았다 | 이번 호출은 실행되지 않았다. 앞선 호출의 결과를 모르면 조회. 다시 하려면 사용자가 새 요청 번호로 요청 |
| 409 `IDEMPOTENCY_CONFLICT` | Shared AI | 같은 번호, 다른 지문(발급 시각 포함)·주체 | 버그로 취급. 기존 결과를 주지 않는다 |
| 503 `NOT_ACCEPTED` | Shared AI | 이번 호출이 기록을 만들지 않았고, 답하기 직전 강한 일관성 읽기에서 요청 키도 없었다 | 같은 요청 번호로 진행 중이거나 결과를 모르는 다른 호출이 없을 때만 실패로 닫는다. 있으면 "확인 중" |
| 503 `ACCEPTANCE_UNKNOWN` | Shared AI | 접수 여부를 확인하지 못함 | "확인 중". 조회로 넘긴다 |
| 응답 없음·시간 초과·AWS SDK 오류의 5xx | — | 접수 여부를 모른다 | 확인 중. 조회. 실행 요청을 다시 보내지 않는다 |

- 접수 뒤의 저장소 장애(예: 예약 `Unavailable`)는 503이 아니라 200 `FAILED` + `EXECUTION_FAILED`다. 실행 기록이 있기 때문이다.
- Invoke 결과 해석: `FunctionError`·시간 초과·연결 끊김·AWS SDK 오류의 5xx는 호출자 쪽에서 "확인 중"이다(종료 상태 `INDETERMINATE`와 구분). 표에 없는 AWS 오류의 기본값도 "확인 중"이다. 같은 요청 번호로 조회한다. 성공이나 차감 없음으로 단정하지 않는다(ADR-0029 §2.8). `InvocationType`은 `RequestResponse`만 쓴다. 비동기(`Event`) 호출은 함수 오류 때 Lambda가 다시 실행하므로 쓰지 않는다.
- AWS 403·429의 범위: 이 응답은 받은 호출 1건에만 관한다. 실행을 시작하는 호출이 받았으면 그 호출로는 실행이 시작되지 않았다. 조회 호출이 받았으면 조회만 실패한 것이고 원래 실행은 계속 "확인 중"이다. 같은 요청 번호의 앞선 호출 결과가 불명인 상태에서 재전송이 받았으면 앞선 실행은 "확인 중"으로 둔다. 원래 실행을 실패나 차감 없음으로 바꾸지 않는다.
- 제품이 "접수되지 않음"으로 닫는 조건은 §9.6이 정본이다.

이벤트(Outbox, 소비자가 생기면):

| 이벤트 | 발행 시점 | 용도 |
|---|---|---|
| `entitlement.granted` / `entitlement.revoked` | 부여·회수 트랜잭션 | 알림, 리포트 |
| `usage.settled` / `usage.released` | 정산·해제 트랜잭션 | 리포트 |
| `ai.execution.finalized` | 실행 확정 트랜잭션 | 리포트 |

이벤트는 최소 한 번 전달이고 순서를 보장하지 않는다. 소비자는 `eventId`로 중복을 거른다.

## 9. 상태·동시성·장애 복구

### 9.1 실행 상태

```text
(없음) → ACCEPTED → RUNNING → SUCCEEDED | FAILED | INDETERMINATE
                  → REJECTED            (예약 거절)
                  → FAILED              (실행 시작 전 종료: 크래시, 예약 응답 불명)
         ACCEPTED·RUNNING → CANCELLED   (모델 호출 전. 첫 범위에서는 열지 않음)
보조: callPhase NONE → CALL_PERMITTED,  settlement NOT_REQUIRED | RESERVING | RESERVED | PENDING_SETTLE | PENDING_RELEASE | PENDING_REVERSE | DONE
```

- 취소는 첫 범위에서 열지 않는다. 취소를 받는 작업이 없으므로 아래의 취소 조건과 `CANCELLED` 전이는 나중에 열 때의 계약이다.
- 모델 요청이 나갈 수 있게 되기 직전에 `CALL_PERMITTED`를 먼저 쓴다. 그 뒤 크래시·시간 초과가 나면 다시 부르지 않고 `INDETERMINATE`로 끝낸다.
- `CALL_PERMITTED`는 "이제 나갈 수 있다"는 기록이지 전송됐다는 증거가 아니다. 실제 전송 여부는 호출 항목의 `disposition`으로만 말한다. `NOT_SENT`는 전송 지점에서 나가지 않았음이 확인된 경우(원가 0), `RESPONDED`는 응답을 받은 경우(성공·실패 모두), `UNKNOWN`은 나갔는지 처리됐는지 모르는 경우로 크래시의 기본값이다(원가 미확정). `CALL_PERMITTED` 뒤 응답이 없는 실행은 "호출 안 됨"과 "호출됐고 비용 발생"을 구분할 수 없으므로 결과 불명으로 다룬다. 응답이 없는 경우에는 `NOT_SENT`가 확인된 실패만 `FAILED`다. 응답을 받은 실패(`RESPONDED`)는 `FAILED`다.
- 회수기는 `fence`를 올려 마무리만 한다. 죽은 실행을 이어서 돌리지 않는다.
- 종료 상태는 바뀌지 않는다. 정정은 Commerce의 조정 기록으로 한다.
- 예약을 부르기 전에 `RESERVING`을 쓴다. 예약 응답을 모르면 실행하지 않고 `FAILED`와 `PENDING_RELEASE`로 끝낸다. 예약이 실제로 잡혔더라도 회수기가 해제한다.
- 쓰기 조건은 주체별로 다르다.
  - 작업자의 `RUNNING`·`CALL_PERMITTED` 쓰기: `fence` 일치, 임대 유효, 취소 요청 없음.
  - `CALL_PERMITTED` 쓰기는 추가로 `state=RUNNING`, `callPhase=NONE`, `settlement=RESERVED`를 모두 확인한다. 같은 트랜잭션에서 `CALL#1`을 `disposition=UNKNOWN`으로 만든다(항목이 없을 때만).
  - 작업자의 종료 쓰기: `fence` 일치, 현재 상태가 종료 상태가 아님.
  - 회수기의 종료 쓰기: 읽은 `fence`와 일치, 임대 만료, 현재 상태가 종료 상태가 아님.
  - 정산 완료 표시: 읽은 `settlement` 값과 일치.
- 모델 호출 뒤에는 응답을 받은 작업자만 `CANCELLED`로 끝낼 수 있다. 받은 사용량은 원가로 기록한다.
- `CALL_PERMITTED` 쓰기의 결과를 모르면 모델을 부르지 않는다.
- 임대 길이는 "Runtime이 강제하는 실행 전체 제한 시간 + 종료 유예 + 시계 오차"보다 길게 잡는다. 작업자는 그 제한 시간을 넘기면 스스로 멈춘다. 회수 시점에 원래 작업자가 이미 끝나 있어야 한다.
- SDK·HTTP 계층 재시도는 0회다(연결 재전송 포함). 실행당 모델 호출 최대 1회는 별도 약속이며 시험 기준은 ADR-0029 §2.10이다. 둘 중 하나라도 깨지면 호출 수가 곱해진다.

정산 상태(`settlement`) 전이. 아래 표는 §9.1·§9.3·§9.4·§9.5·§14.3·§14.7·§14.8과 ADR-0029 §2.3에 적힌 사건만 옮긴 것이다.

| 현재 | 사건 | 다음 | 출처 |
|---|---|---|---|
| (없음) | 접수 | `NOT_REQUIRED` | §14.8 |
| `NOT_REQUIRED` | 예약을 부르기 직전 기록 | `RESERVING` | §9.1 |
| `RESERVING` | 예약 허용 응답 | `RESERVED` | §14.8 |
| `RESERVING` | 예약 응답을 모름 | `PENDING_RELEASE`(실행 `FAILED`) | §9.1, §14.8 |
| `RESERVED` | 확정(실행 `SUCCEEDED`)과 같은 쓰기 | `PENDING_SETTLE` | §9.3, §14.8 |
| `RESERVED` | 해제 대상 종료(`FAILED`·`CANCELLED`·`INDETERMINATE`) | `PENDING_RELEASE` | §9.4, §14.8 |
| `PENDING_SETTLE` | 정산 호출이 `Done`·`AlreadyDone`(거부 표시가 없을 때만) | `DONE` | §9.1, §9.3, §9.5, §14.8 |
| `PENDING_SETTLE` | Commerce가 먼저 만료 처리, 정산 호출이 `AlreadyClosed`(거부 표시가 없을 때만) | `DONE` | §14.8 |
| `PENDING_RELEASE` | 해제 호출이 `Done`·`AlreadyDone`·`AlreadyClosed` | `DONE` | §14.8 |
| `NOT_REQUIRED` | 예약 호출 전 종료(`FAILED`·`CANCELLED`)와 같은 쓰기 | `DONE` | §14.3, §14.8 |
| `RESERVING` | 예약 거절(`REJECTED`, `ModelNotPriced` 포함)과 같은 쓰기 | `DONE` | §5, §14.3 |
| `PENDING_SETTLE` | 제품 거부 첫 접수, 거부 표시와 같은 쓰기 | `PENDING_REVERSE` | §9.5, ADR-0029 §2.3 |
| `DONE`(실행 `SUCCEEDED`, 거부 표시 없음) | 제품 거부 첫 접수, 같은 트랜잭션에서 실행 항목과 요청 키의 삭제 기한 제거 | `PENDING_REVERSE` | §9.5, §14.3, ADR-0029 §2.3 |
| `PENDING_REVERSE` | 되돌림 호출이 `Done`·`AlreadyDone`·`AlreadyClosed` | `DONE` | §14.7, §14.8, ADR-0029 §2.3 |

- 이미 접수된 거부의 재전송은 200으로 답하고 첫 접수를 유지한다(§8). 되돌림 응답을 모르거나 `Unavailable`·`Mismatch`를 받으면 `PENDING_REVERSE`로 두고 회수기가 다시 부른다(ADR-0029 §2.3). `Mismatch`는 경보도 남긴다. 정산·해제도 같다. 대기 상태로 두고 회수기가 다시 부르며, `Mismatch`는 경보를 남긴다. `Mismatch`를 받을 때마다 실행 항목의 `mismatch_retry_count`를 1 올린다. `settlement`가 다른 대기 상태로 바뀌면(예: `PENDING_SETTLE` → `PENDING_REVERSE`) 같은 쓰기에서 0으로 초기화한다. 앞 단계의 실패가 새 단계의 재시도 횟수를 줄이지 않게 하기 위해서다. 이 값이 재시도 상한을 넘으면 대기 상태를 유지한 채 자동 호출을 멈추고 운영자가 처리한다(§5).
- `settlement`가 `RESERVED`인 동안에는 제품 거부를 접수하지 않는다. 거부는 실행이 `SUCCEEDED`일 때만 받고, `SUCCEEDED`는 `PENDING_SETTLE`과 같은 쓰기로 남기기 때문이다(§8, §9.3, §14.8). §14.7의 `RESERVED`는 Commerce 예약 상태다. 이때 실행은 `PENDING_REVERSE`를 거치고 예약은 `RELEASED`(사유 `PRODUCT_REJECTED`)가 된다.

### 9.2 예약 상태

```text
(없음) → RESERVED → SETTLED | RELEASED | EXPIRED
                  → UNKNOWN → SETTLED | RELEASED | EXPIRED
SETTLED → REVERSED                (제품 거부. 차감 횟수를 한 번만 되돌린다)
(없음) → RELEASED(tombstone=true) (예약보다 해제가 먼저 온 경우의 닫힘 표식. 몫 변화 없음)
```

- 확정 전 거부로 풀린 예약은 새 상태가 아니라 `RELEASED` + `close_reason=PRODUCT_REJECTED`다.
- 닫힘 표식은 `state=RELEASED` + `tombstone=true`다. 수치(`used`·`held`·`occupied`·`starts`·`indeterminate`·`reversals`·`in_flight`)는 바꾸지 않는다. 진짜 해제와 표식을 대사에서 구분한다.

| 현재 | 사건 | 다음 | 횟수 변화 |
|---|---|---|---|
| (없음) | 예약 허용 | `RESERVED` | held+1, occupied+1, starts+1 |
| `RESERVED`·`UNKNOWN` | 확정 | `SETTLED` | held-1, used+1 |
| `RESERVED`·`UNKNOWN` | 해제(실패·취소) | `RELEASED` | held-1, occupied-1 |
| `RESERVED`·`UNKNOWN` | 해제(결과 불명) | `RELEASED` | held-1, occupied-1, indeterminate+1 |
| `RESERVED`·`UNKNOWN` | 제품 거부 되돌림 | `RELEASED`(사유 `PRODUCT_REJECTED`) | held-1, occupied-1, reversals+1 |
| `SETTLED` | 제품 거부 되돌림 | `REVERSED` | used-1, occupied-1, reversals+1 |
| `RESERVED`·`UNKNOWN` | 회수기: 기한 지남, 실행 `SUCCEEDED` | `SETTLED` | 확정과 같음 |
| `RESERVED` | 회수기: 실행이 진행 중이거나 조회 실패 | `UNKNOWN`. `RESERVED`일 때만 바꾸며 `unknown_since`를 한 번 쓰고 이후 고치지 않는다 | 없음(계속 점유) |
| `UNKNOWN` | 회수기: 확인 기한(L4) 지남. 실행이 진행 중으로 확인돼도 같다 | `EXPIRED` | held-1, occupied-1. 차감 없음. 원가 항목은 여기서 만들지 않는다. 뒤에 온 정산·해제·되돌림 호출이 `usage`로 만들고, 예약은 `EXPIRED`로 둔 채 `AlreadyClosed`를 돌려준다 |
| (없음) | 해제 또는 되돌림 | 닫힘 표식 | 없음 |
| (없음) | 확정 | (없음). `Mismatch`와 경보 | 없음. 차감하지 않는다 |
| `SETTLED` | 해제 | `SETTLED` 유지. `Mismatch`와 경보 | 없음 |

- 동시 실행 수(`in_flight`)는 예약이 `RESERVED`·`UNKNOWN`에서 닫힐 때만 1을 내린다(§14.2). 닫힘 표식과 `SETTLED`에서 `REVERSED`로 가는 되돌림은 바꾸지 않는다.
- 수치 표기: `occupied = used + held`를 유지한다.

예약 트랜잭션의 정본은 이 절이다. 다른 절은 여기를 참조한다.

```text
[0] Put            RSV          attribute_not_exists(pk)
[1] ConditionCheck 자격 HEAD    revision = :읽은값
[2] ConditionCheck Grant        status = ACTIVE
                                AND valid_from <= :now - 오차
                                AND (attribute_not_exists(valid_until) OR valid_until > :now + 오차)
[3] Update         QUOTA        SET held, occupied, starts
                                조건 (attribute_not_exists(occupied) OR occupied <= :limit - :amount)
                                     AND (attribute_not_exists(starts) OR starts < :startLimit)
                                     AND (attribute_not_exists(indeterminate) OR indeterminate < :indeterminateLimit)
                                     AND (attribute_not_exists(reversals) OR reversals < :reversalLimit)
[4] Update         INFLIGHT     SET in_flight
                                조건 (attribute_not_exists(in_flight) OR in_flight < :max_in_flight)
```

- `:now - 오차`처럼 산술이 있는 값은 코드에서 미리 계산해 넣는다. 조건식은 산술을 지원하지 않는다.
- RSV를 첫 항목으로 둔다. 공통 모듈은 가장 앞선 실패 번호만 돌려주므로, 중복 요청을 자격·한도 실패보다 먼저 구분해야 한다.
- 트랜잭션 전에 `limit >= amount`를 코드에서 확인한다. 새 기간의 첫 예약은 항목이 없어도 통과해야 한다.
- 한도와 상한은 설정에서 읽는다. 하나라도 없으면 거부한다.
- 거부 여부는 트랜잭션이 확정한다. 거부 사유는 거부 뒤 강한 일관성 읽기로 표시용만 정한다. 읽은 값으로 거부를 허용으로 바꾸지 않는다.
- 사유를 정하지 못하면 `Exhausted`의 `reason`을 비운다. `PERIOD`로 단정하지 않는다.
- HEAD 조건이 실패하면 자격을 다시 읽어 1회만 재시도한다. 재시도는 새 `ClientRequestToken`을 쓴다. 다시 읽은 자격이 무효면 `NotEntitled`, 재시도도 HEAD 조건으로 실패하면 `Unavailable`이다.
- `starts`는 차감 여부와 무관한 시작 횟수다. `indeterminate`는 결과 불명으로 끝난 횟수이고 해제 트랜잭션에서 올린다. 비차감 실패를 반복해 플랫폼 비용만 쓰게 하는 일을 막는다.

- 자격은 HEAD를 먼저 읽고 Grant를 읽는다. 반대 순서면 회수된 자격으로 조건을 통과할 수 있다.
- 만료는 `revision`을 올리지 않는다. 코드에서 현재 시각과 유효 구간(`valid_from`, `valid_until`)을 따로 비교한다(§14.1).

### 9.3 위험별 방어

| 위험 | 방어 |
|---|---|
| 같은 요청 동시 2건 | 요청 키 항목의 존재 조건. 진 쪽은 기존 상태를 돌려받는다 |
| 같은 요청 번호, 다른 내용·다른 주체 | 요청 지문과 주체 비교. 다르면 409로 거부하고 기존 결과를 주지 않는다 |
| 계정의 첫 요청 동시 2건 | 결제 주체 매핑의 조건부 생성. 한도 항목이 갈라지지 않는다 |
| Runtime을 거치지 않는 중복 예약 | §8 중복 응답 표. 새로 만들어진 예약일 때만 실행한다 |
| 한도 경합 초과 | `occupied` 조건부 갱신. 초과 예약은 트랜잭션이 실패한다 |
| 회수와 예약 경합 | HEAD `revision` 조건. 회수가 먼저면 예약이 실패한다. 예약이 먼저면 이미 시작한 유료 단계 1개는 끝까지 간다. 동기 1회 실행인 첫 사례에는 중간 재확인이 없다. 다단계 실행은 다음 단계 재확인이 막는다. 이미 시작된 모델 호출의 완료를 허용하는 것은 Owner가 결정한 내용이다(§12) |
| 예약 후 크래시 | 접수 기록이 먼저 있으므로 회수기가 찾아 해제한다 |
| 확정 후 정산 전 크래시 | 확정과 `PENDING_SETTLE`을 같은 쓰기로 남긴다. 회수기가 정산을 다시 부른다 |
| 정산 중복 | 예약 상태 조건. 두 번째는 `AlreadyDone` |
| 해제가 예약보다 먼저 도착 | Commerce가 닫힘 표식을 남기고 뒤늦은 예약을 `AlreadyClosed`로 거절한다 |
| 실제 사용이 예약보다 큼 | 예약량까지만 차감. 초과분은 플랫폼 부담으로 기록한다. 잔액은 음수가 되지 않는다 |
| 결과 불명 | 세 사실을 따로 확정한다(§9.6). 사용자 차감 0(Owner 결정 2026-12-22), 예약 해제와 `indeterminate` +1, 원가 `UNSETTLED_UNKNOWN`. `indeterminate` 상한은 예약 조건에서 확인한다 |
| 낡은 작업자의 늦은 쓰기 | `fence` 조건으로 버린다. 이미 나간 Provider 호출은 되돌리지 못하므로 재실행을 금지한다 |
| 접수 쓰기 결과 불명 | 요청 키를 다시 읽어 확인된 결과로 답하거나 `ACCEPTANCE_UNKNOWN`으로 답한다. 모델은 부르지 않는다(§9.6) |
| 예약은 닫혔는데 원가 쓰기 실패 | `Unavailable`로 답하고 정산 대기를 유지한다. 회수기가 같은 `usage`로 다시 불러 없는 항목만 쓴다(§5) |
| 저장소 장애 | 고비용 기능 거부(503). 성공으로 보고하지 않는다 |

### 9.4 만료의 주도권 (종료 상태별 처리 기준)

종료 상태별 사용자 몫 처리. Runtime과 Commerce 회수 작업이 같은 표를 쓴다. 누가 먼저 닫아도 결과가 같아야 한다.

| 실행 종료 상태 | 사용자 몫 | 원가 기록 |
|---|---|---|
| `SUCCEEDED` | 정산(차감 확정). 토큰을 못 받았어도 정산한다 | `KNOWN` 또는 `UNSETTLED_UNKNOWN` |
| `FAILED` | 해제 | `NOT_SENT`가 확인된 실패는 0원 확정 1건(`KNOWN`). `RESPONDED`인 실패는 토큰 수가 있으면 `KNOWN`, 없으면 `UNSETTLED_UNKNOWN` |
| `CANCELLED` | 해제 | 호출 뒤 취소면 받은 만큼 |
| `INDETERMINATE` | 해제(Owner 결정 2026-12-22). `indeterminate` 횟수를 올린다 | `UNSETTLED_UNKNOWN` |
| `REJECTED` | 예약 없음 | 없음 |

- 정산·해제를 미는 쪽은 Runtime이다. Commerce의 회수 작업은 보조 수단이다.
- Commerce 회수 작업은 기한이 지난 예약에 대해 `ExecutionOutcomePort`로 실행 상태를 묻는다.
  - 종료 상태면 위 표대로 정산·해제한다.
  - 실행 기록이 있고 아직 종료되지 않았으면 `UNKNOWN`으로 두고 확인 기한까지 계속 잡는다. 그 전에는 임의로 풀지 않는다.
  - 조회 실패는 "기록 없음"이 아니다. `UNKNOWN`으로 두고 다시 묻는다.
  - 예약은 출처 필드 `origin`(`RUNTIME` 또는 `DIRECT`)을 가진다. 서버가 진입 경로로 정한다.
  - `origin=RUNTIME`인데 실행 기록이 확실히 없으면(접수 전 실패) 해제한다.
  - `origin=DIRECT`(Runtime을 거치지 않은 예약)은 물어볼 실행 기록이 없다. 호출자가 정산·해제를 밀어야 하고, 회수 작업은 첫 만료에 `UNKNOWN`으로 둔 뒤 확인 기한에만 푼다.
  - 확인 기한(L4)은 `UNKNOWN`에 들어간 시각부터 센다. 기한이 지나면 실행이 진행 중으로 확인돼도 `EXPIRED`로 푼다. 차감하지 않고, 원가 항목은 여기서 만들지 않는다. 작업자는 예약 만료(L3)보다 짧은 제한 시간(T3)에 스스로 멈추므로(§5.1), 이때 남은 것은 살아 있는 실행이 아니라 끝맺지 못한 기록이어야 한다.
  - `EXPIRED` 뒤 늦게 온 정산은 다시 차감하지 않고 플랫폼 부담으로 기록한다. Runtime은 이 응답(`AlreadyClosed`)을 정산 완료로 처리한다. 원가 항목이 기록된 뒤에만 이 응답이 온다(§5).
  - Commerce 회수 작업이 예약을 먼저 닫을 때는 `usage`가 없다. 원가는 Runtime이나 실행 회수기가 `usage`를 넘겨 부를 때 기록한다.
- 예약 만료 시각은 위 임대 길이 기준보다 길게 잡는다. 확인 기한은 회수기의 재시도 구간보다 길게 잡는다. 두 값은 설정이고, 실제 수치는 지연 측정 뒤 정한다.

### 9.5 제품 거부와 정산·삭제 기한의 경계

| 경계 | 규칙 |
|---|---|
| 거부 접수 ↔ 정산 완료 표시 | 완료 표시는 정산 상태가 `PENDING_SETTLE`이고 거부 표시가 없을 때만 쓴다. 거부가 먼저면 완료 표시가 실패하고 되돌림 쪽이 닫는다. 되돌림은 사용량(`usage`)을 함께 받아 원가가 빠지지 않는다(§5) |
| 거부 접수 ↔ 실행 기록 삭제 | 접수와 삭제 기한 제거는 한 트랜잭션이다. 실행 항목과 요청 키 양쪽의 기한을 없애고, 되돌림이 `DONE`이 되면 둘 다 다시 붙인다. 실행 기록의 삭제 기한은 `result_expires_at`보다 늦어야 한다. 앞서면 유효한 거부가 404가 된다. 설정 검증으로 막는다 |
| 거부 접수 ↔ 결과 본문 TTL | 결과 본문이 이미 없어도 접수는 성공한다. 본문 삭제에 "있을 때만" 조건을 걸지 않는다 |
| 거부 접수 ↔ 재조회 | 본문을 읽은 뒤 실행 기록을 강한 일관성으로 다시 확인한다(또는 두 항목을 한 트랜잭션으로 읽는다). 거부 표시가 보이면 `WITHHELD`. 이미 나간 응답은 되돌릴 수 없다 |
| 기한 경계 | 판정은 접수 쓰기의 조건 안에서 서버 시각으로 한 번만 한다. 접수된 거부는 기한 뒤에도 끝까지 처리한다 |
| 월이 바뀐 뒤의 되돌림 | 예약에 저장된 `window_id`의 항목에서 `used`·`occupied`를 내리고 `reversals`를 올린다. 이번 달 항목을 건드리지 않는다. 기간별 횟수 항목은 결과 보관 기간과 되돌림 처리 시간보다 오래 둔다 |
| 사유가 다른 거부 재전송 | 첫 사유를 유지하고 200으로 답한다 |

### 9.6 접수 쓰기 결과 불명과 결과 불명의 확정

접수 전 만료 확인:

- `EXECUTE`는 저장소를 읽기 전에 `requestIssuedAt`을 서버 시각과 비교한다. 24시간(W1)보다 오래됐거나 허용 시계 오차(W2)를 넘는 미래이면 `REQUEST_EXPIRED`로 거절한다.
- 발급 시각은 요청 지문에 들어간다. 제품이 다시 보낼 때 새 시각을 찍어 만료를 피하면 지문 불일치(409)로 거절된다.
- 요청 키가 지워지는 때는 W3가 지난 뒤다. 그때 다시 온 같은 요청은 이미 W1을 넘겼으므로 위에서 거절된다. 그래서 키가 없다는 이유로 두 번 실행되지 않는다.
- 이 안전은 TTL 삭제 시각에 기대지 않는다. 기한이 지났는데 아직 남아 있는 키는 없는 것으로 보지 않는다. 남아 있으면 그 기록으로 답하고 실행하지 않는다.
- 요청 키는 있는데 실행 항목이 없으면 대조 값을 비교한 뒤 "결과 만료"로 답하고 실행하지 않는다(§8).
- `LOOKUP`에는 이 확인을 하지 않는다. 답변 조회의 기한은 `result_expires_at`(확정부터 24시간)이다.

접수 쓰기 결과별 행동(저장소 SDK 재시도 0회):

| 접수 쓰기 결과 | 서버 행동 | 응답 |
|---|---|---|
| 저장소가 쓰지 않았음을 확정한 명시 거절(조건 실패·트랜잭션 충돌 제외) | 요청 키를 강한 일관성으로 읽는다. 있으면 그 기록으로 답한다. 없으면 끝. 이번 호출은 기록을 만들지 않았다 | 있으면 확인된 결과, 없으면 503 `NOT_ACCEPTED` |
| 응답 유실·시간 초과·조건 실패·트랜잭션 충돌 | 요청 키를 강한 일관성으로 다시 읽는다. 내 실행 식별자면 이어서 진행한다. 다른 실행 식별자면 기존 기록으로 답한다. 없으면 같은 쓰기를 1회만 다시 한다(항목 존재 조건으로 중복을 막는다) | 확인된 결과 |
| 요청 키를 읽지 못함(명시 거절 뒤도 포함) | 모델을 부르지 않는다 | 503 `ACCEPTANCE_UNKNOWN` |
| 위의 1회 재시도도 성공으로 확인되지 않음(명시 거절 포함) | 요청 키를 한 번 더 읽는다. 있으면 그 기록으로 답하거나 이어서 진행한다. 없으면 모델을 부르지 않는다 | 503 `ACCEPTANCE_UNKNOWN` |

- `NOT_ACCEPTED`는 "이번 호출이 기록을 만들지 않았다"만 뜻한다. 키를 읽은 뒤에 같은 요청 번호의 다른 호출이 기록을 만들 수 있다.
- 제품은 본문이 `NOT_ACCEPTED`이고, 같은 요청 번호로 진행 중이거나 결과를 모르는 다른 호출이 없을 때만 "접수되지 않음"으로 닫는다. 그런 호출이 있으면 "확인 중"을 유지한다.
- 저장소 SDK가 안에서 다시 보내면 앞선 시도의 결과 불명이 마지막 명시 거절에 가려진다. 그래서 접수 쓰기의 SDK 재시도는 0회다. 표의 1회 재시도는 키를 읽은 뒤 애플리케이션이 한다.
- `ACCEPTANCE_UNKNOWN`, AWS SDK 오류의 5xx, 연결 끊김은 "확인 중"이고 조회로 넘어간다.
- 접수만 되고 멈춘 실행은 호출 허가 표시가 없으므로 회수기가 `FAILED`와 해제로 닫는다. 호출 항목이 없으므로 원가 항목도 없다.

결과 불명의 세 사실은 따로 확정한다:

| 사실 | 값 | 확정 시점 | 뒤에 바뀌는가 |
|---|---|---|---|
| 사용자 차감 | 0 | 실행이 `INDETERMINATE`로 끝날 때 | 아니오. 나중에 원가가 확인돼도 차감하지 않는다 |
| 예약 | 해제, `indeterminate` +1 | 회수기가 해제를 확인한 때 | 아니오 |
| 원가 | `UNSETTLED_UNKNOWN`, 금액 없음 | 해제 호출로 원가 항목이 기록될 때. 근거인 `CALL#1`은 호출 허가 때 이미 있다 | 예. 대사 근거로 한 번만 보정 |

- 세 기록은 각각 멱등이고 원가 금액의 확정을 기다리지 않는다. 원가 미확정이 예약 해제를 막지 않는다. 다만 완료 응답은 원가 항목이 기록된 뒤에만 준다(§5).
- 예약 해제가 실패하면 자리는 잡힌 채 남고 회수기가 다시 부른다. 화면 문구 "차감되지 않았어요"는 해제 지연과 무관하게 참이다.

확정 쓰기 응답 유실 시 답하는 규칙:

| 상황 | 답 |
|---|---|
| 응답 유실·시간 초과 | 실행 항목을 강한 일관성으로 다시 읽고, 읽은 상태로 답한다 |
| 다시 읽으니 `SUCCEEDED` | 저장된 것으로 보고 결과를 돌려준다 |
| 다시 읽으니 `RUNNING`(확정 전) | 같은 확정 쓰기를 1회만 다시 한다. 재시도가 조건 실패로 끝나면 한 번 더 읽는다. 그래도 확인하지 못하면 회수기에 맡기고 "확인 중"으로 답한다 |
| 다시 읽기도 실패 | 접수 뒤 상태로 답한다: 상태 `RUNNING`, 코드 `RESULT_UNCONFIRMED`. `ACCEPTANCE_UNKNOWN`과 구분하고, `INDETERMINATE`나 "차감 없음"으로 답하지 않는다. 제품은 조회로 넘어간다 |

확정 쓰기를 저장소가 명시적으로 거부한 경우(조건 실패·트랜잭션 충돌 제외, 크기 초과 포함):

- 결과 크기는 확정 쓰기 전에 검사한다. 항목 한도(400KB)를 넘으면 `SUCCEEDED` 쓰기를 시도하지 않고 바로 아래 규칙을 따른다.
- 결과 본문 없이 `FAILED`, `PENDING_RELEASE`, `CALL#1`의 `disposition=RESPONDED`와 토큰 사용량을 한 트랜잭션으로 쓴다. 사용자 차감은 0이고 원가는 받은 토큰으로 기록한다.
- 앞선 확정 쓰기 중 결과를 모르는 것이 있으면 위 표대로 실행 항목을 먼저 다시 읽는다.
- 이 `FAILED` 쓰기도 확인하지 못하면 `RESULT_UNCONFIRMED`로 답한다. 남은 실행은 회수기가 결과 불명으로 끝내고 토큰을 모르면 원가는 `UNSETTLED_UNKNOWN`이다.

공통 규칙:

- `INDETERMINATE`는 저장소에 그 상태가 기록된 것을 확인했을 때만 답한다.
- 확정 쓰기가 성공했는데 응답만 잃은 경우 사용자 차감은 한 번 이하이고 `INDETERMINATE` 응답은 0건이다(시험, ADR-0029 §2.10).

조회 폴링 규칙:

- 404는 미접수의 증거가 아니다. 폴링 상한까지 "확인 중"을 유지한다. 상한 뒤에는 "확인하지 못함"으로 표시하고, 재요청은 새 요청 번호로 사용자가 직접 한다. 제품이 대신 다시 누르지 않는다.

## 10. 보안·권한·비용 통제

- 허용 판정은 서버에서만 한다. 클라이언트가 보낸 플랜·기능·비용 주체 값을 믿지 않는다.
- 판정 순서에서 자료 소유권(4)을 자격(6)보다 먼저 둔다. 남의 자료 번호로 자격 오류를 유도해 존재를 알아내는 일을 막는다.
- 실행 조회와 거부 통보는 저장된 제품·테넌트·주체·계정이 인증된 호출과 같을 때만 응답한다. 다르면 404다.
- 운영자 부여·회수·조정에는 행위자와 사유가 필수이고, 감사 항목을 같은 트랜잭션에 쓴다.
- 카드 정보는 저장하지 않는다. Webhook은 알림으로만 쓰고 Provider의 현재 상태를 다시 조회한다.
- 비용 상한: 실행당 입력·출력 토큰 상한, 실행 시간 상한, 계정별 시작 횟수 상한, 결과 불명 횟수 상한, 되돌림 횟수 상한. 단가표에 없는 모델은 실행을 거부한다(`ModelNotPriced`, §5).
- Tool은 단계로 연다. 첫 단계 0개 → 읽기 Tool → 승인이 필요한 외부 효과 Tool. 0개는 첫 구현 범위일 뿐 Agent Runtime의 최종 제한이 아니다. 실행 항목은 처음부터 호출 순번(`CALL#<seq>`)과 승인 대기 상태를 추가할 수 있는 구조로 둔다.
- Context와 Knowledge 접근: 제품이 권한을 확인한 자료만 실행 범위(`ExecutionScope`)로 넘긴다. Runtime은 범위 밖 자료를 스스로 조회하지 않는다. 일반 Knowledge와 유료 전용 벡터 검색은 서로 다른 기능 키이고, 벡터 검색은 자격과 예약을 거친다.
- 장시간 실행은 동기 API에 맞추지 않는다. 현재 API Gateway는 HTTP API이고 통합 제한 시간이 30초(증설 불가)다. 그 안에 끝나지 않는 실행은 "접수 후 조회" 방식의 비동기 계약으로 따로 연다. 실행 상태 모델은 두 방식에서 같다.
- Dev AI 접근 키(`*.access` 형태)는 Commerce 카탈로그에 만들 수 없게 시험으로 막는다. `GRANTED`와 정본이 둘이 되는 일을 막기 위해서다.

## 11. 테스트 전략과 완료 기준

| 층 | 내용 |
|---|---|
| 도메인 단위 | 겹치는 Grant 유효값, 상태 전이 표 전체(허용·금지), 거부 사유 우선순위 |
| 계약 시험 | 메모리 구현과 DynamoDB 구현이 같은 시험 묶음을 통과한다 |
| 실제 엔진(DynamoDB Local) | 동시 예약 N건에서 한도 초과 0건, 중복 요청 1건만 실행, 회수·예약 경합 |
| 크래시 주입 | 각 쓰기 사이에서 중단 후 회수기 실행. 이중 차감 0건, 묶인 예약 0건 |
| 구조 시험 | core·application에 AWS SDK·Spring 타입이 새지 않는다. 기능 모듈 간 의존 없음 |
| 기존 호환 | Shared AI 기존 시험과 Finance v1 계약이 그대로 통과한다 |
| 호출 횟수 | SDK·HTTP 재시도 0회와 실행당 모델 호출 최대 1회(ADR-0029 §2.10 시험 A~D) |
| 확정 쓰기 응답 유실 | 확정 쓰기는 성공하고 응답만 버리는 가짜 저장소. `INDETERMINATE` 응답 0건, 사용자 차감 1회 이하 |
| 원가 쓰기 실패 | 예약 닫기는 성공하고 원가 쓰기만 실패하게 한다. 첫 응답은 `Unavailable`, 회수 뒤 원가 항목은 정확히 1건, 차감은 1회 이하 |
| 단가 없음 | 단가표에 없는 모델은 예약·차감·원가 0건. 예약 뒤 단가가 사라지면 정산 성공, 원가 `UNSETTLED_UNKNOWN` 1건 |
| 접수 응답 유실 | 쓰기는 성공하고 응답만 버리는 저장소 가짜 구현. 실행 1개, 모델 호출 1회 이하, `NOT_ACCEPTED` 0건 |
| 접수 명시 거절 | 같은 번호의 기록이 이미 있으면 그 기록으로 답한다. 키 읽기 실패면 `ACCEPTANCE_UNKNOWN`. 두 경우 모두 `NOT_ACCEPTED` 0건 |
| 요청 만료 | 24시간 초과·허용 오차를 넘는 미래는 저장소 호출 0회, 모델 요청 0회. 발급 시각만 바꾼 재전송은 409 |
| 요청 키만 남음 | "결과 만료", 모델 요청 0회. 보존 기간 설정이 순서를 어기면 기동 거부 |
| 제품 거부 접수 | 실행 항목과 요청 키 양쪽의 삭제 기한이 없어지고, 되돌림 완료 뒤 다시 붙는다 |
| 호출 허가 | `RESERVED`가 아니거나 이미 허가된 실행은 모델 요청 0회. 허가된 실행에는 항상 `CALL#1`이 있다 |
| 확정 명시 거부·결과 크기 초과 | `FAILED`, 토큰 보존, 차감 0, 원가 항목 1건 |

완료 기준:

- 기능 스위치가 꺼진 상태에서 기존 동작과 기동이 바뀌지 않는다(Identity Lambda 포함).
- `verifyModuleBoundaries` 결과를 PR에 남긴다. 현재 PR CI는 이 검사를 돌리지 않는다.
- 이미지 빌드에 새 모듈과 `foundation-dynamo` 복사가 들어간다.
- 결제·권한·동시성·데이터 정합성을 건드리는 PR은 독립 검수를 끝까지 반복한다.
- "구현됨"과 "사용 가능"을 구분한다. 테이블·스케줄·서비스 인증이 배포되기 전에는 사용 가능이 아니다.

`ClientRequestToken` 멱등은 로컬 엔진에서 확인되지 않았다(`:foundation-dynamo` README). 이 설계는 그 기능에 의존하지 않는다.

## 12. 결정 구분

Owner가 정한 것(2026-12-22, 발효는 ADR 승인 절차를 따른다):

| 항목 | 결정 |
|---|---|
| Commerce 첫 구현 범위 | 자격 부여·판정·만료·회수, 횟수 Quota, 예약·확정·해제, 내부 원가 기록, Shared AI 실행 상태 연동, 만료 예약 회수. Credit 원장·구독·결제·Webhook은 설계와 확장 계약만 유지 |
| Shared AI 실행 위치 | ECS를 기본 목표로 확정하지 않는다. Identity와 분리된 전용 Lambda 후보를 우선 검토한다. ECS는 전환 기간 호환 환경(이 설계는 그 범위를 로컬·회귀 확인용으로 좁힌다) |
| 호출 방식 | AWS SDK 직접 Invoke + 제품별 Lambda alias. Function URL 미채택. 설계 계약 승인이며 IAM·배포·구현 승인이 아니다 |
| 서비스 간 인증 | IAM 서명(SigV4, AWS SDK Invoke가 쓰는 서명). 공유 비밀값 재사용 금지 |
| 사용자 차감 | 결과 불명, 실행 실패, 결과 검증 실패는 차감하지 않는다. 원가는 따로 기록한다 |
| 회수와 진행 중 실행 | 이미 시작된 모델 호출은 완료를 허용할 수 있다. 새 유료 단계나 모델 호출은 재확인 없이 시작하지 않는다 |
| 월 기준 | 무료 사용량의 주기는 한국 시간(KST) 달력월이고, 어느 달에 셀지는 예약 시각으로 정한다 |
| 재전송 | 같은 요청의 재전송은 발급 시각부터 24시간까지 허용한다. 지나면 새로 실행하지 않고 거절한다 |
| 결과 보관 | 기본 재조회 기간 24시간. 질문 원문은 저장하지 않는다. 민감정보 제품은 더 엄격하게 |
| 기존 초안 PR | Provider·스트리밍 초안(platform-services 6)은 보류. Finance 루프백 검증 초안(platform-services 70)은 v1 응답 회귀 기준으로 재사용. 닫기·강제 푸시·이력 재작성은 하지 않는다 |
| 첫 기능 | Finance 일반 분석. 동기, 모델이 고르는 Tool 0개, 계정당 월간 Quota, 동시 실행 제한, 기본 비활성화 |
| 재조회 | 허용. 이용 자격은 다시 보지 않는다. 계정 상태·워크스페이스 소속·자료 접근권·보관 기간은 매번 확인하고, 하나라도 확인하지 못하면 결과를 돌려주지 않는다 |
| 실행 단위 분리 | 같은 산출물의 실행 단위 분리 방향을 승인한다. 독립 저장소·신규 서비스 추출은 미승인이다 |
| 제품 거부 횟수 | 집계를 유지한다(거부 되돌림 횟수를 센다) |
| 원가·예약 기록 보관 | 무기한이 아니라 대사에 필요한 기간만 보존한다. 기간은 `<설정>`이고, 정해질 때까지 운영 접수를 켜지 않는다 |
| Provider 인증 거부의 원가 | 과금 근거를 확인하기 전까지 `UNSETTLED_UNKNOWN`이다. 0으로 확정하지 않는다 |

아직 Owner 결정이 필요한 것(이 문서가 정하지 않는다):

- ADR-0028 발효: 유료화 전에 Commerce 유예 일부를 푸는 것의 최종 승인.
- 장애로 쌓인 시작·결과 불명·되돌림 횟수의 처리. 감사 기록이 남는 운영자 초기화를 제안한다.
- 원가가 `UNSETTLED_UNKNOWN`으로 남는 호출이 있어도 운영 접수를 열지.
- 원가·예약 기록의 보관 기간. 정해질 때까지 운영 접수를 켜지 않는다.
- 기능별 실제 제공 횟수, 베타 부여 대상·기간. 비공개 제품 정책이며 이 저장소에 적지 않는다. 수치는 설정값으로 주입한다.
- Credit 도입 여부, 제품별 지갑과 공용 지갑, 소멸.
- 결제 Provider, 연체 유예, 환불.
- DynamoDB 테이블 2개, 회수 일정, 전용 Lambda 등 AWS 리소스 생성과 배포.
- 실제 모델 비용이 드는 검증.
- IAM 정책 변경, Lambda 배포, 핵심 코드 구현은 호출 방식 결정과 별개로 각각 Owner 승인 대상이다.

기술적으로 필수(결정과 무관하게 지킨다):

- 예약 전 모델 호출 금지, `CALL_PERMITTED` 선기록, 자동 재실행 금지.
- 자격 판정과 예약을 한 트랜잭션으로.
- 사용량과 원가의 분리, 정수 단위.
- 기능 모듈 간 직접 의존 금지.

## 13. 구현 순서와 실행 대기열

| # | 작업 | 종류 | 선행 조건 |
|---|---|---|---|
| Q0 | 이 문서와 ADR 후보를 Proposed로 올리는 문서 PR | AI 작성 | Jira 티켓 |
| Q1 | Dev AI 자격 운영 절차 보완 | Identity 담당 세션에 요청 | 별도 티켓, Owner 확인(실제 제품 권한) |
| Q2 | 모델 호출 결과 판정 타입, 실패 시 사용량 보존 | AI 작성 | 초안 PR 6 처리 방침 |
| Q3 | 실행 상태 기계, 메모리 구현, 전이·크래시 시험(기본 꺼짐) | AI 작성, 강화 검수 | Q2, ADR 수락 |
| Q4 | `:commerce` 골격: 자격 도메인·포트·계약 시험 | Owner 위임 필요 | 유예 해제(ADR-0028 발효) |
| Q5 | 예약·Quota 도메인과 DynamoDB 어댑터, 실제 엔진 시험 | Owner 위임 필요, 강화 검수 | Q4 |
| Q6 | 실행 상태 DynamoDB 어댑터, 회수·정산 함수 | AI 작성, 강화 검수 | Q3, Q5 계약 |
| Q7 | 운영자 부여·회수 명령 | Owner 위임 필요 | Q4 |
| Q8 | HTTP v2, 서비스 인증, Finance 연결 | AI 작성 | 인증 방식 결정, RPL-126과 조율 |
| Q9 | DEV 테이블·회수 일정·배치 | 운영 세션 | AWS 리소스 승인 |
| Q10 | 제품별 MCP 호출 수 집계 | Dev AI 담당 세션(Dev AI), Finance MCP 구현 담당(Finance) | 각 제품의 MCP 티켓 |
| 나중 | Credit 원장, 구독, Webhook, Tool 승인, 비동기 실행 | — | 제품 결정 |

ADR 후보:

1. ADR-0028: Commerce 1단계 발효 범위(자격·횟수 기반 사용량 예약·원가 기록, 결제 제외)와 ADR-0017 유예의 부분 해제.
2. ADR-0029: Shared AI 영속 실행 상태와 자동 재실행 금지, 실행 위치. ADR-0018의 constraints·§1·§7·§10·§11·§12·§15에 있는 같은 프로세스 전제만 고치는 Delta를 포함하며, shared-ai-architecture ADR-0005 §18·ADR-0006 §21과 같은 날 발효한다.

상세 근거와 시험 목록은 이 저장소 밖의 비공개 작업 기록에 있으며 이 문서에는 옮기지 않는다. 이 문서의 결정이 정본이다.

## 14. 설계 보완 (Owner 결정 2026-12-22 반영)

이 절은 앞 절을 보완한다. 예약 트랜잭션의 동작과 조건은 §9.2가 정본이고, 이 절은 이유와 운영 규칙만 적는다. 기능 키는 §5대로 Runtime이 `skillId`에서 찾는다.

### 14.1 자격 만료 시각과 예약의 경쟁

- 예약 트랜잭션은 자격 HEAD의 `revision`만 확인하면 부족하다. 만료는 쓰기 없이 시간이 지나 생기기 때문이다.
- HEAD에는 `revision`만 둔다. 만료 시각을 HEAD에 모으지 않는다. 자격은 기능별로 여러 개가 겹칠 수 있어, 하나의 만료가 다른 유효한 자격을 막으면 안 된다.
- 그래서 예약 트랜잭션은 HEAD와 함께 판정에 쓴 Grant 항목도 확인한다(§9.2의 동작 [2]).
- `:now`는 서버 시각이다. 오차는 설정값이고 거절 쪽으로 둔다. 시작은 늦게, 만료는 이르게 본다.
- 예약 만료 시각은 자격 만료 시각을 넘길 수 있다. 이미 시작한 호출 1건은 끝까지 허용한다는 결정과 같다. 다음 유료 단계는 14.5에 따라 다시 확인한다.

### 14.2 Quota와 동시 실행 제한의 원자성

- 월간 횟수는 기간별 Quota 항목에, 동시 실행 수(`in_flight`)는 기간이 없는 별도 항목(결제 주체·제품·기능당 1개)에 둔다. 월이 바뀌어도 진행 중 실행이 세어지게 하기 위해서다.
- 두 항목은 예약 트랜잭션 하나에 함께 들어간다(§9.2의 동작 [3]·[4]).
- `in_flight`는 예약이 닫힐 때마다 같은 트랜잭션에서 1을 내린다. 확정, 해제, 만료(`EXPIRED`), 14.7의 되돌림 전 단계 모두 해당한다. 예약 상태 조건과 한 트랜잭션이라 두 번 내려가지 않는다.
- 한도 값은 항목이 아니라 설정에서 읽는다(§9.2). 수치가 정해지지 않아도 도메인과 계약 시험은 구현할 수 있다. 운영 기본값은 이 문서가 정하지 않는다.
- 기간 경계: 예약은 예약 시각이 속한 기간의 항목에 잡힌다. 확정·해제·되돌림은 예약에 저장된 `window_id`의 항목에 반영한다(§6).

### 14.3 요청 멱등 키와 결과 TTL의 분리

| 기록 | 보관 | 이유 |
|---|---|---|
| 결과 본문 | 확정 시각부터 기본 24시간. 제품이 더 짧게 지정할 수 있다 | 재조회용. 민감정보 제품은 더 엄격한 값을 쓴다 |
| 요청 멱등 키, 실행 상태 | 정산이 끝난 뒤 각자의 보존 기간이 지나면 삭제. 요청 키는 24시간 + 허용 시계 오차 + T3보다 길게(§5.1 W3) | 결과가 지워져도 같은 요청 번호가 새 실행을 만들면 안 된다 |
| 예약, 사용량, 원가 기록 | 정산·대사 기간 동안 보관. 결과 TTL과 무관 | 차감과 원가의 근거 |

- 확정할 때 `result_expires_at`을 함께 저장한다. 읽을 때마다 이 값을 직접 검사해 지난 결과는 돌려주지 않는다. DynamoDB의 TTL 삭제는 시각을 보장하지 않으므로 삭제 여부에 기대지 않는다.
- 정산이 밀려도 `result_expires_at`이 지나면 결과 항목(`RESULT`)을 지운다. 실행 상태와 정산 정보는 남긴다.
- 실행 항목과 요청 키의 삭제 기한은 정산 완료(`DONE`) 기준이다. 요청 키에는 보존 기간 W3를 붙이고 실행 항목의 기한보다 이르게 두지 않는다. 제품 거부를 접수하면 양쪽 기한을 없애고 되돌림이 끝나면 다시 붙인다(§9.5). 예약과 원가 기록은 대사 완료 기준이다. 정산 전 항목에는 삭제 기한이 없다.
- 청구 기간의 대사를 마치면 원가 항목을 `reconciled_at`으로 마감한다. 금액을 정하지 못한 항목도 `UNSETTLED_UNKNOWN`을 유지한 채 마감하고, 그때부터 `<설정>` 기간 보존한다. 0으로 바꾸지 않는다. 대사 도구는 후속이다.
- 예약은 `closed_at`이 속한 청구 기간의 대사를 마감한 때부터 같은 기간 보존한다. 원가 항목이 없는 예약과 닫힘 표식도 같다. 대사 도구가 생기기 전에는 운영자가 청구 기간 단위로 마감한다. 마감 방법이 정해지기 전에는 운영 접수를 켜지 않는다.
- 정산이 필요 없는 종료(`REJECTED` 등)도 같은 쓰기로 `DONE`으로 끝내 TTL을 붙인다.
- 결과가 지워진 뒤 24시간 안에 같은 요청 번호가 오면 상태만 돌려주고 "결과 만료"로 답한다. 실행 항목까지 지워지고 요청 키만 있어도 "결과 만료"다. 24시간이 지났으면 `REQUEST_EXPIRED`다. 어느 경우에도 다시 실행하지 않는다.
- 질문 원문은 저장하지 않는다. 요청 지문(해시)만 둔다.

### 14.4 서비스 인증과 사용자 권한 전파

- §4에 적은 대로 둘을 분리한다. 제품이 넘기는 실행 맥락에는 계정, 테넌트, 제품, `skillId`, 요청 번호와 발급 시각이 들어간다. 기능 키는 넘기지 않는다. Runtime이 `skillId`에서 찾고 호출자가 보낸 값은 쓰지 않는다.
- Shared AI Runtime 입구는 "이 입구(alias)가 이 제품의 입구인가"를 alias 고정표로 확인하고 `context.product`와 대조한다. 고정표 밖이거나 서로 다르면 거부한다. 호출자 인증과 허가는 IAM이 한다.
- Commerce를 제품이 직접 부르는 경로의 호출자 확인 방식은 아직 정하지 않았다. 첫 범위에서는 그 경로를 열지 않으며, 정하기 전에는 Commerce 외부 API를 만들지 않는다.
- 계정 상태와 제품 접근은 호출한 제품이 확인한다. 확인 결과를 믿는 범위는 그 서비스가 대리할 수 있는 제품까지다.

### 14.5 회수 이후 새 유료 단계 차단

- 모델 호출이나 유료 Tool 호출 하나가 "유료 단계" 하나다.
- 단계를 시작하기 직전마다 자격 HEAD와 판정에 쓴 Grant를 강한 일관성으로 다시 읽는다. 회수됐거나 만료됐으면 그 단계를 시작하지 않고 실행을 끝낸다.
- 이미 호출 허가(`CALL_PERMITTED`)를 받은 호출은 끝까지 받는다. 그 결과가 저장되면 확정한다.
- 첫 사례는 단계가 1개라 이 확인은 예약 트랜잭션과 같다. 다단계와 비동기에서 의미가 생긴다.

### 14.6 외부 모델 비용과 자체 Tool·Knowledge 비용

| 원가 종류 | 단위 | 기록 |
|---|---|---|
| 외부 모델 호출 | 토큰 × 단가 버전 | §6의 원가 기록(`model_call_cost`)에 종류 열 `cost_kind`를 추가. 값 `LLM` |
| 임베딩·벡터 검색 등 자체 Knowledge | 호출 수, 조회 단위 | 같은 기록, 종류 `KNOWLEDGE` |
| 자체 Tool 실행 | 호출 수, 실행 시간 | 같은 기록, 종류 `TOOL` |

- 종류가 달라도 실행 식별자와 호출 순번으로 묶인다. `call_seq`는 `cost_kind`와 무관하게 실행 안에서 유일하다. 기본 키 `(execution_id, call_seq)`는 그대로다. 사용자 차감(건수)과는 계속 분리한다.
- 첫 범위는 모델 호출(`LLM`)뿐이다. `KNOWLEDGE`·`TOOL`의 단위 열은 그 기능을 열 때 정한다.
- 인프라 고정비(Lambda, DynamoDB)는 실행별로 나누지 않는다. 청구서 단위로 본다.

### 14.7 결과 불명과 검증 실패의 사용자 차감

- 차감하는 경우는 하나다. 결과가 저장되고, 제품이 거부하지 않은 실행.
- 차감하지 않는 경우: 실행 실패, 취소, 결과 불명, 결과 검증 실패. 발생한 원가는 14.6대로 기록한다.
- 검증은 두 곳에서 일어난다.
  - Runtime의 기계적 검증(형식, 스키마)에 실패하면 실행을 `FAILED`로 끝내고 해제한다. 지금 설계 그대로다.
  - 결과의 의미 검증은 제품 책임이다. `SUCCEEDED`는 기술적 성공일 뿐 제품 검증 통과를 뜻하지 않는다. 그래서 아래 "제품 거부 통보" 계약을 §8에 추가한다.
- 제품 거부 통보
  - 제품이 실행 식별자와 거부 사유 코드로 알린다. 그 실행의 제품 입구(alias 고정표)와 `context.product`가 일치해야 한다(14.4).
  - Commerce는 예약이 `SETTLED`이면 `REVERSED`로 바꾸고 차감한 횟수를 한 번만 되돌린다. 예약 상태 조건과 한 트랜잭션이라 여러 번 불러도 한 번만 반영된다. 아직 `RESERVED`이면 해제로 처리한다.
  - 통보할 수 있는 기간은 결과 보관 기간(`result_expires_at`)까지다. 지난 통보는 거부한다.
  - 실행 상태는 바꾸지 않는다. 실행 항목에 "제품 거부" 표시만 더하고 이후 그 결과를 돌려주지 않는다.
  - 원가 기록은 그대로 남긴다.
  - 남용 방어: 되돌림도 계정별 횟수를 센다. 상한에 이르면 새 예약을 거절한다(§9.2).
- 그 밖의 남용 방어는 계정별 시작 횟수, 결과 불명 횟수, 실행당 토큰 상한, 실행 시간 제한이다. §9.2의 조건식과 실행 제한으로 강제한다.

### 14.8 Lambda 종료·제한 시간·크래시 뒤의 정산 복구

| 끊긴 지점 | 남은 상태 | 복구 |
|---|---|---|
| 접수 뒤, 예약 호출 전 | `ACCEPTED`, 정산 `NOT_REQUIRED` | 회수기가 `FAILED`로 끝낸다. 차감 없음 |
| 예약 호출 중 (응답을 모름) | `ACCEPTED`, 정산 `RESERVING`. 예약이 있을 수도 없을 수도 있다 | 회수기가 `FAILED`·`PENDING_RELEASE`로 끝내고 항상 해제를 부른다. 예약이 없으면 닫힘 표식을 남기고 끝난다 |
| 예약 뒤, `CALL_PERMITTED` 전 | `RUNNING`, 예약 `RESERVED` | 회수기가 `FAILED`로 끝내고 해제한다 |
| `CALL_PERMITTED` 뒤, 확정 전 | `RUNNING`·`CALL_PERMITTED`, 호출 항목 `disposition=UNKNOWN` | 임대 만료 뒤 회수기가 결과 불명으로 끝내고 해제한다. 재호출 없음 |
| 확정 뒤, 정산 전 | `SUCCEEDED`, `PENDING_SETTLE` | 회수기가 멱등 정산을 다시 부른다 |
| 정산 응답 유실 | Commerce는 `SETTLED`, 실행은 `PENDING_SETTLE` | 다시 부르면 "이미 확정"을 받고 `DONE`으로 표시한다 |
| 예약은 닫혔고 원가 쓰기 전 | Commerce는 `SETTLED` 또는 `RELEASED`, 원가 항목 없음, 실행은 정산·해제 대기 | 회수기가 같은 `usage`로 다시 부른다. 없는 원가 항목을 쓴 뒤에만 완료 응답을 받고 `DONE`으로 표시한다 |
| 해제 응답 유실 | Commerce는 `RELEASED`, 실행은 `PENDING_RELEASE` | 다시 부르면 "이미 닫힘"을 받고 `DONE`으로 표시한다 |
| Commerce가 먼저 만료 처리 | 예약 `EXPIRED`, 실행은 정산 대기 | 정산·해제·되돌림 호출이 "이미 닫힘"을 받는다. 실행은 `DONE`으로 표시하고, 성공 실행이었다면 대사 대상으로 남긴다 |

- 회수기는 일정으로 도는 별도 Lambda다. 실행 환경과 무관하게 같은 경로다.
- 회수기 자신이 죽어도 다음 주기에 같은 항목을 다시 집는다. 모든 쓰기가 조건부라 두 번 처리되지 않는다.
- 동기 응답은 확정 쓰기가 성공한 뒤에만 결과를 돌려준다. 정산 완료는 기다리지 않는다.

### 14.9 비동기 Agent와 Outbox·SQS 확장 계약

- 비동기 실행은 "접수 → 상태 조회"다. 접수와 상태 모델은 동기와 같다.
- 실행을 깨우는 방법은 기존 공통 Outbox와 용도별 SQS(ADR-0023, ADR-0027)를 쓴다. 접수 트랜잭션에 Outbox 항목을 함께 넣고, 중계가 큐로 보낸다. 새 큐 체계나 범용 Workflow Engine을 만들지 않는다.
- 질문 원문을 저장하지 않는다는 규칙과 비동기는 그대로는 함께 성립하지 않는다. 작업자가 쓸 입력을 어디에 얼마나 임시로 둘지는 비동기를 열 때 Owner 결정으로 정한다.
- 큐 메시지는 실행 식별자만 싣는다. 권한·자격·Quota 판정은 메시지 내용이 아니라 작업자가 시작할 때 저장소에서 다시 한다. 중복 전달은 실행 상태 조건이 막는다.
- 발행 중계, 실패 재처리, 공정성, 이벤트 계약이 준비되기 전에는 비동기 실행을 열지 않는다. 첫 구현 범위에는 포트 선언과 상태 필드만 둔다.

### 14.10 토큰 종류별 원가의 중복 합산 방지

- Provider마다 포함 관계가 다르다. OpenAI는 캐시 입력이 입력 합계에, 추론 토큰이 출력 합계에 포함된다. Anthropic은 캐시 읽기·쓰기가 입력과 따로 온다.
- 과금 칸은 서로 겹치지 않는 넷이다: `inputUncached`, `inputCacheRead`, `inputCacheWrite`, `output`.
- `reasoningIncluded`와 Provider 원본 합계는 참고값이다. 단가를 곱하지 않는다.
- OpenAI 변환(Responses API 공식 예제 기준): `inputUncached = prompt − cached − cacheWrite`, `inputCacheRead = cached`, `inputCacheWrite = cacheWrite`, `output = completion`(추론 포함). `prompt`는 `input_tokens`, `completion`은 `output_tokens`에 대응한다.
- 미확인: 지금 쓰는 Chat Completions에서도 캐시 쓰기가 `prompt_tokens`에 포함되는지는 공식 문장으로 확인하지 못했다. 확인 전에는 이 식을 Chat Completions에 확정 규칙으로 적용하지 않는다.
- 확인 전 Chat Completions 처리: 캐시 쓰기 수가 없거나 0보다 크면 `inputUncached`를 비우고 미확정으로 둔다. 받은 캐시 쓰기 수는 보존한다. Provider가 0을 명시하고 검산이 맞을 때만 확정한다. 이 경우는 포함 여부와 무관하게 `prompt − cached`가 같기 때문이다.
- 근거: https://developers.openai.com/api/docs/guides/prompt-caching (2026-12-22 확인, 확인자는 독립 검수자).
- 검산: 과금 칸의 합이 Provider 합계와 다르거나 음수이면 추정하지 않고 `UNSETTLED_UNKNOWN`과 건별 경보로 남긴다. 모르는 토큰 종류가 와서 검산할 수 없으면 검산 불일치로 다룬다.
- 캐시 쓰기 필드가 없는 것은 건별 경보가 아니라 비율 지표로 본다. 건별 경보는 검산 불일치에만 쓴다.
- 변환은 Shared AI, 단가 적용은 Commerce가 한다. 단가는 예약에 고정한 `price_version`으로 적용한다(§5).

### 14.11 제품 MCP의 호출자 확인과 호출 수 집계

> 제안(발효 전). 이 절은 인증 계약을 바꾸지 않는다. 근거는 인증 계약의 §4.7(Owner 승인 2026-12-09)과 §3.10이다.

- 확인은 세 가지로 나눈다.
  - (가) 사용자: MCP access 토큰. MCP 리소스 서버가 요청마다 토큰 레코드·grant·`account_status`를 읽고, `resource`가 자기 식별자인지 본다(§4.7 검증 1~4단계). 계정 값은 토큰 레코드와 grant에서 읽는다. 본문·헤더의 계정 값은 근거로 쓰지 않는다.
  - (나) 제품 가입과 자료 접근권: Finance가 확인한다. 제품 경로는 `devAiAccess`를 읽거나 쓰지 않는다(§3.10 조건 f).
  - (다) 서비스: Finance MCP가 다른 플랫폼 API를 부를 때의 서비스 신원이다. 사용자 토큰으로 대신하지 않는다. 참고 선례는 §3.11.9 D-2(승인됨, 2026-12-14, 계약 초안 §3.11)와 ADR-0019(accepted_with_constraints)다. 둘 다 정해진 호출자와 엔드포인트에만 유효하고 Finance MCP에는 적용되지 않는다. Finance MCP의 서비스 인증은 별도 결정이 필요하다.
- Dev AI용 토큰은 `resource`가 달라 Finance MCP의 검증 2단계에서 거부된다(§4.7 2단계를 Finance 리소스에 적용). `devAiAccess`는 Dev AI 전용이므로 Finance 자격으로 쓰지 않는다(§3.10 조건 f).
- 남은 공백: §4.7 검증 4단계는 `devAiAccess = "GRANTED"`를 요구한다. Finance 리소스의 계정·자격 판정 조건은 발효된 계약에 없다. 두 번째 제품의 MCP 자격은 인증 계약 개정으로 정한다(§3.10 대안 비교 표: "두 번째 제품 자격이 생기면 계약 개정으로 전환한다"). 그 개정 전에는 실제 사용자에게 Finance MCP를 열지 않는다. 계약은 OAuth Lambda를 Dev AI MCP 전용 발급 주체로 인정하는 방향을 "확정 방향"으로 둔다(§1.1, §15 D-1, §16 O-9). Finance용 토큰의 발급 주체와 Finance MCP의 토큰·grant 읽기 권한도 같은 계약 개정에서 정한다. 합성 자료 시험은 실제 계정과 실제 토큰 발급 없이만 한다.
- Finance MCP → Commerce 직접 호출은 §14.4대로 닫아 둔다. 예약·상업적 자격이 필요 없는 읽기 도구는 Commerce를 부르지 않는다. 호출 횟수를 실제로 제한하려면 집계가 아니라 Quota 예약이 필요하고, 그때 서비스 호출 결정이 선행 조건이 된다.
- 호출 수 집계는 도구 호출을 처리한 제품의 MCP 리소스 서버가 센다. 공통 필드의 정의는 이 문서가 갖는다: 제품, 도구 이름, 결과 구분, 시각, 버전. 계정 원문·질문·토큰은 넣지 않는다. 근사 집계이며 과금·차감·제한의 근거가 아니다. 토큰 사용량이나 원가로 환산하지 않는다. MCP 호출 집계는 §14.6 `TOOL` 원가 기록의 입력이 아니다.
- 토큰과 비용의 정본은 ADR-0028 결정과 같다. Shared AI는 토큰·호출 수를 재서 넘기고, 단가 적용·환산·원가 기록은 Commerce가 한다. 외부 AI가 쓴 토큰은 우리가 알 수 없으므로 기록하지 않는다.
- 미결: Finance 리소스 식별자와 scope 이름, Finance용 토큰 발급 주체와 Finance MCP의 토큰·grant 읽기 권한(계약 개정에서 정한다), 서비스 인증 방식, 횟수 제한 여부. 가격·무료 횟수 후보는 공개 문서에 쓰지 않는다.
