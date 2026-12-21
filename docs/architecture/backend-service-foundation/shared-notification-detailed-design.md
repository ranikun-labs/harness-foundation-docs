# 공통 Notification 상세 설계 (RPL-578)

- Status: Proposed (설계 v2, 검수 지적 반영. 독립 설계 검수 재확인 대상)
- Decision record: [ADR-0027](../../adr/ADR-0027-shared-notification-outbox-and-dynamodb.md)
- Epic: RPL-577 Shared Notification
- Scope: Dev AI, Finance, Carelog가 공유하는 알림의 계약, 저장 구조, 전달 경로, 복구, 비용, 구현 순서
- Implementation completed: No
- Runtime supported: No
- AWS 리소스 생성·승인: 없음. 큐·테이블·IAM 생성은 운영 세션(platform-infra) 요청으로 분리한다. Gate 1 Dev Queue 생성은 별도 Owner 승인 대상이다.
- 입력: Owner 설계 입력 v0.1(2026-12-21, 정본 아님). 충돌은 §14 Drift로 보고한다.
- 동결 규칙: 이 문서의 §5(스키마), §6(소비 규칙), §7(발송 상태 기계), §10(봉투 매핑)이 레인 B~F의 계약 원본이다. 레인 구현은 이 절을 소비만 하며, 바꿀 때는 이 문서를 먼저 고친다.

## 0. 결론 요약

각 항목은 결론 한 줄이다. 근거와 트레이드오프는 해당 절에 있다.

| 항목 | 결론 | 절 |
|---|---|---|
| a. Relay와 Aurora Scale-to-Zero | 짧은 주기 폴링 금지. 발행은 커밋 직후 빠른 경로 + "DB가 깨어 있을 때만 보정" + 3시간 강제 보정. 최악 지연 3시간(방치된 건, 트래픽 없을 때) | §3 |
| b. DynamoDB Streams 실패 복구 | Streams 재시도 제한과 실패 목적지, 24시간 넘은 건은 GSI 보정으로 회수 | §4 |
| c. DynamoDB 접근 패턴 | 테이블 2개, sparse GSI 2개, 조건부 쓰기로 고유성 보장, 예약은 정본 항목과 due 포인터 분리 | §5 |
| d. Consumer 멱등성과 ACK | 검증 실패는 ACK하지 않고 DLQ로 보낸다. 성공 기록은 한 TransactWriteItems 뒤 ACK | §6 |
| e. Lease·재시도·불확실 결과 | `sending` 기록 뒤에만 외부 호출. 만료된 `sending`은 이메일이면 재발송 없이 unknown_outcome. 시도 횟수는 claim마다 증가 | §7 |
| f. 예약 발화·변경·취소 | 발화(Schedule→FIRED)와 Intent·Inbox·Dispatch 생성을 한 트랜잭션으로 묶는다. 중복 생성 없음, 누락은 재시도 간격만큼 지연될 수 있음 | §8 |
| g. 발송 직전 재검증·개인정보 | 계정·연락처는 복제하지 않고(DEC-093) 발송 직전 Identity 내부 조회로 확인. 구독·수신 설정·예약·세션·만료는 Notification 소유 상태로 확인. 판단 불가면 미발송 | §9 |
| h. Envelope 명명 | 정본 snake_case envelope. 입력 camelCase 필드는 payload로 옮긴다 | §10 |
| i. DLQ 런북·관측·큐 수 | 환경별 수신 큐 1 + DLQ 1. 보존: 수신 큐 4일, DLQ 14일 | §11 |
| j. 비용 | 최대 고정비는 VPC 경로 비용(Interface Endpoint 또는 Data API 방식 선택에 따라 다름). 사용량 비용은 작다. 단가는 재확인 전 추정 | §12 |
| k. 물리 결정 | 테이블 2, GSI 2, 수신 큐 1 + DLQ 1(환경별), Relay 빠른 경로 즉시·보정 3시간 + 깨어 있을 때 보정 | §13 |
| l. Drift | 24건. Owner 결정 필요 14건 | §14, §16 |
| m. 구현 레인 | RPL-579 → RPL-580 → (RPL-581 ∥ RPL-585) → RPL-590. Identity 조회·SES 결과 수신·Producer 구현은 현재 레인에 없어 후속 티켓 후보 | §15 |

## 1. 배경과 범위

### 1.1 해결할 문제

- 업무 상태가 바뀌었을 때 사용자에게 알려야 하는 사건이 빠지지 않아야 한다.
- 같은 사건이 여러 번 전달돼도 알림은 한 번만 보여야 한다.
- 발송 결과를 모르는 상황에서 중복 발송과 누락 중 무엇을 택할지 정해야 한다.
- 알림 내용과 로그에 민감정보가 들어가지 않아야 한다.

### 1.2 포함하지 않는 것

- 네이티브 앱 푸시(APNs, FCM)
- 인증 메일(OTP, 가입 확인) 이관. 이 경로와 SES 평판을 공유하므로 §11.5에서 위험만 다룬다.
- Producer 측 도메인 구현과 Identity 이벤트 발행 구현(후속 티켓 후보, §15.4)
- 실제 AWS 리소스 생성과 배포
- Shared Audit 이벤트(RPL-107 범위)

### 1.3 용어

| 용어 | 의미 |
|---|---|
| Outbox | Producer가 업무 변경과 같은 트랜잭션에 쓰는 발행 대기 기록 |
| Relay | Outbox를 읽어 SQS로 보내고 발행 완료를 표시하는 실행 단위 |
| Intent | 하나의 알림 의도. 수신자·템플릿·업무 키 기준으로 한 번만 생성된다 |
| Inbox | 사용자 앱 안의 알림 목록 항목 |
| Dispatch | Intent 한 건을 채널 한 곳으로 보내는 작업 단위. 상태와 lease를 가진다 |
| Schedule | 미래 시각에 Intent를 만들 예약. 정본 항목과 due 포인터로 나뉜다 |
| 참조 조회 | 계정 정본을 복제하지 않고, 발송 직전 원천(Identity 내부 API)에 조회해 쓰고 버린다(DEC-093 참조 방식). 저장하지 않는다 | §9.1 |
| Tombstone | 취소된 예약의 종결 기록. 늦게 도착한 생성 이벤트를 막는 데 쓴다 |

## 2. 구성과 데이터 흐름

```text
[Producer: PostgreSQL 또는 DynamoDB]
   업무 변경 + outbox 기록 (같은 트랜잭션)
        |
        |-- 빠른 경로: 커밋 직후 발행 시도
        |-- 보정 경로: 깨어 있을 때 보정 + 3시간 강제 보정 (§3)
        v
[SQS Standard: notification-intake-<env>] --(redrive)--> [DLQ: notification-intake-dlq-<env>]
        |
        v
[Consumer Lambda]
   봉투·스키마 검증 (실패 시 ACK 없이 재수신 -> DLQ)
   순서 규칙 적용 (§6.5, 예약 이벤트)
   TransactWriteItems: ProcessedEvent + Intent + Inbox + Dispatch(채널별) [+ Schedule 발화]
   성공 후 ACK
        |
        v
[Dispatch Lambda] (due 인덱스 1분 주기)
   claim(lease, attempt+1) -> 재검증(§9) -> sending 기록(fence) -> 채널 호출(트랜잭션 밖) -> 결과 기록(fence 조건)
        +-- Email: 기존 SES (알림 전용 configuration set, §11.5)
        +-- Web Push: Push API(VAPID)
        +-- In-App: Inbox 자체가 최종 상태 (외부 호출 없음)
```

예약 발화는 별도 sweeper가 아니라 due 포인터를 읽는 1분 주기 Lambda가 수행한다(§8).

## 3. (a) PostgreSQL Relay와 Aurora Scale-to-Zero

### 3.1 질문

Relay가 Outbox를 주기적으로 읽으면 Aurora Scale-to-Zero의 자동 일시 정지를 깨는가? 깨면 얼마나 깨는가?

### 3.2 전제

- auto_pause 기준은 Owner 입력 900초다. 리포지토리 안에서 근거를 찾지 못했다(Drift D15).
- 일시 정지는 마지막 DB 활동(연결 포함) 뒤 900초가 지나야 한다. 재개에는 수 초가 걸린다고 가정한다(NOT_RUN, 측정 필요).
- 보정 호출 한 번이 DB를 깨우면 최소 900초 동안 최소 용량을 유지한다고 가정한다. 호출 처리 시간은 무시한다.

### 3.3 결론

- 짧은 주기 폴링 Relay는 채택하지 않는다.
- 발행은 두 경로로 한다.
  1. 빠른 경로: 업무 트랜잭션을 수행하는 요청이 커밋 직후 같은 Outbox 행을 SQS로 보낸다. 성공하면 `published_at`을 기록한다. 이때 DB는 이미 깨어 있으므로 추가 깨움이 없다.
  2. 보정 경로: 두 조건 중 하나일 때만 sweep을 실행한다.
     - 깨어 있을 때 보정: 하트비트 항목 `dbTouchedAt`이 현재 시각 기준 600초 안이면 DB가 깨어 있다고 보고 즉시 sweep한다. 추가 깨움이 없다.
     - 강제 보정: 마지막 sweep 뒤 3시간이 지났으면 DB를 깨워 sweep한다.
- 하트비트: Producer 요청 경로가 DB를 쓸 때마다 `dbTouchedAt`을 갱신하되, DynamoDB 쓰기는 5분에 한 번만 한다(조건부 갱신). 쓰기 비용은 작다.
- 판정 기준 600초 = 일시 정지 기준 900초 − 하트비트 쓰기 간격 300초. 기록된 시각은 실제 마지막 DB 접속보다 최대 300초 뒤처질 수 있으므로, 기록 기준 600초 이내면 실제로도 900초 이내에 접속한 것이 보장된다.
- Lambda는 호출마다 DB 연결을 열고 호출이 끝나기 전에 닫는다. 연결 풀을 호출 사이에 유지하지 않는다. 열린 연결은 일시 정지를 막을 수 있다고 본다(NOT_RUN, 측정 필요).

### 3.4 주기 비교 (숫자)

가정: 최소 용량 유지 시간 = 호출 한 번당 900초(일시 정지 기준), 호출은 겹치지 않는다.

| 보정 방식 | 하루 호출 수 | 하루 최소 용량 유지 시간(상한) | 최악 지연(방치된 건) |
|---|---|---|---|
| 30분 고정 주기(이전 v1 안) | 48 | 약 12시간 | 30분 |
| 1시간 고정 주기 | 24 | 약 6시간 | 1시간 |
| 3시간 강제 + 깨어 있을 때 보정(채택) | 8 이하 | 약 2시간 이하 + 트래픽 시간 | 3시간 (트래픽이 없을 때). 트래픽이 있으면 수 분 |
| 6시간 강제 + 깨어 있을 때 보정 | 4 이하 | 약 1시간 이하 + 트래픽 시간 | 6시간 |
| 60초 폴링 | 1440 | 24시간(정지 없음) | 1분 |

- "트래픽 시간"은 Producer 요청이 있는 동안 DB가 깨어 있는 시간이다. 활동이 있으면 빠른 경로와 깨어 있을 때 보정이 지연을 줄인다.
- 채택안은 정상 상황(트래픽 있음)의 지연을 빠른 경로와 깨어 있을 때 보정으로 줄이고, 트래픽이 없을 때만 3시간 강제 보정에 의존한다.

### 3.5 대안 비교

| 방식 | 판단 |
|---|---|
| 60초 폴링 Relay | 버림. 정지를 막는다 |
| DB 내부 스케줄러(pg_cron) 또는 LISTEN/NOTIFY 상시 연결 | 버림. 인스턴스를 상시 깨운다. 정본도 pg_cron을 MVP 기본 의존성으로 두지 않는다 |
| RDS Proxy 경유 연결 | 보류. Proxy가 유지하는 연결이 일시 정지를 막을 위험이 있다(NOT_RUN, 공식 문서·측정 필요). 사용하지 않는 전제로 설계한다 |
| 커밋 후 즉시 발행만 사용 | 버림. 프로세스 장애 시 유실된다. 보정 경로가 필요하다 |
| 3시간 강제 + 깨어 있을 때 보정 | 채택 |

### 3.6 Owner 결정과 숨은 비용

- 최악 지연 3시간은 Owner 결정 1이다. 6시간 방식은 Aurora 비용을 더 줄이지만 방치된 건의 지연이 두 배가 된다.
- 하트비트 판정은 시계 오차를 고려해 900초에 60초 여유를 둔다.
- 빠른 경로 발행 뒤 `published_at` 기록이 실패하면 보정이 같은 이벤트를 다시 보낸다. Consumer 멱등성으로 흡수한다(§6).
- Relay Lambda가 Aurora에 접근하려면 VPC 안에 있어야 한다. SQS 접근 경로가 추가 고정비가 된다(§12, Owner 결정 4).

### 3.7 보정 쿼리 규칙 (반복 규칙 포함)

```text
claim:  SELECT ... FROM outbox
        WHERE published_at IS NULL AND created_at < now() - interval '5 minutes'
        ORDER BY created_at
        LIMIT 500
        FOR UPDATE SKIP LOCKED
send:   SendMessageBatch(최대 10건 단위)
mark:   UPDATE outbox SET published_at = now()
        WHERE id = ANY(:sent_ids) AND published_at IS NULL
반복:   한 호출에서 500건을 채우면 같은 호출 안에서 최대 60초 동안 다음 500건을 처리한다.
        시간 예산이 끝나면 남은 건은 다음 보정 시점(깨어 있을 때 또는 3시간 강제)에 처리한다.
```

- 5분 유예로 빠른 경로가 진행 중인 행을 건드리지 않게 한다.
- 발행 완료 행은 7일 뒤 삭제한다(§4.6). 미발행 행은 삭제하지 않는다. 미발행 행이 1시간을 넘으면 알람이다.

## 4. (b) DynamoDB Streams 실패 복구와 오래된 미발행 재처리

### 4.1 결론

- Streams를 빠른 경로로 쓴다.
- Streams 보존 기간 24시간을 넘긴 미발행 건은 GSI 보정이 회수한다.
- 실패한 Streams 레코드는 실패 목적지(SQS)로 보내고 운영자가 확인한다.

### 4.2 설정 기준

| 설정 | 값(제안) | 이유 |
|---|---|---|
| FilterCriteria | `status = PENDING`인 NewImage만 | 발행 완료 갱신을 다시 처리하지 않는다 |
| BisectBatchOnFunctionError | true | 독이 되는 레코드를 분리한다 |
| MaximumRetryAttempts | 3 | 일시 오류를 짧게 재시도한다 |
| MaximumRecordAgeInSeconds | 3600 | 오래된 레코드는 보정에 넘긴다 |
| ReportBatchItemFailures | true | 부분 실패 레코드만 다시 처리한다 |
| 실패 목적지 | 실패 SQS 큐(환경별) | 실패 메타데이터 보존 |
| ParallelizationFactor | 1 | 같은 파티션 키의 순서를 존중한다. 처리량은 샤드 수로 확보한다 |

### 4.3 GSI 보정

- Outbox 항목에 `pending_shard`(0~9)와 `status = PENDING`일 때만 존재하는 sparse 속성을 둔다.
- GSI `pending-by-shard`: 파티션 키 `pending_shard`, 정렬 키 `created_at`.
- 보정은 §3.3의 규칙(깨어 있을 때 또는 3시간 강제)과 같은 주기에 샤드별로 `created_at < now - 5분`을 조회해 발행한다.
- 발행 완료 시 `pending_shard`를 제거해 GSI에서 빠지게 한다.

### 4.4 복구 시나리오

| 시나리오 | 동작 |
|---|---|
| Relay Lambda 일시 오류 | ESM 재시도 후 보정이 회수 |
| 24시간 넘게 Relay 중단 | Streams 레코드는 사라지지만 GSI에 남아 있어 보정이 회수 |
| 특정 항목만 계속 실패 | Bisect 후 실패 목적지로 이동. 운영자가 원인을 고친 뒤 재처리 |
| 발행 후 완료 표시 실패 | 중복 발행 가능. Consumer 멱등성으로 흡수 |

### 4.5 숨은 비용

- Streams와 GSI를 함께 쓰므로 쓰기가 늘어난다. 항목당 쓰기 한 번과 GSI 쓰기 한 번이 추가된다.
- DynamoDB 쪽 보정은 DB 깨움과 무관하므로 Aurora 비용을 늘리지 않는다.

### 4.6 Outbox 보존과 TTL (정본 distributed-consistency §5 반영)

- 발행 완료 항목: TTL 7일 후 삭제. 감사·재현 목적의 최소 기간.
- 미발행 항목: TTL을 걸지 않는다. 삭제는 알람 확인 뒤 운영 절차로만 한다.
- 재생(replay): 같은 `event_id`로 다시 발행한다. Consumer가 ProcessedEvent로 걸러낸다. 재생 절차는 Runbook으로 둔다(§11.2).
- 결정적 event ID: Outbox 행을 만들 때 `event_id`를 생성하고, 재발행 때 바꾸지 않는다(정본 envelope §6).
- TTL 삭제는 지연될 수 있으므로 TTL로 발행 여부를 판단하지 않는다.

## 5. (c) DynamoDB 접근 패턴, 테이블, GSI, 조건부 쓰기

### 5.1 결론

- 물리 테이블 2개: `notification-core`, `notification-pipeline`.
- GSI 2개, 모두 sparse(조건 속성이 있는 항목만 인덱싱).
- 고유성은 조건부 쓰기(`attribute_not_exists`, 버전 비교)로 보장한다.
- 원자 기록은 TransactWriteItems(최대 100항목, 두 테이블 가능)로 묶는다.
- 이 절이 스키마 동결본이다. 레인 B~F는 소비만 한다.

### 5.2 테이블 `notification-core`

| 엔터티 | pk | sk | 주요 속성 | 고유성·조건 |
|---|---|---|---|---|
| Intent | `INTENT#<scopedKeyHash>` | `META` | intent_id, scoped_business_key, recipient_id, product, template_key, template_version, params, expires_at, schedule_id, schedule_version, status | `attribute_not_exists(pk)` |
| ProcessedEvent | `EVT#<event_id>` | `CONSUMER#<name>` | payload_hash, outcome, first_seen_at, ttl | `attribute_not_exists(sk)` |
| Quarantine | `QUAR#<event_id>` | `CONSUMER#<name>` | reason_code, payload_hash, source_meta(본문 없음), first_seen_at, ttl 90일 | `attribute_not_exists(sk)` |
| Inbox | `USER#<recipient_id>` | `INBOX#<cursor>` | intent_id, title_key, body_params_ref, deep_link_key, read_at, gsi1 속성 | 읽음 전이는 `read_at` 미존재 조건 |
| Preference | `USER#<recipient_id>` | `PREF#<product>#<channel>` | enabled, version, updated_at | 버전 조건 갱신 |
| Push Subscription | `USER#<recipient_id>` | `PUSH#<endpoint_hash>` | subscription_id, session_id, status(active/inactive), endpoint_ciphertext, p256dh_ciphertext, auth_ciphertext, ttl | 소유 이전은 §9.4 트랜잭션 |
| Endpoint 소유 | `PUSHEP#<endpoint_hash>` | `OWNER` | account_id, subscription_id, version | 전역 고유. 소유 이전은 같은 트랜잭션 |
| Session 역인덱스 | `SESS#<session_id>` | `PUSH#<endpoint_hash>` | account_id | 세션 폐기 시 구독 비활성화 질의 |
| 억제 목록 | `SUPPRESS#<channel>#<address_hash>` | `META` | account_id, reason(bounce/complaint/manual), created_at | 조건부 생성. 계정·주소 원문은 저장하지 않는다 |
| Heartbeat | `HEARTBEAT#<producer>` | `DB` | dbTouchedAt, lastForcedAt | 5분에 한 번 조건부 갱신(§3.3) |

- `cursor`는 `<created_at_ms>#<ulid>` 형식으로 정렬 가능하게 한다.
- `scoped_business_key` = `<product>#<tenant>#<template_key>#<recipient_id>#<producer_business_key>`. `event_id`는 넣지 않는다. 같은 사실이 새 `event_id`로 재발행돼도 알림은 한 번만 만든다.
- 키에는 `scoped_business_key`의 해시만 쓴다. 원문은 Intent 속성에 둔다.
- 발행 대상 제품이 여럿이면 `product`가 키 구성요소라서 제품 간 충돌이 없다.

GSI1 `unread-by-user` (sparse, core):
- `gsi1_pk = UNREAD#<recipient_id>`, `gsi1_sk = <cursor>`.
- `read_at`이 없을 때만 설정하고 읽음 처리 때 제거한다.
- 미읽음 수는 `Select: COUNT` 질의로 얻는다. Inbox TTL(보존 기간)로 크기를 제한한다.

### 5.3 테이블 `notification-pipeline`

| 엔터티 | pk | sk | 주요 속성 | 고유성·조건 |
|---|---|---|---|---|
| Dispatch | `DISPATCH#<intent_id>` | `CH#<channel>#D#<dest_hash>` | status, fence, attempt, lease_until, next_at, provider_ref, last_error_code, version, dispatch_key | 생성은 `attribute_not_exists`. 갱신은 fence 조건 |
| Schedule(정본) | `SCHED#<schedule_id>` | `META` | status(ACTIVE/FIRED/CANCELLED), version, source_version, source_aggregate, fire_at, fired_version, template fields, ttl | 생성·변경·취소는 §6.5 조건 |
| Schedule(due 포인터) | `SCHEDDUE#<shard>` | `<fire_at_iso>#<schedule_id>` | version(포인터 생성 시점의 version) | 발화 시 삭제가 조건(존재 확인) |
| Dispatch due 포인터 (GSI1) | `DUE#<shard>` | `<next_at>#<dispatch_key>` | status | sparse(§5.3 아래) |

GSI1 `dispatch-due` (sparse, pipeline):
- `status`가 `pending`, `retry_wait`, `leased`, `sending`일 때만 `gsi1_pk = DUE#<shard>`, `gsi1_sk = <next_at>#<dispatch_key>`를 설정한다.
- `shard = hash(dispatch_key) mod 10`.
- `sending`을 포함하는 이유: 만료된 `sending`을 찾아 unknown_outcome으로 바꾸는 보정이 필요하다(§7.2).

Schedule 샤드: 예약 due 포인터는 `SCHEDDUE#<shard>`(shard 0~9)로 나눈다. 같은 샤드를 1분마다 `sk < now#` 범위로 조회한다.

### 5.4 예약 정본과 포인터의 분리 규칙

| 연산 | 트랜잭션 구성 |
|---|---|
| 생성 | META 조건부 생성(§6.5) + 포인터 생성, 한 트랜잭션 |
| 시각 변경 | META 조건(version = n, status = ACTIVE) 갱신(version n+1, fire_at 변경) + 옛 포인터 삭제 + 새 포인터 생성. 한 트랜잭션 |
| 취소 | META 조건(status = ACTIVE, version = n) → CANCELLED(version n+1) + 포인터 삭제. 한 트랜잭션 |
| 발화 | §8.2의 한 트랜잭션(포인터 삭제 조건 + META 조건 + Intent·Inbox·Dispatch 생성) |

- 포인터 TTL은 `fire_at + 30일`로 둔다. 목적은 정리뿐이며 TTL 삭제는 지연될 수 있으므로 발화 판단에 쓰지 않는다.
- META TTL은 종결 뒤 400일이다. 취소 tombstone도 같은 기간 보존한다.

### 5.5 TransactWriteItems 경계

| 트랜잭션 | 항목 | 크기 |
|---|---|---|
| Consumer 원자 기록 | ProcessedEvent, Intent, Inbox(In-App 켜짐 시), Dispatch(채널 수만큼) | 메시지당 보통 3~6 항목 |
| 예약 발화 | Schedule 포인터 삭제, META 전이, Intent, Inbox, Dispatch | 보통 4~7 항목 |
| 소유 이전(Push) | PUSHEP OWNER, 이전 소유자 PUSH 항목, 새 PUSH 항목 | 3 항목 |
| 읽음 처리 | Inbox 갱신 | 1 항목 |
| 전체 읽음 | 커서 이하 미읽음을 100항목 단위 여러 트랜잭션 | 대량이면 비동기 반복 |

- 채널 수는 현재 최대 3(Email, In-App, Web Push)이다. 100항목을 넘을 일은 없다. 넘으면 실패로 두고 DLQ로 보내 원인을 확인한다.

### 5.6 숨은 비용

- 트랜잭션은 쓰기 비용이 두 배다.
- 샤드 10개는 핫 키 회피 기본값이다. 측정 뒤 조정한다.

## 6. (d) Consumer 멱등성, 검증 실패, 원자 기록, ACK 시점

### 6.1 처리 순서

```text
1. 봉투 검증: 필수 필드, schema_version 지원 여부, event_type allowlist
   - 실패하면 ACK하지 않는다. 배치 실패로 보고해 재수신하고, maxReceiveCount 뒤 DLQ로 간다 (§6.2)
   - 미지원 event_type/schema_version도 같은 경로다. 배포 순서(§6.4)로 막는다
2. payload 검증: 템플릿별 허용 키와 타입(allowlist), 금지 패턴(§9.2)
   - 실패하면 같은 경로(DLQ)로 보낸다
3. 순서 규칙(§6.5): 예약 관련 이벤트는 source_version 조건으로 판단
4. TransactWriteItems:
   a. ProcessedEvent(EVT#event_id, CONSUMER#name) 조건부 생성
   b. Intent 조건부 생성(scoped_business_key 해시)
   c. Inbox 생성(In-App 설정이 켜진 경우에만)
   d. Dispatch 생성(채널별, 조건부)
5. 4가 ConditionalCheckFailed면 원인 분기:
   - ProcessedEvent 존재 + payload_hash 동일: 중복. 성공으로 보고 ACK
   - ProcessedEvent 존재 + payload_hash 다름: 무결성 위반. Quarantine 항목(§6.3)을 남기고 ACK
   - Intent만 존재: 같은 사실의 다른 event_id. 중복으로 보고, ProcessedEvent를 단독 조건부 기록(멱등)한 뒤 ACK
6. 성공 시 ACK(SQS DeleteMessage)
```

### 6.2 부분 배치 실패와 DLQ

- SQS ESM의 `ReportBatchItemFailures`를 켠다. 실패한 `messageId`만 반환한다.
- 가시성 제한 시간은 함수 제한 시간의 6배 이상으로 한다.
- `maxReceiveCount = 5`를 넘으면 DLQ로 간다. DLQ가 검증 실패 메시지의 최종 격리 장소다.
- 일시 실패(DynamoDB 조절 오류, 네트워크)는 재수신으로 처리된다. 검증 실패도 같은 경로다. 재수신 5회는 의도된 비용이다.
- 봉투가 파싱되지 않는 메시지도 ACK하지 않는다. 본문 보관은 DLQ가 맡는다.

### 6.3 Quarantine과 ProcessedEvent 보존

- Quarantine(무결성 위반)은 `QUAR#event_id` 항목에 reason_code, payload_hash, 원천 메타데이터(producer, event_type, occurred_at)를 남긴다. 본문은 저장하지 않는다. TTL 90일.
- ProcessedEvent TTL은 16일이다. 근거: 수신 큐 보존 4일, DLQ 보존 14일, DLQ 재처리 여유 2일. DLQ에서 재처리된 메시지도 중복 판단이 가능해야 하므로 DLQ 보존 기간을 기준으로 한다.
- TTL 이후에 같은 `event_id`가 오면 중복 판단은 Intent 고유 키(scoped_business_key)가 2차로 막는다.

### 6.4 배포 순서

1. Consumer가 새 event_type과 schema_version을 먼저 배포한다.
2. Producer는 그 뒤에 새 이벤트를 발행한다. 계약 문서에 최소 Consumer 버전을 적는다.
3. 역순 배포는 금지한다. 금지를 강제하는 장치는 이 규칙을 Runbook에 적는 것이다. 자동 검사는 후속 과제다.

### 6.5 순서 규칙 (예약 관련 이벤트)

- SQS Standard는 순서를 보장하지 않는다. 같은 예약의 생성·변경·취소가 뒤섞여 도착할 수 있다.
- 예약 관련 이벤트 type(예: `*.scheduled`, `*.rescheduled`, `*.cancelled`)은 `aggregate_version`을 필수로 한다(정본 envelope §9). Producer가 빠뜨리면 검증 실패다.
- 적용 조건:
  - 생성·변경: 조건 `attribute_not_exists(pk) OR (source_version < :v AND status <> CANCELLED)`. 성공 시 `source_version = :v`.
  - 취소: 조건 `attribute_not_exists(pk) OR source_version < :v`. 항목이 없으면 tombstone(`status = CANCELLED`, `source_version = :v`)을 만든다. 있으면 `CANCELLED`로 바꾼다.
- 결과:
  - 생성 v1 → 취소 v2: 취소가 적용돼 CANCELLED.
  - 취소 v2가 먼저 도착 → tombstone. 뒤에 온 생성 v1은 `CANCELLED`와 `source_version`(v2 > v1) 때문에 거부된다.
  - 취소 뒤 변경 v3가 와도 `status <> CANCELLED` 조건 때문에 되살아나지 않는다.
- 거부된 생성·변경은 오류가 아니다. ProcessedEvent만 남기고 ACK한다(정상 중복·지연 처리).
- 이 규칙은 Notification 안의 예약 상태만 일관되게 만든다. 업무 원천 상태가 맞는지는 Producer 책임이다.

### 6.6 ACK 시점

- ACK는 §6.1의 4단계 트랜잭션 성공 뒤에만 한다. 외부 호출 뒤에는 ACK하지 않는다.
- 발송 결과는 Consumer 경로와 분리돼 있다. Consumer는 Dispatch를 만드는 것까지 책임진다.

### 6.7 숨은 비용

- 검증 실패가 DLQ로 가면 운영 확인 비용이 든다. DLQ 알람 기준은 §11.3이다.

## 7. (e) Lease·Fencing, 재시도, 발송 결과 불확실 처리

### 7.1 Dispatch 상태 기계

```text
pending -- claim(attempt+1, lease) --> leased
leased  -- 외부 호출 직전 sending 기록(fence 조건) --> sending
sending -- 응답 성공 --> provider_accepted
sending -- 4xx 확정 실패 --> permanent_failure
sending -- 일시 실패(응답 확인) --> retry_wait -- next_at --> pending
sending -- 응답 없음·시간 초과 --> unknown_outcome   (이메일은 재발송 없음)
leased  -- 외부 호출 전 실패(재검증 실패 등) --> suppressed 또는 retry_wait
retry_wait/pending -- attempt >= max --> dead
suppressed: 발송 직전 재검증 실패
```

- 상태 `sending`과 `unknown_outcome`을 추가했다(Drift D17). 입력 명세의 상태 목록에 없던 항목이다.
- claim은 `attempt`를 1 올린다. 시도 횟수는 claim마다 증가하므로 독성 Dispatch가 무한히 인수되지 않는다. `attempt >= 5`이면 dead다.

### 7.2 Lease, fencing, 만료 인수

- claim 조건: `status ∈ {pending, retry_wait} AND next_at <= now`, 또는 `status = leased AND lease_until < now`. 성공 시 `fence = fence + 1`, `attempt = attempt + 1`, `lease_until = now + 60초`.
- `sending` 기록: 조건 `status = leased AND fence = :my_fence`. 이 기록이 성공한 뒤에만 외부 호출을 한다.
- 만료된 `sending`은 claim 조건에 없다. 보정 루틴(due 인덱스의 `sending` 항목)이 조건부로 바꾼다: 이메일은 `unknown_outcome`, Web Push는 `retry_wait`(attempt < 5일 때).
- 만료 인수 규칙:
  - 만료된 `leased`: 외부 호출 전이므로 다시 claim해도 중복 발송이 없다.
  - 만료된 `sending`: 외부 호출이 나갔을 수 있다.
    - 이메일: 재발송하지 않는다. `unknown_outcome`으로 바꾼다(조건 `status = sending AND fence = :old_fence`).
    - Web Push: `Topic` 헤더로 제공자가 중복을 흡수하므로, `attempt < 5`이면 재시도할 수 있다.
- 완료 기록: 조건 `fence = :my_fence`. 실패하면 다른 실행이 인수했으므로 결과를 버린다.
- fencing은 우리 DB 상태만 보호한다. 제공자 쪽 중복은 막지 못한다. 그래서 `sending`을 외부 호출 직전에 기록하는 순서가 핵심이다.
- lease 60초는 발송 제한 시간 10초와 함수 제한 시간 30초보다 길다.

### 7.3 재시도

| 오류 | 분류 | 처리 |
|---|---|---|
| SES 5xx, Throttling(429) | 일시(응답 확인) | 백오프 1분, 5분, 15분, 1시간, 4시간 + 전체 지터. 5회 후 dead |
| SES 잘못된 주소, 정책 거부 | 확정 실패 | permanent_failure |
| Web Push 429 | 일시 | Retry-After 준수 |
| Web Push 404, 410 | 구독 소멸 | permanent_failure + 구독 inactive |
| Web Push 5xx | 일시 | 백오프 재시도 |
| 응답 없음 | 불확실 | §7.2 만료 인수 규칙 |

### 7.4 중복 발송과 누락 선택

결론: 이메일은 재발송하지 않는다. 불확실 건은 `unknown_outcome`으로 두고 SES 결과 수신(§11.5)과 운영 조정으로 확정한다.

근거:
- 이메일 중복은 사용자가 바로 보고 되돌릴 수 없다. 계정 관련 알림이면 신뢰 사고가 된다.
- 누락은 Inbox에서 보완된다. 이메일과 Inbox는 같은 Intent에서 나오므로 앱 안에서는 사용자가 볼 수 있다.
- SES 송신 API가 호출자 지정 멱등 토큰을 받는지는 확인하지 못했다(NOT_RUN). 받는다면 이 절을 다시 본다.

Web Push: `Topic` 헤더(최대 32자 URL-safe, 같은 값이면 제공자가 대기 메시지를 대체)를 `dispatch_key` 해시로 설정하고 불확실 건 1회 재시도를 허용한다. 화면 중복은 Notification의 웹 알림 `tag`(같은 tag면 기존 표시를 대체)를 함께 써서 한 번 더 막는다.

트레이드오프:
- 이메일 누락 위험이 남는다. 관측(`unknown_outcome` 건수)과 주간 조정으로 관리한다.
- 재발송을 택하면 중복 노출 위험이 생긴다.
- 제품 정책이므로 Owner 결정 2다. 결정은 결정 1(지연)과 결정 11(결과 수신 경로)이 해소된다는 전제에서 추천한다.

### 7.5 숨은 비용

- lease 비교는 Lambda가 기록한 시각을 쓰므로 시계 편차를 lease 여유 60초에 포함한다.

## 8. (f) 예약 알림의 발화, 변경, 취소, 중복

### 8.1 결론

- 발화는 한 트랜잭션이다. Schedule 정본을 `ACTIVE → FIRED`로 바꾸는 조건과 Intent·Inbox·Dispatch 생성이 함께 성공하거나 함께 실패한다.
- 중복 생성은 없다. 결정적 Intent 키와 조건부 쓰기로 막는다.
- 누락은 없다고 보장하지 않는다. 트랜잭션이 실패하면 예약은 ACTIVE로 남고 다음 발화 주기(1분)에 다시 시도한다. 지연은 1분 단위로 끝난다. "정확히 한 번"이나 "누락 없음"을 주장하지 않는다.

### 8.2 발화 트랜잭션 (1분 주기)

```text
1) SCHEDDUE#<shard>에서 sk < now# 범위 조회 (shard 0~9)
2) 포인터마다 한 트랜잭션:
   - Delete SCHEDDUE#<shard> / <fire_at>#<schedule_id>  (조건: 존재)
   - Update SCHED#<schedule_id> / META
       조건: status = ACTIVE AND version = v
       설정: status = FIRED, fired_version = v
   - Put Intent: 키 "sched#<schedule_id>#<fire_at>" 해시, schedule_id, schedule_version = v
       조건: attribute_not_exists
   - Put Inbox(In-App 켜짐 시), Put Dispatch(채널별)
3) ConditionalCheckFailed:
   - 포인터 삭제 또는 META 조건이 실패하면 이미 발화했거나 변경·취소된 것이다. 아무것도 하지 않는다
   - Intent만 실패하면 이전 시도가 이미 Intent를 만든 것이다. 트랜잭션 전체가 실패하므로 포인터는 남고, 다음 주기에 같은 조건으로 재시도해 정리된다
```

원자성 때문에 "Intent는 있는데 포인터가 남는" 상태는 생기지 않는다. Intent는 포인터 삭제와 META 전이가 커밋된 트랜잭션에서만 만들어지므로, Intent가 이미 있으면 그 트랜잭션은 이미 커밋된 것이다. 다음 시도는 포인터·META 조건도 함께 실패하며 아무것도 쓰지 않는다. 정리 트랜잭션은 필요 없다.

### 8.3 변경과 취소의 경쟁

- 발화 뒤의 변경은 거부된다. META 조건이 `status = ACTIVE`이기 때문이다. 이미 발송된(또는 발송 대기) 알림은 되돌리지 않는다.
- 발화 전 취소는 포인터와 META를 함께 바꾼다. 발화와 취소는 같은 META 항목을 조건으로 쓰므로 둘 중 하나만 성공한다.
- 발화 직후 취소가 들어와도 그 알림은 이미 Intent로 존재한다. 발송 직전 재검증(§9.1)의 예약 version 확인이 조건을 강제한다.

### 8.4 보장과 한계

- 같은 예약 version에서 Intent는 한 번만 생성된다. 중복 없음.
- 트랜잭션이 실패하면 최대 1분 지연 뒤 재시도한다. 누락 없음이 아니라 "재시도로 최종적으로 생성된다"다. 재시도가 계속 실패하면 포인터가 남으므로 알람한다.
- 예약 시각에서 발송까지의 지연은 발송 Dispatch 주기(1분)와 SES 지연이 더해진다.

### 8.5 숨은 비용과 대안

- 1분 발화 주기는 샤드 10개 × 1440회 = 하루 14,400회 질의다. 비용은 작다. 정밀도가 1분 이내면 충분하다. 더 정밀하면 EventBridge Scheduler 1회성 예약을 검토한다(NOT_RUN, 1년 범위·취소 API 확인 필요).

## 9. (g) 발송 직전 재검증, 개인정보, 웹 푸시 보안

### 9.1 발송 직전 재검증

발송 직전 Dispatch Worker는 다음을 확인한다. 계정과 연락처는 Identity 내부 조회(참조)로, 나머지는 Notification이 소유한 상태로 확인한다. 계정 정본을 복제하지 않는다(DEC-093). 조회 실패는 판단 불가이므로 발송하지 않는다.

| 확인 | 근거 | 실패 시 |
|---|---|---|
| Intent 만료 전 | `expires_at` | suppressed |
| 수신 설정 켜짐 | Preference | suppressed |
| 계정 활성·연락처 해석 | Identity 내부 조회(참조, 저장하지 않음). 실패 시 판단 불가 | suppressed 또는 미발송(fail closed) |
| 제품 멤버십 유효 | 제품 측 멤버십 조회 API(참조). 제품별 계약 확인 후 사용 | suppressed(fail closed) |
| 세션 유효(Push 구독 소유 세션) | 구독의 session_id가 폐기되지 않았는지(`SESS#` 역인덱스의 상태) | 구독 inactive, suppressed |
| 구독 활성(Push) | PUSH 항목 status | suppressed |
| 예약 version 일치(예약 알림) | Intent.schedule_version과 SCHED META의 fired_version | suppressed |
| 이메일 억제 목록 아님 | `SUPPRESS#` 항목(SES 결과 수신으로 기록) | suppressed |

- 조회가 실패하면 "판단 불가"로 보고 발송하지 않는다. 기본값은 미발송이다. 조회 타임아웃은 발송 제한 시간(10초) 안에서 정한다.
- 계정 비활성화 같은 중요한 변경은 Identity가 우선 발행하도록 계약에 적는다(§15.4).

### 9.2 개인정보와 금지 값

- payload에는 식별자와 템플릿 파라미터만 둔다. 본문은 템플릿 버전으로 렌더링한다.
- 템플릿별 허용 키와 타입(allowlist) 밖의 키는 거부한다.
- 금지 값: 비밀번호, 토큰, OTP, JWT 형태, OAuth 원문, 진료·투자 원문 내용.
- 금지 패턴 검사는 2차 방어다. 1차는 allowlist다. 자유 텍스트 필드는 v1에 두지 않는다.
- OTP 패턴 오탐 대응: 6자리 숫자는 "허용 키 밖의 숫자 문자열"일 때만 거부 근거가 된다. 허용 타입이 숫자인 파라미터(예: 건수)는 패턴 검사를 하지 않는다. 오탐은 DLQ에서 확인하고 allowlist를 고친다. 계약 변경은 schema_version으로 한다.
- 로그에는 수신자 주소와 본문을 남기지 않는다. Intent ID 또는 해시만 남긴다.
- Finance 알림은 사실 통지만 허용한다. 매수·매도 타이밍 문구는 템플릿에 없어 거부된다(Drift D12).

### 9.3 Web Push 보안

- endpoint는 HTTPS이고 알려진 Push 서비스 호스트 목록에 속해야 한다. 그 밖의 URL로 요청하지 않는다(SSRF 방지).
- 제공자 응답의 리다이렉트는 따르지 않는다.
- `p256dh`, `auth`는 길이와 형식을 검사하고 KMS로 암호화해 저장한다. endpoint도 암호화하고, 조회 키로는 해시만 쓴다.
- VAPID 개인키는 Secrets Manager에 두며, 생성·보관은 비밀값 승인 대상이다(Owner 결정 9).
- 딥링크는 제품별 라우트 키 목록에서만 고른다. 라우트 키 목록은 각 제품의 라우트 정의 파일을 원천으로 한다. 외부 URL은 금지한다.
- 잠금 화면 문구는 일반 문구("새 알림이 있습니다")만 쓴다.

### 9.4 Push 구독 등록과 소유 이전

- 등록 API는 인증 주체(세션 토큰)에서 account_id와 session_id를 얻는다. 요청 본문의 수신자 ID는 무시하고 거부한다.
- endpoint 전역 고유 항목 `PUSHEP#<endpoint_hash>` / `OWNER`를 같은 트랜잭션에서 쓴다.
  - 새 endpoint: `PUSHEP` 생성 + `PUSH` 생성.
  - 다른 계정이 소유한 endpoint: 이전 소유자의 `PUSH#` 항목을 inactive로 바꾸고 `PUSHEP` OWNER를 새 계정으로 바꾸며 새 `PUSH`를 만든다. 세 항목을 한 트랜잭션으로 쓰며, 이전 소유자 항목 조건은 읽은 version이다. 충돌하면 재시도한다.
  - 같은 계정: `PUSH`만 갱신.
- 로그아웃과 세션 폐기: `SESS#<session_id>` 역인덱스로 구독을 찾아 inactive로 바꾼다. 세션 폐기 이벤트를 받는 경로가 필요하다(Identity 계약, §15.4, Owner 결정 12와 함께 확정).
- 세션이 없는 구독(세션 미기록)은 등록을 거부한다. 소유자 추적이 불가능하기 때문이다.

### 9.5 숨은 비용

- 참조 조회를 쓰므로 계정 상태 전파 지연이 없다. 대신 Identity 가용성과 조회 지연이 발송 경로에 들어온다. 조회 실패율을 관측 항목에 둔다(§11.3).

## 10. (h) 이벤트 Envelope 명명 차이 해소

### 10.1 결론

정본 snake_case envelope을 그대로 쓴다. 입력 명세의 camelCase 후보 필드는 envelope이 아니라 payload 또는 Producer 계약으로 옮긴다. Foundation envelope은 바꾸지 않는다.

### 10.2 매핑 표

| 입력 명세 후보 | 적용 위치 | 결정 |
|---|---|---|
| eventId | envelope `event_id` | 정본 사용. 결정적이며 재발행 때 바뀌지 않는다 |
| schemaVersion | envelope `schema_version` | 정본 사용 |
| eventType | envelope `event_type` | 정본 사용 |
| producer | envelope `producer` | 정본 사용 |
| occurredAt | envelope `occurred_at` | 정본 사용(업무 사실 시각) |
| correlationId | envelope `correlation_id` | 정본 사용 |
| (없음) | envelope `causation_id` | 정본 선택 필드. 예약 발화가 만든 Intent는 원천 event_id를 기록 |
| (없음) | envelope `aggregate_version` | 예약 관련 이벤트는 필수(§6.5) |
| (없음) | envelope `aggregate_type`, `aggregate_id` | 필수. Producer 업무 대상 |
| productId | payload `product` | 템플릿 허용 목록 |
| tenant / workspaceId | payload `tenant_id` | 조직 경계 필요 시 |
| recipientId | payload `recipient_id` | Producer가 확정한 수신자. 발송 시 Notification이 재검증 |
| businessKey | payload `business_key` | scoped key 구성 요소 |
| templateKey, templateVersion | payload `template_key`, `template_version` | 템플릿 식별 |
| minimalParameters | payload `params` | allowlist 검사 |
| expiresAt | payload `expires_at` | Intent 만료 |

### 10.3 명명 규칙

- 이벤트 이름: `<domain>.<aggregate-or-capability>.<past-tense-fact>`, 소문자, 하이픈.
- 예시(확정 아님): `devai.research-task.completed`, `finance.analysis.completed`, `carelog.follow-up.scheduled`.
- 명령형 이름(`send-…`, `notify-…`)은 금지한다.
- 이름 책임은 Producer에 있다. Notification은 allowlist에 있는 이름만 소비한다.

### 10.4 숨은 비용

- Producer마다 payload 계약 문서를 써야 한다(정본 §12 위치: `<producer>/docs/contracts/published-events.md`).
- `aggregate_type`/`aggregate_id`가 필수라서 가상 aggregate를 만들면 안 된다. 실제 대상이 없으면 Producer 설계를 다시 본다.

## 11. (i) DLQ 런북, 재처리, 관측, 큐 수, SES 결과 수신

### 11.1 큐 구성과 보존

- 환경별 수신 큐 1개(`notification-intake-<env>`) + DLQ 1개(`notification-intake-dlq-<env>`).
- 카테고리별 큐와 채널별 큐는 만들지 않는다.
- 수신 큐 보존 4일, DLQ 보존 14일. ADR-0023 §5가 DLQ를 Source보다 길게 두라고 했으므로 이 값을 쓴다(Drift D20).
- Standard 큐이므로 순서는 보장하지 않는다. 예약 순서는 §6.5가 맡는다.
- 큐·테이블·IAM 생성은 운영 세션(platform-infra) 요청으로 분리한다. 이 문서는 생성을 승인하지 않는다.

### 11.2 DLQ 런북

1. 알람 확인: DLQ 메시지 수 > 0.
2. 원인 분류: 검증 실패, 미지원 타입·스키마, 무결성 위반(Quarantine 조회), 일시 오류 누적, 독성 payload.
3. 원인별 조치:
   - 검증 실패·미지원 타입: Consumer가 이 버전을 지원하는지 확인한다. 미지원이면 Consumer 배포 후 재처리. 계약 위반이면 Producer 티켓으로 전달하고 재처리하지 않는다
   - 무결성 위반: 원본 해시와 Quarantine 항목을 비교한다. 기존 기록은 바꾸지 않는다
   - 일시 오류 누적: 원인 복구 후 재처리
   - 독성 payload: 격리 유지. 개인정보 여부 확인 뒤 삭제 판단
4. 재처리: 같은 환경 DLQ에서 수신 큐로 재이동. 속도 제한을 건다. 이동 전 건수와 샘플을 확인한다.
5. 재처리 기록: 날짜, 건수, 원인, 실행자를 운영 기록에 남긴다.
6. 재생(replay, Outbox 쪽): 같은 `event_id`로 Outbox에서 재발행한다. Consumer 멱등성이 중복 효과를 막는다.

원칙:
- 원인을 고치기 전에 무한 재처리하지 않는다.
- Production DLQ 메시지를 Dev로 옮기지 않는다.
- DLQ 조회·이동 권한은 Consumer 실행 역할과 분리한다.
- 메시지 본문은 로그에 출력하지 않는다.

### 11.3 알람

| 지표 | 임계 | 조치 |
|---|---|---|
| 수신 큐 가장 오래된 메시지 나이 | > 5분 경고, > 30분 호출 | Consumer 오류·동시성 확인 |
| DLQ 메시지 수 | > 0 호출 | §11.2 |
| Streams 반복 나이(IteratorAge) | > 5분 경고 | Relay 확인 |
| Outbox 미발행 나이(깨어 있는 동안) | > 1시간 호출. 정상 보정은 수 분 안에 끝난다 | Producer와 Relay 점검. 강제 보정 구간의 3시간은 정상(§11.4) |
| 하트비트 기준 보정 실패 | 연속 2회 실패 | Relay 실행 역할 확인 |
| Dispatch due 미처리 수 | 샤드별 누적 증가 경고 | Dispatch 동시성·SES 한도 확인 |
| `sending` 만료 후 unknown_outcome 건수 | > 0이면 일일 검토 | 조정 대상 확인 |
| SES 429·5xx·bounce 비율 | 기준 초과 | 백오프·발송 중지 확인(§11.5) |
| Identity 조회 실패율(발송 직전 재검증)
| 예약 포인터 잔존(정리되지 않은 due 포인터) | 1시간 넘게 잔존 | §8.2 정리 트랜잭션 확인 |
| DynamoDB 조절 오류 | > 0 경고 | 용량 모드와 핫 키 확인 |

임계값 숫자는 Dev 측정 뒤 정한다. 여기서는 종류와 방향만 확정한다.

### 11.4 Producer 보정과 알람 해석

- 깨어 있을 때 보정은 수 분 안에 끝나는 것이 정상이다. 미발행 나이가 1시간을 넘으면 Relay 장애다.
- 트래픽이 없어 3시간 강제 보정만 도는 시간대에는 미발행 나이가 3시간까지 정상이다. 이 구간은 알람 임계를 따로 둔다(Owner 결정 1의 결과).

### 11.5 SES 결과 수신과 평판 위험

- 알림 전용 configuration set(`notification-<env>`)을 만들고, 모든 알림 메시지에 태그 `dispatch_key_hash`를 붙인다.
- 이벤트 대상: Send, Delivery, Bounce, Complaint, Reject를 이벤트 수신 경로(EventBridge 또는 SNS → 수신 Lambda)로 보낸다.
- 수신 Lambda는 태그로 Dispatch를 찾아 결과를 조건부로 갱신한다(delivered, bounced, complained). 전달 확인 전까지 `unknown_outcome`은 확정되지 않는다.
- Bounce·Complaint는 `SUPPRESS#` 항목을 만들어 이후 발송을 막는다.
- 공유 평판 위험: 같은 SES 계정의 평판이 인증 메일(OTP)과 공유된다. 알림 발송의 반송률이 오르면 OTP 도달률이 떨어질 수 있다.
  - 완화: 알림 전용 발신 하위 도메인과 configuration set 분리, 반송률 임계 초과 시 알림 발송 자동 중지(킬 스위치), 발송 상한(Dispatch 동시성 제한).
  - 잔존 위험: 계정 단위 평판은 분리되지 않는다. 이 위험은 Owner가 수용해야 한다(Owner 결정 11의 일부).

### 11.6 숨은 비용

- 알람이 많으면 피로가 생긴다. 호출은 DLQ, 깨어 있을 때 보정 실패, unknown_outcome, 반송률 세 가지에만 둔다.

## 12. (j) 비용 추정

### 12.1 주의

- 이 절은 추정이다. AWS 공개 가격 페이지를 이번 작업에서 조회하지 않았다(NOT_RUN). 아래 단가는 재확인 전 **UNKNOWN 추정**이다.
- 가정 트래픽: 월 이벤트 5만 건, 발송 시도 10만 건(이메일 3만, Web Push 7만), 월 Inbox 쓰기 5만, 읽음 갱신 10만, 활성 사용자 5,000명, 리전 ap-northeast-2.
- 환경 배수: Dev와 Prod를 따로 계산한다. Dev는 트래픽이 작으나 고정 항목(알람, 키, 엔드포인트)은 같다고 가정한다.

### 12.2 항목별 추정

| 항목 | 가정 계산 | 추정 월 비용 | 상태 |
|---|---|---|---|
| SQS 요청 | 발행 5만 + 수신 약 2만(배치) + 삭제 5만 + 보정 | 무료 구간 내 가능성 높음 | 단가 UNKNOWN |
| DynamoDB 쓰기 | 항목당 2배 × 약 4항목 × 5만 + 갱신 약 30만 → 약 70만~100만 WRU | 약 1~2 USD | 단가 UNKNOWN |
| DynamoDB 읽기 | 약 100만 RRU | 1 USD 미만 | UNKNOWN |
| DynamoDB 저장·PITR | 보존 90일, 수 GB. PITR은 Prod만 켠다고 가정 | 1~3 USD | UNKNOWN |
| 용량 모드 | On-demand 가정(V2 상태 저장소 결정 DEC-093과 같은 방식) | 사용량에 따름 | 확인 필요 |
| KMS 키 | 고객 관리형 키 환경별 1개 + 요청 수 | 키당 고정비 + 소액 | UNKNOWN |
| Secrets Manager | VAPID 키 등 시크릿 환경별 1~2개 | 시크릿당 고정비 | UNKNOWN |
| Lambda | 호출 약 50만, 평균 0.2초 × 512MB | 무료 구간 내 가능성 높음 | 단가 UNKNOWN |
| EventBridge 주기·발화 | 1분 발화 약 4.3만 + 보정 + 3시간 강제 | 무료 구간 또는 소액 | UNKNOWN |
| SES | 3만 건 × 0.10 USD/1,000 | 약 3 USD | 단가 UNKNOWN |
| SES 이벤트 수신 경로 | 이벤트 수 × 경로 단가 | 소액 | UNKNOWN |
| Web Push | 제공자 요금 없음 가정 | 0 | 가정 |
| VPC 경로(Relay가 VPC 안에서 SQS 접근) | 방식 A: Interface Endpoint 시간당 AZ당 과금 × 730h × AZ 2개 ≈ 약 20 USD 이상 고정. 방식 B: Data API 사용량. 방식 C: 고정비 없음(Producer 앱 안 보정) | 방식별 상이. 최대 고정비는 방식 A | 단가 UNKNOWN |
| CloudWatch 알람·로그 | 알람 10~15개 + 로그 수 GB | 수 USD | UNKNOWN |
| Aurora 깨움 | 보정 깨움 하루 8회 이하 + 트래픽 시간. 호출당 최소 900초 | ACU 단가 미확인. 시간 상한은 §3.4 | Aurora ACU 단가 UNKNOWN |

### 12.3 요약

- 최대 고정비는 VPC 경로(방식 A, 약 20 USD 이상)다. NAT 신설은 금지이므로 이 비용을 피하려면 방식 B 또는 C를 택해야 한다(Owner 결정 4).
- 사용량 비용은 작다. 실제 규모에서 가장 큰 변수는 Aurora 깨움 시간이다.
- Prod는 PITR, KMS, 알람이 추가된다.

### 12.4 확인할 것

- AWS 공개 가격(ap-northeast-2) 재확인(NOT_RUN)
- Aurora ACU 단가, 재개 시간, 열린 연결의 일시 정지 영향 측정(NOT_RUN)
- 실제 Producer 이벤트량 측정 뒤 재계산

## 13. (k) 물리 결정표

| 항목 | 결정 | 근거 |
|---|---|---|
| DynamoDB 테이블 수 | 2(`notification-core`, `notification-pipeline`) | 사용자 중심 읽기와 발송 파이프라인의 쓰기 패턴을 나눈다. 두 테이블 트랜잭션 허용 |
| GSI 수 | 2(sparse). core: unread, pipeline: dispatch-due | 필요한 질의만 인덱싱 |
| 수신 큐 수 | 환경별 1 | ADR-0023 구독자별 큐 원칙. 카테고리별 금지 |
| DLQ 수 | 환경별 1 | 실패 격리와 재처리 단일 절차 |
| 큐 보존 | 수신 4일, DLQ 14일 | ADR-0023 §5 |
| Streams 샤드 | Outbox 테이블 기준, 쓰기 수에 따라 자동 | 측정 전 고정하지 않음 |
| Relay 빠른 경로 | 커밋 직후 | 지연 최소 |
| Relay 보정 | 깨어 있을 때(하트비트 900초 이내) + 3시간 강제 | Aurora 깨움 최소화(§3.4) |
| 보정 한 호출 상한 | 500건, 60초 시간 예산 | Lambda 제한 시간과 DB 부하 |
| 발화·발송 주기 | 1분(due 포인터, Dispatch due) | 지연과 질의 수 균형 |
| 샤드 수 | 10 | 쓰기 쏠림 방지 측정 전 기본값 |
| lease | 60초 | 발송 제한 10초와 함수 30초 기준 |
| attempt 한도 | 5 | 독성 Dispatch 차단 |
| ProcessedEvent TTL | 16일 | §6.3 |
| Quarantine TTL | 90일 | 무결성 위반 조사 기간 |
| Inbox 보존 | 90일 제안 | 개인정보와 저장 비용 기준. Owner 결정 3 |

## 14. (l) Drift 목록

각 항목은 현재 정본과의 충돌 또는 공백, 해소안, Owner 결정 필요 여부다.

| ID | 충돌·공백 | 해소안 | Owner 결정 |
|---|---|---|---|
| D1 | DynamoDB Outbox 정본 없음 | ADR-0027에서 Producer 소유 DynamoDB Outbox 정의. 정본 distributed-consistency에 저장소 종류와 보존 규칙을 추가하는 후속 PR | 예(ADR-0027 승인과 함께) |
| D2 | Envelope 명명(camelCase 후보 vs snake_case 정본) | 정본 snake_case. §10 매핑 | 아니오 |
| D3 | 이벤트 명명 규칙 미정 | 정본 `<domain>.<aggregate>.<past-tense-fact>` 적용 | 아니오 |
| D4 | 순서·fan-out 요구 | 전역 순서 없음(정본). 예약 순서는 aggregate_version 규칙(§6.5). SNS 보류 | 아니오(순서가 제품 요구로 확인되면 예) |
| D5 | DLQ 런북 없음 | §11.2 런북 초안. 운영 소유자 지정 필요 | 아니오(운영 세션 결정) |
| D6 | Non-VPC Lambda는 Aurora 접근 불가 | Aurora용 Relay는 VPC 안. 접근 방식 A·B·C 비교(§12.3) | 예(Owner 결정 4) |
| D7 | ADR-0025·0026 미병합(둘 다 Proposed, PR #129 브랜치) | 미병합 Proposed로만 인용. ADR-0026 확정 시 Carelog·Finance Outbox 위치 재검토 | 예(Owner 결정 8) |
| D8 | SQS Gate 1 미승인(gate.sqs-introduction deferred) | 본 문서는 Gate 1 입력. Dev Queue 생성은 별도 승인 | 예(Owner 결정 7) |
| D9 | Shared Audit 책임 중복 위험 | Notification 사건은 감사 사실이 아니다. RPL-107(Audit Epic)·RPL-111(SQS 계약)과 책임을 나눈다. 두 티켓 본문은 이번 작업에서 확인하지 않음 | 아니오(범위 확인 NOT_RUN) |
| D10 | Finance 저장소의 NATS 문구 | 본 저장소에 해당 문구 근거 없음. Finance 저장소 확인 필요 | 아니오(NOT_RUN) |
| D11 | causation_id 사용 | 정본 선택 필드. 예약 발화 Intent는 원천 event_id 기록 | 아니오 |
| D12 | Finance 알림 범위(사실 통지만) | 템플릿 allowlist로 강제. 제품 정책 원문은 Finance 정본에서 확인 | 아니오(원문 확인 NOT_RUN) |
| D13 | Carelog 리마인더 트리거 소유자 없음 | 권장: Carelog가 업무 사실을 발행, Notification은 발송 예약만 소유 | 예(Owner 결정 5) |
| D14 | AWS V1 런타임 가정 충돌(ADR-0022 in_review: 독립 EC2 4대 vs Lambda·SQS·DynamoDB 중심) | 본 설계는 서버리스 중심. ADR-0022 정책 방향과 맞는지 확인 | 예(Owner 결정 8과 함께) |
| D15 | Aurora Scale-to-Zero 파라미터(min 0, auto_pause 900s) 근거 없음 | 본 저장소에서 확인되지 않음. platform-infra Terraform 확인 필요. 3.2 전제 | 아니오(사실 확인 NOT_RUN) |
| D16 | Web Push VAPID 키 보관 | Secrets Manager. 생성은 승인 후 | 예(Owner 결정 9) |
| D17 | 입력 상태 목록에 발송 결과 불확실 상태 없음 | `sending`, `unknown_outcome` 추가(§7.1) | 예(Owner 결정 2) |
| D18 | 입력 요청의 레인 명명(B~F)과 명세 레인(A~D)이 다르다 | §15.1 티켓 기준으로 정리 | 아니오 |
| D19 | ADR-0023 §8은 내부 작업을 Spring Boot Application Worker + JPA로 정하지만, 이 설계는 Lambda + DynamoDB lease를 쓴다. 실행 모델이 다르다 | 알림 파이프라인은 Lambda 실행 모델로 확장한다(ADR-0023 대체 아님). ADR-0023 §8의 "내부 Job = Worker + JPA"를 알림 Job에 적용하지 않는다는 해석을 Owner가 확인한다 | 예(Owner 결정 13) |
| D20 | ADR-0023 §5는 DLQ를 Source보다 길게 두라고 한다. 입력 명세에는 보존 기간이 없다 | 수신 4일, DLQ 14일로 확정(§11.1) | 아니오 |
| D21 | 정본 distributed-consistency §5의 결정적 event ID, 보존, 재생 절차 요구를 입력 명세가 명시하지 않는다 | §3.7, §4.6, §11.2에 반영 | 아니오 |
| D22 | Identity 계약(`identity.account.*`)과 내부 조회 API는 Draft 후보다. 참조 조회의 계약이 확정되지 않았다 | §15.4 선행 의존. Identity 계약을 먼저 승인 | 예(Owner 결정 12) |
| D23 | 연락처 이메일을 이벤트 payload로 보내면 정본 민감 데이터 규칙(§13)에 어긋난다 | 이벤트에 이메일을 싣지 않는다. 발송 직전 내부 조회로만 얻는다 | 예(Owner 결정 12) |
| D24 | DEC-093은 V2 저장소에 계정 정본을 복제하지 않고 참조만 하라고 정했다. 계정 상태 투영 설계는 이 결정과 충돌한다 | 발송 직전 Identity 내부 조회(참조)로 해소. 투영은 DEC-093 예외 승인이 있어야 가능 | 예(Owner 결정 12) |

## 15. (m) 구현 레인과 의존 순서

### 15.1 레인 대응

입력 명세의 레인 A~D와 Jira 티켓 구성이 다르다. 아래는 티켓 기준이다(Drift D18).

| 레인 | 티켓 | 범위 | 계약 경계(소비하는 절) |
|---|---|---|---|
| A | RPL-578 (이 문서) | ADR, 상세 설계, 스키마 동결본 | 계약 원본 |
| B | RPL-579 | Outbox 기록 규격 구현, Relay(빠른 경로·깨어 있을 때 보정·3시간 강제), 수신 큐·DLQ, Consumer 검증·원자 기록 | §3, §4, §6 |
| C | RPL-580 | Intent, Inbox, 읽음·전체 읽음, 조회 API, 수신 설정 API, 구독 등록 API(§9.4) | §5.2, §9.4 |
| D | RPL-581 | Dispatch 상태 기계, SES 어댑터, Web Push 어댑터, 발송 직전 재검증, SES 결과 수신 | §5.3, §7, §9, §11.5 |
| E | RPL-585 | Schedule 정본과 포인터, 발화 트랜잭션, 변경·취소 | §5.4, §6.5, §8 |
| F | RPL-590 | 통합 테스트, DLQ 리허설, 알람, 비용 실측, E2E | 전 절 |

### 15.2 의존 순서

```text
A(RPL-578 계약 승인, 스키마 동결)
  └─> B(RPL-579: Outbox·Relay·Consumer 골격)
        └─> C(RPL-580: Intent·Inbox·구독 API)
              ├─> D(RPL-581: Dispatch 어댑터) ── C와 병렬(스키마 동결 뒤)
              └─> E(RPL-585: 예약) ── D13(Owner 결정 5) 결정 전까지 차단
                    └─> F(RPL-590: 통합·복구·관측·비용·E2E)
```

### 15.3 병렬 가능 여부

- B와 C 일부: §5.2 스키마 동결 뒤 C의 API와 B의 Consumer 원자 기록이 병렬 가능하다.
- C와 D: §5.3 Dispatch 스키마 동결 뒤 병렬. 어댑터 작업은 Test Double로 시작할 수 있다.
- E: D13 결정 전 시작하지 않는다. 결정 뒤에는 C의 Intent API와 병렬.
- F: 모든 레인 뒤에 실행한다. 실제 Dev 큐 검증(Gate 2)은 Gate 1 승인 뒤에만.

### 15.4 후속 티켓 후보 (생성하지 않음)

다음은 현재 Epic 레인에 없다. 누락을 막기 위해 후속 티켓 후보로만 적는다. 생성은 Main 또는 Owner 승인 뒤에 한다.

| 후보 | 이유 | 담당 후보 |
|---|---|---|
| Identity 내부 참조 조회 API(계정 상태·연락처 해석, 호출 권한·타임아웃 포함)와 제품 멤버십 조회 API | §9.1 재검증의 원천. 복제 대신 참조(DEC-093) | Identity 저장소, 제품 저장소 |
| Identity 이벤트 발행 구현(`identity.account.*`, 세션 폐기 포함). 계정 비활성화 같은 중요 변경의 우선 발행 | 계약이 Draft. 세션 폐기 시 구독 비활성화의 원천 | Identity 저장소 |
| SES 결과 수신 경로와 configuration set | §11.5. 평판 관리 필수 | RPL-581 또는 운영 세션 |
| Producer 측 Outbox 구현(Dev AI, Finance, Carelog 각 1건)과 published-events 계약 문서 | 이 설계를 쓰는 Producer가 없으면 알림이 생기지 않는다 | 제품 저장소별 |
| 큐·테이블·IAM 생성 요청 | 운영 세션(platform-infra) 소유 | platform-infra |
| 코드 호스팅과 API 노출 설정 | Owner 결정 11 | 결정 후 |

### 15.5 숨은 비용

- Producer와 Identity 조회 API가 빠지면

## 16. Owner 결정 필요 목록

각 항목은 추천 1개다. 답은 해당 결정만 승인한다.

| # | 결정 | 추천 | 버리는 것 |
|---|---|---|---|
| 1 | Relay 최대 지연: 방치된 건(트래픽 없음) | 3시간 강제 보정 + 깨어 있을 때 보정. 트래픽이 있으면 수 분 | 30분 주기(Aurora 약 12시간/일 깨움), 60초 폴링 |
| 2 | 이메일 결과 불확실 시 재발송 | 금지, unknown_outcome으로 조정. 결정 1과 11의 완화를 전제 | 재발송(중복 노출) |
| 3 | Inbox 보존 기간 | 90일 | 무기한 보관 |
| 4 | Relay의 VPC 접근 방식 | 보류. 비교 후 결정: 방식 A(VPC Lambda + Interface Endpoint, 고정비 약 20 USD 이상), 방식 B(VPC 밖 Lambda + Aurora Data API, 사용량 과금, 깨움 특성 측정 필요), 방식 C(Producer 앱 안에서 보정 실행, 추가 고정비 없음, Producer 배포 결합) | NAT 신설(금지) |
| 5 | Carelog 리마인더 원천 소유자 | Carelog가 업무 사실 발행, Notification은 발송 예약 소유 | Notification이 업무 판단까지 소유 |
| 6 | Notification 저장소 해석("새 저장소 없음") | 기존 DynamoDB 사용 범위 내 2 테이블 | 새 데이터베이스 제품 |
| 7 | SQS Gate 1 Dev Queue 생성 | 별도 승인 요청. 이 문서로 승인되지 않음 | 문서 승인을 생성 승인으로 간주 |
| 8 | ADR-0025·0026 미병합 상태에서 설계 진행 | 진행하되 Carelog·Finance Outbox 위치와 런타임 기준(D14)은 ADR-0026 확정 뒤 재검토 | 전면 보류 |
| 9 | VAPID 키 생성·보관 | Secrets Manager, 생성은 승인 후 | 코드 저장소 보관 |
| 10 | DLQ 장기 보관 | DLQ 14일, 장기 보관 없음 | 무제한 보관 |
| 11 | SES 알림 발신 분리와 평판 위험 수용 | 알림 전용 하위 도메인·configuration set, 반송률 킬 스위치. 계정 평판 공유 위험은 Owner가 수용 | 인증 메일과 같은 발신 경로 |
| 12 | 계정 상태·연락처 조회 방식(DEC-093 충돌 해소) | 복제하지 않고 발송 직전 Identity 내부 조회(참조). 실패 시 미발송. 억제 목록만 Notification 소유 | 계정 투영(복제). DEC-093 예외 승인이 필요하며 추천하지 않음 |
| 13 | ADR-0023 §8 실행 모델 해석 | 알림 Job은 Lambda + DynamoDB 실행 모델. ADR-0023 §8 보존, 알림에 적용하지 않는 해석을 명시 | Spring Worker + JPA로 알림 파이프라인 재구현 |
| 14 | 코드 호스팅과 API 노출 | 공유 플랫폼 서비스 저장소의 모듈, 기존 Gateway 경유, 수신자는 인증 주체에서 획득 | 별도 저장소(새 MSA처럼 보임) |

코드 호스팅과 API 노출 방식은 결정 14다. 추천은 공유 플랫폼 서비스 저장소의 모듈로 두고 기존 Gateway를 경유하는 것이다. 수신자는 인증 주체에서 얻는다. 별도 저장소는 새 MSA처럼 보이므로 버린다.

## 17. 알려진 한계 (MINOR, 병합 전 수정 대상 아님)

- 발행 대상별 상태(목적지별 발행 성공)는 향후 과제다. 지금은 Outbox 행 단위 `published_at`만 있다.
- 템플릿 본문의 다국어 처리는 v1 범위가 아니다. `template_version` 기준으로만 고정한다.
- 예약 정밀도는 1분이다. 초 단위 정밀도가 필요하면 §8.5 대안을 검토한다.
- Web Push 구독 수가 많은 사용자의 전송 순서·우선순위는 정하지 않았다.
- 전체 읽음 처리가 대량 항목일 때 완료 시점은 비동기이며 응답 시점과 다를 수 있다.
- 잠금 화면 민감정보 여부는 플랫폼별 동작에 따라 달라질 수 있다. 일반 문구만 쓰는 것으로 완화한다.

## 18. 검증 계획과 NOT_RUN

### 18.1 이번 작업에서 실행한 검사

- `ohmyai knowledge check .`: 문서 계약 검사. 결과는 보고에 기록한다.
- 이 저장소에는 Makefile·package.json 검사 스크립트가 없다. CI는 knowledge-check.yml 템플릿 기준이며 PR에서만 돈다.

### 18.2 실행하지 않은 검사

| 항목 | 상태 | 이유 |
|---|---|---|
| AWS 공개 가격 재확인 | NOT_RUN | 가격 파일이 크고 이번 범위 밖 |
| SES 멱등 토큰 지원 확인 | NOT_RUN | 공식 문서 조회 범위 밖 |
| Aurora ACU·재개 시간·열린 연결 영향 측정 | NOT_RUN | 실환경 측정은 Dev Gate 이후 |
| RDS Proxy와 일시 정지 관계 | NOT_RUN | 공식 문서·측정 필요 |
| EventBridge Scheduler 1회성 예약 한도·취소 API | NOT_RUN | 검토 대안이며 채택 전 확인 |
| Finance·Carelog 저장소 문구 확인 | NOT_RUN | 이 저장소 밖 |
| RPL-107·RPL-111 본문 확인 | NOT_RUN | Jira 조회 없이 문서만 작성 |
| 부하·DLQ 리허설, Dev 실측 | NOT_RUN | 구현 전 |
| CI 실행 | NOT_RUN | 이 브랜치 push에는 CI 트리거가 없다. PR이 없다 |
