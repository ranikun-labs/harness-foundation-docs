---
title: 민감한 변경 기준 (Sensitive Change Criteria)
status: draft
implementation_status: not_implemented
owner: governance
last_reviewed: 2026-12-09
supersedes: []
superseded_by: []
decision_ref: "DEC-115 (2026-12-09 Owner 결정, RPL-473·RPL-474)"
source_inputs:
  - docs/decisions/decision-log.md
  - docs/governance/harness-enforcement-map.md
---

# 민감한 변경 기준 (Sensitive Change Criteria)

## 1. 목적

이 문서는 DEV 인프라·배포 적용에서 Owner 클릭 승인이 필요한 변경(민감한 변경)과 그 밖의 변경을 가르는 기준을 한 곳에 고정한다.

- **민감한 변경**: Owner가 직접 승인해야 한다.
- **그 밖의 DEV 적용**: 독립 검수 통과, 필수 CI 성공, 민감한 변경 없음을 모두 충족하면 자동 적용을 목표로 한다.

나중에 platform-infra의 plan 분류기(운영 세션 담당)가 이 기준을 근거로 쓴다.
결정 근거는 [DEC-115](../decisions/decision-log.md)다.

## 2. 현재 상태 (먼저 읽을 것)

- 이 문서는 **기준일 뿐 강제 수단이 아니다.** 분류기가 구현되고 독립 검수를 통과하기 전까지 아무것도 자동으로 막거나 통과시키지 않는다.
- 자동 적용은 아직 구현·적용되지 않았다. 아래 3절은 목표 기준이다.
- 현재 유효한 게이트는 그대로 유지한다: DEC-080 Owner 확인 목록, DEC-109 운영 배포 PR 병합 전 Owner 확인, DEC-085 GitHub·OIDC·IAM 설정 변경은 운영 세션, DEC-087 docs 저장소 보고만 병합, 보호 규칙 파일 승인.
- 이 문서는 기존 Owner 확인 대상 목록을 줄이지 않는다.

## 3. Owner 직접 승인 대상: 민감한 변경 (목표 기준)

아래 세 묶음 중 하나라도 해당하면 민감한 변경이다. 묶음 A·B·C는 DEC-115의 Owner 승인 목표 묶음 (1)·(2)·(3)과 같다. 한 변경 안에 민감한 항목이 하나라도 있으면 변경 전체를 민감하게 본다.

**묶음 A. 운영 배포·운영 설정**

- 운영 환경을 대상으로 하는 모든 배포와 설정 변경
- DEV와 운영의 구분이 모호하면 민감으로 본다 (5절 fail-closed). 구분 수단(계정·환경 식별 방식)은 분류기 구현 때 정한다.

**묶음 B. 권한·네트워크·비밀값을 바꾸는 인프라 변경, 리소스 삭제·교체**

- IAM 역할·정책·신뢰 관계
- 리소스 기반 정책: 버킷·키·큐·함수 정책, 조직 정책
- 역할을 리소스에 붙이는 연결 (attachment, binding)
- 네트워크: VPC·서브넷·라우팅·게이트웨이
- 보안 그룹·방화벽·공개 노출 설정
- 공개 접근 설정: 공개 차단 해제, 공개 엔드포인트, DNS·인증서
- 비밀값·KMS·암호화 설정
- 로그·감사 비활성화 또는 축소
- 상태 저장소·백엔드·provider·모듈 소스·삭제 방지(lifecycle) 변경
- OIDC provider와 GitHub 설정 (DEC-085: 정본은 platform-infra Terraform, 변경은 운영 세션)
- DB 스키마 마이그레이션, 데이터 저장소 삭제 (DEC-080상 Owner 확인 대상이기도 하다, 4절)
- 리소스 삭제 또는 교체 (destroy/replace)

**묶음 C. 규칙 자체를 바꾸는 변경**

- 승인 게이트·필수 체크 자체 (보호 규칙 파일, rules-snapshot 승인 워크플로·스크립트 포함)
- 필수 체크 약화 또는 비활성화·삭제

## 4. 묶음 밖이어도 Owner 확인 대상 (DEC-080 유지)

아래는 세 묶음 표현 밖이어도 기존 규칙대로 Owner 확인 대상이다. 이 목록은 줄이지 않는다.

- DB 마이그레이션
- main 승격 (dev → main)
- 실제 제품(서비스)의 보안·권한·인증

## 5. 판정 원칙 (fail-closed)

- **기준에 없는 리소스 종류나 속성은 민감으로 본다.** 목록에 없다는 이유로 비민감으로 넘기지 않는다.
- 판정이 실패하거나 애매하면 Owner 승인으로 보낸다.
- 판정 근거는 분류기가 낸 plan 결과다. 작성자(Writer)나 Main의 자기 판정은 근거로 인정하지 않는다.
- 묶음 C 해당 여부가 애매하면 Owner 확인 대상으로 본다.
- **쪼개기 우회 방어:** 여러 PR·여러 apply로 나눈 연속 변경도 합산해 판정한다. 같은 목표를 달성하려는 연속 변경은 하나의 변경으로 본다.

## 6. 비민감 예시 (예시일 뿐 허용 목록이 아니다)

아래는 설명을 위한 예시다. 이 목록에 있다고 자동 적용이 보장되지 않는다. 판정은 항상 3~5절 기준으로 한다.

- 문서·주석만 바꾸는 변경
- 테스트 코드만 추가·수정하는 변경 (필수 체크를 약화하지 않는 경우)
- DEV 환경에서 애플리케이션 로그 레벨만 바꾸는 변경 (감사·보안 로그는 제외. 이 로그를 바꾸면 묶음 B에 해당한다)

## 7. 한계

- 이 문서는 강제 수단이 아니다. 강제는 분류기 구현 뒤에 생긴다. 그 전까지 이 기준은 사람과 세션이 따르기로 한 약속이다.
- 분류기는 plan에 드러나는 변경만 볼 수 있다. plan에 나타나지 않는 영향(예: 리소스 밖 외부 의존 변경)은 놓칠 수 있다. 이 공백은 Owner 확인 범위를 넓히거나 리뷰로 보완해야 한다.
- 기준을 넓히면 Owner 승인이 늘고 자동 적용이 줄어든다. 기준을 좁히면 무승인 적용 위험이 커진다. 두 방향 모두 비용이 있다.
- 이 문서 자체를 바꾸는 변경은 묶음 C에 해당할 수 있다. 애매하면 Owner에게 묻는다.

## 8. 관련 기록

- [DEC-115](../decisions/decision-log.md): 이 기준의 결정 근거 (DEV 인프라·배포 Owner 승인 목표 범위와 자동 적용 목표)
- [DEC-080](../decisions/decision-log.md): Owner 확인 대상 목록의 현재 유효 근거 (배포가 아닌 PR은 묻지 않고 병합 후 보고)
- [DEC-109](../decisions/decision-log.md): 운영 배포 PR 병합 전 Owner 확인 유지 (DEC-115가 구체화, 대체하지 않음)
- [DEC-085](../decisions/decision-log.md): GitHub·OIDC·IAM 설정의 정본은 platform-infra Terraform, 변경은 운영 세션 담당
- [RPL-459](https://ranikunlabs.atlassian.net/browse/RPL-459): 운영 배포 승인 분리 전환기 계약 (DEC-109)의 기한 이슈
- [RPL-364](https://ranikunlabs.atlassian.net/browse/RPL-364): 훅 강제 에픽 (DEC-109·DEC-112의 근거 이슈)
- [RPL-316](https://ranikunlabs.atlassian.net/browse/RPL-316): Owner 확인은 되돌리기 어렵거나 실제 영향이 있는 변경만
- [RPL-473](https://ranikunlabs.atlassian.net/browse/RPL-473): 상위 작업
- [RPL-474](https://ranikunlabs.atlassian.net/browse/RPL-474): 이 문서와 결정 기록을 추가한 하위 작업
