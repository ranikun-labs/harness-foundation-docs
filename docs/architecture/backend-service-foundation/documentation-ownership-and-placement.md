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

## 13. AI가 읽는 지식 문서의 유형과 로딩 시점 (제안, 2026-12-28, RPL-294)

> **제안이다.** 이 문서의 Status는 Draft 그대로이며, `dev`나 `main` 병합은 발효가 아니다. 발효는 Owner가 따로 승인한다.
> 앞 절은 백엔드 서비스 문서의 위치를 다룬다. 이 절만 우리 docs·코드 저장소에서 AI가 읽는 문서 전체를 다룬다.

모두 Markdown으로 쓰지만 같은 문서로 취급하지 않는다. 유형마다 정본, 바꾸는 사람, 읽히는 시점, 끝난 뒤 처리가 다르다. 파일이 있다는 것과 AI가 읽는다는 것도 다르다.

이미 정해진 것은 링크로만 가리킨다.

- docs 저장소의 네 칸과 갱신 규칙: [ADR-0008 §3.2](https://github.com/ranikun-labs/shared-ai-architecture/blob/main/docs/adr/ADR-0008-docs-repo-orchestration.md)(Accepted).
- 조회 유형 `spec`·`adr`·`decision`·`history`와 판정 규칙: [ADR-0009 §3](https://github.com/ranikun-labs/shared-ai-architecture/blob/main/docs/adr/ADR-0009-context-resolver.md)(Accepted). 아래 표의 구분은 설명이며 **새 조회 유형이 아니다.**
- 외부 AI와 우리 서버의 책임: [local-cloud-human-boundary §10.1](../local-cloud-human-boundary.md)(draft).

### 13.1 문서 유형

"읽히는 때"는 네 가지다. **시작**(세션 시작 때 자동), **폴더**(그 폴더를 다룰 때), **호출**(Skill이나 명령을 부를 때), **링크**(티켓·지시·다른 문서가 가리켜 AI가 직접 열 때).
"지금 있나"는 2026-12-28에 이 저장소, `shared-ai-architecture`, `finance-harness-architecture`, `carelog-architecture`, `finance-harness-docs`(이하 docs 저장소 5개)와 `oh-my-ai`의 `dev`에서 확인했다. 다른 저장소를 본 칸은 이름을 적었다.

| 유형 | 책임 | 정본 위치 | 바꾸는 쪽 | 읽히는 때 | 끝나면 | 지금 있나 |
|---|---|---|---|---|---|---|
| `README.md` | 소개, 구조, 길 안내 | 각 저장소·폴더 | 저장소 PR | 링크 | 제자리 갱신 | 있음 |
| `AGENTS.md`·`CLAUDE.md` | AI의 공통 행동 규칙. 제품 계약은 담지 않는다 | 저장소 루트. `oh-my-ai`는 `instructions/`가 원본이고 두 파일은 생성물 | 저장소 PR | 시작·폴더(§13.2) | 제자리 갱신 | `AGENTS.md`는 6개 모두. `CLAUDE.md`는 `oh-my-ai`만(그 밖에 `carelog-be`, `finance-harness-fe`) |
| Skill(`SKILL.md`) | 필요할 때 쓰는 절차와 전문 지식 | `oh-my-ai` `skills/` | `oh-my-ai` PR | 목록은 시작, 본문은 호출 | 제자리 갱신 또는 삭제 | 있음 |
| intent(의도) | 문제, 기대 결과, 제약, 미확인 사항 | **작은 업무는 티켓 본문이 기본.** 선택지를 비교해야 하는 업무만 별도 문서(위치 미정). 둘 중 한 곳만 원본 | 업무 담당, 사람 확인 | 링크 | 이력으로 두고 현재 근거로 쓰지 않는다 | `intent.md` 없음 |
| spec(계약·설계) | 지금 유효한 계약과 정책 | 소유 docs 저장소의 정본 칸 | PR, 발효는 Owner 승인 | 호출(정본 조회)·링크 | 제자리 갱신, 대체되면 표시 | 있음 |
| spec 초안 | 정본을 고치기 전 설계 비교. 정본 개정 PR로 충분하면 만들지 않는다 | 위치 미정 | 업무 담당 | 링크 | 정본 spec·ADR로 옮기고 링크만 남긴다 | `spec.md` 없음 |
| plan(계획) | 여러 PR·저장소의 작업 순서 | 작은 업무는 티켓 범위와 PR 본문. 별도 문서는 위치 미정 | 업무 담당 | 링크 | 이력으로 두고 현재 근거로 쓰지 않는다 | `plan.md` 없음. 이름에 plan이 든 배포·전환 문서는 있음 |
| ADR·결정 기록 | 기술 결정과 이유 / Owner 결정 한 줄 | `adr/` / `decisions/`(제품별 위치는 ADR-0008) | PR, Owner 승인 | 호출·링크 | ADR은 새 ADR로 대체. 결정 기록은 추가만 | 있음 |
| 교훈 | 반복된 실패와 검수 지적. 규칙이 아니다 | [`docs/history/review-lessons.md`](../../history/review-lessons.md) | PR. 자동 승격 없음 | 호출(`--types history`를 켤 때만)·링크 | 추가만. 규칙이 되면 정본을 고친다 | 있음(모두 후보 상태) |
| Memory | 이용자가 직접 남기는 짧은 선호. 정본도 승인도 아니다 | [Memory 계약](../../contracts/backend-service-foundation/memory-contract.md)(Proposed)이 정하는 제품 기능 | 이용자만 | 계약상 연결된 AI가 부를 때 | 이용자가 지운다 | 계약만 있고 기능은 공개되지 않음 |
| 체크포인트·인계·`docs/context` | 이어받을 상태와 배경. 결정 원문은 링크만 | 체크포인트는 로컬 상태, 인계는 [Handoff 계약](../../contracts/handoff-basic-contract.md), 배경은 코드 저장소 `docs/context/` | 작업한 세션. `docs/context`는 사람 확인 뒤 | 시작 때 `docs/context`의 **파일 목록만**(훅이 켜진 환경). 본문은 링크·호출 | 다음 상태로 바뀌면 근거로 쓰지 않는다 | 있음. `docs/context`는 `oh-my-ai`와 `carelog-be` |
| manifest | 정본 목록. 사람이 쓰지 않는 생성물 | docs 저장소 루트 `knowledge-manifest.json` | 생성 명령, PR 검사 | 호출(조회 도구가 읽음) | 다시 생성 | docs 저장소 5개 |

업무 문서(intent, spec 초안, plan)에는 세 가지를 더 지킨다.

- **공개 여부.** docs 저장소 5개는 모두 공개다(2026-12-28 GitHub 확인). 내부 의도와 계획은 여기에 두지 않는다. 공개해도 되는 업무 문서만 저장소에 둘 수 있다. 저장소 안의 폴더와 비공개 문서의 위치는 **미정**이다.
- **정본으로 오르지 않게 한다.** `id`(별칭 `adr_id`·`decision_id`·`document_id` 포함)와 `status`를 머리말, 첫머리 표, `Status:` 줄에 쓰지 않는다. `id`가 있으면 유형을 적지 않아도 기본값 `spec`으로 목록에 오르고, 상태가 `accepted`면 유효한 정본으로 보일 수 있다. `adr/`·`decisions/`·`history/` 폴더 안에서는 `id`가 없어도 목록에 오르므로 그 안에도 두지 않는다. `decision-log.md`라는 파일 이름도 폴더와 관계없이 결정 기록으로 등록되므로 업무 문서에 쓰지 않는다(`oh-my-ai` `scripts/lib/knowledge-core.mjs`의 `normalizeType`, `buildManifestFromSource`).
- **상태는 티켓에만 둔다.** 완료 조건, 진행 상태, 승인을 업무 문서에 다시 적지 않는다.

### 13.2 읽는 순서

아래는 발효 전 제안이다. 지금은 공통 지침과 ADR-0009가 우선한다.

1. 얇은 공통 지침 → 티켓 → 티켓이 링크한 업무 문서 → 필요할 때 Skill과 정본 조회 → 근거 문서(ADR, 결정, 교훈) 순으로 읽는다.
2. 자동으로 읽히지 않는 파일은 티켓이나 작업 지시에 **경로와 버전(커밋)** 을 적는다. 적지 않으면 읽히지 않는다고 본다. 세션을 넘기거나 대화가 압축된 뒤에도 그 경로로 다시 읽는다.
3. 정확한 ID나 경로를 알면 찾기 위한 검색은 생략한다. 다만 ADR·spec을 결정의 근거로 쓰기 전에는 ID로 정본 조회를 해 유효 여부와 남은 범위를 확인한다. 어떤 문서가 유효한지 모를 때도 정본 조회를 쓴다.
4. 조회 결과가 비어도 "문서 없음"으로 읽지 않는다(ADR-0009 §3.2). 계약은 [계약 색인](../../contracts/README.md)도 확인한다.
5. 반드시 지켜야 하는 규칙은 공통 지침이나 자동 검사에 둔다. 링크와 Skill은 AI가 따라가야 읽히므로 보장되지 않는다.

런타임 차이(2026-12-28 공식 문서 확인, 바뀔 수 있다):

| | Claude Code | Codex |
|---|---|---|
| 루트 지침 | `CLAUDE.md`. 현재 폴더와 상위에 없으면 `AGENTS.md`(2.1.277 이상, 설정으로 바뀜) | `AGENTS.md`. 프로젝트 지침은 합계 32KiB까지 |
| 하위 폴더 지침 | 그 폴더의 파일을 다룰 때 | 그 폴더 안에서 시작할 때 |
| `intent.md`·`spec.md`·`plan.md` | 자동 로딩 대상 아님 | 자동 로딩 대상 아님 |
| 근거 | [memory](https://code.claude.com/docs/en/memory), [skills](https://code.claude.com/docs/en/skills) | [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [skills](https://learn.chatgpt.com/docs/build-skills) |

### 13.3 새 유형이나 파일을 만들기 전 기준

누가 읽는지, 언제 읽는지(§13.1의 네 시점), 어떻게 찾는지(지금 실제로 있는 경로)에 모두 답할 수 있을 때만 만든다. 하나라도 비면 기존 문서에 합친다. 같은 내용의 정본이 있으면 링크만 둔다.

위 표는 모든 저장소에 모든 파일을 만들라는 뜻이 아니다. 한 업무에 intent·spec·plan을 한 벌로 요구하지도 않는다.

### 13.4 로컬 파일과 Cloud 문서 저장소의 공통 논리 계약

같게 유지하는 것은 아래 여섯 가지의 **뜻**뿐이다. 저장 방식과 필드 이름은 달라도 된다. 특정 AI나 업무 관리 서비스의 형식을 필수로 요구하지 않는다.

| 논리 항목 | 로컬 파일(Git) | Cloud 문서 저장소 |
|---|---|---|
| 유형 | 폴더 또는 머리말 | 표시 방법 미정 |
| ID 또는 경로 | 저장소와 경로, 정본이면 `id` | 문서 번호 |
| 버전 | 커밋 SHA | 문서 버전 |
| 상태 | 정본은 머리말, 업무 문서는 티켓 | 저장됐다는 이유로 정본이나 승인으로 보지 않는다 |
| 출처 | 커밋과 근거 링크 | 만든 경로(웹, AI 연결) |
| 링크 | 상대 경로나 주소 | 문서 번호나 주소 |

- 한쪽에서 다른 쪽으로 옮기면 한쪽만 원본이다. 다른 쪽에는 옮긴 곳만 적고 자동으로 맞추지 않는다.
- Cloud의 저장과 권한은 [문서 허브 계약](../../contracts/backend-service-foundation/document-hub-contract.md)(Proposed)을 따른다. 이 절은 그 계약에 필드를 더하지 않는다.

### 13.5 확인된 어긋남 (2026-12-28)

해결을 약속하는 목록이 아니다. 고치려면 각각 별도 작업이 필요하다.

- **사실:** 이 저장소 `docs/contracts/`의 문서에는 조회용 `id`가 없어 manifest에 한 건도 없다. 정본 조회로는 이 계약들이 나오지 않는다.
- **사실:** 이 저장소의 결정 기록은 문서 전체가 `draft`라 기본 정본 조회에 나오지 않는다. `--include-draft`를 켜거나 링크로 직접 읽어야 한다. 개별 결정의 확정 여부는 각 항목의 상태를 본다.
- **사실:** `finance-harness-docs`는 manifest가 있지만 `oh-my-ai` `config/knowledge-repos.json`에 등록되지 않아 기본 조회 대상이 아니다.
- **사실:** 공통 지침이 전역과 저장소에서 두 번 실리는 경우가 Claude와 Codex 모두에서 관찰됐다. 하네스(`oh-my-ai`) 담당이다. 토큰 비용은 **UNKNOWN**이다.
- **사실:** docs 저장소 5개에는 `AGENTS.md`만 있다. 상위 폴더에서 시작한 Claude 세션 한 건에서는 이 파일들이 시작 때 실리지 않았다. 공식 문서로는 그 저장소에서 시작하면 읽는다. 실제로 그런지는 시험하지 않아 **UNKNOWN**이다.
- **사실:** §4와 §6은 저장소마다 `CLAUDE.md`를 두라고 하지만 실제로는 `AGENTS.md`가 많다. 어느 쪽에 맞출지 정하지 않았다.
- **UNKNOWN:** README, 계획 문서, `docs/context`를 AI가 실제로 얼마나 읽는지 측정한 기록이 없다.
