# Distributed Consistency Policy

- Status: Draft
- Scope: Commands, events, retries, and cross-service workflows
- Canonical owner: `harness-foundation-docs`
- Implementation completed: No
- Runtime supported: No
- Product released: No
- Term scope: This document belongs to the Backend Service Foundation (`DEC-059`), covering MSA backend services (e.g. Carelog, Finance Harness backend, Shared Identity). It is separate from the `oh-my-ai` AI harness product family's "Shared Platform" (`DEC-005`).

## 1. Purpose

This document defines consistency and failure-handling rules for the Harness MSA architecture.

It covers:

- local transaction boundaries;
- eventual consistency;
- idempotency;
- transactional outbox;
- consumer inbox or deduplication;
- retries;
- compensation;
- reconciliation;
- dead-letter handling;
- failure isolation.

## 1.1 Current execution policy

[ADR-0023](../../adr/ADR-0023-sqs-messaging-and-environment-isolation.md)은 AWS SQS 전달과
Dev/Production 격리를 다룬다. 서비스 내부 작업, Outbox 발행과 조정 작업은 필요한 경우
상태를 저장하고 제한된 재시도 및 안전한 Claim/Lease를 사용하는 Spring Boot Worker + JPA로
수행한다. FK/Unique/Index와 로컬 트랜잭션은 계속 DB 책임이다. `pg_cron`, PGMQ, 별도
Broker와 별도 Saga 서버는 MVP 기본값이 아니다. 아래 일관성 규칙은 Queue 종류, 재시도
횟수나 배포 인프라를 확정하지 않는다.

예외: ADR-0027이 main에서 발효한 뒤 알림 Producer의 DynamoDB Outbox 발행은 Streams 빠른 경로와 10분 보정을 포함한 Lambda로 수행한다. 이는 ADR-0023 §8의 Worker + JPA 기본 방식에 대한 Shared Notification 한정 예외다(ADR-0027 §4.4, DEC-208, DEC-212 N2). 범위와 조건은 §5.0에 따른다.

## 2. Core model

A database transaction is local to one service.

```text
Identity transaction
!= Finance transaction
!= Carelog transaction
```

The platform does not assume a global ACID transaction across services.

Default model:

```text
Local ACID transaction
+ reliable event publication
+ idempotent consumer
+ eventual consistency
+ reconciliation
```

Distributed two-phase commit is prohibited by default and requires an explicit ADR if ever proposed.

## 3. Consistency classification

Every cross-service workflow must declare one of these models:

| Model | Meaning |
|---|---|
| Immediate local consistency | One service completes within one local transaction |
| Synchronous remote validation | Current request depends on bounded remote response |
| Eventual consistency | State propagates asynchronously |
| Compensating workflow | A later action reverses or neutralizes a prior local success |
| Reconciliation-driven consistency | Periodic comparison repairs drift |

Unstated consistency behavior is not acceptable for production-critical flows.

## 4. Idempotency

Any operation that may be delivered or requested more than once must be idempotent.

This includes:

- externally retried HTTP commands;
- message consumers;
- scheduled reconciliation;
- backfill;
- replay;
- webhook processing;
- migration jobs.

### 4.1 HTTP command

A command may use:

```text
Idempotency-Key
```

The service should persist enough information to distinguish:

- first request;
- duplicate with identical payload;
- duplicate with conflicting payload;
- in-progress request;
- completed request;
- expired key.

Recommended logical fields:

```text
idempotency_key
request_hash
status
response_reference or response_snapshot
created_at
expires_at
```

The concrete schema belongs in the service repository.

### 4.2 Event consumer

A consumer must assume duplicate delivery.

Typical deduplication key:

```text
consumer_name + event_id
```

Domain-level idempotency may also use:

- unique constraint;
- aggregate version;
- natural command identifier;
- upsert with expected state transition.

Deduplication storage and domain mutation should commit atomically where possible.

## 5. Transactional outbox

When loss of an integration event after a local state change would violate a required
business invariant, the domain change and outbox record must be written in the same
local transaction.

```text
BEGIN
  update domain state
  insert outbox event
COMMIT
```

A separate publisher delivers the outbox event.

Requirements:

- deterministic event ID;
- publication status or lease;
- bounded retry;
- duplicate-safe publishing;
- monitoring for stale unpublished records;
- retention policy;
- replay procedure.

Directly publishing to a broker before or after an unrelated database commit is not sufficient for critical state propagation.

### 5.0 DynamoDB Producer Outbox

적용 시점: ADR-0027 발효 기록이 main에 올라가기 전에는 이 절을 적용하지 않는다.

Scope: notification Producers only (ADR-0027, RPL-578). Not a general rule for all DynamoDB Producers; global adoption is not decided here.

- The domain item and the outbox item are written in one `TransactWriteItems` call. The outbox item lives in the Producer's own table (no dual write).
- Recording, lease, retry, and DEAD handling reuse the shared module `foundation-outbox` (RPL-599, merged in platform-services dev `537dca2`).
- DynamoDB Streams wakes the relay as a fast path. A due-index sweep (10 minutes) recovers missed items. A stuck head item can delay other items in the same shard; the relay exposes `stalled()` for this case.
- Retention and replay follow the same requirements listed above (deterministic event ID, lease, bounded retry, monitoring, retention, replay).

### 5.1 Event criticality governance

The publishing service's Domain Owner must classify event criticality before
production adoption.

Each published-event contract must record at least:

```text
affected_business_invariant
criticality
acceptable_loss_window
duplicate_tolerance
retry_policy
replay_policy
reconciliation_policy
classification_owner
approval_reference
```

An unclassified event is treated as critical by default. An event that affects a
security, account-lifecycle, authorization, monetary, or regulatory-retention
invariant requires Architecture or Security Review.

For a non-critical event, the contract must document the acceptable loss boundary and
why recovery is not required. The service repository owns the concrete event
classification and approval evidence. Foundation owns only the classification fields
and the default gate.

Event payloads continue to use the common
[event envelope contract](../../contracts/backend-service-foundation/event-envelope-contract.md);
this policy does not redefine its envelope semantics.

Transactional outbox is not mandatory for every event. A non-critical telemetry or
best-effort notification event may use a simpler publisher when the owning service
documents the acceptable loss, duplicate, and recovery behavior.

## 6. Consumer inbox or processed-event record

A consumer should use an inbox or processed-event mechanism when duplicate side effects are possible.

```text
receive event
→ verify contract
→ check event_id
→ apply local domain change
→ record processed event
→ commit
→ acknowledge
```

The acknowledgement must occur after durable local completion.

## 7. Retry policy

Retry is a recovery mechanism for transient failure, not a substitute for correctness.

Required characteristics:

- bounded attempts;
- exponential backoff;
- jitter;
- retry classification;
- timeout budget;
- observability;
- terminal failure route.

Do not retry permanently invalid messages indefinitely.

## 8. Dead-letter and quarantine

A repeatedly failing event should be quarantined after bounded attempts.

The owning service must define:

- failure reason;
- original event reference;
- retry count;
- last error;
- first and last failure time;
- operator action;
- replay safety;
- data correction path.

A dead-letter queue without an operational runbook is incomplete.

Detailed DLQ infrastructure belongs in the service repository when a broker is adopted.

## 9. Compensation and saga

Use a compensating workflow when a multi-service business process has already committed local steps that must be neutralized after later failure.

Example:

```text
Account created
→ Finance enrollment requested
→ Finance enrollment fails permanently
→ enrollment remains absent or a compensating account action is evaluated
```

Not every workflow requires a saga engine.

Prefer simpler designs first:

- lazy local profile creation on first authenticated access;
- explicit pending state;
- retriable command;
- reconciliation;
- manual recovery for rare administrative workflows.

An orchestration engine requires a separate decision.

## 10. Reconciliation

Critical weak references and lifecycle propagation should support periodic reconciliation.

A reconciliation process may detect:

- local profile referencing unknown identity;
- active product profile for deactivated account;
- unpublished outbox record;
- stuck processing state;
- event version gap;
- duplicate side effect;
- retention-policy drift.

Reconciliation must be:

- idempotent;
- observable;
- bounded;
- repairable;
- safe to rerun.

## 11. Failure isolation

A service must prevent downstream failure from exhausting its own resources.

Evaluate:

- timeout;
- circuit breaker;
- bulkhead;
- rate limit;
- queue capacity;
- backpressure;
- bounded concurrency;
- load shedding;
- stale or cached read policy.

Security-sensitive state must fail closed unless an explicitly reviewed policy allows degradation.

Non-critical telemetry should fail soft and must not block the primary user transaction unless evidence requirements mandate otherwise.

## 12. State modeling

Long-running or distributed operations should use explicit states rather than hidden control flow.

Example:

```text
PENDING
PROCESSING
SUCCEEDED
FAILED_RETRYABLE
FAILED_FINAL
CANCELLED
```

State transitions must define:

- allowed source state;
- allowed target state;
- command identifier;
- version or optimistic lock;
- side effect;
- retry behavior;
- compensation behavior.

## 13. Identity lifecycle baseline

Recommended target behavior:

```text
Shared Identity account state change
→ local Identity transaction
→ outbox record
→ account lifecycle event
→ product consumer
→ idempotent local profile update
```

Product services apply their own retention and deletion rules. Shared Identity does not directly delete product data.

## 14. Evidence and verification

A service implementing distributed consistency should include tests for:

- duplicate HTTP command;
- duplicate event;
- event redelivery after local commit;
- publisher failure after outbox commit;
- late out-of-order event;
- retry exhaustion;
- reconciliation rerun;
- consumer crash before acknowledgement;
- consumer crash after commit but before acknowledgement.

Concrete fixtures belong in each service repository or an integration-test repository.

## 15. Required service documents

When the relevant feature exists, each service repository should maintain:

```text
docs/architecture/consistency-model.md
docs/contracts/idempotency.md
docs/runbooks/event-reprocessing.md
docs/runbooks/consistency-reconciliation.md
```

Foundation defines the standard. The service repository defines actual states, tables, retry counts, broker configuration, and recovery commands.
