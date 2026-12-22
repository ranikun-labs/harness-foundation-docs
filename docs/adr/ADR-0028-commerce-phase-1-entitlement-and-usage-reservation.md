---
title: "Commerce 1단계로 기능 이용 자격과 횟수 기반 사용량 예약만 먼저 구현한다"
adr_id: "ADR-0028"
document_status: proposed
decision_status: proposed
decision_scope: architecture
owner: architecture
authors: [claude]
reviewers: []
approvers: []
created_at: "2026-12-22"
reviewed_at: null
approved_at: null
effective_from: null
implementation_status: not_started
runtime_support_status: not_supported
product_release_status: not_released
constraints:
  - "Proposed 초안이며 Architecture 승인과 Owner 승인 전에는 효력이 없다. Accepted 전 구현·Provisioning 착수 근거로 쓸 수 없다"
  - "ADR-0012 §6, ADR-0013(remaining_valid_scope와 §4), ADR-0017, ADR-0018, ADR-0020(remaining_valid_scope와 §12)에 적힌 Commerce 구현 유예·미승인 상태는 이 ADR이 발효될 때(§6) §2의 구현 대상 범위에 한해서만 풀린다. 그 밖의 Commerce 범위는 유예를 유지한다"
  - "ADR-0017의 해제 조건은 실제 유료화와 공통 소비자 발생이다. 이 ADR은 유료화 전에 일부를 푸는 제안이며 그 점을 승인 대상에 포함한다"
  - "결과 불명, 실행 실패, 결과 검증 실패는 사용자에게 차감하지 않는다(Owner 결정 2026-12-22)"
  - "결제 Provider 연동, 구독, 유료 Credit 원장의 구현과 활성화는 이 ADR의 범위 밖이다"
  - "가격, 상품 구성, 무료 제공량, 체험 기간은 Owner 제품 결정이며 이 저장소에 기록하지 않는다"
  - "원가·예약 기록의 보관 기간(`<설정>`)이 정해지기 전에는 운영 접수 스위치를 켜지 않는다"
  - "AWS 리소스(DynamoDB 테이블, 일정 실행) 생성은 별도 Owner Gate다. 이 ADR로 승인되지 않는다"
  - "발효는 문서 상태가 accepted로 바뀌고 그 내용이 main에 병합된 때다(DEC-179). 발효는 구현 위임, AWS 리소스 생성, 유료 호출의 승인이 아니다"
  - "Quota 기간은 한국 시간(KST) 달력월이고, 어느 달에 셀지는 예약 시각으로 정한다(Owner 결정 2026-12-22, §3.4)"
  - "가입·이메일 인증·로그인만으로 Commerce의 기능 이용 자격(Entitlement)을 자동 부여하지 않는다. Dev AI 제품 이용 자격(devAiAccess)은 이 문장의 대상이 아니다(§3.2)"
affected_docs:
  - docs/adr/ADR-0012-shared-identity-commerce-boundary.md
  - docs/adr/ADR-0013-target-deployment-and-data-boundaries.md
  - docs/adr/ADR-0017-shared-platform-gateway-identity-physicalization.md
  - docs/adr/ADR-0018-shared-ai-platform-core-placement.md
  - docs/adr/ADR-0020-shared-platform-postgresql-schema-ownership.md
  - docs/adr/ADR-0024-identity-commerce-owner-policy-alignment.md
  - docs/adr/README.md
  - docs/architecture/backend-service-foundation/platform-capability-integrated-design.md
  - docs/architecture/backend-service-foundation/README.md
  - docs/architecture/repository-service-boundaries.md
  - docs/architecture/backend-service-foundation/service-boundaries.md
  - catalog/system-catalog.yaml
  - docs/decisions/decision-log.md
evidence_refs:
  - "Owner 결정 (2026-12-22): 첫 구현 범위 승인. ADR-0012·0017·0018의 유예 중 필요한 부분만 명시적으로 해제. 결과 불명·실패·검증 실패는 차감하지 않음. 실제 제공 횟수는 비공개 제품 정책"
  - "Owner 결정 (2026-12-22): ADR-0017 부분 해제 후보 작성 승인. 첫 구현 후보는 Entitlement, 횟수 기반 Quota, 사용량 예약·확정·해제, 내부 원가 기록, Shared AI 실행 상태 연동. Proposed 작성과 계약 발효는 구분한다"
  - "Owner 결정 (2026-12-22): 무료 사용량의 주기는 한국 시간 달력월, 귀속은 예약 시각 기준"
  - "DEC-182 (RPL-446): Dev AI 제품 이용 자격은 이메일 인증 뒤 자동 부여. 정본은 Identity(§3.2)"
  - "ADR-0012: Commerce 책임(Subscription·Billing·Payment·Entitlement·Quota). 물리 구현과 배포 시점은 보류"
  - "ADR-0017: Commerce 구현 유예"
  - "ADR-0013: accepted. remaining_valid_scope가 PostgreSQL 목표 배치 원칙과 Commerce 미승인 상태를 유효로 적는다"
  - "ADR-0020: accepted. remaining_valid_scope와 §12가 Commerce 미승인 상태를 유효로 적는다"
  - "ADR-0024: document_status in_review, effective_from null. 정책 방향에 한정된 Owner 승인"
  - "ADR-0025·ADR-0026: proposed. Relational-first 설계, DynamoDB-first Runtime. 배경 참고이며 이 ADR의 저장소 결정(§3.1)은 두 문서의 상태에 기대지 않는다"
  - "상세 설계: docs/architecture/backend-service-foundation/platform-capability-integrated-design.md"
supersedes: []
superseded_by: []
superseded_scope:
  - "ADR-0012 §6, ADR-0017, ADR-0018의 Commerce 구현 유예와 ADR-0013 remaining_valid_scope·§4, ADR-0020 remaining_valid_scope·§12의 Commerce 유예·미승인 상태 중 이 ADR §2의 구현 대상 범위 (Accepted 시)"
  - "ADR-0013의 PostgreSQL 목표 배치 원칙과 ADR-0020 §1·§6.1의 'future product/shared schemas'를 Commerce 1단계(§2 구현 대상) 데이터에 적용하는 부분. 이 범위의 저장소는 DynamoDB다 (Accepted 시)"
remaining_valid_scope:
  - "ADR-0012의 Identity와 Commerce 논리 경계(Product Membership 항목과의 관계는 §3.2), ADR-0017의 서비스 경계와 데이터 소유권은 그대로 유지한다"
  - "ADR-0012·0017·0018의 Commerce 구현 유예와 ADR-0013·0020의 Commerce 미승인 상태는 §2 범위 밖에서 그대로 유지한다. ADR-0013·0020의 Audit 상태는 바꾸지 않는다"
  - "ADR-0013·0020의 데이터 소유권 분리, 서비스 간 직접 접근·FK·JOIN 금지와 다른 서비스의 PostgreSQL 스키마 배치는 그대로 유지한다. 구독·결제 등 §2 밖 Commerce 데이터의 저장소는 이 ADR이 정하지 않는다"
replacement_decision_refs: []
---

# ADR-0028: Commerce 1단계로 기능 이용 자격과 횟수 기반 사용량 예약만 먼저 구현한다

## 1. Decision Summary

서버가 비용을 내는 AI 기능을 열려면 "누가 쓸 수 있는가"와 "얼마나 썼는가"를 판정하고 기록할 곳이 필요하다. 지금은 없다.

Commerce 전체를 한 번에 구현하지 않는다. 결제 없이도 필요한 두 가지만 먼저 구현하기로 제안한다.

1. 기능 이용 자격(Entitlement)의 부여·만료·회수와 판정.
2. 횟수 기반 사용량 제한(Quota)의 예약·확정·해제와 내부 원가 기록.

사용자가 자기 AI로 부르는 Dev AI 커스텀 MCP의 일반 도구는 이 계약을 기다리지 않는다. 플랫폼이 모델 비용을 내는 도구를 열 때만 이 계약이 선행 조건이다.

## 2. 발효 범위

| 구분 | 내용 |
|---|---|
| 이번에 구현 대상이 되는 것 | 자격 부여·판정·만료·회수와 감사, 계정과 결제 주체의 유일 매핑, 횟수 Quota와 동시 실행 제한, 사용량 예약·확정·해제, 만료 예약 회수, 제품 거부에 따른 차감 되돌림, 모델 호출 원가 기록, Shared AI 실행 상태와의 연결 포트 |
| 설계에는 포함하되 구현·활성화하지 않는 것 | 유료 Credit 원장, 구독, 결제 Provider 연동, Webhook, 환불·연체 |
| 범위 밖 | 가격·상품 구성·체험 정책, 조직 결제, 별도 Commerce 서비스·저장소 분리 |

구현 대상을 첫 출시에 필요한 것과 나중 것으로 나눈다.

| 구분 | 항목 |
|---|---|
| MVP 필수 | 자격 부여·만료·회수·감사·판정, 예약·확정·해제·닫힘 표식·만료 회수, 월 횟수와 동시 실행 제한, 호출당 원가 1건 |
| 계약만 지금 정함 | 제품 거부 되돌림. 첫 제품에 의미 검증 거부가 있으면 구현도 필수다 |
| 후속 | 직접 호출 경로(지금은 `origin` 값만 저장), 예약 연장(`extend`), Credit, 구독, Webhook, 최악 원가 추정, `KNOWLEDGE`·`TOOL` 원가, 원가 보정, 대사 도구, 조직 결제 |

## 3. 결정

### 3.1 배치

- `platform-services`의 `platform-core` 안에 Gradle 기능 모듈 `:commerce`를 추가한다. 새 서비스·저장소를 만들지 않는다.
- `:commerce`는 `:foundation-*` 모듈에만 의존한다. `:identity`, `:shared-ai`를 참조하지 않는다. 다른 기능 모듈과의 연결은 `:app`의 조립 코드가 맡는다.
- Commerce 1단계의 저장소는 DynamoDB로 한다. 이 ADR이 직접 담는 결정이며 ADR-0025·0026의 상태에 기대지 않는다. 이유는 자격 확인과 횟수 예약을 조건부 트랜잭션 하나로 처리할 수 있고 상시 서버가 필요 없기 때문이다. 테이블 생성은 여전히 별도 승인이다.
- 기능 스위치 기본값은 꺼짐이다. 같은 산출물이 다른 실행 단위에도 쓰이기 때문이다.

### 3.2 개념 분리

| 개념 | 답하는 질문 | 소유 |
|---|---|---|
| Identity | 계정이 있고 살아 있는가 | Identity |
| Membership·Role | 이 제품과 자료에 들어올 수 있는가 | 각 제품 |
| Entitlement | 이 기능을 쓸 자격이 있는가 | Commerce |
| Quota | 이번 기간에 더 쓸 수 있는가 | Commerce |
| Credit | 소비할 잔액이 있는가 | Commerce (나중) |
| Subscription | 약정이 살아 있는가 | Commerce (나중) |

- 이름이 비슷한 두 자격은 서로 다른 정본이다.

| | Dev AI 제품 이용 자격(`devAiAccess`) | Commerce 기능 이용 자격(Entitlement) |
|---|---|---|
| 답하는 질문 | Dev AI 제품에 들어올 수 있는가 | 플랫폼이 비용을 내는 이 기능을 쓸 수 있는가 |
| 정본과 소유 | Identity의 `account_status` | Commerce의 Grant |
| 부여 | 이메일 인증을 마치면 자동 부여(DEC-182, RPL-446) | 가입·이메일 인증·로그인만으로는 부여하지 않는다. Grant로만 부여한다 |

- 한쪽을 부여하거나 회수해도 다른 쪽은 바뀌지 않는다. `devAiAccess`를 Commerce로 복사하거나 옮기지 않고, Commerce에는 제품 접근을 뜻하는 기능 키를 만들지 않는다.
- ADR-0012와의 관계: ADR-0012 §1·§4.3은 Product Membership을 Commerce 책임으로 적는다. DEC-073·ADR-0024는 그 항목만 제품 소유로 정렬하는 Owner 정책 방향이고, 공식 대체나 발효 선언은 아니다.
  - 이 ADR은 그 방향을 따른다. §2의 구현 대상에 Membership이 없고, Commerce에 Membership을 만들지 않는다. Entitlement는 Membership을 만들거나 대신하지 않는다.
  - 이 ADR은 ADR-0012의 Membership 항목을 공식으로 대체하지 않는다. 공식 대체는 ADR-0024를 발효할 때 다룬다. 이 ADR이 ADR-0012에서 푸는 것은 §6의 Commerce 구현 유예 중 §2 범위뿐이다.
- 유료 여부로 Role을 부여하지 않는다. 구독 상태를 요청 경로에서 직접 읽지 않는다. 구독은 Grant를 만들고 회수할 뿐이다.

### 3.3 자격 키와 결제 주체

- 자격의 키는 계정과 제품이다. 사용량과 잔액의 키는 결제 주체와 제품이다.
- 첫 범위는 개인 결제 주체뿐이고 계정과 1:1이다. 매핑은 계정 유일 조건으로 한 번만 만든다.
- ADR-0024와의 관계: ADR-0024 §2는 Commerce 책임을 "개인 BillingSubject 기반 Subscription, Billing, Payment, Refund와 상업적 Entitlement"로 적는다. `service-boundaries.md` §3.1은 "개인 BillingSubject 기반 구독"으로 적는다. 이 ADR은 두 문장을 다음처럼 잇는다.
  - 구독·청구·결제·환불과 사용량·잔액의 주체는 BillingSubject다. 두 문서와 같다.
  - Entitlement를 저장하고 판정하는 키만 계정이다. 운영자·베타 부여에는 결제 계약이 없기 때문이다. ADR-0024 문구를 "Entitlement의 키도 BillingSubject"로 읽는 해석은 쓰지 않는다.
  - 나중에 구독이 자격을 줄 때는 BillingSubject에 연결된 계정에 Grant를 만든다. 첫 범위에서는 계정과 1:1이라 대상 계정이 하나로 정해진다.
  - ADR-0024는 발효 전이고 이 ADR은 그 본문을 고치지 않는다. 이 ADR이 발효되면 Entitlement 키는 이 절을 따른다. ADR-0024를 발효할 때 문구를 이 절에 맞춘다.

### 3.4 판정과 예약

- 허용 판정은 서버에서만 한다. 강한 일관성 읽기와 조건부 쓰기로 하고 캐시를 두지 않는다.
- 자격 확인과 Quota 예약은 하나의 DynamoDB 트랜잭션이다. 동작 5개(예약, 자격 HEAD, Grant, Quota, 동시 실행)와 모든 조건, 거부 사유를 정하는 방법은 통합 설계 §9.2 한 곳에만 정의한다.
- 월간 횟수의 "월"은 한국 시간(KST) 달력월이다. 어느 달에 셀지는 예약 시각으로 정한다(Owner 결정 2026-12-22). 저장 키라 나중에 바꾸기 어렵다.
- 예약에는 `window_id`, `feature_key`, `amount`, `price_version`을 저장한다. 모든 닫기·되돌림은 예약에 저장된 `window_id`·`feature_key`·`amount`만 쓴다. 원가 계산은 예약에 고정한 `price_version`을 쓴다.
- 겹치는 Grant는 더하지 않는다. 무효한 Grant를 뺀 뒤 한도 정책의 명시적 순위가 높은 것을 쓰고, 순위가 같으면 `grantId` 순으로 앞선 것을 쓴다.
- 단가표에 없는 모델은 `ModelNotPriced`로 거부한다. 예약·차감·원가를 만들지 않는다. 기동 때 설정된 모델과 단가표를 대조한다(통합 설계 §5).
- 서로 다른 API 호출은 하나의 트랜잭션이 아니다. 실행 상태와 Commerce 사이의 어긋남은 멱등 호출과 회수 작업으로 메운다.
- 예약·확정·해제는 모두 멱등이다. 업무 멱등은 항목 존재 조건으로 보장한다.
- 결과가 저장된 실행만 확정(차감)한다. 실패·취소·결과 불명·결과 검증 실패는 사용자에게 차감하지 않는다(Owner 결정 2026-12-22). 결과 불명은 세 사실을 따로 확정한다. 사용자 차감 0, 예약 해제와 `indeterminate` 횟수 +1, 원가 미확정(`UNSETTLED_UNKNOWN`)이다. 원가는 대사 때 한 번만 보정할 수 있다. 세 기록은 원가 금액의 확정을 기다리지 않는다.
- 정산·해제·되돌림의 완료 응답(`Done`·`AlreadyDone`·`AlreadyClosed`)은 두 가지를 확인한 뒤에만 돌려준다. 예약이 닫혔고, 넘겨받은 사용량(`usage`)의 모든 호출 항목이 원가 기록에 있다. 금액은 미확정이어도 된다. 원가 쓰기가 실패하면 예약이 닫혔어도 `Unavailable`을 돌려주고, 회수기가 같은 `usage`로 다시 부른다.
- 예약 확인 기한이 지나면 실행이 아직 진행 중으로 보여도 예약을 `EXPIRED`로 푼다. 차감하지 않는다. 원가 항목은 여기서 만들지 않고 뒤에 온 정산·해제·되돌림 호출이 `usage`로 만든다. 이 호출은 예약을 `EXPIRED`로 둔 채 원가를 기록한 뒤 `AlreadyClosed`를 받는다. 뒤늦게 성공이 확인돼도 다시 차감하지 않는다(통합 설계 §9.4).
- 제품이 결과를 거부하면 실행 식별자로 통보하고, Commerce가 차감을 한 번만 되돌린다. 거부 되돌림 횟수도 계정별로 센다. 되돌림 횟수가 상한에 이르면 새 예약을 거절한다. 상한은 설정값이고, 없으면 거절한다.
- 남용은 계정별 시작 횟수, 결과 불명 횟수, 되돌림 횟수, 실행당 토큰과 시간 제한으로 막는다. 장애 때문에 쌓인 시작·결과 불명·되돌림 횟수는 감사 기록이 남는 운영자 초기화를 제안한다. Owner 결정 대기다.
- 제품 거부와 정산·삭제 기한이 겹치는 순서별 규칙 중 예약·되돌림은 통합 설계 §9.5의 예약·되돌림 행을 따른다. 접수·재조회 행은 ADR-0029가 발효될 때까지 제안이다. 어느 순서로 도착해도 순 차감은 0이다.
- 예약은 `GateRef`(계정·제품·기능)와 실행 식별자로 찾는다. 기능 키는 예약에 저장된 값을 쓴다. 해제·정산·되돌림 호출은 이 키와 실행 식별자에 더해 사용량(`usage`)을 함께 받는다. 원가는 (실행 식별자, 호출 순번)으로 한 번만 기록한다(통합 설계 §5). 예약이 없을 때 해제가 먼저 오면 상태 `RELEASED`와 `tombstone=true`인 닫힘 표식만 남기고, 횟수 수치는 바꾸지 않는다. 이때 계정과 결제 주체의 매핑이 없으면 조건부 쓰기로 먼저 만든다.
- 이미 만들어진 결과의 재조회에는 이용 자격을 다시 판정하지 않는다. 대신 계정 상태, 워크스페이스 소속, 자료 접근권, 보관 기간을 제품이 매번 확인하고, 하나라도 확인하지 못하면 결과를 돌려주지 않는다(Owner 결정 2026-12-22).
- ADR-0017은 유예를 푸는 조건을 실제 유료화와 공통 소비자 발생으로 적었다. 이 ADR은 그 조건을 기다리지 않는다. 이유는 결제가 없어도 서버가 비용을 내는 AI 기능을 열려면 자격과 횟수 제한이 먼저 필요하기 때문이다.
- 저장소 장애 때 고비용 기능은 거부한다. 이 거부 범위는 자격·예약이 필요한 기능에 한정한다. 인증, 계정 차단, 제품 접근 검사는 이 정책과 무관하게 항상 먼저 적용한다.

### 3.5 사용량과 원가의 분리

- 사용자 사용량은 건수다. 내부 원가는 토큰과 통화다. 두 기록은 실행 식별자로만 연결한다.
- 사용자가 자기 AI 구독으로 부르는 MCP 호출은 예약과 원가 기록을 만들지 않는다. 호출 수만 근사 집계하고 과금 근거로 쓰지 않는다. 호출 수로 외부 모델의 토큰 사용량을 추정하지 않는다.
- 원가 단위는 정수 pico-USD(1조분의 1 USD)와 단가 버전이다. 단가는 "토큰 100만 개당 USD"를 토큰 1개당 pico-USD 정수로 바꿔 저장한다. 곱셈은 넘침 검사를 하고, 기간 합계는 64비트 정수가 아닌 임의 정밀도 수로 계산한다.
- 원가 기록은 계산값이다. 확정액은 Provider 청구서다.
- 원가는 모델 호출 항목마다 1건이다. 전송되지 않은 것이 확인된 호출(`NOT_SENT`)도 사용량 원소 1개를 넘기고 0원 확정 1건으로 남긴다.
- 예약 뒤에 단가가 사라지면 정산은 성공으로 끝내고 원가만 `UNSETTLED_UNKNOWN`으로 남긴다.
- 토큰 수와 호출 수는 Shared AI Runtime이 측정해 넘긴다. 단가 버전 적용, 통화 환산, 원가 기록의 보관은 Commerce가 한다. 원가 산정 로직과 기록은 Commerce 한 곳에만 둔다.
- Provider마다 토큰 포함 관계가 다르므로 과금 칸은 서로 겹치지 않는 넷으로 둔다: `inputUncached`, `inputCacheRead`, `inputCacheWrite`, `output`. 추론 토큰과 Provider 원본 합계는 참고값이며 단가를 곱하지 않는다. OpenAI 변환(Responses API 공식 예제 기준)은 `inputUncached = prompt − cached − cacheWrite`, `inputCacheRead = cached`, `inputCacheWrite = cacheWrite`, `output = completion`(추론 포함)이다. `prompt`는 `input_tokens`, `completion`은 `output_tokens`에 대응한다. Chat Completions에서 캐시 쓰기가 `prompt_tokens`에 포함되는지는 공식 문장으로 확인하지 못했다. 확인 전에는 이 식을 Chat Completions에 확정 규칙으로 적용하지 않는다. 확인 전 Chat Completions에서 캐시 쓰기 수가 없거나 0보다 크면 `inputUncached`를 비우고 미확정으로 두며, 받은 캐시 쓰기 수는 보존한다. Provider가 0을 명시하고 검산이 맞을 때만 확정한다. 과금 칸의 합이 Provider 합계와 다르거나 음수이면 추정하지 않고 `UNSETTLED_UNKNOWN`과 건별 경보로 남긴다. 캐시 쓰기 필드가 없는 것은 건별 경보가 아니라 비율 지표로 본다.
- Provider 인증·권한 거부(401·403)로 받은 호출의 원가는 과금 근거를 확인하기 전까지 `UNSETTLED_UNKNOWN`이다. 0으로 확정하지 않는다(Owner 결정 2026-12-22).
- 원가 항목과 예약 기록은 대사에 필요한 기간만 보존한다. 무기한으로 두지 않는다. 기간은 `<설정>`이다.
- 청구 기간의 대사를 마치면 금액을 정하지 못한 항목도 `UNSETTLED_UNKNOWN`을 유지한 채 `reconciled_at`으로 마감한다. 그때부터 `<설정>` 기간 보존한다. 0으로 바꾸지 않는다. 대사 도구는 후속이다.
- 예약은 `closed_at`이 속한 청구 기간의 대사를 마감한 때부터 같은 기간 보존한다. 원가 항목이 없는 예약과 닫힘 표식도 같다. 대사 도구가 생기기 전에는 운영자가 청구 기간 단위로 마감한다. 마감 방법이 정해지기 전에는 운영 접수를 켜지 않는다.

## 4. 결과

좋아지는 것:

- 결제 연동 없이도 고비용 기능을 계정 단위로 열고 닫을 수 있다.
- 횟수 한도와 동시 실행 한도를 넘는 예약은 만들어지지 않는다.
- Commerce는 같은 실행 식별자를 두 번 차감하지 않는다. 같은 요청을 하나의 실행으로 묶는 것은 ADR-0029가 맡으며, 그 전에는 운영 접수를 열지 않는다.
- 나중에 Credit과 구독을 같은 예약 틀에 추가할 수 있다.

비용과 위험:

- 테이블 1개와 만료 회수 일정이 새로 필요하다. 회수 작업이 돌기 전에는 접수·예약 스위치를 켜지 않는다. 켜면 크래시 때 사용자 횟수가 묶인다.
- 캐시가 없어 판정마다 읽기가 든다.
- 자격 키를 계정으로 두므로 조직 결제를 도입할 때 자격 키 확장이 필요하다.

## 5. 고려한 대안

| 대안 | 버린 이유 |
|---|---|
| Commerce 전체를 결제까지 한 번에 구현 | 가격과 Provider가 정해지지 않았다. 필요한 것은 자격과 횟수 제한이다 |
| 자격을 Identity 계정 상태에 필드로 추가 | Identity가 요금 판단을 갖게 된다. ADR-0012·0024의 경계와 어긋난다 |
| 제품마다 자기 저장소에 한도 구현 | 세 제품이 같은 동시성·멱등 문제를 따로 풀게 된다 |
| 별도 Commerce 서비스 | ADR-0012가 물리 구현과 배포 시점을 보류했다. 지금 규모에서 운영 비용만 늘어난다 |

## 6. 발효 조건

- Architecture 검토와 Owner 승인.
- Quota 기간의 월 기준은 확정됐다(Owner 결정 2026-12-22, §3.4). 남은 조건이 아니다.
- 발효는 문서 상태가 accepted로 바뀌고 그 내용이 `main`에 병합된 때다. `dev` 병합은 발효가 아니다(DEC-179). `proposed`인 문서는 `main`에 있어도 효력이 없다.
- 발효는 구현 위임, AWS 리소스 생성, 유료 호출의 승인이 아니다. 결제 활성화와 가격 정책도 각각 별도 승인이 필요하다.
- 통합 설계에서 이 ADR과 함께 효력을 갖는 절은 그 문서 머리말의 "절별 효력" 표를 따른다. 나머지 절은 제안으로 남는다.
- 제품 거부와 정산의 경계는 통합 설계 §9.5의 예약·되돌림 행을 구현 기준으로 쓴다.
- 핵심 코드(판정·예약·원장)는 Owner의 구현 위임 뒤에 작성한다.
