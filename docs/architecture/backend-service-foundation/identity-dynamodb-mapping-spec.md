# 공통 Identity DynamoDB 이전 매핑 명세 초안 (RPL-559 V-01)

- Status: Draft 후보 (RPL-559 V-01). 계약 개정·구현·Migration 승인 아님.
- 상위 설계: [identity-dynamodb-full-migration.md](identity-dynamodb-full-migration.md) §8.1(데이터 모델)·§8.3(공통 userId)·§8.4(기존 계정·토큰)·§8.5(이전 계획)·§8.6 V-01.
- 근거 기준: `ranikun-labs/platform-services` `origin/dev` **711993d**. Aurora 원천은 `platform-core/identity/src/main/resources/db/migration/V1~V6`, Dynamo 대상은 `platform-core/identity/src/main/java/com/ranikunlabs/platform/identity/adapter/dynamodb/`다. 아래 `adapter/dynamodb/`는 이 경로의 약칭이다.
- 확인 방식: 읽기 전용 정적 분석. 실제 AWS·DB 조회, 데이터 실행, 테스트 실행 없음(NOT_RUN).

## 0. 결론 요약

- Aurora 스키마 7개 테이블(V1~V6 누적)을 DynamoDB 아이템 약 12개 종류로 옮긴다. 계정 UUID 하나가 모든 항목의 중심이다.
- 세 제품(Finance, Carelog, Dev AI)은 같은 계정 UUID를 `sub`로 쓴다. 제품 구분은 키 접두와 제품 열로 한다. 계정 자체를 제품별로 나누지 않는다.
- 이메일 잠금 키는 `<keyId>#HMAC` 형식만 쓴다. 정규화는 런타임 EMAIL# 키 생성과 같은 규칙(trim + NFC + 소문자, §4.1 규칙 C)을 쓴다. 평문 `EMAIL#` 키는 만들지 않는다.
- 이전 계정의 미인증 이메일 잠금은 지금의 인수 조건으로는 기간과 무관하게 탈취될 수 있다(Google 경로). 그래서 잠금 표식 검사를 넣는 코드 변경을 이전 실행의 선행 조건으로 둔다(§1.3a, O-12).
- 다음이 확정되기 전에는 이전 스크립트를 만들면 안 된다. 이메일 정규화 규칙(O-15), `createdAt` 타입(O-14), 이전 잠금 표식(O-12)이다. 모두 §6에 있다.
- refresh 세션은 원문을 옮기지 않는다. 추천은 재로그인 1회다(O-7, 기존 결정 후보 그대로).

## 1. Aurora → DynamoDB 매핑 표

### 1.1 계정 프로필·상태 (공통 계정)

| Aurora 원천 (출처) | DynamoDB 대상 | 제품 | 변환 | 비고 |
|---|---|---|---|---|
| `platform_accounts.id` (V1:5) | `identity` 테이블 `pk=ACCT#<id>`, `sk=PROFILE` (`DynamoAccountProfileMapper.java:58-62`) | 공통 | UUID 소문자 정규 형식 유지. 다른 형식은 격리 | 계정 UUID는 `sub`와 같은 값(설계 §8.3 A) |
| `platform_accounts.primary_email` (V1:7) | `PROFILE.primaryEmail` (`DynamoAccountRegistrationAdapter.java:105`) | 공통 | 정규화는 §4.1 규칙 C(런타임과 같은 규칙). NULL이면 격리 | 평문 PII. Aurora에 유일 제약 없음(UNK-1) |
| `platform_accounts.created_at` (V1:8) | `PROFILE.createdAt` | 공통 | 타입은 O-14 확정 후 적용. Mapper는 ISO 문자열, 등록 어댑터는 숫자 사용 | 두 쓰기 경로가 충돌(§6 O-14) |
| `platform_accounts.updated_at` (V1:9) | 상태 항목 `updatedAt` (`DynamoAccountStatusStoreAdapter.java:135`의 `now`와 같은 단위) | 공통 | timestamptz → epoch 초 숫자(상태 항목 기준) | 단위가 두 경로에서 다를 수 있음(UNK-G) |
| `platform_accounts.status` `ACTIVE·INACTIVE·SUSPENDED·WITHDRAWN` (V1:6, V4:6-8) | 상태 테이블 `accountId`(키), `accountStatus` (`DynamoAccountRegistrationAdapter.java:119`, Google `:122`) | 공통 | 1:1. `INACTIVE`는 가입 직후 값(등록 경로). `SUSPENDED`는 활성화 조건에 쓰이므로 Dynamo 값 집합에 있다(`DynamoAccountStatusMirrorAdapter.java:144-155`). `WITHDRAWN` 대응은 코드 근거 없음 | WITHDRAWN 대응 미확인(UNK-E). WITHDRAWN 복원 금지(RPL-535) |
| `platform_accounts.version` (V4:4, 기본 0) | 상태 항목 `version` (`DynamoAccountStatusStoreAdapter.java:36`) | 공통 | 정수 그대로. 기본 0 행도 그대로 이관 | 등록 경로는 1로 시작(`:120`). 0과 1 의미 차이 확인 필요(UNK-E) |
| `platform_accounts.dev_ai_access` `GRANTED·REVOKED`·NULL (V5:6-9) | 상태 항목 `devAiAccess` (`DynamoRefreshTokenAdapter.java:385`, `DevAiAccessService.java:35`) | Dev AI | NULL은 속성 없음으로 둔다(= 미부여, 모든 검사에서 거부). 값은 그대로 | 제품 열은 Dev AI지만 계정 행에 붙는다 |
| 상태 마커 `revokedAfter`·`mcpRevokedAfter` | 상태 항목 `revokedAfter`, `mcpRevokedAfter` (`DynamoRefreshTokenAdapter.java:386`) | Dev AI | Aurora 원천 없음. 이관 시 값 없음 = 마커 없음 | 이관 후 새 값으로만 쓴다 |

### 1.2 자격·로그인·외부 계정

| Aurora 원천 (출처) | DynamoDB 대상 | 제품 | 변환 | 비고 |
|---|---|---|---|---|
| `password_credentials.account_id` (V1:15) | `pk=ACCT#<id>`, `sk=CRED#PASSWORD` (`DynamoAccountRegistrationAdapter.java:111`) | 공통 | 키 변환만 | 설계 §8.1 "비밀번호 자격" |
| `password_credentials.login_id` (V1:16, UNIQUE V1:21) | `CRED#PASSWORD.loginId` 와 `pk=LOGIN#<loginId>`, `sk=OWNER`, `accountId` (`:99-100`) | 공통 | 원문 그대로. 정규화 규칙 없음(Dynamo는 완전 일치 비교, `DynamoCredentialAdapter.java:113`) | Aurora 정규화 규칙 확인 필요(UNK-B). 대소문자 차이가 있으면 이관 실패 |
| `password_credentials.password_hash` (V1:17) | `CRED#PASSWORD.passwordHash` (`:113`) | 공통 | 해시 문자열 그대로 옮긴다(재해시 금지). 로그·리포트·샘플 출력 금지 | BCrypt 파라미터 일치는 UNK-3 |
| `password_credentials.credential_revision` (V3:2, 기본 0, 트리거로 증가 V3:4-13) | `CRED#PASSWORD.credentialRevision` (`:114`, 등록 시 1) | 공통 | 정수 그대로 | 기본 0 행의 값 의미(등록 시 1과 다름) 확인 필요. 값 0을 그대로 옮긴다 |
| `password_credentials.created_at`·`updated_at` (V1:18-19) | 대상 속성 없음 | 공통 | 옮기지 않음 | 감사 필요 시 `AUDIT#` 항목으로 대체 검토 |
| `external_identities.account_id` (V1:35) | 역참조 `pk=ACCT#<id>`, `sk=EXT#<provider>#<subject>`, `linkedAt` (`DynamoGoogleAccountAdapter.java:117`) | 공통(Dev AI 구글 로그인 경로 포함) | 키 변환 | `linkedAt`에 옮길 값은 Aurora에 대응 컬럼이 없어 `created_at`을 쓸지 정한다(추천: `created_at`, 결정 전 NOT_RUN) |
| `external_identities.provider`·`provider_subject` (V1:36-37, UNIQUE V1:42) | `pk=EXT#<provider>#<subject>`, `sk=OWNER`, `accountId`, `createdAt` (`:106`) | 공통 | 접두는 `EXT#<provider>#`. Google 코드는 `EXT#google#`로 고정(`:34`) | provider 값 범위(varchar 50)가 코드 고정값보다 넓음. 값 목록 확인 필요 |
| `external_identities.email_snapshot` (V1:38) | Dynamo 대상 없음 | 공통 | 옮기지 않음(격리 목록 아님, 감사 값으로만 쓰였음) | 이 값으로 로그인 판정하지 않는다 |
| `external_identities.id` (V1:27-34, 순번) | 대상 없음 | 공통 | 옮기지 않음. Dynamo는 키로 식별 | |

### 1.3 이메일 잠금 (공통, 가장 민감)

| Aurora 원천 | DynamoDB 대상 | 제품 | 변환 | 비고 |
|---|---|---|---|---|
| `platform_accounts.primary_email` 전체 | `pk=EMAIL#<keyId>#<hex(HMAC-SHA256("email-index\0" + 정규화 이메일))>`, `sk=OWNER`, `accountId`, `verifiedAt`, `pendingExpiresAt`, `schemaVersion` (`adapter/devai/HmacEmailIndexKeyer.java:31`, `DynamoAccountRegistrationAdapter.java:90-93`) | 공통 | HMAC 생성자만 쓴다. 등록 어댑터의 기본 생성자는 평문 `PLAINTEXT_LEGACY`를 쓰므로(`DynamoAccountRegistrationAdapter.java:43,53`) 이전·런타임 모두 HMAC 생성자만 쓴다. 키 값은 명세에 적지 않는다 | 인증 근거 없는 이전 계정은 §1.3a의 표식 규칙을 따른다. `verifiedAt`을 임의로 채우지 않는다 |

#### 1.3a 넘겨받을 수 없는 잠금 값 규칙 (선행 조건)

- 등록 경로 인수 조건(`DynamoAccountRegistrationAdapter.java:94`): 항목이 없거나, `verifiedAt`이 없고 `pendingExpiresAt < now`일 때만 인수한다. `pendingExpiresAt`이 없으면 인수하지 않는다.
- Google 경로(`DynamoGoogleAccountAdapter.java:67-73, 99`): 미인증 잠금이 있으면 기간을 보지 않고 소유자 조건(`accountId = :prev`, `verifiedAt` 없음)만으로 넘겨받는다.
- 따라서 이전 잠금에 "일반 기간"(예: 인증 전 N일)을 넣으면 기간이 지난 뒤 다른 사람이 Google 경로로 기존 계정 이메일을 가져갈 수 있다. 이 규칙은 쓰지 않는다.
- 규칙: 이전 잠금은 `verifiedAt`과 `pendingExpiresAt` 없이 `legacyUnverified=true` 표식으로만 쓴다. 등록 조건식과 Google 조건식 모두 `attribute_not_exists(legacyUnverified)`를 추가하는 코드 변경을 먼저 머지한다. 이 변경 전에는 이전 잠금을 쓰지 않는다(이전 실행 차단).
- 표식 해제: 정상 소유자가 재인증을 마친 뒤에만 `verifiedAt`을 기록하고 표식을 지운다. 재인증 흐름은 이 명세 범위 밖이다(UNK-J).

### 1.4 refresh 세션 (재로그인 추천)

속성 이름은 `DynamoRefreshTokenAdapter.java:57-72` 상수 값과 같다(UNK-I 닫힘).

| Aurora 원천 | DynamoDB 대상 | 제품 | 변환 | 비고 |
|---|---|---|---|---|
| `refresh_token.refresh_token` (V1:58, 평문 500자, UNIQUE V1:67) | `pk=RT#<sha256(원문)>`, `sk=TOKEN`, `familyId`, `accountId`, `issuedAt`, `expiresAt`, `familyCreatedAt` (`DynamoRefreshTokenAdapter.java:359-372`) | Dev AI(현행 코드). 일반 경로 적용은 T-03(U-3) 선행 | 추천: 옮기지 않는다(재로그인). 옮기면 원문을 읽어 SHA-256만 저장하고 family를 새로 만든다 | 원문 이관 자체가 노출 위험(설계 §8.4). 원문은 어떤 산출물에도 남기지 않는다. 현행 Dynamo refresh 경로(`:379-387`)는 Dev AI 계정 마커를 검사한다 |
| `refresh_token.account_id` (V2:1, 계정당 1행 UNIQUE) | `pk=ACCT#<id>`, `sk=RFAM#<familyId>`, `createdAt`, `absoluteExpiresAt` (`:131-133`) | Dev AI(현행 코드). 일반 경로는 T-03 선행 | 옮긴다면 계정당 family 1개 | 설계 O-3은 family 모델 추천 |
| `refresh_token.token_expires_at` (V1:61) | `expiresAt`(idle)·`absoluteExpiresAt` 두 값 | 공통 | Aurora는 단일 만료 값뿐이라 두 값을 확정할 수 없다 | 옮기지 않는 추천의 근거 중 하나 |
| `refresh_token.user_id`·`created_by`·`updated_by` (V1:60,64-65) | 대상 없음 | 공통 | 옮기지 않음. 이관 시 격리 목록에 행 번호만 남긴다 | 값의 출처 미확인 |

### 1.5 제품 설정·가입 상태

| Aurora 원천 | DynamoDB 대상 | 제품 | 변환 | 비고 |
|---|---|---|---|---|
| `product_clients` (V1:74-95, 시드 2행 `carelog-web`·`carelog-mobile`) | 설계 후보 `PRODUCT_CLIENT#<clientId>`, `sk=CONFIG` (설계 §8.1). 코드 근거 없음 | Carelog | 설정 항목으로 옮긴다(운영 설정 Owner Gate) | 코드에 해당 키 접두 없음 → 키 형식 확정 필요(UNK-H). 제품 열 CHECK는 `CARELOG·FINANCE_HARNESS·DEV_HARNESS` |
| `carelog_registration_operation` (V3:20-30, 상태 `PENDING·COMPLETED·CONFLICT`) | 설계 후보 `REG#CARELOG#<operation_key>`, `sk=OP` (설계 §8.1). 코드 근거 없음 | Carelog | 진행 중(`PENDING`) 행이 있으면 이관 중단. 완료 또는 중단 후 이관 | UNK-H. 이관 중 쓰기 금지(설계 §8.4) |
| `shared_signup` (V6:9-20, 상태 `NOT_STARTED·IN_PROGRESS·COMPLETED`) | 설계 후보 `SIGNUP#<application_id>`, `sk=APP` (설계 §8.1). 코드 근거 없음 | 공통(Private Beta 가입) | `IN_PROGRESS` 행이 있으면 이관 중단. `owner_hmac`·`ticket_hash`는 값만 옮기고 로그에 남기지 않음 | UNK-8·UNK-11 |

### 1.6 Dynamo에만 있는 휘발성 항목 (Aurora 원천 없음)

| Dynamo 항목 | 출처 | 이관 여부(추천) | 이유 |
|---|---|---|---|
| `LOGINFAIL` 카운터, `LOGINFAIL-ANON#` | `DynamoCredentialAdapter.java:53-55` | 이관 안 함 | 실패 카운터는 이전 시점 값을 옮기면 잠금 상태가 엉킨다. 이관 전 잠금 해제 상태에서 시작 |
| `REVOKE_PENDING#` 표식 | `DynamoRefreshTokenAdapter.java:63`, `DynamoAccountStatusStoreAdapter.java:41` | 이관 전 0건 확인 후 이관 안 함 | 남은 표식이 있으면 Cutover를 멈춘다(§4 중단 조건) |
| `AUDIT#<시각>#<id>` | 여러 어댑터 | 이관 안 함(기록용). 이관 여부 Owner 결정 | Aurora에는 감사 테이블이 없다. 이관하면 새 원천이 생긴다 |
| `ttl` 속성 | `DynamoCredentialAdapter.java:187`, `DynamoRefreshTokenAdapter.java:372` | 값은 옮기지 않는다 | 정리용. 판정에 쓰지 않는다(설계 §8.1) |

## 2. 제품 구분과 격리 규칙

| 항목 | 규칙 | 근거 |
|---|---|---|
| 계정 소유 | 계정은 공통 Identity 소유. 제품 별 계정 테이블을 만들지 않는다 | 설계 §8.3 A |
| 제품 구분 | 제품별 데이터는 키 접두(`CARELOG`, `FINANCE_HARNESS`, `DEV_HARNESS`)나 제품 연결 항목으로만 나눈다 | V1 `product_clients` CHECK |
| 제품 간 섞임 방지 | 한 제품의 설정·가입 항목이 다른 제품 키 공간에 들어가면 안 된다. 적재 전 검증 규칙으로 막는다 | 설계 §8.1 단일 writer |
| CUSTOMER 취급 | Carelog CUSTOMER(환자)를 Identity Principal로 해석하거나 계정으로 Backfill하지 않는다 | `carelog-be/CLAUDE.md`의 Foundation 규칙 |
| Carelog 식별자 | `organizationId`·`publicId`는 Identity 원천이 아니다. 계정 UUID와 매핑하는 출처는 Carelog 측(UNK-10) | 설계 §8.3 |
| Dev AI 토큰 | Dev AI access 토큰에는 `organizationId`가 없다. 이전 후에도 Carelog 리소스 접근에 쓰지 않는다 | 설계 §8.2 |
| Finance 토큰 | Finance 서명 키는 별도다. 이 명세는 키 이전을 포함하지 않는다 | 설계 §8.2 |

## 3. 비밀 원문 취급

| 대상 | 규칙 |
|---|---|
| 비밀번호 해시 (`password_hash`) | 값을 옮기되 출력·로그·리포트에 쓰지 않는다. 샘플 대조는 해시 값 대신 해시 SHA-256 또는 존재 여부로 한다 |
| refresh 원문 (`refresh_token.refresh_token`) | 추천: 옮기지 않는다. 옮긴다면 SHA-256만 Dynamo에 두고 원문은 메모리에서만 쓴다. 덤프 파일은 비밀로 취급한다 |
| 이메일 HMAC 키 | 키 값은 문서·덤프·Dynamo 어디에도 없다. `keyId`만 기록한다 |
| 인증 코드·티켓 해시 (`shared_signup.ticket_hash`, `owner_hmac`) | 값을 옮기되 로그에 남기지 않는다 |
| 평문 이메일 (`primary_email`, `primaryEmail`) | 개인정보다. 이전 산출물·검증 로그에는 해시 또는 마스킹 값만 둔다 |
| 계정 번호·AWS 계정 ID | 이 명세와 검증 산출물에 기록하지 않는다 |

## 4. 변환 규칙

### 4.1 이메일 정규화와 HMAC 키 버전

| 항목 | 현재 코드 (근거) | 이전 규칙(추천) |
|---|---|---|
| 원칙 | 이전 규칙 = 런타임 EMAIL# 키 생성과 같은 규칙. 이전 도구와 런타임이 다른 규칙을 쓰면 같은 사람이 다른 키가 되어 중복 검사가 빠진다 | — |
| 규칙 C (런타임 키 생성) | `trim + NFC + toLowerCase(ROOT)` (`DynamoAccountRegistrationAdapter.java:147-149`, `core/DevAiEmail.java:25`) | **추천**. 이전 기준으로 확정 |
| 규칙 A | `trim + toLowerCase(ROOT)` (`FinanceReferenceSignupService.java:43`) | 채택하지 않는다. EMAIL# 키 생성 규칙이 아니고 런타임과 다르다 |
| 규칙 B | `NFKC + strip + toLowerCase(ROOT)` (`OwnerBindingHasher.java:51`) | 채택하지 않는다. 공유 가입 소유자 해시용이고 이메일 인덱스 키가 아니다. 바꾸려면 O-15 참조 |
| HMAC 입력 | `"email-index\0" + 정규화 이메일` (`adapter/devai/HmacEmailIndexKeyer.java:31`) | 그대로 |
| 키 형식 | `<keyId>#<hex>` | 그대로. `keyId`를 명세에 기록 |
| 키 버전 교체 | 교체 시 기존 `EMAIL#` 항목을 전부 재계산해야 한다. 혼합 상태에서는 중복 검사가 빠진다 | 교체는 이전과 분리된 별도 절차. 이전 중 교체 금지 |

### 4.2 고유 제약의 Dynamo 표현

| Aurora 제약 | Dynamo 표현 | 충돌 시 처리 |
|---|---|---|
| 이메일 유일성: Aurora에는 제약 없음 (V1:7) | `EMAIL#<HMAC>/OWNER` 조건부 쓰기 (`attribute_not_exists(pk) OR (attribute_not_exists(verifiedAt) AND pendingExpiresAt < now)`, `DynamoAccountRegistrationAdapter.java:94`). 이전 잠금의 인수 차단은 §1.3a 선행 변경 후에만 성립 | 같은 이메일 두 계정 → 중단(§4.4). 자동 병합 금지(설계 §8.3) |
| 로그인 ID: `UNIQUE (login_id)` (V1:21) | `LOGIN#<loginId>/OWNER` `attribute_not_exists` (`:99-101`) | 충돌 → 중단 |
| 외부 계정: `UNIQUE (provider, provider_subject)` (V1:42) | `EXT#<provider>#<subject>/OWNER` | 충돌 → 중단 |
| 계정당 refresh 1행: `UNIQUE (account_id)` (V2:1-2) | `RFAM` family 1개로 표현 | 추천 재로그인이면 해당 없음 |
| 계정 1:1 자격: `password_credentials` PK=`account_id` (V1:20) | `ACCT#<id>/CRED#PASSWORD` `attribute_not_exists` | 충돌 → 중단 |
| 계정 상태 항목(이미 있는 mirror 행) | 같은 `version`이고 같은 값이면 건너뜀. `version`이 다르거나 값이 다르면 격리(덮어쓰기 금지) | 조용한 덮어쓰기는 Dynamo 쪽 최신 상태(예: 회수 마커)를 지운다 |

### 4.3 시간·enum

| 항목 | 규칙 |
|---|---|
| 시간 | Aurora `timestamp(6) with time zone`은 UTC 기준 ISO-8601 또는 epoch 초로 변환한다. 단위는 O-14로 정한다. 원문 정밀도(마이크로초)는 버린다. 비교는 UTC 정규화 후에만 한다 |
| enum | 값 집합 밖의 값(CHECK 위반이 없어도 Dynamo 코드가 모르는 값)은 중단한다. 추정 매핑 금지 |
| bool | `product_clients.enabled`는 `BOOL` 또는 0/1 중 하나로 고정(O-14와 함께 정한다) |

### 4.4 누락·충돌·변환 불능 시 처리

| 상황 | 처리 | 이유 |
|---|---|---|
| 필수 컬럼 NULL (예: `login_id`, `password_hash`) | 격리 목록에 기록 후 해당 계정 전체를 이관 대기 | 불완전 계정으로 로그인 판정을 열지 않는다 |
| 이메일·로그인 ID·외부 계정 충돌 | 전체 중단. 충돌 목록을 만들고 Owner 결정 전까지 쓰지 않는다 | 중복 계정을 조용히 합치면 데이터가 섞인다 |
| 고아 행 (`account_id`가 `platform_accounts`에 없음) | 격리 목록 | Aurora FK가 있어 정상 상태에서는 생기지 않는다. 스냅샷 시점 불일치 등으로 생기면 격리 |
| 변환 불능 (형식 위반, 알 수 없는 enum) | 격리 목록. 조용히 버리거나 기본값 채우지 않는다 | 누락을 감추지 않는다 |
| 진행 중 가입·refresh 회전 중 행 | 이관 중단. Cutover 창에서 재추출 | 이전 중 쓰기 정지(설계 §8.5 M0) |

## 5. 검증 방법 (V-02 도구 입력용)

이 표는 V-02 도구가 실행할 검사 목록이다. 이번 작업에서는 실행하지 않는다.

| 검증 | 방법 | 통과 기준 |
|---|---|---|
| 건수 | 테이블 그룹별 행 수 vs 적재 항목 수 | 같음(격리 목록 제외) |
| 키 집합 | 계정 UUID, 로그인 ID, 이메일 HMAC 집합의 차이 | 차이 0 |
| 중복 | 이메일 HMAC·로그인 ID 중복 집계 | 0 |
| 연결 | 자격·외부 계정·상태 항목이 계정 UUID에 연결됨 | 고아 0 |
| 정규화 일치 | 같은 원문을 이전 도구와 런타임 `normalizeEmail`(§4.1 규칙 C)에 넣고 HMAC 키를 비교 | 불일치 0 |
| 이메일 잠금 보호 | 이전된 미인증 잠금을 등록 경로와 Google 경로에서 인수 시도. §1.3a 선행 코드 변경이 머지된 뒤에만 실행 | 인수 0 |
| 시간 | 모든 시각을 UTC로 정규화 후 비교 | 차이 0 |
| 비밀 | 해시 값은 SHA-256 요약으로만 비교 | 원문 출력 0 |
| 체크섬 | 항목별 정규화 JSON의 SHA-256(휘발 필드 제외) | 원본과 일치 |
| 재실행 | 같은 적재를 두 번 실행 | 두 번째 쓰기 0건 |
| 중단 복구 | 중간 중단 후 체크포인트에서 재개 | 최종 결과 동일 |
| 역변환 | Dynamo → Aurora 역 매핑 후 체크섬 비교 (설계 §8.5 M5) | 일치 |

## 6. UNKNOWN과 Owner 결정 필요 항목

### 6.1 Owner 결정 (추천 1개씩)

| # | 결정 | 추천 | 버리는 것 |
|---|---|---|---|
| O-12 | 인증 근거 없는 이전 계정의 이메일 잠금 (설계 §5.1, §1.3a) | `legacyUnverified` 표식으로 쓰고, 등록·Google 인수 조건에 표식 검사를 추가하는 코드 변경을 이전 실행 전 선행 조건으로 둔다. 그 전에는 이전 잠금을 쓰지 않는다. "인증 전 잠금 + 일반 기간"은 쓰지 않는다 | 선행 코드 변경 기간 동안 이전 실행 지연. 기간 방식은 Google 경로가 기간을 보지 않아 §5 "인수 0"과 상충하므로 버린다 |
| O-14 (이 명세 신규) | `createdAt`·`updatedAt` 단위와 타입 (ISO 문자열 vs epoch 숫자). 등록·Google 경로는 숫자, Mapper는 문자열(§6.2 UNK-G) | epoch 초 숫자로 통일하고 Mapper 읽기 측을 맞춘다 | 사람이 읽는 문자열 형식 |
| O-15 | 이메일 정규화 규칙 (규칙 C vs 규칙 B) | 규칙 C(런타임과 같은 trim+NFC+lower)를 이전 기준으로 확정. 규칙 B(NFKC)를 고르면 런타임 `normalizeEmail`(`DynamoAccountRegistrationAdapter.java:147-149`)과 `DevAiEmail.normalize`(`core/DevAiEmail.java:25`)를 같은 PR에서 바꾸고 기존 EMAIL# 키를 전부 재계산해야 한다 | 규칙 B의 NFKC 호환 문자 통일 이득(고르면 전각 입력이 다른 키가 되는 것을 막는 대신 재계산 비용과 런타임 변경 위험을 진다) |
| O-16 | refresh 세션 이전 (설계 O-7과 같은 항목) | 재로그인 1회. 원문은 이관하지 않음 | 무중단 세션 유지 |
| O-17 | Dynamo 휘발 항목(LOGINFAIL, REVOKE_PENDING, AUDIT)의 이관 범위 (§1.6) | 휘발 항목은 이관 안 함, AUDIT은 감사 요건이 생기면 별도 결정 | 이전 시점의 잠금·감사 연속성 |
| O-18 | Aurora `primary_email` 중복 계정 처리 (UNK-1 결과에 따라) | 중복 발견 시 이전 중단, Owner가 계정별로 정함. 자동 병합 금지 | 빠른 전환 |

### 6.2 UNKNOWN (추측하지 않음)

| # | 항목 | 왜 중요한가 | 확인 방법 |
|---|---|---|---|
| UNK-1 | 운영·DEV Aurora에 같은 이메일을 가진 계정이 있는가 (설계 §5.2와 같음) | 이메일 충돌 | 읽기 전용 집계, Owner 승인 후 |
| UNK-B | Aurora `login_id` 정규화 규칙(대소문자 등)과 Dynamo 완전 일치 비교 차이 | 로그인 실패 또는 중복 로그인 ID | Aurora 행과 Dynamo 조회 규칙 비교(코드 확인 가능, 데이터 조회는 승인 후) |
| UNK-3 | BCrypt 파라미터와 Dynamo 쪽 인코더 설정 일치 여부 (설계 §5.2와 같음) | 해시 그대로 이전 가능 여부 | 두 설정 코드 비교 |
| UNK-E | 상태 값 `WITHDRAWN`의 Dynamo 대응과 `version` 0 대 1의 의미 (`SUSPENDED`는 §1.1 근거로 확인됨) | 상태 1:1 매핑 확정 | 상태 전이 코드·계약 §3.2 확인 |
| UNK-J | 정상 소유자가 `legacyUnverified` 잠금을 재인증으로 푸는 흐름 | §1.3a 표식 해제 경로가 없으면 이전 계정이 영구 잠금될 수 있음 | 재인증 흐름 설계(이 명세 범위 밖) |
| UNK-G | `PROFILE.createdAt` 타입과 런타임에서 읽는 쪽 | Mapper가 숫자 항목을 읽으면 실패할 수 있음 | 어느 경로가 운영 런타임인지 확인 |
| UNK-H | `PRODUCT_CLIENT#`, `REG#CARELOG#`, `SIGNUP#` 키 형식 | 설계 §8.1 후보가 코드에 없다 | 구현 PR 또는 platform-infra 확인 |
| UNK-7 | `identity-table`·`account-status-table` 실제 이름과 Terraform 정의 (설계 §5.2와 같음) | 키 구조 검증 | platform-infra 읽기 전용 확인(이번 범위 밖, NOT_RUN) |
| UNK-10 | Carelog 측 `organizationId`·`publicId` 매핑 출처 (설계 §5.2와 같음) | 제품 연결 항목 | carelog-be 읽기 확인(이번 범위 밖, NOT_RUN) |
| UNK-11 | 공유 가입 내부 API 호출 측 (설계 §5.2와 같음) | 가입 상태 이전 | 호출 측 저장소 확인(이번 범위 밖, NOT_RUN) |

## 7. 이번 작업의 검증 상태

- 상대 링크 확인: 이 문서의 상대 링크 대상 파일 존재 여부를 확인했다(PASS).
- 지식 문서 검사: `node <oh-my-ai>/scripts/oh-my-ai.mjs knowledge check .`를 1회 실행했다. 결과 PASS. 이 신규 파일은 `knowledge-manifest.json`에 등록되지 않았다(검사 목록 밖, 실패 아님). 등록은 Owner 확인 후 별도 처리한다.
- 표 형식: 표 행 수와 열 수는 눈으로 확인했다. 자동 표 검사는 없다(NOT_RUN).
- 데이터·AWS·DB 조회: NOT_RUN(승인 없음, 범위 밖).
- 테스트 실행: NOT_RUN(문서 전용 작업).
