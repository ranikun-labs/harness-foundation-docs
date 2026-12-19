# Identity 인증 정본 DynamoDB 전환 — 현황·갭 분석과 단계 2 구현 단위 (RPL-559)

- Status: Draft (설계 초안. 계약 개정 아님. 구현·배포·Migration·Cutover 승인 아님)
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
5. **시간 조건 충돌.** DEC-171은 "Dev AI V0.1 출시 이후, 지금은 상세 설계·구현·Migration·Cutover를 시작하지 않는다"라고 정했다. 이 문서는 설계 초안이며 구현 착수가 아니다. 단계 2 착수 전에 Owner가 시점을 확정해야 한다(§5 O-1).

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
| G-3 | 이메일 유일성 | Aurora: `platform_accounts.primary_email`에 **제약 없음**(`V1` `:4-11`, `PlatformAccountEntity.java:44`). 로그인 ID만 UNIQUE | `EMAIL#<normalized>/OWNER` 잠금 + `attribute_not_exists` 조건(Dynamo 설계) | 이메일은 계정 간 유일(Dynamo 쪽 규칙). Aurora는 이 불변식이 없었다 | **높음**. Aurora 데이터에 같은 이메일이 여러 계정에 있으면 이관 시 충돌한다. 데이터 존재 여부는 UNKNOWN(U-3) |
| G-4 | 계정 상태 원장(차단·정지·탈퇴·권한 부여) | Aurora 행 잠금(`JpaAccountStatusLedgerAdapter.java:17`) | `account-status` 단일 항목 조건부 쓰기(`version = :readV`), 마커 단조 증가 | 전이는 한 곳에서만. version 단조. 마커 단독 갱신은 version 불요(계약 §3.2 개정 블록) | 중간. 일반 경로 원장 Bean이 없다(CLI opt-in만) |
| G-5 | 로그인 잠금(실패 횟수 제한) | Aurora에 없음(`IdentityCredentialAdapter.java:40-56`에 카운터 없음). Dev AI는 `LOGINFAIL` 카운터 있음 | `ACCT#<id>/LOGINFAIL`, 익명 카운터 키(HMAC) | 존재 여부 누설 방지 응답 하한 | 중간. 일반 경로에 잠금을 넣으면 동작 변화. 빼면 Dev AI와 불일치 |
| G-6 | 외부 계정(Kakao) | Aurora `external_identities` UNIQUE(provider, subject) | `EXT#<provider>#<subject>/OWNER` + 역참조 `ACCT#<id>/EXT#...` | provider·subject 유일. 계정 존재 조건 | 중간. Google은 이미 있음 |
| G-7 | 비밀번호 변경 | Aurora `password_credentials`, `credential_revision` (F3) | `ACCT#<id>/CRED#PASSWORD` 조건부 Update(`credentialRevision` 조건). 세션 회수 마커 동반 | 변경 후 기존 세션 회수 | 중간. Dynamo 구현 없음 |
| G-8 | 제품 클라이언트 검증 | Aurora `product_clients`(시드 2행) | 설정 항목(예: `PRODUCT#CLIENT/<clientId>` 또는 설정 파일). 읽기 전용 | `client_id` 형식, product·channel 허용값 | 낮음. 키 형식과 시드 이전 방법 결정 필요 |
| G-9 | Carelog 가입 saga | Aurora `carelog_registration_operation`(상태 PENDING/COMPLETED/CONFLICT) | 가입 예약 항목 + 완료 조건부 Update. 외부 Carelog 호출 전후 상태 | 한 계정당 예약 1개. 충돌은 CONFLICT로 고정 | 높음. Carelog 제품 데이터 의존(F14). 범위 결정 전 착수 불가 |
| G-10 | Finance 참조 가입 | Aurora 계정 + 가입 여부(F11) | 제품 등록 항목 `ACCT#<id>/ENT#FINANCE` 류(통합 설계 §4.2 `ENT#<product>` 재사용) | 제품 가입 여부 단조. 계정 상태 ACTIVE 조건 | 높음. Finance 제품 DB와 정합성 |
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
| U-8 | 제품 클라이언트 설정 이전과 Carelog·Finance·shared signup 가입 흐름 | O-2, O-6, O-8 | 범위 결정에 따라 개별 PR. 각 흐름의 계약 시험 통과 |
| U-9 | JPA↔Dynamo 포트 동등성 시험(`IdentityPortContractTest` 확장) | U-1 이후 | 같은 입력에 같은 판정. 불일치 0 |
| U-10 | Identity Lambda 진입점(G-13)과 SnapStart 초기화 | O-1 | 콜드 기동이 DB 연결 없이 완료. 측정은 실제 인증 API 기준(통합 설계 §12.1) |
| U-11 | 죽은 코드 정리(`DynamoGrantPendingAdapter` 등) | O-9 | 미배선 확인 후 삭제. 별도 PR |

단계 3(round-trip)과 단계 4(Cutover)는 이 표에 넣지 않는다. 통합 설계 §12(S5·S6)과 Owner Gate를 따른다.

## 5. 모르는 것(UNKNOWN)과 Owner 결정 필요 항목

### 5.1 Owner 결정 (추천 1개 + 버리는 것)

| # | 결정 | 추천 | 버리는 것 |
|---|---|---|---|
| O-1 | 시점: DEC-171이 "출시 후"로 정한 상세 설계·구현을 이 epic에서 지금 시작하는가 | 설계 초안까지만 지금. 구현(U-1 이후)은 Dev AI V0.1 출시 조건 확인 후 승인 | 출시 전 병목 해소 속도 |
| O-2 | 범위: Identity만(DEC-151) 또는 Finance·Carelog 계정까지(DEC-171) | Identity 일반 경로까지를 단계 2 범위로. Carelog·Finance 가입은 별도 epic | 전체 SSOT 통합의 한 번에 끝내기 |
| O-3 | refresh 세션 모델: 계정당 1개 또는 family | family(재사용 탐지 있음). 보안 불변식 유지 | 일반 로그인 1기기 제한 동작 |
| O-4 | 이메일 유일성 정책을 일반 계정에도 적용할지 | 적용(EMAIL# 잠금). 중복 데이터는 이관 전 정리 | 기존 계정의 중복 이메일 허용 |
| O-5 | 일반 로그인에 실패 잠금을 넣을지 | 넣는다(Dev AI와 동일 정책). 응답 하한 포함 | 기존 일반 로그인 동작 유지 |
| O-6 | 로그인 응답의 Carelog 클레임 호출을 유지할지 | Identity 범위에서는 유지하고 "Carelog ECS 의존"을 명시 예외로 둔다 | 인증 경로의 완전 독립 |
| O-7 | 기존 사용자의 refresh 세션 이전 방식 | 재로그인 1회(평문 원문 이전 금지). 통합 설계 D-6과 같음 | 무중단 세션 유지 |
| O-8 | Kakao·비밀번호 변경·제품 클라이언트 이전의 단계 배치 | U-7·U-8을 단계 2 안에 두되 PR 분리 | 한 번에 전부 옮기기 |
| O-9 | `DynamoGrantPendingAdapter`(DEC-176 폐기 대상) 삭제 시점 | U-11로 별도 정리 | 즉시 삭제의 단순함 |
| O-10 | Aurora 데이터 보존 기간과 Cutover 롤백 기준 | 통합 설계 §12 S5 Owner Gate 그대로 | — |
| O-11 | "기존 Upstash" 위치(통합 설계 D-5) | Owner가 위치 1줄 제공 | — |

### 5.2 UNKNOWN (추측하지 않음)

| # | 항목 | 왜 중요한가 | 확인 방법 |
|---|---|---|---|
| UNK-1 | 운영·DEV Aurora에 같은 이메일을 가진 계정이 있는가 | G-3 이관 충돌 | 읽기 전용 집계(Owner 승인 후) |
| UNK-2 | 운영 데이터 규모(계정 수, refresh 행 수) | 이관 시간·비용 | 같은 방식 |
| UNK-3 | Aurora 비밀번호 해시(BCrypt 파라미터)와 Dynamo 쪽 `PasswordEncoder` 설정이 같은가 | 해시 그대로 이전 가능 여부 | 두 설정 비교(코드 확인 가능, 이번 조사에서는 미확인) |
| UNK-4 | 실제 DEV에서 `/api/v1/auth/**`를 처리하는 곳이 platform-core인지 carelog-be인지(계약 U-1) | 구현 대상 판정 | DEV 라우팅 확인. carelog-be 인증 코드 비교는 이번 범위 밖(NOT_RUN) |
| UNK-5 | Redis blacklist 지속성과 재시작 시 유지 여부(계약 U-4) | G-12 | Redis 설정 확인 |
| UNK-6 | Identity Lambda 진입점이 어느 저장소·브랜치에 있는가(RPL-536 측정 코드 위치) | G-13 | platform-infra·RPL-536 브랜치 확인(이번 범위 밖) |
| UNK-7 | `identity-table`·`account-status-table`의 실제 테이블 이름과 Terraform 정의(통합 설계 §4.2 `dev-platform-identity`) | 키·IAM 검증 | platform-infra 읽기(이번 범위 밖, NOT_RUN) |
| UNK-8 | 기존 `shared_signup` 운영 행 존재 여부 | G-11 | 읽기 전용 집계 |
| UNK-9 | 계약 §3.11.9의 Owner 미정 항목 | G-11 | 계약 문서 확인 |

### 5.3 시험 기준 검증 상태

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
