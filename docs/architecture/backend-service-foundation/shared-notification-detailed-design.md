# 공통 Notification 상세 설계 (RPL-578)

- Status: Proposed (설계 초안, 독립 설계 검수 전)
- Decision record: [ADR-0027](../../adr/ADR-0027-shared-notification-outbox-and-dynamodb.md)
- Epic: RPL-577 Shared Notification Lane A
- Scope: Dev AI, Finance, Carelog가 공유하는 알림의 계약, 저장 구조, 전달 경로, 복구, 비용, 구현 순서
- Implementation completed: No
- Runtime supported: No
- AWS 리소스 생성·승인: 없음. Gate 1 Dev Queue 생성은 별도 Owner 승인 대상이다.
- 입력: Owner 설계 입력 v0.1(2026-12-21, 정본 아님). 충돌은 §14 Drift로 보고한다.

## 0. 결론 요약

각 항목은 결론 한 줄이다. 근거와 트레이드오프는 해당 절에 있다.

| 항목 | 결론 | 절 |
|---|---|---|
| a. Relay와 Aurora Scale-to-Zero | 커밋 직후 즉시 발행 시도 + 30분 주기 sweeper. 짧은 주기 폴링은 금지 | §3 |
| b. DynamoDB Streams 실패 복구 | Streams 재시도 제한 + 실패 목적지 + 24시간 초과분은 GSI sweeper로 회수 | §4 |
| c. DynamoDB 접근 패턴 | 테이블 2개, GSI 2개(모두 sparse), 조건부 쓰기로 Intent·ProcessedEvent 고유성 보장 | §5 |
| d. Consumer 멱등성과 ACK | ProcessedEvent·Intent·Inbox·Dispatch를 한 TransactWriteItems로 기록한 뒤 ACK | §6 |
| e. Lease·재시도·불확실 결과 | fencing 번호로 DB 상태만 보호한다. 이메일 불확실 결과는 재발송하지 않고 조정한다 | §7 |
| f. 예약 알림 변경·취소·중복 | 예약 항목 버전 조건부 갱신과 결정적 Intent 키로 중복 실행을 막는다 | §8 |
| g. 발송 직전 재검증·개인정보 | 로컬 투영(계정·구독·수신 설정)을 발송 직전 재검사한다. 민감 값은 payload에 넣지 않는다 | §9 |
| h. Envelope 명명 | 정본 snake_case envelope을 쓴다. 제안 camelCase 필드는 payload로 옮긴다 | §10 |
| i. DLQ 런북·관측·큐 수 | 환경별 수신 큐 1개 + DLQ 1개. 알람 표와 redrive 절차를 정한다 | §11 |
| j. 비용 | 고정비는 VPC Endpoint가 지배. 사용량 비용은 작다. 가격은 재확인 전 추정 | §12 |
| k. 물리 결정 | 테이블 2, 수신 큐 1 + DLQ 1(환경별), Relay 주기 빠른 경로 즉시·sweeper 30분 | §13 |
| l. Drift | 18건. 필요한 Owner 결정은 8건 | §14 |
| m. 구현 레인 | RPL-579 → RPL-580 → (RPL-581 ∥ RPL-585) → RPL-590. 계약 동결 뒤 일부 병렬 | §15 |

## 1. 배경과 범위

### 1.1 해결할 문제

- 업무 상태가 바뀌었을 때 사용자에게 알려야 하는 사건이 빠지지 않아야 한다.
- 같은 사건이 여러 번 전달돼도 알림은 한 번만 보여야 한다.
- 발송이 실패하거나 결과를 모를 때 사용자 경험과 운영 책임이 명확해야 한다.
- 알림 내용에 민감정보가 들어가지 않아야 한다.

### 1.2 이번 설계에 포함하지 않는 것

- 네이티브 앱 푸시(APNs, FCM)
- 인증 메일(OTP, 가입 확인) 이관
- Producer 측 도메인 구현(Dev AI, Finance, Carelog 각 저장소)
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
| Schedule | 미래 시각에 Intent를 만들 예약 항목 |
| Projection | 다른 서비스 사실을 이벤트로 받아 Notification 안에 저장한 읽기 사본 |

## 2. 구성과 데이터 흐름

```text
[Producer: PostgreSQL 또는 DynamoDB]
   업무 변경 + outbox 기록 (같은 트랜잭션)
        |
        |-- 빠른 경로: 커밋 직후 발행 시도 (Relay 함수 호출 또는 Streams)
        |-- 보정 경로: sweeper (30분, 미발행 건 회수)
        v
[SQS Standard: notification-intake-<env>] --(redrive)--> [DLQ: notification-intake-dlq-<env>]
        |
        v
[Consumer Lambda]
   검증(event_type allowlist, payload 스키마)
   TransactWriteItems: ProcessedEvent + Intent + Inbox + Dispatch(채널별)
   성공 후 ACK(메시지 삭제)
        |
        v
[Dispatch Lambda] (EventBridge 주기 또는 due 인덱스 조회)
   lease 획득 -> 발송 직전 재검증 -> 채널 호출(트랜잭션 밖) -> 결과 기록(fence 조건)
        |
        +-- Email: 기존 SES
        +-- Web Push: Push API(VAPID)
        +-- In-App: Inbox 자체가 최종 상태 (별도 호출 없음)
```

Schedule은 `schedule sweeper`(1분 주기 EventBridge 호출)가 만료된 항목을 Intent로 바꾼다.

## 3. (a) PostgreSQL Relay와 Aurora Scale-to-Zero

### 3.1 질문

Relay가 Outbox를 주기적으로 읽으면 Aurora Scale-to-Zero의 자동 일시 정지(auto_pause 900s)를 깨는가?

### 3.2 결론

깬다. 따라서 짧은 주기 폴링 Relay는 채택하지 않는다. 채택안은 다음과 같다.

- 빠른 경로: 업무 트랜잭션 커밋 직후, 같은 요청의 Producer가 SQS 발행을 시도한다. 성공하면 `published_at`을 기록한다.
- 보정 경로: EventBridge Scheduler가 30분마다 Relay Lambda를 호출한다. 발행되지 않고 생성 후 5분 이상 지난 Outbox 행만 읽는다.

### 3.3 근거

- auto_pause는 연결과 DB 활동이 900초 없을 때 일시 정지한다. 60초 폴링이면 활동이 900초 안에 반복되므로 정지하지 않는다. 그 결과 ACU 최소치를 계속 지불한다.
- 30분 주기(1800초)는 900초 정지 기준을 넘는다. 각 보정 호출은 한 번 깨우는 비용이 생기지만 나머지 시간은 정지 상태를 유지한다.
- 빠른 경로는 이미 깨어 있는 요청 안에서 실행되므로 추가 깨움이 없다.

### 3.4 대안 비교

| 방식 | 판단 |
|---|---|
| 60초 폴링 Relay | 버림. 정지를 막아 Scale-to-Zero 효과가 없어진다 |
| 15분 폴링 | 버림. 정지 기준(900초)과 경계가 같아 정지가 보장되지 않는다 |
| DB 내부 스케줄러(pg_cron) 또는 LISTEN/NOTIFY 상시 연결 | 버림. 인스턴스를 깨운 상태로 유지한다. 정본도 pg_cron을 MVP 기본 의존성으로 두지 않는다 |
| 커밋 후 즉시 발행만 사용 | 버림. 프로세스 장애 시 유실된다. 보정 경로가 필요하다 |
| 30분 보정 주기 | 채택. 정지 기준을 넘고 최악 지연은 Owner 결정 1로 확인한다 |

### 3.5 숨은 비용

- 빠른 경로가 실패하면 알림 지연이 최대 30분 + 처리 시간이 된다.
- 빠른 경로 발행 뒤 `published_at` 기록이 실패하면 보정 경로가 같은 이벤트를 다시 보낸다. 같은 `event_id`는 Consumer가 걸러야 한다(§6).
- Relay Lambda가 VPC 안에 있어야 Aurora에 접근한다. NAT는 쓰지 않으므로 SQS 등에 Interface VPC Endpoint가 필요하다(§12, Drift D6).

### 3.6 Relay 쿼리 규칙

```text
claim:  SELECT ... FROM outbox
        WHERE published_at IS NULL AND created_at < now() - interval '5 minutes'
        ORDER BY created_at
        LIMIT 500
        FOR UPDATE SKIP LOCKED
send:   SendMessageBatch(최대 10건 단위)
mark:   UPDATE outbox SET published_at = now()
        WHERE id = ANY(:sent_ids) AND published_at IS NULL
```

- `FOR UPDATE SKIP LOCKED`로 빠른 경로와 보정 경로의 경합을 줄인다.
- 5분 유예로 빠른 경로가 진행 중인 행을 건드리지 않게 한다.

## 4. (b) DynamoDB Streams 실패 복구와 오래된 미발행 재처리

### 4.1 결론

- Streams를 빠른 경로로 쓴다.
- Streams 보존 기간 24시간을 넘긴 미발행 건은 GSI sweeper가 회수한다.
- 실패한 Streams 레코드는 실패 목적지(SQS)로 보내고 운영자가 확인한다.

### 4.2 설정 기준

| 설정 | 값(제안) | 이유 |
|---|---|---|
| FilterCriteria | `status = PENDING`인 NewImage만 | 발행 완료 갱신 자체를 다시 처리하지 않는다 |
| BisectBatchOnFunctionError | true | 독이 되는 레코드를 분리한다 |
| MaximumRetryAttempts | 3 | 일시 오류를 짧게 재시도한다 |
| MaximumRecordAgeInSeconds | 3600 | 오래된 레코드는 보정 경로에 넘긴다 |
| ReportBatchItemFailures | true | 부분 실패 레코드만 다시 처리한다 |
| 실패 목적지 | 실패 SQS 큐(환경별) | 실패 메타데이터 보존 |
| ParallelizationFactor | 1 | 같은 파티션 키의 순서를 존중한다. 처리량은 샤드 수로 확보한다 |

### 4.3 GSI sweeper

- Outbox 항목에 `pending_shard`(0~9)와 `status = PENDING` 때만 존재하는 sparse 속성을 둔다.
- GSI `pending-by-shard`: 파티션 키 `pending_shard`, 정렬 키 `created_at`.
- 30분마다 각 샤드에서 `created_at < now - 5분`을 조회해 발행한다.
- 발행 완료 시 `pending_shard` 속성을 제거해 GSI에서 빠지게 한다.

### 4.4 복구 시나리오

| 시나리오 | 동작 |
|---|---|
| Relay Lambda 일시 오류 | ESM 재시도, 이후 보정 경로가 회수 |
| 24시간 넘게 Relay 중단 | Streams 레코드는 사라지지만 GSI에 남아 있어 보정 경로가 회수 |
| 특정 항목만 계속 실패 | Bisect 후 실패 목적지로 이동. 운영자가 원인 수정 후 재처리 |
| 발행 후 완료 표시 실패 | 중복 발행 가능. Consumer 멱등성으로 흡수 |

### 4.5 숨은 비용

- Streams와 GSI를 동시에 운영하므로 쓰기 증폭이 있다. 항목당 쓰기 한 번 추가와 GSI 쓰기 한 번이 생긴다.
- 보존 기간을 넘기는 장애는 GSI 설계로만 막는다. 보정 주기를 늘리면 지연이 커진다.

## 5. (c) DynamoDB 접근 패턴, 테이블, GSI, 조건부 쓰기

### 5.1 결론

- 물리 테이블 2개: `notification-core`, `notification-pipeline`.
- GSI 2개, 모두 sparse(조건 속성이 있는 항목만 인덱싱).
- 고유성은 조건부 쓰기 `attribute_not_exists`로 보장한다.
- 원자 기록은 한 TransactWriteItems(최대 100항목)로 묶는다.

### 5.2 테이블 `notification-core`

| 엔터티 | 파티션 키(pk) | 정렬 키(sk) | 주요 속성 | 고유성·조건 |
|---|---|---|---|---|
| Intent | `INTENT#<scopedKeyHash>` | `META` | intent_id, scoped_business_key, recipient_id, product, template_key, template_version, params, status, expires_at | `attribute_not_exists(pk)` |
| ProcessedEvent | `CONSUMER#<name>` | `EVT#<event_id>` | payload_hash, outcome, first_seen_at, ttl | `attribute_not_exists(sk)` |
| Inbox | `USER#<recipient_id>` | `INBOX#<cursor>` | intent_id, title, body_ref, deep_link, read_at, gsi1 속성 | 읽음 전이는 `read_at` 미존재 조건 |
| Preference | `USER#<recipient_id>` | `PREF#<product>#<channel>` | enabled, updated_at, version | 버전 조건 갱신 |
| Push Subscription | `USER#<recipient_id>` | `PUSH#<endpoint_hash>` | endpoint_ciphertext, p256dh, auth, status, ttl | `endpoint_hash` 고유 |

- `cursor`는 `<created_at_ms>#<ulid>` 형식으로 정렬 가능하게 만든다.
- `scoped_business_key` = `<product>#<tenant>#<template_key>#<recipient_id>#<producer_business_key>`. `event_id`는 넣지 않는다. 같은 사실이 새 `event_id`로 재발행돼도 알림은 한 번만 만든다.
- `scoped_business_key` 원문은 Intent 속성에 두고, 키에는 해시만 쓴다. 키 길이 제한과 식별자 노출을 줄인다.

GSI1 `unread-by-user` (sparse):
- 파티션 키 `gsi1_pk = UNREAD#<recipient_id>`, 정렬 키 `gsi1_sk = <cursor>`.
- `read_at`이 없을 때만 `gsi1_pk`를 설정한다. 읽음 처리 때 속성을 제거한다.
- 미읽음 개수는 `Select: COUNT` 질의로 얻는다. 보존 기간(TTL)으로 크기를 제한한다.

### 5.3 테이블 `notification-pipeline`

| 엔터티 | pk | sk | 주요 속성 | 고유성·조건 |
|---|---|---|---|---|
| Dispatch | `DISPATCH#<intent_id>` | `CH#<channel>#D#<dest_hash>` | status, fence, lease_until, attempt, next_at, provider_ref, last_error_code, version | `attribute_not_exists(pk)` 생성 시. 갱신은 fence 조건 |
| Schedule | `SCHED#<shard 0-9>` | `<fire_at_iso>#<schedule_id>` | status(ACTIVE/CANCELLED/FIRED), version, intent_key, template fields | 취소·변경은 version 조건 |

GSI1 `dispatch-due` (sparse):
- `status`가 `pending`, `retry_wait`, `leased`일 때만 `gsi1_pk = DUE#<shard>`, `gsi1_sk = <next_at>#<dispatch_key>`를 설정한다.
- `shard`는 `hash(dispatch_key) mod 10`.

Schedule은 sk가 시각으로 시작하므로 `sk < now#` 범위 질의를 샤드별로 하면 충분하다. Schedule에는 GSI가 없다.

### 5.4 TransactWriteItems 경계

| 트랜잭션 | 항목 | 크기 |
|---|---|---|
| Consumer 원자 기록 | ProcessedEvent, Intent, Inbox, Dispatch(채널 수만큼) | 메시지당 보통 3~6 항목 |
| 읽음 처리 | Inbox 갱신 | 1 항목 |
| 전체 읽음 | 커서 이하 미읽음을 100항목 단위 여러 트랜잭션으로 | 대량이면 비동기 반복 |
| 예약 확정 | Schedule 상태 전이 + Intent 생성 | 2 항목(두 테이블 가능) |

- 한 TransactWriteItems는 두 테이블에 걸칠 수 있다(같은 계정·리전).
- 채널 수가 많거나 Inbox 항목이 많아 100항목을 넘으면 Consumer가 메시지를 나눠 처리하지 않는다. 대신 그 메시지를 실패로 두고 DLQ로 보내 원인을 확인한다. 채널 수는 현재 최대 3(Email, In-App, Web Push)이다.

### 5.5 숨은 비용

- 항목 1개당 쓰기 비용이 트랜잭션에서 두 배가 된다.
- 한 사용자의 Inbox 파티션은 작아서 핫 파티션 위험은 낮다. Schedule과 Dispatch의 `DUE#` 샤드는 10개로 고정해 쓰기 쏠림을 막는다. 샤드 수는 측정 후 조정한다.

## 6. (d) Consumer 멱등성, 원자 기록, 부분 배치 실패, ACK 시점

### 6.1 결론

메시지 하나를 다음 순서로 처리한다. ACK는 마지막 단계다.

```text
1. 봉투 검증: 필수 필드, schema_version 지원 여부, event_type allowlist
   - 미지원 event_type: 실패로 표시하지 않고 quarantine 기록 후 ACK (무한 재시도 방지)
   - 필수 필드 위반: 같은 방식으로 quarantine 후 ACK
2. payload 검증: 템플릿별 허용 파라미터만 통과, 금지 패턴 검사(§9)
3. TransactWriteItems:
   a. ProcessedEvent(CONSUMER#n, EVT#event_id) 조건부 생성
   b. Intent 조건부 생성(scoped_business_key 해시)
   c. Inbox 생성(사용자 알림 목록에 노출)
   d. Dispatch 생성(채널별, 조건부)
4. 3이 ConditionalCheckFailed면 원인 분기:
   - ProcessedEvent 존재 + payload_hash 동일: 중복. 성공으로 보고 ACK
   - ProcessedEvent 존재 + payload_hash 다름: 무결성 위반. 기존 기록을 바꾸지 않고 quarantine 후 ACK
   - Intent만 존재: 같은 사실의 다른 event_id. 중복으로 보고 ProcessedEvent를 단독 조건부 기록(멱등)한 뒤 ACK
5. 성공 시 ACK(SQS DeleteMessage)
```

### 6.2 부분 배치 실패

- SQS ESM의 `ReportBatchItemFailures`를 켠다. 실패한 `messageId`만 반환한다.
- 가시성 제한 시간은 함수 제한 시간의 6배 이상으로 한다.
- `maxReceiveCount = 5`를 넘으면 DLQ로 간다.
- 일시 실패(DynamoDB 조절 오류, 네트워크)는 재수신을 허용한다. 검증 실패는 재수신 없이 quarantine한다.

### 6.3 ProcessedEvent 보존

- 보존 기간은 SQS 최대 보존 기간(14일)과 재수신 여유를 합친 값을 쓴다. 제안 16일.
- TTL이 지나면 같은 `event_id`가 다시 와도 중복으로 판단할 수 없다. 14일 넘게 지연된 재전달은 Intent 고유 키(scoped_business_key)가 2차로 막는다.

### 6.4 숨은 비용

- 봉투 검증 실패를 ACK하면 원본 메시지는 사라진다. 원본 보관이 필요하면 quarantine 기록에 원문 해시와 메타데이터만 남긴다. 원문 전체 저장은 개인정보 정책 검토 전까지 하지 않는다.

## 7. (e) Lease·Fencing, 재시도, 외부 발송 결과가 불확실할 때

### 7.1 Dispatch 상태 기계

```text
pending ──claim──> leased ──send ok──> provider_accepted
   ^                 |  \
   |                 |   └─ 4xx 확정 실패 ──> permanent_failure
   |                 |
   |                 └─ 일시 실패 ──> retry_wait ──(next_at)──> pending
   |                 |
   |                 └─ 결과 불확실 ──> unknown_outcome (재발송 금지, 조정 대상)
   |
   └─ lease 만료(leased + lease_until 경과) ──> 다음 claim이 이어받음
suppressed: 발송 직전 재검증 실패(수신 설정 꺼짐, 구독 없음, 계정 비활성)
dead: 최대 시도 초과
```

ADR 요청 상태 목록(pending, leased, retry_wait, provider_accepted, permanent_failure, suppressed, dead)에 `unknown_outcome`을 추가했다. 이유는 §7.4다(Drift D17).

### 7.2 Lease와 fencing

- claim: 조건 `status ∈ {pending, retry_wait} AND next_at <= now` 또는 `status = leased AND lease_until < now`. 성공 시 `fence = fence + 1`, `lease_until = now + 60초`.
- 완료 기록: 조건 `fence = :my_fence AND status = leased`. 실패하면 다른 실행이 lease를 이어받은 것이므로 결과를 버린다.
- fencing은 우리 DB 상태가 뒤섞이는 것만 막는다. 외부 제공자는 fence를 모르므로 제공자 쪽 중복은 막지 못한다. 따라서 lease 60초는 발송 호출 제한 시간 10초와 함수 제한 시간 30초보다 길게 둔다.

### 7.3 재시도

| 오류 | 분류 | 처리 |
|---|---|---|
| SES 5xx, Throttling(429), 연결 시간 초과(요청 전) | 일시 | 지수 백오프 + 전체 지터: 1분, 5분, 15분, 1시간, 4시간. 최대 5회 후 dead |
| SES 잘못된 주소, 정책 거부 | 확정 실패 | permanent_failure. 재시도 없음 |
| Web Push 429 | 일시 | Retry-After 준수 |
| Web Push 404, 410 | 구독 소멸 | permanent_failure + 구독 상태 gone |
| Web Push 5xx | 일시 | 백오프 재시도 |
| 요청 후 응답 없음(시간 초과 뒤) | 불확실 | §7.4 |

### 7.4 외부 발송 결과가 불확실할 때: 중복 발송과 누락 선택

결론: 이메일은 재발송하지 않는다. 불확실 건은 `unknown_outcome`으로 두고 SES 전달 이벤트 또는 운영 조정으로 확정한다.

근거:
- 이메일 중복은 사용자가 바로 보고 되돌릴 수 없다. 특히 계정 관련 알림이면 신뢰 사고가 된다.
- 누락은 알림 재조회(Inbox)로 일부 보완된다. 이메일은 Inbox와 함께 발송하므로 앱 안에서는 사용자가 확인할 수 있다.
- SES 송신 API가 호출자 지정 멱등 토큰을 받는다는 근거를 확인하지 못했다(NOT_RUN, 공식 문서 재확인 필요).

Web Push는 `Topic` 헤더(최대 32자, 같은 값이면 제공자가 대기 메시지를 대체)를 `dispatch_key` 해시로 설정하고 불확실 건을 1회 재시도한다. 중복이 화면에 두 번 뜨지 않게 한다.

트레이드오프:
- 이메일 누락 위험이 남는다. 운영 알람(unknown_outcome 건수)과 주간 조정으로 관리한다.
- 대안인 "재발송"을 택하면 사용자 중복 노출 위험이 생긴다.
- 제품 정책 결정이므로 Owner 결정 2로 올린다.

### 7.5 숨은 비용

- lease 만료 뒤 이어받는 로직은 시계 오차에 민감하다. lease 비교는 DynamoDB 서버 시각 대신 Lambda 발송 시작 시 기록한 `now`를 쓰므로 시계 편차를 lease 여유에 포함한다.

## 8. (f) 예약 알림의 변경, 취소, 중복 실행 방지

### 8.1 결론

- 예약 항목은 `version` 조건부 갱신으로 변경·취소한다.
- 실행은 Schedule 항목을 `FIRED`로 바꾸는 조건부 전이와 결정적 Intent 키로 한 번만 한다.
- Scheduler 호출이 중복돼도 Intent 고유성이 막는다.

### 8.2 흐름

```text
예약 생성: Schedule(ACTIVE, version=1) 조건부 생성. 업무 원천 이벤트가 근거
변경: 조건 version = n 으로 fire_at·params 갱신, version = n+1
취소: 조건 status = ACTIVE 로 CANCELLED 전이, version + 1
실행(1분 sweeper):
  1) 샤드별 sk < now# 범위 조회 (status = ACTIVE 항목만)
  2) Intent 조건부 생성, 키 = "sched#<schedule_id>#<fire_at>" (결정적)
     - ConditionalCheckFailed면 이전 실행이 이미 Intent를 만든 것이므로 3)으로 진행
  3) Schedule을 조건부로 FIRED 전이(조건 status = ACTIVE AND version = v)
     - 실패하면 취소나 변경이 끼어든 것이므로 Intent는 발송 직전 재검증(§9.1)에서 suppressed 처리
```

### 8.3 숨은 비용과 한계

- 1분 sweeper는 샤드 10개 × 1440회 = 하루 14,400회 질의다. 비용은 작지만 질의 수가 많다. 예약 정밀도가 1분 이내면 충분하다. 더 정밀하면 EventBridge Scheduler 1회성 예약을 검토한다(상세 검토 NOT_RUN).
- FIRED 후 Intent 생성 전에 크래시가 나면 알림이 누락된다. 그래서 순서를 `Intent 생성 조건부 → FIRED 전이`로 바꾸는 대안도 검토했다. 이 경우 크래시 시 Intent가 있는데 FIRED가 아니므로 재실행이 Intent 고유성에 막힌다. 따라서 **Intent를 먼저 만들고 FIRED를 전이하는 순서를 채택한다**. 이 순서는 중복 없이 누락도 막는다.
- 리마인더의 원천 사실(언제, 무엇을)은 Carelog 소유다. 소유자가 정해지지 않았다(Drift D13, Owner 결정 5).

## 9. (g) 발송 직전 재검증, 개인정보, 민감 정보 금지

### 9.1 발송 직전 재검증

발송 직전 Dispatch Worker는 다음을 로컬 투영으로 확인한다. 외부 서비스를 동기 호출하지 않는다.

| 확인 | 근거 | 실패 시 |
|---|---|---|
| 수신 설정 켜짐 | Preference 항목 | suppressed |
| 구독 활성(Push) | Push Subscription status | suppressed(Push) |
| 계정 활성 | Identity 이벤트 `identity.account.deactivated` 등으로 갱신한 투영 | suppressed |
| 제품 멤버십 유효 | Producer 이벤트로 갱신한 투영(ADR-0024 Product Membership 기준) | suppressed |
| 예약 여전히 ACTIVE | Schedule 항목(예약 경로만) | suppressed |

- 투영이 없으면 "확인 불가"로 보고 발송하지 않는다. 기본값은 발송하지 않는다.
- 투영의 지연은 허용한다. 계정 비활성화처럼 중요한 변경은 발행 우선순위를 높이는 운영 규칙을 둔다.

### 9.2 개인정보 규칙

- payload에는 식별자와 템플릿 파라미터만 둔다. 본문 텍스트는 템플릿 버전 기준으로 렌더링한다.
- 템플릿별 허용 파라미터 목록(allowlist) 밖의 키는 거부한다.
- 금지 값: 비밀번호, 토큰, OTP(6자리 숫자 단독), JWT 형태, OAuth 원문, 진료·투자 원문 내용. 패턴 검사로 거부하고 quarantine한다.
- Finance 알림은 사실 통지만 허용한다. 매수·매도 타이밍 판단 문구는 템플릿 목록에 없어 거부된다(Drift D12).
- 로그에는 수신자 주소와 본문을 남기지 않는다. 해시 또는 Intent ID만 남긴다.
- Push 잠금 화면 문구는 일반 문구("새 알림이 있습니다")만 사용한다.

### 9.3 Web Push 보안

- 구독 endpoint는 HTTPS이고 알려진 Push 서비스 호스트 목록에 속하는지 검사한다. 그 밖의 URL로 요청하지 않는다(SSRF 방지).
- `p256dh`, `auth` 길이와 형식을 검사한다.
- endpoint는 KMS로 암호화해 저장한다.
- VAPID 개인키는 Secrets Manager에 두며, 생성·보관은 비밀값 승인 대상이다(Owner 결정 9).
- 딥링크는 같은 출처의 라우트 식별자만 허용한다(`src/constants/routes.ts`의 라우트 키). 외부 URL은 금지한다.

### 9.4 숨은 비용

- 재검증 투영이 오래되면 해지한 사용자에게 알림이 갈 수 있다. 투영 지연 지표를 관측 항목에 넣는다(§11).

## 10. (h) 이벤트 Envelope 명명 차이 해소

### 10.1 결론

정본 snake_case envelope을 그대로 쓴다. 입력 명세의 camelCase 후보 필드는 envelope이 아니라 **payload** 또는 Producer 계약으로 옮긴다. Foundation envelope은 바꾸지 않는다.

### 10.2 매핑 표

| 입력 명세 후보 | 적용 위치 | 결정 |
|---|---|---|
| eventId | envelope `event_id` | 정본 사용 |
| schemaVersion | envelope `schema_version` | 정본 사용 |
| eventType | envelope `event_type` | 정본 사용 |
| producer | envelope `producer` | 정본 사용 |
| occurredAt | envelope `occurred_at` | 정본 사용(업무 사실 시각) |
| correlationId | envelope `correlation_id` | 정본 사용(워크플로 묶음) |
| (없음) | envelope `causation_id` | 정본 선택 필드. 예약 실행이 만든 Intent는 원천 event_id를 기록 |
| (없음) | envelope `aggregate_type`, `aggregate_id` | 필수. Producer 업무 대상(예: Carelog 일정, Finance 리서치 작업) |
| productId | payload `product` | 템플릿 허용 목록에 포함 |
| tenant / workspaceId | payload `tenant_id` | 조직 경계 필요 시. 없으면 생략 |
| recipientId | payload `recipient_id` | 인증 주체가 아니라 Producer가 확정한 수신자. 발송 시 Notification이 재검증 |
| businessKey | payload `business_key` | scoped key 구성 요소 |
| templateKey, templateVersion | payload `template_key`, `template_version` | 템플릿 식별 |
| minimalParameters | payload `params` | allowlist 검사 |
| expiresAt | payload `expires_at` | Intent 만료 |

### 10.3 명명 규칙

- 이벤트 이름: `<domain>.<aggregate-or-capability>.<past-tense-fact>`, 소문자, 하이픈.
- 예시(Notification 관련 Producer 후보, 확정 아님):
  - `devai.research-task.completed`
  - `finance.analysis.completed`
  - `carelog.follow-up.scheduled`
- 명령형 이름(`send-…`, `notify-…`)은 금지한다.
- 이름 책임은 Producer에 있다. Notification은 allowlist에 있는 이름만 소비한다.

### 10.4 숨은 비용

- Producer마다 payload 계약 문서를 써야 한다(정본 §12 위치: `<producer>/docs/contracts/published-events.md`). 계약 문서 수가 늘어난다.
- `aggregate_type`/`aggregate_id`가 필수라서 aggregate가 없는 알림 사건은 가상 aggregate를 만들면 안 된다. 실제 업무 대상을 찾지 못하면 Producer 설계를 다시 본다.

## 11. (i) DLQ 런북, 재처리, 관측, 큐 수

### 11.1 큐 구성

- 환경별 수신 큐 1개(`notification-intake-<env>`) + DLQ 1개(`notification-intake-dlq-<env>`).
- 카테고리별 큐와 채널별 큐는 만들지 않는다.
- 수신 큐 표준 큐(Standard). 순서는 보장하지 않으며 `aggregate_version`으로 오래된 사건을 판별한다(Consumer 규칙은 §6과 정본 event-envelope §9).
- DLQ 보존은 14일(Source와 같은 최대치). 장기 보관은 Owner 결정 10.

### 11.2 DLQ 런북

1. 알람 확인: DLQ 메시지 수 > 0.
2. 메시지 속성과 quarantine 기록으로 원인 분류: 검증 실패, 무결성 위반, 일시 오류 누적, 독성 payload.
3. 원인별 조치:
   - 검증 실패: Producer 계약 위반. Producer에 티켓 전달. 재처리하지 않음
   - 무결성 위반: 원본 해시와 기존 기록 비교. 기존 기록은 바꾸지 않음
   - 일시 오류 누적: 원인 복구 후 재처리
   - 독성 payload: 격리 유지. 개인정보 여부 확인 뒤 삭제 판단
4. 재처리: 같은 환경 DLQ → 수신 큐 재이동. 속도 제한 설정. 재이동 전 메시지 수와 샘플 확인.
5. 재처리 기록: 날짜, 건수, 원인, 실행자를 운영 기록에 남긴다.

재처리 원칙:
- 원인을 고치기 전 무한 재처리하지 않는다.
- Production DLQ 메시지를 Dev로 옮기지 않는다.
- 재처리는 ProcessedEvent 덕분에 효과가 두 번 나지 않는다(멱등).
- DLQ 조회·이동 권한은 Consumer 실행 역할과 분리한다.

### 11.3 알람

| 지표 | 임계 | 조치 |
|---|---|---|
| 수신 큐 가장 오래된 메시지 나이 | > 5분 경고, > 30분 호출 | Consumer 오류·동시성 확인 |
| DLQ 메시지 수 | > 0 호출 | §11.2 |
| Streams 반복 나이(IteratorAge) | > 5분 경고 | Relay 확인 |
| Outbox 미발행 나이(사용자 지표) | > 30분 호출 | Producer와 Relay 점검 |
| Dispatch due 미처리 수 | 샤드별 누적 증가 경고 | Dispatch 동시성·SES 한도 확인 |
| SES 429·5xx 비율 | 일정 기준 초과 | 백오프 상태 확인 |
| unknown_outcome 건수 | > 0이면 일일 검토 | 조정 대상 확인 |
| 발송 직전 재검증 투영 지연 | 기준 초과 | 투영 지연 원인 확인 |
| DynamoDB 조절 오류 | > 0 경고 | 용량 모드와 핫 키 확인 |

임계값 숫자는 Owner 결정이 아니라 Dev 측정 뒤 정한다. 여기서는 종류만 확정한다.

### 11.4 숨은 비용

- 알람이 많으면 피로가 생긴다. 호출은 DLQ, Outbox 미발행, unknown_outcome 세 가지에만 둔다.

## 12. (j) 비용 추정

### 12.1 주의

- 이 절은 추정이다. AWS 공개 가격 페이지를 이번 작업에서 조회하지 않았다(NOT_RUN). 아래 단가는 재확인 전 **UNKNOWN 추정**이다.
- 가정 트래픽은 다음과 같다.
  - 월 이벤트 5만 건, 발송 시도 10만 건(이메일 3만, Web Push 7만)
  - 월 Inbox 쓰기 5만, 읽음 갱신 10만
  - 활성 사용자 5,000명
  - 리전: ap-northeast-2

### 12.2 항목별 추정

| 항목 | 가정 계산 | 추정 월 비용 | 상태 |
|---|---|---|---|
| SQS 요청 | 발행 5만 + 수신 약 2만(배치) + 삭제 5만 + 보정 등 | 무료 구간 내 가능성 높음 | 단가 UNKNOWN |
| DynamoDB 쓰기 | 항목당 2배(트랜잭션) × 약 4항목 × 5만 + 갱신 약 30만 → 약 70만~100만 WRU | 약 1~2 USD | 단가 UNKNOWN |
| DynamoDB 읽기 | 약 100만 RRU | 1 USD 미만 | 단가 UNKNOWN |
| DynamoDB 저장 | 보존 90일, 수 GB 이내 | 1 USD 미만 | UNKNOWN |
| Lambda | 호출 약 50만, 평균 0.2초 × 512MB | 무료 구간 내 가능성 높음 | 단가 UNKNOWN |
| EventBridge 보정·sweeper | 1분 sweeper 약 4.3만 + 30분 보정 | 무료 구간 또는 소액 | UNKNOWN |
| SES | 3만 건 × 0.10 USD/1,000 | 약 3 USD | 단가 UNKNOWN |
| Web Push | 제공자 요금 없음 가정 | 0 | 가정 |
| VPC Interface Endpoint(SQS 등, Relay Lambda용) | 시간당 AZ당 과금 × 730h × AZ 2개 | 약 20 USD 이상 고정비 | 단가 UNKNOWN |
| CloudWatch 알람·로그 | 알람 10개 + 로그 수 GB | 수 USD | UNKNOWN |
| Aurora 추가 기동 | 보정 깨움 하루 48회 × 재개 시간 | 측정 전 UNKNOWN | Aurora ACU 단가 미확인 |

### 12.3 요약

- 고정비 최대 항목은 Relay Lambda가 VPC 안에서 SQS에 접근할 때 필요한 Interface VPC Endpoint다. NAT를 금지하므로 이 비용은 피하기 어렵다.
- Producer가 DynamoDB이고 Lambda가 VPC 밖에 있으면 Endpoint 없이 공용 엔드포인트로 발행할 수 있다. 이 경우 고정비가 줄어든다.
- 사용량 비용은 작다. 실제 규모에서 가장 큰 변수는 Aurora ACU 기동 횟수다.

### 12.4 확인할 것

- AWS 공개 가격(ap-northeast-2)에서 위 단가 재확인(NOT_RUN)
- Aurora ACU 단가와 재개 시간 측정
- 실제 Producer 이벤트량 측정 뒤 재계산

## 13. (k) 물리 결정표

| 항목 | 결정 | 근거 |
|---|---|---|
| DynamoDB 테이블 수 | 2(`notification-core`, `notification-pipeline`) | 사용자 중심 읽기와 발송 파이프라인의 쓰기 패턴을 나눈다. 두 테이블 사이 트랜잭션은 허용된다 |
| GSI 수 | 2(sparse). core: unread, pipeline: dispatch-due | 필요한 질의만 인덱싱 |
| 수신 큐 수 | 환경별 1개 | ADR-0023 구독자별 큐 원칙. 카테고리별 금지 |
| DLQ 수 | 환경별 1개 | 실패 격리와 재처리 단일 절차 |
| Streams 샤드 | Outbox 테이블 기준, 쓰기 수에 따라 자동 | 측정 전 고정하지 않음 |
| Relay 빠른 경로 | 커밋 직후 즉시 | 지연 최소 |
| Relay 보정 주기 | 30분 | auto_pause 900초 초과. 최악 지연 30분 |
| 발송 Dispatch 주기 | due 인덱스 기반 1분 | 지연과 질의 수 균형 |
| 예약 sweeper | 1분 | 예약 정밀도 기준 |
| 샤드 수 | 10 | 쓰기 쏠림 방지 측정 전 기본값 |
| lease | 60초 | 발송 제한 10초와 함수 30초 기준 |
| ProcessedEvent TTL | 16일 | SQS 최대 보존 14일 + 여유 |
| Inbox 보존 | 제안 90일 | 개인정보와 저장 비용 기준. Owner 결정 3 |

## 14. (l) Drift 목록

각 항목은 현재 정본과의 충돌 또는 공백, 해소안, Owner 결정 필요 여부다.

| ID | 충돌·공백 | 해소안 | Owner 결정 |
|---|---|---|---|
| D1 | DynamoDB Outbox 정본 없음 | ADR-0027에서 Producer 소유 DynamoDB Outbox 정의. 정본 distributed-consistency에 Outbox 저장소 종류를 추가하는 후속 PR 필요 | 예(ADR-0027 승인과 함께) |
| D2 | Envelope 명명(camelCase 후보 vs snake_case 정본) | 정본 snake_case 사용. §10 매핑 | 아니오(정본 준수). 입력 명세 원문은 비정본으로 유지 |
| D3 | 이벤트 명명 규칙 미정 | 정본 `<domain>.<aggregate>.<past-tense-fact>` 적용. Notification은 이름을 정하지 않음 | 아니오 |
| D4 | 순서·fan-out 요구 | 전역 순서 없음(정본 §9). aggregate_version으로 오래된 사건 판별. SNS 보류 | 아니오(순서가 제품 요구로 확인되면 예) |
| D5 | DLQ 런북 없음 | §11.2 런북 초안. 운영 소유자 지정 필요 | 아니오(소유자 지정은 운영 세션 결정) |
| D6 | Non-VPC Lambda는 Aurora 접근 불가 | Aurora용 Relay는 VPC Lambda. NAT 없이 Interface Endpoint 필요. DynamoDB Producer는 VPC 밖 가능 | 예(고정비 승인, Owner 결정 4) |
| D7 | ADR-0025·0026 미병합(둘 다 Proposed, PR #129 브랜치) | 미병합 Proposed로만 인용. ADR-0026 확정 시 Carelog·Finance Outbox 위치 재검토 | 예(Owner 결정 8) |
| D8 | SQS Gate 1 미승인(gate.sqs-introduction deferred) | 본 문서는 Gate 1 입력. Dev Queue 생성은 별도 승인 | 예(Owner 결정 7) |
| D9 | Shared Audit 책임 중복 위험 | Notification 사건은 감사 사실이 아니다. RPL-107(Audit Epic)과 RPL-111(SQS 계약)과 책임을 나눈다. 두 티켓 본문은 이번 작업에서 확인하지 않음 | 아니오(범위 분리 확인 필요. NOT_RUN) |
| D10 | Finance 저장소의 NATS 문구 | 본 저장소에 해당 Finance 문구 근거가 없다. Finance 저장소 확인 필요 | 아니오(NOT_RUN, Finance 저장소에서 확인) |
| D11 | causation_id 사용 | 정본 선택 필드. 예약 실행은 원천 event_id를 causation으로 기록 | 아니오 |
| D12 | Finance 알림 범위(사실 통지만) | 템플릿 allowlist로 강제. 제품 정책 원문은 Finance 정본 문서에서 확인 필요 | 아니오(정책 원문 확인 NOT_RUN) |
| D13 | Carelog 리마인더 트리거 소유자 없음 | 권장: Carelog는 업무 사실(일정 생성·변경·취소)을 발행하고, Notification은 발송 예약만 소유 | 예(Owner 결정 5) |
| D14 | AWS V1 런타임 가정 충돌(ADR-0022 in_review: 4개 독립 EC2) | 본 설계는 Lambda·SQS·DynamoDB 중심. ADR-0022 정책 방향과 맞는지 확인 필요 | 예(결정 8과 함께 런타임 기준 확인) |
| D15 | Aurora Scale-to-Zero 파라미터(min 0, auto_pause 900s) 근거 없음 | 본 저장소에서 확인되지 않음. platform-infra Terraform 확인 필요 | 아니오(사실 확인 NOT_RUN) |
| D16 | Web Push VAPID 키 보관 | Secrets Manager 보관, 비밀값 승인 | 예(Owner 결정 9) |
| D17 | ADR 요청 상태 목록에 발송 결과 불확실 상태 없음 | `unknown_outcome` 추가. 재발송 금지 정책 | 예(Owner 결정 2) |
| D18 | 입력 요청의 레인 명명(B~F)과 명세 레인(A~D)이 다르다 | §15.1 티켓 기준 매핑으로 정리 | 아니오 |

## 15. (m) 구현 레인과 의존 순서

### 15.1 레인 대응

입력 명세의 레인 A~D와 Jira 티켓 구성이 다르다. 아래는 티켓 기준이다(Drift D18 참고).

| 레인 | 티켓 | 범위 | 계약 경계 |
|---|---|---|---|
| A | RPL-578 (이 문서) | ADR, 상세 설계 | 계약 정본 |
| B | RPL-579 | Outbox 기록(Producer 공통 규격), Relay(빠른 경로·보정), 수신 큐와 DLQ, Consumer 검증·원자 기록 | 봉투·Outbox 규격, ProcessedEvent |
| C | RPL-580 | Intent, Inbox, 읽음·전체 읽음, 조회 API, 수신 설정 API | Intent 키 규칙, Inbox·Preference 스키마 |
| D | RPL-581 | Dispatch 상태 기계, SES 어댑터, Web Push 어댑터, 구독 API | Dispatch 스키마, lease·재시도 규칙 |
| E | RPL-585 | Schedule 항목, 예약 sweeper, 변경·취소 | Schedule 스키마, 결정적 Intent 키 |
| F | RPL-590 | 통합 테스트, DLQ 리허설, 알람, 비용 실측, E2E | 전 계약 |

### 15.2 의존 순서

```text
A(RPL-578 계약 승인)
  └─> B(RPL-579: Outbox·Relay·Consumer 골격)
        └─> C(RPL-580: Intent·Inbox 스키마 고정 후 API)
              ├─> D(RPL-581: Dispatch 어댑터) ── 병렬 가능: C와 D는 스키마 동결 후 병렬
              └─> E(RPL-585: 예약) ── D13 Owner 결정 전까지 차단
                    └─> F(RPL-590: 통합·복구·관측·비용·E2E)
```

### 15.3 병렬 가능 여부

- B와 C 일부: 스키마 동결 뒤에는 C의 API 작업과 B의 Consumer 원자 기록이 병렬 가능하다. 스키마 동결 전에는 순차다.
- C와 D: Dispatch 스키마가 Intent와 같은 테이블 설계를 공유하므로 스키마 동결 뒤 병렬이다.
- E: D13 결정 전에는 시작하지 않는다. 결정 뒤에는 C의 Intent API와 병렬로 시작할 수 있다.
- F: 모든 레인 뒤에 실행한다. Gate 2(실제 Dev 큐 검증)는 Gate 1 승인이 있어야 한다.

### 15.4 Producer 측 작업(범위 밖, 후속 티켓 필요)

Dev AI, Finance, Carelog 각 저장소의 Outbox 구현과 payload 계약 문서는 이 Epic의 레인 B~F에 없다. 후속 티켓 후보로 제안한다. 생성은 하지 않았다.

- Producer 공통 Outbox 규격 적용(제품별 1건)
- 제품별 published-events 계약 문서(제품별 1건)

### 15.5 숨은 비용

- Producer 측 작업이 빠지면 Notification 구현이 끝나도 실제 알림이 발생하지 않는다. 이 의존을 Epic 추적에 명시해야 한다.

## 16. Owner 결정 필요 목록

각 항목은 추천 1개다. 답은 해당 결정만 승인한다.

| # | 결정 | 추천 | 버리는 것 |
|---|---|---|---|
| 1 | Relay 최대 지연 기준 | 빠른 경로 즉시, 보정 30분 | 1분 폴링(Scale-to-Zero 손실) |
| 2 | 이메일 결과 불확실 시 재발송 | 금지, unknown_outcome으로 조정 | 재발송(중복 노출 위험) |
| 3 | Inbox 보존 기간 | 90일 | 무기한 보관(개인정보·비용) |
| 4 | VPC Lambda용 Interface Endpoint 고정비 | 승인(Aurora Relay 경로) | NAT 신설(금지 사항) |
| 5 | Carelog 리마인더 원천 소유자 | Carelog가 업무 사실 발행, Notification은 발송 예약 소유 | Notification이 업무 판단까지 소유 |
| 6 | Notification 저장소 해석 | 기존 DynamoDB 사용 범위 내 2 테이블, 새 DB 제품 없음 | 새 데이터베이스 제품 도입 |
| 7 | SQS Gate 1 Dev Queue 생성 | 별도 승인 요청(이 문서로 승인되지 않음) | 문서 승인을 생성 승인으로 간주 |
| 8 | ADR-0025·0026 미병합 상태에서 설계 진행 | 진행하되 Carelog·Finance Outbox 위치는 ADR-0026 확정 뒤 재검토 | 전면 보류 |
| 9 | VAPID 키 생성·보관 | Secrets Manager, 생성은 승인 후 | 코드 저장소 보관 |
| 10 | DLQ 보존 기간과 장기 보관 | 14일, 장기 보관 없음 | 무제한 보관(개인정보·비용) |

## 17. 검증 계획과 NOT_RUN

### 17.1 이번 작업에서 실행한 검사

- `ohmyai knowledge check`(문서 계약 검사)와 `ohmyai knowledge manifest` 결과를 커밋 전 확인한다. 결과는 보고서에 기록한다.
- 이 저장소에는 Makefile, package.json 검사 스크립트가 없다. CI는 `knowledge-check.yml` 템플릿 기준이다.

### 17.2 실행하지 않은 검사

| 항목 | 상태 | 이유 |
|---|---|---|
| AWS 공개 가격 재확인 | NOT_RUN | 가격 파일 용량이 크고 이번 범위 밖 |
| SES 멱등 토큰 지원 확인 | NOT_RUN | 공식 문서 조회 범위 밖 |
| Aurora ACU·재개 시간 측정 | NOT_RUN | 실환경 측정은 Dev Gate 이후 |
| Finance·Carelog 저장소 문구 확인 | NOT_RUN | 이번 작업은 이 저장소만 다룸 |
| RPL-107·RPL-111 본문 확인 | NOT_RUN | Jira 접근 없이 문서만 작성 |
| 부하·DLQ 리허설 | NOT_RUN | 구현 전 |
