# Documentation Ownership and Placement

- Status: Draft
- Scope: Harness Foundation and all MSA repositories
- Canonical owner: `harness-foundation-docs`
- Implementation completed: No
- Runtime supported: No
- Product released: No
- Term scope: This document belongs to the Backend Service Foundation (`DEC-059`), covering MSA backend service repositories (e.g. Carelog, Finance Harness backend, Shared Identity). This "Foundation" scope is a sibling to, not a replacement for, the existing `oh-my-ai` product-family Foundation scope (`docs/architecture/README.md`, `docs/contracts/README.md`).

## 1. Purpose

This document defines where architecture, contract, domain, implementation, AI-instruction, and operational documents must live.

Its purpose is to prevent:

- Foundation becoming a dump of service-specific implementation details;
- the same shared contract being copied differently across repositories;
- domain rules being hidden only in `CLAUDE.md`;
- operational knowledge being mixed with product decisions;
- documents being created too early without an implementation owner.

## 2. Documentation layers

| Layer | Canonical location | Responsibility |
|---|---|---|
| Platform Foundation | `harness-foundation-docs` | Shared MSA architecture, common contracts, cross-service decisions |
| Service architecture | Each MSA repository `docs/architecture/` | Service modules, dependencies, integration application |
| Service data design | Each MSA repository `docs/data/` | Actual schema, FK, indexes, retention, migration |
| Service contracts | Each MSA repository `docs/contracts/` | Concrete APIs and event payloads |
| Domain design | Each MSA repository `docs/domains/` or bounded-context `README.md` | Aggregate, invariants, state transition, transaction |
| Operations | Each MSA repository `docs/runbooks/` | Recovery, replay, key rotation, reconciliation |
| AI work instructions | Repository or bounded-context `CLAUDE.md` | Rules for AI-assisted code and document changes |
| Workspace navigation | Optional parent-directory `CLAUDE.md` | Repository map and cross-repository reading order |
| Personal defaults | User-level Claude or Codex configuration | Personal working style only |

## 3. Foundation ownership

Foundation owns documents that apply to more than one service or define the relationship between services.

Examples:

- service boundaries;
- database ownership;
- cross-service reference policy;
- synchronous and asynchronous communication policy;
- distributed consistency baseline;
- shared identity-token contract;
- common event envelope;
- platform-level idempotency contract;
- cross-service ADR;
- documentation placement policy.

Foundation does not own:

- concrete table names;
- service package structure;
- domain state-machine details;
- service-specific API paths;
- service-specific event payload;
- retry counts;
- actual Kafka, NATS, or queue configuration;
- concrete partition size;
- production recovery command.

## 4. Service repository ownership

Each MSA repository owns how it implements Foundation standards.

Recommended structure:

```text
<service-repository>/
├── CLAUDE.md
└── docs/
    ├── architecture/
    │   ├── service-overview.md
    │   ├── module-boundaries.md
    │   ├── dependency-map.md
    │   └── identity-integration.md
    ├── domains/
    │   └── <bounded-context>.md
    ├── data/
    │   ├── persistence-model.md
    │   ├── migration-plan.md
    │   └── partitioning-retention.md
    ├── contracts/
    │   ├── public-api.md
    │   ├── published-events.md
    │   └── consumed-events.md
    └── runbooks/
        ├── event-reprocessing.md
        └── consistency-reconciliation.md
```

This is a placement map, not a requirement to create every file immediately.

Create a document when:

- the corresponding capability exists;
- the design is being implemented;
- another developer or AI session needs the contract;
- an operational procedure must be repeatable.

## 5. Domain-level ownership

A domain or bounded-context document should define:

- purpose and vocabulary;
- aggregate root;
- entity and value-object roles;
- invariants;
- commands and queries;
- state transitions;
- transaction boundaries;
- concurrency control;
- ports and adapters;
- published and consumed events;
- data lifecycle;
- prohibited dependencies.

Do not create a separate document for every technical package such as:

```text
controller
service
repository
dto
config
```

Package-level documentation is justified only when a package represents a meaningful bounded context or contains unusual architectural constraints.

## 6. `CLAUDE.md` placement

### 6.1 User-level

User-level instructions should contain only personal defaults, for example:

- commit language;
- preferred patch size;
- general review style.

They must not contain Harness-specific service boundaries or product contracts.

### 6.2 Workspace parent directory

An optional non-canonical workspace file may map sibling repositories.

Example:

```text
/Users/work/Github/harness-platform/
├── CLAUDE.md
├── harness-foundation-docs/
├── identity-service/
├── finance-harness-backend/
└── carelog-backend/
```

The workspace `CLAUDE.md` may state:

- repository purpose;
- shared reading order;
- source-of-truth locations;
- cross-repository change checklist.

It is not a substitute for versioned canonical documents.

### 6.3 Foundation repository root

`harness-foundation-docs/CLAUDE.md` should define:

- Foundation scope;
- canonical document categories;
- decision-status discipline;
- prohibition on service-specific implementation detail;
- required cross-document links.

### 6.4 Service repository root

Each service root `CLAUDE.md` should define:

- service ownership;
- mandatory Foundation references;
- prohibited cross-service access;
- local build and test commands;
- local code-change boundaries;
- service-specific documentation ownership.

### 6.5 Bounded context

A nested `CLAUDE.md` is appropriate only when a bounded context has distinct rules that materially affect code changes.

Avoid creating nested instruction files for ordinary technical layers.

## 7. Canonical source and duplication

A shared rule has one canonical Foundation document.

Service repositories may summarize the rule, but must:

- link or name the canonical document;
- avoid copying the entire shared contract;
- document only the service-specific application;
- record intentional deviations through an ADR.

Example:

```text
Foundation:
Cross-service FK is prohibited.

Finance service:
finance_profile.identity_user_id is stored without a physical FK.
```

## 8. Document status

Documents should declare status when ambiguity is possible.

Recommended statuses:

```text
Draft
Proposed
Accepted
Superseded
Deprecated
Archived
```

Status dimensions must remain separate:

```text
Decision accepted
Implementation completed
Runtime supported
Fixture passed
Product released
```

A document being present does not prove implementation.

## 9. Required Foundation index

The Backend Service Foundation README should list:

- document title;
- canonical path;
- status;
- affected services;
- superseded document if any;
- implementation status where relevant.

## 10. Change workflow

### Shared change

When a change affects multiple services:

1. update or propose the Foundation architecture or contract;
2. record a cross-service ADR when ownership or compatibility changes;
3. identify affected MSA repositories;
4. update each service implementation document;
5. implement and test per service;
6. verify cross-service compatibility;
7. update status separately.

### Local change

When a change stays inside one service and preserves shared contracts:

1. update the service document;
2. update the domain document if invariants change;
3. implement and test locally;
4. no Foundation change is required.

## 11. Initial MSA repository checklist

When a new MSA repository is created, it should initially contain only:

```text
CLAUDE.md
docs/architecture/service-overview.md
docs/data/persistence-model.md
```

Add these when the service exposes or consumes them:

```text
docs/contracts/public-api.md
docs/contracts/published-events.md
docs/contracts/consumed-events.md
```

Add domain and runbook documents during actual design and operation.

Each MSA repository's own documents are created at the point implementation actually begins. A service repository that does not yet exist is not created solely to hold documentation in advance.

## 12. Current placement decision

The Foundation repository should remain an independent Git repository located alongside the service repositories at the local workspace level.

It should not be placed only in:

- user-global Claude settings;
- user-global Codex settings;
- one product repository;
- one service source tree.

Recommended relationship:

```text
harness-platform/
├── harness-foundation-docs/      # Independent Git repository
├── identity-service/             # Independent Git repository
├── finance-harness-backend/      # Independent Git repository
├── carelog-backend/              # Independent Git repository
└── finance-harness-fe/           # Independent Git repository
```

## 13. AI가 읽는 지식 문서의 역할, 저장 위치, 로딩 시점 (§13.1~13.4 발효 방향 승인, `main` 병합부터 적용, 2026-12-28, RPL-294)

> **§13.1~13.4는 독립 정본으로 옮겼다(RPL-676).** 정본: [문서 배치 기준](./ai-knowledge-document-placement.md). 발효 근거와 본문은 그 문서에 있다. 이 절에는 옮긴 뒤 남은 §13.5·13.6과 §13.1~13.4 링크만 둔다. 이 변경이 `main`에 병합되기 전까지 `main`의 이 파일은 옛 본문을 그대로 가진다.
> **§13.5와 §13.6: 제안.** 이번 승인에 들어 있지 않다. 이 문서 전체의 Status는 Draft 그대로다.

### 13.1 문서의 역할

이동: [문서 배치 기준 13.1 문서의 역할](./ai-knowledge-document-placement.md#131-문서의-역할)

### 13.2 저장 위치

이동: [문서 배치 기준 13.2 저장 위치](./ai-knowledge-document-placement.md#132-저장-위치)

### 13.3 업무와 문서를 잇는 공통 논리 계약

이동: [문서 배치 기준 13.3 업무와 문서를 잇는 공통 논리 계약](./ai-knowledge-document-placement.md#133-업무와-문서를-잇는-공통-논리-계약)

### 13.4 필요한 것만 읽는 원칙

이동: [문서 배치 기준 13.4 필요한 것만 읽는 원칙](./ai-knowledge-document-placement.md#134-필요한-것만-읽는-원칙)

### 13.5 새 유형이나 파일을 만들기 전 기준

누가 읽는지, 언제 읽는지([§13.1](./ai-knowledge-document-placement.md#131-문서의-역할)의 세 가지), 어떻게 찾는지(지금 실제로 있는 경로)에 모두 답할 수 있을 때만 만든다. 하나라도 비면 기존 문서에 합친다. 같은 내용의 정본이 있으면 링크만 둔다.

[§13.1](./ai-knowledge-document-placement.md#131-문서의-역할) 표는 모든 저장소에 모든 파일을 만들라는 뜻이 아니다. 한 업무에 intent·spec·plan을 한 벌로 요구하지도 않는다.

### 13.6 확인된 어긋남 (2026-12-28)

해결을 약속하는 목록이 아니다. 고치려면 각각 별도 작업이 필요하다.

- **사실:** 이 저장소 `docs/contracts/`의 문서는 조회용 `id`가 없어 2026-12-28 이전에는 manifest에 한 건도 없었다. `dev`에는 PR 254로 공통 계약 8개를 초안으로 등록했고, `main`에는 그중 `main`에 있는 4개만 등록한다. 하네스 V1 계약은 `dev`에 6개를 초안으로 등록했고, execution-policy와 pending-handoff-rehydration은 등록하지 않았다.
- **사실:** 이 저장소의 결정 기록은 문서 전체가 `draft`라 기본 정본 조회에 나오지 않는다. `--include-draft`를 켜거나 링크로 직접 읽어야 한다. 개별 결정의 확정 여부는 각 항목의 상태를 본다.
- **사실:** `finance-harness-docs`는 manifest가 `dev`에는 있지만 `main`에는 없고(2026-12-28 확인), `oh-my-ai` `config/knowledge-repos.json`에 등록되지 않아 기본 조회 대상이 아니다.
- **사실:** 공통 지침이 전역과 저장소에서 두 번 실리는 경우가 Claude와 Codex 모두에서 관찰됐다. 하네스(`oh-my-ai`) 담당이다. 토큰 비용은 **UNKNOWN**이다.
- **사실:** docs 저장소 5개에는 `AGENTS.md`만 있다. 상위 폴더에서 시작한 Claude 세션 한 건에서는 이 파일들이 시작 때 실리지 않았다. 공식 문서로는 그 저장소에서 시작하면 읽는다. 실제로 그런지는 시험하지 않아 **UNKNOWN**이다.
- **사실:** §4와 §6은 저장소마다 `CLAUDE.md`를 두라고 하지만 실제로는 `AGENTS.md`가 많다. 어느 쪽에 맞출지 정하지 않았다.
- **UNKNOWN:** README, 계획 문서, `docs/context`를 AI가 실제로 얼마나 읽는지 측정한 기록이 없다.
