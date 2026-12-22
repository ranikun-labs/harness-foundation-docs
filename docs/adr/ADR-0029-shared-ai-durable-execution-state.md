---
title: "Shared AI 실행에 영속 상태를 두고 결과를 모르는 실행은 자동으로 다시 실행하지 않는다"
adr_id: "ADR-0029"
document_status: proposed
decision_status: proposed
decision_scope: architecture
owner: architecture
authors: [claude]
reviewers: []
approvers: []
created_at: "2026-12-22"
reviewed_at: null
approved_at: null
effective_from: null
implementation_status: not_started
runtime_support_status: not_supported
product_release_status: not_released
constraints:
  - "Proposed 초안이며 Architecture 승인과 Owner 승인 전에는 효력이 없다. Accepted 전 구현·Provisioning 착수 근거로 쓸 수 없다"
  - "ADR-0018의 constraints·§1·§7·§10과 ADR-0017에서 온 Platform Core 단일 프로세스 전제 가운데, Shared AI가 Identity와 같은 JVM에서만 실행된다는 부분만 §2.5 범위에서 고치는 Delta 후보다. 모듈 경계, 저장소, 산출물, 추출 조건은 바꾸지 않는다"
  - "ADR-0018은 shared-ai-architecture ADR-0005와 함께 발효했다. 이 Delta도 그쪽의 같은 개정과 함께 발효한다"
  - "Shared AI 전용 Lambda의 생성과 배포는 이 ADR로 승인되지 않는다. 별도 Owner Gate다"
  - "기존 Shared AI HTTP v1 응답 계약을 바꾸지 않는다. 새 필드는 내부 실행 계약 또는 v2에만 둔다"
  - "AWS 리소스(DynamoDB 테이블, 일정 실행) 생성은 별도 Owner Gate다"
  - "실제 환자 데이터를 쓰는 실행은 이 ADR의 범위 밖이며 금지를 유지한다"
affected_docs:
  - docs/adr/ADR-0018-shared-ai-platform-core-placement.md
  - docs/adr/ADR-0026-serverless-transition-for-core-products.md
  - docs/adr/README.md
  - docs/architecture/backend-service-foundation/platform-capability-integrated-design.md
evidence_refs:
  - "Owner 결정 (2026-12-22): ECS를 신규 Shared AI의 기본 배포 목표로 확정하지 않는다. Identity와 실행 단위를 나눈 Shared AI 전용 Lambda 후보를 우선 검토한다. 현행 ECS는 전환 기간 호환 환경. 응답 후 실행을 정산의 유일한 보장으로 쓰지 않는다. 서비스 간 인증은 IAM 서명 우선. 결과 재조회 24시간, 질문 원문 미저장"
  - "platform-services origin/dev 02008a9: Shared AI는 동기 1회 호출이며 실행 상태 저장·중복 방지·취소가 없다. 운영용 HTTP 진입점이 없다"
  - "platform-infra: API Gateway는 HTTP API이고 통합 제한 시간 설정은 29초 또는 30초다. Platform Core ECS는 요청이 없으면 0으로 내려가고 깨우기 Lambda가 올린다"
  - "AWS 공식 문서(2026-12-22 확인): HTTP API 통합 제한 시간 최대 30초, 증설 불가"
  - "shared-ai-architecture ADR-0001~0009: Skill·근거·실행 맥락·Provider 중립 계약"
  - "상세 설계: docs/architecture/backend-service-foundation/platform-capability-integrated-design.md"
supersedes: []
superseded_by: []
superseded_scope:
  - "ADR-0018 constraints·§1·§7·§10과 ADR-0017의 단일 프로세스 전제 중 Shared AI와 Identity의 동일 JVM 실행 부분 (Accepted 시, Shared AI 실행 단위와 회수 작업에 한정)"
remaining_valid_scope:
  - "ADR-0018의 논리 모듈 배치, Gateway 경계, 데이터 소유, 추출 조건은 그대로 유지한다"
replacement_decision_refs: []
---

# ADR-0029: Shared AI 실행에 영속 상태를 두고 결과를 모르는 실행은 자동으로 다시 실행하지 않는다

## 1. Decision Summary

지금 Shared AI는 모델을 한 번 부르고 결과를 돌려준다. 중복 요청, 크래시, 응답 유실이 생기면 "실행됐는가, 비용이 나갔는가"를 답할 수 없다. 이 상태로는 사용량 제한을 붙일 수 없다.

실행마다 상태를 DynamoDB에 남기고, 모델에 보낸 뒤 결과를 모르는 실행은 자동으로 다시 실행하지 않기로 제안한다. 버리는 것은 자동 재시도로 얻는 성공률이다. 얻는 것은 이중 실행과 이중 차감의 방지다.

## 2. 결정

### 2.1 실행 식별과 멱등

- 제품이 요청 번호를 만든다. 유일 범위는 제품·테넌트·요청 번호다.
- 같은 요청 번호가 다시 오면 인증된 주체와 요청 지문이 저장된 값과 모두 같을 때만 기존 상태·결과를 돌려준다. 다르면 거부한다.
- 실행 식별자는 Shared AI가 발급한다. 사용량 예약과 원가 기록은 이 식별자로 연결한다.

### 2.2 상태

```text
(없음) → ACCEPTED → RUNNING → SUCCEEDED | FAILED | INDETERMINATE
                  → REJECTED
         ACCEPTED·RUNNING → CANCELLED
```

- 모델을 부르기 직전에 "보냄"을 먼저 기록한다. 이 기록은 보내려 했다는 뜻이고 실제 도달을 확정하지 않는다.
- "보냄" 뒤에 응답을 받지 못하면 결과 불명(`INDETERMINATE`)으로 끝낸다. 호출되지 않은 경우와 호출되어 비용이 난 경우를 구분할 수 없기 때문이다. 보내지 못한 것이 확실한 실패(연결 전 오류 등)만 `FAILED`로 끝낼 수 있다.
- 모델은 성공했어도 확정 쓰기를 확인하지 못하면 결과를 돌려주지 않는다.
- 회수기는 낡은 작업자의 쓰기를 막는 번호를 올리고 마무리만 한다. 죽은 실행을 이어서 돌리지 않는다.
- 종료 상태는 바뀌지 않는다. 다시 하려면 사용자가 새 요청 번호로 요청한다.
- Provider 자동 재시도는 0회다.

### 2.3 사용량 제한과의 연결

- Shared AI는 자기 포트를 선언한다. Commerce 구현 모듈을 직접 참조하지 않는다. 연결은 `:app`의 조립 코드가 한다.
- 순서는 접수 → 예약 → 호출 → 확정과 "정산 대기"의 동시 기록 → 정산 또는 해제다.
- 실행 상태 테이블과 Commerce 테이블을 한 트랜잭션으로 묶지 않는다. 어긋남은 멱등 호출과 회수 작업이 메운다.
- 제품이 결과를 거부하면 실행 식별자로 통보한다. 실행 상태는 바꾸지 않고 "제품 거부" 표시만 더하며, 차감 되돌림은 Commerce가 한다(ADR-0028).
- 성공만 확정(차감)한다. 실패·취소·결과 불명은 해제하고 발생한 토큰은 원가로만 기록한다. 결과 검증 실패도 차감하지 않는다(Owner 결정 2026-12-22).

### 2.4 데이터

- 실행 상태 전용 DynamoDB 테이블 1개와 희소 색인 1개를 둔다. 소유자는 Shared AI다.
- 질문 원문은 저장하지 않는다. 결과 보관은 §2.9를 따른다.
- 요청 키와 실행 항목은 정산이 끝나기 전에 지우지 않는다.

### 2.5 실행 위치

우선 후보는 Identity와 실행 단위를 나눈 Shared AI 전용 Lambda다. 확정은 아래 확인 목록을 채운 뒤 한다. 현행 Platform Core(ECS)는 전환 기간에 같은 코드를 실행하는 호환 환경으로 둔다. 전체 방향인 Lambda·DynamoDB 기반 전환(ADR-0026)과 맞춘다.

바꾸지 않는 것:

- 저장소는 `platform-services` 그대로다. 새 서비스·저장소를 만들지 않는다.
- `:shared-ai`는 기능 모듈로 남고 조립은 `:app`이 한다. Commerce의 모듈 경계도 그대로다.
- 기능 모듈이 자기 `main()`이나 독립 산출물을 갖지 않는다. 같은 `:app` 산출물을 실행 단위별 설정으로 띄운다.

바꾸는 것(ADR-0018에 대한 Delta):

- ADR-0018은 constraints, §1, §7, §10에서 Platform Core를 단일 프로세스로 두고 Shared AI가 Identity와 같은 JVM에서 실행되는 것을 전제로 한다. ADR-0017의 단일 프로세스 구조에서 온 전제다. 이 ADR은 같은 산출물을 Identity용, Shared AI용, 만료 회수용 실행 단위 셋으로 배포하는 것을 허용한다.
- ADR-0018 §12의 추출 조건 가운데 "AI 장애 영향 범위 격리"와 "AI 부하가 Identity 지연에 영향"을 사전에 피하려는 것이다. 운영 증거가 쌓여서가 아니라 서버리스 전환 방향과 로그인 보호를 이유로 한다는 점을 승인 대상에 포함한다.

| 기준 | 전용 Lambda(목표 후보) | 기존 Identity Lambda에 포함 | 현행 Platform Core(ECS, 호환) |
|---|---|---|---|
| 전환 방향(ADR-0026) | 맞음 | 맞음 | 전환 기간에만 |
| 동시성·장애 격리 | 예약 동시성으로 독립 | 로그인과 공유(위험) | Core와 공유. ADR-0018 §10 격리 필요 |
| 제한 시간 | 함수 제한을 따로 정함. 동기 통합 한도(30초)는 같음 | 함수·통합·Provider 제한이 30초 근처에서 겹침 | 프로세스가 정함. 앞단 한도는 같음 |
| 첫 응답 지연 | 초기화 복원 방식에 의존. 미측정 | 같음 | 0에서 깨어날 때 느림. 미측정 |
| 비용 구조 | 호출 단위 | 호출 단위 | 깨어 있는 시간 |
| 정산 복구 | 영속 상태 + 멱등 정산 + 회수 작업 | 같음 | 같음 |
| 추가 작업 | 경로·권한·Provider 키 주입·배포 신설 | Provider 키 초기화 방식 변경 | 유휴 정지 판정에 진행 중 실행 반영 |

- 기존 Identity Lambda에 포함하는 안은 버린다. 로그인과 동시성·배포·초기화 실패를 공유한다.
- 어느 환경에서도 "응답 뒤 같은 프로세스가 정산을 이어 간다"를 보장으로 쓰지 않는다. Lambda는 응답 뒤 동결되고 ECS는 유휴 정지로 종료될 수 있다. 보장은 영속 상태, 멱등 정산, 회수 작업이다.
- 종료·제한 시간·크래시로 끊긴 실행은 "보냄" 전이면 `FAILED`, 뒤면 결과 불명으로 회수기가 끝낸다.
- 임대와 예약 만료 길이는 "Runtime이 강제하는 실행 전체 제한 시간 + 종료 유예 + 시계 오차"보다 길게 잡는다. 작업자는 제한 시간을 넘기면 스스로 멈춘다.
- 만료 회수 작업은 일정으로 실행되는 Lambda다. 같은 산출물을 별도 진입점으로 실행한다.
- ECS에서 실행하는 동안에는 ADR-0018 §10의 격리 조건(AI 전용 제한 executor, 동시성 한도, Identity readiness 분리)을 지킨다.

전용 Lambda를 확정하기 전에 확인할 것(지금은 미측정 또는 미확인):

- 제품 서버에서 Shared AI까지의 실제 호출 경로와 구간별 제한 시간.
- 초기화 시간과 복원 방식(SnapStart)에서의 Provider 키 주입.
- 호출량 가정에 따른 비용 비교.
- 계정 동시성 한도 안에서의 예약 동시성 배분.
- 진입점이 IAM 서명 인증을 받는지(§2.8).

### 2.6 동기와 비동기

- 동기 실행은 앞단 통합 제한 시간(30초, 증설 불가) 안에 끝나는 실행만 받는다. Provider 제한 시간은 그보다 짧게 잡아 "결과 불명"을 줄인다.
- 그 안에 끝나지 않는 실행은 동기 API에 맞추지 않는다. "접수 후 조회" 방식의 비동기 계약으로 따로 연다. 상태 모델은 같다.

### 2.7 Tool과 Knowledge

- 첫 단계에서 모델이 고르는 Tool은 0개다. 이것은 첫 구현 범위이고 Runtime의 최종 제한이 아니다.
- 여는 순서는 읽기 Tool, 그다음 사람 승인이 필요한 외부 효과 Tool이다. 호출 순번과 승인 대기 상태를 추가할 수 있는 구조를 처음부터 둔다.
- Runtime은 제품이 권한을 확인해 넘긴 범위 안의 자료만 쓴다.
- 모델 호출이나 유료 Tool 호출을 새로 시작하기 직전마다 자격을 다시 확인한다. 회수·만료 뒤에는 새 단계를 시작하지 않는다. 이미 보낸 호출은 끝까지 받는다.
- 비동기 실행은 기존 공통 Outbox와 용도별 SQS를 쓴다. 메시지는 실행 식별자만 싣고 판정은 작업자가 저장소에서 다시 한다. 발행 중계와 재처리가 준비되기 전에는 열지 않는다.

### 2.8 서비스 인증과 권한 전파

- 서비스 간 인증은 AWS IAM 서명(SigV4)을 우선 채택한다. 공유 비밀값을 재사용하지 않는다.
- 서비스 인증은 호출 서비스만 증명한다. 사용자·테넌트·제품 권한은 호출한 제품이 확인해 실행 맥락으로 넘기고, Runtime은 그 서비스가 그 제품을 대리할 수 있는지 다시 확인한다.
- IAM 권한 변경은 운영 세션이 한다.

### 2.9 보관

- 결과 본문의 기본 재조회 기간은 확정 시각부터 24시간이다. 읽을 때 기한을 직접 검사한다. 민감정보를 다루는 제품은 더 짧게 지정한다.
- 요청 멱등 키와 실행 상태는 결과보다 오래 둔다. 결과가 지워진 뒤 같은 요청 번호가 와도 다시 실행하지 않는다.
- 정산이 끝나기 전에는 어떤 관련 기록에도 삭제 기한을 붙이지 않는다.

## 3. 결과

좋아지는 것:

- 같은 요청이 두 번 실행되지 않는다. 크래시 뒤에도 실행 여부를 답할 수 있다.
- 사용량 제한과 원가 기록을 실행에 연결할 수 있다.

비용과 위험:

- 실행마다 쓰기가 늘어난다. 테이블 1개와 만료 회수 일정이 새로 필요하다.
- 결과 불명 실행은 사용자에게 실패로 보이고 플랫폼이 비용을 부담할 수 있다. 계정별 횟수 상한으로 막는다.
- 전용 Lambda는 경로·권한·배포가 새로 필요하고 초기화 지연이 측정되지 않았다. ECS 호환 기간에는 진행 중 실행을 유휴 판정에 반영하지 않으면 실행 중에 종료될 수 있다.

## 4. 고려한 대안

| 대안 | 버린 이유 |
|---|---|
| 상태 없이 제품이 재시도 | 이중 실행과 이중 비용을 막을 수 없다 |
| 실패 시 자동 재실행 | 이미 나간 Provider 호출을 되돌릴 수 없다. 호출 수와 비용이 곱해진다 |
| 큐 기반 비동기를 처음부터 | 첫 사례는 30초 안에 끝나는 동기 요청이다. 발행 중계와 재처리가 아직 없다 |
| 범용 Workflow Engine 도입 | 필요한 것은 상태 7개와 회수 1종이다 |

## 5. 발효 조건

- Architecture 검토와 Owner 승인.
- §2.5의 Delta는 shared-ai-architecture ADR-0005의 같은 개정과 함께 발효한다.
- ADR-0028(사용량 예약)과 함께 또는 그 뒤에 발효한다. 상태 기계와 메모리 구현은 ADR-0028 없이도 구현할 수 있다.
- AWS 리소스 생성과 실제 모델 호출 비용이 드는 검증은 각각 별도 승인이 필요하다.
