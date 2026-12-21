# Identity DynamoDB 정본 전환 통합 설계 (Ranikun Labs 신규 데이터 전략 1차 적용)

- Status: Proposed (Owner 설계 승인 전. 구현·배포·Migration·Cutover 승인 아님)
- Scope: Ranikun Labs 신규 데이터 전략, Shared Identity 인증 정본의 Aurora → DynamoDB 전환, Dev AI V0.1 Open Beta 출시 Critical Path
- Canonical owner: `harness-foundation-docs`
- 상위 결정: [ADR-0025](../../adr/ADR-0025-relational-first-dynamodb-first-runtime.md), DEC-151 (decision-log)
- Jira: RPL-422 (상위 Epic). 전환 Primary Issue는 Owner 결정 대기(§14 D-1)
- Implementation completed: No / Runtime supported: No / Product released: No
- 작성: Ranikun Main 세션, 2026-12-17. 근거 저장소 기준 HEAD는 §15에 고정한다.

## 0. 결론 요약

1. **Identity 코드는 이미 Port/Adapter 구조다.** `application/port/*` 인터페이스와 `adapter/persistence/*` JPA 구현이 분리돼 있고, application·core 계층에서 JPA 참조는 0건이다. 전환은 "재작성"이 아니라 **기존 Port에 DynamoDB Adapter를 추가하고 Lambda 진입점을 붙이는 작업**이다.
2. **DynamoDB 쪽 절반은 이미 있다.** `account-status`(version·revokedAfter·mcpRevokedAfter·devAiAccess), `identity-handoff`, `oauth-state`(Consent·ClientEpoch·AuthTx·Grant·토큰), `snapshot-session-revocation` 테이블과 IAM 역할이 Terraform에 정의돼 있고(기본 꺼짐), OAuth·MCP Lambda(Node)는 Core·Aurora를 호출하지 않는다. 지금 Aurora에 남은 것은 **계정·비밀번호·외부 계정·refresh 세션·shared_signup**이다.
3. **핵심 변경은 "사본(mirror)을 정본으로 승격"**이다. 기존 계약의 2-저장소 쓰기 순서(§3.5)·재조정(§3.6)·I0~I2 잠금 규칙이 단일 저장소 조건부 쓰기·트랜잭션으로 바뀐다. 보안 불변식(ACTIVE만 허용, 단조 마커, 동의 세대, refresh 회전, fail-closed)은 그대로 유지한다.
4. **Aurora는 지금 제거하지 않는다.** Finance·Carelog가 같은 `dev-shared` 클러스터를 쓴다. 이번 전환으로 제거되는 것은 `identity` 스키마 의존과 Core ECS 인증 경로뿐이다. 달러 절감은 작다(현재 DEV 월 ≈ $7.9, ECS는 이미 desired 0). 실제 이득은 **인증이 ECS·Aurora 기동 없이 동작**하는 것과 운영 복잡도 감소다.
5. **출시 병목은 설계가 아니라 미배선 구간이다.** OAuth 로그인 경로는 현재 HEAD에서 503(로그인 의존성 미배선)이고, 동의 기록을 실제로 쓰는 운영 코드가 없다. 신규 Identity Lambda가 계정·로그인·handoff 쓰기를 맡는 것이 Critical Path다. Consent 쓰기는 OAuth Lambda(Node) 단일 주체다(§6.3).

## 1. 신규 데이터베이스 전략 (Ranikun Labs 공통)

정본: ADR-0025. 요지만 둔다.

| 원칙 | 의미 | 하지 않는 것 |
|---|---|---|
| Relational-first Design | 논리 모델·관계·제약은 PostgreSQL ERD로 먼저 설계한다. 리뷰·Migration·역전환의 공통 언어다 | PostgreSQL 서버 상시 운영 의무화 |
| DynamoDB-first Runtime | 신규 서비스 운영 저장소 기본값은 DynamoDB On-demand. 신규 Dev AI와 공통 Identity부터 | 부적합 사례에 강제(근거 제시 후 RDB 별도 검토) |
| Migration-ready | Domain·Application·Port는 저장소 무관. 저장소별 Adapter·Mapper + 일회성 Migration Converter | 범용 ORM·SQL 변환기·AOP 가로채기·영구 Dual-write 선행 개발 |

적용 범위: 신규 서비스·공통 Identity. Finance·Carelog는 현 Aurora 운영 유지, 장기적으로 불필요한 Aurora 의존을 줄인다(별도 결정).

RDB 선택 기준(예외 판정): (a) 임의 조합 조회·집계가 핵심 기능, (b) 다수 엔터티 간 강한 참조 무결성이 매 요청 필요, (c) 접근 패턴이 사전에 고정되지 않음. 셋 중 하나가 실제 제품 요구로 확인되면 근거와 함께 RDB를 검토한다. Identity는 셋 다 해당하지 않는다(키 조회·유일성·상태 전이 위주).

## 2. AS-IS / TO-BE 아키텍처

### 2.1 AS-IS (2026-12-17, 코드·Terraform 기준)

```text
[Dev AI 브라우저] ─/api/v1/auth/*─▶ API GW(devai, Tunnel HTTP_PROXY) ─▶ SCG Gateway(ECS) ─▶ Core(ECS, Spring)
                                                                                         ├─ Aurora identity.* (정본)
                                                                                         ├─ Redis(blacklist·oauth state·consent token)
                                                                                         └─ DynamoDB account-status(사본)·handoff(쓰기)
[MCP 클라이언트] ─▶ OAuth Lambda(Node, oidc-provider) ─▶ DynamoDB oauth-state·account-status(읽기)·handoff(소비)
                ─▶ MCP Lambda(Node) ─▶ DynamoDB oauth-state·account-status(읽기)
[Carelog/Finance] ─▶ SCG Gateway(ECS) ─JWT(HMAC) 검증·헤더 주입─▶ carelog-api / finance-api(ECS) ─▶ Aurora(각 스키마)
ecs-wake Lambda: gateway·core·carelog·finance ECS 기동
```

문제: Dev AI 로그인·가입·토큰 갱신이 Gateway·Core ECS와 Aurora 재개를 기다린다(첫 요청 수십 초 수준). 정본(Aurora)과 사본(DynamoDB) 사이 순서·재조정 규칙이 계약의 큰 부분을 차지한다(§3.5·§3.6·§3.10 I0~I6, T36~T68).

### 2.2 TO-BE

```text
[Dev AI 브라우저] ─/api/v1/auth/*─▶ API GW(devai) ─AWS_PROXY─▶ Identity Lambda(Java 21, Spring, SnapStart, 1024MB, Non-VPC)
                                                                 ├─ DynamoDB identity(계정·자격증명·유일성·세션·감사) [정본]
                                                                 ├─ DynamoDB account-status(상태·자격·마커) [정본으로 승격]
                                                                 ├─ DynamoDB identity-handoff [Put만. Consent·ClientEpoch 쓰기는 OAuth Lambda 단일, oauth-state 권한 없음]
                                                                 └─ Upstash Redis(rate limit 보조, 정본 아님)
[MCP 클라이언트] ─▶ OAuth Lambda(Node, 재사용) / MCP Lambda(Node, 재사용) ─▶ 같은 DynamoDB 테이블
[Carelog/Finance] ─▶ 기존 SCG Gateway·제품 ECS·Aurora 유지 (토큰 검증 계약만 유지)
```

불변식(TO-BE 목표): 가입·이메일 인증·로그인·토큰 발급/갱신·공통 사용자 조회·상태/자격 조회·OAuth 동의·MCP 인증·로그아웃/회수가 **ECS·Aurora 없이 성공**한다.

예외(명시): Carelog 제품 토큰은 발급 시 Carelog `GET /internal/identity/claims/{accountId}`로 organizationId·role·publicId를 가져온다. 이 부분은 Carelog 제품 데이터라 Carelog ECS가 필요하며, 이번 전환 범위에서 바꾸지 않는다(Dev AI 경로는 해당 없음).

## 3. PostgreSQL 논리 ERD

기존 V1~V6를 기준으로 정합화한 논리 모델이다. 굵은 표시는 기존에 없던 것이다. 타입은 PostgreSQL 기준이다.

```text
account (1) ─┬─ (0..1) password_credential
             ├─ (0..n) external_identity
             ├─ (0..1) email_ownership      ← 유일성 단위
             ├─ (0..n) email_verification
             ├─ (0..n) product_entitlement  ← dev_ai_access 일반화
             ├─ (0..n) refresh_family ── (1..n) refresh_token
             ├─ (0..1) signup_application   ← shared_signup
             └─ (0..n) audit_event
oauth_client_consent(account, client) ── (0..n) oauth_grant  [저장: oauth-state, OAuth Lambda 소유 모델]
product_client (참조 데이터)
```

| 엔터티 | 키 / 주요 컬럼 | 제약·불변식 | 기존 대응 |
|---|---|---|---|
| account | id uuid PK, status, primary_email(nullable), version bigint, revoked_after timestamptz, mcp_revoked_after timestamptz, created_at, updated_at | status ∈ {INACTIVE, ACTIVE, SUSPENDED, WITHDRAWN}; WITHDRAWN 종단; id 재사용 금지; 마커 단조 증가; version 단조 증가 | V1·V4 + account-status 사본 속성 |
| password_credential | account_id PK/FK, login_id UNIQUE, password_hash, credential_revision bigint | revision 단조 증가(V3 트리거) | V1·V3 |
| **email_ownership** | email_normalized PK, account_id UNIQUE FK, verified_at nullable | 정규화 이메일당 계정 1개. 계정당 1개 | 신규(V1은 primary_email 컬럼만, UNIQUE 없음) |
| **email_verification** | id PK, account_id FK, email_normalized, code_hash, expires_at, consumed_at, attempts | 1회 소비, 만료는 시각 판정 | 신규 |
| external_identity | id PK, account_id FK, provider, provider_subject, email_snapshot | UNIQUE(provider, provider_subject) | V1 |
| product_entitlement | (account_id, product) PK, state ∈ {GRANTED, REVOKED}, granted_at, revoked_at, source | 행 없음 = 권한 없음. GRANTED만 허용 | V5 `dev_ai_access` 일반화 |
| refresh_family | family_id PK, account_id FK, client_id, created_at, absolute_expires_at, revoked_at | 절대 수명 시각 판정 | V1·V2(계정당 1행 평문) 대체 |
| refresh_token | token_hash PK, family_id FK, issued_at, expires_at, consumed_at, replaced_by | 해시만 저장; 1회 소비; 재사용 시 family 폐기 | 계약 §4 |
| signup_application | application_id PK(43자), account_id UNIQUE nullable, state, generation, ticket_hash, owner_hmac | V6 트리거 불변식(상태 역행 금지 등) | V6 |
| audit_event | id PK, account_id, actor, action, reason, occurred_at, request_id | 추가 전용 | 신규(현재 로그만) |
| product_client | client_id PK, product, channel, enabled | 정규식·enum CHECK | V1 |
| carelog_registration_operation | operation_key PK, account_id UNIQUE | Carelog 등록 멱등 | V3 (Carelog 경로 유지 시에만) |

보존 정책(초안): account는 WITHDRAWN 후에도 id 재사용 방지용 묘비(tombstone) 영구 보존, 개인정보 필드는 탈퇴 정책 확정 시 파기(ADR-0024 탈퇴 정책 Proposed와 연동, RPL-535 백업 재활성 방지). refresh_token 소비 기록은 family 절대 수명(90일)+계약 O-2(10초) 이상. audit_event 보존 기간은 UNKNOWN(Owner 결정 아님, 운영 기본 1년 제안).

## 4. DynamoDB 물리 모델 및 접근 패턴

### 4.1 테이블 분리 결정

**Multi-table 유지 + Identity 신규 테이블 1개**를 추천한다.

- 신규 `dev-platform-identity`: 계정 상세·자격증명·유일성 잠금·이메일 인증·refresh family/token·signup·감사.
- 기존 `dev-platform-account-status`: **정본으로 승격**. 이미 OAuth·MCP·Snapshot Lambda가 IAM으로 좁게 읽는다(GetItem, revokedAfter 투영). 통합하면 이 IAM 경계가 넓어지므로 합치지 않는다.
- 기존 `identity-handoff`, `oauth-state`, `snapshot-session-revocation`: 그대로 재사용.
- 이유: 보안 경계(OAuth Lambda는 계정 자격증명 테이블에 접근 권한이 없어야 함)가 테이블 단위 IAM으로 가장 단순하게 강제된다. 버리는 것: Single-table의 한 번 조회 이점. Identity 접근 패턴은 키 조회 위주라 손실이 작다.
- TransactWriteItems는 테이블을 넘어 원자적으로 동작한다(한 트랜잭션 최대 100 항목). 가입·차단처럼 두 테이블을 함께 바꿔야 하는 쓰기는 트랜잭션 1회로 묶는다.

### 4.2 `dev-platform-identity` 키 설계 (PK `pk`, SK `sk`, 모두 S)

| Item | pk | sk | 주요 속성 | TTL |
|---|---|---|---|---|
| 계정 상세 | `ACCT#<accountId>` | `PROFILE` | primaryEmail, createdAt, schemaVersion | 없음 |
| 비밀번호 | `ACCT#<accountId>` | `CRED#PASSWORD` | loginId, passwordHash, credentialRevision | 없음 |
| 이메일 유일성 잠금 | `EMAIL#<normalized>` | `OWNER` | accountId, verifiedAt | 없음 |
| 로그인 ID 유일성 잠금 | `LOGIN#<loginId>` | `OWNER` | accountId | 없음 |
| 외부 계정 유일성 잠금 | `EXT#<provider>#<subject>` | `OWNER` | accountId, emailSnapshot (google 은 emailSnapshot 을 쓰지 않음, RPL-557 부록 L) | 없음 |
| 외부 계정 역참조 | `ACCT#<accountId>` | `EXT#<provider>#<subject>` | linkedAt | 없음 |
| 이메일 인증 | `ACCT#<accountId>` | `EMAILVER#<id>` | codeHash, expiresAt, consumedAt, attempts | expiresAt+1일(정리용) |
| 제품 자격 이력 | `ACCT#<accountId>` | `ENT#<product>` | state, grantedAt, revokedAt, source | 없음 |
| refresh family | `ACCT#<accountId>` | `RFAM#<familyId>` | clientId, familyCreatedAt, absoluteExpiresAt, revokedAt, 발급 경로 구분값(필드명 UNKNOWN) | absolute+계약 O-2(10초)+여유 |
| refresh token | `RT#<sha256>` | `TOKEN` | familyId, accountId, issuedAt, idleExpiresAt(구 expiresAt), consumedAt, 발급 경로 구분값(필드명 UNKNOWN) | absolute+계약 O-2(10초)+여유 |
| signup | `SIGNUP#<applicationId>` | `APP` | state, generation, ticketHash, ownerHmac, accountId | 정책 결정 대기 |
| 회수 미완료 표식(RPL-446, 작성자 제안) | `REVOKE_PENDING#<accountId>` | `REVOKE` | createdAt, resolvedAt (Delete 없음). 미완료 = resolvedAt 없음. 자동 부여 ConditionCheck `attribute_not_exists(pk) OR attribute_exists(resolvedAt)` | 없음 |
| Google 로그인 시작 상태, 1회용(RPL-557, 부록 L.5) | `OAUTHSTATE#<sha256(state)>` | `STATE` | nonce, codeVerifier(소비 시 삭제), cookieHash, entryValue, createdAt, expiresAt, consumedAt | createdAt+300(정리용) |
| 감사 | `ACCT#<accountId>` | `AUDIT#<isoTime>#<id>` | actor, action, reason, requestId | 보존 정책 결정 후 |

GSI: 초기 **없음**. 모든 Identity 접근 패턴은 기본 키로 해결된다(아래 표). 운영자 조회(이메일로 계정 찾기)는 `EMAIL#` 잠금 항목으로 해결한다. GSI 조회 결과로 유일성을 판정하지 않는다(GSI는 최종 일관).

### 4.3 `dev-platform-account-status` (정본 승격, 키 `accountId` 유지)

속성: `accountStatus`, `version`, `revokedAfter`, `mcpRevokedAfter`, `devAiAccess`, `updatedAt` (기존 `DynamoAccountStatusMirrorAdapter`와 동일). 의미만 바뀐다: "Aurora의 사본" → "상태·자격·마커의 정본". `version`은 "Aurora 버전과 같은 값"(계약 §17.2.a) → "이 항목 자체의 단조 증가 버전". TTL 없음(기존 유지).

> 데이터 계약 Delta(RPL-565, 제안·미병합): 이전 산출물에는 시각 보조 속성 `<속성>Micros`가 추가된다. 4.2의 `PROFILE`·`EXT#…/OWNER`·`ACCT#…/EXT#…` 항목과 이 표의 `updatedAt`이 대상이다. 상세는 §7.2.1.

`product_entitlement`가 여러 제품으로 늘면 `devAiAccess` 외 속성(`entitlements` Map)을 추가한다. 지금은 Dev AI 하나라 기존 속성 유지(OAuth·MCP 코드 무변경).

### 4.4 API별 접근 패턴과 원자성

| 기능 | 읽기 | 쓰기 (원자 단위) | 일관성 |
|---|---|---|---|
| 가입 | `EMAIL#`·`LOGIN#` 존재 확인은 하지 않는다(조건부 쓰기로 대체) | TransactWriteItems: `EMAIL#` Put(조건: `attribute_not_exists(pk) OR (attribute_not_exists(verifiedAt) AND pendingExpiresAt < :now)`, 인증 전 잠금은 `pendingExpiresAt` 보유) + `LOGIN#` Put(attribute_not_exists) + `PROFILE` Put + `CRED#PASSWORD` Put + account-status Put(INACTIVE, version=1, attribute_not_exists) + 감사 Put. shared signup 경로는 `SIGNUP#<applicationId>` 조건부 Update를 같은 트랜잭션에 넣는다(멱등) | 트랜잭션 |
| 이메일 인증 완료 | `EMAILVER#` Get | (1) Transact: EMAILVER consumedAt 설정(조건: 미소비·미만료·시도 한도) + `EMAIL#` verifiedAt 설정·pendingExpiresAt 제거(조건 accountId 일치) + account-status INACTIVE→ACTIVE, version+1(조건 version=:v). **devAiAccess는 쓰지 않는다**(계약 §3.10 조건 f 유지). (2) Open Beta 조건 충족 시 별도 TransactWriteItems로 자격 부여(아래 "자격 부여") | ConsistentRead |
| 로그인 | `LOGIN#`→accountId, `CRED#PASSWORD`, account-status | refresh family·token Put(Transact, 조건: account-status ACTIVE ConditionCheck) | ConsistentRead |
| 토큰 갱신 | `RT#<hash>` Get | Transact: 이전 RT consumedAt(조건 미소비) + 새 RT Put + family 미폐기 ConditionCheck + account-status ACTIVE·revokedAfter 조건. Dev AI refresh 는 발급 조건 전체(ACTIVE, GRANTED, `REVOKE_PENDING#` 없음 ConditionCheck)와 family 생성 시각 대 `mcpRevokedAfter`·`revokedAfter` 비교를 다시 판정(RPL-446, 계약 §3.10 보충). refresh 발급 경로 구분값이 family 와 다르면 거부한다 | ConsistentRead |
| 재사용 탐지 | 위 조건 실패 원인 재조회 | family revokedAt 설정 + 감사 | — |
| 상태·자격 조회 | account-status Get | — | ConsistentRead |
| 차단·정지·탈퇴 | — | 단일 UpdateItem: accountStatus, version+1, revokedAfter=now+계약 O-2(10초), mcpRevokedAfter=now+계약 O-2 (조건 version=:v, 마커 단조) + 감사(Transact) | 조건부 |
| [2026-12-18 Owner 결정으로 대체(DEC-176): 자동 부여 폐기] 자격 부여(자동) | — | TransactWriteItems: account-status UpdateItem devAiAccess=GRANTED, version+1 + identity `REVOKE_PENDING#<accountId>` ConditionCheck(`attribute_not_exists(pk) OR attribute_exists(resolvedAt)`). 조건: `version=:v AND accountStatus=ACTIVE AND attribute_not_exists(devAiAccess)`. **한 번이라도 REVOKED였던 계정은 자동 부여로 되살리지 않는다**(재부여는 운영자 Use Case만) | 조건부 |
| [2026-12-18 Owner 결정으로 대체(DEC-176): 폐기] 자격 자동 복구 재시도 | — | 자동 부여와 같은 TransactWriteItems 재사용(account-status UpdateItem + REVOKE_PENDING# ConditionCheck). 대상은 Dev AI 가입·인증 Transact 가 남긴 부여 대기 표식 계정으로 한정하고 Open Beta 판정 전체를 다시 한다. 표식 없음·판정 불가는 미부여. 요청당 1회, 이미 GRANTED 면 쓰지 않고 성공. 운영자 부여는 예외 복구. 채택 시 계약 (b)와 DEC-154 지시 개정 필요 | 트랜잭션 |
| 자격 회수 | — | UpdateItem devAiAccess=REVOKED, version+1, mcpRevokedAfter 단조 증가. 조건 `version=:v`(충돌 시 재조회 후 재시도, 회수는 포기하지 않음) | 조건부 |
| 로그아웃 | — | 계약 §9 순서 유지: revokedAfter 마커 갱신(MUST) → refresh family revokedAt(조건부) → 제품 access token blacklist 기록(Gateway 경로, §6.1). 셋 다 성공해야 성공 | 조건부 |
| 외부 계정 연결 | `EXT#` Get | Transact: `EXT#...OWNER` Put(attribute_not_exists) + 역참조 Put + 계정 존재 ConditionCheck | 트랜잭션 |
| OAuth 로그인 bridge | — | handoff Put(attribute_not_exists, 기존 스키마) | 조건부 |
| OAuth 동의 기록 | Consent·ClientEpoch | OAuth Lambda가 수행(Identity는 쓰지 않음, §6.3). 기존 `consent-store`/`handoff-step2`와 **동일 조건식** | 트랜잭션 |

TTL: 정리 전용. 만료·회수 판정은 항상 `expiresAt`·마커 시각 비교로 한다(계약 §4 유지). DynamoDB TTL 삭제 지연(최대 수일)을 판정에 쓰지 않는다.

데이터 모델 버전: 각 항목에 `schemaVersion`(N) 속성. Adapter는 알 수 없는 상위 버전을 만나면 fail-closed.

IAM 경계(초안):

| 주체 | identity 테이블 | account-status | handoff | oauth-state |
|---|---|---|---|---|
| Identity Lambda | Get/Put/Update/ConditionCheck (Delete 없음) | Get/Put/Update/ConditionCheck | Put | **없음**(Consent·ClientEpoch·AuthTx 쓰기는 OAuth Lambda 단일 주체, §6.3) |
| OAuth Lambda | 없음 | Get/ConditionCheck (기존) | Update (기존) | 기존 |
| MCP Lambda | 없음 | Get (기존) | 없음 | AccessToken#·Grant# Get (기존) |
| 운영자 도구(RPL-537 후속) | Identity Lambda Use Case 호출만, DynamoDB 직접 쓰기 권한 없음 | 없음 | 없음 | 없음 |

## 5. Domain · Repository · Adapter 개발 구조

기존 구조를 그대로 쓴다(`platform-core/identity`).

```text
core/                 도메인 규칙 (AccountStatus, AccountStatusRules, Product …)   ← 그대로
application/          Use Case 서비스 (AuthServiceImpl, SharedSignupService …)    ← 트랜잭션 경계만 조정
application/port/     Port (TokenSessionPort, CredentialPort, AccountStatusPort …) ← 일부 통합·개명
adapter/persistence/  JPA Adapter (현행 보존, platform.identity.persistence.enabled)
adapter/dynamodb/     DynamoDB Adapter (신규; 기존 Mirror·Handoff Adapter 승격)
adapter/lambda/       Lambda 진입점 (RPL-536 PlatformCoreLambdaHandler 재사용)
```

규칙:

1. **Port는 Use Case 단위로 표현한다.** 예: `AccountRegistrationPort.register(newAccount, credential, emailClaim)`은 "이메일·로그인 ID 유일성과 계정 생성이 함께 성공하거나 함께 실패"를 계약으로 가진다. 범용 CRUD Port를 만들지 않는다.
2. **트랜잭션 의미 차이는 Port 계약에 적는다.** JPA는 `@Transactional` + 비관적 잠금(`PESSIMISTIC_WRITE`), DynamoDB는 조건부 쓰기·`TransactWriteItems`·version 조건. Application 계층은 "원자 단위 = Port 메서드 1회 호출"로만 의존한다. 현재 `TokenSessionJpaAdapter:47-67`의 "계정 행 잠금 후 상태 재확인"은 DynamoDB에서 account-status ConditionCheck로 대체한다.
3. **저장소 선택은 Spring 설정으로 한다.** `platform.identity.store = jpa | dynamodb` (기존 `persistence.enabled`는 jpa 활성 여부로 의미 유지). Lambda 프로필은 `dynamodb`, DataSource·Flyway·Hibernate 자동설정 제외(RPL-536 `lambda-nodb.env`와 동일).
4. **공통 계약 테스트**: Port별 추상 테스트 클래스 1개를 두고 JPA(Testcontainers PostgreSQL)·DynamoDB(DynamoDB Local) 구현이 같은 테스트를 통과한다. 동시 가입·동시 회전 경합 시험 포함. PostgreSQL Adapter가 필요 없어지는 Port는 JPA 쪽 테스트를 유지만 하고 새 기능을 추가하지 않는다.
5. **Mapper는 Adapter 내부**에 둔다(도메인 ↔ AttributeValue). AWS SDK v2 저수준 클라이언트(`DynamoDbClient`)를 기본으로 하고, Enhanced Client는 조건식이 단순한 항목에서만 선택한다.

제외: JPA 호출을 AOP로 가로채 DynamoDB로 변환, 범용 SQL 변환기, 자체 ORM, 영구 Dual-write, 모든 서비스의 PostgreSQL Adapter 의무 구현.

## 6. Identity 보안 불변식 대응표

| # | 불변식 | 기존 위치 | TO-BE 구현 | 변화 |
|---|---|---|---|---|
| S1 | 이메일 유일성·중복 가입 방지 | 없음(V1 primary_email UNIQUE 없음), login_id UNIQUE | `EMAIL#`·`LOGIN#` 잠금 항목 + 조건부 Put, 가입과 동일 트랜잭션. 인증 전 잠금은 `pendingExpiresAt`(예: 24시간) 후 다른 가입이 인수 가능 — 미인증 선점으로 실제 소유자가 영구 차단되지 않게 함. 인수당한 이전 INACTIVE 계정은 이메일 없는 INACTIVE로 남고 정리 대상 | **유일성 신설**(선점 만료 규칙 포함) |
| S2 | 비밀번호 해시 보호 | BCrypt, `password_credentials` | 동일 해시 그대로 이전. 해시는 로그·출력 금지 | 동일 |
| S3 | 가입 원자성(자격 부여는 분리) | V6 shared_signup + Aurora 트랜잭션 | 가입(계정·자격증명·유일성 잠금·상태)은 TransactWriteItems 1회. 자격 부여는 이메일 인증 후 별도 조건부 UpdateItem(§4.4 "자격 부여")이며, 실패하면 미부여 상태로 남고 재시도 또는 운영자 부여로만 회복 | 동일 의미(가입). 자격은 계약 §3.10 조건 f대로 독립 |
| S4 | 정지·탈퇴·회수 우선권 | §3.3·§3.5(2-저장소 순서) | 단일 항목 조건부 UpdateItem. 모든 허용 경로가 같은 항목을 ConsistentRead | **단순화**(순서 규칙 소멸) |
| S5 | ACTIVE·GRANTED만 허용, 행 없음·미지값·조회 실패는 거부/503 | §3.3·§3.8, account-policy.mjs | 동일 | 동일 |
| S6 | 마커 단조 증가, `iat ≤ marker` 거부 | §3.5·§8 | 동일(조건식 `marker < :new`) | 동일 |
| S7 | JWT 발급·검증·만료 | HMAC, 공유 비밀(Core↔Gateway) | 1단계: 같은 HMAC 계약 유지(제품 호환). 2단계: ES256 + JWKS(identity-token-contract §9) 별도 결정 | 동일 → 후속 |
| S8 | Refresh 회전·재사용 방지 | Aurora 1행 평문 rotate | 해시 저장 + family + 조건부 회전 + 재사용 시 family 폐기(계약 §4, DEC-105 grace 없음) | **강화** |
| S9 | OAuth 동의 세대 결합 | consent-store·#497·1d8c803 | Consent 쓰기 주체는 OAuth Lambda(Node) 단일이다(§6.3). Identity는 handoff만 쓴다. 기존 Node 조건식(consent-store·handoff-step2)을 그대로 재사용하고 계약 테스트로 고정한다 | 동일 |
| S10 | 연결 해제·회수 | disconnect·revoke 사슬(§10.2.d) | 변경 없음(OAuth Lambda) | 동일 |
| S11 | 동시성·멱등성·실패 복구 | 비관적 잠금, reconciler | 조건부 쓰기 + 멱등 처리(일반 가입 재시도는 `EMAIL#`·`LOGIN#` 조건 실패로 중복 생성 불가, shared signup은 `SIGNUP#` 항목). TransactionConflict는 O472-M01 규칙(재조회 3회 40ms → 503) | 동일 의미 |
| S12 | 기존 계정 ID·제품 인증 계약 | `sub = accountId(UUID)` | UUID 그대로 이전 | 동일 |
| S13 | Lambda가 제품 HMAC·Gateway 비밀 미보유(§10.4) | OAuth Lambda | **OAuth·MCP Lambda에만 유지.** Identity Lambda는 제품 토큰 발급자라 HMAC 키를 가진다. 함수 분리로 경계 유지 | **개정 필요** |

### 6.1 Upstash 사용 경계

| 용도 | 현재 | TO-BE | 장애 시 |
|---|---|---|---|
| 로그인·가입·인증코드 rate limit | Gateway Redis(fail-closed) | Upstash | **fail-closed**(가입·로그인 거부 503). 남용 방지가 우선 |
| 제품 access token blacklist | Gateway가 Redis `blacklist:<token>`만 조회(`JwtGlobalFilter`·`RedisBlacklistService`) | **유지.** Identity Lambda가 로그아웃·차단 시 Gateway와 같은 Redis에 기록. Gateway가 마커를 읽도록 바꾸는 안은 Finance·Carelog Gateway 변경이라 이번 범위 밖(후속 계약 개정 후보) | 기록 실패 시 로그아웃 실패 응답(계약 §9 유지). 조회 쪽 동작은 현행 Gateway 정책 유지 |
| Dev AI 경로 토큰 검증 | — | MCP: MCP Lambda가 opaque 토큰을 oauth-state·account-status(`mcpRevokedAfter`)로 검증(현행). Dev AI 웹 API: Identity Lambda가 직접 검증하며 `revokedAfter` 마커를 ConsistentRead로 확인(blacklist 불필요) | 마커 조회 실패 503 |
| Kakao OAuth state 1회 사용 | Redis getAndDelete | DynamoDB 조건부 삭제(정본) | — |
| Dev AI consent confirm token | Redis getAndDelete | DynamoDB 조건부 소비 | — |
| 단기 캐시 | 없음 | 도입하지 않음(상태·마커 캐시 금지 `no-store` 유지) | — |

Upstash를 인증 정본으로 쓰지 않는다. **주의: 저장소 어디에도 "기존 Upstash"의 Terraform·Secret·환경 변수가 없다**(DEC-096 결정 기록만 존재). 위치 확인이 필요하다(§14 D-5).

### 6.2 SnapStart 고유 위험과 대응

| 위험 | 대응 | 검증(Slice 1) |
|---|---|---|
| init 시 읽은 Secret(HMAC 키·Upstash 비밀번호)이 스냅샷에 남음 | 스냅샷 암호화는 AWS 관리. 키 회전 반영을 위해 `afterRestore` 훅(CRaC `Resource`)에서 재조회 또는 요청 시 지연 로딩 + 짧은 캐시 | 회전 후 복원 인스턴스가 새 키 사용 |
| SDK 자격증명 만료 | SnapStart 환경의 자격 증명 공급 방식은 미확인(UNKNOWN, AWS 문서 확인 필요). 복원 후 첫 호출 성공과 장시간 유휴 후 갱신을 Slice 1에서 확인 | 복원 직후·유휴 후 DynamoDB 호출 |
| 네트워크 연결 재사용 | HTTP 클라이언트 커넥션 풀을 `afterRestore`에서 재생성(Upstash 포함) | 복원 후 첫 요청 성공 |
| SecureRandom 고유성 | `SecureRandom`을 스냅샷 전에 시드하지 않는다(요청 시 생성 또는 `afterRestore` 재생성). UUID·refresh 토큰·jti 생성 경로 점검 | 복원 인스턴스 N개 동시 기동 → 토큰 충돌 0 |
| 복원 환경 간 상태 공유 | 정적 가변 상태 금지(캐시·카운터). 인메모리 rate limit 사용 금지 | 코드 점검 + 시험 |

### 6.3 동의(Consent) 쓰기 주체 단일화

현재 Consent 쓰기 로직이 Node 두 곳(`consent-store.record`, `handoff-step2`)에 있고 운영 호출자는 없다. Java Identity Lambda가 세 번째 구현을 만들면 조건식이 갈라질 위험이 크다.

**추천: Consent·ClientEpoch·AuthTx 쓰기는 OAuth Lambda(Node)가 계속 소유한다.** Identity Lambda는 로그인 성공 후 handoff 행(`purpose=login_bridge`, `consentedAt` 포함)만 쓴다. OAuth Lambda가 handoff 소비 트랜잭션(#497 `handoff-step2` + 1d8c803 f1·f2·f3·S6)으로 Consent를 기록한다. 이유: 기존 검수된 조건식과 시험(1d8c803 커밋 메시지 기준 1,052건 중 1,045 통과·5 실패, 직접 실행 NOT_RUN)을 재사용하고 구현 주체가 하나로 유지된다. 버리는 것: 동의 화면 로직이 Identity 쪽으로 모이는 단순성. `consentStore.record`(Identity 쓰기 전제)는 사용하지 않는다.

## 7. RDB ↔ DynamoDB Schema Mapping 및 Migration 전략

### 7.1 책임 분리

- Persistence Adapter: 운영 요청 읽기·쓰기.
- Migration Converter: 일회성 CLI(같은 모듈의 Mapper 재사용). `Export → Transform → Validate → Import → Reconcile → Cutover`.

### 7.2 Schema Mapping

| PostgreSQL (identity.*) | DynamoDB | 보존 의미 |
|---|---|---|
| platform_accounts.id, status, version, dev_ai_access | account-status `accountId`, `accountStatus`, `version`, `devAiAccess` | ID·상태·자격 그대로. version은 max(Aurora, 사본)+1로 시작 |
| platform_accounts.primary_email, created_at | identity `ACCT#/PROFILE` + `EMAIL#` 잠금 | 이메일 정규화 충돌 시 Validate 단계에서 중단(자동 병합 금지) |
| password_credentials | `ACCT#/CRED#PASSWORD` + `LOGIN#` 잠금 | 해시·revision 그대로 |
| external_identities | `EXT#…/OWNER` + 역참조 | (provider, subject) 유일 |
| refresh_token | **이전하지 않음** | 평문 단일 세션 → 폐기. 전환 시 재로그인 1회 |
| shared_signup | `SIGNUP#` | 진행 중(IN_PROGRESS) 항목 존재 시 Cutover 연기 |
| product_clients | 설정 파일 또는 `CLIENT#` 항목 | 참조 데이터 |
| carelog_registration_operation | 이전하지 않음(Carelog 등록 경로 유지 시 JPA 유지) | — |

역전환(DynamoDB → PostgreSQL): 같은 Mapper의 역방향. refresh family는 PostgreSQL 쪽에 대응 테이블이 없으므로 폐기(재로그인). 왕복 테스트를 계약 테스트에 포함한다.

**왕복 충실도 정정 (RPL-565).** 이 절의 초안은 "손실 없이 왕복"이라 썼지만 정방향 변환은 시각을 초 단위로 내리고 이메일을 정규화한다. 그래서 "손실 없음" 대신 필드를 분류하고, 분류마다 왕복 합격 기준을 따로 둔다.

원칙: (a) AI가 임의로 데이터 손실을 허용하지 않는다. 손실은 **기존 승인 계약이 그 정규화를 이미 정한 경우에만** (2)로 분류한다. (b) 근거가 없으면 기본값은 "원본 보존(결정 전까지 손실 불허)"이고, 현재 코드가 손실을 내면 허용 목록이 아니라 **결함 후보**로 둔다. (c) 왕복 시험(현재 39건)이 통과해도 가역성을 확정하지 않는다. 시험은 코드가 아래 기준을 지키는지만 확인하며, 기준 자체가 승인되었는지는 시험이 알려주지 않는다.

근거 기준 코드: platform-services `feat/RPL-565-identity-reverse-converter` @ `043009b22c9c5c1045159b0362feba6f3c454c8e`(이하 "코드", 경로는 `platform-core/identity/src/main/` 아래), V-01 매핑 명세 = harness-foundation-docs PR #127 `docs/RPL-559-v01-mapping-spec` @ `7a2010f8746ef62616801af00baefa78116e4ebb`(**미병합 = 승인 아님**), 인증 계약 = `docs/contracts/backend-service-foundation/platform-v2-auth-contract.md` @ origin/dev `4e02e16b906b432ad9c9a69769069104d87d603b`.

| 필드 | 최종 분류 | 왕복 합격 기준 | 근거(파일:줄) | 현재 코드 상태 |
|---|---|---|---|---|
| `accounts.id`, `status`, `version`, `dev_ai_access` | (1) 원본 보존 | 값 완전 일치 | 코드 `IdentityItemConverter.java:188-195`(그대로 기록) | 손실 없음 |
| `password_credentials.password_hash`, `credential_revision`, `external_identities.provider`(`google`만), `provider_subject` | (1) 원본 보존 | 값 완전 일치 | 코드 `IdentityItemConverter.java:184-186`·`:203-209` | 손실 없음 |
| `login_id` (대소문자 포함) | (1) 원본 보존. 기존 계정에 소문자화를 적용하는 것은 **결정 전까지 불허** | 값 완전 일치(대소문자 구분) | PostgreSQL은 `varchar(255) UNIQUE`, 대소문자 구분(`V1__identity_schema.sql:16`·`:21`). 런타임 Dynamo 로그인은 입력을 그대로 `LOGIN#`로 완전 일치 조회(`DynamoCredentialAdapter.java:105`). 신규 Dev AI 로그인 ID의 `[a-z0-9._-]` 4~32자는 DEC-166(`decision-log.md:6661`)·인증 계약 `:3093-3100`이 정했지만 **신규 가입 대상**이다. 소문자 저장 행은 작성자 제안이고, 기존 계정에 적용할지는 `[제안·미결]`(계약 `:3109`) | 코드는 원문 그대로 통과(`IdentityItemConverter.java:184`)라 근거와 일치. 단 대소문자만 다른 login_id 쌍이 Aurora에 있는지 미확인(V-01 #127 UNK-B). 이관 전 읽기 전용 충돌 점검이 필요하다 |
| `primary_email` | (2) 승인된 정규화(trim + NFC + 소문자). 원래 표기는 복원되지 않는다 | 정규화된 값끼리 일치 | 런타임이 이미 정규화 값을 `PROFILE.primaryEmail`로 저장하고 잠금 키도 같은 규칙(`DynamoAccountRegistrationAdapter.java:105`·`:147-149`, Google 가입은 `DynamoGoogleAccountAdapter.java:112`). 인증 계약 `:3107`은 이메일 정규화를 기존 설계 규칙이 정한다고 쓴다. V-01 #127 §4.1·O-15는 같은 규칙을 이전 기준으로 추천(**승인 대기**) | 코드는 같은 정규화(`IdentityItemConverter.java:173`). 정규화 규칙 자체는 기존 런타임과 일치하므로 새 손실이 아니다. 단 Aurora의 원래 표기를 화면·메일에 쓰는 경로가 있는지는 미확인 |
| `created_at`, `updated_at` (계정) — **시간 정밀도** | 승인 대기 — **허용 아님**. 기본값은 원본 보존 | 원천이 `timestamp(6)`(마이크로초)이므로 마이크로초까지 일치해야 한다. 초 단위 내림 일치는 V-01 #127 병합(승인) 전까지 합격 기준이 아니다 | 원천 `timestamp(6) with time zone`(`V1__identity_schema.sql:8-9`). 대상 저장 단위가 계약으로 정해진 적이 없다: 런타임은 신규 항목을 epoch **초** 숫자로(`DynamoAccountRegistrationAdapter.java:84`·`:106`), `DynamoAccountProfileMapper`는 ISO 문자열로(`:61`) 써서 둘이 다르다(V-01 O-14 미결) | **결함 후보(사실)**: 코드는 마이크로초를 버린다(`IdentityItemConverter.java:112`·`:174`·`:191`). 신규 항목이 초 단위라는 사실은 "이관 데이터의 마이크로초 손실 승인"이 아니다. 해소안: platform-services `fix/RPL-565-preserve-timestamp-precision` @ `47d19daf71c00fe8d48eeebd9758683741cc10cc`(미병합, base epic `4f5da80a`)가 보조 속성으로 마이크로초를 보존한다(§7.2.1). 병합 전까지 이 행은 결함 후보 그대로다. 실제 손실 단위는 밀리초가 아니라 초였다 |
| `external_identities.created_at` → `EXT…/OWNER.createdAt`, 역참조 `linkedAt` | **제품·데이터 결정 필요**. 기본값은 원본 보존 | 결정 전까지 마이크로초까지 일치 | PostgreSQL에는 `linked_at`이 없다(`V1__identity_schema.sql:39`). 런타임 `linkedAt`은 연결 시각 epoch 초(`DynamoGoogleAccountAdapter.java:118`). 코드의 "created_at을 linkedAt으로 쓴다"는 매핑은 V-01 #127 §1.2의 추천이며 Owner 결정 전(`IdentityItemConverter.java:207-209` 주석) | **결함 후보**: (a) 마이크로초 손실(위와 동일), (b) 한 값을 `createdAt`과 `linkedAt` 두 속성으로 복제해 의미 구분이 근거 없이 정해짐 |
| `password_credentials.created_at/updated_at`, `external_identities.updated_at`, `email_snapshot` | 근거 문서 없음 → 원본 보존이 기본값. **제품·데이터 결정 필요** | 결정 전까지 보존 필요 | 원천 열(`V1__identity_schema.sql:18-19`, `:38`, `:40`). 정방향 변환 항목에 대응 속성이 없다(`IdentityItemConverter.java:181-209`). 이 열들을 버려도 된다는 기존 계약은 이 문서와 V-01 #127 초안에서 찾지 못했다(미확인) | **결함 후보**: 정방향에서 버려지고 역방향이 복원하지 못한다 |
| `refresh_token`, `carelog_registration_operation` | 왕복 대상 아님(폐기·미이전) | 해당 없음 | 이 문서 §7.2 표(재로그인 1회) | 의도된 비이전 |

위 표에 없는 항목(휘발 항목, 제품 설정, 공유 가입 상태 등)은 왕복 범위를 정하기 전까지 합격 기준이 없다. (2)·시각 항목이 "승인 대기"인 동안은 왕복 시험이 통과해도 "가역"이라 보고하지 않고 "(1) 보존 + (2) 기존 계약이 정한 정규화 + 미승인 손실(결함 후보 목록)"으로 보고한다.

**후속(RPL-565 범위 밖, 제안):** 결함 후보 3건(시간 정밀도, 외부 계정 시각 의미, 버려지는 열)은 (i) 대상 저장 속성을 추가해 원본을 보존하거나, (ii) Owner가 V-01 #127의 손실 목록을 승인하는 것 중 하나로 닫는다. 이 문서는 어느 쪽도 정하지 않는다.

#### 7.2.1 데이터 계약 Delta: 시각 마이크로초 보조 속성 (RPL-565, 제안·미병합)

상태: platform-services `fix/RPL-565-preserve-timestamp-precision` @ `47d19daf71c00fe8d48eeebd9758683741cc10cc`(base epic `4f5da80a`)의 변경이다. 이 브랜치가 병합되기 전에는 아래 "이후" 모양이 계약이 아니라 제안이다.

| 항목 | 이전 | 이후 (추가분만) |
|---|---|---|
| `ACCT#<id>` / `PROFILE` | `createdAt`(Number, epoch 초) | + `createdAtMicros`(Number, epoch 마이크로초) |
| account-status `<id>` | `updatedAt`(Number, epoch 초) | + `updatedAtMicros`(Number, epoch 마이크로초) |
| `EXT#<provider>#<subject>` / `OWNER` | `createdAt`(Number, 초) | + `createdAtMicros` |
| `ACCT#<id>` / `EXT#<provider>#<subject>` (역참조) | `linkedAt`(Number, 초) | + `linkedAtMicros` |

- 규칙: 초 속성은 그대로 두고 `floor(Micros / 10^6)`과 같아야 한다. 보조 속성은 PostgreSQL `timestamp(6)` 원천 값을 그대로 담는다.
- 쓰기 주체: 일회성 Migration Converter(`IdentityItemConverter`)만 쓴다. 런타임 쓰기 경로(`DynamoAccountRegistrationAdapter`, `DynamoGoogleAccountAdapter`, `DynamoAccountStatus*Adapter`)는 이 브랜치에서 바뀌지 않으며 초만 쓴다.
- 읽기 주체: (a) 역변환기(`IdentityReverseItemConverter`)는 `Micros`가 있으면 그 값을 쓰되 초 속성의 floor와 다르면 `TIME_MISMATCH`, 없으면 초 × 10^6으로 읽는다(구 형식 호환). (b) 검증기(`IdentityMigrationVerifier`)는 초 속성과 `Micros`가 모두 원천과 맞아야 하며 `Micros` 누락은 `MISSING_VALUE`다. (c) 런타임 판독기(`DynamoAccountProfileMapper` 등)는 초 속성만 읽고 `Micros`를 모른다.
- 수명 규칙(RPL-565 검수 지적 반영): 보조 속성을 **쓰는** 주체는 Migration Converter뿐이다. 런타임이 초 속성(`updatedAt` 등)을 갱신할 때는 같은 `UpdateItem`에서 해당 `<속성>Micros`를 `REMOVE`한다. 초 속성만 바뀌고 `Micros`가 남으면 낡은 값이 되기 때문이다. 이 런타임 변경은 platform-services #120(`fix/RPL-565-preserve-timestamp-precision`, HEAD `bf18489`)으로 `epic/RPL-559-identity-dynamodb`에 병합됐다(병합 SHA `2b5e4a6`, 2026-12-21). dev 반영은 epic → dev 병합 후다.
- 우선순위(읽기, fail-closed): (1) `Micros`가 있고 `floor(Micros / 10^6)`이 초 속성과 같으면 `Micros`를 쓴다. (2) 있지만 다르면 `TIME_MISMATCH`로 보고 값을 신뢰하지 않는다(복원하지 않음). (3) 없으면 초 × 10^6(구 형식)으로 읽는다.
- 효과: 위 4개 시각 필드의 마이크로초 손실(§7.2 표의 결함 후보 1)이 이 브랜치 병합 후 해소된다. 외부 계정 한 값이 `createdAt`과 `linkedAt`으로 복제되는 문제(결함 후보 2)와 버려지는 열(결함 후보 3)은 해소되지 않으며 "제품·데이터 결정 필요"로 유지한다.

#### 7.2.2 호환성 검토 (RPL-565)

| 항목 | 영향 |
|---|---|
| 구 형식 항목 읽기 | 역변환기는 `Micros`가 없으면 초 × 10^6으로 읽어 동작은 하지만, 원래 마이크로초는 복원되지 않는다. "구 형식 읽힘"은 "마이크로초 보존됨"이 아니다 |
| 런타임이 쓰는 신규 항목 | 런타임은 계속 초만 쓴다. 따라서 Migration 산출물(마이크로초 보존)과 런타임 신규 항목(초 단위)의 정밀도가 다르다. 역방향(Aurora 복원)에서는 런타임 신규 항목이 초 × 10^6으로 복원되며, 원천에 없던 정밀도를 만들지는 않는다 |
| 기존 DEV 데이터 재검증 | 이 브랜치 이전에 만든 이관 산출물이나 DEV 항목을 새 검증기로 재검증하면 `Micros` 누락이 `MISSING_VALUE`로 나온다. 데이터 오류가 아니라 구 형식이므로, 재검증 전에 재변환하거나 아래 결정 2를 정해야 한다 |
| Aurora 역방향 왕복 | 이관 산출물은 마이크로초까지 왕복한다(시험 통과만으로 가역성을 선언하지 않는다는 원칙은 유지). 구 형식·런타임 신규 항목은 초 단위까지만 왕복한다 |
| 런타임 갱신 후 낡은 `Micros` | 런타임이 초 속성만 갱신하고 `Micros`를 남기면 초와 `Micros`가 어긋난다. 위 수명 규칙의 `REMOVE`(같은 `UpdateItem`)로 새로 생기지 않게 하고, 그래도 어긋난 항목은 읽기 우선순위 (2)에서 `TIME_MISMATCH`로 걸러진다. 이 규칙은 #120 병합으로 epic 브랜치에서 닫혔고, dev·DEV 런타임에는 epic → dev 병합과 배포 후 반영된다 |
| 롤백 | 보조 속성을 무시하면 기존 동작과 같다(런타임 판독기는 `Micros`를 읽지 않고 초 속성은 유지). 보조 속성이 붙은 항목을 되돌릴 때 삭제는 필수가 아니다 |
| 추가 비용 | 항목당 Number 속성 1개(최대 4개 항목 유형). 읽기 경로 변경 없음 |

#### 7.2.3 결정 필요 (결정하지 않음, 권고만)

1. 런타임 쓰기 경로에도 `Micros`를 쓸 것인가. 권고: 쓰지 않는다(단 초 속성 갱신 시 `Micros`의 `REMOVE`는 쓰기 여부와 무관하게 **필수**이며 선택 사항이 아니다). 런타임은 원천 정밀도가 없는 신규 데이터라 초 단위가 계약이고, 쓰면 읽기·쓰기 경로 4곳과 시험을 바꿔야 한다. 마이크로초가 정렬·감사에 필요하다는 근거가 나오면 그때 별도 결정한다.
2. 검증기의 구 형식 `MISSING_VALUE`를 경고로 낮출 것인가. 권고: 낮추지 않는다. 이관 산출물에서 `Micros` 누락은 손실 신호이므로 실패를 유지하고, 구 형식 항목은 재변환으로 닫는다. 경고로 낮추려면 "구 형식 허용 구간"을 명시적 옵션으로 두고 기본값은 실패로 한다.
3. `createdAt`/`linkedAt` 중복 매핑과 버려지는 열의 처리는 §7.2 표의 "제품·데이터 결정 필요"를 그대로 유지한다.

### 7.3 실행 조건

- **먼저 이전 대상 데이터 존재 여부를 확인한다.** DEV `identity` 스키마 행 수, PROD Identity 존재 여부 모두 UNKNOWN(DB 접근 경로 없음, RPL-548 확인 SQL과 같은 방식). 신규 Dev AI 사용자가 없으면 Migration 실행 없이 빈 테이블로 시작한다.
- 민감정보(이메일·해시)는 Export 파일을 로컬 암호화 저장, 로그·공개 저장소 출력 금지, 건수·해시 체크섬만 보고.
- Reconcile: 건수, 계정별 필드 해시 비교, 유일성 잠금 수 = 계정 수.
- Cutover는 Owner Gate. 쓰기 중지 창(짧은 점검 시간) 방식. 영구 Dual-write 없음.

## 8. 기존 코드 재사용·교체·제거 범위

| 대상 | 분류 | 내용 |
|---|---|---|
| `application/`·`core/`·`application/port/` | REUSE | 그대로. Port 일부를 Use Case 단위로 통합 |
| `DynamoAccountStatusMirrorAdapter`·`DynamoIdentityHandoffAdapter` | ADAPT | 정본 Adapter로 승격(Mirror 의미 제거) |
| JPA Adapter·Entity·Flyway V1~V6 | REUSE(보존) | 파일 수정·삭제 없음. jpa 프로필로만 동작 |
| `AccountStatusReconciler`·`ReconciliationRunner`·`JdbcIdentitySnapshotReconciler` | OBSOLETE_CANDIDATE | 단일 정본이면 대상 소멸. 폐기는 Cutover 후 별도 승인 |
| `RedisTokenBlacklistAdapter`·`RedisOAuthStateStore`·`RedisConsentConfirmTokenAdapter` | ADAPT | §6.1 표대로 DynamoDB/마커로 대체 |
| `JwtTokenProvider`(HMAC) | REUSE | 1단계 유지 |
| `PlatformCoreLambdaHandler`·`lambdaZip`·`lambda-nodb.env`·`measure.py` (RPL-536) | REUSE | Identity Lambda 진입점·측정 |
| OAuth Lambda·MCP Lambda (oh-my-ai server/) | REUSE | 테이블 스키마 유지 조건 |
| Gateway(SCG) | REUSE | Finance·Carelog 경로 유지. Dev AI 경로는 API GW → Identity Lambda 직결 |
| Core ECS·`core_dynamodb_policy`·readonly-check 태스크·`DB_APPLIED_SHA_CORE` 게이트 | OBSOLETE_CANDIDATE | Cutover 후 Identity 외 기능 부재 확인 뒤 제거 계획 |

## 9. 기존 PR · Jira 처리 방향

PR(저장소 명시, 2026-12-17 07:4xZ 재조회):

| PR | 상태 | 분류 | 처리 |
|---|---|---|---|
| oh-my-ai #495 (RPL-545) | open draft, HEAD 1733dc8 | CONTINUE | 외부 Delta 검수 결과 미수신(PR 코멘트 없음). MERGE_READY면 기존 규칙(rebase, SHA 고정) |
| oh-my-ai #497 (RPL-447 G3) | open draft, HEAD 75c9a17 | ADAPT/HOLD | §6.3 추천 채택 시 **신규 구조의 필수 구성요소**(handoff-step2). R2(1d8c803, 시험 5건 실패)를 이어 FINISH하는 것이 Critical Path. 실제 제품 인증이라 병합은 Owner 확인 |
| `chore/RPL-447-r2-wip-preserve` 1d8c803 | 보존 | 참고·재개 기점 | 병합 후보 아님 |
| oh-my-ai #492 | 병합됨(88a5964) | COMPLETE | 보존 |
| harness-foundation-docs #117 | 병합됨(5ffaa7c) | COMPLETE | 계약 발효 아님 |
| harness-foundation-docs #116 | open draft, HEAD c8cfe82 | ADAPT | (A) 저장소 무관 G4·G5 → RPL-447 유지. (B) Aurora 전제분 → 본 문서 기반 계약 개정으로 흡수. 로컬 89e910e·미push 브랜치 3개는 Identity 컨테이너에만 존재(유실 위험, §13) |
| platform-infra #102 (RPL-523) | open draft, base main, HEAD 0c9b62e | HOLD → FINISH | 신규 구조에서도 유효. dev 브랜치 Owner Gate 후 base 변경 |
| platform-infra #11~#17·#100 | closed(병합 없음) | 유지 | 재개 안 함. #100 운영자 요구는 RPL-537 DynamoDB 후속 |
| platform-services RPL-536 결과 | 브랜치 `claude/magical-ramanujan-6h9g4t`(dc3d5fb)에만 존재, dev 미병합 | FINISH | 영구 보존 필요(§13 F-1) |

Jira (RPL-422 하위 25건 + 관련). Order 1차 분류를 신규 설계로 확정 제안. **Jira 변경은 Owner 승인 전 미실행.**

| 키 | 제안 분류 | 신규 설계 근거 |
|---|---|---|
| RPL-446 V2 인증 계약 | FINISH(재정의) — **Primary 후보** | 본 설계의 계약 개정(Foundation §16) 완료 조건으로 재정의 |
| RPL-447 계정 상태 최소 모델 | FINISH | #497/1d8c803 + #116(A). handoff-step2는 신규 구조 필수 |
| RPL-448 oidc-provider | CONTINUE | 저장소 무관 |
| RPL-449 Identity Bridge 핸드오프 | SUPERSEDED(부분) | handoff 쓰기 주체가 Identity Lambda로 이동, 스키마 유지 |
| RPL-450 Lambda 보호 범위 | FINISH(확장) | Identity Lambda 포함 |
| RPL-452 제품 토큰 안전 보강 | FINISH(재정의) | refresh family(S8) 기준 |
| RPL-423·427 Redis 부재 로그아웃 | FINISH(재정의) | Gateway blacklist는 유지(§6.1). Upstash 장애 시 로그아웃 실패 처리 기준으로 재정의 |
| RPL-425 D1–D7 기록 | FINISH | DEC-151 개정 기록과 함께 |
| RPL-430 유휴 10분 | CANCEL 후보(Identity), Finance·Carelog 재판정 | Identity는 ECS 무관 |
| RPL-431 Aurora 재개 재시도 | 부분 CANCEL(Identity) | Finance·Carelog 유지 |
| RPL-432 ECS vCPU·JVM | CANCEL 후보(Identity) | |
| RPL-433 설계 독립 검수 | FINISH(재정의) | 본 설계의 독립 검수로 사용 |
| RPL-437 Aurora 재개 접속 | 부분 CANCEL(core) | finance 유지 |
| RPL-464 베타 초대→가입 | SUPERSEDED(Aurora 가입)·HOLD(초대·SES) | Open Beta 자동 자격(§11) |
| RPL-424·451·517·518·535 | CONTINUE | 독립 |
| RPL-426 SES 샌드박스 | HOLD | 이메일 인증이 Critical Path로 들어오면 FINISH로 승격 |
| RPL-519 Dev AI FE, RPL-546 FE G5 | HOLD | API 경로·계약 유지 확인 후 재개 |
| RPL-536 Lambda POC | COMPLETE 후보 | Phase 1·2 충족, Phase 3 일부는 Slice 1로 이관. 결과 문서 보존 후 |
| RPL-537 Grant CLI | FINISH(재설계) | DynamoDB 운영자 Use Case |
| RPL-539 Flyway 계정 분리 | CANCEL 후보 | Identity Flyway 경로 소멸 |
| RPL-545 (#495) | CONTINUE | |
| RPL-547 V0.1 Owner E2E | HOLD | 전환 후 |
| RPL-548 V4~V6 DEV 적용 | CANCEL_PENDING 유지 | 신규 구조에서 불필요 확인(DynamoDB 정본). 파일 보존 |

## 10. Foundation 공식 개정안

정본 변경 단위는 ADR-0025 + DEC-151 + 계약 개정 PR(후속)이다. Owner의 기술 방향 결정(2026-12-17)과 계약 발효를 구분한다: **이 문서 병합 시점에는 계약 조항이 바뀌지 않는다.**

| 대상 | 현재 | 개정안 | 유지할 안전 계약 |
|---|---|---|---|
| DEC-091 (D1) | 전체 서버리스 금지, Spring·SCG·Core·Identity 유지 | **부분 대체**: Identity는 Lambda(Spring 유지). Finance·Carelog·SCG는 유지 | Spring 기술 스택 유지 |
| DEC-093 (D3) | DynamoDB는 V2 상태 저장소, 계정 정본은 기존 Identity 저장소 | **대체**: Identity 계정·인증 정본은 DynamoDB | 정본은 하나. 복제 금지 원칙은 유지 |
| D4 | 독립 DEC 없음 | DEC-151에 "Aurora 가입 경로 폐지, Identity Lambda 가입"으로 명시 | 이메일 소유 검증 |
| DEC-095 (D6) | 공통 인증 서버리스화 제외, Redis 역할 유지 | **대체** | Redis 비정본 원칙 강화 |
| DEC-092·094·097 (D2·D5·D7) | | 유지(D5는 Identity 적용 제외, D7 Snapshot 서명 주체는 §6.2 KMS 개정과 함께 재판정) | |
| DEC-119·121·123·127 | Aurora 행 정본, INACTIVE, keyset 재조정, version 비분리 | DEC-119·123 대체, DEC-121 유지(INACTIVE 의미 유지), DEC-127 재정의(단일 version) | ACTIVE·GRANTED만 허용 |
| ADR-0020 | `shared_services_db.identity`가 canonical namespace | Identity 부분만 partial supersession | 다른 서비스 schema 소유권 유지 |
| ADR-0017 | Identity persistence는 PostgreSQL·Redis | 저장소 부분만 partial supersession | 제품의 Identity 데이터 직접 수정 금지 |
| 계약 §2.1·§3.2~§3.6 | Aurora 정본, 2-저장소 순서, 재조정 | 단일 정본 조건부 쓰기. §3.6 재조정은 Cutover 기간 한정 | S4·S5·S6 |
| 계약 §3.10 I0~I6, T36~T68 | Aurora 잠금·사본 version | 단일 항목 조건부 쓰기로 재작성. T 시험은 의미 보존 매핑표 첨부 | 부여·회수 경합 시 회수 우선 |
| 계약 §3.10 380행 "Aurora 정본 없음 거절" | PITR 복원 원천 부재 | DynamoDB PITR(이미 활성) + 복원 시 마커 재적용 절차로 대체(RPL-535 연계) | 복원 후 삭제 계정 재활성 금지 |
| 계약 §3.11 shared_signup | Aurora 레코드 | `SIGNUP#` 항목, V6 트리거 불변식을 조건식으로 이식 | 상태 역행 금지 |
| 계약 §6.2 KMS, §2.1 권한 분리 | Core 태스크만 kms:Sign | Snapshot 서명 주체 재지정(별도 함수 권장) | 서명·데이터 읽기·메일 권한 한 함수 집중 금지 |
| 계약 §9 로그아웃 | 마커→Aurora 세션→Redis | 마커→refresh family 폐기→Redis blacklist(Upstash) | 전부 성공해야 성공 |
| 계약 §2.1(84행) "모든 Lambda는 Aurora·Redis 접근 금지" | Lambda는 Redis 미접근 | Identity Lambda만 Upstash 접근 허용(rate limit·blacklist 기록). OAuth·MCP Lambda는 유지 | Redis 비정본 |
| 계약 §10.4·§11 | Lambda는 Identity·Aurora 접근 금지 | "OAuth·MCP Lambda는 identity 테이블·제품 HMAC 접근 금지"로 재정의 | S13 |
| 계약 §17.2.a version | Aurora 버전과 같은 값 | 항목 자체 단조 버전 | 단조성 |
| 계약 §3.10 보충 Dev AI 로그인·refresh (RPL-446, 작성자 제안) | 제품 클레임(`organizationId`·`role`·`publicId`) HTTP 조회 후 `MANAGER` 판정 (`AuthServiceImpl.java:58-62`) | Dev AI 로그인·refresh 는 Identity 정본만으로 발급. 클레임은 access(JWT) `sub·jti·iat·exp`. refresh 는 불투명 값이라 클레임이 없다(계약 §4.8). 발급 조건 ACTIVE·GRANTED(Owner 2026-12-17 결정) | 제품 경로·제품 클레임 불변, Finance 참조 키 재사용 금지, Gateway 제품 경로 401 근거 확인. §12.1 "Gateway 검증 통과" 문구와 충돌은 Owner 결정 |

## 11. Dev AI V0.1 Open Beta 자격 정합화

- 원칙: 가입 조건(이메일 소유 검증 완료 + 약관 동의 + 남용 방지 통과)을 충족한 계정은 운영자 승인 없이 `devAiAccess=GRANTED`. [2026-12-18 Owner 결정으로 대체(DEC-176): 가입 조건을 충족해도 GRANTED 를 자동으로 주지 않는다. 이메일·Google 가입 모두 권한은 운영자 부여(RPL-537)로만 준다.]
- [2026-12-18 Owner 결정 대체, DEC-176: 자동 부여 폐기. 권한은 운영자 부여(RPL-537)로만 준다] 부여 시점 추천(원문 이력): 이메일 인증 완료로 ACTIVE 전이한 직후 같은 요청 안에서 별도 TransactWriteItems(account-status UpdateItem + REVOKE_PENDING# ConditionCheck)로 부여(§4.4 "자격 부여"). 계정 전이와 자격 전이는 독립(계약 §3.10 조건 f 유지). 회수된 계정은 자동 부여 대상이 아니다.
- (제안, Owner 결정 대기) 자동 부여가 실패하면 Dev AI 경로 요청당 1회 재시도로 복구한다. 재시도는 부여 대기 표식이 있는 Dev AI 가입 계정에만 하며 Carelog·Finance 가입 계정은 대상이 아니다. 같은 TransactWriteItems 를 재사용하고 운영자 부여는 예외 복구로 남긴다(계약 §3.10 보충 자동 복구 블록).
- 유지: 계정 상태·자격 회수·OAuth 동의·회수 우선권. 모든 계정 무조건 부여 금지.
- 남용 방지: Upstash rate limit(IP·이메일 도메인), 가입 일일 상한(설정값), 운영자 일괄 회수 Use Case(RPL-537).
- 이메일 발송: SES 샌드박스(RPL-426) 해제가 Open Beta 선행 조건이 된다(샌드박스에서는 검증된 주소에만 발송 가능).
- 실제 출시 활성화는 전환 완료 + E2E(RPL-547)까지 HOLD.

## 12. 최소 구현 Slice 및 단계별 전환 계획

| 단계 | 내용 | 완료 기준 | Gate |
|---|---|---|---|
| T0 | 본 설계·ADR-0025·DEC-151 승인, Primary 지정, Jira 변경 세트 승인 | Owner 승인 | OWNER_GATE |
| T1 계약 | 계약 개정 PR(§10 표), 독립 검수 MAJOR 0 | 병합 | 독립 검수 |
| **S1 Slice** | Identity Lambda(Java 21, SnapStart, 1024MB, Non-VPC) + `dev-platform-identity` 테이블 + DynamoDB Adapter: 가입(동시 중복 방지)·로그인·refresh 회전·상태/자격 조회·차단/회수. 합성 데이터. ECS·Aurora 중지 상태 | §12.1 검증 전부 PASS | YOU-CORE 구현 위임 + AWS 리소스 생성 승인 |
| S2 | OAuth 로그인 bridge 연결: Identity Lambda handoff 쓰기 + #497/1d8c803 FINISH(handoff-step2) | MCP 클라이언트가 로그인·동의·토큰 발급까지 DEV 성공 | 실제 제품 인증 병합 Owner 확인 |
| S3 | 이메일 인증(SES) + Open Beta 자동 자격 + rate limit | 가입→인증→MCP 사용 E2E | SES 샌드박스 해제 |
| S4 | Dev AI FE 연동(RPL-519·546), API GW 경로 전환 | FE E2E | — |
| S5 | (데이터 있으면) Migration 리허설·Reconcile, Cutover | 건수·해시 일치 | Cutover Owner Gate |
| S6 | Core ECS·identity 스키마 의존·reconciler·RPL-536 POC 잔존 자원 정리 계획 실행 | 비용·자원 0 확인 | 인프라 삭제 Owner Gate |
| R | RPL-547 V0.1 Owner E2E → Open Beta 활성화 | | 출시 Owner Gate |

### 12.1 Slice 1 검증 목록

Non-VPC Lambda DynamoDB 읽기·쓰기 / Upstash 연결(복원 후 재연결) / 계정 생성·이메일 유일성 / 동시 중복 가입 50건 병렬 → 성공 1 / 로그인·JWT 발급(기존 Gateway가 검증 통과) / refresh 회전·재사용 시 family 폐기 / 상태·자격 확인 / 차단 후 refresh·OAuth code 발급 거부 / SnapStart 복원 후 SDK 자격증명·네트워크 / 복원 인스턴스 다수 동시 기동 시 토큰·UUID 충돌 0 / 정적 상태 격리 / **ECS desired 0·Aurora 일시정지 상태에서 인증 성공** / 실제 API Cold(복원)·Warm p50/p95 / 최대 메모리·요청당 비용.

기준선(재사용, RPL-536 Phase 2, 측정 코드 360f750, 결과 dc3d5fb): 1024MB SnapStart ON Restore p50 883ms, 첫 요청 함수 과금 p50 1,021ms, Warm 4.5ms, 메모리 314~315MB, 200회 오류 0. **Health Check(liveness) 측정이며 실제 인증 API·저장소 연결 기동 시간은 미검증이다.** 같은 Health PoC는 반복하지 않는다.

## 13. 비용 및 제거 가능한 인프라

현재 DEV 실측: 30일 약 $7.9(2026-12-08 Cost Explorer, RPL-422). ECS 모두 desired 0, ALB·NAT·EC2·VPC Endpoint 0(Infra 보고 07:07Z).

| 항목 | 유휴 고정비(월) | 요청 증가 시 | 비고 |
|---|---|---|---|
| Identity Lambda | $0 | 1024MB, Warm 5ms 기준 100만 건 ≈ $0.3 + 요청 $0.2. Cold 1% 시 ≈ $0.5 미만(RPL-536 추정) | SnapStart 복원 과금 포함, 공식 가격 재확인 필요 |
| DynamoDB On-demand | 저장 수 MB → ≈ $0 + PITR(GB당 약 $0.2) | 쓰기 100만 건 ≈ $1.25(가입·로그인 트랜잭션은 항목당 2배 과금) | 서울 가격 재확인 필요 |
| API Gateway HTTP | $0 | 100만 건 ≈ $1 | |
| Upstash | 기존 계정 사용(UNKNOWN) | 명령 단가 | 위치 UNKNOWN |
| Secrets Manager | 비밀 1개당 $0.4 | | HMAC 키·Upstash |
| KMS | ES256 전환 시 키당 $1 | 서명 1만 건당 $0.03 | 2단계 |
| CloudWatch Logs | 수집 GB당 과금 | | 보존 기간 설정 필수(무기한 금지) |

제거 후보(계획만, 실행은 Owner Gate): Core ECS 서비스·태스크 정의·SG 인바운드·전용 Secret(JWT 서명 키는 Lambda로 이전), `core_dynamodb_policy`, readonly-check 태스크, `DB_APPLIED_SHA_CORE` 게이트, ecs-wake의 core 대상, identity 스키마(Aurora 클러스터 자체는 Finance·Carelog 공유라 유지), reconciler. 이미 없음: ElastiCache, NAT 신규. RPL-536 POC 잔존 자원(월 ≈ $0)은 결과 문서 보존 후 7단계 삭제 Plan(인계 문서 15절).

솔직한 평가: 달러 절감은 월 몇 달러 수준이다. 이번 전환의 가치는 **인증 가용성(콜드 수십 초 → 약 1초)과 운영 복잡도(2-저장소 순서·재조정·Wake 제거)**다.

## 14. Owner 결정 사항과 출시 재개 조건

| # (Owner 결정, 계약 O-n과 별개) | 결정 | 추천 | 이유 / 버리는 것 |
|---|---|---|---|
| D-1 | 전환 Primary Issue | **RPL-446 재사용**(제목·완료 조건 재정의) | 신규 티켓 중복 방지, 계약 확정이 이미 RPL-446 목표. 버리는 것: 이력에 Aurora 전제 설명이 남음(코멘트로 정리) |
| D-2 | 본 설계 + ADR-0025 + DEC-151 승인 | 승인 | 승인 후 계약 개정 PR(T1) 착수 |
| D-3 | 테이블 분리(신규 identity 1개 + 기존 4개 재사용) | 승인 | IAM 경계 유지 |
| D-4 | Consent 쓰기 주체 = OAuth Lambda(Node), #497/1d8c803 FINISH를 Critical Path로 | 승인 | 검수된 조건식 재사용 |
| D-5 | "기존 Upstash" 위치(계정·DB·Secret 이름) 확인 | Owner가 위치 1줄 제공 | 저장소·Terraform에 흔적 없음 |
| D-6 | 전환 시 refresh 세션 폐기(재로그인 1회) | 승인 | 평문 단일 세션 이전 위험 제거 |
| D-7 | Slice 1 YOU-CORE 구현 위임 + DEV AWS 리소스 생성(Lambda·테이블·IAM) | 설계 승인 후 별도 승인 | 계약 승인만으로 구현 위임을 추론하지 않음 |
| D-8 | RPL-422 하위 Jira 변경 세트(§9) 적용 | 승인 시 Main이 일괄 반영 | |
| D-9 (마커 방식 채택 2026-12-17, IAM `Query` 는 미결, D-6과 별개) | Identity Lambda IAM 에 `Query` 가 없어 'refresh family 전부 폐기' MUST 를 그대로 구현할 수 없음 | 마커 기반 일괄 무효화(조회 없이 `mcpRevokedAfter`·`revokedAfter` 비교로 거부) | IAM 에 `Query` 를 추가하면 최소 권한이 넓어진다. 마커 방식은 family 를 실제로 지우지 않는다. Owner 2026-12-17 결정으로 마커 방식 채택, IAM `Query` 추가 여부만 미결 |

출시 재개 조건: T1 계약 병합 → S1~S4 PASS → (데이터 있으면 S5) → RPL-547 E2E PASS → Owner 출시 승인.

## 15. 근거 (조사 기준)

- platform-services `dev` 717cd68 (Identity 코드, V1~V6), RPL-536 결과 `claude/magical-ramanujan-6h9g4t` dc3d5fb
- platform-infra `main` cec5080 (DynamoDB·IAM·API GW·ecs-wake), 브랜치 main·develop만 존재(dev 없음)
- oh-my-ai `dev` a7ddeb9 (server/oauth), #497 75c9a17, 1d8c803, #495 1733dc8
- harness-foundation-docs `dev` 5ffaa7c (계약 2581줄, decision-log DEC-091~150)
- carelog-be 02ea01d, finance-harness-be 34be0ef (Identity FK·JOIN 없음, HTTP·헤더 연동)
- Confluence 55640065 (Order 최종 인계), Jira RPL-422 코멘트 11679·11682·11683, RPL-446, RPL-536

조사 방식: 읽기 전용 정적 분석(에이전트 4개 병렬). 테스트·AWS 조회·DB 조회는 실행하지 않았다(NOT_RUN).
