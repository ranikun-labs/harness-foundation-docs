---
id: HIST-REVIEW-LESSONS
type: history
status: accepted
owner: harness
supersedes: []
superseded_by: []
---

# 검수 교훈 기록 (review lessons)

이 문서는 독립 검수에서 나온 **후보 교훈(candidate) 기록**이다. 다음 개발 때 `ohmyai knowledge resolve --types history --topic "<검색어>"`로 다시 찾는 용도다.

- 이 문서는 spec·ADR·결정 기록(정식 계약)을 바꾸거나 대신하지 않는다.
- 서로 어긋나면 정식 계약이 우선한다.
- 교훈을 규칙으로 올리려면 정식 문서를 고치는 별도 절차를 거친다.
- candidate는 검수자의 관찰일 뿐이다.
- verified는 계약의 전이 조건(같은 패턴의 재확인 근거 또는 Owner 수락)을 충족한 항목에만 쓴다. 이 문서의 항목은 모두 아직 candidate다.
- 공통 하네스 교훈만 여기에 적는다. 제품 고유 교훈은 그 제품 docs에 적는다.
- 후보 형식과 기록 절차는 oh-my-ai `docs/contracts/review-knowledge-push.md`(RPL-294)를 따른다.

### 줄 번호로 된 코드 위치는 함수 이름이나 상태 이름으로 바꾼다

- 요지: 문서가 코드 위치를 줄 번호로 가리키면 코드가 바뀔 때마다 틀린다. 함수 이름이나 상태 이름으로 가리킨다.
- 적용 범위: 코드 위치를 가리키는 모든 문서(설계·계약·검수 문서). 단, 도구나 테스트가 줄 번호 형식을 검사하는 문서는 제외한다(예: oh-my-ai `scripts/test-runtime-enforcement-matrix-contract.mjs`가 검사하는 표).
- 출처: RPL-573 · ranikun-labs/oh-my-ai PR #625
- 상태: candidate
- 재확인 조건: 문서가 줄 번호로 코드를 가리킬 때.

### 평가 요약의 종료 코드 2 문항은 통과 개수와 따로 센다

- 요지: 평가 요약에서 의도된 비정상 종료 문항(종료 코드 2)을 통과 개수에 섞어 적으면 사실과 다르다. 따로 센다.
- 적용 범위: 평가 요약에 종료 코드 집계를 적는 모든 출력.
- 출처: RPL-574 · ranikun-labs/oh-my-ai PR #624
- 상태: candidate
- 재확인 조건: 평가 요약에 종료 코드 집계를 적을 때.

### 임시 디렉터리 이름에 찾는 문자열이 들어가면 출력 검사가 항상 통과한다

- 요지: 임시 디렉터리 이름에 찾는 문자열이 들어가면 출력의 부분 문자열 검사가 항상 통과한다. 찾는 문구는 임시 경로와 겹치지 않는 완전한 문장으로 한다.
- 적용 범위: fixture 테스트에서 출력 문자열을 검사하는 모든 경우.
- 출처: RPL-608 · ranikun-labs/oh-my-ai PR #631 · 9dc020137647c0aa1c1918ab2ecd8a4cf5142a1f
- 상태: candidate
- 재확인 조건: fixture 테스트에 출력 문자열 검사를 추가할 때.
