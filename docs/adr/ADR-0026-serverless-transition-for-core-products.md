---
title: "Identity·Carelog·Finance를 Lambda+DynamoDB 중심 Serverless로 전환하고 Aurora 유지 계약을 개정한다"
adr_id: "ADR-0026"
document_status: proposed
decision_status: accepted_with_constraints
decision_status_scope: owner_policy_direction_only
decision_scope: architecture
owner: architecture
authors: [claude]
reviewers: []
approvers: []
created_at: "2026-12-21"
reviewed_at: null
approved_at: null
effective_from: null
implementation_status: not_started
constraints:
  - "Owner 확정 전략 결정(2026-12-21)이며 개별 YOU-CORE 구현 위임, Source Merge, 실제 DB Cutover, 파괴적 변경, 운영 배포, 인프라 Apply에 대한 포괄 승인이 아니다"
  - "이 문서는 초안(proposed)이며 효력이 없다. dev나 main에 병합돼도 발효하지 않는다. 발효에는 §11의 별도 Owner 승인과 상태·발효일 기록이 필요하다"
  - "발효 전에는 이 ADR을 구현 착수, 운영 데이터 이전, Aurora 중단의 근거로 쓸 수 없다. 기존 문서와 결정은 각자의 상태를 따른다"
  - "실제 운영 데이터 Migration·Cutover는 별도 Owner Gate다"
  - "상시 이중 쓰기, 실시간 RDB 동기화, 범용 SQL-to-DynamoDB Query Engine은 기본 요구사항이 아니다"
affected_docs:
  - docs/adr/ADR-0025-relational-first-dynamodb-first-runtime.md
  - docs/adr/ADR-0017-shared-platform-gateway-identity-physicalization.md
  - docs/adr/ADR-0020-shared-platform-postgresql-schema-ownership.md
  - docs/adr/README.md
  - docs/decisions/decision-log.md
  - docs/architecture/backend-service-foundation/identity-dynamodb-transition-design.md
evidence_refs:
  - "Owner 확정 전략 결정 2026-12-21 (Ranikun Main Owner Decision F4 문서, 전략 확정 지시 원문)"
  - "Fable 전략 검수 2026-12-21, 판정 CHANGES_REQUIRED (원본 검수 근거 링크는 이 PR 작성 시점에 미확인, Owner 요약을 기준으로 기록)"
  - "ADR-0025 §2.5·§3 원문 (docs/adr/ADR-0025-relational-first-dynamodb-first-runtime.md)"
  - "DEC-171 (2026-12-18, 회원 데이터 정본 DynamoDB 통합 방향), DEC-178 (2026-12-19, 준비 작업 시점 부분 대체) 원문"
  - "RPL-536 Phase 2 실측 (Spring Core Lambda Java 21 SnapStart 복원 약 0.9초, Health 기준)"
  - "열린 PR #129 (서버리스 로드맵 제안, 링크 참조만), 열린 PR #133 (결정 기록 수정 중, DEC 항목 후속 추가 대상)"
supersedes: []
partially_supersedes:
  - "ADR-0025: §2.5(Finance·Carelog Aurora 유지) 및 §3 중 제품별 PostgreSQL Adapter 의무 해석 부분만"
  - "ADR-0025: §2.2 적용 대상을 신규 Dev AI·공통 Identity에서 Carelog·Finance까지 확대하는 부분"
superseded_by: []
remaining_valid_scope: "ADR-0025 §1·§2.1·§2.3·§2.4·§3(나머지 금지 항목)·§4·§5, ADR-0017·ADR-0020의 다른 서비스 schema 소유권, 서비스 간 FK·JOIN 금지, 제품의 Identity 데이터 직접 수정 금지"
replacement_decision_refs:
  - "DEC-번호 미정 — 결정 기록 DEC 항목은 PR #133 병합 후 후속 PR로 추가 (본 ADR 부록 A의 초안 문구 사용)"
---

# ADR-0026 Identity·Carelog·Finance를 Lambda+DynamoDB 중심 Serverless로 전환하고 Aurora 유지 계약을 개정한다

## 1. Decision Summary

Ranikun Labs는 공통 Identity, Carelog, Finance를 Lambda 중심 실행 환경과 DynamoDB 중심 운영 저장소로 전환한다.
PostgreSQL/JPA 기준 구현과 SQL-first 도메인 설계는 유지한다.
저장소 종속은 Repository Port와 저장소별 Adapter로 분리한다.

적용 범위:

```text
Identity: 현행 DynamoDB 정본 계약 유지 (Identity Lambda)
Carelog·Finance: Port 분리 → DynamoDB Adapter → Parity 검증 → Lambda 검증 순서로 전환 추진
실제 Cutover와 운영 데이터 이전: 제품별 별도 Owner Gate
```

핵심 제약:

```text
상시 이중 쓰기, 실시간 RDB 동기화, 범용 SQL-to-Dynamo Query Engine은 채택하지 않는다.
양방향 Migration 가능성 확보 ≠ 두 DB의 상시 동기화
이 ADR 병합 ≠ 발효. 발효는 §11의 별도 Owner 승인과 상태·발효일 기록이 필요하다
이 ADR 발효 ≠ 구현 위임·Cutover·Apply 승인
```

## 2. Status

### Document Status

```text
proposed
```

### Decision Status

```text
accepted_with_constraints (scope: owner_policy_direction_only)
```

Owner 전략 결정(2026-12-21)은 확정됐다. 다만 이 문서 자체는 초안이며, 병합 여부와 관계없이 §11의 발효 조건을 갖추기 전에는 효력이 없다.

```text
Owner 전략 결정 확정
≠ 정본 문서 발효
≠ 구현 승인
≠ Cutover 승인
≠ 운영 반영
```

## 3. Decision Scope

```text
decision_scope: architecture
```

### Scope In

```text
- Identity·Carelog·Finance의 저장소·실행 환경 전략 (Serverless 전환 방향)
- 기존 ADR-0025 §2.5 Aurora 유지 계약과 §3 일부 해석의 개정
- 제품별 Serverless 적용 경계와 전환 단계 순서
- 공통 Backend Foundation, Parity Test Kit, PostgreSQL↔DynamoDB Migration Toolkit의 단계적 구현 원칙
- DEV 자동 배포 및 main 출시 검증 체계의 위치
```

### Scope Out

```text
- 제품 기능 우선순위와 출시 범위 (Dev AI V0.1 출시 범위는 바뀌지 않는다)
- Carelog 도메인 결함 후보의 확정 여부 (제품 계약 검증 트랙에서 별도 판정)
- Finance 금융 도메인 불변식 세부 (Finance 제품 계약에서 별도 판정)
- 실제 운영 데이터 이전 일정, Cutover 조건의 수치 확정
- AWS 리소스 생성, Terraform Apply, 운영 배포
- Identity Reserved Concurrency·응답 시간 실측 결과 (검증 조건으로만 기록)
- Contract 필드 전체, Fixture Assertion, Runtime 지원 사실
```

## 4. Context

- Dev AI 인증 경로는 서버가 꺼진 상태에서도 동작해야 한다. 그래서 Identity 인증 정본은 DynamoDB 기준 Lambda로 이미 전환하는 방향이다 (ADR-0025 §2.4, DEC-151, DEC-171).
- ADR-0025 §2.5는 Finance·Carelog를 당분간 Aurora에 두었다. 장기적으로 불필요한 Aurora 의존을 줄인다는 별도 결정으로 남겨 두었다.
- 2026-12-21 Owner는 Identity뿐 아니라 Carelog·Finance까지 Serverless로 전환하고, Aurora 유지 계약을 개정하라고 확정했다.
- Fable 전략 검수(2026-12-21)는 CHANGES_REQUIRED로 판정했다. Owner는 Identity 유지, Carelog·Finance 전환 추진, Migration Toolkit 단계적 구현, Parity Kit 핵심 계약 중심으로 처리했다. Fable이 지적한 위험은 무시하지 않고 §9 검증 조건으로 남긴다.
- 개인 프로젝트 규모에서 낮은 고정비와 운영 복잡도가 우선이라는 ADR-0025의 전제는 유지한다.

## 5. 기존 계약과의 대체·유지 범위

이 표는 이 ADR이 발효하면(§11) 기존 계약의 어느 부분을 바꾸는지 적는다. 발효 전에는 아무것도 바꾸지 않는다. 역사적 결정 본문은 삭제하지 않는다.

| 대상 | 원문 요지 | 이 ADR 처리 (발효 시) | 이 ADR 발효 전 상태 |
|---|---|---|---|
| DEC-151 "Finance·Carelog는 당분간 Aurora 유지" 조항 | 대체. 이 ADR 발효 시 Serverless 전환 추진으로 바꾼다 (결정 기록 DEC는 PR #133 병합 후 추가) | 현행 방향(발효 전) |
| ADR-0025 §1 맥락 | Identity 서버리스 전환 근거, Aurora 기동 병목 | 유지. 역사적 근거로 보존 | 현행 방향(발효 전) |
| ADR-0025 §2.1 Relational-first Design | 논리 모델은 PostgreSQL ERD로 먼저 설계 | 유지. SQL-first 도메인 설계로 재확인 | 현행 방향(발효 전) |
| ADR-0025 §2.2 DynamoDB-first Runtime | 신규 서비스 운영 저장소 기본값 DynamoDB | 유지. 적용 대상을 Carelog·Finance까지 확대 (부분 개정) | 신규 Dev AI·Identity 한정 |
| ADR-0025 §2.3 Migration-ready Architecture | Port·Adapter 분리, 일회성 Migration Converter | 유지. Migration Toolkit을 양방향 단계형으로 구체화 | 현행 방향(발효 전) |
| ADR-0025 §2.4 Identity 인증 정본 DynamoDB | Identity Lambda, Upstash 보조 전용 | 유지. 변경 없음 | 현행 방향(발효 전) |
| ADR-0025 §2.5 Finance·Carelog Aurora 유지 | 당분간 Aurora 유지, 장기적으로 Aurora 의존 축소 | **대체**. Serverless 전환 추진으로 바꾼다 | 현행 방향(발효 전) — 이 ADR 발효 시 대체 |
| ADR-0025 §3 하지 않는 것 중 "모든 신규 서비스의 PostgreSQL Adapter 의무 구현" | 의무 구현 금지 | **부분 대체**. 핵심 도메인은 JPA/PostgreSQL 기준 구현을 유지하고 Parity 대상으로 둔다. 의무가 아니라 제품별 Parity 대상 한정 | 현행 방향(발효 전) — 이 ADR 발효 시 부분 대체 |
| ADR-0025 §3 나머지 (AOP로 JPA를 DynamoDB로 변환, 범용 SQL 변환기, 자체 ORM, 영구 Dual-write, 실사용 없는 추상화, 범용 Converter Framework 선행 개발) | 금지 | **유지**. 신규 전략도 같은 금지를 따른다 | 현행 방향(발효 전) |
| ADR-0025 §4·§5 결과·개정 대상 결정 목록 | DEC-091·093·095·119·123·127·151 관련 | 유지 | 현행 방향(발효 전) |
| DEC-171 통합 방향 (회원 정본 SSOT DynamoDB, 공통 Identity) | 방향 채택 | **유지** | 현행 방향(발효 전) |
| DEC-171 "Aurora는 제품별 비즈니스 데이터 중심 유지" 해석 | Aurora 유지 | **대체** (Carelog·Finance 전환 추진). 결정 기록 DEC는 PR #133 병합 후 부분 대체로 추가 | 현행 방향(발효 전) — 이 ADR 발효 시 대체. DEC 추가만으로 이 ADR이 발효하지 않는다 |
| DEC-171 시점 항목 | 출시 이후 | DEC-178에서 이미 부분 대체됨. 이 ADR은 시점을 바꾸지 않는다 | DEC-178 기준 |
| DEC-178 격리 에픽 브랜치 진행 방식 | 준비 작업 병렬 진행 | 유지 | 현행 방향(발효 전) |

이 ADR은 발효하기 전에는 Aurora 유지 계약(ADR-0025 §2.5)을 바꾸지 않으며, 병합만으로도 바꾸지 않는다. 발효 후에도 Finance·Carelog 실제 DB Cutover는 별도 Gate가 필요하다.

## 6. 결정

### 6.1 Serverless 전환 범위

1. Identity·Carelog·Finance를 Serverless로 전환한다.
2. 실행 환경은 Lambda 중심으로 한다.
3. 실제 DEV·PROD 운영 저장소는 DynamoDB 중심으로 한다.
4. 도메인 설계는 SQL-first로 한다 (관계·제약·트랜잭션 경계를 PostgreSQL ERD로 먼저 정의).
5. 구현 기준은 PostgreSQL/JPA를 유지한다.
6. Domain·Application은 Repository Port에만 의존한다. 저장소별 Adapter(JPA/PostgreSQL, DynamoDB)를 분리한다.
7. JPA↔DynamoDB 핵심 도메인 Parity Test로 두 Adapter의 계약 동치를 검증한다. 대상은 Carelog·Finance 핵심 도메인이다. Identity는 현행 계약을 유지하며 Parity 필요 여부를 별도로 판단한다.
8. PostgreSQL↔DynamoDB 양방향 Migration Toolkit을 단계적으로 구현한다.
9. 공통 Backend Foundation은 재사용하되 단순화한다. 제품 참조 구현에서 필요한 부분만 추출한다.
10. DEV 자동 배포와 main 출시 검증 체계를 갖춘다.

### 6.2 기본 요구사항이 아닌 것

- 상시 이중 쓰기(Dual-write)
- 실시간 RDB ↔ DynamoDB 동기화
- 범용 SQL-to-DynamoDB Query Engine

양방향 변환 가능성을 보장하는 것과 두 DB를 상시 동기화하는 것을 구분한다. Toolkit은 전환·검증·롤백용이며 상시 동기화 기능이 아니다.

### 6.3 Migration Toolkit 단계

| 단계 | 내용 | 이 ADR의 범위 |
|---|---|---|
| 1 | 제품별 참조 구현 (Identity, Carelog, Finance 각각) | 구현 순서 원칙 |
| 2 | 반복된 기능 추출 (Checkpoint, Resume, Checksum, 오류 기록, 검증 결과 보고, 재시도·복구) | 원칙만. 추출 범위는 참조 구현 뒤 결정 |
| 3 | 실제 전환 준비 (백업·복원, 전환 리허설, Cutover 조건, Rollback 가능 조건, 전환 후 정합성 검증) | 조건 정의만. 실행은 별도 Owner Gate |

## 7. 제품별 적용 경계

| 제품 | 현재 상태 | 전환 순서 | 실제 Cutover |
|---|---|---|---|
| Identity | DynamoDB 정본 계약 (ADR-0025 §2.4, DEC-151·DEC-171). Identity Lambda 전환 진행 | 현행 계약 유지. 용량·응답 시간 검증 선행 | 공통 Identity 전환 절차는 별도 Gate |
| Dev AI | V0.1 출시 우선. DEV E2E 최우선 | 이 ADR은 출시 범위를 바꾸지 않는다 | 출시 검증과 분리 |
| Carelog | Aurora 운영 유지 (ADR-0025 §2.5 현행) | Port 분리 → DynamoDB Adapter → Parity → Lambda 검증 | 별도 Owner Gate |
| Finance | Aurora 운영 유지 (ADR-0025 §2.5 현행) | Port 분리 → DynamoDB Adapter → Parity → Lambda 검증 | 별도 Owner Gate |

Carelog·Finance 도메인 계약의 결함 후보와 금융 도메인 불변식은 이 ADR이 확정하지 않는다. 각 제품 계약 검증 트랙에서 판정한다.

## 8. Trade-off

나라면 "Identity 유지 + Carelog·Finance는 Port 분리와 Parity 검증 뒤 단계 전환"을 택한다. 이유는 다음과 같다.

- Identity 경로는 이미 DynamoDB 정본으로 검증 진행 중이라 새 위험이 적다.
- Port와 Parity 없이 Aurora를 한 번에 옮기면 JOIN·트랜잭션 의미 손실을 되돌릴 수 없다.

버리는 것:

- Aurora 단일 DB의 JOIN, 임의 조회, 다중 엔터티 트랜잭션 편의
- 임의 조합 조회·운영 분석의 즉시성 (별도 Export가 필요해진다)
- 제품별 Serverless 전환 기간 동안의 단일 DB 단순성

대안별 판단:

| 대안 | 판단 |
|---|---|
| A. Aurora 유지 (현행 ADR-0025 §2.5) | 위험은 낮으나 Owner 확정 전략과 충돌하므로 채택하지 않는다 |
| B. 전 제품 DynamoDB 즉시 전환 | Parity와 Port 없이 진행하면 정합성 위험이 크다. 채택하지 않는다 |
| C. 상시 이중 쓰기 | Owner 전략에서 기본 요구가 아니다. 채택하지 않는다 |
| D. Port·Adapter·Parity 뒤 제품별 단계 전환 (채택) | 전환 비용은 크지만 되돌림 지점과 검증 기준을 남긴다 |

숨은 비용:

- JPA Adapter와 DynamoDB Adapter 두 벌을 유지한다. 유지보수 비용과 결합도가 늘어난다.
- Parity 테스트 자체가 관계형 의미를 DynamoDB에 옮기려는 압력이 된다. 핵심 계약으로 범위를 좁혀야 한다.
- DynamoDB 접근 패턴을 먼저 고정해야 한다. 접근 패턴이 바뀌면 Adapter 재작업이 생긴다.

## 9. 남은 위험과 검증 조건

Fable 검수(2026-12-21, CHANGES_REQUIRED)가 제기한 위험을 기록한다. 각 항목은 구현·검증 전에 닫아야 하는 조건이다.

| 영역 | 위험 | 검증 조건 | 상태 |
|---|---|---|---|
| 비용 | Serverless 전환 뒤 Parity·Toolkit 유지비가 고정비 절감을 상쇄할 수 있다 | 제품별 참조 구현 뒤 비용 실측 후 단계 게이트에서 재평가 | NOT_VERIFIED |
| 복잡도 | 두 Adapter와 Toolkit 3단계가 동시에 진행되면 운영 부담이 커진다 | 단계별 게이트를 두고 Toolkit 2단계는 실사용 중복 뒤에만 추출 | 원칙 채택 |
| 데이터 정합성 | 상시 이중 쓰기 없이 전환할 때 불일치 구간이 생긴다 | Cutover 조건·Rollback 조건·전환 후 정합성 검증을 실행 전 확정 | 별도 Gate |
| 조직 격리 | Carelog·Finance의 조직 격리가 JPA 세션(Hibernate Filter)에 숨어 있다. DynamoDB Adapter는 이 책임을 명시 구현해야 한다 | Adapter마다 조직 경계 조건을 명시하고 격리 테스트를 Parity 항목에 포함 | 검증 조건 |
| Parity 의미 누수 | 관계형 의미(FK, JOIN, 트랜잭션 격리)가 Parity 계약에 섞여 들어올 수 있다 | Parity 계약은 핵심 도메인 불변식으로 한정. 관계형 의미는 제외 목록에 명시 | 검증 조건 |
| 보안·CI 권한 | CI 역할 권한이 과하면 전환 범위 밖 리소스를 건드릴 수 있다 | 최소 권한 분리 검토. 권한 변경은 Terraform·platform-infra 승인 경계 준수 | 검증 조건 |
| Identity 동시성·지연 | Reserved Concurrency 10과 최소 응답 지연 1.5초의 적용 경로가 실측되지 않았다. 초당 약 6.7건은 추정치다 | 인증 경로별 평균·P95·P99, Throttling, 재시도·장애 전파를 실측. 실측 없이 전체 처리량으로 일반화하지 않는다 | NOT_VERIFIED |
| 운영 Cutover | 실제 데이터 이전이 승인 없이 시작될 수 있다 | 별도 Owner Gate 없이 실행하지 않는다 | 별도 Gate |

## 10. 결과

- 좋아지는 것: 인증 경로가 서버(ECS·Aurora) 기동을 기다리지 않는다. 제품별 저장소 의존이 Port 뒤로 옮겨진다.
- 대가: 저장소별 트랜잭션 의미 차이를 Port 계약과 Parity 테스트로 관리해야 한다. 구현 비용과 검증 비용이 증가한다.
- 현재 상태: 전략 정본 개정 준비 단계다. 구현·Cutover·운영 반영은 0건이다.

## 11. 발효 조건

이 문서는 초안(proposed)으로 유지한다. `dev` 병합도 `main` 병합도 그 자체로는 발효가 아니다. `proposed`인 동안에는 `main`에 있어도 효력이 없다.

발효는 아래 세 가지가 모두 갖춰진 때다.

1. Owner가 이 ADR의 발효를 별도로 승인하고, 승인자와 승인일(`approvers`, `approved_at`)이 기록된다. 2026-12-21 전략 결정과 PR 병합 승인은 이 발효 승인을 대신하지 않는다.
2. `document_status`가 승인 상태로 바뀌고 `effective_from`에 발효일이 기록된다.
3. 위 기록이 담긴 내용이 `main`에 반영된다 (DEC-179: `dev` 병합은 발효가 아니다).

함께 지킬 것:

- 이 ADR의 발효는 ADR-0025나 다른 결정·계약을 발효시키지 않는다. 각 문서의 상태는 그 문서의 승인 절차로 정한다.
- ADR-0025 frontmatter는 이 ADR의 초안 단계에서 건드리지 않는다. `knowledge check`가 `superseded_by`를 `supersedes` 계산값과 맞추므로, 한쪽만 바꾸면 FAIL이 난다. ADR-0025의 `superseded_by` 표기는 이 ADR 발효 후 후속 PR에서 맞춘다.
- 결정 기록 DEC 항목은 PR #133 병합 뒤 후속 PR로 추가한다 (부록 A). DEC 항목 추가는 이 ADR의 발효가 아니다.
- 구현 위임, Source Merge, 운영 DB 이전, 인프라 Apply는 발효 전후 모두 이 ADR로 승인되지 않는다. 각각 별도 승인이 필요하다.

## 부록 A. 결정 기록 DEC 초안 (PR #133 병합 후 추가)

```text
## DEC-번호 미정 — 2026-12-21 Identity·Carelog·Finance를 Lambda+DynamoDB 중심 Serverless로 전환하고 Aurora 유지 계약을 개정한다 (RPL-566)

Status: accepted_with_constraints (Owner 2026-12-21 전략 확정). 이 DEC는 전략 방향만 확정한다. 구현 위임·Source Merge·실제 DB Cutover·파괴적 변경·운영 배포·인프라 Apply 승인이 아니다.
부분 대체(ADR-0026 발효 시): ADR-0025 §2.5(Finance·Carelog Aurora 유지), §2.2 적용 대상 확대, §3 중 PostgreSQL Adapter 의무 해석. DEC-151의 "Finance·Carelog는 당분간 Aurora 유지" 조항. DEC-171의 "Aurora는 제품별 비즈니스 데이터 중심 유지" 해석.
유지: DEC-171 통합 방향(회원 정본 SSOT DynamoDB), DEC-151의 Identity 정본 조항(ADR-0025 §2.4), DEC-178.
근거: docs/adr/ADR-0026-serverless-transition-for-core-products.md
Jira: RPL-566
발효: 병합만으로 발효하지 않는다. ADR-0026 §11의 발효 조건(별도 Owner 승인, 상태·발효일 기록, main 반영)을 따른다
```

## 부록 B. 열린 PR 관계

- PR #129 (서버리스 로드맵 제안): 로드맵 상세 문서이며 이 ADR의 전략 정본이 아니다. 로드맵 세부는 #129 문서를 링크로만 참조한다.
- PR #133 (R&R·결정 기록 수정 중): `decision-log.md`를 수정 중이므로 이 PR은 `decision-log.md`를 건드리지 않는다. DEC 추가는 #133 병합 후 후속 PR로 진행한다.
