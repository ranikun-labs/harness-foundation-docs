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

- 두 단계를 따로 적는다.
  - **현재 계약(Open Beta, 2026-12-28 기준)**: DEV 서버만 운영한다. Owner가 정한 현재 단계는 "DEV만 운영, dev → DEV FE·BE 자동 배포"다. `main`은 릴리스 기준으로만 쓴다.
  - **2027-03 목표 계약(정식 출시)**: `dev` → DEV 자동 배포, `main` → PROD 관리자 승인 후 자동 배포. DEV와 PROD는 환경·DB·IAM·Secret·OAuth가 완전히 나뉜다.
- PROD 환경이 아직 없는 것은 Drift가 아니라 **의도된 미구축**이다. 이 문서는 PROD를 만들지 않는다.
- 이 문서는 계약과 설계만 다룬다. PROD 생성, Cloudflare 배포 연결 변경, AWS Apply, 첫 PROD 배포는 별도 Owner 승인 경계 안에 둔다.
- 상태는 **draft, 발효 전**이다. 이 문서의 병합은 계약을 발효시키지 않는다(DEC-179). 발효 승인은 별도다.
- 출처 표기: "직접 확인"은 이 작성자가 파일이나 GitHub 기록으로 본 값이다. "Main 확인"은 Ranikun Main 세션이 보고한 값이다. 확인 못 한 항목은 UNKNOWN이다.

## 2. 공통 규칙 7개 (Owner 원문 2026-12-28)

Owner 원문: "dev → DEV 자동 CI/CD / main → PROD 관리자 승인 후 자동 CI/CD / DEV/PROD 환경·DB·IAM·Secret·OAuth 완전 분리 / 애플리케이션 배포와 AWS Apply·DB Migration·데이터 Cutover 분리 / 성공·실패·차단·건너뜀 상태 명확히 구분 / 배포 SHA 및 실제 실행 버전 확인 / 승인된 이전 버전으로 복구 가능."

| # | 규칙 | 확인 가능한 조건 | 현재(Open Beta) 상태 | 2027-03 목표 |
|---|---|---|---|---|
| R1 | dev → DEV 자동 배포 | dev push의 같은 커밋에 대해 테스트가 통과하고, 배포 job이 DEV 대상으로만 실행된다 | BE: carelog·platform-services·finance는 dev push로 재사용 배포 워크플로를 호출한다(직접 확인). finance는 활성화 조건에서 막힌다. 공개 OAuth·MCP·Identity Lambda는 자동 배포가 없다(Main 확인). FE: carelog-fe-dev, finance-harness-fe-dev는 Workers Builds가 dev push에서 빌드한다(Main 확인). oh-my-ai-fe는 dev 자동 배포가 없다 | 모든 제품 FE·BE가 dev push → DEV 자동 배포 |
| R2 | main → PROD 관리자 승인 후 자동 배포 | PROD 대상 job은 main 기준이고 GitHub environment 승인 뒤에만 실행된다 | PROD 없음(의도된 미구축). oh-my-ai-fe는 main 병합이 Worker 버전 등록만 하고, 운영 반영은 Owner가 승인한 Version ID를 수동 승격한다(직접 확인) | PROD 생성 뒤 main 대상 자동 배포 + 승인 gate |
| R3 | DEV/PROD 완전 분리 | 환경, DB, IAM 역할, Secret, OAuth 등록 값이 서로 공유되지 않는다. 판정은 아래 M4 기준을 따른다 | DEV만 있다. 공개 Dev AI 도메인(`api`·`oauth`·`mcp.devai.ranikunlabs.com`)은 DEV로 이름 붙은 AWS 환경을 쓴다(직접 확인: platform-infra `environments/dev`). 실사용 데이터가 있으므로 8절 D-3의 PROD 취급 기준을 따른다 | DEV와 PROD를 별도 AWS 환경으로 나눈다(계정 분리 여부는 D-2) |
| R4 | 앱 배포 ↔ AWS Apply ↔ DB Migration ↔ 데이터 Cutover 분리 | 앱 배포 job이 Terraform Apply나 Migration 결과와 독립된 상태를 가진다. Migration 차단이 앱 배포 결과를 성공으로 만들지 않는다 | carelog: DB 변경 job(migrate-build, migrate-run)이 앱 배포 job(release)과 분리되어 있다(직접 확인). finance: DB 게이트가 재사용 배포 워크플로의 deploy job 안에 있다(직접 확인). Terraform은 DEV 계정 한정이며 자동 Apply는 platform-infra 결정 0003(Proposed)이다 | 세 단계를 별도 job·별도 상태로 분리. Cutover는 별도 승인 |
| R5 | 상태 명확 구분 | 상태는 3절의 이름과 GitHub 결론 값으로만 쓴다. 차단과 확인 안 됨은 성공 결론으로 끝나지 않는다 | 미통일. 재사용 워크플로의 차단 경로 중 일부가 성공 결론으로 끝난다(Drift D2). 등록만 된 배포를 배포됨으로 세는 코드가 있다(Drift D11) | 3절 상태를 모든 제품 요약에 같은 이름으로 표시 |
| R6 | 배포 SHA와 실제 실행 버전 확인 | 배포 기록에 Git SHA, 이미지 digest 또는 Version ID가 남고, 공개 응답이 같은 SHA인지 확인한다 | BE: 이미지 태그는 테스트 SHA 기반이다(직접 확인). Lambda pilot은 함수 Description의 SHA를 확인한다(직접 확인). 공개 OAuth·MCP·Identity 함수는 커밋 표시가 없다(Main 확인, Drift D6). FE: 배포된 화면의 커밋을 확인하는 절차가 없다(Drift D4) | 모든 제품이 배포 SHA를 기록하고 공개 응답에서 같은 SHA를 확인한다 |
| R7 | 승인된 이전 버전으로 복구 | 되돌릴 대상(Version, 이미지, alias)을 미리 기록하고 복구 실행 기록을 남긴다. DB는 되돌리지 않는다(7절) | BE: ECS 재사용 워크플로는 수동 재실행으로 되돌린다(직접 확인). Lambda 되돌리기는 platform-infra 재사용 워크플로의 rollback 입력이다(직접 확인). 공개 OAuth·MCP는 alias가 없어 이전 파일을 다시 올려야 한다(Main 확인). FE: oh-my-ai-fe만 직전 Version 재배포 절차가 있다(직접 확인). carelog-fe·finance-harness-fe 복구 절차는 없다 | 모든 FE·BE에 직전 승인 버전 복구 절차와 시험 기록 |

## 3. 상태 이름 (8개 + 변경 없음)

GitHub Actions 실행 결론 값은 `success`, `failure`, `cancelled`, `skipped`, `neutral`, `timed_out`, `action_required`, `stale`이다. 노랑 결론은 없다. 그래서 상태는 **GitHub 결론 + 요약 문구**로 표시한다. 요약 문구는 상태 이름으로 시작한다.

| 상태 | 뜻 | 실행이 이 상태로 끝날 때 쓰는 결론 | 요약 문구 예 |
|---|---|---|---|
| 배포됨 | 이 실행이 배포한 SHA가 서비스에 반영되고 확인됐다 | success | "배포됨: SHA ○○ 확인" |
| 이미 배포됨 | 같은 SHA가 이미 반영돼 있고 확인됐다 | success | "이미 배포됨: SHA ○○" |
| 막힘 | 승인, 활성화 변수, DB 게이트, 설정 때문에 배포 전에 멈췄다 | failure. job 이름과 요약에 "막힘: 조건 ○○" | "막힘: 활성화 안 됨" |
| 확인 안 됨 | 배포했을 수 있으나 버전이나 응답을 확인하지 못했다. 등록만 되고 확인이 없는 경우 포함 | failure | "확인 안 됨: 응답 SHA 미확인" |
| 실패 | 실행 중 오류가 났다 | failure | "실패: 단계 ○○" |
| 취소 | 사람이나 동시성 규칙이 실행을 멈췄다. 배포 단계가 시작된 뒤 취소되면 일부 반영이 있을 수 있으므로 "확인 안 됨"을 함께 적는다 | cancelled | "취소: 사유 ○○" |
| 게시만 함 | 이미지·아티팩트·Worker 버전만 만들었고 서비스 반영은 없다 | 자동 실행이면 failure. 사람이 게시만 요청한 실행이면 success | "게시만 함: 서비스 반영 안 됨" |
| 건너뜀(대체됨) | 옛 실행이 아니라 그 뒤 실행이 같은 서비스를 배포해 "배포됨"이 확인된 뒤에만, 옛 실행 요약에 "대체됨"을 붙인다. 옛 실행의 결론은 자기 결과로 정한다 | success(확인 뒤에만) | "건너뜀: 실행 ○○이 배포함(배포됨 확인)" |
| 변경 없음(별도) | 마지막으로 확인된 배포 이후 이 서비스에 영향을 주는 변경이 없음이 실행 안에서 증명된 경우만 | skipped | "변경 없음: 마지막 배포 SHA ○○" |

규칙:

- 막힘과 확인 안 됨은 success로 끝나지 않는다. 2026-12-27 Owner 결정이다.
- 옛 실행은 자기 배포 결과만 쓴다. 옛 실행이 끝날 때 새 실행의 결과는 알 수 없다(동시 실행 취소가 꺼져 있다). 자기 결과를 증명하지 못하면 "확인 안 됨"이다.
- 최신 배포 상태는 실행 결론이 아니라 제품 표의 "마지막 확인 배포 SHA"로 본다.
- "게시만 함"(예: Workers 버전 등록)은 "배포됨"이 아니다. 운영 반영은 승격 기록으로 따로 확인한다.
- 활성화 전 제품(finance BE)의 처리는 Owner 결정 D-5다(8절).

### 3.1 상태 이름 대응표 (현재 구현과 계약)

| 계약 상태 | ps-status.py 값(직접 확인) | infra-lambda deploy_state(직접 확인) | 현재 차이 |
|---|---|---|---|
| 배포됨 | "배포됨" | deployed | woken·dormant도 "배포됨 (woken/dormant)"으로 센다(D11) |
| 이미 배포됨 | 없음 | already_deployed | 같음 |
| 건너뜀(대체됨) | "건너뜀" | superseded | 조건이 "끝 커밋이 다르다"뿐이다(D10) |
| 변경 없음 | "건너뜀"(plan=false) | 없음 | 계약에 없는 값을 건너뜀으로 쓴다(D10) |
| 막힘 | 없음 | skipped_db_migration | ps-status에는 막힘이 없다 |
| 확인 안 됨 | core-unknown, gateway-unknown job | 없음 | 계약과 이름이 맞다 |
| 실패 | job failure | failed(결론) | 같음 |
| 취소 | cancelled | 없음 | 같음 |
| 게시만 함 | dormant 등록 | 없음 | dormant를 배포됨으로 센다(D11) |

## 4. 제품별 현재 연결 (2026-12-28 확인)

| 제품 | dev 배포 | 기준 브랜치 | PROD 경로 | 배포 대상 | 데이터·IAM·Secret·OAuth 분리 | 버전 확인 | 되돌리기 | 근거 |
|---|---|---|---|---|---|---|---|---|
| platform-services | 자동. dev push → `dev-ecs-release.yml`(직접 확인) | main 있음 여부 UNKNOWN | 없음(의도된 미구축) | DEV ECS(재사용, 고정 `ee4c93c2`, 직접 확인: platform-infra dev·main 이력에 없음) | DEV 역할·SSM 사용. PROD 분리 없음 | 이미지 태그 기반. 실행별 배포 SHA 확인은 status job 기준(직접 확인: core-blocked, core-unknown, gateway-unknown job 존재) | 수동 재실행(직접 확인) | `dev-ecs-release.yml` 4-5행, 24·176·214·241·287·303·317행. dev 최신 `3801b666`(문서 변경, 실행 52198191494 진행 중, 직접 확인). 실행 `e327cb97` 실패(직접 확인, Main 확인 내용: Core는 DB 변경 대기) |
| carelog-be | 자동. `dev-release.yml` push dev(직접 확인) | 릴리스 기준 브랜치 없음(Main 확인) | 없음 | DEV ECS(재사용, 고정 `bc75d8e8`, dev·main 이력에 있음, 직접 확인) | DB 적용 SHA는 SSM 파라미터(직접 확인) | 재사용 워크플로 기준 UNKNOWN | 수동 재실행 | `dev-release.yml` 22·49·94·258행(job), 262·265행(고정). 최신 dev `fd04f77` 실행 51976204582: test, migrate-build, migrate-run, release/publish, release/deploy 모두 success(직접 확인). deploy_mode 값은 UNKNOWN |
| carelog-fe | 자동. Workers Builds `carelog-fe-dev`(Main 확인) | main 있음(Main 확인) | PROD Worker 없음(Main 확인) | DEV Worker | 분리 없음(FE는 빌드 변수로 주소 선택) | 배포된 화면 커밋 확인 절차 없음. 응답 커밋 UNKNOWN | 확인 안 됨 | dev `5285ba2f` Workers Builds 성공(2026-12-27 08:53Z, Main 확인). 빌드 성공만 확인 |
| finance-harness-be | 막힘. `dev-release.yml`의 `auto-release-gate`가 활성화 변수 3개를 요구한다(직접 확인) | main 있음(`0c464853`, 직접 확인) | 없음 | DEV ECS(재사용, 고정 `ee4c93c2`, 직접 확인). 이 고정에는 SSM 입력이 없다(직접 확인) | DB 적용 SHA는 repo 변수 `DB_APPLIED_SHA_FINANCE`(직접 확인) | 확인 안 됨 | 수동 재실행 | `dev-release.yml` 23·42·68·74행. 최근 실행 `1983afd`(2026-12-26) 실패(직접 확인). 호출 쪽 보완 job 없음(직접 확인). 막힘이 실패 결론으로 보인다 |
| finance-harness-fe | 자동. Workers Builds `finance-harness-fe-dev`(Main 확인) | **main 없음. 기본 브랜치는 `master`**(직접 확인: `git ls-remote`, dev `0a731f87`, master `db97f7f3`, 원격 브랜치 110개) | 없음 | DEV Worker | 분리 없음 | 확인 안 됨 | 확인 안 됨 | dev `0a731f87` Workers Builds 성공(2026-12-21 02:33Z, Main 확인) |
| oh-my-ai-fe (Dev AI FE) | 없음 | main 있음. main 병합 = Workers Builds `devai`가 버전 등록만 함(직접 확인: 문서 §6) | 운영 주소 `devai.ranikunlabs.com` 하나. 별도 DEV 화면 없음(직접 확인) | Cloudflare Worker `devai`(정적 자산) | API·OAuth·MCP 주소는 코드 상수 한 벌(직접 확인) | 승격 전 Version ID와 Merge SHA를 사람이 기록(직접 확인) | 직전 Version ID 재배포(직접 확인) | main `0f4112d8` 버전 등록 성공(2026-12-27 04:50Z, Main 확인). dev는 main보다 뒤 8커밋(Main 확인). 서비스 중인 Version·커밋은 UNKNOWN |
| oh-my-ai Lambda Pilot | 없음. workflow_dispatch만(직접 확인: `remote-harness-lambda-deploy.yml` 13-15행) | 해당 없음 | 없음 | Lambda `ranikun-remote-harness-pilot` | `lambda-pilot` environment(직접 확인) | 함수 Description의 SHA(직접 확인: `lambda-pilot.sh` 53행) | 이 워크플로 입력은 status·deploy·stop·resume뿐이다. rollback 없음(직접 확인) | 마지막 실행 2026-12-09(push 시절, Main 확인) |
| 공개 OAuth·MCP | 없음. 사람이 올린다(Main 확인) | 해당 없음 | 없음 | Lambda `dev-platform-oauth`, `dev-platform-mcp-resource` | 공개 Function URL을 만들지 않는 것이 의도(직접 확인: `OAUTH-LAMBDA.md`) | 함수에 커밋 표시 없음(Main 확인) | alias 없음. 이전 파일을 다시 올려야 함(Main 확인) | `OAUTH-LAMBDA.md`의 "not applied"는 현재 상태 근거로 쓰지 않는다. `dev-platform-mcp-resource`의 배포 명령은 이 저장소에서 찾지 못함(UNKNOWN) |
| Identity Lambda | 없음(Main 확인) | 해당 없음 | 없음 | Lambda(DEV) | DEV IAM 정의는 `environments/dev`(직접 확인) | alias `live` → version 10(Main 확인) | alias 전환(확인 안 됨) | 코드 배포 경로는 이 저장소에서 찾지 못함(UNKNOWN) |
| platform-infra | 재사용 워크플로만(`workflow_call`, 직접 확인). dev-lambda-release는 호출 쪽 근거 없음 | main 있음(`8eba5718`, Main 확인) | 없음 | `environments/dev`만 있다(직접 확인) | DEV 계정 한정 | Terraform 결과 DEV 한정 | UNKNOWN | `docs/decisions/0003-terraform-execution-tiers.md`(Proposed, 직접 확인) |

## 5. Drift(계약과 다름)와 미구현(아직 없음)

### 5.1 Drift

| ID | 현재 상태 | 계약 | 영향 | 조치 방향 |
|---|---|---|---|---|
| D1 | platform-services와 finance-harness-be의 고정 커밋 `ee4c93c2`는 platform-infra dev·main 이력에 없다(직접 확인). 작업 브랜치에 있다고 보고됨(Main 확인). carelog-be의 `bc75d8e8`은 이력에 있다(직접 확인) | 호출 쪽 고정 커밋은 dev 또는 main 이력에 있어야 한다 | 내용은 읽을 수 있다. 위험: 작업 브랜치가 지워지면 커밋이 사라져 배포가 멈출 수 있다. dev 이후 수정이 호출에 반영되지 않는다 | 고정 커밋을 dev 이력 커밋으로 옮기는 PR. D-3보다 먼저 한다(finance는 SSM 입력이 없다) |
| D2 | 재사용 워크플로에서 DB 차단이 성공 결론으로 끝나는 경로가 있다(직접 확인: 재사용 워크플로 설명은 마이그레이션 변경 시 배포를 건너뛰고 publish만 한다). **carelog**: migrate-run이 실패하면 release가 시작하지 않는다(직접 확인). 재사용 안의 게이트가 건너뛰면 release 결론은 success일 수 있다(deploy_mode는 UNKNOWN). **finance**: 호출 쪽 보완 job이 없다(직접 확인). 차단이 success로 보일 수 있다. **platform-services**: 호출 쪽에 core-blocked·core-unknown·gateway-unknown job이 있다(직접 확인). 이 job이 차단을 실패로 만드는지는 실행 기록으로 확인하지 않았다 | R5: 차단은 success가 아니다 | finance에서 차단이 성공으로 보인다. carelog는 차단 경로에 따라 다르다 | 재사용 워크플로의 deploy_mode 출력을 받아 호출 쪽 상태 job이 "막힘"으로 실패 처리한다 |
| D3 | finance: DB 게이트가 재사용 워크플로의 deploy job 안에 있다(직접 확인: `infra-ecs-ee4c` 173행). 호출 쪽에 DB job이 없다. carelog: DB job이 release와 분리되어 있다. carelog는 계약과 맞다(Drift에서 뺀다) | R4 | finance에서 DB 차단과 앱 배포 결과가 섞인다 | finance도 DB 변경 job을 앱 배포 job 앞에 분리한다(D2와 같은 PR) |
| D4 | FE는 배포된 화면의 커밋을 확인하는 절차가 없다 | R6 | 배포 SHA 확인 불가 | 빌드에 SHA 파일을 넣고 공개 응답에서 확인하는 절차 추가 |
| D5 | carelog-fe, finance-harness-fe는 dev 자동 빌드는 있으나 복구 절차가 없다 | R7 | 문제 시 이전 버전으로 돌아갈 방법이 없다 | 직전 Version 기록과 복구 절차 작성 |
| D6 | 공개 OAuth·MCP Lambda는 저장소 배포 워크플로가 없다. 커밋 표시와 alias가 없다(Main 확인) | R1·R6·R7 | 재현할 수 없는 배포 경로. 되돌리려면 이전 파일을 다시 올려야 한다 | 저장소 배포 워크플로, 함수별 커밋 표시, version·alias(10.7) |
| D7 | Identity Lambda도 자동 배포가 없다. alias 대상은 Main 확인뿐이다 | R1·R6 | 배포 기록과 실제 버전 대조가 Main 보고에만 있다 | 같은 방식으로 준비 |
| D8 | oh-my-ai-fe는 main 병합이 버전 등록만 한다. dev 자동 배포가 없다(직접 확인) | R1 | dev 병합만으로 DEV 화면이 바뀌지 않는다 | 현재는 의도된 수동 승격. 전환은 10절 |
| D9 | 공개 Dev AI가 DEV로 이름 붙은 AWS 환경을 쓴다(직접 확인) | R3 | 실사용 데이터가 DEV에 있다 | 8절 D-1·D-3 |
| D10 | ps-status.py의 "건너뜀"은 "끝 커밋이 다르다"만 보고, plan=false도 "건너뜀"으로 쓴다(Main 확인: dev_release_plan.py 기준). Core는 항상 배포 대상이고, Gateway는 마지막 기록된 배포와 비교한다. 그래서 Core 누락은 현재 코드에서 성립하지 않는다. 다만 상태 판정은 "끝 커밋이 다르다"에 기대고 있다 | M1 기준: 건너뜀은 확인된 대체여야 한다 | 계약의 "건너뜀"과 "변경 없음"이 섞인다 | 코드 수정은 이 PR 범위 밖. 별도 PR로 판정을 계약 상태에 맞춘다 |
| D11 | woken은 "배포되었으나 확인 안 됨"이다(재사용 워크플로 설명, 직접 확인). ps-status.py는 woken·dormant를 "배포됨"으로 센다(직접 확인). record-gateway(`ps-release.yml` 200행 부근)는 woken을 성공 기준점으로 기록한다(직접 확인). carelog·finance는 status job이 없어 woken·dormant가 그대로 success다(직접 확인) | R5·R6: 확인 없는 등록은 배포됨이 아니다 | 확인되지 않은 배포가 다음 비교 기준이 되어 이후 변경이 "건너뜀"으로 묻힐 수 있다 | 판정 코드 수정은 이 PR 범위 밖. 별도 PR로 다룬다 |

### 5.2 미구현

| ID | 없는 것 | 이유 | 단계 |
|---|---|---|---|
| N1 | PROD 환경, PROD 상태 저장소, PROD 역할 | 의도된 미구축 | 2027-03 전 별도 승인 |
| N2 | main 대상 PROD 자동 배포와 승인 gate | PROD가 없다. environment 승인자는 403으로 확인 안 됨 | N1 뒤 |
| N3 | 배포 SHA를 정적 파일로 공개하는 FE 공통 절차 | 없음 | 2027-03 전 |
| N4 | 빌드에 다른 환경 주소가 섞이면 실패하는 검사 | 없음 | 2027-03 전 |
| N5 | 앱 배포·AWS Apply·DB Migration·Cutover 분리 job | platform-infra 결정 0003은 Proposed | 후속 PR |
| N6 | 공개 스위치 기대값 파일과 빌드 비교(10.4) | 없음 | B2 전 필수 |
| N7 | 공개 OAuth·MCP·Identity의 저장소 배포 워크플로, 커밋 표시, version·alias | 없음 | 10.7 |
| N8 | 실제 복구 시험 기록 | 없음 | 제품별 |

## 6. 2027-03까지 단계와 승인 경계

원칙: 각 단계는 승인 전에는 시작하지 않는다.

| 단계 | 할 일 | 승인 경계 | 상시 비용 |
|---|---|---|---|
| 0. 지금 | 이 계약 draft와 현재 상태 표 | 문서 병합은 병합 가드 판정에 따른다(Writer 판정 아님) | 없음 |
| 1. DEV 정리 | D1 고정 커밋 옮기기 → D2·D3 상태 job과 DB job 분리 → D-3 | 워크플로 변경 PR은 검수와 조건에 따른다. D-5 처리는 Owner 결정 | 없음 |
| 2. 공개 함수 정리 | D6·D7 배포 워크플로, 커밋 표시, version·alias | 운영 설정과 AWS 변경은 운영 세션 한 곳, 건별 Owner 승인 | 없음 |
| 3. oh-my-ai-fe 준비 | 공개 스위치 기대값 파일, 자동 시험, 민감정보 검사 자동화(10.4) | FE PR 검수. 기대값 변경은 Owner 승인 PR | 없음 |
| 4. Dev AI FE B2 전환 | Production branch 변경, Workers Builds 자동 배포 연결(10.5) | Owner 별도 승인(Cloudflare 설정 변경). 되돌리기 시험 승인과 운영 반영 승인은 각각 따로 받는다 | 없음 |
| 5. PROD 생성 | PROD AWS 계정 또는 환경, PROD DB, IAM, Secret, OAuth 등록 | Owner 별도 승인. 비용은 UNKNOWN | 발생(UNKNOWN) |
| 6. 첫 PROD 배포 | main 기준 첫 배포 | Owner 별도 승인. AWS Apply가 있으면 별도 승인 | 발생(UNKNOWN) |
| 7. 정식 출시 전 전환 | D-1 결정 실행, 이용자 데이터 이전 | Owner 별도 승인(Cutover). DB 변경은 별도 Gate | 발생(UNKNOWN) |

## 7. 되돌리기 절차 요건

- **DB는 되돌리지 않는다.** 되돌릴 때는 앱 버전만 바꾼다. 데이터 되돌리기는 별도 절차다.
- 되돌릴 앱 버전은 현재 DB 스키마와 함께 동작해야 한다. 파괴적 DB 변경은 먼저 호환 추가, 나중에 제거한다(expand-contract).
- FE와 BE가 함께 바뀌면 순서를 정한다. 웹을 먼저, 서버를 나중에 되돌린다. 서버를 먼저 되돌리면 새 웹의 로그인과 가입이 실패할 수 있다(Dev AI FE 문서 §4).
- 웹만 되돌리면 서버가 이미 새 필드를 받는 상태에서 새 Claude 연결이 거부될 수 있다. 이 경우 자동 복구를 하지 않는다. 사람이 영향을 보고 다음 행동을 정한다.
- 복구 전 되돌릴 대상(Version ID, 이미지 digest, alias 대상 version)을 기록한다. alias가 없는 함수는 파일을 다시 올려야 하므로 복구가 느리다(D6).

## 8. Owner 결정 필요 항목

### D-1. 공개된 Dev AI를 2027-03에 어느 환경으로 삼을지

- **추천 1개: 현재 공개 주소와 데이터를 PROD로 삼고, DEV를 새로 만든다.** 이유: OAuth issuer, Google 등록, Claude 연결이 유지된다. 이용자가 다시 연결할 필요가 없다. 이 결정이 나면 현재 Dev AI FE Worker는 main과 승인 기반 배포로 되돌리고, DEV Worker를 새로 만든다.
- 버리는 것: 새 DEV 스택이 생긴다. 상시 비용은 **UNKNOWN**이다. 측정하지 않았다. 확인 방법: 새 DEV 리소스 목록을 만들고, 요금 추정 도구로 상시 항목과 요청 기반 항목을 나눠 잰다. 공통 로그인 DEV 전용 인증 어댑터를 PROD에서 쓰지 않는다는 경계와 충돌하는지 먼저 확인한다(Ranikun Main 확인 필요).
- 반대안: 현재 주소를 DEV로 유지하고 PROD는 새 주소로 만든다. 이용자가 새 주소로 다시 연결해야 한다.

### D-2. DEV와 PROD의 AWS 계정을 나눌지

- **추천 1개: 계정을 나눈다.** 이유: IAM, Secret, 데이터 접근 경계가 계정 단위로 가장 확실하게 나뉜다.
- 버리는 것: 교차 역할과 관리 지점이 늘어난다. 리소스 요금은 UNKNOWN이다.

### D-3. DB 적용 기록(applied SHA) 방식과 실사용 DB 취급

- 현재: carelog는 SSM 파라미터, finance는 repo 변수 `DB_APPLIED_SHA_FINANCE`(직접 확인). 재사용 워크플로는 SSM을 우선한다(RPL-387, 직접 확인).
- **추천 1개: SSM 방식으로 통일한다.** D1로 finance의 고정 커밋을 먼저 바꾼 뒤에 한다(finance 고정 커밋에는 SSM 입력이 없다). 이 추천은 DB 변경을 자동으로 적용한다는 뜻이 아니다. 자동 적용 여부는 별도로 정한다.
- **실사용 DB 취급(M4)**: 하네스의 PROD 판정 기준은 RPL-387이다. 운영 트래픽·운영 데이터를 가진 DB가 PROD이고, 애매하면 PROD로 본다. Owner 기존 지시(Main 전달, 원문 UNKNOWN): Dev AI V0.1 가입 개방 이후 DEV는 실사용 환경으로 취급한다. 따라서 이름이 DEV여도 실사용 데이터가 있는 DB는 **DB 변경·이전 승인에서 PROD로 본다**. 앱의 dev → DEV 자동 배포는 그대로다.
  - 실사용 데이터가 있는 자원(확인됨): 공통 로그인(Core) DB, Dev AI 사용자·OAuth 테이블.
  - carelog·finance의 DB: 실사용 여부 UNKNOWN. 확인 전까지 PROD로 본다.

### D-4. oh-my-ai-fe dev → DEV 자동 배포(B2) 전환

- 추천 1개: **10.4의 준비 조건을 모두 채운 뒤 Owner 승인으로 B2를 켠다.** 그 전까지는 C(등록만, 수동 승격)를 유지한다. 이 추천은 Owner 결정이 아니다. D-1을 기다리지 않는 것도 추천이다.
- 이 추천은 FE 문서의 기존 Owner 결정("versions upload로 확정. 지금은 자동 복귀 안 함", 직접 확인)을 바꾼다. 바꾸는 것은 Owner 결정이다.
- 버리는 것: 준비가 끝나기 전에는 dev 자동 배포가 늦다.

### D-5. 활성화 전 제품(finance BE)의 실행 처리

- 현재: 활성화 조건이 꺼진 동안 매 dev push 실행이 실패로 쌓인다(직접 확인). 진짜 실패를 가린다.
- **추천 1개: 지금처럼 실행은 만들고, 실패 결론은 유지한다. job 이름과 요약에 "막힘: 활성화 안 됨"을 적어 고장과 구분한다.** 시험은 활성화 조건과 분리해 항상 돌린다. 현재 시험은 활성화 게이트 뒤에 있다(직접 확인: `dev-release.yml` 42-47행).
- 대안: 워크플로를 비활성화한다(운영 세션에서 실행). 시험 경로가 따로 있을 때만 쓴다. 트레이드오프: 실행 기록이 사라져 활성화 상태가 문서에만 남는다.
- 결론 값 설명: 막힘은 failure 결론이다. success나 skipped로 끝내지 않는다. 2026-12-27 결정과 충돌하지 않는다는 주장은 하지 않는다. 이 추천은 막힘을 실패로 보이게 유지하는 것이다.

## 9. Ranikun Main과 조율할 항목 (미확인)

이 절은 Ranikun Main 세션이 준 정보다. 이 문서가 확인하지 않았다.

1. oh-my-ai-fe API·OAuth·MCP 주소를 빌드 변수로 바꾸는 작업(N4 선행). 코드 상수는 직접 확인했다.
2. 2027-03 목표: FE Worker를 DEV와 PROD로 나누고, 빌드에 다른 환경 주소가 섞이면 실패하게 한다. 배포 커밋 SHA를 정적 파일로 공개한다(모든 FE 공통). 복구는 직전 Version 재배포. PROD Worker는 지금 만들지 않는다.
3. 관련 티켓: RPL-251, RPL-459, RPL-545, RPL-647. RPL-264는 DEC-084와 충돌 가능성을 확인해야 한다(UNKNOWN).
4. 공개 사용자 화면의 dev 병합 위험: Ranikun Main과 Owner가 함께 판단한다.

### 9.1 carelog-fe와 finance-harness-fe

- carelog-fe: main 있음, PROD Worker 없음(Main 확인). main 기준 릴리스 정책은 UNKNOWN.
- finance-harness-fe: **main 없음, 기본 브랜치 `master`**(직접 확인). 릴리스 기준 브랜치를 `master`로 둘지 새로 만들지 정한다.

### 9.2 릴리스 기준 브랜치 만들기 절차 (설계만)

- carelog-be는 릴리스 기준 브랜치가 없다(Main 확인). finance-harness-fe는 `master`가 기본이다(직접 확인).
- 절차: (1) Owner가 브랜치 만들기를 승인한다. (2) 승인된 `origin/dev` 커밋에서 기준 브랜치를 만든다. push는 승인 뒤에만 한다. (3) 보호 규칙은 운영 세션이 설정한다(별도 승인). (4) PROD 배포 워크플로는 만들지 않는다.

## 10. oh-my-ai-fe dev → DEV 자동 배포 전환 설계

### 10.1 현재 상태

- main 병합 → Workers Builds `devai`가 Worker 버전을 등록한다. 운영 주소는 바뀌지 않는다(직접 확인).
- Owner가 승인한 Version ID를 수동으로 승격한다. 기록은 Merge SHA와 Version ID다(직접 확인).
- 민감정보 검사는 사람이 실행하는 절차다(FE 문서 §7, 직접 확인).
- 빌드 변수: 가입 열림, Google 버튼, 비밀번호 재설정 3개. **현재 공개 값은 UNKNOWN**이다. 가입과 Google이 이미 열려 있을 수 있다.

### 10.2 위험

- dev 병합이 자동 배포되면 **공개 사용자가 보는 화면에 dev 병합이 바로 나간다.**
- 자동 배포가 빌드 변수 값을 바꾸면 실제 이용자의 가입과 로그인이 막힐 수 있다.
- 서버가 받지 않는 요청을 화면이 먼저 보내면 가입과 연결 로그인이 실패한다.

### 10.3 대안 비교

| 안 | 내용 | 장점 | 단점 | 상시 비용 |
|---|---|---|---|---|
| A | D-1에서 DEV를 새로 만들어 dev push를 새 DEV Worker로 자동 배포 | 공개 화면과 DEV가 분리된다 | DEV 스택이 새로 생긴다 | UNKNOWN |
| B2 | 현재 공개 주소를 DEV로 유지. dev push가 자동 시험과 기대값 검사를 통과한 빌드만 배포한다. 배포 직후 화면을 확인한다 | 추가 상시 비용 없음 | 공개 화면에 dev 병합이 바로 나간다. 자동 복구는 조건부다 | 없음 |
| C | 지금처럼 등록만 하고 승격은 수동 유지 | 위험이 가장 낮다 | dev 자동 배포 목표를 충족하지 않는다 | 없음 |

**추천 1개: C를 유지하다가 10.4 장치를 모두 갖춘 뒤 Owner 승인으로 B2를 켠다**(D-4). 장치 하나라도 없으면 켜지 않는다.

### 10.4 B2 전환 전 필수 장치

- **공개 스위치 기대값 파일(M5, 필수)**: 저장소에 비밀이 아닌 스위치 기대값을 둔다. 빌드 단계는 실제로 주입된 공개 스위치 값과 이 파일을 비교한다. 다르면 배포를 실패로 끝낸다(fail closed). 기대값 변경은 Owner 승인 PR로만 한다. 이 장치가 없으면 자동 배포를 켜지 않는다.
- **현재 값 기록**: 전환 전에 현재 공개 값을 확인해 기록한다. 확인하지 못하면 전환하지 않는다. 값 변경은 별도 Owner 승인이다.
- **화면과 서버 필드 계약(MINOR 1)**: 화면이 보내는 요청 필드 목록을 서버가 받는 목록과 비교하는 정적 검사를 둔다. 서버가 받지 않는 필드가 있으면 빌드를 실패시킨다. 배포 직후 확인은 가입·로그인 요청이 400으로 거절되지 않는지까지 본다.
- **민감정보 검사(MINOR 2)**: 자동화할 때 판정은 다음과 같다. 검출 0건은 통과. 검출 1건 이상은 실패. 검사 도구 실행 오류(종료 코드 2 등)도 배포를 막는다. 검사 명령의 종료 코드 방향을 확인하지 않고 그대로 넣으면 판정이 뒤집힌다(FE §7.2의 `grep -v` 주의). 비밀번호 검사는 사람이 보는 검사라 자동 대체가 있는지 UNKNOWN이다. 대체가 없으면 자동 배포를 켜기 전에 사람이 확인하는 단계를 남긴다.
- **Version ID 기록**: Workers Builds가 Version ID를 출력하는지 UNKNOWN이다. 출력하지 않으면 B2를 켜지 않는다.
- **자동 시험**: 배포 전에 로그인·연결 화면 시험(가짜 API)을 통과해야 한다. 배포 후 확인 항목은 가입·로그인·연결 안내가 이전 버전과 같은 상태인지다.
- **되돌리기 시험**: 전환 전에 직전 Version 재배포를 한 번 실제로 해 본다. 되돌리기 시험의 승인과 운영 반영 승인은 각각 따로 받는다.

### 10.5 전환 순서와 승인

| 순서 | 할 일 | 승인 |
|---|---|---|
| 1 | 현재 공개 값 확인과 기록 | Owner 확인 승인 |
| 2 | 기대값 파일, 자동 시험, 민감정보 검사, 화면 필드 계약 검사를 담은 FE PR | FE PR 검수 |
| 3 | 되돌리기 시험(운영 반영 1회) | Owner 별도 승인 |
| 4 | Production branch 변경과 Workers Builds 자동 배포 연결(MINOR 3) | Owner 별도 승인(Cloudflare 설정 변경) |
| 5 | 첫 자동 배포 시험 | Owner 별도 승인(운영 반영 2회째) |

MINOR 3 세부:

- Production branch를 `main`에서 `dev`로 바꾸는 단계가 필요하다. 이는 FE 문서의 기존 Owner 결정("versions upload 확정, 지금은 복귀하지 않는다")을 바꾼다. 그 결정 변경은 Owner가 한다.
- Workers Builds에 배포 후 자동 복구 기능이 있는지는 **UNKNOWN**이다. 없으면 GitHub Actions에서 배포·확인·복구를 하는 방식을 검토한다. 이 방식은 Cloudflare API 토큰이 필요하므로 별도 Owner 승인이고, 비밀값 관리 대상이다.

### 10.6 자동 복구 규칙

- 배포 직후 화면 확인이 실패하면 직전 Version으로 자동 복구한다. 단 웹만 되돌리면 새 Claude 연결이 거부될 수 있는 경우는 자동 복구하지 않는다. 사람이 판단한다.
- 복구한 뒤 Version ID와 실패 원인을 기록한다.

### 10.7 공개 OAuth·MCP·Identity Lambda 전환

- 현재: 고정 파일을 사람이 올린다(Main 확인). 커밋 표시와 alias가 없다(Main 확인).
- 목표: 저장소 배포 워크플로로 옮긴다. 배포마다 커밋을 함수 설명에 쓰고, version을 만들어 alias(예: `live`)로 가리킨다. 되돌리기는 alias를 이전 version으로 바꾼다.
- 추천 1개: 2단계. (1) Identity처럼 alias가 있는 방식을 OAuth·MCP에 맞춘다. (2) 워크플로 배포 전까지 수동 올리기는 건별 Owner 승인으로 한다.

## 11. 이 문서가 하지 않은 것 (NOT_RUN과 UNKNOWN)

- Cloudflare 대시보드, GitHub environment 승인자(403), AWS 함수 상태: 직접 확인하지 않았다. AWS 함수 상태는 Main 확인이다.
- 배포된 화면의 실제 커밋과 현재 공개 빌드 변수 값: UNKNOWN.
- 공개 OAuth·MCP·Identity의 배포 명령과 코드 배포 경로: UNKNOWN.
- platform-services의 차단 job이 실행에서 실패로 끝나는지: 실행 기록으로 확인하지 않았다.
- 재사용 워크플로의 deploy_mode 값: UNKNOWN.
- 배포·복구·자동 시험: NOT_RUN.
- 독립 Review: NOT_RUN(Writer 자체 점검만 함).
