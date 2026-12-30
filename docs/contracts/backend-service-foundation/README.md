---
title: Backend Service Foundation — Contracts Index
status: draft
implementation_status: not_verifiable
owner: architecture
last_reviewed: 2026-12-26
supersedes: []
superseded_by: []
source_inputs:
  - docs/contracts/backend-service-foundation/identity-token-contract.md
  - docs/contracts/backend-service-foundation/event-envelope-contract.md
  - docs/contracts/backend-service-foundation/shared-audit-event-contract.md
related_adrs:
  - ADR-0021
related_decisions:
  - DEC-059
  - DEC-070
---

# Backend Service Foundation — Contracts

## 1. 문서 목적

이 디렉터리는 Carelog, Finance Harness Backend, Shared Identity 등 실제 MSA Backend Service 간에 교환되는 인증 Token과 Integration Event의 공통 계약을 관리한다.

```text
docs/contracts/backend-service-foundation/
├── README.md
├── identity-token-contract.md
├── event-envelope-contract.md
├── shared-audit-event-contract.md
├── platform-v2-auth-contract.md
├── devai-v01-activation-bundle.md
├── configuration-and-secret-management-contract.md
├── document-hub-contract.md
├── memory-contract.md
└── document-hub-openapi.yaml
```

---

## 2. 기존 `docs/contracts/*`와의 관계

기존 `docs/contracts/` 디렉터리(`work-start-contract.md`, `handoff-basic-contract.md`, `result-basic-contract.md`, `runtime-capability-contract.md`, `execution-policy-contract.md`, `product-notice-contract.md`)는 `oh-my-ai` AI Harness 제품의 Human-AI Workflow Contract(Work-start → Handoff → Result 흐름)를 다룬다.

본 디렉터리는 그와 전혀 다른 Scope, 즉 **MSA Backend Service 간 통신 계약**(JWT Claim, Event Envelope)을 다룬다.

두 Contract 군은 대상 시스템이 다르므로 중복이 아니며(Option C: 병존), 서로의 상태 축·필드·의미를 참조하거나 재정의하지 않는다.

용어 참고: `DEC-059`에 따라 본 디렉터리는 "Shared Platform"이라는 이름을 쓰지 않는다. Canonical 명칭은 "Backend Service Foundation"이며, `DEC-005`의 `oh-my-ai` "Shared Platform"과는 이름부터 분리되어 있다.

---

## 3. 문서 색인

| Document | Purpose | Status | Applies to | Canonical owner | Implementation status |
|---|---|---|---|---|---|
| [identity-token-contract.md](./identity-token-contract.md) | Shared Identity가 발급하고 Product Service가 로컬 검증하는 Access Token의 Claim 계약 | Draft | Shared Identity issuer, all consuming product services (Carelog, Finance Harness, future services) | `harness-foundation-docs` | Not implemented / Not runtime-supported / Not released |
| [event-envelope-contract.md](./event-envelope-contract.md) | Cross-service Integration Event의 공통 Envelope 필드 계약 | Draft | All publishing/consuming MSA services | `harness-foundation-docs` | Not implemented / Not runtime-supported / Not released |
| [shared-audit-event-contract.md](./shared-audit-event-contract.md) | Shared Audit Producer Envelope, Policy Registry와 Identity 초기 Event Catalog | Draft | Future Shared Audit producers and consumers | `harness-foundation-docs` | AU-G2B producer semantic boundary implemented / transport, store, consumer and instrumentation not implemented / not runtime-supported / not released |
| [platform-v2-auth-contract.md](./platform-v2-auth-contract.md) | Platform V2 P1(MCP OAuth Lambda)·P4(Snapshot)의 계정 상태, refresh 회전, 토큰 claims·KMS 키, 폐기 마커, 로그아웃 경계 (RPL-446) | Draft. A1~A23은 Owner 승인(2026-12-18, DEC-170) · 정식 발효(2026-12-23 `main` 병합, DEC-193). 발효하지 않은 범위는 계약 머리에 있다 | OAuth Lambda, Snapshot read Lambda, Shared Identity, Gateway | `harness-foundation-docs` | Not implemented / Not runtime-supported / Not released |
| [devai-v01-activation-bundle.md](./devai-v01-activation-bundle.md) | Dev AI V0.1 Open Beta 인증 계약(T1·부록 J·DEC-155)의 발효 승인 묶음. A1~A23은 Owner 승인(2026-12-18, DEC-170), 정식 발효(2026-12-23 `main` 병합, DEC-193) | Draft | Owner 발효 승인, Dev AI Identity·OAuth·FE | `harness-foundation-docs` | 정식 발효(2026-12-23) / Not implemented / Not runtime-supported / Not released |
| [configuration-and-secret-management-contract.md](./configuration-and-secret-management-contract.md) | 설정·비밀의 분류, 경로, 읽기·교체·IAM·KMS·Drift·Migration 계약과 서비스별 적용 계획 (RPL-636) | Proposed. Owner 전략 방향(DEC-201), 발효 아님 | ECS·Lambda·EC2 서비스 전부 | `harness-foundation-docs` | 보호 참조만 구현(기본 꺼짐), 나머지 구현 전 |
| [document-hub-contract.md](./document-hub-contract.md) | 개인 문서 허브의 데이터, 불변식, Web API([document-hub-openapi.yaml](./document-hub-openapi.yaml)), AI 도구, 권한, 삭제 계약 (RPL-633) | Proposed. 병합만으로 발효하지 않으며 별도 Owner 발효 승인이 필요하다 | Document Hub, Dev AI Web, MCP 서버 | `harness-foundation-docs` | Partially implemented (앱 미연결) / Not runtime-supported / Not released |
| [memory-contract.md](./memory-contract.md) | 이용자가 웹에서 직접 관리하는 짧은 메모 목록(Memory)의 데이터, 웹과 AI 읽기 경계, 권한, 삭제 계약 (RPL-656) | Proposed. 2026-12-26 설계 방향 승인(DEC-213), 2026-12-28 방향·계약 설계 승인(DEC-215). 발효 아님 | Dev AI Web, MCP 서버 | `harness-foundation-docs` | Not implemented / Not runtime-supported / Not released |
| [product-release-contract.md](./product-release-contract.md) | 제품 배포 계약 초안. Open Beta 현재 계약과 2027-03 목표 계약을 나눠 적고, 상태 8개·제품별 현재 연결·Drift·미구현·Owner 결정을 담는다 (RPL-459) | Draft, 발효 전 | 제품 FE·BE 배포 담당, 운영 세션 | `docs/decisions/decision-log.md` DEC-080·DEC-109·DEC-185, ADR-0016·0022·0023·0026, platform-infra 결정 0003 (Proposed) |
| [dev-to-prod-cutover-plan.md](./dev-to-prod-cutover-plan.md) | 공개 DEV를 PROD로 삼고 신규 DEV를 격리하는 전환 설계 제안. 자원 이름·격리·브랜치 연결 순서·단계별 승인·Owner 결정 목록을 담는다 (RPL-459) | Proposal, 발효 전(설계만, 실행 없음) | 제품 FE·BE 배포 담당, 운영 세션, Owner | `product-release-contract.md` §12, DEC-085 (운영 세션 한 곳) |
| [mcp-preview-feature-access-contract.md](./mcp-preview-feature-access-contract.md) | 아직 공개하지 않은 MCP 도구를 허용 계정에만 먼저 보이고 호출하게 하는 최소 접근 계약 초안. 필요성 비교, 공개 상태 세 값, 우회 위험, 시험 목록 (RPL-678) | Draft, 발효 전(초안만, 구현·배포·권한 부여 없음) | oh-my-ai MCP 서버, 배포 담당, Owner | `platform-v2-auth-contract.md` §3.10, oh-my-ai `server/oauth/account-policy.mjs` (코드 기준) |

---

## 4. 상태 원칙

```text
Status: Draft
Implementation completed: No
Runtime supported: No
Product released: No
```

`DEC-059`는 명칭 확정만 accepted 상태이며, 위 Contract 문서의 기술적 내용
자체를 accepted로 전환하지 않는다. `ADR-0021` / `DEC-070`의 Shared Audit
Architecture 승인도 전체 Shared Audit Runtime 구현을 의미하지 않는다. AU-G2B의
producer semantic boundary 구현 evidence는 transport, store, consumer, durability,
Identity instrumentation 또는 Product release를 의미하지 않는다.

---

## 5. 관련 문서

```text
docs/contracts/README.md
docs/architecture/backend-service-foundation/README.md
docs/architecture/backend-service-foundation/service-communication-policy.md
docs/architecture/backend-service-foundation/distributed-consistency-policy.md
docs/adr/ADR-0021-shared-audit-foundation-architecture.md
docs/decisions/decision-log.md (DEC-005, DEC-059, DEC-070)
```
