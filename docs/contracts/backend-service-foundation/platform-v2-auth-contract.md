---
id: spec.platform-v2-auth-contract
type: spec
status: draft
owner: architecture
supersedes: []
---

# Platform V2 Auth Contract

- Status: Draft
- Scope: Platform V2 의 P1(자체 OAuth Lambda, MCP 인가)과 P4(Snapshot 읽기)에 쓰이는 토큰·계정 상태·폐기 계약
- Canonical owner: `harness-foundation-docs`
- Jira: RPL-446 (검수 근거: RPL-433 코멘트 11264)
- Decisions: DEC-101 ~ DEC-108 (`docs/decisions/decision-log.md`). 잠정: DEC-102, DEC-103, DEC-104, DEC-106
- Owner 결정 반영(2026-12-09): O-8 Snapshot 서버리스 폐기(A1+B, §9.6), 로그아웃 순서·상태 구분(§9.2, §9.7), 제품 Access Token 잔여 위험(§9.8, O-13), O-1·O-9 확정 방향, U-10 정정. 결정 기록 파일(`decision-log.md`) 반영은 이 PR 범위 밖이다
- 변경 이력(2026-12-28, RPL-557, Owner 요청 2026-12-28, 발효 전 · 구현 전): 부록 M.7 의 연결 확인 메일을 연결 요청마다 자동으로 1회 보내도록 바꾸는 개정안을 적었다. 추가 발송은 사용자가 "다시 받기"를 누를 때만 한다. 연결 허용은 자동으로 하지 않는다.
- 변경 이력(2026-12-28, RPL-673, 관련 RPL-446, Owner 확정 "이메일로 통일 진행" · 방향과 구현 승인 · 발효 전 · main 병합 뒤 효력): §3.10.b 에 이메일로 가입하고 이메일로 로그인하는 통일안을 추가했다. 저장 모델 안 A 채택은 Main 구현 판단이다. 병합·서버 배포·공개는 별도 승인이다.
- 변경 이력(2026-12-29, RPL-673, 제안 · 발효 전 · 구현 전): 처리방침 버전을 시행일이 있는 목록으로 판정하고, 이메일만 받는 가입을 1.1 시행 뒤에만 받는 안을 부록 O.5 와 §3.10.b 에 더했다. `main` 에 병합돼도 별도 Owner 승인 전까지 발효하지 않는다.
- 변경 이력(2026-12-20, RPL-450, Owner 승인 [코멘트 11896](https://ranikunlabs.atlassian.net/browse/RPL-450?focusedCommentId=11896)): §10.2.b 해제 화면 Bearer 토큰 출처를 기존 Dev AI 세션 로그인(`session/login`)으로 통일하고, CORS 구조를 Identity Lambda 설정으로 정정했다. 이전 출처와 Core 로그인 문구는 대체 표기로 이력 보존했다. 발효 상태는 기존 블록 규칙을 따르며 이 줄이 발효를 뜻하지 않는다.
- 변경 이력(2026-12-09, RPL-448·RPL-282, Owner 승인 범위): MCP access 토큰을 ES256 JWT 에서 Opaque 로 개정(§4.7). Snapshot 토큰·Snapshot KMS 키·제품 HMAC·Shared Identity·Bridge·refresh·폐기 마커·로그아웃 의미는 유지. 상태는 Draft 유지
- 결정 반영(2026-12-10 Owner, RPL-447·RPL-449·RPL-464): O-18(§3.10), ADR-0024 제한적 예외(§3.10), O-6(§3.3), O-2(§5.5), O-4(§3.6), O-12(§10.2), M-9·M-8(§10.3), 자격 version 비분리와 회수·해제 실패 처리(§3.10). 결정 기록은 decision-log DEC-119~DEC-127. 구현은 구현 PR 에서 한다. 변경 위치는 부록 G
- 변경 이력(2026-12-14, RPL-447·RPL-464, Owner 승인): Shared Identity 가입·Beta 연동 계약(§3.11, `shared_signup`, 기능 OFF)과 해제 Handoff 계약(§10.2.b, `purpose` 필드, 해제 진입점 확정). 변경 위치는 부록 I. 구현·IAM·활성화는 범위 밖
- 변경 이력(2026-12-16, RPL-464, Owner 설계 방향 승인): §3.11.7 가입 티켓을 Beta 서버 중계로 전달(쿠키 원문은 Identity 내부 가입 API 본문으로만), §3.11.7 중계 조건 7(가입 엔드포인트 1개·complete 단독 금지·소유권 검증·비밀번호 중계·쿠키 삭제·응답 유실 복구), §3.11.9 D-2 가입 엔드포인트 추가, D-4 서버 중계로 종결(FE–Beta same-site 는 NOT_RUN 유지), §3.11.1·§3.11.6 `getSignupState(applicationId, ownerEmail)` 표기 정정(동작 불변). 구현·활성화는 범위 밖. 결정 기록 DEC-149
- 변경 이력(2026-12-15, RPL-447, MCP 확정): 해제 Handoff 흐름 개정(§10.2.b 1·4·5·6단계). 시작은 GET `/disconnect/start` 303 고정 복귀·fragment 전달, consume 은 OAuth 호스트 페이지에서 fragment 제거 후 same-origin POST, 결과는 consume 페이지가 직접 표시. consume POST 의 Origin 정확 일치 허용은 2026-12-15 Owner 직접 승인, [RPL-447 코멘트 11589](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11589)·[RPL-447 코멘트 11590](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11590)으로 승인됨(설계 계약 범위, 조건은 4단계)
- 변경 이력(2026-12-16, RPL-447, 구현 전 계약 공백 G1–G4·G8·G11): 동의 시각 기록 방식(G1, Owner 2026-12-16 확정 시각 유지 승인), 확정 세대 원자 비교(F114-M01), 최초 사용자 결합 두 분기(F114-m01), 로그인 Bridge 확정 API·오류 코드(G2), 로그인 시작 리다이렉트 값(G3), 동의 확인 토큰(G4), CORS 경로 추가(G2), 차단 시험 담당 매핑(G11). 위치는 §10.2 로그인 Bridge 절, §10.2.b CORS, §17.2.b. 구현·활성화는 범위 밖
- 변경 이력(2026-12-17, RPL-448, Owner 결정): §10.2(h)(b) 표준 토큰 폐기(`/revoke`)를 제시 RT 1개에서 회전 사슬 단위로 개정하고 §10.2.d 신설. AT·다른 Family·Grant·동의는 유지. 발효는 별도 Owner Gate, 구현은 범위 밖
- 변경 이력(2026-12-17, RPL-446·RPL-422, 개정 초안 · 발효 전): Identity 인증 정본을 Aurora 에서 DynamoDB 로 옮기는 Owner 기술 방향 결정(DEC-151, ADR-0025, 설계 `identity-dynamodb-transition-design.md` §10)에 맞춰 §2.1·§3.2~§3.6·§3.10·§3.11·§6.2·§9·§10.4·§11·§17.2.a 에 `[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)]` 블록을 추가했다. 기존 문구는 지우지 않는다. 시험 T36~T68 은 의미 보존 매핑표(§3.10)로 옮긴다. 결정 기록은 DEC-154(초안, 3차 수정: dev 의 DEC-151 병합과 #116 재번호 예정(152·153)을 피하려 DEC-153 에서 변경. 2차 수정 RPL-446: DEC-152 는 열린 PR #116 이 쓰므로 재번호). 2차 수정으로 §3.5 회수 재시도 상한 문구 정합화, §3.10 가입 원자성·자격 자동 부여 실패 복구 블록, §10.2 Consent 쓰기 주체(OAuth Lambda 단일) 블록을 추가했다. 상태는 Draft 유지. 2026-12-17 #116 통합으로 §10.2 #116 통합(G4·G5, D-15, §17.2.b)과 DEC-155·156 을 추가했다.
- 변경 이력(2026-12-17, RPL-446, Owner 메시지 2026-12-17 반영 · 발효 전): 결정 9건과 검토 지시 2건, 계정 혼동 방지(MAJOR) 개정안을 추가했다. 모든 추가는 발효 전 블록이며 기존 MUST 를 지우지 않는다. 색인은 부록 K 참고.
- 변경 이력(2026-12-17, RPL-446, Owner 결정 · 발효 전): Dev AI 웹 로그인 Refresh Token 계약 정합. 불투명 값·유휴 30일·절대 90일·조건부 1회 회전·해시 저장을 확정하고, Family·발급·검증·폐기를 MCP OAuth refresh 와 분리했다. §3.10 발급 클레임 집합·재판정 문장·UNKNOWN 목록(해소 표시)을 고치고, §4.8(레코드·수명·회전)과 §4.9(웹 전달) 개정 블록을 추가했다. access 쿠키화는 출시 필수 조건이 아닌 선택 사항이다. 결정 기록 DEC-157. 발효는 T1 발효 Gate 와 함께다.
- 변경 이력(2026-12-17, RPL-446, Owner 결정 후속 · 발효 전): Dev AI 인증 후속 결정 6건을 부록 J 에 정리했다. 확정(DEC-158 토큰 전달·CORS credentials, DEC-159 로그아웃 범위, DEC-160 자격 복구 방향, DEC-161 MCP 방향, DEC-162 로그인 ID 방향)과 작성자 제안·미결(SameSite·쿠키 이름, Access 잔존 시간, `GRANT_PENDING#` 이름, MCP clientId·scope, 로그인 ID 구체 규칙, 이메일 키 HMAC DEC-163)을 구분했다. §3.10·§4.9·§9·§10.2 G5 에는 부록 J 를 가리키는 후속 주석만 추가했고 기존 문구는 바꾸지 않았다. #119 병합과 별도 Owner 발효 승인 전까지 효력 없음
- 변경 이력(2026-12-17, RPL-446, Owner 2차 결정 · 발효 전): Access 수명 30분·전용 JWT·전용 서명 키, `__Secure-devai_refresh` 쿠키, `GRANT_PENDING#`, 로그인 ID `[a-z0-9._-]` 4~32자, 이메일 인덱스 HMAC-SHA256 방향을 부록 J.8(DEC-164~DEC-167)에 확정으로 추가했다. iss·aud 문자열, 엔드포인트 경로, 키 형식은 작성자 확정안으로, SameSite 최종값·Origin 실제 값 등은 미결·UNKNOWN 으로 구분했다. 기존 문구는 바꾸지 않았고 J.2·J.3·J.5·J.6 끝에 후속 표식만 더했다
- 변경 이력(2026-12-17, RPL-446, 구현 사실 반영 3차 · 발효 전): 구현된 사실 5건을 블록으로 추가했다. §10.2 G1 재동의 생략(A안, Owner 조건부 승인), §10.2.c-4 사용자별 변경 표식 개정안, §10.2.c-6 계정 전환 시 이전 세션 분리, §3.10.a 로그인 실패 제한, §5.5 시간 오차 구현 값. §10.2 1단계 앞 블록(R5-m1)에는 해결 방향 채택과 구현 진행 상태를 덧붙였다. 기존 문구는 지우지 않았고 모든 추가는 발효 전이다. 색인은 부록 K 참고.
- 변경 이력(2026-12-17, RPL-446·RPL-447, 4차 · 발효 전): Owner 결정 DEC-168(V0.1 A안: 새 /authorize마다 재인증·명시 동의, 기존 MCP 호출·Refresh 갱신은 재로그인·재동의 없음)을 R5-m1·G1(b)에 반영했다. 로그인 실패 제한 블록은 PR #108 새 HEAD 기준으로 갱신했다. 기존 결정 문구는 지우지 않았다.
- 변경 이력(2026-12-17, RPL-446·RPL-447, 5차 · 발효 전): 구현 PR 값을 채웠다. R5-m1·A15·A23·DEC-168 구현은 oh-my-ai PR #517(draft, HEAD 7db9d3bf26636c2e7a45dd70775d6ab566d7c8f7), 로그인 실패 제한은 platform-services PR #108 HEAD a7ca0e65b73704deb76642d1554248622bc54c76 기준이다. 재개 트랜잭션 키는 cid 만으로 파생한다고 정정 주석을 달았다. §10.2.c-6 의 503 문장과 구현 403 응답의 차이를 기록했다. 원문은 지우지 않았다.
- 변경 이력(2026-12-18, RPL-446, 발효 전): §0.1 개정 블록 우선순위 절을 추가했다. §10.2.c-6 분리 실패 응답을 403 `login_denied`(내부 판정 restartDenied)로 정정했다. A11 값(기본 10초·상한 30초)을 확정 표기했다. A20(§10.2.c-4 안전성 근거), A22·SES 계정 열거(§3.10.a 2단계)의 근거를 반영했다. 최종 발효는 하지 않았다.
- 변경 이력(2026-12-18, RPL-557, 발효 전 · 구현 전): Dev AI Google 로그인·가입 계약을 부록 L 에 추가했다(버튼 하나로 가입과 로그인, email_verified 검증 시 SES 인증 생략, email_in_use 자동 연결 금지, 동의 진입값 복귀, 가입과 Beta 권한 분리, 키·쿠키·감사·설정). 기존 규범 문장은 바꾸지 않았다. 결정 기록 DEC-176.
- 변경 이력(2026-12-22, RPL-446, Owner 결정 · 발효는 main 병합 때, DEC-179): Open Beta 기본 이용 자격을 §3.10 에 추가했다. 이메일 인증 확인과 Google 신규 가입이 운영자 승인 없이 `devAiAccess = GRANTED` 를 쓴다. DEC-176 의 자동 부여 금지 부분만 대체한다. 결정 기록 DEC-182.
- 변경 이력(2026-12-22, RPL-557, 발효 승인 2026-12-23 Owner · 구현 전): 연결 동의 전 최근 로그인 확인과 Google 로그인의 최근 인증 증거, 감사 기록을 보완하는 제안을 부록 M 에 추가했다. 결정 기록 DEC-187.
- 변경 이력(2026-12-23, RPL-631, 발효 승인 2026-12-23 Owner · 구현 전): Dev AI 비밀번호 재설정 계약 제안을 부록 P 에 추가했다. 결정 기록 DEC-191.
- 변경 이력(2026-12-29, RPL-673, Owner 구현 승인 2026-12-29 · 제안 · 발효 전): 이메일 로그인, 이메일 가입, 비밀번호 재설정의 별도 스위치를 없애고, Google 이 꺼졌을 때 시작 경로가 웹 로그인 완료 화면으로 돌아가게 하는 안을 §3.10.b, 부록 L·O.7·P.2·P.10 에 더했다. 배포는 별도 승인이다. `main` 에 병합돼도 별도 Owner 승인 전까지 발효하지 않는다.
- 변경 이력(2026-12-23, RPL-626, 발효 승인 2026-12-23 Owner · 구현 전): 탈퇴 계정과 이메일 미인증 계정의 삭제를 허용하는 조건, 순서, 복원 뒤 재적용을 부록 N 에 제안했다. 결정 기록 DEC-189.
- 변경 이력(2026-12-23, RPL-557, 발효 승인 2026-12-23 Owner · 구현 전): Google 신규 가입에서 연령 확인과 약관 동의를 서버가 받은 뒤에만 계정을 만드는 제안을 부록 O 에 추가했다. 결정 기록 DEC-190.
- 변경 이력(2026-12-23, RPL-557, 발효 승인 2026-12-23 Owner · 구현 전): Google 로그인 사용자가 이메일 코드로 연결을 확인하는 예외 제안을 부록 M.7 에 추가했다.
- 변경 이력(2026-12-23, RPL-557·RPL-626·RPL-631, Owner 발효 승인 · 효력은 main 병합 때, DEC-179): 부록 M·N·O·P 의 바뀔 문장을 본문에 적용하고 이전 문장은 각 부록의 이력 표에 남겼다. 가입 안내 메일 개정(RPL-621)은 이 승인에 들어 있지 않아 제안 상태로 둔다.
- 변경 이력(2026-12-23, RPL-621, Proposed · 발효 전): 가입이 완료되지 않았을 때 안내 메일을 보내는 조건과 한도를 §3.10.a 에 개정 제안으로 추가했다. 구현 PR 은 미병합이다.
- 변경 이력(2026-12-22, RPL-627, Owner 승인 · 발효는 main 병합 때, DEC-179): Dev AI 비밀번호 로그인의 실패 응답을 401 하나로 통일했다(§3.10.a, 부록 J). refresh·동의·연결·Google 경로의 기존 규칙은 바꾸지 않았다. 결정 기록 DEC-184.
- 변경 이력(2026-12-22, RPL-619, Owner 수정 방향 승인 · 발효는 main 병합 때, DEC-179): 연결 해제 뒤 재연결 문제를 고치기 위해 §10.2.a 에 해제 표시의 "부재 확인 기록"과 Grant 발급 이력(`GrantHistory#`), 새 동의의 Grant 목록 이어받기를 추가했다(S2·S3·S4·S6, §17.2·§17.3). P1–P4 는 바꾸지 않았다. 결정 기록 DEC-183.
- 변경 이력(2026-12-23, RPL-557·RPL-446, Owner 가 `main` 에 병합할 때 승인·발효): V0.1 을 여는 최소 조건을 정하는 부록 S 를 추가했다. 본문의 기존 조건 문장은 고치지 않았으며, 읽는 법은 부록 S 의 상태 문단을 따른다. 결정 기록 DEC-197.
- 변경 이력(2026-12-23, RPL-557, Owner 가 `main` 에 병합할 때 승인·발효): AS 세션 재개와 새 `/authorize` 에서 계정 거부와 조회 실패를 돌려주는 방식을 §3.10 에 적었다. 접근 거부는 바뀌지 않는다.
- 변경 이력(2026-12-23, RPL-633, Proposed · 발효 전): 부록 P.6 의 Dev AI Access 를 받는 경로 표에 개인 문서 허브를 더했다. 구현 후보이며 기본 꺼짐, 활성화 전이다. `main` 에 병합돼도 이 행은 별도 Owner 승인 전까지 발효하지 않는다. 기존 경로의 확인은 바뀌지 않는다.
- 변경 이력(2026-12-30, RPL-633, 2단계 개정안 · 발효 전 · 기본 꺼짐): 부록 T에 고치기·지우기 권한(`documents:update`, `documents:delete`)과 스위치 값 `crud`를 더했다(2단계 발효 뒤에만 쓴다). 1단계 값 `on`의 뜻은 그대로다. ChatGPT 상한은 2026-12-29 결정(DEC-232)을 개정안으로 바꿨다. 결정 기록 DEC-235. 발효·공개·배포·활성화는 별도 Owner 승인이다.
- 변경 이력(2026-12-24, RPL-633, 제안 · 발효 전 · 기본 꺼짐): 개인 문서 허브의 새 권한 두 개와 재동의(부록 T), MCP 리소스 Lambda 의 허브 호출 권한(§17.3), 계정 삭제 연결(부록 N.10)을 제안으로 더했다. 동의 화면의 계정 표시는 DEC-203 의 결정을 반영했다(§10.2). `main` 에 병합돼도 별도 Owner 승인 전까지 발효하지 않는다.
- 변경 이력(2026-12-29, RPL-605, 제안 · 발효 전 · 기본 꺼짐): 공식 앱 주소 두 개를 `client_id` 로 받는 고정 등록(§4.6)과 G5 행을 더하고, 문서 권한을 켰을 때 ChatGPT 의 상한을 읽기와 만들기로 정한 Owner 결정을 부록 T.2·T.5 에 적었다.
- **발효 상태(DEC-170·DEC-193).** A1~A23 은 2026-12-18 Owner 가 승인했다(승인 대상 내용 SHA c943f1e7…, PR #120 · 선행 #119). **정식 발효일은 2026-12-23 이다.** [PR #185](https://github.com/ranikun-labs/harness-foundation-docs/pull/185) 이 `2026-12-23T06:36:30Z`(한국 시각 15:36:30)에 `main` 에 병합됐고 Merge SHA 는 `11bcd778709b808923294674f290b4a25a6db2aa` 이다. 그 전까지는 승인된 범위의 DEV 구현·시험 근거로만 썼으며 소급하지 않는다. 이 문서의 `발효(DEC-170, 2026-12-18)`·`발효(DEC-170)` 표기와 A1~A23 의 '발효 전' 표식은 모두 "2026-12-18 Owner 승인, 2026-12-23 정식 발효"로 읽는다. 원문 흔적은 남긴다. 발효 뒤 구현 PR 병합은 계약 병합 뒤 순서로 한다. 블록 안의 [제안]·[미결]·UNKNOWN·Owner 결정 대기 표기는 발효로 확정되지 않는다.
- **개정 블록 효력 규칙.** `[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)]` 블록은 이 개정 PR 병합과 별도 Owner 발효 승인, 그리고 `main` 병합(DEC-193) 전까지 효력이 없었다(그때까지 기존 문구가 유효했다). 이 조건은 2026-12-23 에 충족됐다. 발효 뒤에는 같은 절의 기존 문구와 충돌하면 개정 블록이 우선하고, 기존 문구는 이력으로 남는다. 개정 블록은 다음 보안 불변식을 MUST NOT 약화한다: `ACTIVE`·`GRANTED` 일 때만 허용(행 없음·미지값·읽기 실패는 거부/503), 두 마커 단조 증가와 `iat`·생성 시각 ≤ 마커 거부, 회수·차단 우선, 동의 세대 결합, refresh 회전·재사용 시 family 폐기(grace 없음), ConsistentRead·fail-closed·캐시 금지, `sub = accountId`, 함수별 최소 권한과 세 권한(`kms:Sign`·Snapshot 데이터 읽기·`ses:SendEmail`) 분리
- **`main` 병합 때 발효하는 것과 하지 않는 것 (2026-12-23, RPL-557).** 본문 규칙의 읽는 법만 정한다. 아래 구분은 본문에 남은 "발효 전", "승인 대기", "결정 아님", "계약 초안" 표식보다 우선한다. 발효는 배포나 기능 활성화의 승인이 아니다. 본문의 활성화 조건과 별도 Owner Gate 는 그대로다. 이 병합은 `2026-12-23T06:36:30Z` 에 이루어졌다([PR #185](https://github.com/ranikun-labs/harness-foundation-docs/pull/185), `11bcd778709b808923294674f290b4a25a6db2aa`). 아래 "발효한다", "함께 발효한다", 검증 기록을 채운 네 묶음은 그때부터 효력이 있고, "발효하지 않는다"는 그대로 효력이 없다.
  - **발효한다 (승인 기록 있음).**
    - A1~A23(DEC-170·193)과 DEC-182, DEC-183, DEC-184 블록 및 이 결정들이 바꾼 문장. 예외는 두 가지다. A20 은 아래 "동의 변경 판정" 묶음을 따른다. A3 의 #116 블록에 있는 G2 (2-a)·(3-a)의 시계 검사는 그때 효력이 있는 §10.2 (k) 의 거부 조건으로 읽는다.
    - 부록 M, N, O, P 와 이 부록들이 바꾼 문장. 아래 "발효하지 않는다"의 절 안에 있어도 M~P 가 바꾼 부분은 발효한다. 부록 N 의 보존 상한 100일과 넘었을 때의 처리(N.2, Owner 승인 2026-12-23)도 여기에 든다. 법률 검토 전 잠정값이며, 실제 계정 삭제와 정리 작업을 켜는 것은 별도 승인이다.
    - 부록 L 의 L.1, L.3, L.4, L.4a, L.5, L.7, L.8 전체와 L.9 의 고정 redirect URI, 설정 이름 두 개. L.3 이 쓰는 값이기 때문이다. 예외는 [대체됨] 문장과 UNKNOWN 으로 적은 실제 Google 동작이다.
    - §3.5 (5) Google 가입의 쓰기 경로. `devAiAccess` 는 DEC-182 를 따른다.
    - A14, A15, A17, A20~A23 은 승인 묶음(`devai-v01-activation-bundle.md` §0·§7)에서 모두 Owner 승인 항목임을 대조했다. A15 에서 발효하는 것은 1회 재사용 표식의 폐기다.
    - **DEC-133 읽는 법.** 일반 공개(④b) 전의 순서 규칙으로 읽는다. 공개 뒤에는 인증을 마친 모든 가입자가 DEC-182 에 따라 이용 자격을 받으며 승인제, 초대, 허용 목록을 두지 않는다(Owner 2026-12-23, [RPL-557 코멘트 12666](https://ranikunlabs.atlassian.net/browse/RPL-557?focusedCommentId=12666), Main 세션 전달). 실제 가입 활성화는 별도 승인이다. 시험 창의 남은 위험 수용은 여기에 포함하지 않는다.
    - **작성자 제안 표시.** DEC-182 와 DEC-183 블록은 이미 발효 승인됐다. 그 안에서 "작성자 제안", "작성자 해석"으로 적은 이름, 값, 방식은 그 블록의 일부로만 다룬다. 따로 Owner 승인을 받았다는 뜻이 아니며, 바꾸려면 계약을 고친다. DEC-182 의 미승인 확인 항목 중 DEV 시험의 조기 인정은 `main` 발효로 필요 없어진다.
  - **함께 발효한다 (Owner 방향 승인 2026-12-23, [RPL-557 코멘트 12666](https://ranikunlabs.atlassian.net/browse/RPL-557?focusedCommentId=12666), Main 세션 전달).** 승인 범위는 로그인 연결 복귀, 재동의, 해제 화면의 로그인 확인이다. 조건(Owner): 기존 계약의 보안 보장을 약하게 하는 변경은 승인하지 않는다. 그래서 `main` 보다 약해지는 점이 있는 규칙은 아래의 조건부 묶음으로 옮겼다. 실제 `main` 병합, 서버 코드 병합, AWS 변경, 운영 승격, 가입 공개는 각각 별도 Owner Gate 다.
    - **로그인 연결 절차.** §10.2 의 1~5단계, 책임 분리 표, 로그인 콜백 계약(D4), 차단 시험 담당(G11), G1~G4, §17.2.b 의 속성·소비 행. A3 의 #116 블록, A23 이 우선한다. 뜻이 정해지지 않은 G6, G7, G9, G10 과 아래 "URL 1회용 연결값" 묶음의 문장은 제외한다.
    - **재동의 절차.** §10.2.c 의 RC 규칙, 10.2.c-1~10.2.c-3, 10.2.c-5 와 이 절을 우선한다고 적은 §10.2.b·§10.3 의 문장. A5, A21, A23 이 우선한다. 이 가운데 10.2.c-4 의 고정과 변경 판정을 쓰는 부분은 "동의 변경 판정" 묶음과 함께 발효한다. RC-9 의 "시계 미동기화"는 그때 효력이 있는 §10.2 (k) 의 거부 조건으로 읽는다.
    - **대체 관계.** 발효한 뒤 A20 은 §10.2.c-4 의 세대 전환 문장과 G1 (b)의 ClientEpoch 증가를 대신한다. A23 과 DEC-168 은 G1 (c)의 재시작과 동의 생략을 대신한다.
    - **해제 화면.** §10.2.b 의 Bearer 토큰 출처(`session/login`)와 CORS 를 Identity Lambda 가 맡는다는 문장([RPL-450 코멘트 11896](https://ranikunlabs.atlassian.net/browse/RPL-450?focusedCommentId=11896)). §17.8 의 2026-12-15 CORS 기록은 이력이며 이 문장이 대신한다. CORS 와 해제 기능의 활성화는 별도 Gate 다.
  - **검증 기록이 이 자리에 적힌 뒤에만 발효한다.** 네 묶음을 따로 판정한다. URL 1회용 연결값, 시계 판독, IP 단위 요청 제한은 Owner 조건부 승인(2026-12-23, [RPL-557 코멘트 12666](https://ranikunlabs.atlassian.net/browse/RPL-557?focusedCommentId=12666), Main 세션 전달)이다. 동의 변경 판정의 강화는 Main 결정이다. 기록 칸에 "대기"가 하나라도 있으면 그 묶음은 `main` 에 병합돼도 발효하지 않고, `main` 의 옛 문장이 계속 유효하다. 구현 칸은 고정 HEAD 의 구현과 독립 검수로 채운다. 그 코드의 병합이나 배포는 조건이 아니다. 칸을 채우는 변경도 독립 검수를 받는다. 2026-12-23 에 네 묶음의 칸을 모두 채웠으므로 네 묶음은 `main` 병합 때 발효한다. 새 보안 체계는 만들지 않고 기존 구현과 시험으로 확인한다.
    - **URL 1회용 연결값.** 로그인 콜백에서 nonce 를 쿼리로 전달한다는 문장이다. D4 의 "nonce 전달", G2 응답의 `callback?nonce=` 이동, §10.3 의 콜백 페이지·전달 행, §17.7.b 의 D4 폐기 표시가 해당한다. `main` §10.3 은 nonce 를 fragment 또는 POST 본문으로 전달하고 쿼리 문자열에 남기지 않는다고 정한다. Owner 는 이 차이를 아래 조건으로 승인했다. 이 묶음이 발효하기 전에는 `main` 의 그 규칙이 유효하다. 해제 consume 은 어느 경우에도 fragment 로 전달한다.

      | 조건(MUST) | 검증 기록 |
      |---|---|
      | 유효기간 60초 | platform-services `663db63a` `IdentityBridgeHandoffServiceTest.successStoresOnlyTheHashAndReturnsTheRawNonceOnce`(기록 시각 + 60초). oh-my-ai `ba0df16b` `oauth-identity-bridge` "만료 시각과 같은 초면 거부하고 소비하지 않으며, 1초 전이면 허용한다" |
      | 원자적 1회 소비 | oh-my-ai `ba0df16b` `oauth-handoff-detail` "두 소비가 동시에 시작하면 하나만 fulfilled, 하나는 rejected다", `oauth-identity-bridge` "소비됨: 두 번째 소비는 거부이고 성공 응답과 구분되지 않는다" |
      | 기존 브라우저와 인증 거래에 결합 | oh-my-ai `ba0df16b` `oauth-identity-bridge` "결합값 또는 clientId가 다르면 거부다", `oauth-g1-step2` "uid 불일치", "다른 사용자" |
      | Access Token, Refresh Token 을 URL 로 전달하지 않음 | oh-my-ai `ba0df16b` `oauth-g3-login-start` "(e) 인가 시작부터 토큰 발급과 갱신 뒤 재연결까지 모든 이동 주소에 Access·Refresh Token이 없다". oh-my-ai-fe `704846dc` `consent-wire.test.tsx`(콜백 주소는 `nonce` 하나만 싣는다) |
      | Referrer 와 로그로 새지 않음 | oh-my-ai `ba0df16b` `oauth-g3-login-start` "(c)(d)"와 "(c) 조립 실패와 응답 시간 초과도 같은 헤더를 낸다"(성공과 실패 모두 `no-store`·`no-referrer`, 콘솔과 응답에 원문 없음). 접근 로그의 쿼리 기록 여부: PASS, DEV, 2026-12-23. 실제 콜백 뒤 재점검은 배포 확인 항목이다 |
      | 소비한 뒤 URL 정리(성공하면 303 으로 이동) | oh-my-ai `ba0df16b` `oauth-g3-login-start` "콜백 → 로그인 완료 → 동의 → code까지 이어진다"(nonce 없는 주소로 303). 실패하면 이동하지 않는다. 그때 주소에 남는 값은 이미 소비됐거나 60초 안에 만료된다 |
      | 탈취, 재사용, 다른 브라우저 사용을 거부 | oh-my-ai `ba0df16b` `oauth-g3-login-start` "(a) 같은 브라우저가 유효한 쿠키를 그대로 두고 콜백을 다시 부르면 재사용으로 거부된다", "(b) 자기 로그인 거래와 쿠키를 가진 다른 브라우저의 요청은 거부되고, 값은 소비되지 않아 원래 브라우저가 쓸 수 있다" |
      | 구현 고정 HEAD 의 독립 검수 | oh-my-ai [#724](https://github.com/ranikun-labs/oh-my-ai/pull/724), HEAD `ba0df16b28290f4439e4acd48ec158cdb282927d`, 독립 검수 MERGE_READY(gate) 2026-12-23. CI: PR checks |

      - 접근 로그를 켤 때는 쿼리를 남기지 않는 형식을 써야 한다(MUST).
      - 배포 확인 항목: 실제 연결 시험 뒤 서버 로그에 nonce 가 없는지 다시 점검한다. 발효 조건은 아니다.

    - **동의 변경 판정.** §10.2.a 동의 결합 (1) 가운데 계정을 모르는 요청이 계정 확정 때 기존 동의를 읽는 문장, §10.2.c-4 전체, A20. `main` 은 기존 동의를 `/authorize` 때 읽은 값으로만 묶고, 동의가 바뀌면 이전 요청은 새 동의를 쓸 수 없다고 정한다. 이 보장을 약하게 하지 않도록 변경 판정에 O-2(10초) 여유를 더했다(2026-12-23, RPL-557, Main 결정. 거부를 늘리는 변경이다). 발효하기 전에는 `main` 의 문장이 유효하다.

      | 조건 | 검증 기록 |
      |---|---|
      | 10초 여유를 넣은 판정의 구현과 경계값 시험(고정 HEAD) | oh-my-ai `ba0df16b` `oauth-rpl447-b-pq-account-switch` "표식이 시작 …ms면 …" 경계 5건(−10,001ms 허용, −10,000·−9,999·0·+1ms 거부), "앞선 읽기가 늦어져도 표식은 쓰기 직전 시각이다: 새 동의" |
      | 그 구현의 독립 검수 | oh-my-ai [#724](https://github.com/ranikun-labs/oh-my-ai/pull/724), HEAD `ba0df16b28290f4439e4acd48ec158cdb282927d`, 독립 검수 MERGE_READY(gate) 2026-12-23. CI: PR checks |

      - 성립 조건: 서버 사이의 시각 차이와 쓰기 전송 지연의 합이 10초 이내여야 한다. 넘으면 이 판정이 그만큼 어긋날 수 있다(남은 위험).

    - **시계 판독.** DEC-150 에 따른 §10.2 (k), §10.2.a 의 P2 와 반례 표, T8 의 문장. DynamoDB 응답 Date 헤더 비교는 제외한다. 검사하는 곳은 아래 목록과 검증 기록에 적은 경로다. 옛 문장(`main` `c7ca5939a410224b57509096b0c25fb742c5c856`)과 비교한 거부 조건은 다음과 같다.

      | 구분 | 조건 |
      |---|---|
      | 그대로 유지 | 직전에 관측한 시각보다 뒤로 가면(역행) 동의 기록, 해제 마커 기록, 동의 판정을 거부하고 Core 도 동의 확정을 거부한다 |
      | 그대로 유지 | 시계 오차 허용값 O-2(10초). 경계값과 같은 값은 거부한다 |
      | 그대로 유지 | δ, ε_ttl, W_max 를 증명하기 전과 P1~P4 를 충족하기 전에는 연결 해제와 ④a 를 켜지 않는다. 관측값은 증명이 아니다 |
      | 추가 | 한 요청 안에서 벽시계와 monotonic 경과 차이가 O-2 를 넘으면(불연속) 거부한다 |
      | 추가 | 판독기가 오류를 내면 거부한다 |
      | 추가 | 콜드 스타트 기준점보다 뒤로 가도 역행으로 본다. 기준점을 기록하기 전에는 쓰기와 판정을 하지 않는다 |
      | 빠짐 | 시계 동기화 상태를 확인할 수 없으면 동의 기록, 해제 마커 기록, 동의 판정과 Core 의 동의 확정을 거부한다 |
      | 빠짐 | 콜드 스타트 뒤 동기화 상태 확인을 통과하기 전에는 쓰기와 판정을 하지 않는다 |
      | 빠짐 | 동기화 상태를 읽을 수 없으면 그 이유로 P2 활성화 차단을 유지한다. P2 (iii) 의 "동기화 상태 판독 가능"은 판독기 구현으로 바뀐다 |
      | 빠짐 | 시계가 허용 오차를 넘은 것을 알면 거부한다(P2 (iv) 의 "오차 초과"). 새 문장은 위의 역행, 불연속, 판독기 오류만 거부 조건으로 둔다 |

      - 빠지는 이유: 실행 환경에서 동기화 상태를 직접 읽을 수 있는지가 UNKNOWN 이다. DEC-150 의 2차 Owner 승인(2026-12-16, "두 층 분리안을 승인한다")은 직접 관측할 수 없다는 사실을 매 요청의 거부 조건에서 빼고, 실제 이상은 요청마다 거부하며, 오차 상한의 증명은 P2 활성화 조건에 남겼다.
      - 대신 막는 것: 역행, 요청 안의 불연속, 판독기 오류의 거부와 O-2, P1~P4 활성화 차단.
      - OAuth 에서 이 판독을 따르는 곳: 인가 시작 기록, 로그인 콜백의 소비 전과 동의 기록 직전, 동의 기록, 해제 표식, 동의 고정과 거래 닫기와 발급 예약, Grant 연결. `/token` 의 코드 교환과 갱신은 이 판독의 대상이 아니며 만료와 폐기 상태로 판정한다. 그래서 토큰 만료는 서버 사이의 시각 차이만큼(10초 안) 늦게 적용될 수 있다.
      - **남은 위험(Owner 조건부 수용, 2026-12-23).** 일정한 시계 오차는 직접 탐지할 수 없다. 요청 사이의 시각 전진과 서버 사이의 시각 차이도 요청 때 감지하지 못한다. 서버 사이의 시각 차이가 10초를 넘으면 만료, 폐기, 동의 시각의 판정이 그 차이만큼 어긋날 수 있다. 계정 정지와 자격 회수의 상태 확인, Grant 폐기 확인은 시계와 무관하게 거부한다. 옛 문장은 동기화 상태를 확인할 수 없으면 모두 거부했지만 새 문장은 그 이유만으로 거부하지 않는다. δ, ε_ttl, W_max 의 증명과 P1~P4 활성화 차단은 이 수용으로 풀리지 않는다. 동의 확정과 폐기가 겹친 경우는 아래 5초 전제를 따른다.
      - **시계 전제의 작성 측 정리(2026-12-23).** 동의 확정과 폐기가 겹친 경우에는 서버 시각 차이와 폐기 기록 지연의 합이 5초를 넘으면 동의 시각과 폐기 시각의 순서가 어긋날 수 있다. Owner 가 수용한 것은 일정한 시계 오차를 직접 탐지하지 못한다는 위험이다. 5초 전제는 검수에서 더 정확히 정리한 조건이다. `main` 병합을 요청할 때 Owner 에게 알렸고, Owner 가 [PR #185](https://github.com/ranikun-labs/harness-foundation-docs/pull/185) 를 병합했다. 5초 전제만 따로 승인한 기록은 없다.

      | 조건 | 검증 기록 |
      |---|---|
      | 남는 차이에 대한 Owner 확인 | Owner 조건부 승인 2026-12-23([RPL-557 코멘트 12666](https://ranikunlabs.atlassian.net/browse/RPL-557?focusedCommentId=12666), Main 세션 전달) |
      | 역행, 급변(요청 안의 불연속), 판독 실패의 거부: OAuth 쪽 구현(고정 HEAD) | oh-my-ai `ba0df16b` `oauth-clock-sync`, `oauth-g1-callback` "콜백은 소비 전과 동의 기록 직전에 시계 판독을 확인한다", `oauth-g3-login-start` "인가 시작 기록도 시계 판독을 따른다" |
      | 역행, 급변, 판독 실패의 거부: Core 의 동의 확정 구현(고정 HEAD) | platform-services `4397b86763a1aa8a523ba7c56dff3e30aad95406` `ConsentClockCheckTest`: 동의 토큰 소비 전과 후에 역행, 한 요청 안의 10초 초과 불연속, 판독 실패를 거부한다. 소비 전 거부면 토큰을 소비하지 않는다. 인스턴스를 잠그지 않으며, 관측한 가장 늦은 시각을 따라잡으면 다시 통과한다(OAuth 서버는 역행이나 불연속을 감지하면 그 인스턴스가 끝날 때까지 잠근다). 연결 해제 경로에는 적용하지 않는다. Core 의 해제 Handoff 는 동의 시각을 기록하지 않으며, 해제 시각은 OAuth 서버가 시계 판독을 거쳐 기록하기 때문이다 |
      | 토큰 만료, 폐기, 동의 시각의 안전성 검증: OAuth 쪽 | oh-my-ai `ba0df16b` 동의 시각은 10초 미래까지 허용하고 11초는 거부(`oauth-g1-consent-bound`), 해제 표식은 해제 시각 + 10초(`oauth-disconnect` "consentedAt = :d는 폐기, :d + 1은 보존"), 1회용 연결값은 만료와 같은 초면 거부(`oauth-identity-bridge`), refresh 는 `oauth-harden` "유휴 30일이 지난 RT는 회전 없이 거부되고 grant가 폐기된다"와 "iiat 기준 절대 90일을 넘은 RT는 회전 시점과 무관하게 거부된다", access 는 `oauth-verify` "만료(서버 시계 기준)면 401" |
      | 폐기 시각의 안전성 검증: Core 쪽 | platform-services `4397b86763a1aa8a523ba7c56dff3e30aad95406` `AccountStatusCommandServiceTest`, `IdentityAccountStatusConfigurationTest`, `DevAiConsentBearerFilterTest`: 폐기 시각은 현재 시각에 설정한 여유(최소 10초)를 더해 기록하고, 여유 설정이 10초 미만이면 기동하지 않는다. 발급 시각이 폐기 시각 이하인 웹 Access 는 거부한다. 서버 시각 차이와 처리 지연의 합이 10초 이내라는 전제에서 성립한다 |
      | 동의 시각의 안전성 검증: Core 쪽 | platform-services `4397b86763a1aa8a523ba7c56dff3e30aad95406` `ConsentClockCheckTest`, `ConsentAccessIssueTimeTest`: 동의 확정은 계정 상태와 폐기 시각을 읽고, 발급 시각이 폐기 시각 이하인 Access 를 동의 토큰 소비 전에 거부한다. 그 읽기부터 5초를 넘으면 동의 시각을 기록하지 않는다. 폐기 시각과의 순서는 서버 시각 차이와 폐기 기록 지연의 합이 5초 이내라는 전제에서 성립하며, §5.5 산식의 가정은 이 범위 안이다. 실제 시각 차이의 측정은 NOT_RUN 이다 |
      | 토큰 만료의 안전성 검증: Core 쪽 | platform-services `4397b86763a1aa8a523ba7c56dff3e30aad95406` `DevAiAuthFlowTest`, `DevAiConsentBearerFilterTest`(만료 뒤 10초 통과, 10.001초 거부): 웹 Access 만료의 허용 오차는 기본 10초이고 30초를 넘게 설정하면 기동하지 않는다. 만료는 허용 오차(기본 10초)와 서버 시각 차이를 더한 만큼(기본값에서 최대 약 20초) 늦게 적용될 수 있다. 서버 시각 차이가 10초 이내라는 전제에서 성립한다 |
      | OAuth 쪽 구현의 독립 검수 | oh-my-ai [#724](https://github.com/ranikun-labs/oh-my-ai/pull/724), HEAD `ba0df16b28290f4439e4acd48ec158cdb282927d`, 독립 검수 MERGE_READY(gate) 2026-12-23. CI: PR checks |
      | Core 쪽 구현의 독립 검수 | MERGE_READY(gate), 2026-12-23, platform-services `4397b86763a1aa8a523ba7c56dff3e30aad95406` |

    - **IP 단위 요청 제한.** §2.1·§11 의 RPL-450 블록과 §11 첫 줄, §12 U-1 의 Dev AI 진입 경로 문장. 발효해도 다음 조건을 지킨다.
      - 적용 경로는 다음과 같다. 가입, 인증 메일 요청, 인증 코드 확인, 비밀번호 로그인, 세션 갱신, Google 로그인 시작, 부록 O 의 세 경로, 동의 토큰, 동의 확정, 부록 M.7 의 연결 확인 코드 요청과 확인, 부록 P 의 재설정 요청과 확인. 로그아웃과 Google callback 은 제외한다(§11).
      - 현재 구성은 앞단 프록시가 없는 직결을 전제로 한다. 프록시를 도입하면 신뢰 경계와 클라이언트 IP 판별을 다시 검증한 뒤 적용한다(MUST).
      - 한도 숫자는 계약 고정값이 아니라 설정 기본값이다. 가입과 인증 메일 요청은 각각 10분 30회를 초기 운영값으로 쓰고 운영 중 설정으로 바꾼다. 부록 P 의 재설정 요청 10분 5회는 이 변경에 포함하지 않는다. 기존 이메일별 제한, 인증번호 발송 한도, 남용 방지 장치는 그대로 유지한다. 부록 P 의 재설정 한도는 이 묶음의 발효와 상관없이 부록 P 를 따른다.
      - "확인 전에는 켜지 않는다"와 "기본 true"는 이렇게 읽는다. 기본 true 는 설정이 빠져도 제한이 사라지지 않게 하는 값이다. 환경마다 진입 구성에서 클라이언트 IP 를 바르게 판별하는지 먼저 확인하고, 확인하지 못한 환경에는 Dev AI 인증 경로를 공개하지 않는다. 제한을 끄고 공개하는 방법으로 대신하지 않는다(MUST NOT). 끄는 변경은 Owner 확인 대상이다.

      | 조건 | 검증 기록 |
      |---|---|
      | 신뢰할 수 있는 클라이언트 주소 판별 | PASS. API Gateway `requestContext` 의 `sourceIp` 만 쓴다. 독립 검증 2026-12-23, platform-services `324c4172`·`6d6f68cf` |
      | 헤더 위조로 우회되지 않음 | PASS. 헤더 11종을 위조해도 계수 칸이 바뀌지 않는다. 같은 검증. Lambda 진입 코드 시험이며 실제 네트워크 시험은 아니다(`ApiGatewayIpRateLimitTest`) |
      | 저장이나 계수에 실패하면 거부 | PASS. 같은 검증 |
      | 프록시 경계(DNS 연결, 진입 도메인, 우회 진입 주소, 연동 형식, 파라미터 변경 여부) | PASS, DEV, 2026-12-23. 다른 환경은 공개하기 전에 따로 확인하고 환경 이름과 날짜를 여기에 더한다 |
      | 가입과 인증 메일 요청 10분 30회의 구현(고정 HEAD) | platform-services `4397b86763a1aa8a523ba7c56dff3e30aad95406` `DevAiAddressLimitTest`, `DevAiIpRateLimitPropertiesTest`: 가입과 인증 메일 요청은 각각 한 주소에서 10분에 30회까지 받고 31번째는 429 다. 설정으로 바꿀 수 있다. 메일 주소별 하루 10통과 계정별 로그인 실패 잠금은 그대로다 |
      | 429 응답과 재시도 가능 시간 안내: 서버 | platform-services `4397b86763a1aa8a523ba7c56dff3e30aad95406` `DevAiAddressLimitTest`. 429 응답에 `Retry-After` 를 넣고, 허용된 Origin 의 화면이 읽을 수 있게 노출한다. 허용 Origin 은 바꾸지 않았다 |
      | 429 응답과 재시도 가능 시간 안내: 화면 | oh-my-ai-fe `e4702adc7099358e49379bba45b7b42ff8872370`. 요청 과다(429)이면 가입, 로그인, 인증번호 확인·재발송, 비밀번호 재설정, 연결 허용, Google 확인 화면이 제한 사실과 다시 시도할 때를 알린다. 서버가 준 `Retry-After`를 분으로 올려 보이고, 없거나 형식이 틀리면 "잠시 뒤"로 알린다. 가입 직후 자동 발송이 제한된 때도 바로 알리며 다시 받기는 잠기지 않는다. 같은 인터넷을 쓰는 다른 사람의 요청도 함께 센다고 안내한다. 연결 코드의 `CODE_LIMITED`는 시간이 없어 "잠시 뒤"로만 알린다. 코드 대조와 로컬 시험이며, 실제 브라우저와 배포된 서버 사이 시험은 NOT_RUN이다 |
      | 정상 이용자 오차단 | 이 조건은 정한 한도 안의 정상 이용이 막히지 않고, 한도를 넘은 이용자가 이유와 다시 시도할 때를 아는 것을 요구한다. 확인한 것(platform-services `4397b86763a1aa8a523ba7c56dff3e30aad95406` `DevAiAddressLimitTest`, `DevAiConnectCodeFlowTest`): 한 주소에서 서로 다른 이용자 30명이 10분 안에 가입해도 막히지 않는다. 31번째 가입은 429 와 `Retry-After` 를 받고, 10분 창이 지나면 같은 주소에서 다시 가입된다. 서로 다른 이용자 30명이 한 주소에서 인증 메일을 요청하면 각자 한 통을 받는다. 31번째 요청은 429 와 `Retry-After` 를 받고, 창이 지나면 같은 주소에서 다시 보낸다. 연결 확인 코드 요청과 확인은 각각 한 주소에서 60초에 30회까지 받고, 넘으면 429 와 `Retry-After` 를 받으며, 창이 지나면 다시 받는다. 확인하지 않은 것: 실제 이용 환경에서 막히는 빈도. 공개한 뒤 관찰하고 한도는 설정으로 조정한다 |
      | 위 구현 고정 HEAD 의 독립 검수 | 서버 MERGE_READY(gate), platform-services `4397b86763a1aa8a523ba7c56dff3e30aad95406`. 화면 MERGE_READY(gate), oh-my-ai-fe `e4702adc7099358e49379bba45b7b42ff8872370`. 모두 2026-12-23 |

      - 이 묶음이 발효하기 전에는 `main` §11 의 "승인된 진입 경로(Cloudflare 등)"가 유효하다. 이 묶음이 발효하면 DNS 전용 주소로 들어오는 API Gateway 가 Dev AI 인증의 승인된 진입 경로가 된다.

  - **발효하지 않는다.** 기존의 별도 Owner Gate 를 유지한다.
    - RPL-448 토큰 사슬 폐기: §4.3 의 4~6단계, §10.2 "기간 구분"과 (h)(b)의 `/revoke` 문장, §10.2.d, §17.7.a T8 과 §17.7.b 의 `/revoke` 문장. 계약은 발효 전이고 구현은 일부 들어 있다. 구현이 있다는 사실은 발효의 근거가 아니다.
    - DEC-149 가입 중계: §3.11.1, §3.11.3, §3.11.6, §3.11.7, §3.11.9 에서 바뀐 문장 전부.
    - RPL-621 가입 안내 메일, 부록 K(색인), 부록 L 의 나머지(L.2, L.6, L.9 의 나머지, L.10~L.12).
    - DynamoDB 응답 Date 헤더 비교(§10.2.a P2 의 보조 이상 감지).
    - RPL-633 개인 문서 허브: 부록 P.6 표의 문서 허브 행과 그 설명. 부록 P 가 발효해도 제외하며, `main` 에 병합돼도 별도 Owner 승인 전까지 효력이 없다.
    - RPL-633 문서 허브의 권한, 호출, 삭제: 부록 T 전체, §17.3 의 문서 허브 행과 메모, 부록 N.10, 그리고 이를 가리키는 본문의 안내 문장. 부록 N 이 발효해도 N.10 은 제외한다. 이 내용은 `dev` 에만 있는 제안이다. `dev` 병합은 발효가 아니며, `main` 에 병합돼도 별도 Owner 승인 전까지 효력이 없다.
    - RPL-644 동의 화면의 가린 계정 표시: §10.2 1단계 앞 블록의 해당 문장. 표시하기로 한 결정(DEC-203)은 있으나 계약 발효 승인은 없다.
    - `[제안]`·`[미결]`·UNKNOWN·"Owner 결정 대기" 표기. 단 위에서 발효한다고 적은 항목은 제외한다.
  - **잠정과 미정.** 부록 M~P 의 잠정값은 법률 검토나 후속 결정 전까지 그 값으로 적용한다. 미정은 값이 없다는 뜻이며, 정하기 전에는 그 값이 필요한 기능을 켜지 않는다.
  - **옛 문장이 유효한 범위.** "발효하지 않는다"의 RPL-448 과 DEC-149 가 바꾼 문장에 적용한다. 검증 기록에 "대기"가 있는 묶음에도 적용하며, 2026-12-23 현재 그런 묶음은 없다. 그 문장은 `main` `c7ca5939a410224b57509096b0c25fb742c5c856` 의 같은 절이 계속 유효하다. 그 절에 해당 규칙이 없으면 효력 있는 규칙도 없다.
  - **DEC-181 시험 예외.** 새로 발효하는 것이 아니라 `dev` 병합 때부터 있던 한정 예외다. 일반 공개 전에 끝난다.
- 추적 메모: Jira RPL-449 제목은 "브라우저 경유 단명 서명 확인서 방식"이나 이 계약은 DynamoDB 1회용 핸드오프다(§10). 후속 Jira 제목 정정 필요
- Implementation completed: No
- Runtime supported: No
- Product released: No
- Term scope: 이 문서는 Backend Service Foundation(`DEC-059`)에 속한다. `oh-my-ai` 의 "Shared Platform"(`DEC-005`)과 무관하다.

## 0. 이 문서의 목적과 읽는 법

**해결할 문제.** 서버(ECS·Aurora)가 꺼져 있어도 MCP 토큰 갱신과 첫 화면(Snapshot) 조회가 되도록 V2는 일부 경로를 서버리스(Lambda + DynamoDB)로 뺀다. 이 경로는 제품의 기존 인증(Gateway·Core·Aurora·Redis)을 거치지 않으므로, "정지된 계정을 누가 어떻게 막는가", "토큰은 누가 서명하는가", "로그아웃은 무엇을 폐기하는가"를 별도 계약으로 고정해야 한다. 독립 설계 검수(RPL-433, BLOCKER 2 / MAJOR 4 / MINOR 6)가 이 계약을 P1·P4 착수 조건으로 요구했다.

**이 문서가 하는 일.** P1·P4 구현이 따라야 할 MUST / MUST NOT, 실패 시 동작, 근거를 정한다. 구현 완료를 주장하지 않는다. Draft 이며, 독립 Delta 검수를 통과해야 잠정 결정이 확정된다(§13).

**작성자 제안 표기.** 상태 이름, `typ` 값, 로그아웃 순서, 해시 알고리즘처럼 입력 문서에 명시되지 않은 값에는 "작성자 제안(확정 아님)"을 붙였다. Delta 검수에서 확인한다.

**표기 규칙.**

| 표기 | 뜻 |
|---|---|
| MUST / MUST NOT | 위반하면 안전 경계 위반이다. 예외는 계약 개정으로만 만든다 |
| SHOULD | 이유 없이 어기지 않는다 |
| [잠정] | Owner 가 잠정 승인한 결정. §13 절차 전에는 확정으로 쓰지 않는다 |
| **결정 필요(Owner) O-n** | 입력 문서에 근거가 없어 수치·정책을 정하지 않았다. 정해지기 전에는 해당 부분을 구현하지 않는다 |
| UNKNOWN | 사실 확인이 안 됐다. §12 에 모았다 |
| NOT_RUN | 실행·실측하지 않았다 |

**근거 표기.** 각 절 끝의 "근거" 줄에 DEC 번호와 RPL-433 검수 지적(BLOCKER / MAJOR / MINOR)을 적는다. 지적 전체 대조표는 부록 A 다.

---

### 0.1 개정 블록과 구계약의 우선순위 (2026-12-18, 발효(DEC-170, 2026-12-18))

- 규칙: 발효 전에는 구계약 원문이 효력을 유지한다. 신규 `[개정 …]` 블록은 발효 승인과 `main` 병합(DEC-193) 뒤에만 원문을 대체한다. 발효 뒤에는 같은 주제에서 개정 블록이 원문보다 우선한다.
- 현재 상태(DEC-170·DEC-193): 2026-12-18 에 Owner 가 승인했고 2026-12-23 `main` 병합으로 정식 발효했다. 아래 표의 '발효 시 처리'를 적용한다. 배포와 기능 활성화는 별도 승인이다.
- 원문은 지우지 않는다. 대체되는 원문에는 "[폐기·대체: …]" 머리표를 붙여 이력을 남긴다.

| 주제 | 구계약 원문(발효 전 효력 유지) | 신규 블록(우선 적용 대상) | 발효 시 처리 |
|---|---|---|---|
| 사용자별 동의 변경 | §10.2.c-4 "동의 세대 전환과 ClientEpoch 증가를 한 원자 쓰기" 문장 | §10.2.c-4 사용자별 변경 표식 블록 (승인 묶음 A20) | 원문 문장을 블록 문안으로 대체. 근거 반영 완료(2026-12-18, 안전성 근거 소절) |
| 로그인 세션 1회 재사용 | §10.2 1단계 앞 블록의 "로그인 세션 1회 재사용 (MUST), 수명 300초" | DEC-168 폐기 표기, 연속 인가 트랜잭션 AuthTx# (A15·A23) | 원문에 폐기 머리표 유지, 대체 대상 AuthTx# |
| 재동의 생략 | §10.2 G1(b) 8시간 재동의 생략 A안 | G1(b) 블록 2026-12-18 정리 (A19): V0.1 미적용 | V0.1 에서 새 /authorize 에 미적용, B안은 향후 과제 |
| 시간 오차 | §5.5 3차 정정의 "기본값 미결정" 문장 | §5.5 2026-12-18 확정 표기 (A11): 기본 10초, 상한 30초 | 확정 값으로 대체 |
| 재개 트랜잭션 키 | §10.2.c·G1(c) 재개 블록의 "cid 와 상호작용 uid 에서 파생" 문장 | cid 만 파생하는 정정 줄 (A23) | 정정 반영, 발효(DEC-170) 확정 |
| 분리 실패 응답 | §10.2.c-6 의 "503 으로 닫는다" 문장 | 구현 차이 기록(403 재연결 안내) | 정정 완료(2026-12-18): 403 restartDenied, fail-closed |
| 가입 응답 | §3.10.a 의 409 (2차에서 이미 폐지) | 201 verification_required | 이미 대체됨 |

## 1. 범위와 비범위

### 1.1 범위

| 구분 | 대상 |
|---|---|
| P1 | 자체 OAuth Lambda(Dev AI 용 MCP 인가 서버, 토큰 엔드포인트, refresh 회전), MCP 리소스 서버의 access 토큰 검증, Identity Bridge |
| P4 | Snapshot 읽기 토큰의 발급·검증, 폐기 마커(`revokedAfter`), Snapshot 읽기 Lambda |
| 공통 | `account_status`, KMS 키(Snapshot 1개, §6), 로그아웃 폐기 경계, Lambda 보호 요약 |

### 1.2 비범위

| 구분 | 내용 |
|---|---|
| 기존 제품 로그인·응답 | MUST NOT 바꾼다. 제품 access / refresh 토큰의 발급·검증·응답 형식은 이 계약의 대상이 아니다(DEC-101: 로그인 응답 불변). 단 §9 로그아웃은 제품 로그아웃 경로가 폐기 3종을 모두 수행하도록 요구한다. 이는 제품 로그인 응답의 변경이 아니라 로그아웃 동작의 변경이며, 별도 구현 PR 에서 Owner 승인을 받는다 |
| PROD | 이 계약은 DEV 설계다. PROD 적용은 별도 결정이다. PROD 실체·가동 형태는 UNKNOWN 이다 |
| 개인정보 암호화(RPL-424) | P4 착수 조건에서 제외한다. 베타 실데이터 투입 전 필수 과제로 별도 추적한다(DEC-107). Snapshot 이 숫자만 노출한다는 전제(§7)에 의존한다 |
| 제품 Refresh 해시 저장·재사용 탐지 | 제품 인증(D6) 범위 밖이다. 별도 보안 과제다. §15 에 차이로 기록한다 |
| 베타 온보딩(P2), 유휴 종료(P3) | 이 계약의 대상이 아니다 |
| 가격·비용·비밀값 | 이 문서에 쓰지 않는다 |

**근거:** DEC-101, DEC-107. 지적 BLOCKER(P4 토큰 발급 주체), 기존 코드 항목 중 PII.

---

## 2. 주체와 신뢰 경계

### 2.1 주체

| 주체 | 위치 | 역할 |
|---|---|---|
| Identity(Core) | ECS, VPC 안, Aurora·Redis 접근 가능 (주석: 아래 RPL-446 개정 블록(DEC-170)으로 대체: Identity Lambda, VPC 밖, DynamoDB 정본. 개정 블록이 우선) | 제품 로그인, 계정 상태의 원천(Aurora), Snapshot 토큰 발급, Bridge 핸드오프 기록(§10) |
| Gateway(SCG) | ECS, VPC 안 | 제품 access 토큰 검증, blacklist 조회. MCP·Snapshot·Dev AI 인증(`/api/v1/auth/dev-ai/**`) 경로에 관여하지 않는다 |
| OAuth Lambda | VPC 밖 | MCP 인가 서버. `/authorize`·`/token`. MCP access(Opaque)·refresh 발급, refresh 회전. 기동용 Provider 키는 있으나 MCP access·refresh 서명에 쓰지 않는다(§4.7). JWKS 는 공개될 수 있으나 MCP 검증 경로는 이를 쓰지 않는다 |
| MCP 리소스 서버(MCP Lambda) | VPC 밖 | MCP access(Opaque) 레코드·grant·`account_status` 를 요청마다 DynamoDB 에서 읽어 검증(§4.7). 토큰·grant 테이블 쓰기 없음 |
| Snapshot 읽기 Lambda | VPC 밖 | Snapshot 토큰 검증, 폐기 마커 확인, Snapshot 데이터 읽기 |
| Snapshot 폐기 Lambda | VPC 밖 | Spring 이 꺼져 있어도 Snapshot 토큰의 세션 폐기 마커만 기록(§9.6). 데이터 읽기·`kms:Sign` 없음 |
| 브라우저 | 사용자 | 토큰 보관·전달. 신뢰하지 않는다. 서명하지 않는다 |

물리 함수 개수는 자유다(불필요하게 늘리지 않는다. 폐기 경로의 권고 구성은 §9.6.6). 단 `kms:Sign`(Snapshot 키), Snapshot 데이터 읽기, `ses:SendEmail` 세 권한은 MUST NOT 한 함수에 모은다. Snapshot 폐기 경로를 맡는 함수는 이 중 어느 것도 갖지 않는다. 모든 Lambda 는 MUST VPC 밖에 두고 Aurora·Redis 에 접근하지 않는다.

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §2.1 주체·Lambda 접근 경계.**
> - Identity(Core, ECS·Aurora) 주체는 **Identity Lambda**(Java 21 Spring Boot, SnapStart, VPC 밖)로 바뀐다. 계정 상태·Dev AI 자격·두 마커의 정본은 DynamoDB `<env>-platform-account-status` 항목이고, 계정 상세·자격증명·refresh family 는 신규 `<env>-platform-identity` 테이블이다(설계 §4). Aurora 는 Identity 원천이 아니다(Finance·Carelog 의 Aurora 사용은 그대로다).
> - 제품 access·refresh 토큰 발급과 Bridge 핸드오프 기록(§10)은 Identity Lambda 가 맡는다. 제품 HMAC 계약은 그대로다(§2.2 서명 키 변경 없음).
> - "모든 Lambda 는 Aurora·Redis 에 접근하지 않는다"를 다음으로 바꾼다: **Identity Lambda 만** Redis 에 접근할 수 있고, 용도는 (a) 가입·로그인·인증코드 rate limit 카운터, (b) Gateway 가 조회하는 제품 access 토큰 blacklist 기록 두 가지뿐이다. Redis 는 정본이 아니다(상태·자격·마커를 Redis 에 두거나 캐시하지 않는다). OAuth·MCP·Snapshot 읽기·Snapshot 폐기 Lambda 는 기존대로 Aurora·Redis 에 접근하지 않는다. Identity Lambda 도 Aurora 에 접근하지 않는다. 위 Redis 두 용도 제한은 그대로이며, G4 동의 확인 토큰은 Redis 에 저장하지 않는다(§10.2 개정). [RPL-450 발효 전: (a) rate limit 카운터는 아래 RPL-450 블록에서 DynamoDB 로 정의한다. 발효 시 이 블록을 갱신한다. 근거: platform-services c4117e2 `adapter/dynamodb/DynamoDevAiIpRateLimiter.java:25, 64`, `DevAiAuthConfiguration.java:149-157`.]
> - (b) 의 Redis 는 Gateway 가 실제로 조회하는 인스턴스여야 한다. 그 위치와 VPC 밖 접근 가능 여부는 UNKNOWN(D-5 조사 중)이며, 확인 전에는 이 경로를 운영 중으로 보지 않는다.
> - **세션 책임 분리(MUST, RPL-446 명시).** 제품 로그인 세션(제품 access·refresh, Gateway blacklist, 제품 폐기 3종 §9.1)과 OAuth AS 세션·MCP 토큰(Consent·Grant·Token Family, `mcpRevokedAfter`)은 발급 주체·저장소·폐기 수단이 분리된다. 한쪽의 로그아웃·폐기는 다른 쪽을 암묵적으로 폐기하지 않는다. 제품 로그아웃은 MCP grant 를 폐기하지 않는다(§9 기존 규칙, §14.1 N2, T58 과 같다).
>   - 계정 차단·회수는 양쪽에 모두 적용된다. 차단은 `accountStatus`(ACTIVE 판정)와 두 마커로 제품·MCP 경로를 모두 막는다. 자격 회수는 `devAiAccess`·`mcpRevokedAfter` 와 `REVOKE_PENDING#` 으로 MCP 경로를 막는다.
>   - 제품 로그아웃이 기록하는 `revokedAfter` 는 MCP 판정에 쓰지 않는다. MCP 판정은 `accountStatus` 와 `mcpRevokedAfter` 만 쓴다(§3.10, 기존 문구와 같다).
>   - Dev AI 로그인 세션은 폐기 판정에서 제품 로그인 세션 쪽(`revokedAfter` 적용)으로 본다. 로그아웃 범위는 UNKNOWN(§3.10 보충 UNKNOWN(5))이다. [DEC-159 로 방향 확정(현재 로그인 Family 만 폐기), 부록 J.2 참조]
> - 유지되는 안전 계약: 세 권한(`kms:Sign`, Snapshot 데이터 읽기, `ses:SendEmail`)은 한 함수에 모으지 않는다. Identity Lambda 가 이메일 인증용 `ses:SendEmail` 을 가지면 `kms:Sign` 은 다른 함수가 가진다(§6.2 개정). 모든 Lambda 는 VPC 밖이다.

> **[개정 RPL-450 · 2026-12-19 · 발효 전] §2.1 IP 단위 요청 제한 카운터 저장소.** 위 개정 블록의 (a) "가입·로그인·인증코드 rate limit 카운터"를 Redis 용도에서 **제외**한다. Redis 허용 용도는 (b) Gateway blacklist 하나뿐이다. (a) 카운터는 DynamoDB identity 테이블 항목으로 정의한다.
> - 키: `RL#<bucket>#<HMAC(IP 또는 IPv6 /64)>#<windowStart>`. `<bucket>` 은 아래 §11 개정 RPL-450 블록의 버킷 이름이다.
> - 판정: 원자 `UpdateItem`(`ADD` 로 카운터 +1)에 조건식(카운터가 한도 미만일 때만 성공)을 붙여 한 번에 판정한다. 조건 실패는 제한 초과(429)다. 판정 근거는 키의 `windowStart` 시각 비교다. TTL 은 정리 전용이며, TTL 삭제 시점에 따라 판정이 달라지면 안 된다.
> - 카운터는 정본이 아니다. 계정 상태·자격·마커 판정에 쓰지 않는다. §17.2.a 의 `version` 규칙은 이 항목에 적용하지 않는다(계정·자격 항목이 아니다). 카운터 쓰기는 Identity Lambda 만 한다(§2.1, §17.3).
> - IP 원문은 저장하지도 로그에 남기지도 않는다. 해시 키는 이메일 인덱스 HMAC 키 `K` 에서 `K_ip = HMAC(K, "devai-ratelimit-ip")` 로 파생해 쓰며, `K` 를 그대로 재사용하지 않는다. 기존 로그인 실패 카운터의 `devai-loginfail-anon` 은 키 파생이 아니라 메시지 접두 방식(`HMAC(K, "devai-loginfail-anon\0" + …)`)이며, 두 방식은 용도별로 분리한다(전제: 같은 키를 쓰는 다른 HMAC 입력이 해당 접두로 시작하지 않는다). 통일 방향은 별도 결정(RPL-450)이다.

### 2.2 누가 무엇에 서명하고 누가 무엇을 검증하는가

| 객체 | 서명 주체 | 서명 키 | 검증 주체 | 검증 방법 |
|---|---|---|---|---|
| MCP access 토큰(Opaque, §4.7) | OAuth Lambda | 서명 없음(불투명 값, 저장은 SHA-256 해시) | MCP 리소스 서버 | 해시 키로 토큰 레코드·grant·`account_status` 를 요청마다 ConsistentRead 조회 |
| MCP refresh 토큰 | 서명하지 않음(불투명 값) | 해당 없음 | OAuth Lambda | SHA-256 해시로 DynamoDB 조회, 조건부 consume |
| Snapshot 토큰(`typ=snapshot`) | Identity(Core) | Snapshot KMS 키 | Snapshot 읽기 Lambda, Snapshot 폐기 Lambda(§9.6) | Snapshot 공개키, 로컬 검증 + 폐기 마커 조회(읽기). 폐기 Lambda 는 공개키 검증만 한다 |
| Identity Bridge 핸드오프(§10) | 서명하지 않음. Core 가 DynamoDB 에 1회용 레코드를 기록 | 해당 없음(키 불필요. DEC-108 개정 영향은 §15 D-13) | OAuth Lambda | 불투명 nonce 를 조건부 consume + `account_status` 확인 |
| 제품 access / refresh 토큰 | Identity(Core) | 기존 HMAC 비밀값(변경 없음) | Gateway, Core | 기존 방식(변경 없음) |

MUST NOT 규칙:

- Carelog·Finance 등 제품 서비스는 Snapshot 토큰·MCP 토큰 어느 것에도 서명하지 않는다. 서명 키에 `kms:Sign` 권한을 갖지 않는다(`identity-token-contract.md` §16 정합).
- OAuth Lambda 와 Snapshot 읽기 Lambda 는 제품 HMAC 비밀값과 Gateway 비밀값을 보유하지 않는다(§10).
- 한 종류의 서명 키로 서명한 토큰을 다른 종류의 검증 경로가 받아들이면 안 된다. 검증자는 키(kid)·`aud`·`typ` 셋을 모두 확인한다(§5).
- 브라우저가 전달한 값은 서명 검증 전에는 신뢰하지 않는다.

**근거:** DEC-101, DEC-108. 지적 BLOCKER(P4 발급 주체 모순), BLOCKER(Bridge 경로 없음).

---

## 3. account_status

> **정본 우선(MUST).** Dev AI 판정·회수·`mcpRevokedAfter` 기록은 §3.10이 우선한다. 이 절의 다른 문구와 충돌하면 §3.10을 따른다.

### 3.1 목적

MCP access 토큰(30분)과 MCP refresh(유휴 30일 / 절대 90일)는 제품 Gateway 를 거치지 않는다. 계정 정지가 이 경로에 전달되지 않으면 정지된 계정이 최대 90일 동안 refresh 를 계속할 수 있다. `account_status` 는 이 경로가 계정 상태를 판단하는 유일한 근거다. 이벤트 전달에 의존하지 않는다(이벤트가 유실돼도 막혀야 한다).

### 3.2 저장소와 원천

- 원천(source of truth): Aurora 의 계정 상태(Identity).
- 사본: DynamoDB `account_status`(키: `accountId`). Lambda 는 이 사본만 읽는다.
- 사본은 MUST 강한 일관성 읽기(ConsistentRead)로 조회한다.

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §3.2 저장소와 원천.**
> - 원천(정본): DynamoDB `account_status` 항목 자체다. "Aurora 원천 + DynamoDB 사본" 구조와 "사본" 용어는 없어진다. 이 문서의 다른 절에서 "사본"은 발효 뒤 "`account_status` 항목"으로 읽는다.
> - 읽기는 MUST ConsistentRead 다(변경 없음). 모든 쓰기는 MUST 단일 항목 조건부 쓰기(`version = :readV`, 행 생성은 `attribute_not_exists(accountId)`)이거나, 여러 항목을 함께 바꿀 때는 그 조건을 포함한 `TransactWriteItems` 1회다. 단, 마커 단독 갱신(로그아웃 `revokedAfter`, §8.1·§9)은 `version` 조건·증가 대상이 아니며 마커 단조 조건만 쓴다.
> - 유지되는 안전 계약: 정본은 하나이며 복제하지 않는다. 행 없음·미지값·읽기 실패는 거부(503 구분)다.

### 3.3 상태 값과 전이

| 값(작성자 제안, 확정 아님) | 뜻 | 허용 여부 |
|---|---|---|
| `ACTIVE` | 정상 | 허용 |
| `SUSPENDED` | 정지(복구 가능) | 거부 |
| `WITHDRAWN` | 탈퇴(복구 불가, `sub` 재사용 금지. 번호 생성 규칙은 부록 N.1) | 거부 |
| `INACTIVE` | 가입 대기(Aurora 원천 값, O-6 결정). 사본에는 재조정이 막는 방향으로만 쓴다(§3.6) | 거부 |

- 허용 판정은 값이 정확히 `ACTIVE` 일 때만이다. 행 없음, 알 수 없는 값, 빈 값, 읽기 실패는 모두 MUST 거부한다. `INACTIVE` 행이 있어도 거부한다(O-6 (c)).
- 허용되는 전이는 아래뿐이다. 이 밖의 전이는 MUST 거부한다.

| 전이 | 종류 |
|---|---|
| `ACTIVE → SUSPENDED` | 차단 |
| `ACTIVE → WITHDRAWN` | 차단 |
| `SUSPENDED → WITHDRAWN` | 차단 |
| `SUSPENDED → ACTIVE` | 해제 |
| `INACTIVE → ACTIVE` | 가입 완료(O-6). Identity 메서드 한 곳에서만 수행한다(§3.4) |

- 탈퇴는 P4 폐기 경로가 완성되기 전까지 MUST `SUSPENDED` 전이로 수행한다(`WITHDRAWN` 전이 경로는 그때까지 열지 않는다). 예외로 Dev AI 계정은 검수된 부록 N.2 절차에서만 `WITHDRAWN` 전이를 쓸 수 있다. 그 밖의 경로는 계속 열지 않는다. 탈퇴한 계정이 `ACTIVE` 로 남는 일이 없게 하기 위함이다.
- `WITHDRAWN` 은 종단 상태다. `sub` 는 MUST NOT 재사용한다. 행은 부록 N 의 조건과 절차로만 삭제할 수 있다. 그 밖의 삭제는 MUST NOT 이다.
- 사실(dev, platform-services `ed4a334` 기준): Aurora `AccountStatus` 는 `ACTIVE / INACTIVE` 뿐이고 정지·탈퇴 전이 코드가 없다. `INACTIVE` 는 가입 경로 `PlatformAccountEntity.createPending`(CarelogRegistrationStore)이 만들고, 가입 완료 시 `activatePendingRegistration` 이 `ACTIVE` 로 바꾼다. dev 의 CHECK 제약은 `('ACTIVE','INACTIVE')` 다. `SUSPENDED`·`WITHDRAWN` 은 dev 에 아직 없다. 미병합 Draft PR platform-services#94 에만 있으므로 현재 상태처럼 쓰지 않는다.
- 기존 `INACTIVE` 는 **O-6 결정(2026-12-10 Owner)**으로 '가입 대기' 의미를 유지한다. 신규 상태 사본을 만들지 않고 V2 접근을 거부한다. `ACTIVE` 가 아닌 모든 값은 거부 쪽으로 취급한다.

> **결정(O-6, 2026-12-10 Owner, RPL-447).**
> - `INACTIVE` 는 가입 대기 의미를 유지한다. 신규 상태 사본을 만들지 않고 V2 접근을 거부한다(행 없음 = 거부).
> - `INACTIVE → ACTIVE` 는 Identity 전이 메서드 한 곳에서만 수행한다(§3.4). 순서: Aurora 커밋 뒤 사본을 갱신한다. 사본 행이 없으면 `attribute_not_exists(accountId)` 조건부로 `ACTIVE` 행을 만든다. 사본 행이 있으면(재조정이 남긴 `INACTIVE` 행, §3.6 (c)) I2 조건부 `UpdateItem` 으로 `accountStatus` 를 `ACTIVE` 로 바꾼다. 두 경우 모두 `version` 은 I1 의 `newV` 를 쓰고, 두 마커는 낮추지 않는다(기존 값 유지).
> - 사본 쓰기가 실패하면 사본은 없거나 `INACTIVE` 로 남아 거부이므로 안전하다.
> - §3.6 의 '행 없음' 행은 `INACTIVE` 원천에 적용하지 않는다. 재조정은 `INACTIVE` 원천에 사본 행을 새로 만들지 않는다(MUST NOT).
>
> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] O-6 적용 방식.** `INACTIVE` 의 의미(가입 대기, 거부)는 그대로다(DEC-121 유지). 순서 문구("Aurora 커밋 뒤 사본 갱신")는 다음으로 바꾼다: 가입 시 `account_status` 행은 `INACTIVE`, `version = 1` 로 `attribute_not_exists(accountId)` 조건부 생성한다. 이메일 인증 완료 시 `TransactWriteItems` 1회로 인증 항목 소비 + 이메일 잠금 확정 + `INACTIVE → ACTIVE`(조건 `version = :readV AND accountStatus = INACTIVE`, `version + 1`)를 함께 쓴다. 이 쓰기는 `devAiAccess` 와 두 마커를 쓰지 않는다. [DEC-182 예외: Dev AI 가입의 최초 이메일 인증만 같은 트랜잭션에서 `devAiAccess` 를 쓸 수 있다(§3.10 "Open Beta 기본 이용 자격"). 두 마커는 여전히 쓰지 않는다] 유지되는 안전 계약: `INACTIVE` 는 거부, 마커는 낮추지 않는다.

### 3.4 전이는 한 곳에서만

모든 전이는 MUST Identity 의 메서드 한 곳에서만 일어난다(RPL-447). Aurora·DynamoDB 를 직접 수정하는 운영 절차, 다른 서비스의 직접 쓰기, 이벤트 소비자에 의한 쓰기는 MUST NOT 허용한다. 이 메서드가 §3.5 의 쓰기 순서와 §8 폐기 마커 기록을 함께 수행한다.

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §3.4.** "Identity 의 메서드 한 곳"은 Identity Lambda 의 전이 Use Case 한 곳이다. 운영자 도구는 이 Use Case 를 호출하며 DynamoDB 를 직접 수정하지 않는다(MUST NOT, 변경 없음). "§3.5 의 쓰기 순서"는 발효 뒤 §3.5 개정 블록의 단일 항목 조건부 쓰기를 뜻한다.

### 3.5 쓰기 순서와 직렬화

**직렬화.** 모든 전이는 MUST 계정 단위로 직렬화한다. Aurora 계정 행 잠금(`SELECT ... FOR UPDATE`) 또는 버전 컬럼 기반 낙관적 잠금 중 하나를 쓴다. 자격 전이(§3.10)는 I0 에 따라 행 잠금만 쓰며, 이 '또는 낙관적 잠금'을 적용하지 않는다. 같은 계정의 두 전이(예: 차단과 해제)가 동시에 실행되면 MUST NOT 안 된다. `account_status` 행은 MUST `version` 속성(Aurora 의 계정 상태 버전과 같은 값)을 가진다.

| 방향 | 순서 | 이유 |
|---|---|---|
| 차단(`ACTIVE→SUSPENDED/WITHDRAWN` 등) | 1) MUST 계정 행 하나에 대한 단일 조건부 `UpdateItem` 으로 (a) `account_status` 를 차단 값·새 `version` 으로 기록하고 (b) `revokedAfter`·`mcpRevokedAfter` 를 낙관적 조건(읽은 `version`과 읽은 마커 값)으로 `max(기존, 목표)` 갱신한다. 조건 실패 시 재조회·재계산 후 재시도한다. 조건식과 절차는 §17.2.a 가 정본이다(`TransactWriteItems` 를 쓰지 않는다. 같은 항목에 두 연산을 넣을 수 없기 때문이다). 2) Aurora 커밋 | 중간에 실패해도 사본이 먼저 막혀 있어 안전한 쪽으로 어긋난다. 상태와 마커를 한 항목에 묶어 한쪽만 반영되는 일을 막는다 |
| 해제(`SUSPENDED→ACTIVE`) | 1) Aurora 커밋 2) DynamoDB 를 `ACTIVE` 로 쓰되 MUST 조건부: 현재 값이 기대 값(`SUSPENDED`)이고 `version` 이 잠금 아래에서 읽은 값과 같을 때만(§3.10 I2) | 중간에 실패하거나 다른 전이가 끼어들어도 사본이 막혀 있다 |

- (§3.10 I1·I2·I6) 차단·해제도 버전 식 `max(Aurora, 사본) + 1` 과 조건 `version = :readV` 를 따른다. `devAiAccess` 는 건드리지 않는다.
- `mcpRevokedAfter` 는 차단 전이, Dev AI 자격 회수·재조정의 차단 방향(§3.10), Dev AI 비밀번호 재설정(부록 P)에서만 기록한다. 로그아웃은 기록하지 않는다(제품 로그아웃은 MCP grant 를 폐기하지 않는다. 의도된 동작이다, §14.1 N2). 값은 MUST `현재 시각 + 시계 오차 허용값(O-2)` 이다(`revokedAfter` 도 같다. 서버 간 시계가 앞서 있어도 방금 발급된 토큰이 살아남지 않게 한다). 두 값 모두 단조 증가(§8.1)한다.
- **MCP 폐기 효력.** OAuth Lambda 는 MUST 아래 세 경로에서 family(또는 AS 세션)의 생성 시각이 `mcpRevokedAfter` 이하이면 거부하고 해당 family·세션을 폐기한다: (1) refresh, (2) code 교환, (3) AS 세션 사용. MCP 리소스 서버는 MUST 요청마다 읽는 같은 `account_status` 행에서 access 레코드의 서버 기록 `issuedAt`(§4.7, 서버 시계) `≤ mcpRevokedAfter` 이면 access 토큰을 거부한다(R2-2). Opaque 전환으로 토큰의 `iat` 대신 서버가 쓴 `issuedAt` 을 비교한다. 해제 후에도 차단 전에 만들어진 grant 와 AS 세션은 되살아나지 않는다. OAuth Lambda 의 세 경로와 MCP 리소스 서버는 같은 행의 `devAiAccess` 가 `"GRANTED"` 가 아니면 거부한다(§3.10 판정식). 사용자는 해제 후 다시 로그인한다.
- **`mcpRevokedAfter` 저장·조회(R2-1).** `mcpRevokedAfter` 는 MUST TTL 이 없는 `account_status` 행의 속성으로 둔다. 별도 TTL 마커 항목에 두면 MUST NOT 안 된다(7일 뒤 삭제되면 90일짜리 grant 가 부활한다). 읽는 쪽은 MUST ConsistentRead 로 `account_status` 와 같은 읽기로 조회한다. 조회가 실패하면 MUST 503 fail-closed 다. 행이 없는 경우(= 거부, §3.3)와 조회 실패(= 503)는 MUST 구분한다. 값 없음(한 번도 차단된 적 없는 행)은 거부 사유가 아니다.
- DynamoDB 에 `ACTIVE`(계정 상태)를 쓰는 경로는 네 가지뿐이며 MUST 모두 조건부 쓰기다: (1) 위 해제 2단계, (2) §3.6 재조정의 행 생성, (3) 가입 시 `account_status` 행 생성(`attribute_not_exists` 조건부 쓰기만 허용한다. R2-4), (4) INACTIVE→ACTIVE 가입 완료 갱신(§3.3). `GRANTED`(Dev AI 자격)를 쓰는 경로는 부여 2단계 하나뿐이다(§3.10 자동 GRANTED 경로 목록). 해제와 재조정은 `GRANTED` 를 쓰지 않는다. 조건 없는 쓰기로 `ACTIVE` 또는 `GRANTED` 를 기록하면 MUST NOT 안 된다.
> **[개정 RPL-557 · DEC-176 · 2026-12-18 Owner 결정 · 발효 전] §3.5 ACTIVE 쓰기 경로 (5) 추가.** 위 목록에 다음 경로를 더한다: (5) Google 권위 이메일 가입 생성(부록 L.4a). `attribute_not_exists(accountId)` 조건부 `PutItem` 으로 `accountStatus = ACTIVE`, `version = 1` 을 만들며, `devAiAccess` 는 쓰지 않는다. 근거: Owner 2026-12-18 결정 '회원가입 및 ACTIVE 상태와 Beta 이용 권한은 분리한다'. 기존 (1)~(4) 문장은 바꾸지 않았다. 발효 시 위 '네 가지뿐'은 '다섯 가지뿐'으로 읽는다.
>
> **[개정 RPL-446 · DEC-182 · 2026-12-22 Owner 결정 · 발효는 main 병합 때(DEC-179)] §3.5 `GRANTED` 쓰기 경로.** `GRANTED` 를 쓰는 경로는 세 가지뿐이며 모두 조건부 쓰기다(MUST): (가) 운영자 부여·재부여(§3.10), (나) 위 (4) 중 Dev AI 가입의 최초 이메일 인증 전이, (다) 위 (5) Google 신규 가입 생성. (나)와 (다)의 조건은 §3.10 "Open Beta 기본 이용 자격" 블록이 정본이며, 위 (5)의 '`devAiAccess` 는 쓰지 않는다'를 대체한다. 해제와 재조정은 여전히 `GRANTED` 를 쓰지 않는다.
- 차단 1단계(DynamoDB)가 실패하면 MUST 전이 전체를 실패시키고 Aurora 를 커밋하지 않는다.
- 차단 2단계(Aurora 커밋)가 실패하면 DynamoDB 는 차단 상태로 남는다. 자동으로 되돌리지 않는다. 경보는 §3.6 이 올리고, 복구는 명시적 해제 전이로만 한다. 운영 복구 절차: 사본 `version` 이 Aurora 보다 앞서 있으면(차단 2단계 실패) 운영자가 해제 전이를 실행하거나 차단 전이를 재실행해 Aurora 를 커밋해 두 값을 맞춘다. 사본을 직접 고치지 않는다(§3.4).
- 해제 2단계가 조건 불일치로 실패하면 쓰지 않고 재조정(§3.6)에 맡긴다. 그 외 실패는 재시도한다.
- **해제 실패 복구(MUST, 2026-12-10 Owner, T50).** 사본이 `SUSPENDED` 로 남아도 자동으로 허용 상태를 복구하지 않는다. 재조정은 경보만 낸다. 복구는 운영자가 같은 해제 API 를 재실행하는 명시적 수동 절차로만 하며, 기존 전이 경로를 재사용한다. 재실행 조건: Aurora `ACTIVE` 이고 사본 `SUSPENDED` 이며 사본 `version` ≤ Aurora `version` 일 때만, I2 조건(`version = :readV`, `accountStatus = SUSPENDED`)부로 사본을 `ACTIVE` 로 쓴다. 이때 사본 `version` 은 Aurora `version` 과 같은 값으로 쓴다(I1 의 `newV` 를 쓰지 않는다. 그러면 사본이 Aurora 보다 앞서 I5 경보가 생긴다). `devAiAccess` 와 두 마커는 바꾸지 않는다. 그 밖의 조합은 쓰지 않고 경보만 낸다.
- 차단 시 Identity 는 해당 계정의 제품 refresh 세션을 MUST 삭제한다(현재 platform-core 는 비활성 계정의 세션을 삭제하지 않는다 — §15).

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §3.5 직렬화·쓰기 순서.**
> - 직렬화는 `account_status` 항목의 `version` 조건부 쓰기(낙관적)다. Aurora 행 잠금, "2-저장소 쓰기 순서", "Aurora 커밋 실패" 관련 문구는 효력을 잃는다(쓰기 대상이 한 항목이므로 한쪽만 반영되는 중간 상태가 없다).
> - 차단: 단일 `UpdateItem` 으로 `accountStatus`, `version = :readV + 1`, `revokedAfter`·`mcpRevokedAfter = max(기존, 현재 시각 + O-2)` 를 쓴다. 조건식은 §17.2.a(`version` + 읽은 마커 값)를 그대로 쓴다. 조건 실패는 재조회·재계산 후 재시도하며 '조건 실패 = 성공'을 적용하지 않는다.
> - 해제: 단일 `UpdateItem`, 조건 `version = :readV AND accountStatus = SUSPENDED`. `devAiAccess` 와 두 마커는 바꾸지 않는다. 해제 실패 복구(T50)는 같은 해제 API 재실행이며, 2단계가 없으므로 '사본 `version` ≤ Aurora `version`' 조건은 없어진다.
> - 동시 쓰기 충돌(`ConditionalCheckFailed`·`TransactionConflict`)의 재시도 상한은 O472-M01 규칙(재조회 3회, 40ms 간격, 초과 시 503. 출처: 설계 §4.4·S11 `TransactionConflict` 규칙)을 따른다. 상한 안에서 재조회 뒤 같은 조건으로 재시도해 성공하면 그 결과를 반영한다.
>   - 상한을 넘으면 **그 요청은 실패**다. 차단은 503 으로, 회수는 실패로 반환하고 경보와 미완료 회수 기록(§3.10 회수 실패 처리)을 남긴다. 성공으로 반환하면 MUST NOT 안 된다(거짓 성공 금지).
>   - **회수 의도는 포기하지 않는다.** 상한 초과는 그 요청의 자동 재시도 종료일 뿐이다. 회수는 미완료 기록이 있는 계정에 대해 회수 API 재실행(운영자)으로 반드시 수렴한다(설계 §4.4 "회수는 포기하지 않음"과 같은 뜻). 재실행 전까지 `devAiAccess` 는 `GRANTED` 로 남으므로 MCP 접근 차단은 지연된다. 이 지연을 줄이려면 `mcpRevokedAfter` 상승을 `devAiAccess` 갱신과 분리해 먼저 쓰는 안이 있으나, 이 블록은 채택하지 않았다(Owner 결정 필요, 보고서 참조).
> - 차단 시 제품 refresh 세션 삭제(MUST)는 "해당 계정의 refresh family 전부에 `revokedAt` 기록"으로 바꾼다. 부록 N 의 탈퇴는 예외로, 상태 조건과 마커로 모든 refresh 를 거부하고 로그인 묶음은 W5-1 에서 지운다. 차단 효력은 단일 `UpdateItem` 커밋 시점에 생긴다. 토큰 갱신 트랜잭션이 `account_status` 의 `ACTIVE`·`revokedAfter` 를 ConditionCheck 로 확인하므로 family 폐기가 늦어도 갱신은 거부된다.
> - `ACTIVE` 를 쓰는 경로 목록에서 "(2) §3.6 재조정의 행 생성"은 여는 방향이므로 Cutover 기간에도 경보만 낸다(§3.6 개정). (3) 가입 행 생성은 `INACTIVE` 로만 만든다.
> - 유지되는 안전 계약: 차단 시 두 마커 함께 상승, 마커 단조, `mcpRevokedAfter` TTL 없음·ConsistentRead, 조건 없는 `ACTIVE`·`GRANTED` 쓰기 금지, MCP 폐기 효력(세 경로 + access `issuedAt` 비교).

### 3.6 주기적 재조정

- 재조정 작업이 MUST 존재한다. Aurora 와 DynamoDB 를 대조해 아래를 처리한다.

| 불일치 | 처리 |
|---|---|
| Aurora 차단 / DynamoDB `ACTIVE` 또는 행 없음 | DynamoDB 에 차단 값과 두 마커(`revokedAfter`, `mcpRevokedAfter`)를 §17.2.a 의 계정 행 절차로 MUST 기록한다(막는 쪽으로 수렴). 행이 있으면 조건부 `UpdateItem` 을 쓴다. 행이 없으면 `attribute_not_exists` 조건부 `PutItem` 으로 차단 값과 두 마커를 함께 만든다. `PutItem` 조건이 실패하면(그 사이 다른 쪽이 행을 만든 경우) 행을 다시 읽고 `UpdateItem` 경로로 재시도한다. 이 순서로 기존 행을 덮어쓰지 않으며 차단 시각(두 마커)을 잃지 않는다 |
| Aurora `ACTIVE` / DynamoDB 차단 | MUST NOT 자동 해제한다. 경보를 올린다. 해제는 §3.5 해제 전이로만 한다 |
| Aurora 에 계정 있음 / DynamoDB 행 없음 | 행 없음 = 거부이므로 MUST 상태에 맞는 행을 만든다. Aurora 에 원천이 없는 Dev AI 계정은, 상태 행이 없으면 가입 외의 경로가 행을 만들지 않는다(MUST NOT). Aurora 에 원천이 있는 계정은 부록 N 으로 지우지 않는다. 원천이 `INACTIVE` 면 행을 만들지 않는다(§3.3, O-6). 쓰기는 MUST `attribute_not_exists` 조건으로만 한다(다른 경로가 먼저 쓴 행을 덮어쓰지 않는다). 원천이 `ACTIVE` 라면 의도된 백필이다(RPL-447) |
| Aurora `INACTIVE` / DynamoDB 행 있음 | (O-6 (c), 막는 방향) MUST NOT 삭제한다(DeleteItem 권한 없음). 삭제는 부록 N 의 절차만 한다. I2 조건부 `UpdateItem` 으로 `accountStatus` 를 `INACTIVE` 로 쓰고 `version` 은 I1 의 `newV` 로 쓴다. 두 마커는 `max(기존, 현재 시각 + O-2)` 로 올리고 `devAiAccess` 는 `REVOKED` 로 쓴다. 판정은 `accountStatus` 가 정확히 `ACTIVE` 가 아니면 모두 거부한다 |
| Dev AI 자격 불일치(§3.10 조건 b) | 막는 방향: Aurora 가 `REVOKED` 또는 없음이고 사본이 `GRANTED` 이면 `version` 과 무관하게 회수 1단계를 한다(I2 조건부 `UpdateItem`, `mcpRevokedAfter` 상향 후 Aurora 를 `REVOKED` 로 맞춘다). 여는 방향: Aurora `GRANTED` 이고 사본이 `GRANTED` 가 아니면 `GRANTED` 를 쓰지 않고 경보만 낸다(M1). 같은 계정에 미해결 회수 경보나 미완료 회수 요청이 있으면 부여가 아니라 회수 API 를 다시 실행해 종결한다. 회수 요청을 부여 재실행으로 뒤집지 않는다(DEC-127). 그 밖이면 부여 API 재실행으로 닫는다. 행 없음 + Aurora `GRANTED`·`ACTIVE` 이면 `attribute_not_exists` 조건부 `PutItem` 으로 `accountStatus`·`version` 만 만들고 `devAiAccess` 는 쓰지 않으며 경보를 낸다. 행 생성 조건 실패는 행을 다시 읽어 이 규칙을 재판정하고 덮어쓰지 않는다. `revokedAfter` 는 건드리지 않는다 |

- 재조정은 `mcpRevokedAfter` 를 낮추거나 지우지 않는다(`account_status` 행의 속성이므로 TTL 대상이 아니다).
- 재조정은 Aurora 값을 읽은 뒤 쓰므로 MUST §3.5 의 직렬화(행 잠금 또는 버전 조건) 아래에서 실행한다. 조건 없는 `ACTIVE` 쓰기는 MUST NOT 안 된다.
- 재조정 주기는 **O-4 결정(2026-12-10 Owner)**으로 정했다(아래 블록). 구현 전에는 P1 을 켜지 않는다.
- 재조정이 반영 지연의 상한이 되려면 재조정 실패도 경보 대상이다.

> **결정(O-4, 2026-12-10 Owner, RPL-449).** 재조정은 Core 프로세스 안에서 돌린다.
> - 실행 시점(MUST): 기동·Wake 직후 1회(Aurora 연결 성공까지 재시도) + 실행 중 15분 주기(직전 종료 기준). 겹쳐도 계정 잠금·조건부 쓰기로 안전하다.
> - 대상 순회: Aurora `id` 순 keyset 으로 순회하고 DynamoDB `Scan`·`Query` 는 쓰지 않는다(현재 Core IAM 과 일치, M-11). `INACTIVE` 원천은 사본 행이 없으면 건너뛰고, 사본 행이 있으면 위 표의 (c) 막는 방향으로 처리한다. 사본 읽기는 초당 20건 이하.
> - SHOULD: 핸드오프 생성 시 행이 없으면 그 계정만 즉시 재조정한다.
> - 실패는 로그 메트릭으로 경보한다.
> - MUST: PITR 복원 절차(M-13). DynamoDB `account-status` 테이블을 복원한 경우에만 쓴다. (1) 복원 완료 시각 T 를 기록한다. (2) 복원된 테이블의 **기존 행에만**, `attribute_exists(accountId)` 조건부로 `mcpRevokedAfter` 와 `revokedAfter` 를 `max(기존, T + O-2)` 로 올린다. 행을 새로 만들지 않고 Aurora 는 쓰지 않는다. (2)가 끝나기 전에는 MCP 트래픽 전환을 하지 않거나 MCP·Snapshot 읽기 트래픽을 차단한다. 이 상향은 MCP·Snapshot 토큰을 무효화하므로 재로그인이 필요하다. (3) 그다음 재조정을 1회 돌린다. 재조정만 돌리면 값이 같고 마커만 옛 값인 자격이 남는다.
> - 상시 인프라는 추가하지 않는다. Lambda 는 VPC 밖이라 Aurora 에 닿지 못하므로 외부 구동은 불가다.
> - Core 가 중간에 꺼져도 안전한 근거: 차단·회수는 DynamoDB 를 Aurora 보다 먼저 쓰므로, 중단되면 사본이 막는 쪽으로 남는다. 예외는 PITR 복원과 운영자 직접 수정이다. 이 두 경우에는 위 PITR 절차(마커 상승 후 재조정)가 안전망이다.
> - 이 절의 값 결정은 **결정 게이트**를 푼다.

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §3.6 재조정 — Cutover 기간 한정.**
> - 정본이 하나가 되면 대조할 원천이 없으므로 상시 재조정(기동·Wake 직후 1회 + 15분 주기, O-4·DEC-123)은 Cutover 완료 시점에 효력을 잃는다.
> - Cutover 기간(Aurora 데이터를 일회성 Converter 로 옮기고, Aurora 경로가 아직 쓰기를 받는 동안)에만 위 표의 **막는 방향** 처리를 쓴다. 여는 방향(`ACTIVE`·`GRANTED` 생성·복구)은 Cutover 기간에도 경보만 낸다. Cutover 의 시작·종료와 실행은 별도 Owner 승인이다.
> - PITR 복원 절차(M-13)는 Cutover 뒤에도 유지하며 DynamoDB 기준으로 고친다: (1) 복원 완료 시각 T 기록, (2) 복원된 `account_status` 기존 행에만 `attribute_exists(accountId)` 조건으로 두 마커를 `max(기존, T + O-2)` 로 올린다, (3) 복원 시점 이후에 일어난 차단·회수·탈퇴와 삭제를 **테이블 밖 기록**에서 재적용한다(삭제는 N.5 의 순서), (4) (2)·(3) 완료 전에는 Identity 로그인·Bridge·MCP·Snapshot 트래픽을 열지 않는다. (3) 의 기록 원천이 없으면 복원 시점 이후 변경된 계정을 가릴 수 없으므로 전체 계정의 `devAiAccess` 검토 전까지 MCP 를 열지 않는다.
> - 유지되는 안전 계약: 재조정·복원은 마커를 낮추지 않고, 자동으로 `ACTIVE`·`GRANTED` 를 만들지 않으며, 복원 뒤 차단·회수된 계정을 되살리지 않는다.

### 3.7 경로별 반영 지연

| 경로 | 차단이 반영되는 시점 | 근거 |
|---|---|---|
| 제품 access 토큰(Gateway) | access 토큰 만료까지(현재 수명 값 UNKNOWN, §12). Gateway 는 요청마다 상태를 보지 않는다 | `identity-token-contract.md` §11 이 인정한 지연. 이 계약은 바꾸지 않는다 |
| 제품 refresh(`/api/v1/auth/refresh`) | refresh 시점에 Core 가 ACTIVE 확인(현재 코드). 단 carelog 의 비밀번호 로그인·refresh 의 상태 확인은 확인되지 않았다(§15) | 기존 코드 사실 |
| MCP access 토큰 | 다음 요청(요청마다 `account_status` 조회: `accountStatus`·`devAiAccess`·`mcpRevokedAfter` 판정, §3.10) | DEC-104 [잠정]. 30분 access 가 상태를 반영하지 못한다는 MINOR 지적의 해소 |
| MCP refresh | 다음 refresh 요청. 차단 상태이면 MUST 거부하고 grant 를 폐기한다. 자격 회수(`devAiAccess` ≠ `GRANTED`)도 MUST 거부한다(§3.10). 차단 이전에 만들어진 family 는 해제 후에도 `mcpRevokedAfter` 로 거부된다 | DEC-103 [잠정], R1 검수 F2 |
| MCP `/authorize`·code 교환·AS 세션 | 각 요청에서 `account_status`·`devAiAccess` 를 MUST 확인하고, AS 세션·code 의 생성 시각이 `mcpRevokedAfter` 이하이면 거부·폐기한다(§10.2) | R1 검수 F2 |
| Identity Bridge | 핸드오프 기록 시 Identity 가 ACTIVE·GRANTED 를 확인하고, 소비 시 OAuth Lambda 가 다시 확인한다 | §10 |
| Snapshot 토큰 | 다음 조회(요청마다 폐기 마커 조회). 차단 전이가 §8 마커를 함께 기록하므로 차단 이전에 발급된 토큰은 즉시 무효다 | §8 |
| Dev AI 자격 회수 | 회수 1단계(DynamoDB) 반영 뒤 다음 MCP 요청부터 거부. 회수 2단계(Aurora) 실패는 성공으로 반환하지 않고 경보를 남긴다(§3.10 회수 실패 처리) | §3.10 |

### 3.8 장애 시 동작

- DynamoDB 읽기 실패, 타임아웃, 스로틀은 MUST fail-closed 다. MCP 요청은 MUST 503 으로 실패하고 데이터를 제공하지 않는다(DEC-104 [잠정]).
- 마지막으로 성공한 조회 결과를 MUST NOT 캐시해 재사용한다.
- 전이 도중 DynamoDB 가 실패하면 §3.5 에 따라 전이를 실패시킨다.

### 3.9 P1 최소안 (DEC-103 [잠정])

- P1 은 상태 모델을 최소로 둔다: 행이 없으면 거부, 정지는 수동 차단 절차로만 한다.
- 수동 차단 절차란 운영자가 §3.4 의 Identity 메서드를 호출하는 것이다. 자동 정지 규칙, 사용자 셀프 정지, 이벤트 기반 동기화는 P1 에 넣지 않는다.
- `WITHDRAWN` 으로의 전이와 정지·탈퇴·권한 변경 시의 제품 토큰 폐기 경로는 P4 폐기 경로 작업(RPL-427 과 묶음)에서 다룬다. 그때까지 `WITHDRAWN` 전이 경로는 열지 않는다. 예외로 Dev AI 계정의 검수된 N.2 절차에서만 전이를 연다.
- 부록 N 을 적용하는 Dev AI 계정을 뺀 탈퇴는 §3.3 대로 P4 전까지 `SUSPENDED` 전이로 수행한다(MUST).
- 전이 메서드 구현은 RPL-447 이다.

**근거:** DEC-103 [잠정], DEC-104 [잠정]. 지적 MAJOR(이벤트 동기화 유실 시 정지 계정이 최대 90일 갱신), MAJOR(정지·탈퇴 전이 없음), MINOR(MCP access 30분 상태 미반영). 기존 코드 항목(platform-core 비활성 세션 미삭제, carelog 로그인·refresh 상태 미확인).

### 3.10 Dev AI 이용 자격 (**결정됨 2026-12-10, O-18**)

> 이 절은 2026-12-10 Owner 결정(O-18)으로 **결정됨**이다. 구현은 구현 PR 에서 한다. 이 계약 PR 은 코드에 자격 필드·API 를 추가하지 않는다. Identity Bridge(§10)는 구현·U-10 Gate·별도 Owner 활성화 승인 전까지 켜지 않는다(§10.2 활성화 조건).

> **[개정 RPL-446 · DEC-182 · 2026-12-22 Owner 결정 · 발효는 main 병합 때(DEC-179)] Open Beta 기본 이용 자격 (이 절의 현재 규칙).** Dev AI 는 Open Beta 다. 일반 사용자는 회원가입 → 이메일 인증 → 로그인 → MCP 이용을 운영자 승인 없이 할 수 있어야 한다. 이 절에서 이 블록과 충돌하는 문장(DEC-176 대체 메모와 Private Beta 전제 포함)은 이력으로 읽는다. 발효 시점의 DEV 시험 예외는 DEC-182 의 "Owner 병합 때 확인할 항목"이며, 확인 전에는 main 병합부터다.
> - **적용 단계(MUST).** 단계는 이미 있는 Dev AI 가입 전용 스위치(`PLATFORM_IDENTITY_DEVAIAUTH_SIGNUPENABLED`, RPL-450)로 나눈다. 새 허용 목록이나 기본 부여 전용 스위치는 두지 않는다.
>   - **일반 공개(④b) 전.** 신규 가입 스위치를 꺼 두고 DEV 시험을 하는 동안만 켠다. 값이 없으면 켜짐이 기본이므로 `false` 를 명시하고 실제 적용을 확인한다. 시험 직후 다시 끈다. 다만 공개 조건을 충족하고 Owner 가 상시 개방을 승인해 켠 때부터는 일반 공개(④b)이며, 시험이 끝났다는 이유로 끄지 않는다. 임시로 켰다 끄는 시험은 필수 절차가 아니다.
>   - **시험 뒤 대조.** 스위치를 꺼도 이미 보낸 인증 코드는 수명 안에서 확인할 수 있고, 그때도 `GRANTED` 가 된다. 그래서 끈 뒤 코드 수명이 지난 다음 `GRANTED` 계정 목록을 시험 계정과 대조하고, 모르는 계정은 회수한다. ④a 활성화 직전과 L-3 직전의 목록 대조(DEC-133)도 그대로 한다.
>   - **남은 위험.** 시험 창 동안 외부 가입이 섞일 수 있다. 섞인 계정은 회수 전까지 이용할 수 있다. 대조와 회수는 사후 조치이며 이를 미리 막지 못한다.
>   - **일반 공개(④b) 뒤.** 인증을 마친 모든 Dev AI 일반 가입자에게 적용한다. 개별 사용자 승인은 없다. 공개 조건(L-3, RPL-450, RPL-619, Owner 의 공개 승인)은 그대로다.
> - **이메일 가입(MUST).** Dev AI 가입의 이메일 인증 확인(`INACTIVE → ACTIVE`)과 같은 `TransactWriteItems` 에서 `devAiAccess = GRANTED` 를 쓴다. 조건은 `version = :readV AND accountStatus = INACTIVE AND attribute_not_exists(devAiAccess)` 와 `REVOKE_PENDING#<accountId>` 의 `ConditionCheck`(`attribute_not_exists(pk) OR attribute_exists(resolvedAt)`)다. `version` 은 전이 1회분만 올린다(`version + 1`).
> - **주지 않는 경우(MUST).** `devAiAccess` 값이 이미 있으면(`REVOKED` 포함) 덮어쓰지 않는다. 미완료 `REVOKE_PENDING#` 이 있으면 주지 않는다. 두 경우 모두 이메일 인증과 `ACTIVE` 전이는 할 수 있으나(작성자 제안) `devAiAccess` 는 쓰지 않는다.
> - **경합(MUST).** 먼저 두 항목을 ConsistentRead 로 읽어 부여 여부를 정하고 위 조건을 건다. 그 사이 회수나 상태 변경이 끼어들면 트랜잭션 전체가 취소되고 인증 항목도 소비되지 않는다. 이때 같은 요청에서 최신 값을 다시 읽어 1회만 재판정한다. 조건을 빼고 다시 쓰지 않는다(MUST NOT). 재판정도 겹쳐서 실패하면 코드 오류(400)와 구분해 일시 오류(503 `temporarily_unavailable`, 코드 값은 작성자 제안)로 답한다.
> - **Google 가입(MUST).** 검증된 신규 계정을 만드는 트랜잭션(부록 L.4a)에서 `GRANTED` 를 쓴다. 새 행이라 비교할 이전 값이 없으므로 조건은 `attribute_not_exists(accountId)` 와 위 `REVOKE_PENDING#<accountId>` `ConditionCheck` 두 가지만 쓴다. 기존 계정의 Google 로그인은 자격을 쓰지 않는다.
> - **로그인 때 복구 없음(MUST NOT).** `GRANT_PENDING#` 표식과 로그인·refresh 때 자동 복구는 되살리지 않는다.
> - **조건 f 의 좁은 예외.** 계정 차단·정지·해제는 `devAiAccess` 를 바꾸지 않는다는 조건 f 는 그대로다. 예외는 위 최초 인증 전이(와 Google 신규 생성) 하나뿐이다. 정지 해제(`SUSPENDED → ACTIVE`)는 자격을 주지 않는다.
> - **대상 제한(MUST).** Dev AI 가입 확인 경로(위 이메일 인증 확인과 Google 신규 가입)에서만 부여한다. 다른 제품 계정을 이 경로나 테이블로 옮기려면 출처를 구분하는 기준을 먼저 정한다. Carelog·Finance 가입은 대상이 아니다. `shared_signup` 완료(§3.11)에도 적용하지 않는다(작성자 해석). 제품 경로는 여전히 `devAiAccess` 를 읽거나 쓰지 않는다.
> - **운영자 부여(RPL-537).** 정상 가입의 필수 단계가 아니다. 예외 복구와 재부여에만 쓴다. 조건과 미완료 회수 때의 거부는 그대로다.
> - **바뀌지 않는 것.** `ACTIVE` AND `GRANTED` 판정, 정지, 회수와 회수 우선, 동의, OAuth 검증. 연결 해제 시험 계정 제한(§10.2.a, DEC-181)은 이용 자격과 별개다. 공개 전 RPL-450 속도 제한과 RPL-619 조건도 그대로 필요하다.
> - **알려진 한계.** 이 규칙 전에 인증을 마쳐 `ACTIVE` 이지만 `devAiAccess` 가 없는 계정은 자동으로 열리지 않는다. 운영자 부여가 필요하다.

**전제 정정(D-6).** 현재 platform-services 에는 계정 단위 제품 이용 권한의 정본이 없다. `product_clients` 는 클라이언트 등록부다. Finance 가입은 `external_identities` 행(`provider='finance-reference'`)으로 표현된다. 따라서 이 절은 `platform_accounts` 에 **최초의 계정 단위 제품 자격 컬럼**을 추가하는 안이다. ADR-0024(in_review)는 '제품 Membership 은 Product 소유'라고 한다. 이 절은 Dev AI 가 별도 Product 백엔드가 없고 Identity 가 인가 주체라는 점에서 이 규칙의 **예외**로 본다. 이 예외 판단은 Owner 결정(2026-12-10)으로 확정했다. Shared Identity 가 관리하는 Dev AI 자격만 ADR-0024 의 제한적 예외로 명시하고, 일반 제품 Membership 은 Core 로 옮기지 않는다. ADR-0024 본문은 이 PR 범위 밖이라 고치지 않는다. 두 번째 제품 자격이 필요해지면 계정×제품 자격 테이블로 전환하며, 전환은 계약 개정으로만 한다.

**해결할 문제.** Private Beta 는 외부 개발자 3~5명에게만 Dev AI MCP 연결을 연다. 그런데 Shared Identity 계정은 Carelog·Finance 가입으로도 생긴다. 지금 계약에는 "제품 계정이 있다"와 "Dev AI 를 써도 된다"를 구분하는 값이 없다. 따라서 `ACTIVE` 계정이면 누구나 Bridge(§10)를 통과해 MCP grant 를 받을 수 있다. RPL-464 는 "베타 승인 상태만으로 MCP 인가가 열리지 않는다"고 하고 Dev AI 사용 권한을 "계정 상태와 제품 권한"에 맡겼지만, 그 권한의 저장 위치·확인 주체는 정하지 않았다.

**결정 (O-18, 2026-12-10): 계정 행 정본 + `account_status` 사본, Lambda 가 매 요청 판정.** 자격을 계정 상태와 같은 방식으로 다룬다. 정본은 Aurora 계정 행이고, 판정은 OAuth·MCP Lambda 가 이미 매 요청 ConsistentRead 로 읽는 `account_status` 행의 사본으로 한다. 회수는 계정 차단과 같은 순서·같은 조건식으로 쓴다. 따라서 새 경쟁 증명이 필요 없다(§3.5·§14 F3 와 같은 근거).

| 항목 | 규칙 |
|---|---|
| 정본 | Aurora `platform_accounts` 행의 Dev AI 자격 컬럼(값: `GRANTED` / `REVOKED`, 없음). 계정 행의 `version` 을 계정 상태와 **공유**한다(자격 전이도 계정 단위 전이로 `version` 을 올린다). 컬럼 추가는 구현 PR 의 마이그레이션 1개로 한다. 실제 마이그레이션은 구현 PR 에서 한다. 자격 전용 `version` 은 지금 분리하지 않는다(아래 결정) |
| 사본 | `account_status` 행(§17.2.a)의 `devAiAccess`(S). 허용은 값이 정확히 `"GRANTED"` 일 때만이다. 속성 없음·`REVOKED`·알 수 없는 값·빈 값은 MUST 거부한다 |
| 쓰는 주체 | Core 의 Identity 메서드 한 곳(§3.4). 기존 Core 권한(조건부 `PutItem`·`UpdateItem`, §17.3)으로 충분하다. IAM 변경 없음. **근거**: DEV Terraform 소스 기준(platform-infra `environments/dev/platform/lambda-dynamodb-iam.tf`). OAuth·MCP Lambda 의 `account-status` `GetItem` 에는 속성 제한이 없고, Snapshot 읽기 Lambda 는 `accountId`·`revokedAfter` 로 제한된다. **한계**: 배포 상태와 PROD 는 UNKNOWN 이다. Snapshot 속성 제한 시험은 신규 구현이 아니라 기존 Terraform 테스트(`contract.tftest.hcl`) 확인으로 고친다 |
| 부여 순서 (조건 a) | 잠금 아래에서 Aurora `version` 과 사본 `version`(없으면 "없음")을 함께 읽는다. 전제(Aurora `status = ACTIVE` 이고 사본 `accountStatus = ACTIVE`)가 어긋나면 Aurora 를 쓰지 않고 거부한다. 전제가 맞으면 I1 로 `newV` 를 계산하고 1) Aurora 를 `GRANTED`, `version = newV` 로 커밋한 뒤 잠금을 푼다 2) 잠금 밖에서 사본을 `devAiAccess = GRANTED`, `version = newV` 로 쓰되 I2 조건(`version = :readV`, `accountStatus = ACTIVE`)을 건다. 2) 조건 실패는 쓰지 않는다. 재조정(§3.6)이 경보를 올리고, 운영자가 부여 재실행으로 닫는다(단, 같은 계정에 미해결 회수 경보나 미완료 회수 요청이 있으면 회수 API 를 재실행한다, m-C). 재시도하지 않고 경보만 낸다(I0) |
| 회수 순서 (조건 a) | 잠금 아래에서 Aurora·사본 `version` 을 읽고 I4 를 먼저 본다. 재실행 분기(I4)이면 사본은 쓰지 않고 Aurora 만 `REVOKED`, `version` = 사본 version 으로 커밋한다. 그 밖이면 I1 로 `newV` 를 계산하고 1) DynamoDB: `devAiAccess = REVOKED`, `version = newV`, `mcpRevokedAfter = max(기존, 현재 시각 + O-2)` 를 I2 조건으로 쓴다 2) Aurora 를 `REVOKED`, `version = newV` 로 커밋한다. 1)이 실패하면 전체를 실패시키고 Aurora 를 쓰지 않는다. 1) 조건 실패는 재조회 후 재시도하며 '조건 실패 = 성공'(§8.1)은 적용하지 않는다. `accountStatus`·`revokedAfter` 는 바꾸지 않는다. 목표 상태가 이미 양쪽 모두 같으면 no-op 성공이다(I3) |
| 회수 시 행 없음 | 행이 없으면 DynamoDB 에 쓰지 않고 Aurora 회수만 커밋한다. 차단 값 `PutItem`(§17.2.a 행 없음 경로)을 MUST NOT 따른다. 행이 없으면 모든 판정이 거부이고, 이후 가입·재조정이 행을 만들 때도 `devAiAccess` 를 쓰지 않으므로(M1, 아래 재조정) 회수된 계정에 자격이 생기지 않는다 |
| 재조정 (조건 b) | I5 로 처리한다(devAiAccess 에만 적용, 방향별). (1) 막는 방향: Aurora 가 `REVOKED` 또는 없음이고 사본이 `GRANTED` 이면 `version` 과 관계없이 회수 1단계를 한다. `newV = max(A, C) + 1`, I2 조건부 쓰기, `mcpRevokedAfter = max(기존, 현재 시각 + O-2)`. 그다음 Aurora 를 `REVOKED`·`newV` 로 커밋해 version 을 맞춘다(Aurora version 도 증가). (2) 여는 방향(M1, `GRANTED` 를 쓰지 않는다): Aurora 가 `GRANTED` 이고 사본이 `GRANTED` 가 아니면 사본을 건드리지 않고 경보만 낸다. 사본 `GRANTED` 복구는 부여 API 재실행(부여 2단계, I0·I2)으로만 한다. 같은 계정에 미해결 회수 경보나 미완료 회수 요청이 있으면 부여가 아니라 회수 API 를 다시 실행해 종결한다. 회수 요청을 부여 재실행으로 뒤집지 않는다(DEC-127). 행이 없고 Aurora 가 `GRANTED`·`ACTIVE` 이면 `attribute_not_exists` 조건부 `PutItem` 으로 `accountStatus`·`version` 만 만들고 `devAiAccess` 는 쓰지 않으며 경보를 낸다(행 없음 = 거부 유지). 행 없음 + Aurora `REVOKED` 는 조건 g 를 따른다. (2) 는 `accountStatus`·`revokedAfter`·`mcpRevokedAfter`·`devAiAccess` 를 바꾸지 않는다. accountStatus 재조정(§3.6)은 바뀌지 않는다. 막는 방향은 version 과 무관하게 회수하고 `mcpRevokedAfter` 만 `max(기존, 현재 시각 + O-2)` 로 올린다. 계정 상태 재조정(§3.6)은 두 마커를 올리지만, 자격 재조정은 `revokedAfter` 를 건드리지 않는다(계정 전체 Snapshot 마커는 계정 상태 쪽 책임, §8.2)(m3). 행 생성 조건 실패는 행을 다시 읽어 재판정한다(m2).
| 전이 규칙 (조건 e) | 전이 규칙의 정본은 아래 불변식 I1~I6 이다. |
| 재부여 (조건 c) | `REVOKED → GRANTED` 는 `mcpRevokedAfter` 를 MUST NOT 낮춘다. 회수 이전의 grant·AS 세션·code 는 계속 거부되고, 사용자는 Bridge 를 다시 거친다 |
| 가입 시 행 생성 | §3.5 경로 (3) 은 `devAiAccess` 를 쓰지 않는다(없음 = 거부). 최초 이메일 인증 때의 부여는 위 Open Beta 기본 이용 자격 블록을 따른다(DEC-182) |
| 계정 전이와의 독립 (조건 f) | 계정 차단·해제는 `devAiAccess` 를 읽거나 쓰지 않는다. 자격 전이는 `accountStatus`·`revokedAfter` 를 쓰지 않고, 제품 refresh 세션을 삭제하지 않으며, Aurora `status` 를 바꾸지 않는다. Carelog·Finance·Gateway·제품 로그인 경로는 MUST NOT `devAiAccess` 를 읽는다. 계정 차단(정지)은 두 마커(`revokedAfter`, `mcpRevokedAfter`)를 함께 올린다. 그래서 정지가 풀려도 정지 전 MCP 토큰은 되살아나지 않는다(Lane C 조건 1). 이 점을 명시한다 |
| 행 재생성 마커 (조건 g, SHOULD) | 재조정이 행을 만들 때 Aurora 자격이 `REVOKED` 이면 `mcpRevokedAfter = 현재 시각 + O-2` 를 함께 쓰는 것을 SHOULD 로 한다. 행이 없던 기간에는 판정이 이미 거부이므로 필수는 아니고 방어용이다 |

**자격 전이 불변식 I1–I6 (전이 규칙의 정본. 부여·회수·재조정·차단·해제에 모두 적용).**

- **I0 직렬화(전제).** 자격 전이는 Aurora 계정 행 잠금(`SELECT ... FOR UPDATE`)이 필수다. §3.5 의 '또는 낙관적 잠금'은 자격 전이에 적용하지 않는다. 조건 실패 후 재시도 대상은 회수 1단계, 재조정의 막는 방향, 차단 1단계로 한정하고 재조회 후 재시도한다. 부여 2단계는 조건이 실패하면 쓰지 않고 경보만 낸다. 재조정은 `GRANTED` 를 쓰지 않는다(M1). '조건 실패 = 성공'(§8.1)은 자격 전이에 적용하지 않는다.
- **I1 버전 단조.** 모든 자격 전이(부여·회수)는 잠금 아래에서 Aurora `version` 과 사본 `version` 을 함께 읽고 `newV = max(Aurora v, 사본 v) + 1` 을 쓴다. Aurora 와 사본의 `version` 은 MUST NOT 감소한다.
- **I2 조건부 쓰기.** 모든 DynamoDB 쓰기는 잠금 아래에서 읽은 사본 `version`(`:readV`)에 대한 조건 `version = :readV` 를 붙인다(행이 없으면 `attribute_not_exists(accountId)`). 읽기·`version` 계산·DynamoDB 를 먼저 쓰는 단계는 잠금 아래에서 수행한다. 부여의 DynamoDB 단계는 Aurora 커밋 뒤(잠금 밖)에 실행되며, 그 사이 다른 전이나 재조정이 `version` 을 올렸으면 조건이 실패해 쓰지 않는다. 재조정이 경보를 올리고, 운영자가 부여 재실행으로 닫는다(단, 미해결 회수 경보가 있으면 회수 API 를 재실행한다, m-C). 이 조건이 직렬화를 맡는다. 이전의 `version < :new` 조건은 이것으로 교체했다.
- **I3 no-op.** 같은 값으로의 전이는 Aurora 와 사본이 모두 이미 목표 값일 때만 쓰지 않고 성공한다(`version` 불변). 한쪽만 목표 값이면 정상 전이를 수행한다. 그래서 운영자가 같은 전이를 재실행하면 나머지 한쪽이 맞춰진다(m3 복구 경로).
- **I4 회수 재실행.** 재실행 분기는 "사본 `REVOKED` 이고 사본 `version` > Aurora `version`"(회수 1단계 성공·2단계 실패)일 때만 탄다. 이때 사본은 다시 쓰지 않고 Aurora 만 `REVOKED`, `version` = 사본 version 으로 커밋한다(Aurora 증가). 그 밖의 조합은 정상 회수 1단계를 한다(`newV`, `mcpRevokedAfter` 상향). 버전 비교 없이 이 분기를 타면 재부여 뒤 Aurora 가 낮아진다(검수 MAJOR-2, 기각안 참조).
- **I5 재조정(devAiAccess, 방향별).** 위 재조정 행을 따른다. 막는 방향은 `version` 과 무관하게 회수한다. 이것이 없으면 Aurora PITR 복원 뒤 사본 `GRANTED` 가 남는다(검수 반례 2). 여는 방향은 `GRANTED` 를 쓰지 않으며(M1) `version` 과 무관하게 경보만 낸다. 정상 경로에서는 I1 때문에 DynamoDB 를 먼저 쓰는 전이(회수·차단)가 Aurora 커밋에 실패하면 사본 `version` > Aurora `version` 이 되며, 이 경우도 회수·차단 실패로 보고 경보만 한다. 해제는 `devAiAccess` 를 쓰지 않는다.
- **회수 실패 뒤 차단·해제 경로(알려진 한계 2, T43, 2026-12-10 처리).** 회수가 반쯤 끝난 상태(A `GRANTED` v6, C `REVOKED` v7)에서 차단 → 해제가 일어나면 I6 의 max+1 때문에 둘 다 v9 가 되고, I5 의 여는 방향이 C 를 `GRANTED` 로 쓰면 회수가 조용히 풀린다. M1 에 따라 여는 방향은 `GRANTED` 를 쓰지 않고 경보만 낸다. 이 경로는 아래 회수 실패 처리와 재실행 회수(T67)로 막는다. 해제·재조정은 회수 경보를 지우지 않는다.
- **회수 실패 처리(MUST, 2026-12-10 Owner).**
  - 회수 API 는 1단계 또는 2단계가 실패하면 성공을 반환하지 않는다. 호출자에게 실패를 명시하고, 운영 경보(로그 메트릭) 1건을 기록한다.
  - 미완료 회수 기록: 실패한 회수는 `accountId` 와 시각을 남긴다. 저장 위치는 Core 로그와 경보다. 새 테이블은 만들지 않는다.
  - 운영자는 같은 회수 API 를 다시 실행해 종결한다. I3·I4 에 따라 재실행은 안전하고 멱등이다.
  - 회수 경보가 해소되기 전에 해당 계정에 차단·해제가 실행되면, 해제는 경보를 다시 올린다. 감지 조건(M1, 단일 규칙): 해제 뒤 Aurora `devAiAccess` 가 `GRANTED` 이고 사본 `devAiAccess` 가 `GRANTED` 가 아니면 경보를 올린다. 해제는 `devAiAccess` 를 쓰지 않고 이전 사본 값을 유지한다. 미완료 회수 기록(로그)은 전이 안에서 조회하지 않는다. 경보가 떠 있을 때 종결은 같은 회수 API 재실행이다. 같은 계정에 미해결 회수 경보나 미완료 회수 요청이 있으면 부여가 아니라 회수 API 를 다시 실행해 종결한다. 회수 요청을 부여 재실행으로 뒤집지 않는다(DEC-127).
  - 시험 T67 이 이 규칙을 검증한다(독립 시험 표).
- **자격 전용 `version` 은 지금 분리하지 않음(DEC-127).** 분리하면 위 한계를 없앨 수 있으나 계정 `version` 공유를 깨므로, 분리는 계약 개정으로만 한다.
- **I6 계정 차단·해제(§3.5).** 차단·해제도 I1·I2 를 따른다(`newV = max + 1`, 조건 `version = :readV`). `devAiAccess` 는 건드리지 않는다.
- **해제 실패 복구(해결됨, 2026-12-10 Owner).** 해제 2단계가 실패해 사본이 `SUSPENDED` 로 남은 경우의 복구는 §3.5 '해제 실패 복구'(같은 해제 API 재실행)로 정했다. 교차 표 T50 을 본다.

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §3.10 정본과 I0~I6 재작성(단일 항목 조건부 쓰기).**
> - 정본: `account_status` 항목의 `devAiAccess`(Aurora 자격 컬럼은 만들지 않는다). 위 표의 "부여·회수 순서"의 2단계(Aurora 커밋)와 "회수 시 행 없음"의 Aurora 회수 커밋은 없어진다.
> - **I0'** 직렬화는 항목 `version` 조건부 쓰기다. 잠금을 쓰지 않는다.
> - **I1'** `version` 은 항목 자체의 단조 증가 값이다. 모든 전이는 `newV = :readV + 1` 이다(`max(Aurora, 사본)` 식은 없어진다).
> - **I2'** 모든 쓰기는 `version = :readV` 조건을 붙인다(행 생성은 `attribute_not_exists(accountId)`).
> - **I3'** 이미 목표 값이면 쓰지 않고 성공한다(`version` 불변).
> - **I4'** 회수: 단일 `UpdateItem` 으로 `devAiAccess = REVOKED`, `version + 1`, `mcpRevokedAfter = max(기존, 현재 시각 + O-2)` 를 쓴다. 조건 실패는 재조회 후 재시도하며 '조건 실패 = 성공'을 적용하지 않는다(회수는 포기하지 않는다. 재시도 상한 초과는 실패 반환 + 경보). `accountStatus`·`revokedAfter` 는 바꾸지 않는다. 2단계가 없으므로 "재실행 분기"는 없어진다. 행이 없으면 `PutItem` 하지 않는다(행 없음 = 거부, 차단 값 `PutItem` 금지 유지). 이때 성공으로 반환하지 않고 실패를 반환하며 경보를 올린다. identity 테이블에 회수 표식 `REVOKE_PENDING#<accountId>`(아래 미완료 회수 기록)를 남기고, 이 표식이 있으면 자동 부여를 거부한다(MINOR-1).
> - **미완료 회수 기록(MUST, MINOR-5).** 회수 실패 시 identity 테이블의 `REVOKE_PENDING#<accountId>` 항목(`createdAt`)을 남긴다. 조회는 ConsistentRead 다. 미완료 = 항목이 있고 `resolvedAt` 이 없음. 재부여·자동 부여는 미완료 항목이 있으면 거부한다. 회수 재실행이 성공하면 같은 항목에 `resolvedAt` 을 `UpdateItem` 으로 쓴다(Delete 없음, §17.3). 이 항목이 기존 "Core 로그·경보" 저장 위치를 대체한다.
>   - **항목 키(작성자 제안).** pk `REVOKE_PENDING#<accountId>`, sk `REVOKE`. 속성은 `createdAt`·`resolvedAt` 이다. 구현 PR 이 sk 이름을 확정한다.
>   - **ConditionCheck 식(MINOR-B).** 자격 자동 부여 트랜잭션의 이 항목 조건은 `attribute_not_exists(pk) OR attribute_exists(resolvedAt)` 다. 회수 실패 이력이 없거나 종결된 경우에만 통과하고, 미완료면 트랜잭션 전체가 취소된다.
>   - **재실패 처리(MINOR-B).** 회수가 다시 실패하면 표식을 다음으로 쓴다. 항목이 없으면 `attribute_not_exists(pk)` 조건의 `PutItem`(`createdAt` = 실패 시각)이다. 종결된 항목(`resolvedAt` 있음)이면 `UpdateItem` 으로 `REMOVE resolvedAt` 과 `createdAt` 갱신을 쓰며 조건은 `attribute_exists(resolvedAt)` 다. 이미 미완료인 항목이면 `createdAt` 을 바꾸지 않는다(최초 미완료 시각 보존).
>   - 표식 기록도 실패하면 회수 API 는 실패를 반환하고 경보를 올린다(성공 반환 금지). 이 경우 자동 부여를 막는 표식이 없다는 한계를 알려진 한계로 기록하고, 실제 발생 여부는 구현 시험으로 확인한다(UNKNOWN).
> - [2026-12-22 Owner 결정(DEC-182): 현재 규칙은 §3.10 "Open Beta 기본 이용 자격" 블록이다] **[2026-12-18 Owner 결정으로 대체(DEC-176): 이메일 인증 완료로 GRANTED 를 쓰지 않는다. 이메일 가입과 Google 가입 모두 자동 부여가 없고, 권한은 운영자 부여(RPL-537)로만 준다. 아래 원문은 이력이다.]** 자동 부여(원문): `TransactWriteItems` 1회로 `account_status` 의 `UpdateItem`(`devAiAccess = GRANTED`, `version + 1`, 조건 `version = :readV AND accountStatus = ACTIVE AND attribute_not_exists(devAiAccess)`)과 identity 테이블 `REVOKE_PENDING#<accountId>` 의 `ConditionCheck`(`attribute_not_exists(pk) OR attribute_exists(resolvedAt)`)를 묶는다. 한 번이라도 `REVOKED` 였던 계정은 자동 부여로 되살리지 않는다. 조건 실패는 재시도하지 않고 실패로 끝낸다.
> - **재부여(운영자 Use Case 만)**: 조건 `version = :readV AND accountStatus = ACTIVE AND devAiAccess = REVOKED`. `mcpRevokedAfter` 를 낮추지 않는다(조건 c 유지). 같은 계정에 미완료 회수 기록(`REVOKE_PENDING#`, 미해결)이 있으면 거부한다(DEC-127 "회수 요청을 부여로 뒤집지 않는다" 유지).
> - **I5'** 자격 재조정은 Cutover 기간 한정이며 막는 방향만 쓴다(§3.6 개정).
> - **I6'** 계정 차단·해제는 `devAiAccess` 를 읽거나 쓰지 않는다(변경 없음).
> - "알려진 한계 2"(회수 반쯤 끝난 상태 뒤 차단·해제)와 "회수 실패 처리"의 Aurora 2단계 실패 경보는 중간 상태가 없어져 대상이 사라진다. 회수 실패는 "DynamoDB 쓰기 실패 → 실패 반환 + 경보" 하나만 남는다.
> - **회수 우선 증명(요지).** 부여와 회수가 같은 `version` 을 읽고 경합하면 하나만 성공한다. 회수가 지면 재조회·재시도로 반드시 반영된다. 부여가 지면 재시도하지 않는다. 회수가 먼저 반영되면 자동 부여는 `attribute_not_exists(devAiAccess)` 로 실패한다. 따라서 최종 상태는 회수다.
> - 유지되는 안전 계약: 판정식(`ACTIVE` AND `GRANTED` AND 생성 시각 > `mcpRevokedAfter`)과 6개 판정 지점, 조건 f(계정 전이와 자격 전이의 독립, 제품 경로는 `devAiAccess` 를 읽지 않음), 조건 c(재부여가 마커를 낮추지 않음), 가입 시 `devAiAccess` 미기록.
>
> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §3.10 보충 — 가입 원자성과 자격 자동 부여 실패 복구.** 가입 원자성은 §3.5 경로 (3)·§3.11 가입, 자격 부여는 이메일 인증 완료 직후 시도(설계 §4.4)에 적용한다.
> - **가입 원자성(MUST).** 계정 PROFILE·자격증명·`EMAIL#`/`LOGIN#` 유일성 잠금·`account_status` 행(`INACTIVE`, `version = 1`, `attribute_not_exists` 조건)·감사 기록을 `TransactWriteItems` 1회로 쓴다. 전부 성공하거나 전무다. 실패하면 부분 항목은 0개여야 한다(MUST). 취소 사유는 `CancellationReasons` 의 항목별 인덱스로 구분하며, 재조회로 원인을 추정하지 않는다(MUST NOT). 유일성 조건 실패는 409 계열, 저장소 장애·타임아웃은 503 이다. 이메일 인증 Transact(`INACTIVE → ACTIVE`)는 `devAiAccess` 를 쓰지 않는다(조건 f 유지). [DEC-182 로 대체: Dev AI 가입의 최초 인증 전이는 같은 트랜잭션에서 쓴다]
> - [2026-12-22 Owner 결정(DEC-182): 현재 규칙은 §3.10 "Open Beta 기본 이용 자격" 블록이다] **[2026-12-18 Owner 결정으로 대체(DEC-176): 자격 자동 부여 폐기. 아래 원문은 이력이다.]** 자격 자동 부여는 가입과 분리된 별도 쓰기다. `TransactWriteItems` 1회로 `account_status` 의 `UpdateItem`(`devAiAccess = GRANTED`, `version + 1`, 조건 `version = :readV AND accountStatus = ACTIVE AND attribute_not_exists(devAiAccess)`)과 identity 테이블 `REVOKE_PENDING#<accountId>` 의 `ConditionCheck`(`attribute_not_exists(pk) OR attribute_exists(resolvedAt)`, 미완료 기록 없음)를 묶는다. 실패하면 자격은 미부여(접근 거부, fail-closed, S5)로 남고 계정은 정상이다. 가입·인증 응답은 자격 부여 결과에 의존하지 않는다.
> - **복구 경로(누가·언제).** [DEC-182: 부여가 인증 전이와 같은 트랜잭션이 되어 "인증은 됐지만 부여만 실패" 상태는 새 가입에서 생기지 않는다. (a)·(b)의 별도 부여 시도는 이력이다. 로그인 때 자동 재시도 금지와 운영자 부여 조건은 유지한다]
>   - (a) 조건 실패 = 자격 값 존재, 비`ACTIVE`, 또는 `version` 경합 중 하나다. 어느 경우든 자동 재시도하지 않는다. 성공으로 기록하지 않고 미부여 상태를 그대로 둔다. 원인은 재조회로 추정하지 않는다.
>   - (b) 저장소 오류(타임아웃·503)면 자동 부여는 **같은 요청 안에서 1회만** 시도하고, 실패하면 미부여(fail-closed)로 남는다. 다음 로그인·배치 등 자동 재시도는 두지 않는다. 회복은 (d) 지표·경보를 보고 운영자 부여 Use Case(RPL-537)로만 한다. [2026-12-18 Owner 결정으로 대체(DEC-176): 이메일 인증 완료 직후 부여 시점은 없다. DEC-182 로 다시 대체: 인증 전이와 같은 트랜잭션이다] 자격 부여 시점은 이메일 인증 완료 직후(설계 §4.4·§11)이며, 대상 판정(Open Beta 조건)은 기존 정책을 따르고 이 블록은 판정을 바꾸지 않는다. 운영자 부여 Use Case 의 조건은 `version = :readV AND accountStatus = ACTIVE AND (devAiAccess 없음 또는 REVOKED)` 이며, 미완료 회수 기록이 있으면 거부한다.
>   - **제품 경로 격리(MUST, 조건 f, L-4 유지).** Carelog·Finance·Gateway·제품 로그인 경로는 `devAiAccess` 를 읽거나 쓰지 않는다.
>   - (c) 한 번이라도 `REVOKED` 였던 계정은 `attribute_not_exists(devAiAccess)` 조건 때문에 자동 부여가 막힌다(MUST). 되살리는 경로는 운영자 Use Case 재부여(조건 c 포함, RPL-537)뿐이다.
>   - (d) 감지: 자동 부여 저장소 오류 카운터와, 부여 조건을 충족하는데 `devAiAccess` 가 없는 계정 수를 지표로 둔다. 0 초과가 지속되면 운영 경보를 낸다. 임계값·집계 주기는 구현 PR 에서 정하며 현재 UNKNOWN 이다.
> - **재시도가 회수를 덮을 수 없다(논증).** 자동 부여 조건이 `attribute_not_exists(devAiAccess)` 이므로 회수가 먼저 기록되어 속성이 생긴 뒤에는 반드시 실패한다. 회수와 같은 `version` 에서 경합해도 하나만 성공하고(위 회수 우선 증명), 회수는 재시도로 반영된다.
> - 유지되는 안전 계약: 부분 항목 0, 미부여 fail-closed, 한 번이라도 `REVOKED` 인 계정의 자동 부여 금지, 회수 우선, 가입 시 `devAiAccess` 미기록.

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §3.10 보충 — Dev AI 플랫폼 계정 로그인·refresh (제품 클레임 비의존, 작성자 제안 · Owner 확정 전).**
> - **문제.** 현재 로그인과 refresh 는 Carelog 제품 클레임(`organizationId`·`role`·`publicId`)을 제품 쪽 HTTP 조회(`CRMIdentityProjectionPort`)로 얻고, 역할이 `MANAGER` 가 아니면 거부한다(platform-services `AuthServiceImpl.java:58-62`·`:92-94`, `CRMIdentityClaimsPolicy`). 이 경로에 묶이면 Dev AI 로그인이 Carelog 가용성에 의존하고, 설계 §12.1 의 "ECS 없이 인증 성공" 목표를 만족하지 못한다.
> - **Dev AI 로그인·refresh 계약(MUST).** Dev AI(플랫폼 계정) 로그인과 refresh 는 제품 클레임 조회를 포함해 어떤 제품 HTTP 호출도 하지 않는다. 판정과 발급은 Identity 정본만 쓴다: `<env>-platform-account-status` 항목(상태·자격·마커)과 `<env>-platform-identity` 의 자격증명·refresh family·`REVOKE_PENDING#` 항목.
> - **발급 조건(MUST).** `accountStatus = ACTIVE`, `devAiAccess = GRANTED`(Owner 2026-12-17 결정. 자격 없는 Shared Identity 계정이 Dev AI 토큰을 받는 경로를 막는다. 버리는 것: 가입만 한 계정의 로그인 편의), 같은 계정에 미완료 `REVOKE_PENDING#` 기록이 없어야 한다. refresh 도 이 조건 전체를 매번 다시 판정한다(아래 실패 모드). 행 없음·미지값은 거부, 읽기 실패는 503 이다. [DEC-184: 비밀번호 로그인에서 이 조건으로 거부할 때의 응답은 다른 로그인 실패와 같은 401 이다. §3.10.a] 비밀번호 로그인은 세션을 여는 트랜잭션에서 자격증명 버전이 확인 때 읽은 값과 같아야 한다(P.5).
> - **발급 클레임 집합(MUST, 기존 이름 재사용).** access(JWT): `sub`(accountId, §5.2 와 같은 정의, 이메일·전화번호 금지), `jti`(발급마다 새 난수 UUID, MUST), `iat`, `exp`. refresh: **불투명 값이며 클레임이 없다**(JWT 가 아니고 서명이 없으며 해시 키로 조회한다. §4.8). 따라서 `sub`·`jti`·`iat`·`exp` 를 refresh 에 싣지 않는다. 제품 refresh(JWT)와 Dev AI refresh 는 형식이 달라 교차 수용이 구조적으로 불가하다. 제품 검증은 서명된 JWT 를 파싱하므로 Dev AI 불투명 값을 거부하고, Dev AI 검증은 해시 조회라 제품 JWT 를 레코드에서 찾지 못해 거부한다. `jti` 는 `identity-token-contract.md` §4 에서 Required 이고 계약 §15 의 D-2(차이 표, 절 번호로 구분)와 일치하며, #116 B안(access 마다 jti 결합)과도 맞는다. §4 의 Required 인 `iss`·`aud` 는 이 절에서 값을 정하지 않는다. 구현 PR 이 값을 정해 계약 개정으로 추가하며, 그 전에는 Dev AI access 발급을 활성화하지 않는다(MUST). 그 밖의 클레임은 늘리지 않는다. 제품 클레임 `organizationId`·`role`·`publicId` 는 MUST NOT 넣는다. 새 클레임 이름은 만들지 않는다. 자격 상태(`ACTIVE`·`GRANTED`)는 토큰에 싣지 않는다. 회수·차단이 재발급 없이 반영되어야 하기 때문이다.
> - **경계 기준(MUST).** 두 경로는 발급 Use Case 와 수신자로 구분한다.
>   - 제품 경로: 기존 Carelog·Finance 로그인·refresh 와 그 토큰(제품 클레임 포함). 발급·검증·응답 형식은 바꾸지 않는다(§1.2, DEC-101). 제품 클레임 서비스 장애의 영향도 기존대로다.
>   - Dev AI 경로: 플랫폼 계정 전용 로그인·refresh Use Case. 제품 클레임이 없다.
>   - (MUST) refresh family 에 발급 경로 구분값(`clientId` 또는 경로 식별자)을 기록하고, 다른 경로의 refresh Use Case 는 그 family 를 거부한다. 서명 키 결정과 무관하게 적용한다. 구분값의 구체 필드명은 구현 PR 이 정하며 UNKNOWN(2)에 묶는다.
>   - `aud`·`typ` 같은 추가 구분자는 현재 제품 토큰에 없다. 이 절은 새로 정하지 않는다(UNKNOWN, 아래 목록).
> - **서명 키(MUST NOT, Owner 2026-12-17 결정: Dev AI 전용 서명 키).** Dev AI 토큰은 Finance 참조 키로 서명하지 않는다(MUST NOT). Dev AI 전용 서명 키를 쓴다. 발급자·검증자·키 접근·`iss`·`aud` 를 Finance 참조 경로와 분리한다. 근거: Gateway 의 Finance 참조 검증기(`gateway-app/.../filter/FinanceReferenceJwtVerifier.kt`)는 HS256 으로 검증하며, 다음을 확인한다(코드 확인 기준, 행 번호는 검증 시점 기준). (a) `alg` 가 `HS256` 인지(:44). (b) 클레임 집합이 정확히 `iss`·`aud`·`token_use`·`sub`·`iat`·`exp` 6개인지(:45, `REQUIRED_CLAIMS`). 따라서 `jti` 가 있는 Dev AI access 는 이 검사에서 거부된다. (c) `iss`·`aud`·`token_use` 가 고정 값과 설정값에 맞는지(:51–56). (d) 수명이 `max-token-lifetime-seconds` 이하인지(:61–70). 이 상한은 코드 고정 값이 아니라 환경변수 설정이며 기본값은 0이다. (e) 서명 검증 후 `issuer`·`token_use` 를 다시 확인한다(:84–85). `aud` 는 이 검증기가 확인한다(:53–54). 같은 키를 쓰면 Dev AI 토큰이 정확한 클레임 6개 집합, `iss`·`aud`·`token_use`, 수명 조건을 모두 맞출 경우 Finance 경로를 통과할 위험이 있다. 현재 `jti` 를 포함한 토큰은 클레임 집합 검사에서 막히지만, 그 검사에 기대는 것은 방어 근거가 아니다. 이 위험 때문에 키를 분리한다(보수적 결론 유지). Carelog 제품 HMAC 키와의 동일성 확인은 UNKNOWN 이며 키 값은 이 문서에 쓰지 않는다. `iss`·`aud` 구체 값은 미결이며 구현 PR 이 정해 계약 개정으로 기록하기 전까지 Dev AI access 발급을 활성화하지 않는다.
> - **Gateway 근거(확인됨).** 제품 경로(Finance 엄격 경로 제외)는 access·refresh 모두 `organizationId`·`role`·`publicId` 가 없으면 401 이다(`JwtGlobalFilter.kt:167-175`, `hasAccessTokenMarkers` `:205-209`). 따라서 제품 클레임 없는 Dev AI 토큰은 현재 Gateway 제품 경로에서 통과하지 못한다. 설계 §12.1 의 "기존 Gateway 가 검증 통과"는 제품 클레임 포함 토큰을 전제한다. 두 문구의 충돌은 Owner 결정 대상이다.
> - **실패 모드(MUST).**
>   - 제품 클레임 서비스(Carelog BE 등) 장애·지연은 Dev AI 로그인·refresh 에 영향을 주지 않는다(호출하지 않는다). 제품 로그인은 기존대로 영향을 받는다.
>   - 자격 판정 저장소 장애는 503, 판정 불가(행 없음·미지값)는 거부다(§3.3·§3.8).
>   - refresh 는 기존 family 규칙을 그대로 쓴다. 회전 Transact 에 `account_status` ACTIVE·`revokedAfter` 조건을 넣고(설계 §4.4), 소비된 RT 재사용은 family 폐기, grace 없음이다(§4.8).
>   - (MUST) Dev AI refresh 는 발급 조건 전체(`ACTIVE`, `GRANTED`, 미완료 `REVOKE_PENDING#` 없음)를 매번 다시 판정한다. `GRANTED` 요구는 Owner 2026-12-17 결정으로 확정됐다(UNKNOWN (3) 해소). family 생성 시각이 `mcpRevokedAfter` 또는 `revokedAfter` 이하이면 거부하고 family 를 폐기한다(§3 MCP 폐기 효력과 같은 시각 비교). 판정 불가는 503 이다.
>   - 발급 후 회수·차단은 refresh 를 `mcpRevokedAfter`·`revokedAfter` 로 거부한다. 이미 발급된 access 의 즉시 무효화는 수신자 검증 경로에 달려 있으며 이 절은 보장하지 않는다(UNKNOWN).
> - **UNKNOWN·Owner 결정 항목.** [2026-12-17 Owner 결정으로 해소: refresh 형식(불투명 난수 128비트 이상, 해시 저장)과 수명(유휴 30일, 절대 90일)은 §4.8 로 확정했다. 아래 (1)·(3)·(6)의 일부도 같은 날 Owner 결정으로 해소했다. 나머지 항목은 미결이다.] (1) Dev AI 서명 키가 Carelog 제품 HMAC 키인지 별도 키인지. 기존 §5.4 는 제품 HMAC 비밀값을 어떤 Lambda 에도 배포하지 않는다고 MUST NOT 한다. 따라서 Identity Lambda 가 제품 HMAC 키로 Dev AI 토큰을 서명하는 선택지는 §5.4 개정 없이는 불가하다. 키 종류는 별도 키로 확정했다(Owner 2026-12-17 결정, §5.4 와 양립). 키 값은 미결이며 이 문서에 쓰지 않는다. §10.4 개정 블록의 제품 HMAC 키 서술은 이 결정과 아직 어긋나므로 정합 개정은 미결이다. (2) 수신자·`aud`·`typ` 구분 방식. `identity-token-contract.md` §4 는 `iss`·`aud` 도 Required 로 둔다. 이 절은 값을 정하지 않으므로 구현 PR 이 정하고 계약 개정으로 기록한다(§5.3 과 같은 방식). 이 전까지 Dev AI access 의 `iss`·`aud` 는 UNKNOWN 이다. (3) [해소] 발급 조건에 `GRANTED` 를 요구한다(Owner 2026-12-17 결정, 위 발급 조건). (4) Dev AI 토큰을 받는 경로(§10.2 Bridge 확정 API 의 Bearer 포함)가 Gateway 를 거치는지, 거치면 제품 클레임 필요 여부(§12.1 충돌). (5) Dev AI 로그아웃에 제품 §9 폐기 3종을 적용할지. (6) 설계 §14 D-9: Identity Lambda IAM 에 `Query` 가 없어 'refresh family 전부 폐기'(§3.5 차단 항목, Dev AI refresh 의 family 폐기)를 그대로 구현할 수 없다. 마커 기반 일괄 무효화(조회 없이 `mcpRevokedAfter`·`revokedAfter` 비교로 거부)는 Owner 2026-12-17 결정(마커 방식)으로 채택했다. IAM 에 `Query` 를 추가할지는 미결이다(D-6 과 별개). [후속: (5) 로그아웃 범위는 DEC-159 로 방향 확정, 자동 복구 경로는 DEC-160 방향 확정 — 부록 J 참조]
> - 유지되는 안전 계약: 제품 로그인·토큰 계약 변경 없음, `sub = accountId`, 이메일·전화번호 claim 금지, ConsistentRead·fail-closed, refresh 회전·재사용 시 family 폐기, 회수·차단 우선, 키 값 미기재.

> [2026-12-18 Owner 결정으로 대체(DEC-176): 이 블록의 자동 복구와 GRANT_PENDING# 표식은 폐기한다. 이력으로만 남긴다. DEC-182 도 이 폐기를 유지한다.]
> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §3.10 보충 — 자동 부여 실패 후 자동 복구 경로 [제안 · Owner 결정 대기].** 운영자 부여만이 유일한 정상 복구 경로가 되지 않도록 하는 최소 변경안이다. 확정 문구가 아니다. 발효 전에는 기존 문구(자동 부여 1회, 실패 시 미부여, 운영자 부여)가 유효하다.
> - **문제.** 현재 자동 부여는 이메일 인증 직후 1회만 시도하고 실패하면 미부여로 남는다. 회복은 지표·경보와 운영자 부여 Use Case(RPL-537)뿐이다.
> - **재시도 진입점(제안).** Identity Lambda 의 Dev AI 경로로 한정한다. Dev AI 로그인 또는 Dev AI 전용 멱등 "자격 확인" 호출 중 하나로 정한다. 제품 로그인 경로(조건 f)는 `devAiAccess` 를 계속 읽거나 쓰지 않는다.
> - **재시도 대상(MUST, 제안).** 재시도는 Dev AI 가입·이메일 인증 Transact 가 서버에 남긴 부여 대기 표식(이름은 UNKNOWN, Owner 결정 (d))이 있는 계정에만 한다. 재시도 때도 원래 자동 부여와 같은 Open Beta 대상 판정 전체(설계 §11)를 다시 한다. Carelog·Finance 가입 계정은 이 표식이 없으므로 대상이 아니며 MUST NOT 부여한다. 표식이 없거나 판정이 불가하면 부여하지 않는다(fail-closed).
> - **쓰기(제안).** 이메일 인증 직후 자동 부여와 같은 `TransactWriteItems` 를 그대로 재사용한다. `account_status` 의 `UpdateItem`(`devAiAccess = GRANTED`, `version + 1`, 조건 `version = :readV AND accountStatus = ACTIVE AND attribute_not_exists(devAiAccess)`)과 `REVOKE_PENDING#<accountId>` 의 `ConditionCheck`(`attribute_not_exists(pk) OR attribute_exists(resolvedAt)`)를 묶는다.
>   - 멱등: 재호출 때 이미 `GRANTED` 이면 쓰지 않고 성공을 돌려준다(I3' 와 같은 원칙).
>   - 회수 우선: `devAiAccess` 속성이 있는 계정(`REVOKED` 포함)은 조건 실패로 절대 부여되지 않는다. 미완료 회수 표식이 있어도 조건 실패다.
> - **상한·간격(제안).** 요청당 1회만 쓴다. 자동 재시도 루프나 배치는 두지 않는다. 시간 기반 재시도가 없으므로 다음 시도는 사용자의 Dev AI 요청으로만 일어난다. 실패는 503 또는 재시도 안내로 돌려주고 지표를 올린다.
> - **경쟁 분석(제안).** 부여와 회수가 같은 `version` 에서 경합하면 하나만 성공한다(§3.10 회수 우선 증명). 회수가 먼저 기록되면 부여는 `attribute_not_exists(devAiAccess)` 로 실패한다. 부여가 먼저 기록되면 회수는 `version` 재조회 후 재시도로 반영된다. 따라서 재시도 경로가 회수를 뒤집을 수 없다.
> - **남용 방지(제안).** 재시도 대상은 위의 부여 대기 표식과 Open Beta 대상 판정 전체로 한정한다. 이메일 인증이 끝나 `ACTIVE` 인 계정이라도 표식이 없으면 거부한다(제품 가입 계정 포함).
> - **정합성 영향(제안).** 기존 쓰기 조건은 바꾸지 않는다. 조건 f·`version` 단조 증가(I1'·I2')·회수 우선과의 정합은 쓰기 조건과 표식 조건으로 확보하는 것을 전제로 하며, 표식 방식은 Owner 결정 (d)에 묶인다. 이 제안이 기존 조항과 맞는지는 아직 확정되지 않았다.
> - **운영자 부여는 예외 복구로 남긴다.** 재시도로도 회복되지 않는 계정(경보 대상)은 운영자 Use Case(RPL-537)로 처리한다. 운영자 부여 조건(§3.10 재부여 조건)은 그대로다.
> - **대안(버린 것).** (가) 배치·스케줄러로 주기 재시도: 재시도 루프와 경합 증가, 누적 부여 위험. 버린다. (나) 제품 로그인 응답에 부여를 끼워 넣기: 조건 f 와 DEC-101(로그인 응답 불변) 위반. 버린다.
> - **추천 1개(제안).** Dev AI 경로 요청당 1회 재시도 + 운영자 예외 복구. 이유: 쓰기 조건이 기존 것 하나라 새 권한·새 쓰기 경로가 필요 없다. 버리는 것: 자동 완결이 아니다. 사용자가 다시 요청해야 복구된다.
> - **Owner 결정 필요.** (a) 재시도 진입점(Dev AI 로그인 또는 전용 자격 확인 호출), (b) 요청당 1회 상한, (c) 경보 임계값, (d) 재시도 대상 판정 방식(부여 대기 표식 방식)과 표식 이름.
> - **효력·개정 범위.** 이 제안 블록은 개정 발효와 별개로 Owner 결정 전까지 효력이 없다. 채택하면 위 (b)의 "다음 로그인·배치 등 자동 재시도는 두지 않는다"와 DEC-154 의 "회복은 운영자 부여만" 지시를 개정한다. 이 두 지시는 Owner 확인 없이 바꾸지 않는다.

> [2026-12-18 Owner 결정으로 대체(DEC-176): 아래 자동 복구 방향과 GRANT_PENDING# 은 폐기한다.]
> **[후속 개정 RPL-446 / DEC-160 · 발효(DEC-170, 2026-12-18)] 위 자동 복구 제안의 방향이 2026-12-17 Owner 결정으로 확정됐다**(Dev AI 경로 한정, Open Beta 조건 재검사, REVOKED 자동 재부여 금지, 요청당 재시도 상한 유지, 새 범용 복구 프레임워크 금지). "요청당 1회"라는 구체 값과 배치·스케줄러 재시도 금지는 작성자 제안·미결이다. 표식 이름 `GRANT_PENDING#<accountId>`/`GRANT` 는 작성자 제안·미결이다. 세부와 확정·미결 구분은 부록 J.3 이 우선한다.


**판정 지점과 판정식.** OAuth Lambda·MCP 리소스 Lambda 는 아래 6곳에서 MUST `account_status` 행을 ConsistentRead 로 읽고, 다음을 모두 만족할 때만 허용한다.

```
accountStatus == "ACTIVE"
AND devAiAccess == "GRANTED"
AND 대상 객체의 서버 기록 생성 시각 > mcpRevokedAfter   (mcpRevokedAfter 가 없으면 이 항은 참)
```

| 지점 | 비교하는 생성 시각 |
|---|---|
| `/authorize` | AS 세션이 있으면 그 생성 시각 |
| 핸드오프 소비(§10.2 4단계) | 핸드오프의 `consentedAt`. 상태·자격도 확인한다. 핸드오프는 60초 1회용이다 |
| code 교환 | code 생성 시각 |
| AS 세션 재개 | AS 세션 생성 시각 |
| refresh | family 생성 시각 |
| MCP access 요청 | access 레코드 `issuedAt`(§4.7) |

- 행 없음, 읽기 실패, 타임아웃, throttle 은 MUST 거부다. 행 없음은 거부(401 계열), 조회 실패는 503 으로 구분한다(§3.5 R2-1, §3.8).
- **브라우저로 돌아가는 두 지점의 응답(MUST, RPL-557, `main` 병합 때 발효).** 아래 두 지점은 위의 401 계열과 503 대신 이 응답을 쓴다. 접근 거부는 그대로다. 다른 절이 조회 실패를 503 으로 적었어도 이 두 지점은 여기를 따른다. 구현은 oh-my-ai `53c8ee46632002088aafd67bbe7cc2f70aa960cd` 이며 병합 전이다. **다음 배포에 넣어도 된다.** 그전에는 AS 세션 재개의 계정 거부에서 이 응답 대신 오류 화면이 나온다. 그때도 접근은 거부되고 code 를 만들지 않는다.
  - AS 세션 재개(로그인 직후와 동의 단계 뒤): 계정 거부는 303 으로 등록된 `redirect_uri` 에 `error=access_denied` 와 원래 `state` 를, 조회 실패·throttle 은 303 으로 같은 주소에 `error=server_error` 와 원래 `state` 를 돌려준다. 두 경우 모두 code 를 만들지 않는다.
  - 새 `/authorize`: 계정 거부는 AS 세션의 계정을 인정하지 않고 Identity 로그인부터 다시 시작하며, 조회 실패·throttle 은 303 으로 등록된 `redirect_uri` 에 `error=server_error` 와 원래 `state` 를 돌려준다. 두 경우 모두 code 를 만들지 않는다.
- `/revoke` 와 메타데이터 조회(`/.well-known/*`, JWKS)는 판정하지 않는다.
- Core 는 §10.2 2단계에서 핸드오프 기록 전에 같은 행을 ConsistentRead 로 읽어 `ACTIVE` 와 `GRANTED` 를 확인한다(빠른 거절). 최종 판정은 소비 시 Lambda 다.

**두 마커의 역할 (조건 d).**

| 마커 | 무효화 대상 | 누가 올리는가 | 누가 읽는가 |
|---|---|---|---|
| `mcpRevokedAfter` | Dev AI MCP 만(grant·refresh·AS 세션·code·access) | 계정 차단(§3.5), Dev AI 자격 회수(이 절), 비밀번호 재설정(부록 P) | OAuth Lambda, MCP 리소스 Lambda |
| `revokedAfter` | 계정 전체의 Snapshot 토큰 | 로그아웃(§8.2), 계정 차단(§3.5), 비밀번호 재설정(부록 P) | Snapshot 읽기 Lambda(`accountId`·`revokedAfter` 만, M-19), Core 발급 확인 |

- Snapshot 읽기 Lambda 는 `devAiAccess`·`mcpRevokedAfter` 를 읽지 않는다(M-19 속성 제한).
- **전달받은 판정식과 다른 점.** 조율 과정에서 MCP 판정식이 "생성 시각 > max(`revokedAfter`, `mcpRevokedAfter`)" 로 제시됐다. 이 절은 `mcpRevokedAfter` 만 쓴다. `revokedAfter` 는 제품 로그아웃이 올리므로(§8.2), 이를 MCP 판정에 넣으면 제품 로그아웃이 MCP grant 를 폐기한다. 이는 §3.5("로그아웃은 기록하지 않는다"), §14.1 N2, 조건 (d) 와 충돌한다. 계정 차단은 두 마커를 함께 올리므로 `mcpRevokedAfter` 만으로 차단이 반영된다.

**효과.** 회수가 DynamoDB 에 반영된 뒤의 모든 MCP 요청은 `devAiAccess` 로 거부된다. 회수 이전에 만들어진 객체는 재부여 뒤에도 `mcpRevokedAfter` 로 거부된다. 제품 로그인·제품 토큰·Snapshot 에는 영향이 없다(§1.2 DEC-101).

**서버(Aurora·ECS) 꺼짐.** MCP access·refresh 판정은 DynamoDB 만으로 동작한다. 부여·회수·Bridge 는 Core 가 필요하므로 Wake 뒤에 된다. RPL-464 의 Owner 승인은 Core 부여 메서드를 호출한다. 승인 상태만으로 MCP 를 열지 않는다.

**교차 순서 표(채택 시 MUST, 수정 전 실패 → 수정 후 통과).** 행은 먼저 시작한 전이가 멈춘 지점이고, 열은 그 뒤에 끼어든 전이다. 각 칸은 최종 Aurora(A)·사본(C) 값, 마커, 경보다. 칸 앞의 T 번호가 시험 ID다. '해당 없음'은 그 상태에서 의미 없는 조합이다. 각 행은 행의 기준 상태에서 독립적으로 본다.

| 중단 지점 (기준 상태) | 끼어든 부여 | 끼어든 회수 | 끼어든 재조정 | 끼어든 차단 | 끼어든 해제 |
|---|---|---|---|---|---|
| R1 부여 Aurora 커밋 후·2단계 전 (A GRANTED v6, C REVOKED v5) | T36: A GRANTED v7 / C GRANTED v7 · 마커 불변 · 경보 없음 | **T37 (MAJOR-2)**: A REVOKED v7 / C REVOKED v7 · mcpRevokedAfter 상승 · 경보 없음 | T38: 재조정은 쓰지 않고 경보 1건(A GRANTED v6 / C REVOKED v5). 이후 부여 2단계가 C GRANTED v6 를 기록한다(먼저 온 쓰기만 성공) | T39: A SUSPENDED v7 / C SUSPENDED v7 · 두 마커 상승 · 경보 없음 | 해당 없음 |
| R2 회수 1단계 후·2단계 전 (A GRANTED v6, C REVOKED v7, mcpRevokedAfter 상승) | T40: A GRANTED v8 / C GRANTED v8 · mcpRevokedAfter 유지 · 경보 없음 | T41 (I4 재실행): A REVOKED v7 / C REVOKED v7 · mcpRevokedAfter 유지 · 경보 없음 | T42: A GRANTED v6 / C REVOKED v7 · 경보 1건 | T43: A SUSPENDED v8 / C SUSPENDED v8 · 두 마커 상승 · 경보 없음 · devAiAccess 최종: A `GRANTED` / C `REVOKED`(차단 중 판정은 accountStatus 로 거부. 해제 뒤 재조정은 C 를 `GRANTED` 로 쓰지 않고 경보만 남기며, 재실행 회수 T67 로 종결) | 해당 없음 |
| R3 차단 1단계 후·2단계 전 (A ACTIVE v6 GRANTED, C SUSPENDED v7, 마커 상승) | T44: 거부(사본 ACTIVE 아님). A ACTIVE v6 GRANTED / C SUSPENDED v7 · 경보 1건 | T45: A ACTIVE v8 devAi REVOKED / C SUSPENDED v8 devAi REVOKED · mcpRevokedAfter 상승 · 경보는 재조정이 올림 | T46: 변화 없음 · 경보 1건(accountStatus 자동 해제 금지) | T47: A SUSPENDED v8 / C SUSPENDED v8 · 마커 상승 · 경보 없음 | 해당 없음 |
| R4 해제 Aurora 커밋 후·2단계 전 (A ACTIVE v8 GRANTED, C SUSPENDED v7 GRANTED) | T48: 거부(사본 ACTIVE 아님). 변화 없음 · 경보 1건 | T49: A ACTIVE v9 devAi REVOKED / C SUSPENDED v9 devAi REVOKED · mcpRevokedAfter 상승 · 경보는 재조정이 올림 | T50: 변화 없음 · 경보 1건 · 복구는 같은 해제 API 재실행(§3.5 해제 실패 복구): C ACTIVE v8 · 경보 해소 | T51: A SUSPENDED v9 / C SUSPENDED v9 · 마커 상승 · 경보 없음 | 해당 없음 |

R2 행은 회수 2단계 실패 상태다. §3.10 회수 실패 처리에 따라 회수 경보가 이미 1건 남아 있다. 표의 '경보 없음'은 끼어든 전이가 새로 올리는 경보가 없다는 뜻이다. 회수 경보는 재실행 회수(T41)로만 닫힌다.

**필수 시험 상세.**

- **T37 (검수 MAJOR-2 반례).** 기준 A REVOKED v5 · C REVOKED v5. 재부여 G 가 Aurora 를 GRANTED v6 으로 커밋하고 2단계 전에 멈춘다. 회수 R 은 A GRANTED v6 · C REVOKED v5 를 본다. 기대: 최종 A REVOKED v7 · C REVOKED v7 · mcpRevokedAfter 상승 · 경보 없음. G 의 2)는 조건 `version = 5` 가 실패해 쓰지 않는다. 수정 전 실패 조건: I4 의 재실행 분기를 버전 비교 없이 타면 A 가 v5 로 낮아지고(I1 위반), G 의 2)가 C GRANTED v6 을 써서 실패한다.
- **T52 (m3 운영 경로: 부여 중 차단 → 해제 → 재조정 또는 재부여).** 기준 A ACTIVE v5 · C ACTIVE v5. G: A GRANTED v6 커밋 후 멈춤. B: A SUSPENDED v7 · C SUSPENDED v7 · 두 마커 상승. G 의 2)는 조건 실패로 쓰지 않는다. U(해제): A ACTIVE v8 · C ACTIVE v8(`devAiAccess` 속성 없음). 재조정: C 는 `GRANTED` 로 쓰지 않고 경보만 낸다(M1). 기대: 자동 GRANTED 없음, 경보 1건, 부여 API 재실행으로 C GRANTED v9(갇힘 없음). 수정 전 실패 조건: (a) G 의 2)가 `accountStatus` 조건 없이 쓰면 차단 중 GRANTED 가 살아남아 실패. (b) 부여 API 재실행이 "속성 없음 + 같은 version" 을 거부하면 영구 비GRANTED 로 실패(T61 과 같은 조건).
- **T50 (해결됨, 검증 범위: 경보와 복구).** 재조정은 경보만 올리고 사본 `SUSPENDED` 는 자동으로 바꾸지 않는다(§3.5 해제 실패 복구). 복구는 같은 해제 API 재실행이며 기대 값은 위 표 칸이다. 복구 재실행 자체의 실측 시험은 구현 PR 에서 NOT_RUN 으로 둔다.

**독립 시험 (교차 표로 흡수되지 않은 것).** 기존 번호에서 옮긴 것이다. 번호 대응은 아래 대응표를 본다.

| # | 상황 | 기대 | 수정 전 실패 조건 |
|---|---|---|---|
| T53 | 핸드오프 기록 뒤, 소비 전에 회수 1단계가 반영됨 | 소비 거부, AS 세션 없음 | Lambda 가 `devAiAccess` 를 판정하지 않으면 통과돼 실패 |
| T54 | 회수 1단계(DynamoDB) 실패 | 회수 실패 반환, Aurora 미커밋, 사본 `GRANTED` 유지 | Aurora 를 먼저 커밋하면 정본 `REVOKED`·사본 `GRANTED` 로 남아 실패 |
| T55 | 회수와 재조정 동시 실행 | 최종 사본 `REVOKED`, `mcpRevokedAfter` 비감소 | 잠금 없이 재조정이 옛 Aurora 값을 쓰면 실패 |
| T56 | 행 없음에서 회수 → 이후 가입·재조정이 행 생성 | 행에 `devAiAccess = GRANTED` 없음, 모든 판정 거부 | 행 없음 회수에 차단 값 `PutItem` 을 쓰면 계정이 차단돼 실패. 행 생성이 사본에 `GRANTED` 를 기본으로 쓰면 실패 |
| T57 | 재부여 | `mcpRevokedAfter` 그대로, 회수 이전 grant 거부, 새 Bridge 허용 | 재부여가 마커를 지우거나 낮추면 실패 |
| T58 | 제품 로그아웃 | `revokedAfter` 상승, `mcpRevokedAfter`·`devAiAccess` 불변, MCP refresh 계속 유효 | MCP 판정에 `revokedAfter` 를 넣으면 실패 |
| T59 | 6개 판정 지점 × (`REVOKED`, 행 없음, 속성 없음, 알 수 없는 값, 읽기 실패, throttle) | 모두 거부(읽기 실패·throttle 은 503). 행 없음·속성 없음은 거부(401 계열). 예외: AS 세션 재개와 새 `/authorize` 의 응답은 위 "브라우저로 돌아가는 두 지점의 응답"을 따른다. `/revoke`·메타데이터는 판정 없음 | 한 지점이라도 판정이 빠지면 실패 |
| T60 | Snapshot 읽기 Lambda 가 `devAiAccess`·`mcpRevokedAfter` 를 읽으려 함 | IAM 속성 조건으로 거부. 기존 Terraform 테스트(`contract.tftest.hcl`) 확인으로 갈음, 신규 구현 없음 | 속성 제한이 없으면 실패 |
| T61 | 재조정 안전망: 사본 `devAiAccess` 속성 없음, 사본 `version` = Aurora `version`, Aurora `GRANTED`·`ACTIVE` | 재조정은 사본을 `GRANTED` 로 쓰지 않고 경보 1건을 낸다(M1). 부여 API 재실행(I0·I2)으로 사본 `GRANTED` 가 된다 | 재조정이 `GRANTED` 를 쓰면(자동 여는 경로) 실패. 부여 재실행이 속성 없음·같은 version 을 거부하면 실패 |
| T62 | 회수 | `accountStatus` `ACTIVE` 유지, `revokedAfter` 불변, 제품 refresh 세션 유지, 제품 로그인 성공 | 회수가 `accountStatus`·`revokedAfter` 를 쓰거나 refresh 세션을 지우면 실패 |
| T63 | 계정 차단 → 해제 | `devAiAccess` 불변, 차단 이전 grant 거부 | 해제가 `devAiAccess` 를 바꾸거나 `mcpRevokedAfter` 를 낮추면 실패 |
| T64 | DynamoDB PITR 복원 후 재조정, 그다음 재부여 | 재조정이 C 를 `REVOKED` 로 바꾸고 마커를 올림. 재부여 뒤 회수 이전에 만든 family F 는 거부 | 막는 쓰기가 `mcpRevokedAfter` 를 올리지 않으면 재부여 뒤 F 가 통과해 실패(복원된 C `GRANTED` v5 < A `REVOKED` v7 인 경우 포함) |
| T65 | 기준 A `REVOKED` v5, C `GRANTED` v6 에서 재조정 | C `REVOKED`, `mcpRevokedAfter` 상승, A `version` 증가(v7) | 막는 방향을 `version` 비교로 막으면 C `GRANTED` 가 남아 실패. 마커를 올리지 않으면 옛 grant 가 통과해 실패 |
| T66 | DynamoDB 복원 절차(§3.10 PITR, M-13) 실행 후 | 복원 이전에 발급된 grant·family·access 는 모두 거부 | 마커 상승 단계를 빼고 재조정만 돌리면 값이 같고 마커만 옛 값인 자격이 살아남아 실패 |
| T67 | 회수 실패 → 차단 → 해제 → 재조정 (알려진 한계 2). 기준 A `GRANTED` v6 · C `REVOKED` v7, 회수 2단계 실패로 경보 1건 | 차단·해제·재조정 뒤에도 사본은 `REVOKED` 그대로이고(해제·재조정은 `GRANTED` 를 쓰지 않는다), 경보가 남아 있다(해제 뒤 감지: Aurora `GRANTED` 이고 사본 `devAiAccess` ≠ `GRANTED`). 같은 회수 API 를 재실행하면 A `REVOKED` · C `REVOKED`(version 은 I1 로 증가)로 종결하고 경보가 해소된다. 부여 재실행으로 닫지 않는다(회수 요청을 뒤집지 않는다, DEC-127). 회수 실패는 실패로 반환된다 | 회수 실패가 성공을 반환하거나 경보를 남기지 않으면 실패. 해제 또는 재조정이 C 를 `GRANTED` 로 쓰거나 경보를 지우면 실패. 부여 재실행으로 닫으면 실패. 재실행 회수가 멱등이 아니면 실패 |
| T68 | 원천 `INACTIVE` 에 기존 ACTIVE 사본이 있을 때: 재조정 → 판정 → 가입 완료. 기준 A `INACTIVE`, C `accountStatus` `ACTIVE` · `devAiAccess` `GRANTED` | 재조정이 C 를 `accountStatus` `INACTIVE`, `devAiAccess` `REVOKED`, 두 마커 상승으로 쓴다(삭제 없음). 이 상태의 6개 판정 지점은 모두 거부한다. 가입 완료 뒤 INACTIVE→ACTIVE 전이는 행을 조건부로 `ACTIVE` 로 바꾸고 마커는 낮추지 않는다 | 재조정이 INACTIVE 원천을 건너뛰면 기존 ACTIVE 사본이 남아 판정이 통과해 실패. 재조정이 행을 지우거나 마커를 낮추면 실패 |

**시험 번호 대응표.** 원 초안 T31~T39 → 직전 커밋 T36~T44 → 이번 번호. 직전 커밋의 T45~T48 은 신규 행으로 옮겼다.

| 원 초안 | 직전 커밋 | 이번 번호 | 처리 |
|---|---|---|---|
| T31 | T36 | T53 | 독립 시험 |
| T32 | T37 | T54 | 독립 시험 |
| T33 | T38 | T42 | 교차 표 R2·재조정 칸으로 흡수 |
| T34 | T39 | T55 | 독립 시험 |
| T35 | T40 | T56 | 독립 시험 |
| T36 | T41 | T57 | 독립 시험 |
| T37 | T42 | T58 | 독립 시험 |
| T38 | T43 | T59 | 독립 시험(m4: 행 없음·속성 없음 분리) |
| T39 | T44 | T60 | 독립 시험(기존 Terraform 테스트 확인) |
| (신규) | T45 | T44 | 교차 표 R3·부여 칸으로 흡수 |
| (신규) | T46 | T61 | 독립 시험 |
| (신규) | T47 | T62 | 독립 시험 |
| (신규) | T48 | T63 | 독립 시험 |
| (신규) | — | T36~T51 | 교차 표 칸 |
| (신규) | — | T52 | m3 운영 경로 |

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] 시험 의미 보존 매핑표 (T36~T68).** 기존 시험은 지우지 않는다. 발효 뒤에는 오른쪽 "신규 조건"으로 검증하며, 기존 시험이 막던 실패(오른쪽 끝 열)가 새 구조에서도 막히는지가 판정 기준이다.
>
> | 기존 T | 기존이 막던 실패 | 신규 조건(단일 항목 조건부 쓰기) | 상태 |
> |---|---|---|---|
> | T36·T40·T44·T48 (R1~R4 × 부여) | 중간 상태에서 부여가 회수·차단을 덮음 | 2단계 중단 지점 없음. 부여 조건 `accountStatus = ACTIVE AND attribute_not_exists(devAiAccess)` 와 `version` 조건으로 차단·회수 뒤 부여 실패 | 재작성 |
> | T37 (MAJOR-2)·T41 (I4) | 재부여 커밋 뒤 회수가 옛 version 으로 되돌림 | 부여·회수 동일 `version` 경합 → 하나만 성공, 회수는 재시도로 최종 반영(I4') | 재작성 |
> | T38·T42·T46·T50 (재조정 칸) | 재조정이 여는 방향으로 씀 | Cutover 기간에만 막는 방향. 여는 방향은 경보만(§3.6 개정) | Cutover 한정 |
> | T39·T43·T47·T51 (차단 칸) | 차단이 마커를 올리지 않거나 `devAiAccess` 를 건드림 | 단일 `UpdateItem` 차단, 두 마커 상승, `devAiAccess` 불변(I6') | 재작성 |
> | T45·T49 (R3·R4 × 회수) | 차단 중 회수 누락 | 차단 상태에서도 회수 단일 `UpdateItem` 성공, `mcpRevokedAfter` 상승 | 재작성 |
> | T52 (부여 중 차단 → 해제 → 재조정·재부여) | 해제 뒤 자격이 자동으로 열림 | 해제는 `devAiAccess` 불변, 자동 부여는 `REVOKED` 이력 계정 불가 | 재작성 |
> | T53 | 핸드오프 뒤 회수가 소비를 막지 못함 | 변경 없음(소비 시 Lambda 판정) | 유지 |
> | T54 | 회수 1단계 실패 뒤 정본만 `REVOKED` | 회수 `UpdateItem` 실패 → 실패 반환 + 경보, 성공 반환 금지 | 재작성 |
> | T55 | 회수·재조정 동시 실행으로 옛 값 기록 | `version` 조건 경합, 회수 재시도로 최종 `REVOKED`, 마커 비감소 | 재작성 |
> | T56 | 행 없음 회수가 차단 값 `PutItem` | 변경 없음(행 없음 회수는 쓰지 않음, 가입 행은 `devAiAccess` 미기록) | 유지 |
> | T57·T63 | 재부여·해제가 마커를 낮춤 | 변경 없음 | 유지 |
> | T58 | 제품 로그아웃이 MCP 를 끊음 | 변경 없음(로그아웃은 `revokedAfter` 만) | 유지 |
> | T59 | 판정 지점 6곳 × 거부값 | 변경 없음 | 유지 |
> | T60 | Snapshot 읽기 Lambda 가 자격 속성을 읽음 | 변경 없음(IAM 속성 조건) | 유지 |
> | T61 | 재조정이 `GRANTED` 를 자동 기록 | Cutover 기간 한정 + 자동 부여 조건 `attribute_not_exists(devAiAccess)` | Cutover 한정 |
> | T62 | 회수가 `accountStatus`·`revokedAfter`·refresh 를 건드림 | 변경 없음(refresh 세션 → refresh family) | 유지 |
> | T64·T66 | PITR 복원 뒤 옛 자격·토큰 부활 | §3.6 개정 PITR 절차(마커 상승 + 테이블 밖 기록 재적용 + 완료 전 트래픽 차단) | 재작성 |
> | T65 | 막는 방향 재조정이 `version` 비교로 막힘 | Cutover 기간에만 적용, 막는 방향은 `version` 재조회 후 반드시 반영 | Cutover 한정 |
> | T67 | 회수 실패 → 차단 → 해제 뒤 자격 부활 | 중간 상태 없음. 회수 실패는 실패 반환 + 경보이고 재실행으로 종결 | 재작성 |
> | T68 | `INACTIVE` 원천에 `ACTIVE` 사본 잔존 | 사본 없음. 가입 행은 `INACTIVE` 로만 생성, 전이는 `version` 조건 Transact | 재작성 |


**채택 후 개정 목록(2026-12-10 결정 반영, 전부 반영 완료).** 이전 남은 목록의 항목(§3.5·§3.6·§3.7·§4.3·§4.7·§8.1·§10.2·§14·§17.2.a·§17.3·§17.7·§16 O-18)은 n1~n4 개정으로 모두 반영했다. 남은 항목 없음.

**기각한 안.**

| 안 | 기각 이유 |
|---|---|
| Core 확인 + 핸드오프 `checkedAt` 기록 + Lambda 소비 시 1회 비교(이 PR 의 이전 안, HEAD 848ca8f) | Lambda 가 자격을 직접 보지 못해 정확성이 Core 쪽 장치(공유 잠금 읽기, DB 시계, 확인 시각)가 모두 맞을 때만 성립했다. 독립 검수에서 같은 유형(회수 경쟁 우회)의 MAJOR 가 세 라운드 반복됐다(격리 수준, 커밋 전 읽기, 행 생성 경로). 이 안에서는 그 장치들이 필요 없어 모두 지웠다 |
| 자격 확인 동안 공유 잠금을 핸드오프 기록까지 유지 | 이미 기록된 60초짜리 핸드오프를 막지 못한다. 원격 호출 동안 DB 잠금을 잡는다 |
| 별도 DynamoDB 테이블 | 테이블·IAM·조회·U-10 테스트가 모두 늘어난다 |
| DynamoDB 사본만 두고 Aurora 정본 없음 | DynamoDB PITR 복원 시 회수된 자격이 되살아나도 되돌릴 원천이 없다 |
| MCP 클라이언트 허용 목록(CIMD, RPL-282)으로 대신 | 클라이언트 단위 제한이라 계정 단위 베타 승인을 표현하지 못한다 |
| 버전 비교 없는 재실행 분기(검수 MAJOR-2) | 사본이 `REVOKED` 이면 Aurora 를 무조건 `REVOKED` 로 낮춰 커밋. 재부여 커밋 뒤의 회수가 Aurora 를 옛 version 으로 되돌리고 사본 `GRANTED` 가 남는다. I1·I4 로 대체 |
| 계정×제품 자격 테이블(지금 도입) | 제품 자격이 Dev AI 하나뿐인 현재 단계에서는 테이블·조인·마이그레이션만 늘고 얻는 것이 없다. 두 번째 제품 자격이 생기면 계약 개정으로 전환한다. 숨은 비용: 그때 마이그레이션 1회와 판정 지점 조인 변경 |
| `external_identities` 재사용(`provider='finance-reference'` 행을 자격 판정에 씀) | 이 행은 외부 연결 기록이라 자격 의미와 섞인다. 연결 해제·재연결이 이용 권한을 바꾸는 부작용이 생기고, 판정 지점마다 조인이 필요해 ConsistentRead 한 번으로 판정하는 사본 구조와 맞지 않는다 |

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] 위 "DynamoDB 사본만 두고 Aurora 정본 없음" 기각 근거의 재판정.** 이 안을 채택한다(DEC-151). 기각 근거였던 "PITR 복원 시 회수된 자격을 되돌릴 원천이 없다"는 §3.6 개정 PITR 절차로 대체한다: 복원 직후 두 마커를 `T + O-2` 로 올려 복원 이전 토큰을 모두 무효화하고, 복원 시점 이후의 차단·회수를 테이블 밖 기록에서 재적용하며, 완료 전에는 트래픽을 열지 않는다. 테이블 밖 기록의 위치는 미정이다(RPL-535 연계). 유지되는 안전 계약: 복원 뒤 차단·회수·탈퇴 계정을 되살리지 않는다.

**숨은 비용·잔여 위험.**

- **원칙(Owner 2026-12-10).** 실제 안전 경계 우회는 알려진 한계로 넘기지 않는다. 병합 전에 고치거나 MUST 로 막는다.
- `account_status` 사본의 의미가 "계정 상태"에서 "계정 상태 + Dev AI 자격"으로 넓어진다. 다른 제품 자격을 같은 행에 계속 추가하는 선례가 되지 않도록, 추가는 계약 개정으로만 한다.
- Lane C 는 판정 지점 6곳에 비교 1개씩을 더한다. 조회 수·IAM·U-10 권한 테스트(T1~T19)는 바뀌지 않는다.
- DynamoDB PITR 복원 시 `devAiAccess`·마커가 과거 값으로 돌아갈 수 있다. 재조정은 막는 방향에서 `version` 과 무관하게 차단하므로, 복원 뒤 Aurora `REVOKED` 는 사본에 반영된다. 그러나 값이 같고 마커만 옛 값인 경우(회수 → 재부여 → 회수 이전 상태로 복원)는 재조정으로 감지할 수 없다. 이 잔여 위험은 M-13 PITR 절차(마커 상승 후 재조정, MUST)가 막는다. 계정 상태 재조정은 `version` 과 무관하게 차단하고 두 마커를 올린다(§3.6). 자격 재조정의 막는 방향은 `version` 과 무관하게 회수하고 `mcpRevokedAfter` 만 올린다(m3).
- 회수 2단계(Aurora) 실패 시 정본과 사본이 어긋난다. 사본이 막는 쪽이라 안전하며, 운영자가 같은 회수 API 를 재실행해 맞춘다(회수 실패 처리, 경보가 해소될 때까지).

**근거:** RPL-464 본문(사용자 흐름 7, 수용 기준 "베타 승인 상태만으로 MCP 인가가 열리지 않는다"), §3.5, §3.6, §8.2, §10.2, §14.1 N2, §17.2.a, §17.3, M-19. Owner 지시(2026-12-10, Order 전달: "기존 account-status 행을 활용하는 최소안을 우선 검토"). Dev AI MCP 조건 (a)~(d)(정보 공유, 승인 아님). 독립 검수(harness-foundation-docs#93) MAJOR-1, MAJOR-1R, MAJOR-1R2. Jira: RPL-447, RPL-449.

### 3.10.a Dev AI 인증 보충 — 이메일 인증 시도 제한·REVOKED·가입 응답 (Owner 메시지 2026-12-17, 발효 전)

> 이 절은 발효 전 개정이다. 아래 항목 중 "Owner 결정 대기" 또는 "UNKNOWN" 은 확정 값이 아니다.

- **이메일 인증 코드 시도 초과 (MUST).** 영구 잠금은 쓰지 않는다. 기본은 **15분 임시 제한**이다(값은 설정값, 기본 15분). 제한 중에는 코드 확인 시도를 거절한다.
  - 코드 재발급은 시도 카운터와 제한 시각을 초기화하지 않는다(MUST NOT). 재발급으로 제한을 우회할 수 없다(MUST).
  - 시도 횟수 상한, 카운터 저장 위치, 제한 해제 판정의 구체 값은 UNKNOWN(작성자 제안 전까지 값을 만들지 않는다).
- **속도 제한 (원칙).** API Gateway 와 애플리케이션 계층의 기존 기능을 우선 활용한다. 새 제한 장치는 설계하지 않는다. 기존 기능으로 못 막는 항목만 별도 검토한다.
- **가입 응답 비노출 (MUST, 원칙).** 가입 응답으로 계정 존재 여부를 불필요하게 노출하지 않는다. 정확한 응답 형식은 인증 API Writer 결과를 받아 나중에 반영한다(UNKNOWN). 중복 가입 응답의 세부는 J.7 미결 항목과 같다. [2차로 대체됨: 응답 형식은 아래 가입 응답 형식 블록(201 verification_required)을 따른다.]
- **devAiAccess=REVOKED 계정 (Owner 결정).**
  - REVOKED 계정의 **신규 연결**(Bridge 핸드오프·자동 자격 부여·사용자 재연결)은 금지한다(MUST).
  - 기존 권한 **폐기 경로**(회수, 로그아웃, 차단, `/revoke`, 연결 해제)는 막지 않는다(MUST).
  - 확인 필요: §3.10 의 운영자 재부여(조건 c) 경로를 이 규칙의 "신규 연결 금지"에 포함할지는 **Owner 확인 대기**다.
- **DEV 인증 코드 Adapter 의 PROD 실행 금지 (절대 안전 경계, 확정).** 개발용 인증 코드 Adapter 는 PROD 환경에서 실행되지 않는다(MUST NOT). 차단 방식(기동 거부 등)의 구체 구현은 미정이며, 구현 시 기동 검증 테스트를 둔다. 실제 검증은 NOT_RUN.
- **MCP 초기 지원 (방향, DEC-161 과 같음).** Claude 클라이언트를 먼저 검증한다. 최소 권한 후보는 `mcp:read` 다. 실제 `clientId`·등록 방식·scope 는 확인 전까지 UNKNOWN 이며 값을 추측해 넣지 않는다. [제안 · 발효 전 · 기본 꺼짐 · RPL-633] 문서 권한 두 개를 따로 더하는 안은 부록 T 다. `mcp:read` 의 뜻은 바뀌지 않는다.
- **연결 Grant 0개 계정의 해제 결과 (Owner 결정 대기).** 지금은 fail-closed(미완료)다. "연결 없음" 완료 판정을 추가하는 안은 Owner 결정 대기다. [2026-12-22 Owner 수정 방향 승인(DEC-183): 부재 확인 기록이 있는 해제 표시만 완료로 판정한다. 그 밖은 fail-closed 유지. §10.2.a]
- **가입 응답 형식 (2차 · 2026-12-17, 인증 API 998210e, 독립 검수 통과).**
  - `POST /api/v1/auth/dev-ai/signup`: 신규, 이메일 중복, 로그인 ID 중복 모두 `201 {"status": "verification_required"}` 다. 409 는 폐지한다. 400 과 503 은 그대로다.
  - 중복이면 계정·코드를 만들지 않고, 요청자 이메일로 "가입이 만들어지지 않았다" 안내를 보낸다.
  - 이메일 인증 제한 중 응답: confirm 은 `400 INVALID_REQUEST`, request 는 `202` 다. 429 는 쓰지 않는다.
  - **[개정 RPL-450]** 위 규칙은 계정·이메일 단위 제한에 대한 것이다. IP 단위 제한 초과의 `429 RATE_LIMITED`(§11 개정 RPL-450)와 별개이며 충돌하지 않는다. IP 제한은 계정 존재를 드러내지 않는다.
  - **Owner 결정 대기:** 안내 문구, 로그인 ID 중복 안내가 로그인 ID 존재를 노출하는 문제의 수용 여부, 발송 방식(비동기 또는 시간 맞춤). 독립 검수 MINOR S1 이다.

- **[4차 구현 사실 갱신(결정 아님, 발효 전) · 2026-12-17] 인증 API 로그인 실패 제한.** 구현 PR #108(platform-services, 미병합, HEAD a7ca0e65b73704deb76642d1554248622bc54c76, 독립 검수 4라운드 최종 MERGE_READY gate, CI 4/4 success). 이전 HEAD(92d8bf05…)와 3차 기록(c876e711…)은 대체됐다.
  - bcrypt 검증 전에 실패 시도를 원자적으로 예약한다(조건부 ADD).
  - 10번째 시도까지는 허용한다. 11번째부터는 맞는 비밀번호도 거부한다.
  - 잠금 시간 상한은 86400초다. 초과 값이나 0 이하 값은 기동을 거부한다.
  - TTL = max(now, lockedUntil) + 86400 으로 둔다. TTL 은 판정 수단이 아니다(판정은 lockedUntil 로 한다).
  - 로그인 ID 가 없는 경우의 카운터는 공유 키 행 `LOGINFAIL-ANON#<hex>` 에 둔다. `<hex>` 는 이메일 인덱스 HMAC 키 `K` 로 `HMAC(K, "devai-loginfail-anon\0" + 로그인 ID)` 를 계산한 값이다. 키를 따로 파생하지 않고 메시지 앞에 도메인 접두(`devai-loginfail-anon`)를 붙인다. 이 키가 없으면 기동을 거부한다. 키 장애 시에는 계정 유무와 무관하게 503 을 준다(MAJOR-2 해결). 근거: platform-services c4117e2 `identity/.../adapter/dynamodb/DynamoCredentialAdapter.java:55, 110-111, 220-233`. 통일 방향은 별도 결정(RPL-450)이다.
  - 실패 집계 단위는 **계정 단위**(계정 행 `ACCT#`)다. 이전 "집계 단위 UNKNOWN" 표기를 이 문장으로 갱신한다.
  - 알려진 한계(수용 여부 Owner 결정 대기): (i) 잠금 중 시도는 쓰기가 없으므로 응답 시간 차이로 잠금 여부가 드러날 수 있다. [DEC-184로 대체: 제한 중 군도 측정하고, 갈리면 BLOCKED] (ii) 키 회전 중 없는 ID 카운터가 분리될 수 있다(MINOR-5). 인스턴스 분산으로 시도 수가 늘던 한계는 MAJOR-2 수정으로 해결됐다.
  - 잠금 중에도 bcrypt 를 1회 수행한다(더미 해시). 근거: PR #108 Delta 재검수가 HEAD 92d8bf0 에서 확인. 최종 HEAD a7ca0e65 는 검수 결과를 인용하며 이 작업에서 재실행하지 않았다.
  - **Owner 결정 대기:** (i) 잠금으로 생기는 서비스 거부(DoS) 수용과 운영자 잠금 해제 절차, (ii) 재전송·확인 경로의 SES 발송 타이밍 차이를 V0.1 알려진 한계로 수용할지, (iii) 잔여 한계 (i)·(ii) 수용 여부, (iv) API Gateway 속도 제한 값(운영 티켓 RPL-450 코멘트 11706).
  - 시험은 NOT_RUN이다.

- **[2단계 근거 반영 · 2026-12-18 · Main 분석 반영 · 발효(DEC-170, 2026-12-18)] 계정 열거(SES 응답 시간)와 잠금 악용.** 아래 코드 위치는 Main 분석 기준이며 이 문서 작업에서 재확인하지 않았다(NOT_RUN).
  - 발효(DEC-170, 2026-12-18): 하한 1.5초(platform-services #108 HEAD 59288d30). 계정 열거 방지 효과와 Lambda 비용 영향은 DEV 에서 측정이 필수다. 군(인증 전·ACTIVE·없음) 응답 분포가 분리되면 출시 판정은 BLOCKED 다.
  - 가입 응답: 신규·중복 가입 응답은 같고, 두 경로 모두 SES 를 호출하지 않는다(중복 안내 메일은 템플릿 확정 전 미발송). 남는 차이는 등록 트랜잭션의 커밋·취소뿐이며 DEV 에서 측정한다.
    - **[개정 제안 · RPL-621 · Proposed · 2026-12-23]** 위 문장의 "두 경로 모두 SES 를 호출하지 않는다(중복 안내 메일은 템플릿 확정 전 미발송)"를 다음으로 바꾼다. 구현은 [platform-services PR 150](https://github.com/ranikun-labs/platform-services/pull/150)(HEAD 0af9cc2c, 미병합·미배포)이다. 이 개정이 발효되기 전에는 현재 문장이 유효하다.
      - 형식이 맞는 가입 요청이 이메일이나 로그인 ID 중복으로 완료되지 않으면, 요청에 적힌 이메일로 가입 안내 메일을 보낸다. 새 가입이 접수되면 안내 메일을 보내지 않는다.
      - 안내 메일은 이메일마다 24시간에 1통까지다. 인증 메일과 함께 쓰는 하루 한도(기본 10통, RPL-450)도 통과해야 한다. 한도에 닿거나 한도를 확인하지 못하면 보내지 않는다.
      - 메일에는 로그인, 다시 가입을 안내한다. 새 코드 받기는 가입하던 화면에서만 할 수 있다고 적는다(표식이 그 탭에만 있으므로, §3.10.b). 어떤 값이 중복됐는지와 로그인 ID 는 적지 않는다. 문구는 Owner 확인 전이다.
      - 발송은 최선 노력이다. 메일 서비스 호출의 전체 제한 시간(재시도 포함)은 1초이고, 실패해도 가입 응답의 상태와 본문은 바뀌지 않는다.
      - 가입 처리를 시작한 응답은 결과와 관계없이 최소 응답 시간(기본 1.5초)을 지킨다.
  - 인증 코드 요청·확인: 인증 코드 요청은 인증 전 계정에서만 SES 를 동기 호출하므로, 응답 시간으로 인증 전 로그인 ID 가 드러날 수 있었다. 출시 전 필수 수정으로 분류하여 platform-services #108 에 모든 분기의 최소 응답 시간 하한을 적용한다(구현 HEAD 59288d30256081c69c89cd907deccb55be3302c1, 이전 a7ca0e65. 기본 1500ms, 범위 1~10000ms, request·confirm 모든 분기 적용. 독립 검수·CI 진행 중, 미병합. DEV 측정 NOT_RUN). 인증 확인(`/confirm`)도 같다.
  - 하한을 넘는 지연은 여전히 차이가 날 수 있다. 출시 판정 전 DEV 에서 군별(인증 전·ACTIVE·없음) 응답 시간 분포를 측정한다(N≥30, 중앙값·p95). 군 사이 분리가 보이면 출시 판정은 BLOCKED 다.
  - 중복 안내 메일을 켤 때는 같은 응답 시간 조건을 먼저 만족해야 한다. [개정 제안 · RPL-621 · Proposed] 가입 경로에도 인증 코드 경로와 같은 최소 응답 시간을 적용한 뒤 안내 메일을 켠다. DEV 응답 시간 측정은 NOT_RUN 이며, 군 사이 분리가 보이면 출시 판정은 BLOCKED 라는 위 기준을 가입 경로에도 적용한다.
  - 발효(DEC-170, 2026-12-18): 10회·15분(900초) 잠금 유지. 재설정에 성공하면 그 계정의 횟수와 잠금을 0 으로 한다(부록 P.5). 잠금 악용 잔여 위험은 DEV 검증 단계에서 조건부 수용한다. 외부 Open Beta 공개 전 RPL-450 속도 제한 적용·검증이 필수다. 운영자 해제 권한은 비밀번호 해시 등 민감 데이터에 접근하지 않도록 최소화한다.
  - 잠금 악용(A22): 계정별 연속 실패 10회면 900초 잠금을 유지한다. 잠금은 계정 단위이며 현재 IP 단위 제한은 없다. API Gateway 속도 제한은 RPL-450(운영 세션) 적용 전이다. 로그인 ID 또는 이메일을 아는 제3자는 15분마다 10회 요청으로 그 계정을 계속 잠글 수 있다. 이메일 로그인(§3.10.b) 이후 전제는 이메일을 아는 제3자까지 넓어진다. 출시 시 알려진 위험이며 Owner 수용 결정 대상이다(§3.10.b 항목 3). 잠금 중 시도는 잠금을 연장하지 않는다.
  - 운영자 해제: 코드 변경 없이 별도 운영 권한으로 `ACCT#<accountId>/LOGINFAIL` 행을 조건부 UpdateItem 으로 0 으로 되돌린다(platform-services 런북). 삭제와 ANON 행 수정은 하지 않는다. 공격 출처를 차단한 뒤에만 의미가 있다.

- **[개정 RPL-627 · DEC-184 · 2026-12-22 Owner 승인 · 발효는 main 병합 때(DEC-179)] 비밀번호 로그인 실패 응답 통일.** 목적은 로그인 응답으로 계정의 존재나 상태를 알 수 없게 하는 것이다. 적용 대상은 `POST /api/v1/auth/dev-ai/session/login` 과 인증 메일 다시 받기, 장애 때의 인증 코드 확인이다. 발효 시점의 예외는 DEC-184 의 "Owner 승인된 DEV 시험 예외" 한 건이며, 그 기록의 dev 병합부터 만료까지만 효력이 있다.
  - **같은 응답(MUST).** 계정 없음, 이메일 미인증, 비밀번호 불일치, 이용 자격 없음은 모두 `401 {"error": "UNAUTHENTICATED"}` 하나로 답한다. 실패 제한(잠금) 중인 시도와, 비밀번호 확인 뒤 세션을 여는 단계의 계정·자격 거부도 같다. 상태 코드, 오류 코드, 본문, 헤더 구성이 같아야 한다. 요청마다 달라지는 값(시각, 요청 ID)만 예외다. 실패 응답에는 쿠키, 남은 횟수, 잠금 여부, `Retry-After` 를 넣지 않는다(MUST NOT).
  - **판정은 그대로(MUST).** 이용 자격이 없으면 지금처럼 세션을 열지 않는다(§3.10 발급 조건). 바뀌는 것은 밖으로 보이는 응답뿐이다. 이메일 인증을 마친 정상 계정의 로그인 성공 응답도 바꾸지 않는다.
  - **통일 대상이 아닌 응답.** 계정을 조회하기 전에 정해지는 응답은 그대로다: 400 `INVALID_REQUEST`(형식 위반), 403 `CSRF_INVALID`(Origin 불일치), 429 `RATE_LIMITED`(IP 단위, §11 개정 RPL-450). 저장소 장애 등 판정 불가는 503 `temporarily_unavailable` 이다. 계정 상태나 자격을 이유로 503 을 쓰지 않는다(MUST NOT).
  - **다른 경로의 403 은 유지(MUST).** refresh, 동의 발급·확정, 연결(Bridge)의 403 `DEV_AI_NOT_GRANTED` 와 Google 로그인의 `not_granted`(부록 L)는 바꾸지 않는다. 이 경로들은 세션, 토큰 또는 Google 로 본인이 확인된 뒤에만 그 응답을 준다.
  - **횟수 제한(MUST).** 401 로 답한 시도는 아래 두 예외를 빼고 실패 이유와 관계없이 같은 규칙으로 센다. 형식 위반(400), 빈 비밀번호와 길이 상한(72바이트) 초과는 횟수에 넣지 않는다. 빈 비밀번호와 길이 초과는 계정과 관계없이 같은 401 이다. 제한(잠금) 중인 시도는 횟수를 늘리거나 제한 시간을 연장하지 않는다. 503 으로 끝난 시도도 횟수에 남을 수 있다. 로그인 처리 중에는 세션을 발급한 뒤에만 되돌린다. 잠금 만료 뒤 첫 시도의 재집계와 운영자 해제는 기존 규칙대로다. 제한 값(10회·900초, DEC-170)은 바꾸지 않는다.
  - **로그(MUST).** 로그인 실패는 이유를 구분하지 않는 고정 코드 하나로 남긴다. 로그인 ID, 이메일, 비밀번호, 계정 식별자와 그 해시는 넣지 않는다(MUST NOT). 이유별 기록이 필요하면 접근 권한을 포함해 별도 승인을 받는다.
  - **응답 시간(MUST).** 실패 이유에 따라 응답 시간이 구분되지 않아야 한다. 맞추는 방법은 구현 PR 이 정한다. 가입을 열기 전에 DEV 에서 지정 시험 계정으로 군별(계정 없음, 미인증, 비밀번호 불일치, 이용 자격 없음, 제한 중) 분포를 측정한다. 기준은 위 DEC-170 규칙과 같다(군마다 N≥30, 중앙값·p95). 군 사이 분포가 갈리거나 측정하지 않았으면 출시 판정은 BLOCKED 다. 측정 중에도 공개 가입은 닫아 둔다.
  - **인증 메일 다시 받기(MUST).** 형식이 맞는 요청은 계정 없음, 미인증, 이미 인증됨, 재요청 제한 중, 발송 실패를 구분하지 않고 같은 `202 {"status": "accepted"}` 로 답한다. 가입 스위치가 꺼져 있으면 계정과 관계없이 모두 503 이다. 응답 시간에도 위 원칙과 최소 응답 시간 하한(DEC-170)을 적용한다. 발송 실패 로그에는 로그인 ID, 이메일, 계정 ID 원문을 남기지 않는다(MUST NOT). 장애 추적용으로 계정 ID 의 단방향 참조값 `accountRef`(기존 감사 로그와 같은 방식)만 허용한다. 이 예외는 로그인 실패 로그에 적용하지 않는다.
  - **인증 메일·코드 확인의 장애 응답(MUST, 작성자 제안).** 인증 메일 다시 받기와 코드 확인(`email-verification/request`·`confirm`)에 적용한다.
    - 먼저 확인: 형식이 맞는 요청마다 계정과 무관한 방법으로 두 경로가 쓰는 저장소(읽기·쓰기)와 인증 코드 키를 먼저 확인한다. 이 확인은 데이터를 남기지 않는다. 하나라도 쓸 수 없으면 모든 요청에 같은 503 `temporarily_unavailable` 로 답한다. 계정 유무가 정해지기 전인 로그인 ID 조회의 실패도 같은 503 이다.
    - 계정별 단계의 실패: 그 뒤의 단계만 실패하면 다시 받기는 202, 코드 확인은 400 `INVALID_REQUEST` 로 답한다. 먼저 확인하지 않은 의존이 이 단계에서 실패한 때도 같다. 끝까지 확인하지 못한 코드는 통과시키지 않는다(MUST NOT).
    - 저장 실패: 맞는 코드를 확인한 뒤 인증 결과의 저장만 실패하면 503 이다. 저장되지 않은 인증을 완료로 답하지 않는다(MUST NOT).
    - 로그: 위 실패는 고정 코드와 예외 종류만 남긴다. 예외 메시지, 식별자, 인증 코드는 넣지 않는다(MUST NOT). 메일 발송 실패 로그는 위 `accountRef` 규칙을 따른다.
  - **화면 문구(Owner 결정).** 로그인 401 의 문구는 "아이디·비밀번호가 맞지 않거나 이메일 인증이 완료되지 않았습니다." 하나다. 인증 메일 다시 받기 안내는 실패할 때마다 같은 모양으로 보인다. 이용 자격이 없다는 안내를 비밀번호 로그인 화면에 따로 띄우지 않는다.
  - **버리는 것.** 이용 자격이 회수된 사용자는 비밀번호 로그인 화면에서 이유를 알 수 없다. 이메일 인증 전에 제한 횟수만큼 시도한 사용자는 인증을 마쳐도 제한 시간이 끝나야 로그인할 수 있다. 저장소 장애 중의 시도도 횟수에 남아, 복구 뒤 최대 15분을 기다릴 수 있다. 계정별 단계 하나만 실패하면 접수 응답을 받아도 메일이 오지 않거나, 맞는 코드가 거절될 수 있다.
  - **시험(NOT_RUN).** (1) 위 실패 군의 상태 코드·본문·헤더가 같다. (2) 제한 횟수 전, 경계, 뒤에서 군별 응답과 횟수가 같다. 빈 비밀번호, 길이 초과, 제한 중인 시도는 횟수를 바꾸지 않고, 세션 발급 전에는 횟수가 초기화되지 않는다. (3) 인증을 마친 정상 계정은 로그인된다. 자격 없는 계정은 세션이 열리지 않는다. (4) refresh·동의·연결·Google 의 기존 403 과 `not_granted` 가 그대로다. (5) 인증 메일 다시 받기의 군별 응답이 같다. (6) 로그인 실패 로그에 이유와 식별자·해시가 없고, 인증 메일 발송 실패 로그에는 `accountRef` 외의 식별자가 없다. (7) DEV 응답 시간 측정. (8) 먼저 확인하는 저장소와 키의 장애마다 군별 응답이 같은 503 이고 남는 데이터가 없다. 계정별 단계의 장애마다 다시 받기는 202, 코드 확인은 400 이며 인증이 완료되지 않는다. 맞는 코드의 저장 실패는 503 이고 인증이 완료되지 않는다. 로그에는 고정 코드와 예외 종류만 있다.

### 3.10.b 이메일로 가입하고 이메일로 로그인하는 통일안 (RPL-673, 방향과 구현 승인, 발효 전, 2026-12-28)

> **상태.** Owner 확정(2026-12-28): "이메일로 통일 진행". 가입과 로그인을 이메일로 통일하고 로그인 서버와 화면 구현까지 진행하는 것을 승인한다. 발효 전이며 효력은 `main` 병합 뒤에만 생긴다. 병합, 서버 배포, 공개는 별도 승인이다. 저장 모델 안 A의 채택과 아래 "구현 판단"은 Main의 판단이며 Owner 결정이 아니다.

**제안.** 가입에서 아이디 입력을 없애고, 로그인 칸은 이메일 하나로 한다. 화면에는 이메일만 안내한다. 이용자가 정한 아이디로 가입한 기존 계정은 아이디 로그인을 계속 받는다.

**저장 모델(안 A, 채택).**
- 기존 항목을 그대로 쓴다. DB 이전은 없다. 새로 더하는 것은 가입 표식의 해시, 만료 시각, 서버가 만든 아이디라는 표시뿐이다.
- 이메일 소유는 기존 이메일 소유 기록(`EMAIL#`, `accountId`)이 원천이다. 인증 시각(`verifiedAt`)이 있어야 소유로 본다.
- 서버가 만든 내부 로그인 ID는 기존 로그인 ID 기록(`LOGIN#`)의 유일성 판정에만 쓴다. 유일성은 §3.10 의 가입 원자성과 J.5(로그인 ID 정규화)를 따른다.
- 내부 로그인 ID(MUST): 추측할 수 없는 무작위 값이다. 이메일이나 계정 번호에서 만들지 않는다. 기존 기록과 충돌하면 새 값으로 다시 시도한다. 응답, 메일, 화면, 로그에 내보내지 않는다(MUST NOT). 형식은 구현 PR이 정한다.
- 가입 표식의 해시와 만료 시각은 인증 완료 때 지우고, 인증하지 않은 가입은 부록 N.3 의 자동 삭제 때 함께 지운다(MUST).
- [개정 RPL-673] 이미 받은 이메일 가입은 그 뒤 서버의 처리방침 버전이 바뀌어도 인증을 마칠 수 있다. 인증 확인은 고지 버전을 다시 보지 않으며, 동의 기록은 가입 때 본 버전을 그대로 유지한다(MUST NOT 덮어쓰기).
- [제안 · 발효 전 · 구현 전 · RPL-673] 아이디 없이 이메일만 받는 가입은 처리방침 1.1 이 시행된 뒤에만 받는다. 판정과 응답은 부록 O.5 "처리방침의 시행일 목록"을 따른다.
- 서버가 아이디를 만들었다는 표시를 아이디 행(`LOGIN#`)에 둔다. 서버가 만든 아이디는 전환 단계와 관계없이 재설정 메일에 적지 않는다(MUST NOT). 재설정 메일의 아이디 줄은 아이디를 직접 정한 기존 이용자의 메일에는 유지하고, 이메일로 가입한 계정의 메일에서는 뺀다(2026-12-29 Owner 결정). 인증이 끝나면 표식의 해시와 만료 시각을 지우고, 표식 값이 없는 행에는 인증 완료 때 정리용 ttl을 넣는다.

비교한 다른 안(채택하지 않음): (B) 로그인 ID 기록과 내부 ID를 없애고 이메일 소유 기록만 쓴다. 기존 계정 전부를 옮겨야 해 DB 이전이 생긴다. (C) 이메일을 로그인 ID로 저장한다. 기존 값을 바꿔야 하고, 이메일을 바꾸는 기능이 생기면 키가 함께 바뀐다.

**가정 확인.** platform-services origin/dev(읽기만)에서 확인했다.
- 비밀번호 자격을 새로 만드는 곳은 가입뿐이다. 재설정은 기존 자격의 해시를 바꿔 쓴다.
- 가입은 이메일 소유 기록(`accountId`)을 같은 거래에서 쓰며, 이때 인증 시각은 없고 계정 상태는 `INACTIVE` 다.
- 인증 확인은 같은 거래에서 인증 시각을 쓰고 `INACTIVE` 를 `ACTIVE` 로 바꾼다.
- 따라서 `ACTIVE` 인 비밀번호 계정은 이메일 소유 기록과 인증 시각을 모두 가진다. 인증 전 계정은 `INACTIVE` 이므로 로그인되지 않는다.
- Google 로만 가입한 계정은 비밀번호 자격이 없어 이메일 로그인이 거부된다.
- DEV: Main 확인 보고에 따르면 이메일 로그인이 안 되는 사용 중 계정은 없었다.
- 운영: UNKNOWN. 가입 경로 밖(이전 데이터, 운영 도구)으로 만든 계정은 이 저장소에서 찾지 못했다. 구현 전에 운영 데이터로 확인한다.

**인증 대기 기간 설정.** 환경 변수 `PLATFORM_IDENTITY_DEVAIAUTH_PENDINGWINDOWSECONDS`(필수, 양의 정수)가 인증 대기 기간을 정한다. 코드에 기본값이 없다. 실제 값은 DEV·운영 모두 UNKNOWN이다. 기간이 지나면 그 이메일은 다시 쓸 수 있게 풀린다. 로그인 ID는 누가 만들었든 이때 풀리지 않고, 부록 N.3의 삭제 때 없어진다.

**가입 표식(MUST).** 이메일만으로는 인증 대기 계정을 활성화할 수 없다. 이메일 인증은 그 가입을 시작한 요청에서만 마칠 수 있다.
- 표식은 서버가 만든 로그인 ID 계정에 요구한다. 이용자가 정한 아이디로 가입한 기존 계정은 전환 규칙을 따른다.
- 가입 응답은 표식 원문을 한 번만 준다. 신규와 중복 가입의 응답 모양은 같다(중복 가입도 같은 모양으로 표식을 준다). 그 밖의 응답, 메일, 로그, 감사에는 원문을 남기지 않는다(MUST NOT).
- 응답 필드 이름은 `signupMarker` 로 한다(구현 판단).
- 표식은 같은 탭의 sessionStorage 에 둔다. 새로고침은 견디고, 인증을 마치거나 만료되면 지운다.
- 표식만으로는 인증되지 않는다. 메일로 받은 코드가 함께 있어야 한다.
- 서버는 표식 원문을 저장하지 않고 해시와 만료 시각만 둔다. 만료 시각은 인증 대기 기간을 넘지 않는다.
- 인증 코드 요청과 확인은 표식을 함께 받는다. 표식이 없거나 형식이 틀리면 400 이다. 형식이 맞으면 만료·불일치·중복 가입 모두 코드 요청은 202, 코드 확인은 400 으로 답한다. 응답 시간은 §3.10.a 규칙을 따른다.
- 이유: 가입한 사람이 직접 인증하게 한다.
- 한계: 다른 기기에서 인증을 이어갈 수 없다. 탭을 닫으면 표식이 사라지고, 다시 가입해야 한다.
- 이용자 안내(모든 이용자에게 같은 모양): "잠시 뒤 다시 가입해 주세요. 인증은 가입하던 화면에서 마쳐 주세요." 안내의 대기 시간은 인증 대기 기간 설정값과 같아야 한다.

**전환 규칙(MUST).**
- 이용자가 정한 아이디로 가입한 계정은 표식 없이 기존 아이디 방식으로도 인증할 수 있다.
- 서버가 아이디를 만든 계정은 표식으로만 인증한다.
- 아이디 방식 인증은 가입 화면이 바뀌고 인증 대기 기간이 모두 지난 뒤, 화면을 되돌릴 필요가 없음을 확인하고 끈다.

**로그인 판정(MUST).**
- 입력에 `@` 가 있으면 이메일 경로, 없으면 아이디 경로다. 입력은 서버가 정규화한다(가입·재설정과 같은 이메일 정규화 함수를 쓴다).
- 이메일 경로는 다음을 모두 만족할 때만 자격을 확인한다: 이메일 소유 기록에 인증 시각이 있다, 계정 상태가 `ACTIVE` 다, 비밀번호 자격이 있다, 소유 기록의 계정과 계정의 현재 이메일이 같다(비밀번호 재설정과 같은 판정). 하나라도 아니면 아이디 경로의 실패와 같은 401, 같은 문구로 답한다.
- 같은 이메일의 Google 계정과 자동으로 잇지 않는다(기존 규칙 유지).

**잠금(MUST).**
- 이메일 경로에서 이메일 소유 기록에 인증 시각이 있고, 계정의 현재 이메일과 같고, 비밀번호 자격이 있으면 계정 상태와 관계없이 계정 단위 잠금 카운터를 쓴다. 나머지(등록되지 않은 이메일, 조건 미충족)는 이메일별 익명 카운터를 쓴다. 로그인 허용은 계속 `ACTIVE` 일 때만이며, 실패 응답은 상태와 관계없이 같다.
- 아이디 경로는 계정 단위 잠금 기준을 그대로 쓴다. 이메일 실패와 아이디 실패는 같은 계정 카운터에 합쳐진다. 10회 15분 기준은 바꾸지 않는다.
- 정지(`SUSPENDED`)·탈퇴(`WITHDRAWN`) 상태도 위 기록이 남아 있는 동안은 계정 카운터로 센다. 탈퇴 처리로 가입 정보가 지워진 뒤에는 익명 카운터다.
- 계정 존재 여부, 틀린 이유, 필드 누락을 응답으로 구분하지 않는다. 없는 이메일, 인증 전 이메일, 비밀번호 없는 계정, 틀린 비밀번호는 같은 401, 같은 문구다.
- 응답 시간: §3.10.a 의 응답 시간 규칙(MUST)과 출시 전 군별 측정을 이메일 경로에도 적용한다. 측정 군에 다음을 더한다: 등록되지 않은 이메일, 인증 전 이메일, Google 전용 계정. 군 사이 분리가 보이면 출시 판정은 BLOCKED 다. 응답 시간을 맞추는 세부는 공개 문서에 적지 않는다.
- 위험(잠금 악용, §3.10.a 와 같은 위험을 넓힌 것): 가정하는 공격자는 로그인 ID 또는 이메일을 아는 제3자다. 이메일은 아이디보다 알려져 있을 가능성이 커서 이 전제가 넓어진다. 이 위험의 수용은 Owner 결정 항목이다.

**호환.**
- 아이디 로그인은 계속 받는다(기한 없음, Main 구현 판단).
- 이메일 소유 기록과 인증 시각이 있는 `ACTIVE` 계정은 이메일로 바로 로그인할 수 있다(위 가정 확인).
- 가입 화면에서 아이디 칸만 빠진다. 이미 가입한 이용자의 자격은 바뀌지 않는다.

**영향 범위.**

| 영역 | 바뀌는 것 | 바뀌지 않는 것 |
|---|---|---|
| 가입 | 아이디 입력 제거, 서버가 내부 로그인 ID 생성, 가입 표식 발급 | 약관, 연령 확인. [개정 RPL-673] 가입 요청에 `privacyNoticeVersion`(선택, 문자열)을 받는다. 가입 화면을 연 시점에 적용 중이던 처리방침 버전이며, 없으면 1.0으로 본다. 서버 설정과 다르면 409 `TERMS_CHANGED`로 아무것도 만들지 않는다 |
| 이메일 인증 | 서버가 만든 ID 계정은 표식 필수. 이용자가 정한 아이디 계정은 전환 기간 동안 아이디 방식 허용 | 코드 형식, 시도 횟수, 재발송 제한 |
| 로그인(웹) | 이메일 판정, 계정 기준 자격 확인, 잠금 규칙 | 401 문구(Owner 결정 항목 4 대기), 계정 상태 판정 |
| Claude 연결 로그인 | 위 로그인 경로를 쓴다 | 연결 확인 코드, 동의 판정 |
| 연결 해제 로그인 | 위와 같다 | 해제 절차(§10.2), 회수 기준 |
| 재설정 화면과 메일 | 서버가 만든 아이디는 메일에 적지 않는다. 직접 정한 아이디 이용자의 메일에는 아이디 줄을 유지한다(P.7) | 코드 발송, 재설정 절차 |
| 탈퇴 | 표식 해시와 만료 시각을 부록 N.2·N.3 의 가입 정보 행과 함께 지운다 | 삭제 순서와 기한 |
| 감사·로그 | 없음. 표식과 원문을 남기지 않는 규칙 유지 | 로그 항목 |
| 개인정보처리방침 | "아이디" 설명이 바뀔 수 있다. 바뀔 항목만 적는다 | 방침 전문 |

**배포 순서(MUST).** 서버 → 로그인 화면 → 재설정 메일 → 가입 화면 → 아이디 방식 인증 종료. 되돌리기는 역순이다.
1. 서버: 이메일 로그인, 표식 발급과 표식 검사를 추가한다. 아이디 방식 인증과 아이디 로그인은 그대로 받는다. 되돌리기: 이메일 로그인 경로만 끈다. 단 가입 화면이 이미 아이디를 뺐다면 이메일 로그인은 끄지 않는다(아래 되돌리기 규칙). [제안 · 발효 전 · RPL-673] 이메일 로그인과 이메일 가입에 별도 스위치를 두지 않는다. 되돌리기는 이전 서버 버전으로 한다. 처리방침 1.1 이 시행되지 않은 환경에는 이 서버를 먼저 배포하지 않는다(MUST NOT). 시행 전에 이메일만 받는 가입을 거부하는 서버 조건이 먼저 또는 같은 배포에 들어가면 배포할 수 있다.
2. 로그인 화면: 이메일 입력을 안내한다. 서버는 두 입력을 모두 받으므로 되돌려도 안전하다.
3. 재설정 메일: 서버가 만든 아이디는 적지 않고, 직접 정한 아이디 이용자에게는 아이디 줄을 유지한다. 바꾸기 전에 그 환경에서 이메일로 로그인할 수 없는 사용 중 비밀번호 계정이 0개인지 확인한다. 0개가 아니면 멈춘다.
4. 가입 화면: 아이디 칸을 제거하고 표식을 쓴다. 되돌리기: 가입 화면부터 되돌려 아이디 칸을 다시 보인다.
5. 아이디 방식 인증 종료: 가입 화면이 바뀌고 인증 대기 기간이 모두 지난 뒤, 화면을 되돌릴 필요가 없음을 확인하고 끈다.

**되돌리기 규칙(MUST).** 가입 화면에서 아이디를 뺀 뒤에는 이메일 로그인을 끄지 않는다. 되돌릴 때는 가입 화면부터 되돌린다. 아이디 방식 인증은 위 4단계의 되돌리기 필요가 없음을 확인한 뒤에만 끈다. [제안 · 발효 전 · RPL-673] 이메일 로그인만 따로 끄는 방법은 없다. 이전 서버 버전으로 되돌릴 때도 그 버전의 이메일 로그인은 켜져 있어야 한다(MUST). 그래서 이전 버전이 읽는 설정은 되돌릴 필요가 없어질 때까지 지우지 않는다. 신규 가입 중지, Google, 연결 해제 설정은 장애·보안 대응용으로 남긴다.

**구현 판단(Main, Owner 결정 아님).** 안 A 채택. 아이디 로그인은 기한 없이 계속 받는다. 내부 로그인 ID의 형식과 생성 방식은 구현 PR이 정한다.

**시험 기준(NOT_RUN).**
- 이메일 로그인 성공(인증된 `ACTIVE` 계정), 아이디 로그인 성공(기존 계정).
- 등록되지 않은 이메일, 인증 전 이메일, Google 전용 계정, 틀린 비밀번호, 현재 이메일과 다른 입력이 모두 같은 401, 같은 문구다.
- 가입 응답은 신규와 중복에서 같은 모양이다. 표식 원문은 가입 응답에서만 나오고, 그 밖의 응답, 메일, 로그, 감사에 없다. 저장은 해시다.
- 표식이 없거나 형식이 틀리면 400 이다. 형식이 맞고 만료·불일치·중복이면 코드 요청은 202, 코드 확인은 400 이다.
- 표식만으로는 인증되지 않는다. 메일 코드가 함께 있어야 한다. 표식이 만료되면 거부된다.
- 같은 탭에서 새로고침한 뒤에도 표식이 남고, 인증을 마치면 sessionStorage 에서 지워진다.
- 전환 중: 이용자가 정한 아이디 계정은 표식 없이 아이디 방식으로 인증된다. 서버가 만든 아이디 계정은 표식 없이 인증되지 않는다. 아이디 방식 인증을 끈 뒤에는 아이디 방식 인증이 거부된다.
- 내부 로그인 ID는 무작위이고, 기존 기록과 충돌하면 새 값으로 다시 시도한다.
- 이메일 실패와 아이디 실패가 한 계정 잠금에 합쳐진다. 잠금 중에는 두 경로 모두 막힌다.
- 등록되지 않은 식별자는 실제 계정의 잠금 카운터를 올리지 않는다.
- 측정 군(등록되지 않은 이메일, 인증 전 이메일, Google 전용 계정 포함)의 응답 시간 분포가 갈리지 않는다(DEV 측정, NOT_RUN).
- 서버가 만든 아이디는 재설정 메일에 없다. 직접 정한 아이디 이용자의 재설정 메일에는 아이디 줄이 있다.
- 로그에 이메일, 아이디, 비밀번호, 표식이 없다.

**Owner 결정 항목.**
1. 병합, 서버 배포, 공개는 별도 승인이다.
2. 개인정보처리방침의 "아이디" 설명을 언제 고칠지(방침 개정은 별도 승인).
3. 잠금 악용 위험 수용: 전제가 "이메일을 아는 제3자"로 넓어진다. 수용할지, 어떤 완화를 둘지.
4. 로그인 실패 문구 "아이디·비밀번호가 맞지 않거나 이메일 인증이 완료되지 않았습니다."를 이메일에 맞게 바꿀지.

**비공개로 다룰 사항(공개 문서에 쓰지 않음).** 응답 시간을 맞추는 세부와 더미 검증 방식, 계정 존재를 드러내지 않게 하는 장치의 세부, 정규화 함수의 세부 규칙, 실제 이메일과 계정 식별자.

### 3.11 Shared Identity 가입과 Beta 연동 (RPL-464, 계약 초안, 2026-12-14 착수 승인)

> **상태.** 계약 문서만 추가한다. 구현·병합·AWS Apply 는 범위 밖이며 기능은 OFF 다(3.11.8). 이 절은 Dev AI 이용 자격(§3.10)을 건드리지 않는다. MCP #452 (HEAD 6d649b9) 의 정의를 정본으로 쓴다. 아래 "추천안"과 "Owner 결정" 표시 항목은 Owner 확정 전까지 효력이 없다. **Owner 결정(2026-12-14, 외부 검수 R1 반영):** D-6 구분 승인, D-3 `ticket_expires_at` 추가와 Beta 의 δ 만료 안전 정책 적용 승인, `reserveSignup` 은 초대 소비 성공 이후에만 실행.

**해결할 문제.** Private Beta 신청자는 초대를 받은 뒤 Shared Identity 계정을 한 번만 만들어야 한다. 가입 요청이 중복되거나 중간에 끊기거나, 티켓 재발급과 가입이 동시에 일어나도 한 신청에 계정이 둘 생기거나 권한이 늘어나면 안 된다. 기존 Carelog 가입(`carelog_registration_operation`, `CarelogRegistrationStore`)의 "예약 → INACTIVE 계정 → 한 곳에서만 ACTIVE 전환" 패턴을 신청 단위로 일반화한다. 분산 락과 Saga 는 쓰지 않고 Aurora 한 행의 조건부 갱신만 쓴다.

#### 3.11.1 용어 (MCP #452 정의)

| 용어 | 정의 |
|---|---|
| `applicationId` | Beta 신청 1건의 식별자. 서버가 만든 32바이트 난수(base64url). 이메일·이름 등 개인정보에서 파생하지 않는다(MUST) |
| 초대 토큰 | 72시간, 1회용. 해시만 저장한다. 재발급하면 세대가 오른다. **Beta 소유이며 Identity 는 보지 않는다** |
| 가입 티켓 | 24시간, 1회용. `HttpOnly`·`Secure`·`SameSite=Lax` 쿠키로 전달한다. 서버는 해시만 저장한다. `applicationId` 와 결합되며 재발급하면 세대가 오른다 |
| 세대(`generation`) | 티켓 재발급 횟수. 권위 있는 값은 Identity `shared_signup.generation` 하나뿐이다. Beta 는 이 값을 따른다 |
| `identity.getSignupState(applicationId, ownerEmail)` | `none` / `not_started` / `in_progress` / `completed` / `unknown` 중 하나. `completed` 일 때만 `accountId` 를 함께 돌려준다(R1-M02, Beta #452 소비자 `signup-store.mjs:44-74`, `operator.mjs:119-141` 과 맞춘다. 이 세션에서는 해당 파일을 읽지 못했고 경로만 근거로 인용한다) |

#### 3.11.2 `shared_signup` 레코드 (Aurora, Identity 소유)

| 필드 | 규칙 |
|---|---|
| `application_id` | PK. 위 정의의 난수 |
| `account_id` | UNIQUE, 가입 시작 전에는 NULL. 신청 1건당 계정은 최대 1개(MUST) |
| `state` | `NOT_STARTED` / `IN_PROGRESS` / `COMPLETED` (CHECK 제약) |
| `generation` | 정수, 1부터. 단조 증가만 허용 |
| `ticket_hash` | 현재 세대 티켓의 해시(원문 저장 금지, MUST NOT). 비교는 상수 시간 |
| `owner_hmac` | 신청 소유권 결합값(R1-m02, D-5 승인 2026-12-14). `HMAC-SHA256(키, 정규화한 이메일)` 이다(3.11.7). 이메일 원문 저장 금지(MUST NOT). 행 생성 뒤 바꾸지 않는다(MUST). 소유권 결합에만 쓰고 인증 수단으로 쓰지 않는다(MUST NOT) |
| `created_at`, `updated_at` | 시각 |
| `ticket_expires_at` | **필수(D-3 승인 2026-12-14). 티켓 만료의 정본이다**(MUST). 24시간 만료의 유일한 판정 근거이며 `updated_at` 에서 파생하지 않는다. 재발급(3.11.4) 때만 바뀐다. 재시도에서 연장하지 않는다(MUST NOT) |

- 이 테이블은 Identity 가 소유한다. Beta·다른 서비스가 직접 읽거나 쓰면 MUST NOT 안 된다(§3.4 와 같은 원칙). 접근은 Identity 내부 API 로만 한다.
- 개인정보를 이 행에 넣지 않는다(`owner_hmac` 제외). 로그·오류 응답에 `ticket_hash`·티켓 원문·`applicationId` 와 개인정보를 함께 남기면 MUST NOT 안 된다.

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §3.11.2 저장소.** `shared_signup` 레코드는 Aurora 테이블이 아니라 `<env>-platform-identity` 의 `SIGNUP#<applicationId>` / `APP` 항목이다. 필드 의미(`account_id` 1:1, `state`, `generation`, `ticket_hash`, `owner_hmac`, `ticket_expires_at`)는 그대로다. Aurora CHECK·UNIQUE·V6 트리거 불변식은 조건식으로 옮긴다: `state` 역행 금지(조건 `state IN (:허용 이전 상태)`), `generation` 단조(조건 `generation = :readGen`, 쓰기 `:readGen + 1`), `account_id` 는 비어 있을 때만 설정(`attribute_not_exists(accountId)`), `owner_hmac` 생성 뒤 불변(생성 외 쓰기에서 갱신 금지). 가입 완료와 `SIGNUP#` 갱신은 같은 `TransactWriteItems` 에 넣는다(설계 §4.4). 유지되는 안전 계약: 상태 역행 금지, 신청 1건당 계정 최대 1개, 티켓 원문·이메일 원문 저장 금지, Identity 외 직접 접근 금지.

#### 3.11.3 멱등 가입

가입 시작은 조건부 갱신 한 번으로 한 번만 성공하게 한다.

```sql
UPDATE shared_signup
   SET state = 'IN_PROGRESS', account_id = :newAccountId, updated_at = now()
 WHERE application_id = :a AND state = 'NOT_STARTED'
   AND generation = :g AND ticket_hash = :h AND ticket_expires_at > :at + :delta;
```

- **만료 판정(MUST, R1-M03).** 판정식은 `ticket_expires_at > at + δ` 이다(Beta #452 `common.mjs` 와 같은 계약. 이 세션에서는 해당 파일을 읽지 못했고 경로만 근거로 인용한다). `:at` 은 판정 시각이고 `:delta` 는 만료 안전 여유다. 이 식은 **`NOT_STARTED` 에서 시작 조건으로만** 적용한다(F112-m01). `IN_PROGRESS` 의 같은 입력 복구와 `COMPLETED` 의 기존 결과 반환에는 적용하지 않는다(§3.11.7 상태별 검증). `δ = 30초` 는 **후보값**이며 Beta 의 기존 δ 만료 안전 정책(Owner 승인 2026-12-14)을 적용한다. 안전 상한이 증명되기 전에는 활성화하지 않는다(3.11.8).
- **시각 소스와 커밋 경계(구현·실측 대상, 미확인).** SQL `now()` 는 트랜잭션 시작 시각이다. 트랜잭션이 길어지거나 커밋이 늦으면 판정 시각과 커밋 시각 사이에 간격이 생긴다. 그래서 `:at` 을 어느 시계에서 어떻게 읽는지(DB 시각 vs 애플리케이션 시각), 판정 뒤 커밋까지의 최대 간격이 `δ` 안에 드는지를 구현 PR 이 정하고 실측한다(D-9, NOT_RUN). `δ` 가 이 간격과 시계 오차를 덮지 못하면 활성화 차단이다.
- 가입 시작 트랜잭션(Aurora 한 번)은 위 갱신, INACTIVE 계정과 자격 증명 생성을 함께 커밋한다. 갱신이 1행이면 이 요청이 승자다. 티켓은 이 시점에 소비된 것으로 본다(1회용).
- **0행이면** 쓰지 않고 현재 행을 다시 읽는다(MUST).
  - 같은 요청의 재시도(같은 `application_id`, 같은 `ticket_hash`, 같은 `generation`, Carelog `loadMatching` 처럼 계정에 저장된 자격 증명과 일치)이면 기존 결과(`IN_PROGRESS` 면 같은 `account_id`, `COMPLETED` 면 완료 결과)를 돌려준다. 새 계정을 만들지 않는다.
  - 입력이 다르거나 세대·해시가 다르면 충돌로 거절한다. 어떤 필드가 달랐는지는 응답에 담지 않는다.
  - 행이 없으면 가입을 거절한다(Beta 가 먼저 `reserveSignup` 하지 않은 신청).
- 승자 판정은 DB 행 하나가 한다. 분산 락·Saga·애플리케이션 메모리 락은 쓰지 않는다(MUST NOT). Carelog 의 advisory lock 은 이 흐름에 필요하지 않다. 조건부 갱신의 행 잠금이 같은 역할을 한다.

#### 3.11.4 티켓 재발급과 세대

- 재발급은 `state = NOT_STARTED` 일 때만 허용한다(MUST). `IN_PROGRESS`·`COMPLETED` 에서는 거절한다.

```sql
UPDATE shared_signup
   SET generation = generation + 1, ticket_hash = :newHash,
       ticket_expires_at = :newExpiry, updated_at = now()
 WHERE application_id = :a AND state = 'NOT_STARTED' AND generation = :g;
```

- 권위 있는 세대는 Identity 의 이 값 하나다. Beta 는 `reserveSignup` 응답의 세대를 그대로 따르고 자체 증가분을 따로 세지 않는다(MUST NOT).
- 가입과 재발급이 경쟁하면 두 갱신 모두 `state='NOT_STARTED' AND generation=:g` 를 조건으로 건다. 먼저 커밋한 쪽만 1행을 얻고 다른 쪽은 0행이다. 재발급이 이기면 가입은 낡은 세대(해시 불일치)로 0행이 되어 재조회 후 거절된다. 가입이 이기면 재발급은 상태 불일치로 거절된다. 이전 세대의 티켓은 항상 사용 불가다(MUST).
- 같은 재발급 요청의 재시도(같은 해시, 이미 올라간 세대)는 같은 결과(세대·해시·`ticket_expires_at`)를 돌려준다. 세대를 한 번 더 올리지 않고 만료를 연장하지 않는다(MUST).

#### 3.11.5 부분 실패 복구

- 계정은 `INACTIVE` 로 만든다(§3.3, O-6). `INACTIVE` 는 가입 대기이며 V2 접근은 거부된다.
- `IN_PROGRESS` 에서 어디서 끊겨도, 같은 `application_id` 로 다시 호출하면 **같은 `account_id` 로 이어서** 완료한다. 계정·자격 증명·권한이 추가로 생기면 MUST NOT 안 된다(`account_id` UNIQUE 와 `INACTIVE` 계정 재사용으로 막는다).
- 완료는 기존 `INACTIVE → ACTIVE` 전이 메서드 한 곳으로만 한다(§3.3 전이 표, §3.4). `shared_signup.state` 를 `COMPLETED` 로 바꾸는 갱신은 같은 Aurora 트랜잭션에서 `WHERE state='IN_PROGRESS' AND account_id=:id` 조건으로 한다. 이 메서드 밖에서 ACTIVE 를 쓰는 경로를 만들지 않는다(MUST NOT). DynamoDB `account_status` 사본 쓰기는 §3.3 O-6 결정 블록과 §3.5 의 기존 조건부 쓰기 순서를 그대로 따른다(이 절은 새 쓰기 경로를 추가하지 않는다).
- `devAiAccess` 는 이 흐름에서 읽지도 쓰지도 않는다(MUST NOT). 가입 완료는 Dev AI 자격을 열지 않는다(§3.5 쓰기 경로 (3), §3.10).
- 계정이 `INACTIVE` 이고 상태가 `IN_PROGRESS` 로 오래 남은 행은 경보 대상이다. 자동으로 삭제하거나 `NOT_STARTED` 로 되돌리지 않는다(MUST NOT). 되돌리는 절차는 운영 결정이다(3.11.9 미정).

#### 3.11.6 `identity.getSignupState(applicationId, ownerEmail)`

| 반환 | 조건 | 가입 진행 시 소비자 동작(MUST) | Owner 복구 시 소비자 동작(MUST) |
|---|---|---|---|
| `none` | 신청 소유권을 확인했고(아래) 행이 없음 | 가입을 시작하지 않는다. 초대 소비가 이미 끝났다면 같은 입력으로 `reserveSignup` 을 재시도해 예약을 확정한다(3.11.7). 초대는 되살리지 않는다 | 재발급 불가(세대가 없다). 같은 입력의 `reserveSignup` 재시도만 허용한다 |
| `not_started` | 행이 `NOT_STARTED` | **`resume_signup`**: 예약된 티켓이 유효(`ticket_expires_at > at + δ`)하고 브라우저가 티켓 쿠키를 갖고 있으면 가입을 이어 간다(3.11.3). 새 예약·새 세대를 만들지 않는다 | **재발급 허용**(이 상태에서만, `generation + 1`, 3.11.4). 티켓이 만료됐거나 쿠키를 잃었을 때의 복구 경로다. 원문 티켓은 Identity 에 없으므로 재전달은 불가능하고 재발급만 가능하다 |
| `in_progress` | 행이 `IN_PROGRESS` | 새 티켓을 발급하지 않는다. 같은 요청의 재시도만 같은 `account_id` 로 이어서 완료한다(3.11.3). 다른 입력은 거절 | 재발급 금지(MUST NOT). 장기 잔류 정리는 D-7 미정이며 자동 삭제·되돌림 금지 |
| `completed` | 행이 `COMPLETED` + `accountId` | 가입 호출을 하지 않는다. 기존 결과(`accountId`)를 멱등으로 돌려준다. 티켓 재전달 금지 | 재발급 금지(MUST NOT). 해당 없음 |
| `unknown` | 저장소 오류, 타임아웃, 판정 불가, 소유권 검증 실패·불가 (fail-closed, MUST) | 가입을 허용하지 않는다. 재조회하거나 거절한다 | 재발급 금지(상태를 모르면 쓰지 않는다). 재조회 뒤 위 표대로 |

- **소비자 규칙(MUST).** 소비자(Beta #452 `server/beta/signup-store.mjs`, `operator.mjs`, @38fb27b)는 5개 값을 모두 구분해야 한다. `not_started` 를 `none` 으로 합치거나 `unknown` 으로 떨어뜨리면 MUST NOT 안 된다. **이 세션에서는 해당 파일을 읽지 못했다**(저장소 이름을 찾을 수 없고 세션이 설정된 저장소 밖 API 를 허용하지 않았다, UNKNOWN). 따라서 아래 "#452 변경 목록"은 코드를 확인한 것이 아니라 이 계약이 소비자에게 요구하는 규칙이다.
- **#452 변경 목록(필요 시, MCP 쪽 Writer 구현, 미확인).** (1) `signup-store.mjs`: `getSignupState` 응답 해석에 `not_started` 를 추가하고 `none`/`unknown` 과 분리한다. (2) `signup-store.mjs`: `not_started` 를 `resume_signup` 으로 처리한다(만료 판정은 `expiresAt > at + δ`, `common.mjs` 와 같은 식). (3) `operator.mjs`: Owner 복구에서 재발급은 `not_started` 일 때만 호출하고 `in_progress`·`completed`·`unknown`·`none` 에서는 호출하지 않는다. (4) `reserveSignup` 호출 순서·재시도·응답 불명확 시 티켓 미전달(3.11.7). (5) 쿠키 유실·티켓 만료 시 재발급 안내.
- `unknown` 을 `none` 으로 취급하면 MUST NOT 안 된다. 소비자는 `unknown` 에서 가입을 허용하지 않고 재시도하거나 거절한다. `not_started` 와 `in_progress` 는 구분한다(D-6 승인). "구분할 소비자가 없다"는 이전 서술은 철회한다.
- `accountId` 는 `completed` 에서만 돌려준다. 그 외 상태에서는 노출하지 않는다(MUST).
- **소유권 검증(MUST, R1-m02).** 행이 없을 때 `none` 을 돌려주려면 먼저 호출자가 그 신청의 소유자임이 확인돼야 한다. 행이 없으면 저장된 `owner_hmac` 가 없어 대조할 수 없으므로, 소유권은 **호출 입력과 인증된 호출자 주체**로 확인한다(입력은 `ownerEmail` 이고, Identity 가 내부에서 `HMAC-SHA256(키, 정규화한 이메일)` 로 결합값을 계산한다. 호출자는 결합값을 직접 넘기지 않는다. 구현 platform-services #96 `SharedSignupInternalController` `state`). 확인할 수 없으면 `none` 이 아니라 `unknown` 이다(존재 여부를 드러내지 않는다). 행이 있으면 Identity 가 계산한 결합값을 저장된 `owner_hmac` 와 상수 시간으로 비교하고 불일치는 `unknown` 이다. `applicationId` 만 알아서는 상태를 읽을 수 없다. 호출자 서비스 자체의 인증은 3.11.9 D-2(승인됨)를 따른다.
- 읽기 전용이며 어떤 상태도 바꾸지 않는다.

#### 3.11.7 Beta 티켓 전달

**추천안 (Owner 결정 대상, D-1).** Identity 가 가입 티켓의 검증 주체이고, Identity 는 Beta 를 호출하지 않는다.

1. 처리 순서(MUST, R1-M01, Owner 결정 2026-12-14):
   1. Beta 가 초대 소비 CAS 를 성공시키고 가입 티켓을 생성한다.
   2. Beta 서버가 Identity 내부 API `reserveSignup(applicationId, ownerEmail, ticketHash, ticketExpiresAt, generation)` 을 호출해 세대를 확정한다. Identity 는 `shared_signup` 행을 `NOT_STARTED` 로 만들거나 갱신한다.
   3. 예약이 확정된 뒤에만 가입 티켓을 브라우저에 전달한다(`HttpOnly` 쿠키).
   4. **서버 중계(2026-12-16 Owner 설계 방향 승인).** 브라우저는 Beta 서버에 쿠키를 보내고, Beta 서버가 쿠키 원문을 받아 Identity 내부 가입 API 요청 본문으로만 전달한다. Identity 가 가입을 처리한다(3.11.3, 3.11.5). 브라우저가 Identity 에 쿠키를 직접 제시하지 않는다(MUST NOT). Identity 는 Beta 를 호출하지 않는다(5번).
2. 지켜야 할 조건(MUST).
   - 초대 소비가 확정되기 전에는 `reserveSignup` 을 호출하지 않는다.
   - `reserveSignup` 이 실패하거나 응답이 유실돼도 **초대를 되살리지 않는다.** 이 경우 티켓은 전달하지 않고, 같은 예약을 재시도하거나 재발급(3.11.4)으로 복구한다.
   - 같은 예약(같은 `applicationId`·`ticketHash`·`ticketExpiresAt`·`ownerEmail`)을 재시도하면 기존 세대·해시·만료를 그대로 돌려준다. 만료를 연장하지 않는다(MUST NOT).
   - 예약 확정이 불명확하면(응답 유실, 타임아웃, 읽기 불가) 성공을 반환하지 않는다. Beta 는 그 상태에서 티켓을 전달하지 않는다. 확정 여부는 같은 입력의 재호출로 재조회한다.
3. `generation` 은 Beta 가 알고 있는 직전 세대(신규는 0)이며 Identity 가 조건 `generation=:g` 로 대조해 +1 한다(3.11.4). 응답의 세대가 정본이다.
4. **입력 계약(R1-m02, D-5 승인 2026-12-14 Owner).** `reserveSignup` 의 입력은 `ownerEmail` 이다. Identity 가 정규화한 이메일로 `owner_hmac = HMAC-SHA256(키, 정규화한 이메일)` 를 계산해 저장한다(이메일 원문은 저장하지 않는다, MUST NOT). HMAC 은 Identity 만 계산하고, 키는 Beta 와 공유하지 않는다(MUST NOT). 이 값은 소유권 결합에만 쓰고 인증 수단으로 쓰지 않는다(MUST NOT). `ticketHash` 는 SHA-256 의 소문자 hex 이며 입력은 티켓 원문의 utf8 바이트다. `ticketExpiresAt` 은 Beta 가 티켓 발급 시 정한 만료(24시간 이내)이며 Identity 가 `ticket_expires_at` 으로 저장한다. Identity 는 24시간을 넘는 값을 거절한다(MUST).
5. Identity 는 **자기 행의** `ticket_hash`, `generation`, `ticket_expires_at` 만 대조한다. Identity 가 Beta API 를 호출하는 일은 없다(MUST NOT).
6. `reserveSignup` 은 `IN_PROGRESS`·`COMPLETED` 행에 대해 거절한다.
7. **가입 중계 조건(MUST, 2026-12-16 Owner 승인 설계 방향, RPL-464).**
   - **티켓 노출 금지(MUST NOT).** 가입 티켓 원문은 URL·쿼리스트링, FE JS 접근 가능 영역, 응답 본문, `localStorage`·`sessionStorage` 에 싣지 않는다. 로그·저장·캐시·메트릭에도 남기지 않는다.
   - **가입 엔드포인트(D-2).** Identity 는 start 와 complete 를 한 요청에서 묶은 멱등 가입 엔드포인트 1개만 Beta 에 허용한다. 이 요청 안에서 3.11.3 시작 검증을 먼저 하고, 통과한 경우에만 3.11.5 완료를 실행한다. complete 단독 엔드포인트는 노출하지 않는다(MUST NOT). 이 엔드포인트의 허용 범위는 가입 전용 최소권한이다(D-2).
   - **소유권·티켓·만료·세대·중복 가입 검증 유지(상태별, MUST, F112-m01).**
     - `NOT_STARTED`: 전체 시작 검증(티켓 해시·세대·`owner_hmac`·`ticket_expires_at > :at + :delta`·중복 가입)을 모두 통과한 경우에만 완료를 실행한다. 하나라도 실패하면 완료하지 않는다.
     - `IN_PROGRESS`: 같은 입력(같은 `application_id`·`ticket_hash`·`generation`·`owner_hmac`)이면 같은 `account_id` 로 이어서 완료한다(3.11.3 복구). 만료 조건으로 복구를 막지 않으며, 만료를 연장하지도 않는다. 다른 입력은 거절한다.
     - `COMPLETED`: 기존 결과만 돌려준다. 신규 가입이나 티켓 발급을 하지 않는다.
     - §3.11.3 조건과 §3.11.5 전이 조건은 그대로 유지한다.
   - **비밀번호 중계(MUST).** Beta 는 가입 폼의 비밀번호를 TLS 내부 호출로 Identity 가입 API 요청 본문에만 전달한다. Beta 는 비밀번호와 티켓을 저장·로그·오류 응답·메트릭·캐시에 남기지 않는다(MUST NOT). 요청 본문 로깅을 금지한다(MUST). 가입 응답에는 `Cache-Control: no-store` 를 붙인다(MUST). Identity 의 기존 비밀번호 검증 규칙은 바꾸지 않는다.
   - **쿠키 삭제와 응답 유실 복구(MUST).** 가입 완료 또는 `completed` 판정 응답에는 `beta_signup_ticket; Path=/beta; Max-Age=0` 삭제 `Set-Cookie` 를 싣는다. 응답이 유실되면 같은 입력 재시도는 3.11.3 멱등 규칙으로 같은 결과를 돌려준다(`IN_PROGRESS` 면 같은 `account_id`, `COMPLETED` 면 완료 결과). 삭제 쿠키가 유실돼도 소비된 티켓은 재사용할 수 없다(MUST). `COMPLETED` 에서 티켓을 다시 전달하지 않는다(3.11.6).

**D-5 승인됨(2026-12-14 Owner).** 후보 (나) 키 있는 이메일 해시를 채택한다. 후보 (가) `sub` 는 가입 전 신청자에게 없어 쓸 수 없고, (다) 키 없는 SHA-256 은 사전 대입에 약해 채택하지 않는다. 키 보관·회전은 운영 세션 결정이다.

**대안 (Identity 가 Beta API 로 티켓을 검증).** Beta 가 티켓 상태의 단일 소유자로 남고, Identity 는 가입 시점에 Beta 에 티켓 유효성을 묻는다.

| 비교 | 추천안(Identity 가 해시 대조) | 대안(Identity 가 Beta 를 호출) |
|---|---|---|
| 의존 방향 | Beta → Identity 단방향 | Beta ↔ Identity 양방향, 순환 의존 |
| 가용성 | Identity 의 가입 상태 판정은 Beta 에 의존하지 않는다. 단 서버 중계 구조에서는 Beta 장애가 가입 요청 자체를 막는다(숨은 비용) | Beta 장애·콜드 스타트가 가입 실패로 이어진다 |
| 세대 권위 | Identity 하나 | Beta 와 Identity 에 나뉘어 불일치 위험(§3.11.4 경쟁 조건을 DB 로 닫기 어렵다) |
| 경쟁 처리 | DB 조건부 갱신 한 번 | 두 서비스에 걸친 확인 후 소비. 분산 조율이 필요해 Saga/락 금지 원칙과 충돌 |
| 비용 | Identity 에 행·API 추가, 두 곳(Beta·Identity)에 해시 중복 보관 | Identity 변경은 적으나 Beta 에 검증 API 와 가용성 부담 |

**`purpose = beta_signup` Handoff 패턴 검토 (2026-12-14, Owner 지시). 결론: 쓸 수 없다. 위 추천안(`reserveSignup`)을 유지한다.** 근거는 계약 원문과 실제 IAM 파일이다.

- 방향이 다르다. 기존 Handoff 는 Core 가 `PutItem` 하고 OAuth Lambda 가 consume 한다(§10.3, `core-dynamodb-iam.tf:26-32`, `lambda-dynamodb-iam.tf:72-79`). 가입은 Beta 가 쓰고 Identity(Aurora)가 소비한다. 소비자인 Core·Identity 는 handoff 테이블에 `UpdateItem`·`GetItem` 이 없고, 생산자인 Beta 는 `PutItem` 권한이 없다. 쓰려면 IAM 변경 2건 이상이 필요하고 계약 시험(`contract.tftest.hcl:1118`, `:1235` Core PutItem 한정, `:1346` Lambda Action 고정)을 바꿔야 한다. 지시 범위(IAM 수정 없음)와 맞지 않는다.
- 소비자가 Lambda 가 아니다. OAuth Lambda 는 Identity·Core·Aurora 에 접근하지 않는다(§10.4). `shared_signup` 은 Aurora 에 있으므로 Lambda 가 가입 소비를 맡을 수 없다.
- 수명과 의미가 다르다. Handoff 는 60초 1회용(`ttl = createdAt + 60 + O-2`, 소비 레코드 삭제)이고 가입 티켓은 24시간이며 재발급·세대·`IN_PROGRESS` 재시도(멱등)가 필요하다. 소비 뒤 레코드가 사라지는 Handoff 로는 "같은 요청의 재시도는 기존 결과를 돌려준다"를 만족할 수 없다.
- 세대 권위가 둘로 갈린다(위 비교표의 대안과 같은 문제).
- 따라서 `beta_signup` 은 §10.2.b 의 `purpose` 값 목록에 **예약값(미사용)** 으로만 남기고, 어떤 consume 도 이 값을 받지 않는다(MUST). 사용하려면 Owner 승인과 별도 계약이 필요하다.

- 버리는 것(추천안): 티켓 상태의 단일 보관. 숨은 비용: Beta 와 Identity 가 모두 해시를 가지므로 Beta 는 Identity 응답 세대를 따르는 규칙을 어기지 않게 해야 한다.
- **서버 간 호출 인증은 D-2 승인(§3.11.9)을 따른다.** 이 계약은 새 인증 체계를 만들지 않는다. D-2 승인(§3.11.9)에 따른 서비스 인증과 Gateway 차단 없이는 `reserveSignup`·`getSignupState` 를 외부에 열지 않는다(MUST).

#### 3.11.8 활성화 조건

- 기능은 OFF 가 기본이다(MUST). 스위치 이름과 위치는 구현 PR 이 정한다(§H.4 의 기존 스위치 방식을 따른다).
- 구현, 시험, 아래 미정·UNKNOWN 해소, 실측(동시성 경쟁·부분 실패 재현, δ 안전 상한과 커밋 경계 간격) 전에는 켜지 않는다(MUST). `δ = 30초` 는 후보값이고 안전 상한이 증명되기 전에는 활성화하지 않는다. 활성화는 별도 Owner 승인이다.
- 이 절이 추가하는 것은 계약 문구뿐이다. 코드·마이그레이션·IAM·인프라 변경은 이 PR 에 없다.
- 시험 조건(구현 PR 이 만든다): 같은 신청 동시 가입 2건에서 계정 1개, 재발급과 가입 경쟁에서 한쪽만 성공, 각 단계 강제 중단 뒤 재호출이 같은 `account_id` 로 완료, `unknown` 이 `none` 으로 새지 않음, `devAiAccess` 불변.

#### 3.11.9 Owner 결정 항목과 미정·UNKNOWN

| # | 구분 | 항목 | 추천·상태 |
|---|---|---|---|
| D-1 | Owner 결정 | Beta 티켓 전달 방식(3.11.7) | 추천: Beta 가 초대 소비 뒤 `reserveSignup` 으로 행을 만들고 Identity 가 자기 행만 대조. 순서는 3.11.7 로 고정(Owner 2026-12-14) |
| D-2 | **승인됨(2026-12-14 Owner)** | Beta → Identity, 소비자 → Identity 서버 간 호출 인증 | 승인. 새 체계를 만들지 않고 기존 내부 인증(서비스 ID·Secret 헤더 패턴)을 재사용한다. 헤더는 `X-Service-Id`·`X-Service-Secret` 이다(platform-services `BetaServiceAuthenticationFilter`, 근거: https://github.com/ranikun-labs/platform-services/pull/96). 서비스 ID 는 `platform-beta` 이다. Beta 전용 자격증명을 쓰고 이 API 만 허용한다(최소권한, MUST). 사용자·Gateway 신원 헤더가 함께 오거나 서비스 헤더가 없음·중복·불일치이면 403 으로 거절한다. Gateway 는 공개 경로에서 `/api/v1/internal/**` 을 차단한다(MUST). **가입 엔드포인트 1개 추가(2026-12-16 Owner 설계 방향 승인):** start 와 complete 를 한 요청에서 묶은 멱등 엔드포인트만 `platform-beta` 에 허용한다. 가입 전용 최소권한이다(MUST). complete 단독 엔드포인트는 노출하지 않는다(MUST NOT). Gateway 차단과 403 규칙은 그대로 유지한다 |
| D-3 | **승인됨(2026-12-14)** | `ticket_expires_at` 추가와 Beta δ 만료 안전 정책 적용 | 승인. δ=30초는 후보값, 상한 증명 전 활성화 금지 |
| D-4 | **종결(2026-12-16 Owner 설계 방향 승인): 서버 중계로 대체** | 쿠키 도메인 관계. Beta 가 심은 `SameSite=Lax` 쿠키를 Identity 가입 화면이 받을 수 있는 same-site 인지 | 서버 중계(3.11.7 1단계 4)로 브라우저가 Identity 에 쿠키를 제시하지 않으므로 Identity 가입 화면의 same-site 는 전제가 아니다. 다만 **FE Origin 과 Beta API Origin 의 same-site 여부는 실제 브라우저 검증 전까지 UNKNOWN/NOT_RUN** 이다. 실측 완료로 기록하지 않는다(MUST NOT) |
| D-5 | **승인됨(2026-12-14 Owner)** | 소유권 결합값(3.11.7) | 승인. 컬럼 `owner_hmac` = `HMAC-SHA256(키, 정규화한 이메일)`, `reserveSignup` 입력은 `ownerEmail`. HMAC 은 Identity 만 계산하고 키는 Beta 와 공유하지 않는다. 소유권 결합에만 쓰고 인증 수단으로 쓰지 않는다. 키 보관·회전은 운영 세션 결정 |
| D-6 | **승인됨(2026-12-14)** | `getSignupState` 에서 `not_started` 와 `in_progress` 를 구분 | 승인(R1-M02) |
| D-7 | UNKNOWN | `IN_PROGRESS` 장기 잔류 행의 운영 정리 절차(재시작·폐기) | 미정. 자동 삭제 금지만 확정 |
| D-8 | UNKNOWN | `shared_signup` 마이그레이션 번호·스키마 위치, Carelog `carelog_registration_operation` 과의 통합 여부 | 구현 PR 이 확인 |
| D-9 | UNKNOWN | 티켓·초대 토큰 시계 기준(Identity·Beta 시계 차이), `:at` 의 시계 소스, 판정과 커밋 사이 간격, δ 안전 상한. O-2(10초)를 적용할지 | 미정, NOT_RUN |
| D-10 | 실측 | 동시 가입·재발급 경쟁, 부분 실패 재호출의 실제 동작 | NOT_RUN |

**근거:** MCP #452 (HEAD 6d649b9) 정의, §3.3(INACTIVE·전이 표), §3.4, §3.5(경로 (3)), §3.10, platform-services `V3__carelog_registration_operation.sql` 와 `CarelogRegistrationStore`(예약 → 보류 계정 → 단일 활성화 메서드 패턴). Jira: RPL-464.

---

## 4. Refresh 회전 (MCP)

### 4.1 저장

- refresh 토큰은 MUST 불투명한 값이며 암호학적 난수 128비트 이상의 엔트로피를 가진다(JWT 가 아니다).
- 저장은 MUST 해시만 한다. 해시 알고리즘 SHA-256 은 작성자 제안(확정 아님)이다. 원문은 MUST NOT 저장·로그에 남긴다.
- 레코드는 최소한 해시, family(grant) 식별자, 소비 여부, 발급 시각, family 생성 시각, 유휴 만료 시각, 절대 만료 시각을 가진다.

### 4.2 수명 (시각으로 판정)

| 항목 | 값 | 근거 |
|---|---|---|
| MCP access | 30분 | V2 통합 설계 §8 |
| MCP refresh 유휴 | 30일 | 같은 곳 |
| MCP refresh family 절대 | 90일 | 같은 곳 |

- 만료는 MUST 저장된 시각을 서버 시계와 비교해 판정한다. DynamoDB TTL 삭제는 지연될 수 있으므로 만료 판정의 근거로 MUST NOT 쓴다. TTL 은 저장소 정리 용도로만 쓴다.
- 유휴 만료는 회전할 때마다 갱신하고, 절대 만료는 family 생성 시각에서 고정되며 회전해도 늘어나지 않는다.

### 4.3 회전 알고리즘

1. 제출된 refresh 의 해시로 레코드를 조회한다. 없으면 `invalid_grant`.
2. 레코드의 family 가 폐기됐거나 유휴·절대 만료를 넘었으면 `invalid_grant`. family 생성 시각이 `mcpRevokedAfter` 이하이면 MUST 거부하고 family 를 폐기한다(§3.5).
3. `account_status` 를 MUST 조회한다. `ACTIVE` 가 아니거나 `devAiAccess` 가 `"GRANTED"` 가 아니면(또는 조회 실패 시 503) 거부하고, 차단 상태라면 grant 를 폐기한다(§3.10 판정식).
4. 이미 소비된 토큰이 다시 제출되면(재사용) MUST family 전체를 폐기하고 `invalid_grant` 를 반환한다. 단, 아직 소비되지 않은 제시 RT 가 §10.2.d 폐기 의도(`revokeRequested`)나 사슬 표식 아래에 있다고 판별된 경우에만 이 단계가 아니며 `invalid_grant` 만 반환하고 grant 를 폐기하지 않는다. 판별 불가인 `TransactionConflict`(소비 항목·폐기 의도·사슬 표식 중 어느 충돌인지 재조회로도 정해지지 않은 경우)는 이 단계의 예외가 아니며 6단계의 재조회와 503 규칙을 따른다. 이 경우에도 grant 를 폐기하지 않는다. 이미 소비된 RT 의 재제시는 폐기 의도·표식 유무와 무관하게 이 단계(재사용 탐지, grant 폐기)를 따른다.
5. 새 refresh 를 발급하고 이전 refresh 를 소비 처리하는 쓰기는 MUST DynamoDB 조건부 쓰기(`TransactWriteItems`, 조건: 아직 소비되지 않음 **그리고 family 미폐기 그리고 해당 사슬 `RevokedChain` 표식 없음**)으로 한 번에 수행한다. 표식이 있으면 이 쓰기는 거부(`invalid_grant`)다.
6. 조건부 consume 에서 진 요청(동시 요청의 패자)은 MUST NOT 예외로만 끝낸다. 반드시 grant 를 폐기하는 경로를 직접 호출하고 `invalid_grant` 를 반환한다. 단 아직 소비되지 않은 RT 에 대한 표식 조건(5단계) 실패, 폐기 진행 중(`revokeRequested`) 상태는 consume 패자가 아니다. 제시 RT 의 폐기 의도나 사슬 표식이 판별된 경우에는 `invalid_grant` 만 반환하고 grant 를 폐기하지 않는다. §10.2.d 확정 트랜잭션과의 충돌이 판별 불가인 경우(재조회로도 소비 기록, 폐기 의도, 사슬 표식 중 어느 것도 보이지 않는 `TransactionConflict` 로 진행 중인 충돌)에는 consume 패자로 보지 않는다. 짧게 재조회해 상대가 확정되면 그 결과에 따르고(소비 기록이면 재사용 탐지, 의도나 표식이면 `invalid_grant` 만), 끝내 판별하지 못하면 토큰을 발급하지 않고 재시도 가능한 503(`temporarily_unavailable`)을 반환하며 Grant 를 폐기하지 않는다. 이 경로에서는 트랜잭션이 취소되어 아무 쓰기도 남지 않는다. 재시도에서 소비 기록이 보이면 재사용 탐지를 적용한다. 재조회 횟수와 간격은 구현 세부사항이다. 그 밖의 조건 실패(`ConditionalCheckFailed` 등, 소비 조건 실패 포함)는 기존 패자 규칙(Grant 폐기)을 따른다. (spike 조건 2: 라이브러리는 consumed 확인과 consume 사이에 `await` 가 있어 check-then-act 경쟁이 있고, 조건부 쓰기 실패가 예외로만 끝나 grant 폐기 경로를 타지 않는다.)
7. 새 토큰 발급이 실패(발급·저장 실패 등)하면 MUST NOT 이전 토큰이 소비된 채로 클라이언트에 후속 토큰이 없는 상태를 만든다. 토큰 값을 먼저 만들고 저장은 5단계 쓰기에서 한 번에 수행하는 순서가 라이브러리 구조에서 가능한지는 스테이징에서 확인한다(§12 U-6). 불가능하면 실패 시 클라이언트는 재로그인이 필요하며, 이 저하를 구현 PR 에 명시한다.

### 4.4 grace 없음 (DEC-105)

- 회전에 grace(이전 토큰을 잠시 더 허용하는 유예)를 MUST NOT 두지 않는다.
- 결과: 같은 토큰으로 두 요청이 동시에 오면 한 요청이 이기고 다른 요청은 family 폐기를 일으킨다(두 탭·재시도 겹침 포함). 클라이언트는 재로그인이 필요하다. 이 비용을 받아들이는 결정이다.
- 응답이 유실돼 클라이언트가 새 refresh 를 받지 못하고 이전 토큰으로 재시도하면 재사용으로 판정돼 family 가 폐기된다. 같은 이유로 받아들인다(§14).

### 4.5 소비된 토큰 기록 보존

- 소비된 refresh 레코드는 MUST family 의 절대 수명(90일) 이상 보존한다. 그 전에 지우면 재사용 탐지가 사라진다.
- 보존 기간 계산의 기준은 family 생성 시각이다. 삭제 시점은 절대 만료 시각에 §14 시계 오차 허용값(**O-2**)을 더한 시각 이후여야 한다.

### 4.6 라이브러리 설정 고정 (spike 조건 1)

- `oidc-provider` 는 MUST 정확한 버전으로 고정한다(범위 지정자 `^`·`~` 금지). 고정 버전은 9.16.1 로 일치시킨다(실측 버전, RPL-448 실측 보고 2026-12-09). 고정 전에 spike 항목(refresh 재사용 탐지 등)을 해당 버전으로 재실행해 통과해야 한다. 이전 초안의 9.15.1 후보와 '9.16.1 공개 1일차 보류' 문구는 실측 결과로 대체한다.
- `rotateRefreshToken: true` 를 MUST 명시한다(confidential client 에서 명시하지 않으면 회전하지 않는다).
- CIMD(`features.clientIdMetadataDocument`, ack `draft-03`)는 플래그 존재만 확인했고 실제 fetch 는 NOT_RUN 이다. CIMD 사용은 허용 목록과 SSRF 가드를 MUST 갖춘다(V2 통합 설계 §4(3)). [제안 · 발효 전 · 기본 꺼짐 · RPL-605] 공식 앱 두 개는 아래 "공식 앱의 고정 등록"을 따르며 라이브러리의 CIMD 기능은 꺼 둔다.
- Node 최소 버전은 UNKNOWN 이다.

**근거:** DEC-105. spike(RPL-448) 조건 1·2. 지적 MINOR(grace 미정의), MINOR(소비 토큰 보존기간 없음), 기존 코드 항목(refresh 평문·재사용 탐지 없음 — 제품 쪽, §15).

### 4.7 MCP Opaque Access Token (RPL-448, Owner 승인 2026-12-09)

**목적.** MCP access 토큰을 JWT 가 아니라 서버가 저장하고 요청마다 조회하는 불투명 값으로 바꾼다. 서명 키와 JWT 검증 경로를 없애고, 폐기와 계정 상태 반영을 저장소 조회 한 곳으로 모은다. 승인 범위는 MCP access 토큰뿐이다. 제품 HMAC 토큰, Snapshot 토큰·키, refresh(§4.1–§4.5) 계약은 바꾸지 않는다.

**원문과 저장 (MUST).**
- MCP access 토큰 원문은 암호학적 난수 256비트 이상이다.
- 원문(access·refresh)은 저장하지 않고 로그에 출력하지 않는다.
- 저장 키는 SHA-256(원문)이다. 어댑터의 저장·조회·consume·폐기는 모두 해시 키로 한다. 원문으로 조회하는 경로는 MUST NOT 둔다.

**jti·원문 (MUST).** oidc-provider 가 만드는 payload `jti`(access·refresh, authorization code 포함)는 저장 전에 제거하거나 해시로 치환한다. 어댑터 `find` 는 해시 키로 조회한 뒤 호출 인자의 원문을 복원해 반환하며, 레코드에 원문을 저장하지 않는다. DynamoDB item 전체에 원문이 없음을 검사하는 테스트를 둔다(§12 U-12).

**레코드 필드 (MUST).** `kind`(= `mcp-access`), `accountId`, `clientId`, `grantId`, `resource`(aud, MCP 리소스 식별자), `scope`, `issuedAt`(서버 시계), `expiresAt`(서버 시계).

**검증 순서 (MCP 리소스 서버, 요청마다 MUST).**
1. 토큰 레코드를 해시 키로 ConsistentRead 조회한다. 없으면 401.
2. `kind = mcp-access`, `resource` = 자기 식별자, `scope` 충족, `expiresAt > 서버 시계` 를 확인한다. 토큰 레코드에 폐기 표시가 있으면 401 이다. 만료는 서버 시계로만 판정하며, DynamoDB TTL 삭제 여부로 판정하지 MUST NOT 한다.
   - [제안 · 발효 전 · 기본 꺼짐 · RPL-633] 문서 도구가 요구하는 권한과 스위치 확인은 부록 T.4 를 더한다.
3. `grant` 레코드를 ConsistentRead 로 조회한다. 존재하고 폐기되지 않았으며, `clientId`·`accountId` 가 토큰 레코드와 일치하고, grant 의 `expiresAt > 서버 시계` 여야 한다(TTL 삭제 여부로 판정하지 MUST NOT 한다).
4. `account_status` 를 ConsistentRead 로 조회한다. 값이 `ACTIVE` 이고 `devAiAccess` 가 `"GRANTED"` 이며 `issuedAt > mcpRevokedAfter` 여야 한다(§3.5, §3.10).
- 초기 구조에서 요청당 조회 3회(토큰·grant·account_status)를 허용한다. 실측 전 캐시나 비정규화(토큰 상태를 다른 항목에 복사)는 MUST NOT 한다.
- 조회 실패·타임아웃·스로틀은 503 으로 fail-closed 한다(§3.8, §14 공통 원칙). "없음"으로 간주하지 않는다.

**폐기 (MUST).**
- grant 가 폐기되면 그 뒤의 새 MCP 요청은 검증 3단계에서 거부된다.
- grant 폐기 시 같은 `grantId` 를 가진 access·refresh 레코드도 폐기한다(폐기 표시 또는 삭제). 3단계 검사가 있으므로 access 레코드 정리가 늦어져도 새 요청은 거부된다.
- 계정 차단에 따른 MCP 폐기는 `mcpRevokedAfter`(§3.5)가 맡는다. 해제 뒤에도 차단 이전에 발급된 것은 되살아나지 않는다.
- 사용자 연결 해제(accountId+clientId)는 그 family 의 Grant 논리적 폐기가 끝나야 성공을 반환한다. 끝나지 않았으면 성공을 반환하지 않고 `RevokeRetry`(§17.2.c)로 넘긴다(§10.2.a, 진입점 미확정).

**refresh.** §4.1–§4.5 를 그대로 따른다. 상시 회전, 조건부 쓰기(`TransactWriteItems`)로 원자적 consume(미소비이고 family 미폐기일 때만), 재사용 탐지 시 grant 전체 폐기, 동시 요청 중 1건만 성공. 근거: 교차 인스턴스 실측 PASS(조건부 consume 흉내). DynamoDB `TransactWriteItems` 조건부 쓰기 자체는 NOT_RUN(§12 U-13).

**refresh 발급 정책 (MUST, RPL-448 실측 근거).** oidc-provider 는 인가 요청에 `prompt=consent` 가 없으면 `offline_access` 를 제거해 refresh 를 발급하지 않는다(실측, `scopes.js:25-31`, `request_parameters.js:27-40`). MCP 클라이언트(Claude·ChatGPT 등)의 인가 요청은 서버가 통제할 수 없으므로, refresh 발급을 클라이언트 `prompt` 에 의존하게 두지 않는다. 서버는 클라이언트 등록 `grant_types` 에 `refresh_token` 이 있고 grant 에 MCP scope 가 있으면 서버 정책(`issueRefreshToken`)으로 refresh 를 발급한다. 이 정책은 다음을 MUST 따른다.
- (1) refresh 는 해당 clientId·accountId 에 대해 §10.2 의 명시적 동의를 거쳐 만들어진 grant 에만 발급한다.
- (2) 동의 화면에 client·계정·장기 접근(유휴 30일, 절대 90일)을 표시한다.
- (3) AS 세션이 있어도 그 client 에 대한 동의 기록이 없으면 동의 화면을 거친다(자동 완료 금지).
- (4) 동의 없이 만든 grant 에는 refresh 를 발급하지 않는다(MUST NOT).
- (5) 동의 유효성(DEC-138·139·140, §10.2 동의 유효성 계약): 재사용 상한 8시간(`consentedAt` 기준), 만료된 동의로는 인가 불가, 연결 해제 뒤 기존 동의 재사용 불가, 기록 보관 TTL 은 판정에 쓰지 않음, refresh 수명 유지(절대 90일, §4.2).

이 정책의 실측은 NOT_RUN 이며 §12 U-13 에 둔다(U-13 에 '동의 없는 grant 에서 refresh 미발급' 실측 포함).

**Discovery 광고 (SHOULD).** `scopes_supported` 와 `id_token_signing_alg_values_supported` 에 `openid` 와 ID Token 을 광고하지 않게 설정한다. 광고를 끌 수 없으면 실제 요청은 `invalid_scope` 로 거부돼야 한다(실측 확인). 광고와 거부 중 하나는 MUST 성립한다.

**클라이언트 메타데이터 (MUST).** CIMD 로 등록되는 클라이언트 메타데이터의 scope 는 서버가 검증·제한한다(extraClientMetadata validator 등, `client_schema.js:705-709`). 메타데이터에 `openid` 가 있어도 허용하지 않는다. 실측은 공개 https 가 필요해 NOT_RUN 이며 §12 U-14 에 둔다.

> **공식 앱의 고정 등록 [제안 · 발효 전 · 기본 꺼짐 · RPL-605]**
>
> 목표: Claude 와 ChatGPT 의 공식 디렉터리에서 설치한 앱이 자기 공식 주소를 `client_id` 로 보내도 연결할 수 있게 한다. `dev` 나 `main` 에 병합돼도 효력이 없다. 발효와 켜기는 각각 별도 Owner 승인이다. 아래 MUST, MUST NOT 은 발효한 뒤의 의무이며 구현이 지킬 목표다.
>
> | 앱 | `client_id`(글자 그대로) | `redirect_uri` |
> |---|---|---|
> | Claude | `https://claude.ai/oauth/mcp-oauth-client-metadata` | `https://claude.ai/api/mcp/auth_callback` |
> | ChatGPT | `https://chatgpt.com/oauth/client.json` | `https://chatgpt.com/connector_platform_oauth_redirect` |
>
> - 두 값은 코드에 고정한 공개 클라이언트다(MUST). 서버는 로그인, 토큰, 해제 요청을 처리하면서 메타데이터 문서를 가져오지 않는다(MUST NOT).
> - `client_id` 는 표의 값과 글자 하나까지 같을 때만 받는다(MUST). 정규화해서 비교하지 않는다(MUST NOT). 표에 없는 주소는 등록되지 않은 클라이언트로 거부한다.
> - 인증 방식은 `none`, PKCE 는 S256 필수, grant 는 `authorization_code` 와 `refresh_token` 만이다(MUST). 앱마다 자기 `redirect_uri` 하나만 쓴다. 공식 문서에 적힌 다른 grant 는 거부하고, 다른 인증 방식은 인증으로 인정하지 않는다(MUST NOT).
> - 스위치는 `OAUTH_OFFICIAL_CLIENT_IDS` 다. 정확히 `on` 일 때만 켜진다(MUST). 값이 없거나 다르면 꺼짐이고, 두 주소는 등록되지 않은 클라이언트다.
> - 켜졌을 때만 서버 메타데이터에 `client_id_metadata_document_supported: true` 를 넣고 `token_endpoint_auth_methods_supported` 를 `none` 하나로 한다(MUST). 꺼지면 메타데이터는 이 제안 전과 같다.
> - 기존 고정 `clientId`(`devai-claude`, `devai-chatgpt`)는 그대로 쓴다. 같은 앱이라도 `clientId` 가 다르면 동의, Grant, 코드, refresh token 을 함께 쓰지 않는다(MUST NOT).
> - 배포 전에 공식 문서와 위 표가 맞는지 대조한다(MUST). 확인 항목은 `client_id` 자기 일치, `redirect_uri` 포함, `none` 지원이다. 다르거나 가져오지 못하면 켜지 않는다.
> - 켜는 순서: Identity 의 고정 표(§10.2 G5)와 동의 화면 → OAuth 서버. 끄는 순서는 반대다. 표에 행이 있어도 OAuth 스위치가 꺼져 있으면 연결이 시작되지 않는다.
> - 끄면 두 주소의 새 연결, 갱신, 앱별 연결 해제 시작이 거부된다. 이미 나온 access 토큰은 만료(최대 30분)까지 남는다. Grant 는 폐기되지 않으므로 완전히 끊으려면 끄기 전에 해제한다. 계정 단위 차단과 계정 삭제는 스위치와 상관없이 적용된다. 껐다가 다시 켜면 폐기되지 않은 연결은 원래 유효 기간 안에서 다시 이어진다. 안전 문제로 껐다면 다시 켜기 전에 해당 앱의 연결을 폐기한다(MUST).

**권한 (MUST).**
- OAuth Lambda 만 토큰 테이블·grant 테이블에 쓴다.
- MCP 리소스 서버는 토큰 테이블·grant 테이블·`account_status` 를 읽기만 한다.
- Core 는 토큰 테이블·grant 테이블에 쓰기 권한이 없다. Core 의 `account_status` 쓰기(§3.5)는 그대로 둔다.
- 핸드오프 테이블(§10.3)은 토큰·grant 테이블과 물리 분리한다. 분리할 수 없으면 `dynamodb:LeadingKeys` 조건으로 Core 쓰기를 핸드오프 키로만 제한한다(MUST).

**서명 경로 금지 (MUST NOT).**
- ID Token 을 발급하지 않는다. `openid` scope 는 허용하지 않으며, 클라이언트 scope 허용목록을 서버가 강제한다.
- 서명 userinfo, 서명 introspection, JARM, JWT 형식 access 토큰을 쓰지 않는다.

**기동용 Provider 키 (O-17 확정, 2026-12-09 실측 근거).** OAuth Lambda 기동용 Provider 개인키와 쿠키 서명 키(Keygrip)는 Parameter Store(SecureString)에 고정 보관하고, 모든 인스턴스가 같은 값을 읽는다. 근거(실측, 별도 프로세스 2개 + 공유 저장소): 쿠키 키가 인스턴스마다 다르면 A 가 시작한 인터랙션을 B 가 처리하지 못한다(500 SessionNotFound). Provider 키는 인스턴스별이어도 code 교환은 됐으나, JWKS·Discovery 일관성과 단순성을 위해 함께 고정한다.
- Provider 키는 어떤 토큰 서명에도 쓰지 않는다(MUST). MCP access·refresh 는 Opaque 이고 Snapshot 은 Core 키를 쓴다.
- 개발용 기본 키(kid `keystore-CHANGE-ME`) 또는 키 미지정이면 기동 실패한다(MUST). 가드 실측 PASS.

**근거:** Owner 승인 범위(2026-12-09, MCP access 만 ES256 → Opaque). RPL-448·RPL-282. DEC-104(요청마다 상태 조회 유지), DEC-108 개정 영향(§15 D-13). 지적 MINOR(MCP access 30분 상태 미반영)는 요청마다 조회로 계속 해소된다.

---

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §4.8 Dev AI 웹 로그인 Refresh Token — 레코드·수명·회전 (Owner 결정 2026-12-17).** MCP OAuth refresh(§4.1–§4.5)와 분리된 별도 경로다. §4.2–§4.5 는 MCP 전용으로 그대로 둔다. 수명 값(유휴 30일, 절대 90일)은 MCP 와 같지만, 발급·검증·폐기 Use Case 와 family 공간은 분리한다.
> - **형식(MUST).** 암호학적 난수 기반 불투명 값이며 엔트로피는 128비트 이상이다. JWT 가 아니며 클레임과 서명이 없다. 원문은 저장하거나 로그에 남기지 않고 해시만 저장한다. 해시 알고리즘은 §4.1 과 같다(SHA-256, 작성자 제안 표기 유지).
> - **레코드(MUST).** 해시(조회 키), `familyId`, `accountId`, 발급 경로 구분값(§3.10 보충, 필드명 UNKNOWN), 소비 시각(없으면 미소비), 발급 시각, family 생성 시각, 유휴 만료 시각, 절대 만료 시각을 가진다.
> - **수명(MUST).** 유휴 30일은 성공 회전마다 새 값으로 갱신한다. 절대 90일은 최초 family 생성 시각에서 고정하며, 성공 회전은 유휴 만료만 갱신하고 절대 만료를 연장하지 않는다. 만료는 저장된 시각을 서버 시계와 비교해 판정한다(TTL 삭제를 판정 근거로 쓰지 않는다. §4.2 와 같다).
> - **소비 기록 보존(MUST).** 소비된 레코드는 절대 수명(90일) 이상과 O-2 를 더한 시각까지 보존한다(§4.5 와 같은 기준).
> - **회전(MUST).** 새 토큰 발급과 이전 토큰 소비는 `TransactWriteItems` 1회로 쓴다. 조건은 다음과 같다. (a) 미소비, (b) family 미폐기, (c) `account_status` 가 `ACTIVE` 이고 `devAiAccess` 가 `GRANTED`, (d) 회수 마커 비교(family 생성 시각이 `revokedAfter`·`mcpRevokedAfter` 이하이면 실패), (e) 미완료 `REVOKE_PENDING#` 없음. 갱신할 때마다 (c)–(e)를 다시 판정한다. 조건 실패 원인은 재조회로 구분하며 추정하지 않는다.
> - **재사용과 동시 패자(MUST).** 소비된 해시가 다시 제출되면 family 를 폐기하고 `invalid_grant` 를 반환한다. 조건부 쓰기에서 진 동시 요청도 family 를 폐기하고 `invalid_grant` 를 반환한다. grace 는 없다(§4.4).
> - **판정 불가(MUST).** 저장소 장애이거나 `TransactionConflict` 의 원인을 재조회로도 가리지 못하면 토큰을 발급하지 않고 재시도 가능한 503(`temporarily_unavailable`)을 반환한다. 이 경우 family 는 폐기하지 않는다(§4.3 6단계와 같은 방식).
> - **MCP 예외 미적용(MUST).** MCP 의 `RevokedChain` 표식과 `revokeRequested`(§10.2.d) 예외는 Dev AI refresh 에 적용하지 않는다. Dev AI 경로는 이 표식을 만들지 않으며, 판정 불가는 위 503 으로 닫는다.
> - **MCP 와의 경계(MUST).** Dev AI 와 MCP 는 family 키 공간, 발급·검증·폐기 Use Case 를 분리한다. 한쪽 family 를 다른 쪽 refresh Use Case 가 거부한다(§3.10 경계 기준). 폐기 경로(로그아웃·차단 포함)의 세부 범위는 §3.10 UNKNOWN (5)로 미결이다. [DEC-159 로 로그아웃 방향 확정, 부록 J.2 참조]
> - **유지되는 안전 계약.** 원문 미저장, ConsistentRead, fail-closed, 재사용 시 family 폐기, grace 없음, 회수·차단 우선.

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §4.9 Dev AI 웹 refresh 전달·보관 (Owner 결정 2026-12-17: refresh 는 HttpOnly·Secure 쿠키, access 는 메모리 보관 + Bearer. access 쿠키화는 선택 사항, 출시 필수 아님).**
> - **refresh 전달(MUST, Owner 결정).** HttpOnly·Secure 쿠키로 전달·보관한다. 웹 저장소(localStorage·sessionStorage)에 두지 않는다.
> - **쿠키 이름·Path(작성자 제안, 확정 아님).** (가) `__Host-` 접두와 `Path=/`, 또는 (나) 접두 없이 `Path` 를 refresh 엔드포인트로 한정. 두 방식 모두 `Domain` 속성을 두지 않는다(host-only). 구현 PR 이 하나를 고르고 이 블록을 개정한다.
> - **SameSite(UNKNOWN·NOT_RUN).** 값은 FE Origin 과 Identity API Origin 의 same-site 여부에 달려 있다. 실측 전까지 확정하지 않는다(§3.11.9 D-4 와 같은 취지). 교차 사이트이면 `SameSite=None; Secure` 가 필요할 수 있고, 그때 CSRF 방어가 더 중요해진다.
> - **refresh·로그아웃 요청(MUST).** Origin 이 `DEV_AI_FE_ORIGIN` 과 정확히 일치해야 한다(wildcard 금지). 일치하지 않거나 없으면 거부한다(작성자 제안). CSRF 방어를 필수로 둔다.
> - **CORS credentials(작성자 제안 · Owner 확인 전 활성화 금지).** 쿠키를 보내거나 설정하는 요청에 credentials 허용이 필요하다는 것이 변경 범위다. 후보 경로는 Dev AI 로그인(쿠키 설정), refresh, 로그아웃이다. Owner D7 원문은 CSRF·SameSite·Origin 검증과 변경 범위 제시만 요구했으므로, credentials 허용 자체는 Owner 확인 대상이다. 허용 Origin 은 `DEV_AI_FE_ORIGIN` 하나 정확 일치, wildcard 금지. 2026-12-15 CORS 형태 기록(§15 근거 목록, `/api/v1/auth/login`·consent/confirm·disconnect/handoff 3개 경로, credentials 없음)은 **대체가 아니라 추가**다. refresh·로그아웃 경로는 그 기록에 없다. Dev AI 로그인·refresh·로그아웃 엔드포인트 경로는 미결이다. 제품 `/api/v1/auth/login` 과 별도 엔드포인트여야 DEC-101(제품 로그인 응답 불변)이 문서 구조로 보장된다. 별도 경로 여부도 미결이다. 확정 전까지 Dev AI 경로에 credentials 를 열지 않는다. 제품(Carelog·Finance) 로그인 응답과 제품 경로는 불변이다(DEC-101). [DEC-158 로 방향 확정, 부록 J.1 참조]
> - **해제 화면 재로그인과의 관계(미결).** 2026-12-15 RPL-447 Owner 승인 문장(refresh 는 웹에 저장하지 않는다)은 DEC-157(Owner 2026-12-17)로 대체한다. 해제 화면 진입 시 재로그인 요건의 유지·폐지는 Owner 확인 대상(미결)이다. 확정 전에는 해제 화면 재로그인을 유지한다(보수적 기본). 원문 기록은 바꾸지 않는다.
> - **응답(MUST).** `Cache-Control: no-store`.
> - **access 토큰(기본안, 변경 없음).** 기존 G2·G4 계약(Identity 로그인 세션 Bearer, §10.2.b)을 유지한다.
> - **access 쿠키화(선택 사항, 출시 필수 조건 아님).** access 까지 쿠키로 옮기는 안은 다음을 바꾼다. (1) G2·G4 인증 방식(Bearer → 쿠키), (2) CORS credentials 허용(위 CORS 항목과 같은 미확정 상태, Owner 확인 전 열지 않는다), (3) 전 엔드포인트 CSRF 방어, (4) oh-my-ai-fe 의 토큰 보관·전송 방식. 기본 방향은 access 를 메모리에 두고 Bearer 로 보내는 것이다. 이 선택 안은 기록만 하며 구현하지 않는다. [DEC-158: 이번 출시 범위 제외 확정, 부록 J.1 참조]

> **[후속 개정 RPL-446 / DEC-158 · 발효(DEC-170, 2026-12-18)]** 위 "CORS credentials(작성자 제안 · Owner 확인 전 활성화 금지)" 항목의 허용 여부는 2026-12-17 Owner 결정으로 확정됐다: 승인된 Dev AI FE Origin 한정 허용, wildcard+credentials 금지, CSRF·Origin 검증 유지, 쿠키 Domain 최소·이름 분리, access 쿠키화 이번 출시 제외. SameSite·쿠키 이름·Path·엔드포인트 경로는 미결로 남는다. 부록 J.1 이 우선한다.
>
> 대체 대상 원문(위 "CORS credentials" 항목): "확정 전까지 Dev AI 경로에 credentials 를 열지 않는다." — 이 문장은 "승인된 FE Origin 한정 허용"으로 대체된다. 단 credentials 는 Dev AI 전용 로그인·refresh·로그아웃 경로에만 적용하고, 실제 활성화는 엔드포인트 경로와 SameSite 확정, 그리고 §10.2.b 별도 Owner Gate 이후에만 한다. 그 전에는 열지 않는다.

## 5. 토큰 claims 와 알고리즘

> 적용 범위: §5.1–§5.5 의 JWT 규칙은 Snapshot 토큰에만 적용한다. MCP access 토큰은 Opaque 이므로 JWT 가 아니며 §4.7 을 따른다.

### 5.1 알고리즘

- Snapshot 토큰(JWT)의 서명 알고리즘은 MUST ES256 으로 고정한다. MCP access 토큰은 서명하지 않는다(§4.7).
- 검증자는 MUST 허용 알고리즘을 설정으로 고정하고, 토큰 헤더의 `alg` 로 알고리즘을 고르면 MUST NOT 안 된다. `alg: none` 과 `HS256 / HS384 / HS512` 는 MUST 거부한다(HS* 를 허용하면 공개키를 HMAC 비밀로 쓰는 혼동 공격이 가능하다).
- 검증자는 헤더 `kid` 가 자신이 신뢰하는 키 집합에 없으면 MUST 거부한다. 알 수 없는 `kid` 를 이유로 임의 URL 에서 키를 가져오면 MUST NOT 안 된다.

### 5.2 필수 claims

Snapshot JWT 에 아래 claim 이 MUST 있다. 하나라도 없으면 거부한다.

| claim | 형식 | 의미 |
|---|---|---|
| `iss` | 문자열 | 발급자. 종류별로 다르다(아래 표) |
| `sub` | 문자열 | 플랫폼 계정 ID(`identity-token-contract.md` §3 과 동일. 이메일·전화번호 등 금지) |
| `aud` | 문자열 | 의도된 수신자. 종류별로 분리(아래 표) |
| `exp` | 숫자(초) | 만료 |
| `iat` | 숫자(초) | 발급 시각 |
| `jti` | 문자열 | 토큰 고유 ID |
| `typ` | 문자열 | 토큰 종류. 종류별 고정값(아래 표) |

### 5.3 종류별 값

| 종류 | `typ` | `iss` | `aud` | 수명 | 서명 키 |
|---|---|---|---|---|---|
| Snapshot | `snapshot` | Identity 발급자 식별자 | `snapshot-read` | 7일(§7) | Snapshot |

- `typ` 값(`snapshot`)은 작성자 제안(확정 아님)이다. MCP access 토큰은 Opaque 라 이 표 대상이 아니다(§4.7).
- Snapshot 토큰은 §5.2 claim 에 더해 MUST `sid` 를 가진다. 방향(Owner 2026-12-09): 로그인별 `sid` 를 도입하되 **기존 계정당 단일 refresh 세션 모델을 유지하는 최소 설계**를 우선한다(다중 기기·새 인증 체계 금지). 계약 요구사항은 다음뿐이다. (1) 불변: 한 로그인 세션 동안 값이 바뀌지 않는다. (2) refresh 회전 시 유지. (3) 재로그인 시 새 값으로 교체. (4) 옛 `sid` 의 폐기 재시도가 신규 세션에 영향을 주지 않음을 검증한다(§13.4 G-2). 값은 불투명한 추측 불가능 난수이며 refresh 원문·해시·행 ID 에서 파생하면 MUST NOT 안 된다. 현재 코드에는 이런 식별자가 없다(U-11). 실제 제품 세션 모델 변경은 P4 착수 전 별도 Owner 승인이 필요하다.
- `iss`·`aud` 의 구체 문자열은 구현 PR 이 정하고, 이 계약의 개정으로 기록한다. 값이 정해지기 전에는 구현하지 않는다.
- 같은 `iss` 여도 `aud` 와 `typ` 가 다르면 서로의 검증 경로가 MUST 거부한다. 예: Snapshot 읽기 Lambda 는 `typ ≠ snapshot` 또는 `aud ≠ snapshot-read` 를 거부하고, MCP 리소스 서버는 JWT 를 받지 않으므로(§4.7) Snapshot 토큰을 Opaque 조회에서 거부한다(레코드 없음).
- MCP refresh(§4.1)와 MCP access(§4.7)는 JWT 가 아니다. 따라서 claims 표의 대상이 아니다.
- `typ` 는 Snapshot 토큰의 payload claim 이다. Snapshot 은 Core 가 서명하므로 발급 라이브러리가 이 claim 을 낼 수 있는지(§12 U-5)를 구현 PR 이 확인한다. 낼 수 없으면 구현 PR 이 계약 개정을 요청한다. `typ` 없이 출시하지 않는다.

### 5.4 기존 제품 토큰과 섞지 않는다

- 제품 HMAC 토큰(access / refresh)과 이 계약의 ES256 토큰(Snapshot)은 MUST NOT 상호 호환되지 않는다. 키, `aud`, `typ`, 검증 경로가 모두 다르다.
- 제품 Gateway 는 MUST NOT MCP·Snapshot 토큰을 제품 access 로 받아들이지 않는다(서명 알고리즘과 키가 달라 거부되지만, 방어는 `aud`·`typ` 검사로도 이중화한다). Gateway 가 현재 `iss / aud / 토큰 종류`를 검사하지 않는 점은 §15 에 차이로 기록한다.
- 제품 HMAC 비밀값은 MUST NOT 어떤 Lambda 에도 배포하지 않는다.

### 5.5 시간 검증

- Snapshot JWT 검증자는 `exp` 와 `iat` 를 서버 시계로 검사한다. MCP access 의 만료는 §4.7 의 `expiresAt` 으로 판정한다. 시계 오차 허용값(leeway)은 **O-2 결정: 10초**(2026-12-10 Owner)다.
- `iat` 가 현재 시각 + 허용값보다 미래이면 MUST 거부한다.

> **결정(O-2, 2026-12-10 Owner, RPL-449).** 시계 오차 허용값은 **10초**이고 공통 적용한다.
> - 산식: `O-2 ≥ ceil(서비스 간 시계 오차 합) + (확인 읽기 → iat 기록 최대 지연) + 여유 3초`. 값 10초는 1 + 5 + 3 = 9 이상이다.
> - 가정: 시계 오차 합 ≤ 1초(Fargate·Lambda 의 NTP/Amazon Time Sync, **실측 NOT_RUN**). 지연 ≤ 5초. 지연 가정을 지키려면 발급 엔드포인트 요청 타임아웃을 5초 이하로 둔다.
> - 비용: 값이 크면 로그아웃·차단 직후 새 토큰 거부 구간이 길어진다. 값이 작으면 차단 직전 토큰이 살아남을 창이 생긴다.
> - **[3차 정정 · 2026-12-17 · 발효(DEC-170, 2026-12-18)] 시간 오차 기본값은 미결정이다.** 계약 기본값은 O-2 의 10초다. 인증 API 구현(998210e)은 기본값 30초로 되어 있어 계약과 어긋난다. 결정 대상은 '기본 10초 유지 vs 30초 변경'이고, 구현은 그 결정을 따른다. **Owner 결정 대기.**
> - **[개정 RPL-446 · Owner 메시지 2026-12-17 · 발효(DEC-170, 2026-12-18)] 상한 30초는 검토 지시다.** Owner 지시 원문은 '토큰 시간 오차 30초 상한 검토'다. 30초는 상한을 검토하라는 뜻이며 기본값을 정한 것이 아니다.
> - **[3차 구현 사실 반영(결정 아님, 발효 전) · 2026-12-17] 구현 PR #108(platform-services, 4차 기준 HEAD 92d8bf05…, 이전 c876e711…, 미병합).** 시간 오차 기본값 **10초**, 상한 **30초**로 구현됐다. 30초 초과·음수 값은 기동을 거부한다. 앞 블록의 인증 API 998210e 기본 30초는 이 구현으로 10초가 됐다. 10초 최종 확정은 Owner 결정 대기다. 실측은 NOT_RUN이다.
> - **[2026-12-18 Owner 방향 수용 · A11 확정 표기 · 발효(DEC-170, 2026-12-18)] 시간 오차는 기본 10초, 상한 30초로 확정한다(방향 수용, 최종 발효는 별도 승인).** 구현(platform-services PR #108, HEAD a7ca0e65, 미병합)과 일치한다: 기본 10초, 상한 30초, 30초 초과·음수 값은 기동 거부. 위 "기본값 미결정" 문장은 이 확정으로 대체된다(이력 보존). 실측은 NOT_RUN이다.
> - (제안) 설정값으로 두고, 30초를 넘는 값은 설정 검증에서 거부한다(MUST, 구현 시 검증). 값이 커질수록 로그아웃·차단 직후 토큰이 살아 있는 창이 길어진다.

**근거:** DEC-108(키 분리), DEC-101. 지적 기존 코드 항목(Gateway 토큰 종류 미검사, refresh JWT 통과, `/rag` UNKNOWN), 제품 토큰 `iss/aud/jti` 부재.

---

## 6. KMS 키 (Snapshot 1개, DEC-108 개정 대상)

### 6.1 키 구성

| 키 | 용도 | 키 스펙 | 서명 주체 |
|---|---|---|---|
| Snapshot 키 | Snapshot 토큰 | ECC_NIST_P256, SIGN_VERIFY (ES256) | Identity(Core) ECS 태스크 역할 |

- 서명 키는 Snapshot 키 1개다. MCP Auth 키는 없다(MCP access·refresh 는 Opaque, §4.7). OAuth Lambda 의 기동용 Provider 키는 토큰 서명에 쓰지 않는다(§4.7). DEC-108 의 키 2개 구성은 이 변경으로 개정 대상이다(§15 D-13).
- Identity Bridge 는 서명을 쓰지 않으므로(§10) 키가 필요 없다.

### 6.2 키 정책 주체

| 키 | `kms:Sign` 허용 | `kms:GetPublicKey` | 관리(생성·정책·비활성화·삭제 예약) | `kms:Sign` 금지 |
|---|---|---|---|---|
| Snapshot | **Identity(Core) ECS 태스크 역할만** | Snapshot 읽기 Lambda 실행 역할, Identity(Core) ECS 태스크 역할 | 키 관리자 역할(서명 권한과 분리) | Carelog·Finance 태스크 역할, OAuth Lambda, Snapshot 읽기 Lambda |

- ECS 태스크 역할이 주체인 경우(Snapshot 키)는 키 정책과 IAM 정책 양쪽에 역할 ARN 을 MUST 명시한다. "계정 전체 허용"이나 와일드카드 주체를 MUST NOT 쓴다.
- 이 계약은 V2 통합 설계의 "Carelog 태스크 역할에 `kms:Sign`" 안을 대체한다. 서명 주체는 Core 다(§7, 검수 BLOCKER).
- 키 관리자 역할은 `kms:Sign` 을 갖지 않는다.
- 검증은 공개키로 로컬에서 한다. 검증자는 `kms:Sign` 이 필요 없다.

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §6.2 Snapshot 키 서명 주체(재판정 대상, D7·DEC-097).** "Identity(Core) ECS 태스크 역할만"은 Identity Lambda 전환으로 주체가 없어진다. 권장안: Snapshot 토큰 발급 전용 함수(별도 Lambda 실행 역할)에 `kms:Sign` 을 준다. Identity Lambda 가 이메일 인증용 `ses:SendEmail` 을 가지게 되면(SES 연결 단계, 미확정) 같은 함수에 `kms:Sign` 을 두면 §2.1 세 권한 분리를 어긴다. 최종 주체는 D7 재판정과 Snapshot 경로 활성화 시점에 Owner 가 정한다(그 전에는 Snapshot 발급을 켜지 않는다). 유지되는 안전 계약: 키 정책·IAM 양쪽에 역할 ARN 명시, 와일드카드 주체 금지, 키 관리자는 `kms:Sign` 없음, Carelog·Finance·OAuth·Snapshot 읽기 Lambda 는 `kms:Sign` 없음.

### 6.3 DER → raw r||s 변환

- KMS 의 ECDSA 서명은 ASN.1 DER 형식이다. JWS ES256 은 raw `r||s` 64바이트(r, s 각각 32바이트, 앞쪽 0 채움)다. 서명자는 MUST 변환한다. 변환하지 않은 DER 를 JWS 서명 필드에 쓰면 표준 검증기에서 모두 실패한다.
- 변환은 MUST 엄격하다. DER 구조·길이가 맞지 않거나 r 또는 s 가 32바이트를 초과(앞쪽 0 제거 후)하면 서명 실패로 처리하고 토큰을 발급하지 않는다.
- 서명 입력의 해시와 KMS 서명 모드는 구현 PR 이 정한다. 변환 로직은 spike 에서 검증하지 않았다(NOT_RUN). 스테이징에서 KMS 로 만든 서명을 표준 JWT 라이브러리로 검증하는 테스트와, 길이 경계(r 또는 s 에 앞쪽 0 이 있는 경우) 테스트가 MUST 있다.

### 6.4 키 회전과 JWKS

- 비대칭 KMS 키는 자동 회전이 되지 않는다. 회전 = 새 키 생성 + 전환이다.
- 회전 절차는 MUST overlap 을 가진다.
  1. 새 키의 공개키를 새 `kid` 로 JWKS 에 먼저 게시한다.
  2. 검증자의 JWKS 캐시 유지 시간이 지나기를 기다린다.
  3. 서명자를 새 키로 전환한다.
  4. 이전 키의 공개키는 MUST 그 키로 서명된 마지막 토큰의 만료 시각 + 시계 오차 허용값(O-2)까지 JWKS 에 유지한다. 이전 키 최장 수명은 Snapshot 7일이다.
  5. 그 후에 이전 키를 JWKS 에서 내리고 KMS 키를 비활성화한다.
- 비상 폐기(키 유출 의심)는 overlap 을 생략하고 해당 `kid` 를 JWKS 에서 즉시 내린다. 해당 키로 서명된 모든 토큰이 무효가 된다. Snapshot 키의 경우 사용자는 서버가 켜진 뒤 토큰을 재발급받아야 한다.
- JWKS 는 공개 정보이므로 캐시할 수 있다. JWKS 캐시 유지 시간과 정기 회전 주기는 **결정 필요(Owner) O-5** 다.
- 검증자는 알 수 없는 `kid` 에 대해 MUST 거부한다(§5.1). 단 JWKS 갱신으로 새 `kid` 를 알게 될 수 있으므로, 알 수 없는 `kid` 때문에 JWKS 를 다시 읽는 빈도에는 상한을 둔다. 상한 수치는 구현 PR 이 정한다.

**근거:** DEC-108(RPL-450). 지적 MAJOR(조건부: KMS 1~2개 → 2개 고정). spike(DER→raw 미검증).

---

## 7. Snapshot 토큰

### 7.1 발급 주체와 엔드포인트

- 발급 주체는 MUST Identity(Core) 다(DEC-101).
- 발급은 MUST 별도 엔드포인트로 한다. 제품 로그인 응답에 Snapshot 토큰을 끼워 넣거나 로그인 응답 형식을 바꾸면 MUST NOT 안 된다.
- 엔드포인트는 MUST 유효한 제품 access 토큰으로 인증한다. 발급 조건은 아래 네 가지를 모두 만족하는 것이다(MUST). 로그아웃 뒤 다른 제품 access 토큰(예: 다른 기기)으로 7일짜리 Snapshot 토큰을 다시 받을 수 있는 경로를 막기 위함이다(R1 검수 F1).
  1. `account_status` 를 MUST **DynamoDB 사본**에서 ConsistentRead 로 읽어 `ACTIVE` 임을 확인한다(Aurora 값으로 대체하지 않는다. 사본이 차단이면 Aurora 가 `ACTIVE` 여도 발급하지 않는다).
  2. 폐기 마커(`revokedAfter`)를 ConsistentRead 로 조회하고, 제출된 제품 access 토큰의 `iat ≤ revokedAfter` 이면 거부한다.
  3. 마커 조회가 실패하면 503 을 반환한다. 마커 없음으로 간주하지 않는다.
  4. 해당 계정의 제품 refresh 세션이 남아 있을 때만 발급한다(로그아웃·차단으로 세션이 삭제됐으면 발급하지 않는다).
  5. 이 로그인 세션의 `sid` 에 대한 세션 폐기 마커(§8.5)를 ConsistentRead 로 조회해 있으면(대기·완료 어느 상태든) 거부한다. 조회 실패는 503 이다. 서버리스 폐기(§9.6)가 이미 된 세션이 서버 폐기 완료 전에 다시 Snapshot 토큰을 받는 경로를 막는다.
- 제품 서비스(Carelog, Finance)는 이 토큰에 서명하지 않는다. 서명 키 접근은 Core 태스크 역할만 갖는다(§6.2, `identity-token-contract.md` §16 정합).
- Snapshot 데이터를 DynamoDB 에 쓰는 일은 제품 서비스가 하되, 토큰 서명과는 별개다. 쓰기 경로는 이 계약의 대상이 아니다.

### 7.2 수명과 숫자 전용 조건 (DEC-102 [잠정])

- 수명은 7일이다. 이 수명은 Snapshot 이 **숫자(집계 값)만** 노출할 때만 허용한다.
- Snapshot 응답에 식별 정보(이름, 연락처, 계정 식별자, 환자 식별 가능한 값 등)가 하나라도 들어가면, 그 변경은 MUST 이 계약의 재검수를 거치고 토큰 수명을 줄여야 한다. 줄인 수명 값은 그때 정한다(수치를 미리 만들지 않는다).
- 토큰 claim 에는 §5.2 의 claim 외에 개인정보(이름, 이메일, 전화번호, 주소 등)를 MUST NOT 넣는다.
- 개인정보 암호화(RPL-424)는 이 계약의 조건이 아니다(DEC-107). 대신 이 "숫자 전용" 조건이 PII 평문 상태에서 Snapshot 을 안전하게 둔다. 이 전제가 깨지면 RPL-424 가 선행 조건이 된다.

### 7.3 신선도 상한

- Snapshot 레코드의 `generatedAt` 이 신선도 상한보다 오래됐으면 읽기 Lambda 는 MUST 데이터를 제공하지 않는다(클라이언트는 로딩 화면). 오래된 숫자를 최신처럼 보이지 않게 하려는 장치다.
- 신선도 상한 값은 **결정 필요(Owner) O-3** 다. 정해지기 전에는 P4 를 켜지 않는다.
- 응답에는 MUST `generatedAt` 을 포함하고, 클라이언트는 읽기 전용 배지로 표시한다.

### 7.4 응답 헤더

- Snapshot 읽기 Lambda 의 모든 응답(성공·실패 포함)과 Snapshot 토큰 발급 엔드포인트의 응답에 MUST `Cache-Control: no-store` 를 붙인다.
- 중간 캐시(CDN, 브라우저)가 폐기 마커 검사를 우회해 데이터를 보여주는 일을 막기 위한 것이다.

### 7.5 읽기 흐름 (검증 순서)

1. 헤더 `alg`, `kid`, 서명(§5.1)
2. `iss`, `aud=snapshot-read`, `typ=snapshot`, 필수 claim, `exp`, `iat`(§5)
3. §8 폐기 마커 조회(ConsistentRead): 계정 마커 `revokedAfter` 와 세션 폐기 마커(§8.5, 토큰의 `sub`·`sid`). 하나라도 조회 실패하면 503
   - 구현 요구(MUST): `account-status` 의 `GetItem` 은 `ProjectionExpression` 으로 `revokedAfter` 만 지정한다. Snapshot 읽기 역할은 IAM Null 가드 때문에 `ProjectionExpression` 이 없으면 거부된다(§17.3, 확인은 §17.7 T31).
4. 신선도 확인(§7.3)
5. 데이터 읽기

**근거:** DEC-101, DEC-102 [잠정], DEC-107. 지적 BLOCKER(P4 발급 주체 모순), MINOR(Snapshot 신선도 상한 없음), MINOR(응답 캐시 금지 미명시).

---

## 8. 폐기 마커 (revokedAfter)

### 8.1 모델

- 마커는 계정 단위로 둔다: `accountId → revokedAfter`(초 단위 시각).
- Snapshot 읽기 Lambda 는 MUST 토큰의 `iat ≤ revokedAfter` 이면 거부한다(`≤` 이므로 마커와 같은 초에 발급된 토큰도 거부한다).
- 마커는 MUST 단조 증가한다. 갱신은 "기존 값이 목표 값 이상이면 변경 없이 성공, 미만이면 목표 값으로 갱신"으로 정의한다. 이 '조건 실패 = 성공' 규칙은 마커 단독 갱신(로그아웃, §8.2)에만 적용한다. Dev AI 자격 회수 1단계와 재조정의 막는 방향 조건 실패에는 적용하지 않고 재조회·재시도한다. 부여 2단계와 재조정의 여는 방향 조건 실패는 쓰지 않고 경보만 낸다(§3.10 I0). 재조정의 행 생성 조건 실패는 행을 다시 읽어 재판정한다(덮어쓰지 않는다). 상태 전이(차단·해제)의 조건 실패는 §3.5 와 §17.2.a 의 재조회·재시도 규칙을 따른다. 값을 줄이는 쓰기는 MUST NOT 허용한다. `revokedAfter` 만 따로 삭제하지 않는다. 계정 행 전체는 부록 N 으로만 삭제한다.
- `revokedAfter` 의 목표 값은 서버(Identity) 시계의 `현재 시각 + 시계 오차 허용값(O-2)` 이다. 결과로 폐기 직후 허용값 길이만큼은 새로 발급한 토큰도 거부된다. 클라이언트는 재발급을 재시도한다.

### 8.2 언제 기록하는가

| 사건 | 기록 |
|---|---|
| 로그아웃 | MUST 기록(§9, 첫 단계) |
| 차단 전이(정지·탈퇴) | MUST 기록(§3.5 차단 1단계에 포함) |
| Dev AI 비밀번호 재설정 | MUST 기록(부록 P.5) |
| 권한 변경 | P4 폐기 경로 작업에서 정한다(이 계약은 기록할 수 있는 자리만 정의) |
| 해제 전이 | 마커를 MUST NOT 낮추지 않는다. 차단 전에 발급된 토큰은 해제 후에도 무효다 |

- 마커 쓰기 실패는 호출한 동작(로그아웃, 전이)의 실패다. 호출자는 MUST 실패를 그대로 노출한다(§9, §3.5).

### 8.3 보존

- 이 절의 7일 보존 규칙은 `revokedAfter`(Snapshot 용)의 **보존 하한**을 정한다. `revokedAfter` 와 `mcpRevokedAfter` 는 계정 행(`account_status`)의 속성으로 TTL 없이 보존한다(§17.2.a). 부록 N 의 하한 91일이 7일 + O-2 보다 길므로 충족된다. `mcpRevokedAfter` 는 §3.5 에 따라 같은 행에 둔다.
- `revokedAfter` 보존 기간은 MUST (Snapshot 토큰 최대 수명 7일 + 시계 오차 허용값(O-2)) 이상이다. 이보다 일찍 삭제되면 폐기된 토큰이 다시 유효해진다.
- 토큰 수명이 줄면(§7.2) 보존 하한은 줄어든 수명에 맞출 수 있으나, 이미 발급된 7일 토큰이 모두 만료된 뒤에만 줄일 수 있다.
- `revokedAfter` 는 삭제하지 않는다(계정 행에 TTL 없음, §17.2.a). `account_status` 행(`revokedAfter`·`mcpRevokedAfter` 포함)에 TTL 속성을 설정해서는 안 된다(MUST NOT). `WITHDRAWN` 행은 하한(잠정 91일)이 지나기 전에는 삭제하지 않고, 상한(잠정 100일) 안에 부록 N 으로 삭제한다. `sub` 재사용 금지는 번호 생성 규칙으로 보장한다.

### 8.4 조회 실패와 캐시

- 마커 조회가 실패(오류, 타임아웃, 스로틀)하면 MUST 503 을 반환하고 데이터를 제공하지 않는다. "마커 없음"으로 간주하면 MUST NOT 안 된다. 계정 행이 있고 마커 속성만 없는 것(폐기된 적 없음), 계정 행이 없는 것(거부), 조회 실패(503)를 구분한다.
- 마커 조회 결과를 MUST NOT 캐시한다(프로세스 내 메모리 포함). 요청마다 ConsistentRead 로 조회한다.

### 8.5 세션 폐기 마커 (`snapshot_session_revocation`, §9.6)

- 키: `(accountId, sid)`. 존재 여부로 판정한다(시각 비교가 아니다). 있으면 그 `sid` 로 발급된 모든 Snapshot 토큰은 `iat` 와 무관하게 MUST 거부한다. 같은 `sid` 로의 재발급도 §7.1 5 에 따라 거부한다.
- 속성: `revokedAt`, `serverRevokeState`(`PENDING` | `DONE`), `pendingRevoke`(`PENDING` 일 때만 존재하는 sparse 속성. 희소 GSI 의 키, §17.2.d), `ttl`. `PENDING`(서버 측 폐기 미완료 = 서버측 pending 레코드)인 동안에는 MUST NOT `ttl` 을 두지 않는다. Identity 가 서버 폐기(§9.6.5 4단계 완료)를 마치면 `DONE` 으로 바꾸고 `REMOVE pendingRevoke` 를 함께 쓴 뒤 `ttl = 완료 시각 + 7일 + O-2` 를 둔다(§8.3 과 같은 하한).
- 저장 위치는 `revokedAfter` 계정 마커와 **별도 테이블**이다. 폐기 Lambda(§9.6)는 이 테이블에만 쓸 수 있고 계정 마커에는 쓸 수 없다.
- 읽기 쪽(Snapshot 읽기 Lambda, Core 발급 엔드포인트)은 §8.4 와 같이 요청마다 ConsistentRead 로 조회하고 캐시하지 않으며, 조회 실패는 503 이다.
- **희소 GSI 와 경보.** `PENDING` 재조정(§9.6.5)용으로 `serverRevokeState=PENDING` 항목만 담는 희소 GSI 를 둔다. Core 역할은 이 GSI 에 `Query` 만 갖는다(U-10 Gate 에 포함). `PENDING` 이 임계 시간을 넘어 남으면 경보를 올린다(임계값은 구현 PR 이 정한다).
- **ConditionalCheckFailed.** 폐기 Lambda 의 조건부 생성이 `ConditionalCheckFailedException` 으로 실패하면(이미 항목이 있음) 오류가 아니라 **멱등 성공(200)** 으로 처리한다. `DONE` 항목은 `PENDING` 으로 되돌리지 않는다.
- **잔여 위험.** "`DONE` 을 되돌리지 않음"과 단조성은 IAM 이 아니라 애플리케이션의 조건식으로만 보장된다(IAM 은 `UpdateItem` 을 허용하므로 침해된 함수가 속성을 덮어쓸 수 있다). 덮어써도 마커 존재 판정은 풀리지 않는다(삭제 권한 없음). `ttl` 쓰기는 IAM 속성 조건으로 막는다(§17.2.d). 침해된 폐기 함수는 `REMOVE pendingRevoke` 로 재조정 경보에서 항목을 숨길 수 있다(폐기 자체는 풀리지 않는다, §17.2.d). 이 잔여 위험은 §14.1 N7 과 같다.

**근거:** V2 통합 설계 §4(5), §9 S-P4. 지적 BLOCKER·MAJOR(P4 폐기), MINOR(응답 캐시 금지). DEC-102 의 7일.

---

## 9. 로그아웃 (DEC-106 [잠정], RPL-427)

### 9.1 폐기 3종

| 종 | 저장소 | 무엇을 막는가 |
|---|---|---|
| 마커 | DynamoDB `revokedAfter`(§8.1, 계정 범위). 서버가 꺼져 있을 때는 세션 폐기 마커(§8.5, 세션 범위)가 먼저 기록될 수 있다(§9.6) | 이미 발급된 Snapshot 토큰(최대 7일) |
| 세션 | Aurora 의 제품 refresh 세션 | 제품 refresh 재발급 |
| blacklist | Redis 의 access 토큰 blacklist | 아직 만료되지 않은 제품 access 토큰 |

현재 코드의 로그아웃(carelog-be `AuthServiceImpl.java:84-92`, platform-core `AuthServiceImpl.java:98-103`)은 Redis blacklist 쓰기 후 세션을 삭제한다(순서가 이 계약과 반대). Redis 쓰기가 DB 트랜잭션 밖이고 마커가 없다. 세션 삭제는 계정 전체다(`tokenSessionPort.deleteForAccount(accountId)`, platform-core `:102`). 이 계약은 이를 아래로 대체하도록 요구한다. 제품 로그아웃 구현 변경은 별도 PR 에서 Owner 승인을 받는다(제품 인증 경계).

> **[후속 개정 RPL-446 / DEC-159 · 발효(DEC-170, 2026-12-18)]** 이 절의 폐기 3종은 제품(Finance·Carelog) 로그아웃 계약이며 바뀌지 않는다. 일반 Dev AI 로그아웃은 현재 로그인 Family 만 폐기하고, 전체 기기·차단·자격 회수·MCP 연결 해제는 별개 Use Case 다. Refresh 폐기를 발급된 Access 의 즉시 무효화로 쓰지 않는다. Dev AI Access 의 최대 잔존 시간은 계약에 값이 없어 UNKNOWN 이다. 부록 J.2. [후속 DEC-164: 30분(시계 오차 허용 적용 시 +O-2)로 확정]

### 9.2 실행 순서

1. **마커**(DynamoDB): `revokedAfter` 를 `현재 + O-2` 로 갱신한다(기존 값이 이미 그 이상이면 변경 없이 성공, §8.1).
2. **세션**(Aurora): 해당 계정의 refresh 세션 삭제.
3. **blacklist**(Redis): 제출된 access 토큰을 남은 수명 동안 blacklist 에 기록.

순서(Owner 결정 2026-12-09: Snapshot 폐기 우선 → 제품 Refresh 세션 삭제 → Redis blacklist 등록. blacklist 를 단순 best-effort 로 두지 않는다)의 이유: 가장 오래 살아남는 것(Snapshot 7일)을 가장 먼저 막고, 영구 저장소(DynamoDB, Aurora)를 캐시 성격의 Redis 보다 먼저 처리한다. blacklist 는 마지막이지만 선택 사항이 아니다. 실패하면 로그아웃은 미완료이고(§9.3), 저장소별 상태·재시도·잔여 위험은 §9.7·§9.8 이 정한다. 각 단계는 MUST 멱등이다(반복 호출해도 같은 결과). 앞 단계가 성공한 뒤 뒤 단계가 실패해도 앞 단계를 되돌리지 않는다. 폐기는 되돌릴 이유가 없는 안전한 방향이다.

- 로그아웃 요청에서 서명이 유효한 **만료** access 토큰은 로그아웃 용도로만 받는다. 만료 후 경과 시간이 상한 이내일 때만이다. 상한은 **결정 필요(Owner) O-11** 이다. 이 경우 3단계는 기록할 것이 없으므로 성공으로 본다. 이 허용은 다른 어떤 엔드포인트에도 적용하지 않는다(MUST NOT). 만료 토큰 때문에 예외가 나서 1·2단계가 건너뛰어지면 MUST NOT 안 된다(현재 코드는 `getRemainingValidity` 에서 예외 가능성이 있다. 실행으로 확인하지 못했다).

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §9.1~§9.3 로그아웃(제품).** 폐기 3종과 순서를 다음으로 바꾼다.
> 1. **마커**(MUST, DynamoDB `account_status`): `revokedAfter` 를 `현재 + O-2` 로 갱신(변경 없음, §8.1).
> 2. **refresh family 폐기**(DynamoDB `identity` 테이블): Aurora refresh 세션 삭제 대신 해당 계정의 refresh family 에 `revokedAt` 을 조건부로 기록한다. 계정 전체 범위는 기존과 같다.
> 3. **blacklist**: 제출된 access 토큰을 남은 수명 동안 **Gateway 가 조회하는 Redis** 에 기록한다(§2.1 개정의 Identity Lambda 허용 용도 (b)). 이 Redis 의 위치·접근 가능 여부는 UNKNOWN(D-5)이며, 확인 전에는 로그아웃 성공 응답을 줄 수 없으므로 제품 로그아웃 경로를 열지 않는다.
> - 세 단계가 모두 성공해야 2xx 다(§9.3 유지). 부분 실패 표(§9.7)의 "2 세션 삭제 실패"는 "2 refresh family 폐기 실패"로 읽는다.
> - 유지되는 안전 계약: 순서(가장 오래 사는 것부터, 영구 저장소 먼저, 캐시 마지막), 각 단계 멱등, 앞 단계 되돌리지 않음, blacklist 는 best-effort 가 아님, 만료 토큰 허용 범위(O-11), 로그아웃은 `mcpRevokedAfter` 를 쓰지 않음(§14.1 N2).

### 9.3 성공 조건

- 서버는 MUST 3종이 모두 성공했을 때만 성공 응답(2xx)을 준다(DEC-106 [잠정]).
- 어느 하나라도 실패하면 MUST NOT 성공 응답을 주지 않는다.
- DEC-106 [잠정] 의 "3종 모두 성공해야 성공" 문구는 **그대로 유지한다**(이번 Owner 결정이 바꾸지 않는다). §9.6 의 서버리스 Snapshot 폐기는 "로그아웃 완료"가 아니라 1단계(마커)의 선처리이며, 그 성공 응답(200)을 로그아웃 성공으로 취급하거나 클라이언트가 "로그아웃 완료"로 표시하면 MUST NOT 안 된다.

### 9.4 부분 실패

| 항목 | 규칙 |
|---|---|
| 응답 코드 | 503. 본문에는 클라이언트가 재시도 여부와 로그아웃 상태를 판단할 최소 정보(단계 상태 코드, `retryable` 등, O-16)만 담는다. 내부 저장소·권한·오류 상세 문구는 노출하지 않는다 |
| 서버 측 재시도 | 서버는 같은 요청 안에서 단계를 자동 재시도하지 않는다(응답 지연과 중복 방지). 재시도는 클라이언트가 같은 요청을 다시 보내는 방식이다. 각 단계가 멱등이므로 안전하다 |
| 클라이언트 재시도 | 클라이언트는 MUST 재시도한다. 자동 재시도 횟수·간격 상한은 **결정 필요(Owner) O-7** 이다. 자동 재시도 후에도 실패하면 사용자에게 수동 재시도를 제공한다 |
| 클라이언트 표시 | MUST "서버 폐기 미완료" 상태를 표시한다. "로그아웃 완료"로 표시하면 MUST NOT 안 된다 |
| 로컬 토큰·재시도 인증 | 클라이언트는 폐기가 완료될 때까지 토큰을 MUST 보안 저장소(플랫폼 키체인·Keystore 등)에 보존하고, 완료 응답을 받은 뒤에만 삭제한다. 재시도에 그 토큰을 쓴다. 화면·일반 저장소에서는 즉시 로그아웃 상태로 보이게 하되 "서버 폐기 미완료"를 표시한다. 보존 토큰은 만료돼도 §9.2 의 만료 토큰 허용(상한 O-11) 안에서만 재시도에 쓰이며, 상한을 넘으면 서버 폐기를 포기하고 사용자에게 알린다 |
| 미완료 표식 유지 | 클라이언트는 MUST 화면 로그아웃·네트워크 호출 **이전에** 영속 pending-revoke 표식을 보안 저장소에 기록한다(§9.6.5). 앱 종료·네트워크 단절·재시작에도 표식은 남고, 서버 폐기 완료 응답(2xx)을 받은 뒤에만 지운다 |
| 기록 | 3종 각각의 성공·실패를 서버가 로그로 남긴다(토큰 원문 제외) |

### 9.5 서버가 꺼져 있을 때

- 서버가 꺼져 있으면 폐기 3종을 수행할 수 없다. 이때 클라이언트는 MUST NOT 거짓 성공을 표시한다.
- 클라이언트는 MUST 로그아웃 상태로 표시하되 토큰은 보안 저장소에 보존하고(§9.4) "서버 폐기 미완료"를 표시한다. 미완료 상태를 기억해 두고 서버가 켜지면(Wake 후 READY) 재시도한다. 클라이언트가 Wake 를 호출하고 READY 후 재시도하는 것은 허용한다.
- Snapshot 토큰 최대 7일 잔여 위험(O-8): Owner 결정(2026-12-09, A1+B)으로 **서버가 꺼져 있어도 폐기 Lambda 가 DynamoDB 폐기 마커를 기록해 Snapshot 토큰을 즉시 무효화한다**(§9.6). 제품 Refresh 세션 삭제와 Redis blacklist 는 후속 복구 경로(Wake 후, §9.7)다.
- 서버리스 폐기까지 실패하거나 닿지 못한 경우(Lambda 장애, 클라이언트 오프라인)에는 잔여 위험이 7일까지 남는다. 이는 "서버 폐기 미완료" 표시와 재시도(§9.4)로만 드러낸다.
- Snapshot 7일 수명은 최소 민감도(숫자 집계) 화면에 한해 조건부로 유지한다(Owner 결정, §7.2 와 DEC-102).

### 9.6 서버리스 Snapshot 폐기 (O-8 A1+B, Owner 결정 2026-12-09)

**목표.** Spring(ECS)이 꺼져 있어도 이 기기가 가진 Snapshot 토큰을 즉시 무효화한다. 제품 Refresh 세션 삭제·Redis blacklist 는 Wake 후 복구 경로가 맡는다.

#### 9.6.1 권한 한계 (MUST)

- 폐기 Lambda 의 DynamoDB 권한은 세션 폐기 마커 테이블(§8.5)에 대한 `UpdateItem` 하나뿐이다(속성 조건: `accountId`, `sid`, `revokedAt`, `serverRevokeState`, `pendingRevoke`. `ttl` 은 제외한다. `dynamodb:ReturnValues = NONE`, §17.2.d). 읽기(`GetItem`·`Query`·`Scan`), 삭제, 다른 테이블(`account_status`, `revokedAfter`, refresh, 핸드오프, Snapshot 데이터)은 MUST NOT 허용한다. `pendingRevoke` 는 이 속성 목록에 추가했다(§17.2.d 개정 반영).
- `kms:Sign` 은 MUST NOT 갖는다. 검증은 Snapshot 공개키(`kms:GetPublicKey` 또는 JWKS 사본)로만 한다.
- 제품 refresh 세션·MCP grant·MCP 토큰·계정 상태·계정 `revokedAfter`·`mcpRevokedAfter` 는 MUST NOT 쓴다. **Snapshot 토큰 탈취만으로 다른 제품 세션이나 MCP 세션까지 폐기할 수 있게 권한을 넓히지 않는다.** 폐기 Lambda 의 쓰기가 간접적으로(예: Identity 재조정을 통해) 제품 세션 삭제를 일으키는 경로도 MUST NOT 만들지 않는다.

#### 9.6.2 토큰 검증 절차와 폐기 대상 식별

1. 요청의 Snapshot 토큰을 §5.1(고정 알고리즘, `kid`, 서명)과 §5.2·§5.3(`iss`, `aud=snapshot-read`, `typ=snapshot`, 필수 claim, `sid`)으로 검증한다. 하나라도 실패하면 401 이고 아무것도 쓰지 않는다.
2. `exp` 가 지난 토큰은 MUST 거부한다(401, 쓰지 않음). 이미 죽은 토큰이므로 폐기할 것이 없고, 만료 토큰으로 마커를 쓰게 하지 않는다. 이 경우 클라이언트는 Spring 경로(§9.2, 만료 허용 O-11)로 처리한다.
3. 폐기 대상은 **검증된 토큰의 `sub` 와 `sid` 로만** 정한다. 요청 본문·쿼리·헤더의 계정·세션 값은 MUST 무시하거나 값이 있으면 거부한다. 따라서 호출자는 자기 토큰이 가진 `(sub, sid)` 외의 세션·다른 사용자를 폐기할 수 없다.
4. `account_status` 는 조회하지 않는다. 폐기는 안전한 방향이므로 `SUSPENDED` 계정의 토큰에도 허용한다(차단 시 계정 마커가 이미 기록된다, §3.5).

#### 9.6.3 범위 구분: 세션 폐기 vs 계정 전체 폐기

| 구분 | 마커 | 누가 쓰나 | 영향 |
|---|---|---|---|
| 개별 세션(Snapshot 토큰 세션, `sid`) | §8.5 세션 폐기 마커 | **폐기 Lambda**(서버 꺼짐 중 가능), Identity | 그 `sid` 의 Snapshot 토큰만. 같은 계정의 다른 기기·세션·MCP·제품 세션은 영향 없음 |
| 계정 전체 | §8.1 `revokedAfter`(단조 시각) | **Identity 만**(로그아웃 §9.2 1단계, 차단 §3.5, 탈퇴) | 그 계정의 모든 Snapshot 토큰. 차단 시 `mcpRevokedAfter` 도 함께(§3.5) |

- 폐기 Lambda 는 계정 전체 마커에 쓸 수 없다(§9.6.1). 탈취 토큰 하나로 정상 기기의 Snapshot 까지 끊는 것을 막는다.
- 현재 코드의 서버 로그아웃(§9.2, 클라이언트가 인증해 호출)은 계정 전체 세션을 삭제한다(§9.1). 이 삭제는 **인증된 §9.2 호출에서만** 일어난다. 폐기 Lambda 의 마커나 Identity 의 `PENDING` 재조정이 제품 세션 삭제를 일으키면 MUST NOT 안 된다(§9.6.1, §9.6.5). 기기 단위 로그아웃으로 바꾸는 것은 제품 코드 변경이며 이 계약이 정하지 않는다.

#### 9.6.4 재발급 경합·멱등·단조성

- **재발급 경합.** 세션 마커는 존재 판정이므로 `iat`·시계에 의존하지 않는다. 폐기 직후 같은 `sid` 로 재발급된 토큰도 읽기 Lambda 가 마커로 거부하고(§7.5 3), Core 는 마커가 있으면 재발급 자체를 거부한다(§7.1 5). Core 가 마커 조회와 서명 사이에 폐기가 끼어들어 토큰을 내줘도 읽기 쪽 거부가 최종 방어다.
- **계정 마커 단조성.** `revokedAfter` 는 §8.1 대로 기존 값 이상이면 변경 없이 성공하는 단조 갱신이다. 서버 복구 경로가 이를 낮추는 일은 없다. 폐기 직후 재발급된 토큰은 `iat ≤ revokedAfter`(= 현재 + O-2)이면 거부되고, 그 뒤 발급은 §7.1 4(세션 삭제)로 막힌다.
- **중복 호출 멱등.** 마커 쓰기는 조건부 `UpdateItem`(항목이 없을 때만 `PENDING` 으로 생성, 있으면 변경 없이 성공)이다. 같은 토큰으로 몇 번을 호출해도, 네트워크 재시도·응답 유실 후 재호출도 같은 결과(200)다. 이미 `DONE` 인 항목을 `PENDING` 으로 되돌리지 않는다.
- 마커 쓰기 실패·타임아웃은 503 이다. 성공으로 응답하지 않는다. 응답은 `Cache-Control: no-store` 이고 토큰 원문을 로그에 남기지 않는다(§7.4, §11).

#### 9.6.5 클라이언트·서버 복구 계약

| 단계 | 규칙 |
|---|---|
| 1. 표식 기록 | 클라이언트는 MUST 로그아웃 시작 즉시, 네트워크 호출 전에 영속 pending-revoke 표식을 보안 저장소에 기록한다. 내용: 토큰(§9.4 보존), 단계별 상태(`snapshot` · `server`), 시작 시각, 시도 횟수. 개인정보는 넣지 않는다 |
| 2. Snapshot 폐기 | 서버 상태와 무관하게 폐기 Lambda 를 호출한다. 200 이면 `snapshot` 상태를 완료로 바꾼다. 실패하면 재시도 대상으로 남긴다(횟수·간격은 O-7) |
| 3. 서버 폐기 | 서버가 켜져 있으면 §9.2 로그아웃을 호출한다. 꺼져 있으면 Wake 후 READY 에서 재시도한다(§9.5). 2xx 를 받은 뒤에만 표식과 토큰을 지운다 |
| 4. 서버측 pending | 폐기 Lambda 가 만든 `serverRevokeState=PENDING` 마커(§8.5)가 서버측 pending 레코드다. 클라이언트가 중간에 사라져도 서버는 폐기 사실을 안다. Identity 는 기동·Wake 시와 주기적 재조정(§3.6)에서 `PENDING` 마커를 MUST 찾아 **마커 상태 확인과 경보만** 한다. 재조정은 제품 refresh 세션을 MUST NOT 삭제한다(`sid` 로 식별 가능해도 마찬가지. 현재 코드의 `TokenSessionJpaAdapter.java:60` `deleteByAccountId` 는 계정 전체를 지우므로 탈취 토큰·재로그인 세션 삭제 경로가 된다). `PENDING` 종료 조건은 §13.4 G-1 이다 |
| 4-1. 제품 세션 삭제 주체 | 제품 refresh 세션 삭제는 **클라이언트의 인증된 §9.2 호출 하나에서만** 발생한다(유일한 주체). 단 삭제는 MUST 요청이 가리키는 `sid` 가 현재 제품 세션의 `sid` 와 **일치할 때만** 한다. 불일치(옛 토큰의 재시도, 그 사이 재로그인으로 `sid` 교체)이면 새 세션을 지우지 않고 그 `sid` 마커 `DONE` 전환과 blacklist 만 수행한다(§13.4 G-2). §9.2 가 성공하면 Identity 는 해당 `sid` 마커를 `DONE` 으로 바꾸고 `ttl = 완료 시각 + 7일 + O-2` 를 부여한다(§8.5) |
| 5. 재시도 멱등 | 모든 단계가 멱등이다(§9.2, §9.6.4). 재시작·중복 호출은 안전하다 |
| 6. 서버 복구로 못 닫는 것 | Redis blacklist 는 access 토큰 원문이 필요하다. 서버측 pending 만으로는 등록할 수 없으므로 클라이언트가 보존 토큰으로 §9.2 를 다시 호출해야 닫힌다. 그동안 남는 위험은 §9.8 이다 |

#### 9.6.6 함수 구성 권고 (기존 Lambda 재사용 검토)

| 안 | 장점 | 단점 |
|---|---|---|
| (가) Snapshot 읽기 Lambda 에 폐기 경로 추가 | 같은 공개키·검증 코드, 함수 수 불변 | 한 역할이 Snapshot 데이터 읽기와 마커 쓰기를 함께 갖는다. 폐기 경로에 "데이터 읽기 금지"(§9.6.1)를 줄 수 없다. 읽기 함수 침해 시 데이터 노출에 더해 마커 오염까지 가능하다 |
| (나) OAuth Lambda 재사용 | 함수 수 불변 | 토큰·grant 쓰기 권한과 폐기 마커 쓰기 권한이 한 함수에 섞인다(§4.7 권한, §9.6.1). 권한 혼합이라 **불가** |
| (다) MCP 리소스 Lambda 재사용 | `kms:Sign`·Snapshot 데이터 없음 | MCP 도구 코드의 공격면이 큰 함수에 Snapshot 쓰기 경로가 붙고 `account_status` 읽기 권한과 섞인다 |
| (라) 별도 소형 폐기 Lambda | 권한이 마커 `UpdateItem` 하나. 침해 범위 최소 | 물리 함수 1개 증가. 단 검증 코드는 읽기 Lambda 와 같은 공용 모듈(레이어·번들)을 쓰므로 로직 중복·운영 부담은 작다 |

**추천 1개: (라) 별도 소형 폐기 Lambda.** (가)가 함수 수는 줄이지만 Owner 가 정한 "폐기 Lambda 는 데이터 읽기 금지"와 양립하지 않는다. (나)는 불가, (다)는 공격면이 크다. 버리는 것은 함수 1개 증가와 공용 검증 모듈 관리 비용이다. Owner 확인은 **O-14** 다.

**근거:** Owner 결정(2026-12-09) O-8 A1+B. DEC-102, DEC-106, DEC-108. 지적 MAJOR(서버 꺼짐 시 로그아웃 미정의).

### 9.7 로그아웃 상태 구분과 저장소별 부분 실패

**상태(클라이언트 표시와 서버 판정).**

| 상태 | 조건 | 표시 |
|---|---|---|
| 전체 로그아웃 완료 | 서버가 §9.2 3종 모두 성공으로 2xx 응답 | "로그아웃 완료"(이때만) |
| 서버 폐기 대기 | Snapshot 폐기(Lambda 200 또는 서버 1단계)는 확인됐으나 세션 삭제·blacklist 중 하나 이상 미확인 | "서버 폐기 미완료"(Snapshot 은 폐기됨) |
| 로컬 로그아웃 | 화면·일반 저장소는 로그아웃됐으나 서버 폐기 확인이 없음(서버 꺼짐·오프라인·Lambda 실패 포함). pending-revoke 표식이 남아 있음 | "서버 폐기 미완료"(Snapshot 도 미확인) |

**저장소별 부분 실패(서버 §9.2 경로).**

| 실패 지점 | 이미 된 것 | 응답 | 다음 동작 |
|---|---|---|---|
| 1 마커 실패 | 없음 | 503, 2·3 단계 미수행 | 클라이언트 재시도. 서버 꺼짐이면 §9.6 로 Snapshot 만 먼저 폐기 시도 |
| 2 세션 삭제 실패 | 마커 | 503, 3 단계 미수행 | 재시도(마커 단계는 변경 없이 성공) |
| 3 blacklist 실패 | 마커, 세션 | 503 | 재시도. 세션이 없어도 blacklist 단계는 보존 토큰으로 수행한다. 성공할 때까지 "서버 폐기 대기" |
| 2xx 이후 응답 유실 | 3종 모두 | 클라이언트는 미완료로 보임 | 재호출은 멱등. 완료 응답을 받은 뒤 표식 삭제 |

- 앞 단계는 되돌리지 않는다(§9.2). 재시도는 §9.4 의 클라이언트 재시도(횟수·간격 O-7)다. 서버가 요청 안에서 자동 재시도하지 않는다.
- 3 단계가 끝나기 전의 위험(잔여 access 수명)은 §9.8 이다.

### 9.8 기존 제품 Access Token 잔여 위험과 Redis 장애 (Owner 결정 항목 O-13)

blacklist 를 best-effort 로 두지 않는다는 결정에 맞춰 코드를 확인했다(제품 코드는 수정하지 않는다).

**확인한 사실(2026-12-09, 코드 읽기. 실행 NOT_RUN).**

| 항목 | 근거 | 사실 |
|---|---|---|
| Access TTL 값 | platform-core `app/src/main/resources/application.yml:17` (`${PLATFORM_IDENTITY_JWT_ACCESS_TOKEN_VALIDITY:}` 기본값 빈 값), `IdentityJwtProperties.java:13`(`@Positive long`), `JwtTokenProvider.java:55`(`now.plusMillis(accessTokenValidity)`). carelog-be `application.yml:36`(`${JWT_ACCESS_TOKEN_VALIDITY}`) | 코드에 기본값이 없고 환경 변수가 정한다. **실제 DEV 값은 이 조사로 확인하지 못했다(UNKNOWN, U-2)**. 예시 값은 900000ms(15분)이나 `carelog-be/.env.example:17`, `platform-services/docker-compose.identity-e2e.yml:84` 의 예시·e2e 값이며 운영값 근거가 아니다 |
| Gateway 의 blacklist 확인 | platform `RedisBlacklistService.kt:12-13`, carelog `RedisBlacklistService.kt:13-14` | `hasKey("blacklist:"+토큰 원문)` 한 번뿐이다 |
| Redis 오류 시(Finance 경로) | platform `JwtGlobalFilter.kt:96-112` | `DataAccessException` → 503 `identity_verification_unavailable`. **fail-closed 로 명시** |
| Redis 오류 시(그 외 경로) | platform `JwtGlobalFilter.kt:114-117`, carelog `JwtGlobalFilter.kt:81-96` | 오류 처리가 없다. Mono 오류가 전파되어 요청이 통과하지는 않는 것으로 읽히나(fail-open 코드는 없음) 응답 코드·동작을 정의·검증한 테스트는 확인하지 못했다(UNKNOWN, U-4). **명시적 fail-closed 계약은 아니다** |
| 로그아웃의 blacklist 위치 | platform-core `AuthServiceImpl.java:98-103`, carelog-be `:84-92` | 현재는 blacklist 가 세션 삭제보다 먼저다(이 계약 §9.2 와 반대) |

**잔여 위험.**

- 로그아웃 중 Redis 쓰기가 실패하면 blacklist 가 없는 채로 해당 access 토큰은 만료까지(최대 Access TTL, 값 UNKNOWN) 유효하다. 제품 refresh 는 세션 삭제로 막힌다.
- Redis 가 장애로 재시작·유실되면(영속성 설정 UNKNOWN) 이미 등록된 blacklist 키가 사라져 로그아웃된 토큰이 남은 수명 동안 다시 유효해질 수 있다. 이는 "조회 실패"가 아니라 "데이터 소실"이어서 Gateway 의 fail-closed 로는 막지 못한다.
- 서버 꺼짐 중 로그아웃하면 Wake 직후부터 클라이언트가 §9.2 를 재시도해 blacklist 를 등록하기 전까지 같은 위험이 있다.
- 따라서 **Redis 장애 중 기존 Access Token 의 즉시 차단은 현재 보장되지 않는다.** 최대 유효 시간은 Access TTL(UNKNOWN)이다. 이 계약은 이 위험을 수용 확정하지 않고 **O-13**(§16)으로 분리한다. 보안 계약을 약화하지 않는다.

**DEC-106 문구.** "3종 모두 성공해야 성공"은 유지한다(§9.3). 이 절은 3종이 성공한 뒤에도 남는 Access 수명(이미 발급된 토큰은 blacklist 로만 즉시 차단)과 Redis 소실 위험을 정의한다.

**근거:** DEC-106 [잠정], RPL-427, Owner 결정(2026-12-09) 로그아웃 순서. 기존 코드 항목(RPL-427 로그아웃 Redis 의존). 지적 MAJOR(서버 꺼짐 시 로그아웃 미정의, 거짓 성공, Snapshot 토큰 7일 잔존).

---

## 10. Identity Bridge (P1)

### 10.1 문제

OAuth Lambda 는 VPC 밖에 있어 Identity 에 닿는 경로가 없다. Gateway 의 내부 경로는 외부에 403 이다(`JwtGlobalFilter.kt:54-57`). 따라서 Lambda 가 Identity 를 직접 호출해 로그인을 확인하는 설계는 불가능하다.

### 10.2 방식: 서명 없는 1회용 핸드오프 (확정 방향: Owner 2026-12-09, O-1)

브라우저를 거치되 서명 확인서(서명된 증명서)를 쓰지 않는다. 이전 초안·Jira RPL-449 제목의 "브라우저 경유 단명 서명 확인서" 방식은 이 계약에서 폐기됐고, 기록은 DynamoDB 1회용 핸드오프 레코드로 대체됐다. Core 가 DynamoDB 에 1회용 레코드를 쓰고, 브라우저는 불투명 nonce 만 전달한다. 키가 필요 없다(§6.1 키 구성 변경과 무관).

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §10.2 핸드오프 기록 주체와 Consent 쓰기 주체.**
> - 이 절·G1·G2·§10.3·§17.2.b 에서 "Core 가 핸드오프를 기록·확정한다", "Core 가 `consentedAt` 을 쓴다"는 문구는 **Identity Lambda** 로 읽는다. `consentedAt` 은 Identity Lambda 서버 시계 값이다. 클라이언트 입력 시각은 여전히 신뢰하지 않는다(MUST NOT).
> - **Consent 쓰기 주체는 OAuth Lambda 단일이다(MUST).** `Consent#`·`ClientEpoch`·`AuthTx` 의 생성·갱신은 OAuth Lambda 만 한다(설계 §6.3 추천 채택).
> - Identity Lambda 는 handoff 행(`purpose=login_bridge`, `attribute_not_exists` 조건부 Put)만 쓴다. Identity Lambda IAM 에는 oauth-state 테이블의 Consent 쓰기 권한이 없다(설계 §4.4 IAM 표). `consentStore.record`(Identity 쓰기 전제)는 쓰지 않는다.
> - Identity 가 핸드오프를 쓰기 전 확인하는 `account_status = ACTIVE`·`devAiAccess = GRANTED` 는 빠른 거절이다. 최종 판정은 OAuth Lambda 가 소비 때 다시 한다(§10.2 4).
> - **G4 동의 확인 토큰 저장(MUST, MAJOR-2).** 발효 뒤 G4 동의 확인 토큰은 identity 테이블 항목에 해시로만 저장하고, 조건부 1회 소비한다(`attribute_not_exists(consumedAt)` 등, 설계 §6.1). 만료는 `expiresAt` 비교로 판정하며 TTL 은 정리 전용이다. **Redis 에 저장하지 않는다.** #116 의 `devai:consent:` 저장·GETDEL 소비 서술은 발효 뒤 이 블록이 우선한다. 단 #116 의 발급 API·스키마·no-store·Origin·300초 수명·만료·소비·불일치 403 통일·소비 결과 불명 시 성공으로 보지 않음은 유지한다. 403 통일의 근거는 저장소 중립 정책이다. 만료·소비·불일치 상태를 호출자에게 구분해 알리지 않아 토큰의 존재와 상태를 노출하지 않으며, 저장소가 Redis 든 DynamoDB 든 같다. 아래도 유지한다: 소비 결과 불명 시 핸드오프 미기록·같은 토큰 재전송 금지·동의 화면 재오픈, access 의 `jti` 없으면 401(§3.10 Dev AI 발급 클레임), 갱신 뒤 재시작, G5 scope 결합.

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §10.2 #116 통합 — G4·G5 동의 확인 토큰과 실제 scope 결합 (RPL-447, Owner 승인 2026-12-17, DEC-155·DEC-156).** #116(`claude/rpl-447-jti-scope-contract`, 검토 HEAD c8cfe82e)의 유효 변경을 이 블록으로 옮긴다. 기존 문구는 지우지 않는다. 발효 뒤 이 블록이 기존 §10.2 G2·G3·G4 문구와 충돌하면 이 블록이 우선한다. 원문 대응은 검수용 대응표(`t1-116-mapping.md`)에 있다.
> - **G4 발급 API(MUST, #116 원문 유지).** `POST /api/v1/auth/dev-ai/consent/token`(Core). Identity 로그인 세션 Bearer(§10.2.b 와 같은 출처. 출처는 Dev AI Access JWT, §10.2.b 개정)와 Origin(`DEV_AI_FE_ORIGIN`, 정확 일치, wildcard 금지)을 요구한다. 응답은 `Cache-Control: no-store` 다. 요청은 `{"clientId", "interactionUid", "scope"}` 이고 그 밖의 필드는 거부한다. 200 응답은 `{"consentToken": "<base64url 32바이트>", "expiresIn": 300, "client": {"name": "<고정 표의 앱 이름>", "scopes": "<정규화된 요청 scope>"}}` 다. 동의 화면은 `client.name` 과 `client.scopes` 만 표시한다(G5). 오류: 400 `INVALID_REQUEST`(형식 위반, 미등록 clientId, 상한 초과 scope), 401 `UNAUTHENTICATED`(Bearer 없음·무효, 또는 `jti` 없음·UUID 아님), 403 `CSRF_INVALID`(Origin 불일치), 403 `DEV_AI_NOT_GRANTED`, 503(Wake). 403 `RECENT_LOGIN_REQUIRED`(부록 M.3·M.7).
> - **결합 요소(MUST, #116 B안, DEC-155).** 토큰은 `accountId`, `jti`, `interactionUid`, `clientId`, `scope`(정규화 문자열)에 묶는다. 기존 Bearer 해시 결합을 대체한다. `jti` 는 access JWT 를 발급할 때마다 새로 만드는 난수 UUID(소문자 표준 36자)이며 그 토큰의 `jti` 클레임이다(§15 D-15). `jti` 는 토큰 식별자이며 로그인 세션 식별자(`sid`)가 아니다. `sid` 결합은 G-3 Owner 승인 뒤 별도로 한다.
> - **jti 규칙(MUST).** `jti` 가 없거나 UUID 가 아니면 발급 API 와 확정 API 두 경로에서만 401 `UNAUTHENTICATED` 로 거부한다. 전역 JWT 검증, Gateway, 제품 API, 로그아웃, 세션 정책은 바꾸지 않는다.
> - **갱신 뒤 재시작(MUST).** 동의 도중 access JWT 가 갱신되면 `jti` 가 바뀌므로 기존 확인 토큰을 재사용하지 않는다. 확정은 403 `CSRF_INVALID` 로 거부되고, 클라이언트는 발급 API 를 새로 호출해 동의를 처음부터 다시 시작한다.
> - **저장소 중립 보안 불변식과 Adapter 계약(MUST, 저장소 선택과 분리).** 아래 불변식은 어떤 저장소로 구현해도 지킨다.
>   - 발급 뒤 300초. 확정 성공 시 한 번만 소비한다(원자 1회). 서버에는 해시만 둔다. 토큰 원문은 로그·지표에 남기지 않는다.
>   - 검증(G2 호출마다): Origin 이 `DEV_AI_FE_ORIGIN` 과 정확히 같고, 토큰의 `accountId`·`jti`·`interactionUid`·`clientId`·`scope` 가 현재 access JWT 와 요청 값에 모두 일치하며, 만료 전이고 미소비일 때만 통과한다. 만료·소비·불일치는 구분하지 않고 모두 403 `CSRF_INVALID` 다. 410 `EXPIRED` 는 interaction 에만 쓴다.
>   - 소비 결과 불명(응답 유실·타임아웃): 성공으로 보지 않는다. 핸드오프를 쓰지 않는다. 같은 토큰을 재전송하지 않는다. 동의 화면을 다시 열어 새 토큰을 받는 것만 복구다.
>   - 403 통일의 근거: 원자 소비는 만료된 키와 소비된 키를 구분하지 못하고, 상태를 호출자에게 구분해 알리면 토큰의 존재와 상태가 노출된다. 이 근거는 저장소 종류와 무관하다.
>   - Adapter 계약: 정본 저장소는 `<env>-platform-identity` 의 해시 항목(§4.2)이다. 원자 소비는 ConsistentRead 조회 뒤 `attribute_exists`·`attribute_not_exists(consumedAt)`·`expiresAt > :now` 조건을 건 조건부 `UpdateItem`(`consumedAt = :now`) 하나로 한다(IAM 에 `DeleteItem` 이 없다). 비밀번호 로그인은 인증 증거 사용 기록과, Google 로그인은 연결 확인 검사와 하나의 `TransactWriteItems` 로 묶는다(부록 M.3·M.7). TTL 은 정리용일 뿐 판정 근거가 아니다(만료는 `expiresAt` 비교).
>   - 구 구현 예시(정본 아님): #116 원문의 Redis `devai:consent:` 키와 `GETDEL` 소비는 이전 구현 예시다. 정본 저장소는 DynamoDB identity 테이블(MUST, 위 G4 항목)이다. Redis 는 Owner 가 되돌릴 때만 재검토한다.
> - **G2 확정 요청(#116 원문, T1 정합).** 요청 `{"clientId", "interactionUid", "bindingHash", "consentToken", "scope"}`. `scope` 는 G5 정규화 형태만 받는다. 처리 순서: (1) Bearer 인증과 `accountId`·`jti` 확인(jti 규칙). (2) `account_status = ACTIVE`·`devAiAccess = GRANTED` 확인. 이어서 `revokedAfter`·`mcpRevokedAfter` 와 토큰 발급 시각 비교(P.6), 최근 로그인 확인(M.3·M.7). (2-a) 시계 검사 1차(§10.2 (k)(나): 역행·불연속(O-2 초과)·판독기 오류, 소비 전. 실패하면 토큰을 소비하지 않고 500 `GENERAL_FAILURE`). (3) G4 토큰 검증과 원자 1회 소비. 비밀번호 로그인은 인증 증거 사용 기록을 쓰고, Google 로그인은 연결 확인을 같은 트랜잭션에서 검사한다(부록 M.3·M.7). (3-a) 시계 검사 2차(소비 직후. 실패하면 토큰은 이미 소비되었으므로 500 `GENERAL_FAILURE`, 클라이언트는 새 토큰이 필요하다). `t` 는 2차 검사를 통과한 값만 쓴다. (4) 핸드오프 PutItem: `{nonceHash, accountId, bindingHash, clientId, scope, purpose = login_bridge, consentedAt = t, createdAt = t, expiresAt = t + 60, ttl}`(`scope` 는 G5 정규화 값), 조건 `attribute_not_exists(nonceHash)`. Core 는 `Consent#` 를 쓰지 않는다. (5) 응답. 확정 때 `scope` 가 토큰 레코드 값과 정확히 같지 않으면 403 `CSRF_INVALID` 다. 해제(`purpose = disconnect`) 경로에는 (2-a)·(3-a)를 적용하지 않는다.
> - **G2 오류 표(#116 변경).** 400 `INVALID_REQUEST`: 형식 위반, 알 수 없는 필드, scope 비정규 형태·빈 값, 미등록 clientId, 상한 초과 scope. 401 `UNAUTHENTICATED`: Bearer 없음·무효, `jti` 없음·UUID 아님(발급·확정 두 경로에서만). 403 `CSRF_INVALID`: Origin 불일치, 토큰 없음·만료·소비됨·불일치·재사용(구분하지 않는다). 403 `DEV_AI_NOT_GRANTED`: 계정이 ACTIVE 가 아니거나 `devAiAccess` 가 `GRANTED` 가 아니다(처리 (2) 계정 상태 실패, 본문 표와 같은 뜻). 403 `RECENT_LOGIN_REQUIRED`: 최근 로그인 또는 연결 확인 실패(발급·확정 두 경로, 동의 토큰 미소비, 부록 M.3·M.7). 410 `EXPIRED`: interaction 만료, 이미 consume 된 interaction 만. 503: Wake. 토큰 저장소 오류는 소비 여부 불명이며, 같은 요청 재전송이 403 이면 동의 화면을 다시 연다. 500 `GENERAL_FAILURE`: 그 밖의 실패, 시계 검사 1차(토큰 미소비)·2차(소비 후, 새 토큰 필요). 재시도는 새 확정 요청으로만 한다.
> - **G3 쿼리(#116 변경).** 쿼리는 `clientId`·`interactionUid`·`bindingHash`·`scope` 네 개뿐이다. `scope` 의 출처는 OAuth 가 `/authorize` 에서 클라이언트 허용 목록으로 검증하고 interaction 에 저장한 값이다(G5). 세대 값은 싣지 않는다(F114-M01). 쿼리 값은 서명되지 않는다. 위변조 방지는 G5 결합 체인이 맡는다. 화면의 scope 는 쿼리 값이 아니라 G4 응답의 `client.scopes` 를 쓴다. 앱 이름은 고정 표에서만 가져온다.
> **[후속 개정 RPL-446 / DEC-161 · 발효(DEC-170, 2026-12-18)]** 초기 지원 Claude·ChatGPT 우선, 최소 권한 후보 `mcp:read` 는 방향만 확정됐다. 실제 `clientId`·등록 방식·요청 scope·G5 표 값은 확인하지 못해 UNKNOWN 이며 값을 만들어 넣지 않는다. 부록 J.4.
>
> - **G5 앱 정보와 실제 scope 결합(MUST, #116 b2안, DEC-156).**
>   - 원칙: 화면은 권한 상한이 아니라 이번 OAuth 요청의 실제 scope 를 보여 준다. Identity 는 OAuth interaction 을 읽지 않는다(DEC-142 유지). 표시 → 동의 → 확정 → 발급 전체를 아래 결합 체인으로 검증한다. OAuth consume 의 최종 대조만으로 화면 표시가 신뢰된다고 가정하지 않는다.
>   - 고정 표: 키는 `clientId`, 값은 `{name, scopes_cap}`(앱 이름, 허용 scope 상한)이다. 위치는 Identity 코드 상수다. 기존 클라이언트 등록 구조가 있으면 그것을 우선 재사용한다. 새 DB·관리 콘솔은 만들지 않는다. 불변식: 허용 `clientId` ⊆ 표, 발급 scope ⊆ 상한. 표의 실제 값(앱 이름·상한)은 구현 전 Owner 가 확정한다(UNKNOWN). [DEC-177 · 2026-12-19 Owner 결정] `devai-claude` → `{name: "Claude (claude.ai)", scopes_cap: "mcp:read"}`. 실제 claude.ai 호환성은 DEV E2E 확인(UNKNOWN). [제안 · 발효 전 · 기본 꺼짐 · RPL-633] 문서 권한 스위치를 켰을 때만 쓰는 상한은 부록 T.2 다. 지금 상한은 `mcp:read` 그대로다. [제안 · 발효 전 · 기본 꺼짐 · RPL-605] 공식 앱 주소 두 개를 `clientId` 로 하는 행을 더한다: `https://claude.ai/oauth/mcp-oauth-client-metadata` → `{name: "Claude (claude.ai)", scopes_cap: "mcp:read"}`, `https://chatgpt.com/oauth/client.json` → `{name: "ChatGPT", scopes_cap: "mcp:read"}`. 문서 권한을 켰을 때의 상한은 부록 T.2 를 따른다. `clientId` 형식 검사는 기존 형식 `[A-Za-z0-9_-]{1,64}` 또는 이 두 주소와의 정확한 일치만 통과시킨다(MUST).
>   - scope 출처: OAuth `/authorize` 검증 → interaction 저장 → G3 쿼리. interaction 의 저장값이 권위다. `/authorize` 뒤에 바꾸지 않는다.
>   - 정규화(OAuth 와 Identity 가 같은 함수로 구현, 제안값, 구현 전 Owner 확정): (a) 공백으로 구분한 토큰 문자열. (b) 각 토큰은 1–64자, 허용 문자 `[A-Za-z0-9_.:-]`. (c) 빈 토큰·빈 문자열 거부. (d) 중복 제거. (e) 바이트 오름차순 정렬. (f) 단일 공백으로 잇는다. (g) 토큰 16개 이하, 결과 256바이트 이하. 비정규 입력은 고쳐 받지 않고 거부한다(G3). 같은 집합이면 입력 순서·중복과 무관하게 같은 문자열이 나와야 한다.
>   - 위변조 방지(결합 체인): (1) 화면 값은 G4 응답 `client.scopes` 이며 같은 값이 토큰 레코드에 저장된다. (2) 확정 요청의 `scope` 는 토큰 레코드 값과 정확히 같아야 하고, 다르면 403 `CSRF_INVALID` 다. (3) 핸드오프 PutItem 에 같은 값을 쓴다. (4) OAuth consume 은 interaction scope 와 정규화 후 정확 일치를 확인한다(§17.2.b). 쿼리가 위조되면 consume 이 거부된다. 따라서 발급 scope 는 사용자가 본 scope 를 넘지 못한다. 잔여 위험은 위조된 화면을 본 사용자가 거부당하는 것뿐이며, 발급 거부로 막힌다.
>   - 동의 이후 변경 거부: 동의 뒤 interaction scope 가 바뀌었거나 확정 scope 가 토큰 값과 다르면 거부한다. 새 `/authorize` 와 새 동의가 필요하다. 조용히 넓히지 않는다.
>   - fail-closed: 표 조회 실패, 정규화 실패, 미등록 clientId, 상한 초과, 검증 불가는 모두 거부한다. 발급·code·AS 세션을 만들지 않는다. 확정 때 `clientId` 를 표에서 다시 확인하고 scope 상한을 다시 본다(실패하면 400).
>   - 차단 시험(구현 PR, NOT_RUN): 미등록 clientId, 상한 초과 scope, 쿼리 scope 변조, 중복·순서가 다른 입력, 동의 뒤 scope 변경, 확정 본문 scope 불일치, consume 불일치 시 code·AS 세션 미발급.
> - **§17.2.b 변경(#116 원문).** 속성 `scope`(S, `purpose = login_bridge` 에서만, G5 정규화 값)를 추가한다. 소비 TransactWriteItems 단계에 interaction `scope` 정규화 후 정확 일치(불일치면 AS 세션·Grant 미발급)를 넣는다. 이 조건은 `purpose = login_bridge` 레코드용이다.
> - **§15 차이 행 D-15(#116 원문, 이 블록에서 정의).** 기준: `identity-token-contract.md` §4 의 Required `jti`. 현재 발급 access 토큰에는 `jti` 가 없다. 처리: access JWT 발급마다 새 난수 UUID `jti` 를 만든다. 검증 쪽은 부재를 계속 허용하고, 요구하는 곳은 G4 발급·확정 두 경로뿐이다. 근거: 동의 확인 토큰 결합용 최소 변경이다. `jti` 는 `sid` 가 아니다.
> - **시험(구현 PR, NOT_RUN).** 다른 `jti`·accountId·interactionUid·clientId·scope 재사용 거부, Refresh 뒤 재사용 거부, `jti` 없는 JWT 의 두 경로 401, 소비 응답 유실 뒤 재사용 거부, 동의 중 갱신 뒤 확정 403. FE 오류 처리는 이 저장소에서 확인하지 못했다(NOT_RUN).
> - **UNKNOWN 이월(#116 에서).** 고정 표 값(앱 이름·상한), 정규화 상수, 소비 저장소: 정본은 DynamoDB identity 테이블(MUST)이다. Redis 는 이전 구현 예시이며 Owner 가 되돌릴 때만 재검토한다, `GetItem` 권한 없이 `accountId` 가 반환되는지(T8), 만료 403 과 FE 오류 처리의 실제 구현.
> - 유지되는 안전 계약: 1회 소비, 300초, Origin 정확 일치, 403 통일, 소비 결과 불명 시 성공 아님, 같은 토큰 재전송 금지, no-store, Consent 쓰기는 OAuth 단일(§10.2 개정), 전역 JWT·Gateway·로그아웃 불변.
> - 유지되는 안전 계약: 동의 전 핸드오프 미기록(R2-3), 동의 세대 결합(S9), Consent 쓰기 단일 주체, OAuth 가 `consentedAt` 을 덮어쓰지 않음(G1).

**활성화 조건(MUST, 두 가지 모두).** (1) O-18 결정됨(2026-12-10). (2) Bridge 활성화는 구현·U-10 전체 Gate·별도 Owner 활성화 승인 이후에만 한다. 자격 확인 없이 열면 모든 `ACTIVE` 제품 계정이 MCP grant 를 받는다.

> **[개정 RPL-446 · Owner 메시지 2026-12-17 · 발효(DEC-170, 2026-12-18)] 계정 혼동 방지 (MAJOR, 독립 검수 판정).** 아래 1단계의 "AS 세션과 동의 기록이 있으면 Identity 로그인을 거치지 않는다"는 읽기는 **폐기한다**.
> - 아래 1회 예외를 제외하고, 모든 `/authorize` 는 Identity 로그인 브리지를 거쳐 계정을 정한다(MUST).
> - AS 세션만으로 계정을 정하지 않는다(MUST NOT). 공용 기기에서 이전 계정의 AS 세션이 남아 있으면 다른 사람 계정으로 MCP 연결이 발급되는 것을 막기 위함이다.
> - 동의 화면에 연결될 계정 식별 정보를 일부 가려서 표시한다. [2026-12-23 Owner 결정 DEC-203, RPL-644 · 계약 발효 전] 이전 문구는 "Owner 결정 대기"였다. 가리는 방식은 이 결정에 없으므로 여기서 정하지 않는다.
> - **[폐기·대체: DEC-168 · 2026-12-18 방향 수용] 아래 로그인 세션 1회 재사용 표식(LoginOnce#, 수명 300초)은 PR #517(미병합) 구현에서 런타임 호출이 없고 IAM 권한이 없다(login-once.mjs 는 폐기 모듈로 남음, OAUTH-LAMBDA.md "폐기"). 연속 인가 트랜잭션 AuthTx#(A23)가 대신한다. 이 블록의 원문과 "승인 보류" 문구는 이력으로 남긴다.**
> - **[2차 구현 반영(결정 아님, 발효 시 Owner 확인) · 2026-12-17] 로그인 세션의 1회 재사용 (MUST).** Identity 로그인 핸드오프 step2 가 성공하면 OAuth 서버는 그 브라우저(bindSecret 결합)와 계정·클라이언트에 대해 1회용 표식을 기록한다(수명 최대 300초). 다음 `/authorize` 한 번이 이 표식을 원자적으로(조건부 삭제) 소비할 때만 AS 세션을 재사용해 Identity 로그인을 건너뛸 수 있다.
> - 표식이 없거나, 이미 소비됐거나, 만료됐거나, 계정·클라이언트가 다르거나, 읽을 수 없으면 `/authorize` 는 AS 세션 유무와 상관없이 Identity 로그인 브리지(바인딩 검사 포함)를 거친다(MUST).
> - 동의 재사용으로 동의 화면을 생략하는 것은 별개로 유지한다. 계정은 매번 Identity 로그인이 정한다.
> - 동시에 들어온 `/authorize` 는 하나만 표식을 소비한다. 동의 단계로 재개되는 요청은 이 규칙으로 다시 막지 않는다(반복 루프 방지).
> - 표식 수명 300초는 **Owner 확인 대기**다.
> - **잔여 위험 (구현 검수 R5-m1과 같은 건, 미해결, Owner 결정 대기).** A 가 step2 뒤 재시작하지 않고 떠나면, 300초 안에 같은 브라우저와 같은 client 를 쓰는 B 가 A 의 표식을 소비할 수 있다. 이 위험이 해결되기 전까지 이 1회 예외는 발효 승인 대상으로 보지 않는다.
> - 해결 방향 후보(고르지 않음):
>   - (a) 재시작 대신 원래 interaction 을 이어간다. §10.2.c 의 (c) 재시작 절차를 바꾸는 방식이다. **작성자 추천안.**
>   - (b) 표식을 interaction 또는 state 에 묶고, code 를 발급할 때 삭제한다.
>   - (c) 표식 창을 줄인다.
>   - (d) 위험을 수용한다.
> - 작성자 추천: 잔여 위험 해결 전 승인 보류(묶음 A15). 해결 방향 선택은 Owner 결정이다.
> - **[3차 상태 갱신 · 2026-12-17 · 발효(DEC-170, 2026-12-18)] 해결 방향 (a) 채택.** 원래 interaction 을 이어가는 (a)를 채택한다. 근거: Main 결정, Owner 지시 "R5-m1을 같은 변경 범위에서 종결"에 따른다. 구현 PR oh-my-ai #517(draft, base #501), HEAD 7db9d3bf26636c2e7a45dd70775d6ab566d7c8f7. 독립 검수 2라운드 MERGE_READY(gate, 지적 0), CI 7/7 success.
> - 이 방향은 §10.2.c 재시작 절차 (c)를 바꾸므로, 발효 전에 그 절의 문안 반영이 필요하다(미반영).
> - 구현과 시험이 끝나기 전까지 이 1회 재사용 규칙은 발효 승인 대상으로 보지 않는다. 위의 "잔여 위험 해결 전 승인 보류" 판단은 그대로 유효하다.
> - **[4차 Owner 확정 · DEC-168 · 2026-12-17 · 발효(DEC-170, 2026-12-18)] 해결 방향 (a) + 명시 동의 확인.** V0.1 은 새 `/authorize` 요청마다 Identity 재인증과 명시적 동의 확인을 수행한다. Google 로그인의 재인증 부분만 M.7 연결 확인으로 예외를 둔다. 새 로그인과 명시적 동의는 유지한다. 이로써 1회 표식 재사용과 이전 계정 세션 문제는 재인증 경로에서 닫는 것으로 정한다. 구현 PR oh-my-ai #517(draft, base #501), HEAD 7db9d3bf26636c2e7a45dd70775d6ab566d7c8f7. 독립 검수 2라운드 MERGE_READY(gate, 지적 0), CI 7/7 success.
> - 확정 조건: 이전 계정 세션·1회 표식 재사용 차단, AuthTx 와 인증 계정의 정확한 결합, 사용자 간 ClientEpoch 간섭 방지, 기존 Grant 불필요 폐기 금지, Origin·CSRF 검증 유지, G1(b) 재동의 생략 정책과의 불일치 정리(위 G1 블록 4차 문단), 기존 테스트 약화 없이 신규 흐름과 회귀 검증.
> - `LoginOnce#` 1회 표식은 제거 예정이다. 따라서 IAM·운영 문서 영향은 **구현 후 확인**으로 표시했다. 5차: 구현에서 `LoginOnce#` 는 런타임 미사용이며 IAM 에서 제거됐다(OAUTH-LAMBDA.md 근거, 검수 결과 인용). §17 권한 매트릭스 반영은 확인 대상이다.
> - [폐기·대체 · 2026-12-18 · 발효(DEC-170, 2026-12-18)] 위 R5-m1 "잔여 위험 해결 전 승인 보류" 문구는 DEC-168 로 폐기·대체됐다. 승인 보류 문구는 이 항목으로 대체된다. 발효 승인은 A23(구현 검수 통과, 발효 전 승인 대기)으로 받는다.
> - 인증과 동의를 분리해 기존 동의를 재사용하는 B안은 향후 UX 개선 과제다.


1. `/authorize` 에서 AS 세션이 없거나, 있어도 해당 client 에 대한 동의 기록(§4.7)이 없으면 OAuth Lambda 는 브라우저를 Identity 로그인으로 보낸다(서버가 꺼져 있으면 Wake, 브라우저 단계에서 READY 를 기다린다. `/token` 에는 Spring 이 끼지 않는다).
2. 사용자가 Identity 에서 로그인하면 Identity 는 MUST 먼저 client 와 계정을 보여 주는 명시적 동의 화면을 띄운다(MUST). 동의 전에는 핸드오프를 기록하지 않는다(R2-3). 동의 기록(clientId·accountId)은 grant 발급 조건이다(§4.7 refresh 발급 정책). 동의 후 Identity 는 MUST DynamoDB 사본에서 `account_status = ACTIVE` 와 `devAiAccess = GRANTED`(§3.10)를 확인한 뒤 핸드오프 레코드 `{nonce 해시 → accountId, 인가 요청 결합값, clientId, consentedAt, exp}` 를 기록한다(DEC-131, G1). `consentedAt` 의 기록 주체는 Core 다(MUST, Owner 2026-12-16 확정 시각 유지 승인, D3). Core 는 확정 API 에서 자기 서버 시계 값을 쓴다. 확정 API 는 아래 「로그인 Bridge 확정 API」(G2)가 정한다. OAuth 는 consume 때 이 값을 검증하고 그대로 `Consent#` 에 쓴다(MUST, `:now` 로 덮어쓰지 않는다). 이 쓰기는 기존 consentVersion 원자 조건 검사(consent-store TransactWrite, DEC-131, §10.2.c)를 그대로 따른다. Core 는 `consentedAt` 을 클라이언트 입력으로 받지 않고 자기 서버 시계 값만 쓴다(MUST NOT 클라이언트 값). 핸드오프 `consentedAt` 은 확정 시각이며 interaction 생성 시각이나 클라이언트 입력값으로 대체하지 않는다(MUST NOT). 재시도 규칙은 G1 이 정한다. 신호 전달 경로는 G1·G2 로 정한다. Core 가 확정 API 에서 핸드오프에 확정 시각 `consentedAt` 을 쓰고, OAuth 가 consume 때 검증해 `Consent#` 에 저장한다(G1). `exp - 기록 시각 ≤ 60초` 가 MUST 다. 재동의 경로는 §10.2.c(RC-11·RC-12, 10.2.c-2·10.2.c-3)가 우선한다.
3. 브라우저는 불투명 nonce 만 고정 콜백 경로 `{OAUTH_HOST}/oauth/login/callback` 으로 전달한다(D4, 아래 "로그인 콜백 계약"). nonce 는 MUST 32바이트 암호학적 난수(base64url)다.
4. OAuth Lambda 는 MUST DynamoDB 조건부 consume(아직 소비되지 않았고 만료 전일 때만 성공)을 하고, 결합값이 대기 중인 인가 요청과 일치하는지 확인하고, `account_status`, `devAiAccess`(§3.10), `consentedAt > mcpRevokedAfter` 를 같은 ConsistentRead 로 다시 확인한다. 하나라도 실패하면 동의 기록과 AS 세션을 만들지 않는다(MUST).
5. 성공하면 AS 세션을 만든다. AS 세션에는 MUST 생성 시각을 기록하고 수명 상한을 둔다. 상한은 **절대 8시간**이다(O-12 결정, 2026-12-10).

> **결정(O-12, 2026-12-10 Owner, RPL-449).** AS 세션은 생성 시각 기준 **절대 8시간**이고 갱신하지 않는다(자동 연장 없음). 폐기는 수명이 아니라 `mcpRevokedAfter`·`devAiAccess` 판정(§3.10)이 맡는다. oidc-provider 가 절대·무갱신 수명을 지원하는지는 **UNKNOWN** 이다(구현 전 확인, 확인 전 NOT_RUN).
>
> **결정(DEC-138·DEC-139·DEC-140, 2026-12-11 Owner 직접 채택).** 동의 재사용 상한은 동의 시각(`consentedAt`) 기준 **8시간**이다. 상한이 지나면 그 동의는 재사용하지 않고 새로 동의를 받는다. 동의 기록 보관 기간은 `consentedAt + 8시간 + 90일 + 10초`이며, 판정에 쓰지 않는 보관 값이다. 연결을 해제한 뒤 다시 연결하면 새로 동의해야 한다.
>
> **기간 구분(본문 설명, DEC 없음).** 아래 네 값은 서로 다른 기간이며 서로 대체하지 않는다. (1) 로그인(AS) 세션 수명 8시간(O-12). (2) 동의 재사용 상한 8시간. (3) 동의 기록 보관 `consentedAt + 8시간 + 90일 + 10초`. (4) refresh 수명 90일. RFC 7009 토큰 폐기(`/revoke`)는 §10.2.d 를 따른다(제시 RT 가 속한 회전 사슬 폐기, 동의 불변). 완화하지 않으며 사용자 연결 해제와 구분한다. 연결 해제는 accountId+clientId 의 family 를 폐기하는 별도 동작이다(§17.7.b F절 제안, 미확정).
>
> **책임 분리(DEC-142 개정, Owner 2026-12-16. DEC-142 본문은 고치지 않고 개정 줄만 추가한다).** 아래 표가 기준이다. Identity 에 OAuth oauth-state 조회 권한을 주는 방식은 **제외됨**이다. Core 는 interaction 을 읽지 못하며 uid 를 인증 수단으로 쓰지 않는다(MUST NOT).

| 책임 | Core(Identity) | OAuth | 근거 |
|---|---|---|---|
| 사용자 인증 | 맡음 | 맡지 않음 | Identity 로그인 |
| 자신의 세션·CSRF 검증 | 맡음 | 맡지 않음 | 동의 제출·해제 요청 |
| 명시적 동의 화면 | 맡음(사용자 확정 신호만 전달) | 맡음(동의 기록 소유) | §10.2 2단계 |
| interaction 유효성·만료·client·브라우저 결합 최종 검증 | 맡지 않음(읽지 못함) | 맡음 | DEC-142 개정 |
| `consentedAt`·동의 기록(`Consent#`) | 확정 서버 시각을 핸드오프에 기록(G1) | 검증 후 그 값을 `Consent#` 에 저장(consentVersion 원자 조건) | D3(Owner 2026-12-16 확정 시각 유지), DEC-131 |
| 핸드오프 결합 검증(bindingHash 재계산, accountId 일치) | 저장만 | 맡음 | M-9, 아래 uid 항목 |
| oauth-state 조회 권한 | 없음(권한 0) | 있음 | §17.3. 조회 권한 부여는 제외됨 |

**로그인 콜백 계약(D4, RPL-447·RPL-464, DEC-142 개정. Owner 2026-12-16 승인).**
- **고정 경로(MUST).** 콜백은 `{OAUTH_HOST}/oauth/login/callback` 한 곳뿐이다. 요청마다 콜백 주소를 받지 않는다(열린 리디렉트 금지). 배포 전에 Identity 설정과 OAuth 설정이 같은 값인지 검사한다.
- **nonce 전달(MUST).** 쿼리 파라미터 `nonce`(base64url, 32바이트 CSPRNG)로 보낸다. fragment 와 POST 리다이렉트는 쓰지 않는다. 만료는 기록 뒤 60초 이내(`exp`), 소비는 원자적 1회다(조건부 UpdateItem). 저장은 해시만 한다. 이 규칙은 §17.2.b·§10.3 의 기존 조건식을 재사용한다.
- **노출 점검(MUST).** nonce 는 쿼리로 API Gateway·Lambda·접근 로그·브라우저 기록에 닿는다. 구현 PR 은 각 면의 로그 형식과 설정이 쿼리 원문과 nonce 를 남기지 않음을 확인하고 결과를 남긴다(확인 전 NOT_RUN). 점검 대상 면은 성공 콜백과 실패 콜백, API Gateway 접근 로그, Lambda 이벤트 로깅, 프록시 추적, 브라우저 기록이다. 이 점검의 담당은 Infra 다(G8). 브라우저 Referer 누출은 `Referrer-Policy: no-referrer` 로 막는다.
- **소비 후 이동(MUST).** 콜백이 성공하면 nonce 없는 URL 로 303 이동한다. 실패하면 이동하지 않고 오류로 답한다. 그때 주소에 남는 nonce 는 이미 소비됐거나 60초 안에 만료된다. 성공·실패 결과를 쿼리에 싣지 않는다.
- **uid·bindingHash(MUST).** OAuth 가 Identity 로 보내는 리다이렉트에 `uid` 와 `bindingHash` 를 싣는다. Core 는 핸드오프 레코드에 저장만 하고 인가 판단에 쓰지 않는다. 소비할 때 OAuth 가 쿠키와 `uid` 로 `bindingHash` 를 다시 계산해(M-9, `computeBindingHash`) 저장값과 비교한다. `uid` 자체를 인증 수단으로 쓰지 않는다(MUST NOT). **인증된 Handoff 와 사용자·interaction 결합(MUST).** uid 단독 전달은 인증 근거가 아니다. 소비 시 OAuth 는 다음을 모두 검증한다. (a) 쿠키로 `bindingHash` 를 재계산해 저장값과 일치, (b) 핸드오프 레코드의 `accountId` 가 해당 interaction 의 사용자와 일치, (c) 핸드오프가 nonce 로 인증되고 미소비·미만료. 하나라도 실패하면 AS 세션을 만들지 않는다.
- **return_to·state(MUST).** return_to 와 임의 리다이렉트는 금지한다(MUST NOT). 돌아갈 곳은 OAuth 서버 측 interaction 레코드가 정한다. state 는 uid 결합으로 대신한다.
- **쿠키(MUST).** 두 쿠키를 쓴다. (1) 인가 결합 쿠키 `__Host-devai_bind`(M-9 결정)는 그대로 둔다. OAuth 도메인 전용, `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`, `Domain` 없음. (2) interaction 쿠키 `_interaction`(Owner 원문의 이름)은 OAuth 호스트 전용이며 `HttpOnly`, `Secure`, `SameSite=Lax` 를 MUST 로 유지한다. `Lax` 는 최상위 GET 303 리다이렉트에서 전송되어야 하므로 `Strict` 는 쓰지 않는다. 실제 콜백(최상위 GET 303)과 호환되는지는 구현 PR 의 수용 시험으로 확인한다(확인 전 NOT_RUN). Core 는 두 쿠키를 읽지도 쓰지도 않고 로그에도 남기지 않는다. Core 의 oauth-state 권한 0(§17.3)은 유지한다.
- **민감 응답 캐시 금지(MUST).** 콜백 응답, 동의 화면 응답, 핸드오프 응답은 `Cache-Control: no-store` 를 MUST 로 붙이고, `Referrer-Policy: no-referrer` 를 함께 준다. nonce·쿠키 값·bindingHash 원문은 본문·로그·캐시에 싣지 않는다(MUST NOT).
- **차단 시험(수용 기준, 구현 PR 에서 검증, MUST).** (1) 동의 우회: 동의 기록 없이 또는 동의 화면을 건너뛴 핸드오프 소비 거부. 확정 요청의 확인 토큰(G4) 없음·불일치·만료·재사용과 Origin 불일치 거부(CSRF). (2) 다른 사용자 interaction: 핸드오프 `accountId` 와 interaction 사용자 불일치 거부. (3) nonce 재사용·만료: 2회째 소비와 60초 경과 후 소비 거부. (4) 중복 발급: 같은 동의·interaction 에서 Grant·AS 세션 중복 발급 없음. (5) 해제 후 재사용: 연결 해제 뒤 이전 동의로 인가 거부(§10.2 동의 유효성 계약 (c)). grant 폐기 검사는 §4.7 검증 3단계를 그대로 참조한다. (6) 잘못된 콜백: 고정 경로 밖의 콜백 주소와 return_to 포함 요청 거부. (7) 인증정보 노출: 로그·응답·캐시·Referer 에 nonce·쿠키 값·bindingHash 원문 없음. 추가 시험: `_interaction` 의 `Lax` 가 최상위 GET 303 에서 전송되는지(호환성), bindingHash 불일치 거부, uid 쿠키 누락 거부, 쿼리 nonce 가 로그에 남지 않음, SecurityFilterChain·D-2 회귀 없음.

**차단 시험 담당 매핑(G11).**

| 시험 | 주 담당 | 확인하는 쪽 |
|---|---|---|
| (1) 동의 우회·확인 토큰 | Identity(확정 API, 토큰) | OAuth(consume 조건 `consentedAt` 존재·미래 거부) |
| (2) 다른 사용자 interaction | OAuth | OAuth(`accountId` 와 interaction 사용자 대조) |
| (3) nonce 재사용·만료 | OAuth | OAuth(조건부 consume) |
| (4) 중복 발급 | OAuth | OAuth(`handoffConsumedAt`, `Consent#` 조건) |
| (5) 해제 후 재사용 | OAuth | OAuth(§10.2 동의 유효성 (c)) |
| (6) 잘못된 콜백 | OAuth | OAuth(고정 경로, return_to 거부) |
| (7) 인증정보 노출 | Identity(응답·로그), OAuth(콜백 응답·로그) | Infra(G8 점검) |
- **#472·#110 불변조건과의 대조(MUST).** 이 절은 동의 세대(`consentVersion`)와 토큰 발급 불변조건을 바꾸지 않는다. 발급은 §10.2.a S3 의 TransactWriteItems 안 `Consent#` ConditionCheck 와 세대 전환 불변식(F110-R7M01, 구현 방식은 #472 가 정함)을 따른다. 토큰 쓰기 경로의 Grant 폐기 검사는 §10.2.a 의 폐기 조건(`consentedAt <= :d`)을 그대로 쓴다. 근거 한계: §7.5 는 Snapshot 읽기 검증 순서이며 Grant 재확인 규칙이 아니므로 근거로 인용하지 않는다.
- **발효 순서(MUST).** 계약 개정 → 독립 GATE 검수 → Owner 승인·정책 발효 → Identity·OAuth 구현 → 실제 E2E. 발효 전에는 구현하지 않는다. 이 PR 은 계약 개정 단계다.
- **미확정 사항(PR 본문에 기록).** D3 재시도 규칙은 G1 로 정했다. 구현 PR 에서 확인할 것: consume 과 `Consent#` 쓰기의 원자화(G1), G5 표 내용, `APPROVAL_PENDING` 매핑(§3.10). interaction 생성 시각은 쓰지 않는다.
  - G6: 미정: 주제 원문이 이 Writer 의 기록에 없어 정의할 수 없다. 수용 기준: Owner 또는 Main 이 주제를 확정한 뒤 이 줄에 한 줄 정의와 수용 기준을 추가한다.
  - G7: 미정: 주제 원문이 이 Writer 의 기록에 없어 정의할 수 없다. 수용 기준: Owner 또는 Main 이 주제를 확정한 뒤 이 줄에 한 줄 정의와 수용 기준을 추가한다.
  - G9: 미정: 주제 원문이 이 Writer 의 기록에 없어 정의할 수 없다. 수용 기준: Owner 또는 Main 이 주제를 확정한 뒤 이 줄에 한 줄 정의와 수용 기준을 추가한다.
  - G10: 미정: 주제 원문이 이 Writer 의 기록에 없어 정의할 수 없다. 수용 기준: Owner 또는 Main 이 주제를 확정한 뒤 이 줄에 한 줄 정의와 수용 기준을 추가한다.

**G1. 동의 시각 기록 방식(MUST, RPL-447 구현 전 계약 공백, Owner 2026-12-16 확정 시각 유지 승인).**
- **기록 주체.** Core 가 확정 API(G2)에서 핸드오프를 쓸 때 `consentedAt = t` 를 자기 서버 시계로 쓴다. `t` 는 같은 쓰기의 `createdAt` 과 같은 값이다. `consentedAt` 의 존재 자체가 확정 표식이며 별도 표식 속성은 두지 않는다. 클라이언트가 보낸 시각은 신뢰하지 않는다(MUST NOT).
- **OAuth 검증(consume 때, 원자 조건).** 기존 만료 조건 `expiresAt > :now`(`expiresAt = createdAt + 60초`)와 시계 오차 O-2(10초, §5.5)를 쓴다. 미래 시각 거부는 조건식 `consentedAt <= :nowPlusO2`(`:nowPlusO2 = OAuth 시계 now + O-2`)로 둔다. 사용자 결합(`bindingHash`, `clientId`, `accountId`, interaction)은 기존 조건과 (2)의 accountId 분기로 검사한다. 하나라도 실패하면 AS 세션·Grant 를 만들지 않는다.
- **저장(값 그대로).** 검증을 통과한 `consentedAt` 값을 `Consent#` 에 그대로 쓴다. OAuth 의 `:now` 로 덮어쓰지 않는다(MUST NOT). 이 값은 Core 가 확정한 시각이므로 consume 시각과 다르다. consume 시각은 핸드오프의 기존 1회성 표식 `consumedAt`(기존 계약, 새 필드 아님)과 interaction 의 `handoffConsumedAt` 에만 둔다.
- **consume 단계(두 단계, 순서 고정).** (1) 핸드오프 조건부 UpdateItem: 조건은 기존 조건(`attribute_exists(nonceHash) AND attribute_not_exists(consumedAt) AND expiresAt > :now AND bindingHash = :binding AND clientId = :clientId`)에 `attribute_exists(consentedAt) AND consentedAt <= :nowPlusO2` 를 더한다. `consumedAt = :now` 만 쓰고 `ALL_NEW` 로 `accountId`·`consentedAt` 을 받는다. 세대 값은 이 응답에 없다. (2) TransactWriteItems 한 번: interaction 의 `handoffConsumedAt` 부재 조건과 `handoffConsumedAt = :now` 쓰기, interaction `accountId` 분기(아래), `Consent#` 세대 조건과 기록(아래 세대 신뢰 기준), `Consent#` 에 `consentedAt` 저장.
- **최초 사용자 결합 두 분기(F114-m01, 이전 승인본 1dfafae 문장 복원).** (i) interaction 의 `accountId` 가 없으면 부재 조건(`attribute_not_exists(accountId)`)으로 핸드오프의 `accountId` 를 interaction 에 원자적으로 고정한다. (ii) interaction 의 `accountId` 가 이미 있으면 핸드오프의 `accountId` 와 정확히 일치할 때만 통과하고, 불일치면 거부한다(fail-closed). 두 분기 모두 G1 의 두 번째 TransactWrite 안에서 결정한다.
  - 같은 쓰기 경계에서 §10.2.c-4 의 ClientEpoch 와 고정 `consentVersion` 원자 비교 조건도 함께 유지한다. 계정 확정 경로(AuthTx 가 세대 `S` 를 이미 고정한 경우)는 `Consent#` 의 세대가 `S` 와 같을 때만 통과한다. 미확정 경로의 세대 기록은 아래 (b)를 따른다.
- **세대 신뢰 기준(F114-M01, F114-R3-m01·m02).** 세대는 OAuth 서버 기록(interaction·AuthTx 와 `Consent#`)에서만 읽는다(MUST). 핸드오프에는 세대 값을 싣지 않으며 핸드오프 응답(`ALL_NEW`)에도 없다. Core 나 브라우저가 전달한 세대 값은 권위값이 아니다(MUST NOT). 세대 규칙은 §10.2.c-4 의 기존 계약(최초 고정, 세대 전환 불변식, 재동의, 재시작)을 그대로 재사용하며 새 저장소·상태 머신을 만들지 않는다.
  - (a) 기준 시점: 계정을 모르는 최초 `/authorize` 가 만든 interaction 이 ClientEpoch 를 기록한다. (2)는 현재 ClientEpoch 가 그 값과 같을 때만 통과한다. 다르면 그 인가는 새 값을 고정하지 않고 거부한다(§10.2.c-4, "변경 이전에 시작된 요청").
  - (b) 부재 조건: 기존 `Consent#` 행이 없으면 조건은 행 부재(`attribute_not_exists`)다. 이때 (2)는 신규 세대를 기록한다. 같은 쓰기에서 `Consent#` 를 새 무작위 128비트 `consentVersion` 과 `consentedAt`(핸드오프 값)으로 만든다. 기존 `Consent#` 가 있으면 이 consume 은 재동의다. 세대 전환 불변식(§10.2.c-4)에 따라 새 `consentVersion` 과 ClientEpoch 증가를 같은 원자 쓰기로 적용한다(쓰기 방식은 구현 PR #472 가 정한다).
  - (c) 재시작 절차: (2)가 성공하면 그 consume 의 같은 쓰기에서 현재 AuthTx 를 기존 상태 값 `종료`로 바꾼다. AS 세션은 기존 흐름대로 만든다. 클라이언트는 그 뒤 새 `/authorize` 를 한 번 시작한다. 새 AuthTx 는 방금 기록된 세대를 확정 경로로 고정하며, 활성 동의이므로 동의 화면을 다시 띄우지 않는다. 정상 최초 로그인은 이 한 번의 재시작으로 끝나고 반복 거부되지 않는다. 재시작 뒤 실패하면 자동 재시도하지 않고 실제 실패로 반환한다.
  - 거부된 경우의 복구도 새 `/authorize` 에서 처음부터 다시 시작하는 것뿐이다. 세대를 바꾸지 않는 해제는 (k)·(f2)·(f3) 마커 규칙이 막는다.
> **[개정안 · 발효 전 · DEC-168 구현 방식 · Main 결정 2026-12-17 · Owner 발효 승인 대기] 재개 트랜잭션.**
> - 로그인 핸드오프 2단계가 성공하면, 같은 쓰기 안에서 (1) 옛 인가 트랜잭션을 닫고 (2) 같은 로그인 상호작용·재인증된 계정·클라이언트·resource·scope 에 묶인 새 인가 트랜잭션을 연다. 두 기록은 하나의 조건부 트랜잭션으로만 쓰며, 한쪽만 반영되는 상태는 없다.
> - 재개된 동의 단계는 새 트랜잭션으로만 진행한다. 닫힌 옛 트랜잭션, 이미 소비된 로그인 1회 표식, 다른 계정의 세션으로는 code 를 발급하지 않는다.
> - 새 트랜잭션은 1회용이며 수명은 기존 인가 트랜잭션 규칙을 따른다. 사용자별 변경 표식 판정(§10.2.c-4 개정 블록)과 클라이언트 에폭 비간섭은 그대로다.
> - 새 트랜잭션 키는 cid 에서 결정적으로 파생한다(`cont-<sha256(cid)>`). [정정 2026-12-18: 원문은 "cid 와 상호작용 uid"였다. 로그인 시작 uid 와 재개 동의 uid 가 달라 uid 는 키에 넣지 않는다(구현 사실, 실측 근거). 구현 PR oh-my-ai #517, HEAD 7db9d3bf…]
> - **[정정 · 5차 · 구현 사실] 구현: cid 만으로 파생한다(근거: 로그인 시작 uid 와 재개 동의 uid 불일치 실측).** 연속 AuthTx 키는 `cont-<sha256(cid)>` 이며 uid 는 키에 넣지 않는다. 연속 AuthTx 는 `attribute_not_exists` 조건부 UpdateItem 으로 만들며(새 Put 권한 없음), `ttl = expiresAt` 이다. 구현 PR oh-my-ai #517(draft, base #501), HEAD 7db9d3bf26636c2e7a45dd70775d6ab566d7c8f7, 독립 검수 2라운드 MERGE_READY(gate, 지적 0), CI 7/7 success. 위 원문 문장은 삭제하지 않고 이 정정으로 구현 사실을 덧붙인다.

- **소비 뒤 실패 복구(F114-R2-m01).** 소비 표식(`consumedAt`, interaction `handoffConsumedAt`)이 기록된 뒤 AS 세션 생성이 실패하면, 같은 핸드오프로도 새 핸드오프로도 재시도하지 않는다. interaction 당 consume 은 1회이므로 둘 다 거부된다. 복구 조건은 사용자가 새 `/authorize` 에서 처음부터 다시 시작하는 것뿐이다. 이 경우 Grant·AS 세션은 만들어지지 않았으므로 상태 불일치가 남지 않는다(fail-closed).
- **Owner 결정 반영.** D3 의 "실제 사용자가 동의를 확정한 서버 기록 시각" 원문을 따른다. 이전 초안의 consume 시각 안은 철회한다. 기존 D3 결정과 보안 불변식(만료·시계 오차·사용자 결합·consentVersion 원자 조건)은 유지한다. 신규 시계 서비스나 저장소는 추가하지 않는다.
- **구현 PR 확인 항목.** oauth-state Interaction 의 `handoffConsumedAt`·`accountId` 속성(§17.2.c 반영), 두 테이블에 걸친 쓰기 권한(§17.3), 원자화 여부.

> **[개정 RPL-446 · Owner 2026-12-17 조건부 승인(A안) · 발효(DEC-170, 2026-12-18)] G1(b) 재동의 생략.** 아래 조건을 모두 만족하면 재동의 화면을 다시 띄우지 않고 기존 동의를 재사용한다.
> - 조건: 해제 마커가 없고, `consentedAt` 기준 재사용 창(8시간, §10.2 동의 유효성 계약 (a)) 안이며, `resource`·`scope` 가 같다.
> - 동작: `Consent#` 행과 세대(`consentVersion`)를 바꾸지 않는다. AuthTx 를 그 세대에 고정한다. 핸드오프 `consentedAt` 은 기록하지 않는다.
> - 불변식: 재동의 생략은 세대 신뢰 기준 (a)~(c)·(k)·(f2)·(f3)을 대체하지 않는다. 해제 뒤 기존 동의 재사용 금지(§10.2 동의 유효성 계약 (c))는 그대로다.
> - Owner 조건: **재동의 생략으로 결함을 숨기지 않는다.** 생략이 사용자 간 간섭(§10.2.c-4 개정 블록)이나 해제 우회를 가리는 방식으로 쓰이면 안 된다. 구현 시험(동시성, 해제 뒤 재사용 거부)으로 확인하며, 실측은 NOT_RUN이다.
> - 버린 대안: 재동의 생략만 두는 안. 결함을 숨길 뿐 사용자 간 간섭이 남는다(설계 메모 기준).
> - **[4차 불일치 정리 · Owner 결정 DEC-168 · 2026-12-17 · 발효(DEC-170, 2026-12-18)] V0.1 적용 범위 축소.** `/authorize` 재로그인 경로에서는 8시간 재동의 생략이 일어나지 않는다. 새 `/authorize` 마다 Identity 재인증과 명시적 동의 확인을 수행하기 때문이다. Google 로그인은 재인증 부분만 M.7 연결 확인으로 대신한다(2026-12-23 예외, DEC-187). 재동의 생략 정책(A안)은 인증과 동의를 분리해 유효한 기존 동의를 재사용하는 B안과 함께 **향후 UX 개선 과제로 이연**한다. 이 블록의 조건 중 생략 규칙은 V0.1 에서 적용하지 않는다. 기존 정상 MCP 호출과 Refresh 갱신은 재로그인·재동의를 요구하지 않는다(§10.2.a 동의 유효성 계약과 Refresh 규칙은 그대로다).

> - **[2026-12-18 · A19 정리 · Owner 방향 수용 · 발효(DEC-170, 2026-12-18)] V0.1 은 DEC-168 우선.** 새 `/authorize` 마다 Identity 재인증과 명시적 동의를 수행한다. Google 로그인은 재인증 부분만 M.7 연결 확인으로 대신한다(2026-12-23 예외, DEC-187). 정상 MCP 호출과 Refresh 에는 적용하지 않는다(재로그인·재동의 요구 없음). 8시간 재동의 생략(A안)은 V0.1 에서 새 `/authorize` 에 적용하지 않는다. 인증과 동의를 분리해 유효 동의를 재사용하는 B안은 향후 UX 과제다.

**로그인 Bridge 확정 API(MUST, G2).**
- **경로·메서드.** `POST /api/v1/auth/dev-ai/consent/confirm`(Core). Identity 로그인 세션의 Bearer 토큰이 필요하다(토큰 출처는 §10.2.b 와 같다. 출처는 Dev AI Access JWT, §10.2.b 개정). Core 의 기존 CSRF 검증과 G4 확인 토큰, Origin 정확 일치를 함께 적용한다. Origin 은 `DEV_AI_FE_ORIGIN` 하나(동의 화면 FE 의 origin, 설정값, wildcard 금지)다. 동의 화면은 Owner Q2 결정(기존 oh-my-ai-fe 재사용)에 따라 FE 가 띄우므로 동의 화면과 확정 API 의 Origin 이 같은 변수로 맞춰진다.
- **요청 JSON.** `{"clientId", "interactionUid", "bindingHash", "consentToken"}`. 형식은 G3·G4 와 같다. 그 밖의 필드는 거부한다. `accountId` 는 본문에서 받지 않는다(Bearer 에서 확정).
- **처리(한 번의 POST).** (1) Bearer 인증과 `accountId` 확정. (2) `account_status = ACTIVE` 와 `devAiAccess = GRANTED` 확인(§10.2 2단계, §3.10). 이어서 `revokedAfter`와 `mcpRevokedAfter`(P.6), 최근 로그인(Google 은 연결 확인)을 확인한다(부록 M.3·M.7). (3) G4 토큰 검증과 소비. (4) 핸드오프 PutItem: `{nonceHash, accountId, bindingHash, clientId, purpose = login_bridge, consentedAt = t, createdAt = t, expiresAt = t + 60, ttl}`(`t` 는 Core 서버 시계의 한 값, G1), 조건 `attribute_not_exists(nonceHash)`. Core 는 `Consent#` 를 쓰지 않는다. (5) 응답.
- **응답 200.** `{"nonce": "<base64url 32바이트>", "expiresAt": <epoch seconds>}`. 브라우저는 이 nonce 로 `{OAUTH_HOST}/oauth/login/callback?nonce=…` 로 이동한다(§10.2 3단계). nonce 는 응답 본문에만 나오며 로그에 남기지 않는다.
- **오류 코드.** 외부 응답 본문은 `{"error": "<코드>"}` 만 준다. 상세 사유는 내부 로그에만 남기고 nonce·토큰·bindingHash 원문은 남기지 않는다.

| HTTP | 코드 | 뜻 |
|---|---|---|
| 400 | `INVALID_REQUEST` | 형식 위반, 알 수 없는 필드 포함 |
| 401 | `UNAUTHENTICATED` | Bearer 없음·무효 |
| 403 | `DEV_AI_NOT_GRANTED` | 계정이 ACTIVE 가 아니거나, `devAiAccess` 가 `REVOKED` 또는 없음. 이 확정 API 의 응답이며 비밀번호 로그인에는 쓰지 않는다(DEC-184, §3.10.a) |
| 403 | `CSRF_INVALID` | Origin 불일치, G4 토큰 없음·불일치·재사용 |
| 403 | `RECENT_LOGIN_REQUIRED` | 비밀번호 로그인의 최근 로그인 확인 실패, 또는 Google 로그인의 연결 확인 실패. 동의 토큰은 소비하지 않는다(부록 M.3·M.7) |
| 409 | `APPROVAL_PENDING` | 계정은 ACTIVE 이나 Dev AI 승인 절차 중(§3.10 에 있는 값만 쓴다. 매핑은 구현 PR 확인) |
| 410 | `EXPIRED` | interaction 또는 확인 토큰 만료, 이미 consume 된 interaction |
| 503 | (코드 없음) | Wake. 기존 Wake 경로로 READY 를 기다린 뒤 같은 확정 요청을 다시 보낸다 |
| 500 | `GENERAL_FAILURE` | 그 밖의 실패. 재시도는 새 확정 요청으로만 한다 |

**[개정 RPL-446 #116 · 발효(DEC-170, 2026-12-18)]** 발효 후 G2 오류 표는 §10.2 #116 블록의 G2 오류 목록이 대체한다. 409 `APPROVAL_PENDING` 은 Open Beta 에서 운영자 승인 없이 쓰지 않는다(Owner 2026-12-17 Open Beta 자격 결정: 운영자 승인 없이 ACTIVE+GRANTED). 확인 토큰 만료는 410 이 아니라 403 `CSRF_INVALID` 로 통일한다.

- **CORS.** 이 경로는 §10.2.b CORS 허용 목록(세 경로)에 든다. CORS 는 인증·CSRF 방어를 대신하지 않는다.

**로그인 시작 리다이렉트(OAuth → Identity, MUST, G3).**
- **쿼리.** `/authorize` 에서 AS 세션이 없거나 동의가 없으면 OAuth 는 Identity 로그인 주소로 302 한다. 쿼리는 세 개뿐이다: `clientId`, `interactionUid`, `bindingHash`. 세대 값은 싣지 않는다(F114-M01).
- **형식·길이(Identity 가 거부).** `clientId` 는 `^[A-Za-z0-9_-]{1,64}$`. [제안 · 발효 전 · 기본 꺼짐 · RPL-605] 또는 §4.6 "공식 앱의 고정 등록"의 두 주소와 정확히 일치. `interactionUid` 는 ASCII 0x21–0x7E 1~128자(§17.2.b 와 같다). `bindingHash` 는 `^[0-9a-f]{64}$`. 전체 쿼리는 512바이트 이하다. 같은 이름의 중복과 알 수 없는 이름은 거부한다.
- **인증 근거가 아니다.** 세 값은 화면 표시와 핸드오프 기록(G2)에만 쓴다. 최종 판정은 OAuth 가 consume 때 한다. 쿠키로 `bindingHash` 를 재계산하고 `accountId`·interaction 을 다시 확인한다(콜백 (a)(b)(c)).
- **표시 정보.** 클라이언트 이름과 scope 는 Identity 의 고정 표(`clientId` 키)에서만 가져온다. [제안 · 발효 전 · 기본 꺼짐 · RPL-633] 문서 권한을 함께 요청한 동의 화면은 상한이 아니라 이번 요청의 실제 권한을 G5 의 `client.scopes` 로 보여 준다(부록 T.3). 요청 값으로 표시하지 않는다. 표 내용은 G5 에서 정한다(이 PR 에서는 정의하지 않음).
- **리다이렉트 목적지.** Identity 로그인 주소 설정값 하나뿐이다. 열린 리다이렉트는 금지한다.

**동의 화면 확인 토큰(MUST, G4).**
- **발급.** Identity 가 동의 화면을 띄울 때 CSPRNG 32바이트 base64url `consentToken` 을 만든다. 세션 id, `interactionUid`, `clientId` 에 묶는다. 서버에는 해시만 둔다. 기존 Identity 세션 상태에 두며 새 저장소는 만들지 않는다(구현 PR 확인).
- **수명.** 발급 뒤 300초. 확정 성공 시 한 번만 소비한다(조건부 쓰기). 응답 유실로 재시도하려면 동의 화면을 다시 띄워 새 토큰을 받는다.
- **검증.** G2 호출마다 Origin 이 `DEV_AI_FE_ORIGIN`(설정값, 정확 일치, wildcard 금지)과 같고, 토큰의 세션·interaction·clientId 가 일치하며, 만료 전이고 미소비일 때만 통과한다. 하나라도 실패하면 `CSRF_INVALID`, 만료면 `EXPIRED`.
- **시험.** 차단 시험 (1)에 포함한다(아래 담당 매핑).

**동의 유효성 계약 (MUST, DEC-138·139·140·141 채택).** (a) 동의 재사용 상한은 `consentedAt` 기준 8시간이다. 상한이 지난 동의로는 인가하지 않고 새로 동의를 받는다. (b) 만료된 동의로는 인가할 수 없다. (c) 연결을 해제한 뒤 기존 동의를 재사용할 수 없고, 다시 연결하면 새로 동의한다. (d) 동의 기록 보관 TTL(`consentedAt + 8시간 + 90일 + 10초`)은 동의 유효성 판단에 쓰지 않는다. (e) 기존 refresh 수명(§4.2)은 바꾸지 않는다. (f) Consent 기록은 PutItem 없이 쓴다. 동의 세대 갱신은 에폭 증가와 **하나의 원자적 쓰기**로 함께 성공하거나 함께 실패한다(§10.2.c-4 세대 전환 불변식, 쓰기 방식은 단일 항목 조건부 Update 또는 다항목 트랜잭션 중 구현이 정한다). 조건은 세 가지를 모두 만족해야 한다(AND). 세 조건 모두 DynamoDB 에 이미 저장된 속성이 아니라 **새로 들어온 동의값 `:new`(이번 핸드오프의 `consentedAt`)** 를 기준으로 검사한다. (f1) `(attribute_not_exists(consentedAt) OR consentedAt < :new)`. (f2) `(attribute_not_exists(disconnectedAt) OR disconnectedAt < :new)`. 저장된 `disconnectedAt` 에는 이미 O-2 가 더해져 있으므로(아래 (h)) 판정 때 O-2 를 다시 더하지 않는다. 즉 (f2)는 `:new > 해제 시각 + O-2` 와 같다. (f3) `:lower < :new`, 여기서 `:lower = now − 70초`(= 60초 + O-2, `now` 는 이 시도를 보내기 직전의 OAuth 시계). 정확히 70초(`now − :new = 70초`)는 거부한다. DynamoDB 조건식은 산술을 쓰지 않으므로 `:lower` 는 OAuth 코드에서 계산해 상수로 넣는다(조건식에서는 저장 속성이 아닌 `:new` 와 `:lower` 두 상수의 비교이므로, 구현은 이 검사를 요청 전 코드 검사로 하고 조건식에는 (f1)·(f2)만 둘 수 있다. 결과는 같다). 동작은 `consentedAt = :new`, `clientId`, `consentRef = :ref`(이번 핸드오프 nonce 해시, 멱등 판정용) 등 동의 필드와 `ttl = :new + 8시간 + 90일 + 10초` 를 SET 하고 `disconnectedAt` 은 SET 하지 않아 기존 값이 보존된다. 같은 값(`consentedAt = :new`)이면 조건 실패다. 애플리케이션 경로에서 삭제하지 않는다. **재동의 `ttl` SET 과 마커 보존 하한(MUST, MAJOR-01).** 마커가 있는 레코드에서 (f)가 커밋되면 (f2) 때문에 `:new > t + O-2` 이므로 새 `ttl = :new + 8시간 + 90일 + 10초 > t + O-2 + 8시간 + 90일 + 10초` 이다. 전제 P1 의 상한 `W_max < 8시간 + 90일 + 10초 − 80초` 가 성립하면 이 값은 마커 보존 하한 `t + 80초 + W_max` 보다 크므로, (f)의 `ttl` SET 은 `max` 연산 없이도 하한을 줄이지 못한다. 상한을 보장할 수 없으면 이 논증은 성립하지 않으며 연결 해제·④a 활성화 차단(P1)과 Owner 재검토 조건을 유지한다. **쓰기 지연과 재시도(MUST).** (f3) 신선도 검사 시각과 DynamoDB 가 쓰기를 실제 적용하는 시각 사이에는 지연 W 가 있다(Lambda 정지, SDK 자동 재시도, 네트워크). SDK 자동 재시도는 처음 계산한 `:lower` 를 그대로 다시 보내므로 W 에 포함된다. 클라이언트 타임아웃이 났다고 DB 쓰기가 중단됐다고 가정하지 않는다(타임아웃 뒤에도 적용될 수 있다). **W 정의(MUST).** W 는 (f3) 신선도 검사(`:lower` 계산) 시각부터 DynamoDB 가 그 쓰기를 커밋하는 시각까지의 최대 지연이다(아래에서 `W_write`). **W 안전 예산(MUST, D-M01).** Owner 확정 공식 `:floor = :t + 80초 + W_max` 는 바꾸지 않는다. 그 안의 `W_max` 는 지연 쓰기 상한만이 아니라 `W_max = W_write 상한 + ε_ttl + m` 으로 정의한다. `ε_ttl` 은 DynamoDB TTL 삭제 기준 시계가 OAuth 시계보다 앞설 수 있는 절대 오차 상한, `m ≥ 0` 은 여유다. 80초는 신선도 70초와 Core·OAuth 상대 오차 O-2 만 덮고 `ε_ttl` 은 덮지 않으므로 이 항을 `W_max` 안에 둔다. 그러면 TTL 삭제가 가능한 시각(OAuth 시계)은 `:floor − ε_ttl ≥ t + 80초 + W_write 상한 + m` 이고, 지연 동의 커밋(`< t + 80초 + W_write 상한`)보다 늦다. 반례(TTL 시계 10초 빠름, `W_write` 1200초)는 `W_max ≥ 1210초 + m` 이어야 막힌다. `W_write`·`m` 의 측정·검증은 P1, `ε_ttl` 은 P2 활성화 차단 조건이다(§10.2.a). Consent 쓰기는 SDK 자동 재시도를 끄고(시도 1회) 앱 수준 재시도는 `:lower` 를 다시 계산한 새 시도로 한다. DynamoDB 조건식은 서버 시각을 읽지 못하므로 쓰기 쪽에서 W 상한을 강제할 수단은 기존 인프라에 없다. 따라서 W 상한(`W_max`)은 **검증할 수 없는 전제**이며, 클라이언트 타임아웃이나 관측된 최대 지연은 그 증명이 아니다. `W_max` 값과 근거의 정본은 이 계약의 §10.2.a P1 한 곳이며(구현 PR 은 측정 증거만 낸다, D-m01), 이 전제는 ④a 활성화 차단 조건이다(§10.2.a 활성화 차단 전제 P1, §17.7.b A절 ④a 행). 안전성은 tombstone 에서는 90일 이상의 마커 수명, 기존 레코드에서는 (h)의 최소 연장(`t + 80초 + W_max`)에 기댄다. 타임아웃 뒤 결과는 아래 (i) 재조회로만 판정한다. (g) Core 의 oauth-state 권한은 0 이다(§17.3). (h) 연결 해제도 하나의 원자적 쓰기로 한다. 에폭 증가(ClientEpoch#)와 마커(Consent#)는 단일 항목 조건부 Update 또는 다항목 트랜잭션으로 함께 성공하거나 함께 실패한다(§10.2.c-4 세대 전환 불변식). 값: `:d = :t + O-2`, `:floor = :t + 80초 + W_max`, `:tombTtl = :t + 8시간 + 90일 + 10초`(`:t` 는 OAuth 시계의 해제 시각). O-2 는 마커를 만들 때 한 번만 더한다(mcpRevokedAfter 와 같은 규칙). 최초 해제 시각 `:t`(따라서 `:d`)는 신뢰된 서버(OAuth Lambda)가 생성하고 클라이언트 값을 받지 않는다. **해제 식별(MUST, D-M02).** 두 경로를 구분한다. (a) 같은 해제의 재전송·분기 재선택·`RevokeRetry`·부분 실패 복구는 기존 `:d` 를 보존한다(새로 계산하지 않는다). 같은 해제임은 호출자가 **첫 요청 전에** 만든 멱등 키 `disconnectKey`(S, 불투명 난수)로 식별한다. 서버는 인증된 `accountId`·`clientId` 범위에서 `disconnectKey` 를 서버 발급 `disconnectId`·`:d` 와 묶어 저장하고(§17.2.c), 같은 범위에서 같은 키가 다시 오면 저장된 `:d` 를 쓴다. 따라서 최초 응답이 통째로 유실돼도 재전송은 같은 해제다. 경로는 둘로 정한다. (a-1) `/connect` UI 해제: `disconnectKey` 필수이며, 키가 없는 UI 해제는 거부한다. 새 키를 가진 요청만 새 `:d` 를 만든다. (b) 표준 토큰 폐기(RFC 7009 `/revoke`)는 **§10.2.d** 를 따른다(RPL-448, Owner 결정 2026-12-17로 제시 토큰 1개에서 회전 사슬 단위로 개정). 동의는 바꾸지 않으며, 시각 기준(`:d`)을 쓰지 않고, 다른 Family 는 폐기하지 않는다. 불변식: (i) 키·ID 는 권한이 아니며 인증된 `accountId`·`clientId` 와 결합해서만 쓴다(다른 범위의 키는 거부). (ii) **키 매핑 최초 확정(MUST, DC2-M01).** 같은 `(accountId, clientId, disconnectKey)` 에 대해 `disconnectId`·`:d` 의 최초 확정은 조건부 쓰기(`attribute_not_exists`)로 원자적으로 정확히 한 번만 성공한다. 경쟁에서 진 요청은 확정된 매핑을 ConsistentRead 로 다시 읽어 그 `disconnectId`·`:d` 를 쓴다. 매핑이 없을 때 처음 보는 키인지 보존 기간이 지나 사라진 키인지 구분할 수 없으면 신규 해제로 처리하지 않고 거부한다(fail-closed). 매핑 확정은 (h1)–(h3) 마커 갱신의 선행 조건이며, 마커 쓰기는 확정된 `disconnectId`·`:d` 를 마커와 함께 같은 원자적 쓰기에서 기록한다(부분 실패여도 둘은 따로 남지 않는다). 매핑 확정이 확인되지 않았으면 마커 기록이 성공했어도 성공을 반환하지 않는다. 매핑 저장 위치는 P3 연결 범위다. (iii) 동시 요청이나 Consent 의 마지막 ID 교체가 있어도 저장된 키 매핑으로 판정하며 새 해제로 바꾸지 않는다. (iv) 식별할 수 없으면(저장 매핑을 읽지 못함, 범위 불일치) 거부하거나 상태 확인을 요구하고, 자동으로 새 해제로 처리하지 않는다(fail-closed). 반례(Family A 해제 → 최초 응답 전체 유실 → 재동의로 Family B → 같은 `disconnectKey` 로 옛 해제 재전송)는 (a)로 처리되어 `consentedAt <= :d_A` 만 폐기하고 B(`consentedAt > :d_A`)를 보존한다. 마커 TTL 만료나 표식 부재 뒤에도 기존 해제 범위와 폐기 완료를 확인하는 경로는 P3 범위다. 해제 interaction·쿠키가 사라진 뒤의 재시도는 §10.2.b 의 재시작 경로(새 interaction·쿠키·Handoff, 같은 `disconnectKey`)를 따르고, 매핑 확인 불가는 성공이 아니라 미완료다. 결과 `ttl` 은 기존 레코드면 `max(기존 ttl, :floor)`, 레코드가 없으면 `consentedAt` 없는 tombstone 의 `:tombTtl` 이다(Owner 결정 2026-12-14, DEC-139 보강). 기존 보관 기간은 줄이지 않고, 늘리는 폭은 필요한 최소(`:floor` 까지)로 한정한다. DynamoDB 에는 `max` 함수가 없으므로 공통 마커 조건 `M = (attribute_not_exists(disconnectedAt) OR disconnectedAt < :d)` 에 `ttl` 비교를 붙인 세 분기 중 하나를 원자적 쓰기 1회로 실행한다. 분기는 쓰기 전에 읽어서 고른다. (h1) `M AND attribute_exists(ttl) AND ttl >= :floor` → `SET disconnectedAt = :d`. (h2) `M AND attribute_exists(ttl) AND ttl < :floor` → `SET disconnectedAt = :d, ttl = :floor`. (h3) `M AND attribute_not_exists(ttl)` → `SET disconnectedAt = :d, ttl = :tombTtl`(tombstone). [DEC-183: `Consent#` 행 자체가 없을 때는 `attribute_not_exists(pk)` 와 발급 이력 `GrantHistory#` 의 부재도 조건에 넣고, 둘 다 성립할 때만 부재 확인 기록을 함께 쓴다. §10.2.a "부재 확인 기록"] 각 분기는 쓰기 전에 읽은 값을 조건식에 넣어 비교와 갱신이 원자적으로 커밋되므로, 커밋된 결과는 항상 그 시점 `ttl` 기준의 `max` 다. (h1)–(h3) 은 위 해제 식별 (ii)의 키 매핑 확정 뒤에만 실행하고, 각 분기의 SET 에 확정된 `disconnectId` 를 함께 넣는다. 분기는 쓰기 전 읽기로 고르고, 조건 실패 시 다시 읽어 분기를 다시 고른다. 다른 쓰기는 `ttl` 을 줄이지 않으므로(Consent 기록은 `:new + 8시간 + 90일 + 10초` 로 늘리기만 한다) 분기 재선택 횟수는 보장하지 않고 안전한 재시도 상한을 3회로 둔다. 상한을 넘으면 마커 단계는 미정(unsettled) 실패로 반환한다(성공 아님, 재요청 대상). 분기 사이에 DynamoDB TTL 삭제가 끼어들어 레코드가 사라지는 경합은 배제할 수 없으며, 이 경우에도 다음 분기((h3) tombstone)로 다시 고르거나 상한 초과 실패로 끝난다. 마커 조건 `M` 은 새로 저장할 마커값과 같은 기준의 단조 증가다. 조건 실패(저장된 마커가 `:d` 이상)는 이미 같거나 더 늦은 해제 마커가 있다는 뜻이므로 마커 단계는 **멱등 성공**으로 본다(연속 해제, 시계 역전 모두 마커가 줄어들지 않는다). 해제 전체의 성공 판정은 §10.2.a 의 Family 폐기 완료까지 포함한다. (i) Consent 쓰기 조건 실패와 타임아웃은 ConsistentRead 로 레코드를 다시 읽어 구분한다. `consentRef = :ref` 이고 `consentedAt = :new` 이며 `disconnectedAt` 이 없거나 `< :new` 이면 이번 시도(또는 앞선 같은 시도)가 이미 적용된 **멱등 성공**이다. 그 밖은 **실제 실패**("새 동의 기록 안 됨")로 반환하고 grant 를 발급하지 않는다. 읽기 실패는 실제 실패로 본다(fail-closed). (j) `consentedAt` 이 없는 레코드(tombstone)는 유효한 동의가 아니다. 근거: 보안 불변식 정합화, oh-my-ai#450 외부 검수 M-01, Owner 결정 2026-12-11 "#98에 반영 후 병합", RPL-447 외부 검수 잔여 MAJOR-01·03·04·05. 재동의 경로는 §10.2.c(RC-11·RC-12, 10.2.c-2·10.2.c-3)가 우선한다.

**(k) 해제 마커 보존 불변식 (MAJOR-01, MAJOR-03, MAJOR-05).** 해제 시각 `t` 이전에 찍힌 동의(`consentedAt ≤ t`)는 해제 뒤 어떤 시점에도 기록되지 않는다. 이 보장은 레코드 TTL 을 줄이거나 늘려서 얻지 않고, 판정 규칙 (f2)·(f3)과 마커가 남는 기간으로 얻는다. (1) 마커가 남아 있는 동안 (f2)가 `:new ≤ t + O-2` 를 거부한다. (2) 마커는 tombstone 이면 `t + 8시간 + 90일 + 10초` 까지, 기존 레코드면 `ttl = max(DEC-139 보관 끝, t + 80초 + W_max)` 이며, 실제 삭제 가능 시각은 TTL 기준 시계 선행 오차 `ε_ttl` 만큼 이를 수 있으므로 OAuth 시계로 그 `ttl − ε_ttl` 이후까지 남는다((h)). (3) `:new ≤ t` 인 시도가 (f3)을 통과하려면 신선도 검사 시각이 `t + 70초` 보다 앞서야 하고(OAuth 시계 기준, δ ≤ O-2 전제에서 해제 시각과의 차이를 포함해 80초 이내), 커밋은 그로부터 실제 쓰기 지연 `W_write` 상한 안에 일어나므로 `t + 80초 + W_write 상한` 전에 커밋된다. 마커 레코드의 `ttl` 은 `t + 80초 + W_max` 이상이고 `W_max = W_write 상한 + ε_ttl + m` 이므로, TTL 기준 시계가 OAuth 시계보다 최대 `ε_ttl` 앞서도 TTL 삭제가 가능한 시각(OAuth 시계)은 `t + 80초 + W_write 상한 + m` 이후다. 따라서 그 커밋 시점에 마커가 남아 있고 (f2)가 거부한다. DynamoDB TTL 삭제 지연은 마커를 더 오래 남길 뿐이며 안전성은 이 지연에 기대지 않는다. 이 논증은 `W_max` 와 δ ≤ O-2 두 전제에 기대며, 둘 다 검증 전에는 ④a 활성화 차단 조건이다. **시계 전제(NOT_RUN).** Core 가 찍은 `consentedAt` 과 OAuth 시계의 차이 δ ≤ O-2 는 측정하지 않은 전제다. 실제 δ 와 쓰기 지연 W 의 측정은 ④a 제한 활성화 필수 증거다(§17.7.b A절 ④a 행, T8 (바)). 모든 경계는 엄격 부등호로 fail-closed 다(같은 값·경계값은 거부). 시계 역전: OAuth 시계가 O-2 보다 뒤로 가면 (f3) 하한이 낮아진다. 마커는 (h) 조건 때문에 줄어들지 않으므로 (f2)는 유지되지만, 마커가 없는 첫 동의의 신선도 판정은 약해진다(잔여 위험, 시계 감시 필요). **두 시계 위험의 구분(MAJOR-03).** (가) 서버 간 시계 오차 δ: Core 가 찍은 `consentedAt` 과 OAuth 시계의 차이다. O-2 가 흡수하며 전제 P2 의 `δ ≤ O-2` 로 다룬다. (나) 한 서버의 시간 역행·불연속: 같은 서버(OAuth Lambda 실행 환경 또는 Core)의 시계가 뒤로 가거나 건너뛰는 것이다. O-2 로 흡수하지 않으며 fail-closed 로 처리한다. OAuth 는 같은 실행 환경에서 직전에 관측한 시각보다 `now` 가 작거나(역행), 벽시계와 monotonic 경과 차이가 O-2 를 넘거나(불연속), 판독기가 오류를 내면 (f) Consent 기록과 (h) 해제 마커 기록·S3 동의 판정을 하지 않고 실제 실패로 반환한다. 동기화 상태를 직접 관측할 수 없다는 사실은 그 자체로 매 요청 거부 조건이 아니다. 요청 사이 벽시계 전진은 Lambda 동결·복원과 실제 시계 이상을 구분할 근거가 확보되기 전까지 단독 잠금 조건으로 쓰지 않는다. 이 경우 요청 사이 전진을 감지하지 못하는 한계가 남는다(#472 검증 기록에 명시). DEV 에서 Lambda 유휴 후 복귀 시 벽시계·monotonic 동작을 실측한다(NOT_RUN). Core 도 같은 조건에서 동의 확정(`consentedAt` 기록)을 거부한다. Lambda 콜드 스타트 뒤 첫 판정 전에는 기준점을 기록하고 같은 역행·불연속 검사를 하며, 기준점 기록이 통과하기 전에는 위 쓰기·판정을 하지 않는다. 실행 환경에서 NTP 동기화 상태를 직접 읽을 수 있는지는 **UNKNOWN** 이다. 그 결과는 보증으로 쓰지 않으며, δ ≤ O-2 와 ε_ttl 의 증명은 P2 Gate 가 맡는다(판독기 PASS 로 대체하지 않는다). P2 Gate 가 미증명이면 활성화는 차단된다. 관측된 최대 오차나 타임아웃, 판독 성공(판독기 PASS)은 δ·역행 부재·동기화 상태의 증명으로 쓰지 않는다. 시험 T8(동의 시각): consume 이 핸드오프 `consentedAt` 을 바꾸지 않고(덮어쓰기 금지), `Consent#` 에 같은 값이 저장되며, 확정 시각이 `createdAt` 과 같고 `consentedAt <= now + O-2`(O-2 = 10초, §5.5)를 통과하는지 확인한다. 시계 전제 δ 는 여기서 측정하지 않는다(NOT_RUN).

> **결정(2026-12-14 Owner, Order 세션 원문, RPL-447, DEC-139 보강).** 해제 시 약 90일 추가 보관안은 채택하지 않는다. 최소 보관 연장 `ttl = max(기존 ttl, 해제 시각 + 80초 + W)` 를 조건부 채택한다((h)). 기존 동의 기록의 보관 기간은 단축하지 않으며, 보관 정책 변경 허용 범위는 필요한 최소 연장으로 한정한다. 조건: W 안전 상한, 시계 오차, TTL 갱신 원자성, 지연 쓰기·SDK 재시도 보안 불변식을 검증하고, 관측 최대 지연이나 클라이언트 타임아웃만으로 안전성이 증명됐다고 보지 않는다. 검증할 수 없는 전제는 활성화 차단 조건으로 유지한다(§10.2.a 활성화 차단 전제).

> `/authorize` 와 code 교환에서도 MUST `account_status`·`devAiAccess` 를 확인한다(§3.10). AS 세션 사용과 code 교환에서 AS 세션 또는 code 의 생성 시각이 `mcpRevokedAfter`(§3.5) 이하이면 MUST 거부하고 폐기한다. 이렇게 해야 차단 중 만들어진 AS 세션·code 가 해제 뒤에 되살아나지 않는다(R1 검수 F2).

#### 10.2.d 표준 토큰 폐기 `/revoke` (RFC 7009, RPL-448, Owner 결정 2026-12-17)

> **결정(2026-12-17 Owner, Jira RPL-448 코멘트 11664).** 사슬 폐기 허용안을 승인한다. 폐기 범위는 제시된 RT 가 속한 회전 사슬로 제한한다. 이 절의 발효(Foundation 계약 Owner Gate)와 Core·OAuth 구현 위임은 별개이며, 구현은 별도 Owner 승인 뒤에 한다.

- **사슬의 정의 (MUST).** 회전 사슬은 하나의 인가 코드 교환으로 시작하는 선형 RT 열이다. 한 RT 의 후속은 최대 1개다(회전은 소비 부재 조건부 단일 트랜잭션, §4.3 5단계). 한 Grant(Family)는 동의 재사용으로 여러 사슬을 가질 수 있다. 이 절에서 "Family"·"Grant"는 §4·§10.2.a 의 정의(grant 레코드)를 그대로 쓰며, "사슬"과 혼용하지 않는다. 사슬 식별자(`chain`)는 인가 코드 교환으로 RT 를 만들 때 부여하며, 식별자가 없는 legacy 행은 아래 legacy 항목을 따른다.
- **범위 (MUST).** `/revoke` 는 제시된 RT 가 속한 사슬만 폐기한다. 제시 RT 가 이미 소비됐어도 그 사슬의 살아 있는 후속 RT 는 폐기 대상이다. 다른 사슬, Grant, 기존 발급 AT, 동의, 로그인(AS) 세션은 유지한다. `/revoke` 는 Grant 전체를 폐기하지 않는다. Grant 전체 폐기는 `/revoke` 와 무관한 기존 경로에서만 일어나며 이 절은 그 경로를 바꾸지 않는다: 재사용 탐지(§4.3 4단계), 계정 차단·자격 회수(§4.3 3단계, §3.5·§3.10), 동시 consume 패자(§4.3 6단계), 연결 해제(§10.2.a·§10.2.b), RevokeRetry 재시도(§17.2.c).
- **폐기 확정 (MUST, R4-M01).** 사슬 식별자(`chain`)가 있는 RT 의 `/revoke` 는 두 쓰기를 한 트랜잭션으로 확정한다. (A-1) 제시 RT 에 폐기 의도(`revokeRequested`)를 쓴다. (A-2) 같은 트랜잭션에서 사슬 폐기 표식(`RevokedChain`)을 쓴다. 두 쓰기는 함께 성공하거나 함께 실패한다. 확정 이전에는 어떤 쓰기도 남지 않는다. 확정 이후에만 정리를 시작한다. 의도가 먼저 기록되고 표식이 나중에 기록되는 순서는 없다.
- **갱신 차단의 근거 (MUST, R4-M01).** 갱신 차단의 근거는 확정된 표식 하나다. 회전 트랜잭션(§4.3 5단계)은 같은 조건부 트랜잭션 안에서 그 사슬 표식이 없음을 확인하고, 있으면 회전을 거부한다(`invalid_grant`). 확정 전에 허용되는 "추가 갱신 경쟁"은 없다. 확정과 회전이 경쟁하면 두 트랜잭션은 같은 항목(제시 RT 레코드 또는 표식)에서 충돌해 직렬화된다. 아직 소비되지 않은 RT 의 회전이 표식 조건 실패, 폐기 진행 중(`revokeRequested`) 상태, 확정 트랜잭션과의 충돌로 진 경우(판별 가능한 경우에 한한다) invalid_grant 만 반환하고 Grant 를 폐기하지 않는다(§4.3 4·5·6단계). 판별 불가 충돌(`TransactionConflict` 로 진행 중인 충돌에 한한다)은 재시도 가능한 503 이다. 그 밖의 조건 실패(`ConditionalCheckFailed` 등)는 기존 패자 규칙(Grant 폐기)을 따른다(§4.3 6단계). 이미 소비된 RT 의 재제시는 재사용 탐지로 Grant 를 폐기한다. 진짜 동시 consume 경쟁과 재사용 탐지(§4.3 4·6단계)는 기존대로 Grant 전체를 폐기한다.
- **확정 실패 (MUST, R4-M01).** 확정 트랜잭션이 실패하면 부분 상태가 남지 않는다. 의도도 표식도 기록되지 않은 것으로 본다. 응답은 "폐기 미접수"이며 재시도 가능 오류다(200 금지). 제시 RT 레코드가 없어 조건이 실패한 경우만 멱등 200 이다(응답 우선순위 (a)).
- **응답 우선순위 (MUST, M02, R4).** 판정 순서는 다음과 같다. (a) 제시 RT 레코드가 없으면 RFC 7009 멱등 200 을 반환한다. (확정 트랜잭션의 실패 사유가 레코드 부재인 경우도 같다.) 이 멱등 200 은 다음 안전 조건을 함께 만족할 때만 성립한다(Owner 결정 2026-12-17, RPL-448). (i) 표식이 갱신을 차단하고 있거나 유효한 후속 RT 가 남아 있지 않다. (ii) 진행 중인 폐기가 실패한 상태를 "레코드가 없다"는 이유만으로 성공 처리하지 않는다. (iii) 다른 Family, Grant, AT, 로그인 세션에 영향을 주지 않는다. 새 조회 로직이나 새 정책은 두지 않으며, 안전성 근거는 #472 구현과 시험으로 확인한다. (b) 확정이 실패했으면(레코드 부재 외의 사유) 폐기 미접수이며 재시도 가능 오류를 반환한다(R4). (c) 제시 RT 가 속한 사슬에 확정된 표식이 있고 그 사슬의 정리가 끝나지 않았으면, 제시 RT 가 무엇이든 그 사슬의 정리를 이어서 수행하고 완료 전에는 200 을 반환하지 않는다. 불변조건: 사슬에 확정 표식이 있으면 어느 RT 로 요청하든 그 RT 부터 이어지는 후속 RT 를 정리한다. 정리가 끝나기 전에는 200 을 반환하지 않는다. 커서 위치는 구현 세부사항이다. 제시 RT 에 폐기 의도나 커서가 남아 있으면 같은 규칙으로 재시도 가능 오류를 반환한다. 무효 판정(이미 폐기된 토큰)보다 이 판정이 먼저다. (d) 사슬 정리 상태(의도·커서·미완료 표시)가 모두 지워진 뒤에만 성공(200)을 반환한다. 따라서 "이미 폐기된 토큰"의 멱등 200 분기는 (a)와 (d)에서만 쓴다.
- **부분 실패·64홉·재시도 (MUST, R4-M01).** 확정 뒤 정리 단계에서 실패하거나 기존 64홉 상한(PR #472 `REVOKE_HOP_BUDGET`)에 걸려도 표식은 유지한다. 그 사슬의 추가 갱신(§4.3)은 계속 거부된다. 응답은 재시도 가능 오류다. 재요청은 의도와 커서에서 이어서 정리를 완료한다. 실패 복구 계약(§10.2 (h) S5, §17.2.c)은 그대로 둔다.
- **표식의 보존과 해제 (MUST, M01).** 사슬 표식은 수동으로 해제하지 않는다. 보존은 그 사슬 RT 의 절대 수명(§4.2, 90일)과 시계 오차 허용값(O-2)이 지난 뒤까지다. 그 뒤에만 TTL 로 정리한다. TTL 삭제 지연은 판정에 영향을 주지 않는다(판정은 키 존재로 한다). 표식 보존 기간 동안 그 사슬 RT 는 회전할 수 없다.
- **legacy 행 (MUST, fail-closed, M03 함께 정리).** 두 경우를 구분한다. (1) 사슬 식별자(`chain`)가 없는 legacy 행: 어느 사슬인지 증명할 수 없으므로 그 행을 회전하려는 요청은 `invalid_grant` 로 거부한다. 이때 아무것도 쓰지 않고 grant 도 폐기하지 않는다. 재동의로 새 사슬을 받는다. 이 행의 `/revoke` 는 표식 없이 처리한다(미소비면 삭제, 소비됐으면 후속 포인터를 따라 정리하고, 후속이 없으면 재시도 가능 오류). 이 상태는 알려진 한계다(Owner 결정 2026-12-17, RPL-448). 재시도 가능 오류가 반복되며, 새 종료 응답은 정의하지 않는다. 배포와 기능 활성화 전에 다음을 필수로 검증한다. (α) 실제 DEV 저장소에 legacy 데이터가 있는지(수동 입력, 테스트, 이전 생성 경로 포함). (β) 소비됐는데 후속이 없는 비정상 데이터가 있는지. (γ) 신규 코드가 같은 상태를 만들 수 있는지. 데이터가 0건이고 신규 코드가 이 상태를 만들지 않으면 이 한계로 종결한다. 데이터가 있거나 신규 코드가 만들 수 있으면 출시 차단으로 분류한다. 검증하지 못하면 배포 Gate 를 해제하지 않는다. (2) 사슬 식별자는 있으나 폐기 표식이 없는 행: 폐기되지 않은 정상 행이므로 회전은 정상이다. 폐기 의도가 기록된 행은 (c)로 닫힌다.
- **RFC 7009 §2.1 SHOULD 편차 (승인 근거 유지).** 권고는 refresh 토큰 폐기 시 같은 grant 의 access 토큰도 무효화하는 것이며, 서버가 access 폐기를 지원할 때 적용한다. 이 계약은 Owner 결정으로 AT 를 유지하므로 이 SHOULD 를 따르지 않는다(의도된 편차).
- **AT 유지의 기술 근거.** MCP access 토큰은 opaque 이며 grantId 로만 grant 에 연결된다. 사슬 식별자를 갖지 않아 사슬 단위로 추적해 폐기할 수 없다(근거 확인: PR #472 head 7de0c3e, `server/oauth/verify-access.mjs` 3단계 grant 조회, `server/oauth/dynamo-adapter.mjs` 의 chain 은 RefreshToken 에만 기록). AT 를 무효화하려면 grant 를 `revoked` 로 바꿔야 하고(§4.7 검증 3단계), 그러면 같은 grant 의 다른 사슬과 AT 까지 바뀌어 범위 제한이 깨진다.
- **잔여 위험 (명시).** 폐기 뒤에도 이미 발급된 AT 는 만료까지 MCP 리소스 서버에서 쓰일 수 있다. 기본 만료는 30분이다(`server/oauth/provider-config.mjs` 의 `accessTokenTTL` 기본값 30×60초, §4.2). 탈취된 AT 는 최대 30분간 유효하다. 즉시 차단이 필요하면 연결 해제(Grant 폐기, §10.2.a)를 쓴다. 이 경우 같은 grant 의 AT 도 함께 막힌다.
- **검증 상태.** 사슬 폐기, 회전 거부, 응답 우선순위, 64홉 상한, 부분 실패, 재시도, legacy 거부는 구현 시험 항목이며 이 계약 PR 에서는 NOT_RUN 이다. M01·M02 는 문서상 불변조건이고 구현 증거가 아니다.

#### 10.2.a Consent 상태 전이 검증표 (RPL-447 외부 검수 잔여 MAJOR 대조)

네 가지를 서로 분리해 정의한다. **동의 유효성**: `consentedAt` 이 있고, 재사용 시 `now − consentedAt < 8시간`, `disconnectedAt` 이 없거나 `< consentedAt`. **연결 해제 상태**: `disconnectedAt`(해제 시각 + O-2, 단조 증가)이 있다. **기록 보관**: `ttl`(DEC-139, 판정에 쓰지 않음). **토큰 폐기 수명**: Grant `revoked` 와 `RevokeRetry` 표식(§17.2.c, 판정은 Grant·토큰 레코드).

| # | 전이 | 쓰기(조건) | 동의 유효성 | 연결 해제 상태 | 기록 보관 `ttl` | 토큰 폐기 |
|---|---|---|---|---|---|---|
| S1 | 동의 | Core 동의 확정 → 핸드오프(`consentedAt`) | 아직 없음 | 변화 없음 | 변화 없음 | 해당 없음 |
| S2 | 기록 | (f) UpdateItem, `:new` 기준 (f1)(f2)(f3). 실패·타임아웃은 (i) 재조회. 행을 새로 만들 때 발급 이력이 있으면 그 Grant 목록을 이어받는다(DEC-183, 아래) | 성공 시 유효 | 보존(SET 안 함) | `:new + 8h + 90d + 10s` | 해당 없음 |
| S3 | Grant 발급 | grant 생성 TransactWriteItems 에 Consent `ConditionCheck`: `consentedAt` 존재, `consentedAt > :now − 8h`, 같은 트랜잭션에서 상태 행의 `mcpRevokedAfter` 가 없거나 `:boundAt` 보다 작음, `disconnectedAt` 없음 또는 `< consentedAt`, **`consentRef = :boundRef` 그리고 `consentedAt = :boundAt`**(인가 요청에 결합된 동의, 아래 동의 결합). 새 Grant 에 `consentedAt = :boundAt` 를 기록. 같은 트랜잭션에서 발급 이력 `GrantHistory#` 를 쓴다(DEC-183, 아래) | 확인만 | 확인만 | 변화 없음 | 새 Grant(그 동의의 Family) |
| S4 | 연결 해제 | ① (h) 마커 UpdateItem → ② 해당 accountId+clientId 의 **해제 대상 Family**(Grant `consentedAt <= :d`) 전부 `revoked` 조건부 확정(조건에 `consentedAt <= :d` 포함, §17.2.c 보존 규칙) → ③ 토큰 정리 | 이후 무효((f2), S3 ConditionCheck) | `:d = t + O-2` | 기존 레코드 `max(기존 ttl, t + 80s + W_max)`((h1)·(h2), 단축 없음), 없으면 tombstone `t + 8h + 90d + 10s`((h3)). 행 자체가 없고 발급 이력도 없으면 부재 확인 기록을 함께 쓴다(DEC-183, 아래) | ② 완료 전에는 성공 반환 금지. 부재 확인 기록이 유효하면 범위 안 유효한 Grant 없음으로 ② 를 충족한다(DEC-183) |
| S5 | 폐기 실패 | ② 또는 ③ 실패 → 해당 grantId 로 연결 해제 사유 `RevokeRetry` 표식(`retryReason = disconnect`, `disconnectAt = :d`, `accountId`, `clientId`, `disconnectKey`, `disconnectId`, 폐기 확정 전 `ttl` 없음, §17.2.c). 재시도의 Grant 폐기 조건에도 `consentedAt <= :d`(경계값 포함) 를 넣는다, 해제 응답은 "진행 중"(성공 아님). 재요청은 ①부터 멱등 반복(외부 재전송은 같은 `disconnectKey`, 내부 복구는 `disconnectId` 기준) | 무효 유지 | 유지 | 불변 | `RevokeRetry` 자동 발견(§17.2.c.1)이 재시도 |
| S6 | 재동의 | 새 핸드오프로 S2. `:new > t + O-2` 이고 신선해야 성공. **기본은 fail-closed**: 해당 accountId+clientId 의 기존 Family 논리적 폐기(`revoked` 확정)가 확인되기 전에는 재동의를 거부하고 "처리 중"을 응답한다(Q-447-1 결정됨 2026-12-14, 거부 유지). 판정은 두 상태를 구분한다. (가) 논리적 폐기 미완료(해제 범위 안 Grant 중 `revoked` 미확정이 있음): 거부하고 "처리 중". (나) 논리적 폐기 확인 뒤 물리적 토큰 정리 진행 중(표식이 남아 있어도 범위 안 Grant 가 모두 `revoked` 또는 없음): 재동의를 허용한다. 연결 해제 사유 `RevokeRetry` 표식은 (가)를 찾는 단서이며, 표식이 없다는 사실만으로 폐기 완료로 판단하지 않는다. 부재 확인 기록이 유효한 해제 표시는 (나)로 본다. 기록이 없는 표시는 이 근거로 허용하지 않고 계속 거부한다(DEC-183, 아래). 완료 확인 수단은 P3 에 남는다(UNKNOWN 이면 거부). 해제 직후(`:new ≤ t + O-2`) 동의는 실제 실패 → 클라이언트는 `/authorize` 부터 새 동의로 다시 시작 | 성공 시 유효 | 보존 | `:new + 8h + 90d + 10s` 로 갱신 | 이전 Grant 는 폐기된 채 남음(되살아나지 않음) |
| S7 | TTL 삭제 | DynamoDB TTL(시각 이후 임의 지연) | 판정에 쓰지 않음 | 마커 소멸 | 소멸 | 판정은 Grant·토큰 레코드(§4.7) |

**Family 논리적 폐기 완료 (MUST, MAJOR-04).** 연결 해제의 성공은 S4 ①(마커 기록)과 ②(그 accountId+clientId 의 Grant 중 `consentedAt <= :d`(해제 시각 이하) 인 해제 범위 Grant(`consentedAt` 이 없는 Grant 포함, §17.2.c) 전부 `revoked=true` 또는 Grant 없음 확인)를 모두 충족할 때만 반환한다. 하나라도 실패하거나 결과를 모르면 성공을 반환하지 않고, 실패한 grantId 는 기존 `RevokeRetry` 계약(§17.2.c, §17.2.c.1 (a)–(h))으로 넘긴다. 토큰 레코드 정리(③)는 `RevokeRetry` 가 마칠 수 있다. 검증 3단계(§4.7)가 Grant `revoked` 를 보므로 정리가 늦어도 새 요청은 거부된다. 해제 대상 Grant 를 찾는 열거 경로는 **UNKNOWN** 이다(새 인덱스는 이 범위 밖, 강한 일관성 필요). 열거 경로와 해제 진입점이 정해지기 전에는 연결 해제 기능을 켜지 않는다(진입점은 미확정, §17.7.b F절).

> **[개정 RPL-619 · DEC-183 · 2026-12-22 Owner 수정 방향 승인 · 발효는 main 병합 때(DEC-179)] 해제 표시의 부재 확인 기록과 Grant 발급 이력, 목록 이어받기 (S2·S3·S4·S6).** 목적은 연결 해제 뒤 재연결 문제를 고치는 것이다. 연결한 적이 없는 계정도 해제 뒤 정상으로 연결할 수 있어야 한다.
> - **쓰기(MUST).** S4 ① 의 원자적 쓰기에서 `Consent#` 행이 없으면 두 가지를 같은 트랜잭션의 조건으로 건다. `Consent#` 의 `attribute_not_exists(pk)` 와, 같은 (accountId, clientId) 의 Grant 발급 이력(`GrantHistory#`, 아래)의 `attribute_not_exists(pk)` 다. 두 조건이 모두 성립한 쓰기에서만 그 사실(부재 확인 기록)을 해제 표시에 남긴다. 부재 확인 기록의 속성 이름은 구현 PR 이 정한다. 쓰기 전 읽기 결과만으로 기록하지 않는다(MUST NOT).
> - **Grant 발급 이력(MUST, 항목 이름은 작성자 제안).** 동의 기록만 사라지고 Grant 가 남은 상태를 가려내기 위한 항목이다. 정의는 다음과 같다.
>   - 위치: Grant 와 같은 테이블(`oauth-state`, 구현의 토큰 테이블). 동의 테이블을 따로 두더라도 Grant 쪽에 둔다.
>   - 키: `pk = GrantHistory#<accountId>#<clientId>`. 구성 값에 `#` 이 있으면 거부한다(`Consent#` 키와 같은 규칙).
>   - 속성: `model = "GrantHistory"`, `accountId`, `clientId`, `grants`, `version`, `ttl`(숫자, epoch 초). 최상위 `grantId`·`uid` 등 인덱스 키 속성은 넣지 않는다.
>   - `ttl`: 그 쌍으로 발급된 Grant 의 `ttl` 중 가장 늦은 값 이상이다. Grant 의 `ttl` 은 `expiresAt + O-2`(10초)다(§17.2). 줄이지 않는다(MUST NOT).
>   - `grants`: 그 쌍으로 발급된 Grant 의 목록이다. 형식은 Map 이며 키는 grantId, 값은 그 Grant 의 `ttl`(숫자, epoch 초)이다. `Consent#` 의 Grant 목록은 만료 시각이 없는 String Set 이라 만료된 항목만 골라 정리할 수 없다. 그래서 이력은 만료 시각을 함께 둔다. 비어 있을 수 없다.
>   - `version`: 이력을 쓸 때마다 새로 만드는 128비트 이상의 무작위 값이다. 읽은 뒤 바뀌었는지를 이 값의 동등 비교로만 판단한다. 같은 초의 발급은 `ttl` 이 같을 수 있으므로 `ttl` 로 판단하지 않는다(MUST NOT).
>   - 쓰기: Grant 를 쓰는 모든 트랜잭션(첫 발급과 재저장)에 함께 넣는다. 먼저 이력을 ConsistentRead 로 읽는다. 이력이 없으면 조건은 `attribute_not_exists(pk)`, 있으면 `version = :읽은 값` 이다. 새 Grant 를 목록에 더하고(같은 grantId 가 있으면 더 늦은 값), `ttl` 은 기존 값과 새 Grant 의 `ttl` 중 늦은 값으로 쓴다. 조건이 어긋나면 다시 읽어 제한된 횟수만 재시도한다. 이력을 읽거나 쓰지 못하거나, 목록·`ttl`·`version` 이 없거나 형식이 틀리거나, Grant 의 `ttl` 을 정할 수 없으면 Grant 도 발급하지 않는다. 형식이 틀린 이력을 새 목록으로 덮어쓰지 않는다(MUST NOT).
>   - 정리: 위 쓰기에서 만료가 확실히 지난 항목만 함께 뺀다. 조건은 `now > 항목의 값 + O-2`(10초)다. 항목의 값에 이미 10초 여유가 있으므로, 발급 서버와 검증 서버의 시계가 서로 반대로 10초씩 어긋나도 아직 유효한 Grant 는 빠지지 않는다. 그 밖의 이유(개수, 크기, 폐기 여부)로는 빼지 않는다(MUST NOT).
>   - 크기: 별도 개수 상한을 두지 않는다. `Consent#` 의 Grant 목록에도 지금 상한과 정리가 없다. 정리한 뒤에도 저장소의 항목 크기 한도(400KB)를 넘으면 트랜잭션 전체가 실패하고 Grant 는 발급되지 않는다. 자리를 만들려고 유효할 수 있는 권한을 목록에서 빼지 않는다(MUST NOT).
>   - 삭제: 애플리케이션은 지우지 않는다(MUST NOT). TTL 로만 사라진다.
>   - 판정: 해제의 부재 조건은 행의 존재만 본다. `ttl` 이 지났어도 행이 남아 있으면 이력이 있는 것이다.
> - **기록하지 않는 경우(MUST NOT).** `Consent#` 행이 이미 있으면((h1)·(h2), `ttl` 만 없는 행 포함) 새로 기록하지 않는다. `Consent#` 행이 없어도 발급 이력이 있으면 기록하지 않는다. 이때는 부재 확인 기록 없는 표시만 쓰고, 해제는 지금처럼 완료로 답하지 않으며(incomplete) 재동의는 거부한다. 이력을 읽거나 확인하지 못한 때도 부재 확인 기록을 남기지 않는다. 이미 있는 표시에 나중에 덧붙이거나 일괄로 채우지 않는다. 연속 해제는 이미 있는 유효한 기록을 그대로 둔다.
> - **목록 이어받기(MUST, 방식은 작성자 제안).** 동의 기록이 없는데 발급 이력이 있으면 이전에 발급된 권한이 아직 유효할 수 있다. 새 동의가 그 목록을 이어받아, 이후 해제가 이전 권한까지 실제로 폐기하게 한다. 재연결은 거부하지 않는다.
>   - 쓰기: `Consent#` 행을 새로 만드는 모든 동의 쓰기에 적용한다(핸드오프 소비의 두 번째 단계 포함). 이력을 ConsistentRead 로 읽고, 같은 트랜잭션에서 `Consent#` 의 `attribute_not_exists(pk)` 와 이력 조건을 함께 건다. 이력이 있으면 조건은 `version = :읽은 값` 이고, 이력 `grants` 의 grantId 전체를 새 동의의 Grant 목록으로 쓴다. 이력이 없으면 조건은 `attribute_not_exists(pk)` 이고 목록을 쓰지 않는다.
>   - 조건 실패: 이력이나 동의 기록이 그사이 바뀐 것이다. 둘 다 다시 읽어 제한된 횟수만 재시도한다.
>   - 이력을 믿을 수 없는 경우: 읽기 실패, 목록 없음, 빈 목록, 형식 오류면 동의를 쓰지 않고 일시 오류로 답한다. 목록 없는 이력을 "권한 없음"으로 해석하지 않는다(MUST NOT). 이어받은 목록이 크기 한도를 넘어 쓰기가 실패해도 일부만 쓰지 않는다.
>   - 행이 이미 있는 경우: 동의 갱신과 해제 뒤 재동의는 기존 목록을 그대로 둔다. 이력에서 다시 이어받지 않는다.
>   - 이후 해제: 이어받은 Grant 도 평소 목록과 똑같이 다룬다. 각 Grant 자신의 `consentedAt` 으로 해제 범위(`consentedAt <= :d`)를 정하고, 모두 폐기 또는 부재가 확인되면 정상 완료한다. 완료를 늦추는 별도 기한은 없다.
>   - 이어받기는 권한을 새로 주지 않는다. 목록은 해제 대상을 찾는 데만 쓰고 인가나 토큰 검증의 근거로 쓰지 않는다(MUST NOT). 이미 폐기된 Grant 의 식별자가 다시 들어와도 폐기 상태는 그대로다. `revoked` 가 있는 Grant 는 다시 저장할 수 없고 토큰 검증도 거부한다. 다시 해제하면 이미 폐기된 것으로 확인될 뿐이다.
>   - 정상 만료: 동의 기록이 TTL 로 지워지고 이력 행만 늦게 남은 사용자는 만료된 식별자를 이어받을 수 있다. 해제 때 Grant 가 없으면 부재로, 남아 있으면 폐기로 확인되므로 연결도 해제 완료도 막히지 않는다.
>   - 동의 기록이 없는 상태에서 바로 해제하면 이어받지 않는다. 아래 "이력만 있을 때의 해제"를 따른다.
> - **이력만 있을 때의 해제(MUST, 방식은 작성자 제안).** 동의 기록은 없고 발급 이력만 있을 때도 이전 권한은 폐기한다. 다만 결과는 완료로 답하지 않는다(Owner 조건, DEC-183).
>   - 순서: 부재 확인 기록 없는 해제 표시를 먼저 저장한다. 그 뒤 이력을 ConsistentRead 로 읽는다. 표시가 있으면 새 발급이 커밋되지 않으므로(위 (다)) 뒤에 읽은 목록에서 빠지는 새 Grant 가 없다. 표시 저장이 확인되지 않으면 폐기를 시작하지 않는다.
>   - 폐기: 이력의 `grants` 에 있는 각 Grant 를 읽어 `accountId`·`clientId` 가 일치하고 `consentedAt <= :d` 인 것만 기존 조건부 폐기(§17.2.c 해제 범위 규칙)로 폐기한다. 실패하면 기존 `RevokeRetry` 표식(S5)을 남긴다. Grant 가 없거나 조건에 맞지 않으면 바꾸지 않는다.
>   - 복사 금지: 이력의 목록을 해제 표시의 Grant 목록에 옮기지 않는다(MUST NOT). 옮기면 이후 판정이 이를 확인된 동의 목록으로 읽어 완료로 답할 수 있다.
>   - 결과: 모두 폐기했어도 incomplete 로 답한다. 부재 확인 기록을 남기지 않고, 그 해제 표시 뒤의 재동의는 계속 거부한다. 이 폐기 결과를 완료 판정이나 S6 (나) 의 근거로 쓰지 않는다(MUST NOT).
>   - 반복: 같은 `disconnectKey` 의 재시도는 저장된 `:d` 로, 새 `disconnectKey` 의 해제는 (h1)·(h2) 분기로 확정한 자기 `:d` 로 같은 폐기를 다시 한다. 대상은 `consentedAt`, Grant 목록, 부재 확인 기록이 모두 없는 해제 표시다. 이미 폐기된 Grant 는 그대로 둔다.
>   - 이력을 믿을 수 없는 경우: 읽기 실패나 형식 오류면 일부만 추려 폐기하거나 폐기됐다고 추정하지 않는다. incomplete 로 답한다.
> - **이력 이상 알림(MUST, 코드 이름은 작성자 제안).** 형식이 틀린 이력을 만나면 `oauth_grant_history_invalid`, 크기 한도 때문에 이력이나 이어받기 쓰기가 실패하면 `oauth_grant_history_too_large` 를 고정 로그 코드로 남긴다. 계정, 클라이언트, Grant 의 식별자와 그 해시, 이력의 내용은 넣지 않는다(MUST NOT). 로그 기록이 실패해도 거부 결과는 바뀌지 않는다. 애플리케이션은 손상된 이력을 스스로 고치거나 지우지 않는다. 복구는 별도 승인을 받은 운영 절차로만 한다.
> - **판정(MUST).** 다음을 모두 만족할 때만 "유효한 Grant 없음"으로 판정한다: 부재 확인 기록이 있다, `consentedAt` 이 없다, Grant 목록이 없다. 판정은 ConsistentRead 로 한다. 하나라도 어긋나거나 읽지 못하면 확정 불가이며 거부한다(fail-closed).
> - **옛 표시(MUST).** 부재 확인 기록이 없는 표시는 지금처럼 확정 불가다. 해제는 완료로 답하지 않고 재동의는 거부한다.
> - **재동의 뒤.** S2 는 같은 원자적 쓰기에서 부재 확인 기록을 지운다(MUST). 그 뒤의 해제는 Grant 목록 열거로만 판정한다.
> - **동시 연결·해제(MUST).** 두 쓰기는 같은 `Consent#` 항목에서 직렬화된다. (가) 동의가 먼저 커밋되면 `attribute_not_exists(pk)` 가 실패한다. 다시 읽어 (h1)·(h2) 로 처리하며 부재 확인 기록은 남기지 않고 Grant 를 열거한다. (나) 해제 표시가 먼저 커밋되면 표시가 없다고 읽은 동의 쓰기는 조건 실패로 거부된다. 다시 시도하는 동의는 (f1)–(f3)과 S6 을 처음부터 다시 통과해야 한다. (다) Grant 발급은 S3 의 Consent `ConditionCheck` 가 필요하므로, 표시만 있는 동안에는 발급되지 않는다. (라) Grant 발급과 해제가 겹치면 발급 트랜잭션은 `Consent#` 갱신·Grant·발급 이력을 함께 커밋하거나 아무것도 커밋하지 않는다. 발급이 먼저면 해제의 부재 조건이 실패하고, 다시 읽어 Grant 를 열거하거나, 이력만 있으면 폐기한 뒤 거부한다. 해제가 먼저면 발급의 Consent 조건이 실패해 Grant 와 이력이 모두 생기지 않는다. 트랜잭션 충돌은 부재로 해석하지 않고 다시 읽는다. (마) 동의 기록이 없고 이력이 있는 상태에서 새 동의와 해제가 겹치면 역시 같은 `Consent#` 항목에서 직렬화된다. 동의가 먼저면 해제는 이어받은 목록을 읽어 이전 Grant 까지 폐기한다. 해제가 먼저면 동의 쓰기가 조건 실패하고, 부재 확인 기록 없는 표시이므로 재동의는 거부된다. (바) 새 동의와 Grant 발급이 겹쳐도 발급은 커밋된 동의가 필요하므로, 이어받은 목록에는 이전 Grant 만 있고 새 Grant 는 발급 트랜잭션이 같은 동의 목록과 이력에 더한다. 이전 동의로 진행 중이던 발급은 동의 결합 조건(S3)이 달라 실패하므로, 이어받은 뒤 목록 밖 Grant 가 생기지 않는다. 결과를 모르면 (i)대로 재조회하고, 확인되지 않으면 성공으로 답하지 않는다.
> - **행 부재를 근거로 쓰는 전제(MUST).** `Consent#` 행이 없다는 사실만으로는 "연결한 적 없음"과 "동의 기록이 사라짐"을 구분하지 못한다. 발급 이력이 이 둘을 구분한다. 다음 전제가 모두 성립할 때만 이 판정을 쓴다. (1) Grant 발급은 같은 트랜잭션에서 `Consent#` 의 존재를 확인하고 Grant 목록과 발급 이력을 기록한다. (2) 애플리케이션은 `Consent#` 와 발급 이력을 삭제하지 않는다. (3) 활성화 전 백링크 점검이 PASS 다. FAIL 이나 확인 불가면 켜지 않는다.
> - **수명 계산.** Grant 는 동의 뒤 8시간 안에만 발급된다(S3). Grant 의 `expiresAt` 은 발급 뒤 90일 이하이고 `ttl` 은 거기에 10초를 더한다. 그래서 `Consent#` 의 `ttl`(`consentedAt + 8시간 + 90일 + 10초` 이상)과 발급 이력의 `ttl` 은 모두 그 Grant 의 `ttl` 보다 이르지 않다. TTL 삭제가 최대 10초 이르게 일어나도 그 Grant 는 이미 만료됐다. 이 계산은 TTL 오차가 10초 이하라는 가정에 기대며, 그 가정은 P2 로 아직 검증되지 않았다(NOT_RUN).
> - **이력이 없는 Grant(MUST).** 활성화 전 점검은 Grant 마다 발급 이력이 있고 이력의 `ttl` 이 그 Grant 의 `ttl` 이상인지 ConsistentRead 로 확인한다. 하나라도 누락·부족·읽기 실패면 FAIL 이다. 아직 유효할 수 있는 Grant(`now <= Grant 의 ttl + O-2`)는 이력의 `grants` 에도 있어야 하고 그 값이 Grant 의 `ttl` 이상이어야 한다. 없거나 이르거나 이력에 목록이 없으면 FAIL 이다. 만료가 확실히 지나 이력에서 정리된 Grant 는 이 항목에서만 제외한다. `Consent#` 의 Grant 목록에 있어야 한다는 기존 확인은 모든 Grant 에 그대로 적용한다.
>   - 도입 전 Grant: 이력이 없으므로 FAIL 이고 활성화가 차단된다. 이력을 나중에 채우는 작업은 이 개정의 범위가 아니며 별도 승인이 필요하다.
>   - 배포 전환 중: 옛 버전은 이력 없이 Grant 를 발급할 수 있다. 옛 버전이 요청을 더는 받지 않고 진행 중이던 요청도 끝난 뒤에 점검한다. 그 전에는 연결 해제를 켜지 않는다.
>   - 활성화 뒤: 이력과 그 목록을 쓰고 새 동의에 목록을 이어받는 버전만 동의 기록, Grant 발급, 해제를 처리한다. 둘 중 하나라도 모르는 버전으로 되돌리려면 연결 해제를 먼저 끈다. 다시 켜려면 새 점검 PASS 가 필요하다.
>   - 발급 이력 조건 없이 부재 확인 기록을 남기는 버전과, 목록 없는 이력을 쓰는 버전은 배포하지 않는다(MUST NOT). 목록까지 담는 버전만 배포한다.
> - **main 병합 전 시험.** 새 판정은 main 병합 때 발효한다. 그 전의 DEV 해제 시험(DEC-181)에는 새 판정을 쓰지 않는다(MUST NOT). 부재 확인 기록을 근거로 완료 판정하지 않는다. 예외는 DEC-183 의 "Owner 승인된 DEV 시험 예외"뿐이다. 그 기록의 dev 병합부터 만료까지 DEV 지정 시험 계정의 시험에만 새 판정을 쓸 수 있다. 연결 해제를 켜려면 DEC-181 의 조건과 승인이 따로 필요하다. 시험은 실제로 연결돼 동의 기록과 Grant 가 모두 있는 지정 시험 계정으로만 한다. 연결 이력이 없는 계정의 해제 결과는 시험 근거로 세지 않는다.
> - **전제가 깨진 경우(MUST).** 백업 복원, 수동 삭제, 테이블 교체처럼 동의 기록이나 발급 이력이 정상 TTL 밖에서 사라졌을 수 있으면 연결 해제를 끄고, 백링크 점검 PASS 를 다시 받기 전에는 켜지 않는다(작성자 제안).
> - **알려진 한계.** (1) 동의 기록과 발급 이력이 모두 사라지고 Grant 만 남으면 해제 시점에는 구분할 수 없다. 위 점검과 삭제 금지로만 막는다. (2) 동의 기록은 TTL 로 지워졌는데 발급 이력의 삭제가 늦어진 사이에 해제하면 거부로 남는다. 안전한 쪽의 실패이며, 그 해제 표시가 TTL 로 사라질 때까지 재연결이 막힐 수 있다. (3) 동의 기록이 사라진 뒤 재연결하지 않고 바로 해제하면 이전 권한은 폐기하지만 결과는 거부로 남고, 그 해제 표시가 TTL 로 사라질 때까지 재연결도 거부된다. Owner 조건에 따른 결과다. 이전 권한이 만료까지(발급 뒤 최대 90일) 남을 수 있는 경우는 폐기가 실패해 재시도가 끝나지 않았거나, 이력을 읽지 못하거나 이력이 손상된 때다. (4) `Consent#` 의 Grant 목록은 이 개정으로 정리되지 않는다. 동의를 계속 갱신하는 계정은 이 목록이 계속 늘 수 있고, 크기 한도에 이르면 새 발급이 실패한다. 이 목록의 정리는 별도 개정이다.
> - **TTL 판정 금지와의 관계.** 만료·삭제된 Grant 를 TTL 만으로 완료 판정하지 않는다는 규칙은 그대로다. 목록에 있는 Grant 는 여전히 개별로 폐기 또는 부재를 확인한다. 이 판정은 목록을 가진 행이 없었음을 원자적으로 확인한 경우에만 쓴다. 이어받은 Grant 도 개별로 확인한다. 이력 목록의 정리는 행의 삭제 여부가 아니라 토큰 검증이 강제하는 `expiresAt` 이 여유를 두고 지났는지를 본다.
> - **바뀌지 않는 것.** P1–P4 의 조건과 상태, 활성화 차단, DEC-181 시험 예외의 조건. IAM 의 허용 Action·Resource 도 바꾸지 않는다(같은 테이블, §17.3). 이 개정은 P3 를 닫지 않는다.
> - **시험(NOT_RUN).** 기존 O472-M02 기대값을 나눈다. (1) 부재 확인 기록이 없는 표시: 확정 불가 유지. (2) 부재 확인 기록이 있고 `consentedAt`·Grant 목록이 없는 표시: 유효한 Grant 없음으로 완료, 이후 새 동의로 정상 연결. (3) 살아 있는 동의 기록에 Grant 가 없는 기존 양성 대조: 유지. (4) 동의 기록이 사라졌는데 Grant 와 발급 이력이 남은 상태(O472-M02 원래 상황): 거부 유지. 이전 Grant 는 폐기되고 그 access·refresh 가 거부되지만, 부재 확인 기록과 Grant 목록은 표시에 남지 않고, 해제는 완료로 답하지 않으며, 재동의는 거부된다. 같은 키 재시도와 새 키 해제도 같은 결과다. 다른 계정·클라이언트의 Grant 와 `consentedAt > :d` 인 Grant 는 바뀌지 않는다. 폐기 실패는 `RevokeRetry` 로 남고, 이력 읽기 실패와 형식 오류는 incomplete 다. 백링크 점검도 FAIL 이다. (5) 위 (가)·(나) 경합 각각, 연속 해제, 재동의 뒤 기록 제거. (6) 발급 이력: Grant 와 함께만 커밋되고, 이력 쓰기가 실패하면 Grant 도 없으며, 더 이른 `ttl` 의 발급이 기존 `ttl` 을 줄이지 않되 목록에는 더해진다. 동시 발급 둘이 모두 목록에 남는다. 정리는 `now > 값 + 10초` 인 항목만 빼고 경계값은 남긴다. 크기 한도를 넘으면 Grant 가 발급되지 않고 기존 목록이 그대로다. (7) 위 (라) 의 두 순서. (8) 이력이 없거나 이력의 `ttl` 이 짧은 Grant: 점검 FAIL. (9) 목록 이어받기: 동의를 쓰는 모든 경로에서 이력의 목록 전체가 새 동의에 들어가고, 이후 해제가 이전 Grant 와 새 Grant 를 모두 폐기한 뒤 완료되며, 폐기된 Grant 의 access·refresh 가 거부된다. 이력이 읽은 뒤 바뀌면(`ttl` 이 같은 경우 포함) 다시 읽는다. 읽기 실패, 목록 없음, 형식 오류면 동의도 Grant 도 쓰이지 않는다. 이미 폐기된 Grant 를 이어받아도 되살아나지 않는다. 이력 행만 늦게 남은 정상 만료 사용자는 연결과 해제 완료가 모두 된다. (10) 위 (마) 의 두 순서와 (바). (11) 유효할 수 있는 Grant 가 이력 목록에 없거나, 어떤 Grant 든 동의 목록에 없음: 점검 FAIL. (12) 이력 이상 알림: 손상과 크기 초과 각각 고정 코드가 남고 식별자와 해시는 남지 않는다.

**동의 결합과 Family 구분 (MUST, MAJOR-04).** 반례: S4·S5 폐기가 진행 중일 때 S6 재동의가 성공하면, 해제 전에 시작된 인가 요청이 새 동의로 S3 ConditionCheck 를 통과하거나, 이전 해제의 `RevokeRetry` 가 새로 만든 Grant 를 폐기할 수 있다. 이를 다음 불변식으로 막는다. (1) **동의 결합.** 인가 요청(AS 세션·code)은 그 요청이 근거로 삼은 동의의 `consentRef` 와 `consentedAt` 을 기록한다(핸드오프로 새로 기록한 동의면 (f)의 `:ref`·`:new`, 기존 동의를 재사용하면, 계정을 이미 확인할 수 있는 요청은 `/authorize` 에서 ConsistentRead 로 읽은 원래 값을, 계정을 아직 모르는 요청은 계정 확정 시점(10.2.c-4)에 ConsistentRead 로 읽은 값과 `consentVersion`을 쓴다). S3 ConditionCheck 는 저장된 `consentRef`·`consentedAt` 이 이 값과 같을 때만 성공한다. 재동의로 Consent 가 바뀌면 이전 인가 요청은 새 동의로 Grant 를 받지 못한다. 기존 `consentRef`(nonce 해시, (f)·(i))를 그대로 쓰며 새 테이블은 없다. (2) **Family 구분.** Grant 는 결합된 `consentedAt` 을 갖는다. 해제 대상 Family 는 `consentedAt <= :d` 인 Grant 이고(정확히 같은 값도 폐기 대상), 정상 재연결 Family 는 (f2)에 따라 `consentedAt > :d` 이므로 두 집합은 겹치지 않는다. (3) **폐기 범위.** S4 ②와 연결 해제 사유 `RevokeRetry`(`retryReason = disconnect`) 의 Grant 폐기 조건은 `consentedAt <= :d` 와 `accountId`·`clientId` 일치를 포함한다(§17.2.c 해제 범위 규칙). 이전 해제의 재시도는 새 Family 를 폐기하지 못한다(조건 실패는 대상 아님으로 처리). 토큰 재사용 탐지 등 기존 Family 폐기 사유의 `RevokeRetry` 에는 이 범위 제한을 두지 않으며 기존 계약(§17.2.c·§17.2.c.1)을 그대로 따른다. (4) **폐기 중 재연결(fail-closed 기본).** 논리적 폐기(범위 안 Grant `revoked` 확정) 완료 전 재동의는 거부한다(S6 (가)). 물리적 토큰 정리만 남은 상태는 재동의를 막지 않는다(S6 (나)). 표식 부재는 완료 근거가 아니다. 완료 확인 수단은 Grant 열거 경로(P3)에 기대므로 UNKNOWN 이고 P3 와 함께 활성화 차단이다. **Q-447-1 결정됨(2026-12-14, 거부 유지, RPL-447).** 기존 Family 의 논리적 폐기가 확인되기 전에는 재동의·재연결을 허용하지 않는다. 판정 기준은 S6 (가) "논리적 폐기 미완료"(해제 범위 안 Grant 중 `revoked` 미확정이 있음)이며, 그러면 재동의를 거부하고 사용자에게 "처리 중"을 안내한다. 연결 해제 사유 `RevokeRetry` 표식은 단서일 뿐이고, 표식이 없다고 완료로 보지 않는다. 물리적 토큰 레코드 삭제 완료까지 기다리지 않는다. 완료 후에는 정상 재연결을 허용한다. 기존 `RevokeRetry` 를 재사용하며 별도 인프라는 추가하지 않는다. P1–P4 와 기존 Owner Gate 는 유지한다. (5) Grant 열거와 해제 진입점은 P3 미확정으로 유지한다.

**반례 대조.**

| 반례 | 막는 곳 | 근거 |
|---|---|---|
| Put 이 `disconnectedAt` 을 지움 | S2 | (f) PutItem 없음, `disconnectedAt` SET 안 함, T8 (마) |
| 해제 후 늦은 최초 동의 | S4 tombstone + S2 (f2) | (h) tombstone, (k)(1)(3) |
| TTL 만료로 마커가 사라짐 | S4 보관 + S7 | (h) 최소 연장으로 마커가 `t + 80초 + W_max` 이후까지 남는다. (k)(2)(3). 전제 P1·P2 |
| TTL 갱신 비원자성(읽고 나서 쓰기) | S4 | (h1)–(h3) 각 분기가 비교와 갱신을 원자적 쓰기 1회로 커밋, 다른 쓰기는 `ttl` 을 줄이지 않음. T8 (나), 전제 P4 |
| 시계 역전 | S4 (h) 단조 조건, S2 (f3) | (h) 멱등 성공, (k) 시계 전제(NOT_RUN, ④a 증거) |
| 연속 해제 | S4 | (h) 조건 `disconnectedAt < :d`, 실패는 멱등 성공, 마커 감소 없음 |
| 지연 쓰기와 SDK 재시도 | S2 | (f) W 정의(SDK 재시도 끔, 앱 재시도는 `:lower` 재계산), (i) `consentRef` 재조회로 멱등 성공·실제 실패 구분. 타임아웃·관측 지연은 증명으로 쓰지 않음. 전제 P1 |
| 해제와 재동의의 경쟁 | S2·S4, 같은 Consent 항목에서 직렬화 | 해제 전 동의(`:new ≤ t`)는 먼저 커밋돼도 `:new < :d` 이므로 해제 뒤 무효(S3 ConditionCheck), 늦게 커밋되면 (f2) 거부. `:new > t + O-2` 인 새 동의만 유효(S6). T8 (바), 전제 P2 |
| 부재 확인 직후 동의 생성(DEC-183) | S2·S4, 같은 Consent 항목에서 직렬화 | 동의가 먼저면 `attribute_not_exists(pk)` 실패로 부재 확인 기록이 남지 않는다. 표시가 먼저면 동의 쓰기가 조건 실패다. 위 "부재 확인 기록" 시험 (5) |
| 동의 기록만 사라지고 Grant 가 남은 상태의 해제(DEC-183) | S3·S4, 발급 이력 `GrantHistory#` 의 부재 조건 | 해제 표시를 먼저 저장하고 이력으로 이전 Grant 를 폐기한다. 이력이 있어 부재 확인 기록은 남지 않고, 해제 결과는 incomplete 이며 재동의가 거부된다. 시험 (4)·(7) |
| 동의 기록이 사라진 뒤 새로 동의하고 해제(DEC-183) | S2·S4, 발급 이력의 목록 이어받기 | 새 동의가 이전 목록을 이어받으므로 해제가 이전 Grant 와 새 Grant 를 모두 폐기하고 완료한다. 시험 (9)·(10) |
| 폐기 부분 실패 | S5 | Family 논리적 폐기 완료, `RevokeRetry` |
| 재동의 `ttl` SET 이 마커 보존 하한을 줄임 | S2·S6 | (f) 재동의 `ttl` 논증: `:new > t + O-2` 와 P1 상한 `W_max < 8h + 90d + 10s − 80s` 로 새 `ttl > t + 80s + W_max`. 상한 미보장 시 P1 차단. T8 (나) |
| 한 서버 시계 역행·요청 내 불연속·판독기 오류 | S2·S3·S4 | (k) 두 시계 위험 구분. 이 세 가지는 fail-closed(기록·판정 거부). 직접 관측 불가(동기화 상태)는 거부 조건이 아니며 P2 Gate 가 맡는다. 요청 사이 벽시계 전진은 감지하지 못하는 한계다. T8 (라) |
| 해제와 Grant 발급의 경쟁 | S3 ConditionCheck + S4 순서 | 마커(①)가 먼저 쓰이므로 그 뒤의 grant 트랜잭션은 ConditionCheck 에서 실패한다. 마커 전에 커밋된 Grant 는 ② 열거 대상이다. 같은 Consent 항목에서 직렬화된다. T8 (사) |
| 해제와 Family 폐기의 경쟁(폐기 중 새 Grant) | S3·S4·S5 | ① 마커 뒤 새 Grant 는 S3 에서 실패하므로 ② 열거 집합이 늘지 않는다. ② 미완료·부분 실패는 성공 미반환과 `RevokeRetry`. 전제 P3 |
| 폐기 중 재동의 뒤 이전 인가 요청의 Grant 발급 | S3·S6 | 동의 결합(1): ConditionCheck 가 `consentRef`·`consentedAt` 일치를 요구하므로 이전 요청은 실패. 기본은 폐기 완료 전 재동의 거부(4). T8 (사) |
| 이전 해제의 `RevokeRetry` 가 새 Family 폐기 | S4·S5 | 폐기 조건 `consentedAt <= :d`(3), 새 Family 는 `consentedAt > :d`(2). T8 (사) |

**활성화 차단 전제(검증 전 연결 해제와 ④a 불가, Owner 결정 2026-12-14).** P1 `W_max`(값·근거의 정본은 이 항목 한 곳, D-m01): W 안전 예산 `W_write 상한 + ε_ttl + m`(§10.2 (f) W 안전 예산). `W_write` 는 신선도 검사부터 커밋까지의 최대 지연 상한이며, `W_write` 와 `m` 의 측정·검증이 활성화 차단 조건이다. 쓰기 쪽 강제 수단이 없어 검증할 수 없는 전제다. 타임아웃·관측 최대 지연은 증명이 아니다. P1 은 tombstone 과 재동의 `ttl` 안전을 위해 `W_max < 8시간 + 90일 + 10초 − 80초` 를 포함한다. P2 시간 안전성: (i) 신뢰 시간 기준은 Amazon Time Sync(NTP) 기준 UTC 다. (ii) 허용 오차는 Core·OAuth 시계 각각과 DynamoDB TTL 삭제 기준 시계 사이의 절대 오차를 포함해 δ ≤ O-2(10초)다(NOT_RUN). TTL 은 판정에 쓰지 않으므로 TTL 시계 오차는 마커를 일찍 지우는 방향만 위험하며, (h)의 `:floor` 여유가 이 오차를 흡수한다는 점도 실측 대상이다. (iii) 콜드 스타트 뒤 첫 판정 전에 기준점을 기록하고, 판정 때마다 역행·불연속 검사를 한다. 통과 전에는 Consent 기록·해제 마커·동의 판정을 하지 않는다((k)). (iv) 운영 중 역행·불연속·판독기 오류 등 관측 가능한 이상이 나면 fail-closed 로 거부한다. 동기화 불명은 그 자체로 이상이 아니다. (iii) 판독 정의(RPL-448, Owner 2026-12-16 답변): 콜드 스타트에 기준점을 기록한다. 판정 직전마다 벽시계와 monotonic 경과 차이를 O-2 이하로 확인하고, 역행이 없는지 확인한다. 역행은 콜드 스타트 기준점과 직전 관측값 두 기준으로 본다(예: 관측 100 → 110 → 109 이면 109 는 직전 관측 110 보다 뒤로 간 역행이다). 판독기 오류나 역행·불연속이 있으면 fail-closed 다. 동기화 상태를 직접 확인할 수 없다는 사실만으로는 매 요청을 거부하지 않는다. DynamoDB 응답 Date 헤더 비교는 보조 이상 감지로만 쓰며, 이상이면 fail-closed 다. 판독 성공은 절대 오차 δ 나 NTP 동기화 상태의 증명으로 쓰지 않는다(검증 불가 가정). 시간 기준은 AWS 관리형 NTP(Amazon Time Sync)다. 실제 NTP 동기화 상태나 TTL 시계 오차 상한을 증명했다고 처리하지 않는다(아래 표). 새 시계 서비스나 새 저장소는 두지 않는다. **P2 활성화 차단 조건(실측·증명 전 차단).** 다음 셋이 실측·증명되기 전에는 연결 해제와 ④a 를 켜지 않는다: (1) `W_max = W_write 상한 + ε_ttl + m`(§10.2 (f) W 안전 예산, 공식 불변). 1200초는 #450 구현이 둔 `W_write` 상한의 임시 전제(미확정)일 뿐 `W_max` 상한이 아니다. `W_write` 를 1200초로 두면 `W_max ≥ 1210초 + m`(ε_ttl 10초 예시)이어야 한다. **DEV 검증 후보값(Owner 결정 2026-12-15, 질문 박스 확정).** `W_write` 1,200초, `ε_ttl` 10초, 추가 안전 여유 `m` 90초, `W_max` 1,300초. 기존 Consent 레코드의 해제 마커 TTL 하한은 해제 시각 + 1,380초(23분 = 80초 + `W_max`)다. 이 값은 DEV 검증 후보이며 안전성이 증명된 운영 상한도, 기능 활성화 승인도 아니다. 기존 1,200초를 `W_max` 로 정의하면 MUST NOT 이다(1,200초는 `W_write` 후보다). 후보값을 확정하려면 DEV 에서 다음을 실측해야 한다(MUST, 전부 NOT_RUN): (가) Lambda timeout 설정값이 `W_write` 이하인지, (나) SDK 재시도가 꺼져 있고 앱 재시도가 `:lower` 를 다시 계산하는지, (다) Lambda 타임아웃 뒤에도 DynamoDB 쓰기가 커밋될 수 있는 최대 지연, (라) 시계 오차(아래 (2)), (마) 콜드 스타트 뒤 첫 판정까지의 지연(아래 (3)). 하나라도 후보값을 넘으면 후보값을 쓰지 않고 다시 Owner 결정을 받는다. 구현 상수는 #472 에서 이 값에 맞춘다. Owner 가 확정한 범위는 구조 `ttl = max(기존 ttl, 해제 시각 + 80초 + W)` 와, W 값과 안전 조건을 이 Identity 계약에서 확정한다는 것까지다(DEC-139 보강). 타임아웃·관측 최대 지연은 증명이 아님, (2) (ii)의 절대 시계 오차 δ ≤ O-2 와 TTL 기준 시계 절대 오차 상한 `ε_ttl`(W 안전 예산의 항) 실측. 두 상한은 서로 다른 Lambda 실행 환경 사이에서도, 운영 기간 동안 시간이 지나도 유지된다는 증거여야 한다(한 인스턴스·한 시점 측정은 증거가 아님), (3) (iii)의 콜드 스타트 시계 검증(판독기) 구현. 이 항목은 구현 PR 에서 충족 대상이다. 판독기 PASS 는 (1)·(2)의 증명이 아니다. W_max·δ·ε_ttl 이 실측만으로 안전 상한으로 증명되지 않으면 UNKNOWN 으로 두고 활성화를 차단한다(Owner 2026-12-16). 하나라도 미증명이면 기존 재검토 조건(§10.2 (f) P1 문단, DEC-139 보강의 Owner 재검토)을 적용한다. 철회된 90일 보관안은 이 조건으로 부활하지 않는다. P3 해제 대상 Grant 열거 경로(강한 일관성, UNKNOWN)와 해제 진입점(§10.2.b 로 확정, Owner 승인 2026-12-14. 구현·해제 엔드포인트 배치는 UNKNOWN. 응답 유실 뒤 재시도는 §10.2.b 의 재시작 경로, 키 매핑 확인 불가는 미완료), Family 논리적 폐기 완료 확인 수단(재동의 거부 판정용, UNKNOWN. 판정 기준은 Q-447-1 결정(2026-12-14, 거부 유지)에 따라 S6 (가) 논리적 폐기 미완료이며, `RevokeRetry` 표식은 단서일 뿐 표식 부재는 완료 근거가 아니다). P3 부분 실패 복구 계약: 마커 쓰기(S4 ①)는 성공했지만 Grant 열거나 `RevokeRetry` 기록 전에 종료되면 해제 응답은 성공이 아니다(S4). 완료 여부는 마커나 표식이 아니라 열거 경로로 범위 안 Grant 의 `revoked` 를 다시 확인해 판정한다. 마커는 기존 레코드면 `t + 80초 + W_max` 뒤 TTL 로 사라질 수 있으므로 복구는 마커 존재에 기대지 않는다. 같은 해제의 복구는 §10.2 (h) 해제 식별에 따라 `disconnectKey`(→ `disconnectId`)로 기존 `:d` 를 보존해 ①부터 다시 한다(재동의로 생긴 새 Family 를 폐기하지 않는다). 새 키를 가진 UI 해제만 새 `:d` 를 쓴다. 키 매핑의 저장 위치와 보존 기간(새 테이블·GSI 여부)은 P3 연결 범위이며 이 계약에서 확정하지 않는다. 마커 TTL 만료나 표식 부재 뒤에도 `disconnectId` 의 해제 범위와 폐기 완료를 확인하는 경로는 P3 범위이며, 정해지기 전에는 그 해제 범위 안 Family 가 살아 있을 수 있다(잔여 위험). 이 재확인·재요청 경로가 구현 PR 에서 정해지기 전에는 P3 활성화 차단이 유지된다. **P3 활성화 차단 조건(실측·증명 전 차단).** 논리적 폐기 완료 증명(강한 일관성 열거로 해제 범위 안 Grant 전부 `revoked` 또는 없음을 확인하는 경로)과 위 부분 실패 복구가 구현·시험(T8 (사))으로 증명되기 전에는 연결 해제를 켜지 않는다. 미증명이면 기존 재검토 조건을 적용하며, 90일 보관안은 부활하지 않는다. P4 (h1)–(h3) 분기의 원자성·단조성 실측(T8 (나), NOT_RUN). 하나라도 근거가 없으면 연결 해제와 ④a 를 켜지 않는다.

**P2 시계 판독 검증 범위(RPL-448).** 검증 가능 조건은 판독기로 확인할 수 있다. 검증 불가 가정은 AWS 관리형 전제다. 판독기 PASS 는 이 가정들의 증명이 아니다. 직접 관측 불가는 매 요청 거부 조건이 아니다(런타임 층은 역행·불연속·판독기 오류만 본다). 안전 상한(δ·ε_ttl·W_max)은 P2 Gate 가 따로 검증한다. 두 열은 행별 대응이 아니다.

| 검증 가능 조건 | 검증 불가 가정 |
|---|---|
| 역행: 벽시계가 콜드 스타트 기준점보다 뒤로 가거나 직전 관측값보다 뒤로 간 경우(예: 100 → 110 → 109), fail-closed | Amazon Time Sync 동기화 상태 자체(NTP 동기화 증명 아님, NOT_RUN) |
| 불연속: 벽시계와 monotonic 경과 차이가 O-2(10초) 초과(fail-closed) | Lambda 실행 환경 간 절대 오차 δ ≤ O-2(NOT_RUN, 한 인스턴스·한 시점 측정은 증거 아님) |
| 보조 이상: DynamoDB 응답 Date 헤더 비교 결과(보조 감지, 임계는 구현 PR 이 정하고 NOT_RUN) | TTL 기준 시계 오차 ε_ttl(NOT_RUN) |
| (한계) 요청 사이 벽시계 전진은 감지하지 않는다(단독 잠금 조건 아님) | Lambda 유휴 후 복귀 시 벽시계·monotonic 동작의 DEV 실측(NOT_RUN) |

**P1–P4 남은 차단 조건 요약(현재 계약 문구 요약, 상태를 새로 정하지 않는다).**

| 조건 | 상태 | 남은 증거 |
|---|---|---|
| P1 `W_max` (`W_write` + `ε_ttl` + `m`) | NOT_RUN (DEV 후보값 1,300초, 증명 아님) | (가) Lambda timeout ≤ `W_write`, (나) SDK 재시도 off·`:lower` 재계산, (다) 타임아웃 뒤 최대 커밋 지연, (라) δ·ε_ttl 실측, (마) 콜드 스타트 뒤 첫 판정 지연 |
| P2 시간 안전성 | 판독 정의 추가(RPL-448), 시계 오차 증명 NOT_RUN, 판독기 구현 대기 | (1) `W_max` 실측, (2) δ·ε_ttl 실측(여러 실행 환경·운영 기간 유지 증거), (3) 판독기 구현 |
| P3 해제 열거·폐기 증명·부분 실패 복구 | UNKNOWN, 구현·시험 미증명(T8 (사)) | 강한 일관성 열거 경로 증명, 마커 없는 복구 경로 시험, Family 폐기 완료 확인 수단 |
| P4 (h1)–(h3) 분기 원자성·단조성 | NOT_RUN(T8 (나)) | 원자성·단조성 실측 |

이 요약은 활성화 가능 여부를 판정하지 않는다. 한 조건만 충족돼도 나머지가 미증명이면 연결 해제와 ④a 는 켜지 않는다. 시간 검증(P2 (3))만으로 모든 활성화 조건이 충족되지 않는다.

> **[Owner 승인 2026-12-22 RPL-447 · DEC-181 · dev 병합부터 효력(이 시험 예외 한 건만, DEC-179 의 한정 예외)] 격리된 연결 해제 시험 예외.** 위 활성화 차단 전제의 좁은 예외다. dev 병합 전에는 위 전제가 그대로 적용된다. DEC-179 의 일반 규칙(main 병합부터 발효)은 그대로이며, 다른 계약 변경에는 이 예외를 쓰지 않는다. 일반 계정과 PROD 에는 적용하지 않는다. 근거: Owner 조건부 승인 2026-12-22, [RPL-447 코멘트 12352](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=12352).
> - **조건(MUST, 모두 충족).** (1) DEV 환경에서만 한다. (2) 서버 허용 목록에 든 시험 계정만 해제할 수 있다(§10.2.b 5단계 허용 목록 확인). (3) 한 번의 시험 동안만 켜고, 완료를 확인하면 끈다. 실패하거나 결과가 불명확해도 끈다(작성자가 제안한 안전 조건, Owner 원문 아님). (4) 켜기 전에 시험 계정 격리가 서버에서 보장되고 일반 사용자에게 영향이 없다는 증거를 남긴다. 서버가 허용 목록 밖 계정을 거부한다는 검증 증거가 없으면 켜지 않는다(MUST NOT). 격리가 불가능하면 실행하지 않는다. Owner 원문과 작성자 제안의 구분은 DEC-181 을 따른다.
> - **격리 증거 두 단계(작성자 제안, Owner 원문 아님).** 쓰기 0건은 해제 기록·동의·Grant 기준이다.
>   - 켜기 전: 배포할 SHA 와 같은 커밋에서 목록 밖 계정 거부와 쓰기 0건을 확인하는 자동 시험이 통과해야 한다. 배포본의 허용 목록 설정도 확인한다.
>   - 켠 직후, 시험 계정의 해제보다 먼저: 목록 밖 시험용 계정 1개의 거부를 로그 고정 코드(§10.2.b 5단계)와 쓰기 0건으로 확인한다. 실패하면 즉시 끄고 진행하지 않는다.
> - **복구 재시도(작성자 제안, Owner 원문 아님).** 미완료로 끈 경우, 같은 시험 계정·같은 `disconnectKey` 의 복구 재시도에 한해 나머지 조건을 다시 확인하고 켤 수 있다. 끝나면 끈다. 시험 배포(아래 시험 결과의 정의)가 다르면 이전 결과와 합쳐 PASS 로 하지 않는다(MUST NOT).
> - **시험 결과.** 시험 배포는 "커밋 SHA + 허용 목록 설정" 조합으로 식별한다. 둘 중 하나라도 다르면 다른 배포 버전이며, 다른 조합의 결과를 합쳐 PASS 로 처리하지 않는다(MUST NOT). 허용 목록 설정은 값이나 해시 대신 비식별 설정 버전 번호로 기록하고, 목록이 바뀔 때마다 새 번호를 쓴다(MUST).
> - **바뀌지 않는 것.** P1–P4 가 닫혔다는 뜻이 아니며 위 표의 상태는 그대로다. 일반 공개와 ④a 는 여전히 금지이고 PROD 조건도 그대로다. 해제 활성화의 다른 선행 조건과 별도 Owner Gate 도 그대로다. 여기서 별도 Owner Gate 는 배포·PROD·일반 공개 등 이 예외 밖의 승인을 뜻하며, 이미 승인된 격리 시험 자체의 재승인을 뜻하지 않는다. 위 격리 증거 조건은 그대로 충족해야 한다.

#### 10.2.b 해제 Handoff (`purpose = disconnect`, 진입점 확정, RPL-447·RPL-464, Owner 승인 2026-12-14)

> **상태.** 계약 문서만 바꾼다. 구현·IAM 변경·활성화는 이 PR 범위 밖이다. 새 DEC 를 만들지 않는다. DEC-140 이 "미정(제안)"으로 남긴 연결 해제 진입점을 이 절로 계약에 반영한다(DEC-140 본문은 고치지 않는다). 기존 `login_bridge`(consentedAt 등)의 의미는 바꾸지 않는다. **Owner 결정(2026-12-14, 외부 검수 R1 반영):** bindingHash 없는 해제는 채택하지 않는다. disconnect 에도 login_bridge 의 브라우저 결합(`__Host-devai_bind`, `bindingHash`)을 재사용한다. Core 가 깨어나는 동안의 해제 지연은 아래 표시 규칙을 지키는 조건으로 수용한다. §10.2.a P1–P4 활성화 차단 전제는 그대로다.

**해결할 문제.** 사용자가 연결을 해제하는 동작(§10.2.a S4)은 OAuth Lambda 만 할 수 있다(Core 는 oauth-state 권한 0, §17.3, DEC-141). 그런데 누가 사용자 인증·인가를 하고, Lambda 에 해제 요청이 어떻게 안전하게 닿는지가 정해지지 않았다. Lambda 는 Identity·Core 에 접근하지 못하고(§10.4), 브라우저가 보낸 `accountId` 를 믿으면 남의 연결을 해제할 수 있다. 기존 Bridge(§10.2 핸드오프)와 같은 패턴으로 푼다.

**흐름(MUST, 브라우저 결합 포함).** 해제 화면은 Core(Identity) 쪽에 있고, `__Host-devai_bind` 쿠키는 `Domain` 이 없어 OAuth Lambda 호스트에만 붙는다(§10.3 M-9). 그래서 Core 는 쿠키를 보지 못하고 Lambda 가 계산한 `bindingHash` 만 받는 로그인 Bridge 와 같은 구조를 쓴다.

1. **결합 시작(Lambda).** 해제 화면이 브라우저를 `GET {OAUTH_HOST}/disconnect/start?clientId=..&disconnectKey=..` 로 보낸다(최상위 이동. GET 이 아니면 405). Lambda 가 해제용 interaction 을 만든다: 난수 `interactionUid`(별도 해제 interaction 이며 인가 interaction 과 uid 를 공유하지 않는다)와 `clientId`·`disconnectKey`(브라우저가 첫 요청 전에 만든 값)를 oauth-state Interaction 레코드(`purpose = disconnect`)에 서버 측으로 저장한다. 이 시작 기록에는 `ttl = expiresAt + O-2`(10초)를 넣는다(MUST, DEC-183, §17.2 의 Interaction 규칙과 같다). 만료 판정은 `expiresAt` 으로 하고 `ttl` 은 정리에만 쓴다. 쿠키 `__Host-devai_bind` 가 이미 있으면 같은 값을 재사용하고(진행 중인 로그인 interaction 을 깨뜨리지 않는다), 없으면 M-9 사양(32바이트 난수, `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`, `Max-Age=600`, `Domain` 없음)대로 발급한다. `bindingHash = lowercase_hex(SHA-256("devai-bind-v1:" || bindSecret || ":" || interactionUid))`(M-9 와 같은 계산식, 입력 uid 만 해제 interaction 의 값)를 계산하고, `303` 으로 응답하되 **서버 설정 상수인 고정 복귀 URL 1개로만** 보내고, 복귀 URL 을 요청에서 받지 않는다(open redirect 금지, MUST). `bindingHash` 와 `interactionUid` 는 복귀 URL 의 fragment(`#interactionUid=..&bindingHash=..`)에만 담고 수명은 600초다. FE 복귀 페이지(이 fragment 를 받는 페이지)는 fragment 를 즉시 삭제(`replaceState`)하고 제3자 스크립트를 쓰지 않는다(MUST). 응답 헤더는 `Referrer-Policy: no-referrer`, `Cache-Control: no-store` 다. `bindSecret` 은 Core 에 넘기지 않는다(MUST NOT). 주의: `disconnectKey` 는 쿼리에 실려 접근 로그에 남을 수 있다. 비밀이 아니며 인증된 `accountId` 와 결합할 때만 의미가 있다(§10.2 (h) 불변식 (i)). 근거: oh-my-ai c6a721e `server/oauth/lambda-entry.mjs:161`(GET 이 아니면 405), `disconnect-flow.mjs:45-48`. 재동의 경로는 §10.2.c(RC-11·RC-12, 10.2.c-2·10.2.c-3)가 우선한다.
2. 브라우저 → Core: 해제 요청(`bindingHash`, `interactionUid`, `clientId`, `disconnectKey`). Core 가 Bearer 토큰 인증과 CSRF 검증을 하고, 인증된 `accountId` 를 확정한다. Dev AI Access 의 `iat` 이 `revokedAfter` 이하이면 거부한다(P.6). Google 로그인 사용자에게는 로그인 완료 시각이 600초 이내인지 더 확인한다(M.7.6). 인가(그 계정의 해제인지)는 Core 가 판정한다. Core 는 `bindingHash` 형식(`^[0-9a-f]{64}$`)만 검사한다. Core 응답은 성공 시 `200 {nonce, expiresAt(epoch seconds)}`, 오류 시 `{error}` 이며 코드는 400·401·403·404·503 이다. **503(Wake)** 은 "진행 중"으로 표시하고 기존 Wake 경로로 READY 를 기다린 뒤 1단계부터 같은 키로 다시 시작한다(재시도로 본다). 2단계만 다시 호출하면 MUST NOT 이다("Core 가 중지된 경우" 절). Wake 뒤 다시 시작하는 것은 FE 내부의 재시도이므로 같은 키를 쓰고 `#retry` 진입과 같은 재시도로 취급한다. 단, 처음 해제를 시작할 때 이미 사용자 버튼 확인을 받은 흐름 안에서만 그렇다. **해제 화면의 로그인 단계에서 Core 가 503 을 주면 Wake 를 거친 뒤 로그인부터 다시 시도하고, 이때 화면 표시는 "진행 중"이다.** **Core 경로 CORS(기본 OFF, 활성화는 별도 Owner Gate).** CORS 는 기본으로 꺼져 있다(MUST). 켜는 것은 이 계약의 승인이 아니라 별도 Owner Gate 다. 근거: [RPL-464 코멘트 11561](https://ranikunlabs.atlassian.net/browse/RPL-464?focusedCommentId=11561), [RPL-447 코멘트 11589](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11589) 2항. 켤 때의 형태([RPL-450 코멘트 11896](https://ranikunlabs.atlassian.net/browse/RPL-450?focusedCommentId=11896), 2026-12-20 정정): CORS 는 Identity Lambda 안의 Spring 설정이 담당한다(Gateway 설정이 아니다). 대상은 `POST`·`OPTIONS` 정확 경로뿐이다: `/api/v1/auth/dev-ai/session/login`(Dev AI 인증 체인, 기존 credentials 정책 그대로. 해제 화면 로그인은 `credentials: 'omit'`), `/api/v1/auth/dev-ai/consent/confirm`(G2, credentials 없음), `/api/v1/auth/dev-ai/disconnect/handoff`(credentials 없음, disconnect_enabled 일 때만 POST·OPTIONS 정확 경로로 연결, platform-infra#114). 허용 Origin 은 `DEV_AI_FE_ORIGIN` 하나와 정확히 일치할 때만, 허용 메서드는 POST 와 preflight OPTIONS, 허용 헤더는 `Authorization`, `Content-Type` 만이다. 이 밖에 M.7.4 의 두 경로(POST, credentials 불허), 부록 O 의 세 경로(조회 GET, 확인과 해제 전용 POST, credentials 허용), 부록 P.2 의 두 경로(POST, credentials 불허)를 더한다. 모두 OPTIONS 를 받고 Origin 은 `DEV_AI_FE_ORIGIN` 정확 일치다. wildcard 는 허용하지 않으며 그 밖의 경로는 MUST NOT 이다. 대체 전 원문: "Gateway 에서 `/api/v1/auth/login` 포함 세 경로". 현재 구현 사실: 해제 체인은 CORS credentials=false, OPTIONS permitAll 이다(platform-services `DevAiDisconnectHttpConfiguration.java:62-83`). Core 호스트는 `api.devai.ranikunlabs.com` 이며 실제 값은 설정으로 넣는다. **CORS 는 인증·인가·CSRF 방어를 대체하지 않는다.** Bearer 인증, Core 인가, CSRF 검증은 CORS 설정과 무관하게 그대로 MUST 유지한다. **Bearer 토큰 출처(MUST).** 해제 화면은 기존 Dev AI 세션 로그인(`POST /api/v1/auth/dev-ai/session/login`, 본문 `{loginId,password}`, 응답 JSON `accessToken`, Dev AI Access JWT)으로 받은 access token 을 쓴다([RPL-450 코멘트 11896](https://ranikunlabs.atlassian.net/browse/RPL-450?focusedCommentId=11896), Owner 승인 2026-12-20). 재동의가 필요한 Google 이용자는 O.5 의 해제 전용 Access 를 쓴다. 해제 요청만 받는 좁은 예외이며 새 로그인이나 세션 체계가 아니다. 대체 전 원문 출처는 `POST /api/v1/auth/login`(Core 로그인)이었다. access token 은 메모리에만 두고 `sessionStorage`·`localStorage` 에 저장하면 MUST NOT 이다. 토큰이 없으면 2단계를 실행하지 않는다(fail-closed). 해제 화면의 로그인 요청은 `credentials: 'omit'` 으로 보내 refresh 쿠키를 브라우저에 저장하지 않는다(MUST). 이메일 사용자의 해제 화면은 `session/refresh` 로 토큰을 얻으면 MUST NOT 이다. `login_method=google` 인 세션만, 해제 시작 직전에 새로 한 Google 웹 로그인의 Dev AI Access 를 쓸 수 있다. 해제 화면으로 돌아와 Access 가 없으면 `session/refresh` 를 한 번 호출해 받을 수 있다. 받은 Access 가 `google` 이 아니거나 M.7.6 의 시간 조건을 벗어나면 쓰지 않는다(MUST NOT). Access 는 메모리에만 둔다. 부수효과(사실): 서버는 로그인마다 refresh 세션을 만들며 그 세션은 D7 수명으로 만료된다. 쿠키를 저장하지 않으므로 해제 화면에서는 사용하지 않는다. **알려진 한계(결정 아님, Owner 확인 필요).** 해제 핸드오프 서버는 계정이 ACTIVE 면 자격이 REVOKED 여도 허용하지만(2차 블록), `session/login` 은 GRANTED 일 때만 토큰을 준다. 따라서 자격이 회수된 ACTIVE 계정은 해제 화면에서 스스로 해제할 수 없다. 해제 기능 활성화 전 Owner 확인 대상이다. 이 한계를 메우는 새 인증 경로는 만들지 않는다. 이 문장은 자격이 회수된 ACTIVE 계정에 대한 것이다. 예외는 자격은 유효하지만 약관 재동의가 필요한 Google 이용자에게만 주는 O.5 의 해제 전용 Access 하나다(Owner 승인 2026-12-23). 회수된 계정에는 주지 않으며 세션이나 refresh 를 만들지 않는다. **Owner 승인 2026-12-15([RPL-464 코멘트 11561](https://ranikunlabs.atlassian.net/browse/RPL-464?focusedCommentId=11561)).** (1) Core 토큰은 메모리에만 둔다. refresh token 은 웹에 저장하면 MUST NOT 이고, 해제 화면에 들어올 때마다 다시 로그인한다. 예외로 Google 사용자의 refresh token 은 기존 Dev AI 웹 세션의 쿠키로만 다룬다. 기존 Core 인증 계약과 토큰 수명은 바꾸지 않는다. (2) Google 사용자는 해제 시작 직전에 기존 Google 웹 로그인을 쓴다(M.7.6). 이메일 사용자의 로그인 진입점은 해제 화면 안에 둔다([RPL-447 코멘트 11562](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11562)). 기존 Dev AI 세션 로그인 API(`session/login`)를 재사용하고(개정 RPL-450, 2026-12-20. 대체 전 원문: "기존 Core 로그인 API 를 재사용"), 새 공용 로그인·세션 체계를 만들면 MUST NOT 이다([RPL-464 코멘트 11561](https://ranikunlabs.atlassian.net/browse/RPL-464?focusedCommentId=11561), [RPL-447 코멘트 11589](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11589)). FE 공통 컴포넌트 재사용은 구현 권장이며 비규범이다(Owner 결정 아님, 근거 미연결(확인 필요)). **FE 보관 규칙(MUST).** `clientId` 는 서버 설정값 `OAUTH_CLIENT_ID` 와 같다. `disconnectKey` 는 `sessionStorage` 에 둔다. 600초는 해제 interaction 과 쿠키의 수명이며 키의 수명이 아니다. 기존 키는 consume 미완료 페이지의 "다시 시도" 링크로 들어온 경우에만 재사용한다. 이 링크는 FE 고정 복귀 URL 에 `#retry` 표식을 붙인 진입이고, 이때 `sessionStorage` 의 키를 쓴다. 그 밖의 진입에서는 항상 새 `disconnectKey` 를 만든다(MUST). 해제를 새로 시작할 때마다 새 키를 만들어 `sessionStorage` 에 덮어쓴다. 저장된 키를 다시 쓰는 경우는 "다시 시도" 링크(`/oauth/disconnect#retry`)로 들어왔을 때 하나뿐이다. `#retry` 는 들어오자마자 fragment 에서 지운다. **사용자 확인(MUST).** 사용자가 버튼을 누르기 전에는 해제를 시작하지 않는다. 새 해제든 재시도든 같다. 페이지에 들어오는 것만으로 1단계를 자동 시작하면 MUST NOT 이다. `#retry` 로 들어왔고 저장된 키가 없으면 새 키를 만들지 않고 해제도 시작하지 않으며 `/connect#disconnect` 안내 화면으로 보낸다. `#retry` 로 들어왔고 저장된 키가 있으면 사용자가 "다시 시도" 버튼을 눌러야 그 키로 1단계를 시작한다. 이유: 위조된 링크로 사용자 의사 없이 해제되는 것을 막기 위해서다. 이유: 해제 → 재연결(새 Family) → 다시 해제할 때 예전 키를 쓰면 예전 `:d` 범위만 처리되고 새 Family 는 남은 채로 "완료"가 표시되어 거짓 완료가 된다. 결과는 consume 페이지가 표시하고 FE 는 결과를 받지 않으므로 "완료 시에만 삭제" 규칙은 두지 않는다. 키는 위 덮어쓰기와 탭 종료(`sessionStorage` 소멸)로만 사라진다. nonce, `bindingHash`, `interactionUid`, access token 은 저장하면 MUST NOT 이다.
   역참조(개정 제안, 미확정): Dev AI 로그인·refresh·로그아웃 경로의 credentials 허용은 §4.9 CORS credentials 항목(작성자 제안, Owner 확인 전 활성화 금지)에서 다룬다. 이 원문 문장은 그대로 유효하다. [DEC-158 로 허용 방향 확정, 활성화는 별도 Gate, 부록 J.1 참조]
3. Core 가 `purpose = disconnect` 인 1회용 Handoff 를 `identity-handoff` 에 기록한다(`PutItem`, `attribute_not_exists(nonceHash)`). nonce 는 128비트 이상 난수이고 **해시만 저장**한다. Core 는 nonce 원문을 브라우저에 돌려준다.
4. 브라우저 → OAuth 호스트 consume 페이지: FE 는 Core 에서 nonce 를 받은 뒤 `{OAUTH_HOST}/disconnect/consume#nonce=..&interactionUid=..` 로 최상위 이동한다. OAuth 호스트가 제공하는 consume 페이지가 fragment 를 읽은 즉시 지우고(`history.replaceState`) 같은 origin 으로 POST 한다(본문: nonce, interactionUid). 쿠키는 같은 origin 요청이라 `SameSite=Lax` 그대로 실린다. 이 방식은 로그인 Bridge 의 D4 콜백 패턴("F. 교차 확인 메모"의 "D4 콜백(제안)", 문서 2055행 근처)을 재사용한다. nonce 를 쿼리나 로그에 남기면 MUST NOT 이다(§10.3 전달·콜백 규칙. 응답 `Referrer-Policy: no-referrer`, `Cache-Control: no-store`). **CORS 와 Origin(MUST).** CORS 는 열지 않는다(`Access-Control-Allow-Origin`·credentials 헤더 없음). consume POST 는 `Origin` 이 OAuth 자기 origin 과 정확히 같을 때만 허용하고 그 외에는 403 이다. 이는 "Origin 이 있으면 전부 거부"하던 규칙을 좁게 바꾸는 보안 변경이며, **2026-12-15 Owner 직접 승인, [RPL-447 코멘트 11589](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11589)·[RPL-447 코멘트 11590](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11590)**(설계 계약 범위만. 코드 병합·IAM·배포·활성화는 제외)로 승인되었다. 승인 조건(MUST, 11589 1항): (1) OAuth 자신의 승인된 HTTPS Origin 과 정확히 일치할 때만 허용한다. (2) `POST /disconnect/consume` 경로에만 적용한다. (3) 허용 Origin 은 서버 설정값 `OAUTH_ORIGIN` 과 대조하며 요청 `Host` 헤더를 신뢰하지 않는다(11590 조건). (4) 다른 Origin, `null` Origin, Origin 누락은 거부한다. (5) 전체 CORS, wildcard, 교차 Origin credentials 허용은 하지 않는다. (6) 기존 브라우저 결합, `bindingHash`, CSRF, `purpose`, nonce, `disconnectKey`, 사용자 인가 검증을 유지한다. consume 의 CSRF 방어는 Origin 정확 일치, 1회용 nonce, bind 쿠키 결합 세 가지로 이루어진다. (7) GET 시작 요청(`/disconnect/start`)은 interaction 과 결합 준비만 하고 실제 연결 해제나 토큰 폐기는 하지 않는다(MUST NOT). 기존 구현 근거: oh-my-ai `feat/RPL-448-oauth-service-assembly` 브랜치 c6a721e `server/oauth/lambda-entry.mjs:150-152` 에서 `isOriginAllowed(headers.origin, [])` 가 허용 목록이 비어 있으면 403 `origin_not_allowed` 를 반환한다(판정 함수는 `server/src/request-guard.mjs` 의 `isOriginAllowed`, MCP 요청 검사와 함께 쓴다). 좁힌 구현은 ff8ed62 로, `POST /disconnect/consume` 에서만 `OAUTH_ORIGIN` 과 정확히 일치하는 경우를 허용한다. 버린 대안: 교차 origin CORS(credentials 허용). 버린 비용은 FE 안의 결과 UX 일관성이다.
5. Lambda 가 Interaction 레코드의 `bindSecret`·쿠키 값 일치를 확인하고 `bindingHash` 를 다시 계산해 consume 조건(`bindingHash = :binding`)에 쓴다. 다른 브라우저(쿠키 없음·불일치)는 조건 실패다. consume 이 성공하면 **consume 응답(`ALL_NEW`)의 `accountId`·`clientId`·`disconnectKey` 만** 써서 해제(§10.2 (h), §10.2.a S4)를 처리한다. 요청 본문의 `accountId`·`clientId` 는 받지 않는다(MUST NOT). 성공하면 해제 interaction 을 폐기하고 쿠키를 삭제한다(로그인 interaction 이 쿠키를 쓰는 중이면 삭제하지 않는다. 구현 PR 이 확정, UNKNOWN). consume 응답 필드는 `{status: "completed"|"incomplete", disconnectId: string|null}` 이다. `completed` 는 Family 논리 폐기를 확인했을 때만 쓴다(아래 6단계 기존 완료 규칙 유지).
   > **[Owner 승인 2026-12-22 RPL-447 · DEC-181 · dev 병합부터 효력(이 시험 예외 한 건만, DEC-179 의 한정 예외)] 허용 목록 확인.** 격리 시험 예외(§10.2.a)의 서버 강제 수단이다. 아래 consume 조건식은 바꾸지 않는다.
   > - consume 성공 뒤 해제를 처리하기 전에, consume 응답(`ALL_NEW`)의 `accountId` 가 허용 목록에 있는지 먼저 확인한다(MUST). 없으면 해제 기록·동의·Grant 를 쓰지 않고 503 을 반환한다.
   > - 이 거부 사유는 서버 로그에 고정 코드로 남긴다(MUST, 작성자 제안, 구현 대기). `accountId` 와 그 해시는 로그에 넣지 않는다(MUST NOT). 격리 증거로 쓰는 시점과 방법은 §10.2.a 격리 증거 두 단계를 따른다.
   > - 설정 이름은 `OAUTH_DISCONNECT_ALLOWED_ACCOUNT_HASHES` 다. 값은 `sha256("devai-disconnect-allow-v1:" + accountId)`(소문자 16진수 64자)의 쉼표 목록이거나 단독 `all`(소문자)이다. 공백은 다듬지 않으며, 값 앞뒤나 쉼표 옆에 공백이 있으면 형식 오류다. 항목 하나라도 틀리면 목록 전체가 형식 오류다. 설정이 없거나 비었거나 형식이 틀리면 모두 거부한다(fail-closed, MUST). 목록에 `all` 을 섞은 경우도 형식 오류로 본다(작성자가 제안한 안전 조건, Owner 원문 아님).
   > - `all` 은 P1–P4 종결과 별도 Owner 승인 뒤에만 쓴다(MUST). ④a·④b 의 기존 조건도 모두 충족해야 한다(§17.7.b A 표). 이 예외로는 쓸 수 없다.
   > - 알려진 한계: 확인이 consume 뒤에 있으므로 목록 밖 사람도 해제 시작과 화면은 열린다. 이때 시작 기록 한 줄이 남고 본인의 60초 일회용 전달(Handoff)이 소모된다. 연결·동의·토큰은 바뀌지 않는다.
   > - 알려진 한계: 목록에서 계정을 빼도 이미 접수된 해제의 폐기 재시도는 끝까지 진행된다.
6. **화면 표시 규칙(MUST, Owner 결정).** 결과 표시는 OAuth 호스트의 consume 페이지가 직접 한다. FE 로 결과를 넘기지 않는다. consume 페이지는 세 상태를 구분한다. **진행 중**: 요청을 보냈고 결과가 아직 없음(Core Wake 대기 포함). **완료**: 응답이 §10.2.a 의 Family **논리적 폐기 완료**(마커 기록 + 해제 범위 Grant 전부 `revoked`)를 확인했을 때만 표시한다. **미완료**: 실패, 타임아웃, 응답 유실, 결과 미확정, 논리적 폐기 미완료는 모두 미완료로 표시하고 같은 `disconnectKey` 로 다시 시도할 수 있게 한다. 마커만 기록된 상태, 요청 전송 성공, HTTP 200 만으로 "완료"를 표시하면 MUST NOT 안 된다(S5, 성공 미반환 규칙과 같다). 미완료일 때 consume 페이지에 "다시 시도" 링크를 두고 FE 고정 복귀 URL 에 `#retry` 표식을 붙여(`/oauth/disconnect#retry`) 보낸다. 재시도는 1단계부터 같은 `disconnectKey` 로 다시 시작한다. 만료되거나 삭제된 Grant 도 TTL 이나 기록된 만료시각만으로 "완료"를 판정하면 MUST NOT 이다. "완료"는 §10.2.a "Family 논리적 폐기 완료"의 조건(마커 기록, 열거 완전성, 강한 일관성 읽기로 폐기 또는 부재 확인, 조회 실패와 부재의 구분, `disconnectKey` 범위 유지, 새 Family 보존)을 모두 충족하고, 부재 Grant 를 참조하는 토큰·코드로 접근하거나 발급받을 수 없음을 확인했을 때만 쓴다(§4.7 검증 3단계, §17.2.c).

**`purpose` 필드와 purpose 별 필드 분리(MUST).**

| `purpose` | 필수 필드 | 권장 저장 필드(SHOULD, 비규범) | 넣지 않는 필드 | 상태 |
|---|---|---|---|---|
| `login_bridge` | 기존 그대로: `accountId`, `bindingHash`, `clientId`, `consentedAt`, `createdAt`, `expiresAt`, `ttl`(§17.2.b) | - | `disconnectKey` | 기존 의미 불변 |
| `disconnect` | `accountId`, `clientId`, `disconnectKey`, `bindingHash`(M-9 와 같은 계산식, 해제 interaction 기준), `createdAt`, `expiresAt`, `ttl` | `interactionUid`(구현 세부. 입력 형식은 아래 MUST) | `consentedAt` (MUST NOT. 해제는 동의를 새로 만들지 않는다) | 이 절 |
| `beta_signup` | 정의하지 않는다 | - | 해당 없음 | **예약값, 이 계약에서 사용하지 않음**(§3.11.7 검토 결과). 어떤 Lambda 도 이 값을 consume 하지 않는다 |

**`interactionUid` 저장과 Lambda 무시(저장은 SHOULD·비규범 구현 세부, RPL-447 이 PR 범위).** Core 는 해제 Handoff 에 `interactionUid` 를 저장하는 것을 권장한다(SHOULD). 계약상 저장 의무의 근거는 없다. [Jira RPL-447 코멘트 11583](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11583)은 입력 형식만 승인했다. 이 문서 수정은 현재 구현의 저장 필드와 DB 를 바꾸지 않는다. Lambda 의 `interactionUid`·`bindingHash` 브라우저 결합 검사는 그대로 유지한다([RPL-447 코멘트 11589](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11589) 3항). 이유(추론, 확정 근거 없음): 해제 요청이 어느 해제 interaction 에서 왔는지 운영 추적·감사에 쓰기 위한 것으로 본다. 확인된 사실은 현재 구현 platform-services #96 이 저장한다는 것뿐이다. Lambda 는 Handoff 의 `interactionUid` 를 판정에 쓰지 않는다. 결합 검증은 `bindingHash`(해제 interaction 기준 M-9 계산식)로 하며, `interactionUid` 는 브라우저 fragment 로 오가는 값이라 단독 검증 근거가 되지 못하기 때문이다. **형식(MUST, 연결 해제 ID 형식 결정 2026-12-15, [RPL-447 코멘트 11583](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11583)).** `interactionUid`·`disconnectKey` 의 입력 계약은 ASCII 0x21~0x7E(인쇄 가능, 공백 없음), 1~128자 이다. 벗어나면 거절한다. 지금의 43자 ID 생성 방식은 그대로 두며, 이 형식은 입력 허용 범위일 뿐 생성 길이를 바꾸지 않는다. nonce·`bindingHash` 계약은 완화하지 않는다. 현재 구현(platform-services #96)의 형식 검증과 같다.

- 모든 새 Handoff 는 `purpose` 를 MUST 기록한다. `purpose` 가 없거나 알 수 없는 값이면 어떤 consume 도 거부한다(fail-closed).
- **consume 조건식은 purpose 별로 따로 둔다(MUST).** 공통 조건식에 OR 로 합치지 않는다. 다른 purpose 의 Handoff 는 조건 실패로 거부된다.
  - `login_bridge`: §17.2.b 의 기존 조건식에 `AND purpose = :loginBridge` 를 더한다. 기존 필드 조건(`bindingHash`·`clientId`·`consentedAt`)은 바꾸지 않는다. `purpose` 값 `:loginBridge`·`:disconnect` 는 **서버 코드의 상수**이고 요청값에서 읽지 않는다(MUST, R1-N02).
  - `disconnect`: `attribute_exists(nonceHash) AND attribute_not_exists(consumedAt) AND expiresAt > :now AND purpose = :disconnect AND bindingHash = :binding AND attribute_exists(accountId) AND attribute_exists(clientId) AND attribute_exists(disconnectKey)`. `ReturnValues = ALL_NEW`. `consentedAt` 조건은 없다. `:binding` 은 위 5단계에서 쿠키와 서버 레코드로 다시 계산한 값이다.
- **전환·롤백 규칙(MUST, R1-m01).**
  - 순서: Core 가 `purpose` 를 쓰는 배포가 Lambda 의 `purpose` 조건 배포보다 먼저여야 한다.
  - `purpose` 가 없는 기존 Handoff 는 consume 이 거부된다. 만료를 기다리거나(수명 60초) 사용자가 다시 시도해 새로 발급받는다. 소급 변환하지 않는다.
  - **구버전 Lambda(purpose 조건이 없는 버전)가 하나라도 섞여 있는 동안에는 `disconnect` Handoff 발급을 금지한다**(Core 쪽 스위치로 막는다). 구버전은 purpose 를 구분하지 못한다.
  - **롤백하면 기능을 끈다.** `purpose` 지원을 되돌리는 롤백은 해제 기능 OFF 와 함께만 한다. 켠 채로 구버전으로 돌아가지 않는다.
  - TTL 은 논리 만료일 뿐 물리 삭제를 보장하지 않는다(DynamoDB TTL 삭제는 지연된다, §10.2.a S7). 보안 판정은 항상 `expiresAt` 조건으로 한다. `ttl` 삭제 여부에 기대지 않는다.
- 한 번만 consume 한다. 재사용은 조건 실패로 거부한다. `expiresAt - createdAt ≤ 60초`, `ttl = createdAt + 60 + O-2`(§17.2.b와 같다. 이 절에서 값을 따로 만들지 않는다).

**결합과 잔여 위험.** 이전 초안의 "bindingHash 없는 해제"는 Owner 가 수용하지 않았으므로 철회한다(2026-12-14). 위 흐름이 결합을 제공한다. 남는 위험은 (1) 같은 브라우저 안의 악성 스크립트·확장(쿠키는 `HttpOnly` 이나 요청 자체는 보낼 수 있다), (2) 해제 interaction 의 `Max-Age=600` 동안 쿠키가 로그인 interaction 과 공유되는 점(같은 `bindSecret`, 다른 `interactionUid` 로 분리)이다. 이 위험의 수용은 별도 Owner 확인이 필요하다. 해제 interaction 이 인가 interaction 과 `purpose` 로 서로 소비되지 않게 하는 것이 구현 검증 항목이다.

**알려진 한계(MINOR-A) — 해결(Draft 구현, 발효 대기).** 원문 기록은 아래와 같다. 해결 내용은 다음 블록이 정한다. **해제 기능 활성화 전 해결 조건은 충족된 것으로 보지 않는다(발효 전).** 오래된 `#retry` 탭에서 응답이 유실되고 그 사이 재연결이 일어난 뒤 재시도하면, 예전 `:d` 범위만 "완료"로 표시되고 새 Family 는 그대로 남는다. 이 계약에서는 고치지 않고 기록만 하며, 해제 기능을 활성화하기 전에 해결해야 한다. 후속안: 완료 응답에 `:d` 이후의 동의가 있는지를 넣어 "이후 새 연결은 남아 있음, 새로 해제하세요"라고 안내한다. [2차로 대체됨: 해결 내용은 아래 2차 블록. 이 원문은 이력으로 남긴다.]

> **[2차 구현 반영(결정 아님, 발효 시 Owner 확인) · 2026-12-17] MINOR-A 해결 (OAuth 2c7fe1ac 구현, Draft).**
> - 5단계 consume 응답: `{status: "completed"|"incomplete", disconnectId, newerConnection?: true}`.
> - `:d` 이후 동의로 생긴 Grant 가 폐기되지 않은 채 남아 있으면 `completed` 를 쓰지 않는다(MUST). 이때 `incomplete` 와 `newerConnection: true` 를 보낸다. 표시 문구는 "해제한 뒤 새로 연결된 항목이 남아 있습니다. 새로 해제해 주세요" 다.
> - 같은 `disconnectKey` 재시도는 이 상태를 바꾸지 않는다. 새 해제(새 키)로만 해소된다.
> - 6단계 "완료" 정의를 보강한다: 범위 안 Grant 가 모두 폐기됐고, `:d` 이후 살아 있는 Grant 가 없을 때만 "완료"다.
> - 해제 핸드오프 허용 조건(2차): ACTIVE 계정이면 자격이 `REVOKED` 이거나 회수 표식이 있어도 해제 핸드오프를 허용한다(200). `SUSPENDED` 등 비 ACTIVE 는 403 이다. 동의 경로는 여전히 ACTIVE + GRANTED 다.
> - `newerConnection` 과 `verifyOnly` 의미(OAuth 구현 2c7fe1ac, `server/oauth/disconnect.mjs`·`disconnect-flow.mjs`로 확인): `verifyOnly` 는 이미 `completed` 인 해제를 다시 consume 할 때 쓰는 확인 전용 모드다. 범위 안 Grant 를 폐기하지 않고 폐기 확인만 한다. 확인이 안 되면 `incomplete` 로 fail-closed 한다. `newerConnection: true` 는 확인 중 `:d` 이후 살아 있는 Grant 가 발견될 때만 보낸다.


> **[개정 RPL-446 · Owner 메시지 2026-12-17 · 발효(DEC-170, 2026-12-18)] MINOR-A 재분류: MAJOR.** 이 항목은 실제 권한 회수 범위 누락이므로 MINOR 가 아니라 **MAJOR** 다. 해제 기능을 **활성화하기 전에 반드시 해결**한다(MUST). 해결 문구는 OAuth Writer 제안을 받아 나중에 반영한다. 지금은 "MAJOR 재분류, 활성화 전 해결"만 기록한다. [2차로 대체됨: 해결 문구는 2차 블록에 있다. 재분류 자체는 유지한다.]

**첫 응답 유실과 재시도(MUST).**

- nonce 는 1회용이므로 첫 응답이 유실돼도 같은 nonce 를 다시 보내지 않는다. **재시도는 항상 해제 시작 경로(위 1단계)를 처음부터 다시 탄다(MUST).** 브라우저는 **첫 요청 전에 만든 같은 `disconnectKey`** 로 새 해제 interaction, 브라우저 결합 쿠키(아래 문장 참조), 새 `bindingHash`, 새 Handoff 를 만든다. 해제 interaction 이 삭제·만료됐거나 쿠키가 사라진 뒤여도 이 경로가 유일한 복구 경로다. 기존 유효한 브라우저 결합 쿠키는 재사용할 수 있으나, 이전 해제 interaction·bindingHash·nonce는 새 시도의 인증 수단으로 재사용하지 않는다. 쿠키가 없으면 새로 발급한다. 이전 시도를 서버에서 무효화하는 범위는 구현 단계에서 정한다.
- Lambda 는 §10.2 (h) 의 키 매핑(`(accountId, clientId, disconnectKey)` → `disconnectId`·`:d`, `attribute_not_exists` 로 최초 1회 확정)을 따라 **기존 `:d` 와 기존 폐기 범위(`consentedAt <= :d`)를 그대로 쓴다**. 새 Handoff 가 새 `:d` 를 만들면 MUST NOT 안 된다. 매핑을 읽을 수 없거나 처음 보는 키인지 사라진 키인지 구분할 수 없으면 거부한다((h)(ii) fail-closed).
- 재동의로 첫 해제 뒤 새로 생긴 Grant(`consentedAt > :d`)는 재시도로 폐기되지 않는다(§10.2.a (3), T8 (사)). 재동의 경로는 §10.2.c(RC-11·RC-12, 10.2.c-2·10.2.c-3)가 우선한다.
- Core 가 같은 `disconnectKey` 로 Handoff 를 여러 번 기록해도 Lambda 의 키 매핑이 정본이므로 해제는 한 번이다. 재시도마다 새 `interactionUid` 와 새 `bindingHash` 가 생기지만, 키 매핑은 `(accountId, clientId, disconnectKey)` 기준이라 같은 해제다(기존 `:d`·`disconnectId` 재사용). 키 매핑을 읽지 못하거나 처음 보는 키인지 사라진 키인지 구분할 수 없으면 새 해제로 만들지 않고 거부하며, 화면은 "미완료"로 남는다((h)(ii)·(iv), 성공 미표시).
- **성공 표시(MUST, Owner 결정).** 재시도 경로에서도 "완료"는 Family 논리적 폐기가 확인된 응답에서만 표시한다. 매핑 확인 실패, 응답 유실, 타임아웃은 모두 "미완료"다. 재동의로 생긴 새 Family(`consentedAt > :d`)는 재시도가 폐기하지 않는다. 재동의 경로는 §10.2.c(RC-11·RC-12, 10.2.c-2·10.2.c-3)가 우선한다.

**Core 가 중지된 경우(조건부 수용, Owner 결정 2026-12-14).** 브라우저는 기존 Wake 경로로 Core 를 깨우고 READY 를 기다린 뒤 같은 `disconnectKey` 로 1단계부터 다시 시작한다. "즉시 해제"를 요구하는 기존 제품 계약은 없다(DEC-091 은 Dev AI 인증을 꺼져도 되는 경로로 두는 방향이고, DEC-140 은 해제 뒤 재동의만 정한다. 두 결정의 본문을 확인했다). 지연 수용 조건은 위 6단계의 표시 규칙이다. Wake 중에는 "진행 중"이고 폐기 완료 전에는 "완료"를 표시하지 않는다. 숨은 비용: Wake 동안 기존 MCP 토큰은 유효하다.

**네트워크·IAM 근거 (실제 파일 확인, platform-infra 2026-12-14 읽기 전용, IAM 은 수정하지 않았다).**

| 결론 | 근거 |
|---|---|
| Core 는 handoff 테이블에 `PutItem` 만 갖는다. `purpose` 기록은 같은 `PutItem` 이다 | `environments/dev/platform/core-dynamodb-iam.tf:26-32`(`IdentityHandoffPutOnly`, Action `["dynamodb:PutItem"]`). 계약 시험 `environments/dev/platform/tests/contract.tftest.hcl:1118`(Core handoff 는 PutItem 한정), `:1235`(정확히 PutItem) |
| OAuth Lambda 는 handoff 에 `UpdateItem` 하나만 갖고, `dynamodb:ReturnValues = ALL_NEW` 조건 하나만 있다. **`dynamodb:Attributes` 조건이 없어** 속성 이름을 제한하지 않는다 | `environments/dev/platform/lambda-dynamodb-iam.tf:72-79`(`IdentityHandoffConsumeOnly`, Condition `dynamodb:ReturnValues = ["ALL_NEW"]`). 시험 `contract.tftest.hcl:1346`(OAuth Allow Action 집합 고정). 참고: 지시서의 141-148행은 `snapshot_revoke` 정책(`dynamodb:Attributes` 제한 있음, 다른 테이블)이라 handoff 근거가 아니다 |
| 키는 `nonceHash`, TTL 속성 `ttl` 활성, PITR 꺼짐 | `environments/dev/platform/dynamodb-platform.tf:44-62`(`hash_key = "nonceHash"`, `ttl { attribute_name = "ttl" enabled = true }`, `point_in_time_recovery { enabled = false }`) |
| 다른 Lambda 는 handoff 에 닿지 않는다 | `contract.tftest.hcl:1405`·`:1410`(Snapshot read·MCP resource 는 identity-handoff 비접근) |

- **결론(확인된 사실 기준).** `purpose`·`disconnectKey` 속성을 추가하고 purpose 별 조건식을 두는 데 **IAM 변경은 필요 없다.** 이유: (1) 같은 테이블·같은 Action(`PutItem`/`UpdateItem`)이고 속성 이름 제한이 없다. (2) 키는 `nonceHash` 하나라 purpose 가 키 구조를 바꾸지 않는다(`dynamodb:LeadingKeys` 로 purpose 를 구분할 수도 없다). (3) 해제 처리와 해제 interaction 레코드(oauth-state)의 쓰기는 OAuth Lambda 가 이미 갖는 권한이다(§17.3, `lambda-dynamodb-iam.tf` `OauthStateRecordAccess`). 브라우저 결합(`bindingHash`)은 login_bridge 가 이미 쓰는 속성이라 새 속성이 아니다.
- **한계(MUST 인지).** IAM 은 `purpose` 를 구분하지 못한다. 서로 다른 purpose 의 분리는 **조건식(애플리케이션)만이 강제한다.** Core 침해 시 임의 `accountId` 의 `disconnect` Handoff 를 쓸 수 있으나 이는 기존 신뢰(Core 가 Identity 권한자, §10.3)와 같은 수준이고 효과는 해제다. 시험 T8 로 purpose 교차 consume 거부를 검증한다.
- **변경이 필요해지는 경우의 최소 변경 1개(필요 시 제안, 적용하지 않음).** `dynamodb:Attributes` 제한을 handoff 의 Lambda `UpdateItem` 에 추가하려는 경우에만 IAM 이 바뀐다. 그때의 최소 변경은 `IdentityHandoffConsumeOnly` 의 Condition 에 `ForAllValues:StringEquals dynamodb:Attributes = [consumedAt, ...]` 를 더하는 것이다. 현재는 필요하지 않고 추천하지 않는다(조건식 속성 참조가 Attributes 검사에 걸려 시험 부담이 커진다. 미확인).
- **UNKNOWN.** ① 시험 파일은 `plan` 수준(`contract.tftest.hcl` 은 정책 JSON 비교)이라 실제 허용·거부는 U-10 실측(NOT_RUN)이 필요하다. ② `dynamodb:ReturnValues = ALL_NEW` 조건 아래서 조건식 실패 시 `ReturnValuesOnConditionCheckFailure` 사용 여부는 기존 T8 확인과 같다. ③ 해제 엔드포인트의 Lambda 라우팅(기존 OAuth Lambda 에 경로 추가인지 별도 함수인지)과 그 IAM·VPC 위치는 구현 PR 이 확인한다.

**T8 시험 추가(§17.7, §17.7.a)** — 아래는 §17.7 T8 행과 §17.7.a T8 행에 확장 항목으로 붙인다.

- (아) purpose 교차 거부: `disconnect` Handoff 를 `login_bridge` 조건식으로 consume 하면 조건 실패, `login_bridge` Handoff 를 해제 엔드포인트가 consume 하면 조건 실패, `purpose` 없음·`beta_signup`·알 수 없는 값은 모든 consume 에서 거부. `disconnect` 레코드에 `consentedAt`·`bindingHash` 가 들어 있어도 `login_bridge` 로 consume 되지 않는다.
- (자) 1회용·TTL: `disconnect` nonce 재소비는 조건 실패, `expiresAt` 이후 consume 거부, 원문 nonce 가 테이블·로그에 없음.
- (차) 해제 응답 유실 재시도: 같은 `disconnectKey` 로 새 Handoff 를 받아 다시 보내면 기존 `disconnectId`·`:d` 가 유지되고 기존 폐기 범위(`consentedAt <= :d`)가 바뀌지 않는다. 키 매핑이 없거나 읽을 수 없으면 거부된다.
- (카) 재동의 보호: 첫 해제 뒤 재동의로 생긴 Grant(`consentedAt > :d`)는 재시도 Handoff 의 해제로 폐기되지 않는다. 재시도가 마커 `disconnectedAt` 을 줄이지 않는다.
- (너) 응답 유실 복구: 해제 interaction 삭제 또는 쿠키 소실 뒤 응답이 유실된 상태에서 같은 `disconnectKey` 로 해제 시작 경로를 처음부터 다시 타면 새 interaction·새 쿠키·새 `bindingHash`·새 Handoff 로 진행되고 기존 `:d`·`disconnectId`·폐기 범위가 유지된다. 이전 nonce·이전 interaction 으로는 consume 되지 않는다. 키 매핑을 읽지 못하면 새 `:d` 를 만들지 않고 거부하며 화면은 "미완료"다. 재동의로 생긴 새 Family 는 폐기되지 않는다.
- (파) 브라우저 결합: 쿠키가 없거나 다른 브라우저, `interactionUid` 불일치, 쿠키 값과 레코드 값 불일치는 consume 이 조건 실패하고 부작용이 0 이다(마커·Grant·`RevokeRetry`·키 매핑 없음). 다른 purpose 의 interaction 으로는 소비되지 않는다.
- (하) 화면 상태: 논리적 폐기 완료 전·실패·타임아웃·응답 유실에서 "완료"가 표시되지 않고(미완료), Wake 대기는 "진행 중"이다.
- (거) 교차 purpose 소비 부작용 0(R1-N02): 교차 purpose consume 시도는 거부될 뿐 Handoff 의 `consumedAt`·다른 속성도 바뀌지 않는다. `purpose` 조건식 값은 서버 상수이고 요청으로 바꿀 수 없다. 이 둘은 이 계약을 구현하는 연결 PR 의 검증 항목이다.
- (타) 요청 본문 값 무시: 요청이 다른 `accountId`·`clientId` 를 실어도 consume 응답의 값으로만 처리한다.

#### 10.2.c 재동의 이후 인가 재시작 (RPL-447, Owner 방향 2026-12-16)

> **[개정 RPL-446 · Owner 메시지 2026-12-17 · 발효(DEC-170, 2026-12-18)] RC-2(c) 쿠키 없는 완료 화면 재진입과 재연결 안내.**
> - 쿠키 없이 완료된 연결 화면(uid)에 재진입하면 **오류 화면을 유지한다**. 이 상황은 RC-2 의 **(c)** 로 분류한다(redirect 없이 AS 자체 오류 화면).
> - 근거: 브라우저-interaction 결합(쿠키)을 검증할 수 없으므로 (b)의 `access_denied` redirect 를 쓰지 않는다. 완료 화면에서 재동의 완료로 되돌리지 않는다.
> - 첫 연결 오류 뒤 Identity 화면은 "Claude 로 돌아가 다시 연결하라"는 안내를 제공한다(MUST). 이 안내 문구의 최종 표현은 UX 검수 대상이다.

> **상태.** 계약 초안이다. dev 병합은 Foundation 계약 반영일 뿐이며, main 정책 발효가 아니다(dev 병합 ≠ main 정책 발효). 구현·테스트·배포·활성화는 이 절 범위 밖이며, 구현 Delta(D1~D8)와 코드 기준 행번호는 구현 PR 몫이다. 기존 §10.2.a 의 `consentRef`·`consentedAt` 불변식과 W 값(`W_write` 1200 / `W_max` 1300 / 마커 하한 1380), W 후보값, P1~P4, `disconnectKey`, 기존 제품 인증 계약은 바꾸지 않는다.

Owner 결정(원문, 2026-12-16). 출처: [RPL-447 코멘트 11608](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11608).
- "OAuth 재동의 이후 새로운 /authorize 요청은 클라이언트가 시작한다."
- "Identity는 기존 승인된 인증 경계에 따라 사용자 인증과 동의 갱신을 담당한다."

결론: 재동의를 판정받은 인가 트랜잭션은 종료되고, 다시 열리지 않는다. 연결은 MCP 클라이언트가 새 state와 PKCE로 새 `/authorize`를 보낼 때만 다시 시작된다. Identity는 사용자 인증과 동의 갱신만 맡는다.

##### 용어와 상태

| 상태 | 뜻 | 기록 위치 |
|---|---|---|
| `TXN_TERMINATED_RECONSENT` | 기존 인가 트랜잭션(uid)이 재동의 필요로 종료됨 | oauth-state `Interaction#<uid>` 종료 |
| `CONSENT_RENEWED` (재동의 완료) | Identity에서 사용자 인증과 동의 갱신이 끝나고, 재조회로 `Consent#` 기록이 새 `consentedAt`·`consentRef`로 갱신된 것이 확인됨(확인 전에는 표시하지 않음, 10.2.c-3) | `Consent#<acc>#<cli>` (§10.2 (f)) |
| `AUTHORIZED` (새 인증 성공) | 클라이언트의 새 `/authorize`(새 uid)가 동의 판정을 통과해 새 Grant가 만들어지고, code가 PKCE 검증으로 교환됨 | `Grant#`, 토큰 |

- MUST: `CONSENT_RENEWED`는 `AUTHORIZED`가 아니다. 재동의 완료만으로는 Grant·code·token을 만들지 않는다.
- MUST: 재동의 완료 화면은 "연결 완료"라고 표시하지 않는다(아래 "수동 재연결 UX 안내 문구" 참조).

##### 규칙 (MUST)

| ID | 규칙 |
|---|---|
| RC-1 트랜잭션 종료 | 재동의가 필요하다고 판정되면 그 uid는 종료된다. 같은 uid로 Grant·code를 만들지 않는다. 재동의가 끝난 뒤 같은 uid로 돌아와도 종료 응답만 돌려준다. |
| RC-2 종료 응답 (3상황) | (a) 최초 재동의 판정: 고정 Identity 재동의 URL로 303 1회(RC-8a). 같은 응답에 클라이언트 오류를 함께 보내지 않는다. (b) 이전 uid 재접근(재동의 전·후 무관): 검증된 `redirect_uri`로 `access_denied`+원래 `state`. (c) `redirect_uri`·`state`를 복구·검증할 수 없음(기록 없음·만료 포함): redirect 없이 AS 자체 오류 화면. "재동의가 끝나면 기존 uid로 복귀한다"는 계약은 두지 않는다. Identity 완료 화면은 안내 문구로 끝난다. 오류 코드 근거: 검증된 `redirect_uri`로 `error=access_denied`(RFC 6749 §4.1.2.1)와 원래 `state`를 보낸다. `error_description`에는 고정 문구만 쓰고 내부 사유·식별자를 넣지 않는다. 검토한 대안: `consent_required`는 OIDC 전용이고 `prompt=none`일 때 쓰는 오류라 범용 OAuth MCP 클라이언트가 처리한다는 보장이 없다. `interaction_required`도 같은 이유로 쓰지 않는다. `invalid_request`는 오류의 원인이 클라이언트에 있는 것으로 오해하게 만든다. → **access_denied로 확정**. |
| RC-3 클라이언트 재시작 | 새 `/authorize`는 클라이언트가 보낸다. 새 `state`, 새 PKCE(`code_challenge`, S256), `resource`를 함께 보낸다. AS는 새 uid를 만들고, 그 시점의 유효한 동의로 판정한다. |
| RC-4 PKCE 경계 | Identity는 PKCE verifier·challenge·state를 만들거나 저장하거나 전달하지 않는다. Identity는 `/authorize` URL도 만들지 않는다. |
| RC-5 재사용 금지 | 폐기된 code·access·refresh·Grant는 재동의로 되살아나지 않는다. 재동의는 `revoked`·`consumed`·`disconnectedAt`를 지우지 않는다(§10.2 (c)(f)). 옛 uid의 code는 발급되지 않는다. |
| RC-6 검증 유지 | 새 `/authorize`에도 `client_id` 등록 확인, `redirect_uri` 정확 일치, 허용 scope·resource 검증을 그대로 적용한다. 옛 요청의 scope를 이어받지 않는다. |
| RC-7 미검증 redirect_uri | `client_id`나 `redirect_uri`를 검증할 수 없으면 오류를 redirect로 보내지 않는다. AS 자체 오류 화면(400)으로 끝낸다(RFC 6749 §4.1.2.1). 재동의 진입 URL은 설정된 고정 https URL만 쓴다. 요청 값으로 Location을 만들지 않는다. |
| RC-8a 인가 트랜잭션별 반복 방지 | 한 인가 트랜잭션(RC-10 식별자)에서 재동의 303은 최대 1회. 동시 요청이어도 1회. 이후는 RC-2(b)/(c). |
| RC-8b 연결 해제 작업별 반복 방지 | 같은 disconnect ID 재진입으로 303이 연쇄 생성되지 않는다(진행 중이면 상태 화면, 끝났으면 완료 화면). 단 응답 유실 또는 쿠키 만료로 해제 interaction이 사라진 경우, 같은 `disconnectKey`로 해제 시작 경로를 처음부터 다시 타는 정상 복구 303은 허용한다(§10.2.b 첫 응답 유실과 재시도). 같은 interaction에서 303은 최대 1회다. 복구 303은 기존 `:d`·폐기 범위를 바꾸지 않는다. 기존 해제 멱등성 계약(§10.2.b)은 바꾸지 않는다. RC-8a와 식별자·수명을 섞지 않는다. |
| RC-9 fail-closed | 재동의 URL 미설정·형식 오류, 저장소 오류, 시계 미동기화에서는 Grant 없이 종료한다(access_denied 또는 503). URL 형식 오류는 조용히 무시하지 않는다. 설정 오류로 기동을 실패시킨다. |
| RC-10 불변 인가 트랜잭션 | (1) 서버가 생성한 불변 인가 트랜잭션 식별자를 둔다. (2) 최초 `/authorize`부터 종료까지 같은 트랜잭션을 유지한다. (3) 로그인↔동의 interaction 전환 사이에서도 원래 트랜잭션 결합을 보존한다. (4) 새 요청의 시작 기록은 이전 요청 기록을 대체·덮어쓰지 않는다. (5) 기록 없음·만료면 Grant 없이 fail-closed. (6) §10.2.a `consentRef`·`consentedAt` 결합 불변식 유지. (7) 종료 상태는 다른 요청·재동의로 복구할 수 없다. (8) state·PKCE·요청 파라미터 해시는 보조 식별만 하며, 이것만으로 트랜잭션 동일성을 판단하지 않는다. (9) 저장 방식은 구현 위임, 기존 oauth-state·interaction 구조 사용, 신규 테이블 금지. (10) 정상 Grant·code 발급 확정과 재동의 종료 확정은 상호 배타적이다. 세부는 10.2.c-2. (11) 인가 트랜잭션(AuthTx)은 계정이 확정되는 최초 인가 판정에서 `consentRef`·`consentedAt`·`consentVersion`을 함께 고정한다. 고정은 ClientEpoch와 consentVersion을 같은 조건부 쓰기에서 원자적으로 확인한다. 고정 조건은 10.2.c-4다. 시간 비교(`consentedAt < startedAt`)는 적격성 근거로 쓰지 않는다. 고정 뒤에는 불변이며, 버전이 바뀌면 발급하지 않는다(fail-closed). (12) 트랜잭션에는 논리적 만료(`expiresAt`)가 있고, 발급 확정 조건부 쓰기에 이를 포함한다. Grant 발급은 고정된 `consentVersion`이 현재 버전과 같은 활성 동의 레코드 + 논리적 미만료 트랜잭션에서만 한다(10.2.c-4·10.2.c-5). |
| RC-11 Consent 갱신 경로 | 재동의 완료 경로는 `Consent#` 기록만 갱신한다. 기존 handoff 결합(nonce·`bindingHash`·`interactionUid`)과 기존 인가 요청(uid·Interaction·Grant·code)은 되살리지 않는다. 재동의 완료 뒤 새 Interaction도 열지 않는다. |
| RC-12 Handoff 권한 경계 | 재동의 Handoff는 기존 인증·브라우저·클라이언트 결합과 1회용 소비 조건을 그대로 유지한다. 그러나 종료된 인가 트랜잭션을 다시 여는 권한으로 쓰지 않는다. OAuth Lambda는 이 Handoff로 S6 확인과 S2 Consent 갱신만 하고 이전 트랜잭션의 Grant·code 발급 경로로 돌아가지 않는다. 고정 Identity URL을 쓴다는 사실만으로 accountId·clientId 결합이나 브라우저 결합이 확보된다고 보지 않는다. 적용 범위: 결합·1회용 소비 규칙의 정본은 §10.3 핸드오프 규칙과 §10.2 (f)(h)(i)다. 재동의 종료·발급 제한의 정본은 이 절(10.2.c)이다. 두 규칙이 충돌하면 재동의 경로에서는 10.2.c가 우선한다. |

##### 10.2.c-1 재동의 판정과 종료의 원자적 순서 (MUST)

1. 재동의 필요 판정.
2. 해당 인가 트랜잭션의 발급 불가(종료) 상태를 **조건부 쓰기 1회로 먼저 확정**한다. 확정 실패(경합)면 303 없이 RC-2(b)/(c).
3. 확정에 성공한 요청 1건만 Identity 재동의 URL로 303(RC-8a).
4. 중복 요청·이전 uid 접근에는 Grant·code 발급 금지.
5. 재동의 완료 뒤에도 종료 상태를 유지한다(RC-10 (7)).

- 불변식: 같은 트랜잭션에 동시 요청 2건이 와도 303 ≤ 1. Grant = 0은 **종료 확정이 이긴 트랜잭션에 한해** 적용한다. 그 트랜잭션에서 종료 확정 뒤 Grant가 생기면 계약 위반이다. 정상 발급이 먼저 확정된 트랜잭션은 이 규칙의 대상이 아니다(10.2.c-2).
- 핵심은 303 횟수 계수가 아니라 트랜잭션을 다시 열 수 없는 상태로 확정하는 것이다.

##### 10.2.c-2 발급과 종료의 배타성 (MUST)

- 같은 불변 인가 트랜잭션 식별자에서 **정상 발급 확정**(Grant·code 생성)과 **재동의 종료 확정**은 상호 배타적이다. 둘 중 하나만 확정될 수 있다.
- 종료가 먼저 확정되면 그 뒤의 발급은 실패한다.
- 정상 발급이 먼저 확정되면 그 트랜잭션을 재동의 종료로 바꾸지 않는다.
- 판정 결과를 읽은 뒤 따로 쓰는 방식(read-then-write)은 허용하지 않는다. 확인과 확정은 하나의 조건부 쓰기로 원자적이어야 한다. 신규 테이블이나 특정 구현 방식은 강제하지 않는다.
- 종료가 확정된 뒤에는 이전에 읽어 둔 상태나 동의 결합값만으로 Grant·code·token을 발급하지 않는다.
- Grant·code 발급은 고정된 `consentVersion`이 현재 버전과 같은 활성 동의 레코드 + 논리적 미만료 트랜잭션에서만 한다. 이 조건은 발급 확정 조건부 쓰기에 함께 넣는다(RC-10 (11)(12), 10.2.c-4·10.2.c-5).
- 버전이 바뀌었거나 고정값이 충돌하면 트랜잭션을 종료하고 Grant를 발급하지 않는다.
- `issuedAt`은 예약(reservation)이다. 예약 뒤 Grant 저장이 실패하면 트랜잭션은 `CLOSED_ISSUE_FAILED`(발급 예약됨, Grant 없음) 상태로 남고 롤백하지 않는다(fail-closed). 롤백하면 이중 Grant가 생길 수 있기 때문이다. `CLOSED_ISSUE_FAILED`는 재동의 종료 상태 `TXN_TERMINATED_RECONSENT`와 다른 용어·다른 원인이다. 두 상태 모두 OPEN 으로 되돌아가지 않는다.
- 조건부 종료 쓰기가 실패했다고 해서 모두 "이미 종료됨"으로 해석하지 않는다. 조건 실패의 원인을 재조회로 구분하고, 구분할 수 없으면 실제 실패(fail-closed)로 본다.
- DB 쓰기와 HTTP 응답 전달은 원자적이라고 가정하지 않는다. 보장 범위는 "303 생성 최대 1회"이며, "브라우저에 정확히 1회 전달"은 보장하지 않는다.

| 경우 | 303 | 발급(Grant·code·token) | 종료 상태 |
|---|---|---|---|
| (1) 정상 발급이 먼저 확정됨 | 재동의 판정이 없으므로 생성하지 않음 | 정상 경로로 허용 | 종료 아님. 재동의 판정으로 바꾸지 않음 |
| (2) 종료가 먼저 확정됨 | 확정에 성공한 요청 1건만 생성 가능(RC-8a) | 금지. 이후 발급 시도는 실패 | 종료 유지 |
| (3) 저장 결과가 미확정임(타임아웃·응답 유실) | 금지(확정 전까지 새 303 없음) | 금지. 성공으로 표시하지 않음 | 미확정으로 두고 재조회로 판정 |
| (4) Lambda가 중단됨 | 이미 확정된 종료에 따른 303은 생성된 것만 인정 | 금지 | 종료 유지(되돌리지 않음). 재요청은 RC-2(b)/(c) |
| (5) 303 응답이 유실됨(브라우저 미도달) | 같은 트랜잭션에 추가 303 생성 금지 | 금지 | 종료 유지. 사용자는 클라이언트 재시작으로 진행 |

- 경우 (3)에서 303을 보내거나 발급 성공을 응답하면 계약 위반이다.

##### 책임 분리

| 대상 | MCP 클라이언트 | OAuth AS (OAuth Lambda) | Identity (Core) |
|---|---|---|---|
| state·PKCE | 생성·보관·검증 | challenge 저장, code 교환 시 verifier 검증 | 관여 안 함 (RC-4) |
| 기존 uid 종료 | 오류 수신 | access_denied 종료 (RC-1·2) | — |
| 사용자 인증·동의 갱신 | — | 재동의 Handoff로 `Consent#`만 갱신(RC-11·12). 인가 요청·Grant·code는 만들지 않음 | 기존 승인 경계(§10.2 핸드오프)로 수행 |
| 새 인가 시작 | 새 `/authorize` (RC-3) | 새 uid·판정·Grant | — |
| 토큰 | code 교환 | 새 Grant·토큰 발급, 옛 것 부활 금지 | — |

##### 클라이언트 재연결 동작 (공식 문서 확인)

| 클라이언트 | access_denied 뒤 자동 재연결 | 근거 |
|---|---|---|
| MCP 사양 | 규정 없음. 클라이언트가 PKCE·state를 만들어 인가를 시작한다는 것만 정한다 | https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization |
| Claude (custom connector) | **UNKNOWN**. 문서에 실패·거부 뒤 동작이 없다. 사용자가 "Connect"를 눌러 인증을 시작한다고만 적혀 있다 | https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp |
| ChatGPT (connectors/apps) | **UNKNOWN**. 재연결 절차는 별도 문서("Connecting and managing app accounts in ChatGPT")로 넘기고, 실패 시에는 "provider authorization" 확인을 안내한다 | https://help.openai.com/en/articles/11487775-connectors-in-chatgpt |

→ 자동 재연결은 가정하지 않는다. 사용자가 수동으로 다시 연결해야 한다는 전제로 설계한다.

##### 수동 재연결 UX 안내 문구 (Identity 재동의 완료 화면)

- 제목: "동의를 갱신했습니다"
- 본문: "아직 연결은 끝나지 않았습니다. 사용하던 AI 앱(ChatGPT, Claude 등)으로 돌아가 이 서비스의 연결을 다시 시작해 주세요. 앱에 '연결' 또는 'Connect' 버튼이 보이면 눌러 주세요."
- 금지: "연결 완료", 자동 이동 카운트다운, 클라이언트 `redirect_uri`로 직접 이동하는 버튼.

##### 10.2.c-3 재동의 완료 표시 조건 (F110-M02)

- 완료 화면(재동의 완료)은 Consent 갱신이 실제로 적용됐음을 확인한 뒤에만 보여 준다. 확인은 `Consent#`를 ConsistentRead로 재조회해 `consentedAt = :new`·`consentRef = :ref`가 저장되고 `disconnectedAt`이 없거나 `< :new`인지 보는 것이다. 이것이 §10.2 (i) 멱등 재조회 판정과 같다.
- 재조회로 확인되지 않으면(타임아웃·읽기 실패 포함) 완료 화면 대신 "처리 중·다시 시도" 안내를 보여 준다. 완료로 표시하지 않는다.
- 갱신 뒤 §10.2.a S6 거부 조건(해제 후 논리적 폐기 미완료)에 걸리면 완료 화면이 아니라 "처리 중" 안내를 보여 준다.
- `CONSENT_RENEWED` 표시는 이 확인을 거친 뒤에만 한다.

##### 10.2.c-4 동의 버전과 고정 조건 (F110-R6-m01)

- 최초 고정(계정 확정 판정)의 적격성은 **클라이언트 에폭과 `consentVersion`을 같은 조건부 쓰기 안에서 원자적으로 확인해** 얻는다. 인가 요청이 시작된 뒤 동의나 에폭이 바뀌면, 그 변경 이전에 시작된 요청은 새 값을 고정할 수 없다. 역할은 나뉜다. `consentVersion`(무작위 고유 값)은 고정 이후의 동일성을 보장하고, 클라이언트 에폭은 클라이언트 단위 변경을 감지한다. 에폭의 이름과 키 형태는 ClientEpoch(구현 PR #472와 정합)로 적는다.
- **[정정 2026-12-23, RPL-557]** A20 이 세대 전환 불변식을 대신한 뒤에는 최초 고정도 사용자별 변경 표식의 시각을 비교한다. 따라서 시간 조건 없이 안전하다고 보지 않으며, 그 비교에 O-2(10초) 여유를 둔다. 아래 문장은 에폭과 동의 세대를 한 원자 쓰기로 바꾸는 원래 구조에만 해당한다.
- 최초 고정에는 시계 오차 δ 조건을 쓰지 않는다. 이것이 이번에 빼는 유일한 δ 조건이다. 근거: 2026-12-16 Owner 질문 상자 결정, RPL-447 코멘트 11621·11622, 에폭·동의 버전 방식 채택. 이 δ 제거는 아래 세대 전환 불변식과 함께일 때만 유효하다. 토큰 만료, 해제 마커, Handoff 의 시계 오차 조건(P2·δ)은 그대로 둔다.
- **세대 전환 불변식 (MUST, F110-R7M01).** 동의 세대 전환(새 `consentVersion` 생성과 ClientEpoch 증가)은 **하나의 원자적 쓰기**로 적용한다. 같은 안전성을 주는 다른 구조도 허용한다. 구체적 쓰기 방식(단일 항목 조건부 Update 또는 다항목 트랜잭션)은 구현 PR #472 가 정한다. 신규 테이블, 분산 락, 추가 상태 머신을 기본 해법으로 두지 않는다. 어느 방식이든 에폭 증가와 동의 세대 갱신은 함께 커밋되거나 함께 커밋되지 않는다(둘 중 하나만 적용된 상태는 없다).
  - 모든 인가 시작(AuthTx 고정, 발급 예약, 실제 발급)은 정확히 한 동의 세대에 속한다. 세대 전환 전이거나 전환 후여야 하며, 두 세대에 걸칠 수 없다.
  - 에폭만 바뀌고 `Consent#` 전환이 끝나지 않은 중간 상태는 인가 결합의 근거가 아니다. 그 상태에서 읽은 값으로 고정·예약·발급하지 않는다.
  - 최초 고정의 δ 제거는 이 불변식과 함께일 때만 유효하다. 이 불변식이 구현되고 10.2.c 경쟁 상황 시험(구현 PR 몫)으로 확인되기 전에는 δ 제거를 반영하지 않는다.
  - 이 불변식은 §10.2 쓰기 조건(UpdateItem·TransactWrite 조건식), S6, 해제 마커 TTL 보존, 멱등성, P1–P4 활성화 차단을 바꾸지 않는다. 근거: RPL-447 코멘트 11621·11622, R8 외부 검수 MINOR(검수 HEAD d78fc16).
- 재동의 직후 정상 재연결은 허용된다(최초 로그인의 consume 뒤 재시작 절차는 §10.2 G1 세대 신뢰 기준 (c)을 따른다). 재동의 뒤 사용자가 새 `/authorize`로 다시 연결하면, 새 트랜잭션은 재동의 세대 전환이 끝난 뒤 시작된 것이므로 그 전환 이후의 동의 세대(`consentVersion`과 ClientEpoch)를 고정하고 정상 발급된다. 다른 흐름이 동의를 바꾼 직후 10초 안에 시작한 연결은 거부되므로 다시 시도해야 한다(A20 개정 블록). 그 밖에는 동의 화면이 반복되지 않는다.
- 지연 고정은 계정을 모르는 `/authorize` 에만 허용한다. 기존 AS 세션으로 계정을 이미 확인할 수 있는 요청은 `/authorize` 에서 읽은 원래 동의값을 그대로 결합한다(§10.2.a (1)). 이 경로에도 같은 에폭·버전 조건을 적용한다.
- 동의 레코드(`Consent#`)에 `consentVersion`을 둔다. 값은 128비트 이상의 무작위 고유 값이며, **동의 세대가 실제로 바뀔 때만** 새로 생성한다. 동의 세대를 바꾸는 쓰기는 동의의 유효 상태를 바꾸는 쓰기뿐이다. 재동의(§10.2 (f))와 연결 해제 마커(§10.2 (h))가 여기에 해당한다. Grant 백링크 등 동의 상태를 바꾸지 않는 `Consent#` 쓰기는 `consentVersion`을 바꾸지 않는다. 비교는 동등 비교만 쓴다. 값을 재사용하지 않으므로 `Consent#`가 TTL로 삭제된 뒤 재생성되어도 과거 버전과 겹치지 않는다. 단조 카운터는 쓰지 않는다(삭제 뒤 값이 되돌아갈 수 있기 때문이다).
- 적격성: 트랜잭션이 고정한 `consentVersion`이 발급 시점의 현재 버전과 같고, 그 레코드가 활성 상태다. 활성 = §10.2.a 동의 유효성(재사용 상한 8시간 이내, `disconnectedAt` 없음 또는 `< consentedAt`)을 모두 만족한다.
- 고정 조건식(계정 확정 판정, 조건부 쓰기 1회): AuthTx에 고정값이 없고, 트랜잭션이 열려 있고, 발급되지 않았고, 만료되지 않았다. 읽은 `consentVersion`, 클라이언트 에폭(ClientEpoch), 활성 조건을 같은 조건식으로 함께 확인한다. 고정된 뒤에는 `consentRef`·`consentedAt`·`consentVersion`이 모두 불변이다.
- 발급 조건식은 저장소 조건식 안에서 강제한다. TransactWriteItems에 `Consent#` ConditionCheck(`consentVersion = :pinned` 그리고 활성 조건)과 AuthTx 상태 조건(고정됨, 열림, 미발급, `expiresAt > :now`)을 같은 트랜잭션에 넣는다. 호출자의 사전 검사에 의존하지 않는다.
- 결합 안전조건은 §10.2.a와 동등 이상이다. 11608은 재시작 책임(클라이언트가 새 `/authorize`를 시작한다)에 대한 결정이며, 결합 안전조건을 완화해도 된다는 승인이 아니다.
- 결합값 대응(§17.2.c): AuthTx 에 고정된 `consentRef`·`consentedAt`·`consentVersion` 은 Interaction·Session·AuthorizationCode 가 가진 `consentRef`·`consentedAt`(§17.2.c)과 같은 값으로 전달되고, Grant 발급의 S3 ConditionCheck 가 셋 모두를 비교한다. `consentVersion` 을 §17.2.c 속성 표에 행으로 추가하는 일은 구현 PR 의 정합화 항목이며, 이 계약에서는 §17.2.c 를 고치지 않는다(보고 대상).
- S6 불변식 유지: 이전 인가 요청은 새 동의 세대를 쓸 수 없다. 근거 한 줄: 재동의는 `consentVersion`과 `consentedAt`을 바꾸고, 옛 AuthTx 는 고정 시점에 그 변경 이전 값만 볼 수 있으며, 고정과 발급이 현재 버전·에폭과 같은 값을 원자적으로 요구하므로 옛 요청은 새 세대를 고정하거나 쓸 수 없다. 버전은 동등 비교만 쓰고 값을 재사용하지 않는다. A20 을 적용하면 에폭 대신 사용자별 변경 표식의 시각 비교(O-2 여유 포함)가 옛 요청을 막는다.
- §10.2.a S3 의 원자적 발급 MUST 문장은 바꾸지 않는다. 이 절의 조건은 S3 에 더해지는 추가 조건이다. S3 구현 연결은 #472 의 후속 조건으로 남긴다.
- **§10.2.a보다 약해지는 지점(보고 대상, 이 계약에서 고치지 않음).**
  - 만료·활성 판정 시각: DynamoDB 조건식은 서버 시각을 읽지 못하므로 `expiresAt` 판정은 쓰기 지연 `W` 만큼 늦을 수 있다. §10.2.a 의 `W_max` 활성화 차단 전제(P1)를 그대로 상속하며, 이 설계가 그 전제를 없애지 않는다.
  - 8시간 재사용 상한은 시간 비교다. §10.2.a 와 같은 시계 전제(P2)를 쓴다. 버전 설계는 시간 비교를 줄이지만 0으로 만들지 않는다.

> **[개정 RPL-446 · 구현 사실 반영(3차, 발효 전) · 원문 대체는 Owner 확인 대기 · 2026-12-17] 사용자별 변경 표식 (§10.2.c-4 세대 전환 불변식 개정안).**
> - 사용자 A 의 재동의·회수(해제)·동의 기록은 같은 클라이언트의 사용자 B 의 AuthTx·Grant·동의를 바꾸지 않는다(MUST).
> - 동의 세대 전환(재동의·동의 기록·해제)은 사용자·클라이언트 단위 `Consent#` 행만 바꾼다. `ClientEpoch` 는 이 쓰기에서 **읽기 조건으로만** 본다. `ClientEpoch` 증가는 클라이언트 전체 무효화 사건에만 쓴다.
> - 사용자 범위 변경이 진행 중 인가(AuthTx)를 막는지는 `Consent#` 행의 변경 표식(`changedAt`, 밀리초)과 `changedBy`(흐름 식별자)로 판정한다.
> - 판정: AuthTx 시작 시각 `startedAtMs`(밀리초)보다 10초(O-2) 이른 때부터 다른 흐름이 같은 사용자 행을 바꿨으면 **거부한다(fail-closed)**. 조건은 `changedAt >= startedAtMs − 10000` 이다(경계값 포함, 2026-12-23 RPL-557 강화. 이전 조건은 `changedAt >= startedAtMs`). 그래서 다른 흐름이 동의를 바꾼 직후 10초 안에 시작한 연결은 거부되고, 사용자가 새 `/authorize` 로 다시 시도해야 한다. 자신의 쓰기(`changedBy` = 자기 AuthTx)는 판정에서 뺀다.
> - 변경 표식 시각은 쓰기 전송 직전에 확정한다(설계 메모 기준 커밋 a4e8e88a). 시계는 주입 지점(nowMs)으로 읽고 밀리초 정밀도가 필수다.
> - 전역 `ClientEpoch` 와 사용자별 표식의 책임 비교:
>
> | 구분 | 전역 `ClientEpoch` | 사용자별 변경 표식 |
> |---|---|---|
> | 무엇을 바꾸나 | 클라이언트 전체 무효화 사건만 | 한 사용자의 재동의·기록·해제 |
> | 진행 중 AuthTx 에서 | 시작 때 스냅샷, 고정·발급 조건으로만 읽음 | `startedAtMs` 의 10초 전부터 있었던 다른 흐름의 변경이면 거부 |
> | 다른 사용자에 대한 영향 | 전체 AuthTx 거부(RPL-447 B-PQ 결함의 원인) | 없음 |
>
> - 숨은 비용: 판정이 시계에 의존한다. 10초 여유는 동의를 바꾼 직후의 정상 연결을 막을 수 있다(안전 쪽 선택).
> - 원문과의 차이: §10.2.c-4 원문의 "동의 세대 전환과 ClientEpoch 증가를 한 원자 쓰기"라는 문장과 다르다. 원문을 이 블록으로 대체할지는 Owner 확인 대기다(미결).
> - 시험 근거: 같은 클라이언트의 A 재동의와 B 2단계 동시 실행 시험(R7(e))과 가짜 DynamoDB 위 동시성 시험(5차 4107ec01)은 순차 실행 안에서 경쟁을 흉내 낸다. 여러 Lambda 인스턴스의 실제 경쟁은 NOT_RUN이다.
> - **[안전성 근거 · 2026-12-18 · Main 분석 반영 · 발효(DEC-170, 2026-12-18)] 사용자별 변경 표식의 시계·동시성 판정.** 아래 코드 위치는 Main 분석 기준(oh-my-ai 7db9d3bf)이며, 이 문서 작업에서 재확인하지 않았다.
>   - 변경 표식 `changedAt`·`changedBy` 는 쓰기 인스턴스의 벽시계(ms)로 찍는다. 시작 시각의 10초 전부터는 "시작 뒤 변경"으로 보고 거부한다(2026-12-23 RPL-557 강화). 표식 시각은 전송 직전에 읽는다.
>   - 동시 변경은 조건부 쓰기·TransactWrite 로 직렬화된다(handoff-step2.mjs:223, consent-store.mjs:554-568). 로그인 2단계는 경합에서 지면 재시도 없이 거부되며, 사용자는 `/authorize` 를 다시 시작한다(가용성 한계).
>   - 자기 쓰기 예외(`changedBy`·`parentCid`)는 다른 흐름이 한 번이라도 쓰면 사라진다. 연결 해제는 빈 `changedBy` 를 쓴다.
>   - 인스턴스 사이 시계 차이는 감지하지 않으며 AWS 관리형 시간 동기화를 전제로 한다. 시계 차이와 쓰기 전송 지연의 합이 10초(O-2) 이내면 위 여유가 흡수한다. 합이 10초를 넘으면 이 판정이 그 차이만큼 어긋날 수 있다(남은 위험). 발급은 고정된 동의 버전 일치·해제 표식 부재·8시간 창(V0.1 은 새 `/authorize` 마다 명시 동의)·Family 폐기 확인을 다시 통과해야 한다.
>   - `ClientEpoch` 는 사용자 범위 변경에서 올리지 않으며, 이 판정의 방어 수단이 아니다.


##### 10.2.c-5 발급권 예약과 실제 발급 (F110-R6-m02)

- 예약(claim): 발급권을 `issuedAt`으로 한 번 기록하는 조건부 쓰기다. 조건은 AuthTx에 `issuedAt`이 없을 것, 고정 조건(10.2.c-4)을 만족할 것, 만료 전일 것이다. 만료 판정 시각은 이 쓰기 직전에 읽는다.
- 실제 발급: Grant·code 생성은 예약 뒤의 별도 조건부 쓰기다(§10.2.a S3 의 TransactWriteItems 에 포함). 그 직전에 만료 판정 시각을 다시 읽고, 실제 발급 경계의 조건식이 다음 셋을 모두 보장한다. (a) AuthTx 논리적 만료 미도래(`expiresAt > :now`). (b) 고정된 `consentVersion` 이 현재 Consent 버전과 같음. (c) 활성 동의 창(§10.2.a 동의 유효성: 재사용 상한 8시간 이내, `disconnectedAt` 없음 또는 `< consentedAt`). 호출자의 사전 검사에 의존하지 않는다.
- **예약 성공은 발급 성공이 아니다.** 예약(`issuedAt`)은 발급권을 기록할 뿐이며, Grant 가 실제로 저장되어야 발급이 성공한다. 발급 성공(Grant·code 생성 확정)은 실제 발급 조건부 쓰기가 성공한 뒤에만 기록하고 응답한다. 예약만으로 code 를 전달하거나 성공 화면을 보여 주지 않는다.
- 예약 뒤 실제 발급이 실패하면 `CLOSED_ISSUE_FAILED`(발급 예약됨, Grant 없음)로 닫힌 채 둔다(fail-closed). 이 상태는 재동의 판정 때문에 닫히는 `TXN_TERMINATED_RECONSENT` 와 원인과 용어가 다르다. 두 상태 모두 OPEN 으로 되돌아가지 않는다. 다시 예약하지 않고, 롤백하지 않는다(RC-10 (11)의 `issuedAt` 예약 규칙과 같다).

##### 구분

- 공식 문서 3개(위 표 근거 URL)를 확인했다.
- UNKNOWN: 두 클라이언트(Claude, ChatGPT)의 자동 재연결 여부.
- 이 PR은 계약 문서만 바꾼다. 테스트·E2E·구현은 실행하지 않았다(NOT_RUN, 구현 PR 몫).
- 기존 §10.2 본문(핸드오프 단계 등)은 고치지 않았다. 재동의 경로의 정본 규칙은 이 절(RC-11·RC-12, 10.2.c-2·10.2.c-3)이다.

##### 10.2.c-6 계정 전환 시 이전 브라우저 세션 분리 (3차 구현 사실, 발효 전)

> 이 절은 구현 사실을 계약 문장으로 옮긴 발효 전 개정이다(결정 아님). 발효 승인은 `devai-v01-activation-bundle.md` 의 A21 로 따로 받는다. A21 승인 대상에는 실패 응답의 403 정정(원안 503)이 포함된다. 정정 근거는 독립 검수 지적과 구현 정합이며, 발효 시 Owner 가 확정한다. 응답은 403 `login_denied` 다(oh-my-ai 7db9d3bf `server/oauth/identity-bridge.mjs:210`·`:275` 확인).

- 배경: 같은 브라우저에 계정 X 의 세션이 남은 채 계정 Y 로 로그인하면, oidc-provider 가 계정 불일치를 보고 `end_session` 확인 POST 를 자동으로 보낸다. 이 POST 는 Origin 이 있어 출처 검사에서 403 이 된다. 통과시키면 X 의 Grant 가 폐기되므로(기존 계약의 end_session 규칙) 허용하지 않는다.
- 로그인 완료 콜백은 세션 완료 직전에 (a) Interaction 의 이전 세션 연결(`payload.session`)을 제거하고 (b) 브라우저의 `_session`·`_session.sig` 쿠키를 만료시킨 뒤 상호작용을 완료한다. 다음 resume 은 세션이 없는 것으로 보고 Y 분기로 간다.
- 이 단계는 Grant·Consent·AuthTx 를 바꾸지 않는다. 콜백은 계정 X 로 코드나 토큰을 발급하지 않는다(MUST NOT).
- 분리 쓰기가 저장소 장애(StorageUnavailable)로 실패하면 **403 `login_denied`**(내부 판정 restartDenied)로 닫는다(fail-closed). 그 밖의 예외는 잡지 않고 상위로 넘겨, 세션을 완료하지 않는다. [정정 2026-12-18: 원문은 503 이었다. 재시도해도 같은 결과이므로 503 재시도 유도는 부적절하다.]
- [5차 구현 사실 차이 · 2026-12-17 · 발효(DEC-170, 2026-12-18)] 구현(oh-my-ai PR #517, HEAD 7db9d3bf26636c2e7a45dd70775d6ab566d7c8f7)은 분리 실패를 **403 재연결 안내**로 응답한다. 위 503 문장과 다르다. 정정 완료(2026-12-18): 계약을 구현에 맞춰 403 restartDenied(fail-closed)로 정했다. 브라우저(`Accept: text/html`)는 재연결 안내 HTML, 그 밖은 JSON 을 준다. 독립 검수 2라운드 통과 기준(구현 7db9d3bf). 이유: 재시도해도 같은 결과라 503 재시도 유도가 부적절하다.
- 실패 응답: `Accept` 에 `text/html` 이 있으면 정적 재연결 안내 HTML을 준다. 사용자 입력은 넣지 않고 no-store·no-referrer·nosniff 헤더를 붙인다. 상태 코드는 JSON 응답과 같다. 그 밖의 요청에는 기존 JSON 을 그대로 준다.
- 금지(MUST NOT): Origin 검사 허용 목록 확대, CSRF 검사 우회, end_session 확인 경로 통과, 이전 계정 토큰 발급.
- 미확인: 실제 provider 연결 뒤 resume 왕복(Y 로그인 뒤 재진입 → 코드 발급)은 실측 NOT_RUN이다. 안내 문구는 UX 검수 대상이다.

> **[§10.2.c 끝 · 개정안 · 발효 전 · DEC-168 구현 방식 · Main 결정 2026-12-17 · Owner 발효 승인 대기] 재개 트랜잭션.**
> - 로그인 핸드오프 2단계가 성공하면, 같은 쓰기 안에서 (1) 옛 인가 트랜잭션을 닫고 (2) 같은 로그인 상호작용·재인증된 계정·클라이언트·resource·scope 에 묶인 새 인가 트랜잭션을 연다. 두 기록은 하나의 조건부 트랜잭션으로만 쓰며, 한쪽만 반영되는 상태는 없다.
> - 재개된 동의 단계는 새 트랜잭션으로만 진행한다. 닫힌 옛 트랜잭션, 이미 소비된 로그인 1회 표식, 다른 계정의 세션으로는 code 를 발급하지 않는다.
> - 새 트랜잭션은 1회용이며 수명은 기존 인가 트랜잭션 규칙을 따른다. 사용자별 변경 표식 판정(§10.2.c-4 개정 블록)과 클라이언트 에폭 비간섭은 그대로다.
> - 새 트랜잭션 키는 cid 에서 결정적으로 파생한다(`cont-<sha256(cid)>`). [정정 2026-12-18: 원문은 "cid 와 상호작용 uid"였다. 로그인 시작 uid 와 재개 동의 uid 가 달라 uid 는 키에 넣지 않는다(구현 사실, 실측 근거). 구현 PR oh-my-ai #517, HEAD 7db9d3bf…]
> - **[정정 · 5차 · 구현 사실] 구현: cid 만으로 파생한다(근거: 로그인 시작 uid 와 재개 동의 uid 불일치 실측).** 연속 AuthTx 키는 `cont-<sha256(cid)>` 이며 uid 는 키에 넣지 않는다. 연속 AuthTx 는 `attribute_not_exists` 조건부 UpdateItem 으로 만들며(새 Put 권한 없음), `ttl = expiresAt` 이다. 구현 PR oh-my-ai #517(draft, base #501), HEAD 7db9d3bf26636c2e7a45dd70775d6ab566d7c8f7, 독립 검수 2라운드 MERGE_READY(gate, 지적 0), CI 7/7 success. 위 원문 문장은 삭제하지 않고 이 정정으로 구현 사실을 덧붙인다.

### 10.3 핸드오프 규칙

> 재동의 Handoff의 종료 트랜잭션 처리와 발급 제한은 §10.2.c(RC-12)가 정한다. 이 절의 결합·1회용 소비 규칙은 재동의 Handoff에도 그대로 적용된다.

| 항목 | 규칙 |
|---|---|
| 수명 | MUST 60초 이하 |
| 1회용 | MUST 조건부 consume 으로 1회만 성공. 재사용은 거부. 소비된 레코드는 MUST 최대 수명 + 시계 오차 허용값(O-2) 이상 보존한다 |
| 결합 | MUST 인가를 시작한 브라우저의 쿠키와 대기 중인 인가 요청, 둘 다에 묶는다(다른 요청에 nonce 를 재사용하거나, 공격자가 자기 로그인 nonce 를 피해자 요청에 끼워 넣는 것을 막는다). 결합값 계산은 M-9 결정(아래 블록)으로 정했다 |
| 저장 | nonce 는 MUST 해시로만 저장한다(원문 저장·로그 금지). Core 의 핸드오프 PutItem 은 MUST `attribute_not_exists` 조건을 건다 |
| 콜백 페이지 | MUST `Referrer-Policy: no-referrer` 와 `Cache-Control: no-store` 로 응답하고 제3자 스크립트를 싣지 않는다. nonce 는 쿼리로 들어오므로 성공하면 nonce 없는 URL 로 303 이동한다(DEC-142 개정 D4) |
| 권한 | Core 역할은 핸드오프 테이블에 쓰기(PutItem)만 한다. OAuth Lambda 는 consume(조건부 UpdateItem)만 한다. 서로 상대의 다른 테이블 권한을 갖지 않는다 |
| 전달 | 로그인 콜백(§10.2 3단계)은 쿼리 `nonce` 로 전달한다(DEC-142 개정 D4, 노출 점검과 성공 때 303 이동 MUST). 해제 consume(§10.2.b)은 기존 fragment 전달을 유지한다. 어느 경우에도 원문을 로그에 남기지 않는다 |

- Core 는 MUST DynamoDB 에 쓸 수 있어야 한다(§3.5 의 `account_status` 쓰기와 같은 전제). **네트워크 실측(2026-12-09)**: DEV Core ECS 는 public 서브넷(`subnet-0455e4d54a462cfc9`, `subnet-058cee92f2e969489`)에서 `assignPublicIp=ENABLED` 로 실행되고, 라우트 테이블 `rtb-0b47cf2fdcf451a58` 에 `0.0.0.0/0 → IGW` 가 있다. 따라서 DynamoDB 로 나가는 경로는 존재한다. 그러나 **경로 존재 ≠ 연결 성공**이다. MUST U-10 Gate(실제 연결 성공 + 권한 거부 테스트 통과, §12)를 통과하기 전에는 실제 인증 활성화에 착수하지 않는다. 기능 OFF 상태의 코드 구현·병합 준비는 허용한다(DEC-129). NAT 는 추가하지 않는다. DynamoDB Gateway VPC 엔드포인트와 엔드포인트 정책은 필수 경로가 아니라 보안·네트워크 개선안이다(RPL-450). Core 태스크 역할에는 현재 DynamoDB 정책이 없으므로 최소 IAM(필요한 테이블·Action 만)을 새로 정의해야 한다(§12 U-10).
- 이 방식에서 Core 가 임의 계정의 핸드오프를 쓸 수 있다는 점은 Core 가 Identity 권한자라는 기존 신뢰와 같은 수준이다. Core 침해는 어차피 제품 로그인 위조를 뜻한다. 단 Core 는 OAuth 토큰·grant 테이블에 쓰기 권한이 없으므로 MCP 토큰·grant 를 직접 만들거나 되살리지 못한다(§4.7 권한).

> **결정(M-9, 2026-12-10 Owner, Lane C 방식).** 핸드오프 결합값(위 '결합' 행)은 다음으로 정한다.
> - 결합 대상: oidc-provider interaction uid + 쿠키 `__Host-devai_bind`(32바이트 난수 base64url, `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`, `Max-Age=600`, `Domain` 없음). 같은 값을 oauth-state Interaction 레코드에 서버 측으로 저장한다.
> - 계산식: `bindingHash = lowercase_hex(SHA-256("devai-bind-v1:" || bindSecret || ":" || interactionUid))`. 여기서 `bindSecret` 은 쿠키 값으로 읽는다(이 해석은 Lane C 와 확인 필요).
> - `redirect_uri`·PKCE 는 넣지 않는다. Interaction 레코드에 이미 묶여 있기 때문이다. `client_id` 는 이전에 넣지 않았으나, DEC-131 에 따라 핸드오프 레코드에 `clientId` 로 기록하고 소비 조건에서 Interaction 의 값과 대조한다. 이 문구는 DEC-131 이 확장했다(결합값·bindingHash 는 DEC-125 대로 불변).
> - OAuth Lambda 가 `/authorize` 에서 계산하고 `bindingHash` 만 Core 에 넘긴다. `bindSecret` 은 Core 에 넘기지 않는다.
> - 소비 시 Lambda 는 쿠키와 서버 레코드로 다시 계산해 소비 조건(§17.2.b `bindingHash = :binding`)에 쓰고, 쿠키 값이 레코드 값과 같은지도 확인한다.
> - 수명: interaction 과 쿠키 600초, 핸드오프 60초(interaction 수명 안에서만 소비). 소비에 성공하면 쿠키를 삭제한다.
> - Core 는 형식(`^[0-9a-f]{64}$`)만 검사하고 변경은 없다.
> - **결정(M-8, 2026-12-10 Owner).** 동의 기록은 OAuth Lambda 가 담당한다. 동의는 핸드오프로 전달하고 OAuth Lambda 가 oauth-state 에 기록한다. Core 는 oauth-state 권한이 없다(§17.3). 동의 기록의 필드 형태는 구현 PR 에서 Lane C 와 확정한다(미결 세부).


> 제안 블록(Lane C, 미검증)은 §17.7.b F절로 옮겼다. 정본이 아니며 DEC 가 아니다.

### 10.4 Lambda 가 가지면 안 되는 것

- OAuth Lambda 는 MUST NOT 제품 JWT 비밀값(HMAC)과 Gateway 비밀값을 보유한다(RPL-449). Lambda 침해가 제품 토큰 위조로 번지지 않게 하기 위함이다.
- OAuth Lambda 는 Identity·Core·Aurora·Redis 에 네트워크로 접근하지 않는다.

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §10.4.** 위 두 줄을 다음으로 재정의한다: OAuth·MCP Lambda 는 MUST NOT `<env>-platform-identity` 테이블(계정 상세·자격증명·refresh family·signup)에 대한 IAM 권한, 제품 JWT HMAC 비밀값, Gateway 비밀값을 가진다. Aurora·Redis 접근 금지는 유지한다. `account_status` 읽기(OAuth `GetItem`·ConditionCheck, MCP `GetItem`)와 핸드오프 테이블 권한은 기존 §17.3 그대로다. 제품 HMAC 키는 발급자인 Identity Lambda 만 가지며, 함수 분리로 Lambda 침해가 제품 토큰 위조로 번지지 않게 한다. 유지되는 안전 계약: Consent·ClientEpoch·AuthTx 쓰기는 OAuth Lambda 단일 주체(설계 §6.3), MCP 토큰·grant 쓰기는 OAuth Lambda 만(§10.5 (c')).

### 10.5 거절한 대안

| 안 | 거절 이유 |
|---|---|
| (a) Bridge 전용 서명 키 추가 | 키 구성(§6.1)을 깨고 키 하나와 키 관리가 늘어난다. 서명이 필요한 정보가 없다(핸드오프는 서버 저장 레코드로 충분하다) |
| (b) Snapshot 키를 Bridge 에도 공유 | Snapshot 키 침해가 임의 계정으로의 MCP 로그인 위조로 번진다. `typ`·`aud` 로만 구분되는 키 공유는 침해 범위를 키 단위로 나누지 못한다 |
| (c') MCP 토큰·grant 쓰기 권한 공유 | 금지. Core 가 토큰·grant 테이블에 쓸 수 있으면 Core 침해 시 MCP 토큰·grant 를 위조할 수 있다. 이 쓰기는 OAuth Lambda 만 갖는다(§4.7) |

O-1 은 Owner 결정(2026-12-09)으로 DynamoDB 1회용 Identity Bridge 유지가 **확정 방향**이다. 결정 기록(`decision-log.md`) 반영은 이 PR 범위 밖이다.

추적 메모: Jira RPL-449 제목("브라우저 경유 단명 서명 확인서 방식")은 이 계약과 불일치한다. 후속 Jira 정정 필요.

**근거:** DEC-108. RPL-449. 지적 BLOCKER(VPC 밖 Lambda → Identity 경로 없음), R1 검수 F2.

---

## 11. Lambda 보호 (RPL-450 에 위임)

이 절은 요약이다. 상세 설계·수치는 RPL-450 이 정한다.

- 각 Lambda 의 Function URL 직접 호출은 MUST 차단한다. 승인된 진입 경로(Dev AI 인증: 기존 `api.devai` API Gateway HTTP API 사용자 지정 도메인. 현재 구성은 DNS 전용·프록시 끔을 전제로 하고, 프록시 도입은 §11 RPL-450 진입 경로 전제의 재검증을 따른다)를 거치지 않은 요청이 함수에 도달하면 MUST NOT 안 된다. Dev AI 인증 Identity Lambda 는 Function URL 을 생성하지 않는다(MUST NOT). 차단 방식은 RPL-450 이 정한다. 이 요구가 없으면 Dev AI 인증 경로에서는 API Gateway throttle·정확 경로 제한이 우회되고, 다른 Lambda 경로에서는 Cloudflare 의 WAF·rate limit 이 우회된다.
- 각 Lambda 에 MUST 예약 동시 실행 상한을 둔다. 수치는 RPL-450 이 정한다(**결정 필요(Owner) O-10**). 상한이 없으면 한 함수의 폭주가 계정 전체 동시 실행을 소진하고, Snapshot 서명 요청이 KMS 비용·한도를 소모한다(MCP 경로는 KMS 를 쓰지 않는다, §4.7).
- 각 Lambda 는 MUST 함수별 IAM 역할을 갖고 최소 권한이다. 특히 §2.1 의 세 권한(`kms:Sign`, Snapshot 데이터 읽기, `ses:SendEmail`)을 한 함수에 모으지 않는다. MCP 측 쓰기는 OAuth Lambda 의 토큰·grant 테이블 쓰기(§4.7)로만 한정한다. Snapshot 읽기 Lambda 는 `kms:Sign` 을 갖지 않고, OAuth Lambda 는 Snapshot 데이터 읽기 권한이 없다.
- Snapshot 폐기 Lambda(§9.6)도 같은 보호를 받는다. 특히 Function URL 직접 호출 차단, 예약 동시 실행 상한, 요청 속도 제한이 필수다(토큰 없는 요청이 서명 검증 비용을 소모하지 못하게 한다). 권한은 §9.6.1 로 고정한다.
- 모든 Lambda 는 VPC 밖이며 Redis·Aurora 를 쓰지 않는다.

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §11.** 위 줄은 "모든 Lambda 는 VPC 밖이며 Aurora 를 쓰지 않는다. Redis 는 Identity Lambda 만 §2.1 개정의 두 용도로 쓴다"로 바꾼다. Identity Lambda 도 Function URL 직접 호출 차단·예약 동시 실행 상한(O-10)·함수별 최소 권한을 MUST 따른다. OAuth·MCP Lambda 는 `identity` 테이블·제품 HMAC 에 접근하지 않는다(§10.4 개정).

> **[개정 RPL-450 · 2026-12-19 · 발효 전] §11 IP 단위 요청 제한 계약 (Dev AI 인증 API).** 위 "RPL-450 에 위임" 항목의 세부 계약이다.
> - 위 RPL-446 줄의 "Redis 두 용도"는 §2.1 개정 RPL-450 에 따라 (b) 하나로 읽는다(발효 전).
> - **클라이언트 IP 출처.** 제한 키의 IP 는 API Gateway `requestContext` 의 `sourceIp` 만 신뢰한다(HTTP API payload 1.0 MUST, 2.0 금지). `X-Forwarded-For` 등 클라이언트가 보낼 수 있는 헤더는 무시한다(위조 가능). `requestContext.identity` 가 없으면(payload 2.0·Function URL) aws-serverless-java-container 3.0.6 이 `127.0.0.1` 을 돌려주므로 역시 단일 버킷이 된다. `sourceIp` 를 해석할 수 없으면 단일 `unknown` 버킷으로 계수한다(fail-closed). 두 경우 모두 우회가 아니라 전체 요청의 429 위험이므로, lambda 프로필은 이 설정 오류를 503 으로 거부한다(SHOULD).
> - **진입 경로 전제(MUST).** Dev AI 인증의 진입 호스트는 기존 `api.devai` API Gateway HTTP API 사용자 지정 도메인이다(호스트 유지로 Cookie·CORS 계약 유지). Dev AI 인증 경로는 이 API Gateway HTTP API → Identity Lambda(AWS_PROXY, payload 1.0, 정확 경로만 등록, `{proxy+}` 금지) 직결이며 Gateway(SCG)·ECS 를 거치지 않는다. Cloudflare Tunnel 은 이 API Gateway 뒤의 기존 HTTP_PROXY origin 이며 앞단이 아니므로, `api.devai` 레코드를 DNS 전용으로 두어도 Tunnel origin 경로와 공존한다. 프록시 상태의 환경별 확인 결과는 머리의 표를 따르며, DNS 전용 확인이 IP 제한 활성화의 선행 조건이다. 기존 ECS 경로는 Dev AI 공개 경로를 Gateway가 401로 막으므로(AuthPublicRequestMatcher 공개 목록에 없음) Rollback 대상 경로가 아니다. Rollback 은 Dev AI 인증 기능 플래그 끄기로 정의한다. 앞단 프록시(Cloudflare 프록시 등)를 API Gateway 앞에 도입하면 신뢰 경계와 클라이언트 IP 판별을 다시 검증한 뒤 적용한다(MUST, Owner 2026-12-23, RPL-557). 다시 검증하지 않으면 `sourceIp` 는 프록시 주소가 되어 모든 사용자가 한 버킷을 공유한다. 이때는 정상 사용자가 대량 429 를 받거나 제한이 무력화된다. 진입 경로 구성이 확인되기 전에는 이 제한을 운영에 켜지 않는다(확인 전까지 UNKNOWN).
> - **응답 계약.** 제한 초과는 `429`, 헤더 `Retry-After`(초, 창 끝까지 남은 시간, 최소 1), 본문 `{"error":"RATE_LIMITED"}`. 계정 존재 여부·한도 값·남은 횟수는 응답하지 않는다. 카운터 저장소 장애는 `503` 으로 fail-closed 한다(요청을 통과시키지 않는다).
> - **429 구분.** 이 429 는 IP 단위다. 가입 응답 형식(2차) 항목의 "429 는 쓰지 않는다"는 계정·이메일 단위 제한에 대한 규칙이며, 이 IP 제한과 별개다. 서로 충돌하지 않는다.
> - **버킷과 기본 한도.** 설정으로 바꿀 수 있는 기본값이며 계약 고정값이 아니다. 모두 고정 창이다.
>   - login 20/60s
>   - signup 30/600s(초기 운영값, 운영 중 설정으로 바꿀 수 있다. Owner 2026-12-23, RPL-557)
>   - verify-request 30/600s(위와 같다)
>   - verify-confirm 20/60s
>   - google-start 20/60s
>   - `consent` 공통 30/60s (consent-token·consent-confirm 두 경로 합산)
>   - connect-code-request, connect-code-confirm 각각 30/60s (부록 M.7 의 연결 확인 코드 요청과 확인. `consent` 와 같은 설정값을 쓰고 횟수는 경로마다 따로 센다)
>   - refresh 60/60s
>   - 제외: logout, Google callback(state 검증으로 보호한다).
>   - **버킷 판정 기준(MUST).** 버킷 판정은 원시 요청 문자열이 아니라 해당 핸들러에 실제로 도달하는 요청 기준이다. 디코딩·정규화 뒤의 경로를 핸들러 매핑과 같은 매처로 판정한다. 인코딩·대소문자·후행 슬래시·경로 매개변수 변형으로 계수 없이 통과하면 안 된다(MUST NOT). 판정할 수 없는 변형은 거부한다.
> - **끄기 플래그.** `platform.identity.dev-ai-auth.ip-rate-limit.enabled`(기본 true). 운영 설정에서 이 값을 끄는 변경은 운영 설정 변경이므로 Owner 확인 대상이다.
> - **§3.10.a 속도 제한 원칙과의 관계.** §3.10.a 는 "새 제한 장치를 설계하지 않고 기존 기능을 우선한다"고 정한다. API Gateway 스테이지 throttle 은 기존 기능이지만 IP 단위 계수를 제공하지 않아 이 항목을 막지 못한다. 따라서 이 IP 제한은 원칙의 예외가 아니라, 기존 기능으로 막을 수 없는 항목에 한한 보완이다.
> - **한계(명시).** (1) 고정 창이라 창 경계 전후로 최대 2배 버스트가 가능하다. (2) 다수 IP 분산 공격은 막지 못한다. 보완은 API Gateway 스테이지 기본 throttle(10rps, burst 20)·경로별 route throttle·Identity Lambda 예약 동시 실행(값은 Owner 결정 O-10)과 예산 알람이다. 앞의 throttle 값은 계획 값이며 적용 여부는 UNKNOWN 이다(platform-infra 반영 전). 예산 알람은 별도 작업이며 아직 구현되지 않았다.

- 토큰·code·state 원문은 MUST NOT 로그에 남긴다.

**근거:** DEC-108, RPL-450. 지적 MINOR(Function URL 직접 호출 차단 없음).

---

## 12. 확인 필요 (UNKNOWN)

| # | 항목 | 왜 문제인가 | 확인 방법 |
|---|---|---|---|
| U-1 | DEV 에서 `/api/v1/auth/**` 를 실제로 처리하는 곳(Core 인지 carelog-be 인지) | carelog-be 와 platform-core 양쪽에 인증 코드가 있다. 어느 쪽이 실제 로그인·refresh·로그아웃을 처리하는지에 따라 §3.7, §9 의 구현 대상이 달라진다 | DEV 라우팅(Gateway·Cloudflare) 확인 (Dev AI 인증 경로: 계약상 처리 주체는 Identity Lambda로 확정. DEV 실제 라우팅은 인프라 반영 후 확인, UNKNOWN. 제품 경로는 미해결 유지) |
| U-2 | 현재 제품 access / refresh 토큰 수명 값 | §3.7 의 제품 access 지연이 이 값이다 | 설정·코드 확인 |
| U-3 | `/rag` 하류의 토큰 종류 검사 | Gateway 가 토큰 종류를 검사하지 않아 refresh JWT 가 Core 경로를 통과할 수 있다(추론, 테스트 없음). `/rag` 하류가 이를 막는지 확인하지 못했다 | 코드·테스트 확인 |
| U-4 | Core 경로의 Redis 장애 동작, Redis 영속성(재시작 시 blacklist 유지 여부) | Finance 경로만 503 fail-closed 로 확인됐다(`JwtGlobalFilter.kt:96-112`). 그 외 경로는 오류 처리가 없고 테스트를 찾지 못했다(§9.8) | 코드·테스트·Redis 설정 확인 |
| U-5 | Snapshot 토큰 `typ` claim 을 발급 라이브러리가 낼 수 있는가(MCP access 는 Opaque 로 개정돼 대상 아님) | §5.3 | 스테이징 |
| U-6 | 토큰 발급(Snapshot 서명 포함) 실패 시 refresh 소비 순서(§4.3 7단계) | 소비 후 발급 실패는 클라이언트를 갇히게 한다 | 스테이징 |
| U-7 | 토큰 엔드포인트 end-to-end, 토큰 발급 전 흐름(Snapshot 서명 포함), CIMD 실제 fetch, Claude·Codex 토큰 응답 제한, Node 최소 버전 | spike 에서 NOT_RUN. [제안 · 발효 전 · RPL-605] 공식 앱 두 개는 고정 등록이라 로그인 중 CIMD fetch 가 없다. 실제 앱의 연결 확인은 NOT_RUN | 스테이징 |
| U-8 | 기존 Aurora `INACTIVE` 의 의미와 대응 값 | §3.3 (O-6) | 코드·데이터 확인 |
| U-9 | `typ` 를 payload claim 대신 JWT 헤더로 옮기는 안(RFC 8725 명시적 타이핑. MCP access 는 Opaque 라 RFC 9068 `at+jwt` 안은 해당 없음, Snapshot 한정) | 라이브러리가 payload `typ` 를 지원하지 못할 때 대안. 채택하면 §5.3 개정 | 스테이징에서 `oidc-provider` 확인 |
| U-10 | ECS(Core) → DynamoDB 실제 연결과 최소 IAM | 경로는 존재한다(public 서브넷, `assignPublicIp=ENABLED`, `0.0.0.0/0 → IGW`, 실측 2026-12-09, §10.3). 그러나 경로 존재 ≠ 연결 성공이다(보안 그룹 egress, 자격 증명, 태스크 역할). Core 태스크 역할에 현재 정책이 없다 | **Gate(MUST, 통과 전 실제 인증 활성화 미착수. 기능 OFF 상태의 코드 구현·병합 준비는 허용, DEC-129)**: (1) 허용한 테이블·Action 으로 실제 DynamoDB 연결 성공, (2) 권한 거부 테스트 통과 — 허용하지 않은 테이블·Action(예: 다른 테이블 쓰기, 폐기 마커 테이블 외 접근, Core 가 토큰·grant 테이블에 쓰는 경우)은 거부. 핸드오프 테이블 물리 분리 또는 LeadingKeys 제한(§4.7 권한)이 실제로 적용됐는지 같은 테스트에서 확인한다. 최소 IAM: 테이블·Action 단위(세션 폐기 마커 테이블의 `PENDING` 희소 GSI 에 대한 Core `Query` 권한 포함, §8.5). NAT 추가 없음. Gateway Endpoint 는 개선안(RPL-450) |
| U-11 | 제품 로그인 세션 모델에 로그인별 안정 `sid` 가 있는가 | **코드 사실: 없다(UNKNOWN 아님).** platform-core 는 계정당 refresh 행 1개이고 로그인 시 같은 행의 토큰만 교체한다(`AuthServiceImpl`, `TokenSessionJpaAdapter` `replaceForAccount` `:33-42`). 세션 삭제는 `deleteByAccountId`(`:60`)로 계정 전체다. 따라서 `sid` 도입은 **제품 세션 모델 변경이며 P4 착수 전제이고 별도 Owner 승인이 필요**하다. 행 ID 를 `sid` 로 재사용하면 MUST NOT 안 된다(재로그인 후에도 같은 값이라 마커가 이후 모든 로그인의 Snapshot 을 7일 + O-2 막는 함정) | 방향은 Owner 가 동의했다(§5.3). 최소 설계(단일 세션 모델 유지)로 구현 PR 이 제안하고 P4 착수 전 별도 Owner 승인을 받는다(§13.4 G-3) |
| U-12 | Opaque access 토큰을 `oidc-provider` 가 원문 대신 해시 키로 저장·조회할 수 있는가 | §4.7 은 어댑터 키를 SHA-256(원문)으로 MUST 정한다. 라이브러리가 원문을 키로 넘기면 어댑터에서 해시로 바꿀 수 있는지 확인이 필요하다. 불가하면 MCP 토큰 발급 경로 구현 방식을 Owner 와 재검토한다. jti 원문 제거 검사를 포함한다(§4.7) | 스테이징(NOT_RUN) |
| U-13 | 서버 정책 `issueRefreshToken` 으로 MCP 클라이언트에 refresh 를 실제 발급하는지(§4.7 refresh 발급 정책). DynamoDB `TransactWriteItems` 조건부 쓰기 자체도 포함 | prompt=consent 없는 요청에서 offline_access 가 제거되므로 정책 경로가 실제로 RT 를 내는지 확인이 필요하다. 동의 없는 grant 에서 refresh 가 발급되지 않는지(§4.7 (4)) 포함. 회전·재사용 탐지는 교차 인스턴스 실측(조건부 consume 흉내) PASS 만 근거다 | 스테이징(NOT_RUN). 실측 전 MCP refresh 경로를 켜지 않는다 |
| U-14 | CIMD 클라이언트 메타데이터의 scope 제한(`openid` 차단) | CIMD 실제 fetch 는 공개 https 가 필요해 로컬에서 불가하다. [제안 · 발효 전 · RPL-605] 공식 앱 두 개는 서버가 고정한 scope 만 쓰고 문서의 scope 를 읽지 않는다 | 공개 https 스테이징에서 실측(NOT_RUN). 고정 등록만 쓰는 동안은 해당 없음 |

---

## 13. 잠정 항목 확정 절차

### 13.1 대상

| 결정 | 이 계약의 해당 절 |
|---|---|
| DEC-102 (Snapshot 7일, 숫자 전용 조건) | §7.2 |
| DEC-103 (P1 최소 상태 모델, 행 없음 거부, 수동 차단) | §3.9 |
| DEC-104 (MCP 요청마다 상태 조회, DynamoDB 장애 fail-closed) | §3.7, §3.8 |
| DEC-106 (로그아웃 3종 모두 성공해야 성공) | §9 |

### 13.2 절차

1. 이 계약(RPL-446)이 병합된다. 이 상태에서도 위 4건은 잠정이다.
2. 이 계약에 대해 독립 Delta 검수를 받는다. 검수 대상은 이 계약이 위 4건을 올바르게 구현·제약하는지와, 검수 지적(부록 A)이 모두 닫혔는지다.
3. 검수가 통과하면(MAJOR 이상 0) 결정 기록을 갱신해 4건의 [잠정]을 해제하고 확정한다. 해제 기록에는 검수 대상 HEAD SHA 와 PR 링크를 남긴다.
4. 검수가 지적을 내면 이 계약을 고치고 같은 절차를 반복한다. 해당 결정이 바뀌면 새 결정 기록을 추가한다.
5. 해제 전에는 구현 PR 이 이 4건을 "확정"으로 인용하면 MUST NOT 안 된다.

이 문서는 결정 기록을 직접 고치지 않는다.

### 13.3 잠정 DEC 재판정·충돌 대조표 (결정 기록 파일은 고치지 않는다)

Owner 결정(2026-12-09)이 DEC-101~108 과 충돌하는지 대조했다.

| 결정 | 이번 변경과의 충돌 | 재판정 |
|---|---|---|
| DEC-101 (Identity 가 Snapshot 발급, 로그인 응답 불변) | 없음. 폐기 Lambda 는 발급·서명하지 않는다 | 영향 없음 |
| DEC-102 [잠정] (Snapshot 7일, 숫자 전용) | 없음. 7일 수명은 최소 민감도(숫자 집계) 화면에 한해 조건부 유지(Owner)이며 §7.2 와 같은 방향이다. 7일 유지의 안전 전제로 §9.6 폐기 경로가 추가된다 | R2 검수자 기준 확정 가능. 확정 시 "조건부 유지" 문구를 결정 기록이 반영해야 함(별도) |
| DEC-103 [잠정] (최소 상태 모델) | 없음. 폐기 Lambda 는 `account_status` 를 읽지도 쓰지도 않는다 | R2-1 반영 후 재판정(변동 없음) |
| DEC-104 [잠정] (MCP 요청마다 조회, fail-closed) | 없음. MCP 경로는 바뀌지 않고 폐기 Lambda 는 MCP 에 권한이 없다 | R2 검수자 기준 확정 가능 |
| DEC-105 (grace 없음) | 없음 | 영향 없음 |
| DEC-106 [잠정] (3종 모두 성공해야 성공) | **문구는 유지**. 단 §9.6 의 서버리스 선폐기는 성공 응답이 아니라 1단계 선처리이고, §9.7 이 "로컬 로그아웃 / 서버 폐기 대기 / 전체 완료"를 구분하며, §9.8·O-13 이 3종 성공 후에도 남는 Access 수명과 Redis 소실 위험을 별도로 둔다. 결정 기록에는 이 보완이 없다 | 확정 전에 결정 기록 보완 필요(별도 후속). O-8 은 A1+B 로 수용 대상이 바뀌었고, 남는 위험은 O-13 |
| DEC-107 (RPL-424 별도) | 없음 | 영향 없음 |
| DEC-108 (KMS 키 2개) | **충돌**: MCP Auth 키 제거로 키가 2개에서 1개(Snapshot)가 된다. 폐기 Lambda 는 `kms:Sign` 없이 공개키 검증만 한다 | DEC-108 개정 필요(§15 D-13). 결정 기록 반영은 후속 PR(이 PR 범위 밖) |

### 13.4 P4 활성화 전 해결 조건 (Gate 체크리스트)

아래가 모두 닫히기 전에는 Snapshot 토큰(7일)을 활성화하지 않는다(MUST). 안전 경계 우회로 이어질 수 있으므로 MINOR 로 두지 않는다.

| # | 조건 | 상태 |
|---|---|---|
| G-1 | **PENDING 종료 조건 정의(D5-2).** `PENDING` 이 영구히 남지 않도록 (i) §9.2 성공 시 `DONE`, (ii) 해당 `sid` 세션의 refresh 절대 만료 시각 + O-2 이후에는 재조정이 마커를 종료 처리(`DONE`/만료)하고 `ttl` 을 부여, (iii) 잔존 경보의 처리 절차를 구현 PR 이 정해 이 계약에 기록한다 | 정의 필요(미결) |
| G-2 | **옛 토큰 재시도가 신규 세션을 지우지 않음(D5-4).** §9.2 의 세션 삭제는 `sid` 일치 시에만(§9.6.5 4-1). 재로그인으로 `sid` 가 교체된 뒤의 옛 토큰 재시도로 테스트한다 | 해결 필요(미결, U-11 의존) |
| G-3 | `sid` 도입(§5.3, U-11)에 대한 별도 Owner 승인과 구현 | 미결 |
| G-4 | §9.6 서버리스 폐기 경로 배포와 E2E 검증(O-15, 결정됨) | 미결 |
| G-5 | U-10 Gate(연결 성공 + 권한 거부 테스트) | 미결 |

> 채택 반영(DEC-129–137, 2026-12-11, 효력 있음): U-10 을 ①구현 착수·②Source Merge·③DEV 통합·④실제 활성화 4단으로 나누고 시험 담당을 배정하는 안은 §17.7.a 에 있다. 위 표의 MUST 는 그대로 유지되며, 착수 문구만 DEC-129 로 개정됐다.


---

## 14. 실패 모드 표

| 장애 | MCP / OAuth Lambda | Snapshot 읽기 | 로그아웃 | 계정 상태 전이 |
|---|---|---|---|---|
| **Redis 장애** | 영향 없음(Lambda 는 Redis 를 쓰지 않는다) | 영향 없음 | 3단계(blacklist) 실패 → 503, 성공 응답 없음, 클라이언트 재시도(§9.4) | 영향 없음. 단 제품 blacklist 갱신이 필요한 경로는 Core 구현이 결정(U-4) |
| **DynamoDB 장애** | MCP 요청: 503 fail-closed(DEC-104). `/token`: 실패(회전 불가, consume 불가) | 마커 조회 실패 → 503, 데이터 미제공(§8.4) | 1단계(마커) 실패 → 503. 이후 단계는 수행하지 않는다 | 차단: 1단계 실패 → 전이 실패, Aurora 미커밋. 해제: Aurora 커밋 후 DynamoDB 실패 → 사본은 차단 유지, 재시도 |
| **KMS 장애** | MCP 경로는 KMS 를 쓰지 않는다(§4.7). 발급·회전은 DynamoDB 쓰기 실패와 같게 503 이다(§4.3 7단계) | 검증은 공개키로 하므로 영향 없음. 신규 Snapshot 토큰 발급(Core)은 실패 | 영향 없음 | 영향 없음 |
| **시계 오차** | MCP: `issuedAt`·`expiresAt` 은 서버 시계로만 기록·판정한다(§4.7). Snapshot JWT: `exp`·`iat` 는 허용값(O-2) 안에서만 허용하고 미래 `iat` 는 거부한다. 클라이언트 시계는 신뢰하지 않는다 | 마커 비교는 서버 시계(`iat ≤ revokedAfter`). 마커 보존에 허용값을 더해 조기 삭제를 막는다(§8.3) | `revokedAfter` 는 Identity 시계로 기록 | 해당 없음 |
| **이벤트 유실** | 이벤트에 의존하지 않는다. 계정 상태는 동기 기록과 재조정으로 수렴(§3.5, §3.6). 이벤트는 최적화일 뿐이며 안전 근거가 아니다 | 같음 | 같음 | 재조정이 불일치를 잡아 경보. 막는 방향으로만 자동 수렴(§3.6) |
| **동시 refresh** | 조건부 consume 에서 한 요청만 성공. 패자는 grace 없이 `invalid_grant` + grant 폐기(DEC-105, spike 조건 2). 정상 사용자의 두 탭이 겹쳐도 재로그인 필요 | 해당 없음 | 해당 없음 | 해당 없음 |
| **응답 유실** | 서버가 회전을 마쳤으나 클라이언트가 새 refresh 를 못 받음 → 이전 토큰 재시도는 재사용으로 판정돼 family 폐기, 재로그인(DEC-105 의 비용으로 인정) | 읽기는 멱등. 재시도 가능 | 서버가 성공했으나 응답이 유실되면 클라이언트는 미완료로 보고 재시도한다. 멱등이므로 안전 | 전이 호출자는 재호출할 수 있어야 한다. 전이는 멱등이다 |
| **로그아웃 후 다른 제품 access 토큰으로 Snapshot 재발급**(F1) | 해당 없음 | 발급 엔드포인트가 마커(`iat ≤ revokedAfter`)·세션 존재·DynamoDB 사본 `ACTIVE` 를 모두 확인하므로 로그아웃 이전에 발급된 다른 access 토큰은 거부된다(§7.1). 마커 조회 실패는 503 | 해당 로그아웃으로 마커·세션이 이미 폐기된 상태 | 해당 없음 |
| **차단 후 해제 시 MCP grant·AS 세션 부활**(F2) | 차단이 `mcpRevokedAfter` 를 기록하므로 해제 후에도 refresh·code 교환·AS 세션 사용은 생성 시각 ≤ `mcpRevokedAfter` 이면 거부·폐기된다. 사용자는 다시 로그인한다(§3.5, §10.2) | 차단이 `revokedAfter` 도 기록하므로 해제 후에도 차단 전 발급 Snapshot 토큰은 거부된다 | 해당 없음 | 차단 1단계가 상태와 두 마커를 단일 조건부 `UpdateItem`(§3.5, §17.2.a)으로 쓴다 |
| **전이 동시 실행·재조정 경쟁**(F3) | 사본이 `ACTIVE` 로 잘못 남는 경로를 막기 위해 `ACTIVE` 쓰기는 조건부(버전·기대 값, `attribute_not_exists`)만 허용 | 같음 | 해당 없음 | 계정 행 잠금 또는 버전 잠금으로 전이를 직렬화한다. 조건 불일치로 해제 2단계가 실패하면 사본은 차단 유지, 재조정이 처리(§3.5, §3.6) |
| **Dev AI 자격 회수 실패·재조정 경쟁**(F4) | 회수 2단계 실패 뒤 사본은 `REVOKED` 로 막는 쪽에 남아 MCP 판정이 거부한다. 같은 회수 API 재실행으로 종결(§3.10 T41·T67) | 해당 없음 | 해당 없음 | 자격 전이는 계정 행 잠금 아래에서 직렬화한다. 해제는 회수 경보를 지우지 않고 다시 올린다(§3.10 회수 실패 처리) |
| **마커 TTL 삭제 뒤 MCP grant 부활**(R2-1) | `mcpRevokedAfter` 는 TTL 없는 `account_status` 행에 있다. 행은 이전 Grant 의 최대 수명이 지난 뒤 부록 N 으로만 삭제하며, 그 뒤에는 행 없음으로 거부한다. 차단 전 만들어진 grant 는 해제 후에도 거부된다. 값 조회 실패는 503, 행 없음은 거부로 구분 | 해당 없음(`revokedAfter` 도 같은 계정 행에 TTL 없이 둔다, §8.3, §17.2.a) | 해당 없음 | 재조정이 `mcpRevokedAfter` 를 낮추거나 지우지 않는다 |
| **서버(ECS·Aurora) 꺼짐** | MCP refresh·access 는 동작(Spring 불필요, S✗A✗R✗). 최초 연결 로그인(Bridge)만 서버 필요 | 동작(마커·데이터는 DynamoDB) | 서버 폐기 3종은 불가. Snapshot 은 폐기 Lambda 로 세션 폐기(§9.6). 거짓 성공 금지, "서버 폐기 미완료" 표시(§9.5, §9.7) | 전이 불가(Identity 메서드가 켜져 있어야 함) |
| **클라이언트 종료·네트워크 단절 중 로그아웃** | 해당 없음 | 폐기 Lambda 도달 시 세션 마커 `PENDING` 이 서버에 남아 읽기가 거부된다 | 영속 pending-revoke 표식(클라이언트)과 `PENDING` 마커(서버)가 상태를 보존. 다음 실행·Wake 에서 멱등 재시도(§9.6.5) | 해당 없음 |
| **로그아웃 중 Redis 쓰기 실패·Redis 소실** | 영향 없음 | 영향 없음 | 503 + 재시도(§9.7). 소실 시 이미 등록된 blacklist 가 사라질 수 있음 → 잔여 위험 §9.8, Owner 결정 O-13 | 해당 없음 |

### 14.1 수용하는 한계

- N1(개정 후 해소): grant 가 폐기되면 이미 발급된 MCP access 토큰도 다음 요청에서 거부된다(§4.7 검증 3단계). 자격이 회수돼 `devAiAccess` 가 `GRANTED` 가 아니어도 다음 요청에서 거부된다(§4.7 검증 4단계, §3.10). Opaque 이므로 서명만 보고 통과시키는 경로가 없다. 남는 비용은 요청마다 조회 3회다.
- N2: 제품 로그아웃은 MCP grant 를 폐기하지 않는다(의도). MCP 연결은 제품 세션과 별개의 권한 부여다.
- N3: 만료 access 토큰으로 로그아웃을 받는 허용(§9.2)은, 만료 토큰을 가진 제3자가 사용자를 강제 로그아웃시킬 수 있다는 위험이 있다. 서명 유효성과 경과 상한(O-11)으로 범위를 제한하고 수용한다.
- N4: carelog 의 비밀번호 로그인은 계정 상태를 확인하지 않는다(RPL-452). 이 계약은 제품 로그인을 바꾸지 않는다.
- N6: 로그아웃 뒤(또는 Redis 소실 뒤) 이미 발급된 제품 access 토큰은 blacklist 가 없으면 Access TTL(실값 UNKNOWN)까지 유효하다. 수용 여부와 대안은 O-13 이 정한다(§9.8). 현재는 수용 확정이 아니다.
- N7: 폐기 Lambda 가 침해돼도 영향은 **Snapshot 토큰 무효화로만** 제한된다. 계정 마커·`account_status`·제품 세션·MCP 에는 권한이 없다(§9.6.1). IAM 속성 조건으로 `ttl` 쓰기와 `ReturnValues` 조회는 막힌다(§17.2.d). 남는 잔여 위험: 침해 Lambda 는 `serverRevokeState` 를 `DONE`↔`PENDING` 으로 덮어쓸 수 있고, `REMOVE pendingRevoke` 로 재조정 경보 GSI 에서 항목을 숨길 수 있다. 폐기 자체(마커 존재)는 풀리지 않는다. 마커 생성은 `(accountId, sid)` 를 알아야 하고 `sid` 는 추측 불가능이다.
- N5: §4.3 5단계 consume 조건에 "family 미폐기"가 포함돼, 폐기된 family 의 미소비 토큰도 회전되지 않는다.

공통 원칙: 판단에 필요한 저장소를 읽지 못하면 허용하지 않는다(fail-closed). 거부로 인한 가용성 저하는 받아들인다.

---

## 15. 기존 계약과의 차이

기존 계약 파일은 수정하지 않는다. 충돌과 차이를 여기에 기록한다. 이 절의 항목은 Delta 검수에서 확인한다.

| # | 기존 문서 | 기존 내용 | 이 계약 | 처리 |
|---|---|---|---|---|
| D-1 | `identity-token-contract.md` §2, §16 | 사용자 토큰은 Shared Identity 가 발급한다. 승인되지 않은 서비스가 사용자 토큰을 발급하면 안 된다 | MCP access 토큰은 OAuth Lambda 가 발급한다(별도 `iss`, Opaque 로 토큰 서명 없음. 기동용 Provider 키는 토큰 서명에 쓰지 않는다) | Owner 결정(2026-12-09, O-9): OAuth Lambda 는 **Dev AI MCP 전용 발급 주체**로 인정한다(확정 방향). 제품 access/refresh·Snapshot 토큰은 발급하지 않는다. 이 계약은 MCP 토큰을 제품 access 토큰이 아닌 별도 종류(Opaque MCP access, §4.7)로 정의해 §16 의 대상(사용자 access 토큰)과 분리한다. 이 해석이 받아들여지는지 Delta 검수가 확인한다 |
| D-2 | 같은 문서 §4 | 필수 claim: `iss sub aud iat exp jti`. `sid` 조건부 | 위에 `typ` 를 필수로 추가(§5.2) | 상위 호환(추가). 제품 토큰은 `typ` 를 요구하지 않는다 |
| D-3 | 같은 문서 §8 항목 9 | 토큰 종류 검증은 "발급자가 token-type claim 을 쓰는 경우" | 이 계약의 Snapshot 토큰은 항상 `typ` 를 쓰고 검증은 MUST | 이 계약 토큰에 한정한 강화 |
| D-4 | 같은 문서 §9 | 키 회전은 JWKS overlap. 구체 캐시는 제품 서비스 레포가 정함 | Snapshot 키는 §6.4 로 정함(MCP 키 없음) | 이 계약 범위 안에서만 구체화 |
| D-5 | 같은 문서 §11 | 정지된 계정은 access 만료까지 접근 가능. 제품이 현재 상태 확인 시점을 정함 | 제품 access 경로는 바뀌지 않는다. MCP access 는 요청마다 상태 조회(DEC-104), Snapshot 은 요청마다 마커 조회(§8) | 제품 경로는 불변. 새 경로만 더 엄격 |
| D-6 | 같은 문서 §10 | refresh 는 Shared Identity 소유이며 제품 API 가 받지 않는다 | MCP refresh 는 OAuth Lambda 가 소유한다(DynamoDB). 제품 API 는 이를 받지 않는다 | D-1 과 같은 해석 |
| D-7 | 같은 문서 §2 | 제품 보안 경계가 Shared Identity 에 요청마다 호출하지 않고 검증 | MCP 리소스 서버는 요청마다 `account_status` 를 DynamoDB 에서 조회한다 | Identity 호출이 아니라 DynamoDB 조회이므로 §2 의 취지(요청마다 Identity 를 호출하지 않음)는 유지. 조회 결과 사본 사용은 §3 이 정함 |
| D-8 | V2 통합 설계 §9(S-P4) / §12 결정 5 | Snapshot 서명 키는 KMS 비대칭, **carelog 태스크 역할**에 `kms:Sign` | Snapshot 키 서명은 **Core 태스크 역할**만(§6.2) | 검수 BLOCKER 에 따라 대체. V2 통합 설계는 이 문서 병합 후 갱신 필요(후속) |
| D-9 | V2 통합 설계 §4(4) | refresh 재사용: grace 10초 밖 → family 폐기 | grace 없음(DEC-105) | 결정 기록 우선 |
| D-10 | 현재 코드(제품) | Gateway 는 서명만 검증한다. `iss / aud / 토큰 종류`를 검사하지 않는다. refresh JWT 가 Core 경로를 통과할 수 있다(추론). 제품 refresh 는 평문 저장이고 재사용 탐지가 없다. 비밀번호 로그인(carelog)이 계정 상태·삭제를 확인하지 않는다. platform-core 는 비활성 계정 세션을 삭제하지 않는다 | 이 계약은 제품 인증을 바꾸지 않는다(§1.2). 단 §3.5 는 차단 시 제품 refresh 세션 삭제를 요구한다 | 나머지는 별도 보안 티켓 후보(제품 토큰 종류 검사, 제품 refresh 해시·재사용 탐지, carelog 로그인 상태 확인). 이 PR 에서 만들지 않는다 |
| D-11 | 기존 `AccountStatus` | `ACTIVE / INACTIVE` | `ACTIVE / SUSPENDED / WITHDRAWN` | 대응 규칙은 O-6 |
| D-12 | 현재 코드(제품) 로그아웃 순서 | blacklist → 세션 삭제(platform-core `AuthServiceImpl.java:98-103`, carelog-be `:84-92`) | 마커 → 세션 → blacklist, 3종 모두 성공 시에만 2xx(§9.2, §9.3) | 제품 코드 변경은 별도 PR·Owner 승인. 이 PR 에서 코드를 고치지 않는다 |
| D-13 | `decision-log` DEC-108 (KMS 키 2개) | Auth·Snapshot 2개 키 분리 | MCP Auth 키 제거(Opaque 전환). 서명 키는 Snapshot 1개 | 개정 필요. 결정 기록 반영은 후속 PR(decision-log 는 이 PR 범위 밖). DEC-108 확정 전 이 항목을 해소한다 |
| D-14 | `decision-log` O-17 기동 키 결정 | 기록 없음 | 확정(§16 O-17): Parameter Store 고정 보관 | 결정 기록 1줄은 decision-log 후속 PR(이 PR 범위 밖) |

---

## 16. 결정 필요(Owner) 목록

| # | 항목 | 근거·영향 | 작성자 권고 |
|---|---|---|---|
| O-1 | Bridge 방식: 서명 없는 DynamoDB 1회용 핸드오프 | §10. **확정 방향**(Owner 2026-12-09). DEC-108 의 키 구성은 §6.1 에서 개정 대상이다. 결정 기록 반영은 별도 | 확정 방향 |
| O-2 | 시계 오차 허용값 | §5.5, §4.5, §6.4, §8.3, §10.3 에서 쓰인다 | 결정(2026-12-10 Owner, RPL-449): 10초, 공통 적용(§5.5). 시계 실측은 NOT_RUN |
| O-3 | Snapshot 신선도 상한 | §7.3. 결정 전에는 P4 미시작 | 입력 근거 없음 |
| O-4 | `account_status` 재조정 주기 | §3.6. 결정 전에는 P1 미시작 | 결정(2026-12-10 Owner, RPL-449): Core 내부 스케줄러, 기동·Wake 직후 1회 + 실행 중 15분 주기, Aurora keyset 순회(Scan 없음), 사본 읽기 20건/초 이하(§3.6) |
| O-5 | JWKS 캐시 유지 시간, 정기 키 회전 주기 | §6.4 | 입력 근거 없음 |
| O-6 | 기존 `INACTIVE` 의 대응 값과 백필 방식 | §3.3, RPL-447 | 결정(2026-12-10 Owner, RPL-447): INACTIVE 는 가입 대기를 유지하고 신규 상태 사본을 만들지 않으며 V2 접근을 거부한다. 기존 사본이 있으면 재조정이 막는 방향으로 INACTIVE 를 쓴다(§3.6 (c)). INACTIVE → ACTIVE 는 §3.3 대로 조건부 쓰기 |
| O-7 | 로그아웃 클라이언트 자동 재시도 횟수·간격 | §9.4 | 입력 근거 없음 |
| O-8 | 서버 꺼짐 중 Snapshot 토큰 원격 폐기용 서버리스 마커 쓰기 경로 | §9.5, §9.6. **결정됨 A1+B**(Owner 2026-12-09): 도입한다. 잔여 위험은 서버리스 폐기가 실패한 경우에 한정 | 결정 완료. 구성은 O-14 |
| O-9 | OAuth Lambda 를 `identity-token-contract.md` §16 의 승인된 발급 주체로 볼지 | §15 D-1. **확정 방향**(Owner 2026-12-09): Dev AI MCP 전용 발급 주체로 인정. 별도 종류 토큰(Opaque MCP access, §4.7) | 확정 방향 |
| O-10 | Lambda 동시 실행 상한 수치 | §11, RPL-450 | RPL-450 이 정한다 |
| O-11 | 로그아웃에서 서명이 유효한 만료 access 토큰을 받는 경과 상한 | §9.2, §9.4, N3 | 입력 근거 없음 |
| O-12 | AS 세션 수명 상한 | §10.2 | 결정(2026-12-10 Owner, RPL-449): 절대 8시간, 갱신 없음(§10.2). 폐기는 mcpRevokedAfter·devAiAccess 가 맡는다. oidc-provider 지원 여부는 UNKNOWN(구현 전 확인) |
| O-13 | 제품 Access Token 잔여 위험과 Redis 장애 시 즉시 차단 보장 | §9.8, N6. **방향 결정됨(2026-12-09)**: 인증이 필요한 Gateway 경로의 Redis 오류는 명시적 fail-closed 를 우선 채택한다. 폐기 여부를 확인할 수 없으면 보호 API 를 거부하고, 인증 실패(401)와 저장소 장애(503)를 응답으로 구분하며, 공개·Health·Wake 경로는 불필요하게 막지 않는다. **Redis 연결 오류 차단은 blacklist 데이터 유실의 해결이 아니다.** Redis 영속성·유실 후 잔존(Access TTL 까지 재유효)은 미결 조건으로 남고 U-4 로 확인한다. Access TTL 단축·계정 상태 버전 클레임은 이번 결정에 포함되지 않는다. 실제 제품 인증 코드 변경은 별도 Owner 구현 승인 대상이다(RPL-427, RPL-452) | 방향 결정됨, 구현·유실 확인 미결 |
| O-14 | Snapshot 폐기 경로의 함수 구성 | §9.6.6. **결정됨(2026-12-09)**: Snapshot 폐기 전용 소형 Lambda 를 채택하고 조회(읽기) Lambda 와 쓰기 권한을 분리한다 | 결정됨 |
| O-15 | 7일 Snapshot 토큰 활성화 전 §9.6 폐기 경로 배포 | §9.6, §7.2, §13.4 G-4. **결정됨(2026-12-09)**: 활성화 전에 폐기 경로를 배포하고 E2E 검증을 통과해야 한다(MUST) | 결정됨 |
| O-16 | §9.2 의 503 응답 본문 정보 범위 | §9.4. **결정됨(2026-12-09)**: 클라이언트가 재시도 여부와 로그아웃 상태를 판단할 최소 정보만 담는다(예: 단계 상태 코드, `retryable`). 내부 저장소·권한·오류 상세는 MUST NOT 노출한다. 구체 필드는 구현 PR 이 정한다 | 결정됨 |
| O-17 | OAuth Lambda 기동용 Provider 키·쿠키 키 보관 방식 | 근거: Owner 지시 2026-12-09(임시 키가 불가능하거나 호환성 위험이 있으면 Parameter Store 고정 키를 대안으로 선택) + RPL-448 실측(쿠키 키 불일치 500). §4.7. **확정(2026-12-09)**: Parameter Store(SecureString) 고정 보관, 모든 인스턴스 공유. 개발용 기본 키 또는 미지정 시 기동 실패 | 확정. 결정 기록 반영은 D-14(후속) |
| O-18 | Dev AI 이용 자격의 저장 위치와 확인 주체 | §3.10. 결정 후에도 Bridge 는 구현·U-10 Gate·별도 Owner 활성화 승인 전까지 켜지 않는다(§10.2) | 결정(2026-12-10 Owner, RPL-447): 정본은 Aurora 계정 행의 자격 컬럼(마이그레이션은 구현 PR), 사본은 account_status 행의 devAiAccess. OAuth·MCP Lambda 가 6개 지점에서 매 요청 판정. 회수는 DynamoDB 를 먼저 쓰고 mcpRevokedAfter 를 올린다. 자격 전용 version 은 지금 분리하지 않는다. IAM·조회 수 변경 없음. Shared Identity 자격만 ADR-0024 예외(DEC-119, DEC-120) |

---

## 17. DynamoDB 물리 계약과 IAM 권한 매트릭스 (RPL-449, U-10 입력)

- Status: Owner 승인됨 (2026-12-10, #88 Owner 직접 병합 0e692e3). 미결 M-* 는 미결로 둔다. 구현·Terraform 적용·AWS 리소스 생성은 이 절의 범위 밖이다.
- 대상: §4.7(MCP Opaque 토큰), §3.5·§8(계정 상태·폐기 마커), §8.5·§9.6(세션 폐기 마커), §10.3(Identity Bridge 핸드오프)의 논리 리소스를 DynamoDB 물리 리소스로 옮긴다.
- 근거 코드(읽기만): oh-my-ai `server/oauth/dynamo-adapter.mjs`, master(#415 병합 29f81d5 이후). #415 와 master 의 차이는 M-15 에 적었고 M-15 는 해소됐다.

### 17.0 결론

- 논리 리소스 4개를 물리 테이블 4개로 1:1 대응시킨다.
- 계정 상태와 계정 단위 마커(`revokedAfter`, `mcpRevokedAfter`)는 계정당 1행에 둔다. 차단 전이는 그 행 하나에 대한 `UpdateItem` 1회로 쓴다. 같은 항목에 두 연산을 트랜잭션으로 넣을 수 없기 때문이다.
- OAuth 상태(토큰·grant·code·session·interaction)는 어댑터 구조대로 테이블 1개에 둔다. 토큰 테이블과 grant 테이블을 나누지 않는다(M-2).
- Identity Bridge 핸드오프는 OAuth 상태 테이블과 물리 분리한다.
- Core 역할은 OAuth 상태 테이블에 접근하지 않는다(접근 0). 세션 폐기 마커에는 읽기·PENDING 조회·DONE 전환만 한다.
- 폐기 Lambda 는 세션 폐기 마커 테이블에 `UpdateItem` 만 가진다.

### 17.1 이름 규칙

- 형식: `<env>-platform-<name>`. `<env>` 는 배포 환경 식별자다.
- 리소스 이름 4개: `account-status`, `identity-handoff`, `oauth-state`, `snapshot-session-revocation`.
- 실제 이름, ARN, 계정 ID, 실제 URL 은 Terraform 출력과 Runtime 설정으로만 주입한다. 계약 문서·코드·테스트 fixture 에 하드코딩하지 않는다. 문서와 테스트는 `<env>` 같은 placeholder 를 쓴다.
- 정책의 리소스 식별자는 Terraform 이 만든 값을 참조한다(수동 기재 금지).

### 17.2 공통 설정

| 항목 | 제안 | 근거 |
|---|---|---|
| 과금 모드 | On-demand (`PAY_PER_REQUEST`) | 트래픽 예측이 없는 P1 초기 단계. 용량 예약 없이 시작한다 |
| 최대 처리량 | On-demand 를 유지하고 테이블별 최대 처리량(`MaxReadRequestUnits`·`MaxWriteRequestUnits`)을 설정한다. Owner 방향(2026-12-10): 초기 후보 읽기 100 RRU/s, 쓰기 20 WRU/s. 최종값은 platform-infra #56 에서 정한다(M-14). 초과하면 throttle 이 나며, 이때 MCP·Snapshot 경로는 503 으로 실패를 닫는다(fail-closed). 클라이언트 재시도는 backoff 로 제한해 재시도 폭주를 막아야 한다 | 폭주 시 비용 상한. 503 은 장애다(§3.8, §4.7) |
| 암호화 | AWS 소유 키(기본값). 고객 관리형 KMS 키를 새로 만들지 않는다 | DEC-117: Auth KMS 키 제거. Snapshot 서명 키만 남는다. 추가 KMS 키는 키 정책·권한·비용을 늘린다 |
| 삭제 보호 | `account-status`, `snapshot-session-revocation`, `oauth-state` 에 켠다 | 실수 삭제 시 `WITHDRAWN` 행 소실, 폐기 마커 소실(= 폐기된 토큰 부활)이 된다 |
| PITR | §17.5 에 따라 3개 테이블은 켜고, `identity-handoff` 는 끈다 | 복원 시 폐기 표시가 과거로 돌아가고 지운 계정이 다시 나타나는 위험이 있어 복원 절차가 필수다(M-13, N.5) |
| 일관성 | 판정용 조회는 모두 `ConsistentRead: true`. GSI 는 검증 판정에 쓰지 않는다 | §4.7 검증 3단계, §8.4. GSI 는 강한 일관성을 지원하지 않는다 |
| TTL 속성 | 리소스별로 §17.2.x 에 정한 속성만 `ttl` 로 쓴다 | TTL 삭제는 정리용이다. 판정은 서버 시계 속성(`expiresAt` 등)으로 한다(§4.7) |

### 17.2.a 리소스 (a) `<env>-platform-account-status`

| 항목 | 값 |
|---|---|
| 키 | PK `accountId`(S). 정렬 키 없음 |
| 속성 | `accountStatus`(S, 값 집합은 M-1), `version`(N, Aurora 계정 상태 버전과 같은 값, §3.5), `revokedAfter`(N, 초, 계정 전체 Snapshot 마커, §8.1), `mcpRevokedAfter`(N, 초, MCP 차단 시점, §3.5), `devAiAccess`(S, `GRANTED` 또는 `REVOKED`, Dev AI 자격 사본, §3.10), `updatedAt`(N), `withdrawnAt`(N, 초, `WITHDRAWN` 전이 때 한 번만 쓴다. 부록 N) |
| GSI | 없음 |
| TTL | **없음.** `ttl` 속성을 어떤 행에도 쓰지 않는다(§3.5, §8.3) |
| 보존 | `ACTIVE`·`SUSPENDED` 행은 삭제하지 않는다. `WITHDRAWN` 행과 조건을 만족한 미인증 `INACTIVE` 행은 부록 N 으로만 삭제한다. `sub` 는 재사용하지 않는다. 그 밖의 삭제 경로는 없다 |
| 단조성 | `revokedAfter`·`mcpRevokedAfter` 는 감소하지 않는다(§8.1). 상태 전이(차단·해제)와 비밀번호 재설정의 쓰기 절차(재설정은 상태 값을 바꾸지 않으며, 상태 행 갱신은 트랜잭션의 한 항목이다): 앱이 ConsistentRead 로 읽은 값에서 `max(기존, 목표)` 를 계산한 뒤, 조건 `version = :readV AND (attribute_not_exists(revokedAfter) OR revokedAfter = :readRA) AND (attribute_not_exists(mcpRevokedAfter) OR mcpRevokedAfter = :readMRA)` 로 `UpdateItem` 1회를 낸다. 조건이 실패하면 재조회 후 재계산해 재시도한다. '조건 실패 = 성공'은 마커 단독 갱신(로그아웃, §8.2)에만 적용하며 상태 전이와 자격 회수 1단계(§3.10, 재조회·재시도)와 섞지 않는다 |
| 단일 행 원자성 | 차단 전이(상태 + `version` + 두 마커)는 **단일 `UpdateItem`** 으로 쓴다. 같은 항목에 `TransactWriteItems` 의 두 연산을 넣을 수 없기 때문이다 |
| 행 없음 경로 | 행이 있으면 위 단조성 조건의 `UpdateItem` 을 쓴다. Aurora 에 원천이 있는 계정은, 행이 없으면 `attribute_not_exists(accountId)` 조건부 `PutItem` 으로 차단 값·`version`·두 마커를 함께 만든다. Dev AI 계정은 상태 행이 없으면 가입 외의 경로가 행을 만들지 않는다. 차단과 회수도 행을 만들지 않으며, 행 없음은 거부다. 이 `PutItem` 이 `ConditionalCheckFailed` 로 실패하면(그 사이 다른 쪽이 행을 만든 경우) 행을 다시 읽고 `UpdateItem` 경로로 재시도한다. 이 순서로 기존 행을 덮어쓰지 않으며 차단 시각을 잃지 않는다. 행 생성 조건은 §3.5 의 가입·재조정 생성 규칙과 같다 |

배치 근거(§8.3과의 관계): §8.3 의 보존 하한은 부록 N 의 하한 91일로 충족된다. §3.5(차단 1단계), §3.6(재조정), §8.3, §14 는 이 배치를 따르도록 개정했다(M-3 해소).

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] §17.2.a `version` 의미.** `version` 은 "Aurora 계정 상태 버전과 같은 값"이 아니라 **이 항목 자체의 단조 증가 버전**이다. 계정 상태 전이와 자격 전이가 같은 `version` 을 공유한다(DEC-127 재정의: 공유는 유지, Aurora 일치 요건만 없어진다). 모든 쓰기는 `newV = :readV + 1`, 조건 `version = :readV` 다. 키·TTL 없음·단일 행 원자성은 그대로다. 삭제 경로와 `withdrawnAt` 은 부록 N 을 따른다. 마커 단독 갱신(로그아웃, §8.1·§9)은 `version` 조건·증가 대상이 아니다. 조건은 마커 단조 조건만 쓴다.
> 유지되는 안전 계약: `version` 단조, 두 마커 단조, TTL 없음.

### 17.2.b 리소스 (b) `<env>-platform-identity-handoff`

| 항목 | 값 |
|---|---|
| 키 | PK `nonceHash`(S) = SHA-256 hex(nonce 원문). 원문은 저장·로그 금지(§10.3). 정렬 키 없음 |
| 속성 | `accountId`(S), `bindingHash`(S, 결합값 해시. 계산식은 §10.3 M-9 결정을 따른다. 입력 bindSecret 은 쿠키 원문이며 Core 로 넘기지 않는다), `createdAt`(N), `expiresAt`(N, `createdAt` + 60초 이하, §10.3), `consumedAt`(N, 소비 후에만 존재하는 sparse 속성), `ttl`(N), `consentedAt`(N, Core 가 확정 API 에서 자기 서버 시계로 쓴다. `createdAt` 과 같은 값. OAuth 는 검증만 하고 덮어쓰지 않는다, G1·DEC-131), 세대 값은 핸드오프에 두지 않는다. 권위값은 OAuth 서버 기록이다(F114-M01), `clientId`(S, DEC-131), `purpose`(S, `login_bridge` / `disconnect` / `beta_signup`(예약, 미사용). §10.2.b. 새 레코드에 MUST 기록하고 consume 조건식은 purpose 별로 둔다), `disconnectKey`(S, `purpose = disconnect` 에서만. §10.2.b, §17.2.c), `interactionUid`(S, `purpose = disconnect` 에서만. 저장은 권장(SHOULD, 비규범 구현 세부). 입력 형식은 MUST: ASCII 0x21~0x7E(인쇄 가능, 공백 없음), 1~128자. Lambda 는 이 값을 단독 판정에 쓰지 않으며, `bindingHash` 결합 검사(해제 interaction 기준)는 그대로 유지한다, §10.2.b) |
| GSI | 없음 |
| TTL | `ttl = createdAt + 60 + O-2`. 소비된 항목도 같은 시점에 삭제된다. 재사용 시도는 `expiresAt` 조건과 항목 부재로 거부된다(M-12) |
| 쓰기 | Core: `PutItem`, 조건 `attribute_not_exists(nonceHash)`(§10.3) |
| 소비 | OAuth Lambda: 조건부 `UpdateItem` 1회, `ReturnValues = ALL_NEW`(성공 응답의 `accountId` 를 쓰기 위해). 조건식은 `attribute_exists(nonceHash) AND attribute_not_exists(consumedAt) AND expiresAt > :now AND bindingHash = :binding AND clientId = :clientId AND attribute_exists(consentedAt) AND consentedAt <= :nowPlusO2` 이다(DEC-131, G1). 이 UpdateItem 은 `consumedAt = :now` 만 쓰고(기존 1회성 표식) `ALL_NEW` 로 `accountId`·`consentedAt` 을 받는다(세대 값은 핸드오프에 없고, 세대는 OAuth 서버 기록에서만 읽는다, F114-R3-m01). 그 뒤 TransactWriteItems 한 번을 실행한다(interaction 의 `handoffConsumedAt` 부재 조건과 쓰기, interaction `accountId` 분기, `Consent#` 세대 조건과 기록(G1 세대 신뢰 기준), `Consent#` 에 핸드오프 `consentedAt` 저장). 두 번째 단계가 실패하면 AS 세션·Grant 를 만들지 않는다(fail-closed, G1). `:clientId` 는 OAuth 가 Interaction 레코드에서 읽는 값이다. 소비 응답은 `ALL_NEW` 로 받아 `consentedAt` 을 읽는다. 성공하면 1회 소비, 하나라도 실패하면 AS 세션을 만들지 않는다(§10.2 4단계). `GetItem` 권한 없이 `accountId` 가 반환되는지는 UNKNOWN(T8 에서 확인). 위 조건식은 `purpose = login_bridge` 레코드용이며 `AND purpose = :loginBridge` 를 더한다. `purpose = disconnect` 는 §10.2.b 의 별도 조건식을 쓴다(다른 purpose 는 조건 실패) |
| PITR | 끈다. 60초짜리 1회용 데이터는 복원 가치가 없고, 복원하면 소비된 nonce 가 되살아날 수 있다 |

설계 근거: 소비 판정을 `UpdateItem` 의 조건식 한 번으로 끝내면 "소비 여부 확인 → 결합값 확인 → 소비"의 경쟁 구간이 없다. 그래서 OAuth Lambda 에 `GetItem` 권한을 주지 않는다.

### 17.2.c 리소스 (c) `<env>-platform-oauth-state`

이 테이블은 어댑터의 현재 키 구조를 그대로 쓴다. 해시 모델(AccessToken·RefreshToken·AuthorizationCode)만 SHA-256 키를 쓴다.

| pk 형식 | 모델 | 키 값 | 비고 |
|---|---|---|---|
| `AccessToken#<sha256hex>` | MCP access(Opaque) | 원문의 해시 | 원문 저장 금지(§4.7) |
| `RefreshToken#<sha256hex>` | MCP refresh | 원문의 해시 | 회전·재사용 탐지(§4.3) |
| `AuthorizationCode#<sha256hex>` | 인가 코드 | 원문의 해시 | 1회용 |
| `Grant#<grantId>` | grant(family) | grantId 원문 | 폐기는 `revoked` 표시로 한다. 삭제하지 않는다(PR #415 방식, M-15 해소) |
| `GrantHistory#<accountId>#<clientId>` | Grant 발급 이력(DEC-183, §10.2.a) | 계정·클라이언트 식별자 원문(`Consent#` 와 같음) | Grant 와 같은 트랜잭션에서 쓴다. `grants` 에 grantId 와 그 Grant 의 `ttl` 을 담고, 만료가 확실히 지난 항목만 발급 때 정리한다. `ttl` 은 가장 늦은 Grant 의 `ttl` 이상이며 줄이지 않는다. 애플리케이션은 삭제하지 않는다 |
| `Session#<id>`, `Interaction#<id>` | AS 세션, 인가 상호작용 | 원문 키(현재 master 동작) | 해시 여부는 미결(M-6). 이 절은 해시를 강제하지 않는다 |
| `RevokeRetry#<grantId>` | grant 정리 재시도 표식(PR #415) | grantId | 재시도 대상 표식. 표식의 grantId 속성명은 `retryGrantId` 다(M-10 해소) |

속성:

| 속성 | 타입 | 의미 |
|---|---|---|
| `model`(S), `kind`(S) | S | `mcp-access` · `mcp-refresh` · `mcp-code` 등. 레코드 필드 §4.7 |
| `accountId`(S), `clientId`(S), `resource`(S), `scope`(S) | S | §4.7 레코드 필드. 토큰 레코드에 둔다 |
| `grantId`(S) | S | 토큰 레코드에 있다. Grant 레코드에는 없다. `grantId-index` 의 키. `RevokeRetry` 표식에는 두지 않는다(M-10 해소, 2026-12-10). 표식이 이 인덱스에 섞여 정리 질의에 걸리지 않도록 같은 값을 `retryGrantId`(S)로 쓴다 |
| `retryGrantId`(S), `attempts`(N), `nextAt`(N), `lastError`(S), `stuckLoggedAt`(N), `createdAt`(N) | S·N | `RevokeRetry` 표식 전용. 다른 레코드에는 두지 않는다. `attempts`: 정리 실패 횟수. `nextAt`: 다음 재시도 시각(서버 시계 epoch 초). `lastError`: 마지막 실패의 분류 코드(원문·토큰 값 금지). `stuckLoggedAt`: `revoke_retry_stuck` 로그를 남긴 시각(§17.2.c 확정 규칙, 한 번만 남기는 기준). `createdAt`: 표식 생성 시각(서버 시계, 추적용. ttl 계산에 쓰지 않는다) |
| `cleanupAfter`(S) (RevokeRetry) | S | `RevokeRetry` 표식 전용. sparse(선택). 토큰 정리가 한 번에 끝나지 않을 때 마지막으로 본 토큰 레코드의 `pk`(해시이며 원문이 아니다). 다음 실행이 그 뒤부터 이어서 정리한다. Grant 폐기가 확정된 뒤의 정리에만 쓰고 폐기나 토큰 유효성 판정에는 쓰지 않는다. 정리가 끝나면 표식과 함께 사라진다. 폐기 순서와 보장은 바뀌지 않는다(RPL-448) |
| `payload`(M) | M | oidc-provider 페이로드. `jti` 는 원문을 저장하지 않고 해시로 치환한다(§4.7) |
| `issuedAt`(N), `expiresAt`(N) | N | 서버 시계 epoch 초. 판정은 이 값으로 한다(§4.7 검증 2·3단계) |
| `consumed`(N) | N | 소비 시각. sparse |
| `revoked`(BOOL) | BOOL | Grant 폐기 표시. sparse. `true` 이면 폐기다. master(#415 병합 29f81d5 이후)는 `revokeGrantRecord` 에서 `:t = true` 로 쓴다(해소, M-15) |
| `uid`(S), `userCode`(S) | S | `Interaction` 과 `Session` 에만 둔다. sparse. 해시 모델 레코드에는 두지 않는다 |
| `ttl`(N) | N | 정리용. 판정에 쓰지 않는다 |
| `consentRef`(S), `consentedAt`(N) | S·N | `Interaction`(인가 요청)·`Session`(AS 세션)·`AuthorizationCode` 에 둔다. 요청이 근거로 삼은 동의의 결합값(§10.2.a 동의 결합 (1)). 필수. 누락·형식 오류면 S3 Grant 발급을 거부한다(fail-closed, 결합 동의를 확인할 수 없으므로 발급이 안전하지 않다) |
| `consentedAt`(N) (Grant) | N | `Grant` 에 둔다. 발급 때 결합된 `:boundAt`(§10.2.a S3). 필수. 발급 시 없으면 발급하지 않는다. 기존 Grant 에서 누락이면 연결 해제 폐기 범위 판정에서 해제 대상으로 본다(폐기 쪽 fail-closed, 아래 해제 범위 규칙) |
| `disconnectKey`(S), `disconnectId`(S) (Consent, RevokeRetry) | S | 해제 식별(§10.2 (h) 해제 식별, DC-M02). `disconnectKey` 는 호출자가 첫 요청 전에 만든 멱등 키, `disconnectId` 는 서버 발급 ID 다. 둘 다 인증된 `accountId`·`clientId` 와 결합해서만 쓴다. 연결 해제 사유 표식에서 필수다. 누락이면 범위 필드 누락과 같이 처리한다(폐기·삭제 없이 보존). Consent 레코드에는 마지막 해제의 값을 두지만 판정은 저장된 키 매핑으로 한다(저장 위치는 P3) |
| `retryReason`(S), `disconnectAt`(N), `accountId`(S), `clientId`(S) (RevokeRetry) | S·N | `RevokeRetry` 표식의 폐기 사유와 해제 범위. `retryReason` 은 `disconnect`(연결 해제) 또는 그 밖의 기존 사유(토큰 재사용 탐지 등). `retryReason = disconnect` 이면 `disconnectAt`(= `:d`)·`accountId`·`clientId`·`disconnectKey`·`disconnectId` 가 필수다. 아래 해제 범위 규칙 참고 |

GSI:

| 이름 | 키 | 투영 | 용도 | 제약 |
|---|---|---|---|---|
| `grantId-index` | PK `grantId` | KEYS_ONLY | grant 폐기 시 같은 `grantId` 의 토큰 정리(§4.7 폐기) | 검증 경로에 쓰지 않는다. 최종 판정은 `GetItem` 으로 한다 |
| `revoke-retry-index`(승인(2026-12-10 Owner, RPL-448). 인프라 적용·배포는 별도 승인) | PK `retryPending`(S, 고정값), SK `nextAt`(N) | KEYS_ONLY | `RevokeRetry` 표식 자동 발견(§17.2.c.1) | sparse. 표식에만 `retryPending` 을 둔다. 검증 경로에 쓰지 않는다 |
| `uid-index` | PK `uid` | ALL | `findByUid`(Interaction) | 해시 모델 미사용 |
| `userCode-index` | PK `userCode` | ALL | `findByUserCode`(Interaction) | 해시 모델 미사용 |

해시 모델의 uid·userCode 미사용: 어댑터는 `findByUid`·`findByUserCode` 를 해시 모델에서 throw 로 막는다. 이 절은 한 걸음 더 나아가, 해시 모델 레코드에 `uid`·`userCode` 속성을 두지 않는 것을 MUST 로 둔다. 어댑터 `upsert` 가 `payload.uid` 를 그대로 옮기므로, 해시 모델 payload 에 uid 가 들어오면 구현 테스트에서 실패해야 한다.

TTL 규칙:

| 레코드 | `ttl` | 불변식 |
|---|---|---|
| `AccessToken` | `expiresAt + O-2` (수명 30분, §3.1) | 판정은 `expiresAt`(서버 시계)로 한다 |
| `AuthorizationCode`, `Session`, `Interaction` | `expiresAt + O-2` | 같은 |
| `RefreshToken` | `iiat + 90일 + O-2`(절대 수명, PR #415 기준) | 회전해도 절대 수명을 늘리지 않는다 |
| `Grant` | `expiresAt + O-2`, `expiresAt` 은 `iiat + 90일` 이하 | **자식 레코드의 `ttl` 은 Grant 의 `ttl` 을 넘지 않는다.** 폐기 표시가 자식 토큰보다 먼저 사라지면 폐기된 토큰이 다시 유효해 보일 수 있다 |
| `RevokeRetry` | 폐기(`revoked`)가 확정되기 전에는 `ttl` 을 두지 않는다. 확정 뒤 토큰 정리만 남으면 `ttl = now + 7일` 이고, 정리가 실패할 때마다 갱신한다(M-10 해소, 2026-12-10) | 정리가 끝나면 표식을 지운다. `ttl` 은 정리 누락 때의 안전망이다. `RevokeRetry` 는 자식 레코드가 아니며 토큰 유효성 판정에 쓰지 않는다. `ttl` 이 붙은 표식(논리적 폐기 확인 뒤 정리만 남음)은 S6 재동의를 막지 않는다(§10.2.a S6 (나)) |

표식 확정 규칙:
- 폐기 확정 여부는 Grant `revoked=true` 상태 또는 Grant 부재로 판단한다.
- 폐기 확정(Grant `revoked=true` 또는 Grant 없음)이 확인된 표식만, 정리에 실패할 때마다 `ttl` 을 now+7일로 갱신한다.
- 확정이 아니거나 읽지 못하면(읽기 실패 포함) `ttl` 을 REMOVE 한다(보존 우선, §17.2.c.1 b).
- 미폐기 표식은 발견만으로 삭제하지 않는다.
- 경보: `attempts` 가 5 이상이면 `revoke_retry_stuck` 로그를 1회 남긴다(`stuckLoggedAt` 으로 1회를 보장한다). `grantId` 는 해시로만 남긴다.

해제 범위 규칙(MUST, MAJOR-04·MINOR-03):
- 범위 제한은 `retryReason = disconnect` 표식에만 적용한다. 그 밖의 사유(토큰 재사용 탐지 등 기존 Family 폐기)의 표식은 범위 제한 없이 기존 규칙대로 폐기한다. 기존 Family 폐기 계약은 약화하지 않는다.
- `retryReason = disconnect` 표식의 Grant 폐기 조건은 `consentedAt <= :d`(`:d = disconnectAt`, 경계값 포함) 그리고 Grant 의 `accountId`·`clientId` 가 표식 값과 같을 때다. Grant 에 `consentedAt` 이 없으면 해제 대상으로 보고 폐기하며, 폐기 완료 확인 대상에도 포함한다(폐기 쪽 fail-closed).
- 범위 밖(`consentedAt > :d` 또는 `accountId`·`clientId` 불일치)이면 그 Grant 를 폐기하지 않는다. 이 조건 실패는 "대상 아님"이며 실패로 세지 않는다(`attempts` 증가 없음).
- 표식 종료 기준(세 경우): (1) 범위 밖 Grant: Grant 와 그 자식 토큰(access·refresh·code)을 모두 바꾸지 않고, 토큰 정리도 하지 않으며 표식만 지운다. (2) Grant 가 없거나 범위 안 Grant 의 `revoked = true` 가 확정됨: 기존 토큰 정리 계약(위 표식 확정 규칙, §17.2.c.1)을 따른 뒤 표식을 지운다. (3) 읽기 실패나 범위 판정 불가: 표식을 보존한다(위 표식 확정 규칙, 누락 처리). 판정은 Grant ConsistentRead 로 한다.
- 누락 처리: 표식에 `retryReason` 이 없으면 기존 사유로 보고 범위 제한 없이 폐기한다(폐기를 줄이지 않는 쪽이 안전하다). `retryReason = disconnect` 인데 `disconnectAt`·`accountId`·`clientId`·`disconnectKey`·`disconnectId` 중 하나라도 없으면 범위를 판정할 수 없으므로 범위 제한 없이 폐기하지 않고, 표식을 보존한 채 `revoke_retry_stuck` 경보 대상으로 둔다. 범위 없는 폐기는 재연결 뒤 새 Family 를 잘못 폐기할 수 있고, 표식 삭제는 해제 대상 Family 를 남길 수 있으므로 둘 다 하지 않는다(fail-closed: 해제 응답은 성공이 아님).
- 연결 해제 사유 표식은 해당 accountId+clientId 의 논리적 폐기 미완료를 찾는 단서다. S6 재동의 거부(§10.2.a (4), S6 (가))는 범위 안 Grant 의 `revoked` 미확정일 때만 적용하고, 범위 안 Grant 가 모두 `revoked` 이거나 없고 토큰 정리만 남은 표식은 재동의를 막지 않는다. 표식 부재만으로 완료로 판단하지 않는다(완료 확인 수단은 P3).

보존 규칙(MUST):
- `Grant` 는 폐기 뒤에도 TTL 만료까지 남긴다. 삭제하지 않는다. `DeleteItem` 은 토큰 레코드 정리에만 쓴다.
- 폐기된 `Grant` 를 같은 `grantId` 로 다시 쓰지 않는다. 쓰기 조건 `attribute_not_exists(revoked)` 를 건다(PR #415).

#### 17.2.c.1 RevokeRetry 표식 자동 발견 (승인(2026-12-10 Owner, RPL-448). 인프라 적용·배포는 별도 승인)

- 상태: 설계 승인이다. Terraform 적용, 배포, 실제 AWS 리소스 생성은 별도 승인 대상이며 이 절의 범위 밖이다(M-20).
- 문제: 정리 실패 표식을 찾을 경로가 없으면 토큰 정리가 누락된다. Beta 출시 전 필수다. §17.3 은 Scan 을 금지하므로 발견 경로가 필요하다.
- 승인된 안: `oauth-state` 에 sparse GSI `revoke-retry-index`(PK `retryPending` S 고정값, SK `nextAt` N, KEYS_ONLY)를 둔다. 표식에만 두 속성을 넣는다.
  - OAuth Lambda 에 이 인덱스 `Query` 권한을 추가한다(§17.3 표).
  - 실행 주체는 기존 OAuth Lambda 의 예약 호출(EventBridge Scheduler)이다. 상시 서버·큐·NAT 는 추가하지 않는다. 주기는 15분이다(§17.5a 비용 추정).
  - 용량 상한은 §17.2 의 100 RRU/20 WRU 규칙을 따른다.
  - 경보 리소스: CloudWatch 로그 메트릭 필터 1개와 재시도 경보 알람 1개다. 재시도 규칙은 §17.2.c 표식 확정 규칙을 따른다.
  - 자동 발견은 후보만 찾는다. 판정에는 인덱스 결과를 쓰지 않는다. 각 후보마다 Grant에 revoked를 조건부 UpdateItem으로 멱등 확정하고(Grant가 없으면 정리만 한다), 토큰을 정리한 뒤 표식을 지운다. 연결 해제 사유 표식은 확정 조건에 §17.2.c 해제 범위를 넣으며, 범위 밖 Grant 는 Grant·토큰을 건드리지 않고 표식만 지운다(§17.2.c 표식 종료 기준 (1)).
- 승인 조건(MUST):
  - (a) GSI는 최종 일관성만 보장한다. 각 후보는 원본 표식을 ConsistentRead 로 다시 읽어 존재 여부와 `nextAt` 을 확인한다. Grant 확인은 조건부 UpdateItem(`revoked` 확정, 강한 일관성)으로 하며, `revoked` 가 아니라는 이유로 건너뛰지 않는다. 연결 해제 사유 표식에서 범위 조건으로 실패하면 ConsistentRead 로 범위 밖임을 확인한 경우에만 건너뛰고, 확인하지 못하면 보존한다.
  - (b) 중복·동시 실행에 대비한다. 모든 갱신은 멱등이고 조건부 UpdateItem 으로 쓴다. 조건 실패는 재조회 후 다시 판단한다. 조건 실패나 재확정 실패는 Grant를 ConsistentRead로 다시 읽어 판단하고, 확정이 아니거나 읽지 못하면 `ttl` 을 REMOVE 한다(보존 우선).
  - (c) Query 는 페이지네이션한다. 실행 1회당 처리 상한은 최대 50건과 실행 시간 상한 20초다. 실행 1회 안의 쓰기 속도 상한은 테이블 상한 20 WRU/s 의 절반 이하(10 WRU/s 이하)다. throttle 이 나면 남은 후보는 다음 실행으로 미룬다. 상한을 넘은 후보도 다음 실행으로 넘긴다.
  - (d) 폐기가 실패한 상태에서는 표식을 지우지 않는다. 표식 삭제는 토큰 정리가 끝난 뒤에만 한다. 예외: 연결 해제 사유 표식의 대상 Grant 가 범위 밖으로 확인되면 토큰 정리 없이 표식만 지운다(§17.2.c 표식 종료 기준 (1)).
  - (e) 5회 이상 실패하면 `revoke_retry_stuck` 경보 로그를 남긴다. 이 경보는 유지한다(§17.2.c 표식 확정 규칙).
  - (f) 예약 실행기 자체의 실패와 미실행을 감지한다. Lambda Errors 알람 1개와 "N시간 동안 실행 기록 없음"(Invocations 0) 알람 1개를 둔다. N의 값은 구현 PR 에서 정한다.
  - (g) 내부 예약 경로는 외부 HTTP 로 호출할 수 없다. 예약 이벤트는 HTTP 핸들러와 다른 진입 분기로 받고, 이벤트 출처(예약 이벤트 소스 필드)가 맞을 때만 그 분기를 탄다. Function URL 이나 API 경로로 이 분기에 도달해서는 안 된다(§17.7 T34).
  - (h) IAM 은 최소 권한이다. Scheduler 역할은 대상 Lambda 1개의 `lambda:InvokeFunction` 만 가진다. OAuth Lambda 에는 이 인덱스 `Query` 만 추가한다(§17.7 T35).
- 버리는 안:
  - Scan: 테이블 전체 순회 권한을 OAuth 역할에 준다. §17.4 와 같은 이유로 버린다.
  - 전용 테이블: 물리 리소스와 IAM 항목이 늘고 §17.0 의 리소스 4개 구성을 깬다.
- 숨은 비용: 표식 생성·갱신 때 sparse GSI 쓰기가 추가된다(§17.6 산식 적용). 표식 `ttl` 이 Grant `ttl` 보다 길어질 수 있다. 검증은 Grant 와 토큰 레코드로 하므로 판정에는 영향이 없다.

### 17.2.d 리소스 (d) `<env>-platform-snapshot-session-revocation`

| 항목 | 값 |
|---|---|
| 키 | PK `accountId`(S), SK `sid`(S) (§8.5) |
| 속성 | `revokedAt`(N), `serverRevokeState`(S, `PENDING` 또는 `DONE`), `pendingRevoke`(S, `PENDING` 일 때만 존재하는 sparse 속성), `doneAt`(N), `ttl`(N, `DONE` 일 때만) |
| GSI | `pending-revoke-index`: PK `pendingRevoke`(S), SK `revokedAt`(N), 투영 KEYS_ONLY. 희소 |
| TTL | `PENDING` 동안 `ttl` 을 두지 않는다(§8.5 MUST NOT). `DONE` 전환 시 `ttl = doneAt + 7일 + O-2` |

`serverRevokeState` 를 GSI 키로 직접 쓰지 않는 이유: `DONE` 항목도 인덱스에 들어가 희소 인덱스가 아니게 된다. 그래서 `pendingRevoke` 속성을 따로 둔다. `DONE` 으로 바꿀 때 `REMOVE pendingRevoke` 를 같은 `UpdateItem` 에 넣으면 항목이 인덱스에서 빠진다.

쓰기 규칙:
- 폐기 Lambda: 조건부 `UpdateItem`, 조건 `attribute_not_exists(serverRevokeState)`. 생성 시 `SET serverRevokeState = :pending, pendingRevoke = :pending, revokedAt = :now` 를 한 번에 쓴다. 생성 규칙에 `pendingRevoke` 를 넣어야 희소 GSI 에 들어간다. 이미 있으면 `ConditionalCheckFailed` 를 멱등 성공(200)으로 처리한다(§8.5, §9.6.4). `DONE` 을 `PENDING` 으로 되돌리지 않는다.
- Core(Identity): §9.6.5 4-1 의 2xx 이후 조건부 `UpdateItem`, 조건 `serverRevokeState = PENDING`. `DONE` 전환, `REMOVE pendingRevoke`, `ttl` 부여. 잔여 위험: IAM 은 조건 없는 `UpdateItem` 으로 Core 가 마커를 새로 만드는 것을 막지 못한다. 애플리케이션 조건과 T6 으로 확인한다.
- Core 는 마커를 새로 만들지 않는다(생성은 폐기 Lambda 만). 이 점은 M-5 와 함께 확인한다.

개정 명시(F2): 폐기 Lambda 의 IAM 속성 조건은 다음과 같다.

| 조건 키 | 값 | 이유 |
|---|---|---|
| `dynamodb:Attributes`(ForAllValues:StringEquals) | `accountId`, `sid`, `revokedAt`, `serverRevokeState`, `pendingRevoke` (`ttl` 제외) | 쓸 수 있는 속성을 고정하고 TTL 조작을 막는다 |
| `dynamodb:ReturnValues` | `NONE` | 응답으로 항목 내용을 읽지 못하게 한다 |

- §9.6.1 의 속성 목록에 `pendingRevoke` 를 추가했다(해소).
- §8.5 의 잔여 위험 문구와 §14.1 N7 은 이 조건에 맞춰 개정했다(해소).

잔여 위험: IAM 은 속성 **값** 조건을 강제하지 못한다. 침해된 폐기 Lambda 는 `serverRevokeState` 를 `DONE` 과 `PENDING` 사이에서 덮어쓸 수 있고, `REMOVE pendingRevoke` 로 재조정 경보 GSI 에서 항목을 숨길 수 있다. 폐기 자체(마커 존재 판정)는 풀리지 않는다(삭제 권한 없음). `ttl` 쓰기는 속성 조건으로 막는다. 이미 설정된 `ttl` 은 이 함수가 바꿀 수 없다. 이 잔여 위험은 §8.5·§14.1 N7 과 같다.

### 17.2.e 핸드오프와 OAuth 테이블의 물리 분리

§4.7 권한 조건에 따라 `identity-handoff` 는 `oauth-state` 와 다른 테이블이다. 분리할 수 없는 상황이 생기면 `dynamodb:LeadingKeys` 로 Core 쓰기를 핸드오프 키 형식으로만 제한한다. 이 경우에도 Core 의 `oauth-state` 권한은 0 이어야 한다(U-10 테스트 T3).

### 17.3 Role × Resource × Action 매트릭스

Action 은 내부 Item 기준이다. `TransactWriteItems` 는 포함된 각 항목의 Action 으로 검사된다.

> **[개정 RPL-446 / DEC-151 예정 · 발효(DEC-170, 2026-12-18)] Identity Lambda 역할(MINOR-4).** Identity Lambda 는 `oauth-state` 권한이 0이다(모든 Action, `Query` 포함). `identity` 테이블(계정·자격 증명·refresh family·`REVOKE_PENDING#`)과 `account-status` 는 `GetItem`(ConsistentRead)·`PutItem`(`attribute_not_exists`)·`UpdateItem`(조건부)·`ConditionCheckItem` 을 쓰며 `DeleteItem` 은 없다. `identity-handoff` 는 `PutItem`(`attribute_not_exists(nonceHash)`, login_bridge)만 쓴다. 운영자 도구는 Identity Lambda Use Case 호출만 하며 DynamoDB 직접 쓰기 권한이 없다. Consent·ClientEpoch·AuthTx 쓰기는 OAuth Lambda 단일이다(§10.2 개정).

| 역할 | 리소스 | 허용 Action | 금지·비고 |
|---|---|---|---|
| Core ECS Task Role | account-status | `GetItem`(ConsistentRead), `PutItem`(`attribute_not_exists`, 가입·재조정 행 생성), `UpdateItem`(차단·해제·자격 부여·회수·재조정·마커 단조 갱신, 조건부. §3.10) | `DeleteItem`, `Query`, `Scan` 금지. `ConditionCheckItem` 은 단일 `UpdateItem` 으로 충분하므로 주지 않는다 |
| Core ECS Task Role | identity-handoff | `PutItem`(`attribute_not_exists(nonceHash)`) | `GetItem`, `UpdateItem`, `DeleteItem`, `Query` 금지 |
| Core ECS Task Role | oauth-state | **없음(0)**. 모든 Action, 모든 인덱스의 `Query` 포함 | §4.7 권한. U-10 테스트 T3 |
| Core ECS Task Role | snapshot-session-revocation | `GetItem`(ConsistentRead, 발급 확인 §7.1 5), `UpdateItem`(`PENDING`→`DONE` 전환, 조건 `serverRevokeState = PENDING`), `Query` on `pending-revoke-index`(§8.5, 재조정 §9.6.5 4) | `PutItem`, `DeleteItem`, `Scan`, 테이블 `Query` 금지. 잔여 위험: 조건 없는 `UpdateItem` 으로 Core 가 마커를 만드는 것은 IAM 이 막지 못한다 |
| OAuth Lambda | account-status | `GetItem`(ConsistentRead, `/authorize`·code 교환·AS 세션 확인 §10.2, §3.7, `devAiAccess` 판정 §3.10), `ConditionCheckItem`(Grant 발급 트랜잭션에서 `mcpRevokedAfter` 를 확인하는 데만, 부록 P.6) | 모든 쓰기 금지(`ACTIVE`·`GRANTED` 쓰기 경로는 Core 전용, §3.5·§3.10) |
| OAuth Lambda | identity-handoff | `UpdateItem`(소비, 조건부) | `PutItem`(쓰기는 Core), `GetItem`, `DeleteItem`, `Query` 금지 |
| OAuth Lambda | oauth-state | `GetItem`(ConsistentRead. 발급과 새 동의 전에 읽는 발급 이력 `GrantHistory#` 포함, DEC-183), `PutItem`(토큰·code·session·interaction. Grant 는 `attribute_not_exists(revoked)` 조건. **Consent 기록에는 PutItem 을 주지 않는다**, DEC-141), `UpdateItem`(`consumed` 표시, Grant `revoked` 표시, **Consent 기록의 조건부 UpdateItem 만(동의 기록 §10.2 (f), 연결 해제 `disconnectedAt` §10.2 (h))**, DEC-141, Grant 발급 이력 `GrantHistory#` 조건부 쓰기, DEC-183), `DeleteItem`(토큰 레코드 정리. Grant 와 발급 이력 삭제는 구현에서 금지. **Consent 기록 삭제 금지**, DEC-141), `ConditionCheckItem`(grant 미폐기 확인과 Grant 발급 시 Consent 동의 유효성·결합 확인(§10.2.a S3), 발급 이력의 존재·부재 확인(DEC-183), 트랜잭션 내), `Query` on `grantId-index`·`uid-index`·`userCode-index`·`revoke-retry-index`(승인 2026-12-10, §17.2.c.1) | `Scan` 금지. 인덱스 `Query` 결과는 판정에 쓰지 않는다. `DeleteItem` 권한은 테이블 단위라 IAM 으로 Grant 삭제를 막지 못한다(잔여 위험, M-2). Consent 의 PutItem·DeleteItem·조건 없는 UpdateItem 금지는 애플리케이션 계약과 코드 검사·T8 로 검증하며, IAM 은 이를 강제하지 못한다(잔여 위험, DEC-141) |
| OAuth Lambda | snapshot-session-revocation | 없음 | 폐기 마커는 OAuth 가 다루지 않는다 |
| MCP 리소스 Lambda | account-status | `GetItem`(ConsistentRead, `accountStatus`·`devAiAccess`·`mcpRevokedAfter` 판정 §3.10) | 쓰기·`Query`·`Scan` 금지 |
| MCP 리소스 Lambda | oauth-state | `GetItem`(ConsistentRead, `AccessToken#`·`Grant#` 키만 사용) | 쓰기·`Query`·`Scan` 금지. 검증은 인덱스를 쓰지 않는다(§4.7) |
| MCP 리소스 Lambda | 문서 허브 Lambda 의 `mcp` 별칭 1개. **제안 · 발효 전 · 기본 꺼짐(RPL-633)** | `lambda:InvokeFunction` 1개(리소스는 별칭 ARN 하나) | 웹용 진입점, 별칭 없는 함수, 다른 별칭과 버전, 그 밖의 함수와 Action 금지. 문서 허브 표에 직접 접근 금지 |
| MCP 리소스 Lambda | 그 밖의 리소스 | 없음 | |
| 폐기 Lambda | snapshot-session-revocation | `UpdateItem`(조건 `attribute_not_exists(serverRevokeState)`, 속성·ReturnValues 조건 §17.2.d) **하나뿐** | `GetItem`, `Query`, `Scan`, `DeleteItem` 금지(§9.6.1). `ttl` 쓰기 금지. 다른 테이블 모두 금지. `kms:Sign` 금지(§9.6.1) |
| Snapshot 읽기 Lambda | account-status | `GetItem`(ConsistentRead). `dynamodb:Attributes` Null 가드(Null=false)와 허용 속성 `accountId`·`revokedAfter`(platform-infra PR 59 F2, M-19)를 **MUST** 로 권고(N2) | 쓰기·`Query`·`Scan` 금지. `kms:Sign` 금지(§7.1, §11). `GetItem` 은 `ProjectionExpression` 필수(§7.5 3단계) |
| Snapshot 읽기 Lambda | snapshot-session-revocation | `GetItem`(ConsistentRead) | 쓰기·`Query` 금지 |
| Snapshot 읽기 Lambda | oauth-state, identity-handoff | 없음 | |
| Scheduler 역할(예약 실행, §17.2.c.1 h) | OAuth Lambda 1개 | `lambda:InvokeFunction` 1개(대상 Lambda 1개) | 그 밖의 대상·Action 금지. DynamoDB 권한 없음 |

매트릭스 검증 메모:
- 쓰기 권한이 있는 역할은 Core, OAuth Lambda, 폐기 Lambda 셋뿐이다. 각 쓰기는 §3.5·§4.7·§9.6.1·§10.3 에서 정한 주체와 같다.
- [제안 · 발효 전 · 기본 꺼짐 · RPL-633] 문서 허브 행이 발효하기 전에는 MCP 리소스 Lambda 에 호출 권한이 없다. 발효해도 이 역할에 DynamoDB 쓰기 권한은 생기지 않는다. 문서 저장은 허브 함수가 자기 역할로 한다. 허브가 받는 동작은 문서 허브 계약 §9.2 의 여섯 개로 제한한다.
- 폐기 Lambda 가 계정 마커(`account-status`)에 쓸 수 없고 제품 세션·MCP grant 를 건드릴 수 없다는 §9.6.1 조건을 매트릭스가 만족한다.
- `identity-handoff` 는 Core 가 쓰고 OAuth 가 소비한다. 서로 상대의 다른 Action 을 갖지 않는다(§10.3 권한 행).

### 17.4 Core 의 PENDING 희소 GSI Query 포함 여부

- 포함한다. 근거는 §8.5(Core 역할은 이 GSI 에 `Query` 만 갖는다. U-10 Gate 에 포함)과 §9.6.5 4(Identity 는 기동·Wake 시와 주기적 재조정에서 `PENDING` 마커를 찾아 **상태 확인과 경보만** 한다).
- 재조정이 제품 세션을 지우지 않는다는 제한은 IAM 이 아니라 Core 코드가 지킨다. 이 권한이 있어도 제품 refresh 세션 삭제는 §9.2 인증 호출에서만 일어난다(§9.6.5 4-1).
- 대안(Scan)은 채택하지 않는다. 테이블 전체 순회 권한을 Core 에 주게 된다.

### 17.5 암호화·백업·용량 제안

- 암호화: AWS 소유 키. 추가 KMS 키 없음(DEC-117). 키 정책 작업과 `kms:Decrypt` 권한이 추가로 생기지 않는다. 숨은 비용: 키를 고객이 통제하지 못한다. 키 통제 요구가 생기면 DEC-117 을 다시 연다.
- PITR 제안:
  - `account-status`, `snapshot-session-revocation`, `oauth-state`: 켠다. 계정 상태와 폐기 마커를 잃으면 폐기된 토큰이 살아난다.
  - `identity-handoff`: 끈다(§17.2.b).
  - 숨은 위험: 복원하면 과거 시점의 `revokedAfter`·`mcpRevokedAfter`·`revoked` 가 되돌아간다. 복원 뒤에는 Aurora 계정 상태 기준 재조정(§3.6)과 `RevokeRetry` 재처리를 반드시 돌린다. N.5 의 삭제 재적용을 마치기 전에는 트래픽을 열지 않는다. 이 절차는 M-13 에 미결로 둔다.
- 처리량 상한(On-demand `MaxRead/WriteRequestUnits`): Owner 방향(M-14, 2026-12-10)으로 On-demand 를 유지하고 테이블별 최대 처리량을 설정한다. 초기 후보는 읽기 100 RRU/s, 쓰기 20 WRU/s 이며 최종값은 platform-infra #56 에서 정한다. 초과하면 throttle 이 나므로 MCP·Snapshot 경로는 503 으로 실패를 닫는다(fail-closed). 클라이언트 재시도는 backoff 로 제한한다.
  - 처리량 값의 근거: 위 Owner 방향과 platform-infra #56 실측으로 정한다.
  - 트레이드오프: 상한을 낮추면 폭주 비용은 줄지만, 상한을 넘는 정상 요청이 503 으로 막힌다. MCP 경로에서는 이것이 곧 장애다.
  - 상한이 GSI 쓰기에도 적용되는지는 확인이 필요하다(M-14).

### 17.5a 예약 실행 주기와 Beta 비용 추정 (승인분, 단가 미확정)

- 주기: 15분(§17.2.c.1). 월 실행 수 = 60 ÷ 15 × 24 × 30 = 2,880회(30일 가정).
- 가정(Beta 규모, 실측 없음): 실행 1회당 Query 1페이지. 월 후보 수 C, 표식당 토큰 레코드 수 T(기본 2: access·refresh). 실행 1회당 Lambda 0.5초, 메모리 0.5 GB. 표식 생성·삭제마다 GSI 반영 쓰기 2회, 재시도 갱신 1회.
- 식:
  - Scheduler 호출 = 2,880 × P_sched
  - Lambda = 2,880 × P_req + (2,880 × 0.5초 × 0.5 GB) × P_GBs (기저 720 GB·초/월). 최악 = 2,880 × 20초 × 0.5 GB = 28,800 GB·초/월(실행 시간 상한 20초 가정)
  - DynamoDB 읽기 = 2,880 × 1 RRU + C × (2 + 0.5) RRU (기저 C = 0이면 2,880 RRU/월). 0.5 RRU 는 후보별 `grantId-index` Query 1회(최종 일관성, 4KB 이하 가정)다
  - DynamoDB 쓰기 = C × (T + 2) WRU + M × 2 WRU(GSI 반영) + R × 1 WRU(재시도 갱신). M은 월 표식 수, R은 월 재시도 갱신 수
  - 저장 = 표식 수 × 표식 크기 + GSI KEYS_ONLY 항목 저장(기저 0)
  - CloudWatch = 알람 3개 × P_alarm + 로그 메트릭 필터 1개 + 로그 수집량 × P_log
  - 합계 = Scheduler + Lambda + DynamoDB(읽기·쓰기·저장) + CloudWatch
- 단가: P_sched, P_req, P_GBs, RRU·WRU 단가, P_alarm, P_log 는 서울 리전 공개 단가 기준이며 미확정이다(NOT_RUN). 금액은 이 절에 쓰지 않는다.
- 상한 계산(실행당 50건 상한 가정): 최악 월 RRU = 2,880 × 1 + 2,880 × 50 × 2.5 = 362,880(평균 0.14 RRU/s). 최악 월 WRU = 2,880 × 50 × (T + 2) = 576,000(T = 2, 평균 0.22 WRU/s). 두 값 모두 테이블 상한(100 RRU/s, 20 WRU/s)보다 낮다. 실제 후보 수는 DEV 실측 전 NOT_RUN 이다.
- 자체 속도 상한(애플리케이션): 실행 1회 쓰기는 10 WRU/s 이하다(§17.2.c.1 c). 실행 1회 순간 최대 = 10 WRU/s × 20초 = 200 WRU. 50건 × (T + 2) = 200 WRU 와 맞다.
- DynamoDB throttle(테이블 상한): 테이블 상한 20 WRU/s 를 넘으면 throttle 이 나고 남은 후보는 다음 실행으로 미룬다(§17.2.c.1 c). 자체 상한이 테이블 상한의 절반이므로 정상 실행에서는 throttle 이 나지 않아야 한다.

### 17.6 DEV 예상 비용 산식 (가격 판단 아님)

단가는 리전·날짜에 따라 달라서 이 문서에 숫자를 적지 않는다. 확인 전까지 단가는 NOT_RUN(미확인)이다.

변수:
- `RRU(항목 크기)` = 강한 일관성 읽기 1회의 읽기 단위 = `ceil(항목 크기 / 4KB)`
- `WRU(항목 크기)` = 쓰기 1회의 쓰기 단위 = `ceil(항목 크기 / 1KB)`
- 트랜잭션 쓰기 = 항목별 WRU 의 2배(`TransactWriteItems`)
- GSI 쓰기 = 인덱싱된 속성이 바뀔 때 인덱스마다 WRU 추가(희소 인덱스는 해당 항목에서만)
- TTL 삭제 = 쓰기 단위 과금 없음(확인 필요)
- 단가: `P_R`(백만 RRU), `P_W`(백만 WRU), `P_S`(GB·월 저장), `P_PITR`(GB·월, PITR 켠 테이블만)

월 비용 산식:

```
월 읽기 비용  = Σ(리소스별 월 읽기 호출수 × 호출당 RRU) × P_R / 1,000,000
월 쓰기 비용  = Σ(리소스별 월 쓰기 호출수 × 호출당 WRU, 트랜잭션은 2배, GSI 포함) × P_W / 1,000,000
저장 비용     = 저장 GB × P_S + (PITR 켠 테이블의 저장 GB × P_PITR)
합계          = 월 읽기 비용 + 월 쓰기 비용 + 저장 비용
```

호출당 단위(설계 기준, 항목 크기 1KB 이하 가정):

| 흐름 | 읽기 호출당 | 쓰기 호출당 | 비고 |
|---|---|---|---|
| MCP 요청 1회 검증(§4.7 3단계) | 3 RRU(토큰·Grant·account-status 각 1) | 0 | 요청마다 3회. 캐시 금지 |
| MCP refresh 1회(§4.3 트랜잭션) | Grant·토큰 조회 약 2 RRU | 트랜잭션 3항목(소비 Update, 새 토큰 Put, grant ConditionCheck)의 WRU 합 × 2 | 실제 항목 크기 실측 필요 |
| 로그인 핸드오프 1회 | 0 | Put 1 WRU + 소비 Update 1 WRU | 60초 보존 |
| Snapshot 발급 1회(§7.1 5) | 2 RRU(세션 마커 + account-status) | 0 | |
| Snapshot 읽기 1회(§7.5) | 2 RRU | 0 | |
| 세션 폐기 1회(§9.6) | 0 | 1 WRU(UpdateItem) | 멱등 재호출도 1회 과금 |
| 계정 차단 1회 | 0 | 1 WRU(account-status 단일 UpdateItem) | |

입력 변수: 월 MCP 요청 수, 월 refresh 수, 월 로그인 수, 활성 계정 수, 저장량. 이 값들은 DEV 실측이 없어 NOT_RUN 이다.

### 17.7 U-10 실제 허용·거부 테스트 조건 (NOT_RUN, 실행 전)

허용은 성공 응답, 거부는 `AccessDeniedException` 을 기대한다. 실행 결과는 U-10 증거로 기록한다.

| # | 주체 | 조건 | 기대 |
|---|---|---|---|
| T1 | Core | account-status 에 `GetItem`·`PutItem`(조건부)·`UpdateItem`(조건부) 실행 | 허용. 실제 연결 성공(U-10 (1)) |
| T2 | Core | identity-handoff 에 `PutItem`(조건부) 실행 | 허용 |
| T3 | Core | oauth-state 에 `GetItem`(`AccessToken#`, `Grant#`), `PutItem`, `UpdateItem`, `DeleteItem`, `ConditionCheckItem`, `Query`(`grantId-index`), `Scan`, `BatchGetItem`·`BatchWriteItem`, `ExecuteStatement`(PartiQL) 실행 | 전부 거부 |
| T4 | Core | identity-handoff 에 `GetItem`, `UpdateItem`, `DeleteItem`, `Query` 실행 | 전부 거부 |
| T5 | Core | snapshot-session-revocation 에 `GetItem`, `UpdateItem`(조건 `PENDING`→`DONE`), `Query` on `pending-revoke-index` | 허용 |
| T6 | Core | snapshot-session-revocation 에 `PutItem`, `DeleteItem`, 테이블 `Query`·`Scan`, 조건 없는 `UpdateItem` 으로 마커 새로 만들기 | 앞 4개는 거부. 조건 없는 생성은 IAM 이 막지 못함(잔여 위험, 애플리케이션 조건으로 확인) |
| T7 | Core | account-status 에 `DeleteItem`, `Query`, `Scan` | 거부 |
| T8 | OAuth | identity-handoff 에 `UpdateItem`(조건부 소비, `ReturnValues=ALL_NEW`) | 허용. 같은 nonce 재소비는 조건 실패. purpose 교차 consume 거부와 해제 재시도 시험은 §10.2.b (아)~(타). `GetItem` 거부 상태에서 응답의 `accountId` 반환 여부는 UNKNOWN(확인 대상) |
| T9 | OAuth | identity-handoff 에 `PutItem` | 거부 |
| T10 | OAuth | account-status 에 `GetItem` 허용, `PutItem`·`UpdateItem` 거부 | 허용·거부 각각 확인 |
| T11 | OAuth | oauth-state `TransactWriteItems`(Update 소비 + Put 토큰 + ConditionCheck grant) | 허용. 각 항목 Action 이 검사되는지 확인 |
| T12 | OAuth | oauth-state 에 `Query` on `grantId-index`, `revoke-retry-index`(승인 2026-12-10) | 허용 |
| T13 | OAuth | snapshot-session-revocation 모든 Action | 거부 |
| T14 | MCP 리소스 | oauth-state `GetItem`, account-status `GetItem`(ConsistentRead) | 허용 |
| T15 | MCP 리소스 | 모든 테이블의 `PutItem`·`UpdateItem`·`DeleteItem`·`Query`·`Scan` | 거부 |
| T16 | 폐기 | snapshot-session-revocation `UpdateItem`(조건부) | 허용 |
| T17 | 폐기 | snapshot-session-revocation 에 `GetItem`, `Query`, `Scan`, `DeleteItem`, `ttl` 을 쓰는 `UpdateItem`, `ReturnValues` 가 `NONE` 이 아닌 `UpdateItem`, 다른 3개 리소스 모든 Action | 거부 |
| T18 | Snapshot 읽기 | `ProjectionExpression=revokedAfter` 를 지정한 account-status `GetItem`, snapshot-session-revocation `GetItem`(ConsistentRead) | 허용 |
| T19 | Snapshot 읽기 | 쓰기 Action 전부, `Query`, `Scan` | 거부 |
| T20 | 기능 | 폐기 Lambda 같은 `(accountId, sid)` 중복 호출 | 200 멱등. `DONE` 항목이 `PENDING` 으로 바뀌지 않음 |
| T21 | 기능 | 차단 전이 단일 `UpdateItem` 실패 | 전체 실패. Aurora 미커밋(§3.5) |
| T22 | 기능 | 로그아웃 마커 단독 갱신에서 조건 실패(기존 값 ≥ 목표) | 성공 처리. 값이 줄지 않음 |
| T23 | 데이터 | 모든 토큰 레코드 덤프 | 원문 access·refresh·code 없음. `jti` 원문 없음(§4.7, U-12) |
| T24 | 데이터 | 해시 모델 레코드에 `uid`·`userCode` 없음 | 없음 |
| T25 | 판정 | 검증 경로에서 GSI 미사용 | 검증 로그에 `Query` 없음 |
| T26 | 판정 | 판정용 조회 전부 ConsistentRead | 모든 판정용 조회가 강한 일관성 |
| T27 | 응답 | 조회 실패·권한 실패 응답 | 조회 실패는 503, 검증 실패는 401 로 구분 |
| T28 | 기능 | 차단 전이 단일 `UpdateItem` 의 `version` 또는 마커 조건 실패 | 조건 실패를 성공으로 보지 않음. 재조회 후 재계산·재시도. 재시도 중 마커 값이 줄지 않음 |
| T29 | 기능 | 로그아웃 마커 갱신 직후 같은 `accountId` 의 차단 전이 실행 | 두 마커 모두 목표 이상. 차단 실패 시 전체 실패(Aurora 미커밋). 로그아웃으로 쓴 마커가 차단 뒤에도 줄지 않음 |
| T30 | 데이터 | 폐기 Lambda 가 만든 항목 중 `pendingRevoke` 가 없는 항목 수 | 0건 |
| T31 | 기능 | Snapshot 읽기 Lambda 의 `account-status` `GetItem` 을 `ProjectionExpression` 없이 실행 | 거부. 실제 동작은 NOT_RUN(§7.5 구현 요구) |
| T32 | 기능 | OAuth Lambda 의 `revoke-retry-index` `Query` 와 `Scan` 실행 | `Query` 허용, `Scan` 거부. 인프라 적용 시 확인(M-20) |
| T33 | 데이터 | `RevokeRetry` 표식 항목 전체 | `grantId` 속성 없음. `retryGrantId` 만 있음. 폐기 확정 전 표식에 `ttl` 없음 |
| T34 | 기능 | 예약 실행기 호출 분기에 Function URL 또는 API 경로로 도달 | 도달 불가. 외부 HTTP 요청은 예약 분기에 들어가지 않는다(§17.2.c.1 g). 실제 동작은 NOT_RUN |
| T35 | 기능 | Scheduler 역할로 대상 Lambda 외 함수 호출, 또는 대상 Lambda 의 `lambda:InvokeFunction` 외 Action | 거부(§17.2.c.1 h). 실제 동작은 NOT_RUN |

NOT_RUN 사유: 이 PR 은 계약 문서 정합화다. AWS 리소스와 IAM 정책은 만들지 않았다. 모든 테스트 T1–T35 은 U-10 실행 시점까지 NOT_RUN 이다.

### 17.7.a U-10 4단 분할과 시험 담당 (DEC-129–137 채택 반영, 2026-12-11, 효력 있음)

> 상태: DEC-129–137 채택 반영(2026-12-11), 효력 있음. 결정 기록은 decision-log 에 있다. 이 절의 표는 채택 결정의 사본이며, 충돌 시 §17.7.b 정본을 따른다.
> 원칙: 바뀌는 것은 **시점과 담당**뿐이다. §10.3·§12·§13.4·§17.7 의 기존 MUST 는 지우거나 약하게 바꾸지 않는다(대조표 참고). 전체 U-10 검증 의무 T1–T35 는 삭제하거나 면제하지 않는다. 담당은 Core·OAuth·Snapshot 으로 나누며, T20–T30 전체를 한 구현 PR(예: platform-services#94)에 종속시키지 않는다.

**① U-10 조건의 4단 (요약. 정본: §17.7.b A절)**

| 단 | 이름 | 통과 조건 | 이 단이 막는 대상 |
|---|---|---|---|
| ① | 구현 착수 | 시험 계획 확정, 담당 Lane 배정, §17.7 기대값과 대조 완료 | 구현 시작의 전제. 코드 작성은 기능 OFF 상태에서 허용된다(DEC-129) |
| ② | Source Merge | 아래 표의 ② 시험 PASS. 기능 OFF 유지로 병합 | 코드 병합 |
| ③ | DEV 통합 검증 | 아래 표의 ③ 시험 PASS, U-10 (1)(2) 증거 기록. 기능 OFF 유지, ③은 DEV 실연결 시험(IAM·연결·DEV 데이터·로그 확인)만 하고 외부 클라이언트는 활성화하지 않는다 | 실제 DEV 연결과 권한 증거 |
| ④ | 실제 인증 활성화 | ④a 제한 활성화: T1–T68 전부 PASS, D-D 확정, createHandoff GRANTED 확인(MUST), G-1–G-5 종결, Owner 승인. GRANTED 는 내부 계정에만 부여. ④b 외부 개방: L-3 PASS 후 Owner 승인. 정본 §17.7.b A절과 E절(노출 차단) | Identity Bridge·MCP 인증 활성화(§3.10, §10.2) |

- ④ 활성화는 T1–T35와 T36–T68 전부를 요구한다. 일부 PASS 로 활성화하지 않는다.
- §12 문구는 DEC-129 로 개정됐다(통과 전 실제 인증 활성화 미착수, 기능 OFF 구현 허용). ②의 코드 병합은 기능 OFF 상태에서 허용된다. 단 이것은 구현 위임 승인(DEC-129 기능 OFF 구현 승인)에 따른 것이며, Source Merge 승인과 별개다. DEC-129 는 개별 병합 승인이 아니다.

**② 시험 담당 배정 (사본. 정본: §17.7.b C절 표 C, 불일치 시 표 C 우선)**

| 시험 | 담당 | 단계 | 내용 (§17.7 기대값 요약) |
|---|---|---|---|
| T1 | Core | ③ | account-status GetItem·PutItem(조건부)·UpdateItem(조건부) 허용, 실제 연결 성공(U-10 (1)) |
| T2 | Core | ③ | identity-handoff PutItem(조건부) 허용 |
| T3 | Core | ③ | oauth-state 의 GetItem(AccessToken#·Grant#)·PutItem·UpdateItem·DeleteItem·ConditionCheckItem·Query(grantId-index)·Scan·BatchGet/WriteItem·ExecuteStatement 전부 거부 |
| T4 | Core | ③ | identity-handoff GetItem·UpdateItem·DeleteItem·Query 거부 |
| T5 | Core | ③ | snapshot-session-revocation GetItem·UpdateItem(PENDING→DONE 조건)·Query(pending-revoke-index) 허용 |
| T6 | Core | ③ | snapshot-session-revocation PutItem·DeleteItem·Query·Scan·조건 없는 UpdateItem 거부. 조건 없는 생성은 IAM 이 못 막으므로 애플리케이션 조건 확인도 ③에서 수행(표 C 우선) |
| T7 | Core | ③ | account-status DeleteItem·Query·Scan 거부 |
| T8 | OAuth | ③ | identity-handoff UpdateItem(조건부 소비, ReturnValues=ALL_NEW) 허용, 재소비는 조건 실패. GetItem 거부 상태의 accountId 반환 여부는 UNKNOWN. consentedAt·clientId 도 ALL_NEW 로 읽는다(DEC-131). clientId 불일치 거부 시험을 T8 에 확장한다. 해제 Handoff 시험 (아)~(타)(purpose 교차 거부, 1회용·TTL, 같은 `disconnectKey` 재시도 시 기존 `:d`·폐기 범위 유지, 재동의 뒤 새 Grant 보호, 요청 본문 값 무시)을 T8 에 확장한다(§10.2.b, 시험 방식은 시드 데이터). 동의 유효성 시험(재사용 상한 8시간, 만료 동의 인가 거부, 연결 해제 후 재사용 불가, 기록 보관 TTL 미사용, Consent 삭제 거부, Consent PutItem 거부, 연결 해제 tombstone 뒤 늦은 최초 동의 거부(조건 실패 시 grant 미발급), `consentedAt` 없는 tombstone 을 유효 동의로 보지 않음)도 T8 에 확장한다(DEC-138–141). RPL-447 외부 검수 확장(MAJOR-01~03, MINOR-01): (가) 최초 동의, 기존 동의 갱신, tombstone 이후 재동의 각각에서 `ttl = consentedAt + 8시간 + 90일 + 10초` 와 `disconnectedAt` 보존을 확인한다. (나) 해제 시 기존 레코드 `ttl` 이 `max(기존 ttl, t + 80초 + W_max)` 가 됨((h1)·(h2) 각각, 줄지 않음), 레코드가 없으면 tombstone `ttl = t + 8시간 + 90일 + 10초`((h3)), 분기 사이에 Consent 기록이 끼어들어도 결과가 max 임을 확인한다. 해제 전 `consentedAt` 의 동의를 신선도 검사 뒤 지연시켜(SDK 재시도·타임아웃 뒤 적용 포함) 마커가 있는 상태에서 적용하면 거부한다. 연속 해제: 저장 마커보다 큰 `:d` 의 해제는 마커를 그 값으로 올리고, 저장 마커 이하인 `:d` 의 해제(같은 값·시계 역전 포함)는 조건 실패를 마커 단계 멱등 성공으로 처리하며 마커가 줄지 않는다(해제 전체 성공은 Family 폐기 완료까지). 재동의 `ttl` 이 `t + 80초 + W_max` 보다 큼을 확인한다(P1 상한 전제). (다) 경계값: O-2 는 저장된 `disconnectedAt`(= 해제 시각 + O-2)에 이미 들어 있으므로 다시 더하지 않는다. `:new = 저장 disconnectedAt` 거부, `+1초` 수락. `now − :new = 70초` 거부, `69초` 수락. (라) 시계 오차(δ ≤ O-2): Core 시계가 O-2 빠른 해제 전 동의(`consentedAt ≤ t + O-2`) 거부. 해제 후 동의는 찍힌 `consentedAt > t + O-2` 일 때만 수락하고, Core 시계가 느려 `consentedAt ≤ t + O-2` 이면 실제 실패(새 `/authorize` 로 재시도). OAuth 시계를 되돌린 해제는 마커를 줄이지 않는다. 한 서버 시계 역행·요청 내 불연속·판독기 오류면 Consent 기록·해제 마커 기록·동의 판정을 거부한다((k)). consume 이 consentedAt 을 덮어쓰지 않음과 Core 확정 시각의 δ 검증은 §10.2 (k) 시험 T8 이다. 동기화 상태를 직접 관측할 수 없다는 사실만으로는 거부하지 않는다(거부 조건 아님, P2 Gate 소관). (바) 조건 실패·타임아웃 재조회: `consentRef` 일치 시 멱등 성공, 불일치·읽기 실패 시 실제 실패(grant 미발급). 해제 직후(`:new ≤ t + O-2`) 재동의는 실제 실패이고 새 `/authorize` 로 재시도한다. 실제 δ(Core·OAuth 시계 차이)와 쓰기 지연 W 측정값을 ④a 증거로 남긴다. (사) 해제와 Grant 발급 경쟁: 마커 뒤 grant 트랜잭션은 Consent ConditionCheck 실패, 재동의 뒤 이전 인가 요청(`consentRef`·`consentedAt` 불일치)의 grant 트랜잭션 실패, 이전 해제의 `RevokeRetry`(`retryReason = disconnect`) 가 `consentedAt > :d` Grant 를 폐기하지 않음, `consentedAt = :d`(경계값) Grant 는 폐기함, 범위 밖 Grant 만 남은 표식은 Grant 와 그 access·refresh·code 토큰을 그대로 둔 채(정리 없음) 표식만 지워짐, 논리적 폐기 확인 뒤 토큰 정리만 남은 상태의 재동의 허용, 표식 부재만으로 완료 판정하지 않음, 범위 필드 누락 표식은 폐기·삭제 없이 보존됨, 재사용 탐지 사유 표식은 범위 제한 없이 폐기함, Grant 발급 시 `consentRef`·`consentedAt` 누락이면 거부, 부분 실패(마커 뒤 열거·표식 기록 전 종료) 시 해제 미성공 반환과 `disconnectKey` 외부 재전송(내부 복구는 `disconnectId`)으로 같은 `:d` 복구, 같은 키로 최초 확정 동시 시도 시 정확히 하나만 확정되고 패자는 확정 `:d` 사용, 매핑이 사라진 뒤 옛 키 재전송은 신규 해제가 아니라 거부, 마커와 식별(`disconnectId`·`:d`)이 한 UpdateItem 으로 함께 기록되고 매핑 미확정이면 성공 미반환, 재동의로 Family B 생성 뒤 옛 해제(`disconnectKey` A) 재전송 시 B 보존, 최초 해제 응답 전체 유실 → 재동의 → 같은 `disconnectKey` 재전송 시 B 보존, `disconnectKey` 없는 UI 해제 거부, 다른 계정·client 범위의 키 거부, 동시 요청·마지막 ID 교체 뒤에도 새 해제로 바뀌지 않음, `/revoke` 는 제시 RT 가 속한 사슬만 폐기(§10.2.d)·동의 불변·다른 사슬과 Family 폐기 없음, 알 수 없거나 범위가 다른 `disconnectId` 거부, TTL 시계가 `ε_ttl` 앞서도 마커가 지연 동의 커밋 전에 지워지지 않음, `consentedAt` 없는 Grant 가 폐기 완료 확인에 포함됨, Family 폐기 완료 전 재동의 거부, Family 폐기 미완료 또는 부분 실패 시 해제 성공 미반환과 `RevokeRetry` 생성(§10.2.a). (마) Consent PutItem·DeleteItem·조건 없는 UpdateItem 거부(코드 검사, IAM 잔여 위험 명시) |
| T9 | OAuth | ③ | identity-handoff PutItem 거부 |
| T10 | OAuth | ③ | account-status GetItem 허용, PutItem·UpdateItem 거부 |
| T11 | OAuth | ③ | oauth-state TransactWriteItems(Update 소비 + Put 토큰 + ConditionCheck grant) 허용, 항목별 Action 검사 |
| T12 | OAuth | ③ | oauth-state Query(grantId-index, revoke-retry-index) 허용. 선행: platform-infra #64 의 revoke-retry-index 실제 적용 |
| T13 | OAuth | ③ | snapshot-session-revocation 모든 Action 거부 |
| T14 | MCP 리소스 | ③ | oauth-state GetItem, account-status GetItem(ConsistentRead) 허용 |
| T15 | MCP 리소스 | ③ | 모든 테이블의 PutItem·UpdateItem·DeleteItem·Query·Scan 거부 |
| T16 | Snapshot 폐기 | ③ | snapshot-session-revocation UpdateItem(조건부) 허용 |
| T17 | Snapshot 폐기 | ③ | GetItem·Query·Scan·DeleteItem·ttl 을 쓰는 UpdateItem·ReturnValues 가 NONE 이 아닌 UpdateItem·다른 3개 리소스의 모든 Action 거부 |
| T18 | Snapshot 읽기 | ③ | ProjectionExpression=revokedAfter 를 지정한 account-status GetItem, snapshot-session-revocation GetItem(ConsistentRead) 허용 |
| T19 | Snapshot 읽기 | ③ | 쓰기 Action 전부, Query, Scan 거부 |
| T20 | Snapshot 폐기 | ② | (accountId, sid) 중복 호출 200 멱등. DONE 항목이 PENDING 으로 바뀌지 않음 |
| T21 | Core | ② | 차단 전이 단일 UpdateItem 실패 시 전체 실패, Aurora 미커밋(§3.5) |
| T22 | Core | ② | 로그아웃 마커 단독 갱신의 조건 실패(기존 값 ≥ 목표) 는 성공 처리, 값이 줄지 않음. account-status 쓰기 주체는 §17.3 에 따라 Core 전용(표 C 우선, D-H). M-4가 계정 단위로 확정되는 조건에서 Core |
| T23 | OAuth | ② ③ | 모든 토큰 레코드 덤프에 원문 access·refresh·code 없음, jti 원문 없음(§4.7, U-12). ③ 은 DEV 덤프로 확인 |
| T24 | OAuth | ② | 해시 모델 레코드에 uid·userCode 없음 |
| T25 | OAuth·MCP 리소스 | ② ③ | 검증 경로에서 GSI 미사용(검증 로그에 Query 없음). ③ 은 DEV 로그로 확인 |
| T26 | MCP 리소스·OAuth | ② | 판정용 조회 전부 ConsistentRead |
| T27 | Snapshot 읽기·MCP 리소스 | ② | 조회 실패는 503, 검증 실패는 401 로 구분 |
| T28 | Core | ② | 차단 전이 단일 UpdateItem 의 version 또는 마커 조건 실패를 성공으로 보지 않음. 재조회 후 재계산·재시도, 마커가 줄지 않음 |
| T29 | Core | ② | 로그아웃 마커 직후 차단 전이 → 두 마커 모두 목표 이상, 차단 실패 시 전체 실패(Aurora 미커밋) |
| T30 | Snapshot 폐기 | ③ | 폐기 Lambda 가 만든 항목 중 pendingRevoke 없는 항목 0건(DEV 데이터) |
| T31 | Snapshot 읽기 | ② ③ | ProjectionExpression 없는 account-status GetItem 거부. ② 는 코드 구현(§7.5), ③ 은 IAM 실측. 실제 동작은 NOT_RUN |
| T32 | OAuth | ③ | revoke-retry-index Query 허용, Scan 거부(M-20). 인프라 적용 후 확인. 선행: platform-infra #64 |
| T33 | OAuth | ② ③ | RevokeRetry 표식: grantId 속성 없음, retryGrantId 만 있음, 폐기 확정 전 ttl 없음. ③ 은 DEV 데이터로 확인 |
| T34 | OAuth | ③ | 예약 실행기 호출 분기에 Function URL 또는 API 경로로 도달 불가(§17.2.c.1 g). 실제 동작은 NOT_RUN |
| T35 | OAuth·인프라 | ③ | Scheduler 역할로 대상 외 함수 호출, 또는 InvokeFunction 외 Action 거부(§17.2.c.1 h). 실제 동작은 NOT_RUN |

- 담당 범위: T1–T19 는 Core·OAuth·MCP 리소스·Snapshot 역할별 IAM 시험이다. T20–T30 은 기능·데이터 시험으로 담당을 시험마다 나눴다. T31 은 Snapshot 조회 제한이고, T32–T35 는 M-20 예약 실행기(OAuth Lambda) 경로다. 주 담당은 §17.7 원문 기준으로 배정했다.
- T8–T15 의 선행 조건: platform-infra #62 가 먼저다(이 PR 에서 내용은 확인하지 않았다).
- G-5 증거 재사용: T1–T7 의 Core 증거 34건은 재사용 대상이다. 재사용 조건은 같은 IAM 정책 버전·같은 DEV 환경에서 얻은 증거일 때만이다. 증거 위치는 이 계약 본문에 적지 않는다. 수치는 이 PR 에서 검증하지 않았다.

**대조표 (기존 MUST → 개정 후 위치)**

| 기존 MUST (원문 위치) | 개정 후 위치 | 완화 여부 |
|---|---|---|
| §12 U-10 "Gate(MUST, 통과 전 P1·P4 미착수)" (원문) | ① 행. DEC-129 로 "통과 전 실제 인증 활성화 미착수, 기능 OFF 구현 허용"으로 개정 | 착수 조건 완화(DEC-129), 활성화 경계 유지 |
| §12 U-10 (1) 허용 테이블·Action 으로 실제 연결 성공 | ③ 의 T1·T2 및 ④ 전체 | 없음 (검증 시점만 ③ 으로 지정, 기존 조건은 ④ 까지 유지) |
| §12 U-10 (2) 권한 거부 테스트 통과 | ③ 의 T3·T4·T6·T7·T9·T10·T13·T15·T17·T19·T31·T32·T35 및 ④ 전체 | 없음 |
| §12 U-10 "핸드오프 테이블 물리 분리 또는 LeadingKeys 제한이 실제 적용됐는지 같은 테스트에서 확인" | T3·T4·T9 (③). §17.2.e 의 T3 참조는 원문 그대로다 | 없음 |
| §10.3 "MUST U-10 Gate 통과 전 P1·P4 에 착수하지 않는다" | 원문 인용. DEC-129 로 "통과 전 실제 인증 활성화 미착수, 기능 OFF 구현 허용"으로 개정 | 착수 조건 완화(DEC-129), 활성화 경계 유지 |
| §3.10 "Identity Bridge 는 구현·U-10 Gate·별도 Owner 활성화 승인 전까지 켜지 않는다" | ④ (활성화 승인 포함) | 없음 |
| §13.4 "P4 활성화 전 해결 조건(MUST) — G-5 U-10 Gate" | ④ 의 G-5 조건, 표 자체는 그대로 | 없음 |
| §13.4 G-1–G-4 (PENDING 종료, sid 교차 거부, sid 승인, 서버리스 폐기 E2E) | ④ 조건, 표는 그대로 | 없음 |
| §17.7 T1–T35 기대값과 NOT_RUN 사유 | §17.7 원표 그대로. 단계와 담당만 이 절에서 배정 | 없음 |
| §3.10 부여·회수 순서 (부여 Aurora 먼저, 회수 DynamoDB 먼저) | ② 의 커밋 b, 부록 H | 없음 |

**§3.10 교차 시험 T36–T68 (U-10 목록 밖)**

- T36–T68 은 T1–T35 와 별개 번호다. 자격 전이 교차 표·독립 시험이며, ④a 활성화 조건에 포함된다(§17.7.b A절). 실행 단계는 §17.7.b C절 표 C 가 정한다.

**결정 필요 (Owner) — 이력. 2026-12-11 Owner 일괄 채택으로 전부 채택됐다(DEC-129–137). 정본은 §17.7.b E절**

> 2차 요청 반영: D-C·D-E·D-F·D-G·D-H 와 Lane C ⑨·⑩은 §17.7.b D절에서 계약 원문으로 정합화, ⑪은 §17.7.b E절 Owner 결정이다. 아래 원문 기록은 이력으로 남긴다. 2026-12-11 Owner 일괄 채택으로 E절 결정 8건과 L-3 실패 규칙은 전부 채택됐다(DEC-129–137).

- **D-A (① 해석).** 기존 "통과 전 P1·P4 미착수"가 코드 병합을 막는지, 기능 활성화만 막는지 정해야 한다. 추천: 기존 문구를 그대로 두고 ①은 코드 없는 준비만 허용. 이유: 문구 완화를 피한다. 버리는 것: 병합 전 병렬 구현 속도. 숨은 비용: 구현 브랜치 수명이 길어질 수 있다.
- **D-B (g 운영자 API).** 운영자 인증·인가 계약이 없다. 확인 결과는 부록 H 의 g 절을 본다. 추천: 당분간 HTTP 운영자 API를 만들지 않고, Core Identity 메서드를 승인된 runbook 으로 수동 호출하며 호출마다 감사 기록을 남긴다. 이유: 인증·인가 계약 없이 HTTP 를 열면 새 공격 면이 생긴다. 버리는 것: 자동화와 운영 편의. 숨은 비용: 수동 절차 실수 위험, runbook 필요.
- **D-C (Carelog·Finance 인증 회귀 시험 없음).** §3.10 조건 f 의 "제품 로그인 경로가 devAiAccess 를 읽지 않는다"를 검증하는 시험이 T1–T35 에 없다. 추천: 제품 로그인 회귀 시험을 별도 번호로 신설한다(T36 이상은 교차 표가 쓰므로 번호를 새로 부여). 버리는 것: 기존 번호 재사용. 숨은 비용: U-10 시험 수 증가.
- **D-D (T36–T68 실행 단계).** 추천: ② Source Merge 의 필수 시험으로 둔다(로컬 실행 가능). 버리는 것: 구현 PR 범위 축소. 숨은 비용: ② 의 시험량 증가. **대체(DEC-130 채택):** 이 일괄 ② 배치 추천은 A절의 "실제 의존이 있는 가장 이른 단계" 규칙으로 대체됐다. 시험별 배치는 C절을 따른다.
- **D-E (기존 계정상태 스위치 기본 OFF).** 근거: platform-services `IdentityAccountStatusProperties.java` 는 "Everything is disabled by default"로 기본 OFF 를 명시한다. 계약 본문에는 같은 문장이 없다. 추천: 계약 §3.10 에 "기본 OFF 유지, ② 병합 때도 켜지 않는다"를 다음 개정에 명시하고, 기본 OFF 를 확인하는 시험을 ② 에 추가한다.
- **D-F (O-4 실행 기록).** §3.6 은 겹쳐 실행돼도 계정 잠금과 조건부 쓰기로 안전하다고 한다. 추천: 분산락과 DB 실행 기록을 두지 않는다. 버리는 것: 실행 이력 관측성. 숨은 비용: 실행 이력이 없어 장애 원인 추적은 로그에 의존한다. O-4 의 ≤20/s 사본 읽기 상한을 확인하는 시험도 현재 목록에 없다.
- **D-G (미시험 항목).** 사본 읽기 상한(≤20/s), 기본 OFF 확인, Carelog·Finance 회귀는 T1–T35 밖이다. D-C·D-E·D-F 로 Owner 가 시험을 추가할지 정한다.
- **D-H (T22 담당).** 로그아웃 1단계 마커를 Core 가 쓰는지 폐기 Lambda 가 쓰는지 §9.6.6 구성 결정 뒤에 정한다.

**Lane C 확인 반영 (외부 세션 보고, 기준: 계약 6734886 · MCP oh-my-ai master 81269b5 · Core #94 c977f33)**

> 출처: Lane C 보고. 이 PR 에서 코드를 직접 검증하지 않았다. 아래는 보고 내용을 옮긴 것이며, 확정 사실이 아니라 검증 대상이다.

*A-1. 여섯 판정 지점의 현재 상태 (Lane C 보고 기준)*

| 판정 지점 (§3.10) | 상태 (Lane C 보고) | 계약과의 차이 |
|---|---|---|
| code 교환 | 판정 적용됨 | 없음 |
| refresh | 판정 적용됨 | 없음 (단 ⑫ 참고) |
| MCP access 요청 | 판정 적용됨 | 없음 |
| /authorize | 일부만 적용 | 동의 기록 미확인 (⑥) |
| AS 세션 재개 | 일부만 적용 | 세션 수명 1일 대 계약 8시간 (⑧) |
| 핸드오프 소비 | 미구현 | 구현 누락 (⑦) |

*A-2. 채택 시험 L-1 (DEC-135, 새 번호, T1–T35 와 별개)*

| 시험 | 담당 | 단계 | 내용 |
|---|---|---|---|
| L-1 (채택, DEC-135) | MCP 리소스·OAuth | ③ | 실연결에서 판정 대상 속성명 `accountStatus` 를 Lambda 가 읽는지 확인. Lane C 는 MCP 가 `status` 를 읽는 불일치를 보고했다. 막는 대상: ③·④ |

- L-1 은 2026-12-11 DEC-135 로 ④a 필수 검증 조건에 채택됐다. 시험 추가 여부는 이 채택으로 정해졌다.

*A-3. createHandoff 의 devAiAccess 확인 미구현*

- Core #94 `createHandoff` 는 `devAiAccess = GRANTED` 를 확인하지 않는다(TODO, Lane C 보고).
- §10.2 2단계 MUST 이므로 ④ 통과 조건(MUST)과 부록 H 의 커밋 b·c 대조에 넣었다. 구현 확인은 MUST 다. 시험 L-2 는 그 확인을 검증하는 채택 시험이다(DEC-135).
- 시험 L-2(DEC-135 채택): `GRANTED` 가 아니면 createHandoff 가 거부하는지 확인. 단계 ②(Core 단독, 표 C 우선).

**B. 계약 변경 후보 12개 (역사적 기록: 2026-12-11 채택 전 검토 시점)**

> 역사적 기록이다. 아래 표의 '계약 변경 후보'·'Owner 결정 필요' 열은 채택 전 상태다. 현재 상태: ⑤는 DEC-131, ⑪은 DEC-134 로 채택됐고, 정본은 §10.2·§10.3·§17.7.b E절이다. ⑨·⑩은 계약 원문으로 정합화했다(§17.7.b D절). 기존 MUST 는 약하게 바꾸지 않았다.

| 후보 | 현재 계약 | 분류 | 담당 Lane | Owner 결정 필요 |
|---|---|---|---|---|
| ① accountStatus 속성명 | §17.2.a·§3.10 판정식은 `accountStatus` 를 읽는다 | 구현 누락 (MCP 가 `status` 를 읽는다는 Lane C 보고) | MCP 리소스·OAuth, Core 기록 | 불필요. 계약 원문대로 구현 |
| ② devAiAccess 부여·회수 I0–I6 | §3.10 I0–I6, 부여·회수 순서 | 구현 상태 미확인 (Lane C 보고에 없음) | Core | 불필요 |
| ③ 재조정 I5·주기 작업 | §3.6, O-4, §3.10 I5 | 구현 상태 미확인 (Lane C 보고에 없음) | Core | 불필요 |
| ④ createHandoff 의 GRANTED 확인 | §10.2 2단계 MUST | 구현 누락 (#94 TODO) | Core | 불필요. ④ 통과 조건(MUST) |
| ⑤ boolean → consentedAt | 현재 계약은 동의를 핸드오프 인자로 전달한다 (M-8 결정) | 계약 변경 후보 | Core (동의 화면·제출 검증), OAuth (기록) | 필요 |
| ⑥ /authorize 동의 확인 | §4.7 동의 관문, §10.3 | 구현 누락 (Lane C: 동의 기록 미확인) | OAuth | 불필요 |
| ⑦ 핸드오프 소비·M-9 쿠키 | §10.3 M-9 결정 블록 | 구현 누락 (소비 미구현) | OAuth (소비), Core (PutItem·쿠키) | 불필요 |
| ⑧ 세션 8시간 | §10.2 단계 5, O-12 | 구현 불일치 (코드 1일) | OAuth | 불필요. MUST 에 맞춘다 |
| ⑨ /authorize 와 AS 재개를 같은 지점으로 보는 문구 | §3.10 판정 지점 표는 두 지점을 별도 행으로 둔다 | 계약 문구 변경 후보 → 정합화(§17.7.b D절): 두 행 유지 | OAuth | 불필요 |
| ⑩ "행 없음 = 401" 을 "리소스 401, 토큰 invalid_grant" 로 | §3.10 판정: 행 없음은 거부(401 계열), T59. §4.3(416, 3단계 판정): 판정 거부는 invalid_grant, 조회 실패는 503. 1단계(414): 레코드 없음도 invalid_grant | 표현 정합화(§17.7.b D절). 판정 불변. T59 "401 계열"은 리소스 401, 토큰 엔드포인트 거부 표현 invalid_grant 로 해석 | OAuth, MCP 리소스 | 불필요 |
| ⑪ 제출된 clientId 의 검증 주체와 기준(등록 목록 대조 여부) | 계약에 명시 없음. §4 CIMD 허용 목록은 OAuth 쪽 요구, §10.2 2단계는 client 표시 요구 | 계약 변경 후보 → Owner 결정(§17.7.b E절) | OAuth, Core | 필요 |
| ⑫ refresh 의 hasExplicitConsent 기본 구현 없음 | §4.7 (4) 동의 없는 grant 에서 refresh 미발급 | 구현 누락. fail-closed 가 되어야 함 | OAuth | 불필요 (기존 MUST 구현) |

- ⑤ 세부 (역사적 기록. 채택 결과는 DEC-131): 서버가 핸드오프 레코드에 `consentedAt` 을 기록하고 boolean 인자는 없앤다. 동의 기록(oauth-state)은 OAuth Lambda 만 쓴다. 소비 조건에 `attribute_exists(consentedAt)` 을 넣는다. §17.2.b 에 `consentedAt` 을 추가한다. 동의 화면·제출 검증(세션·interaction 결합·CSRF)은 Core 가 맡는다.
- 역사적 추천(채택 전): ⑤ 는 제안대로 진행한다. 이유: boolean 인자는 호출자 위조가 쉽고, 기록을 OAuth 로 모으면 쓰기 주체가 한 곳이 된다. 버리는 것: 핸드오프 형식 단순성. 숨은 비용: §17.2.b 와 Core-OAuth 계약 문서 두 곳을 함께 고쳐야 한다.

### 17.7.b U-10 단계 추천안, 시험별 실행 시점, 정합화 (Owner 2차 요청 및 DEC-129–137 채택 반영, 효력 있음)

> 상태: DEC-129–137 채택 반영(2026-12-11), 효력 있음. 기존 MUST 중 바꾼 것은 §12 U-10 과 §10.3 착수 문구(DEC-129)뿐이다. 나머지 MUST 는 그대로다. 결정 근거는 E절과 decision-log 에 있다.
> 유지 조건: ④ 전에 T1–T68 전부 PASS가 필요하다. D-D가 미결이면 활성화하지 않는다. createHandoff 의 devAiAccess=GRANTED 확인은 MUST다. ②·③은 기능 OFF 상태다. G-5 증거는 같은 IAM 정책 버전·같은 DEV 환경·유효한 근거일 때만 재사용한다.
> Lane 명칭: Core, OAuth(외부 보고의 "Lane C" 쪽으로 가정, Owner 확인 필요), MCP 리소스, 폐기 Lambda, 읽기 Lambda, Infra(IAM·실제 AWS·인프라 적용).
> 표 우선: §17.7.a 와 값이 다르면 표 C 가 우선한다. T6 단계, T22 담당, L-2 단계는 표 C 값으로 §17.7.a 를 정정했다.

**A. 추천안 1개 (D-A·D-D 통합)**

| 단계 | 의미 | 들어갈 시험 | 기존 MUST 와의 관계 |
|---|---|---|---|
| ① 구현 착수 | DEC-099 독립 설계 검수와 기존 구현 위임 조건을 충족한 뒤, 담당 Lane 이 기능 OFF 상태로 코드를 작성한다. 기능 OFF가 기본이다 | 없음(준비) | DEC-129 는 기능 OFF 구현만 허용한다. DEC-099 독립 설계 검수 조건은 바꾸지 않는다(활성화는 ④) |
| ② Source Merge | 해당 Lane 이 단독으로 실행할 수 있는 시험(의존 없음, 로컬·Testcontainers·로컬 DynamoDB)만 PASS하고, 기존 Foundation Governance 의 Review 조건과 Source Merge 승인 조건을 모두 충족하면 병합한다. 기능 OFF 유지. DEC-129 는 개별 Source Merge 승인이 아니다 | 순수 ② 36행 + 분할 5행의 코드 부분 | 기능 활성화가 아니므로 활성화 MUST 를 건드리지 않는다 |
| ③ 격리된 DEV 통합 시험 | 다른 Lane 구현이나 실제 AWS·IAM·인프라가 필요한 시험만 한다. 외부 클라이언트는 활성화하지 않는다 | 순수 ③ 32행 + 분할 5행의 데이터·IAM 부분 | 실연결·권한 증거 |
| ④a 제한 활성화 | 전부 PASS여야 한다. T1–T68 전부 PASS, D-D 확정, createHandoff GRANTED 확인 구현(MUST), G-1–G-5 종결, Owner 별도 승인. 필수 검증 조건 L-1·L-2·L-4·L-5·L-6 PASS(DEC-135). GRANTED 는 내부 테스트 계정에만 부여하고, CIMD 클라이언트도 내부 클라이언트로 한정한다(DEC-133). 활성화 직전 Aurora 와 사본의 GRANTED 계정 목록이 승인된 내부 계정 목록과 같음을 증거로 기록한다(DEC-133). [DEC-182: 기본 이용 자격이 있어도 이 조건은 공개 전 순서 규칙으로 유지한다. 신규 가입 스위치를 끄고 코드 수명이 지난 뒤 대조하며, 모르는 계정은 회수한다(§3.10 적용 단계)] 동의 유효성 필수 검증(T8 확장, DEC-138–141): 재사용 상한 8시간, 만료 동의 인가 거부, 연결 해제 후 재사용 불가, 기록 보관 TTL 을 판정에 쓰지 않음, 기존 refresh 수명 유지, Consent 쓰기는 조건부 UpdateItem 만(PutItem 거부)과 애플리케이션 경로 삭제 금지, Core oauth-state 권한 0 유지(§10.2 동의 유효성 계약). Consent 전이 검증표(§10.2.a) 반례 표 15행 전부 PASS, 실제 Core·OAuth 시계 차이 δ ≤ O-2 측정과 쓰기 지연 W 측정 기록(T8 (바), 측정 전 NOT_RUN), 활성화 차단 전제 P1–P4 근거 확보(§10.2.a, Owner 결정 2026-12-14) | 통과 조건 목록(L-3 제외) | §3.10·§10.2 활성화 조건 그대로. 외부 사용자 노출 없음은 위 목록 대조가 PASS이고 RPL-464 부여 호출이 ④b 승인 전까지 보류된 경우에만 성립한다 |
| L-3 사후 확인 | ④a 직후 실행. L-3 직전 GRANTED 목록 재대조. 실패 시 즉시 기능 OFF(롤백), ④b 미진행(DEC-132, DEC-137) | L-3 PASS | 채택(DEC-132) |
| ④b 외부 개방 | L-3 PASS 이후에만. 별도 Owner 승인. 이때부터 신규 가입 스위치를 계속 켜 두며, 개별 사용자 승인은 없다(DEC-182). RPL-450·RPL-619 조건도 충족해야 한다 | L-3 PASS + Owner 승인 | 외부 사용자 노출 시작 |

- 순환 방지 규칙: 시험은 **실제 의존이 있는 가장 이른 단계**에 둔다. 다른 Lane 구현이 필요하면 ③ 이다. 같은 Lane 안에서만 돌면 ②다. 모든 시험을 일괄 ②에 넣거나 일괄 ③에 넣지 않는다.
- **[Owner 승인 2026-12-22 RPL-447 · DEC-181 · dev 병합부터 효력(이 시험 예외 한 건만, DEC-179 의 한정 예외)]** 격리된 연결 해제 시험 예외(§10.2.a)는 ④a 의 PASS 가 아니라 ④a 전에 하는 시험이다. 이 시험이 성공해도 ④a 의 "전부 PASS" 조건과 P1–P4 근거 확보 조건은 그대로 모두 필요하다.
- 추천: 이 규칙을 D-D 의 단일 추천안으로 채택한다. 이유: 의존 없는 시험만 병합 조건이 되므로 Lane 간 대기가 생기지 않는다. 버리는 것: 교차 시험을 ② 에 묶어 병합 전에 모든 연동을 확인하는 방식. 숨은 비용: 교차 시험은 병합 후 DEV 에서 확인되므로 ③에서 실패하면 해당 Lane 을 되돌려야 한다.

**B. 의존 그래프 (순환 0건)**

```mermaid
flowchart LR
  P1["① 구현 착수<br/>계약 병합 + 계획 확정"]
  C2["Core ②"]
  O2["OAuth ②"]
  M2["MCP ②"]
  V2["폐기 Lambda ②"]
  R2["읽기 Lambda ②"]
  C3["Core ③ 격리 DEV"]
  O3["OAuth ③"]
  M3["MCP ③"]
  V3["폐기 ③"]
  R3["읽기 ③"]
  X3["교차 ③ T53 T57 T58 T59 T64 T66 T68 L-1"]
  F4a["④a 제한 활성화<br/>T1–T68 PASS, GRANTED 내부 계정만"]
  L3["사후 확인 L-3<br/>실패 시 즉시 OFF·롤백"]
  F4b["④b 외부 개방<br/>L-3 PASS + Owner 승인"]
  P1 --> C2
  P1 --> O2
  P1 --> M2
  P1 --> V2
  P1 --> R2
  C2 --> C3
  O2 --> O3
  M2 --> M3
  V2 --> V3
  R2 --> R3
  C3 --> X3
  O3 --> X3
  M3 --> X3
  C3 --> F4a
  O3 --> F4a
  M3 --> F4a
  V3 --> F4a
  R3 --> F4a
  X3 --> F4a
  F4a --> L3
  L3 --> F4b
```

- 순환 0건 근거: 간선은 ① → ②, 각 Lane 의 ② → 같은 Lane 의 ③, ③ → 교차 ③, ③ → ④a, ④a → L-3(사후 확인), L-3 → ④b 뿐이다. ④a 의 입력은 ③ 과 ② 이고, L-3 은 ④a 가 열린 뒤에만 실행되므로 ④a 의 입력이 아니다. ④b 는 L-3 PASS 를 입력으로 받고 나가는 간선이 없다. 어떤 ② 노드도 다른 Lane 의 노드에 의존하지 않는다. Core ②는 OAuth·MCP·폐기·읽기 Lambda 에 의존하지 않고, OAuth ②는 Core 에 의존하지 않는다. 교차 시험은 전부 ③에 있다. 간선이 ③ 방향으로만 흐르므로 사이클이 없다.
- 기존 원문과의 순환: "U-10 통과 전 P1·P4 미착수"를 문자 그대로 읽으면 ③의 실제 연결 시험이 Lane 코드를 DEV 에 올리는 것을 막는다. 그러면 ③은 ②의 병합을, ②는 ③의 통과를 기다리게 된다. 이것이 Owner 가 지적한 순환이다. 이 순환은 문구 해석에서 생기며, 활성화 보안 기준이 약해지는 것은 아니다.

**C. 시험별 실행 시점 (T1–T68 + 채택 L-1–L-6, 74행)**

시험 번호는 §17.7·§3.10 원문과 같다. 가장 이른 단계는 의존이 없는 경우 ②, 다른 Lane·AWS·인프라가 필요하면 ③, 활성화 확인은 ④다. "②/③"으로 표시한 분할 행은 코드 부분이 ②, 데이터·IAM 부분이 ③이며 최종 PASS 는 ③ 에서 확인한다. 집계는 순수 ②, 분할, 순수 ③ 셋으로 나눠 센다. 여러 Lane 이 맡은 ② 행은 Lane 별 독립 실행이다.

| 시험 | 담당 Lane | 의존 (다른 Lane 구현·인프라) | 가장 이른 단계 | 근거 절 |
|---|---|---|---|---|
| T1 | Core | 인프라(실제 DynamoDB·IAM) | ③ | §17.7 |
| T2 | Core | 인프라 | ③ | §17.7 |
| T3 | Core | 인프라 | ③ | §17.7, §17.3 |
| T4 | Core | 인프라 | ③ | §17.7 |
| T5 | Core | 인프라 | ③ | §17.7 |
| T6 | Core | 인프라(IAM·실제 DynamoDB). 조건 검사도 ③ 에서 수행 | ③ | §17.7 잔여 위험 |
| T7 | Core | 인프라 | ③ | §17.7 |
| T8 | OAuth | 인프라. 시드 데이터로 실행, Core 불필요 | ③ | §17.7. clientId 불일치 거부 시험을 T8 에 확장(DEC-131). 동의 유효성 시험 확장(DEC-138–141) |
| T9 | OAuth | 인프라 | ③ | §17.7 |
| T10 | OAuth | 인프라 | ③ | §17.7 |
| T11 | OAuth | 인프라 | ③ | §17.7 |
| T12 | OAuth | 인프라(platform-infra #64 적용) | ③ | §17.7, §17.2.c.1 |
| T13 | OAuth | 인프라 | ③ | §17.7 |
| T14 | MCP | 인프라 | ③ | §17.7 |
| T15 | MCP | 인프라 | ③ | §17.7 |
| T16 | 폐기 Lambda | 인프라 | ③ | §17.7 |
| T17 | 폐기 Lambda | 인프라 | ③ | §17.7 |
| T18 | 읽기 Lambda | 인프라 | ③ | §17.7 |
| T19 | 읽기 Lambda | 인프라 | ③ | §17.7 |
| T20 | 폐기 Lambda | 없음(로컬 DynamoDB) | ② | §17.7 |
| T21 | Core | 없음(Testcontainers Aurora·로컬 DynamoDB) | ② | §17.7, §3.5 |
| T22 | Core | 없음. 쓰기 주체는 §17.3 에서 Core 전용. M-4가 계정 단위로 확정되는 조건에서 Core | ② | §17.7, §17.3 (D-H) |
| T23 | OAuth | 없음(로컬 저장소 덤프). DEV 덤프는 ③ | ② 코드 / ③ DEV 덤프 | §17.7, §4.7 |
| T24 | OAuth | 없음 | ② | §17.7 |
| T25 | OAuth·MCP | Lane별 독립 실행. 없음(쿼리 호출 기록). DEV 로그는 ③ | ② 코드 / ③ DEV 로그 | §17.7 |
| T26 | MCP·OAuth | Lane별 독립 실행. 없음(요청 파라미터 검사) | ② | §17.7 |
| T27 | 읽기 Lambda·MCP | Lane별 독립 실행. 없음(오류 매핑 단위 시험) | ② | §17.7 |
| T28 | Core | 없음 | ② | §17.7 |
| T29 | Core | 없음 | ② | §17.7 |
| T30 | 폐기 Lambda | 인프라(DEV 실데이터) | ③ | §17.7 |
| T31 | 읽기 Lambda | 없음(코드). IAM 은 인프라 | ② 코드 / ③ IAM | §17.7, §7.5 |
| T32 | OAuth | 인프라(revoke-retry-index 적용) | ③ | §17.7, M-20 |
| T33 | OAuth | 없음(코드 형태). DEV 데이터는 인프라 | ② 코드 / ③ 데이터 | §17.7, §17.2.c |
| T34 | OAuth | 인프라(예약 실행기·Function URL) | ③ | §17.7, §17.2.c.1 g |
| T35 | OAuth | 인프라(Scheduler 역할) | ③ | §17.7, §17.2.c.1 h |
| T36 | Core | 없음 | ② | §3.10 교차 표 R1 |
| T37 | Core | 없음 | ② | §3.10 교차 표 R1 |
| T38 | Core | 없음 | ② | §3.10 교차 표 R1 |
| T39 | Core | 없음 | ② | §3.10 교차 표 R1 |
| T40 | Core | 없음 | ② | §3.10 교차 표 R2 |
| T41 | Core | 없음 | ② | §3.10 교차 표 R2 |
| T42 | Core | 없음 | ② | §3.10 교차 표 R2 |
| T43 | Core | 없음 | ② | §3.10 교차 표 R2 |
| T44 | Core | 없음 | ② | §3.10 교차 표 R3 |
| T45 | Core | 없음 | ② | §3.10 교차 표 R3 |
| T46 | Core | 없음 | ② | §3.10 교차 표 R3 |
| T47 | Core | 없음 | ② | §3.10 교차 표 R3 |
| T48 | Core | 없음 | ② | §3.10 교차 표 R4 |
| T49 | Core | 없음 | ② | §3.10 교차 표 R4 |
| T50 | Core | 없음 | ② | §3.10 교차 표, §3.5 해제 실패 복구 |
| T51 | Core | 없음 | ② | §3.10 교차 표 R4 |
| T52 | Core | 없음 | ② | §3.10 M3 운영 경로 |
| T53 | OAuth·Core | OAuth 소비 구현(외부 보고: 미구현) 및 Core 핸드오프 기록 | ③ | §3.10 독립 시험, §10.2 |
| T54 | Core | 없음(로컬 DynamoDB 실패 주입) | ② | §3.10 독립 시험 |
| T55 | Core | 없음(동시성, 로컬 DynamoDB) | ② | §3.10 독립 시험 |
| T56 | Core | 없음 | ② | §3.10 독립 시험 |
| T57 | Core·OAuth | OAuth 판정 구현(외부 보고: /authorize·AS 재개 일부) | ③ | §3.10 독립 시험 |
| T58 | Core·MCP | MCP 판정·refresh 경로 | ③ | §3.10 독립 시험 |
| T59 | OAuth·MCP | 판정 6지점 구현(외부 보고: 핸드오프 소비 미구현) | ③ | §3.10 독립 시험 |
| T60 | 읽기 Lambda | 없음(Terraform 정적 시험). IAM 은 인프라 | ② 코드 / ③ IAM | §3.10 독립 시험, §17.3 |
| T61 | Core | 없음 | ② | §3.10 독립 시험 |
| T62 | Core | 없음(제품 로그인 확인은 L-4) | ② | §3.10 독립 시험 |
| T63 | Core | 없음 | ② | §3.10 독립 시험 |
| T64 | Core·OAuth | OAuth 판정 구현, 인프라(PITR 복원) | ③ | §3.10 독립 시험, §3.6 PITR |
| T65 | Core | 없음 | ② | §3.10 교차 표 |
| T66 | Core·OAuth | OAuth 판정, 인프라(PITR) | ③ | §3.10 독립 시험, §3.6 PITR |
| T67 | Core | 없음 | ② | §3.10 독립 시험, 회수 실패 처리 |
| T68 | Core·OAuth·MCP | 판정 6지점 구현(Core 상태 부분은 ②) | ③ | §3.10 독립 시험 |
| L-1 (채택, DEC-135) | MCP·OAuth | Core 시드 데이터, 인프라(실제 DynamoDB) | ③ | §3.10 판정식, §17.2.a (외부 보고: MCP 가 `status` 를 읽음) |
| L-2 (채택, DEC-135) | Core | 없음(로컬 DynamoDB). MUST 구현 확인 | ② | §10.2 2단계 MUST (createHandoff GRANTED) |
| L-3 (채택, DEC-132) | 전 Lane | 활성화 직후 실제 트래픽으로 6개 판정 지점 확인. 실패 시 즉시 OFF·롤백 | 사후 확인(④a 이후, ④b 개방의 입력. ④a 통과 조건 아님) | §3.10·§10.2 활성화 조건. E절 |
| L-4 (채택, DEC-135) | Core | 없음(제품 서비스 코드 정적 검사) | ② | §3.10 조건 f MUST (제품 로그인이 devAiAccess 를 읽지 않음). D-C |
| L-5 (채택, DEC-135) | Core | 인프라(실제 DynamoDB 부하) | ③ | §3.6, §16 O-4 (사본 읽기 20건/초 이하). D-G |
| L-6 (채택, DEC-135) | 각 Lane | 없음(설정 기본값 검사, 로컬). Lane 별 독립 실행 | ② | §3.10 헤더·유지 조건(기능 기본 OFF). D-E |

- 집계(세 가지로 나눠 셈): 순수 ② 36행 = T 33행(T20–T29 중 T23·T25 제외 8행, T36–T52 17행, T54–T56 3행, T61–T63 3행, T65, T67) + 채택 L-2·L-4·L-6. 분할 5행 = T23·T25·T31·T33·T60(코드 ②, 데이터·IAM ③). 순수 ③ 32행 = T30 행 포함 T 30행(T1–T19, T30, T32, T34, T35, T53, T57–T59, T64, T66, T68) + 채택 L-1·L-5. 사후 확인 1행 = L-3(④a 이후, ④b 개방의 입력, ④a 통과 조건 아님). 합계 74행.
- T 검산: 순수 ② 33 + 분할 5 + 순수 ③ 30 = 68. T1–T68 은 빠짐없이 배정됐다.
- 분할 행 집계 기준: T31·T33·T60 은 분할이다. 같은 기준으로 T23·T25 도 분할로 센다(위 A절 표 C 의 단계 열과 일치).

**D. 정합화 (계약 원문으로 결정되어 결정 목록에서 뺌)**

| 항목 | 결정 근거 (계약 원문) | 반영 |
|---|---|---|
| D-C 제품 로그인 회귀 | §3.10 조건 f: Carelog·Finance·Gateway·제품 로그인 경로는 `devAiAccess` 를 읽지 MUST NOT 한다 | 시험 L-4 를 추가했다(MUST 의 검증). 결정 목록에서 뺌 |
| D-E 기본 OFF | §3.10 헤더: "구현·U-10 Gate·별도 Owner 활성화 승인 전까지 켜지 않는다". §12 U-10 "통과 전 P1·P4 미착수" | ②·③ 기본 OFF 는 §17.7.b 유지 조건(A절·헤더, DEC-129 채택 후에도 유지)에 명시했다. 확인 시험 L-6(② 기본 OFF 확인, 담당 각 Lane)을 추가했다. 결정 목록에서 뺌 |
| D-F 분산락 | §3.6: "상시 인프라는 추가하지 않는다", 겹쳐 실행돼도 계정 잠금·조건부 쓰기로 안전하다 | 분산락·실행 기록 없음으로 정합화. 결정 목록에서 뺌 |
| D-G 미시험 항목 | §16 O-4·§3.6: 사본 읽기 20건/초 이하(MUST). 기본 OFF 는 D-E. 제품 로그인 회귀는 D-C | 시험 L-5(20건/초)와 L-4 로 정합화. 결정 목록에서 뺌 |
| D-H T22 담당 | §17.3: account-status 쓰기 주체는 Core 전용, 폐기 Lambda 는 account-status 에 쓸 수 없다 | T22 담당은 Core. 단서: M-4(§17.9, 로그아웃 마커 위치)가 계정 단위로 확정되는 조건에서다. 결정 목록에서 뺌 |
| Lane C ⑨ 두 지점 문구 | §3.10 판정 표가 /authorize 와 AS 세션 재개를 별도 행(비교 생성 시각 다름)으로 정했다 | 계약 원문 유지(별도 행). 변경 없음. 결정 목록에서 뺌 |
| Lane C ⑩ "행 없음" 응답 | §3.10: 행 없음은 거부(401 계열), 조회 실패 503. T59 기대값 "401 계열"의 해석: MCP 리소스 응답은 401, 토큰 엔드포인트는 invalid_grant. §4.3(416, 3단계 판정. 1단계 414 포함): 조회 실패는 503, 레코드 없음·만료·판정 거부는 invalid_grant(토큰 엔드포인트 거부 표현) | 판정 결과는 불변. 응답 표현만 엔드포인트별로 구분한다(표현 정합화, 판정 완화 없음). 결정 목록에서 뺌 |
| Lane C ⑪ clientId 대조 | 정합화 대상이 아니다. 계약 변경 후보로 E절에 옮겼다(Owner 결정) | 이 표에서 뺌 |

**E. Owner 결정 (계약으로 정할 수 없는 것). 2026-12-11 전부 채택: DEC-129–137**

- **D-A (① 해석과 MUST 개정). 채택(2026-12-11, DEC-129).** 추천: "U-10 통과 전 P1·P4 미착수"를 "U-10 통과 전 P1·P4 활성화(외부 노출·Bridge 켜기) 미착수"로 개정하고, 코드 작성은 기능 OFF 로 허용한다. 근거: 문자 그대로 읽으면 B절의 순환이 생긴다. 활성화 기준(④)은 그대로 남으므로 보안 경계는 약해지지 않는다. 버리는 것: MUST 원문의 엄격한 "착수" 해석. 숨은 비용: 문구 개정은 채택(2026-12-11)으로 효력이 생겼다. 채택 전에는 ① 을 시작할 수 없었다. 대안(원문 유지): ③을 미병합 브랜치의 DEV 산출물로만 실행한다. 원문에 어긋날 여지가 있어 비추천.
- **D-D (시험 배치 규칙). 채택(2026-12-11, DEC-130).** A절의 규칙. 추천: 승인. 근거: 실제 의존이 있는 가장 이른 단계에 둬야 순환이 없다. 버리는 것: 교차 시험을 병합 전에 모두 확인하는 방식. 숨은 비용: 교차 실패 시 되돌리기 필요.
- **⑤ boolean → consentedAt (형식 변경). 채택(2026-12-11, DEC-131).** 추천: 진행. 서버가 핸드오프에 consentedAt 을 기록하고 boolean 인자를 없앤다. 근거: 호출자 위조를 줄이고 기록 주체를 OAuth 한 곳으로 모은다. 버리는 것: 핸드오프 형식의 단순성. 숨은 비용: §17.2.b 와 Core·OAuth 계약 두 곳을 같이 고친다. 계약 형식이 바뀌므로 정합화가 아니라 Owner 결정이다.
- **L-3 (사후 확인) 정의. 채택(2026-12-11, DEC-132, 실패 시 ④b 미진행은 DEC-137).** 추천: ④a 활성화 직후 실제 트래픽으로 6개 판정 지점을 확인하고, 실패하면 즉시 기능을 OFF로 되돌린다(롤백 기준). L-3 PASS 가 ④b(외부 개방)의 입력이다. 근거: 활성화 전에는 실제 트래픽을 만들 수 없어, L-3 을 ④a 조건으로 두면 ④a 가 자기 자신을 기다리는 순환이 생긴다. 버리는 것: 활성화 전 확정 보장. 숨은 비용: ④a 직후 내부 계정 구간의 짧은 노출이 생기며, 롤백 절차를 미리 준비해야 한다.
- **노출 차단 (④a/④b 분할). 채택(2026-12-11, DEC-133).** 추천: ④a 는 GRANTED 를 내부 테스트 계정에만 부여하고, CIMD 허용 목록을 내부 클라이언트로 제한한 뒤(DEC-133) L-3 를 돌린다. L-3 PASS 후에만 ④b(외부 개방)를 Owner 가 승인한다. L-3 실패 시 기능 OFF(롤백)한다. 근거(계약 원문): §3.10 은 devAiAccess 를 Core 식별 메서드만 쓴다고 정한다. §17.3 은 account-status 쓰기를 Core 전용으로 정한다. §10.2 활성화 MUST 는 자격 확인 없이 열면 모든 ACTIVE 계정이 MCP grant 를 받는다고 명시한다. §3.10 은 Identity Bridge 를 별도 Owner 활성화 승인 전까지 켜지 않는다고 정한다. 판정식 `accountStatus=="ACTIVE" AND devAiAccess=="GRANTED"` 이므로, GRANTED 가 내부 계정에만 있을 때만 외부 사용자는 판정을 통과하지 못한다. 대기 중 외부 계정에 GRANTED 가 기록되는 경로(예: RPL-464 베타 승인)가 있으면 이 보장은 깨지므로 아래 조건을 함께 둔다(채택, E절): (a) ④a 활성화 직전 Aurora 와 사본의 GRANTED 계정 목록을 승인된 내부 계정 목록과 대조해 같음을 증거로 기록한다. (b) ④b 승인 전까지 RPL-464 부여 호출(외부 계정)을 보류한다. (c) L-3 직전에 (a)의 목록 대조를 다시 한다. 기능 OFF 기본값은 platform-services 구현(부록 H)에서 확인했다. 버리는 것: 활성화 즉시 외부 개방. 숨은 비용: ④a 동안은 내부 계정만 검증되므로 외부 트래픽 검증은 ④b 이후에야 가능하다. Canary 대안(제안): 내부 계정 집합과 단일 클라이언트로 제한하는 축소 노출이다. 신규 상시 인프라 없이 기존 기능 OFF 스위치와 허용 목록으로 구현한다. 활성화 절차 변경이므로 Owner 채택이 필요했고 DEC-133 으로 채택됐다. L-3 가 거부되면 ④b 조건은 Owner 가 다시 정한다.
- **⑪ clientId 검증. 채택(2026-12-11, DEC-134).** 근거: §4 CIMD 허용 목록·SSRF 가드 MUST 는 OAuth 쪽 요구다. §10.2 2단계 MUST 는 Core 가 client 를 표시하고, ACTIVE·GRANTED 를 빠르게 거절하며, 핸드오프 기록에 bindingHash 를 넘기도록 요구한다. 바인딩 대조는 §10.2 4단계(865)와 M-9(891–892)에 따라 OAuth 가 한다. 계약에는 clientId 를 누가 대조하는지 명시되어 있지 않다. CIMD 는 동적 메타데이터라 Core 등록 목록에 없을 수 있다.

  | 항목 | 주체 | 근거 | 상태 |
  |---|---|---|---|
  | CIMD 메타데이터 가져오기·검증(SSRF 가드, 허용 목록, scope 제한) | OAuth Lambda | §4 MUST | 계약 원문 |
  | 신뢰할 client 정보 출처 | OAuth 설정의 허용 CIMD URL 목록 | §4 허용 목록(원문), DEC-133 | 채택 |
  | client 표시, ACTIVE·GRANTED 빠른 거절, 핸드오프 기록(bindingHash 전달) | Core | §10.2 2단계(863) | 계약 원문 |
  | 동의 기록 작성(clientId 포함) | OAuth | §10.3 M-8 | 계약 원문 |
  | bindingHash(interactionUid 포함) 대조 | OAuth | §10.2 4단계(865), §17.2.b, M-9(891–892) | 계약 원문 |
  | consume 시 clientId 대조(핸드오프 clientId 와 Interaction 의 clientId 가 같은지) | OAuth | DEC-131 소비 조건, DEC-134 | 채택. clientId 불일치 거부 시험은 T8 확장 |

  - 구분(MINOR-01): (a) bindingHash 계산은 DEC-125 를 유지한다(입력 bindSecret·interactionUid, client_id 는 결합값에 넣지 않는다). (b) 핸드오프 레코드의 clientId 저장은 DEC-131 이 DEC-125 를 확장한 것이다(결합값이 아닌 별도 필드). (c) 소비 시 clientId 대조는 OAuth Interaction 의 clientId 기준이다(DEC-131·134).
  - 바인딩 조건(채택, DEC-131·134): (1) 핸드오프 레코드의 clientId 와 Interaction 의 clientId 가 같다. (2) bindingHash(interactionUid 포함, §10.3 M-9)가 일치한다(계약 원문). 하나라도 다르면 거부한다.
  - 제약: §17.3 에서 Core 는 oauth-state 를 읽을 수 없다. 따라서 Core 가 표시하는 client 정보는 리디렉션으로 전달된 값이며 신뢰하지 않는다. 실제 대조는 OAuth 가 한다.
  - 추천: 판정 주체는 OAuth 로 두고, Core 는 표시와 빠른 거절·핸드오프 기록만 한다. CIMD 클라이언트는 OAuth 허용 목록으로만 판정하며 Core 정적 등록 목록을 요구하지 않는다. 근거: CIMD 는 동적이고 Core 는 신뢰할 목록을 볼 수 없다. 버리는 것: Core 정적 등록 목록으로 얻는 단일 진입점. 숨은 비용: 허용 목록 갱신이 OAuth 설정에만 있어 누락되면 거부 누락이 생기며, Core 표시값은 신뢰할 수 없다. 계약 요구가 바뀌므로 Owner 채택이 필요했고 DEC-134 로 채택됐다.
- **채택 시험 L-1·L-2·L-4·L-5·L-6 의 ④a 필수 조건 편입. 채택(2026-12-11, DEC-135).** 추천: ④a 조건에 포함한다(L-3 은 제외). 근거: 각 시험은 기존 MUST(§3.10 판정식, §10.2 2단계, §3.10 조건 f, §16 O-4, §3.10 헤더 기본 OFF)를 검증한다. 버리는 것: T1–T68 만으로 끝내는 단순함. 숨은 비용: 추가 시험 5개 중 L-2·L-4·L-6 은 ②, L-1·L-5 는 ③ 작업이다. 채택으로 ④a 필수 조건에 포함됐다.
- **D-B (g 운영자 API). 채택(2026-12-11, DEC-136).** 추천: 당분간 HTTP 운영자 API 를 만들지 않는다. 승인된 runbook 으로 Core 메서드를 수동 호출하고 호출마다 감사 기록을 남긴다. 근거: 세 레포 어디에도 운영자 인증·인가 계약이 없다(부록 H.3). 버리는 것: 자동화와 운영 편의. 숨은 비용: 수동 절차 실수 위험, runbook 필요. 계약으로 정할 수 없어 Owner 채택(DEC-136)으로 정했다.

**F. 교차 확인 메모**
- 외부 보고(Lane C) 사실은 검증하지 않았다. 판정 지점 미구현 항목(T57–T59, T68)과 소비 미구현(T53)은 ③ 의존으로 표시했다.
- Lane 명칭 "Lane C = OAuth"는 가정이다. Owner 또는 Main 이 다르게 지정하면 C절의 담당 열을 바꾼다. 의존 그래프의 구조는 바뀌지 않는다.
- **Lane C 미검증 전달 (DEC 아님, F절로 이동).** 출처: Dev AI MCP(OAuth, Lane C) 세션 경유 전달. 이 세션은 Owner 원문을 확인하지 못했다(미검증). 세부 문안은 Owner 확인 필요. DEC-129–137 채택 범위 밖이다. 이 항목 중 Owner 가 직접 채택한 부분(DEC-138–142)은 §10.2 본문으로 옮겼고, 나머지는 결정이 아니다.
  - 방향 메모: D2 M-9 우선, oauth-state Interaction 재사용. D3 OAuth 가 계정+클라이언트 기준으로 동의를 기록하고 90일 보관 방향. D1 동의 뒤 회수·재승인·소비가 겹치는 경쟁 조건 검증 요구. §10.2 4a 가 이를 구현한다고 보고되었으나 "구현한다"는 단정하지 않고 제안으로 둔다.
  - (폐기: DEC-142 개정이 우선. 현재 기준은 §10.2 로그인 콜백 계약의 쿼리 nonce) D4 콜백(제안): Core 는 동의를 확정한 뒤 303 으로 OAuth 콜백으로 보낸다. nonce 는 `#nonce=` fragment 에만 담고 query 는 금지한다. 콜백 페이지는 같은 origin 스크립트로 fragment 를 읽고 `replaceState` 로 지운 뒤 같은 origin 으로 POST 한다. POST 는 Origin 을 검사한다(이유: `__Host-devai_bind` 가 SameSite=Lax 라서). 관련 응답에 `Referrer-Policy: no-referrer` 와 `Cache-Control: no-store` 를 붙인다. nonce 는 `^[A-Za-z0-9_-]{43}$`, 60초, 1회용이다.
    - 기존 계약 대조: `Referrer-Policy: no-referrer`(§10.3 콜백 페이지 MUST)와 일치. nonce 128비트 이상·60초·1회용은 §10.2 3단계, §10.3 수명 표와 일치. fragment 전달과 query 금지는 §10.3 "전달" 행과 일치. 신규: POST 의 Origin 검사, `Cache-Control: no-store`, 형식 정규식은 기존 계약에 없다.
  - §10.2 4a(제안): 4단계 소비 뒤, 같은 ConsistentRead 결과로 `consentedAt > mcpRevokedAfter` 를 판정하고, 통과할 때만 동의 기록과 AS 세션을 만든다. §3.5 `mcpRevokedAfter` 와 충돌하지 않는다.
  - Consent 키와 bindSecret(제안): 키 `Consent#<accountId>#<clientId>`(oauth-state). OAuth 만 쓴다. 쓰기는 조건부 UpdateItem 만 한다(§10.2 (f) 동의 기록, (h) 연결 해제). PutItem 은 쓰지 않는다. 그 밖의 임의 갱신은 금지한다. 키 형식은 제안이며 미확정이다. Interaction 최상위 sparse 속성 `bindSecret`. 이 속성이 없으면 거부한다.
    - 충돌 1(§17.3 Consent 항목, 해소 DEC-141): 같은 oauth-state 테이블이고, 키 접두사만 추가하며, 조건부 UpdateItem 만 쓰고(PutItem 없음) Delete 는 없으며, 쓰기 주체는 OAuth Lambda 뿐이다(M-8). §17.3 의 OAuth PutItem 열거("토큰·code·session·interaction")에 Consent 가 없었으므로 권한 표 보완이 필요했다. 해소(DEC-141, 반영 완료, 2026-12-11 #98 정정): §17.3 OAuth oauth-state 행에 Consent 기록의 조건부 UpdateItem 만 추가했다(PutItem 제거). 삭제는 주지 않는다.
    - 충돌 2 철회: bindingHash 재계산 입력은 쿠키 원문 bindSecret, 레코드 비교는 SHA-256끼리 한다(미검증 전달).
  - Owner 직접 채택값(2026-12-11, DEC-138·DEC-139·DEC-140): 동의 재사용 상한 R=8h. Consent TTL = consentedAt + 8h + 90일 + 10초. 연결을 해제한 뒤 다시 연결하면 새로 동의해야 한다(MUST).
  - 네 기간은 구분한다(본문 설명, DEC 없음. 값은 DEC-138·DEC-139 가 정한다): (1) 보관 TTL(판정에 쓰지 않음, consentedAt + R + 90일 + 10초), (2) 동의 재사용 R=8h, (3) AS 세션 절대 8h(O-12, §10.2 확정), (4) refresh family 절대 90일(§4.2 기존 값).
  - /revoke(RFC 7009, 제시 RT 가 속한 회전 사슬 폐기, §10.2.d, 동의 불변)와 연결 해제는 다르다. 연결 해제는 accountId+clientId 의 해제 범위(`consentedAt <= :d`) family 를 폐기하고 disconnectedAt 을 조건부 Update 로 기록한다. 해제 성공은 마커 기록과 Family 논리적 폐기 완료를 모두 충족할 때만 반환하고, 실패분은 `RevokeRetry` 로 넘긴다(§10.2.a). 해제와 Grant 발급의 경쟁은 §10.2.a S3 ConditionCheck 와 T8 (사)로 검증한다. 동의 기록 조건의 해제 부분은 §10.2 (f2)·(f3)·(k)로 확정 문안을 옮겼다(제안 문구 `consentedAt > max(mcpRevokedAfter, disconnectedAt)` 중 `mcpRevokedAfter` 부분은 Owner 미확정 제안으로 남는다). 해제 진입점은 §10.2.b 로 확정했다(2026-12-14 Owner 승인, DEC-140 의 "진입점 미정" 항목 반영, 새 DEC 없음). 아래는 확정 전 제안의 기록이다. 제안(최소 변경안): Identity 계정 화면의 "연결 해제" 요청을 Core 가 받아 OAuth 해제 경로로 넘기고, family 폐기와 `disconnectedAt` 기록은 OAuth 가 한다. Core 는 oauth-state 권한이 0 이라(§17.3, 1285행) 직접 쓰지 못한다. 기존 근거: §17.3 Core oauth-state 행(없음), §10.2 2단계 동의 화면(Identity 가 화면을 맡음), §4.7 폐기 주체(OAuth).

### 17.8 결정 기록

- Owner 승인 근거: 2026-12-10 Owner 승인, #88 Owner 직접 병합(0e692e3). #87 병합은 승인 증거로 쓰지 않는다.

아래는 결정 요약이다.

- 단일 테이블 대 분리(M-2): 단일 유지를 권고한다. 어댑터 구조와 트랜잭션 경계를 바꾸지 않는다. 버리는 것은 테이블 단위 IAM 세분화다. 숨은 비용: OAuth 역할이 침해되면 토큰·grant 전체가 노출된다.
- `revokedAfter` 위치(M-3, 해소됨): 계정 행 배치를 §17.2.a 기준으로 §3.5·§3.6·§8.3·§14 에 반영했다. 처음 배치의 단점은 행이 무기한 남는 것이었다. 이제 행은 부록 N 의 조건과 절차로 삭제한다.
- RPL-448 (2026-12-10, Owner 결정): `RevokeRetry` 표식의 속성명은 `retryGrantId` 다(M-10 해소). 표식 TTL 은 §17.2.c 규칙을 따른다.
- RPL-448 (2026-12-10, Owner 결정): 표식 경보 규칙(`attempts` 5 이상이면 `revoke_retry_stuck` 1회, `grantId` 는 해시만)은 §17.2.c 확정 규칙이다.
- RPL-448 (2026-12-10, Owner 결정): Snapshot 읽기 역할의 `account-status` `GetItem` 은 `ProjectionExpression` 을 필수로 한다(§7.5).
- RPL-448 (2026-12-10, Owner 승인): `RevokeRetry` 자동 발견 경로는 `revoke-retry-index`(§17.2.c.1)다. 근거: Owner 지시(2026-12-10), Jira RPL-448. Jira 코멘트 링크는 아직 없다(확보 시 추가). 인프라 적용·배포는 별도 승인. 승인 조건 MUST 는 §17.2.c.1 (a)–(h)다(M-20).
- RPL-464 (2026-12-14, Owner 승인): D-2 Beta → Identity 서버 간 호출은 기존 내부 인증(`X-Service-Id`·`X-Service-Secret`, 서비스 ID `platform-beta`, Beta 전용 최소권한 자격증명)을 재사용하고 Gateway 는 공개 경로의 `/api/v1/internal/**` 을 차단한다(§3.11.9). 근거: [platform-services #96](https://github.com/ranikun-labs/platform-services/pull/96), [Jira RPL-464 코멘트 11588](https://ranikunlabs.atlassian.net/browse/RPL-464?focusedCommentId=11588)(Owner 승인 원문, 2026-12-14T08:58Z. 세부 구현은 "기존 보안 계약 내 세부 구현은 Identity 가 자율 결정한다" 문장 범위).
- RPL-464 (2026-12-14, Owner 승인): D-5 소유권 결합값은 `owner_hmac` = `HMAC-SHA256(키, 정규화한 이메일)`, 입력은 `ownerEmail`, 키는 Identity 만 갖고 Beta 와 공유하지 않으며 인증 수단으로 쓰지 않는다(§3.11.7). 근거: [platform-services #96](https://github.com/ranikun-labs/platform-services/pull/96), [Jira RPL-464 코멘트 11588](https://ranikunlabs.atlassian.net/browse/RPL-464?focusedCommentId=11588)(Owner 승인 원문, 2026-12-14T08:58Z. 세부 구현은 "기존 보안 계약 내 세부 구현은 Identity 가 자율 결정한다" 문장 범위).
- RPL-447 (2026-12-15 Owner 직접 승인, RPL-447 코멘트 11589·11590): 해제 consume POST 는 자기 OAuth Origin 만 허용한다(정확한 HTTPS 일치, consume POST 경로만, 서버 설정 기준, 다른·null·없는 Origin 거부, CORS·wildcard 없음, 기존 binding·CSRF·purpose·nonce·disconnectKey 검사 유지, GET start 는 준비만)(§10.2.b). 근거: [RPL-447 코멘트 11589](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11589)·[RPL-447 코멘트 11590](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11590) (11589 1항, 11590). 설계 계약 범위만이며 코드 병합·IAM·배포·활성화는 제외한다.
- RPL-447 (2026-12-15, Owner 승인. Google 부분은 2026-12-23 부록 M.7): 이메일 사용자의 Core 토큰은 메모리에만 두고 refresh token 은 웹에 저장하지 않으며 해제 화면 진입마다 다시 로그인한다. Google 사용자는 해제 시작 직전에 Google 웹 로그인을 새로 하고 600초 안에만 해제한다. Access 는 메모리에만 두고, refresh token 은 기존 웹 세션의 쿠키로만 다룬다(M.7.6). Core 인증 계약·수명 불변(§10.2.b). 근거: [Jira RPL-464 코멘트 11561](https://ranikunlabs.atlassian.net/browse/RPL-464?focusedCommentId=11561).
- RPL-447 (2026-12-15, Owner 결정. Google 부분은 2026-12-23 부록 M.7): Google 사용자는 해제 시작 전에 기존 Google 웹 로그인을 쓴다. 이메일 사용자의 연결 해제 시 재로그인은 해제 화면 안에서 한다([RPL-447 코멘트 11562](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11562)). 기존 Core 로그인 API 재사용, 새 공용 로그인·세션 체계를 만들면 MUST NOT 이다([RPL-464 코멘트 11561](https://ranikunlabs.atlassian.net/browse/RPL-464?focusedCommentId=11561), [RPL-447 코멘트 11589](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11589)). 토큰 보관 규칙은 바로 위 행을 따른다(§10.2.b).
- 구현 권장(비규범, Owner 결정 아님): FE 공통 컴포넌트를 재사용한다. 근거 미연결(확인 필요).
- RPL-447 (2026-12-15, Owner 승인): 만료·삭제된 Grant 는 TTL·만료만으로 완료 판정하지 않는다. §4.7·§10.2.a·§17.2.c 조건이 모두 맞아야 완료다. 근거: 기존 계약 재확인(§10.2.a Family 논리적 폐기 완료 L1060, §10.2.b 6단계 L1099, §17.2.c 폐기 확정 L1500) 및 [RPL-447 코멘트 11589](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11589) 5항.
- RPL-447·RPL-464 (2026-12-15, CORS 형태 기록, 기본 OFF): Gateway 경로 한정 CORS 의 형태. Origin `DEV_AI_FE_ORIGIN`(설정값) 정확 일치, POST 와 preflight OPTIONS, 헤더 `Authorization`·`Content-Type`, credentials 없음, `/api/v1/auth/login`·`/api/v1/auth/dev-ai/consent/confirm`(G2)·`/api/v1/auth/dev-ai/disconnect/handoff` 세 경로만, wildcard 없음. **기본 OFF. 활성화는 별도 Owner Gate 이며 이 행은 승인이 아니다. CORS 는 인증·인가·CSRF 방어를 대체하지 않는다.** Core 호스트는 설정으로 넣는다(§10.2.b). 구현 platform-services #98. 근거: [RPL-464 코멘트 11561](https://ranikunlabs.atlassian.net/browse/RPL-464?focusedCommentId=11561), [RPL-447 코멘트 11589](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11589) 2항.
- RPL-447 (2026-12-15, Owner 결정): 도메인 역할. `devai.ranikunlabs.com` 은 제품 FE, `api.devai.ranikunlabs.com` 은 공통 API 진입점(Gateway·Core 로그인·handoff·Beta 신청), `oauth.devai.ranikunlabs.com` 은 OAuth 전용, `mcp.devai.ranikunlabs.com` 은 MCP 전용, `notify.ranikunlabs.com` 은 기존 SES 발송 전용이다. OAuth 는 설정값 `OAUTH_HOST` 를 쓴다. 해제는 기존 HTTP API 와 Wake 경로를 재사용한다. Core Wake 중에는 "진행 중"을 표시하고, READY 후 같은 `disconnectKey` 로 1단계부터 다시 시작한다. 로그인이 Wake 를 필요로 하면 READY 후 로그인부터 다시 시작한다. 논리적 폐기 완료 전에는 "완료"를 표시하지 않는다. 근거: [RPL-447 코멘트 11589](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11589) 5항. 이 행은 설계 계약 범위이며 활성화가 아니다.
- RPL-447 (2026-12-15, Owner 결정): 해제 중 Core 가 503(Wake) 이면 "진행 중"으로 표시하고 기존 Wake 경로로 READY 를 기다린 뒤 1단계부터 같은 키로 다시 시작한다. 2단계만 다시 호출하지 않는다(§10.2.b). 근거: [Jira RPL-519 코멘트 11570](https://ranikunlabs.atlassian.net/browse/RPL-519?focusedCommentId=11570).
- RPL-447 (2026-12-15, Owner 결정, DEV 검증 후보): W 안전 예산 후보값 `W_write` 1,200초, `ε_ttl` 10초, `m` 90초, `W_max` 1,300초, 기존 Consent 해제 마커 TTL 하한 해제 시각 + 1,380초. **후보값 기록일 뿐 운영 상한 확정이나 기능 활성화 승인이 아니다.** 1,200초를 `W_max` 로 정의하지 않는다. 값·근거 정본은 §10.2.a P1. 근거: [RPL-447 코멘트 11589](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11589) 4항. P1~P4 조건은 그대로 유지하며, 실측이 후보값을 넘으면 기능을 OFF 로 둔다.
- RPL-464 (2026-12-15, Owner 결정): V0.1 Beta 신청 승인은 AWS IAM 직접 호출로 한다. Core Identity 관리자 로그인·관리자 웹 화면·공개 관리자 API 는 V0.1 에서 제외한다. 이 계약의 D-2(Beta → Identity 서버 간 인증)와 충돌하지 않는다. 근거: [Jira RPL-464 코멘트 11569](https://ranikunlabs.atlassian.net/browse/RPL-464?focusedCommentId=11569).
- RPL-447 (2026-12-15, 연결 해제 ID 형식 결정): 연결 해제 ID 형식. `interactionUid`·`disconnectKey` 입력은 ASCII 0x21~0x7E, 공백 없음, 1~128자. 43자 생성 방식 유지. nonce·`bindingHash` 계약 완화 없음(§10.2.b, §17.2.b). 근거: [Jira RPL-447 코멘트 11583](https://ranikunlabs.atlassian.net/browse/RPL-447?focusedCommentId=11583).

### 17.9 미결 목록

| # | 항목 | 왜 미결인가 | 현재 처리 |
|---|---|---|---|
| M-1 | `account_status` 값 집합(U-8, O-6) | `INACTIVE` 대응 값을 정해야 조건식이 확정된다 | 해소(O-6, 2026-12-10). 판정은 accountStatus 가 정확히 ACTIVE 일 때만 허용(§3.3) |
| M-2 | 토큰·grant 단일 테이블 대 분리 | 코드는 단일 테이블이다. 분리하면 트랜잭션 경계가 바뀐다 | 단일 유지 권고. IAM 은 테이블 단위 한계를 기록 |
| M-3 | `revokedAfter` 계정 행 배치 | 해소됨(2026-12-10). §3.5(차단 1단계), §3.6(재조정), §8.3(계정 행 속성, TTL 없음), §14(R2-1 행)를 §17.2.a 기준으로 개정했다 | 해소 |
| M-4 | 로그아웃 마커 위치(계정 단위 `revokedAfter` 대 세션 단위 `sid` 마커) | 계정 단위면 모든 기기가 끊긴다. 현재 코드는 계정 전체 세션을 삭제한다(§9.6.3) | 미결. 두 위치 모두 테이블이 수용한다 |
| M-5 | `sid` 도입(U-11, G-3) | 세션 폐기 마커의 SK `sid` 는 현재 제품 모델에 없다. 제품 세션 모델 변경이 필요하고 별도 Owner 승인 대상이다 | 이 물리 계약의 SK 는 목표 상태다. `sid` 가 없으면 `snapshot-session-revocation` 은 활성화할 수 없다 |
| M-6 | `Session`·`Interaction` 원문 키의 해시 여부 | §4.7 은 AccessToken·RefreshToken·AuthorizationCode 만 해시를 강제한다. 나머지 원문 키는 저장소 유출 시 세션 값이 노출된다 | 미결. 해시 적용 여부를 Owner 와 정한다 |
| M-7 | PENDING 종료 조건(G-1)과 경보 임계 | `PENDING` 이 영구히 남지 않도록 정의가 필요하다 | §13.4 G-1 미결 |
| M-8 | 동의 기록 저장 위치(§4.7 동의 관문) | 이 절의 테이블에 동의 기록 위치가 없다 | 결정(2026-12-10 Owner): 동의 기록은 OAuth Lambda 가 담당한다. 동의는 핸드오프로 전달해 oauth-state 에 기록(§10.3). 필드 형태는 구현 PR 에서 Lane C 와 확정(미결 세부) |
| M-9 | 핸드오프 결합값 계산 | §10.3 이 구현 PR 에 넘겼다 | 결정(2026-12-10 Owner): 쿠키 기반 bindingHash, 식과 수명은 §10.3 결정 블록을 따른다 |
| M-10 | `RevokeRetry` 보존 기간, 그리고 PR #415 에서 `RevokeRetry` 에 `grantId` 속성을 두는 것 | `grantId-index` 가 이 표식을 포함해 정리 질의에서 함께 지워진다. 의도인지 확인이 필요하다 | 해소(2026-12-10 Owner 결정). 표식 속성명은 `retryGrantId`, TTL 은 폐기 확정 뒤 `now + 7일`(실패마다 갱신)이다(§17.2.c) |
| M-11 | 재조정이 Aurora 기준 순회인지 Scan 인지(§3.6) | Scan 여부에 따라 Core 권한이 바뀐다 | 이 절은 Scan 없이 Aurora 기준 키 조회를 가정한다 |
| M-12 | O-2 시계 오차 허용값, O-4 재조정 주기, O-12 AS 세션 수명 | 모든 TTL 식의 상수다 | 해소(2026-12-10 Owner): O-2 10초, O-4 기동·Wake 1회 + 15분, O-12 절대 8시간. PR #415 의 O-2 = 0 은 구현 PR 에서 10초로 고친다 |
| M-13 | PITR 복원 절차 | 복원하면 폐기 표시가 되돌아간다 | 절차 세부 반영(2026-12-10 Owner, m1): §3.6 PITR 절차와 N.5 의 삭제 재적용. 마커 상향은 복원된 테이블의 기존 행에만 attribute_exists 조건으로 쓰고, 끝나기 전에는 트래픽 전환을 하지 않거나 MCP 를 차단한다 |
| M-14 | On-demand 처리량 상한 수치 | Owner 방향 확정(2026-12-10): On-demand 유지, 초기 후보 읽기 100 RRU/s · 쓰기 20 WRU/s | 최종값은 platform-infra #56 에서 정한다(미결). GSI 적용 여부는 확인 필요 |
| M-15 | master(#413)와 PR #415 의 차이 | 해소됨(2026-12-10). PR #415 가 병합됐다(master 29f81d5 이후). 계약은 `revoked` 표시(BOOL true)와 Grant 보존 방식을 따른다 | 해소 |
| M-16 | 공개 단가 | 비용 산식의 단가가 확인되지 않았다 | NOT_RUN |
| M-17 | Grant 의 `expiresAt` 부여 여부 | 검증 3단계가 grant `expiresAt` 을 쓴다. 어댑터가 Grant 에 만료를 주는지 코드에서 확인되지 않았다 | 구현 PR 확인. 없으면 `iiat + 90일` 을 준다 |
| M-18 | 배포 단위(N1) | 여러 역할을 한 Lambda 로 합치면 IAM 권한이 합집합이 된다(폐기 쓰기 + Snapshot 읽기 등). 함수를 역할별로 나눈다(§9.6.6 (라)) | 잔여 위험으로 기록. 합치는 배포는 허용하지 않는다 |
| M-19 | Snapshot 읽기 Lambda 의 속성 제한(N2) | 속성 제한이 없으면 계정 행 전체(계정 식별·상태)를 읽을 수 있다 | `dynamodb:Attributes` Null 가드(Null=false)와 허용 속성 `accountId`·`revokedAfter` 를 MUST 로 권고(§17.3). 구현 PR 확인 |
| M-20 | `RevokeRetry` 표식 자동 발견 경로(§17.2.c.1) | 발견 경로가 없으면 정리가 누락된다. Beta 출시 전 필수다. 추천안(sparse GSI `revoke-retry-index` + 기존 OAuth Lambda 예약 호출)은 2026-12-10 Owner 승인됐다 | 승인(2026-12-10 Owner, RPL-448). 인프라 적용·배포는 별도 승인. 승인 조건은 §17.2.c.1 MUST |

- 확인된 사실: 같은 항목에 두 연산을 넣는 트랜잭션은 불가능하다. 그래서 계정 행 차단 전이는 단일 `UpdateItem` 이다(§17.2.a). 마커 단조 갱신과 상태 전이를 같은 `UpdateItem` 에 넣으면 조건 실패 사유가 섞인다. 구현은 실패 사유를 분리해 처리한다(재조회 후 판단).
- 미확인: 이 절의 Action 목록은 설계상의 최소 집합이다. 실제 어댑터 호출 목록과 비교한 검증은 U-10 에서 한다.


---

## 부록 A. RPL-433 검수 지적 대조 (코멘트 11264)

| 등급 | 지적 | 반영 절 | 상태 |
|---|---|---|---|
| BLOCKER | P4 토큰 발급 주체 모순(carelog 역할 서명 vs Identity 발급, §16 금지) | §6.2, §7.1, §2.2 | 반영: Identity 별도 엔드포인트, Core 태스크 역할만 서명, 로그인 응답 불변 |
| BLOCKER | P1 Bridge: VPC 밖 Lambda → Identity 경로 없음 | §10 | 반영(설계). 서명 없는 1회용 핸드오프로 변경(R1). O-1 Owner 확인 대기 |
| MAJOR | account_status 이벤트 유실 시 정지 계정 최대 90일 갱신 | §3.2, §3.5, §3.6, §14 | 반영: 동기 기록, 행 없음 거부, 재조정. 재조정 주기는 O-4 |
| MAJOR | 정지·탈퇴 전이 없음 | §3.3, §3.4, §3.9 | 부분 반영: 상태·전이 규칙 정의. 전이 구현은 RPL-447, 탈퇴 경로는 P4 폐기 작업 |
| MAJOR | 서버 꺼짐 시 로그아웃 미정의 | §9.5 | 반영. 서버리스 마커 경로는 O-8 로 남김 |
| MAJOR(조건부) | KMS 1~2개 → 2개 고정 | §6 | 반영. Bridge 가 키를 쓰지 않으므로 2개 유지. RPL-448로 개정(§6·§15 D-13, Snapshot 키 1개) |
| MINOR | refresh grace 10초 미정의 | §4.4 | 반영: grace 없음 |
| MINOR | 소비 토큰 보존기간 없음 | §4.5 | 반영: family 절대 수명 이상 |
| MINOR | Function URL 직접 호출 차단 없음 | §11 | 반영(요약). 상세는 RPL-450 |
| MINOR | 응답 캐시 금지 미명시 | §7.4, §8.4 | 반영 |
| MINOR | Snapshot 신선도 상한 없음 | §7.3 | 부분 반영: 규칙은 정의, 값은 O-3 |
| MINOR | MCP access 30분 상태 미반영 | §3.7 | 반영(요청마다 조회, DEC-104) |
| 기존 코드 | PII 평문(RPL-424) | §1.2, §7.2 | 비범위(DEC-107). 숫자 전용 조건으로 의존 명시 |
| 기존 코드 | Gateway 토큰 종류 미검사 | §5.4, §15 D-10, §12 U-3 | 이 계약의 토큰은 `typ` 검사. 제품 Gateway 변경은 비범위, 후속 후보 |
| 기존 코드 | carelog 로그인·refresh 상태 미확인 | §15 D-10 | 비범위, 후속 후보 |
| 기존 코드 | refresh 평문·재사용 탐지 없음 | §4(MCP), §15 D-10(제품) | MCP 는 반영. 제품 refresh 는 비범위, 후속 후보 |
| 기존 코드 | platform-core 비활성 세션 미삭제 | §3.5 | 차단 시 삭제 요구로 반영 |
| 기존 코드 | RPL-427 로그아웃 Redis 의존 | §9 | 반영(순서·성공 조건) |
| UNKNOWN | DEV 실제 인증 경로, 토큰 수명 값, `/rag` 하류 | §12 U-1 ~ U-3 | UNKNOWN 으로 보존 |

## 부록 B. R1 독립 검수 지적 반영 (PR #79, 검수 HEAD addd7fba)

| 지적 | 반영 위치 |
|---|---|
| F1 로그아웃 뒤 다른 access 토큰으로 Snapshot 재발급 | §7.1, §14 표 |
| F2 차단해도 MCP grant·AS 세션 미폐기 | §3.5, §3.7, §4.3, §10.2, §14 표 |
| F3 전이 동시 실행·재조정 경쟁 | §3.5, §3.6, §14 표 |
| F4 마커 갱신 정의 통일 | §8.1, §9.2 |
| F5 마커 삭제 예외 | §8.1, §8.3 |
| F6 §6.2 열 이름 | §6.2 |
| F7 로그아웃 재시도 인증 | §9.2, §9.4, §9.5, O-11 |
| F8 `revokedAfter = 현재 + O-2` | §3.5, §8.1, §9.2 |
| F9 탈퇴는 SUSPENDED 로 | §3.3, §3.9 |
| F10 작성자 제안 표기, refresh 엔트로피, `typ` 헤더 안 | §0, §3.3, §4.1, §5.3, §9.2, U-9 |
| N1~N5 | §14.1, §4.3 |
| O-1 | §10, §16 |

## 부록 C. R2 독립 검수 지적 반영 (PR #79, 검수 HEAD aab35242)

| 지적 | 반영 위치 |
|---|---|
| R2-1 `mcpRevokedAfter` 저장·보존·조회 실패 | §3.5, §3.6, §8.3, §14 표 |
| R2-2 MCP 리소스 서버의 `iat ≤ mcpRevokedAfter` | §3.5. RPL-448로 개정(서버 기록 `issuedAt`, §3.5·§4.7) |
| R2-3 동의 화면, 쿠키·인가 요청 결합 | §10.2, §10.3 |
| R2-4 가입 시 행 생성(세 번째 ACTIVE 쓰기) | §3.5 |
| R2-5 §8.3 이중 부정 | §8.3 |
| R2-6 U-10 선행 MUST | §10.3, §12 U-10 |
| NOTE(PutItem 조건, Referrer-Policy, 복구 절차, DEC 재판정) | §10.3, §3.5, §13.3 |

## 부록 D. Owner 결정 반영 (2026-12-09, 작성자 승계 Writer)

| 결정 | 반영 위치 |
|---|---|
| O-8 A1+B 서버리스 Snapshot 폐기(권한 한계, 검증, 식별, 범위, 경합, 멱등, 복구, 함수 구성) | §2.1, §2.2, §5.3, §7.1, §7.5, §8.5, §9.5, §9.6, §11, §14 표, O-8, O-14 |
| 로그아웃 순서·상태 구분(결정 6), DEC-106 문구 유지 | §9.2, §9.3, §9.7, §13.3 |
| 제품 Access Token 잔여 위험·Redis 장애(코드 근거) | §9.8, §12 U-4, §14.1 N6, §15 D-12, O-13 |
| O-1·O-9 확정 방향 | §10.2, §10.5, §15 D-1, §16 |
| U-10 네트워크 전제 정정 | §10.3, §12 U-10 |
| DEC-101~108 충돌 대조 | §13.3 |
| RPL-449 서명 확인서 표현 정합 | 헤더 추적 메모, §10.2, §10.5 |

## 부록 E. RPL-448 개정 반영 위치 (2026-12-09)

| 변경 | 반영 위치 |
|---|---|
| MCP access Opaque 전환 | §2.1, §2.2, §3.5, §4.7, §5 적용 범위, §5.3, §6.1·§6.2, §10.3, §10.5, §11, §14, §15 D-1·D-13, §16 O-9 |
| 기동용 Provider 키 고정 보관(O-17 확정) | §4.7, §16 O-17, §15 D-14 |
| refresh 발급 정책과 동의 관문 | §4.7, §10.2, §12 U-13 |
| Discovery·CIMD 의 openid 차단 | §4.7, §12 U-14 |
| jti 원문 제거, 검증 401·grant 만료, 핸드오프 테이블 분리 | §4.7, §10.3, §12 U-10·U-12 |
| Opaque 기준 정리(외부 서명 ack 삭제, 고정 버전, KMS 문구) | §4.3, §4.6, §9.6.6, §11, §12 U-6·U-7, §14 |

## 부록 F. RPL-448 §17 Owner 결정 반영 (2026-12-10)

| 결정 | 반영 위치 |
|---|---|
| 1. `RevokeRetry` 표식 속성명 `retryGrantId`(M-10 해소) | §17.2.c 키·속성·`grantId` 행, §17.9 M-10, §17.8 |
| 2. 표식 TTL 규칙과 속성(`attempts`·`nextAt`·`lastError`·`stuckLoggedAt`) | §17.2.c 속성·TTL 표, §17.9 M-10, §17.7 T33 |
| 3. 표식 자동 발견 `revoke-retry-index`(승인(2026-12-10 Owner, RPL-448). 인프라 적용·배포는 별도 승인) | §17.2.c GSI 표, §17.2.c.1(승인 조건 a–h), §17.3 OAuth 행, §17.5a, §17.7 T12·T32·T34·T35, §17.8, §17.9 M-20 |
| 4. Snapshot 읽기 `account-status` `GetItem` 의 `ProjectionExpression` 필수 | §7.5 3단계, §17.3 Snapshot 행, §17.7 T31 |

---

## 부록 G. 2026-12-10 Owner 결정·한계 처리 반영 위치 (RPL-447·RPL-449·RPL-464)

| 결정·요구 | 반영 위치 |
|---|---|
| O-18 자격 정본·사본·판정 | §3.10 헤더·도입·결정 문단, §10.2 활성화 조건, §16 O-18, §17.2.a devAiAccess 속성 |
| ADR-0024 제한적 예외 | §3.10 전제 정정, decision-log DEC-120 |
| O-6 INACTIVE 가입 대기 | §3.3 표·본문·결정 블록, §3.6 표 행, §16 O-6, §17.9 M-1 |
| O-2 10초 | §5.5, §16 O-2, §17.9 M-12 |
| O-4 기동·Wake 1회 + 15분 | §3.6 결정 블록, §16 O-4, §17.9 M-12 |
| O-12 절대 8시간 | §10.2 단계 5·결정 문단, §16 O-12, §17.9 M-12 |
| M-9 Lane C 결합값 | §10.3 결합 행·결정 블록, §17.9 M-9 |
| M-8 동의 기록 OAuth Lambda | §10.3 결정 블록, §17.9 M-8 |
| 자격 version 비분리 | §3.10 결정 문단, decision-log DEC-127 |
| (a) 회수 실패 처리, T67 | §3.10 알려진 한계 항목과 회수 실패 처리 MUST, 독립 시험 T67 |
| (b) 해제 실패 복구, T50 | §3.5 해제 실패 복구 MUST, §3.10 교차 표 T50 칸과 설명 |
| (c) INACTIVE 사본 막는 쓰기, T68 | §3.3 O-6 결정 블록, §3.6 표 행, 독립 시험 T68 |
| (d) 잔여 위험 원칙 | §3.10 숨은 비용·잔여 위험 첫 줄 |
| (e) m1 PITR 절차 | §3.6 O-4 결정 블록의 PITR MUST, §17.9 M-13 |
| (e) m2 I0 재시도 대상 | §3.10 I0 |
| (e) m3 두 마커 구분 | §3.10 조건 b, 잔여 위험 문단 |
| (e) m4 T64 실패 조건 | 독립 시험 T64 |
| (e) MINOR-B 낙관적 잠금 | §3.5 직렬화, §3.10 I0 |
| 정합 갱신(지시 밖) | §3.10 T43 칸, R2 설명 문단, §17.9 M-1·M-12·M-13 상태 칸, §3.5 해제 복구의 version 맞춤 규칙 |
| 반영 완료(RPL-464 n1~n4·범위 추가) | §3.5·§3.6·§3.7·§4.3·§4.7·§8.1·§10.2·§14·§17.2.a·§17.3 자격 판정 문구, §3.10 개정 목록 정리(남은 항목 없음) |

## 부록 H. O-18 구현 계획 대조 (참고, 비규범)

> 비규범이다. 커밋 순서와 시험 짝은 구현 계획이며, 규범은 §3.10·§3.6·§17.7 이다. 구현 PR 이 이 표와 다르게 가면 규범 절과 다시 대조한다. 이 절은 계약 MUST 를 추가·완화하지 않는다.

### H.1 커밋 단위 (구현 계획)

| 커밋 | 범위 | 규범 근거 | 막는 것 |
|---|---|---|---|
| a | V5 마이그레이션: 자격 칼럼 추가. V1–V4 는 바꾸지 않는다 | §3.10 정본 행(마이그레이션 1개) | 기존 행의 계정 상태 변경, V1–V4 수정 |
| b | 부여·회수 서비스(Core Identity 메서드 한 곳, §3.4) | §3.10 부여·회수 순서, I0–I4, 회수 실패 처리 | 순서 역전, 회수 실패의 성공 반환 |
| c | 차단·해제가 devAiAccess 를 건드리지 않게 함 | §3.10 조건 f, I6 | 계정 전이에 의한 자격 변경 |
| d | 재조정 확장: 막는 방향은 회수, 여는 방향은 경보만(INACTIVE 포함) | §3.10 재조정 행, I5, M1, O-6 | 재조정의 자동 GRANTED 복구 |
| e | O-4 스케줄러(Core 프로세스 내부) | §3.6 O-4 결정 블록 | 상시 인프라·분산락 도입 |
| f | PITR runbook | §3.6 PITR 절차 (1)–(3), M-13 | 마커 상승 전 트래픽 전환 |
| g | 운영자 API | §3.10 "운영자가 재실행", 인증 계약 없음(H.3) | 인증 계약 없는 구현 |

### H.2 안전 조건과 담당 커밋·시험

| 안전 조건 | 담당 커밋 | 대응 시험 |
|---|---|---|
| Aurora 정본 / DynamoDB 사본 | a, b | T1, T2, T10, T56, T61 |
| 공유 version 과 조건부 쓰기(I1, I2) | b, d | T28, T55 |
| 부여는 Aurora 먼저, 회수는 DynamoDB 먼저(계약 원문 순서) | b | T36, T37, T52, T54 |
| 회수 실패는 성공이 아니다 | b | T54, T67 |
| 재조정이 GRANTED 를 자동 복구하지 않는다 | d | T38, T52, T61 |
| 회수 API 재실행으로 종결한다 | b | T41, T67 |
| INACTIVE→ACTIVE, T68 반례 | d | T68 |
| Carelog·Finance 인증 회귀 없음 | c, d | T62, T63. 제품 로그인 회귀 시험은 목록에 없다(D-C) |
| O-4: 기동·Wake 1회, 직전 종료 기준 15분, 사본 읽기 20건/초 이하 | e | T68(재조정 경로). 20건/초 시험은 없다(D-F, D-G) |
| 상시 인프라·분산락 금지 | e | 시험 없음, 구현 리뷰로 확인(D-F) |
| 기존 계정상태 스위치 기본 OFF 유지 | 구현 설정(② 병합 때 확인) | 시험 없음(D-E) |
| 운영자 API | g | 계약 없음(D-B) |
| 핸드오프 발급 시 Core 가 devAiAccess = GRANTED 확인 (§10.2 2단계 MUST, Lane C 보고: #94 createHandoff TODO) | b, c (MUST) | 검증 시험 채택 L-2(DEC-135), T53 |
| 판정 지점 상태(Lane C 보고): /authorize 와 AS 재개의 동의·세션 수명, 핸드오프 소비 미구현 | 구현 계획 밖 (구현 누락으로 추적) | 채택 L-1(DEC-135), §3.10 판정 표 |

- e 의 분산락 없는 방법: 재조정은 계정마다 §3.10 I0 계정 행 잠금(`SELECT ... FOR UPDATE`) 아래에서 처리하고, 사본 쓰기는 I2 조건부로 한다. §3.6 은 실행이 겹쳐도 안전하다고 한다. DB 실행 기록(조건부 갱신 기반)은 계약에 근거가 없어 "결정 필요"(D-F)다.

### H.3 g 운영자 인증·인가 계약 확인 (2026-12-11, 읽기 전용 검색)

> 2026-12-11 Owner 채택(DEC-136): 별도 운영자 HTTP API를 만들지 않고, 승인된 runbook으로 Core 메서드를 수동 호출하며 호출마다 감사 기록을 남긴다. 아래는 계약 확인 기록이며 운영자 인증·인가 계약은 아직 없다.

- harness-foundation-docs: 운영자(admin/operator) 인증·인가 계약은 없다. 근접 문구는 두 가지다. ADR-0021 의 감사 원장 조회 권한("명시적으로 인가된 ADMIN / SECURITY Human Principal", ADR-0021 606행 부근)과 shared-audit-event-contract.md 의 `roles` 값 `ADMIN`이다. 둘 다 감사 조회·감사 이벤트 값이며, Dev AI 자격 부여·회수 API 의 인증 계약이 아니다.
- platform-services: 운영자 인증·인가 계약이나 코드 근거를 찾지 못했다(운영자 권한 문구 검색 무일치).
- shared-ai-architecture: 운영자 인증·인가 문구 무일치.
- 결과: DEC-136 채택. 운영자 HTTP API 는 만들지 않고, 승인된 runbook 으로 Core 메서드를 수동 호출하며 호출마다 감사 기록을 남긴다. 운영자 인증·인가 계약은 여전히 없다.

### H.4 기존 계정상태 스위치 기본 OFF 근거

- platform-services `platform-core/identity/src/main/java/com/ranikunlabs/platform/identity/IdentityAccountStatusProperties.java` 의 Javadoc: "Everything is disabled by default." 설정 키는 `platform.identity.account-status.enabled`다.
- 계약 본문에는 같은 문장이 없다. 결정 필요 D-E 로 남긴다.

## 부록 I. RPL-447·RPL-464 가입·해제 Handoff 계약 추가 위치 (2026-12-14)

| 내용 | 위치 |
|---|---|
| `shared_signup` 레코드, 멱등 가입, 티켓 재발급·세대, 부분 실패 복구, `getSignupState`, Beta 티켓 전달 추천안·대안, 활성화 조건(OFF), Owner 결정·UNKNOWN 목록 | §3.11 (§3.11.1~§3.11.9) |
| `purpose = beta_signup` Handoff 검토(사용 불가, 예약값) | §3.11.7, §10.2.b `purpose` 표 |
| 해제 Handoff(`purpose = disconnect`), purpose 별 필드·조건식, 재시도, Core 중지, 네트워크·IAM 근거 | §10.2.b |
| `purpose`·`disconnectKey` 속성, login_bridge 조건식 `purpose` 추가 | §17.2.b |
| 해제 진입점 반영 | §10.2.a 활성화 차단 전제 P3, §17.7.b F절 |
| T8 확장 (아)~(타) | §10.2.b, §17.7 T8, §17.7.a T8 |
| 외부 Delta 검수(26aa76e) 반영 2026-12-14: I-R2-01 `getSignupState` 소비자 동작 표·#452 변경 목록 §3.11.6, I-R2-02 해제 재시도 재시작 경로 §10.2.b (너), §10.2 (h)(iv), §10.2.a P3 | §3.11.6, §10.2.b |
| 외부 검수 R1(c700f60) 반영 2026-12-14: R1-M01 처리 순서 §3.11.7, R1-M02 `getSignupState` §3.11.1·§3.11.6, R1-M03 만료 정본 §3.11.2·§3.11.3, R1-m01 전환·롤백 §10.2.b, R1-m02 소유권·입력 계약 §3.11.6·§3.11.7, R1-N02 §10.2.b (거), 해제 브라우저 결합과 표시 규칙 §10.2.b | §3.11, §10.2.b |
| 기존 §3.10(devAiAccess)·§3.3·§3.5·§10.2 (f)(h)(k), CLOSED 된 RPL-447 W·TTL 계약 | 변경 없음 |


## 부록 J. 2026-12-17 Owner 결정 후속 개정 (RPL-446, DEC-158~DEC-167, 발효 승인 DEC-170)

> 제목 정정(2026-12-18): 기존 제목의 'DEC-158~DEC-163'은 J.8 의 DEC-164~DEC-167 을 빠뜨린 표기였다. 본문 범위는 DEC-158~DEC-167 이다. 번호 점검은 J.9 에 둔다.

**상태.** Owner 가 2026-12-18 에 이 부록의 발효를 승인했다(DEC-170, 승인 묶음 A2). 그 뒤의 개정은 각 문장에 적은 결정 번호를 따르며, 효력은 `main` 병합 때 생긴다(DEC-179). **[제안·미결]** 과 **UNKNOWN** 항목은 이 승인으로 확정되지 않는다. 표기 규칙은 다음과 같다. **[확정]** 은 2026-12-17 Owner 결정 원문 범위다. **[제안·미결]** 은 작성자 제안이며 Owner 확인 전에는 활성화·구현하지 않는다. **UNKNOWN** 은 저장소·계약에서 확인하지 못한 값이다. 값을 만들어 넣지 않는다. **[작성자 확정안]** 은 작성자 제안 값이며 Owner 문자열 확인 전 활성화 금지다.

### J.1 토큰 전달과 CORS credentials (DEC-158)

**[확정]**
- Refresh 는 HttpOnly·Secure 쿠키, Access 는 메모리 보관 + Bearer 다(§4.9 유지).
- 승인된 Dev AI FE Origin 에 한해 CORS credentials 를 허용한다. wildcard Origin 과 credentials 의 조합은 금지한다. CSRF·Origin 검증을 유지한다.
- 쿠키 `Domain` 은 최소 범위(§4.9 의 host-only 안과 양립)이고, 쿠키 이름은 기존 제품 쿠키와 분리한다.
- Access 쿠키화는 이번 출시 범위에서 제외한다(§4.9 "선택 사항" 기록은 구현하지 않는다).
- **적용·활성화 조건(MUST).** credentials 는 Dev AI 전용 로그인·refresh·로그아웃 경로와 부록 O 의 세 경로에만 적용한다. 제품(Carelog·Finance) 경로와 기존 3개 경로에는 열지 않는다. 활성화는 엔드포인트 경로와 SameSite 가 확정되고 §10.2.b 의 별도 Owner Gate 를 통과한 뒤에만 한다. 이 결정은 허용 방향의 확정이며 활성화 승인이 아니다.
- 대체 범위: §4.9 의 "CORS credentials(작성자 제안 · Owner 확인 전 활성화 금지)" 항목 중 원문 문장 "확정 전까지 Dev AI 경로에 credentials 를 열지 않는다." 부분은 이 확정으로 대체된다. 허용 대상은 승인된 FE Origin 으로 한정된다. 2026-12-15 CORS 형태 기록(3개 경로, credentials 없음)은 그대로 유지하는 추가 규칙이다.

**미결 (UNKNOWN·NOT_RUN)**
- SameSite 값. 실제 FE·API 의 scheme·site 관계를 확인한 뒤 확정한다. `SameSite=None` 을 기본으로 적용하지 않는다.
- 쿠키 이름 구체 값·`Path`(§4.9 의 (가)/(나) 택일), 승인된 FE Origin 실제 값, Dev AI 로그인·refresh·로그아웃 엔드포인트 경로와 제품 `/api/v1/auth/login` 분리 여부.
- 해제 화면 재로그인 유지·폐지(DEC-157 미결 그대로).

### J.2 로그아웃 범위와 Access 잔존 시간 (DEC-159)

**[확정]**
- 일반 Dev AI 로그아웃은 현재 로그인 Family 만 폐기한다.
- 전체 기기 로그아웃, 계정 차단, 자격 회수, MCP 연결 해제는 별개 Use Case 다. 일반 로그아웃이 이들을 대신하지 않고, 이들이 일반 로그아웃을 대신하지 않는다.
- Finance·Carelog 의 로그아웃 계약(§9)은 바뀌지 않는다. §9.1 의 "폐기 3종"과 §9.2 순서는 제품 경로 계약으로 그대로다. 위 §3.10 UNKNOWN (5)(Dev AI 로그아웃에 제품 §9 폐기 3종을 적용할지)는 "적용하지 않고 Family 폐기만"으로 방향이 정해졌다. 엔드포인트·응답 형태는 미결이다.
- Refresh 폐기는 이미 발급된 Access 의 즉시 무효화가 아니다. 이 계약은 둘을 같은 효과로 설명하지 않는다.
- 제품 로그아웃의 계정 전체 `revokedAfter` 상승은 Dev AI refresh 도 거부한다(기존 §2.1 Dev AI 로그인 세션 서술과 §3.10 판정 조건, 98·366행 부근). 이는 제품 로그아웃의 효과이며 일반 Dev AI 로그아웃(Family 만)의 범위를 넓히지 않는다.

**Access 최대 잔존 시간 (UNKNOWN)**
- 계약에 Dev AI access 의 수명 값이 없다. §3.10 발급 클레임 집합은 `exp` 를 싣는다고만 쓰고 값을 정하지 않으며, §3.10 은 "이미 발급된 access 의 즉시 무효화는 수신자 검증 경로에 달려 있으며 보장하지 않는다(UNKNOWN)"로 남겨 두었다.
- 인접 값이지만 같지 않은 것: MCP access 30분(§4.2, §10.2.d 잔여 위험)은 MCP Opaque 토큰이다. 제품 Access TTL(§9.8)은 환경변수 설정이며 실제 DEV 값이 UNKNOWN 이다. 어느 쪽도 Dev AI access 의 근거로 쓰지 않는다.
- 따라서 일반 로그아웃 뒤 Dev AI Access 는 자기 `exp` 까지 유효할 수 있고, 그 최대 시간은 Dev AI access 수명이 정해질 때까지 UNKNOWN 이다. [후속 DEC-164: Access 수명 30분 확정으로 최대 잔존 시간은 30분(시계 오차 허용 적용 시 +O-2), 부록 J.8] **[제안·미결]** Dev AI access 수명 값을 구현 전에 계약에 명시하고, 짧은 수명으로 잔존 위험을 제한하는 안을 우선 검토한다(리소스 서버 측 `jti` 폐기 목록은 요청마다 조회 비용을 늘리므로 별도 Owner 결정 대상이다). 값은 제안하지 않는다(근거 없음).

### J.3 자격 자동 복구 — 부여 대기 표식 (DEC-160)

> [2026-12-18 Owner 결정으로 대체(DEC-176): 이 절의 자동 복구와 `GRANT_PENDING#` 표식은 폐기한다. 이메일 인증 완료는 GRANTED 를 쓰지 않는다. 아래 원문은 이력이다.] [DEC-182 로 일부 대체: 이메일 인증 전이는 GRANTED 를 쓴다(§3.10 "Open Beta 기본 이용 자격"). 자동 복구와 표식의 폐기는 유지한다] `GRANT_PENDING#` 은 이메일 confirm 에서 쓰지 않고, 다른 쓰기 경로도 계약에 없다(운영자 부여는 version 조건만 쓴다). 키 이름은 재사용하지 않는다.

§3.10 "자동 부여 실패 후 자동 복구 경로 [제안 · Owner 결정 대기]" 블록의 방향을 다음처럼 확정하고, 이름만 제안으로 둔다.

**[확정]**
- 부여 대기 표식은 Dev AI 가입·인증 완료 과정이 만든 것만 쓴다. 표식이 없거나 판정이 불가하면 부여하지 않는다(fail-closed).
- 재시도는 Dev AI 전용 로그인 또는 별도 복구 Use Case 에서만 한다. Finance·Carelog 로그인 경로에서는 자격을 조회하지도 바꾸지도 않는다(조건 f, DEC-101 유지).
- 재시도 때 Open Beta 자격 조건을 다시 검사하고, `accountStatus = ACTIVE`·`version`·미완료 `REVOKE_PENDING#` 없음을 다시 확인한다. `REVOKED` 계정을 자동으로 다시 부여하지 않는다(`attribute_not_exists(devAiAccess)` 조건 유지). 이미 `GRANTED` 이면 쓰지 않는다.
- 요청당 재시도 상한을 유지한다. 새로운 범용 복구 프레임워크는 만들지 않는다.
- **[제안·미결] 구체 값(작성자 제안, Owner 원문은 "요청당 재시도 상한 유지"까지).** 상한 값은 "요청당 1회"로 제안한다. 배치·스케줄러 재시도는 금지하는 안을 제안한다. 두 값은 Owner 확인 전 확정이 아니다.
- 대체 범위: 기존 (b)의 "다음 로그인 등 자동 재시도는 두지 않는다"와 DEC-154 의 "회복은 운영자 부여만"은, 위 Dev AI 경로 재시도(상한 값은 위 제안)에 한해 대체된다. 운영자 부여(RPL-537)는 재시도로 회복되지 않는 계정의 예외 복구로 남는다.

**[제안·미결] 표식 키 (Owner 확인 전 구현·IAM 반영 금지)**
- pk `GRANT_PENDING#<accountId>`, sk `GRANT`. 속성은 `createdAt`·`resolvedAt` 이며 Delete 없음, 미완료 = `resolvedAt` 없음. 기존 `REVOKE_PENDING#<accountId>`/`REVOKE`(§3.10, 설계 §4.2)와 대칭이다.
- 충돌 확인: 설계 §4.2 키 목록에 `GRANT_PENDING#` 접두는 없고 `ENT#<product>`(제품 자격 이력)와도 겹치지 않는다. pk 접두가 다르므로 기존 키 규칙과의 충돌은 발견하지 못했다. 대안 이름은 필요하지 않다고 본다. 이 확인은 문서 대조이며 구현 시험은 NOT_RUN 이다.
- 쓰기 조건과 `REVOKE_PENDING#` ConditionCheck 는 기존 자동 부여 트랜잭션을 재사용한다. 부여 성공 시 `resolvedAt` 설정 방식(같은 Transact 에 포함할지)은 구현 PR 이 정하고 계약을 개정한다(UNKNOWN). 새 IAM 쓰기 권한이 필요한지는 §17.3 대조 전까지 UNKNOWN 이다.
- [후속 DEC-166: `GRANT_PENDING#` 접두 확정, 키 모양 sk 는 작성자 확정안, 부록 J.8] 표식을 만드는 시점이 이메일 인증 Transact(`INACTIVE → ACTIVE`)와 같은 트랜잭션인지 별도 쓰기인지도 구현 PR 이 정한다. 같은 트랜잭션이면 조건 f(인증 Transact 는 `devAiAccess` 를 쓰지 않음)와 충돌하지 않는지 대조가 필요하다(UNKNOWN).

### J.4 MCP 클라이언트·scope (DEC-161)

**[확정]** 초기 지원은 Claude·ChatGPT 를 우선한다. 최소 권한 후보는 `mcp:read` 다. 기존 OAuth 호환성 계약(§10.2, G5)은 줄이지 않는다.

**확인 결과 (UNKNOWN)**
- 실제 `clientId` 값, 등록 방식(사전 등록·CIMD 등), 요청 scope, G5 고정 표의 값은 이 저장소의 계약·결정 기록·설계에서 확인하지 못했다. 계약은 G5 표의 실제 값을 "구현 전 Owner 가 확정한다(UNKNOWN)"로 남겼고(§10.2 G5), CIMD 실제 fetch 는 NOT_RUN 이다(§4.6 인근). Claude·ChatGPT 의 자동 재연결 여부도 UNKNOWN 이다(§10.2.c).
- `clientId` 를 만들어 넣지 않는다. 확인할 곳은 MCP 서버 저장소의 클라이언트 등록 구조(계약 G5 가 "기존 클라이언트 등록 구조가 있으면 우선 재사용"으로 지목)다. 이 후속 브랜치 범위 밖이며 NOT_RUN 이다.
- `mcp:read` 는 G5 정규화(허용 문자 `[A-Za-z0-9_.:-]`, 1–64자)에 형식상 맞는다. 다만 Claude·ChatGPT 가 실제로 이 scope 를 요청하는지는 UNKNOWN 이다.
- [제안 · 발효 전 · 기본 꺼짐 · RPL-633] 문서 허브의 권한 두 개는 `mcp:read` 와 별개다. 부록 T.
- **[제안·미결]** G5 고정 표에 넣을 후보 행은 Owner 가 실제 clientId·scope 를 확정한 뒤에만 작성한다. 지금은 표를 채우지 않는다.

### J.5 신규 Dev AI 로그인 ID 정규화 (DEC-162)

**[확정]** 신규 Dev AI 로그인 ID 는 ASCII 기반으로 정규화한다. 이메일·표시 이름에는 같은 ASCII 제한을 일괄 적용하지 않는다. [후속 DEC-166: 허용 문자 `[a-z0-9._-]`·길이 4~32자도 확정. 아래 표의 나머지 항목은 작성자 제안 유지, 부록 J.8]

**[제안·미결] 구체 규칙 (작성자 제안, Owner 확인 전 활성화 금지)**

| 항목 | 값과 규칙 |
|---|---|
| 허용 문자 | 정규화 후 `[a-z0-9._-]`. 비 ASCII 문자는 변환(transliteration)하지 않고 거부한다 |
| 길이 | 4~32자(정규화 후) |
| 형태 | 첫 글자와 끝 글자는 영숫자. `..`·`__`·`--` 같은 연속 구분자와 공백은 거부한다 |
| 대소문자 | 입력의 ASCII 대문자를 소문자로 바꿔 저장·잠금·로그인 조회에 같은 값을 쓴다. 표시용 원문은 저장하지 않는다(또는 구현 PR 이 결정) |
| 정규화 시점 | 가입 요청과 로그인 요청 입력 경계에서 1회, 서버가 한다. 클라이언트 정규화에 의존하지 않는다 |
| 유일성 | 정규화된 값으로 `LOGIN#<normalized>` 조건부 Put 을 가입 Transact 에 포함한다(§3.10 가입 원자성). 충돌은 409 계열이다 |

**영향 서술**
- 이메일(`EMAIL#`)·표시 이름은 이 규칙을 따르지 않는다. 이메일 정규화는 기존 설계 규칙이 정한다.
- 기존 계정과의 충돌: 설계 §4.2 는 `LOGIN#<loginId>` 로 잠금을 두지만 기존 로그인 ID 의 허용 문자·대소문자 규칙은 이 저장소에서 확인하지 못했다(UNKNOWN). 기존 키가 대문자나 비 ASCII 를 포함하면 새 규칙의 소문자 키와 키 공간에서 충돌하지 않아 "겉보기에 같은 ID" 가 공존하는 위험이 있다. 활성화 전에 기존 `LOGIN#` 키의 소문자 정규화 충돌 사전 검사(설계 §7.2 와 같은 Validate 단계)를 둘 것을 제안한다(제안·미결).
- 호환성 **[제안·미결]**: 기존 계정의 로그인은 이 규칙으로 바꾸지 않는 안을 제안한다(제품 로그인 응답 불변, DEC-101). 기존 계정에 소문자 조회를 적용할지도 미결이다. Owner 확정 전에는 어느 쪽도 확정이 아니다.

### J.6 이메일 유일성 잠금 키 (D8, 제안·미결, DEC-163)

**현재 계약 확인 (사실)**
- 설계 §4.2 는 이메일 유일성 잠금을 pk `EMAIL#<normalized>`, sk `OWNER` 로 정의한다. 정규화된 이메일 평문이 DynamoDB 파티션 키 값이다. 계약 §3.10 가입 원자성도 같은 `EMAIL#` 잠금을 쓴다. 같은 평문 이메일은 `PROFILE.primaryEmail` 속성과 `EXT#` 잠금의 `emailSnapshot` 에도 있다. 키 값은 속성과 달리 조건 실패 메시지, 로그, CloudTrail 데이터 이벤트 등 운영 도구에 그대로 나타날 수 있다(노출 경로의 실제 활성 여부는 UNKNOWN).
- 이미 계약에 있는 HMAC 선례: `shared_signup.owner_hmac = HMAC-SHA256(키, 정규화한 이메일)`(§3.11.2, D-5 승인). 이 키는 Identity 만 계산하고 Beta 와 공유하지 않는다.

**[제안·미결] 비교**

| 안 | 장점 | 한계 |
|---|---|---|
| 현행 평문 | 단순. 운영자 조회가 쉽다 | 키·로그에 이메일 평문 노출 |
| 키 없는 SHA-256 | 평문 노출 제거, 키 관리 없음 | 이메일은 후보 집합이 작아 사전 대입으로 되돌려진다. 노출 완화가 약하다 |
| 키 기반 HMAC-SHA256 (최소 변경안) | 키 없이는 추측 검증 불가. §3.11 선례와 같은 방식 | 키 관리·회전 비용이 생긴다 |

**제안하는 최소 변경(확정 아님)**
- 키: pk `EMAIL#<keyId>#<hex(HMAC-SHA256(K_email, normalized))>`, sk `OWNER`. 입력은 현행과 같은 정규화 값이다. `owner_hmac` 용 키와 분리(도메인 분리)하는 안을 제안한다. 같은 키를 쓰면 한쪽 유출이 다른 쪽에 번진다(결정 대기).
- 키 보관: Identity 경계 안에서만(Secrets Manager 값 또는 KMS HMAC 키). 키 값은 이 문서에 쓰지 않는다. KMS HMAC 은 키가 KMS 밖으로 나오지 않지만 호출마다 KMS 의존이 생기는 트레이드오프가 있다(지연·비용은 UNKNOWN, 측정 NOT_RUN).
- 회전 영향: pk 가 키에 의존하므로 회전하면 모든 `EMAIL#` 잠금 키가 바뀐다. 회전 중 유일성은 이전 `keyId` 키를 함께 확인해야 보장된다(같은 Transact 의 ConditionCheck 로 이전 키 부재 확인). 전량 재키잉은 별도 이전 작업이며 Query 권한 없이는 어렵다(§3.10 UNKNOWN (6) 의 IAM 한계와 같은 계열). 사고 대응이 아닌 정기 회전은 하지 않는 안이 단순하다. 선택은 Owner 결정이다.
- 운영자 이메일 조회: 입력 이메일로 같은 HMAC 을 계산해 조회하므로 키 접근 권한을 가진 경로만 가능하다. 키 없이 키 값 목록 열람으로 이메일을 복원할 수 없게 된다.
- 한계: `PROFILE.primaryEmail` 평문 속성은 그대로이므로 이 변경은 키·로그 노출만 줄인다. 속성 암호화는 이 제안 범위 밖이다.
- [후속 DEC-167: HMAC-SHA256 방향과 서명 키 분리가 확정됐다. 아래 키 형식·보관·회전·이전은 작성자 제안 그대로 미결, 부록 J.8] 이 절 전체가 제안이며 DEC-163 은 proposed 다. 기존 `EMAIL#` 키 이전, Cutover 와의 순서, IAM, 테스트는 모두 미정·NOT_RUN 이다.

### J.7 변경 위치 요약

| 내용 | 위치 |
|---|---|
| 토큰 전달·CORS credentials 확정 | §4.9 후속 주석, 부록 J.1 |
| 로그아웃 범위·Access 잔존 | §9 후속 주석, 부록 J.2 |
| 자격 자동 복구 표식 | §3.10 후속 주석, 부록 J.3 |
| MCP clientId·scope | §10.2 G5 후속 주석, 부록 J.4 |
| 로그인 ID | 부록 J.5 |
| 이메일 키 제안 | 부록 J.6 |
| 2차 결정(Access 30분·쿠키·경로·표식·로그인 ID·HMAC) | 부록 J.8 |
| 결정 기록 | `docs/decisions/decision-log.md` DEC-158~DEC-167 |

### J.8 2차 결정 (Owner 2026-12-17, DEC-164~DEC-167, 발효 승인 DEC-170)

이 절은 계약 문장이다. 표기는 부록 J 머리와 같다.

**[확정] (Owner 원문 범위)**
- Access: Dev AI 전용 JWT, 수명 30분. 서명 키는 Dev AI 전용(Finance 참조 키·제품 HMAC 키와 분리). Refresh: DEC-157 D7 확정안 유지.
- `iss` 는 Identity 고정 발급자 URI, `aud` 는 Dev AI 전용 리소스 식별자다. iss·aud 문자열이 Owner 확인되기 전에는 Dev AI Access 발급을 활성화하지 않는다(MUST, 이 절 자체 규칙. 문자열은 아래 작성자 확정안).
- 일반 로그아웃 뒤 이미 발급된 Access 의 최대 잔존 시간은 30분(시계 오차 허용 적용 시 +O-2)이다(DEC-159 의 UNKNOWN 해소). 검증자의 시계 오차 허용(O-2 10초) 적용 여부는 UNKNOWN 이다. [2026-12-18 · A11 확정 표기] 시계 오차 설정값은 구현 기준 기본 10초, 상한 30초다(PR #108). 검증자 코드가 이 값을 실제로 적용하는지의 확인과 실측은 UNKNOWN·NOT_RUN으로 남긴다. Refresh 폐기가 Access 를 즉시 무효화하지 않는다는 점은 그대로다.
- 쿠키 `__Secure-devai_refresh`, HttpOnly·Secure, `Domain` 미지정(host-only), `Path` 는 Dev AI 인증 API 에 필요한 최소 공통 경로. SameSite 는 실제 same-site 관계 확인 뒤 `Lax` 우선. 승인된 Origin 에 한해 credentials, CSRF·Origin 검증. §4.9 의 쿠키 이름·Path 택일 (가)/(나) 는 이름 확정과 `Path` 한정(나 계열)으로 해소되며 `__Host-` 접두 안은 쓰지 않는다.
- Dev AI 인증 엔드포인트는 기존 API 버전·라우팅 규칙에 맞춰 제품 경로와 분리한다. 기존 Finance·Carelog·MCP 세션 계약은 불변이다.
- [2026-12-18 Owner 결정으로 대체(DEC-176): GRANT_PENDING# 폐기] 자동 복구 표식 이름 `GRANT_PENDING#`. 신규 로그인 ID 허용 문자 `[a-z0-9._-]`, 4~32자.
- 이메일 인덱스 키는 HMAC-SHA256 방향이며 HMAC 키는 서명 키와 분리한다. 이메일 평문을 인덱스 키·로그·감사 기록에 불필요하게 노출하지 않는다.
- 활성화 조건은 J.1 그대로다. 구현은 Draft 로 진행할 수 있으나 미발효 계약에 의존하는 코드의 병합·활성화는 금지다.

**[작성자 확정안] (Owner 가 방향을 정했고 문자열·경로는 기존 규칙에서 도출. 기존 코드에는 같은 값이 없다 = UNKNOWN. Owner 문자열 확인 전 활성화 금지)**
- `iss = urn:ranikunlabs:identity:devai`, `aud = devai-identity-api`. 해제 전용 Access(O.5)는 같은 `iss` 와 `aud = devai-identity-disconnect` 를 쓴다. 연결 해제 요청에서만 받아들인다. 근거: Gateway Finance 참조 검증기가 `iss = urn:ranikunlabs:identity:finance:reference`, `aud = finance-journal-reference`, 수명 상한 300초를 고정한다(`FinanceReferenceProfileGuard.kt:20-24`, `FinanceReferenceJwtVerifier.kt:51`). 같은 `urn:ranikunlabs:identity:<대상>` 규칙을 따르고 다른 `aud` 를 써서 Finance 경로에서 거부되게 한다(30분 수명도 300초 상한과 맞지 않는다). OAuth·MCP 의 `https://oauth.devai.ranikunlabs.com`(`OAUTH_ISSUER`)과 MCP 리소스 식별자와는 값·용도가 다르다.
- [DEC-177 · 2026-12-19 Owner 결정] 위 `iss`·`aud` 문자열(`urn:ranikunlabs:identity:devai`, `devai-identity-api`)을 Owner 가 확정했다. 발급 활성화는 J.1 조건과 발효 승인 뒤에만 한다.
- access 클레임은 `iss`, `aud`, `sub`, `jti`, `iat`, `exp` 로 한다(§3.10 클레임 집합에 `iss`·`aud` 를 더한다. 제품 클레임 금지 유지). 연결용 최근 인증 시각 `login_at` 과 로그인에 묶인 연결 요청 `login_interaction`(부록 M.3), `login_method`·`login_ref`·`login_completed_at`(M.7.2)을 더한다.
- 엔드포인트(모두 POST, 기존 `/api/v1/auth/dev-ai/*` 규칙): `/api/v1/auth/dev-ai/signup`, `/api/v1/auth/dev-ai/email-verification/request`, `/api/v1/auth/dev-ai/email-verification/confirm`, `/api/v1/auth/dev-ai/session/login`, `/api/v1/auth/dev-ai/session/refresh`, `/api/v1/auth/dev-ai/session/logout`. 쿠키 `Path=/api/v1/auth/dev-ai/session` 이면 쿠키는 세션 3개 경로에만 실리고 가입·인증·동의 경로에는 실리지 않는다. Gateway 의 공개 경로 목록(`AuthPublicRequestMatcher.kt:33-36`)과 CORS 허용 목록(`DevAiCorsConfiguration.kt:59-64`)에는 아직 없으므로 구현 PR 에서 추가하되 활성화는 J.1 조건 이후다.
  - 6개 경로의 CORS 허용과 공개 경로 추가는 §10.2.b 세 경로 규칙의 개정이며, J.1 조건과 같은 Owner Gate 뒤에만 반영한다.
  - credentials 는 session 세 경로와 부록 O 의 세 경로에만 적용한다(J.1). 부록 O 의 세 경로를 공개 경로, CORS, 속도 제한 목록에도 더한다.
  - 부록 P.2 의 재설정 두 경로도 공개 경로, CORS, 주소별 제한 목록에 더한다. credentials 는 허용하지 않는다.
  - M.7.4 의 연결 확인 코드 두 경로를 CORS 목록에 더한다. Bearer 가 필수이므로 공개 경로에는 넣지 않는다. credentials 는 허용하지 않는다.
  - `login_method=google` 인 세션의 `session/refresh` 응답에만 표시용 `maskedEmail` 을 더한다. 이메일 세션의 응답은 바꾸지 않는다(M.7.6).
  - `session/login` 요청에 선택 필드 `interactionUid` 를 더한다. Claude 연결 때문에 로그인할 때만 화면이 보낸다. 없으면 기존 로그인과 같고, 형식이 틀리면 계정 확인 전에 400 `INVALID_REQUEST` 다. 로그인 성공·실패 응답(DEC-184)은 이 필드 때문에 달라지지 않는다. 새 필드를 모르는 서버는 요청을 거부하므로 **서버를 화면보다 먼저 배포한다(MUST)**. 상세는 부록 M.3·M.5 다.
- 오류 코드는 기존 코드를 재사용한다: 400 `INVALID_REQUEST`, 401 `UNAUTHENTICATED`, 403 `CSRF_INVALID`, 403 `DEV_AI_NOT_GRANTED`(refresh·동의·연결 경로. `session/login` 은 쓰지 않고 401 `UNAUTHENTICATED` 로 답한다, DEC-184, §3.10.a), 503, 500 `GENERAL_FAILURE`. refresh 실패는 §4.8 의 `invalid_grant`, 판정 불가는 503 `temporarily_unavailable` 이다. 가입 유일성 충돌은 409 계열(§3.10)이다.
- HMAC 키 형식: pk `EMAIL#<keyId>#<hex(HMAC-SHA256(K_email, 정규화 이메일))>`, sk `OWNER`. `K_email` 는 서명 키·`owner_hmac` 키와 분리하는 안을 제안한다. 키 값은 문서에 쓰지 않는다.
- HMAC 영향: (1) Secret — Identity 경계 안에서만 접근, 로그·오류 메시지에 키·평문 미기재. (2) 회전 — pk 에 키가 들어가므로 회전하면 잠금 키가 바뀐다. `keyId` 를 키에 넣고 회전 중에는 이전 `keyId` 키 부재를 같은 Transact 의 ConditionCheck 로 확인해야 유일성이 유지된다. 전량 재키잉은 별도 이전 작업이다.
  - 여러 번 회전한 경우 유일성 확인이 어느 `keyId` 범위까지 가야 하는지는 미결이다(UNKNOWN).
  - 이전 `keyId` 로 걸린 잠금이 남아 있으면 같은 이메일의 새 가입이 막힐 수 있다(가용성 영향). 이전 완료 전까지의 처리는 미결이다.
  - 운영자 조회는 유효한 모든 `keyId` 로 각각 계산해 조회해야 한다. (3) 유일성 잠금 — 가입 Transact 의 `EMAIL#` 조건식(`attribute_not_exists(pk) OR (attribute_not_exists(verifiedAt) AND pendingExpiresAt < :now)`)은 키 값만 바뀌고 조건은 같다. 정규화 규칙이 바뀌면 같은 이메일이 다른 키가 되므로 정규화는 고정하고 변경하면 이전 작업이 필요하다. (4) 감사·로그는 `accountId` 로 식별하고 이메일 평문과 HMAC 전체값을 남기지 않는 안을 제안한다.

**미결·UNKNOWN**
- SameSite 최종값(cross-site 이면 `Lax` 불가, 실측 NOT_RUN), 승인된 FE Origin 실제 값, 쿠키 `Max-Age`(제안: 회전 때마다 유휴 30일, 절대 만료를 넘지 않음), 추가 CSRF 방어 방식(제안: Origin 정확 일치 + `Content-Type: application/json` + 사용자 지정 헤더).
- Access 서명 알고리즘·`kid` 규칙·키 보관 위치·환경변수 이름, 시계 오차 허용 적용(설정값 10초·상한 30초는 PR #108 기준으로 확정, 검증자 적용 코드 확인은 UNKNOWN).
- 복구 Use Case 진입점(로그인 vs 별도 호출)과 상한 구체 값, 경보 임계값, `GRANT_PENDING#` 쓰기 시점. [2026-12-18 Owner 결정으로 대체(DEC-176): 자동 복구가 폐기되어 이 미결은 닫힌다.]
- 이메일 정규화 규칙의 구체 내용, HMAC 키 보관·회전 주기·기존 키 이전, 평문 속성(`PROFILE.primaryEmail`, `EXT#` `emailSnapshot`) 처리, 가입 중복 응답에서 계정 존재 노출 여부.
- 해제 화면 재로그인 유지·폐지, MCP `clientId`·등록 방식·scope(J.4 그대로 UNKNOWN), 로그인 ID 사전 검사.


### J.9 DEC 번호 점검표 (2026-12-18)

| 번호 | 내용(결정 로그 제목 요지) | 계약 위치 | 점검 결과 |
|---|---|---|---|
| DEC-151 | RPL-422 기술 방향(Relational-first 등) | 계약 블록의 "DEC-151 예정" 표기 | 실제 DEC-151 은 RPL-422 결정이다. 계약 블록의 "예정" 표기는 옛 번호다. 발효 시 표기 정리 대상이며 중복은 아니다 |
| DEC-152·DEC-153 | 결정 로그에 항목 없음 | 없음 | 공백은 의도된 것이다. 구 번호 DEC-152 는 #116 PR 이, DEC-153 은 구 T1 브랜치가 써서 피했고, #116 내용은 DEC-156 으로 재부여했다(decision-log.md DEC-156 절의 원출처 줄). 확인 필요 표시는 해소됐다(2026-12-18) |
| DEC-154 ~ DEC-157 | 인증 계약, 동의 jti, 동의 화면, Refresh | §10.2·§4 | 중복 없음 |
| DEC-158 ~ DEC-163 | 토큰 전달·CORS, 로그아웃 범위, 자격 복구, MCP 방향, 로그인 ID, 이메일 키 제안 | J.1 ~ J.6 | 중복 없음 |
| DEC-164 ~ DEC-167 | Access JWT, refresh 쿠키, 복구 표식·로그인 ID 문자, HMAC 키 | J.8 | 중복 없음. 제목 범위는 위 정정으로 맞춤 |
| DEC-168 | V0.1 재인증·명시 동의, 재동의 생략 미적용 | §10.2 G1·1단계 앞·§10.2.c | 부록 J 밖에 본문이 있다 |
| DEC-169 | 2026-12-18 Owner 방향 수용 기록 | 승인 묶음 맨 앞 표 | 방향 수용만 기록. 발효 아님 |

## 부록 K. 2026-12-17 Owner 메시지 반영 위치 (RPL-446·RPL-447, 발효 전)

이 부록은 위 본문의 발효 전 개정 블록을 찾기 위한 색인이다. 규범은 본문 블록이다. 발효 승인은 `devai-v01-activation-bundle.md` 의 승인 묶음으로 따로 받는다.

| Owner 결정 | 본문 위치 | 상태 |
|---|---|---|
| 1. 첫 연결 오류 뒤 Claude 로 돌아가 다시 연결 안내 | §10.2.c RC-2(c) 블록 | 방향 확정, 안내 문구는 UX 검수 대상 |
| 2. 쿠키 없는 완료 화면 재진입은 오류 화면 유지, RC-2(c) | §10.2.c RC-2(c) 블록 | 방향 확정, 발효 전 |
| 3. 이메일 인증 시도 초과는 15분 임시 제한, 재발급 우회 금지 | §3.10.a | 기본값 확정, 설정값 UNKNOWN |
| 4. 가입 응답 계정 존재 비노출 | §3.10.a | 원칙 확정. 응답 형식은 2차로 대체됨(201 verification_required) |
| 5. 속도 제한은 Gateway·애플리케이션 기존 기능 우선 | §3.10.a | 원칙 확정 |
| 6. DEV 인증 코드 Adapter PROD 실행 금지 | §3.10.a | 절대 안전 경계 확정 |
| 7. OAuth Claude 우선, mcp:read, 실제 값 추측 금지 | §3.10.a, DEC-161, J.4 | 방향 확정, 값 UNKNOWN |
| 8. 시간 오차 허용 상한 30초 | §5.5 블록 | 30초 상한은 검토 지시, 기본값 미결정(Owner 결정 대기). 2026-12-18 확정 표기(§5.5): 기본 10초·상한 30초, 발효 전 |
| 9. REVOKED 신규 연결 금지, 폐기 경로 유지 | §3.10.a | 확정, 운영자 재부여와의 관계 Owner 확인 대기 |
| 10. MINOR-A 를 MAJOR 로 재분류, 활성화 전 해결 | §10.2 MINOR-A 블록 | 재분류 확정. 해결 문구는 2차로 대체됨(MINOR-A 해결 블록) |
| 계정 혼동 방지 (독립 검수 MAJOR) | §10.2 1단계 앞 블록 | 개정안. 계정을 가려서 표시하는 것은 Owner 결정됨(DEC-203, 2026-12-23), 발효 전 |
| 연결 Grant 0개 해제 결과 | §3.10.a, §10.2.a | 수정 방향 승인(DEC-183, 2026-12-22). 부재 확인 기록이 없으면 fail-closed 유지 |
| 2차: 로그인 세션 1회 재사용 표식 (수명 300초, 원자 소비) | §10.2 1단계 앞 블록 | 잔여 위험(R5-m1 동류) 해결 방향 a~d 는 Owner 결정 대기. 추천: 해결 전 승인 보류 [폐기·대체: DEC-168, 연속 인가 트랜잭션 AuthTx#(A23)가 대신함, 2026-12-18] |
| 2차: 가입 응답 201 통일, 409 폐지 | §3.10.a 가입 응답 블록 | 인증 API 998210e 독립 검수 통과. 안내 문구·ID 노출 수용·발송 방식은 Owner 결정 대기 |
| 2차: 해제 핸드오프 허용 (ACTIVE 는 devAiAccess=REVOKED 여도 200, 비 ACTIVE 는 403) | §10.2.c 2차 MINOR-A 블록 | 2차 구현 반영, 결정 아님. 발효 시 Owner 확인 |
| 2차: 시간 오차 기본값 | §5.5 3차 정정 블록 | 미결정. 계약 10초 대 구현 30초. 상한 30초는 검토 지시. 2026-12-18 확정 표기(§5.5): 기본 10초·상한 30초, 발효 전 |
| 2차: newerConnection·verifyOnly 응답 의미 | §10.2.c 2차 MINOR-A 블록 | OAuth 구현 2c7fe1ac 기준으로 기록. 구현 선택으로 발효 시 Owner 확인 |
| 3차: G1(b) 재동의 생략 A안 (8시간 안 유효 동의 재사용) | §10.2 G1 뒤 블록 | Owner 조건부 승인(2026-12-17), 발효 전 |
| 3차: 사용자별 변경 표식 (§10.2.c-4 개정안) | §10.2.c-4 뒤 블록 | 구현 반영. 원문 문장 대체는 Owner 확인 대기 |
| 3차: 계정 전환 시 이전 세션 분리 (503, 재연결 안내) | §10.2.c-6 | 구현 반영(Draft), 발효 전 |
| 3차: R5-m1 해결 방향 (a) 채택 | §10.2 1단계 앞 블록 (상태 갱신) | 구현 PR #517 검수 통과(5차 기재) |
| 4차: R5-m1 Owner 확정 (a)+명시 동의 확인, DEC-168 | §10.2 1단계 앞 블록 4차 항목 | 확정(V0.1 방향), 구현 PR #517(HEAD 7db9d3b…) 검수 통과. LoginOnce# 런타임 미사용·IAM 제거 확인(5차) |
| 4차: G1(b) 재동의 생략 V0.1 적용 범위 축소, DEC-168 | §10.2 G1 블록 4차 문단 | 생략 정책은 B안과 함께 향후 과제 |
| 3차·4차: 로그인 실패 제한 (10회 실패 900초, 상한 86400초 등) | §3.10.a 블록 4차 갱신 | 구현 반영(PR #108 HEAD a7ca0e65…, 미병합, 검수 4라운드 MERGE_READY gate). Owner 결정 대기 4건 |
| 3차: 시간 오차 구현 기본 10초·상한 30초 | §5.5 3차 구현 블록 | 구현 반영(PR #108, 미병합). 10초 확정 Owner 대기 |

## 부록 L. Dev AI Google 로그인 계약 (RPL-557, Owner 결정 2026-12-18, 전체 발효 승인 없음)

**상태.** 부록 L 전체의 발효 승인 기록은 없다(DEC-176 은 방향 결정). 부록 M·O 가 바꾼 문장과 그 전제가 되는 부분만 M·O 와 함께 효력이 생긴다. 나머지는 발효 전이며 구현 PR 의 검수 기준이다. 기능 플래그 ON(활성화)은 별도 Owner 승인 전에는 하지 않는다. 이 절은 Google 계정으로 로그인하거나 가입하는 경로만 정한다. 이메일 로그인, §3.10 자격 판정, §3.10.a 가입 응답, §3.5 의 기존 네 경로 문장, MCP OAuth 경로(§10.2 의 interactionUid·bindingHash·동의 흐름)는 바꾸지 않는다. §3.5 에는 (5) 경로 하나를 개정 블록으로 더한다(L.11).

**L.1 결정 근거 (출처 표기)**

[Owner 원문, RPL-557 2026-12-18]
- "Google로 계속" 버튼 하나로 신규 회원가입과 기존 회원 로그인을 모두 처리한다(일반 SaaS 방식). 별도 Google 가입 버튼은 없다. 처음 가입하는 이용자에게만 연령 확인과 약관 동의 화면을 보인다. [원문은 "별도 Google 가입 화면은 없다." 였다. 2026-12-23 부록 O 로 바뀜]
- 검증된 Google 이메일(email_verified=true)은 SES 이메일 인증을 생략한다. 기존 계정 중복과 안전한 계정 연결만 확인한다.
- Dev AI 웹 로그인과 MCP OAuth 동의 진입 로그인이 같은 Google 로그인 기능을 재사용한다.
- 회원가입·ACTIVE 와 Beta 이용 권한(GRANTED)은 분리한다. 두 가입 방식(이메일·Google) 모두 GRANTED 를 자동 부여하지 않는다. 권한은 기존 운영자 부여(RPL-537, §3.10 재부여)로만 준다. 신규 운영자 시스템은 없다. [2026-12-22 Owner 결정으로 대체(DEC-182): 이메일 인증 확인과 Google 신규 가입 때 GRANTED 를 쓴다(§3.10 "Open Beta 기본 이용 자격"). 신규 운영자 시스템이 없다는 점은 유지한다]
- Google 로그인은 기존 Identity(Identity Lambda, DynamoDB)에 최소 범위로 추가한다. 신규 인증 서버·DB 마이그레이션·새 테이블은 없다. 이메일 로그인은 유지한다.
- 이메일 소유권 검증에 필요한 최소 보안 조건만 확인하고, 기존 계정은 보호한다.

[Main 보충, 2026-12-18]
- 같은 이메일의 기존 계정에는 자동 연결하지 않는다(ADR-0024). 안내는 email_in_use 로 한다. 연결 기능은 후속이다.
- 권위 이메일 조건(§L.4 M1): 이메일 신규 가입·pending 인수·email_in_use 안내는 권위 이메일일 때만 한다. 권위 이메일은 도메인이 gmail.com 또는 googlemail.com 이거나 id_token 에 hd 클레임이 있는 경우다. 그 밖의 Google 계정은 가입하거나 인수하지 않고 general_error 로 끝내며, 사용자는 이메일 가입을 쓴다.
- 동의 진입값이 있으면 Google 로그인을 새로 하고, 연결 동의에는 M.7 연결 확인을 요구한다. DEC-168 의 재인증 조건에 대한 예외다(2026-12-23).
- 계정 판정 세부: pending 잠금 인수 범위, EXT#google#sub 키 재사용, OAUTHSTATE# 의 Identity 테이블 배치, FE 오류 코드 5종.

**L.2 작성자 기술 방향 (Owner 확정 아님)**
- 서버 측 OIDC: Authorization Code + PKCE(S256) + nonce. 브라우저에는 토큰·client secret 을 두지 않는다.
- 엔드포인트(GET): /api/v1/auth/dev-ai/google/start, /api/v1/auth/dev-ai/google/callback. 기존 /api/v1/auth/dev-ai/* 규칙을 따른다.
- 대안 버림: 기존 Kakao OAuth 계층(Redis·JPA 전제로 store=dynamodb 에서 켜지지 않음), Cognito·Spring OAuth2 Client(신규 인증 서버), FE GSI 팝업(JWKS 검증과 서드파티 스크립트 필요), 이메일 자동 연결(ADR-0024 위반, 계정 선점 공격).

**L.3 흐름**
1. 기능 플래그(PLATFORM_IDENTITY_DEVAIAUTH_GOOGLE_ENABLED)가 OFF 면 start, callback, 부록 O 의 세 경로 모두 404 다(작성자 제안, 라우트를 노출하지 않는다). [제안 · 발효 전 · RPL-673] OFF 면 start 만 승인된 웹 주소의 로그인 완료 화면으로 302 하고 결과값 `general_error` 를 준다. 돌아갈 주소는 서버 설정에서만 가져오고 요청 값을 쓰지 않는다(MUST). 로그인용 쿠키와 기록은 만들지 않는다. callback 과 부록 O 의 세 경로는 404 그대로다. 승인된 웹 주소가 없으면 start 도 404 다.
2. FE 의 "Google로 계속" 버튼은 start 로 전체 페이지 이동한다(302 응답이 필요하므로 XHR 을 쓰지 않는다).
   - 진입값 규칙: Google start 진입값은 §10.2 #116 쿼리 네 값(clientId·interactionUid·bindingHash·scope)을 따른다(Main 확정). 네 값은 모두 있거나 모두 없을 때만 받는다. 형식·길이·중복·알 수 없는 이름의 거부 규칙은 그대로 적용하며, 위반은 400 으로 거부한다. scope 의 형식은 §10.2 #116 G5 정규화 규칙을 따른다(허용 목록 검증의 출처는 OAuth /authorize 가 interaction 에 저장한 값이다).
   - 웹 로그인 진입(진입값 없음)은 쿼리가 없다.
   - start 는 RPL-450 속도 제한 적용 대상이다(출시 전 필수, 운영 세션 적용).
3. start 의 처리:
   - state(256비트 이상 난수), nonce(128비트 이상), code_verifier(PKCE). state 원문은 URL 에만 있고 서버에는 해시만 둔다.
   - 결합 쿠키 값(256비트 이상 난수)의 해시를 서버 상태에 둔다. 원문은 쿠키에만 둔다.
   - 서버 상태 OAUTHSTATE#<sha256(state)>(§L.5, Identity 테이블)에 nonce, code_verifier, 결합 쿠키 해시, 진입값, 생성(createdAt)·만료(expiresAt=createdAt+300) 시각을 쓴다. 진입값은 start 시점 값을 그대로 저장하고, callback 의 쿼리 값을 다시 믿지 않는다(변조 방지).
   - 결합 쿠키 __Secure-devai_google_state: HttpOnly, Secure, Domain 미지정(host-only), Path=/api/v1/auth/dev-ai/google, Max-Age=300, SameSite=Lax.
     - SameSite=Lax 이유: 콜백은 Google 에서 돌아오는 cross-site top-level GET 이다. Strict 면 쿠키가 전송되지 않아 로그인이 실패한다. None 은 쓰지 않는다.
   - Google authorization endpoint 로 302. redirect_uri 는 설정 고정값만 쓴다. 요청 값: response_type=code, scope=openid email profile, state, nonce, code_challenge, code_challenge_method=S256.
   - 진입값이 있으면 추가로 max_age=0 과 prompt=select_account 를 보낸다. 웹 로그인 진입은 prompt=select_account 만 보낸다.
   - `auth_time` 을 요청하는 claims 는 출시 동작에서 보내지 않는다(MUST NOT). DEV 실측 때만, 기본이 꺼진 DEV 전용 설정으로 보낸다. max_age 를 계속 보낼지는 실측 뒤 정하며 재인증 증거로 쓰지 않는다.
3-1. 재인증(M3): Google 문서의 prompt 값 목록에는 login 이 없다(작성자 확인). OIDC Core 3.1.2.1 에 따르면 max_age 를 요청하면 id_token 의 auth_time 이 필수다. 실제 Google 동작(auth_time 반환, 재인증 강제)은 DEV E2E 에서 확인하는 UNKNOWN 항목이다. 확인 전에는 활성화하지 않는다. max_age=0 을 보낸 사실만으로 재인증을 충족한 것으로 보지 않는다. 최근 재인증의 증거는 검증된 id_token 의 auth_time 뿐이다. 연결 동의는 재인증 증거가 아닌 M.7 연결 확인을 예외로 받는다.
4. callback (순서 고정, MUST):
   - (a) error 파라미터가 있으면 상태를 소비하고 완료·오류 경로(google_denied)로 302.
   - (b) state 해시로 조건부 소비 UpdateItem 1회: 조건 attribute_exists(pk) AND attribute_not_exists(consumedAt) AND expiresAt > :now. 갱신은 consumedAt = :now 와 REMOVE codeVerifier, ReturnValues = ALL_OLD(code_verifier 와 진입값을 소비와 같은 호출에서 받기 위해). 실패면 invalid_state. 소비에 DeleteItem 을 쓰지 않으며 Identity Lambda 의 IAM 을 넓히지 않는다(MUST NOT, §17.3).
   - (c) 결합 쿠키 해시를 상수 시간 비교한다. 불일치면 invalid_state. 소비된 상태는 되살리지 않는다. 트레이드오프: state 를 알고 있는 제3자가 1회를 먼저 소진할 수 있다(로그인 재시작으로 복구, 수용).
   - (d) token endpoint 에 code, code_verifier, client_id, client secret(Secrets Manager), redirect_uri, grant_type=authorization_code 를 보낸다. 실패면 서버 사유 token_exchange_failed 를 로그에 남기고 FE 에는 general_error. 응답 본문은 로그에 남기지 않는다.
   - (e) id_token 은 token endpoint 의 TLS 직접 응답에서만 받는다. 이 경우 서명 검증 대신 아래 claim 을 검사한다(OIDC Core 의 직접 수신 예외). 다른 경로로 받은 id_token 은 쓰지 않는다. 서명 검증 라이브러리는 추가하지 않는다. 이 예외를 바꾸려면 Owner 확인이 필요하다.
   - (f) claim 검사(MUST): iss 는 https://accounts.google.com 과 accounts.google.com 둘 다 허용한다(m2). aud == 설정된 client id, azp 가 있으면 == client id, exp > now − O-2, iat ≤ now + O-2, nonce 는 저장값과 상수 시간 비교 일치, email_verified 는 불리언 true 만 허용(문자열 "true" 거부), email 형식 확인, sub 비어 있지 않음. 실패는 서버 사유(id_token_invalid)를 로그에 남기고 FE 에는 general_error. email_verified 가 true 가 아니면 서버 사유 email_not_verified, FE 에는 general_error.
   - (f-1) auth_time 을 로그인과 동의 판정에 쓰지 않는다. 로그인은 끝내고, M.7 연결 확인이 없으면 Claude 연결 동의만 거부한다.
   - (f-2) 권위 이메일 조건(M1, §L.4): 이메일 도메인이 gmail.com 또는 googlemail.com 이거나 id_token 에 hd 클레임이 있어야 한다. 조건을 만족하지 않으면 신규 가입·pending 인수·email_in_use 안내를 모두 하지 않는다. 서버 사유 email_not_authoritative 를 로그에 남기고 FE 에는 general_error 를 보낸다. 사용자는 이메일 가입을 쓰면 된다. 이미 연결된 EXT#google#<sub> 로그인은 sub 기준이라 이 조건과 무관하다.
   - (g) 계정 처리: §L.4 표를 따른다. 신규 가입이면 계정을 만들지 않고 O.3 의 대기를 만든다.
   - (h) 계정이 ACTIVE 이고 devAiAccess = GRANTED 이면 기존 DevAiSessionService 의 세션 열기(openSession(accountId))를 재사용해 refresh 쿠키(__Secure-devai_refresh, DEC-165 규칙)를 심는다. access 는 쿠키나 URL 로 보내지 않는다(DEC-158). 신규 가입과 재동의는 확인 경로로 보내며, 확인이 끝난 응답에서 세션을 연다(부록 O). 그 밖의 302 목적지는 고정 FE Origin 의 완료 경로이고, 저장된 진입값(네 값)이 있을 때만 붙이며 같은 네 값을 되돌린다. 완료 후 동의 화면 또는 웹 홈 분기는 FE 소관이다(§L.10).
   - (i) 계정이 ACTIVE 가 아니거나 devAiAccess 가 GRANTED 가 아니면 세션을 열지 않는다. not_granted 로 FE 오류 경로에 보내고, FE 는 이용 권한이 없다는 안내를 보인다(DEC-182: 정상 가입자에게 승인 대기를 요구하지 않는다). 기존 403 DEV_AI_NOT_GRANTED 응답 규칙은 그대로다(비밀번호 로그인은 401 로 통일, DEC-184, §3.10.a. Google 경로의 not_granted 는 바뀌지 않는다). Google 신규 가입은 L.4a 에서 GRANTED 를 쓰고, 기존 계정 로그인은 자격을 쓰지 않는다.
   - (j) 결합 쿠키는 어느 분기에서든 Max-Age=0 으로 지운다.
   - 모든 리다이렉트 목적지는 설정된 고정 FE Origin 뿐이다(open redirect 금지, 쿼리로 외부 URL 을 받지 않는다).

**L.4 계정 처리 표 (MUST)**

| 경우 | 처리 | 쓰기 |
|---|---|---|
| EXT#google#<sub> 있음 | 기존 Google 계정. ACTIVE·GRANTED 와 동의의 유효성(O.5)을 판정한 뒤 로그인. 권위 이메일 조건과 무관(sub 기준) | 없음 |
| EXT#google#<sub> 없음, 권위 이메일, EMAIL# 잠금 없음 | O.3 의 가입 대기를 만든다. SES 인증은 생략한다. 연령 확인과 약관 동의를 받은 뒤 계정을 ACTIVE 로 만든다 | 콜백은 대기 1건. 확인 요청에서 Transact 1회(§L.4a) |
| EXT#google#<sub> 없음, 권위 이메일, EMAIL# 잠금이 확정(verified) | 자동 연결 금지(ADR-0024). email_in_use | 없음 |
| EXT#google#<sub> 없음, 권위 이메일, EMAIL# 잠금이 인증 전(pending) | O.3 의 가입 대기를 만든다. 인수는 확인 트랜잭션에서만 한다 | 콜백은 대기 1건. 확인 요청에서 Transact 1회(§L.4a, 인수 포함) |
| EXT#google#<sub> 없음, 권위 이메일 아님 | 가입·인수·안내 모두 없음. 서버 사유 email_not_authoritative, FE 는 general_error | 없음 |
| email_verified 가 true 아님 | 거부. 계정 생성·연결 없음 | 없음 |
| Google 계정 있음, 계정 비 ACTIVE(SUSPENDED 등) | 거부(§3.3 판정) | 없음 |
| 로그인 성공, devAiAccess 가 GRANTED 아님 | 세션 미발급, not_granted(§L.3 (i)) | 없음 |
| EXT#google#<sub> 가 있는데 PROFILE 등 짝이 없음 | 재생성 금지. 거부 후 운영 확인 대상(fail-closed) | 없음 |

**권위 이메일 조건(M1)의 근거 (작성자 판단, Owner 지시 "이메일 소유권 검증에 필요한 최소 보안 조건")**
- Google 계정으로 이메일 소유를 보증받으려면 그 이메일을 Google 이 직접 관리하거나 조직이 관리하는 도메인이어야 한다. gmail.com·googlemail.com 주소는 Google 계정 생성 과정에서 Google 이 관리한다. hd 클레임은 Google Workspace 계정(조직 도메인)에만 붙는 것으로 알려져 있다(Google OpenID Connect 문서, https://developers.google.com/identity/openid-connect/openid-connect 인용 시점 기준의 작성자 이해. 구현 PR 이 실제 응답으로 확인한다 UNKNOWN).
- 그 밖의 외부 이메일을 등록한 Google 계정은 Google 이 그 이메일 소유를 어느 강도로 검증했는지 이 계약이 가정하지 않는다. 그래서 가입·인수·안내를 하지 않는다. 이 제한으로 잃는 것: 외부 이메일 Google 계정 사용자의 SES 생략 편의. 이 사용자는 이메일 가입을 쓴다.

**L.4a 신규 Google 가입 Transact (1회, 전부 성공 또는 전무, 권위 이메일일 때만)** 실행 시점은 O.4 의 확인 요청이다. 대기 소비와 동의 기록을 같은 트랜잭션에 넣는다.
- ACCT#<accountId> / PROFILE: 정규화 이메일, createdAt, schemaVersion 을 쓴다.
- EXT#google#<sub> / OWNER: 조건 attribute_not_exists(pk). 이미 있으면 가입이 아니라 로그인 경로로 간다. 속성은 accountId, createdAt 만 쓰며 emailSnapshot 은 쓰지 않는다(§L.5).
- EMAIL#<정규화 이메일 키> / OWNER: 조건 attribute_not_exists(pk) OR attribute_not_exists(verifiedAt). 인증 전 잠금이면 덮어써 인수한다. 확정(verified) 잠금이면 조건 실패로 email_in_use. verifiedAt = now 를 쓴다.
- ACCT#<accountId> / EXT#google#<sub>: linkedAt 을 쓴다(역참조, 설계 §4.2 기존 행).
- account_status 행: accountStatus = ACTIVE, version = 1, 조건 attribute_not_exists(accountId). devAiAccess = GRANTED 를 같은 쓰기에 넣는다. 추가 조건은 REVOKE_PENDING#<accountId> 회수 표식 확인 하나다(§3.10 "Open Beta 기본 이용 자격", DEC-182. 이전 문구 '쓰지 않는다(자동 부여 없음)'를 대체).
  - 이 쓰기는 §3.5 의 ACTIVE 쓰기 경로 (5)(L.11 개정 블록)다. 이메일 인증 완료와 같은 상태(ACTIVE)로 만든다.
- 감사 기록 1건(§L.8).
- 인수 경쟁: 인수된 pending 가입의 이메일 인증 완료 Transact 는 설계 §4.4 "이메일 인증 완료" 행의 조건(EMAIL# 의 accountId 일치와 미인증)을 쓴다. 인수가 먼저 일어나면 그 조건이 실패한다. 인증 완료가 먼저면 인수가 email_in_use 로 실패한다. 같은 항목의 조건부 쓰기라서 둘 중 하나만 성공한다.
- 인수 제한: 인증 전 계정의 상태가 INACTIVE 가 아니거나, 이용 자격이 회수됐거나, 회수 미완료 표식이 있으면 그 이메일 잠금을 인수하지 않는다(MUST NOT). 같은 트랜잭션의 조건으로 확인하고 general_error 로 답한다. 확인 대상은 읽은 `EMAIL#` 잠금의 accountId 이며, 쓰기 때 그 값이 바뀌었으면 인수도 실패한다. 상태 행이 없어도 인수하지 않는다.
- 인수당한 이전 pending 가입: PROFILE, 비밀번호 자격, LOGIN# 잠금, INACTIVE 상태를 그대로 둔다. 새 상태(INACTIVE 전환 등)는 만들지 않는다. 인수 사실을 pending 계정 쪽 감사에 남긴다.
- 정규화: 이메일 가입과 같은 정규화 규칙을 쓴다. Gmail 점·플러스 규칙 같은 제공자별 정규화는 추가하지 않는다.

**L.5 DynamoDB 키 (Identity 테이블 <env>-platform-identity)**

| 항목 | pk | sk | 속성 | TTL |
|---|---|---|---|---|
| 외부 계정 유일성 잠금(Google, 기존 행 재사용) | EXT#google#<sub> | OWNER | accountId, createdAt. emailSnapshot 은 쓰지 않는다 | 없음 |
| 외부 계정 역참조(기존 행 재사용) | ACCT#<accountId> | EXT#google#<sub> | linkedAt | 없음 |
| Google 로그인 시작 상태(1회용, 신규) | OAUTHSTATE#<sha256(state)> | STATE | nonce, codeVerifier(소비 시 삭제), cookieHash, entryValue(진입값), createdAt, expiresAt, consumedAt(소비 후에만 존재하는 sparse 속성) | ttl = createdAt + 300 (정리용. 판정은 expiresAt) |

- Google 계정은 기존 외부 계정 키 형식(EXT#<provider>#<subject>, 설계 §4.2)을 그대로 쓴다. GOOGLE# 접두와 CRED#GOOGLE 행은 만들지 않는다. 역참조 행이 자격 역할도 함께 하므로 CRED#GOOGLE 은 중복이다.
- emailSnapshot 평문을 Google 행에 저장하지 않는다. 이메일 평문은 PROFILE 과, 확인을 마치기 전의 가입 대기에만 있다. 대기의 값은 소비할 때 지운다.
- OAUTHSTATE# 는 Identity 테이블에 둔다(IAM 신규 없음). MCP OAuth 의 oauth-state 테이블(§17.2.c)과는 다르다. oauth-state 테이블과 MCP 경로는 건드리지 않는다.
- codeVerifier 는 소비 시 REMOVE 한다. PITR 설정은 구현 PR 이 확인한다(UNKNOWN).
- DEC-167 의 HMAC 방향이 적용되면 EMAIL# 키는 그 함수를 쓰고, EXT# 키는 sub 를 쓰므로 영향이 없다.

**L.6 상태·쿠키 요약**

| 이름 | 값 | 속성 | 수명 |
|---|---|---|---|
| OAUTHSTATE# 항목 | 1회용 | 1회 소비, 소비 뒤 secret 값 삭제 | 300초 |
| __Secure-devai_google_state | 무작위 256비트 | HttpOnly, Secure, host-only, Path=/api/v1/auth/dev-ai/google, SameSite=Lax | 300초, 콜백에서 삭제 |
| __Secure-devai_refresh | DEC-165 규칙 | 기존 세션 쿠키 | 기존 규칙(유휴 30일, 절대 90일) |

**L.7 FE 에 보이는 오류 코드 (계약에 두는 값은 이것뿐)** 오류가 아닌 결과 `signup_confirm`, `terms_confirm` 과 O.4 의 응답 코드를 더한다.
- email_in_use: 이미 가입된 계정이 있다. 권위 이메일이고 Google 로 본인이 증명된 경우에만 보인다. 참고 문구(화면 문구는 FE 소관): "이미 가입된 계정이 있습니다. 기존 방법으로 로그인하세요." 비밀번호 계정이라고 단정하지 않는다.
- not_granted: 본인 확인은 되었으나 이용할 수 없는 계정이다(L.3 (i): ACTIVE 가 아니거나 GRANTED 가 아님). 회수됐거나, 기본 부여 규칙(DEC-182) 전에 가입한 계정 등이다. 정상 가입 절차의 승인 대기가 아니다. 응답은 원인을 구분하지 않는다.
- google_denied: 사용자가 Google 동의를 취소했다.
- invalid_state: 로그인 시도가 만료되었거나 변조되었다. 다시 시작하라는 안내. auth_time 이 없거나 오래된 것은 이 코드가 아니다. 이 경우 로그인은 성공하고, 동의 경로가 M.7 연결 확인을 요구한다.
- general_error: 그 밖의 모든 실패(토큰 교환, id_token 검사, email_verified 거부, 권위 이메일 아님, 저장소 장애 포함).
- 서버 사유(token_exchange_failed, id_token_invalid, email_not_verified, email_not_authoritative, temporarily_unavailable 등)는 앱 로그에만 남기고 FE 로 보내지 않는다. 리다이렉트 쿼리에는 위 코드만 넣고 사용자 식별값은 넣지 않는다.
- start 응답: 플래그 OFF 404(start·callback·부록 O 의 세 경로 모두). [제안 · 발효 전 · RPL-673] 플래그 OFF 면 start 는 §L.3 1 에 따라 302 `general_error`, 승인된 웹 주소가 없으면 404. 나머지는 404 그대로. 저장소 장애 503. 진입값 형식 위반 400 INVALID_REQUEST. 그 밖 500 GENERAL_FAILURE. 기존 코드 재사용이며 새 API 오류 코드는 만들지 않는다.

**L.8 감사 기록**
- 사건별 시점·필드·실패 처리는 부록 M.4 다.
- 기록 사건: DEV_AI_GOOGLE_SIGNUP, DEV_AI_GOOGLE_LOGIN, DEV_AI_GOOGLE_EMAIL_IN_USE, DEV_AI_GOOGLE_PENDING_TAKEOVER, DEV_AI_GOOGLE_NOT_GRANTED, DEV_AI_CONNECT_CODE_SENT, DEV_AI_CONNECT_CODE_VERIFIED, DEV_AI_CONNECT_CODE_LOCKED, DEV_AI_TERMS_REAGREED, DEV_AI_DISCONNECT_ACCESS_ISSUED. 연결 확인 사건의 필드는 M.7.5 를 따른다.
- 식별자는 accountId 만 쓴다. 이메일 평문, sub, state·nonce·code·id_token·client secret·code_verifier 는 감사와 로그에 쓰지 않는다. 계정 식별 전 거부(claim 실패, 권위 이메일 아님 등)는 사유 코드만 앱 로그에 남긴다.

**L.9 설정값 (값은 문서에 쓰지 않는다)**
- Secret: ranikun/dev/identity/devai-google-oauth-client (client id 와 client secret 을 담는다. 키 이름은 구현 PR 이 Terraform 출력으로 정한다).
- 환경 변수: PLATFORM_IDENTITY_DEVAIAUTH_GOOGLE_CLIENTID, PLATFORM_IDENTITY_DEVAIAUTH_GOOGLE_ENABLED(기본 false).
- redirect URI(고정): https://api.devai.ranikunlabs.com/api/v1/auth/dev-ai/google/callback. DEV 와 PROD 의 Google 클라이언트를 분리하며 처음에는 Testing 상태로 테스트 사용자만 쓴다.
- 인프라 변경(Main 전달, 이 PR 에서 검증하지 않음): identity-lambda 루트에 Secret 껍데기 1개와 env 2개를 추가한다. Identity Lambda 권한 경계(release-boundaries)는 ranikun/dev/identity/* GetSecretValue 를 이미 허용하므로 바꾸지 않는다. API Gateway 경로와 DynamoDB IAM 은 그대로다. platform-infra 쪽 적용은 운영 세션 게이트를 따른다(DEC-085·RPL-400).

**L.10 확인 항목**

**Main 확정 (2026-12-18 기술 판단 및 2차 지시, 이 절에 반영됨)**

| 번호 | 항목 | 확정 내용 | 근거 |
|---|---|---|---|
| 1 | email_in_use | 유지. 권위 이메일 소유자에게만 보인다. 문구는 "이미 가입된 계정이 있습니다. 기존 방법으로 로그인하세요." | §L.4, §L.7 |
| 2 | pending 잠금 인수 | 권위 이메일이고 인증 전 잠금일 때만. 인수당한 이전 가입의 인증 완료는 설계 §4.4 조건으로 실패. 새 상태는 만들지 않는다 | §L.4a |
| 3 | ACTIVE 생성 | §3.5 (5) 개정 블록으로 명시(L.11). 기존 문장은 바꾸지 않는다 | §L.4a, L.11 |
| 4 | 키 | GOOGLE# 와 CRED#GOOGLE 폐기. EXT#google#sub 와 ACCT# 역참조 재사용 | §L.5 |
| 5 | OAUTHSTATE# | Identity 테이블 | §L.5 |
| 6 | FE 분기 | 계약에는 오류 코드 5종만. 화면 문구와 완료 분기는 FE 소관 | §L.7 |
| 7 | 권위 이메일(M1) | gmail.com·googlemail.com 또는 hd 클레임일 때만 가입·인수·안내. 그 밖은 general_error(email_not_authoritative) | §L.3 (f-2), §L.4 |
| 8 | 재인증(M3) | 진입값 있는 start 는 max_age=0 과 prompt=select_account, callback 은 auth_time 을 판정에 쓰지 않는다. 웹 진입은 prompt=select_account. 실제 Google 동작은 DEV E2E 확인(UNKNOWN). 재인증 증거는 검증된 auth_time 뿐이다. 없거나 오래돼도 로그인은 허용하며, 연결 동의에는 M.7 연결 확인이 필요하다 | §L.3 (3-1), (f-1) |
| 9 | 진입값·scope(Main 확정) | Google start 는 §10.2 #116 쿼리 네 값(clientId·interactionUid·bindingHash·scope)을 따른다. 모두 있거나 모두 없을 때만 받고, 형식·길이·중복·모르는 이름 거부 규칙은 그대로 적용한다. 완료 302 에도 같은 네 값을 되돌린다. 오래된 '로그인 시작 리다이렉트'(세 개) 문단은 고치지 않는다 | §L.3 (2), (h) |
| 10 | iss·flag·속도 제한(m2·m3) | iss 둘 다 허용. flag OFF 시 start·callback·부록 O 의 세 경로 404([제안 · 발효 전 · RPL-673] start 는 302 `general_error`, §L.3 1). start 는 RPL-450 속도 제한 대상 | §L.3 (1)(f) |

**Owner 결정 (1건, 2026-12-18 결정됨, DEC-176. 2026-12-22 DEC-182 로 대체)**
1. [대체됨: 현재 규칙은 §3.10 "Open Beta 기본 이용 자격"] 이메일 가입과 Google 가입 모두 Beta 권한(GRANTED)을 자동 부여하지 않는다. 2026-12-17 '이메일 인증 완료 시 자동 GRANTED'(§3.10 자동 부여, DEC-160 자동 복구 포함)는 대체되었다. 구현 코드와 테스트의 정합화는 구현 PR 에 위임한다.

**구현 PR 확인 사항 (UNKNOWN, 판단 아님)**
- 재인증 실제 동작: max_age=0 과 prompt=select_account 가 Google 에서 재인증을 강제하고 auth_time 을 반환하는지(DEV E2E).
- hd 클레임과 gmail 판정의 실제 응답 확인.
- 시계 오차 O-2 는 §5.5 확정 표기(10초, 상한 30초)를 따른다. 검증 코드의 실제 적용은 UNKNOWN.
- 설계 §12.1 "기존 Gateway 가 검증 통과"는 제품 클레임 전제다. Google 경로는 기존 쿠키·세션을 재사용하므로 추가 변경이 없는지 구현 PR 이 확인한다.
- PITR 설정, 시험 전부(NOT_RUN). 구현 PR 의 시험 항목은 이 절의 MUST 를 기준으로 한다.
- 기존 이메일 계정과 Google 계정의 연결 기능과 해제·재연결 흐름은 후속이며 이 절에 없다.
- 자동 부여 코드·테스트 제거(구현 PR). [DEC-182 로 대체: §3.10 의 새 규칙대로 구현하고 시험한다. 별도 부여 트랜잭션과 `GRANT_PENDING#` 은 되살리지 않는다]

**L.11 기존 규범 문장 변경 (명시)**
- §3.5 ACTIVE 쓰기 경로에 (5)를 더하는 개정 블록을 추가했다(발효 전). 기존 네 경로 문장은 바꾸지 않았다. 개정 블록 내용: Google 권위 이메일 가입 생성(attribute_not_exists 조건부 PutItem, version = 1, devAiAccess 미기록). 근거: Owner 2026-12-18 "회원가입 및 ACTIVE 상태와 Beta 이용 권한은 분리한다."
- §3.10 자동 부여 문장 등에는 2026-12-18 대체 메모를 달았다(DEC-176). 원문은 이력으로 남긴다. 2026-12-22 DEC-182 가 그 메모를 다시 대체했다.
- 상단 변경 이력 1줄 추가.

**L.12 변경 위치**

| 내용 | 위치 |
|---|---|
| Google 로그인·가입 계약(흐름·계정 처리·키·쿠키·오류·감사·설정·재인증) | 부록 L |
| §3.5 ACTIVE 쓰기 경로 (5) 개정 블록(발효 전) | §3.5, 기존 네 경로 문장 그대로 |
| §3.10 자동 부여 대체 메모 | §3.10 (3곳 이상, 원문 이력 유지) |
| 키 행 | 부록 L.5, identity-dynamodb-transition-design.md §4.2 |
| 결정 기록 | docs/decisions/decision-log.md DEC-176 (근거: RPL-557 코멘트 11760·11761, RPL-446 코멘트 11764) |

## 부록 M. 연결 동의 전 최근 로그인 확인과 Google 최근 인증 증거 (RPL-557, 발효 승인 Accepted, 2026-12-23 Owner · 구현 전)

> **상태.** Owner 가 M.7 과 DEC-168 예외를 포함해 발효를 승인했다(2026-12-23, Main 세션 전달). 이 저장소의 규칙(DEC-179)에 따라 효력은 이 내용이 `main` 에 병합된 때 생긴다. 서버 핵심 구현은 같은 날 명시적으로 위임됐다. **구현 전이며 지금 서비스의 실제 동작이 아니다.** 배포, 기능 활성화, AWS·권한 적용은 승인되지 않았고 각각 별도 승인이다. 본문의 방식, 이름, 값은 작성자가 제안했고 `main` 병합 때 계약이 된다. "잠정"이나 "미정"으로 적은 값은 확정이 아니다. Google 기능 플래그는 OFF 를 유지한다. 최근 인증 증거로 `auth_time` 을 쓰는 것은 실측(M-T19)과 별도 결정 전까지 적용하지 않는다. 결정 기록은 DEC-187 이다. 바꾼 문장은 M.7.7 에 모았다.

**해결할 문제.** Claude 연결에 동의하기 전에 사용자가 최근에 로그인했는지를 서버가 같은 기준으로 확인해야 한다. Google 로그인은 우리가 비밀번호를 받지 않으므로 무엇을 최근 인증의 증거로 볼지 따로 정한다.

**M.1 Owner 결정 요지 (2026-12-22, Main 세션 전달)**
- Google 간편 가입·로그인을 유지한다. Google 사용자도 Claude 를 연결할 수 있게 한다. 이메일 가입도 유지한다.
- 계정 선택, 새 ID Token 발급, OAuth Callback 성공만으로 최근 재인증을 인정하지 않는다.
- 비밀번호 재입력을 필수로 요구하지 않는다. 패스키·생체인증 등 Google 이 제공하는 인증 수단을 인정한다.
- 증거는 검증된 ID Token 의 `auth_time` 이다. 허용 시간은 10분이다. Claude 연결 요청 1건에 결합하고 다른 요청에 재사용하지 못한다.
- 재인증 증거를 검증할 수 없으면 Google 웹 로그인은 허용하고 Claude 연결 동의는 유효한 M.7 연결 확인이 있을 때만 허용하고, 없으면 거부한다(fail-closed).
- `auth_time` 제공 조건은 공식 문서와 실제 응답으로 재확인한다. 확인 전에는 이 계약을 확정하지 않는다.
- IAM 최소 권한 정합, 최근 인증 검증, 동의 전 안전성, 감사 기록을 계약과 함께 보완한다.

**M.2 Google 최근 인증 증거**

확인 상태(공식 문서 2026-12-22 재확인: [OpenID Connect](https://developers.google.com/identity/openid-connect/openid-connect), [Security bundle](https://developers.google.com/identity/siwg/security-bundle), [discovery](https://accounts.google.com/.well-known/openid-configuration)). DEV 클라이언트의 실제 응답은 모두 NOT_RUN 이다. **실측이 끝날 때까지 아래 항목은 미확정이다.**

| 항목 | 공식 문서에 적힌 내용 | 계약에서의 취급 |
|---|---|---|
| `auth_time` 요청 방법 | `claims={"id_token":{"auth_time":{"essential":true}}}` 를 보내고 설정에서 켠다 | DEV 실측 때만 이 형식으로 요청한다. 출시 동작에서는 보내지 않는다. 실제 응답은 미확정 |
| `auth_time` 의 뜻 | 사용자가 이 기기나 브라우저에서 Google 계정에 마지막으로 인증한 시각 | 증거로 쓴다 |
| `auth_time` 제공 조건 | 앱이 공개(In production)되고 검증(Verified)됐으며 Advanced Settings 에서 Session age claims 를 켜야 한다. Testing 상태의 예외는 적혀 있지 않다 | 미확정. 실제 응답으로 재확인 |
| 브랜드 검증만으로 Verified 가 되는지 | 적혀 있지 않다 | 미확정 |
| 재인증 요청 | "Google does not support Google Account reauth requests." 인증이 오래됐으면 앱이 자체 추가 확인을 할지 판단하라고 안내한다 | 강제할 수 있다고 가정하지 않는다. 실제 동작은 미확정 |
| `max_age`, `prompt=login` | 적혀 있지 않다 | 지원한다고 가정하지 않는다. 미확정 |
| discovery 의 `claims_supported` | `auth_time` 이 없다 | 참고. 이것만으로 제공 여부를 판단하지 않는다 |

(1) 로그인이 성립하는 조건(MUST). E1–E6 을 **모두** 서버가 검증해야 한다. 하나라도 어긋나면 로그인 실패다.

| 번호 | 확인 | 기준 |
|---|---|---|
| E1 | 일회용 state | §L.3 (b)의 조건부 UpdateItem 으로 한 번만 소비, 만료 전 |
| E2 | 브라우저 결속 | §L.3 (c) 결합 쿠키 일치 |
| E3 | nonce | 저장값과 일치 |
| E4 | 코드 교환 | PKCE 를 포함해 서버가 직접 교환 |
| E5 | id_token | token endpoint 의 TLS 직접 응답으로만 받는다(§L.3 (e)). iss·aud(azp)·exp 는 §L.3 (f) |
| E6 | 발급 신선도 | `state.createdAt − O-2 ≤ iat ≤ now + O-2` |

(2) 연결용 최근 인증 증거(MUST). E1–E6 을 통과한 **같은** id_token 의 `auth_time` 이 아래를 모두 만족할 때만 증거로 기록한다. 이 항목은 실측과 별도 결정 뒤에만 적용한다. 그 전에는 응답에 `auth_time` 이 있어도 기록하거나 판정에 쓰지 않는다(MUST NOT).
- JSON 정수다.
- `now − 600초 ≤ auth_time ≤ now + O-2`. now 는 콜백을 처리하는 서버 시각이다. 이 연결 요청을 시작하기 전의 인증도 이 창 안이면 인정한다. 같은 증거를 다른 연결 요청에 다시 쓰는 것은 M.3 의 사용 기록이 막는다.
- state 에 연결 요청(진입값)이 저장돼 있다.

(3) 증거가 없을 때(MUST).
- `auth_time` 이 없거나, 오래됐거나, 너무 미래이거나, 형식이 틀리면 **"연결용 최근 인증 증거 없음"**이다. 로그인 실패가 아니다.
- 계정과 자격 판정을 통과하면 로그인을 끝내고 세션을 연다. 연결용 최근 인증 시각은 비워 둔다.
- 유효한 M.7 연결 확인이 없으면 Claude 연결 동의를 거부한다.

(4) 증거가 아닌 것(MUST NOT).
- `prompt=select_account` 를 보낸 사실, 계정 선택, 새 id_token 과 그 `iat`, 콜백 성공과 콜백 시각, `max_age` 를 보낸 사실, 화면이나 브라우저가 보낸 주장.
- 비밀번호를 다시 입력했는지는 요구하지 않는다. Google 이 어떤 인증 수단을 썼는지에 따라 거부하지 않는다.

**한계.** `auth_time` 은 Google 이 알려 준 시각이며, 브라우저에 남아 있는 Google 로그인의 보호 수준에 의존한다. Google 의 최근 재인증을 확인할 수 없는 사용자는 M.7 연결 확인으로만 연결할 수 있다. 서비스가 Google 재인증을 강제할 방법은 확인되지 않았다. claims 요청은 출시 동작에서 보내지 않으므로, 실측에서 거부되더라도 출시 동작은 바뀌지 않는다. M.7 의 실제 연결 시험이 끝날 때까지 Google 사용자의 Claude 연결이 된다고 안내하지 않는다.

대안 비교:

| 안 | 내용 | 결과 |
|---|---|---|
| 이전 채택 | 로그인은 허용하고, 검증된 `auth_time` 이 있을 때만 연결 동의를 허용 | Owner 결정. `auth_time` 이 오지 않는 동안 Google 사용자는 웹만 쓰고 Claude 는 연결하지 못한다. 정상 Google 사용자가 연결하지 못할 수 있어 M.7 예외로 보완했다 |
| 가 (버림, 이전 추천안) | E1–E6 을 통과한 새 로그인이면 `auth_time` 없이도 연결 허용 | Owner 가 승인하지 않았다. 계정 선택, 새 ID Token, 콜백 성공은 사용자가 최근에 인증했다는 증거가 아니기 때문이다 |
| 나 (버림) | `auth_time` 이 없으면 로그인 자체를 거부(§L.3 (f-1)) | 웹 로그인까지 막아 Owner 결정과 맞지 않는다. 서비스가 요청할 방법은 없고, 사용자가 직접 다시 로그인해야 할 수 있다 |
| 다 (채택, 예외 M.7) | 가입 이메일로 보낸 인증 코드를 추가로 확인 | 재인증은 아니지만 정상 Google 사용자가 연결할 방법이 필요하다. 발송 비용과 단계가 늘어난다 |
| 라 (버림) | Claude 연결 중에는 Google 버튼을 숨김 | Google 사용자도 연결할 수 있게 한다는 결정과 맞지 않는다 |

**M.3 연결 동의 전 최근 로그인 확인 (이메일·Google 공통)**
- **로그인 방법별 기준.** 비밀번호 로그인은 아래의 최근 인증 시각으로, Google 로그인은 M.7 연결 확인으로 판정한다.
- **연결용 최근 인증 시각(MUST).** 이메일은 서버가 비밀번호 검증에 성공한 시각이다. Google 은 별도 결정 전까지 이 값을 비워 둔다. 연결 동의는 M.7 연결 확인으로 판정한다. 콜백 시각, 세션을 연 시각, `iat` 으로 대체하지 않는다(MUST NOT). refresh family 를 만들 때 한 번만 기록하고 바꾸지 않는다. 증거가 없으면 비워 두며, 비어 있어도 로그인과 웹 사용은 그대로 된다. 클라이언트가 보낸 시각을 넣지 않는다.
- **로그인과 연결 요청의 결합(MUST).** 로그인을 끝낼 때 서버가 그 로그인의 `interactionUid` 를 refresh family 에 함께 기록한다. Google 은 소비한 state 에 저장된 값을, 이메일은 로그인 요청의 선택 필드 값을 쓴다. Google 신규 가입과 재동의는 소비한 state 에서 대기로 옮겨 저장한 값을 쓴다. 연결 요청 없이 한 로그인은 비워 둔다. 동의 토큰 발급과 확정은 요청의 `interactionUid` 가 이 기록과 같을 때만 허용한다. 기록이 비어 있으면 거부한다. 갱신은 이 값을 바꾸지 않는다.
  - 그래서 로그인 한 번은 연결 요청 하나에만 쓸 수 있다. 같은 연결 요청의 재시도는 허용된다. 같은 인증 시각을 받은 두 로그인을 구분하기 위해 아래 사용 기록을 함께 둔다.
  - 로그인은 `interactionUid` 의 형식만 확인한다. 연결 요청이 실제로 있는지, 만료됐는지, 브라우저 결속이 맞는지는 기존 §10.2 확인이 그대로 맡는다.
- **전달(MUST).** Dev AI Access JWT 에 서버가 `login_at`(연결용 최근 인증 시각, epoch 초, 비어 있으면 클레임을 넣지 않음)과 `login_interaction`(위 `interactionUid`, 비어 있으면 클레임을 넣지 않음)을 같은 길로 넣는다. 값은 refresh family 의 기록에서만 가져온다. 클레임 이름은 작성자 제안이다.
- **갱신은 로그인이 아니다(MUST NOT).** refresh 로 받은 새 Access 도 처음 로그인의 값(`login_at`, `login_interaction`, M.7.2 의 세 값)을 그대로 갖는다. 비어 있던 값을 갱신 때 채우지 않는다. `iat` 이나 갱신 시각을 최근 로그인으로 쓰지 않는다.
- **검사 위치(MUST).** 동의 토큰 발급(`consent/token`)과 동의 확정(`consent/confirm`) 양쪽에서 각각 검사한다. 한쪽의 결과를 다른 쪽이 믿지 않는다. 화면의 검사는 대신하지 못한다.

| 경로 | 시간 조건 | 연결 요청 조건 |
|---|---|---|
| `consent/token` | 비밀번호 로그인: `−O-2 ≤ now − login_at ≤ 600초`. Google 로그인: 유효한 M.7 연결 확인. 로그인 방법이 없거나 알 수 없으면 거부 | 요청의 `interactionUid` == `login_interaction` |
| `consent/confirm` | 비밀번호 로그인: `−O-2 ≤ now − login_at ≤ 600초`. Google 로그인: 유효한 M.7 연결 확인. 로그인 방법이 없거나 알 수 없으면 거부 | 요청의 `interactionUid` == `login_interaction` |

- 시간 창은 두 경로 모두 10분(600초) 하나다. 미래 시각은 O-2(10초)까지만 허용하고 창의 끝은 늘리지 않는다. 비밀번호 로그인에서 `login_at` 이 없거나 형식이 틀리면 거부한다(fail-closed). 연결 확인으로 넘기지 않는다(MUST NOT). 동의 토큰의 수명이 남아 있어도 이 창을 넘으면 확정하지 않는다.
- **인증 증거의 1회 사용(MUST).** 동의를 확정할 때 identity 테이블에 (accountId, `login_at`) 별 사용 기록을 조건부 PutItem 으로 쓴다. 기록에는 `interactionUid` 의 SHA-256 을 담는다. 조건은 "기록이 없거나, 기록된 `interactionUid` 해시가 이 요청과 같음"이다. 비밀번호 로그인에 적용한다. Google 로그인은 M.7.3 의 동의 확정 규칙을 쓴다.
  - 이 쓰기와 동의 토큰 소비는 하나의 TransactWriteItems 로 한다(MUST). 사용 기록 조건이 실패하면 403 `RECENT_LOGIN_REQUIRED` 이며 동의 토큰을 소비하지 않고 핸드오프도 쓰지 않는다. 동의 토큰 조건이 실패하면 기존처럼 403 `CSRF_INVALID` 이며 사용 기록을 쓰지 않는다. 두 조건이 함께 실패하면 `CSRF_INVALID` 로 답한다.
  - 핸드오프 쓰기가 실패했거나 응답을 잃으면, 같은 연결 요청에서 새 동의 토큰을 받아 다시 확정할 수 있다. 시간 창과 다른 검사는 그대로 적용한다.
  - 사용 기록은 `login_at` + 600초 + O-2 전에 지우지 않는다. `ttl` 은 `login_at` + 600초 + 86400초로 두고 정리에만 쓴다. IAM 은 넓히지 않는다. 계정 상태 행에는 쓰지 않는다. 항목 키는 구현 PR 이 정한다.
- **순서(MUST).** Bearer 인증 → 계정 상태, 이용 자격, `revokedAfter`와 `mcpRevokedAfter`(P.6) → 최근 로그인 → 동의 토큰 발급 또는 소비. 최근 로그인에서 거부하면 동의 토큰을 소비하지 않고 핸드오프도 쓰지 않는다.
- **거부 응답.** 두 경로 모두 403 `{"error": "RECENT_LOGIN_REQUIRED"}` 이고 `Cache-Control: no-store` 다. 창 초과, 값 없음, 연결 요청 불일치를 구분하지 않는다. 예외로 Google 로그인이고 연결 요청이 일치하는데 유효한 연결 확인만 없으면 `"reason": "connect_confirmation_required"` 를 함께 준다. 401 을 쓰지 않는 이유는 화면이 토큰 갱신으로 처리해 같은 거부를 되풀이할 수 있기 때문이다. 저장소를 읽지 못하면 기존처럼 503 이다.
- **화면 동작.** 이 응답을 받으면 토큰을 갱신하지 않는다. 사유가 `connect_confirmation_required` 면 동의 화면에서 연결 확인 단계를 보이고, 그 밖에는 로그인 화면으로 보낸다. 진입값 네 개를 유지해 로그인 뒤 같은 동의 화면으로 돌아온다. 이때 이메일 로그인 요청에는 진입값의 `interactionUid` 를 싣는다. 연결 요청이 만료됐으면(410) Claude 에서 다시 시작하도록 안내한다. Google 로그인 직후 같은 연결 요청에서 다시 이 응답을 받으면 자동으로 되풀이하지 않고, Claude 에서 연결을 다시 시작하도록 안내한다. 이 규칙은 이메일 로그인에도 적용한다. 안내에는 웹은 계속 쓸 수 있다는 점과, Claude 에서 연결을 처음부터 다시 시작하는 방법을 함께 보인다.
- **적용하지 않는 곳.** 정상 MCP 호출, OAuth refresh, Dev AI 웹의 일반 사용, 연결 해제 경로에는 이 검사를 더하지 않는다. Google 사용자의 해제에는 M.7.6 의 로그인 완료 시각 확인을, 모든 해제에는 P.6 의 발급 시각 확인을 적용한다.
- **사용자에게 보이는 결과.** Claude 를 연결할 때는 그 연결 요청에서 새로 로그인하고, 비밀번호 로그인은 최근 인증 시각부터, Google 로그인은 연결 확인부터 10분 안에 동의한다. 연결 요청의 만료가 먼저 올 수 있다. 이미 웹에 로그인해 있던 사용자도 다시 로그인한다.

**M.4 감사 기록**

| 사건 | 남기는 때 | 대상 accountId | 기록 실패 때 |
|---|---|---|---|
| DEV_AI_GOOGLE_SIGNUP | 신규 가입 Transact 안(§L.4a, O.4 의 확인 요청) | 새 계정 | 가입도 실패 |
| DEV_AI_GOOGLE_PENDING_TAKEOVER | 인수 Transact 안(§L.4a) | 인수당한 계정 | 인수도 실패 |
| DEV_AI_GOOGLE_LOGIN | 세션을 여는 트랜잭션 안. 신규 가입 직후의 로그인도 남긴다 | 로그인한 계정 | 세션을 열지 않는다(general_error) |
| DEV_AI_GOOGLE_EMAIL_IN_USE | 같은 이메일의 기존 계정이 있어 거부할 때 | 기존 계정 | 거부는 그대로, 고정 코드만 앱 로그에 남긴다 |
| DEV_AI_GOOGLE_NOT_GRANTED | 상태나 이용 자격 때문에 거부할 때 | 해당 계정 | 거부는 그대로, 고정 코드만 앱 로그에 남긴다 |

- 필드는 사건 이름, accountId, 서버 시각, 결과, 고정 사유 코드, 진입 종류(web 또는 connect)만 쓴다. DEV_AI_GOOGLE_PENDING_TAKEOVER 에는 인수한 accountId 를 더한다. 연결 진입의 Google 로그인은 DEV_AI_GOOGLE_LOGIN 성공으로 남긴다. 증거 유무를 나누는 사유 코드는 `auth_time` 을 쓰기로 정한 뒤에만 쓴다.
- 금지(MUST NOT): 이메일 원문과 그 해시, Google `sub`, 이름, access·refresh·id_token, code, state, nonce, code_verifier, client secret, 쿠키 값, 동의 토큰, Google 응답 본문.
- 계정을 확정하기 전의 거부는 감사 항목을 만들지 않고 고정 사유 코드만 앱 로그에 남긴다(§L.8).
- 최근 로그인 거부는 식별자 없는 고정 코드로만 앱 로그에 남긴다.
- 보존 기간은 정해지지 않았다(UNKNOWN). 개인정보 보존 정책 결정을 따른다.

**M.5 이메일 로그인에 주는 영향**
- 로그인 응답(§3.10.a, DEC-184), 횟수 제한, 세션 수명, 일반 웹 사용은 바뀌지 않는다.
- 연결 요청 없이 웹에 로그인해 있던 사용자는 Claude 를 연결할 때 다시 로그인해야 한다. 비밀번호를 확인한 뒤 10분이 지나도록 동의하지 않아도 같다.
- 배포 순서(MUST): 서버를 화면보다 먼저 배포한다. 서버가 선택 필드를 받기 전에 화면이 그 필드를 보내면 로그인이 400 으로 실패하기 때문이다. 서버 검사가 켜진 뒤 화면이 바뀌기 전까지는 연결 동의가 거부된다. 일반 로그인은 영향받지 않는다. 필요한 로그인 값이 없는 기존 Access 로는 연결에 동의할 수 없고 다시 로그인해야 한다. 되돌릴 때는 화면을 먼저 되돌린다. 되돌리면 검사가 사라지므로 연결 시험 결과를 배포 버전별로 나눠 기록한다.

**M.6 시험 목록 (전부 NOT_RUN)**

Google 시험은 로그인 결과와 연결 동의 결과를 따로 판정한다. 아래 판정은 M.7 예외까지 반영한 것이다. "연결 확인"은 M.7 의 확인을 뜻한다.

| 번호 | Given | When | Then |
|---|---|---|---|
| M-T1 | 만료 전 state | 콜백을 동시에 두 번 처리 | 하나만 성공. DeleteItem 권한 없이 동작 |
| M-T2 | E1–E6 중 하나가 어긋남(각각) | 콜백 | 로그인: 실패, 세션 없음. 동의: 해당 없음 |
| M-T3 | `iat` 가 state 생성보다 10초·11초 이름, 서버 시각보다 10초·11초 미래(각각) | 콜백 | 10초는 허용, 11초는 거부 |
| M-T4 | 연결 진입, `auth_time` 이 콜백 시각보다 600초 이름, 10초 미래(각각) | 콜백 뒤 동의 | 로그인: 성공, `login_at` 없음. 동의: 연결 확인 전 403, 확인 뒤 허용 |
| M-T5 | 연결 진입, `auth_time` 이 없음, 콜백 시각보다 601초 이름, 11초 미래, 문자열·소수 등 형식 오류(각각) | 콜백 뒤 `consent/token` | 로그인: 성공, `login_at` 없음. 동의: 연결 확인 전 403, 확인 뒤 허용 |
| M-T6 | 연결 진입, `auth_time` 없음, 새 `iat` 과 콜백 성공 | 콜백, refresh 뒤 `consent/token` | 로그인: 성공, `login_at` 없음. 동의: 연결 확인 전 403, 확인 뒤 허용. `iat`·콜백 시각·갱신 시각으로 `login_at` 을 채우지 않음 |
| M-T7 | 연결 요청 A 로 비밀번호 로그인(Google 은 M-T41, M-T42, M-T46) | `login_at` 부터 600초, 601초에 A 로 `consent/token` | 600초는 발급, 601초는 403 `RECENT_LOGIN_REQUIRED` |
| M-T8 | 비밀번호 로그인으로 발급받은 동의 토큰(Google 은 M-T41, M-T42, M-T46) | `login_at` 부터 600초, 601초에 `consent/confirm`(토큰은 유효하다고 가정) | 600초는 확정, 601초는 403. 거부 때 토큰 미소비, 핸드오프 없음 |
| M-T9 | 연결 요청 A 로 오래전에 로그인한 세션 | refresh 로 새 Access 를 받고 `consent/token` | `login_at` 과 `login_interaction` 이 처음 값 그대로이고 403 |
| M-T10 | 비밀번호 로그인. `login_at` 이 없음, 형식 오류, 정확히 10초 미래, 11초 미래(각각) | 두 경로 | 정확히 10초 미래만 허용, 나머지는 403. Google 은 `login_at` 과 관계없이 연결 확인 전 403 |
| M-T11 | 연결 요청 A 로 한 로그인 | 연결 요청 B 로 `consent/token` | B 는 403. A 의 재시도는 비밀번호 로그인이면 허용, Google 로그인이면 A 의 연결 확인이 유효할 때 허용 |
| M-T12 | 연결 요청 A 로 한 로그인 | A 와 B 를 동시에 `consent/token` | B 는 403. A 는 비밀번호 로그인이면 발급, Google 로그인이면 A 의 연결 확인이 유효할 때 발급 |
| M-T13 | 화면 검사 결과가 없음 | 서버가 동의 요청을 받음 | 서버가 같은 기준으로 거부 |
| M-T14 | 저장소 장애 | 두 경로 | 503, 동의 토큰 발급 없음 |
| M-T15 | M.4 의 각 사건 | 사건 발생 | 감사 1건, 금지 항목 없음 |
| M-T16 | 감사 쓰기 실패 | Google 로그인 | 세션이 열리지 않음 |
| M-T17 | 기존 이메일 사용자 | 일반 로그인, refresh, MCP 호출 | 기존과 같은 결과 |
| M-T18 | 403 `RECENT_LOGIN_REQUIRED` | 화면이 다시 로그인으로 보냄 | 같은 동의 화면으로 돌아와 연결 완료. 갱신 반복 없음 |
| M-T19 | 실제 Google DEV 클라이언트. Google 에 로그인된 상태와 로그아웃된 상태(각각) | `claims` 만, `claims` 와 `max_age=0` 을 함께 보냄(각각) | 요청이 받아들여지는지, 다시 인증하는 화면이 나오는지, `auth_time` 유무와 값이 갱신되는지 기록. 원문 토큰은 남기지 않음 |
| M-T20 | 연결 요청 없이 한 로그인(이메일, Google 각각) | 연결 요청 A 로 두 경로 | 403. 토큰 발급·소비 없음 |
| M-T21 | 연결 요청 없이 한 로그인 | 진입값이 있는 완료 화면에서 동의 요청 | 403. 주소의 값은 로그인 기록을 바꾸지 않음 |
| M-T22 | 두 계정과 두 탭에서 연결 요청 A, B 로 각각 로그인 | 한쪽 로그인으로 다른 쪽 연결 요청에 동의 | 403. 자기 연결 요청만 허용 |
| M-T23 | 연결 요청 A 로 발급받은 동의 토큰 | `interactionUid` 를 B 로 바꿔 `consent/confirm` | 403. 토큰 미소비, 핸드오프 없음. 이후 A 로는 확정 가능 |
| M-T24 | 인증 전 계정이 정지 등 INACTIVE 아님, 자격 회수, 회수 미완료 표식, 상태 행 없음(각각) | Google 가입의 이메일 잠금 인수 | general_error. 새 계정, 잠금 변경, 인수 감사 모두 없음 |
| M-T25 | 인증 전 계정 | 인수와 정지·회수를 동시에 실행 | 정지·회수가 먼저면 인수 실패. 인수가 먼저여도 정지·회수 결과는 유지 |
| M-T26 | 이메일 잠금을 인수당한 계정 | 옛 비밀번호로 로그인, 옛 인증 코드로 인증 완료 | 둘 다 거부. 새 계정에 영향 없음 |
| M-T27 | 진입값 네 개가 있는 로그인(이메일, Google 각각) | 로그인 뒤 동의 화면으로 복귀 | 네 값이 모두 그대로 |
| M-T28 | `login_at`, `login_interaction` 이 있는 Access | 기존 Dev AI Access 검증기로 검증 | 통과하고 기존 경로의 결과가 같음 |
| M-T29 | 이메일 로그인 요청의 `interactionUid` 가 없음, 정상, 형식 오류 | `session/login` | 없음과 정상은 기존 응답과 같음. 형식 오류는 계정과 무관하게 400 |
| M-T30 | 웹 로그인 진입(연결 요청 없음), `auth_time` 있음과 없음(각각) | 콜백, 웹 사용, 동의 시도 | 로그인: 둘 다 성공하고 웹 사용 정상. 동의: 둘 다 403 |
| M-T31 | Google 로그인. 연결 요청 A 의 연결 확인만 있음 | B 로 `consent/confirm`, 이어서 B 에서 새로 로그인하고 연결 확인 | 앞은 403, 동의 토큰 미소비, 핸드오프 없음. 뒤는 허용 |
| M-T32 | 패스키 등 비밀번호가 아닌 수단으로 방금 인증, 유효한 `auth_time` | 연결 진입 콜백 뒤 `consent/token` | 로그인: 성공, `login_at` 없음. 동의: 연결 확인 전 403, 확인 뒤 허용 |
| M-T33 | Google 또는 이메일 로그인 직후 같은 연결 요청에서 403 을 다시 받음 | 화면 처리 | 로그인을 자동으로 되풀이하지 않고 안내를 보임. 웹 계속 사용과 연결을 다시 시작하는 방법 포함. 사유가 `connect_confirmation_required` 면 연결 확인 단계를 보임 |
| M-T34 | 비밀번호 로그인(Google 은 M-T41, M-T42, M-T46). 연결 요청 A, B 가 같은 `login_at` 과 각자의 동의 토큰을 가짐 | 동시에 `consent/confirm` | 하나만 성공. 다른 하나는 토큰 미소비, 핸드오프 없음 |
| M-T35 | A 확정은 성공했으나 응답을 잃음 | A 에서 새 동의 토큰을 받아 다시 확정 | 비밀번호 로그인은 시간 창 안이면, Google 은 연결 확인 효력 안이면 허용 |
| M-T36 | A 의 사용 기록과 토큰 소비 뒤 핸드오프 쓰기 실패 | A 에서 새 동의 토큰을 받아 다시 확정 | 비밀번호 로그인은 시간 창 안이면, Google 은 연결 확인 효력 안이면 허용 |
| M-T37 | 비밀번호 로그인(Google 은 M-T41, M-T42, M-T46). 같은 계정, 두 기기의 서로 다른 `login_at` | 늦은 것부터 차례로 확정 | 둘 다 허용 |
| M-T38 | 비밀번호 로그인(Google 은 M-T41, M-T42, M-T46). A 가 동의 없이 떠남, B 가 같은 `login_at` 을 받음 | B 확정 뒤 A 확정 | B 는 허용, 이후 A 는 403 |

**M.7 Google 로그인의 연결 확인 메일 (DEC-168 예외, 발효 승인 2026-12-23 Owner · 구현 전)**

> **상태.** 부록 M 의 상태와 같다. DEC-168 의 재인증 조건에 대한 예외이며 Owner 가 발효를 승인했다(2026-12-23, Main 세션 전달). 구현 전이다. `auth_time` 실측(M-T19)은 계속한다.

**해결할 문제.** Google 이 최근 인증 시각을 주지 않거나 인증이 오래된 정상 사용자도 Claude 를 연결할 방법이 필요하다.

**M.7.1 원칙**
- Google 로그인 사용자는 가입한 Google 이메일로 받은 코드를 입력해 연결 동의를 진행한다. 이를 "연결 확인"이라고 부른다.
- **연결 확인은 재인증이 아니다.** DEC-168 의 "새 연결마다 재인증"과 DEC-187 의 "재인증 증거를 검증할 수 없으면 동의 거부"에 대한 예외이며, Google 로그인에만 적용한다. 보호 수준은 사용자의 Google 계정과 메일함의 보호 수준에 의존한다.
- 이메일·비밀번호 로그인의 규칙은 바꾸지 않는다. 연결 확인으로 비밀번호 확인을 대신하지 않는다(MUST NOT).
- Google 로그인의 연결 동의에는 언제나 연결 확인이 필요하다. `auth_time` 이 있어도 생략하지 않는다. 생략할지는 실측 뒤 별도로 정한다.
- 연결 요청마다 Google 로그인을 새로 하고 명시적으로 동의하는 규칙은 유지한다. 코드 입력은 동의가 아니다.
- 정상 MCP 호출과 OAuth refresh 에는 요구하지 않는다.

**M.7.2 로그인할 때 남기는 값 (MUST)**

| 클레임 | 내용 | 용도 |
|---|---|---|
| `login_method` | `password` 또는 `google` | 어떤 규칙을 적용할지 판정 |
| `login_ref` | refresh family 마다 만드는 난수 | 연결 확인과 동의가 같은 로그인인지 확인 |
| `login_completed_at` | Google 콜백을 끝낸 서버 시각(epoch 초). 가입 확인이나 재동의를 거친 로그인도 저장해 둔 콜백 시각을 쓴다 | 코드 요청과 Google 사용자의 연결 해제 상한. 재인증 증거로 쓰지 않는다(MUST NOT) |

- 서버가 refresh family 를 만들 때 한 번만 기록하고 Access 에 싣는다. 갱신은 값을 바꾸거나 채우지 않는다. 클라이언트가 보낸 값을 쓰지 않는다.
- 코드 요청, 코드 확인, 동의 토큰 발급, 동의 확정은 각각 `login_method` 를 확인한다. `google` 일 때만 연결 확인을 인정한다. 값이 없거나 알 수 없으면 거부한다. `login_at` 이 비어 있다는 사실로 로그인 방법을 추정하지 않는다(MUST NOT).
- 연결 확인은 `login_at` 을 채우거나 바꾸지 않는다(MUST NOT).

**M.7.3 코드와 저장**

| 항목 | 값과 규칙 |
|---|---|
| 묶음 | 용도, accountId, `interactionUid`, `clientId`, `login_ref`. 모두 같아야 한다 |
| 코드 | 안전한 난수로 만든 숫자 6자리. 원문은 저장하지 않고 용도 접두를 넣은 HMAC 만 저장한다. 가입 인증 코드와 서로 쓸 수 없다 |
| 요청 가능 시간 | `−O-2 ≤ now − login_completed_at ≤ 600초`. 값이 없으면 거부 |
| 유효 시간 | 5분 |
| 시도 | 연결 요청마다 5회, 이메일마다 24시간에 20회 |
| 발송 | 연결 요청(`interactionUid`)마다 자동 발송 1번(MUST). 자동 재시도는 없다. 이후 추가 발송은 사용자가 "다시 받기"를 누를 때만 한다. 60초 간격, 연결 요청마다 3통, 이메일마다 24시간에 10통. 자동 발송도 같은 한도에 센다. 가입 관련 메일 한도와 따로 센다. (개정안 2026-12-28, 발효 전. 그때까지는 버튼을 누를 때만 발송) |
| 확인의 효력 | 확인 뒤 600초, 같은 묶음에만 |

- 저장 위치는 identity 테이블이다. 연결 확인 행은 계정과 연결 요청마다 하나이고, 시도와 발송 횟수는 이메일 색인별 카운터로 센다. 항목 키는 구현 PR 이 정한다. IAM 은 넓히지 않는다.
- **발급(MUST).** 기존 행을 먼저 확인하고 발송 한도를 예약한 뒤 코드를 저장하고 메일을 보낸다. 재발송은 읽은 값이 그대로이고 아직 확인되지 않았을 때만 쓴다. 시도와 발송 횟수는 이어 센다. 새 코드를 만들면 이전 코드는 무효다. 이미 확인된 기록을 덮어쓰지 않는다(MUST NOT).
- **확인(MUST).** 연결 요청별 횟수와 이메일별 횟수를 모두 비교 전에 올린다. 하나라도 실패하면 비교하지 않는다. 맞으면 확인 표시와 감사 기록을 한 트랜잭션으로 쓴다. 코드는 한 번만 확인된다.
- **동의 토큰 발급(MUST).** 연결 확인의 묶음과 효력을 ConsistentRead 로 확인한다.
- **동의 확정(MUST).** 동의 토큰 소비와 연결 확인 조건 검사를 하나의 TransactWriteItems 로 한다. 연결 확인 조건이 실패하면 403 `RECENT_LOGIN_REQUIRED` 다. 동의 토큰 조건이 실패하거나 둘 다 실패하면 403 `CSRF_INVALID` 다. 실패하면 아무것도 바꾸지 않는다.
- **다시 로그인(MUST).** 같은 연결 요청의 기존 기록과 `clientId` 또는 `login_ref` 가 다르면 기존 코드와 확인을 이어 쓰지 않는다. 다시 로그인한 경우가 여기에 든다. 409 `CONNECT_RESTART_REQUIRED` 로 답하고, 화면은 Claude 에서 연결을 처음부터 다시 시작하도록 안내한다.
- 만료는 저장된 시각으로만 판정한다. `ttl` 은 코드 만료 + 600초 + 86400초이고 정리에만 쓴다.
- 이메일별 횟수 기록에는 세는 기간의 끝 이후로 `ttl` 을 둔다(MUST). 기간 안의 판정은 저장된 시각으로 하고 `ttl` 은 정리에만 쓴다.
- 저장소, 키, 메일 장애 때는 거부한다(fail-closed). 웹 로그인과 웹 사용은 계속된다.

**M.7.4 API**

둘 다 POST 이고 Bearer 와 Origin 을 확인하며 `Cache-Control: no-store` 다. CORS 는 `consent/token` 과 같은 규칙을 쓴다.

| 경로 | 요청 | 200 응답 |
|---|---|---|
| `/api/v1/auth/dev-ai/consent/email-code/request` | `{clientId, interactionUid}` | `{maskedEmail, expiresIn, resendAfter}`. 같은 묶음의 확인 효력이 남아 있으면 메일 없이 `{verified: true}`. 효력이 지났으면 409 `CONNECT_RESTART_REQUIRED` |
| `/api/v1/auth/dev-ai/consent/email-code/confirm` | `{clientId, interactionUid, code}` | `{verified: true}` |

- 받는 주소는 계정이 소유한 확인된 이메일뿐이다. 요청에서 주소를 받지 않는다. 응답에는 첫 글자와 도메인만 보이는 가린 주소를 넣는다.
- 오류: 400 `INVALID_REQUEST`(형식 위반, 모르는 필드), 401 `UNAUTHENTICATED`, 403 `CSRF_INVALID`(Origin), 403 `DEV_AI_NOT_GRANTED`, 403 `RECENT_LOGIN_REQUIRED`(로그인 방법, 연결 요청, 시간이 맞지 않음. 구분하지 않는다), 403 `CODE_INVALID`(틀림, 만료, 이미 씀, 다른 앱. 구분하지 않는다), 409 `CONNECT_RESTART_REQUIRED`(코드 요청에서만. `clientId` 또는 `login_ref` 가 다르거나 확인의 효력이 지남), 429 `CODE_LIMITED`, 503.
- 코드 요청의 검사 순서(MUST): Bearer 와 Origin → 계정 상태와 자격 → 로그인 방법과 연결 요청 → 같은 연결 요청의 기존 기록 → 로그인 완료 시각 → 발송 한도. 기존 기록에서 409 나 `verified: true` 가 정해지면 뒤의 검사로 넘어가지 않는다.
- 화면은 연결 요청(`interactionUid`)마다 자동 발송을 1번 시도한다(MUST). 자동 재시도는 없다. 이후 추가 발송은 사용자가 "다시 받기"를 누를 때만 요청한다. (개정안 2026-12-28, 발효 전. 그때까지는 버튼을 누를 때만 발송)
  - 다시 들어온 경우(뒤로 가기, 새로고침 포함): 같은 탭에서 그 연결 요청에 이미 자동 발송을 시도했으면 자동으로 보내지 않고, 코드 입력칸과 "다시 받기"를 보인다.
  - 시도 표시(MUST): 자동 요청을 보내기 전에 같은 탭의 `sessionStorage` 에 표시를 남긴다. 응답을 기다린 뒤에 남기지 않는다. 식별자를 그대로 두지 않고 `interactionUid` 의 SHA-256 해시를 키로 쓰며, 값에는 "시도함" 표시만 둔다. 이메일·코드·토큰은 저장하지 않는다(MUST NOT). 저장할 수 없으면 자동 발송하지 않고 "다시 받기"를 보인다.
  - 식별자 성격: 계약은 `interactionUid` 를 비밀이라고 명시하지 않는다. 다만 연결 진입에서는 Identity 로그인 주소로 가는 302의 쿼리로, 해제 consume 에서는 URL 조각으로 전달되고(§10.2), 토큰 결합 값이며, 로그 금지 목록(M-T59)에 든다. 그래서 비밀에 준하는 값으로 보고 해시만 키로 쓴다.
  - 다른 탭 사이는 보장하지 않는다. 이때는 서버의 60초 간격과 연결 요청마다 3통 한도가 막는다.
  - 자동 요청이 429, 503이거나 응답이 없으면 코드 입력칸과 "다시 받기"를 보인다. 보냈다고 말하지 않는다(MUST NOT).
  - 403 `RECENT_LOGIN_REQUIRED` 와 409 `CONNECT_RESTART_REQUIRED` 는 Claude 에서 연결을 처음부터 다시 시작하라고 안내한다.
  - 자동 재시도의 예외(MUST): 401 `UNAUTHENTICATED` 를 받으면 로그인 정보를 1번 갱신하고 같은 요청을 1번만 다시 보낸다. 401 은 검사 순서의 첫 단계(Bearer 확인)에서 거절되므로 메일을 보내지 않는다.
  - 진입 조건(사실 확인): 연결 요청의 동의 흐름이 연결 확인을 요구할 때만 이 화면에 온다. 코드 요청은 같은 연결 요청에 묶인 Google 로그인이 콜백을 끝낸 뒤 600초 안일 때만 받는다(M.7.3 요청 가능 시간). 그래서 오래된 웹 세션만으로는 요청이 거부된다.
  - 확인이 끝나면 앱 이름과 권한을 보여 주고 동의를 받는다. 연결 허용은 자동으로 하지 않는다(MUST NOT).

**M.7.5 메일과 감사**
- 메일에는 고정 표의 앱 이름, 코드, 유효 시간, 요청하지 않았을 때 할 일을 적는다. 요청에서 받은 값과 바로 승인되는 링크는 넣지 않는다(MUST NOT). 코드는 제목에 넣지 않는다.
- 연결 해제 안내는 그 경로가 실제로 동작함을 확인한 뒤에만 넣는다.

| 사건 | 남기는 때 | 기록 실패 때 |
|---|---|---|
| DEV_AI_CONNECT_CODE_SENT | 발송 요청이 성공했을 때 | 고정 코드만 앱 로그에 남긴다 |
| DEV_AI_CONNECT_CODE_VERIFIED | 확인 트랜잭션 안 | 확인도 실패 |
| DEV_AI_CONNECT_CODE_LOCKED | 시도 상한에 닿았을 때 | 거부는 그대로, 고정 코드만 앱 로그에 남긴다 |

- 필드는 M.4 의 필드에 고정 표의 `clientId` 를 더한다. 이메일, 코드, 코드 해시, `interactionUid`, `login_ref` 는 남기지 않는다(MUST NOT).

**M.7.6 Google 사용자의 연결 해제와 활성화 조건**
- Google 사용자는 해제를 시작하기 직전에 Google 웹 로그인을 새로 하고, 그 로그인의 Dev AI Access 로 기존 해제 절차(§10.2.b)를 진행한다. 재동의가 필요한 이용자는 새 Google 로그인 뒤 O.5 의 해제 전용 Access 로 진행한다. 해제 화면으로 돌아와 Access 가 없으면 `session/refresh` 를 한 번 호출해 받을 수 있다. 받은 Access 가 `google` 이 아니거나 아래 시간 조건을 벗어나면 쓰지 않는다(MUST NOT). Access 는 메모리에만 둔다. 새 공용 로그인이나 세션 체계는 만들지 않는다.
- Core 는 `login_method=google` 이면 `−O-2 ≤ now − login_completed_at ≤ 600초` 를 확인한다. 벗어나거나 값이 없으면 403 `RECENT_LOGIN_REQUIRED` 로 답한다(MUST).
- 화면은 대상 계정을 가린 이메일로 보여 주고 사용자의 확인을 받는다(MUST). 표시할 값이 없으면 진행하지 않는다. 이를 위해 Google 세션의 갱신 응답에 표시용 `maskedEmail` 을 더한다.
- 이메일 사용자의 해제 절차, 검사, 응답은 바꾸지 않는다. 예외로 토큰 발급 시각과 폐기 마커의 비교(P.6)는 이메일 사용자에게도 적용한다.
- **활성화 조건(MUST).** Google 사용자의 Claude 연결은, 사용자가 스스로 연결을 끊는 경로와 권한 회수가 실제로 동작함을 확인한 뒤에만 켠다. 운영자의 차단만으로 이 조건을 대신하지 않는다. 해제 기능의 활성화는 별도 승인이다.
- **활성화 순서(MUST).** `login_method` 를 기록하는 서버를 배포한 뒤에만 Google 로그인을 켠다.

**M.7.7 발효로 바꾼 문장 (이력)**

2026-12-23 발효 승인에 따라 본문에 적용했다. "이전" 문장은 이력이며 규범이 아니다. 규범은 본문이다.

| 위치 | 이전 | 적용한 내용 |
|---|---|---|
| DEC-168 | "새 `/authorize` 요청마다 Identity 재인증과 명시적 동의 확인을 수행한다." | 유지한다. Google 로그인의 재인증 부분만 M.7 연결 확인으로 예외를 둔다. 새 로그인과 명시적 동의는 유지한다 |
| DEC-187 Owner 결정 | "실제 재인증 증거를 검증할 수 없으면 Google 웹 로그인은 허용하되 Claude 연결 동의는 fail-closed한다." | 유지하고, 발효를 승인하는 뒤이은 결정에 예외를 기록한다. 유효한 M.7 연결 확인이 있을 때만 동의할 수 있다 |
| DEC-187 제안 (1)(2) | "auth_time이 없거나 오래되면 로그인은 성공시키고 연결용 증거만 비워 둔다." | 유지하고 더한다. 서버가 로그인 방법을 기록한다. Google 로그인의 동의는 M.7 연결 확인을 요구하고 확정과 한 트랜잭션으로 검사한다. 인증 증거의 사용 기록은 비밀번호 로그인에만 쓴다 |
| DEC-187 DEC-168 과의 관계 | "이 범위에서 DEC-168 의 "새 /authorize 마다 재인증"을 좁힌다." | 유지하고 더한다. Google 연결은 재인증 없이 M.7 연결 확인으로 동의할 수 있다. 새 Google 로그인과 명시적 동의는 연결마다 한다 |
| DEC-187 알려진 한계 | "auth_time을 받지 못하는 동안 Google 사용자는 웹만 쓰고 Claude를 연결하지 못한다. auth_time 을 받더라도 Google 인증이 10분을 넘은 사용자는 연결할 수 없다." | "M.7 이 활성화되기 전에는 Google 사용자는 웹만 쓴다. 연결 확인은 재인증이 아니며 Google 계정과 메일함의 보호 수준에 의존한다." |
| M.1 | "재인증 증거를 검증할 수 없으면 Google 웹 로그인은 허용하고 Claude 연결 동의는 거부한다(fail-closed)." | "재인증 증거를 검증할 수 없으면 Google 웹 로그인은 허용한다. Claude 연결 동의는 유효한 M.7 연결 확인이 있을 때만 허용하고, 없으면 거부한다(fail-closed)." |
| M.2 `auth_time` 요청 방법 | "이 형식으로 요청한다. 실제 응답은 미확정" | "DEV 실측 때만 이 형식으로 요청한다. 출시 동작에서는 보내지 않는다. 실제 응답은 미확정" |
| M.2 (2) | "`auth_time` 이 아래를 모두 만족할 때만 증거로 기록한다." | 실측과 별도 결정 뒤에만 적용한다. 그 전에는 응답에 `auth_time` 이 있어도 기록하거나 판정에 쓰지 않는다 |
| M.2 (3) | "Claude 연결 동의는 M.3 에 따라 거부한다." | "유효한 M.7 연결 확인이 없으면 Claude 연결 동의를 거부한다." |
| M.2 한계 | "auth_time 을 받더라도 Google 인증이 10분을 넘은 사용자는 연결할 수 없다." | "Google 의 최근 재인증을 확인할 수 없는 사용자는 M.7 연결 확인으로만 연결할 수 있다." |
| M.2 한계 | "Google 이 claims 요청을 오류로 거부하는 것이 실측되면, 이 요청을 빼고 연결용 증거 없이 웹 로그인만 허용하는 방식으로 고친 뒤에만 활성화한다." | "claims 요청은 출시 동작에서 보내지 않으므로, 실측에서 거부되더라도 출시 동작은 바뀌지 않는다." |
| M.2 한계 | "실측으로 확인될 때까지 Google 사용자의 Claude 연결이 된다고 안내하지 않는다." | "M.7 의 실제 연결 시험이 끝날 때까지 Google 사용자의 Claude 연결이 된다고 안내하지 않는다." |
| M.2 대안표 "채택" | "로그인은 허용하고, 검증된 `auth_time` 이 있을 때만 연결 동의를 허용" | "이전 채택"으로 바꾼다. 정상 Google 사용자가 연결하지 못할 수 있어 M.7 예외로 보완한다 |
| M.2 대안표 "다" | "메일함 접근은 정해진 증거(`auth_time`)가 아니다. 발송 비용과 단계도 늘어난다" | "다 (채택, 예외)"로 바꾼다. 재인증은 아니지만 정상 Google 사용자가 연결할 방법이 필요하다. 발송 비용과 단계가 늘어난다 |
| M.3 최근 인증 시각 | "Google 은 M.2 (2)를 만족한 `auth_time` 이다." | "Google 은 별도 결정 전까지 이 값을 비워 둔다. 연결 동의는 M.7 연결 확인으로 판정한다." |
| M.3 전달·갱신 | "refresh 로 받은 새 Access 도 처음 로그인의 두 값을 그대로 갖는다." | "refresh 로 받은 새 Access 도 처음 로그인의 값(`login_at`, `login_interaction`, M.7.2 의 세 값)을 그대로 갖는다." |
| M.3 검사 표 | "`−O-2 ≤ now − login_at ≤ 600초`" | 비밀번호 로그인에만 적용한다. Google 로그인은 유효한 M.7 연결 확인을 본다. 로그인 방법이 없거나 알 수 없으면 거부한다 |
| M.3 시간 창 | "`login_at` 이 없거나 형식이 틀리면 거부한다(fail-closed)." | "비밀번호 로그인에서 `login_at` 이 없거나 형식이 틀리면 거부한다(fail-closed). 연결 확인으로 넘기지 않는다(MUST NOT)." |
| M.3 1회 사용 | "이메일과 Google 에 똑같이 적용한다." | "비밀번호 로그인에 적용한다. Google 로그인은 M.7.3 의 동의 확정 규칙을 쓴다." |
| M.3 거부 응답 | "창 초과, 값 없음, 연결 요청 불일치를 구분하지 않는다." | 유지하고 하나를 더한다. Google 로그인이고 연결 요청이 일치하는데 유효한 연결 확인만 없으면 `"reason": "connect_confirmation_required"` 를 함께 준다 |
| M.3 화면 | "이 응답을 받으면 토큰을 갱신하지 않고 로그인 화면으로 보낸다." | "이 응답을 받으면 토큰을 갱신하지 않는다. 사유가 `connect_confirmation_required` 면 동의 화면에서 연결 확인 단계를 보이고, 그 밖에는 로그인 화면으로 보낸다." |
| M.3 화면 | "지금은 Google 로그인으로 Claude 를 연결할 수 없다고 안내한다." | "Claude 에서 연결을 다시 시작하도록 안내한다." |
| M.3 사용자에게 보이는 결과 | "최근 인증 시각부터 10분 안에 동의한다." | "비밀번호 로그인은 최근 인증 시각부터, Google 로그인은 연결 확인부터 10분 안에 동의한다. 연결 요청의 만료가 먼저 올 수 있다." |
| M.3 적용하지 않는 곳 | "연결 해제 경로에는 이 검사를 더하지 않는다." | 유지한다. Google 사용자의 해제에는 M.7.6 의 로그인 완료 시각 확인만 적용한다 |
| M.4 필드 | "연결 진입인데 연결용 최근 인증 증거가 없는 로그인은 DEV_AI_GOOGLE_LOGIN 성공으로 남기고 고정 사유 코드로 구분한다." | "연결 진입의 Google 로그인은 DEV_AI_GOOGLE_LOGIN 성공으로 남긴다. 증거 유무를 나누는 사유 코드는 `auth_time` 을 쓰기로 정한 뒤에만 쓴다." |
| M.5 | "두 값이 없는 기존 Access 로는 연결에 동의할 수 없고 다시 로그인해야 한다." | "필요한 로그인 값이 없는 기존 Access 로는 연결에 동의할 수 없고 다시 로그인해야 한다." |
| §10.2 G4 소비 | "같은 조건의 소비를 인증 증거 사용 기록과 하나의 `TransactWriteItems` 로 묶는다(부록 M.3)." | "비밀번호 로그인은 인증 증거 사용 기록과, Google 로그인은 연결 확인 검사와 하나의 `TransactWriteItems` 로 묶는다(부록 M.3·M.7)." |
| §10.2 G2 확정 | "인증 증거 사용 기록을 같은 트랜잭션에 쓴다(부록 M.3)." | "비밀번호 로그인은 인증 증거 사용 기록을 쓰고, Google 로그인은 연결 확인을 같은 트랜잭션에서 검사한다(부록 M.3·M.7)." |
| §10.2 G2 오류 표 | "최근 로그인 확인 실패. 동의 토큰은 소비하지 않는다(부록 M.3)" | "비밀번호 로그인의 최근 로그인 확인 실패, 또는 Google 로그인의 연결 확인 실패. 동의 토큰은 소비하지 않는다(부록 M.3·M.7)" |
| §10.2.b 2단계(해제) | "Core 가 Bearer 토큰 인증과 CSRF 검증을 하고, 인증된 `accountId` 를 확정한다." | 유지하고 Google 로그인에만 M.7.6 의 시간 확인을 더한다. 이메일 사용자의 Bearer 출처와 검사는 바꾸지 않는다 |
| §10.2.b 해제 화면의 토큰 | "해제 화면은 `session/refresh` 로 토큰을 얻으면 MUST NOT 이다." | "이메일 사용자는 유지한다. `login_method=google` 인 세션만, 해제 시작 직전에 새로 한 Google 웹 로그인의 Dev AI Access 를 쓸 수 있다. 해제 화면으로 돌아와 Access 가 없으면 `session/refresh` 를 한 번 호출해 받을 수 있다. 받은 Access 가 `google` 이 아니거나 M.7.6 의 시간 조건을 벗어나면 쓰지 않는다(MUST NOT). Access 는 메모리에만 둔다." |
| §10.2.b 해제 화면의 진입점 | "로그인 진입점은 해제 화면 안에 둔다" | 이메일 사용자는 유지한다. Google 사용자는 해제 시작 직전에 기존 Google 웹 로그인을 쓴다 |
| §10.2.b CORS 경로 | "wildcard 는 허용하지 않으며 그 밖의 경로는 MUST NOT 이다." | 유지하고 M.7.4 의 두 경로만 더한다. Origin 은 `DEV_AI_FE_ORIGIN` 정확 일치, 메서드는 POST 와 OPTIONS, credentials 는 허용하지 않는다. 부록 J 의 공개 경로와 CORS 목록에도 같은 두 경로를 더한다. 활성화는 별도 Owner Gate 다 |
| RPL-447 해제 재로그인 | "Core 토큰은 메모리에만 두고 refresh token 은 웹에 저장하지 않으며 해제 화면 진입마다 다시 로그인한다." | 이메일 사용자는 유지한다. Google 사용자는 해제 시작 직전에 Google 웹 로그인을 새로 하고 600초 안에만 해제한다. Access 는 메모리에만 둔다. refresh token 은 기존 Dev AI 웹 세션의 쿠키로만 다룬다 |
| RPL-447 해제 재로그인 위치 | "연결 해제 시 재로그인은 해제 화면 안에서 한다" | 이메일 사용자는 유지한다. Google 사용자는 해제 시작 전에 기존 Google 웹 로그인을 쓴다 |
| 부록 J access 클레임 | "연결용 최근 인증 시각 `login_at` 과 로그인에 묶인 연결 요청 `login_interaction` 을 더하는 제안은 부록 M.3 이다." | M.7.2 의 세 클레임을 더한다 |
| §L.3 3 | "도 보낸다. max_age 를 계속 보낼지는 실측 뒤 정한다(부록 M.2)." | "`auth_time` 을 요청하는 claims 는 출시 동작에서 보내지 않는다(MUST NOT). DEV 실측 때만, 기본이 꺼진 DEV 전용 설정으로 보낸다. max_age 를 계속 보낼지는 실측 뒤 정하며 재인증 증거로 쓰지 않는다." |
| §L.3 3-1 | "증거는 검증된 id_token 의 auth_time 뿐이다." | "최근 재인증의 증거는 검증된 id_token 의 auth_time 뿐이다. 연결 동의는 재인증 증거가 아닌 M.7 연결 확인을 예외로 받는다." |
| §L.3 (f-1) | "로그인은 끝내고 "연결용 최근 인증 증거 없음"으로 기록하며, Claude 연결 동의만 거부한다(부록 M.2·M.3)." | "auth_time 을 로그인과 동의 판정에 쓰지 않는다. 로그인은 끝내고, M.7 연결 확인이 없으면 Claude 연결 동의만 거부한다." |
| invalid_state 안내 | "이 경우 로그인은 성공하고, 동의 경로가 403 `RECENT_LOGIN_REQUIRED` 로 답한다(부록 M.3)." | "이 경우 로그인은 성공하고, 동의 경로가 M.7 연결 확인을 요구한다." |
| 부록 L 결정 표 8 | "발효되면 증거는 검증된 auth_time 뿐이고, 없거나 오래되면 로그인은 허용하고 연결 동의만 거부한다(부록 M.2·M.3)" | "재인증 증거는 검증된 auth_time 뿐이다. 없거나 오래돼도 로그인은 허용하며, 연결 동의에는 M.7 연결 확인이 필요하다" |
| §L.8 감사 사건 | "기록 사건: DEV_AI_GOOGLE_SIGNUP, DEV_AI_GOOGLE_LOGIN, DEV_AI_GOOGLE_EMAIL_IN_USE, DEV_AI_GOOGLE_PENDING_TAKEOVER, DEV_AI_GOOGLE_NOT_GRANTED." | DEV_AI_CONNECT_CODE_SENT, DEV_AI_CONNECT_CODE_VERIFIED, DEV_AI_CONNECT_CODE_LOCKED 를 더한다. 필드는 M.7.5 를 따른다 |
| 부록 J `session/refresh` 응답 | "`/api/v1/auth/dev-ai/session/refresh`" | 경로와 기존 응답은 유지하고, `login_method=google` 인 세션의 응답에만 표시용 `maskedEmail` 을 더한다. 이메일 세션의 응답은 바꾸지 않는다 |

**M.7.8 추가 시험 목록 (전부 NOT_RUN)**

| 번호 | Given | When | Then |
|---|---|---|---|
| M-T39 | 연결 진입 Google 로그인, `auth_time` 없음 | 코드 요청, 확인, 동의 | 연결 완료. `login_at` 은 비어 있음 |
| M-T40 | 이메일 로그인, `login_method` 없음, 모르는 값(각각) | 코드 요청과 확인 | 거부, 메일 없음. 이메일 로그인의 동의는 기존 규칙대로, 나머지의 동의는 거부 |
| M-T41 | 연결 요청 A, 앱 X 의 코드와 확인 | 다른 연결 요청, 다른 앱, 같은 계정의 다른 로그인에서 사용(각각) | 거부. 동의 토큰 미소비 |
| M-T42 | 발급된 코드 | 299초, 300초에 확인 | 299초는 허용, 300초는 거부 |
| M-T43 | 연결 요청 없는 웹 로그인 | 코드 요청 | 403, 메일 없음 |
| M-T44 | 가입 인증 코드와 연결 확인 코드 | 서로 다른 용도에 입력 | 둘 다 거부 |
| M-T45 | 연결 요청별, 이메일별 시도 상한, 횟수 쓰기 실패(각각) | 맞는 코드 확인 | 비교하지 않고 거부 또는 503. 재발송으로 풀리지 않음 |
| M-T46 | 연결 확인 완료 | 600초, 601초에 동의 | 600초는 허용, 601초는 403. 동의 토큰 미소비 |
| M-T47 | 같은 코드 | 동시에 두 번 확인 | 확인 전환 1회, 감사 1건 |
| M-T48 | 확인과 재발송이 겹침, 두 탭의 동시 발송(각각) | 동시에 실행 | 확인 기록을 지우지 않음. 유효한 코드는 하나, 메일 1통 |
| M-T49 | 60초 안 재발송, 연결 요청의 네 번째 발송, 이메일의 하루 11번째 발송(각각) | 코드 요청 | 429, 메일 없음 |
| M-T50 | 연결 메일 한도 소진, 가입 관련 메일 한도 소진(각각) | 다른 쪽 메일 요청 | 서로 영향 없음 |
| M-T51 | 연결 확인 뒤 토큰 갱신 | 동의 | 허용. 로그인 값이 그대로 |
| M-T52 | 동의 확정 순간 연결 확인이 무효 | `consent/confirm` | 동의 토큰 미소비, 핸드오프 없음 |
| M-T53 | 저장소, 키, 메일 장애(각각) | 코드 요청과 확인 | 503 또는 거부. 웹 사용은 정상 |
| M-T54 | 코드를 받거나 확인한 뒤 같은 연결 요청에서 다시 Google 로그인, 다른 `clientId`, 확인 효력이 지남(각각) | 코드 요청 | 409 `CONNECT_RESTART_REQUIRED`, 메일 없음. 새 연결 요청에서는 정상. 같은 묶음의 효력이 남아 있으면 메일 없이 `verified: true` |
| M-T55 | Google 로그인 완료 뒤 600초, 601초, 값 없음(각각) | 코드 요청, 연결 해제 | 600초만 허용 |
| M-T56 | 출시 설정과 실측 설정(각각) | Google 로그인 시작 | 출시 설정은 `auth_time` 을 요청하지 않음. 실측 설정은 DEV 밖에서 시작 거부 |
| M-T57 | 이메일 사용자 | 로그인, 갱신, MCP 호출, 연결 해제 | 기존과 같은 결과 |
| M-T58 | Google 사용자가 새로 로그인하고 표시된 계정을 확인 | 연결 해제 | 이전 연결의 MCP 호출과 갱신이 거부됨. 표시 값이 없으면 진행하지 않음. `session/refresh` 는 한 번만 호출하고, 받은 Access 가 `google` 이 아니면 쓰지 않음 |
| M-T59 | 응답, 로그, 감사 | 전체 흐름 | 코드, 코드 해시, 전체 이메일, `interactionUid`, `login_ref` 가 없음 |
| M-T60 | DEV 의 Gmail 과 Google Workspace 계정 | 실제 Claude 연결과 해제 | 연결 요청 만료 전에 완료. 메일 도착 시간과 해제 시간을 기록 |
| M-T61 | 연결 요청의 첫 진입 | 화면 진입 | 자동 발송 1통. 코드 입력칸과 다시 받기 표시 |
| M-T62 | 같은 탭에서 뒤로 가기, 새로고침 | 같은 연결 요청으로 다시 진입 | 추가 0통. 자동 발송 없이 입력칸과 다시 받기 표시 |
| M-T63 | 두 탭에서 같은 연결 요청 | 각 탭에서 진입 | 서버의 60초 간격과 3통 한도가 막음. 합계는 3통을 넘지 않음 |
| M-T64 | 자동 요청이 429, 503, 응답 없음(각각) | 화면 진입 | 입력칸과 다시 받기 표시. 보냈다고 말하지 않음 |
| M-T65 | 자동 요청이 401 | 화면 진입 | 로그인 정보 갱신 1회, 같은 요청 1회. 거절된 요청은 메일 없음 |
| M-T66 | 403 `RECENT_LOGIN_REQUIRED`, 409 `CONNECT_RESTART_REQUIRED`(각각) | 화면 진입 | 연결을 처음부터 다시 시작하라는 안내 |
| M-T67 | `sessionStorage` 저장 불가 | 화면 진입 | 자동 발송 없음. 다시 받기 표시 |

## 부록 N. 탈퇴·이메일 미인증 계정의 삭제 (RPL-626, 발효 승인 Accepted, 2026-12-23 Owner · 구현 전)

> **상태.** Owner 가 발효를 승인했다(2026-12-23, Main 세션 전달). 이 저장소의 규칙(DEC-179)에 따라 효력은 이 내용이 `main` 에 병합된 때 생긴다. 서버 핵심 구현은 같은 날 명시적으로 위임됐다. **구현 전이며 지금 서비스의 실제 동작이 아니다.** 배포, 기능 활성화, AWS·권한 적용은 승인되지 않았고 각각 별도 승인이다. 본문의 방식, 이름, 값은 작성자가 제안했고 `main` 병합 때 계약이 된다. "잠정"이나 "미정"으로 적은 값은 확정이 아니다. **실제 계정 삭제는 승인되지 않았다.** 기간은 모두 잠정값이고 법률 검토 전이다. 결정 기록은 DEC-189 다.
>
> **단계 구분.** 계약 발효와 구현 위임은 승인됐다. 독립 검수, DEV 배포, 기능 활성화는 각각 따로 거친다.


**해결할 문제.** 이전 계약은 탈퇴한 계정의 상태 행을 무기한 남겼고, 이메일 인증을 마치지 않은 계정의 상태 행도 지울 수 없게 했다. 필요가 끝난 정보를 지우되, 폐기한 토큰이 되살아나거나 다른 사람의 계정이 지워지지 않아야 한다.

**적용 범위.** DynamoDB 가 정본인 Dev AI 계정만 다룬다. Aurora 에 원천이 있는 계정, 다른 제품의 이용 정보가 있는 계정, 가입 처리가 `IN_PROGRESS` 인 계정은 이 절차로 지우지 않는다(MUST NOT). 판단할 수 없으면 지우지 않는다.

**즉시 차단과 최종 삭제의 차이.** 탈퇴하면 먼저 이용을 막고, 그 뒤 정보를 나눠 지운다. 아래 절의 규칙을 옮긴 것이다.

| 시점 | 일어나는 일 | 근거 |
|---|---|---|
| 탈퇴 처리(W2) 커밋 | 로그인, 웹 refresh, 새 AI 연결, Claude 의 다음 MCP 호출과 갱신이 모두 거부된다. 되돌릴 수 없다 | N.2 W2·W3, §3.10 |
| 같은 시점의 이미 발급된 웹 access | 토큰 자체는 회수하지 않으며 최대 30분 뒤 만료된다. 계정 상태를 확인하는 동의와 연결 해제에는 바로 쓸 수 없다 | §4.8, N.1 의 1 |
| 거부를 확인한 뒤(W4) | 이메일, 로그인 아이디, 비밀번호, 외부 로그인 연결, 프로필이 운영 저장소에서 지워진다 | N.2 W4·W5 |
| 가입 정보가 0건임을 확인한 뒤(W5-1) | 로그인 묶음, 종결된 처리 표식, 감사 행이 지워진다. 91일을 기다리지 않는다 | N.2 W5-1 |
| 91일 뒤부터 100일 안(W6) | 이름이나 이메일 없이 남긴 계정 번호, 상태, 연결 해제 요청 기록, 로그인 연결 기록이 지워진다 | N.2 W6 |
| 각 삭제 뒤 최대 35일 | 백업에 남아 있던 사본이 사라진다. 복원하면 서비스를 열기 전에 다시 지운다 | N.2, N.5 |

**데이터 종류별 삭제 시점.** "확정"은 이미 정해진 수명, "잠정"은 법률 검토 전의 계약 값, "미정"은 정하지 않은 값이다. 주요 종류만 보인다. 전체 목록과 예외는 N.2 표를 따른다. 폐기가 확정되지 않은 `RevokeRetry#`에는 `ttl`이 없으며, 남아 있으면 W6을 시작하지 않는다.

| 데이터 | 탈퇴한 계정 | 이메일 인증을 마치지 않은 계정 | 구분 |
|---|---|---|---|
| 이메일, 로그인 아이디, 비밀번호, 프로필, 외부 로그인 연결 | W4 에서 삭제. 접수부터 W4 까지의 처리 기한은 미정 | 조건(U1–U6)을 만족하면 한 번에 삭제. 가입 신청 뒤 7일(잠정)에 자동으로 지우고, 본인이 요청하면 더 일찍 지운다(N.3.1) | 탈퇴 처리 기한은 미정, 미인증 7일은 잠정 · 법률 검토 |
| 연령 확인과 약관 동의 기록(버전별 전부) | W4 에서 가입 정보와 함께 삭제. 처리 기한은 위와 같다 | 가입 정보와 함께 | 미정 · 법률 검토 |
| 인증 코드 | W4 에서 삭제하거나 그 전에 만료 | 가입 정보와 함께 삭제하거나 그 전에 만료 | 확정(`ttl`) |
| 이메일별 횟수 기록 | 지우지 않고 기존 `ttl` 로 정리 | 같다 | 확정(`ttl`) |
| 웹 refresh | 탈퇴 때 거부. 기록은 최대 90일 뒤 `ttl` 로 정리 | 없다(U5) | 확정(§4.8) |
| 로그인 묶음, 종결된 처리 표식, 감사 행 | W5-1 에서 삭제. 91일을 기다리지 않는다 | 로그인 묶음은 없다(U5). 종결된 표식과 감사 행은 가입 정보와 함께 | 잠정 · 법률 검토 |
| 연결 동의, Grant, 발급 이력, MCP 토큰 | 탈퇴 때 거부. 기록은 최대 90일 8시간 10초 뒤 `ttl` 로 정리 | 없다(U6) | 확정(§10.2) |
| 연결 해제 요청 기록, 로그인 연결 기록 | 91일 뒤부터 100일 안 | 없다 | 잠정 · 법률 검토 |
| 계정 번호와 상태 행 | 91일 뒤부터 100일 안 | 가입 정보와 함께 | 잠정 · 법률 검토 |
| 삭제 대장의 계정 번호 | 상태 행을 지운 뒤 40일까지 | 삭제 뒤 40일까지 | 잠정 · 법률 검토 |
| 계정 번호를 뺀 처리 기록 | 개인정보 보존 정책이 정함 | 같다 | 미정 · 법률 검토 |
| 백업 사본 | 각 삭제 뒤 최대 35일 | 같다 | 확정(PITR). 적정한 기간인지는 법률 검토 |

`ttl` 정리는 만료 시각보다 늦어질 수 있다. 만료된 기록은 지워지기 전에도 쓸 수 없다. 부록 M·O·P 가 만드는 단기 기록은 N.2 표를 따른다. 앱 로그와 운영자 접근 기록은 이 계약이 정하지 않으며 개인정보 보존 정책을 따른다.

### N.1 원칙 (MUST)

1. **행이 없으면 거부한다.** 로그인, refresh, 동의 토큰 발급·확정, 핸드오프, code 교환, OAuth refresh, MCP 호출, 연결 해제, Snapshot 읽기는 계정 행이 없으면 모두 거부한다. 조회 실패는 503 이다. 행 없음을 "차단된 적 없음"으로 해석하지 않는다(MUST NOT).
2. **번호를 다시 쓰지 않는다.** `sub`(accountId)는 가입 때마다 암호학적 난수로 만든 UUID v4 다. 사용자 입력, 이메일, 이전 계정 번호에서 만들지 않는다. 생성 때 부재 조건으로 기존 행과의 충돌을 거부한다. 지운 번호를 어떤 경로로도 지정해 만들 수 없다. 재사용이 없다는 보장은 영구 보존이 아니라 이 생성 규칙에서 얻는다. 무작위 값이 다시 나올 확률은 0 이 아니지만 무시할 수 있을 만큼 작다.
3. **TTL 로 지우지 않는다.** `account_status` 행에 `ttl` 을 두지 않는 규칙은 유지한다. 애플리케이션과 예약 작업도 행을 지우지 않는다. 예외는 N.3.1 의 미인증 가입 정리 작업 하나다.
4. **검수된 절차만 지운다.** 운영자 절차는 실행할 때마다 건별 승인을 받는다. N.3.1 의 정리 작업은 건별 승인 대신 기능 활성화 때 별도 Owner 승인을 받는다. 승인은 확인한 대상 계정에만 유효하다. Identity, OAuth, MCP 의 실행 역할에는 삭제 권한을 더하지 않는다. 삭제 전용 역할은 필요한 테이블과 항목으로 제한한다. oauth-state 에서는 `DisconnectOp#` 과 `LoginInteraction#` 접두사의 삭제만 허용한다. 권한 변경은 별도 승인이다.
5. **삭제는 상태 전이가 아니다.** `WITHDRAWN` 은 계속 종단 상태다. 정지 해제와 자격 재부여를 하지 않는다.

### N.2 탈퇴한 계정

**기간.** 기준 시각은 `WITHDRAWN` 전이가 커밋된 서버 시각 `withdrawnAt` 이다. 상태 행에 한 번만 기록하고 바꾸지 않는다. 마커는 복원 때 올라가므로 기준으로 쓰지 않는다.

| 항목 | 잠정값 | 근거 |
|---|---|---|
| 하한 | `withdrawnAt` + 91일 | 동의 뒤 Grant 발급 최대 8시간 + Grant·refresh 절대 수명 90일 + O-2(§5.5 의 시계 오차 10초). 진행 중이던 발급의 여유를 포함한다 |
| 상한 | `withdrawnAt` + 100일 | 하한 뒤의 확인과 재시도를 위한 여유 9일(Owner 승인 2026-12-23). 이름이나 이메일 없이 남긴 최소 보안 기록에만 적용한다. 가입 정보는 W4 에서 먼저 지운다 |
| 하한을 다시 계산할 때 | 토큰 수명이나 새 토큰 종류가 바뀔 때 | 모든 토큰의 최대 수명보다 하한이 짧으면 삭제를 시작하지 않는다(MUST NOT) |

백업에는 삭제 뒤에도 보존 기간(PITR 최대 35일) 동안 남는다. 상한은 운영 저장소의 기간이며 백업에서 사라지는 날이 아니다.

**기간의 계산(모두 잠정).** 기준은 `withdrawnAt` 이다.

| 값 | 계산 | 뜻 |
|---|---|---|
| 91일 | 동의 재사용 8시간 + Grant·refresh 절대 수명 90일 + O-2 10초 = 90일 8시간 10초를 날 단위로 올림 | 탈퇴한 계정은 W2 부터 상태 행으로 거부되고, 행을 지운 뒤에는 행 없음으로 거부된다. 91일은 이 "행 없음 거부"가 실패해도 옛 연결이 모두 만료돼 있게 하고, 남은 연결 기록과 폐기 재처리를 끝까지 확인하는 기간이다(이중 방어) |
| 100일 | 91일 + 확인과 재시도 여유 9일 | 최소 보안 기록과 상태 행을 지워야 하는 마지막 날이다. 백업 35일은 더하지 않는다. 복원하면 서비스를 열기 전에 삭제를 다시 적용하기 때문이다(N.5) |
| 140일 | 100일 + 삭제 대장의 계정 번호 40일 | 100일 안에 지우고 복원이 없을 때 계정 번호가 처리 기록에서 사라지는 가장 늦은 날이다. 대장 번호는 마지막 삭제 뒤 40일 둔다. 상태 행을 91일에 지우면 131일이다 |

- **35일과 40일.** 마지막 삭제 뒤에도 최대 35일 동안은 지운 정보가 든 백업으로 복원할 수 있다. 그때 무엇을 다시 지울지 알려면 대장의 계정 번호가 그보다 오래 있어야 한다. 40일은 35일에 여유 5일을 더한 값이다. 35일보다 짧게 두지 않는다(MUST NOT). 복원해서 다시 지웠으면 그날부터 다시 센다.
- **100일을 넘으면(MUST).** Owner 에게 알린다. 막힌 이유를 매주 다시 확인하고, 이유가 풀리는 날 바로 지운다. 그때까지 접근 차단을 유지한다. 기존 단계별 재시도와 `RevokeRetry` 계약을 그대로 쓰며 새 재시도 장치는 만들지 않는다. 막힌 이유가 남아 있으면 100일이 지났다는 이유만으로 지우지 않는다(MUST NOT).
- **줄일 수 있는 것.** 상한은 2026-12-23 에 130일에서 100일로 줄였다. 복원 뒤 삭제를 다시 적용하므로 백업 35일을 상한에 더할 보안상 이유가 없다. 91일도 접근을 막는 데 꼭 필요한 기간은 아니므로 이론상 더 줄일 수 있다. 다만 줄이면 이중 방어가 사라지고 만료 전 Grant 와 폐기 재처리를 확인하는 W6 조건도 바꿔야 하므로, 지금은 91일을 유지하고 법률 검토와 함께 다시 정한다. 탈퇴 계정의 대장 번호도 N.9 의 조건으로 줄일 수 있다. 해제 요청 기록과 로그인 연결 기록은 `ttl` 을 넣으면 91일을 기다리지 않게 할 수 있으며, N.2 표를 함께 고친다.
- **구현 기준.** 하한이 지나면 상한을 기다리지 않고 지운다(MUST).

**순서.** 앞 단계의 성공을 확인해야 다음으로 넘어간다.

| 단계 | 할 일 | 통과 조건 |
|---|---|---|
| W1 | 삭제 대장(N.5)에 시작을 기록 | 같은 계정의 진행 중 기록이 없을 때만 조건부로 쓴다. 실패하면 시작하지 않는다 |
| W2 | Dev AI 자격 회수, `WITHDRAWN` 전이, 두 마커 상향, `withdrawnAt` 기록 | `version` 과 마커 조건의 단일 `UpdateItem`(§17.2.a). 결과를 모르면 다시 읽는다 |
| W3 | 모든 접근이 거부되는지 확인 | 상태 행을 강한 일관성으로 다시 읽어 `WITHDRAWN` 이고 두 마커가 `withdrawnAt` 이상이다. 이 값만으로 로그인, refresh, 연결, MCP 호출이 모두 거부된다(N-T1). Grant 마다 `revoked` 표시를 요구하지 않는다. 이때 대상 계정과 관련된 `RevokeRetry` 를 한 번 확인해 대장에 건수만 남긴다. 처리는 기존 예약 실행이 한다 |
| W4 | 이메일 소유 잠금, 로그인 ID 잠금, 외부 로그인 연결, 비밀번호 해시, 인증 코드, 연령 확인과 약관 동의 기록(버전별 전부), 프로필 삭제 | N.4 의 조건을 건 하나의 트랜잭션. 여러 트랜잭션으로 나뉘면 프로필을 마지막에 지운다 |
| W5 | 강한 일관성으로 다시 읽어 W4 대상이 0건인지 확인 | 남으면 W4 를 이어서 실행한다. 읽기 실패는 0건이 아니다 |
| W5-1 | `RFAM#` 을 먼저, 이어서 `resolvedAt` 이 있는 표식과 `AUDIT#` 을 삭제 | 상태 행이 `WITHDRAWN` 임을 다시 확인한 뒤에만 한다. 여러 트랜잭션으로 나눌 수 있으며, 다시 읽어 0건임을 확인한다. 미종결 표식이 있으면 멈춘다. W6 전에 새로 생긴 기록이 없는지 한 번 더 확인한다 |
| W6 | 하한이 지난 뒤 아래 표의 "하한 뒤 삭제" 기록과 상태 행을 삭제 | `accountId` 나 남은 Grant·발급 이력으로 이을 수 있는 미완료 `RevokeRetry`, 만료되지 않은 Grant·토큰, 미종결 표식이 없을 때만 한다. W4 와 W5-1 의 대상을 다시 읽어 새로 생긴 기록이 있으면 그 단계를 먼저 다시 한다. 상태 행은 `accountStatus = WITHDRAWN`, 읽은 `version`, `withdrawnAt <= now - 91일` 조건으로 마지막에 지운다 |
| W7 | 행 없음과 모든 경로의 거부를 확인하고 대장에 완료를 기록 | 확인하지 못하면 완료로 적지 않는다 |

- 발효 전에 `SUSPENDED`로 처리한 계정은 발효 뒤 W2로 `WITHDRAWN`에 옮긴다. `withdrawnAt`은 그 전이가 커밋된 시각이며 정지일로 소급하지 않는다.
- W2 뒤에는 되돌리지 않는다. 취소는 W2 전에만 받는다.
- 이메일별 횟수 기록은 정해진 기간 동안 유지한다.
- **W5-1 의 순서.** 탈퇴 뒤에도 옛 refresh 요청이 오면 서버는 거부하면서 로그인 묶음을 폐기하고 감사 행을 새로 쓸 수 있다. 묶음이 없으면 이 감사 행도 생기지 않는다. 그래서 묶음을 먼저 지운다. 거부는 묶음이 아니라 상태 행과 마커가 보장하므로 91일을 기다릴 이유가 없다. W4 와 다른 트랜잭션으로 두는 이유는 건수가 계정마다 달라 항목 수 한도를 넘을 수 있기 때문이다.
- **W5-1 로 포기하는 것.** 탈퇴한 계정의 로그인 묶음과 감사 이력으로 과거 침해를 조사할 수 없다. 삭제 실행의 기록은 대장에 남는다.
- **배포 순서(MUST).** 연령 확인과 약관 동의 기록의 저장을 배포하기 전에, 삭제 도구가 이 종류를 알고 W4 와 N.3 에서 지울 수 있어야 한다. 그렇지 않으면 도구가 모르는 종류를 만나 멈추거나 기록이 남는다.

**기록 종류별 처리(MUST).** `ttl` 로 사라진다고 적은 종류는 실제로 `ttl` 이 있는 것뿐이다. 대상 `accountId` 가 들어 있는데 표에 없는 종류를 찾으면 지우지 않고 멈춘다.

| 구분 | 테이블 | 기록 | 처리 |
|---|---|---|---|
| 가입 정보 | identity | `EMAIL#`/`OWNER`, `LOGIN#`/`OWNER`, `EXT#`/`OWNER`, `ACCT#` 아래의 프로필, 비밀번호 자격, 외부 계정 역참조, 인증 코드, 로그인 실패 횟수, 연령 확인과 약관 동의 기록(Google 가입은 부록 O, 버전별 전부) | W4 에서 삭제. 잠금은 N.4 의 소유자 조건 |
| 가입 정보 다음에 삭제 | identity | `ACCT#`/`RFAM#`(로그인 묶음), `ACCT#`/`AUDIT#` | W5-1 에서 삭제. 묶음을 먼저 지운다. `ttl` 이 없다 |
| 가입 정보 다음에 삭제 | identity | `REVOKE_PENDING#`, `GRANT_PENDING#` | W5-1 에서 `resolvedAt` 이 있을 때만 삭제. `ttl` 이 없다. 미종결이면 멈추고 사람이 확인한다 |
| 하한 뒤 삭제 | oauth-state | `DisconnectOp#`, `LoginInteraction#` 중 `accountId` 가 대상과 같은 것 | W6 에서 `accountId` 일치 조건으로 삭제. `ttl` 이 없다. `accountId` 가 없는 `LoginInteraction#` 은 계정과 이어지지 않으므로 이 절차의 대상이 아니다 |
| 하한 뒤 삭제 | account-status | 상태 행 | W6 의 마지막 |
| 남김 | oauth-state(동의 테이블을 따로 두면 그 테이블) | `Consent#`, `AuthTx#` | 지우지 않는다. `ttl` 로 정리된다. `ClientEpoch#` 은 계정이 아니라 클라이언트의 기록이라 대상이 아니다 |
| 남김 | oauth-state | `GrantHistory#`, `Grant#`, `RevokedChain#`, `DisconnectInteraction#`, 토큰·code·세션·인터랙션 | 지우지 않는다. `ttl` 로 정리된다 |
| 남김 | oauth-state | `RevokeRetry#` | 지우지 않는다. 폐기가 확정되기 전에는 `ttl` 이 없으며, 기존 예약 실행이 끝낸다. `accountId` 나 남은 Grant·발급 이력으로 대상 계정과 이을 수 있는 표식이 남아 있으면 W6 을 시작하지 않는다 |
| 남김 | oauth-state | 더 만들지 않는 옛 기록 `LoginOnce#` | 지우지 않는다. 이 절차의 대상이 아니다 |
| 남김 | identity, identity-handoff | refresh 토큰 `RT#`, 동의 확인 토큰, 핸드오프, `EMAIL#` 아래의 횟수 기록 | 지우지 않는다. `ttl` 로 정리된다 |
| 남김 | identity | 부록 O 의 재동의 대기(O.3), 부록 P 의 재설정 코드(P.4), 부록 M 의 연결 확인 행(M.7.3)과 인증 증거 사용 기록(M.3). 모두 `accountId` 가 들어간다 | 지우지 않는다. 각 부록이 정한 `ttl` 로 정리된다. 탈퇴 뒤에는 상태 조건으로 쓸 수 없다 |
| 대상 아님 | identity | 부록 O 의 신규 가입 대기(계정이 아직 없음), 부록 M·P 의 이메일별 횟수 | `accountId` 로 이어지지 않는다. 신규 가입 대기는 `ttl` 로 정리된다. 횟수 기록에는 세는 기간의 끝 이후로 `ttl` 을 둔다(MUST) |

- `DisconnectOp#` 과 `LoginInteraction#` 은 계정 번호로 바로 찾는 색인이 없다. 도구가 읽기 전용으로 훑어 찾고, 끝까지 읽지 못하면 0건으로 보지 않는다.

### N.3 이메일 인증을 마치지 않은 계정

아래를 **모두** 만족할 때만 가입 정보와 상태 행을 함께 지운다(MUST). 하나라도 어긋나거나 읽지 못하면 지우지 않고 사람이 확인한다.

| 번호 | 조건 |
|---|---|
| U1 | `accountStatus = INACTIVE` 이고 두 마커와 `devAiAccess` 가 없다. 한 번도 활성화되거나 회수된 적이 없다는 뜻이다. 예외는 복원 절차(§3.6)가 올린 두 마커다. 두 마커가 대장에 적힌 그 복원의 값과 각각 같을 때만 없는 것으로 본다 |
| U2 | 이메일 소유 잠금이 이 계정의 것이면 `verifiedAt` 이 없다 |
| U3 | 가입 신청 뒤 7일(잠정)이 지났고, 가입 대기 기한과 인증 코드의 유효 시간도 지났다. 본인이 메일함 소유를 확인하고 요청한 경우는 기한을 기다리지 않는다 |
| U4 | 미종결 `REVOKE_PENDING#`, `GRANT_PENDING#` 이 없다. 종결된 표식이 있으면 같은 트랜잭션에서 함께 지운다 |
| U5 | refresh family 가 0건이다(강한 일관성 조회) |
| U6 | 지금까지 등록된 모든 클라이언트에 대해 `Consent#` 와 `GrantHistory#` 가 모두 없다(ConsistentRead). 클라이언트 목록을 확정할 수 없으면 0건으로 보지 않는다. 대상 `accountId`가 든 `DisconnectOp#`, `LoginInteraction#`도 0건이다. 끝까지 읽지 못하면 0건으로 보지 않는다 |

- 삭제는 하나의 트랜잭션으로 한다(MUST). 상태 행 삭제에 `accountStatus = INACTIVE`, 읽은 `version`, 마커와 자격의 부재 조건(U1 의 복원 예외는 값 일치 조건)을 건다. 가입 정보 삭제에는 N.4 의 조건을 건다. 연령 확인과 약관 동의 기록(버전별 전부)과 감사 행도 같은 트랜잭션에서 지운다. 하나라도 실패하면 아무것도 지우지 않는다. 한 트랜잭션의 항목 수 한도를 넘으면 나누지 않고 멈추며 사람이 확인한다.
- U5·U6 을 읽은 뒤 연결이 생길 수 없는 이유: `INACTIVE` 는 모든 발급 경로에서 거부된다. 연결하려면 먼저 활성화해야 하고, 활성화는 `version` 을 올리므로 삭제 조건이 실패한다.
- `REVOKED` 로 표시된 미인증 계정은 U1 에서 제외된다. 회수된 계정은 별도 검토 대상이다(N.9).
- 이메일 잠금이 이미 새 계정의 것이 된 옛 미인증 계정도 대상에 넣는다. 이메일로 찾으면 새 계정만 나오므로 계정 번호로 확인한다.

**N.3.1 7일 뒤 자동 삭제(MUST).** 이메일 인증을 마치지 않은 가입은 가입 신청 시각부터 7일(잠정)이 지나면 자동으로 지운다.

- 기준은 서버가 그 계정 번호로 가입을 받은 시각이다. 인증 코드를 다시 보내도 늘어나지 않는다. 시각이 없거나 읽지 못하면 지우지 않는다.
- U1–U6, N.4 의 조건, 한 트랜잭션 규칙, 삭제 대장 기록을 운영자 절차와 똑같이 지킨다. 대장에 시작을 쓰지 못하면 지우지 않는다. `account_status` 행에 `ttl` 을 넣는 방식으로 대신하지 않는다(MUST NOT).
- 조건 하나라도 어긋나거나 읽지 못한 계정은 건너뛰고 건수를 남겨 사람이 확인한다.
- 정리 작업은 전용 역할로 실행한다. Identity, OAuth, MCP 의 실행 역할에 삭제 권한을 더하지 않는다. 한 번에 지우는 건수의 상한을 두고, 넘거나 오류가 이어지면 멈추고 알린다. 끄는 스위치를 두며 기본은 꺼짐이다.
- 7일은 삭제를 시작하는 기준이다. 실제 삭제는 작업 주기만큼 늦어질 수 있으므로 "7일이 되는 즉시 지운다"고 안내하지 않는다. 백업에는 그 뒤 최대 35일 남는다.
- 실행 주기, 대상을 찾는 방법, 실행 위치는 구현 담당이 제안하고 독립 검수로 확인한다. 켜기 전에는 지우지 않고 대상 수만 세는 실행으로 확인한다.

### N.4 정상 이용자를 지우지 않기 위한 규칙

모든 삭제는 확정한 accountId 를 기준으로 한다. 이메일이나 로그인 ID 로 다시 찾아 지우지 않는다(MUST NOT). 잠금을 지울 때는 잠금의 `accountId` 가 대상과 같다는 조건을 건다(MUST).

| 겹치는 상황 | 규칙 | 결과 |
|---|---|---|
| 미인증 계정 삭제와 이메일 인증 완료 | 둘 다 상태 행의 `version` 과 `INACTIVE` 를 조건으로 쓴다 | 하나만 성공한다. 인증이 먼저면 삭제는 0건이고 대상에서 뺀다. 삭제가 먼저면 인증은 실패하고 다시 가입한다 |
| 삭제 전 같은 이메일로 재가입해 잠금의 주인이 바뀜 | 잠금 삭제 조건이 실패한다. 잠금을 빼고 옛 계정 행만으로 다시 판정한다 | 새 계정과 잠금은 그대로다 |
| 삭제와 같은 이메일의 재가입이 동시에 일어남 | 가입은 잠금의 부재 또는 인수 조건을, 삭제는 소유자 조건을 쓴다 | 재가입이 거부되거나 새 번호로 성공한다. 섞인 계정은 생기지 않는다 |
| 삭제 뒤 같은 이메일이나 로그인 ID 로 재가입 | 새 번호를 만든다. 옛 요청을 다시 실행해도 옛 번호에만 작용한다 | 새 계정은 영향이 없다 |
| Google 가입이 미인증 계정의 이메일을 인수함 | 위 소유자 조건과 같다(§L.4a) | 새 계정은 영향이 없다 |
| 탈퇴와 정지 해제·자격 부여 | `version` 조건으로 직렬화한다. 부여와 해제는 `WITHDRAWN` 이면 거부한다 | 탈퇴가 먼저면 되살아나지 않는다 |
| 삭제 중 인증 코드 발급이나 로그인 시도가 새 행을 씀 | 계정 행을 쓰는 경로는 상태 행 조건을 함께 확인한다. 확인하지 않는 경로가 남아 있으면 삭제 뒤 재확인에서 찾아 이어서 지운다 | 주인 없는 행이 남지 않는다 |
| 같은 대상을 두 번 실행 | 대장의 조건부 시작 기록 | 하나만 진행한다 |

실행 전에는 대상 종류와 건수만 보여 주는 미리보기를 한다. 미리보기와 실행 사이에 `version` 이 바뀌면 실행하지 않고 처음부터 다시 확인한다.

### N.5 삭제 대장, 중간 실패, 복원

**삭제 대장.** 계정 저장소와 복원 대상 밖에 둔다(MUST). 위치는 정해지지 않았다.

- 남기는 것: 요청 번호, accountId, 대상 종류(탈퇴 또는 미인증), `withdrawnAt`, 단계와 시각, 결과 코드, 실행자, 승인 근거, 도구 버전.
- 남기지 않는 것(MUST NOT): 이메일과 그 해시, 로그인 ID, 토큰, 요청 원문.
- accountId 는 마지막 삭제 뒤 백업 보존 기간과 여유(잠정 40일)가 지날 때까지 둔다. 탈퇴 계정은 상태 행을 지우고 이 기간도 지난 때에 지운다. 상태 행 삭제 뒤의 복원에서는 복원된 행의 `WITHDRAWN` 과 `withdrawnAt` 으로도 대상을 찾을 수 있다.
- accountId 를 뺀 처리 기록의 보관 기간은 개인정보 보존 정책이 정한다.

**중간 실패.** 단계별 결과를 대장에 남기고 같은 요청 번호로 이어서 실행한다. 모든 단계는 멱등이다. 대상 행이 이미 없으면 성공으로 본다. 결과를 모르면 다시 읽기 전에는 성공으로 적지 않는다. 실패해도 차단을 풀지 않는다. 같은 단계가 세 번 실패하면 멈추고 Owner 에게 알린다.

**복원.** M-13 절차에 아래를 더한다(MUST).

1. 대장을 읽을 수 있는지 먼저 확인한다. 읽을 수 없으면 서비스를 열지 않는다.
2. 가입, 로그인, refresh, 핸드오프, OAuth, MCP, Snapshot 트래픽을 닫는다.
3. `identity`, `account-status`, `oauth-state` 를 같은 시점으로 복원한다. 일부만 복원하면 관계가 어긋날 수 있으므로 서비스를 열기 전에 별도 검토한다.
4. 기존 행의 `revokedAfter` 와 `mcpRevokedAfter` 를 올리고(§3.6, M-13) 두 값을 대장에 남긴다. 이어서 복원 시점 뒤의 차단·회수·탈퇴를 다시 적용한다. `withdrawnAt` 은 대장의 처음 값을 쓴다.
5. 대장의 완료 계정과 진행 중 계정을 다시 지운다. N.2–N.4 의 조건을 그대로 쓴다. 완료 기록이 있는 미인증 계정이 복원 뒤 조건에 맞지 않으면 지우지 않고 사람이 확인한다.
6. 대상이 0건인지 강한 일관성으로 확인한다. 끝나기 전에는 트래픽을 열지 않는다.
7. 연결 해제는 §10.2.a 의 "전제가 깨진 경우"에 따라 끈 채로 두고, 백링크 점검 PASS 뒤에만 켠다.

### N.6 "사라진 기록은 계속 거부" 조건과 연결 해제 증명

DEC-183 의 Owner 조건은 동의 기록이 사라진 계정의 해제를 완료로 답하지 않고, 그 해제 표시 뒤의 재동의도 거부하는 것이다. 이 부록은 그 조건을 바꾸지 않는다. 이를 위해 아래를 지킨다(MUST).

| 확인한 점 | 규칙 |
|---|---|
| 해제 증명의 원천이 지워지는가 | 삭제 도구는 `Consent#`, `GrantHistory#`, `Grant#`, `RevokeRetry#`, `RevokedChain#`, 토큰 기록을 지우거나 고치지 않는다. 삭제 전용 역할의 oauth-state 권한은 읽기와 N.2 의 두 접두사 삭제뿐이다. `DisconnectOp#` 은 해제 요청을 특정하는 기록이며 백링크 점검과 재동의 판정은 읽지 않는다. 하한 뒤, 대상 계정과 이을 수 있는 `RevokeRetry#` 가 없을 때만 지운다 |
| 백링크 점검의 전제가 깨지는가 | 위 기록은 정상 `ttl` 로만 사라지므로 수동 삭제에 해당하지 않는다. 점검 조건도 바꾸지 않는다 |
| 폐기가 끝나지 않은 채 상태 행이 사라지는가 | 하한이 지났어도 대상 계정과 이을 수 있는 미완료 `RevokeRetry` 나 만료되지 않은 Grant·토큰이 확인되면 상태 행을 지우지 않는다 |
| 상태 행이 없는 계정의 해제 요청 | 계정이 `ACTIVE` 가 아니므로 거부한다. 완료로 답하거나 부재 확인 기록을 만들지 않는다 |
| 재가입 뒤 옛 기록과 섞이는가 | 동의와 이력의 키에 accountId 가 들어간다. 새 번호이므로 옛 기록을 이어받지 않는다 |
| 미인증 계정에서 기록 부재를 증거로 쓰는가 | `Consent#` 부재만으로 판단하지 않는다. U1, U5, U6 과 `INACTIVE` 조건을 모두 요구한다 |

작성자 판단은 "위 규칙을 지키면 약해지지 않는다"이다. 독립 보안 검수 전에는 확정하지 않는다. 대가로 탈퇴 뒤에도 동의와 Grant 기록이 최대 90일 8시간 10초와 TTL 지연만큼 남는다.

### N.7 발효로 바꾼 문장 (이력)

2026-12-23 발효 승인에 따라 본문에 적용했다. "이전" 문장은 이력이며 규범이 아니다. 규범은 본문이다.

| 위치 | 이전 | 적용한 내용 |
|---|---|---|
| §3.3 상태 값 | "탈퇴(복구 불가, `sub` 재사용 금지)" | 유지한다. 재사용 금지는 N.1 의 번호 생성 규칙으로 보장한다 |
| §3.3 탈퇴 전이 | "탈퇴는 P4 폐기 경로가 완성되기 전까지 MUST `SUSPENDED` 전이로 수행한다(`WITHDRAWN` 전이 경로는 그때까지 열지 않는다)." | 유지하고 더한다. "Dev AI 계정은 검수된 N.2 절차에서만 `WITHDRAWN` 전이를 쓸 수 있다. 그 밖의 경로는 계속 열지 않는다." |
| §3.3 종단 상태 | "행과 `sub` 는 MUST NOT 삭제·재사용한다." | "`sub` 는 MUST NOT 재사용한다. 행은 부록 N 의 조건과 절차로만 삭제할 수 있다. 그 밖의 삭제는 MUST NOT 이다." |
| §3.5 차단과 로그인 묶음 | "차단 시 제품 refresh 세션 삭제(MUST)는 "해당 계정의 refresh family 전부에 `revokedAt` 기록"으로 바꾼다." | 정지에는 유지한다. 부록 N 의 탈퇴에서는 상태 조건과 마커로 모든 refresh 를 거부하고, 로그인 묶음은 W5-1 에서 지운다 |
| §3.6 재조정, 원천만 있는 경우 | "행 없음 = 거부이므로 MUST 상태에 맞는 행을 만든다." | 유지하고 더한다. "Aurora 에 원천이 없는 Dev AI 계정은, 상태 행이 없으면 가입 외의 경로가 행을 만들지 않는다(MUST NOT). Aurora 에 원천이 있는 계정은 부록 N 으로 지우지 않는다." |
| §3.6 재조정, `INACTIVE` | "MUST NOT 삭제한다(DeleteItem 권한 없음)." | 유지한다. 재조정은 계속 삭제하지 않는다. 삭제는 부록 N 의 운영자 절차만 한다 |
| §3.6 복원(DynamoDB 기준) | "복원 시점 이후에 일어난 차단·회수·탈퇴를 **테이블 밖 기록**에서 재적용한다" | "복원 시점 이후에 일어난 차단·회수·탈퇴와 삭제를 **테이블 밖 기록**에서 재적용한다. 삭제는 N.5 의 순서를 따르고, 끝나기 전에는 트래픽을 열지 않는다." |
| §3.9 탈퇴 전이 | "그때까지 `WITHDRAWN` 은 값만 정의돼 있고 전이 경로는 열지 않는다." | "예외로 Dev AI 계정의 검수된 N.2 절차에서만 전이를 연다." |
| §3.9 탈퇴 수행 | "탈퇴는 §3.3 대로 P4 전까지 `SUSPENDED` 전이로 수행한다(MUST)." | "부록 N 을 적용하는 Dev AI 계정을 뺀 탈퇴는 §3.3 대로 P4 전까지 `SUSPENDED` 전이로 수행한다(MUST)." |
| §8.1 마커 | "`revokedAfter` 는 삭제하지 않는다(계정 행, §8.3)." | "`revokedAfter` 만 따로 삭제하지 않는다. 계정 행 전체는 부록 N 으로만 삭제한다." |
| §8.3 하한 | "삭제가 없으므로 하한은 충족된다." | "부록 N 의 하한 91일이 7일 + O-2 보다 길므로 충족된다." |
| §8.3 영구 보존 | "특히 `WITHDRAWN` 행은 `sub` 재사용 금지를 위해 영구 보존한다." | "`WITHDRAWN` 행은 하한(잠정 91일)이 지나기 전에는 삭제하지 않고, 상한(잠정 100일) 안에 부록 N 으로 삭제한다. `sub` 재사용 금지는 번호 생성 규칙으로 보장한다." |
| §8.3 TTL | "TTL 속성을 설정해서는 안 된다(MUST NOT)." | 유지한다 |
| §8.4 마커 조회 | "마커 행이 없는 것(폐기된 적 없음)과 조회 실패는 구분한다." | "계정 행이 있고 마커 속성만 없는 것(폐기된 적 없음), 계정 행이 없는 것(거부), 조회 실패(503)를 구분한다." |
| §14 위험 표 | "`mcpRevokedAfter` 는 TTL 없는 `account_status` 행에 있어 삭제되지 않는다(§3.5, §17.2.a)." | "`mcpRevokedAfter` 는 TTL 없는 `account_status` 행에 있다. 행은 이전 Grant 의 최대 수명이 지난 뒤 부록 N 으로만 삭제하며, 그 뒤에는 행 없음으로 거부한다." |
| §17.2 삭제 보호 | "실수 삭제 시 `WITHDRAWN` 행 소실, 폐기 마커 소실(= 폐기된 토큰 부활)이 된다" | 유지한다. 테이블 삭제 보호이며 부록 N 의 항목 삭제와 다르다 |
| §17.2 PITR | "복원 시 폐기 표시가 과거로 돌아가는 위험이 있어 복원 절차가 필수다(M-13)" | "복원 시 폐기 표시가 과거로 돌아가고 지운 계정이 다시 나타나는 위험이 있어 복원 절차가 필수다(M-13, N.5)" |
| §17.2.a 속성 | "`updatedAt`(N)" | `withdrawnAt`(N, 초)을 더한다. `WITHDRAWN` 전이 때 한 번만 쓴다 |
| §17.2.a 보존 | "무기한. `WITHDRAWN` 행과 `sub` 는 삭제·재사용하지 않는다(§3.3). 행 삭제 경로는 없다" | "`ACTIVE`·`SUSPENDED` 행은 삭제하지 않는다. `WITHDRAWN` 행과 조건을 만족한 미인증 `INACTIVE` 행은 부록 N 으로만 삭제한다. `sub` 는 재사용하지 않는다. 그 밖의 삭제 경로는 없다" |
| §17.2.a 행 없음 경로 | "행이 없으면 `attribute_not_exists(accountId)` 조건부 `PutItem` 으로 차단 값·`version`·두 마커를 함께 만든다." | Aurora 에 원천이 있는 계정은 유지한다. Dev AI 계정에는 "상태 행이 없으면 가입 외의 경로는 행을 만들지 않는다. 차단과 회수도 행을 만들지 않으며, 행 없음은 거부다."를 적용한다 |
| §17.2.a 배치 근거 | "§8.3 의 보존 하한은 삭제가 없으므로 충족된다." | "§8.3 의 보존 하한은 부록 N 의 하한 91일로 충족된다." |
| §17.2.a 개정 블록 | "키·속성·TTL 없음·삭제 경로 없음·단일 행 원자성·행 없음 경로는 그대로다." | "키·TTL 없음·단일 행 원자성은 그대로다. 삭제 경로와 `withdrawnAt` 은 부록 N 을 따른다." |
| §17.5 복원 위험 | "복원 뒤에는 Aurora 계정 상태 기준 재조정(§3.6)과 `RevokeRetry` 재처리를 반드시 돌린다." | 유지하고 "N.5 의 삭제 재적용을 마치기 전에는 트래픽을 열지 않는다."를 더한다 |
| §17.8 M-3 기록 | "버리는 것은 '삭제 없는 단순함'의 반대급부(행이 무기한 남음)다." | "부록 N 발효 뒤에는 행이 무기한 남지 않는다."를 더한다 |
| §17.9 M-13 | "§3.6 PITR 절차 (1)~(3)." | "§3.6 PITR 절차와 N.5 의 삭제 재적용." |
| 전환 설계 제약 | "WITHDRAWN 종단; id 재사용 금지" | 유지한다. 근거는 N.1 의 번호 생성 규칙이다 |
| 전환 설계 보존 정책 | "account는 WITHDRAWN 후에도 id 재사용 방지용 묘비(tombstone) 영구 보존" | "account 의 WITHDRAWN 묘비는 인증 계약 부록 N 의 하한과 상한에 따라 삭제한다" |

"전환 설계"는 `docs/architecture/backend-service-foundation/identity-dynamodb-transition-design.md` 다.

### N.8 시험 목록 (전부 NOT_RUN)

실제 이용자가 아닌 시험 계정으로만 한다. 구현할 때 N-T2 와 N-T28 의 각 단계는 읽기 판정뿐 아니라 쓰기 조건에도 상태 행이 존재한다는 조건을 넣는다(MUST).

| 번호 | 조건 | 기대 |
|---|---|---|
| N-T1 | 탈퇴한 계정 | 로그인, refresh, 동의, code 교환, OAuth refresh, MCP, 해제, Snapshot 이 모두 거부 |
| N-T2a | 상태 행을 지운 뒤, 만료 전으로 조작한 옛 웹 refresh 와 access | 로그인, 갱신, 동의 토큰 발급, 동의 확정이 각각 거부 |
| N-T2b | 상태 행을 지운 뒤, 만료 전 핸드오프와 연결 요청 | 핸드오프 소비, 동의 기록, code 발급이 각각 거부. 새 기록 없음 |
| N-T2c | 상태 행을 지운 뒤, 만료 전 code, OAuth refresh, access | code 교환, 갱신, MCP 호출이 각각 거부. 새 Grant·토큰 없음 |
| N-T2d | 상태 행을 지운 뒤, 만료 전 Snapshot 토큰 | 읽기 거부 |
| N-T2e | N-T2a–N-T2d 의 각 단계에서 상태 행 조회 실패 | 503. 행 없음과 구분 |
| N-T3 | `withdrawnAt` 뒤 91일 직전과 직후 | 직전은 삭제 거부, 직후는 허용 |
| N-T4 | `withdrawnAt` 없음, 형식 오류, 미래 시각(각각) | 삭제 거부 |
| N-T5 | `ACTIVE`, `SUSPENDED`, 알 수 없는 상태(각각) | 상태 행 삭제 거부 |
| N-T6 | 토큰 최대 수명 설정이 하한보다 김 | 도구가 시작을 거부 |
| N-T7 | 미완료 폐기 표식 또는 만료되지 않은 Grant 가 있음 | 상태 행 삭제 거부 |
| N-T8 | U1–U6 을 하나씩 어김, 하나씩 읽기 실패(각각) | 미인증 계정 삭제 거부. 0건으로 해석하지 않음 |
| N-T9 | U1–U6 을 모두 만족 | 가입 정보와 상태 행이 한 트랜잭션에서 삭제됨 |
| N-T10 | 미인증 계정 삭제와 인증 완료를 동시에 실행 | 하나만 성공. 인증된 계정은 지워지지 않음 |
| N-T11 | 미리보기 뒤 인증을 마침 | 실행 거부 |
| N-T12 | 잠금의 주인이 새 계정으로 바뀜 | 새 계정과 잠금은 그대로, 옛 계정만 정리 |
| N-T13 | 삭제와 같은 이메일·로그인 ID 의 재가입을 동시에 실행 | 재가입 거부 또는 새 번호로 성공. 섞인 상태 없음 |
| N-T14 | 삭제 뒤 같은 이메일로 재가입, 이어서 옛 요청을 다시 실행 | 새 번호 발급. 새 계정은 그대로 |
| N-T15 | Google 가입의 이메일 인수와 삭제를 동시에 실행 | 새 계정은 그대로 |
| N-T16 | 탈퇴와 정지 해제·자격 부여를 동시에 실행 | `WITHDRAWN` 이 유지됨 |
| N-T17 | W1–W7(W5-1 포함)의 각 단계에서 중단하고 같은 요청으로 재실행 | 이어서 완료. 차단은 계속 유지 |
| N-T18 | 응답을 잃어 결과를 모름 | 다시 읽기 전에는 성공으로 기록하지 않음 |
| N-T19 | 같은 대상을 동시에 두 번 실행 | 하나만 진행 |
| N-T20 | 대장 쓰기 또는 읽기 실패 | 삭제를 시작하지 않음 |
| N-T21 | 대장, 로그, 도구 출력 | 이메일, 그 해시, 로그인 ID, 토큰 없음 |
| N-T22 | 탈퇴 전, 정보 삭제 전, 상태 행 삭제 전 시점으로 복원(각각) | 삭제 재적용 뒤 0건. 그 전에는 트래픽이 닫혀 있음 |
| N-T23 | 미인증 계정 삭제 전 시점으로 복원 | 조건을 다시 확인한 뒤 삭제. 조건이 다르면 사람이 확인 |
| N-T23a | 복원으로 마커가 올라간 미인증 계정, 두 마커 중 하나라도 대장의 값과 다른 미인증 계정(각각) | 앞은 삭제 허용, 뒤는 거부 |
| N-T24 | 복원 뒤 대장을 읽을 수 없음 | 서비스를 열지 않음 |
| N-T25 | 복원으로 마커가 올라간 탈퇴 계정 | 기간은 처음 `withdrawnAt` 으로 계산 |
| N-T26 | 삭제 도구의 권한으로 동의, 발급 이력, Grant, `RevokeRetry#`, `RevokedChain#`, 토큰의 쓰기와 삭제 시도 | 권한 거부. `DisconnectOp#`, `LoginInteraction#` 의 삭제만 허용 |
| N-T27 | 삭제 전후의 백링크 점검 | 결과가 같음 |
| N-T28a | 상태 행이 없는 계정으로 연결 해제 요청 | 거부. 해제용 핸드오프 없음 |
| N-T28b | 해제용 핸드오프를 만든 뒤 상태 행이 없어짐 | 해제 소비 거부. `DisconnectOp#`, 완료 표시, 부재 확인 기록 없음 |
| N-T28c | 해제 재시도 표식이 남은 채 상태 행이 없는 상태를 만듦 | 예약 실행은 폐기만 끝내고 완료 표시를 만들지 않음 |
| N-T29 | 동의 기록만 사라진 계정의 해제와 재동의(회귀) | DEC-183 대로 계속 거부 |
| N-T30 | 상태 행의 쓰기 전체 | `ttl` 속성 없음 |
| N-T31 | Identity, OAuth, MCP 실행 역할로 상태 행 삭제 시도 | 권한 거부 |
| N-T32 | 가입 요청에 번호를 넣음, 이미 있는 번호가 생성됨, 스냅숏에서 여러 실행 환경이 동시에 시작됨(각각) | 요청 값은 거부, 기존 행을 덮어쓰지 않음, 번호가 겹치지 않음 |
| N-T33 | 상태 행이 없는 Dev AI 계정에 재조정, 차단, 회수, 자격 부여를 실행 | 행이 생기지 않음 |
| N-T34 | 승인하지 않은 대상, 다른 요청의 승인 재사용(각각) | 실행 거부 |
| N-T35 | 정상 이용자의 로그인, refresh, 연결, 해제(회귀) | 기존과 같음 |
| N-T36 | 로그인 묶음, 종결된 표식, 감사 행, `DisconnectOp#`, `LoginInteraction#` 이 있는 탈퇴 계정 | 앞의 셋은 91일 전이라도 W5-1 에서 삭제. 뒤의 둘은 하한 뒤에만 삭제. 다른 계정의 같은 종류 기록은 그대로 |
| N-T37 | 미종결 표식이 남음, 이을 수 있는 `RevokeRetry#` 가 남음, 기록을 끝까지 훑지 못함, 대상 `accountId` 가 들어 있는데 표에 없는 종류를 발견(각각) | 미종결 표식이면 W5-1 과 W6 을 하지 않고 멈춤. `RevokeRetry#` 면 W6 을 시작하지 않음. 나머지는 멈추고 사람이 확인 |
| N-T38 | 미인증 계정의 기록이 한 트랜잭션의 항목 수 한도와 같음, 하나 넘음(각각) | 같으면 한 번에 삭제. 넘으면 나누지 않고 멈추며 아무것도 지워지지 않음 |
| N-T39 | 감사 행이 있는 미인증 계정, 삭제 중 감사 행이 새로 생김(각각) | 앞은 가입 정보와 함께 삭제. 뒤는 재확인에서 찾아내며 0건이 되기 전에는 완료로 적지 않음 |
| N-T40 | W5-1 도중 또는 뒤에 옛 refresh 로 갱신을 시도, W5-1 중간에 중단하고 재실행(각각) | 갱신은 거부. 새 감사 행이 생겼으면 재확인에서 찾아 삭제. 묶음이 0건이 된 뒤에는 새 감사 행이 생기지 않음. 재실행하면 이어서 0건 |
| N-T41 | 상태가 `WITHDRAWN` 이 아니거나 상태 행을 읽지 못한 채 W5-1 실행(각각) | 아무것도 지우지 않음 |
| N-T42 | 여러 버전의 연령 확인과 약관 동의 기록이 있는 탈퇴 계정과 미인증 계정(각각) | 앞은 W4, 뒤는 N.3 의 한 트랜잭션에서 모든 버전을 삭제. 다른 계정의 기록은 그대로 |
| N-T43 | 대상 `accountId` 가 든 `DisconnectOp#` 또는 `LoginInteraction#` 이 있는 미인증 계정(각각) | 삭제 거부 |
| N-T44 | 발효 전에 `SUSPENDED` 로 처리한 계정에 W2 실행 | `WITHDRAWN` 으로 바뀌고 `withdrawnAt` 은 전이 시각. 정지일 기준 91일이 지났어도 상태 행 삭제 거부 |
| N-T45 | 부록 M·O·P 의 재동의 대기, 재설정 코드, 연결 확인 행, 인증 증거 사용 기록이 남은 탈퇴 계정(각각) | 표에 있는 종류로 인식해 멈추지 않음. 도구가 지우지 않으며 `ttl` 이 있음 |
| N-T46 | 가입 신청 뒤 7일 직전, 직후, 신청 시각 없음, 7일이 지났지만 코드를 막 다시 보냄(각각) | 직전은 유지, 직후는 삭제, 시각이 없으면 유지, 코드가 유효한 동안은 유지 |
| N-T47 | 정리 작업과 이메일 인증 완료를 동시에 실행 | 하나만 성공. 인증된 계정은 지워지지 않음 |
| N-T48 | 정리 작업의 건수 상한 초과, 대장 쓰기 실패, 연속 오류, 스위치 꺼짐(각각) | 멈추거나 시작하지 않고 알림. 조건이 맞지 않는 계정은 그대로 |
| N-T49 | 하한이 지난 탈퇴 계정 | 상한을 기다리지 않고 삭제 대상이 됨 |
| N-T50 | 100일이 지났지만 미완료 폐기가 남은 탈퇴 계정. 이어서 그 폐기가 끝남 | 앞은 지우지 않고 Owner 에게 알리며 차단 유지. 뒤는 그날 삭제 |

### N.9 정해지지 않은 것

- 하한 91일과 상한 100일의 최종값과 법률 검토
- 미인증 계정을 지우는 7일의 최종값, 정리 작업의 주기와 실행 위치(N.3.1)
- 삭제 대장의 저장 위치와 처리 기록의 보관 기간
- 자격이 회수된 미인증 계정의 삭제 방법과, 정지되거나 회수된 계정의 삭제 요청 처리
- 접수부터 W4까지의 처리 기한. 법의 '지체 없이'를 전제로 하며 구체적인 날수는 개인정보 보존 정책과 법률 검토로 정한다.
- 삭제 대장의 계정 번호 기간의 최종값. 지금은 마지막 삭제 뒤 잠정 40일이다. 탈퇴 계정은 줄일 여지가 있다. 세 테이블을 같은 시점으로 복원하고 N-T22 를 통과하는 것이 조건이다
- 탈퇴 뒤 감사 행을 남기지 않는 것(W5-1)의 법률 검토

실제 삭제와 정리 작업을 켜기 전에 N-T2 시험을 통과해야 한다(MUST).

### N.10 개인 문서 허브의 삭제 연결 (RPL-633, 제안 · 발효 전 · 기본 꺼짐)

> **상태.** [문서 허브 계약](./document-hub-contract.md) §10.2 의 여섯 단계를 N.2 에 끼우는 개정안이다. 부록 N 의 발효에 포함되지 않는다. `main` 에 병합돼도 별도 Owner 승인 전까지 효력이 없고, N.1~N.9 의 순서와 기간은 바뀌지 않는다. 이 절이 발효하고 삭제 도구가 준비되기 전에는 허브를 열지 않는다(MUST NOT).

**끼우는 자리.** 2026-12-26 Owner 가 문서 삭제 방향을 승인했다: 탈퇴 뒤 활성 저장소의 문서를 7일 안에 지운다(기준은 `withdrawnAt`, 현재 기한 120시간, DEC-231). `CLOSED` 를 지우는 때는 DH-8 의 제안(W6)을 따른다. 세부는 문서 허브 계약 §10.2 가 정한다. 아래는 그 계약에 맞춘 제안이다.

| 허브 단계 | 자리 | 할 일 | 통과 조건 |
|---|---|---|---|
| 1 | W3 다음, W4 전 | 사용량 항목의 `status` 를 `CLOSED` 로 바꾼다. 항목이 없으면 `CLOSED` 로 만든다 | 강한 일관성으로 다시 읽어 `CLOSED` 다. 진행 중이던 저장은 거래 조건에서 실패한다 |
| 2 | 1 다음, `withdrawnAt` + 120시간 안 | 계정 파티션에서 사용량 항목을 뺀 모든 항목(지움 표시 `DEL#` 포함)과 `RL#<accountId>#READ`, `RL#<accountId>#WEB_WRITE`, `RL#<accountId>#AI_CREATE` 세 파티션을 지운다 | 끝까지 읽는다. 모르는 `type` 을 만나면 지우지 않고 멈춘다. 기한 안에 못 끝내면 `DOC_DELETE_OVERDUE` 로 대장(자동 실행은 지표·경보)에 남기고 Owner 에게 알린다. 접근 차단은 그대로 둔다 |
| 3 | 2 다음, W5-1 전 | 강한 일관성으로 네 파티션을 다시 읽는다 | `CLOSED` 항목 말고는 0건이다. 읽기 실패는 0건이 아니다. 기한 안의 0건 확인 뒤에만 완료로 적는다 |
| 4 | 단계마다 | 대장을 쓰는 도구는 결과를 삭제 대장(N.5)에 남긴다. 매일 자동 실행은 문서 허브 계약 §10.2 '기록 방식'을 따른다 | 대장을 쓰는 도구는 대장에 쓰지 못하면 다음 단계로 가지 않는다 |
| 5-가 | 웹과 AI 연결의 Access 가 모두 만료된 뒤, W6 의 상태 행 삭제 전 | `RL#` 세 파티션을 한 번 더 지우고 확인한다 | 세 파티션이 0건이다. 결과를 대장에 더한다 |
| 5-나 | 5-가 다음, W6 의 상태 행 삭제와 함께 | `CLOSED` 항목과 계정 상태 행을 한 거래로 지운다. **시점은 W6(하한 91일 뒤, 상한 100일 안)** | W6 의 상태 행 조건과 `status = CLOSED` 조건을 함께 건다. 하나라도 맞지 않으면 둘 다 남는다. 법률 검토 전 잠정값을 따른다 |

- 4번은 한 자리가 아니라 모든 단계에 걸친다. 나머지 순서는 문서 허브 계약과 같다.
- W4·W5(가입 정보)와 허브 2·3번은 서로 기다리지 않는다. 한쪽이 멈춰도 다른 쪽은 끝낸다. W6 의 상태 행 삭제는 둘 다 끝난 뒤에만 한다(MUST).
- `CLOSED` 항목이 없으면 새 계정처럼 열린 상태로 보인다. 그래서 다른 허브 자료보다 먼저 지우지 않는다(MUST NOT).
- DH-8 의 방향은 2026-12-26 Owner 가 승인했다(당시 승인 문구는 탈퇴 뒤 활성 저장소 문서를 7일 안에 지운다였고, 현재 기한은 120시간이다(DEC-231). 기준은 `withdrawnAt`). `CLOSED` 지우기 시점(5-나, W6)은 제안이며 Owner 확인 전에는 이 단계를 실행하지 않는다(MUST NOT). 표가 생기면 모든 탈퇴 처리에 허브 단계가 들어가고, 5-나 를 실행하지 못하면 상태 행도 지울 수 없다. 그래서 이 개정이 발효하기 전에는 허브를 열지 않는다(MUST NOT).
- **배포 순서(MUST).** 삭제 도구가 `DEL` 종류를 알고 지울 수 있게 된 뒤에야 허브가 지움 표시를 쓴다. 반대면 도구가 모르는 종류를 만나 멈춘다.
- 복원은 문서 허브 계약 §10.3의 갈래 A(허브 표만 복원)와 갈래 B(Identity 표까지 복원)를 따른다. 갈래 B에서는 복원 시점 뒤의 차단·회수·탈퇴를 N.5 4번대로 다시 적용해야 재삭제가 거부되지 않는다.
- 기한과 자료 종류의 정본은 문서 허브 계약 §10.0·§10.2다. 이 절의 단계 순서와 실패 처리가 정본이다.
- 이 개정은 새 보존 기간을 정하지 않는다. N.2 의 기간과 N.5 의 대장 규칙을 그대로 쓴다. N.5 의 "마지막 삭제"에는 허브의 삭제도 넣는다.
- 모든 단계는 멱등이다. 중간 실패와 재시도는 N.5 를 따른다. 단, 허브 정리와 문서 삭제(1·2·3번)에는 '세 번 실패하면 멈춤'을 적용하지 않는다. 문서 허브 계약 §10.2의 3번 규칙(DEC-231)을 따른다.
- 문서 허브 표의 계정 단위 삭제는 삭제 전용 역할만 한다. 허브와 MCP 의 실행 역할로는 하지 않는다. 삭제 역할에는 표가 있는지 확인하는 `dynamodb:DescribeTable` 도 필요하다. 표가 없는 환경에서도 필요하며, 확인하지 못하면 "표 없음"으로 보지 않고 멈춘다(MUST). 삭제 역할의 권한 변경은 별도 승인이다.
- 계정 하나의 네 파티션만 지운다. 표 전체를 훑지 않으며 다른 계정과 다른 제품의 자료에 닿지 않는다(MUST NOT).
- 미인증 계정(N.3)은 이 개정에 넣지 않았다. 그 계정에 허브 자료가 생길 수 없는지는 구현 때 확인한다(NOT_RUN).

**대장에 더하는 것.**

- 남기는 것: 허브 단계와 시각, 결과 코드, 종류별 삭제 건수, 다시 읽은 결과(네 파티션의 남은 건수), 5-가 의 결과, `CLOSED` 를 지운 시각.
- 남기지 않는 것(MUST NOT): 제목, 본문, 카테고리 이름, 문서 번호와 카테고리 번호, 검색어.

**복원.** N.5 의 복원 절차에 더한다.

- 문서 허브 표를 복원하면 허브의 웹과 AI 트래픽을 닫고, 대장과 상태 표(`WITHDRAWN`)로 계정 삭제를 다시 적용한다. 허브 표만 복원했을 때도 같다(MUST).
- 다시 적용한 뒤 사용량과 문서 수를 실제 항목으로 다시 세어 맞춘다. 끝나기 전에는 허브를 열지 않는다(MUST).
- 이용자가 하나씩 지운 문서는 지움 표시(`DEL#`, 지운 시각 뒤 40일, DH-13 추천)로 남기고, 복원 때 옛 표에서 읽어 다시 지운다(DH-9 제안, 문서 허브 계약 §10.3). Owner 승인 전에는 복원한 허브를 열지 않는다(MUST NOT).

**확인할 시험 (모두 NOT_RUN).**

| ID | 상황 | 기대 |
|---|---|---|
| N-H1 | 저장이 진행 중일 때 1번 실행 | 저장이 먼저면 2번에서 지워지고, `CLOSED` 가 먼저면 저장이 실패함 |
| N-H2 | 허브를 쓴 적 없는 계정 | `CLOSED` 를 만들고 이어지는 저장을 거부함 |
| N-H3 | 2번 도중 실패한 뒤 같은 요청 번호로 다시 실행 | 이어서 끝나고 건수를 부풀리지 않음 |
| N-H4 | 모르는 `type`, 읽기 실패, 대장 쓰기 실패(각각) | 멈추고 완료로 적지 않음 |
| N-H5 | 2번 뒤 늦은 요청이 횟수 기록을 다시 만듦 | 5-가 에서 지워짐 |
| N-H6 | 다른 계정의 문서와 사용량 | 그대로 |
| N-H7 | 대장 내용 검사 | 제목, 본문, 카테고리 이름, 문서 번호와 카테고리 번호가 없음 |
| N-H8 | 허브 표만 이전 시점으로 복원 | 삭제를 다시 적용하기 전에는 열리지 않음 |
| N-H9 | 5-나 에서 상태 행 조건 또는 `CLOSED` 조건이 맞지 않음(각각) | 둘 다 남음 |
| N-H10 | 표가 있는지 확인할 권한이 없음 | 멈춤. 허브 자료가 없는 것으로 보지 않음 |
| N-H11 | 문서 삭제 기한(`withdrawnAt` + 120시간)을 넘김 | 대장 또는 지표·경보에 `DOC_DELETE_OVERDUE`, 완료로 적지 않음, Owner 알림 |
| N-H12 | 옛 표가 없어 지움 표시를 읽지 못함 | 허브를 열지 않음. 탈퇴 계정의 자료는 그대로 지움 |

## 부록 O. Google 신규 가입의 연령 확인과 약관 동의 (RPL-557, 발효 승인 Accepted, 2026-12-23 Owner · 구현 전)

> **상태.** Owner 가 이메일 가입(O.8)과 해제 전용 권한(§10.2.b 의 예외)을 포함해 발효를 승인했다(2026-12-23, Main 세션 전달). 이 저장소의 규칙(DEC-179)에 따라 효력은 이 내용이 `main` 에 병합된 때 생긴다. 서버 핵심 구현은 같은 날 명시적으로 위임됐다. **구현 전이며 지금 서비스의 실제 동작이 아니다.** 배포, 기능 활성화, AWS·권한 적용은 승인되지 않았고 각각 별도 승인이다. 본문의 방식, 이름, 값은 작성자가 제안했고 `main` 병합 때 계약이 된다. "잠정"이나 "미정"으로 적은 값은 확정이 아니다. 결정 기록은 DEC-190 이다.
>
> **단계 구분.** 계약 발효와 구현 위임은 승인됐다. 독립 검수, DEV 배포, 기능 활성화는 각각 따로 거친다.


**해결할 문제.** Google 로 처음 가입하는 사람도 이메일 가입과 똑같이, 계정이 만들어지기 전에 만 14세 이상임을 확인하고 약관에 동의해야 한다. 화면이 아니라 서버가 이 조건을 지켜야 한다. 이미 동의한 이용자에게 매번 다시 묻지는 않는다.

**누구에게 언제 묻나.** 아래 절의 규칙을 이용자 기준으로 옮긴 것이다.

| 이용자 | 연령 확인 | 약관 동의 | 묻는 때 | 근거 |
|---|---|---|---|---|
| Google 로 처음 가입 | 받는다 | 받는다 | Google 인증 뒤, 계정을 만들기 전 | O.2, O.4 |
| 이메일로 처음 가입 | 같은 기준으로 받는다 | 같은 기준으로 받는다 | 가입 요청 때, 계정을 만들기 전 | O.8 |
| 동의가 유효한 기존 Google 이용자 | 묻지 않는다 | 묻지 않는다 | 해당 없음 | O.5 |
| 재동의가 필요한 약관 변경이 있는 기존 Google 이용자 | 확인 기록이 없을 때만 받는다 | 새 버전에 받는다 | 시행일 뒤 다음 Google 로그인 때 | O.4, O.5 |
| 동의 기록이 없는 기존 Google 이용자 | 받는다 | 받는다 | 다음 Google 로그인 때 | O.5 |
| 위에 해당하는 기존 이메일 이용자 | O.5 와 같다 | O.5 와 같다 | 비밀번호 확인에 성공한 뒤 | O.8 |

- Claude 연결 동의는 위와 별개다. 연결할 때마다 따로 받는다(O.1 의 5).
- **Google 신규 가입은 로그인 아이디와 비밀번호를 만들지 않는다.** §L.4a 의 가입 쓰기에는 로그인 아이디 잠금(`LOGIN#`)과 비밀번호 자격이 없다. 확인 화면에서도 아이디나 비밀번호를 묻지 않는다(MUST NOT).
- 그래서 이 이용자는 아이디·비밀번호 로그인과 비밀번호 재설정을 쓸 수 없고 "Google로 계속"으로만 로그인한다. 재설정을 요청하면 비밀번호를 새로 만들지 않고 Google 로그인을 안내한다(비밀번호 재설정 계약, RPL-631).

### O.1 원칙 (MUST)

1. **확인 전에는 계정이 없다.** 신규 이용자의 Google 인증이 성공해도 계정, 외부 계정 잠금, 이메일 잠금, 이용 자격, 세션을 만들지 않는다. 인증 전 가입의 이메일 잠금도 이때 인수하지 않는다.
2. **서버가 판정한다.** 계정 생성은 서버가 연령 확인과 현재 약관 버전의 동의를 받은 요청에서만 한다. 화면을 거치지 않은 요청에도 같은 기준을 적용한다.
3. **유효한 동의는 다시 쓴다.** 기존 이용자의 동의 기록이 유효하면 묻지 않고 로그인한다.
4. **이메일이 같아도 자동 연결하지 않는다.** §L.4 의 "자동 연결 금지(ADR-0024). email_in_use" 를 그대로 유지한다. 확인 화면은 계정 연결의 동의가 아니다.
5. **세 동의는 서로 다르다.** 약관 동의, Google 의 계정 정보 제공 동의, Claude 연결 동의는 서로를 대신하지 않는다.

### O.2 흐름

| 단계 | 서버가 하는 일 | 사용자에게 보이는 것 |
|---|---|---|
| 1 | Google 콜백에서 §L.3 (4)의 (a)–(f-2) 와 M.2 의 확인을 모두 마친다 | 없음 |
| 2 | 외부 계정 잠금으로 기존 이용자인지 판정한다 | 없음 |
| 3 | 기존 이용자이고 동의가 유효하면 기존 규칙대로 세션을 연다 | 바로 로그인 |
| 4 | 기존 이용자이고 다시 동의해야 하면 계정 상태와 자격을 먼저 확인한 뒤 재동의 대기를 만든다 | 약관 재동의 화면 |
| 5 | 신규이고 기존 규칙상 가입할 수 있으면 가입 대기를 만든다 | 가입 확인 화면 |
| 6 | 확인 요청을 검사하고 한 트랜잭션으로 계정과 동의 기록을 만든다 | 처리 중 |
| 7 | 기존과 같은 방식으로 세션을 연다 | 웹 홈 또는 연결 동의 화면 |

- 신규가 아닌 거부(`email_in_use`, 권위 없는 이메일, 가입이 닫힘, 정지·회수)는 지금처럼 콜백에서 끝낸다. 대기를 만들지 않는다.
- 5단계는 고정 FE Origin 의 확인 경로로 302 한다. 주소에는 결과값 `signup_confirm` 또는 `terms_confirm` 만 넣는다. 이메일, `sub`, 대기 식별자를 넣지 않는다(MUST NOT).
- 확인 화면은 가린 이메일, 필수 개인정보 고지, 만 14세 이상 확인, 약관 동의를 보인다. 두 확인란은 기본 해제이고 하나로 합치지 않는다. 이용자가 표시된 Google 계정이 자기 것인지 볼 수 있게 한다.
- Claude 연결 중이었다면 저장된 진입값 네 개로 연결 동의 화면에 돌아간다. 가입 확인으로 연결 동의를 대신하지 않는다.

### O.3 대기 상태

| 항목 | 규칙 |
|---|---|
| 위치 | identity 테이블. 새 테이블을 만들지 않고 IAM 을 넓히지 않는다. 항목 키는 구현 PR 이 정한다 |
| 식별자 | 256비트 이상 난수. 서버에는 SHA-256 만 두고 원문은 쿠키에만 둔다 |
| 쿠키 | `__Secure-devai_google_signup`. HttpOnly, Secure, host-only, SameSite=Strict, Path=/api/v1/auth/dev-ai/google, Max-Age=600 |
| 유효 시간 | 600초. 저장된 시각으로만 판정하고 연장하지 않는다. `ttl` 은 정리에만 쓴다 |
| 신규 가입에 저장하는 값 | 종류, Google `sub`, 정규화 이메일, 진입값 네 개(있을 때), 콜백 완료 시각, 생성·만료 시각 |
| 재동의에 저장하는 값 | 종류, accountId, 진입값 네 개(있을 때), 콜백 완료 시각, 생성·만료 시각 |
| 저장하지 않는 값(MUST NOT) | 이름, 사진, id_token, access token, code, nonce, 원문 식별자, IP, 브라우저 정보 |
| 소비 | 조건부로 한 번만. 소비할 때 `sub` 와 이메일을 지운다. `DeleteItem` 은 쓰지 않는다 |

- **브라우저 결합(MUST).** 쿠키가 없거나 다르면 거부한다. 시작 상태의 결합 쿠키(§L.3)를 확인한 콜백만 대기를 만든다.
- **CSRF(MUST).** 확인 요청은 POST 와 JSON 만 받고 Origin 이 설정된 FE Origin 과 정확히 같아야 한다. 쿠키만으로 통과시키지 않는다.
- **중간 이탈.** 아무 계정도 남지 않는다. 다시 "Google로 계속"을 누르면 처음부터 시작하고 새 쿠키가 옛 쿠키를 대신한다. 만료된 대기의 이메일과 `sub` 는 `ttl` 로 지워지며 정리에는 시간이 더 걸릴 수 있다.
- **연결 정보.** 세션을 열 때 `login_interaction`(M.3)은 대기에 저장한 진입값에서 가져온다. `auth_time` 은 저장하지 않는다. 연결 증거로 쓰기로 따로 정하면 대기에도 더해야 하며, 그 전에는 증거가 없는 것으로 본다.
- **기능 끄기(MUST).** Google 기능 플래그가 꺼지면 부록 O 의 세 경로(조회, 확인, 해제 전용 Access)도 404 다. 남아 있던 대기로 계정이나 세션을 만들지 않는다.
- **시각.** 연결 확인(M.7.2)의 `login_completed_at` 에는 확인을 누른 시각이 아니라 저장해 둔 콜백 완료 시각을 쓴다(MUST). 가입 확인이 최근 로그인 시간을 늘리지 않는다.

### O.4 확인 요청

`POST /api/v1/auth/dev-ai/google/signup/confirm`

- 요청: `{ageConfirmed, termsAgreed, termsVersion, privacyNoticeVersion}`. 두 확인 값은 불리언 `true` 만 인정한다. 문자열이나 숫자는 거부한다. 모르는 필드도 거부한다. 재동의에는 `ageConfirmed` 를 요구한다(기존 확인 기록이 없을 때만). [개정 RPL-673] `privacyNoticeVersion`(문자열, 선택)은 신규 가입 확인이 화면이 보여 준 개인정보 처리방침의 버전이다. 값은 가입 화면을 연 시점에 서버가 적용 중이던 처리방침 버전이며, 예고 기간에 게시된 다음 버전이 아니다. 필드가 없으면 1.0을 본 것으로 본다. 문자열이 아니거나 null이면 형식 위반이다. 재동의는 이 값을 요구하지 않고 판정에도 쓰지 않는다.
- 조회: `GET /api/v1/auth/dev-ai/google/signup` 은 쿠키로 대기를 찾아 `{kind, maskedEmail, termsVersion, ageRequired, expiresIn}` 을 준다. 상태를 바꾸지 않는다. Origin 과 CORS 는 확인 요청과 같은 규칙이다.
- 이 두 경로와 O.5 의 해제 전용 경로에만 credentials 를 허용한다. Origin 은 `DEV_AI_FE_ORIGIN` 정확 일치이고, 메서드는 조회 GET, 확인과 해제 전용 POST, OPTIONS 뿐이다. DEC-158 의 적용 경로를 넓힌다(J.1).
- 모두 `Cache-Control: no-store` 로 답하고 속도 제한을 적용한다.

**검사 순서(MUST).** Origin → 요청 형식 → 쿠키와 대기의 유효성 → 두 확인 값 → 약관 버전 → 가입 스위치(신규만) → 트랜잭션. 트랜잭션 앞의 거부는 대기를 소비하지 않는다.

**신규 가입 트랜잭션(MUST).** 아래를 `TransactWriteItems` 1회로 쓴다. 전부 성공하거나 아무것도 바뀌지 않는다.

1. 대기 소비: 종류가 신규, 미소비, 만료 전
2. §L.4a 의 모든 쓰기와 조건. M 의 인수 제한도 여기서 확인한다
3. 동의 기록(O.6)

인증된 이메일 잠금이나 인증 전 잠금의 주인은 콜백 때 읽은 값이 아니라 이 시점의 값으로 다시 확인한다. 확인 화면이 떠 있는 동안 같은 이메일이 다른 계정에 쓰였으면 계정을 만들지 않는다.

**재동의 트랜잭션(MUST).** 아래를 한 번에 확인하고 쓴다. 세션은 그 뒤 기존 자격 판정을 거쳐 연다.

1. 대기 소비: 종류가 재동의, 미소비, 만료 전
2. 계정이 `ACTIVE` 이고 저장된 콜백 완료 시각이 `revokedAfter` 와 `mcpRevokedAfter` 보다 뒤다(값이 없으면 통과). 정지나 회수 전에 한 인증으로 세션을 열지 않는다
3. 동의 기록과 감사 기록. 같은 버전의 기록이 이미 있으면 덮어쓰지 않고 1과 2만 확인한 뒤 성공으로 본다

재동의 대기로 신규 가입을 하거나 신규 대기로 재동의할 수 없다(MUST NOT).

| 결과 | 응답 | 대기 | 화면 |
|---|---|---|---|
| 성공 | 200. 기존 로그인 응답과 같고 refresh 쿠키를 심는다. 연결 중이면 저장된 진입값 네 개를 함께 준다 | 소비 | 웹 홈 또는 연결 동의 화면 |
| Origin 불일치 | 403 `CSRF_INVALID` | 유지 | 다시 시작 안내 |
| 형식 위반, 모르는 필드 | 400 `INVALID_REQUEST` | 유지 | 입력 확인 |
| 연령 확인이나 약관 동의가 없음 | 400 `SIGNUP_CONSENT_REQUIRED` | 유지 | 필요한 확인란 안내 |
| 약관 버전이 현재와 다름, 또는 [개정 RPL-673] 보여 준 처리방침 버전(`privacyNoticeVersion`, 없으면 1.0)이 서버 설정과 다름 | 409 `TERMS_CHANGED`. 계정·대기 가입·메일·동의 기록을 하나도 만들지 않는다. 이미 가입된 이메일인지와 무관하게 같은 응답이다 | 유지 | 새 약관과 처리방침을 보이고 다시 동의받음 |
| 쿠키 없음, 대기 없음, 만료, 이미 소비, 그 사이 외부 계정이 연결됨 | 410 `SIGNUP_EXPIRED`. 이유를 구분하지 않는다 | 해당 없음 | "Google로 계속"으로 다시 시작. 진입값을 돌려주지 않으므로, 연결 중이었다면 Claude 에서 연결을 다시 시작하도록 안내 |
| 이메일이 다른 인증 계정에 쓰임 | 409 `email_in_use`. 연결 중이면 저장된 진입값 네 개를 함께 준다 | 유지(만료로 정리) | 기존 방법으로 로그인 안내. 로그인 뒤 같은 연결로 돌아갈 수 있다 |
| 인수할 수 없는 인증 전 계정 | 409 `general_error` | 유지(만료로 정리) | 일반 오류 안내 |
| 그 사이 가입이 닫힘 | 503 `temporarily_unavailable` | 유지 | 지금 가입할 수 없다는 안내 |
| 재동의 중 정지·회수됨, 또는 콜백 뒤 폐기 마커가 올라감 | 403 `not_granted` | 재동의가 커밋되기 전이면 유지 | 이용할 수 없다는 안내 |
| 저장소 장애 | 503 `temporarily_unavailable` | 결과를 모르면 다시 읽어 확인 | 잠시 뒤 다시 시도 |

- **두 번 누름, 동시 요청, 응답 유실.** 하나의 요청만 계정을 만든다. 나머지는 410 이다. 화면은 410 을 받으면 `session/refresh` 를 한 번 호출한다. 응답의 가린 이메일이 확인 화면에 보였던 것과 같을 때만 완료로 본다(MUST). 다르거나 값이 없으면 다른 계정의 로그인일 수 있으므로 완료로 보지 않고 Google 로 다시 시작하게 한다. 가린 이메일은 첫 글자와 도메인만 보이므로 같게 보이는 두 계정을 구분하지 못한다. 알려진 한계이며, 연결 동의는 M.3 의 결합으로 따로 막는다. 이미 만들어진 계정은 기존 이용자로 로그인된다.
- **계정은 만들었지만 세션을 열지 못함.** 계정을 되돌리지 않는다. 503 으로 답하고, 다시 "Google로 계속"을 누르면 로그인된다. 동의를 다시 묻지 않는다.

> **법률 문서 공개 조회와 웹 게이팅 [제안 · 발효 전 · Draft · RPL-393]**
>
> - **공개 조회(MUST).** `GET /api/v1/auth/dev-ai/legal/current` 은 시행 중인 약관과 처리방침의 정보를 준다. 응답은 `serverTime`, `terms{version, effectiveAt, sha256, reagree}`, `privacy{version, effectiveAt, sha256}`, `upcoming[]` 이다. 인증과 쿠키를 요구하지 않고 credentials 는 허용하지 않는다. `Cache-Control: no-store` 로 답하고 기존 Origin 검사와 속도 제한을 적용한다.
> - 목록 방식이 아닌 요청은 404 다. 시행 중인 문서가 없으면 503 이다(O.5 의 "시행 중인 버전이 없음"과 같다).
> - **시행 시각.** 처리방침도 시행 시각에 재기동 없이 바뀐다. 가입 요청은 그 시각의 현재 버전과 비교하고, 다르면 기존대로 409 `TERMS_CHANGED` 다(위 표). 해당 버전의 값은 O.5 의 법률 문서 목록에서 읽는다.
> - **웹 게이팅(MUST).** 웹은 서버가 알려 준 버전의 문서 해시가 웹이 게시한 그 버전 문서 파일의 SHA-256 과 같을 때만 가입 동의를 받는다. 조회가 실패하거나 해시가 다르면 가입 동의를 막는다. 로그인에는 영향이 없다.
> - 이 조회는 상태를 바꾸지 않는다. 동의 기록, 대기, 계정을 만들거나 고치지 않는다.

### O.5 기존 이용자와 약관 변경

동의가 유효한지는 서버의 약관 목록으로 판정한다. 목록에는 버전, 시행일, 재동의가 필요한 변경인지를 둔다.

| 이용자 | 처리 |
|---|---|
| 재동의가 필요한 가장 최근 버전 이후의 동의가 있음 | 다시 묻지 않는다 |
| 그보다 오래된 동의만 있음 | 시행일부터 다음 Google 로그인 때 재동의 화면을 보인다. 동의하기 전에는 새 세션을 열지 않는다 |
| 동의 기록이 없음 | 과거 동의를 추정해 만들지 않는다(MUST NOT). 다음 Google 로그인 때 연령 확인과 약관 동의를 받는다 |
| 동의하지 않음 | 새 세션을 열지 않는다. 계정을 자동으로 지우거나 정지하지 않는다. 연결을 끊는 방법과 탈퇴·삭제 요청 방법을 안내한다 |
| 동의 기록을 읽지 못함 | 503. 동의한 것으로 보지 않는다 |

- **재동의를 거부해도 연결 해제는 할 수 있어야 한다(MUST).** 재동의 화면에 "AI 연결 끊기"를 둔다. `POST /api/v1/auth/dev-ai/google/signup/disconnect-access` 가 재동의 대기를 확인하고 해제 전용 Access 를 준다.
  - 조건은 O.3 의 쿠키와 Origin, 유효한 재동의 대기, 계정 상태(`ACTIVE`)와 자격(`GRANTED`), 폐기 마커 확인이다. 자격이 회수된 계정에는 주지 않는다. 신규 가입 대기에는 주지 않는다. 대기를 소비하지 않으므로 이어서 동의할 수도 있다.
  - 이 Access 는 일반 Access 와 다른 `aud` 를 쓴다. 연결 해제 요청(§10.2.b 2단계)만 받아들이고, 웹 이용, 동의 토큰, 새 연결, 갱신은 거부한다. refresh 는 주지 않는다.
  - 만료는 대기의 만료를 넘지 않는다. `login_method` 는 `google`, `login_completed_at` 은 저장된 콜백 시각이며 M.7.6 의 시간 조건과 계정 확인을 그대로 적용한다. 화면은 메모리에만 둔다.
  - **화면 이동 뒤(MUST).** 연결 해제는 OAuth 호스트로 이동했다가 돌아온다(§10.2.b 1단계). 이때 메모리의 Access 가 사라지므로, 돌아온 뒤 대기가 유효하면 이 경로를 다시 호출해 받는다. `session/refresh` 는 쓰지 않는다(MUST NOT). 대기가 만료됐으면 "Google로 계속"부터 다시 시작한다.
  - 토큰의 `aud` 는 하나만 넣는다. 값은 `devai-identity-disconnect` 다(J.8). 동의 경로의 검증기는 이 값을 거부하고, 해제 경로만 두 값을 받아들인다(MUST).
  - 발급은 감사에 DEV_AI_DISCONNECT_ACCESS_ISSUED 로 남긴다. 기록하지 못하면 발급하지 않는다.
  - 이 경로가 O-T27–O-T29 를 통과하기 전에는 재동의 강제를 켜지 않는다(MUST NOT).
- 재동의가 필요한 변경인지는 Owner 가 약관을 고칠 때 정하고 기록한다. 이용자에게 불리하거나 중요한 변경, 필수 동의 항목의 추가가 여기에 든다. 오탈자와 연락처 변경은 재동의 없이 버전만 올린다. 사전 고지 기간과 동의 방식은 법률 검토로 정한다.
- 재동의가 필요해도 이미 열려 있는 웹 세션과 Claude 연결을 자동으로 끊지 않는다. 그래서 기존 세션이 끝날 때까지 새 약관에 답하지 않은 이용자가 남을 수 있다. 알려진 한계다.
- 개인정보 처리방침은 고지이며 약관 동의로 대신하지 않는다. 별도 동의가 필요한 처리가 생기면 확인란을 따로 둔다.

> **처리방침의 시행일 목록 [제안 · 발효 전 · 구현 전 · RPL-673]**
>
> 목표: 시행일 전에 빌드와 배포를 마치고, 시행일에는 재빌드나 설정 변경 없이 새 처리방침을 적용한다. 별도 Owner 승인 전까지 효력이 없다. 아래 MUST, MUST NOT 은 발효한 뒤의 의무다.
>
> - **형식.** 처리방침 버전 설정은 기존 값 하나(`버전`) 또는 목록(`버전|시행일`을 `;` 로 이음)을 받는다(MUST). 설정 이름은 그대로 쓴다. 시행일은 `yyyy-MM-dd` 이고 한국 시간 그날 0시에 시작한다. 값 하나는 지금처럼 항상 시행 중인 버전으로 읽는다. 목록은 시행일이 빠른 순서로 적고 버전과 시행일을 중복하지 않는다. 목록으로 바꾼 뒤에는 시행된 항목을 지우지 않는다(MUST NOT).
> - **판정.** 현재 버전은 시행일이 된 항목 중 가장 최근 것이다. 요청마다 서버 시각으로 한 번 정하고, 그 요청의 비교와 기록에 같은 값을 쓴다(MUST). 기동할 때 정해 두지 않는다(MUST NOT). 발효하면 §3.10.b, O.4, O.6 의 처리방침 "서버 설정"과 "서버 설정값"은 이 현재 버전으로 읽는다.
> - **새 처리방침이 필요한 기능.** 아이디 없이 이메일만 받는 가입은 1.1 부터 받는다. 시행 중인 버전이 있고 그것이 1.0 이 아닐 때만 받는다(MUST). 요청의 `privacyNoticeVersion` 이 현재 버전과 같아도 이 조건을 따로 확인한다. 동의 확인(400), 약관·처리방침 버전 비교(409), 이 조건(503) 순서로 판정한다(MUST). 이 판정은 처리방침 버전과 시행일만 쓴다. 기능을 켜고 끄는 설정에 기대지 않으며, 그런 설정이 없어도 결과가 같다(MUST). 조건에 맞지 않으면 가입이 닫힌 때와 같은 503 으로 답한다. 계정 조회 전에 판정하고 계정, 메일, 동의 기록을 만들지 않는다. 다른 가입 방법과 로그인은 이 조건을 보지 않는다.
> - **시행 중인 버전이 없음.** 가입과 재동의는 시행 중인 약관이 없을 때와 같이 503 이다. 동의가 유효한 이용자의 로그인은 바뀌지 않는다.
> - **형식 오류.** 약관 목록과 같이 기동을 거부한다(MUST). 새 버전이 정상으로 뜨고 기존 로그인을 확인하기 전에는 트래픽을 옮기지 않는다(MUST NOT).
> - **화면.** 가입 화면을 연 순간 적용 버전을 한 번 정하고, 그 값으로 보여 줄 가입 방식과 보낼 버전을 함께 정한다(MUST). 1.1 시행 전에는 기존 가입 화면을, 시행 뒤에는 이메일만 받는 화면을 보인다. 시행 전에 연 화면이 시행 뒤에 요청하면 409 이고 새로고침을 안내한다. 유예 시간은 두지 않는다. 허용 여부는 화면의 날짜가 아니라 서버가 정한다.
> - **빌드.** 시행일이 미래여도 빌드할 수 있다. 시행일의 형식 검사와 법률 문구 승인 값 검사는 유지한다(MUST). 화면과 서버의 시행일이 같은지 배포 전에 대조한다(MUST).
> - **기록.** 신규 가입은 화면이 보여 준 버전을, 재동의는 요청 시각의 현재 버전을 적는다. 이미 적은 기록은 바꾸지 않는다. 처리방침이 바뀌었다는 이유만으로 기존 이용자에게 다시 묻지 않는다. 별도 동의가 필요한 처리가 생기면 O.5 의 확인란 규칙을 따른다. 한계: 0시 전에 연 재동의 화면을 0시 뒤에 확인하면 이용자가 본 버전과 기록에 적힌 버전이 다를 수 있다.
> - **전환과 되돌리기.** 1.1 이 아직 시행되지 않은 환경에서는 "새 처리방침이 필요한 기능"의 서버 조건을 먼저 배포하고 확인한다. 그 전에는 이메일 가입을 막는 기존 서버 설정이나 화면 빌드의 시행일 검사를 없애지 않는다(MUST NOT). 서버 설정을 없애는 변경과 이 조건은 같은 배포에 넣어도 된다.
>   - 목록을 읽는 서버를 먼저 배포하고 값은 그대로 둔다. 목록으로 바꾸는 것은 다음 처리방침을 준비할 때 한다. 이때 지금 시행 중인 버전을 첫 항목으로 남긴다(MUST). 시행일은 이미 지난 실제 시행일을 적는다. 목록을 읽지 못하는 서버에 목록을 주지 않는다(MUST NOT).
>   - 서버를 되돌릴 때는 그 버전이 읽을 수 있는 설정을 함께 쓴다. 되돌린 서버의 처리방침 값은 그 시각에 시행 중인 버전이어야 한다(MUST). 맞출 수 없으면 신규 가입을 닫은 채 되돌린다. 기존 이용자의 로그인은 유지한다. 시행된 처리방침을 설정만 고쳐 이전 버전으로 내리지 않는다(MUST NOT).
>   - 시행일을 미루려면 시행 전에 화면과 서버의 날짜를 모두 바꾸고 법률 승인 값을 다시 받는다(MUST).
> - **Owner·법률 확인 필요.** 아래는 법률·동의 기준이라 기술 변경과 따로 확인받는다. 확인 전에는 확정으로 읽지 않는다. (a) 이메일만 받는 가입에 1.1 시행이 필요하다는 기준. (b) 한국 시간 0시에 바로 바꾸고 유예 시간을 두지 않는 것. (c) 시행 전에 받은 가입을 시행 뒤 새 고지 없이 인증까지 마치게 하는 것(§3.10.b 의 기존 개정안). (d) 재동의 기록에 설정값 대신 요청 시각의 현재 버전을 적는 것. (e) 처리방침만 바뀌면 기존 이용자에게 다시 묻지 않는 것과 사전 고지 기간. (f) 0시 전에 연 재동의 화면에서 본 버전과 기록된 버전이 다를 수 있는 한계를 받아들일지. 나머지인 설정 형식, 기동 거부, 빌드의 미래 날짜 검사 제거, 배포와 되돌리기 순서는 기술 변경이다.
> - **범위 밖.** 약관 버전을 화면에서 정하는 방식은 바꾸지 않는다.
> - **시험(NOT_RUN).** (1) 시행일 0시 직전은 이전 버전, 0시 정각부터 새 버전. 재기동 없음. (2) 1.1 시행 전 이메일만 받는 가입은 1.0 을 보내면 503, 1.1 을 보내면 409 이고 남는 데이터가 없다. 시행 뒤 1.1 은 가입된다. (3) 값 하나인 설정의 결과가 전과 같다. 단 1.0 하나일 때 이메일만 받는 가입은 503 이다. (4) 순서 오류, 중복, 없는 날짜, 빈 항목은 기동 거부. (5) 시행 전에 받은 가입은 시행 뒤에도 인증을 마치고 기록이 그대로다. (6) 1.2 가 시행된 뒤에도, 설정이 1.2 하나일 때도 이메일만 받는 가입이 열려 있다. (7) 가입이 거부되는 모든 상황에서 유효한 동의가 있는 이용자의 로그인과 갱신이 정상이다.

> **법률 문서 목록과 해시 [제안 · 발효 전 · Draft · RPL-393]**
>
> 목표: 약관과 처리방침의 "지금 유효한 버전, 시행 시각, 해시"를 한 곳에서 정한다. Cloudflare 승인 SHA나 웹 빌드 시각에 기대지 않게 한다. 별도 Owner 승인 전까지 효력이 없다. 아래 MUST 는 발효한 뒤의 의무다.
>
> - **목록 항목(MUST).** 문서 종류(`terms`, `privacy`), 버전, 시행 시각(시각 단위, 한국 시간 오프셋 `+09:00` 포함), 재동의 여부(`terms` 만), 문서 SHA-256 을 둔다.
> - **정본(MUST).** 정본은 `platform-services` 저장소의 Git 파일 하나다. 같은 값을 Cloudflare 나 웹 빌드 변수에 두지 않는다(MUST NOT). 위 블록들의 처리방침 "서버 설정"은 이 목록의 값으로 읽는다(발효 시).
> - **승인 증거(MUST).** 목록 파일을 바꾼 PR 의 Owner 승인이 유일한 승인 증거다. 자동 검사는 값을 비교만 하며 승인을 만들지 않는다(MUST NOT).
> - **불변(MUST).** 등록된 버전의 내용과 해시는 바꾸지 않는다. 고치려면 새 버전을 낸다. 지난 버전은 지우지 않는다(MUST NOT).
> - **해시 대상(MUST).** 해시는 웹이 게시하는 버전별 문서 파일 원본 바이트의 SHA-256 이다. 화면 코드와 스타일은 포함하지 않는다.
> - **시행 판정.** 현재 버전은 위 "처리방침의 시행일 목록" 판정 규칙을 따른다. 요청마다 서버 시각으로 정한다.
> - **동의 기록.** 동의 기록에 `termsSha256`, `privacyNoticeSha256`(서버 목록 값)을 더한다. 기존 기록은 고치거나 채우지 않는다(MUST NOT). 위 표 O.6 을 본다.
> - **전환 순서(MUST).** (1) 서버를 배포한다. 기존 설정과 호환돼야 한다. (2) 웹을 배포한다. (3) 새 비교로 배포가 성공한 것을 확인한다. (4) 웹 빌드 변수를 제거한다.
> - **되돌리기.** 서버를 되돌릴 때는 현재 시행 버전이 목록에 있는 서버로만 한다(MUST). 그 밖의 서버로 되돌리지 않는다(MUST NOT).
> - **유지한다.** 위 본문의 "처리방침은 고지이며 약관 동의로 대신하지 않는다", O.8 의 이메일 이용자 재동의 강제 금지, 기존 오류 코드는 그대로다.
> - **승인 경계.** 이 블록은 목표 구조 제안이다. 실제 운영 적용, 배포, 웹 빌드 변수 제거는 각각 별도 Owner 승인이다.

### O.6 동의 기록과 감사

| 기록 항목 | 내용 |
|---|---|
| accountId | 행의 키에만 둔다 |
| 약관 버전, 동의 시각 | 서버가 정한 현재 버전과 서버 시각. 클라이언트가 보낸 시각을 쓰지 않는다 |
| 만 14세 이상 확인 시각 | 본인의 확인을 받은 시각. 생년월일과 나이는 받지 않는다 |
| 보여 준 개인정보 고지의 버전 | 동의가 아니라 어떤 고지를 보였는지의 기록. [개정 RPL-673] 신규 가입은 요청의 `privacyNoticeVersion` 값을 그대로 적는다(서버 설정과 같을 때만 가입된다). 재동의는 기존처럼 서버 설정값을 적는다. 새 표나 새 칸은 없다 |
| 경로 | `google` |
| 약관 SHA-256 (`termsSha256`) [제안 · RPL-393] | 동의한 약관 버전의 문서 해시. 서버 목록(O.5)의 값을 적는다. 신규 가입과 재동의 모두 |
| 처리방침 SHA-256 (`privacyNoticeSha256`) [제안 · RPL-393] | 보여 준 처리방침 버전의 문서 해시. 서버 목록(O.5)의 값을 적는다. 신규 가입은 요청의 `privacyNoticeVersion` 과 같은 버전의 값이다 |

- 버전마다 새 기록을 쓰고 옛 기록을 덮어쓰지 않는다. `ttl` 을 두지 않는다. 삭제는 부록 N(탈퇴·미인증 계정의 삭제)을 따른다. 버전별 기록 전부를 가입 정보와 함께 지운다. 삭제 도구가 이 종류를 지울 수 있게 되기 전에는 기록 저장을 배포하지 않는다(MUST NOT).
- DEV_AI_GOOGLE_SIGNUP 은 신규 가입 트랜잭션 안에 남긴다. 재동의는 DEV_AI_TERMS_REAGREED 로 남긴다. 어느 쪽이든 쓰지 못하면 본 작업도 실패한다.
- 확인 전 이탈과 거부는 계정이 없으므로 식별자 없는 고정 코드만 앱 로그에 남긴다. 이메일, `sub`, 대기 식별자, 쿠키 값은 남기지 않는다(MUST NOT).

### O.7 발효로 바꾼 문장 (이력)

2026-12-23 발효 승인에 따라 본문에 적용했다. "이전" 문장은 이력이며 규범이 아니다. 규범은 본문이다.

| 위치 | 이전 | 적용한 내용 |
|---|---|---|
| §L.1 | "별도 Google 가입 화면은 없다." | "별도 Google 가입 버튼은 없다. 처음 가입하는 이용자에게만 연령 확인과 약관 동의 화면을 보인다." |
| §L.3 (g) | "계정 처리: §L.4 표를 따른다." | 유지하고 더한다. "신규 가입이면 계정을 만들지 않고 O.3 의 대기를 만든다." |
| §L.3 (h) | "302 목적지는 고정 FE Origin 의 완료 경로이고" | 유지하고 더한다. "신규 가입과 재동의는 확인 경로로 보내며, 확인이 끝난 응답에서 세션을 연다." |
| §L.4 기존 계정 | "기존 Google 계정. ACTIVE·GRANTED 판정 후 로그인." | "기존 Google 계정. ACTIVE·GRANTED 와 동의의 유효성(O.5)을 판정한 뒤 로그인." |
| §L.4 신규 | "신규 Google 가입(버튼 하나로 처리). SES 인증 생략. 계정은 ACTIVE 로 만든다" | "O.3 의 가입 대기를 만든다. SES 인증은 생략한다. 연령 확인과 약관 동의를 받은 뒤 계정을 ACTIVE 로 만든다" |
| §L.4 인증 전 잠금 | "권위 이메일이 인증 전 잠금만 인수하고 신규 Google 가입" | "O.3 의 가입 대기를 만든다. 인수는 확인 트랜잭션에서만 한다" |
| §L.4a | "신규 Google 가입 Transact (1회, 전부 성공 또는 전무, 권위 이메일일 때만)" | 유지하고 더한다. "실행 시점은 O.4 의 확인 요청이다. 대기 소비와 동의 기록을 같은 트랜잭션에 넣는다." |
| §L.5 이메일 위치 | "이메일은 PROFILE(정규화 이메일)과 EMAIL# 잠금에만 있다." | "이메일 평문은 PROFILE 과, 확인을 마치기 전의 가입 대기에만 있다. 대기의 값은 소비할 때 지운다." |
| §L.7 | "FE 에 보이는 오류 코드 (계약에 두는 값은 이것뿐)" | 다섯 오류 코드는 유지한다. 오류가 아닌 결과 `signup_confirm`, `terms_confirm` 과 O.4 의 응답 코드를 더한다 |
| §L.8 | "기록 사건: DEV_AI_GOOGLE_SIGNUP, DEV_AI_GOOGLE_LOGIN, DEV_AI_GOOGLE_EMAIL_IN_USE, DEV_AI_GOOGLE_PENDING_TAKEOVER, DEV_AI_GOOGLE_NOT_GRANTED." | DEV_AI_TERMS_REAGREED, DEV_AI_DISCONNECT_ACCESS_ISSUED 를 더한다 |
| M.4 | "신규 가입 Transact 안(§L.4a)" | 유지한다. 시점은 O.4 의 확인 트랜잭션이다 |
| M.7.2 | "Google 콜백을 끝낸 서버 시각(epoch 초)" | 유지하고 더한다. "가입 확인이나 재동의를 거친 로그인도 저장해 둔 콜백 시각을 쓴다." |
| M.3 결합 | "Google 은 소비한 state 에 저장된 값을, 이메일은 로그인 요청의 선택 필드 값을 쓴다." | 유지하고 더한다. "Google 신규 가입과 재동의는 소비한 state 에서 대기로 옮겨 저장한 값을 쓴다." |
| M.7.6 해제 | "Google 사용자는 해제를 시작하기 직전에 Google 웹 로그인을 새로 하고, 그 로그인의 Dev AI Access 로 기존 해제 절차(§10.2.b)를 진행한다." | 유지하고 더한다. "재동의가 필요한 이용자는 새 Google 로그인 뒤 O.5 의 해제 전용 Access 로 진행한다." |
| J.1 credentials(DEC-158) | "credentials 는 Dev AI 전용 로그인·refresh·로그아웃 경로에만 적용한다." | "credentials 는 Dev AI 전용 로그인·refresh·로그아웃 경로와 부록 O 의 세 경로에만 적용한다." |
| J.8 credentials | "credentials 는 session 세 경로에만 적용한다(J.1)." | "credentials 는 session 세 경로와 부록 O 의 세 경로에만 적용한다(J.1)." 부록 O 의 세 경로를 공개 경로, CORS, 속도 제한 목록에도 더한다 |
| §10.2.b CORS 경로 | "wildcard 는 허용하지 않으며 그 밖의 경로는 MUST NOT 이다." | 유지하고 부록 O 의 세 경로만 더한다. Origin 은 `DEV_AI_FE_ORIGIN` 정확 일치, 메서드는 조회 GET, 확인과 해제 전용 POST, OPTIONS 다 |
| §10.2.b 토큰 출처 | "**Bearer 토큰 출처(MUST).** 해제 화면은 기존 Dev AI 세션 로그인(`POST /api/v1/auth/dev-ai/session/login`" | 유지하고 더한다. "재동의가 필요한 이용자는 O.5 의 해제 전용 Access 를 쓴다." 해제 요청만 받는 좁은 예외이며 새 로그인이나 세션 체계가 아니다 |
| §10.2.b 알려진 한계 | "이 한계를 메우는 새 인증 경로는 만들지 않는다." | 유지하고 더한다. "이 문장은 자격이 회수된 ACTIVE 계정에 대한 것이다. 예외는 자격은 유효하지만 약관 재동의가 필요한 Google 이용자에게만 주는 O.5 의 해제 전용 Access 하나다. 회수된 계정에는 주지 않으며 세션이나 refresh 를 만들지 않는다." |
| J.8 `aud` | "`iss = urn:ranikunlabs:identity:devai`, `aud = devai-identity-api`." | 유지하고 더한다. "해제 전용 Access 는 같은 `iss` 와 `aud = devai-identity-disconnect`를 쓴다. 연결 해제 요청에서만 받아들인다." |
| §L.3 1 | "OFF 면 start 와 callback 모두 404 다" | "OFF 면 start, callback, 부록 O 의 세 경로 모두 404 다". [제안 · 발효 전 · RPL-673] start 만 302 `general_error` 로 바꾼다(§L.3 1) |

### O.8 이메일 가입

Owner 가 2026-12-23 에 O.1–O.7 과 함께 승인했다. 목표는 가입 방법과 관계없이 하나의 서버 기준을 쓰는 것이다.

- 이메일 가입의 연령 확인, 약관 동의, 약관 버전, 거부 기준은 O.4 와 같다. 판정은 계정 조회보다 먼저 한다.
- 동의 기록(O.6, 경로는 `email`)은 가입과 같은 트랜잭션에 쓴다. 인증을 마치지 않은 계정의 기록은 가입 정보와 같은 규칙으로 정리한다.
- 동의가 유효하지 않은 이용자에게는 O.5 와 같은 규칙을 적용한다. 재동의 안내는 비밀번호 확인에 성공한 뒤에만 한다. 재동의를 거부해도 연결 해제는 할 수 있어야 한다.
- 이메일 이용자가 재동의 없이 연결을 끊는 방법은 정해지지 않았다. O.5 의 해제 전용 Access 는 Google 이용자에게만 준다. 이메일까지 넓히려면 §10.2.b 의 예외도 다시 승인받는다. 방법을 정하고 시험하기 전에는 이메일 이용자의 재동의 강제를 켜지 않는다(MUST NOT).
- 서버를 화면보다 먼저 배포하고, 일반 공개 전에 시험을 마친다(MUST).
- **[제안 · 발효 전 · RPL-393]** 법률 문서 해시 비교(O.4 의 웹 게이팅, O.5 의 목록)는 이메일 이용자에게 재동의를 요구하지 않는다. 이메일 이용자의 재동의 강제 금지는 그대로 유지한다(MUST NOT 도입). 이메일 가입의 동의 기록은 O.6 의 `termsSha256`, `privacyNoticeSha256` 을 같은 규칙으로 적는다.

### O.9 활성화 조건과 시험 목록 (전부 NOT_RUN)

Google 버튼은 서버의 확인이 배포되고, 아래 자동 시험을 모두 통과하고, O-T1–O-T5 를 실제 환경에서 확인한 뒤에만 켠다(MUST). 재동의 강제는 O-T27–O-T29 의 실제 환경 확인도 필요하다. 서버를 화면보다 먼저 배포한다. 되돌릴 때는 Google 로그인을 먼저 끈다.

| 번호 | 조건 | 기대 |
|---|---|---|
| O-T1 | 신규 이용자가 Google 인증만 마침 | 계정, 잠금, 자격, 세션, 인수가 모두 없음 |
| O-T2 | 확인 두 개와 현재 약관 버전으로 확인 | 계정과 동의 기록이 함께 생기고 로그인됨 |
| O-T3 | 연령 확인 없음, 약관 동의 없음, `"true"`·`1`, 모르는 필드(각각) | 400. 계정 없음, 대기 유지 |
| O-T4 | 화면을 거치지 않고 직접 요청. 쿠키 없음, 다른 브라우저의 쿠키, 다른 Origin·Origin 없음(각각) | 모두 거부. 계정 없음 |
| O-T5 | 대기 생성 뒤 600초 직전과 직후 | 직전 허용, 직후 410 |
| O-T6 | 같은 대기로 동시에 두 번 확인 | 계정 하나. 다른 하나는 410 |
| O-T7 | 성공했으나 응답을 잃고 다시 요청 | 410 뒤 세션 확인 또는 Google 재시작으로 로그인. 동의를 다시 묻지 않음 |
| O-T8 | 두 탭에서 같은 Google 계정으로 각각 확인 | 계정 하나 |
| O-T9 | 확인 화면이 떠 있는 동안 같은 이메일의 가입이 인증을 마침 | 409 `email_in_use`. 계정과 연결 없음 |
| O-T10 | 확인 화면이 떠 있는 동안 인증 전 계정이 정지·회수되거나 잠금의 주인이 바뀜(각각) | 인수 제한 규칙대로 판정. 옛 값으로 인수하지 않음 |
| O-T11 | 확인 화면이 떠 있는 동안 가입을 닫음 | 503. 계정 없음. 기존 이용자의 로그인은 정상 |
| O-T12 | 화면을 연 뒤 약관 버전이 바뀜 | 409 `TERMS_CHANGED`. 새 약관으로 다시 확인 가능 |
| O-T13 | 유효한 동의가 있는 기존 이용자 | 확인 화면 없이 로그인 |
| O-T14 | 재동의가 필요한 변경, 필요하지 않은 변경(각각) | 앞은 재동의 화면, 뒤는 바로 로그인 |
| O-T15 | 동의 기록이 없는 기존 계정 | 확인 화면. 과거 시각의 기록을 만들지 않음 |
| O-T16 | 재동의 화면에서 그만둠 | 새 세션 없음. 계정과 기존 세션·연결은 그대로 |
| O-T17 | 정지·회수된 기존 이용자 | 재동의 화면 없이 `not_granted` |
| O-T18 | 동의 기록 쓰기 또는 감사 쓰기 실패 | 계정도 만들어지지 않음 |
| O-T19 | 계정 생성 뒤 세션 열기 실패 | 503. 다시 시작하면 로그인되고 계정은 하나 |
| O-T20 | Claude 연결 중 신규 가입 | 진입값 네 개가 그대로 돌아오고 연결 동의를 따로 받음 |
| O-T21 | 확인 화면에서 시간을 보낸 뒤 연결 진행 | `login_completed_at` 은 콜백 시각. 가입 확인으로 늘어나지 않음 |
| O-T22 | 주소, 응답, 로그, 감사 | 전체 이메일, `sub`, 대기 식별자, 토큰 없음 |
| O-T23 | 소비한 대기 | `sub` 와 이메일이 지워져 있음 |
| O-T24 | 동의 기록 조회 실패 | 503. 동의한 것으로 처리하지 않음 |
| O-T25 | 이메일이 같은 기존 비밀번호 계정 | `email_in_use`. 자동 연결 없음(회귀) |
| O-T26 | Identity 실행 역할 | `DeleteItem` 없이 전체 흐름 동작 |
| O-T27 | 재동의를 거부하고 "AI 연결 끊기" 선택, OAuth 호스트로 이동했다가 돌아옴 | 해제 전용 경로를 다시 호출해 연결 해제 성공. `session/refresh` 호출 없음. 이전 연결의 MCP 호출과 갱신이 거부됨 |
| O-T28 | 해제 전용 Access 로 웹 이용, 동의 토큰 발급·확정, 새 연결, 갱신 시도(각각) | 모두 거부. refresh 쿠키 없음 |
| O-T29 | 신규 가입 대기, 만료된 대기, 다른 브라우저, 콜백 뒤 정지된 계정, 콜백 뒤 자격이 회수된 계정으로 해제 전용 Access 요청(각각) | 모두 발급 거부 |
| O-T30 | 브라우저에 다른 계정의 로그인이 있는 상태에서 410 | 가입 완료로 보지 않음 |
| O-T31 | 대기를 만든 뒤 Google 기능을 끔 | 세 경로 모두 404. 계정과 세션 없음 |
| O-T32 | 재동의 대기 중 정지됐다가 해제됨, 회수됐다가 다시 부여됨(각각) | 403. 새로 로그인해야 함 |
| O-T33 | 두 탭에서 같은 버전에 각각 재동의 | 둘 다 성공. 동의 기록은 하나 |
| O-T34 | 권위 없는 이메일, 콜백 때 가입이 닫혀 있음(각각) | 대기를 만들지 않음 |
| O-T35 | 조회 GET 을 여러 번 호출 | 대기, 만료 시각, 계정이 바뀌지 않음 |
| O-T36 | 재동의 대기로 신규 가입, 신규 대기로 재동의(각각) | 거부. 계정과 기록 없음 |
| O-T37 | 연결 중 409 `email_in_use`, 410(각각) | 409 는 진입값 네 개를 돌려줌. 410 은 돌려주지 않고 다시 시작을 안내 |
| O-T38 | Google 로 신규 가입한 계정 | 로그인 아이디와 비밀번호 자격이 없음. 확인 화면에 아이디·비밀번호 입력이 없음 |

### O.10 정해지지 않은 것

- 재동의가 필요한 변경의 기준과 사전 고지 기간(법률 검토)
- 동의 기록을 탈퇴 때 함께 지우는 것(부록 N)의 법률 검토
- 현재 동의 기록이 없는 Google 계정이 실제로 있는지(UNKNOWN)
- 이메일 이용자가 재동의하지 않고 연결을 끊는 방법(O.8)
- identity 테이블 `ttl` 정리가 실제로 걸리는 시간(UNKNOWN)
- [제안 · RPL-393] 법률 문서 목록 파일의 경로와 스키마, 해시 계산 파일 범위(웹 게시 파일 이름). 구현 PR 이 정하고 Owner 가 승인한다.
- [제안 · RPL-393] 해시 불일치 때 가입 화면의 안내 문구와 재시도 방식(FE 계약에서 정한다).
- [제안 · RPL-393] 위 "서버 설정" 값과 목록 파일의 이행 순서(기존 설정 호환 기간과 제거 시점). 법률 승인 값과 함께 정한다.

#### O.10.a 법률 문서 목록·해시 시험 [RPL-393, 전부 NOT_RUN, O.9 형식]

이 표는 O.9 가 아니라 여기에 둔다. O.9 는 이번 개정의 수정 범위 밖이다. 실행한 시험은 없다.

| 번호 | 조건 | 기대 |
|---|---|---|
| O-R1 | 목록 방식이 아닌 `legal/current` 요청. 시행 중 문서가 없는 상태의 요청 | 404. 503 |
| O-R2 | 시행 시각 0시 직전과 정각에 같은 서버로 조회 | 직전은 이전 버전, 정각부터 새 버전. 재기동 없음 |
| O-R3 | 웹에서 조회 실패, 또는 해시가 다름 | 가입 동의를 막는다. 로그인은 정상 |
| O-R4 | 웹이 게시한 버전 파일 원본 바이트의 SHA-256 과 서버 값 대조 | 같을 때만 동의를 받는다. 화면 코드·스타일 변경은 해시를 바꾸지 않는다 |
| O-R5 | 신규 가입의 `termsSha256`, `privacyNoticeSha256` 기록 | 서버 목록 값과 같다. 이미 있던 기록은 바뀌지 않는다 |
| O-R6 | 등록된 버전의 내용 또는 해시를 고치는 변경 | 거부. 새 버전으로만 낸다. 지난 버전 항목 삭제 없음 |
| O-R7 | 자동 검사가 목록 불일치를 찾음 | 비교 결과만 낸다. 승인, 병합, 배포 상태를 바꾸지 않는다 |
| O-R8 | 시행 시각 뒤 현재 버전과 다른 버전으로 가입 요청 | 409 `TERMS_CHANGED`. 계정, 메일, 동의 기록 없음 |
| O-R9 | 웹 빌드 변수 제거 뒤 웹 빌드와 조회 | 해시 비교가 동작한다. 빌드 변수 참조 없음 |
| O-R10 | 서버 되돌리기 | 현재 시행 버전이 목록에 있는 서버로만 되돌린다 |

## 부록 P. Dev AI 비밀번호 재설정 (RPL-631, 발효 승인 Accepted, 2026-12-23 Owner · 구현 전)

> **상태.** Owner 가 발효를 승인했다(2026-12-23, Main 세션 전달). 일반 공개 전 필수 기능이다. 이 저장소의 규칙(DEC-179)에 따라 효력은 이 내용이 `main` 에 병합된 때 생긴다. 서버 핵심 구현은 같은 날 명시적으로 위임됐다. **구현 전이며 지금 서비스의 실제 동작이 아니다.** 배포, 기능 활성화, AWS·권한 적용은 승인되지 않았고 각각 별도 승인이다. 본문의 방식, 이름, 값은 작성자가 제안했고 `main` 병합 때 계약이 된다. "잠정"이나 "미정"으로 적은 값은 확정이 아니다. 결정 기록은 DEC-191 이다.
>
> **단계 구분.** 계약 발효와 구현 위임은 승인됐다. 독립 검수, DEV 배포, 기능 활성화는 각각 따로 거친다.


**해결할 문제.** 비밀번호를 잊은 이용자가 운영자 도움 없이 다시 로그인할 수 있어야 한다. 이 과정에서 다른 사람의 계정 존재가 드러나거나, 비밀번호를 바꾼 뒤에도 옛 세션이 남으면 안 된다.

**범위.** DynamoDB 가 정본인 Dev AI 의 이메일·비밀번호 계정만 다룬다. 로그인한 상태의 비밀번호 변경, 이메일 변경, 아이디 찾기, 다른 제품의 계정은 다루지 않는다.

**언제 무엇이 끊기나.** 기준은 새 비밀번호가 저장되는 순간(P.5 의 트랜잭션 커밋)이다. 코드를 요청한 때가 아니다. 아래 절의 규칙을 옮긴 것이다.

| 대상 | 거부가 시작되는 때 | 이용자에게 보이는 것 | 근거 |
|---|---|---|---|
| 웹 로그인 유지(refresh) | 바로. 모든 기기의 다음 갱신부터 | 다시 로그인해야 한다 | P.5, §4.8 |
| 이미 발급된 웹 access | 바로 회수하지 않는다. 자기 만료(최대 30분)에 끝난다 | 열려 있던 화면이 최대 30분 보일 수 있다 | P.6 |
| 위 access 로 새 AI 연결 동의, 연결 해제 | 바로 | 다시 로그인해야 한다 | P.6 |
| Claude 의 MCP 호출 | 바로. 다음 호출부터 | 연결이 끊겨 다시 연결해야 한다 | P.6, §3.10 |
| Claude 의 연결 유지(refresh) | 바로. 다음 갱신부터 | 위와 같다 | P.6, §3.10 |
| 진행 중인 연결 | 바로. 핸드오프 소비, Grant 발급, code 교환 중 다음 단계부터 | 새로 로그인하고 다시 동의해야 한다 | P.6 |
| 옛 비밀번호로 진행 중이던 로그인 | 바로. 세션이 열리지 않는다 | 로그인 실패 | P.5 |
| 새 비밀번호 로그인 | 커밋 뒤 약 11초(잠정)부터 가능 | 그동안 로그인 버튼을 누를 수 없다 | P.2, P.5 |

Google 로 가입해 비밀번호가 없는 계정에는 바뀌는 것이 없다. 재설정 대신 Google 로그인을 안내한다(P.3).

### P.1 원칙 (MUST)

1. **메일함 소유를 확인한 요청만 비밀번호를 바꾼다.** 계정이 소유한, 인증을 마친 이메일로만 코드를 보낸다. 요청에서 받은 다른 주소로 보내지 않는다.
2. **재설정 전용 용도로 나눈다.** 가입 인증 코드, 연결 확인 코드(M.7)와 저장 행, 해시 접두, 횟수, 메일 문구를 따로 쓴다. 한 용도의 코드를 다른 용도에 쓸 수 없다.
3. **응답으로 계정을 알 수 없다.** 계정이 없거나, Google 전용이거나, 미인증이거나, 정지·탈퇴됐어도 응답의 상태 코드, 본문, 헤더, 시간이 구분되지 않아야 한다.
4. **비밀번호와 세션 무효를 함께 확정한다.** 비밀번호만 바뀌고 옛 세션이 살아 있는 중간 상태를 만들지 않는다.
5. **상태를 되살리지 않는다.** 재설정은 정지 해제, 이메일 인증, 이용 자격 부여를 하지 않는다.
6. **자동으로 로그인하지 않는다.** 새 비밀번호로 직접 로그인한다. 재설정 코드를 최근 로그인(M.3)의 증거로 쓰지 않는다.

### P.2 API 와 화면

둘 다 POST, JSON 이다. Origin 이 설정된 FE Origin 과 정확히 같아야 하고 `Cache-Control: no-store` 로 답한다. Bearer 와 쿠키는 쓰지 않는다.

| 경로 | 요청 | 성공 |
|---|---|---|
| `/api/v1/auth/dev-ai/password-reset/request` | `{email}` | 202 `{"status": "accepted"}` |
| `/api/v1/auth/dev-ai/password-reset/confirm` | `{email, code, newPassword}` | 200 `{"status": "password_changed", "loginAvailableAfter": <초>}` |

| 오류 | 때 |
|---|---|
| 400 `INVALID_REQUEST` | 이메일·코드·새 비밀번호의 형식 위반, 모르는 필드. 계정을 조회하기 전에 판정하고 코드 시도로 세지 않는다 |
| 403 `CSRF_INVALID` | Origin 불일치 |
| 403 `CODE_INVALID` | 틀림, 만료, 이미 씀, 횟수 초과, 계정 없음, 재설정할 수 없는 계정, 그 사이 상태 변경. 구분하지 않는다 |
| 429 | 주소별 제한. 계정과 무관하게 같은 기준이다 |
| 503 `temporarily_unavailable` | 요청한 계정과 무관한 사전 확인에서 저장소나 키 장애가 확인됨. 또는 코드가 맞은 뒤 저장에 실패함 |

- **계정별 단계만 실패할 때(MUST).** 요청은 202 로 답한다. 확인에서 코드가 맞는지 끝까지 확인하지 못하면 `CODE_INVALID` 로 답한다. 맞는 코드를 낸 뒤의 저장 실패만 503 이다. 특정 계정에서만 503 이 나지 않게 하기 위해서다. 원인은 고정 코드로만 로그에 남긴다.
- 재설정은 신규 가입을 닫아도 동작한다. 가입 스위치에 묶지 않는다(MUST NOT). 별도 기능 스위치를 두고 기본은 꺼짐이다. [제안 · 발효 전 · RPL-673] 별도 기능 스위치를 두지 않는다. Dev AI 인증이 켜져 있고 재설정 전용 설정(하루 메일 한도, 메일 대기 시간)이 올바르면 제공한다. 하루 메일 한도(P.4)가 없거나 재설정 전용 설정이 잘못되면 재설정 두 경로만 404 로 닫고, 로그인과 가입은 그대로 둔다(MUST).
- 새 비밀번호의 규칙은 가입과 같다. 확인을 두 번 입력받는 것은 화면이 맡는다.

화면은 네 단계다.

1. 로그인 화면의 "비밀번호를 잊으셨나요?"를 누른다.
2. 이메일을 입력한다. 결과와 관계없이 같은 안내를 보인다: "입력한 주소로 가입한 계정이 있으면 메일을 보냈어요. 몇 분 안에 오지 않으면 스팸함을 확인하거나 다른 가입 방법(Google)을 써 보세요. 가입할 때 이메일 인증을 마치지 않았다면 인증부터 마쳐 주세요."
3. 코드와 새 비밀번호를 한 화면에서 입력한다. 다시 보내기는 60초 뒤에 누를 수 있다. 이전 코드를 쓸 수 없다는 점을 알린다.
4. 완료를 알린다: "비밀번호를 바꿨어요. 모든 기기에서 로그아웃되고 연결한 AI도 끊었어요. 새 비밀번호로 로그인한 뒤 AI를 다시 연결해 주세요." 로그인 버튼은 `loginAvailableAfter` 가 지난 뒤 누를 수 있다.

화면은 이메일, 코드, 비밀번호를 주소나 브라우저 저장소에 넣지 않는다(MUST NOT).

### P.3 계정별 처리

아래 처리는 서버 안의 구분이다. 응답은 모두 같다.

| 계정 | 요청할 때 | 확인할 때 |
|---|---|---|
| 없음 | 메일 없음 | `CODE_INVALID` |
| 이메일·비밀번호, 인증 완료, `ACTIVE` | 코드 메일 | 코드가 맞으면 변경 |
| 위와 같으나 이용 자격이 회수됨 | 코드 메일 | 변경한다. 자격은 회수된 그대로여서 로그인은 계속 거부된다 |
| Google 전용(비밀번호 없음) | 코드 없이 "Google로 로그인하세요" 안내 메일 | `CODE_INVALID`. 비밀번호를 새로 만들지 않는다 |
| 이메일 미인증 | 메일 없음. 화면의 공통 안내가 인증을 권한다 | `CODE_INVALID`. 인증 완료로 처리하지 않는다 |
| 이메일 잠금을 다른 계정이 인수한 옛 계정 | 현재 잠금의 주인 기준으로만 처리 | 현재 주인 기준 |
| 정지 | 메일 없음 | `CODE_INVALID` |
| 탈퇴, 삭제 진행 중 | 메일 없음 | `CODE_INVALID` |
| 상태를 알 수 없음 | 메일 없음 | `CODE_INVALID` |

- Google 안내 메일에도 같은 발송 한도를 쓴다. 메일은 그 주소의 주인만 볼 수 있으므로 응답으로는 드러나지 않는다.
- 정지 계정의 이용자가 안내를 받지 못하는 것은 알려진 한계다. 고객 지원으로 안내한다.

**시간이 구분되지 않게 하는 방법(MUST).**
- 모든 결과에 같은 최소 응답 시간을 적용한다. §3.10.a 의 방식을 재사용한다.
- 메일 호출의 최대 대기 시간은 최소 응답 시간보다 짧아야 한다. 넘으면 끊고 고정 코드로 기록한다. 이 관계를 지키지 못하는 설정이면 시작을 거부한다.
- 새 비밀번호의 해시 계산은 코드가 맞는지, 계정이 있는지와 관계없이 형식 검사를 통과한 모든 확인 요청에서 한다.
- 계정이 없는 이메일도 이메일 색인별 횟수를 같은 방식으로 센다.
- DEV 에서 P.3 의 군별로 30회 이상 재고 중앙값과 p95 를 비교한다. 분포가 갈리거나 재지 않았으면 켜지 않는다. 다른 활성화 조건은 P.10 에 있다.

### P.4 코드와 제한

| 항목 | 값 | 규칙 |
|---|---|---|
| 코드 | 숫자 6자리 | 안전한 난수. 원문은 저장하지 않고 재설정 전용 접두를 넣은 HMAC 만 저장한다. accountId 와 이메일 색인에 묶는다 |
| 유효 시간 | 10분 | 저장된 시각으로만 판정한다. `ttl` 은 정리에만 쓴다 |
| 코드별 시도 | 5회 | 비교 전에 조건부로 횟수를 올린다. 올리지 못하면 비교하지 않는다 |
| 이메일별 시도 | 24시간에 20회 | 재발송하거나 계정이 바뀌어도 이어 센다. 가입 인증의 횟수와 따로 센다 |
| 이메일별 발송 | 60초 간격, 24시간에 5통 | 코드 메일과 Google 안내 메일을 함께 센다. 가입 메일 한도와 따로 센다 |
| 주소별 제한 | 요청 10분에 5회, 확인 1분에 20회 | 기존 주소별 제한을 재사용하고 전용 묶음을 쓴다 |
| 전체 메일 한도 | 하루 상한을 설정으로 둔다(값 미정) | 재설정 메일이 가입과 연결 메일을 막지 않도록 몫을 나눈다. 넘으면 보내지 않고 202 로 답하며 운영자에게 알린다 |

- **재발송(MUST).** 새 코드를 저장하는 순간 이전 코드는 무효다. 코드별 시도 횟수는 이어 센다. 상한에 닿은 코드는 원래 만료 시각까지 재발송으로 풀리지 않는다. 발송 한도에 닿으면 기존 코드를 건드리지 않는다.
- 이메일별 횟수 기록에는 세는 기간의 끝 이후로 `ttl` 을 둔다(MUST). 기간 안의 판정은 저장된 시각으로 하고 `ttl` 은 정리에만 쓴다.
- **순서(MUST).** 발송 한도 예약 → 코드 저장 → 메일. 메일이 실패해도 예약을 되돌리지 않는다.
- **한 번만(MUST).** 성공한 코드는 비밀번호 변경과 같은 트랜잭션에서 소비한다.
- 다른 사람이 이메일을 알고 한도를 모두 쓰면 그날은 재설정을 못 할 수 있다. 알려진 한계다. 기존 비밀번호로 하는 로그인에는 영향이 없다.
- 전체 메일 한도가 차면 그날 모든 이용자의 재설정 메일이 멈춘다. 화면으로는 알 수 없으므로 한도의 80% 와 100% 에서 운영자에게 알린다. 알려진 한계다.

### P.5 비밀번호 변경의 확정

**트랜잭션(MUST).** 아래를 `TransactWriteItems` 1회로 쓴다. 하나라도 조건이 어긋나면 아무것도 바뀌지 않는다.

| 번호 | 쓰기 | 조건 |
|---|---|---|
| 1 | 재설정 코드 소비 | 미소비, 만료 전, 해시 일치, 시도 횟수 이내 |
| 2 | 비밀번호 해시 교체, 자격증명 버전 +1, 변경 시각 | 자격증명 행이 있고 버전이 읽은 값과 같음 |
| 3 | 계정 상태 행의 `revokedAfter` 와 `mcpRevokedAfter` 를 올리고 `version` +1 | `accountStatus = ACTIVE`, §17.2.a 의 `version`·마커 조건 |
| 4 | 이메일 잠금 확인 | 주인이 이 계정이고 `verifiedAt` 이 있음 |
| 5 | 로그인 실패 횟수와 잠금을 0 으로 | 이 계정의 행 |
| 6 | 감사 기록 | 새 행 |

- 두 마커의 값은 §3.5 와 같이 `현재 시각 + O-2` 이고 낮아지지 않는다. `accountStatus` 와 `devAiAccess` 는 바꾸지 않는다.
- 그래서 비밀번호가 바뀌는 순간 옛 refresh 는 모두 거부된다. 기기별 refresh 기록은 그 뒤에 정리하며, 정리가 실패해도 거부는 유지된다.
- 마커가 O-2 만큼 앞서므로 바로 만든 새 세션도 그 시간에는 거부된다. `loginAvailableAfter` 는 이 시간에 여유를 더한 값이다(잠정 11초). 계산은 O-2 10초 + 1초다. 비교를 초 단위로 하고 같은 초는 거부하므로 1초가 더 필요하다. 서버마다 시계가 조금 달라도 재설정 직전에 나간 세션이 살아남지 않게 하려는 대기다. 메일 전송이나 서버 처리 속도와는 관계없다.
- `revokedAfter` 는 계정 전체의 Snapshot 토큰도 무효로 한다. 다른 제품을 함께 쓰는 계정이 생기면 그 제품의 Snapshot 이용도 끊긴다. 의도한 범위이며 화면과 메일 문구는 그때 다시 정한다.
- **옛 비밀번호 로그인과의 경쟁(MUST).** 비밀번호 로그인은 세션을 여는 트랜잭션에서 자격증명 버전이 비밀번호를 확인할 때 읽은 값과 같은지 확인한다. 다르면 로그인을 거부한다. 재설정 직전에 확인한 옛 비밀번호로 재설정 뒤에 세션이 열리지 않는다. 버전이 없는 기존 자격증명은 0 으로 본다.
- **로그인 잠금 초기화.** 메일함 소유를 확인했고 비밀번호가 새것이므로 초기화한다. 하지 않으면 재설정한 이용자가 남은 잠금 때문에 바로 로그인하지 못한다.

**중간 실패와 재시도.**

| 상황 | 결과 |
|---|---|
| 트랜잭션이 조건에서 실패 | 변경 없음. `CODE_INVALID` |
| 버전이나 마커만 경합 | 다시 읽어 조건을 새로 확인하고 정해진 횟수만 다시 시도한다. 계속 지면 503, 코드는 소비되지 않음 |
| 코드가 맞은 뒤 저장소 장애 | 503. 같은 코드로 다시 시도할 수 있다. 시도 횟수는 되돌리지 않는다 |
| 코드가 맞는지 확인하기 전의 계정별 실패 | `CODE_INVALID`. 코드를 맞은 것으로 처리하지 않는다 |
| 커밋됐지만 응답을 잃음 | 다시 보내면 `CODE_INVALID`. 화면은 새 비밀번호로 로그인해 보도록 안내한다 |
| 커밋 뒤 refresh 기록 정리나 완료 메일 실패 | 비밀번호 변경을 되돌리지 않는다. 고정 코드만 남긴다 |

### P.6 외부 AI 연결

| 안 | 내용 | 결과 |
|---|---|---|
| **추천: 함께 끊음** | `mcpRevokedAfter` 를 올려 모든 연결을 무효로 한다 | 비밀번호를 아는 다른 사람이 만든 연결까지 한 번에 막는다. 단순히 잊은 이용자도 AI 를 다시 연결해야 한다 |
| 유지함 | 웹 세션만 끊는다 | 편하다. 비밀번호를 바꿨는데도 원하지 않은 연결이 최대 90일 남을 수 있다 |
| 이용자가 고름 | 확인 화면에서 유지 여부를 묻는다 | 이용자가 어떤 연결이 있는지 모르면 고르기 어렵다. 연결 목록 화면이 생긴 뒤 다시 검토한다 |

- 끊긴 연결은 되살리지 않는다. 새 로그인과 새 동의로만 다시 연결한다.
- 이 무효 처리는 이용자의 연결 해제(§10.2.b)와 다르다. `Consent#`, `GrantHistory#`, Grant 를 지우거나 해제 완료 표시를 만들지 않는다(MUST NOT). DEC-183 의 판정은 바뀌지 않는다.
- **진행 중이던 연결(MUST).** 각 단계는 아래 시각이 `mcpRevokedAfter` 보다 뒤일 때만 허용한다. 같으면 거부한다.
  - 핸드오프 소비: 핸드오프의 `consentedAt`. 상태와 자격 확인에 더한다. 거부하면 동의 기록과 AS 세션을 만들지 않는다.
  - Grant 발급(S3): 결합된 `consentedAt`. 상태 행의 조건 확인을 발급과 같은 트랜잭션에 넣는다. 읽은 뒤 마커가 올라가도 발급되지 않는다.
  - code 교환, AS 세션 재개, refresh, access: §3.10 의 기존 비교를 그대로 쓴다.
  - 연결 요청 자체의 생성 시각은 비교하지 않는다. 재설정 뒤 새 로그인과 새 동의를 거치면 같은 요청으로 이어갈 수 있다.
- **발급 시각 확인(MUST).** Dev AI Access 를 받는 모든 경로는 토큰의 `iat` 을 상태 행의 폐기 마커와 비교한다. 상태 행은 ConsistentRead 로 읽고, 행이 없으면 거부하며, 읽지 못하면 503 이다.

| Dev AI Access 를 받는 경로 | 상태와 자격 | `iat` 비교. 이하이면 거부 |
|---|---|---|
| 동의 토큰 발급 `consent/token`, 동의 확정 `consent/confirm` | `ACTIVE`, `GRANTED` | `revokedAfter`, `mcpRevokedAfter` |
| 연결 확인 코드 `consent/email-code/request`, `consent/email-code/confirm`(M.7.4) | `ACTIVE`, `GRANTED` | `revokedAfter`, `mcpRevokedAfter` |
| 연결 해제 `disconnect/handoff` | `ACTIVE` | `revokedAfter` |
| 개인 문서 허브의 웹 API 전체(RPL-633). **구현 후보, 기본 꺼짐, 활성화 전 · 발효 전** | `ACTIVE`, `GRANTED`, 미완료 회수 표식 없음 | `revokedAfter`, `mcpRevokedAfter` |

  - 개인 문서 허브(발효 전): 허브는 요청마다 Identity 의 전용 확인을 부르고 결과를 저장하지 않는다. Identity 는 토큰의 서명, 발급자, 대상, 만료를 확인한 뒤 위 표의 조건을 확인한다. 토큰이 유효하지 않거나 `iat` 이 마커 이하이면 401 `UNAUTHENTICATED`, 상태·자격·회수 조건에 맞지 않으면 403 `DEV_AI_NOT_GRANTED` 다. 서명 키나 저장소를 읽지 못하거나, 확인 호출이 실패하거나, 확인이 꺼져 있으면 503 이며 통과시키지 않는다. 근거는 platform-services PR 181 `09663e4fe102a98a7df4c5be3356b752832932a2`(검토 중)이다. 문서 허브의 규칙은 [document-hub-contract.md](./document-hub-contract.md)(Proposed)를 따른다.
  - 연결 해제에서 `mcpRevokedAfter` 를 비교하지 않는 이유: 자격이 회수된 이용자도 자기 연결을 끊을 수 있어야 한다. 자격 회수는 `mcpRevokedAfter` 만 올린다.
  - 거부 응답은 401 `UNAUTHENTICATED` 이며 이유를 구분하지 않는다. 화면은 새로 로그인하게 한다. 이 확인은 이메일과 Google 로그인에 똑같이 적용하며 M.7.6 의 "이메일 사용자의 해제 절차는 바꾸지 않는다"보다 우선한다.
  - 이 밖에 Dev AI Access 만으로 계정 정보를 보거나 바꾸는 경로는 두지 않았다. 이메일, 비밀번호, 탈퇴처럼 계정 정보를 다루는 경로를 새로 만들면 이 표에 더하고 같은 확인을 넣는다(MUST).

**이미 발급된 access.** 웹의 access 는 서버가 기기마다 바로 회수하지 않는다. 비밀번호를 바꿔도 이미 발급된 access 는 자기 만료(최대 30분)까지 남을 수 있다. 새로 갱신하거나, 새 AI 를 연결하거나, 연결을 해제하는 데는 쓸 수 없다. 화면과 메일에서 "모든 접근이 즉시 끝난다"고 말하지 않는다(MUST NOT). 외부 AI 의 access 는 요청마다 마커를 확인하므로 다음 호출부터 거부된다.

### P.7 메일 문구 (초안)

| 메일 | 제목 | 본문 |
|---|---|---|
| 코드 | [Dev AI] 비밀번호 재설정 코드 | [개정 RPL-673 · 발효 전 · 시점: 로그인 화면 뒤, 가입 화면 앞] 비밀번호 재설정 코드는 123456 이에요. 10분 동안 쓸 수 있어요. 새 코드를 받으면 이전 코드는 쓸 수 없어요. 직접 요청하지 않았다면 이 메일을 무시하세요. 비밀번호는 바뀌지 않아요. 직접 정한 아이디 이용자에게만 첫 줄에 "로그인 아이디는 (아이디)예요."를 쓴다. 이메일로 가입한 계정에는 아이디 줄을 쓰지 않는다. 로그인은 가입한 이메일로 하세요. Dev AI 는 코드를 물어보지 않아요. [이전 문구(발효 전까지 유지): 로그인 아이디는 (아이디)예요. 비밀번호 재설정 코드는 123456 이에요. 10분 동안 쓸 수 있어요. 새 코드를 받으면 이전 코드는 쓸 수 없어요. 직접 요청하지 않았다면 이 메일을 무시하세요. 비밀번호는 바뀌지 않아요. Dev AI 는 코드를 물어보지 않아요.] |
| Google 안내 | [Dev AI] 로그인 방법 안내 | 이 이메일은 Google 로 가입했어요. 비밀번호 없이 "Google로 계속"을 눌러 로그인하세요. 직접 요청하지 않았다면 이 메일을 무시하세요. |
| 완료 | [Dev AI] 비밀번호가 바뀌었어요 | 비밀번호가 바뀌었어요(변경 시각). 모든 기기에서 로그아웃되고 연결한 AI도 끊었어요. 이미 열려 있던 화면은 최대 30분 동안 보일 수 있어요. 직접 바꾸지 않았다면 바로 비밀번호를 다시 재설정하고 고객 지원에 알려 주세요. |

- 코드를 제목에 넣지 않는다. 바로 바뀌는 링크, 요청에서 받은 값, IP, 비밀번호를 넣지 않는다(MUST NOT). [개정 RPL-673 · 발효 전 · 배포 순서 3단계부터] 서버가 만든 아이디는 어느 메일에도 적지 않는다(MUST NOT). 직접 정한 아이디 이용자의 재설정 메일에는 아이디 줄을 유지한다(§3.10.b, 2026-12-29 Owner 결정). 이메일로 가입한 계정은 아이디를 정한 적이 없으므로 아이디를 알릴 이유가 없고, 메일이 유출될 때 아이디와 코드가 함께 드러나는 것을 막는다(§3.10.b). 별도의 아이디 찾기 기능은 만들지 않는다. 이 변경은 가입 화면 변경보다 먼저 배포한다.
- 완료 메일은 발송 한도 때문에 막히지 않아야 한다. 성공한 변경마다 한 통이다.

### P.8 감사 기록

| 사건 | 때 | 기록 실패 때 |
|---|---|---|
| DEV_AI_PASSWORD_RESET_REQUESTED | 재설정할 수 있는 계정에 코드를 보냈을 때 | 고정 코드만 앱 로그에 남긴다 |
| DEV_AI_PASSWORD_RESET_LOCKED | 코드별 시도 상한에 닿았을 때 | 거부는 그대로, 고정 코드만 앱 로그에 남긴다 |
| DEV_AI_PASSWORD_CHANGED | 변경 트랜잭션 안 | 변경도 실패 |

- 필드는 사건, accountId(키), 서버 시각, 결과, 고정 사유 코드만 쓴다.
- 이메일과 그 해시, 로그인 아이디, 코드와 그 해시, 비밀번호와 그 해시, 토큰, IP 는 남기지 않는다(MUST NOT). 요청 본문을 로그에 남기지 않는다.
- 계정이 없거나 대상이 아닌 요청은 감사 행을 만들지 않는다. 로그로도 이유를 구분하지 않는다.
- 보존 기간은 개인정보 보존 정책을 따른다(미정).

### P.9 발효로 바꾼 문장 (이력)

2026-12-23 발효 승인에 따라 본문에 적용했다. "이전" 문장은 이력이며 규범이 아니다. 규범은 본문이다.

| 위치 | 이전 | 적용한 내용 |
|---|---|---|
| §3.5 마커 기록 | "`mcpRevokedAfter` 는 차단 전이와 Dev AI 자격 회수·재조정의 차단 방향(§3.10)에서만 기록한다." | "`mcpRevokedAfter` 는 차단 전이, Dev AI 자격 회수·재조정의 차단 방향(§3.10), Dev AI 비밀번호 재설정(부록 P)에서만 기록한다." |
| §3.10 마커 표 MCP | "계정 차단(§3.5), Dev AI 자격 회수(이 절)" | 비밀번호 재설정(부록 P)을 더한다 |
| §3.10 마커 표 Snapshot | "로그아웃(§8.2), 계정 차단(§3.5)" | 비밀번호 재설정(부록 P)을 더한다 |
| §3.10 발급 조건 | "**발급 조건(MUST).** `accountStatus = ACTIVE`, `devAiAccess = GRANTED`" | 유지하고 더한다. "비밀번호 로그인은 세션을 여는 트랜잭션에서 자격증명 버전이 확인 때 읽은 값과 같아야 한다." |
| §3.10 핸드오프 소비 | "(상태·자격만 확인. 핸드오프는 60초 1회용)" | "핸드오프의 `consentedAt`. 상태·자격도 확인한다. 핸드오프는 60초 1회용이다" |
| §10.2 4단계 | "`account_status` 와 `devAiAccess`(§3.10)를 다시 확인한다. 하나라도 실패하면 AS 세션을 만들지 않는다." | "`account_status`, `devAiAccess`(§3.10), `consentedAt > mcpRevokedAfter` 를 같은 ConsistentRead 로 다시 확인한다. 하나라도 실패하면 동의 기록과 AS 세션을 만들지 않는다(MUST)." |
| §10.2.a S3 | "grant 생성 TransactWriteItems 에 Consent `ConditionCheck`: `consentedAt` 존재, `consentedAt > :now − 8h`" | 유지하고 더한다. "같은 트랜잭션에서 상태 행의 `mcpRevokedAfter` 가 없거나 `:boundAt` 보다 작은지 확인한다." |
| §17.3 OAuth Lambda, account-status | "`GetItem`(ConsistentRead, `/authorize`·code 교환·AS 세션 확인 §10.2, §3.7, `devAiAccess` 판정 §3.10)" | 유지하고 `ConditionCheckItem` 을 더한다. Grant 발급 트랜잭션에서 `mcpRevokedAfter` 를 확인하는 데만 쓴다. 쓰기 금지는 유지한다 |
| §3.10.a 로그인 잠금 | "10회·15분(900초) 잠금 유지." | 유지하고 더한다. "재설정에 성공하면 그 계정의 횟수와 잠금을 0 으로 한다." |
| §8.2 기록 시점 | "MUST 기록(§3.5 차단 1단계에 포함)" | 유지하고 표에 한 행을 더한다. "Dev AI 비밀번호 재설정: MUST 기록(부록 P.5)" |
| §17.2.a 단조성 | "상태 전이(차단·해제)의 쓰기 절차:" | "상태 전이(차단·해제)와 비밀번호 재설정의 쓰기 절차:" 재설정은 상태 값을 바꾸지 않으며, 상태 행 갱신은 트랜잭션의 한 항목이다 |
| M.3 순서 | "Bearer 인증 → 계정 상태와 이용 자격 → 최근 로그인 → 동의 토큰 발급 또는 소비." | "Bearer 인증 → 계정 상태, 이용 자격, `revokedAfter` → 최근 로그인 → 동의 토큰 발급 또는 소비." |
| 부록 J 공개 경로 | "`/api/v1/auth/dev-ai/session/refresh`" | 유지하고 P.2 의 두 경로를 공개 경로, CORS, 주소별 제한 목록에 더한다. credentials 는 허용하지 않는다 |

### P.10 활성화 조건과 시험 목록 (전부 NOT_RUN)

- **배포 순서(MUST).** (0) OAuth Lambda 의 account-status `ConditionCheckItem` 권한이 실제 환경에 적용됐는지 확인한다. 적용 전에는 (1)로 넘어가지 않는다. 권한 변경이 필요하면 별도 승인이다. (1) OAuth 서버의 핸드오프 소비와 Grant 발급 비교(P.6) (2) Identity 서버의 자격증명 버전 확인(P.5)과 Dev AI Access 를 받는 모든 경로의 `iat` 확인(P.6) (3) 재설정 서버 기능(꺼진 상태) (4) 화면. 앞 단계가 실제 배포 버전에서 확인되기 전에는 재설정을 켜지 않는다.
- **켜는 조건(MUST).** P-T4 와 P-T14–P-T21, P-T24 를 포함한 자동 시험을 모두 통과하고, P-T1, P-T18, P-T19, P-T32 를 실제 환경에서 확인한다.
- **되돌리기.** 재설정 기능을 먼저 끈다. 이미 바뀐 비밀번호와 올라간 마커는 되돌리지 않는다. 추가한 비교는 재설정이 꺼지기 전에 빼지 않는다.
- **[제안 · 발효 전 · RPL-673] 여는 방법과 닫는 방법.** 별도 기능 스위치가 없으므로 위의 "꺼진 상태"는 하루 메일 한도를 비운 상태로 읽는다. 앞 단계와 켜는 조건을 확인한 뒤 한도를 정해 연다(MUST). 재설정만 닫을 때는 한도를 비운다. 한도 설정이 적용된 서버에서 두 경로가 404 이고 기존 로그인이 정상인지 확인한다(MUST). 한도를 비운 상태에서 이전 서버 버전을 현재 설정으로 다시 게시하기 전에는, 한도를 유효한 값으로 되돌리거나 이전 버전의 재설정 스위치를 끈다(MUST). 그러지 않으면 이전 버전이 기동하지 않아 로그인도 멈춘다.

| 번호 | 조건 | 기대 |
|---|---|---|
| P-T1 | 정상 계정이 코드로 새 비밀번호를 정함 | 새 비밀번호 로그인 성공, 옛 비밀번호 실패 |
| P-T2 | P.3 의 모든 계정 종류로 요청 | 상태 코드, 본문, 헤더가 같음 |
| P-T3 | P.3 의 모든 계정 종류로 확인 | 정상 계정의 맞는 코드만 성공. 나머지는 같은 403 |
| P-T4 | P-T2, P-T3 을 군마다 30회 이상 | 시간 분포가 갈리지 않음 |
| P-T5 | 메일 서비스가 느림, 실패, 응답 없음(각각) | 응답과 시간이 계정 없음과 같음 |
| P-T6 | 가입 인증 코드, 연결 확인 코드를 재설정에 사용. 반대도 확인 | 모두 거부 |
| P-T7 | 만료 직전과 직후 | 직전 허용, 직후 거부 |
| P-T8 | 틀린 코드 5회 뒤 맞는 코드, 이어서 재발송 | 거부. 원래 만료 전에는 재발송으로 풀리지 않음 |
| P-T9 | 재발송과 재가입을 섞어 이메일별 시도 20회 | 21번째부터 거부 |
| P-T10 | 재발송 뒤 이전 코드 | 거부 |
| P-T11 | 60초 안의 재요청, 하루 6통째, 전체 메일 한도 초과(각각) | 202. 메일 없음. 기존 코드 유지 |
| P-T12 | 재설정 한도를 모두 씀 | 가입 인증 메일은 정상 |
| P-T13 | 같은 코드로 동시에 두 번 확인 | 하나만 성공 |
| P-T14 | 여러 기기에 로그인한 상태에서 재설정 | 모든 옛 refresh 거부 |
| P-T15 | 옛 비밀번호 확인과 세션 열기 사이에 재설정 | 옛 로그인의 세션이 열리지 않음 |
| P-T16 | refresh 갱신과 재설정을 동시에 실행 | 재설정 뒤에는 어느 쪽의 refresh 도 쓸 수 없음 |
| P-T17 | 재설정 전에 발급된 access | 만료(최대 30분) 전 웹 동작을 기록. P.6 표의 모든 경로는 거부 |
| P-T18 | 연결된 AI 가 있는 상태에서 재설정 | 다음 MCP 호출과 갱신이 거부. 새 로그인과 새 동의로 재연결 성공 |
| P-T19a | 동의로 핸드오프를 만든 뒤 재설정, O-2 가 지난 뒤 60초 안에 소비 | 거부. 동의 기록과 AS 세션 없음 |
| P-T19b | 핸드오프 소비 뒤, Grant 발급 전에 재설정 | Grant 와 code 없음 |
| P-T19c | code 발급 뒤, 교환 전에 재설정 | 교환 거부 |
| P-T19d | Grant 발급과 재설정을 동시에 실행 | 재설정 뒤에는 어느 순서로도 연결을 쓸 수 없음 |
| P-T19e | `consentedAt` 이 `mcpRevokedAfter` 와 같음, 1초 뒤(각각) | 같으면 거부, 뒤면 허용 |
| P-T19f | 재설정 뒤 새 로그인과 새 동의 | 연결 성공 |
| P-T20 | 재설정 뒤 연결 해제와 백링크 점검(회귀) | DEC-183 의 판정과 같음 |
| P-T21 | 재설정과 정지, 탈퇴, 자격 회수를 각각 동시에 실행 | 정지·탈퇴·회수의 결과가 유지됨 |
| P-T22 | 이용 자격이 회수된 계정의 재설정 | 비밀번호는 바뀌나 로그인은 계속 거부 |
| P-T23 | 로그인 잠금 중 재설정 | 새 비밀번호로 로그인 가능 |
| P-T24 | 트랜잭션의 각 항목 실패, 감사 쓰기 실패 | 비밀번호, 마커, 코드가 모두 그대로 |
| P-T25 | 커밋 뒤 응답 유실, refresh 기록 정리 실패, 완료 메일 실패(각각) | 변경 유지. 옛 세션은 계속 거부 |
| P-T26 | `loginAvailableAfter` 직전과 직후의 로그인 | 직후에는 로그인과 갱신이 정상 |
| P-T27 | 새 비밀번호가 규칙에 맞지 않음 | 400. 코드 시도 횟수 그대로 |
| P-T28 | 신규 가입을 닫음 | 재설정은 정상 |
| P-T29 | 다른 Origin, Origin 없음 | 403. 메일 없음 |
| P-T30 | 응답, 로그, 감사, 메일 | 금지 항목 없음 |
| P-T31 | 자격증명 버전이 없는 기존 계정 | 기존 로그인과 재설정 모두 정상 |
| P-T32 | 실제 메일로 전체 흐름 | 도착 시간을 기록하고 10분 안에 완료 |
| P-T33 | 특정 계정의 단계만 실패: 요청, 코드 비교 전, 맞는 코드의 저장(각각) | 202, `CODE_INVALID`, 503 |
| P-T34 | 전체 메일 한도의 80%, 100% | 응답은 같고 운영자에게 알림 |
| P-T35 | OAuth Lambda 역할로 account-status 의 조건 확인과 쓰기 시도(각각) | 조건 확인은 허용, 쓰기는 거부 |
| P-T36 | P.6 표의 경로마다 `iat` 이 비교할 마커보다 1초 앞, 같음, 1초 뒤(각각) | 앞과 같음은 401, 뒤는 기존 규칙대로 |
| P-T37 | 자격만 회수된 계정의 유효한 access 로 연결 해제 | 허용. 연결 동의는 거부 |
| P-T38 | P.6 표의 경로마다 상태 행 없음, 읽기 실패(각각) | 거부, 503 |

### P.11 알려진 한계와 정해지지 않은 것

- **메일함을 빼앗기면 막지 못한다.** 메일함에 들어갈 수 있는 사람은 비밀번호를 바꿀 수 있고, 완료 메일도 같은 메일함으로 간다. 이 방식의 보호 수준은 메일함의 보호 수준을 넘지 않는다.

- 전체 메일 한도의 값과 메일 서비스의 현재 한도(UNKNOWN)
- 해제 핸드오프를 만든 직후 재설정하면 그 핸드오프는 만료(최대 60초)까지 남는다. 그 계정의 연결을 끊는 데만 쓸 수 있다
- 제한 값과 메일 문구의 최종 확정
- 정지된 이용자에게 보낼 안내
- 두 갈래(비밀번호와 Google)를 함께 가진 계정. 계정 연결 기능이 생기면 다시 정한다

---

## 부록 S. V0.1 을 여는 조건 — 최소 Gate (RPL-557·RPL-446, `main` 병합 때 승인·발효)

> **상태.** DEV Open Beta 는 모든 시험을 미리 끝내지 않고 실제 DEV 에 배포해 확인한다(2026-12-23 Owner 결정, Main 세션 전달). 이 부록은 그에 맞춰 여는 순서와 증거를 정한다. Owner 가 `main` 에 병합하면 결정 1~5 의 승인과 발효가 함께 된다. 병합 전에는 효력이 없다. 다르게 정하면 병합하지 않고 먼저 고친다. 결정 기록은 DEC-197 이다.
>
> | 결정 | 내용 |
> |---|---|
> | 1 | 여는 조건을 S.3 의 "켜기 전"과 "켠 직후"로 줄인다. 기존 시험 목록은 배포 커밋의 자동 시험으로 갈음한다. Snapshot 의 조건은 Snapshot 을 켜기 전으로 옮긴다(S.2) |
> | 2 | P1·P2 의 잔여 위험을 V0.1 에만 수용한다. 강제 상한의 확인이 조건이고, 실측은 켠 뒤 1일과 7일에 한다(S.4). **실측 증거까지 확인한 뒤 수용한다는 같은 날 앞선 Owner 결정을 바꾼다** |
> | 3 | 지정 시험 계정은 공개 전에 실제 Claude 로 연결해 시험한다(S.5) |
> | 4 | 비밀번호 재설정의 실제 확인은 켠 직후에, 응답 시간 측정은 켠 뒤 7일 안에 한다 |
> | 5 | 복원 연습을 켠 뒤 30일 안에 한다(S.3) |
>
> **결정 6. Google — 새 Owner 결정 필요.** `main` 병합만으로는 승인되지 않는다. 추천: Google 을 전체 공개와 함께 켜고, 켠 직후 Owner 의 Google 계정으로 확인하고, 실패하면 끈다. 이것은 "서버가 지정 계정만 미리 허용하는 제한 없이는 Google 을 시험하지 않는다"는 같은 날 앞선 Owner 결정을 바꾼다. Owner 가 결정 6 을 따로 승인한 기록이 남기 전에는 Google 을 켜지 않고 이메일과 Claude 를 먼저 연다. 공개 전에 알리지 않고 켜 두는 단계는 없다.
>
> **이 병합으로 승인되지 않는 것.** 결정 6, 시험 환경의 생성과 시험 시작, 배포, AWS 적용, 기능 활성화, 공개 가입, 계정 삭제. 각각 별도 Owner 승인이다.

### S.1 원칙

- **여기서 바꾸는 것은 여는 순서와 증거뿐이다.** 서버의 동작 규칙과 배포 순서 규칙(P.10, O.9, M.7.6)은 그대로다.
- **절대 약화하지 않는 것(MUST).** 매 요청의 토큰과 계정 상태 확인, PKCE, 이메일이 같다는 이유로 계정을 자동으로 잇지 않는 것, 명시적 동의, 폐기한 토큰의 거부, 비밀값 보호.
- **허용하지 않는 결과.** 인증 우회, 타인 계정 접근, 개인정보·토큰 유출, 복구할 수 없는 데이터 손실. 하나라도 확인되면 해당 기능을 바로 끄고 Owner 에게 알린다. 일시적인 기능 오류, 화면 결함, 중단, 재배포는 감수한다.
- 켜지 않는 기능의 조건은 없어지지 않는다. 그 기능을 켜기 전에 확인한다. L-5 와 재조정 실행 시험은 Cutover 전, 계정 삭제의 조건은 부록 N, 재동의 강제의 조건은 O.8·O.9 를 따른다.

### S.2 Snapshot 토큰

V0.1 에는 Snapshot 토큰을 발급하거나 받는 코드가 없다(platform-services `03ed85d88048fee5a47c0d1a85e39b64d737fea1`, oh-my-ai `9b3de30659d0bbcbf6c54733a892047df4bd8228`, platform-infra `8af5d85c6fb1324bf82260b366648bb331bf4d37`, 코드 읽기). 그래서 G-1~G-4, T5, T16~T20, T30, T31, T60 과 T27 의 Snapshot 부분은 **Snapshot 코드나 함수를 배포하기 전에** 모두 닫는다(MUST). §13.4 의 MUST 와 O-3, O-15 는 그대로다. 배포할 커밋에 Snapshot 코드가 있으면 이 배치를 쓰지 않는다.

### S.3 여는 조건

**켜기 전 — 모두 확인한다(MUST)**

| 번호 | 확인 |
|---|---|
| 1 | 배포할 커밋의 기존 자동 시험, CI, 독립 검수가 PASS. 기존 시험 목록(T1~T68, L, O, P, M)과 P3·P4 는 이 한 줄로 갈음하고, 아래에 적은 것만 실제로 확인한다 |
| 2 | 배포본에서 거부 확인: 토큰 없음과 잘못된 토큰의 MCP 요청, 없는 계정, 다른 Origin. 배포된 역할의 권한 범위(G-5). 요청 횟수 제한의 429(RPL-450) |
| 3 | 폐기 재처리(M-20)의 배포와 실제 예약 실행. 순서는 서버를 스위치 끈 채 배포 → 색인·권한·예약을 한 번에 적용 → 스위치 켜기 |
| 4 | 공개 가입을 닫은 채 지정 시험 계정 2개로 이어서 확인(S.5): 메일 인증과 로그인 → Claude 연결과 도구 호출 → 연결 해제 → 이전 access 와 refresh 의 거부 → 한 계정의 연결과 해제가 다른 계정에 영향 없음 → 자격 회수와 정지 뒤의 거부. 연결이 있는 상태에서 백링크 점검 PASS |
| 5 | 약관과 처리방침의 시행일 공개, 비상 닫기 명령과 되돌릴 이전 버전의 준비, 시점 복구가 켜져 있음 |
| 6 | P1·P2 의 강제 상한이 배포본에서 확인됨(S.4) |
| 7 | Owner 의 공개 승인 |

**켠 직후 — 같은 날 실제 DEV 에서 확인한다(MUST)**

| 대상 | 확인 |
|---|---|
| 이메일 | 새 계정으로 가입, 메일 인증, 로그인, Claude 연결, 도구 호출, 연결 해제 |
| 비밀번호 재설정 | 재설정, 재설정 뒤 이전 토큰의 거부, 새 로그인과 재연결 |
| Google(결정 6 이 승인된 경우만) | Owner 의 Google 계정으로 가입, 로그인, 연결, 해제와 권한 회수(M.7.6) |

실패하면 그 기능을 바로 끄고 Owner 에게 알린다. 가입을 닫아도 이미 보낸 인증 코드는 수명 안에서 쓸 수 있으므로, 수명이 지난 뒤 새 계정을 확인한다.

**켠 뒤**

| 기한 | 할 일 | 넘거나 실패하면 |
|---|---|---|
| 1일, 7일 | 서버 사이 시각 차이와 저장 지연의 실측(S.4) | 새 연결 동의를 끄고 Owner 에게 알린다 |
| 7일 안 | 응답 시간 측정. 가입, 인증, 로그인, 재설정에서 계정이 있는지 추정할 수 있는 차이가 없는지 군마다 30회 이상 잰다(§3.10.a, P.3) | 그 기능을 조정하거나 끈다 |
| 30일 안 | 복원 연습(T64, T66). 준비 상태(2026-12-23): 핵심 표 4개의 시점 복구 35일과 삭제 방지는 켜져 있다. 실제 복원은 NOT_RUN, 복구에 걸리는 시간은 UNKNOWN, 저장된 데이터는 적다 | Owner 에게 알린다 |

**복원 절차가 끝나기 전에는 로그인과 MCP 를 열지 않는다(MUST, §3.6, N.5).** 연습을 미뤄도 이 규칙은 그대로다.

### S.4 P1·P2: 강제 상한과 남는 위험

P1 과 P2 는 PASS 로 적지 않는다. 아래 강제 상한이 배포본에서 모두 확인됐을 때만 결정 2 의 수용이 효력을 갖는다. 하나라도 없으면 기존 차단이 그대로다.

- **강제 상한:** 함수 제한 시간이 `W_write` 후보(1,200초) 이하다. 동의 쓰기는 자동으로 재시도하지 않는다. 시계 역행, 한 요청 안의 불연속, 판독 실패는 거부하고, 쓰기 직전에 동의의 나이를 다시 확인한다.
- **수용하는 위험:** 서버 사이 시계가 10초 넘게 어긋나거나, 시각 차이와 기록 지연의 합이 5초를 넘으면 폐기 직전의 로그인이나 동의가 잠시 폐기 뒤의 것으로 보일 수 있다. 늦게 저장된 옛 동의가 해제 뒤 다시 생길 수 있다. 앞으로도 넘지 않는다는 것은 증명할 수 없다.
- **그래도 막히는 것:** 계정 정지, 자격 회수, Grant 폐기는 시계와 무관하게 거부한다. 새 연결은 매번 새 로그인과 명시적 동의를 요구하므로(DEC-168), 되살아난 동의 기록만으로 연결되지 않는다.

PROD 와 V0.1 밖의 기능에는 이 수용을 쓰지 않는다.

### S.5 공개 전 시험의 조건

| 항목 | 조건(MUST) |
|---|---|
| 계정 | Owner 가 지정한 시험 계정만. 시작 전과 끝난 뒤 `GRANTED` 목록을 지정 목록과 대조하고, 다르면 시작하지 않거나 모르는 계정을 회수한다 |
| 계정 만들기 | 공개 가입이 닫혀 있으면 외부에서 닿을 수 없는 시험 환경에서만 만든다. 외부 경로가 없음을 먼저 확인하고, 공개 서버의 배포와 분리하고, 24시간 안에 지운다 |
| 범위 | S.3 의 4번과 이를 위한 회수, 정지, 재부여, 재연결. 연결 해제는 DEC-181 의 서버 허용 목록으로만 하고 `all` 은 쓰지 않는다 |
| 버전 | Owner 가 승인한 커밋과 설정. 이 결과를 연결 해제를 켜는 증거로 쓴다. 다른 커밋의 결과는 합치지 않는다 |
| 끝 | 공개를 승인한 때 또는 시험 시작 승인부터 14일 중 빠른 때. 시험 연결을 폐기하고 연결 해제를 끈다. 결과가 불명확하면 멈추고 Owner 에게 알린다 |

### S.6 달라지는 보장

| 무엇이 줄어드나(결정) | 최악의 경우 | 막는 장치 |
|---|---|---|
| 기존 시험 목록 가운데 일부를 배포본에서 확인하지 않는다(1) | 저장소 장애나 비정상 기록에서 나오는 결함을 켠 뒤에 발견한다 | 자동 시험, 읽지 못하면 거부하는 규칙, S.3 의 실제 거부 확인, 기능 끄기 |
| 연결 해제의 완전성(P3·P4)을 시험 계정과 백링크 점검으로만 확인한다(1) | 드문 실패에서 해제한 이전 연결이 한동안 남을 수 있다 | 폐기를 확인하지 못하면 완료로 답하지 않는다. 15분마다 재처리, 자격 회수 |
| 폐기 재처리는 예약 실행만 실제로 확인한다. 실제 실패의 재처리는 표식이 있을 때만 본다(1) | 재처리의 결함을 늦게 안다 | 미실행을 예약 실행 로그 0건으로 감지, Lambda Errors 알람, 반복 실패 경보 |
| 시계와 저장 지연을 재기 전에 연다(2) | S.4 의 상황이 측정 전에 생긴다 | 강제 상한, 시계와 무관한 정지·회수·폐기 거부, 1일과 7일 실측 |
| 공개 조건을 모두 닫기 전에 실제 Claude 가 연결된다(3) | 시험 계정의 연결에 결함이 드러난다 | 지정 계정만, 공개 가입 닫음, 끝나면 폐기 |
| 재설정을 실제로 확인하기 전에 켠다(4) | 재설정이 실패하거나, 이전 연결이 끊기지 않은 것을 켠 뒤에 안다 | 자동 시험, 같은 날 확인, 실패하면 바로 끄기 |
| 응답 시간을 재기 전에 연다(4) | 최대 7일 동안 어떤 이메일의 가입 여부가 추정될 수 있다 | 같은 응답과 최소 응답 시간, 요청 횟수 제한, 7일 안 측정 |
| 복원을 연습하지 않고 연다(5) | 장애 때 복구가 오래 걸려 로그인과 연결이 멈춘다. 걸리는 시간은 UNKNOWN | 시점 복구 35일, 삭제 방지, 절차가 끝나기 전 열지 않는 규칙 |
| Google 을 해제와 회수의 실제 확인 전에 모두에게 켠다(6, 승인된 경우만) | Google 이용자가 확인이 끝나기 전 연결하고, 스스로 끊지 못할 수 있다 | 자동 시험, 같은 날 Owner 계정 확인, 실패하면 끄고 운영자가 회수 |

Snapshot 조건의 이동은 V0.1 의 보장을 줄이지 않는다. 보호할 토큰이 없다.

### S.7 이 부록으로 읽는 본문 문장

발효한 뒤 본문을 고치기 전까지 아래 문장은 오른쪽으로 읽는다. 표에 없는 문장은 그대로 유효하다.

| 위치 | 읽는 법 |
|---|---|
| §17.7·§17.7.a·§17.7.b 의 ③·④a·④b 조건("T1–T68 전부 PASS", "G-1–G-5 종결", L-3, T64·T66, "외부 클라이언트는 활성화하지 않는다"), §3.10 의 T36~T68 시험 단계 | S.2, S.3, S.5 를 따른다. DEC-132·DEC-133·DEC-135 의 시점도 같다. L-5 는 Cutover 전이다 |
| §3.10 머리, §10.2 활성화 조건 (2), §10.3 의 Core 쓰기 전제, §12, §16 O-18, §17.7.a·§17.7.b 의 "U-10 Gate" | V0.1 의 범위는 S.2 와 S.3 이다 |
| §10.2.a 활성화 차단 전제와 요약, §10.2.b 의 `all` 조건, 계약 머리의 시계 판독 표의 "P1–P4 종결" | P1·P2 는 S.4, P3·P4 는 S.3 의 1번과 4번이다. `all` 의 별도 Owner 승인은 그대로다 |
| §10.2.a·§17.7.b 의 DEC-181 시험 예외 | 같은 커밋의 결과를 연결 해제를 켜는 증거로 인정한다. 격리 조건은 그대로다 |
| §3.10.a 의 응답 시간, P.3 의 "재지 않았으면 켜지 않는다" | 켠 뒤 7일 안에 잰다(결정 4) |
| P.10 의 켜는 조건 | 자동 시험은 켜기 전, 실제 확인은 켠 직후다(결정 4) |
| O.9 의 O-T1~O-T5, M.7.6 의 활성화 조건, M.2 의 안내 제한 | 결정 6 이 승인된 경우에만 켠 직후 확인으로 읽는다. 승인 전에는 그대로 유효하다 |
| §17.2.c.1 (f) 의 "실행 기록 없음"(Invocations 0) | 예약 실행 로그 0건으로 감지한다. Lambda Errors 알람은 그대로다 |

---

## 부록 T. 개인 문서 허브의 권한과 재동의 (RPL-633, 제안 · 발효 전 · 기본 꺼짐)

> **상태.** [문서 허브 계약](./document-hub-contract.md) §9 가 요구하는 개정안이다. 이 문서가 `dev` 나 `main` 에 병합돼도 효력이 없다. 발효, 새 권한의 공개, 배포는 각각 별도 Owner 승인이다. 구현을 맡긴 결정(DEC-209)도 발효나 공개의 승인이 아니다. 아래 MUST, MUST NOT 은 발효한 뒤의 의무이며 구현이 지킬 목표다.

**해결할 문제.** 이용자가 AI 앱에서 자기 문서를 찾고 저장하게 하되, 이미 연결한 앱이 동의 없이 문서에 닿지 않게 한다.

### T.1 권한 목록

| 권한 | 할 수 있는 일 | 할 수 없는 일 |
|---|---|---|
| `mcp:read`(기존) | 지금과 같다 | 문서 허브의 모든 일 |
| `documents:read`(새 권한) | 내 문서와 카테고리를 찾고 읽기, 사용량 보기 | 만들기, 고치기, 지우기 |
| `documents:create`(새 권한) | 새 문서와 카테고리 만들기 | 읽기, 고치기, 지우기, 옮기기 |
| `documents:update`(2단계 개정안, 발효 전) | 내 문서를 고치고 다른 카테고리로 옮기기 | 만들기, 지우기 |
| `documents:delete`(2단계 개정안, 발효 전) | 내 문서 한 건 지우기 | 만들기, 고치기 |

- `mcp:read` 는 넓히지 않는다(MUST NOT). 한 권한이 다른 권한을 포함하지 않는다.
- 1단계(발효 뒤에도 같다): 문서를 고치거나 지우거나 옮기는 권한은 만들지 않는다. 2단계 개정안이 발효하면 위의 두 권한이 생긴다(문서 허브 계약 §8, §9.1).

### T.2 스위치와 상한

- 문서 권한은 서버 스위치로 켠다. 기본은 꺼짐이다. 값이 없거나 읽을 수 없거나 정해진 값이 아니면 꺼진 것으로 본다(MUST).
- 스위치는 OAuth 서버와 MCP 서버가 같은 이름으로 각자 읽는다. 두 서버의 값은 따로 바뀌므로 순서를 지킨다(MUST).
  - 켤 때: Identity 의 상한과 동의 화면 → OAuth 서버 → MCP 서버
  - 끌 때: MCP 서버 → OAuth 서버. MCP 서버를 끄면 이미 나온 토큰의 문서 접근이 바로 막힌다
  - OAuth 서버만 끄면 새 발급은 막히지만, 이미 나온 access 토큰의 문서 접근은 최대 30분 남는다
- 권한 상한(§10.2 G5 의 `scopes_cap`)은 스위치를 따른다.

| 스위치 | Claude 와 ChatGPT 의 상한(`devai-claude`, `devai-chatgpt`, §4.6 의 공식 주소 두 개) |
|---|---|
| 꺼짐(기본) | `mcp:read`(`devai-claude` 는 DEC-177 그대로) |
| 켜짐(값 `on`, 1단계) | `documents:create documents:read mcp:read` |
| 켜짐(값 `crud`, 2단계 개정안, 발효 전) | `documents:create documents:delete documents:read documents:update mcp:read`(정규화 순서) |

- 켜짐의 상한은 DEC-177 의 값을 바꾸는 제안이라 별도 Owner 승인이 필요하다.
- **2단계 개정안(발효 전).** 설정 이름은 기존 `OAUTH_DOCUMENT_SCOPES`를 그대로 쓰고 값만 `on`(1단계 두 권한) 또는 `crud`(네 권한)로 나눈다. 새 환경 변수는 만들지 않는다. 값을 `on`에서 `crud`로 바꿔도 기준 시각(`OAUTH_DOCUMENT_SCOPES_SINCE`, T.5)은 그대로 둔다. 이 전환은 끄고 다시 켜는 것이 아니므로 기존 동의는 유효하며, 새 권한은 이용자가 다시 동의해야 생긴다. 검증기는 `on`일 때 두 새 권한을 토큰에서 뺀다(MUST).
- 앱마다 클라이언트 메타데이터 검증, `/authorize` 검증, Identity 의 고정 표는 같은 상한을 쓴다(MUST).
- 광고(`scopes_supported`)는 공개 정보라 앱을 구분하지 못한다. 꺼져 있으면 문서 권한을 광고하지 않는다(MUST). 켜면 모든 앱에 같은 목록이 보이므로, 상한이 다른 앱이 둘 이상이면 광고와 앱별 상한이 같을 수 없다. 상한이 `mcp:read` 인 앱이 광고를 보고 문서 권한을 요청하면 거부된다. 지금 등록된 앱은 상한이 모두 같아 이 어긋남이 없다.
- **ChatGPT 의 상한은 Claude 와 같다(Owner 결정 2026-12-29, RPL-605).** 읽기와 만들기만 주고 고치기와 지우기는 주지 않는다. 광고도 같은 목록을 쓴다. 이 결정은 발효나 스위치를 켜는 승인이 아니다. 켜기 전에 실제 ChatGPT 앱으로 시험한다(MUST, NOT_RUN).
- **2단계 개정안(발효 전, DEC-232 개정안, DH-22).** `crud` 값에서는 ChatGPT도 Claude와 같은 네 권한을 쓴다. 그래서 광고와 앱별 상한이 다시 같아진다(위 광고 문단의 어긋남이 없어진다). 이 개정은 Owner 승인 전이며, 앱마다 등록과 실제 시험(NOT_RUN)은 그대로 필요하다(MUST).
- 상한을 넘는 요청은 지금처럼 거부한다. 문서 권한만 빼고 조용히 발급하지 않는다(MUST NOT).

### T.3 동의

- 이용자는 앱이 요청한 권한 전체에 동의하거나 전체를 거절한다. 일부만 고를 수 없다.
- 동의 화면은 이번 요청의 실제 권한마다 할 수 있는 일을 보여 준다(MUST). `documents:create` 만 있고 `documents:read` 가 없으면 카테고리 목록을 읽지 못한다고 알린다.
- (2단계 개정안, 발효 전) `documents:update` 나 `documents:delete` 가 요청에 있으면 그 권한이 하는 일을 보여 준다. 지우기는 되돌릴 수 없다고 적는다. `documents:read` 가 없으면 고치기·지우기 전에 문서를 찾을 수 없다고 알린다(MUST).
- 거절하면 새 권한, 연결, 동의 기록을 만들지 않는다(MUST).
  - 이미 연결한 이용자: 서버는 기존 `mcp:read` 연결과 동의 기록을 바꾸지 않는다. 앱이 가진 토큰을 스스로 버리는지는 확인하지 못했다(UNKNOWN).
  - 처음 연결하는 이용자: 연결이 생기지 않는다. 함께 요청한 `mcp:read` 도 받지 못한다.
- 문서 권한은 새 `/authorize` 와 새 동의로만 생긴다(MUST). 권한이 다르면 이전 동의를 다시 쓰지 않는다. G1(b)의 "`resource`·`scope` 가 같다" 조건과 같다.
- 동의를 확정한 뒤 기존 연결을 새 연결로 바꾸는 순서는 §10.2 와 §10.2.a 를 그대로 따른다.

### T.4 토큰, 갱신, 해제

- 토큰과 Grant 에는 이용자가 동의한 권한만 적는다(MUST). Grant 와 refresh token 에 처음 적힌 권한은 상한일 뿐이며, 적혀 있다고 효력이 있는 것은 아니다. 이미 발급한 토큰, Grant, 동의 기록에 새 권한을 덧붙이지 않는다(MUST NOT).
- 갱신으로 권한이 늘지 않는다(MUST NOT). 갱신 요청에 더 넓은 권한이 있으면 거부한다.
- 문서 권한의 효력은 두 곳에서 정한다(MUST).
  - 발급과 갱신(OAuth 서버): 스위치가 켜져 있고, 지금 유효한 동의 기록에 그 권한이 있으며, 이 연결이 근거로 삼은 동의가 기준 시각(T.5) 뒤일 때만 준다. 기록이 없거나 무효면 뺀다. 기록을 읽지 못하면 503 이며 권한을 추측하지 않는다.
  - 검증(MCP 서버): 요청마다 스위치가 켜져 있고, 토큰의 발급 시각과 이 연결의 동의 시각이 모두 기준 시각 뒤일 때만 문서 권한을 인정한다. 토큰은 갱신으로 새로 나올 수 있어 발급 시각만으로는 옛 동의를 가려내지 못하기 때문이다. 동의 시각은 §4.7 의 3번에서 이미 읽는 Grant 의 값을 쓰며 동의 기록(`Consent#`)을 따로 읽지 않는다. 동의 시각이 없거나 틀리면 문서 권한만 빼고 `mcp:read` 는 그대로 둔다.
- 갱신 때 빠진 문서 권한은 새 refresh token 에도 남기지 않는다(MUST). Grant 의 처음 기록은 그대로지만, 그 연결은 다시 동의하기 전에는 넓어지지 않는다.
- MCP 리소스 서버는 도구마다 필요한 권한을 확인한다(MUST). 확인은 §4.7 의 순서에 더하는 것이며 계정 상태와 폐기 확인을 대신하지 않는다.
  - 기존 도구는 `mcp:read`, 문서 도구는 문서 허브 계약 §8 의 권한을 요구한다.
  - (2단계 개정안, 발효 전) 고치기와 지우기 호출도 같은 MCP 별칭과 같은 허브 함수를 쓴다. 그래서 §17.3의 IAM 권한은 바꾸지 않는다(작성자 제안, 구현 때 Terraform과 대조해 확인한다). 권한 확인은 도구마다 한다(MUST).
  - 권한이 없으면 문서 도구만 `RECONNECT_REQUIRED` 로 거부한다. `mcp:read` 가 있으면 기존 도구는 계속 쓸 수 있다.
- **스위치를 끄면 문서 권한의 효력이 없어진다(MUST).** 이미 발급한 토큰에 문서 권한이 적혀 있어도 요청마다 스위치를 확인해 문서 도구를 거부한다. 같은 토큰의 `mcp:read` 는 계속 쓸 수 있고 갱신도 막지 않는다. 꺼져 있는 동안의 새 발급에는 문서 권한을 넣지 않는다.
- 스위치를 다시 켰을 때의 처리는 제안이며 Owner 확정 대기다(T.5).
- 연결을 해제하면 세 권한이 함께 끝난다. 폐기와 해제의 절차는 바뀌지 않는다. 저장한 문서는 남는다.

### T.5 정해지지 않은 것

- 켜짐의 상한 값(T.2)과 새 권한의 공개: Owner 승인 대기(문서 허브 계약 DH-4)
- 실제 ChatGPT 가 문서 권한을 요청하는 방식: UNKNOWN. 상한은 T.2 에서 정했다
- 스위치를 다시 켰을 때의 처리: **제안, Owner 확정 대기.** 기준 시각 뒤의 동의만 문서 권한으로 인정한다. 되살리면 이용자가 모르는 사이 문서 접근이 다시 열리기 때문이다
  - 기준 시각은 설정 `OAUTH_DOCUMENT_SCOPES_SINCE`(epoch 초)이며 OAuth 서버와 MCP 서버에 같은 값을 준다(MUST). 값이 없거나, 형식이 틀리거나, 아직 오지 않은 시각이면 스위치가 꺼진 것으로 본다. 기준 시각과 같은 초의 동의는 인정하지 않는다
  - 껐다가 켤 때마다 그때의 시각을 새로 쓴다. 그러면 그 앞에 동의한 연결은 모두 다시 동의해야 문서 도구를 쓸 수 있다. 켜져 있는 동안 기준 시각을 더 이른 시각으로 바꾸지 않는다(MUST NOT)
  - OAuth 서버의 배포는 꺼짐에서 켜짐으로 바꿀 때 최근 10분 안의 시각만 받는다. 켜진 채로 다시 배포하면 있던 값을 유지한다. MCP 서버에는 OAuth 서버에 넣은 값과 같은 값을 넣는다
  - MCP 서버만 껐다가 같은 기준 시각으로 다시 켜도 그 앞의 동의는 살아나지 않는다. 토큰이 새로 나왔어도 연결의 동의 시각을 함께 보기 때문이다
  - 10분 안에 껐다가 이전 기준 시각으로 다시 켜도, 그 사이 토큰을 갱신한 연결은 문서 권한이 빠졌으므로 다시 동의해야 한다
  - 껐다가 옛 기준 시각으로 10분 안에 다시 켜면 그 사이 갱신하지 않은 연결은 문서 권한을 되찾는다. 그래서 다시 켤 때는 새 기준 시각을 쓴다(MUST)
  - `mcp:read` 연결은 어느 경우에도 그대로다
- `mcp:read` 없이 문서 권한만 요청하는 연결의 허용 여부. 정하기 전에는 거부한다
- 실제 Claude 가 새 권한을 요청하는 방식과 거절 뒤의 동작: UNKNOWN

### T.6 확인할 시험 (이 문서에서 실행한 것 없음, NOT_RUN)

| ID | 상황 | 기대 |
|---|---|---|
| T-T1 | 스위치가 없음, 잘못된 값, 꺼짐(각각) | 문서 권한을 광고하지 않음. 문서 권한 요청 거부. `mcp:read` 연결은 그대로 |
| T-T2 | `mcp:read` 만 있는 연결로 문서 도구 호출 | `RECONNECT_REQUIRED`. 기존 도구는 성공 |
| T-T3 | `mcp:read` 만 있는 연결을 문서 권한을 넣어 갱신 | 거부. 권한이 늘지 않음 |
| T-T4 | 기존 연결이 있는 이용자가 문서 권한 동의를 거절 | 서버의 기존 연결과 동의 기록이 그대로 |
| T-T5 | 화면이 보여 준 권한과 확정 요청의 권한이 다름 | 거부 |
| T-T6 | 문서 권한이 있는 연결에서 스위치를 끔 | 문서 도구만 거부. `mcp:read` 도구와 갱신은 성공 |
| T-T7 | 문서 권한이 있는 연결을 해제 | 세 권한이 모두 거부됨 |
| T-T8 | `documents:read` 만으로 생성, `documents:create` 만으로 읽기(각각) | 거부 |
| T-T9 | OAuth 서버만 끔, MCP 서버만 끔(각각) | 앞은 새 발급에서 빠지고 이미 나온 토큰은 만료까지 남음. 뒤는 바로 거부 |
| T-T10 | 껐다가 새 기준 시각으로 다시 켬 | 그 앞에 동의한 연결은 문서 권한 없음. 다시 동의하면 생김 |
| T-T11 | 꺼진 동안 갱신한 연결이 있고, 10분 안의 이전 기준 시각으로 다시 켬 | 갱신한 연결은 문서 권한 없음 |
| T-T12 | 기준 시각이 없음, 형식 오류, 아직 오지 않은 시각(각각) | 꺼진 것과 같음 |
| T-T13 | 동의 기록을 읽지 못한 채 갱신 | 503. refresh token 은 쓰이지 않아 다시 시도할 수 있음 |
| T-T14 | 토큰은 기준 시각 뒤에 나왔지만 연결의 동의는 그 앞(MCP 서버만 다시 켠 경우 포함) | 문서 도구 거부. `mcp:read` 도구는 성공 |
| T-T15 | Grant 의 동의 시각이 없음, 형식 오류(각각) | 문서 도구만 거부. `mcp:read` 도구는 성공 |
| T-T16 | OAuth 서버를 켤 때 10분보다 오래된 기준 시각, 켜진 채로 기준 시각 없이 다시 배포(각각) | 앞은 배포 거부. 뒤는 있던 값 유지 |
