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
  - platform-infra .github/workflows/dev-ecs-release.yml, dev-lambda-release.yml, docs/dev-lambda-release.md (origin/dev 4a483308)
  - oh-my-ai-fe .github/workflows/pr-verify.yml, src/vite-env.d.ts, docs/deploy/cloudflare.md (origin/dev f11538e)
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

- 목표: 모든 제품(FE·BE, 로그인·회원 정보·공개 MCP 서버 포함)은 dev 병합 뒤 자동 배포된다. 공통 워크플로를 재사용하고, 배포 시스템을 새로 만들지 않는다.
- 두 단계로 나눈다.
  - **현재(Open Beta, 2026-12-28 기준)**: DEV 공개 Beta만 운영한다. dev 병합 → 기존 DEV 공개 Beta 자동 배포. `main`은 릴리스 기준이다.
  - **2027-03 정식 출시 목표**: dev 병합 → 신규 DEV 자동 배포. main 승인 → 기존 환경에서 전환된 PROD 자동 배포. 전환 방법은 12절이다.
- PROD 환경이 아직 없는 것은 Drift가 아니라 **의도된 미구축**이다. 현재는 PROD를 새로 만들지 않는다.
- 이 문서는 계약과 설계만 다룬다. AWS Apply, 환경 생성, Cloudflare 연결 변경, DB 이전, 운영 Cutover는 별도 승인이다.
- 상태는 **draft, 발효 전**이다. 이 문서의 병합은 계약을 발효시키지 않는다(DEC-179).
- 출처 표기: "직접 확인"은 이 작성자가 파일이나 GitHub 기록으로 본 값이다. "Main 확인"과 "화면 담당 보고"는 다른 세션이 보고한 값이다. UNKNOWN은 확인 못 한 항목이다.

## 2. 공통 규칙 7개 (Owner 원문 2026-12-28)

Owner 원문: "dev → DEV 자동 CI/CD / main → PROD 관리자 승인 후 자동 CI/CD / DEV/PROD 환경·DB·IAM·Secret·OAuth 완전 분리 / 애플리케이션 배포와 AWS Apply·DB Migration·데이터 Cutover 분리 / 성공·실패·차단·건너뜀 상태 명확히 구분 / 배포 SHA 및 실제 실행 버전 확인 / 승인된 이전 버전으로 복구 가능."

| # | 규칙 | 확인 가능한 조건 | 현재(Open Beta) 상태 | 2027-03 목표 |
|---|---|---|---|---|
| R1 | dev → DEV 자동 배포 | dev 병합의 같은 커밋에 대해 테스트가 통과하고, 배포 job이 DEV 대상으로만 실행된다 | BE: carelog·platform-services·finance는 dev push로 재사용 배포 워크플로를 호출한다(직접 확인). finance는 활성화 조건에서 막힌다. FE: carelog-fe-dev·finance-harness-fe-dev는 Workers Builds가 dev push에서 빌드한다(Main 확인). oh-my-ai-fe는 dev 자동 배포가 없다(직접 확인). 로그인·회원·MCP Lambda는 수동 배포다(Main 확인) | 모든 FE·BE·Lambda가 dev 병합 → DEV 자동 배포(10.7) |
| R2 | main → PROD 관리자 승인 후 자동 배포 | PROD 대상 job은 main 기준이고 GitHub environment 승인 뒤에만 실행된다 | PROD 없음(의도된 미구축). oh-my-ai-fe는 main 병합이 Worker 버전 등록만 하고, 운영 반영은 Owner가 승인한 Version ID를 수동 승격한다(직접 확인) | 기존 환경의 PROD 전환 뒤 main 대상 자동 배포 + 승인 gate(12절) |
| R3 | DEV/PROD 완전 분리 | 환경, DB, IAM 역할, Secret, OAuth 등록 값이 서로 공유되지 않는다. 판정은 8절 D-3의 PROD 취급 기준을 따른다 | 공개 Dev AI 도메인(`api`·`oauth`·`mcp.devai.ranikunlabs.com`)은 DEV로 이름 붙은 AWS 환경을 쓴다(직접 확인). 실사용 데이터가 있으므로 PROD 취급 기준을 따른다 | 기존 환경은 PROD로 전환하고, 신규 DEV는 격리해 새로 만든다(12절) |
| R4 | 앱 배포 ↔ AWS Apply ↔ DB Migration ↔ 데이터 Cutover 분리 | 앱 배포 job이 Terraform Apply나 Migration 결과와 독립된 상태를 가진다. Migration 차단이 앱 배포 결과를 성공으로 만들지 않는다 | carelog: DB 변경 job이 앱 배포 job과 분리되어 있다(직접 확인). finance: DB 게이트가 재사용 배포 워크플로의 deploy job 안에 있다(직접 확인). Terraform은 DEV 계정 한정이며 자동 Apply는 platform-infra 결정 0003(Proposed)이다 | 세 단계를 별도 job·별도 상태로 분리. Cutover는 별도 승인 |
| R5 | 상태 명확 구분 | 상태는 3절의 이름과 GitHub 결론 값으로만 쓴다. 막힘과 확인 안 됨은 성공 결론으로 끝나지 않는다 | 미통일(Drift D2, D10, D11) | 3절 상태를 모든 제품 요약에 같은 이름으로 표시 |
| R6 | 배포 SHA·실제 실행 버전·상태·요청 확인 | 배포 기록에 Git SHA, 이미지 digest 또는 Version·alias가 남고, 배포 뒤 상태 확인과 실제 요청 시험을 통과해야 "배포됨"이다 | BE: 이미지 태그는 테스트 SHA 기반이다(직접 확인). Lambda pilot은 함수 설명의 SHA를 확인한다(직접 확인). 공개 Lambda는 커밋 표시와 alias가 없다(Main 확인, D6). FE: 배포된 화면의 커밋을 확인하는 절차가 없다(D4) | 모든 제품이 배포 SHA를 기록하고 상태·요청 시험을 통과한다 |
| R7 | 승인된 이전 버전으로 복구 | 되돌릴 대상(Version, 이미지, alias)을 미리 기록하고 복구 기록을 남긴다. DB는 되돌리지 않는다(7절) | BE: ECS는 수동 재실행으로 되돌린다(직접 확인). Lambda 되돌리기는 platform-infra 재사용 워크플로의 rollback 입력이다(직접 확인). 공개 Lambda는 alias가 없어 이전 파일을 다시 올려야 한다(Main 확인). FE: oh-my-ai-fe는 직전 Version 재배포 절차가 있다(직접 확인). 배포 명령은 등록만 하므로 등록 직후 공개 주소는 이전 버전을 보인다(화면 담당 보고) | 모든 FE·BE·Lambda에 직전 승인 버전 복구 절차와 시험 기록 |

## 3. 상태 이름 (8개 + 변경 없음)

GitHub Actions 결론 값은 `success`, `failure`, `cancelled`, `skipped`, `neutral`, `timed_out`, `action_required`, `stale`이다. 노랑 결론은 없다. 그래서 상태는 **GitHub 결론 + 요약 문구**로 표시하고, 요약은 상태 이름으로 시작한다.

| 상태 | 뜻 | 결론 | 요약 문구 예 |
|---|---|---|---|
| 배포됨 | 이 실행이 배포한 커밋이 서비스에 반영되고 상태 확인과 요청 시험을 통과했다 | success | "배포됨: 커밋 ○○ 확인" |
| 이미 배포됨 | 같은 커밋이 이미 반영돼 있고 확인됐다 | success | "이미 배포됨: 커밋 ○○" |
| 막힘 | 승인, 활성화 조건, DB 게이트, 설정 때문에 배포 전에 멈췄다 | failure. job 이름과 요약에 "막힘" | "막힘: 활성화 안 됨" |
| 확인 안 됨 | 배포했을 수 있으나 버전이나 응답을 확인하지 못했다. 등록만 되고 확인이 없는 경우 포함 | failure | "확인 안 됨: 응답 커밋 미확인" |
| 실패 | 실행 중 오류가 났다 | failure | "실패: 단계 ○○" |
| 취소 | 사람이나 동시성 규칙이 실행을 멈췄다. 배포 단계가 시작된 뒤면 일부 반영이 있을 수 있으므로 "확인 안 됨"을 함께 적는다 | cancelled | "취소: 사유 ○○" |
| 게시만 함 | 이미지·아티팩트·Worker 버전만 만들고 서비스 반영은 없다 | 자동 실행이면 failure. 사람이 게시만 요청했으면 success | "게시만 함: 서비스 반영 안 됨" |
| 건너뜀(대체됨) | 옛 실행을 나중에 대체한 것으로 표시한다. 그 뒤 실행이 같은 서비스를 배포해 "배포됨"이 확인된 뒤에만 쓴다 | success(확인 뒤에만) | "건너뜀: 실행 ○○이 배포함" |
| 변경 없음(별도) | 마지막으로 확인된 배포 이후 이 서비스에 영향을 주는 변경이 없음이 실행 안에서 증명된 경우만 | skipped | "변경 없음: 마지막 배포 커밋 ○○" |

규칙:

- 막힘과 확인 안 됨은 success로 끝나지 않는다. 2026-12-27 Owner 결정이다.
- 옛 실행은 자기 배포 결과만 쓴다. 동시 실행 취소가 꺼져 있어 옛 실행이 끝날 때 새 실행의 결과는 알 수 없다. 자기 결과를 증명하지 못하면 "확인 안 됨"이다.
- 최신 배포 상태는 실행 결론이 아니라 제품 표의 "마지막 확인 배포 커밋"으로 본다.
- "게시만 함"과 등록만 된 배포는 "배포됨"이 아니다.
- 활성화 전 제품(finance BE)은 8절 D-5다.

### 3.1 상태 이름 대응표 (현재 구현과 계약)

| 계약 상태 | ps-status.py 값(직접 확인) | infra-lambda deploy_state(직접 확인) | 현재 차이 |
|---|---|---|---|
| 배포됨 | "배포됨" | deployed | woken·dormant도 "배포됨"으로 센다(D11) |
| 이미 배포됨 | 없음 | already_deployed | 같음 |
| 건너뜀(대체됨) | "건너뜀" | superseded | 판정이 "끝 커밋이 다르다"뿐이다(D10) |
| 변경 없음 | "건너뜀"(plan=false) | 없음 | 계약에 없는 값을 건너뜀으로 쓴다(D10) |
| 막힘 | 없음 | skipped_db_migration | ps-status에 막힘이 없다 |
| 확인 안 됨 | core-unknown, gateway-unknown job | 없음 | 이름이 맞다 |
| 취소 | cancelled | 없음 | 같음 |
| 게시만 함 | dormant 등록 | 없음 | dormant를 배포됨으로 센다(D11) |

## 4. 제품별 현재 연결 (2026-12-28 확인)

| 제품 | dev 배포 | 기준 브랜치 | PROD 경로 | 배포 대상 | 데이터·IAM·Secret·OAuth | 버전 확인 | 되돌리기 | 근거 |
|---|---|---|---|---|---|---|---|---|
| platform-services | 자동. dev push → `dev-ecs-release.yml`(직접 확인) | main 여부 UNKNOWN | 없음(의도된 미구축) | DEV ECS(재사용, 고정 `ee4c93c2`, dev·main 이력에 없음, 직접 확인) | DEV 역할·SSM. PROD 분리 없음 | 이미지 태그. 실행별 커밋 확인은 status job(직접 확인) | 수동 재실행(직접 확인) | `dev-ecs-release.yml` 4-5행, 241·287·303·317행. dev는 PR 205 병합으로 `bc2ae4d9`(2026-12-28 01:11Z, 직접 확인, REST API). 그 배포 결과는 확인하지 않았으므로 배포 커밋으로 쓰지 않는다. 이전 실행 `e327cb97` 실패(직접 확인) |
| carelog-be | 자동. `dev-release.yml` push dev(직접 확인) | **원격 브랜치는 dev뿐, main 없음**(직접 확인, 13절) | 없음 | DEV ECS(재사용, 고정 `bc75d8e8`, dev·main 이력에 있음, 직접 확인) | DB 적용 SHA는 SSM(직접 확인) | 재사용 워크플로 기준 UNKNOWN | 수동 재실행 | `dev-release.yml` 22·49·94·258행, 262·265행. 최신 dev `fd04f77` 실행 51976204582: test, migrate-build, migrate-run, release/publish, release/deploy 모두 success(직접 확인). deploy_mode UNKNOWN |
| carelog-fe | 자동. Workers Builds `carelog-fe-dev`(Main 확인) | main 있음(Main 확인) | PROD Worker 없음(Main 확인) | DEV Worker | 분리 없음 | 화면 커밋 확인 절차 없음. 응답 커밋 UNKNOWN | 확인 안 됨 | dev `5285ba2f` 빌드 성공(2026-12-27, Main 확인) |
| finance-harness-be | 막힘. `auto-release-gate`가 활성화 변수 3개를 요구(직접 확인) | main 있음(`0c464853`, 직접 확인) | 없음 | DEV ECS(재사용, 고정 `ee4c93c2`, 직접 확인). SSM 입력 없음(직접 확인) | DB 적용 SHA는 repo 변수(직접 확인) | 확인 안 됨 | 수동 재실행 | `dev-release.yml` 23·42·68·74행. 최근 실행 `1983afd` 실패(직접 확인). 호출 쪽 보완 job 없음(직접 확인) |
| finance-harness-fe | 자동. Workers Builds `finance-harness-fe-dev`(Main 확인) | **main 없음. 기본 브랜치 `master`**(직접 확인, 13절) | 없음 | DEV Worker | 분리 없음 | 확인 안 됨 | 확인 안 됨 | dev `0a731f87` 빌드 성공(2026-12-21, Main 확인) |
| oh-my-ai-fe (Dev AI FE) | 없음. `pr-verify.yml`은 PR과 main push에만 돈다(직접 확인) | main 있음. main 병합 = Workers Builds `devai`가 버전 등록만 함(직접 확인) | 운영 주소 `devai.ranikunlabs.com` 하나. DEV 화면 없음(직접 확인) | Cloudflare Worker `devai`(정적 자산) | API·OAuth·MCP 주소는 코드 상수(직접 확인). 공개 스위치 7개(10.1) | Version ID와 Merge SHA를 사람이 기록(직접 확인) | 직전 Version 재배포(직접 확인) | main `0f4112d8` 버전 등록 성공(2026-12-27, Main 확인). 서비스 중 Version·커밋 UNKNOWN |
| oh-my-ai Lambda Pilot | 없음. workflow_dispatch만(직접 확인) | 해당 없음 | 없음 | Lambda `ranikun-remote-harness-pilot` | `lambda-pilot` environment(직접 확인) | 함수 설명의 SHA(직접 확인) | 입력은 status·deploy·stop·resume뿐. rollback 없음(직접 확인) | 마지막 실행 2026-12-09(Main 확인) |
| 공개 로그인·회원·MCP Lambda | 없음. 사람이 올린다(Main 확인) | 해당 없음 | 없음 | Lambda `ranikun-platform-dev-identity`, `dev-platform-oauth`, `dev-platform-mcp-resource` | 공개 Function URL을 만들지 않는 것이 의도(직접 확인: `OAUTH-LAMBDA.md`) | 커밋 표시 없음(Main 확인) | alias 없음. 이전 파일 재업로드(Main 확인) | 공통 워크플로 허용 목록에 없음(직접 확인). 배포 명령은 이 저장소에서 찾지 못함(UNKNOWN) |
| platform-infra | 재사용 워크플로만(`workflow_call`, 직접 확인). 호출 쪽은 아직 없음(직접 확인: `docs/dev-lambda-release.md`) | main 있음(`8eba5718`, Main 확인) | 없음 | `environments/dev`만 있다(직접 확인) | DEV 계정 한정 | Terraform 결과 DEV 한정 | UNKNOWN | PR 168(RPL-249) 병합 `ad76366`, 2026-12-28 01:10Z(직접 확인, REST API). `docs/decisions/0003-terraform-execution-tiers.md`는 Proposed(직접 확인) |

## 5. Drift와 미구현

### 5.1 Drift

| ID | 현재 상태 | 계약 | 영향 | 조치 방향 |
|---|---|---|---|---|
| D1 | platform-services와 finance-harness-be의 고정 커밋 `ee4c93c2`는 platform-infra dev·main 이력에 없다(직접 확인). 작업 브랜치에 있다고 보고됨(Main 확인). carelog-be의 `bc75d8e8`은 이력에 있다(직접 확인) | 호출 쪽 고정 커밋은 dev 또는 main 이력에 있어야 한다 | 작업 브랜치가 지워지면 커밋이 사라져 배포가 멈출 수 있다. dev 이후 수정이 호출에 반영되지 않는다 | 이력 커밋으로 옮기는 PR. D-3보다 먼저 한다 |
| D2 | DB 차단이 성공 결론으로 끝나는 경로가 있다(재사용 워크플로 설명, 직접 확인). carelog는 migrate-run 실패 시 release가 시작하지 않는다(직접 확인). finance는 보완 job이 없어 차단이 success로 보일 수 있다(직접 확인). platform-services의 core-blocked·core-unknown·gateway-unknown job은 있다(직접 확인). 이 job이 실행에서 실패로 끝나는지는 확인하지 않았다 | R5 | finance에서 차단이 성공으로 보인다 | 재사용 워크플로의 deploy_mode를 받아 호출 쪽 상태 job이 "막힘"으로 실패 처리한다 |
| D3 | finance: DB 게이트가 재사용 워크플로의 deploy job 안에 있다(직접 확인: `infra-ecs-ee4c` 173행). carelog: DB job이 release와 분리되어 있다. carelog는 계약과 맞다 | R4 | finance에서 DB 차단과 앱 배포 결과가 섞인다 | finance도 DB job을 앱 배포 앞에 분리한다(D2와 같은 PR) |
| D4 | FE는 배포된 화면의 커밋을 확인하는 절차가 없다 | R6 | 배포 커밋 확인 불가 | 빌드에 커밋 파일을 넣고 공개 응답에서 확인(10.4) |
| D5 | carelog-fe, finance-harness-fe는 dev 자동 빌드는 있으나 복구 절차가 없다 | R7 | 문제 시 되돌릴 방법이 문서에 없다 | 직전 Version 기록과 복구 절차 작성 |
| D6 | 공개 로그인·회원·MCP Lambda는 자동 배포가 없고, 커밋 표시와 alias가 없다(Main 확인). 공통 워크플로 허용 목록에도 없다(직접 확인) | R1·R6·R7 | 재현할 수 없는 배포 경로. 되돌리려면 파일을 다시 올려야 한다 | 10.7 요구 조건을 만족하도록 허용 목록 확장(다른 Writer 담당) |
| D7 | oh-my-ai-fe는 main 병합이 버전 등록만 한다. dev 자동 배포가 없다(직접 확인). 배포 명령은 등록만 하므로 공개 주소는 등록 직후에도 이전 버전을 보인다(화면 담당 보고) | R1·R6 | dev 병합만으로 화면이 바뀌지 않는다. 확인과 자동 복구가 성립하지 않는다 | 10절 |
| D8 | 공개 Dev AI가 DEV로 이름 붙은 AWS 환경을 쓴다(직접 확인) | R3 | 실사용 데이터가 DEV에 있다 | 8절 D-1·D-3, 12절 |
| D9 | carelog-be는 원격에 main이 없다(직접 확인) | R2 | 릴리스 기준 브랜치가 없다 | 13절 |
| D10 | ps-status.py의 "건너뜀"은 "끝 커밋이 다르다"만 보고, plan=false도 "건너뜀"으로 쓴다(Main 확인: dev_release_plan.py 기준). Core는 항상 대상이고, Gateway는 마지막 기록 배포와 비교한다. 그래서 Core 누락은 현재 코드에서 성립하지 않는다 | 3절 건너뜀 규칙 | 계약의 "건너뜀"과 "변경 없음"이 섞인다 | 코드 수정은 이 PR 밖. 별도 PR |
| D11 | woken은 "배포되었으나 확인 안 됨"이다(재사용 워크플로 설명, 직접 확인). ps-status.py는 woken·dormant를 "배포됨"으로 센다(직접 확인). record-gateway는 woken을 성공 기준점으로 기록한다(직접 확인). carelog·finance는 status job이 없어 success다(직접 확인) | R5·R6 | 확인되지 않은 배포가 다음 비교 기준이 되어 이후 변경이 "건너뜀"으로 묻힐 수 있다 | 코드 수정은 이 PR 밖. 별도 PR |

### 5.2 미구현

| ID | 없는 것 | 단계 |
|---|---|---|
| N1 | PROD 환경, PROD 상태 저장소, PROD 역할 | 12절, 별도 승인 |
| N2 | main 대상 PROD 자동 배포와 승인 gate | 12절 |
| N3 | 배포 커밋을 정적 파일로 공개하는 FE 공통 절차 | 2027-03 전 |
| N4 | 빌드에 다른 환경 주소가 섞이면 실패하는 검사 | 2027-03 전 |
| N5 | 앱 배포·AWS Apply·DB Migration·Cutover 분리 job(finance 포함) | 후속 PR |
| N6 | 공개 스위치 기대값 파일과 빌드 대조(10.4) | 자동 배포 전 필수 |
| N7 | 민감정보 검사를 배포 경로에서 자동 실행(10.4) | 자동 배포 전 필수 |
| N8 | 브라우저 확인 시험(현재 pr-verify에 없음, 직접 확인) | 자동 배포 전 필수 |
| N9 | 로그인·회원·MCP Lambda의 자동 배포(10.7) | 허용 목록 확장 PR 뒤 |
| N10 | 서버 지원 기능 목록 공개와 배포 전 대조(10.4) | 자동 배포 전 필수(추천 장치) |

## 6. 2027-03까지 단계와 승인 경계

| 단계 | 할 일 | 승인 경계 | 상시 비용 |
|---|---|---|---|
| 0. 지금 | 이 계약 draft와 현재 상태 표 | 병합 가드 판정에 따른다(Writer 판정 아님) | 없음 |
| 1. DEV 정리 | D1 고정 커밋 옮기기 → D2·D3 상태 job과 DB job 분리 → D-3 | 워크플로 PR은 검수와 조건에 따른다 | 없음 |
| 2. Lambda 자동 배포 준비 | 허용 목록 확장과 10.7 요구 조건 | 다른 Writer 담당. 운영 설정·AWS 변경은 건별 Owner 승인 | 없음 |
| 3. oh-my-ai-fe 준비 | 10.4 장치(기대값 파일, 민감정보 검사 자동 실행, 브라우저 확인 시험, 서버 지원 목록) | FE PR 검수. 기대값 변경은 Owner 승인 PR | 없음 |
| 4. 공개 화면 자동 배포 켜기 | 10.5: 등록 → 승격 → 커밋 확인 → 1회 복구 → 실패 표시 | Owner 승인(Cloudflare 토큰, Workers Builds 자동 연결 끊기) | 없음 |
| 5. 2027-03 전환 | 12절 (a)~(g) | 단계별 별도 승인(12절 표) | 발생(UNKNOWN) |

## 7. 되돌리기 절차 요건

- **DB는 되돌리지 않는다.** 되돌릴 때는 앱 버전만 바꾼다. 데이터 되돌리기는 별도 절차다.
- DB 변경이 포함된 배포는 자동 되돌리기를 하지 않는다. 사람이 판단한다(Owner 원문).
- 되돌릴 앱 버전은 현재 DB 스키마와 함께 동작해야 한다. 파괴적 DB 변경은 먼저 호환 추가, 나중에 제거한다.
- FE와 BE가 함께 바뀌면 웹을 먼저, 서버를 나중에 되돌린다. 서버를 먼저 되돌리면 새 웹의 로그인과 가입이 실패할 수 있다.
- 웹만 되돌리면 서버가 이미 새 필드를 받는 상태에서 새 Claude 연결이 거부될 수 있다. 이 경우 자동 복구를 하지 않는다.
- 되돌릴 대상(Version ID, 이미지 digest, alias 대상 version)을 미리 기록한다.
- wrangler rollback은 바인딩 변경 등에서 제한이 있다(화면 담당 보고, 공식 문서 확인 UNKNOWN). 제한이 걸리는 변경은 이전 버전 재배포로 되돌린다.

## 8. Owner 결정 항목

### D-1. 공개 Beta를 향후 PROD로 승격하고 신규 DEV를 구축하는 전략

- 상태: **Owner가 우선 검토 전략으로 지정(2026-12-28)**. 최종 확정과 실행은 별도 승인이다.
- 추천 1개: 현재 공개 주소·계정·사용자 데이터·OAuth 연결을 PROD로 삼고, 신규 DEV를 격리해 만든다(12절). 이유: 이용자가 다시 연결할 필요가 없다.
- 버리는 것: 신규 DEV 스택 비용. 상시 비용은 **UNKNOWN**이다. 측정하지 않았다. 확인 방법: 신규 DEV 리소스 목록을 만들고 요금 추정 도구로 상시 항목과 요청 기반 항목을 나눠 잰다.
- 먼저 확인할 것: 공통 로그인의 DEV 전용 인증 어댑터를 PROD에서 쓰지 않는다는 경계와 충돌하는지(Ranikun Main 확인 필요).

### D-2. DEV와 PROD의 AWS 계정을 나눌지

- 추천 1개: 계정을 나눈다. IAM, Secret, 데이터 접근 경계가 계정 단위로 가장 확실하게 나뉜다.
- 버리는 것: 교차 역할과 관리 지점이 늘어난다.

### D-3. DB 적용 기록 방식과 실사용 DB 취급

- 현재: carelog는 SSM, finance는 repo 변수(직접 확인).
- 추천 1개: SSM으로 통일한다. D1로 finance 고정 커밋을 먼저 바꾼 뒤에 한다. 이 추천은 DB 변경의 자동 적용을 뜻하지 않는다.
- 실사용 DB 취급: RPL-387 기준(운영 트래픽·운영 데이터를 가진 DB는 PROD, 애매하면 PROD). Owner 기존 지시(Main 전달, 원문 UNKNOWN): Dev AI V0.1 가입 개방 이후 DEV는 실사용 환경이다. 따라서 이름이 DEV여도 실사용 데이터가 있는 DB는 **DB 변경·이전 승인에서 PROD로 본다**. 앱의 dev → DEV 자동 배포는 그대로다.
  - 실사용 데이터가 있는 자원(확인됨): 공통 로그인(Core) DB, Dev AI 사용자·OAuth 테이블.
  - carelog·finance DB: 실사용 여부 UNKNOWN. 확인 전까지 PROD로 본다.

### D-4. Dev AI FE 자동 배포 목표와 켜는 시점

- 목표: 확정(2026-12-28). 모든 제품은 dev 병합 뒤 자동 배포된다.
- 켜는 시점: 10.4 장치를 모두 갖춘 뒤 별도 Owner 승인. 이 시점은 추천이며 Owner 결정이 아니다.
- 방식 변경 추천(10.5): Workers Builds 자동 배포 대신 GitHub Actions로 등록 → 승격 → 커밋 확인 → 실패 시 1회 복구 → 실패 표시. 이는 FE 문서의 기존 결정("versions upload 확정, 자동 복귀 안 함", 직접 확인)을 바꾸는 것이므로 Owner 결정이다.

### D-5. 활성화 전 제품(finance BE)의 실행 처리

- 추천 1개: 지금처럼 실행을 만들고 실패 결론을 유지한다. job 이름과 요약에 "막힘: 활성화 안 됨"을 적어 고장과 구분한다. 시험은 활성화 조건과 분리해 항상 돌린다(현재 시험은 게이트 뒤에 있다, 직접 확인).
- 대안: 워크플로를 비활성화한다(운영 세션). 시험 경로가 따로 있을 때만 쓴다. 트레이드오프: 실행 기록이 사라져 활성화 상태가 문서에만 남는다.
- 막힘은 failure 결론이다. success나 skipped로 끝내지 않는다.

### D-6, D-7. 브랜치 정비 (13절)

## 9. Ranikun Main·화면 담당과 조율할 항목 (미확인)

이 절은 다른 세션이 준 정보다. 이 문서가 확인하지 않은 것은 미확인이다.

1. oh-my-ai-fe API·OAuth·MCP 주소를 빌드 변수로 바꾸는 작업(N4 선행). 코드 상수는 직접 확인했다.
2. 2027-03 목표: FE Worker를 DEV와 PROD로 나누고, 빌드에 다른 환경 주소가 섞이면 실패하게 한다. 배포 커밋을 정적 파일로 공개한다(모든 FE 공통).
3. 관련 티켓: RPL-251, RPL-459, RPL-545, RPL-647. RPL-264는 DEC-084와 충돌 가능성을 확인해야 한다(UNKNOWN).
4. 공개 사용자 화면의 dev 병합 위험: Ranikun Main과 Owner가 함께 판단한다.

## 10. Dev AI FE 자동 배포 설계

### 10.1 현재 상태

- main 병합 → Workers Builds `devai`가 Worker 버전을 등록한다. 운영 주소는 바뀌지 않는다(직접 확인).
- Owner가 승인한 Version ID를 수동으로 승격한다(직접 확인).
- 공개 스위치는 7개다(직접 확인: `src/vite-env.d.ts`): 가입 열림(`VITE_DEVAI_SIGNUP_OPEN`), Google 로그인(`VITE_DEVAI_GOOGLE_LOGIN_ENABLED`), Google 버튼(`VITE_DEVAI_GOOGLE_BUTTON_ENABLED`), 연결 해제(`VITE_DEVAI_DISCONNECT_ENABLED`), 비밀번호 재설정(`VITE_DEVAI_PASSWORD_RESET_ENABLED`), 문서 허브(`VITE_DEVAI_DOCUMENT_HUB_ENABLED`), 문서 허브 API(`VITE_DEVAI_DOCUMENT_HUB_API`). 주소 변수 3개와 경로 변수도 있다. 문서 허브 2개는 꺼짐을 유지한다(화면 담당 보고). **현재 공개 값은 UNKNOWN**이다.
- 민감정보 검사(`verify:leakage`)는 PR과 main push에서만 돈다(직접 확인: `pr-verify.yml`). dev push에는 없다. 배포 전 검사는 수동 절차다(직접 확인: FE 문서 §7).
- 브라우저 E2E(`test:e2e`)는 스크립트만 있고 `pr-verify.yml`에 없다(직접 확인).
- 배포 명령은 등록만 한다(직접 확인: 문서 §6). 등록 직후 공개 주소를 보면 이전 버전이 보인다(화면 담당 보고). 그래서 등록만으로는 확인과 자동 복구가 성립하지 않는다.

### 10.2 위험

- dev 병합이 자동 배포되면 **공개 사용자가 보는 화면에 dev 병합이 바로 나간다.**
- 자동 배포가 공개 스위치 값을 바꾸면 실제 이용자의 가입과 로그인이 막히거나 열릴 수 있다.
- 서버가 받지 않는 요청을 화면이 먼저 보내면 가입과 연결 로그인이 실패한다.

### 10.3 대안 비교

| 안 | 내용 | 장점 | 단점 | 상시 비용 |
|---|---|---|---|---|
| A | 신규 DEV를 만들어 dev 병합을 신규 DEV로 자동 배포 | 공개 화면과 DEV가 분리된다 | 신규 DEV 스택이 생긴다 | UNKNOWN |
| B2 | 현재 공개 주소를 DEV로 유지. GitHub Actions가 등록 → 승격 → 커밋 확인 → 실패 시 1회 복구 → 실패 표시 | 추가 상시 비용 없음 | 공개 화면에 dev 병합이 바로 나간다. 복구 도구에 제한이 있다 | 없음(Cloudflare 토큰 발급 필요) |
| C | 등록만 하고 승격은 수동 유지 | 위험이 가장 낮다 | 자동 배포 목표를 충족하지 않는다 | 없음 |

추천 1개: C를 유지하다가 10.4 장치를 모두 갖춘 뒤 별도 승인으로 B2를 켠다(D-4). 장치가 하나라도 없으면 켜지 않는다.

### 10.4 B2 전 필수 장치

- **공개 스위치 기대값 파일**: 저장소에 비밀이 아닌 7개 스위치의 기대값을 둔다. 빌드는 실제로 주입된 값과 비교한다. 다르면 배포를 실패로 끝낸다(fail closed). 기대값 변경은 Owner 승인 PR로만 한다. 이 파일이 없으면 자동 배포를 켜지 않는다.
- **현재 값 기록**: 전환 전에 현재 공개 값을 확인해 기록한다. 확인하지 못하면 전환하지 않는다.
- **민감정보 검사를 배포 경로에 넣기**: 검출 0건은 통과, 1건 이상은 실패, 검사 도구 실행 오류도 실패다. 종료 코드 방향을 확인하지 않고 넣으면 판정이 뒤집힌다(FE 문서 §7.2의 `grep -v`). 비밀번호 검사의 자동 대체는 UNKNOWN이다. 대체가 없으면 사람이 확인하는 단계를 남긴다.
- **브라우저 확인 시험**: 현재 pr-verify에는 E2E가 없다. B2 전에 배포 뒤 확인에 쓸 브라우저 시험을 추가하거나 대체한다. 확인 항목은 가입·로그인·연결 안내가 이전 버전과 같은 상태인지다.
- **서버 지원 기능 목록(추천 장치)**: 서버가 지원하는 기능 목록을 공개 응답으로 주고, 배포 전에 화면 설정과 대조한다. 이 장치가 생기기 전까지의 조건은 "서버 먼저, 화면 나중"이다. 이 조건은 사람이 확인하며 자동으로 강제되지 않는다(UNKNOWN 한계).
- **되돌리기 시험**: 전환 전에 직전 Version 재배포를 한 번 실제로 해 본다.

### 10.5 자동 배포 방식과 승인

방식(추천): Workers Builds의 자동 배포 대신 GitHub Actions가 한 흐름을 맡는다.

1. 등록: 같은 커밋을 Version으로 등록한다.
2. 승격: 기대값 검사, 민감정보 검사, 자동 시험을 통과한 Version만 승격한다.
3. 확인: 공개 화면이 배포 커밋을 보여 주는지 확인한다(커밋 파일 또는 응답 표시).
4. 실패 시 1회 복구: 직전 Version으로 되돌리고 다시 확인한다.
5. 그래도 실패하면 "실패"로 표시하고 사람에게 알린다.

필요한 것과 조건:

- **최소 권한 Cloudflare 토큰**: Owner 승인이 필요하다. 비밀값 관리 대상이다.
- **Workers Builds 자동 연결 끊기**: 같은 Worker를 두 시스템이 동시에 배포하면 이중 배포가 된다. 자동 연결을 끊는 단계가 먼저 있어야 한다. 끊는 것은 Cloudflare 설정 변경이므로 Owner 승인이다.
- **wrangler rollback의 제한**: 바인딩 변경 등에서 rollback이 막힐 수 있다(화면 담당 보고, 공식 문서 확인 UNKNOWN). 막히면 이전 버전 재배포로 되돌린다.
- **다른 제품 화면**: carelog-fe, finance-harness-fe는 기존 Workers Builds 자동 배포를 유지한다. 새 배포 시스템을 늘리지 않는다.

승인 순서:

| 순서 | 할 일 | 승인 |
|---|---|---|
| 1 | 현재 공개 스위치 값 확인과 기록 | Owner 확인 |
| 2 | 기대값 파일, 민감정보 검사, 브라우저 확인 시험, 서버 지원 목록 장치를 담은 FE PR | FE PR 검수 |
| 3 | 되돌리기 시험(운영 반영 1회) | Owner 별도 승인 |
| 4 | 최소 권한 Cloudflare 토큰 발급과 Workers Builds 자동 연결 끊기 | Owner 별도 승인 |
| 5 | GitHub Actions 자동 배포 첫 실행과 확인 | Owner 별도 승인(운영 반영 2회째) |

### 10.6 복구 규칙

- 확인이 실패하면 직전 Version으로 1회만 자동 복구한다. 두 번째 실패는 사람에게 넘긴다.
- 웹만 되돌리면 새 Claude 연결이 거부될 수 있으면 자동 복구하지 않고 사람이 판단한다.
- 복구 뒤 Version ID와 실패 원인을 기록한다.

### 10.7 로그인·회원·공개 MCP Lambda 자동 배포 요구 조건

- 공통 워크플로: platform-infra `.github/workflows/dev-lambda-release.yml`(재사용, `workflow_call`만, 기본 꺼짐. 절차는 `docs/dev-lambda-release.md`, 직접 확인). 허용 목록 확장은 다른 Writer가 맡는다. 현재 허용 목록은 finance·carelog·document-hub뿐이다(직접 확인).
- 요구 조건(이 문서는 조건만 적는다):
  1. 고정 번호 버전으로 게시하고, 별칭(alias)만 옮긴다.
  2. 실행 중 함수가 어떤 커밋인지 표시하고(설명 또는 태그), 배포 뒤 읽어 확인한다.
  3. 배포 뒤 상태 확인과 실제 요청 시험을 통과해야 "배포됨"이다.
  4. 실패하면 이전 게시 버전으로 별칭을 되돌린다.
  5. DB 변경이 포함된 배포는 자동 되돌리기를 하지 않는다.
  6. Terraform이 코드를 되돌리지 않게 소유권을 나눈다. Terraform은 함수 설정(역할, 환경 변수 이름)만 맡고, 코드 게시 버전과 별칭은 워크플로만 맡는다. 구현 방법은 설계 단계에서 정한다(UNKNOWN).
  7. 공개 Function URL과 권한은 기존 방식을 유지한다.

## 11. 이 문서가 하지 않은 것

- Cloudflare 대시보드, GitHub environment 승인자(403), AWS 함수 상태: 직접 확인하지 않았다. AWS 함수 상태는 Main 확인이다.
- 배포된 화면의 실제 커밋과 현재 공개 스위치 값: UNKNOWN.
- platform-services PR 205 병합 커밋(`bc2ae4d9`)의 배포 결과: 확인하지 않았다. 배포 커밋으로 쓰지 않는다.
- 로그인·회원·MCP Lambda의 실제 배포 명령과 코드 배포 경로: UNKNOWN.
- platform-services 차단 job이 실행에서 실패로 끝나는지: 확인 안 함.
- 재사용 워크플로의 deploy_mode 값: UNKNOWN.
- Workers Builds의 배포 뒤 스크립트와 자동 복구 지원: 공식 문서에서 찾지 못했다(화면 담당 보고, 이 작성자 확인 안 함).
- 배포·복구·자동 시험: NOT_RUN.
- 브랜치 생성, AWS Apply, 환경 생성, Cloudflare 연결 변경, DB 이전, 운영 Cutover: 실행하지 않았다(승인 없음).
- 독립 Review: NOT_RUN(Writer 자체 점검만 함).

## 12. 2027년 3월 전환 설계

목표 구조(Owner 2026-12-28, 우선 검토 전략): 현재 "dev → 기존 DEV 공개 Beta 자동 배포". 출시 뒤 "dev → 신규 DEV 자동 배포", "main → 기존 환경에서 전환된 PROD 관리자 승인 후 자동 배포".

### (a) 기존 환경의 PROD 적합성 점검표

| 항목 | 확인 방법 | 현재 상태 |
|---|---|---|
| 이름에 dev가 들어간 자원 | 자원 목록 | 함수 이름에 dev가 있음(직접 확인). DB·스토리지 이름은 UNKNOWN. 전환 뒤에도 이름은 그대로 둔다(아래 주의) |
| IAM 신뢰 정책 | 역할의 신뢰 조건 조회 | 어느 브랜치·environment가 배포할 수 있는지 정한다. UNKNOWN(조회 전) |
| 비밀 경로(`/dev/...`) | 파라미터 경로와 접근 정책 조회 | 경로 이름에 dev가 있음(직접 확인: carelog SSM 경로). 접근 정책 UNKNOWN |
| 삭제 방지 | 설정 조회 | UNKNOWN |
| 백업·복원 시험 | 백업 설정과 복원 시험 기록 | UNKNOWN |
| 경보 | 경보 모듈 | 있음(직접 확인: `devai-alarms`, 함수 오류 경보). 대상과 수신처는 UNKNOWN |
| 운영자 권한 | 권한 모듈 | 감사 모듈 있음(직접 확인: `operator-audit`). 권한 목록은 UNKNOWN |
| 비밀 교체 | 비밀 최종 변경 시각 | UNKNOWN |
| 이용량 한도 | 요금 한도 설정 | UNKNOWN |
| 공개 주소 연결 | 도메인 정의 | 정의 있음(직접 확인: `environments/dev`) |

주의: 이름에 dev가 남아도 잘못 배포되는 것을 막는 기준은 이름이 아니다. 기준은 **IAM 신뢰 정책**(어느 브랜치·environment가 배포 역할을 맡을 수 있나)과 **연결**(어느 브랜치가 이 환경에 붙어 있나)이다. 이름을 바꾸면 대부분 자원이 재생성되므로 이름은 그대로 두고, 신뢰 정책과 연결을 점검한다.

### (b) 신규 DEV 격리

- 계정 분리(D-2 추천). 새 주소, 새 OAuth 클라이언트, 새 비밀.
- 가짜 데이터만 쓴다. 공개 사용자 데이터를 복사하지 않는다.
- 공통 로그인의 신규 DEV는 PROD 인증 어댑터와 섞이지 않는다(D-1 선행 확인).

### (c) Terraform State 전환

- 기존 자원을 다시 만들지 않는다. 기존 State는 PROD 소유로 둔다.
- 신규 DEV는 새 State(다른 계정·백엔드 키)로 시작한다.
- 자원 이름은 바꾸지 않는다. 대부분 이름 변경이 재생성을 일으킨다. DEV/PROD 구분은 태그와 문서로만 한다.

### (d) 브랜치 연결 전환 순서

불변 조건: **한 환경에는 어느 순간에도 한 브랜치만 연결된다.** 두 브랜치가 같은 환경에 연결되는 순간이 없다. 신규 DEV는 먼저 준비하고, 기존 환경은 dev 연결을 끊은 뒤에 main을 붙인다.

| 순서 | 할 일 | 되돌리기 |
|---|---|---|
| 0 | 신규 DEV를 만든다. dev 연결 없음. 가짜 데이터로 확인한다 | 신규 DEV 삭제(데이터가 없을 때만) |
| 1 | 배포 동결: 기존 환경의 dev 자동 배포를 잠시 멈춘다. 공개 Beta 설정은 바뀌지 않는다 | 동결 해제 |
| 2 | 기존 환경에서 dev 연결을 해제한다 | 기존 환경에 dev 재연결 |
| 3 | dev를 신규 DEV에 연결한다 | 신규 DEV에서 dev 연결 해제 |
| 4 | main을 기존 환경에서 실제 실행 중인 커밋과 맞춘다. 연결은 아직 없다. main이 이미 있으면 내용 대조 PR 또는 되돌리기 PR로 맞춘다(이력을 지우거나 강제로 바꾸지 않는다) | 되돌리기 PR |
| 5 | 기존 환경에 main + 승인 연결을 건다(승인 전에는 배포 없음) | 연결 해제 |
| 6 | 확인: (f) 시험 통과 | 5단계 연결 해제 후 1단계 상태로 돌아간다 |

- 되돌리기는 역순으로 한다. 예: 3 해제 → 2 재연결 → 1 동결 해제.
- 4단계에서 main이 dev보다 앞서 있거나 다른 커밋을 가리키면, 연결 전에 내용 대조 PR이 먼저다.

### (e) 되돌리기와 되돌릴 수 없는 지점

- 0~6단계의 연결, 동결, 자원 생성은 되돌릴 수 있다.
- main 되돌리기는 PR로 한다. main 이력을 지우거나 강제로 바꾸지 않는다.
- **되돌릴 수 없는 지점**: DB 이전과 사용자 데이터 변경, 공개 도메인이나 DNS 변경, OAuth 클라이언트 등록 변경(사용자 재연결 필요), Terraform State 이동 실패, 사용자 데이터 삭제. 이 지점 앞에는 백업 복원 시험과 별도 Owner 승인이 있어야 한다.

### (f) 공개 주소·계정·OAuth 연결이 바뀌지 않았음을 확인하는 시험

전환은 데이터를 옮기지 않는다. 그래서 행 수나 체크섬 비교가 아니라 아래를 확인한다. 전환 전후에 같은 시험을 한다.

- 공개 도메인이 같은 대상을 가리킨다(DNS 값 동일).
- 같은 테이블과 클러스터 식별자를 그대로 쓴다(데이터 이동 없음).
- 기존 시험 계정이 다시 동의하지 않고 로그인된다.
- 기존 Claude 연결이 다시 동의하지 않고 유지된다.
- OAuth 발급자와 리다이렉트 주소가 같다.
- 공개 스위치 값이 전환 전과 같다(10.4 기대값과 대조).

### (g) 단계별 승인

| 단계 | 승인 |
|---|---|
| 우선 검토 전략 채택 | Owner 지정(2026-12-28) 완료. 최종 확정은 별도 |
| 기존 환경 PROD 적합성 점검 결과 | Owner |
| 0단계: 신규 DEV 환경 생성(AWS Apply) | Owner 별도 승인 |
| 신규 OAuth 클라이언트 등록 | Owner 별도 승인 |
| 1·2단계: 배포 동결과 dev 연결 해제 | Owner 별도 승인 |
| 3단계: dev를 신규 DEV에 연결 | Owner 별도 승인 |
| 4단계: main을 맞추는 PR | PR 검수와 Owner 확인 |
| 5단계: main + 승인 연결 | Owner 별도 승인 |
| Terraform State 이동 | Owner 별도 승인 |
| DB 이전, 운영 Cutover | Owner 별도 승인(DB 변경 Gate) |

## 13. 브랜치 정비 계획

직접 확인한 사실: 원격 브랜치 목록, 커밋 수 비교, 열린 PR은 저장소 원격 조회와 REST API로 확인했다. 이 절은 브랜치를 실제로 만들지 않는다.

| 저장소 | 기본 브랜치 | main | 직접 확인한 사실 | 이력상 이유 |
|---|---|---|---|---|
| carelog-be | dev | 없음 | 원격 브랜치는 dev뿐이다. 현재 `dev-release.yml`의 트리거는 push(dev 브랜치)와 workflow_dispatch뿐이다. 저장소 워크플로 중 main 트리거는 없다 | 커밋 `2b69a80`(2026-12-04) "dev 브랜치 rename 전환 기간 동안 배포 워크플로가 main에서도 동작하도록 허용"이 있다. main 허용은 그때의 전환용이었던 것으로 보인다. 정확한 결정 기록은 UNKNOWN |
| finance-harness-fe | master | 없음 | master는 dev의 조상이다. dev가 master보다 209 커밋 앞서 있다(master 독자 커밋 0개). 열린 PR은 master를 대상으로 한 것이 0개다. dev를 대상으로 한 열린 PR은 5개, 그 밖의 base 1개다(REST) | master가 장기 기준이다(커밋 메시지 "최신 master 기준" 다수). main을 만든 이력은 없다. 이유는 UNKNOWN |

Owner 결정:

- **D-6 carelog-be main**: 추천은 **지금 준비하되 배포 연결 없이 만든다. 시작 커밋은 dev에 배포가 확인된 커밋**(`fd04f77`, 2026-12-26 실행 성공, 직접 확인)이다. 이유: Owner 목표에 "main → 릴리스 기준 관리"가 있다. 만들기 전 조건: main push로 배포가 시작되는 워크플로가 없어야 한다. 현재 확인: `dev-release.yml`은 dev push만 트리거하고, 저장소에 main 트리거가 없다(직접 확인). 실제 생성은 Owner 승인이다. 버리는 것: 배포 연결 없는 빈 기준이 생긴다.
- **D-7 finance-harness-fe 기본 브랜치**: 추천은 **main을 새로 만들고 master는 읽기 전용 기록으로 남긴다.** 모든 제품의 계약이 main이므로 한 저장소만 예외로 두지 않는다. 바꿀 때 영향 확인 목록:
  1. 기본 브랜치 변경: GitHub 설정이므로 운영 세션이 한다(별도 Owner 승인).
  2. Cloudflare Production branch: 현재 값은 UNKNOWN(이 작성자가 확인할 수 없음). 확인 후 바꾼다.
  3. master를 대상으로 한 열린 PR: 0개(직접 확인). 바뀌어도 재지정할 PR이 없다.
  4. master와 dev의 차이: master는 dev에 포함된다(master 독자 커밋 0개). dev가 209 커밋 앞서 있으므로 main은 dev의 배포된 커밋에서 시작한다.
  5. master 보호: 쓰기를 막는 규칙을 운영 세션이 설정한다.
  대안: master를 유지하고 계약에 "기준 브랜치 master"로 적는다. 이름 변경의 비용이 크면 이 대안이 된다.
- 공통 규칙: 새 main은 배포에 연결하지 않은 상태로 만든다. 보호 규칙과 기본 브랜치 설정은 운영 세션이 바꾸며 별도 Owner 승인을 받는다.
