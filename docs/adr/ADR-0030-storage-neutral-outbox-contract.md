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

- 결정(제안): Outbox의 **이벤트 계약과 전달 안전 불변식**은 저장소와 무관하게 하나로 정한다. **물리 구현**(RDB 테이블·Polling Relay, DynamoDB 항목·Streams·GSI 색인)은 저장소별로 분리한다.
- 추천 1개: 정본은 언제나 **Outbox 기록**이다. DynamoDB Streams는 빠른 전달을 위한 **깨우기 신호**로만 쓴다. 누락분은 **주기적 복구 경로**(RDB는 기존 폴링, DynamoDB는 GSI 보정)가 처리한다. 그 경로가 없으면 Streams 경로를 켜지 않는다.
- 이 문서가 하지 않는 것: 일반 Outbox 강제 적용, 상시 Worker 강제, Exactly-once 가정, Streams 단독 내구성, 새 공통 모듈 신설.

## 2. Context

### 2.1 문제

- 업무 상태 변경과 "이벤트를 발행해야 한다"는 기록을 같은 로컬 트랜잭션에 남겨야 이벤트가 유실되지 않는다(정본 `distributed-consistency-policy.md` §5).
- 저장소가 RDB(Carelog·Finance의 전환기 Aurora 경로)와 DynamoDB(Notification, 서버리스 주력 경로)로 갈라지면, 저장소마다 전달 규칙이 달라질 위험이 있다.
- 현재 DynamoDB 쪽에는 공통 모듈 `foundation-outbox`가 있지만, RDB 쪽에는 같은 계약의 구현이 없다. Streams 빠른 경로는 설계(ADR-0027 §4.2)에만 있고 코드가 없다.

### 2.2 현재 정본이 허용하는 범위

- ADR-0015 §7.6과 `event-envelope-contract.md`: Transactional Outbox를 모든 이벤트에 강제하지 않는다. Envelope를 Outbox 커밋 전에 만든다. 발행 뒤 기록 전 장애 때는 같은 `event_id`로 재발행한다.
- ADR-0023 §8: 내부 Job은 Spring Boot Application Worker + JPA로 실행한다. Notification 파이프라인에는 ADR-0027 §4.4가 명시 예외를 둔다(Owner 확인 대기).
- ADR-0029: 결과를 모르는 실행을 자동으로 다시 실행하지 않는다는 원칙을 Shared AI 실행 상태에 둔다. 이 원칙은 Outbox 재발행의 중복 판정 기준과 같은 방향이다.
- `distributed-consistency-policy.md` §5.0: DynamoDB Producer Outbox는 알림 Producer에 한정한다. 전역 채택은 결정하지 않았다.

### 2.3 공백

- 저장소 중립 계약(이벤트 식별, 순서, 결과 불명, 보존)이 한 문서에 없다.
- RDB 폴링 릴레이는 실제 코드가 없다(§7 조사 결과).
- 저장소 전환(Migration Toolkit) 때 미발행 이벤트의 유실·중복을 막는 계약이 없다.

## 3. 공통 계약과 불변식

모든 저장소 구현이 지켜야 하는 불변식이다. 구현 방식은 여기서 정하지 않는다.

| ID | 불변식 | 근거 |
|---|---|---|
| I-1 | 업무 상태 변경과 Outbox 기록은 **같은 로컬 트랜잭션**에서 쓴다. 업무 저장소와 Outbox 저장소를 나누는 Dual Write를 금지한다 | distributed §5, ADR-0027 §3 |
| I-2 | `event_id`는 생성 시 정하고 재발행·재시도·재생에서 바꾸지 않는다. 같은 `event_id`에 다른 내용이 오면 충돌로 거부한다(내용 지문 비교) | envelope §6, OutboxEvent |
| I-3 | 전달은 **최소 한 번**(at-least-once)이다. Exactly-once를 가정하지 않는다. 소비자는 `event_id`로 중복을 흡수한다(Consumer Inbox / ProcessedEvent) | distributed §4.2·§6 |
| I-4 | 전역 순서는 보장하지 않는다. 같은 집합체(aggregate) 안의 순서는 `aggregate_version`으로 소비자가 판정한다. 파티션 키는 힌트다 | 신규 계약 |
| I-5 | **Outbox 기록이 정본**이다. 깨우기 신호(Streams 레코드, 큐 메시지)가 사라져도 정기 복구 경로가 미발행 기록을 찾아야 한다 | ADR-0027 §4.3 |
| I-6 | 임대(lease)와 세대(fence)로 한 건을 한 릴레이만 발행한다. 낡은 임대의 완료·실패 기록은 버린다 | 공통 모듈 README 상태 전이 |
| I-7 | 재시도는 상한이 있다. 상한을 넘으면 DEAD다. DEAD 재처리는 운영자가 명시 호출할 때만 한다 | 공통 모듈 README |
| I-8 | 보존 정리(TTL 또는 삭제)는 **발행이 확정된 기록에만** 건다. 미발행·DEAD 기록에는 TTL을 걸지 않는다. TTL 삭제는 지연될 수 있으므로 TTL로 발행 여부를 판단하지 않는다 | ADR-0027 §4.6 |
| I-9 | 독성 이벤트(영구 실패, 깨진 기록)는 다른 건을 막지 않게 격리하고 관측 가능하게 한다. 자동 복구는 하지 않는다 | 공통 모듈 격리 규칙 |
| I-10 | 상시 서버를 요구하지 않는다. 릴레이는 주기 실행 또는 깨우기 신호로 돌 수 있다. 어떤 실행 방식이 ADR-0023 §8을 적용받는지는 Owner Gate에서 정한다 | ADR-0027 §4.4, ADR-0026 |
| I-11 | 결과 불명(발행 후 완료 기록 실패, 응답 없음)은 재발행하되 소비자 멱등성이 있을 때만 허용한다. 자동 재발행으로 중복 부작용을 만들지 않는다 | ADR-0029 원칙 |

## 4. 저장소별 물리 구현

| 항목 | RDB (Aurora PostgreSQL 전환기 경로) | DynamoDB (주력 서버리스 경로) |
|---|---|---|
| 기록 | 업무 테이블과 Outbox 테이블을 같은 DB 트랜잭션에 쓴다 | `TransactWriteItems`로 업무 Item과 Outbox Item을 함께 쓴다 |
| 정본 | Outbox 테이블 행 | Outbox Item(`pk = OUTBOX#<event_id>`, `sk = META`) |
| 깨우기 신호 | 없음(폴링). 또는 DB 알림 기능은 이 문서가 채택하지 않는다 | DynamoDB Streams 신규 기록 필터. 빠른 경로이며 정본이 아니다 |
| 정기 복구 | 기존 폴링 릴레이를 재사용한다(코드는 없다, §7) | GSI 샤드 색인을 정기 보정으로 훑는다(공통 모듈 `claimBatch`) |
| 임대·세대 | 행 잠금 또는 조건부 갱신 + fence 열 | 항목별 조건부 갱신 + `fence` 속성 |
| 보존 정리 | 발행 확정 행을 배치 삭제(TTL 대신 정리 작업) | 발행 확정 항목에 TTL 속성을 건다. 미발행·DEAD에는 걸지 않는다 |
| 한계 | 정리 작업을 돌릴 실행 주기가 필요하다. 실행 방식은 Owner Gate | Streams 보존 24시간(Owner 제공 입력, AWS 공식 문서 재확인은 NOT_RUN) |

## 5. Streams 빠른 경로와 기존 임대 실행기의 관계

- 기본 검토안: Streams 레코드는 "이 `event_id`를 지금 보라"는 신호다. 신호를 받은 실행기는 기존 임대 실행기(`OutboxRelayRunner`)를 호출해 정본 기록을 임대하고 발행한다. 신호 내용을 발행 근거로 쓰지 않는다.
- 주기적 복구(정기 보정)는 필수다. Streams 보존 24시간을 넘기거나, 신호가 유실되거나, 실행기가 죽은 경우 미발행 기록은 정기 보정으로만 찾는다.
- 보정 주기와 Streams 보존의 관계: 보정 주기는 24시간보다 충분히 짧아야 한다. 현재 설계 제안값은 10분이다(ADR-0027 §4.2). 측정 전 값이다.
- Streams 실패 설정(재시도 3회, 레코드 최대 나이 3600초, 병렬도 1)은 신호 전달 실패를 흡수하지 못한다. 그래서 발행 실패는 항목의 RETRY_WAIT·DEAD에 남기고, Streams 쪽 실패 목적지 큐를 정본처럼 쓰지 않는다.
- 숨은 비용: Streams 경로를 추가하면 실행 주체가 둘(신호 실행, 보정 실행)이 된다. 같은 기록을 두 번 집을 수 있으므로 임대가 항상 막아야 한다(I-6).
- 버리는 것: Streams 단독 전달(내구성을 Streams에 맡기는 안). 24시간 넘는 미발행 건을 잃는다.

## 6. 실패 상황별 처리

| 상황 | 처리 | 불변식 |
|---|---|---|
| 24시간 초과(Streams 보존 만료) | 신호 없이 보정이 기록을 찾는다. 보정 주기가 24시간보다 짧아야 한다 | I-5 |
| 중복 발행(발행 뒤 완료 기록 실패, 임대 만료 뒤 낡은 릴레이) | 재발행. 소비자가 `event_id`로 흡수한다. 완료 기록 실패는 별도 집계한다 | I-3, I-6 |
| 순서 역전(재시도·임대 만료로 나중 버전이 먼저 도착) | 소비자가 `aggregate_version`이 현재보다 낮으면 무시하거나 보류한다. 발행 순서에는 기대하지 않는다 | I-4 |
| 독성 이벤트(계속 실패하는 건) | 재시도 상한 후 DEAD. 다른 건은 계속 나간다. 막힌 항목으로 조회 한도가 찬 실행은 `stalled`로 알린다 | I-7, I-9 |
| 부분 실패(묶음 중 일부만 성공) | 건별 결과를 건별로 기록한다. 성공한 건은 되돌리지 않는다 | I-6 |
| 결과 불명(응답을 못 받은 발행 또는 기록) | 임대 1회를 소모한 것으로 본다. 소비자 멱등성이 있으면 재발행을 허용한다. 소비자 멱등성이 없는 이벤트는 DEAD 재처리 전 확인을 요구한다 | I-11 |
| 실행 기한 초과 | 새 임대를 멈추고 다음 실행이 잇는다. 임대 여유가 임대 시간보다 짧아야 한다 | I-6 |
| 깨우기 신호 중복 | 임대가 한 건만 집는다. 중복 신호는 무시된다 | I-6 |

## 7. 코드와 정본의 차이(조사 결과)

조사 대상: `platform-services` origin/dev `3e1aaecbad9db962e7a5d8ad70a3863c17be3de8`(이 문서 작성 시점, 설계 문서가 인용한 `537dca2`보다 뒤다). `carelog-be` origin/dev `b7ccf40a93d6f6300e313de6e68aec5276739d54`. `finance-harness-be` origin/dev `707b8de75a8bde50d1f70cb7a3f133ab1974bc96`.

### 7.1 이미 만족하는 것

| 불변식 | 근거(파일:줄, platform-services origin/dev) |
|---|---|
| I-1 기록 원자성(DynamoDB) | `platform-core/foundation-outbox/src/main/java/com/ranikunlabs/platform/foundation/outbox/dynamodb/DynamoOutboxAdapter.java:213-219` `stage`가 업무 Put과 함께 넣는 `TransactWriteItems` 항목 목록을 만든다 |
| I-2 식별자 고정과 충돌 판정 | `OutboxEvent.java:25` `ID_PATTERN`. `DynamoOutboxAdapter.java:221-237` `appendIdempotent`가 같은 내용이면 `ALREADY_PRESENT_SAME_CONTENT`, 다르면 `CONFLICT_DIFFERENT_CONTENT` |
| I-6 임대·세대 | README "상태와 전이"·"보장": 낡은 임대의 완료·실패는 fence 불일치로 버린다. `OutboxRelayRunner.java:145-187`은 건마다 임대한다 |
| I-7 상한과 DEAD | README "상태와 전이": 시도 한도 후 DEAD, DEAD는 `requeueDead`로만 재처리 |
| I-9 격리(claim 경로) | `DynamoOutboxAdapter.java:77-84` `QUARANTINE_PARTITION`과 판정 속성 목록. 정상 건 격리 방지는 README "격리 판정 순서" |
| 관측 | `RunSummary.stalled()`(`OutboxRelayRunner.java:84-86`), `OutboxObserver`(`DynamoOutboxAdapter.java:95-120`) |
| 조회 상한 | `DynamoOutboxAdapter.java:197-202` 상한이 샤드 수 + 1 이상이어야 한다 |

### 7.2 부족한 것(정본 요구와 차이)

| 요구 | 현재 상태 | 근거 |
|---|---|---|
| RDB 릴레이 | 없다. `OutboxRelayPort` 구현은 InMemory와 DynamoDB뿐이다 | `foundation-outbox/src/main/java/.../outbox/` 구현 목록. carelog-be·finance-harness-be의 origin/dev에도 Outbox 코드가 없다(문서 언급만 있다) |
| Streams 빠른 경로 | 없다. 설계(ADR-0027 §4.2)에만 있다 | `platform-core/foundation-outbox/**`와 `foundation-dynamo/**`에 Streams 사용 코드가 없다(README 236행은 설계 미결로만 적었다) |
| 발행 확정분 TTL | 없다. 발행 완료 때 `due_at`·`gsi_pk`·`gsi_sk`를 지우고 `published_at`만 쓴다. TTL 속성은 쓰지 않는다 | `DynamoOutboxAdapter.java:416-424`(`markPublished`), README "한계"·"열린 질문"(189·234·235행) |
| 집합체 순서 | 없다. `OutboxEvent`에 `aggregate_version`이 없다. 순서는 힌트뿐이다 | `OutboxEvent.java:22`, README "보장하지 않는 것"(전역 순서) |
| 소비자 멱등성 | 모듈 밖 책임이다. 모듈은 소비자에게 요구만 적는다. Notification 소비자 코드는 platform-services에 없다 | README "보장하지 않는 것"·"보장" |
| 미발행 기록 보존 | 미발행 TTL 없음이 맞다. DEAD 보존 기간과 정리 절차는 미정이다 | README "열린 질문"(234행) |

### 7.3 확인하지 못한 것(UNKNOWN)

- AWS Streams 보존 24시간과 TTL 지연 폭: Owner 입력과 설계 문서를 따랐고 AWS 공식 문서를 이번에 재확인하지 않았다(NOT_RUN).
- `TransactWriteItems` 항목 수와 크기 상한: 재확인하지 않았다(NOT_RUN).
- 서버리스 실행 비용: 단가 UNKNOWN.
- RDB 폴링 실행을 Lambda로 둘지 Worker로 둘지: 결정하지 않았다(UNKNOWN, Owner 결정 4).
- 실제 Streams·GSI 부하: 측정하지 않았다(NOT_RUN).

## 8. 저장소 전환(Migration Toolkit) 시 미발행 이벤트 계약

전환은 저장소를 바꾸는 작업이다. 미발행 이벤트의 유실·중복을 막는 계약을 정한다. 구체 절차는 Runbook으로 둔다.

1. 같은 `event_id`와 내용 지문을 그대로 옮긴다. 전환 중에 `event_id`를 새로 만들지 않는다.
2. 전환 순서: 쓰기 중지(또는 이중 기록 없이 전환 창 열기) → 옛 저장소의 미발행 기록을 **모두 발행 확정**할 때까지 옛 릴레이를 돌린다 → DEAD는 소비자 멱등성을 확인한 뒤에만 재처리 → 새 저장소로 쓰기 전환.
3. 옛 저장소에 미발행 기록이 남은 채 새 저장소 쓰기를 시작하지 않는다. 순서 역전과 중복을 같은 시점에 만들기 때문이다.
4. 전환 뒤 검증: 옛 저장소 미발행 수 0, DEAD 수와 목록 확인, 소비자 중복 흡수 확인.
5. 이중 기록(dual-run) 안은 추천하지 않는다. 같은 업무 변경이 두 곳에 기록되면 Dual Write 금지(I-1)와 충돌한다.

## 9. 비용과 단점

- 두 물리 구현을 유지한다. 계약 시험(TCK)을 공유하더라도 저장소별 시험 비용이 든다.
- Streams 경로를 추가하면 실행 주체와 로그가 늘고 장애 원인이 나뉜다.
- 정기 보정 주기가 지연 상한을 정한다. 주기를 짧게 하면 읽기 비용이 늘고, 길게 하면 알림이 늦는다.
- 발행 확정 기록의 TTL 보존 기간은 감사와 재현 요구에 따라 달라진다. 기간을 짧게 잡으면 장애 분석 자료가 줄어든다.
- 상시 실행을 금지하면 실행 간격만큼 지연이 생긴다. 이 지연은 측정하지 않았다(NOT_RUN).

## 10. 추천 1개와 Owner가 정할 것

추천: 이 문서의 공통 불변식(§3)을 저장소 중립 계약으로 채택하고, 물리 구현은 저장소별로 나눈다. 깨우기 신호(Streams)는 선택 사항으로 두고, 정기 복구 경로를 필수로 둔다. 이유: 정본을 한 곳(Outbox 기록)에 두어야 Streams 보존 만료나 신호 유실이 데이터 유실로 이어지지 않는다. 버리는 것: Streams 단독 전달과 이중 기록 전환.

Owner가 정할 것(결정 목록):

1. Streams 빠른 경로를 Notification에만 쓸지, 다른 DynamoDB Producer에도 열지(추천: Notification에만, 측정 뒤 확장)
2. 정기 보정 주기(제안 10분, 24시간보다 짧아야 함)
3. 발행 확정 기록의 TTL 보존 기간(제안 7일, ADR-0027 §4.6)
4. RDB 릴레이 실행 방식(Lambda 주기 실행 또는 Worker + JPA, ADR-0023 §8 적용 여부)
5. 집합체 순서 정책: 어떤 이벤트 유형에 `aggregate_version`을 강제할지
6. 전환 순서 정책: 쓰기 중지 후 전량 발행 확정 방식을 승인할지
7. DEAD 보존 기간과 재처리 승인 절차
8. ADR-0023 §8 Notification 한정 예외(ADR-0027 §4.4)를 일반 규칙으로 넓힐지. 추천: 넓히지 않고 Owner 확인 대기 상태를 유지한다

## 11. ADR-0023 §8·ADR-0027과의 관계

- ADR-0023 §8은 내부 Job의 기본 방식으로 Worker + JPA를 둔다. 이 문서는 ADR-0023 본문을 바꾸지 않는다.
- ADR-0027 §4.4는 알림 파이프라인에 한정한 명시 예외(Owner 확인 대기)를 둔다. 이 문서는 그 예외를 일반화하지 않는다. 일반화는 §10의 결정 8이다.
- ADR-0027의 Notification 설계(Streams 빠른 경로 + 10분 보정, TTL 7일)는 이 문서의 불변식에 맞는다. 차이는 없다.
- ADR-0029의 "결과를 모르는 실행은 자동 재실행하지 않는다" 원칙은 §6 결과 불명 처리와 같은 방향이다.

## 12. 구현 조각과 시험 목록

구현 조각(이 문서의 발효 뒤에만 시작한다):

1. 계약 문서: Envelope의 `aggregate_version`과 소비자 중복 흡수 규칙을 `event-envelope-contract.md`에 추가하는 개정(별도 PR)
2. 공통 TCK 보강: TTL 속성 쓰기(발행 확정분만), 집합체 순서 판정 시험
3. RDB 어댑터: `OutboxRelayPort` 구현(별도 Gate, 저장소별 Owner 승인)
4. Streams 깨우기 어댑터: 신호만 받아 실행기를 호출하는 얇은 진입점(Notification에 한정)
5. 정리 작업: 발행 확정 행 또는 항목의 보존 기간 경과 정리(TTL 또는 배치 삭제)
6. 전환 Runbook: §8 순서의 검증 체크리스트

시험 목록(모두 NOT_RUN, 구현 전):

- 같은 `event_id` 재기록의 내용 비교(충돌 거부)
- 기록과 업무 변경의 원자성 실패 주입(업무만 남는 경우가 없는지)
- Streams 신호 없이 보정만으로 미발행 건이 발행되는지(24시간 초과 시뮬레이션)
- 중복 신호와 임대 경쟁(한 건 한 릴레이)
- 발행 후 완료 기록 실패 → 재발행 → 소비자 중복 흡수
- 순서 역전: 낮은 `aggregate_version`이 늦게 도착할 때 소비자 판정
- 독성 이벤트 격리 뒤 다른 건 계속 발행, `stalled` 신호
- 전환 중 옛 저장소 미발행 건 전량 발행 확정 뒤에만 새 쓰기 시작
- 발행 확정분에만 TTL 속성이 생기고 미발행·DEAD에는 없는지
- Notification을 실제 소비자로 한 종단 시험(발송 전 중복 차단, 예약 취소 반영)

## 13. 열린 설계 항목

- UNKNOWN: AWS Streams 보존과 TTL 지연의 공식 수치 재확인(NOT_RUN)
- UNKNOWN: 실제 부하와 보정 조회 비용(측정 없음)
- UNKNOWN: RDB 실행 주체와 비용(결정 4)
- 확인하지 않은 것: carelog-be·finance-harness-be의 실제 운영 DB 스키마(코드와 문서만 확인했다)
- 이 문서는 Owner 결정이 아니다. 발효 전에 §10 결정 목록을 처리한다.
