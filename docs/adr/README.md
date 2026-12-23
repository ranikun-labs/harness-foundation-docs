# Architecture Decision Records

이 디렉터리는 ADR을 관리하는 위치다.

## 책임

- 개별 결정의 배경, 결론, 근거, 결과 보존
- Accepted ADR의 변경 이력 보존
- Master, Roadmap, Architecture 문서와 결정 단위 연결

## 허용 내용

- `proposed`, `accepted`, `rejected`, `superseded` 상태의 ADR
- 관련 Source Input, Decision Log, canonical 문서 링크

## 금지 내용

- 승인되지 않은 내용이 채워진 ADR
- Accepted ADR 본문의 조용한 재작성
- 제품 구조나 기술 결정을 임의로 설계한 ADR

## 템플릿

새 ADR은 [templates/adr-template.md](../../templates/adr-template.md)를 사용한다.

## ADR Index

2026-10-13 Owner 정책 정렬은 ADR-0023 / DEC-072와 ADR-0024 / DEC-073에 기록했다.
ADR-0023은 2026-10-19 Owner 승인 후 [PR #43](https://github.com/ranikun-labs/harness-foundation-docs/pull/43) 실제 main Merge 시각 **2026-10-20T01:09:40Z (UTC)**에 JetStream Provider 선택만 부분 대체 발효했다. 해당 `effective_from` 메타데이터는 별도 후속 PR 검수·병합으로 정합화한다. ADR-0022는 #32 병합 뒤에도
`in_review`이며, #32 병합은 AWS Provisioning이나 Go-Live 승인이 아니다.

| ADR | Status | Title | Relationship |
|---|---|---|---|
| [ADR-0012](./ADR-0012-shared-identity-commerce-boundary.md) | accepted_with_constraints | Shared Identity와 Shared Commerce의 논리적 책임 경계를 분리한다 | ADR-0024가 Product Membership의 Commerce 소유 범위만 부분 대체; Identity/Commerce 독립 경계 유지 |
| [ADR-0013](./ADR-0013-target-deployment-and-data-boundaries.md) | accepted_with_constraints | 목표 Deployment Unit과 PostgreSQL 데이터 소유권 경계를 정의한다 | 명칭은 ADR-0014, Gateway·Identity 물리화와 Audit 영구 금지 해석은 ADR-0017, PostgreSQL target placement는 ADR-0020 / DEC-069로 partial supersession |
| [ADR-0014](./ADR-0014-shared-services-deployment-unit-naming.md) | accepted | Identity·Commerce·Audit 공동 배포 후보를 Shared Services Deployment Unit으로 구분한다 | ADR-0013 명칭을 대체; 구체 Process는 ADR-0017이 partial supersede |
| [ADR-0015](./ADR-0015-platform-communication-messaging-scaling.md) | accepted_with_constraints | 공통 플랫폼 통신·메시징·확장 기준을 정의한다 | Shared Identity 추출 미승인만 ADR-0017로 부분 대체; 메시징 Provider 및 내부 Job Broker 해석만 ADR-0023이 2026-10-20T01:09:40Z UTC부터 부분 대체; HTTP/JSON·SSE 유지 |
| [ADR-0016](./ADR-0016-primary-deployment-and-disaster-recovery.md) | accepted_with_constraints | Mac mini Primary와 AWS DR 기반 배포·재해복구 경계를 정의한다 | 원본 승인 기록과 역사 본문 보존; ADR-0022의 정책 방향은 Mac mini Primary/AWS DR-only 범위만 변경 제안; 공식 ADR 승인·발효 미확인; 과거 RPO/RTO와 Human-approved Failover / Write Fencing 원칙 보존 |
| [ADR-0017](./ADR-0017-shared-platform-gateway-identity-physicalization.md) | accepted_with_constraints | Shared Gateway와 Shared Identity의 물리화를 승인한다 | Gateway·Identity only; implementation/runtime/release `not_started` / `not_supported` / `not_released`; DEC-067 |
| [ADR-0018](./ADR-0018-shared-ai-platform-core-placement.md) | accepted | Shared AI Phase 1을 Platform Core 논리 모듈로 배치한다 | Effective 2026-08-26; ADR-0017 §7 placement assumption만 partial supersede; Shared AI ADR-0005 coordinated acceptance; technology deferred |
| [ADR-0019](./ADR-0019-rpl-55-slice-a-interim-service-auth.md) | accepted_with_constraints | RPL-55 Slice A′의 임시 서비스 인증 경계를 기록한다 | `platform-identity` → Carelog CRM identity projection의 단일 endpoint-scoped credential; DEC-068; portfolio-wide service auth 아님 |
| [ADR-0020](./ADR-0020-shared-platform-postgresql-schema-ownership.md) | accepted_with_constraints | Shared Platform PostgreSQL를 단일 Application Database와 Schema Ownership으로 정렬한다 | ADR-0013 §6의 PostgreSQL target placement를 partial supersede; DEC-069 |
| [ADR-0021](./ADR-0021-shared-audit-foundation-architecture.md) | accepted_with_constraints | Shared Audit Foundation Architecture와 JetStream 활성화 방향을 기록한다 | 과거 Audit/JetStream 승인 기록과 AU-G2 경계를 보존; Provider·AU-G3 목표만 ADR-0023으로 부분 대체; 신규 NATS 구현 제외; 제한적 부분 대체 발효 2026-10-20T01:09:40Z UTC; Runtime `not_supported`; DEC-070 |
| [ADR-0022](./ADR-0022-aws-v1-mvp-primary-runtime.md) | in_review (decision: accepted_with_constraints; scope: owner_policy_direction_only) | AWS V1 MVP Production Primary Runtime을 4개 독립 EC2로 정한다 | 정책 방향과 ADR 최종 승인을 구분; 공식 승인자·승인일·ADR-0016 대체 발효일 미확인; 대표 트래픽 Baseline은 승인된 Pilot/Go-Live 이후; AWS Provisioning 미승인·미실행 |
| [ADR-0023](./ADR-0023-sqs-messaging-and-environment-isolation.md) | accepted_with_constraints (approved 2026-10-19; effective 2026-10-20T01:09:40Z) | SQS 목표 Provider와 개발·운영 환경 격리 | 신규 NATS 구현 제외, Local Broker 없음, Worker + JPA; Queue/DLQ/IAM 격리; ADR-0015·0021 JetStream 선택만 2026-10-20T01:09:40Z UTC부터 부분 대체; 본 기록 PR 별도 검수·Merge 대기; AWS Provisioning·Runtime 미승인; DEC-072 |
| [ADR-0024](./ADR-0024-identity-commerce-owner-policy-alignment.md) | in_review (decision: accepted_with_constraints) | Identity·Commerce·Product 데이터 소유권 정렬 | Product Membership은 각 Product 소유; 개인 BillingSubject, 조직 Billing MVP 제외; 탈퇴·보존 상세 Proposed; 공식 ADR 승인·Supersession 미확정; DEC-073 |
| [ADR-0025](./ADR-0025-relational-first-dynamodb-first-runtime.md) | proposed (decision: accepted_with_constraints; scope: owner_policy_direction_only) | Relational-first Design / DynamoDB-first Runtime / Migration-ready, Identity 인증 정본 DynamoDB | ADR-0020·ADR-0017의 Identity 저장소 부분만 부분 대체 제안; Finance·Carelog Aurora 유지; 계약 개정·발효 미완; DEC-151 |
| [ADR-0026](./ADR-0026-serverless-transition-for-core-products.md) | proposed (decision: accepted_with_constraints; scope: owner_policy_direction_only) | Identity·Carelog·Finance Lambda+DynamoDB Serverless 전환과 Aurora 유지 계약 개정 | ADR-0025 §2.5, §2.2 적용 대상 확대 및 §3 PostgreSQL Adapter 의무 해석을 부분 대체 제안(초안, 병합만으로 발효하지 않음. 별도 Owner 승인과 상태·발효일 기록, main 반영 뒤 발효); §2.1·2.3·2.4 및 §3 금지 항목 유지; 실제 Cutover·운영 이전은 별도 Owner Gate; DEC 항목은 PR #133 병합 후 추가 |
| [ADR-0027](./ADR-0027-shared-notification-outbox-and-dynamodb.md) | proposed (decision: proposed; implementation: not_started) | 공통 Notification은 저장소별 Outbox로 이벤트를 발행하고 Notification 저장소는 DynamoDB로 정한다 | ADR-0015 §7.6·ADR-0020·ADR-0021·ADR-0023의 확장이며 대체하지 않음; ADR-0025·0026(dev 반영, Proposed) 전제; Gate 1 SQS Provisioning 미승인; RPL-578
| [ADR-0028](./ADR-0028-commerce-phase-1-entitlement-and-usage-reservation.md) | proposed (decision: proposed; implementation: not_started) | Commerce 1단계로 기능 이용 자격과 횟수 기반 사용량 예약만 먼저 구현한다 | ADR-0012·0017·0018의 Commerce 구현 유예를 1단계 범위에서만 부분 해제하는 후보; 결제·구독·Credit 원장 제외; AWS 리소스는 별도 Gate; RPL-610 |
| [ADR-0029](./ADR-0029-shared-ai-durable-execution-state.md) | proposed (decision: proposed; implementation: not_started) | Shared AI 실행에 영속 상태를 두고 결과를 모르는 실행은 자동으로 다시 실행하지 않는다 | ADR-0018 constraints·§1·§7·§10·§11·§12·§15의 동일 프로세스 전제만 고치는 Delta 후보(전용 Lambda 후보, ECS는 로컬·회귀용); HTTP v1 계약 불변; 배포는 별도 Gate; RPL-610 |
| [ADR-0030](./ADR-0030-storage-neutral-outbox-contract.md) | proposed (decision: proposed; implementation: not_started) | Outbox 이벤트 계약과 전달 안전 불변식을 저장소 중립으로 정하고 RDB·DynamoDB 물리 구현은 분리한다 | ADR-0015·0023(§8)·0027·0029를 바꾸지 않는 Proposed 개정안; 일반화 발효와 ADR-0023 §8 일반 예외는 별도 Owner Gate; RPL-599 |
