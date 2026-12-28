---
title: DEV→PROD 전환 설계 — 기존 공개 DEV를 PROD로 삼고 신규 DEV를 격리하는 방안 (RPL-459)
status: proposal
implementation_status: not_implemented
owner: architecture
last_reviewed: 2026-12-28
supersedes: []
superseded_by: []
source_inputs:
  - docs/contracts/backend-service-foundation/product-release-contract.md (§4, §5, §8, §10, §12)
  - docs/adr/ADR-0016-primary-deployment-and-disaster-recovery.md
  - docs/adr/ADR-0022-aws-v1-mvp-primary-runtime.md
  - docs/adr/ADR-0023-sqs-messaging-and-environment-isolation.md (§7 Dev/Production 격리)
  - docs/adr/ADR-0026-serverless-transition-for-core-products.md
  - platform-infra origin/dev environments/dev/* 와 .github/workflows (plan·apply·재사용 배포)
  - platform-services, finance-harness-be, carelog-be origin/dev .github/workflows
  - carelog-fe, finance-harness-fe origin/dev 배포 설정(wrangler, package.json, scripts)
  - oh-my-ai origin/dev .github/workflows/remote-harness-lambda-deploy.yml, server/deploy/
  - oh-my-ai-fe origin/dev .github/workflows (gh api 읽기)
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

> **상태: 발효 전 제안 문서다.** 계약이 아니다. 병합으로 발효하지 않는다(DEC-179).
> 실제 AWS 적용, 환경 생성, Cloudflare 연결 변경, DB 이전, 운영 전환은 **별도 Owner 승인**이 필요하다. 이 문서는 그 승인을 대신하지 않는다.
> 이 문서는 PROD 자원을 만들지 않는다. 지금 할 일은 설계와 사실 확인뿐이다.

## 0. 목표와 범위

- 목표: 2027년 3월 출시 때 공개 Beta 환경을 PROD로 삼고, 새 DEV를 따로 구성한다.
  - `dev` 병합 → 신규 DEV 자동 배포
  - `main` 병합 → 관리자 승인 → PROD 자동 배포와 확인
  - 기존 공개 주소, 사용자 데이터, OAuth 연결을 유지한다.
- 근거 지시: Owner 2026-12-28 지시. 이미 정한 결정(배포 계약 D-1, D-2, D-3, RPL-387)은 다시 묻지 않고 링크한다.
- 공통 규칙, 상태 이름, 제품별 현재 연결, Drift 표는 [product-release-contract.md](./product-release-contract.md)(이하 "배포 계약")가 기준이다. 이 문서는 복사하지 않는다.
- 범위 밖: 실제 AWS 호출, Terraform plan/apply, Cloudflare 설정 변경, DB 데이터 이동, PR 병합, 운영 전환. 이번 작업에서 아무것도 실행하지 않았다(NOT_RUN).
- 출처 표기: "직접 확인"은 origin/dev 파일 또는 GitHub 읽기 API로 본 값이다. "UNKNOWN"은 저장소 밖(AWS 콘솔, Cloudflare, 비공개 점검)에서만 확인되는 값이다.
- 공개 저장소 원칙: 계정 번호, 이메일, 비밀값, 호스트 전체 이름, 항목별 보호 미비 상세는 적지 않는다. 보호 상태는 "비공개 점검 필요"로만 적는다.

## 1. 결론과 추천

**추천: 기존 공개 DEV 환경을 PROD로 지정하고(이름은 당분간 그대로 둔다), 새 DEV는 다른 계정에 격리해 새로 만든다. 실사용 Dev AI 로그인·OAuth·MCP는 전환 완료의 선행 조건이다.**

| 항목 | A. 기존 DEV를 PROD로 삼고 새 DEV 만들기 (추천) | B. 새 PROD를 만들어 옮기기 |
|---|---|---|
| 공개 주소 | 그대로. DNS·Worker 주소를 바꾸지 않는다 | 도메인·DNS를 바꿔야 한다. 되돌리기 어렵다 |
| 사용자 데이터 | 이동 없음. 같은 테이블·클러스터를 쓴다 | DB 이전과 검증이 필요하다. 되돌릴 수 없는 지점이 생긴다 |
| OAuth 연결 | 발급자·리다이렉트 그대로. 사용자 재동의 없음 | OAuth 클라이언트 재등록과 사용자 재연결이 필요하다 |
| 새로 만드는 것 | 새 DEV 한 세트(가짜 데이터) | 새 PROD 한 세트 + 데이터 이전 + 새 DEV 한 세트 |
| 상시 비용 | 새 DEV 한 세트만 추가. 금액 UNKNOWN(근거 없음) | 전환 기간에 두 세트를 동시에 돌린다. 금액 UNKNOWN |
| 주요 위험 | 이름에 dev가 남아 역할을 잘못 읽을 위험. 전환 중 dev 병합이 PROD로 나갈 위험. 배포 도구가 아직 dev 전제 | 데이터 이전 실패, DNS 전환 실패, OAuth 재연결 실패 |
| 되돌리기 | 연결·동결·자원 생성은 되돌릴 수 있다(배포 계약 §12(e)) | DB 이전 뒤에는 되돌리기가 어렵다 |

추천 이유:
1. Owner 지시(주소·데이터·OAuth 유지)를 되돌릴 수 없는 지점을 가장 적게 만들며 만족한다.
2. 숨은 비용: 이름 혼동, 전환 기간의 배포 연결 실수, Dev AI 배포 도구의 dev 전제. 이 비용은 §2, §4, §5의 가드와 선행 조건으로 막는다.

버리는 안 B의 조건: 기존 환경의 보호 상태가 PROD 기준을 못 맞추는 것이 비공개 점검으로 확인되면 B를 다시 검토한다. 현재 이 점검은 UNKNOWN이다(§6).

## 2. 이름 문제: 자원 이름에 dev가 들어 있다

### 2.1 사실 (직접 확인)

| 종류 | 이름 예 | 확인 위치 |
|---|---|---|
| Lambda 함수(`function_name`) | 신원 `ranikun-platform-dev-identity`, 문서 허브 `dev-platform-document-hub`, 깨우기 `ranikun-platform-dev-ecs-wake` | environments/dev/identity-lambda, document-hub, ecs-wake (`local.name`) |
| Lambda 함수(이름 요구만) | `ranikun-carelog-dev-lambda`, `ranikun-finance-dev-lambda`, `dev-platform-oauth`, `dev-platform-mcp-resource`(API 도메인 루트가 요구하는 ARN 이름) | environments/dev/carelog-lambda, finance-lambda, platform |
| IAM 권한 경계 정책·천장(함수 아님) | 천장 정책 `dev-platform-lambda`, 경계 path `/dev-boundary/` 아래 `ranikun-finance-dev-api-execution`, `ranikun-finance-dev-api-task` | environments/dev/finance-bootstrap, platform, release-boundaries |
| 테이블 | 문서 허브 `dev-platform-document-hub`, 상태·OAuth·스냅샷 테이블 `dev-*` 계열. 신원 테이블 이름은 Owner 확정 값(저장소에 없음) | environments/dev/document-hub, platform/dynamodb-platform.tf, identity-lambda/variables.tf |
| ECS 클러스터·서비스 | 공유 클러스터 `dev-shared`, 서비스 `dev-carelog` 계열 | environments/dev/shared, carelog/main.tf |
| Secrets Manager | `ranikun/dev/identity/*`, `ranikun/dev/finance/db-app-*`, `ranikun/dev/carelog/db-*`, `ranikun/dev/ecs-wake/hmac` | 각 루트 main.tf, tests |
| SSM 파라미터 | `/ranikun/dev/*/db-applied-sha`, `/dev/platform/devai-grant/*`, `ranikun/dev/shared/*` | release/*, platform/* |
| IAM 역할 | `ranikun-finance-dev-infra-apply`, `ranikun-dev-terraform-ci-boundary` | github-terraform-apply |
| GitHub environment(OIDC 주체) | `dev-plan`, `dev-infra-apply`, `dev-github-settings`, `dev-<서비스>-publish`·`-deploy`, `dev-lambda-<제품>`, `dev-finance-auto-release`, `lambda-pilot` | platform-infra github-terraform-apply/main.tf, 재사용 워크플로 |
| Terraform state | 버킷 이름에 계정 식별자가 붙은 `dev` 버킷 1개, 키 `dev/<루트>/terraform.tfstate`, 잠금은 S3 lockfile | environments/dev/*/versions.tf, dev-terraform-apply.yml |
| Worker 이름·주소 | `carelog-fe-dev`, `finance-harness-fe-dev`(workers.dev 하위 주소에 dev 포함) | carelog-fe wrangler.jsonc, finance-harness-fe wrangler.toml |
| 경보 주제 | `dev-devai-alerts`, 경보 이름 `dev-devai-*`, 감사 추적 `dev-devai-operator-access`·`dev-devai-permission-changes` | devai-alarms, operator-audit/main.tf |
| 배포 워크플로 | `dev-release.yml`, `dev-ecs-release.yml`, `dev-lambda-release.yml`, `dev-platform-plan.yml`, `dev-shared-plan.yml`, `dev-terraform-apply.yml` | 각 저장소 .github/workflows |

### 2.2 이름을 바꾸면 생기는 일

| 분류 | 자원 | 이름을 바꾸면 | 판단 |
|---|---|---|---|
| 재생성 필요 | Lambda 함수, 별칭·URL 연결, API 통합·권한 | 함수 이름은 바꿀 수 없다. 새 함수가 되고 API 연결을 다시 건다 | 유지 |
| 재생성 필요 | DynamoDB 테이블 | 새 테이블이 된다. 데이터 이동이 필요하다 | 유지(데이터 이동 금지) |
| 재생성 필요 | ECS 서비스·클러스터 | 서비스 재생성과 롤아웃이 필요하다 | 유지 |
| 재생성 필요 | Secrets Manager 비밀 이름 | 이름 변경 불가. 새 비밀이 되고 값을 옮겨야 한다 | 유지 |
| 재생성 필요 | SSM 파라미터 이름 | 새 이름에 값을 쓰고 옛 이름을 지워야 한다. 배포 게이트가 읽는 경로라 위험하다 | 유지 |
| 재생성 필요 | IAM 역할·정책·경계 | 재생성과 신뢰 정책 변경이 같이 필요하다 | 유지 |
| 재생성 필요 | GitHub environment 이름 | OIDC 주체(`repo:...:environment:<이름>`)가 바뀐다. IAM 신뢰 정책을 같은 순간에 고쳐야 한다 | 유지 |
| 재생성 필요 | Worker 이름 | 주소(workers.dev)가 바뀐다. 공개 주소가 바뀐다 | 유지 |
| 재생성 필요 | 커스텀 도메인·Cloudflare CNAME | DNS 변경이며 되돌리기 어렵다(배포 계약 §12(e)) | 유지 |
| 이름 유지 가능 | 태그 `Environment=dev`, 변수 이름, 설명 문구, 워크플로 표시 이름, 문서 | 재생성 없이 바꿀 수 있다 | 바꾼다(태그 변경은 §2.3 절차) |

결론: **자원 이름은 바꾸지 않는다.** DEV/PROD 구분은 태그, 변수, 연결(environment)로 한다. 배포 계약 §12(a)·(c)의 결정과 같다.

### 2.3 "이름은 dev지만 역할은 PROD"의 사고 위험과 막는 방법

위험 장면:
- 운영자가 `dev` 이름의 Secret이나 Lambda를 PROD 것이 아니라고 보고 지우거나 바꾼다.
- 새 DEV 작업자가 `dev-` 이름을 보고 PROD 자원을 DEV 것으로 착각해 시험 쓰기를 한다.
- 재사용 워크플로가 `dev-${{ inputs.service }}-…`로 environment 이름을 만든다(직접 확인). 전환 때 이 규칙이 PROD 연결을 잘못 고를 수 있다.

막는 방법(구조 → 린트 → 테스트 → 훅 순서):

| 순서 | 장치 | 무엇을 막나 | 상태 |
|---|---|---|---|
| 1 | 연결 분리: 배포 대상(변수·비밀·SSM 경로·state 위치)을 environment 단위로 둔다(배포 계약 §12 연결 정의) | 같은 이름의 값이 dev와 main에 섞이지 않는다 | 계약에 있음, 구현 안 됨 |
| 2 | 역할 변수: 각 배포 environment에 `deploy_target = prod \| dev`를 두고 태그 `Role`로 붙인다. 판단은 이름이 아니라 이 값으로 한다 | 이름 규칙 의존 제거 | 제안 |
| 3 | 계정 ID 가드: environment 변수에 기대 계정 ID를 두고 plan 전에 실제 호출 계정과 대조한다. 계정 ID는 저장소에 적지 않는다 | 다른 계정 자원을 잘못 건드리는 것 | 제안 |
| 4 | 워크플로 가드: `main`이 쓰는 environment는 `deploy_target=prod`일 때만 허용한다. 재사용 워크플로의 environment 이름 규칙은 명시 매핑으로 바꾼다 | 브랜치와 environment 잘못 연결 | 제안(platform-infra 변경 필요) |
| 5 | 정적 검사: 신규 DEV 루트와 워크플로에 PROD 자원 ARN·주소·OAuth 발급자 문자열이 없다(tftest 또는 CI) | 새 DEV의 PROD 참조 | 제안 |
| 6 | 운영 규칙: 이름에 dev가 들어간 자원을 "DEV"로 판단하지 않는다. 판단 기준은 `deploy_target`과 연결이다 | 사람의 착각 | 이 문서 |

숨은 비용: 2~5번은 platform-infra, platform-services, carelog-be, finance-harness-be, FE 2개의 워크플로와 Terraform을 함께 고친다. 전환 전에 PR 묶음과 검수가 필요하다.

## 3. 새 DEV 격리

### 3.1 계정 분리 또는 같은 계정 안 분리

| 항목 | 같은 계정 안 분리 | 계정 분리 (추천, 배포 계약 D-2 추천 유지) |
|---|---|---|
| IAM | 같은 계정 역할·정책 경계로 나눈다. 실수로 넘어갈 여지가 남는다 | 계정 경계로 막힌다. 교차 접근은 기본 거부 |
| 계정 공유 자원 | 상태 버킷, OIDC 공급자, SES 신원, 예산, 계정 한도, `/dev-boundary/` 정책을 공유한다 | 각 계정이 따로 갖는다. 새 DEV는 새 상태 버킷과 새 OIDC 설정이 필요하다 |
| 데이터 | 같은 계정 DB 이름 충돌 위험 | 충돌 없음 |
| 비용 | 낮다 | 기반 비용(상태 버킷·기본 설정) 추가. 금액 UNKNOWN |
| 운영 복잡도 | 낮다 | 부트스트랩 한 번 필요. 두 계정 점검이 늘어난다 |
| 추천 이유 | — | 공유 자원 목록이 길다. ADR-0023 §7은 같은 계정도 격리 의무를 면제하지 않는다고 적는다. 같은 계정은 실수 한 번의 반경이 넓다 |

추천: **계정 분리**(배포 계약 D-2 추천 유지). 버리는 것: 부트스트랩 시간과 기반 비용. 계정 생성과 OIDC 공급자 설정은 AWS 변경이므로 Owner 별도 승인이다.

### 3.2 분리 방법 (자원별)

| 자원 | 신규 DEV에서 할 것 | 확인 방법 |
|---|---|---|
| IAM | 신규 계정에 역할 새로 만든다. 기존 계정 역할의 신뢰 정책에 신규 DEV 주체를 넣지 않는다 | 신뢰 정책에 PROD 계정 주체가 없음을 정적 검사 |
| DB | 신규 DB(클러스터·테이블)를 새로 만든다. 가짜 데이터만 넣는다. 기존 테이블 이름과 ARN을 신규 설정에 넣지 않는다 | DEV 설정에 PROD 테이블 ARN 문자열 없음(§3.4 연결 대상 확인) |
| Secrets Manager·SSM | 같은 이름 경로를 신규 계정에 새 값으로 만든다. 기존 값을 복사하지 않는다 | 신규 값의 생성 기록에 기존 계정 원본이 없음. 값은 어디에도 기록하지 않는다 |
| OAuth 클라이언트 | 신규 클라이언트와 신규 발급자 또는 신규 리다이렉트 허용 목록. PROD 리다이렉트 주소 미포함 | 시험 계정 로그인 흐름이 PROD 주소로 가지 않음 |
| 메일(SES) | 신규 신원(샌드박스). 발신 주소를 PROD와 다르게 한다. 실사용자 수신 금지 | 발신 주소 변수가 PROD와 다름 |
| 도메인 | 신규 DEV는 신규 주소(또는 workers.dev 하위). PROD 호스트를 가리키는 CNAME을 만들지 않는다 | DNS 레코드에서 신규 DEV가 PROD 대상을 가리키지 않음 |
| Terraform state | 신규 계정 상태 버킷과 같은 키 구조. 기존 상태는 PROD 소유로 두고 이동하지 않는다(§4.5) | 신규 루트 백엔드 설정이 신규 계정 버킷만 가리킴 |
| DynamoDB | 신규 계정 테이블. 기존 테이블 이름을 쓰지 않는다 | 신규 설정에 기존 테이블 이름 없음 |
| Lambda·API 게이트웨이 | 신규 함수와 신규 API. Dev AI 로그인·OAuth·MCP 함수를 신규 계정에서 새로 만든다(5절 2단계) | 신규 API 라우트 대상이 신규 계정 함수만 가리킴 |
| Cloudflare | §3.3 표 | §3.3 표 |
| 프런트 빌드 | API·OAuth 주소를 빌드 변수로 받는다(배포 계약 N4). 신규 DEV 빌드는 신규 주소만 쓴다 | 빌드 산출물에 PROD 주소 문자열 없음(배포 계약 N4·N6) |

### 3.3 Cloudflare 격리

| 항목 | 격리 방법 | 배포 전 검사 |
|---|---|---|
| VPC 서비스(`DEV_GATEWAY` 류 바인딩) | 신규 DEV Worker는 신규 VPC 서비스 ID를 쓴다. PROD 서비스 ID를 참조하지 않는다 | 서비스 ID 변수 값이 PROD 값과 같으면 배포 실패. 값은 출력하지 않는다 |
| 터널 | 신규 DEV 터널을 따로 만든다. 기존 터널 토큰을 재사용하지 않는다 | 터널 이름 목록 대조. 토큰 값은 출력하지 않는다 |
| Worker 비밀(wake HMAC 등) | 신규 Worker에 새 비밀을 넣는다. 기존 Worker 비밀을 복사하지 않는다 | 비밀 목록 이름만 대조하고 값은 비교하지 않는다 |
| 빌드 변수(`AUTH_RATE_LIMIT_NAMESPACE_ID` 등) | environment 변수로 주입. 신규 DEV 값은 신규 네임스페이스 | 빌드 산출물에 PROD 네임스페이스 값이 있으면 실패 |
| API 토큰 범위 | 신규 DEV 토큰은 신규 계정·신규 Worker만 대상으로 한다. PROD 토큰과 분리 | 토큰 권한 범위 목록을 점검. 토큰 값은 기록하지 않는다 |
| Worker 이름·공개 주소 | 새 DEV용 wrangler 설정에 새 이름과 새 공개 주소를 넣는다. 기존 Worker 이름이면 배포 실패(화면 두 저장소 모두) | 설정 이름 대조. 6단계 멈출 조건 |
| 배포 조건 | `scripts/deploy-dev-worker.mjs`는 `WORKERS_CI_BRANCH`가 `dev`일 때만 DEV 배포를 허용한다(carelog-fe, 직접 확인). 신규 DEV Worker용 조건을 새로 두고 PROD 조건과 분리한다 | 조건 분기 단위 테스트 |

### 3.4 격리 확인 절차 (6단계와 10단계에서 참조)

확인은 쓰기 없이 한다. 시험 계정은 전용 계정, 읽기와 메타데이터 호출만 쓴다.

1. 권한 거부 확인: 신규 DEV 배포 역할로 PROD 리소스에 쓰기 호출을 시도했을 때 거부되는지 본다. 실제 쓰기 호출은 하지 않는다. 권한 시뮬레이션 또는 읽기·메타데이터 호출만 쓴다. 실행 시점: 6단계(신규 DEV에 dev 연결 전)와 10단계. 지금은 NOT_RUN이다. 실행은 Owner 승인 뒤다.
2. DB 연결 대상 확인: 신규 DEV 설정의 DB 연결 대상이 신규 계정 호스트·신규 테이블만 가리키는지 본다(설정 문자열 검사와 메타데이터 조회).
3. environment 연결 목록 확인: GitHub environment 목록에서 `main`이 신규 DEV environment에 없고, `dev`가 PROD 후보 environment에 없는지 본다. 6단계와 10단계에 실행한다.
4. 결과는 단계 기록에 적는다. 실패하면 해당 단계를 멈춘다.

## 4. 브랜치와 배포 연결 전환 순서

### 4.1 불변 조건

- 한 environment에는 어느 순간에도 한 브랜치만 연결된다. 두 브랜치가 같은 environment에 붙는 순간이 없다(배포 계약 §12(d)).
- 전환 중 dev 병합이 PROD로 나가지 않는다. **먼저 막고, 그다음 연결을 바꾼다.**
- 신뢰 주체는 브랜치가 아니라 **environment**다. IAM 신뢰 정책의 주체는 `repo:...:environment:<이름>`이다(직접 확인, platform-infra github-terraform-apply/main.tf). 그래서 동결 단계의 실제 차단은 기존 environment 주체를 IAM 신뢰 정책에서 빼는 것이다.
- 8단계 전까지 `main`을 허용하는 environment는 0개다. 허용 브랜치는 8단계에서만 `main` 하나로 연다.
- 긴급 수정 경로(동결 중): Owner 승인 → 한시 권한 → 실행 → 회수와 동결 상태 재확인. 신규 DEV에서는 시험만 하고, 공개 환경 수정은 이 한시 경로로만 한다.

### 4.2 틈을 막는 순서 (동결, 단계 4)

진입 조건: 5.3의 1~2번(별칭 규칙·커밋 표시, 저장소 workflow 준비)이 끝났다. 3번(수동 스크립트 차단)은 4단계 완료 조건이다. 동결 뒤에는 Dev AI 함수 수동 업로드를 할 수 없다.

1. 배포 동결: 대상 워크플로를 비활성화하고 대기·실행 중인 배포가 0건인지 확인한다.
2. Terraform 자동 적용 경로를 끊는다(§4.6). `dev-platform-plan.yml`, `dev-shared-plan.yml`은 dev push에서 plan을 만들고 `dev-terraform-apply.yml`이 `dev-infra-apply` 승인 뒤 적용한다(직접 확인). 이 경로가 기존 환경 state를 건드리지 않게 먼저 막는다.
3. 기존 environment 주체를 IAM 신뢰 정책에서 뺀다(운영 세션 한 곳에서만, DEC-085). 되돌릴 때 복구할 주체 목록을 미리 기록한다. 이 작업은 이 한 곳에서만 한다.
4. 기존 environment의 허용 브랜치를 0개로 둔다. 필수 승인자와 관리자 우회 차단을 이때 먼저 건다. 증거는 5.2 항목 1~2.
5. FE: 기존 Worker의 Workers Builds `dev` 트리거를 끊는다.
6. Dev AI 함수 3개(`ranikun-platform-dev-identity`, `dev-platform-oauth`, `dev-platform-mcp-resource`)의 수동 업로드를 중단하고 업로드 권한을 회수한다. oh-my-ai 수동 스크립트(`server/deploy/*.sh`)도 같이 막는다.

순서가 중요한 이유: 3번 없이 연결을 먼저 바꾸면 `dev` 병합이 PROD 대상에 배포될 수 있다. 4번의 허용 브랜치 0개가 environment 주체 복구(8단계)보다 먼저 와야 한다.

### 4.3 백엔드(BE)

| 저장소·경로 | 현재 연결(직접 확인) | 전환 시 할 일 | 주의 |
|---|---|---|---|
| platform-infra 루트(`environments/dev/*`) | dev push → plan → `dev-infra-apply` 승인 → `dev-terraform-apply.yml`. state 버킷·키는 `dev/<루트>`(직접 확인) | 동결 1순위(§4.2의 2). state 소유와 적용 경로 전환은 5절 6~8단계에서 연결 전환과 함께 정한다(소유 기준은 §4.5) | 이 경로가 살아 있으면 dev 병합이 기존 state를 바꿀 수 있다 |
| platform-services | dev push → `dev-ecs-release.yml`. 재사용 고정 커밋 `ee4c93c2`는 platform-infra dev·main 조상이 아님(직접 확인, git merge-base) | 고정 커밋을 이력 커밋으로 옮긴다(배포 계약 D1, 가장 먼저). 그다음 연결 전환 | 고정 커밋이 지워지면 배포가 멈춘다 |
| carelog-be | dev push → `dev-release.yml`. `migrate-run`이 DB 마이그레이션을 먼저 실행한다(직접 확인) | 동결 뒤 `main` 생성(배포 계약 D-6, 배포 연결 없이 `fd04f77`에서 시작). DB 자동 적용의 PROD 기준은 D-8과 RPL-387로 정하기 전에는 PROD environment에 자동 마이그레이션을 붙이지 않는다 | DB 자동 적용이 PROD에 닿는 것이 가장 큰 위험 |
| finance-harness-be | dev push → `dev-release.yml` → `auto-release-gate`(`dev-finance-auto-release`). 활성화 변수 3개를 요구하고 현재 막힘(배포 계약 §4) | 막힘을 "막힘: 활성화 안 됨"으로 표시(배포 계약 D-5). 활성화와 전환을 분리 | 막힘을 성공으로 보이면 안 된다(배포 계약 D2) |
| Lambda 배포 공통(`dev-lambda-release.yml`) | 허용 목록: finance, carelog, document-hub(직접 확인). 별칭 `live`로 전환. 게이트 변수 `DEV_LAMBDA_RELEASE_ENABLED`(5.1) | 신규 DEV는 별칭·버전 규칙을 새로 쓴다. PROD는 기존 별칭 승격만 | 되돌리기는 별칭 재지정. DB는 되돌리지 않는다 |
| **Dev AI 로그인·OAuth·MCP (선행 조건, 5.3)** | 로그인 서버 `ranikun-platform-dev-identity`(별칭 live 연결, Main 보고), OAuth `dev-platform-oauth`(별칭 없음), MCP `dev-platform-mcp-resource`(별칭 없음). 세 함수 모두 저장소 workflow 허용 목록에 없음(배포 계약 §4, D6). 사람이 파일을 올린다(Main 확인) | 4단계 진입 조건(5.3 1~2번), 4단계 완료 조건(5.3 3번)과 9단계 최종 재확인. 별칭 연결, 커밋 표시, 저장소 workflow를 갖춘 뒤에만 전환한다(배포 계약 10.7) | 실사용 중인 경로다. 수동 업로드는 4단계에서 막는다 |
| oh-my-ai Lambda 파일럿(`remote-harness-lambda-deploy.yml`, `server/deploy/*.sh`) | 워크플로는 push 트리거가 없고 `workflow_dispatch`만 있다(직접 확인, dev 기준). `server/deploy/`에 `lambda-pilot.sh`, `oauth-lambda-deploy.sh` 등 수동 배포 스크립트가 있다(직접 확인). 함수 설명의 SHA는 배포 계약 §4 | 4단계에서 수동 스크립트 실행을 막는다. 저장소 workflow 전환 전까지 이 경로를 PROD 대상에서 뺀다 | 배포 계약 N9와 같은 선행 조건 |

### 4.4 프런트(FE, Cloudflare Workers Builds)

| 저장소 | 현재 연결(직접 확인/Main 확인) | 전환 시 할 일 | 주의 |
|---|---|---|---|
| carelog-fe | Worker `carelog-fe-dev`, Workers Builds가 `dev` 빌드. 기본 브랜치 `main` 있음(배포 계약 §4). PROD Worker 없음 | 1) 4단계에서 기존 Worker의 `dev` 트리거를 끊는다 2) 신규 DEV Worker(새 이름, 새 공개 주소)를 만들어 `dev`에 연결한다 3) PROD 화면은 §4.6의 승인 있는 GitHub Actions 배포로 옮긴다 | 기존 Worker 이름으로 새 DEV를 배포하면 실패하게 한다(§3.3). 공개 주소는 기존 Worker가 유지한다 |
| finance-harness-fe | Worker `finance-harness-fe-dev`, Workers Builds가 `dev` 빌드(Main 확인). 기본 브랜치는 `master`뿐(배포 계약 §13, D-7) | D-7 결정 뒤 `main` 생성. Production branch 설정을 확인한 뒤에만 연결. PROD 화면은 carelog-fe와 같은 방식 | master 대상 열린 PR 0개(직접 확인). 기본 브랜치 변경은 운영 세션 별도 승인 |
| oh-my-ai-fe(Dev AI 화면) | `.github/workflows`는 `pr-verify.yml` 하나뿐이다(gh api 읽기, dev). PR과 main push에서만 검사. `main` 병합 = Workers Builds가 Version 등록만(배포 계약 §4). 승격은 사람이 Version을 지정 | 목표는 "main 병합 → 관리자 승인 → 자동 승격과 확인"이다. 지금의 수동 승격은 배포 계약 10.4 장치가 갖춰질 때까지의 임시 상태다(D-4 링크) | 배포 설정(`docs/deploy/cloudflare.md`) 세부 대조는 NOT_RUN |

FE 공통 주의: 새 DEV Worker는 새 주소다. 두 Worker의 API 주소 변수는 신규 DEV가 신규 BE만 가리키도록 빌드 변수로 나눈다(배포 계약 N4).

### 4.5 Terraform state와 apply 경로의 소유

| 대상 | 전환 후 소유 | 설명 |
|---|---|---|
| 기존 계정 state(`dev/<루트>/terraform.tfstate`, 기존 버킷) | PROD | 기존 환경 자원을 가진 state는 이동하지 않는다. 키 이름은 바꾸지 않는다(재생성 방지) |
| 신규 계정 state(신규 버킷, 같은 키 구조) | 새 DEV | 신규 DEV 루트는 새 백엔드 설정으로 초기화한다 |
| `environments/dev/*` 폴더 | 공통 코드 | 폴더 이름은 유지한다. 배포 대상은 environment 변수(state 버킷, 계정 ID, `deploy_target`)로 고른다 |
| `dev-terraform-apply.yml`의 state 버킷 | environment 변수로 이동 | 지금은 워크플로에 버킷 이름이 고정되어 있다(직접 확인). 고정을 없애고 environment 변수로 받게 바꾼다. 이 변경 전에는 PROD 적용 경로가 없다 |
| dev push 경로 | 신규 DEV만 | dev push의 plan·apply는 신규 DEV environment로만 간다 |
| main 경로 | PROD(기존 계정) | main 병합 뒤 관리자 승인으로만 PROD apply를 연다. plan 산출물의 출처 브랜치가 environment와 맞는지 검사한다 |
| 기존 apply 경로 | 전환 전 동결 | 4단계의 2번에서 끊는다 |

### 4.6 전환 중 자동 적용과 승인 경계

- dev push의 plan·apply가 기존 계정 state에 닿지 않게 environment 변수와 IAM 주체를 분리한다.
- main 경로 apply는 승인 있는 environment(필수 승인자)에서만 실행한다. 승인자가 없으면 실행하지 않는다.
- 프런트 PROD 화면은 승인 있는 GitHub Actions 배포로 옮기는 것을 추천한다. 현재 Workers Builds는 저장소 안에 승인 게이트 없이 빌드·배포 연결만 있다(Main 확인, carelog-fe·finance-harness-fe에 배포 승인 workflow 없음). 이 안을 쓰려면 배포 계약 10.5 방식도 함께 고쳐야 한다. 그 문서는 이 PR에서 고치지 않는다.
- 새 DEV 화면 생성의 선행 조건: wrangler의 Worker 이름과 공개 주소를 새 이름·새 주소로 분리, `deploy-dev-worker.mjs`의 dev 조건 분리(§3.3).

### 4.7 되돌리기 순서

- 연결 전환 단계(5절 4~8단계)의 되돌리기는 역순이다. 예: 8 되돌림(environment 주체를 다시 빼고 → 허용 브랜치 0개) → 6 신규 DEV 연결 해제 → 5 뺀 참조 복원 → 4 동결 해제(주체 복구, 기록해 둔 허용 브랜치(dev) 복원).
- 마지막 단계까지 간 뒤 되돌릴 때는 DB 스키마 호환을 먼저 확인한다. 되돌릴 앱 버전이 현재 스키마와 함께 동작하는지 확인하고(배포 계약 §7), 파괴적 스키마 변경이 있었으면 앱만 되돌리지 않고 사람이 판단한다.
- 되돌릴 IAM 주체 목록과 environment 설정은 4단계에서 미리 기록해 둔다.

## 5. 단계별 전환표

범례: R = 되돌릴 수 있음, X = 되돌릴 수 없는 지점. 실행 주체: OPS = 운영 세션(IAM·GitHub 설정은 이 한 곳), REPO = 저장소 담당, Owner = 승인.

| 단계 | 하는 일 | 진입 조건 | 멈출 조건 | 실행 주체·승인 | 되돌림 |
|---|---|---|---|---|---|
| 0. 준비 | 이 문서 검수, 배포 계약 D1 고정 커밋 이력화, 빌드 주소 변수화(N4), 검사 장치 설계, environment 변수 목록 준비(5.1) | 이 문서 검수 통과 | D1 검수 실패, 빌드 검사 미구현 | REPO, 검수·Owner 확인 경로 | R |
| 0a. 비공개 점검 | 기존 환경 보호 상태 점검(비공개 위치에서만 기록). 결과는 이 문서에 적지 않는다 | 0단계 | 미충족 항목이 있으면 전환 보류 | Owner·OPS | R |
| 1. 설계 확정 | 계정 분리, 자원 목록, 이름 규칙(2.3), environment 이름(O-3 확정) | 0a 완료 | 추천과 다른 선택 시 재검토 | Owner | R |
| 2. 신규 DEV 생성 | 신규 계정 부트스트랩, 신규 state 버킷, 신규 OIDC, 가짜 데이터. Dev AI Identity·OAuth·MCP·화면을 신규 DEV에 새로 만든다 | 1단계 확정 | PROD 참조 검사 실패, 신규 함수에 PROD 값 | OPS·REPO, Owner 별도(AWS 생성) | R(데이터 없을 때) |
| 3. 신규 OAuth·메일·Cloudflare 준비 | 신규 클라이언트, 신규 SES 신원, 신규 Worker 이름·주소, 신규 터널·VPC 서비스(3.3) | 2단계 | 리다이렉트에 PROD 주소 포함, 기존 Worker 이름 재사용 | OPS, Owner 별도 | R |
| 4. 동결 | 4.2의 1~6번. 긴급 수정 경로는 4.1 규칙을 따른다 | 5.3의 1~2번(별칭 규칙·커밋 표시, workflow) 완료 | 실행 중 배포 존재, 주체 복구 목록 미기록, 업로드 권한 회수 미확인 | OPS·REPO, Owner 별도 | R |
| 5. 연결 해제 | 기존 환경의 `dev` 참조(workflow ref, 배포 브랜치)를 제거한다. 주체는 4단계에서 이미 뺐다 | 4단계 완료 | `dev` 배포 시도가 막히지 않음 | REPO·OPS, Owner 별도(배포 계약 §12(g)) | R |
| 6. 신규 DEV에 dev 연결 | (a) 3.4의 1~3번 실행 → (b) 통과하면 `dev`를 신규 DEV environment에 연결 → (c) 신규 DEV 시험 | 5단계 완료 | 3.4 실패, 신규 DEV 시험 실패, 기존 Worker 이름 재사용 | OPS·REPO, Owner 별도 | R |
| 7. main 맞춤 | 기존 환경 실행 커밋과 `main` 내용 대조, 필요 시 되돌리기 PR. 실행 커밋 확인은 배포 계약 D4·N9 해소 뒤 | 6단계 완료 | 실행 커밋 확인 불가, 5.2 증거 누락 | REPO, PR 검수 + Owner | R(PR) |
| 8. main 허용 | 순서대로 실행한다. (a) 허용 브랜치를 `main` 하나로 연다 (b) 정책을 재확인한다: 허용 브랜치가 `main` 하나뿐이고, 승인자와 우회 차단이 살아 있다 (c) 기존 environment 주체를 IAM 신뢰 정책에 복구한다 | 5.2 증거 전부 | (b) 실패 시 (a)를 되돌려 허용 브랜치 0개로 두고 (c)를 하지 않는다 | OPS, Owner 별도 | R |
| 9. Dev AI 최종 재확인 | 5.3 전부(9단계는 최종 재확인이다. 진입 조건은 4단계에서 이미 확인) | 8단계 완료 | 하나라도 실패 → 8 되돌림 | OPS·REPO, Owner 확인 | R |
| 10. 전환 뒤 시험 | 배포 계약 §12(f) 시험 전부. 3.4의 1~3번 다시 실행 | 9단계 완료 | 실패 → 8 → 6 → 4 순서로 되돌림(8 되돌림 = environment 주체를 다시 빼고 → 허용 브랜치 0개) | OPS, Owner 확인 | R |
| (X) DB 이전·데이터 변경 | 이 설계에서는 하지 않는다 | — | 백업 복원 시험 없음 | Owner 별도(DB Gate) | **X** |
| (X) 도메인·DNS 변경 | 공개 주소를 바꾸는 경우만 | — | — | Owner 별도 | **X** |
| (X) OAuth 클라이언트 등록 변경 | 사용자 재연결이 필요해진다 | — | — | Owner 별도 | **X** |
| (X) Terraform state 이동 | 기존 state를 신규 계정으로 옮기는 경우. 이 설계는 이동하지 않는다 | — | 이동 실패 | OPS, Owner 별도 | **X** |
| (X) 사용자 데이터 삭제 | 신규 DEV 정리는 가짜 데이터만 | — | 실사용 데이터 혼입 | Owner 별도 | **X** |

### 5.1 environment 단위로 옮길 저장소 변수 (준비 단계)

이름만 적는다. 값은 옮기지 않는다(새 DEV는 새 값을 넣는다).

- `DB_APPLIED_SHA_<서비스>`(또는 SSM 경로 변수): 재사용 배포의 DB 적용 SHA(직접 확인, dev-ecs-release.yml 설명).
- `DEV_PLATFORM_TFVARS_JSON`, `DEV_SHARED_TFVARS_JSON`: 설정 값 전용 JSON(직접 확인, plan 워크플로 주석).
- `AWS_REGION`: 배포 리전 변수(직접 확인, 여러 워크플로).
- `DEV_GATEWAY_KEEPALIVE_ALLOWED_HOSTS`: 유지 호출 허용 호스트(직접 확인, dev-ecs-release.yml 입력 설명).
- `GH_SETTINGS_AWS_ROLE_ARN`: GitHub 설정 역할(직접 확인, github-terraform-apply 변수 설명).
- `DEV_LAMBDA_RELEASE_ENABLED`: Lambda 배포 게이트 스위치(직접 확인, dev-lambda-release.yml 흐름). 이 값은 environment 없는 gate 작업이 읽으므로 environment로만 옮기면 gate가 읽지 못한다. 분리 방법: gate 작업이 대상 environment 이름을 입력으로 받아 그 environment 변수를 읽게 바꾸거나, 스위치 값을 repository 변수로 남기고 PROD·신규 DEV별 실행 허용만 environment로 나눈다. 둘 중 하나를 0단계 PR에서 정한다.
- 프런트: `DEV_GATEWAY_SERVICE_ID`, `AUTH_RATE_LIMIT_NAMESPACE_ID`(직접 확인, carelog-fe `deploy-dev-worker.mjs`).
- 신원 테이블 이름, Dev AI 공개 설정 스위치(직접 확인, 변수 설명).

### 5.2 허용 브랜치 설정(8단계)의 선행 증거

8단계 전에 아래 3개를 확인하고 증거를 남긴다. 증거가 없으면 허용 브랜치는 0개를 유지하고 8단계로 가지 않는다. 증거는 4단계에서 1~2번을 세우고 7단계 진입 전에 3번까지 모두 확인한다.

1. 필수 승인자(required reviewers)가 기존 environment에 설정되어 있다.
2. 관리자 우회가 차단되어 있다.
3. 허용 브랜치가 0개다(8단계 전 상태 확인).

증거는 확인 시각과 확인자를 PR 또는 운영 기록에 남긴다. 증거 자체(계정·값)는 저장소에 적지 않는다. "main 하나만 허용"은 증거가 아니라 8단계의 결과 확인이다(8(b)).

### 5.3 Dev AI 선행 조건

실사용 중인 Dev AI 로그인·OAuth·MCP는 아래가 끝나야 전환을 완료한다. 1~2번은 4단계 진입 조건, 3번은 4단계 완료 조건이고, 전체는 9단계에서 최종 재확인한다.

1. 배포 계약 10.7 조건 중 별칭 연결 규칙과 커밋 표시를 함수 3개에 갖춘다.
2. 저장소 배포 workflow(허용 목록 확장 PR 포함)를 준비한다. 배포 도구: platform-infra PR 172(상태 open, base dev, head `229505e96ffd27efdf8253014fe6093e67b90f8f`, 2026-12-28 확인)는 **준비됨, 미병합**으로만 적는다. 병합 여부는 이 문서가 판단하지 않는다.
3. oh-my-ai 파일럿: 4단계 완료 조건으로 `server/deploy/*.sh` 수동 배포를 막고, `remote-harness-lambda-deploy.yml`은 Owner가 `workflow_dispatch`로만 실행한다(직접 확인).
4. 4단계에서 수동 업로드를 막고 업로드 권한을 회수했다.
5. 새 DEV에 Dev AI Identity·OAuth·MCP·화면이 신규 계정에서 생성되고 시험을 통과했다.

## 6. PROD로 쓰기 전에 갖출 것

사실과 미확인을 구분한다. 항목별 보호 상태의 상세는 적지 않는다(배포 계약 §12(a)). 전부 비공개 점검 대상이다.

| 항목 | 현재 상태 | 근거·비고 |
|---|---|---|
| 백업과 복원 시험 | 비공개 점검 필요 | 복원 런북 파일은 있다(platform-services `docs/runbooks/account-status-pitr-restore.md`, 직접 확인). 시험 실행 기록은 이 문서가 확인하지 않았다 |
| 경보 | 비공개 점검 필요. 발송 스위치는 코드에 있다 | environments/dev/devai-alarms. 예산 값은 저장소 밖 |
| 삭제 보호 | 코드 설정은 있음, 실제 적용은 비공개 점검 | 로그인 표: identity-lambda/main.tf 191·212. 상태·OAuth·스냅샷 표: platform/dynamodb-platform.tf 31·102·197. Dev AI Beta 표: platform/beta-devai-dynamodb.tf 93. 공유 Aurora: shared/main.tf 118. 문서 허브 표: document-hub/main.tf 94. 감사 로그 버킷: operator-audit/main.tf prevent_destroy(직접 확인) |
| 관리자 우회와 대상 브랜치 제한 | 비공개 점검 필요. 보호 규칙 루트는 있다 | platform-infra github-repo-settings(직접 확인). §5.2 증거로 확인 |
| DB 자동 마이그레이션 경계 | 결정 대상. 실사용 여부 확인 뒤 PROD 기준 적용 | 배포 계약 D-3, D-8, RPL-387. §7.3 |
| 유휴 시 꺼지는 서버 | 현재 동작 유지, 측정 뒤 결정 | environments/dev/ecs-wake(직접 확인). 측정 전에는 바꾸지 않는다(O-5) |
| 로그와 감사 | 감사 로그 루트 있음. 보존 기간은 코드에 있다 | 접근 감사 400일, 권한 변경 감사 1100일, 잠금 설정값 1일(operator-audit/main.tf, 직접 확인). 운영 실제 설정은 비공개 점검 |
| 비밀 교체 | 비공개 점검 필요 | 비밀 이름 목록은 2.1 |
| 부하 측정 | NOT_RUN(이번 작업에서 측정하지 않음) | 측정 기준 없음 |
| 배포 후 브라우저 확인 | 없음(배포 계약 N8, 직접 확인) | oh-my-ai-fe `pr-verify.yml`에 없음 |
| 배포 SHA 기록 | 일부만(BE는 있음, FE·공개 Lambda 없음) | 배포 계약 R6, D4, D6 |
| 되돌리기 대상 기록 | 일부 UNKNOWN(배포 계약 D5) | 배포 계약 §7 |
| 격리 확인 | 3.4 절차, 6·10단계에서 실행 | NOT_RUN(지금 실행하지 않는다) |

## 7. 지금 할 것, 출시 직전에 할 것, Owner 결정

### 7.1 지금 할 수 있는 것 (승인 없이 가능한 설계·저장소 작업)

- 이 문서 검수와 병합(발효 아님).
- 배포 계약 D1: 고정 커밋을 dev·main 이력으로 옮기는 PR(platform-services, finance-harness-be).
- 빌드 주소 변수화(N4)와 PROD 주소 금지 검사 설계. `deploy-dev-worker.mjs` 조건 분리 설계.
- 재사용 워크플로의 environment 명시 매핑과 `deploy_target` 가드 설계 PR. 실행은 하지 않는다.
- 3.4 격리 확인 절차 설계. 실행은 6단계와 10단계에서 Owner 승인 뒤에 한다.

### 7.2 출시 직전에 할 것 (별도 승인 뒤)

- 신규 DEV 생성(AWS 적용), 신규 OAuth, 신규 SES 신원, Cloudflare 신규 Worker·터널·VPC 서비스.
- 동결과 연결 전환(5절 4~8단계).
- Dev AI 최종 재확인(5.3)과 전환 뒤 시험(10단계).
- main 허용(8단계, 5.2 증거 뒤).

### 7.3 Owner 결정 (새로 필요한 것)

이미 정한 결정은 다시 묻지 않고 링크만 한다.

- 기존 공개 DEV를 PROD로 삼고 신규 DEV를 격리 생성하는 방향(안 A): 배포 계약 D-1(2026-12-28 우선 검토 전략 지정). 이 문서는 다시 묻지 않는다.
- 신규 DEV 계정 분리: 배포 계약 D-2 추천 유지. 이 문서는 다시 묻지 않는다.
- DB 자동 마이그레이션의 PROD 기준: 배포 계약 D-3과 RPL-387 "애매하면 PROD". 이 문서는 다시 묻지 않는다.
- 비공개 점검 결과 확인자: 배포 계약 §12(a)·(g)에 따라 Owner. 이 문서는 다시 묻지 않는다.

새로 Owner 결정이 필요한 것은 아래 4개다.

| 번호 | 결정할 것 | 추천 |
|---|---|---|
| O-3 | 신규 DEV environment 이름 | 기존 environment 이름은 유지하고 신규 DEV에는 새 이름을 쓴다(IAM 주체 변경 최소화). 1단계에서 확정 |
| O-5 | 유휴 시 꺼지는 서버를 PROD에서 쓸지 | 현재 동작을 유지하고 측정 뒤 결정한다. 상시 켜기로 정하지 않는다 |
| O-6 | 전환 시점 | 2027-03 출시 직전 한 번. 전환 리허설은 신규 DEV 기준으로 한다 |
| D-8 실사용 확인 | carelog 자동 마이그레이션 대상 DB가 실사용 데이터인지 확인한다. 기한: 다음 carelog DB 변경 병합 전까지 | 확인하고, 실사용이면 PROD 기준으로 바꾼다. 실사용 여부 확인 전에는 현재 동작을 바꾸지 않는다(배포 계약 D-8) |

목표 확정: FE 배포 최종 목표는 `main` 병합 → 관리자 승인 → 자동 승격과 확인이다. 지금의 수동 승격(oh-my-ai-fe)은 배포 계약 10.4 장치가 갖춰질 때까지의 임시 상태이며, 방식 세부는 배포 계약 D-4가 정한다.

## 8. 사실 근거 파일 (origin/dev 기준, 작성 시점)

- platform-infra: `environments/dev/*` 루트 목록(직접 확인). state 키 `dev/<루트>/terraform.tfstate`, 잠금 `use_lockfile`(`environments/dev/platform/versions.tf`). OIDC 주체 목록(`environments/dev/github-terraform-apply/main.tf`). 워크플로 `.github/workflows/dev-platform-plan.yml`, `dev-shared-plan.yml`, `dev-terraform-apply.yml`, `dev-ecs-release.yml`, `dev-lambda-release.yml`. 삭제 보호 줄 번호(§6). PR 172 상태는 GitHub 읽기 API로 확인.
- platform-services: `.github/workflows/dev-ecs-release.yml`. 복원 런북 `docs/runbooks/account-status-pitr-restore.md`.
- finance-harness-be: `.github/workflows/dev-release.yml`(dev push, `auto-release-gate`, 재사용 고정 커밋).
- carelog-be: `.github/workflows/dev-release.yml`(dev push, `migrate-run`, 재사용 고정 커밋).
- carelog-fe: `wrangler.jsonc`, `package.json`(`deploy:dev`), `scripts/deploy-dev-worker.mjs`(`WORKERS_CI_BRANCH=dev` 조건).
- finance-harness-fe: `wrangler.toml`(Worker 이름). `.github/workflows/dev-release.yml` 없음.
- oh-my-ai: `.github/workflows/remote-harness-lambda-deploy.yml`(workflow_dispatch만), `server/deploy/`(수동 배포 스크립트).
- oh-my-ai-fe: `.github/workflows/pr-verify.yml`, `docs/deploy/cloudflare.md`(gh api 읽기, dev 기준. 세부 대조는 NOT_RUN).
- 계약: `product-release-contract.md` §4, §5, §8, §10, §12.

## 9. UNKNOWN 목록

- AWS 실제 상태 전부(환경 존재, 보호 설정, 비용, 버전, 별칭 연결). 직접 확인 불가.
- Cloudflare 실제 설정(Production branch, Preview Builds, 공개 Worker 버전, VPC 서비스 ID의 실제 값).
- GitHub environment 이름 변경 가능 여부와 비밀·변수 이동 방식.
- 기존 환경의 실사용 여부와 실사용 데이터 범위(D-8 확인 대상).
- 필수 승인자, 관리자 우회 설정, 허용 브랜치의 실제 값(5.2 증거로 확인).
- 삭제 보호의 실제 적용 상태(코드 설정만 확인).
- 비밀 교체 주기, 예산 한도 금액.
- oh-my-ai-fe 배포 설정 세부(`docs/deploy/cloudflare.md` 대조 NOT_RUN).
- PR 172 병합 여부(검수 시점 기준 미병합, 이후 변할 수 있음).

## 10. 검사 결과

Writer 자체 점검(독립 검수 아님). 커밋 전 확인 결과는 보고서에 적는다.
