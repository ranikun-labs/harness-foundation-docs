---
title: "Outbox 이벤트 계약과 전달 안전 불변식을 저장소 중립으로 정하고 RDB·DynamoDB 물리 구현은 분리한다"
adr_id: "ADR-0030"
document_status: proposed
decision_status: proposed
decision_scope: architecture
owner: architecture
authors: [claude]
reviewers: []
approvers: []
created_at: "2026-12-24"
---
## 2. Status

### Document Status

```text
document_status: proposed
decision_status: proposed  # 제안. 발효 전에는 구현·Provisioning·Migration 착수 근거로 쓰지 않는다
effective_from: null  # 일반화 발효는 별도 Owner Gate. 발효 기록 커밋에서 채운다
implementation_status: not_started
runtime_support_status: not_supported
product_release_status: not_released
```

- 이 문서는 Proposed 개정안이다. 발효하지 않는다. 기존 ADR 본문(ADR-0015, ADR-0023, ADR-0027, ADR-0029)은 바꾸지 않는다.
- 일반화 발효(ADR-0023 §8의 Worker + JPA 기본 방식에 대한 일반 예외 포함)는 별도 Owner Gate다.
- 승인자: 없음(제안 단계).

## 1. Decision Summary

- 결정(제안): Outbox의 **이벤트 계약과 전달 안전 불변식**은 저장소와 무관하게 하나로 정한다. **물리 구현**(RDB 테이블·릴레이, DynamoDB 항목·Streams·GSI 색인)은 저장소별로 분리한다.
- 추천 1개: 정본은 언제나 **Outbox 기록**이다. DynamoDB Streams는 빠른 전달을 위한 **깨우기 신호**로만 쓴다. 누락분은 **주기적 복구 경로**(RDB는 새로 만들 폴링 릴레이, DynamoDB는 GSI 보정)가 처리한다. 복구 경로가 없으면 Streams 경로를 켜지 않는다.
- 이 문서가 하지 않는 것: 일반 Outbox 강제 적용, 상시 Worker 강제, Exactly-once 가정, Streams 단독 내구성, 외부 발송의 자동 재시도, 새 공통 모듈 신설.

## 2. Context

### 2.1 문제

- 업무 상태 변경과 "이벤트를 발행해야 한다"는 기록을 같은 로컬 트랜잭션에 남겨야 이벤트가 유실되지 않는다(정본 `distributed-consistency-policy.md` §5).
- 저장소가 RDB(Carelog·Finance의 전환기 Aurora 경로)와 DynamoDB(Notification, 서버리스 주력 경로)로 갈라지면, 저장소마다 전달 규칙이 달라질 위험이 있다.
- 현재 DynamoDB 쪽에는 공통 모듈 `foundation-outbox`가 있지만, RDB 쪽에는 같은 계약의 구현이 없다. Streams 빠른 경로는 설계(ADR-0027 §4.2)에만 있고 코드가 없다.

### 2.2 현재 정본이 허용하는 범위

- ADR-0015 §7.6과 `event-envelope-contract.md`: Transactional Outbox를 모든 이벤트에 강제하지 않는다. Envelope를 Outbox 커밋 전에 만든다. 발행 뒤 기록 전 장애 때는 같은 `event_id`로 재발행한다.
- ADR-0023 §8: 내부 Job은 Spring Boot Application Worker + JPA로 실행한다. Notification 파이프라인에는 ADR-0027 §4.4가 명시 예외를 둔다(2026-12-24 Owner 승인, DEC-208).
- ADR-0029: 결과를 모르는 실행을 자동으로 다시 실행하지 않는다는 원칙을 Shared AI 실행 상태에 둔다. 이 원칙은 §6 결과 불명 처리와 같은 방향이다.
- `distributed-consistency-policy.md` §5.0: DynamoDB Producer Outbox는 알림 Producer에 한정한다. 전역 채택은 결정하지 않았다.

### 2.3 공백

- 저장소 중립 계약(이벤트 식별, 순서, 결과 불명, 보존 기간)이 한 문서에 없다.
- RDB 릴레이는 코드가 없다(§7). 지시 원문의 "기존 폴링 릴레이 재사용"은 근거가 없다. 새 구현이 필요하다.
- 저장소 전환(Migration Toolkit) 때 미발행 이벤트의 유실·중복을 막는 완료 조건과 롤백 기준이 없다.

## 3. 공통 계약과 불변식

모든 저장소 구현이 지켜야 하는 불변식이다. 구현 방식은 여기서 정하지 않는다.

| ID | 불변식 | 근거 |
|---|---|---|
| I-1 | 업무 상태 변경과 Outbox 기록은 **같은 로컬 트랜잭션**에서 쓴다. 업무 저장소와 Outbox 저장소를 나누는 Dual Write를 금지한다 | distributed §5, ADR-0027 §3 |
| I-2 | `event_id`는 생성 시 정하고 재발행·재시도·재생·저장소 전환에서 바꾸지 않는다. 같은 `event_id`에 다른 내용이 오면 충돌로 거부한다(내용 지문 비교) | envelope §6, OutboxEvent |
| I-3 | 전달은 **최소 한 번**(at-least-once)이다. Exactly-once를 가정하지 않는다. 소비자는 `event_id`로 중복을 흡수한다(Consumer Inbox / ProcessedEvent) | distributed §4.2·§6 |
| I-4 | 전역 순서는 보장하지 않는다. 같은 집합체(aggregate) 안의 순서는 `aggregate_version`으로 소비자가 판정한다. 파티션 키는 힌트다. 이벤트 유형별 적용 규칙(§6)을 따른다 | 신규 계약 |
| I-5 | **Outbox 기록이 정본**이다. 깨우기 신호(Streams 레코드, 큐 메시지)가 사라져도 정기 복구 경로가 미발행 기록을 찾아야 한다 | ADR-0027 §4.3 |
| I-6 | 임대(lease)와 세대(fence)로 한 건을 한 릴레이만 발행한다. 낡은 임대의 완료·실패 기록은 버린다 | 공통 모듈 README "상태와 전이" |
| I-7 | 재시도는 상한이 있다. 상한을 넘으면 DEAD다. DEAD 재처리는 운영자가 명시 호출할 때만 한다 | 공통 모듈 README "상태와 전이" |
| I-8 | 보존 정리(TTL 또는 삭제)는 **발행 확정과 같은 조건부 갱신 안에서만** 건다. 미발행·DEAD 기록에는 TTL을 걸지 않는다. TTL로 지운 기록은 재생할 수 없다. TTL 삭제는 지연될 수 있으므로 TTL로 발행 여부를 판단하지 않는다 | ADR-0027 §4.6, 상세 설계 §4.7 E-1 |
| I-9 | 독성 이벤트(영구 실패, 깨진 기록)는 다른 건을 막지 않게 격리하고 관측 가능하게 한다. 자동 복구는 하지 않는다 | 공통 모듈 README "격리 판정 순서" |
| I-10 | 상시 서버를 요구하지 않는다. 릴레이는 주기 실행 또는 깨우기 신호로 돌 수 있다. 어떤 실행 방식이 ADR-0023 §8을 적용받는지는 Owner Gate에서 정한다 | ADR-0027 §4.4, ADR-0026 |
| I-11 | 결과 불명(발행 후 완료 기록 실패, 응답 없음)은 Outbox 재발행으로 **소비자 입력을 다시 전달**할 수 있다. 재발행은 외부 발송 재시도가 아니다. 외부 발송(이메일·Web Push)의 재시도는 허용하지 않는다. 외부 발송은 ADR-0027 §7과 DEC-199를 따른다. 일반 이메일·Web Push의 unknown_outcome은 자동 재발송하지 않는다 | ADR-0027 §7, DEC-199(2026-12-23 Owner 승인) |
| I-12 | 재발행 기한. 소비자가 한 `event_id`의 ProcessedEvent를 최초로 기록한 시각을 T0, 보존 기간을 D라 한다. D는 T0부터 잰다. 한 `event_id`의 첫 발행 시도 시각을 P, 재발행(자동 재시도, 정기 복구, DEAD 재처리, DLQ redrive 포함)의 마지막 큐 진입 시각을 R, 재발행 메시지가 큐와 DLQ에 살아 있을 수 있는 최대 시간을 Q라 한다. 안전 조건은 **R + Q ≤ P + D**다. 증명: 첫 소비는 P보다 빠를 수 없으므로 T0 ≥ P이고, 따라서 T0 + D ≥ P + D ≥ R + Q다. 조건이 맞으면 어떤 재전달이 와도 소비자 기록이 아직 남아 있다. 재발행 허용 기한은 **P + D − Q − 여유**다. 여유 2일은 시계 차이와 처리 지연용이다. 재소비 때 T0와 만료 시각을 뒤로 미루거나 앞당기지 않는다. P는 시도 횟수가 0에서 1이 되는 첫 임대 커밋 시각으로 Outbox 기록에 남긴다(이후 임대에서는 쓰지 않는다). 발행 직전 시각보다 이르므로 보수적이다. 시도 횟수 0인 건은 첫 발행이므로 기한이 없다. 시도 횟수가 1 이상인데 P가 없거나 읽을 수 없으면 자동 재발행하지 않고 DEAD(사유: 첫 시도 시각 없음)로 옮긴다. 나중에 채워진 P가 기한을 뒤로 미루는 일을 막기 위해서다. 기한을 넘긴 건은 이벤트 유형별 2차 멱등 키 근거가 있을 때만 재처리하고, 나머지는 사람이 정본을 확인한다. 추천 값(§10 결정 8·9. 2026-12-26 DEC-212로 결정, 발효 전): D = 30일, Q = 14일(§7.3), 여유 2일 → 허용 기한 P + 14일 | 상세 설계 §6.3과 §11.1에 30일과 이 산식을 반영했다(2026-12-28 검수 PR, §11) |

## 4. 저장소별 물리 구현

| 항목 | RDB (Aurora PostgreSQL 전환기 경로) | DynamoDB (주력 서버리스 경로) |
|---|---|---|
| 기록 | 업무 테이블과 Outbox 테이블을 같은 DB 트랜잭션에 쓴다 | `TransactWriteItems`로 업무 Item과 Outbox Item을 함께 쓴다. 한 호출은 최대 100개 항목, 총 4 MB까지다(AWS 공식 문서 확인, §7.3) |
| 정본 | Outbox 테이블 행 | Outbox Item(`pk = OUTBOX#<event_id>`, `sk = META`) |
| 깨우기 신호 | 없음(폴링). DB 알림 기능은 이 문서가 채택하지 않는다 | DynamoDB Streams 신규 기록 필터. 레코드 보존 24시간(AWS 공식 문서 확인). 빠른 경로이며 정본이 아니다 |
| 정기 복구 | **새로 구현이 필요하다**. 지시 원문의 "기존 폴링 릴레이 재사용"은 코드로 확인되지 않았다(§7.2). 공통 계약(`OutboxRelayPort`)을 구현하는 RDB 어댑터로 만든다 | GSI 샤드 색인을 정기 보정으로 훑는다(공통 모듈 `claimBatch`, 구현 있음) |
| 임대·세대 | 행 잠금 또는 조건부 갱신 + fence 열(새로 설계) | 항목별 조건부 갱신 + `fence` 속성(구현 있음) |
| 첫 발행 시도 시각 P | 시도 횟수가 0에서 1이 되는 임대 커밋 때 `first_attempt_at`을 한 번만 쓴다(새로 설계, 현재 없음) | 같은 조건부 갱신에서 쓴다. 이미 있으면 덮어쓰지 않는다. 시도 1회 이상인데 값이 없는 옛 항목은 채우지 않고 DEAD로 옮긴다. DEAD 재처리와 재발행도 이 값을 바꾸지 않는다 |
| 보존 정리 | 발행 확정 행만 배치로 삭제한다. 발행 확정 갱신과 같은 트랜잭션에서 보존 만료 시각을 쓴다 | 발행 확정 갱신과 같은 조건부 쓰기에서 TTL 속성(숫자 epoch 초)을 쓴다. 미발행·DEAD에는 쓰지 않는다(현재 코드는 TTL을 쓰지 않는다, §7.2) |
| 전송 큐 | 해당 없음(릴레이가 전송 수단을 호출) | SQS Standard 수신 큐와 DLQ를 환경별로 둔다. 수신 보존 4일, DLQ 보존 14일(상세 설계 §11.1, ADR-0023 §5 DLQ 절 준용). AWS 문서 확인: 표준 큐의 만료는 원래 enqueue 시각 기준이고 DLQ로 옮겨도 시각이 바뀌지 않는다. redrive는 보존 기간을 다시 시작한다(§7.3). 따라서 큐 안 최대 생존 시간은 재발행 시각 R 이후 14일이다 |
| 한계 | 정리 작업과 릴레이를 돌릴 실행 주기가 필요하다. 실행 방식은 Owner Gate(§10 결정 4) | Streams 보존 24시간이므로 신호만으로 미발행을 찾을 수 없다. 정기 보정이 필수다 |

## 5. Streams 빠른 경로와 기존 임대 실행기의 관계

- 기본 검토안: Streams 레코드는 "이 `event_id`를 지금 보라"는 신호다. 신호를 받은 실행기는 임대 실행기(`OutboxRelayRunner`)를 호출해 정본 기록을 임대하고 발행한다. 신호 내용을 발행 근거로 쓰지 않는다.
- 정기 복구(보정)는 필수다. Streams 보존 24시간을 넘기거나, 신호가 유실되거나, 실행기가 죽은 경우 미발행 기록은 보정으로만 찾는다.
- 보정 주기는 Streams 보존(24시간)보다 충분히 짧아야 한다. 현재 설계 제안값은 10분이다(ADR-0027 §4.1). 측정 전 값이다.
- Streams 실패 설정(재시도 3회, 레코드 최대 나이 3600초, 병렬도 1)은 신호 전달 실패를 흡수하지 못한다. 발행 실패는 항목의 RETRY_WAIT·DEAD에 남기고, Streams 쪽 실패 목적지를 정본처럼 쓰지 않는다.
- 숨은 비용: Streams 경로를 추가하면 실행 주체가 둘(신호 실행, 보정 실행)이 된다. 같은 기록을 두 번 집을 수 있으므로 임대가 막아야 한다(I-6).
- 버리는 것: Streams 단독 전달(내구성을 Streams에 맡기는 안). 24시간 넘는 미발행 건을 잃는다.

## 6. 실패 상황별 처리

| 상황 | 처리 | 불변식 |
|---|---|---|
| 24시간 초과(Streams 보존 만료) | 신호 없이 보정이 기록을 찾는다. 보정 주기가 24시간보다 짧아야 한다 | I-5 |
| 중복 발행(발행 뒤 완료 기록 실패, 임대 만료 뒤 낡은 릴레이) | 재발행. 소비자가 `event_id`로 흡수한다. 완료 기록 실패는 별도 집계한다 | I-3, I-6 |
| 결과 불명(응답 없는 발행 또는 기록) | 임대 1회를 소모한 것으로 본다. Outbox 재발행은 소비자 입력의 재전달일 뿐이다. **외부 발송(이메일·Web Push) 재시도는 하지 않는다.** 외부 발송 결과 불명은 ADR-0027 §7과 DEC-199를 따른다. 일반 이메일·Web Push의 unknown_outcome은 자동 재발송하지 않고 Inbox 보완 정책으로 처리한다 | I-11 |
| 순서 역전 (상태 전체 이벤트) | 소비자는 `aggregate_version`이 현재 반영 버전보다 **높을 때만 적용**한다. 같거나 낮으면 버린다. 앞 버전이 없어도 최신 전체 상태가 정합을 맞추므로 대기하지 않는다. 늦게 살아난 옛 버전은 적용되지 않는다 | I-4 |
| 순서 역전 (변화분 이벤트) | 앞 버전이 없으면 **보류**한다. 보류 상한(건수·시간)은 호출자가 정하며, 도달하면 알람을 낸다. 건너뛰지 않는다. 보류 건은 격리 후 사람 확인 또는 정본 API 재조회로 전체 상태를 다시 읽어 적용한다. 이미 반영된 버전 이하의 옛 변화분은 적용하지 않고 버린다 | I-4, I-9 |
| 앞 버전이 DEAD인 경우 | 뒤 버전은 보류 상한까지만 기다린다. 상한 뒤에는 변화분이면 격리와 사람 확인, 상태 전체 이벤트면 최신 버전을 적용한다. 앞 버전 DEAD 건은 운영자가 재처리 또는 폐기를 건별로 기록한다 | I-7, I-9 |
| 독성 이벤트(계속 실패하는 건) | 재시도 상한 후 DEAD. 다른 건은 계속 나간다. 막힌 항목으로 조회 한도가 찬 실행은 `stalled`로 알린다 | I-7, I-9 |
| 부분 실패(묶음 중 일부만 성공) | 건별 결과를 건별로 기록한다. 성공한 건은 되돌리지 않는다 | I-6 |
| 실행 기한 초과 | 새 임대를 멈추고 다음 실행이 잇는다. 임대 여유가 임대 시간보다 짧아야 한다 | I-6 |
| 깨우기 신호 중복 | 임대가 한 건만 집는다. 중복 신호는 무시된다 | I-6 |
| 허용 기한 밖 재발행(DEAD 재처리, 복구, redrive) | I-12의 허용 기한(P + 14일, 추천)을 넘기면 자동 재발행하지 않는다. 2차 멱등 키 근거가 있는 유형만 재처리하고 나머지는 사람이 정본을 확인한다. 시도 횟수 0인 건은 기한이 없다. 시도 횟수 1 이상인데 P가 없거나 읽을 수 없으면 DEAD(사유: 첫 시도 시각 없음)로 옮겨 자동 재발행하지 않는다. 2026-12-28 구체화: P가 없거나 P + 14일을 넘긴 DEAD는 `requeueDead`가 거부한다(상세 설계 E-5. 사실 기준이며 사유 값은 표시용. PostgreSQL에도 같은 규칙). 현재 모듈 `requeueDead`는 `attempt`를 0으로 되돌리므로 거부가 없으면 P가 다시 채워진다. DEAD 항목에는 TTL이 없어 기간이 무한할 수 있으므로 이 규칙이 필요하다 | I-12 |

## 7. 코드와 정본의 차이, 외부 확인(조사 결과)

조사 대상: `platform-services` origin/dev `3e1aaecbad9db962e7a5d8ad70a3863c17be3de8`(이 문서 작성 시점, 설계 문서가 인용한 `537dca2`보다 뒤다). `carelog-be` origin/dev `b7ccf40a93d6f6300e313de6e68aec5276739d54`. `finance-harness-be` origin/dev `707b8de75a8bde50d1f70cb7a3f133ab1974bc96`.

### 7.1 이미 만족하는 것

| 불변식 | 근거(파일:줄 또는 README 절 이름, platform-services origin/dev) |
|---|---|
| I-1 기록 원자성(DynamoDB) | `platform-core/foundation-outbox/src/main/java/com/ranikunlabs/platform/foundation/outbox/dynamodb/DynamoOutboxAdapter.java:213-219` `stage`가 업무 Put과 같은 `TransactWriteItems` 목록에 넣는다 |
| I-2 식별자 고정과 충돌 판정 | `OutboxEvent.java:25` `ID_PATTERN`. `DynamoOutboxAdapter.java:221-237` `appendIdempotent`(같은 내용이면 `ALREADY_PRESENT_SAME_CONTENT`, 다르면 `CONFLICT_DIFFERENT_CONTENT`) |
| I-6 임대·세대 | README "상태와 전이"·"보장"(낡은 임대의 완료·실패는 fence 불일치로 버린다). `OutboxRelayRunner.java:145-187` 건마다 임대 |
| I-7 상한과 DEAD | README "상태와 전이": 시도 한도 후 DEAD, DEAD는 `requeueDead`로만 재처리 |
| I-9 격리(claim 경로) | `DynamoOutboxAdapter.java:77-84` `QUARANTINE_PARTITION`과 판정 속성. README "격리 판정 순서"(정상 건 격리 방지) |
| 관측 | `OutboxRelayRunner.java:84-86` `RunSummary.stalled()`. `DynamoOutboxAdapter.java:95-120` `OutboxObserver` |
| 조회 상한 | `DynamoOutboxAdapter.java:197-202` 상한이 샤드 수 + 1 이상 |

I-12는 현재 코드가 만족하지 않는다. 첫 발행 시도 시각 P가 Outbox 기록에 없고, 소비자 보존 기간 D를 정하는 코드도 모듈 밖에 없다(§7.2).

### 7.2 부족한 것(정본 요구와 차이)

| 요구 | 현재 상태 | 근거 |
|---|---|---|
| RDB 릴레이 | **없다. 새 구현이 필요하다.** `OutboxRelayPort` 구현은 InMemory와 DynamoDB뿐이다. 지시 원문의 "기존 폴링 릴레이 재사용"은 코드로 확인되지 않았다 | `foundation-outbox`의 구현 목록. carelog-be·finance-harness-be origin/dev에 Outbox 코드가 없다(carelog는 docs 문서에만, finance는 README에만 언급) |
| Streams 빠른 경로 | 없다. 설계(ADR-0027 §4.1)에만 있다 | `platform-core/foundation-outbox/**`와 `foundation-dynamo/**`에 Streams 사용 코드가 없다. README "열린 질문"의 샤드 수 항목이 설계 미결로만 적었다 |
| 발행 확정분 TTL | 없다. 발행 완료 때 `due_at`·`gsi_pk`·`gsi_sk`를 지우고 `published_at`(문자열)만 쓴다. TTL 속성은 없다 | `DynamoOutboxAdapter.java:416-424`(`markPublished`). README "열린 질문"(상세 설계 §4.7 E-1과 같은 문제) |
| 재발행 기한 판정 근거 | 없다. 첫 발행 시도 시각 P가 Outbox 기록에 없어 R + Q ≤ P + D를 판정할 수 없다. 기존 `attempt`는 횟수일 뿐 시각이 아니다. 시도 횟수 1 이상인데 P가 없거나 읽을 수 없으면 DEAD(사유: 첫 시도 시각 없음)로 옮긴다(§6) | `DynamoOutboxAdapter.java:416-424`와 임대 쓰기(README "상태와 전이"의 attempt 정의) |
| 집합체 순서 | 없다. `OutboxEvent`에 `aggregate_version`이 없다. 순서는 힌트뿐이다 | `OutboxEvent.java:22`. README "보장하지 않는 것"(전역 순서) |
| 소비자 멱등성·ProcessedEvent 보존 | 모듈 밖 책임이다. 모듈은 소비자에게 요구만 적는다. Notification 소비자 코드는 platform-services에 없다 | README "보장하지 않는 것"·"보장" |
| DEAD 보존과 재처리 기간 | 보존 기간과 정리 절차가 미정이다 | README "열린 질문"(DEAD 건의 보존 기간과 재처리 절차) |

### 7.3 외부 확인(AWS 공식 문서)

- DynamoDB Streams 보존 24시간 확인: `https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html`. 문서에 "stores this information in a log for up to 24 hours"와 "removed automatically after 24 hours"가 있다.
- TransactWriteItems 항목 수 100개, 총 요청 4 MB 확인: `https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_TransactWriteItems.html`. 문서에 "Maximum number of 100 items"와 "exceed 4 MB"가 있다. 4 MB는 요청 자체에 적용된다.
- SQS 표준 큐의 DLQ 보존 기준(확인): `https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html`. 표준 큐의 만료는 항상 원래 enqueue 시각 기준이다. DLQ로 옮겨도 enqueue 시각은 바뀌지 않는다. 예: 원래 큐에서 1일, DLQ 보존 4일이면 DLQ에서 3일 뒤 삭제된다. 따라서 메시지 하나의 전체 생존 시간은 DLQ 보존 기간을 넘지 않는다. 수신 큐 보존 4일을 더하지 않는다. FIFO는 이동 때 시각이 재설정되지만 이 문서는 표준 큐만 쓴다.
- SQS redrive 보존 재설정(확인): `https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-dead-letter-queue-redrive.html`. redrive 작업은 보존 기간을 재설정하고, 재전달되는 메시지는 새 메시지로 본다. 따라서 redrive를 재발행 R로 보고 같은 식(R + 14 ≤ P + D)을 적용한다. 별도 창을 더하지 않는다.
- 위 두 URL은 각각 한 번씩 확인했다. 실패하지 않았다.
- 산식 결과(추천 값): Q = 14일(DLQ 보존), D = 30일, 여유 2일 → 재발행 허용 기한 = P + 30 − 14 − 2 = P + 14일.

### 7.4 확인하지 못한 것(UNKNOWN)

- 상세 설계 §6.3의 ProcessedEvent 값은 산식이 맞지 않고 DEAD 재처리를 포함하지 않는다(§11). 2026-12-28 검수 PR에서 상세 설계 §6.3·§11.1에 반영했다.
- TTL 삭제 지연 폭: AWS 수치를 확인하지 않았다(UNKNOWN). 설계 문서의 "지연될 수 있다" 서술만 따른다.
- 서버리스 실행 비용: 단가 UNKNOWN.
- RDB 폴링 실행을 Lambda로 둘지 Worker로 둘지: 결정하지 않았다(UNKNOWN, Owner 결정 4).
- 실제 Streams·GSI 부하: 측정하지 않았다(NOT_RUN).
- carelog-be·finance-harness-be 운영 DB 스키마: 코드와 문서만 확인했다(UNKNOWN).

## 8. 저장소 전환(Migration Toolkit) 계약

전환은 저장소를 바꾸는 작업이다. 구체 절차는 Runbook으로 둔다. 이 절은 완료 조건과 롤백 기준만 정한다.

1. **event_id 유지**: 전환 중에도 `event_id`는 생성 때 값 그대로 옮긴다. 내용 지문, `first_attempt_at`(P), 시도 횟수도 옛 값 그대로 옮긴다. 전환을 이유로 새 `event_id`를 만들지 않고, P와 시도 횟수를 새 저장소에서 다시 쓰지 않는다(I-2, I-12).
2. **쓰기 중지 창**: 업무 쓰기를 막는 시간 구간이다. 창 시작·끝 시각, 막히는 쓰기 API 목록, 사용자가 보는 응답(재시도 안내)을 Runbook에 적는다. 창 길이는 측정 전 UNKNOWN이다.
3. **완료 조건(모두 충족해야 새 쓰기를 연다)**:
   - 옛 저장소 미발행 수 = 0
   - 유효 임대 수 = 0. 확인 시각이 최대 임대 시간 이전이면 최대 임대 시간이 지난 뒤 다시 센다. 임대를 세기 전에 옛 릴레이가 새 임대를 받지 못하게 멈춘다(claim 중지 설정을 먼저 적용하고, 진행 중인 임대가 만료될 때까지 기다린다)
   - DEAD 목록 처리 결정 완료. 건별로 재처리·보류·폐기 중 하나를 기록한다. 재처리는 I-12 조건을 따른다
   - P와 시도 횟수 보존 확인: 옮긴 건마다 옛 `first_attempt_at`과 시도 횟수가 새 저장소 값과 같은지 전수 또는 정해진 표본으로 대조한다. 어긋나면 완료가 아니다
4. **롤백 절차**:
   - 새 쓰기 시작 전: 창을 닫고 쓰기를 옛 저장소로 되돌린다. 옛 저장소 상태는 그대로다.
   - 새 쓰기 시작 후: 옛 저장소로 되돌리지 않는다. 역방향 복제는 중복 기록과 Dual Write 위반(I-1)을 만들므로 금지한다. 새 저장소 쪽 발행 장애는 전진 복구로 처리한다. 이 상태에서 할 수 있는 일은 전진 복구뿐이다(§9 위험).
5. **새 저장소에서 생긴 미발행분**: 새 저장소의 릴레이가 같은 규칙(§3, §6)으로 집는다. 옛 저장소에서 옮긴 `event_id`와 겹치면 내용 지문 비교로 충돌을 거부한다.
6. **dual-run은 추천하지 않는다**: 같은 업무 변경이 두 곳에 기록되면 Dual Write 금지(I-1)와 충돌한다.
7. **전환 뒤 검증**: 옛 저장소 미발행 0, DEAD 처리 기록 완료, 소비자 중복 흡수 확인.

## 9. 비용과 단점

- 두 물리 구현을 유지한다. 계약 시험(TCK)을 공유하더라도 저장소별 시험 비용이 든다.
- RDB 릴레이는 새로 만들어야 한다. 구현·시험 비용이 든다.
- Streams 경로를 추가하면 실행 주체와 로그가 늘고 장애 원인이 나뉜다.
- 정기 보정 주기가 지연 상한을 정한다. 주기를 짧게 하면 읽기 비용이 늘고, 길게 하면 알림이 늦는다.
- 발행 확정 기록의 보존 기간은 감사·재현 요구와 I-12에 따라 달라진다. 짧으면 재생이 줄고, 길면 저장 비용이 늘며 ProcessedEvent 보존도 함께 늘려야 한다.
- 상시 실행을 금지하면 실행 간격만큼 지연이 생긴다. 이 지연은 측정하지 않았다(NOT_RUN).
- 새 쓰기 시작 뒤에는 전진 복구만 가능하다. 새 저장소에서 발행이 실패해도 옛 저장소로 되돌리면 그 사이 쓴 업무 변경이 옛 저장소에 없어 유실 또는 중복이 생긴다. 그래서 전환 전 검증(§8.3, §8.7)과 전환 창 길이 승인이 중요하다(N-3).
- 소비자 보존 기간 D를 늘리면 ProcessedEvent 저장 비용이 늘고, 재발행 허용 기한(P + D − Q − 여유)도 함께 길어진다.

## 10. 추천 1개와 Owner가 정할 것

추천: 이 문서의 공통 불변식(§3)을 저장소 중립 계약으로 채택하고, 물리 구현은 저장소별로 나눈다. 깨우기 신호(Streams)는 선택 사항으로 두고, 정기 복구 경로를 필수로 둔다. 이유: 정본을 한 곳(Outbox 기록)에 두어야 Streams 보존 만료나 신호 유실이 데이터 유실로 이어지지 않는다. 버리는 것: Streams 단독 전달, 외부 발송의 자동 재시도, 이중 기록 전환.

Owner가 정할 것(결정 목록):

1. Streams 빠른 경로를 Notification에만 쓸지, 다른 DynamoDB Producer에도 열지(추천: Notification에만, 측정 뒤 확장)
2. 정기 보정 주기(제안 10분, Streams 보존 24시간보다 짧아야 함)
3. 발행 확정 기록의 보존 기간(제안 7일, ADR-0027 §4.6). 이 값은 발행 확정 행의 재생 가능 기간만 정한다. I-12의 D와는 별개다. 재생 필요가 생기면 §8 전환과 DEAD 재처리의 기간 판정에 먼저 넣는다
4. RDB 릴레이 실행 방식(Lambda 주기 실행 또는 Worker + JPA, ADR-0023 §8 적용 여부)
5. 집합체 순서 정책: 이벤트 유형마다 상태 전체형인지 변화분형인지 분류하고, 변화분형의 보류 상한(건수·시간)을 정할 것
6. 앞 버전 DEAD 때 상태 전체형 이벤트를 최신 버전으로 적용할지, 변화분형 이벤트의 정본 재조회 경로를 둘지
7. 저장소 전환의 쓰기 중지 창 길이와 업무 영향 승인, 완료 조건(§8.3) 승인
8. DEAD 재처리 허용 기한(추천: P + 14일. I-12의 산식, D = 30일 잠정, Q = 14일, 여유 2일)과 기한 밖 건의 처리(2차 멱등 키 근거가 있는 유형만 재처리, 나머지는 사람 확인. 시도 1회 이상인데 P가 없는 건은 DEAD(사유: 첫 시도 시각 없음)로 옮겨 자동 재처리하지 않는다. 2026-12-28 구체화: P가 없거나 P + 14일을 넘긴 DEAD는 사유 값과 무관하게 `requeueDead`가 거부한다), 건별 폐기 승인 절차
   - 2026-12-26 Owner 결정(N3, DEC-212, 추천안 A로 해석): 허용 기한 P + 14일과 기한 밖 자동 재발행 금지를 승인한다. 2차 멱등 키를 둘 유형 목록과 건별 폐기 승인 절차는 아직 정하지 않았다
9. 소비자 중복 기록 보존 기간 D를 30일로 할지(추천: 30일, 상세 설계 §6.3에 30일로 반영했다), 유형별 2차 멱등 키를 둘지. 추천: D = 30일로 두고, 허용 기한 밖 재처리가 필요한 유형만 2차 키를 요구한다
   - 2026-12-26 Owner 결정(N3, DEC-212, 추천안 A로 해석): D = 30일(T0 기준)을 승인한다. 시도 1회 이상인데 P를 모르면 자동 재발행하지 않고 사람이 확인한다. 외부 메일·푸시 unknown_outcome 자동 재발송 금지는 그대로다(DEC-199). 이 승인은 발효가 아니며, 유형별 2차 멱등 키 여부는 정하지 않았다
10. ADR-0023 §8 Notification 한정 예외(ADR-0027 §4.4)를 일반 규칙으로 넓힐지. 추천: 일반화하지 않는다. ADR-0030은 proposed로 유지한다

## 11. ADR-0023 §8·ADR-0027과의 관계

- ADR-0023 §8은 내부 Job의 기본 방식으로 Worker + JPA를 둔다. 이 문서는 ADR-0023 본문을 바꾸지 않는다.
- ADR-0027 §4.4는 알림 파이프라인에 한정한 명시 예외를 두며, 2026-12-24 Owner가 승인했다(DEC-208). 이 문서는 그 예외를 일반화하지 않는다. 일반화는 §10의 결정 10이다.
- ADR-0027의 Notification 설계(Streams 빠른 경로 + 10분 보정, 발행 확정 7일)는 이 문서의 불변식에 맞는다.
- ADR-0027 §7과 DEC-199: 외부 발송의 unknown_outcome 자동 재발송 금지는 이 문서의 I-11과 §6에서 그대로 따른다.
- 반영 완료(2026-12-28 검수 PR): 상세 설계 §6.3과 §11.1의 ProcessedEvent 값을 I-12 산식(D = 30일, Q = 14일, 여유 2일)으로 맞췄다. 이전 값(16일)은 큐 안 재전달만 다루고 DEAD 재처리를 포함하지 않았다.
- ADR-0029의 "결과를 모르는 실행은 자동 재실행하지 않는다" 원칙은 §6 결과 불명 처리와 같은 방향이다.

## 12. 구현 조각과 시험 목록

구현 조각(이 문서의 발효 뒤에만 시작한다):

1. 계약 문서: Envelope의 `aggregate_version`과 이벤트 유형별 상태 전체형·변화분형 분류, 소비자 중복 흡수 규칙을 `event-envelope-contract.md`에 추가하는 개정(별도 PR)
2. RDB 릴레이 어댑터: `OutboxRelayPort`를 구현하는 새 코드(별도 Gate, 저장소별 Owner 승인)
3. 공통 TCK 보강: TTL 속성은 발행 확정과 같은 조건부 쓰기에서만 생기는지, 집합체 순서 판정(상태 전체형·변화분형)
4. Streams 깨우기 어댑터: 신호만 받아 실행기를 호출하는 얇은 진입점(Notification에 한정)
5. 정리 작업: 보존 기간이 지난 발행 확정 행·항목 정리
6. 전환 Runbook: §8의 완료 조건, 롤백, 창 정의 검증 체크리스트

시험 목록(모두 NOT_RUN, 구현 전):

- 같은 `event_id` 재기록의 내용 비교(충돌 거부)
- 기록과 업무 변경의 원자성 실패 주입(업무만 남는 경우가 없는지)
- Streams 신호 없이 보정만으로 미발행 건이 발행되는지(24시간 초과 시뮬레이션)
- 중복 신호와 임대 경쟁(한 건 한 릴레이)
- 발행 후 완료 기록 실패 → 재발행 → 소비자 중복 흡수
- 외부 발송 결과 불명 시 재발행이 외부 발송을 다시 호출하지 않는지
- 순서 역전: 상태 전체형의 옛 버전 무시, 변화분형의 보류와 상한 알람, 건너뛰지 않는지
- 앞 버전 DEAD에서 뒤 버전 보류 상한 뒤 처리
- 독성 이벤트 격리 뒤 다른 건 계속 발행, `stalled` 신호
- 발행 확정분에만 TTL 속성이 같은 조건부 쓰기에서 생기고 미발행·DEAD에는 없는지
- 재발행 허용 기한(P + 14일) 밖 DEAD 재처리가 금지되거나 2차 키를 요구하는지. 시도 1회 이상인데 P가 없는 건이 DEAD(첫 시도 시각 없음)로 옮겨져 자동 재발행되지 않는지
- 전환: 완료 조건 미충족 시 새 쓰기가 열리지 않는지, 새 쓰기 시작 전 롤백
- Notification을 실제 소비자로 한 종단 시험(발송 전 중복 차단, 예약 취소 반영)

## 13. 열린 설계 항목

- UNKNOWN: TTL 삭제 지연의 수치(AWS 재확인 안 함)
- UNKNOWN: redrive 이후 메시지 시각의 세부 동작은 redrive 문서의 보존 재설정 문구로만 확인했다. 실제 큐 시험은 하지 않았다(NOT_RUN)
- UNKNOWN: 실제 부하와 보정 조회 비용(측정 없음, NOT_RUN)
- UNKNOWN: RDB 실행 주체와 비용(결정 4)
- UNKNOWN: 쓰기 중지 창의 실제 길이(측정 없음)
- 확인하지 않은 것: carelog-be·finance-harness-be의 실제 운영 DB 스키마(코드와 문서만 확인했다)
- 이 문서는 Owner 결정이 아니다. 발효 전에 §10 결정 목록을 처리한다.
