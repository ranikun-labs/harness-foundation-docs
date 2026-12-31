---
title: "공통 Notification은 저장소별 Outbox로 이벤트를 발행하고 Notification 저장소는 DynamoDB로 정한다"
adr_id: "ADR-0027"
document_status: in_review
decision_status: proposed
decision_scope: architecture
owner: architecture
authors: [claude]
reviewers: []
approvers:
  - "Ranikun Labs Owner — 2026-12-23 승인 (2026-12-23 Owner가 Platform Main 세션에 직접 지시, DEC-199)"
created_at: "2026-12-21"
reviewed_at: null
approved_at: "2026-12-23"
effective_from: null
implementation_status: not_started
runtime_support_status: not_supported
product_release_status: not_released
constraints:
  - "2026-12-23 Owner 승인 기록. 최종 구조 검수 통과와 main 반영 뒤 발효 기록 커밋으로 발효한다(DEC-179: dev 병합은 발효가 아니다). 발효 기록(effective_from) 전에는 구현·Provisioning 착수 근거로 쓰지 않는다"
  - "AWS SQS Dev/Production 생성은 gate.sqs-introduction의 Gate 1 별도 Owner 승인 대상이며 이 ADR로 승인되지 않는다"
  - "업무 데이터와 Outbox를 서로 다른 저장소에 쓰는 Dual Write를 금지한다. Outbox는 Producer 자신의 저장소·트랜잭션에 둔다"
  - "Notification은 별도 MSA·별도 Database 제품을 만들지 않는다. DynamoDB는 DEC-093(V2 상태 저장소는 DynamoDB On-demand)의 방향을 따른다(해석 확인 필요, 상세 문서 결정 6 제안 기본값)"
  - "계정 정본은 복제하지 않고 발송 직전 Identity 내부 조회로 참조한다(DEC-093 계정 정본 복제 금지)(결정 12 승인, 2026-12-23)"
  - "이메일 주소는 발송 직전 Identity 서비스 인증 조회로 얻고 저장하지 않는다(결정 12 승인). 계정 상태는 모든 채널(이메일·Web Push)에서 발송 직전 계정 단위 조회로 확인한다. 이메일 주소는 이메일 채널에서만 같은 계약의 응답으로 추가로 받는다. Notification은 계정 상태도 주소도 저장하지 않는다. 별도 상태 조회 경로는 만들지 않는다. 계정 없음·탈퇴·비활성은 계약이 정한 명시적 응답 코드만 suppressed로 처리하고, 그 밖의 비정상 응답은 retry_wait와 알람이다"
  - "기존 SES는 재사용하며 인증 메일(OTP·가입 확인 등)은 이 경로로 이관하지 않는다"
  - "필수 보안 알림과 인증 메일은 기존 계약을 유지한다(Owner 승인 원문). 이 경로에 넣지 않는다는 것은 설계 해석이며, 기존 발송 경로의 코드 존재는 UNKNOWN이다"
  - "상시 서버, 신규 NAT Gateway, ElastiCache, Kafka, 카테고리별 Queue를 도입하지 않는다"
  - "Aurora는 주력 운영 저장소가 아니며 상시 운영하지 않는다. 전환기 호환 경로(PostgreSQL Outbox)에서만 Scale-to-Zero를 전제로 보정 정책(상세 설계 §3)을 쓴다. 이 정책은 주력 설계와 분리한다"
  - "Notification 전달은 at-least-once이며 exactly-once를 주장하지 않는다"
affected_docs:
  - docs/adr/ADR-0015-platform-communication-messaging-scaling.md
  - docs/adr/ADR-0020-shared-platform-postgresql-schema-ownership.md
  - docs/adr/ADR-0021-shared-audit-foundation-architecture.md
  - docs/adr/ADR-0023-sqs-messaging-and-environment-isolation.md
  - docs/adr/README.md
  - docs/architecture/backend-service-foundation/distributed-consistency-policy.md
  - docs/architecture/backend-service-foundation/shared-notification-detailed-design.md
  - docs/architecture/backend-service-foundation/README.md
  - docs/contracts/backend-service-foundation/event-envelope-contract.md
evidence_refs:
  - "Owner 제공 설계 입력 v0.1 (2026-12-21, 정본 아님)"
  - "Owner 설계 입력(2026-12-21, 출처 확인 중): Notification 저장소 DynamoDB 우선; PostgreSQL Producer는 자기 DB 트랜잭션 + 로컬 Outbox; DynamoDB Producer는 TransactWriteItems + Outbox 이벤트; 공통 전달 SQS + DLQ; Consumer·Dispatch Lambda 우선; 기존 SES 재사용"
  - "docs/adr/ADR-0021 §6.9 Producer-owned Outbox 및 Notification을 미래 Producer 후보로 기재한 항목"
  - "docs/adr/ADR-0023 §4·§5 SQS Standard·멱등·DLQ 계약, catalog gate.sqs-introduction (deferred)"
  - "docs/contracts/backend-service-foundation/event-envelope-contract.md (canonical snake_case envelope)"
  - "ADR-0025(relational-first DynamoDB-first)와 ADR-0026(Serverless 전환)은 dev(74431a2 기준)에 있다. 머리말은 둘 다 document_status: proposed, decision_status: accepted_with_constraints다. 이 ADR은 두 문서의 발효를 전제로 하지 않으며, 두 문서의 방향이 바뀌면 재검토한다"
  - "DEC-093 (2026-12-08, RPL-422): V2 상태 저장소 DynamoDB On-demand, 계정 정본 복제 금지"
  - "상세 설계 v2: docs/architecture/backend-service-foundation/shared-notification-detailed-design.md (독립 설계 검수 지적 반영; main에 없으므로 검토 기준은 dev 04a590d647b8ebcf8fc9a42229825b3b51e10523의 동일 경로)"
supersedes: []
superseded_by: []
superseded_scope: []
remaining_valid_scope:
  - "ADR-0015 §7.6 Transactional Outbox 비강제 원칙, ADR-0021 Producer Outbox 소유 원칙, ADR-0023 SQS 목표 Provider·DLQ 계약은 그대로 유지"
replacement_decision_refs: []
---

# ADR-0027: 공통 Notification은 저장소별 Outbox로 이벤트를 발행하고 Notification 저장소는 DynamoDB로 정한다

## 1. Decision Summary

Ranikun Labs는 Dev AI, Finance, Carelog가 공유하는 알림 기능을 다음 방식으로 구현하기로 제안한다.

```text
We will:
- 이벤트 발행 원자성은 Producer 저장소별 Outbox로 확보한다.
  - PostgreSQL Producer: 자기 DB 트랜잭션 안에 Outbox 행을 기록하고 Relay가 발행한다.
  - DynamoDB Producer: TransactWriteItems로 도메인 항목과 Outbox 항목을 함께 기록하고, Streams가 깨운 Relay가 발행한다. 놓친 건은 GSI 보정이 발행한다.
- Notification 저장소는 DynamoDB로 한다(Intent, Inbox, Dispatch, Preference, Subscription, Schedule).
- 공통 전달은 SQS Standard 구독 큐 1개와 DLQ 1개(환경별)로 한다. Consumer와 Dispatch는 Lambda를 우선한다.
- 발송 채널은 Email(기존 SES 재사용), In-App Inbox, Web/PWA Push로 한다. 네이티브 앱 푸시는 제외한다.
```

적용 범위와 제약은 다음과 같다.

- 업무 데이터와 Outbox를 서로 다른 저장소에 쓰는 Dual Write는 금지한다.
- 별도 Notification MSA나 새 데이터베이스 제품은 만들지 않는다.
- 기존 계약(Event Envelope, Shared Audit 계약, ADR-0023 Gate)은 이 ADR로 바꾸지 않는다.
- 이 ADR은 2026-12-23 Owner 승인 기록을 가진 설계 결정이다. 발효는 최종 구조 검수 통과와 main 반영, 발효 기록 뒤다(DEC-179). 실제 AWS 리소스 생성, Queue 생성, Lambda 배포는 포함하지 않는다.

## 2. Status

### Document Status

```text
document_status: in_review
decision_status: proposed  # 승인 대기. 발효 기록 커밋에서 accepted로 바꾼다
effective_from: null  # main 반영 뒤 발효 기록 커밋에서 채운다
implementation_status: not_started
runtime_support_status: not_supported
product_release_status: not_released
```

### Owner 설계 입력 (2026-12-21, 출처 확인 중)

- Notification 저장소는 DynamoDB를 우선한다.
- PostgreSQL Producer는 자기 DB 트랜잭션과 로컬 Outbox를 쓴다.
- DynamoDB Producer는 TransactWriteItems와 Outbox 이벤트를 쓴다.
- 공통 전달은 SQS와 DLQ를 쓴다. Consumer와 Dispatch는 Lambda를 우선한다.
- 기존 SES를 재사용하고 인증 메일은 이관하지 않는다.

2026-12-23 Owner 승인으로 결정 2·3·5·11·12가 승인됐다(§8). 설계 입력 자체의 출처 확인은 별도다. 아래 항목은 여전히 승인되지 않았다.

- AWS Dev/Production Queue, DLQ, Lambda, Table의 실제 생성
- Gate 1 SQS Dev Provisioning
- 비밀값(VAPID 키 등) 생성과 보관
- 실제 Producer 구현 착수

### Approval Gate

- 2026-12-23 Owner 승인(결정 2·3·5·11·12, 세부는 §8). 최종 구조 검수 통과와 main 반영 시 발효한다(DEC-179: dev 병합은 발효가 아니다).
- 승인 기록: `docs/decisions/decision-log.md`의 DEC-199(RPL-578).
- 상세 설계 문서 §16의 Owner 결정 5건(2·3·5·11·12). 정본 개정 필요 10건, 설계 기본값(제안) 6건, 문서 정합화 10건은 상세 설계 §14에서 처리한다.

### 발효 조건과 발효 뒤 진행

이 ADR은 아래 조건이 모두 충족되기 전까지 발효 근거가 아니다. 상태는 2026-12-28 기준이다.

검수 기준은 최종 HEAD다. 문서를 바꾸면 그 최종 HEAD에 대한 독립 검수 PASS가 있어야 이 조건이 충족된다. 검수 완료 기록: PR 234 병합(검수 HEAD `625bd081`, MERGE_READY, dev 병합 `28cc0b64`). 앞선 기록은 PR 230(HEAD `3239fc7c`, dev 병합 `2168a51`)과 PR 232(HEAD `c0f92d75`, dev 병합 `78e56fea`)다. 바뀐 부분은 Delta 재검수 대상이다. 2026-12-24 점검 때도 발효하지 않았다. 이 표의 상태가 그 뒤의 기준이다.

| 조건 | 현재 상태 (2026-12-28) | 남은 일 | 담당 |
|---|---|---|---|
| 최종 HEAD 독립 검수 PASS 기록 | PR 234 병합 완료(검수 HEAD `625bd081`, MERGE_READY, dev 병합 `28cc0b64`). 이 표를 바꾼 뒤의 최종 HEAD는 Delta 검수 대기. Writer 자체 검증은 독립 검수가 아니다 | 바뀐 최종 HEAD의 Delta 검수 PASS | 다른 AI Reviewer |
| 이 변경의 main 반영(distributed-consistency-policy §5.0 DynamoDB Outbox 추가 포함) | dev 반영은 확인됨(§5.0). main 반영은 아직 아니다 | dev → main 승격 PR | Owner 확인(main 승격) |
| 발효 기록 커밋(`effective_from`, `decision_status`, `reviewers`, `reviewed_at`) | 미충족 | main 반영 뒤 상태 필드만 바꾸는 기록 PR. 이 PR도 검수와 승격을 거친다 | AI 작성, main 반영은 Owner |
| ADR-0023 §8 예외(§4.4) | 충족(DEC-208). 본문 상호 참조만 둔다 | 없음 | — |
| 처리 기록 30일과 재발행 기한 P + 14일(N3) | 충족(DEC-212). 상세 설계 §6.3에 이 PR에서 반영했다. 첫 발행 시도 시각 기록(확장 E-3)은 구현 전이다 | 없음(구현은 RPL-579 범위) | — |
| 계정 단위 평판 위험(O-14) | 발효 조건 아님(DEC-212 N1). 실제 메일 발송을 켜기 전 필수 조건 | 메일 발송 전 Owner 확인 | Owner |
| RPL-579 시작 조건(상세 설계 §19.1) | 발효 조건 아님(구현 착수 조건). 처리 기록 보존과 재발행 기한은 결정됨. Intent 보존은 미결 | 상세 설계 §19.2 결정 2 | Owner |

발효에 필요한 것(효력 조건): (a) 최종 HEAD 독립 검수 PASS 기록(표 1행), (b) main 반영(dev → main 승격 PR, Owner 확인), (c) 발효 기록 커밋. 구현 착수에 필요한 것(발효 조건 아님): 미결 Owner 결정 5건(결정 1은 RPL-579·581 전, 결정 2는 RPL-579 전, 결정 3·5는 RPL-580·581 전, 결정 4는 RPL-580·581 전), Identity 탈퇴 이벤트 계약(`identity.account.deleted`는 Draft 후보뿐이다. 상세 설계 §9.4 (d)), `requeueDead` 거부 확장 E-5(모듈 구현), DEC-093 해석 확인(상세 설계 §19.2 확인 요청). 발효 조건이 충족돼도 이 구현 착수 조건이 남으면 구현은 시작하지 않는다.

발효 뒤 시작 순서는 Owner 2026-12-24 지시를 따른다. RPL-579는 Intent 보존이 결정된 뒤 시작한다. RPL-581·585·590은 각자의 선행 조건(Identity 계약 개정, IAM, O-10·O-4·O-6·D25·O-13 결정, Gate 1 등)이 끝난 뒤 시작한다. 독립적으로 준비할 수 있는 후속 알림 작업은 병렬로 진행할 수 있다. Identity 계약 개정, IAM, Gate 1 SQS Dev 생성은 여전히 별도 선행 승인·Gate 대상이다.

### 발효 조건 변경 기록 (2026-12-26)

Owner 원문(2026-12-26): "전부 허가하니까 나한테 뭍지마 오너결정임". Main이 추천안 A 8건의 승인으로 해석했다(추천안 A로 해석). 승인 기록은 `docs/decisions/decision-log.md`의 DEC-212.

| 항목 | 기존 발효 조건 | 바뀌는 점 | 적용 조건 | 남는 위험·미결 |
|---|---|---|---|---|
| N1 · 계정 단위 SES 평판(O-14) | 발효 조건. 확인 전에는 발효하지 않음 | 발효 조건에서 뺀다. 위험 수용이 아니다 | 실제 메일 발송을 켜기 전 필수 조건. 확인 전에는 알림 메일을 보내지 않는다 | 같은 SES 계정에서 알림 메일의 반송·불만이 늘어 자동 중단이 발동하면 인증 메일 도달이 영향받을 수 있다 |
| N2 · 밀린 건 재전달 | 보조 Lambda 대상 여부 미확정(C-2). 발효 전에는 예외 대상으로 읽지 않음 | 밀린 DynamoDB Outbox 건의 재전달은 예약으로 짧게 도는 보조 Lambda로 한다. 상시 Worker는 두지 않는다 | DEC-208 한정 예외 안. ADR-0027 발효 뒤 적용. PostgreSQL Outbox 실행 방식은 정하지 않음(ADR-0023 방식 유지) | C-2의 나머지 대상(SES 결과 수신, Outbox 측정, 만료 sending 보정)은 이 결정으로 정해지지 않았다. Owner 확인 필요 |
| N3 · 처리 기록 30일과 재발행 기한 P + 14일 | 상세 설계 §19.1 시작 조건(발효 전 16일 설계값) | 처리 기록 30일(최초 기록 시각 기준). 재발행은 첫 발행 시도 뒤 14일까지만 하고, 기한 밖이거나 P를 모르면 자동 재발행하지 않고 사람이 확인한다 | 내부 이벤트 전달에만 적용. 외부 메일·푸시 unknown_outcome 재발송 금지는 그대로(DEC-199) | 기한 판정에는 첫 발행 시도 시각 P를 기록하는 확장 E-3가 필요하다(상세 설계 §4.7). 구현 전 |

#### 실제 메일 발송 전 필수 조건 (발효 조건 아님)

- 계정 단위 SES 평판 위험(O-14)을 Owner가 확인한다. 확인 전에는 알림 메일을 보내지 않는다.

## 3. Context

### 3.1 문제

세 제품이 같은 방식으로 알림을 필요로 한다.

| 제품 | 알림 원천 사건 | 이 ADR에서 다루는 범위 |
|---|---|---|
| Dev AI | 비동기 작업 완료, 계정 관련 공지 | 완료 사실 통지 |
| Finance | 리서치 완료, 관심 항목 변화 | 사실 통지만. 매수 타이밍 등 판단 알림은 제외 |
| Carelog | 일정 리마인더, 후속 업무 | 리마인더 발송 예약. 리마인더 원천 소유자는 Drift D13로 보류 |

알림 기능을 각 제품이 따로 만들면 발송 중복 제어, 수신 설정, 실패 복구, 개인정보 통제가 세 번 생긴다. 반대로 한 곳에서 업무 DB를 직접 조회하거나 업무 DB와 Notification DB에 동시에 쓰면 정합성이 깨진다.

이 ADR은 두 가지를 정한다.

1. 업무 상태 변경과 알림 사건의 기록을 원자적으로 묶는 방법
2. 알림 자체의 저장소와 전달 경로

### 3.2 현재 정본이 허용하는 범위

- `distributed-consistency-policy.md` §5: 업무 변경과 Outbox 기록은 같은 로컬 트랜잭션이어야 하며, 중요 상태 전파에서 무관한 DB 커밋 전후의 직접 발행은 충분하지 않다. 모든 이벤트에 Outbox를 강제하지는 않는다.
- ADR-0021 §6.9: Producer Outbox는 Producer 소유 Schema에 둔다. `audit` Schema에 Producer Outbox를 두지 않는다. 미래 Producer 후보에 Notification이 포함돼 있다.
- ADR-0023: 목표 Provider는 SQS Standard, 구독자별 Queue와 DLQ, Commit 후 Delete 원칙을 따른다. 단 Gate 1 Dev 생성은 별도 승인 전까지 실행하지 않는다.
- Event Envelope: snake_case canonical 형식과 at-least-once 전달을 따른다.
- ADR-0025, ADR-0026: dev(74431a2 기준)에 있다. 머리말은 둘 다 `document_status: proposed`, `decision_status: accepted_with_constraints`다. 이 ADR은 두 문서의 발효 여부에 의존하지 않도록 Relay 위치와 Outbox 저장소를 제품별로 분리했다. 두 문서의 DynamoDB 중심 방향이나 Aurora 유지 계약이 바뀌면 Producer Outbox 위치를 재검토한다.

### 3.3 공백

- `distributed-consistency-policy.md`와 Event Envelope에는 DynamoDB Outbox 패턴이 없다(Drift D1).
- 현재 정본에는 알림 전용 저장소, 예약, Push 구독 모델이 없다.

## 4. Decision

### 4.1 저장소별 Outbox 전략

| Producer 저장소 | 원자 기록 | 발행 방식 | 근거 |
|---|---|---|---|
| PostgreSQL (Aurora, 전환기 호환 경로) | 도메인 변경과 `outbox` 행을 같은 로컬 트랜잭션에 기록 | 커밋 직후 빠른 경로 발행 + 깨어 있을 때 보정(하트비트 600초 이내) + 3시간 강제 보정 | 짧은 주기 폴링은 auto_pause를 깨고, 30분 주기는 하루 약 12시간 최소 용량을 유지시킨다. 상세 근거는 상세 설계 §3 |
| DynamoDB | TransactWriteItems로 도메인 항목과 `outbox` 항목을 같은 트랜잭션에 기록 | DynamoDB Streams가 Relay Lambda를 깨움(빠른 경로) + GSI 보정(독립 10분 주기, 처리 시각이 지난 미발행 건 회수) | Streams 보존 기간(24시간)을 넘긴 건도 GSI에 남아 있어 회수한다. 상세 설계 §4 |

Outbox 행의 소유권은 Producer에 있다. Notification 저장소에는 Producer의 Outbox를 두지 않는다.
DynamoDB Outbox의 기록·임대·재시도·DEAD는 공통 모듈 `foundation-outbox`(RPL-599, platform-services dev 537dca2 병합)를 재사용한다.

### 4.2 Notification 저장소

Notification 소비 측 데이터(Intent, Inbox, Dispatch, Preference, Push Subscription, Schedule)는 DynamoDB 2개 테이블로 구성한다.

- `notification-core`: 사용자 단위 데이터(Inbox, Preference, Subscription)와 Intent, ProcessedEvent
- `notification-pipeline`: Dispatch와 Schedule

테이블 수, 키 설계, GSI, 조건부 쓰기 경계는 상세 설계 §5에서 정한다.

### 4.3 전달 경로

```text
Producer 트랜잭션 + Outbox
→ Relay(빠른 경로 + 보정 경로)
→ SQS Standard 수신 큐(환경별 1개) + DLQ(환경별 1개)
→ Notification Consumer(Lambda)
→ Intent / Inbox / Dispatch 원자 기록 후 ACK
→ Dispatch Worker(Lambda)
→ 채널 발송(SES, Web Push)
```

- 외부 발송 호출은 DB 트랜잭션 밖에서 한다.
- ACK는 DB 원자 기록 성공 뒤에만 한다.

### 4.4 Consumer·Dispatch 실행 환경

- Consumer와 Dispatch는 Lambda를 우선한다.
- 상시 서버, 상시 Worker, ECS 상시 Task는 도입하지 않는다.
- [ADR-0023 §8](ADR-0023-sqs-messaging-and-environment-isolation.md#8-비용운영보안과-provisioning-trigger)의 "내부 Job = Spring Boot Application Worker + JPA"는 알림 파이프라인(Lambda + DynamoDB lease)에 적용하지 않는다. 이 ADR의 명시적 예외다(2026-12-24 Owner 승인, DEC-208, Shared Notification 한정). 적용 범위: ADR-0027이 main에서 발효한 때부터, 알림 Consumer·Dispatch·예약 발화·알림용 DynamoDB Relay에 한정한다. 제품의 일반 내부 Job은 제외한다. 보조 Lambda(SES 결과 수신, Outbox 측정, 만료된 sending 보정)의 대상 여부는 미확정이다(Owner 결정 C-2). 그때까지 예외 대상으로 읽지 않는다. 전환기 Aurora Relay 포함 여부는 원문에 없어 미확정이며 포함으로 읽지 않는다. 근거: 공통 Outbox 모듈이 이미 DynamoDB Adapter와 실행기로 이 방식이다. 2026-12-26 Owner 결정(N2, 추천안 A로 해석): 밀린 DynamoDB Outbox 건의 재전달은 예약으로 짧게 도는 보조 Lambda로 한다. 상시 실행 서버는 두지 않는다. PostgreSQL Outbox의 실행 방식은 이번에 정하지 않는다.
- 주력 경로(DynamoDB)의 Lambda는 VPC 밖에서 돌며 VPC 고정비가 없다.
- 전환기 Aurora Relay의 접근 방식은 A·B·C 중 C(Producer 앱 안 보정)가 제안 기본값이다. SQS Interface Endpoint 고정비는 방식 A에서 생긴다(상세 설계 §3.9, Drift D6).

## 5. 대안과 버리는 것

| 대안 | 채택 여부 | 이유와 버리는 것 |
|---|---|---|
| 업무 트랜잭션 후 SQS 직접 발행 | 버림 | DB 커밋과 발행 사이 장애에서 이벤트가 유실된다. 중요 상태 전파 기준 미달 |
| 업무 DB와 Notification DB에 동시 쓰기 | 버림 | Dual Write 금지 정책 위반. 부분 실패 보정 책임이 생긴다 |
| 모든 Producer 이벤트를 Notification 중앙 DB에 먼저 기록 | 버림 | 중앙 Outbox는 Producer 소유 원칙과 충돌하고 Dual Write를 만든다 |
| Aurora 1초 주기 폴링 Relay | 버림 | 상시 깨어 있어 Scale-to-Zero 이점을 없앤다 |
| 30분 고정 주기 보정 | 버림 | 호출마다 최소 900초 깨움 → 하루 약 12시간 최소 용량 유지. 3시간 강제 + 깨어 있을 때 보정으로 대체 (상세 설계 §3.4) |
| pg_cron 또는 DB 내부 스케줄러 Relay | 버림 | DB 인스턴스를 계속 깨운다. 현재 정본도 `pg_cron`을 MVP 기본 의존성으로 두지 않는다 |
| 상시 ECS Worker 또는 EC2 Relay | 버림 | 상시 서버 금지 |
| SNS Fan-out | 보류 | 구독자 3개 이하에 독립 필터·재시도 요구가 확인되지 않는다. ADR-0023 §3 기준으로 후속 결정 |
| 카테고리별 SQS Queue(Dev AI, Finance, Carelog 또는 채널별) | 버림 | 큐 증가와 운영 복잡도. 분류는 메시지 `event_type` allowlist와 Dispatch 테이블에서 한다 |
| Notification을 PostgreSQL에 둠 | 버림(현재) | Owner 설계 입력(출처 확인 중)이 DynamoDB 우선이다. 단 ADR-0026의 전환 방향이 바뀌면 재검토한다 |
| 채널별 Dispatch Queue 분리 | 보류 | SES 발송 한도는 Lambda reserved concurrency로 제한한다. 측정 후 필요하면 재검토 |

## 6. 결과

### 좋아지는 것

- 업무 변경과 알림 사건의 기록이 같은 저장소 트랜잭션 안에서 함께 일어난다.
- 알림 전달의 단일 경로와 단일 DLQ를 공유한다.
- 상시 서버와 NAT를 추가하지 않는다. 주력 경로는 Aurora를 깨우지 않는다. 전환기 호환 경로의 보정이 DB를 깨우는 횟수는 하루 8회 이하로 제한한다(상세 설계 §3.4).

### 대가와 위험

- Producer마다 Outbox 기록과 Relay 연결이 필요하다. DynamoDB 쪽 기록·임대·실행기는 공통 모듈(`foundation-outbox`, RPL-599)이 platform-services dev에 있다. PostgreSQL Adapter, SQS 발행, Consumer, 앱 연결은 없다(상세 설계 §4.7).
- 빠른 경로와 보정 경로가 같은 이벤트를 두 번 발행할 수 있다. Consumer 멱등성이 필수다.
- 주력 경로(DynamoDB)에서 Streams가 놓친 건은 10분 주기 보정이 회수한다. 이 약 10분은 막힌 항목이 없을 때만 성립한다. 막힌 항목이 샤드 앞쪽에 많으면 정상 건이 여러 실행 동안 밀릴 수 있다(상세 설계 §4.3). 전환기 PostgreSQL 경로는 트래픽이 없을 때 방치된 Outbox 건의 최악 지연이 3시간(강제 보정 주기)이다. 트래픽이 있으면 빠른 경로와 깨어 있을 때 보정으로 수 분 안에 발행된다. 최악 지연 기준은 결정 1의 제안 기본값이다(Owner 확인 대상).
- 이메일과 Web Push의 발송 결과가 불확실하면 재발송하지 않으므로 누락으로 보일 수 있다. In-App 설정이 켜진 경우 Inbox가 보완한다(상세 설계 §7.4, §17).
- 알림 전용 발송 주소를 써도 SES 계정 단위 평판은 분리되지 않는다. 반송·불만 증가로 자동 중단이 발동하면 인증 메일 도달이 영향받을 수 있다(상세 설계 §11.5, O-14).
- 전환기 Aurora Relay의 접근 비용은 방식마다 다르다. 방식 A는 Interface Endpoint 고정비(약 20 USD 이상)가 있고, B는 사용량 과금이며, C는 추가 고정비가 없다. 결정 4의 제안 기본값은 C다(상세 설계 §3.9).
- 보정이 DB를 깨우는 횟수는 하루 8회 이하로 제한한다(상세 설계 §3.4).
- ADR-0026의 전환 방향이 Carelog·Finance의 DynamoDB 전환으로 정해지거나 바뀌면 Aurora용 Relay는 해당 제품에서 불필요해질 수 있다. 그때 Relay 구현을 재평가해야 한다.

### 숨은 비용

- 두 저장소 방식(PostgreSQL Outbox와 DynamoDB Outbox)을 모두 운영한다. 관측, 재처리 Runbook, 테스트 조합이 두 배가 된다.
- 조회용 GSI와 TTL 정책이 개인정보 보존 정책과 맞아야 한다.

## 7. 기존 ADR과의 관계

| 기존 문서 | 관계 | 설명 |
|---|---|---|
| ADR-0015 §7.6 | 확장 | Outbox를 모든 Event에 강제하지 않는 원칙을 그대로 따른다. 알림 Producer는 Criticality 분류에 따라 Outbox를 쓴다 |
| ADR-0020 | 확장 | Producer Outbox를 Producer Schema에 둔다는 원칙을 DynamoDB Producer에도 같은 소유권으로 확장한다. 대체하지 않는다 |
| ADR-0021 §6.9 | 확장 | Producer-owned Outbox 원칙을 알림 Producer에 적용한다. Shared Audit 의미와 Ledger는 변경하지 않는다 |
| ADR-0023 | 확장, 단 §8 실행 모델은 예외 | §8의 "내부 Job = Spring Boot Worker + JPA"는 알림 파이프라인(Lambda + DynamoDB lease)에 적용하지 않는다. §4.4의 명시적 예외(2026-12-24 Owner 승인, DEC-208)로 처리한다. ADR-0023 본문은 바꾸지 않고 상호 참조만 둔다. SQS Provider·DLQ 계약은 그대로 적용. Gate 1 Dev Queue 생성은 별도 승인 대상이다 |
| DEC-093 (V2 상태 저장소 DynamoDB, 계정 정본 복제 금지) | 준수 | 계정 정본을 복제하지 않는다. 발송 직전 Identity 내부 조회(참조)로 확인한다(결정 12 승인, 2026-12-23. 연락처 사본 금지 해석은 확인 필요) |
| ADR-0025 (dev 반영, document_status proposed, decision_status accepted_with_constraints) | 재검토 조건 | 설계는 DynamoDB 중심 방향과 같은 방향이다. 이 방향이 바뀌면 재검토한다. 발효 여부에 의존하지 않는다 |
| ADR-0026 (dev 반영, document_status proposed, decision_status accepted_with_constraints) | 재검토 조건 | Carelog·Finance의 Aurora 유지 여부가 바뀌면 Producer Outbox 위치를 재검토한다 |

이 ADR은 기존 ADR을 대체하거나 부분 대체하지 않는다. `supersedes`, `superseded_by`는 비워 둔다.

## 8. 미결정과 Owner 결정 필요

상세 설계 문서 §16의 Owner 결정(분류 1, 실제 제품·보안·비용) 5건이다. 추천 1개씩이다.

- 승인(2026-12-23): 일반 이메일·Web Push 결과 불명 건은 재발송하지 않는다. 이메일 조정은 결정 11의 결과 수신을 전제로 한다
- 승인(2026-12-23): Inbox 보존 90일
- 승인(2026-12-23): 일정 사실과 변경·취소의 정본은 Carelog가 소유하고, Notification은 발송 예약과 전달을 담당한다
- 승인(2026-12-23): 알림 전용 발송 주소와 반송·불만 증가 시 자동 중단(기준 수치는 제안값). 계정 단위 평판 위험 수용은 미결(O-14)
- 승인(2026-12-23): 이메일 주소는 저장하지 않고 발송 직전 Identity 서비스 인증 조회로 얻는다. 이메일 주소는 이메일 채널에서만 같은 응답으로 추가 수신하고, 계정 상태는 모든 채널에서 발송 직전 계정 단위 조회로 확인한다(결정 12)

제안 기본값으로 둔 항목(결정 1·4·6·7·9·10·14)과 정본 개정 항목(분류 2)은 상세 설계 §14에서 처리한다. 큐 생성과 비밀값 생성은 기존 Gate가 그대로 적용된다.

## 9. 검증 계획

이 ADR은 설계 결정이며 실행 검증을 포함하지 않는다. 승인 후 다음을 검증한다.

- Producer별 Outbox 원자성 테스트: 도메인 변경과 Outbox 기록의 부분 실패 시나리오
- 전환기 Aurora Scale-to-Zero 영향 측정: 보정 주기(깨어 있을 때 보정, 3시간 강제)에서 auto_pause 동작 확인
- Consumer 중복 전달 테스트: 같은 `event_id` 2회 전달 시 효과 1회
- DLQ 재처리 리허설: Dev 격리 환경에서만
- 비용 실측: 상세 설계 §12의 가정 대비 실제 사용량

NOT_RUN 사유: 이 Writer 작업은 문서 작성 범위이며 AWS 리소스, 코드, 측정 환경을 만들지 않는다.
