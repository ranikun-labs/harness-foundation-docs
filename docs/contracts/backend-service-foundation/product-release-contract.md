---
title: 제품 배포 계약 — DEV·PROD 분리와 상태 표기 (Open Beta 현재 계약과 2027-03 목표 계약)
status: draft
implementation_status: not_verifiable
owner: architecture
last_reviewed: 2026-12-28
supersedes: []
superseded_by: []
source_inputs:
  - docs/adr/ADR-0016-primary-deployment-and-disaster-recovery.md
  - docs/adr/ADR-0022-aws-v1-mvp-primary-runtime.md
  - docs/adr/ADR-0023-sqs-messaging-and-environment-isolation.md
  - docs/adr/ADR-0026-serverless-transition-for-core-products.md
  - docs/decisions/decision-log.md
  - platform-infra docs/decisions/0003-terraform-execution-tiers.md (origin/dev 4a483308)
  - platform-infra .github/workflows/dev-ecs-release.yml, dev-lambda-release.yml (origin/dev 4a483308)
related_adrs:
  - ADR-0016
  - ADR-0022
  - ADR-0023
  - ADR-0026
related_decisions:
  - DEC-080
  - DEC-109
  - DEC-185
---

# 제품 배포 계약 (draft, 발효 전)

## 1. 결론과 범위

이 문서는 Ranikun Labs 제품(Dev AI, Carelog, Finance, 공통 로그인)의 FE와 BE를 같은 방식으로 배포하기 위한 공통 계약 초안이다.

- 이 문서는 두 단계를 따로 적는다.
  - **현재 계약(Open Beta, 2026-12-28 기준)**: DEV 서버만 운영한다. Owner가 정한 현재 단계는 "DEV만 운영, dev → DEV FE·BE 자동 배포"다. `main`은 릴리스 기준으로만 쓴다.
  - **2027-03 목표 계약(정식 출시)**: `dev` → DEV 자동 배포, `main` → PROD 관리자 승인 후 자동 배포. DEV와 PROD는 환경·DB·IAM·Secret·OAuth가 완전히 나뉜다.
- PROD 환경이 아직 없는 것은 Drift가 아니라 **의도된 미구축**이다. 이 문서는 PROD를 만들지 않는다.
- 이 문서는 계약과 설계만 다룬다. 실제 PROD 생성, Cloudflare 배포 연결 변경, AWS Apply, 첫 PROD 배포는 기존 별도 Owner 승인 경계 안에 둔다.
- 상태는 **draft, 발효 전**이다. 이 문서의 병합은 계약을 발효시키지 않는다(DEC-179 기준: dev 병합은 발효가 아니다). 발효 승인은 별도다.
- 각 "현재 상태"는 확인 시각과 근거로만 적는다. 확인 못 한 항목은 UNKNOWN이다. AWS 함수 상태는 Ranikun Main 세션 보고이며 이 문서 작성자가 직접 확인하지 않았다. 이 문서에서 "Main 확인"은 Main 세션이 보고한 값, "직접 확인"은 이 작성자가 파일이나 GitHub 기록으로 본 값이다.

## 2. 공통 규칙 7개 (Owner 원문 2026-12-28)

Owner 원문: "dev → DEV 자동 CI/CD / main → PROD 관리자 승인 후 자동 CI/CD / DEV/PROD 환경·DB·IAM·Secret·OAuth 완전 분리 / 애플리케이션 배포와 AWS Apply·DB Migration·데이터 Cutover 분리 / 성공·실패·차단·건너뜀 상태 명확히 구분 / 배포 SHA 및 실제 실행 버전 확인 / 승인된 이전 버전으로 복구 가능."

| # | 규칙 | 확인 가능한 조건 | 현재(Open Beta) 상태 | 2027-03 목표 |
|---|---|---|---|---|
| R1 | dev → DEV 자동 배포 | dev push의 같은 SHA에 대해 테스트가 통과하고, 배포 job이 DEV 대상으로만 실행된다 | BE: ECS 재사용 워크플로와 Lambda 워크플로가 dev push에서 동작하도록 되어 있다. Finance BE는 활성화 변수에서 차단된다. FE: carelog-fe-dev, finance-harness-fe-dev는 Workers Builds가 dev push에서 자동 빌드한다. oh-my-ai-fe는 dev 자동 배포가 없다(main 기준). 공개 MCP·OAuth·Identity Lambda는 자동 배포가 없다(수동 실행) | 모든 제품 FE·BE가 dev push → DEV 자동 배포 |
| R2 | main → PROD 관리자 승인 후 자동 배포 | PROD 대상 job은 main 기준이고 GitHub environment 승인 뒤에만 실행된다 | PROD 없음(의도된 미구축). oh-my-ai-fe는 main 병합이 Worker 버전 등록만 하고, 운영 반영은 Owner가 승인한 Version ID를 수동 승격한다 | PROD 환경 생성 뒤 main 대상 자동 배포 + 승인 gate |
| R3 | DEV/PROD 완전 분리 | 환경, DB, IAM 역할, Secret, OAuth 등록 값이 서로 공유되지 않는다. 같은 계정·클러스터를 쓰면 PROD로 본다 | DEV만 있다. 공개 서비스(Dev AI 도메인 `api`·`oauth`·`mcp.devai.ranikunlabs.com`)가 DEV로 이름 붙은 AWS 환경을 쓴다. 현재 계약에서는 허용하되 실사용 데이터 보호 규칙을 지킨다 | DEV와 PROD를 별도 AWS 환경으로 나눈다(계정 분리 여부는 Owner 결정 D-2) |
| R4 | 앱 배포 ↔ AWS Apply ↔ DB Migration ↔ 데이터 Cutover 분리 | 앱 배포 job이 Terraform Apply나 Migration 결과와 독립된 상태를 가진다. Migration 차단이 앱 배포 상태를 "성공"으로 만들지 않는다 | 부분 분리. carelog는 DB 변경 job(migrate-build, migrate-run)이 앱 배포 job(release)과 분리되어 있다. finance는 DB 게이트가 재사용 배포 워크플로 안에 있어 DB 차단이 배포 job의 성공으로 나타날 수 있다(Drift D3). Terraform은 DEV 계정 한정이며 자동 Apply 방향은 Proposed다(platform-infra 결정 0003) | 세 단계를 별도 job·별도 상태로 분리. Cutover는 별도 승인 |
| R5 | 상태 명확 구분 | 8개 상태만 쓴다(3절). 막힘·확인 안 됨은 성공 결론으로 끝나지 않는다 | 미통일. 재사용 워크플로는 DB 차단 시 실행이 성공으로 끝나는 경로가 있다(Drift D2) | 8개 상태를 모든 제품의 배포 요약에 같은 이름으로 표시 |
| R6 | 배포 SHA와 실제 실행 버전 확인 | 배포 기록에 Git SHA, 이미지 digest 또는 Version ID가 남고, 배포된 응답이 같은 SHA인지 확인한다 | BE: 이미지 태그는 TEST_SHA 기반이다. Lambda pilot은 함수 Description의 SHA를 확인한다. 공개 OAuth·MCP·Identity 함수는 커밋 표시가 없다(Drift D6·D7, Main 확인). FE: 배포된 화면이 어떤 커밋인지 확인하는 절차가 없다(Drift D4). oh-my-ai-fe는 Version ID와 Merge SHA를 사람이 기록한다 | 모든 제품이 배포 SHA를 기록하고 공개 응답에서 같은 SHA를 확인한다 |
| R7 | 승인된 이전 버전으로 복구 | 되돌릴 대상(Version, 이미지, alias)을 미리 기록하고 복구 실행 기록을 남긴다. DB는 되돌리지 않는다(7절) | BE: ECS는 수동 재실행으로 롤백한다. Lambda pilot은 rollback 입력이 있다(alias 전환). 공개 OAuth·MCP는 alias가 없어 되돌리려면 이전 파일을 다시 올려야 한다(Main 확인). FE: oh-my-ai-fe만 직전 Version 재배포 절차가 있다. carelog-fe·finance-harness-fe 복구 절차는 확인 안 됨 | 모든 FE·BE에 직전 승인 버전 복구 절차와 시험 기록 |

## 3. 상태 이름 (8개로 통일)

GitHub Actions 실행 결론은 성공, 실패, 취소 중 하나다(노랑 결론은 없다). 그래서 상태는 **GitHub 결론 + 요약 문구**로 표시한다. 요약 문구는 상태 이름을 앞에 붙인다.

| 상태 | 뜻 | GitHub 실행 결론 | 요약 문구 예시 |
|---|---|---|---|
| 배포됨 | 새 SHA가 실제 서비스에 반영되고 확인됐다 | 성공 | "배포됨: SHA ○○ 확인" |
| 이미 배포됨 | 같은 SHA가 이미 반영돼 있고 확인됐다 | 성공 | "이미 배포됨: SHA ○○" |
| 건너뜀 | 더 새 실행이 같은 제품을 배포했고, 그 실행이 "배포됨" 또는 "이미 배포됨"이다 | 성공 | "건너뜀: 실행 ○○이 대신 배포함" |
| 막힘 | 승인, 활성화 변수, DB 게이트, 설정 때문에 배포 전에 멈췄다 | 실패 | "막힘: 조건 ○○" |
| 확인 안 됨 | 배포했을 수 있으나 버전이나 응답을 확인하지 못했다 | 실패 | "확인 안 됨: 응답 SHA 미확인" |
| 실패 | 실행 중 오류가 났다 | 실패 | "실패: 단계 ○○" |
| 취소 | 사람이나 동시성 규칙이 실행을 멈췄다 | 취소 | "취소: 사유 ○○" |
| 게시만 함 | 이미지·아티팩트·Worker 버전만 만들었고 서비스 반영은 없다 | 자동 실행이면 실패. 사람이 게시만 요청한 실행이면 성공 | "게시만 함: 서비스 반영 안 됨" |

규칙:

- 막힘과 확인 안 됨은 성공 결론으로 끝나지 않는다. Owner 2026-12-27 결정이다.
- "건너뜀"은 DB 차단이나 활성화 꺼짐 때문에 건너뛴 경우에 쓰지 않는다. 그 경우는 "막힘"이다.
- 자동 배포 실행이 "게시만 함"으로 끝나면 실패다. 사람이 게시만 요청한 실행만 성공으로 끝낼 수 있고, 요약에 "서비스 반영 안 됨"을 적는다.
- "게시만 함"(예: Workers 버전 등록)은 "배포됨"이 아니다. 운영 반영은 승격 기록으로 따로 확인한다.
- **활성화 전 제품(예: Finance BE)의 처리**는 Owner 결정 D-5다(8절). 현재는 매 push마다 "막힘"이 실패 결론으로 쌓여 진짜 실패를 가린다. 추천은 활성화 전에는 배포 실행을 만들지 않는 것이다. 이 추천은 "막힘을 초록으로 바꾸는 것"이 아니다. 실행을 만들지 않고, 제품 표에 "막힘(활성화 안 됨)"으로 남긴다. 2026-12-27 결정과 충돌하지 않는다.

## 4. 제품별 현재 연결 (2026-12-28 확인, UNKNOWN 표시)

확인 방법: 로컬 clone의 `origin/dev` 또는 해당 브랜치 파일 기준(직접 확인)이다. GitHub 실행 기록은 `gh run list`와 `gh run view`로 확인했다(직접 확인). GitHub environment 승인자 설정은 403으로 확인 못 했다(UNKNOWN). AWS 함수 상태는 Ranikun Main 세션 보고다(Main 확인, 이 작성자 직접 확인 아님).

| 제품 | 구분 | dev 브랜치 배포 | main | PROD 경로 | 배포 대상 | DB·IAM·Secret·OAuth 분리 | 버전 확인 | 되돌리기 | 근거 (파일:줄, 실행 기록) |
|---|---|---|---|---|---|---|---|---|---|
| platform-services | BE (Gateway·Core) | 자동. dev push에서 `dev-ecs-release.yml` 실행 | 트리거 없음(파일 기준, 직접 확인). main 존재 여부 UNKNOWN | 없음(의도된 미구축) | DEV ECS | DEV 역할·SSM 값 사용. PROD 분리 없음 | 이미지 태그 기반. 배포 SHA 확인은 실행별 UNKNOWN | 수동 재실행(워크플로 입력 설명에 수동 재실행·롤백 명시) | `dev-ecs-release.yml` 4-5행(push dev), 188·224행(재사용 호출, 고정 `ee4c93c2`, 직접 확인). dev 최신 `3801b666`(문서 변경, 실행 52198191494 진행 중, 직접 확인). 실행 `e327cb97`(52061898335) 실패(직접 확인). Core는 DB 변경 대기로 배포 안 됨(Main 확인) |
| carelog-be | BE | 자동. `dev-release.yml` push dev | 릴리스 기준 브랜치 없음(Main 확인) | 없음 | DEV ECS(재사용) | DB 적용 SHA는 SSM `/ranikun/dev/carelog/db-applied-sha`(직접 확인: migrate-run 단계가 기록) | 재사용 워크플로 기준 UNKNOWN | 수동 재실행 | `dev-release.yml` 3-5행, 22·49·94·258행(job: test, migrate-build, migrate-run, release, 직접 확인), 262·265행(재사용 고정 `bc75d8e8`, dev·main 이력에 포함, 직접 확인). dev 최신 `fd04f77` 실행 51976204582(2026-12-26): test, migrate-build, migrate-run, release/publish, release/deploy 모두 success(직접 확인). 재사용 안의 deploy_mode 출력값은 확인 안 됨(UNKNOWN) |
| carelog-fe | FE | 자동. Workers Builds `carelog-fe-dev`가 dev push에서 빌드 | 있음(Main 확인) | PROD Worker 설정 없음(Main 확인) | DEV Worker(Cloudflare) | 분리 없음(FE는 빌드 변수로 주소 선택) | 배포된 화면 커밋 확인 절차 없음. 현재 응답 커밋 UNKNOWN | 확인 안 됨 | Main 확인 2026-12-28. dev `5285ba2f` Workers Builds 성공(2026-12-27 08:53Z). 빌드 성공만 확인, 응답 커밋 UNKNOWN |
| finance-harness-be | BE | 막힘. `dev-release.yml`이 push dev에서 실행되고 `auto-release-gate`가 활성화 변수 3개(`FINANCE_DEV_AUTO_RELEASE_ENABLED`, `FINANCE_DEV_OIDC_READY`, `FINANCE_DEV_MIGRATION_CONTRACT_READY`)를 요구한다(직접 확인) | 있음. `0c464853`(직접 확인, gh run list) | 없음 | DEV ECS(재사용) | DB 적용 SHA는 repo 변수 `DB_APPLIED_SHA_FINANCE`(직접 확인) | 확인 안 됨 | 수동 재실행 | `dev-release.yml` 23·42·68·74행(job: auto-release-gate, test, release, 직접 확인). 재사용 고정 `ee4c93c2`(platform-infra dev·main 이력에 없음, 직접 확인). 최근 실행 `1983afd`(2026-12-26) 실패(직접 확인). 호출 쪽 보완 job 없음(직접 확인). 의도된 차단 |
| finance-harness-fe | FE | 자동. Workers Builds `finance-harness-fe-dev`가 dev push에서 빌드 | 없음(Main 확인) | 없음 | DEV Worker | 분리 없음 | 확인 안 됨 | 확인 안 됨 | Main 확인. dev `0a731f87` Workers Builds 성공(2026-12-21 02:33Z). 응답 커밋 UNKNOWN |
| oh-my-ai-fe (Dev AI FE) | FE | 없음. dev 자동 배포 없음 | 있음. main 병합 = Workers Builds `devai`가 Worker 버전 등록만 함(Main 확인) | 운영 주소 `devai.ranikunlabs.com` 하나. 별도 DEV 화면 없음(Preview OFF) | Cloudflare Worker `devai`(정적 자산) | API·OAuth·MCP 주소는 코드 상수 한 벌(직접 확인: 다른 환경 주소로 빌드 불가) | 승격 전 Version ID와 Merge SHA를 사람이 기록 | 직전 Version ID 재배포(FE 문서 §4·§6, 직접 확인) | `docs/deploy/cloudflare.md` §4·§6·§8(읽기 전용 clone, 직접 확인). main `0f4112d8` Workers Builds `devai` 성공(2026-12-27 04:50Z, 버전 등록, Main 확인). dev는 main보다 뒤 8커밋(Main 확인). 현재 서비스 중인 Version·커밋은 UNKNOWN |
| oh-my-ai (Lambda Pilot) | 하네스 Lambda 시험 경로 | 없음. push 트리거 제거됨 | 해당 없음 | 없음 | Lambda `ranikun-remote-harness-pilot`(기본 이름) | `lambda-pilot` environment | 함수 Description의 SHA 확인(`lambda-pilot.sh`) | 워크플로에 rollback 입력이 있다(직접 확인. 실행 시험 없음) | `.github/workflows/remote-harness-lambda-deploy.yml` 13-15행(workflow_dispatch만, 직접 확인). `lambda-pilot.sh` 53행(직접 확인). 마지막 실행 2026-12-09(push 시절, Main 확인) |
| 공개 OAuth·MCP (oh-my-ai 경로) | 공개 Dev AI 기능 | 없음. 저장소에 실행 도구가 없고 Owner 승인 뒤 고정된 파일을 세션이 올린다(Main 확인) | 해당 없음 | 없음 | Lambda `dev-platform-oauth`, `dev-platform-mcp-resource` | 공개 Function URL은 만들지 않는 것이 의도(`OAUTH-LAMBDA.md`, 직접 확인). 외부 노출 경로는 DEV AWS 설정 | 함수에 커밋 표시 없음(Main 확인). 저장소에서 실행 중 커밋을 읽을 방법 없음 | alias 없음(Main 확인). 되돌리려면 이전 파일을 다시 올려야 함 | `server/deploy/oauth-lambda-deploy.sh`(`--enable` 있을 때만, 기본 함수 이름 `dev-platform-oauth`, 직접 확인). `OAUTH-LAMBDA.md`의 "not applied"는 현재 상태 근거로 쓰지 않는다(문서가 현재와 다를 수 있음). `dev-platform-mcp-resource`의 배포 명령은 이 저장소에서 찾지 못함(UNKNOWN). 2026-12-23 배포 두 건(Main 확인) |
| Identity Lambda `ranikun-platform-dev-identity` | 공통 로그인 | 자동 없음(Main 확인) | 해당 없음 | 없음 | Lambda(DEV) | DEV IAM은 `environments/dev`에 정의(직접 확인) | alias `live`가 version 10을 가리킨다(Main 확인). 배포 커밋은 platform-services 한 커밋으로 보고됨(Main 확인) | alias 전환(version 번호 기준, 확인 안 됨) | `environments/dev/devai-alarms`, `operator-audit`, `document-hub`에 함수 이름 있음(직접 확인). 코드 배포 경로는 이 저장소에서 찾지 못함(UNKNOWN) |
| platform-infra | 재사용 워크플로와 Terraform | 재사용 워크플로만(`workflow_call`, 직접 확인). dev-lambda-release도 `workflow_call`만 | 있음. `8eba5718`(Main 확인) | 없음 | `environments/dev`만 있다(직접 확인) | DEV 계정 한정 | Terraform 결과는 DEV 계정 한정 | UNKNOWN | `docs/decisions/0003-terraform-execution-tiers.md` §9와 머리글(Proposed, Owner 방향 승인 2026-12-21, 직접 확인). 이 문서는 이를 "platform-infra 결정 0003"으로 부른다 |

## 5. Drift(계약과 다름)와 미구현(아직 없음)

### 5.1 Drift: 지금 있는데 계약과 다른 것

| ID | 현재 상태 | 계약 | 영향 | 조치 방향 |
|---|---|---|---|---|
| D1 | platform-services와 finance-harness-be가 재사용 워크플로를 `ee4c93c2`로 고정한다. 이 커밋은 platform-infra의 dev·main 이력에 없다(직접 확인). 작업 브랜치에 있는 것으로 보고됨(Main 확인). carelog-be는 `bc75d8e8`로 고정하며 이 커밋은 dev·main 이력에 있다(직접 확인) | 호출 쪽 고정 커밋은 dev 또는 main 이력에 있는 커밋이어야 한다 | 내용은 읽을 수 있다(직접 확인). 위험: 그 커밋이 있는 작업 브랜치가 지워지면 커밋이 사라져 배포가 멈출 수 있다. 또 dev 이력의 이후 수정이 이 호출에 반영되지 않는다 | 고정 커밋을 dev 이력의 커밋으로 옮기는 PR(검수 조건은 PR 단계에서 정함) |
| D2 | 재사용 워크플로에서 DB 차단이 성공 결론으로 끝나는 경로가 있다(Main 확인, 재사용 워크플로 설명: 마이그레이션 변경 시 배포를 건너뛰고 publish만 실행). 영향 범위는 아래와 같다(직접 확인). **carelog-be**: migrate-run이 실패하면 release가 시작하지 않는다(`release` needs와 if 조건). 따라서 차단은 release 실패나 생략으로 보인다. 다만 재사용 안의 게이트가 SSM 값을 읽은 뒤 건너뛰면 release 결론은 성공이고 deploy_mode는 skipped가 된다. deploy_mode 값은 확인하지 않았다(UNKNOWN). **finance-harness-be**: 호출 쪽 보완 job이 없다(직접 확인). 재사용 안에서 차단되면 release 결론이 성공으로 보인다. **platform-services**: Main 확인으로 호출 쪽 별도 실패 job이 있다고 한다. 파일로는 확인하지 않았다 | R5: 차단은 성공 결론이 아니다 | carelog는 release가 생략되어 막힘이 보이지만, 재사용 안 건너뜀은 성공으로 보일 수 있다. finance는 차단이 성공으로 보일 수 있다 | 차단 결과를 재사용 워크플로의 출력(deploy_mode)으로 받아 호출 쪽 상태 job이 "막힘"으로 실패 처리한다 |
| D3 | finance: DB 마이그레이션 게이트가 재사용 배포 워크플로 안(publish·deploy job)에 있다(직접 확인). 호출 쪽에 DB job이 따로 없다. carelog: DB 변경 job(migrate-build, migrate-run)이 앱 배포 job(release)과 분리되어 있다(직접 확인). job, 권한, 승인 기준으로 보면 carelog는 계약과 맞는다. finance는 DB 차단이 앱 배포 job의 결과로 나타나므로 계약과 어긋난다 | R4: Migration 차단이 앱 배포 상태를 성공으로 만들지 않는다 | finance에서 DB 차단과 앱 배포 상태가 섞인다 | finance도 DB 변경 job을 앱 배포 job 앞에 분리하는 PR(D2와 같은 PR로 묶을 수 있음). carelog는 Drift에서 뺀다 |
| D4 | FE는 배포된 화면이 어떤 커밋인지 확인하는 절차가 없다 | R6 | 배포 SHA 확인 불가 | 빌드에 SHA 파일을 넣고 공개 응답에서 확인하는 절차 추가 |
| D5 | carelog-fe, finance-harness-fe는 dev 자동 빌드는 있으나 복구 절차가 없다 | R7 | 문제 시 이전 버전으로 돌아갈 방법이 문서에 없다 | 직전 Version 기록과 복구 절차 작성 |
| D6 | 공개 OAuth·MCP Lambda는 저장소의 배포 워크플로가 없다(Main 확인). 함수에 커밋 표시가 없고 alias가 없다(Main 확인). Owner 승인 뒤 고정 파일을 세션이 올렸다(Main 확인) | R1·R6·R7 | 재현할 수 없는 배포 경로. 어떤 커밋이 떠 있는지 함수에서 알 수 없다. 되돌리려면 이전 파일을 다시 올려야 한다 | 저장소에 있는 배포 워크플로로 옮기고, 함수별 커밋 표시와 version·alias를 쓴다(10.7). 현재는 Drift로만 기록 |
| D7 | Identity Lambda(`ranikun-platform-dev-identity`)도 자동 배포가 없다(Main 확인). alias `live`는 version 10을 가리킨다(Main 확인) | R1·R6 | 배포 기록과 실제 버전 대조가 Main 보고에만 있다 | 같은 방식으로 워크플로 배포와 커밋 표시를 준비 |
| D8 | oh-my-ai-fe는 main 병합이 Worker 버전 등록만 한다. dev 자동 배포가 없다(직접 확인, 문서 §6) | R1 | dev 병합만으로 DEV 화면이 바뀌지 않는다 | 현재는 의도된 수동 승격. 전환 방안은 10절 |
| D9 | 공개 Dev AI(화면·API·OAuth·MCP)가 DEV로 이름 붙은 AWS 환경을 쓴다(직접 확인: platform-infra `environments/dev`에 같은 도메인 정의) | R3(2027-03 목표) | 현재 계약에서는 허용. 실사용 데이터가 DEV에 있다 | 2027-03 전에 Owner가 D-1을 결정. 현재는 데이터 보호 규칙을 지킨다 |
| D10 | oh-my-ai-fe API·OAuth·MCP 주소가 코드 상수 한 벌이다(Main 확인, 직접 확인) | R3 | DEV 빌드를 다른 주소로 만들 수 없다 | 빌드 변수로 분리(2027-03 선행) |

### 5.2 미구현: 아직 없는 것

| ID | 없는 것 | 이유 | 단계 |
|---|---|---|---|
| N1 | PROD 환경(AWS·Cloudflare·GitHub environment), PROD 상태 저장소, PROD 역할 | 의도된 미구축. 승인 경계 | 2027-03 전 별도 승인 |
| N2 | main 대상 PROD 자동 배포와 승인 gate | PROD가 없음. environment 승인자는 403으로 확인 안 됨 | N1 뒤 |
| N3 | 배포 SHA를 정적 파일로 공개하는 FE 공통 절차 | 없음 | 2027-03 전 |
| N4 | FE 빌드에 다른 환경 주소가 섞이면 실패하는 검사 | 없음 | 2027-03 전 |
| N5 | 앱 배포·AWS Apply·DB Migration·Cutover의 분리 job(finance 포함) | platform-infra 결정 0003은 Proposed | 후속 PR |
| N6 | 복구 시험 기록(직전 승인 버전으로 실제 되돌린 기록) | 없음 | 제품별 |
| N7 | 공개 OAuth·MCP·Identity Lambda의 저장소 배포 워크플로, 함수별 커밋 표시, version·alias 사용 | 없음 | 10.7 |
| N8 | Dev AI FE dev 자동 배포(B2) | 준비 조건이 아직 채워지지 않음 | 10절 |
| N9 | carelog-be, finance-harness-fe의 release 기준 브랜치 | 없음 | 9.2절 |

## 6. 2027-03까지 단계와 승인 경계

원칙: 각 단계는 승인 전에는 시작하지 않는다. "지금"은 이 계약 문서와 설계까지다.

| 단계 | 할 일 | 승인 경계 | 상시 비용 |
|---|---|---|---|
| 0. 지금 | 이 계약 draft, 현재 상태 표, Drift 목록 | 문서 PR은 DEC-080 보고만 하는 병합 조건을 따른다 | 없음 |
| 1. DEV 정리 | D1 고정 커밋 정리, D2 차단 결과 출력과 상태 job, D3 finance DB job 분리 설계, D4 FE SHA 확인 설계, D-5(활성화 전 처리), Finance DEV 활성화 결정 | 워크플로 변경 PR은 조건에 따라 검수·Owner 확인. Finance DEV 활성화는 Owner 승인 | 없음 |
| 2. 공개 함수 정리 | D6·D7의 저장소 배포 워크플로, 함수별 커밋 표시, version·alias | 운영 설정·AWS 변경은 운영 세션 한 곳에서 Owner 승인 뒤 | 없음 |
| 3. oh-my-ai-fe 준비 | 빌드 변수 값 기록, 민감정보 검사 자동화, 자동 시험, 되돌리기 시험(10.4) | FE PR 검수. 빌드 변수 값 변경은 별도 Owner 승인 | 없음 |
| 4. Dev AI FE B2 전환 | Cloudflare Workers Builds의 deploy 명령을 dev 자동 배포로 바꾸고 자동 복구 연결(10.5) | Owner 승인(Cloudflare 설정 변경) | 없음(추가 DEV 스택 없음) |
| 5. PROD 환경 생성 | PROD AWS 계정 또는 환경, PROD DB, IAM, Secret, OAuth 등록 | 별도 Owner 승인(첫 PROD 생성). 비용 확인 필요 | 발생(UNKNOWN) |
| 6. 첫 PROD 배포 | main 기준 첫 배포, 복구 시험 | 별도 Owner 승인(첫 PROD 배포). AWS Apply가 있으면 별도 승인 | 발생(UNKNOWN) |
| 7. 정식 출시 전 전환 | D-1 결정 실행(현재 주소 이전 또는 DEV 신설), 이용자 데이터 이전 | 별도 Owner 승인(Cutover). DB 변경은 별도 Gate | 발생(UNKNOWN) |

## 7. 되돌리기 절차 요건

전제: **DB는 되돌리지 않는다.** 되돌릴 때는 앱 버전만 바꾼다. 데이터 되돌리기는 별도 절차다.

앱만 되돌릴 때의 호환 조건:

- 되돌릴 앱 버전은 현재 DB 스키마와 함께 동작해야 한다(이전 버전 호환).
- 파괴적 DB 변경(열 삭제, 타입 변경)은 두 단계로 나눈다. 먼저 호환 추가, 나중에 제거(expand-contract).
- 마이그레이션이 이미 적용된 뒤에는 앱 버전 복구가 안전한지 제품별로 확인한다.
- FE와 BE가 함께 바뀌면 복구 순서를 정한다. Dev AI FE 문서 §4의 순서를 따른다: 웹을 먼저 되돌리고 서버를 나중에 되돌린다. 서버를 먼저 되돌리면 새 웹의 로그인과 가입이 실패할 수 있다.
- 복구 전에 되돌릴 대상(Version ID, 이미지 digest, Lambda alias 대상 version)을 기록한다. alias가 없는 함수는 이전 파일을 다시 올려야 하므로 복구 시간이 길다(Drift D6).
- 복구 뒤에는 배포 SHA 또는 Version을 다시 확인한다(R6).

## 8. Owner 결정 필요 항목

### D-1. Dev AI처럼 공개된 제품을 DEV 환경에서 언제 어떻게 PROD로 옮길지 (2027-03 전에 결정)

- 질문: 현재 공개 주소(`devai`, `api`·`oauth`·`mcp`)와 이용자 데이터를 PROD로 삼을지, DEV로 삼고 PROD를 새 주소로 만들지.
- **추천 1개: 현재 공개 주소와 데이터를 PROD로 삼고, DEV를 새로 만든다.** 이유: OAuth issuer, Google 등록, Claude 연결이 그대로 유지된다. 이용자가 다시 연결할 필요가 없다. 이 결정이 나면 현재 Dev AI FE Worker의 소스는 main과 승인 기반 배포로 되돌리고, DEV Worker를 새로 만든다.
- 버리는 것: 새 DEV 스택이 생긴다. 상시 비용은 **UNKNOWN**이다. 새 DEV가 Lambda·DynamoDB 중심이면 작을 수 있으나 측정하지 않았다. 확인 방법: 새 DEV 리소스 목록을 만들고, 요금 추정 도구로 상시 항목과 요청 기반 항목을 나눠 측정한다. DEV 전용 인증 어댑터를 PROD에서 쓰지 않는다는 경계와 충돌하는지도 먼저 확인해야 한다(Ranikun Main 확인 필요).
- 반대안(현재 주소를 DEV로 유지, PROD는 새 주소): 이용자가 새 주소로 다시 연결해야 한다. 현재 구조가 계속된다.

### D-2. DEV와 PROD의 AWS 계정을 나눌지

- **추천 1개: 계정을 나눈다.** 이유: IAM, Secret, 데이터 접근 경계가 계정 단위로 가장 확실하게 나뉜다. 실수로 PROD를 바꾸는 위험이 줄어든다.
- 버리는 것: 교차 역할과 관리 지점이 늘어난다. 리소스 요금은 별도이며 금액은 UNKNOWN이다.

### D-3. DB_APPLIED_SHA 수동 변수 방식을 유지할지

- 현재: carelog는 SSM 파라미터(직접 확인), finance는 repo 변수 `DB_APPLIED_SHA_FINANCE`(직접 확인)를 쓴다. 재사용 워크플로는 SSM을 우선한다(RPL-387, 직접 확인).
- **추천 1개: SSM 방식으로 통일하고, 수동 repo 변수는 전환 뒤 지운다.** 이유: 사람이 변수 한 줄을 고치다가 생기는 실수를 막는다. 쓰기와 읽기가 같은 기록을 본다.
- 버리는 것: finance 설정을 바꾸는 작업이 필요하다. 전환 중에는 두 값이 어긋날 수 있으므로 한 번에 맞춘다.

### D-4. oh-my-ai-fe dev → DEV 자동 배포(B2) 전환 승인

- 현재 Owner가 정한 단계는 "DEV만 운영, dev → DEV FE·BE 자동 배포"다. 그래서 B2 전환은 D-1을 기다리지 않는다.
- **추천 1개: 10.4의 준비 조건을 모두 채운 뒤 Owner 승인으로 B2를 켠다.** 준비 조건: 자동 시험, 배포 뒤 화면 확인, 되돌리기 1회 시험, 현재 빌드 변수 값 기록, 배포 커밋 표시. 그 전까지는 C(등록만, 수동 승격)를 유지한다.
- 버리는 것: 준비가 끝나기 전에는 dev 자동 배포가 늦다. 대신 공개 화면이 검증되지 않은 상태로 바뀌는 일을 막는다.

### D-5. 활성화 전 제품(Finance BE)의 실행 처리

- 현재: 활성화 변수가 꺼진 동안 매 dev push마다 실행이 실패로 쌓인다(직접 확인: 최근 실행 여러 건 실패). 진짜 실패를 가린다.
- 추천 1개: **활성화 전에는 배포 실행 자체를 만들지 않는다.** 워크플로 조건에 활성화 변수를 넣고, 시험은 PR 검사로 돌린다. 제품 표와 상태 표에는 "막힘(활성화 안 됨)"으로 남긴다.
- 대안 B: 시험만 돌리고 마지막 단계를 "취소" 결론으로 끝낸다. 취소가 사람의 취소와 섞이므로 비추천.
- 버리는 것(추천의 트레이드오프): 실행 기록이 없어 막힘은 문서 표로만 보인다. 실행 목록에서 활성화 상태를 바로 보기 어렵다.
- 2026-12-27 결정과의 관계: 막힘을 초록으로 바꾸지 않는다. 실행을 만들지 않을 뿐이다. 이 점을 Owner가 확인해야 한다.

## 9. Ranikun Main과 조율할 FE 항목 (미확인)

이 절은 Ranikun Main 세션이 준 정보다. 이 문서가 확인한 것이 아니므로 미확인으로 둔다.

1. oh-my-ai-fe API·OAuth·MCP 주소를 빌드 변수로 바꾸는 작업(N4 선행). 코드 상수 확인은 이 문서가 했다(직접 확인).
2. 2027-03 목표 구조: FE Worker를 DEV와 PROD로 나누고, 빌드에 다른 환경 주소가 섞이면 실패하게 한다. 배포 커밋 SHA를 정적 파일로 공개한다(모든 FE 공통). 복구는 직전 Version 재배포. PROD Worker는 지금 만들지 않는다.
3. 관련 티켓: RPL-251, RPL-459, RPL-545, RPL-647. RPL-264는 DEC-084와 충돌 가능성이 있는지 확인해야 한다(UNKNOWN).
4. 공개 사용자 화면의 dev 병합 위험: Ranikun Main과 Owner가 함께 판단한다.

### 9.1 carelog-fe와 finance-harness-fe 확인 필요

- carelog-fe: PROD Worker 설정 없음(Main 확인). main 기준 릴리스 정책 확인 필요(UNKNOWN).
- finance-harness-fe: main 없음(Main 확인). 릴리스 기준 브랜치 없음.

### 9.2 release 기준 브랜치 만들기 절차 (설계만)

- carelog-be, finance-harness-fe에는 릴리스 기준 브랜치가 없다. 단 finance-harness-be에는 main이 있다(직접 확인, `0c464853`).
- 만드는 절차(carelog-be, finance-harness-fe 공통):
  1. Owner가 브랜치 만들기를 승인한다.
  2. 승인된 `origin/dev` 커밋에서 `main`을 만든다. push는 승인 뒤에만 한다.
  3. main 보호 규칙은 운영 세션이 설정한다(Owner 별도 승인).
  4. PROD 배포 워크플로는 아직 만들지 않는다.
- finance-harness-fe: Cloudflare PROD Worker 연결은 단계 5 승인 뒤에만 한다.

## 10. Dev AI FE(oh-my-ai-fe) dev → DEV 자동 배포 전환 설계와 공개 OAuth·MCP 전환

### 10.1 현재 상태

- main 병합 → Workers Builds `devai`가 Worker 버전을 등록한다. 운영 주소는 바뀌지 않는다(Main 확인, 문서 §6 직접 확인).
- Owner가 승인한 Version ID를 수동으로 승격한다. Merge SHA와 Version ID를 기록하고, 필요하면 직전 Version을 다시 배포한다.
- 사전 검사: 배포 전 민감정보 검사가 실제 dist 기준으로 돌아간다(FE 문서 §7, 직접 확인).
- 빌드 변수 스위치: 가입 열림, Google 버튼, 비밀번호 재설정 3개. 현재 값은 **UNKNOWN**이다(이 작성자는 확인하지 않았다). 공개 화면이 이미 가입과 Google을 열어 둔 상태일 수 있다.

### 10.2 위험을 숨기지 않고 적는다

- dev 병합이 자동 배포되면 **공개 사용자가 보는 화면에 dev 병합이 바로 나간다.** 지금 구조와 다른 큰 변화다.
- 자동 배포가 빌드 변수 값을 바꾸면 실제 이용자의 가입과 로그인이 막힐 수 있다. 그래서 자동 배포는 현재 공개 중인 버전의 빌드 변수 값을 그대로 이어받아야 한다.
- dev에 아직 검증되지 않은 화면이나 서버 필드를 쓰는 빌드가 들어가면 바로 이용자에게 보인다.

### 10.3 대안 비교

| 안 | 내용 | 장점 | 단점 | 상시 비용 |
|---|---|---|---|---|
| A | D-1에서 DEV를 새로 만들고, dev push를 새 DEV Worker와 DEV 주소로 자동 배포 | 공개 화면과 DEV가 분리된다. 위험이 가장 낮다 | DEV 스택과 주소가 새로 생긴다 | UNKNOWN(측정 안 함) |
| B2 | 현재 공개 주소를 DEV로 유지. dev push가 자동 시험을 통과한 빌드를 배포하고, 현재 빌드 변수 값을 그대로 이어받는다. 배포 직후 화면 확인이 실패하면 직전 Version으로 자동 복구 | 추가 상시 비용 없음. Owner 목표 "dev → DEV 자동 배포"에 맞는다 | 공개 화면에 dev 병합이 바로 나간다. 자동 복구 자체가 실패하거나 오탐할 수 있다. 확인 항목을 잘못 고르면 정상 배포를 되돌린다 | 없음 |
| C | 지금처럼 등록만 하고 승격은 수동 유지 | 위험 가장 낮다. 변화 없음 | "dev → DEV 자동 배포" 목표를 충족하지 않는다 | 없음 |

**추천 1개: C를 유지하다가 10.4의 준비 조건을 모두 채운 뒤 Owner 승인으로 B2를 켠다.** 이유: B2는 목표에 가장 가깝고 추가 상시 비용이 없다. 버리는 것: 준비가 끝나기 전까지 자동화가 늦다. 감수하는 것: 공개 화면에 dev 병합이 바로 나간다는 위험. 이 위험은 10.4의 장치로 줄인다. 장치가 하나라도 없으면 B2를 켜지 않는다.

### 10.4 B2 전환 준비 조건과 장치

- **현재 빌드 변수 값 기록(필수)**: 자동 배포는 지금 공개 중인 버전의 빌드 변수 값을 그대로 이어받는다. 값의 변경은 별도 Owner 승인이다. 전환 전에 현재 값을 확인해 기록한다. 확인하지 못하면 전환하지 않는다.
- **서버 지원 확인(장치)**: 서버가 새 필드를 먼저 받아야 하는 변경은 자동 배포에서 막는다. 배포 전에 서버가 그 필드를 지원하는지 확인하고, 지원하지 않으면 자동 배포를 멈춘다. 서버 자동 배포 자체가 전환의 선행 조건은 아니다.
- **빌드 스위치 값 고정**: 자동 배포는 스위치 값을 바꾸지 않는다. 스위치를 바꾸는 빌드는 자동 배포가 아니라 Owner가 승인하는 수동 승격으로만 나간다.
- **민감정보 검사**: Workers Builds 단계에서 실패하면 버전 등록을 하지 않는다. 검사 결과를 빌드 로그에 남긴다.
- **자동 시험**: 배포 전 자동 시험(로그인·연결 화면 시험, 가짜 API)을 통과해야 배포한다.
- **배포 직후 화면 확인**: 공개 응답에서 가입·로그인·연결 안내가 이전 버전과 같은 상태인지 확인한다. 배포 SHA 파일(N3)과 Merge SHA를 맞춘다. 맞지 않거나 확인이 실패하면 직전 Version으로 자동 복구하고, 복구도 기록한다.
- **Version ID와 Merge SHA 기록**: Workers Builds가 Version ID를 출력하지 않으면 UNKNOWN이고, 이 경우 B2를 켜지 않는다.
- **되돌리기 시험(필수)**: 전환 전에 직전 Version 재배포를 한 번 실제로 해 본다.

### 10.5 전환 순서와 단계별 승인

| 순서 | 할 일 | 승인 |
|---|---|---|
| 1 | 현재 빌드 변수 값 확인과 기록, 되돌리기 시험 | Owner가 값 확인을 승인. 값 변경은 별도 승인 |
| 2 | 자동 시험, 민감정보 검사 자동화, 서버 지원 확인 장치를 담은 FE PR | FE PR 검수 |
| 3 | Cloudflare Workers Builds의 deploy 명령을 dev 자동 배포로 바꾸고 자동 복구 연결 | Owner 별도 승인(Cloudflare 설정 변경) |
| 4 | 첫 자동 배포와 자동 복구 시험 | Owner 별도 승인 |

### 10.6 실패 시 되돌리기

- 자동 배포 뒤 문제가 보이면 직전 Version ID를 다시 배포한다(B2는 자동으로).
- 서버와 화면이 함께 바뀐 경우 웹을 먼저, 서버를 나중에 되돌린다(7절).
- 되돌린 뒤 Version ID와 실패 원인을 기록한다.

### 10.7 공개 OAuth·MCP·Identity Lambda 전환 (설계)

- 현재: 고정 파일을 세션이 올린다(Main 확인). 함수에 커밋 표시가 없다. OAuth·MCP는 alias가 없다(Main 확인).
- 목표: 저장소에 있는 배포 워크플로로 옮긴다. 배포마다 커밋을 함수 설명 또는 태그에 쓴다. version을 만들고 alias(예: `live`)로 가리킨다. 되돌리기는 alias를 이전 version으로 바꾼다.
- 추천 1개: 2단계로 한다. (1) Identity처럼 이미 alias가 있는 함수 방식을 OAuth·MCP에 맞춘다. (2) 워크플로 배포 전까지 수동 파일 올리기는 Owner 승인 건별로 한다. 버리는 것: 첫 단계에서 자동 배포를 켜지 않는다.
- 승인 경계: 워크플로 추가 PR은 검수, 실제 함수 배포는 Owner 승인, 운영 설정 변경은 운영 세션 한 곳.

## 11. 이 문서가 하지 않은 것 (NOT_RUN과 UNKNOWN)

- Cloudflare 대시보드, GitHub environment 승인자, AWS 함수 상태: 직접 확인하지 않았다. GitHub environment 승인자는 403으로 확인 못 했다(UNKNOWN). AWS 함수 상태는 Ranikun Main 세션 보고다.
- 배포된 화면이 실제 어떤 커밋인지와 현재 빌드 변수 값: 확인하지 않았다(UNKNOWN).
- 공개 OAuth·MCP·Identity의 실제 배포 명령과 코드 배포 경로: 이 저장소에서 찾지 못했다(UNKNOWN).
- platform-services 호출 쪽 보완 job 파일: 확인하지 않았다(Main 확인값만 있음).
- 재사용 워크플로 안의 deploy_mode 출력값: 확인하지 않았다(UNKNOWN).
- 배포 시험과 복구 시험: 실행하지 않았다(NOT_RUN).
- PROD 생성, AWS Apply, Cloudflare 배포 연결 변경, main 승격: 실행하지 않았다(승인 없음).
- 독립 Review: NOT_RUN(Writer 자체 점검만 함).
