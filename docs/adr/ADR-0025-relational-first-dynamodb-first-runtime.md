---
title: "Relational-first Design, DynamoDB-first Runtime, Migration-ready Architecture를 Ranikun Labs 데이터 전략으로 정한다"
adr_id: "ADR-0025"
document_status: proposed
decision_status: accepted_with_constraints
decision_status_scope: owner_policy_direction_only
decision_scope: architecture
owner: architecture
authors: [claude]
reviewers: []
approvers: []
created_at: "2026-12-17"
reviewed_at: null
approved_at: null
effective_from: null
implementation_status: not_started
constraints:
  - "Owner 승인 범위는 기술 방향(2026-12-17)이다. Foundation 계약 조항 개정·발효는 별도 PR과 독립 검수 후다"
  - "Finance·Carelog의 Aurora 운영은 이 ADR로 바뀌지 않는다"
  - "구현 위임·AWS 리소스 생성·Migration·Cutover·인프라 삭제 승인이 아니다"
affected_docs:
  - docs/adr/ADR-0017-shared-platform-gateway-identity-physicalization.md
  - docs/adr/ADR-0020-shared-platform-postgresql-schema-ownership.md
  - docs/contracts/backend-service-foundation/platform-v2-auth-contract.md
  - docs/architecture/backend-service-foundation/identity-dynamodb-transition-design.md
  - docs/decisions/decision-log.md
evidence_refs:
  - "Owner 결정 2026-12-17 (Order 세션 3~5차, Confluence 55640065 부록 12·16절, Jira RPL-422 코멘트 11679)"
  - "Owner 지시 2026-12-17 Ranikun Main V4 BOOTSTRAP (신규 데이터 전략 및 Identity 전환 풀버전)"
  - "RPL-536 Phase 2 실측 (platform-services dc3d5fbe1c6795b36506e62880b8690a77a56e38)"
supersedes: []
partially_supersedes:
  - "ADR-0020: Shared Identity의 canonical persistence namespace(`shared_services_db.identity`) 부분만"
  - "ADR-0017: Identity persistence 저장소(PostgreSQL·Redis) 부분만"
superseded_by: []
remaining_valid_scope: "ADR-0017·ADR-0020의 다른 서비스 schema 소유권, 서비스 간 FK·JOIN 금지, 제품의 Identity 데이터 직접 수정 금지"
---

# ADR-0025 Relational-first Design / DynamoDB-first Runtime / Migration-ready Architecture

## 1. 맥락

- Dev AI 인증(가입·로그인·토큰 갱신)이 SCG Gateway·Core ECS와 Aurora 재개를 기다린다. 서버가 꺼진 상태에서 첫 요청이 수십 초 걸리고, 이것이 Dev AI V0.1 Open Beta 출시 병목이다.
- 기존 V2 설계(RPL-422 D1·D3·D6)는 Aurora를 계정 정본으로 두고 DynamoDB를 사본으로 두었다. 그 결과 2-저장소 쓰기 순서·재조정·잠금 규칙(계약 §3.5·§3.6·§3.10)이 계약의 큰 부분이 됐다.
- RPL-536 실측: Spring Core가 Lambda Java 21 + SnapStart(1024MB)에서 복원 약 0.9초로 기동한다(Health 기준).
- 개인 프로젝트 규모에서 낮은 고정비와 운영 복잡도가 우선이다.

## 2. 결정

1. **Relational-first Design**: 논리 모델·관계·제약은 PostgreSQL ERD로 먼저 설계한다. PostgreSQL 서버 운영은 의무가 아니다.
2. **DynamoDB-first Runtime**: 신규 서비스의 운영 저장소 기본값은 DynamoDB On-demand다. 신규 Dev AI와 공통 Identity부터 적용한다. 실제 제품 요구가 DynamoDB에 맞지 않으면(임의 조합 조회·집계가 핵심, 매 요청 다수 엔터티 참조 무결성, 접근 패턴 미고정) 근거를 붙여 RDB를 별도로 검토한다.
3. **Migration-ready Architecture**: Domain·Application·Repository Port는 저장소에 종속되지 않는다. 저장소별 Persistence Adapter·Mapper와 일회성 Migration Converter(Export → Transform → Validate → Import → Reconcile → Cutover)로 전환 가능성을 확보한다.
4. **Identity 인증 정본은 DynamoDB**다. Identity Lambda(Java 21, Spring Boot, SnapStart, 초기 1024MB, Non-VPC). 기존 Upstash Redis는 보조 기능(rate limit 등)에만 쓰고 정본으로 쓰지 않는다. ElastiCache·신규 NAT Gateway는 쓰지 않는다. 기존 OAuth·MCP Lambda를 최대한 재사용한다.
5. Finance·Carelog는 당분간 Aurora를 유지한다. 장기적으로 불필요한 Aurora 의존을 줄인다(별도 결정).

## 3. 하지 않는 것

AOP로 JPA 호출을 DynamoDB로 변환, 범용 SQL 변환기, 자체 ORM, 영구 Dual-write, 모든 신규 서비스의 PostgreSQL Adapter 의무 구현, 실제 사용 사례 없는 공통 추상화, 범용 Converter Framework 선행 개발.

Dev AI의 초기 Knowledge 조회에 신규 Redis Cache를 두지 않는다(제안). §2.4의 기존 Identity Redis 사용은 바꾸지 않는다. 필요가 측정으로 확인되면 별도로 결정한다.

## 4. 결과

- 좋아지는 것: 인증 경로가 ECS·Aurora 기동 없이 동작한다. 2-저장소 순서·재조정 규칙이 단일 저장소 조건부 쓰기로 줄어든다. 유휴 고정비가 0에 가깝다.
- 대가: DynamoDB 접근 패턴을 먼저 고정해야 한다. 임의 조회·운영 분석은 별도 Export가 필요하다. 저장소별 트랜잭션 의미 차이를 Port 계약과 계약 테스트로 관리해야 한다. Spring·JPA 숙련을 그대로 쓰지 못하는 Adapter 작성 비용이 든다.
- 기존 보안 불변식(ACTIVE·GRANTED만 허용, 단조 마커, 동의 세대, refresh 회전·재사용 방지, fail-closed, 제품 인증 계약)은 그대로 유지한다. 대응표는 설계 문서 §6.

## 5. 개정이 필요한 기존 결정

DEC-091(D1) 부분 대체, DEC-093(D3) 대체, DEC-095(D6) 대체, DEC-119·DEC-123 대체, DEC-127 재정의. 세부는 [Identity DynamoDB 정본 전환 통합 설계](../architecture/backend-service-foundation/identity-dynamodb-transition-design.md) §10, 결정 기록 DEC-151.
