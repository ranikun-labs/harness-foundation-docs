# 차세대 서버리스 플랫폼 전환 로드맵 · Backend Foundation · 저장소 전환 · Migration Toolkit 설계 (RPL-566)

- 문서 상태: proposed (설계 제안. Owner 승인 전 결정 문서 아님)
- 범위: 장기 방향(Lambda + DynamoDB 중심 전환)의 판정 기준, Backend Foundation 구조, 저장소 전환 가능성 조건, Migration Toolkit 설계
- Canonical owner: `harness-foundation-docs`
- 이 문서는 신규 저장소 생성, 패키지 게시, 라이선스 변경, 인프라 전환, Migration·Cutover 실행을 허가하지 않는다. 이 문서는 실행 허가가 아니다.
- 계약 변경 없음. 이 문서는 기존 계약·ADR을 바꾸지 않고, 바꿀 때 필요한 조건과 목록만 적는다.
- 사실 기준: 2026-12-19, `origin/dev` `10e63fe`. 코드 근거는 읽기 전용 체크아웃에서 직접 다시 확인했다. 확인하지 못한 항목은 UNKNOWN으로 표시한다.
- 단가·비용: 모든 금액은 **가정값**이다. 서울 리전 공식 단가는 확인하지 않았다.
- 측정 수치: 이 문서의 실측 수치는 RPL-536의 Health Check 기동 실측뿐이다. 로그인 성능 수치로 쓰지 않는다.

## 관련 문서

| 문서 | 상태 | 이 문서와의 관계 |
|---|---|---|
| [ADR-0025 Relational-first Design, DynamoDB-first Runtime](../../adr/ADR-0025-relational-first-dynamodb-first-runtime.md) | `proposed` / `accepted_with_constraints` (정책 방향만) | 데이터 전략 전제(§2). 이 문서는 ADR을 바꾸지 않는다 |
| [Identity DynamoDB 전환 통합 설계](./identity-dynamodb-transition-design.md) | Proposed (dev) | Identity 세부 설계. 이 문서는 전략 층만 다룬다 |
| [AWS v2 최적화 로드맵](./aws-v2-optimization-roadmap.md) | dev 기준 문서 | 비용·배치 비교 원본. 기준 구성에 drift 있음(X6) |
| [Platform v2 인증 계약](../../contracts/backend-service-foundation/platform-v2-auth-contract.md) | dev 기준 계약 | §3.2 DynamoDB 원천 개정 블록은 DEC-170(2026-12-18)로 **발효**됐다(§2 표 참조) |
| [Identity 전환 현황·갭 분석 (LM, PR #127)](https://github.com/ranikun-labs/harness-foundation-docs/pull/127) | **미병합** (base `epic/RPL-559-identity-dynamodb`, open) | 논리 모델 초안. dev 링크로 쓰지 않는다 |
| Identity DynamoDB 전체 이관 문서 (`identity-dynamodb-full-migration.md`) | **에픽 브랜치에만 있음** (`epic/RPL-559-identity-dynamodb`) | dev에 없음. 근거 인용만 하고 링크하지 않는다 |
| platform-services PR #112 (RPL-561) | **미병합** (base `epic/RPL-559-identity-dynamodb`, open) | DynamoDB 계정 상태 포트 판정 동등성 시험. 근거 후보 |
| platform-services PR #113 (RPL-450) | 미병합 (base `dev`, open) | Dev AI 비인증 경로 IP 단위 요청 제한. 이 문서의 Identity 근거가 아니다 |

---

## §1. 결론 요약

1. 장기 방향은 "Identity·Dev AI·OAuth·MCP는 Lambda + DynamoDB, Carelog는 PostgreSQL 유지, Finance 저널은 측정 후 DynamoDB 검토"다.
2. 고정비의 주범은 DB 엔진이 아니라 NAT, 상시 ECS task, ALB다. S1(NAT 끄기 + scale-to-zero + Identity Lambda)에서 대부분 줄어든다(가정값).
3. S2(Carelog만 PostgreSQL)와 S3(전부 DynamoDB)의 월 비용 차이는 몇 달러 수준(가정값)이다. 따라서 Carelog 전환 근거는 비용이 아니라 첫 요청 지연과 운영 복잡도여야 한다.
4. Backend Foundation은 지금 라이브러리로 만들지 않는다. 두 번째 도메인(Finance 저널)이 생길 때 추출하고, 첫 추출 후보는 DynamoDB 트랜잭션 어댑터다.
5. 제품 데이터 Migration은 P0~P4 단계로 나누고, Cutover(P3)와 불가역 단계(P4)는 각각 Owner 승인을 받는다.

## §2. 이미 정해진 전제 (재론하지 않음)

| 전제 | 근거 | 재확인 결과 |
|---|---|---|
| 신규·Identity 운영 저장소 기본값은 DynamoDB On-demand | ADR-0025 §2 항목 2 (`docs/adr/ADR-0025-...md` :51) | 확인 |
| Finance·Carelog는 당분간 Aurora 유지 | ADR-0025 §2 항목 5 (:54) | 확인 |
| 전환 방식은 Export → Transform → Validate → Import → Reconcile → Cutover | ADR-0025 §2 항목 3 (:52) | 확인 |
| 범용 Converter, 자체 ORM, 영구 dual-write, AOP 가로채기 금지 | ADR-0025 §3 (:58) | 확인 |
| ADR 상태 proposed / accepted_with_constraints (정책 방향만) | ADR-0025 머리말 (:4-6) | 확인 |
| Identity 인증 정본 DynamoDB, 기존 userId·인증·인가 계약 유지 | ADR-0025 §2 항목 4 (:53) | 확인 |
| 인증 계약 §3.2 원천 = DynamoDB `account_status` | 계약 §3.2 개정 블록 (:160-163, 발효 표기 `발효(DEC-170, 2026-12-18)`), 활성 규칙 §0.1 (:57-60) | **확인(dev 10e63fe)**: 블록 헤더가 발효로 표기되고 §0.1이 발효 뒤 개정 블록 우선을 정한다. 본문 :156 Aurora 문구는 이력으로 남아 있다. DEC-170은 dev decision-log :6766에 accepted로 있고, activation-bundle §2.1(:41, A1)이 개정 블록 묶음을 발효 대상으로 든다. 개정 블록 안 `[제안]`·`[미결]` 항목은 발효 미확정(계약 :26) |
| Mapper는 Adapter 내부 | transition-design §5 항목 5 (:190) | 확인 |
| 포트 계약 테스트는 추상 테스트 1개 + JPA·DynamoDB Local 구현 | transition-design §5 항목 4 (:189) | 확인 (현재 빈 기반 클래스, X4) |
| OAuth·MCP Lambda는 Node, Consent 쓰기 주체는 OAuth Lambda 하나 | transition-design §6.3 (:234-238) | 확인 |
| 토큰 1단계 HMAC 유지, 2단계 ES256+JWKS는 별도 결정 | transition-design S7 (:204) | 확인 |
| 이관은 일회성 CLI, refresh 미이전·재로그인 1회 | transition-design §7 (:246, :256) | 확인 |

---

## §3. 서비스·데이터 영역 판정 (Track D)

### 3.1 현황 요약

| 구성 요소 | 현재 런타임 | 근거 (dev 기준) | 비고 |
|---|---|---|---|
| Gateway (SCG) | ECS | 운영 구성 문서 | Redis blacklist, Lua RateLimiter |
| Platform Core | ECS, Aurora JPA + Redis | `platform-services` dev | 계정·세션 정본(Aurora) |
| Identity Lambda | Java 21, SnapStart, Non-VPC, DynamoDB | `platform-infra` `environments/dev/identity-lambda/main.tf` :283, :300 (snap_start), :308 (Non-VPC) | 전환 Slice 1 대상 |
| Dev AI OAuth·MCP | Node Lambda | transition-design :42 | 재사용 |
| ecs-wake | Python Lambda, 128MB, 타임아웃 10초, 예약 동시성 2 | `platform-infra` `environments/dev/ecs-wake/main.tf` :100-110 | ECS 소멸 시 폐기 |
| Carelog BE | ECS, Java 17 / Boot 3.4, Aurora JSONB + Redis, Kakao egress | `carelog-be` CLAUDE.md, 빌드 설정 | 전환 대상 아님(단기·장기) |
| Finance BE | ECS, Java 21 / Boot 4.1, Aurora | `finance-harness-be` | 저널만 장기 검토 |

- 배치·스케줄러: Carelog의 `@Scheduled`·`@Async` 0건(재확인). Finance는 `finance-harness-be` 34be0ef에서 `@Scheduled`·`@Async` 0건(.kt·.java). Spring 외 스케줄러는 미확인(U-2 잔여).
- NAT: `platform-infra` 3445530 `environments/dev/shared/variables.tf` :46-49 `enable_nat_gateway`, 기본값 `true`(:49) 확인.

### 3.2 Finance 저널 vs Carelog 데이터 패턴

| 항목 | Finance 저널 | Carelog |
|---|---|---|
| 조회 축 | 사용자 1명 기준, 커서 기반 | 조직 테넌트 필터(`TenantAspect`) + 환자·관계 |
| 집계·정렬 | 없음 | COALESCE 기간 정렬, JSONB 검색 |
| 동시성 | revision 조건부 쓰기로 충분(가정) | 비관적 락(`PESSIMISTIC_WRITE`, `CustomerEventRepository.java` :19) |
| 참조 무결성 | 약함 | FK 다수, 무결성 검사 코드 71곳 (Finance 15곳, 재확인 미실시) |
| 판정 | DynamoDB 적합 가능 (PK=user, SK=occurredAt#id, 타입 GSI, TransactWrite + revision) | PostgreSQL 유지 |

- Finance 쿼리 근거: `JournalReadPersistence.kt` :40(동적 SQL), :56(상세 SQL). 질문 수 상한은 UNKNOWN(U-4).

### 3.3 단기·장기 판정표

| 영역 | 단기 (가정) | 장기 | 판정 근거 |
|---|---|---|---|
| Identity·Dev AI·OAuth·MCP·ecs-wake | Lambda + DynamoDB | 유지 (ecs-wake는 ECS 소멸 시 폐기) | ADR-0025 §2 항목 2, 4 |
| Gateway | ECS 유지 | API GW + Lambda authorizer (T-06 로그아웃 마커·blacklist 대체 이후) | 계약 §8·§9 전제 |
| Core 제품 인증 Aurora 테이블 | Aurora | Identity M6 이후 읽기 전용 → 제거 Gate | 전환 단계 |
| Finance 저널 | Aurora + ECS | DynamoDB (M4 측정 Gate 통과 시) | §3.2 |
| Finance 분석 집계(미래) | — | S3 Export + Athena. PostgreSQL 상시 운영 없음 | 상시 비용 회피 |
| Carelog | Aurora + ECS 유지 | PostgreSQL 유지 (scale-to-zero 가능성만 검토) | §3.2, 비용 차이 작음 |
| Shared AI (SSE·장시간, zip 140MB) | ECS | 추가 검토 (응답 스트리밍 또는 SQS 분리) | Lambda 제약 |
| PostgreSQL 유지 + Lambda 앞단 | 비추천 | 비추천 (VPC·NAT·RDS Proxy 비용) | 고정비 역행 |

### 3.4 전환 순서·의존성

```text
[현재] ─▶ ① Identity (RPL-559, S1 Slice)
           │  └ 선행: 계약 §3.2 발효 확인 완료(DEC-170), Identity 포트 TCK
           ├─▶ ② Finance 저널 (M4 측정 Gate 통과 후)
           │      └ 선행: Finance 포트 + JPA 동등성 100%
           ├─▶ ③ Gateway → API GW + Lambda authorizer
           │      └ 선행: T-06 로그아웃 마커 완료
           └─▶ ④ Carelog (조건부, 기본 보류 = S2 추천)
                  └ 선행: 첫 요청 지연 실측(M3) 불만족 시에만
```

- 병행 가능: ① 과 ②의 설계 작업. 구현 순서는 ①이 끝난 뒤.
- 차단: ③은 ① 완료 후에도 T-06 전까지 시작하지 않는다.

### 3.5 고정비 시나리오 (월, 가정값)

| 시나리오 | 구성 | 월 비용(가정) | 메모 |
|---|---|---|---|
| S0 현재 | NAT·ALB·상시 ECS task·Aurora 최소 | 약 $200 이상 | 현재 구성에서 가장 큼 |
| S1 단기 | NAT 끔, scale-to-zero, Identity Lambda | 약 $5~15 + 가동 비례 | 가장 큰 절감 |
| S2 장기 추천 | S1 + Carelog만 PostgreSQL | 약 $1~5 추가 | Carelog Aurora SV2 0 ACU·900초 일시정지 |
| S3 전부 DynamoDB | 전 영역 DynamoDB | 약 0 | S2와 차이는 몇 달러. Carelog 전환 비용 대비 실익 작음 |

- 추천: S2 (O-A 참조).
- Aurora 재개 지연(재개 실측 UNKNOWN, U-5)은 S2에서도 남는다. 첫 요청 지연은 M3로 측정한다.
- NAT를 끄면 Carelog의 Kakao 외부 호출 경로가 바뀐다(O-B 참조, 운영 변경).

### 3.6 측정 계획

| ID | 측정 | 방법 | 통과 기준 |
|---|---|---|---|
| M1 | Health Check 기동 재측정 | RPL-536 절차 재사용, Non-VPC | 기준값 Owner 지정 (로그인 수치 아님) |
| M2 | 로그인 실측 | DEV E2E, 첫 요청 및 warm p50/p95 | Owner 지정 |
| M3 | ECS 깨어남 기준선 | ecs-wake 호출 후 Health 응답까지 | Owner 지정 |
| M4 | Finance 접근 패턴 | RCU·WCU·p95·충돌률, JPA 동등성 100% | Owner 지정 |
| M5 | 비용 환산 | CloudWatch + CUR 기반 실제 청구 | 가정값 대체 |

- 통과 기준 수치는 이 문서에서 정하지 않는다(O-G, O-C와 함께 Owner 결정).

### 3.7 위험

| 위험 | 영향 | 대응 |
|---|---|---|
| SnapStart 스냅샷에 비밀 잔존 | 키 노출 면적 | afterRestore 재생성, 환경변수 고정 (transition-design §6.2) |
| 예약 동시성 값 | 폭주 시 제한 | UNKNOWN(U-6), 실측 후 설정 |
| Aurora + Lambda 연결 폭주 | DB 연결 고갈 | RDS Proxy 보류(O-K), 연결 상한 설정 |
| Non-VPC Lambda는 IAM만 의존 | 네트워크 격리 약화 | IAM 최소 권한 + 테이블 단위 정책 |
| ecs-wake 인증 없음(HMAC 하나) | 무단 기동 | 전환 기간 한정 유지, 인증 추가 검토 |
| 배포 단위 이원화(Lambda·ECS) | 롤백 경로 두 개 | 배포 단위별 롤백 표 작성 |

## §4. Backend Foundation (Track C)

### 4.1 구조 원칙

- platform-core는 모듈러 모놀리스로 유지한다. 독립 서비스는 이미 정해진 OAuth·MCP·Snapshot Lambda만이다.
- Identity 안의 Dev AI 전용 코드는 하위 모듈(`identity-devai`, `identity-devai-web`)로 **패키지 분리만** 하는 후보다(동작 불변, 실제 분리는 승인 후).
- 라이브러리 추출은 재사용 증거가 두 곳 이상일 때만 한다(rule of three).

### 4.2 영역 배치

| 영역 | 배치 | 근거 |
|---|---|---|
| 인증 | 공통 모듈 | ADR-0017 §6.1, ADR-0024 (줄 번호 재확인 UNKNOWN) |
| 토큰 검증 | 공통 verifier 규칙 + Gateway | 검증기 3종 중복(§4.3) |
| 인가 | 제품 전용 | ADR-0024 (재확인 UNKNOWN) |
| 사용자 관리 | 공통 계정·자격·외부 계정 / 제품 User·Membership은 제품 | ADR-0024 |
| 제품 접근 | Dev AI만 `devAiAccess` 예외. 일반 grant는 두 번째 제품 필요 시 계약 개정 | 후보 키 `ACCT#<id>/PRODUCT_LINK#<product>` (full-migration 문서, 에픽 브랜치) |
| OAuth | Dev AI 전용 Lambda | transition-design §6.3 |
| 알림 | 공통 포트 + SES 어댑터 (서비스 아님) | 제품 무관 |
| 감사 | shared-audit 모듈 | ADR-0023 (재확인 UNKNOWN) |

### 4.3 추출 후보 (재사용 증거 기준)

| 분류 | 후보 | 증거 | 판정 |
|---|---|---|---|
| Domain Contract | AccountStatus, AccountStatusRules | JPA·DynamoDB 구현 2곳 | 추출 (승격 후) |
| Repository Port | AccountStatusLedgerPort, MirrorPort | 구현 2개. Mirror 의미는 정본 승격 시 소멸 | 승격 후 재판정 |
| Persistence Adapter | `DynamoTransactions` (`identity/adapter/dynamodb/DynamoTransactions.java`, 227줄 재확인) | 자리표시자 검사, 취소 원인 판정, 같은 ClientRequestToken 3회 재시도, 그 외 거부. `AccountStatusStoreException` 결합 해제 필요 | **첫 추출 대상** |
| Persistence Adapter | DynamoAuditKeys.sk | 어댑터 5개 (에픽·PR #112 계열, 재확인 UNKNOWN) | 병합 후 |
| Persistence Adapter | HmacEmailIndexKeyer | 런타임 + 이관 변환기 2곳 | 추출 |
| Data Mapper | floorSeconds 시간 정밀도 규칙 | 변환기·검증기 4곳 + 발급기 (재확인 UNKNOWN) | 규칙만 추출, 필드 매핑은 Adapter 내부 |
| Migration Toolkit | IdentityMigrationVerifier, Issue 모델 | 1회 사용 | 보류 (두 번째 도메인 때) |
| Lambda Runtime | StreamLambdaHandler, fail-closed 설정 | 1곳 | 보류. 체크리스트·시험으로 먼저 |
| 이벤트·멱등·트랜잭션 | 트랜잭션 실행기, ClientRequestToken 멱등 | 위와 같음. 이벤트 발행 Java 코드 0건 | 트랜잭션·멱등 추출, 이벤트 보류 |
| 공통 테스트 (TCK) | IdentityPortContractTest | 하위 구현 0개, 테스트 메서드 0개 | 보류 (하위 2개 생기면 testFixtures) |
| 공통 인증 계약 | DevAiAccessTokenVerifier, Gateway JwtVerifier.kt, FinanceReferenceJwtVerifier.kt | 중복 3곳, 언어 상이 | 규칙 + 시험 벡터 추출. 코드 공유는 ES256·JWKS 때 |

### 4.4 금지 목록

- 제품 엔티티·용어(Carelog·Finance·DevAi 이름) 포함
- 인가 정책, 제품 테이블 키, `devAiAccess` 판정
- 비밀·계정 ID·ARN·도메인 하드코딩
- 범용 ORM, SQL 변환기, 범용 CRUD Port
- Mapper 공통화 (필드 매핑은 도메인별)
- Consent·ClientEpoch 조건식의 Java 재구현 (Node 단일 주체 유지)

### 4.5 의존 방향·Java 버전

```text
제품 (identity, carelog, finance)
   │
   ▼
foundation-api        (포트·값 객체, Spring 비의존)
   ▲
foundation-adapter-aws (DynamoDB 어댑터, AWS SDK v2)
   ▲
foundation-spring-starter (자동 구성, 별도 모듈)
```

- Java 버전: Carelog는 Java 17 / Boot 3.4, platform-core는 Java 21 / Boot 4.1.1. 라이브러리는 **Java 17 바이트코드**, 코어는 Spring 비의존.
- 숨은 비용: 두 Boot 버전을 한 라이브러리로 묶으면 starter가 두 벌 필요할 수 있다(UNKNOWN, U-7).

### 4.6 저장소·배포 전략 비교

| 안 | 장점 | 단점 | 판정 |
|---|---|---|---|
| (1) 멀티모듈 유지 (모노레포 내 모듈) | 변경 비용 최소, 원자적 변경 | 외부 소비자가 소스를 가져가야 함 | 초기 |
| (2) 독립 저장소 + GitHub Packages | 버전 경계 명확 | 저장소 생성은 Owner 승인 필요, 유지 비용 | 보류 |
| (3) 모노레포 안 publish 모듈 | 게시와 개발 분리, 신규 저장소 불필요 | 모듈 경계 규율 필요 | **추천** |

- 게시 시점: 첫 외부 소비자(Finance·Carelog DynamoDB Adapter 착수) 때 (O-D).
- 버전: SemVer. foundation-bom으로 버전 묶음. 0.x는 호환성 미보장을 명시. japicmp로 CI 호환 검사. 계약 테스트 testFixtures 동봉.
- 소비자 설정: `maven.pkg.github.com`, BOM, 정확한 버전 고정, dependency locking.

### 4.7 Design System 교훈 (재사용 근거, 재확인 필요 항목 표시)

| 교훈 | 근거 | 재확인 |
|---|---|---|
| 패키지 읽기 토큰 `packages:read` 사용 | Carelog 워크플로 `rpl64-customer-api-integration.yml` :80-99 (synth 인용) | 재확인 UNKNOWN |
| 소비 저장소별 패키지 접근 권한 부여 | 추론, 검증 필요 | UNKNOWN(U-8) |
| 버전 고정 + frozen lockfile | 같은 워크플로 `--frozen-lockfile` | 확인 |
| PAT 커밋 금지, 로컬 인증 문서화 | oh-my-ai-fe `docs/conventions/library-selection.md` :51-53 | 재확인 UNKNOWN |

### 4.8 외부 공개 체크리스트

- 제품명 결합 제거 (DevAi\*, Carelog\*, Finance\*)
- 계정 ID·ARN·도메인 가상화 (RPL-513 기준)
- 비밀 스캔·push protection 활성
- 주석·fixture의 내부 결정·Jira 정보 제거
- 의존 라이선스 호환 확인
- 공개 범위 결정 충돌 점검 (design-system decision-log)
- 라이선스·공개 여부는 **Owner 결정(O-J)**. 이 문서는 공개를 제안하지 않는다.

## §5. 저장소 전환 가능성 (Track E)

### 5.1 도메인별 표준 산출물 4종

| 산출물 | 내용 |
|---|---|
| ① 논리 ERD | 엔티티, 논리 타입(Id/Instant/Text/Enum/Secret), 유일성, 상태 기계 |
| ② PostgreSQL 참조 | Flyway 정본 줄 대응표. 새 DDL 작성 금지 |
| ③ DynamoDB 물리 모델 | pk/sk, GSI, 접근 패턴별 ConsistentRead, TTL, 트랜잭션 100개 상한 |
| ④ 양방향 매핑 계약 | 필드별 규칙, 시간 정밀도(floor/ceil), 정규화, NULL↔속성 없음, enum 밖 격리, 단방향 손실 표기 |

- Identity: LM 문서 §1~§4가 ①~④ 초안이다. PR #127 미병합이므로 근거로만 인용한다.

### 5.2 계약 테스트 계층

| 계층 | 내용 | 실행 조건 |
|---|---|---|
| L0 | 순수 도메인 | Docker 없음, 매 PR |
| L1-a | 포트 TCK + 메모리 대역 | 매 PR |
| L1-b | 포트 TCK + 실제 엔진 (Testcontainers PostgreSQL, DynamoDB Local) | 같은 메서드 상속. 병합 필수 여부 O-G |
| L2 | 동시성 불변식 (N 스레드 중 성공 1건) | L1-b에서만 PASS 인정 |
| L3 | 이관 검증기 (합성 데이터) | Migration 전 |

- 주의: 메모리 대역 PASS는 의미 동등 근거일 뿐 엔진 동작 근거가 아니다 (`DynamoAccountStatusPortContractTest.java` :34-36 주석과 같은 취지).

### 5.3 PostgreSQL Adapter 가능 조건 체크리스트

| 조건 | 현재 판정 |
|---|---|
| 포트에 AttributeValue·@Entity·Spring Data 타입 없음 | PASS (Identity 포트 기준, 재확인 필요) |
| ID는 UUID, 소문자 직렬화 | 확인 필요 |
| 시간은 Instant, 순서 판정은 조건부 쓰기 또는 version | 부분 |
| 유일성은 포트 결과 타입(Conflict, EmailInUse)으로 표현 | 확인 필요 |
| 원자 단위 = 포트 메서드 1개 | **FAIL**: 여러 포트를 묶는 `@Transactional` 다단계 존재 (`AuthServiceImpl.java` :57, :66 등, identity main 기준 14건 재확인) |
| expectedVersion 인자 | 확인 필요 |
| 휘발 항목은 별도 포트, 이관 제외 | 확인 필요 |
| 비밀·해시는 그대로 이동 | 확인 필요 |

### 5.4 Identity 갭

| ID | 갭 | 상태 |
|---|---|---|
| G1 | TCK 비어 있음, JPA는 mock | 열림 |
| G2 | 등록·자격·refresh 공용 계약 없음 | 열림 |
| G3 | `@Transactional` 다단계 (§5.3) | 열림 |
| G5 | LM 미병합, 문장 잘림 (PR #127, LM 292행) | 열림 |
| G7 | UNK-R, J, E, B, G, H (LM 미해결 항목) | 열림 |
| G8 | product grant 키 미정 | 열림 (O-H) |
| G9 | Carelog 제품 DB의 `platform_accounts`·`password_credentials` 이관 원천 포함 여부 | UNKNOWN(U-9) |

## §6. Migration Toolkit (Track E)

### 6.1 공통 층

| ID | 기능 | 설명 |
|---|---|---|
| C1 | 실행 틀 | 단계 순서, Dry Run(Import 생략하고 보고만), 종료 코드 |
| C2 | 키셋 체크포인트 | 테이블별 마지막 PK 기록, 재개 |
| C3 | 멱등 적재 | `attribute_not_exists(pk)`. 실패 시 canonical 비교: 같으면 skip, 다르면 격리. 재실행 쓰기 0건 |
| C4 | 보고 형식 | 건수, 키 집합, canonical SHA-256, 격리 목록. ID·속성명만, 개인정보 없음. v565 `IdentityMigrationModel`의 Issue·VerificationReport가 원형 |
| C5 | 타입 규칙 | 문서 규칙 먼저, 코드는 나중 |
| C6 | 역변환 검증 | Dynamo → 역 Export → PostgreSQL staging → 초 정규화 후 체크섬. Cutover Gate 필수 (full-migration 문서 :244, :263, 에픽 브랜치) |

### 6.2 도메인 층

| ID | 기능 |
|---|---|
| D1 | 행 모델 (AccountRow, CredentialRow, ExternalRow) |
| D2 | 변환기 (IdentityItemConverter) |
| D3 | 불변식 검사 (IdentityMigrationVerifier) |
| D4 | 매핑 계약 문서 |

### 6.3 변환 계약 공통 축

도메인 매핑 문서에는 아래 열을 모두 채운다.

| 축 | 질문 | 예시 |
|---|---|---|
| 타입 | 논리 타입 ↔ 저장 타입 | Instant ↔ 초 정수 |
| 시간 정밀도·방향 | floor인가 ceil인가 | 만료는 ceil, 생성은 floor |
| 유일성 | UNIQUE ↔ 잠금 항목 | `attribute_not_exists` |
| 관계 | FK ↔ 같은 TransactWrite의 역참조·ConditionCheck | 계정·자격 동시 쓰기 |
| 트랜잭션 | PostgreSQL 1트랜잭션 ↔ TransactWrite 100 상한 | 초과 시 포트 단위 분할 |
| NULL·기본값 | NULL ↔ 속성 없음 | |
| 열거값 | enum 밖 값 | 격리 |
| 불가역 손실 | 되돌릴 수 없는 정보 | HMAC 단방향, 마이크로초 |
| 휘발 항목 | 이관 제외 여부 | refresh 토큰 |

### 6.4 실패 복구

- C2 체크포인트에서 재개 + C3 멱등 적재로 재실행 안전 확보.
- 검증 실패 시 staging을 비우고 M3부터 다시 한다 (full-migration :243, 에픽 브랜치).
- 조용한 폐기 금지. 모든 건은 격리 목록에 남긴다.
- RPL-565 검증기의 알려진 한계 (MINOR 4건): 역참조 accountId 필수화 오탐, pk 원문 이슈 경로, Google 전용 계정 거부, 시험 미작성 경로.

### 6.5 추출 시점

- 공통 층(C1~C6)은 두 번째 도메인(Finance 저널) 착수 때 추출한다.
- 현재 Identity 1회 사용뿐이므로 지금은 문서와 도메인 층에만 둔다.

### 6.6 PostgreSQL Adapter 가능성

- 공통 층은 DB 종류와 무관하다. PostgreSQL Adapter 추가 시 같은 C1~C6을 쓴다.
- 조건은 §5.3 체크리스트를 따른다.

## §7. 제품 데이터 단계적 Migration·Rollback (Track D)

| 단계 | 내용 | Rollback | Owner 승인 |
|---|---|---|---|
| P0 | 기존 Lambda 안정화 | 배포 롤백 | 불필요 |
| P1 | Finance 어댑터 + 계약·동등성 시험. 쓰기는 PostgreSQL | 어댑터 제거 | 불필요 (시험 전용) |
| P2 | 이관 리허설 (DEV 데이터) | 리허설 데이터 삭제 | 불필요 (DEV만) |
| P3 | Cutover: 쓰기 중단 → 최종 델타 → 라우팅 전환 | 라우팅 되돌림 + 역이관 | **필수** |
| P4 | 불가역: PostgreSQL 쓰기 차단, Aurora 축소 | 스냅샷 복원만 | **필수** (별도 승인) |

- 운영 데이터 Migration은 이 문서의 승인 대상이 아니다. 실행은 별도 Owner 승인 후 별도 계획으로 한다.
- 대상 데이터 규모는 UNKNOWN(U-10).

## §8. 문서 drift 목록 (수정은 각 문서 PR에서, 이 PR은 목록화만)

| ID | 문서·위치 | 현재 내용 | 기준 내용 | 고칠 곳 |
|---|---|---|---|---|
| X1 | full-migration M2 (에픽 브랜치 :241) | timestamp → UTC ISO | LM O-14: epoch 초 floor | 해당 문서 PR (O-14로 통일) |
| X2 | transition-design §7 (:261) | "손실 없이 왕복" | 마이크로초·HMAC 단방향 손실 존재 → "초 정규화 후 동일" | transition-design PR |
| X3 | LM (PR #127) 292행 | 문장 잘림 | 완결 문장 | PR #127 작성자 |
| X4 | transition-design §5 (:189) | TCK 추상 테스트 설계 | 실제는 빈 기반 클래스 | transition-design PR 또는 구현 PR |
| X5 | 계약 §3.2 본문 :156 및 원문 :306, :310 | 발효(DEC-170) 뒤에도 Aurora 정본 문구가 이력 없이 남아 있음 | 발효됨. 본문 잔존 문구는 이력 표기 정리 대상 (발효 블록이 우선) | 계약 PR (표기 정리만) |
| X6 | aws-v2-optimization-roadmap (:19-21) | 4개 EC2 + RDS 구성 | 실제 DEV는 ECS Fargate + Aurora SV2 + Lambda | 로드맵 PR |
| X7 | Carelog 외부 투영 (`ExternalManagerProjectionService.java` :47, V9 마이그레이션) | publicId와 accountId 구분 | PRODUCT_LINK 생성 규칙이 external_account_id 경로를 포함해야 함 (UNK-10, full-migration 에픽 브랜치) | Identity 설계 PR |

## §9. Owner 결정 후보 (각 추천 1개)

| ID | 결정 질문 | 추천 | 트레이드오프 |
|---|---|---|---|
| O-A | 장기 목표를 어디까지로 할지 | **S2** (Carelog만 PostgreSQL) | S3는 몇 달러 절감을 위해 Carelog 전환 위험을 진다. S2가 위험 대비 실익이 큼 |
| O-B | NAT를 끄는 S1을 지금 실행할지 | 지금 실행하지 않고 설계만 유지 | Carelog Kakao egress를 public IP로 바꾸는 운영 변경이 필요함. 운영 변경이라 별도 승인 |
| O-C | Finance 저널 P1·P2를 진행할지 | 측정(M4) 설계 후 진행 | 측정 없이 진행하면 비용·지연 근거가 가정값에 머문다 |
| O-D | Foundation 게시 시점 | 첫 외부 소비자 착수 때 게시. 그 전엔 모노레포 모듈 | 조기 게시는 API 변경 비용을 키운다 |
| O-E | 두 언어 계약 시험 벡터 정본 위치 | hfd 계약 부록. 각 저장소 시험이 같은 벡터 사용 | 벡터 동기화 비용이 생긴다 |
| O-F | ES256·JWKS 전환 시점 | Finance·Carelog 외 검증자가 생기기 전까지 보류 | 지금 바꾸면 HMAC 호환 깨짐 |
| O-G | Docker 필요 계약·동시성 시험(L1-b, L2)을 병합 필수 체크로 지정할지 | 지정 (Identity 포트 한정으로 시작) | CI 시간과 비용이 늘어난다 |
| O-H | product grant 키 형식 | 후보 B `PRODUCT_LINK` 채택 | 키 형식 변경은 되돌리기 어렵다 |
| O-I | Cutover 시 refresh 미이전·전체 재로그인 1회 확정 | 확정 | 사용자 1회 재로그인 부담 |
| O-J | 라이선스·공개 여부 | 이 문서에서 결정하지 않음. 별도 Owner 결정 | 공개 시 제품명·계정 정보 제거 비용 |
| O-K | RDS Proxy 도입 보류, Gateway 대체 착수는 T-06 이후 | 보류 | 연결 폭주 위험은 연결 상한으로 임시 관리 |

## §10. UNKNOWN과 다음 행동

### 10.1 UNKNOWN

| ID | 항목 | 확인 방법 |
|---|---|---|
| U-1 | 닫힘: DEC-170(2026-12-18 발효)이 §3.2 개정 블록을 포함함(dev 계약 :160, activation-bundle §2.1 :41). 잔여: 개정 블록 안 `[제안]`·`[미결]` 항목은 발효 미확정(계약 :26) | 해당 항목별 Owner 결정 |
| U-2 | 닫힘(부분): finance-harness-be 34be0ef에서 `@Scheduled`·`@Async` 0건. 잔여: Spring 외 스케줄러 | 잔여 항목 조사 |
| U-3 | 닫힘: `enable_nat_gateway` 기본값 `true` (platform-infra 3445530, `environments/dev/shared/variables.tf` :49) | — |
| U-4 | Finance 저널 질문 수 상한 | 제품 요구 확인 |
| U-5 | Aurora 재개 지연 실측 | M3 측정 |
| U-6 | 예약 동시성 값 | 실측 후 결정 |
| U-7 | Boot 4.1 Lambda 핸들러 호환 | 빌드 시험 |
| U-8 | 소비 저장소별 패키지 접근 권한 방식 | 레지스트리 권한 조사 |
| U-9 | Carelog 제품 DB의 platform_accounts·password_credentials 이관 원천 포함 여부 | Carelog DB 스키마 확인 |
| U-10 | PROD 데이터 규모 | 운영 데이터 조사 (Owner 승인 필요) |
| U-11 | 서울 리전 단가 | AWS 가격표 확인 |
| U-12 | 실제 ECS task 크기, 요청량, Redis 실제 위치 (D-5) | 운영 지표 확인 |

### 10.2 NOT_RUN (이 문서 작성 중 실행하지 않은 것)

- 문서 링크 검사: NOT_RUN (별도 링크 검사 도구 미실행, 로컬 상대 링크만 수동 확인).
- 비용 계산: 가정값만 사용. 실제 청구 데이터 조회 NOT_RUN.
- 측정 M1~M5: NOT_RUN (설계만).

### 10.3 다음 행동

1. Owner: O-A, O-B, O-G, O-J 결정 요청 (질문 박스).
2. 계약 §3.2 발효 항목 중 `[제안]`·`[미결]` 표기 목록을 Owner와 확인한다 (U-1 잔여).
3. drift X1~X7은 각 문서 PR에서 고친다.
4. PR #127, #112는 base 브랜치 병합 후 이 문서 링크를 갱신한다.
