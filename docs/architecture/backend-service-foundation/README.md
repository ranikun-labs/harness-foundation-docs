---
title: Backend Service Foundation — Architecture Index
status: draft
implementation_status: not_verifiable
owner: architecture
last_reviewed: 2026-09-03
supersedes: []
superseded_by: []
source_inputs:
  - docs/architecture/backend-service-foundation/service-boundaries.md
  - docs/architecture/backend-service-foundation/database-ownership-and-reference-policy.md
  - docs/architecture/backend-service-foundation/service-communication-policy.md
  - docs/architecture/backend-service-foundation/distributed-consistency-policy.md
  - docs/architecture/backend-service-foundation/documentation-ownership-and-placement.md
  - docs/architecture/backend-service-foundation/aws-v1-mvp-deployment-plan.md
  - docs/architecture/backend-service-foundation/aws-v2-optimization-roadmap.md
  - docs/adr/ADR-0022-aws-v1-mvp-primary-runtime.md
related_decisions:
  - DEC-059
  - DEC-064
  - DEC-067
  - DEC-071
---

# Backend Service Foundation — Architecture

> 2026-10-23 비운영 실패 원인·Healthcheck 구분·재발 방지 기준: [Runtime Healthcheck·CI 실패 분류](./runtime-healthcheck-ci-failure-playbook.md). 이 문서는 Accepted ADR 변경이나 운영 Probe 수정 지시가 아니다.

> **Owner policy alignment — 2026-10-13:** [ADR-0023](../../adr/ADR-0023-sqs-messaging-and-environment-isolation.md) / DEC-072가
> JetStream 목표를 SQS로 부분 대체하고 Worker + JPA·Local Broker 없음·Dev/Production
> 보안 격리를 기록한다. [ADR-0024](../../adr/ADR-0024-identity-commerce-owner-policy-alignment.md) / DEC-073은 공통 Account·제품별
> Membership·개인 구독을 정렬한다. 탈퇴·보존 상세는 Proposed이며 AWS V1 즉시 배포와
> 제품 구현 완료를 의미하지 않는다. 과거 ADR 승인 본문과 유효 잔여 범위는 보존한다.

## 1. 문서 목적

이 디렉터리는 Carelog, Finance Harness Backend, Shared Identity 등 실제 MSA Backend Service가 공통으로 따라야 하는 서비스 경계, 데이터베이스 소유권, 통신 방식, 분산 정합성 원칙을 관리한다.

이 디렉터리의 공통 통신·메시징·확장 선택은 `ADR-0015` / `DEC-064`에서
`accepted_with_constraints`로 승인됐다. 이 Decision 상태는 실제 구현·배포 또는
Runtime 지원이 존재함을 의미하지 않는다.

`ADR-0017` / `DEC-067`은 Shared Gateway와 Shared Identity의 물리화를 승인하지만,
`ranikun-labs/platform-services` Repository는 존재한다. Gateway·Identity의
behavior-preserving extraction/cutover와 production Runtime 지원·배포·출시는
각각 별도 Evidence가 필요한 상태다. 같은 Repository의
`platform-core/shared-ai`에는 RPL-107 synchronous OpenAI Slice A가 별도 범위로
merged되어 있지만, 그 사실은 이 Backend Service Foundation 문서 패키지가
Shared AI 구현·Product integration·Product release를 소유한다는 뜻이 아니다.

```text
docs/architecture/backend-service-foundation/
├── README.md
├── service-boundaries.md
├── database-ownership-and-reference-policy.md
├── service-communication-policy.md
├── distributed-consistency-policy.md
├── documentation-ownership-and-placement.md
└── ai-knowledge-document-placement.md
```

---

## 2. 용어 경계 — "Shared Platform"과의 관계

`DEC-059`(2026-07-26, accepted)에 따라 이 디렉터리는 "Shared Platform"이라는 이름을 사용하지 않는다.

| | Backend Service Foundation | `oh-my-ai`의 Shared Platform | Shared Services Deployment Unit |
|---|---|---|---|
| Canonical 명칭 | **Backend Service Foundation** | Shared Platform | Shared Services Deployment Unit |
| Canonical 문서 | `docs/architecture/backend-service-foundation/*` (본 디렉터리) | `docs/architecture/shared-core-and-extensions.md` | ADR-0014 / DEC-060 및 Target Deployment 문서 |
| 근거 | `DEC-059` (accepted) | `DEC-005` (accepted), 루트 `README.md` Invariant #5 | ADR-0014 / DEC-060 (accepted) |
| 의미 | Carelog·Finance Harness Backend·Shared Identity 등 MSA Backend의 공통 Architecture·Contract 문서 패키지 | `oh-my-ai` AI Harness 제품군의 Domain-neutral Contract·Vocabulary 경계 | Shared Identity·Shared Commerce·Audit의 공동 물리 배포 후보 |
| 성격 | 문서 패키지 | Product / Logical Contract 경계 | Target Deployment Unit (구현 미승인) |
| 적용 대상 또는 책임 대상 | Carelog, Finance Harness Backend, Shared Identity | `oh-my-ai`, `oh-my-ai-control-plane`, `finance-harness` | Shared Identity, Shared Commerce, Audit Module |

세 용어는 서로 다른 경계를 나타낸다. `DEC-005`와 루트 `README.md`의 "Shared Platform" 정의는 변경하지 않으며, Shared Services Deployment Unit은 실제 Server·Repository·Database 이름 또는 구현 승인이 아니다.

관련 참고: `docs/architecture/shared-core-and-extensions.md`, `docs/decisions/decision-log.md` DEC-005, DEC-059, DEC-060.

---

## 3. Repository 지도와의 관계

`DEC-059`에 따라 다음 관계가 확정됐다.

| 본 디렉터리 용어 | `repository-service-boundaries.md` 대상 | 상태 |
|---|---|---|
| Shared Identity | `ranikun-labs/platform-services`의 `platform-core/identity` (§7.4) | `DEC-067`의 Target. Repository는 존재하지만 승인된 extraction/cutover와 production Runtime은 완료되지 않음 |
| Finance Harness | `finance-harness` (§7.3) | 책임 범위 일치. 본 디렉터리는 그 물리 구현(DB·통신·정합성) 정책을 보강 |
| Carelog | `§7.7` (기존 Product Service) | 현재 Gateway·Auth/OAuth/Identity 구현 Host. RPL-53~55 추출·Cutover는 planned / not_started |
| Shared AI | `ranikun-labs/platform-services`의 `platform-core/shared-ai` | Phase 1 logical module의 RPL-107 구현은 별도 current projection이 소유하며, Product integration과 release는 아직 주장하지 않음 |

---

## 4. 문서 색인

| Document | Purpose | Status | Applies to | Canonical owner | Implementation status |
|---|---|---|---|---|---|
| [service-boundaries.md](./service-boundaries.md) | 서비스별 데이터·행동 소유권, Shared Identity/Carelog/Finance Harness 경계 정의 | Draft | Shared Identity, Carelog, Finance Harness, future services | `harness-foundation-docs` | Not implemented / Not runtime-supported / Not released |
| [database-ownership-and-reference-policy.md](./database-ownership-and-reference-policy.md) | DB 소유권, FK 사용 기준, Cross-service Weak Reference 원칙 | Draft | All MSA repositories | `harness-foundation-docs` | Not implemented / Not runtime-supported / Not released |
| [service-communication-policy.md](./service-communication-policy.md) | 동기 API / 비동기 Event / 로컬 검증 Token 선택 기준 | Draft | Inter-service communication | `harness-foundation-docs` | Not implemented / Not runtime-supported / Not released |
| [distributed-consistency-policy.md](./distributed-consistency-policy.md) | Outbox, Idempotency, Reconciliation, Saga 등 분산 정합성 원칙 | Draft | Cross-service workflows | `harness-foundation-docs` | Not implemented / Not runtime-supported / Not released |
| [documentation-ownership-and-placement.md](./documentation-ownership-and-placement.md) | Foundation vs 각 MSA 레포 vs Domain 문서 배치 원칙 | Draft | Foundation + all MSA repositories | `harness-foundation-docs` | Not implemented / Not runtime-supported / Not released |
| [ai-knowledge-document-placement.md](./ai-knowledge-document-placement.md) | AI가 읽는 지식 문서의 역할·저장 위치·intent·spec·plan 읽기 기준(원본 §13.1~13.4 독립 정본, DEC-219) | Accepted | AI 지식 문서 전체(docs·코드 저장소) | `harness-foundation-docs` | Policy only; no runtime feature |
| [aws-v1-mvp-deployment-plan.md](./aws-v1-mvp-deployment-plan.md) | AWS V1 MVP 토폴로지, 배포·보안·복구와 Go-Live 실행 계획 | Draft | Platform Services, Finance, Carelog, AWS Runtime | `harness-foundation-docs` | Planning only; not implemented / not deployed |
| [aws-v2-optimization-roadmap.md](./aws-v2-optimization-roadmap.md) | 실측 기반 V2 최적화 후보와 portfolio before/after evidence | Draft | AWS V1 services and V2 candidates | `harness-foundation-docs` | Baseline not yet measured; no candidate is mandatory |
| [serverless-platform-and-backend-foundation.md](./serverless-platform-and-backend-foundation.md) | 차세대 서버리스 전환 로드맵, Backend Foundation 구조, 저장소 전환 조건, Migration Toolkit 설계, 구현 Epic RPL-595 책임 경계 (RPL-566) | Proposed | Identity, Finance, Carelog, Backend Foundation | `harness-foundation-docs` | Design proposal only; not approved for implementation, repository creation, publishing, or migration |
| [shared-notification-detailed-design.md](./shared-notification-detailed-design.md) | 공통 Notification의 Outbox 발행(Aurora 보정 주기 포함), DynamoDB 저장 구조, 예약·발송 상태 기계, DLQ·비용·Drift 목록 | Proposed | Shared Notification producers and consumers (Dev AI, Finance, Carelog) | `harness-foundation-docs` | not_started |
| [platform-capability-integrated-design.md](./platform-capability-integrated-design.md) | 기능 이용 자격, 횟수 기반 사용량 예약·확정·해제와 원가 기록, Shared AI 영속 실행 상태의 통합 설계(모듈·포트, 논리 모델, DynamoDB 물리 설계, 상태 기계, 장애 복구, 구현 대기열) | Proposed | Dev AI, Finance, Carelog와 Platform Core 기능 모듈 | `harness-foundation-docs` | not_started |

공통 통신·메시징·확장 선택의 Decision Record는
[`ADR-0015`](../../adr/ADR-0015-platform-communication-messaging-scaling.md)다.
`ADR-0015` / `DEC-064`는 제약과 함께 승인됐으며, 각 세부 문서의 Draft 상태와
구현·Runtime 지원·제품 출시 상태는 별도로 유지한다.

AWS V1 Production Primary는 `DEC-071`의 Owner 정책 방향과 `ADR-0022`의
in_review 문서에 Gateway, Platform Core, Finance, Carelog의 독립 EC2 4대로 기록됐다.
ADR 문서 최종 승인 및 ADR-0016 부분 대체 발효일은 확인되지 않았다. 공통 RDS와 Valkey의
세부 Owner Gate, 중앙 Alloy/Grafana, 승인된 Pilot/Go-Live 후 7일 Evidence와 단계별 V2 4→2/1 후보는
아래 계획 문서에 있다. 이 계획은 AWS 리소스 생성·운영, Runtime Support 또는 V2 기술
도입을 승인하지 않는다.
Application Micrometer/Actuator 구현은 각 Runtime Owner가 별도 수행한다.

---

## 5. 상태 원칙

```text
Status: Draft
Implementation completed: No
Runtime supported: No
Product released: No
```

`DEC-059`는 명칭·Repository 지도 등록을, `DEC-064`는 공통 통신·메시징·확장
선택을, `DEC-067`은 Gateway·Identity physicalization Target을 승인한다. Decision의
승인이나 Merge는 위 5개 문서 또는 Target Runtime의 구현 완료나 Runtime 지원
Evidence가 아니다. 구현 Evidence 없이 각 상태를 올리지 않는다.

---

## 6. 관련 문서

```text
docs/architecture/README.md
docs/architecture/repository-service-boundaries.md
docs/architecture/shared-core-and-extensions.md
docs/contracts/backend-service-foundation/README.md
docs/master/product-architecture-master.md
docs/adr/ADR-0015-platform-communication-messaging-scaling.md
docs/adr/ADR-0017-shared-platform-gateway-identity-physicalization.md
docs/decisions/decision-log.md (DEC-005, DEC-059, DEC-064, DEC-067)
```
