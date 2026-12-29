---
id: spec.product-release-contract
type: spec
title: 제품 배포 계약 — DEV·PROD 분리와 상태 표기 (Open Beta 현재 계약과 2027-03 목표 계약)
status: draft
implementation_status: not_verifiable
owner: architecture
last_reviewed: 2026-12-29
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
  - DEC-016
  - DEC-227
  - DEC-233
---

# 제품 배포 계약 (draft, 발효 전)

## 1. 결론과 범위

이 문서는 Ranikun Labs 제품(Dev AI, Carelog, Finance, 공통 로그인)의 FE와 BE를 같은 방식으로 배포하기 위한 공통 계약 초안이다.

- 목표: 모든 제품(FE·BE, 로그인·회원 정보·공개 MCP 서버 포함)은 dev 병합 뒤 자동 배포된다. 공통 워크플로를 재사용하고, 배포 시스템을 새로 만들지 않는다.
- 두 단계로 나눈다.
  - **현재 단계(Open Beta, 2026-12-28 기준)**: DEV 공개 Beta만 운영한다. 현재 단계 목표는 dev 병합 → 기존 DEV 공개 Beta 자동 배포다. `main`은 릴리스 기준이다. 자동 배포가 실제로 켜진 제품은 4절에서 확인한다.
  - **2027-03 정식 출시 목표**: dev 병합 → 신규 DEV 자동 배포. main 승인 → 기존 환경에서 전환된 PROD 자동 배포. 전환 방법은 12절이다.
- PROD 환경이 아직 없는 것은 Drift가 아니라 **의도된 미구축**이다. 현재는 PROD를 새로 만들지 않는다.
- 이 문서는 계약과 설계만 다룬다. AWS Apply, 환경 생성, Cloudflare 연결 변경, DB 이전, 운영 Cutover는 별도 승인이다.
- 상태는 **draft, 발효 전**이다. 병합만으로는 발효되지 않는다. dev 병합은 발효가 아니며(DEC-179), main에 올라가도 Owner 발효 승인 전에는 draft다.
- **발효 조건.**
  - 승인된 것: 방향(DEC-233, 2026-12-29 Owner). 목적 없는 스위치는 두지 않고, 출시용 임시 제어와 장애·보안용 차단만 목적과 함께 둔다.
  - 승인되지 않은 것: 10절의 자동 배포 방식과 12절의 전환 순서 같은 이 문서의 세부 설계. 실행 단계마다 승인은 10.5 표와 12(g)가 정한다.
  - 발효에 필요한 것: Owner 발효 승인과 main 병합.
  - 발효해도 허용되지 않는 것: 자동 배포, 제품 스위치 제거, 운영 배포. 각각 별도 승인이다.
  - 아직 확인하지 않은 것: 현재 공개 스위치 값(10.4), 기존 환경 보호 점검(12(a)) 등 UNKNOWN 항목.
- 출처 표기: "직접 확인"은 이 작성자가 파일이나 GitHub 기록으로 본 값이다. "Main 확인"과 "화면 담당 보고"는 다른 세션이 보고한 값이다. UNKNOWN은 확인 못 한 항목이다.

## 2. 공통 규칙 7개

2026-12-28 Owner 지시: "dev → DEV FE·BE 자동 배포 / main → 릴리스 기준 관리 / PROD 리소스 신규 생성 금지". 아래 7개 규칙은 이 지시와 계약 작성 요구를 합쳐 정리한 것이다.

| # | 규칙 | 확인 가능한 조건 | 현재 상태 | 2027-03 목표 |
|---|---|---|---|---|
| R1 | dev → DEV 자동 배포 | dev 병합의 같은 커밋에 대해 테스트가 통과하고, 배포 job이 DEV 대상으로만 실행된다 | BE(carelog·platform-services·finance)는 dev push로 재사용 배포 워크플로를 호출한다(직접 확인). FE carelog-fe-dev·finance-harness-fe-dev는 Workers Builds가 빌드한다(Main 확인). oh-my-ai-fe와 공개 Lambda는 자동 배포가 아니다 | 모든 FE·BE·Lambda가 dev 병합 → DEV 자동 배포 |
| R2 | main → PROD 관리자 승인 후 자동 배포 | PROD 대상 job은 main 기준이고 GitHub environment 승인 뒤에만 실행된다 | PROD 없음(의도된 미구축). oh-my-ai-fe는 main 병합이 Worker 버전 등록만 하고, Owner 승인 Version을 수동 승격한다(직접 확인) | 전환된 PROD 자동 배포 + 승인 gate(12절) |
| R3 | DEV/PROD 완전 분리 | 환경, DB, IAM 역할, Secret, OAuth 등록 값이 서로 공유되지 않는다. 판정은 D-3의 PROD 취급 기준을 따른다 | 공개 Dev AI 도메인은 DEV로 이름 붙은 AWS 환경을 쓴다(직접 확인). 실사용 데이터가 있다 | 기존 환경은 PROD로 전환, 신규 DEV는 격리(12절) |
| R4 | 앱 배포 ↔ AWS Apply ↔ DB Migration ↔ 데이터 Cutover 분리 | 앱 배포 job이 Terraform Apply나 Migration 결과와 독립된 상태를 가진다. Migration 차단이 앱 배포 결과를 성공으로 만들지 않는다 | carelog는 DB job이 앱 배포 job과 분리되어 있다(직접 확인). finance는 DB 게이트가 배포 job 안에 있다(직접 확인, D3). Terraform은 DEV 계정 한정, 자동 Apply는 platform-infra 결정 0003(Proposed) | 세 단계를 별도 job·상태로 분리. Cutover는 별도 승인 |
| R5 | 상태 명확 구분 | 3절의 상태 이름과 GitHub 결론 값만 쓴다. 막힘과 확인 안 됨은 success로 끝나지 않는다 | 미통일(D2, D10, D11) | 3절 상태를 모든 제품 요약에 같은 이름으로 표시 |
| R6 | 배포 SHA·실제 버전·상태·요청 확인 | 배포 기록에 SHA, 이미지 digest 또는 Version·alias가 남고, 배포 뒤 상태 확인과 요청 시험을 통과해야 "배포됨"이다 | BE는 이미지 태그나 함수 설명의 SHA를 기록한다(직접 확인). 공개 Lambda는 커밋 표시가 없다(Main 확인, D6). FE는 화면이 보여 주는 커밋을 확인하지 않는다(D4) | 모든 제품이 SHA를 기록하고 상태·요청 시험을 통과 |
| R7 | 승인된 이전 버전으로 복구 | 되돌릴 대상(Version, 이미지, alias)을 미리 기록하고 복구 기록을 남긴다. DB는 되돌리지 않는다(7절) | 제품마다 다르다(4절). 자동 복구 규칙은 10.6 한 곳에 둔다 | 모든 FE·BE·Lambda에 같은 복구 절차와 시험 기록 |

### 2.1 기능 스위치와 정책 시행일

설계 원칙 6개(요지). 상세는 각 절을 본다. 이 절은 R4·R6·R7·7절·10.6을 다시 쓰지 않고 절 번호로만 가리킨다.

1. 기본 필수 기능에는 목적 없는 Feature Flag를 두지 않는다.
2. 정책 시행 시점과 빌드·배포 시점을 가능한 범위에서 나눈다.
3. 기능 제공, Capability, Entitlement, Authorization, 정책 버전, 배포, Migration, Kill Switch의 책임을 아래 표처럼 나눈다.
4. 일회성 출시 제어에는 목적과 제거 조건을 둔다.
5. 기존 Version·Alias·Rollback(R7, 10.6)과 정책 버전 관리 방식을 우선 재사용하고, 새 제어 방식을 만들지 않는다.
6. 안전성과 법률·보안 계약을 유지하면서 반복적인 Owner 개입을 줄인다. 승인 기준은 [RPL-473](https://ranikunlabs.atlassian.net/browse/RPL-473)과 [민감한 변경 기준](../../governance/sensitive-change-criteria.md)을 따른다.

| 구분 | 정하는 것 | 정본 | 대신하지 않는 것 |
|---|---|---|---|
| 기본 기능 | 항상 켜 두는 필수 기능의 범위. 목적 없는 스위치는 두지 않는다. 장애·보안용 차단(나)은 기본 기능에도 둘 수 있다 | 이 절 원칙 1 | 목적 없는 스위치를 두는 근거 |
| Capability | DEC-016을 따른다 | [DEC-016](../../decisions/decision-log.md). Execution Policy·Availability도 그대로다 | 이 절에서 정의를 새로 쓰지 않는다 |
| Entitlement | DEC-016을 따른다 | [DEC-016](../../decisions/decision-log.md) | 요청마다 자원에 대한 인가 판정 |
| Authorization | "이 사람이 이 자원에 이 행동을 해도 되는가". 서버가 요청마다 판정하며, 화면 숨김은 인가가 아니다 | [platform-v2-auth-contract.md](platform-v2-auth-contract.md)(Draft, 발효 전). 정본 판정 규칙이 아직 발효되지 않았다 | 화면 표시, Entitlement 판정 |
| 정책 시행 | 정책 버전과 시행일을 정하고, 시행일에 실행 중인 서버가 버전을 판정한다 | 부록 O.5 재동의 판정([platform-v2-auth-contract.md](platform-v2-auth-contract.md), 부록 O 헤더의 발효 승인 Accepted 2026-12-23 표시 기준), [DEC-227](../../decisions/decision-log.md)(가입 시 처리방침 버전 불일치) | 화면 날짜만으로 동의를 유효하게 하는 것, 법률상 고지 기간·동의 의무 |
| 배포 | 어떤 Version을 올리고 되돌리는지 | 7절, 10.5, 10.6 | 정책 시행일 결정, 기능 제공 결정 |
| Migration | DB 스키마 변경의 적용과 승인 | 7절(DB는 되돌리지 않는다), R4 | 앱 배포 결과, 정책 시행 |
| Kill Switch | 장애·보안 사고 때 기능을 즉시 막는 차단 | 이 절 "허용하는 제어 (나)" | 정상 공개·중단 결정, 정책 시행 |

**일괄 금지가 아니다.** 다음 두 종류만 둔다.

- (가) 출시용 임시 제어: 목적, 책임 계층(화면 또는 서버 중 한 곳), 존속 기간, 제거 조건을 적는다. 제거 조건이 충족되면 제거한다.
- (나) 장애·보안용 차단(Kill Switch): 목적, 켜고 끄는 조건, 책임자를 적는다. 제거 조건 요구는 적용하지 않는다.
- 주소 같은 환경 설정은 스위치가 아니다. 빌드 주입 값으로 다루며 이 목록에 넣지 않는다.

**정책 시행.**

- 새 정책 버전과 시행일을 미리 배포하고, 시행일에 실행 중인 서버가 판정한다. 판정 기준은 서버의 정책 버전이다. 화면 날짜만으로 동의를 유효하게 하지 않는다.
- 화면과 서버의 정책 버전이 다르면 [DEC-227](../../decisions/decision-log.md)에 따라 가입을 만들지 않는다.
- 시행일 뒤에 되돌리는 버전의 판정과 자동 복구 조건은 10.6 규칙에 둔다. 이 절은 그 규칙을 가리키기만 한다.
- 위 첫째 항목(시행일을 서버가 판정)은 목표다. 화면과 서버의 버전이 다르면 가입을 만들지 않는 것은 이미 정해진 DEC-227 규칙이다. 목표 방식의 상세는 [platform-v2-auth-contract.md](platform-v2-auth-contract.md) 부록 O.5 "처리방침의 시행일 목록"(제안 · 발효 전)을 가리킨다. 지금 DEC-227의 전환은 목표 방식과 다르다. 설정 값을 바꾸는 방식이다(서버 배포 뒤 설정 1.0 유지, 값을 보내는 화면 배포, 시행일에 설정을 1.1로 변경).
- 법률상 고지 기간과 동의 의무는 바꾸지 않는다. 정책 시행과 배포를 분리할 수 없으면 이유를 해당 기능의 설계 기록이나 PR에 적는다.

## 3. 상태 이름 (8개)

GitHub Actions 결론 값은 `success`, `failure`, `cancelled`, `skipped`, `neutral`, `timed_out`, `action_required`, `stale`이다. 노랑 결론은 없다. 그래서 상태는 **결론 + 요약 문구**로 표시하고, 요약은 상태 이름으로 시작한다.

| 상태 | 뜻 | 결론 | 요약 문구 예 |
|---|---|---|---|
| 배포됨 | 이 실행이 배포한 커밋이 서비스에 반영되고 상태 확인과 요청 시험을 통과했다 | success | "배포됨: 커밋 ○○ 확인" |
| 이미 배포됨 | 같은 커밋이 이미 반영돼 있고 확인됐다 | success | "이미 배포됨: 커밋 ○○" |
| 변경 없음 | 마지막 확인 배포 이후 이 서비스에 영향을 주는 변경이 없다고 이 실행 안에서 증명했다 | success | "변경 없음: 마지막 배포 커밋 ○○" |
| 막힘 | 승인, 활성화 조건, DB 게이트, 설정 때문에 배포 전에 멈췄다 | failure. job 이름에 "막힘" | "막힘: 활성화 안 됨" |
| 확인 안 됨 | 배포했을 수 있으나 버전이나 응답을 확인하지 못했다. 등록만 되고 확인이 없는 경우 포함 | failure | "확인 안 됨: 응답 커밋 미확인" |
| 실패 | 실행 중 오류가 났다 | failure | "실패: 단계 ○○" |
| 취소 | 사람이나 동시성 규칙이 실행을 멈췄다. 배포 단계가 시작된 뒤면 "확인 안 됨"을 함께 적는다 | cancelled | "취소: 사유 ○○" |
| 게시만 함 | 이미지·아티팩트·Worker 버전만 만들고 서비스 반영은 없다 | 자동 실행이면 failure. 사람이 게시만 요청했으면 success | "게시만 함: 서비스 반영 안 됨" |

- "건너뜀(대체됨)"은 실행 결론으로 쓰지 않는다. 끝난 실행의 결론은 나중에 바꿀 수 없다. 옛 실행이 나중에 대체됐다는 것은 제품 표의 표시로만 적는다.
- 막힘과 확인 안 됨은 success로 끝나지 않는다. 2026-12-27 Owner 결정이다.
- 옛 실행은 자기 배포 결과만 쓴다. 동시 실행 취소가 꺼져 있어 옛 실행이 끝날 때 새 실행의 결과는 알 수 없다. 자기 결과를 증명하지 못하면 "확인 안 됨"이다.
- "게시만 함"과 등록만 된 배포는 "배포됨"이 아니다.
- 활성화 전 제품(finance BE)의 처리는 D-5다.

### 3.1 상태 이름 대응표 (현재 구현과 계약)

| 계약 상태 | 현재 구현 값(직접 확인) | 차이 |
|---|---|---|
| 배포됨 | ps-status "배포됨"(woken·dormant 포함), infra-lambda deployed | woken·dormant도 배포됨으로 센다(D11) |
| 이미 배포됨 | infra-lambda already_deployed | 같음 |
| 변경 없음 | ps-status "건너뜀"(plan=false) | 계약에 없는 값을 건너뜀으로 쓴다(D10) |
| 건너뜀(대체됨) | ps-status "건너뜀"(끝 커밋이 다름), infra-lambda superseded | 결론 값으로 쓰는 것이 아니라 표시만. 판정이 끝 커밋 비교뿐이다(D10) |
| 막힘 | infra-lambda skipped_db_migration | ps-status에는 막힘이 없다 |
| 확인 안 됨 | ps-status core-unknown, gateway-unknown job | 이름이 맞다 |
| 취소 | cancelled | 같음 |
| 게시만 함 | dormant 등록 | dormant를 배포됨으로 센다(D11) |

## 4. 제품별 현재 연결 (2026-12-28 확인)

| 제품 | dev 배포 | 기준 브랜치 | PROD 경로 | 배포 대상 | 버전 확인 | 되돌리기 | 근거 |
|---|---|---|---|---|---|---|---|
| platform-services | 자동. dev push → `dev-ecs-release.yml`(직접 확인) | main 여부 UNKNOWN | 없음(의도된 미구축) | DEV ECS, 재사용 워크플로 고정 `ee4c93c2`(이력에 없음, D1) | status job(직접 확인) | 수동 재실행(직접 확인) | dev 최신 `3801b666`. PR 205 병합 `bc2ae4d9`(2026-12-28 01:11Z, 직접 확인). 그 배포 결과는 확인 안 함, 배포 커밋으로 쓰지 않는다 |
| carelog-be | 자동. `dev-release.yml` push dev(직접 확인) | 원격에 main 없음(직접 확인, 13절) | 없음 | DEV ECS, 재사용 고정 `bc75d8e8`(이력에 있음) | 재사용 워크플로 기준 UNKNOWN | 수동 재실행 | 최신 dev `fd04f77` 실행 51976204582: 전 job success(직접 확인). deploy_mode UNKNOWN |
| carelog-fe | 자동. Workers Builds `carelog-fe-dev`(Main 확인) | main 있음(Main 확인) | PROD Worker 없음(Main 확인) | DEV Worker | 화면 커밋 확인 없음. 응답 커밋 UNKNOWN | 확인 안 됨 | dev `5285ba2f` 빌드 성공(Main 확인) |
| finance-harness-be | 막힘. `auto-release-gate`가 활성화 변수 3개를 요구(직접 확인) | main 있음(`0c464853`, 직접 확인) | 없음 | DEV ECS, 재사용 고정 `ee4c93c2`(직접 확인). SSM 입력 없음(직접 확인) | 확인 안 됨 | 수동 재실행 | 최근 실행 `1983afd` 실패(직접 확인). 호출 쪽 보완 job 없음(직접 확인) |
| finance-harness-fe | 자동. Workers Builds `finance-harness-fe-dev`(Main 확인) | master만 있음. main 없음(직접 확인, 13절) | 없음 | DEV Worker | 확인 안 됨 | 확인 안 됨 | dev `0a731f87` 빌드 성공(Main 확인) |
| oh-my-ai-fe (Dev AI FE) | 없음. `pr-verify.yml`은 PR과 main push에만 돈다(직접 확인) | main 있음. main 병합 = Workers Builds `devai`가 버전 등록만(직접 확인) | 운영 주소 하나. DEV 화면 없음(직접 확인) | Cloudflare Worker `devai`, 정적 자산 | Version ID와 Merge SHA를 사람이 기록(직접 확인) | 직전 Version 재배포(직접 확인) | main `0f4112d8` 등록 성공(Main 확인). 서비스 중 Version·커밋 UNKNOWN |
| oh-my-ai Lambda Pilot | 없음. workflow_dispatch만(직접 확인) | 해당 없음 | 없음 | Lambda 시험 함수 | 함수 설명의 SHA(직접 확인) | 입력은 status·deploy·stop·resume뿐. rollback 없음(직접 확인) | 마지막 실행 2026-12-09(Main 확인) |
| 공개 로그인·회원·MCP Lambda | 없음. 사람이 올린다(Main 확인) | 해당 없음 | 없음 | DEV Lambda 3개(Identity, OAuth, MCP) | 커밋 표시 없음(Main 확인). OAuth·MCP는 별칭 없이, 로그인 서버(identity)는 별칭 live로 연결(Main 보고, 직접 확인 아님) | 이전 파일 재업로드(Main 확인) | 공통 워크플로 허용 목록에 없다(직접 확인). 배포 명령은 이 저장소에서 찾지 못함(UNKNOWN) |
| platform-infra | 재사용 워크플로만(`workflow_call`, 직접 확인). 호출 쪽은 아직 없음(직접 확인) | main 있음(`8eba5718`, Main 확인) | 없음 | `environments/dev`만 있다(직접 확인) | Terraform 결과 DEV 한정 | UNKNOWN | PR 168 병합 `ad76366`(2026-12-28 01:10Z, 직접 확인). 결정 0003은 Proposed(직접 확인) |

## 5. Drift와 미구현

### 5.1 Drift

| ID | 현재 상태 | 계약 | 영향 | 조치 방향 |
|---|---|---|---|---|
| D1 | platform-services와 finance-harness-be의 고정 커밋 `ee4c93c2`는 platform-infra dev·main 이력에 없다(직접 확인). 작업 브랜치에 있다고 보고됨(Main 확인). carelog-be의 `bc75d8e8`은 이력에 있다(직접 확인) | 호출 쪽 고정 커밋은 dev 또는 main 이력에 있어야 한다 | 작업 브랜치가 지워지면 배포가 멈출 수 있다. dev 이후 수정이 반영되지 않는다 | 이력 커밋으로 옮기는 PR. D-3보다 먼저 한다 |
| D2 | DB 차단이 성공 결론으로 끝나는 경로가 있다(직접 확인). carelog는 migrate-run 실패 시 release가 시작하지 않는다(직접 확인). finance는 보완 job이 없어 차단이 success로 보일 수 있다(직접 확인). platform-services에는 core-blocked·core-unknown·gateway-unknown job이 있다(직접 확인). 실행에서 실패로 끝나는지는 확인 안 함 | R5 | finance에서 차단이 성공으로 보인다 | 재사용 워크플로의 deploy_mode를 받아 호출 쪽 상태 job이 "막힘"으로 실패 처리 |
| D3 | finance: DB 게이트가 재사용 워크플로의 deploy job 안에 있다(직접 확인: `infra-ecs-ee4c` 173행). carelog는 DB job이 release와 분리되어 있다(직접 확인) | R4 | finance에서 DB 차단과 앱 배포 결과가 섞인다 | finance도 DB job을 앱 배포 앞에 분리(D2와 같은 PR) |
| D4 | FE는 화면이 보여 주는 커밋을 확인하지 않는다 | R6 | 배포 커밋 확인 불가 | 빌드에 커밋 파일을 넣고 공개 응답에서 확인(10.4) |
| D5 | carelog-fe, finance-harness-fe는 dev 자동 빌드는 있으나 복구 절차가 없다 | R7 | 되돌릴 방법이 문서에 없다 | 직전 Version 기록과 복구 절차(10.6) |
| D6 | 공개 Lambda는 자동 배포가 없고, 커밋 표시가 없다(Main 확인). 허용 목록에도 없다(직접 확인). OAuth·MCP 함수는 별칭 없이 연결되어 있고, 로그인 서버(identity)는 별칭 live로 연결되어 있다(Main 보고) | R1·R6·R7 | 재현할 수 없는 배포 경로. 되돌리려면 파일을 다시 올려야 한다 | 10.7 요구 조건. 별칭 연결은 AWS 변경이라 Owner 별도 승인 |
| D7 | oh-my-ai-fe는 main 병합이 버전 등록만 한다. dev 자동 배포가 없다(직접 확인). 배포 명령은 등록만 하므로 등록 직후 공개 주소는 이전 버전을 보인다(화면 담당 보고) | R1·R6 | 확인과 자동 복구가 성립하지 않는다 | 10.5·10.6 |
| D8 | 공개 Dev AI가 DEV로 이름 붙은 AWS 환경을 쓴다(직접 확인) | R3 | 실사용 데이터가 DEV에 있다 | D-1, D-3, 12절 |
| D9 | carelog-be는 원격에 main이 없다(직접 확인) | R2 | 릴리스 기준 브랜치가 없다 | 13절 |
| D10 | ps-status.py의 "건너뜀"은 "끝 커밋이 다르다"만 보고, plan=false도 "건너뜀"으로 쓴다(Main 확인: dev_release_plan.py 기준). Core는 항상 대상이고 Gateway는 마지막 기록 배포와 비교한다. 그래서 Core 누락은 현재 코드에서 성립하지 않는다 | 3절 | 계약의 "건너뜀"과 "변경 없음"이 섞인다 | 코드 수정은 이 PR 밖. 별도 PR |
| D11 | woken은 "배포되었으나 확인 안 됨"이다(직접 확인). ps-status.py는 woken·dormant를 "배포됨"으로 센다(직접 확인). record-gateway는 woken을 성공 기준점으로 기록한다(직접 확인). carelog·finance는 status job이 없어 success다(직접 확인) | R5·R6 | 확인 없는 배포가 다음 비교 기준이 되어 변경이 묻힐 수 있다 | 코드 수정은 이 PR 밖. 별도 PR |
| D12 | carelog는 dev push마다 `migrate-run`으로 DB 마이그레이션을 자동 실행한다(직접 확인: `dev-release.yml` 94-102행, "DEV migrations run"). 8절 D-3 기준(실사용 DB는 PROD 취급)과 맞지 않는다. 실사용 여부가 확인되지 않았다 | D-3 | 실사용 DB에 자동 적용될 수 있다 | D-8. 지금 동작은 바꾸지 않는다 |

### 5.2 미구현

| ID | 없는 것 | 단계 |
|---|---|---|
| N1 | PROD 환경, PROD 상태 저장소, PROD 역할 | 12절, 별도 승인 |
| N2 | main 대상 PROD 자동 배포와 승인 gate | 12절 |
| N3 | 배포 커밋을 정적 파일로 공개하는 FE 공통 절차 | 2027-03 전 |
| N4 | 빌드에 다른 환경 주소가 섞이면 실패하는 검사 | 2027-03 전 |
| N5 | 앱 배포·AWS Apply·DB Migration·Cutover 분리 job(finance 포함) | 후속 PR |
| N6 | 2.1에 따라 남긴 공개 스위치만 기대값 파일과 빌드 대조(10.4) | 자동 배포 전 필수 |
| N7 | 민감정보 검사를 배포 경로에서 자동 실행(10.4) | 자동 배포 전 필수 |
| N8 | 배포 뒤 브라우저 확인 시험(현재 pr-verify에 없음, 직접 확인) | 자동 배포 전 필수 |
| N9 | 공개 Lambda의 저장소 배포 워크플로, 커밋 표시, alias 진입(10.7) | 허용 목록 확장 PR 뒤 |
| N10 | 서버 지원 기능 목록 공개와 배포 전 대조(10.4) | 자동 배포 전 필수(추천 장치) |

## 6. 2027-03까지 단계와 승인 경계

| 단계 | 할 일 | 승인 경계 | 상시 비용 |
|---|---|---|---|
| 0. 지금 | 이 계약 draft와 현재 상태 표 | 병합 가드 판정에 따른다(Writer 판정 아님) | 없음 |
| 1. DEV 정리 | D1 고정 커밋 옮기기 → D2·D3 상태 job과 DB job 분리 → D-3 | 워크플로 PR은 검수와 조건에 따른다 | 없음 |
| 2. Lambda 자동 배포 준비 | 허용 목록 확장과 10.7 조건 | 다른 Writer 담당. AWS 변경은 건별 Owner 승인 | 없음 |
| 3. 공개 화면 준비 | 10.4 장치 전부 | FE PR 검수. 기대값 변경은 Owner 승인 PR | 없음 |
| 4. 공개 화면 자동 배포 켜기 | 10.5 방식 | Owner 별도 승인(Cloudflare 토큰, Workers Builds 자동 연결 끊기) | 없음 |
| 5. 2027-03 전환 | 12절 (a)~(g) | 단계별 별도 승인(12절 (g)) | 발생(UNKNOWN) |

## 7. 되돌리기 요건

- **DB는 되돌리지 않는다.** 되돌릴 때는 앱 버전만 바꾼다. 데이터 되돌리기는 별도 절차다.
- DB 변경이 포함된 배포는 자동 되돌리기를 하지 않는다. 사람이 판단한다.
- 되돌릴 앱 버전은 현재 DB 스키마와 함께 동작해야 한다. 파괴적 DB 변경은 먼저 호환 추가, 나중에 제거한다.
- FE와 BE가 함께 바뀌면 웹을 먼저, 서버를 나중에 되돌린다. 서버를 먼저 되돌리면 새 웹의 로그인과 가입이 실패할 수 있다.
- 웹만 되돌리면 새 Claude 연결이 거부될 수 있다. 이 경우 자동 복구를 하지 않는다.
- 자동 복구의 대상과 조건은 10.6 한 곳에 둔다. 다른 절은 그 규칙을 참조한다.
- wrangler rollback은 바인딩 변경 등에서 제한이 있다(화면 담당 보고, 공식 문서 확인 UNKNOWN). 제한이 걸리면 이전 버전 재배포로 되돌린다.

## 8. Owner 결정 항목 (추천 한 줄씩)

| 번호 | 결정할 것 | 추천 | 상태 |
|---|---|---|---|
| D-1 | 공개 Beta를 향후 PROD로 승격하고 신규 DEV를 구축하는 전략 | 현재 공개 주소·계정·데이터·OAuth 연결을 PROD로 삼고, 신규 DEV를 격리해 만든다 | Owner 우선 검토 전략 지정(2026-12-28). 최종 확정과 실행은 별도 |
| D-2 | DEV와 PROD의 AWS 계정 분리 | 계정을 나눈다 | 추천 |
| D-3 | DB 적용 기록 방식과 실사용 DB 취급 | SSM으로 통일(D1 뒤). 이는 DB 변경의 자동 적용을 뜻하지 않는다. 실사용 DB는 RPL-387 기준으로 PROD 취급 | 추천 |
| D-4 | 공개 화면 자동 배포 방식과 켜는 시점 | 목표는 확정(2026-12-28). 방식은 10.5(등록 → 승격 → 확인 → 1회 복구 → 실패 표시), 켜는 시점은 10.4 장치 완료 뒤 별도 승인 | 목표 확정, 방식과 시점은 Owner 결정 필요 |
| D-5 | 활성화 전 제품(finance BE)의 실행 처리 | 실패 결론을 유지하고 job 이름에 "막힘: 활성화 안 됨"을 쓴다. 시험은 활성화와 분리해 항상 돌린다 | 추천 |
| D-6 | carelog-be main 생성 | 지금 준비하되 배포 연결 없이 dev에 배포가 확인된 커밋(`fd04f77`)에서 시작한다. 생성 전에 Main 워크플로가 없음을 확인한다(13절) | 추천, 실제 생성은 Owner 승인 |
| D-7 | finance-harness-fe 기본 브랜치 | main을 새로 만들고 master는 읽기 전용 기록으로 남긴다. 생성 전에 Production branch와 Preview Builds 설정을 확인한다(13절) | 추천, 대안은 master 유지 |
| D-8 | carelog 자동 마이그레이션(D12) | 실사용 데이터 여부를 확인하기 전까지 현재 자동 적용과 파괴적 변경 승인 주석 규칙을 유지한다. 확인되면 PROD 기준으로 바꾼다. 지금 동작은 바꾸지 않는다. 이 추천은 RPL-387 "애매하면 PROD"의 한시 예외이며 Owner 결정이 필요하다. 확인 기한은 Owner가 정한다(추천: 다음 carelog DB 변경 병합 전) | 추천(한시 예외, Owner 결정 필요) |

## 9. Ranikun Main·화면 담당과 조율할 항목 (미확인)

이 절은 다른 세션이 준 정보다. 이 문서가 확인하지 않은 것은 미확인이다.

1. oh-my-ai-fe API·OAuth·MCP 주소를 빌드 변수로 바꾸는 작업(N4 선행). 코드 상수는 직접 확인했다.
2. 2027-03 목표: FE Worker를 DEV와 PROD로 나누고, 빌드에 다른 환경 주소가 섞이면 실패하게 한다. 배포 커밋을 정적 파일로 공개한다(모든 FE 공통).
3. 관련 티켓: RPL-251, RPL-459, RPL-545, RPL-647. RPL-264는 DEC-084와 충돌 가능성을 확인해야 한다(UNKNOWN).
4. 공개 사용자 화면의 dev 병합 위험: Ranikun Main과 Owner가 함께 판단한다.

## 10. Dev AI FE 자동 배포 설계

### 10.1 현재 상태

- main 병합 → Workers Builds `devai`가 Worker 버전을 등록한다. 운영 주소는 바뀌지 않는다(직접 확인).
- Owner가 승인한 Version을 수동으로 승격한다(직접 확인).
- 공개 스위치(켜기·끄기 값)는 9개다(oh-my-ai-fe `origin/main` be4dacb, 2026-12-29 확인. src와 scripts의 VITE_ 값을 전부 대조해 'true'/'false'로 읽는 것만 셌다): 로그인(`VITE_LOGIN_ENABLED`), 가입(`VITE_DEVAI_SIGNUP_OPEN`), 이메일 가입(`VITE_DEVAI_EMAIL_SIGNUP_ENABLED`), Google 로그인(`VITE_DEVAI_GOOGLE_LOGIN_ENABLED`), Google 버튼(`VITE_DEVAI_GOOGLE_BUTTON_ENABLED`), 연결 해제(`VITE_DEVAI_DISCONNECT_ENABLED`), 비밀번호 재설정(`VITE_DEVAI_PASSWORD_RESET_ENABLED`), 문서 허브(`VITE_DEVAI_DOCUMENT_HUB_ENABLED`). 이메일 가입 스위치는 타입 선언 `src/vite-env.d.ts`에 없어 선언 파일만으로는 셀 수 없다. 실제로 읽는 곳은 `src/constants/email-signup-open.ts`(9행)이고, `scripts/deploy-build.mjs`(36행)의 선택 스위치 목록에 있다. 문서 허브 API(`VITE_DEVAI_DOCUMENT_HUB_API`)도 스위치다. `src/pages/document-hub/entry.tsx`(23행)가 `=== 'true'`로 읽고 `scripts/document-hub-gate.ts`가 검사한다. 주소 변수 3개와 경로 변수는 주소·경로 값이라 스위치가 아니다. 문서 허브 2개는 꺼짐을 유지한다(화면 담당 보고). 스위치 값은 빌드마다 굳는다. **현재 공개 값은 UNKNOWN이다.**
- 민감정보 검사(`verify:leakage`)는 PR과 main push에만 돈다(직접 확인: `pr-verify.yml`). dev push에는 없다. 배포 전 검사는 수동 절차다.
- 브라우저 E2E(`test:e2e`)는 스크립트만 있고 `pr-verify.yml`에 없다(직접 확인).
- 배포 명령은 등록만 한다(직접 확인: 문서 §6). 등록 직후 공개 주소는 이전 버전을 보인다(화면 담당 보고).

### 10.2 위험

- dev 병합이 자동 배포되면 **공개 사용자가 보는 화면에 dev 병합이 바로 나간다.**
- 자동 배포가 스위치 값을 바꾸면 실제 이용자의 가입과 로그인이 막히거나 열릴 수 있다.
- 서버가 받지 않는 요청을 화면이 먼저 보내면 가입과 연결 로그인이 실패한다.

### 10.3 대안 비교

| 안 | 내용 | 장점 | 단점 | 상시 비용 |
|---|---|---|---|---|
| A | 신규 DEV를 만들어 dev 병합을 신규 DEV로 자동 배포 | 공개 화면과 DEV가 분리된다 | 신규 DEV 스택이 생긴다 | UNKNOWN |
| B2 | 현재 공개 주소를 DEV로 유지. GitHub Actions가 등록 → 승격 → 확인 → 1회 복구 → 실패 표시 | 추가 상시 비용 없음 | 공개 화면에 dev 병합이 바로 나간다 | 없음(Cloudflare 토큰 발급 필요) |
| C | 등록만 하고 승격은 수동 유지 | 위험이 가장 낮다 | 자동 배포 목표를 충족하지 않는다 | 없음 |

추천: C를 유지하다가 10.4 장치를 모두 갖춘 뒤 별도 승인으로 B2를 켠다(D-4). 장치가 하나라도 없으면 켜지 않는다.

### 10.4 B2 전 필수 장치

- **공개 스위치 기대값 파일**: 2.1에 따라 남긴 스위치만 저장소의 기대값 파일에 둔다(비밀이 아닌 값). 아직 제거하지 않은 스위치도 제거 전까지 이 파일에 담는다. 기본 기능의 목적 없는 스위치는 관리 대상이 아니라 없앨 대상이다(장애·보안용 차단은 2.1 (나)에 따라 남을 수 있다). 공개·중단은 Version 승격과 되돌리기로 한다. 남은 스위치는 빌드에 실제 주입된 값과 비교하고, 다르면 실패로 끝낸다(fail closed). 남은 스위치가 0개여도 0개임을 확인한 기록을 남겨, 검사를 생략한 것으로 읽히지 않게 한다. 이 파일이 없으면 자동 배포를 켜지 않는다. 공개 상태나 보안에 영향을 주는 값 변경은 Owner 승인 PR로 한다. 이미 승인된 공개 결정과 같은 범위의 스위치는 스위치마다 다시 묻지 않는다. 이 판정은 원래 승인의 조건이 모두 충족됐다는 근거와 결정 번호를 PR에 적을 때만 인정한다. 제거 전후의 공개 값이 같다고 기록으로 확인되지 않거나, 장애·보안용 차단을 없애는 경우는 Owner 확인이다. 공개 상태를 바꾸지 않는 스위치 제거는 일반 검수로 한다. 실제 공개·배포 승인 경계는 그대로다. 전환 순서: 스위치를 제거하기 전까지는 지금의 값 대조를 유지한다. 제거는 Product 담당(RPL-673)이 하며 이 문서는 구현하지 않는다. 제거하더라도 이전 버전이 읽는 설정은 그 버전으로 되돌릴 필요가 없어질 때까지 지우지 않고, 장애·보안용 차단(신규 가입 중지, Google, 연결 해제)은 남긴다([platform-v2-auth-contract.md](platform-v2-auth-contract.md) §3.10.b 되돌리기 규칙의 RPL-673 개정안, 제안 · 발효 전).
- **현재 값 기록**: 전환 전에 현재 공개 값을 확인해 기록한다. 확인하지 못하면 전환하지 않는다.
- **Version마다 빌드 값 기록**: 각 Version에 들어간 스위치 값을 등록 때 기록한다. 전환 뒤에 없앤 스위치는 그 Version에 "없음"으로 기록한다. 되돌리기 판정(10.6 규칙 3)에 이 기록을 쓴다. 자동 복구는 이 기록으로 대상 값을 확인한다(10.6).
- **민감정보 검사를 배포 경로에 넣기**: 검출 0건은 통과, 1건 이상은 실패, 검사 도구 실행 오류도 실패다. 종료 코드 방향을 확인하지 않고 넣으면 판정이 뒤집힌다(FE 문서 §7.2의 `grep -v`). 비밀번호 검사의 자동 대체는 UNKNOWN이다. 대체가 없으면 사람이 확인하는 단계를 남긴다.
- **화면과 서버 필드 계약(추천 장치)**: 서버가 지원하는 기능 목록을 공개 응답으로 주고, 배포 전에 화면이 보내는 요청과 대조한다. 이 장치가 생기기 전까지의 조건은 "서버 먼저, 화면 나중"이다. 이 조건은 사람이 확인하며 자동으로 강제되지 않는다(한계).
- **브라우저 확인 시험**: 배포 뒤 가입·로그인·연결 안내가 이전 버전과 같은 상태인지 본다. 현재 pr-verify에는 E2E가 없으므로 추가하거나 대체한다. 시험 계정은 전용 계정을 쓰고, 확인은 읽기 중심으로 한정한다. 쓰기 시험은 하지 않는다.
- **되돌리기 시험**: 전환 전에 직전 Version 재배포를 한 번 실제로 해 본다.

### 10.5 자동 배포 방식과 승인

방식(추천): Workers Builds의 자동 배포 대신 GitHub Actions가 한 흐름을 맡는다.

1. 시작: 현재 운영 Version ID를 기록한다. 이 값이 이 실행의 복구 대상이 된다(10.6).
2. 등록: 같은 커밋을 Version으로 등록한다.
3. 승격: 기대값 검사, 민감정보 검사, 자동 시험을 통과한 Version만 승격한다.
4. 확인: 공개 화면이 배포 커밋을 보여 주는지 확인한다.
5. 실패하면 10.6 규칙으로 복구하고, 그래도 안 되면 "실패"로 표시하고 사람에게 알린다.

- 같은 Worker에는 한 번에 한 실행만 돌린다. 동시 실행 그룹을 하나로 두고 `cancel-in-progress: false`로 설정한다.
- 필요한 것: 최소 권한 Cloudflare 토큰(Owner 승인, 비밀값 관리 대상). Workers Builds의 자동 연결을 끊는 단계(이중 배포 방지, Owner 승인).
- 다른 제품 화면(carelog-fe, finance-harness-fe)은 기존 Workers Builds 자동 배포를 유지한다. 새 배포 시스템을 늘리지 않는다.

승인 순서:

| 순서 | 할 일 | 승인 |
|---|---|---|
| 1 | 전환 시점에 남아 있는 스위치 전부(없앨 예정인 것 포함)의 값 확인과 기록 | Owner 확인 |
| 2 | 기대값 파일(남은 스위치만), 민감정보 검사, 브라우저 확인 시험, 필드 계약 장치, 동시 실행 그룹을 담은 FE PR | FE PR 검수. 기대값의 값 변경은 Owner 승인 PR(10.4) |
| 3 | 되돌리기 시험(운영 반영 1회) | Owner 별도 승인 |
| 4 | 최소 권한 Cloudflare 토큰 발급과 Workers Builds 자동 연결 끊기 | Owner 별도 승인 |
| 5 | GitHub Actions 자동 배포 첫 실행과 확인 | Owner 별도 승인(운영 반영 2회째) |

- 자동 승격과 자동 복구 방식(B2) 자체가 FE 문서의 기존 결정("versions upload 확정, 자동 복귀 안 함", 직접 확인)을 바꾼다. 이 결정 변경은 Owner 결정이 필요하다. Production branch 변경이 실제로 필요할 때만 승인 순서 표에 한 줄을 추가한다.
- Workers Builds에 자동 복구 기능이 있는지는 UNKNOWN이다.

### 10.6 자동 복구 규칙 (단일 기준, Lambda 포함)

이 규칙은 FE와 Lambda(10.7)에 같이 적용한다.

1. 복구 대상은 **이 실행이 시작할 때 기록한 현재 운영 버전 하나**뿐이다.
2. 복구 직전에 현재 운영 버전이 이 실행이 승격한 버전과 같은지 확인한다. 다르면 복구하지 않고 "확인 안 됨"으로 끝낸다.
3. 복구 대상 버전의 공개 스위치 값이 현재 기대값 파일과 다르거나 확인할 수 없으면 자동 복구하지 않고 "실패: 사람 확인 필요"로 끝낸다. 되돌릴 버전에 지금은 없앤 스위치가 있으면, 그 버전의 공개 상태가 지금과 같다고 기록으로 확인될 때만 자동 복구한다. 기록으로 확인하지 못하면 같은 "실패: 사람 확인 필요"로 끝낸다. Lambda는 아래 10.7 비교 기준이 정해질 때까지 자동 복구를 켜지 않는다.
4. 자동 복구는 1회만 한다. 두 번째 실패는 사람에게 넘긴다.
5. 웹만 되돌리면 새 Claude 연결이 거부될 수 있다. 이 경우에도 자동 복구하지 않는다.
6. DB 변경이 포함된 배포는 자동 복구하지 않는다(7절).
7. 한계: 대조와 복구 사이에 외부 변경이 끼는 틈은 이 규칙으로 막지 못한다. 이 틈은 알려진 한계로 적는다.
8. 정책 시행 뒤 되돌리는 버전은 현재 시행 중인 정책 버전을 담고 있어야 한다. 담고 있지 않거나 확인할 수 없으면 자동으로 되돌리지 않고 "실패: 사람 확인 필요"로 끝낸다(2.1 정책 시행).

### 10.7 로그인·회원·공개 MCP Lambda 자동 배포 요구 조건

- 공통 워크플로: platform-infra `.github/workflows/dev-lambda-release.yml`(재사용, `workflow_call`만, 기본 꺼짐. 절차는 `docs/dev-lambda-release.md`, 직접 확인). 허용 목록 확장은 다른 Writer가 맡는다. 현재 허용 목록은 finance·carelog·document-hub뿐이다(직접 확인).
- 요구 조건(이 문서는 조건만 적는다):
  1. 고정 번호 버전으로 게시하고, 별칭(alias)만 옮긴다.
  2. **진입점이 별칭을 가리킨다.** 호출 경로가 함수 본체를 직접 가리키면 별칭을 옮겨도 실제 트래픽은 옛 코드다(거짓 성공). 이 변경은 AWS 변경이므로 Owner 별도 승인이다.
  3. 자동화를 켠 뒤에는 수동 업로드를 금지한다. 두 경로가 함께 배포하면 어느 쪽이 실제 버전인지 알 수 없다.
  4. 실행 중 함수가 어떤 커밋인지 표시하고(설명 또는 태그), 배포 뒤 읽어 확인한다.
  5. 배포 뒤 상태 확인과 실제 요청 시험을 통과해야 "배포됨"이다. 요청 시험은 전용 시험 계정으로 읽기 중심으로 한정하고 쓰기 시험은 하지 않는다.
  6. 실패하면 10.6 규칙으로 이전 게시 버전을 복구한다.
  7. Terraform이 코드를 되돌리지 않게 소유권을 나눈다. Terraform은 함수 설정(역할, 환경 변수 이름)만 맡고, 게시 버전과 별칭은 워크플로만 맡는다. 구현 방법은 설계 단계에서 정한다(UNKNOWN).
  8. 공개 Function URL과 권한은 이 계약에서 바꾸지 않는다. 만드는 것은 별도 승인이다. 현재 Function URL 없이 연결되어 있는지도 확인해야 한다(UNKNOWN).
  9. 비교 기준(Lambda 기대값): 환경 변수 이름 집합과 값의 같음·다름, 역할, 런타임, 메모리, 제한 시간을 비교한다. 값과 해시는 기록에 남기지 않는다. 이 기준이 정해지기 전에는 자동 복구를 켜지 않는다.
  10. 제품별로 한 번에 한 배포만 허용한다(제품마다 동시 실행 그룹 하나).

## 11. 이 문서가 하지 않은 것

- Cloudflare 대시보드, GitHub environment 승인자(403), AWS 함수 상태: 직접 확인하지 않았다. AWS 함수 상태는 Main 확인이다.
- 배포된 화면의 실제 커밋과 현재 공개 스위치 값: UNKNOWN.
- platform-services PR 205 병합 커밋의 배포 결과: 확인하지 않았다.
- 공개 Lambda의 호출 진입점(별칭 사용 여부)과 실제 배포 명령: UNKNOWN.
- 재사용 워크플로의 deploy_mode 값: UNKNOWN.
- Workers Builds의 자동 복구 지원과 Version ID 출력: UNKNOWN.
- 기존 환경의 보호 상태(삭제 방지, 백업, 권한, 비밀 교체, 한도 등)는 비공개 점검 결과로 확인한다. 이 문서에는 적지 않는다.
- 배포·복구·자동 시험: NOT_RUN.
- 브랜치 생성, AWS Apply, 환경 생성, Cloudflare 연결 변경, DB 이전, 운영 Cutover: 실행하지 않았다(승인 없음).
- 독립 Review: NOT_RUN(Writer 자체 점검만 함).

## 12. 2027년 3월 전환 설계

목표 구조(Owner 2026-12-28): 현재 단계 목표는 "dev 병합 → 기존 DEV 공개 Beta 자동 배포"다. 출시 뒤 "dev 병합 → 신규 DEV 자동 배포", "main → 기존 환경에서 전환된 PROD 관리자 승인 후 자동 배포". 근거 원칙: RPL-387(운영 트래픽·운영 데이터를 가진 DB는 PROD, 애매하면 PROD)과 Owner 2026-12-28 지시("PROD 리소스 신규 생성 금지").

### 연결의 정의 (이 절에 한 번만 적는다)

- **연결** = 배포 워크플로가 고르는 **GitHub environment** + 그 environment가 가진 변수·비밀·SSM 경로.
- 대상 environment는 ref(브랜치)별로 고른다. dev는 DEV environment, main은 PROD 취급 environment를 고른다.
- 변수, 비밀, SSM 경로는 environment 단위로 둔다. 같은 이름의 값이라도 environment마다 따로 둔다.
- 그러면 dev의 설정 변경은 main 병합으로 PROD 대상을 바꾸지 못한다. main이 쓰는 environment는 dev 쪽 설정과 섞이지 않는다.

### (a) 기존 환경의 보호 점검

- 이름에 dev가 들어간 자원, IAM 신뢰 정책, 비밀 경로(`/dev/...`)는 전환 뒤에도 이름이 남는다.
- 잘못 배포를 막는 기준은 이름이 아니다. 기준은 **IAM 신뢰 정책**(어느 브랜치·environment가 배포 역할을 맡을 수 있나)과 **연결**(어느 브랜치가 어느 environment에 붙어 있나)이다. 이름을 바꾸면 대부분 자원이 재생성되므로 이름은 그대로 둔다.
- 삭제 방지, 백업과 복원 시험, 경보, 운영자 권한, 비밀 교체, 이용량 한도 같은 보호 상태는 **비공개 점검 결과로 확인한다.** 이 문서에는 적지 않는다.
- 현재 점검 상태: 아직 확인하지 않았다(UNKNOWN).

### (b) 신규 DEV 격리

- 계정 분리(D-2 추천). 새 주소, 새 OAuth 클라이언트, 새 비밀.
- 가짜 데이터만 쓴다. 공개 사용자 데이터를 복사하지 않는다.
- 신규 DEV에 PROD 주소나 PROD 비밀이 없음을 확인하는 시험을 통과해야 한다.
- oh-my-ai-fe 화면은 빌드 시 주소를 바꿀 수 있어야 한다(N4 선행). 코드 상수로 된 주소로 빌드하면 신규 DEV 화면이 공개 PROD 서버와 실사용자 데이터를 부른다.
- 공통 로그인의 신규 DEV는 PROD 인증 어댑터와 섞이지 않는다(D-1 선행 확인).

### (c) Terraform State 전환

- 기존 자원을 다시 만들지 않는다. 기존 State는 PROD 소유로 둔다.
- 신규 DEV는 새 State(다른 계정·백엔드 키)로 시작한다.
- 자원 이름은 바꾸지 않는다(재생성 유발). DEV/PROD 구분은 태그와 문서로만 한다.

### (d) 브랜치 연결 전환 순서

불변 조건: **한 environment에는 어느 순간에도 한 브랜치만 연결된다.** 두 브랜치가 같은 environment에 연결되는 순간이 없다.

| 순서 | 할 일 | 되돌리기 |
|---|---|---|
| 0 | 신규 DEV를 만든다. dev 연결 없음. 가짜 데이터로 확인한다. 선행 조건: N4 검사, 주소의 빌드 변수화, 신규 DEV에 PROD 비밀·주소가 없음을 확인하는 시험 | 신규 DEV 삭제(데이터가 없을 때만) |
| 1 | 배포 동결. 완료 조건: 대기·실행 중인 배포 0건, 해당 워크플로 비활성화, 기존 환경의 IAM 신뢰 정책에서 dev ref와 environment 제외(IAM 신뢰 정책 변경은 운영 세션 한 곳에서만 한다, DEC-085). 공개 Beta 설정은 바뀌지 않는다 | 동결 해제(신뢰 정책 복구 포함) |
| 2 | 기존 환경에서 dev 연결을 해제한다 | 기존 환경에 dev 재연결 |
| 3 | dev를 신규 DEV environment에 연결한다 | 신규 DEV에서 dev 연결 해제 |
| 4 | main을 기존 환경에서 실제 실행 중인 커밋과 맞춘다. 선행 조건: 실행 중 커밋을 확인할 수 있어야 한다(D4, N9 해소). 연결은 아직 없다. 내용 대조 PR 또는 되돌리기 PR로 맞춘다(이력을 지우지 않는다) | 되돌리기 PR |
| 5 | 기존 환경에 main + 승인 연결을 건다. 승인 전에는 배포가 없다 | 연결 해제 |
| 6 | 확인: (f) 시험 통과 | 5단계 연결 해제 후 1단계 상태로 돌아간다 |

- 되돌리기는 역순이다. 예: 3 해제 → 2 재연결 → 1 동결 해제.
- main이 dev보다 앞서 있거나 다른 커밋을 가리키면, 연결 전에 내용 대조 PR이 먼저다.

### (e) 되돌리기와 되돌릴 수 없는 지점

- 0~6단계의 연결, 동결, 자원 생성은 되돌릴 수 있다.
- main 되돌리기는 PR로 한다. main 이력을 지우거나 강제로 바꾸지 않는다.
- **되돌릴 수 없는 지점**: DB 이전과 사용자 데이터 변경, 공개 도메인이나 DNS 변경, OAuth 클라이언트 등록 변경(사용자 재연결 필요), Terraform State 이동 실패, 사용자 데이터 삭제. 이 지점 앞에는 백업 복원 시험과 별도 Owner 승인이 있어야 한다.

### (f) 공개 주소·계정·OAuth 연결이 바뀌지 않았음을 확인하는 시험

전환은 데이터를 옮기지 않는다. 그래서 행 수나 체크섬이 아니라 아래를 확인한다. 전환 전후에 같은 시험을 한다. 시험 계정은 전용 계정이며 읽기 중심으로 한정하고 쓰기 시험은 하지 않는다.

- 공개 도메인이 같은 대상을 가리킨다(DNS 값 동일).
- 같은 테이블과 클러스터 식별자를 그대로 쓴다(데이터 이동 없음).
- 기존 시험 계정이 다시 동의하지 않고 로그인된다.
- 기존 Claude 연결이 다시 동의하지 않고 유지된다.
- OAuth 발급자와 리다이렉트 주소가 같다.
- 남은 공개 스위치 값이 전환 전과 같다(10.4 기대값과 대조, 2.1). 전환 전에 이미 없앤 스위치는 이 항목이 아니라 10.4의 제거 규칙이 맡는다. 전환으로 없앤 스위치가 켜던 기능은 전환 전후 공개 상태가 같은지 기록이나 화면 확인으로 확인한다. 확인하지 못하면 통과로 보지 않는다.

### (g) 단계별 승인

| 단계 | 승인 |
|---|---|
| 우선 검토 전략 채택 | Owner 지정(2026-12-28) 완료. 최종 확정은 별도 |
| 기존 환경 보호 점검 결과 | Owner |
| 0단계: 신규 DEV 환경 생성(AWS Apply) | Owner 별도 승인 |
| 신규 OAuth 클라이언트 등록 | Owner 별도 승인 |
| 1·2단계: 배포 동결과 dev 연결 해제 | Owner 별도 승인 |
| 3단계: dev를 신규 DEV에 연결 | Owner 별도 승인 |
| 4단계: main을 맞추는 PR | PR 검수와 Owner 확인 |
| 5단계: main + 승인 연결 | Owner 별도 승인 |
| Terraform State 이동 | Owner 별도 승인 |
| DB 이전, 운영 Cutover | Owner 별도 승인(DB 변경 Gate) |

## 13. 브랜치 정비 계획

직접 확인한 사실: 원격 브랜치, 커밋 수 비교, 열린 PR은 원격 조회와 REST API로 확인했다. 이 절은 브랜치를 실제로 만들지 않는다.

| 저장소 | 기본 브랜치 | main | 직접 확인한 사실 | 이력상 이유 |
|---|---|---|---|---|
| carelog-be | dev | 없음 | 원격 브랜치는 dev뿐이다. `dev-release.yml`은 dev push와 workflow_dispatch만 트리거한다. 저장소 워크플로 중 main 트리거는 없다 | 커밋 `2b69a80`(2026-12-04)에 "dev 브랜치 rename 전환 기간 동안 main에서도 동작하도록 허용"이 있다. 현재는 허용이 없다. 정확한 결정 기록은 UNKNOWN |
| finance-harness-fe | master | 없음 | master는 dev의 조상이다. dev가 master보다 209 커밋 앞서 있다(master 독자 커밋 0개). master를 대상으로 한 열린 PR은 0개다. dev를 대상으로 한 열린 PR은 5개, 그 밖의 base 1개다 | master가 장기 기준이다. main을 만든 이력은 없다. 이유는 UNKNOWN |

Owner 결정:

- **D-6 carelog-be main**: 추천은 **지금 준비하되 배포 연결 없이 만든다. 시작 커밋은 dev에 배포가 확인된 커밋**(`fd04f77`, 직접 확인)이다. 생성 전 조건: main push로 배포가 시작되는 워크플로가 없어야 한다(현재 직접 확인으로 충족). 실제 생성은 Owner 승인이다.
- **D-7 finance-harness-fe 기본 브랜치**: 추천은 **main을 새로 만들고 master는 읽기 전용 기록으로 남긴다.** 모든 제품의 계약이 main이므로 한 저장소만 예외로 두지 않는다. 생성 전 조건: Cloudflare Production branch와 Preview Builds 설정을 확인한 뒤에만 main을 만든다. 확인할 영향: 기본 브랜치 변경(운영 세션, 별도 승인), Production branch(현재 값 UNKNOWN), master를 대상으로 한 열린 PR 0개(직접 확인), master 보호 규칙(운영 세션 설정). 대안은 master 유지.
- 공통 규칙: 새 main은 배포에 연결하지 않은 상태로 만든다. 보호 규칙과 기본 브랜치 설정은 운영 세션이 바꾸며 별도 Owner 승인을 받는다.
