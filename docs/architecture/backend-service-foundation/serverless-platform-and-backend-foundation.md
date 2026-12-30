# 차세대 서버리스 플랫폼 전환 로드맵 · Backend Foundation · 저장소 전환 · Migration Toolkit 설계 (RPL-566)

- 문서 상태: proposed (설계 제안. 설계 PR #129가 Owner 승인에 따라 dev에 병합됐다(merge `a67fece`). 결정 문서 아님. 구현 완료를 뜻하지 않는다)
- 범위: 장기 방향(Lambda + DynamoDB 중심 전환)의 판정 기준, Backend Foundation 구조, 저장소 전환 가능성 조건, Migration Toolkit 설계
- Canonical owner: `harness-foundation-docs`
- 이 문서는 신규 저장소 생성, 패키지 게시, 라이선스 변경, 인프라 전환, Migration·Cutover 실행을 허가하지 않는다. 이 문서는 실행 허가가 아니다.
- 계약 변경 없음. 이 문서는 기존 계약·ADR을 바꾸지 않고, 바꿀 때 필요한 조건과 목록만 적는다.
- 2026-12-23 추가: 출시 전 전환 기준은 §3.11이다(DEC-192). 이 기준은 실행 허가가 아니다.
- 사실 기준: 2026-12-21, 문서 저장소 `origin/dev` `fbe0c8f`. 코드 기준: platform-services `dev` `7bb05e355bfd54e8ff816ce3f2fb8bca540fc8d0`, EPIC `epic/RPL-559-identity-dynamodb` `0024b344563227502e7c21dd8ac708ccc4dfc0e5`(dev 미병합). 이후 dev가 진행됐다(2026-12-22 확인 시 dev 최신 `c5e5e14`). 단, §4.10의 L2 행과 §4.11 구현 상태는 `c5e5e14` 기준이다. 이 문서의 나머지 근거는 위 고정 SHA 기준이다. 코드 근거는 2026-12-21 읽기 전용 인벤토리로 확인했다. 코드 근거는 **dev 기준**과 **EPIC 기준**을 구분해 표기한다. 확인하지 못한 항목은 UNKNOWN으로 표시한다.
- Owner 방향(2026-12-21): Relational-first Design / DynamoDB-first Runtime / Migration-ready 전략을 유지하고 공통 모듈 구현 우선순위를 올렸다(§1.1).
- 단가·비용: 모든 금액은 **가정값**이다. 서울 리전 공식 단가는 확인하지 않았다.
- 측정 수치: 이 문서의 실측 수치는 RPL-536의 Health Check 기동 실측뿐이다. 로그인 성능 수치로 쓰지 않는다.

## 관련 문서

| 문서 | 상태 | 이 문서와의 관계 |
|---|---|---|
| [ADR-0025 Relational-first Design, DynamoDB-first Runtime](../../adr/ADR-0025-relational-first-dynamodb-first-runtime.md) | `proposed` / `accepted_with_constraints` (정책 방향만) | 데이터 전략 전제(§2). 이 문서는 ADR을 바꾸지 않는다 |
| [Identity DynamoDB 전환 통합 설계](./identity-dynamodb-transition-design.md) | Proposed (dev) | Identity 세부 설계. 이 문서는 전략 층만 다룬다 |
| [AWS v2 최적화 로드맵](./aws-v2-optimization-roadmap.md) | dev 기준 문서 | 비용·배치 비교 원본. 기준 구성에 drift 있음(X6) |
| [Platform v2 인증 계약](../../contracts/backend-service-foundation/platform-v2-auth-contract.md) | dev 기준 계약 | §3.2 DynamoDB 원천 개정 블록은 2026-12-18 Owner가 승인했다(DEC-170). 2026-12-23 `main` 병합으로 **정식 발효**했다(DEC-193, §2 표 참조) |
| [Identity 전환 현황·갭 분석 (LM, PR #127)](https://github.com/ranikun-labs/harness-foundation-docs/pull/127) | **미병합** (base `epic/RPL-559-identity-dynamodb`, open) | 논리 모델 초안. dev 링크로 쓰지 않는다 |
| Identity DynamoDB 전체 이관 문서 (`identity-dynamodb-full-migration.md`) | **에픽 브랜치에만 있음** (`epic/RPL-559-identity-dynamodb`) | dev에 없음. 근거 인용만 하고 링크하지 않는다 |
| platform-services PR #112 (RPL-561) | **미병합** (base `epic/RPL-559-identity-dynamodb`, open) | DynamoDB 계정 상태 포트 판정 동등성 시험. 근거 후보 |
| platform-services PR #113 (RPL-450) | 미병합 (base `dev`, open) | Dev AI 비인증 경로 IP 단위 요청 제한. 이 문서의 Identity 근거가 아니다 |

---

## §1. 결론 요약

1. 최종 목표는 Dev AI·Identity·Finance·Carelog 전 서비스의 Lambda + DynamoDB 전환(S3)이다. 실행 경로는 S2(Carelog만 PostgreSQL 유지)를 거치는 단계안(S2→S3)이며, S2는 최종 목표가 아니다. ECS·Aurora 고정비와 Scale-to-Zero 기동 의존을 구조적으로 없애는 것이 목적이다.
2. 고정비 전제("주범은 NAT")는 정정한다. 라이브 DEV NAT는 이미 꺼졌을 가능성이 높다(정황, U-3). ECS·ALB 상시비 전제도 재산정(M5)이 필요하다. 전환 근거는 고정비가 아니라 기동 의존 제거다.
3. S2와 S3의 월 비용 차는 몇 달러 수준(가정값)이다. S3 근거는 비용이 아니라 ECS·Aurora 기동 지연과 Scale-to-Zero 의존 제거다. Carelog의 FK·JSONB·비관적 잠금·테넌트 필터는 PostgreSQL 영구 유지 근거가 아니라 전환 난도와 설계 조건으로 분석한다(§3.9).
4. Backend Foundation은 Epic RPL-595 하위 작업(F1~F4, M1~M2)으로 실제 재사용 모듈을 구현한다. 1순위는 DynamoTransactions 추출(RPL-596)과 계약 테스트(TCK) 공용화(RPL-597)다. 패키지 게시는 여전히 Owner Gate이며, 두 번째 소비자 근거가 생기면 판단한다(§4.9, §4.11).
5. 제품 데이터 Migration은 P0~P4 단계로 나누고, 실제 데이터 이관, Cutover(P3), 불가역 단계(P4)는 각각 Owner 승인을 받는다. 실제 검증 전 ECS·Aurora 제거는 금지한다.

## §1.1 Owner 방향 (2026-12-21)

Owner가 저장소 전략을 유지하고 공통 모듈 구현 우선순위를 올렸다. 이 절은 이 방향의 설계 기준이다. 실행 허가가 아니다.

- 전략: Relational-first Design / DynamoDB-first Runtime / Migration-ready (ADR-0025 방향 유지).
- Aurora는 주력 운영 저장소에서 제외한다. 상시 운영하지 않는다. PostgreSQL·RDB와의 설계 및 데이터 호환성은 유지한다.
- 호환성 검증은 필요할 때만 임시 PostgreSQL 엔진으로 실행한다(§5.2 L1-b). Aurora를 호환성 유지를 위해 켜 두지 않는다.
- 논리 모델은 관계·도메인·업무 불변식 중심으로 설계한다. 물리 모델은 PostgreSQL과 DynamoDB 각각의 특성에 맞게 따로 설계한다.
- 저장소를 바꿔도 도메인·Application·API 계약을 다시 쓰지 않는다. 저장소 차이는 포트·Adapter 경계 안에서 흡수한다.
- 양방향 데이터 변환(PostgreSQL ↔ DynamoDB)과 업무 의미 보존을 검증할 수 있어야 한다(§6, C6).
- 금지: 범용 ORM, 자동 SQL 변환기. 공통화는 실제 재사용 근거가 있을 때만 하며, 모든 제품의 Repository·도메인 모델을 하나의 추상화로 강제하지 않는다.
- 구현 순서:
  1. Identity 코드에서 재사용 가능한 부분 추출
  2. Backend Foundation·Migration Toolkit 최소 구현
  3. Notification 적용으로 재사용성 검증 (두 번째 적용 후보)
  4. Finance·Carelog에 점진 적용
- 기존 Owner Gate 유지: 신규 저장소, 패키지 공개, 실제 데이터 이관, DB Cutover, Aurora 제거. 실제 데이터 이관과 DB Cutover는 각각 별도 Owner 승인이 필요하며, 이 문서는 어느 것도 승인하지 않는다.
- 이 방향으로 §4.9(추출 시점)와 §6.5(공통 층 추출 시점)의 이전 기준("두 번째 도메인 때")을 갱신했다.

## §2. 이미 정해진 전제 (재론하지 않음)

| 전제 | 근거 | 재확인 결과 |
|---|---|---|
| 신규·Identity 운영 저장소 기본값은 DynamoDB On-demand | ADR-0025 §2 항목 2 (`docs/adr/ADR-0025-...md` :51) | 확인 |
| Finance·Carelog는 당분간 Aurora 유지 | ADR-0025 §2 항목 5 (:54) | 확인 |
| 회원 데이터 정본은 DynamoDB 공통 Identity, Aurora는 제품별 비즈니스 데이터 중심 유지 | DEC-171 (decision-log :9750, RPL-552, 2026-12-18) | 방향 채택. 2026-12-20 Owner 결정으로 Aurora 항목은 장기 목표 기준 부분 대체(S3, DEC 번호 미정, RPL-566 코멘트 11853). 실제 검증 전 제거 금지로 당분간 유지 |
| 전환 방식은 Export → Transform → Validate → Import → Reconcile → Cutover | ADR-0025 §2 항목 3 (:52) | 확인 |
| 범용 Converter, 자체 ORM, 영구 dual-write, AOP 가로채기 금지 | ADR-0025 §3 (:58) | 확인 |
| ADR 상태 proposed / accepted_with_constraints (정책 방향만) | ADR-0025 머리말 (:4-6) | 확인 |
| Identity 인증 정본 DynamoDB, 기존 userId·인증·인가 계약 유지 | ADR-0025 §2 항목 4 (:53) | 확인 |
| 인증 계약 §3.2 원천 = DynamoDB `account_status` | 계약 §3.2 개정 블록 (:160-163, 발효 표기 `발효(DEC-170, 2026-12-18)`), 활성 규칙 §0.1 (:57-60) | **Owner 승인 확인, 2026-12-23 정식 발효(DEC-193)**. 문서 확인(dev 10e63fe): 블록 헤더가 발효로 표기되고("2026-12-18 Owner 승인, 2026-12-23 정식 발효"로 읽는다) §0.1이 발효 뒤 개정 블록 우선을 정한다. 본문 :156 Aurora 문구는 이력으로 남아 있다. DEC-170은 dev decision-log :6766에 accepted로 있고, activation-bundle §2.1(:41, A1)이 개정 블록 묶음을 발효 대상으로 든다. 개정 블록 안 `[제안]`·`[미결]` 항목은 발효 미확정(계약 :26) |
| Mapper는 Adapter 내부 | transition-design §5 항목 5 (:190) | 확인 |
| 포트 계약 테스트는 추상 테스트 1개 + JPA·DynamoDB Local 구현 | transition-design §5 항목 4 (:189) | 확인. dev는 빈 기반 클래스(X4). EPIC 0024b34는 `AccountStatusLedgerPortContractTest`에 JPA·DynamoDB 구현 2개가 있고 CI 필수다(§4.10) |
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
| Carelog BE | ECS, Java 17 / Boot 3.4, Aurora JSONB + Redis, Kakao egress | `carelog-be` CLAUDE.md, 빌드 설정 | 단기 유지, 최종 S3 전환 대상(난도 §3.9) |
| Finance BE | ECS, Java 21 / Boot 4.1, Aurora | `finance-harness-be` | 저널 우선, 최종 전 영역 S3 |

- 배치·스케줄러: Carelog의 `@Scheduled`·`@Async` 0건(재확인). Finance는 `finance-harness-be` 34be0ef에서 `@Scheduled`·`@Async` 0건(.kt·.java). Spring 외 스케줄러는 미확인(U-2 잔여).
- NAT(정정): 라이브 부재 정황만 있다. `platform-infra` `.github/actions/dev-terraform-plan/action.yml` :26-29("NAT-free DEV shape that matches live"), :126-127(`enable_nat_gateway=false` 강제), `.github/workflows/dev-shared-plan.yml` :78(`nat_free` true), `environments/dev/finance/variables.tf` :144-154(IGW-only). 반면 `environments/dev/shared/variables.tf` :49 기본값은 `true`로 코드 drift다. 라이브 상태는 UNKNOWN(U-3, 운영 세션 읽기 조회 필요). 계정 식별자는 인용하지 않는다.

### 3.2 Finance 저널 vs Carelog 데이터 패턴

| 항목 | Finance 저널 | Carelog |
|---|---|---|
| 조회 축 | 사용자 1명 기준, 커서 기반 | 조직 테넌트 필터(`TenantAspect`) + 환자·관계 |
| 집계·정렬 | 없음 | COALESCE 기간 정렬, JSONB 검색 |
| 동시성 | revision 조건부 쓰기로 충분(가정) | 비관적 락(`PESSIMISTIC_WRITE`, `CustomerEventRepository.java` :19) |
| 참조 무결성 | 약함 | DB FK 10개(Flyway V1·V4·V5·V8·V9, 그중 4개는 platform_accounts 참조라 Identity 전환 시 제외 → 제품 FK 6), JPA 연관 5개. 이전 문서의 '무결성 검사 71곳'은 출처를 재현할 수 없어 정정한다(U-14) |
| 판정 | DynamoDB 적합 가능 (PK=user, SK=occurredAt#id, 타입 GSI, TransactWrite + revision) | 최종 목표 DynamoDB, 난도는 §3.9 |

- Finance 쿼리 근거: `JournalReadPersistence.kt` :40(동적 SQL), :56(상세 SQL). 질문 수 상한은 UNKNOWN(U-4).

### 3.3 단기·장기 판정표

| 영역 | 단기 (가정) | 장기 | 판정 근거 |
|---|---|---|---|
| Identity·Dev AI·OAuth·MCP·ecs-wake | Lambda + DynamoDB | 유지 (ecs-wake는 ECS 소멸 시 폐기) | ADR-0025 §2 항목 2, 4 |
| Gateway | ECS 유지 | API GW + Lambda authorizer (T-06 로그아웃 마커·blacklist 대체 이후) | 계약 §8·§9 전제 |
| Core 제품 인증 Aurora 테이블 | Aurora | Identity M6 이후 읽기 전용 → 제거 Gate | 전환 단계 |
| Finance 저널 | Aurora + ECS | DynamoDB (M4 측정 Gate 통과 시) | §3.2 |
| Finance 분석 집계(미래) | — | S3 Export + Athena. PostgreSQL 상시 운영 없음 | 상시 비용 회피 |
| Carelog | Aurora + ECS 유지 | 전 서비스 DynamoDB(S3 최종 목표). 난도 분해 §3.9, 도메인 단위 일괄 Cutover(테이블 단위 부분 이관·영구 dual-write 금지) | §3.9 |
| Shared AI (SSE·장시간, zip 140MB) | ECS | 추가 검토 (응답 스트리밍 또는 SQS 분리) | Lambda 제약 |
| PostgreSQL 유지 + Lambda 앞단 | 비추천 | 비추천 (VPC·NAT·RDS Proxy 비용) | 고정비 역행 |

### 3.4 전환 순서·의존성

```text
[현재] ─▶ ① Identity (RPL-559, S1 Slice)
           │  └ 선행: 계약 §3.2 Owner 승인 확인 완료(DEC-170. 2026-12-23 정식 발효, DEC-193), Identity 포트 TCK
           ├─▶ ② Finance 저널 (M4 측정 Gate 통과 후)
           │      └ 선행: Finance 포트 + JPA 동등성 100%
           ├─▶ ③ Gateway → API GW + Lambda authorizer
           │      └ 선행: T-06 로그아웃 마커 완료
           └─▶ ④ Carelog (최종 목표 단계, 도메인 단위 일괄 Cutover)
                  └ 선행: 부분 문자열 검색 요구 확정(O-L), 접근 패턴·GSI 산출, L1-b·L2 통과, 이관 리허설(P2)
```

- S2(Carelog만 PostgreSQL)는 ①~② 이후의 중간 단계이며 최종 목표가 아니다.
- 병행 가능: ① 과 ②의 설계 작업. 구현 순서는 ①이 끝난 뒤.
- 차단: ③은 ① 완료 후에도 T-06 전까지 시작하지 않는다.

### 3.5 고정비 시나리오 (월, 가정값)

| 시나리오 | 구성 | 월 비용(가정) | 메모 |
|---|---|---|---|
| S0 현재 | ECS·ALB·Aurora(NAT 라이브 여부 UNKNOWN) | 기존 NAT 전제 기준 합계는 폐기. 재산정 필요(M5) | ECS·ALB 상시비 전제 재산정 |
| S1 단기 | scale-to-zero 기본, Identity Lambda, NAT 라이브 부재 확인 후 | 가정값 재산정 필요 | 중간 단계 |
| S2 중간 단계 | S1 + Carelog만 PostgreSQL | 가정: 몇 달러 추가 | 최종 목표 아님. Aurora 재개 지연과 ECS 기동 의존이 남음(재개 실측 UNKNOWN, M3) |
| S3 최종 목표 | 전 서비스 DynamoDB (Dev AI·Identity·Finance·Carelog) | 가정: 유휴 ≈ 0, 저장·요청 비례 | 근거는 비용이 아니라 기동 의존 제거. 전환 비용이 가장 큼 |

- 최종 목표 S3, 실행 경로 S2→S3 (O-A 참조). 실제 검증 전 ECS·Aurora 제거 금지.
- Aurora 재개 지연(재개 실측 UNKNOWN, U-5)은 S2에서도 남는다. 첫 요청 지연은 M3로 측정한다.
- NAT 상태는 라이브 확인 전까지 가정하지 않는다(O-B 대체). NAT 제거 시 Carelog Kakao 외부 호출 영향을 확인 대상으로 둔다.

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

### 3.8 전 서비스 서버리스 후보 비교 (9개 축, 비용은 가정값)

| 축 | S2 중간 (Carelog PG 유지) | S3 최종 (전부 DynamoDB) | S2→S3 전환 |
|---|---|---|---|
| 비용 | 유휴 Aurora 0 ACU, 잔여 수 달러(가정) | 유휴 ≈ 0, 저장·PITR·요청 비례(가정) | 전환기 중첩 비용 |
| 데이터 정합성 | FK·CHECK·UNIQUE | 조건식·ConditionCheck·version CAS | 도메인별 L1-b·L2 통과 후 다음 도메인 |
| 접근 패턴 | 임의 쿼리 | 사전 설계 필요, 부분 문자열 검색 약점 | 패턴·GSI를 Carelog 착수 전 산출 |
| 트랜잭션 | 제한 없음 | TransactWriteItems 최대 100개·4MB, 항목 400KB | 집계 단위당 1트랜잭션 |
| 테넌트 격리 | Hibernate @Filter. TenantAspect.java :20-27에서 TenantContext가 null이면 필터 비활성(fail-open 구조) | 키에 ORG# 필수(fail-closed). LeadingKeys는 접두 제한일 뿐 | S3가 더 강함 |
| Cold Start | ECS + Aurora 재개 + ecs-wake (재개 지연 UNKNOWN) | SnapStart(Identity Java 21 선례) 또는 Node/Python, Non-VPC | 실측 M1~M3 전 UNKNOWN |
| 운영 복잡도 | Lambda·ECS·Aurora 3계열 | 1계열, 접근 패턴 변경 비용 큼 | 중간 단계가 가장 복잡 → 단계 최소화 |
| Migration 비용 | Carelog 0 | Carelog 제품 테이블 7개 재설계·이관 | 툴킷 C1~C6 재사용 |
| PostgreSQL 복귀 가능성 | 해당 없음 | 논리 모델·매핑 규칙·C6 역이관 도구를 유지하면 가능. HMAC·마이크로초는 역이관 불가역 | 이중 어댑터가 아니라 역이관 도구 유지 |

### 3.9 Carelog 관계형 의존 분해 (전환 난도, 설계 조건)

원칙: 아래 항목은 PostgreSQL 영구 유지의 근거가 아니다. 각 항목의 난도와 DynamoDB 설계 조건만 적는다. 근거 위치는 carelog-be 02ea01d 기준이다.

| 의존 | 근거 위치 | 난도 | DynamoDB 설계 조건 |
|---|---|---|---|
| JSONB 저장만(연산자 질의 0건) | 일지 JSONB 컬럼 | 하 | 문서 속성으로 저장 |
| refresh 비관적 잠금 | Identity 이관 범위 | 하 | Identity 설계(version CAS)에서 처리 |
| 관계 중복 방지 | RelationRepository.java :27-31 | 중 | 잠금 항목 attribute_not_exists |
| 일정 상태 전이 | CustomerEventRepository.java :19-27 | 중 | version CAS |
| 테넌트 필터 | TenantAspect.java :20-27 | 중 | PK에 ORG# 필수 |
| COALESCE 기간 정렬 | 일정·일지 정렬 쿼리 | 중 | effectiveAt 계산 속성 + GSI |
| 부분 문자열 이름 검색 | UserRepository.java :38, :43 | **상** | org 파티션 Query + 메모리 필터. 암호화 필드는 HMAC blind index. 검색 인프라 금지 후보 |
| 일지 previousId 체인 | 일지 서비스 | 하 | SK를 JOURNAL#root#v<n>으로 |
| 멱등 기록 | 요청 멱등 처리 | 하 | ClientRequestToken 방식 |
| 제품 FK 6 | Flyway V1·V4·V5·V8·V9 | 중 | ConditionCheck |
| Redis 블랙리스트·OAuth state | 인증 계열 | 하 | DynamoDB TTL |
| Kakao egress | 외부 호출 | 하 | Non-VPC 영향 확인(NAT 정정과 연계) |

- 종합 난도: 중. 유일한 상 항목은 부분 문자열 검색이다(O-L).
- 테이블 12개 중 5개가 인증 계열, 제품 테이블은 7개다(입력 분석 기준).
- 추론·확인 필요: JournalServiceImpl.java :124 findById(previousId)가 Hibernate 테넌트 필터 밖일 가능성(U-15). Carelog 메인에 시험 확인을 요청할 후보다.

### 3.10 Track F: NAT·ECS·ALB·Aurora 제거 가능 조건 (체크리스트, 실행 아님)

이 절은 제거 조건만 정한다. 이 문서는 어떤 리소스도 제거하거나 변경하지 않는다.

| 대상 | 위치 | 제거 전 필수 조건 |
|---|---|---|
| NAT | platform-infra `environments/dev/shared/main.tf` :44-65 | 운영 세션이 라이브 부재를 읽기 조회로 확인 → private egress 사용 0 확인 → 기본값 false PR(plan_destroy_gate, Owner allow_destroy) |
| ECS gateway | `platform/services.tf` :105-152 | API GW + authorizer 전환, T-06 완료, RPL-450 동등 검증 |
| ECS core | 같은 파일 | Identity Lambda 정본 + 인증 경로 이전 완료 |
| ECS carelog·finance | 같은 파일 | 도메인 L1-b·L2 통과, 이관 리허설(P2), Cutover(P3) 후 관찰, 역이관 리허설(C6) |
| 클러스터·Cloud Map·ecs-wake | `environments/dev/ecs-wake/main.tf` :100-110 | 위 서비스 0개 후 Owner allow_destroy |
| ALB | `platform/ingress.tf` :18 | 라이브 여부 확인, Tunnel 경로 검증. 기본값 `platform/variables.tf` :74-77과 `idle-scale-to-zero.tf` :2 주석 불일치 확인 |
| Aurora | `environments/dev/shared/main.tf` :105-136, deletion_protection :118 | 쓰기·연결 0 관찰, Identity M6, 도메인 Cutover P3·P4 Owner 승인, 수동 스냅샷·복원 리허설, deletion_protection 해제 별도 Owner 승인, 스냅샷 보관 기간 결정(O-N) |

### 3.11 출시 전 전환 기준 (DEC-192, 2026-12-23)

목적: 출시 전에 저장소 구조와 Identity 의존성을 정리한다. 비용 절감보다 운영 구조 단순화와 Cold Start 개선이 먼저다. DEC-192가 정한 원칙을 확인할 수 있는 조건으로 풀어 쓴다. 이 절의 세부 조건은 작성 측 정리이며, 실행은 별도 Owner 승인이다.

#### 3.11.1 데이터 구분

| 구분 | 뜻 | 전환 때 처리 |
|---|---|---|
| 실사용자 데이터 | 실제 이용자가 만들었거나 실제 이용자를 가리키는 데이터 | 보존한다. 이전하거나, Owner가 따로 정한 방식으로 처리한다 |
| 시스템 초기화 데이터 | 서비스가 동작하려고 코드나 마이그레이션이 넣은 데이터(예: 제품 클라이언트 등록) | 이전하지 않는다. 새 저장소에 설정이나 초기화 코드로 다시 만들고 값이 같은지 확인한다 |
| 시험 데이터 | 시험이나 점검을 위해 만든 데이터 | 이전하지 않는다. 필요하면 새로 만든다 |

- 어느 쪽인지 근거로 확인하지 못한 데이터는 실사용자 데이터로 본다.

#### 3.11.2 "보존할 데이터 없음" 확인 절차

보존 대상 데이터의 유무는 아래 절차로 판정한다.

1. 환경과 데이터베이스마다 따로 확인한다. 한 곳의 결과를 다른 곳에 쓰지 않는다.
2. Owner 승인을 받은 읽기 전용 조회로 표별 건수를 센다. 개인정보와 행의 값은 출력하지 않는다.
3. 0건이 아닌 표는 §3.11.1에 따라 나누고, 나눈 근거를 남긴다.
4. 표 목록을 실제 스키마와 대조한다. 빠진 표가 있으면 확인이 끝난 것이 아니다.
5. 조회하지 못했거나 나누지 못한 데이터가 있으면 UNKNOWN이다. "없음"으로 적지 않는다.
6. 전환 직전에 쓰기를 멈추고 다시 센다. 처음 확인한 뒤 데이터가 생겼을 수 있다.
7. 결과는 Jira에 남긴다. 공개 문서에는 건수를 쓰지 않는다.

| 결과 | 다음 행동 |
|---|---|
| 보존할 데이터 없음 | 이전 프로그램을 만들지 않는다. 새 저장소를 초기화하고 계약을 검증한다 |
| 보존할 데이터 있음 | §6과 §7의 이전·검증·되돌리기 규칙을 따른다 |
| UNKNOWN | 멈춘다. 이전 프로그램을 생략하지 않는다 |

- "없음"이라는 결과는 삭제 승인이 아니다. 기존 데이터는 별도 Owner 승인 전까지 지우지 않는다(DEC-188).

#### 3.11.3 새 저장소 검증

- 기능, 인증, 권한, 암호화, 복구 계약을 DynamoDB 기준으로 검증한다. 하나라도 실패하거나 실행하지 않았으면 전환하지 않는다.
- PostgreSQL과 DynamoDB에 동시에 쓰는 운영은 하지 않는다. 전환은 도메인 단위로 한 번에 한다(§3.3).
- 이전 프로그램을 생략해도 되돌리는 방법은 정해야 한다. 전환 뒤 새로 생긴 데이터를 어떻게 할지 변경 계획에 적는다.

#### 3.11.4 Aurora 제거 조건

§3.10의 Aurora 행을 세 가지로 나눈 것이다. 모두 충족해야 제거 승인을 요청할 수 있다.

| 구분 | 조건 |
|---|---|
| 기술 | Aurora를 쓰는 곳을 서비스별로 모두 확인했다. Core, Finance, Carelog, 배포와 운영 작업을 포함한다. 확인한 곳이 모두 새 저장소로 바뀌었고, Aurora 연결과 쓰기가 0임을 관찰했다 |
| 기술 | Carelog 계정 표 5개(`platform_accounts`, `password_credentials`, `external_identities`, `refresh_token`, `product_clients`)를 쓰는 경로가 없다 |
| 기술 | Carelog `users`의 로그인·계정 연결 열 처리 방법을 정했고, 새 제품 저장소로 로그인 정보를 옮기지 않는다 |
| 데이터 | §3.11.2의 확인이 환경별로 끝났다. 보존할 데이터가 있으면 이전과 대조가 끝났다. UNKNOWN이 없다 |
| 복구 | 새 저장소의 백업에서 실제로 복원해 확인했다. Aurora의 마지막 스냅샷도 복원해 확인했다. 스냅샷 보관 기간이 정해졌다(O-N) |
| 승인 | 정확한 변경 계획과 검증 결과를 냈고, 별도 Owner 승인을 받았다 |

- Carelog에는 DEC-188의 제거 조건 6개도 있다. 그 6개는 아직 제안이며 Owner 확인을 기다린다.

#### 3.11.5 Aurora 의존성 목록과 제거 순서

2026-12-23에 각 저장소의 `origin/dev`를 검색하고 읽어 정리했다. 실행 환경은 조회하지 않았다. 제거를 계획할 때 다시 대조한다.

기준 커밋: platform-services `088dbe9`, finance-harness-be `2ed9f87`, carelog-be `fceb927`, platform-infra `5d68c5b`.

| 대상 | 스키마와 표 | 초기화 데이터 | DynamoDB 전환 상태(코드) |
|---|---|---|---|
| Core / Identity | Flyway V1~V6, 표 7개: `platform_accounts`, `password_credentials`, `external_identities`, `refresh_token`, `product_clients`, `carelog_registration_operation`, `shared_signup` | V1의 `product_clients` 2건 | `platform.identity.store` 기본값은 `jpa`. Lambda 프로필은 `dynamodb`이고 데이터소스와 Flyway를 구성하지 않는다 |
| Finance | Flyway V1~V5, 표 6개: `journals`, `investment_journals`, `study_journals`, `study_open_questions`, `journal_idempotency_records`, `journal_retrospectives` | 없음 | 저널 저장소 기본값은 PostgreSQL. DynamoDB 스위치는 켜야만 동작한다 |
| Carelog 제품 표 | Flyway V1~V11 중 표 7개: `users`, `relations`, `relation_journals`, `journal_templates`, `customer_events`, `idempotency_records`, `external_manager_projection_receipts` | 없음 | 일지 템플릿만 DynamoDB 구현과 스위치가 있다. 기본값은 `jpa` |
| Carelog 계정 표 | 같은 Flyway의 표 5개(§3.11.4) | V6의 `product_clients` 2건 | 없음. 플랫폼 Identity 연결로 대체한다 |

- Carelog V3은 초기화 데이터가 아니다. 이미 있던 `users` 행으로 계정 표를 채우는 이전 코드다. 그 결과로 생긴 행은 §3.11.1에 따라 나눈다.
- Flyway 이력 표(`flyway_schema_history`)도 서비스마다 생긴다. 위 표 수에는 넣지 않았다.

| 배포·운영 의존 | 위치(platform-infra는 별도 표시) |
|---|---|
| Aurora 클러스터, 인스턴스, 서브넷 그룹, DB 보안 그룹. 삭제 방지 켜짐 | platform-infra `environments/dev/shared/main.tf` |
| Core ECS의 데이터소스 설정 | platform-infra `environments/dev/platform/services.tf`, `dev-dual-auth.tf` |
| Finance·Carelog ECS의 데이터소스 설정 | platform-infra `environments/dev/finance/main.tf`, `environments/dev/carelog/main.tf` |
| Carelog 마이그레이션 작업, 적용 전 스냅샷, 적용 기준 SHA | platform-infra `environments/dev/release/carelog/`, `environments/dev/release-boundaries/main.tf` |
| Core DB 읽기 전용 점검 | platform-infra `environments/dev/release/platform/core-db-readonly-check.tf` |
| Aurora 구성을 확인하는 계획 검사 | platform-infra `.github/scripts/plan_destroy_gate.sh` |
| 배포 워크플로의 마이그레이션 게이트 | platform-services, finance-harness-be, carelog-be의 DEV 배포 워크플로 |
| 배포 전 Flyway 비활성 검사. Gateway를 뺀 작업 정의에 `SPRING_FLYWAY_ENABLED=false`가 명시돼 있지 않으면 배포를 막는다 | platform-infra `.github/workflows/dev-ecs-release.yml` |
| Dev AI 권한 도구에 넘기는 Aurora 접속값(주소, 데이터베이스 이름). 도구 구성을 켜면 필수 입력이다 | platform-infra `environments/dev/platform/devai-grant-operator.tf` |
| Dev AI 권한 도구의 JPA 모드 | platform-services `platform-core/dev-ai-grant-cli`. DynamoDB 모드는 Aurora에 연결하지 않는다 |

UNKNOWN: DEV에서 실제로 쓰는 스위치 값, 실제로 적용된 Flyway 버전, 표별 행 수.

제거 순서 (작성 측 제안):

1. 제품별로 코드를 전환하고 검증한다.
2. 전환 승인을 받고 전환한다.
3. 배포 정의에서 DB 설정을 뺀다.
4. 마이그레이션 게이트와 작업을 뺀다.
5. JPA와 Flyway 코드를 지운다.
6. 되돌리기 기한이 지난 뒤 Aurora를 제거한다.

- Dev AI 권한 도구의 Aurora 접속값은 3에서, Flyway 비활성 검사는 3과 4에서 함께 바꾼다. 작업 정의에서 Flyway 설정만 먼저 빼면 이 검사가 배포를 막는다. 접속값을 빼기 전에 도구의 JPA 모드를 더 쓰지 않는지 확인한다.
- 실제 환경을 바꾸는 단계와 배포 보호 장치를 빼는 단계는 각각 별도 Owner 승인이다.
- 3~5를 하면 Aurora로 되돌리기가 어려워진다. 되돌리는 방법이 Aurora라면 기한이 지나기 전에 5를 하지 않는다.
- 세 서비스가 한 클러스터를 함께 쓴다. Finance를 먼저 끝내도 Core나 Carelog가 남아 있으면 클러스터를 제거할 수 없다.

#### 3.11.6 Core와 Dev AI의 경계

- Core V4~V6: 실제 적용 상태를 읽기 전용으로 확인하기 전에는 적용하지 않는다(HOLD). 확인한 뒤에도 적용은 별도 Owner 승인이다. 배포 보호 장치는 그대로 둔다.
- Dev AI 인증은 Identity Lambda와 DynamoDB로 동작한다(§3.1). Core 배포와 V4~V6 적용을 Dev AI 출시의 선행 조건으로 두지 않는다.
- 이 전환 작업은 Dev AI 출시 작업과 저장소, 브랜치, 배포 범위를 나눈다.
- 에픽 → dev 병합 시점(DEC-178)은 DEC-192로 자동으로 바뀌지 않는다. 앞당길지는 남은 Owner 결정이다. 이 시점이 정해지기 전에는 Carelog 계정 표 제거를 끝낼 수 없다. 계정 표를 대신할 플랫폼 Identity 전환이 이 에픽에 있기 때문이다. DEC-171의 시점도 그대로다.

#### 3.11.7 하지 않는 것

- ADR-0027은 dev에만 있고 발효 전이다. 발효 전에는 제품 앱을 Outbox·알림에 연결하지 않는다.
- AWS Apply, DB Cutover, 데이터 삭제, Aurora 제거는 이 절로 승인되지 않는다.

## §4. Backend Foundation (Track C)

### 4.1 구조 원칙

- platform-core는 모듈러 모놀리스로 유지한다. 독립 서비스는 이미 정해진 OAuth·MCP·Snapshot Lambda만이다.
- Identity 안의 Dev AI 전용 코드는 하위 모듈(`identity-devai`, `identity-devai-web`)로 **패키지 분리만** 하는 후보다(동작 불변, 실제 분리는 승인 후).
- 라이브러리 추출은 실제 재사용 근거가 있을 때만 한다. 근거의 형태(같은 제품 안의 여러 호출처, 또는 다른 제품)는 §4.10 표에 항목별로 적는다. 제품 간 추출은 여전히 두 곳 이상의 소비자를 요구한다(rule of three). Migration Toolkit은 현재 소비자가 Identity 1개뿐이므로, 명명된 두 번째 소비자 매핑이 확인되기 전까지 추출을 보류한다(RPL-600 시작 조건, §6.5).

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
| Data Mapper | floorSeconds 시간 정밀도 규칙 | EPIC `IdentityItemConverter.java :117` 확인. dev에는 없음(EPIC 병합 PR #120, `2b5e4a6`). 변환기·검증기 4곳 + 발급기 | 규칙만 추출, 필드 매핑은 Adapter 내부 |
| Migration Toolkit | IdentityMigrationVerifier, Issue 모델 | EPIC에만 있음. 소비자 1개(Identity), 확인된 두 번째 소비자 없음 | RPL-600·601 우선순위는 2026-12-21 Owner 결정. 추출은 RPL-600 시작 조건(명명된 두 번째 소비자 매핑, §6.5) 충족 시에만. 미충족이면 보류. 제품 매핑 정의는 제품 세션 몫 |
| Lambda Runtime | StreamLambdaHandler, fail-closed 설정 | 1곳 | 보류. 체크리스트·시험으로 먼저 |
| 이벤트·멱등·트랜잭션 | 트랜잭션 실행기, ClientRequestToken 멱등 | 위와 같음. Outbox Java 코드 0건(shared-audit DURABLE_OUTBOX는 enum뿐) | 트랜잭션·멱등 추출(RPL-596·598). Outbox 계약·relay 원형은 RPL-599에서 만든다. 범용 이벤트 발행 추상화는 금지(§4.9 금지 추상화) |
| 공통 테스트 (TCK) | IdentityPortContractTest (dev 빈 뼈대), AccountStatusLedgerPortContractTest (EPIC) | dev: 하위 구현 0개. EPIC 0024b34: JPA(postgres:16-alpine)·DynamoDB Local 2.5.2 구현 2개, CI 필수(RPL-561 병합) | testFixtures 추출 + L2 동시성 시험 (RPL-597). 빈 뼈대는 실제 계약으로 채운다 |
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
foundation-dynamo      (DynamoTransactions, Spring 비의존, AWS SDK v2, --release 17)
   ▲
foundation-spec-vectors (언어 독립 규칙 명세·시험 벡터, 시험 전용)
   ▲
(보류) foundation-spring-starter: 만들지 않음 (§4.9)
```

- 모듈 이름은 §4.9 추천 이름과 같다. 별도 foundation-api·foundation-adapter-aws 모듈은 §4.9 추천에 없다.

- Java 버전: Carelog는 Java 17 / Boot 3.4, platform-core는 Java 21 / Boot 4.1.1. 라이브러리는 **Java 17 바이트코드**, 코어는 Spring 비의존.
- 숨은 비용: 두 Boot 버전을 한 라이브러리로 묶으면 starter가 두 벌 필요할 수 있다(UNKNOWN, U-7).

### 4.6 저장소·배포 전략 비교

| 안 | 장점 | 단점 | 판정 |
|---|---|---|---|
| (1) 멀티모듈 유지 (모노레포 내 모듈) | 변경 비용 최소, 원자적 변경 | 외부 소비자가 소스를 가져가야 함 | 초기 |
| (2) 독립 저장소 + GitHub Packages | 버전 경계 명확 | 저장소 생성은 Owner 승인 필요, 유지 비용 | 보류 |
| (3) 모노레포 안 publish 모듈 | 게시와 개발 분리, 신규 저장소 불필요 | 모듈 경계 규율 필요 | **추천** |

- 게시 시점: 첫 외부 소비자(Finance·Carelog DynamoDB Adapter 착수, 또는 Notification 적용 RPL-579) 때 (O-D). RPL-579는 Shared Notification Epic RPL-577의 하위 작업이다. 구현 우선순위 상향은 게시 시점을 바꾸지 않는다.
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

### 4.9 추출 범위와 순서 (2026-12-20 분석, 2026-12-21 우선순위 갱신)

2026-12-21 Owner 결정으로 구현 우선순위를 올렸다. 실제 재사용 모듈을 Epic RPL-595 하위 작업으로 구현한다. 순서는 F1(DynamoTransactions 추출, RPL-596) → F2(TCK testFixtures·L2, RPL-597) → F3(멱등성 계약, RPL-598) → F4(Outbox 계약·relay, RPL-599) → M1(Migration 공통 층, RPL-600) → M2(실행 틀, RPL-601)다. 추출은 §4.10 재사용 근거가 있는 항목에만 한다. 언어 독립 규칙 명세와 공용 시험 벡터(JSON)는 정본 위치를 두고 Java 구현과 함께 간다. 패키지 게시는 여전히 Owner Gate다(§4.6, O-D).

| 후보 | 현재 사용처(사실) | 추출 시점 | 언어 독립 필요 |
|---|---|---|---|
| DynamoTransactions | identity adapter/dynamodb/DynamoTransactions.java :35-227 (dev에도 있음). 어댑터 7개(Registration, StatusStore, ConsentConfirmToken, EmailVerification, GoogleAccount, TokenSession, RefreshToken). GrantPending은 EPIC에서 삭제됐다. AccountStatusStoreException 결합 7곳(EPIC `0024b34` `DynamoTransactions.java` 재확인: import :3, Javadoc :32, throw 5곳 :163, :184, :208, :213, :224) | RPL-596 (F1). 예외 결합 해제 후 | 의미 규칙(자리표시자 검사, 취소 원인 인덱스 판정, Conflict만 3회 재시도) |
| HMAC 파생 | 4방식 상이: 이메일 인덱스 keyId#hex(HmacEmailIndexKeyer.java :31), 인증 코드 해시, loginfail-anon 접두(DynamoCredentialAdapter.java :223-231, keyId 없음), Owner 바인딩(OwnerBindingHasher.java :21, :34-44) | 코드 보류, 규칙·벡터만 | 필요 |
| 시간 변환 | floorSeconds는 EPIC `IdentityItemConverter.java :117`에 있고 dev에는 없다(EPIC 병합 PR #120). ceil 함수는 코드에 없음 | 규칙·벡터 (F3 계약 범위) | 필요 |
| Mapper | DynamoAccountProfileMapper 1곳 | 추출 안 함 | 아니오 |
| 저장소 계약 | 포트 30여 개, identity 전용. dev의 IdentityPortContractTest.java :13-21은 빈 뼈대. EPIC에는 구현 2개(§4.3) | RPL-597 (F2) testFixtures·L2 | 명세로 |
| Lambda Runtime | StreamLambdaHandler.java :35-54, aws-serverless-java-container-springboot4 3.0.6(Boot 4 전용) | 보류, 체크리스트·시험 먼저 | 아니오 |
| Migration Toolkit | RPL-565 1회 사용(EPIC) | M1·M2 (RPL-600·601). 공통 층은 C1~C6 중 재사용 근거가 있는 것부터. RPL-600 시작 조건(§6.5) 충족 시에만, 현재는 보류. 제품 매핑 정의는 제품 세션 몫 | 보고 JSON 형식만 |

- 패키지 구조(추천, 승인 전): platform-core 안 foundation-dynamo(Spring 비의존, AWS SDK v2만, `--release 17`) + foundation-spec-vectors(미착수, dev에 디렉터리 없음). foundation-dynamo는 dev에 이미 있고 `verifyModuleBoundaries`의 `foundationModulePaths`(platform-core/build.gradle.kts :40)에 등록돼 있다. foundation-spec-vectors를 추가하려면 같은 목록에 등록하는 게이트 변경이 필요하다. 이는 빌드 게이트 변경이므로 독립 검수 대상이다.
- 게시 방식: GitHub Packages Maven, SemVer 0.x, 1.0 이후 japicmp 검사, BOM. Starter는 만들지 않는다(Boot 3·4 Jackson 분기).
- 언어 비강제: Carelog는 Boot 3.4.5·Java 17, Finance는 Boot 4.1.0·Java 21. 두 저장소 모두 DynamoDB·HMAC 코드가 0건이다. 모든 Lambda를 Java로 강제하지 않는다.
- 언어 독립 계층: spec/<rule>.md + vectors/<rule>.v<N>.json(불변, 시험 전용 키만). 정본 위치는 hfd를 추천하고(O-E), 각 저장소는 SHA 고정 복사 + CI 해시 비교.
- 금지 추상화: 범용 ORM·자동 Mapper, Repository<T,ID>, 공통 Hasher 인터페이스, 공통 시간 래퍼, Boot Starter, 공통 Lambda 핸들러 기반, Migration 프레임워크·DSL, Consent·ClientEpoch Java 재구현, 이벤트 발행 추상화.
- 크리티컬 사실(Owner 결정 O-M): 이메일 정규화가 2종이다. DevAiEmail.java :25는 trim + NFC + 소문자, OwnerBindingHasher.java :51은 strip + NFKC + 소문자. 통일하면 기존 키가 바뀌어 이관이 필요하다. 추천은 용도별 유지 + 명세로 고정이다.
- UNKNOWN: Node OAuth·MCP TransactWrite·IP HMAC 동작, aws-serverless-java-container 3.0.6의 Boot 4.1.1 동작, 정규화 차이의 실데이터 영향. 빌드·시험은 NOT_RUN.

### 4.10 재사용 현황 (2026-12-21 인벤토리)

- 기준: 읽기 전용 조사. 빌드·시험은 실행하지 않았다(NOT_RUN). 상세 근거는 인벤토리 파일이 원본이다.
- 경로 약어: I = `platform-services`의 `platform-core/identity/src/main/java/com/ranikunlabs/platform/identity`, EPIC = `epic/RPL-559-identity-dynamodb` `0024b34`(dev 미병합).
- 라벨: REUSABLE_NOW(그대로 재사용 가능) / EXTRACTABLE(공통 모듈로 분리할 대상) / REFERENCE_ONLY(참조만, 코드 복사 금지) / ABSENT(코드 없음, 신규 작성).

| 라벨 | 항목 | 근거 (경로:줄) | 비고 |
|---|---|---|---|
| REUSABLE_NOW | DynamoRequestMaps | I/adapter/dynamodb/DynamoRequestMaps.java:10 | Dynamo 요청 맵 헬퍼 |
| REUSABLE_NOW | DynamoAuditKeys | I/adapter/dynamodb/DynamoAuditKeys.java:13-26 | 감사 키 규칙 |
| REUSABLE_NOW | Clock 주입 | java.time.Clock Bean 주입 | 공통 시간 래퍼는 금지(§4.9) |
| EXTRACTABLE (최우선) | DynamoTransactions | I/adapter/dynamodb/DynamoTransactions.java:35-227 (dev에도 있음, 사용처 7) | RPL-596 (F1). 예외 `AccountStatusStoreException` 결합 7곳 해제 필요 |
| EXTRACTABLE | Port 30여 개 | I/application/port/** (SDK·JPA 타입 없음) | Identity 전용. 제품 공통화 근거 아님 |
| EXTRACTABLE | 저장소 선택 패턴 | I/IdentityStore.java:15-45 (`platform.identity.store=jpa\|dynamodb`) | 패턴만 추출 |
| EXTRACTABLE | 낙관적 version 패턴 | DynamoAccountStatusStoreAdapter, DynamoAccountStatusLedgerAdapter (EPIC) | JPA 쪽은 PESSIMISTIC_WRITE·@Version으로 의미가 다르다 |
| EXTRACTABLE | 계약 테스트 기반 | EPIC `src/test/.../contract/AccountStatusLedgerPortContractTest.java:23`, 구현 2개(postgres:16-alpine, dynamodb-local 2.5.2), CI 필수 `rpl51-identity-failclosed-hosted.yml:67-68` | RPL-597 (F2) |
| EXTRACTABLE | 테스트 Dynamo 대역 | I 테스트 InMemoryDynamoDb.java:40 | testFixtures 후보 |
| EXTRACTABLE | 토큰·이메일 인덱스 | SecureTokenGenerator.uuidV4, HmacEmailIndexKeyer.java:31 | HMAC 파생 4방식은 규칙·벡터만(§4.9) |
| EXTRACTABLE (조건부: 두 번째 소비자 매핑 필요) | Migration 모델·변환·검증 | EPIC `I/migration/`: IdentityMigrationModel, IdentityItemConverter.java:34(floorSeconds :117), IdentityReverseItemConverter.java:39, IdentityMigrationVerifier.java:37, IdentityMigrationGuards.java:26 | EPIC에만 있음. 소비자 1개(Identity). RPL-600 (M1) 시작 조건 미충족 시 추출 보류(§6.5) |
| REFERENCE_ONLY | 등록 유일성 guard 항목 | I/adapter/dynamodb/DynamoAccountRegistrationAdapter.java:23, :90-136 | 패턴 참조 |
| REFERENCE_ONLY | 원장 잠금 포트 | AccountStatusLedgerPort.withLockedAccount (JPA·Dynamo 구현 2개). Javadoc에 "Aurora-side source of truth" 문구가 남아 있음 | 저장소 중립 문구로 고쳐 추출 |
| REFERENCE_ONLY | 등록 포트 불일치 | AccountRegistrationPort(Dynamo만) vs IdentityAccountRegistrationPort(JPA) | 이름·계약 통일 필요 |
| REFERENCE_ONLY | 설정 fail-fast | IdentityDynamoStoreConfiguration RELATIONAL_ONLY_FLAGS | 패턴 참조 |
| REFERENCE_ONLY | PostgreSQL 멱등 정본 | Carelog `IdempotentCreateExecutor.java:13-23` + `V10__idempotency_records.sql` | PG 쪽 멱등 정본. RPL-598 (F3) 입력 |
| REFERENCE_ONLY | Outbox relay 참조 | oh-my-ai `server/oauth/dynamo-adapter.mjs`, `scheduled-drain.mjs` | Node 참조. Java 복사 금지 |
| REFERENCE_ONLY | Finance 멱등 저장소 | Finance `JournalIdempotencyRepository`, `JournalIdempotencyRepositoryContractTests.kt:71` (Spring 예외 단언) | 계약 수정 필요 |
| ABSENT | Outbox Java | shared-audit `DURABLE_OUTBOX`는 enum만 있음 | RPL-599 (F4) 신규 |
| ABSENT | Dynamo 공통 오류 계층 | 없음 (PG 쪽은 `IdentityConstraintViolationTranslator`의 23505 변환만) | RPL-597·598에서 정의 |
| ABSENT (일부 구현) | L2 동시성 TCK | foundation-dynamo에 DynamoDB Local 실제 엔진 동시 쓰기·원자성 시험 병합(`c5e5e14`, PR #125). Identity 계약 시험 이전은 RPL-559 Epic 대기 | RPL-597 (F2) 잔여 |
| ABSENT | Migration 실행 틀 | Export/Import, dry-run CLI(C1), keyset checkpoint·resume(C2), 멱등 적재(C3), cutover helper | RPL-601 (M2) 신규 작성. 공통화 범위는 재사용 근거로 확정 |
| ABSENT | 인프라 모듈 | platform-infra 재사용 DynamoDB Terraform 모듈 | 필요 시 별도 Epic 판단 |
| ABSENT | 공개 패키지 | publishing 없음, 0.1.0-SNAPSHOT | 게시는 Owner Gate |

- 빌드 관점: composite build의 `verifyModuleBoundaries`가 feature 모듈 간 의존을 금지한다. 공통 모듈 추가 시 `foundationModulePaths`(build.gradle.kts :40)에 등록해야 한다. foundation-dynamo는 등록돼 있고, foundation-spec-vectors는 미등록(미착수)이다(§4.9). 이 변경은 빌드 게이트 변경이라 독립 검수 대상이다.
- Java 버전: platform-core는 Java 21 / Boot 4.1.1, Carelog는 Java 17 / Boot 3.4.5, Finance는 Java 21 / Boot 4.1.0. 공통 모듈은 Java 17 바이트코드(§4.5).

### 4.11 구현 작업 구성 (Epic RPL-595)

설계 PR #129는 새 Jira를 만들지 않았다. 아래 키는 2026-12-22 Jira 조회 기준으로 존재가 확인된 Epic·하위 작업 키다(RPL-595 Epic, RPL-596~601 하위 작업, 모두 할 일(To Do)). 이 문서는 책임 경계만 정한다.

| 키 | 항목 | 책임 경계 |
|---|---|---|
| [RPL-595](https://ranikunlabs.atlassian.net/browse/RPL-595) | Epic: Backend Foundation·Migration Toolkit 최소 구현 | 이 Epic 하위 구현 전체 |
| [RPL-596](https://ranikunlabs.atlassian.net/browse/RPL-596) (F1) | DynamoTransactions 추출 (`foundation-dynamo`) | 트랜잭션·예외 결합 해제 |
| [RPL-597](https://ranikunlabs.atlassian.net/browse/RPL-597) (F2) | TCK testFixtures·L2 동시성 시험 | 계약 테스트 공용화 |
| [RPL-598](https://ranikunlabs.atlassian.net/browse/RPL-598) (F3) | 멱등성 계약 | PG 정본 + Dynamo 구현 계약 |
| [RPL-599](https://ranikunlabs.atlassian.net/browse/RPL-599) (F4) | Outbox 계약·relay 원형 | Notification 첫 적용 입력 |
| [RPL-600](https://ranikunlabs.atlassian.net/browse/RPL-600) (M1) | Migration 공통 층 | C1~C6 중 재사용 근거가 있는 항목. RPL-600 시작 조건(§6.5) 충족 시에만, 현재는 보류 |
| [RPL-601](https://ranikunlabs.atlassian.net/browse/RPL-601) (M2) | Migration 실행 틀 (신규) | dry-run·checkpoint·멱등 적재 |

구현 상태 (2026-12-22 확인, platform-services `dev` 기준):

- RPL-596: 공통 모듈 `platform-core/foundation-dynamo`(DynamoTransactions 추출)는 `dev`에 있다(추출 커밋 `292b812`, RPL-596 마지막 커밋 `a90c5d5`, 2026-12-21).
- RPL-596: Identity 호출처는 아직 전환되지 않았다. `dev`의 `platform-core/identity`는 `foundation.dynamo`를 import하지 않고 자체 `DynamoTransactions`를 계속 쓴다.
- RPL-597 (부분 완료): foundation-dynamo에 DynamoDB Local 실제 엔진 동시 쓰기·원자성 시험이 `dev`에 병합됐다(`c5e5e1410b3a554f8c03d0ac7bb9c704c750561f`, PR #125). Identity 계약 시험 이전은 RPL-559 Epic을 기다린다. 나머지 범위는 RPL-597에 남아 있다.
- 따라서 제품 전환은 완료되지 않았다. 이 상태는 공통 모듈과 시험의 존재일 뿐이며, 나머지 F2~F4·M1~M2 구현 완료나 Owner 승인을 뜻하지 않는다.

책임 경계(중복 금지):

- RPL-566: 이 설계 문서와 결정 기록. 구현하지 않는다.
- RPL-559·RPL-565: Identity DynamoDB 전환과 데이터 이관 검증기. 이 Epic의 추출 원천이지만 전환 자체의 책임은 그쪽이다.
- RPL-579: Notification Outbox 적용 (Shared Notification Epic RPL-577의 하위 작업). Notification은 F4 결과의 첫 적용 후보다.
- RPL-552·RPL-564: 이 Epic과 별개. 책임을 나누어 다룬다.
- 제품 적용(Finance·Carelog 점진 적용)은 이 Epic 완료 뒤 제품 세션이 맡는다.
- 실제 데이터 이관·Cutover·Aurora 제거·신규 저장소·패키지 공개는 기존 Owner Gate다. 실제 데이터 이관과 Cutover는 각각 별도 Owner 승인을 받아야 하며, 이 Epic(RPL-595)의 구현 완료가 승인을 대신하지 않는다.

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
| G1 | dev 기준 TCK 빈 뼈대, JPA는 mock. 정정: EPIC `0024b34`에는 JPA·DynamoDB 구현 2개가 붙은 계약 시험이 있고 CI 필수다(§4.10). dev 미병합 | 열림 (dev 반영 대기, RPL-597) |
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
| C1 | 실행 틀 (신규, 코드 0건) | 단계 순서, Dry Run(Import 생략하고 보고만), 종료 코드 |
| C2 | 키셋 체크포인트 (신규, 코드 0건) | 테이블별 마지막 PK 기록, 재개 |
| C3 | 멱등 적재 (신규, 코드 0건) | `attribute_not_exists(pk)`. 실패 시 canonical 비교: 같으면 skip, 다르면 격리. 재실행 쓰기 0건 |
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

- 2026-12-21 Owner 결정으로 공통 층(C1~C6)의 구현 우선순위를 올렸다. M1(RPL-600)·M2(RPL-601)에서 최소 구현한다.
- 최소 구현의 범위는 재사용 근거가 확인되는 항목으로 한정한다. C1~C3은 현재 코드가 없어 신규 작성이다.
- 제품 매핑 정의(D1~D4)는 이 Epic 범위 밖이며 제품 세션이 맡는다. 실제 데이터 이관·Cutover는 기존 Owner Gate 대상이다. 각각 별도 Owner 승인이 필요하며 이 문서는 승인하지 않는다.
- M1(RPL-600) 시작 조건: 추출 대상마다 명명된 두 번째 소비자와 매핑(어느 제품의 어느 파일·포트가 쓰는지)을 문서로 확인해야 한다. 없으면 해당 항목의 추출을 보류한다. RPL-600 수용 기준("소비자 1개뿐이면 추출 보류")과 같은 기준이다.
- 현재 Migration Toolkit의 확인된 소비자는 Identity 1개다. 확인된 두 번째 소비자는 없다. Notification은 두 번째 적용 후보이며 확정된 소비자가 아니다.
- 이전 기준 "두 번째 도메인(Finance 저널) 때 추출"은 2026-12-21 결정으로 대체했다. 이 대체는 구현 우선순위만 바꾼다. 추출 자체의 재사용 근거 요구는 그대로다.

### 6.6 PostgreSQL Adapter 가능성

- 공통 층은 DB 종류와 무관하다. PostgreSQL Adapter 추가 시 같은 C1~C6을 쓴다.
- 조건은 §5.3 체크리스트를 따른다.

### 6.7 언어 중립 전환 계약과 Node.js/TypeScript 적용 (RPL-564)

- 목적: ECS/Lambda, PostgreSQL/DynamoDB 양방향 전환의 공통 계약이 Node.js/TypeScript 제품에도 맞는지 구분해 적는다(Owner 지시, 2026-12-30). 이 절은 설명이며 실행 허가가 아니다. 구현·배포·Migration·Cutover는 기존 Gate를 따른다.
- 상태: 아래 각 문서의 상태(draft, proposed, 발효 여부)를 그대로 따른다. 이 절은 상태를 바꾸지 않는다.

**(1) 언어와 무관한 공통 계약.** 내용은 각 정본에 있고 여기에는 복사하지 않는다.

| 항목 | 정본 | 현재 상태 |
|---|---|---|
| 제품 배포·되돌리기 규칙 R1~R7 | [product-release-contract.md](../../contracts/backend-service-foundation/product-release-contract.md) §2, §7 | draft, 발효 전 |
| 정본 저장소 | [ADR-0025](../../adr/ADR-0025-relational-first-dynamodb-first-runtime.md) §2 항목 4(Identity 인증 정본 예시). 서비스 간 전역 ACID 가정 없음: [distributed-consistency-policy.md](./distributed-consistency-policy.md) §2 | ADR-0025 `proposed` / `accepted_with_constraints` |
| 멱등 결과 구분 | [distributed-consistency-policy.md](./distributed-consistency-policy.md) §4.1 (첫 요청, 같은 내용 중복, 다른 내용 중복, 처리 중, 완료, 만료). 알림 소비자의 분기는 [shared-notification-detailed-design.md](./shared-notification-detailed-design.md) §6.1 | 정책 Draft |
| 변환 축 | 이 문서 [§6.3](#63-변환-계약-공통-축) | 이 문서와 같음 |
| Outbox 전달 원칙 | [distributed-consistency-policy.md](./distributed-consistency-policy.md) §5, [ADR-0030](../../adr/ADR-0030-storage-neutral-outbox-contract.md) §3 | ADR-0030은 `proposed`다. 일반화는 별도 Owner Gate다. 승인된 것은 Notification 한정 예외(DEC-208)뿐이다 |
| 설정·비밀 참조 방식 | [configuration-and-secret-management-contract.md](../../contracts/backend-service-foundation/configuration-and-secret-management-contract.md) §2 | Proposed, 발효 아님 |
| 로그에 값 금지 | 같은 계약 §4.0 | Proposed, 발효 아님 |

**(2) Java 전용 구현.** Java·Spring 제품에만 적용한다. Node.js/TypeScript 제품에는 적용하지 않는다.

- 라이브러리: `foundation-dynamo`(Spring 비의존, Java 17 바이트코드, §4.5).
- JPA·Flyway: Java 제품의 DB 접근 도구. 내부 Job의 Spring Boot Worker + JPA 방식은 [ADR-0023](../../adr/ADR-0023-sqs-messaging-and-environment-isolation.md) §8이 정한다.
- SnapStart 전제: Java 21 Lambda + SnapStart의 실측 근거(RPL-536)는 [ADR-0025](../../adr/ADR-0025-relational-first-dynamodb-first-runtime.md)의 RPL-536 실측 항목을 본다.
- Spring 속성 이름 형식 설정: 계약 §4.3의 `APP_PROTECTED_VALUE_REFS`(`{"<Spring 속성>": "<참조>"}`).
- Gradle 모듈 검사: §4.10의 `verifyModuleBoundaries`(feature 모듈 간 의존 금지).

**(3) Node.js/TypeScript 제품 적용.**

| 항목 | 적용 조건과 현재 확인 사실 | 담당 |
|---|---|---|
| 실행 전환 | 같은 업무 코드에 Lambda 진입점과 HTTP 서버 진입점을 둘 수 있어야 한다. oh-my-ai `origin/dev`의 `server/`에서 MCP는 두 진입점이 있다(`src/http.mjs`는 Node `http` 서버의 `POST /mcp`, `src/lambda.mjs`는 함수 URL 이벤트 진입점이며, 둘 다 `app.mjs`의 MCP 서버를 쓴다). OAuth는 Lambda 진입점만 확인했다(`oauth/lambda-entry.mjs`, `oauth/lambda-handler.mjs`). `server/`에서 OAuth용 HTTP 서버 진입점은 없다. ECS로 옮길 때 Product가 채울 빈칸이며, 지금 만들 필요는 없다. | Platform: 계약. Product: 제품 코드 |
| 배포 | platform-infra `origin/dev` 기준. 배포 도구(`.github/workflows/dev-lambda-release.yml`, `scripts/dev-lambda-release/`)는 ZIP 검사·S3 보관·게시 버전·alias `live` 전환을 한다. 런타임 값은 검사하지 않고 설정 지문으로만 비교한다(`lib.sh` `CONFIG_FIELDS`의 `runtime`). Node 제한은 없다. 함수 생성 모듈 `modules/product-lambda`는 `runtime`을 `java17`·`java21`만 받는다(`variables.tf` 검증). 따라서 Node 함수는 이 모듈로 만들 수 없다. `devai-oauth`·`devai-mcp`는 `config/dev-lambda-products.json`의 허용 목록에 있고 호출 워크플로는 oh-my-ai `dev-lambda-auto-deploy.yml`에 있다. 두 함수는 Terraform 모듈로 만들지 않았다. 두 별칭 `live`는 없다(`docs/dev-lambda-release.md` 349~350행). 이 경로로 OAuth·MCP가 실제 배포된 적은 없다. 배포 기능은 기본 꺼짐이다(`DEV_LAMBDA_RELEASE_ENABLED`). | Platform: 배포 도구·모듈. Product: 제품 배포 실행 |
| 저장소 전환 | Dev AI OAuth는 DynamoDB SDK를 쓴다(`server/oauth`에서 확인). MCP 코드(`server/src`, `server/document-hub`)에서 PostgreSQL 클라이언트는 찾지 못했다. 전수 확인은 아니다. 따라서 지금은 PostgreSQL 전환 구현이 필요 없다. | Platform: 계약. Product: 필요 시 구현 |
| 멱등·Outbox 시험 벡터 | Node 제품이 Outbox나 멱등을 실제로 구현할 때, 그 항목부터 Node용 공용 시험 벡터를 만든다. | Platform: 벡터 형식. Product: 구현·실행 |

**(4) 아직 아닌 것.**

- 범용 이관 도구는 구현되지 않았다. §6.1의 C1~C3은 코드 0건이다.
- Identity 전용 코드(`identity-dynamodb-full-migration.md` 등)는 에픽 브랜치에만 있고 dev에는 없다(§관련 문서 표).
- ADR-0030과 R1~R7은 발효 전이다.
- Node용 공용 시험 벡터는 아직 없다. 위 표의 해당 제품이 구현할 때 만든다.
- Node 함수 생성 경로는 없다. Terraform 모듈은 Java만 받는다.
- 이 절은 새 결정 번호를 만들지 않는다. 비용, 계정 번호, 미해결 보안 결함은 적지 않는다.

## §7. 제품 데이터 단계적 Migration·Rollback (Track D)

| 단계 | 내용 | Rollback | Owner 승인 |
|---|---|---|---|
| P0 | 기존 Lambda 안정화 | 배포 롤백 | 불필요 |
| P1 | Finance 어댑터 + 계약·동등성 시험. 쓰기는 PostgreSQL | 어댑터 제거 | 불필요 (시험 전용) |
| P2 | 이관 리허설 (DEV 데이터) | 리허설 데이터 삭제 | 불필요 (DEV만) |
| P3 | Cutover: 쓰기 중단 → 최종 델타 → 라우팅 전환 | 라우팅 되돌림 + 역이관 | **필수** (데이터 이관과 Cutover 각각 별도) |
| P4 | 불가역: PostgreSQL 쓰기 차단, Aurora 축소 | 스냅샷 복원만 | **필수** (별도 승인) |

- 운영 데이터 Migration은 이 문서의 승인 대상이 아니다. 실행은 별도 Owner 승인 후 별도 계획으로 한다.
- 미결(Owner 확인 필요): P2 "이관 리허설(DEV 데이터)"의 Owner 승인 "불필요 (DEV만)"은 §1.1의 "실제 데이터 이관" Owner Gate와 충돌할 수 있다. 리허설이 실제 데이터 이관에 해당하는지 Owner가 판정하기 전까지 이 표의 "불필요"는 확정이 아니다. 이 문서는 판정하지 않는다.
- 대상 데이터 규모는 UNKNOWN(U-10).

## §8. 문서 drift 목록 (수정은 각 문서 PR에서, 이 PR은 목록화만)

- 2026-12-21 정정(본 문서 내부만): G1·§4.3 TCK 서술, §4.9 DynamoTransactions 사용처(GrantPending → TokenSession), §4.9·§4.3 floorSeconds의 EPIC 병합·dev 미반영 사실, §6.1 C1~C3 "신규" 표기. 아래 X1~X9는 기존 목록 그대로이며 이 PR에서 고치지 않는다.

| ID | 문서·위치 | 현재 내용 | 기준 내용 | 고칠 곳 |
|---|---|---|---|---|
| X1 | full-migration M2 (에픽 브랜치 :241) | timestamp → UTC ISO | LM O-14: epoch 초 floor | 해당 문서 PR (O-14로 통일) |
| X2 | transition-design §7 (:261) | "손실 없이 왕복" | 마이크로초·HMAC 단방향 손실 존재 → "초 정규화 후 동일" | transition-design PR |
| X3 | LM (PR #127) 292행 | 문장 잘림 | 완결 문장 | PR #127 작성자 |
| X4 | transition-design §5 (:189) | TCK 추상 테스트 설계 | 실제는 빈 기반 클래스 | transition-design PR 또는 구현 PR |
| X5 | 계약 §3.2 본문 :156 및 원문 :306, :310 | Owner 승인(DEC-170) 뒤에도 Aurora 정본 문구가 이력 없이 남아 있음 | Owner 승인, 2026-12-23 정식 발효(DEC-193). 본문 잔존 문구는 이력 표기 정리 대상 (개정 블록이 우선) | 계약 PR (표기 정리만) |
| X6 | aws-v2-optimization-roadmap (:19-21) | 4개 EC2 + RDS 구성 | 실제 DEV는 ECS Fargate + Aurora SV2 + Lambda | 로드맵 PR |
| X7 | Carelog 외부 투영 (`ExternalManagerProjectionService.java` :47, V9 마이그레이션) | publicId와 accountId 구분 | PRODUCT_LINK 생성 규칙이 external_account_id 경로를 포함해야 함 (UNK-10, full-migration 에픽 브랜치) | Identity 설계 PR |
| X8 | platform-infra `environments/dev/shared/variables.tf` :49 (NAT 기본값 `true`) | 같은 저장소 CI 설정(`dev-terraform-plan/action.yml` :26-29, :126-127)은 NAT-free 강제 | 코드 기본값과 CI 강제 불일치 | platform-infra PR (Owner 확인 후 기본값 정정) |
| X9 | ALB·scale-to-zero 기본값과 주석: `platform/variables.tf` :74-77(enable_alb 기본 true), `idle-scale-to-zero.tf` :2("Tunnel, no ALB"), `platform/dev-pinned.tfvars` :3 | 기본값과 주석·고정값이 서로 다르다 | 상시비 가정 재산정 전 정리 | platform-infra PR |

## §9. Owner 결정 후보 (각 추천 1개)

| ID | 결정 질문 | 추천 | 트레이드오프 |
|---|---|---|---|
| O-A | 최종 목표 | **S3 최종 목표 확정 (Owner 2026-12-20, Jira RPL-566 코멘트 11853)**. 실행 경로는 S2→S3 단계안, S2는 중간 단계 | 전환기 중첩 비용. 실제 검증 전 ECS·Aurora 제거 금지 |
| O-B | (대체) NAT 라이브 상태 확인 + 코드 기본값 정정 | 운영 세션에 읽기 조회 티켓, 기본값 정정 PR만 먼저 | 라이브 상태가 다르면 운영 변경은 별도 승인 대상. 기존 'NAT 끄기 지금' 후보는 폐기 |
| O-C | Finance 저널 P1·P2를 진행할지 | 측정(M4) 설계 후 진행 | 측정 없이 진행하면 비용·지연 근거가 가정값에 머문다 |
| O-D | Foundation 게시 시점 | 첫 외부 소비자 착수 때 게시. 그 전엔 모노레포 모듈 | 조기 게시는 API 변경 비용을 키운다 |
| O-E | 두 언어 계약 시험 벡터 정본 위치 | hfd 계약 부록. 각 저장소 시험이 같은 벡터 사용 | 벡터 동기화 비용이 생긴다 |
| O-F | ES256·JWKS 전환 시점 | Finance·Carelog 외 검증자가 생기기 전까지 보류 | 지금 바꾸면 HMAC 호환 깨짐 |
| O-G | Docker 필요 계약·동시성 시험(L1-b, L2)을 병합 필수 체크로 지정할지 | 지정 (Identity 포트 한정으로 시작) | CI 시간과 비용이 늘어난다 |
| O-H | product grant 키 형식 | 후보 B `PRODUCT_LINK` 채택 | 키 형식 변경은 되돌리기 어렵다 |
| O-I | Cutover 시 refresh 미이전·전체 재로그인 1회 확정 | 확정 | 사용자 1회 재로그인 부담 |
| O-J | 라이선스·공개 여부 | 이 문서에서 결정하지 않음. 별도 Owner 결정. 현재 All rights reserved 유지. 게시·라이선스 변경은 별도 Owner 승인 | 공개 시 제품명·계정 정보 제거 비용 |
| O-K | RDS Proxy 도입 보류, Gateway 대체 착수는 T-06 이후 | 보류 | 연결 폭주 위험은 연결 상한으로 임시 관리 |
| O-L | Carelog 부분 문자열 검색 요구 수준 | 추천: org 단위 메모리 필터, 검색 인프라(OpenSearch 등) 금지 | 검색 요구가 커지면 설계 재검토 |
| O-M | 이메일 정규화 통일 여부(NFC vs NFKC) | 추천: 용도별 유지 + 명세 고정 | 통일은 기존 키 변경과 이관이 필요 |
| O-N | Aurora 제거 전 수동 스냅샷 보관 기간 | 추천: 90일을 가정값으로 두고 Owner 확정 | 짧으면 복구 여지 감소, 길면 스냅샷 비용 증가(가정) |
| O-P | loginfail·Owner 바인딩 keyId 접두(키 회전) | 추천: 접두 규칙을 명세에 고정하고 회전 절차를 이관 전에 정의 | 회전 절차가 없으면 키 교체 시 조회 실패 위험 |

## §10. UNKNOWN과 다음 행동

### 10.1 UNKNOWN

| ID | 항목 | 확인 방법 |
|---|---|---|
| U-1 | 닫힘: DEC-170(2026-12-18 Owner 승인)이 §3.2 개정 블록을 포함하고, 2026-12-23 `main` 병합으로 정식 발효함(DEC-193)(dev 계약 :160, activation-bundle §2.1 :41). 잔여: 개정 블록 안 `[제안]`·`[미결]` 항목은 발효 미확정(계약 :26) | 해당 항목별 Owner 결정 |
| U-2 | 닫힘(부분): finance-harness-be 34be0ef에서 `@Scheduled`·`@Async` 0건. 잔여: Spring 외 스케줄러 | 잔여 항목 조사 |
| U-3 | 라이브 NAT 상태. 코드 기본값은 `true`(platform-infra `environments/dev/shared/variables.tf` :49)이고 CI는 NAT-free를 강제한다(§3.1). 라이브는 미확인 | 운영 세션 읽기 조회(계정 식별자 인용 금지) |
| U-4 | Finance 저널 질문 수 상한 | 제품 요구 확인 |
| U-5 | Aurora 재개 지연 실측 | M3 측정 |
| U-6 | 예약 동시성 값 | 실측 후 결정 |
| U-7 | Boot 4.1 Lambda 핸들러 호환 | 빌드 시험 |
| U-8 | 소비 저장소별 패키지 접근 권한 방식 | 레지스트리 권한 조사 |
| U-9 | Carelog 제품 DB의 platform_accounts·password_credentials 이관 원천 포함 여부 | Carelog DB 스키마 확인 |
| U-10 | PROD 데이터 규모 | 운영 데이터 조사 (Owner 승인 필요) |
| U-11 | 서울 리전 단가 | AWS 가격표 확인 |
| U-12 | 실제 ECS task 크기, 요청량, Redis 실제 위치 (D-5) | 운영 지표 확인 |
| U-13 | 라이브 ALB·assign_public_ip 여부 | 운영 세션 읽기 조회 |
| U-14 | '무결성 검사 71곳' 출처 재현 불가. 확인된 것: DB FK 10개(제품 6), JPA 연관 5개 | 출처 재조사 또는 폐기 |
| U-15 | JournalServiceImpl.java :124 findById(previousId)가 테넌트 필터 밖일 가능성 | Carelog 메인에 시험 확인 요청 |
| U-16 | Aurora 재개 최대 지연(약 15초 가정의 근거 미확인), ECS 기동 시간 | M3 측정 |

### 10.2 NOT_RUN (이 문서 작성 중 실행하지 않은 것)

- 문서 링크 검사: NOT_RUN (별도 링크 검사 도구 미실행, 로컬 상대 링크만 수동 확인).
- 비용 계산: 가정값만 사용. 실제 청구 데이터 조회 NOT_RUN.
- 측정 M1~M5: NOT_RUN (설계만).
- 2026-12-21 갱신: Java 빌드·시험(verifyModuleBoundaries, 계약 시험) NOT_RUN. 코드 저장소를 수정하지 않았고 인벤토리는 읽기 전용이다.
- Jira 키(RPL-595~601) 존재 여부: 확인됨(2026-12-22 Main의 Jira 조회. RPL-595 Epic, RPL-596~601 할 일(To Do)). 키 상태 변경은 이 문서 범위 밖이다.

### 10.3 다음 행동

1. Owner: O-A(확정 반영), O-B(대체), O-G, O-J, O-L~O-P 결정 요청 (질문 박스)
2. 계약 §3.2 승인 항목(DEC-170) 중 `[제안]`·`[미결]` 표기 목록을 Owner와 확인한다 (U-1 잔여).
3. drift X1~X9은 각 문서 PR에서 고친다.
4. PR #127, #112는 base 브랜치 병합 후 이 문서 링크를 갱신한다.
5. Epic RPL-595 하위 작업(RPL-596~601)의 남은 범위 착수 전에 각 작업의 승인 범위와 Owner Gate 해당 여부를 확인한다.
6. EPIC `0024b34`의 dev 병합 후 §4.3·§4.10 근거 줄 번호를 dev 기준으로 다시 확인한다.
