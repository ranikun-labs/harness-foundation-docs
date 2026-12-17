---
title: Dev AI V0.1 Open Beta 인증 계약 발효 승인 묶음
status: draft
implementation_status: not_verifiable
owner: architecture
last_reviewed: 2026-12-17
supersedes: []
superseded_by: []
source_inputs:
  - docs/contracts/backend-service-foundation/platform-v2-auth-contract.md
  - docs/contracts/backend-service-foundation/identity-token-contract.md
  - docs/decisions/decision-log.md
related_decisions:
  - DEC-151
  - DEC-154
  - DEC-155
  - DEC-156
  - DEC-157
  - DEC-158
  - DEC-159
  - DEC-160
  - DEC-161
  - DEC-162
  - DEC-163
  - DEC-164
  - DEC-165
  - DEC-166
  - DEC-167
---

# Dev AI V0.1 Open Beta 인증 계약 발효 승인 묶음

## 1. 결론과 목적

- 이 문서는 Owner가 한 번에 승인할 수 있도록 발효 요청 자료를 한 곳에 묶은 것이다.
- 이 문서를 만들었다고 계약이 발효되지 않는다. 모든 미발효 조항은 `발효 전` 상태로 남는다.
- 발효는 별도 Owner 승인으로만 바뀐다. 발효 상태를 이 문서에서 바꾸지 않는다.
- 구현, AWS 리소스 생성, 활성화, 배포는 이 문서의 범위가 아니다.

## 2. 발효 요청 대상 3건

위치는 절 제목과 블록 표식으로 적는다. 행 번호는 편집할 때마다 바뀌므로 쓰지 않는다.

| 항목 | 실제 위치 | 변경 범위 | 의존 코드 브랜치 | 발효하지 않으면 막히는 것 |
|---|---|---|---|---|
| T1 (RPL-446 개정 블록 묶음) | 아래 2.1 목록 | 계약 본문에 덧붙인 `[개정 RPL-446 / DEC-151 예정 · 발효 전]` 블록 전체. 기존 MUST 는 지우지 않고 블록으로 덮는다. | UNKNOWN (PR 번호와 브랜치명은 이 작업에서 조회하지 못했다. NOT_RUN) | 계정 상태 전이, Refresh 회전, 자격 부여·회수, Identity 핸드오프, 로그아웃 폐기 구현이 어떤 계약을 따를지 정해지지 않는다. |
| 부록 J (RPL-446 후속, DEC-158~DEC-167) | `platform-v2-auth-contract.md` 부록 J 절 (J.1–J.8) | Dev AI 토큰 전달·CORS·로그아웃 범위·자격 복구·MCP scope·로그인 ID·이메일 키·Access 전용 JWT·refresh 쿠키 이름. 헤더는 DEC-158~163 만 적고 J.8 은 DEC-164~167 을 다룬다(표기 불일치, 2.3 참고). | 2.3 참고 | 쿠키 이름·CORS·Access 수명 등 프론트·Identity 구현의 기준이 없다. |
| DEC-155 (동의 확인 토큰을 access JWT jti 와 묶음, RPL-447·#116 흡수) | `decision-log.md` 의 DEC-155 절. 계약 반영 위치는 `platform-v2-auth-contract.md` §10.2 `#116 통합` 블록과 §15 D-15 행. | 동의 확인 토큰 결합 요소(accountId·jti·interactionUid·clientId·scope), 300초 수명, 1회 소비, 403 통일. | `#116` (`claude/rpl-447-jti-scope-contract`, 검토 HEAD c8cfe82e, 문서 기록 기준. 현재 상태 NOT_RUN) | 동의 우회 방지 장치(G4·G5)가 구현 기준 없이 남는다. |

### 2.1 T1 블록 목록 (블록 표식 기준)

- §2.1 주체·Lambda 접근 경계
- §3.2 저장소와 원천
- O-6 적용 방식
- §3.4 전이 한 곳
- §3.5 직렬화·쓰기 순서
- §3.6 재조정 Cutover 한정
- §3.10 정본과 I0~I6
- §3.10 보충(가입 원자성·자격 자동 부여 실패 복구·로그인·refresh)
- §3.10 자동 복구 방향 확정(DEC-160)
- §3.11.2 저장소
- §4.8 Dev AI 웹 로그인 Refresh Token 레코드·수명
- §4.9 Dev AI 웹 refresh 전달·보관
- §6.2 Snapshot 키 서명 주체(재판정 대상)
- §9.1~§9.3 로그아웃 (제품)
- §10.2 핸드오프 기록 주체·Consent 쓰기 주체
- §10.2 #116 통합 (G4·G5, DEC-155·156)
- §10.4 Lambda 금지 사항
- §11 Lambda 보호
- §17.2.a `version` 의미
- Identity Lambda 역할(MINOR-4)

### 2.2 2026-12-17 Owner 메시지 개정 블록 (발효 전, 이번 개정 추가분)

- 계정 혼동 방지 (MAJOR): §10.2 1단계 앞
- RC-2(c) 쿠키 없는 완료 화면과 재연결 안내: §10.2.c
- MINOR-A 재분류 (MAJOR, 활성화 전 해결)
- 시간 오차 상한 30초: §5.5
- 이메일 인증 시도 제한·REVOKED·DEV 인증 코드 Adapter·가입 응답·MCP 방향·Grant 0개 해제: §3.10.a
- 색인: 부록 K

### 2.3 부록 J 와 DEC 표기 점검 (발효 전 정리 필요)

- 부록 J 제목은 DEC-158~DEC-163 이다. J.8 은 DEC-164~DEC-167 을 다룬다. 제목 범위를 DEC-158~DEC-167 로 고치는 것이 필요하다(문서 정합, 발효 전 정리 항목).
- 본문의 `DEC-151 예정` 표기는 옛 번호다. DEC-151 은 `decision-log.md` 에 RPL-422 기술 방향 결정으로 이미 존재한다. 발효 시 번호 표기를 정리해야 한다(Main 판단 필요).

## 3. Owner 발효 승인 묶음 (한 번에 결정)

Owner 는 아래 목록을 한 번에 보고 발효 여부를 정한다. 결정은 항목별로 `승인`, `보류`, `수정` 중 하나로 답한다.

| 번호 | 승인 대상 | 현재 상태 | 작성자 추천 |
|---|---|---|---|
| A1 | T1 개정 블록 묶음 (2.1) | 발효 전 | 블록 전체를 한 번에 승인 |
| A2 | 부록 J (DEC-158~167) | 발효 전 | 제목 범위 정리 후 승인 |
| A3 | DEC-155 (jti·scope 결합) | 방향 승인 2026-12-17, 발효 전 | 승인 |
| A4 | 계정 혼동 방지 개정 (MAJOR): 모든 `/authorize` 는 Identity 로그인 브리지를 거친다 | 개정안 | 승인 |
| A5 | RC-2(c): 쿠키 없는 완료 화면 재진입은 오류 화면 유지 | 방향 확정 | 승인 |
| A6 | 이메일 인증 코드 시도 초과 15분 임시 제한, 재발급 우회 금지 | 방향 확정, 설정값 미정 | 승인 (기본값 15분) |
| A7 | 가입 응답 계정 존재 비노출 원칙 | 원칙 확정, 응답 형식 미정 | 승인 (형식은 후속) |
| A8 | 속도 제한은 API Gateway·애플리케이션 기존 기능 우선 | 원칙 확정 | 승인 |
| A9 | DEV 인증 코드 Adapter 의 PROD 실행 금지 (절대 안전 경계) | 확정 | 승인 |
| A10 | OAuth Claude 우선 검증, mcp:read 최소 권한 방향 | 방향 확정, 값 미정 | 승인 |
| A11 | 시간 오차: 기본 10초 유지 vs 30초 변경 (상한 30초는 검토 지시, 구 A18 통합) | 계약 기본 10초, 구현(998210e) 기본 30초로 어긋남 | 작성자 추천: 기본 10초 유지, 30초는 상한으로만. 결정은 Owner |
| A12 | REVOKED 계정 신규 연결 금지, 폐기 경로 유지 | 확정 | 승인 |
| A13 | MINOR-A 를 MAJOR 로 재분류, 활성화 전 해결 | 재분류 확정 | 승인 |

## 4. Owner 입력 필요 (추측하지 않는 값, UNKNOWN)

- 실제 MCP `clientId` 와 등록 방식(Claude 클라이언트 등록 정보). UNKNOWN.
- 요청 scope 실제 값(`mcp:read` 확정 여부 포함). UNKNOWN.
- 승인된 FE Origin 실제 도메인(`DEV_AI_FE_ORIGIN`). UNKNOWN.
- SameSite 최종값과 쿠키 Max-Age. UNKNOWN (실측 NOT_RUN).
- 계정 번호, 계정 식별 도메인, AWS 계정 정보. UNKNOWN (이 문서에 기록하지 않는다).
- 이메일 시도 횟수 상한, 제한 저장 위치. UNKNOWN.
- 운영자 재부여(§3.10 조건 c)와 A12 의 관계. Owner 확인 대기.
- 연결 Grant 0개 계정의 해제 완료 판정. Owner 결정 대기 (현재 fail-closed).
- 계정 식별 정보(일부 마스킹) 동의 화면 표시 여부. Owner 결정 대기.
- 시간 오차 기본값을 10초에서 올릴지 여부. Owner 결정 대기.

## 5. 발효 전 금지 사항

- 미발효 조항의 상태를 `발효`로 바꾸지 않는다.
- 미발효 계약에 의존하는 코드를 병합하거나 활성화하지 않는다.
- 값이 없는 항목(clientId, 도메인, 계정 번호 등)을 추측으로 채우지 않는다.
- Secret, 계정 번호, 이메일 평문을 이 문서나 결정 기록에 쓰지 않는다.

## 6. 검증 상태

- 이 문서는 계약 문서 정합 작업이다. 런타임 테스트, 인증 흐름 실측, 발효 후 구현 검증은 실행하지 않았다. 해당 항목은 NOT_RUN 이다.
- PR 상태(#116, #119 등)는 이 작업에서 조회하지 못했다. NOT_RUN(조회 경로 차단).

## 7. 2차 구현 반영 (결정 아님, 발효 시 Owner 확인)

- A1~A13은 Owner 원문 출처를 유지한다. A14~A18은 구현 반영이며 결정이 아니다.

| 번호 | 승인 대상 | 현재 상태 | 작성자 추천 |
|---|---|---|---|
| A14 | MINOR-A 해결: consume 응답 `newerConnection`, verifyOnly 확인 모드, 6단계 완료 정의 보강 | Draft 구현(OAuth 2c7fe1ac), 발효 대기 | 승인 |
| A15 | 로그인 세션 1회 재사용 표식 (수명 300초, 원자 소비). 잔여 위험(R5-m1 동류, 해결 방향 a~d) 포함 | 잔여 위험 Owner 결정 대기, 수명 확인 대기 | 잔여 위험 해결 전 승인 보류 |
| A16 | 가입 응답 `201 verification_required`, 409 폐지 | 인증 API 998210e 독립 검수 통과 | 승인 |
| A17 | 해제 핸드오프: ACTIVE 는 REVOKED 여도 허용, 비 ACTIVE 는 403 | 구현 선택 (발효 시 Owner 확인) | 승인 |

- 독립 검수 결과(기록): 인증 API R9 MERGE_READY gate, 고정 HEAD 998210e. 이 문서 묶음의 독립 검수는 MERGE_READY standard, MINOR 5건이며 모두 발효 승인 전에 정리한다(3차 정리 반영). 지적 MINOR S1 (안내 문구, 로그인 ID 중복 노출 수용 여부, 발송 방식)은 Owner 결정 대기다.
- Owner 결정 대기 추가: 가입 안내 문구, 로그인 ID 중복 노출 수용, 발송 방식, 1회 재사용 표식 수명 300초와 잔여 위험 해결 방향(a~d), 시간 오차 기본값(A11).
- 발효 상태는 이 절에서도 바꾸지 않는다.

