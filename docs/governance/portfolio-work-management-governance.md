---
id: spec.portfolio-work-management-governance
title: Ranikun Labs Portfolio Work Management Governance
version: "1.4"
document_status: accepted
decision_status: accepted
owner_direction_status: approved
owner_direction_date: "2026-12-02"
owner_direction_ref: "https://ranikunlabs.atlassian.net/browse/RPL-208"
owner_direction_basis: "https://ranikunlabs.atlassian.net/wiki/spaces/RLAB/pages/36470785"
owner_merge_approval_status: source_merge_completed
effective_condition: "Owner 수락 + main 병합 + 발효 기록(활성화 Closure의 effective_from)이 모두 끝나야 v1.4 발효. Closure PR 병합 시각을 병합 직후 기록 커밋으로 effective_from에 적는다. 그 기록이 끝나기 전까지 v1.3이 유효하다. 발효 기록은 기록 PR(검수 고정 HEAD, Owner Merge Gate)로 반영한다. Closure PR 병합 시각부터 기록 커밋 병합 전까지 생성·변경된 이슈는 v1.3(§8.1) 기준으로 확정하며, v1.4/§8.3으로 재분류·소급 적용하지 않는다."
effective_from: "2026-12-14T15:31:30+09:00"
activation_closure_pr: 101
activation_closure_merge_commit_sha: "b3a84d95631e82649d44d5ef8f98a09dc2ef23cf"
activation_closure_merged_at: "2026-12-14T15:31:30+09:00"
activation_record_merge_commit_sha: null # 병합 후 GitHub API로 확인
activation_record_merged_at: null # 병합 후 GitHub API로 확인
activation_record_pr: 102
activation_record_reviewed_head: null
activation_record_review_status: pending
activation_record_gate: "owner_merge_gate"
merge_commit_sha: "2058c5c8f52efcc6353aa697db71af6f2f3c931b"
merged_at: "2026-12-03T09:38:19+09:00"
merge_method: rebase
merge_method_note: "§7.3상 dev 없는 저장소는 Merge Commit이나 #56은 Rebase Merge로 병합됨. Reviewed Head와 main 반영 SHA의 Tree 동일성 확인, 내용 차이 없음"
reviewed_head_to_main_sha:
  "94707139b2fc53c686413d857e2f793cee6b3deb": "77e82d53c4a6f1d32bbfa8d14e895a236d913feb"
  "2310defff336a32f8b29d630a1388893630ed287": "623e45e966d006a9418e947a5e8309872758d0a4"
  "f60377b0352c775eedaeef4fb208c2f077c615e0": "2058c5c8f52efcc6353aa697db71af6f2f3c931b"
final_reviewed_head: "f60377b0352c775eedaeef4fb208c2f077c615e0"
final_independent_review_status: "owner_confirmed_pass (2026-12-08 Owner가 f60377b 대상임을 직접 확인; 독립 검수 PASS 아님)"
owner_acceptance_status: accepted
owner_acceptance_date: "2026-12-14"
owner_acceptance_basis_sha: "2058c5c8f52efcc6353aa697db71af6f2f3c931b"
owner_acceptance_ref: "https://ranikunlabs.atlassian.net/browse/RPL-208"
supersedes_draft_pr: 54
primary_jira: RPL-208
implementation_status: not_started
single_merge_activation_status: effective # §11.2 전용. 이 문서의 effective_from과 별개
single_merge_activation_effective_from: "2026-12-23T17:08:51+09:00"
single_merge_activation_pr: 198
single_merge_activation_merge_commit_sha: "e3cd4234061843edfe8fc849ea0dd7e81a3a1f41"
single_merge_activation_merged_at: "2026-12-23T17:08:51+09:00"
single_merge_activation_record_pr: 199
owner: governance
authors:
  - codex
  - claude-code
reviewers:
  - 박성환
approvers:
  - 박성환
created_at: "2026-07-29"
independent_review_status: owner_confirmed_pass
previous_effective_version:
  version: "1.3"
  owner_approval_ref: "https://github.com/ranikun-labs/harness-foundation-docs/pull/49#issuecomment-6435342600"
  g0_owner_classification_status: approved
  g0_owner_classification_date: "2026-10-15"
  g0_owner_classification_ref: docs/governance/jira-taxonomy-g0-owner-decision-2026-10-15.md
  reviewed_at: "2026-10-27"
  approved_at: "2026-10-27"
  effective_from: "2026-10-28T17:20:26+09:00"
  merge_commit_sha: "256d0ec89f25770c0c0c15de2e6fe206675a549b"
  merged_at: "2026-10-28T12:23:26+09:00"
  final_metadata_review_status: pass_with_notes
  final_metadata_reviewed_head: "b8382aba1f012166c7a58f7aeb95fa39a349c9d6"
  merge_gate_status: completed
  activation_closure_pr: 51
  activation_closure_merge_commit_sha: "769ff99309a266c677b30104015672cc07e3df83"
  activation_closure_merged_at: "2026-10-28T17:19:34+09:00"
  activation_reviewer_effective_settings: UNKNOWN
  activation_record_independent_review: NOT_RUN
  activation_owner_authorization_ref: "https://github.com/ranikun-labs/harness-foundation-docs/pull/51#issuecomment-6464130290"
related_decisions:
  - DEC-010
  - DEC-025
  - DEC-027
  - DEC-035
  - DEC-038
  - DEC-059
  - DEC-064
  - DEC-065
  - DEC-067
  - DEC-074
source_inputs:
  - source-inputs/ranikun-platform-enterprise-work-management-governance.md
  - source-inputs/ranikun-platform-ai-session-prompt-pack.md
supporting_architecture_inputs:
  - source-inputs/ADR-PROPOSED-공통-MSA-통신-메시징-프로토콜-선택.md
  - source-inputs/Carelog-Finance-Dev-Harness-공통-MSA-플랫폼-설계-v2.md
---

# Ranikun Labs Portfolio Work Management Governance v1.4 — EFFECTIVE(2026-12-14T15:31:30+09:00) · Closure 병합~기록 PR 병합 사이 생성·변경 이슈는 v1.3 확정

> **Source Merge 완료 · 미발효 (2026-12-03).** [PR #56](https://github.com/ranikun-labs/harness-foundation-docs/pull/56)이 2026-12-03 09:38 KST Rebase Merge로 `main`에 반영됐다(최종 `2058c5c8`). 검수 HEAD `f60377b`와 반영 SHA의 Tree는 같다. §7.3상 `dev` 없는 저장소는 Merge Commit이어야 하나 Rebase Merge로 병합된 편차를 기록한다. `f60377b` 재검수는 Owner 확인 PASS다(2026-12-08 Owner가 f60377b 대상임을 직접 확인). **Owner 수락 기록과 `effective_from` 기록 전까지 v1.3이 유효하다.**
>
> **Owner 수락 기록 (2026-12-14, RPL-208).** 기준 Merge SHA `2058c5c8f52efcc6353aa697db71af6f2f3c931b`를 Owner가 최종 수락했다. `effective_from`은 실제 Closure PR 병합 시각을 확인하여 기록한다. 예상 시각을 쓰거나 소급 발효하지 않는다. Closure PR 병합 시각을 병합 직후 기록 커밋으로 `effective_from`에 적는다. 그 기록이 끝나기 전까지 v1.3이 유효하다. 기존 설계 재검토나 별도 Pilot은 추가하지 않는다. 발효 기록은 기록 PR(검수 고정 HEAD, Owner Merge Gate)로 반영한다. Closure PR 병합 시각부터 기록 커밋 병합 전까지 생성·변경된 이슈는 v1.3(§8.1) 기준으로 확정하며, v1.4/§8.3으로 재분류·소급 적용하지 않는다.
>
> **v1.4 개정 요약 (RPL-208 · Owner 방향 승인 2026-12-02 · 발효 기록 전 미발효).** 실제 운영 구조(Confluence [PKG-WM-01](https://ranikunlabs.atlassian.net/wiki/spaces/RLAB/pages/36470785))를 Git 정본에 반영한다.
> ① 업무 계층 Epic → Story/Feature(같은 층) → Sub-task (§3.8) ② 1티켓 = 1PR, PR 제목·브랜치에 대표 키 1개 (§7.1) ③ 자동 완료는 Sub-task·Task 유형만, Story·Feature·Epic은 목표 검증 후 완료 (§7.2) ④ 병합 규칙: 작업 브랜치 → `dev` Rebase Merge, `dev` → `main` 승격 Merge Commit (§7.3) ⑤ 일반 Task 생성 간소화 Taxonomy §8.3 채택 (§11.1).
> **v1.4는 Owner 수락 + `main` 병합 + 발효 기록(활성화 Closure의 `effective_from`)이 모두 끝나야 발효한다. 그 전까지(병합 직후~Closure 전 포함) v1.3이 유효하다.** 병합만으로 발효하지 않으며, 발효도 Jira Admin 설정 변경·기존 티켓 Parent 일괄 변경·Runtime 자동화 구현은 승인하지 않는다. 옛 가설(Epic → Story → Feature)을 담은 Draft [PR #54](https://github.com/ranikun-labs/harness-foundation-docs/pull/54)는 이 개정으로 대체된다.

## v1.3 발효 기록 (역사 보존)

> **v1.3 발효 · 2026-10-28 17:20:26 KST.** Owner의 최종 발효 지시와 PR #49(원 정책), [PR #51](https://github.com/ranikun-labs/harness-foundation-docs/pull/51)(병합 이력 검증)의 실제 Source Merge를 확인했다. #51 고정 HEAD `b8382aba1f012166c7a58f7aeb95fa39a349c9d6` 별도 읽기 전용 기술 검수는 `PASS_WITH_NOTES / B0 M0 m0`이며 요청 Reviewer 모델·Reasoning·Fast 실효값은 **UNKNOWN**으로 Owner가 제한을 수용했다. 이 후속 활성화 기록 자체의 독립 검수는 `NOT_RUN`이고, 기술 검수 PASS로 승격하지 않는다. `implementation_status: not_started`는 Runtime 자동화가 구현됐다는 뜻이 아니다. 신규 Jira 일괄 상태 변경·자동 Writer 생성·별도 Source Merge·Production 변경은 승인하지 않는다.
> **부분 대체 발효:** DEC-074에 따라 DEC-065의 전사 WIP 최대 3건 제한과 Governance v1.2 §4의 해당 상한만 대체한다. Jira·Git/GitHub·Confluence 정본, One Writer/Primary Jira, Independent Review, Human Merge/Production 및 기존 권한 경계는 유지한다.

## 1. 목적과 상태

이 문서는 Jira, Git, GitHub, Confluence와 AI Session을 하나의 작업 흐름으로
연결하되, 각 도구가 소유하는 Concern을 혼합하지 않는 운영 기준이다.

```text
이 Governance의 채택
≠ Jira 전역 설정 적용
≠ Confluence Page 생성
≠ Runtime 또는 Product 변경
```

기존 v1.1(`accepted`, DEC-065 `accepted_with_constraints`)을 개정한 **v1.2는 2026-10-15 Owner 최종 승인**을 받았다([승인 기록](jira-governance-owner-approval-2026-10-15.md)).
최종 승인 메타데이터 HEAD `73873713`의 Sol 독립 Delta PASS와 별도 Owner Merge 승인을 거쳐
[PR #38](https://github.com/ranikun-labs/harness-foundation-docs/pull/38)을 **2026-10-15 15:03 KST**에
[일반 Merge Commit `3faf402a`](https://github.com/ranikun-labs/harness-foundation-docs/commit/3faf402a8603aa87449070ba0833b862df46bd3f)으로 `main`에 반영했다.
**2026-10-15 정책 발효 당시** `decision_status: accepted` / `document_status: accepted` /
`effective_from: "2026-10-15T15:03:00+09:00"`이었고, **그 시점의 Jira Admin·이슈 이전·Pilot은 미실행**이었다.
**2026-10-21 G1·G2 실행 현황은 [Current Status Projection](jira-g2-migration-status-projection-2026-10-21.md)을 따른다.**
기존 v1.1의 승인 기록은 역사적 근거로 보존한다.

Architecture 정책은 이 문서가 재정의하지 않는다. 적용 우선순위는 다음과
같다.

```text
Accepted ADR-0015 / DEC-064
> 현재 Foundation Canonical 문서
> Primary Governance Source Inputs
> Supporting Architecture Inputs
```

Supporting Input의 Proposed·Draft 표현이 Accepted Architecture와 다르면
ADR-0015와 DEC-064를 따른다.

## 2. Concern별 Canonical Owner

도구 전체를 가로지르는 하나의 전역 우선순위는 두지 않는다. 같은 사실이
충돌하면 먼저 어떤 Concern인지 판정하고 그 Concern의 Canonical Owner에서
해결한다.

| Concern | Canonical Owner | 소유 내용 |
|---|---|---|
| 작업 Scope·상태·담당자·우선순위·의존성·Next Action | Jira | 실행할 일과 현재 Workflow 상태 |
| 승인된 Architecture·Contract·데이터 소유권·Verification 기준 | Git의 accepted 문서 | Durable Architecture와 Contract |
| Commit·Diff·PR·Review·Merge Commit | GitHub | 변경 이력과 병합 결과 |
| 실행된 Test Evidence | GitHub / CI | 실제 실행 로그와 Check 결과 |
| Portfolio·System Landscape 탐색 | Confluence | 사람이 읽기 쉬운 Projection |
| 임시 조사·판단·Working Context | AI Session | Task-scoped Working State |

```text
Confluence Projection
≠ Accepted Architecture

AI Session 판단
≠ Durable Decision

Jira 완료
≠ Merge Evidence
```

Projection이 Canonical Owner와 다르면 Canonical Owner를 먼저 확인하고
Projection을 후속 갱신한다. Accepted Architecture와 Contract의 현재
Canonical Repository는 `harness-foundation-docs`다.

## 3. Jira Project와 정보 구조

### 3.1 단일 Project

Portfolio 작업은 단일 Jira Project `RPL`을 유지한다. Product별 Jira
Project 분리는 별도 운영 병목과 권한 경계가 확인되기 전에는 하지 않는다.

### 3.2 필수 분류 — 개정 제안

실제 Jira의 세 커스텀 필드가 자유 입력 Labels로 구성된 문제와 과거
Workstream/Component/Area 계약의 중첩을 해소한다. 상세 옵션·이전·AI CRUD Gate는
[**Jira Field Taxonomy**](jira-field-taxonomy.md)에 정의한다.

| 필드 | 질문 | Target 정책 |
|---|---|---|
| Product | 이 일의 최종 책임 시스템 1개는? | **책임 기준 하나**. 지원되는 Issue Type만 신규 단일 Dropdown 저장·필수화; 적용 상태는 Taxonomy §5.1/§8 참고 |
| Component | 주된 기술 작업 영역은? | **대표 영역 하나**. 지원되는 Issue Type에만 단일 Dropdown 저장·필수화 |
| Concern | 어떤 횡단 기술 관심사가 있는가? | **다중 선택, 선택, 0~3개** |
| Primary Repository | 주 구현과 PR Merge Evidence는 어디에 있는가? | 기존 단일 주 Repo 계약 유지. 별도 Jira Field 확정 여부는 관리 단계 검증 |
| Parent/Epic, Issue Link | 상위 목표와 선후행·관련 이슈는? | Jira 기본 관계 사용 |

- **G0 Owner 승인된 논리 Product 9개:** `carelog`, `finance`, `gateway`,
  `identity`, `ai`, `audit`, `commerce`, `platform-foundation`, `dev-harness`.
  **`commerce`는 향후 사용 예약값**으로, 별도 활성화/Scope 승인 전에는 신규 운영 티켓
  Product로 선택하지 않는다. 실제 Jira Dropdown Field/Option 활성화는 별도 G1/G3 Gate.
- **G0 Owner 승인 Component 5개:** `backend`, `frontend`, `infra`, `documentation`, `ai`.
  **Concern 14개**는 [Taxonomy §4](jira-field-taxonomy.md)에 고정하며 유형별 저장·필수
  설정과 Concern 최대 3개 기술적 강제는 Jira Admin 검증 대상이다.
- 과거 Workstream은 논리적 책임 단위로 설계됐으며 이 개정안에서는
  **Product가 주 소유 시스템 역할을 대체**한다. 이미 기록된 값은 역사적 이력으로 보존한다.
- `shared-platform`은 **Portfolio 논리 그룹**, `platform-core`는 **Host**,
  `finance-harness`와 `shared-ai`는 기존 값의 Alias 후보이다.
- 제품 간 영향은 Product 복수 입력으로 대체하지 않는다. 다중 Product Epic의 대표 Owner는
  Human Owner의 결정 근거를 요구하며, 정규화된 영향 Product ID·관계·근거·관련 Issue는
  [Taxonomy §2.1](jira-field-taxonomy.md)에 따라 보존한다. 제품별 집계 필요 시
  별도 `Affected Products` 필드를 승인한다. **RPL-51의 대표 Product는 G0 Owner
  승인으로 `platform-foundation`**, 영향 Product는 `gateway` / `identity` /
  `carelog`로 기록한다. **이 G0 승인만으로는** 실제 Jira 이슈·필드 수정이 승인되지 않았으며,
  **2026-10-15 G0 당시** RPL-51 Component 대표값은 미결정이었다.
  **2026-10-21 Batch 3**에서는 별도 Owner 승인 후 `backend`가 저장·검증됐다([현재 Projection](jira-g2-migration-status-projection-2026-10-21.md)).
- Jira 프로젝트는 하나의 `RPL`을 유지하며, Product마다 프로젝트를 생성하지 않는다.
- Subtask/Story/Tech Debt의 생성 메타데이터에 현행 Product·Component·Labels가 노출되지 않는다.
  모든 Issue Type에 전역 필수화를 가정하지 않으며, 유형별 지원 여부·Parent 해석 규칙은
  [Taxonomy §5.1](jira-field-taxonomy.md)에서 검증/Owner 결정으로 분리한다.
  G0에서 승인한 원칙은 **Subtask Parent를 소유권 참고 정보로만** 사용하는 것이며,
  Parent Product의 자동 승인/직접 저장은 허용하지 않는다.

### 3.3 Primary Repository Registry

2026-09-03 GitHub 조회와 승인된 Foundation 문서를 기준으로 현재 값은 다음과
같다.

| 값 | 용도 |
|---|---|
| `ranikun-labs/carelog-be` | Carelog Backend와 Gateway·Auth/OAuth/Identity의 현재 구현 Host |
| `ranikun-labs/carelog-fe` | Carelog Frontend |
| `ranikun-labs/finance-harness-fe` | Finance Harness Frontend |
| `ranikun-labs/finance-harness-docs` | Finance Product 정책·문서 |
| `ranikun-labs/react-product-foundation` | 공통 React Product Foundation |
| `ranikun-labs/oh-my-ai` | Dev Harness Local Runtime |
| `ranikun-labs/harness-foundation-docs` | Ranikun Labs Platform Foundation Canonical 문서 |
| `ranikun-labs/platform-services` | Shared Gateway·Identity·Shared AI Target; Repository exists, 현재 visibility `public`(관찰 사실, 정책은 Public-first, [DEC-128](../decisions/decision-log.md) 참조), Gateway·Identity cutover와 production adoption은 별도 상태 |
| `No Repository / Confluence-only` | Repository 변경 없는 Portfolio Projection 작업 |

Registry 값은 Jira Admin 적용 전에 Repository 존재·이름을 다시 확인한다.
Owner migration 전 namespace는 historical provenance에서만 보존한다. 현재
Canonical Registry는 `ranikun-labs/*`를 사용한다. `platform-services` Repository는
존재하고 `gateway-app`, `platform-core/identity`, `platform-core/shared-ai`를 포함하지만,
그 존재만으로 Primary implementation Repository나 production adoption을 자동 확정하지
않는다. Gateway·Identity의 승인된 extraction/cutover는 별도 상태로 관리하고, Shared AI
구현/상태의 현재 Projection은 Shared AI Architecture가 소유한다. **RPL-107은 Shared Audit Epic**이므로
Shared AI 상태의 근거로 사용하지 않는다. 현재 Carelog 경로는 `ranikun-labs/carelog-be`에 남아 있다.

### 3.4 기존 Area의 이전 경계

기존 Area(`Auth / Identity`, `Data / Migration` 등)는 역사적 설계 분류로 보존한다.
신규 필수 Jira 필드로 늘리지 않고 Component(기술 작업 영역)와 Concern(횡단 관심사)으로
통합 제안한다. 과거 Area 값의 전체 제거·자동 치환은 허용하지 않는다.

`Primary Repository`는 코드/문서 변경의 실제 Host를 의미하며 Product(논리 소유권)와
다르게 나타날 수 있다. 기존 Registry는 검증된 실제 현황에 따라 별도 갱신한다.

### 3.5 Assignee

Assignee는 작업 결과에 책임지는 사람이다. AI Model, Agent, Session 이름을
Assignee로 사용하지 않는다. AI 사용 여부는 PR, Handoff 또는 Session
Evidence로 기록한다.

### 3.6 Product와 논리 Service 관계

Product는 Jira의 **소유권 분류**이며 Process·Host·Repository와 동일하지 않다.

| Product | 작업 소유 책임 | Host와의 구별 |
|---|---|---|
| `carelog` | CRM Product | Carelog 제품 기능 |
| `finance` | Finance Product | 기존 `finance-harness` Repo/코드 Rename 아님 |
| `gateway` | SCG·라우팅·Gateway 정책 | `platform-services/gateway-app`은 구현 Host |
| `identity` | Account·Auth·OAuth·Session·SSO | Core와 Carelog 연동을 분리 |
| `ai` | Shared AI·RAG·Model/Tool 연계 | Spring AI, Python, JVM 등 구현 기술과 무관 |
| `audit` | 공통 Audit 계약/이벤트 | 문서·Producer·Transport·운영 배포 상태 별도 확인 |
| `commerce` | Billing·Payment·Subscription·Refund | **G0 예약값**. 별도 활성화·제품 Scope 승인 전 실제 운영 분류에 사용 금지 |
| `platform-foundation` | 공통 Architecture·Governance·Host/Infra 기반 | 단순 미분류/기타로 사용 금지 |
| `dev-harness` | 개발 도구·Agent Session·Dev Runtime | `oh-my-ai` 등 실제 Repo 확인 |

`shared-platform`은 그룹명일 뿐 Product 옵션이 아니다. **독립된 Capability 소유권이
독립 Process·배포·서비스 지원 완료를 뜻하지 않는다.** Jira 완료도 GitHub Merge
및 Runtime 운영 검증의 근거를 대체할 수 없다.

```text
Logical Product Owner ≠ Implementation Repository ≠ Runtime Deployed
```

### 3.7 Architecture 상태 표현

Governance Metadata와 Jira 예시는 다음 상태를 혼합하지 않는다.

| 상태 | 의미 | Evidence Owner |
|---|---|---|
| Current Repository Fact | 특정 Revision에 코드·설정·문서가 존재 | 해당 Repository |
| Approved Target | Accepted ADR·Decision이 방향을 승인 | Foundation Canonical |
| Runtime Deployed / Supported | 실제 배포·지원 Evidence가 존재 | Service Repository / Ops |
| Deferred | Trigger 전에는 도입하지 않음 | Accepted Decision |

Supporting Input의 물리 배치 그림이나 `현재` 표현만으로 Runtime 배포·지원
상태를 만들지 않는다.

### 3.8 업무 계층 (v1.4)

목표에서 실행까지 3단계로 관리한다. 근거는 Owner가 채택한 [PKG-WM-01 §02·§03](https://ranikunlabs.atlassian.net/wiki/spaces/RLAB/pages/36470785)과 2026-11-25 조회한 RPL Issue Type 계층이다.

```text
Epic                         (계층 1) 달성할 큰 목표
├── Story                    (계층 0) 사용자·내부 소비자가 얻는 검증 가능한 성과
│   └── Sub-task             (계층 -1) 필요할 때만 분리하는 실행 업무
├── Feature                  (계층 0) 시스템이 제공하는 기능·역량
│   └── Sub-task
└── Task / Bug / Research / Tech Debt   (계층 0) 독립 기술·운영 업무
    └── Sub-task
```

| 규칙 | 내용 |
|---|---|
| Story와 Feature는 같은 층 | 현재 RPL(Team-managed, 현 요금제)에서 Story(10011)와 Feature(10009)는 모두 계층 0이다. **서로를 Parent로 연결하지 않는다.** 관련이 있으면 `Relates`·`Blocks` Link를 쓴다. |
| 유형 선택 기준 | Story = "사용자가 무엇을 할 수 있게 되는가", Feature = "시스템이 어떤 기능을 제공하는가". 크기 차이가 아니다. 같은 범위를 Story와 Feature로 중복 등록하지 않는다. |
| Sub-task는 필요할 때만 | 별도 실행 책임·완료 조건·상태 추적·인계가 필요할 때만 만든다. Sub-task의 Parent는 소유권 **참고 정보**이며 Parent 분류값을 자동 상속·저장하지 않는다(G0 원칙 유지). |
| Portfolio는 Issue Type이 아님 | Portfolio·Workstream은 논리 관리 단위다(§4). 신규 Jira Project·Premium 계층·전역 계층 변경은 기본 해결책이 아니다. |
| 기존 티켓 | 이 계층은 **신규·재정리 대상**에 적용한다. 기존 티켓의 Parent·유형 일괄 변경은 별도 Change Gate 없이는 하지 않는다. |
| Create 경로와 구분 | 계층 규칙은 유형별 Create 권한을 새로 주지 않는다. Story·Feature·Sub-task 등 각 유형의 Create 가능 여부·필드 계약은 [Taxonomy §5.1·§8](jira-field-taxonomy.md)과 실제 Create Metadata를 따른다. |

**대체 관계:** Draft [PR #54](https://github.com/ranikun-labs/harness-foundation-docs/pull/54)의 Epic → 선택적 Story → Feature 3단 가설은 RPL 계층 조회 결과와 맞지 않아 채택하지 않는다. #54와 oh-my-ai PR #133은 과거 설계 근거로만 남는다.

## 4. Workstream별 Active Objective·병렬 실행 (v1.3 발효)

**v1.3 발효에 따라 기존 전사 `진행 중 + 검토 중 ≤3` 상한은 부분 대체됐다.** 운영 원칙: **One Active Objective per Workstream, Parallel Execution within Objective.** Jira ACTIVE 총수는 관찰 지표이지 단독 제한이나 자동 상태 변경 이유가 아니다. 다른 v1.2/DEC-065 운영·권한 Gate는 유지한다.

### 4.1 Objective 및 Jira 상태

- 각 Workstream은 Owner가 선정한 **Active Objective 하나**, 대표 Jira, Coordinator, 완료 조건, 영향 Workstream 및 다음 Gate를 갖는다. Workstream은 운영 조정 단위이고 기존 Jira Product/Component/Concern/Parent의 정본 분류를 대체하지 않는다.
- 하나의 Objective 아래 여러 하위 Primary Jira, AI Writer 및 Reviewer가 동시 진행할 수 있다. 상위 Epic과 하위 Task가 함께 `진행 중`인 상태는 실제 실행에 부합한다면 허용된다.
- 별도 Objective를 추가 활성화하려면 기존 Objective의 종료·인계·보류와 우선순위에 대한 Owner 결정을 기록한다. 서로 다른 Workstream에 걸친 공통 계약·코드의 변경 Owner는 한 곳에 지정하고 다른 쪽은 소비자·의존성으로 연결한다.
- Jira는 실제 상태를 기록한다. 상한을 맞추기 위한 `할 일`/WAIT/`완료` 조작을 금지한다. 실제 선행조건·차단·중단이 있는 작업만 해당 이유와 재개 조건을 남긴다. 과거 상태나 완료 기록은 정책 변경을 명목으로 일괄 보정하지 않는다.

### 4.2 `/async-batch` 안전한 병렬 실행

1. Coordinator는 하나의 Objective를 독립적 **Primary Jira** 작업으로 분할하고 각 작업의 Owner, Sole Writer Session, Repository, Branch, Worktree, 수정 파일/모듈, API/DB 계약, Reviewer 및 의존성을 명시한다.
2. **One Writer Session = One Primary Jira**, **One Writable Worktree = One Writer** 계약을 유지한다. 다른 Writer의 Dirty Changes, Branch, Worktree, 수정 중인 동일 파일을 침범하거나 덮어쓰지 않는다.
3. 병렬 실행 전 공통 API/DTO, User Identity·Auth Contract, DB Schema/Migration, 공용 Hook, CI/Build 설정의 중복과 충돌 가능성을 검사한다. 계약 소유 Owner를 먼저 지정하고 필요한 결정/인터페이스를 고정한다. 동일 파일/공통 Migration은 한 Writer에게 배정하거나 선행 순서를 둔다. Branch 분리만으로 동일 파일 동시 수정이 안전해지는 것은 아니다.
4. 명시 승인된 Scope와 현재 도구·Runtime Capability 내에서만 Writer를 실행한다. 기존 `work-start`/`jira-work` Explicit-only Skill 계약은 자동 실행으로 전환하지 않는다. 위험한 쓰기·원격 실행·설치에는 별도 기존 승인 Gate가 있다.
5. 각 Writer의 변경은 독립 Reviewer가 고정 Base/HEAD로 검수한다. 수정 HEAD는 재검수한다. Integrator는 각 PR의 의존관계·병합 순서·합쳐진 결과의 E2E 및 Regression을 검증한다. 개별 Writer/CI PASS는 통합 E2E, Source Merge 또는 Production Ready가 아니다.
6. 보안·권한·데이터 소유권·승인된 ADR, Human Merge·Production Gate는 기존 §§5–7 및 AI Session Governance에 따른다. 충돌·미승인 경계만 HOLD하고 무관한 안전 작업을 무조건 직렬화하지 않는다.
7. **F4 READY-first/Checkpoint:** 승인된 Objective의 READY부터 배정하며, 완료 슬롯에는 같은 승인 범위·충돌 검사를 통과한 다음 READY를 재배정한다. 개별 BLOCKED는 사유·재개 조건을 Checkpoint에 격리하고 무관한 READY를 계속 처리한다. 기존 Context·고정 Source SHA·테스트 Evidence는 출처와 유효성을 확인해 재사용하되, 새 HEAD의 검증을 생략하거나 검증 결과를 승격하지 않는다. 작은 READY마다 Owner 재승인을 요구하지 않지만 승인 밖 변경, 공통 API·DB·Auth 계약, Merge·Production·정본 Cutover Gate에서는 중단한다.
8. **가변 병렬 슬롯:** 실제 Runtime의 능력·독립 Writer/Worktree·승인된 Objective의 Scope, 비용·시간·리소스·위험 한도 및 Stop 조건을 먼저 확인한다. 가능하면 Objective당 **초기 2~3개 슬롯을 권장**하되 상황에 맞게 조정하고, 이를 새로운 전사 고정 WIP 상한이나 자동 Write 승인으로 해석하지 않는다.

### 4.3 예시 — 로그인 하나를 User/Auth 병렬 개발

| 단위 | 실행 매핑 예시 (신규 Jira/Writer를 자동 생성하는 승인 아님) |
|---|---|
| Active Objective | 로그인 기능 완성 (대표 Jira 한 개, Coordinator 한 명) |
| Writer A | User 등록·프로필/계정 계약 — 별도 Primary Jira·Branch·Worktree |
| Writer B | Auth 로그인·세션·토큰 — 별도 Primary Jira·Branch·Worktree |
| Writer C (선택) | 별도 E2E Fixture·계약 검증 — 독립 변경 영역과 Primary Jira |
| 공통 선행 계약 | User/Principal ID, 토큰 Claim, API/오류 형식, 인가, DB Migration의 소유자와 변경 순서 확정 |
| Fan-in | 계약 확정 → 개별 구현·독립 검수 → Integrator 조합/회귀 검증 → Owner Merge/Production 별도 승인 |

**Shared Identity처럼 Auth Core가 다른 Workstream의 정본이라면 해당 Owner의 Primary Jira로 분리하여 의존성만 연결한다.** Product Writer가 소유권 밖의 Auth를 중복 구현하지 않는다. 목표가 하나라는 이유로 저장소·권한·제품 Owner 경계를 합치지 않는다.

### 4.4 운영 관측·변경 Gate

Workstream별 단일 Objective 여부, 각 Primary Jira와 Writer·Branch/Worktree 독점성, 공통 변경 충돌, Blocker/Review Queue, Integration Owner·Gate를 점검한다. 별도의 Registry·Jira Custom Field·Worker Scheduler 도입은 필수가 아니다. 기존 Jira Description/Issue Links, PR, Handoff로 먼저 기록한다.

**Owner 검토와 실행의 분리:** 협업 시 약 1시간, 집중·장기 위임 시 3·6시간 등의 Owner 확인 주기는 보고·결정 시점이며 Agent 내부 Checkpoint/재배정이나 작업 지속성을 보장하지 않는다. 일정 기반 READ-ONLY 점검의 PASS와 실제 Codex Cloud Task·서브에이전트 자동 실행/재개의 E2E PASS를 구별한다. Runtime 미지원·미연결이면 실행은 `NOT_RUN`으로 기록한다.

PR #49 원 정책 Source Merge `256d0ec89f25770c0c0c15de2e6fe206675a549b`와 PR #51 메타데이터 Closure Merge `769ff99309a266c677b30104015672cc07e3df83`를 확인했다. **v1.3 Owner 발효 결정 시각: 2026-10-28T17:20:26+09:00**. DEC-065의 전사 WIP≤3 항목만 부분 대체하고 나머지 정본·Reviewer·Owner Merge·Production Gate와 역사 기록은 유지한다.

## 5. Session Ownership과 역할

기본 규칙은 `One Writer Session, One Primary Jira Issue`다.

| Session Role | Jira 읽기 | Jira 쓰기 |
|---|---|---|
| Writer / Implementation | 관련 Issue 읽기 가능 | Primary Issue 하나 |
| High-risk Writer | 관련 Issue 읽기 가능 | Primary Issue 하나 |
| Finding Delta Fix | Review Finding 읽기 가능 | 기존 Writer의 Primary Issue만 |
| Merge Gate | Merge 대상 Evidence 읽기 가능 | 병합 대상 Primary Issue만 |
| Independent Review | 여러 관련 Issue 읽기 가능 | 금지 |
| Portfolio / PM Audit | 여러 Issue 읽기 가능 | 명시적 승인 없이는 금지 |
| Architecture Research | 관련 Decision과 Issue 읽기 가능 | Canonical Research Issue 하나 |
| Jira Metadata Maintenance | 승인된 Target 읽기 가능 | 명시된 Issue와 Metadata만 |

이 규칙은 모든 Session을 하나의 Issue에 가두지 않는다. Read-only Review와
Portfolio 탐색에는 여러 Issue 읽기가 필요하며, 쓰기 권한만 분리한다.

상세 권한은 [AI Session Governance](ai-session-governance.md)가 소유한다.

## 6. Writer·Reviewer·Merge Gate

### Writer

- Primary Issue의 Scope 안에서 문서 또는 코드를 변경한다.
- Draft PR을 만들고 수행한 Verification만 기록한다.
- 자기 결과를 독립 Review로 표현하지 않는다.

### Independent Reviewer

- Writer와 분리된 Session에서 검수된 Head를 고정한다.
- Repository, PR, Jira와 Evidence를 읽을 수 있다.
- 코드·문서·Jira·Confluence와 PR을 수정하지 않는다.
- PR Comment·GitHub Review·Reaction을 포함해 Jira, Git, GitHub,
  Confluence에 어떠한 원격 쓰기도 수행하지 않는다.
- A, B, C와 재현 가능한 Finding·Verdict는 Session 최종 보고로만 반환한다.

### Finding Delta Fix

- 기존 Writer Session을 재개하거나 기존 Writer Context를 정확한 Handoff로
  인계받는다.
- B Finding의 정확한 범위만 보정한다.
- 동일 Primary Jira, Branch와 PR을 유지하고 Reviewed Head를 확인한다.
- 기존 통과 영역을 불필요하게 다시 작성하지 않는다.
- 작은 후속 Commit을 만든 뒤 Ready·Merge 없이 독립 재검수를 요청한다.

### Merge Gate

- PR Base와 Reviewed Base, PR Head와 Reviewed Head가 각각 같은지 확인한다.
- Local·Remote·PR Head가 Reviewed Head와 같은지 확인한다.
- Reviewed Head 이후 미검수 Commit, Blocker와 Major가 모두 0인지 확인한다.
- 필수 Verification PASS, Not Performed 기록, Mergeable / CLEAN과 Human
  Approval Metadata를 확인한다.
- Branch Push, Commit 생성, 코드·문서·Finding 수정, Base 변경과 검수되지
  않은 Metadata Commit 추가를 금지한다.
- 모든 Gate가 충족된 경우에만 PR Ready 전환과 §7.3의 병합 방식(작업 브랜치 → `dev`
  Rebase Merge, `dev` → `main`·`dev` 없는 저장소의 → `main` 일반 Merge Commit)을 수행한다.
- Merge Commit은 Parent와 Base Branch의 Reviewed Head 포함 여부를, Rebase Merge는
  §7.3의 Tree 동일성과 Reviewed Head → 반영 SHA 대응을 확인한 뒤 Jira 최종 댓글과
  §7.2에 따른 완료 전환을 수행한다.

Human Approval Metadata 반영에 Commit이 필요하면 Writer가 별도 Commit하고
그 Commit을 포함한 새 Head를 독립 검수한다. Merge Gate가 승인 Metadata
Commit을 즉석 생성해서는 안 된다.

```text
Writer 완료
→ Independent Review
→ 필요 시 Finding Delta Fix
→ 필요한 승인 Metadata를 Writer가 별도 Commit
→ 승인 Metadata 포함 Head 재확인 또는 재검수
→ Human Approval / Merge Gate
→ Merge
```

## 7. Issue·PR Lifecycle

1. Jira Primary Issue와 분류를 확인한다.
2. Canonical Git 문서와 기존 Decision을 읽는다.
3. Writer가 변경을 작성하고 명시적으로 Stage·Commit한다.
4. Draft PR에 Jira, Scope, Changed Files와 실제 Verification을 기록한다.
5. Independent Review가 고정 Head를 검수한다.
6. Finding이 있으면 Delta Fix 후 새 Head를 재검수한다.
7. Human Approval과 Merge Gate가 검수된 Head를 확인한다.
8. §7.3의 병합 방식으로 병합한다.
9. 반영 SHA(Merge Commit 또는 Rebase 결과 SHA)와 Base Branch 최종 SHA를 Jira에 기록한다.
10. 병합 성공 뒤에만 Jira를 완료한다. 자동 완료 대상은 §7.2를 따른다.
11. 필요한 Confluence Projection을 갱신한다.

PR Merge 전 Jira 완료는 금지한다. 수행하지 않은 Test나 검증을 `PASS`로
표현하지 않는다.

### 7.1 1티켓 = 1PR (v1.4)

- 하나의 PR은 **Primary Jira 하나**의 결과만 담는다. 하나의 티켓 범위가 여러 저장소나
  독립 PR로 나뉘어야 하면 티켓을 나눈다(Sub-task 또는 별도 Task). §12의 다중 Repo 분리 규칙과 같다.
- PR 제목과 브랜치에는 **대표 키 1개만** 넣는다. 관련 키는 PR 본문의 참조 항목에 적는다.

| 대상 | 형식 | 예 |
|---|---|---|
| 브랜치 | `<type>/<key 소문자>-<요약>` | `docs/rpl-208-governance-v1-4` |
| PR 제목 | `<KEY> <목적 중심 제목>` | `RPL-208 Jira 업무 계층 정본 v1.4 확정` |

- 대표 키는 실제 실행 단위(Primary Jira)다. 보통 Task·Sub-task·Bug이고, Story·Feature가
  직접 실행 단위일 때는 그 키를 쓴다. 상위 Epic 키를 실행 PR의 대표 키로 쓰지 않는다.
- **예외 — `dev` → `main` 승격 PR:** 여러 티켓을 묶는 승격 PR은 1티켓=1PR 대상이 아니다.
  제목에는 승격을 관리하는 대표 키 1개를 넣거나(없으면 키 없이 `promote: dev → main`),
  포함된 티켓 키 목록은 본문에 적는다.

### 7.2 완료 처리 — 자동 완료 범위 (v1.4)

| 유형 | 완료 방식 |
|---|---|
| Sub-task(10008), Task(10010) | Primary PR이 §7.3에 따라 병합되고 Merge Gate가 반영 SHA를 확인하면 **자동 완료 가능**(Merge Gate 또는 승인된 Automation). 해당 티켓의 AC가 PR 병합만으로 충족되지 않는 경우(예: 배포·제품 적용이 AC에 포함)는 자동 완료하지 않는다. |
| Story, Feature, Epic | **자동 완료 금지.** 하위 업무가 모두 완료돼도 상위의 사용자 목표·통합 AC를 별도로 검증한 뒤 닫는다([PKG-WM-01 §08](https://ranikunlabs.atlassian.net/wiki/spaces/RLAB/pages/36470785)). 검증 근거(통합 검증·제품 적용 여부·남은 AC)를 완료 댓글에 남긴다. |
| Bug, Research, Tech Debt | v1.4에서 자동 완료 대상에 넣지 않는다. 병합 근거 확인 후 §7의 수동 완료 절차를 따른다(§14 Open Decision). |

- PR Close·Draft·리뷰 완료·CI PASS는 Jira 완료가 아니다.
- 구현 완료 ≠ 검증 완료 ≠ 병합 완료 ≠ 제품 적용 완료 ≠ Jira 완료를 구분한다.
- 자동 완료가 불명확한 응답·실패로 끝나면 재시도 전에 Jira 상태를 재조회하고 결과를 보고한다.

### 7.3 병합 방식 (v1.4)

| 흐름 | 방식 | 이유 |
|---|---|---|
| 작업 브랜치 → `dev` | **Rebase Merge** | 티켓 단위 Commit을 선형 이력으로 남긴다. |
| `dev` → `main` 승격 | **Merge Commit** | 승격 시점과 묶음을 Merge Commit으로 남겨 Rollback·추적 단위를 만든다. |
| `dev`가 없는 저장소의 작업 브랜치 → `main` | **Merge Commit** (기존 v1.3 방식 유지) | 이 저장소(`harness-foundation-docs`)는 2026-12-02 기준 `dev` 브랜치가 없다. |

Rebase Merge는 Commit SHA를 새로 만든다. 그래서 Merge Gate는 다음을 추가로 확인한다.

- 병합 직전 PR 브랜치가 최신 `dev` 위에 있어 Rebase로 내용이 바뀌지 않는다. 뒤처져 있으면 Writer가 갱신하고 새 HEAD를 재검수한다.
- 병합 후 `dev`의 Tree가 Reviewed Head의 Tree와 같다.
- Reviewed Head SHA → `dev` 반영 SHA 대응을 Jira·PR에 기록한다.
- 승격 PR(`dev` → `main`)도 독립 Review·Human Merge 승인 대상이며, 승격 PR의 Reviewed Head는 `dev`의 SHA다.

Hotfix를 `main`에 직접 반영하는 경로는 v1.4에서 정하지 않는다(§14 Open Decision). 정하기 전에는 `dev`를 거친다.

## 8. Git 문서 배치

| 내용 | 위치 |
|---|---|
| Accepted Foundation ADR·Contract·Decision | `harness-foundation-docs/docs/` |
| Governance 정책 | `harness-foundation-docs/docs/governance/` |
| 재사용 Session Template | `harness-foundation-docs/templates/ai-session/` |
| 역사적 설계 입력 | `harness-foundation-docs/source-inputs/` |
| Service 실제 적용·DB·Migration·Adapter·운영 Gap | 각 Service Repository |
| 실제 Secret·Host·Credential·Backup 위치 | Private Ops / Secret Manager |

Source Input은 원문과 Provenance를 보존하지만 Canonical Decision이 아니다.

## 9. Repository 전략

현재 새 `ranikun-platform-docs` Repository를 생성하지 않는다.
`harness-foundation-docs`는 ADR-0015와 DEC-064를 이미 승인한 Ranikun Labs
Platform Foundation Canonical이다. 즉시 분리하면 Canonical이 다시
이원화된다.

다음 Trigger가 실제로 발생하면 분리를 재검토한다.

- Cross-product 문서 증가로 탐색 충돌이 발생한다.
- 별도 팀 또는 권한 경계가 필요하다.
- 독립 Release·Review Workflow가 필요하다.
- Repository 규모가 실질적 운영 병목이 된다.
- Dev Harness 문서와 Platform Foundation 문서가 실제로 충돌한다.

분리할 때는 파일 복제로 두 Canonical을 만들지 않는다. Rename 또는
Migration ADR로 소유권, History, Redirect, 완료 조건을 승인한다.

## 10. Confluence Projection

Confluence는 System Landscape와 Portfolio를 읽기 쉽게 Projection한다.
Product·Shared Platform Page Properties와 Portfolio Overview는 Git/Jira의
Canonical Reference를 포함해야 한다. Confluence가 ADR, Contract, Jira
상태 또는 Merge Evidence를 재정의해서는 안 된다.

이번 문서 PR은 Confluence를 수정하지 않는다.

## 11. Jira Taxonomy Rollout Plan (정책 승인·실행 분리)

**경량 실행 경로(승인 전 제안):** 소규모 RPL의 **소량·단일 Writer·직렬 실행·Owner 감독형 수동 작업 또는 Owner 승인형 AI Jira Writer 작업**에 의한 G2 이전·G3 Create에서는 [Taxonomy §8.0](jira-field-taxonomy.md)에 따라 별도 Registry 서비스 대신 **단일 버전 관리 CSV/JSON 대장, 사전 Snapshot, Jira Changelog, 저장 후 전수 검증**을 사용한다. 필드 Required/Default 조정·지원 유형·시험 Create·권위 전환·Rollback 검증은 유지한다. **이번 문서 PR 병합과 실제 Jira Write/G3 Cutover 승인은 별개**이며, RPL-111 계약 변경·완료 76건 Backfill·G4 Legacy 삭제는 범위 밖이다. 무인·동시·복수 Writer·대량 Create는 승인·발효된 일반 RPL Task와 발효된 확장 버그 경로를 제외하고 Taxonomy §8.1의 강화 계약을 따른다. 승인·발효된 일반 RPL Task는 Taxonomy §8.3을, 발효된 확장 버그는 §8.3-X를 따른다. §8.3은 이 v1.4 개정으로 채택되며 v1.4와 함께 Owner 수락 + `main` 병합 + 발효 기록(활성화 Closure의 `effective_from`)이 모두 끝나야 발효한다(§11.1). 현재 상태는 EFFECTIVE(2026-12-14T15:31:30+09:00)다. Closure 병합~기록 PR 병합 사이 생성·변경 이슈는 v1.3 확정.

**2026-10-15 정책 발효 시점의 역사적 상태:** Owner 정책 승인·main 병합 완료(2026-10-15 15:03 KST) / 당시 Jira Admin·이슈 데이터 미변경.

> **2026-10-21 현재 실행 Projection:** G1 신규 Target 필드 생성·검증, G2 Target 24건 저장(이력 확인 21, UNKNOWN_ORIGIN 3), 미입력 94건(완료 76, 미완료 18). RPL-51의 대표 Component는 별도 Batch 3에서 `backend`로 검증. G3 Cutover 미승인·Legacy 권위 유지. 세부 결과는 [Jira G2 2026-10-21 Current Status Projection](jira-g2-migration-status-projection-2026-10-21.md)을 따른다.

- **G0 Contract**: [G0 Owner 5개 결정](jira-taxonomy-g0-owner-decision-2026-10-15.md)과 [전체 정책 최종 승인](jira-governance-owner-approval-2026-10-15.md)은 별도 사건이다. 최종 Sol Delta PASS·Owner Merge 승인 후 [PR #38](https://github.com/ranikun-labs/harness-foundation-docs/pull/38)이 일반 Merge Commit으로 병합돼 정책은 발효됐다. **그러나 G1~G3 Cutover 이전 대상의 실제 Jira 분류 권위는 기존 Legacy 필드**이며, 문서 병합만으로 Jira Admin 설정이 변경되지 않는다.
- **G1 Admin**: 실제 Jira Field·Option ID, Issue Type별 화면/필수 여부,
  기본값·권한을 검증하고 신규 커스텀 선택형 필드를 생성한다. 기존 레거시 필드·값은 보존한다.
  Epic·Task·Feature·Bug·Research의 레거시 Product·Component·커스텀 Labels는 현재
  Create Metadata상 required이므로, 신규 Create 전환 대상 유형에서는 **기존 필수·기본값을
  안전하게 해제할 수 있는지** 및 다른 required 일정·담당자 필드의 정책을 확인한다.
  실제 설정·Type Scope·신규 옵션·Create 테스트 없이 전환하지 않는다.
- **G2 Pilot**: 대상 Issue가 Manifest에 등재돼도 **Target 저장 → 재조회·영향 보존 검증
  → 별도 Owner Cutover 승인 → Manifest ReadAuthority 전환** 완료 전에는 Legacy 권위를
  유지한다. 준비·검증 중에는 해당 Issue의 분류 쓰기를 `frozen`으로 제한하며,
  Comment·Transition 등 비분류 작업에는 영향을 주지 않는다.
- **G3 Active Issues**: 기존 Issue는 **개별 Migration Manifest의 Cutover 승인·검증**
  후에만 Target 권위다. 승인·발효된 일반 RPL Task와 발효된 확장 버그를 제외한 신규 `Target Create` Issue는 유형별 승인된 Create 경로에서
  생성된 뒤 [Taxonomy §8.1](jira-field-taxonomy.md)에 따라 **Create Intent →
  IssueKey 연결 → Target 저장값 재조회 → 개별 Origin Manifest `create_ready`/
  `ReadAuthority=target` 초기화**를 마쳐야 Target 권위다.
  신규 Create 활성화 전에 Legacy required/default 정리·신규 필드/옵션 검증뿐 아니라
  **Origin Registry, Writer/Reader·Board/Automation 경로와 격리 시험**을 검증하고
  별도 승인한다. 동일 유형의 Legacy/Target 신규 Create는 동시 활성화하지 않는다.
  승인·발효된 일반 RPL Task의 신규 권위는 Taxonomy §8.3의 최초 생성 식별자·유일성·사이트/프로젝트/유형·저장값 및 기존 Origin 충돌 검증을 따른다. §8.3 발효 전에는 기존 §8.1을 따른다. 발효된 확장 버그의 신규 권위는 Taxonomy §8.3-X를 따르고, 확장 발효 전에는 기존 승인 절차를 따른다.
  유형별 Rollback은 미래 Create 경로만 변경하며 기존 Target-created 이슈의 권위를
  자동 Legacy로 되돌리지 않는다.
- **G4 Cleanup**: 이력·권한·자동화 검증 후에만 레거시 필드 비활성화/삭제를 별도 결정.

**전환기 SSOT:** **기존 Legacy Issue의 이전**은 [Taxonomy §8](jira-field-taxonomy.md)의
개별 Migration Manifest가 승인·재조회 검증된 뒤 `Phase=cutover`·
`ReadAuthority=target`으로 전환될 때만 Target 권위다. **새로운 Target Create
Issue는 승인·발효된 일반 RPL Task의 §8.3과 발효된 확장 버그의 §8.3-X를 제외하고 §8.1의 생성 출처·검증·개별 권위 초기화(`Origin=target_create`,
`Phase=create_ready`)로 구분한다.** 등록 대기·실패·누락·출처가 불명확한 신규
이슈를 Legacy 권위로 대체하지 않고 `UNKNOWN_ORIGIN`으로 분류 Read/Write 및
분류 집계를 중단한다. 검증된 기존 미이전 Legacy 이슈만 Legacy 권위이고 임의
fallback·dual-write는 금지한다. Comment/Transition/비분류 Update는 별도 승인
Role·Workflow를 지키며 새 분류 필드 부재만으로 중단하지 않는다.

기존 v1.1의 **완료된 과거 Issue 전량 Backfill 금지** 유지. RPL 111개를
READ-ONLY로 감사했다는 이유로 111개 모두를 수정할 권한이 생기지 않는다.
대량 이전은 대상·일정·복구·승인 범위가 포함된 별도 Change Gate를 요구한다.

AI는 Jira 원격 쓰기 전 GitHub main의 **현재 승인·발효된 Portfolio 및
AI Session Governance**의 SHA·역할·대상을 확인한다. 신규 Taxonomy는
**승인·발효됐고 대상 Issue/유형의 G0~G4 Cutover가 확인된 경우에만** Target 분류
Write Gate로 적용한다. 미전환 이슈의 기존 승인된 Comment·Link·Transition·비분류
Update는 신규 필드/옵션 미존재만으로 막지 않는다. 정책 또는 해당 쓰기의 권한·
실제 필드 계약 확인이 불가하거나 권위가 충돌하면 **영향받는 쓰기만 중단**하고 보고한다.
원격 쓰기가 금지된 Reviewer/Portfolio Audit은 Jira Comment·Link·Transition도 수행하지 않는다.

### 11.1 일반 Task 생성 간소화 — Taxonomy §8.3 채택 (v1.4)

일반 Task는 가장 자주 만드는 티켓인데, 지금은 신규 Target Create마다 §8.1의 Intent·Origin 원장 절차를 거쳐야 해서 무겁다. v1.4는 [Taxonomy §8.3](jira-field-taxonomy.md)을 채택해 다음처럼 줄인다.

| 구분 | v1.3 (§8.1 적용) | v1.4 (§8.3 적용, 수락·병합·발효 기록 후 발효) |
|---|---|---|
| 대상 | 모든 신규 Target Create | RPL 신규 **일반 Task(10010)**, 그리고 확장 발효 후 **버그(10012, Taxonomy §8.3-X)** 만. 다른 유형·Migration·격리 이슈·고위험 변경은 기존 계약 유지 |
| 생성 근거 | 기간제 Activation·생성 전용 Writer | 권한 있는 사용자의 명확한 등록 요청 또는 Owner 승인 상시 범위. READ-ONLY·PLAN·REV 제한이 우선 |
| 절차 | Create Intent → IssueKey 연결 → 재조회 → 개별 Origin Manifest 초기화 | 중복 확인 → Create Metadata·권한 확인 → **Create 1회** → 반환 키로 재조회(사이트·프로젝트·유형·Target 값) |
| 직렬화 | 프로젝트 전체 직렬 | 서로 다른 업무는 병렬 가능. 같은 요청만 요청 ID로 중복 제출 차단 |
| 외부 원장 | 티켓별 Git Intent/Origin 원장 | 의무 아님 |
| 실패 처리 | — | 불명확한 응답·재조회 실패는 `possibly_applied / not_verified`로 보류. 검색 0건만으로 다시 Create하지 않는다 |

**생성 차단 경계(v1.4 결정):** Task(10010)에 대해 Target Product·Component 필드가 실제 Create Metadata에 노출되지 않거나 허용 옵션이 없을 때, Legacy 필수 필드·기본값 해제 등 G1·G3 전환 조건이 끝나지 않았을 때, 또는 필수값을 확정할 수 없을 때는 **생성하지 않고 막는다**(`BLOCKED` 보고). Legacy Create로 우회하거나, 필드를 빼고 일부만 저장하거나, Legacy·Target에 함께 쓰지 않는다. 다른 유형의 전환이 끝나지 않은 경우도 같다. 발효된 확장 버그(10012)에도 같은 경계를 적용하며, 시작일과 본문 필수 항목은 Taxonomy §8.3-X를 따른다.

**분류 권위 판정(v1.4 결정):** Taxonomy §8.3의 Jira 측 생성 식별자(Short Text 후보)는 아직 **NOT_VERIFIED**다. v1.4는 이것을 발효 선행조건으로 두지 않는다. 대신 **Create 응답 키 + 즉시 재조회 결과(사이트·프로젝트·Task 유형·Target 값)와 기존 Migration/Origin/격리 기록과의 충돌 없음**이 생성 보고에 남은 경우 해당 Task의 Target 값을 분류 권위로 읽는다. 발효된 확장 버그는 유형을 버그(10012)로 확인해 같은 방식으로 판정한다. 사후 입력·복제·유형 변경·근거를 입증할 수 없는 티켓은 자동 인정하지 않는다. Jira 측 식별자는 Board·Filter·Automation 같은 소비처에서 출처를 기계적으로 가려야 할 때의 후속 강화 항목이다.

**발효 범위:** §8.3은 v1.4와 같이 Owner 수락 + `main` 병합 + 발효 기록(활성화 Closure의 `effective_from`)이 모두 끝나야 발효한다. 그 전까지(병합 직후~Closure 전 포함) 기존 §8.1을 적용한다. 별도 Pilot은 발효 선행조건이 아니며, 처음 생성되는 일반 Task들은 위 재조회 규칙으로 검증한다. Jira Admin 설정 변경·Required/Default 조정·기존 이슈 권위 변경은 포함하지 않는다. 버그 확장은 v1.4 발효에 포함되지 않으며 Taxonomy §8.3-X의 별도 발효 기록을 따른다.

### 11.2 저위험 업무 관리 계약의 단일 병합 발효 — EFFECTIVE (2026-12-23T17:08:51+09:00) (RPL-225)

> **상태:** `effective`, 발효 시각은 2026-12-23T17:08:51+09:00(PR #198의 `main` 병합 시각)이다. 이 발효 기록(PR #199)이 `main`에 병합돼야 효력이 생긴다. 그 병합 전에 연 계약 PR에는 적용하지 않으며 기존 절차(병합 PR + 기록 PR)를 따른다. Owner는 2026-12-23 방향에 동의하고, 기존 권한 범위 안의 Jira 티켓 자동 생성 계약도 조건부로 포함하기로 했다([DEC-196](../decisions/decision-log.md)). 세부 내용의 수락 근거도 DEC-196에 있다.

**목적:** 병합 시각은 병합 뒤에만 알 수 있다. 그래서 지금은 그 시각을 적는 기록 PR까지 Owner가 `main`에 두 번 병합한다. 저위험 업무 관리 계약에 한해 GitHub의 `main` 병합 기록을 발효 근거로 써서 한 번으로 줄인다. [ADR-0023 §10.3](../adr/ADR-0023-sqs-messaging-and-environment-isolation.md)이 GitHub `merged_at`을 근거로 쓴 선례다. 다만 그때도 기록 PR의 검수와 병합은 따로 요구했다.

**대상(허용 목록):** 되돌릴 수 있고 제품 동작에 영향이 없는 아래 계약만이다.
- 티켓 생성 형식: 이미 허용된 필드의 형식, 본문 항목, 재조회 방법
- Jira 티켓 자동 생성: 발효된 계약이 이미 자동 생성을 허용한 프로젝트·이슈 유형·필드·권한 범위 안의 변경. 2026-12-23 현재 허용 유형은 RPL의 Task(10010, [Taxonomy §8.3](jira-field-taxonomy.md))와 Bug(10012, §8.3-X)다
- 티켓 분류: Product·Component·Concern 등 분류값과 판정 기준
- 업무 기록·보고 형식(검수 기록 형식은 병합 규칙이므로 제외)

목록에 없거나 애매하면 기존 두 단계를 따른다. 대상과 제외가 한 PR에 섞이면 PR 전체가 두 단계다.

**제외(기존 절차 유지):** 보안·인증·권한, 결제, 개인정보·운영 데이터·DB, 배포·운영 설정, 비밀값, 병합·승인 규칙과 보호 규칙, 이 절 자체와 그 개정. 중복 확인, Create 1회, 재조회, 불명확한 결과 보류, 권한·Create Metadata 확인, `BLOCKED` 경계를 없애거나 줄이는 변경도 제외한다. AI가 건별 승인 없이 할 수 있는 일을 넓히는 변경은 승인 규칙 변경으로 본다. 새 프로젝트·이슈 유형·필드·권한을 여는 변경과, 건별 승인을 생략하는 조건을 없애거나 줄이는 변경이 여기에 든다.

**조건(모두 충족):**
1. 계약 PR의 병합 전 내용에 계약 식별자, 그 PR 번호, `effective_basis: main_merge`를 계약 문서 frontmatter에 함께 적는다. 한 문서에 계약이 여럿이면 계약별로 적는다. 본문 설명이나 PR 댓글은 표시가 아니다. 표시가 없거나 병합 뒤 추가한 표시는 무효다.
2. 표시까지 포함한 최종 HEAD가 독립 검수와 필수 CI를 통과한다.
3. Owner가 그 계약 PR을 직접 `main`에 병합한다. 이 병합이 발효 승인이다. `dev` 승격 PR에 섞여 `main`에 들어온 계약은 대상이 아니다.

**발효 시각:** GitHub PR 기록의 `merged_at`이다. 커밋의 작성 시각은 작성자가 정할 수 있어 근거로 쓰지 않는다.

**확인 항목:** 하나라도 확인하지 못하면 미발효로 본다(fail-closed).
- PR이 `merged=true`이고 base가 `main`이며, `dev` 승격 PR이 아니다.
- PR의 변경 내용이 위 허용 대상뿐이다. 자동 생성 계약이면 병합 직전 `main`의 발효된 계약과 비교해 프로젝트·이슈 유형·필드·권한이 늘지 않았고, 승인·차단 조건이 줄지 않았다.
- `merged_by`가 Owner다.
- `merge_commit_sha`가 현재 `main` 이력에 있다.
- 병합된 내용에 위 표시가 실제로 있고, 계약 식별자와 PR 번호가 그 PR과 맞는다.
- 병합된 HEAD의 독립 검수와 필수 CI 통과 기록이 있다.
- 현재 `main`의 해당 계약에 정지·철회 표시가 없고, 병합 뒤 `main` 이력에도 없었다.
- 현재 `main`의 해당 계약 구간이 `merge_commit_sha` 시점의 내용과 같다. 비교에서 빼는 것은 아래 "기록"용으로 정해진 frontmatter 필드 2개(병합 시각, 40자리 커밋)뿐이다.

발효하는 것은 그 PR로 병합된 계약 내용뿐이다. 이후 계약 내용을 바꾸려면 새 계약 PR이 필요하다.

**한계:** AI가 Owner 계정으로 GitHub를 쓰는 환경에서는 `merged_by`만으로 사람이 직접 병합했다고 증명되지 않는다. `main` 병합을 AI가 실행하지 않는 기존 경계가 전제이며, 이 전제가 깨지면 이 절을 쓰지 않는다.

**기록:** AI가 병합 시각과 커밋을 `dev` 문서에 적는다. 감사용이며 발효 조건이 아니다. `main`에는 다음 정기 승격 때 들어간다. 이 기록과 GitHub 기록이 다르면 GitHub 기록을 따른다.

**정지·되돌리기:** 계약에 정지 또는 철회를 표시하는 PR을 Owner가 `main`에 병합한다. 그 뒤 새 항목은 이전 규칙을 따른다. 급하면 상시 승인 근거를 먼저 철회해 자동 처리를 멈춘다. 재개는 새 계약 PR로만 하며, 정지 표시를 지워도 다시 발효하지 않는다. 발효 중에 만든 항목과 발효 시각 기록은 보존한다.

**소급 금지:** 계약 병합 전에 만든 항목은 이전 규칙을 유지하며 재분류하지 않는다.

**비용:** 실수로 병합하면 바로 효력이 생긴다. 기록 PR이 주던 완충이 없어져 되돌림 PR이 필요하다. 네트워크가 없어 확인 항목을 확인할 수 없으면 미발효로 본다. 감사용 기록이 `main`에 있어도 발효 근거가 아니다.

**적용 시점:** 이 절의 발효 기록(PR #199)이 `main`에 병합된 뒤 새로 여는 계약 PR부터다. PR #181·#182(버그 계약)와 이미 발효된 계약에는 적용하지 않는다. 이 절 자체는 기존 절차(Owner 수락, `main` 병합 PR, 기록 PR)로 발효한다.

**새 이슈 유형:** 하위 작업처럼 아직 자동 생성이 허용되지 않은 유형을 새로 여는 계약은 Owner 결정(2026-12-23)의 기존 허용 유형 준수·접근 범위 확대 제외에 따라 두 단계를 따른다. 바꾸려면 새 Owner 결정이 필요하다.

**후속(별도 위임 필요):** 계약 발효와 핵심 코드 구현 위임은 별개다. 계약이 발효해도 구현이 위임된 것은 아니다. 발효 확인 코드(oh-my-ai) 구현은 승인되지 않았다. 위임할 때의 완료 조건은 다음과 같다.
- 표시 없음, 병합 뒤 추가한 표시, 대상 아님, Owner 아님, `main` 이력에 없음, 정지·철회, 조회 실패를 모두 차단한다.
- 검수·필수 CI 기록이 없거나 PR 번호가 맞지 않아도 차단한다.
- 자동 생성의 프로젝트·이슈 유형·필드·권한을 늘리거나 승인·차단 조건을 줄이는 계약을 차단한다.
- 허용 대상 밖의 변경이 섞임, `dev` 승격 PR, 병합 시점과 현재 `main`의 계약 내용이 다름, 정지 표시만 지운 재개도 차단한다.
- 발효일을 문서에 적은 기존 계약은 지금처럼 그대로 읽는다.

## 12. 사용자 흐름

```text
Jira 대상·작업 요청
→ 승인·발효된 현행 Governance SHA·Role 및 대상 Cutover 상태 확인
→ 대상 Issue의 Legacy Migration/Target Create Origin/미전환 상태 확인
→ Target로 전환된 유형/Issue에만 승인된 Taxonomy와 Field/Option Metadata 확인
→ 기존 Issue·Parent/Repo/Owner 탐색과 CRUD Scope 검증
→ 필요한 Writer Session의 작업 및 Draft PR
→ Independent Review → 필요 시 Delta Fix
→ Human Approval 및 검수 Head Merge
→ Jira 최소 필드 수정·Evidence 기록·완료 전환
→ 저장값 재조회, 필요 시 Confluence Projection 갱신
```

동일 Jira Issue가 다중 Repo에서 독립 PR을 요구하면 개별 Primary Issue를
분리한다. 예를 들어 Identity 소유 기능이 Carelog에 영향을 준다고
Product를 `identity, carelog` 복수 선택하지 않는다. 필요 시 관련 Issue/Dependency로
구현·검증 단위를 나눠 연결한다.

Jira CRUD 규칙 전문을 매 티켓에 반복 복사하지 않고 승인 문서
[**Jira Field Taxonomy**](jira-field-taxonomy.md)를 참조한다.

## 13. 과설계 방지선

- 서비스·도구 수만으로 새 Repository나 Jira Project를 만들지 않는다.
- Jira Custom Field를 문서보다 먼저 확장하지 않는다.
- 모든 Issue를 한 번에 Backfill하지 않는다.
- AI Session Prompt에 Canonical 정책 전체를 복제하지 않는다.
- Confluence를 두 번째 Decision Log로 만들지 않는다.
- Source Input의 제안을 현재 운영 사실로 승격하지 않는다.

## 14. Constraints와 Open Decisions

### Constraints

- Jira Admin 적용과 Confluence 변경은 별도 작업이다.
- Assignee는 사람이다.
- 검수된 Head만 Merge한다.
- Merge 전 Jira 완료를 금지한다.
- 실제 Secret, Host, IP를 문서화하지 않는다.

### Open Decisions

- Jira 완료 Status의 실제 Done Category
- 신규 Product/Component/Concern Custom Field Type, Context, Option ID와 Required/default 값
- **RPL은 Team-managed**이므로 현행 기본 Jira `components` 사용은 지원 근거 없이 채택하지 않는다. 신규 커스텀 선택형 필드의 실제 Issue Type별 제공/설정 방법
- Phase 1 Epic의 실제 Scope와 Dependency
- Confluence Page Properties Schema
- Repository 분리 Trigger 충족 여부
- (v1.4) Bug·Research·Tech Debt의 병합 후 자동 완료 허용 여부
- (v1.4) `main` 직접 Hotfix 경로와 그 뒤 `dev` 역반영 방식
- (v1.4) Taxonomy §8.3 Jira 측 생성 식별자 필드의 채택·검증 시점
- (v1.4) Story·Feature·Sub-task의 Target Create 경로 지원 검증

## 15. References

- [PKG-WM-01 목표 중심 Jira 업무 관리 전략 (Confluence, 사람용 Projection)](https://ranikunlabs.atlassian.net/wiki/spaces/RLAB/pages/36470785)

- [Jira Field Taxonomy 및 AI CRUD Gate — v1 제안](jira-field-taxonomy.md)

- [AI Session Governance](ai-session-governance.md)
- [ADR-0015](../adr/ADR-0015-platform-communication-messaging-scaling.md)
- [Backend Documentation Ownership](../architecture/backend-service-foundation/documentation-ownership-and-placement.md)
- [Decision Log](../decisions/decision-log.md)
- [Source Inputs Index](../../source-inputs/README.md)
- [Session Handoff Governance](../handoffs/README.md)
- [Supporting Proposed Communication ADR](../../source-inputs/ADR-PROPOSED-공통-MSA-통신-메시징-프로토콜-선택.md)
- [Supporting MSA Platform Design v2](../../source-inputs/Carelog-Finance-Dev-Harness-공통-MSA-플랫폼-설계-v2.md)

## 16. 변경 이력

| 버전 | 상태 | 주요 변경 |
|---|---|---|
| v1.4 | EFFECTIVE(2026-12-14T15:31:30+09:00) (RPL-208; SOURCE MERGED 2026-12-03; Closure 병합~기록 PR 병합 사이 생성·변경 이슈는 v1.3 확정) | 업무 계층 §3.8, 1티켓=1PR §7.1, 자동 완료 범위 §7.2, 병합 방식 §7.3, 일반 Task 생성 간소화 §11.1(Taxonomy §8.3 채택). Draft PR #54 대체 |
| v1.3 | EFFECTIVE 2026-10-28 | Workstream별 Active Objective·병렬 실행(§4), DEC-065 전사 WIP≤3 부분 대체 |
| v1.2 | EFFECTIVE 2026-10-15 | Product·Component·Concern 필수 분류 개정, Taxonomy v1.0 연계 |
