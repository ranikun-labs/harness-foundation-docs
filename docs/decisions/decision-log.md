---
title: Decision Log
status: draft
implementation_status: partial
owner: core
last_reviewed: 2026-12-08
supersedes: []
superseded_by: []
related_adrs:
  - ADR-0001
  - ADR-0005
  - ADR-0007
  - ADR-0008
  - ADR-0011
  - ADR-0012
  - ADR-0013
  - ADR-0014
  - ADR-0015
  - ADR-0016
  - ADR-0017
  - ADR-0020
  - ADR-0021
  - ADR-0022
  - ADR-0023
  - ADR-0024
source_inputs:
  - docs/roadmap/product-roadmap.md
  - docs/architecture/shared-core-and-extensions.md
  - docs/architecture/local-cloud-human-boundary.md
  - docs/product/v1-completion-criteria.md
  - docs/contracts/context-checkpoint-guard-contract.md
  - docs/contracts/work-start-contract.md
  - docs/contracts/handoff-basic-contract.md
  - docs/contracts/result-basic-contract.md
  - docs/contracts/runtime-capability-contract.md
  - docs/contracts/execution-policy-contract.md
  - docs/testing/v1-fixture-plan.md
  - docs/poc/v2-local-invocation-poc.md
---

# Decision Log

## 1. 문서 목적

이 문서는 `oh-my-ai`의 현재 canonical Product·Architecture·Contract 결정을 한곳에 기록한다.

목적:

```text
현재 채택된 결정
제약과 함께 채택된 결정
실험 중인 결정
후속 버전으로 연기된 결정
폐기된 결정
대체된 결정
미결정 사항
```

을 구분하고, 구현·문서·검수에서 다시 논의해야 하는 범위를 줄이는 것이다.

---

## 2. Decision 상태 모델

허용 상태:

```text
accepted
accepted_with_constraints
experiment
deferred
rejected
superseded
open
```

| 상태 | 의미 |
|---|---|
| accepted | 현재 canonical 결정 |
| accepted_with_constraints | 제약과 Known Limitation을 포함해 채택 |
| experiment | 검증 전 POC 또는 가설 |
| deferred | 후속 버전으로 구현·출시 연기 |
| rejected | 채택하지 않음 |
| superseded | 새 결정으로 대체 |
| open | 아직 결정하지 않음 |

Experiment 결과는 Decision 상태와 분리한다.

```text
experiment_outcome:
- validated
- validated_with_constraints
- rejected
- inconclusive
```

규칙:

```text
validated 또는 validated_with_constraints
→ 별도 Product Decision 생성 후
  accepted 또는 accepted_with_constraints로 전환 가능

inconclusive
→ Decision Status는 experiment 유지
→ 추가 검증 조건 또는 종료 사유 기록
```

---

## 3. Decision Record Contract

모든 Decision Record는 다음 필드를 가진다.

```text
decision_id
title
status
owner
decision
rationale
constraints
consequences
affected_docs
supersedes
superseded_by
reviewed_at
```

값이 없는 경우에도 필드를 생략하지 않는다.

```text
constraints: []
consequences: []
affected_docs: []
supersedes: []
superseded_by: []
```

선택 필드:

```text
open_questions
implementation_notes
evidence_refs
experiment_outcome
revisit_condition
```

Deferred, Rejected, Experiment, Open Record도 동일한 Traceability 필드를 유지한다.

---

# Part I. Product Decisions

## DEC-001 — V1은 무료 Local-only Artifact Product다

**Status:** accepted
**Owner:** product
**Reviewed at:** 2026-07-15

### Decision

```text
V1은 Cloud·Auth·Billing·Entitlement 없이 완결되는
무료 Local-only Artifact Product로 출시한다.

V1 Workflow는 Local Artifact와
Manual Human Gate로 완결한다.
```

### Rationale

```text
초기 제품 가치는 설치·신뢰·반복 사용 습관 검증에 있다.
Cloud Control Plane과 과금 구조를 먼저 넣으면
제품 범위와 보안 부담이 과도하게 커진다.
```

### Constraints

```text
Cloud Login 없음
Billing 없음
Entitlement 없음
Managed Task / Run / Result 없음
Remote Execution 없음
```

### Consequences

```text
V1 Release Gate는 Local Workflow와 Manual E2E를 기준으로 한다.
```

### Affected Documents

```text
docs/roadmap/product-roadmap.md
docs/architecture/local-cloud-human-boundary.md
docs/product/v1-completion-criteria.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-002 — V1 핵심 진입 가치는 Work-start Basic이다

**Status:** accepted
**Owner:** product
**Reviewed at:** 2026-07-15

### Decision

```text
V1의 무료 핵심 진입 기능은 Work-start Basic이다.
```

### Rationale

```text
큰 Repository에서 AI 작업을 시작할 때
관련 Context·Skill·Risk·Prompt 후보를 찾는 문제가
가장 즉시 체감 가능한 사용자 문제다.
```

### Constraints

```text
Work-start는 Runtime을 실행하지 않는다.
Candidate와 Handoff Seed만 생성한다.
```

### Consequences

```text
V1 Release Gate에서 Work-start는 P0다.

다만 Work-start가 핵심 진입 가치라는 결정은
Work-start만으로 V1이 완료된다는 의미가 아니다.

Structured Handoff
Result Basic
Human Review
Manual E2E

도 V1 P0다.
```

### Affected Documents

```text
docs/roadmap/product-roadmap.md
docs/contracts/work-start-contract.md
docs/product/v1-completion-criteria.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-003 — V1/V2/V3 제품 경계를 분리한다

**Status:** accepted
**Owner:** product
**Reviewed at:** 2026-07-15

### Decision

```text
V1
= Free Local-only Artifact Product

V2
= 개인 Pro Control Plane
= Local Invocation은 현재 Experiment

V3
= Workspace / Project 기반 Team Product
```

### Rationale

```text
무료 확산, 개인 유료화, 팀·B2B 가치를 한 버전에 섞지 않는다.
```

### Constraints

```text
Workspace·Project·Organization Policy는 V1에 구현하지 않는다.
V2 기능은 POC와 별도 Product Decision을 거쳐 확정한다.
```

### Consequences

```text
Roadmap 항목은 Free·Pro·Team 가치 중 하나에 명확히 배치한다.
```

### Affected Documents

```text
docs/roadmap/product-roadmap.md
docs/architecture/shared-core-and-extensions.md
docs/poc/v2-local-invocation-poc.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-004 — Profile·Workspace·Project 책임을 분리한다

**Status:** accepted
**Owner:** architecture
**Reviewed at:** 2026-07-15

### Decision

```text
Profile
= 개인 Local 설정

Workspace
= 회사·팀 단위 정책과 설정

Project
= Repository·Service Context
```

### Rationale

```text
개인 설정에 회사 정책과 프로젝트 Context를 섞으면
V3 확장 시 Migration과 책임 경계가 무너진다.
```

### Constraints

```text
V1에서는 Workspace 구현 없음
Project Context는 Local Default 또는 Optional
```

### Consequences

```text
이 결정은 책임 모델을 채택한 Architecture Decision이다.
Workspace·Project Team Product의 실제 구현과 출시는 V3로 연기한다.
```

### Affected Documents

```text
docs/roadmap/product-roadmap.md
docs/architecture/shared-core-and-extensions.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-051 — Lean V1 Product Boundary는 Local Manual Artifact Workflow다

**Status:** accepted
**Owner:** product
**Decision scope:** product
**Implementation status:** not_verified
**Reviewed at:** 2026-07-20

### Decision Scope

```text
Scope in:
- Lean V1 Product Boundary
- V1 P0 / V1 Alpha / V2 기능 경계
- Structured Handoff Candidate와 Result Basic 수동 Artifact 경계
- 기존 V1 Decision의 Partial Supersession 범위

Scope out:
- 새 Task Engine
- 새 Packet Lifecycle
- 새 Session Identity
- 새 Runtime Adapter
- Managed Task
- Managed Result Channel
- Worktree Orchestration
- Cloud / Auth / Billing
```

### Context

```text
Foundation Package Construction은 완료됐으나
Canonical Product Baseline Acceptance는
Lean V1 Product Boundary 반영 전이라 미완료 상태였다.

기존 V1 Decision은 Local-only, Human-controlled,
Evidence Candidate, Runtime 자동 실행 금지 원칙을 유지하지만
일부 문서와 Decision은 Validator, Runtime Projection,
Manual Import Gate를 V1 P0 필수 흐름처럼 표현한다.

Lean V1은 제품 범위를 줄여
수동 Handoff 전달과 수동 Result Basic 반환을
V1의 완결된 Local Manual Artifact Workflow로 확정한다.
```

### Options Considered

```text
Option A:
기존 Foundation V1 경계를 유지하고
Contract Validator, Runtime Capability Check,
Runtime Projection, Manual Import Gate를 V1 P0로 둔다.

결과:
V1 범위가 커지고 Implementation Completion,
Fixture Passed, Runtime Supported, Product Released 상태가
Decision Accepted와 섞일 위험이 있다.

Option B:
Lean V1 Product Boundary를 채택하고
Validator와 Shell 고도화는 V1 Alpha,
Managed Result Return과 Runtime Invocation은 V2로 이동한다.

결과:
V1은 Local Manual Artifact Workflow로 완결되고
자동 Orchestration과 Managed Workflow는 후속 버전으로 분리된다.
```

### Decision

```text
Lean V1
= Local Manual Artifact Workflow

Canonical V1 사용자 Workflow:

사용자 Task 입력
→ Skill Routing
→ Work-start Candidate
→ Project Context 참조
→ Structured Handoff Candidate
→ Human Review
→ Worker Session에 수동 Copy/Paste
→ Worker가 Result Basic 수동 형식으로 반환
→ Human Review

V1은 자동 Runtime Orchestration 제품이 아니다.
```

V1 P0:

```text
Skill Routing
Prompt Hook
Work-start
Project Context
Structured Handoff Candidate
Manual Copy/Paste
Local Candidate Artifact
Result Basic 수동 Template
Human Review
최소 Positive / Negative Fixture
Manual E2E Demo
Doctor
재현 가능한 최소 설치·실행 경로 1개
```

`재현 가능한 최소 설치·실행 경로 1개`는 다음만 의미한다.

```text
사용자가 로컬 환경에서 제품 설치와 기본 Workflow 실행을
한 가지 공식 경로로 재현할 수 있음
```

다음은 V1 P0 요구가 아니다.

```text
npm과 Homebrew 동시 지원
복수 OS Installer
자동 업데이트
완성된 범용 CLI Product Shell
```

V1 Alpha:

```text
Handoff Validator
Result Validator
Generic Markdown Export 고도화
CLI Product Shell 고도화
Runtime별 정적 사용 안내 고도화
```

구분:

```text
범용 Validator 제품 기능
= V1 Alpha

Fixture를 통한 최소 Contract 검증
= V1 P0
```

V1 Fixture에는 최소한 다음 검증이 남는다.

```text
필수 필드 누락 실패
Scope / Do Not Touch 보존
Validation Not Performed의 정직한 표시
미수행 검증을 Pass로 표시하지 않음
```

V2:

```text
Managed Task
Task Registry
Session Linking
Worker Result Channel
Result 자동 저장
Main Result 자동 감지
Task·Result Correlation
Completion Detection
Review Queue
Context 자동 Import
Runtime Invocation
Managed History·Search
Worktree 자동 생성
Worker Branch Lifecycle
복수 Worker Coordination
Merge·Apply Gate 자동화
```

Result Basic 경계:

```text
Result Basic Format
= V1 수동 Artifact Contract

Managed Result Return
= V2 저장·감지·연결·완료 인식·Queue·Import 기능

Result Basic Contract
≠ Result Channel
≠ Task Correlation
≠ Completion Detection
≠ Review Queue
≠ Context Import
```

Result Basic은 Human Review 전 canonical Truth나 완료 증명이 아니다.

Structured Handoff 경계:

```text
기존 handoff-prompt
= 다음 세션에 전달할 Prompt를 만드는 Skill

Structured Handoff Candidate
= Goal, Scope, Do Not Touch, Validation,
  Expected Result 등의 필드를 고정한
  provider-neutral 수동 전달 Contract

Structured Handoff Candidate
≠ Worker 자동 생성
≠ Runtime 자동 Invocation
≠ Session Linking
≠ Result 자동 반환
```

현재 방향은 `work-start`, `handoff-prompt`,
Skill Routing, Project Context를 Adapt하는 것이다.

다음으로 해석하지 않는다.

```text
새 Handoff Engine
새 Packet Lifecycle
새 Work-start 검색기
새 Runtime Adapter 계층
새 Task Engine
```

### Clarification — Human Review Next Step Selection

```text
This is a DEC-051 clarification.
It does not create a new Decision,
does not supersede DEC-051,
and does not change the V1 P0 / V1 Alpha / V2 boundary.
```

Human Review is not limited to a single approve-or-reject action.
After Work-start produces a Candidate, the user reviews the current
Context, Scope, and Handoff Candidate and chooses the next manual step:

```text
Direct Handoff
= the user judges Goal, Scope, Allowed Actions,
  Prohibited Actions, Do Not Touch, Validation,
  and Completion Criteria clear enough for manual Worker handoff.

Plan First
= the user judges that impact, order, or decomposition should be
  planned first through a Planning Skill or Manual Planning Process.
  A reviewed plan reference may then be reflected in the Handoff Candidate.

Gather Context
= the user judges that repository-local information is insufficient
  and manually checks additional context before reviewing the Task,
  Project Context, or Handoff Candidate again.
```

These choices are user-facing review options, not system-selected outcomes.

```text
default_next_step: none
system_selected_next_step: none
automatic_planning: not_supported
automatic_external_context_search: not_supported
automatic_workflow_branching: not_supported
automatic_handoff_approval: not_supported
```

If the user has not explicitly selected a next step, the Candidate remains:

```text
Needs human review
```

External Context Checkpoint means a manual candidate checklist only.

```text
Possible external context:
- Internal Wiki or Confluence
- Issue Tracker
- Drive or Notion
- Design files
- Other repositories
- Recent decisions from Slack or email
- Production-only configuration

Possible external context
≠ external context confirmed to exist

Manual review
≠ Connector invocation

External context candidate
≠ automatic search result
```

State separation remains:

```text
Decision Accepted
≠ Implementation Completed
≠ Runtime Supported
≠ Fixture Passed
≠ Product Released

Foundation Clarification
= documented here

oh-my-ai Next Step implementation
= not implemented by this Decision

Next Step Fixture
= not implemented by this Decision

Cross-session Full Manual E2E
= not performed by this Decision
```

### Clarification — Runtime Entry Consent Boundary

```text
This is a DEC-051 clarification.
It does not create a new Product Decision,
does not create a new Architecture Decision,
does not supersede DEC-051,
and does not change the Lean V1 Product Boundary.
```

Lean V1 still uses the same Local Manual Artifact Workflow, but V1 Release requires at least one user-facing Runtime Entry and a Runtime-specific Full Manual E2E.

```text
P0 Runtime:
- Claude Code

Follow-up Runtime:
- Codex

Internal Developer Interface:
- make work-start TASK="..."
```

Canonical Product Action:

```text
work-start
```

Entry and consent states:

```text
EXPLICIT
SUGGESTED
APPROVED
DECLINED
```

Allowed:

```text
EXPLICIT
→ Engine invocation allowed

APPROVED
→ Engine invocation allowed
```

Forbidden:

```text
SUGGESTED
→ Engine invocation prohibited
→ Artifact creation prohibited

DECLINED
→ Engine invocation prohibited
→ Artifact creation prohibited
→ Do not re-suggest for the same user request
```

Intent Detection is not consent.

```text
Intent Match
≠ User Consent
≠ Engine Invocation
```

Runtime Entry approval does not bypass Runtime-level permissions.

```text
Work-start Product Approval
≠ File Permission
≠ Shell Approval
≠ Network Approval
≠ Git Approval
```

### Clarification — V1 Continuation Boundary

```text
This is a DEC-051 clarification.
It does not create a new Product Decision,
does not create a new Architecture Decision,
does not supersede DEC-051,
and does not change the Lean V1 Product Boundary.
```

Runtime Event와 User Intent는 같은 입력이 아니다.

```text
Real User Prompt
= 사람이 현재 User Turn에서 직접 입력한 요청

Synthetic Event
= task-notification
| background agent completion
| tool result notification
| runtime-generated status message
| Provider Runtime이 생성한 비사용자 입력 이벤트

Synthetic Event
→ Work-start Suggestion 대상이 아님
→ UserPromptSubmit intent routing 대상이 아님
→ 동일 User Request에서 Work-start를 다시 제안하지 않음
```

Plan First와 Gather Context의 결과는 Main Session에서 검토·통합한다.
Main Session은 Human Review와 다음 단계 선택의 세션이며, V1 로컬 Main Session을
Control Plane이라고 부르지 않는다. Control Plane은 V2 Cloud·Managed Workflow 경계 용어로
유지한다.

사용자 확인을 거친 검토된 계획 또는 Context를 Handoff Candidate에 반영하는 절차는 있다.
그러나 Candidate 반영 후에도 상태는 다음과 같이 유지된다.

```text
Needs human review
```

Candidate 반영은 Direct Handoff 승인이나 Worker 실행 승인이 아니다. Direct Handoff는
사용자가 별도로 명시적으로 선택해야 하며, 그 전후에도 Main Session은 Candidate 반영 뒤
구현을 시작하지 않는다. 반영 뒤 Main Session은 현재 상태, Worker Session이 아직 생성·실행되지
않았음, Direct Handoff의 별도 선택 필요성, 그리고 선택 후 새 Worker Session으로 승인된
Candidate 또는 Handoff를 수동 전달해야 한다는 다음 절차를 한 번 안내하고 정지한다.

```text
Native Subagent
= Provider Runtime Feature
≠ Worker Session

Worker Session
= 사용자 승인 Handoff를 전달받아 구현·검증을 수행하는
  oh-my-ai Role Contract
```

Native Subagent와 Worker Session은 서로 다른 개념이며, Native Subagent는 Human Review,
계획 최종 승인, Direct Handoff, Product·Architecture Decision 또는 다음 Workflow 실행을
대신 결정할 수 없다.

자동 Handoff 생성 수준은 Plan 완료 후에도 여전히 미결정이다. 다음 상태는 변경하지 않는다.

```text
automatic_planning: not_supported
automatic_workflow_branching: not_supported
worker_auto_creation: not_supported
session_linking: not_supported
result_auto_return: not_supported
```

이 Clarification의 Accepted는 Runtime 구현 완료나 Fixture Passed를 의미하지 않으며,
Foundation 문서 반영은 oh-my-ai 제품 코드 반영을 의미하지 않는다. Ready for Handoff 상태를
새로 도입하지 않는다.

### Rationale

```text
V1의 사용자 문제는 AI 세션을 바꿀 때
목적·범위·금지 사항·검증 조건이 유실되고,
Worker가 무엇을 했고 무엇을 검증하지 않았는지
불명확해지는 것이다.

이 문제는 자동 Runtime Orchestration 없이도
Structured Handoff Candidate와
수동 Result Basic Format으로 먼저 해결할 수 있다.

Validator, Runtime Invocation, Result 자동 감지·연결,
Review Queue, Context Import를 V1 P0에 포함하면
Lean V1의 설치·신뢰·반복 사용 검증보다
Managed Workflow 구현 부담이 먼저 커진다.
```

### Constraints

```text
Decision Accepted
≠ Implementation Completed
≠ Runtime Supported
≠ Fixture Passed
≠ Product Released

V1은 자동 Runtime 실행을 요구하지 않는다.
V1은 자동 Result 수집을 요구하지 않는다.
V1은 Managed Task / Run / Result Entity를 요구하지 않는다.
V1은 Worktree 자동 생성이나 복수 Worker Coordination을 요구하지 않는다.
V1은 Cloud / Auth / Billing을 요구하지 않는다.
```

### Consequences

```text
V1 P0 Release 판단은
수동 Handoff 전달
→ Worker 수행
→ 수동 Result Basic 반환
→ Human Review
까지의 Local Manual Artifact Workflow를 기준으로 한다.

Handoff Validator와 Result Validator 제품 기능은 V1 Alpha로 이동한다.

Managed Result Return, Runtime Invocation,
Task·Result Correlation, Completion Detection,
Review Queue, Context Import는 V2 범위로 이동한다.

기존 Local-only, Human-controlled, Evidence Candidate,
Runtime 자동 실행 금지, Human Review,
최소 Manual E2E 원칙은 계속 유효하다.

후속 Targeted Update에서 영향 문서를 Lean V1 경계와 정렬해야 한다.
```

### Affected Documents

직접 후속 Targeted Update 후보:

```text
docs/master/product-architecture-master.md
docs/product/development-harness-report.md
docs/product/v1-completion-criteria.md
docs/roadmap/product-roadmap.md
docs/contracts/handoff-basic-contract.md
docs/contracts/result-basic-contract.md
docs/testing/v1-fixture-plan.md
docs/poc/v2-local-invocation-poc.md
README.md
```

연쇄 확인 후보:

```text
docs/contracts/work-start-contract.md
docs/contracts/runtime-capability-contract.md
docs/product/README.md
docs/roadmap/README.md
docs/handoffs/README.md
```

### Supersession

```text
supersedes: []
superseded_by: []
partial_supersedes:
  - DEC-008
  - DEC-010
  - DEC-011
  - DEC-031
partial_superseded_by:
  - DEC-062
full_supersession: none
```

Partial Supersession 범위:

```text
DEC-008:
  remaining_valid_scope:
    - Local-only
    - Human-controlled
    - 자동 Runtime 실행 금지
    - 자동 Result 수집 금지
  superseded_scope:
    - V1 P0에 Contract Validator, Runtime Capability Check,
      Runtime Projection, Manual Import Gate가 필수라는 범위

DEC-010:
  remaining_valid_scope:
    - Structured Handoff가 Goal, Scope, 금지 사항,
      Validation, Expected Result를 보존하는 Task Contract라는 원칙
  superseded_scope:
    - V1 P0에서 Validator, 승인 상태, Export 차단,
      Runtime Projection이 필수라는 범위

DEC-011:
  remaining_valid_scope:
    - Result Basic은 Evidence Candidate
    - Human Review 전 Truth가 아님
  superseded_scope:
    - 범용 Result Validator가 V1 P0 필수 Gate라는 범위

DEC-031:
  remaining_valid_scope:
    - 최소 1개 Runtime을 사용한 Manual E2E가
      V1 Release Gate라는 원칙
  superseded_scope:
    - Result Validation과 Manual Import 관리 Gate 전체를
      V1 E2E에서 반드시 검증해야 한다는 범위

DEC-051 after DEC-062:
  remaining_valid_scope:
    - Local-only Artifact Workflow
    - Human-controlled Delegation
    - 사용자가 새 세션 생성
    - Runtime 자동 Invocation 금지
    - Worker 자동 실행 금지
    - Result 자동 반환·승격 금지
    - Candidate와 Human Review
    - Manual Resume fallback
  superseded_scope:
    - Manual Copy/Paste만 Public V1 P0 전달 방식이라는 범위
    - Automatic Prompt Delivery 전체를 V2로 분류한 범위
    - 지원 Runtime에서도 Product가 Candidate 연결을 하지 않는다는 범위
```

### Implementation and Verification

```text
implementation_completed: not_verified
fixture_passed: not_verified
runtime_supported: not_verified
product_released: not_verified
```

---

## DEC-052 — Community Continuity and Pro Entry Boundary

**Status:** accepted
**Owner:** product
**Decision type:** product
**Decision scope:** product
**Decision date:** 2026-07-16
**Implementation status:** not_started
**Reviewed at:** 2026-07-16

### Decision Scope

```text
Scope in:
- V2 CLI 업데이트 후 Anonymous Community 지속 원칙
- Update, Login, Subscription, Authentication, Entitlement의 Product 경계
- Pro 기능 진입 시 Authentication 요구 경계
- Signed-in Free의 Product-facing 의미
- Subscription 종료 후 Community와 Local 데이터 유지 원칙

Scope out:
- Authentication State Schema
- Subscription State Schema
- Trial State Schema
- Entitlement State Schema
- Quota Schema
- Local Data State Schema
- Token 발급·저장
- OAuth Provider 선택
- Billing Provider와 가격
- Trial 기간과 무료 사용량
- Update Check 구현
```

### Context

```text
DEC-001은 V1을 Cloud·Auth·Billing·Entitlement 없이 완결되는
무료 Local-only Artifact Product로 정의했다.

DEC-003은 V1 / V2 / V3 제품 경계를 분리하면서
V2를 개인 Pro Control Plane으로 표현했다.

DEC-051은 Lean V1을 Local Manual Artifact Workflow로 재정의하고
Managed Workflow와 Runtime Invocation을 V2로 이동했다.

이후 V2 CLI와 Commercialization을 논의할 때
V2 업데이트가 곧 Login 요구 또는 Subscription 요구로 읽힐 수 있다.
이 해석은 Community 확산, Local-first 원칙,
Billing·Entitlement 장애 시 기본 기능 유지 원칙과 충돌한다.
```

### Problem

```text
Update, Login, Subscription, Authentication, Entitlement를
하나의 Funnel 단계처럼 고정하면 다음 문제가 생긴다.

- V1 Community 사용자가 V2 CLI로 업데이트하는 순간 Login을 강제받는 것으로 오해된다.
- Login이 곧 유료 Subscription 또는 Pro 권한으로 오해된다.
- Entitlement 실패가 Local 데이터 삭제나 Community 차단 권한으로 확대될 수 있다.
- Signed-in Free가 내부 데이터 모델의 단일 영구 상태로 고정될 위험이 있다.
```

### Options Considered

```text
Option A:
V2 CLI 사용을 Login과 Subscription 진입점으로 통합한다.

결과:
Commercial Funnel은 단순하지만
Community Local 사용 지속성과 Local-first 신뢰가 약해진다.

Option B:
V2 CLI 업데이트, Login, Subscription을 분리하고
Pro 기능 진입 시점에만 Authentication을 요구한다.

결과:
Anonymous Community를 유지하면서도
Pro 기능, Trial, 구매 확인, Device 확인을 위한 Account 경로를 열 수 있다.
```

### Decision

```text
V2 CLI로 업데이트해도 Anonymous Community 사용은 유지한다.

Community Local 기능은 Login 없이 사용 가능하다.

Update
≠ Login

Login
≠ Subscription

Authentication
≠ Entitlement

Community Access
≠ Authentication Required

Subscription Expiration
≠ Community Access Removal
```

Anonymous Community:

```text
- 계정 없음
- 로그인 없음
- Community Local 기능 사용 가능
- V2 CLI 업데이트 후에도 사용 유지
- Billing·Entitlement 서버 장애와 무관하게 기본 기능 유지
```

Pro Entry:

```text
사용자가 Pro 기능에 진입할 때 Authentication을 요구할 수 있다.
Authentication은 Identity 확인이며,
Pro Commercial Access 또는 Subscription 자체가 아니다.
```

Signed-in Free:

```text
Signed-in Free는 Product-facing 상태로 제공할 수 있다.

의미:
- Authentication 완료
- 활성 유료 Subscription 없음
- Community 기능 유지
- Trial·Account·Device·구매 권한 확인 기능에 접근 가능
```

Signed-in Free는 다음 단일 영구 상태 필드로 고정하지 않는다.

```text
user_status = SIGNED_IN_FREE
```

후속 Architecture Decision은 내부 개념을 최소 다음 축으로 분리해야 한다.

```text
Identity:
anonymous | authenticated

Commercial Access:
community | trial | pro | future power
```

Subscription Exit:

```text
구독 종료
→ 로컬 사용자 데이터 삭제 금지
→ 기존 데이터 열람 유지
→ Community 기능 유지
→ 신규 Pro 관리 작업만 제한 가능
```

```text
Entitlement
≠ Local 데이터 소유권
≠ 사용자 파일 삭제 권한
```

Trial과 제한된 무료 Pro 사용량은 제공할 수 있으나
Trial·Quota는 변경 가능한 Launch Policy다.
Community 기능은 Trial·Quota와 독립이다.

구체 Trial 기간, 무료 사용량, Grace 기간, 가격,
Founding 조건은 이 Decision에 고정하지 않는다.

### Rationale

```text
Community는 Local Manual Workflow 확산과 신뢰의 기반이다.

V2 CLI 업데이트를 Login 또는 Subscription과 결합하면
기존 Community 사용자는 업데이트 자체를 위험한 상업 Funnel로 인식할 수 있다.

Pro 기능 진입 시 Authentication을 요구하면
상업 기능과 Account 기능을 제공하면서도
기본 Local Community 사용을 계속 보장할 수 있다.

Signed-in Free를 Product-facing 언어로 허용하되
내부 모델을 Identity와 Commercial Access로 분리하면
Account, Trial, Quota, Entitlement, Local Data Access를
하나의 취약한 상태열로 합치는 문제를 피할 수 있다.
```

### Consequences

```text
V2 Commercial Funnel은 다음 순서를 따른다.

V1 Community 사용자
→ V2 출시 안내
→ 사용자가 V2 CLI로 Update
→ Community 기능은 로그인 없이 계속 사용
→ 사용자가 Pro 기능 진입
→ Authentication 요구
→ Signed-in Free
→ Trial 또는 제한적 Pro 사용 가능
→ Subscription 선택
→ Pro Commercial Access
```

```text
Billing 또는 Entitlement 서버 장애는
Community Local 기능을 차단하지 않는다.

Subscription 종료 또는 Entitlement 실패는
기존 Local Artifact, Repository, Result, Diff, Journal 삭제 권한이 아니다.

신규 Pro 관리 작업의 제한은 가능하지만
기존 데이터 열람과 Community Local 사용은 유지한다.
```

### Risks

```text
Account UX에서 Signed-in Free와 Pro Access를 명확히 설명하지 않으면
사용자는 로그인했는데 왜 Pro 기능이 제한되는지 혼동할 수 있다.

후속 Architecture Decision에서 상태 축을 다시 합치면
이 Product Boundary가 약화된다.

Trial·Quota·가격을 운영 실험으로 남기기 때문에
Launch 시점에는 별도 Private Launch Experiment Policy가 필요하다.
```

### Non-goals

```text
Authentication State Schema 정의
Subscription State Schema 정의
Trial State Schema 정의
Entitlement State Schema 정의
Quota Schema 정의
Local Data State Schema 정의
OAuth Provider 선택
Token Lifecycle 정의
Billing Provider 선택
가격 확정
Trial 기간 확정
일일 무료량 확정
Update Check 구현
```

### Status Separation

```text
decision_accepted: true
implementation_completed: not_started
implementation_status: not_started
runtime_supported: not_verified
runtime_support_status: not_supported
fixture_passed: not_verified
fixture_status: not_verified
product_released: not_released
product_release_status: not_released
```

### Affected Documents

```text
docs/master/product-architecture-master.md
docs/product/development-harness-report.md
docs/roadmap/product-roadmap.md
docs/architecture/local-cloud-human-boundary.md
```

### Supersession

```text
supersedes: []
superseded_by: []
partial_supersedes:
  - DEC-003
full_supersession: none
```

Partial Supersession 범위:

```text
DEC-003:
  remaining_valid_scope:
    - V1 / V2 / V3 경계를 섞지 않는 원칙
    - V2 기능은 POC와 별도 Product Decision을 거쳐 확정한다는 원칙
    - V3는 Workspace / Project / Team Product라는 방향
  superseded_scope:
    - V2가 곧 Pro 전용 상품이며
      V2 CLI 업데이트가 Login 또는 Subscription 진입과 동일하다는 해석
  reason:
    - V2 CLI 업데이트와 Pro Commercial Funnel을 분리해
      Anonymous Community 지속성을 보장해야 한다.
  replacement_rule:
    - V2 CLI 업데이트는 Community 사용을 차단하지 않는다.
    - Login은 Pro 기능 진입 또는 Account 기능 사용 시 요구할 수 있다.
    - Subscription과 Entitlement는 Authentication과 별도 Commercial Access 판단이다.
```

Clarification:

```text
DEC-016:
  Authentication은 Availability 또는 Identity 경계와 관련되며
  Entitlement와 동일하지 않다.
  Entitlement는 Commercial Access 판단이지 Local 데이터 소유권이 아니다.
```

### References

```text
DEC-001
DEC-003
DEC-016
DEC-051
docs/architecture/local-cloud-human-boundary.md
docs/contracts/execution-policy-contract.md
docs/contracts/runtime-capability-contract.md
```

---

## DEC-053 — V2 Commercial Tier Boundary

**Status:** accepted
**Owner:** product
**Decision type:** product
**Decision scope:** product
**Decision date:** 2026-07-16
**Implementation status:** not_started
**Reviewed at:** 2026-07-16

### Decision Scope

```text
Scope in:
- Architecture Version과 Commercial Tier 분리
- Community / Signed-in Free / Pro / future Power 상품 경계
- Pro의 Local Managed Workflow 가치 정의
- future Power의 개인용 Cloud·Automation 후보 경계
- V3 Team / Workspace / Organization Governance 경계
- 기존 V2 Roadmap의 Cloud·Remote·Automation 후보 재배치

Scope out:
- Power 최종 상품명
- Power 가격과 출시 시점
- Cloud Sync 구현
- Remote Runtime 구현
- Worker Automation 구현
- Team / Enterprise 구현
- Auth·Billing·Entitlement 상세 Architecture
```

### Context

```text
기존 Roadmap은 V1 Community, V2 Pro, V3 Team / Enterprise로
제품 버전을 설명했다.

이 표현은 단순하지만 Architecture Version과 Commercial Tier가
동일한 축처럼 읽힐 수 있다.

DEC-051 이후 V1은 Local Manual Artifact Workflow로 확정됐고,
Managed Task, Session Linking, Managed Result Return,
Runtime Invocation은 V2로 이동했다.

동시에 DEC-041, DEC-042, DEC-043, DEC-044는
Remote Execution, Cloud Result Store, Team Product,
Organization Policy·RBAC·SSO를 후속 또는 V3로 분리했다.
```

### Problem

```text
V2를 Pro와 동일시하면 다음 혼선이 생긴다.

- V2 CLI를 설치하면 Community가 사라지는 것으로 오해된다.
- Cloud Sync, Cross-device Resume, Cloud Backup, Web Review가
  최초 Pro 범위처럼 읽힌다.
- 개인 Remote Worker와 조직 공유 Worker가 같은 V3 기능처럼 섞인다.
- Power 같은 상위 개인용 상품 후보가 새 Architecture Version으로 오해된다.
```

### Options Considered

```text
Option A:
V1 Community / V2 Pro / V3 Enterprise라는 단일 축을 유지한다.

결과:
문구는 단순하지만 제품 출시, Architecture Evolution,
Commercial Packaging이 계속 충돌한다.

Option B:
Architecture Version과 Commercial Tier를 분리한다.

결과:
V2 CLI에서도 Community를 유지하면서
Pro와 future Power를 같은 V2/V2.x Architecture 위의
상업 Tier로 배치할 수 있다.
```

### Decision

Architecture Version:

```text
V1
= Local Manual Artifact Workflow

V2
= Personal Managed Workflow Architecture

V3
= Team / Workspace / Organization Governance Architecture
```

Commercial Tier:

```text
Community
Signed-in Free
Pro
future Power
```

다음 비동치를 유지한다.

```text
V1
≠ Community만 의미하는 상품 Tier

V2
≠ Pro만 의미하는 상품 Tier

Power
≠ 새로운 Architecture Version

Power
≠ V3

V3
= Team / Organization Governance Architecture
```

### Commercial Tier Boundary

Community:

```text
= Local Manual Workflow
+ 로그인 없음
+ Structured Handoff Candidate
+ Result Basic
+ Human Review
+ 수동 Copy/Paste
```

Community는 Lean V1에서 처음 제공되지만
V2 CLI에서도 제거되지 않는다.

Signed-in Free:

```text
= Authentication 완료
+ 활성 유료 Subscription 없음
+ Community 기능 유지
+ Trial·Account·Device·구매 권한 확인 기능 접근
```

Signed-in Free는 Product-facing 상태이며
내부 영구 Schema는 후속 Architecture Decision 범위다.

Pro:

```text
= Authentication 필요
+ Pro Commercial Access 필요
+ Local Managed Workflow
+ 관리·검증
+ Handoff Validation
+ Result Validation
+ Handoff와 Result 비교
+ Local Task 관리
+ Local History / Search
+ 같은 장비에서 Agent Switch
+ Project Profile
```

Pro의 핵심 가치는 다음이다.

```text
Local Workflow의 관리와 검증
```

future Power:

```text
= 향후 개인용 상위 Commercial Tier 후보
+ Encrypted Cloud Sync 후보
+ Cross-device Resume 후보
+ Cloud Backup·Restore 후보
+ Web Review 후보
+ 개인용 Remote Worker 후보
+ 고급 자동화 후보
```

Power의 핵심 가치는 다음이다.

```text
기기 간 동기화·복구와 개인용 고급 자동화
```

다음은 확정하지 않는다.

```text
Power라는 최종 상품명
Power 가격
Power 출시 시점
모든 Remote Runtime 기능의 Power 편입
```

V3:

```text
= Team
+ Workspace
+ Organization
+ RBAC
+ Audit
+ Enterprise Governance
+ 조직 공유 Worker
+ 조직 Policy
```

```text
개인 Remote Worker
= Power 후보

조직 공유 Worker·RBAC·Audit
= V3
```

### Rationale

```text
Architecture Version은 제품이 어떤 관리 책임과 실행 모델을
지원할 수 있는지를 나타낸다.

Commercial Tier는 같은 Architecture 위에서
사용자에게 어떤 가치와 권한을 포장해 제공하는지를 나타낸다.

두 축을 분리하면 V2 CLI에서도 Community를 유지하면서
Pro는 Local Managed Workflow의 관리·검증 가치에 집중하고,
Cloud Sync와 Cross-device Resume 같은 고비용 기능은
future Power 후보로 늦출 수 있다.

V3는 개인용 상위 기능이 아니라
조직 Governance와 Enterprise 책임이 필요한 단계로 유지된다.
```

### Consequences

```text
최초 Pro는 Local Managed Workflow의 관리·검증 기능을 중심으로 한다.

Cloud Sync, Cross-device Resume, Cloud Backup·Restore,
Web Review, 개인 Remote Worker, 고급 자동화는
future Power 후보로 재배치한다.

Organization 공유 Worker, RBAC, Audit, SSO,
Organization Policy는 V3 경계에 남긴다.

V2 Technical Core 또는 POC 문서에 기능이 존재한다는 사실은
해당 기능이 Pro Launch에 포함된다는 의미가 아니다.
```

### Risks

```text
Commercial Tier와 Architecture Version을 분리하면
Roadmap 설명이 길어진다.

Power 후보를 열어두면 Launch 전 상품명과 가격 논의가
Product Boundary보다 앞설 위험이 있다.

Pro에서 Cloud Sync를 제외하면
Cross-device 기대가 큰 사용자에게는 가치 설명을 별도로 준비해야 한다.
```

### Non-goals

```text
Power 상품명 확정
Power 가격 확정
Power 출시 시점 확정
Trial 기간 확정
무료 Pro 사용량 확정
Remote Runtime 구현
Cloud Sync 구현
Billing Provider 선택
Organization Governance 구현
```

### Status Separation

```text
decision_accepted: true
implementation_completed: not_started
implementation_status: not_started
runtime_supported: not_verified
runtime_support_status: not_supported
fixture_passed: not_verified
fixture_status: not_verified
product_released: not_released
product_release_status: not_released
```

### Affected Documents

```text
docs/master/product-architecture-master.md
docs/product/development-harness-report.md
docs/roadmap/product-roadmap.md
docs/architecture/shared-core-and-extensions.md
```

### Supersession

```text
supersedes: []
superseded_by: []
partial_supersedes:
  - DEC-003
  - DEC-041
full_supersession: none
```

Partial Supersession 범위:

```text
DEC-003:
  remaining_valid_scope:
    - V1 / V2 / V3 제품 경계를 섞지 않는 원칙
    - V2 기능은 별도 Product Decision을 거쳐 확정한다는 원칙
    - V3는 Team Product 방향이라는 원칙
  superseded_scope:
    - V1 / V2 / V3를 Community / Pro / Team Commercial Tier와
      동일 축으로 해석하는 범위
  reason:
    - Architecture Evolution과 Commercial Packaging이 서로 다른 축이기 때문이다.
  replacement_rule:
    - V1 / V2 / V3는 Architecture Version이다.
    - Community / Signed-in Free / Pro / future Power는 Commercial Tier다.
    - future Power는 새 Architecture Version이 아니며 V3도 아니다.

DEC-041:
  remaining_valid_scope:
    - Remote Runtime Execution은 Local Invocation POC와 분리한다.
    - Local Invocation 검증 전 Remote Execution 도입 금지
  superseded_scope:
    - Remote Execution의 Product Tier 배치가 미정인 범위
  reason:
    - 개인 Remote Worker와 조직 공유 Worker는 보안·권한·사용자 가치가 다르다.
  replacement_rule:
    - 개인 Remote Worker는 future Power 후보로 검토한다.
    - 조직 공유 Worker, RBAC, Audit은 V3 Governance 경계에 남긴다.
```

Clarification:

```text
DEC-043:
  Team / Workspace / Organization Product 구현은 V3로 유지한다.

DEC-044:
  Organization Policy·RBAC·SSO는 V3 Enterprise 경계로 유지한다.

DEC-051:
  V2로 이동한 Managed 기능은 Architecture 후보이며,
  모든 V2 기능이 최초 Pro 또는 future Power Launch 범위라는 의미가 아니다.
```

### References

```text
DEC-003
DEC-041
DEC-043
DEC-044
DEC-051
docs/master/product-architecture-master.md
docs/roadmap/product-roadmap.md
docs/architecture/shared-core-and-extensions.md
```

---

## DEC-054 — Public V1에 Local Product Notice Channel을 포함한다

**Status:** accepted
**Owner:** product
**Reviewed at:** 2026-07-20

### Decision

```text
Public V1은 최소 Local Product Notice Channel을 포함한다.

목적은 향후 V2 출시, 보안, 호환성 공지를
기존 Public V1 사용자에게 터미널에서 도달시키는 것이다.

Notice는 명시적 Work-start 실행에만 부수하며
Task Artifact와 완전히 분리된다.

사용자는 개별 Notice를 dismiss할 수 있고
원격 Notice 확인 전체를 opt-out할 수 있다.
```

Notice는 다음과 동일하지 않다.

```text
자동 Update
자동 설치
자동 Login
Cloud 연결
Telemetry
Handoff Candidate
Result Basic
Task Context
```

### Rationale

```text
Public V1은 Cloud-independent 제품이므로
Control Plane을 통한 사용자 도달 경로가 없다.

Release Page 확인에만 의존하면
V2 출시와 보안 공지가 기존 사용자에게 도달하지 않는다.

공지 도달 경로 부재는 무료 오픈소스 상품의
운영상 결함이지 선택 가능한 편의 기능이 아니다.

Work-start는 사용자가 명시적으로 실행하는
유일한 정기 진입점이므로 최소 비용의 도달 지점이다.
```

### Constraints

```text
제품 핵심 기능은 Network 없이 정상 동작한다
Notice 관련 모든 실패는 fail-open이다
사용자 작업, Repository, Task, Artifact 데이터를 전송하지 않는다
자동 Update, 자동 설치, 자동 Login을 수행하지 않는다
Notice는 새 Workflow State를 만들지 않는다
Notice는 Human Gate를 추가하거나 완화하지 않는다
상주 Daemon, Scheduler, OS Service를 요구하지 않는다
```

### Consequences

```text
Public V1 P0 Release 요구에 Notice Contract 완료와
Notice Fixture 통과가 추가된다

Public Documentation에 Notice 목적, 전송 범위,
Network Metadata 노출, Opt-out 방법을 명시해야 한다

Work-start를 실행하지 않는 사용자에게는 공지가 도달하지 않는다
이 제한은 Known Limitation으로 문서화한다
```

### Relation to DEC-001

```text
DEC-001의 `V1은 Cloud 없이 완결된다`를 대체하지 않는다.

Cloud 없이 완결
= 제품 핵심 기능이 Network 없이 동작

Notice
= 선택적, fail-open, opt-out 가능한 읽기 전용 부가 경로

Notice가 실패하거나 opt-out돼도
V1 Workflow 전체가 완료 가능하므로 DEC-001 조건은 유지된다.
```

Notice는 Cloud Account, Auth, Entitlement, Control Plane을 도입하지 않는다.

### Affected Documents

```text
docs/contracts/product-notice-contract.md
docs/contracts/work-start-contract.md
docs/product/v1-completion-criteria.md
docs/roadmap/product-roadmap.md
docs/master/product-architecture-master.md
docs/architecture/local-cloud-human-boundary.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-055 — Runtime-readable Version Source와 SemVer-clean Public Release Tag를 채택한다

**Status:** accepted
**Owner:** product
**Reviewed at:** 2026-07-20

### Decision

```text
제품 Runtime이 읽을 수 있는 canonical Version Source를 둔다.

Public Stable Release Tag는 SemVer-clean 형식을 사용한다.

Public V1 정식 공개 Tag는 v1.0.0이다.

설명 문구는 Tag 접미사가 아니라
Release Title과 Release Notes에 기록한다.
```

Version Source의 위치와 파일 형식은 Product Worker 범위다.

이 Decision은 요구사항과 형식 제약만 확정한다.

### Rationale

```text
Notice Audience Match는 Local SemVer 비교로 판정한다.

Runtime이 자신의 Version을 읽지 못하면
Audience Match를 수행할 수 없고,
Unknown을 Match로 추정하는 것은 금지되므로
Notice가 영구히 표시되지 않는다.

제품 Repository 최상위의 version.md는 Roadmap 성격 문서이며
Runtime이 읽는 Version Source가 아니다.

현재 제품 Repository의 Release Tag는 모두 설명 접미사를 가진다.

v0.6.0-search-backend-pilot 형태의 Tag는
SemVer에서 `-search-backend-pilot`이 prerelease 식별자로 해석되므로
Stable Release 비교에서 v0.6.0보다 낮게 정렬된다.

설명을 Tag에 넣는 관행은
Version 비교 의미를 손상시킨다.
```

### Evidence

```text
관찰 대상: oh-my-ai 제품 Repository
관찰 시점: 2026-07-20
관찰 방법: git tag 목록 및 최상위 파일 확인

관찰 결과:
- 최상위 version.md 존재
- docs/ 하위에 Runtime Version Source 없음
- Tag 7건 모두 설명 접미사 포함
  (v0.1.0-control-plane ~ v0.6.0-search-backend-pilot)
- 설명 접미사 없는 Stable Tag 없음
```

이 관찰은 Foundation Worker가 Product Repository를 읽어 확인한 사실이다.

Version Source 신설 위치와 형식은 Product Worker가 확정한다.

### Constraints

```text
Version Source는 Runtime이 Network 없이 읽을 수 있어야 한다
Version Source와 Roadmap 문서를 혼용하지 않는다
Public Stable Tag에 설명 접미사를 붙이지 않는다
Prerelease 표기는 실제 prerelease에만 사용한다
Version 판독 실패를 Match로 추정하지 않는다
```

### Consequences

```text
V1 Completion Criteria §31의 미결정 항목
`V1 Release Version`이 v1.0.0으로 확정된다

Notice Audience Match 구현의 선결 조건이 해소된다

기존 설명형 Tag는 유지하되
Public Stable Release Tag 규칙에서 제외한다
```

### Open

```text
Version Source 파일 경로와 형식
Version Source와 Package Metadata의 동기화 방식
Prerelease Tag 운영 규칙
```

위 항목은 Product Worker가 별도로 확정한다.

### Affected Documents

```text
docs/contracts/product-notice-contract.md
docs/product/v1-completion-criteria.md
docs/roadmap/product-roadmap.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-062 — Automatic Next-session Handoff Rehydration을 Public V1.x P0로 채택한다

**Status:** accepted_with_constraints
**Owner:** product
**Decision scope:** product
**Implementation status:** not_verified
**Reviewed at:** 2026-07-27

`accepted_with_constraints`는 Product Decision 상태이며, 이 변경이 `main`에 Merge된 후
canonical 효력을 갖는다. Merge 전 Branch 기록은 canonical main 반영을 의미하지 않으며,
Merge 이후에도 이 Status만으로 구현 완료나 Runtime 지원을 증명하지 않는다.

### Decision Scope

```text
Scope in:
- Public V1.x P0의 Automatic Next-session Handoff Rehydration
- 안전한 Pending Candidate 연결 조건과 Manual Resume fallback
- Candidate 경계와 전달 성공 표현의 제품 기준

Scope out:
- State 파일 경로·Schema
- Worktree Identity 알고리즘
- Lock·Atomic Claim·Claim Timeout·Crash Recovery·TTL
- Runtime Adapter 구조·Hook Source·Generated Cascade·Contract Schema
- Runtime Invocation과 새 세션 생성
- README 지원 주장과 oh-my-ai 구현
```

### Decision

```text
Automatic Next-session Handoff Rehydration
= Public V1.x P0
= 권장 공개 버전 v1.1.0

이 기능은 Context Checkpoint Guard보다 우선한다.
Harness는 사용자가 생성·전환한 새 세션에 안전한 Candidate를 연결할 수만 있다.
새 세션 생성과 UI 전환은 사용자 책임이다.
```

### User Consent

명확한 실행 의도만 Pending Handoff 생성 동의다.

```text
허용 예:
- $handoff ...
- 다른 세션으로 넘겨줘
- 이 작업을 새 세션으로 Handoff 해줘

실행 동의가 아님:
- 애매한 언급
- 기능 질문
- 문서 문자열
- Synthetic Event
```

### Candidate Artifact

Raw Transcript가 아닌 정제된 Candidate만 저장한다.

```text
최소 내용:
- Source Session
- Repository
- Worktree
- Goal
- Completed
- Open Issues
- Verification
- Do Not Touch
- Next Action
- Status: candidate

저장 금지:
- Raw Transcript
- Raw Tool Output
- Secret
- Token
- Credential
- 환경변수 원문
```

### Automatic Linking Conditions

다음을 모두 확인할 수 있을 때만 자동 연결한다.

```text
- 같은 Repository
- 같은 Worktree
- source_session_id와 다른 current_session_id
- 두 Session ID 모두 확인 가능
- Pending이 정확히 1개
- Candidate 미만료
- Runtime·Hook 지원 확인
```

Unknown은 Supported로 추정하지 않는다.

Pending이 2개 이상이면 최신 Candidate, 유사 Goal, 생성 시각을 기준으로도 임의 선택하지 않는다.

### Candidate Boundary and Delivery Truthfulness

자동 연결된 내용은 Durable Fact가 아니다. 새 세션은 다음을 다시 확인해야 한다.

```text
Branch
HEAD
Working Tree
실제 파일 상태
완료 주장
검증 결과
```

다음만으로 전달 성공으로 표현하지 않는다.

```text
Artifact 생성
Claim
Hook 호출
Context 출력 시도
Manual Resume 안내
```

대상 세션에서 Candidate를 사용할 수 있다는 근거가 있어야 성공으로 표현할 수 있다.
Runtime Adapter별 성공 확인 방식은 기술 설계로 미룬다.

### Manual Resume Fallback

다음 경우 Manual Resume를 제공한다.

```text
Hook 비활성
Runtime 미지원
Session ID 확인 불가
Repository·Worktree 불일치
Multiple Pending
State 손상
Artifact 만료
Claim·전달 실패
전달 성공 확인 불가
```

### Constraints

Handoff만으로 다음을 수행하지 않는다.

```text
작업 파일 수정
Shell
Git 변경
Worker 실행
Commit·Push·PR 변경
새 세션 생성
codex resume
codex fork
Runtime Invocation
Result 자동 회수
Project Context 자동 Promotion
```

```text
Decision Accepted
≠ Implementation Completed
≠ Fixture Passed
≠ Cross-session E2E Passed
≠ Runtime Supported
```

### Rationale

```text
수동 전달만으로는 세션 전환 때 Candidate가 유실되거나 재사용되지 않는 문제가 남는다.
그러나 Managed Session Linking이나 Runtime 실행을 도입하지 않고도,
명시적 동의와 검증 가능한 조건 아래 Candidate 연결을 제공할 수 있다.
조건을 확인할 수 없으면 자동화를 추정하지 않고 Manual Resume로 돌아간다.
```

### Consequences

```text
Public v1.0.0 Baseline의 기본 전달 방식은 Manual Copy/Paste였다.
Public v1.1.0 Delta Gate에서는 Automatic Rehydration이 기본 목표이고,
Manual Resume는 자동 연결 불가 시 fallback이다.
Managed SessionBinding, Session Graph, Runtime Invocation은 후속 범위로 유지한다.
구현·Fixture·Cross-session E2E는 not_verified 상태를 유지한다.
v1.0.0의 완료 상태와 Tag·Release는 이 Decision으로 소급 변경하지 않는다.
```

### Affected Documents

이 PR에서 직접 정렬하는 문서:

```text
docs/product/v1-completion-criteria.md
docs/roadmap/product-roadmap.md
```

후속 정렬이 필요한 문서:

```text
docs/contracts/handoff-basic-contract.md
docs/contracts/runtime-capability-contract.md
docs/testing/v1-fixture-plan.md
docs/handoffs/README.md
oh-my-ai product repository README
oh-my-ai Runtime Capability documentation
```

후속 문서는 이 PR에서 수정하지 않는다. PR 1·PR 2 또는 별도 Contract PR에서
DEC-062의 Product Boundary와 정렬한다.

### Supersession

```text
supersedes: []
superseded_by: []
partial_supersedes:
  - DEC-051
full_supersession: none
```

### Partial Supersession

```text
DEC-051 remaining_valid_scope:
- Local-only Artifact Workflow
- Human-controlled Delegation
- 사용자가 새 세션 생성
- Runtime 자동 Invocation 금지
- Worker 자동 실행 금지
- Result 자동 반환·승격 금지
- Candidate와 Human Review
- Manual Resume fallback

DEC-051 superseded_scope:
- Manual Copy/Paste만 Public V1 P0 전달 방식이라는 범위
- Automatic Prompt Delivery 전체를 V2로 분류한 범위
- 지원 Runtime에서도 Product가 Candidate 연결을 하지 않는다는 범위
```

### Related Decisions

```text
DEC-010: Structured Handoff와 Human Review 유지
DEC-012: Durable Context Promotion 분리
DEC-013: Session ID는 Managed Entity가 아님
DEC-021: Unknown이면 자동 연결 금지
DEC-029: Secret 원문 미저장
DEC-030: Positive·Negative Fixture 요구
DEC-040: Managed SessionBinding deferred 유지
DEC-051: Partial Supersession
```

### Implementation and Verification

```text
implementation_completed: not_verified
fixture_passed: not_verified
cross_session_e2e: not_verified
runtime_supported: not_verified
```

---

## DEC-063 — Context Checkpoint Guard C-lite를 post-v1.0 Public V1.x Gate로 채택한다

**Status:** accepted_with_constraints
**Owner:** product
**Decision scope:** product / contract
**Implementation status:** not_verified
**Reviewed at:** 2026-07-28

`accepted_with_constraints`는 Foundation Product Decision 상태다. 이 변경이 `main`에 Merge된 후
canonical 효력을 갖지만, Merge만으로 Product 구현·Runtime Hook 지원·Fixture Pass를 증명하지 않는다.

### Decision Scope

```text
Scope in:
- Work-start 비의존 Context Checkpoint 검토 기회
- Activity Signal과 Context Significance 분리
- C-lite 상태·Human Review 결과·Checkpoint Epoch
- 초기 Trigger, Scope 격리, 중복 알림 억제
- 최소 Metadata, Privacy, Fail-open
- project-context와 handoff-prompt 책임 경계
- DEC-062보다 선행하는 Runtime data-flow Capture Gate
- Product 구현 PR이 따라야 할 FX-CCG Fixture 계약

Scope out:
- Product Runtime·Hook·State 구현
- Transcript Capture·모델 호출·자동 요약
- 자동 Durable Context Promotion
- DEC-062 Product 구현과 Managed Session Linking
- Cloud Sync·Telemetry·Daemon·Scheduler
```

### Context

```text
현재 Work-start와 Structured Handoff 흐름은
명시적으로 해당 Entry를 사용한 작업의 Candidate를 보존할 수 있다.

그러나 사용자가 Work-start나 Handoff 없이
설계·수정·Decision·Risk 발견·검증·PR 작업을 수행하면
Durable Project Context 갱신 필요 여부를 검토할 경계가 없다.

DEC-062는 이미 존재하는 Pending Handoff Candidate를
다음 Session에 안전하게 연결하는 문제를 다룬다.
Pending Candidate가 만들어지기 전의 Context 누락은 DEC-062 범위가 아니다.
```

### Decision

```text
Context Checkpoint Guard C-lite
= post-v1.0 Public V1.x Gate
= Work-start 실행 여부와 무관하게
  인식 가능한 작업 활동이 있으면
  안전한 경계에서 Context 갱신 필요 여부를 사용자가 검토할 기회

Guard
≠ Context 자동 저장
≠ Context Significance 자동 판정
≠ Handoff Artifact 생성
```

Public `v1.0.0` Baseline의 완료 상태, Tag와 Release Criteria는 변경하지 않는다.
Product 구현 버전은 DEC-062의 Public `v1.1.0` 우선순위를 침해하지 않는
post-v1.0 V1.x Release Planning에서 확정한다.

### Activity and Significance

```text
Activity Signal
= 작업 활동이 있었다는 Adapter 관찰

Context Significance
= Durable Context에 남길 내용이 있는지에 대한 사용자 판정
```

Activity Signal 후보:

```text
파일 변경
검증 실행
oh-my-ai가 인식한 Commit·PR 관련 작업
명시적 Design·Decision marker
Handoff 요청
oh-my-ai가 관리하는 Session 종료
```

모든 Shell·Git·IDE·OS 활동을 전역 감시하지 않는다. 실제 Claude Code·Codex Adapter가
제공하는 Hook Surface만 사용하며 Runtime별 비대칭을 허용한다.

### C-lite State and Human Outcomes

Workflow 상태:

```text
clean
= 현재 Epoch에 검토를 요구하는 인식된 Signal 없음

review_needed
= Signal이 있어 Context 반영 여부를 사용자가 검토해야 함
```

Human Review 결과:

```text
checkpointed
= 사용자가 Context 갱신을 승인·완료하고 확인

no_update
= 사용자가 검토 후 Context 갱신 불필요를 선택
```

`checkpointed`와 `no_update`는 자동 판정 상태가 아니다. 결과가 기록되면 현재 Epoch를
해결하고 다음 Epoch를 `clean`으로 시작한다.

State 읽기 실패나 Hook 미지원은 `clean`으로 거짓 판정하지 않는다. `availability: unavailable`은
Workflow 상태를 늘리지 않는 별도 진단 축이며 fail-open과 Manual fallback을 선택하는 데만 사용한다.

### Trigger and Handoff Decision Gate

초기 Trigger 우선순위:

```text
1. Structured Handoff Candidate 생성 전
2. oh-my-ai가 관리하는 Session 종료 경계
3. oh-my-ai가 인식할 수 있는 PR·Merge 전 경계
```

SessionEnd는 종료를 차단하거나 Human Review를 기다리는 Gate가 아니다. 동일 Repository·Worktree의
prior unresolved Epoch는 다음 지원 Session 또는 review surface에서 one-time diagnostic으로만
안내하며 자동 해결·Context 저장·Handoff 생성·DEC-062 Pending 전환을 하지 않는다. 상세 불변조건은
`docs/contracts/context-checkpoint-guard-contract.md`가 소유한다.

`review_needed`인 Handoff는 기본적으로 Hard Block하지 않는다.

```text
경고
→ Human Decision Gate
→ Context Checkpoint | no_update | Manual Handoff 계속
```

기본 선택과 자동 선택은 없다. 독립적인 Secret·Execution Policy 위반이 Hard Block을
요구할 수 있으나, 그 차단은 Guard 상태 때문이 아니다.

### Scope, Epoch, and Duplicate Suppression

상태는 최소 다음 Scope를 분리한다.

```text
Repository Identity
Worktree Identity
Runtime
Session Identity
Checkpoint Epoch
```

Checkpoint Epoch:

```text
마지막 checkpointed 또는 no_update 이후
다음 Human Review 결과 전까지의 작업 구간
```

다른 Repository나 Worktree 상태를 재사용하지 않는다. 이전 Session의 미해결 상태를
새 Session의 현재 상태로 자동 복사하지 않는다. 동일 Scope의 one-time diagnostic을 위한
최소 unresolved 참조만 별도로 보존할 수 있다. 동일 Repository Hash, Worktree Hash,
Runtime, Session Hash, Epoch ID, Boundary Kind에서 마지막 알림 이후 새 Activity Signal이
없으면 반복하지 않는다. 새 Signal 뒤의 다음 지원 Boundary에서는 한 번만 다시 검토한다.
`checkpointed` 또는 `no_update` 이후 실제 새 Signal은 새 Epoch에서 다시 `review_needed`가 될 수 있다.

### Privacy

허용 Metadata:

```text
Repository·Worktree 식별용 Local Hash
Runtime
Session Hash
Epoch ID
Activity Signal 종류
최초·최근 Activity 시각
Checkpoint 상태
마지막 알림 Boundary·시각
Human Review 결과·해결 시각
Promotion Source Reference
Availability
```

기본 저장 금지:

```text
Prompt 원문
AI 응답 원문
파일 내용
Code Diff
Raw Tool Output
Git Remote 원문
절대 경로 원문
Secret·Token·Credential·환경변수 원문
```

### Fail-open

```text
State 읽기 실패
Hook 미지원
손상된 State
Repository·Worktree 식별 실패
Context Candidate 생성 실패
```

State write·Atomic rename·Schema, Session Identity, Hook 실행과 중복·동시 Event 처리 실패도
canonical Contract의 fail-open 범위에 포함한다. 위 실패는 코드 작업·Session 종료·Handoff·PR·Merge를
차단하지 않는다. 자동 저장·자동 Promotion은 수행하지 않고, 가능하면 Manual Context Checkpoint를
안내한다. 실패를 `clean`, `checkpointed`, `no_update` 또는 성공으로 표현하지 않는다.

### Responsibility Boundary

```text
project-context
= Human-confirmed Durable Project Context
= CREATE / UPDATE / CONTEXT CHECKPOINT

handoff-prompt
= Task-scoped Structured Handoff Candidate

Context Checkpoint Guard
= 검토 필요 상태 감지
= project-context Checkpoint 흐름 연결
≠ 새 Handoff Artifact
```

### DEC-062 Relationship

두 기능은 별도다.

```text
작업 활동
→ review_needed
→ SessionEnd advisory 최소 상태 보존
→ 다음 Session one-time diagnostic
→ Human Review
→ checkpointed / no_update
→ 필요 시 Handoff Candidate 생성
→ Pending 등록
→ DEC-062 Next-session Rehydration
```

One-time diagnostic은 미해결 Context 검토의 다음 기회이며 Pending Handoff Candidate 연결이 아니다.
DEC-062의 Product delivery priority, Public `v1.1.0` Gate, Pending Candidate 연결 조건과
Manual Resume fallback은 변경하지 않는다. DEC-063의 선행 관계는 Runtime data-flow의
Capture Gate 순서이며 DEC-062를 supersede하지 않는다.

### Consequences

```text
Work-start 없이 발생한 활동도 Context 검토 대상이 될 수 있다.
Human Review 없이는 Durable Context가 바뀌지 않는다.
Adapter는 관찰 가능한 Signal만 정직하게 지원한다.
Product 구현 PR은 FX-CCG Fixture와 Runtime별 Evidence를 제공해야 한다.
Foundation Merge 후 Product 구현 착수가 가능하지만 구현 완료로 표기하지 않는다.
```

### Affected Documents

```text
docs/contracts/context-checkpoint-guard-contract.md
docs/contracts/README.md
docs/product/v1-completion-criteria.md
docs/testing/v1-fixture-plan.md
docs/decisions/decision-log.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

### Implementation and Verification

```text
implementation_completed: not_verified
fixture_passed: not_verified
manual_e2e: not_verified
runtime_supported: not_verified
```

---

# Part II. Architecture Decisions

## DEC-005 — Shared Platform과 Domain Extension 책임을 분리한다

**Status:** accepted
**Owner:** architecture
**Reviewed at:** 2026-07-15

### Decision

```text
Shared Platform
= Domain-neutral Contract와 공통 Orchestration 경계

Development Extension
= Repository·Worktree·Diff·Runtime Adapter 기반 실행

Finance Extension
= Lens·PolicyGuard·Journal·Review Domain
```

현재 public `oh-my-ai` Repository는:

```text
Development Extension의 Local CLI / Runtime 구현
≠ 전체 Shared Platform의 물리적 Owner
≠ Finance Extension의 물리적 Owner
```

### Rationale

```text
공통 Contract와 Domain 실행 모델을 분리해야
Development와 Finance가 서로의 Repository·Data Model에 종속되지 않는다.
```

### Constraints

```text
Shared Core는 최소 Vocabulary와 Contract만 소유
공통 DB·Service·Domain Model 강제 금지
```

### Consequences

```text
Extension별 구현과 Repository는 독립적으로 발전할 수 있다.
```

### Affected Documents

```text
docs/architecture/shared-core-and-extensions.md
docs/roadmap/product-roadmap.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-006 — Finance Extension은 Development V2 전체 완료에 종속되지 않는다

**Status:** accepted
**Owner:** architecture
**Reviewed at:** 2026-07-15

### Decision

```text
Finance Contract와 Knowledge Architecture 작업은
Development Harness V2 전체 완료를
선결 조건으로 요구하지 않는다.
```

Finance는 다음 Development 실행 모델을 Domain Contract에 상속하지 않는다.

```text
Repository
Branch
Worktree
Diff
Writer Lease
Agent Process
```

### Rationale

```text
Finance Domain은 Lens·PolicyGuard·Journal·Review 중심이며
Development의 Repository 실행 모델과 책임 구조가 다르다.
```

### Constraints

```text
Shared Core의 최소 Contract와 Safety Vocabulary만 공유한다.
```

### Consequences

```text
Finance 문서와 Domain 설계는 독립적으로 진행할 수 있다.
```

### Affected Documents

```text
docs/architecture/shared-core-and-extensions.md
docs/product/finance-harness-report.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-007 — Local·Cloud·Human 권한 경계를 분리한다

**Status:** accepted
**Owner:** architecture
**Reviewed at:** 2026-07-15

### Decision

```text
Local:
- Raw Context
- Source Code
- Secret
- Runtime Execution
- Local Artifact

Cloud 전송 가능 후보:
- 최소 Metadata
- Human-reviewed Artifact
- Candidate
- 명시적 정책에 따른 Product Domain Data

Full Context 전송:
- 명시적 Opt-in 필요

Cloud Candidate:
- Canonical Truth가 아님

Human:
- Scope
- 전송
- 실행
- Result
- Promotion
- Retention
  의 최종 권한 유지
```

### Rationale

```text
제품 확장성과 개인정보·소스코드 안전을 동시에 유지해야 한다.
```

### Constraints

```text
V1에서는 Cloud 전송 구현 없음
Raw Context와 Secret은 Local 유지
```

### Consequences

```text
V2·V3 Cloud 기능도 이 경계를 완화하려면 별도 Decision이 필요하다.
```

### Affected Documents

```text
docs/architecture/local-cloud-human-boundary.md
docs/roadmap/product-roadmap.md
docs/poc/v2-local-invocation-poc.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-057 — Shared Identity와 Shared Commerce의 논리적 책임 경계를 분리한다

> **2026-10-13 scoped replacement: DEC-073.** Product Membership의 Shared Commerce 소유 표현만 ADR-0024로 부분 대체한다. 제품별 Membership은 Product 소유이며 Identity/Commerce 독립 경계는 유지한다.
> 아래 본문은 당시 승인 기록이며 부분 대체된 Provider/Ownership을 현재 기준으로 적용하지 않는다.

**Status:** accepted_with_constraints
**Owner:** architecture
**Decision type:** architecture
**Decision scope:** architecture
**Decision date:** 2026-07-23
**Implementation status:** not_started
**Reviewed at:** 2026-07-23

### Decision

```text
V1 Local OSS는 로그인·결제·외부 Cloud 서비스 없이 완결한다.

Shared Identity
= Account·Credential·Authentication·Token·Session

Shared Commerce
= Product Membership·Subscription·Billing·Payment·Entitlement·Quota

Shared Identity와 Shared Commerce는 동급의 독립 논리 경계다.

Dev Harness Cloud
= Workspace·Project·Execution·Approval·Harness Policy·Cloud History
```

Accepted 범위는 논리적 책임과 의존 방향이다.

### Constraints

```text
Identity·Commerce의 물리 Server·Repository·Database·Deployment는 승인하지 않는다.
실제 복수 소비자와 운영상 필요가 생긴 뒤 물리 분리를 검토한다.
V1에 Identity·Commerce 의존을 도입하지 않는다.
기존 V2 Personal Managed Workflow 정의를 변경하지 않는다.
Workspace·Organization의 V3 배치를 변경하지 않는다.
```

### Deferred

```text
Identity·Commerce 물리 구현과 배포 시점
Repository와 Database 분리
JWT·JWKS 상세
결제 Database Schema와 PG Provider
서비스 간 이벤트
Kubernetes 구성
```

### Consequences

```text
Payment와 Entitlement를 Identity 책임으로 해석하지 않는다.
Development Harness는 제품 도메인 책임을 외부 공통 플랫폼에 넘기지 않는다.
논리 경계 기록만으로 새 Service나 Repository를 생성하지 않는다.
기존 V1/V2/V3 Roadmap과 Accepted Decision은 유지한다.
```

### Affected Documents

```text
docs/adr/ADR-0012-shared-identity-commerce-boundary.md
docs/architecture/repository-service-boundaries.md
docs/decisions/decision-log.md
```

### Supersession

```text
supersedes: []
superseded_by:
- DEC-073 (partial; scope described above)
- DEC-067 (Shared Identity physicalization 미승인과 시점 deferral 범위만)
```

Identity·Commerce 독립 논리 경계, Commerce deferral, V1 독립성과 물리화 Trigger
원칙은 계속 유효하다.

---

## DEC-058 — 목표 Deployment Unit과 PostgreSQL 데이터 소유권 경계를 정의한다

**Status:** accepted_with_constraints
**Owner:** architecture
**Decision type:** architecture
**Decision scope:** architecture
**Decision date:** 2026-07-23
**Implementation status:** not_started
**Reviewed at:** 2026-07-23

### Decision

```text
Target Deployment Units
= Carelog CRM Server
+ Finance Harness Server
+ Dev Harness Cloud Server
+ AI Runtime Server
+ Shared Platform Server
   - Identity Module
   - Commerce Module
   - Audit Module
```

초기 PostgreSQL은 하나의 물리 Cluster를 공유할 수 있다.

```text
carelog_db
finance_db
dev_cloud_db
ai_runtime_db
shared_platform_db
  - identity schema
  - commerce schema
  - audit schema
```

Deployment Unit과 Shared Platform Module별로
데이터 Source of Truth와 Migration 소유권을 분리한다.

### Constraints

```text
목표 Deployment Unit은 즉시 구현 승인이 아니다.
V1 Local Core는 Shared Platform과 Cloud AI Runtime 없이 완결한다.
Dev Harness Cloud는 실제 Cloud 기능 개발 시점까지 구현을 유예한다.
Commerce는 실제 유료화 전까지 구현을 유예할 수 있다.
Audit는 Shared Platform 내부 Module이며 별도 Server로 분리하지 않는다.
Cross-service Foreign Key와 OLTP Cross-service JOIN을 금지한다.
다른 서비스 Database 직접 접속을 금지한다.
기존 V2/V3 Roadmap을 변경하지 않는다.
```

### Audit Boundary

```text
Product / Service
= Domain Audit Event 의미와 생성 시점

Shared Platform Audit Module
= 선택적 중앙 보관·조회·보존정책
```

서비스별 Local Outbox를 사용할 수 있으며,
Shared Audit API의 업무 Transaction 내 동기 호출을 강제하지 않는다.

### Deferred

```text
실제 Server·Repository·Database·Deployment 생성
Dev Harness Cloud 구현 시점
Commerce 구현 시점
중앙 Audit 활성화 시점
별도 PostgreSQL Cluster 분리 시점
JWT·결제·Prompt·Event Broker·분산 Transaction 상세
```

### Consequences

```text
Shared Platform은 하나의 Deployment Unit이면서
Identity·Commerce·Audit의 코드·데이터·Migration 경계를 유지한다.

다른 서비스 데이터는 API·Token Claim·Event·Projection으로 소비한다.
Cross-product 분석은 별도 Read Model 또는 ETL 경로를 사용한다.
Audit Event는 Domain Entity의 물리 FK 대신 opaque identifier를 저장한다.
```

### Affected Documents

```text
docs/adr/ADR-0013-target-deployment-and-data-boundaries.md
docs/architecture/repository-service-boundaries.md
docs/architecture/README.md
docs/decisions/decision-log.md
```

### Supersession

```text
supersedes: []
superseded_by:
- DEC-060 (Shared Platform Server 명칭 및 물리 그룹 파생 명칭 범위만)
- DEC-067 (Gateway·Identity physicalization 미승인과 Audit 영구 비분리 해석 범위만)
- DEC-069 (PostgreSQL placement: multiple logical databases vs one application database with schema namespaces only)

DEC-069은 DEC-058의 역사적 기록 전체를 대체하지 않으며, PostgreSQL placement 표현에
한해서만 현재 Target을 명확히 한다. Module·Data·Schema·Migration Ownership과
no cross-service DB/FK/JOIN 원칙은 계속 유효하다.
```

ADR-0012와 DEC-057의 논리 경계를 유지하며 이를 supersede하지 않는다.
Module·Data·Schema·Migration Ownership, no cross-service DB/FK/JOIN, Commerce
deferral과 Audit의 현재 미구현 상태는 계속 유효하다.

---

## DEC-056 — Notice는 Cache-first Display와 비차단 One-shot Refresh로 분리한다

**Status:** accepted
**Owner:** architecture
**Reviewed at:** 2026-07-20

### Decision

```text
1. Work-start 명시 실행 시 Local Cache Snapshot을 읽는다
2. 시작 시 Cache에 존재한 활성 Notice만 현재 출력 말미에 표시한다
3. Cache가 stale이면 비차단 one-shot Refresher를 실행한다
4. Remote 결과를 현재 실행 출력에 삽입하지 않는다
5. 새로 받은 Notice는 다음 Work-start부터 표시한다
6. Refresher는 Cache만 갱신하고 별도 사용자 출력을 생성하지 않는다
7. 모든 Notice 실패는 Work-start exit code와 Artifact 생성에 영향이 없다
```

모듈 경계:

```text
Local Product Services
└─ Notice Module
   ├─ read_for_display
   ├─ select_active_notice
   ├─ render_notice
   └─ refresh_if_stale
```

Work-start는 통합 인터페이스만 알며 다음을 소유하지 않는다.

```text
GitHub Manifest URL
Manifest Schema 세부 구조
Lock 구현
Atomic Write 구현
Cache 파일 내부 구조
향후 Cloud API
```

Network, Refresh, Notice 표시가 발생하지 않는 경로:

```text
UserPromptSubmit Hook
Natural Suggestion
Synthetic Event
Worker Session
Result Basic 생성
기본 Doctor 실행
기본 setup.sh 실행
```

### Rationale

```text
동기 조회 후 즉시 표시하면
Work-start 소요 시간과 출력이 Network 응답에 종속돼
실패 격리와 출력 결정성이 동시에 깨진다.

상주 Daemon은 공지 최신성은 높지만
Public V1을 상주 Process 요구 제품으로 만들고
OS별 등록·해제·잔존물 비용을 발생시킨다.

Cache-first 분리는 새 Notice 도달을
최소 1회 실행만큼 지연시키는 대신
실패 격리, 출력 결정성, 상주 Process 부재를 모두 확보한다.

제품 공지는 초 단위 최신성이 필요한 데이터가 아니므로
지연은 지불 가능한 비용이다.
```

상세 대안 비교는 ADR-0011이 소유한다.

### Constraints

```text
Refresh는 Work-start Core 실행 이후에 시작한다
Work-start는 Refresher 종료를 기다리지 않는다
Refresh 실패는 기존 정상 Cache를 보존한다
Refresher는 Scheduler, Cron, OS Service를 등록하지 않는다
Manifest Cache와 User Choice State는 다른 저장 영역에 둔다
Cache와 State 갱신은 atomic write로 수행한다
Concurrent Refresh는 Local Lock으로 중복을 방지하며 대기하지 않는다
```

### Consequences

```text
Notice Fixture가 Network Mock 없이
Cache 파일 상태 조작만으로 결정적으로 재현된다

Notice Source가 향후 변경돼도
Work-start Contract를 변경하지 않는다

Stale Lock과 Cache 경로 반복 삭제가 새 운영 위험으로 추가된다
```

### Affected Documents

```text
docs/adr/ADR-0011-local-product-notice-channel.md
docs/contracts/product-notice-contract.md
docs/contracts/work-start-contract.md
docs/architecture/local-cloud-human-boundary.md
docs/testing/v1-fixture-plan.md
```

### References

```text
ADR-0011
DEC-054
DEC-055
DEC-001
DEC-051
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-059 — Backend Service Foundation 명칭을 확정하고 Carelog를 Repository 지도에 등록한다

**Status:** accepted
**Owner:** architecture
**Reviewed at:** 2026-07-26

### Decision

```text
1. DEC-005의 "Shared Platform" 용어는 그대로 유지한다.
   Shared Platform = oh-my-ai의 Domain-neutral Contract / Shared Core 경계.

2. MSA Backend 공통 Architecture/Contract 문서군의 canonical 명칭은
   "Backend Service Foundation"이다. 이 문서군은 "Shared Platform"이라는
   이름을 사용하지 않는다.
   대상: 서비스 경계, DB 소유권, 서비스 통신, 분산 정합성,
   JWT Claim 계약, Event Envelope.
   Canonical 위치:
     docs/architecture/backend-service-foundation/
     docs/contracts/backend-service-foundation/

3. 인증을 담당하는 논리 서비스의 canonical 명칭은 "Shared Identity"다.
   `identity-platform`(docs/architecture/repository-service-boundaries.md
   §7.4)은 확정된 Repository 명칭이 아니라 기존 목표 Repository 지도상의
   후보 명칭으로 취급한다. 실제 Repository 이름은 물리 분리 결정 시
   별도로 확정한다.

4. Carelog를 docs/architecture/repository-service-boundaries.md의
   목표 Repository/Service 지도(§3.2, §7.7, §9, §10.5)에 등록한다.
   Carelog는 이미 존재하는 Product Service이며, 현재 Auth Phase A
   (Carelog 내부 논리 분리) 단계다. Shared Identity로의 물리 분리는
   아직 착수하지 않았다. Carelog의 현재 상태는 oh-my-ai V1/V2/V3
   Phase 1-5 물리화 타임라인(§16)과 섞지 않고 별도 현재 상태 항목으로
   기록한다.
```

### Rationale

```text
Shared Platform Foundation 문서 통합 과정에서 "Shared Platform"이라는
동일 이름이 두 문서군 — oh-my-ai 제품군의 Domain-neutral Contract 경계
(DEC-005)와 MSA Backend Architecture/Contract — 에서 서로 다른 의미로
쓰이는 용어 충돌이 발견됐다. 이름 자체를 분리하면 disambiguation 산문
없이 충돌이 원천 해소된다.

Carelog는 Auth Phase A로 이미 존재·운영 중인 Product Service이므로,
목표 Repository 지도에 없는 상태로 방치하면 문서 지도가 실제 상태를
반영하지 못한다. 다만 Carelog는 이미 존재하는 제품이라 oh-my-ai의
미래 지향적 Phase 1-5 타임라인과 성격이 달라, 같은 축에 섞으면
"아직 만들지 않은 것"과 "이미 있는데 상태만 다른 것"이 혼동된다.

identity-platform을 Shared Identity의 확정 명칭으로 조용히 굳히지
않고 후보로 유지하는 이유는, 실제 Repository 이름은 물리 분리라는
별도 사건 시점에 확정하는 것이 이 문서군 전체의 기존 원칙
("Repository 이름 변경은 가능하지만 책임 경계 변경은 별도 결정이
필요하다")과 일치하기 때문이다.
```

### Constraints

```text
Backend Service Foundation 문서(서비스 경계, DB 소유권, 통신,
분산 정합성, JWT, Event Envelope 5+2개 문서)는 Draft 상태를 유지한다.
Implementation completed / Runtime supported / Product released를
구현 Evidence 없이 올리지 않는다.
Carelog 등록은 신규 Repository 생성이나 Shared Identity로의
물리 분리 착수를 의미하지 않는다.
identity-platform은 후보 명칭이며 최종 Repository 이름 확정에는
별도 Decision이 필요하다.
DEC-005의 기존 내용과 Status는 이 Decision으로 변경하지 않는다.
```

### Consequences

```text
Backend Service Foundation 문서의 canonical 위치를
docs/architecture/backend-service-foundation/와
docs/contracts/backend-service-foundation/로 확정했다.

7개 Backend Service Foundation 문서의 제목·Term-scope 메타 문구를
새 명칭에 맞게 정리했다.

docs/architecture/repository-service-boundaries.md에 Carelog 항목
(§3.2, §7.7, §9, §10.5, §16 현재 상태 콜아웃, §18, §17 불변조건)을
추가했다.

docs/master/product-architecture-master.md의 §22-23 관련 서술과
§30.1에 위 관계를 반영했다.

이후 Carelog의 Shared Identity 물리 분리가 시작되면 별도 Decision과
Repository 생성 절차가 필요하다.
```

### Affected Documents

```text
docs/architecture/backend-service-foundation/README.md
docs/architecture/backend-service-foundation/service-boundaries.md
docs/architecture/backend-service-foundation/database-ownership-and-reference-policy.md
docs/architecture/backend-service-foundation/service-communication-policy.md
docs/architecture/backend-service-foundation/distributed-consistency-policy.md
docs/architecture/backend-service-foundation/documentation-ownership-and-placement.md
docs/contracts/backend-service-foundation/README.md
docs/contracts/backend-service-foundation/identity-token-contract.md
docs/contracts/backend-service-foundation/event-envelope-contract.md
docs/architecture/repository-service-boundaries.md
docs/architecture/README.md
docs/contracts/README.md
docs/master/product-architecture-master.md
README.md
```

### References

```text
DEC-005
```

### Supersession

```text
supersedes: []
superseded_by:
- DEC-067 (`identity-platform` 후보 Repository를 planned `ranikun-labs/platform-services` Target으로 확정한 범위만)
```

Backend Service Foundation 명칭, Shared Identity canonical 논리 서비스명,
Carelog 등록과 Current/Target 구분은 계속 유효하다.

---

## DEC-060 — Identity·Commerce·Audit 공동 배포 후보를 Shared Services Deployment Unit으로 구분한다

**Status:** accepted
**Owner:** architecture
**Decision type:** architecture
**Decision scope:** architecture / terminology / target-deployment-naming
**Decision date:** 2026-07-26
**Implementation status:** not_started
**Runtime support status:** not_supported
**Product release status:** not_released
**Reviewed at:** 2026-07-26

### Decision

```text
Shared Services Deployment Unit
= Shared Identity + Shared Commerce + Audit Module의
  향후 공동 물리 배포 후보

Shared Services Deployment Unit
≠ 실제 Server 이름 확정
≠ 실제 Repository 이름 확정
≠ 실제 Database 이름 확정
≠ 즉시 구현 또는 Deployment 승인
≠ Identity와 Commerce의 논리 경계 통합
```

### Rationale

```text
DEC-005의 Shared Platform은 Domain-neutral Contract / Shared Core 논리 경계다.
DEC-058의 Shared Platform Server는 Identity·Commerce·Audit의 물리 공동 배포 후보를 의미한다.
같은 용어가 서로 다른 축에서 재사용되면 검색·참조·후속 설계에서 논리 경계와 물리 배포 단위가 계속 혼동될 수 있다.
따라서 DEC-058의 Architecture 의미는 유지하면서 물리 배포 후보의 명칭 범위만 Shared Services Deployment Unit으로 부분 대체한다.
```

### Partial Supersession

```text
partial_supersedes:
- DEC-058의 Shared Platform Server 명칭 범위
- DEC-058의 Shared Platform 물리 그룹 파생 명칭 범위

replacement_rule:
Shared Platform Server
→ Shared Services Deployment Unit

Shared Platform Module (물리 그룹 의미)
→ Shared Services Deployment Unit 내부 Module

Shared Platform Audit Module (물리 그룹 의미)
→ Shared Services Audit Module
  또는 Shared Services Deployment Unit의 Audit Module

shared_platform_db
→ shared_services_db 예시명
```

`shared_services_db`는 Target Architecture 예시명이며, 실제 Database 이름이나
Provisioning을 확정하지 않는다.

```text
Shared Platform의 canonical 의미
→ DEC-005의 Domain-neutral Contract / Shared Core 경계로만 유지

Backend Service Foundation
→ DEC-059의 MSA 공통 Architecture / Contract 문서 패키지 명칭으로 유지
```

### Remaining Valid Scope

DEC-058의 다음 범위는 계속 유효하다.

- Target Deployment Unit 구성
- Identity·Commerce·Audit의 Module 분리
- Data / Schema / Migration Ownership 분리
- PostgreSQL 목표 배치 원칙
- Cross-service FK / OLTP JOIN 금지
- V1 Local Core 독립성
- 실제 물리 구현 미승인 상태

### DEC-059 Locator Corrigendum

DEC-059에서 Carelog 데이터 위치로 기록한
`repository-service-boundaries.md §10.5`는 병합 후 발생한 Locator 오류다.
정정 위치는 `repository-service-boundaries.md §10.7`이다.

이 Corrigendum은 Carelog의 의미나 DEC-059의 Architecture 결정을 변경하지 않으며,
DEC-059의 다른 본문도 대체하지 않는다.

### Constraints

```text
DEC-005 Shared Platform의 의미를 변경하지 않는다.
DEC-057 Shared Identity / Shared Commerce 독립 논리 경계를 변경하지 않는다.
DEC-059 Backend Service Foundation 명칭과 Carelog 상태 의미를 변경하지 않는다.
실제 Runtime·Repository·Database·Deployment·Release를 생성하거나 승인하지 않는다.
```

### Consequences

```text
Shared Platform은 DEC-005의 논리 Contract 의미로 유지한다.
Shared Services Deployment Unit은 Shared Identity·Shared Commerce·Audit의 공동 물리 배포 후보를 의미한다.
Identity와 Commerce의 독립 논리 경계, Module·Data·Schema·Migration Ownership 분리, PostgreSQL 배치 원칙은 유지한다.
실제 Server·Repository·Database·Deployment는 승인하지 않는다.
ADR-0013·Repository Map·Master·Roadmap 등 파생 문서의 물리 배포 명칭을 정렬한다.
DEC-059의 Carelog 데이터 Locator는 §10.5에서 §10.7로 정정하되 의미는 변경하지 않는다.
```

### Affected Documents

```text
docs/adr/ADR-0014-shared-services-deployment-unit-naming.md
docs/adr/ADR-0013-target-deployment-and-data-boundaries.md
docs/adr/README.md
docs/architecture/repository-service-boundaries.md
docs/architecture/backend-service-foundation/README.md
docs/master/product-architecture-master.md
docs/product/finance-harness-report.md
docs/roadmap/product-roadmap.md
docs/decisions/decision-log.md
```

### References

```text
ADR-0014
DEC-005
DEC-057
DEC-058
DEC-059
```

### Supersession

```text
supersedes: []
superseded_by:
- DEC-067 (Shared Services Deployment Unit을 구체 Repository·Process 미승인 후보로만 둔 범위)
```

Shared Platform 논리 경계와 물리 배포 명칭 구분, Module·Data·Migration Ownership,
구현·Runtime·Release 상태 분리는 계속 유효하다.

---

## DEC-064 — 공통 플랫폼 통신·메시징·확장 기준을 정의한다

> **2026-10-13 정책 방향 / 2026-10-19 Owner 공식 승인 (정본 PR Merge 시 효력): DEC-072.** JetStream 목표 Provider 및 내부 Job Broker 기본 해석만 ADR-0023이 부분 대체한다. Merge 전 기존 공식 권위와 HTTP/JSON·SSE·Outbox는 유지한다.
> 아래 본문은 당시 승인 기록이며 부분 대체된 Provider/Ownership을 현재 기준으로 적용하지 않는다.

**Status:** accepted_with_constraints
**Owner:** architecture
**Decision type:** architecture
**Decision scope:** backend-service-foundation / communication / messaging / scaling
**Decision date:** 2026-07-29
**Implementation status:** not_started
**Runtime support status:** not_supported
**Product release status:** not_released
**Reviewed at:** 2026-07-29

### Decision

```text
External API                = HTTP/JSON
Internal synchronous API    = Direct HTTP/JSON
AI token streaming          = SSE
Asynchronous event and job  = NATS JetStream after a concrete use case
Business Source of Truth    = PostgreSQL
Session, cache, short state = Redis
```

Gateway는 외부 Ingress와 Security Boundary이며 내부 Service 호출의
Proxy Hop으로 사용하지 않는다.

일반 Product 요청은 Shared Identity를 매번 호출하지 않고 검증된 인증
Context와 Product-owned authorization을 사용한다. Shared AI는 Provider와
제품 중립 실행 기술을 소유하고 Product는 Prompt, Workflow, Domain Policy,
Tool, Validation과 결과 반영을 소유한다.

gRPC, Kafka, Kubernetes는 서비스 수가 아니라 ADR-0015에 기록된 측정 가능한
병목과 운영 Trigger가 충족된 뒤 별도 Decision으로 검토한다.

### Rationale

```text
초기 단일 Host와 작은 운영 규모에서는 HTTP/JSON과 PostgreSQL·Redis가
운영 복잡도를 최소화한다.

비동기 Broker와 분산 운영 Platform은 실제 Use Case와 병목이 생긴 뒤
도입해야 도입 근거, 첫 Owner와 복구 절차를 함께 확정할 수 있다.

공통 선택을 Foundation에 두고 Service Repository에는 적용 상태만 두면
제품별 문서 Drift를 줄일 수 있다.
```

### Constraints

```text
현재 Runtime과 Target Architecture를 혼합하지 않는다.
NATS JetStream, gRPC, Kafka, Kubernetes의 구현·Provisioning을 승인하지 않는다.
Shared Identity와 Shared AI의 물리 추출을 승인하지 않는다.
Service별 API, Event Payload, Timeout 값과 Broker 설정을 Foundation에 복제하지 않는다.
실제 Secret, Credential, Host, IP와 Backup 위치를 Git에 저장하지 않는다.
```

### Consequences

- Backend Service Foundation이 공통 통신·메시징·확장 선택을 소유한다.
- 각 Service Repository는 실제 적용, 편차, DB·Migration과 운영 Evidence를 소유한다.
- 중요한 Event에만 Transactional Outbox를 요구하며 모든 Event에 강제하지 않는다.
- 첫 JetStream Use Case와 SSE 운영 계약은 후속 Decision이 필요하다.
- Foundation Decision 승인 후 Carelog의 중복 공통 ADR을 적용 문서로 축소해야 한다.

### Relationship

```text
clarifies:
- DEC-057 Shared Identity / Shared Commerce 논리 경계
- DEC-058 Target Deployment Unit과 PostgreSQL 데이터 소유권
- DEC-059 Backend Service Foundation canonical 위치
- DEC-060 Shared Services Deployment Unit 명칭

supersedes: []
superseded_by:
- DEC-072 (partial; scope described above)
- DEC-067 (Shared Identity physical extraction 미승인 범위만)
```

HTTP/JSON, Direct internal call, Gateway ingress, Identity 호출 제한, NATS Trigger,
Shared AI/Product 경계와 gRPC·Kafka·Kubernetes deferral은 계속 유효하다.

### Affected Documents

```text
docs/adr/ADR-0015-platform-communication-messaging-scaling.md
docs/adr/README.md
docs/architecture/backend-service-foundation/README.md
docs/architecture/backend-service-foundation/service-boundaries.md
docs/architecture/backend-service-foundation/service-communication-policy.md
docs/architecture/backend-service-foundation/distributed-consistency-policy.md
docs/contracts/backend-service-foundation/identity-token-contract.md
docs/decisions/decision-log.md
```

### Open Questions

- 내부 Service Authentication과 Discovery
- SSE reconnect, cancellation, backpressure와 저장 정합성
- 첫 JetStream Producer·Consumer와 Subject·Retention·DLQ·Backup·Restore
- Provider-neutral RAG·Embedding·Vector·AI Job Runtime의 상세 소유권
- Trigger 충족 시 gRPC, Kafka 또는 Kubernetes 도입 여부

### References

```text
ADR-0015
DEC-057
DEC-058
DEC-059
DEC-060
RPL-20
```

---

## DEC-065 — Jira·Git·Confluence·AI Session 통합 운영 Governance를 정의한다

**Status:** accepted_with_constraints
**Owner:** governance
**Decision type:** governance
**Decision scope:** platform-foundation / work-management / ai-session
**Decision date:** 2026-07-29
**Implementation status:** not_started
**Reviewed at:** 2026-07-29

### Decision

```text
Jira
= Work Scope, State, Assignee, Priority, Dependency, Next Action

Git Canonical Docs
= Accepted Architecture, Contract, Data Ownership, Verification Criteria

GitHub
= Commit, Diff, PR, Test Evidence, Merge Commit

Confluence
= Human-readable Portfolio and System Landscape Projection

AI Session
= Temporary Working Context
```

도구 간 하나의 전역 우선순위를 두지 않고 Concern별 Canonical Owner를
사용한다. 쓰기 Session은 `One Writer Session, One Primary Jira Issue`를
따르며 Independent Review는 Read-only다.

현재 Platform Foundation Canonical Repository는
`harness-foundation-docs`다. 새 `ranikun-platform-docs` Repository는
즉시 만들지 않으며 실제 분리 Trigger가 확인되면 Rename 또는 Migration
ADR로 재검토한다.

### Rationale

```text
Tool별 책임을 분리하면 작업 상태, 승인된 Decision, Merge Evidence와
Portfolio Projection이 서로의 Source of Truth를 덮어쓰지 않는다.

Writer와 Reviewer의 권한을 분리하면 동일 Session의 자체 승인을 막고
검수된 Head만 Merge할 수 있다.

이미 ADR-0015와 DEC-064를 승인한 Repository를 유지하면
Platform Foundation Canonical의 즉시 이원화를 피할 수 있다.
```

### Constraints

```text
Jira 전역 Custom Field, Workflow, Component를 이 Decision으로 생성하지 않는다.
Confluence Page를 이 Decision으로 생성하거나 수정하지 않는다.
AI Model을 Jira Assignee 또는 Architecture Approver로 사용하지 않는다.
Merge 전 Primary Jira Issue를 완료하지 않는다.
수행하지 않은 Verification을 PASS로 기록하지 않는다.
완료된 과거 Issue 전체를 일괄 Backfill하지 않는다.
Proposed·Draft Supporting Architecture Input으로 ADR-0015·DEC-064를 변경하지 않는다.
```

### Consequences

- Workstream, Component, Primary Repository와 Area를 Jira 분류 모델로 제안한다.
- `진행 중 + 검토 중` Portfolio WIP를 최대 3개로 제한한다.
- Implementation, Independent Review, Delta Fix와 Merge Gate Template을 분리한다.
- Jira Admin과 Confluence 적용은 후속 작업과 별도 승인을 요구한다.
- 활성화되거나 다시 참조되는 Issue만 점진 보정한다.

### Relationship

```text
clarifies:
- DEC-010 Structured Handoff의 Task-scoped 권한
- DEC-025 Git Action별 독립 승인
- DEC-027 Dirty Worktree 보존
- DEC-035·DEC-038 Canonical 문서 배치와 파일명
- DEC-059 Platform Foundation canonical 위치
- DEC-064 Foundation과 Service Repository의 문서 소유권

supersedes: []
superseded_by: []
```

### Affected Documents

```text
docs/governance/README.md
docs/governance/portfolio-work-management-governance.md
docs/governance/ai-session-governance.md
templates/ai-session/README.md
templates/ai-session/*.md
source-inputs/README.md
source-inputs/ranikun-platform-enterprise-work-management-governance.md
source-inputs/ranikun-platform-ai-session-prompt-pack.md
source-inputs/ADR-PROPOSED-공통-MSA-통신-메시징-프로토콜-선택.md
source-inputs/Carelog-Finance-Dev-Harness-공통-MSA-플랫폼-설계-v2.md
docs/decisions/decision-log.md
```

### Open Questions

- Jira 완료 Status의 실제 Done Category
- Custom Field Type, Context, Option ID와 Component 관리자 적용
- Phase 1 Epic의 실제 Scope와 Dependency
- Confluence Page Properties Schema
- Platform 문서 Repository 분리 Trigger 충족 여부

### References

```text
RPL-23
DEC-010
DEC-025
DEC-027
DEC-035
DEC-038
DEC-059
DEC-064
```

---

## DEC-066 — Mac mini Primary와 AWS Warm Database DR 방향을 조건부 채택한다

**Status:** accepted_with_constraints
**Owner:** architecture
**Decision type:** architecture
**Decision scope:** primary-deployment / disaster-recovery
**Decision date:** 2026-08-06
**Implementation status:** not_started
**Production adoption:** not_approved
**Runtime evidence:** runtime_unverified
**RTO/RPO status:** target_not_verified
**Decision owner:** 박성환
**Reviewed at:** 2026-08-06

### Source and Approval Scope

```text
Source: RPL-42 explicit user approval
Related ADR: ADR-0016
Approval Scope: Architecture Direction only
Production Adoption: not_approved
```

Independent Review `PASS`(`Blocking 0 / Major 0 / Minor 0`)와 Review Target
`28bd677995dc7ed787ef2cecf3229d97313d1947`을 근거로 Runtime Discovery와 Isolated
Spike·Restore Drill의 기준 방향을 승인한다. Candidate Reframe Verdict는
`PASS_WITH_CONDITIONS`, Reviewer Recommendation은
`ACCEPT_REVISED_DIRECTION_WITH_CONSTRAINTS`다.

### Accepted Direction

```text
Primary
= Mac mini + Docker Compose

Application DR first validation
= EC2 + Docker Compose
= Application/Database Host separation

Database DR first validation
= separate EC2 PostgreSQL Warm Physical Standby

Data Safety
= Base Backup + Continuous WAL Archive/PITR independent of Standby

Registry
= GHCR first validation / ECR alternative

AWS Entry
= Cloudflare Tunnel direct to EC2 Gateway first validation

ALB
= deferred_until_runtime_choice

Traffic
= Automatic Detection and Evidence Collection
+ Human-approved Fencing, Promotion, Write Enable and Traffic Failover

Failback
= Automatic Failback prohibited
+ DR Write Freeze, Cutover Boundary, Final Catch-up, Boundary Validation
+ Human-approved Primary Promotion, Controlled Write and Traffic Failback

IaC
= Terraform planning direction

Kubernetes
= deferred under ADR-0015 triggers
```

ECS Fargate + ALB, Cold Base Backup + WAL Restore, ECR와 incident-created/always-on
ALB는 조건부 대안으로 보존한다. Git Tag와 OCI Manifest/Platform Digest는 서로 다른
Release Evidence다.

### Constraints

- 실제 Mac mini, Docker/Compose와 PostgreSQL Runtime Inventory는 미완료다.
- PostgreSQL Version·Extension·Size·WAL Rate는 미확인·미측정이다.
- Warm EC2/EBS/Network, Monitoring과 Registry 비용은 `measurement_required`다.
- Replication Lag·Slot·WAL Retention·Disk Full 위험은 `verification_required`다.
- Base Backup/WAL Archive, GHCR Pull, EC2 Bootstrap과 Direct Tunnel은 미검증이다.
- Fencing, Read-only와 Writer Authority Mechanism은 미구현이다.
- Promotion, Final-sync Failback, Monthly Restore와 Quarterly Full DR Drill은 `not_run`이다.
- RTO 4시간과 RPO 15분은 `target_not_verified`다.
- Production Security Review와 Production Adoption Gate는 미완료다.

```text
Architecture Direction Accepted
≠ Production Adoption Approved

First Validation Target
≠ Runtime Implemented
```

### Evidence Gates

1. Runtime과 PostgreSQL Inventory
2. Warm EC2/EBS/Network Cost Model
3. Replication Network/Lag/Slot/Disk 검증
4. Base Backup + Continuous WAL Archive/PITR Prototype
5. GHCR Private Pull과 EC2 Compose Bootstrap
6. Cloudflare Tunnel → EC2 Gateway 검증
7. Fargate + ALB 비교 Spike
8. Warm Standby Promotion과 Final-sync Failback Drill
9. Production Security Review와 Full DR Drill
10. 별도 Production Adoption Decision

### Re-evaluation Triggers

- Multi-replica, independent scale 또는 zero-downtime 요구가 확인되면 Fargate+ALB를
  재평가한다.
- EC2 Host patch/bootstrap 부담이 RTO 또는 1인 운영 범위를 넘으면 Fargate를 재평가한다.
- Warm 비용이 Guardrail을 넘거나 Network/Replication 운영이 부적합하면 Cold Restore를
  재평가한다.
- Fargate 채택, GHCR Credential 부담 또는 External Pull 문제가 확인되면 ECR을 재평가한다.
- Fargate, Multi-AZ/Multi-replica 또는 Direct Tunnel 실패 시 ALB를 재평가한다.

### Prohibited Claims

- EC2, Warm Standby, Replication, Backup/WAL, Registry 또는 Tunnel Resource가 존재하거나
  동작한다는 주장
- ALB가 영구적으로 불필요하거나 Terraform이 적용됐다는 주장
- 비용 Guardrail, RTO 4시간 또는 RPO 15분을 달성했다는 주장
- Production Adoption 또는 Runtime 구현이 완료됐다는 주장

### Follow-up Work

- 승인된 Runtime/PostgreSQL Inventory와 Isolated Spike를 별도 실행 범위에서 수행한다.
- Restore/Promotion/Failback Evidence와 Production Security Review를 보존한다.
- Production Adoption은 모든 Gate 통과 후 별도 사용자 승인으로 결정한다.
- 승인 Metadata를 포함한 HEAD는 Independent PR Review와 Merge Gate를 거친다.

### Relationship and Supersession

```text
related_adr:
- ADR-0016

preserves:
- ADR-0013
- ADR-0015

supersedes: []
superseded_by: []
partial_superseded_by:
  - DEC-071 (accepted Owner policy direction only: Mac mini Production Primary placement and
    AWS DR-only interpretation; formal ADR-0016 supersession/effective date remain unconfirmed;
    historical RTO/RPO and Human-approved fencing remain valid)
full_supersession: none
```

### Affected Documents

```text
docs/adr/ADR-0016-primary-deployment-and-disaster-recovery.md
docs/adr/README.md
docs/decisions/decision-log.md
```

System Catalog에는 현재 ADR-0016 Runtime Topology Projection이 없어 이번 Decision과
명백한 충돌이 없다. Production Runtime 상태를 추측하는 Projection은 추가하지 않는다.

### References

```text
ADR-0013
ADR-0015
ADR-0016
RPL-42
```

---

## DEC-067 — Shared Gateway와 Shared Identity의 물리화를 승인한다

**Status:** accepted_with_constraints
**Owner:** architecture
**Decision type:** architecture
**Decision scope:** shared-platform / gateway / identity / physicalization
**Decision date:** 2026-08-08
**Implementation status:** not_started
**Runtime support status:** not_supported
**Product release status:** not_released
**Repository status:** created / empty
**Repository visibility:** public (observed fact; policy not_decided)
**Decision owner:** 박성환
**Reviewed at:** 2026-08-08

### Decision

Finance Harness가 Carelog에 이어 공통 Gateway와 Identity의 두 번째 실제 Product
Consumer가 됐으므로, 다음 Target을 제약과 함께 승인한다.

```text
ranikun-labs/platform-services             repository created / empty
├── gateway-app                            independent SCG / WebFlux process
└── platform-core                          independent Spring MVC process
    ├── identity                           ACTIVE target
    ├── commerce                           DEFERRED
    └── audit                              DEFERRED
```

```text
Repository container exists / empty
Gateway + Identity physicalization accepted
≠ all Shared Platform MSA extraction
≠ Runtime implemented, supported, deployed or released
```

### RPL-72 Follow-up Refinement — G1 Inert Runtime Foundation

`RPL-52` 완료 이력과 2026-08-08 Decision을 rewrite하거나 reopen하지 않는다.
2026-08-12 `RPL-72`는 `RPL-71` 구현의 Canonical authority gap만 다음처럼 보완한다.

- G1은 Repository/Gradle bootstrap, 독립 `gateway-app` WebFlux Process와
  `platform-core/identity` MVC Process, 별도 executable JAR과 config namespace,
  startup fail-fast, process health/readiness, Process별 Dockerfile과 Compose skeleton을
  구현할 수 있다.
- Near-term Compose topology는 PostgreSQL physical instance 1개와 Redis physical
  instance 1개만 허용한다. Schema/table/migration, ACL, Identity Redis business key
  contract와 data ownership activation은 G1이 아니다.
- G1은 inert foundation이다. `/api/carelog/**`, `/api/identity/**`, `/api/finance/**`
  Product route, Public/Protected behavior, rate limit, trusted header/security boundary와
  Carelog Gateway behavior-preserving extraction은 `RPL-53` / G2가 소유한다.
- Account/Credential/Auth/OAuth, JWT/JWKS/signing key, Token/Session/Revocation,
  Identity API·Persistence·Migration과 Carelog Identity extraction은 `RPL-54` / G3가
  소유한다.
- G1 authority는 구현·Runtime 지원·Production deployment·traffic cutover·release
  완료의 증거가 아니다. 각 상태는 Repository와 Runtime evidence로 별도 검증한다.

RPL-72 refinement affected documents:

```text
docs/adr/ADR-0017-shared-platform-gateway-identity-physicalization.md
docs/decisions/decision-log.md
docs/architecture/repository-service-boundaries.md
```

### Trigger and Rationale

Carelog 단일 Consumer 시점에는 논리 경계 우선과 물리화 유예가 합리적이었다.
현재 Finance를 Carelog-owned Gateway/Auth에 연결하면 Ownership Inversion이 생기고,
Finance에 복사하면 Security·Runtime Contract Drift가 생긴다. 두 번째 실제 Consumer,
공통 Ingress/Auth 필요와 성숙한 Logical Boundary가 Gateway·Identity 범위의
Physicalization Trigger를 충족한다.

### Process and Module Boundary

- `gateway-app`과 `platform-core`는 같은 Repository의 독립 Spring Boot Process다.
- `gateway-app`은 Edge Security와 Routing을 소유하고 Product Business Logic을 갖지 않는다.
- `platform-core`는 one-process modular monolith로 시작할 수 있다.
- Module 간 Entity 공유, Repository 직접 접근, 타 Table 직접 수정과 Shared mutable
  Entity를 금지한다.
- Identity·Commerce·Audit는 Data·Schema·Migration Owner와 Public Contract를 분리한다.
- Commerce와 Audit의 구현은 Deferred다.
- Audit의 future NATS consumer boundary는 구현 승인이 아니다.
- Shared AI는 `platform-services` 밖의 future independent Python Runtime이며 Deferred다.

### Migration Sequence

```text
RPL-52 G0 Foundation approval (completed history)
→ RPL-71 implementation / RPL-72 authority: G1 inert Runtime Foundation
→ RPL-53 G2 executable Gateway behavior and behavior-preserving extraction
→ RPL-54 G3 Identity business semantics and behavior-preserving extraction
→ RPL-55 G4 Carelog cutover / regression
→ existing RPL-27 retarget to new platform-core/identity reality
→ RPL-50 Finance Backend Core
→ Finance Shared Gateway / Identity E2E
```

RPL-4 / Gateway PR #34의 pending 기능 delta는 merged baseline이나 physical extraction과
구분한다. RPL-53에서 해당 기능을 중복 구현하지 않는다. Copy나 Process 기동만으로
Migration 완료를 선언하지 않으며, Contract·Data·Security Regression과 Consumer
Cutover Evidence가 필요하다.

### Cutover and Rollback

- RPL-55 전까지 `ranikun-labs/carelog-be`가 Current Implementation Host다.
- Cutover는 Consumer Routing·Config·Data Owner 전환과 Carelog Regression 뒤 승인한다.
- Identity Data dual-writer를 허용하지 않는다.
- Process별 rollback, Token·Session·OAuth State compatibility와 쓰기 권한을 검증한다.
- RPL-52 Merge만으로 Traffic, Runtime 또는 Data Owner가 바뀌지 않는다.

### Partial Supersession

```text
ADR-0012 / DEC-057
  superseded: Shared Identity physicalization 미승인·시점 deferral
  preserved:  Identity·Commerce 논리 경계, Commerce deferral, V1 독립성

ADR-0013 / DEC-058
  superseded: Gateway·Identity physicalization 미승인,
              Audit가 영구적으로 별도 Process가 될 수 없다는 해석
  preserved:  Module·Data·Schema·Migration Ownership, no cross-service DB/FK/JOIN,
              Commerce deferral, Audit current not_implemented state

ADR-0014 / DEC-060
  superseded: Shared Services Deployment Unit을 구체 Process 미승인 후보로만 둔 범위
  preserved:  명칭 구분, Module Ownership, status separation

ADR-0015 / DEC-064
  superseded: Shared Identity physical extraction 미승인 범위
  preserved:  HTTP/JSON, Direct internal call, Gateway ingress, Identity call limits,
              NATS trigger, Shared AI/Product boundary, deferred technologies

DEC-059
  superseded: identity-platform 후보 Repository
  replacement: planned ranikun-labs/platform-services target
  preserved: Backend Service Foundation 명칭, Shared Identity 논리명, Carelog 등록
```

### Constraints

- `RPL-72`가 허용하는 Spring/Gradle/Docker/Compose 범위는 G1 inert Runtime
  Foundation뿐이다. Executable Product behavior는 G2 전에는 금지한다.
- Gateway와 Identity만 승인하며 Commerce, Audit, NATS와 Shared AI 구현을 승인하지 않는다.
- Product는 Identity Table을 직접 수정하지 않고 stable account/principal contract를 소비한다.
- Gateway와 `platform-core`를 하나의 Spring Boot Application으로 합치지 않는다.
- Current, Target, implementation, runtime support, deployment와 release 상태를 혼합하지 않는다.

### Consequences

- Finance가 Carelog Product Lifecycle에 종속되지 않고 공통 Edge/Auth를 소비할 Target이 생긴다.
- 후속 G2/G3/G4가 Repository·Process·Module·Data·Migration 경계를 추측하지 않는다.
- 하나의 Repository와 하나의 Process를 동일시하지 않는다.
- 전체 MSA 선제 분리와 Commerce·Audit·AI의 조기 구현을 피한다.

### Affected Documents

```text
docs/adr/ADR-0012-shared-identity-commerce-boundary.md
docs/adr/ADR-0013-target-deployment-and-data-boundaries.md
docs/adr/ADR-0014-shared-services-deployment-unit-naming.md
docs/adr/ADR-0015-platform-communication-messaging-scaling.md
docs/adr/ADR-0017-shared-platform-gateway-identity-physicalization.md
docs/adr/README.md
docs/architecture/repository-service-boundaries.md
docs/architecture/backend-service-foundation/README.md
docs/architecture/backend-service-foundation/service-boundaries.md
docs/master/product-architecture-master.md
docs/governance/portfolio-work-management-governance.md
catalog/system-catalog.yaml
README.md
docs/decisions/decision-log.md
```

### Supersession

```text
partial_supersedes:
- DEC-057 Shared Identity physicalization deferral only
- DEC-058 Gateway·Identity physicalization prohibition and permanent Audit non-extraction interpretation only
- DEC-059 identity-platform repository candidate only
- DEC-060 concrete repository/process nonapproval only
- DEC-064 Shared Identity physical extraction prohibition only

superseded_by: []
```

### References

```text
ADR-0012
ADR-0013
ADR-0014
ADR-0015
ADR-0017
DEC-057
DEC-058
DEC-059
DEC-060
DEC-064
RPL-4
RPL-27
RPL-50
RPL-52
RPL-71
RPL-72
RPL-53
RPL-54
RPL-55
```

---

## DEC-070 — Shared Audit Foundation Architecture와 첫 JetStream 활성화를 승인한다

> **2026-10-13 정책 방향 / 2026-10-19 Owner 공식 승인 (정본 PR Merge 시 효력): DEC-072.** JetStream Provider·AU-G3 선택만 ADR-0023이 부분 대체한다. Merge 전 기존 공식 권위를 유지하며 Audit 의미·Producer Contract·Durability·Ledger·Gate 순서는 보존한다.
> 아래 본문은 당시 승인 기록이며 부분 대체된 Provider/Ownership을 현재 기준으로 적용하지 않는다.

**Status:** accepted_with_constraints
**Owner:** architecture
**Decision type:** architecture
**Decision scope:** shared-platform / audit / messaging / persistence
**Decision date:** 2026-09-08
**Implementation status:** not_started
**Reviewed at:** 2026-09-08
**Decision source:** owner decision supplied in Shared Audit AU-G0 architecture review (`AU_G0_ARCHITECTURE_REVIEW_PASS`, Blocker 0 / Major 0)

### Decision

Shared Audit를 다수 Product가 공유하는 durable forensic/accountability 기록 경계로
승인하고, ADR-0015 §7.6이 예고한 첫 번째 구체적 NATS JetStream Use Case로 활성화한다.

```text
Product / Domain
→ AuditPublisher
→ NATS JetStream Producer Adapter
→ NATS JetStream
→ Shared Audit Consumer
→ PostgreSQL audit schema
```

초기 배치는 `platform-core`의 `shared-audit` 논리 Module과 `platform-core:app`의
background JetStream Consumer다. 별도 Audit Executable·Microservice는 승인하지 않으며
추출은 Independent Scaling, Material Resource Contention, Failure/Restart Isolation,
Independent Deployment Cadence 또는 별도 Security/SLA Boundary Evidence를 요구한다.

Shared Audit는 Application Logging, Metrics, Tracing, Debugging Telemetry, Event
Sourcing 또는 Product Business Primary Storage가 아니다. Shared Audit Ownership은
Identity Ownership이 아니며 Identity는 초기 Producer 후보다.

### Transport와 Delivery

Core NATS가 아닌 JetStream을 사용하고 durable stream, publish acknowledgement,
durable consumer, explicit ACK, persistence before ACK, retry/redelivery/restart
recovery, stable `event_id`, at-least-once delivery와 Idempotent Consumer를 전제한다.

exactly-once delivery/processing과 Product DB Commit·NATS publish 사이의 Distributed
Atomicity는 주장하지 않는다. Broker는 Delivery·Retry·Replay Infrastructure이며 영구
forensic Source of Truth가 아니다.

Product 요청 경로는 Audit PostgreSQL 영속화, Audit Consumer 처리와 Audit Query 처리를
동기 대기하지 않는다. Audit 발행 실패는 이미 발생한 Security·Business 결과를 변경하지
않는다.

### Durability와 Outbox

Audit Inclusion(`MUST_AUDIT` / `SHOULD_AUDIT` / `OBSERVABILITY_ONLY`), Durability
(`SECURITY_CRITICAL` / `SECURITY_DECISION` / `BUSINESS_CRITICAL` / `INFORMATIONAL`),
Retention(`SECURITY_LONG` / `SECURITY_SHORT` / `BUSINESS_LONG` /
`INFORMATIONAL_SHORT`)은 독립 축이다. `MUST_AUDIT`는 `SECURITY_CRITICAL`이나
fail-closed를 의미하지 않는다. Shared Audit의 `durability_class`는 Foundation의
`criticality` 축에 대응한다.

Transactional Outbox는 모든 Event가 아니라 Criticality가 요구하는 경우에만 적용한다.
Producer PostgreSQL의 `SECURITY_CRITICAL` Mutation은 Domain Mutation과 Audit Outbox
Record를 같은 Local Transaction에 기록한다.

Producer Outbox는 Producer 자신의 Schema가 소유한다.

```text
identity.audit_outbox        Shared Identity 소유 / Shared Identity Migration
audit.<ledger tables>        Shared Audit 소유 / Shared Audit Migration
```

`audit.audit_outbox`는 사용하지 않는다. Producer Outbox를 `audit` Schema에 두면
Producer가 다른 Service Schema에 Transactional Write를 수행하게 되어 ADR-0020의
Schema Ownership을 위반한다.

권위 있는 Side Effect가 Redis 또는 외부 System에서 발생해 PostgreSQL Transaction을
공유할 수 없는 경우 bounded JetStream publish와 acknowledgement를 시도하고, 발행
실패는 metric과 alert로 관측 가능해야 한다. 재구성이 불가능한 잔여 창은 정직하게
Residual Durability Limitation으로 문서화하며 존재하지 않는 Audit Fact를 만들지
않는다.

### Persistence

동일한 물리 Application PostgreSQL 안의 별도 논리 `audit` Schema를 사용한다. Ledger는
Append-only이며 Event Sourcing이 아니다. `audit_writer`(INSERT), `audit_reader`(SELECT),
`audit_retention`(controlled DELETE), `audit_schema_owner`(DDL)로 논리 권한을 분리하고
일반 UPDATE를 허용하지 않는다. 정정은 새 Event Append로 수행한다.

Retention Class만 확정하고 구체적 보존 기간은 AU-G4의 Product/Compliance Policy다.
해당 Policy가 승인되기 전까지 자동 Audit 삭제를 수행하지 않는다.

### Gate Sequencing

```text
AU-G0 → AU-G1 → AU-G2 → AU-G3 → AU-G4 → AU-G5 → AU-G8 → AU-G6 → AU-G7 → AU-G9
```

AU-G8은 AU-G7보다 반드시 선행한다. AU-G8은 Outbox Mechanism, Publisher, Replay,
Monitoring/Alerting을 소유하고 실제 Identity Producer Use-case Write를 포함하지
않는다. AU-G7이 Identity Producer 통합을 소유한다.

### Constraints and Non-goals

- 이 결정은 Architecture 승인이며 `shared-audit` Module 구현, NATS/JetStream Runtime 배포, `audit` Schema 생성, Producer Outbox 구현, Identity Audit 계측 또는 Retention 삭제 활성화를 의미하지 않는다.
- Kafka, Debezium/CDC, Elasticsearch, SIEM, blockchain/hash-chain, Event Sourcing, distributed 2PC, 순수 Architecture 목적의 Audit Microservice, 복잡한 Rules Engine과 Multi-region Replication은 초기 도입하지 않는다.
- Audit는 기본적으로 raw password/hash, Token, JWT, Authorization Header, OAuth State/Code, PKCE, Provider Secret·Body, raw `providerSubject`, stacktrace, 전체 Request/Response Dump, `loginId`와 `email`을 저장하지 않는다. 인증된 Record는 opaque internal platform/account identifier로 상관관계를 표현하고 익명 실패는 `actor_type = ANONYMOUS`를 사용하며 Account Identity를 역추론하지 않는다.
- Audit Ledger는 Public/End-user API가 아니다. 초기 Reader는 인가된 ADMIN/SECURITY Human Principal과 승인된 내부 Service Principal로 제한하며 Human/Admin 조회 자체가 감사 대상이다.
- 전용 Audit DataSource Pool과 별도 Process는 Runtime Evidence 전까지 요구하지 않는다.
- AU-G9의 External Producer 인증은 자체 Contract/Decision을 요구하며 ADR-0019의 임시 `platform-identity` → Carelog Credential을 재사용하지 않는다.
- Shared Identity는 CLOSED 상태를 유지한다. 이 결정은 Identity를 재개방·재설계하지 않는다.

### Affected Documents

```text
docs/adr/ADR-0021-shared-audit-foundation-architecture.md
docs/adr/ADR-0013-target-deployment-and-data-boundaries.md
docs/adr/ADR-0015-platform-communication-messaging-scaling.md
docs/adr/ADR-0020-shared-platform-postgresql-schema-ownership.md
docs/architecture/repository-service-boundaries.md
docs/contracts/backend-service-foundation/event-envelope-contract.md
catalog/system-catalog.yaml
docs/adr/README.md
docs/decisions/decision-log.md
```

### Supersession

```text
partial_supersedes:
- ADR-0013 §8의 중앙 Audit Module이 즉시 구현 대상이 아니라는 Architecture 미승인 표현

superseded_by:
- DEC-072 (partial; scope described above)
```

### References

```text
ADR-0013
ADR-0015
ADR-0018
ADR-0019
ADR-0020
ADR-0021
DEC-060
DEC-064
DEC-069
RPL-20
RPL-52
RPL-103
RPL-107
RPL-108
AU_G0_ARCHITECTURE_REVIEW_PASS
platform-services/main@e5e656931c570b276d0c8900254efe9067a16b34
harness-foundation-docs/main@a1ac1ce09e3a2da5f0e85f681ad05a36302a01f9
```

---

## DEC-069 — Shared Platform PostgreSQL를 단일 Application Database와 Schema Ownership으로 통합한다

**Status:** accepted_with_constraints
**Owner:** architecture
**Decision type:** architecture
**Decision scope:** shared-platform / persistence / schema / migration
**Decision date:** 2026-09-08
**Implementation status:** not_started
**Reviewed at:** 2026-09-08
**Decision source:** owner decision supplied in G3 Cross-Schema Migration Architecture Audit

### Decision

PostgreSQL physical runtime은 하나로 통합하고, 하나의 Ranikun Labs Application
Database 안에서 Schema Namespace로 Product와 Shared Platform의 Data Ownership을
분리한다.

```text
PostgreSQL Physical Instance (1)
└── Ranikun Labs application database (1)
    ├── carelog schema
    │   └── Carelog product-owned data
    ├── identity schema
    │   └── Shared Identity-owned persistence
    ├── finance schema
    │   └── Finance-owned persistence
    └── future product/shared schemas
```

Physical PostgreSQL 공유는 Data Ownership 공유를 의미하지 않는다. Application
Ownership과 Access Boundary는 Schema 단위로 분리하며, Cross-service Foreign Key와
다른 서비스의 Database 직접 접근을 금지한다. Product와 Identity의 연동은 Service
Contract를 사용한다.

Identity는 다음을 소유한다.

- `identity.platform_accounts`
- `identity.password_credentials`
- `identity.external_identities`
- Identity product-client registry

Carelog는 `users`와 CRM organization/role/customer Data를 소유한다. `users.account_id`는
Product-side Reference Key로 남을 수 있지만 Cross-schema 또는 Cross-service Foreign Key는
허용하지 않는다. Finance는 Finance-owned Schema Boundary를 유지한다.

현재 Carelog Table이 `public` Schema에 존재하는 Source Reality와 Target `carelog`
Schema를 구분한다. `public → carelog` Rename은 G3 Identity Cross-Schema Migration과
동시에 수행하지 않으며 별도 Sequencing으로 다룬다.

### G3 / G4 Boundary

G3가 Identity Schema Ownership/Binding, Single-instance Consolidation Mechanism,
Idempotent One-shot Backfill, Deterministic Verification, Rehearsal Evidence와
Password/OAuth Continuity Verification을 소유한다.

G4가 Final Write Freeze, Live-data Final Backfill, Deterministic Verification, Active
Authentication Traffic Cutover, Observation과 Routing Rollback을 소유한다.

> G3 completion does not mean that live production identity rows have already been cut over.
> G3 establishes and verifies the migration mechanism; the final data execution occurs in the
> G4 cutover window while Carelog is still the pre-cutover writer.

G3 completion은 Live Production Identity Row의 Cutover 완료나 Production Migration
완료를 의미하지 않는다.

### Migration Strategy

권장 전략은 다음과 같다.

```text
single-instance schema isolation
+ idempotent one-shot backfill
+ short write freeze
+ deterministic verification
```

Partial cutover 동안 Identity Data dual-write는 transitional 또는 short-lived를
포함한 모든 형태를 금지한다. CDC/Debezium, Kafka migration pipeline, Distributed
Transaction과 Separate Migration Service도 사용하지 않는다. 이는 [ADR-0017](../adr/ADR-0017-shared-platform-gateway-identity-physicalization.md)의
Identity Data dual-writer 금지와 정합하다.

Historical Refresh Session은 Identity Migration의 필수 데이터가 아니다. Forced Re-login은
현재 권장 가능한 최소 G4 Cutover Policy이지만, 별도 Product/Runtime Policy가 확정되기
전까지 Canonical Fixed Rule이 아닌 Recommended Policy다.

### Constraints and Non-goals

- 이 결정은 Canonical Persistence Topology와 Ownership Boundary를 정하며 G3 COMPLETE를 선언하지 않는다.
- G3 Migration Mechanism과 Rehearsal은 실제 Live Production Row의 최종 Cutover와 다르다.
- `public → carelog` Schema Rename, Source 구현, Flyway 작성·실행, Runtime 변경과 Production Promotion은 이 결정의 범위가 아니다.
- ADR-0017의 G3/G4 Sequencing과 Identity Data dual-writer 금지 규칙을 유지한다.

### Affected Documents

```text
docs/adr/ADR-0013-target-deployment-and-data-boundaries.md
docs/adr/ADR-0017-shared-platform-gateway-identity-physicalization.md
docs/adr/ADR-0020-shared-platform-postgresql-schema-ownership.md
docs/architecture/repository-service-boundaries.md
docs/adr/README.md
docs/decisions/decision-log.md
```

### Supersession

```text
partial_supersedes:
- DEC-058의 PostgreSQL placement와 복수 Logical Database target 표현만

superseded_by: []

remaining_valid_scope:
- Target Deployment Unit 구성
- Identity·Commerce·Audit Module/Data/Schema/Migration Ownership
- no cross-service DB/FK/JOIN
- Commerce deferral과 Audit의 현재 미구현 상태
```

### References

```text
ADR-0013
ADR-0017
ADR-0020
DEC-058
DEC-067
G3 Cross-Schema Migration Architecture Audit
```

---

## DEC-068 — RPL-55 Slice A′의 임시 서비스 인증 경계를 기록한다

**Status:** accepted_with_constraints
**Owner:** architecture
**Decision type:** architecture
**Decision scope:** backend-service-foundation / communication / rpl-55-service-auth
**Decision date:** 2026-08-31
**Implementation status:** not_started
**Runtime support status:** not_supported
**Product release status:** not_released
**Decision owner:** Foundation Architecture / Backend Service Foundation communication architecture
**Reviewed at:** 2026-08-31

### Decision

RPL-55 Slice A′에 한해 `platform-identity`가 Carelog Product Backend의
Carelog-owned CRM Identity projection을 다음 단일 내부 관계로 읽을 수 있다.

```text
platform-identity
    → direct internal HTTP
    → GET /api/v1/internal/identity/claims/{accountId}
```

인증은 이 관계에만 별도로 namespaced·environment-provisioned된 endpoint-scoped
대칭형 service credential을 사용한다. 이 credential은 `gateway.internal-secret`와
분리되고 값도 달라야 하며, Carelog가 authoritative verifier다.

### Scope and Constraints

```text
organizationId / role / publicId projection read only
no user impersonation, user identity assertion, writes, unrelated route, or other caller
missing/invalid authentication is 403, not 404
```

이 선택은 RPL-55 Slice A′에만 유효한 interim instantiation이다. portfolio-wide
service-authentication HOW, permanent inter-service standard, Shared AI OD-5,
또는 다른 caller·direction·route·method·authority의 재사용을 결정하지 않는다.

### Relationship

```text
owns:     ADR-0019
preserves:
- ADR-0015 broader future deployment/service-authentication direction
- ADR-0017 behavior-preserving Gateway/Identity extraction and cutover intent
future owner:
- Deployment Architecture for superseding authentication/transport mechanics
supersedes: []
superseded_by: []
```

### Affected Documents

```text
docs/adr/ADR-0019-rpl-55-slice-a-interim-service-auth.md
docs/adr/README.md
docs/architecture/backend-service-foundation/service-communication-policy.md
docs/decisions/decision-log.md
```

### References

```text
ADR-0015
ADR-0017
RPL-55
RPL55_SLICEA_INTERIM_SERVICE_AUTH_RATIFIED
```

---

## DEC-061 — Finance Product Service Policy는 finance-harness-docs가 canonical하게 소유한다

**Status:** accepted
**Owner:** product
**Decision type:** product
**Decision scope:** documentation-ownership / repository-boundary
**Decision date:** 2026-07-27
**Architecture status:** not_started
**Implementation status:** not_started
**Runtime support status:** not_supported
**Product release status:** not_released
**Reviewed at:** 2026-07-27

### Context

Finance Product Policy 기반 문서가 `finance-harness-docs`에 생성·병합됐다.
향후 Finance Backend Repository가 생성될 수 있으나 Product Policy와 Backend
Architecture는 서로 다른 책임을 가진다.

Product Policy를 미래 Backend로 이동한다고 가정하면 제품 원칙, 실험값,
법무·운영 기준이 구현 Repository에 종속되고 정책 변경과 구현 상태가
혼동될 위험이 있다.

### Decision

```text
finance-harness-docs
= Finance Product Service Policy의 canonical owner

service-policy/finance-product-policy.md
= 불변 Product 원칙의 canonical source

service-policy/finance-launch-experiment-values.md
= 가변 Launch Experiment Values의 canonical source

future Finance Backend
= Architecture / Implementation / Migration / API / Runtime Evidence /
  Operational Evidence owner
≠ canonical Product Policy 또는 Launch Experiment Values owner
```

미래 Finance Backend는 canonical Finance Product Policy를 참조하며, 이를
복제하거나 재정의하지 않는다.

### Rationale

- Product Policy와 구현 상태를 분리한다.
- 불변 정책과 가변 실험값을 Backend Release Cycle에서 분리한다.
- 법무·안전·제품 기준이 특정 구현 Repository에 종속되는 것을 방지한다.
- Backend Repository가 아직 물리화되지 않은 상태에서도 Product Policy를 독립적으로 확정할 수 있다.
- 여러 Backend 또는 Client가 동일한 정책을 참조할 수 있다.

### Constraints

```text
Finance Product Policy 본문과 Launch Experiment Values를 변경하지 않는다.
Finance Backend Repository 생성, Architecture, Runtime 구현, Database 또는 API 설계를 승인하지 않는다.
Product Policy Accepted를 Architecture·Implementation·Runtime·Release 완료로 해석하지 않는다.
```

### Consequences

- Foundation Repository Map은 `finance-harness-docs`의 Product Policy 소유권을 명시한다.
- 미래 Finance Backend 항목은 Product Policy 비소유를 명시한다.
- Backend Architecture 문서는 Product Policy를 source input으로 참조한다.
- Product Policy 변경은 `finance-harness-docs`에서 수행한다.
- Backend 구현 상태와 Product Policy 상태는 별도로 관리한다.
- Product Policy Accepted는 Architecture·Implementation·Runtime·Release 완료를 의미하지 않는다.

### Non-goals

```text
Finance Backend Repository 생성 승인
Backend Architecture 승인
Runtime 구현 승인
Database 또는 API 설계
회원가입 / Promotion / Trial 정책 재설계
후속 세부 정책 문서 작성
```

### Canonical References

```text
finance-harness-docs/README.md
finance-harness-docs/service-policy/README.md
finance-harness-docs/service-policy/finance-product-policy.md
finance-harness-docs/service-policy/finance-launch-experiment-values.md
```

### Affected Documents

```text
docs/architecture/repository-service-boundaries.md
docs/product/finance-harness-report.md
docs/decisions/decision-log.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-071 — AWS V1 Production Primary를 네 개 독립 EC2로 운영한다

**Status:** accepted_with_constraints
**Owner:** architecture
**Decision type:** architecture
**Decision scope:** production-primary / infrastructure / observability / optimization
**Decision date:** 2026-10-12
**Implementation status:** not_started
**Production adoption:** not_approved
**Runtime evidence:** runtime_unverified
**Decision owner:** Architecture Owner
**Source:** Owner direction fixed in the 2026-10-12 infrastructure request
**Related ADR:** ADR-0022
**Owner policy direction:** accepted_with_constraints
**ADR document status:** in_review; official final document approval unconfirmed
**ADR-0016 formal supersession/effective date:** unconfirmed
**AWS provisioning:** not approved and not performed

### Decision

Production Primary는 서울 Region ap-northeast-2의 EC2 + Docker Compose다. V1 Runtime을
Gateway/WebFlux, Platform Core/MVC, Finance, Carelog 네 개의 독립 EC2에 각각 둔다.
공통 RDS PostgreSQL 물리 Instance 안에 하나의 Application Database를 두고, 서비스별
Schema/Role/Migration 소유권을 유지한다. Valkey 서버는 Valkey로 고정하며 Platform Core
EC2 동거를 비용 우선 설계안으로 두되 최종 위치는 Owner 승인 대상이다.

각 Host의 Alloy가 중앙 Grafana Cloud 후보로 Host, Container, JVM, HTTP/Application
지표를 보낸다. Application endpoint가 준비되지 않으면 계측 완료나 실측으로 표현하지
않는다. Cloudflare Tunnel은 우선 검증 후보이며 Ingress 채택은 조건부다.

### Rationale

기존 Spring Runtime을 보존해 MVP를 빠르게 출시하면서 서비스별 자원, JVM, Latency,
오류율, 재시작과 배포를 독립 측정한다. 이 자료는 동일 기능의 V2 배치 통합과 JVM/RDS/
Connection Pool 최적화 전후를 비교한다. 4 Host는 운영 분리와 비교 가능성을 제공하지만
항상 켜진 비용, 관리 단위, 단일 RDS/Valkey 장애 영향은 남는다. Mac mini는 개발·테스트
전용이며 Production Primary가 아니다.

### Constraints

- PostgreSQL 공통 Version은 Platform/Finance/Carelog JDBC 및 Flyway 호환성 확인 전 결정하지 않는다.
- RDS Public Access는 금지한다. Multi-AZ, class, backups, recovery 목표는 비용·복구 Owner Gate다.
- OAuth State GETDEL/TTL, JWT Blacklist, Lua Rate Limiter와 fail-closed 계약은 보존한다. Blacklist 복구/무효화 증거 전 Release를 막는다.
- EKS/Kubernetes, ECS/Fargate, Lambda 전면 전환, Aurora Serverless v2, 신규 Broker를 V1에 추가하거나 AWS에 Provision하지 않는다. DEC-071 자체는 비동기 Provider Target을 결정하지 않는다. **별도 DEC-072 / ADR-0023의 AWS SQS 목표 Provider 선택은 Owner가 2026-10-19 공식 승인**했다. ADR-0015·ADR-0021의 JetStream Provider 선택에 관한 제한적 부분 대체는 **PR #43 독립 리뷰 PASS 및 별도 Owner Merge 승인 후 실제 `main` Merge 시점**에만 발효하고, Merge 이전에는 기존 ADR 공식 권위를 유지한다. 정확한 `effective_from`은 PR #43의 실제 GitHub `merged_at` UTC를 확인한 뒤 기록한다. 신규 NATS 구현은 제외되며 AWS Provisioning은 여전히 미승인·미실행이다. **ADR-0022 자체는 `in_review`**이며 ADR-0016의 부분 대체 발효는 여전히 미확정이다.
- 최초 7일은 Owner 승인 Pilot 또는 Go-Live가 대표 트래픽을 제공한 뒤 수집하는 측정 목표다. Pilot 자료는 별도 표시하며 Owner가 Baseline 대표성/기간을 명시하지 않으면 7일에 산입하지 않는다. 이 baseline은 최초 Go-Live의 사전 Gate가 아니며, Pilot/Go-Live 시점과 대표성 기준은 미결정이다. 경과만으로 자동 변경·종료하지 않고, 저부하 실사용만으로 P95/P99를 판단하지 않는다.
- V2의 4→2/1 EC2 전환은 동일 부하/데이터/이미지와 비용·Latency·오류·Memory·Recovery 비교 후 Owner가 별도 승인한다.
- Terraform Destroy/Replace와 AWS Apply는 이 Decision으로 승인되지 않는다.

### Consequences

V1에는 EC2 4대와 공통 RDS, Valkey, 중앙 모니터링 비용이 발생하며 실제 Seoul 가격,
egress, snapshot, CloudWatch/API와 CPU credit 항목은 Calculator 및 Billing으로 재확인한다.
V2는 일괄 삭제가 아닌 단계별 이행·관측 연속성·Rollback 계획을 요구한다. 장기 후보는
독립 검증 Decision 전까지 선택 사항이다.

### Affected Documents

docs/adr/ADR-0016-primary-deployment-and-disaster-recovery.md
docs/adr/ADR-0022-aws-v1-mvp-primary-runtime.md
docs/adr/README.md
docs/decisions/decision-log.md
docs/architecture/README.md
docs/architecture/backend-service-foundation/README.md
docs/architecture/backend-service-foundation/aws-v1-mvp-deployment-plan.md
docs/architecture/backend-service-foundation/aws-v2-optimization-roadmap.md

### Supersession intent and historical preservation

The accepted DEC-071 Owner policy direction partially supersedes DEC-066 at the Decision Log
level only, limited to the Mac mini Production Primary placement and AWS DR-only interpretation.
This records the accepted policy direction only: ADR-0022 remains in_review and its official
final document approval is unconfirmed; formal ADR-0016 supersession and its effective date are
also unconfirmed and are not recorded as effective.

Partial Supersession Scope (DEC-066):

```text
superseded_scope:
  - Mac mini Production Primary placement
  - AWS DR-only interpretation
remaining_valid_scope:
  - ADR-0016 historical record and Human-approved failover/write-fencing principles
  - Historical 4h RTO / 15m RPO, which do not apply to the new AWS Primary
replacement_decision_ref: DEC-071
```

preserves:
- ADR-0016 historical record and Human-approved failover/write-fencing principles
- ADR-0016 historical 4h RTO / 15m RPO as non-applicable to the new AWS Primary
- ADR-0015 communication and deferred-messaging boundaries
- ADR-0020 product/service DB ownership and migration boundaries
- ADR-0021 Shared Audit의 의미·내구성 Architecture는 유지한다. Provider 선택만 ADR-0023 / DEC-072로 부분 대체하며 V1 Broker 배포를 뜻하지 않는다.

supersedes: []
superseded_by: []
partial_supersedes:
  - DEC-066
full_supersession: none

---

## DEC-072 — SQS 목표 Provider, Worker + JPA 및 환경 격리

**Status:** accepted_with_constraints
**Owner / scope:** architecture / messaging, internal jobs, environment isolation
**Decision date:** 2026-10-13
**Approval source:** 2026-10-13 Owner Task/Additional Local Messaging Decision(정책 방향); 2026-10-19 Owner 공식 승인 결정의 [PR #43 별도 보존 기록](https://github.com/ranikun-labs/harness-foundation-docs/pull/43#issuecomment-6280719015) (Owner 채팅 지시를 연결 계정으로 전사; 원본 채팅을 독립 인증하는 자료는 아님)
**Document review:** ADR-0023 / [PR #43 실제 main 병합](https://github.com/ranikun-labs/harness-foundation-docs/pull/43) 시각 `2026-10-20T01:09:40Z` (UTC) 및 Merge SHA는 GitHub 확인. 선행 독립 리뷰 PASS·별도 Owner Merge 승인 원문·URL은 미확인(`EVIDENCE_GAP`). 사후 `effective_from` 기록 PR #44는 별도 Review·Merge Gate 진행; 구현·Runtime·Production 배포 승인 아님
**Related ADR:** [ADR-0023](../adr/ADR-0023-sqs-messaging-and-environment-isolation.md)

서비스 간 목표 Provider는 AWS SQS다. NATS 신규 구현과 Local NATS / Production SQS
이중 Provider는 채택하지 않는다. Local 기본값은 Broker 없음, 내부 Job은 Spring Boot
Application Worker + JPA다. pg_cron/PGMQ/별도 Saga 서버는 MVP 기본 의존성이 아니다.
HTTP/JSON·SSE, 기존 Envelope와 조건부 Producer-owned Outbox는 유지한다.
Dev/Production Queue·DLQ·ARN/URL·IAM/Credential·구성·암호화·운영 권한 격리는
불변조건이다. Standard/FIFO·SNS·계정 분리·운영 수치·Provisioning 시점은 별도 Gate다.

partial_supersedes: DEC-064 / ADR-0015의 JetStream 목표 및 내부 Job Broker 해석,
DEC-070 / ADR-0021의 JetStream Provider·AU-G3 선택.
2026-10-19 Owner가 제한적 대체 범위를 공식 승인했으며 Provider 선택의 부분 대체는 [PR #43](https://github.com/ranikun-labs/harness-foundation-docs/pull/43)이 `main`에 병합된 실제 시각 **2026-10-20T01:09:40Z (UTC)**에 발효했다. 그 이전 기존 ADR 권위는 유지됐다. [GitHub Merge Commit `a8a3b32acc80e1731033e90e01442d3fcd6e4a70`](https://github.com/ranikun-labs/harness-foundation-docs/commit/a8a3b32acc80e1731033e90e01442d3fcd6e4a70)과 `merged_at`을 근거로 ADR-0023 §10.3의 후속 메타데이터 정합화를 기록한다. 후속 PR의 독립 리뷰·별도 Owner Merge 승인·정본 반영 전에는 메타데이터 종료 Gate를 PASS로 주장하지 않는다.
remaining_valid_scope: HTTP/JSON·SSE, Audit 의미/Producer Contract, Durability/Outbox,
Schema Ownership, Append Ledger, AU-G8 → AU-G7 및 전체 Gate 선후관계.
superseded_by: []

영향 문서·설계 요구·비용/보안 Trade-off·Provisioning Trigger는 ADR-0023에서 관리한다.
이 결정은 AWS V1에 SQS를 즉시 배포하지 않는다.

## DEC-073 — 공통 Account, 제품 Membership과 개인 구독 소유권

**Status:** accepted_with_constraints
**Owner / scope:** architecture / identity-commerce-product ownership
**Decision date:** 2026-10-13
**Approval source:** 이번 Owner Task의 Other Owner Decisions to Align
**Document review:** in_review (PR); 전체 구현 상태 not_verifiable
**Related ADR:** [ADR-0024](../adr/ADR-0024-identity-commerce-owner-policy-alignment.md)

공통 PlatformAccount + 제품별 User/Membership, Carelog/Finance별 OAuth App,
공통 SSO + 제품별 인가, 재인증을 거친 명시적 Social Account Linking,
개인 BillingSubject 구독을 정렬한다. Organization Billing은 MVP에서 제외한다.
Identity/Commerce/Product Data Ownership은 분리한다.

partial_supersedes: DEC-057 / ADR-0012의 Product Membership을 Commerce가 소유한다는 범위만.
이는 Owner 정책 방향의 범위 기록이며 ADR-0012의 공식 승인, formal Supersession 또는 발효 선언이 아니다.
remaining_valid_scope: Identity/Commerce 독립 논리 경계, Commerce 물리화 유예,
V1 Local OSS 독립성과 Product Data Ownership.
superseded_by: []

C 중심 Lean Hybrid는 Owner 방향이다. 탈퇴·법정 보존 상세, 보존기간, Tombstone 수명,
즉시 차단 수준은 **Proposed / 미결정**이며 이 승인의 effective scope에서 제외한다.
상세 Ownership·재인증/연결 Guard·후속 Owner 질문은 ADR-0024에서 관리한다.

---

## DEC-074 — Workstream별 Active Objective 1개·Objective 내부 AI 병렬 실행 (v1.3 발효)

**Status:** accepted / EFFECTIVE
**Document lifecycle:** accepted (v1.3 발효 기록 반영)
**Owner approval status:** approved (2026-10-27 정책 채택 · 2026-10-28 별도 Source Merge 및 발효 진행 지시)
**Owner / scope:** governance / portfolio-work-management, ai-session coordination
**Decision direction date:** 2026-10-26
**Approval scope:** Owner가 2026-10-27 v1.3/DEC-074 정책 채택을 승인하고 2026-10-28 #51 Source Merge와 문제없는 경우 즉시 발효를 지시했다. **발효는 새 Writer 생성·Jira 일괄 수정·개별 PR Merge·Production 실행 승인이 아니다.**
**Policy adoption evidence (not Source Merge approval):** [2026-10-27 정책 채택 기록](https://github.com/ranikun-labs/harness-foundation-docs/pull/49#issuecomment-6435342600). 이 기록은 #49 Source Merge를 별도로 승인하지 않는다. [2026-10-28 별도 검수 결과 인계](https://github.com/ranikun-labs/harness-foundation-docs/pull/49#issuecomment-6459790459) 역시 검수 증거일 뿐 Merge 승인 근거가 아니다.
**Source Merge approval trace:** #49의 직접 Owner 승인 링크는 여전히 `APPROVAL_LINK_UNKNOWN`이며 역사 기록을 소급 보정하지 않는다. #51 별도 Owner 조건부 Source Merge 및 발효 지시는 [#51 Owner 승인·검수 근거 기록](https://github.com/ranikun-labs/harness-foundation-docs/pull/51#issuecomment-6464130290)에서 범위를 구분해 보존한다(사용자 원 대화는 공개 URL 없음). 승인 근거와 실제 Merge 증거는 구분한다.
**Source Merge:** [PR #49](https://github.com/ranikun-labs/harness-foundation-docs/pull/49) 원 정책 Merge `256d0ec89f25770c0c0c15de2e6fe206675a549b` / 2026-10-28 12:23:26 KST; [PR #51](https://github.com/ranikun-labs/harness-foundation-docs/pull/51) 메타데이터 Closure Merge `769ff99309a266c677b30104015672cc07e3df83` / 2026-10-28 17:19:34 KST. **Owner 발효 결정 시각: 2026-10-28T17:20:26+09:00** (#49 Merge 시점으로 소급하지 않음).
**Canonical effective policy:** [Portfolio Work Management Governance v1.3 — §4](../governance/portfolio-work-management-governance.md)
**Independent technical review / final merge gate:** PR #49 기존 검수는 `f0f428f9… / STATIC_PASS_WITH_NOTES`; PR #51 고정 Base `256d0ec8…`/HEAD `b8382aba1f012166c7a58f7aeb95fa39a349c9d6`의 별도 READ-ONLY 검수는 `PASS_WITH_NOTES / BLOCKER 0 / MAJOR 0 / MINOR 0`라고 Owner가 전달했다. 요청 `gpt-6-sol / high / Fast OFF`의 실효값은 **UNKNOWN**이며 모델 설정 준수 PASS는 아니다. 발효 기록 후속 변경 자체의 별도 독립 Reviewer 검수는 **NOT_RUN**이며, Coordinator 정적 검증과 구분한다.

### Effective decision (2026-10-28)

전사 `진행 중 + 검토 중 ≤3` 상한을 대체한다.

**One Active Objective per Workstream, Parallel Execution within Objective.**

- Workstream은 Owner가 활성 목표 한 개를 선정한다. 해당 Objective의 하위 Jira는 실제 구현·검수 상태대로 진행할 수 있으며 상위 Epic과 함께 ACTIVE일 수 있다.
- 하나의 Objective에서 여러 Writer를 병렬 실행하되 **Writer Session별 Primary Jira 하나**, 독립 Branch/Worktree/변경 파일 소유권과 필요한 공통 계약의 Owner를 유지한다.
- `/async-batch` Fan-out 이전에 수정 범위·공용 Schema·Auth 계약·파일 충돌을 검사하며, Writer별 Reviewer·고정 HEAD·재검수·Integrator Fan-in 및 Human Merge/Production Gate를 보존한다.
- Explicit-only `work-start`/`jira-work`, Jira/Repository Write 승인, Independent Reviewer Read-only, Source of Truth/제품 Owner 경계는 변경하지 않는다.
- ACTIVE 숫자를 줄이기 위한 일괄 WAIT/Done 금지. 실제 Blocker/의존·완료 근거에 따라 이슈별 상태를 판단한다.

### Example (illustrative only)

로그인 Active Objective 한 개 아래 User Writer / Auth Writer / 독립 E2E Writer를 각 Primary Jira·Branch·Worktree로 분할한다. User/Principal ID, Token/Session, 인가, API/DB Migration의 소유권은 선행 합의하며, 공통 파일/Schema는 한 Writer에 지정하거나 직렬화한다. 다른 Workstream 소유 Shared Identity는 별도 Owner의 Primary Jira와 명시적 Dependency를 통해 사용한다. 각 PR PASS와 결합 로그인 E2E PASS는 별개다.

### Partial supersession scope (effective 2026-10-28)

- **Effective partial supersession:** DEC-065의 Consequences 중 `진행 중 + 검토 중` Portfolio WIP 최대 3개 제한과 이를 그대로 구현한 Governance v1.2 §4만 대체.
- **Remain valid:** DEC-065의 Jira/Git/GitHub/Confluence/AI Session별 정본, One Writer/Primary Jira, Scope·권한 경계, Independent Review, Human Merge/Production 및 Jira Taxonomy/Rollout.
- **Preservation:** DEC-065 원문과 2026-10-15 Governance v1.2 승인/병합 이력은 소급 수정하지 않는다.
- **Effective status:** v1.3/DEC-074는 **2026-10-28T17:20:26+09:00** Owner 발효 결정에 따라 EFFECTIVE. #49·#51 실 Merge SHA와 Owner 승인 근거를 분리 기록했다. DEC-065 중 전사 WIP≤3 항목만 대체하며 기존 Writer/Reviewer/Merge/Production Gate는 보존한다. 이 후속 활성화 기록의 별도 독립 Reviewer 검수는 NOT_RUN으로 남기며 수행됐다고 주장하지 않는다.
- **Jira migration:** 새 Objective Custom Field, 대량 Status 변경, Local Hook 자동 실행 및 타 Product 코드 수정은 본 Decision으로 승인하지 않는다.

---

## DEC-075 — 승인된 일은 기본적으로 끝까지 진행하고 마지막에 한 번 검수한다 (진행 방식 goal 기본값)

**Status:** accepted_with_constraints
**Owner / scope:** governance / oh-my-ai 진행 방식(Claude 런타임), 개발 흐름 검수 횟수
**Decision date:** 2026-12-08
**Approval source:** 2026-12-08 Order 세션 질문 박스에 대한 Owner 직접 응답 "추가, 기본 goal (추천)", "A. 자연어로도 끝까지 (추천)". 기록: [Jira RPL-349 코멘트 11182](https://ranikunlabs.atlassian.net/browse/RPL-349)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계). 구현은 [oh-my-ai PR #341](https://github.com/ranikun-labs/oh-my-ai/pull/341) 진행 중이며 병합 전이다. 이 기록은 구현 완료·발효를 주장하지 않는다.

문제: 승인된 일도 단계마다 멈추고 검수를 반복해 Owner 대기와 보고가 늘었다.
결정: oh-my-ai에 설정 `HARNESS_RUN_MODE=goal|step`을 추가하고 기본값을 `goal`로 한다.
`goal`은 승인된 Objective를 먼저 끝까지 구현하고 마지막에 독립 검수를 1회 받는다. MAJOR가 나올 때만
변경 범위 Delta 재검수를 하고 보고는 목표 단위로 1회 한다. `step`은 기존처럼 한 단계씩 진행한다.
Claude에서는 Owner가 승인한 Objective면 자연어 요청만으로도 끝까지 진행한다. 승인·범위가 없거나
모호하면 멈추고 묻는다. AI가 스스로 낸 제안은 제안으로만 남는다.

constraints: Owner 확인 고정 목록(운영 배포·운영 설정, DB 마이그레이션, main 승격, 보호 규칙 파일,
제품 보안·권한·인증, 비밀값)은 어떤 설정값으로도 풀 수 없다. 독립 검수·병합 Gate는 유지한다.
Codex `allow_implicit_invocation: false`는 이 결정의 범위 밖이며 그대로 유지한다.
consequences: 기본 동작이 바뀌므로 단계별 확인을 원하는 사용자는 `HARNESS_RUN_MODE=step`을 지정한다.
affected_docs: oh-my-ai `instructions/harness.md`(구현 PR #341에서 반영 예정)
partial_supersedes: 2026-12-02 Owner 결정(dev-main-flow Codex 정책)의 "긴 실행은 명시 호출만" 중
Claude 런타임 범위만. Codex 정책은 유지한다.
supersedes: []
superseded_by: []

---

## DEC-076 — oh-my-ai가 쓰면서 생긴 불편을 스스로 찾아 고치되, 반영은 PR 검수를 거친다

**Status:** accepted_with_constraints (구현 전)
**Owner / scope:** governance / oh-my-ai 자기 개선 루프
**Decision date:** 2026-12-08
**Approval source:** 2026-12-08 Order 세션 Owner 직접 응답 "바로 스킬 업데이트하고 근데 pr 검사는 한다" → 질문 박스 "그렇게 확정 (추천)". 기록: [Jira 에픽 RPL-354](https://ranikunlabs.atlassian.net/browse/RPL-354), 하위 RPL-355·RPL-352·RPL-351
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계). 구현 전이며 현재 자동 동작하지 않는다.

문제: 사용 중 생긴 반복 불편이 사람이 짚어주기 전까지 스킬·규칙에 반영되지 않는다.
결정: 감지 → AI가 작업 브랜치에서 스킬·규칙을 바로 수정 → AI가 PR 생성 → 테스트·독립 검수 →
통과하면 Owner에게 묻지 않고 병합하고 결과만 보고한다. 병합은 기존 "보고만 하는 병합"
규칙(RPL-290, RPL-316)을 그대로 따른다.

constraints: 반복·구조 문제만 대상이며 일회성 취향은 제외한다. 사용 기록은 원문 대신 요약만 남기고
민감 정보는 제외한다. 병합 전 Owner 확인 예외는 보호 규칙 파일, 운영 배포·설정, 비밀값,
필수 검사 약화다.
consequences: 하네스 변경 PR이 늘어난다. 동시 진행 PR 상한과 공유 파일 1개 규칙을 따른다.
evidence_refs: 레퍼런스는 Nous Research Hermes Agent의 closed learning loop다. MIT 라이선스로
알려졌으나 원본 LICENSE는 미확인이며 RPL-355에서 확인한다. 구조·규칙만 가져오고 출처를 남긴다.
rejected_alternative: Hermes처럼 검수 없이 즉시 반영하는 방식은 채택하지 않는다.
affected_docs:
  - oh-my-ai `skills/harness-automation/SKILL.md` (PR #354에서 자기 개선 경로를 DEC-076에 맞춤. 상태 필드는 미변경, 아래 보고 참조)
supersedes: []
superseded_by: []

---

## DEC-077 — 검수 등급별 모델 표를 고정한다 (RPL-366)

**Status:** accepted
**Owner / scope:** governance / oh-my-ai 독립 검수 모델·라운드 기준
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-366](https://ranikunlabs.atlassian.net/browse/RPL-366)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: 검수 등급별 모델·라운드 기준을 아래 표로 고정한다. 정본은 oh-my-ai `config/review-policy.json`이다.

- low: sonnet 1라운드
- standard: opus low, Delta 재검수 포함
- gate: opus medium, MAJOR가 0이 될 때까지 반복

constraints: 모델·강도는 활성 모델 정책이 우선하며, 정책에 없는 조합은 쓰지 않는다.
consequences: gate 등급은 MAJOR가 0이 될 때까지 반복하므로 검수 라운드가 늘 수 있다.
affected_docs: oh-my-ai `config/review-policy.json`
supersedes: []
superseded_by: []

---

## DEC-078 — 하네스 규칙 강제는 6개 층으로 분류하고 "약속만" 규칙은 단계적으로 옮긴다 (RPL-365)

**Status:** accepted_with_constraints
**Owner / scope:** governance / 하네스 규칙 강제 방식
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-365](https://ranikunlabs.atlassian.net/browse/RPL-365)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: 하네스 규칙이 실제로 어떤 층에서 막히는지 6개 층으로 분류한다.

- 6개 층: 훅 / CI / 스크립트 / 에이전트 도구 제한 / 스킬 / 상시 문서
- 강제 지도: [harness-enforcement-map.md](../governance/harness-enforcement-map.md)
- "약속만" 규칙은 훅 강제 에픽(RPL-364)에서 단계적으로 옮긴다.

constraints: 강제 지도가 현재 강제 수준의 기준이다. "약속만" 규칙을 한 번에 훅으로 바꾸지 않는다.
consequences: 상시 문서로만 남은 규칙은 AI 세션 준수에만 기대므로, 훅 전환 전까지 누락 가능성이 남는다.
affected_docs:
  - docs/governance/harness-enforcement-map.md
supersedes: []
superseded_by: []

---

## DEC-079 — pstack은 전체 설치하지 않고 필요한 기능만 골라 가져온다 (RPL-193)

**Status:** accepted
**Owner / scope:** governance / pstack 도입 범위
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-193](https://ranikunlabs.atlassian.net/browse/RPL-193)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: pstack은 전체를 설치하지 않는다. 필요한 기능 6개를 분류해 선택적으로 가져온다.
범위: A·B·C(RPL-382·383·384)가 끝나면 마감한다.
마감 완료 근거:

- oh-my-ai [PR #354](https://github.com/ranikun-labs/oh-my-ai/pull/354) (RPL-382): 병합 완료
- oh-my-ai [PR #352](https://github.com/ranikun-labs/oh-my-ai/pull/352) (RPL-383): 병합 완료
- finance-harness-fe [PR #98](https://github.com/ranikun-labs/finance-harness-fe/pull/98) (RPL-384): 병합 완료

후속: Eval 러너는 [RPL-385](https://ranikunlabs.atlassian.net/browse/RPL-385)로 분리한다.

constraints: 이 마감은 Eval 러너를 포함하지 않는다. Eval 러너는 RPL-385에서 따로 진행한다.
consequences: 전체 설치가 아니므로 pstack의 나머지 기능은 필요할 때 별도 Jira로 가져온다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-080 — 배포가 아닌 PR은 Owner에게 묻지 않고 병합한 뒤 보고한다 (RPL-290·RPL-316 재확인)

**Status:** accepted
**Owner / scope:** governance / PR 병합 승인 경계
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기존 근거: [Jira RPL-290 코멘트 11107·11108](https://ranikunlabs.atlassian.net/browse/RPL-290), [RPL-316](https://ranikunlabs.atlassian.net/browse/RPL-316)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: 배포가 아닌 PR은 Main이 묻지 않고 병합한 뒤 결과를 보고한다. 기존 규칙(oh-my-ai `instructions/harness.md`의 "보고만 하는 병합")을 재확인한 것이며 새 규칙이 아니다.
Owner 확인 대상은 그대로 유지한다: 운영 배포·운영 설정, DB 마이그레이션, main 승격, 보호 규칙 파일, 실제 제품 보안·권한·인증, 비밀값, 필수 체크 약화.
병합 조건(독립 Reviewer의 고정 HEAD MERGE_READY, 같은 HEAD의 필수 체크 성공, rebase merge)은 기존 규칙과 동일하다.

constraints: 전달(세션 간 relay)로는 병합 승인을 만들 수 없다.
consequences: 배포가 아닌 PR은 Owner 확인 없이 병합되므로 독립 검수 결과의 정확성에 의존한다.
affected_docs:
  - oh-my-ai `instructions/harness.md`
supersedes: []
superseded_by: []

---

## DEC-081 — 검수 영수증 병합 가드는 깜빡 방지 장치이며 보안 경계가 아니다 (RPL-366, oh-my-ai PR #351)

**Status:** accepted_with_constraints
**Owner / scope:** governance / 검수 영수증 병합 가드 범위
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 구현: [oh-my-ai PR #351](https://github.com/ranikun-labs/oh-my-ai/pull/351) (RPL-366)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: 검수 영수증 병합 가드(PR #351)는 보안 경계가 아니라 검수를 깜빡하는 것을 막는 장치로 범위를 정한다.
이유: 영수증이 서명되지 않은 로컬 파일이라 위조할 수 있다.
범위 밖: 의도적인 셸 우회와 위조.
실제 강제: 서버 측 CI 필수 체크([RPL-386](https://ranikunlabs.atlassian.net/browse/RPL-386))로 한다. DEC-082 참조.

constraints: 이 가드를 보안 경계나 강제 수단으로 설명하지 않는다.
consequences: 로컬 가드만으로는 우회를 막을 수 없으므로 최종 강제는 서버 측 CI에 의존한다.
affected_docs:
  - oh-my-ai PR #351 변경 범위
supersedes: []
superseded_by: []

---

## DEC-082 — master 보호 규칙은 CI 필수 체크만 걸고 리뷰어 승인 필수는 넣지 않는다 (RPL-386)

**Status:** accepted
**Owner / scope:** governance / master 보호 규칙
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-386](https://ranikunlabs.atlassian.net/browse/RPL-386)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: master 보호 규칙에 Required reviewers/approvals(리뷰어 승인 필수)를 넣지 않는다. 기존 결정을 유지한다.
근거: oh-my-ai `server/deploy/README.md`.
필수 상태 체크(Required status checks)는 모든 PR에서 도는 2개만 건다.

- "All scripts/test-* on Node 22"
- "validate-source"

경로 필터가 있는 체크(user-local-state, F4 native fixtures)는 필수로 두지 않는다. 해당 파일을 건드리지 않는 PR에서는 체크가 돌지 않아 병합이 영원히 대기하기 때문이다.

constraints: 필수 체크를 추가할 때는 모든 PR에서 실행되는 체크만 필수로 건다.
consequences: 리뷰어 승인이 기계적으로 강제되지 않으므로 검수 강제는 독립 검수 절차와 DEC-081의 서버 측 체크에 의존한다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-083 — Owner 결정은 기록 지시 없이 결정 로그에 자동으로 따라붙게 한다 (RPL-389)

**Status:** accepted
**Owner / scope:** governance / Owner 결정 기록 자동화
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-389](https://ranikunlabs.atlassian.net/browse/RPL-389)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: Owner 결정은 기록을 따로 지시하지 않아도 결정 로그에 자동으로 따라붙도록 훅으로 강제한다.
구현 상태: 이 기록은 결정만 남긴다. 훅 구현은 RPL-389에서 진행하며, 이 문서는 구현 완료를 주장하지 않는다.

constraints: 훅이 구현되기 전까지는 기존 수동 기록 규칙(Owner 결정 확정 즉시 한 줄 추가)을 따른다.
consequences: 훅 구현 전에는 기록 누락이 생길 수 있다.
affected_docs: []
supersedes: []
superseded_by: []


## DEC-084 — 통합 브랜치는 dev로 통일하고 main은 운영 승격에만 쓴다 (RPL-264·RPL-392)

**Status:** accepted
**Owner / scope:** governance / 서비스 저장소 통합 브랜치·dev 배포 브랜치 기준
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-264 코멘트 11227](https://ranikunlabs.atlassian.net/browse/RPL-264), 브랜치 이름 규칙 [RPL-392](https://ranikunlabs.atlassian.net/browse/RPL-392)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: 지금은 개발 서버 구축 단계이므로, 모든 서비스 저장소의 통합 브랜치이자 dev 배포 브랜치를 `dev`로 통일한다.
흐름은 작업 브랜치 → dev이며, main은 나중에 운영 승격 때 쓴다(작업 → dev → main).
작업 브랜치 이름은 `<type>/RPL-<n>-<slug>` 형식을 쓴다.

constraints: 이 결정은 RPL-264의 main 단일 운영 결정을 대체한다. 이 로그에는 기존 main 단일 운영 항목이 없어 표시할 줄이 없다.
consequences: 저장소별 dev 브랜치 생성, 기본 브랜치·보호 규칙 정리가 필요하다. 이 기록은 그 작업이 끝났다고 주장하지 않는다.
affected_docs: []
supersedes: []
superseded_by: []

---


## DEC-085 — GitHub·OIDC·IAM 설정의 정본은 platform-infra Terraform이고 변경은 운영 세션만 맡는다 (RPL-400)

**Status:** accepted
**Owner / scope:** governance / GitHub 설정·OIDC·IAM 설정의 정본과 변경 주체
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-400](https://ranikunlabs.atlassian.net/browse/RPL-400). 관련: [RPL-393](https://ranikunlabs.atlassian.net/browse/RPL-393)(GitHub 설정), [RPL-397](https://ranikunlabs.atlassian.net/browse/RPL-397)(AWS 역할·권한 상한)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:
- GitHub 설정과 OIDC·IAM 설정의 정본은 platform-infra Terraform이다.
- 이 설정의 변경은 운영 세션만 맡는다. 다른 세션은 운영 세션에 티켓으로 요청한다.
- Owner는 처음 한 번만 직접 설정한다. 대상은 GitHub App, environment 보호, 비밀값이다. 이후에는 Terraform plan을 승인만 한다.
- OIDC 역할을 서비스·환경별로 나누는 구조는 유지한다. 최소 권한을 지키기 위해서다.

constraints: 운영 세션 밖에서 GitHub·OIDC·IAM 설정을 직접 바꾸지 않는다. Owner 최초 설정 이후의 변경은 plan 승인 절차를 거친다.
consequences: 설정 변경이 운영 세션 대기열을 거치므로 긴급 변경의 리드타임이 늘어난다. 반대로 콘솔 수동 변경으로 정본이 어긋나는 위험은 줄어든다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-086 — 검수 모델을 Codex·Claude 통합 5등급으로 확장하고 모델 이름은 비공개 정책에 둔다 (RPL-395)

**Status:** accepted
**Owner / scope:** governance / oh-my-ai 독립 검수 등급(Codex·Claude 통합)·모델 이름의 공개/비공개 경계
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08(통합 모델 전략 지시 + 모델 표 위치 질문에서 "비공개 v5.3 + 공개는 등급 구조만" 선택). 기록: [Jira RPL-395](https://ranikunlabs.atlassian.net/browse/RPL-395)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:
- 검수 등급을 LOW·STANDARD·HIGH·GATE·EXPERT 5단계로 확장한다.
  - LOW: 문서, 단순 변경, 저위험 검사기.
  - STANDARD: 일반 기능, 리팩터링, 일반 스크립트.
  - HIGH: 복잡한 로직, 동시성, DB, 인프라.
  - GATE: 보안, 권한, 승인 경계, 운영 안전장치.
  - EXPERT: 치명적 위험, 중대 아키텍처, Reviewer 판단 충돌, 최종 감사.
  - 병합한다는 이유만으로 GATE로 올리지 않는다. Source Merge·Owner 승인 계약은 등급과 별개다.
- 잠정 등급은 Main이 정하고, Reviewer는 등급을 올릴 수만 있다.
  - 중간 조합(예: STANDARD 추가 분석, GATE 정밀 분석)은 필수 단계가 아니다. 위험 근거가 있을 때만 고르는 선택적 상향이다.
  - 단계를 순차로 밟지 않는다.
- 역할을 나눈다. Main은 판단·분배·취합만 한다.
  - Writer와 Reviewer가 같은 모델이어도 독립 실행 주체면 허용한다.
  - Main 직접 확인, Writer 자체 검증, 독립 Reviewer 검수는 서로 다른 결과로 기록한다.
- 사용량 한도에 대비해 동급 대체 Reviewer를 승인해 둔다.
  - 대체 Reviewer는 다른 Provider의 같은 등급 기본값이다. 한 Provider 한도로 전체 검수를 막지 않기 위해서다.
  - 대체는 등급 하향이 아니다.
  - 대체 조건: 활성 정책 허용, 실제 독립 실행 가능, 요청 강도 적용, Writer·Main과 독립, 같은 고정 HEAD.
  - 한도 오류는 반복 호출하지 않는다.
  - 대체 Reviewer도 없으면 그 Lane만 BLOCKED로 둔다.
- 공개/비공개 경계를 나눈다.
  - 등급별 구체 모델 이름(Provider별 기본값)은 비공개 정책(ai-instructions 정책 v5.3)과 비공개 활성 model-policy에 둔다.
  - 공개 oh-my-ai에는 등급 구조, 상향 규칙, 대체 규칙, 등급별 허용 판정 장치만 둔다. 공개 계약 `docs/contracts/model-policy.md`의 "공개 소스에는 모델 이름 없음" 원칙과 맞춘다.
  - DEC-077의 공개 `config/review-policy.json` 모델 이름은 Runtime 확인 후 제거하는 이행 대상이다.
- 모델 선택 근거로 Owner가 제공한 벤치마크(비용·속도·점수)를 참고한다.
  - 출처와 방법론이 확인되지 않았으므로 실제 코드 검수 품질의 확정 근거로 보지 않는다.
  - 실제 Reviewer 성과로 추후 보정한다.
- DEC-077을 확장한다(대체하지 않음). DEC-077은 수정하지 않는다.

constraints:
- 비공개 정책 v5.3 발효는 Owner 발효 승인과 비공개 정본 병합이 모두 확인된 때부터 한다.
- 전역 설치와 활성 정책 apply는 Owner 확인 대상이다.
- 실제 Runtime에서 검증하지 못한 항목은 NOT_RUN 또는 UNKNOWN으로 둔다.

consequences: 영수증 병합 가드가 단일 Claude 모델 순서 대신 등급별 허용 판정을 써야 한다. 이 변경 전에는 Codex Reviewer 검수가 영수증에서 거부될 수 있다. 변경 후에는 거부되지 않는다.
affected_docs:
- oh-my-ai `config/review-policy.json`
- oh-my-ai `contracts/model-policy.schema.json`
- oh-my-ai `docs/contracts/model-policy.md`
- oh-my-ai `scripts/lib/review-receipt.mjs`
- oh-my-ai `skills/agent-review/SKILL.md`
- 비공개 ai-instructions 정책 v5.3(경로는 비공개 위치에만 기록, 내용 비공개)
supersedes: []
superseded_by: []

---

## DEC-087 — docs 전용 저장소도 DEC-080의 보고만 하는 병합을 적용하고 main을 dev 역할로 본다 (RPL-400)

**Status:** accepted
**Owner / scope:** governance / docs 전용 저장소의 PR 병합 승인 경계(DEC-080 적용 범위)
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. harness-foundation-docs #70 병합 질문에 대한 답 "병합 + 앞으로도 보고만 (Recommended)". 근거: [harness-foundation-docs PR #70](https://github.com/ranikun-labs/harness-foundation-docs/pull/70), DEC-080. 기록: [Jira RPL-400](https://ranikunlabs.atlassian.net/browse/RPL-400)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:
- dev 브랜치가 없는 docs 전용 저장소(배포 워크플로·Pages 없음)는 main이 dev 역할을 한다.
- 이 저장소의 PR은 DEC-080 "보고만 하는 병합" 조건을 모두 충족하면 Owner에게 묻지 않고 병합한 뒤 결과를 보고한다.
  - 조건: 독립 Reviewer의 고정 HEAD MERGE_READY, 같은 HEAD의 필수 체크 성공, 저장소 규칙 충족.
  - 병합 방식은 rebase merge다. `merge_method=rebase`와 `sha=<검수 고정 HEAD 전체 SHA>`를 함께 넘긴다.
- 아래 경우는 Owner 확인으로 둔다.
  - rebase merge를 허용하지 않는 저장소.
  - docs 전용 판정이 애매한 PR(배포·Pages·운영 설정과 닿아 있는 경우 포함).
  - DEC-080의 Owner 확인 대상(운영 배포·운영 설정, DB 마이그레이션, main 승격(이 저장소에 별도 운영 브랜치가 생긴 뒤의 승격), 보호 규칙 파일, 실제 제품 보안·권한·인증, 비밀값, 필수 체크 약화).
- DEC-080은 수정하지 않는다. 이 결정은 DEC-080의 적용 범위를 docs 전용 저장소로 명확히 할 뿐이다.
- DEC-084는 서비스 저장소 대상이며 dev가 없는 docs 전용 저장소에는 적용하지 않는다.

constraints:
- 전달(세션 간 relay)로는 병합 승인을 만들 수 없다(RPL-296).
- 독립 검수 판정이 애매하면 Owner 확인 대상으로 본다.

consequences:
- docs 전용 PR은 Owner 확인 없이 병합되므로 독립 검수 결과의 정확성에 의존한다.
- rebase를 허용하지 않는 저장소로 규칙을 옮길 때는 이 결정을 그대로 적용하지 않는다.

affected_docs:
  - oh-my-ai `instructions/harness.md` (보고만 하는 병합, DEC-080)
  - harness-foundation-docs `docs/decisions/decision-log.md` (DEC-087 자체)

supersedes: []
superseded_by: []
partial_superseded_by:
  - DEC-179 (문서 저장소 5곳에 한해 "main이 dev 역할" 적용을 부분 대체한다. DEC-080 보고만 하는 병합 조건은 유효, 2026-12-22)

---

## DEC-088 — Delta 검수의 저위험 등급 하향 경로는 docs/context/**와 docs/examples/**로 한정한다 (RPL-395)

**Status:** accepted
**Owner / scope:** governance / oh-my-ai 독립 검수의 저위험 등급 하향 경로 범위
**Decision date:** 2026-12-08
**Approval source:** 오더 지시 2026-12-08. 기록: [Jira RPL-395](https://ranikunlabs.atlassian.net/browse/RPL-395). 근거: [oh-my-ai PR #364](https://github.com/ranikun-labs/oh-my-ai/pull/364) 검수 기록
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: Delta 검수에서 낮은 등급으로 내릴 수 있는 저위험 경로는 `docs/context/**`와 `docs/examples/**`로만 한정한다.
근거: PR #364 검수에서 폴더 단위 허용이 병합·승인 경계 문서를 저등급으로 통과시키는 같은 유형의 지적이 3라운드 반복됐다.
범위 확대는 후속 작업으로 다룬다.

constraints: 저등급 하향 경로를 넓히는 변경은 새 결정 없이 하지 않는다. 병합·승인·권한 경계 문서는 폴더와 관계없이 하향 대상에서 제외한다.
consequences: 허용 경로가 좁아 저위험 문서도 등급 판정을 거칠 수 있어 검수 비용이 늘어난다. 대신 경계 문서가 폴더 규칙으로 빠져나가는 위험은 줄어든다. 이 기록은 판정 장치 구현 완료를 주장하지 않는다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-089 — 승인된 모델 정책은 클라우드 세션에서도 적용하되 승인 병합된 ACTIVE 정책만 비대화형으로 설치한다 (RPL-414)

**Status:** accepted
**Owner / scope:** governance / 모델 정책 설치 경로(클라우드 세션, 모든 사용자가 쓰는 제품 기능)
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 승인 문구: "클라우드 경로 만들기", "사용자별 신뢰 출처 등록". 기록: [Jira RPL-414](https://ranikunlabs.atlassian.net/browse/RPL-414)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:
- 클라우드 세션의 비대화형 설치는 사용자별 신뢰 출처(저장소 + 브랜치)를 승인 출처로 삼는다.
- 신뢰 출처는 사용자가 한 번 등록한다. 등록은 TTY 확인이 있는 명령 또는 Owner가 승인한 클라우드 환경 설정으로 한다.
- 설치 대상은 등록된 신뢰 출처 브랜치에 병합된 ACTIVE 정책뿐이다.
- 대화형 apply 경로는 바꾸지 않는다.
- 이 기능은 모든 사용자가 쓰는 제품 기능이다.

구현 상태: 이 기록은 결정만 남긴다. 설치 경로 구현은 RPL-414에서 진행하며, 이 문서는 구현 완료를 주장하지 않는다.

constraints:
- DEC-086의 '활성 정책 apply는 Owner 확인 대상' 조항은 클라우드 비대화형 경로에 한해 '등록된 신뢰 출처 브랜치에 병합된 ACTIVE 정책'으로 대체한다.
- 미병합·초안 정책은 비대화형으로 설치하지 않는다.
- 공개 레포에는 정책 내용과 모델 이름을 적지 않는다.

consequences: 클라우드 세션에 비대화형 설치 경로가 생긴다. 신뢰 출처 등록이나 병합 상태 확인이 빠지면 미승인 정책이 설치될 수 있다. 사용자별 신뢰 출처 등록 상태를 관리하는 비용이 생긴다. 구현 전에는 기존 수동 apply 절차를 따른다.
affected_docs:
- oh-my-ai `docs/contracts/model-policy.md`
supersedes:
  - DEC-086 constraint(활성 정책 apply Owner 확인) — 클라우드 비대화형 경로 한정
superseded_by: []

---

## DEC-090 — 제3자 설치의 Jira·Confluence·Tech Hive 자동 세팅은 사이트 설정과 연결 계층으로 하고 착수는 보류한다 (RPL-410)

**Status:** accepted
**Owner / scope:** governance / 제3자 설치 시 외부 협업 도구 자동 세팅 방식
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08 ("티켓 생성해두고 일단 나중에"). 기록: [Jira RPL-410](https://ranikunlabs.atlassian.net/browse/RPL-410)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:
- 제3자 설치 시 Jira·Confluence·Tech Hive 자동 세팅은 자체 티켓 시스템을 만들지 않는다.
- 대신 사이트 설정과 연결(connect) 계층으로 처리한다.
- 에픽만 만들고 착수는 보류한다.

구현 상태: 이 기록은 방향과 보류만 남긴다. 착수 전까지 구현을 주장하지 않는다.

constraints: 착수는 Owner 재확인 후에 한다. 자체 티켓 시스템 구현은 이 결정 범위 밖이다.
consequences: 외부 도구 사이트 설정에 의존하므로 도구별 설정 차이가 생긴다. 연결 계층을 유지하는 비용이 들지만, 티켓 시스템을 자체로 가지는 유지보수 부담은 피한다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-091 — Platform V2는 Spring·SCG·Core·Identity·제품 구조를 유지하고, 꺼져도 되는 경로만 서버리스로 둔다 (RPL-422)

**Status:** accepted
**Owner / scope:** core / Platform V2 방향
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-422](https://ranikunlabs.atlassian.net/browse/RPL-422)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: Spring·SCG·Core·Identity·제품 구조를 유지하고 전체 서버리스 이전은 하지 않는다. 서버리스는 Dev AI 인증·베타 온보딩·Snapshot 1화면처럼 꺼져도 되는 경로에만 쓴다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 서버리스 대상은 위 세 경로로 한정한다. 나머지 제품 경로의 서버리스 이전은 이 결정 범위 밖이다.
consequences: 런타임이 둘로 나뉘어 운영 지점이 늘지만, 전체 이전 비용과 Spring 자산 재작성 위험은 피한다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-092 — Dev AI MCP 인가 서버는 자체 OAuth Lambda를 우선하고 관리형 AS는 실패 시 대안으로 둔다 (RPL-422, RPL-282)

**Status:** accepted
**Owner / scope:** core / Platform V2 방향
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-422](https://ranikunlabs.atlassian.net/browse/RPL-422), [Jira RPL-282](https://ranikunlabs.atlassian.net/browse/RPL-282)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: Dev AI MCP 인가 서버는 검증된 라이브러리를 쓴 자체 OAuth Lambda를 우선한다. 관리형 Authorization Server는 자체 구현이 실패할 때의 대안으로 둔다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 자체 구현은 검증된 라이브러리 사용을 전제로 한다. 구현 세부는 P1 독립 설계 검수 후 확정한다(DEC-099).
consequences: 자체 OAuth 운영 책임(키 회전·토큰 폐기·보안 패치)을 Ranikun이 진다. 관리형 AS로 바꾸면 이 책임은 줄지만 외부 의존이 생긴다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-093 — V2 상태 저장소는 DynamoDB On-demand로 하고 계정 정본은 복제하지 않는다 (RPL-422)

**Status:** accepted
**Owner / scope:** core / Platform V2 방향
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-422](https://ranikunlabs.atlassian.net/browse/RPL-422)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: V2 상태 저장소는 DynamoDB On-demand로 한다. 계정 정본을 V2 저장소에 복제하지 않는다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 계정 정본은 기존 Identity 저장소가 계속 소유한다. V2는 계정을 참조만 한다.
consequences: 참조 방식이므로 계정 상태 전파 지연과 정합성 확인 로직이 필요하다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-094 — DEV·베타 유휴 종료는 10분으로 하고 PROD 정책은 바꾸지 않는다 (RPL-422, RPL-430)

**Status:** accepted
**Owner / scope:** core / Platform V2 방향
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-422](https://ranikunlabs.atlassian.net/browse/RPL-422), [Jira RPL-430](https://ranikunlabs.atlassian.net/browse/RPL-430)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: DEV와 베타 환경의 유휴 종료 시간을 10분으로 한다. PROD 정책은 바꾸지 않는다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: PROD에는 적용하지 않는다. 적용 범위는 DEV·베타 환경으로 한정한다.
consequences: 유휴 종료 후 콜드 시작 지연이 생긴다. 개발·베타 사용자가 이를 감수하는 전제다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-095 — 제품 공통 인증은 서버리스화하지 않고 제품 인증·Redis 역할을 유지한다 (RPL-422)

**Status:** accepted
**Owner / scope:** core / Platform V2 방향
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-422](https://ranikunlabs.atlassian.net/browse/RPL-422)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: 제품 공통 인증은 서버리스화하지 않는다. 제품 인증과 Redis의 현재 역할을 유지한다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 공통 인증은 기존 Spring 경로에 남는다. 서버리스 경로가 공통 인증 상태를 소유하지 않는다.
consequences: 서버리스 경로가 공통 인증에 의존하므로 호출 지연과 장애 전파 경로를 함께 관리해야 한다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-096 — DEV Redis는 외부 Upstash(TLS)를 실제 운영 구성으로 인정하고 AWS Valkey로 옮기지 않는다 (RPL-423)

**Status:** accepted
**Owner / scope:** core / Platform V2 방향
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-423](https://ranikunlabs.atlassian.net/browse/RPL-423)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: DEV Redis는 외부 Upstash(TLS 연결)를 실제 운영 구성으로 인정한다. AWS Valkey로 이전하지 않는다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 외부 계정 소유와 운영 조건 확인은 Owner 후속 확인 사항으로 남긴다. 이 결정은 DEV 범위에 한정하며 DEC-071의 운영 Valkey 결정과 충돌하지 않는다.
consequences: 외부 서비스 의존과 TLS 연결 설정 관리가 늘어난다. AWS 내부 통합 이점은 포기한다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-097 — Snapshot 읽기 전용 토큰은 수명 7일과 DynamoDB 폐기 마커로 즉시 차단한다 (RPL-422)

**Status:** accepted
**Owner / scope:** core / Platform V2 방향
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-422](https://ranikunlabs.atlassian.net/browse/RPL-422)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: Snapshot 읽기 전용 토큰의 수명은 7일로 한다. 폐기 시에는 DynamoDB 폐기 마커로 즉시 차단한다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 토큰 만료 전이라도 폐기 마커가 있으면 즉시 거부한다. 마커 조회 실패 시 허용하지 않는다(fail-closed).
consequences: 요청마다 마커 조회 비용과 지연이 생긴다. 대신 7일 수명 내 유출 토큰을 즉시 무효화할 수 있다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-098 — RPL-292 금지 범위는 제품 로그인·토큰 동작 변경으로 좁히고 MCP용 내부 확인 API·계정 상태 이벤트는 별도 PR로 한다 (RPL-292)

**Status:** accepted
**Owner / scope:** core / Platform V2 방향
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-292](https://ranikunlabs.atlassian.net/browse/RPL-292)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: RPL-292의 금지 범위는 "제품 로그인·제품 토큰 동작 변경"만으로 좁힌다. MCP용 내부 확인 API와 계정 상태 이벤트는 Owner 승인 후 별도 PR로 진행한다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 금지 범위 밖이라도 승인 없이 바로 구현하지 않는다. 별도 PR은 승인 범위 안에서만 연다.
consequences: 금지 범위가 좁아져 작업 가능 범위는 넓어지지만, 내부 API 노출 면이 늘어나므로 별도 검수가 필요하다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-099 — 착수 순서는 RPL-174 최우선, V2 P0·P3 선행, P1·P4는 독립 설계 검수 후로 한다 (RPL-422, RPL-433)

**Status:** accepted
**Owner / scope:** core / Platform V2 방향
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-422](https://ranikunlabs.atlassian.net/browse/RPL-422), [Jira RPL-433](https://ranikunlabs.atlassian.net/browse/RPL-433)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: 착수 순서는 RPL-174를 최우선으로 한다. V2는 P0·P3를 먼저 진행한다. P1(자체 OAuth Lambda)과 P4(Snapshot)는 Fable 독립 설계 검수 후에 착수한다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: P1·P4는 독립 설계 검수 통과 전 구현을 시작하지 않는다.
consequences: P1·P4가 뒤로 밀려 전체 일정이 길어질 수 있다. 대신 인증·토큰 설계 결함을 구현 전에 잡는다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-100 — MCP 클라이언트 등록은 CIMD와 허용 목록으로 한다 (RPL-282)

**Status:** accepted
**Owner / scope:** core / Platform V2 방향
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 기록: [Jira RPL-282](https://ranikunlabs.atlassian.net/browse/RPL-282)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: MCP 클라이언트 등록은 CIMD(Client ID Metadata Document) 방식과 허용 목록을 함께 쓴다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 허용 목록에 없는 클라이언트 메타데이터는 등록하지 않는다.
consequences: 허용 목록 운영 부담이 생긴다. 대신 임의 클라이언트의 자동 등록을 막는다.
affected_docs: []
supersedes: []
superseded_by: []

---


## DEC-101 — Snapshot 토큰은 Identity(Core)가 발급하고, 로그인 응답은 바꾸지 않고 별도 발급 엔드포인트로 둔다 (RPL-446)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 근거: RPL-433 Fable 검수 코멘트 11264. 기록: [Jira RPL-446](https://ranikunlabs.atlassian.net/browse/RPL-446)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: Snapshot 토큰 발급 주체는 Identity(Core)다. 로그인 응답은 바꾸지 않고, 별도 발급 엔드포인트를 둔다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 없음(Owner 결정 표 원문 범위만 기록).
consequences: 없음(표 원문 외 영향은 기록하지 않음).
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-102 — Snapshot 토큰 수명은 7일로 유지하되, Snapshot이 숫자만 노출할 때만 유지한다. 식별 정보가 들어가면 재검수 후 수명을 줄인다 (RPL-446, RPL-451) [잠정]

**Status:** accepted (잠정)
**Owner / scope:** core / Platform V2 인증
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 근거: RPL-433 Fable 검수 코멘트 11264. 기록: [Jira RPL-446](https://ranikunlabs.atlassian.net/browse/RPL-446), [Jira RPL-451](https://ranikunlabs.atlassian.net/browse/RPL-451)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: Snapshot 토큰 수명 7일을 유지한다. 단 Snapshot이 숫자만 노출할 때만 유지한다. 식별 정보가 들어가면 재검수 후 수명을 줄인다. [잠정]

#79(7ce36ab)로 구체화: [V2 인증 계약 §7.2](../contracts/backend-service-foundation/platform-v2-auth-contract.md)가 숫자 전용 조건과 식별 정보 추가 시 재검수 규칙을 정한다.

잠정 — V2 인증 계약(RPL-446)과 독립 Delta 검수 후 확정 (Owner 2026-12-08)

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 없음(Owner 결정 표 원문 범위만 기록).
consequences: 없음(표 원문 외 영향은 기록하지 않음).
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-103 — P1 계정 상태 모델은 최소안으로 한다. 상태 행이 없으면 거부하고, 정지는 수동 차단 절차로만 한다 (RPL-447) [잠정]

**Status:** accepted (잠정)
**Owner / scope:** core / Platform V2 인증
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 근거: RPL-433 Fable 검수 코멘트 11264. 기록: [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: P1 계정 상태 모델은 최소안으로 한다. 상태 행이 없으면 거부하고, 정지는 수동 차단 절차로만 한다. [잠정]

#79(7ce36ab)로 구체화: [V2 인증 계약 §3.9](../contracts/backend-service-foundation/platform-v2-auth-contract.md)가 자동 정지·셀프 정지·이벤트 동기화 제외와 WITHDRAWN 전이 보류를 정한다.

잠정 — V2 인증 계약(RPL-446)과 독립 Delta 검수 후 확정 (Owner 2026-12-08)
사유: 상태 유실 대응.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 없음(Owner 결정 표 원문 범위만 기록).
consequences: 없음(표 원문 외 영향은 기록하지 않음).
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-104 — MCP access 토큰은 요청마다 계정 상태를 조회하고, DynamoDB 장애 시 MCP는 실패한다(fail-closed) (RPL-446) [잠정]

**Status:** accepted (잠정)
**Owner / scope:** core / Platform V2 인증
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 근거: RPL-433 Fable 검수 코멘트 11264. 기록: [Jira RPL-446](https://ranikunlabs.atlassian.net/browse/RPL-446)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: MCP access 토큰은 요청마다 계정 상태를 조회한다. DynamoDB 장애 시 MCP는 실패한다(fail-closed). [잠정]

#79(7ce36ab)로 구체화: [V2 인증 계약 §3.7·§3.8](../contracts/backend-service-foundation/platform-v2-auth-contract.md)이 경로별 반영 시점과 DynamoDB 장애 시 503 응답을 정한다.

잠정 — V2 인증 계약(RPL-446)과 독립 Delta 검수 후 확정 (Owner 2026-12-08)
사유: 상태 유실 대응.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 없음(Owner 결정 표 원문 범위만 기록).
consequences: 없음(표 원문 외 영향은 기록하지 않음).
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-105 — refresh 토큰 회전에 grace period를 두지 않는다 (RPL-446)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 근거: RPL-433 Fable 검수 코멘트 11264. 기록: [Jira RPL-446](https://ranikunlabs.atlassian.net/browse/RPL-446)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: refresh 회전 grace를 두지 않는다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 없음(Owner 결정 표 원문 범위만 기록).
consequences: 없음(표 원문 외 영향은 기록하지 않음).
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-106 — 로그아웃은 폐기 3종(마커·세션·blacklist)이 모두 성공해야 성공 응답을 한다 (RPL-446, RPL-427) [잠정]

**Status:** accepted (잠정)
**Owner / scope:** core / Platform V2 인증
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 근거: RPL-433 Fable 검수 코멘트 11264. 기록: [Jira RPL-446](https://ranikunlabs.atlassian.net/browse/RPL-446), [Jira RPL-427](https://ranikunlabs.atlassian.net/browse/RPL-427)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: 로그아웃은 폐기 3종(마커·세션·blacklist)이 모두 성공해야 성공 응답을 한다. [잠정]

#79(7ce36ab)로 구체화: [V2 인증 계약 §9.2–§9.8](../contracts/backend-service-foundation/platform-v2-auth-contract.md)이 실행 순서, 서버리스 선처리(성공 응답 아님), 상태 구분, Redis 잔여 위험(O-13, 미확정)을 정한다. 이 결정의 문구는 바꾸지 않는다.

잠정 — V2 인증 계약(RPL-446)과 독립 Delta 검수 후 확정 (Owner 2026-12-08)
사유: 부분 실패 처리.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 없음(Owner 결정 표 원문 범위만 기록).
consequences: 없음(표 원문 외 영향은 기록하지 않음).
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-107 — 개인정보 암호화(RPL-424)는 P4 착수 조건에서 빼고 별도 보안 과제로 두며, 베타 실데이터 투입 전 필수로 한다 (RPL-424)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 근거: RPL-433 Fable 검수 코멘트 11264. 기록: [Jira RPL-424](https://ranikunlabs.atlassian.net/browse/RPL-424)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: 개인정보 암호화(RPL-424)는 P4 착수 조건에서 뺀다. 별도 보안 과제로 두며, 베타 실데이터 투입 전 필수다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 없음(Owner 결정 표 원문 범위만 기록).
consequences: 없음(표 원문 외 영향은 기록하지 않음).
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-108 — KMS 키는 2개로 고정한다. Auth용 1개, Snapshot용 1개다 (RPL-450)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증
**Decision date:** 2026-12-08
**Approval source:** Owner 결정 2026-12-08. 근거: RPL-433 Fable 검수 코멘트 11264. 기록: [Jira RPL-450](https://ranikunlabs.atlassian.net/browse/RPL-450)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: KMS 키는 2개로 고정한다. Auth용 1개, Snapshot용 1개다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 없음(Owner 결정 표 원문 범위만 기록).
consequences: 없음(표 원문 외 영향은 기록하지 않음).
affected_docs: []
supersedes: []
superseded_by: [DEC-117 (KMS 키 2개 중 Auth 키 부분, 본문 미변경)]

---


## DEC-109 — 운영 배포 승인 분리 전까지 운영 배포 PR은 병합 전 Owner 확인을 유지한다 (RPL-459, RPL-364)

**Status:** accepted
**Owner / scope:** core / 개발 하네스 배포 게이트
**Decision date:** 2026-12-09
**Approval source:** Owner 결정 2026-12-09. 근거: Jira RPL-459 코멘트 11300·11304 (https://ranikunlabs.atlassian.net/browse/RPL-459), Jira RPL-364 코멘트 11291 (https://ranikunlabs.atlassian.net/browse/RPL-364). 기록: [Jira RPL-459](https://ranikunlabs.atlassian.net/browse/RPL-459), [Jira RPL-364](https://ranikunlabs.atlassian.net/browse/RPL-364)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 실효 검증이 끝날 때까지, 실제 운영 배포를 일으키는 PR은 병합 전 Owner 확인을 유지한다.
- 승인은 Repo·PR 번호·고정 HEAD SHA·승인 범위에 묶는다. HEAD가 바뀌면 승인은 무효다.
- 조건이 충족된 경우에만 AI가 pr-finish를 실행하고, 실제 병합 SHA와 배포 결과까지 확인한다.
- 소스 병합 성공과 운영 배포 성공은 별도 상태로 기록한다.
- 이 결정은 RPL-459 완료 전까지의 전환기 계약이다. 최종 목표는 소스 병합과 운영 배포 승인의 분리다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: RPL-459 완료 전까지 운영 배포 PR 병합 전 Owner 확인 유지.
consequences: 소스 병합과 운영 배포는 별도 상태로 기록한다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-110 — 검수 영수증 검증을 GitHub 서버 측 필수 체크로 올린다 (RPL-401, RPL-393)

**Status:** accepted_with_constraints
**Owner / scope:** core / 개발 하네스 병합 게이트
**Decision date:** 2026-12-09
**Approval source:** Owner 결정 2026-12-09. 근거: Jira RPL-364 코멘트 11291 (https://ranikunlabs.atlassian.net/browse/RPL-364). 기록: [Jira RPL-401](https://ranikunlabs.atlassian.net/browse/RPL-401), [Jira RPL-393](https://ranikunlabs.atlassian.net/browse/RPL-393)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 검수 영수증 검증을 GitHub 서버 측 필수 체크로 올린다.
- 신뢰된 base 브랜치의 검증 코드만 쓴다.
- 필수 체크의 발행 앱을 지정한다.
- 같은 앱의 다른 워크플로가 같은 이름의 체크를 발행하는 경우도 막는다.
- 필수 워크플로 출처 강제 기능은 플랜 지원 여부를 먼저 확인한다.
- PR의 비신뢰 코드·입력·의존성이 검증 권한이나 비공개 정책에 접근하지 못하게 한다.
- 실제 Ruleset 적용은 Owner Gate다.

한계 (명시):

- 공유 계정으로는 검수자와 작성자의 신원을 기술적으로 분리하지 못한다.
- 봇 계정·서명 서버는 후속으로 미룬다.
- 위조 방지가 완성됐다고 보고하지 않는다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 공유 계정 신원 분리 불가 한계를 명시한다. 실제 Ruleset 적용은 Owner Gate.
consequences: 봇 계정·서명 서버 도입 전까지 검수 영수증의 위조 방지는 완성되지 않은 상태다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-111 — Fable 검수 허용은 활성 비공개 모델 정책에서만 관리한다 (RPL-458)

**Status:** accepted
**Owner / scope:** core / 모델 정책
**Decision date:** 2026-12-09
**Approval source:** Owner 결정 2026-12-09. 근거: Jira RPL-364 코멘트 11291 (https://ranikunlabs.atlassian.net/browse/RPL-364). 기록: [Jira RPL-458](https://ranikunlabs.atlassian.net/browse/RPL-458)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- Fable 검수 허용은 활성 비공개 모델 정책에서만 관리한다. 공개 legacy 목록에 추가하지 않는다.
- 관리형 정책 필수 환경에서는 정책 미설치·무효를 legacy 판정으로 조용히 대체하지 않는다.
- 차단 원인은 다섯 가지로 구분한다: 정책 미설치, 정책 무효, 모델 미허용, 검수 등급 불충족, 실효 추론 강도 증거 부족.
- standalone·legacy 호환 계약은 승인 없이 제거하지 않는다.
- RPL-414 완료 이력은 보존한다.
- Fable의 최종 등급과 비공개 정책 값 변경은 별도 Owner 결정이다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 비공개 정책 값·모델 ID·계정 정보는 이 기록에 적지 않는다.
consequences: 정책 미설치·무효 상황은 legacy 판정으로 넘어가지 않고 차단 원인으로 보고된다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-112 — pr-finish는 신뢰 경계를 확인하고, 배포 안전 조건을 모두 충족할 때만 실행한다 (RPL-459, RPL-364)

**Status:** accepted
**Owner / scope:** core / 개발 하네스 배포 게이트
**Decision date:** 2026-12-09
**Approval source:** Owner 결정 2026-12-09. 근거: Jira RPL-364 코멘트 11291 (https://ranikunlabs.atlassian.net/browse/RPL-364). 기록: [Jira RPL-459](https://ranikunlabs.atlassian.net/browse/RPL-459), [Jira RPL-364](https://ranikunlabs.atlassian.net/browse/RPL-364)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- pr-finish는 신뢰된 master 체크아웃 또는 검증된 설치본에서만 실행한다.
- 의존 모듈·설정·PATH·작업 디렉터리의 신뢰 경계도 확인한다.
- settings allow 추가나 분류기 우회는 하지 않는다.
- 배포는 다음을 모두 포함한다:
  - 승인 SHA와 아티팩트 digest 정합성
  - 실제 Lambda 코드·버전 검증
  - 긴급 정지 중 배포 중단과 정지 상태 보존
  - 배포·정지 동시 실행 시 상태 역전 방지
  - 명시적 재개 승인 없는 concurrency 복원 금지
  - 실패 감지·중단·복구 안내
  - 배포 의존 파일과 트리거 경로 정합성
- 자동 롤백은 이번 범위에서 제외한다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 명시적 재개 승인 없이 concurrency를 복원하지 않는다. 자동 롤백 제외.
consequences: 배포 안전 조건 중 하나라도 확인되지 않으면 배포를 진행하지 않고 중단·복구 안내를 남긴다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-113 — 세션 간 질의·응답은 직접 전송이 실측 확인된 런타임에서 정상 경로로 쓰고, 그 외에는 기존 결과 가져오기를 대체 경로로 쓴다 (RPL-462, RPL-466)

**Status:** accepted
**Owner / scope:** core / 세션 간 통신
**Decision date:** 2026-12-09
**Approval source:** Owner 결정 2026-12-09. 근거: https://github.com/ranikun-labs/oh-my-ai/pull/398 , https://ranikunlabs.atlassian.net/browse/RPL-466 . 기록: [Jira RPL-462](https://ranikunlabs.atlassian.net/browse/RPL-462), [Jira RPL-466](https://ranikunlabs.atlassian.net/browse/RPL-466)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 직접 전송이 지원되고 권한이 실측으로 확인된 런타임에서는 세션 간 직접 통신이 정상 경로다.
- 그 외 런타임에서는 기존 결과 가져오기가 대체 경로다.
- 이 결정은 플랫폼 신뢰 설정 변경, 신뢰 기기 전환, 예약 기상 활성화의 승인이 아니다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 플랫폼 신뢰 설정 변경·신뢰 기기 전환·예약 기상 활성화는 이 결정으로 승인되지 않는다.
consequences: 직접 통신 권한이 실측으로 확인되지 않은 런타임은 결과 가져오기 경로를 사용한다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-114 — 이미 정해진 설계는 세션이 정본·기존 계약으로 답하고, Owner에게는 새 중요 설계·미해결 계약 충돌·위임 범위 밖·크리티컬 위험만 올린다 (RPL-462, RPL-466)

**Status:** accepted
**Owner / scope:** core / 의사결정 위임 경계
**Decision date:** 2026-12-09
**Approval source:** Owner 결정 2026-12-09. 근거: https://github.com/ranikun-labs/oh-my-ai/pull/398 , https://ranikunlabs.atlassian.net/browse/RPL-466 . 기록: [Jira RPL-462](https://ranikunlabs.atlassian.net/browse/RPL-462), [Jira RPL-466](https://ranikunlabs.atlassian.net/browse/RPL-466)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 이미 정해진 설계는 세션이 정본과 기존 계약을 근거로 답한다.
- Owner에게는 새 중요 설계, 미해결 계약 충돌, 위임 범위 밖 사안, 크리티컬 위험만 올린다.
- 새 영구 위임 권한 활성화는 Owner 설계 승인과 실행 안전장치 실효 검증 뒤에 한다.
- 신규 Epic은 만들지 않고 RPL-462 아래에서 진행한다.

구현 상태: 이 기록은 방향과 범위만 남긴다. 구현 완료를 주장하지 않는다.

constraints: 새 영구 위임 권한은 Owner 설계 승인과 실행 안전장치 실효 검증 전까지 활성화하지 않는다.
consequences: 위임 범위 판단은 정본과 기존 계약을 기준으로 하며, 범위 밖 사안은 Owner에게 올린다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-115 — DEV 인프라·배포 적용의 Owner 클릭 승인 목표를 세 묶음으로 좁히고, 그 밖의 DEV 적용은 자동 적용을 목표로 한다 (RPL-473, RPL-474)

**Status:** accepted
**Owner / scope:** governance / DEV 인프라·배포 적용의 Owner 승인 목표 범위 (기존 Owner 확인 대상 목록은 줄이지 않는다)
**Decision date:** 2026-12-09
**Approval source:** Owner 결정 2026-12-09. 기록: [Jira RPL-473](https://ranikunlabs.atlassian.net/browse/RPL-473), [Jira RPL-474](https://ranikunlabs.atlassian.net/browse/RPL-474). 관련: [RPL-316](https://ranikunlabs.atlassian.net/browse/RPL-316)(Owner 확인은 되돌리기 어려운 것만), [RPL-459](https://ranikunlabs.atlassian.net/browse/RPL-459)(운영 배포 승인 분리, DEC-109의 전환기 기한), [RPL-364](https://ranikunlabs.atlassian.net/browse/RPL-364)(훅 강제 에픽, DEC-109·DEC-112의 근거 이슈)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 이 결정은 DEV 인프라·배포 적용에서 Owner가 직접 누르는 승인(클릭)의 **목표 범위**에 관한 방향이다.
- 기존 Owner 확인 대상 목록은 줄이지 않는다. 현재 유효한 게이트는 다음과 같이 그대로 유지한다.
  - DEC-080: Owner 확인 대상 목록(운영 배포·운영 설정, DB 마이그레이션, main 승격, 보호 규칙 파일, 실제 제품 보안·권한·인증, 비밀값, 필수 체크 약화). 배포가 아닌 PR은 묻지 않고 병합 후 보고한다.
  - DEC-109: 운영 배포 PR은 실효 검증이 끝날 때까지 병합 전 Owner 확인을 유지한다.
  - DEC-085: GitHub·OIDC·IAM 설정의 정본은 platform-infra Terraform이고, 변경은 운영 세션만 맡는다.
  - DEC-087: docs 전용 저장소도 DEC-080의 보고만 하는 병합을 적용한다.
  - 보호 규칙 파일(정본 스냅샷, rules-snapshot 승인 워크플로·스크립트) 변경은 병합 직전 Owner 승인을 다시 확인한다.
- 목표 범위: 위 게이트 중 DEV 인프라·배포 적용에 해당하는 Owner 클릭 승인을 다음 세 묶음으로 좁히는 것을 목표로 한다.
  - (1) 운영(실서비스) 배포와 운영 설정
  - (2) 권한·네트워크·비밀값을 바꾸는 인프라 변경과 리소스 삭제·교체
  - (3) 규칙 자체를 바꾸는 변경 (보호 규칙 파일, 필수 체크 약화)
- 세 묶음 밖이라도 다음은 기존 규칙대로 Owner 확인 대상이다: DB 마이그레이션, main 승격, 실제 제품 보안·권한·인증.
- 목표 범위 밖의 DEV 적용은 독립 검수 통과, 필수 CI 성공, 민감한 변경 없음 조건에서 자동 적용을 목표로 한다.
- AI가 Owner 대신 승인 버튼을 누르는 방식은 채택하지 않는다.
- 판정 실패나 애매한 경우는 Owner 승인으로 보낸다.
- 민감한 변경의 기준은 [민감한 변경 기준](../governance/sensitive-change-criteria.md)에 둔다. 이 기준은 platform-infra plan 분류기의 근거가 된다.
- 관계: [DEC-109](../decisions/decision-log.md)를 구체화한다. 대체하지 않는다.

구현 상태: 이 기록은 목표 방향만 남긴다. 자동 적용은 아직 구현·적용되지 않았다. 분류기가 구현되고 독립 검수를 통과하기 전까지 현재 승인 절차(DEC-080·DEC-109·DEC-085·DEC-087 포함)는 그대로 유효하다.

constraints: 분류기 구현·독립 검수 전까지 위 현재 게이트 전부를 유지한다. 판정이 애매하면 Owner 승인으로 보낸다. AI가 Owner 승인을 대신 기록하거나 실행하지 않는다.
consequences: 자동 적용 범위가 넓어지므로 민감 기준에서 빠진 항목은 무승인 적용 위험이 된다. 기준 밖 리소스는 민감으로 본다(fail-closed). 기준 문서 자체의 변경은 묶음 (3)에 해당할 수 있어 애매하면 Owner에게 묻는다.
affected_docs:
  - docs/governance/sensitive-change-criteria.md
supersedes: []
superseded_by: []

---

## DEC-116 — Dev AI MCP 로그인은 D2(자체 OAuth Lambda)로 확정하고, 12-04 D4(Identity 안 Spring Authorization Server) 기록은 DEC-092로 대체된 것으로 정리한다 (RPL-282, RPL-448)

**Status:** accepted
**Owner / scope:** core / Dev AI MCP 인가 서버 방식과 기존 설계 기록 정합
**Decision date:** 2026-12-09
**Approval source:** Owner 결정 2026-12-09. 기록: [Jira RPL-282](https://ranikunlabs.atlassian.net/browse/RPL-282) 코멘트 11347. 관련: [RPL-448](https://ranikunlabs.atlassian.net/browse/RPL-448), [RPL-422](https://ranikunlabs.atlassian.net/browse/RPL-422)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- Dev AI MCP 인가 서버는 D2(검증된 라이브러리 oidc-provider를 쓴 자체 OAuth Lambda)로 진행한다. DEC-092 방향을 재확인한다.
- 착수 전에 RPL-448 사전 검증(외부 서명·CIMD·원자적 consume·재사용 시 grant 폐기·resource indicator·콜드스타트)을 로컬에서 먼저 실측한다. 로컬 흉내 결과와 실제 AWS 결과는 분리해 기록한다.
- 실제 AWS 리소스 생성·비용 발생은 별도 Owner 승인을 받는다.
- 사전 검증에서 치명적 FAIL이 나오면 관리형 인증 서버로의 전환을 Owner에게 다시 묻는다.
- 파일럿 클라이언트 등록은 CIMD 지원 + 허용 목록(허용 주소만 통과)으로 한다(Owner 결정 2026-12-08, RPL-282 코멘트 11242).
- 충돌 정리: oh-my-ai `docs/architecture/remote-harness-server.md`의 D4(2026-12-04, Identity 안 Spring Authorization Server)는 DEC-092로 대체된 것으로 본다. 해당 문서는 후속 PR에서 이 결정에 맞춰 고친다.

구현 상태: 사전 검증은 착수했고 결과는 아직 없다. 구현 완료를 주장하지 않는다.

constraints: 제품 로그인·제품 토큰 동작은 바꾸지 않는다(RPL-292 금지 범위 축소, 2026-12-08).
consequences: 키 회전·토큰 폐기·보안 패치 운영 책임을 Ranikun이 진다(DEC-092와 같음).
affected_docs: [oh-my-ai docs/architecture/remote-harness-server.md §11]
supersedes: []
superseded_by: []

---

## DEC-117 — MCP access 토큰은 서버 저장 Opaque로 바꾸고 Auth KMS 키를 없애며, KMS 키는 Snapshot 1개로 개정한다 (RPL-448, DEC-108 개정)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증 (MCP 액세스 토큰·KMS 키 구성)
**Decision date:** 2026-12-09
**Approval source:** Owner 승인 2026-12-09(C안 계약 개정, 범위 최소화). 근거: RPL-448 로컬 실측(Jira 코멘트 11349·11352·11354), 계약 [platform-v2-auth-contract.md](../contracts/backend-service-foundation/platform-v2-auth-contract.md) §4.7·§15 D-13. 근거 PR: PR #84. 기록: Jira RPL-448
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- MCP access 토큰은 ES256 JWT에서 서버 저장 Opaque 토큰으로 바꾼다. 원문은 저장하지 않고 SHA-256 해시를 키로 쓴다.
- Auth KMS 키와 mcp-access JWT 검증 경로를 없앤다. 폐기·계정 상태 판정은 요청마다 서버 상태를 조회하는 한 곳으로 모은다(DEC-104 유지).
- KMS 키는 Snapshot용 1개로 개정한다. DEC-108의 "Auth용 1개 + Snapshot용 1개" 구성 중 Auth 키 부분은 이 결정으로 대체된다.
- 유지한다: Snapshot 토큰·Snapshot KMS·제품 HMAC JWT·Identity Bridge·refresh·폐기 마커·로그아웃.

구현 상태: 계약 문서만 반영됐다. OAuth Lambda의 Opaque 발급·조회와 Auth 키 제거는 구현 전이다. 완료를 주장하지 않는다.
미결: U-12(oidc-provider가 원문 대신 해시 키로 저장·조회할 수 있는지)는 구현 단계에서 확인한다. 불가하면 MCP 토큰 발급 경로를 Owner와 다시 정한다.

constraints: MCP access·refresh 검증은 서버 상태 조회만 쓴다. ID Token·서명 userinfo/introspection·JARM·JWT access token 같은 서명 경로는 금지한다.
consequences: 요청마다 상태 조회가 생겨 DynamoDB 조회가 늘어난다(실측 전 캐시 금지). 조회 실패 시 503으로 막는다(fail-closed). 서명 키는 Snapshot 1개로 줄어 회전 대상도 줄어든다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §2·§3.5·§4.7·§5·§6·§10·§11·§14·§15 D-13]
supersedes: [DEC-108 (KMS 키 2개 구성 중 Auth 키 부분)]
superseded_by: []

---

## DEC-118 — OAuth Lambda 기동용 Provider 키와 쿠키 키는 Parameter Store에 고정 보관하고 모든 인스턴스가 같은 값을 쓴다 (RPL-448, O-17)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증 (OAuth Lambda 기동 키)
**Decision date:** 2026-12-09
**Approval source:** Owner 지시 2026-12-09(임시 키가 불가능하거나 호환성 위험이 있으면 Parameter Store 고정 키를 대안으로 선택). 근거: RPL-448 실측(인스턴스별 쿠키 키는 500 SessionNotFound 발생), 계약 [platform-v2-auth-contract.md](../contracts/backend-service-foundation/platform-v2-auth-contract.md) §4.7·§16 O-17·§15 D-14. 근거 PR: PR #84. 기록: Jira RPL-448
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- OAuth Lambda의 기동용 Provider 개인키와 쿠키 서명 키(Keygrip)는 Parameter Store(SecureString)에 고정 보관한다.
- 모든 인스턴스가 같은 값을 읽는다. 값이 없거나 개발용 기본 키이면 기동을 실패시킨다.
- 이 키는 토큰 서명에 쓰지 않는다.

구현 상태: 계약에 확정됐다. Parameter Store 연결과 기동 실패 처리는 구현 전이다. 완료를 주장하지 않는다.
이 기록은 키 회전 절차를 정하지 않는다.

constraints: 쿠키 키를 인스턴스별로 두면 시작한 인터랙션을 다른 인스턴스가 찾지 못해 500이 난다(실측).
consequences: 기동 경로에 Parameter Store 조회가 추가된다. 키 회전 시 모든 인스턴스가 같은 새 값을 읽도록 별도 절차가 필요하다(미정).
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §4.7·§16 O-17·§15 D-14]
supersedes: []
superseded_by: []

---

## DEC-119 — Dev AI 이용 자격(O-18)은 Aurora 계정 행을 정본으로, account_status의 devAiAccess를 사본으로 두고 Lambda가 매 요청 판정한다 (RPL-447, RPL-449, RPL-464)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증 (Dev AI 이용 자격)
**Decision date:** 2026-12-10
**Approval source:** Owner 직접 지시 2026-12-10(이 세션). 근거: [계약 PR #93](https://github.com/ranikun-labs/harness-foundation-docs/pull/93) §3.10·§16 O-18. 기록: [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447), [Jira RPL-449](https://ranikunlabs.atlassian.net/browse/RPL-449), [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- Aurora 계정 행의 Dev AI 자격 컬럼(GRANTED/REVOKED)을 정본으로, account_status의 devAiAccess를 사본으로 두고 OAuth·MCP Lambda가 6개 판정 지점에서 매 요청 판정한다.

구현 상태: 결정과 계약 문서만 반영했다. 마이그레이션과 판정 구현은 구현 PR에서 하며, 완료를 주장하지 않는다.

constraints: 별도 DynamoDB 테이블, 신규 권한 서비스, 상시 기동 인프라는 추가하지 않는다. IAM 변경 없음.
consequences: account_status 사본의 의미가 계정 상태에서 계정 상태와 Dev AI 자격으로 넓어진다. 다른 제품 자격을 같은 행에 추가하려면 계약 개정이 필요하다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §3.10·§16 O-18·§17.2.a]
supersedes: []
superseded_by: []

---

## DEC-120 — ADR-0024 예외: Shared Identity가 관리하는 Dev AI 자격만 제한적 예외로 두고, 일반 제품 Membership은 Core로 옮기지 않는다 (RPL-464)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증 (Dev AI 이용 자격과 ADR-0024 경계)
**Decision date:** 2026-12-10
**Approval source:** Owner 직접 지시 2026-12-10(이 세션). 근거: [계약 PR #93](https://github.com/ranikun-labs/harness-foundation-docs/pull/93) §3.10 전제 정정. 기록: [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447), [Jira RPL-449](https://ranikunlabs.atlassian.net/browse/RPL-449), [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- Shared Identity가 관리하는 Dev AI 자격만 ADR-0024의 제한적 예외로 명시하고, 일반 제품 Membership은 Core로 옮기지 않는다.

구현 상태: 예외 범위만 기록했다. ADR-0024 본문은 이 PR 범위 밖이라 고치지 않았다.

constraints: 예외는 Dev AI 자격 하나에만 적용한다. 두 번째 제품 자격이 생기면 계정×제품 자격 테이블로 바꾸며, 이는 계약 개정으로만 한다.
consequences: ADR-0024 본문에 같은 예외를 반영하는 후속 문서 정리가 필요하다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §3.10 전제 정정, docs/adr/ADR-0024-identity-commerce-owner-policy-alignment.md(후속)]
supersedes: []
superseded_by: []

---

## DEC-121 — 기존 INACTIVE는 가입 대기 의미를 유지하며, 신규 상태 사본을 만들지 않고 V2 접근을 거부한다 (RPL-447, RPL-449, RPL-464)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증 (계정 상태 대응)
**Decision date:** 2026-12-10
**Approval source:** Owner 직접 지시 2026-12-10(이 세션). 근거: [계약 PR #93](https://github.com/ranikun-labs/harness-foundation-docs/pull/93) §3.3·§16 O-6. 기록: [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447), [Jira RPL-449](https://ranikunlabs.atlassian.net/browse/RPL-449), [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 기존 INACTIVE는 가입 대기로 유지하고, 신규 상태 사본을 만들지 않으며, V2 접근을 거부한다.

구현 상태: 계약에 확정했다. 가입 완료 시 INACTIVE→ACTIVE 조건부 쓰기 구현은 구현 PR에서 한다.
constraints: 판정은 accountStatus가 정확히 ACTIVE일 때만 허용한다. 기존 사본이 있으면 재조정이 INACTIVE로 막는 쓰기를 한다(§3.6).
consequences: 가입 대기 계정의 사본은 행 없음 또는 INACTIVE 둘 중 하나다. 둘 다 거부로 판정된다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §3.3·§3.6·§16 O-6]
supersedes: []
superseded_by: []

---

## DEC-122 — 시계 오차 허용값(O-2)은 10초로 공통 적용한다 (RPL-447, RPL-449, RPL-464)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증 (시간 검증)
**Decision date:** 2026-12-10
**Approval source:** Owner 직접 지시 2026-12-10(이 세션). 근거: [계약 PR #93](https://github.com/ranikun-labs/harness-foundation-docs/pull/93) §5.5·§16 O-2. 기록: [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447), [Jira RPL-449](https://ranikunlabs.atlassian.net/browse/RPL-449), [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 시계 오차 허용값은 10초이고, 모든 TTL·마커 식에 공통 적용한다.

구현 상태: 계약 값만 확정했다. 시계 실측은 NOT_RUN이다.
consequences: PR #415의 O-2 = 0 은 구현 PR에서 10초로 고친다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §5.5·§8.3·§10.3·§16 O-2]
supersedes: []
superseded_by: []

---

## DEC-123 — account_status 재조정 주기(O-4)는 기동·Wake 직후 1회와 실행 중 15분 주기로 한다 (RPL-447, RPL-449, RPL-464)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증 (계정 상태 재조정)
**Decision date:** 2026-12-10
**Approval source:** Owner 직접 지시 2026-12-10(이 세션). 근거: [계약 PR #93](https://github.com/ranikun-labs/harness-foundation-docs/pull/93) §3.6·§16 O-4. 기록: [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447), [Jira RPL-449](https://ranikunlabs.atlassian.net/browse/RPL-449), [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 재조정은 Core 안에서 기동·Wake 직후 1회, 실행 중 15분 주기로 돌리며, Scan 없이 Aurora keyset 순회를 쓴다.

구현 상태: 주기만 확정했다. 스케줄러·경보·PITR 절차 구현은 구현 PR에서 한다.
constraints: 재조정 실패는 로그 메트릭으로 경보한다. 사본 읽기는 초당 20건 이하로 제한한다.
consequences: DynamoDB PITR 복원 뒤에는 마커 상향과 재조정 1회를 MUST 절차로 수행한다(§3.6).
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §3.6·§16 O-4·§17.9 M-13]
supersedes: []
superseded_by: []

---

## DEC-124 — AS 세션 절대 수명은 8시간이고 자동 연장은 없다 (RPL-447, RPL-449, RPL-464)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증 (AS 세션)
**Decision date:** 2026-12-10
**Approval source:** Owner 직접 지시 2026-12-10(이 세션). 근거: [계약 PR #93](https://github.com/ranikun-labs/harness-foundation-docs/pull/93) §10.2·§16 O-12. 기록: [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447), [Jira RPL-449](https://ranikunlabs.atlassian.net/browse/RPL-449), [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- AS 세션 절대 수명은 생성 시각 기준 8시간이고 갱신하지 않는다. 폐기는 수명이 아니라 mcpRevokedAfter·devAiAccess 판정이 맡는다.

구현 상태: 수명 값만 확정했다.
constraints: oidc-provider가 절대·무갱신 수명을 지원하는지는 UNKNOWN이며 구현 전에 확인한다(확인 전 NOT_RUN).
consequences: 세션 수명이 짧아져 재로그인 빈도가 늘 수 있다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §10.2·§16 O-12]
supersedes: []
superseded_by: []

---

## DEC-125 — 핸드오프 결합값(M-9)은 Lane C의 쿠키 기반 bindingHash 방식으로 정한다 (RPL-447, RPL-449, RPL-464)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증 (Identity Bridge 핸드오프)
**Decision date:** 2026-12-10
**Approval source:** Owner 직접 지시 2026-12-10(이 세션). 근거: [계약 PR #93](https://github.com/ranikun-labs/harness-foundation-docs/pull/93) §10.3 결정 블록·§17.9 M-9. 기록: [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447), [Jira RPL-449](https://ranikunlabs.atlassian.net/browse/RPL-449), [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 핸드오프 결합값은 interaction uid와 쿠키 `__Host-devai_bind`로 만든 bindingHash로 정하고, OAuth Lambda가 bindingHash만 Core에 넘긴다.

구현 상태: 방식만 확정했다. 쿠키 속성 구현과 bindSecret 해석 확인은 구현 PR에서 한다(Lane C와 확인 필요).
constraints: bindSecret은 Core에 넘기지 않는다. client_id·redirect_uri·PKCE는 결합값에 넣지 않는다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §10.3·§17.9 M-9]
supersedes: []
superseded_by: []

---

## DEC-126 — 동의 기록(M-8)은 OAuth Lambda가 담당한다 (RPL-447, RPL-449, RPL-464)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증 (동의 관문)
**Decision date:** 2026-12-10
**Approval source:** Owner 직접 지시 2026-12-10(이 세션). 근거: [계약 PR #93](https://github.com/ranikun-labs/harness-foundation-docs/pull/93) §10.3 결정 블록·§17.9 M-8. 기록: [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447), [Jira RPL-449](https://ranikunlabs.atlassian.net/browse/RPL-449), [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 동의는 핸드오프로 전달하고, OAuth Lambda가 oauth-state에 기록한다. Core는 oauth-state에 쓰지 않는다.

구현 상태: 담당만 확정했다. 동의 기록의 필드 형태는 구현 PR에서 Lane C와 확정한다(미결 세부).
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §10.3·§17.3·§17.9 M-8]
supersedes: []
superseded_by: []

---

## DEC-127 — 자격 전용 version은 분리하지 않고, 회수·해제 실패와 INACTIVE 사본은 경보·명시 재실행·막는 쓰기로 처리한다 (RPL-447, RPL-449, RPL-464)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증 (Dev AI 자격 전이 한계 처리)
**Decision date:** 2026-12-10
**Approval source:** Owner 직접 지시 2026-12-10(이 세션). 근거: [계약 PR #93](https://github.com/ranikun-labs/harness-foundation-docs/pull/93) §3.10 (자격 version 비분리, 회수 실패 처리, 해제 실패 복구, INACTIVE 사본 처리)·§3.5·§3.6. 기록: [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447), [Jira RPL-449](https://ranikunlabs.atlassian.net/browse/RPL-449), [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 자격 전용 version은 지금 분리하지 않고 계정 version을 공유한다.
- 회수 API는 1단계 또는 2단계가 실패하면 성공을 반환하지 않고 경보 1건을 남기며, 같은 회수 API 재실행으로만 종결한다. 그 전에 일어난 해제는 경보를 다시 올린다.
- 해제 실패(사본 SUSPENDED 잔존)는 자동 복구하지 않고, Aurora ACTIVE·사본 SUSPENDED·사본 version ≤ Aurora version일 때 같은 해제 API 재실행으로만 복구한다.
- 기존 INACTIVE 계정의 사본은 재조정이 막는 방향(accountStatus INACTIVE, 마커 상향, devAiAccess REVOKED)으로 처리하며, 판정은 accountStatus가 정확히 ACTIVE일 때만 허용한다.

구현 상태: 계약 규칙과 시험 T67·T68을 정했다. 시험은 구현 PR에서 실행하며 지금은 NOT_RUN이다.
constraints: 회수 경보의 저장 위치는 Core 로그와 경보다. 새 테이블은 만들지 않는다. 회수 경보가 해소되기 전 해제는 경보를 다시 올린다.
consequences: 회수가 실패하고 해제·재조정이 이어져도 경보가 남아 운영자가 재실행해야 종결된다. 자격 version 분리는 이 한계를 없앨 수 있지만 계정 version 공유를 깨므로 보류한다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §3.3·§3.5·§3.6·§3.10·§17.7 T67·T68]
supersedes: []
superseded_by: []

---

## DEC-128 — Public-first 저장소 운영(GitHub Free)으로 바꾸고 예외만 비공개로 둔다

**Status:** accepted_with_constraints (2026-12-22 Owner 확정. 저장소별 실제 공개 전환은 별도 최종 Owner 승인 대상이다)
**Owner / scope:** governance / Ranikun Labs 저장소 공개 범위 기본값·예외 목록·공개 전 선행 조건
**Decision date:** 2026-12-11 (제안), 2026-12-22 (확정)
**Approval source:** Owner 결정 2026-12-11(요지 기록, 당시 status는 proposed), Owner 확정 2026-12-22(Main 세션 직접 지시 "Public-first 전략 확정 및 공개 차단 요소 종결", 아래 확정 블록에 요지 인용). 공개 범위의 실제 변경은 기존 Owner 승인 절차를 따른다. 기록 티켓: [Jira RPL-393](https://ranikunlabs.atlassian.net/browse/RPL-393).
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

**확정(2026-12-22, RPL-393, Owner 지시. 2026-12-11의 결정·관찰 사실·선행 조건 목록은 보존하고, 상충·constraints·consequences·affected_docs는 현재 상태로 갱신했다. 서로 다르면 이 블록을 우선한다):**
- 방향: "CI/CD가 필요한 제품 저장소는 Public으로 운영한다는 기존 전략을 유지한다." Private 유지와 유료 전환을 기본 해결책으로 삼지 않는다.
- 비공개 유지: "개인 정책 및 반드시 비공개로 보호해야 하는 정보는 Private으로 유지한다." ai-instructions는 공개 대상에서 제외한다.
- 대상과 순서: 1) oh-my-ai-fe, 2) design-system, 3) carelog-fe, 4) finance-harness-fe. 위험이 해소된 저장소부터 차례로 준비 완료로 판정하며, 네 곳이 모두 준비될 때까지 먼저 준비된 저장소를 멈추지 않는다.
- 공개를 막는 사유: 실제 민감정보, 회사 자산, Secret, 이미지 권리 문제가 확인된 경우다. 해결 전에는 공개하지 않는다.
- 그 자체로는 막지 않는 사유: 일반적인 내부 개발 메모, 문서 정리 미완료, 기존 Private 상태.
- Git 이력 재작성·삭제는 별도 Owner 승인 없이 하지 않는다.
- 승인 범위: 공개 운영 방향 확정과 사전 준비 실행까지다. 실제 visibility 변경은 저장소별 최종 Owner 승인 후 한다.
- design-system은 공개하더라도 All rights reserved 라이선스를 유지한다.
- Owner 결정 대기: 패키지 `@ranikun-labs/react-ui`의 공개 여부. 저장소 공개 방향이 패키지 공개를 승인하지 않는다.
- 아래 "공개 전 선행 조건"은 여전히 제안이며 이번 확정에 포함되지 않는다. 그 자체로 공개를 막지 않지만, 저장소별 최종 승인을 요청할 때 항목별 결과(확인·미확인·공개 전에는 불가)를 Owner에게 함께 낸다. 비밀값이 발견되면 차단 사유로 처리한다.

관찰 사실(2026-12-22, REST 조회): 위 대상 4곳(oh-my-ai-fe, design-system, carelog-fe, finance-harness-fe)은 결정 당시 모두 private이었다. 같은 날 이후 design-system이 public으로 전환됐다. 나머지 3곳은 private이다. design-system 저장소 공개는 패키지 `@ranikun-labs/react-ui`의 공개를 뜻하지 않으며, 패키지의 공개와 읽기 권한은 Owner 결정 대기다.

결정(2026-12-11):
- 기존 Private 우선 전략을 Public-first로 바꾼다. 기본값은 공개이고, 예외만 비공개로 둔다.
- Public-first + GitHub Free 전략을 유지한다.
- 비공개 예외는 개인 정책, 비밀정보, 고객 데이터, 외부 공개 금지 정보로 한정한다.
- 일반 개발 로드맵·기술 설계·기능 구현 계획의 공개는 허용한다. 비공개 유지 기준은 문서 종류가 아니라 실제 민감정보 포함 여부다. 민감정보는 위 비공개 예외(개인 정책, 비밀정보·인증정보, 개인정보·고객 데이터, 외부 공개 금지 정보)를 말하며, 가격·매출 등 비공개 사업 정보와 제3자 비공개 정보를 포함한다. (Owner 결정 2026-12-11)
- 레포명 변경과 git 이력 재작성은 하지 않는다.
- 보안·검수·Owner Gate는 완화하지 않는다. Terraform 정본 체계(DEC-085)는 유지한다. platform-infra의 자기 보호 경계도 유지한다.
- visibility는 Terraform으로 바꾸지 않는다. Owner가 수동으로 바꾸고, 이후 REST 읽기로 점검한다(읽기 점검 절차는 (제안)).
- DEC-085 예외(이 DEC 안에서만 명시, DEC-085 본문은 수정하지 않는다): DEC-085가 정한 설정 관리 중 저장소 visibility 변경만 Owner가 수동으로 한다. 그 밖의 GitHub·OIDC·IAM 설정은 DEC-085를 그대로 따른다(운영 세션 변경, Terraform plan 승인).

관찰 사실(2026-12-11, REST 조회):
- public 11개: oh-my-ai, harness-foundation-docs, carelog-be, finance-harness-be, platform-services, platform-infra, finance-harness-architecture, shared-ai-architecture, carelog-architecture, react-product-foundation, finance-harness-docs
- private 3개: finance-harness-fe, carelog-fe, design-system
- 관찰 사실이며 공개 범위 정책의 확정이 아니다.
- 갱신(2026-12-22, REST 조회, 위 14개와 이후 생성된 oh-my-ai-fe 기준): public 12개(위 11개와 design-system), private 3개(oh-my-ai-fe, carelog-fe, finance-harness-fe). 위 목록은 2026-12-11 당시 기록으로 보존한다.

공개 전 선행 조건(제안, Owner 원문에 없는 운영안이다. 저장소를 public으로 바꾸기 전에 모두 확인한다):
- secret scanning과 push protection을 활성화한다.
- fork PR 승인 설정을 확인한다.
- 기본 GITHUB_TOKEN 권한을 read로 둔다.
- environment branch 정책을 확인한다.
- 탐지된 값이 있으면 값을 확인하고 회전한다.
- RPL-513 계정번호 가상화를 끝낸다.

상충(2026-12-11 기록 3건. 2026-12-22 기준 oh-my-ai 2건이 Owner 재결정 대기로 남는다):
- design-system `PUBLISHING.md` §13(2026-11-26 Finance·Carelog 비공개 전환 방향)과 상충한다. → 2026-12-22 저장소 공개 방향에 한해 이 결정으로 정리됨. 패키지 `@ranikun-labs/react-ui` 공개 여부는 Owner 결정 대기.
- oh-my-ai `docs/architecture/remote-harness-server.md` D1·D2·D7(상품화 시 비공개 전환)과 상충한다. Owner 재결정 대기.
- oh-my-ai `instructions/harness.md:221`(internal planning docs를 비공개로 두는 방침)과 상충한다. Owner 재결정 대기.

관련 DEC(본문 미수정): DEC-085(GitHub·OIDC·IAM 정본은 platform-infra Terraform), DEC-067(Shared Gateway·Identity 물리화, platform-services visibility는 당시 미결로 기록. 이 DEC로 방향 확정).

constraints:
- 공개 전 선행 조건을 모두 확인하기 전에는 해당 저장소를 public으로 바꾸지 않는다(제안, 확정 블록 참조).
- visibility 변경을 Terraform으로 하지 않는다. 변경 뒤에는 REST 읽기로 실제 상태를 확인한다.
- 비공개 예외 목록을 넓히거나 줄이는 변경은 새 DEC로 한다(제안).
- DEC-085 예외는 저장소 visibility 변경에 한정한다. 다른 설정 변경으로 넓히지 않는다.
- 남은 상충 2건(oh-my-ai)이 Owner 재결정으로 정리되기 전에는 해당 저장소의 기존 비공개 문서 방향을 바꾸지 않는다.

consequences: 공개 저장소에서는 비밀값 노출이 바로 외부에 드러나므로 선행 조건 누락의 비용이 커진다. 공개 전환 뒤에는 보호 설정과 탐지 결과를 계속 점검해야 하므로 운영 부담이 늘어난다. GitHub Free에서 private 저장소의 보호 기능이 제한되는 점은 저장소별로 확인이 필요하다. 남은 상충 2건과 design-system `PUBLISHING.md` §13 문구가 정리되기 전까지 저장소별 공개 방향이 문서마다 다를 수 있다. 패키지 `@ranikun-labs/react-ui`가 비공개로 남으면, 공개된 소비 저장소(carelog-fe, finance-harness-fe)의 CI 설치 경로를 다시 정해야 한다(design-system `PUBLISHING.md`의 비공개 전환 전제가 사라짐). 두 저장소의 최종 공개 승인을 요청할 때 이 경로의 결정 여부를 Owner에게 함께 알린다(제안).
affected_docs:
- docs/master/product-architecture-master.md (미결 14, visibility 정책 문장)
- docs/governance/portfolio-work-management-governance.md (platform-services visibility 행)
- docs/adr/ADR-0017-shared-platform-gateway-identity-physicalization.md (visibility 정책 참조 3곳)
- catalog/system-catalog.yaml (platform-services visibility_policy 4곳, 2026-12-22 public_first 반영)
- design-system `PUBLISHING.md` §13 (저장소 공개 방향 반영 필요, 이 변경에서는 미수정)
- oh-my-ai `docs/architecture/remote-harness-server.md` (상충 표시)
- oh-my-ai `docs/architecture/remote-harness-model-policy-contract.md` (상충 표시)
supersedes: []
superseded_by: []
partial_superseded_by:
  - DEC-198 (constraints의 "남은 상충 2건이 정리되기 전에는 기존 비공개 문서 방향을 바꾸지 않는다" 중 oh-my-ai `instructions/harness.md` 문구 1건만. DEC-198이 `main`에서 발효한 때부터 적용하며 그 전에는 이 제약이 모두 유효하다. D1·D2·D7에 대한 제약과 나머지는 유효, 2026-12-23)

---

## DEC-129 — U-10 통과 전에는 실제 인증 활성화를 미룬다. 기능 OFF 상태의 코드 구현은 허용한다 (RPL-464, RPL-447)

**Status:** accepted
**Owner / scope:** core / Platform V2 인증 U-10 Gate 착수 기준(§12, §10.3)
**Decision date:** 2026-12-11
**Approval source:** Owner 결정 2026-12-11(Order 전달, 원문 인용: "U-10 계약 §17.7.b E절의 남은 결정 8건을 문서 추천안대로 일괄 채택한다." 1항 "U-10 통과 전 미착수를 실제 인증 활성화 미착수로 개정한다. 기능 OFF 상태의 코드 구현을 허용한다."). 근거: [harness-foundation-docs PR #94](https://github.com/ranikun-labs/harness-foundation-docs/pull/94) (merge 253f79a). 기록: [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464), [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- MUST 문구 "U-10 통과 전 P1·P4 미착수"를 "U-10 통과 전 실제 인증 활성화 미착수. 기능 OFF 상태의 코드 구현·병합 준비는 허용"으로 개정한다(§12 U-10, §10.3).
- 기존 U-10 필수 검증(T1–T68, G-1–G-5)과 활성화 승인 경계는 완화하지 않는다.
- 승인 범위 분리: "기능 OFF 구현 승인"(이 결정)은 해당 O-18 범위의 코드 작성 위임만 뜻한다. "Source Merge 승인"(각 PR 의 병합)은 이 결정에 포함되지 않으며, 별도 승인 또는 dev-main-flow 게이트를 따른다.
- DEC-099 독립 설계 검수 조건과 기존 구현 위임 경계는 그대로 둔다.

구현 상태: 계약 문구만 개정했다. 구현은 기능 OFF 상태에서 허용되며 활성화는 DEC-133 조건을 따른다.
constraints: DEC-099 독립 설계 검수 조건 유지(P1·P4는 독립 설계 검수 통과 전 구현을 시작하지 않는다). 이 결정은 개별 병합 승인이 아니다. Order 전달 Owner 문구(원문 인용, 출처 원문 대조 미확인): "이번 승인은 해당 O-18 범위의 기능 OFF 구현 위임이다. 다른 YOU-CORE 범위, 인증 활성화, 실제 권한 부여, Source Merge 및 PROD 적용까지 승인하는 것은 아니다."
consequences: 코드는 기능 OFF로 병합될 수 있다. 활성화는 여전히 U-10·G-1–G-5·Owner 승인 뒤에만 가능하다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §10.3, §12, §17.7.a, §17.7.b]
supersedes: []
superseded_by: []

---

## DEC-130 — 시험 배치는 실제 의존이 있는 가장 이른 단계에 둔다 (RPL-464, RPL-447)

**Status:** accepted
**Owner / scope:** core / U-10 시험 실행 시점 배치 규칙(§17.7.b A절)
**Decision date:** 2026-12-11
**Approval source:** Owner 결정 2026-12-11(Order 전달, 2항 "추천한 시험 배치 규칙을 채택한다."). 근거: [harness-foundation-docs PR #94](https://github.com/ranikun-labs/harness-foundation-docs/pull/94) (merge 253f79a). 기록: [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464), [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 시험은 실제 의존(다른 Lane 구현, AWS·IAM·인프라)이 있는 가장 이른 단계에 둔다. 같은 Lane 안에서만 돌면 ②, 그 밖이면 ③, 활성화 확인은 ④다.
- 교차 시험은 ③에 둔다. 기준 집계는 §17.7.b C절 표 C를 따른다.

구현 상태: 규칙만 채택했다. 시험 실행은 구현 PR에서 한다.
constraints: 시험 대상과 기대값은 바꾸지 않는다. 배치만 정한다.
consequences: 교차 실패는 병합 뒤 DEV에서 발견되므로 해당 Lane을 되돌릴 수 있어야 한다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §17.7.b A·C절]
supersedes: []
superseded_by: []

---

## DEC-131 — 동의 확정 시각을 Core가 핸드오프에 기록하고, boolean 인자와 OAuth 쪽 동의 판정 방식을 바꾼다 (RPL-464, RPL-447)

**Status:** accepted
**Owner / scope:** core·OAuth / Identity Bridge 핸드오프 형식(§10.2 2단계, §10.3, §17.2.b)
**Decision date:** 2026-12-11
**Approval source:** Owner 결정 2026-12-11(Order 전달, 3항 "boolean 인자를 제거하고 서버가 consentedAt을 기록하는 계약을 채택한다."). 근거: [harness-foundation-docs PR #94](https://github.com/ranikun-labs/harness-foundation-docs/pull/94) (merge 253f79a), 계약 §17.7.b E절 ⑤. 기록: [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464), [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- Core가 명시 동의를 확정한 시각 `consentedAt`(N)을 핸드오프 레코드에 기록한다. 확정 요청마다 1회 기록하고, 재시도해도 바꾸지 않는다.
- 핸드오프 레코드에 `clientId`(S)를 추가한다. OAuth는 소비 조건에 `clientId = :clientId`와 `attribute_exists(consentedAt)`를 넣는다.
- 기존 계약의 "핸드오프에 clientId 를 넣지 않는다"(M-9 결정 블록) 문구는 이 결정에 따라 바뀐다. 이 결정은 DEC-125(M-9)를 확장한다(대체하지 않는다). 결합값·bindingHash 계산식은 DEC-125 대로 그대로 두고, 핸드오프 레코드 필드만 추가한다. 쿠키 기반 bindingHash 방식은 DEC-125 대로 유지한다.
- 책임 분리: Core는 동의 화면 표시, 제출 검증(세션·interaction·CSRF), consentedAt 을 담은 핸드오프 기록을 맡는다. OAuth는 소비 시 `attribute_exists(consentedAt)`·clientId·bindingHash 판정을 맡는다. OAuth는 동의 기록(oauth-state) 작성을 맡는다(M-8, DEC-126). Core는 oauth-state에 쓰지 않는다(§17.3).
- clientId 대조의 근거와 최종 검증 주체는 DEC-134 참조.

구현 상태: 계약 형식만 정했다. GetItem 없이 `accountId`·`consentedAt`을 ALL_NEW로 읽을 수 있는지는 UNKNOWN이며 T8에서 확인한다.
constraints: 핸드오프 PutItem은 `attribute_not_exists(nonceHash)` 조건을 유지한다.
consequences: 필드가 늘어 §17.2.b 와 Core-OAuth 두 계약을 함께 고친다. 호출자 위조는 줄고, 쓰기 주체는 Core(핸드오프)·OAuth(동의 기록) 두 곳으로 나뉜다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §10.2, §10.3(M-9), §17.2.b, §17.7.a T8]
supersedes: []
superseded_by: []

---

## DEC-132 — L-3 실제 트래픽 확인은 ④a 직후 실행하고, 실패하면 즉시 기능을 OFF로 되돌린다 (RPL-464, RPL-447)

**Status:** accepted
**Owner / scope:** core / 활성화 후 확인 절차(§17.7.b E절 L-3)
**Decision date:** 2026-12-11
**Approval source:** Owner 결정 2026-12-11(Order 전달, 4항 "④a 직후 실제 트래픽 6개 판정 지점을 확인한다. 실패하면 즉시 기능 OFF로 복구한다."). 근거: [harness-foundation-docs PR #94](https://github.com/ranikun-labs/harness-foundation-docs/pull/94) (merge 253f79a). 기록: [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464), [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- L-3는 ④a 직후 실제 트래픽으로 6개 판정 지점을 확인한다.
- 실패하면 즉시 기능 OFF로 복구한다(롤백).
- L-3는 ④a 통과 조건이 아니다. ④b의 입력이다.

구현 상태: 절차만 정했다. 실행은 활성화 시점에 한다(NOT_RUN).
constraints: L-3 실행 전 GRANTED 목록 대조를 다시 한다(DEC-133).
consequences: ④a 직후 내부 계정 구간에 짧은 노출이 생긴다. 롤백 절차를 미리 준비해야 한다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §17.7.b B·C·E절]
supersedes: []
superseded_by: []

---

## DEC-133 — ④a/④b 외부 노출 조건: 내부 GRANTED 계정과 CIMD 클라이언트만 허용하고, 목록 대조 뒤에만 열며, RPL-464 부여는 ④b 전까지 보류한다 (RPL-464, RPL-447)

**Status:** accepted. DEC-182(2026-12-22)와의 관계: 이 결정은 일반 공개(④b) 전 순서 규칙으로 읽는다. 공개 뒤 일반 가입자의 기본 이용 자격은 DEC-182를 따른다.
**Owner / scope:** core·OAuth / Identity Bridge 활성화 단계 분할(§17.7.b A·E절, §3.10, §10.2)
**Decision date:** 2026-12-11
**Approval source:** Owner 결정 2026-12-11(Order 전달, 5항 "내부 GRANTED 계정 및 CIMD 클라이언트만 허용한다. 활성화 직전과 L-3 직전에 Aurora·사본의 GRANTED 목록을 대조한다. ④b 전 외부 계정에 대한 RPL-464 부여를 보류한다."). 근거: [harness-foundation-docs PR #94](https://github.com/ranikun-labs/harness-foundation-docs/pull/94) (merge 253f79a). 기록: [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464), [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- ④a(제한 활성화)는 GRANTED를 내부 테스트 계정에만 두고, 클라이언트는 CIMD 허용 목록의 내부 클라이언트로 한정한다.
- 활성화 직전과 L-3 직전에 Aurora와 사본의 GRANTED 계정 목록을 승인된 내부 목록과 대조해 증거로 기록한다.
- ④b 승인 전까지 외부 계정에 대한 RPL-464 부여를 보류한다.
- "외부 사용자 노출 없음"은 위 조건이 충족될 때만 성립한다.

구현 상태: 조건만 정했다. 목록 대조 절차와 증거 형식은 활성화 runbook에서 정한다.
constraints: T1–T68, G-1–G-5, 활성화 필수 조건은 완화하지 않는다(§3.10, §10.2 MUST 원문 유지).
consequences: 외부 베타 부여가 ④b 이후로 밀린다. 목록 대조가 빠지면 외부 계정 통과가 가능하므로 대조를 필수 증거로 둔다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §3.10, §10.2, §17.7.a ④, §17.7.b A·E절]
supersedes: []
superseded_by: []

---

## DEC-134 — clientId와 bindingHash의 최종 검증은 OAuth가 맡고, Core는 표시·빠른 거절·핸드오프 기록만 한다 (RPL-464, RPL-447)

**Status:** accepted
**Owner / scope:** core·OAuth / 클라이언트 식별 검증 책임(§4.7, §10.2 2단계·4단계, §10.3 M-9)
**Decision date:** 2026-12-11
**Approval source:** Owner 결정 2026-12-11(Order 전달, 6항 "clientId 및 bindingHash의 최종 검증은 OAuth가 담당한다. Core는 표시·빠른 거절·핸드오프 기록을 담당한다. Core 정적 클라이언트 목록은 만들지 않는다."). 근거: [harness-foundation-docs PR #94](https://github.com/ranikun-labs/harness-foundation-docs/pull/94) (merge 253f79a). 기록: [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464), [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- CIMD 메타데이터 가져오기·검증은 OAuth Lambda가 한다(§4 MUST).
- clientId와 bindingHash의 최종 검증은 OAuth가 한다(§10.2 4단계, M-9).
- Core는 client 표시, ACTIVE·GRANTED 빠른 거절, 핸드오프 기록(bindingHash·clientId·consentedAt 전달)만 한다.
- Core 정적 클라이언트 목록은 만들지 않는다.
- consume 시 clientId 대조는 OAuth가 한다(DEC-131 소비 조건). 근거: CIMD 는 동적 메타데이터라 Core 가 신뢰할 목록을 볼 수 없다. 버리는 것: Core 정적 목록으로 얻는 단일 진입점. 숨은 비용: OAuth 허용 목록 갱신이 누락되면 거부 누락이 생긴다.
- clientId 불일치 거부 시험은 T8 을 확장한다(DEC-131).

구현 상태: 책임만 정했다.
constraints: Core는 oauth-state를 읽지 않는다(§17.3).
consequences: 허용 목록 갱신이 OAuth 설정에만 있으므로 갱신 누락은 거부 누락으로 나타난다. Core 표시값은 신뢰하지 않는다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §4, §10.2, §10.3, §17.7.b E절 ⑪]
supersedes: []
superseded_by: []

---

## DEC-135 — L-1·L-2·L-4·L-5·L-6을 ④a의 필수 검증 조건에 포함한다 (RPL-464, RPL-447)

**Status:** accepted
**Owner / scope:** core / ④a 통과 조건(§17.7.b A절)
**Decision date:** 2026-12-11
**Approval source:** Owner 결정 2026-12-11(Order 전달, 7항 "L-1·L-2·L-4·L-5·L-6을 ④a의 필수 검증 조건에 포함한다."). 근거: [harness-foundation-docs PR #94](https://github.com/ranikun-labs/harness-foundation-docs/pull/94) (merge 253f79a). 기록: [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464), [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 제안 시험 L-1·L-2·L-4·L-5·L-6을 ④a의 필수 검증 조건에 넣는다. L-3는 ④a 뒤 사후 확인이므로 제외한다.

구현 상태: 시험 항목 확정. 실행은 구현 PR에서 한다(NOT_RUN).
constraints: T1–T68 필수 조건을 바꾸지 않는다.
consequences: 추가 시험 5개 중 L-2·L-4·L-6은 ②, L-1·L-5는 ③ 작업이다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §17.7.a ④, §17.7.b A·C절]
supersedes: []
superseded_by: []

---

## DEC-136 — 별도 운영자 HTTP API를 만들지 않고, 승인된 runbook의 Core 수동 호출과 감사 기록을 쓴다 (RPL-464, RPL-447)

**Status:** accepted
**Owner / scope:** core / g 운영자 경로(부록 H.3, §17.7.b E절 D-B)
**Decision date:** 2026-12-11
**Approval source:** Owner 결정 2026-12-11(Order 전달, 8항 "별도 운영자 HTTP API를 만들지 않는다. 승인된 runbook을 통한 Core 수동 호출 및 감사 기록을 사용한다."). 근거: [harness-foundation-docs PR #94](https://github.com/ranikun-labs/harness-foundation-docs/pull/94) (merge 253f79a). 기록: [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464), [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 운영자 HTTP API를 만들지 않는다.
- 승인된 runbook으로 Core 메서드를 수동 호출하고, 호출마다 감사 기록을 남긴다.

구현 상태: 방식만 정했다. 세 레포에 운영자 인증·인가 계약이 없으므로 그 계약은 별도 결정 대상이다(부록 H.3).
constraints: 이 결정은 운영자 인증·인가 계약을 새로 정하지 않는다.
consequences: 수동 절차의 실수 위험이 있으므로 runbook이 필요하다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md 부록 H.3, §17.7.b E절]
supersedes: []
superseded_by: []

---

## DEC-137 — L-3 실패 또는 거부 시 ④b를 진행하지 않는다 (RPL-464, RPL-447)

**Status:** accepted
**Owner / scope:** core / ④b 외부 개방의 진행 조건(§17.7.b E절 L-3)
**Decision date:** 2026-12-11
**Approval source:** Owner 결정 2026-12-11(Order 전달, 추가 원문 "L-3 실패·거부 시 ④b를 진행하지 않는다."). 근거: [harness-foundation-docs PR #94](https://github.com/ranikun-labs/harness-foundation-docs/pull/94) (merge 253f79a). 기록: [Jira RPL-464](https://ranikunlabs.atlassian.net/browse/RPL-464), [Jira RPL-447](https://ranikunlabs.atlassian.net/browse/RPL-447)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- L-3가 실패하거나 거부되면 ④b를 진행하지 않는다.
- 실패 시 기능은 즉시 OFF로 복구한다(DEC-132).
- 이후 ④b 조건은 Owner가 다시 정한다.

구현 상태: 규칙만 정했다.
constraints: ④b는 L-3 PASS와 Owner 승인을 모두 요구한다.
consequences: 실패 시 외부 개방이 지연된다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §17.7.b E절]
supersedes: []
superseded_by: []

---

## DEC-138 — 동의 재사용 상한은 동의 시각 기준 8시간이다 (RPL-464, RPL-447)

**Status:** accepted
**Owner / scope:** core·OAuth / Identity Bridge 동의 재사용 기간(§10.2 2단계 결정 블록)
**Decision date:** 2026-12-11
**Approval source:** Owner 결정, 2026-12-11, Order 세션 원문
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 동의 재사용 상한 R은 동의 시각(`consentedAt`) 기준 8시간이다. 상한이 지나면 그 동의를 재사용하지 않고 새로 동의를 받는다.

구현 상태: 계약 본문에만 정했다. 구현은 아직 없다.
constraints: 로그인(AS) 세션 수명 8시간(O-12)과 값이 같지만 서로 다른 기간이다. 하나를 바꿔도 다른 것은 바뀌지 않는다(DEC-140 대비 구분).
consequences: 동의 뒤 8시간이 지나면 다시 동의 화면을 거친다. 재동의 빈도가 늘어난다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §10.2]
supersedes: []
superseded_by: []

---

## DEC-139 — 동의 기록 보관 기간은 동의 시각 + 8시간 + 90일 + 10초다 (RPL-464, RPL-447)

**Status:** accepted
**Owner / scope:** OAuth / 동의 기록(oauth-state Consent) 보관 TTL(§10.2 본문 설명, §17.7.b F절)
**Decision date:** 2026-12-11
**Approval source:** Owner 결정, 2026-12-11, Order 세션 원문
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 동의 기록 보관 기간(TTL)은 `consentedAt + 8시간 + 90일 + 10초`로 한다. 10초는 시계 오차 허용값 O-2(DEC-122)다.
- 보관 값은 판정에 쓰지 않는다. 동의 유효 판정은 DEC-138 의 재사용 상한을 따른다.
- 연결 해제는 기존 Consent 레코드의 `ttl` 을 바꾸지 않는다(보관 기간 유지, RPL-447 외부 검수 MAJOR-05). 해제 마커 보존은 TTL 이 아니라 판정 규칙(§10.2 (f2)·(f3)·(k))으로 보장한다. 레코드가 없을 때만 tombstone 을 만들고 `ttl = 해제 시각 + 8시간 + 90일 + 10초`(같은 길이, 새 숫자 없음)를 둔다. 해제 시 기존 `ttl` 을 늘릴지는 Owner 확인 대기이며 이 DEC 로 확정하지 않는다(§10.2).
- 보강(2026-12-14, 근거: Owner 결정 Order 세션 원문, RPL-447, RPL-448, 새 DEC 아님): 연결 해제 시 기존 레코드 `ttl = max(기존 ttl, 해제 시각 + 80초 + W)` 로 최소 연장을 조건부 채택한다(단축 없음). 같은 날 Dev AI MCP 세션에서 "해제 시각 + 8시간 + 90일" 보관 예외가 확정된 적이 있으나, Owner가 질문 박스에서 Order안으로 통일해 이 90일 예외는 철회(미채택)됐다. W의 정확한 값과 안전 조건은 Identity 계약에서 확정하며, 안전한 지연 상한을 보장할 수 없으면 90일안을 다시 검토한다. W 상한·시계 오차·TTL 갱신 원자성·지연 쓰기와 SDK 재시도 불변식이 검증되기 전에는 활성화 차단 조건이다(§10.2 (h), §10.2.a). 위 줄의 Owner 확인 대기는 이 보강으로 닫는다.

구현 상태: 계약 본문에만 정했다. Consent 키 형식은 §17.7.b F절 제안 상태로 남아 있다.
constraints: 보관 기간과 재사용 상한(8시간)과 refresh 수명(90일)은 서로 다른 값이다(§10.2 기간 구분).
consequences: 동의 기록은 보관 기간 동안 남는다. 보관 TTL 이 판정을 대신하지 않도록 구현 시험에서 확인해야 한다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §10.2, §17.7.b F절]
supersedes: []
superseded_by: []

---

## DEC-140 — 연결을 해제한 뒤 다시 연결하면 새로 동의해야 한다 (RPL-464, RPL-447)

**Status:** accepted
**Owner / scope:** core·OAuth / 연결 해제 이후 재연결 조건(§10.2 본문, §17.7.b F절)
**Decision date:** 2026-12-11
**Approval source:** Owner 결정, 2026-12-11, Order 세션 원문
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 사용자가 연결을 해제한 뒤 다시 연결하면 이전 동의를 쓰지 않고 새로 동의해야 한다(MUST).
- 연결 해제 시작 경로(진입점)는 이 결정에 포함되지 않는다. 미정(제안)으로 남긴다.
- 보강(2026-12-14, Owner 결정 Q-447-1, RPL-447, 새 DEC 아님): 거부 유지. 기존 Family 의 논리적 폐기가 확인되기 전(연결 해제 사유 `RevokeRetry` 표식 미완료)에는 재동의·재연결을 거부하고 "처리 중"을 안내한다. 물리적 토큰 삭제 완료는 기다리지 않고, 완료 후 정상 재연결을 허용한다. 기존 `RevokeRetry` 를 재사용하며 별도 인프라는 없다. P1–P4 와 기존 Owner Gate 는 유지한다(§10.2.a).

- 보강(2026-12-17, Owner 결정, RPL-448, 새 DEC 아님. 근거: [Jira RPL-448 코멘트 11664](https://ranikunlabs.atlassian.net/browse/RPL-448?focusedCommentId=11664)): `/revoke`(RFC 7009)는 제시 RT 가 속한 회전 사슬만 폐기한다(Grant 전체 아님). 기존 AT·다른 사슬·Grant·동의·AS 세션은 유지한다. 폐기 의도와 사슬 표식을 한 트랜잭션으로 확정한다. 확정 실패는 폐기 미접수(재시도 가능 오류)이고 200 이 아니다. 확정 뒤 정리가 실패하거나 64홉에 걸려도 표식은 유지하며 재요청이 이어서 완료한다. 확정과 회전의 경쟁은 같은 항목의 트랜잭션 충돌로 직렬화한다. 표식 충돌로 진 회전은 invalid_grant 로 거부하고 Grant 는 폐기하지 않는다(동시 consume 패자와 재사용 탐지는 기존대로 Grant 폐기). 제시 RT 레코드가 없으면 멱등 200 이 예외이며, 안전 조건(표식 차단 또는 유효 후속 부재, 실패 상태를 부재로 성공 처리하지 않음, 다른 Family·Grant·AT·세션 무영향)을 만족할 때만 성립한다(§10.2.d (a), Owner 결정 2026-12-17). 사슬 식별자 없는 legacy 행의 소비 후 후속 부재 상태는 알려진 한계이며, DEV 데이터 검증과 신규 코드 생성 가능성 검증 전에는 배포 Gate 를 해제하지 않는다(§10.2.d legacy, Owner 결정 2026-12-17, RPL-448). 사슬 식별자 없는 legacy 행의 회전은 invalid_grant로 거부한다(재동의). AT 유지의 잔여 위험(최대 30분)과 RFC 7009 §2.1 SHOULD 편차 근거는 §10.2.d 에 기록한다. 발효와 구현 위임은 별개다(§10.2.d).

- 보강(2026-12-17, Owner 결정, RPL-448, 새 DEC 아님. 근거: RPL-448, 2026-12-17 Owner 결정): 회전 중 상대를 판별할 수 없는 트랜잭션 충돌은 짧게 재조회한 뒤 재시도 가능한 503 으로 닫는다. Grant 는 폐기하지 않고 토큰도 발급하지 않는다(§4.3 6단계).

구현 상태: 계약 본문에만 정했다.
constraints: RFC 7009 토큰 폐기(`/revoke`)는 완화하지 않는다. 연결 해제와 구분한다.
consequences: 해제 후 재연결 때마다 동의 화면이 뜬다. 해제 진입점과 폐기 주체가 확정돼야 이 조건을 시험할 수 있다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §10.2, §17.7.b F절]
supersedes: []
superseded_by: []

---

## DEC-141 — §17.3 OAuth Consent 권한은 조건부 UpdateItem만 허용하고 삭제는 주지 않는다. Core에는 oauth-state 권한을 추가하지 않는다 (RPL-464, RPL-447)

**Status:** accepted
**Owner / scope:** OAuth·Core / §17.3 Role × Resource × Action 매트릭스(oauth-state 행, 최소 변경)
**Decision date:** 2026-12-11
**Approval source:** Owner 결정, 2026-12-11, Order 세션 원문
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- OAuth Lambda 의 oauth-state 권한에 Consent 기록용 조건부 `UpdateItem`(동의 기록·연결 해제 `disconnectedAt`)만 추가한다. `PutItem` 은 주지 않는다. 기록 방식은 §10.2 (f)·(h)다(근거: 보안 불변식 정합화, oh-my-ai#450 외부 검수 M-01, Owner 결정 2026-12-11 "#98에 반영 후 병합"). 방향은 바꾸지 않는다.
- Consent 기록에는 `DeleteItem` 을 주지 않는다.
- Core ECS Task Role 의 oauth-state 권한은 0 으로 유지한다. Core 에 oauth-state 권한을 추가하지 않는다.
- 권한표 변경은 이 행으로 최소화한다.

구현 상태: 계약 매트릭스만 바꿨다. IAM 정책 적용은 platform-infra 에서 별도 진행한다.
constraints: DEC-126(M-8)과 §17.3 Core oauth-state "없음(0)" 행을 유지한다. 테이블 단위 `DeleteItem` 잔여 위험(M-2)은 그대로 남는다.
consequences: IAM 은 테이블 단위라 Consent 항목의 삭제를 IAM 으로 막지 못한다. 구현 시험과 코드 검사로 막아야 한다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §17.3]
supersedes: []
superseded_by: []

---

## DEC-142 — 동의 제출 검증은 Core가, 동의 기록 소유와 최종 바인딩 검증은 OAuth가 맡는다 (RPL-464, RPL-447)

**Status:** accepted
**Owner / scope:** core·OAuth / 동의 제출 책임 분리(§10.2 2단계, §10.3 M-8·M-9)
**Decision date:** 2026-12-11
**Approval source:** Owner 결정, 2026-12-11, Order 세션 원문
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정:

- 동의 제출 검증(세션·interaction·CSRF)은 Core 가 맡는다.
- 동의 기록 소유(oauth-state 기록 작성)와 최종 바인딩 검증(bindingHash·clientId 대조)은 OAuth 가 맡는다.

구현 상태: 계약 본문과 DEC-131·DEC-134 의 책임 분리와 같다. 새 동작은 없다.
**개정(2026-12-16, RPL-447·RPL-464, Owner 승인. 본문은 보존하고 개정 줄만 추가):** 책임 분리를 다음으로 갱신한다. Core(Identity)는 사용자 인증과 자신의 세션·CSRF 검증, 명시적 동의 화면과 확정 서버 시각(`consentedAt`)의 핸드오프 기록을 맡는다. OAuth 는 interaction 의 유효성·만료·client·브라우저 결합의 최종 검증, 검증 후 그 `consentedAt` 을 `Consent#` 에 저장하는 동의 기록(consentVersion 원자 조건)과 최종 바인딩 검증을 맡는다(Owner 2026-12-16 확정 시각 유지 승인). Identity 에 oauth-state 조회 권한을 주는 방식은 제외됨. 계약 PR 은 독립 GATE 검수와 Owner 승인·정책 발효 전까지 미발효다(발효 순서: 계약 → GATE 검수 → Owner 승인·발효 → 구현 → E2E).
constraints: Core 는 oauth-state 에 쓰지 않는다(§17.3). 쿠키 기반 bindingHash 방식은 DEC-125 대로 유지한다.
consequences: 쓰기 주체가 OAuth 한 곳으로 모인다. 제출 검증과 최종 판정이 다른 주체라 두 주체 모두 시험해야 한다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §10.2, §10.3]
supersedes: []
superseded_by: []

---

## DEC-149 — 가입 티켓은 Beta 서버가 중계하고, 가입 엔드포인트는 start와 complete를 묶은 1개만 둔다 (RPL-464)

**Status:** accepted
**Owner / scope:** Beta·Identity / 가입 티켓 전달 방식과 서버 간 가입 호출 범위(§3.11.7, §3.11.9 D-2·D-4)
**Decision date:** 2026-12-16
**Approval source:** Owner 설계 방향 승인, 2026-12-16, RPL-464 (MCP Main 세션 원문)
**Document review:** 독립 검수 NOT_RUN(계약 PR 검수 전).

결정:

- 가입 티켓은 브라우저 → Beta 서버 → Identity 내부 가입 API 요청 본문 순서로만 전달한다. 브라우저가 Identity 에 쿠키를 직접 제시하지 않는다.
- Beta 의 Identity 가입 호출은 start 와 complete 를 한 요청에 묶은 엔드포인트 1개만 허용한다. complete 단독 노출은 금지한다.
- D-4(쿠키 same-site 관계)는 서버 중계로 종결한다. FE Origin 과 Beta API Origin 의 same-site 여부는 실제 브라우저 검증 전까지 UNKNOWN/NOT_RUN 이다.

constraints: 티켓·비밀번호는 로그·저장·캐시·URL 에 남기지 않는다. 소유권·티켓·만료·세대·중복 가입 검증을 유지한다. 계약 PR 승인 전에는 구현하지 않는다. 가입 완료 후 쿠키 삭제와 응답 유실 복구 계약을 유지한다.
consequences: Beta 가 비밀번호와 티켓을 중계하므로 Beta 쪽 로그 누출 위험이 커진다. 비밀번호 중계 MUST 와 구현 시험이 필요하다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §3.11.6, §3.11.7, §3.11.9]
supersedes: []
superseded_by: []
Jira: RPL-464
## DEC-150 — OAuth 시계 판독은 AWS 관리형 NTP를 기준으로 하고, 역행·불연속은 fail-closed로 감지한다 (RPL-448)

**Status:** accepted (방향 결정. 시계 오차 증명과 활성화는 별도 실측 전까지 NOT_RUN)
**Owner / scope:** OAuth Lambda·Core / §10.2.a P2 시계 판독 방식(RPL-448)
**Decision date:** 2026-12-16
**Approval source:** 2026-12-16 MCP Main 세션 Owner 질문 박스 직접 답변. 원문:
> "AWS 관리형 NTP/Amazon Time Sync를 기본 시간 기준으로 사용하는 방향으로 진행해. DynamoDB Date 헤더 비교는 보조적인 시계 이상 감지 수단으로만 사용하고, 실제 NTP 동기화 상태나 TTL 시계 오차 상한을 증명했다고 처리하지 마. 기존 O-2 10초 유지. 시스템 시각과 monotonic clock을 활용한 역행·불연속 감지. 콜드스타트 및 실제 요청 시 필요한 시간 검증. 이상 감지 시 기존 fail-closed 유지. 신규 시계 서비스, 저장소, 주기적 Lambda 호출 추가 금지. AWS 관리형 환경에서 직접 확인할 수 없는 조건은 Foundation 계약의 최소 변경안으로 제안해. 보안 불변식을 유지하면서 검증 가능한 조건과 검증 불가능한 가정을 분리하고, 기존 계약 변경 PR에 통합할 수 있는지 확인해. 시간 검증만 해결하면 모든 활성화 조건이 충족된다고 판단하지 말고 P1~P4의 남은 차단 조건도 같이 정리해. 과설계하지 말고 실제 DEV E2E를 진행할 수 있는 최소 범위로 종결해."
Jira: RPL-448 (링크는 MCP Main이 RPL-448 코멘트로 추가 예정)
**Document review:** 독립 검수 NOT_RUN(계약 PR 검수 전).
**번호 주의:** DEC-149는 PR #112(RPL-464)가 쓰는 번호다. dev 의 마지막 번호는 DEC-148이다. 두 PR이 모두 머지되면 번호가 달라질 수 있으므로 머지 순서에 따라 재번호가 필요할 수 있다.

결정:

- 시간 기준은 AWS 관리형 NTP(Amazon Time Sync)다. 기존 O-2(10초)는 유지한다.
- 판독은 콜드 스타트 기준점, 판정 직전 벽시계·monotonic 경과 차이 확인, 역행 확인으로 한다. DynamoDB Date 헤더 비교는 보조 이상 감지로만 쓴다.
- 이상이면 fail-closed다. 신규 시계 서비스·저장소·주기적 Lambda 호출은 추가하지 않는다.
- NTP 동기화 상태, δ ≤ O-2, TTL 시계 오차 ε_ttl은 증명된 것으로 처리하지 않는다(NOT_RUN).
- **두 층 분리(2차 Owner 승인, 2026-12-16).** (1) 런타임 층: AWS 관리형 시간을 쓰고, 벽시계·monotonic clock 비교와 직전 관측값으로 역행·불연속을 감지한다. 실제 이상이나 판독기 오류면 fail-closed. (2) P2 Gate 층: δ, ε_ttl, W_max 의 안전 상한 검증을 별도로 유지한다.
- NTP 직접 관측 불가 자체는 매 요청의 거부 조건이 아니다. 판독기 PASS 는 절대 시각 정확성이나 NTP 동기화의 증명으로 취급하지 않는다. 실측만으로 안전 상한이 증명되지 않으면 UNKNOWN 과 활성화 차단을 유지한다.
- O-2 10초, 만료·회수·동의 세대 불변조건은 바꾸지 않는다. 별도 NTP 서버·저장소·주기적 Lambda 는 만들지 않는다. 격리 DEV 검증은 준비하되 실제 사용자 기능 활성화 Gate 는 유지한다.
- **요청 사이 벽시계 전진(3차, 2026-12-16 Owner 질문 박스 답변).** 단독 잠금 조건으로 쓰지 않는다. 런타임 감지 범위는 역행과 요청 내 불연속이다. 한계: 요청 사이 전진은 감지하지 못한다(#472 검증 기록에 명시). 확인: DEV 에서 Lambda 유휴 후 복귀 시 벽시계·monotonic 동작을 실측하며 상태는 NOT_RUN. O-2 10초, δ·ε_ttl·W_max 검증, P1~P4 Gate 는 유지한다. 미실측 조건을 PASS 로 바꾸지 않는다.
- 적용 위치: §10.2 (k)의 시계 문단, §10.2.a P2 (iii)·(iv), 검증 범위 표, P2 활성화 차단 조건.
- **Approval source (2차):** 2026-12-16 Order 세션 Owner 질문 박스 답변 "두 층 분리안을 승인한다"(위 결정 항목의 요지와 같다).

constraints: 판독기 PASS는 시계 오차 증명이 아니다. P1~P4 활성화 차단 조건은 시간 검증과 별개로 남는다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md §10.2.a P2, P1–P4 요약]
supersedes: []
superseded_by: []

---

## DEC-151 — Ranikun Labs 데이터 전략을 Relational-first Design·DynamoDB-first Runtime·Migration-ready로 정하고 Identity 인증 정본을 DynamoDB로 옮긴다 (RPL-422)

**Status:** accepted (Owner 기술 방향 결정. Foundation 계약 조항 개정·발효, 구현 위임, AWS 리소스 생성, Migration·Cutover, 인프라 삭제는 미승인)
**Owner / scope:** Ranikun Labs 신규 서비스 데이터 전략, Shared Identity 인증 저장소, Dev AI V0.1 Open Beta
**Decision date:** 2026-12-17
**Approval source:** 2026-12-17 Owner 결정 3~5차(Confluence 55640065 부록 12·16절, Jira RPL-422 코멘트 11679·11683)와 같은 날 Ranikun Main V4 BOOTSTRAP 지시(신규 데이터 전략 및 Identity 전환 풀버전).
Jira: RPL-422 (전환 Primary Issue는 Owner 지정 대기)
**Document review:** 독립 검수 NOT_RUN.
**번호 주의:** dev 기준 마지막 번호는 DEC-150이다. 다른 열린 PR과 번호가 겹치면 병합 순서에 따라 재번호한다.

결정:

- 데이터 전략: Relational-first Design(논리 ERD·제약은 PostgreSQL 기준) / DynamoDB-first Runtime(신규 서비스 운영 저장소 기본값) / Migration-ready Architecture(Port·Adapter·일회성 Converter). 정본 ADR-0025.
- Identity: Java 21 Spring Boot Identity Lambda, SnapStart ON, 초기 1024MB, Non-VPC, DynamoDB 인증 정본, 기존 Upstash 유지(정본 아님), ElastiCache·신규 NAT 제외, 기존 OAuth·MCP Lambda 재사용, 인증 경로에서 Aurora·ECS Wake·Snapshot 동기화 제거.
- Finance·Carelog는 당분간 Aurora 유지. Dev AI V0.1 Open Beta 출시는 전환 완료·E2E까지 HOLD.
- 대체·개정 대상(공식 개정은 계약 PR에서 확정): DEC-093(D3) 대체, DEC-095(D6) 대체, DEC-091(D1) 부분 대체(Identity만 Lambda), D4 "기존 Wake·Identity 가입"(독립 DEC 없음) 대체, DEC-119·DEC-123 대체, DEC-127 재정의. DEC-092·094·097(D2·D5·D7)은 유지하되 D5는 Identity에 적용하지 않고 D7 서명 주체는 재판정.

constraints: 과거 결정 본문은 수정하지 않는다. 계약 `platform-v2-auth-contract.md` 조항은 별도 개정 PR·독립 검수(MAJOR 0) 전까지 현행 그대로다. 보안 불변식(ACTIVE·GRANTED만 허용, 단조 마커, 동의 세대, refresh 회전·재사용 방지, fail-closed, `sub = platform_account_id`)은 유지한다.
affected_docs: [docs/adr/ADR-0025-relational-first-dynamodb-first-runtime.md, docs/architecture/backend-service-foundation/identity-dynamodb-transition-design.md, docs/contracts/backend-service-foundation/platform-v2-auth-contract.md (후속), docs/adr/ADR-0017 (부분), docs/adr/ADR-0020 (부분)]
supersedes: []
planned_supersession: "DEC-093·DEC-095·DEC-119·DEC-123 — 계약 개정 PR 병합 시 supersedes·superseded_by를 함께 기록"
superseded_by: []

---

## DEC-154 — Platform V2 인증 계약을 Identity DynamoDB 단일 정본 기준으로 개정한다 (RPL-446, RPL-422)

**Status:** proposed (계약 개정 초안. 계약 PR 병합·발효 승인 전까지 효력 없음)
**Owner / scope:** core / `platform-v2-auth-contract.md` §2.1·§3.2~§3.6·§3.10·§3.11·§6.2·§9·§10.4·§11·§17.2.a
**Decision date:** 미정(발효 승인일)
**Approval source:** 방향은 DEC-151(2026-12-17 Owner 기술 방향 결정). 이 개정의 발효 승인은 별도 Owner Gate다.
Jira: RPL-446 (상위 Epic RPL-422)
**Document review:** 독립 검수: #119 Delta MERGE_READY(59cda04), D7 반영 후 Delta 재검수 대상.
**번호 주의:** 이 초안 작성 시점 브랜치의 마지막 번호는 DEC-151이다. 열린 PR #116이 DEC-151(jti 결합)·DEC-152(scope 결합)를 쓰므로 이 초안은 DEC-153으로 재번호했다가, dev 에 DEC-151(RPL-422 방향 결정)이 병합되고 #116 재번호(152·153)가 예정되어 DEC-154 로 다시 정했다. 2026-12-17 #116 통합 시 본 결정은 DEC-154, #116 의 DEC-151(jti)은 DEC-155, #116 의 DEC-152(scope)는 DEC-156 으로 둔다. 152 는 열린 #116 PR 이, 153 은 구 T1 브랜치가 쓰므로 피했다. DEC-151 번호 충돌(본 개정의 Owner 기술 방향 결정 vs #116의 jti 결정)은 #116 의 jti 결정을 DEC-155 로, scope 결정을 DEC-156 으로 재부여해 해소했다(2026-12-17). 번호 재부여는 T1 발효 승인과 함께 Owner 가 확인한다.

결정(초안):

- Owner 지시(2026-12-17, RPL-446 1차 검수 반영): Consent 쓰기 단일 Writer는 OAuth Lambda다. Identity Lambda는 handoff 행만 쓰며 oauth-state Consent 쓰기 권한이 없다(설계 §6.3).
- Owner 지시(2026-12-17, RPL-446 1차 검수 반영): 가입은 TransactWriteItems 1회(전부 또는 전무)로 쓰고, 자격 자동 부여는 이메일 인증 직후 같은 요청 안에서 1회만 시도한다. 실패하면 미부여(fail-closed)로 남고, 회복은 지표·경보와 운영자 부여 Use Case(RPL-537)로만 한다. 미완료 회수는 identity 테이블 `REVOKE_PENDING#` 항목으로 남기고 재부여·자동 부여를 거부한다.
- `account_status` 항목이 계정 상태·Dev AI 자격·두 마커의 단일 정본이다. Aurora 원천·사본 구조, 2-저장소 쓰기 순서, Aurora 행 잠금을 없애고 항목 `version` 조건부 쓰기(`newV = :readV + 1`)로 직렬화한다.
- 자격 전이 I0~I6을 항목 조건부 쓰기로 재작성한다. 자동 부여는 `TransactWriteItems`(account-status `UpdateItem` + identity `REVOKE_PENDING#` ConditionCheck `attribute_not_exists(pk) OR attribute_exists(resolvedAt)`)로 쓰며 조건은 `version = :readV AND accountStatus = ACTIVE AND attribute_not_exists(devAiAccess)`다. 회수는 단일 `UpdateItem`이고 `version + 1`과 `mcpRevokedAfter` 단조 상승이며 재시도로 반드시 반영한다. 조건 f(계정·자격 전이 독립)는 유지한다.
- 상시 재조정(O-4)은 Cutover 기간 한정으로 줄인다. PITR 복원 절차는 마커 상승 + 테이블 밖 기록 재적용 + 완료 전 트래픽 차단으로 유지한다.
- `shared_signup`은 `identity` 테이블 `SIGNUP#` 항목으로 옮기고 V6 트리거 불변식을 조건식으로 옮긴다.
- 로그아웃은 마커(MUST) → refresh family 폐기 → Gateway blacklist 순서이며 셋 다 성공해야 성공이다.
- Identity Lambda만 Redis를 두 용도(rate limit, Gateway blacklist 기록)로 쓴다. OAuth·MCP Lambda는 `identity` 테이블·제품 HMAC에 접근하지 않는다.
- Snapshot 키 `kms:Sign` 주체는 재판정 대상이다(권장: 별도 함수). D7·DEC-097 재판정 전까지 Snapshot 발급을 켜지 않는다.
- 기존 시험 T36~T68은 지우지 않고 의미 보존 매핑표로 신규 조건에 연결한다.
- Dev AI 플랫폼 계정 로그인·refresh는 제품 클레임(`organizationId`·`role`·`publicId`) 조회 없이 Identity 정본만으로 발급한다(계약 §3.10 보충, 작성자 제안). 제품 로그인·토큰 계약은 바꾸지 않는다. 서명 키 동일성, 수신자 구분(`aud`·`typ`), GRANTED 발급 조건, §12.1 Gateway 검증 문구와의 충돌은 Owner 결정 대상이다(UNKNOWN).
- (제안, Owner 결정 대기) 자동 부여 실패 복구를 Dev AI 경로 요청당 1회 재시도(같은 TransactWriteItems 재사용)로 제안한다. 재시도는 Dev AI 가입·인증 Transact 가 남긴 부여 대기 표식이 있는 계정에만 하며 Open Beta 판정 전체를 다시 한다. Carelog·Finance 가입 계정은 대상이 아니다. 진입점, 상한, 경보 임계값, 표식 방식과 이름은 Owner 결정 대상(계약 §3.10 보충 (d))이다. 채택하면 기존 '회복은 운영자 부여만' 지시를 개정하므로 Owner 확인을 받는다. 운영자 부여는 예외 복구로 남긴다.

constraints: 과거 결정 본문은 수정하지 않는다. 보안 불변식(ACTIVE·GRANTED만 허용, 단조 마커, 회수·차단 우선, 동의 세대 결합, refresh 회전·재사용 시 family 폐기, ConsistentRead·fail-closed, `sub = accountId`, 세 권한 분리)은 약화하지 않는다. 구현·AWS 리소스 생성·Cutover·데이터 삭제는 이 결정의 범위가 아니다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/architecture/backend-service-foundation/identity-dynamodb-transition-design.md]
supersedes: [DEC-093, DEC-095, DEC-119, DEC-123]
superseded_by: []
대상 블록 후속 처리: 이 개정 PR이 반영될 때 DEC-093·DEC-095·DEC-119·DEC-123 블록의 `superseded_by`에 DEC-154를 추가한다. 이 초안은 대상 블록을 고치지 않는다. DEC-127은 재정의(공유 `version` 유지, Aurora 일치 요건 삭제)이며 대체하지 않는다. DEC-091은 부분 대체(DEC-151 기록), DEC-121은 유지한다.

---

## DEC-155 — 동의 확인 토큰은 access JWT의 jti와 accountId·interactionUid·clientId에 묶는다 (RPL-447, #116 흡수)

**Status:** accepted (방향 승인 2026-12-17). 효력은 T1 개정 블록과 함께 Owner 발효 승인 뒤 생긴다. 독립 검수: #119 Delta MERGE_READY(59cda04), D7 반영 후 Delta 재검수 대상. 구현·활성화는 NOT_RUN
**Owner / scope:** Identity(Core)·OAuth / G4 동의 확인 토큰 결합(§10.2 #116 통합 블록, §15 D-15)
**Decision date:** 2026-12-17
**Approval source:** Owner 직접 결정 2026-12-17(Identity 세션 원문 요지, RPL-447 B안 승인). 기록 링크는 Main 이 RPL-447 코멘트로 추가한다.
Jira: RPL-447, RPL-446(T1 통합)
원출처: #116(`claude/rpl-447-jti-scope-contract`, 구 번호 DEC-151). dev 의 DEC-151(RPL-422)과 번호가 충돌해 DEC-155 로 재부여했다. #116 은 T1 병합 뒤 superseded 로 닫는다(Main 처리).

결정: access JWT 를 발급할 때마다 새 난수 `jti` 를 만들고, 동의 확인 토큰을 accountId·jti·interactionUid·clientId 에 묶는다. 기존 Bearer 해시 결합은 이 jti 결합으로 바꾼다. `jti` 는 토큰 식별자이며 로그인 세션 식별자(sid)가 아니다. 동의 중 access JWT 가 갱신되면 기존 확인 토큰을 재사용하지 않고 동의를 처음부터 다시 받는다. `jti` 없는 기존 JWT 는 동의 발급·확정 두 경로에서만 401 로 거부하고, 전역 JWT 검증은 바꾸지 않는다.

constraints: sid 결합은 G-3 Owner 승인 뒤 별도 결정이다. Gateway·로그아웃·세션 정책은 바꾸지 않는다. 만료 403, `jti` 누락 401, 시계 오류 500 정책을 따른다.
Document review: 독립 검수: #119 Delta MERGE_READY(59cda04), D7 반영 후 Delta 재검수 대상.
대응 위치: 계약 §10.2 #116 통합 블록의 "결합 요소", "jti 규칙", "갱신 뒤 재시작", §15 D-15 설명.

## DEC-156 — 동의 화면은 이번 OAuth 요청의 실제 scope를 보여 주고 확정·consume에서 정확히 대조한다 (RPL-447, #116 흡수)

**Status:** accepted (방향 승인 2026-12-17). 효력은 T1 개정 블록과 함께 Owner 발효 승인 뒤 생긴다. 독립 검수: #119 Delta MERGE_READY(59cda04), D7 반영 후 Delta 재검수 대상. 구현·활성화는 NOT_RUN
**Owner / scope:** Identity(Core)·OAuth / G5 동의 화면 앱 정보와 실제 scope 결합(§10.2 #116 통합 블록, §17.2.b)
**Decision date:** 2026-12-17
**Approval source:** Owner 직접 결정 2026-12-17(Identity 세션 원문 요지, RPL-447 b2안 승인). 기록 링크는 Main 이 RPL-447 코멘트로 추가한다.
Jira: RPL-447, RPL-446(T1 통합)
원출처: #116(구 번호 DEC-152). 번호는 DEC-156 으로 재부여했다. 구 번호 DEC-152 는 열린 #116 PR 이 쓰고, DEC-153 은 구 T1 브랜치가 쓰므로 피했다. DEC-149 는 dev 에 병합되어 있다(PR #112, RPL-464).

결정: 동의 화면은 권한 상한이 아니라 이번 OAuth 요청의 실제 scope 를 보여 준다. 앱 이름과 허용 상한은 Identity 고정 표(코드 상수)에서 가져온다. 미등록 clientId 와 상한 초과 scope 는 거부한다. Identity 는 OAuth interaction 을 읽지 않는다(DEC-142 유지). 발급 scope 는 표시·동의된 scope 와 정확히 같아야 하며, OAuth consume 에서 interaction scope 와 정규화 후 일치할 때만 code·토큰을 발급한다. 표의 실제 값과 정규화 상수는 구현 전 Owner 확정이 필요하다(현재 UNKNOWN).

constraints: 고정 표는 새 DB·관리 콘솔 없이 Identity 코드 상수로 둔다. scope 는 G3 쿼리 → G4 발급 응답·토큰 결합 → G2 확정·PutItem → §17.2.b consume 순으로 대조한다.
번호 주의: 구 #116 의 "DEC-149 는 PR #112 가 쓰는 번호" 메모는 DEC-149 가 dev 에 병합되어 해소되었다.
Document review: 독립 검수: #119 Delta MERGE_READY(59cda04), D7 반영 후 Delta 재검수 대상.
대응 위치: 계약 §10.2 #116 통합 블록의 "G5", "G3 쿼리", "G2 확정 요청", §17.2.b 변경.

---
## DEC-157 — Dev AI 웹 로그인 Refresh Token은 불투명 값·유휴 30일·절대 90일·조건부 1회 회전으로 두고 MCP refresh와 분리한다 (RPL-446)

**Status:** accepted (Owner 결정 2026-12-17). 효력은 T1 개정 블록과 함께 Owner 발효 승인 뒤 생긴다. 구현·활성화는 NOT_RUN
**Owner / scope:** Identity(Core)·OAuth / Dev AI 웹 로그인 Refresh Token 계약(계약 §4.8·§4.9, §3.10 발급 클레임 집합·UNKNOWN 목록)
**Decision date:** 2026-12-17
**Approval source:** 2026-12-17 Owner 결정(Dev AI 웹 로그인 Refresh Token). 기록 링크는 Main 이 RPL-446 코멘트로 추가한다.
Jira: RPL-446 (상위 Epic RPL-422)
**Document review:** 독립 검수: 이 PR 의 D7 반영 HEAD 기준 Delta 재검수 대상(결과 미기록).

결정:

- 형식: 암호학적 난수 기반 불투명 값, 엔트로피 128비트 이상. 원문은 저장하지 않고 해시만 보관한다.
- 수명: 유휴 30일(성공 회전마다 갱신), 절대 90일(최초 family 생성 시점 고정, 회전으로 연장하지 않는다).
- 회전: 조건부 원자적 1회 소비. 재사용 시 family 폐기, grace 없음. 갱신할 때 ACTIVE·GRANTED·회수 마커(revokedAfter·mcpRevokedAfter)·REVOKE_PENDING# 를 다시 확인한다.
- 경계: Family·발급·검증·폐기를 MCP OAuth refresh 와 분리한다.
- 웹 전달: refresh 는 HttpOnly·Secure 쿠키(MUST), access 는 메모리 보관 + Bearer(기존 G2·G4 계약 유지). CSRF·SameSite·Origin 검증을 포함한다. CORS credentials 허용은 결정하지 않았다(아래 미결 항목).

결정하지 않은 것(미결, 이 DEC 로 확정하지 않는다):

- CORS credentials 허용(Dev AI 로그인·refresh·로그아웃 경로). 작성자 제안으로 변경 범위만 제시하며 Owner 확인 대상이다. 확인 전 활성화 금지. 엔드포인트 경로(제품 `/api/v1/auth/login` 과 분리 여부)도 미결이다.
- access 토큰의 쿠키화 범위(G2·G4 인증 방식, CORS credentials, 전 엔드포인트 CSRF, oh-my-ai-fe 토큰 보관). 출시 필수 조건이 아닌 선택 사항으로만 기록한다.
- 서명 키 값, `iss`·`aud` 값, refresh 엔드포인트 경로, 로그아웃 범위, 자동 부여 표식 이름, G5 고정 표 값.
- SameSite 값(FE·API same-site 실측 전까지 NOT_RUN), 쿠키 이름·Path 택일.
- 해제 화면 재로그인 요건(RPL-447 2026-12-15 Owner 승인)의 유지·폐지. 확정 전에는 유지한다(보수적 기본).

constraints: 발효는 T1 발효 Gate 와 함께다. DEC-154·155·156 과 같은 게이트에 묶인다. 구현·AWS 리소스 생성·활성화는 이 결정의 범위가 아니다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/architecture/backend-service-foundation/identity-dynamodb-transition-design.md]
supersedes: []
superseded_by: []

---

## DEC-158 — Dev AI 토큰 전달은 Refresh 쿠키 + Access 메모리·Bearer로 두고, 승인된 FE Origin에만 CORS credentials를 허용한다 (RPL-446)

**Status:** accepted (Owner 결정 2026-12-17). SameSite·쿠키 이름·경로는 미결
**Owner / scope:** Identity(Core)·OAuth / Dev AI 인증 계약 (계약 부록 J)
**Decision date:** 2026-12-17
**Approval source:** 2026-12-17 Owner 결정(Dev AI 인증 후속 결정). 기록 링크는 Main 이 RPL-446 코멘트로 추가한다.
Jira: RPL-446 (상위 Epic RPL-422)
**Document review:** 독립 검수: 이 후속 브랜치 HEAD 기준 검수 대상(결과 미기록).

결정:

- Refresh 는 HttpOnly·Secure 쿠키, Access 는 메모리 보관 + Bearer 로 보낸다(DEC-157 확인).
- 승인된 Dev AI FE Origin 에 한해 CORS credentials 를 허용한다. wildcard Origin 과 credentials 의 조합은 금지한다. CSRF·Origin 검증은 유지한다.
- 쿠키 `Domain` 은 최소 범위로 둔다. 쿠키 이름은 기존 제품(Carelog·Finance) 쿠키와 분리한다.
- Access 쿠키화는 이번 출시 범위에서 제외한다.
- 이 결정은 DEC-157 이 "결정하지 않음"으로 남긴 CORS credentials 허용을 확정한다. 그 항목만 부분 대체하며(대체: DEC-157 '결정하지 않은 것'의 CORS credentials 허용 항목), 나머지 DEC-157 문장은 그대로다. credentials 는 Dev AI 전용 로그인·refresh·로그아웃 경로에만 적용하고, 활성화는 엔드포인트 경로·SameSite 확정과 계약 §10.2.b 별도 Owner Gate 이후에만 한다.

결정하지 않은 것(미결, 이 DEC 로 확정하지 않는다):

- SameSite 값. 실제 FE·API 의 scheme·site 관계를 확인한 뒤 정한다. `SameSite=None` 을 기본으로 적용하지 않는다(NOT_RUN). [후속: DEC-165 로 `Lax` 우선 방향 확정, 최종값은 실측 대기]
- 쿠키 이름의 구체 값, `Path`, 허용 FE Origin 의 실제 값, Dev AI 로그인·refresh·로그아웃 엔드포인트 경로. [후속: DEC-165 로 쿠키 이름·Path 방향 확정, 경로 문자열은 작성자 확정안, Origin 실제 값은 UNKNOWN]

constraints: 발효는 #119 병합과 별도 Owner 발효 승인 뒤다. 구현·활성화는 이 결정의 범위가 아니다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md]
supersedes: []
superseded_by: []

---

## DEC-159 — 일반 Dev AI 로그아웃은 현재 로그인 Family만 폐기하고, 전체 기기·차단·자격 회수·MCP 연결 해제와 구분한다 (RPL-446)

**Status:** accepted (Owner 결정 2026-12-17). Access 잔존 시간 값은 미결
**Owner / scope:** Identity(Core)·OAuth / Dev AI 인증 계약 (계약 부록 J)
**Decision date:** 2026-12-17
**Approval source:** 2026-12-17 Owner 결정(Dev AI 인증 후속 결정). 기록 링크는 Main 이 RPL-446 코멘트로 추가한다.
Jira: RPL-446 (상위 Epic RPL-422)
**Document review:** 독립 검수: 이 후속 브랜치 HEAD 기준 검수 대상(결과 미기록).

결정:

- 일반 Dev AI 로그아웃은 현재 로그인 Family 만 폐기한다.
- 전체 기기 로그아웃, 계정 차단, 자격 회수, MCP 연결 해제는 서로 다른 Use Case 다. 서로 대신 쓰지 않는다.
- Finance·Carelog 의 로그아웃 계약(§9)은 바뀌지 않는다.
- Refresh 폐기를 이미 발급된 Access 의 즉시 무효화로 설명하거나 의존하지 않는다.

결정하지 않은 것(미결, 이 DEC 로 확정하지 않는다):

- 이미 발급된 Dev AI Access 의 최대 잔존 시간. 계약에 Dev AI access 수명 값이 없어 UNKNOWN 이다(MCP access 30분은 다른 토큰이다). [후속: DEC-164 로 Access 수명 30분이 확정되어 최대 잔존 시간은 30분으로 해소; 표기는 30분(시계 오차 허용 적용 시 +O-2)로 통일]
- Dev AI Access 에 대한 blacklist·즉시 무효화 장치를 둘지 여부.

constraints: 발효는 #119 병합과 별도 Owner 발효 승인 뒤다. 구현·활성화는 이 결정의 범위가 아니다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md]
supersedes: []
superseded_by: []

---

## DEC-160 — Dev AI 자격 부여 실패는 Dev AI 경로의 부여 대기 표식으로만 자동 복구한다 (RPL-446)

**Status:** accepted (방향, Owner 결정 2026-12-17). 표식 이름은 작성자 제안·미결
**Owner / scope:** Identity(Core)·OAuth / Dev AI 인증 계약 (계약 부록 J)
**Decision date:** 2026-12-17
**Approval source:** 2026-12-17 Owner 결정(Dev AI 인증 후속 결정). 기록 링크는 Main 이 RPL-446 코멘트로 추가한다.
Jira: RPL-446 (상위 Epic RPL-422)
**Document review:** 독립 검수: 이 후속 브랜치 HEAD 기준 검수 대상(결과 미기록).

결정:

- Dev AI 가입·인증 완료 과정이 만든 부여 대기 표식이 있는 계정에만 재시도한다.
- 재시도는 Dev AI 전용 로그인 또는 별도 복구 Use Case 에서만 한다. Finance·Carelog 로그인 경로에서는 자격을 조회하거나 바꾸지 않는다.
- 재시도 때 Open Beta 자격 조건을 다시 검사하고, ACTIVE·`version`·`REVOKE_PENDING` 을 확인한다. `REVOKED` 계정은 자동으로 다시 부여하지 않는다. 이미 `GRANTED` 이면 쓰지 않는다.
- 요청당 재시도 상한을 유지한다. 새로운 범용 복구 프레임워크는 만들지 않는다.

결정하지 않은 것(미결, 이 DEC 로 확정하지 않는다):

- 표식 이름. 작성자 제안은 pk `GRANT_PENDING#<accountId>`, sk `GRANT` 이며 기존 `REVOKE_PENDING#<accountId>`/`REVOKE` 규칙과 대칭이다. 기존 키 규칙과의 충돌은 발견하지 못했다(제안, Owner 확인 대기). [후속: DEC-166 으로 `GRANT_PENDING#` 접두 이름만 확정, 키 모양은 작성자 확정안]
- 재시도 진입점이 로그인인지 별도 호출인지, 경보 임계값.
- 상한의 구체 값("요청당 1회")과 배치·스케줄러 재시도 금지는 작성자 제안이다(Owner 원문은 상한 유지까지).

constraints: 발효는 #119 병합과 별도 Owner 발효 승인 뒤다. 구현·활성화는 이 결정의 범위가 아니다.
부분 대체: DEC-154 의 '회복은 운영자 부여만' 지시를 Dev AI 경로 재시도에 한해 대체한다(발효 시). 계약 §3.10 '자동 복구 경로 [제안]' 블록의 방향을 확정한다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md]
supersedes: []
superseded_by: []

---

## DEC-161 — MCP 초기 지원은 Claude·ChatGPT 우선, 최소 권한 후보는 mcp:read로 두되 clientId·등록 방식·실제 scope는 확인 전까지 UNKNOWN으로 둔다 (RPL-446)

**Status:** accepted (방향, Owner 결정 2026-12-17). 값은 모두 UNKNOWN
**Owner / scope:** Identity(Core)·OAuth / Dev AI 인증 계약 (계약 부록 J)
**Decision date:** 2026-12-17
**Approval source:** 2026-12-17 Owner 결정(Dev AI 인증 후속 결정). 기록 링크는 Main 이 RPL-446 코멘트로 추가한다.
Jira: RPL-446 (상위 Epic RPL-422)
**Document review:** 독립 검수: 이 후속 브랜치 HEAD 기준 검수 대상(결과 미기록).

결정:

- 초기 지원 대상은 Claude 와 ChatGPT 를 우선한다.
- 최소 권한 후보는 `mcp:read` 다.
- 기존 OAuth 호환성 계약은 줄이지 않는다.

결정하지 않은 것(미결, 이 DEC 로 확정하지 않는다):

- 실제 `clientId`, 클라이언트 등록 방식, 요청 scope, G5 고정 표 값. 이 저장소의 계약·결정 기록에서 확인되지 않았다(UNKNOWN). 값을 만들어 넣지 않는다.
- `mcp:read` 의 실제 사용 여부와 G5 정규화 규칙 통과는 실제 요청 scope 확인 전까지 UNKNOWN 이다.

constraints: 발효는 #119 병합과 별도 Owner 발효 승인 뒤다. 구현·활성화는 이 결정의 범위가 아니다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md]
supersedes: []
superseded_by: []

---

## DEC-162 — 신규 Dev AI 로그인 ID는 ASCII 기반으로 정규화하고, 이메일·표시 이름에는 같은 제한을 적용하지 않는다 (RPL-446)

**Status:** accepted (방향, Owner 결정 2026-12-17). 구체 규칙은 작성자 제안이며 Owner 확인 전 활성화 금지
**Owner / scope:** Identity(Core)·OAuth / Dev AI 인증 계약 (계약 부록 J)
**Decision date:** 2026-12-17
**Approval source:** 2026-12-17 Owner 결정(Dev AI 인증 후속 결정). 기록 링크는 Main 이 RPL-446 코멘트로 추가한다.
Jira: RPL-446 (상위 Epic RPL-422)
**Document review:** 독립 검수: 이 후속 브랜치 HEAD 기준 검수 대상(결과 미기록).

결정:

- 신규 Dev AI 로그인 ID 는 ASCII 기반으로 정규화한다.
- 이메일과 표시 이름에는 같은 ASCII 제한을 일괄 적용하지 않는다.

결정하지 않은 것(미결, 이 DEC 로 확정하지 않는다):

- 허용 문자·길이·대소문자 처리·정규화 시점·유일성 조건의 구체 값(계약 부록 J.5 의 작성자 제안). Owner 확인 전 활성화하지 않는다. [후속: DEC-166 으로 문자 `[a-z0-9._-]`·4~32자 확정, 나머지는 작성자 제안 유지]
- 기존 계정의 로그인 ID 와의 충돌·호환 규칙. 기존 계정 로그인을 바꾸지 않는 안과 소문자 조회 적용 여부는 모두 작성자 제안·미결이다(기존 `LOGIN#` 키의 대소문자·문자 집합 현황은 UNKNOWN).

constraints: 발효는 #119 병합과 별도 Owner 발효 승인 뒤다. 구현·활성화는 이 결정의 범위가 아니다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md]
supersedes: []
superseded_by: []

---

## DEC-163 — 이메일 유일성 잠금 키의 평문 노출을 줄이는 최소 변경안(키 기반 HMAC)을 제안 상태로 둔다 (RPL-446)

**Status:** proposed (제안·미결). 확정 아님
**Owner / scope:** Identity(Core)·OAuth / Dev AI 인증 계약 (계약 부록 J)
**Decision date:** 2026-12-17
**Approval source:** 2026-12-17 Owner 결정(Dev AI 인증 후속 결정). 기록 링크는 Main 이 RPL-446 코멘트로 추가한다.
Jira: RPL-446 (상위 Epic RPL-422)
**Document review:** 독립 검수: 이 후속 브랜치 HEAD 기준 검수 대상(결과 미기록).

결정:

- 확정된 것은 없다. 현재 설계에서 `EMAIL#<normalized>` 가 정규화된 이메일 평문을 DynamoDB 파티션 키로 쓰는지 확인한 사실만 기록한다(설계 §4.2 표).
- 키 없는 SHA-256 은 추측 공격에 약하다는 전제로, 키 기반 HMAC 최소 변경안을 제안으로 작성했다(계약 부록 J.6).

결정하지 않은 것(미결, 이 DEC 로 확정하지 않는다):

- 키 방식 채택 여부, HMAC 키 보관·회전 방식, 기존 `EMAIL#` 키의 이전 방식, 운영자 이메일 조회 방식. 모두 Owner 결정 대기다. [후속: DEC-167 로 HMAC-SHA256 방향과 서명 키 분리 확정, 나머지는 미결 유지]

constraints: 발효는 #119 병합과 별도 Owner 발효 승인 뒤다. 구현·활성화는 이 결정의 범위가 아니다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md]
supersedes: []
superseded_by: []

---

## DEC-164 — Dev AI Access Token은 전용 JWT·30분·전용 서명 키로 하고 iss·aud를 Dev AI 전용 값으로 분리한다 (RPL-446)

**Status:** accepted (Owner 2차 결정 2026-12-17). iss·aud 실제 문자열은 작성자 확정안
**Owner / scope:** Identity(Core)·OAuth / Dev AI 인증 계약 (계약 부록 J.8)
**Decision date:** 2026-12-17
**Approval source:** 2026-12-17 Owner 2차 결정(Dev AI 인증 세부 결정). 기록 링크는 Main 이 RPL-446 코멘트로 추가한다.
Jira: RPL-446 (상위 Epic RPL-422)
**Document review:** 독립 검수: 이 후속 브랜치 HEAD 기준 검수 대상(결과 미기록).

결정:

- Access Token 은 Dev AI 전용 JWT 이고 수명은 30분(1800초)이다. Refresh 는 DEC-157 의 D7 확정안(불투명 값, 유휴 30일, 절대 90일, 조건부 1회 회전)을 그대로 유지한다.
- 서명 키는 Dev AI 전용이다(Finance 참조 키·제품 HMAC 키와 분리, 키 값은 문서에 쓰지 않는다).
- `iss` 는 Identity 고정 발급자 URI, `aud` 는 Dev AI 전용 리소스 식별자다.
- 이로써 DEC-159 가 미결로 둔 "일반 로그아웃 뒤 Access 최대 잔존 시간"은 30분(시계 오차 허용 적용 시 +O-2)으로 확정된다. Refresh 폐기가 Access 를 즉시 무효화하지 않는다는 DEC-159 문장은 그대로다.
- Finance·Carelog·MCP 세션 계약은 바뀌지 않는다.

결정하지 않은 것(미결·UNKNOWN, 이 DEC 로 확정하지 않는다):

- `iss`·`aud` 의 실제 문자열. 기존 코드에는 Dev AI 값이 없다(UNKNOWN). 작성자 확정안: `iss = urn:ranikunlabs:identity:devai`, `aud = devai-identity-api`. 근거는 Gateway 의 Finance 참조 값 `urn:ranikunlabs:identity:finance:reference`·`finance-journal-reference`(FinanceReferenceProfileGuard.kt:20-21)의 이름 규칙이다. Owner 문자열 확인 전 활성화 금지.
- 서명 알고리즘·`kid` 규칙·키 보관 위치·시계 오차 허용 적용(O-2 10초). 환경변수 이름.

constraints: 발효는 #119 병합과 별도 Owner 발효 승인 뒤다. 구현은 Draft 로 진행할 수 있으나 미발효 계약에 의존하는 코드의 병합·활성화는 금지다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md]
supersedes: []
superseded_by: []

---

## DEC-165 — Dev AI Refresh 쿠키는 __Secure-devai_refresh·host-only·최소 Path로 하고 인증 엔드포인트를 Dev AI 경로로 분리한다 (RPL-446)

**Status:** accepted (Owner 2차 결정 2026-12-17). SameSite 최종값과 경로 문자열은 확인·확정 대기
**Owner / scope:** Identity(Core)·OAuth / Dev AI 인증 계약 (계약 부록 J.8)
**Decision date:** 2026-12-17
**Approval source:** 2026-12-17 Owner 2차 결정(Dev AI 인증 세부 결정). 기록 링크는 Main 이 RPL-446 코멘트로 추가한다.
Jira: RPL-446 (상위 Epic RPL-422)
**Document review:** 독립 검수: 이 후속 브랜치 HEAD 기준 검수 대상(결과 미기록).

결정:

- 쿠키 이름은 `__Secure-devai_refresh` 다. HttpOnly·Secure 이고 `Domain` 속성은 불필요하면 지정하지 않는다(host-only).
- `Path` 는 Dev AI 인증 API 에 필요한 최소 공통 경로로 한다.
- SameSite 는 실제 same-site 관계를 확인한 뒤 `Lax` 를 우선한다. CORS 는 승인된 Origin 에 한해 credentials 를 허용하고 CSRF·Origin 검증을 둔다(DEC-158 유지).
- Dev AI 인증 엔드포인트(가입, 이메일 인증 요청·확인, 로그인, refresh, 로그아웃)는 기존 API 버전·라우팅 규칙에 맞춰 제품 경로와 분리한다. 제품 `/api/v1/auth/login` 등은 바뀌지 않는다.
- 이로써 DEC-158 이 미결로 둔 쿠키 이름·Path 택일은 해소된다. `__Host-` 접두 안은 채택하지 않는다(Path 를 제한하므로).

결정하지 않은 것(미결·UNKNOWN, 이 DEC 로 확정하지 않는다):

- SameSite 최종값. FE·API 가 cross-site 이면 `Lax` 쿠키는 교차 사이트 fetch 에 실리지 않으므로 `Lax` 가 동작하지 않을 수 있다. 그때의 값은 실측 후 Owner 확인(NOT_RUN). `SameSite=None` 을 기본으로 적용하지 않는다.
- 경로 문자열. 작성자 확정안: 가입 `/api/v1/auth/dev-ai/signup`, 이메일 인증 `/api/v1/auth/dev-ai/email-verification/request`·`/confirm`, 세션 `/api/v1/auth/dev-ai/session/login`·`/refresh`·`/logout`, 쿠키 `Path=/api/v1/auth/dev-ai/session`. 근거: 기존 `/api/v1/auth/dev-ai/consent/*` 규칙(Gateway DevAiCorsConfiguration.kt:60-63). Gateway 공개 경로·CORS 허용 목록에는 아직 없다(구현 PR 에서 추가).
- 승인된 FE Origin 실제 값, Max-Age, CSRF 추가 방어 방식, 복구 Use Case 의 진입점.

constraints: 발효는 #119 병합과 별도 Owner 발효 승인 뒤다. 구현은 Draft 로 진행할 수 있으나 미발효 계약에 의존하는 코드의 병합·활성화는 금지다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md]
supersedes: []
superseded_by: []

---

## DEC-166 — 자격 복구 표식 이름 GRANT_PENDING#와 신규 로그인 ID 문자·길이를 확정한다 (RPL-446)

**Status:** accepted (Owner 2차 결정 2026-12-17). 정규화 세부는 작성자 제안
**Owner / scope:** Identity(Core)·OAuth / Dev AI 인증 계약 (계약 부록 J.8)
**Decision date:** 2026-12-17
**Approval source:** 2026-12-17 Owner 2차 결정(Dev AI 인증 세부 결정). 기록 링크는 Main 이 RPL-446 코멘트로 추가한다.
Jira: RPL-446 (상위 Epic RPL-422)
**Document review:** 독립 검수: 이 후속 브랜치 HEAD 기준 검수 대상(결과 미기록).

결정:

- 자동 복구 표식 이름은 `GRANT_PENDING#` 접두다(DEC-160 의 표식 이름 미결 해소).
- 신규 Dev AI 로그인 ID 는 허용 문자 `[a-z0-9._-]`, 길이 4~32자다(DEC-162 의 문자·길이 미결 해소).
- 정규화·유일성 조건은 계약 부록 J.5·J.8 에 명시한다.

결정하지 않은 것(미결·UNKNOWN, 이 DEC 로 확정하지 않는다):

- [작성자 확정안, Owner 확인 전 활성화 금지] 표식 키 모양 pk `GRANT_PENDING#<accountId>`, sk `GRANT`(기존 `REVOKE_PENDING#` 과 대칭). 유일성은 정규화된 값의 `LOGIN#<normalized>` 조건부 Put.
- 정규화 세부(작성자 제안 유지): 입력 경계에서 서버가 ASCII 대문자를 소문자로 바꾼다, 첫·끝 글자 영숫자, 연속 구분자 거부, 비 ASCII 거부. 대문자 입력을 소문자로 받아들일지 거부할지는 구현 전 확인한다.
- 기존 `LOGIN#` 키와의 충돌 사전 검사, 기존 계정 로그인 불변·소문자 조회 적용 여부(DEC-162 미결 유지).
- 표식 쓰기 시점(인증 Transact 와 같은 트랜잭션인지), 재시도 진입점, 상한 구체 값(DEC-160 미결 유지).

constraints: 발효는 #119 병합과 별도 Owner 발효 승인 뒤다. 구현은 Draft 로 진행할 수 있으나 미발효 계약에 의존하는 코드의 병합·활성화는 금지다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md]
supersedes: []
superseded_by: []

---

## DEC-167 — 이메일 인덱스 키는 HMAC-SHA256 방향으로 확정하고 키는 서명 키와 분리한다 (RPL-446)

**Status:** accepted (방향, Owner 2차 결정 2026-12-17). 키 형식·회전·이전 세부는 작성자 제안
**Owner / scope:** Identity(Core)·OAuth / Dev AI 인증 계약 (계약 부록 J.8)
**Decision date:** 2026-12-17
**Approval source:** 2026-12-17 Owner 2차 결정(Dev AI 인증 세부 결정). 기록 링크는 Main 이 RPL-446 코멘트로 추가한다.
Jira: RPL-446 (상위 Epic RPL-422)
**Document review:** 독립 검수: 이 후속 브랜치 HEAD 기준 검수 대상(결과 미기록).

결정:

- 이메일 유일성 인덱스 키는 HMAC-SHA256 방향이다. DEC-163 의 "제안·미결" 중 채택 여부가 확정으로 바뀐다.
- HMAC 키는 기존 서명 키와 분리한다. Secret 관리·키 회전·유일성 잠금에 미치는 영향을 계약에 서술한다(부록 J.6, J.8).
- 이메일 평문을 인덱스 키·로그·감사 기록에 불필요하게 노출하지 않는다.

결정하지 않은 것(미결·UNKNOWN, 이 DEC 로 확정하지 않는다):

- 키 형식(작성자 확정안: pk `EMAIL#<keyId>#<hex(HMAC-SHA256(K_email, 정규화 이메일))>`, sk `OWNER`), HMAC 키 보관 위치(Secrets Manager 값 또는 KMS HMAC), 회전 방식·주기, 기존 `EMAIL#` 키 이전과 Cutover 순서, 운영자 이메일 조회 방식.
- `owner_hmac` 키와 `K_email` 를 분리할지(작성자 제안: 분리).
- `PROFILE.primaryEmail`·`EXT#` `emailSnapshot` 의 평문 속성 처리(필요성·암호화)는 이 결정 범위 밖이며 UNKNOWN.

constraints: 발효는 #119 병합과 별도 Owner 발효 승인 뒤다. 구현은 Draft 로 진행할 수 있으나 미발효 계약에 의존하는 코드의 병합·활성화는 금지다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md]
supersedes: []
superseded_by: []

---

## DEC-168 — V0.1 로그인은 새 /authorize마다 재인증·명시 동의를 수행하고, 기존 MCP 호출·Refresh 갱신에는 재로그인·재동의를 요구하지 않는다 (RPL-447)

**Status:** accepted (V0.1 방향, Owner 결정 2026-12-17). 구현 진행 중, 계약은 발효 전.
**Owner / scope:** Identity·OAuth / Dev AI 로그인 재인증·동의 확인 (계약 §10.2 R5-m1, §10.2 G1(b), 승인 묶음 A15·A19)
**Decision date:** 2026-12-17
**Approval source:** 2026-12-17 Owner 직접 답(Main 세션 질문 박스). 구현 근거: oh-my-ai PR #517 (draft, base #501, HEAD 7db9d3bf26636c2e7a45dd70775d6ab566d7c8f7). Owner 기록 링크는 Main 이 RPL-447 코멘트로 추가한다(미기입).
Jira: RPL-447 (상위 RPL-446)

결정:

- V0.1 은 A안이다. 새 `/authorize` 요청마다 Identity 재인증과 명시적 동의 확인을 수행한다. [2026-12-23 Owner 승인 예외, DEC-187] Google 로그인의 재인증 부분만 연결 확인 코드(인증 계약 부록 M.7)로 대신한다. 새 로그인과 명시적 동의는 유지한다. 효력은 main 병합 때 생긴다.
- 기존 정상 MCP 호출과 Refresh Token 갱신에는 재로그인·재동의를 요구하지 않는다.
- 조건(모두 충족): 이전 계정 세션과 1회 표식 재사용 차단, AuthTx 와 인증 계정의 정확한 결합, 사용자 간 ClientEpoch 간섭 방지, 기존 Grant 불필요 폐기 금지, Origin·CSRF 검증 유지, G1(b) 8시간 재동의 생략 정책과의 불일치 정리, 기존 테스트 약화 없이 신규 흐름과 회귀 검증.
- 인증과 동의를 분리해 유효한 기존 동의를 재사용하는 B안은 향후 UX 개선 과제로 남긴다.

결정하지 않은 것(이 DEC 로 확정하지 않는다):

- B안의 설계와 도입 시점.
- `LoginOnce#` 1회 표식 제거에 따른 운영 문서 영향. 런타임 미사용과 IAM 제거는 구현 근거(OAUTH-LAMBDA.md, 검수 결과 인용)로 확인했다. 운영 문서 반영은 구현 후 확인.

affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/contracts/backend-service-foundation/devai-v01-activation-bundle.md]

---

## DEC-169 — 2026-12-18 Owner가 A1~A23 결정 방향을 수용하고, 최종 계약 발효는 별도 승인으로 둔다 (RPL-446)

**Status:** accepted (방향 수용, Owner 2026-12-18). 최종 발효는 아직 아니다. 계약 문서는 발효 전 상태를 유지한다.
**Owner / scope:** Dev AI 인증 계약 전체 (계약 `platform-v2-auth-contract.md`, 승인 묶음 `devai-v01-activation-bundle.md`)
**Decision date:** 2026-12-18
**Approval source:** 2026-12-18 Owner 지시(Main 세션 전달, Goal 지시 요지). 기록 링크는 Main 이 RPL-446 코멘트로 추가한다(미기입).
Jira: RPL-446 (상위 RPL-422)

결정:

- Owner 는 A1~A23 의 결정 방향을 수용한다. 이것은 방향 승인이다. 발효 승인이 아니다.
- 최종 발효 전에 A11·A15·A18·A19·A20·A22 의 정리 항목을 계약에 반영한다. 정리 방식은 승인 묶음 맨 앞 표를 따른다.
- 최종 발효 대상 HEAD 와 변경 사항은 하나의 승인 묶음으로 제시한다.

결정하지 않은 것(이 DEC 로 확정하지 않는다):

- 최종 계약 발효 자체(별도 Owner 승인).
- A20·A22·SES 응답 시간 차이 열거 가능성은 근거 분석 반영 대기다.
- 이후 같은 PR에서 근거 반영됨(2026-12-18): A20(§10.2.c-4 안전성 근거), A22·SES(§3.10.a 2단계 블록).

affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/contracts/backend-service-foundation/devai-v01-activation-bundle.md]

---

## DEC-170 — A1~A23 계약을 2026-12-18 발효하고, 로그인 잠금·SES 응답 하한·인프라 조건을 함께 승인한다 (RPL-446)

**Status:** accepted (계약 발효, Owner 승인 2026-12-18). 발효 대상 내용 SHA: c943f1e7ddde1e6922f2e347744ce9809b472689 (PR #120). PR #119(b1146c2c)는 미병합이며 #120 병합으로 함께 반영되고, #119는 병합 후 닫는다.
**Owner / scope:** Dev AI 인증 계약 (platform-v2-auth-contract.md, devai-v01-activation-bundle.md)
**Decision date:** 2026-12-18
**Approval source:** 2026-12-18 Owner 승인(Main 세션 전달). 근거 링크: RPL-446 Jira 코멘트 11723(Main 2026-12-18 추가).
Jira: RPL-446 (상위 RPL-422)

결정:

- A1~A23 의 최종 정합화된 계약을 발효한다. 발효 대상 내용은 위 SHA 다. 이 발효 커밋은 문서 상태 표기와 Owner 입력 항목 정리만 바꾼다. 코드·설정은 바꾸지 않는다.
- 조건(발효와 함께 승인):
  - 로그인 실패 10회·15분(900초) 잠금 정책을 유지한다. 잠금 악용 잔여 위험은 DEV 검증 단계에서 조건부 수용한다. 외부 Open Beta 공개 전 RPL-450 속도 제한을 적용·검증한다.
  - 운영자 잠금 해제 권한은 비밀번호 해시 등 다른 민감 데이터에 접근하지 않도록 최소화한다.
  - 최소 응답 시간 1.5초(platform-services #108 HEAD 59288d30)의 계정 열거 방지 효과와 Lambda 비용 영향을 DEV 에서 측정한다. 군(인증 전·ACTIVE·없음) 응답 분포가 분리되면 출시 판정은 BLOCKED 다.
  - FE Origin 은 https://devai.ranikunlabs.com 을 유지한다. MCP 도메인 후보는 mcp.devai.ranikunlabs.com 이다.
- clientId `devai-claude`: Main 운영 명명 후보, Owner 결정 아님. G5 표·실제 등록 확정은 별도 Owner 확인(부록 J.4 유지).
- SameSite `Lax`: 같은 사이트 도메인 가정의 후보, DEV 실측(NOT_RUN) 뒤 확정(계약 SameSite 항목 유지).
- scope: A10 `mcp:read` 최소 권한 방향 발효. 실제 요청 scope 는 DEV 확인.

결정하지 않은 것(발효 범위 밖, 현재 fail-closed 기본):

- 운영자 재부여와 A12 의 관계, Grant 0개 계정 해제 판정, 계정 식별 정보 마스킹 표시.
- Gateway 속도 제한 값(RPL-450 에서 정함), 서명 알고리즘·kid 규칙, 쿠키 Max-Age.

affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/contracts/backend-service-foundation/devai-v01-activation-bundle.md]

---

## DEC-147 — Governance v1.4·Taxonomy §8.3을 Owner 수락·발효한다 (RPL-208)

**Status:** accepted
**Decision date:** 2026-12-14
**Approval source:** Owner 수락, 2026-12-14, RPL-208

결정: 2026-12-14 Governance v1.4·Taxonomy §8.3 Owner 수락·발효(기준 2058c5c8, Closure #101 b3a84d9, effective_from 2026-12-14T15:31:30+09:00) RPL-208

affected_docs: [docs/governance/portfolio-work-management-governance.md, docs/governance/jira-field-taxonomy.md, docs/governance/README.md]
constraints: Closure 병합~기록 PR 병합 사이 생성·변경 이슈는 v1.3 확정. 발효 시각 이전 이슈를 v1.4·§8.3으로 소급 재분류하지 않는다.
Jira: https://ranikunlabs.atlassian.net/browse/RPL-208

---

## DEC-148 — harness-foundation-docs는 dev에서 정책 개정안을 통합하고 main에서 승인된 정책을 발효한다 (RPL-499)

**Status:** accepted
**Decision date:** 2026-12-16
**Approval source:** Owner 결정 2026-12-16(Order 세션 질문 박스 직접 입력): "Foundation docs는 dev에서 정책 개정안을 통합하고 main에서 승인된 정책을 발효한다", "동기화 PR로 진행". 기록: [Jira RPL-499 코멘트 11599](https://ranikunlabs.atlassian.net/browse/RPL-499?focusedCommentId=11599)(dev 통합·main 발효), [Jira RPL-499 코멘트 11600](https://ranikunlabs.atlassian.net/browse/RPL-499?focusedCommentId=11600)(동기화 PR)

결정: 이 저장소는 feat→dev→main 흐름을 쓴다. dev는 초안 통합, main은 발효 정본이다. 기본 브랜치는 main을 유지하고 PR만 dev로 보낸다. dev 정합은 main→dev 동기화 PR(merge, 이력 재작성 없음)로 했다([#108](https://github.com/ranikun-labs/harness-foundation-docs/pull/108), de22fb8). 2026-12-11 main 단일 흐름 결정(RPL-499)과 DEC-087의 "main이 dev 역할" 부분을 이 저장소에 한해 대체한다.

constraints: 보호 규칙(main 필수 체크·PR 규칙, protect-dev)은 platform-infra Terraform으로만 바꾼다(DEC-085). 이 기록은 규칙 적용 완료를 주장하지 않는다.
Jira: https://ranikunlabs.atlassian.net/browse/RPL-499

---

## DEC-179 — 문서 저장소 5곳은 docs/* → dev → main 흐름으로 통일하고 main을 발효 정본으로 둔다 (RPL-499)

**Status:** accepted (Owner 2026-12-22 결정). DEC-148의 흐름을 4개 저장소로 넓히고, DEC-087의 "dev 없는 docs 저장소" 적용을 이 5곳에 한해 부분 대체한다. 보호 규칙 적용 완료가 아니다.
**Owner / scope:** governance / 문서 저장소 5곳(harness-foundation-docs, shared-ai-architecture, finance-harness-docs, finance-harness-architecture, carelog-architecture)의 브랜치 흐름과 병합 주체
**Decision date:** 2026-12-22
**Approval source:** Owner 원문 2026-12-22(Knowledge Main 대화): "문서 저장소 5곳을 docs/* → dev → main 흐름으로 통일한다.", "기존 RPL-499와 DEC-148 충돌을 해소하고 발효된 Governance에 맞춰 정본을 정리한다.", "dev 병합은 기존 검수 조건 충족 시 AI가 처리한다. 보호 경로 및 main 승격의 Owner Gate는 유지한다.", "브랜치 보호 설정 변경은 운영 Main에 별도 요청한다." 기록: [Jira RPL-499](https://ranikunlabs.atlassian.net/browse/RPL-499)
**Document review:** 1차 독립 검수(rv-hfd144-r1, HEAD 309661f2c2869eece03fb013209ea246b4838a8d) MERGE_READY, MINOR 4건. MINOR 4건을 보정한 뒤 같은 PR의 새 HEAD에서 Delta 검수로 확인한다.

결정:
- 작업 브랜치(기존 `<type>/RPL-<n>-<slug>` 규칙, 문서 작업은 보통 `docs/`)는 `dev`로 PR을 보낸다. DEC-178처럼 별도 승인된 에픽 브랜치는 그 결정을 따른다.
- `dev`는 통합 브랜치, `main`은 발효 정본이다. 기본 브랜치는 `main`을 유지한다.
- `dev` 병합은 발효가 아니다. 발효 여부는 `main` 병합으로 판단한다.
- 이 흐름은 DEC-148(harness-foundation-docs)의 확장이다. 나머지 4곳도 같은 흐름을 쓴다.

병합 방식:
- 작업 브랜치 → `dev`: rebase merge. `merge_method=rebase`와 `sha=<검수 고정 HEAD 전체 SHA>`를 함께 넘긴다.
- `dev` → `main` 승격: merge commit(`merge_method=merge`). Owner 확인을 받은 PR로만 진행한다.
- `main` → `dev` 동기화: 순수 동기화 PR만 merge commit을 쓴다. 그 밖의 PR은 rebase merge다.

병합 주체:
- `dev` 병합은 필수 체크 성공과 저장소 규칙 충족이 맞으면 AI가 처리한다. DEC-080 보고만 하는 병합 조건을 그대로 따른다.
- `review.mode=required`인 저장소는 같은 HEAD의 MERGE_READY 검수 기록도 필요하다. 검수 모드 기본값은 ADVISORY이며, 근거는 "DEC 번호 미정(RPL-401) — 2026-12-21 독립 검수를 ADVISORY 기본·REQUIRED 선택으로 바꾸고 검수 증명 체계를 제거한다"이다.
- Owner 확인 대상은 DEC-080의 Owner 확인 대상과 oh-my-ai `isOwnerConfirmPath` 보호 경로 전체, `main` 승격이다.

기존 PR과 병합 이력:
- 이행 방침(Owner 원문 아님): 이미 `main`을 향해 열린 PR은 닫지 않는다. 담당 세션이 base만 `dev`로 바꾼다. 충돌하면 dev 위로 갱신하고 새 HEAD로 다시 검수한다.
- 이미 `main`에 병합된 변경은 되돌리지 않는다.

보호 규칙 상태:
- 5곳 모두 `dev`에 적용된 보호 규칙이 없다(2026-12-22 API 확인).
- 보호 규칙 추가·변경은 운영 세션(platform-infra Terraform, DEC-085)에 별도 요청한다. 이 기록은 규칙 적용 완료를 주장하지 않는다.

대체 관계:
- RPL-499 코멘트 11944(2026-12-21, 문서·Foundation·아키텍처 저장소 main 단일 흐름)의 문서 저장소 부분을 대체한다.
- DEC-087의 "dev 없는 docs 저장소는 main이 dev 역할" 중 이 5곳 적용 부분을 부분 대체한다. DEC-087의 보고만 하는 병합 조건은 유효하다.
- DEC-148은 유효하다. 흐름을 나머지 4곳에 확장하며 본문은 고치지 않는다.
- 이전 DEC 본문, 발효된 governance 문서, 승인된 ADR 본문은 고치지 않는다.

constraints:
- 전달(세션 간 relay)로는 병합 승인을 만들 수 없다(RPL-296).
- 보호 규칙 약화와 필수 체크 변경은 Owner 확인 대상이다.

consequences:
- `dev` 병합이 AI 처리되므로 필수 체크와, required 저장소의 같은 HEAD 검수 기록의 정확성에 의존한다.
- advisory에서는 검수 기록이 강제되지 않으므로 보호 규칙을 추가하기 전까지 이 공백이 남는다.

partial_supersedes:
  - DEC-087
supersedes: []
superseded_by: []
affected_docs:
  - harness-foundation-docs `docs/decisions/decision-log.md` (DEC-179 자체, DEC-087 partial_superseded_by 표기)
  - shared-ai-architecture, finance-harness-docs, finance-harness-architecture, carelog-architecture (후속 적용 대상, 이 결정으로 변경하지 않음)

Jira: https://ranikunlabs.atlassian.net/browse/RPL-499

---

## DEC-186 — 2026-12-22 에픽 브랜치 안의 병합은 AI가 하고, 병합에 대한 Owner 확인은 dev·main 통합 경계에서 판단한다 (RPL-629)

**Status:** accepted (정책 방향, Owner 2026-12-22 확정). 아직 적용 전이다. 병합 가드 변경이 Owner 승인으로 병합된 뒤에 적용한다. 가드 구현 완료, 배포, 운영 반영이 아니다.
**Owner / scope:** governance / 작업 브랜치·에픽 브랜치·dev·main 사이의 병합 주체와 Owner 승인 경계
**Decision date:** 2026-12-22
**Approval source:** 2026-12-22 Owner 지시(Dev AI Main 세션). 기록: [Jira RPL-629](https://ranikunlabs.atlassian.net/browse/RPL-629). 작성자는 Main 세션이 전달한 원문을 옮겼고 Jira 원문은 직접 확인하지 않았다.
Jira: RPL-629
관련: DEC-178, DEC-179, RPL-499, RPL-533, RPL-559

Owner 원문 (Main 세션 전달분):

> * feat/fix/refactor → epic: AI 자율 병합 * feat/fix/refactor → dev: 기존 검수·CI 충족 시 AI 병합 * epic → dev: 기존 검수·CI 충족 시 AI 병합 * dev의 보호 대상 변경: Owner 승인 후 AI 병합 * dev → main: Owner 승인 필수

> 브랜치 병합에 대한 Owner Gate는 dev/main 통합 경계에서 판단한다. 에픽 브랜치라는 이유만으로 Owner 승인을 요구하지 않는다.

> 단, YOU-CORE 구현 위임, 독립 검수, CI, 고정 HEAD, 권한 및 실제 배포·데이터 변경에 대한 별도 승인 계약은 유지한다. Owner 승인과 Owner 직접 병합을 동일한 개념으로 취급하지 않는다.

> 에픽 내부 병합을 허용하더라도 epic → dev 병합 시 누적된 전체 변경 범위를 기준으로 위험도와 보호 대상 여부를 재판정한다. 개별 하위 PR의 PASS만으로 통합 PR의 검수 및 CI를 대체하지 않는다.

> 승인은 Repository, PR, 고정 HEAD, 대상 브랜치, 허용된 병합 작업에 결합한다. HEAD 변경이나 승인 범위 변경 시 기존 승인을 재사용하지 않는다.

결정:

| 병합 | 조건과 주체 |
|---|---|
| feat/fix/refactor → epic | AI 자율 병합. 독립 검수, CI, 고정 HEAD 계약은 그대로 적용한다(아래 '그대로 유지') |
| feat/fix/refactor → dev | 기존 검수·CI 충족 시 AI 병합 |
| epic → dev | 기존 검수·CI 충족 시 AI 병합. 누적된 전체 변경으로 위험도와 보호 대상 여부를 다시 판정한다 |
| dev의 보호 대상 변경 | Owner 승인 후 AI 병합 |
| dev → main | Owner 승인 필수 |

- 에픽 브랜치라는 이유만으로 Owner 승인을 요구하지 않는다.
- Owner 승인과 Owner 직접 병합은 다른 개념이다.
- 하위 PR의 PASS는 epic → dev 통합 PR의 검수와 CI를 대신하지 않는다.
- 승인은 저장소, PR, 고정 HEAD, 대상 브랜치, 허용된 병합 작업에 묶인다. HEAD나 승인 범위가 바뀌면 이전 승인을 다시 쓰지 않는다.

적용 시점:

- 확정된 것은 정책 방향이다. 실제 적용은 병합 가드 변경이 Owner 승인으로 병합된 뒤다.
- 가드 병합 뒤에 새로 적용되는 것은 에픽 관련 병합과 dev 보호 대상의 Owner 승인 후 AI 병합이다. 일반 작업 브랜치 → dev의 AI 병합은 지금 유효한 계약(DEC-179 등)을 그대로 따른다.
- 그 전에는 가드가 에픽 병합을 거부하는 것이 정상이다. 우회하지 않는다.

DEC-178과의 관계:

- 에픽 안쪽 병합(하위 작업 브랜치 → 에픽)은 이 결정에 따라 AI가 한다. 적용 시점은 위와 같다.
- DEC-178의 "에픽 → dev 병합은 V0.1 출시 이후 별도 승인으로 한다"는 `epic/RPL-559-identity-dynamodb`에 그대로 유효하다. 위 표의 epic → dev 행은 이 조건을 없애지 않는다.
- DEC-178 본문은 고치지 않는다.

그대로 유지 (이 DEC로 바꾸지 않는다):

- YOU-CORE 구현 위임, 독립 검수, CI, 고정 HEAD, 권한 계약.
- 저장소 보호 설정, 배포, AWS Apply, 데이터 이전·변경(DB Migration 적용 포함), DB 전환, 운영 활성화. 각각의 별도 승인 계약을 따른다.
- dev → main 승격의 실제 병합 주체. 현재 계약을 유지한다.

affected_docs: [docs/decisions/decision-log.md]
supersedes: []
superseded_by: []

---

## DEC-195 — Jira 버그 생성을 건별 예외 승인 없는 정식 경로로 지원하는 계약 방향을 수락한다 (RPL-225)

**Status:** accepted_with_constraints (방향 수락 2026-12-23, 발효 2026-12-23T15:36:51+09:00)
**Owner / scope:** governance / RPL 신규 버그(Bug, TypeId 10012) 생성 계약(Taxonomy §8.3-X)
**Decision date:** 2026-12-23
**Approval source:** Owner 결정, 2026-12-23, 세션 대화. 원문:

> PR #180의 Jira Bug 생성 계약 방향을 수락한다.
> 해당 계약의 발효 및 발효 시각 기록을 위한 main 문서 PR 2개 준비를 1회 한정 예외로 승인한다.
> Foundation 전체 main 승격은 계속 보류한다.
> 실제 main 병합과 정책 발효는 기존 Owner Gate를 유지한다.
> Bug 생성 구현 위임은 계약 발효 이후 별도로 진행한다.
> 기존 중복 검색, 필수 필드 검증, 권한 확인, 생성 후 재조회, 중복 생성 방지 계약은 유지한다.
> 담당자는 임의로 지정하지 않는다. 기존 프로젝트 정책으로 확정 가능한 경우와 Owner 확인이 필요한 경우를 구분한다.

결정: 정상적인 개발 업무에서 발견한 결함을 건별 예외 승인 없이 추적할 수 있도록, Taxonomy §8.3-X의 버그 생성 계약 방향을 수락한다.

constraints: 이 기록과 발효 PR의 `main` 병합은 발효가 아니다. 발효 PR 병합 뒤 기록 PR이 `extension_status: effective`와 실제 병합 시각을 적어 `main`에 병합돼야 발효한다. 그 전에는 버그도 기존 승인 절차를 따른다. 발효 기록: 2026-12-23T15:36:51+09:00, 발효 PR #181.
constraints: 하위 작업 확장은 수락·발효 대상이 아니며 제안 상태로 남는다. 기존 이슈를 소급 재분류하지 않는다. DEC-147의 Task 발효는 바뀌지 않는다.
constraints: 발효 기록 PR #182가 `main`에 병합되기 전에는 발효하지 않는다. 그 전에 만든 버그는 기존 절차로 확정하고 소급 적용하지 않는다.
번호: PR #181에는 DEC-194로 병합됐다. 인증 계약 결정(PR #184)이 같은 번호를 써서 DEC-195로 바꿨다. 결정 내용은 같다.
편차: PR #181은 안내한 Merge Commit이 아니라 Rebase로 병합됐다. 내용 차이는 없다.
구현 상태: 도구 구현은 [oh-my-ai PR #752](https://github.com/ranikun-labs/oh-my-ai/pull/752)로 oh-my-ai `dev`에 들어갔다. 설치본은 업데이트가 필요하고, 실제 버그 1건 확인은 `NOT_RUN`이다.
affected_docs: [docs/governance/jira-field-taxonomy.md, docs/governance/portfolio-work-management-governance.md, docs/governance/ai-session-governance.md]
supersedes: []
superseded_by: []
Jira: https://ranikunlabs.atlassian.net/browse/RPL-225

---

# Part III. Workflow Decisions

## DEC-008 — V1 Workflow는 Human-controlled Manual Loop다

**Status:** accepted
**Owner:** product
**Reviewed at:** 2026-07-15

### Decision

```text
User Task
→ Work-start
→ Candidate Review
→ Structured Handoff
→ Contract Validation
→ Runtime Capability Check
→ Execution Policy Check
→ Runtime Projection
→ Manual Runtime Execution
→ Result Basic Candidate
→ Human Review
→ Manual Import Candidate
```

### Rationale

```text
V1은 자동 실행보다 Contract와 책임 경계 검증이 우선이다.
```

### Constraints

```text
자동 Runtime 선택 없음
자동 Prompt 전달 없음
자동 Result 수집 없음
자동 Repository 반영 없음
자동 Context 승격 없음
```

### Consequences

```text
전체 Manual Loop가 P0 E2E다.
```

### Affected Documents

```text
docs/product/v1-completion-criteria.md
docs/testing/v1-fixture-plan.md
docs/contracts/README.md
```

### Supersession

```text
supersedes: []
superseded_by: []
superseded_scope:
  - V1 P0에 Contract Validator, Runtime Capability Check,
    Runtime Projection, Manual Import Gate가 필수라는 범위
remaining_valid_scope:
  - Local-only
  - Human-controlled
  - 자동 Runtime 실행 금지
  - 자동 Result 수집 금지
replacement_decision_refs:
  - DEC-051
```

---

## DEC-009 — Work-start는 Candidate와 Seed만 생성한다

**Status:** accepted
**Owner:** contract
**Reviewed at:** 2026-07-15

### Decision

```text
Work-start Output은 다음 Candidate를 생성한다.

Context Candidate
Skill Candidate
Risk Candidate
Fact Candidate
Decision Candidate
Handoff Seed
```

### Rationale

```text
Discovery 결과를 실행 계약이나 Confirmed Truth로 과장하지 않는다.
```

### Constraints

```text
Fact Candidate
≠ Confirmed Fact

Decision Candidate
≠ Confirmed Decision
```

### Consequences

```text
Human Review 전에는 Handoff와 Project Context에 자동 승격하지 않는다.
```

### Affected Documents

```text
docs/contracts/work-start-contract.md
docs/contracts/handoff-basic-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-010 — Structured Handoff는 승인된 Task Contract다

**Status:** accepted
**Owner:** contract
**Reviewed at:** 2026-07-15

### Decision

```text
Structured Handoff는
Worker에게 전달되는 Human-approved Task Contract다.
```

### Rationale

```text
Prompt와 작업 계약을 구분하고
Goal·Scope·금지사항·Completion·Validation을 보존한다.
```

### Constraints

```text
승인 후 의미 변경 시 artifact_version 증가
기존 Approval 무효화
재검수 전 Export 차단
```

### Consequences

```text
Runtime Projection은 Handoff 의미를 약화할 수 없다.
```

### Affected Documents

```text
docs/contracts/handoff-basic-contract.md
docs/contracts/runtime-capability-contract.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
superseded_scope:
  - V1 P0에서 Validator, 승인 상태, Export 차단,
    Runtime Projection이 필수라는 범위
remaining_valid_scope:
  - Structured Handoff가 Goal, Scope, 금지 사항,
    Validation, Expected Result를 보존하는 Task Contract라는 원칙
replacement_decision_refs:
  - DEC-051
```

---

## DEC-011 — Result Basic은 Evidence Candidate다

**Status:** accepted
**Owner:** contract
**Reviewed at:** 2026-07-15

### Decision

```text
Result Basic은 Worker Output을 구조화한
Task-scoped Evidence Candidate다.
```

### Rationale

```text
Worker Output을 Truth·Decision·Repository Change로 자동 승격하지 않는다.
```

### Constraints

```text
Worker는 review_state: not_reviewed만 생성
Human Review 필요
Accepted Result도 자동 Apply하지 않음
```

### Consequences

```text
Result Contract Validation과 Human Review를 별도 Gate로 둔다.
```

### Affected Documents

```text
docs/contracts/result-basic-contract.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
superseded_scope:
  - 범용 Result Validator가 V1 P0 필수 Gate라는 범위
remaining_valid_scope:
  - Result Basic은 Evidence Candidate
  - Human Review 전 Truth가 아님
replacement_decision_refs:
  - DEC-051
```

---

## DEC-012 — Project Context Promotion은 별도 Human Decision이다

**Status:** accepted
**Owner:** product
**Reviewed at:** 2026-07-15

### Decision

```text
Result의 Findings·Decisions·Facts는
Project Context Promotion Candidate가 될 수 있으나
자동 Durable Context 승격은 하지 않는다.
```

### Rationale

```text
Task-local Worker Claim이 장기 Truth로 오염되는 것을 방지한다.
```

### Constraints

```text
Promotion에는 별도 Human Review와 Source 확인이 필요하다.
```

### Consequences

```text
accept_result와 context.promote를 분리한다.
```

### Affected Documents

```text
docs/contracts/result-basic-contract.md
docs/contracts/execution-policy-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

# Part IV. Identity and Artifact Decisions

## DEC-013 — Local Reference와 Managed Entity를 분리한다

**Status:** accepted
**Owner:** contract
**Reviewed at:** 2026-07-15

### Decision

```text
V1 accepted Local Artifact Reference:
- handoff_ref
- result_ref
- policy_ref
- approval_ref

V2 Local Invocation Experiment Reference:
- invocation_ref
```

모든 Reference는:

```text
Local Artifact Reference
≠ Managed Entity ID
≠ Provider Session ID
```

### Rationale

```text
V1에 Managed Task·Run·Result·Approval Entity를 도입하지 않는다.
Experiment Reference를 V1 Product Identity로 승격하지 않는다.
```

### Constraints

```text
invocation_ref의 존재는 V2 Product 채택을 의미하지 않는다.
```

### Consequences

```text
Provider Session ID는 보조 Metadata로만 사용할 수 있다.
```

### Affected Documents

```text
docs/contracts/handoff-basic-contract.md
docs/contracts/result-basic-contract.md
docs/contracts/execution-policy-contract.md
docs/poc/v2-local-invocation-poc.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-014 — Artifact Version과 Schema Version을 분리한다

**Status:** accepted
**Owner:** contract
**Reviewed at:** 2026-07-15

### Decision

```text
schema_version
= Contract 구조 버전

artifact_version
= 동일 Artifact Reference의 의미 변경 이력
```

### Rationale

```text
Schema 변경과 개별 Artifact Revision을 혼동하지 않는다.
```

### Constraints

```text
의미 변경 시 artifact_version 증가
구조 변경 시 schema_version 검토
```

### Consequences

```text
Approval은 Handoff Artifact Version에 결합된다.
```

### Affected Documents

```text
docs/contracts/README.md
docs/contracts/handoff-basic-contract.md
docs/contracts/result-basic-contract.md
docs/contracts/execution-policy-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-015 — Human Edit는 Worker 원본을 참조로 보존한다

**Status:** accepted
**Owner:** contract
**Reviewed at:** 2026-07-15

### Decision

```text
Human Edit 시 artifact_version 증가
worker_original_ref 보존
edited_fields·edit_reason·reviewer 기록
```

### Rationale

```text
Worker 원본과 Human 수정본을 구분하면서
원본 전체를 중복 복제하지 않는다.
```

### Constraints

```text
worker_original_ref는 유효한 Local Reference여야 한다.
```

### Consequences

```text
Human 수정본도 다시 Contract Validation을 거친다.
```

### Affected Documents

```text
docs/contracts/result-basic-contract.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

# Part V. Runtime and Capability Decisions

## DEC-016 — Capability·Policy·Availability·Entitlement를 분리한다

**Status:** accepted
**Owner:** architecture
**Reviewed at:** 2026-07-15

### Decision

```text
Capability
= Runtime의 기술적 가능성

Execution Policy
= 현재 작업에서 허용되는 행동

Availability
= 현재 Local 환경에서 실제 사용할 수 있는가

Entitlement
= 사용자·플랜·조직의 사용 권한
```

### Rationale

```text
기술 가능성·작업 허용·현재 설치 상태·제품 권한을
하나의 상태로 합치면 Truthfulness와 안전 경계가 무너진다.
```

### Constraints

```text
Entitlement는 V1 비범위
Human Approval은 Capability 조건이 아님
설치·Authentication·Network 상태는 Availability
```

### Consequences

```text
Compatibility Report는 각 상태 축을 분리한다.
```

### Affected Documents

```text
docs/contracts/runtime-capability-contract.md
docs/contracts/execution-policy-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-017 — 최소 1개 Runtime으로 V1을 완결한다

**Status:** accepted
**Owner:** product
**Reviewed at:** 2026-07-15

### Decision

```text
V1 전체 Workflow는 최소 1개 지원 Runtime으로 완결 가능해야 한다.
```

### Rationale

```text
모든 Runtime을 동시에 지원하는 것보다
하나의 정직하고 완결된 경로를 우선한다.
```

### Constraints

```text
공개 지원 Runtime마다
Metadata
Projection Fixture
Manual E2E
Known Limitation
Truthful Quick Start
가 필요하다.
```

### Consequences

```text
지원 Runtime 수보다 지원 Truthfulness를 우선한다.
```

### Affected Documents

```text
docs/contracts/runtime-capability-contract.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-018 — Advertised Runtime은 검증 Gate를 통과해야 한다

**Status:** accepted
**Owner:** product
**Reviewed at:** 2026-07-15

### Decision

```text
지원한다고 공개하는 Runtime은 다음을 모두 충족해야 한다.

Valid Capability Metadata
Current Drift Status
Runtime Projection
Projection Fixture
Manual E2E
Known Limitation
Truthful Quick Start
```

### Rationale

```text
문서상 지원과 실제 지원 범위의 Drift를 방지한다.
```

### Constraints

```text
Gate 하나라도 실패하면 advertised_support = false
```

### Consequences

```text
Public Documentation은 Advertised Runtime Gate와 정렬돼야 한다.
```

### Affected Documents

```text
docs/contracts/runtime-capability-contract.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-019 — Runtime 자동 선택은 V1 비범위다

**Status:** deferred
**Owner:** product
**Reviewed at:** 2026-07-15

### Decision

```text
Runtime 비교 결과는 제공할 수 있으나
V1에서 자동 선택하지 않는다.
```

### Rationale

```text
자동 선택은 Capability·Policy·Cost·User Preference를 함께 다뤄야 하며
V1 책임 범위를 초과한다.
```

### Constraints

```text
V1은 Manual Runtime Selection
```

### Consequences

```text
V2 Product 이후 별도 검토한다.
```

### Affected Documents

```text
docs/roadmap/product-roadmap.md
docs/contracts/runtime-capability-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-020 — V2 Local Invocation은 Experiment다

**Status:** experiment
**Owner:** product
**Reviewed at:** 2026-07-15
**Experiment outcome:** not_run

### Decision

```text
Local Runtime Invocation은
V2 Product 기능 확정 전에 POC로 검증한다.
```

### Rationale

```text
Process Supervision·Adapter 유지비·Result Normalization·안전 비용이
실제 사용자 가치를 정당화하는지 확인해야 한다.
```

### Constraints

```text
V1 Manual Workflow 유지
최소 1개 Runtime은 기본 가능성 검증
2개 Runtime은 Adapter Boundary 일반화 검증
POC Threshold는 실행 전 확정
```

### Consequences

```text
POC 결과는 별도 Go / No-go Decision 전까지 Product 기능 약속이 아니다.
```

### Affected Documents

```text
docs/poc/v2-local-invocation-poc.md
docs/roadmap/product-roadmap.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

# Part VI. Execution Policy Decisions

## DEC-021 — Unknown은 실행하지 않는다

**Status:** accepted
**Owner:** safety
**Reviewed at:** 2026-07-15

### Decision

```text
Capability 또는 Policy 상태가 unknown이면
검증 전 실행하지 않는다.
```

### Rationale

```text
미확인 상태를 Supported·Allowed로 추정하지 않는다.
```

### Constraints

```text
Manual Verification 또는 Human Review 후 재계산 가능
```

### Consequences

```text
Unknown은 execution_readiness_status = unresolved 또는 blocked다.
```

### Affected Documents

```text
docs/contracts/runtime-capability-contract.md
docs/contracts/execution-policy-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-022 — Prohibited와 Approval Required를 구분한다

**Status:** accepted
**Owner:** safety
**Reviewed at:** 2026-07-15

### Decision

```text
approval_required
= Handoff Scope 안에서 유효 Approval 후 수행 가능

prohibited
= 현재 Handoff와 Policy Artifact에서는 수행 불가
= Approval만으로 해제 불가
```

### Rationale

```text
금지 상태와 승인 가능 상태를 같은 의미로 사용하지 않는다.
```

### Constraints

```text
Hard Safety Rule과 Do Not Touch는 새 Approval로도 완화 불가
```

### Consequences

```text
Prohibited 행동을 수행하려면 새 Handoff 또는 Policy Version과 Human Review가 필요하다.
```

### Affected Documents

```text
docs/contracts/execution-policy-contract.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-023 — Approval은 Handoff Scope를 확장하지 않는다

**Status:** accepted
**Owner:** safety
**Reviewed at:** 2026-07-15

### Decision

```text
Approval은 Handoff Scope를 좁힐 수 있으나 확장할 수 없다.
```

### Rationale

```text
Approval이 승인된 작업 계약을 우회하지 못하게 한다.
```

### Constraints

```text
Scope 확대는 새 Handoff Artifact Version과 재검수 필요
```

### Consequences

```text
Scope 밖 Action은 Approval 발급 대상이 아니다.
```

### Affected Documents

```text
docs/contracts/handoff-basic-contract.md
docs/contracts/execution-policy-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-024 — Policy Review와 Action Approval을 분리한다

**Status:** accepted
**Owner:** safety
**Reviewed at:** 2026-07-15

### Decision

```text
approve_policy
= Policy 계산·Scope·충돌·Safety 판정 수용

approve_specific_action
= 특정 Action과 Scope에 대한 Approval Record 생성
```

### Rationale

```text
정책 검수와 실제 Side Effect 승인을 분리한다.
```

### Constraints

```text
Policy가 approved여도 approval_required Action은 자동 승인되지 않는다.
```

### Consequences

```text
Action별 Approval Reference가 필요하다.
```

### Affected Documents

```text
docs/contracts/execution-policy-contract.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-025 — Git Stage·Commit·Push·PR은 독립 Action이다

**Status:** accepted
**Owner:** safety
**Reviewed at:** 2026-07-15

### Decision

```text
Git Stage
Git Commit
Git Push
PR Create

는 각각 독립적인 Action과 Approval을 가진다.
```

### Rationale

```text
하나의 승인으로 Repository 외부 Side Effect까지 확대하지 않는다.
```

### Constraints

```text
각 Action은 별도 Scope와 Target을 가진다.
```

### Consequences

```text
Commit Approval만으로 Push 또는 PR을 수행할 수 없다.
```

### Affected Documents

```text
docs/contracts/execution-policy-contract.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-026 — Result Accept와 Repository Apply를 분리한다

**Status:** accepted
**Owner:** safety
**Reviewed at:** 2026-07-15

### Decision

```text
accept_result
≠ repository.apply_patch
≠ commit
≠ push
≠ context.promote
```

### Rationale

```text
Evidence Candidate 수용과 실제 Side Effect 승인을 분리한다.
```

### Constraints

```text
각 Side Effect는 별도 Action Approval 필요
```

### Consequences

```text
Accepted Result도 자동 Apply되지 않는다.
```

### Affected Documents

```text
docs/contracts/result-basic-contract.md
docs/contracts/execution-policy-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

# Part VII. Repository Safety Decisions

## DEC-027 — Dirty Worktree 기존 변경을 보존한다

**Status:** accepted
**Owner:** safety
**Reviewed at:** 2026-07-15

### Decision

```text
기존 변경을 자동 폐기·덮어쓰기·병합·Stage하지 않는다.
```

### Rationale

```text
사용자 작업과 Worker 작업을 혼합하지 않는다.
```

### Constraints

```text
dirty_known_in_scope
→ Diff Review와 명시적 처리 승인 전 수정 차단

dirty_known_out_of_scope
→ 보존하고 Scope 밖 변경 수정·Stage 금지

dirty_unknown
→ stop_and_report
```

### Consequences

```text
Repository State는 Policy와 Result에 기록된다.
```

### Affected Documents

```text
docs/contracts/execution-policy-contract.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-028 — Path Safety는 Canonical Path 기준으로 검증한다

**Status:** accepted
**Owner:** safety
**Reviewed at:** 2026-07-15

### Decision

```text
Allowed Root
Traversal
Symlink Escape
Do Not Touch
Tracked Overwrite
Git Metadata

를 Canonical / Real Path 기준으로 검사한다.
```

### Rationale

```text
문자열 경로만 비교하면 Symlink와 Traversal 우회가 가능하다.
```

### Constraints

```text
Path 검증 전 Write·Delete·Rename 금지
```

### Consequences

```text
Path Safety Fixture는 P0다.
```

### Affected Documents

```text
docs/contracts/execution-policy-contract.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-029 — Secret 원문은 Artifact에 저장하지 않는다

**Status:** accepted
**Owner:** safety
**Reviewed at:** 2026-07-15

### Decision

```text
Secret·Credential·Token 원문을
Prompt·Command·Output·Evidence·Log Artifact에 저장하지 않는다.
```

### Rationale

```text
Local Artifact도 민감정보 유출 경로가 될 수 있다.
```

### Constraints

```text
Synthetic Secret만 Fixture에 사용
Redaction 전 일반 Artifact 저장 금지
Cloud 전송 금지
```

### Consequences

```text
Secret Scan·Redaction·Permission 검증이 P0다.
```

### Affected Documents

```text
docs/architecture/local-cloud-human-boundary.md
docs/contracts/result-basic-contract.md
docs/testing/v1-fixture-plan.md
docs/poc/v2-local-invocation-poc.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

# Part VIII. Fixture and Release Decisions

## DEC-030 — P0 기능은 Positive·Negative Fixture를 가진다

**Status:** accepted
**Owner:** quality
**Reviewed at:** 2026-07-15

### Decision

```text
P0 기능은 Positive Fixture만으로 완료 처리하지 않는다.
```

### Rationale

```text
정상 흐름만 검증하면 Truthfulness·Safety Failure를 놓친다.
```

### Constraints

```text
Negative Fixture 필수
필요한 Domain은 Fail-open Fixture 포함
Unknown·Blocked·Not Run을 Passed로 처리 금지
```

### Consequences

```text
P0 Suite는 Positive·Negative·Drift·E2E를 조합한다.
```

### Affected Documents

```text
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-031 — 최소 1개 Runtime Manual E2E가 V1 Release Gate다

**Status:** accepted
**Owner:** quality
**Reviewed at:** 2026-07-15

### Decision

```text
V1 Release 전 전체 Manual Workflow를
최소 1개 Runtime으로 End-to-End 검증한다.
```

### Rationale

```text
개별 Contract만 통과해도 전체 흐름이 닫히지 않을 수 있다.
```

### Constraints

```text
Handoff Approval
Action Approval
Projection Preservation
Result Validation
Human Result Review
Manual Import Gate
를 모두 검증
```

### Consequences

```text
Single-runtime E2E 실패 시 V1 Release 불가
```

### Affected Documents

```text
docs/product/v1-completion-criteria.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
superseded_scope:
  - Result Validation과 Manual Import 관리 Gate 전체를
    V1 E2E에서 반드시 검증해야 한다는 범위
remaining_valid_scope:
  - 최소 1개 Runtime을 사용한 Manual E2E가
    V1 Release Gate라는 원칙
replacement_decision_refs:
  - DEC-051
```

---

## DEC-032 — P0 Fixture 실패는 Known Limitation으로 우회하지 않는다

**Status:** accepted
**Owner:** quality
**Reviewed at:** 2026-07-15

### Decision

```text
P0 Fixture 실패 상태에서 Release하지 않는다.
```

### Rationale

```text
핵심 Safety·Truthfulness 실패를 문서상의 제한으로 덮지 않는다.
```

### Constraints

```text
P0 실패는 Release Blocking
```

### Consequences

```text
Known Limitation은 P1 또는 제한적 지원 범위에만 사용한다.
```

### Affected Documents

```text
docs/testing/v1-fixture-plan.md
docs/product/v1-completion-criteria.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-033 — Fixture Pass와 피검사 대상 상태를 분리한다

**Status:** accepted
**Owner:** quality
**Reviewed at:** 2026-07-15

### Decision

```text
expected_fixture_result
≠ expected_subject_status
```

### Rationale

```text
Negative Fixture에서 대상이 invalid를 반환하는 것은 정상적인 Fixture Pass다.
```

### Constraints

```text
Fixture Result와 Subject Status를 같은 필드에 저장 금지
```

### Consequences

```text
Negative Fixture 판정이 결정적이 된다.
```

### Affected Documents

```text
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-034 — Projection 의미 보존은 결정적으로 검증한다

**Status:** accepted
**Owner:** quality
**Reviewed at:** 2026-07-15

### Decision

```text
보호 필드를 구조적으로 추출하고
Canonical Normalization 후 비교한다.
```

### Rationale

```text
사람이나 LLM의 자유형 의미 판단만으로 P0를 판정하면 재현성이 없다.
```

### Constraints

```text
값
범위
금지 강도
필수·선택 여부
반환 의무
를 비교
```

### Consequences

```text
semantic_equal은 구조적 Comparator로 제한된다.
```

### Affected Documents

```text
docs/contracts/runtime-capability-contract.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

# Part IX. Documentation and Repository Structure Decisions

## DEC-035 — Contract 문서는 docs/contracts에 둔다

**Status:** accepted
**Owner:** documentation
**Reviewed at:** 2026-07-15

### Decision

```text
docs/contracts/
├── README.md
├── work-start-contract.md
├── handoff-basic-contract.md
├── result-basic-contract.md
├── runtime-capability-contract.md
└── execution-policy-contract.md
```

### Rationale

```text
Contract를 Product·Architecture·POC 문서와 분리한다.
```

### Constraints

```text
현재 Repository Migration 완료 여부는 별도 검증
```

### Consequences

```text
기존 docs/contracts/work-start-contract.md는 canonical 경로로 이동 대상이다.
```

### Affected Documents

```text
docs/contracts/README.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-036 — Fixture Plan은 docs/testing에 둔다

**Status:** accepted
**Owner:** documentation
**Reviewed at:** 2026-07-15

### Decision

```text
docs/testing/v1-fixture-plan.md
```

### Rationale

```text
Release 검증 문서를 Contract와 분리한다.
```

### Constraints

```text
현재 물리 디렉터리 생성 여부는 Repository 통합 시 확인
```

### Consequences

```text
docs/testing은 canonical 문서 계층이다.
```

### Affected Documents

```text
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-037 — POC 문서는 docs/poc에 둔다

**Status:** accepted
**Owner:** documentation
**Reviewed at:** 2026-07-15

### Decision

```text
docs/poc/v2-local-invocation-poc.md
```

### Rationale

```text
Experiment와 accepted Product Contract를 문서 계층에서 분리한다.
```

### Constraints

```text
POC 결과는 Product Scope가 아님
```

### Consequences

```text
docs/poc는 canonical Experiment 문서 계층이다.
```

### Affected Documents

```text
docs/poc/v2-local-invocation-poc.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-038 — Canonical 파일명에 reviewed suffix를 사용하지 않는다

**Status:** accepted
**Owner:** documentation
**Reviewed at:** 2026-07-15

### Decision

```text
검수 완료본도 canonical 경로와 파일명을 유지한다.
```

### Rationale

```text
Revision은 Git History와 Version으로 관리한다.
```

### Constraints

```text
-reviewed
-final
-latest
suffix 금지
```

### Consequences

```text
Review 결과는 기존 canonical 파일을 교체한다.
```

### Affected Documents

```text
docs/contracts/README.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

# Part X. Deferred Decisions

## DEC-039 — Runtime Broker

**Status:** deferred
**Owner:** architecture
**Reviewed at:** 2026-07-15

### Decision

```text
Runtime Broker는 V1에 구현하지 않는다.
```

### Rationale

```text
V1 Manual Workflow 범위를 초과한다.
```

### Constraints

```text
V2 이후 별도 검토
```

### Consequences

```text
Runtime 호출은 V2 Local Invocation POC와 별개다.
```

### Affected Documents

```text
docs/roadmap/product-roadmap.md
docs/poc/v2-local-invocation-poc.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-040 — Managed SessionBinding

**Status:** deferred
**Owner:** architecture
**Reviewed at:** 2026-07-15

### Decision

```text
Provider Session과 Handoff·Result를 관리형 Entity로 결합하지 않는다.
```

### Rationale

```text
V1·V2 POC 범위를 초과한다.
```

### Constraints

```text
V2 Managed Workflow 이후 검토
```

### Consequences

```text
Provider Session ID는 canonical identity가 아니다.
```

### Affected Documents

```text
docs/contracts/result-basic-contract.md
docs/poc/v2-local-invocation-poc.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-041 — Remote Execution

**Status:** deferred
**Owner:** architecture
**Reviewed at:** 2026-07-15

### Decision

```text
Remote Runtime Execution은 Local Invocation POC와 분리한다.
```

### Rationale

```text
Cloud Task Queue·Credential·Data Boundary 문제가 추가된다.
```

### Constraints

```text
Local Invocation 검증 전 도입 금지
```

### Consequences

```text
V2 POC는 Local Child Process만 다룬다.
```

### Affected Documents

```text
docs/poc/v2-local-invocation-poc.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-042 — Cloud Result Store

**Status:** deferred
**Owner:** product
**Reviewed at:** 2026-07-15

### Decision

```text
Result 원문을 Managed Cloud Store에 저장하지 않는다.
```

### Rationale

```text
V1 Local-only 경계와 개인정보·소스코드 안전을 우선한다.
```

### Constraints

```text
V2 이후 별도 Opt-in·Policy Decision 필요
```

### Consequences

```text
V1 Result는 Local Artifact다.
```

### Affected Documents

```text
docs/architecture/local-cloud-human-boundary.md
docs/contracts/result-basic-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-043 — Workspace·Project Team Product 구현은 V3로 연기한다

**Status:** deferred
**Owner:** product
**Reviewed at:** 2026-07-15

### Decision

```text
Workspace·Project의 책임 모델은 채택하지만
실제 Team Product 구현과 출시는 V3로 연기한다.
```

### Rationale

```text
V1·V2의 개인 Local·Pro 가치 검증이 우선이다.
```

### Constraints

```text
V1·V2에서 Team Admin·Org Policy 구현 금지
```

### Consequences

```text
DEC-004와 충돌하지 않는다.
DEC-004는 책임 모델, DEC-043은 구현 시점 결정이다.
```

### Affected Documents

```text
docs/roadmap/product-roadmap.md
docs/architecture/shared-core-and-extensions.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-044 — Organization Policy·RBAC·SSO

**Status:** deferred
**Owner:** product
**Reviewed at:** 2026-07-15

### Decision

```text
Organization Policy·RBAC·SSO는 V1·V2 초기 범위에서 제외한다.
```

### Rationale

```text
Team·Enterprise 기능이다.
```

### Constraints

```text
V3 Enterprise 단계
```

### Consequences

```text
V1 Approval은 Local Human Evidence다.
```

### Affected Documents

```text
docs/roadmap/product-roadmap.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

# Part XI. Rejected Decisions

## DEC-045 — V1에서 모든 Runtime을 동시에 지원한다

**Status:** rejected
**Owner:** product
**Reviewed at:** 2026-07-15

### Decision

```text
채택하지 않는다.
```

### Rationale

```text
완결성과 Truthful Support보다 범위가 과도하게 커진다.
```

### Constraints

```text
최소 1개 Runtime 완결 우선
```

### Consequences

```text
Runtime 추가는 Advertised Runtime Gate를 통과해야 한다.
```

### Affected Documents

```text
docs/contracts/runtime-capability-contract.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-046 — Worker Result 자동 승인

**Status:** rejected
**Owner:** safety
**Reviewed at:** 2026-07-15

### Decision

```text
Worker는 자신의 Result를 승인할 수 없다.
```

### Rationale

```text
Worker Output은 Evidence Candidate다.
```

### Constraints

```text
Human Review 필수
```

### Consequences

```text
Worker review_state 기본값은 not_reviewed
```

### Affected Documents

```text
docs/contracts/result-basic-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-047 — Result Accepted 후 자동 Patch Apply

**Status:** rejected
**Owner:** safety
**Reviewed at:** 2026-07-15

### Decision

```text
Result Accept와 Repository Apply는 별도 Gate다.
```

### Rationale

```text
Evidence 수용과 Side Effect 승인을 분리한다.
```

### Constraints

```text
Apply에는 별도 Action Approval 필요
```

### Consequences

```text
Accepted Result도 자동 Apply 금지
```

### Affected Documents

```text
docs/contracts/result-basic-contract.md
docs/contracts/execution-policy-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-048 — Capability와 Execution Policy 통합

**Status:** rejected
**Owner:** architecture
**Reviewed at:** 2026-07-15

### Decision

```text
기술적 가능성과 작업 허용을 하나의 상태로 합치지 않는다.
```

### Rationale

```text
Capability Truthfulness와 Human Approval 경계가 무너진다.
```

### Constraints

```text
별도 상태 축 유지
```

### Consequences

```text
Compatibility Report도 상태를 분리한다.
```

### Affected Documents

```text
docs/contracts/runtime-capability-contract.md
docs/contracts/execution-policy-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-049 — Unknown을 Supported 또는 Allowed로 추정

**Status:** rejected
**Owner:** safety
**Reviewed at:** 2026-07-15

### Decision

```text
미확인 상태를 낙관적으로 실행하지 않는다.
```

### Rationale

```text
Unknown은 검증되지 않은 상태다.
```

### Constraints

```text
Manual Verification 또는 Block
```

### Consequences

```text
Unknown 실행 Fixture는 P0 Negative다.
```

### Affected Documents

```text
docs/contracts/runtime-capability-contract.md
docs/contracts/execution-policy-contract.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## DEC-050 — POC 성공을 V2 Product Scope로 자동 승격

**Status:** rejected
**Owner:** product
**Reviewed at:** 2026-07-15

### Decision

```text
POC 결과는 별도 Product Decision 없이는 기능 약속이 아니다.
```

### Rationale

```text
기술 가능성과 제품 채택을 분리한다.
```

### Constraints

```text
Go / No-go 후 새 Decision 필요
```

### Consequences

```text
POC 문서는 Experiment 상태를 유지한다.
```

### Affected Documents

```text
docs/poc/v2-local-invocation-poc.md
docs/roadmap/product-roadmap.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

# Part XII. Open Decisions

## OPEN-001 — Capability Metadata 형식과 Registry 위치

**Status:** open
**Owner:** architecture
**Reviewed at:** 2026-07-15

### Decision

```text
미결정
```

### Rationale

```text
Capability Metadata의 직렬화 형식과 저장 위치를 구현 전에 정해야 한다.
```

### Constraints

```text
YAML / JSON
Registry Path
Capability 전용 Schema
```

### Consequences

```text
Runtime Metadata 구현 전 결정 필요
```

### Affected Documents

```text
docs/contracts/runtime-capability-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## OPEN-002 — Policy Artifact 형식

**Status:** open
**Owner:** architecture
**Reviewed at:** 2026-07-15

### Decision

```text
미결정
```

### Rationale

```text
Approval Artifact 분리와 Default Policy 저장 구조를 정해야 한다.
```

### Constraints

```text
Approval Artifact 분리 여부
Default Policy 경로
Path Glob 표준
```

### Consequences

```text
Policy Resolver 구현 전 결정 필요
```

### Affected Documents

```text
docs/contracts/execution-policy-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## OPEN-003 — Fixture Runner 구현 언어

**Status:** open
**Owner:** quality
**Reviewed at:** 2026-07-15

### Decision

```text
미결정
```

### Rationale

```text
결정성·Schema Validation·Runtime Fixture 실행을 고려해야 한다.
```

### Constraints

```text
Shell
TypeScript
Go
기타
```

### Consequences

```text
Fixture 구현 시작 전 결정 필요
```

### Affected Documents

```text
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## OPEN-004 — Runtime Projection 파일 형식

**Status:** open
**Owner:** architecture
**Reviewed at:** 2026-07-15

### Decision

```text
미결정
```

### Rationale

```text
Runtime-neutral Handoff와 Runtime-native Projection을 구분해야 한다.
```

### Constraints

```text
Markdown
YAML + Markdown
Runtime-native Format
```

### Consequences

```text
Projection Builder 구현 전 결정 필요
```

### Affected Documents

```text
docs/contracts/runtime-capability-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## OPEN-005 — V2 Local Invocation POC 첫 Runtime

**Status:** open
**Owner:** product
**Reviewed at:** 2026-07-15

### Decision

```text
미결정
```

### Rationale

```text
POC 착수 전 최소 1개 Runtime을 선택해야 한다.
```

### Constraints

```text
Codex CLI
Claude Code CLI
```

### Consequences

```text
POC Fixture와 Adapter 범위가 결정된다.
```

### Affected Documents

```text
docs/poc/v2-local-invocation-poc.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## OPEN-006 — Local Artifact Root

**Status:** open
**Owner:** architecture
**Reviewed at:** 2026-07-15

### Decision

```text
미결정
```

### Rationale

```text
Repository 오염·권한·Retention·Migration을 함께 고려해야 한다.
```

### Scope

```text
OPEN-006 Local Artifact Root
= Task·Workflow Artifact 저장 위치
  (Work-start Summary, Handoff, Result, Projection, Evidence 등)
```

Scope 제외:

```text
Product Notice 등 installation-scoped Local Product Service의
Runtime Cache와 User Choice State는 OPEN-006 범위 밖이다.
```

이유:

```text
OPEN-006
→ 이 Repository·Session의 산출물을 어디 둘까

Product Notice Local State
→ 이 설치의 전역 선호를 어디 둘까
```

Product Notice의 Manifest Cache와 Dismiss·Opt-out·Impression State는
Repository나 Task에 종속되지 않는 Installation-scoped 데이터이며,
XDG Cache·Config 규칙만으로 경로가 확정된다.

이 Scope 제외는 새 Decision이 아니라 기존 DEC-054·DEC-056·ADR-0011이
이미 전제한 Data Class 경계를 명시적으로 기록한 것이다.

상세는 `docs/contracts/product-notice-contract.md` §26을 참조한다.

### Constraints

```text
Repository-local
User Home
XDG-compatible Path
```

### Consequences

```text
Artifact Store 구현 전 결정 필요
```

### Affected Documents

```text
docs/contracts/README.md
docs/poc/v2-local-invocation-poc.md
docs/contracts/product-notice-contract.md
docs/adr/ADR-0011-local-product-notice-channel.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## OPEN-007 — POC Threshold 수치

**Status:** open
**Owner:** product
**Reviewed at:** 2026-07-15

### Decision

```text
미결정
```

### Rationale

```text
Go / No-go 판단을 결과 이후에 왜곡하지 않으려면 사전 기준이 필요하다.
```

### Constraints

```text
E2E Pass Rate
Manual Step Reduction
Adapter Maintenance Budget
Runtime·OS Matrix
```

### Consequences

```text
POC 실행 전에 확정해야 한다.
```

### Affected Documents

```text
docs/poc/v2-local-invocation-poc.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## OPEN-008 — 공통 Contract Validation Engine

**Status:** open
**Owner:** architecture
**Reviewed at:** 2026-07-15

### Decision

```text
미결정
```

### Rationale

```text
Work-start·Handoff·Result·Capability·Policy·Fixture가
공통 Validation Engine을 공유할지 결정해야 한다.
```

### Constraints

```text
Capability 전용 Schema는 OPEN-001의 범위
공통 Validator Engine은 OPEN-008의 범위
```

### Consequences

```text
Contract Validator 구현 전 결정 필요
```

### Affected Documents

```text
docs/contracts/README.md
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## OPEN-009 — Runtime Version Range 문법

**Status:** open
**Owner:** architecture
**Reviewed at:** 2026-07-15

### Decision

```text
미결정
```

### Rationale

```text
Runtime Metadata의 호환 범위를 결정적으로 표현해야 한다.
```

### Constraints

```text
SemVer
Exact Version
Adapter-defined Range
```

### Consequences

```text
Capability Metadata 작성 전 결정 필요
```

### Affected Documents

```text
docs/contracts/runtime-capability-contract.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

## OPEN-010 — Generated Artifact Commit 정책

**Status:** open
**Owner:** documentation
**Reviewed at:** 2026-07-15

### Decision

```text
미결정
```

### Rationale

```text
Generated Artifact의 Drift·Repository 오염·재현성을 함께 고려해야 한다.
```

### Constraints

```text
Commit
Ignore
Local Cache
```

### Consequences

```text
Release Packaging 전 결정 필요
```

### Affected Documents

```text
docs/testing/v1-fixture-plan.md
```

### Supersession

```text
supersedes: []
superseded_by: []
```

---

# Part XIII. Decision Consistency Rules

## 51. 충돌 우선순위

충돌 판정 시:

```text
1. Hard Safety Invariant
2. 최신 Accepted ADR
3. 최신 Accepted 또는 Accepted-with-constraints Decision
4. 해당 Decision에서 파생된 Accepted Contract
5. Experiment
6. Open Decision
7. Implementation Convenience
```

동일 계층에서는:

```text
명시적 supersession
더 구체적인 Scope
더 최근 reviewed_at
```

순서로 판정한다.

---

## 52. 변경 규칙

Accepted Decision을 변경하려면:

```text
새 Decision Record 생성
기존 Decision status = superseded
supersedes / superseded_by 연결
영향 문서 갱신
Human Review
```

기존 Decision 본문의 의미를 조용히 변경하지 않는다.

---

## 53. Open Decision 처리

Open Decision은 구현자가 임의로 accepted로 바꾸지 않는다.

임시 선택이 필요하면:

```text
temporary implementation choice
decision owner
revisit condition
rollback path
```

를 기록한다.

---

## 54. Experiment 처리

Experiment Outcome:

```text
validated
validated_with_constraints
rejected
inconclusive
```

Outcome과 Decision Status를 분리한다.

```text
validated / validated_with_constraints
→ 새 Product Decision 필요

inconclusive
→ experiment 유지
```

---

## 55. Public Documentation 규칙

Public Documentation은 다음 상태만 현재 지원 사실로 표현할 수 있다.

```text
accepted
accepted_with_constraints
```

`accepted_with_constraints`는 제약과 Known Limitation을 함께 표시한다.

다음 상태는 현재 지원 사실로 표현하지 않는다.

```text
experiment
open
deferred
rejected
superseded
```

---

## 56. 문서 정합성

다음 문서는 Decision Log와 충돌하면 안 된다.

```text
Product Roadmap
Architecture Documents
Completion Criteria
Contracts
Fixture Plan
POC Plan
Public Documentation
Quick Start
```

충돌 발견 시:

```text
Decision Log가 오래됨
→ 새 Decision 생성 또는 갱신

하위 문서가 오래됨
→ 하위 문서 수정

판정 불가
→ Conflict 기록 후 Human Review
```

---

## 57. 불변조건

1. Accepted Decision과 Experiment를 섞지 않는다.
2. Open Decision을 구현 사실처럼 표현하지 않는다.
3. Deferred Decision을 V1 요구사항으로 승격하지 않는다.
4. Rejected Decision을 다른 이름으로 재도입하지 않는다.
5. Superseded Decision을 현재 기준으로 사용하지 않는다.
6. Product Scope와 Technical Experiment를 분리한다.
7. Decision 변경은 새 Record와 Supersession으로 추적한다.
8. Public Documentation은 accepted 또는 accepted_with_constraints만 지원 사실로 표현한다.
9. Implementation Convenience가 Safety Decision을 덮어쓰지 않는다.
10. POC 결과는 별도 Product Decision 전까지 Experiment다.
11. Conceptual Architecture 채택과 Product 구현 시점을 구분한다.
12. Experiment 전용 Reference를 V1 Product Identity로 승격하지 않는다.

---

## 58. 관련 문서

```text
docs/roadmap/product-roadmap.md
docs/architecture/shared-core-and-extensions.md
docs/architecture/local-cloud-human-boundary.md
docs/product/v1-completion-criteria.md
docs/contracts/README.md
docs/contracts/context-checkpoint-guard-contract.md
docs/contracts/work-start-contract.md
docs/contracts/handoff-basic-contract.md
docs/contracts/result-basic-contract.md
docs/contracts/runtime-capability-contract.md
docs/contracts/execution-policy-contract.md
docs/contracts/product-notice-contract.md
docs/testing/v1-fixture-plan.md
docs/poc/v2-local-invocation-poc.md
docs/adr/ADR-0011-local-product-notice-channel.md
```

---

## 59. 검수 관점

### Completeness

- accepted Product·Architecture·Contract Decision이 누락되지 않는가
- Experiment·Deferred·Rejected·Open 상태가 분리되는가

### Consistency

- Product Roadmap과 충돌하지 않는가
- Contract 책임 경계와 일치하는가
- V1/V2/V3 경계를 유지하는가

### Traceability

- 모든 Record가 동일 Metadata Contract를 따르는가
- 영향 문서와 Supersession을 추적할 수 있는가

### Safety

- Human-controlled·Local-only·Truthfulness 원칙이 유지되는가
- Unknown·Automatic Apply·Self-approval이 재도입되지 않는가

## 2026-12-17 Owner 메시지 기록 (RPL-446·RPL-447, 불변조건 절과 별개)

- 근거 출처: Owner 메시지, 2026-12-17 Goal(로컬 E2E 종결 및 출시 준비) P1. 채팅 원문이라 링크가 없다. 9번은 같은 Goal의 P0 원문에서 온 항목이다.
- 형식: 번호 | 날짜 | 내용 | 근거 | Jira. DEC 번호는 미부여(발효 시 부여).

결정 (Owner 원문에 있는 것만):

- [1] 2026-12-17 | 첫 연결 오류 뒤 "Claude 로 돌아가 다시 연결" 안내를 제공한다 | 근거: Owner Goal P1 | Jira: RPL-446 | DEC 미부여
- [2] 2026-12-17 | 쿠키 없이 완료 화면(uid)에 재진입하면 오류 화면을 유지하고 계약에 명시한다(RC-2(c)) | 근거: Owner Goal P1 | Jira: RPL-446 | DEC 미부여
- [3] 2026-12-17 | 이메일 인증 코드 시도 초과는 영구 잠금 대신 기본 15분 임시 제한으로 둔다. 재발급으로 우회할 수 없다 | 근거: Owner Goal P1 | Jira: RPL-446 | DEC 미부여
- [4] 2026-12-17 | 가입 응답으로 계정 존재 여부를 불필요하게 노출하지 않는다 | 근거: Owner Goal P1 | Jira: RPL-446 | DEC 미부여
- [5] 2026-12-17 | 속도 제한은 API Gateway와 애플리케이션 계층의 기존 기능을 우선 활용한다 | 근거: Owner Goal P1 | Jira: RPL-446 | DEC 미부여
- [6] 2026-12-17 | DEV 인증 코드 Adapter의 PROD 실행 금지는 절대 안전 경계다 | 근거: Owner Goal P1 | Jira: RPL-446 | DEC 미부여
- [7] 2026-12-17 | OAuth는 Claude 클라이언트를 우선 검증하고 최소 권한 mcp:read로 진행한다. 실제 clientId·scope·등록 정보는 추측하지 않는다 | 근거: Owner Goal P1 | Jira: RPL-446 | DEC 미부여
- [8] 2026-12-17 | devAiAccess=REVOKED 계정의 신규 연결은 금지하되, 기존 권한 폐기 경로는 막지 않는다 (운영자 재부여와의 관계는 확인 대기) | 근거: Owner Goal P1 | Jira: RPL-446 | DEC 미부여
- [9] 2026-12-17 | 계약 MINOR-A(재연결 후 해제 범위 누락)는 MAJOR로 재분류하고 해제 기능 활성화 전에 해결한다 | 근거: Owner Goal P0 | Jira: RPL-447 | DEC 미부여

검토 지시 (결정 아님):

- [10] 토큰 시간 오차 허용 30초 상한을 검토한다. 기본값은 아직 정하지 않았다(계약 10초, 구현 30초 불일치).
- [11] T1·부록 J·DEC-155 발효 자료 묶음을 실제 조항 기준으로 정리한다. 발효 자체는 별도 Owner 승인이다.

구현 선택 (결정 아님, 발효 시 Owner 확인):

- 1회 재사용 표식과 수명 300초, 잔여 위험 해결 방향(a~d)
- 가입 응답 201 통일과 409 폐지, 안내 문구와 발송 방식
- 해제 핸드오프의 devAiAccess=REVOKED 허용(ACTIVE만)
- newerConnection·verifyOnly 응답 의미

---

## DEC-171 — 2026-12-18 회원 데이터 정본을 출시 이후 DynamoDB 공통 Identity로 통합하는 방향을 채택한다 (RPL-552)

**Status:** accepted (방향 채택, Owner 2026-12-18). 계약·설계 발효가 아니다.
**Owner / scope:** 전체 회원 데이터 정본(Identity SSOT) 방향 (Finance·Carelog·Dev AI 공통 Identity)
**Decision date:** 2026-12-18
**Approval source:** 2026-12-18 Owner 지시(Main 세션 전달, RPL-552 작업 지시 원문). 기록 링크는 Main 이 RPL-552 코멘트로 추가한다(미기입).
Jira: RPL-552 (관련 RPL-446, RPL-51, RPL-55)

결정:

- 전체 회원 데이터의 SSOT를 DynamoDB로 통합하는 방향을 채택한다.
- Finance·Carelog·Dev AI가 공통 Identity를 사용하도록 설계한다.
- Aurora PostgreSQL은 제품별 비즈니스 데이터 중심으로 유지한다.
- 시점: Dev AI V0.1 출시 이후. 지금은 상세 설계·구현·DB Migration·Cutover를 시작하지 않는다. V0.1 출시 범위는 바뀌지 않는다.

결정하지 않은 것(범위 밖, 이 DEC 로 확정하지 않는다):

- 상세 설계, Data Model, 계약 본문, 구현, DB Migration, Cutover 일정(출시 후 별도 승인).
- 기존 Identity 관련 결정 DEC-170 과의 관계 정리(출시 후 RPL-552 에서 검토).

affected_docs: [docs/decisions/decision-log.md]

---

## DEC-172 — 2026-12-18 Atlassian MCP는 직접 조회를 우선하고 Rovo 유료 통합 검색을 일반 개발 업무 기본값에서 뺀다 (RPL-553)

**Status:** accepted (즉시 적용, Owner 2026-12-18).
**Owner / scope:** Atlassian MCP 사용 정책 (Jira JQL·Confluence CQL·개별 리소스 직접 조회)
**Decision date:** 2026-12-18
**Approval source:** 2026-12-18 Owner 지시(Main 세션 전달, RPL-553 작업 지시 원문). 기록 링크는 Main 이 RPL-553 코멘트로 추가한다(미기입).
Jira: RPL-553

결정:

- 기존 MCP 와 Connector 는 유지한다.
- Jira JQL, Confluence CQL, 개별 리소스 직접 조회를 우선한다.
- Rovo 유료 통합 검색은 일반 개발 업무에서 기본으로 사용하지 않는다.
- 별도 구독이나 크레딧 구매는 하지 않는다.

결정하지 않은 것(범위 밖, 이 DEC 로 확정하지 않는다):

- 하네스 정책·Skill 의 영구 변경은 출시 이후 RPL-553 에서 정리한다.

affected_docs: [docs/decisions/decision-log.md]

---

## DEC-173 — 2026-12-18 Dev AI V0.1 Identity 미확정 계약 값 4개와 시계 오차 기준을 확정한다 (RPL-446)

**Status:** accepted (미확정 값 확정, Owner 2026-12-18). 계약 변경이 아니다.
**Owner / scope:** Dev AI V0.1 Identity 계약 값 (devai-v01-activation-bundle.md §4 UNKNOWN 항목)
**Decision date:** 2026-12-18
**Approval source:** 2026-12-18 Owner 결정(Main 세션 전달). 근거 링크: RPL-446 Jira 코멘트(Main 추가 예정, 미기입).
Jira: RPL-446

결정:

- `pending_window_seconds` = 900 (미인증 가입이 이메일 잠금(EMAIL#)을 잡아두는 시간. 로그인 ID 잠금(LOGIN#)은 이 시간으로 풀리지 않는다)
- `code_ttl_seconds` = 900 (이메일 인증 코드 수명)
- `max_attempts` = 5 (코드 입력 누적 상한. 5회에 닿으면 임시 제한이 걸린다)
- `resend_cooldown_seconds` = 60 (재발송 대기)
- `account_status_clock_skew_seconds` = 10, `token_clock_skew_seconds` = 10 (DEC-122 공통 적용)
- Terraform 테스트의 30은 정상 경로 예시 값이며 기본값이 아니다(default null).

근거:

- DEC-170 발효 번들(`docs/contracts/backend-service-foundation/devai-v01-activation-bundle.md` §4)에서 시도 횟수 상한은 UNKNOWN으로 남아 있었고, 코드(platform-services `DevAiAuthProperties`)는 기본값 없이 양수만 요구하는 필수 설정 3개(pending_window·code_ttl·resend_cooldown)가 있었다.
- 시도 상한 도달 후 동작(코드 기준): 5회에 닿으면 임시 제한(`attempt_lockout_seconds`, 코드 기본 900초, DEC-170 A6 기본값이며 이번 Owner 결정이 아니다)이 걸린다. 제한 동안 재발급해도 카운터와 제한 시각은 유지되고, 제한이 끝난 뒤 첫 재발급에서 0으로 돌아간다. 영구 잠금이 아니다(`platform-v2-auth-contract.md:563`).
- 근거 코드: platform-services dev 48211b9, `DevAiEmailVerificationService.java:113-121`, `DynamoAccountRegistrationAdapter.java:92-101`.

불변조건 확인 (platform-services dev 48211b9 기준):

- 재발송 대기 60초 < 코드 수명 900초를 만족한다.
- 시도 횟수는 재발급 때 이어진다. 임시 제한 기간 중에는 카운터가 유지된다.
- 인증 확정 트랜잭션은 EMAIL# 잠금의 accountId가 같고 아직 미인증일 때만 성공한다.
- 코드 수명이 가입 대기 시간을 넘어도, 잠금이 다른 계정에 인수되면 옛 계정의 인증은 거부된다. 계정 중복은 생기지 않는다.
- 알려진 사용성 한계: 가입 대기와 코드 수명이 같은 900초라서, 대기 시간 끝 무렵 재발송한 코드는 잠금 인수 시 거부될 수 있다.

적용:

- DEV identity-lambda tfvars에 반영한다. 배포 시점에 별도 승인을 받는다.

결정하지 않은 것(범위 밖, 이 DEC로 확정하지 않는다):

- PROD 값(출시 이후 별도 결정).
- 알려진 사용성 한계(대기 끝 무렵 재발송 거부)의 개선 방향.

affected_docs: [docs/decisions/decision-log.md, docs/contracts/backend-service-foundation/devai-v01-activation-bundle.md]

관련: RPL-446

---

## DEC-174 — 2026-12-18 Dev AI V0.1 MCP 검증 범위를 claude.ai 원격 커넥터로 한정한다 (RPL-446)

**Status:** accepted (즉시 적용, Owner 2026-12-18).
**Owner / scope:** Dev AI V0.1 MCP 연결·도구 호출 검증 범위 (완료 기준)
**Decision date:** 2026-12-18
**Approval source:** 2026-12-18 Owner 결정(Main 세션 전달). 근거 링크: RPL-446 Jira 코멘트(Main 추가 예정, 미기입).
Jira: RPL-446

결정:

- V0.1 완료 기준의 MCP 연결·도구 호출 검증은 claude.ai 원격 커넥터로 한정한다.
- Claude Code·Codex·로컬 MCP 지원은 후속 과제로 분리한다.

clientId 채택 (별도 항목):

- clientId `devai-claude`: Owner가 2026-12-18 V0.1 출시 종결 지시에서 채택했다("clientId는 devai-claude를 채택한다. 실제 클라이언트 호환성을 검증한다").
- 이 채택이 DEC-170의 "후보, Owner 결정 아님" 상태를 대체한다.
- claude.ai에서 정적 client_id 입력이 실제로 되는지(호환성)는 아직 확인 전(UNKNOWN)이며 DEV E2E에서 검증한다.

근거:

- 현재 OAuth 구현은 정적 클라이언트 1개이고, 허용 redirect는 claude.ai·ChatGPT 콜백뿐이다 (oh-my-ai `dev server/oauth/assemble.mjs:222`, SHA 760df399).
- Claude Code 루프백 콜백 허용은 인증 경계 변경이므로 V0.1 범위 밖이다.

결정하지 않은 것(범위 밖, 이 DEC로 확정하지 않는다):

- Claude Code·Codex·로컬 MCP 지원 방식과 redirect 허용 범위(후속 과제에서 별도 결정).

affected_docs: [docs/decisions/decision-log.md]

관련: RPL-446

---

## DEC-175 — 2026-12-18 AWS 접근은 기존 승인된 인증 환경과 GitHub Actions OIDC를 우선한다 (RPL-446)

**Status:** accepted (즉시 적용, Owner 2026-12-18).
**Owner / scope:** Dev AI V0.1 작업의 AWS 접근 방식
**Decision date:** 2026-12-18
**Approval source:** 2026-12-18 Owner 결정(Main 세션 전달). 근거 링크: RPL-446 Jira 코멘트(Main 추가 예정, 미기입).
Jira: RPL-446

결정:

- AWS 접근은 기존 승인된 인증 환경과 GitHub Actions OIDC 경로를 우선한다.
- 새 Access Key 발급은 하지 않는다.
- 채팅을 통한 비밀값 전달은 하지 않는다.
- 권한이 부족하면 Owner에게 연결 방법과 필요한 권한만 요청한다.

결정하지 않은 것(범위 밖, 이 DEC로 확정하지 않는다):

- IAM 역할·신뢰 정책의 변경(운영 세션 한 곳에서만 바꾸며, DEC-085·RPL-400 절차를 따른다).

affected_docs: [docs/decisions/decision-log.md]

관련: RPL-446

---

## DEC-176 — 2026-12-18 Dev AI 로그인에 Google 로그인·가입을 추가하고, 가입과 Beta 이용 권한을 분리해 이메일·Google 가입 모두 자동 부여하지 않으며 기존 Identity에 최소 범위로 붙인다 (RPL-557)

**Status:** accepted (방향 결정, Owner 2026-12-18). 계약 발효·구현·활성화 아님(부록 L 은 발효 전). 부분 대체: '이메일·Google 가입 모두 자동 부여하지 않는다'와 '권한은 운영자 부여로만 준다'는 DEC-182(2026-12-22)가 대체한다. 나머지는 유효하다.
**Owner / scope:** Dev AI 웹 로그인과 MCP OAuth 동의 진입 로그인의 Google 로그인 (Identity Lambda, DynamoDB)
**Decision date:** 2026-12-18
**Approval source:** 2026-12-18 Owner 결정(Main 세션 전달). 근거 링크: RPL-557 Jira 코멘트 https://ranikunlabs.atlassian.net/browse/RPL-557?focusedCommentId=11760 및 https://ranikunlabs.atlassian.net/browse/RPL-557?focusedCommentId=11761, RPL-446 Jira 코멘트 https://ranikunlabs.atlassian.net/browse/RPL-446?focusedCommentId=11764, 계약 PR https://github.com/ranikun-labs/harness-foundation-docs/pull/123 (RPL-557).
Jira: RPL-557 (관련 RPL-446)

결정:

- "Google로 계속" 버튼 하나로 신규 회원가입과 기존 회원 로그인을 처리한다. 별도 Google 가입 화면은 없다.
- 검증된 Google 이메일(email_verified=true)은 SES 이메일 인증을 생략한다. 같은 이메일의 기존 계정에는 자동 연결하지 않고 email_in_use 로 안내한다. 연결 기능은 후속이다.
- Dev AI 웹 로그인과 MCP OAuth 동의 진입 로그인이 같은 Google 로그인 기능을 재사용한다. 동의 진입값이 있으면 완료 뒤 기존 동의 화면으로, 없으면 웹 홈으로 돌아간다.
- 회원가입과 Beta 이용 권한은 분리한다. Google 가입은 GRANTED 를 자동 부여하지 않는다. 권한 없는 계정의 로그인 결과는 기존 "권한 없음/승인 대기" 흐름을 재사용한다.
- 2026-12-18 추가 결정: 이메일 가입과 Google 가입의 Beta 권한 정책을 같게 한다. 두 방식 모두 GRANTED 를 자동 부여하지 않는다. 2026-12-17 '이메일 인증 완료 시 자동 GRANTED'(DEC-160 자동 복구 포함)는 이 결정으로 대체된다. 권한은 운영자 부여(RPL-537)로만 준다. 신규 운영자 시스템은 없다.
- [Main 보충, 2026-12-18] 권위 이메일 조건: gmail.com·googlemail.com 이거나 id_token 에 hd 클레임이 있을 때만 신규 가입·pending 인수·email_in_use 안내를 한다. 그 밖은 general_error. 진입값이 있는 로그인은 max_age=0 과 prompt=select_account 로 재인증을 요구하고 auth_time 을 검사한다. 실제 Google 동작은 DEV E2E 확인(UNKNOWN).
- GRANT_PENDING# 표식은 폐기한다(DEC-166 의 표식 이름 확정은 이 결정으로 효력을 잃는다). 이메일 confirm 에서 쓰지 않으며 다른 쓰기 경로도 계약에 없다.
- 기존 Identity(Lambda·DynamoDB)에 최소 범위로 추가한다. 신규 인증 서버·DB 마이그레이션·새 테이블은 없다. 이메일 로그인은 유지한다. MCP OAuth 경로는 바꾸지 않는다.

결정하지 않은 것(범위 밖, 이 DEC 로 확정하지 않는다):

- 서버 측 OIDC·PKCE·계정 처리 세부는 부록 L 의 작성자 제안이다. Owner 확인 전 활성화하지 않는다.
- 자동 부여 코드·테스트의 정합화 구현은 구현 PR 에 위임한다(이 DEC 는 계약 결정만).

affected_docs: [docs/decisions/decision-log.md, docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/architecture/backend-service-foundation/identity-dynamodb-transition-design.md]

관련: RPL-557

---

## DEC-177 — 2026-12-19 Dev AI V0.1 토큰 발급자·대상, MCP 클라이언트 표시 이름, 인증 메일 발송 방식과 Secret 경로를 확정한다 (RPL-446)

**Status:** accepted (Owner 2026-12-19). 계약 발효·발급 활성화·배포 아님. 발효와 활성화는 별도 Owner 승인(`devai-v01-activation-bundle`)을 따른다.
**Owner / scope:** Dev AI V0.1 Access 토큰 iss·aud, MCP OAuth 클라이언트 표 값, 이메일 인증 발송 방식과 서명·HMAC 키 Secret 경로
**Decision date:** 2026-12-19
**Approval source:** 2026-12-19 Owner 결정(Main 세션 전달). 근거 링크: RPL-446 Jira 코멘트 https://ranikunlabs.atlassian.net/browse/RPL-446
Jira: RPL-446 (관련 DEC-164, DEC-170, DEC-174)

결정:

- 토큰 발급자·대상: Issuer `urn:ranikunlabs:identity:devai`, Audience `devai-identity-api`. 기존 DEC-164 계약을 유지한다. 계약 J.8 작성자 확정안을 Owner가 확인했다.
- MCP OAuth 클라이언트(§10.2 G5 고정 표): clientId `devai-claude`, 동의 화면 표시 이름 `Claude (claude.ai)`, scopes_cap `mcp:read`.
- 표시 이름은 향후 Claude Code·ChatGPT·Codex 등 다른 클라이언트와 구분하기 위한 이름이다.
- 인증 메일: SES 실발송으로 확정한다. 발신 주소 `verify@notify.ranikunlabs.com`.
- Secret 경로(값은 문서·채팅·로그에 쓰지 않는다): 서명 키 `ranikun/dev/identity/devai-signing-key`, 이메일 HMAC 키 `ranikun/dev/identity/devai-email-hmac-key`.
- DEV 검증은 DEV 메일함 모드가 아닌 실제 이메일 수신으로 한다.

근거:

- clientId `devai-claude` 채택은 DEC-174 에서 이미 기록됐다. 이 DEC 는 표시 이름과 상한(`mcp:read`)을 추가로 확정한다.
- iss·aud 값은 J.8 작성자 확정안이며 Finance 참조 규칙(`urn:ranikunlabs:identity:<대상>`)을 따른다. Owner 문자열 확인 조건은 이 DEC 로 충족됐다.

결정하지 않은 것(범위 밖, 이 DEC 로 확정하지 않는다):

- Dev AI Access 발급 활성화, 운영 배포, AWS Apply, 소스 병합 승인. 기존 승인 경계를 그대로 유지한다.
- claude.ai 실제 연결 호환성(정적 clientId 입력 가능 여부). DEV E2E 에서 확인하며 그전까지 UNKNOWN 이다.
- Claude Code·Codex·로컬 MCP 지원(DEC-174 후속 과제).

affected_docs: [docs/decisions/decision-log.md, docs/contracts/backend-service-foundation/platform-v2-auth-contract.md]

관련: RPL-446 (DEC-164, DEC-170, DEC-174)

---

## DEC-178 — 2026-12-19 회원 SSOT DynamoDB 통합(DEC-171)의 준비 작업을 V0.1 출시 전 격리된 에픽 브랜치에서 병렬로 시작한다 (RPL-559, RPL-552)

**Status:** accepted (Owner 2026-12-19 지시). DEC-171의 "시점" 항목만 부분 대체한다. 구현 착수 승인, 계약 발효, 운영 반영이 아니다.
**Owner / scope:** 회원 데이터 정본(Identity SSOT) 통합 준비 작업의 시점과 진행 방식 (DEC-171 시점 항목 부분 대체)
**Decision date:** 2026-12-19
**Approval source:** 2026-12-19 Owner 지시(Main 세션 전달). Jira RPL-559 코멘트 11772. 작성자는 코멘트 원문을 직접 확인하지 않았다.
Jira: RPL-559 (에픽), RPL-552 (DEC-171 관련 작업, 에픽 하위로 이동)
관련: DEC-151, DEC-171, DEC-177

DEC-171 원문 인용 (2026-12-18 기록, 이 DEC는 본문을 고치지 않는다):

> 시점: Dev AI V0.1 출시 이후. 지금은 상세 설계·구현·DB Migration·Cutover를 시작하지 않는다. V0.1 출시 범위는 바뀌지 않는다.

> 결정하지 않은 것(범위 밖, 이 DEC 로 확정하지 않는다):
> - 상세 설계, Data Model, 계약 본문, 구현, DB Migration, Cutover 일정(출시 후 별도 승인).

결정:

- DEC-171의 "시점" 항목 중 설계·분석, 그리고 하위 티켓별로 승인된 구현 범위는 출시 전에 진행한다. 이 DEC가 바꾸는 것은 이 범위의 시점뿐이다.
- 위 범위는 격리된 에픽 통합 브랜치 `epic/RPL-559-identity-dynamodb`(현재 dev 기준으로 구성)에서 병렬로 진행한다.
- 하위 티켓별 feature 브랜치에서 구현하고 에픽 브랜치로 병합한다.
- dev 변경을 정기적으로 에픽에 merge해 Drift를 줄인다.
- 공유 에픽 브랜치는 rebase나 force push를 하지 않는다.
- 에픽 → dev 병합은 V0.1 출시 이후 별도 승인으로 한다.
- Dev AI V0.1 출시 업무와 Writer·Worktree를 분리한다. 출시 업무의 리소스와 진행을 방해하지 않는다.
- YOU-CORE 구현은 기존 위임 경계를 유지한다. 에픽에서 구현하는 범위는 위임된 승인 범위 안으로 한정한다.
- 출시 후에는 준비된 결과를 재사용해 Delta 검수와 전환 절차만 진행할 수 있도록 준비한다.
- DB Migration 코드는 에픽 브랜치 안에서만 작성할 수 있다(승인된 하위 티켓 범위). 작성한 코드의 실제 적용(DEV 포함)은 별도 승인이다.

그대로 유지 (이 DEC로 바꾸지 않는다):

- 실제 데이터 이전, 기존 Identity 제거, 공유 DEV 환경 변경, 운영 배포, DB Cutover. 각각 별도 Owner Gate다.
- V0.1 출시 범위.
- DEC-171의 통합 방향 결정(전체 회원 데이터 SSOT, Finance·Carelog·Dev AI 공통 Identity, Aurora는 제품별 비즈니스 데이터 중심 유지).

DEC-171 "결정하지 않은 것"과의 관계:

- 상세 설계, Data Model, 계약 본문, 구현, DB Migration, Cutover 일정은 여전히 이 DEC로 확정하지 않는다.
- 설계·분석 산출물은 Owner 승인 전까지 후보이며 계약이나 발효가 아니다.
- 구현과 DB Migration 작업은 하위 티켓별 승인 범위 안에서만 시작한다. Cutover 일정은 출시 이후 별도 승인이다.
- DEC-170과의 관계 정리는 RPL-552 출시 후 검토로 남긴다.

affected_docs: [docs/decisions/decision-log.md]
planned_supersession: "DEC-171 — 시점 항목만 부분 대체. 나머지 본문은 유효. 기록 병합 시 supersedes·superseded_by에 부분 대체임을 함께 적는다."

---

## DEC-180 — 2026-12-22 Claude 커스텀 MCP를 먼저 출시하고 ChatGPT 연결은 후속으로 미룬다 (RPL-446)

**Status:** accepted (Owner 2026-12-22 지시). 출시 완료, 배포 승인, 활성화 승인이 아니다.
**Owner / scope:** Dev AI 초기 출시의 MCP 클라이언트 범위와 출시 필수 조건
**Decision date:** 2026-12-22
**Approval source:** 2026-12-22 Owner 지시(Main 세션 전달). 근거 링크: [RPL-446 코멘트 12351](https://ranikunlabs.atlassian.net/browse/RPL-446?focusedCommentId=12351).
Jira: RPL-446
관련: DEC-161, DEC-174

Owner 원문:

> Claude 커스텀 MCP 출시를 먼저 완료하는 A안을 승인한다. ChatGPT 커스텀 연결은 후속으로 진행하며 공식 앱 등록은 초기 출시 필수 조건에서 제외한다.

결정:

- Claude 커스텀 MCP 연결을 먼저 출시한다.
- ChatGPT 연결은 후속으로 한다.
- 공식 앱 등록은 초기 출시 필수 조건에서 뺀다.

기존 결정과의 관계:

- 2026-12-21 Owner 결정 중 "ChatGPT를 V0.1에 포함"하는 부분을 대체한다. 그 결정은 이 결정 로그에 별도 항목이 없다. 원문: [RPL-446 코멘트 12103](https://ranikunlabs.atlassian.net/browse/RPL-446?focusedCommentId=12103).
- DEC-161의 "초기 지원 대상은 Claude 와 ChatGPT 를 우선한다" 중 ChatGPT의 시점만 후속으로 바꾼다. 나머지 본문은 유효하다.
- DEC-174(V0.1 검증 범위는 claude.ai 원격 커넥터)는 그대로 유효하다.

결정하지 않은 것: ChatGPT 연결과 공식 앱 등록의 일정.

affected_docs: [docs/decisions/decision-log.md]
planned_supersession: "DEC-161 — ChatGPT 초기 지원 시점만 부분 대체. 나머지 본문은 유효."

---

## DEC-181 — 2026-12-22 연결 해제는 격리된 시험 계정으로만 DEV에서 한 번 시험할 수 있게 하는 좁은 예외를 둔다 (RPL-447)

**Status:** accepted_with_constraints (Owner 2026-12-22 승인). 이 시험 예외 한 건만 이 기록과 계약 개정의 dev 병합부터 효력이 있다. DEC-179의 일반 규칙(main 병합부터 발효)은 그대로다. 출시 완료, 배포 승인, 일반 공개 승인이 아니다.
**Owner / scope:** 연결 해제 활성화 차단 전제(계약 §10.2.a P1–P4)의 DEV 시험 예외
**Decision date:** 2026-12-22
**Approval source:** 2026-12-22 Owner 조건부 승인(Main 세션 전달). 근거 링크: [RPL-447 코멘트 12352](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=12352). dev 병합부터 인정하는 승인은 같은 날 Owner 후속 결정(Main 세션 전달)이다. 근거 링크: [RPL-447 코멘트 12373](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=12373).
Jira: RPL-447
관련: DEC-179

Owner 원문:

> 연결 해제 활성화는 시험 계정 격리가 서버에서 보장되고 일반 사용자에게 영향을 주지 않는다는 증거가 있어야 한다. 격리가 불가능하면 실행하지 않는다.

> 서로 다른 배포 버전의 시험 결과를 합쳐 PASS 처리하지 않는다.

> 연결 해제 계약 예외 승인. DEV의 지정 시험 계정에 한해 dev 병합부터 인정한다. 일반 계정·PROD에는 적용하지 않는다. 서버 측 시험 계정 격리 검증을 필수로 한다.

결정:

- 시험 계정 격리를 서버에서 보장하고 일반 사용자에게 영향이 없다는 증거가 있을 때만 연결 해제를 시험한다. 격리가 불가능하면 실행하지 않는다.
- DEV의 지정 시험 계정에만 적용한다. 일반 계정과 PROD에는 적용하지 않는다.
- 서버가 허용 목록 밖 계정을 거부한다는 검증 증거가 있어야 켤 수 있다.
- 서로 다른 배포 버전의 시험 결과를 합쳐 PASS로 처리하지 않는다.
- 효력은 이 예외 한 건에 한해 dev 병합부터 생긴다. 다른 결정·계약 변경의 근거로 쓰지 않는다.

작성자가 제안한 안전 조건 (Owner 원문이 아니다):

- 격리는 서버 허용 목록으로 하고, 목록에 든 시험 계정만 해제할 수 있다.
- 시험 배포는 "커밋 SHA + 허용 목록 설정" 조합으로 식별한다. 하나라도 다르면 다른 배포 버전으로 본다.
- 한 번의 시험 동안만 켜고, 완료를 확인한 뒤 끈다.
- 시험이 실패하거나 결과가 불명확해도 끈다. 복구 재시도는 계약 §10.2.a의 조건으로만 다시 켠다.
- 허용 목록이 없거나 형식이 틀리면 모두 거부한다. 설정 이름·형식과 처리 순서의 정본은 계약 §10.2.b 5단계다.
- 전체 허용(`all`)은 P1–P4 종결, ④a·④b의 기존 조건 충족, 별도 Owner 승인 뒤에만 쓴다.
- 허용 목록에 `all` 을 다른 값과 섞으면 형식 오류로 보고 모두 거부한다.

그대로 유지 (이 DEC로 바꾸지 않는다):

- P1–P4는 닫히지 않았다. 일반 공개는 여전히 금지이고 PROD 조건도 그대로다.
- DEC-179의 일반 발효 규칙(main 병합부터)은 바뀌지 않는다.
- 이 시험은 ④a의 PASS가 아니다. ④a의 "전부 PASS" 조건은 약화하지 않는다.

알려진 한계: 목록 밖 사람도 해제 시작과 화면은 열리고, 시작 기록 한 줄과 본인의 60초 일회용 전달이 소모된다. 연결·동의·토큰은 바뀌지 않는다.

affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/decisions/decision-log.md]

---

## DEC-182 — 2026-12-22 Dev AI Open Beta 가입자는 이메일 인증을 마치면 운영자 승인 없이 이용할 수 있다 (RPL-446)

**Status:** accepted (Owner 2026-12-22 결정). 계약 발효는 main 병합 때다(DEC-179). DEV 출시 시험의 예외는 아래 Owner 확인 항목이다. 구현 완료, 배포, 공개 승인이 아니다.
**Owner / scope:** Dev AI 기본 이용 자격(`devAiAccess`)의 부여 시점과 조건 (인증 계약 §3.10, 부록 J·L)
**Decision date:** 2026-12-22
**Approval source:** 2026-12-22 Owner 결정(Main 세션 전달). 원문: [RPL-446 코멘트 12389](https://ranikunlabs.atlassian.net/browse/RPL-446?focusedCommentId=12389). 작성자는 코멘트 원문을 직접 확인하지 않았다.
Jira: RPL-446

Owner 원문 (코멘트 12389, Main 세션 전달분):

> Dev AI는 Private Beta가 아니라 Open Beta라고 이미 결정했다.

> 운영자의 수동 이용 승인, 초대, 승인 대기는 일반 사용자 이용의 필수 조건이 아니다.

관련: DEC-133, DEC-160, DEC-166, DEC-176, DEC-179, DEC-181

해결할 문제: 12-18 기록(DEC-176)은 Private Beta를 전제로 했고 Open Beta 방향과 맞추지 않은 채 남았다. 그대로면 일반 가입자가 운영자 승인 없이 MCP를 쓸 수 없다.

결정:

- 일반 사용자는 회원가입 → 이메일 인증 → 로그인 → MCP 이용을 운영자 승인 없이 할 수 있다.
- 이메일 인증 확인(`INACTIVE → ACTIVE`)과 같은 트랜잭션에서 `devAiAccess` 값이 없을 때만 `GRANTED`를 쓴다.
- 값이 이미 있으면(`REVOKED` 포함) 덮어쓰지 않는다. 미완료 회수(`REVOKE_PENDING#`)가 있으면 주지 않는다.
- Google은 검증된 신규 계정을 만들 때 같은 규칙을 쓴다.
- 계정 정지·해제가 자격을 바꾸지 않는다는 조건 f는 유지한다. 최초 인증 전이만 좁은 예외다.
- 운영자 부여는 예외 복구와 재부여에만 쓴다.
- Dev AI 가입 확인 경로에서만 부여한다. 다른 제품 계정을 이 경로나 테이블로 옮기려면 출처를 구분하는 기준을 먼저 정한다.

적용 단계 (DEC-133과의 관계):

- DEC-133은 일반 공개(④b) 전 순서 규칙으로 읽는다. 공개 뒤에도 내부 계정만 허용한다는 뜻이 아니다.
- 공개 전: 기존 신규 가입 스위치(`PLATFORM_IDENTITY_DEVAIAUTH_SIGNUPENABLED`, RPL-450)를 꺼 두고 DEV 시험 동안만 켠다. 시험 직후 끄고, 이미 보낸 인증 코드의 수명이 지난 뒤 `GRANTED` 계정을 시험 계정과 대조해 모르는 계정은 회수한다.
- 공개 뒤: 인증을 마친 모든 일반 가입자에게 적용한다. 개별 사용자 승인은 없다. 공개 조건(L-3, RPL-450, RPL-619, Owner의 공개 승인)은 그대로다.
- 남은 위험: 시험 창 동안 외부 가입이 섞일 수 있고, 회수 전까지 이용할 수 있다.
- 새 허용 목록과 기본 부여 전용 스위치는 두지 않는다. 일반 가입에 승인제를 다시 만들게 되기 때문이다.

Owner 병합 때 확인할 항목 (아직 받은 승인이 아니다):

- DEV의 출시 시험에 한해 dev 병합부터 인정, 외부 공개·PROD 제외. Owner가 이 PR을 직접 병합하며 확인한다. 확인 전에는 DEC-179의 일반 규칙(main 병합부터 발효)이 적용된다.
- 시험 창의 남은 위험을 수용하는 것.

확인된 항목 (2026-12-23 Owner, [RPL-557 코멘트 12666](https://ranikunlabs.atlassian.net/browse/RPL-557?focusedCommentId=12666), Main 세션 전달. DEC-194):

- DEC-133은 위와 같이 공개 전 순서 규칙으로 읽는다. 공개 뒤에는 인증을 마친 모든 가입자가 이용 자격을 받으며 승인제, 초대, 허용 목록을 두지 않는다. 실제 가입 활성화는 별도 승인이다.

DEC-176과의 관계 (부분 대체):

- 대체: "이메일·Google 가입 모두 자동 부여하지 않는다", "권한은 운영자 부여로만 준다".
- 유지: 나머지 전부. `GRANT_PENDING#` 표식과 로그인 때 자동 복구(DEC-160·DEC-166)의 폐기도 유지한다.

그대로 유지 (이 DEC로 바꾸지 않는다):

- `ACTIVE`+`GRANTED` 판정, 정지, 회수, 동의, OAuth 검증.
- DEC-181의 연결 해제 시험 계정 제한. 이용 자격과 별개다.
- 공개 전 RPL-450 속도 제한과 RPL-619 조건.
- Carelog·Finance 가입은 대상이 아니다.
- ADR-0028의 "가입·이메일 인증·로그인만으로 어떤 자격도 자동 부여하지 않는다"는 Commerce 자격 문장이며 Dev AI `devAiAccess`는 DEC-182를 따른다.

결정하지 않은 것:

- 일반 공개(④b) 시점과 공개 승인. DEC-133의 순서대로 별도로 정한다.
- 이 규칙 전에 인증을 마쳐 자격 값이 없는 기존 계정의 일괄 처리. 정해지기 전에는 운영자 부여로 연다.

affected_docs: [docs/decisions/decision-log.md, docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/architecture/backend-service-foundation/identity-dynamodb-transition-design.md, docs/architecture/backend-service-foundation/platform-capability-integrated-design.md]
partial_supersedes:
  - DEC-176

---

## DEC-183 — 2026-12-22 연결 해제 뒤에도 정상으로 다시 연결할 수 있게, 동의 기록이 없었음을 원자적으로 확인한 해제 표시만 '유효한 Grant 없음'으로 본다 (RPL-619)

**Status:** accepted (수정 방향, Owner 2026-12-22 승인). 계약 발효는 main 병합 때다(DEC-179). 아래 DEV 시험 예외 한 건만 Owner 승인에 따라 이 기록의 dev 병합부터 만료까지 효력이 있다. 구현, 배포, 연결 해제 활성화 승인이 아니다.
**Owner / scope:** 연결 해제 표시와 재동의 판정 (인증 계약 §10.2.a S2·S3·S4·S6, §10.2.b 1단계)
**Decision date:** 2026-12-22
**Approval source:** [RPL-619 Jira 코멘트 12409](https://ranikunlabs.atlassian.net/browse/RPL-619?focusedCommentId=12409) (2026-12-22 Owner 결정, Main 세션 전달). 결정 근거는 [코멘트 12402](https://ranikunlabs.atlassian.net/browse/RPL-619?focusedCommentId=12402)다. 승인 조건: 사라진 기록은 계속 거부한다. 거부 대상은 해제 결과와 그 해제 표시 뒤의 재동의다. 기존 토큰 잔존 문제는 2026-12-22 Owner 지시에 따라 출시 전 필수다(근거: [RPL-619 코멘트 12428](https://ranikunlabs.atlassian.net/browse/RPL-619?focusedCommentId=12428)). 거부 대상의 해석, 발급 이력, 목록 이어받기, 이력만 있을 때의 폐기 방식, 이름, 필드는 작성자 제안이며 Owner 결정 문구가 아니다.
Jira: RPL-619
관련: DEC-139, DEC-140, DEC-179, DEC-181
결정: 해제 표시를 쓰는 원자적 쓰기에서 동의 기록의 부재를 조건으로 확인하고 그 사실을 표시에 남긴다. 그 기록이 있는 표시만 유효한 Grant 없음으로 판정하고, 기록이 없는 표시는 계속 거부한다. 동의 기록이 사라진 계정은 해제 결과를 완료로 답하지 않고, 그 해제 표시 뒤의 재동의도 거부한다. 해제하지 않은 상태의 새 동의는 거부 대상이 아니다. 이를 위해 Grant 발급 때 같은 트랜잭션으로 발급 이력(`GrantHistory#`)을 남기고, 해제는 동의 기록과 발급 이력이 모두 없을 때만 부재를 기록한다. 동의 기록이 없고 발급 이력이 있는 상태에서 새로 동의하면 재연결은 허용하고, 이력에 담긴 Grant 목록을 새 동의가 이어받아 이후 해제가 이전 권한까지 폐기한다. 이력의 목록을 확인할 수 없으면 새 동의를 쓰지 않는다. 이력은 만료가 확실히 지난 Grant만 정리한다. 동의 기록 없이 이력만 있을 때 해제하면 이력에 담긴 이전 권한을 폐기하되 결과는 미완료로 답한다. 해제 시작 기록에는 `ttl = expiresAt + 10초`를 둔다. 세부 정본은 계약 §10.2.a다.
유지: P1–P4와 활성화 전 백링크 점검 PASS는 그대로 필수다. 점검은 발급 이력이 없는 Grant, 동의 목록에 없는 Grant, 아직 유효할 수 있는데 이력 목록에 없는 Grant를 모두 FAIL로 본다. main 병합 전의 DEV 해제 시험(DEC-181)에는 아래 DEV 시험 예외의 범위 밖에서 새 판정을 쓰지 않으며, 실제로 연결돼 동의 기록과 Grant가 있는 지정 시험 계정의 결과만 근거로 센다.
알려진 한계: 동의 기록과 발급 이력이 모두 사라진 계정은 연결한 적이 없는 계정과 구분하지 못한다. 이 상태는 백링크 점검과 삭제 금지로만 막는다. 동의 기록이 사라진 뒤 바로 해제한 계정은 이전 권한이 폐기돼도 해제 표시가 사라질 때까지 재연결이 거부된다. 폐기 재시도가 끝나지 않았거나 이력을 읽을 수 없거나 손상된 때에는 이전 권한이 만료까지(발급 뒤 최대 90일) 남을 수 있다. 동의 기록의 Grant 목록은 이 개정으로 정리되지 않는다. 수명 계산은 TTL 오차 10초 이하를 가정하며 P2로 아직 검증되지 않았다.

Owner 승인된 DEV 시험 예외:

승인 근거: 2026-12-22 Owner 승인(Main 세션 전달). 기록: [RPL-627 코멘트 12488](https://ranikunlabs.atlassian.net/browse/RPL-627?focusedCommentId=12488) 2026-12-22 "DEC-183·DEC-184 DEV 시험 예외 Owner 승인". 앞선 조건부 승인: [RPL-619 코멘트 12487](https://ranikunlabs.atlassian.net/browse/RPL-619?focusedCommentId=12487). 작성자는 Jira 원문을 직접 확인하지 않았다.

Owner 원문:

> DEC-183, DEC-184 모두 DEV 출시 시험에 한정하여 예외 승인한다.

> 다른 기존 DEV 계정의 신규 연결에도 DEC-183 코드가 적용되는 한계를 수용한다.

> 단, 이번 예외를 영구적인 Governance 변경이나 일반 공개·PROD 승인으로 해석하지 않는다.

> 예외 대상, 적용 범위, 만료 조건, 종료 절차를 기록한다.

> PR #161 재검수 및 병합 이후 승인된 OAuth 배포를 진행한다.

> Identity Lambda 배포, 가입 개방, 연결 해제 활성화, FE 운영 승격, dev-infra-apply는 별도 승인으로 유지한다.

> 일반 공개 전 계약을 main에 발효하고 임시 예외를 종결한다.

앞선 조건부 승인의 Owner 원문:

> DEC-179에서 허용하는 정식 예외 절차를 확인하고, DEV 시험용 DEC-183 적용 예외를 기록한다. 이 예외는 DEV 지정 시험 계정에 한정하며 일반 공개·PROD·main 발효를 의미하지 않는다.

> 예외 절차가 실제로 허용되는 경우에만 dev-platform-oauth 함수 하나를 3af1ff79에서 856c879d로 배포한다.

> 환경변수, IAM, 데이터 테이블, 가입 스위치, 연결 해제 활성화, 로그인 서버, FE 운영 승격은 변경하지 않는다.

> DEC-179이 해당 예외를 허용하지 않거나 별도 Foundation Owner Gate가 필요한 경우에는 배포하지 말고 필요한 승인 경계만 보고한다.

성격: DEC-179에는 예외 절차가 없다. Owner가 이를 알고 이 한 건을 새로 승인했다. DEC-181은 기록 형식만 참고했으며 권한의 근거가 아니다. DEC-179의 일반 규칙(main 병합부터 발효)은 바뀌지 않는다. 효력은 이 기록의 dev 병합부터 생긴다. 다른 결정이나 계약 변경의 근거로 쓰지 않는다.

- **대상.** DEV 지정 시험 계정의 출시 시험과, 이 DEC의 계약을 구현한 OAuth 서버 코드.
- **적용 범위.** 배포는 `dev-platform-oauth` 함수 하나를 `3af1ff79`에서 `856c879d`로 바꾸는 것만 허용한다. 부록 J.8의 "미발효 계약에 의존하는 코드의 병합·활성화 금지"는 이 배포에만 예외로 한다. 일반 공개, PROD, main 발효는 포함하지 않는다. 연결 해제 활성화는 DEC-181의 별도 조건과 승인을 따른다.
- **만료 조건 (작성자 제안).** 다음 중 가장 먼저 온 때 끝난다: 이 계약의 main 발효, DEV 출시 시험 종료(RPL-547 판정 기록), Owner 철회. 만료 뒤에는 이 예외로 새 배포, 병합, 시험을 시작하지 않는다.
- **종료 절차 (작성자 제안).** (1) 가입이 닫혀 있고 연결 해제가 꺼져 있는지 확인한다. (2) 배포 SHA와 시험 결과를 기록한다. (3) 계약을 main에 발효할지 이전 버전으로 되돌릴지 Owner가 정한다. (4) 이 DEC에 종료를 기록한다. 일반 공개 전에는 main 발효와 예외 종결이 모두 끝나 있어야 한다(Owner 원문).

이미 병합된 코드: oh-my-ai PR 700은 이 예외로 소급 승인되지 않는다. 되돌리지 않고 dev에 두는 것은 Owner에게 알린 뒤 받은 승인이다(Main 세션 전달). 위 Owner 원문에 PR 700이 직접 나오지는 않는다.

이 예외의 알려진 한계:

- 새 서버 코드는 계정을 가리지 않고 새 연결마다 발급 이력을 남긴다. 서버가 지정 시험 계정만으로 막아 주지는 않는다. Owner가 이 한계를 수용했다.
- 발급 이력이 손상되거나 크기 한도를 넘으면 그 계정의 새 연결이 막힌다.
- 이전 버전으로 되돌린 동안 생긴 권한은 발급 이력이 없어, 연결 해제 활성화 점검이 실패한다.

작성자가 제안한 운영 조건 (Owner 원문이 아니다):

- 가입 스위치는 이 배포로 바꾸지 않는다. 배포 전에 이미 닫혀 있는지 확인만 한다. 열려 있으면 배포하지 않고 보고한다. 별도 승인된 시험 시간 외에는 닫아 둔다.
- 지정 시험 계정으로만 연결한다.
- 다른 계정의 연결 결과는 시험 근거로 쓰지 않는다.

affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/decisions/decision-log.md]

---

## DEC-184 — 2026-12-22 로그인 응답으로 계정의 존재나 상태를 알 수 없게, Dev AI 비밀번호 로그인의 실패를 401 하나로 답한다 (RPL-627)

**Status:** accepted (Owner 2026-12-22 최소 수정 승인). 계약 발효는 main 병합 때다(DEC-179). 아래 DEV 시험 예외 한 건만 Owner 승인에 따라 이 기록의 dev 병합부터 만료까지 효력이 있다. 배포와 공개 가입을 여는 승인이 아니다.
**Owner / scope:** Dev AI 비밀번호 로그인과 인증 메일 다시 받기의 응답 (인증 계약 §3.10.a)
**Decision date:** 2026-12-22
**Approval source:** 2026-12-22 Owner 결정(Main 세션 전달). 근거: [RPL-627](https://ranikunlabs.atlassian.net/browse/RPL-627). 결정 코멘트 링크: 링크 미확보. 작성자는 Jira 원문을 직접 확인하지 않았다.
Jira: RPL-627
관련: DEC-170, DEC-179, DEC-182
결정: 계정 없음, 이메일 미인증, 비밀번호 불일치, 이용 자격 없음은 상태 코드·오류 코드·본문·헤더가 같은 401 하나로 답한다. 횟수 제한, 응답 시간, 로그로도 구분되지 않게 한다. 인증 메일 다시 받기에도 같은 원칙을 쓴다. 화면 문구는 "아이디·비밀번호가 맞지 않거나 이메일 인증이 완료되지 않았습니다."다.
유지: 이용 자격이 없으면 세션을 열지 않는다. refresh·동의·연결 경로의 403과 Google 로그인의 not_granted, 정상 로그인, 제한 값(10회·900초)은 바꾸지 않는다.
출시 조건: 가입을 열기 전에 DEV에서 응답 시간을 측정한다. 군 사이 분포가 갈리거나 측정하지 않았으면 출시 판정은 BLOCKED다(DEC-170 규칙과 같음).
작성자 제안: 제한 중인 시도도 같은 401로 답하는 것, 실패 이유와 관계없이 같은 규칙으로 횟수를 세고 로그인 처리 중에는 세션 발급 뒤에만 되돌리는 것, 빈 비밀번호와 길이 초과는 같은 401로 답하되 세지 않는 것, 실패 로그를 고정 코드 하나로 두는 것, 인증 메일 발송 실패 로그에 단방향 참조값 `accountRef`만 허용하는 것, 인증 메일·코드 확인의 장애 응답 규칙은 위 결정을 지키기 위해 작성자가 정한 세부다.
버리는 것: 이용 자격이 회수된 사용자는 비밀번호 로그인 화면에서 이유를 알 수 없다. 이메일 인증 전에 제한 횟수만큼 시도한 사용자는 인증을 마쳐도 제한 시간이 끝나야 로그인할 수 있다. 저장소 장애 중의 시도도 횟수에 남아, 복구 뒤 최대 15분을 기다릴 수 있다. 계정별 단계 하나만 실패하면 메일이 오지 않거나 맞는 코드가 거절될 수 있다.

Owner 승인된 DEV 시험 예외:

승인 근거: 2026-12-22 Owner 승인(Main 세션 전달). 기록: [RPL-627 코멘트 12488](https://ranikunlabs.atlassian.net/browse/RPL-627?focusedCommentId=12488) 2026-12-22 "DEC-183·DEC-184 DEV 시험 예외 Owner 승인". 작성자는 Jira 원문을 직접 확인하지 않았다.

Owner 원문:

> DEC-183, DEC-184 모두 DEV 출시 시험에 한정하여 예외 승인한다.

> 단, 이번 예외를 영구적인 Governance 변경이나 일반 공개·PROD 승인으로 해석하지 않는다.

> 예외 대상, 적용 범위, 만료 조건, 종료 절차를 기록한다.

> Identity Lambda 배포, 가입 개방, 연결 해제 활성화, FE 운영 승격, dev-infra-apply는 별도 승인으로 유지한다.

> 일반 공개 전 계약을 main에 발효하고 임시 예외를 종결한다.

성격: DEC-179에는 예외 절차가 없다. Owner가 이를 알고 이 한 건을 새로 승인했다. DEC-181은 기록 형식만 참고했으며 권한의 근거가 아니다. DEC-179의 일반 규칙(main 병합부터 발효)은 바뀌지 않는다. 효력은 이 기록의 dev 병합부터 생긴다. 다른 결정이나 계약 변경의 근거로 쓰지 않는다.

- **대상.** DEV 출시 시험을 준비하기 위해 이 DEC의 계약을 구현한 로그인 서버 코드.
- **적용 범위.** 구현 코드의 dev 병합까지만 허용한다. 부록 J.8의 "미발효 계약에 의존하는 코드의 병합·활성화 금지"는 이 병합에만 예외로 한다. CI와 독립 보안 검수 등 기존 병합 조건은 그대로다. Identity Lambda 배포와 가입 개방은 별도 승인이다. 일반 공개, PROD, main 발효는 포함하지 않는다. 응답 시간 측정 전에는 일반 가입을 열지 않는다는 출시 조건도 바뀌지 않는다.
- **만료 조건 (작성자 제안).** 다음 중 가장 먼저 온 때 끝난다: 이 계약의 main 발효, DEV 출시 시험 종료(RPL-547 판정 기록), Owner 철회. 만료 뒤에는 이 예외로 새 배포, 병합, 시험을 시작하지 않는다.
- **종료 절차 (작성자 제안).** (1) 가입이 닫혀 있고 연결 해제가 꺼져 있는지 확인한다. (2) 배포 SHA와 시험 결과를 기록한다. (3) 계약을 main에 발효할지 이전 버전으로 되돌릴지 Owner가 정한다. (4) 이 DEC에 종료를 기록한다. 일반 공개 전에는 main 발효와 예외 종결이 모두 끝나 있어야 한다(Owner 원문).

affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/decisions/decision-log.md]

---

## DEC-189 — 2026-12-23 탈퇴 계정과 이메일 미인증 계정을 정해진 조건과 절차로만 삭제할 수 있게 한다 (RPL-626)

**Status:** accepted_with_constraints (발효 승인과 구현 위임, Owner 2026-12-23). 발효는 main 병합 때다(DEC-179). 구현 완료가 아니다. 실제 계정 삭제, 권한 변경, 배포 승인이 아니다. 상태 행 삭제의 상한 130일은 DEC-194(2026-12-23)가 100일로 바꿨다.
**Owner / scope:** Dev AI 계정의 상태 행과 가입 정보 삭제, 백업 복원 뒤 재적용 (인증 계약 부록 N)
**Decision date:** 2026-12-23
**Approval source:** 2026-12-23 Owner 발효 승인과 서버 핵심 구현 위임(Main 세션 전달). 작성자는 Owner 원문을 직접 확인하지 않았다. 앞선 준비 지시: 2026-12-23 "탈퇴·미인증 계정 보존 계약의 준비를 계속한다".
Jira: RPL-626
관련: DEC-103, DEC-151, DEC-179, DEC-183
승인 범위: 부록 N 전체와 그 서버 구현.
제외 범위: 배포, 기능 활성화, 일반 가입 개방, 실제 계정 삭제, AWS·IAM 적용, PROD, `main` 승격. 각각 별도 승인이다. 보존 기간은 법률 검토 전 잠정값이다.
효력 시점: Owner 의 발효 승인은 2026-12-23 이고, 계약의 효력은 이 문서가 `main` 에 병합된 때 생긴다(DEC-179). `dev` 병합은 발효가 아니다. 구현 위임은 병합을 기다리지 않고 유효하지만, 이 계약에 의존하는 코드의 병합은 `main` 발효 또는 별도 Owner 예외 뒤에 한다.
결정: (1) 탈퇴한 계정은 모든 토큰의 최대 수명이 지난 뒤(잠정 91일) 상한(잠정 130일) 안에 상태 행을 삭제한다. (2) 이메일 미인증 계정은 활성화된 적이 없고 발급된 연결이 0건임을 확인한 뒤 가입 정보와 함께 삭제한다. (3) 계정 번호의 재사용 금지는 영구 보존이 아니라 무작위 생성 규칙으로 보장한다. (4) 계정 행이 없으면 모든 경로가 거부한다. (5) 복원하면 서비스를 열기 전에 삭제를 다시 적용하고, 이를 위해 최소한의 삭제 대장을 계정 저장소 밖에 둔다. (6) 삭제는 검수된 절차로만 한다. 운영자 절차는 건별로 승인받는다. 이메일 인증을 마치지 않은 가입은 7일(잠정) 뒤 전용 정리 작업이 같은 조건으로 지우며, 이 작업을 켜는 것은 별도 Owner 승인이다. (7) TTL 자동 삭제 금지는 유지한다.
유지: DEC-183 의 "사라진 기록은 계속 거부" 조건과 연결 해제 판정을 바꾸지 않는다. 삭제 도구는 동의, 발급 이력, Grant, 토큰 기록을 지우지 않는다. 로그인 묶음, 종결된 표식, 감사 행은 91일을 기다리지 않고 가입 정보 다음에 지운다(W5-1). 연령 확인과 약관 동의 기록은 가입 정보와 함께 지운다. `ttl` 이 없는 해제 요청 기록과 로그인 연결 기록은 하한 뒤에 지운다.
버린 안: 무기한 보존(필요가 끝난 정보가 계속 남음), TTL 자동 삭제(폐기 확인과 복원 재적용 없이 행이 사라질 수 있음), 연결 기록까지 즉시 삭제(해제 판정의 증거가 사라짐).
알려진 한계: 백업에는 삭제 뒤에도 보존 기간 동안 남는다. 동의와 Grant 기록은 기존 만료까지 남는다. 기간은 잠정값이며 법률 검토 전이다. 탈퇴한 계정의 로그인·감사 이력으로 과거 침해를 조사할 수 없다. Aurora 에 원천이 있는 계정은 다루지 않는다.
미정: 최종 기간, 접수부터 가입 정보 삭제까지의 처리 기한, 미인증 계정 7일의 최종값과 정리 작업의 구현 방식, 삭제 대장의 위치, 회수된 계정의 삭제 처리.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/architecture/backend-service-foundation/identity-dynamodb-transition-design.md, docs/decisions/decision-log.md]

---

## DEC-190 — 2026-12-23 Google 신규 가입은 서버가 연령 확인과 약관 동의를 받은 뒤에만 계정을 만든다 (RPL-557)

**Status:** accepted_with_constraints (발효 승인과 구현 위임, Owner 2026-12-23). 발효는 main 병합 때다(DEC-179). 구현 완료가 아니다. 배포, 기능 활성화 승인이 아니다.
**Owner / scope:** Dev AI Google·이메일 신규 가입과 기존 이용자의 약관 동의 (인증 계약 부록 O)
**Decision date:** 2026-12-23
**Approval source:** 2026-12-23 Owner 발효 승인과 서버 핵심 구현 위임(Main 세션 전달). 작성자는 Owner 원문을 직접 확인하지 않았다.
Jira: RPL-557
관련: ADR-0024, DEC-158, DEC-176, DEC-182, DEC-187
Owner 결정(요지): 신규 Google 가입은 계정 생성 전에 필수 연령 확인과 약관 동의를 받는다. 기존 Google 이용자는 유효한 기존 동의를 재사용한다. 이메일 일치만으로 계정을 자동 연결하지 않는다. 화면을 우회해도 서버가 필수 조건을 강제한다.
승인 범위: 부록 O 전체(이메일 가입에도 같은 서버 확인을 적용하는 O.8 포함), 약관 재동의를 거부한 Google 이용자의 해제 전용 권한(§10.2.b "새 인증 경로는 만들지 않는다"의 예외), 그 서버 구현. 해제 전용 권한으로는 로그인이나 다른 기능을 쓸 수 없다.
제외 범위: 배포, 기능 활성화, 일반 가입 개방, 실제 계정 삭제, AWS·IAM 적용, PROD, `main` 승격. 각각 별도 승인이다. 보존 기간은 법률 검토 전 잠정값이다.
효력 시점: Owner 의 발효 승인은 2026-12-23 이고, 계약의 효력은 이 문서가 `main` 에 병합된 때 생긴다(DEC-179). `dev` 병합은 발효가 아니다. 구현 위임은 병합을 기다리지 않고 유효하지만, 이 계약에 의존하는 코드의 병합은 `main` 발효 또는 별도 Owner 예외 뒤에 한다.
결정: (1) Google 인증 뒤 계정 대신 600초 동안 한 번만 쓸 수 있는 가입 대기를 만들고 브라우저에 묶는다. (2) 확인 요청에서 대기 소비, 계정 생성, 동의 기록을 한 트랜잭션으로 쓴다. (3) 재동의가 필요한 약관 변경만 다시 묻는다. 기록이 없는 기존 계정은 과거 동의를 추정하지 않고 다음 로그인 때 받는다. (4) 이메일 가입에도 같은 서버 확인을 적용한다(O.8). (5) 재동의를 거부해도 연결 해제는 할 수 있게 해제 전용 Access 를 둔다. 이 경로가 시험을 통과하기 전에는 재동의 강제를 켜지 않는다. (6) 해제 전용 Access 의 `aud` 는 `devai-identity-disconnect` 다(작성자가 정한 값).
DEC-158 과의 관계: 쿠키를 함께 보내는 요청(credentials)의 적용 경로를 부록 O 의 세 경로만큼 넓힌다. Origin 정확 일치와 별도 활성화 승인은 유지한다.
버린 안: 계정을 먼저 만들고 동의를 나중에 받기(동의 전에 계정과 개인정보가 남음), 화면에서만 확인(서버가 조건을 지키지 못함), 대기 정보를 서명 쿠키에만 두기(한 번만 쓰게 하려면 서버 기록이 따로 필요함).
알려진 한계: 확인 전 이탈하면 이메일과 Google 식별자가 정리될 때까지 짧게 남는다. 재동의가 필요해도 열려 있는 세션과 연결은 자동으로 끊지 않는다.
미정: 재동의 기준과 고지 기간, 동의 기록을 탈퇴 때 함께 지우는 것의 법률 검토, 이메일 이용자가 재동의하지 않고 연결을 끊는 방법.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/decisions/decision-log.md]

---

## DEC-191 — 2026-12-23 비밀번호 재설정은 이메일 코드로 본인을 확인하고, 바꾸는 순간 기존 세션과 AI 연결을 모두 무효로 한다 (RPL-631)

**Status:** accepted_with_constraints (발효 승인과 구현 위임, Owner 2026-12-23). 발효는 main 병합 때다(DEC-179). 구현 완료가 아니다. 배포, 기능 활성화 승인이 아니다.
**Owner / scope:** Dev AI 이메일·비밀번호 계정의 비밀번호 재설정 (인증 계약 부록 P)
**Decision date:** 2026-12-23
**Approval source:** 2026-12-23 Owner 발효 승인과 서버 핵심 구현 위임(Main 세션 전달). 작성자는 Owner 원문을 직접 확인하지 않았다.
Jira: RPL-631
관련: DEC-158, DEC-170, DEC-183, DEC-184, DEC-187
Owner 결정(요지): 비밀번호 재설정은 일반 Open Beta 공개 전 필수 기능이다. 기존 이메일 인증번호 기능을 재사용하되 용도, 만료, 시도 제한, 1회 사용, 세션 폐기, 계정 존재 노출 방지를 따로 설계한다. 실제 구현은 설계 승인과 명시적 구현 위임 뒤에 한다. 12월 24일 Owner 시험의 필수 조건이 아니다.
승인 범위: 부록 P 전체와 그 서버 구현.
제외 범위: 배포, 기능 활성화, 일반 가입 개방, 실제 계정 삭제, AWS·IAM 적용, PROD, `main` 승격. 각각 별도 승인이다. 보존 기간은 법률 검토 전 잠정값이다.
효력 시점: Owner 의 발효 승인은 2026-12-23 이고, 계약의 효력은 이 문서가 `main` 에 병합된 때 생긴다(DEC-179). `dev` 병합은 발효가 아니다. 구현 위임은 병합을 기다리지 않고 유효하지만, 이 계약에 의존하는 코드의 병합은 `main` 발효 또는 별도 Owner 예외 뒤에 한다.
결정: (1) 재설정 전용 코드와 횟수를 쓴다. (2) 계정의 종류와 관계없이 같은 응답과 시간을 준다. (3) 코드 소비, 비밀번호 교체, 두 폐기 마커 상향, 로그인 잠금 초기화, 감사를 한 트랜잭션으로 쓴다. (4) 외부 AI 연결도 함께 무효로 하고 새 동의로만 다시 연결한다. (5) 옛 비밀번호로 확인 중이던 로그인은 자격증명 버전으로 막는다. (6) 자동 로그인하지 않고 완료 메일을 보낸다. (7) 재설정 전의 동의로 만든 핸드오프와 Grant 발급도 폐기 마커로 거부한다. OAuth 서버의 이 변경을 재설정 기능보다 먼저 배포한다. (8) 코드 메일에 로그인 아이디를 함께 적는다. 아이디 찾기 기능 없이 다시 로그인할 수 있게 하기 위해서이며, 메일이 유출되면 아이디와 코드가 함께 드러난다. (9) 이미 발급된 웹 access 로는 재설정 뒤 새 연결 동의와 연결 해제를 할 수 없다. Dev AI Access 를 받는 모든 경로가 발급 시각을 폐기 마커와 비교한다(P.6).
버린 안: AI 연결 유지(원하지 않은 연결이 남을 수 있음), 유지 여부 선택(연결 목록이 없어 고르기 어려움), 메일 링크로 바로 변경(주소에 비밀값이 남고 메일 검사 도구가 링크를 열 수 있음).
알려진 한계: 이미 발급된 웹 access 는 최대 30분 남을 수 있다. 다른 사람이 이메일별 한도를 모두 쓰면 그날 재설정이 막힐 수 있다. 단순히 비밀번호를 잊은 이용자도 AI 를 다시 연결해야 한다. 메일함을 빼앗긴 경우는 막지 못하며 완료 메일도 같은 메일함으로 간다. 전체 메일 한도가 차면 모든 이용자의 재설정이 멈춘다. 폐기 마커는 계정 전체의 Snapshot 토큰에도 적용된다.
미정: 전체 메일 한도, 제한 값과 문구의 최종 확정.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/decisions/decision-log.md]

---

## DEC-187 — 2026-12-22 Google 간편 가입·로그인을 Open Beta 필수 범위로 두고, 연결 동의 전에는 서버가 검증한 최근 인증 증거를 요구한다 (RPL-557)

**Status:** accepted_with_constraints (발효 승인과 구현 위임, Owner 2026-12-23). 발효는 main 병합 때다(DEC-179). 구현 완료가 아니다. 배포, AWS 적용, 기능 플래그 활성화 승인이 아니다.
**Owner / scope:** Dev AI Google 로그인과 연결 동의 전 최근 로그인 확인 (인증 계약 부록 M, 부록 L·§10.2 연결)
**Decision date:** 2026-12-22
**Approval source:** 2026-12-22 Owner 결정(Main 세션 전달). 근거: [RPL-557 코멘트 12511](https://ranikunlabs.atlassian.net/browse/RPL-557?focusedCommentId=12511). 최근 인증 증거의 기준은 같은 날 뒤이은 Owner 결정이 정했다([RPL-557 코멘트 12516](https://ranikunlabs.atlassian.net/browse/RPL-557?focusedCommentId=12516)). 작성자는 Jira 원문을 직접 확인하지 않았다.
Jira: RPL-557
관련: DEC-168, DEC-176, DEC-179, DEC-182
Owner 결정(요지): Google 간편 가입·로그인을 유지하고 Google 사용자도 Claude를 연결할 수 있게 한다. 단순 계정 선택, 새 ID Token 발급, OAuth Callback 성공만으로 최근 재인증을 인정하는 방식은 승인하지 않는다. 비밀번호 재입력을 필수로 요구하지 않으며 패스키·생체인증 등 Google이 제공하는 인증 수단을 인정한다. 증거는 검증된 ID Token의 auth_time이고 허용 시간은 10분이다. Claude 연결 요청 1건에 결합하며 다른 요청에 재사용하지 못한다. 실제 재인증 증거를 검증할 수 없으면 Google 웹 로그인은 허용하되 Claude 연결 동의는 fail-closed한다. Google 정식 공개·검증이 auth_time의 필수 조건이라는 주장은 공식 문서와 실제 응답으로 재확인하며, 확인 전에는 계약을 확정하지 않는다.
구현 범위: IAM 최소 권한 정합, 최근 인증 검증, 동의 전 안전성, 감사 기록을 계약과 함께 보완한다. Owner는 이 범위의 서버 보강 구현을 명시적으로 위임했다. 기존 YOU-CORE 위임 경계를 유지하면서 계약 수정과 서버 보강을 진행한다. 활성화, AWS 적용, 배포는 별도 승인이다.
결정(세부 방식): (1) 연결용 최근 인증 시각은 Google이면 검증된 auth_time, 이메일이면 비밀번호 검증 시각이다. 콜백 시각으로 대체하지 않는다. auth_time이 없거나 오래되면 로그인은 성공시키고 연결용 증거만 비워 둔다. (2) 이메일과 Google 모두 로그인을 그 연결 요청(interactionUid)에 묶어 기록하고, 동의 토큰 발급과 확정에서 같은 연결 요청인지와 최근 인증 시각부터 10분(600초) 안인지를 각각 검사한다. 확정할 때 인증 증거의 사용 기록을 동의 토큰 소비와 한 트랜잭션으로 써서, 같은 증거를 다른 연결 요청에 쓰지 못하게 한다. (3) 토큰 갱신은 최근 인증 시각과 묶인 연결 요청을 바꾸지 않는다. (4) 감사 기록의 사건, 허용 필드, 금지 항목을 정한다. (5) state 소비는 기존 조건부 UpdateItem을 따르고 IAM은 넓히지 않는다. (6) 정지·회수된 인증 전 계정의 이메일 잠금은 인수하지 않는다. Google 로그인에는 아래 2026-12-23 예외가 (1)–(3)의 최근 인증 시각 판정을 대신한다.
DEC-168 과의 관계: Google 연결에서는 검증된 auth_time 이 10분 안이고 다른 연결 요청에 쓰이지 않았으면, 그 인증이 새 /authorize 보다 먼저 이뤄졌어도 최근 인증으로 인정한다. 이 범위에서 DEC-168 의 "새 /authorize 마다 재인증"을 좁힌다. Google 연결은 재인증 없이 M.7 연결 확인으로 동의할 수 있다. 새 Google 로그인과 명시적 동의는 연결마다 한다.
버린 안: 서버가 검증한 새 로그인 왕복이면 auth_time 없이도 연결을 허용하는 안(이전 추천안). 계정 선택, 새 ID Token, 콜백 성공은 사용자가 최근에 인증했다는 증거가 아니어서 Owner가 승인하지 않았다.
미확정(DEV 클라이언트 실측 전): auth_time 제공 조건, max_age 지원, Google 재인증을 강제할 수 있는지, 브랜드 검증만으로 Verified가 되는지. 공식 문서는 공개·검증·Session age claims 설정을 조건으로 적고 재인증 요청은 지원하지 않는다고 적는다. 상세는 부록 M.2와 M-T19에 있다.
`auth_time` 의 취급: 위 미확정 항목은 실측(M-T19)으로 계속 확인한다. 그 전에는 `auth_time` 을 요청하거나 판정에 쓰지 않는다. 출시 동작은 M.7 연결 확인만 쓰므로 이 실측은 M.7 의 발효 조건이 아니다. Google 기능 플래그는 OFF 로 둔다.
2026-12-23 발효 승인: 2026-12-23 Owner 발효 승인과 서버 핵심 구현 위임(Main 세션 전달). 작성자는 Owner 원문을 직접 확인하지 않았다.
승인 범위: 부록 M 전체. Google 로그인의 연결 전용 이메일 코드(M.7)와 DEC-168·위 Owner 결정의 "재인증 증거가 없으면 동의 거부"에 대한 예외, 그 서버 구현을 포함한다. 유효한 M.7 연결 확인이 있을 때만 동의할 수 있다. 서버가 로그인 방법을 기록하고, 확인과 동의 토큰 소비를 한 트랜잭션으로 검사한다. 인증 증거의 사용 기록은 비밀번호 로그인에만 쓴다.
제외 범위: 배포, 기능 활성화, 일반 가입 개방, 실제 계정 삭제, AWS·IAM 적용, PROD, `main` 승격. 각각 별도 승인이다. 보존 기간은 법률 검토 전 잠정값이다.
효력 시점: Owner 의 발효 승인은 2026-12-23 이고, 계약의 효력은 이 문서가 `main` 에 병합된 때 생긴다(DEC-179). `dev` 병합은 발효가 아니다. 구현 위임은 병합을 기다리지 않고 유효하지만, 이 계약에 의존하는 코드의 병합은 `main` 발효 또는 별도 Owner 예외 뒤에 한다.
병합 조건: 이 계약에 의존하는 코드는 main 발효 또는 별도 Owner 예외 전에는 병합하지 않는다(DEC-179).
알려진 한계: auth_time은 Google이 알려 준 시각이며, 브라우저에 남아 있는 Google 로그인의 보호 수준에 의존한다. M.7 이 활성화되기 전에는 Google 사용자는 웹만 쓴다. 연결 확인은 재인증이 아니며 Google 계정과 메일함의 보호 수준에 의존한다. 서비스가 Google 재인증을 강제할 방법은 확인되지 않았다.
affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/decisions/decision-log.md]

---

## DEC-번호 미정 — 2026-12-20 장기 목표를 전 서비스 Lambda + DynamoDB(S3)로 정하고, ECS·Aurora 제거는 실제 전환·복구 검증 뒤로 미룬다 (RPL-566)

**Status:** accepted (방향 결정, Owner 2026-12-20). 계약·설계 발효가 아니다. 제거·Cutover 일정은 별도 승인이다.
**DEC 번호:** 미정. dev 병합 직전에 다음 번호를 부여하고 이 제목과 Status 줄을 갱신한다. 번호를 확정하기 전에는 다른 DEC 번호를 빌려 쓰지 않는다.
**Owner / scope:** 장기 목표 아키텍처 방향 (Dev AI·Identity·Finance·Carelog 전 서비스)
**Decision date:** 2026-12-20
**Approval source:** Jira RPL-566 코멘트 11853 (Owner 2026-12-20 결정). 기록 링크는 dev 병합 시 갱신한다.
**Jira:** RPL-566

결정 내용:

- 장기 목표는 Dev AI·Identity·Finance·Carelog 전 서비스의 Lambda + DynamoDB 전환(S3)이다.
- S2(Carelog만 PostgreSQL)는 중간 단계이며 최종 목표가 아니다.
- ECS·Aurora 제거는 실제 전환·복구 검증 이후에만 한다. 검증 전 제거는 금지한다.
- PostgreSQL 논리 모델, 참조 스키마, 양방향 매핑 계약은 유지한다.
- Backend Foundation은 재사용 패키지 지향으로 본다. 게시 여부는 이 결정에 포함되지 않는다.
- 현재 All rights reserved를 유지한다. 게시·라이선스 변경은 별도 Owner 승인이다.

DEC-171과의 관계:

- DEC-171 "Aurora PostgreSQL은 제품별 비즈니스 데이터 중심 유지" 항목은 장기 목표 기준으로 부분 대체된다.
- 실제 검증 전에는 Aurora를 제거하지 않으므로 당분간 그 항목은 실제 운영 기준으로 유지된다.
- DEC-171의 나머지 본문(회원 SSOT, 공통 Identity 방향)은 그대로 유효하다.

ADR-0025 §2 항목 5와의 관계:

- ADR-0025 §2 항목 5("Finance·Carelog는 당분간 Aurora를 유지하고, 장기적으로 Aurora 의존을 줄인다, 별도 결정")의 장기 방향을 구체화한 후보다.
- ADR-0025 원문은 바꾸지 않는다. 이 DEC는 그 "별도 결정"의 방향 후보이며 ADR 상태(proposed)를 바꾸지 않는다.

설계 문서: docs/architecture/backend-service-foundation/serverless-platform-and-backend-foundation.md

affected_docs: [docs/decisions/decision-log.md, docs/architecture/backend-service-foundation/serverless-platform-and-backend-foundation.md]
planned_supersession: "DEC-171 — 장기 목표 기준으로 'Aurora는 제품별 비즈니스 데이터 중심 유지' 항목만 부분 대체. 실제 검증 전 제거 금지로 당분간 유지. 기록 병합 시 supersedes·superseded_by에 부분 대체임을 함께 적는다."

---

## DEC-185 — 2026-12-22 공통 Identity 저장소를 옮길 때 이메일 소유·제품 이용 자격·기존 세션을 다루는 방식을 정한다 (RPL-559)

**Status:** accepted (저장 방식, Owner 2026-12-22 결정). 계약 발효는 main 병합 때다(DEC-179). 실제 데이터 이전, DB 적용, 전환(Cutover), 배포, 인증 코드 병합의 승인이 아니다.
**Owner / scope:** Aurora의 Identity 데이터를 DynamoDB로 옮길 때의 저장 방식 세 가지(B-1, B-2, B-3)
**Decision date:** 2026-12-22
**Approval source:** 2026-12-22 Owner 결정(Main 세션 전달). 아래 결정 문장은 전달된 요지이며 Owner 원문 인용이 아니다. 티켓: [RPL-559](https://ranikunlabs.atlassian.net/browse/RPL-559) (공통 Identity DynamoDB 전환).
Jira: RPL-559
관련: DEC-120, DEC-171, DEC-178, DEC-179, DEC-182

해결할 문제: 저장소를 옮기면 이메일의 주인, 제품을 쓸 자격, 로그인 상태를 새 저장소에서 어떻게 둘지 먼저 정해야 한다. 정하지 않으면 이전 도구와 인증 코드가 서로 다른 기준으로 만들어진다.

결정:

- **B-1 이메일 소유.** 이메일 소유가 확인되지 않은 이전 계정에는 표식을 둔다. 이메일 가입과 Google 가입 양쪽에서 이 표식을 검사한다. 재인증 흐름은 전환 전에 확정한다.
- **B-2 제품 이용 자격.** 제품 이용 자격은 계정 항목 아래에 제품별 자격 항목으로 저장한다. 제품 연결 항목은 제품 식별자를 연결하는 데만 쓴다. 계약 개정을 코드보다 먼저 한다.
  - 계약에 따른 설명(Owner 결정 문장이 아님):
    - 이번 대상은 Finance 이용 자격이다. Dev AI 자격은 기존 위치에 그대로 둔다.
    - DEC-120은 예외를 Dev AI 자격 하나로 한정했다. 여기에 Finance 이용 가능 여부 하나를 더하는 부분 대체다.
    - 역할과 온보딩 등 제품 안의 권한과 상태는 제품이 계속 소유한다.
- **B-3 기존 세션.** 기존 세션은 옮기지 않는다. 사용자는 다시 로그인한다.

승인하지 않은 것 (세 결정 모두 같다):

- 실제 데이터 이전과 DB 적용.
- 전환과 배포.
- 인증 코드 병합.

각각 별도 Owner 승인이 필요하다.

결정하지 않은 것:

- 재인증 흐름의 내용. 전환 전에 확정한다.
- 전환 일정과 롤백 보관 기간.

상세 규칙의 위치: 저장 계약은 에픽 브랜치 `epic/RPL-559-identity-dynamodb`를 대상으로 준비 중이며 dev에는 아직 없다. 그래서 이 기록은 그 문서를 링크하지 않는다. 계약이 dev에 병합되면 링크를 추가한다.

affected_docs: [docs/decisions/decision-log.md]
partial_supersedes:
  - DEC-120 (예외 대상을 Dev AI 자격 하나로 한정한 부분만. 나머지는 유효)

---

## DEC-188 — 2026-12-23 Finance(현재 PostgreSQL을 쓰는 저널과 회고)와 Carelog 제품 데이터를 DynamoDB로 옮기는 설계 방향을 승인하고, Identity 제품 연결은 Finance부터 한다 (RPL-566)

**Status:** accepted_with_constraints (설계 방향, Owner 2026-12-23 승인). 발효는 main 병합 때다(DEC-179). 구현 완료, 코드 병합, 배포, 데이터 전환, 비용 절감을 뜻하지 않는다. AWS Apply, DB 전환(Cutover), 실제 데이터 삭제, 운영 배포는 승인하지 않았다.
**Owner / scope:** 전 서비스 서버리스 전환 중 Finance(현재 PostgreSQL을 쓰는 저널과 회고), Carelog 제품 데이터, Identity 제품 연결 순서, Core V4~V6 보류
**Decision date:** 2026-12-23
**Approval source:** 2026-12-23 Owner 결정. 원문: [RPL-566 코멘트 12562](https://ranikunlabs.atlassian.net/browse/RPL-566?focusedCommentId=12562) (전 서비스 서버리스 전환). "결정"은 원문을 정리한 것이고, "제안"은 Owner가 아직 확인하지 않은 작성 측 안이다.
Jira: RPL-566 (관련 RPL-607, RPL-424, RPL-564, RPL-548)
관련: DEC-108, DEC-117, DEC-151, DEC-171, DEC-178, DEC-179, DEC-185, DEC-186, "DEC-번호 미정 — 2026-12-20 장기 목표"(RPL-566)

해결할 문제: 장기 목표는 모든 서비스를 Lambda와 DynamoDB로 옮기는 것이다. 제품별로 무엇을 먼저 옮기고, 실제 실행 승인과 설계 승인을 어떻게 나누는지가 정해져 있지 않았다.

결정:

1. **Finance(현재 PostgreSQL을 쓰는 저널과 회고)**
   - DynamoDB 전환 설계를 승인한다. 기존 DEV 설정을 다시 쓴다.
   - 쓰기 상한 100, AWS 소유 키, 35일 복구, 삭제 방지는 아직 확정이 아니다. 처리량, 비용, 복구 요구와 대조한 뒤 확정한다.
2. **Carelog 제품 데이터**
   - DynamoDB 전환과 Carelog 전용 암호화 키 사용을 승인한다.
   - 고객 이름·메모·일정·일지의 암호화 범위와 검색·조회·수정·삭제 영향을 검토한다.
   - 계정 표 5개(`platform_accounts`, `password_credentials`, `external_identities`, `refresh_token`, `product_clients`)를 PostgreSQL에 두는 것이 임시 단계인지 최종 구조인지 명확히 한다. Aurora 완전 제거 목표와 충돌하면 최종 제거 조건과 후속 전환 계획을 제시한다. 이 요구에 대한 답은 아래 "제안"이다.
   - 고객 데이터 유무를 확인한 것만으로 기존 데이터를 삭제하지 않는다.
3. **Identity 제품 연결**
   - Finance를 먼저 연결하고 Carelog를 다음에 연결한다. 설계 문서 O-2의 범위 질문 중 제품 연결 순서만 정한다. 별도 epic으로 할지는 정하지 않았다.
   - 에픽 → dev 승인 경계는 그대로 둔다.
4. **Core V4~V6**
   - 적용은 계속 보류하고 배포 보호 장치를 유지한다.
   - 실제 DB Migration 상태를 읽기 전용으로 확인하고 전환 및 롤백에 필요한 변경을 구분한다.
   - Dev AI 최초 실사용을 Core 배포에 묶지 않는다.

제안 (Owner 확인 대기. 결정이 아니다):

- 계정 표 5개를 PostgreSQL에 두는 것은 임시 단계로 본다. 최종 구조가 아니다.
- Carelog의 Aurora 최종 제거 조건은 아래 여섯 가지를 모두 충족하는 것으로 한다.
  - Identity의 Carelog 연결이 끝났다.
  - 기존 로컬 매니저 이전이 끝났다.
  - 인증 요청이 모두 플랫폼으로 간다.
  - 관찰 기간이 지났다.
  - 백업이 있고, 복원되는 것을 확인했다.
  - 별도 Owner 승인을 받았다.

승인하지 않은 것:

- AWS Apply.
- DB 전환(Cutover).
- 실제 데이터 삭제.
- 운영 배포.

DEC-151과의 관계 (부분 대체):

- 대체: "Finance·Carelog는 당분간 Aurora 유지" 중 Finance(현재 PostgreSQL을 쓰는 저널과 회고)와 Carelog 제품 데이터의 목표 저장소. DynamoDB 전환을 설계 방향으로 한다.
- 유지: 실제 전환 전까지 두 제품의 운영은 Aurora 그대로다. 현재 PostgreSQL을 쓰는 다른 Finance 영역은 없다. DEC-151의 나머지 항목도 그대로다.

DEC-171과의 관계 (부분 대체):

- 대체: "Aurora PostgreSQL은 제품별 비즈니스 데이터 중심으로 유지한다" 중 Finance(현재 PostgreSQL을 쓰는 저널과 회고)와 Carelog 제품 데이터의 목표 저장소.
- 유지: 실제 전환 전까지의 운영 기준, 회원 데이터 정본 통합, 공통 Identity 방향.

DEC-108·DEC-117과의 관계 (대체 없음):

- 두 기록의 KMS 키 개수는 Platform V2 인증 범위의 결정이다. 그 범위의 키는 Snapshot용 1개로 유지한다.
- Carelog 전용 키는 Carelog 제품 데이터용이다. 플랫폼 인증 키와 별도이고, 그 개수에 넣지 않는다.

그 밖의 관계:

- 2026-12-20 장기 목표 기록(RPL-566)을 제품별로 구체화한다. "실제 전환·복구 검증 전 제거 금지"는 그대로다.
- [공통 서버리스 설계 문서](../architecture/backend-service-foundation/serverless-platform-and-backend-foundation.md)의 M4 측정 Gate는 그대로 유지한다.
- DEC-178의 에픽 → dev 별도 승인과 DEC-186의 병합 경계는 바뀌지 않는다.
- ADR-0025와 ADR-0026의 본문, 상태, 발효 조건은 바꾸지 않는다.

결정하지 않은 것:

- 위 Finance 설정 네 가지의 확정 값.
- Carelog의 암호화 대상 범위와 키 관리 방식. 위 검토 뒤에 정한다.
- Carelog 계정 표의 최종 위치와 Aurora 최종 제거 조건. 위 제안을 Owner가 확인한 뒤에 정한다.
- 로그인 때 Carelog 클레임 호출을 유지할지(설계 문서의 O-6). 추천안은 유지다. Owner 원문에 별도 언급이 없고, 이 기록에 추천안을 바꾸는 결정은 없다.
- 관찰 기간의 길이, 전환 일정, 제거 일정.
- V4~V6의 적용 시점과 방식.

위 O-2와 O-6은 Identity 전체 이관 문서의 번호다. 인증 계약의 O-2·O-6과 다른 항목이다. 이 문서는 에픽 브랜치 `epic/RPL-559-identity-dynamodb`에 있고 dev에는 아직 없다. 그래서 링크하지 않는다.

affected_docs: [docs/decisions/decision-log.md]
partial_supersedes:
  - DEC-151 (Finance(현재 PostgreSQL을 쓰는 저널과 회고)와 Carelog 제품 데이터의 목표 저장소만. 실제 전환 전 운영은 유지)
  - DEC-171 (Finance(현재 PostgreSQL을 쓰는 저널과 회고)와 Carelog 제품 데이터의 목표 저장소만. 나머지는 유효)

---

## DEC-192 — 2026-12-23 Finance·Carelog의 DynamoDB 전환을 Dev AI 출시 뒤로 미루지 않고, 출시 전에 저장소 구조와 Identity 의존성을 정리한다 (RPL-566)

**Status:** accepted_with_constraints (우선순위와 전환 원칙, Owner 2026-12-23 결정). 발효는 main 병합 때다(DEC-179). 구현 완료나 실행 승인이 아니다. AWS Apply, DB Cutover, 데이터 삭제, Aurora 제거는 승인하지 않았다.
**Owner / scope:** Finance·Carelog 저장소 전환의 시점과 원칙, Carelog 계정 표의 최종 제거 범위
**Decision date:** 2026-12-23
**Approval source:** 2026-12-23 Owner 결정(Main 세션 전달). 원문: [RPL-566 코멘트 12587](https://ranikunlabs.atlassian.net/browse/RPL-566?focusedCommentId=12587) (전 서비스 서버리스 전환). 우선순위 결정은 요지만 적는다. 아래 전환 원칙과 실행 승인 문장은 전달받은 원문 그대로다.
Jira: RPL-566
관련: DEC-151, DEC-171, DEC-178, DEC-179, DEC-186, DEC-188, ADR-0026, ADR-0027

해결할 문제: 저장소 구조와 로그인 의존은 늦게 바꿀수록 어렵다. 전환 시점과, 옮길 데이터가 없을 때 무엇을 생략할 수 있는지를 정해야 한다.

결정:

- 데이터 이전 위험을 이유로 Finance·Carelog의 DynamoDB 전환을 Dev AI 출시 뒤로 미루지 않는다.
- 출시 전에 저장소 구조와 Identity 의존성을 정리하는 쪽으로 우선순위를 바꾼다.

전환 원칙 (Owner 원문):

> 1. 실제 DB 데이터와 시스템 초기화 데이터를 구분한다.
> 2. 보존할 데이터가 없음을 확인하면 불필요한 Migration 프로그램은 만들지 않는다.
> 3. 기존 PostgreSQL과 DynamoDB를 장기간 이중 운영하는 과설계를 피한다.
> 4. 신규 저장소 기준으로 기능·인증·권한·암호화·복구 계약을 검증한다.
> 5. Carelog 계정 표 5개도 최종 PostgreSQL 제거 범위에 포함해 설계한다.
> 6. Core를 포함한 모든 Aurora 의존성을 확인한다.
> 7. Dev AI 출시 작업을 차단하지 않도록 저장소·브랜치·배포 범위를 분리한다.
> 8. 비용 절감보다 출시 전 운영 구조 단순화와 Cold Start 개선을 목표로 한다.

실행 승인 (Owner 원문):

> 실제 AWS Apply, DB Cutover, 데이터 삭제, Aurora 제거는 정확한 변경 계획과 검증 결과를 제출한 뒤 별도 Owner 승인으로 실행한다.

작성 측 정리 (Owner 원문이 아니다):

- 보존 대상 데이터가 있는지는 이 기록으로 단정하지 않는다. Owner가 밝힌 전제는 Jira 원문에 있다. 환경별 확인은 원칙 2에 따라 절차로 한다.

앞선 지시와의 관계:

- 전환을 Dev AI 출시 뒤로 미룬다는 앞선 지시는 이 결정이 대체한다. 두 지시가 다르면 뒤에 한 이 결정을 따른다.

DEC-188과의 관계 (부분 대체):

- 바뀐 것: DEC-188에서 제안이던 "계정 표 5개를 PostgreSQL에 두는 것은 최종 구조가 아니다"는 이제 Owner 결정이다. 계정 표 5개는 최종 PostgreSQL 제거 설계 범위에 들어간다.
- 그대로인 것: Aurora 최종 제거 조건 6개는 여전히 제안이다(Owner 확인 대기).
- 그대로인 것: "고객 데이터 유무를 확인한 것만으로 기존 데이터를 삭제하지 않는다". 보존할 데이터가 없다는 확인은 이전 프로그램을 만들지 않는 근거이지 삭제 승인이 아니다.

그대로 유지 (이 DEC로 바꾸지 않는다):

- DEC-178의 `epic/RPL-559-identity-dynamodb` → dev 병합 조건(V0.1 출시 이후 별도 승인)과 Identity의 Cutover 시점.
- DEC-171의 시점(DEC-178이 부분 대체한 상태)도 그대로다.
- DEC-188의 Core V4~V6 적용 보류와 M4 측정 Gate.
- 2026-12-20 장기 목표 기록의 "실제 전환·복구 검증 전 제거 금지".
- ADR-0027은 발효 전이다. 발효 전에는 제품 앱을 Outbox·알림에 연결하지 않는다.

결정하지 않은 것:

- 실제 전환일과 Aurora 제거 일정.
- Aurora 최종 제거 조건 6개의 확정.
- 에픽 → dev 병합 시점(DEC-178)을 앞당길지. 이 결정으로 자동으로 바뀌지 않는다. 정해지기 전에는 Carelog 계정 표 제거를 끝낼 수 없다.

세부 기준: [출시 전 전환 기준](../architecture/backend-service-foundation/serverless-platform-and-backend-foundation.md) §3.11

affected_docs: [docs/decisions/decision-log.md, docs/architecture/backend-service-foundation/serverless-platform-and-backend-foundation.md]
partial_supersedes:
  - DEC-188 (Carelog 계정 표 5개의 최종 위치를 제안·미결정으로 둔 부분만. 제거 조건 6개는 제안 그대로)

---

## DEC-193 — 2026-12-23 Dev AI 인증 계약 A1~A23의 정식 발효일은 main 병합일로 하고, 2026-12-18은 Owner 계약 승인일로 기록한다 (RPL-294, RPL-446)

**Status:** accepted_with_constraints (Owner 2026-12-23 승인). DEC-170의 발효 시점만 부분 대체한다. A1~A23은 아직 정식 발효 전이다. main 승격, PROD 배포, 공개 가입, 운영 인증 활성화의 승인이 아니다.
**Owner / scope:** Dev AI 인증 계약 A1~A23(DEC-170)의 발효 시점과, 정식 발효 전 DEV에서의 효력
**Decision date:** 2026-12-23
**Approval source:** 2026-12-23 Owner 승인(Main 세션 전달). 원문은 아래에 그대로 적는다. 근거 링크: [RPL-446 코멘트 12629](https://ranikunlabs.atlassian.net/browse/RPL-446?focusedCommentId=12629) (Main이 Owner 원문을 옮긴 기록).
Jira: RPL-294 (관련 RPL-446)
관련: DEC-148, DEC-169, DEC-170, DEC-179

해결할 문제: DEC-170은 계약을 2026-12-18에 발효했다고 적었다. DEC-148과 DEC-179는 main 병합을 발효 시점으로 정한다. A1~A23 개정 내용은 아직 main에 없어서, 같은 계약이 문서에 따라 발효됨과 발효 전으로 다르게 읽혔다.

Owner 원문:

> DEC-170의 A1~A23 내용 승인은 유지한다.

> 2026-12-18은 Owner 계약 승인일로 기록한다.

> 정식 발효일은 해당 계약의 실제 main 병합일로 한다.

> 12월 18일부터 정식 발효 전까지 승인된 범위의 DEV 구현·시험 근거로 인정한다.

> 기존 DEC-170을 수정하지 않고 새 결정으로 발효 시점만 부분 대체한다.

> 계약 본문, 승인 묶음, 로드맵, 계약 목록의 상태 표현을 일치시킨다.

> 기존 DEV 작업 중 실제 의존 범위와 운영 반영 여부를 확인한다. 과거 위반이나 PROD 적용을 포괄적으로 추인하지 않는다.

> 소급 발효하지 않는다. 이 결정은 main 승격, PROD 배포, 공개 가입, 운영 인증 활성화를 승인하는 것이 아니다.

결정:

- A1~A23의 내용 승인과 DEC-170의 조건은 그대로 유효하다.
- 2026-12-18은 Owner 계약 승인일이다. 정식 발효일이 아니다.
- 정식 발효일은 A1~A23 개정 내용이 포함된 계약이 실제로 main에 병합된 날이다. 아직 정해지지 않았다. 소급하지 않는다.
- 2026-12-18부터 정식 발효 전까지 A1~A23은 승인된 범위의 DEV 구현·시험 근거로만 쓴다.

문서 읽는 법 (작성 측 정리, Owner 원문이 아니다):

- 계약과 승인 묶음에 남은 `발효(DEC-170, 2026-12-18)` 표기는 "Owner 승인(2026-12-18), 정식 발효 전"으로 읽는다. 블록마다 고치지 않고 계약 머리의 "발효 상태" 항목 한 곳에서 이 규칙을 정한다.
- DEV 근거 인정은 A1~A23에만 적용한다. DEC-182·183·184 같은 뒤의 개정과 부록 L은 각자의 결정을 따른다.
- 이 인정은 개별 작업의 병합·배포·활성화 승인이나 검수를 대신하지 않는다.
- 계약 부록 J.8의 "미발효 계약에 의존하는 코드의 병합·활성화는 금지다"는 그대로다. 정식 발효 전에 병합하거나 활성화하려면 기존처럼 별도 Owner 예외가 필요하다.
- 계약의 "발효 순서(MUST)" 항목에 있는 "발효 전에는 구현하지 않는다"는 그대로 두되, A1~A23의 승인된 범위에서 하는 DEV 구현·시험은 이 결정의 인정에 따라 할 수 있다. 병합과 활성화는 위 줄을 따른다.

발효일 기록 절차 (작성 측 정리):

- 기록(2026-12-23): 정식 발효일은 2026-12-23이다. 병합 시각과 Merge SHA는 DEC-194의 "발효 기록"에 적었다.
- 별도로 승인된 main 승격에서 A1~A23 개정 내용이 포함된 계약이 병합되면, GitHub의 실제 병합 시각을 확인해 후속 기록 PR로 계약 머리, 승인 묶음, 계약 목록, 로드맵에 적는다. 그 전에는 예상 날짜를 적지 않는다.

별도 확인:

- 2026-12-18 이후 A1~A23에 의존한 DEV 작업의 실제 범위와 운영 반영 여부는 별도 확인한다. 이 기록은 그 결과를 단정하지 않는다.

DEC-170과의 관계 (부분 대체):

- 대체: 제목과 Status, 결정 첫 항목이 정한 발효 시점(2026-12-18)만.
- 유지: 내용 승인, 발효 대상 내용 SHA, 조건, 결정하지 않은 것. DEC-170 본문은 고치지 않는다.

affected_docs: [docs/decisions/decision-log.md, docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/contracts/backend-service-foundation/devai-v01-activation-bundle.md, docs/contracts/backend-service-foundation/README.md, docs/architecture/backend-service-foundation/serverless-platform-and-backend-foundation.md]
partial_supersedes:
  - DEC-170 (발효 시점만. A1~A23의 내용 승인과 조건은 유효)

---

## DEC-194 — 2026-12-23 인증 계약은 다섯 규칙을 포함해 main에서 발효하되 예외는 검증을 기록한 뒤에만 효력을 갖고, 탈퇴 계정의 최소 보안 기록은 100일 안에 지운다 (RPL-557, RPL-626)

**Status:** accepted_with_constraints (Owner 2026-12-23 승인). 계약의 효력은 main 병합 때 생긴다(DEC-179). 실제 main 병합, 서버 코드 병합, AWS 변경, 운영 승격, 가입 활성화, 실제 계정 삭제의 승인이 아니다.
**Owner / scope:** Dev AI 인증 계약의 main 발효 범위, 공개 가입의 이용 자격, 부록 N의 보존 상한
**Decision date:** 2026-12-23
**Approval source:** 2026-12-23 Owner 결정(Main 세션 전달). 발효 범위, 예외, 공개 가입의 근거: [RPL-557 코멘트 12666](https://ranikunlabs.atlassian.net/browse/RPL-557?focusedCommentId=12666). 보존 상한 100일의 근거: [RPL-626 코멘트 12673](https://ranikunlabs.atlassian.net/browse/RPL-626?focusedCommentId=12673). 작성자는 코멘트 원문을 직접 확인하지 않았다.
Jira: RPL-557, RPL-626 (관련 RPL-446, RPL-447, RPL-448, RPL-450)
관련: DEC-133, DEC-150, DEC-170, DEC-179, DEC-182, DEC-189, DEC-193

해결할 문제: 계약 파일에는 승인된 규칙과 아직 확인되지 않은 규칙이 함께 있다. 그대로 main에 올리면 확인되지 않은 규칙까지 발효로 읽힌다. 탈퇴 계정의 보존 상한에는 필요하지 않은 백업 기간이 들어 있었다.

Owner 원문 (발췌, Main 세션 전달분):

> 기존 계약의 보안 보장을 약화시키는 변경은 승인하지 않는다.

> URL을 통한 1회용 연결값 전달을 조건부 승인한다.

> 일정한 시계 오차를 직접 탐지할 수 없다는 잔여 위험을 계약에 명시한다.

> 10분 30회는 초기 운영값 후보로 수용한다.

> 프록시 영구 금지 계약은 만들지 않는다.

> DEV 서버는 공개 가입 조건을 충족한 뒤 상시 개방한다.

결정:

- **발효 범위.** 로그인 후 Claude 연결 복귀, 연결 해제 후 재동의, 해제 화면의 로그인 확인은 main 병합 때 발효한다.
- **URL 1회용 연결값.** 일곱 조건으로 승인한다. 유효기간 60초, 원자적 1회 소비, 브라우저와 인증 거래 결합, Access·Refresh Token의 URL 전달 금지, Referrer·로그 유출 방지, 소비 뒤 URL 정리, 탈취·재사용·다른 브라우저 사용 거부 검증.
- **서버 시계.** 역행, 급변, 읽기 실패를 거부하고 토큰 만료, 폐기, 동의 시각의 안전성을 검증한다. 일정한 오차를 직접 탐지할 수 없는 위험은 남는다.
- **주소별 요청 제한.** 10분 30회는 초기 운영값 후보로 수용한다. 이메일별 제한, 발송 한도, 남용 방지 장치는 유지한다. 프록시를 도입하면 신뢰 경계와 클라이언트 IP 판별을 다시 검증한 뒤 적용한다.
- **공개 가입.** 조건을 충족한 뒤 상시 개방한다. 시간 제한, 승인제, 초대, 허용 목록을 두지 않는다. DEC-133은 공개 전 순서 규칙으로 읽고, 공개 뒤에는 인증을 마친 모든 가입자가 DEC-182에 따라 이용 자격을 받는다.
- **보존 상한 100일.** 탈퇴 계정의 최소 보안 기록은 탈퇴 뒤 91일부터 100일 안에 지운다. 가입 정보는 그보다 먼저 지운다.
  - 하한 91일은 유지한다. 동의 재사용 8시간, refresh 절대 수명 90일, 시계 오차 10초를 더해 날 단위로 올린 값이다.
  - 여유는 9일이다. 백업 35일은 복원 때 다시 지우므로 더하지 않는다.
  - 100일을 넘으면 Owner에게 알린다. 막힌 이유가 풀리는 날 바로 지우며 그때까지 차단을 유지한다.
  - 법률 검토 전 잠정값이다. 확정값이 아니다.

문서 읽는 법 (작성 측 정리, Owner 원문이 아니다):

- URL 1회용 연결값, 동의 변경 판정, 시계 판독, 주소별 요청 제한은 계약 머리의 검증 기록이 모두 채워진 뒤에만 발효한다. 그 전에는 main의 옛 문장이 유효하다. 기록은 고정 HEAD의 구현과 독립 검수로 채우며, 코드의 병합과 배포는 조건이 아니다. 2026-12-23에 네 묶음의 기록을 모두 채웠으므로 네 묶음은 main 병합 때 발효한다.
- 서버와 화면 기록의 기준은 platform-services `4397b86763a1aa8a523ba7c56dff3e30aad95406`와 oh-my-ai-fe `e4702adc7099358e49379bba45b7b42ff8872370`이며, 둘 다 2026-12-23 독립 검수 MERGE_READY(gate)다.
- 동의 확정과 폐기가 겹칠 때 동의 시각과 폐기 시각의 순서는 서버 시각 차이와 폐기 기록 지연의 합이 5초 이내라는 전제에서 성립한다. 실제 시각 차이는 측정하지 않았다(NOT_RUN). Owner가 수용한 것은 일정한 시계 오차를 직접 탐지하지 못한다는 위험이다. 5초 전제는 검수에서 더 정확히 정리한 조건이다. main 병합을 요청할 때 Owner에게 알렸고 Owner가 PR #185를 병합했다. 5초 전제만 따로 승인한 기록은 없다.
- 동의 변경 판정에 10초 여유를 더한 것은 Owner 조건(보장 약화 불가)에 맞추기 위한 Main 결정이다. RPL-447 코멘트 11621·11622의 "시계 오차 조건을 쓰지 않는다"를 이 판정에 한해 바꾼다. 거부를 늘리는 변경이다.
- 10분 30회는 가입과 인증 메일 요청에 적용한다. 비밀번호 재설정 한도는 바꾸지 않는다.
- "소비 뒤 URL 정리"는 성공했을 때 연결값이 없는 주소로 이동하는 것으로 읽는다. 실패하면 이동하지 않으며, 주소에 남는 값은 이미 소비됐거나 60초 안에 만료된다.
- 100일을 넘은 계정은 막힌 이유를 매주 다시 확인한다.
- 삭제 대장의 계정 번호는 마지막 삭제 뒤 40일 둔다. 100일 안에 지우고 복원이 없을 때 계정 번호가 사라지는 가장 늦은 날은 140일이다.
- DEC-182와 DEC-183의 "작성자 제안" 값은 이번 승인에 따로 포함됐다고 보지 않는다.

발효 기록 (작성 측, GitHub에서 확인한 사실):

- [PR #184](https://github.com/ranikun-labs/harness-foundation-docs/pull/184): 2026-12-23T06:36:28Z에 dev 병합, `e2e9124fde4bee5df07887ef15d2f6d937c4461b`.
- [PR #185](https://github.com/ranikun-labs/harness-foundation-docs/pull/185): 2026-12-23T06:36:30Z에 main 병합, `11bcd778709b808923294674f290b4a25a6db2aa`. 계약의 정식 발효 시각이다.
- 병합된 계약과 승인 묶음은 검수한 HEAD(`c0c8cbf436931a1f3d64ac91d12f91ce0c250153`)의 내용과 같다.
- 계약 머리의 "발효하지 않는다" 항목은 이 병합으로 발효하지 않았다. 서버 병합, 배포, 가입 활성화, 실제 계정 삭제는 각각 별도 승인이다.

DEC-189와의 관계 (부분 대체):

- 대체: 상한 잠정 130일. 100일로 바꾼다.
- 유지: 하한 91일과 나머지 전부.

DEC-182와의 관계 (대체 없음):

- "Owner 병합 때 확인할 항목" 가운데 DEC-133 읽는 법이 확인됐다. 시험 창의 남은 위험 수용은 이 결정에 넣지 않는다.

결정하지 않은 것:

- 보존 기간의 최종값과 법률 검토.
- 실제 가입 활성화 시점.

affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/contracts/backend-service-foundation/devai-v01-activation-bundle.md, docs/contracts/backend-service-foundation/README.md, docs/architecture/backend-service-foundation/serverless-platform-and-backend-foundation.md, docs/decisions/decision-log.md]
partial_supersedes:
  - DEC-189 (상태 행 삭제 상한만. 나머지는 유효)

---

## DEC-197 — V0.1은 최소 조건만 확인하고 실제 DEV에 열어 같은 날 확인하며, 문제가 있으면 그 기능을 바로 끈다 (RPL-557, RPL-446)

**Status:** Owner가 인증 계약 부록 S를 main에 병합하면 결정 1~5의 승인과 발효가 함께 된다. 결정 6(Google)은 새 Owner 결정이 필요하며 병합만으로 승인되지 않는다. 병합 전에는 효력이 없다. 다르게 정하면 병합하지 않고 먼저 고친다.
**Owner / scope:** Dev AI V0.1의 활성화 조건 (인증 계약 부록 S)
**Decision date:** 부록 S가 main에 병합된 날
**Approval source:** Owner의 main 병합. dev 병합은 승인이 아니다. 방향은 2026-12-23 Owner의 출시 전략 변경 결정이다(Main 세션 전달).
Jira: RPL-557, RPL-446 (관련 RPL-447, RPL-448, RPL-450, RPL-619, RPL-631)
관련: DEC-132, DEC-133, DEC-135, DEC-168, DEC-181, DEC-182, DEC-183, DEC-187, DEC-194

해결할 문제: 모든 시험을 미리 끝내야 열 수 있어 DEV Open Beta가 실제 이용으로 넘어가지 못한다.

방향: 일시적인 기능 오류, 화면 결함, 중단, 재배포는 감수한다. 인증 우회, 타인 계정 접근, 개인정보·토큰 유출, 복구할 수 없는 데이터 손실은 허용하지 않는다.

결정:

1. 여는 조건을 부록 S.3의 "켜기 전"과 "켠 직후"로 줄인다. 기존 시험 목록은 배포 커밋의 자동 시험으로 갈음하고, Snapshot의 조건은 Snapshot을 켜기 전으로 옮긴다.
2. P1·P2의 잔여 위험을 V0.1에만 수용한다. 강제 상한의 확인이 조건이고 실측은 켠 뒤 1일과 7일에 한다. 실측 증거까지 확인한 뒤 수용한다는 같은 날 앞선 Owner 결정을 바꾼다.
3. 지정 시험 계정은 공개 전에 실제 Claude로 연결해 시험한다(부록 S.5).
4. 비밀번호 재설정의 실제 확인은 켠 직후에, 응답 시간 측정은 켠 뒤 7일 안에 한다.
5. 복원 연습을 켠 뒤 30일 안에 한다. 준비 상태(2026-12-23): 핵심 표 4개의 시점 복구 35일과 삭제 방지 켜짐, 실제 복원 NOT_RUN, 복구 시간 UNKNOWN.
6. **새 Owner 결정 필요.** Google을 전체 공개와 함께 켜고 켠 직후 Owner의 Google 계정으로 확인하며, 실패하면 끈다. 서버가 지정 계정만 미리 허용하는 제한 없이는 시험하지 않는다는 같은 날 앞선 Owner 결정을 바꾼다. 따로 승인한 기록이 남기 전에는 Google을 켜지 않고 이메일과 Claude를 먼저 연다.

승인되지 않는 것: 시험 환경의 생성과 시험 시작, 배포, AWS 적용, 기능 활성화, 공개 가입, 계정 삭제. 각각 별도 승인이다.

달라지는 보장은 부록 S.6에 있다. 매 요청의 토큰과 계정 상태 확인, PKCE, 이메일이 같다는 이유의 자동 연결 금지, 명시적 동의, 폐기한 토큰의 거부, 비밀값 보호는 약화하지 않는다.

기존 결정과의 관계 (부록 S가 발효하면 부분 대체하고, 그 전에는 모두 그대로 유효하다):

- DEC-132·DEC-133·DEC-135: 시험의 시점과 증거만 바꾼다.
- DEC-181: 같은 커밋의 허용 목록 시험 결과를 연결 해제를 켜는 증거로 인정한다. 격리 조건과 `all`의 별도 승인은 유지한다.
- DEC-187과 계약 M.7.6: 결정 6이 승인된 경우에만 실제 확인을 켠 직후로 옮긴다.
- 부록 S.7에 적지 않은 본문 문장은 그대로 유효하다.

affected_docs: [docs/contracts/backend-service-foundation/platform-v2-auth-contract.md, docs/decisions/decision-log.md]
supersedes: []
superseded_by: []

---

## DEC-번호 미정(RPL-450) — 2026-12-19 IP 단위 요청 제한 카운터는 Redis 가 아니라 DynamoDB identity 테이블에 둔다 (RPL-450)

**Status:** 제안 (Main 기술 판단 2026-12-19, Owner 확인 전). 계약 발효·구현 승인·운영 반영이 아니다.
**Owner / scope:** Dev AI 인증 API IP 단위 요청 제한 카운터의 저장소와 계약 범위
**Decision date:** 2026-12-19
Jira: RPL-450
근거: `platform-v2-auth-contract.md` §2.1·§11 개정 RPL-450 블록. Gateway 가 조회하는 Redis 의 위치와 VPC 밖 접근 가능 여부가 UNKNOWN(D-5)이라 Identity Lambda 가 의존할 수 없다. G4 동의 확인 토큰도 같은 이유로 Redis 에서 DynamoDB 로 옮겼다. 신규 ElastiCache·NAT 는 금지다.
번호: 다른 브랜치가 같은 번호를 쓸 수 있어 DEC 번호는 미정으로 두고 병합 시 부여한다.


## DEC-196 — 2026-12-23 저위험 업무 관리 계약은 main 병합 기록을 발효 근거로 써서 Owner 병합을 한 번으로 줄인다 (RPL-225)

**Status:** accepted_with_constraints (방향 동의와 티켓 자동 생성 계약의 조건부 포함 2026-12-23, 발효 2026-12-23T17:08:51+09:00). 발효 확인 코드 구현의 승인이 아니다.
**Owner / scope:** 되돌릴 수 있고 제품 동작에 영향이 없는 업무 관리 계약의 발효 절차
**Decision date:** 2026-12-23
**Approval source:** 2026-12-23 Owner 답변(Main 세션 전달). 이 결정에 해당하는 부분만 아래에 옮긴다.
Jira: [RPL-225](https://ranikunlabs.atlassian.net/browse/RPL-225) (업무 관리 계약 확장과 발효 절차)
관련: DEC-147

해결할 문제: 발효 시각을 문서에 적는 기록 PR이 따로 필요해, 저위험 계약도 Owner가 `main`에 두 번 병합해야 한다.

Owner 원문(`…`는 이 결정과 별개인 항목을 생략한 표시):

> 다음 두 가지 개선 방향에 동의한다. 기존 이슈를 먼저 확인하고 계약 개정안을 준비해. 1. 저위험 업무 관리 계약은 main 병합 기록을 발효 근거로 사용하여 Owner 병합을 두 번에서 한 번으로 줄인다. … 기존 보안·인증·운영·Owner Gate는 유지한다. 필수 검증을 약화하지 않는다. 기존 계약의 임의 변경이나 소급 적용은 금지한다.

같은 날 추가 결정의 Owner 원문:

> 기존 권한 범위 내 Jira 티켓 자동 생성 계약도 1회 병합 발효 대상으로 조건부 허용한다.
> 목적은 권한 확대가 아니라 중복 승인과 발효 기록용 추가 PR을 줄이는 것이다.
>
> * 기존 허용 프로젝트·이슈 유형·필드·권한 범위를 준수한다.
> * 새로운 권한 부여, 접근 범위 확대, 승인 우회, 보안·운영 계약은 기존 Gate를 유지한다.
> * 명시적인 Owner 승인과 고정 HEAD 검수·필수 CI를 유지한다.
> * 실제 병합 증거로 발효 상태를 판단한다.
> * 발효 증거를 확인할 수 없으면 미발효로 처리한다.
> * 계약 발효와 핵심 코드 구현 위임은 구분한다.
> * 기존 계약에 소급 적용하지 않는다.

결정:

- 저위험 업무 관리 계약의 Owner 병합을 한 번으로 줄이는 방향에 동의한다.
- 개정안을 준비한다. 내용은 [Portfolio Governance §11.2](../governance/portfolio-work-management-governance.md)에 둔다.
- 기존 보안·인증·운영·Owner Gate와 필수 검증은 유지한다. 기존 계약을 임의로 바꾸거나 소급 적용하지 않는다.
- (2026-12-23 추가) 기존 허용 프로젝트·이슈 유형·필드·권한 범위 안의 Jira 티켓 자동 생성 계약을 한 번 병합 대상에 조건부로 포함한다. 새 권한, 접근 범위 확대, 승인 우회, 보안·운영 계약은 기존 Gate를 유지한다. 이에 따라 하위 작업처럼 아직 허용되지 않은 유형을 새로 여는 계약은 두 단계를 따른다.

아직 정하지 않은 것:

- 발효 확인 코드의 구현 위임.

세부 내용 수락의 근거:

- 병합 전에 PR #198 본문과 대화(Main 세션 전달)로 이 병합을 §11.2 세부 내용의 수락으로 기록한다는 점을 Owner에게 알렸다.
- PR #198은 2026-12-23T08:08:51Z에 `main`에 병합됐다. 그 뒤 Owner가 아래와 같이 발효 기록 준비를 지시했다(Main 세션 전달).
- `merged_by` 계정은 AI도 쓸 수 있는 계정이다. 그 값만으로 Owner가 직접 병합했다고 증명되지는 않는다.

> Foundation #198의 실제 main 병합 SHA와 승인 근거를 확인한다. 기존 계약에 따라 발효 기록 PR을 준비하고 독립 검수 및 CI를 완료한다. Owner 병합이 필요한 시점에만 정확한 링크와 고정 HEAD를 제공한다. 발효 이후 main/dev를 동기화하되 기존 dev 전용 결정과 초안을 보존한다.

발효 기록: 2026-12-23T17:08:51+09:00. GitHub의 PR #198 `merged_at`을 한국 시간으로 적었다(병합 커밋 `e3cd4234061843edfe8fc849ea0dd7e81a3a1f41`).

constraints: 이 발효 기록이 `main`에 병합되기 전에는 발효하지 않는다. 그 전에 연 계약 PR은 기존 절차(병합 PR + 기록 PR)를 따르며 소급 적용하지 않는다.

affected_docs: [docs/decisions/decision-log.md, docs/governance/portfolio-work-management-governance.md]
supersedes: []
superseded_by: []

---

## DEC-번호 미정(RPL-450) — 2026-12-20 해제 화면 Bearer 토큰을 기존 Dev AI 세션 로그인 토큰으로 통일한다 (RPL-450)

**Status:** Owner 승인(2026-12-20). 계약 문서 정정 PR 범위이며 구현·활성화·병합·Apply·배포 승인이 아니다.
**Owner / scope:** 연결 해제 화면(§10.2.b)의 Bearer 토큰 출처와 해제 CORS 구조
**Decision date:** 2026-12-20
Jira: RPL-450
근거: [RPL-450 코멘트 11896](https://ranikunlabs.atlassian.net/browse/RPL-450?focusedCommentId=11896). `platform-v2-auth-contract.md` §10.2.b 개정 블록. 기존 Dev AI 가입·로그인·OAuth·MCP 경험과 API 계약은 유지하고, 재인증·보안 계약은 약화하지 않는다. 새 인증 체계는 만들지 않는다.
결정: 해제 화면은 `POST /api/v1/auth/dev-ai/session/login` 이 준 access token 을 메모리에만 두고 쓴다(refresh 쿠키 미저장, `credentials: 'omit'`). 해제 CORS 는 Identity Lambda 설정이 담당한다. 알려진 한계(자격 회수된 ACTIVE 계정은 해제 화면에서 해제 불가)는 해제 기능 활성화 전 Owner 확인 대상으로 남긴다.
번호: 최신 번호(DEC-178) 이후의 번호를 다른 브랜치와 충돌 없이 확정할 수 없어 미정으로 두고 병합 시 부여한다.


## DEC-번호 미정(RPL-566) — 2026-12-21 세션별 책임(R&R)과 저장소 관리 책임을 확정하고, 관리 책임과 개별 작업 Writer를 구분한다 (RPL-566, RPL-400)

**Status:** accepted (Owner 결정 2026-12-21, Ranikun Main 세션 지시). 조직 개편·신규 세션 생성·운영 정책 확대가 아니다. 구현·병합·Apply·배포 승인이 아니다.
**Owner / scope:** 세션별 담당 범위, 저장소 관리 책임, DEC-085 운영 책임 세션 지정, 제품 세션의 위임 Writer 범위
**Decision date:** 2026-12-21
**Approval source:** 2026-12-21 Owner 지시(Ranikun Main 세션). 작성자는 Ranikun Main이다.
Jira: RPL-566 (Platform V2 서버리스 전환·Backend Foundation), RPL-400 (DEC-085)
관련: DEC-085, DEC-171, DEC-178

결정:

| 세션 | 맡는 일 | 관리 책임 저장소 |
|---|---|---|
| Ranikun Main | 공통 Identity(Lambda+DynamoDB), SQL-first Backend Foundation, JPA↔DynamoDB Repository Parity Test Kit, 양방향 DB Migration Toolkit, 공통 Lambda Runtime, AWS·GitHub·Cloudflare·Terraform·CI/CD, 조직 기술 표준·비용 최적화 | platform-services, platform-infra, harness-foundation-docs, shared-ai-architecture |
| Dev AI Main | Dev AI 제품·MCP·OAuth·오픈베타 | oh-my-ai-fe, Dev AI 제품 범위 |
| Carelog Main | Carelog 제품, 공통 플랫폼 적용 | carelog-be, carelog-fe, carelog-architecture |
| Finance Main | Finance 제품, 공통 플랫폼 적용 | finance-harness-be, finance-harness-fe, finance-harness-docs, finance-harness-architecture |
| Dev AI Order | AI Harness·Skill·F4·검수 자동화 (운영개선·PR 정리 포함) | oh-my-ai, ai-instructions |
| Design System | 공통 UI·디자인 | design-system, react-product-foundation |

- DEC-085의 "운영 세션"은 Ranikun Main이다. GitHub·OIDC·IAM 설정 변경은 Ranikun Main만 맡는다. 다른 세션은 Ranikun Main에 티켓으로 요청한다.
- 저장소 관리 책임과 개별 작업 Writer를 구분한다. 관리 책임 세션은 그 저장소의 공통 계약·보안·고위험 승인 경계·병합 순서를 책임진다. 모든 구현을 관리 책임 세션이 직접 하라는 뜻은 아니다.
- 제품 세션은 명시적으로 위임된 Issue·Branch·Worktree·변경 범위 안에서 독립 Writer로 작업할 수 있다. 예: Dev AI Main이 platform-services의 OAuth·MCP 범위를 위임받아 구현.
- 단일 Writer 계약, 공통 계약·보안·고위험 승인 경계는 그대로다. 같은 작업이나 겹치는 변경 범위를 두 세션이 동시에 구현하지 않는다.
- Ranikun Main은 공통 기반과 계약을 제공하고 제품 세션의 적용을 조율한다. 제품별 구현을 모두 직접 맡지 않는다.

인계 기준:

- Identity → Dev AI Main: DEV Identity Lambda 배포와 가입·로그인·폐기 E2E 통과 후, Dev AI Main이 MCP·OAuth E2E와 출시 판정을 맡는다.
- Backend Foundation → Carelog·Finance: Ranikun Main은 첫 애그리거트 참조 구현(Repository 포트 + 추상 계약 테스트)까지 맡는다. 참조 구현이 dev에 병합되면 나머지 전환은 제품 세션이 맡는다.
- Migration Toolkit: 도구 병합 후 제품 데이터 매핑 정의는 제품 세션이 맡는다. 실제 데이터 이관은 Owner Gate다.

그대로 유지 (이 DEC로 바꾸지 않는다):

- 기존 Owner 확인 대상, 고위험 승인 경계, 단일 Writer 계약, DEC-178 에픽 브랜치 운영.
- 진행 중인 구현과 Dev AI 출시 우선순위.

반영 위치: oh-my-ai `skills/work-assignment/SKILL.md` §1 담당 세션 표는 Dev AI Order가 이 DEC를 근거로 갱신한다. Confluence는 신규 문서를 만들지 않고 이 기록을 링크한다.
번호: 다른 브랜치가 같은 번호를 쓸 수 있어 DEC 번호는 미정으로 두고 병합 시 부여한다.
affected_docs: [docs/decisions/decision-log.md]



## DEC-번호 미정(RPL-566) — 2026-12-21 저장소 전략을 유지하고 공통 모듈 구현 우선순위를 올린다 (RPL-566, RPL-595)

**Status:** accepted (Owner 결정 2026-12-21). 계약 발효·Migration·Cutover·Aurora 제거·패키지 공개 승인이 아니다.
**DEC 번호:** 미정. dev 병합 시 번호를 부여한다.
**Owner / scope:** 저장소 전략(Relational-first Design / DynamoDB-first Runtime / Migration-ready), Backend Foundation·Migration Toolkit 구현 순서
**Decision date:** 2026-12-21
**Approval source:** 2026-12-21 Owner 지시(Platform V2 Main 세션, RPL-566 설계 마무리 요청). Jira 코멘트 링크는 dev 병합 시 갱신한다.
**Jira:** RPL-566, RPL-595 (Epic: RPL-596~601)

결정: 저장소 전략을 유지한다. Aurora는 주력 운영 저장소에서 제외하고 상시 운영하지 않으며, PostgreSQL·RDB와의 설계·데이터 호환성은 유지한다. 공통 모듈(Backend Foundation·Migration Toolkit)은 Identity 재사용 → 최소 구현 → Notification 적용 검증 → Finance·Carelog 점진 적용 순서로 구현 우선순위를 올린다.

근거: RPL-566 설계 문서(`docs/architecture/backend-service-foundation/serverless-platform-and-backend-foundation.md` §1.1, §4.10·§4.11), 구현 작업 구성은 RPL-595.

남는 게이트: 실제 데이터 이관, DB Cutover, Aurora 제거, 신규 저장소 생성, 패키지 공개는 기존 Owner Gate를 그대로 유지한다.

affected_docs:
- docs/architecture/backend-service-foundation/serverless-platform-and-backend-foundation.md
- docs/architecture/backend-service-foundation/README.md
supersedes: []
superseded_by: []

---

## DEC-번호 미정(RPL-401) — 2026-12-21 독립 검수를 ADVISORY 기본·REQUIRED 선택으로 바꾸고 검수 증명 체계(영수증·nonce·실행 결합·강도 증명·외부 해시)를 제거한다 (RPL-401, RPL-294)

**Status:** accepted (Owner 전략 결정 2026-12-21). 기존 가드를 즉시 끄는 승인이 아니다. 구현·병합·Apply·배포 승인이 아니다.
**Owner / scope:** 독립 검수 정책(ADVISORY·REQUIRED), 검수 증명 체계, 검수 결과 기록, 검수 교훈 전달
**Decision date:** 2026-12-21
**Approval source:** 2026-12-21 Owner 전략 결정(Jira RPL-401 코멘트 12028, RPL-294 코멘트 12029).
Jira: RPL-401, RPL-294
근거: [RPL-401 코멘트 12028](https://ranikunlabs.atlassian.net/browse/RPL-401?focusedCommentId=12028), [RPL-294 코멘트 12029](https://ranikunlabs.atlassian.net/browse/RPL-294?focusedCommentId=12029).
관련: RPL-541(AUTO 자동 실행 옵션), RPL-533·RPL-540(서버 측 보호 준비)

결정:

- D1: 고객용 Dev AI와 Ranikun Labs 내부 하네스의 검수 정책은 두 가지다.
  - ADVISORY(기본): 검수를 권장하되 생략할 수 있다.
  - REQUIRED: 저장소·프로젝트가 명시적으로 켜는 필수 검수다.
- 내부 STANDARD 이상 필수 검수를 기본으로 강제하는 안은 반려됐다.
- AUTO는 검수 정책이 아니라 자동 실행 옵션이다(RPL-541).
- QUICK·STANDARD·HIGH·GATE는 위험 분석과 검수 추천 기준이다.
- QUICK·STANDARD·HIGH·GATE는 검수 강제나 Owner 직접 병합의 근거가 아니다.
- D2: 영수증·nonce·실행 결합·모델/강도 증명으로 병합을 막지 않는다.
- D2: REQUIRED도 이 증명 체계를 다시 켜는 뜻이 아니다.
- D3: 검수 결과는 GitHub PR에 최소 기록만 남긴다.
  - 기록 항목: 판정 또는 NOT_RUN/SKIPPED, HEAD, 주요 발견, CI.
  - 허위 PASS·MERGE_READY 표기는 금지한다.
- D4: 외부 검수 해시를 제거한다. 원격 판정 모듈은 재사용을 전제하지 않는다.
- D5: RPL-533·540의 서버 측 보호 준비는 독립 진행한다.
- D6: 검수에서 나온 재사용 가능한 교훈을 기존 AI Knowledge(docs 레포 history)로 비동기 전달하는 흐름을 설계한다.
- D6: 저장 실패는 병합을 막지 않는다(RPL-294).

유지 (이 결정으로 바꾸지 않는다):

- GitHub 필수 CI
- 저장소 권한, 보호 브랜치
- 운영 배포, 데이터 손실 방지, 보안
- Owner 승인 경계

주의:

- 이 결정은 기존 가드를 즉시 끄는 승인이 아니다.
- 신뢰 루트 변경은 현재 승인 절차(Owner GitHub 승인)로 반영한다.

반영 위치: oh-my-ai `instructions/harness.md`·`config/review-policy.json`·`skills/agent-review` (RPL-401 P1 PR에서 반영).
번호: 다른 브랜치가 같은 번호를 쓸 수 있어 DEC 번호는 미정으로 두고 병합 시 부여한다.
affected_docs: [docs/decisions/decision-log.md]


## DEC-번호 미정(RPL-483) — 2026-12-09 새 기능·새 범위는 Jira 티켓으로 등록하고 기존 티켓 코멘트에는 경과·결정만 남긴다 (RPL-483)

**Status:** accepted
**Owner / scope:** governance / oh-my-ai 작업 범위 등록 규칙
**Decision date:** 2026-12-09
**Approval source:** Owner 결정 2026-12-09, 결정 질문 박스 직접 입력(규칙 추가에 동의하고, 훅 제어에서 부족했던 점을 물음). 관련 Jira: [RPL-483](https://ranikunlabs.atlassian.net/browse/RPL-483)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: 새 기능·새 범위는 Jira 티켓으로 등록한다. 기존 티켓 코멘트는 경과·결정 기록에만 쓴다. 이 규칙을 공유 지침에 넣는다.

구현 상태: oh-my-ai dev에 지침 문구(f4eca04)와, 코멘트에 새 범위가 적히면 안내하는 훅(5a729e3)이 반영됐다.
affected_docs:
- oh-my-ai `instructions/harness.md` (대화 규칙의 티켓 먼저 제안)
supersedes: []
superseded_by: []
번호: 다른 브랜치가 같은 번호를 쓸 수 있어 DEC 번호는 미정으로 두고 병합 시 부여한다.

---

## DEC-번호 미정(RPL-466) — 2026-12-11 승인된 Objective 안의 일반 개발은 위임으로 처리해 같은 범위를 다시 승인받지 않는다 (RPL-466)

**Status:** accepted_with_constraints
**Owner / scope:** governance / oh-my-ai 세션 간 위임과 승인 전달 규칙
**Decision date:** 2026-12-11
**Approval source:** Owner 결정 2026-12-11, 결정 질문 박스에 이어 보낸 Owner 지시 "일반 개발 위임 정책의 PR 구현을 승인한다". 관련 Jira: [RPL-466](https://ranikunlabs.atlassian.net/browse/RPL-466)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: 승인된 Objective 안의 일반 개발·커밋·작업 브랜치 push·PR 생성은 일반 위임으로 처리하고, 같은 범위는 반복 승인 없이 이어간다. 전달 ID의 1회용 규칙은 메시지 재실행 방지에만 쓰고 승인된 범위를 소진시키지 않는다. 전달 검증 실패, 승인 부족, 런타임 미지원, 실행 실패를 구분해 보고한다.

구현 상태: [oh-my-ai PR #449](https://github.com/ranikun-labs/oh-my-ai/pull/449)로 2026-12-14에 병합됐다.
constraints: AI가 승인 범위를 넓히거나 전달 실패를 성공으로 처리하지 않는다. 위조 방지, 운영 배포, 파괴적 변경 등 기존 Owner 확인 대상은 그대로다.
constraints: 일반 위임도 실제 Owner 승인 범위와 신뢰 가능한 전달 근거를 확인해야 한다.
affected_docs:
- oh-my-ai `docs/harness/communication-spec.md` §6
supersedes: []
superseded_by: []
번호: 다른 브랜치가 같은 번호를 쓸 수 있어 DEC 번호는 미정으로 두고 병합 시 부여한다.

---

## DEC-번호 미정(RPL-499) — 2026-12-11 oh-my-ai의 기존 dev를 보존한 뒤 당시 master 위치로 한 번만 재설정한다 (RPL-499)

**Status:** accepted_with_constraints
**Owner / scope:** governance / oh-my-ai dev/main 전환의 dev 재설정
**Decision date:** 2026-12-11
**Approval source:** Owner 결정 2026-12-11, 결정 질문 박스에 이어 보낸 Owner 지시 "기존 dev 보존 후 재설정하는 A안을 채택한다". 관련 Jira: [RPL-499](https://ranikunlabs.atlassian.net/browse/RPL-499)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: 기존 dev를 별도 보존 브랜치로 백업하고 검증한 뒤, dev를 당시 master 위치로 다시 맞춘다. dev는 개발 통합 브랜치, main은 안정 버전 브랜치로 쓴다.

constraints: 이력 재설정 승인은 이번 한 번, dev에만 적용한다. 다른 브랜치의 이력 재작성·삭제 승인이 아니다.
대체 관계: 같은 지시에 있던 "master는 기존 사용자 호환을 위해 유지"는 2026-12-14 Owner 결정(바로 아래 항목)으로 대체됐다.
affected_docs: []
supersedes: []
superseded_by: []
번호: 다른 브랜치가 같은 번호를 쓸 수 있어 DEC 번호는 미정으로 두고 병합 시 부여한다.

---

## DEC-번호 미정(RPL-499) — 2026-12-14 oh-my-ai main은 당시 master와 같은 커밋에서 만들고, 장기 운영 브랜치는 dev와 main 두 개로 한다 (RPL-499)

**Status:** accepted_with_constraints
**Owner / scope:** governance / oh-my-ai main 생성 기준과 최종 브랜치 구성
**Decision date:** 2026-12-14
**Approval source:** Owner 결정 2026-12-14, 결정 질문 박스 직접 입력 "A안을 승인한다", "최종 장기 운영 브랜치는 dev와 main 두 개다". 관련 Jira: [RPL-499](https://ranikunlabs.atlassian.net/browse/RPL-499)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: main은 `c67497c3d62ead5169c8e636b25030f9e6074ba8`에서 만든다. dev의 최신 변경은 보존하고 이후 dev → main 승격으로 반영한다. 기본 브랜치는 dev로 바꾸고, master는 백업·복구·호환성 검증 뒤 기존 삭제 승인 절차에 따라 제거한다.

구현 상태: 2026-12-22 원격 확인 기준 main은 위 커밋에 있고 master는 아직 남아 있다.
constraints: 운영 배포 승인이 아니다. dev를 다시 초기화하지 않는다.
affected_docs:
- oh-my-ai `instructions/harness.md` (Git / GitHub 작업 원칙, 2026-12-22 기준 master 문구가 남아 있음)
supersedes: []
superseded_by: []
번호: 다른 브랜치가 같은 번호를 쓸 수 있어 DEC 번호는 미정으로 두고 병합 시 부여한다.

---

## DEC-번호 미정(RPL-540) — 2026-12-21 일반 가드 테스트만 Owner 직접 병합 대상에서 뺀다 (RPL-540)

**Status:** accepted_with_constraints
**Owner / scope:** governance / oh-my-ai 병합 경계의 테스트 파일 범위
**Decision date:** 2026-12-21
**Approval source:** Owner 결정 2026-12-21, 결정 질문 박스에 이어 보낸 Owner 지시 "D1 승인: RPL-540 D3a 진행". 관련 Jira: [RPL-540](https://ranikunlabs.atlassian.net/browse/RPL-540)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: 일반 가드 테스트만 Owner 직접 병합 대상에서 제외한다. 보호 규칙·검수 기록 테스트, 가드 본체, 신뢰 루트는 계속 보호한다. gate 등급 독립 검수와 같은 HEAD의 CI는 유지한다.

구현 상태: [oh-my-ai PR #589](https://github.com/ranikun-labs/oh-my-ai/pull/589)로 2026-12-21에 병합됐다.
constraints: 독립 검수가 필수인지는 이후 기록된 "DEC-번호 미정(RPL-401) — 2026-12-21" 결정(ADVISORY 기본·REQUIRED 선택)을 함께 확인한다.
constraints: 기존 보호 정책 발효 전에는 예외 적용 금지.
affected_docs:
- oh-my-ai `config/review-policy.json`, `scripts/lib/merge-boundary.mjs`
supersedes: []
superseded_by: []
번호: 다른 브랜치가 같은 번호를 쓸 수 있어 DEC 번호는 미정으로 두고 병합 시 부여한다.

---

## DEC-143 — RPL-482 작업을 진행한다 (Context 사용률 권고 기준 정본화 포함)

**Status:** accepted
**Owner / scope:** governance / oh-my-ai Context 사용률 권고 기준(Resume·인계 고려 40·60·80%)
**Decision date:** 2026-12-09
**Approval source:** Owner 결정 2026-12-09, 결정 질문 박스 응답 "진행 (추천)". 기록: [Jira RPL-482](https://ranikunlabs.atlassian.net/browse/RPL-482)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: RPL-482 작업을 진행한다. 수치 정본은 RPL-482 작업 결과로 정한다.

constraints: 40·60·80%는 권고 기준이며 강제하지 않는다. 측정값이 없으면 UNKNOWN이고 사용량 상한(usageCeilingPercent)과 다르다. 현재 정본 미정 상태(oh-my-ai `instructions/harness.md` Core 플랫폼 계약).
consequences: 정본 미정 상태가 이어지는 동안 권고 수치를 확정 기준으로 쓰지 않는다.
affected_docs:
- oh-my-ai `instructions/harness.md` (Context 사용률 항목, RPL-482 표기)
supersedes: []
superseded_by: []

---

## DEC-144 — RPL-444는 티켓을 만든 뒤 동시 진행 PR 상한이 풀린 다음 착수한다

**Status:** accepted_with_constraints
**Owner / scope:** governance / oh-my-ai 착수 순서와 동시 진행 PR 상한
**Decision date:** 2026-12-09
**Approval source:** Owner 결정 2026-12-09, 결정 질문 박스 응답 "티켓 생성, PR 상한 해소 후 착수 (추천)". 기록: [Jira RPL-444](https://ranikunlabs.atlassian.net/browse/RPL-444)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: RPL-444 티켓을 생성하고, 한 워크스트림의 열린 PR이 상한(3개 이하) 안으로 줄어든 뒤 착수한다.

constraints: 착수 전 상한 해소를 확인한다. 같은 공유 파일을 고치는 PR은 동시에 1개만 연다(oh-my-ai `instructions/harness.md` 동시 진행 PR 상한).
consequences: 상한이 풀리기 전에는 RPL-444 구현을 시작하지 않는다.
affected_docs:
- oh-my-ai `instructions/harness.md` (동시 진행 PR 상한)
supersedes: []
superseded_by: []

---

## DEC-145 — 검수 기록은 한정 허용한다

**Status:** accepted_with_constraints
**Owner / scope:** governance / oh-my-ai 독립 검수 기록(receipt) 허용 범위
**Decision date:** 2026-12-10
**Approval source:** Owner 결정 2026-12-10, 결정 질문 박스 응답 "한정 허용 (추천)". 기록: [Jira RPL-511](https://ranikunlabs.atlassian.net/browse/RPL-511) 코멘트 11409
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: 검수 기록은 한정된 범위에서만 허용한다. 허용 범위의 세부 조건은 Jira 코멘트 원문을 따르며, 이 기록은 세부 조건을 추정하지 않는다.

constraints: 현재 oh-my-ai `skills/agent-review/SKILL.md` 문구는 이 결정의 근거 키를 RPL-401로 인용한다. 키 정합성은 Main 확인 대기 상태다.
consequences: 허용 범위 세부가 확인되기 전까지 이 결정을 넓게 해석하지 않는다.
affected_docs:
- oh-my-ai `skills/agent-review/SKILL.md` (검수 기록 항목)
supersedes: []
superseded_by: []

---

## DEC-146 — 출처를 알 수 없는 외부 스킬 3개는 보류한다

**Status:** deferred
**Owner / scope:** governance / oh-my-ai 외부 스킬 출처·라이선스 확인 대상 3개
**Decision date:** 2026-12-11
**Approval source:** Owner 결정 2026-12-11, 결정 질문 박스 응답 "보류". 관련 Jira: [RPL-214](https://ranikunlabs.atlassian.net/browse/RPL-214)
**Document review:** 독립 검수 NOT_RUN(결정 기록 PR 단계).

결정: 출처가 확인되지 않은 외부 스킬 3개는 보류한다. 대상 3개의 목록과 식별 근거는 이 기록에 적지 않으며 RPL-214에서 확인한다.

defer_reason: Owner 결정 원문이 "보류"다. 보류 사유는 원문에 없다.
revisit_condition: UNKNOWN (Owner 확인 필요)
constraints: deferred 상태는 현재 Scope에 포함하지 않는다(Part II §5). 재개하려면 revisit_condition 충족과 새 Decision이 필요하다.
consequences: 출처 미확인 상태가 유지되는 동안 라이선스 근거가 없는 스킬이 남을 수 있다.
affected_docs: []
supersedes: []
superseded_by: []

---

## DEC-번호 미정(키 미확인) — 2026-12-09 같은 지침이 전역 설정과 프로젝트 설정에 두 번 실리는 중복을 티켓 생성 후 설계부터 진행한다

**Status:** accepted_with_constraints (설계 착수까지만 승인. 구현·설치 경로 변경은 승인되지 않음)
**Owner / scope:** governance / oh-my-ai 공유 지침 파일(약 32.5KB)의 중복 주입 문제
**Decision date:** 2026-12-09
**Approval source:** Owner 결정 2026-12-09, 결정 질문 박스 응답 "티켓 만들고 설계부터 (추천)". 기록: 결정 큐 항목 "중복 주입" (recorded_at 2026-12-09).
Jira: 키 미확인 (티켓 생성 후 키를 기록한다). 작업 티켓 RPL-482는 결정 기록 정리 작업의 키다.
**Document review:** 독립 검수 결과는 이 기록을 추가한 PR #137의 코멘트에 HEAD별로 남긴다.

결정: 같은 지침 파일이 전역 설정(`CLAUDE.md`)과 oh-my-ai 프로젝트 설정(`CLAUDE.md`)으로 두 번 실리는 중복을 없애는 작업을 한다. 먼저 티켓을 만들고 설계부터 진행한다.

constraints: 전역 설치 경로 변경은 이 결정으로 승인되지 않는다. 구현과 설치 경로 변경은 설계 결과에 대한 별도 Owner 승인 후에만 한다.
consequences: 설계 확정 전까지 전역 설치 경로와 중복 주입 구조를 바꾸지 않는다.
affected_docs:
- oh-my-ai `instructions/harness.md` 와 생성물 `CLAUDE.md` (중복 주입 대상, 설계 후 확인)
supersedes: []
superseded_by: []
번호: 다른 브랜치가 같은 번호를 쓸 수 있어 DEC 번호는 미정으로 두고 병합 시 부여한다.

---

## DEC-번호 미정(RPL-485) — 2026-12-09 소통 규격에 "산출물 충실도" 절을 추가하고 게시 검사 규칙을 공통화하는 최소안으로 문서 요약본 축소 문제를 해결한다

**Status:** accepted
**Owner / scope:** governance / 문서 게시 때 내용이 요약본으로 줄어드는 문제(Fx 계약)
**Decision date:** 2026-12-09
**Approval source:** Owner 결정 2026-12-09, 결정 질문 박스 응답 "최소안 진행 (추천)". 기록: 결정 큐 항목 "Fx 계약" (recorded_at 2026-12-09).
Jira: RPL-485 (티켓 본문에 "Owner 결정: 2026-12-09 질문 박스 최소안 진행", 상태 완료).
**Document review:** 독립 검수 결과는 이 기록을 추가한 PR #137의 코멘트에 HEAD별로 남긴다.

결정: 소통 규격(oh-my-ai `docs/harness/communication-spec.md`)에 "산출물 충실도" 절을 추가하고, tech-hive의 게시 검사 규칙을 공통으로 올리는 최소안으로 해결한다.

구현 상태(oh-my-ai 커밋 5cb2aac, RPL-485; HEAD 0383837에 포함 확인):
- 소통 규격 §8 "산출물 충실도" 절이 추가됐다.
- tech-hive 게시 규칙(`skills/tech-hive/SKILL.md`, `references/publishing.md`)은 일반 원칙을 §8 링크로 바꿨다.
- 게시 전후 검사 절차는 tech-hive에 남아 있다. 따라서 일반 원칙은 공통화됐고, 검사 절차의 공통화는 일부만 확인됐다. 나머지 구현 완료 여부는 확인하지 않았다(UNKNOWN).

constraints: 승인 범위는 이 최소안까지다. 구현 상태는 위 항목을 따른다.
affected_docs:
- oh-my-ai `docs/harness/communication-spec.md` §8 (산출물 충실도)
supersedes: []
superseded_by: []
번호: 다른 브랜치가 같은 번호를 쓸 수 있어 DEC 번호는 미정으로 두고 병합 시 부여한다.

---

## DEC-번호 미정(RPL-262) — 2026-12-11 같은 원인으로 2회 실패하면 CRITICAL로 전환하고 비공개(private) 정책에 등록된 상위 Writer로 그 작업만 1회 승격한다 (RPL-262)

**Status:** accepted_with_constraints (구현 승인. 병합·운영 적용 승인이 아니다)
**Owner / scope:** governance / oh-my-ai 반복 실패 승격 규칙(RPL-262 구현)
**Decision date:** 2026-12-11
**Approval source:** Owner 결정 2026-12-11, 결정 질문 박스 응답 "이대로 구현 (Recommended)". 기록: 결정 큐 항목 "RPL-262 구현" (recorded_at 2026-12-11).
Jira: RPL-262
구현 상태: oh-my-ai PR #451(https://github.com/ranikun-labs/oh-my-ai/pull/451)에 있고 2026-12-22 기준 병합되지 않았다(열림, base dev). 구현 커밋 9aae35c는 같은 지문 2회 실패를 승격 후보로만 판정하고, 승격 허용(`escalation_allowed`)은 등록 형식과 신뢰된 검증자가 생기기 전까지 항상 false다.
**Document review:** 독립 검수 결과는 이 기록을 추가한 PR #137의 코멘트에 HEAD별로 남긴다.

결정: 같은 원인으로 2회 실패하면 CRITICAL로 전환하고, 비공개(private) 정책에 등록된 상위 Writer로 그 작업만 1회 승격한다. 구현을 승인한다.

constraints: 이 결정은 구현 승인이다. 병합 승인과 운영 적용 승인이 아니다.
constraints: 승인 대상은 질문 당시 제시된 최소 변경안이며, 그 본문은 대기 목록에 없어 확인하지 못했다(UNKNOWN).
constraints: 결정 큐 요약이 잘려 이후 내용은 기록하지 않음. 승격 실패 시 처리 방식은 이 기록에 없으며 확인되지 않았다(UNKNOWN).
consequences: 승격 실패 처리 방식은 원문 확인 전까지 이 기록으로 정하지 않는다.
affected_docs:
- oh-my-ai 반복 실패 승격 관련 구현 (RPL-262)
supersedes: []
superseded_by: []
번호: 다른 브랜치가 같은 번호를 쓸 수 있어 DEC 번호는 미정으로 두고 병합 시 부여한다.

---

## DEC-198 — 2026-12-23 문서 공개 여부는 종류가 아니라 민감정보 포함 여부로 정하고, 비공개로 둘 사업 정보를 이름으로 명시한다 (RPL-393)

**Status:** accepted_with_constraints (Owner가 2026-12-23에 방향을 승인했다. `main`에 반영되기 전에는 효력이 없다)
**Owner / scope:** governance / 공개 저장소에 두는 문서의 공개 기준
**Decision date:** 2026-12-23
**Approval source:** Owner 결정 2026-12-23(Main 세션 전달, 아래 원문). 기록 티켓: [Jira RPL-393](https://ranikunlabs.atlassian.net/browse/RPL-393). 해석의 확정: 같은 날 Owner가 [PR #200](https://github.com/ranikun-labs/harness-foundation-docs/pull/200)의 해석 6개를 제한 범위 그대로 확정하고 `dev` 병합을 승인했다(Main 세션 전달, RPL-393 코멘트에 기록). `main` 승격 승인은 아니다.
**Document review:** PR #200에서 독립 검수(r-393-dec, HEAD 7d33434f1993cff66d37ea8c9f6c07a4afa30741) [MERGE_READY](https://github.com/ranikun-labs/harness-foundation-docs/pull/200#issuecomment-7986336186), MINOR 1건(Finance 저장소의 대상 범위를 해석으로 표시하지 않음). 그 뒤의 보정은 이 검수에 포함되지 않으며, 보정 PR에서 따로 확인한다.
관련: DEC-128, DEC-148, DEC-179 (모두 결정 본문 미수정, DEC-128에는 부분 대체 표기만 추가)

해결할 문제: DEC-128은 일반 로드맵과 기술 설계의 공개를 허용한다. 그러나 일부 지침은 같은 종류의 문서를 통째로 금지한다. 그래서 같은 문서를 두고 저장소마다 다른 판단이 나온다.

Owner 원문:

> DEC-128을 공개 범위의 기준으로 채택하는 방향을 승인한다.
>
> * 일반 로드맵·기술 설계는 공개 가능
> * 가격 전략·AI 원가 목표·매출 계획·개인 정책·고객 정보는 비공개
> * 기존 Foundation Governance와 충돌하는 조항은 근거를 정리하고 정식 변경 절차를 따른다.
> * 기준 통일을 이유로 기존 필수 보호 장치를 무단 제거하지 않는다.

결정:

- DEC-128을 문서 공개 범위의 기준으로 쓴다. 문서 종류가 아니라 실제 민감정보가 들어 있는지로 판단한다.
- 공개할 수 있다: 일반 로드맵, 기술 설계. DEC-128이 이미 허용한 기능 구현 계획도 같다.
- 비공개로 둔다: 가격 전략, AI 원가 목표, 매출 계획, 개인 정책, 고객 정보.
- DEC-128의 다른 비공개 예외(비밀정보·인증정보, 개인정보, 그 밖의 비공개 사업 정보, 제3자 비공개 정보, 외부 공개 금지 정보)는 그대로 유효하다. 위 다섯 가지는 전체 목록이 아니다. AI 원가 목표는 DEC-128에 이름이 없던 항목이며, "가격·매출 등 비공개 사업 정보"에 속한다고 명시한다.

적용 방법(Owner 원문에 없던 해석이며 2026-12-23 Owner가 제한 범위 그대로 확정했다):

- 한 문서에 섞여 있으면 민감한 부분을 비공개 위치로 분리한다. 판단이 애매하면 비공개로 두고 Owner에게 묻는다.
- 다른 문서의 "내부 계획 공개 금지" 같은 문구는 바꾸기 전까지 표현과 관계없이 더 엄격한 기존 문구를 그대로 따른다. 문구는 그 문서의 변경 절차로 바꾸며, 그때의 목표 기준이 민감정보 포함 여부다.

DEC-128에 남은 상충 2건의 처리(Owner 원문에 없던 해석이며 2026-12-23 Owner가 제한 범위 그대로 확정했다):

DEC-128은 남은 상충 2건이 모두 정리되기 전에는 oh-my-ai의 기존 비공개 문서 방향을 바꾸지 말라고 한다. 이 결정은 그 제약을 아래 첫째 항목의 문서 문구 1건에 한해 부분 해제한다.

- oh-my-ai `instructions/harness.md`의 내부 계획 문서 금지(부분 해제): 이 결정이 발효하면 DEC-128이 기다리던 Owner 재결정으로 본다. D1·D2·D7을 기다리지 않고 문구를 바꿀 수 있다. 실제 문구는 발효 뒤 oh-my-ai의 별도 PR로 바꾼다.
- oh-my-ai `docs/architecture/remote-harness-server.md` D1·D2·D7(제약 유지): 이 결정은 다루지 않는다. DEC-128의 제약을 그대로 적용하며 Owner 재결정 대기로 남는다. 문서 문구가 아니라 저장소 공개 여부의 문제이므로 위 항목과 나눠 처리한다.

이 저장소 안의 더 엄격한 조항(Owner 원문에 없던 해석이며 2026-12-23 Owner가 제한 범위 그대로 확정했다):

- `README.md` §26(Public Candidate): 공개 후보도 실제 공개 전에 별도 Review가 필요하다.
- `README.md` §27(Private): 비공개 V2·V3 우선순위, 핵심 IP 구현 방식, 내부 Risk 평가, 미채택 Product Option 등을 비공개로 둔다.
- `docs/architecture/repository-service-boundaries.md` §12.2(Private Planning Repository): 미공개 V2·V3 Roadmap, 비공개 Product Priority, 핵심 IP 구현 상세, 내부 위험 평가 등을 비공개로 둔다.
- 세 조항은 이 결정보다 더 엄격하므로 그대로 유지한다. 이 결정의 "일반 로드맵·기술 설계"는 위 항목을 공개해도 된다는 뜻이 아니다. 바꾸려면 별도 변경 절차를 따른다.

발효:

- `dev` 병합은 발효가 아니다. 이 결정과 DEC-128의 2026-12-22 확정본이 모두 `main`에 반영된 때 효력이 생긴다.
- 2026-12-23 확인 기준으로 `main`의 DEC-128은 아직 `proposed`이고, 확정본은 `dev`에만 있다. DEC-148과 DEC-179도 `dev`에만 있다.

finance-harness-docs의 기존 문서(Owner 결정 2026-12-23, 기록: [Jira RPL-393 코멘트 12776](https://ranikunlabs.atlassian.net/browse/RPL-393?focusedCommentId=12776)):

- Owner가 finance-harness-docs 저장소와 그 안의 기존 문서의 공개를 허용했다. 그대로 유지한다.
- 대상 범위: Owner 원문의 "Finance 저장소"는 finance-harness-docs를 뜻한다(Owner 원문에 없던 해석이며 2026-12-23 Owner가 제한 범위 그대로 확정했다).
- 이 공개 유지 지시는 이 결정의 발효 조건과 무관하게 지금부터 따른다.
- 비공개 이전, 공개본 제거, 저장소 비공개 전환, Git 이력 수정은 하지 않는다.
- 일반적인 민감정보 보호 정책은 유지한다.
- 허용의 한계(Owner 원문에 없던 해석이며 2026-12-23 Owner가 제한 범위 그대로 확정했다): 이 허용은 이 기준의 완화가 아니다. 다른 저장소나 앞으로 새로 생기는 민감정보에 자동으로 적용되지 않는다.

이 결정이 다루지 않는 것:

- 저장소 공개 범위(visibility) 변경. DEC-128대로 저장소별 최종 Owner 승인이 필요하다.
- 이미 공개된 문서의 처리. 단, finance-harness-docs의 기존 문서는 위 절의 Owner 결정을 따른다.
- Git 이력 재작성.
- `main` 승격과 다른 저장소 문서의 변경 승인.

rationale: 종류로 막으면 공개해도 되는 설계까지 막히고, 일반 문서에 섞인 민감정보는 놓친다. 이름을 명시하면 "사업 정보"의 해석 차이가 줄어든다.

constraints:
- 작업 산출물의 기본 ignore, 비공개 폴더 ignore, 확정본만 파일 단위로 추적하는 규칙, 검수, Owner 확인은 완화하지 않는다.
- 공개할 수 있다는 말은 초안을 바로 커밋해도 된다는 뜻이 아니다.
- 저장소나 제품이 따로 정한 더 엄격한 문서 기준은 자동으로 낮아지지 않는다. 그 문서의 변경 절차를 따른다.

consequences: 문서마다 민감정보가 있는지 사람이나 AI가 판단해야 한다. 내용을 자동으로 검사하는 장치는 확인되지 않아 잘못 판단하면 그대로 공개될 수 있다. 각 저장소의 문구가 바뀌기 전까지는 문서마다 표현이 다르다.
affected_docs:
- docs/governance/harness-enforcement-map.md (S2 행, 이 변경에서 기존 규칙 이름을 두고 전환 예정과 발효 조건을 추가)
- README.md §26·§27 (더 엄격하므로 유지, 이 변경에서는 미수정)
- docs/architecture/repository-service-boundaries.md §12.2 (더 엄격하므로 유지, 이 변경에서는 미수정)
- oh-my-ai `instructions/harness.md`, `docs/harness/source-of-truth.md` (발효 뒤 별도 변경)
- design-system `packages/react-ui/PUBLISHING.md` §13 (DEC-128에 이미 적힌 후속, 이 변경에서는 미수정)
partial_supersedes:
  - DEC-128 (constraints의 "남은 상충 2건이 정리되기 전에는 기존 비공개 문서 방향을 바꾸지 않는다" 중 oh-my-ai `instructions/harness.md` 문구 1건만. 이 결정이 발효한 때부터 적용한다. D1·D2·D7에 대한 제약과 나머지는 유효)
supersedes: []
superseded_by: []

## DEC-199 — 2026-12-23 공통 알림 설계(ADR-0027) Owner 결정 2·3·5·11·12를 승인한다 (RPL-578)

- 승인: 일반 이메일·Web Push 결과 불명 건은 자동 재발송하지 않는다(결정 2). Inbox 보존 90일(결정 3). 일정 사실과 변경·취소의 정본은 Carelog가 소유하고 Notification은 발송 예약과 전달을 담당한다(결정 5). 알림 전용 발송 주소와 반송·불만 증가 시 자동 중단을 적용한다(결정 11). 이메일 주소는 저장하지 않고 이메일 채널에서만 발송 직전 Identity 서비스 인증 조회 응답으로 추가 수신하며, 계정 상태는 모든 채널에서 발송 직전 계정 단위 조회로 확인한다(결정 12). 필수 보안 알림과 인증 메일은 기존 계약을 유지한다(승인 원문). 이 경로에 넣지 않는다는 것은 설계 해석이며, 기존 발송 경로의 코드 존재는 UNKNOWN이다.
- 미승인 범위: 자동 중단 기준 수치는 제안값이다. 계정 단위 평판 위험 수용은 미결(O-14). ADR-0023 §8 예외는 Owner 확인 대기다. [후속: DEC-208로 승인]
- 출처: 2026-12-23 Owner가 Platform Main 세션에 직접 지시(공개 링크 없는 대화 기록). 근거: ADR-0027, 상세 설계 `docs/architecture/backend-service-foundation/shared-notification-detailed-design.md`. Jira: RPL-578.

## DEC-200 — 2026-12-23 서버리스 Epic을 RPL-639·640·641로 나눈다 (RPL-606→641, RPL-607→640)

- RPL-639(도구), RPL-640(Finance), RPL-641(Carelog) Epic으로 나눈다. RPL-606은 RPL-641로, RPL-607은 RPL-640로 옮긴다(출처: 2026-12-23 Owner가 Platform Main 세션에 직접 지시).

## DEC-201 — 2026-12-24 설정과 비밀은 SSM을 기본으로 하고 자동 교체 비밀만 Secrets Manager에 둔다 (RPL-636, 전략 방향)

**Status:** strategy direction (계약 발효 아님). 설정·비밀 관리 계약은 Proposed 상태이며 발효와 AWS 변경은 별도 Owner 승인을 따른다.
**Owner / scope:** 공통 설정·비밀 저장소 전략 (ECS·Lambda·EC2 전 서비스)
**Decision date:** 2026-12-24 (KST)
**Approval source:** Owner 직접 지시 2026-12-24, Jira RPL-636 코멘트 12839. 이전 논의(2026-12-15·12-21)의 기록은 저장소·Jira·Confluence에서 찾지 못했다.
**Document review:** 독립 검수 NOT_RUN (계약 제안 PR 단계).

결정 (전략 방향):

- 일반 설정은 SSM Standard String, 일반 비밀은 SSM Standard SecureString을 우선한다.
- 자동 교체가 필요한 비밀(예: RDS 관리 비밀번호)은 Secrets Manager에 둔다.
- 경로는 `/ranikun/<env>/<service>/<key>`, 공용 값은 `/ranikun/<env>/shared/<key>`로 나눈다.
- Terraform은 리소스, 참조, IAM을 관리하고 값은 state에 넣지 않는다.
- CI/CD는 필수 설정, Drift, Migration SHA를 검증한다.
- 계약 문서: [configuration-and-secret-management-contract.md](../contracts/backend-service-foundation/configuration-and-secret-management-contract.md). 추천안과 미정 항목(VPC Lambda 경로, VAPID 저장소, Lambda TTL)은 그 문서 13절의 Owner 결정 목록에 있다.
- 기존 결정 DEC-118(OAuth 키 SSM SecureString)은 그대로 유지한다.

## DEC-202 — 2026-12-23 Dev AI V0.1 오픈베타의 공개를 승인한다 (RPL-557)

- 범위: 이메일 가입, 로그인, 비밀번호 재설정, Google 가입과 로그인, MCP 연결과 해제. 운영자 승인 없이 누구나 가입하는 공개 가입이며, 검증을 마친 뒤 다시 닫지 않는다. Google이 실패하면 Google만 끄고 이메일 기반 이용은 유지한다.
- 이 항목은 이미 내린 결정의 기록이다. 새 승인이나 계약 발효가 아니며, 공개가 완료됐다는 기록도 아니다. 관련: DEC-197.
- 문제가 있으면 그 기능을 끄는 규칙(DEC-197, 인증 계약 부록 S)은 그대로다. "다시 닫지 않는다"는 이 규칙을 없애지 않는다.
- 출처: 2026-12-23 Owner 지시(Dev AI Main 세션 전달, 공개 링크 없는 대화 기록).

## DEC-203 — 2026-12-23 Claude 연결 허용 화면에 계정을 가려서 표시한다 (RPL-644)

- 이용자가 어느 계정으로 연결하는지 알 수 있게 계정을 보여 주되 일부를 가린다.
- 이 항목은 이미 내린 결정의 기록이다. 새 승인이나 계약 발효가 아니다.
- 출처: 2026-12-23 Owner 결정(Dev AI Main 세션 전달, 공개 링크 없는 대화 기록).

## DEC-204 — 2026-12-23 개인 문서 허브의 저장 핵심(P5) 구현을 AI에 위임하고 병렬로 진행한다 (RPL-633)

- 범위: 문서와 사용량을 함께 저장하는 저장소 구현. 배포와 공개는 포함하지 않는다.
- 이 항목은 이미 내린 결정의 기록이다. 새 승인이나 계약 발효가 아니며, 문서 허브 계약은 Proposed 그대로다.
- 출처: 2026-12-23 Owner 결정(Dev AI Main 세션 전달, 공개 링크 없는 대화 기록).

## DEC-205 — 2026-12-24 문서 허브 화면은 첫 버전부터 휴대폰 한 장(A)과 PC 나란히(B)를 함께 구현한다 (RPL-633)

- 휴대폰은 한 번에 한 화면만 보여 주고, PC는 화면을 나란히 보여 준다. 블록 편집기, 공동 편집, 별도 저장소는 제외한다.
- 이 항목은 이미 내린 결정의 기록이다. 새 승인이나 계약 발효가 아니다.
- 출처: 2026-12-24 Owner 결정(Dev AI Main 세션 전달, 공개 링크 없는 대화 기록).

## DEC-206 — 2026-12-24 문서 허브의 본인 확인 코드(P9)와 연결 코드(P7) 구현을 AI에 위임한다 (RPL-633)

- 구현만 위임한다. AWS 적용, 배포, 공개, 권한 변경은 포함하지 않는다.
- 이 항목은 이미 내린 결정의 기록이다. 새 승인이나 계약 발효가 아니다. 문서 허브 계약 §13의 결정 항목(DH-1~12)을 정하지 않으며, 인증 계약 부록 P.6의 문서 허브 규칙을 발효시키지 않는다.
- 출처: 2026-12-24 Owner 결정(Dev AI Main 세션 전달, 공개 링크 없는 대화 기록).

## DEC-207 — 2026-12-24 Dev AI 메일 디자인 구현을 시작한다 (RPL-642)

- 구현 착수만 정한다. 병합, 배포, 실제 발송은 포함하지 않는다.
- 이 항목은 이미 내린 결정의 기록이다. 새 승인이나 계약 발효가 아니다.
- 출처: 2026-12-24 Owner 결정(Dev AI Main 세션 전달, 공개 링크 없는 대화 기록).

## DEC-208 — 2026-12-24 Shared Notification 한정으로 ADR-0023 §8의 JPA·별도 Worker 의무 예외를 승인한다 (RPL-577)

- 승인 원문 1(2026-12-24 Owner, Platform Main 대화): "ADR-0023 §8의 JPA 및 별도 Worker 의무에 대한 Shared Notification 한정 예외를 승인한다. RPL-599 저장소 중립적 Outbox 계약을 유지한다."
- 승인 원문 2(2026-12-24 Owner, Platform Main 대화): "ADR-0027 최종 변경 범위를 확인하고 발효 절차를 준비한다. 발효 조건을 충족한 뒤 RPL-579·580 구현을 시작한다. 독립적으로 준비할 수 있는 후속 알림 작업은 병렬 진행한다."
- 범위: 예외는 ADR-0027이 main에서 발효한 때부터 적용한다. 대상은 알림 Consumer·Dispatch·예약 발화·알림용 DynamoDB Relay다. 제품의 일반 내부 Job은 제외한다. 전환기 Aurora Relay 포함 여부는 원문에 없어 미확정이며 포함으로 읽지 않는다. ADR-0023 §8의 일반 규칙은 그대로다. 일반화는 별도 Owner Gate다(ADR-0030 §10 결정 10).
- 'RPL-599 계약 유지'는 ADR-0030 발효가 아니다. ADR-0030은 계속 proposed다.
- 미승인 범위: ADR-0027 발효(발효 조건 미충족 항목이 남아 있다), 계정 단위 SES 평판 위험 수용(O-14), 독립 검수 기록은 이 항목으로 승인되지 않는다.
- 출처: 2026-12-24 Owner가 Platform Main 대화에서 직접 지시(공개 링크 없는 대화 기록). 근거: ADR-0027 §4.4, ADR-0023 §8 상호 참조. Jira: RPL-577.
- 보완(RPL-577 준비, 2026-12-24): 위 범위 중 보조 Lambda(SES 결과 수신, Outbox 측정, 만료된 sending 보정)의 대상 여부는 미확정이다(Owner 결정 C-2). 그때까지 예외 대상으로 읽지 않는다. 전환기 Aurora Relay 포함 여부도 원문에 없어 미확정이다.

## DEC-209 — 2026-12-24 문서 허브 핵심 코드 세 가지의 구현을 AI에 위임한다 (RPL-633)

- 위임 범위: (1) AI 도구의 문서 조회와 생성, (2) 새 OAuth 권한과 재동의, (3) 계정 삭제 때 문서 허브 자료 정리. 구현, 검수, CI까지다.
- 별도 승인: 구현 PR의 병합, AWS 적용(표와 실행 권한 포함), 실제 이용자 자료 삭제, 새 권한 공개, 문서 허브 공개, 운영 배포.
- 지킬 것: 기존 `mcp:read`에 문서 접근을 넣지 않는다. AI 도구에 문서 수정, 삭제, 이동을 더하지 않는다.
- 이 항목은 이미 내린 결정의 기록이다. 새 승인이나 계약 발효가 아니다. 문서 허브 계약 §13의 결정 항목(DH-1~12)을 정하지 않는다.
- 출처: 2026-12-24 Owner 결정(Dev AI Main 세션 전달, 공개 링크 없는 대화 기록).

## DEC-210 — 2026-12-26 탈퇴 뒤 문서 허브의 활성 저장소 문서를 7일 안에 지우는 방향을 승인한다 (RPL-633)

- 결정: 탈퇴 처리 뒤 활성 저장소의 문서를 7일 안에 지운다. 기준 시각은 `withdrawnAt`이다. 접근 차단은 탈퇴 즉시다. 7일은 데이터 삭제 기한이다.
- 백업을 복원하면 지운 계정과 문서가 다시 보이지 않도록 재삭제 순서를 계약에 둔다(문서 허브 계약 §10.3).
- 법률 검토 전에는 새로운 외부 개인정보 정책을 확정하거나 공개하지 않는다.
- 이 항목은 방향 승인이다. 기한 초과 처리, 지움 표시 40일(DH-13), 옛 표 없음 처리(DH-14)의 세부는 구현 전 독립 검수와 Owner 확인을 거친다. 계약 발효와 구현 승인은 아니다.
- 근거: 문서 허브 계약 §10, 인증 계약 부록 N.10. Jira: RPL-633.
- 출처: 2026-12-26 Owner 결정(Main 세션 전달, 공개 링크 없는 대화 기록).

## DEC-211 — 2026-12-26 SSM 설정·비밀 계약의 결정 5건(예외는 S1·S5)을 승인한다 (RPL-636)

- 승인 원문(2026-12-26 Owner): "SSM S1~S5와 Notification N1~N3의 기존 결정 자료를 재사용한다. 특히 S1·S5·N1의 기존 계약 대비 예외와 변경 사항을 명확히 표시한다. 이미 승인한 결정 4건은 다시 묻지 않는다. Owner 결정 이후 계약 발효 및 기존 승인 범위의 구현을 이어간다." 이어서: "전부 허가하니까 나한테 뭍지마 오너결정임".
- 해석: 위 승인을 Main이 추천안 A 8건(S1·S2·S3·S5·S7, N1·N2·N3)의 승인으로 해석했다(추천안 A로 해석). 이 DEC는 그중 SSM 5건을 기록한다. 원문에 "추천안 A"라는 문구는 없다.
- 승인 범위: 계약 13절 결정 1(S1 예외 규칙), 2(S2 VPC Lambda 경로 검증 방향), 3(S3 재읽기 주기와 재시도), 5(S5 기존 `/dev/platform/*` 예외), 7(S7 설정 목록 정본 위치). 결정 4·6·8·9는 이 DEC가 바꾸지 않는다.
- 기존 계약 대비 예외: S1은 DEC-201의 "일반 설정은 SSM String" 기본값에 대한 예외다. 비밀이 아니고, 한 서비스만 쓰고, 배포할 때만 바뀌고, 설정 목록에 예외로 적힌 값만 Terraform 환경 변수로 넣는다. S5는 DEC-201의 새 경로 규칙에 대한 예외다. 기존 `/dev/platform/*` 이름은 정확히 등록해 유지하고, 새 값은 `/ranikun/<환경>/<서비스>/<이름>`만 쓴다. 옛 경로 아래에 새 값을 추가하지 않는다. 표는 계약 13.1절.
- 상태: 계약은 Proposed 그대로다. 이 DEC는 승인 기록이며 계약 발효가 아니다. 구현, AWS 리소스 변경, 배포는 포함하지 않는다. S2의 AWS 시험은 별도 승인 대상이다.
- 결정 8은 둘로 나눠 본다. 8a(비밀 값을 Terraform 상태에 두지 않음)는 DEC-201 "값은 state에 넣지 않는다"에 근거가 있다. 8b(비밀 아닌 String의 관리 주체)는 기록이 없어 Owner 확인이 필요하다(UNKNOWN). "이미 승인한 결정 4건은 다시 묻지 않는다"는 Owner가 4건(결정 4·6·8·9)을 승인했다고 말한 근거다. 개별 승인 기록 위치는 찾지 못했다.
- 발효 전 남은 조건: 계약 16절(결정 8 보완 DEC, 8b 확인, 독립 검수, 상태 표시 정리). S1 예외를 설정 목록에 적는 방식(8.1절 `terraform-env` 안)은 8.1절 고정 필드와 맞는지 확인 전이다.
- 문서: `docs/contracts/backend-service-foundation/configuration-and-secret-management-contract.md` 13.1절.
- 출처: 2026-12-26 Owner 결정(Main 세션 전달, 공개 링크 없는 대화 기록). Jira: RPL-636.

## DEC-212 — 2026-12-26 Notification 설계 3건(N1·N2·N3)을 승인하고 발효 전 조건을 정리한다 (RPL-578·599)

- 승인 원문(2026-12-26 Owner): DEC-211과 같다. "전부 허가하니까 나한테 뭍지마 오너결정임".
- 해석: 추천안 A 8건 승인으로 해석했다(추천안 A로 해석). 이 DEC는 Notification 3건을 기록한다.
- N1(ADR-0027 발효 조건): 계정 단위 메일 평판 위험(O-14)을 발효 조건에서 뺀다. 대신 "실제 메일 발송을 켜기 전 필수 조건"으로 둔다. 확인 전에는 알림 메일을 보내지 않는다. 이는 위험 수용이 아니다. 남는 위험: 같은 SES 계정에서 알림 메일의 반송·불만이 늘어 자동 중단이 발동하면 인증 메일 도달도 영향받을 수 있다.
- N2(밀린 건 재전달): DynamoDB Outbox에 밀린 건이 있을 때 예약으로 짧게 도는 보조 Lambda를 쓴다. 상시 실행 서버는 두지 않는다. 이는 DEC-208 한정 예외 안이다. PostgreSQL Outbox의 실행 방식은 이번에 정하지 않는다(ADR-0023 방식 유지). 보조 Lambda 나머지 대상(SES 결과 수신, Outbox 측정, 만료 sending 보정)의 미확정(C-2)은 이 승인으로 정해지지 않았다.
- N3(중복 확인 기록과 재발행): 소비자의 중복 확인 기록은 30일 보관하고(첫 기록 시각 기준), 같은 이벤트의 재발행은 첫 발행 시도 뒤 14일까지만 한다. 14일이 지났거나 첫 시도 시각을 알 수 없으면 자동 재발행하지 않고 사람이 확인한다. 계산: 30일 − 큐 보관 14일 − 여유 2일 = 14일. 이 규칙은 내부 이벤트 전달에만 적용한다. 외부 메일·푸시의 unknown_outcome 자동 재발송 금지는 그대로다(DEC-199).
- 상태: ADR-0027·ADR-0030·상세 설계 모두 현재 상태(proposed, in_review) 그대로다. 이 DEC는 발효가 아니다. 상세 설계 6.3절의 16일 값은 발효 기록 커밋에서 30일로 바꾼다.
- 문서: ADR-0027 §2(발효 조건 변경 기록)·§4.4, ADR-0030 §10 결정 8·9, 상세 설계 §6.3.
- 출처: 2026-12-26 Owner 결정(Main 세션 전달, 공개 링크 없는 대화 기록). Jira: RPL-578, RPL-599.
- 반영 기록: 발효 기록 커밋이 아니라 발효 전 검수 PR에서 반영했다. 값은 같고 시점만 다르다. 검수받지 않은 계약 변경을 피하려는 절차 보정이며 Owner 결정이 아니다.
- 정정(2026-12-28, 앞 두 줄 관계): 위 '상태' 줄의 "발효 기록 커밋에서 30일로 바꾼다"는 시점 문구다. 위 '반영 기록'대로 발효 전 검수 PR에서 이미 30일로 반영했다. 승인 내용과 값은 바뀌지 않는다.

## DEC-213 — 2026-12-26 Memory의 첫 버전 설계 방향과 계약 초안·티켓 준비를 승인한다 (RPL-656)

- 결정(가): 사용자가 직접 작성·수정·삭제하는 짧은 Memory 목록을 첫 버전의 설계 방향으로 승인한다.
- 결정(나): AI의 Memory 접근은 첫 버전에서 읽기 전용으로 제한하는 방향을 검토한다. 이 항목은 검토 대상이며 확정이 아니다.
- 결정(다): Memory 계약 초안, 티켓, 설계 준비를 승인한다.
- 별도 결정(라): 새 핵심 구현, 자동 기억 추출, 벡터 DB 도입, 공개 범위 변경은 이 DEC에 포함하지 않는다. 각각 별도 결정으로 다룬다.
- 결정(마): Document Hub 공개까지 Memory 준비를 미루지 않는다.
- 상태: `memory-contract.md`는 제안(Proposed)이다. 이 기록은 발효가 아니다. 구현, 공개, 배포 승인도 아니다. 쓰기 경로를 웹으로 한정하는 것은 Memory 계약의 제안(D-2·D-3)이며 결정이 아니다.
- 문서: `docs/contracts/backend-service-foundation/memory-contract.md`. 삭제·복원 규칙은 문서 허브 계약 §10(Proposed)을 참조한다.
- 출처: 2026-12-26 Owner 결정(공개 링크 없는 대화 기록). Jira: RPL-656.

## DEC-214 — 2026-12-28 Document Hub 삭제 표시 40일 보관 방향을 조건부로 승인하고 기본 꺼짐을 유지한다 (RPL-633)

- 승인 원문(2026-12-28 Owner): "삭제 표시 40일 보관 방향을 조건부 승인한다. 모든 복원 가능한 백업의 보존기간, 삭제 표시 보존기간, 계정 삭제 및 복원 계약을 대조한다. 삭제 표시에는 제목·본문 등 원문을 보관하지 않는다. 계정 삭제 시 삭제 표시를 제거하더라도 백업 복원에서 데이터가 되살아나지 않음을 검증한다." 이어서: "Document Hub 기본 OFF를 유지한다."
- 승인 범위: 이용자가 지운 문서의 삭제 표시를 지운 시각 뒤 40일 남기는 방향(문서 허브 DH-13)이다. 복원 때 옛 표에서 표시를 읽어 되살아난 문서를 다시 지우는 방식(DH-9)은 같은 조건을 따른다.
- 조건(Owner 원문 요지): 모든 복원 가능한 백업의 보존기간, 삭제 표시 보존기간, 계정 삭제 및 복원 계약을 대조한다. 삭제 표시에는 제목·본문 등 원문을 보관하지 않는다. 계정 삭제 시 삭제 표시를 제거하더라도 백업 복원에서 데이터가 되살아나지 않음을 검증한다.
- 계약의 해석(Owner 원문 아님): 되살릴 수 있는 백업의 종류(PITR, 수동 백업, AWS Backup, 내보내기, 표를 지울 때 생기는 백업)를 대상으로 보존 기간이 35일 이하이고 표시 기간(40일)보다 짧은지 대조한다. 이 확인은 켜기 전에 한다.
- 승인이 아닌 것: Document Hub 켜짐, 발효, 구현 위임, 공개. 기본 꺼짐을 유지하므로 웹·AI 기능은 켜지지 않는다.
- 해석: 옛 표 삭제 기한(허브 §10.3, 재삭제 표시일 + 5일 이내)은 계약 문서의 제안이며 Owner 승인 사항이 아니다.
- 상태: 문서 허브 계약은 Proposed 그대로다. 켜기 전 확인을 마친 뒤에도 별도 Owner 확인 없이 발효하지 않는다.
- 문서: docs/contracts/backend-service-foundation/document-hub-contract.md §10.0·§10.1·§10.3·§10.5·§12·§13(DH-9·DH-13).
- 출처: 2026-12-28 Owner 결정(공개 링크 없는 대화 기록). Jira: RPL-633.

## DEC-215 — 2026-12-28 Memory 방향과 계약 설계를 승인한다. 구현 위임·발효·공개는 아니다 (RPL-656)

- 승인 원문(2026-12-28 Owner): "* Web 우선 * 사용자 직접 작성·수정·삭제 * 별도 테이블 * 탈퇴 후 7일 이내 활성 데이터 삭제 목표 * MCP 별도 읽기 전용 권한 * 초기 사용자당 100개 / 위 방향의 계약·설계를 승인한다. 기존 Jira와 계약을 대조하고 핵심 구현 위임 범위 및 시험 기준을 제출한다. 자동 기억 추출, 벡터 DB, AI 쓰기 권한은 이번 범위에서 제외한다."
- 승인한 방향: Web 우선, 사용자 직접 작성·수정·삭제, 별도 테이블, 탈퇴 후 7일 이내 활성 데이터 삭제 목표, MCP 별도 읽기 전용 권한, 초기 사용자당 100개.
- 원문 해석: 원문은 기존 Jira와 계약을 대조하고 핵심 구현 위임 범위와 시험 기준을 제출하라고 한다. 이 결정은 그 제출을 대신하지 않으며 구현을 위임하지 않는다.
- 승인하지 않은 것(후보로 남긴다): 계정 총량 100,000바이트, 항목 1,000자, 지움 표시 40일의 Memory 적용, 권한 이름(`memory:read`)과 도구 이름(`memory_list`), 백업 보존과 탈퇴 처리 기한 등 법률 숫자. 법률 확인과 측정 뒤에 정한다.
- 제외(이번 범위 밖): 자동 기억 추출, 벡터 DB, AI 쓰기 권한.
- DEC-213의 (나) 검토 항목을 이 결정으로 확정한다.
- 상태: memory-contract.md는 Proposed 그대로다. 이 결정은 발효, 구현 위임, 배포, 공개가 아니다. 읽기 권한은 권한 개정이 발효하기 전에는 켜지 않는다.
- 문서: docs/contracts/backend-service-foundation/memory-contract.md. 문서 허브 계약 §10을 참조한다.
- 출처: 2026-12-28 Owner 결정(공개 링크 없는 대화 기록). Jira: RPL-656.

## DEC-216 — 2026-12-28 Document Hub 계약 방향 10개를 승인한다. 발효·구현 위임·AWS 적용·권한 활성화·공개·실제 삭제·복원은 아니다 (RPL-633)

- 승인 원문 요지(2026-12-28 Owner): "추천한 계약 10개를 기본 방향으로 승인하되 다음 조건을 반영한다." 조건은 한도, 계정 확인, 권한 분리, MCP 전용 경로, 암호화 키, 백업·삭제 표시 기간, 탈퇴 뒤 7일 삭제, 복원 재삭제, 휴지통 제외와 기본 문서함, 출시 전 꺼짐·쓰기 중단·보안상 전체 차단의 구분이다. 6·7번 기간은 법률 확인 전까지 잠정값으로 둔다. 원문 전체는 공개 링크 없는 대화 기록이다.
- 승인한 방향:
  - 한도: 계정당 10MB 등 계약 §5의 값을 쓴다(10MiB, 문서당 102,400바이트). UTF-8 바이트 기준이고, 동시 요청의 한도 초과와 중복 생성을 막는다. 설정값으로 관리한다(배포 설정 연결은 구현 전).
  - 계정 확인: 요청마다 인증과 소유권을 확인한다.
  - 권한: MCP 읽기와 생성을 나누고, 기존 연결은 재동의를 요구한다.
  - MCP: 전용 접근 경로와 최소 권한을 유지한다.
  - 암호화: AWS 기본 암호화 키를 쓴다.
  - 기간: 백업 최대 35일, 삭제 표시 40일은 기존 조건부 승인을 유지한다. 법률 확인 전까지 잠정값이다.
  - 탈퇴: 활성 데이터를 7일 안에 지우는 목표와 매일 확인·실패 알림을 유지한다. 법률 확인 전까지 잠정값이다. `CLOSED` 지우기(W6, 91~100일)는 이번 결정에 없어 미정이다.
  - 복원: 삭제 자료를 다시 지우고, 검증이 실패하면 서비스를 연결하지 않는다.
  - 휴지통은 MVP에서 제외한다. 카테고리를 고르지 않으면 기본 문서함에 저장하는 방안을 승인한다(세부는 작성자 제안, 구현 전).
  - 카테고리: 문서가 남은 카테고리의 삭제·이동 계약을 명확히 한다(Owner 원문). 세부는 아래 작성자 구체화를 본다.
  - 상태: 출시 전 꺼짐, 쓰기 중단(조회·다운로드 유지), 보안상 전체 차단(읽기 포함 차단)을 나눈다(Owner 원문).
- 승인하지 않은 것(각각 기존 Owner Gate 유지): 계약 발효(DH-1), 구현 위임, AWS Apply, 실제 데이터 삭제·복원, 새 권한 활성화, 기능 켜짐과 일반 공개, 보호 대상 병합.
- 미정으로 남긴 것: DH-1(발효), DH-8의 W6(`CLOSED` 지우기 시점), DH-15(돌아온 이용자의 지운 카테고리 이름과 수정 전 본문), DH-16(보안상 전체 차단의 오류 코드·이유·해제), DH-17(`documents:create`만 가진 연결의 기본 문서함 흐름).
- 작성자 해석(Owner 원문 아님, 확인 요청): (1) 원문의 10MB·100KB를 계약의 10MiB·102,400바이트로 옮겼다. (2) "AWS 기본 암호화 키"를 DynamoDB 기본 설정인 AWS 소유 키로 적었다. (3) DH-12는 출시 전 꺼짐에서 조회 경로를 두지 않고, 조회 유지는 쓰기 중단 상태에만 둔다.
- 작성자 구체화(Owner 원문 아님, 확인 요청): (1) 문서가 남은 카테고리는 지울 수 없다(`CATEGORY_NOT_EMPTY`, 기존 규칙). 카테고리 삭제는 문서를 지우거나 옮기지 않는다. 문서 옮기기는 수정이며 한꺼번에 옮기기는 MVP 밖이다. (2) 세 상태 모두에서 탈퇴 삭제와 운영 삭제는 계속한다. 운영 삭제는 §10.2의 탈퇴 삭제와 §10.3의 복원 재삭제만 뜻한다. 실제 삭제 실행 승인이 아니다. (3) 이유와 해제 기준(DH-16)은 작성자 제안이며 Owner 결정 대상이다.
- 후속(별도 PR): 허브 OpenAPI와 AI 도구 계약의 오류 목록에 `WRITES_PAUSED`를 추가한다. 인증 계약 부록 N.2의 백업 사본 행은 "확정"으로 적혀 있어 잠정 값과 맞춘다. 인증 계약은 이번 결정에서 고치지 않았다.
- 상태: 문서 허브 계약의 Status는 Proposed 그대로다. 이 결정은 발효, 구현 위임, AWS 적용, 권한 활성화, 기능 공개, 실제 삭제·복원, 병합 승인이 아니다.
- 문서: docs/contracts/backend-service-foundation/document-hub-contract.md (개정 머리, §2, §3.1, §4.5, §4.7, §5, §7.1, §8, §9, §10.0, §10.2, §10.3, §10.5, §11, §12·§12.1, §13).
- 출처: 2026-12-28 Owner 결정(공개 링크 없는 대화 기록). Jira: RPL-633.

## DEC-217 — 2026-12-28 Document Hub 출시 필수 보완(한도 설정, 쓰기 중단, 웹 기본 문서함)의 구현을 AI에 위임한다. 병합·발효·AWS 적용·기능 공개는 아니다 (RPL-633)

- 승인 원문 요지(2026-12-28 Owner): RPL-633의 기존 승인 계약을 충족하기 위해 세 기능의 구현을 위임한다. Memory 신규 구현 위임은 아니다. 범위는 A(저장·API 한도 설정화), B(쓰기 일시 중단), C(웹 기본 문서함)이며, AWS Apply, 실제 삭제·복원, 기능 공개·Flag ON, 새 권한 발효, 운영 설정 변경, PR 병합, PROD Cutover는 제외한다.
- 구현 위임 근거: 이 DEC-217이 세 기능의 구현 위임 근거다. 계약 문서(document-hub-contract.md)와 OpenAPI는 구현 승인의 근거가 아니며, 병합·발효·AWS 적용·기능 공개 승인도 아니다.
- A(Owner 확정): 계정당 10MiB, 문서 200개, 카테고리 30개, 문서당 100KiB, 읽기 분당 60회, 웹 쓰기 분당 20회·일 500회, MCP 생성 분당 10회·일 100회. 누락·잘못된 값·범위 오류는 Fail Closed다. 한도를 줄여도 조회·다운로드·삭제와 탈퇴 삭제는 막지 않는다.
- B(Owner 확정): 웹과 MCP의 일반 생성·수정·이동·삭제를 차단하고, 조회·검색·다운로드는 유지한다. 탈퇴 자료 삭제와 복원 후 재삭제는 중단하지 않는다. 보안상 전체 차단은 이번 구현에 넣지 않고 설계안만 낸다.
- C(Owner 확정): 웹 문서 생성에서 카테고리를 생략하면 기본 문서함을 쓴다. 동시 요청에도 하나만 생성한다. MCP 입력 계약은 바꾸지 않는다.
- 작성자 구체화(Owner 원문 아님, 확인 요청):
  - (1) 설정 이름 9개. 모두 `PLATFORM_DOCUMENT_HUB_` 접두사다: `MAX_STORAGE_BYTES`, `MAX_CATEGORIES`, `MAX_DOCUMENTS`, `MAX_CONTENT_BYTES`, `READS_PER_MINUTE`, `WEB_WRITES_PER_MINUTE`, `WEB_WRITES_PER_DAY`, `AI_CREATES_PER_MINUTE`, `AI_CREATES_PER_DAY`. 허용 범위는 1 이상이고 승인값 이하다. 올리려면 계약을 먼저 고친다. 교차 조건은 하루 한도 ≥ 분당 한도, 문서당 크기 ≤ 계정 용량이다. 기동을 막는 방식도 이 항목이다.
  - (2) 쓰기 중단 설정 `PLATFORM_DOCUMENT_HUB_WRITES`는 `enabled` 또는 `paused`만 받는다. 없거나 다르면 기동하지 않는다. 판정 순서는 인증 → 호출 횟수 → 입력 형식 → 쓰기 중단이다. 중단이면 저장소에 닿기 전에 거부하고, 같은 키 재전송도 앞선 결과를 돌려주지 않고 거부한다.
  - (3) 오류 `WRITES_PAUSED`는 HTTP 503이며 Retry-After를 붙이지 않는다. 켜는 순간 처리 중이던 요청은 끝까지 갈 수 있고, 새 설정으로 바뀐 뒤 들어온 요청부터 거부한다. 운영자 삭제 도구는 이 설정을 읽지 않는다.
  - (4) 중단 확인: 설정값을 바꾼 것만으로는 중단이 아니다. 두 별칭을 바꾼 뒤 웹과 MCP 함수의 제한 시간 중 긴 쪽이 지나고, 두 경로에서 실제 쓰기가 거부되는 것을 확인해야 중단이다. 다시 켤 때도 같다.
  - (5) 전체 차단 설정은 전체 차단을 구현한 버전부터 적용한다. 이번 구현에는 없고, 없다는 이유로 기동을 막지 않는다.
  - (6) 웹 기본 문서함 이름은 `내 문서`다. `categoryId`가 null이나 빈 문자열이면 `INVALID_REQUEST`다. 생략한 요청의 멱등 비교는 '생략'이라는 고정 값으로 하고, 서버가 고른 번호는 쓰지 않는다. 앞선 결과 확인은 기본 문서함을 찾거나 만들기 전에 한다. 문서 수와 용량을 먼저 확인한 뒤 만든다. 이름 충돌이나 한도 오류가 나면 한 번 다시 찾는다. 저장 직전에 지워졌으면 한 번 다시 찾거나 만들고, 그래도 실패하면 `TEMPORARILY_UNAVAILABLE`이다. 이름은 §6 정규화로 비교한다. 이 내부 카테고리 생성에는 이용자의 멱등 키를 쓰지 않는다. 두 거래라 빈 기본 문서함이 남을 수 있다.
  - (7) MCP는 `WRITES_PAUSED`를 그대로 돌려준다. 도구 계약 변경은 별도 PR이다. 그 PR이 병합되고 배포되기 전에는 생성 도구가 `RESULT_UNKNOWN`을 돌려준다.
  - (8) 보안상 전체 차단 설계안(§12.1)과 생성 전용 연결의 해결안 후보(DH-17, 추천: 카테고리 생략 시 기본 문서함을 MCP에도 넓힘)는 설계안이며 결정이 아니다. 재동의 문구와 도구 계약 변경은 별도 승인이다.
- 승인하지 않은 것: 계약 발효(DH-1), AWS Apply와 신규 자원, 실제 삭제·복원, 기능 공개·Flag ON, 새 권한 발효, 운영 설정 변경, PR 병합, Memory, FE 전면 개편.
- 상태: 문서 허브 계약과 OpenAPI의 Status는 Proposed 그대로다. 이 결정은 병합, 발효, AWS 적용, 기능 공개 승인이 아니다.
- 문서: docs/contracts/backend-service-foundation/document-hub-contract.md(개정 머리, §3.1, §4.1, §4.4, §4.7, §5, §7.1, §8, §12.1, §13), docs/contracts/backend-service-foundation/document-hub-openapi.yaml(WRITES_PAUSED, categoryId 생략).
- 출처: 2026-12-28 Owner 결정(공개 링크 없는 대화 기록). Jira: RPL-633.

---

## DEC-218 — 2026-12-28 MCP OAuth 호출 한도(서버 한 대 분당 120회)를 Open Beta 임시값으로 승인한다. 계정별 분당 30회도 근사값이다 (RPL-667)

- 승인 원문 요지(2026-12-28 Owner): MCP OAuth 모드의 인스턴스당 분당 120회 제한을 Open Beta 임시값으로 승인한다. 전역 제한이 아니라 인스턴스 메모리 기반 근사 제한이다. 계정당 분당 30회도 인스턴스별 근사값이며, 별도의 전역 사용량 보증은 하지 않는다.
- 재평가: 호출량, 429 응답률, 함수 비용을 측정해 실제 운영 결과로 값을 다시 정한다. 신규 DynamoDB 카운터 등 별도 구현은 이번 승인에 포함하지 않는다.
- 근거: oh-my-ai PR #831(RPL-667, 계정별 한도 제안). 정본 문구는 oh-my-ai `docs/architecture/remote-harness-model-policy-contract.md` §3.6이다. Owner는 근사 제한임을 계약과 운영 기록에 명확히 남기라고 했다. oh-my-ai §3.6과 `server/README.md`는 아직 이 결정과 맞지 않는다(사용자별 한도의 공유 상태 처리, 120회 '확인 전' 표시). PR 831 병합 뒤 후속 PR에서 맞춘다.
- 상태: 이 dev 병합은 계약 발효가 아니다. 코드 배포 전이라 현재 서버 동작이 아니다. 운영 배포·실제 사용자 시험은 승인 범위 밖이며 NOT_RUN이다. 외부 공개 설정 변경은 이 승인에 포함하지 않는다.
- 출처: 2026-12-28 Owner 결정(공개 링크 없는 대화 기록). Jira: RPL-667.

---

## DEC-219 — 2026-12-28 목적별 문서의 역할·위치·연결·읽기 기준(§13.1~13.4)의 발효 방향을 승인한다 (RPL-294)

- 승인 원문(2026-12-28 Owner): "Foundation #252의 §13.1~13.4 발효 방향을 승인한다. §13.6은 제외한다. 기존 정본 발효 절차를 준수한다." "사용자가 원본 자료 저장을 요청해도 원본 자료의 출처와 문서 유형을 유지하는 해석을 승인한다. 자동 Memory 저장을 허용한다는 의미는 아니다."
- 상태: 발효 방향 승인. `main` 병합부터 적용한다. 근거는 [DEC-179](https://github.com/ranikun-labs/harness-foundation-docs/blob/dffdee746e251e8ab39b2d45feb0402c93980619/docs/decisions/decision-log.md#L6853)(`dev` 기록)의 "`dev` 병합은 발효가 아니다. 발효 여부는 `main` 병합으로 판단한다."이다. Owner가 [PR 258](https://github.com/ranikun-labs/harness-foundation-docs/pull/258)을 `main`에 직접 병합하는 것을 발효 승인으로 본다. 업무 관리 계약이 아니므로 거버넌스 §11.2의 두 단계 절차를 쓰지 않는다. 이 해석은 Owner의 병합으로 확인된다.
- 승인하지 않은 것: §13.5(승인 원문에 없음), §13.6, `dev`의 경계 문서 §4에 있는 나머지 개인 메모 문단(제안), 저장소 공개 설정 변경, 자동 Memory 저장.
- 문서: docs/architecture/backend-service-foundation/documentation-ownership-and-placement.md §13, docs/architecture/local-cloud-human-boundary.md §4(원본 자료 항목만).
- 출처: [Jira RPL-294 코멘트 13148](https://ranikunlabs.atlassian.net/browse/RPL-294?focusedCommentId=13148). Jira: RPL-294.

---

## DEC-220 — 2026-12-28 문서 허브 저장 표의 요청 상한(표 전체 초당 읽기 300, 쓰기 500 요청 단위)을 승인한다. 계산값이며 표 생성·AWS 적용·공개·법률 승인은 아니다 (RPL-633)

- 승인 원문(2026-12-28 Owner): "94 병합과 상한 둘 다 승인". 원문의 94는 oh-my-ai-fe PR 94다. 원문에는 상한 숫자가 없다. 숫자(읽기 300, 쓰기 500)는 Owner에게 제시한 안이다. 제시할 때 단위(요청 단위)는 설명하지 않았고, 이후 Owner에게 보충 설명했다.
- 목적: 갑작스러운 사용량 증가 때 비용이 한없이 늘지 않게 한다. 비용 금액은 비공개라 적지 않는다.
- 값: 표 전체에서 초당 읽기 요청 단위 300, 쓰기 요청 단위 500. 요청 건수가 아니며 모든 이용자가 함께 쓴다. 계산값이며 실측이 아니다. 공개 뒤 사용량을 보고 재평가한다.
- 계약 반영: document-hub-contract.md §5에 한 줄을 추가했다. 기존 계정별 호출 한도와 다른 층이다.
- 승인하지 않은 것: 표 생성, AWS 적용, 기능 공개, 법률 승인.
- 상태: 문서 허브 계약 Status는 Proposed 그대로다.
- 출처: 2026-12-28 Owner 결정(공개 링크 없는 대화 기록). Jira: RPL-633.

---

## DEC-221 — 2026-12-28 Google 로그인의 연결 확인 코드를 연결 요청마다 자동으로 1번 보내도록 개정안을 승인한다. 발효 전이며 main 병합 뒤 효력이다 (RPL-557)

- 승인 원문(2026-12-28 Owner, 오타 그대로): "그리고 코드 받기 버튼 안눌러도 자도응로 발송되게 해야 유저입장에서는 편할듯 프론트에서 페이지 들어가졌으면 자동으로 버튼 누른것처럼 취급하고 버튼 없애야할듯"
- 승인 범위: 연결 확인 코드 발송을 연결 요청(`interactionUid`)마다 자동 1번으로 바꾸는 개정안(부록 M.7.3·M.7.4·M.7.8). 자동 재시도는 없고, 추가 발송은 사용자가 "다시 받기"를 누를 때만 한다(작성자 해석, Owner 원문 아님).
- 반영 경로: Owner가 PR 257을 직접 병합했다. 계약 문장은 PR 257과 이 기록 PR로 반영한다.
- 상태: 개정안이다. 발효 전이며 이 저장소 규칙(DEC-179)에 따라 효력은 `main` 병합 뒤에 생긴다. 구현 전이다. oh-my-ai-fe의 화면 주석은 아직 "버튼을 누를 때만"이다.
- 승인하지 않은 것: 기능 공개, 실제 자동 발송 시험, 배포. 이 결정은 공개 승인이 아니다.
- 출처: 2026-12-28 Owner 결정(공개 링크 없는 대화 기록). Jira: RPL-557.

## DEC-222 — 2026-12-28 이메일로 가입하고 이메일로 로그인하도록 통일하는 개정안과 로그인 서버·화면 구현 진행을 승인한다. 발효 전이며 main 병합 뒤 효력이다 (RPL-673)

- Owner 답(2026-12-28): 질문 "가입과 로그인을 이메일로 통일하고, 로그인 서버와 화면 구현까지 진행해도 될까요?"에 대해 "이메일로 통일 진행".
- 승인 범위: 가입은 아이디 입력 없이 이메일로 하고, 로그인은 이메일로 한다. 로그인 서버와 화면 구현을 진행한다. 계약 개정안은 platform-v2-auth-contract.md §3.10.b(PR 261)에 있다.
- Main 구현 판단(Owner 결정 아님): 저장 방식 안 A(기존 항목 유지, DB 이전 없음, 가입 표식 해시와 만료 시각만 추가), 기존 아이디 로그인 기한 없이 유지, 가입 표식의 세부 설계.
- DEC-162·DEC-166(로그인 ID 규칙)과의 관계: DEC-162·DEC-166은 그 결정에 따라 만든 아이디(이용자가 정한 아이디)에 계속 적용된다. ASCII 기반 정규화와 `[a-z0-9._-]`, 4~32자 규칙이다. 서버가 만드는 아이디의 형식과 규칙은 Main의 구현 판단이다.
- 상태: 개정안이다. 발효 전이며 효력은 `main` 병합 뒤에 생긴다. 구현 전이다.
- dev 병합: DEC-223 적용 전까지는 Owner 승인이 필요하다.
- 재설정 메일의 아이디 줄(2026-12-29 Owner 결정): 아이디를 직접 정한 기존 이용자의 메일에는 유지하고, 이메일로 가입한 계정의 메일에서는 뺀다. 서버가 만든 내부 아이디는 어느 메일에도 적지 않는다. 아이디 로그인을 계속 지원하기 때문이다. 3단계 전 "사용 중 비밀번호 계정 0개" 점검은 그대로 유지한다.
- 승인하지 않은 것: 병합, 서버 배포, 공개. 이 세 가지는 별도 Owner 승인이 필요하다. 개인정보처리방침 개정 시점, 잠금 악용 위험 수용, 로그인 실패 문구 변경도 Owner 결정으로 남는다.
- 출처: 2026-12-28 Owner 결정(공개 링크 없는 대화 기록). Jira: RPL-673.

## DEC-223 — 2026-12-28 로그인·인증 PR의 dev 병합을 독립 보안 검수 통과 뒤 AI가 하도록 결정한다. 그 밖의 제품 보안·권한 변경과 배포·공개·main·운영 DB·비밀값은 Owner 확인을 유지한다 (RPL-674)

- Owner 답(2026-12-28): 질문 "로그인·인증 PR도 dev까지는 검수 통과 후 AI가 병합하도록 규칙을 바꿀까요?"에 대해 "ㅇㅇㅇㅇ 좋아용".
- 승인 조건(작성자 구체화, Owner 원문 아님): 독립 보안 검수의 고정 HEAD 판정이 MERGE_READY이고, 같은 HEAD에서 필수 체크가 모두 성공하며, 병합 방식은 rebase merge다. 기존 DEC-080 의 보고만 하는 병합 조건과 같은 틀이다.
- 적용 범위: 로그인·인증 PR 가운데 실제 제품 보안·권한·인증 항목에 해당하는 것의 dev 병합만 바꾼다. 그 밖의 제품 보안·권한 변경은 dev 병합도 지금처럼 Owner 확인이다. 해당 여부가 애매하면 Owner 확인으로 본다.
- 관계: RPL-316, DEC-080의 해당 항목을 일부 바꾼다(적용 뒤). DEC-087·DEC-179도 같은 목록을 따른다. RPL-387은 운영 DB 항목의 정본으로만 언급한다.
- 미정: 결정 기록 문서와 계약 문서에서 인증(auth) 이름 때문에 Owner 확인이 되던 경로가 같은 조건으로 바뀌는지는 미정이다. RPL-674에서 정한다.
- 유지되는 Owner 확인 목록(질문 앞 설명에서 안내한 내용, 대화 기록 기준): 배포, 공개, main 병합, 운영 DB 변경, 비밀값, 병합 규칙 파일 변경.
- 적용 시점(MUST): 하네스 규칙과 가드가 이 결정에 맞게 바뀌기 전까지는 지금 절차를 따른다. 이 기록만으로 병합 절차가 바뀌지 않는다.
- 자동 공개: dev 병합이 곧바로 공개되는 자동 배포를 켜기 전에 Owner에게 다시 확인받는다(MUST).
- 상태: Owner 답은 위와 같다. 적용은 하네스 규칙 변경 PR과 가드 반영 뒤에 한다.
- 출처: 2026-12-28 Owner 결정(공개 링크 없는 대화 기록). Jira: RPL-674, 관련 RPL-387.

## DEC-224 — 2026-12-29 Dev AI Product가 문서 허브와 로그인 서버의 제품별 AWS 운영을 단계적으로 직접 맡는다 (RPL-647, RPL-633)

**Status:** accepted (Owner 결정 2026-12-29). 결정됨. 구현·적용은 아직 아님.
**Owner / scope:** 제품별 AWS 운영 책임(문서 허브, 로그인 서버)
**Decision date:** 2026-12-29
**Approval source:** Owner 결정, RPL-647 코멘트 13272와 그 다음 원문 코멘트. 기록자는 Platform Main 세션이다.
Jira: RPL-647 (제품별 AWS 운영 책임), 관련 RPL-633 (문서 허브 AWS 준비)

결정:

- Dev AI Product가 문서 허브와 로그인 서버의 제품별 AWS 운영을 직접 담당하도록 단계적으로 옮긴다.
  - 1단계: 배포와 되돌리기를 Dev AI Product가 직접 한다.
  - 2단계: 전용 Terraform의 계획(plan)과 적용(apply) 책임을 Dev AI Product가 맡는다. 아래를 모두 갖추고 검증한 뒤에만 옮긴다. 그 전에는 지금 담당이 유지된다.
    - 전용 State와 리소스 경계 확인
    - 제품별 최소 권한
    - 공통 인프라와 충돌하지 않는 적용·되돌리기 계약
- 활성화와 매번의 적용은 기존 Owner 승인을 그대로 유지한다.
- Platform에 남는 책임: 공통 IAM 상한, 네트워크, 공유 API 경로, OAuth·MCP 공유 Terraform, 공통 모듈·CI/CD, 계정 전체 비용과 운영 안전성.
- 현재 위치(기록자 설명, Owner 원문 아님): 로그인 서버 경로는 로그인 서버 전용 Terraform에, API 자체와 문서 허브 경로는 Platform Terraform에 있다. State는 옮기지 않는다.

관계:

- 이전 기록 "DEC-번호 미정(RPL-566)" 항목(2026-12-21, 세션별 책임)은 AWS·Terraform·CI/CD를 Ranikun Main(Platform)에 둔다. 이 결정은 그중 문서 허브와 로그인 서버의 제품별 AWS 운영 책임만 Dev AI Product로 옮긴다. 나머지 Platform 책임은 그대로다.
- 이 기록에서 Platform은 그 공통 인프라 책임을 뜻한다.
- DEC-085(IAM·OIDC·GitHub 설정은 운영 세션이 변경)는 그대로다. 제품 전용 Terraform에 든 실행 역할 정책을 누가 바꿀지는 2단계 준비에서 정하고 Owner 승인을 받는다. 그 전에는 운영 세션이 맡는다.

하지 않는 것:

- 운영 중인 공유 Terraform State를 이번 작업에서 이동하지 않는다.
- 기존 Owner Gate를 완화하지 않는다.
- DEV 전체 관리자 SSO를 영구적인 권한 분리로 보지 않는다.

상태: 결정됨. 구현, 권한 변경, AWS 적용은 이 결정의 범위가 아니며 각각 별도 승인을 받는다.
출처: 2026-12-29 Owner 결정. Jira: RPL-647 (코멘트 13272), 관련 RPL-633.

## DEC-226 — 2026-12-29 일반 안내서와 일반 시험 파일은 이름의 단어만으로 Owner 확인 대상이 되지 않게 한다. 계약·규칙·보안 경계 파일은 그대로 보호한다 (RPL-674)

**Status:** accepted (Owner 결정 2026-12-29). 결정됨. 적용은 하네스 가드 PR이 Owner 확인을 거쳐 병합된 뒤다.
**Owner / scope:** 하네스 Owner 확인 경로의 파일 분류(일반 안내서·일반 시험 파일, 보호 대상 파일)
**Decision date:** 2026-12-29
**Approval source:** Owner 결정(공개 링크 없는 대화 기록). Jira: RPL-674. 관련: DEC-223.
번호: DEC-225는 열린 PR 275가 쓰므로 비워 둔다.

Owner 원문(인용):

- "문서와 시험 파일을 파일명 키워드만으로 보호 대상으로 분류하는 문제를 수정한다. 단, 확장자만으로 전체 파일을 무조건 보호 해제하지 않는다."
- "일반 안내서 및 일반 시험 파일: 이름만으로 보호하지 않음"
- "Governance 계약, 병합 규칙, 보안 경계, 필수 검증 장치: 기존 보호 계약 유지"
- "코드와 문서가 섞인 PR: 전체 변경의 최고 위험도 적용"
- "dev 병합과 정책 발효는 별도 판단"
- "저장소별 dev 배포·공개 연계 여부 확인"
- "보호 규칙 변경의 병합 및 발효는 별도 Owner Gate를 유지한다."

결정:

- 일반 안내서와 일반 시험 파일은 파일 이름이나 경로에 auth·permission·migration·secret 같은 단어가 있다는 이유만으로 Owner 확인 대상으로 분류하지 않는다. (작성자 구체화, Owner 원문 아님)
- 확장자만으로 전체 파일을 보호 해제하지 않는다. 어떤 경로를 예외로 둘지는 하네스 정책의 허용 목록으로 정한다. (작성자 구체화, Owner 원문 아님)
- Governance 계약, 병합 규칙, 보안 경계, 필수 검증 장치는 기존 보호 계약을 그대로 유지한다.
- 코드와 문서가 섞인 PR은 전체 변경 가운데 가장 높은 위험도를 적용한다.

관계:

- DEC-223이 "미정"으로 둔 문서 이름 부분을 정한다. DEC-223의 로그인·인증 PR 결정은 그대로다. DEC-223 본문은 고치지 않는다.
- 계약 문서는 제품 인증 계약을 포함해 계속 보호한다. 결정 기록 문서처럼 분류가 애매하면 Owner 확인 대상으로 본다. (작성자 구체화, Owner 원문 아님)

하지 않는 것:

- dev 병합과 정책 발효는 이 기록의 범위가 아니며 별도로 판단한다. 이 기록만으로 병합 절차가 바뀌지 않는다.
- 저장소별 dev 배포·공개 연계 여부는 저장소마다 따로 확인한다.
- 보호 규칙 변경의 병합과 발효는 별도 Owner Gate를 유지한다.

상태: 결정됨. 적용은 하네스 가드 PR이 Owner 확인을 거쳐 병합된 뒤다.
출처: 2026-12-29 Owner 결정(공개 링크 없는 대화 기록). Jira: RPL-674. 관련 DEC-223.

## DEC-227 — 2026-12-29 가입 때 본 처리방침 버전이 서버의 현재 버전과 다르면 가입을 만들지 않는다. 이메일·Google 신규 가입에 같은 규칙을 쓴다 (RPL-673)
- 결정: 신규 가입은 화면이 보여 준 처리방침 버전(`privacyNoticeVersion`, 없으면 1.0)이 서버 설정과 같을 때만 계정을 만든다. 다르면 409 `TERMS_CHANGED`로 답하고 아무것도 만들지 않는다.
- 근거: 계약 §3.10.b(가입 요청), 부록 O.4(Google 확인 요청). 구현 승인은 Owner 2026-12-29 결정(RPL-673).
- 발효: 공개 전이다. 서버 배포 후 설정 1.0 유지, 값을 보내는 화면 배포, 시행일에 설정을 1.1로 바꾼다.

## DEC-228 — 2026-12-29 오픈베타 문서 허브 Web은 개인정보 안내와 삭제 운영 조건을 충족한 뒤 일반 로그인 이용자에게 공개하는 것을 조건부로 승인한다. 시험 계정 전용 제한은 만들지 않는다. 법률·인증·계정 간 격리 조건은 유지한다 (RPL-633)
- 결정: 개인정보 안내와 실제 삭제 운영 조건을 충족하면 일반 로그인 이용자에게 공개한다(Owner 원문). 시험 계정 전용 Allowlist 신규 구현은 하지 않는다.
- 근거: 문서 허브 계약 DH-18, §12.2 8번. 조건 충족 전에는 켜지 않는다. 발효와 AWS 적용은 별도다.
- 유지: 법률·개인정보 동의·인증·계정 간 데이터 격리 조건은 완화하지 않으며, 저장량 및 요청 한도를 유지한다.

## DEC-229 — 2026-12-29 탈퇴한 이용자의 문서 보존은 7일을 기본으로 하고, 탈퇴 5일째부터 자동 삭제를 시작해 7일 안에 끝낸다. 14일 보존은 채택하지 않는다 (RPL-633)
- 결정(정책 목표): 탈퇴 즉시 접근 차단. 만료 데이터는 탈퇴 5일째부터 기존 삭제 도구로 자동 삭제를 시작해 최대 7일 안에 완료한다. 법적 삭제 기한이 즉시 또는 더 짧으면 그 기준을 우선한다. 실패는 재시도하고 기존 알림에 연계한다. Web·MCP에 같은 문서 삭제 계약을 적용한다. 14일 보존안은 채택하지 않는다.
- 계산 기준(제안, 구현 검수에서 확정): 탈퇴한 날을 1일째로 센다. `withdrawnAt`에서 4×24시간이 지난 뒤 첫 일일 실행부터 지운다.
- 개별 승인: 정상적인 자동 삭제마다 Owner 개별 승인을 요구하지 않도록 제한된 실행 권한을 설계한다. 신규 핵심 코드 구현, 실제 삭제 실행(자동 삭제를 켜는 것 포함), IAM 권한 변경은 별도 Owner 승인 뒤에만 한다.
- 백업과 복원: 실제 백업 보존 기간과 복원 시 삭제 데이터 부활 방지는 계약 §10.1의 활성화 전 조건 1·3번을 따른다.
- 유지: 매일 확인과 알림만으로 삭제 완료로 보지 않는다. 완료는 강한 일관 읽기로 0건을 확인한 뒤에만 적는다. 탈퇴 계정 0개는 향후 삭제 의무 충족의 근거가 아니다.
- 현행 유지: 가입 정보와 계정 이력 삭제는 사람이 실행한다(자동 실행 대상이 아니다).
- 구현 상태: 자동 삭제 구현 전, 배포 전. 법률 확인 전 잠정값.

## DEC-230 — 2026-12-29 Dev AI의 지식 기능은 Local 우선을 유지하고, 문서 허브 하나를 웹과 MCP가 함께 쓴다 (RPL-277, RPL-294)

**Status:** accepted (Owner 방향 2026-12-29). 결정됨. 구현·적용·계약 발효는 아님.
**Owner / scope:** Dev AI 지식 기능의 저장·접근 방식(문서 허브, 웹과 MCP)
**Decision date:** 2026-12-29
**Approval source:** Owner 방향(공개 링크 없는 대화 기록). 결정 내용은 RPL-294 코멘트 13436에 기록된 내용이다. Jira: RPL-277, RPL-294.
번호: DEC-225는 열린 PR 275가 쓰므로 비워 둔다.

Owner 원문(인용):

- "현재 AI Knowledge의 독립적인 기능 확장보다 기존 기능을 Dev AI 제품에서 실제로 사용할 수 있도록 연결하는 것을 우선한다."
- "Local 우선 원칙을 유지한다."
- "기존 문서 허브와 MCP·API를 최대한 재사용한다."
- "원격 서버 중심의 아키텍처로 불필요하게 전환하지 않는다."
- "Product의 RPL-633 출시 업무를 차단하지 않는다."

결정(Owner 원문이 아니라 RPL-294 코멘트 13436에 기록된 내용):

- 문서 허브 하나를 웹과 MCP가 함께 쓴다.
- 전체 파일·대화 자동 업로드, 별도 Knowledge 서버, 개념별 새 DB는 도입하지 않는다.
- 문서 허브 출시는 Knowledge 제품의 완료가 아니라 저장·접근 기반이다.

관계:

- DEC-128의 D1·D2·D7 재결정 대기는 그대로다.
- 문서 허브 계약의 Status도 그대로다.
- 관련: DEC-224(문서 허브와 로그인 서버의 제품별 AWS 운영). 기존 결정 본문은 고치지 않는다.
- DEC-228(문서 허브 웹 공개 조건, RPL-633)과 DEC-229(탈퇴 문서 보존, RPL-633)는 이 항목이 바꾸지 않는다.

하지 않는 것:

- 구현, 병합, 배포, 공개, 계약 발효는 이 결정의 범위가 아니다.
- 저장소 분리와 비공개 전환은 승인하지 않는다.

상태: 결정됨. 적용은 별도 작업과 승인 뒤다.
출처: 2026-12-29 Owner 방향(공개 링크 없는 대화 기록). Jira: RPL-277, RPL-294(코멘트 13436).

## DEC-231 — 2026-12-29 문서 허브 탈퇴 데이터 삭제 기한은 탈퇴 후 120시간(5일) 이내로 하고, 첫 실행은 탈퇴 후 24~48시간 사이로 한다 (RPL-633, DEC-229 후속)
- 결정(Owner 2026-12-29): 삭제 기한은 `withdrawnAt` + 120시간이다. 기한 안에 끝내지 못하면 "기한 초과"로 남긴다. 6~7일째 재시도는 법적 파기 기한 초과를 허용하는 계약이 아니다. 필요하면 최초 삭제 시점을 앞당긴다.
- 시작: `withdrawnAt` + 24~48시간 사이 첫 실행. 이후 매일 실행해 120시간 전에 최소 3번을 확보한다. 120시간을 넘기면 계약 위반으로 기록하고 알린다. 그래도 0건을 확인할 때까지 매일 계속 지우며, 이는 기한 연장이 아니다. 같은 실패가 두 번 이어지면 Owner에게 바로 알린다. 자동 실행은 멈추지 않고, 상태 불일치·설정 오류·모르는 자료 종류인 계정만 삭제를 멈추되 확인과 알림은 계속한다. 삭제 스위치는 기본 꺼짐이고 켜는 것은 별도 Owner 승인이다.
- 대체 관계: DEC-229의 "탈퇴 5일째 시작, 최대 7일 안 완료" 기한 줄과 보존 기본값 7일도 이 결정으로 대체된다. DEC-229 기록은 지우지 않고 남긴다.
- 14일 불채택은 그대로다. 법적 기한이 더 짧으면 그 기준이 우선한다(법률 확인 전 잠정).
- 기록: 사람이 실행하는 도구는 삭제 대장에 단계별로 남기고, 자동 실행은 별도 대장 파일 없이 허브 닫힘 표시와 계정을 가리키는 값이 없는 지표·로그(항목은 계약 §10.2)로 기록한다. 복원 뒤 재삭제는 상태 표가 WITHDRAWN인 계정도 대상으로 한다(작성자 제안, Owner 확인 전).
- 근거와 세부: [document-hub-contract.md](../contracts/backend-service-foundation/document-hub-contract.md) §10.2, §12.2 9번, DH-8.
- 구현 상태: 자동 삭제 구현 전, 배포 전. 계약 상태는 발효 전(Proposed)이다.

## DEC-232 — 2026-12-29 ChatGPT의 초기 문서 권한은 읽기와 생성으로 제한하고, 수정과 삭제는 이번 출시에서 제외한다 (RPL-605)
- 결정(Owner 2026-12-29): 위 제목과 같다. 근거와 세부는 [platform-v2-auth-contract.md](../contracts/backend-service-foundation/platform-v2-auth-contract.md) 부록 T.2·T.5다. 계약은 발효 전이고 문서 권한 스위치는 기본 꺼짐이며, 이 기록은 발효나 켜기의 승인이 아니다.

## DEC-233 — 2026-12-29 제품 배포 계약에 설계 원칙 6개를 반영하고, 목적 없는 스위치는 두지 않으며 출시용 임시 제어와 장애·보안용 차단만 목적과 함께 허용하는 방향을 승인한다 (RPL-459)
- 결정: 원칙과 책임 구분은 [제품 배포 계약](../contracts/backend-service-foundation/product-release-contract.md) 2.1절이 정한다. 한 줄 요약: 목적 없는 스위치는 두지 않는다. 출시용 임시 제어는 목적·책임·제거 조건과 함께, 장애·보안용 차단(Kill Switch)은 목적·책임자와 함께 둘 수 있다(기본 기능에도 가능). 10.4 기대값 파일은 남은 스위치만 담는다.
- 관계: DEC-016을 보완하며 대체하지 않는다. DEC-016 본문은 고치지 않으며, Capability·Entitlement 정의는 그대로다.
- 유지: 법률 고지·동의 의무, 인가 판정, DB Migration 승인, 공개·배포 승인 경계.
- 하지 않은 것: 제품 스위치 제거 구현, 배포, 계약 발효. 스위치 제거는 Product 담당(RPL-673) 작업이다.
- 번호: DEC-225·DEC-230·DEC-232는 열린 PR 275·280·282가 쓰는 중이라 비워 두고 DEC-233을 쓴다.
- 근거: Owner 2026-12-29, Jira [RPL-459](https://ranikunlabs.atlassian.net/browse/RPL-459), [RPL-679](https://ranikunlabs.atlassian.net/browse/RPL-679), [RPL-673](https://ranikunlabs.atlassian.net/browse/RPL-673).
- 상태: 방향 승인. 계약은 발효 전 draft이며 이 병합만으로 발효되지 않는다.

## DEC-234 — 2026-12-30 문서 허브를 담을 처리방침 1.2의 제품 방향 네 가지를 수용한다. 법률 검토 완료나 처리방침 발효 승인은 아니다 (RPL-633)
- 결정(Owner 2026-12-30, 한국 시간):
  1. 기존 이용자: 변경 내용을 공개하고 허브를 처음 쓸 때 안내하고 확인을 받는다.
  2. 글 속 다른 사람 정보: 적지 않도록 안내하고 삭제 요청을 처리한다.
  3. 탈퇴 요청: 본인 확인 뒤 24시간 안에 처리하는 것을 목표로 하고, 넘긴 건수를 매일 확인한다.
  4. 공개 범위: 웹을 먼저 공개하고, AI 연결은 실제로 켜진 뒤 안내한다.
- 따로 정할 것: 보관 기간, 다른 사람 정보 처리의 법적 근거, 재동의 필요 여부, 시행일은 법률 검토 결과를 기준으로 판단한다.
- 유지: 문서 삭제 기한(DEC-231)과 웹 공개 조건(DEC-228)은 바꾸지 않는다.
- 근거와 세부: [document-hub-contract.md](../contracts/backend-service-foundation/document-hub-contract.md) §12.2 6번, §13 DH-19, §13.1. Jira [RPL-633](https://ranikunlabs.atlassian.net/browse/RPL-633).
- 상태: 제품 방향 수용. 계약은 발효 전(Proposed)이며 이 기록은 처리방침 게시, 기능 공개, 배포의 승인이 아니다.
