# Identity 인증 정본 DynamoDB 전환 — 현황·갭 분석과 단계 2 구현 단위 (RPL-559)

- Status: Draft (설계 초안. 계약 개정 아님. 구현·배포·Migration·Cutover 승인 아님)
- Revision: 2 (2026-12-19, RPL-559 보강: §8 데이터 모델·API 호환·공통 userId·기존 계정·이전 계획·DoD·통합 검증·출시 후 체크리스트. 모두 후보·추천이며 결정 아님)
- Owner 결정 반영(2026-12-22): O-7·O-12와 Finance 이용 자격 키(G-10)를 확정했다. 규범은 [인증 계약](../../contracts/backend-service-foundation/platform-v2-auth-contract.md) 부록 R이다. 나머지 항목은 그대로 후보·추천이다.
- Epic: RPL-559 (단계 1: 현황·갭·전환 설계 초안). 상위 전략: [DEC-151](../../decisions/decision-log.md), [ADR-0025](../../adr/ADR-0025-relational-first-dynamodb-first-runtime.md)
- 관련 설계: [identity-dynamodb-transition-design.md](identity-dynamodb-transition-design.md) (2026-12-17, 통합 설계). 이 문서는 그 설계를 코드 수준에서 검증하고 빠진 갭과 구현 단위를 채운다. 중복 서술은 하지 않는다.
- 근거 코드 기준: `ranikun-labs/platform-services` `origin/dev` **711993de** (`platform-core/identity`). 통합 설계의 조사 기준(717cd68)보다 새 커밋이다. 그 사이 RPL-557(Google 로그인), RPL-446(Dev AI 잠금·이메일 인증)이 반영됐다.
- 표기: `identity/`는 `platform-core/identity/src/main/java/com/ranikunlabs/platform/identity/`의 약칭이다. 줄 번호는 711993de 기준이다.
- 확인 방식: 읽기 전용 정적 분석. 테스트 실행, AWS 조회, DB 조회는 하지 않았다(NOT_RUN).

## 0. 결론 요약

1. **일반 인증 경로는 아직 DynamoDB로 옮겨지지 않았다.** 로그인·refresh·logout·계정 가입 포트의 DynamoDB 구현은 있지만, 기동 시 Bean으로 노출되지 않고 Dev AI 전용 조립(`DevAiAuthConfiguration`) 안에서만 쓰인다. `store=dynamodb`는 관계형 구성(`auth`·`carelog-registration`·`finance-reference`·`shared-signup`)과 함께 켜지면 기동을 막는다(`IdentityDynamoStoreConfiguration.java`, `RELATIONAL_ONLY_FLAGS`).
2. **Dev AI 경로는 이미 DynamoDB로 동작하는 조립이다.** 재사용 대상이다. 단, 일반 경로와 세션 모델·잠금·이메일 유일성 규칙이 서로 다르다(§3 갭 표의 G-2, G-3, G-5).
3. **"완전 이전"의 범위가 문서마다 다르다.** DEC-151은 Identity만 옮기고 Finance·Carelog는 Aurora에 남긴다. DEC-171은 전체 회원 데이터를 DynamoDB SSOT로 통합하는 방향이다. 어느 범위인지 Owner가 정해야 단계 2 범위가 정해진다(§5 O-2).
4. **가장 큰 실질 갭은 세 가지다.** (a) 일반 경로 포트 어댑터 누락, (b) Carelog·Finance·shared signup의 가입 흐름이 Aurora·JDBC에 묶여 있음, (c) 실행 진입점(Lambda 호스트)이 현재 dev 소스에 없음.
5. **시간 조건 충돌.** DEC-171은 "Dev AI V0.1 출시 이후, 지금은 상세 설계·구현·Migration·Cutover를 시작하지 않는다"라고 정했다. 이 문서는 설계 초안이며 구현 착수가 아니다. 단계 2 착수 전에 Owner가 시점을 확정해야 한다(§5 O-1). (§8로 갱신됨)

## 1. 현재 Aurora(관계형)에 의존하는 Identity 기능

근거 열: 파일:줄. 모두 711993de 기준.

| # | 기능 | 현재 저장소 | 근거 (파일:줄) | 조건 |
|---|---|---|---|---|
| F1 | 계정 생성(로그인 ID + 비밀번호 가입) | Aurora `platform_accounts`, `password_credentials` | `adapter/persistence/IdentityAccountRegistrationJpaAdapter.java:37-60`(중복 확인 :39, 저장 :43·:47). 제약: `V1` `password_credentials_login_id_key UNIQUE` | `platform.identity.auth.enabled=true` (`:18`) |
| F2 | 비밀번호 로그인 검증 | Aurora 조회 + BCrypt 대조 | `adapter/security/IdentityCredentialAdapter.java:40-56`(조회·해시 대조, ACTIVE 확인 `:51`) | auth 활성 |
| F3 | 비밀번호 변경 | Aurora `password_credentials.credential_revision` | `adapter/persistence/PasswordCredentialUpdateJpaAdapter.java:33`, `V3` | auth 활성. Dynamo 구현 없음(G-7) |
| F4 | refresh 세션(계정당 1행) | Aurora `refresh_token`(평문 원문, `V1`, 계정당 UNIQUE는 `V2`) | `adapter/persistence/TokenSessionJpaAdapter.java:47-68`(행 잠금 후 교체), `:70` 조회, `:75` 회전, `:84`·`:89` 삭제. 서비스: `application/AuthServiceImpl.java:67-96` | auth 활성 |
| F5 | refresh 재사용 탐지 | 없음(찾지 못하면 NOT_FOUND 예외만) | `application/AuthServiceImpl.java:79-81`. 재사용 시 세션 폐기 경로 없음(코드 기준 사실) | — |
| F6 | logout(토큰 차단 + 세션 삭제) | Redis blacklist + Aurora 세션 삭제 | `application/AuthServiceImpl.java:99-104`, `adapter/redis/RedisTokenBlacklistAdapter.java:24-27` | auth + Redis |
| F7 | 계정 상태 조회(ACTIVE 판정) | Aurora `platform_accounts.status` | `adapter/persistence/PlatformAccountStatusJpaAdapter.java:15-24`. 호출처: `AuthServiceImpl.java:88`, `IdentityCredentialAdapter.java:50` | auth 활성 |
| F8 | 계정 상태 원장(차단·정지·탈퇴·운영자 Beta 권한) | Aurora 행 잠금 원장 | `adapter/persistence/JpaAccountStatusLedgerAdapter.java:17-73`, 활성 조건 `IdentityAccountStatusJpaLedgerConfiguration.java:24`(`store=jpa`) | account-status 활성 + jpa |
| F9 | 외부 계정 연결(Kakao 등 provider·subject) | Aurora `external_identities` | `adapter/persistence/ExternalIdentityLookupJpaAdapter.java:25`, `V1` `UNIQUE(provider, provider_subject)`. 진입: `adapter/http/AuthController.java:80-90`(Kakao) | Kakao 설정 |
| F10 | Carelog 제품 가입(예약·완료·충돌 saga) | Aurora `carelog_registration_operation` | `adapter/persistence/CarelogRegistrationStore.java:48`(예약), `:76`(완료), `:81`(충돌 표시). 진입: `adapter/http/CarelogRegistrationController.java:35` | `carelog-registration.enabled` |
| F11 | Finance 참조 계정 가입·로그인 | Aurora(계정·가입 여부) | `adapter/persistence/FinanceReferenceAccountJpaAdapter.java:48`(가입), `:72`(가입 여부). 진입: `adapter/http/FinanceReferenceSignupController.java:40`, `FinanceReferenceAuthController.java:41` | `finance-reference.enabled` (`FinanceReferenceIdentityConfiguration.java:24`) |
| F12 | 공유 가입(applicationId 멱등, Beta 티켓 상태) | Aurora `shared_signup`, **JDBC 직접 쿼리** | `adapter/persistence/JdbcSharedSignupStore.java:58`(삽입), `:72`(조회), `:77`(재발급), `:88`(시작), `:160`(완료). 진입: `adapter/http/SharedSignupInternalController.java:43-61`. 제약: `V6` | `shared-signup.enabled` |
| F13 | 제품 클라이언트 검증(`carelog-web` 등) | Aurora `product_clients`(시드 포함) | `adapter/persistence/ProductClientReaderJpaAdapter.java:24`, `V1` 테이블 `:74`, 시드 INSERT `:92` | auth 활성 |
| F14 | 제품 클레임 조회(organizationId·role 등) | **Carelog 서비스 HTTP 호출**(Aurora 아님, 그러나 Carelog ECS 의존) | `adapter/productclaims/CarelogProductClaimsHttpAdapter.java:17`. 호출처: `AuthServiceImpl.java:60`(login), `:92`(refresh) | auth 활성 |
| F15 | 스키마 기동 가드·Flyway·DB 권한 | Aurora 전용 | `adapter/persistence/IdentityPersistenceConfiguration.java:35-40`, `adapter/persistence/IdentityLegacySchemaGuard.java`, `IdentityRuntimeSchemaPrivileges.java`, `db/migration/V1`~`V6` | `store=jpa` 고정 (`IdentityStore.JpaCondition`) |
| F16 | Aurora↔DynamoDB 사본 재조정 | JDBC 원본 읽기 | `adapter/jdbc/JdbcIdentitySnapshotReconciler.java:21`, `application/accountstatus/AccountStatusReconciler.java` | 정본 단일화 후 대상 소멸(통합 설계 §8, OBSOLETE_CANDIDATE) |

Redis 의존(관계형은 아니지만 "ECS·Aurora 없이"를 막는 기존 의존): OAuth state(`adapter/redis/RedisOAuthStateStore.java:17`), consent 토큰(`adapter/redis/RedisConsentConfirmTokenAdapter.java:35`), blacklist(F6). Dev AI 경로는 Dynamo 대체가 있다(§2).

Carelog 클레임(F14)은 Aurora가 아니지만, 로그인 응답이 Carelog ECS 호출에 달려 있어 "인증은 ECS 없이"라는 목표와 직접 충돌한다. 통합 설계 §2.2 예외 문단이 이를 Carelog 제품 토큰 한정으로 인정하고 있다. 일반 로그인 경로가 이 예외에 해당하는지는 Owner 결정 사항이다(O-6).

## 2. 이미 DynamoDB로 동작하는 부분 (재사용 범위)

Dev AI 조립은 `DevAiAuthConfiguration`에 있다. 조건은 `store=dynamodb` **그리고** `dev-ai-auth.enabled=true`다(`DevAiAuthConfiguration.java:59` 클래스 선언부). 포트 구현은 Bean으로 노출하지 않고 `devAiAuthServices` 안에서만 조립한다(클래스 Javadoc).

| 기능 | Dynamo 구현 | 근거 | 재사용 판단 |
|---|---|---|---|
| 가입(EMAIL·LOGIN 잠금 + PROFILE + CRED + 상태 + 감사를 한 트랜잭션) | `DynamoAccountRegistrationAdapter` | `:23`(항목 순서 고정), `:83-128`(TransactWrite), `:90`(EMAIL# OWNER 잠금), `:111`(CRED#PASSWORD) | **재사용 가능**. 일반 경로 가입 포트로 그대로 쓸 수 있는지 검증 필요(G-1) |
| 자격 확인 + 실패 카운터(잠금) | `DynamoCredentialAdapter` | `:53` `FAILURE_SK=LOGINFAIL`, `:111` ACCT# 또는 익명 카운터 키 | 재사용 가능. 일반 경로에 잠금 도입 여부는 O-5 |
| refresh family·회전·재사용 탐지 | `DynamoRefreshTokenAdapter` | 클래스 Javadoc(판정 규칙 명시). 회전 1트랜잭션 | 재사용 가능. 세션 모델 단일화 결정 후 적용(G-2) |
| 이메일 인증 코드 | `DynamoEmailVerificationAdapter` | 클래스 Javadoc(`:24`), 키 `ACCT#<id>/EMAILCODE` | Dev AI 전용이며 재사용 가능 |
| 외부 계정(Google) 연결 | `DynamoGoogleAccountAdapter` | `:30` 클래스, RPL-557 | Google만 있음. Kakao 없음(G-6) |
| OAuth state·consent 토큰 | `DynamoOAuthStateAdapter`, `DynamoConsentConfirmTokenAdapter` | `DynamoOAuthStateAdapter.java:21`, `DynamoConsentConfirmTokenAdapter.java:40` | Redis 대체로 재사용 가능 |
| 상태 정본(account-status) 쓰기 | `DynamoAccountStatusStoreAdapter`, `DynamoAccountStatusMirrorAdapter` | `DynamoAccountStatusStoreAdapter.java:32`, `DynamoAccountStatusMirrorAdapter.java:28` | 재사용 가능. 통합 설계 §4.3은 "사본→정본 승격" |
| 원장(운영자 Beta 권한 부여) | `DynamoAccountStatusLedgerAdapter` | `IdentityAccountStatusDynamoLedgerConfiguration.java:28`, `dev-ai-grant.dynamodb-ledger=true` 필요 | **CLI 전용 opt-in**(커밋 942abf2). 일반 경로 원장으로는 미배선(G-4) |
| 트랜잭션 공통 래퍼 | `DynamoTransactions` | `:50`(Committed), `:54`(ConditionFailed) | 재사용 |
| 제외 대상 | `DynamoGrantPendingAdapter` | 파일은 있으나 `main` 소스 어디에도 생성·주입되지 않음(`grep` 기준 미배선) | DEC-176이 GRANT_PENDING# 폐기를 결정했다. 삭제 후보(O-9) |

추가로 `identity/contract/IdentityPortContractTest.java`(test)가 있다. 포트 계약 시험의 기존 자리이며, 단계 2의 JPA·Dynamo 동등성 검증 기준으로 쓸 수 있다(U-9).

## 3. 갭 표

열: 기능 / 현재 저장소 / 필요한 DynamoDB 접근 패턴·키 / 불변식 / 위험. 키 설계 원본은 통합 설계 §4.2를 따른다.

| ID | 기능 | 현재 저장소 | 필요한 DynamoDB 접근 패턴·키 | 불변식 | 위험 |
|---|---|---|---|---|---|
| G-1 | 일반 경로 포트 Bean(가입·자격·refresh·상태) | Aurora 어댑터만 Bean. Dynamo 어댑터는 Dev AI 조립 안에서만 생성 | `store=dynamodb`일 때 `AccountRegistrationPort`, `CredentialPort`, `RefreshFamilyPort`(또는 `TokenSessionPort` 대체), `AccountStatusPort` 읽기 어댑터를 Bean으로 노출. 키는 §4.2 표 그대로 | 포트 계약 동등(IdentityPortContractTest로 검증) | 중간. Bean 중복 충돌 위험. 조립 순서 문제 |
| G-2 | refresh 세션 모델 | Aurora: 계정당 1행, 평문 원문 저장, 재사용 탐지 없음 (F4·F5) | `RT#<sha256>/TOKEN`, `ACCT#<id>/RFAM#<familyId>`(Dynamo 설계). 회전 TransactWrite 1회 | 재사용 시 family 폐기. 단일 활성 세션 또는 family 중 **Owner 결정** | **높음**. 일반 경로를 옮기면 보안 수준이 올라가지만 로그인 동작이 바뀐다. 평문 원문을 옮기면 안 된다(G-2-b) |
| G-2-b | 기존 refresh 행 이전 | `refresh_token.refresh_token` 평문 500자 | 이전 금지 또는 해시 변환 후 family 생성. 기본안은 재로그인 1회(통합 설계 D-6) | 원문 토큰을 DynamoDB에 저장하지 않는다 | 높음. 원문 복사 시 DB 유출이 곧 세션 탈취다 |
| G-3 | 이메일 유일성 | Aurora: `platform_accounts.primary_email`에 **제약 없음**(`V1` `:4-11`, `PlatformAccountEntity.java:44`). 로그인 ID만 UNIQUE | `EMAIL#<HMAC(normalized)>/OWNER` 잠금 + `attribute_not_exists` 조건(현행 코드: `adapter/dynamodb/DynamoAccountRegistrationAdapter.java:90`, HMAC 방향은 DEC-167) | 이메일은 계정 간 유일(Dynamo 쪽 규칙). Aurora는 이 불변식이 없었다 | **높음**. Aurora 데이터에 같은 이메일이 여러 계정에 있으면 이관 시 충돌한다. 데이터 존재 여부는 UNKNOWN(UNK-1) |
| G-4 | 계정 상태 원장(차단·정지·탈퇴·권한 부여) | Aurora 행 잠금(`JpaAccountStatusLedgerAdapter.java:17`) | `account-status` 단일 항목 조건부 쓰기(`version = :readV`), 마커 단조 증가 | 전이는 한 곳에서만. version 단조. 마커 단독 갱신은 version 불요(계약 §3.2 개정 블록) | 중간. 일반 경로 원장 Bean이 없다(CLI opt-in만) |
| G-5 | 로그인 잠금(실패 횟수 제한) | Aurora에 없음(`IdentityCredentialAdapter.java:40-56`에 카운터 없음). Dev AI는 `LOGINFAIL` 카운터 있음 | `ACCT#<id>/LOGINFAIL`, 익명 카운터 키(HMAC) | 존재 여부 누설 방지 응답 하한 | 중간. 일반 경로에 잠금을 넣으면 동작 변화. 빼면 Dev AI와 불일치 |
| G-6 | 외부 계정(Kakao) | Aurora `external_identities` UNIQUE(provider, subject) | `EXT#<provider>#<subject>/OWNER` + 역참조 `ACCT#<id>/EXT#...` | provider·subject 유일. 계정 존재 조건 | 중간. Google은 이미 있음 |
| G-7 | 비밀번호 변경 | Aurora `password_credentials`, `credential_revision` (F3) | `ACCT#<id>/CRED#PASSWORD` 조건부 Update(`credentialRevision` 조건). 세션 회수 마커 동반 | 변경 후 기존 세션 회수 | 중간. Dynamo 구현 없음 |
| G-8 | 제품 클라이언트 검증 | Aurora `product_clients`(시드 2행) | 없음. 코드에 정한 목록을 쓰고 저장하지 않는다([매핑 명세](identity-dynamodb-mapping-spec.md) §1.5a) | `client_id` 형식, product·channel 허용값 | 낮음. 전환 전에 실제 행과 코드 목록을 비교한다 |
| G-9 | Carelog 가입 saga | Aurora `carelog_registration_operation`(상태 PENDING/COMPLETED/CONFLICT) | 가입 예약 항목 + 완료 조건부 Update. 외부 Carelog 호출 전후 상태 | 한 계정당 예약 1개. 충돌은 CONFLICT로 고정 | 높음. Carelog 제품 데이터 의존(F14). 범위 결정 전 착수 불가 |
| G-10 | Finance 참조 가입 | Aurora 계정 + 가입 여부(F11) | `ACCT#<id>/ENT#FINANCE_HARNESS`(확정 2026-12-22, 계약 부록 R.2) | `GRANTED`일 때만 통과. 가입·이전 재실행이 회수된 자격을 되살리지 않음. 계정 상태 ACTIVE 조건 | 높음. Finance 제품 DB와 정합성 |
| G-11 | 공유 가입(멱등·재발급·세대) | Aurora `shared_signup` + JDBC (F12, 계약 §3.11) | `SIGNUP#<applicationId>/APP`(통합 설계 §4.2). 세대·해시·HMAC 조건부 Update | 멱등. 세대 단조. 계정 ID 유일 | 높음. 계약 §3.11 TBD 항목 다수(계약 §3.11.9) |
| G-12 | 로그아웃 차단 | Redis blacklist(F6) | `revokedAfter` 마커 + family `revokedAt` (계약 §9 순서) | 마커 쓰기 성공 후 세션 폐기. 셋 다 성공해야 성공 | 중간. Redis 지속성 UNKNOWN(계약 U-4) |
| G-13 | 실행 진입점(Lambda 호스트) | dev 소스에 없음. `PlatformCoreLambdaHandler`는 `docs/poc/RPL-536/phase2/RESULT.md`에만 언급 | Identity Lambda 핸들러, SnapStart 초기화 훅 | 기동 시 DB 연결 없이 완료 | 높음. 단계 2 전제 조건 |
| G-14 | 기동 가드·스키마 | Aurora Flyway V1~V6, 스키마 가드 (F15) | `store=dynamodb`에서는 DataSource 생성 없음(현행 유지). 테이블 존재 확인 가드 추가 | 알 수 없는 상위 schemaVersion은 fail-closed(통합 설계 §4.4) | 낮음 |
| G-15 | 제품 클레임(Carelog HTTP) | Carelog ECS HTTP (F14) | 범위 결정 전까지 유지 또는 Dynamo 복제 | 로그인 응답 전 자격 판정 | **높음**. "ECS 없이 인증"과 충돌(O-6) |

## 4. 단계 2 구현 단위 (PR 크기 제안)

원칙: 각 PR은 한 목적. 기본 동작(`store=jpa`)은 바꾸지 않는다. 각 단위는 Owner 결정(§5) 해소 뒤에 착수한다. 수용 기준은 검증 가능한 항목으로 쓴다.

| 단위 | 내용 | 선행 결정 | 수용 기준 |
|---|---|---|---|
| U-1 | `store=dynamodb` 일반 경로 포트 Bean 노출(가입·자격·상태 읽기). Dev AI 조립과 Bean 이름 충돌 없게 분리 | O-1, O-2 | 기동 테스트: `store=dynamodb` + auth 활성(관계형 플래그 제외) 기동 성공. `store=jpa` 기동 결과 불변 |
| U-2 | `AccountStatusPort` 읽기 DynamoDB 어댑터(ConsistentRead, 행 없음·미지값 503/거부) | U-1 | 계약 §3.2 준수 시험: 행 없음 거부, 미지 값 거부, ConsistentRead 사용 확인 |
| U-3 | refresh 세션 DynamoDB 어댑터를 `TokenSessionPort`에 맞춤(또는 `RefreshFamilyPort` 경로 채택) | O-3, O-7 | 회전 1회 성공, 재사용 시 family 폐기, 동시 회전 패자 처리. 원문 토큰 미저장 |
| U-4 | 가입 경로 연결: `DynamoAccountRegistrationAdapter`를 일반 가입 포트로. 이메일·로그인 ID 중복 시험 | O-4 | 동시 중복 가입 50건 → 성공 1건. 이메일 중복 거부 |
| U-5 | 자격 확인·잠금 일반 경로 연결 + 응답 하한 | O-5 | 없는 ID와 틀린 비밀번호의 응답 형태 동일. 실패 카운터 상한 후 잠금 |
| U-6 | 로그아웃·차단 경로: 마커 기반 회수, Redis blacklist 대체 | O-3 | 계약 §9 순서 시험. 차단 후 refresh 거부 |
| U-7 | Kakao 외부 계정 Dynamo 어댑터 + 비밀번호 변경 Dynamo 어댑터 | O-8 | EXT# 유일성, 역참조 일치. 비밀번호 변경 시 세션 회수 |
| U-8 | 제품 클라이언트를 코드 목록으로 확인(저장하지 않음, 매핑 명세 §1.5a)과 Carelog·Finance·shared signup 가입 흐름 | O-2, O-6, O-8 | 범위 결정에 따라 개별 PR. 각 흐름의 계약 시험 통과 |
| U-9 | JPA↔Dynamo 포트 동등성 시험(`IdentityPortContractTest` 확장) | U-1 이후 | 같은 입력에 같은 판정. 불일치 0 |
| U-10 | Identity Lambda 진입점(G-13)과 SnapStart 초기화 | O-1 | 콜드 기동이 DB 연결 없이 완료. 측정은 실제 인증 API 기준(통합 설계 §12.1) |
| U-11 | 죽은 코드 정리(`DynamoGrantPendingAdapter` 등) | O-9 | 미배선 확인 후 삭제. 별도 PR |

단계 3(round-trip)과 단계 4(Cutover)는 이 표에 넣지 않는다. 통합 설계 §12(S5·S6)과 Owner Gate를 따른다.

## 5. 모르는 것(UNKNOWN)과 Owner 결정 필요 항목

### 5.1 Owner 결정 (추천 1개 + 버리는 것)

| # | 결정 | 추천 | 버리는 것 |
|---|---|---|---|
| O-1 | 시점: DEC-171이 "출시 후"로 정한 상세 설계·구현을 이 epic에서 지금 시작하는가 (§8로 갱신됨) | 설계 초안까지만 지금. 구현(U-1 이후)은 Dev AI V0.1 출시 조건 확인 후 승인 | 출시 전 병목 해소 속도 |
| O-2 | 범위: Identity만(DEC-151) 또는 Finance·Carelog 계정까지(DEC-171) | Identity 일반 경로까지를 단계 2 범위로. Carelog·Finance 가입은 별도 epic | 전체 SSOT 통합의 한 번에 끝내기 |
| O-3 | refresh 세션 모델: 계정당 1개 또는 family | family(재사용 탐지 있음). 보안 불변식 유지 | 일반 로그인 1기기 제한 동작 |
| O-4 | 이메일 유일성 정책을 일반 계정에도 적용할지 | 적용(EMAIL# 잠금). 중복 데이터는 이관 전 정리 | 기존 계정의 중복 이메일 허용 |
| O-5 | 일반 로그인에 실패 잠금을 넣을지 | 넣는다(Dev AI와 동일 정책). 응답 하한 포함 | 기존 일반 로그인 동작 유지 |
| O-6 | 로그인 응답의 Carelog 클레임 호출을 유지할지 | Identity 범위에서는 유지하고 "Carelog ECS 의존"을 명시 예외로 둔다 | 인증 경로의 완전 독립 |
| O-7 | 기존 사용자의 refresh 세션 이전 방식 | **확정(Owner 2026-12-22)**: 옮기지 않고 전환 때 한 번 다시 로그인한다. 통합 설계 D-6과 같음(계약 부록 R.3) | 무중단 세션 유지 |
| O-8 | Kakao·비밀번호 변경·제품 클라이언트 확인의 단계 배치 | U-7·U-8을 단계 2 안에 두되 PR 분리 | 한 번에 전부 옮기기 |
| O-9 | `DynamoGrantPendingAdapter`(DEC-176 폐기 대상) 삭제 시점 | U-11로 별도 정리 | 즉시 삭제의 단순함 |
| O-10 | Aurora 데이터 보존 기간과 Cutover 롤백 기준 | 통합 설계 §12 S5 Owner Gate 그대로 | — |
| O-11 | "기존 Upstash" 위치(통합 설계 D-5) | Owner가 위치 1줄 제공 | — |
| O-12 | 이전 계정의 이메일 잠금에 인증 근거가 없을 때 처리 | **확정(Owner 2026-12-22)**: `legacyUnverified` 표식으로 보호한다. 계약 부록 R.1의 선행 조건이 먼저이고, 재인증 흐름은 전환 전에 확정한다(계약 부록 R.1). 임의로 `verifiedAt`을 채우지 않는다 | 검사가 준비될 때까지 이전 실행 지연 |

### 5.2 UNKNOWN (추측하지 않음)

| # | 항목 | 왜 중요한가 | 확인 방법 |
|---|---|---|---|
| UNK-1 | 운영·DEV Aurora에 같은 이메일을 가진 계정이 있는가 | G-3 이관 충돌 | 읽기 전용 집계(Owner 승인 후) |
| UNK-2 | 운영 데이터 규모(계정 수, refresh 행 수) | 이관 시간·비용 | 같은 방식 |
| UNK-3 | Aurora 비밀번호 해시(BCrypt 파라미터)와 Dynamo 쪽 `PasswordEncoder` 설정이 같은가 | 해시 그대로 이전 가능 여부 | 두 설정 비교(코드 확인 가능, 이번 조사에서는 미확인) (§8로 갱신됨) |
| UNK-4 | 실제 DEV에서 `/api/v1/auth/**`를 처리하는 곳이 platform-core인지 carelog-be인지(계약 U-1) | 구현 대상 판정 | DEV 라우팅 확인. carelog-be 인증 코드 비교는 이번 범위 밖(NOT_RUN) |
| UNK-5 | Redis blacklist 지속성과 재시작 시 유지 여부(계약 U-4). Gateway가 `blacklist:<token>` 키를 읽는 것은 확인됨(§3 T-06) | G-12 | Redis 설정 확인 |
| UNK-6 | Identity Lambda 진입점이 어느 저장소·브랜치에 있는가(RPL-536 측정 코드 위치) | G-13 | platform-infra·RPL-536 브랜치 확인(이번 범위 밖) |
| UNK-7 | `identity-table`·`account-status-table`의 실제 테이블 이름과 Terraform 정의(통합 설계 §4.2 `dev-platform-identity`) | 키·IAM 검증 | platform-infra 읽기(이번 범위 밖, NOT_RUN) |
| UNK-8 | 기존 `shared_signup` 운영 행 존재 여부 | G-11 | 읽기 전용 집계 |
| UNK-9 | 계약 §3.11.9의 Owner 미정 항목 | G-11 | 계약 문서 확인 |
| UNK-10 | Carelog 측 계정 쓰기 주체와 `publicId`·`organizationId` 매핑 출처(carelog-be 인증·계정 코드 포함) | §8.1 단일 writer, §8.3 userId 매핑 | carelog-be 읽기 확인(이번 범위 밖, NOT_RUN) |
| UNK-11 | 공유 가입 내부 API의 호출 측과 호출 계약 | G-11, §8.2 | 호출 측 저장소 확인(이번 범위 밖, NOT_RUN) |

### 5.3 시험 기준 검증 상태 (§8로 갱신됨)

- 테스트 실행: NOT_RUN(문서 전용 작업).
- AWS·DB 조회: NOT_RUN(이번 단계 범위 밖, 승인 없음).
- Confluence 확인: NOT_RUN(Main이 별도 확인하기로 함).

## 6. 롤백과 실패 모드(설계 단계 기준)

- 이 문서는 코드·계약·데이터를 바꾸지 않는다. 롤백은 문서 PR 되돌리기다.
- 단계 2 각 PR의 롤백: `store=jpa`가 기본값이므로 설정 플래그를 끄면 기존 경로로 돌아간다. 이는 U-1 이후에 성립하는 조건이다.
- 실패 모드 주의: 일반 경로를 Dynamo로 돌린 뒤 Aurora 세션과 Dynamo 세션이 섞이면 재사용 탐지가 깨진다. 한 계정은 한 저장소에만 속해야 한다. 이 규칙은 U-3 이전에 정해야 한다.
- 동시성: TransactWriteItems는 한 트랜잭션 최대 100항목이고, 충돌은 재시도 또는 503으로 처리한다(`DynamoTransactions`, 통합 설계 §4.4).

## 7. 근거

- 코드(711993de): `platform-core/identity/` 하위 파일과 줄 번호는 본문에 명시했다.
- 계약: `docs/contracts/backend-service-foundation/platform-v2-auth-contract.md` §3.2(개정 블록), §3.10, §3.11, §9, §12(U-1·U-4).
- 결정: DEC-151(2026-12-17), DEC-171(2026-12-18, RPL-552), DEC-176(RPL-557, GRANT_PENDING# 폐기), DEC-170(발효).
- 기존 설계: `docs/architecture/backend-service-foundation/identity-dynamodb-transition-design.md`(§2·§4·§8·§12·§14).
- 이번 문서가 하지 않은 것: 기존 설계 본문 수정, 계약 개정, 결정 기록 추가(새 DEC 번호 부여 없음).

## 8. 보강 (2차, 2026-12-19, RPL-559)

이 절의 모든 항목은 **후보와 추천**이다. 결정이 아니다. DEC-171의 시점 변경은 별도 결정 기록 초안(`docs/RPL-559-dec171-timing`, dev 대상 PR)에서 다룬다. 외부 근거 중 Confluence 03(page 51904513), 05(page 51970049)는 2026-12-16 v2·v3이며 둘 다 PROPOSED(채택 미승인)다. 요지는 Jira RPL-559 코멘트 11772 또는 Confluence 페이지 51904513·51970049를 참조한다.

### 8.1 데이터 모델 (후보)

| 그룹 | 후보 PK | 후보 SK | 접근 패턴 | 단일 writer |
|---|---|---|---|---|
| 계정 프로필 | `ACCT#<accountId>` | `PROFILE` | 계정 ID로 조회 | Identity |
| 비밀번호 자격 | `ACCT#<accountId>` | `CRED#PASSWORD` | 계정 ID로 조회, 변경 시 `credentialRevision` 조건 | Identity |
| 로그인 ID 유일성 | `LOGIN#<loginId>` | `OWNER` | 생성 시 조건부 쓰기 | Identity |
| 이메일 유일성 | `EMAIL#<HMAC(normalized)>` | `OWNER` | 생성 시 조건부 쓰기(HMAC 방향은 DEC-167) | Identity |
| 외부 계정 | `EXT#<provider>#<subject>` | `OWNER` + 역참조 `ACCT#<id>`/`EXT#...` | provider·subject 조회 | Identity |
| 계정 상태·자격·폐기 마커 | `accountId`(기존 `account-status` 키) | — | ConsistentRead, 조건부 쓰기 | Identity (IAM 분리 유지) |
| 제품 이용 자격 | `ACCT#<accountId>` | `ENT#<product>`. Finance는 `ENT#FINANCE_HARNESS`(확정, 계약 부록 R.2). Dev AI 자격은 계정 상태 항목에 그대로 둔다 | 계정별 목록 | Identity Use Case만 |
| 제품별 약관 동의 | `ACCT#<accountId>` | Finance는 `CONSENT_TERMS#FINANCE_HARNESS#<버전>`(계약 부록 R.5). Dev AI는 제품 이름이 없는 기존 키 그대로 | 정확한 키로 조회 | Identity Use Case만 |
| refresh 세션 | `RT#<sha256(token)>` / `ACCT#<id>` | `TOKEN` / `RFAM#<familyId>` | 토큰 해시 조회, family 조회 | Identity |
| 가입 멱등 | `SIGNUP#<applicationId>` | `APP` | 멱등 키 조회·조건부 갱신 | Identity |
| 제품 가입 saga(Carelog) | `REG#CARELOG#<key>` | `OP` | 예약·완료·충돌 상태 전이 | Identity |
| 제품 클라이언트 | 항목 없음 | — | 코드에 정한 목록에서 확인한다. 저장하지 않는다(매핑 명세 §1.5a) | 코드 변경(검수와 배포) |
| 감사 | `ACCT#<accountId>` | `AUDIT#<10자리 epoch 초>#<uuid>` | 계정별 시간순 | Identity |

- 기존 Dev AI 테이블 재사용 여부(후보): `dev-platform-identity`(이름은 통합 설계 §4.2 기준이며 코드에는 런타임 주입만 있다. `DevAiAuthProperties.java:101` `identity-table`, UNK-7) 재사용을 추천한다. 그룹을 키 prefix로 나누고 writer는 Identity Lambda 하나로 둔다.
- 트레이드오프: 테이블 단위 IAM 경계가 넓어진다(OAuth Lambda는 이 테이블 권한이 없어야 한다). 통합 설계 §4.1은 이를 이유로 별도 테이블을 추천했다. 제품 가입 saga나 제품 이용 자격이 많아지면 테이블을 나누는 편이 낫다. 전환 초기에는 재사용하고 IAM 경계가 필요해질 때 분리한다.
- 단일 writer 규칙(후보): 각 그룹의 쓰기 주체는 Identity Lambda 하나다. Carelog·Finance 서비스는 이 테이블에 직접 쓰지 않고 Identity API를 호출한다. 현재 Carelog 측 계정 쓰기 여부는 UNK-10(carelog-be, 범위 밖)다.
- GSI: 인증 판정에는 쓰지 않는다(Confluence 03 불변식, 최종 일관). 운영자 조회 등 실측 접근 패턴이 생길 때만 후보로 둔다. 초기 GSI는 없음(통합 설계 §4.2와 같음).
- TTL: 정리 전용이다. 만료·폐기 판정은 저장된 시각과 마커 비교로 한다(계약 §4, 통합 설계 §4.4).

### 8.2 API 호환성

| 엔드포인트 | 현재 응답(근거) | 현재 토큰 | 유지 기준 | 깨지는 지점 |
|---|---|---|---|---|
| `POST /api/v1/auth/login` | `ApiResponse<LoginResponse{accessToken, refreshToken}>` (`AuthController.java:52-56`, `dto/response/LoginResponse.java`) | access·refresh 모두 HMAC JWT, `sub=accountId`, access에 `organizationId`·`role`·`publicId` (`JwtTokenProvider.java:50-55`, refresh :64-67) | 응답 형태와 클레임 집합 유지 | 세션 모델을 바꾸면 "계정당 1행" 동작이 바뀐다(`TokenSessionJpaAdapter.replaceForAccount` :47-68). 로그인 응답의 Carelog 클레임 호출은 ECS 의존으로 남는다(`AuthServiceImpl.java:60`) |
| `POST /api/v1/auth/refresh` | `ApiResponse<TokenRefreshResponse{accessToken, refreshToken}>` (`AuthController.java:73-77`) | 회전마다 새 refresh JWT (`AuthTokenIssuanceService.java:45-55`) | 응답 형태 유지. 재사용 탐지를 넣으면 중복 제출 클라이언트가 세션을 잃을 수 있다 | 계약 §4.4 "grace 없음(DEC-105)"과 맞춰야 한다. 재사용 탐지 기준이 바뀌면 기존 클라이언트 동작이 바뀐다 |
| `POST /api/v1/auth/logout` | 본문 없음 (`AuthController.java:60`) | — | 차단 쓰기가 성공해야 성공(계약 §9) | **Gateway 호환 키 깨짐 위험**. `RedisTokenBlacklistAdapter`는 "Gateway-compatible blacklist key/value/TTL 계약"을 지킨다고 적혀 있다(`:11`, 쓰기 `:25`). Gateway가 `blacklist:<raw access token>` Redis 키를 읽는 것은 확인됨(platform-services `gateway-app/src/main/kotlin/com/ranikunlabs/platform/gateway/blacklist/RedisBlacklistService.kt:13`, 테스트 `gateway-app/src/test/kotlin/com/ranikunlabs/platform/gateway/filter/FinanceReferenceJwtVerifierTest.kt:203`). DynamoDB 마커로 바꾸기 전에 Gateway 검사 경로를 먼저 바꿔야 한다(계약 U-4, UNK-5) |
| Kakao 인증 (`AuthController.java:80-90`) | Kakao 응답 DTO | 같은 HMAC JWT | 형태 유지 | Dynamo 구현 없음(G-6) |
| Finance 참조 가입·로그인 (`FinanceReferenceAuthController.java:41`, `FinanceReferenceSignupController.java:40`) | `FinanceReferenceAccessTokenResponse{accessToken, tokenType, expiresAt}` | Finance 전용 JWT: `sub=accountId 문자열`, `iss`·`aud`는 설정값, `token_use=access`, 별도 서명 키 (`FinanceReferenceJwtAccessTokenIssuer.java:37-40`, `FinanceReferenceAccessService.java:61`) | 형태·클레임·서명 키 유지 | 서명 키가 Finance 설정에 따로 있다. 키 이전 시 Finance 검증 측 변경 필요 |
| Dev AI 인증 (`DevAiAuthController.java` 엔드포인트, 본문 `:178`) | `{accessToken, tokenType, expiresAt}` + refresh는 쿠키 | access JWT: `iss`·`aud`·`sub=accountId`·`jti`만, 수명 1800초 (`DevAiJwtAccessTokenIssuer.java:18,50-52`) | DEC-164·DEC-165·DEC-177 유지 | Dev AI 토큰에는 `organizationId`가 없어 Carelog 리소스 접근에 쓸 수 없다. 이 분리는 유지해야 한다 |
| 공유 가입 내부 API (`SharedSignupInternalController.java:43-61`) | 내부 전용 | — | 계약 §3.11 유지 | JDBC 의존(F12), 호출 측 계약 확인 필요(UNK-11) |
| Carelog 가입 (`CarelogRegistrationController.java:35`) | 가입 결과 | — | 상태 3종(PENDING·COMPLETED·CONFLICT) 유지 | Carelog 호출 saga(F10) |

요약: 세 경로(일반·Finance·Dev AI)는 **같은 `sub`(계정 UUID)**를 쓴다. 토큰 형식·서명 키·발급자는 각각 다르다. 통합 시 바꾸면 안 되는 것은 `sub`, 응답 `{accessToken, refreshToken}` 형태, Carelog용 클레임 3종, Gateway가 읽는 블랙리스트 키다.

### 8.3 공통 userId

현재 식별자(근거):
- 계정 UUID: `platform_accounts.id`(`PlatformAccountEntity.java:27`). 일반 access·refresh의 `sub`(`JwtTokenProvider.java:50,64`), Dev AI `sub`(`DevAiJwtAccessTokenIssuer.java:52`), Finance `sub`(`FinanceReferenceAccessService.java:61`)가 같은 값이다.
- Carelog 측 식별자: `organizationId`(테넌트), `publicId`(`CRMIdentityClaims.java`, Carelog 소유). 계정 UUID와 1:1 매핑이 필요하다. 매핑 출처는 Carelog 쪽 데이터(UNK-10).
- 외부 계정: `provider + providerSubject`(`V1` `external_identities`), 계정 UUID로 연결.
- Finance: 이름은 "opaque subject"이지만 실제 값은 계정 UUID 문자열이다(`FinanceReferenceAccessService.java:61`). 이 이름과 값의 차이는 문서상 위험이다. 나중에 실제로 opaque하게 바꾸면 Finance 검증이 깨진다.

통합 방안(후보):
- **A (추천)**: 계정 UUID를 유일 userId로 유지한다. Aurora UUID를 그대로 DynamoDB 키로 쓴다(재키잉 없음, 기존 토큰 `sub` 그대로 유효). 근거: 세 경로가 이미 같은 값을 쓴다. 버리는 것: 제품별 불투명 ID 분리(추가 보안 이득이 있으나 기존 `sub` 호환을 깬다).
- **B (추천 보조)**: 제품 연결 매핑 항목 `ACCT#<accountId>`/`PRODUCT_LINK#<product>`에 `organizationId`·`publicId` 같은 제품 측 식별자를 속성으로 둔다. 이용 자격은 넣지 않는다(계약 부록 R.2). Carelog ID를 키로 쓰지 않는다. 버리는 것: 제품 ID로 바로 조회하는 능력(필요하면 GSI 후보로 나중에 추가).
- **C (비추천, 후보에서 제외)**: 제품별 opaque `sub`. 기존 `sub`가 바뀌어 모든 제품 검증과 토큰 호환이 깨진다.

중복 계정 위험: Dev AI 계정(Dynamo)과 일반 계정(Aurora)이 같은 사람에게 따로 생겼을 수 있다. 판정 키는 이메일 HMAC이다. 병합 정책은 Owner 결정이다(UNK-1). 자동 병합은 후보로도 추천하지 않는다.

### 8.4 기존 계정·토큰 호환성

| 대상 | 이관 가능 여부 | 근거 | 재로그인 필요 범위(후보) |
|---|---|---|---|
| 비밀번호 해시 | 그대로 이관 가능(후보). 같은 BCrypt 인코더 빈을 쓴다 | `IdentityModuleConfiguration.java:36`(BCryptPasswordEncoder 기본 강도), `BcryptPasswordHashAdapter`가 같은 빈 사용. Aurora 행 샘플의 해시 접두(`$2a$` 등)와 강도는 **UNK-3** | 없음. 재해시하지 않는다. 해시 값을 로그·출력에 쓰지 않는다 |
| 로그인 ID | 그대로 이관 | `V1` `password_credentials_login_id_key UNIQUE` | 없음. 대소문자 정규화 차이는 확인 필요(UNK-3 계열) |
| 이메일 | 그대로 이관 + HMAC 인덱스 생성 | `PlatformAccountEntity.java:44`, Aurora에는 유일 제약이 없다 | 중복 이메일이 있으면 이관 전에 정리 필요(UNK-1). 이전 계정의 `verifiedAt`·`pendingExpiresAt` 규칙은 아래 §8.5 M2 필수 항목 |
| Access JWT | 서명 키를 그대로 쓰면 만료까지 유효 | `IdentityJwtProperties.secretKey`(`IdentityJwtProperties.java:12`) | 서명 키 교체 시 전원 재로그인. 키 교체는 별도 결정 |
| Refresh JWT(일반) | 옮기지 않음(확정, O-7) | 계약 부록 R.3 | 전원 전환 때 재로그인 1회. 이유: 원문 이관 자체가 노출 위험이다 |
| Dev AI refresh | 해당 없음 | Dynamo 원래 형식(무작위 토큰, 해시 저장) | 없음 |
| 계정 상태 | 1:1 매핑 후보 | `V4` `ACTIVE·INACTIVE·SUSPENDED·WITHDRAWN`, `V5` `dev_ai_access GRANTED·REVOKED` | 없음. `INACTIVE` 의미는 **UNK**(계약 U-8) |
| Carelog 가입 기록 | 미정. 추천은 옮기지 않음(매핑 명세 O-22) | `carelog_registration_operation`(V3) | `PENDING`이 있으면 전환 중단. 이관 중 쓰기 금지 |
| 공유 가입 상태 | 행이 있으면 이관(후보) | `shared_signup`(V6). V6 전 원본에는 테이블이 없다 | 진행 중 가입은 완료 또는 중단 후 이관(이관 중 쓰기 금지) |

### 8.5 데이터 이전·복구 계획 (계획만, 실행하지 않음)

03 문서(양방향 Migration)를 이 에픽에 맞춘 절차다. 실제 데이터 이전, DEV 쓰기, 운영 Cutover는 하지 않는다.

**0단계: 이전할 데이터가 있는지 먼저 센다**
- 읽기 전용 집계다. 실행은 Owner 승인 후에 한다. 이 문서 작성 시점에는 실행하지 않았다(NOT_RUN).
- 환경(DEV, PROD)마다 따로 센다. 한 환경의 결과를 다른 환경에 쓰지 않는다.
- 원본 스키마 버전을 먼저 기록한다(매핑 명세 §1.1a).
- 세는 대상은 `platform_accounts`, `password_credentials`, `external_identities`(provider별), `carelog_registration_operation`(상태별), `shared_signup`(상태별, 테이블이 있을 때)이다.
- `refresh_token`은 옮기지 않으므로 이전 대상으로 세지 않는다. `product_clients`도 코드에 정한 목록을 쓰므로 옮기지 않고 세지 않는다. 대신 실제 행을 코드 목록과 비교한다(T-08a, 매핑 명세 §1.5a).
- 출력은 건수만이다. 이메일·로그인 ID·해시 같은 값은 출력하지 않는다.

| 집계 결과 | 다음 행동 |
|---|---|
| 모두 0건 | 그 환경에는 추가로 적재하지 않는다. 기존 DynamoDB 항목은 지우지 않는다. M1~M4를 건너뛴다. 순서는 M5 확인(합성 데이터) → 쓰기 정지 뒤 다시 세어 0건 확인 → M6이다. 다시 센 결과가 0건이 아니면 M0부터 따른다 |
| 1건 이상 | 아래 M0~M7을 따른다 |
| 집계하지 못함 | UNKNOWN이다. 0건으로 보지 않고 멈춘다 |

적재 도구(Export·변환·Import)를 만들지 않아도 되는 것은 이전 대상인 모든 환경이 0건일 때뿐이다. 하나라도 1건 이상이거나 UNKNOWN이면 생략하지 않는다.

0건이어도 전환 뒤에는 DynamoDB에 새 데이터가 생긴다. 롤백을 보장하려면 역변환 검증(M5)과 아래 Rollback 조건은 그대로 필요하다.

**흐름(후보)**
1. M0 동결 조건(Owner 결정 O-10): Confluence 03은 상시 dual-write와 CDC를 제외했다. 따라서 Cutover 때는 짧은 쓰기 정지(아래 "쓰기 정지 전체 목록")나, 정지 후 `updated_at` 기준 변경분 재추출 중 하나가 필요하다.
2. M1 Export: Aurora identity 스키마에 읽기 전용 역할로 스냅샷을 뜬다. 원본의 실제 스키마 버전(V3~V6)을 기록하고, 없는 열과 테이블은 매핑 명세 §1.1a 규칙으로 읽는다. `refresh_token`은 추출하지 않는다(O-7). 덤프 파일은 비밀로 취급한다.
3. M2 Mapping: 버전 붙은 매핑 명세를 둔다. 항목은 source 테이블·컬럼, target 키, 타입·정밀도(`timestamp(6) with time zone` → epoch 초 Number(내림)와 `<속성>Micros` Number, 매핑 명세 §4.3), null·기본값, tenant, 관계·카디널리티, 삭제·tombstone(WITHDRAWN 등), 충돌 규칙, 알 수 없는 필드, 재시도 키다. **이메일 잠금 항목의 `verifiedAt`·`pendingExpiresAt` 처리 규칙은 필수 항목이다.** 이전 계정에 인증 근거(검증 시각)가 없으면 `verifiedAt`을 임의로 채우지 않는다. 이 경우 `legacyUnverified` 표식을 쓴다(O-12 확정, 계약 부록 R.1). 변환 불능·중복·고아 레코드는 **격리 목록**에 둔다. 조용히 버리지 않는다.
4. M3 Staging 적재: 운영 테이블과 분리된 staging 테이블에 idempotent 조건부 쓰기(`attribute_not_exists` 또는 버전 조건). 테이블별 키셋 체크포인트로 재시작한다.
5. M4 검증(아래 체크리스트). 실패하면 M3부터 재실행한다.
6. M5 역변환 round-trip: DynamoDB → 역 Export → 역 Mapping → Aurora staging → 같은 체크섬인지 확인한다. Cutover 후 새로 생긴 쓰기도 역변환할 수 있어야 한다(03 요구). 빈 Aurora에 넣는 경우와 기존 행을 갱신하는 경우를 모두 확인하고, 두 경우 모두 비밀번호 `credential_revision`이 일치해야 한다.
7. M6 Cutover(별도 Owner Gate, 이 에픽 범위 밖): 쓰기 정지(아래 전체 목록), 최종 변경분 처리, Identity writer를 DynamoDB로 전환, Aurora identity 쓰기 권한 회수, Aurora는 읽기 전용 보관.
8. M7 보관·제거: Aurora identity 스키마를 보관 기간 동안 읽기 전용으로 둔다. 제거는 별도 Gate다(통합 설계 §12 S6).

**쓰기 정지 전체 목록**

정지는 Aurora와 DynamoDB의 Identity 데이터를 바꾸는 모든 경로에 적용한다. 로그인·가입·refresh만 멈추면 정지가 아니다.

| 묶음 | 멈출 쓰기 |
|---|---|
| 세션 | 일반 로그인, Kakao 로그인, Finance 로그인, Dev AI 로그인, Google 로그인, refresh, 로그아웃 |
| 가입 | 일반 가입, Dev AI 가입, Google 가입, Finance 가입, Carelog 가입(예약·완료·충돌 기록), 공유 가입(예약·재발급·시작·완료) |
| 자격증명·이메일 | 비밀번호 변경, 이메일 인증 코드 요청, 이메일 인증 확인 |
| 계정 상태·자격 | 차단·해제, Dev AI 부여·회수, Dev AI 연결 해제, Finance 자격 부여·회수 |
| 운영 도구·작업 | Dev AI 부여·회수 CLI, 계정 상태 재조정 작업, DB에 직접 실행하는 변경 SQL(예: Flyway 마이그레이션 적용) |
| 짧은 수명 항목 | OAuth state, 동의 확인 토큰, 일회용 핸드오프, 로그인 실패·요청 제한 카운터 |

- 짧은 수명 항목은 옮기지 않는다. 위 요청이 멈추면 새로 생기지 않는다.
- 차단·회수는 정지 중에도 필요할 수 있다. 이때는 정지를 풀거나 전환을 중단하고 처리한 뒤 다시 추출한다. 추출본에 없는 차단·회수를 남긴 채 전환하지 않는다.
- 정지 확인: 이미 받은 요청이 끝난 뒤, 간격을 두고 두 번 센 건수와 최신 `updated_at`이 같아야 추출을 시작한다. `updated_at`이 없는 변경은 이 비교로 드러나지 않으므로 각 경로가 멈췄는지도 따로 확인한다.
- 새 쓰기 경로가 생기면 이 목록을 함께 고친다. 전환 직전에 코드와 다시 대조한다.

**검증 항목(03 기준 + 이 에픽)**
- 건수: 테이블 그룹별 행 수 = 항목 수(예외 격리 목록 제외).
- 키 집합 동일성: 계정 UUID, 로그인 ID, 이메일 HMAC 집합.
- 유일성·관계: 이메일·로그인 ID 중복 0. 자격·상태·세션이 계정 UUID에 연결됨.
- 이메일 잠금 보호: 이메일 가입과 Google 가입이 이전된 이메일 잠금을 가져가지 못하고, 이메일 인증 확인도 그 잠금을 거부함(계약 부록 R.1).
- 회수 유지: 이전 → 회수 → 역변환 → 재이전 뒤에도 회수된 Finance 자격이 거부됨(매핑 명세 §1.2b·§5).
- 시각: UTC 기준으로 epoch 초와 마이크로초를 각각 비교(매핑 명세 §4.3).
- tenant 격리: 제품 연결 항목의 `organizationId`가 원본과 같음.
- 삭제·만료: WITHDRAWN과 만료 세션이 살아나지 않음. TTL 삭제 지연을 판정에 쓰지 않음.
- canonical checksum: 항목별 정규화 JSON의 SHA-256 비교(휘발 필드 제외).
- 중복 실행: 같은 적재를 두 번 돌려도 쓰기 0건.
- 부분 실패 복구: 테이블 중간에 중단 후 체크포인트에서 재개해 결과가 같음.
- round-trip: M5 체크섬 일치.

**Rollback**
- M6 이전: 쓰기 경로가 바뀌지 않았으므로 기능 플래그를 끄면 끝(`store=jpa` 기본).
- M6 이후 DynamoDB에 쓰인 데이터: 역 Mapping(M5로 검증된 경로)으로 Aurora에 되돌린 뒤 writer를 되돌린다. 역 경로가 검증되지 않았다면 Rollback은 불가능하다. 이 조건을 Cutover Gate의 필수 항목으로 둔다.
- 되돌릴 때 반드시 하는 단계(순서대로):
  1. 쓰기를 멈춘다. 범위는 위 "쓰기 정지 전체 목록"과 같다.
  2. 미완료 회수(`REVOKE_PENDING#` 항목이 있고 `resolvedAt`이 없음)가 0건인지 확인한다. 남아 있으면 회수를 끝낸다. 끝내지 못하면 되돌리지 않는다.
  3. DynamoDB를 역변환해 Aurora에 반영한다. 역변환 뒤에 미완료 회수가 발견되면 회수를 끝낸 뒤 다시 역변환한다. 이미 Aurora에 있던 비밀번호 행을 갱신한 경우에도 `credential_revision`이 DynamoDB 값과 같은지 확인한다. V3 트리거가 해시 변경 때 이 값을 스스로 올리기 때문이다.
  4. 전환 이전의 Aurora 세션을 전부 무효화한다. 전환 뒤 DynamoDB 세션도 Aurora로 옮기지 않는다. 사용자는 다시 로그인한다(계약 부록 R.3과 같은 원칙).
  5. 판정을 대조한다. DynamoDB 판정이 거부하는 모든 계정 중 되돌린 뒤 Aurora에서 통과하는 계정이 0건이어야 한다.
     - 대상 판정은 계정 상태, Dev AI 자격, Finance 자격이다.
     - 거부에는 차단·비활성·회수뿐 아니라 상태 행 없음, 자격 항목 없음, 알 수 없는 값, 미완료 회수도 포함한다.
  6. 2~5를 모두 확인한 뒤에만 writer를 Aurora로 되돌리고 쓰기를 연다. 하나라도 확인하지 못하면 열지 않는다.
- 완료 조건: 확인하지 못한 항목이 하나라도 있으면 전체 결과는 실패다. 마커 처리 방식이 "확인 안 됨"인 실행은 사전 점검으로만 쓰고 성공으로 끝내지 않는다.
- 되돌릴 수 있는 마지막 시점: 아래 조건이 모두 참인 동안만 되돌릴 수 있다. 하나라도 깨지면 되돌리지 않고 앞으로 고친다.
  - 역변환이 검증됐다(M5).
  - Aurora identity 스키마와 데이터가 보관 중이다(M7 제거 전). 보관 기간은 미정이다(O-10).
  - Aurora에 V4·V5가 적용돼 있다(통합 설계 §7.4).
  - 미완료 회수(`REVOKE_PENDING#`)가 0건이다.
  - 테이블 밖 회수 목록이 있고 완전함이 확인됐다(계약 부록 R.2).
  - Aurora에 담을 곳이 없는 데이터를 어떻게 할지 정해져 있다. 비밀번호 없는 계정(O-20)과 V6이 없을 때의 공유 가입 항목이 해당한다.
  - 격리 계정을 어떻게 처리할지 정해져 있다(매핑 명세 O-23).
- 되돌릴 때 유실되는 값:
  - 모든 로그인 세션과 refresh.
  - 이메일 원문 표기. 정규화한 값만 남는다.
  - 회수 마커 `revokedAfter`·`mcpRevokedAfter`는 Aurora로 옮길 수 없다. 대응 열이 없다.
    - 그래서 되돌린 뒤에도 `account_status` 테이블과 두 마커를 지우거나 낮추지 않는다.
    - 테이블을 새로 만들었다면 모든 계정의 두 마커를 현재 시각 + O-2로 올린다. 기존 값이 더 크면 기존 값을 둔다. 마커를 올리려고 상태 행이 없는 계정의 행을 만들지는 않는다. 끝나기 전에는 트래픽을 열지 않는다(계약 §3.6 복원 절차와 같은 원칙).
  - 이메일 인증 시각 `verifiedAt`과 `legacyUnverified` 표식. Aurora에 대응 열이 없다.
  - Finance 자격의 `revokedAt`·`source`. 회수 사실은 회수 목록으로 지킨다.
  - 로그인 실패 카운터, 인증 코드, 감사 항목 등 옮기지 않는 항목(O-17).
  - 옮기지 않은 시각 열(O-21)과, 런타임 갱신 뒤 초 단위로만 남은 시각의 마이크로초(매핑 명세 §4.3).
- 회수된 Finance 자격: writer를 Aurora로 되돌리기 전에 기존 Aurora 자격 행이 판정에 쓰이지 않게 한다. 회수됐는데 통과하는 계정이 0건이어야 롤백 완료다(매핑 명세 §1.2b). 행 제거 실행은 별도 Owner 승인이다.
- 되돌릴 수 없는 것: Rollback 이전에 발급된 토큰의 만료 전 유효성(블랙리스트·마커 상태에 따라 다름).

**롤백 뒤에 생기거나 바뀌는 행의 표식 규칙**

되돌린 뒤에도 행은 계속 생기고 바뀐다. 다시 전환할 때 "회수한 적이 없는 행"과 "표식을 잃은 행"을 구분할 수 있어야 한다. 행만 보고 구분하지 못하면 거부한다.

| 행 | 규칙 | 표식이 없거나 모호할 때 |
|---|---|---|
| 보존한 상태 테이블의 행 | 두 마커를 그대로 둔다. 상태가 바뀌어도 낮추거나 지우지 않는다 | 테이블이 계속 보존됐음을 확인했으면 "마커 없음 = 회수한 적 없음"으로 읽는다. 확인하지 못했으면 거부한다 |
| 새로 만든 상태 테이블에 이미 있는 행 | 두 마커를 현재 시각 + O-2로 올린다. 기존 값이 더 크면 기존 값을 둔다 | 하나라도 없으면 올리기가 끝나지 않은 것이다. 거부한다 |
| 새로 만든 상태 테이블에서, 계정과 상태 행을 같은 트랜잭션으로 처음 만드는 행 | 두 마커를 0으로 함께 쓴다. 새 계정이라 이전 토큰이 있을 수 없다. 0은 "규칙대로 썼고 회수한 적 없음"이라는 뜻이다 | 두 마커 중 하나라도 없으면 거부한다. 0과 속성 없음은 다르다 |
| 새로 만든 상태 테이블에서, 이미 있던 계정에 나중에 만드는 행 | 행을 만드는 같은 조건부 쓰기에서 두 마커를 현재 시각 + O-2로 함께 쓴다 | 두 마커 중 하나라도 없으면 거부한다 |
| Aurora에서 다시 옮기는 이메일 잠금 | `legacyUnverified = true`를 쓴다. `verifiedAt`·`pendingExpiresAt`은 쓰지 않는다(계약 부록 R.1) | 표식이 없거나 두 속성과 함께 있으면 중단한다 |
| DynamoDB에 남아 있던 이메일 잠금 | 덮어쓰지 않는다 | 다시 옮길 잠금과 다르면 중단한다. 인증을 마친 잠금을 이어 쓸지는 미정이다 |

- 위 표의 거부는 재전환 도구와 트래픽을 열기 전 점검에 적용한다. 실행 중 판정은 바꾸지 않고 인증 계약(§3.3·§3.10, 재조정은 §3.6)을 따른다.
- 마커 0은 계약의 비교식과 맞는다. 생성 시각이 마커보다 커야 통과하므로 0이면 이 항은 항상 참이다.
- 상태 행은 `version`·`accountStatus`·`devAiAccess`를 비교한다. 다르면 덮어쓰지 않고 격리한다(매핑 명세 §4.2). 마커는 비교하지 않고 기존 값을 유지한다.
- 다시 전환하기 전에 이전 DynamoDB 세션을 모두 무효화한다. 사용자는 다시 로그인한다(계약 부록 R.3과 같은 방향).
- 표식을 추정해서 채우지 않는다. 계정이 만들어진 시각이나 상태 값만으로 회수 여부를 판단하지 않는다.
- 상태 테이블을 보존했는지, 새로 만들었는지와 만든 시각을 전환 기록에 남긴다. 기록이 없으면 "확인 안 됨"이다.
- 전환 전 필수: 위 규칙이 행을 만드는 모든 경로와 재전환 도구에 반영되고, 표식이 없거나 모호한 합성 데이터가 거부되는 시험을 통과해야 한다. 끝나기 전에는 상태 테이블을 새로 만드는 방식으로 되돌리거나 다시 전환하지 않는다.

**RPO/RTO 후보(Owner 확정 대상)**
- RPO 후보: 쓰기 정지 구간 동안 손실 0, 그 밖의 백업 복구 기준으로 DynamoDB PITR 후보 5분(AWS 공식 PITR 지원 범위와 보관 기간은 재확인 필요, NOT_RUN).
- RTO 후보: 인증 중단 허용 시간을 Owner가 정한다. 후보는 60분(재배포 + 테이블 복구 + 검증). 근거는 없고 추정이다.
- 백업: DynamoDB PITR 활성화(후보, 비용 증가 있음), Cutover 직전 Aurora 스냅샷(후보).
- 복구 시 개인정보 재활성화 방지: RPL-535가 요구하는 가드를 복구 절차에 포함한다(WITHDRAWN·폐기 상태가 복구 후에도 유지).

### 8.6 하위 작업 분할과 완료 조건(DoD)

승인 열 기준: "구현 가능"은 **DEC-171 시점 변경 기록(hfd#126) 병합 및 구현 범위 승인 후**, 승인된 에픽 브랜치 안에서 진행 가능하다는 뜻이다. "Owner Gate"는 별도 승인이 필요하다. 실제 제품 인증·보안 변경은 병합 시 Owner 확인 대상이다(CLAUDE 기준 고정 목록).

| ID | 제목 | 저장소 | 범위 | 완료 조건(DoD) | 의존 | 승인 |
|---|---|---|---|---|---|---|
| T-01 (U-1) | 일반 경로 포트 Bean 노출 | platform-services | `store=dynamodb`에서 가입·자격·상태 포트 Bean | 기동 테스트 PASS(관계형 플래그 제외). `store=jpa` 기동 결과 불변 | O-1, O-2 | 구현 가능 |
| T-02 (U-2) | 상태 읽기 Dynamo 어댑터 | platform-services | `AccountStatusPort` ConsistentRead | 계약 §3.2 시험 PASS(행 없음·미지 값 거부) | T-01 | 구현 가능 |
| T-03 (U-3) | refresh 세션 Dynamo 어댑터 | platform-services | 회전·재사용 탐지·원문 미저장 | 회전 1회, 재사용 시 family 폐기, 동시 회전 패자 처리 시험 PASS | O-3, O-7 | 구현 가능 (세션 모델 확정 후) |
| T-04 (U-4) | 일반 가입 연결 | platform-services | 이메일·로그인 ID 중복 시험 | 동시 가입 50건 → 1건 성공 | T-01, O-4 | 구현 가능 |
| T-05 (U-5) | 자격 확인·잠금 연결 | platform-services | 응답 하한, 실패 카운터 | 없는 ID와 틀린 비번 응답 동일, 상한 후 잠금 | T-01, O-5 | 구현 가능 |
| T-06 (U-6) | 로그아웃·차단 마커 | platform-services, Gateway | 마커 기반 회수 + Gateway 블랙리스트 호환. Finance Gateway 검증 경로(`FinanceReferenceJwtVerifierTest.kt:203`)를 범위에 포함 | 계약 §9 순서 시험. Gateway 검사 경로 변경 후에만 Redis 제거 | O-3, UNK-5 | Gateway 변경 Owner 확인 |
| T-07 (U-7) | Kakao·비밀번호 변경 Dynamo 어댑터 | platform-services | `EXT#`, `CRED#` 갱신 | 유일성·역참조 일치, 변경 시 세션 회수 | T-01, O-8 | 구현 가능 |
| T-08a (U-8a) | 제품 클라이언트를 코드 목록으로 확인 | platform-services | 코드에 정한 목록을 쓰고 저장하지 않는다(매핑 명세 §1.5a) | 검증 함수 결과 동일. 실제 행과 코드 목록의 차이 0 | O-8 | 실제 행 조회는 Owner 승인 후 |
| T-08b (U-8b) | Finance 가입 연결 | platform-services, finance 저장소 | Finance 가입 흐름 | Finance 계약 시험 PASS | O-2 | Owner 결정 후 |
| T-08c (U-8c) | Carelog 가입 saga·shared signup | platform-services, carelog-be | saga 상태 전이, 멱등 | 상태 3종 시험 PASS | O-2, O-6 | Owner 결정 후 |
| T-09 (U-9) | JPA↔Dynamo 포트 동등성 시험 | platform-services | `IdentityPortContractTest` 확장 | 같은 입력 같은 판정, 불일치 0 | T-01 이후 | 구현 가능 |
| T-10 (U-10) | Identity Lambda 호스트 | platform-services | 핸들러, SnapStart 초기화 | 콜드 기동이 DB 없이 완료 | O-1 | 구현 가능(DEV 리소스는 Owner Gate) |
| T-11 (U-11) | 죽은 코드 정리 | platform-services | `DynamoGrantPendingAdapter` 등 | 미배선 확인 후 삭제 | T-09, O-9 | 구현 가능 |
| V-01 | 매핑 명세 문서 | harness-foundation-docs | §8.5 항목 구체화 ([매핑 명세 초안](identity-dynamodb-mapping-spec.md)) | 리뷰 가능한 명세, 격리 규칙 포함 | O-2 | 문서 구현 가능 |
| V-02 | Export·검증 도구(읽기 전용) | platform-services | 스냅샷 읽기와 체크섬 비교 | V3 원본과 V6 원본을 모두 로컬 합성 데이터로 PASS. 실제 데이터 실행 없음. 이전 대상 모든 환경의 0단계 집계가 0건일 때만 적재 도구를 생략한다(UNKNOWN이 있으면 생략하지 않음). 역변환 검증은 생략하지 않는다 | V-01 | 구현 가능(실행은 Owner Gate) |
| V-03 | staging 테이블·IAM | platform-infra | 테이블 생성 정의만 | 계획만. 생성은 운영 세션 한 곳만(DEC-085, RPL-400) | O-1 | Owner Gate |
| V-04 | PITR·백업 계획 | platform-infra | 보관 기간·비용 | 계획 문서. 실제 활성화는 Owner Gate | O-10 | Owner Gate |
| V-05 | 계약 개정 | harness-foundation-docs | 계약 §3.2, §3.10 등 | 독립 검수 MAJOR 0, 병합 후에만 코드가 의존 | O-2 | Owner 확인 |

### 8.7 통합 검증 기준과 에픽 수명

**에픽→dev 병합 전 기준(모두 충족해야 함)**
- 하위 PR이 DoD를 충족하고 에픽에 병합되어 있다.
- T-09 동등성 시험이 같은 HEAD에서 PASS.
- `store=jpa` 회귀 시험 PASS(기존 동작 불변).
- 불변식 시험 PASS: 이메일 유일성 동시성, refresh 재사용 탐지, 차단 후 refresh·토큰 거부.
- 토큰 호환 시험 PASS: 기존 access JWT가 Gateway 검증을 통과(키 불변일 때).
- 계약 개정 PR이 병합되었거나, 코드가 의존하는 계약 조항이 현행과 일치.
- 독립 검수 결과가 에픽 HEAD에 고정되어 있고 MAJOR 0.
- DEV 공유 환경과 운영 변경이 없다는 증거(리소스 목록 변화 없음).
- 출시 경로(Dev AI V0.1) 시험이 그대로 PASS.

**dev 병합 주기**
- dev의 변경을 에픽에 정기적으로 merge한다(후보: 주 1회 또는 dev 릴리스 전). 이것이 Drift를 줄인다. 에픽 브랜치는 rebase나 force push로 바꾸지 않는다(공유 브랜치 규칙).
- dev를 합칠 때 다음 규칙을 유지한다. dev에서 새로 들어온 쓰기 경로에도 적용한다.
  - `legacyUnverified` 표식이 있는 이메일은 새 가입·이메일 인증 확인·계정 연결이 인수하지 않는다(매핑 명세 §1.3a).
  - 계정 상태 항목의 `updatedAt`을 바꾸는 모든 쓰기는 옛 `updatedAtMicros`를 지운다(매핑 명세 §4.3).
  - 감사 기록 키는 공용 형식 `AUDIT#<10자리 epoch 초>#<uuid>`를 쓴다(`DynamoAuditKeys`, 매핑 명세 §1.6).
- 에픽→dev 병합은 V0.1 출시 뒤 별도 승인이다.

**수명 관리(후보)**
- 최대 수명: 출시 후 2주, 또는 착수 후 6주 중 이른 쪽.
- 중단 조건: V0.1 출시가 에픽 변경 때문에 막힌다. Owner 결정 O-2가 2주 안에 정해지지 않는다. dev와의 충돌이 identity 모듈에서 해소되지 않은 채 2회 연속 merge에 실패한다. 불변식 시험 실패가 한 스프린트 넘게 열려 있다.
- 열린 PR 상한: 워크스트림당 3개 이하(저장소 규칙). 같은 공유 파일을 고치는 PR은 동시에 1개.

### 8.8 출시 후 재사용 체크리스트

- [ ] 에픽 HEAD SHA가 고정되어 있고, 출시 이후 Delta 검수 대상은 출시 뒤 변경분만이다.
- [ ] 계약 개정 PR이 병합되었다(DEC-151 예정 대체 항목 기록 포함).
- [ ] Owner 결정 O-1~O-11이 DEC 기록으로 확정되었다(후보 상태 해제).
- [ ] dev 병합 직전 통합 검증 기준을 같은 HEAD에서 다시 실행했다(옛 증거 재사용 금지).
- [ ] 0단계 집계 결과(환경별)가 기록되었다. 0건인 환경은 M1~M4를 해당 없음으로 적고, 쓰기 정지 뒤 다시 센 0건도 기록한다. UNKNOWN인 환경은 0건으로 적지 않는다.
- [ ] 새 이메일 정규화 규칙을 배포하기 전에 환경별로 저장된 `owner_hmac` 행이 있는지 확인했다(매핑 명세 §4.1). UNKNOWN인 환경에는 배포하지 않는다.
- [ ] 쓰기 정지 전체 목록을 전환 직전 코드와 대조했다.
- [ ] M1~M5 리허설을 합성 데이터의 staging에서 수행했다(운영 데이터 없음).
- [ ] PITR 활성화와 복구 리허설을 마쳤다. RPO·RTO를 Owner가 확정했다.
- [ ] Gateway 블랙리스트 호환을 확인했다(T-06).
- [ ] RPL-535 복구 가드가 절차에 들어갔다.
- [ ] Cutover Owner Gate 문서와 Rollback 런북이 있다. Rollback 역경로가 M5에서 검증되었다. 미완료 회수 0건, 세션 무효화, 판정 대조 0건이 런북의 필수 단계다.
- [ ] 롤백 뒤에 생기거나 바뀌는 행의 표식 규칙(§8.5)이 반영되고 거부 시험을 통과했다.
- [ ] 격리 계정 처리(매핑 명세 O-23)를 정했고 그 조건을 충족했다.
- [ ] 이 체크리스트 단계에서 삭제는 하지 않았다(제거는 별도 Gate).

### 8.9 보강 근거 요약

- 코드(711993de): `identity/` 하위 파일과 줄 번호는 본문 각 항목에 있다.
- Confluence(2026-12-19 Main 조회): 03(page 51904513, v2), 05(page 51970049, v3). PROPOSED.
- 결정: DEC-151, DEC-164·165·167·177(Dev AI 토큰·쿠키·HMAC·발급자), DEC-171(시점 충돌), DEC-176(GRANT_PENDING 폐기).
- 이 보강이 하지 않은 것: 실행, 데이터 조회, AWS 조회, 기존 본문 수정.
