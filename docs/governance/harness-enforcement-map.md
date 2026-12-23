---
title: 하네스 규칙 강제 지도 (Harness Enforcement Map)
status: draft
implementation_status: not_verifiable
owner: governance
last_reviewed: 2026-12-23
supersedes: []
superseded_by: []
evidence_ref: "oh-my-ai origin/dev 07c602e0 (2026-12-23 읽기 확인)"
source_inputs:
  - "oh-my-ai instructions/harness.md"
  - "oh-my-ai .claude/settings.json, claude/settings.json, config/review-policy.json, .claude/agents/*.md, .github/workflows/*.yml, scripts/**"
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
"서버 설정"은 GitHub 서버에 적용된 설정을 API로 읽은 결과다(2026-12-23 읽기).

훅에는 공통 전제가 있다.

- "병합 가드"는 `scripts/lib/merge-boundary-guard.mjs`, "push 가드"는 `scripts/lib/push-guard.mjs`다. 둘 다 훅을 등록한 Claude 세션의 Bash 명령만 검사한다.
- 훅 실행이 실패했을 때도 막을지(`onFailure`)는 등록된 설정이 정한다. 원본 `claude/settings.json`에는 있지만, 설치마다 등록 상태가 다르다.
- 그래서 훅만으로 지키는 규칙은 "일부"로 적는다.

| 규칙 (절) | 강제 층 | 근거 위치 | 상태 | 위험도 | 다음 후보 |
|---|---|---|---|---|---|
| G1. master 직접 push 금지 (Git / GitHub 작업 원칙) | 2 (서버 설정) + 1 | 서버: ruleset `protect-master-ref`(master), `protect-dev`(dev), `protect-main`(main)의 `pull_request` 규칙, 우회 목록 비어 있음. 로컬: push 가드가 세 브랜치 직접 push를 거부하고 `.claude/settings.json` deny가 보조한다 | 장치로 막음 | 높음 | — |
| G2. master·main force push 금지 (Git / GitHub 작업 원칙) | 2 (서버 설정) + 1 | 서버: 위 세 ruleset의 `non_fast_forward`, `deletion`. 로컬: push 가드가 강제 push를 거부하고 settings deny가 보조한다. push 가드의 남은 빈틈은 수정 중이다(RPL-392) | 장치로 막음 | 높음 | — |
| G3. 작업 브랜치 병합은 rebase만 (Git / GitHub 작업 원칙) | 2 (서버 설정) + 1 | 서버: dev·master ruleset `allowed_merge_methods=["rebase"]`. main은 승격용이라 `["merge"]`. 로컬 보조: 병합 가드가 정책과 다른 병합 방식을 거부. 에픽 브랜치는 G19 | 장치로 막음 | 높음 | — |
| G4. 검수한 HEAD SHA에 고정해서만 병합 (Git / GitHub 작업 원칙) | 3 (스크립트) + 1 | `scripts/pr-finish.mjs` `checkPr`: PR head가 지정 SHA와 다르면 `sha_mismatch`로 거부. 병합 가드: `sha`가 없거나 40자리가 아니거나 PR head와 다르면 거부 | 일부 | 높음 | 훅이 등록되지 않은 경로의 보완 방법 검토 |
| G5. CI 전부 성공 후에만 병합 (Git / GitHub 작업 원칙) | 2 (서버 설정) + 3 + 1 | 서버: 필수 상태 체크 `validate-source`, `All scripts/test-* on Node 22` 두 개(dev·master·main). `scripts/pr-finish.mjs`: `check_failed`, `no_checks`로 거부. 병합 가드: 실패·미완료 체크가 있으면 거부 | 일부 | 높음 | 서버는 두 개 밖의 체크를 요구하지 않는다. 필수로 올릴 체크 검토 |
| G6. 보호 규칙 파일 변경은 Owner 승인 후 병합 (Git / GitHub 작업 원칙) | 1 + 3 + 2 (CI) | 병합 가드: Owner 확인 경로가 바뀐 PR은 거부하고, 조건을 모두 갖춘 경우만 Owner 확인 창으로 넘긴다. `scripts/pr-finish.mjs`도 같은 판정으로 거부. CI: `rules-snapshot-owner-approval-pr.yml`, `rules-snapshot-owner-approval.yml`(최근 실행 4건 성공)이 승인 여부를 검사하지만 서버 필수 체크가 아니다 | 일부 | 높음 | 해당 검사를 서버 필수 체크로 지정 |
| G7. 검수 필수(required) 저장소는 독립 Reviewer의 MERGE_READY 없이 병합 금지 (Core 플랫폼 계약, 린 개발) | 1 + 3 (스크립트) | `config/review-policy.json` `review.mode` 기본값은 `advisory`이고 `required`로 등록된 저장소는 없다. 병합 가드와 `pr-finish`는 `required` 저장소와 에픽 PR(G19)에서 같은 HEAD의 PR 검수 기록이 없으면 거부한다. 병합 가드는 Owner 확인 창으로 넘기기 전에도 확인한다. 그 밖의 PR은 검수 없이 병합할 수 있다. 검수 영수증 대조 방식은 폐지됐다(RPL-401) | 일부 | 높음 | — (저장소별 모드는 정책 설정으로 정한다) |
| G8. 검수 후 HEAD가 바뀌면 변경 범위 Delta 재검수 (Core 플랫폼 계약, 검수와 HEAD) | 1 + 3 (스크립트) | G7과 같은 범위에서 다른 HEAD의 검수 기록은 인정하지 않고 거부한다. 기본값인 advisory 저장소의 일반 PR은 확인하지 않는다. Delta 범위가 맞는지 판정하는 장치는 없다 | 일부 | 보통 | — |
| G9. 병합 승인은 세션 간 전달(relay)로 만들 수 없음 (Core 플랫폼 계약, RPL-296) | 1 + 3 (스크립트) | Owner 확인 대상 PR에서 병합 가드는 같은 HEAD의 Owner GitHub 승인(켜진 저장소만, 현재 꺼짐)이나 Owner 확인 창만 인정하고, 하위 에이전트 요청은 확인 창으로 넘기지 않는다. `pr-finish`는 확인 창 없이 거부한다 | 일부 | 높음 | — |
| G10. 재작성 후 push는 기대 SHA를 명시한 force-with-lease만 (Git / GitHub 작업 원칙) | 1 (훅) | push 가드: lease 없는 강제 push를 거부하고 보호 브랜치는 lease도 거부한다. 작업 브랜치에서 기대 SHA를 명시했는지는 강제하지 않으며, `.claude/settings.json` allow도 SHA 없는 lease 패턴을 자동 허용한다. push 가드의 남은 빈틈은 수정 중이다(RPL-392) | 일부 | 높음 | 층 1 훅: 기대 SHA가 없는 lease 거부. allow의 lease 단독 패턴 제거 검토 |
| G11. Writer는 PR 생성·병합·세션 도구 사용 금지 (Core 플랫폼 계약, F4·역할 격리) | 4 (도구 제한) + 1 | `.claude/agents/harness-writer.md`: `tools`에 MCP·Agent 없음, `disallowedTools: Agent, NotebookEdit`. 계약 테스트 `scripts/test-writer-agent-tools.mjs`(CI baseline 실행). Bash는 허용이라 PR 생성은 역할 기준으로 막지 못한다. 병합에는 병합 가드의 일반 조건만 적용된다. 런타임에서 도구가 실제로 숨겨지는지는 테스트 주석상 NOT_RUN | 일부 | 높음 | 층 1: Writer의 PR 생성·병합 명령 차단 검토 |
| G12. Reviewer는 읽기 전용 (Core 플랫폼 계약, 독립 검수) | 4 (도구 제한) | `.claude/agents/independent-reviewer.md`: `disallowedTools: Write, Edit`. `tools`에 Bash 포함, 읽기 전용은 지시문으로만 강제 | 일부 | 보통 | 층 1 훅: Reviewer의 Bash에서 커밋·push·비GET `gh api` 차단 |
| G13. 착수 전 기존 Jira 이슈 확인 (Core 플랫폼 계약, Jira-first) | 1 (훅, advisory) | `scripts/lib/jira-first-development-intent.mjs`는 "Advisory-only"로 안내만 한다. `.github/workflows/validate-jira-first-preflight.yml`은 라우팅 회귀 테스트. 착수 뒤 키 없는 push·PR 생성은 G14에서 다룬다 | 일부 | 보통 | 층 3: 위임·착수 스크립트가 Jira 키 없으면 거부 |
| G14. 브랜치·커밋·PR 제목에 Jira 키 (spec·결정·세션 — 원칙) | 1 (훅) + 2 (CI) | `scripts/lib/jira-tracking-guard.mjs`: 표시 파일로 켠 저장소와 클라우드 세션의 우리 조직 저장소에서 키 없는 push·PR 생성을 거부. 내부 오류 때는 경고하고 통과시킨다. `hooks/git-identity/pre-push`는 opt-in이며 `setup.sh`에 연결되지 않는다. CI `.github/workflows/pr-key-check.yml`: PR 제목과 브랜치 이름 어디에도 키가 없으면 실패하지만 서버 필수 체크가 아니다. 커밋 제목은 보지 않는다 | 일부 | 보통 | `pr-key-check`를 서버 필수 체크로 지정 |
| G15. git author·committer 계정 확인 (Git / GitHub 작업 원칙) | 1 (pre-commit·pre-push, opt-in) | `scripts/git-identity-guard.mjs`: "실수 차단기, 우회 불가 통제가 아니다"라고 명시. 직접 켠 저장소에서만 매핑과 다른 계정의 커밋·push를 거부한다(`setup.sh`에 연결되지 않음). CLI의 status는 현재 저장소의 연결 상태를 보여 줄 뿐 막지 않는다(RPL-151) | 일부 | 보통 | 설치 기본값 승격 검토 (개인 계정 정책과 충돌 여부 먼저 확인) |
| G16. 커밋 메시지 한국어, 커밋 단독 설명 가능, 잡음 커밋 정리 (Git / GitHub 작업 원칙) | 6 (상시 문서) | 근거 없음 | 약속뿐 | 낮음 | 층 2 commit-msg 검사 (필요성 낮음, 보류) |
| G17. PR 본문에 `Spec:` 줄 또는 `영향 없음` 사유, Jira 키 (spec·결정·세션 — 원칙) | 3 (스크립트, 수동) | `scripts/pr-body-key-check.mjs`는 제목과 본문의 Jira 키가 어긋나면 경고만 한다. 직접 실행해야 하고 막지 않는다. `Spec:` 줄을 검사하는 장치는 없다. `.github/PULL_REQUEST_TEMPLATE.md`에도 `Spec:` 항목이 없다 | 일부 | 보통 | 층 2: PR 본문 필수 항목 검사 workflow |
| G18. 같은 공유 파일 PR 1개, 실행 중 PR 3개 이하(권고, RPL-549: Owner 병합만 기다리는 PR 제외, PR 개수만으로 독립 업무·CI를 막지 않음), stacked PR 지양 (Core 플랫폼 계약, 동시 진행 PR 상한) | 2 (CI) | 근거 없음. PR 템플릿의 "PR 의존성" 체크박스만 있음 | 약속뿐 | 낮음 | 층 2: 열린 PR 수·변경 파일 충돌 검사 (필요성 확인 후 결정) |
| G19. 등록된 에픽만 병합 대상으로 쓰고, 에픽 → dev는 전체 변경으로 다시 판정 (Core 플랫폼 계약, RPL-629) | 1 + 3 (스크립트) | `scripts/lib/merge-boundary.mjs`를 병합 가드와 `pr-finish`가 함께 쓴다. 에픽 등록이 없는 저장소, 형식이 다른 에픽 이름, 에픽끼리의 병합을 거부한다. 에픽 PR은 검수 모드와 무관하게 같은 HEAD의 검수 기록과 체크 통과가 필요하다. 에픽 브랜치의 서버 설정은 확인하지 않았다(UNKNOWN) | 일부 | 높음 | 에픽을 쓰는 저장소의 서버 설정 확인 |
| H1. 생성물 직접 수정 금지, 원본 수정 후 `make instructions` (Execution Policy, 배치 규칙) | 2 (CI, 서버 필수 체크) + 1 (pre-commit) | `.github/workflows/validate-dev-main-flow.yml`의 `validate-source`: `make instructions` 후 `git diff --exit-code`로 `MINE.md`, `AGENTS.md`, `CLAUDE.md`, `claude/CLAUDE.md`, `skills/skill-index.json` 불일치를 실패 처리. 서버 필수 체크라 실패하면 병합할 수 없다. `hooks/pre-commit`: 원본 변경 시 자동 재생성 (설치된 저장소에서만 동작) | 장치로 막음 | 보통 | — |
| H2. 목록 밖 파일(다른 세션의 dirty 파일)을 PR에 섞지 않음 (Git / GitHub 작업 원칙) | 6 (상시 문서) | `.github/PULL_REQUEST_TEMPLATE.md` 체크박스만 있음 | 약속뿐 | 보통 | 층 2: PR 변경 파일 목록과 본문 목록 대조 |
| H3. 하네스 산출물 등록 cascade (`MINE.md` 등, 하네스 용어 cascade) | 2 (CI) + 3 (스크립트, 수동) | 스킬 등록은 H1의 `validate-source`가 `MINE.md`를 다시 만들어 불일치를 막는다. 스킬이 아닌 산출물은 `scripts/cascade-check.sh`가 검사하지만 CI·훅·`setup.sh`에서 호출하지 않는다 (수동 실행) | 일부 | 보통 | 층 2: baseline workflow 또는 pre-commit에 `cascade-check.sh` 연결 |
| S1. 비밀값·credentials 커밋 금지 (Execution Policy, 보안) | 1 (`.gitignore`) + 2 | `.gitignore`: `.env`, `*.credentials.json`, `profiles/local/` 등 파일 이름 기반. 파일 내용 secret 스캔 workflow 없음 | 일부 | 높음 | 층 2: secret 스캔 CI 추가 (도구·정책 결정 필요) |
| S2. 내부 계획·가격·비공개 결정을 공개 저장소에 커밋 금지 (문서 산출물 추적 정책). DEC-198 발효와 `harness.md` 변경 뒤 민감정보 기준으로 전환 예정(아래 "S2 기준의 발효 조건") | 6 (상시 문서) | `.gitignore`에 `docs/strategy/`, `docs/internal/`, `docs/roadmap-private/`만 있음. 가격·사업 문서 패턴 없음. 내용 검사 없음 | 약속뿐 | 높음 | 층 1: pre-commit 경로 차단 또는 층 2: 금칙 경로·문구 검사 |
| S3. 파괴적 명령은 승인 없이 실행 금지 (Execution Policy) | 6 (상시 문서) | `.claude/settings.json` deny는 git push·merge 명령만 있음. `rm -rf`, `git reset --hard` 등 차단 없음. 실행 확인은 런타임 권한 기본값에 의존 | 약속뿐 | 높음 | 층 1: PreToolUse 훅에서 파괴적 명령 패턴을 승인 전 차단 (티켓 필요) |
| O1. 승인 없는 고비용 모델로 대체 금지 (모델 정책, F4·역할 격리) | 2 (CI) | `.github/workflows/rpl-116-agent-manifest-guard.yml`, `scripts/lib/agent-manifest-guard.mjs`. 모델 정책 검사는 `requireModelPolicy`를 명시할 때만 켜진다(기본 꺼짐). 실제 런타임 모델은 검증 불가라고 주석에 적혀 있음 | 일부 | 보통 | 층 2: 정책 검사를 기본 활성화 (RPL-116 범위) |
| O2. 결과가 불명확하면 자동 재시도 금지, Writer 종료 시 Resume 또는 BLOCKED (F4·역할 격리) | 3 (스크립트) + 5 (스킬) | Codex Writer 실행기 `scripts/cross-runtime-codex-run.mjs`: 실패 기록이 중단·재검토 상태이거나 기록을 읽지 못하면 실행 전에 거부한다. Claude 하위 에이전트의 재시도를 막는 장치는 찾지 못했고 `adaptive-goal-closure` 스킬 절차를 따른다 | 일부 | 보통 | Claude 위임 경로에도 재시도 상한과 중단 조건 추가 |
| C1. 사람에게 하는 보고는 한국어 (대화 규칙, RPL-326) | 1 (Stop 훅) | `scripts/lib/korean-report-guard.mjs`: 영어 위주이면 1회 재작성 요청, 오류 시 통과(fail-open), 재차단 없음. 등록은 `scripts/merge-runtime-hooks.mjs`가 사용자 설정에 머지 | 일부 | 낮음 | — |
| C2. 위임 프롬프트에 `Preflight: senior` 줄, 병렬 분할, 시간 제한 (Core 플랫폼 계약, Prompt Preflight) | 1 (훅, advisory) | `scripts/prompt-preflight-hook.mjs`(RPL-261): "차단하지 않는다", 입력 오류 시 조용히 통과 | 일부 | 보통 | 층 3: 위임 스크립트가 해당 줄 없으면 거부 |
| C3. 번호만 쓰는 보고 경고 (RPL-351) | 1 (Stop 훅, advisory) | `scripts/lib/bare-reference-stop-advisory.mjs`가 `scripts/oh-my-ai.mjs`의 Claude Stop 훅에 연결됨. 경고만 하고 막지 않는다 | 일부 | 낮음 | — |
| C4. 쉬운 말 보고, 한 줄 한 사실, 결정은 질문 박스 (대화 규칙) | 6 (상시 문서) + 3 (스크립트, 수동) | 정본 `docs/harness/communication-spec.md`는 문서. `scripts/f1-report-advisory.mjs --chat-summary`는 보고 형식을 검사하지만 사람·모델이 직접 실행해야 한다. 질문 박스 사용을 강제하는 장치는 찾지 못했다 | 일부 | 낮음 | 층 1 Stop 훅 확장은 오탐이 커서 보류 |
| C5. AI가 새 세션을 직접 만들지 않음 (spec·결정·세션 — 원칙) | 6 (상시 문서) | Writer 도구 제한만 있음(G11). Jira 가드는 표시 파일로 켠 저장소에서 키 없는 세션 생성을 거부하지만, 세션 생성 자체를 금지하지 않는다 | 약속뿐 | 보통 | 층 4: Main 에이전트 `disallowedTools`에 세션 생성 도구 추가 (해당 도구 이름은 런타임 의존, UNKNOWN) |

### S2 기준의 발효 조건

S2가 전환할 민감정보 기준은 [결정 기록](../decisions/decision-log.md)의 DEC-198에 있다. 일반 로드맵과 기술 설계는 민감정보가 없으면 공개할 수 있다는 기준이다.

- 이 기준은 DEC-198과 DEC-128의 2026-12-22 확정본, 두 기록이 모두 `main`에 있을 때만 효력이 있다. `dev` 병합은 발효가 아니다.
- 발효한 뒤에도 oh-my-ai `instructions/harness.md`의 문구가 바뀌기 전에는, 내부 계획 문서를 종류째로 커밋하지 않는 기존 문구를 따른다.
- 기본 ignore, 검수, Owner 확인은 그대로다. S2의 상태(약속뿐)와 위험도도 바뀌지 않는다.

## 집계

| 상태 | 개수 |
|---|---|
| 장치로 막음 | 4 |
| 일부 | 22 |
| 약속뿐 | 6 |
| 합계 | 32 |

## 약속뿐인 규칙 (위험 높은 순)

| 순위 | 규칙 | 위험도 | 옮길 층 | 연결 |
|---|---|---|---|---|
| 1 | S2. 내부 계획·가격 정보의 공개 커밋 금지 (DEC-198 발효와 `harness.md` 변경 뒤 민감정보 기준으로 전환 예정) | 높음 | 층 1 pre-commit 경로 차단 + 층 2 금칙 경로 검사 | 티켓 미정 |
| 2 | S3. 파괴적 명령의 승인 없는 실행 | 높음 | 층 1 PreToolUse 훅: 파괴적 명령 패턴 차단 | 티켓 미정 |
| 3 | H2. 목록 밖 파일을 PR에 섞지 않음 | 보통 | 층 2: PR 변경 파일 목록과 본문 목록 대조 | 티켓 미정 |
| 4 | C5. AI가 새 세션을 직접 만들지 않음 | 보통 | 층 4: 세션 생성 도구 제한 | 티켓 미정 |
| 5 | G16. 커밋 메시지 한국어, 단독 설명 가능 | 낮음 | 층 2 commit-msg 검사 (필요성 낮음, 보류) | 티켓 미정 |
| 6 | G18. 같은 공유 파일 PR 1개, 동시 진행 PR 상한 | 낮음 | 층 2: 열린 PR 수·변경 파일 충돌 검사 (필요성 확인 후 결정) | 티켓 미정 |

참고: "일부" 중 위험 높은 항목은 G4, G5, G6, G7, G9, G10, G11, G19, S1이다. 병합 규칙 대부분은 이제 병합 가드가 거부하지만, 훅을 등록한 세션에서만 적용된다. 서버가 직접 막는 것은 G1, G2, G3, H1과 G5의 필수 체크 두 개다.

## 관련 티켓 연결

Jira의 현재 상태는 확인하지 않았다(UNKNOWN). 아래는 코드에서 확인한 내용이다.

| 티켓 | 연결 규칙 | 코드에서 확인한 내용 |
|---|---|---|
| [RPL-366](https://ranikunlabs.atlassian.net/browse/RPL-366), [RPL-401](https://ranikunlabs.atlassian.net/browse/RPL-401) | G4, G6, G7, G8, G9 | RPL-366의 검수 영수증 대조는 RPL-401에서 제거됐다. 지금은 병합 경계와, required 저장소의 PR 검수 기록을 확인한다 |
| [RPL-392](https://ranikunlabs.atlassian.net/browse/RPL-392) | G2, G10, G14 | push 가드와 Jira 키 검사 강화가 반영됐다. 남은 빈틈은 수정 중이다 |
| [RPL-371](https://ranikunlabs.atlassian.net/browse/RPL-371) | G14 | Jira 키를 브랜치와 PR 제목·본문에서만 인정하도록 반영됐다 |
| [RPL-351](https://ranikunlabs.atlassian.net/browse/RPL-351) | C3 | 번호만 쓰는 보고 경고가 Stop 훅에 연결됐다 |
| [RPL-629](https://ranikunlabs.atlassian.net/browse/RPL-629) | G19 | 에픽 병합 규칙이 병합 가드와 `pr-finish`에 반영됐다 |
| [RPL-151](https://ranikunlabs.atlassian.net/browse/RPL-151) | G15 | 계정 안내와 가드 상태 표시가 바로잡혔다. 자동 설치는 아니다 |

## 미확인 (UNKNOWN / NOT_RUN)

- UNKNOWN: 사용자 로컬 설정(`~/.claude/settings.json`, Codex 설정)에 실제로 등록된 훅은 이 저장소로 확인할 수 없다. 표의 훅 상태는 저장소 코드 기준이다.
- UNKNOWN: 런타임에서 `harness-writer`의 도구 제한이 실제로 적용되는지 확인하지 않았다 (테스트 주석상 에이전트 재로드 후 확인 필요).
- UNKNOWN: GitHub merge API의 `sha` 파라미터가 서버에서 검사되는지 실행하지 않았다. 문서 동작으로만 기록했다. (NOT_RUN)
- UNKNOWN: 실제 병합 시도로 ruleset 차단을 재현하지 않았다. 서버 설정은 읽기 결과만 기록했다. (NOT_RUN)
- 서버 브랜치 규칙: dev는 `protect-dev`와 `protect-master`(기본 브랜치 대상), master는 `protect-master-ref`, main은 `protect-main`이 적용된다. 모두 활성이고 우회 목록이 비어 있다. 필수 상태 체크는 두 개이며, 최신 base 위에서 다시 검사하도록 요구하지는 않는다.
- 다른 저장소(`harness-foundation-docs`, `carelog-be` 등)의 CI는 이 지도 범위에 넣지 않았다.

