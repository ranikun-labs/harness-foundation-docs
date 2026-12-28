---
title: DEV→PROD 전환 설계 — 기존 공개 DEV를 PROD로 삼고 신규 DEV를 격리하는 방안 (RPL-459)
status: proposal
implementation_status: not_implemented
owner: architecture
last_reviewed: 2026-12-28
supersedes: []
superseded_by: []
source_inputs:
  - docs/contracts/backend-service-foundation/product-release-contract.md (§4, §5, §8, §12)
  - docs/adr/ADR-0016-primary-deployment-and-disaster-recovery.md
  - docs/adr/ADR-0018-shared-ai-platform-core-placement.md
  - docs/adr/ADR-0022-aws-v1-mvp-primary-runtime.md
  - docs/adr/ADR-0023-sqs-messaging-and-environment-isolation.md (§7 Dev/Production 격리)
  - docs/adr/ADR-0026-serverless-transition-for-core-products.md
  - platform-infra origin/dev environments/dev/* (Terraform 루트, workflows)
  - platform-services, finance-harness-be, carelog-be origin/dev .github/workflows
  - finance-harness-fe, carelog-fe origin/dev 배포 설정(wrangler)
related_adrs:
  - ADR-0016
  - ADR-0022
  - ADR-0023
  - ADR-0026
related_decisions:
  - DEC-085
  - DEC-179
  - RPL-387
  - RPL-400
---

# DEV→PROD 전환 설계 (발효 전 제안 문서)

> **상태: 발효 전 제안 문서다.** 이 문서는 계약이 아니다. 병합으로 발효하지 않는다(DEC-179).
> 실제 AWS 적용, 환경 생성, Cloudflare 연결 변경, DB 이전, 운영 전환은 **별도 Owner 승인**이 필요하며 이 문서는 그 승인을 대신하지 않는다.
> 이 문서는 PROD 자원을 만들지 않는다. 지금 할 일은 설계와 사실 확인뿐이다.

## 0. 목표와 범위

- 목표: 2027년 3월 출시 때 공개 Beta 환경을 PROD로 삼고, 새 DEV를 따로 구성한다.
  - `dev` 병합 → 신규 DEV 자동 배포
  - `main` → PROD 자동 배포(관리자 승인 뒤)
  - 기존 공개 주소, 사용자 데이터, OAuth 연결은 유지한다.
- 근거 지시: Owner 2026-12-28 지시. 이 문서는 이미 정한 결정을 다시 묻지 않는다.
  - 공통 규칙·상태 이름·제품별 현재 연결·Drift·단계별 승인 표: [product-release-contract.md](./product-release-contract.md) (이하 "배포 계약"). 이 문서는 그 표를 복사하지 않고 링크한다.
  - 배포 계약 §12(a)~(g)가 전환 원칙이다. 이 문서는 그 원칙을 자원 단위로 풀어 쓴다.
- 범위 밖: 실제 AWS 호출, Terraform plan/apply, Cloudflare 설정 변경, DB 데이터 이동, PR 병합, 운영 전환. 이번 작업에서 아무것도 실행하지 않았다(NOT_RUN).
- 출처 표기: "직접 확인"은 origin/dev 파일을 읽은 값이다. "UNKNOWN"은 저장소 밖이거나 AWS 콘솔·비공개 점검으로만 확인되는 값이다. 계정 번호, 이메일, 비밀값, 호스트 전체 이름은 적지 않는다.

## 1. 결론과 추천

**추천: 기존 공개 DEV 환경을 PROD로 지정하고(이름은 당분간 그대로 둔다), 새 DEV는 다른 계정에 격리해 새로 만든다.**

| 항목 | A. 기존 DEV를 PROD로 삼고 새 DEV 만들기 (추천) | B. 새 PROD를 만들어 옮기기 |
|---|---|---|
| 공개 주소 | 그대로. DNS·Worker 주소를 바꾸지 않는다 | 도메인·DNS를 바꿔야 한다. 되돌리기 어렵다 |
| 사용자 데이터 | 이동 없음. 같은 테이블·클러스터를 쓴다 | DB 이전과 검증이 필요하다. 되돌릴 수 없는 지점이 생긴다 |
| OAuth 연결 | 발급자·리다이렉트 그대로. 사용자 재동의 없음 | OAuth 클라이언트 재등록과 사용자 재연결이 필요하다 |
| 새로 만드는 것 | 새 DEV 한 세트(가짜 데이터) | 새 PROD 한 세트 + 데이터 이전 + 새 DEV 한 세트 |
| 상시 비용 | 새 DEV 한 세트만 추가. 금액 UNKNOWN(근거 없음) | 전환 기간에 두 세트를 동시에 돌린다. 금액 UNKNOWN |
| 주요 위험 | 이름에 dev가 남아 역할을 잘못 읽을 위험. 전환 중 dev 병합이 PROD로 나갈 위험 | 데이터 이전 실패, DNS 전환 실패, OAuth 재연결 실패 |
| 되돌리기 | 연결·동결·자원 생성은 되돌릴 수 있다(배포 계약 §12(e)) | DB 이전 뒤에는 되돌리기가 어렵다 |

추천 이유:
1. Owner 지시(주소·데이터·OAuth 유지)를 가장 적은 되돌리기 불가 지점으로 만족한다.
2. 되돌릴 수 없는 지점(DB 이전, DNS, OAuth 재등록)을 아예 만들지 않는다.
3. 숨은 비용: 이름 혼동과 전환 기간의 배포 연결 실수를 가드로 막아야 한다. 이 비용은 §2와 §4에서 다룬다.

버리는 안 B의 조건: 기존 환경의 보호 상태(삭제 방지, 백업 복원, 권한)가 PROD 기준을 못 맞추는 것이 확인되면 B를 다시 검토한다. 현재 이 점검은 UNKNOWN이다(§6).

## 2. 이름 문제: 자원 이름에 dev가 들어 있다

### 2.1 사실 (직접 확인)

| 종류 | 이름 예 (원문 일부) | 확인 위치 |
|---|---|---|
| Lambda 함수 | `dev-platform-identity-lambda`, `ranikun-platform-dev-identity`, `dev-platform-document-hub`, `dev-platform-core-task`, `dev-platform-beta-lambda`, `ranikun-carelog-dev-lambda`, `ranikun-finance-dev-lambda` | environments/dev/*/main.tf |
| 테이블 | 문서 허브 `dev-platform-document-hub`(삭제 보호·PITR·prevent_destroy 코드 있음). 신원 테이블 이름은 Owner 확정 값(저장소에 없음) | environments/dev/document-hub/main.tf, identity-lambda/variables.tf |
| ECS 클러스터·서비스 | 공유 클러스터 `dev-shared`, 서비스 `dev-carelog` 계열 | environments/dev/shared, carelog/main.tf |
| Secrets Manager | `ranikun/dev/identity/*`, `ranikun/dev/finance/db-app-*`, `ranikun/dev/carelog/db-*`, `ranikun/dev/ecs-wake/hmac` | 각 루트 main.tf, tests |
| SSM 파라미터 | `/ranikun/dev/*/db-applied-sha`, `/dev/platform/devai-grant/*`, `ranikun/dev/shared/*` | release/*, platform/* |
| IAM 역할·정책 | `ranikun-finance-dev-infra-apply`, `ranikun-dev-terraform-ci-boundary`, 경계 path `/dev-boundary/` | github-terraform-apply, finance-bootstrap |
| GitHub environment(OIDC 주체) | `dev-plan`, `dev-infra-apply`, `dev-github-settings`, `dev-<서비스>-publish`·`-deploy`, `dev-lambda-<제품>`, `dev-finance-auto-release`, `lambda-pilot` | platform-infra github-terraform-apply/main.tf, 재사용 워크플로 |
| Terraform state | 버킷 `ranikun-dev-tfstate-<계정>`, 키 `dev/<루트>/terraform.tfstate`, 잠금은 S3 lockfile(`use_lockfile`) | environments/dev/*/versions.tf |
| Worker 이름·주소 | `carelog-fe-dev`, `finance-harness-fe-dev`(workers.dev 하위 주소에 dev 포함) | carelog-fe wrangler.jsonc, finance-harness-fe wrangler.toml |
| 경보 주제 | `dev-devai-alerts`, 경보 이름 `dev-devai-*` | devai-alarms, document-hub/alarms.tf |
| 배포 워크플로 | `dev-release.yml`, `dev-ecs-release.yml`, `dev-lambda-release.yml` | 각 저장소 .github/workflows |

### 2.2 이름을 바꾸면 생기는 일

| 분류 | 자원 | 이름을 바꾸면 | 판단 |
|---|---|---|---|
| 재생성 필요 | Lambda 함수, 별칭·URL 연결, API 통합·권한 | 함수 이름은 바꿀 수 없다. 새 함수가 되고 API 연결을 다시 건다 | 유지 |
| 재생성 필요 | 문서 허브 DynamoDB 테이블 | 새 테이블이 된다. 데이터 이동이 필요하다 | 유지(데이터 이동 금지) |
| 재생성 필요 | ECS 서비스·클러스터 | 서비스 재생성과 롤아웃이 필요하다 | 유지 |
| 재생성 필요 | Secrets Manager 비밀 이름 | 이름 변경 불가. 새 비밀이 되고 값을 옮겨야 한다 | 유지 |
| 재생성 필요 | SSM 파라미터 이름 | 새 이름에 값을 쓰고 옛 이름을 지워야 한다. 배포 게이트가 읽는 경로라 위험하다 | 유지 |
| 재생성 필요 | IAM 역할·정책 | 역할 재생성과 신뢰 정책 변경이 같이 필요하다 | 유지 |
| 재생성 필요 | GitHub environment 이름 | OIDC 주체(`repo:...:environment:<이름>`)가 바뀐다. IAM 신뢰 정책을 같은 순간에 고쳐야 한다 | 유지 |
| 재생성 필요 | Worker 이름 | 주소(workers.dev)가 바뀐다. 공개 주소가 바뀐다 | 유지 |
| 재생성 필요 | 커스텀 도메인·Cloudflare CNAME | DNS 변경이며 되돌리기 어렵다(배포 계약 §12(e)) | 유지 |
| 이름 유지 가능 | 태그 `Environment=dev`, 변수 이름, 설명 문구, 워크플로 표시 이름, 문서 | 재생성 없이 바꿀 수 있다 | 바꾼다(단, 태그 변경은 §2.3 절차를 따른다) |

결론: **자원 이름은 바꾸지 않는다.** DEV/PROD 구분은 태그, 변수, 연결(environment)로 한다. 배포 계약 §12(a)·(c)의 결정과 같다.

### 2.3 "이름은 dev지만 역할은 PROD"의 사고 위험과 막는 방법

위험 장면:
- 운영자가 `dev` 이름의 Secret이나 Lambda를 PROD 것이 아니라고 보고 지우거나 바꾼다.
- 새 DEV 작업자가 `dev-` 이름을 보고 PROD 자원을 DEV 것으로 착각해 시험 쓰기를 한다.
- 워크플로에서 `dev-` 접두어 규칙으로 environment를 고르는 코드가 PROD에 엉뚱하게 붙는다. 재사용 워크플로(`dev-ecs-release.yml`, `dev-lambda-release.yml`)가 `dev-${{ inputs.service }}-…`로 environment 이름을 만든다(직접 확인). 이 규칙은 전환 때 깨진다.

막는 방법(추천 순서, 모두 "구조 → 린트 → 테스트 → 훅" 사다리 순):

| 순서 | 장치 | 무엇을 막나 | 상태 |
|---|---|---|---|
| 1 | 연결 분리: 배포 대상은 환경 변수·비밀·SSM 경로를 environment 단위로 둔다(배포 계약 §12 연결 정의) | 같은 이름의 값이 dev와 main에 섞이지 않는다 | 계약에 있음, 구현 안 됨 |
| 2 | 역할 태그와 변수: 각 루트에 `deploy_target = "prod" \| "dev"` 변수를 두고 태그 `Role`로 붙인다. 이름이 아니라 이 값으로 판단한다 | 이름 규칙에 의존하지 않는다 | 제안 |
| 3 | 계정 ID 가드: environment 변수에 기대 계정 ID를 두고, plan 단계에서 실제 호출 계정과 같은지 확인한다. 계정 ID는 저장소에 적지 않는다 | 다른 계정 자원을 잘못 건드리는 것 | 제안 |
| 4 | 워크플로 가드: `main`에서 쓰는 environment는 `deploy_target=prod`일 때만 허용한다. `dev-` 접두어로 environment를 고르는 코드는 전환 전에 명시 매핑으로 바꾼다 | 브랜치와 environment 잘못 연결 | 제안(platform-infra 변경 필요) |
| 5 | 테스트: "신규 DEV 루트에 PROD 주소·PROD 비밀 ARN 문자열이 없다"는 정적 검사(tftest 또는 CI). 기존 `tests/*.tftest.hcl` 방식과 같다 | 새 DEV의 PROD 참조 | 제안 |
| 6 | 운영 규칙: 이름에 dev가 들어간 자원을 "DEV"로 판단하는 문서 금지. 판단 기준은 `deploy_target`과 연결이다 | 사람의 착각 | 이 문서 |

숨은 비용: 2~5번은 여러 저장소(platform-infra, platform-services, carelog-be, finance-harness-be, FE 2개)의 워크플로와 Terraform을 함께 고친다. 변경 범위가 커서 전환 전 PR 묶음과 검수가 필요하다.

## 3. 새 DEV 격리

### 3.1 계정 분리 또는 같은 계정 안 분리

| 항목 | 같은 계정 안 분리 | 계정 분리 (추천, 배포 계약 D-2 추천 유지) |
|---|---|---|
| IAM | 같은 계정 역할·정책 경계로 나눈다. 실수로 넘어갈 여지가 남는다 | 계정 경계로 막힌다. 교차 접근은 기본 거부 |
| 계정 공유 자원 | 상태 버킷(`ranikun-dev-tfstate-<계정>`), OIDC 공급자, SES 신원, 예산, 계정 한도, `dev-boundary` 정책을 공유한다 | 각 계정이 따로 갖는다. 새 DEV는 새 상태 버킷과 새 OIDC 설정이 필요하다 |
| 데이터 | 같은 계정 DB 클러스터 이름 충돌 위험 | 충돌 없음 |
| 비용 | 낮다 | 기반 비용(상태 버킷·기본 설정) 추가. 금액 UNKNOWN |
| 운영 복잡도 | 낮다 | 부트스트랩 한 번 필요. 두 계정 점검이 늘어난다 |
| 추천 이유 | — | 공유 자원 목록이 길다. ADR-0023 §7은 "같은 계정도 격리 의무를 면제하지 않는다"고 적는다. 같은 계정은 실수 한 번의 반경이 넓다 |

추천: **계정 분리**(배포 계약 D-2 추천 유지). 버리는 것: 초기 부트스트랩 시간과 기반 비용. 계정 생성과 OIDC 공급자 설정은 AWS 변경이므로 Owner 별도 승인이다.

### 3.2 분리 방법 (자원별)

| 자원 | 신규 DEV에서 할 것 | 확인 방법 |
|---|---|---|
| IAM | 신규 계정에 역할 새로 만든다. 기존 계정 역할의 신뢰 정책에 신규 DEV 주체를 넣지 않는다 | 신뢰 정책 JSON에 PROD 계정 주체가 없음을 정적 검사 |
| DB | 신규 DB(클러스터·테이블)를 새로 만든다. 가짜 데이터만 넣는다. 기존 테이블 이름과 ARN을 신규 설정에 넣지 않는다 | DEV 설정 파일에 PROD 테이블 ARN 문자열 없음 |
| Secrets Manager·SSM | 같은 이름 경로를 신규 계정에 새 값으로 만든다. 기존 값을 복사하지 않는다 | 신규 값의 생성 기록에 기존 계정 원본이 없음. 값 자체는 어디에도 기록하지 않는다 |
| OAuth 클라이언트 | 신규 클라이언트와 신규 발급자 또는 신규 리다이렉트 허용 목록. PROD 리다이렉트 주소 미포함 | 시험 계정으로 신규 DEV 로그인 흐름이 PROD 주소로 튀지 않음 |
| 메일(SES) | 신규 신원(샌드박스). 발신 주소를 PROD와 다르게 한다. 실사용자 수신 금지 | 발신 주소 변수 값이 PROD와 다름 |
| 도메인 | 신규 DEV는 신규 주소(또는 workers.dev 하위). PROD 호스트를 가리키는 CNAME을 만들지 않는다 | DNS 레코드 목록에 신규 DEV가 PROD 대상을 가리키지 않음 |
| Terraform state | 신규 계정 상태 버킷과 새 키. 기존 상태 파일은 PROD 소유로 두고 이동하지 않는다 | 신규 루트 백엔드 설정이 신규 계정 버킷만 가리킴 |
| DynamoDB | 신규 계정 테이블. 기존 테이블 이름을 쓰지 않는다 | 신규 설정에 기존 테이블 이름 없음 |
| 프런트 빌드 | 빌드 시 API·OAuth 주소를 변수로 받는다(배포 계약 N4). 신규 DEV 빌드는 신규 주소만 쓴다 | 빌드 산출물에 PROD 주소 문자열 없음(검사 장치는 배포 계약 N4·N6) |

### 3.3 신규 DEV가 PROD 데이터에 닿지 못함을 확인하는 방법

확인은 **전환 전에 한 번, 전환 뒤에 한 번** 한다. 데이터 행 수나 체크섬이 아니라 접근 경로를 본다.

1. 정적: 신규 DEV 루트와 워크플로에 PROD 자원 ARN·주소·OAuth 발급자 문자열이 없다(§2.3의 5번).
2. 권한: 신규 DEV 배포 역할로 PROD 자원 호출이 거부된다는 권한 시뮬레이션. 실제 호출 금지(읽기 시뮬레이션만). 실행 시점은 Owner 승인 뒤다. 지금은 NOT_RUN.
3. 네트워크: 신규 DEV의 DB 연결 대상이 신규 계정 호스트다. 전환 뒤 연결 문자열 검사.
4. 연결: GitHub environment 목록에서 `main`이 신규 DEV environment에 연결되지 않았다. `dev`가 PROD environment에 연결되지 않았다(§4의 불변 조건).
5. 시험 계정: 읽기 중심 시험만. 쓰기 시험 금지(배포 계약 §12(f)).

## 4. 브랜치와 배포 연결 전환 순서

### 4.1 불변 조건

- 한 environment에는 어느 순간에도 한 브랜치만 연결된다. 두 브랜치가 같은 environment에 붙는 순간이 없다(배포 계약 §12(d)).
- 전환 중 dev 병합이 PROD로 나가지 않는다. 그래서 **먼저 막고, 그다음 연결을 바꾼다.** 순서가 틀리면 `dev` 병합이 PROD에 배포된다.

### 4.2 틈을 막는 순서

1. 배포 동결: 대상 워크플로를 비활성화하고 대기·실행 중인 배포가 0건인지 확인한다.
2. 기존 environment의 배포 브랜치 정책을 `main`만 허용하도록 바꾼다(GitHub environment deployment branch 정책). `dev` ref는 이 시점에 막힌다.
3. IAM 신뢰 정책에서 `dev` 관련 주체를 기존 환경에서 뺀다(운영 세션 한 곳만 바꾼다, DEC-085).
4. 기존 환경의 Workers Builds·Git 연결에서 `dev` 트리거를 끊는다(FE).
5. 이후에 연결을 바꾼다: 신규 DEV에 `dev`를 붙이고, `main`은 기존 환경에 승인 조건과 함께 붙인다.

순서가 중요한 이유: 2~4번 없이 5번을 먼저 하면 `dev` 병합이 한동안 PROD 대상에 배포될 수 있다. 배포 계약 §12(d)의 0~6 순서에 이 막는 단계(2·3·4)를 앞에 둔 것이 이 문서의 추가다.

### 4.3 백엔드(BE)

| 저장소 | 현재 연결(직접 확인) | 전환 시 할 일 | 주의 |
|---|---|---|---|
| platform-services | dev push → `dev-ecs-release.yml`. 재사용 고정 커밋 `ee4c93c2`는 dev·main 이력에 없다(직접 확인, 조상 아님) | 고정 커밋을 이력 커밋으로 옮긴다(배포 계약 D1, 가장 먼저). 그다음 연결 전환 | 고정 커밋이 지워지면 배포가 멈춘다 |
| carelog-be | dev push → `dev-release.yml`. `migrate-run`이 DB 마이그레이션을 먼저 실행한다(직접 확인) | 동결 뒤 `main` 생성(D-6, 배포 연결 없이 `fd04f77`에서 시작). `migrate-run`의 자동 적용 경계를 PROD 기준(D-3, D-8)으로 정하기 전에는 PROD environment에 자동 마이그레이션을 붙이지 않는다 | DB 자동 적용이 PROD에 닿는 것이 가장 큰 위험 |
| finance-harness-be | dev push → `dev-release.yml` → `auto-release-gate`(environment `dev-finance-auto-release`). 활성화 변수 3개를 요구하고 현재 막힘(배포 계약 §4) | 막힘 상태를 먼저 "막힘: 활성화 안 됨"으로 표시(D-5). 전환은 활성화와 분리 | 막힘을 성공으로 보이면 안 된다(배포 계약 D2) |
| carelog Lambda·finance Lambda·document-hub | 배포 주체는 `dev-lambda-release.yml` 허용 목록(직접 확인). 별칭 `live`로 전환 | 신규 DEV는 별칭과 버전 규칙을 새로 쓴다. PROD는 기존 별칭 승격만 | 되돌리기는 별칭 재지정(DB는 되돌리지 않음) |
| 공개 Lambda(로그인·OAuth·MCP) | 사람이 올린다(배포 계약 §4). 자동 배포 없음 | 자동 배포 전까지 PROD 전환에서 제외하고, 기존 파일 상태를 기록한다 | 재현 불가 배포 경로(D6) 해소 전 자동화하지 않는다 |

### 4.4 프런트(FE, Cloudflare Workers Builds)

| 저장소 | 현재 연결(직접 확인/Main 확인) | 전환 시 할 일 | 주의 |
|---|---|---|---|
| carelog-fe | Worker 이름 `carelog-fe-dev`, 빌드 `dev` 연결. 기본 브랜치 `main` 있음(배포 계약 §4). PROD Worker 없음 | 1) `dev` 트리거를 기존 Worker에서 끊는다 2) 신규 DEV Worker(새 이름)를 만들어 `dev`에 연결한다 3) 기존 Worker를 `main`(Production branch)에 승인 조건과 함께 붙인다 | Worker 이름을 바꾸지 않는다. 새 DEV는 새 Worker로 만든다 |
| finance-harness-fe | Worker `finance-harness-fe-dev`, 빌드 `dev`(Main 확인). 기본 브랜치는 `master`뿐(배포 계약 §13, D-7) | D-7 결정 뒤 `main`을 만든다. Production branch 설정 확인 뒤에만 `main` 연결 | master를 대상으로 한 열린 PR 0개(직접 확인). 기본 브랜치 변경은 운영 세션 별도 승인 |
| oh-my-ai-fe(Dev AI 화면) | `main` 병합 = Workers Builds가 버전 등록만. 승격은 사람이 Version 지정 | PROD 자동 배포가 아니라 "승인된 버전 승격" 방식을 유지하는 방안을 Owner와 정한다(배포 계약 10.5) | 이 저장소는 이번 이력 조사 범위 밖이라 세부 확인은 NOT_RUN |

FE 공통 주의: 새 DEV Worker는 새 주소다. 공개 주소는 기존 Worker가 유지한다. 두 Worker의 API 주소 변수는 신규 DEV가 신규 BE만 가리키도록 빌드 변수로 나눈다(배포 계약 N4).

## 5. 단계별 전환표

범례: 되돌림 = 되돌릴 수 있음(R), 되돌릴 수 없는 지점(X). 실행 주체: 운영 세션(OPS, IAM·GitHub 설정 한 곳), 저장소 담당(REPO), Owner(승인).

| 단계 | 할 일 | 멈출 조건 | 실행 주체 | 승인 | 되돌림 |
|---|---|---|---|---|---|
| 0. 준비 | 이 문서 승인, 배포 계약 D1 고정 커밋 이력화, 빌드 주소 변수화(N4), 검사 장치 설계 | D1 PR 검수 실패, 빌드 검사 미구현 | REPO | 검수·Owner 확인 경로 | R |
| 0a. 기존 환경 보호 점검 | 삭제 방지, 백업 복원 시험, 경보, 운영자 권한, 비밀 교체, 한도 확인(비공개 점검) | 보호 중 하나라도 미충족 → 전환 보류 | Owner·OPS | Owner | R |
| 1. 신규 DEV 설계 확정 | 계정 분리, 자원 목록, 이름 규칙(§2.3), environment 이름 | 추천과 다른 선택 시 재검토 | Owner | Owner | R |
| 2. 신규 DEV 생성 | 신규 계정 부트스트랩, 신규 상태 버킷, 신규 OIDC, 가짜 데이터 | PROD 참조 검사 실패 | OPS | Owner 별도(AWS 생성) | R(데이터 없을 때) |
| 3. 신규 OAuth·메일 준비 | 신규 클라이언트, 신규 SES 신원 | 리다이렉트에 PROD 주소 포함 | OPS | Owner 별도 | R |
| 4. 배포 동결 | §4.2의 1~4번 | 실행 중 배포 존재 | OPS·REPO | Owner 별도 | R |
| 5. 연결 해제 | 기존 환경에서 `dev` 연결 끊기 | 연결 해제 후 `dev` 배포 시도가 막히지 않음 | OPS | Owner 별도 | R |
| 6. 신규 DEV에 dev 연결 | `dev` → 신규 DEV environment | 신규 DEV 시험 실패 | OPS·REPO | Owner 별도 | R |
| 7. main 맞춤 | 기존 환경 실행 커밋과 `main` 내용 대조, 필요 시 되돌리기 PR | 실행 커밋 확인 불가(배포 계약 D4·N9) | REPO | PR 검수 + Owner | R(PR) |
| 8. main 연결 | 기존 환경에 `main` + 승인 조건 | 승인 조건 미설정 | OPS | Owner 별도 | R |
| 9. 전환 뒤 시험 | 배포 계약 §12(f) 시험 전부 | 하나라도 실패 → 8단계 해제 | OPS | Owner 확인 | R |
| (X) DB 이전·데이터 변경 | 본 설계에서는 하지 않는다 | 백업 복원 시험 없음 | — | Owner 별도(DB Gate) | **X** |
| (X) 도메인·DNS 변경 | 공개 주소를 바꾸는 경우만 | — | — | Owner 별도 | **X** |
| (X) OAuth 클라이언트 등록 변경 | 사용자 재연결이 필요해진다 | — | — | Owner 별도 | **X** |
| (X) Terraform state 이동 | 기존 상태를 신규 계정으로 옮기는 경우 | 이동 실패 | OPS | Owner 별도 | **X** |
| (X) 사용자 데이터 삭제 | 신규 DEV 정리는 가짜 데이터만 | 실사용 데이터 혼입 | — | Owner 별도 | **X** |

되돌리기 역순 예: 6 해제 → 5 재연결 → 4 동결 해제(배포 계약 §12(d)).

## 6. PROD로 쓰기 전에 갖출 것

사실과 미확인을 구분한다. 배포 계약 §5.2 N1~N10과 겹치는 항목은 번호만 적는다.

| 항목 | 현재 상태 | 근거·비고 |
|---|---|---|
| 백업 복원 시험 | UNKNOWN(비공개 점검). 복원 런북 파일은 있음 | platform-services `docs/runbooks/account-status-pitr-restore.md`(직접 확인). 실제 복원 시험 기록은 없음 |
| 경보 | 경보 루트 있음. 발송은 주제 스위치가 켜져야 함(기본 꺼짐) | environments/dev/devai-alarms. 예산 한도 값은 저장소에 없음(UNKNOWN) |
| 삭제 보호 | 문서 허브 테이블만 삭제 보호·PITR·prevent_destroy가 코드에 있음(직접 확인). 나머지 DB 보호는 UNKNOWN | environments/dev/document-hub/main.tf |
| 관리자 우회와 대상 브랜치 제한 | 보호 규칙 루트 있음(protect-main·protect-dev 등). 우회 설정은 UNKNOWN | platform-infra github-repo-settings. CI 관리자 역할에서 dev-plan 주체 제거 스위치 있음(기본 꺼짐) |
| DB 자동 마이그레이션 경계 | carelog는 dev push마다 `migrate-run`이 자동 실행(직접 확인). PROD 기준 미정 | D-3, D-8(배포 계약 §8). RPL-387 "애매하면 PROD" 기준을 적용해야 함 |
| 유휴 시 꺼지는 서버 | 유휴 깨우기 루트 있음. dev-pinned 파일이 깨우기를 켜 둠 | environments/dev/ecs-wake/dev-pinned.tfvars(직접 확인). PROD에서 켤지 비용·지연으로 Owner 결정 |
| 로그·감사 | 감사 로그 루트 있음. 보존 기간 UNKNOWN | environments/dev/operator-audit(직접 확인) |
| 비밀 교체 | UNKNOWN. 교체 주기·절차 문서 미확인 | 비밀 이름 목록은 §2.1 |
| 부하 측정 | NOT_RUN(이번 작업에서 측정하지 않음) | 측정 기준 없음 |
| 배포 후 브라우저 확인 | 없음(배포 계약 N8) | pr-verify에 없음(직접 확인 기록) |
| 배포 SHA 기록 | 일부만(BE는 있음, FE·공개 Lambda 없음) | 배포 계약 R6, D4, D6 |
| 되돌리기 대상 기록 | FE 일부 UNKNOWN(배포 계약 D5) | 배포 계약 §7 |

## 7. 지금 할 것, 출시 직전에 할 것, Owner 결정

### 7.1 지금 할 수 있는 것 (승인 없이 가능한 설계·저장소 작업)

- 이 문서 검수와 병합(발효 아님).
- 배포 계약 D1: 고정 커밋을 dev·main 이력으로 옮기는 PR(platform-services, finance-harness-be).
- 빌드 주소 변수화(N4)와 PROD 주소 금지 검사 설계.
- 워크플로 명시 매핑(§2.3의 4번) 설계 PR. 실행은 하지 않는다.
- 자원 목록의 UNKNOWN 항목 점검 계획 작성(비공개 위치).

### 7.2 출시 직전에 할 것 (별도 승인 뒤)

- 신규 DEV 생성(AWS 적용), 신규 OAuth, 신규 SES 신원.
- 배포 동결과 연결 전환(§4.2).
- 전환 뒤 시험(배포 계약 §12(f)).
- main 승인 조건 연결과 첫 PROD 배포 기록.

### 7.3 Owner 결정 목록 (각각 추천 한 줄)

| 번호 | 결정할 것 | 추천 |
|---|---|---|
| O-1 | 기존 공개 DEV를 PROD로 삼고 신규 DEV를 격리 생성(안 A) | 안 A. 이유: 주소·데이터·OAuth 유지, 되돌릴 수 없는 지점 최소 |
| O-2 | 신규 DEV의 계정 분리 | 계정 분리(배포 계약 D-2 추천 유지) |
| O-3 | 새 DEV 배포 environment 이름 | 기존 environment 이름은 유지하고, 신규 DEV에는 새 이름을 쓴다(IAM 주체 변경 최소화). 이름은 출시 전 Owner가 확정 |
| O-4 | DB 자동 마이그레이션을 PROD에서 허용할지 | 허용하지 않는다. PROD는 승인된 마이그레이션만. 현재 carelog 자동 적용은 D-8 한시 예외로 유지 |
| O-5 | 유휴 시 꺼지는 서버를 PROD에서 쓸지 | 비용과 첫 응답 지연을 측정한 뒤 정한다. 측정 전에는 켜 둔다(가용성 우선) |
| O-6 | 전환 시점 | 2027-03 출시 직전 한 번. 출시 전 전환 리허설은 신규 DEV 기준으로 한다 |
| O-7 | 기존 환경 보호 점검 결과를 누가 확인하나 | Owner. 점검 결과는 비공개 위치에 기록하고 이 문서에는 상태만 적는다 |
| O-8 | FE 자동 배포 방식(승격 버전 지정 유지 vs 자동) | 승격 버전 지정을 유지하고 배포 계약 10.5 방식을 따른다 |

## 8. 사실 근거 파일 (origin/dev 기준, 이 문서 작성 시점)

- platform-infra: `environments/dev/` 루트 목록 전체(직접 확인). 백엔드 키 `dev/<루트>/terraform.tfstate`, 잠금 `use_lockfile`(`environments/dev/platform/versions.tf`). OIDC 주체 목록(`environments/dev/github-terraform-apply/main.tf`). 재사용 워크플로 `.github/workflows/dev-ecs-release.yml`, `dev-lambda-release.yml`(`workflow_call`만). 검사 명령 실행 안 함.
- platform-services: `.github/workflows/dev-ecs-release.yml`(dev push). 복원 런북 `docs/runbooks/account-status-pitr-restore.md`.
- finance-harness-be: `.github/workflows/dev-release.yml`(dev push, `auto-release-gate`, 재사용 고정 커밋).
- carelog-be: `.github/workflows/dev-release.yml`(dev push, `migrate-run`, 재사용 고정 커밋).
- carelog-fe: `wrangler.jsonc`(Worker 이름 `carelog-fe-dev`, 공개 주소는 workers.dev 하위).
- finance-harness-fe: `wrangler.toml`(Worker 이름 `finance-harness-fe-dev`), `.github/workflows/dev-release.yml` 없음.
- oh-my-ai: `.github/workflows/remote-harness-lambda-deploy.yml` 있음(상세 확인 NOT_RUN).
- 계약 문서: `product-release-contract.md` §4, §5, §8, §12.

## 9. UNKNOWN 목록

- AWS 실제 상태 전부(환경 존재, 보호 설정, 비용, 버전, 별칭 연결). 직접 확인 불가.
- Cloudflare 실제 설정(Production branch, Preview Builds, 공개 Worker 버전).
- GitHub environment 이름 변경 가능 여부와 기존 비밀·변수 이동 방식.
- 기존 환경의 실사용 여부와 실사용 데이터 범위(D-8과 같은 판단 기준으로 PROD 취급).
- carelog, finance의 DB 삭제 보호와 PITR 설정(코드에는 문서 허브만 확인).
- 비밀 교체 주기, 예산 한도 금액.
- oh-my-ai-fe 저장소 세부(이번 조사 범위 밖).

## 10. 검사 결과

Writer 자체 점검(독립 검수 아님). 결과는 커밋 전후 확인 기록으로 보고서에 적는다.
