---
title: 하네스 규칙 강제 지도 (Harness Enforcement Map)
status: draft
implementation_status: not_verifiable
owner: governance
last_reviewed: 2026-12-08
supersedes: []
superseded_by: []
evidence_ref: "oh-my-ai origin/master 230d487 (2026-12-08 읽기 확인)"
source_inputs:
  - "oh-my-ai instructions/harness.md"
  - "oh-my-ai .claude/settings.json, .claude/agents/*.md, .github/workflows/*.yml, scripts/**"
---

# 하네스 규칙 강제 지도

하네스 규칙마다 **어느 층에서 실제로 막히는지**를 한 표에 보여 준다. 규칙이 문서에만 있으면 "약속"이고, 명령이나 CI가 실행을 막을 때만 "장치"다. 이 지도는 약속뿐인 규칙을 찾아 장치로 옮길 순서를 정하는 데 쓴다.

## 층 정의

| 층 | 이름 | 뜻 | 분류 |
|---|---|---|---|
| 1 | 훅 (로컬 실행 차단) | 로컬 세션의 훅·권한 deny가 명령을 실행 전에 막거나 알린다 | 장치 |
| 2 | CI (PR 차단) | GitHub 검사와 서버 설정(브랜치 규칙)이 PR 병합을 막는다 | 장치 |
| 3 | 스크립트 (실행 시 거부) | 운영 스크립트(예: `pr-finish`)가 조건을 못 맞추면 실행을 거부한다 | 장치 |
| 4 | 에이전트 도구 제한 | `.claude/agents`의 `tools`·`disallowedTools`가 에이전트가 쓸 도구를 제한한다 | 장치 |
| 5 | 스킬 (절차) | 스킬 본문의 절차. 사람·모델이 따르기로 약속한다 | 약속 |
| 6 | 상시 문서 (원칙) | 항상 읽히는 instruction의 원칙. 따르기로 약속한다 | 약속 |

## 상태 정의

- **장치로 막음**: 해당 층의 장치가 실행을 막고, 확인된 우회 경로가 없다.
- **일부**: 장치는 있으나 알림만 하거나, opt-in이거나, 수동 실행이거나, 필수 체크가 아니거나, 우회 경로가 있다.
- **약속뿐**: 규칙을 강제하는 장치를 찾지 못했다.

## 갱신 규칙

- 규칙을 장치로 옮기면(훅·CI·스크립트·도구 제한 추가) 이 표의 **상태**와 **근거 위치**를 같은 PR에서 함께 바꾼다.
- 새 규칙을 `instructions/harness.md`에 추가하면 이 표에도 한 행을 추가한다.
- 근거를 찾지 못하면 "약속뿐"으로 적는다. 추측으로 "장치로 막음"을 쓰지 않는다.
- 서버 설정은 API 읽기 결과를 근거로 쓰고, 읽은 날짜를 함께 적는다.
- 표의 기준 SHA(`evidence_ref`)는 조사한 oh-my-ai 커밋이다. 기준이 바뀌면 다시 확인한다.

## 규칙 강제 표

규칙 출처는 `oh-my-ai/instructions/harness.md`의 절이다. 근거 경로는 `oh-my-ai` 기준이다.
"서버 설정"은 GitHub 서버에 적용된 설정을 API로 읽은 결과다.

| 규칙 (절) | 강제 층 | 근거 위치 | 상태 | 위험도 | 다음 후보 |
|---|---|---|---|---|---|
| G1. master 직접 push 금지 (Git / GitHub 작업 원칙) | 2 (서버 설정) + 1 | 서버: ruleset `protect-master`(`pull_request` 규칙, 우회 목록 비어 있음, 읽기 확인). 로컬: `.claude/settings.json` deny `git push origin master*`, `git push *:master*` | 장치로 막음 | 높음 | — |
| G2. master·main force push 금지 (Git / GitHub 작업 원칙) | 2 (서버 설정) + 1 | 서버: ruleset `non_fast_forward`, `deletion`. 로컬: settings deny `git push --force origin *`, `-f*`, `+*` | 장치로 막음 | 높음 | — |
| G3. 작업 브랜치 병합은 rebase만 (Git / GitHub 작업 원칙) | 2 (서버 설정) | 서버: ruleset `allowed_merge_methods=["rebase"]`. 로컬 보조: settings deny `merge_method=merge`·`squash` | 장치로 막음 | 높음 | — |
| G4. 검수한 HEAD SHA에 고정해서만 병합 (Git / GitHub 작업 원칙) | 3 (스크립트) + 1 | `scripts/pr-finish.mjs` `checkPr`: PR head가 검수 SHA와 다르면 `sha_mismatch`로 거부. `scripts/lib/gh-merge-allow.mjs`는 일치할 때만 확인 창을 생략하고 불일치는 무출력 | 일부 | 높음 | 직접 `gh api` PUT에서 `sha`를 생략하면 검사가 없다. 층 3에서 pr-finish 경로 필수화 (RPL-366 관련) |
| G5. CI 전부 성공 후에만 병합 (Git / GitHub 작업 원칙) | 3 (스크립트) + 2 (서버 설정) | `scripts/pr-finish.mjs`: `check_failed`, `no_checks`로 거부. 서버: ruleset에 `required_status_checks` 없음 (읽기 확인) | 일부 | 높음 | 서버 ruleset에 필수 상태 체크 등록. 현재 빨간 체크가 서버 병합을 막지 않는다 |
| G6. 보호 규칙 파일 변경은 Owner 승인 후 병합 (Git / GitHub 작업 원칙) | 2 (CI) | `.github/workflows/rules-snapshot-owner-approval-pr.yml`, `rules-snapshot-owner-approval.yml`(`startup_failure`, RPL-335), `scripts/ci/check-rules-snapshot-approval.mjs`. 병합 직전 재평가는 문서 명령을 사람이 실행 | 일부 | 높음 | 해당 검사를 서버 필수 체크로 지정. 병합 직전 재평가를 pr-finish가 실행 |
| G7. 독립 Reviewer의 MERGE_READY 없이 병합 금지 (Core 플랫폼 계약, 린 개발) | 3 (스크립트) | 근거 없음. `scripts/pr-finish.mjs`는 "병합 허용 여부는 판단하지 않는다"고 명시한다 | 약속뿐 | 높음 | 층 3: pr-finish가 고정 HEAD의 검수 영수증을 대조 (RPL-366 진행 중) |
| G8. 검수 후 HEAD가 바뀌면 변경 범위 Delta 재검수 (Core 플랫폼 계약, 검수와 HEAD) | 3 (스크립트) | 근거 없음. pr-finish는 SHA 일치만 본다 | 약속뿐 | 보통 | 층 3: 영수증 SHA와 병합 SHA 대조 + Delta 판정 필수화 (RPL-366 범위 포함 여부 확인 필요) |
| G9. 병합 승인은 세션 간 전달(relay)로 만들 수 없음 (Core 플랫폼 계약, RPL-296) | 3 (스크립트) | 근거 없음. pr-finish는 Owner 승인을 확인하지 않는다 | 약속뿐 | 높음 | 층 3: Owner 확인 대상 PR에서 pr-finish가 Owner 리뷰 기록을 확인 (티켓 미정) |
| G10. 재작성 후 push는 기대 SHA를 명시한 force-with-lease만 (Git / GitHub 작업 원칙) | 1 (훅) | `.claude/settings.json` allow: `git push --force-with-lease origin feat/*`, `fix/*`, `chore/*`, `split/*` 등 자동 허용. 기대 SHA 명시 강제 없음. deny는 master·main만 | 일부 | 높음 | 층 1 훅: `--force-with-lease=<branch>:<sha>` 형식이 없으면 차단. allow에서 lease 단독 패턴 제거 검토 |
| G11. Writer는 PR 생성·병합·세션 도구 사용 금지 (Core 플랫폼 계약, F4·역할 격리) | 4 (도구 제한) + 1 | `.claude/agents/harness-writer.md`: `tools`에 MCP·Agent 없음, `disallowedTools: Agent`. 계약 테스트 `scripts/test-writer-agent-tools.mjs`(CI baseline 실행). Bash는 허용이라 `gh pr create`를 막지 못함. 런타임에서 도구가 실제로 숨겨지는지는 테스트 주석상 NOT_RUN | 일부 | 높음 | 층 1: settings deny에 PR 생성·병합 명령 추가 검토 |
| G12. Reviewer는 읽기 전용 (Core 플랫폼 계약, 독립 검수) | 4 (도구 제한) | `.claude/agents/independent-reviewer.md`: `disallowedTools: Write, Edit`. `tools`에 Bash 포함, 읽기 전용은 지시문으로만 강제 | 일부 | 보통 | 층 1 훅: Reviewer의 Bash에서 커밋·push·비GET `gh api` 차단 |
| G13. 착수 전 기존 Jira 이슈 확인 (Core 플랫폼 계약, Jira-first) | 1 (훅, advisory) | `scripts/lib/jira-first-development-intent.mjs`는 "Advisory-only". `.github/workflows/validate-jira-first-preflight.yml`은 라우팅 회귀 테스트 (RPL-371 진행 중) | 일부 | 보통 | 층 3: 위임·착수 스크립트가 Jira 키 없으면 거부 (RPL-371 연결) |
| G14. 브랜치·커밋·PR 제목에 Jira 키 (spec·결정·세션 — 원칙) | 1 (pre-push, opt-in) | `hooks/git-identity/pre-push` → `scripts/jira-tracking-pre-push.mjs`. opt-in 마커가 있는 저장소만 검사하며 `setup.sh`에 연결되지 않는다 (훅 헤더 기록). RPL-371 진행 중 | 일부 | 보통 | 층 2: PR 제목 Jira 키 검사 workflow 추가 (RPL-371 연결) |
| G15. git author·committer 계정 확인 (Git / GitHub 작업 원칙) | 1 (pre-commit·pre-push, opt-in) | `scripts/git-identity-guard.mjs`: "실수 차단기, 우회 불가 통제가 아니다"라고 명시. opt-in | 일부 | 보통 | 설치 기본값 승격 검토 (개인 계정 정책과 충돌 여부 먼저 확인) |
| G16. 커밋 메시지 한국어, 커밋 단독 설명 가능, 잡음 커밋 정리 (Git / GitHub 작업 원칙) | 6 (상시 문서) | 근거 없음 | 약속뿐 | 낮음 | 층 2 commit-msg 검사 (필요성 낮음, 보류) |
| G17. PR 본문에 `Spec:` 줄 또는 `영향 없음` 사유, Jira 키 (spec·결정·세션 — 원칙) | 2 (CI) | `.github/PULL_REQUEST_TEMPLATE.md`에 문구 있음. `Spec:` 문자열을 검사하는 workflow 없음 | 약속뿐 | 보통 | 층 2: PR 본문 필수 항목 검사 workflow |
| G18. 같은 공유 파일 PR 1개, 실행 중 PR 3개 이하(권고, RPL-549: Owner 병합만 기다리는 PR 제외, PR 개수만으로 독립 업무·CI를 막지 않음), stacked PR 지양 (Core 플랫폼 계약, 동시 진행 PR 상한) | 2 (CI) | 근거 없음. PR 템플릿의 "PR 의존성" 체크박스만 있음 | 약속뿐 | 낮음 | 층 2: 열린 PR 수·변경 파일 충돌 검사 (필요성 확인 후 결정) |
| H1. 생성물 직접 수정 금지, 원본 수정 후 `make instructions` (Execution Policy, 배치 규칙) | 2 (CI) + 1 (pre-commit) | `.github/workflows/validate-dev-main-flow.yml` 118행 부근: `make instructions` 후 `git diff --exit-code`로 생성물 드리프트 실패. `hooks/pre-commit`: 원본 변경 시 자동 재생성·스테이징 (설치된 저장소에서만 동작). 이 CI 검사는 서버 필수 체크가 아니다 | 일부 | 보통 | 해당 검사를 서버 필수 체크로 지정 (G5와 같은 조치) |
| H2. 목록 밖 파일(다른 세션의 dirty 파일)을 PR에 섞지 않음 (Git / GitHub 작업 원칙) | 6 (상시 문서) | `.github/PULL_REQUEST_TEMPLATE.md` 체크박스만 있음 | 약속뿐 | 보통 | 층 2: PR 변경 파일 목록과 본문 목록 대조 |
| H3. 하네스 산출물 등록 cascade (`MINE.md` 등, 하네스 용어 cascade) | 3 (스크립트) | `scripts/cascade-check.sh` 존재. `.github`, `hooks/pre-commit`, `setup.sh`에서 호출하는 근거 없음 (수동 실행) | 약속뿐 | 보통 | 층 2: baseline workflow 또는 pre-commit에 `cascade-check.sh` 연결 |
| S1. 비밀값·credentials 커밋 금지 (Execution Policy, 보안) | 1 (`.gitignore`) + 2 | `.gitignore`: `.env`, `*.credentials.json`, `profiles/local/` 등 파일 이름 기반. 파일 내용 secret 스캔 workflow 없음 | 일부 | 높음 | 층 2: secret 스캔 CI 추가 (도구·정책 결정 필요) |
| S2. 내부 계획·가격·비공개 결정을 공개 저장소에 커밋 금지 (문서 산출물 추적 정책) | 6 (상시 문서) | `.gitignore`에 `docs/strategy/`, `docs/internal/`, `docs/roadmap-private/`만 있음. 가격·사업 문서 패턴 없음. 내용 검사 없음 | 약속뿐 | 높음 | 층 1: pre-commit 경로 차단 또는 층 2: 금칙 경로·문구 검사 |
| S3. 파괴적 명령은 승인 없이 실행 금지 (Execution Policy) | 6 (상시 문서) | `.claude/settings.json` deny는 git push·merge 명령만 있음. `rm -rf`, `git reset --hard` 등 차단 없음. 실행 확인은 런타임 권한 기본값에 의존 | 약속뿐 | 높음 | 층 1: PreToolUse 훅에서 파괴적 명령 패턴을 승인 전 차단 (티켓 필요) |
| O1. 승인 없는 고비용 모델로 대체 금지 (모델 정책, F4·역할 격리) | 2 (CI) | `.github/workflows/rpl-116-agent-manifest-guard.yml`, `scripts/lib/agent-manifest-guard.mjs`. 모델 정책 검사는 `requireModelPolicy`를 명시할 때만 켜진다(기본 꺼짐). 실제 런타임 모델은 검증 불가라고 주석에 적혀 있음 | 일부 | 보통 | 층 2: 정책 검사를 기본 활성화 (RPL-116 범위) |
| O2. 결과가 불명확하면 자동 재시도 금지, Writer 종료 시 Resume 또는 BLOCKED (F4·역할 격리) | 5 (스킬) | 절차는 `adaptive-goal-closure` 스킬 소관. 자동 재시도를 막는 실행기 장치 없음 | 약속뿐 | 보통 | 층 3: 위임 실행기에 재시도 상한과 중단 조건 추가 |
| C1. 사람에게 하는 보고는 한국어 (대화 규칙, RPL-326) | 1 (Stop 훅) | `scripts/lib/korean-report-guard.mjs`: 영어 위주이면 1회 재작성 요청, 오류 시 통과(fail-open), 재차단 없음. 등록은 `scripts/merge-runtime-hooks.mjs`가 사용자 설정에 머지 | 일부 | 낮음 | — |
| C2. 위임 프롬프트에 `Preflight: senior` 줄, 병렬 분할, 시간 제한 (Core 플랫폼 계약, Prompt Preflight) | 1 (훅, advisory) | `scripts/prompt-preflight-hook.mjs`(RPL-261): "차단하지 않는다", 입력 오류 시 조용히 통과 | 일부 | 보통 | 층 3: 위임 스크립트가 해당 줄 없으면 거부 |
| C3. 번호만 쓰는 보고 경고 (RPL-351, 대기) | 1 (훅, advisory) | 근거 없음 (RPL-351 대기) | 약속뿐 | 낮음 | RPL-351 완료 시 층 1 advisory 훅 |
| C4. 쉬운 말 보고, 한 줄 한 사실, 결정은 질문 박스 (대화 규칙) | 6 (상시 문서) | 근거 없음. 정본 `docs/harness/communication-spec.md`는 문서 | 약속뿐 | 낮음 | 층 1 Stop 훅 확장은 오탐이 커서 보류 |
| C5. AI가 새 세션을 직접 만들지 않음 (spec·결정·세션 — 원칙) | 6 (상시 문서) | Writer 도구 제한만 있음(G11). 메인 세션 도구 제한 근거 없음 | 약속뿐 | 보통 | 층 4: Main 에이전트 `disallowedTools`에 세션 생성 도구 추가 (해당 도구 이름은 런타임 의존, UNKNOWN) |

## 집계

| 상태 | 개수 |
|---|---|
| 장치로 막음 | 3 |
| 일부 | 14 |
| 약속뿐 | 14 |
| 합계 | 31 |

## 약속뿐 중 위험 높은 순 상위 5개

| 순위 | 규칙 | 위험도 | 옮길 층 | 연결 |
|---|---|---|---|---|
| 1 | G7. 독립 검수 MERGE_READY 없이 병합 금지 | 높음 | 층 3 스크립트: pr-finish가 고정 HEAD 검수 영수증을 대조 | [RPL-366](https://ranikunlabs.atlassian.net/browse/RPL-366) 검수 영수증 병합 거부 (진행 중). 병합 거부 기능이 이 규칙을 직접 막는다 |
| 2 | G9. 병합 승인은 전달(relay)로 만들 수 없음 | 높음 | 층 3 스크립트: Owner 확인 대상 PR에서 pr-finish가 Owner 리뷰 기록 확인 | 티켓 미정. 승인 방식 결정 후 티켓 제안 필요 |
| 3 | S2. 내부 계획·가격 정보의 공개 커밋 금지 | 높음 | 층 1 pre-commit 경로 차단 + 층 2 금칙 경로 검사 | 티켓 미정 |
| 4 | S3. 파괴적 명령의 승인 없는 실행 | 높음 | 층 1 PreToolUse 훅: 파괴적 명령 패턴 차단 | 티켓 미정 |
| 5 | G8. 검수 후 HEAD 변경 시 Delta 재검수 | 보통 (검수 무력화 연결) | 층 3 스크립트: 영수증 SHA와 병합 SHA 대조, Delta 판정 필수화 | [RPL-366](https://ranikunlabs.atlassian.net/browse/RPL-366) 범위 포함 여부 확인 필요 |

참고: 상위 5개에 들지 않았지만 "일부" 중 위험 높은 항목은 G4, G5, G6, G10, S1이다. 특히 G5는 서버에 필수 상태 체크가 없어 빨간 CI가 서버 병합을 막지 못한다. G10은 허용 목록이 SHA 없는 force-with-lease를 자동 허용한다.

## 진행 중 티켓 연결

| 티켓 | 상태 | 연결 규칙 | 설명 |
|---|---|---|---|
| [RPL-366](https://ranikunlabs.atlassian.net/browse/RPL-366) | 진행 중 | G4, G7, G8 | 검수 영수증 병합 거부. 약속뿐 규칙을 층 3 장치로 옮기는 첫 후보 |
| [RPL-371](https://ranikunlabs.atlassian.net/browse/RPL-371) | 진행 중 | G13, G14 | Jira 가드 우회 수정. Jira-first와 Jira 키 검사를 강화한다 |
| [RPL-351](https://ranikunlabs.atlassian.net/browse/RPL-351) | 대기 | C3 | 번호만 쓰는 보고에 경고를 붙인다 |

## 미확인 (UNKNOWN / NOT_RUN)

- UNKNOWN: 사용자 로컬 설정(`~/.claude/settings.json`, Codex 설정)에 실제로 등록된 훅은 이 저장소로 확인할 수 없다. 표의 훅 상태는 저장소 코드 기준이다.
- UNKNOWN: 런타임에서 `harness-writer`의 도구 제한이 실제로 적용되는지 확인하지 않았다 (테스트 주석상 에이전트 재로드 후 확인 필요).
- UNKNOWN: GitHub merge API의 `sha` 파라미터가 서버에서 검사되는지 실행하지 않았다. 문서 동작으로만 기록했다. (NOT_RUN)
- UNKNOWN: 실제 병합 시도로 ruleset 차단을 재현하지 않았다. 서버 설정은 읽기 결과만 기록했다. (NOT_RUN)
- 서버 브랜치 보호: 고전 보호 API는 `Branch not protected`(404)다. 규칙은 ruleset `protect-master`로 적용돼 있다. 이 ruleset에는 필수 상태 체크가 없다.
- 다른 저장소(`harness-foundation-docs`, `carelog-be` 등)의 CI는 이 지도 범위에 넣지 않았다.

