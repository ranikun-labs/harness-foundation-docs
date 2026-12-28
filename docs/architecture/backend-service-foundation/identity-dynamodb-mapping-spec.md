# 공통 Identity DynamoDB 이전 매핑 명세 초안 (RPL-559 V-01)

- Status: Draft 후보 (RPL-559 V-01). 구현·Migration 승인 아님. O-12·O-16·O-19는 Owner 결정(2026-12-22)으로 확정했고, 규범은 [인증 계약](../../contracts/backend-service-foundation/platform-v2-auth-contract.md) 부록 R이다.
- 상위 설계: [identity-dynamodb-full-migration.md](identity-dynamodb-full-migration.md) §8.1(데이터 모델)·§8.3(공통 userId)·§8.4(기존 계정·토큰)·§8.5(이전 계획)·§8.6 V-01.
- 근거 기준: `ranikun-labs/platform-services` `epic/RPL-559-identity-dynamodb` 최신화본 **7b60c7156485c6c8e569a0ab4470e081d4853730**(이전 기준 `origin/dev` 711993d를 대체). 코드 줄 번호는 따로 적지 않으면 이 커밋 기준이다. 그 뒤 바뀐 두 곳(§1.4 일반 세션, §1.5a 제품 클라이언트)은 해당 PR과 커밋을 함께 적는다.
- 경로 약칭: Aurora 원천 `V1`~`V6`은 `platform-core/identity/src/main/resources/db/migration/`의 파일이다. `adapter/`·`application/`·`core/`·`migration/`은 `platform-core/identity/src/main/java/com/ranikunlabs/platform/identity/` 아래 경로다. 경로 없이 적은 `Dynamo*.java`는 `adapter/dynamodb/`에 있다.
- 상태 표기: **코드** = 기준 커밋에 구현됨. **확정** = Owner가 정했으나 기준 커밋에 코드가 없음. **후보** = 설계 제안일 뿐 코드 근거 없음(확정 아님). "변환기"는 `migration/IdentityItemConverter.java`다. 이 작업에서는 실행하지 않았다.
- 확인 방식: 읽기 전용 정적 분석. 실제 AWS·DB 조회, 데이터 실행, 테스트 실행 없음(NOT_RUN).

## 0. 결론 요약

- Aurora 스키마 7개 테이블, 54개 열(V1~V6 누적)을 모두 이 문서에 적었다. 계정 UUID 하나가 모든 항목의 중심이다.
- 세 제품(Finance, Carelog, Dev AI)은 같은 계정 UUID를 `sub`로 쓴다. 제품 구분은 키 접두와 제품 열로 한다. 계정 자체를 제품별로 나누지 않는다.
- `external_identities`에는 소셜 로그인 연결만 있는 것이 아니다. Finance 이용 자격(`provider='finance-reference'`)도 이 테이블에 있다. provider별로 대상이 다르다(§1.2a).
- 현재 변환기는 provider가 `google`인 행만 변환한다. Finance·Kakao 행과 비밀번호 없는 계정은 거부한다. 이런 행이 있으면 전체 이전을 끝낼 수 없다. Finance 행의 대상은 정해졌고(O-19) 변환 코드가 남았다. 나머지는 O-20, UNK-K다.
- 시각은 epoch 초 숫자로 쓴다(RPL-561). 원본 마이크로초는 버리지 않고 `createdAtMicros`·`updatedAtMicros`·`linkedAtMicros`에 보존한다(RPL-565).
- 이메일 정규화 규칙은 정해졌다(RPL-562). trim → NFC → 소문자이고, NFKC 결과가 다르면 거부한다. 거부 조건을 넣는 코드와 계약은 에픽 브랜치에 병합됐다. dev 병합과 배포는 아직이다(§4.1).
- 이메일 잠금 키는 `<keyId>#HMAC` 형식만 쓴다. 평문 `EMAIL#` 키는 만들지 않는다.
- 이전 계정의 이메일 잠금은 `legacyUnverified` 표식으로 보호한다(O-12 확정). §1.3a의 선행 조건이 모두 갖춰지기 전에는 이전 잠금을 쓰지 않는다.
- 기존 세션과 refresh는 옮기지 않는다. 전환 때 한 번 다시 로그인한다(O-16 확정).

## 1. Aurora → DynamoDB 매핑 표

### 1.1 계정 프로필·상태 (공통 계정)

| Aurora 원천 (출처) | DynamoDB 대상 | 제품 | 변환 | 비고 |
|---|---|---|---|---|
| `platform_accounts.id` (V1:5) | `identity` 테이블 `pk=ACCT#<id>`, `sk=PROFILE` (`DynamoAccountProfileMapper.java:57-58`) | 공통 | UUID 소문자 정규 형식 유지. 다른 형식은 격리 | 계정 UUID는 `sub`와 같은 값(설계 §8.3 A) |
| `platform_accounts.primary_email` (V1:7) | `PROFILE.primaryEmail` (`DynamoAccountRegistrationAdapter.java:105`) | 공통 | 정규화는 §4.1. NULL·빈 값·형식 위반이면 계정 거부(`migration/IdentityItemConverter.java:129-133`) | 평문 PII. Aurora에 유일 제약 없음(UNK-1). 정규화된 값만 남으므로 원문 표기는 되돌릴 수 없다 |
| `platform_accounts.created_at` (V1:8) | `PROFILE.createdAt`(epoch 초)과 `PROFILE.createdAtMicros`(epoch 마이크로초) (`migration/IdentityItemConverter.java:179-180`) | 공통 | 초는 내림(floor), 마이크로초는 원본 그대로 | Mapper도 숫자를 읽고 쓴다(`DynamoAccountProfileMapper.java:60,74`, RPL-561) |
| `platform_accounts.updated_at` (V1:9) | 상태 항목 `updatedAt`(epoch 초)과 `updatedAtMicros` (`migration/IdentityItemConverter.java:197-198`) | 공통 | 위와 같음 | 런타임이 `updatedAt`을 갱신하면 `updatedAtMicros`를 지운다(`DynamoAccountStatusStoreAdapter.java:41-42,111`) |
| `platform_accounts.status` `ACTIVE·INACTIVE·SUSPENDED·WITHDRAWN` (V1:6, V4:6-8) | 상태 테이블 `accountId`(키), `accountStatus` (`DynamoAccountRegistrationAdapter.java:119`, `DynamoGoogleAccountAdapter.java:138`) | 공통 | `ACTIVE·INACTIVE·SUSPENDED`는 1:1. `WITHDRAWN`은 변환기가 거부한다(`migration/IdentityItemConverter.java:46-47`) | WITHDRAWN 대응 미확인(UNK-E). WITHDRAWN 복원 금지(RPL-535) |
| `platform_accounts.version` (V4:4, 기본 0) | 상태 항목 `version` (`DynamoAccountStatusStoreAdapter.java:36`) | 공통 | 정수 그대로. 기본 0 행도 그대로 이관. 음수는 거부. V3 원본은 §1.1a | 등록 경로는 1로 시작(`DynamoAccountRegistrationAdapter.java:120`). 0과 1 의미 차이 확인 필요(UNK-E) |
| `platform_accounts.dev_ai_access` `GRANTED·REVOKED`·NULL (V5:6-9) | 상태 항목 `devAiAccess` (`DynamoRefreshTokenAdapter.java:385`, `application/accountstatus/DevAiAccessService.java:34-35`) | Dev AI | NULL은 속성 없음으로 둔다(= 미부여, 모든 검사에서 거부). 값은 그대로. V3 원본은 §1.1a | 제품 열은 Dev AI지만 계정 행에 붙는다 |
| 상태 마커 `revokedAfter`·`mcpRevokedAfter` | 상태 항목 `revokedAfter`, `mcpRevokedAfter` (`DynamoRefreshTokenAdapter.java:386`) | Dev AI | Aurora 원천 없음. 이관 시 값 없음 = 마커 없음. 새로 만든 상태 테이블로 다시 옮길 때는 [상세 설계](identity-dynamodb-full-migration.md) §8.5의 표식 규칙을 따른다 | 이관 후 새 값으로만 쓴다 |

#### 1.1a 원본 스키마 버전별 추출 규칙

원본 스키마가 V6까지 적용됐다고 가정하지 않는다. 추출 전에 Flyway 이력의 성공 버전과 실제 열·테이블 존재를 함께 읽어 추출 기록에 남긴다.

| 원본 버전 | `version` | `dev_ai_access` | `shared_signup` |
|---|---|---|---|
| V3 | 열 없음. 0으로 읽는다 | 열 없음. NULL로 읽는다(= 속성 없음, 미부여) | 테이블 없음 |
| V4 | 저장된 값 | 열 없음. NULL로 읽는다 | 테이블 없음 |
| V5 | 저장된 값 | 저장된 값 | 테이블 없음 |
| V6 | 저장된 값 | 저장된 값 | 저장된 행 |

- 0과 NULL은 새로 정한 기본값이 아니다. V4(`NOT NULL DEFAULT 0`)와 V5(NULL 허용, 기본값 없음)를 적용하면 기존 행이 갖는 값과 같다.
- V3 원본의 `status`는 `ACTIVE·INACTIVE`뿐이다(V1:11). 다른 값이 나오면 중단한다.
- 열이 없는 것과 값이 NULL인 것을 추출 기록에서 구분한다. "테이블 없음"도 "0건"과 구분해 적는다.
- 이력과 실제 열이 어긋나거나, 실패한 이력이 있거나, 버전을 판별할 수 없으면 중단한다. 이때 위 값으로 채우지 않는다.
- V3 원본을 읽기 위해 V4~V6을 먼저 적용할 필요는 없다. 롤백에 필요한 버전은 [통합 설계](identity-dynamodb-transition-design.md) §7.4를 따른다.
- 상태 테이블에 같은 계정의 행이 이미 있으면 §4.2의 상태 항목 규칙을 따른다. 0으로 덮어쓰지 않는다.

### 1.2 자격·로그인

| Aurora 원천 (출처) | DynamoDB 대상 | 제품 | 변환 | 비고 |
|---|---|---|---|---|
| `password_credentials.account_id` (V1:15) | `pk=ACCT#<id>`, `sk=CRED#PASSWORD` (`DynamoAccountRegistrationAdapter.java:111`) | 공통 | 키 변환만 | 설계 §8.1 "비밀번호 자격". 이 행이 없는 계정은 변환기가 계정 전체를 거부한다(O-20) |
| `password_credentials.login_id` (V1:16, UNIQUE V1:21) | `CRED#PASSWORD.loginId` 와 `pk=LOGIN#<loginId>`, `sk=OWNER`, `accountId` (`DynamoAccountRegistrationAdapter.java:99-100,112`) | 공통 | 원문 그대로(Dynamo는 완전 일치 비교, `DynamoCredentialAdapter.java:105,113`) | Finance 가입은 이메일을 trim·소문자로 바꿔 로그인 ID로 쓴다(`application/FinanceReferenceSignupService.java:43`). 다른 경로의 저장 값 분포는 UNK-B |
| `password_credentials.password_hash` (V1:17) | `CRED#PASSWORD.passwordHash` (`DynamoAccountRegistrationAdapter.java:113`) | 공통 | 해시 문자열 그대로 옮긴다(재해시 금지). 로그·리포트·샘플 출력 금지 | BCrypt 파라미터 일치는 UNK-3 |
| `password_credentials.credential_revision` (V3:2, 기본 0, 트리거 V3:4-17) | `CRED#PASSWORD.credentialRevision` (`DynamoAccountRegistrationAdapter.java:114`, 등록 시 1) | 공통 | 정수 그대로. 음수는 거부 | 기본 0 행의 값 의미(등록 시 1과 다름) 확인 필요. 값 0을 그대로 옮긴다 |
| `password_credentials.created_at` (V1:18)·`password_credentials.updated_at` (V1:19) | 대상 속성 없음 | 공통 | 옮기지 않음(변환기 입력에도 없다, `migration/IdentityMigrationModel.java:35`) | 역변환으로 복원할 수 없다. 보존이 필요한지는 O-21 |

### 1.2a 외부 연결 (`external_identities`)

열별 매핑은 다음과 같다. "대상"은 provider가 `google`일 때의 코드 기준이다. 다른 provider의 대상은 아래 표를 따른다.

| Aurora 원천 (출처) | DynamoDB 대상 | 변환 | 비고 |
|---|---|---|---|
| `external_identities.id` (V1:27-34, 순번) | 대상 없음 | 옮기지 않음 | Dynamo는 키로 식별 |
| `external_identities.account_id` (V1:35) | 정방향 항목의 `accountId`, 역참조 `pk=ACCT#<id>`, `sk=EXT#google#<subject>` (`DynamoGoogleAccountAdapter.java:121-124,132-135`) | 키 변환 | 계정이 거부되면 이 행도 함께 거부된다 |
| `external_identities.provider` (V1:36)·`external_identities.provider_subject` (V1:37, 둘을 묶은 UNIQUE V1:42) | `pk=EXT#google#<subject>`, `sk=OWNER` (`DynamoGoogleAccountAdapter.java:34,121-124`) | 접두는 `EXT#google#`로 고정 | `provider`는 varchar(50)이고 CHECK가 없어 다른 값도 저장될 수 있다 |
| `external_identities.email_snapshot` (V1:38) | 대상 없음 | 옮기지 않음 | 평문 PII(§3). 이 값으로 로그인 판정하지 않는다 |
| `external_identities.created_at` (V1:39) | 정방향 `createdAt`·`createdAtMicros`, 역참조 `linkedAt`·`linkedAtMicros` (`migration/IdentityItemConverter.java:209-219`) | epoch 초(내림)와 원본 마이크로초 | Aurora에 연결 시각 열이 없어 변환기는 `created_at`을 `linkedAt`으로 쓴다. 이 선택은 추천이며 O-21에서 함께 확인한다 |
| `external_identities.updated_at` (V1:40) | 대상 없음 | 옮기지 않음(변환기 입력에도 없다, `migration/IdentityMigrationModel.java:43`) | 역변환으로 복원할 수 없다. 보존이 필요한지는 O-21 |

provider 값에 따라 행의 뜻과 대상 키가 다르다.

| `provider` 값 | 행의 뜻 (근거) | 대상 키 | 상태 | 현재 변환기 |
|---|---|---|---|---|
| `finance-reference` | **Finance 이용 자격**. `provider_subject`는 외부 식별자가 아니라 계정 UUID 문자열이다. 가입 때 계정·비밀번호와 한 트랜잭션으로 쓰고, `isFinanceEnrolled`가 이 행의 존재와 `account_id` 일치를 읽는다(`adapter/persistence/FinanceReferenceAccountJpaAdapter.java:28,55-60,72-77`) | `pk=ACCT#<id>`, `sk=ENT#FINANCE_HARNESS`. 속성은 §1.2b | **확정(O-19)**. 코드 없음 | 거부(변환 코드 필요) |
| `kakao` | Kakao 로그인 연결. 로그인 때 provider와 subject로 계정을 찾는다(`adapter/oauth/kakao/KakaoOAuthProviderAdapter.java:37`, `application/oauth/OAuthLoginService.java:68`). 기준 커밋의 main 코드에서 이 행을 새로 쓰는 곳은 찾지 못했다 | `pk=EXT#kakao#<subject>`, `sk=OWNER`와 역참조 `ACCT#<id>` / `EXT#kakao#<subject>`. 설계 §8.1의 `EXT#<provider>#<subject>` 형식 | **후보**. Dynamo 구현 없음(설계 G-6). 실제 행 존재 여부는 UNK-K | 거부 |
| `google` | Google 로그인 연결 | `pk=EXT#google#<subject>`, `sk=OWNER`와 역참조 `ACCT#<id>` / `EXT#google#<subject>` (`DynamoGoogleAccountAdapter.java:34,121-124,132-135`) | **코드** | 변환 |
| 그 밖의 값 | 근거 없음 | 정하지 않음 | 발견하면 이전 중단 | 거부 |

현재 변환기의 거부 동작(사실)은 다음과 같다.

- `google`이 아닌 provider는 `UNKNOWN_ENUM`으로 보고하고 그 행의 항목을 만들지 않는다(`migration/IdentityItemConverter.java:44-45,164-166`). 계정 자체의 항목은 만든다.
- 비밀번호 행이 없는 계정은 `MISSING_VALUE`로 보고하고 계정 전체를 만들지 않는다. 그 계정의 외부 연결도 `REJECTED_PARENT`로 빠진다(`migration/IdentityItemConverter.java:145-146,96-98`).
- 따라서 Finance 자격 행을 빼고 적재하면 계정은 있지만 Finance 이용 자격은 없는 상태가 된다. 거부 목록이 0건이 아니면 Cutover로 넘어가지 않는다(추천).

### 1.2b Finance 이용 자격 (`ENT#FINANCE_HARNESS`, O-19 확정)

규범은 [인증 계약](../../contracts/backend-service-foundation/platform-v2-auth-contract.md) 부록 R.2다. 계약 개정을 코드보다 먼저 반영한다. 발효는 `main` 병합 때이고(DEC-179), 에픽 안 작업은 DEC-178을 따른다.

| 대상 속성 | 이전 값 | 비고 |
|---|---|---|
| 키 `ACCT#<id>` / `ENT#FINANCE_HARNESS` | `external_identities.account_id` | `provider_subject`가 같은 계정 UUID가 아니면 변환하지 않고 격리한다 |
| `state` | `GRANTED` | 허용 값은 `GRANTED`·`REVOKED` |
| `grantedAt` | `external_identities.created_at`의 epoch 초(내림) | 원본 마이크로초는 §4.3 규칙대로 보조 속성 `grantedAtMicros`에 둔다. 판정에는 쓰지 않는다 |
| `revokedAt` | 속성 없음 | 회수할 때만 쓴다 |
| `source` | `finance-reference` | 이전한 행임을 나타낸다 |

- 통과 조건(전환 뒤 DynamoDB 경로): 항목이 있고 `state=GRANTED`일 때만 통과한다. 그 밖에는 모두 거부한다.
- `PRODUCT_LINK#<product>`는 제품 쪽 식별자 연결에만 쓴다. 자격을 넣지 않는다.
- Finance 이용 자격의 정본은 Identity이고 유료 기능 자격의 정본은 Commerce다. 서로 다른 정본이라 이 이전에서 유료 기능 자격을 만들지 않는다.
- 설정으로 고른 시험 계정도 자격 항목이 없으면 거부된다. 전환 전에 집계하고, 필요하면 정식 부여로 처리한다.

- 위 표는 회수되지 않은 계정의 이전 값이다. 회수된 계정은 아래 규칙을 따른다.

**회수된 계정의 이전 행** (작성 측 안전 규칙, RPL-564 코멘트 12584. 규범은 계약 부록 R.2)

> 이전하거나 재이전할 때, 회수 목록의 계정 `CUR`이 `REVOKED`인 계정의 Aurora Finance 자격 행은 `ENT#FINANCE_HARNESS` 항목에 `state = REVOKED`와 목록의 `revokedAt`으로 쓴다(MUST). `GRANTED`로 쓰거나 이 항목을 생략하지 않는다(MUST NOT). 나머지 속성은 이전 행의 규칙과 같다. `provider_subject`가 계정 UUID와 다른 행은 옮기지 않고 격리한다. Aurora 자격 행이 없는 계정에는 항목을 만들지 않고 건수로 보고한다.

- "나머지 속성"은 `grantedAt`과 `source`다. 값은 위 표와 같다.
- 기존 자료를 옮기지 않으면 적용할 일이 없다.

**이전이 아닌 새 자격** (규범은 계약 부록 R.4)

| 항목 | 값 | 출처 |
|---|---|---|
| 부여 시점 | 가입·이메일 인증·로그인과 분리된 별도 동작. 가입은 `INACTIVE`, 이메일 인증 뒤 `ACTIVE`이고 둘 다 자격을 만들지 않는다 | Owner 방향 |
| 활성화 조건 | 인증 코드와 가입할 때의 비밀번호가 함께 맞아야 한다 | 작성 측 안전 규칙 |
| 부여 조건 | 계정이 `ACTIVE`이고 자격 항목이 없고, 회수 목록의 머리·맞댐 확인이 되고(`retired`·`recovery` 없음 포함) 계정 `CUR`이 `REVOKED`가 아님을 확인했을 때만 `GRANTED`. 회수됐거나 모르는 상태이거나 목록을 확인하지 못하면 거부. 목록 확인 방법은 O-28 | 작성 측 안전 규칙 |
| `grantedAt` / `source` | 부여 시각 / `operator` | 작성 측 안전 규칙 |

- `source`로 이전한 행(`finance-reference`)과 새로 부여한 행(`operator`)을 구분한다.

**회수된 자격이 되살아나지 않게 하는 절차**

기존 Aurora 구조는 행이 있으면 자격이 있다고 읽는다. 전환 뒤에도 이전 원본 행은 Aurora에 남는다. 그래서 `REVOKED`를 되돌려 쓰지 않는 것만으로는 부족하다.

1. 회수 목록을 Identity 테이블 밖의 전용 DynamoDB 테이블에 보존한다. 롤백과 재이전이 끝나도 지우지 않는다. 방향은 Owner 승인(DEC-214)이다. 테이블의 키·머리·기록·맞댐 항목과 권한은 계약 부록 R.2 "회수 목록 설계"가 정한다. 테이블 생성은 별도 승인이다(O-28, O-33).
2. 역변환은 `REVOKED` 항목을 Aurora 자격 행으로 만들지 않고 목록으로 보고한다.
3. 쓰는 저장소를 Aurora로 되돌리기 전에, 목록에 있는 계정의 기존 Aurora 자격 행이 판정에 쓰이지 않게 한다. 행 제거 또는 같은 효과의 차단으로 한다. 실제 제거 실행은 별도 Owner 승인이다.
4. 롤백 완료 조건: 되돌리는 시점에 회수 목록 전체를 다시 읽고, 회수된 계정 중 Aurora 판정을 통과하는 계정이 0건이다. 적재 때 읽은 목록과 같을 필요는 없다. 0건이 아니면 되돌리지 않는다. 되돌리는 동안의 Finance 부여·회수 방법은 O-32다.
5. 재이전과 백업 복원은 회수 목록을 `GRANTED`보다 먼저 적용한다. 목록의 계정 `CUR`이 `REVOKED`인 계정에는 `GRANTED`를 쓰지 않고, 위 규칙대로 `REVOKED` 항목을 쓴다. 목록이 완전한지 확인할 수 없으면 중단한다. 재이전과 적재 동안에는 회수 목록을 닫아 둔다(MUST, RPL-565). 적재 도구의 자격 쓰기에는 `CUR` 부재 또는 `RELEASED`와 머리·맞댐의 `retired`·`recovery` 없음 조건을 같은 트랜잭션으로 건다. 적재 동안 목록은 닫혀 있으므로 열림 조건은 쓰지 않는다(RPL-565 5차).
6. 정식으로 재부여된 계정은 목록에 `RELEASED` 기록을 더하고, 같은 트랜잭션에서 Identity 자격을 `GRANTED`로 쓴다(재부여 조건과 실패 처리는 R.2 '회수·재부여·부여의 정합성' 절). 기존 회수 기록은 고치지 않는다. 계정의 현재 상태는 `CUR`로만 본다(RPL-565 3차, MINOR-H로 통일). 회수 기록이 한 번도 없어 `CUR`이 없는 계정은 회수 상태가 아니다. `CUR`이 `REVOKED`인 계정만 회수로 본다(MINOR-2).
7. 판정(전환 뒤)은 자격 항목만 읽지 않는다. `TransactGetItems`로 자격, 회수 목록의 머리, Identity 맞댐 항목, 계정 `CUR`을 함께 읽고, 기동 때 얻은 식별자와 비교한다. 하나라도 맞지 않거나 확인되지 않으면 Finance 이용만 차단한다(R.2 '판정' 절).
8. 검증 집계(MINOR-4): 이 절의 계정 집계·계정 키 집합·고아 항목·체크섬은 `ENT#FINANCE_HARNESS` 자격 항목만 대상으로 한다. 맞댐 항목은 계정 항목이 아니므로 키 집합에 넣지 않고, 정확히 1건이 있어야 하며 머리와 번호가 같은지, 식별자가 기록과 같은지만 따로 본다. `CUR`은 자격 건수에 넣지 않고 계정별 어긋남(자격 `GRANTED`와 `CUR` `REVOKED`) 0건으로 따로 본다. `REQ#` 항목은 운영 기록이라 이관 집계에 넣지 않는다. 적재 도구는 맞댐·머리·`REQ#`을 쓰지 않는다(머리 조건 확인만). 역변환은 회수 목록을 읽지 않는다. 목록 대조는 별도 절차다. 재실행 때 "두 번째 쓰기 0건"은 자격 항목에만 적용한다.

### 1.3 이메일 잠금 (공통, 가장 민감)

| Aurora 원천 | DynamoDB 대상 | 제품 | 변환 | 비고 |
|---|---|---|---|---|
| `platform_accounts.primary_email` 전체 | `pk=EMAIL#<keyId>#<hex(HMAC-SHA256("email-index\0" + 정규화 이메일))>`, `sk=OWNER`, `accountId`, `verifiedAt`, `pendingExpiresAt`, `schemaVersion` (`adapter/devai/HmacEmailIndexKeyer.java:31`, `DynamoAccountRegistrationAdapter.java:90-93`) | 공통 | HMAC 생성자만 쓴다. 등록 어댑터의 기본 생성자는 평문 `PLAINTEXT_LEGACY`를 쓰므로(`DynamoAccountRegistrationAdapter.java:43,53`) 이전·런타임 모두 HMAC 생성자만 쓴다. 키 값은 명세에 적지 않는다 | 인증 근거 없는 이전 계정은 §1.3a의 표식 규칙을 따른다. `verifiedAt`을 임의로 채우지 않는다 |

#### 1.3a 이전 잠금의 소유자 유지 규칙 (선행 조건)

규범은 [인증 계약](../../contracts/backend-service-foundation/platform-v2-auth-contract.md) 부록 R.1이다(O-12 확정).

- Aurora에는 이메일 인증 여부 열이 없다. 그래서 이전 잠금은 `verifiedAt`과 `pendingExpiresAt` 없이 `legacyUnverified=true` 표식으로만 쓴다. 변환기가 이렇게 쓴다(`migration/IdentityItemConverter.java:182-186`).
- 이메일 가입과 Google 가입은 모두 쓰기 조건에서 표식을 확인한다. 표식이 있으면 잠금의 소유자를 바꾸지 않는다.
- 이메일이 같다는 이유로 기존 계정에 연결하지 않는다.
- 표식이 있는 잠금에는 만료를 두지 않는다. 시간이 지나도 풀리지 않는다.
- 이메일 인증 확인 경로도 표식이 있는 잠금을 거부한다.
- 이전 계정의 재인증은 `devAiAccess`를 만들지 않는다.
- 선행 조건: 다음이 모두 갖춰지기 전에는 이전 잠금을 쓰지 않는다(이전 실행 차단). ① 이메일 가입·Google 가입·이메일 인증 확인 세 경로의 검사가 코드에 반영되고 이전 대상 환경에서 확인됨 ② Dev AI 가입 계정과 이전 계정을 구분하는 출처 기준 확정(DEC-182)
- 표식 해제: 원래 소유자가 재인증을 마친 뒤에만 `verifiedAt` 기록과 표식 삭제를 한 번에 한다. 재인증 흐름은 전환(Cutover) 전에 확정한다(UNK-J).

### 1.4 refresh 세션 (옮기지 않음, O-16 확정)

기존 세션과 refresh는 옮기지 않는다. 전환 때 한 번 다시 로그인한다([인증 계약](../../contracts/backend-service-foundation/platform-v2-auth-contract.md) 부록 R.3). 아래 표는 옮기지 않는 열의 목록이다.

이전 실행 조건: 이전한 계정은 옛 저장소(Aurora)를 쓰는 로그인과 갱신을 먼저 막은 뒤에 새 저장소의 로그인을 연다. 열기 전에 다음을 모두 확인한다.

- [상위 설계](identity-dynamodb-full-migration.md) §8.5 "쓰기 정지 전체 목록"의 모든 경로가 멈췄다.
- 옛 저장소를 쓰는 서버가 모두 내려갔다.
- 전환 전에 발급한 refresh 토큰의 갱신 요청이 거부된다(계약 부록 R.3).

이미 발급한 access 토큰은 이 확인으로 무효가 되지 않고 만료까지 남는다. 그 수명과 서명 키 교체는 계약 부록 R.3의 결정에 포함되지 않는다.

기준 커밋에는 refresh 저장 형식이 두 가지다. 두 형식 모두 원문 대신 SHA-256만 저장한다.

- **일반 경로(코드, RPL-563)**: `pk=GSESS#<accountId>`, `sk=SESSION`에 `tokenHash`·`expiresAt`·`updatedAt`을 두고, `pk=GSESS_TOKEN#<sha256(원문)>`, `sk=TOKEN`으로 계정을 찾는다(`DynamoTokenSessionAdapter.java:63-73,206-231`). 계정당 1세션이다. 설계 O-3의 추천(family)과 다르지만 코드는 기존 Aurora 동작을 따랐다.
  - **로그인 시각(platform-services PR 163, 커밋 f7fec31f, 에픽 병합됨)**: 세션 항목에 처음 로그인한 시각 `createdAt`(epoch 초)을 저장한다. 회전해도 바꾸지 않고, 다시 로그인하면 새 값을 쓴다(`DynamoTokenSessionAdapter.java:173-181,247-257`).
  - **갱신 거부(같은 PR)**: `createdAt`이 없거나 계정의 `revokedAfter` 이하(같은 초 포함)이면 갱신을 거부한다. 회전은 계정이 `ACTIVE`인지와 이 비교를 같은 트랜잭션의 조건으로 확인한다(`DynamoTokenSessionAdapter.java:155-157,170-188`).
- **Dev AI 경로(코드)**: `pk=RT#<sha256(원문)>`, `sk=TOKEN`과 `pk=ACCT#<id>`, `sk=RFAM#<familyId>`를 쓴다(`DynamoRefreshTokenAdapter.java:57-78,131-133,359-373`). Aurora `refresh_token` 행의 이전 대상이 아니다.

| Aurora 원천 | DynamoDB 대상(일반 경로) | 변환 | 비고 |
|---|---|---|---|
| `refresh_token.refresh_token_id` (V1:50-57, 순번 PK) | 대상 없음 | 옮기지 않음 | Dynamo는 계정 ID와 토큰 해시로 식별 |
| `refresh_token.refresh_token` (V1:58, 원문 최대 500자, UNIQUE V1:67) | `GSESS#<accountId>`의 `tokenHash`, `GSESS_TOKEN#<sha256>` 키 | 옮기지 않는다(재로그인). 해시로 바꿔서도 옮기지 않는다 | 원문 이관 자체가 노출 위험(설계 §8.4). 원문은 어떤 산출물에도 남기지 않는다 |
| `refresh_token.account_id` (V1:59, UNIQUE V2:1-2) | `GSESS#<accountId>` 키와 `accountId` | 옮기지 않는다 | 계정당 1행 제약이 키로 표현된다 |
| `refresh_token.user_id` (V1:60) | 대상 없음 | 옮기지 않음 | 값의 출처 미확인. 개인정보일 수 있어 이관 산출물에 값을 남기지 않는다 |
| `refresh_token.token_expires_at` (V1:61) | `expiresAt` (`DynamoTokenSessionAdapter.java:211,298-300`) | 옮기지 않는다 | 이 속성은 ISO 문자열이다. §4.3의 epoch 초 규칙과 다른 현재 코드다 |
| `refresh_token.created_at` (V1:62) | 이름이 같은 `createdAt`이 있으나 새 저장소에서 로그인한 시각이다(PR 163) | 옮기지 않음 | 새 로그인이 새 값을 쓴다 |
| `refresh_token.updated_at` (V1:63) | 이름이 같은 `updatedAt`이 있으나 런타임 쓰기 시각이다(`DynamoTokenSessionAdapter.java:212`) | 옮기지 않음 | 새 로그인이 새 값을 쓴다 |
| `refresh_token.created_by` (V1:64)·`refresh_token.updated_by` (V1:65) | 대상 없음 | 옮기지 않음 | 값의 출처 미확인 |

### 1.5 제품 설정·가입 상태

`product_clients`는 코드에 정한 목록을 쓰므로 DynamoDB 항목을 만들지 않는다(§1.5a). 나머지 두 테이블은 기준 커밋에 DynamoDB 키를 쓰는 코드가 없다. 두 테이블의 대상 키는 설계 §8.1의 **후보**이고, 속성 이름은 이 명세가 제안하는 **후보**다. 확정은 UNK-H에서 한다.

#### 1.5a `product_clients` (Carelog 시드 2행 V1:91-95)

**테이블에 저장하지 않는다(코드, platform-services PR 162, 커밋 8a00d6c2).** DynamoDB 저장소와 일반 경로 설정(`platform.identity.general-path.enabled`, 기본 꺼짐)을 켜면 플랫폼 코드에 정한 목록으로 클라이언트를 확인한다(`adapter/productclient/FixedProductClientReader.java:26-28`, `IdentityDynamoStoreConfiguration.java:238`). `PRODUCT_CLIENT#` 항목은 만들지 않는다. 이전 후보였던 `PRODUCT_CLIENT#` 키는 쓰지 않는다.

- 목록은 `carelog-web`(CARELOG, WEB)과 `carelog-mobile`(CARELOG, MOBILE)이다. 목록에 없는 클라이언트는 거부한다.
- 클라이언트를 더하거나 끄려면 코드를 바꿔 검수하고 배포한다.
- 이전 실행 조건: 대상 환경의 실제 `product_clients` 행을 코드 목록과 비교한다. 시험은 migration이 넣은 행만 비교하므로(`IdentitySchemaMigrationTest`), 환경에서 따로 바뀐 행은 이 비교로 확인한다. 다르면 전환을 멈춘다.

| Aurora 원천 | 코드 목록 | 변환 | 비고 |
|---|---|---|---|
| `product_clients.id` (V1:75, 순번 PK) | 대상 없음 | 옮기지 않음 | `clientId`로 식별 |
| `product_clients.client_id` (V1:76, UNIQUE V1:82, 형식 CHECK V1:83-84) | `clientId` | 옮기지 않음. 값만 비교 | 형식은 `ProductClientIdPolicy`가 검사한다 |
| `product_clients.product` (V1:77, CHECK V1:85-86) | `product` | 옮기지 않음. 값만 비교 | `CARELOG·FINANCE_HARNESS·DEV_HARNESS` |
| `product_clients.channel` (V1:78, CHECK V1:87-88) | `channel` | 옮기지 않음. 값만 비교 | `WEB·MOBILE·IOS·ANDROID` |
| `product_clients.enabled` (V1:79) | 목록에 있으면 사용 가능 | 옮기지 않음. 사용 중인 행만 목록에 있어야 한다 | 끈 클라이언트는 목록에 두지 않는다 |
| `product_clients.created_at` (V1:80)·`product_clients.updated_at` (V1:81) | 대상 없음 | 옮기지 않음 | 변경 이력은 코드 저장소에 남는다 |

#### 1.5b `carelog_registration_operation` (V3:20-30)

이 기록을 옮길지는 **미정**이다(O-22). 추천은 옮기지 않는 것이다.

- 아래 표는 옮기기로 정했을 때 쓸 후보다. 이전 대상으로 확정한 것이 아니다.
- `PENDING` 행이 있으면 옮길지와 관계없이 전환을 중단한다. 이관 중 쓰기는 금지한다(설계 §8.4).
- 옮길 때의 후보 키는 `pk=REG#CARELOG#<operation_key>`, `sk=OP`다.

| Aurora 원천 | 대상(후보) | 변환 | 비고 |
|---|---|---|---|
| `carelog_registration_operation.operation_key` (V3:21, PK) | 키 `REG#CARELOG#<operation_key>` | UUID 소문자 | 멱등 키 |
| `carelog_registration_operation.account_id` (V3:22, UNIQUE·FK) | `accountId` | 그대로 | 계정당 1건 제약은 §4.2 |
| `carelog_registration_operation.display_name` (V3:23) | `displayName` | 그대로 | 평문 PII(§3) |
| `carelog_registration_operation.original_login_id` (V3:24) | `originalLoginId` | 그대로 | 평문 PII(§3). 재요청 일치 확인에 쓴다 |
| `carelog_registration_operation.original_email` (V3:25) | `originalEmail` | 원문 그대로. 정규화하지 않는다 | 평문 PII(§3). 재요청 일치 확인이 저장 값과의 단순 비교다(`adapter/persistence/CarelogRegistrationStore.java:135`) |
| `carelog_registration_operation.original_credential_revision` (V3:26) | `originalCredentialRevision` | 정수 그대로 | 가입 뒤 비밀번호가 바뀌었는지 보는 값 |
| `carelog_registration_operation.state` (V3:27, CHECK) | `state` | 원문 그대로 | `PENDING·COMPLETED·CONFLICT` |
| `carelog_registration_operation.created_at` (V3:28)·`carelog_registration_operation.updated_at` (V3:29) | `createdAt`·`updatedAt`과 마이크로초 보조 속성 | §4.3 규칙 | 후보 |

완료·충돌 행의 이름·이메일·로그인 ID를 옮길지, 보존 기간을 얼마로 둘지는 정해지지 않았다(O-22).

#### 1.5c `shared_signup` (V6:9-20, Private Beta 공통 가입)

후보 키는 `pk=SIGNUP#<application_id>`, `sk=APP`다. `IN_PROGRESS` 행이 있으면 이관을 중단한다. 운영 행 존재 여부는 설계 UNK-8, 호출 측은 UNK-11이다.

| Aurora 원천 | 대상(후보) | 변환 | 비고 |
|---|---|---|---|
| `shared_signup.application_id` (V6:10, PK, 형식 CHECK) | 키 `SIGNUP#<application_id>` | 원문 그대로 | 트리거가 변경을 막는다 |
| `shared_signup.account_id` (V6:11, UNIQUE, 지연 FK) | `accountId` | NULL이면 속성 없음 | `NOT_STARTED`일 때만 NULL(CHECK V6:19) |
| `shared_signup.state` (V6:12, CHECK) | `state` | 원문 그대로 | `NOT_STARTED·IN_PROGRESS·COMPLETED` |
| `shared_signup.generation` (V6:13, 1 이상) | `generation` | 정수 그대로 | 감소 금지 |
| `shared_signup.ticket_hash` (V6:14, 형식 CHECK) | `ticketHash` | 값만 옮기고 로그에 남기지 않음 | 소문자 hex 64자 |
| `shared_signup.ticket_expires_at` (V6:15) | `ticketExpiresAt`과 마이크로초 보조 속성 | §4.3 규칙 | 티켓 만료의 정본(계약 §3.11.2) |
| `shared_signup.owner_hmac` (V6:16, 형식 CHECK) | `ownerHmac` | 값만 옮기고 로그에 남기지 않음. 재계산하지 않는다 | 이 테이블에는 이메일 원문이 없다. 정규화 변경의 영향은 §4.1 |
| `shared_signup.created_at` (V6:17)·`shared_signup.updated_at` (V6:18) | `createdAt`·`updatedAt`과 마이크로초 보조 속성 | §4.3 규칙 | 후보 |

### 1.6 Dynamo에만 있는 휘발성 항목 (Aurora 원천 없음)

| Dynamo 항목 | 출처 | 이관 여부(추천) | 이유 |
|---|---|---|---|
| `LOGINFAIL` 카운터, `LOGINFAIL-ANON#` | `DynamoCredentialAdapter.java:53-55` | 이관 안 함 | 실패 카운터는 이전 시점 값을 옮기면 잠금 상태가 엉킨다. 이관 전 잠금 해제 상태에서 시작 |
| `REVOKE_PENDING#` 표식 | `DynamoRefreshTokenAdapter.java:63`, `DynamoAccountStatusStoreAdapter.java:43` | 이관 전 0건 확인 후 이관 안 함 | 남은 표식이 있으면 Cutover를 멈춘다(§4 중단 조건) |
| `AUDIT#<10자리 epoch 초>#<uuid>` | `DynamoAuditKeys.java:15,24` | 이관 안 함(기록용). 이관 여부 Owner 결정 | Aurora에는 감사 테이블이 없다. 이관하면 새 원천이 생긴다 |
| `ttl` 속성 | `DynamoCredentialAdapter.java:185-187`, `DynamoRefreshTokenAdapter.java:372`, `DynamoTokenSessionAdapter.java:214,229` | 값은 옮기지 않는다 | 정리용. 판정에 쓰지 않는다(설계 §8.1) |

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

## 3. 비밀·개인정보 취급

| 대상 | 규칙 |
|---|---|
| 비밀번호 해시 (`password_hash`) | 값을 옮기되 출력·로그·리포트에 쓰지 않는다. 샘플 대조는 해시 값 대신 해시 SHA-256 또는 존재 여부로 한다 |
| refresh 원문 (`refresh_token.refresh_token`) | 옮기지 않는다. 추출 파일에도 넣지 않는다 |
| 이메일 HMAC 키 | 키 값은 문서·덤프·Dynamo 어디에도 없다. `keyId`만 기록한다 |
| 티켓 해시·소유자 HMAC (`shared_signup.ticket_hash`, `shared_signup.owner_hmac`) | 값을 옮기되 로그에 남기지 않는다 |
| 평문 이메일 (`platform_accounts.primary_email` → `PROFILE.primaryEmail`) | 개인정보다. 이전 산출물·검증 로그에는 해시 또는 마스킹 값만 둔다 |
| 외부 연결의 이메일 사본 (`external_identities.email_snapshot`) | 개인정보다. 옮기지 않는다. 추출 파일에도 넣지 않는다. Finance 행에는 가입 로그인 ID(이메일)가 들어 있다(`adapter/persistence/FinanceReferenceAccountJpaAdapter.java:59-60`) |
| 가입 시 이메일 (`carelog_registration_operation.original_email`) | 개인정보다. 산출물·로그에 값을 남기지 않는다. 옮길지와 보존 기간은 O-22 |
| 가입 시 이름 (`carelog_registration_operation.display_name`) | 위와 같음 |
| 가입 시 로그인 ID (`carelog_registration_operation.original_login_id`) | 위와 같음. 로그인 ID가 이메일일 수 있다 |
| 로그인 ID (`password_credentials.login_id`) | 개인정보로 다룬다. `LOGIN#<loginId>` 키에도 평문이 들어가므로 키 값을 로그·리포트에 출력하지 않는다 |
| 계정 번호·AWS 계정 ID | 이 명세와 검증 산출물에 기록하지 않는다 |

## 4. 변환 규칙

### 4.1 이메일 정규화와 HMAC 키 버전

규칙은 RPL-562에서 정해졌다: **trim → NFC → 소문자(`Locale.ROOT`)이고, NFKC 결과가 NFC 결과와 다르면 잘못된 이메일로 거부한다.** 이전 도구와 런타임은 같은 함수를 쓴다.

| 항목 | 기준 커밋의 코드 (근거) | 정해진 규칙·남은 일 |
|---|---|---|
| 런타임 키 생성 | trim + NFC + 소문자 (`DynamoAccountRegistrationAdapter.java:147-149`, `core/DevAiEmail.java:25`). NFKC 거부는 기준 커밋에 없었다 | platform-services PR 115가 거부를 넣고 `DevAiEmail.normalize` 하나로 모았다. 에픽에 병합됨(`fb42e1c`, 2026-12-23 확인) |
| 계약 문구 | 계약 §3.11.7의 4번에 있다 | harness-foundation-docs PR 132가 에픽에 병합됨(2026-12-23 확인) |
| 변환기 | `DevAiEmail.normalize`를 그대로 쓴다(`migration/IdentityItemConverter.java:85,131`) | PR 115 병합으로 거부도 함께 적용된다. 거부된 이메일의 계정은 만들지 않고 목록으로 보고한다 |
| 공유 가입 소유자 해시 | NFKC + strip + 소문자 (`application/signup/OwnerBindingHasher.java:51`) | PR 115가 같은 규칙으로 바꿨다. 이미 저장된 `owner_hmac`은 옛 규칙으로 계산됐을 수 있다. 새 규칙을 적용하기 전에 아래 "적용 전 확인"을 한다 |
| Finance 가입 | trim + 소문자. NFC 없음 (`application/FinanceReferenceSignupService.java:43`) | PR 115 범위에 없다. 이미 저장된 값은 이전할 때 위 규칙으로 정규화한다 |
| HMAC 입력 | `"email-index\0" + 정규화 이메일` (`adapter/devai/HmacEmailIndexKeyer.java:31`) | 그대로 |
| 키 형식 | `<keyId>#<hex>` | 그대로. `keyId`를 이전 실행 기록에 남긴다 |
| 키 버전 교체 | 교체 시 기존 `EMAIL#` 항목을 전부 재계산해야 한다. 혼합 상태에서는 중복 검사가 빠진다 | 교체는 이전과 분리된 별도 절차. 이전 중 교체 금지 |

적용 전 확인(`owner_hmac`, 작성 측 안전 조건, PR 132 검수 반영): 새 정규화 규칙이 든 코드를 어떤 환경에 배포하기 전에, 그 환경에 이미 저장된 `owner_hmac` 행이 있는지 먼저 센다.

- 세는 대상은 Aurora `shared_signup`과, 이미 쓰고 있다면 DynamoDB `SIGNUP#` 항목이다. Owner 승인을 받은 읽기 전용 집계로 건수만 출력한다(설계 UNK-8).
- 집계부터 배포까지 가입 쓰기가 꺼져 있음을 확인한다. 확인하지 못하면 센 결과를 쓰지 않는다. 센 뒤에 새 행이 생겼을 수 있기 때문이다.
- 0건이고 그동안 가입 쓰기가 꺼져 있었으면 새 규칙을 적용할 수 있다.
- 1건 이상이면 멈춘다. 이 행에는 이메일 원문이 없고 `owner_hmac`은 바꿀 수 없어서 다시 계산할 수 없다. 규칙에 따라 값이 달라지는 이메일은 소유권 대조에 실패할 수 있다. 처리 방법을 정한 뒤 진행한다.
- 세지 못했으면 UNKNOWN이다. 0건으로 보지 않는다.

순서(추천): PR 115의 변경이 든 코드로만 이전 도구를 실행한다. 그 전 코드로 만든 키에는 거부 조건이 빠져 있을 수 있다.

### 4.2 고유 제약의 Dynamo 표현

| Aurora 제약 | Dynamo 표현 | 충돌 시 처리 |
|---|---|---|
| 이메일 유일성: Aurora에는 제약 없음 (V1:7) | `EMAIL#<HMAC>/OWNER` 조건부 쓰기. 이전 잠금은 §1.3a의 표식 규칙을 따른다 | 같은 이메일 두 계정 → 중단(§4.4). 자동 병합 금지(설계 §8.3) |
| 로그인 ID: `UNIQUE (login_id)` (V1:21) | `LOGIN#<loginId>/OWNER` `attribute_not_exists` (`DynamoAccountRegistrationAdapter.java:98-101`) | 충돌 → 중단 |
| 외부 연결: `UNIQUE (provider, provider_subject)` (V1:42) | `google`은 `EXT#google#<subject>/OWNER` `attribute_not_exists`(`DynamoGoogleAccountAdapter.java:121-124`). `kakao`는 같은 형식의 후보. `finance-reference`는 subject가 계정 UUID라서 `ACCT#<id>/ENT#FINANCE_HARNESS` `attribute_not_exists`가 계정당 1건을 표현한다(O-19 확정, §1.2b) | 충돌 → 중단 |
| 계정당 refresh 1행: `UNIQUE (account_id)` (V2:1-2) | `GSESS#<accountId>/SESSION` 키 하나(`DynamoTokenSessionAdapter.java:43-44`) | 해당 없음(옮기지 않음, O-16) |
| refresh 원문: `UNIQUE (refresh_token)` (V1:67) | `GSESS_TOKEN#<sha256>/TOKEN` 키 | 해당 없음(옮기지 않음, O-16) |
| 제품 클라이언트: `UNIQUE (client_id)` (V1:82) | 항목 없음. 코드 목록에서 ID마다 하나만 둔다(§1.5a) | 해당 없음(옮기지 않음) |
| Carelog 가입: `PRIMARY KEY (operation_key)` (V3:21) | `REG#CARELOG#<operation_key>/OP` `attribute_not_exists` (후보) | 충돌 → 중단 |
| Carelog 가입: `UNIQUE (account_id)` (V3:22) | 위 키만으로는 표현되지 않는다. 계정 쪽 잠금 항목을 같은 트랜잭션으로 쓰는 방식이 후보다(키 미정, UNK-H) | 같은 계정 2건 → 중단 |
| 공유 가입: `PRIMARY KEY (application_id)` (V6:10) | `SIGNUP#<application_id>/APP` `attribute_not_exists` (후보) | 충돌 → 중단 |
| 공유 가입: `UNIQUE (account_id)` (V6:11) | Carelog 가입과 같다. 계정 쪽 잠금 항목이 후보다(키 미정, UNK-H) | 같은 계정 2건 → 중단 |
| 계정 1:1 자격: `password_credentials` PK=`account_id` (V1:20) | `ACCT#<id>/CRED#PASSWORD` `attribute_not_exists` | 충돌 → 중단 |
| 계정 상태 항목(이미 있는 mirror 행) | `version`·`accountStatus`·`devAiAccess`를 비교한다. 모두 같으면 건너뜀. 하나라도 다르면 격리(덮어쓰기 금지). 두 마커는 비교하지 않고 기존 값을 유지한다 | 조용한 덮어쓰기는 Dynamo 쪽 최신 상태(예: 회수 마커)를 지운다 |

#### 4.2a 트리거·CHECK의 Dynamo 표현

DynamoDB에는 트리거와 CHECK가 없다. 같은 보장은 조건부 쓰기와 앱 검증으로 옮겨야 한다.

| Aurora 규칙 | 보장하는 것 | Dynamo 표현 |
|---|---|---|
| `password_credential_revision_trigger` (V3:4-17) | 비밀번호 해시가 바뀌면 `credential_revision`이 1 오른다. 감소 금지 | 해시와 `credentialRevision`을 한 쓰기로 바꾸고 읽은 revision을 조건으로 건다(설계 §8.1). 구현 여부는 이 작업에서 확인하지 않았다 |
| `shared_signup_guard_update_trigger` (V6:24-48) | ① `application_id`·`owner_hmac` 변경 금지 ② `generation` 감소 금지 ③ `COMPLETED`는 최종 상태 ④ `IN_PROGRESS`에서 `NOT_STARTED`로 되돌리기 금지 ⑤ 한 번 정한 `account_id` 변경 금지 | 후보: 모든 갱신에 읽은 `state`·`generation`·`accountId`를 조건으로 걸고, `ownerHmac`은 갱신식에 넣지 않는다. 코드 없음 |
| `shared_signup_account_state_check` (V6:19) | `NOT_STARTED`일 때만 `account_id`가 없다 | 후보: 상태 전이와 `accountId` 쓰기를 한 갱신으로 묶는다 |
| 지연 FK (V6:11) | 가입 행을 먼저 잡고 같은 트랜잭션에서 계정을 만든다 | 후보: 가입 항목 갱신과 계정 항목 생성을 한 `TransactWriteItems`로 묶는다 |
| 형식·값 CHECK (V1:83-88, V3:27, V4:6-8, V5:8-9, V6:10,12-14,16) | 허용 값과 형식 | 쓰기 전 앱 검증. 이전 때는 §4.4에 따라 벗어난 값을 격리한다 |

### 4.3 시간·enum

| 항목 | 규칙 |
|---|---|
| 시각 단위 | epoch 초, Number(RPL-561). 초는 내림한다(`migration/IdentityItemConverter.java:117-119`). 예외: 일반 경로 세션의 `expiresAt`은 현재 ISO 문자열이다(§1.4, 옮기지 않음) |
| 원본 정밀도 | 버리지 않는다. `<속성>Micros`(epoch 마이크로초, Number)에 원본 값을 함께 쓴다(RPL-565, `migration/IdentityItemConverter.java:39-43`). 현재 코드에 있는 속성은 `createdAtMicros`·`updatedAtMicros`·`linkedAtMicros`다. §1.5b·§1.5c의 테이블도 같은 방식을 추천한다(후보) |
| 역변환 | 보조 속성이 있으면 그 값을 쓰고, 초 값과 맞지 않으면 실패로 보고한다. 보조 속성이 없으면 초 × 1,000,000으로 읽는다. 이 값은 원본 정밀도가 아니다(`migration/IdentityReverseItemConverter.java:304-335`) |
| 런타임 갱신 | 런타임이 `updatedAt`을 바꾸면 `updatedAtMicros`를 지운다. 낡은 마이크로초로 되돌리지 않기 위해서다(`DynamoAccountStatusStoreAdapter.java:41-42`) |
| 비교 | UTC 기준으로 초와 마이크로초를 각각 비교한다 |
| enum | 값 집합 밖의 값(CHECK 위반이 없어도 Dynamo 코드가 모르는 값)은 중단한다. 추정 매핑 금지 |
| bool | 옮길 열이 없다. `product_clients.enabled`는 테이블에 저장하지 않는다(§1.5a) |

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
| 정규화 일치 | 같은 원문을 이전 도구와 런타임 `DevAiEmail.normalize`(§4.1)에 넣고 HMAC 키를 비교. NFKC 거부 대상도 양쪽이 같은지 확인 | 불일치 0 |
| 이메일 잠금 소유자 유지 | 합성 데이터로 이전 잠금을 만든 뒤 이메일 가입·Google 가입·이메일 인증 확인 세 경로에서 소유자와 표식이 유지되는지 확인. 이전 실행 전에 §1.3a 선행 조건 두 가지가 이전 대상 환경에서 충족됐는지도 확인 | 소유자 변경 0, 표식 해제 0 |
| 시간 | 초 속성은 원본의 내림 값과, 마이크로초 속성은 원본 값과 비교 | 차이 0 |
| 외부 연결 | `external_identities`를 provider별로 집계해 대상 항목 수와 비교. Finance 자격은 `isFinanceEnrolled` 결과를 이전 전후로 비교하고, `ENT#FINANCE_HARNESS`의 `state`·`grantedAt`·`source`를 §1.2b와 비교 | 차이 0, 거부 0 |
| 제품 클라이언트 | 대상 환경의 `product_clients`에서 사용 중인 행의 `client_id`·`product`·`channel`을 코드 목록과 비교(읽기 전용, Owner 승인 후) | 차이 0 |
| 비밀 | 해시 값은 SHA-256 요약으로만 비교 | 원문 출력 0 |
| 체크섬 | 항목별 정규화 JSON의 SHA-256(휘발 필드 제외) | 원본과 일치 |
| 재실행 | 같은 적재를 두 번 실행 | 두 번째 쓰기 0건 |
| 중단 복구 | 중간 중단 후 체크포인트에서 재개 | 최종 결과 동일 |
| 역변환 | Dynamo → Aurora 역 매핑 후 체크섬 비교 (설계 §8.5 M5). 옮기지 않는 열(§1.2·§1.2a·§1.4·§1.5a)은 비교에서 빼고 그 목록을 결과에 적는다. `primary_email`은 정규화한 값끼리 비교한다(§4.1, 원문 표기는 되돌릴 수 없다). `REVOKED` 자격은 §1.2b를 따른다 | 일치 |
| 회수 유지 | 합성 데이터로 이전 → 회수 → 역변환 → 재이전을 차례로 실행하고, 역변환 뒤 Aurora 판정과 재이전 뒤 DynamoDB 판정을 각각 확인한다. 회수 전 시점으로 백업 복원한 뒤에도 확인한다 | 회수된 계정은 모든 단계에서 거부. 통과 0건 |
| 회수 계정 이전 | 합성 데이터로 회수 목록에 있는 계정을 이전하고 자격 항목을 확인한다. `provider_subject` 불일치 행과 자격 행이 없는 계정도 넣는다 | 회수 계정은 모두 `REVOKED`와 목록의 `revokedAt`. 불일치 행은 격리. 자격 행이 없는 계정은 항목 0, 건수 보고 |
| 새 가입·부여 | 합성 데이터로 가입, 코드만 맞는 확인, 비밀번호만 맞는 확인, 둘 다 맞는 확인, 부여를 차례로 실행한다. `REVOKED`·알 수 없는 상태·`ACTIVE`가 아닌 계정의 부여도 시도한다 | 둘 다 맞을 때만 `ACTIVE`. 인증까지 자격 항목 0. 거부 대상의 `GRANTED` 0 |
| 회수 목록 확인 | 합성 데이터로 부여를 시도한다. (가) 자격 항목은 없지만 회수 목록의 계정 `CUR`이 `REVOKED`인 계정 (나) 회수 목록의 머리·맞댐·`CUR`을 확인하지 못한 경우 (다) `CUR`이 `REVOKED`인데 자격이 `GRANTED`인 계정(어긋남) (라) 떠남 표시(`retired`) 또는 회복 표시(`recovery`)가 있는 짝에 연결한 경우 | 네 경우 모두 거부. `GRANTED` 0. (다)는 경보까지 확인 |
| 시험 계정 | 설정으로 고른 시험 계정 중 자격 행이 없는 계정을 전환 전에 집계(읽기 전용, Owner 승인 후) | 정식 부여 여부가 정해지지 않은 계정 0 |

## 6. UNKNOWN과 Owner 결정 필요 항목

### 6.1 Owner 결정 (추천 1개씩)

| # | 결정 | 추천 | 버리는 것 |
|---|---|---|---|
| O-17 | Dynamo 휘발 항목(LOGINFAIL, REVOKE_PENDING, AUDIT)의 이관 범위 (§1.6) | 휘발 항목은 이관 안 함, AUDIT은 감사 요건이 생기면 별도 결정 | 이전 시점의 잠금·감사 연속성 |
| O-18 | Aurora `primary_email` 중복 계정 처리 (UNK-1 결과에 따라) | 중복 발견 시 이전 중단, Owner가 계정별로 정함. 자동 병합 금지 | 빠른 전환 |
| O-20 (신규) | 비밀번호 없는 계정의 이전 (§1.2a) | 존재 여부를 먼저 집계한다(UNK-K). 있으면 비밀번호 항목 없이 옮기도록 변환기를 바꾼다. 0건이면 지금의 거부를 유지한다 | 집계 전에 변환기를 바로 바꾸는 것 |
| O-21 (신규) | 옮기지 않는 시각 열(`password_credentials`의 두 시각, `external_identities.updated_at`)의 보존과 `linkedAt` 출처 | 옮기지 않고 원본 스냅샷에만 보존한다. `linkedAt`은 `created_at`으로 채운다 | 역변환만으로 이 열을 복원하는 능력 |
| O-22 (신규) | 완료·충돌 상태인 Carelog 가입 기록(이름·이메일·로그인 ID 포함)을 옮길지와 보존 기간 (§1.5b) | 옮기지 않는다. 재요청 확인에 필요한 기간은 먼저 정한다 | 전체 이력을 새 저장소에 남기는 것 |
| O-23 (신규) | 격리 계정이 남아 있을 때의 전환 조건. (가) 격리 0건이어야 전환한다 (나) 격리 목록을 Owner가 계정별로 확인하고, 롤백 대조에서 따로 처리한다 | (가). 격리 계정은 DynamoDB에 없고 Aurora에만 있어서, 남겨 두면 역변환 대조가 실패로 끝난다 | 격리 계정을 남긴 채 먼저 전환하는 일정 |

O-24~O-29는 RPL-564에서 나온 새 가입의 미결 항목이다(계약 부록 R.4). 추천이 없으면 "없음"으로 적는다.

| # | 결정 | 추천 | 정할 시점 |
|---|---|---|---|
| O-24 (신규) | Finance용 인증 코드 요청·확인 경로와 요청 형식 | 없음 | 구현 전 |
| O-25 (신규) | Carelog 가입도 이메일 인증 뒤 활성화할지 | 없음 | DynamoDB 저장소의 Carelog 가입을 켜기 전 |
| O-26 (신규) | Carelog 가입에서 이메일 유일성을 Identity가 책임지는지 | Identity가 책임진다 | DynamoDB 저장소의 Carelog 가입을 켜기 전 필수 |
| O-27 (신규) | 인증 메일 문구 | 없음 | 메일을 보내기 전 |
| O-28 (신규) | 회수 목록의 보관 위치, 완전성 확인 방법, 조회 방법. 방향은 Owner 승인(DEC-214, 전용 테이블, 확인 불가 시 Finance 차단). 테이블 이름·권한 Plan과 빈 목록 열기 절차는 구현 전 별도 승인 | 계약 부록 R.2 설계를 따르고 열기 절차를 거친다(확정 아님) | 부여 동작을 켜기 전 필수 |
| O-29 (신규) | 인증하지 않은 가입이 만료된 뒤 로그인 ID 잠금(`LOGIN#`)을 넘겨받는 방법 | 이메일 잠금과 같은 조건으로, 같은 트랜잭션에서 넘겨받는다 | Finance 가입 경로를 열기 전 필수 |
| O-30 (신규, RPL-565) | 회수 기록(`EVT`·`REQ#`·`ACC#`)의 보존 기간과 탈퇴 계정 처리. 부록 N.2·N.5와 충돌 | 법률 검토 전에는 지우지 않는다. 이 기능은 결정 전 켜지 않는다 | 회수 기능을 켜기 전 필수 |
| O-31 (신규, RPL-565) | 재부여 승인 방식(운영 역할 한 명인지 두 명인지, 승인 티켓 위치) | 승인 티켓 번호 필수, 한 명 실행 | 재부여 기능을 켜기 전 |
| O-32 (신규, RPL-565) | Aurora로 되돌리는 동안의 Finance 부여·회수 방법 | 되돌리는 동안 Finance 부여·회수를 모두 닫는다 | 되돌리기 절차를 쓰기 전 |
| O-33 (신규, RPL-565) | Identity 테이블의 맞댐 항목 1건 추가. 거부 시 이 설계는 성립하지 않는다(대안은 주기 점검뿐이며 권장하지 않는다) | 승인 | 테이블 설계 승인 때 |
| O-34 (신규, RPL-565 5차) | 회복 때 운영 역할에 주는 Identity 테이블 Scan 권한(개인정보가 든 전체 읽기) | 회복에 필요한 최소 범위만 주고, 승인 전에는 회복 기능을 켜지 않는다 | 회복 기능을 켜기 전 |
| O-35 (신규, RPL-565 5차) | 두 쪽이 모두 바뀌거나 표시가 있으면(회복) 모든 Finance 이용자를 티켓으로 다시 부여받게 하는 정책. 거부되면 회복 절차를 쓰지 않고 Finance를 닫힌 채 둔다 | 대가를 알고 승인한다. 회복을 피할 수 있으면 (나) 경로를 쓴다 | 회복 절차를 쓰기 전 |
### 6.1a 이미 정해져 닫힌 항목

| # | 정해진 내용 | 근거 | 상태 |
|---|---|---|---|
| O-14 | 시각은 epoch 초 숫자. 원본 마이크로초는 보조 속성에 보존 | RPL-561(`DynamoAccountProfileMapper.java:60,102-113`), RPL-565(`migration/IdentityItemConverter.java:39-43`) | 에픽 코드 반영 |
| O-15 | 이메일은 trim → NFC → 소문자, NFKC 결과가 다르면 거부 | RPL-562, platform-services PR 115, harness-foundation-docs PR 132 | 규칙은 정해졌고 두 PR은 에픽에 병합됨. 배포 전에 저장된 `owner_hmac` 행을 확인한다(§4.1) |
| O-12 | 인증 근거 없는 이전 계정의 이메일 잠금은 `legacyUnverified` 표식으로 보호한다. 선행 조건은 세 경로(이메일 가입·Google 가입·이메일 인증 확인)의 검사 반영과 출처 기준 확정(DEC-182)이고, 그 전에는 이전 잠금을 쓰지 않는다. 재인증 흐름은 전환 전에 확정한다(§1.3a) | Owner 결정 2026-12-22, 계약 부록 R.1 | 규칙 확정. 선행 조건 충족은 이전 실행 전에 확인한다. 재인증 흐름은 UNK-J |
| O-16 | 기존 세션·refresh는 옮기지 않고 전환 때 한 번 다시 로그인한다(§1.4, 설계 O-7과 같은 항목) | Owner 결정 2026-12-22, 계약 부록 R.3 | 확정 |
| O-19 | Finance 이용 자격은 `ACCT#<id>` / `ENT#FINANCE_HARNESS`에 둔다. 속성은 `state`·`grantedAt`·`revokedAt`·`source`(§1.2b) | Owner 결정 2026-12-22, 계약 부록 R.2 | 확정. 계약 개정을 코드보다 먼저 반영. 새로 부여할 때의 규칙은 계약 부록 R.4(RPL-564) |

### 6.2 UNKNOWN (추측하지 않음)

| # | 항목 | 왜 중요한가 | 확인 방법 |
|---|---|---|---|
| UNK-1 | 운영·DEV Aurora에 같은 이메일을 가진 계정이 있는가 (설계 §5.2와 같음) | 이메일 충돌 | 읽기 전용 집계, Owner 승인 후 |
| UNK-B | Aurora에 저장된 `login_id`의 대소문자·공백 분포와 Dynamo 완전 일치 비교의 차이. Dev AI 신규 가입은 ASCII 소문자로 바꾼다(`core/DevAiLoginId.java:21-43`) | 로그인 실패 또는 중복 로그인 ID | 데이터 집계(Owner 승인 후) |
| UNK-3 | BCrypt 파라미터와 Dynamo 쪽 인코더 설정 일치 여부 (설계 §5.2와 같음) | 해시 그대로 이전 가능 여부 | 두 설정 코드 비교 |
| UNK-E | 상태 값 `WITHDRAWN`의 Dynamo 대응과 `version` 0 대 1의 의미 (`SUSPENDED`는 §1.1 근거로 확인됨) | 상태 1:1 매핑 확정 | 상태 전이 코드·계약 §3.2 확인 |
| UNK-J | 원래 소유자가 `legacyUnverified` 잠금을 재인증으로 푸는 흐름 | 해제 경로가 없으면 이전 계정의 이메일이 계속 잠긴다. 전환(Cutover) 전에 확정해야 한다(O-12) | 재인증 흐름 설계와 Owner 결정(이 명세 범위 밖) |
| UNK-H | `REG#CARELOG#`, `SIGNUP#` 키 형식과 속성 이름·타입, 계정당 1건 잠금 방식 | 설계 §8.1 후보가 코드에 없다 | 구현 PR 또는 platform-infra 확인 |
| UNK-K | `external_identities`의 provider별 행 수(`kakao`·`finance-reference`·그 밖)와 비밀번호 없는 계정 수 | 현재 변환기가 거부하는 양과 이전 대상 집계와 O-20 결정에 필요 | 읽기 전용 집계(Owner 승인 후) |
| UNK-7 | `identity-table`·`account-status-table` 실제 이름과 Terraform 정의 (설계 §5.2와 같음) | 키 구조 검증 | platform-infra 읽기 전용 확인(이번 범위 밖, NOT_RUN) |
| UNK-10 | Carelog 측 `organizationId`·`publicId` 매핑 출처 (설계 §5.2와 같음) | 제품 연결 항목 | carelog-be 읽기 확인(이번 범위 밖, NOT_RUN) |
| UNK-11 | 공유 가입 내부 API 호출 측 (설계 §5.2와 같음) | 가입 상태 이전 | 호출 측 저장소 확인(이번 범위 밖, NOT_RUN) |

## 7. 이번 작업의 검증 상태

- 열 누락 검사: V1~V6 SQL에서 `CREATE TABLE`과 `ADD COLUMN`의 열을 스크립트로 뽑아 이 문서 §1의 `테이블.열` 표기와 대조했다. 54개 중 누락 0, 원본에 없는 표기 0.
- 줄 번호 확인: 인용한 코드 줄을 스크립트로 기준 커밋에서 뽑아 내용과 대조했다.
- 지식 문서 검사: CI와 같은 고정 커밋(oh-my-ai f0713031)의 `knowledge check`를 1회 실행했다. 결과 PASS. 이 파일은 `knowledge-manifest.json`에 등록되지 않았다(검사 목록 밖, 실패 아님).
- 데이터·AWS·DB 조회: NOT_RUN(승인 없음, 범위 밖).
- 테스트 실행: NOT_RUN(문서 전용 작업).
