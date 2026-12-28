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

> **§13.1~13.4: 발효 방향 승인(2026-12-28 Owner), `main` 병합부터 적용.** 승인 기록은 [Jira RPL-294 코멘트 13148](https://ranikunlabs.atlassian.net/browse/RPL-294?focusedCommentId=13148)과 DEC-219다. 근거는 [DEC-179](https://github.com/ranikun-labs/harness-foundation-docs/blob/dffdee746e251e8ab39b2d45feb0402c93980619/docs/decisions/decision-log.md#L6853)(`dev` 기록)의 "`dev` 병합은 발효가 아니다. 발효 여부는 `main` 병합으로 판단한다."이다. Owner가 [PR 258](https://github.com/ranikun-labs/harness-foundation-docs/pull/258)을 `main`에 직접 병합하는 것을 발효 승인으로 본다. 업무 관리 계약이 아니므로 거버넌스 §11.2의 두 단계 절차를 쓰지 않는다. 이 해석은 Owner의 병합으로 확인된다.
> **§13.5와 §13.6: 제안.** 이번 승인에 들어 있지 않다. 이 문서 전체의 Status는 Draft 그대로다.
> 앞 절은 백엔드 서비스 문서의 위치를 다룬다. 이 절만 우리 docs·코드 저장소에서 AI가 읽는 문서 전체를 다룬다.

모두 Markdown으로 쓰지만 같은 문서로 취급하지 않는다. 목적은 Markdown을 쌓는 것이 아니라 목적에 맞는 문서가 실제 AI 작업에 쓰이게 하는 것이다. 작은 업무에는 문서를 요구하지 않고, 복잡한 업무는 독립된 `intent.md`·`spec.md`·`plan.md`를 쓸 수 있다.

이미 정해진 것은 링크로만 가리킨다.

- docs 저장소의 네 칸과 갱신 규칙: [ADR-0008 §3.2](https://github.com/ranikun-labs/shared-ai-architecture/blob/main/docs/adr/ADR-0008-docs-repo-orchestration.md)(Accepted).
- 조회 유형 `spec`·`adr`·`decision`·`history`와 판정 규칙: [ADR-0009 §3](https://github.com/ranikun-labs/shared-ai-architecture/blob/main/docs/adr/ADR-0009-context-resolver.md)(Accepted). 아래 표의 구분은 설명이며 **새 조회 유형이 아니다.**
- 외부 AI와 우리 서버의 책임: [local-cloud-human-boundary §10.1](https://github.com/ranikun-labs/harness-foundation-docs/blob/dev/docs/architecture/local-cloud-human-boundary.md)(draft, 이 구분은 `dev`에만 있다).

### 13.1 문서의 역할

문서마다 역할이 다르다. **역할, 저장 위치, 공개 여부, 접근 권한은 서로 독립이다.** 하나를 정했다고 다른 것이 정해지지 않는다. 저장소가 공개라는 사정은 그 저장소에 무엇을 올릴지만 제한하고, 어떤 문서를 쓸 수 있는지는 제한하지 않는다. 위치는 §13.2에서 따로 고른다.

"언제 읽히나"는 세 가지다. **자동**(세션을 시작하거나 그 폴더를 다룰 때 런타임이 싣는다), **호출**(Skill이나 명령을 부를 때), **직접**(업무나 다른 문서의 링크를 보고 AI가 연다). 파일이 있어도 이 셋 중 하나가 일어나지 않으면 읽히지 않는다.

| 문서 | 역할 | 정본이 될 수 있나 | 언제 읽히나 | 어떻게 찾나 | 언제 끝나나 |
|---|---|---|---|---|---|
| `README.md` | 탐색과 프로젝트 이해 | 소개와 길 안내만 | 직접 | 저장소·폴더 첫 화면 | 제자리 갱신 |
| `AGENTS.md` | 공통 AI 행동 규칙. 제품 계약은 담지 않는다 | 예. `oh-my-ai`는 `instructions/`가 원본이고 이 파일은 생성물 | 자동(런타임마다 다름, §13.4) | 저장소 루트 | 제자리 갱신 |
| `CLAUDE.md` | Claude 런타임 지침 | 위와 같다 | 자동(Claude만) | 저장소 루트·폴더 | 제자리 갱신 |
| `skills/AGENTS.md` | Skill 영역의 규칙 | 예. 그 폴더 안에서만. 지금은 파일이 없다 | 조건부 자동(§13.4 런타임 표) | `oh-my-ai` `skills/` | 제자리 갱신 |
| `SKILL.md` | 전문 능력과 절차 | 예. 그 절차만 | 목록은 자동, 본문은 호출 | `oh-my-ai` `skills/`. Skill 목록의 이름과 설명(Codex 0.176.0부터 기본은 이름과 경로만) | 제자리 갱신 또는 삭제 |
| Manifest(`knowledge-manifest.json`) | 정본 문서의 목록 | 아니오. 생성물 | 호출(정본 조회 도구가 읽음) | docs 저장소 루트 | 다시 생성 |
| `intent.md` | 목적과 기대 결과, 제약, 미확인 사항 | 예. 업무 본문에 의도를 적었으면 그쪽이 정본이고 이 파일은 만들지 않는다 | 직접 | 업무의 문서 참조(§13.3) | 업무가 끝나면 이력. 현재 근거로 쓰지 않는다 |
| `spec.md`(업무용) | 확정 전 명세와 설계 비교 | 확정 전 초안의 정본만. 유효한 계약의 정본은 아니다 | 직접 | 업무의 문서 참조 | 확정 내용을 정본 spec·ADR로 옮기면 링크만 남긴다 |
| 정본 spec | 지금 유효한 명세와 계약 | 예. 소유 docs 저장소에 둔다. 발효는 Owner 승인 | 호출(정본 조회)·직접 | 정본 조회, 계약 색인, 링크 | 대체되면 표시 |
| `plan.md` | 실행 순서와 검증 순서 | 예. 순서만. 진행 상태는 담지 않는다 | 직접 | 업무의 문서 참조 | 업무가 끝나면 이력 |
| ADR·결정 기록 | 기술 결정과 이유 / Owner 결정 | 예. 승인된 것만 | 호출·직접 | 정본 조회, ID. docs 저장소의 `adr/`·`decisions/` | ADR은 새 ADR로 대체. 결정 기록은 추가만 |
| Checkpoint·Handoff | 업무 연속성. 이어받을 상태와 배경 | 아니오. 결정과 계약은 링크만. [Handoff 계약](../../contracts/handoff-basic-contract.md)을 따른다 | 직접·호출. `docs/context`는 훅이 켜진 환경에서 파일 목록만 자동 | 이어받는 지시. Checkpoint는 로컬 상태, 배경은 코드 저장소 `docs/context/` | 다음 상태로 바뀌면 근거로 쓰지 않는다 |
| Experience(교훈) | 반복된 실패와 검수 지적 | 아니오. 규칙이 되면 정본을 고친다 | 호출(`--types history`를 켤 때)·직접 | [`review-lessons.md`](../../history/review-lessons.md) | 추가만. 자동 승격 없음 |
| Memory | 이용자가 직접 남기는 짧은 선호 | 아니오. 승인도 아니다 | 계약상 연결된 AI가 부를 때. 기능은 공개되지 않음 | [Memory 계약](https://github.com/ranikun-labs/harness-foundation-docs/blob/dev/docs/contracts/backend-service-foundation/memory-contract.md)(Proposed, `dev`에만 있다) | 이용자가 지운다 |

- 파일 이름은 예시다. 다른 이름을 써도 역할이 같으면 같은 문서로 본다.
- 바꾸는 방법: 저장소에 있는 문서는 PR로 바꾼다. intent·spec·plan은 업무 담당이 쓰고 사람이 확인한다. Memory는 이용자만 바꾼다.
- 2026-12-28 확인: 이 저장소, `shared-ai-architecture`, `finance-harness-architecture`, `carelog-architecture`, `finance-harness-docs`(이하 docs 저장소 5개)와 `oh-my-ai`의 `dev`에는 `intent.md`·`spec.md`·`plan.md`가 없다. 이 절은 쓸 수 있는 길을 여는 기준이며 파일을 만들라는 지시가 아니다.

### 13.2 저장 위치

업무 문서(intent, 업무용 spec, plan)를 둘 수 있는 위치로 아래 네 가지를 검토한다. 어느 하나를 유일한 최종 위치로 정하지 않는다. 제품도 특정 업무 도구, 문서 도구, Git 서비스, AI 런타임이 있어야만 동작하게 만들지 않는다.

| 위치 | 할 수 있는 것 | 공개·권한 | 지금 쓸 수 있나 | 조건 |
|---|---|---|---|---|
| 비공개 저장소 | 여러 파일, 커밋 단위 버전, 비교와 검토 | 저장소 권한이 있는 사람과 AI 연결만 | 아직 아니다. 업무 문서용 저장소를 정하지 않았다 | 저장소와 읽을 사람을 Owner가 정한다. 다른 목적의 비공개 저장소를 업무 문서나 제품 데이터 저장소로 돌려쓰지 않는다 |
| Local Workspace | 빠른 초안, 외부 도구 없이 쓰는 업무 문서 | 그 컴퓨터에 접근할 수 있는 사람. AI가 읽으면 내용이 그 AI 서비스로 전달될 수 있다 | 쓸 수 있다 | 다른 사람과 다른 컴퓨터의 세션은 열지 못하고 자동 백업도 없다. 공개 저장소 폴더 안이면 커밋에서 빠지는지 먼저 확인한다 |
| Document Hub | 웹에서 쓰고 고치는 Markdown 문서. 연결된 AI가 찾아 읽는다 | 만든 이용자 계정만. AI는 이용자가 허용한 범위만 | 아니다. [문서 허브 계약](https://github.com/ranikun-labs/harness-foundation-docs/blob/dev/docs/contracts/backend-service-foundation/document-hub-contract.md)은 Proposed이고(`dev`에만 있다) 기능은 꺼져 있다 | 계약 발효와 기능 공개를 각각 Owner가 승인한 뒤 |
| Jira | 본문에 짧은 의도와 범위. 긴 문서는 링크 | Jira 프로젝트 권한 | 쓸 수 있다. 내부 업무는 기존 Jira-first 규칙을 그대로 따른다 | 선택적 외부 연동이다. 제품 이용자에게 필수로 요구하지 않는다 |

- **공개 저장소.** docs 저장소 5개는 모두 공개다(2026-12-28 GitHub 확인). 내부 의도와 계획은 여기에 두지 않는다. 병합 전 브랜치도 공개된다. 공개해도 되는 업무 문서만 둘 수 있고, 저장소 안의 폴더는 정하지 않았다.
- 이 절은 저장소의 공개 설정을 바꾸거나 새 저장소를 만드는 승인이 아니다.
- Secret은 어느 위치에도 적지 않는다.
- 위치를 옮기면 한쪽만 정본이다. 다른 쪽에는 옮긴 곳만 적고 자동으로 맞추지 않는다. 공개 문서에서 비공개 문서를 가리킬 때는 제목과 내용을 드러내지 않는다.
- **공개 docs 저장소에 둘 때 정본으로 잘못 오르지 않게 한다.** `id`(별칭 `adr_id`·`decision_id`·`document_id` 포함)와 `status`를 머리말, 첫머리 표, `Status:` 줄에 쓰지 않는다. `id`가 있으면 유형을 적지 않아도 기본값 `spec`으로 목록에 오르고, 상태가 `accepted`면 유효한 정본으로 보일 수 있다. `adr/`·`decisions/`·`history/` 폴더 안에서는 `id`가 없어도 목록에 오르므로 그 안에도 두지 않는다. `decision-log.md`라는 파일 이름도 폴더와 관계없이 결정 기록으로 등록되므로 쓰지 않는다(`oh-my-ai` `scripts/lib/knowledge-core.mjs`의 `normalizeType`, `buildManifestFromSource`).

### 13.3 업무와 문서를 잇는 공통 논리 계약

업무는 [shared-core §4.1의 WorkItem과 §5.2 V2의 `WorkItem / Task`](../shared-core-and-extensions.md)를 그대로 쓴다. 새 업무 개념을 만들지 않는다. 업무 하나에 문서 참조가 0개 이상 붙는다. 참조 하나의 최소 항목은 여섯 가지다. 같게 유지하는 것은 **뜻**이며 필드 이름과 저장 방식은 달라도 된다.

| 항목 | 뜻 | 위치별로 얻는 값 |
|---|---|---|
| 유형 | intent, spec, plan, ADR 등 §13.1의 역할 | 참조에 적는다 |
| 위치 | 열 수 있는 주소 | Git은 저장소와 경로, 로컬은 작업 폴더 안 경로, 허브는 문서 번호, 업무 본문은 업무 번호 |
| 버전 | 참조할 때 본 판 | Git은 커밋 SHA, 로컬은 내용 해시, 허브는 문서 버전, 업무 본문은 본문이 마지막으로 바뀐 시각 또는 본문 해시(업무 전체의 수정 시각은 상태만 바꿔도 달라질 수 있어 쓰지 않는다) |
| 정본 여부 | 이 내용의 원본인지, 사본이나 요약인지 | 참조에 적는다 |
| 접근 범위 | 공개, 정해진 사람만, 본인만 | 저장 위치의 실제 권한을 옮겨 적는다 |
| 상태 | 이 참조를 지금 근거로 쓰는지(현재, 대체됨, 이력) | 참조에 적는다 |

1. **같은 내용의 정본은 하나다.** 의도는 업무 본문과 `intent.md` 중 한 곳만 정본이다. 다른 쪽에는 한 줄 요약과 링크만 둔다. 둘이 다르면 AI가 고르지 않고 멈춰 사람에게 묻는다.
2. **상태는 업무 도구가, 내용은 문서가 소유한다.** 진행 상태, 완료 조건, 업무 승인은 업무에만 둔다. 위 표의 상태는 업무의 진행 상태가 아니며, 참조와 함께 업무 쪽에 둔다. 정본 spec과 ADR의 발효 상태는 그 문서가 소유하고 참조가 바꾸지 못한다.
3. **접근 범위는 설명일 뿐 권한을 주지 않는다.** 실제 권한은 저장 위치가 정한다. 열지 못하면 "확인할 수 없음"으로 적고 내용을 추측하지 않는다.
4. **버전이 다르면 다시 확인한다.** 참조에 적힌 버전과 지금 문서가 다르면 그대로 진행하지 않고 의미가 바뀌었는지 사람이 확인한다. 저장이나 연결은 승인이 아니다.
5. **외부 도구가 없어도 성립한다.** 업무 도구가 없으면 업무를 적은 로컬 기록 한 곳이 상태와 참조를 가진다. Jira와 Confluence는 선택적으로 연결한다.
6. **특정 AI 런타임 이름은 필수 항목이 아니다.** 어느 AI가 썼는지 필요하면 출처 설명으로만 남긴다.

이 계약은 별도 의도 서버, 유형별 DB, 복잡한 Workflow 엔진을 요구하지 않는다. 문서 허브 계약에 필드를 더하지도 않는다. V1은 관리형 업무 Entity를 두지 않으므로(shared-core §5.1) 지금은 업무와 문서의 링크로만 쓴다. DEC-090(제3자 설치의 외부 도구 자동 세팅에 자체 티켓 시스템을 만들지 않음)은 그대로다. 자체 업무 기능의 구현은 이 절이 정하지 않는다.

### 13.4 필요한 것만 읽는 원칙

공통 지침과 ADR-0009와 충돌하면 그 둘을 따른다.

**문서를 만들 때.** 맞는 신호가 있는 문서만 만든다. 세 문서를 한 벌로 요구하지 않는다.

| 업무 | 만드는 것 |
|---|---|
| 작은 업무 | 문서 없음. 업무 본문으로 충분하다 |
| 풀 문제나 기대 결과를 두고 선택지를 비교해야 한다 | `intent.md` |
| 정본을 고치기 전에 설계를 비교해야 한다. 정본 개정 PR로 충분하면 만들지 않는다 | `spec.md` |
| PR이나 저장소가 여럿이고 순서가 결과를 바꾼다 | `plan.md` |

**문서를 읽을 때**

| 순간 | 읽는 것 |
|---|---|
| 세션 시작 | 런타임이 싣는 공통 지침. Skill은 목록만 |
| 업무 진입 | 업무 본문과 문서 참조. 참조된 intent·spec·plan 중 지금 단계에 필요한 것을 **직접 연다** |
| 설계·계약을 근거로 삼기 전 | 정본 조회로 유효 여부와 남은 범위 확인 |
| 절차나 전문 지식이 필요할 때 | 해당 Skill 본문 |
| 세션을 넘기거나 대화가 압축된 뒤 | Checkpoint·Handoff에 적힌 위치와 버전으로 업무 문서를 다시 연다 |

1. **있음과 읽힘은 다르다.** intent·spec·plan은 자동으로 읽히지 않는다. 업무나 작업 지시에 위치와 버전을 적지 않으면 읽히지 않는다고 본다.
2. 정확한 ID나 경로를 알면 찾기 위한 검색은 생략한다. 다만 ADR·spec을 결정의 근거로 쓰기 전에는 ID로 정본 조회를 해 유효 여부와 남은 범위를 확인한다. 어떤 문서가 유효한지 모를 때도 정본 조회를 쓴다.
3. 조회 결과가 비어도 "문서 없음"으로 읽지 않는다(ADR-0009 §3.2). 계약은 [계약 색인](../../contracts/README.md)도 확인한다.
4. 반드시 지켜야 하는 규칙은 공통 지침이나 자동 검사에 둔다. 링크와 Skill은 AI가 따라가야 읽히므로 보장되지 않는다. 하위 폴더 지침도 읽히는 시점이 런타임마다 달라 필수 규칙을 거기에만 두지 않는다.

런타임 차이(2026-12-28 공식 문서 확인, 바뀔 수 있다):

| | Claude Code | Codex |
|---|---|---|
| 루트 지침 | `CLAUDE.md`. 현재 폴더와 상위에 없으면 `AGENTS.md`(2.1.277 이상, 설정으로 바뀜) | `AGENTS.md`. 프로젝트 지침은 합계 32KiB까지 |
| 하위 폴더 `CLAUDE.md` | 그 폴더의 파일을 읽거나 고칠 때 | 읽지 않음 |
| 하위 폴더 `AGENTS.md`(예: `skills/AGENTS.md`) | 조건부 자동. Read 도구로 그 폴더의 파일을 열 때. 현재 폴더와 상위에 `CLAUDE.md`·`CLAUDE.local.md`가 있거나 그 폴더에 `CLAUDE.md`가 있으면 읽지 않는다(기본 설정, 전역 `CLAUDE.md`는 세지 않음) | 조건부 자동. 그 폴더 안에서 시작할 때만. 루트에서 시작하면 싣지 않는다 |
| `intent.md`·`spec.md`·`plan.md` | 자동 로딩 대상 아님 | 자동 로딩 대상 아님 |
| 근거 | [memory](https://code.claude.com/docs/en/memory), [skills](https://code.claude.com/docs/en/skills) | [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [skills](https://learn.chatgpt.com/docs/build-skills) |

### 13.5 새 유형이나 파일을 만들기 전 기준

누가 읽는지, 언제 읽는지(§13.1의 세 가지), 어떻게 찾는지(지금 실제로 있는 경로)에 모두 답할 수 있을 때만 만든다. 하나라도 비면 기존 문서에 합친다. 같은 내용의 정본이 있으면 링크만 둔다.

§13.1 표는 모든 저장소에 모든 파일을 만들라는 뜻이 아니다. 한 업무에 intent·spec·plan을 한 벌로 요구하지도 않는다.

### 13.6 확인된 어긋남 (2026-12-28)

해결을 약속하는 목록이 아니다. 고치려면 각각 별도 작업이 필요하다.

- **사실:** 이 저장소 `docs/contracts/`의 문서는 조회용 `id`가 없어 2026-12-28 이전에는 manifest에 한 건도 없었다. `dev`에는 PR 254로 공통 계약 8개를 초안으로 등록했고, `main`에는 그중 `main`에 있는 4개만 등록한다. 하네스 V1 계약 8개는 등록하지 않았다.
- **사실:** 이 저장소의 결정 기록은 문서 전체가 `draft`라 기본 정본 조회에 나오지 않는다. `--include-draft`를 켜거나 링크로 직접 읽어야 한다. 개별 결정의 확정 여부는 각 항목의 상태를 본다.
- **사실:** `finance-harness-docs`는 manifest가 `dev`에는 있지만 `main`에는 없고(2026-12-28 확인), `oh-my-ai` `config/knowledge-repos.json`에 등록되지 않아 기본 조회 대상이 아니다.
- **사실:** 공통 지침이 전역과 저장소에서 두 번 실리는 경우가 Claude와 Codex 모두에서 관찰됐다. 하네스(`oh-my-ai`) 담당이다. 토큰 비용은 **UNKNOWN**이다.
- **사실:** docs 저장소 5개에는 `AGENTS.md`만 있다. 상위 폴더에서 시작한 Claude 세션 한 건에서는 이 파일들이 시작 때 실리지 않았다. 공식 문서로는 그 저장소에서 시작하면 읽는다. 실제로 그런지는 시험하지 않아 **UNKNOWN**이다.
- **사실:** §4와 §6은 저장소마다 `CLAUDE.md`를 두라고 하지만 실제로는 `AGENTS.md`가 많다. 어느 쪽에 맞출지 정하지 않았다.
- **UNKNOWN:** README, 계획 문서, `docs/context`를 AI가 실제로 얼마나 읽는지 측정한 기록이 없다.
