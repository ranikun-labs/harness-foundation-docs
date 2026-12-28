# 공통 Notification 상세 설계 (RPL-578)

- Status: In review (2026-12-28 최종 검수 지적 반영. 2026-12-23 Owner 승인 5건과 2026-12-26 DEC-212(N1·N2·N3) 반영. 미결 Owner 결정 5건은 §19.2. main 반영과 발효 기록 전까지 유효 문서로 읽지 않는다. 승인되지 않은 수치는 제안값)
- Decision record: [ADR-0027](../../adr/ADR-0027-shared-notification-outbox-and-dynamodb.md)
- Epic: RPL-577 Shared Notification
- Scope: Dev AI, Finance, Carelog가 공유하는 알림의 계약, 저장 구조, 전달 경로, 복구, 비용, 구현 순서
- Implementation completed: No
- Runtime supported: No
- AWS 리소스 생성·승인: 없음. 큐·테이블·IAM 생성은 운영 세션(platform-infra) 요청으로 분리한다. Gate 1 Dev Queue 생성은 별도 Owner 승인 대상이다.
- 입력: Owner 설계 입력 v0.1(2026-12-21, 정본 아님). 충돌은 §14 Drift로 보고한다.
- 동결 규칙: 이 문서의 §5(스키마), §6(소비 규칙), §7(발송 상태 기계), §10(봉투 매핑)이 레인 B~F의 계약 원본이다. 레인 구현은 이 절을 소비만 하며, 바꿀 때는 이 문서를 먼저 고친다.

## 0. 결론 요약

각 항목은 결론 한 줄이다. 근거와 트레이드오프는 해당 절에 있다. 주력 경로는 DynamoDB Runtime이며, PostgreSQL 쪽 Relay는 전환기 호환 경로의 운영 정책(§3)으로 분리한다.

| 항목 | 결론 | 절 |
|---|---|---|
| a. 전환기 호환 경로(PostgreSQL Outbox Relay) | 짧은 주기 폴링 금지. 커밋 직후 빠른 경로 + 깨어 있을 때 보정 + 3시간 강제 보정. 주력 설계가 아니라 전환기 운영 정책 | §3 |
| b. DynamoDB Streams 실패 복구(주력) | Streams는 Relay를 깨우는 신호. 놓친 건은 공통 모듈의 due 색인을 10분 주기로 보정해 회수 | §4 |
| c. DynamoDB 접근 패턴(주력) | 테이블 2개, sparse GSI 2개, 조건부 쓰기. 예약은 정본 항목과 due 포인터를 분리 | §5 |
| d. Consumer 멱등성과 ACK | 검증 실패는 ACK하지 않고 DLQ로 보낸다. 성공 기록은 한 트랜잭션 뒤 ACK | §6 |
| e. Lease·재시도·불확실 결과 | 외부 호출 전 `sending` 기록. 응답을 받지 못한 일반 `sending`(이메일·Web Push 공통)은 재발송 없이 unknown_outcome(결정 2 승인). 누락은 In-App 설정이 켜진 경우 Inbox가 보완한다. 필수 보안 알림은 이 규칙 대상이 아니며 기존 계약을 유지한다. 조회 실패는 retry_wait | §7 |
| f. 예약 발화·변경·취소 | 정본 META를 강한 일관성으로 읽어 판단. 발화는 한 트랜잭션. 중복 생성 없음. 누락 없음은 보장하지 않음(최대 1분 지연 재시도) | §8 |
| g. 발송 직전 재검증 | 이메일 주소는 발송 직전 Identity 서비스 인증 조회로 얻고 저장하지 않는다(결정 12 승인). 계정 상태는 모든 채널(이메일·Web Push)에서 발송 직전 계정 단위 조회로 확인한다. 이메일 주소는 이메일 채널에서만 같은 계약의 응답으로 추가로 받는다. Notification은 계정 상태도 주소도 저장하지 않는다. 별도 상태 조회 경로는 새로 만들지 않는다. 발송 경로에 Identity 가용성과 호출 비용이 들어온다. 계정 정본 복제 없음(DEC-093) | §9 |
| h. Envelope 명명 | 정본 snake_case envelope. 입력 camelCase 필드는 payload로 옮긴다 | §10 |
| i. DLQ 런북·관측·큐 수 | 환경별 수신 큐 1 + DLQ 1. 보존은 수신 4일, DLQ 14일 | §11 |
| j. 비용 | 주력 경로는 VPC 고정비가 없다. 전환기 Relay의 VPC 비용은 §3.9. 단가는 재확인 전 추정 | §12 |
| k. 물리 결정 | 테이블 2, GSI 2, 수신 큐 1 + DLQ 1. 하트비트는 pipeline 테이블 | §13 |
| l. Drift | 28건. 분류: (1) 실제 결정 2, (2) 정본 개정 필요 10, (3) 설계 기본값 6, (4) 문서 정합 10. Owner 결정은 5건 | §14, §16 |
| m. 구현 레인 | RPL-599 → RPL-579 → RPL-580 → (RPL-581 ∥ RPL-585) → RPL-590. 선행: Identity 계약·IAM·서비스 경로 | §15 |

## 1. 배경과 범위

### 1.1 해결할 문제

- 업무 상태가 바뀌었을 때 사용자에게 알려야 하는 사건이 빠지지 않아야 한다.
- 같은 사건이 여러 번 전달돼도 알림은 한 번만 보여야 한다.
- 발송 결과를 모르는 상황에서 중복 발송과 누락 중 무엇을 택할지 정해야 한다.
- 알림 내용과 로그에 민감정보가 들어가지 않아야 한다.

### 1.2 포함하지 않는 것

- 네이티브 앱 푸시(APNs, FCM)
- 인증 메일(OTP, 가입 확인) 이관. 이 경로와 SES 평판을 공유하므로 §11.5에서 위험만 다룬다.
- Producer 측 도메인 구현과 Identity 이벤트 발행 구현(후속 티켓 후보, §15.4)
- 실제 AWS 리소스 생성과 배포
- Shared Audit 이벤트(RPL-107 범위)

### 1.3 용어

| 용어 | 의미 |
|---|---|
| Outbox | Producer가 업무 변경과 같은 트랜잭션에 쓰는 발행 대기 기록 |
| Relay | Outbox를 읽어 SQS로 보내고 발행 완료를 표시하는 실행 단위 |
| Intent | 하나의 알림 의도. 수신자·템플릿·업무 키 기준으로 한 번만 생성된다 |
| Inbox | 사용자 앱 안의 알림 목록 항목 |
| Dispatch | Intent 한 건을 채널 한 곳으로 보내는 작업 단위. 상태와 lease를 가진다 |
| Schedule | 미래 시각에 Intent를 만들 예약. 정본 항목과 due 포인터로 나뉜다 |
| 참조 조회 | 계정 정본을 복제하지 않는다. 발송 직전에 Identity 조회 경로(결정 12 (나))로 원천을 확인하고 값을 저장하지 않는다(§9.1) |
| Tombstone | 취소된 예약의 종결 기록. 늦게 도착한 생성 이벤트를 막는 데 쓴다 |

## 2. 구성과 데이터 흐름

```text
[Producer: PostgreSQL 또는 DynamoDB]
   업무 변경 + outbox 기록 (같은 트랜잭션)
        |
        |-- 빠른 경로: 커밋 직후 발행 시도
        |-- 보정 경로(주력 DynamoDB, §4.3): 독립 10분 주기 runOnce
        |-- 보정 경로(전환기 PostgreSQL, §3): 깨어 있을 때 보정 + 3시간 강제 보정
        v
[SQS Standard: <env>-notification-intake] --(redrive)--> [DLQ: <env>-notification-intake-dlq]
        |
        v
[Consumer Lambda]
   봉투·스키마 검증 (실패 시 ACK 없이 재수신 -> DLQ)
   순서 규칙 적용 (§6.5, 예약 이벤트)
   TransactWriteItems: ProcessedEvent + Intent + Inbox + Dispatch(채널별) [+ Schedule 발화]
   성공 후 ACK
        |
        v
[Dispatch Lambda] (due 인덱스 1분 주기)
   claim(lease, attempt+1) -> 재검증(§9) -> sending 기록(fence) -> 채널 호출(트랜잭션 밖) -> 결과 기록(fence 조건)
        +-- Email: 기존 SES (알림 전용 configuration set, §11.5)
        +-- Web Push: Push API(VAPID)
        +-- In-App: Inbox 자체가 최종 상태 (외부 호출 없음)
```

예약 발화는 별도 sweeper가 아니라 due 포인터를 읽는 1분 주기 Lambda가 수행한다(§8).

## 3. 전환기 호환 경로 운영 정책: PostgreSQL Outbox Relay

이 절은 주력 경로가 아니다. Aurora를 쓰는 PostgreSQL Producer가 남아 있는 전환기 동안의 운영 정책이다. 주력 설계는 §4(DynamoDB Streams)와 §5(저장 구조)다. 이 절의 주기·하트비트·VPC 비용은 주력 설계에 영향을 주지 않는다. Aurora를 상시 운영하지 않는다는 Owner 방향에 따라 이 경로는 제거 대상이다.

### 3.1 질문

Relay가 Outbox를 주기적으로 읽으면 Aurora Scale-to-Zero의 자동 일시 정지를 깨는가? 깨면 얼마나 깨는가?

### 3.2 전제

- auto_pause 기준은 Owner 입력 900초다. 리포지토리 안에서 근거를 찾지 못했다(Drift D15).
- 일시 정지는 마지막 DB 접속 뒤 900초가 지나야 한다. 재개에는 수 초가 걸린다고 가정한다(NOT_RUN, 측정 필요).
- 보정 호출 한 번이 DB를 깨우면 최소 900초 동안 최소 용량을 유지한다고 가정한다. 호출 처리 시간은 무시한다.

### 3.3 결론

- 짧은 주기 폴링 Relay는 채택하지 않는다.
- 발행은 두 경로로 한다.
  1. 빠른 경로: DB 쓰기를 하는 요청이 커밋 직후 같은 Outbox 행을 SQS로 보낸다. 성공하면 `published_at`을 기록한다. DB는 이미 깨어 있으므로 추가 깨움이 없다.
  2. 보정 경로: 다음 둘 중 하나일 때만 sweep한다.
     - 깨어 있을 때 보정: 하트비트 `dbTouchedAt`이 현재 시각 기준 600초 이내면 DB가 깨어 있다고 보고 즉시 sweep한다.
     - 강제 보정: 마지막 sweep 뒤 3시간이 지났으면 DB를 깨워 sweep한다. 앱이 0대여도 돌아야 한다(방식 C의 조건은 §3.9).
- 판정 기준은 600초로 통일한다. 하트비트 쓰기는 5분에 한 번이므로 기록 시각은 실제 접속보다 최대 300초 뒤처진다. 900초 정지 기준 − 300초 = 600초이며, 기록 기준 600초 이내면 실제 접속도 900초 이내임이 보장된다.
- Lambda는 호출마다 DB 연결을 열고 호출이 끝나기 전에 닫는다. 열린 연결은 일시 정지를 막을 수 있다고 본다(NOT_RUN, 측정 필요).

### 3.4 주기 비교

가정: 보정 호출 한 번당 최소 900초 용량 유지, 호출은 겹치지 않는다.

| 보정 방식 | 하루 호출 수 | 하루 최소 용량 유지 시간(상한) | 방치된 건의 최악 지연 |
|---|---|---|---|
| 30분 고정 주기 | 48 | 약 12시간 | 30분 |
| 1시간 고정 주기 | 24 | 약 6시간 | 1시간 |
| 3시간 강제 + 깨어 있을 때 보정(채택) | 8 이하 | 약 2시간 이하 + 트래픽 시간 | 3시간(트래픽이 없을 때). 트래픽이 있으면 수 분 |
| 6시간 강제 + 깨어 있을 때 보정 | 4 이하 | 약 1시간 이하 + 트래픽 시간 | 6시간 |
| 60초 폴링 | 1440 | 24시간(정지 없음) | 1분 |

- "트래픽 시간"은 Producer 요청이 있는 동안 DB가 깨어 있는 시간이다.
- 최악 지연 3시간은 결정 1의 제안 기본값이다(Owner 확인 대상).

### 3.5 대안 비교

| 방식 | 판단 |
|---|---|
| 60초 폴링 Relay | 버림. 정지를 막는다 |
| DB 내부 스케줄러(pg_cron) 또는 LISTEN/NOTIFY 상시 연결 | 버림. 인스턴스를 상시 깨운다. 정본도 pg_cron을 MVP 기본 의존성으로 두지 않는다 |
| RDS Proxy 경유 연결 | 사용하지 않는 전제. Proxy가 유지하는 연결이 일시 정지를 막을 위험이 있다(NOT_RUN, 공식 문서·측정 필요) |
| 커밋 후 즉시 발행만 사용 | 버림. 프로세스 장애 시 유실된다. 보정 경로가 필요하다 |
| 3시간 강제 + 깨어 있을 때 보정 | 채택 |

### 3.6 숨은 비용

- 빠른 경로 발행 뒤 `published_at` 기록이 실패하면 보정이 같은 이벤트를 다시 보낸다. Consumer 멱등성으로 흡수한다(§6).
- 3시간 강제 보정 구간에서는 방치 건이 최대 3시간 지연된다. 트래픽이 없는 Producer 알림에 사용자 체감 지연이 생긴다.

### 3.7 보정 쿼리 규칙

```text
claim:  SELECT ... FROM outbox
        WHERE published_at IS NULL AND created_at < now() - interval '5 minutes'
          AND id <> ALL(:failed_ids)   -- 이번 실행에서 전송에 실패한 건. 처음에는 빈 배열
        ORDER BY created_at
        LIMIT 500
        FOR UPDATE SKIP LOCKED
send:   SendMessageBatch(최대 10건 단위)
mark:   UPDATE outbox SET published_at = now()
        WHERE id = ANY(:sent_ids) AND published_at IS NULL
반복:   한 호출에서 500건을 채우면 같은 호출 안에서 최대 60초 동안 다음 500건을 처리한다.
        시간 예산이 끝나면 남은 건은 다음 보정 시점에 처리한다.
```

- claim, send, mark는 한 트랜잭션이다. 최대 500건 묶음마다 새 트랜잭션을 열고, `published_at`을 기록한 뒤 커밋한다. 커밋 전까지 행 잠금이 유지되므로 다른 보정은 같은 행을 건너뛴다.
  - 도중에 죽으면 진행 중인 묶음만 되돌아간다. 앞서 커밋한 묶음은 그대로 남는다. 되돌아간 묶음에서 이미 보낸 건은 다시 나가며 Consumer가 흡수한다.
  - 큐 전송 중에도 DB 연결과 잠금을 잡고 있으므로 전송 제한 시간을 짧게 둔다. 전송에 실패한 건은 mark하지 않고 다음 보정에 맡긴다.
  - 전송에 실패한 건의 `id`는 그 실행이 끝날 때까지 메모리에 두고 같은 실행의 다음 조회에서 뺀다. 그래야 오래된 실패 건이 묶음을 다시 채우지 않고 뒤의 정상 건까지 처리한다. 이 목록은 저장하지 않으며, 다음 보정은 빈 목록으로 시작해 실패한 건을 다시 시도한다.
- 5분 유예로 빠른 경로가 진행 중인 행을 건드리지 않게 한다.
- 발행 완료 행은 7일 뒤 삭제한다(§4.6). 미발행 행은 삭제하지 않는다.

### 3.8 하트비트 소유와 IAM 경계

- 하트비트 항목: `notification-pipeline`의 `HEARTBEAT#<producer>` / `DB`, 속성 `dbTouchedAt`.
- 쓰기 주체: Producer 런타임 역할. 조건은 `dynamodb:LeadingKeys`로 자기 producer 키만 허용하고, 쓰기는 `dbTouchedAt < :now - 300`일 때만 한다.
- 읽기 주체: Relay 역할만 읽는다. Consumer와 Dispatch 역할은 접근하지 않는다.
- Relay는 보정 시점마다 하트비트를 DynamoDB에서 읽는다. DB를 깨우지 않고 판단한다.
- 확인 주기: 깨어 있을 때 보정은 Relay가 1분 주기로 하트비트를 읽어 판단하되 DB는 깨우지 않는다(DynamoDB 읽기만). 강제 보정은 3시간마다다. 하트비트 쓰기는 Producer 요청 경로에서 5분에 한 번 이하다.
- 결정 4 방식별 필요 여부: 방식 A(VPC Lambda)와 방식 B(VPC 밖 Lambda + Data API)는 Producer가 쓰는 하트비트와 Relay가 읽는 하트비트 사이에 cross-service IAM이 필요하다(D27). 방식 C(Producer 앱 안 보정)는 Producer 런타임이 자기 DB 접속 상태를 직접 알므로 하트비트와 cross-service IAM이 필요 없다.
- 선행 의존: Producer 역할의 cross-service 쓰기 IAM은 운영 세션(platform-infra)이 만든다(D27).

### 3.9 Relay의 VPC 접근 방식 (전환기 한정)

Relay Lambda가 Aurora에 접근하려면 VPC 안에 있어야 한다. 그러면 SQS 접근 경로가 필요하다. NAT는 금지다.

| 방식 | 구성 | 고정비 | 장단점 |
|---|---|---|---|
| A | VPC 안 Relay Lambda + SQS Interface Endpoint | 시간당 AZ당 과금 × 730h × AZ 2개 ≈ 약 20 USD 이상 | 독립 실행. 고정비가 가장 크다 |
| B | VPC 밖 Lambda + Aurora Data API | Data API 사용량 과금. 고정비 없음 | 깨움 특성과 단가를 측정해야 한다(NOT_RUN) |
| C | Producer 앱 안에서 보정 실행 | 추가 고정비 없음 | Producer 배포와 결합된다. 전환기 한정이며 Aurora 제거 시 소멸 |

- 추천: C(전환기 한정). 고정비가 없고 Aurora 제거 때 함께 없어진다. 결정 4(§16, 제안 기본값). 앱이 0대로 줄 수 있는 환경에서는 아래 조건을 함께 지켜야 한다.
- 주력 경로(DynamoDB Producer, §4)는 VPC 밖 Lambda가 공용 엔드포인트로 SQS·DynamoDB에 접근하므로 이 비용이 없다.

#### 방식 C에서 앱이 0대일 때

앱 안의 주기 실행은 앱이 0대이면 멈춘다. 3시간 강제 보정도 함께 멈추므로, 놓친 건이 다음 요청으로 앱이 켜질 때까지 기한 없이 남는다. 그래서 강제 보정을 앱 안의 타이머에만 맡기지 않는다.

| 방법 | 내용 | 판단 |
|---|---|---|
| 1. 앱 밖의 스케줄이 회수를 깨움 | 3시간마다 같은 앱 배포물을 회수 전용으로 한 번 실행하고 끝낸다 | 추천 |
| 2. 0대로 줄이기 전에 남은 건 확인 | 새 요청을 막고, 미발행 건을 모두 보낸 뒤 0건일 때만 줄인다 | 버림 |

- 추천 이유: 앱이 왜 꺼졌는지와 관계없이 회수가 돈다. 비정상 종료나 강제 종료로 남은 건도 최대 약 3시간 안에 다시 시도한다.
- 방법 2를 버리는 이유: 정상적으로 줄일 때만 확인된다. 큐 장애 중에는 남은 건이 비지 않아 앱을 줄이지 못하거나, 남긴 채 줄여야 한다.
- 버리는 것: 앱이 꺼져 있어도 하루 최대 8번 실행하고 DB를 깨운다. 깨움 상한은 §3.4와 같다. 1회 실행 비용은 측정하지 않았다(UNKNOWN).

방법 1의 요구:
- 강제 보정은 이 스케줄 하나만 맡는다. 앱은 빠른 경로와 깨어 있을 때 보정만 한다. 그래야 강제 보정이 두 번 돌지 않는다.
- 실행은 앱의 현재 대수에 의존하지 않는다. 꺼져 있을 수 있는 앱에 HTTP 요청을 보내는 것만으로는 부족하다.
- 회수 규칙은 §3.7을 그대로 쓴다. 앱의 보정과 겹쳐도 행 잠금이 같은 행의 동시 처리를 막고, 남는 중복은 Consumer가 흡수한다.
- 회수 실행은 요청을 받지 않고, 처리 뒤 DB 연결을 닫고 끝난다. 시작할 때 마이그레이션과 앱의 다른 예약 작업을 실행하지 않는다.
- 회수 실행은 앱과 다른 전용 권한을 쓴다. Outbox 테이블의 조회·갱신과 수신 큐 전송만 허용한다. 업무 테이블, 스키마 변경, 다른 큐는 허용하지 않는다(§15.4). 지표 전송 권한은 §15.4의 "지표 전송 권한" 행을 따른다.
- 발행 전에 가장 오래된 미발행 나이를 재서 "회수 직전 나이" 지표로 남긴다. 앱이 재는 미발행 나이와 이름과 임계를 나눈다. 정상 회수에서도 약 3시간까지 나오기 때문이다(§11.3).
- 남은 건을 오류 없이 모두 처리하면 성공 신호 1건을 남긴다. 보낼 건이 없어도 성공이다. 전송에 실패한 건이 있거나 시간 예산 때문에 남긴 건이 있으면 성공 신호를 남기지 않는다.
- 새 서비스나 저장소는 만들지 않는다. 스케줄과 실행 권한만 더한다(§15.4).

방식 C 자체와 결정 4의 제안 기본값은 바뀌지 않는다. 앱이 항상 1대 이상인 환경에서도 같은 스케줄을 쓴다. 환경마다 회수 방식이 달라지지 않게 하기 위해서다.

### 3.10 PostgreSQL Outbox 호환 계약

- 호환 계약: Outbox 행의 필드, `event_id` 생성 시점, `published_at` 규칙, 재생 절차는 DynamoDB Outbox 항목과 같은 의미를 가진다(§4.6).
- 현황: 공통 모듈에 PostgreSQL Adapter가 없다(§4.7). 공통 모듈로 이 경로를 쓰려면 Adapter를 먼저 만들고 공통 계약 시험을 통과해야 한다.
- 재발행 기한 기록(§6.3, 확장 E-3): PostgreSQL 경로에도 첫 발행 시도 시각 `first_attempt_at`이 필요하다. §3.7의 claim 트랜잭션에서 시도 횟수가 0에서 1이 되는 임대에만 현재 시각을 쓴다(조건식 전체: 갱신 전 값 기준 `attempt = 0 AND first_attempt_at IS NULL`). 그 밖의 임대에서는 쓰지 않는다. 시도 1회 이상인데 값이 없는 옛 행은 채우지 않는다(E-4가 DEAD로 옮긴다). 이 열이 없으면 재발행 기한을 판정할 수 없다. 기한 초과 항목을 발행 대상에서 빼는 규칙(확장 E-4)도 같은 claim에서 적용한다. 적용 범위는 알림 Producer의 Outbox 테이블뿐이다(E-3와 같다).
- 행 잠금과 계약 시험의 관계: §3.7의 행 잠금은 트랜잭션이 열려 있는 동안만 동시 처리를 막지만, 공통 계약 시험은 임대를 저장하고 완료 때 세대(fence)를 비교할 것을 요구하므로 §3.7만으로는 계약 시험을 통과하지 못한다(O-12).
- Producer는 두 저장소 중 하나의 Outbox만 쓴다. Dual Write는 금지다(ADR-0027).

## 4. (b) DynamoDB Streams 실패 복구와 오래된 미발행 재처리 (주력 경로)

### 4.1 결론

- 기록·임대·재시도·종료는 공통 Outbox 모듈(§4.7)의 규칙을 그대로 쓴다. 이 설계가 따로 정하지 않는다.
- Streams는 Relay를 깨우는 신호로만 쓴다. Streams 레코드의 내용을 직접 발행하지 않고 `runOnce`를 호출한다. 임대 없이 발행하면 모듈의 완료 기록(`markPublished`)을 할 수 없기 때문이다.
- Streams가 놓친 건과 재시도 대기 건은 10분 주기 보정이 같은 `runOnce`로 회수한다.
- SQS 발행 묶음(SendMessageBatch)은 항목별 결과로만 완료를 표시한다. 성공한 항목만 발행 완료로 기록한다. 실패한 항목과 응답에 없는 항목은 발행 실패로 남겨 모듈의 재시도 경로(RETRY_WAIT)로 돌린다. 묶음 전체를 완료로 표시하지 않는다(검수 MINOR-11).

### 4.2 Streams 설정 기준

| 설정 | 값(제안) | 이유 |
|---|---|---|
| FilterCriteria | `status = PENDING`인 NewImage만 | 임대·완료 갱신으로 다시 깨어나지 않는다. 신규 기록과 DEAD 재처리에서만 깨어난다 |
| MaximumRetryAttempts | 3 | 일시 오류를 짧게 재시도한다 |
| MaximumRecordAgeInSeconds | 3600 | 오래된 신호는 버린다. 항목은 테이블에 남아 보정이 회수한다 |
| ParallelizationFactor | 1 | 동시에 도는 Relay 수를 줄인다. 발행 순서는 보장하지 않는다(§6.5) |
| Bisect, 부분 실패 보고, 실패 목적지 큐 | 쓰지 않는다 | 레코드 단위로 처리하지 않는다. 발행 실패는 항목의 RETRY_WAIT·DEAD에 남는다 |

### 4.3 색인 보정

- 보정 색인은 모듈의 due 색인 1개를 쓴다. `gsi_pk = DUE#<shard>`, `gsi_sk = <due_at>#<event_id>`이고 투영은 ALL이다.
- 주기는 10분이다(권장 범위 5~15분). 전환기 규칙(§3.3)과 무관하며 Aurora를 깨우지 않는다.
- 샤드 수는 환경별 Outbox 테이블마다 값 하나다. 기록하는 앱, Relay, 측정 함수, 운영자 재처리가 모두 같은 설정값을 쓴다. 값이 다르면 일부 샤드를 아무도 읽지 않아, 그 이벤트는 발행되지 않고 미발행 나이 알람에도 잡히지 않는다.
- 샤드 수 변경은 설정 변경이 아니라 이주 작업이다. 이미 기록된 항목의 색인 키가 옛 샤드 수로 정해져 있기 때문이다. 이주 절차는 변경이 필요할 때 따로 정한다.
- 유예 시간은 두지 않는다. Streams 실행과 보정이 겹쳐도 임대가 한쪽에만 주어진다.
- 색인은 최종 일관성이다. Streams가 깨운 실행이 방금 쓴 항목을 못 볼 수 있다. 그 항목은 다음 신호나 보정이 회수하므로 최대 약 10분 늦을 수 있다. 이 10분은 막힌 항목이 없을 때만 성립한다(재개 위치 항목 참고).
- `runOnce` 한 번은 정한 건수(`limit`)까지만 처리한다. 남은 건은 다음 신호나 보정이 이어 처리한다. `limit`은 Streams 배치 크기 이상으로 둔다.
- 재개 위치는 어댑터 인스턴스 메모리에만 있다(샤드당 하나, 정합성에 쓰지 않는다). 실행마다 새 어댑터를 만드는 Lambda에서는 재개 위치가 실행 사이에 남지 않는다. 그러면 샤드 앞쪽에 막힌 항목이 많을 때 같은 샤드의 정상 건이 여러 실행 동안 밀릴 수 있다. 측정(foundation-outbox README, 검증 범위): 샤드 9·상한 10·샤드마다 막힌 항목 240건이면 새 어댑터 실행 3회 모두 발행 0건이고 `stalled()`가 true다. 같은 상황에서 어댑터를 유지하면 두 번째 실행에 나간다. 막힌 항목이 199건이면 새 어댑터 한 실행에 전부 나간다. 재개 위치를 저장소에 남기는 방식은 스키마·권한 변경이 필요해 이번 설계에 넣지 않았다(§17).
- 재시도 대기 시간이 지나도 다음 신호나 보정이 와야 집힌다. 실제 재시도 간격은 설정값보다 최대 약 10분 길다.
- 샤드 수를 10으로 두면 조회 페이지 상한(`maxPagesPerClaim`)은 11 이상이어야 한다. 모듈 기본값 10으로는 생성자가 거부해 기동하지 못한다. 11은 최솟값이며, 올릴 때는 claim 한 번의 시간이 임대 시간보다 충분히 짧은지 다시 계산한다.

### 4.4 복구 시나리오

| 시나리오 | 동작 |
|---|---|
| Relay Lambda 일시 오류 | Streams 재시도 후 보정이 회수 |
| 24시간 넘게 Relay 중단 | Streams 신호는 사라지지만 항목이 색인에 남아 있어 보정이 회수 |
| 특정 항목만 계속 실패 | RETRY_WAIT를 거쳐 시도 한도에서 DEAD. 운영자가 원인을 고친 뒤 `requeueDead`로 재처리한다. 재처리 전에 §6.3의 재발행 기한(P + 14일)을 판정한다. 기한 안이면 처리 이력(ProcessedEvent)을 확인하고 재처리한다. 기한을 넘었거나 P를 모르면 자동 재처리하지 않고 사람이 정본을 확인한다. DEAD 건은 발행기가 실패로 돌려준 건이라 실제로는 큐에 도착했을 수 있다 |
| 손상된 항목 | 모듈이 격리해 뒤 항목을 막지 않는다. 격리된 이벤트는 스스로 발행되지 않으므로 격리 건수 알람(§11.3)으로 찾고, 고친 뒤 `releaseQuarantined`로 되돌린다. 되돌린 직후 Relay를 한 번 실행한다. 옛 `due_at`이 그대로 살아나므로, 바로 발행하지 않으면 미발행 나이 알람이 울린다 |
| 막힌 항목이 많아 발행이 멈춤 | §11.3 정체 알람(`stalled()`)으로 확인. 새 어댑터 실행에서는 샤드 앞쪽 막힌 항목 때문에 같은 샤드의 정상 건이 여러 실행 동안 밀린다(§4.3) |
| Relay가 매번 예외로 끝나거나 한 샤드만 막힘 | 실행 요약이 없거나 다른 샤드의 발행에 가려진다. §11.3 미발행 나이 알람으로 확인 |
| 발행 후 완료 표시 실패 | 중복 발행 가능. Consumer 멱등성으로 흡수 |

### 4.5 숨은 비용

- Streams와 GSI를 함께 쓰므로 쓰기가 늘어난다. 항목마다 기록, 임대, 완료에 쓰기가 한 번씩 들고 색인 쓰기가 따라온다. 모듈은 임대와 완료도 트랜잭션으로 쓰므로 일반 갱신보다 비싸다. §12 추정에는 이 비용이 따로 잡혀 있지 않다.
- DynamoDB 쪽 보정은 DB 깨움과 무관하므로 Aurora 비용을 늘리지 않는다.

### 4.6 Outbox 보존과 TTL (정본 distributed-consistency §5 반영)

- 발행 완료 항목: TTL 7일 후 삭제. 감사·재현 목적의 최소 기간. 모듈 확장 E-1이 필요하다(§4.7).
- 미발행 항목: TTL을 걸지 않는다. 삭제는 알람 확인 뒤 운영 절차로만 한다.
- 재생(replay): 같은 `event_id`로 다시 발행한다. Consumer가 ProcessedEvent로 걸러낸다. 재생 절차는 Runbook으로 둔다(§11.2).
- 결정적 event ID: Outbox 행을 만들 때 `event_id`를 생성하고, 재발행 때 바꾸지 않는다(정본 envelope §6).
- TTL 삭제는 지연될 수 있으므로 TTL로 발행 여부를 판단하지 않는다.

### 4.7 공통 Outbox 모듈 현황 (2026-12-23, platform-services dev `537dca29138be932774a9ca2a23ff71b50c2278b` 확인)

`platform-core/foundation-outbox`(RPL-599, PR #128·#129·#131·#133·#135·#140·#142)가 dev에 병합돼 있다. 라이브러리이며 아직 어떤 앱도 쓰지 않는다.

| 구분 | 항목 |
|---|---|
| 있음 | 기록·Relay Port, DynamoDB Adapter, 기준 구현용 InMemory Adapter(운영용 아님), 모든 Adapter가 통과해야 하는 공통 계약 시험 |
| 있음 | Relay 실행기 `OutboxRelayRunner.runOnce(limit, relayId)`. 호출할 때만 한 번 돈다. 스스로 주기 실행하지 않는다 |
| 있음 | 정체 신호: 실행 요약의 `deadlineReached`, `emptyClaimLimitReached`, `stalled()`(platform-services PR #148, 커밋 `088dbe9ecf4b67c45c9424c4a981c484a051e8e5`, dev 병합 확인) |
| 있음 | DEAD 조회(`listDead`)와 명시 재처리(`requeueDead`). 자동 재처리는 없다 |
| 있음 | 손상 항목 격리와 복구(DynamoDB Adapter). §6.3의 Consumer Quarantine과 다른 기능이다 |
| 없음 | PostgreSQL Adapter, SQS 발행 구현, Consumer, 앱 연결, Streams 연결, 주기 실행, 테이블·색인 생성, 발행 완료 항목 TTL |

#### 설계와 모듈의 차이 정리 (O-11)

원칙: 병합되고 시험된 공통 모듈에 설계를 맞춘다. 아래 "정리"는 §4.1~§4.4에 반영했다.

| 항목 | 이전 설계 | 모듈 구현 | 정리 |
|---|---|---|---|
| 색인 키 | `pending_shard` + `created_at` | `DUE#<shard>` + `<due_at>#<event_id>` | 모듈을 따른다 |
| 색인에 있는 항목 | PENDING만 | PENDING, RETRY_WAIT, LEASED. DEAD·QUARANTINE은 같은 색인의 별도 파티션 | 모듈을 따른다 |
| 상태 | PENDING, 발행 완료 | PENDING, LEASED, RETRY_WAIT, PUBLISHED, DEAD | 모듈을 따른다. Dispatch 상태(§7.1)와는 다른 상태다 |
| 유예 | 5분 | 없음. `due_at`이 지나면 바로 임대 | 모듈을 따른다. 겹침은 임대가 막는다 |
| Streams 처리 | 레코드를 직접 발행 | 특정 항목을 지정해 임대하는 기능이 없다 | Streams는 깨우는 신호로만 쓴다 |
| 샤드 수, 페이지 상한 | 샤드 10. 상한 없음 | 샤드 수는 호출자 지정. 상한 기본 10, 샤드 수 + 1 미만은 거부 | 샤드 10이면 상한 11 이상 |
| 시도 한도, 대기, 임대 시간 | 없음 | 기본값 없음. 호출자 지정 | RPL-579가 정한다. §7의 5회·60초는 발송(Dispatch) 값이라 그대로 쓰지 않는다 |

#### 알림 요구를 만족하는지

| 요구 | 판단 |
|---|---|
| 시각 예약 발송 | 만족. 예약은 Outbox가 아니라 §5.4·§8의 예약 정본과 포인터가 맡는다. 모듈의 `due_at`은 기록 시각에서 시작하며 미래 시각을 지정할 수 없지만 그럴 필요가 없다 |
| 발행 재시도 | 만족. 영구 실패도 시도 한도까지 재시도한 뒤 DEAD가 된다. 낭비지만 결과는 같다 |
| 중복 방지 | 만족. 같은 `event_id`는 한 번만 기록되고 임대로 동시 발행을 막는다. 남는 중복은 Consumer가 흡수한다(§6) |
| 발행 완료 항목 7일 뒤 삭제(§4.6) | 불만족 → 확장 E-1 |
| 발행 완료 항목 재생(§4.6, §11.2) | 불만족 → 확장 E-2 |
| 재발행 기한 판정(§6.3) | 불만족 → 확장 E-3 |
| 기한 초과 항목의 발행 차단(§6.3) | 불만족 → 확장 E-4 |

#### 모듈에 필요한 최소 확장 (구현하지 않음)

- E-1 만료 시각 기록: 완료 기록 때 호출자가 정한 보존 기간으로 숫자(epoch 초) 만료 속성을 쓴다. 지금 `published_at`은 문자열이라 DynamoDB TTL에 쓸 수 없다. 없으면 완료 항목이 계속 쌓인다.
- E-2 완료 항목 재처리: 운영자가 PUBLISHED 항목을 세대 조건으로 PENDING에 되돌린다. 지금 `requeueDead`는 DEAD만 받는다. E-1의 만료 속성도 함께 지워야 재처리 중 삭제되지 않는다.
- E-3 첫 발행 시도 시각: 시도 횟수가 0에서 1이 되는 첫 임대 커밋 때만 `first_attempt_at`(P)을 쓴다. 이미 있으면 덮지 않는다. 시도 1회 이상인데 P가 없는 옛 항목은 채우지 않는다(E-4가 막는다). 재처리, DEAD 재처리, redrive, 저장소 전환에서 바꾸지 않는다. 지금 Outbox 항목에는 시도 횟수(`attempt`)만 있고 시각이 없다(ADR-0030 §7.2). 근거: DEC-212(N3), ADR-0030 I-12. P는 SQS 메시지 속성 `first_attempt_at`에도 실어 보낸다(§6.3). 이벤트 본문 계약(event-envelope)은 바꾸지 않는다. 적용 범위는 Producer 단위다. 알림 Producer의 Outbox 테이블(§5.0 정본)만 대상이며, 감사 등 다른 Producer에는 이 판정을 걸지 않는다. 한 테이블에 알림과 비알림 항목을 섞는 구성은 v1에서 허용하지 않는다. 섞어야 할 일이 생기면 항목 단위 표시를 새로 설계한다(이 설계에 없다). 구현은 이 설계 범위 밖이다.
- E-4 기한 초과 항목의 발행 차단: 발행할 항목을 고를 때(자동 재시도, 정기 복구, 운영자 재처리 모두) P + 14일을 넘긴 항목은 발행하지 않고 DEAD(사유: 기한 초과)로 옮긴다. 시도 1회 이상인데 P가 없는 항목도 같은 방식으로 DEAD(사유: 첫 시도 시각 없음)로 옮긴다. 이 경우 P가 늦게 기록되어 기한을 뒤로 미루는 일을 막는다. 기한 초과 DEAD와 첫 시도 시각 없음 DEAD는 `requeueDead`로 되돌리지 않는다(확장 E-5). 사람이 정본을 확인한 뒤 폐기하거나 별도로 판단한다. PostgreSQL 경로(§3.10)에도 같은 규칙을 쓴다. 모듈에 없는 기능이라 구현 전 확장이다. 근거: DEC-212(N3), ADR-0030 I-12. 구현은 이 설계 범위 밖이다.

- E-5 `requeueDead` 거부 조건: 다음 DEAD는 되돌리지 않는다(사실 기준, 사유 값과 무관): P가 없는 항목(`first_attempt_at` 속성 없음), P + 14일을 넘긴 항목. 되돌리기 시점의 현재 시각으로 판정한다. `dead_reason`(새 속성, DEAD로 옮길 때 사유를 저장)은 기록과 표시용이며 판정에 쓰지 않는다. 사유 없이 DEAD가 된 옛 항목도 사실 기준으로 거부된다. PostgreSQL 경로(§3.10)에도 같은 규칙을 쓴다. 발행 대상 선택의 순서는 E-4 기한 판정을 최대 시도 판정보다 먼저 하는 것이다. 두 조건이 겹치면 사유는 '기한 초과' 또는 '첫 시도 시각 없음'으로 기록한다. 되돌리기 안전성은 순서와 무관하다(사실 조건이 거부하므로). 근거: 현재 모듈 코드(`DynamoOutboxAdapter.requeueDead`, platform-services origin/dev 2026-12-28 확인)는 상태가 DEAD이고 세대가 맞으면 `attempt`를 0으로 되돌리며 사유를 보지 않는다(`#att = :zero`). 되돌리면 P가 없는 항목이 첫 발행으로 보여 E-3가 현재 시각을 P로 쓴다. 거부된 건은 사람이 정본을 확인해 폐기하거나 별도 절차로 판단한다. 구현은 이 설계 범위 밖이다.

PostgreSQL Adapter는 전환기 경로(§3)를 실제로 쓸 때만 필요하다. SQS 발행은 모듈의 `OutboxPublisher`를 구현하는 일이며 모듈 확장이 아니다.

#### 정체 신호 (dev 병합 확인)

platform-services PR #148(커밋 `088dbe9ecf4b67c45c9424c4a981c484a051e8e5`)이 dev(`537dca2`)에 병합돼 있다. 실행 요약에 `deadlineReached`, `emptyClaimLimitReached`, `stalled()`가 있다. `stalled()`는 조회 한도를 다 쓰고도 한 건도 발행하지 못했다는 뜻으로, 할 일이 없는 상태와 구분된다. §11.3 정체 알람의 원천으로 쓴다. 지표 전송은 Relay를 실행하는 쪽(RPL-579)이 만든다.

## 5. (c) DynamoDB 접근 패턴, 테이블, GSI, 조건부 쓰기 (주력 경로)

### 5.1 결론

- 물리 테이블 2개: `notification-core`, `notification-pipeline`.
- GSI 2개, 모두 sparse(조건 속성이 있는 항목만 인덱싱).
- 고유성은 조건부 쓰기(`attribute_not_exists`, 버전 비교)로 보장한다.
- 원자 기록은 TransactWriteItems(최대 100항목, 두 테이블 가능)로 묶는다.
- 이 절이 스키마 동결본이다. 레인 B~F는 소비만 한다. 스키마를 바꾸려면 이 문서를 먼저 고친다.

### 5.2 테이블 `notification-core`

| 엔터티 | pk | sk | 주요 속성 | 고유성·조건 |
|---|---|---|---|---|
| Intent | `INTENT#<scopedKeyHash>` | `META` | intent_id, scoped_business_key, recipient_id, product, template_key, template_version, params, expires_at, schedule_id, schedule_version, status, ttl(보존 기간은 §19.2 결정 2) | `attribute_not_exists(pk)` |
| ProcessedEvent | `EVT#<event_id>` | `CONSUMER#<name>` | payload_hash, outcome, first_seen_at, ttl | `attribute_not_exists(sk)` |
| Quarantine | `QUAR#<event_id>` | `CONSUMER#<name>` | reason_code, payload_hash, source_meta(본문 없음), first_seen_at, ttl 90일 | `attribute_not_exists(sk)` |
| Inbox | `USER#<recipient_id>` | `INBOX#<cursor>` | intent_id, title_key, body_params_ref, deep_link_key, read_at, gsi1 속성, ttl(생성 시각 + 90일) | 읽음 전이는 `read_at` 미존재 조건 |
| Preference | `USER#<recipient_id>` | `PREF#<product>#<channel>` | enabled, version, updated_at | 버전 조건 갱신 |
| Push Subscription | `USER#<recipient_id>` | `PUSH#<endpoint_hash>` | subscription_id, session_id, status(active/inactive), gen(숫자. 상태가 바뀔 때마다 서버가 1 올린다), endpoint_ciphertext, p256dh_ciphertext, auth_ciphertext | 소유 이전은 §9.4 트랜잭션. 등록·해지는 gen 조건을 쓴다(§9.4). inactive로 바꾸는 모든 경로(해지, 세션 폐기, 소유 이전, 404·410, 발송 직전 재검증)에서 암호문 3개를 같은 쓰기로 지우고 키·status·gen만 남긴다(§9.4). TTL 속성은 없다. 해지 기록의 삭제 시점은 §19.2 결정 3(미결)을 따른다 |
| Endpoint 소유 | `PUSHEP#<endpoint_hash>` | `OWNER` | account_id, subscription_id, version | 전역 고유. 소유 이전은 같은 트랜잭션 |
| Session 역인덱스 | `SESS#<session_id>` | `PUSH#<endpoint_hash>` | account_id | 세션 상태 질의와 구독 비활성화에 사용 |
| Session 상태 | `SESS#<session_id>` | `STATE` | status(active/revoked), revoked_at, source_event_id | 이벤트로만 갱신 |
| 탈퇴 표시 | `USER#<recipient_id>` | `ACCOUNT_CLOSED` | closed_at, source_event_id | 등록 ConditionCheck가 `attribute_not_exists`로 확인한다. 쓰는 주체와 근거 이벤트는 선행 계약 필요(§9.4 (d)). 삭제 시점은 §19.2 결정 3(미결). 계정 상태 판정에 쓰지 않는다(§9.4 (e)) |
| 억제 목록 | `SUPPRESS#<channel>#<address_hash>` | `META` | account_id, reason(bounce/complaint/manual), created_at | 조건부 생성. 계정·주소 원문은 저장하지 않는다 |

- 계정 상태와 연락처는 이 테이블에 저장하지 않는다. 복제하지 않는다(DEC-093). 발송 직전 조회로만 얻는다(§9.1). 결정 12 승인, 2026-12-23. DEC-093 해석은 확인 필요. 예외 해석: 탈퇴 표시(`ACCOUNT_CLOSED`, §9.4 (e))는 탈퇴 사실 한 비트이며 계정 상태가 아니라고 본다(Owner 확인 대기).
- `cursor`는 `<created_at_ms>#<ulid>` 형식으로 정렬 가능하게 한다.
- `scoped_business_key` = `<product>#<tenant>#<template_key>#<recipient_id>#<producer_business_key>`. `event_id`는 넣지 않는다. 같은 사실이 새 `event_id`로 재발행돼도 알림은 한 번만 만든다.
- 키에는 `scoped_business_key`의 해시만 쓴다. 원문은 Intent 속성에 둔다.

GSI1 `unread-by-user` (sparse, core):
- `gsi1_pk = UNREAD#<recipient_id>`, `gsi1_sk = <cursor>`.
- `read_at`이 없을 때만 설정하고 읽음 처리 때 제거한다.
- 미읽음 수는 `Select: COUNT` 질의로 얻는다. Inbox TTL(보존 기간)로 크기를 제한한다.

### 5.3 테이블 `notification-pipeline`

| 엔터티 | pk | sk | 주요 속성 | 고유성·조건 |
|---|---|---|---|---|
| Dispatch | `DISPATCH#<intent_id>` | `CH#<channel>#D#<dest_hash>` | status, fence, attempt, lease_until, next_at, provider_ref, last_error_code, version, dispatch_key | 생성은 `attribute_not_exists`. 갱신은 fence 조건 |
| Schedule 정본 | `SCHED#<schedule_id>` | `META` | status(ACTIVE/FIRED/CANCELLED), version, fire_at, source_version, source_aggregate, fired_version, cancelled_after_fire, template fields, ttl | §6.5, §8 조건 |
| Schedule 포인터 | `SCHEDDUE#<shard>` | `<fire_at_iso>#<schedule_id>` | version(포인터가 가리키는 정본 version), fire_at | 발화 때 삭제. 정본과 다르면 정리 |
| Dispatch due 포인터 (GSI1) | `DUE#<shard>` | `<next_at>#<dispatch_key>` | status | sparse(아래) |
| 하트비트 | `HEARTBEAT#<producer>` | `DB` | dbTouchedAt | 쓰기 주체·읽기 주체 분리(§3.8) |

- `dest_hash`: 이메일은 `HMAC-SHA256(KMS 키, account_id)`로 만든다. 주소를 저장하지 않으므로 해시에서 주소를 얻을 수 없다. Web Push는 `SHA-256(endpoint)`다.
- GSI1 `dispatch-due` (sparse, pipeline): `status`가 `pending`, `retry_wait`, `leased`, `sending`일 때만 `gsi1_pk = DUE#<shard>`, `gsi1_sk = <next_at>#<dispatch_key>`. `shard = hash(dispatch_key) mod 10`. `sending`이 포함된 이유는 만료된 `sending`을 찾기 위해서다(§7.2).
- 예약 포인터 샤드는 `SCHEDDUE#<shard>`(0~9)로 나눈다. 샤드마다 `sk < now#` 범위로 조회한다.
- 포인터 TTL은 `fire_at + 30일`이다. 정리 목적뿐이며 TTL 삭제는 지연되므로 발화 판단에 쓰지 않는다. 정본 TTL은 종결 뒤 400일이다(O-10 결정 전 미확정, §19).

### 5.4 예약 정본과 포인터의 규칙

| 연산 | 트랜잭션 구성 |
|---|---|
| 생성 | META 조건부 생성(§6.5) + 포인터 생성. 한 트랜잭션 |
| 시각 변경(fire_at 변경) | META 조건(status = ACTIVE, version = n) 갱신(version n+1, fire_at 변경) + 옛 포인터 삭제 + 새 포인터 생성. 한 트랜잭션 |
| 내용 변경(시각 불변) | META 조건(status = ACTIVE, version = n) 갱신(version n+1) + 포인터 Update(version = n+1). 한 트랜잭션. 포인터 키에는 Update만 쓰고 Delete를 같이 넣지 않는다. TransactWriteItems는 같은 키의 중복 작업을 거부한다 |
| 취소(발화 전) | META 조건(status = ACTIVE, version = n) → CANCELLED(version n+1) + 포인터 삭제. 한 트랜잭션 |
| 취소(발화 후) | META 조건(status = FIRED, source_version < :v) → `cancelled_after_fire = true`, `source_version = :v`. status(FIRED)·version·fire_at·fired_version은 바꾸지 않고 포인터도 만들지 않는다. 대기 중 Dispatch는 §9.1에서 suppressed |
| 발화 | §8.2. 강한 일관성 읽기 후 한 트랜잭션: 포인터 Delete(조건 version = v) + META Update(조건 status = ACTIVE, version = v, fire_at 일치 → FIRED) + Intent·Inbox·Dispatch Put |

- 이벤트로 들어온 생성·변경·취소에는 위 조건에 더해 §6.5의 `source_version` 조건이 항상 붙는다. 발화 뒤의 시각·내용 변경은 `status = ACTIVE` 조건에서 거부되며 META와 포인터를 바꾸지 않는다.
- 한 트랜잭션 안에서 같은 키에 두 작업을 넣지 않는다. 발화 트랜잭션은 포인터 키와 META 키를 각각 한 번씩만 쓴다.

### 5.5 TransactWriteItems 경계

| 트랜잭션 | 항목 | 크기 |
|---|---|---|
| Consumer 원자 기록 | ProcessedEvent, Intent, Inbox(In-App 켜짐 시), Dispatch(채널 수만큼) | 메시지당 보통 3~6 항목 |
| 예약 발화 | 포인터 Delete, META Update, Intent, Inbox, Dispatch | 보통 4~7 항목 |
| 소유 이전(Push) | PUSHEP OWNER, 이전 소유자 PUSH, 새 PUSH | 3 항목 |
| 읽음 처리 | Inbox 갱신 | 1 항목 |
| 전체 읽음 | 커서 이하 미읽음을 100항목 단위 여러 트랜잭션 | 대량이면 비동기 반복 |

- 채널 수는 최대 3(Email, In-App, Web Push)이다. 100항목을 넘으면 실패로 두고 DLQ로 보내 원인을 확인한다.

### 5.6 숨은 비용

- 트랜잭션은 쓰기 비용이 두 배다.
- 샤드 10개는 핫 키 회피 기본값이다. 측정 뒤 조정한다.

## 6. (d) Consumer 멱등성, 검증 실패, 원자 기록, ACK 시점

### 6.1 처리 순서

```text
1. 봉투 검증: 필수 필드, schema_version 지원 여부, event_type allowlist
   - 실패하면 ACK하지 않는다. 배치 실패로 보고해 재수신하고, maxReceiveCount 뒤 DLQ로 간다 (§6.2)
   - 미지원 event_type/schema_version도 같은 경로다. 배포 순서(§6.4)로 막는다
2. payload 검증: 템플릿별 허용 키와 타입(allowlist), 금지 패턴(§9.2)
   - 실패하면 같은 경로(DLQ)로 보낸다
3. 순서 규칙(§6.5): 예약 관련 이벤트는 source_version 조건으로 판단
4. TransactWriteItems:
   a. ProcessedEvent(EVT#event_id, CONSUMER#name) 조건부 생성
   b. Intent 조건부 생성(scoped_business_key 해시)
   c. Inbox 생성(In-App 설정이 켜진 경우에만)
   d. Dispatch 생성(채널별, 조건부)
5. 4가 ConditionalCheckFailed면 원인 분기:
   - ProcessedEvent 존재 + payload_hash 동일: 중복. 성공으로 보고 ACK
   - ProcessedEvent 존재 + payload_hash 다름: 무결성 위반. Quarantine 항목(§6.3)을 남기고 ACK. ACK 뒤에는 SQS에도 본문이 남지 않는다(§6.3, §17)
   - Intent만 존재: 같은 사실의 다른 event_id. 중복으로 보고, ProcessedEvent를 단독 조건부 기록(멱등)한 뒤 ACK
6. 성공 시 ACK(SQS DeleteMessage)
```

### 6.2 부분 배치 실패와 DLQ

- SQS ESM의 `ReportBatchItemFailures`를 켠다. 실패한 `messageId`만 반환한다.
- 가시성 제한 시간은 함수 제한 시간의 6배 이상으로 한다.
- `maxReceiveCount = 5`를 넘으면 DLQ로 간다. DLQ가 검증 실패 메시지의 최종 격리 장소다.
- 일시 실패(DynamoDB 조절 오류, 네트워크)는 재수신으로 처리된다. 검증 실패도 같은 경로다. 재수신 5회는 의도된 비용이다.
- 봉투가 파싱되지 않는 메시지도 ACK하지 않는다. 본문 보관은 DLQ가 맡는다.

### 6.3 Quarantine과 ProcessedEvent 보존

- Quarantine(무결성 위반)은 `QUAR#event_id` 항목에 reason_code, payload_hash, 원천 메타데이터(producer, event_type, occurred_at)를 남긴다. 본문은 저장하지 않는다. TTL 90일. 원본 대조는 Producer Outbox 원본과 해시 비교로만 한다(§11.2). ADR-0023 §4와의 차이는 §17에 적는다.
- payload_hash(제안값): SHA-256(정규화한 payload JSON. 키 정렬, UTF-8). payload에는 식별자와 템플릿 파라미터만 있고 주소·본문이 없으므로 평문 해시로 충분하다고 본다. Architecture 검수에서 확인한다.
- ProcessedEvent TTL은 30일이다(처리 기록 보존 D, 최초 기록 시각 T0 기준). 근거는 ADR-0030 I-12 식 R + Q ≤ P + D다. 재발행 허용 기한 R − P ≤ 14일, DLQ 보존 Q = 14일, 여유 2일이므로 D ≥ 14 + 14 + 2 = 30일이다. 표준 큐의 만료는 원래 enqueue 시각 기준이라 수신 큐 보존 4일을 더하지 않는다. 결정: DEC-212(N3, 2026-12-26 Owner, 추천안 A로 해석).
- 재발행 기한(DEC-212 N3, 추천안 A로 해석). 한 `event_id`의 첫 발행 시도 시각을 P라 한다. 재발행(자동 재시도, 정기 복구, DEAD 재처리 `requeueDead`, DLQ redrive, 재생)의 마지막 큐 진입 시각을 R이라 한다. R이 P + 14일 이내일 때만 자동 또는 운영자 재발행을 한다.
  - P는 Outbox 항목의 `first_attempt_at`이다. 시도 횟수가 0에서 1이 되는 첫 임대 커밋 때만 쓰고, 재처리·DEAD 재처리·redrive·저장소 전환에서 바꾸지 않는다(확장 E-3, §4.7). 발행 직전 시각보다 이르므로 보수적이다.
  - P가 없고 시도 횟수가 0이면 첫 발행 전이므로 기한이 없다. P가 있으면 시도 횟수와 관계없이 기한을 판정한다.
  - P의 출처는 Outbox 기록과 메시지 속성 두 곳이다. 둘 다 있으면 더 이른 값을 쓴다. 메시지 속성은 전송 메타데이터이고 Outbox 기록이 정본이다. 속성 값이 형식에 맞지 않거나 현재 시각보다 늦으면 읽지 못한 것으로 본다. SQS `SentTimestamp`는 P 판정에 쓰지 않는다. 재이동·재전송 때 새로 찍히기 때문이다(AWS 문서: 재이동은 새 enqueueTime을 부여한다. 2026-12-28 확인).
  - P를 찾는 순서는 (1) Outbox 기록의 `first_attempt_at`(모듈이 정한 키로 GetItem, 운영자 역할 §15.4), (2) 메시지 속성 `first_attempt_at`이다. 둘 다 없거나 읽지 못하면 사람이 확인한다.
  - 시도 횟수가 1 이상인데 P를 어디에서도 찾지 못하면 자동 재발행하지 않고 DEAD(사유: 첫 시도 시각 없음)로 옮긴다(E-4). 사람이 정본을 확인한다. 옛 항목이 이 경우에 해당한다. 기한 초과로 취급하는 결과는 같고, requeueDead는 E-5의 사실 조건(P 없음 또는 P + 14일 초과)으로 DEAD를 거부하므로, 사유 값과 무관하게 P가 나중에 채워져 기한을 뒤로 미루는 일은 없다.
  - 자동 재시도, 정기 복구, 운영자 재처리는 발행 대상을 고르기 전에 E-4로 기한 초과 항목을 DEAD로 옮긴다(§4.7).
  - 기한을 넘긴 건은 자동 재발행하지 않는다. 사람이 Producer 원본과 처리 기록을 확인해 판단한다. 이 설계는 유형별 2차 키 예외를 두지 않는다.
  - 정상 재시도는 막지 않는다. 첫 발행 시도 중의 자동 재시도는 R이 P + 14일 이내이면 그대로 진행한다. 기한 판정은 재발행 호출마다 한다.
  - redrive는 위 P 출처 순서로 판정한다. 발행 완료 기록은 7일 뒤 지워지므로, 발행 8일 뒤 DLQ에서 꺼낸 메시지는 메시지 속성이 P의 유일한 출처다. 속성도 없으면 사람이 확인한다. 기한을 넘긴 메시지는 옮기지 않는다.
  - redrive는 메시지마다 판정하려고 SQS 기본 재이동(StartMessageMoveTask)을 쓰지 않는다. 직접 만든 재이동기가 메시지를 하나씩 받아 판정한 뒤 메시지 속성을 그대로 복사해 다시 보낸다(§11.2 4단계). 기본 재이동은 보존 기간을 다시 시작하고 새 enqueueTime을 주므로 판정에 쓰지 않는다.
  - 저장소 전환 때 `attempt`와 `first_attempt_at`을 그대로 옮긴다. 옮긴 뒤에도 P가 있으면 시도 횟수와 관계없이 기한을 판정한다(ADR-0030 §8과 같다).
  - 메시지 속성에 P를 실어 보내는 것은 전송 메타데이터만 바꾸며, 이벤트 본문 계약(event-envelope)은 바꾸지 않는다.
  - 기한 판정은 DynamoDB 경로(§4)와 PostgreSQL 경로(§3.10) 모두에 적용한다. 적용 범위는 알림 Producer의 Outbox 테이블뿐이다(§4.7 E-3).
  - 이 규칙은 내부 이벤트 전달에만 적용한다. 외부 메일·푸시의 unknown_outcome 자동 재발송 금지는 그대로다(DEC-199).
  - 근거: I-12의 R + Q ≤ P + D에서 D = 30, Q = 14, 여유 2를 넣으면 허용 기한은 P + 14일이다. 기한 안의 재발행이면 처리 기록이 아직 남아 있다. T0 ≥ P이므로 T0 + 30 ≥ P + 30 ≥ R + 16이다.
- 결정 기록: DEC-212(N3, 2026-12-26). 위 기한 규칙과 보존 30일은 이 결정의 값이다.
- TTL 이후에 같은 `event_id`가 오면 중복 판단은 Intent 고유 키(scoped_business_key)가 2차로 막는다. 이 2차 방어는 보존 기간 밖의 자동 재처리 근거가 아니다. 기한 밖은 사람이 확인한다.

### 6.4 배포 순서

1. Consumer가 새 event_type과 schema_version을 먼저 배포한다.
2. Producer는 그 뒤에 새 이벤트를 발행한다. 계약 문서에 최소 Consumer 버전을 적는다.
3. 역순 배포는 금지한다. 금지를 강제하는 장치는 이 규칙을 Runbook에 적는 것이다. 자동 검사는 후속 과제다.

### 6.5 순서 규칙 (예약 관련 이벤트)

- SQS Standard는 순서를 보장하지 않는다. 같은 예약의 생성·변경·취소가 뒤섞여 도착할 수 있다.
- 예약 관련 이벤트 type(예: `*.scheduled`, `*.rescheduled`, `*.cancelled`)은 `aggregate_version`을 필수로 한다(정본 envelope §9). Producer가 빠뜨리면 검증 실패다.
- 적용 조건:
  - 생성·변경: 조건 `attribute_not_exists(pk) OR (source_version < :v AND status = ACTIVE)`. 성공 시 `source_version = :v`. FIRED와 CANCELLED 항목은 되살리지 않는다.
  - 취소: 항목이 없으면 tombstone(`status = CANCELLED`, `source_version = :v`)을 만든다. 상태가 ACTIVE이면 `CANCELLED`로 바꾸고 `source_version = :v`로 한다(조건 `source_version < :v`). 상태가 FIRED이면 같은 조건(`source_version < :v`)으로 `cancelled_after_fire = true`와 `source_version = :v`만 쓰고 상태는 FIRED로 둔다(§5.4 취소(발화 후)와 같은 규칙). `cancelled_after_fire`는 한 번 true가 되면 되돌리지 않는다. 저장된 `source_version`이 v 이상이면 낡은 취소이므로 아무것도 쓰지 않고 ProcessedEvent만 남기고 ACK한다. 취소는 최종이다. CANCELLED 항목은 ACTIVE로 돌아가지 않으며 재예약은 새 `schedule_id`로 한다.
    - 취소 쓰기의 조건이 실패하면 항목을 강한 일관성으로 다시 읽고, 읽은 상태에 맞는 분기로 다시 적용한다. 상태가 FIRED이면 `cancelled_after_fire` 분기로 간다. 상태를 추측해 덮어쓰지 않는다.
- 결과:
  - 생성 v1 → 취소 v2: 취소가 적용돼 CANCELLED.
  - 취소 v2가 먼저 도착: tombstone. 뒤에 온 생성 v1은 `CANCELLED`와 `source_version`(v2 > v1) 때문에 거부된다.
  - 취소 뒤 변경 v3가 와도 `status = ACTIVE` 조건 때문에 되살아나지 않는다.
  - 발화 뒤 변경(v3)은 `status = FIRED`여서 거부된다. 발화 뒤 취소는 대기 중 발송만 억제한다(§8.4).
- 거부된 생성·변경은 오류가 아니다. ProcessedEvent만 남기고 ACK한다.
- RPL-585 수용 기준(FIRED 뒤 변경): 발화된 정본(`status = FIRED`)에 같은 `schedule_id`의 변경(source_version 증가)이 도착하면 조건 실패로 거부하고, 항목 상태와 포인터를 바꾸지 않는다. 테스트로 확인한다.
- 이 규칙은 Notification 안의 예약 상태만 일관되게 만든다. 업무 원천 상태가 맞는지는 Producer 책임이다.

### 6.6 ACK 시점

- ACK는 §6.1의 4단계 트랜잭션 성공 뒤에만 한다. 외부 호출 뒤에는 ACK하지 않는다.
- 발송 결과는 Consumer 경로와 분리돼 있다. Consumer는 Dispatch를 만드는 것까지 책임진다.

### 6.7 숨은 비용

- 검증 실패가 DLQ로 가면 운영 확인 비용이 든다. DLQ 알람 기준은 §11.3이다.

## 7. (e) Lease·Fencing, 재시도, 발송 결과 불확실 처리

### 7.1 Dispatch 상태 기계

```text
pending -- claim(attempt+1, lease) --> leased
leased  -- 주소·계정 조회 성공, 외부 호출 직전 sending 기록(fence 조건) --> sending
leased  -- 조회 실패(Identity 경로 불가·권한·시간 초과) --> retry_wait   (외부 호출 전이므로 안전)
sending -- 응답 성공 --> provider_accepted
sending -- 4xx 확정 실패 --> permanent_failure
sending -- 일시 실패(응답 확인) --> retry_wait
sending -- 응답 없음·시간 초과(이메일, Web Push) --> unknown_outcome   (재발송 없음. 결정 2 승인, 2026-12-23. Web Push에도 같은 규칙을 적용한 제안 기본값)
provider_accepted | unknown_outcome -- SES 결과 수신(§11.5, 이메일만) --> delivered | bounced | complained   (상태 갱신만. 재발송 없음)
delivered -- SES Complaint 수신(§11.5) --> complained   (상태 갱신만. 재발송 없음)
leased  -- lease 만료, attempt >= 5 --> dead   (외부 호출 없이 종료, §7.2)
suppressed: 발송 직전 재검증 실패(계정 비활성, 수신 설정 꺼짐, 억제 목록, 예약 상태 불일치 등)
dead: 최대 시도 또는 재시도 기간 초과
```

- 상태 `sending`과 `unknown_outcome`은 입력 명세에 없던 상태다(Drift D17).
- `unknown_outcome`은 발송을 다시 하지 않는 종료 상태다. 자동 재발송과 재처리는 없다. 이 상태에서 바뀌는 것은 SES 결과 수신(§11.5)의 조건부 갱신(delivered·bounced·complained 확인)뿐이며, 이것은 발송이 아니다. 확인 경로는 §7.4를 본다.
- 모든 채널의 시도 횟수 한도는 5회다. claim마다 `attempt`를 올린다.
- `dead`는 종료 상태다. due 인덱스에서 빠지고 claim 대상이 아니며, 자동으로 다시 처리하지 않는다. 운영자가 `dead`를 되돌리는 절차는 v1에 없다. 필요하면 이 문서를 먼저 고친다.
- `retry_wait`는 대기 상태다. `next_at`이 지나면 §7.2 claim이 바로 `leased`로 바꾼다. `pending`은 Dispatch 생성 직후의 첫 상태뿐이다.
- 백오프는 실패 뒤에만 기다린다. 1회차 실패 뒤 1분, 2회차 뒤 5분, 3회차 뒤 15분, 4회차 뒤 1시간을 쓰고, 5회차 실패는 dead다. 4시간 단계는 이 5회 한도에서 쓰지 않는다. 조회 실패 백오프(1분~최대 4시간)는 `attempt`에 세지 않는 별도 경로다.

### 7.2 Lease, fencing, 만료 인수

- claim 조건: `attempt < 5`이면서, `status ∈ {pending, retry_wait} AND next_at <= now` 또는 `status = leased AND lease_until < now`. 성공 시 `fence = fence + 1`, `attempt = attempt + 1`, `lease_until = now + 60초`.
- 주소·계정 조회는 `sending` 기록 전에 한다. 조회가 실패하면 `retry_wait`로 바꾼다. 외부 호출이 없었으므로 안전하다.
- 조회 실패는 `attempt`에 세지 않는다. claim이 올린 `attempt`를 조건 `status = leased AND fence = :my_fence`로 되돌려 저장한다. 조건이 실패하면 다른 실행이나 보정이 먼저 바꾼 것이므로 아무것도 쓰지 않는다. 이 실패는 별도 기한 72시간(최초 실패 시각 기준)만 적용한다.
- 조회 제한 시간은 함수 제한 시간보다 짧아야 한다. 조회, 발송(10초), 결과 기록을 모두 더해도 함수 제한 시간(30초) 안에 끝나게 잡는다. 조회 중에 함수가 잘리면 `attempt`를 되돌리지 못해, 조회 장애가 72시간 기한이 아니라 시도 5회로 `dead`가 된다.
- `sending` 기록: 조건 `status = leased AND fence = :my_fence`. 이 기록이 성공한 뒤에만 외부 호출을 한다.
- `leased`와 `sending` 동안 `next_at = lease_until`로 둔다. 만료 보정은 due 인덱스에서 이 같은 값으로 찾는다.
- 만료된 `leased`: 외부 호출 전이므로 `attempt < 5`이면 다시 claim해도 중복 발송이 없다. `attempt >= 5`이면 보정 루틴이 `dead`로 바꾼다(조건 `status = leased AND fence = :old_fence AND lease_until < :now`). 이 규칙이 없으면 5회차 실행이 죽었을 때 6회차가 생긴다.
- `pending`·`retry_wait`인데 `attempt >= 5`이고 `next_at <= now`이면 보정 루틴이 `dead`로 바꾼다(조건 `status IN (pending, retry_wait) AND fence = :old_fence AND attempt >= 5 AND next_at <= :now`). 정상 경로에서는 생기지 않지만, 생기면 claim 조건에 맞지 않아 due 인덱스에 영구히 남기 때문이다.
- 만료된 `sending`은 claim 조건에 없다. 보정 루틴이 due 인덱스의 `sending` 항목을 조건부로 바꾼다.
  - 이메일: `unknown_outcome`(조건 `status = sending AND fence = :old_fence`). 재발송하지 않는다(결정 2 승인, 2026-12-23).
  - Web Push: 이메일과 같다. `unknown_outcome`(조건 `status = sending AND fence = :old_fence`)이며 재발송하지 않는다. 응답을 받지 못한 발송을 다시 보내면 중복 알림이 생길 수 있으므로, 시도 횟수와 무관하게 이 규칙을 쓴다. 제공자가 중복을 흡수한다고 가정하지 않는다(§7.4).
- 완료 기록: 조건 `fence = :my_fence`. 실패하면 다른 실행이 인수했으므로 결과를 버린다.
- fencing은 우리 DB 상태만 보호한다. 제공자 쪽 중복은 막지 못한다. 그래서 `sending`을 외부 호출 직전에 기록하는 순서가 핵심이다.
- lease 60초는 발송 제한 시간 10초와 함수 제한 시간 30초보다 길다.

- RPL-581 시작 조건(제안값): 발송 호출의 SDK·클라이언트 자동 재시도를 끄고, 제공자 호출이 한 번만 일어나는지 시험으로 확인한다. 5xx 분류(재시도 가능 여부)는 결정 항목으로 남긴다(기술 결정, RPL-581 전).

### 7.3 재시도

| 오류 | 분류 | 처리 |
|---|---|---|
| Identity 조회 재시도 가능 실패(5xx, 429, 시간 초과, 네트워크) | 일시(외부 호출 전) | retry_wait. 백오프 1분·5분·15분·1시간·이후 4시간 간격(제안값, 지터 포함). 최초 실패로부터 72시간 동안 재시도하며, 시도 상한은 72시간 안에 약 20회(제안값). 그 뒤 dead이며 알람. 자동 재발송 없음
| Identity 계약이 정한 명시적 응답 코드(계정 없음·탈퇴·비활성)만 | 확정(외부 호출 전) | suppressed. 재시도하지 않는다. 응답 코드 목록은 Identity 계약 개정에서 정한다(§19 O-13) |
| 그 밖의 비정상 응답 전체(401·403·404 포함, 명시 코드 밖의 4xx, 응답 형식 오류) | 구성 오류로 본다 | suppressed로 바꾸지 않는다. retry_wait로 두고 즉시 알람한다. 원인을 고친 뒤 재개한다. 404를 계정 없음으로 해석하지 않는다 |
| SES 5xx, Throttling(429) | 일시(응답 확인) | 실패 뒤 백오프 1분, 5분, 15분, 1시간 + 전체 지터. 5회차 실패는 dead |
| SES 잘못된 주소, 정책 거부 | 확정 실패 | permanent_failure |
| Web Push 429 | 일시 | Retry-After 준수. 5회 한도 |
| Web Push 404, 410 | 구독 소멸 | permanent_failure + 구독 inactive(gen + 1, 암호문 3개 삭제). 쓰기 조건: 읽은 session_id와 gen이 그대로일 때만. 조건 실패면 이번 발송 결과만 기록하고 구독은 바꾸지 않는다 |
| Web Push 5xx | 일시 | 백오프 재시도. 5회 한도 |
| 응답 없음(이메일) | 불확실 | unknown_outcome, 재발송 없음(§7.4, 결정 2 승인, 2026-12-23) |
| 응답 없음(Web Push) | 불확실 | unknown_outcome, 재발송 없음(이메일과 같은 규칙, §7.4). 누락은 In-App Inbox가 보완한다(설정이 켜진 경우) |

- 조회 실패를 suppressed로 바꾸지 않는다. 서버가 꺼져 있을 때 알림이 영구히 사라지는 것을 막기 위함이다. 72시간 뒤 dead는 알람으로 확인한다(§11.3).

### 7.4 중복 방지와 미발송 가능성 (불명 상태 Trade-off)

| 항목 | 선택 A: 재발송 금지(추천) | 선택 B: 불명 건 재발송 |
|---|---|---|
| 보장하는 것 | 같은 Dispatch의 이메일·Web Push가 응답 불명 상태에서 두 번 나가지 않는다 | 제공자가 받지 않았을 때 알림이 나간다 |
| 포기하는 것 | 실제로는 나갔는데 결과를 못 받은 이메일·Web Push가 누락으로 보일 수 있다 | 실제로 나간 알림이 한 번 더 나갈 수 있다 |
| 사용자 영향 | 누락은 In-App 설정이 켜진 경우 Inbox에서 보완된다(같은 Intent). 이메일만 켜진 설정이면 보완되지 않는다 | 중복은 사용자가 바로 보고 되돌릴 수 없다 |
| 운영 조정 방법 | 이메일: unknown_outcome 건을 SES 결과 수신(§11.5)으로 확인하고, 확인되지 않은 건만 운영자가 수동 판단한다. 일일 검토. Web Push: 제공자 결과 수신 경로가 없어 도달을 확인할 수 없다. 누락으로 남는다 | 중복 신고를 받은 뒤에야 알 수 있다 |
| 전제 | 이메일 조정은 SES 결과 수신 경로가 있어야 가능하다(결정 11). Web Push에는 대응 경로가 없다 | 없음 |

- 승인된 선택: A(2026-12-23 Owner, 일반 이메일·Web Push). 중복 알림은 계정 관련 알림에서 신뢰 사고가 되기 때문이다. 필수 보안 알림은 기존 계약을 따른다.
- Web Push의 `Topic` 헤더(최대 32자 URL-safe)는 `dispatch_key` 해시로 설정한다. 같은 값이면 제공자가 대기 메시지를 대체하기를 기대할 뿐이며, 이것으로 중복이 막힌다고 보지 않는다. 대체 동작은 확인하지 못했다(NOT_RUN). 웹 알림 `tag`는 화면 중복을 줄이는 수단이며 보장하지 않는다.
- SES 송신 API가 호출자 지정 멱등 토큰을 받는지는 확인하지 못했다(NOT_RUN). 받는다면 이 표를 다시 본다.

### 7.5 숨은 비용

- lease 비교는 Lambda가 기록한 시각을 쓰므로 시계 편차를 lease 여유 60초에 포함한다.

## 8. (f) 예약 알림의 발화, 변경, 취소, 중복

### 8.1 결론

- 발화는 한 트랜잭션이다. 정본 META를 `ACTIVE → FIRED`로 바꾸는 조건, 포인터 삭제, Intent·Inbox·Dispatch 생성이 함께 성공하거나 함께 실패한다.
- 중복 생성은 없다. 조건부 쓰기와 결정적 Intent 키가 막는다.
- 누락은 보장하지 않는다. 일시 실패하면 아무것도 커밋되지 않고 다음 주기(1분)에 다시 판단한다. 지연은 1분 단위다.

### 8.2 발화 절차 (1분 주기)

```text
1) SCHEDDUE#<shard>에서 sk < now# 범위로 포인터 조회 (shard 0~9)
2) 포인터마다:
   a) 포인터 조회와 정본 SCHED#<id>/META 읽기는 모두 강한 일관성 읽기(ConsistentRead)로 한다
   b) 판단:
      - META가 없거나 status ≠ ACTIVE → 읽은 포인터 version을 조건으로 포인터만 삭제 (stale)
      - META.version ≠ 포인터.version 또는 META.fire_at ≠ 포인터.fire_at → 읽은 포인터 version을 조건으로 포인터만 삭제 (stale)
        (정확한 포인터는 변경 트랜잭션이 이미 만들어 두었다)
      - 일치 → c)
   c) 한 트랜잭션:
      - Delete SCHEDDUE 포인터 (조건: version = v)
      - Update META (조건: status = ACTIVE, version = v, fire_at = f → status = FIRED, fired_version = v)
      - Put Intent (키 sched#<id>#<fire_at> 해시, schedule_version = v; 조건 attribute_not_exists)
      - Put Inbox(In-App 켜짐 시), Put Dispatch(채널별)
3) 트랜잭션이 실패하면:
   - ConditionalCheckFailed: 다른 실행이나 변경·취소가 먼저 커밋했다. 아무것도 쓰지 않는다. 다음 주기에 정본 기준으로 다시 판단한다
   - 조절·네트워크 실패: 아무것도 커밋되지 않았다. 다음 주기에 재시도한다
   - 낡은 포인터 삭제의 조건(읽은 포인터 version)이 실패하면 아무것도 하지 않는다. 다음 주기에 다시 읽고 판단한다
```

- 원자성 때문에 "Intent는 있는데 포인터가 남은" 상태는 생기지 않는다. 정리 트랜잭션은 필요 없다.
- 방어선: 정본이 ACTIVE이고 fire_at이 지났는데 대응 포인터가 없으면 정본이 발화되지 않은 상태다. §11.3 알람으로 잡는다.

### 8.3 경쟁 조건 표

| 경쟁 | 결과 | 근거 |
|---|---|---|
| 발화 vs 발화(두 실행) | 한 트랜잭션만 커밋된다. Intent 1개 | META 조건(status, version) + Intent 고유 키 |
| 발화 vs 취소(발화 전) | 먼저 커밋된 쪽이 이긴다. 취소가 먼저면 발화 시 META 불일치로 포인터만 정리된다 | §5.4, §8.2 |
| 발화 vs 내용 변경 | 변경이 먼저면 발화는 version 불일치로 다음 주기에 새 version으로 발화한다. 발화가 먼저면 변경은 FIRED 때문에 거부된다 | §5.4, §6.5 |
| 발화 vs 시각 변경 | 같은 원리. fire_at 일치 조건을 포함한다 | §8.2 |
| 발화 후 취소 vs 대기 중 Dispatch | `cancelled_after_fire`가 설정돼 있으면 재검증에서 suppressed | §5.4, §9.1 |
| 취소 vs 발송 중 | 재검증 뒤 외부 호출 전에 취소가 들어오면 발송된다. 이 창은 수 초다 | §9.1 한계 |
| 늦게 도착한 생성 vs 취소 | tombstone이 거부한다 | §6.5 |
| 같은 사실의 재발행(새 event_id) | scoped key 고유성으로 Intent 1개 | §5.2 |

### 8.4 보장과 한계

보장한다:
- 같은 예약 version에서 Intent는 한 번만 생성된다.
- 같은 Dispatch(Intent + 채널 + 대상 해시)는 한 번만 생성된다.
- 발화 뒤의 시각·내용 변경은 거부된다.

보장하지 않는다(누락 가능 시나리오):
- 발화 트랜잭션이 계속 실패하면(조절 오류 등) 발화가 지연된다. 재시도 기간 동안 알람한다(§11.3).
- 재검증 뒤 외부 호출 전 수 초 사이에 취소가 들어오면 발송된다.
- 외부 호출 뒤 응답이 불명이면 이메일과 Web Push는 재발송하지 않으므로 누락으로 보일 수 있다(§7.4 선택 A, 결정 2 승인, 2026-12-23). In-App 설정이 켜진 경우 Inbox가 보완한다.
- 예약 시각부터 발송까지 지연은 발화 1분 + 발송 1분 + SES 지연이다.
- 취소·변경 이벤트의 발행이 늦으면 그 사이 발화하는 예약에는 제때 반영되지 않는다. Streams 신호를 놓친 이벤트는 정상 상태에서도 최대 약 10분 늦을 수 있다(§4.3). 발행 재시도나 Relay 장애가 겹치면 더 늦는다. 늦게 온 취소는 아직 대기 중인 발송만 막고, 늦게 온 변경은 거부된다.
- exactly-once를 주장하지 않는다.

설계 기본값(Owner 결정 아님):
- 발화 뒤 일정 변경은 거부한다. 변경을 사용자에게 알리려면 별도 이벤트로 처리한다.
- 발화 뒤 취소는 대기 중 발송만 억제한다. 이미 제공자에 전달된 발송은 회수하지 않는다.

### 8.5 숨은 비용과 대안

- 1분 발화 주기는 샤드 10개 × 1440회 = 하루 14,400회 질의다. 비용은 작다. 정밀도가 1분 이내면 충분하다. 더 정밀하면 EventBridge Scheduler 1회성 예약을 검토한다(NOT_RUN, 한도와 취소 API 확인 필요).

## 9. (g) 발송 직전 재검증, 개인정보, 웹 푸시 보안

### 9.1 발송 직전 재검증

발송 직전 Dispatch Worker는 다음을 확인한다. 판단할 수 없으면 발송하지 않는다.

- 계정 상태: 정본은 Identity다(platform-v2-auth-contract §3.2, DEC-170). 모든 채널(이메일·Web Push)에서 발송 직전 계정 단위 조회로 확인한다(결정 12 승인 범위). 별도 상태 조회 경로는 만들지 않는다. Notification에 값을 복제하지 않는다. 연락처 사본 금지는 DEC-093의 "계정 정본은 복제하지 않는다"를 따른다. 조회의 최신성은 Identity 계약에서 정한다. 계약 개정과 서비스 인증 키 권한이 선행 의존이다(D25).
- 이메일 주소: 이메일 채널에서만, 같은 계정 단위 조회의 응답으로 추가로 받는다. 주소는 저장하지 않고 발송 호출 안에서만 쓴다.

| 확인 | 근거 | 실패·불일치 시 |
|---|---|---|
| Intent 만료 전 | `expires_at` | suppressed |
| 수신 설정 켜짐 | Preference | suppressed |
| 계정 활성 | 발송 직전 계정 단위 조회 응답의 계정 상태, 모든 채널(결정 12 승인) | 활성 → 통과. 계약이 정한 명시적 응답 코드(계정 없음·탈퇴·비활성)만 suppressed(재시도 없음). 조회 재시도 가능 실패 → retry_wait(§7.3). 그 밖의 비정상 응답(404 포함) → retry_wait + 즉시 알람 |
| 이메일 주소 해석(이메일 채널만) | 같은 계정 단위 조회 응답의 주소 | 조회 실패 → retry_wait. 이메일 없음 → suppressed |
| 세션 유효(Push) | `SESS#<id>/STATE` | revoked → 구독 inactive(gen + 1, 암호문 3개 삭제) + suppressed. 쓰기 조건: 확인한 session_id와 gen이 그대로일 때만. 조건 실패면 이번 발송만 보내지 않고 구독은 바꾸지 않는다 |
| 구독 활성(Push) | `PUSH#` status | inactive → suppressed |
| 예약 상태(예약 알림) | 정본 META: status = FIRED, cancelled_after_fire ≠ true, fired_version = Intent.schedule_version | 불일치 → suppressed |
| 억제 목록 | `SUPPRESS#` | 존재 → suppressed |

- 제품 멤버십은 v1 재검증에서 제외한다. Producer가 이벤트를 만든 시점에만 확인한다. 멤버십이 끝나면 Producer는 해당 계정의 미발화 예약을 취소하는 이벤트(`aggregate_version` 포함)를 발행해야 한다. 이것은 제품 계약 요구이며 §6.5 취소 규칙으로 처리된다. 멤버십이 끝난 뒤 발송 전까지 지연 동안 알림이 갈 수 있다(§17, D28).

### 9.2 개인정보와 금지 값

- payload에는 식별자와 템플릿 파라미터만 둔다. 본문은 템플릿 버전으로 렌더링한다.
- 템플릿별 허용 키와 타입(allowlist) 밖의 키는 거부한다.
- 금지 값: 비밀번호, 토큰, OTP, JWT 형태, OAuth 원문, 진료·투자 원문 내용.
- 금지 패턴 검사는 2차 방어다. 1차는 allowlist다. v1에는 자유 텍스트 필드를 두지 않는다.
- OTP 패턴 오탐 대응: 6자리 숫자는 "허용되지 않은 키의 숫자 문자열"일 때만 거부 근거다. 허용 타입이 숫자인 파라미터(예: 건수)는 패턴 검사를 하지 않는다. 오탐은 DLQ에서 확인하고 allowlist를 고친다. 계약 변경은 schema_version으로 한다.
- 로그에는 수신자 주소와 본문을 남기지 않는다. Intent ID 또는 해시만 남긴다.
- 이벤트 payload, 지표(메트릭)·지표 차원, 알람 문구에도 주소를 두지 않는다. 주소는 발송 호출 안에서만 메모리에 두고, Identity 조회 응답을 저장하지 않는다.
- 필수 보안 알림과 인증 메일(OTP·가입 확인 등)은 기존 계약을 유지한다(Owner 승인 원문). 이 경로에 넣지 않는다는 것은 설계 해석이다. 기존 발송 경로가 코드에 있는지는 확인하지 못했다(UNKNOWN). 이 경로의 재발송 규칙(unknown_outcome, 재발송 금지)은 이들에게 적용되지 않는다.
- Finance 알림은 사실 통지만 허용한다. 매수·매도 타이밍 문구는 템플릿에 없어 거부된다(D12).

### 9.3 Web Push 보안

- endpoint는 HTTPS이고 알려진 Push 서비스 호스트 목록에 속해야 한다. 그 밖의 URL로 요청하지 않는다(SSRF 방지).
- 제공자 응답의 리다이렉트는 따르지 않는다.
- `p256dh`, `auth`는 길이와 형식을 검사하고 KMS로 암호화해 저장한다. endpoint도 암호화하고, 조회 키로는 해시만 쓴다.
- VAPID 개인키는 Secrets Manager에 두며, 생성·보관은 비밀값 승인 대상이다(결정 9).
- 딥링크는 제품별 라우트 키 목록에서만 고른다. 각 제품의 라우트 정의 파일이 원천이다. 외부 URL은 금지한다.
- 잠금 화면 문구는 일반 문구("새 알림이 있습니다")만 쓴다.

### 9.4 Push 구독 등록, 소유 이전, 로그아웃

- 등록 API는 인증 주체(세션)에서 account_id와 session_id를 얻는다. 본문의 수신자 ID는 무시하고 거부한다.
- endpoint 전역 고유 항목 `PUSHEP#<endpoint_hash>` / `OWNER`를 같은 트랜잭션에서 쓴다.
  - 새 endpoint: `PUSHEP` 생성 + `PUSH` 생성.
  - 다른 계정이 소유한 endpoint: 이전 소유자의 `PUSH#` 항목을 inactive로 바꾸고 암호문 3개를 같은 쓰기로 지우며, `PUSHEP` OWNER를 새 계정으로 바꾸며, 새 `PUSH`를 만든다. 세 항목을 한 트랜잭션으로 쓰고, 이전 소유자 항목 조건은 읽은 gen이다. gen이 어긋나면 트랜잭션을 실패로 끝내고, 클라이언트에는 409와 현재 gen을 준다(표 참조). 자동 재시도는 하지 않는다.
  - 같은 계정: `PUSH`만 갱신한다.
- 세션 상태 `SESS#<session_id>/STATE`는 세션 폐기 이벤트(`identity.session.revoked`, Draft, D26)로만 갱신한다.
- 로그아웃 처리는 세 경로다.
  1. FE가 로그아웃 전에 구독 해제 API를 호출한다(best effort).
  2. 세션 폐기 이벤트를 받으면 `SESS STATE`를 revoked로 바꾸고, `SESS#` 역인덱스로 찾은 구독을 inactive로 바꾼다(gen + 1, 암호문 3개 삭제, 해지 기록은 유지). 조건은 `session_id = 폐기된 세션`일 때만이다. 같은 계정이 새 세션에서 등록한 구독은 건드리지 않는다.
  3. 1과 2가 모두 실패해도 발송 직전 재검증(§9.1)이 `SESS STATE`를 보고 발송을 막는다.
- 세션이 없는 구독 등록은 거부한다. 소유자를 추적할 수 없기 때문이다.
- 탈퇴 순서(검수 MINOR-3). (a) 탈퇴 표시(§5.2 `ACCOUNT_CLOSED` 항목)를 먼저 쓴다. 쓰는 주체와 근거 이벤트는 (d)의 선행 계약이 정해질 때까지 열지 않는다. 등록 트랜잭션의 ConditionCheck에 "탈퇴 표시가 없을 것"을 넣어, 탈퇴 뒤 늦은 등록이 구독을 되살리지 못하게 한다. (b) 구독 항목은 해지 기록으로 바꾼다(암호문 3개 삭제, 키·status·gen 유지). (c) Inbox, Preference, 구독 행, Session 색인의 삭제 시점과 범위는 §19.2 결정 3(미결)을 따른다. 단 암호문은 해지 즉시 지운다(위 (b)). 결정 전에는 Inbox·Preference·Session 색인·해지 기록(키·status·gen)을 지우지 않는다. 탈퇴 표시는 `SESS STATE`를 직접 쓰지 않는다(위 규칙). (d) 선행 계약 필요: 탈퇴 표시를 쓰는 근거 이벤트는 아직 없다. 이벤트 계약 §18의 `identity.account.deleted`는 Draft 후보이고, 인증 계약은 WITHDRAWN 전이를 P4 전까지 열지 않는다(SUSPENDED로 수행). 확정 전에는 구현하지 않으며 Drift로 적는다. (e) 목적과 DEC-093: 탈퇴 표시는 등록 차단용이며 계정 상태 판정에 쓰지 않는다. 계정 상태 판정은 §9.1의 Identity 발송 직전 조회가 맡는다. DEC-093(계정 정본 비복제)과의 관계는 탈퇴 사실 한 비트만 복사하며 상태를 복제하지 않는다는 해석이다. 이 해석은 Owner 확인 항목이다(§19.2 확인 요청). (f) (b)단계의 구독 조회는 기본 테이블의 강한 일관 읽기로 한다. GSI는 방금 커밋된 등록을 놓칠 수 있어 쓰지 않는다. 탈퇴 표시의 삭제 시점은 §19.2 결정 3과 함께 미결이다.
- 순서 규칙(세대 번호, 검수 MINOR-C). 클라이언트 시각은 쓰지 않는다. 대신 구독 항목 `PUSH#`의 `gen`으로 순서를 비교한다.
  - 등록·해지로 구독 상태가 바뀔 때마다 서버가 `gen`을 1 올린다.
  - 해지 기록(status = inactive, gen)은 지우지 않는다. 기록을 지우면 늦게 온 첫 등록(expected 없음)이 되살릴 수 있다. 해지 기록의 삭제 시점과 범위는 §19.2 결정 3(미결)을 따른다. 결정 전에는 해지 기록을 지우지 않는다.
  - 소유 이전(PUSHEP 전환)으로 이전 소유자의 항목이 inactive가 되면 그 항목도 gen을 1 올린다.
- API와 조건

| 작업 | 요청 | 서버 조건(한 트랜잭션) | 성공 | 실패 |
|---|---|---|---|---|
| 등록 | endpoint, p256dh, auth, `expected_gen`(첫 등록이면 '없음') | `SESS#<session_id>/STATE`가 active이고 계정 탈퇴 표시가 없다(ConditionCheck). 항목이 없고 expected가 '없음', 또는 항목의 gen = expected_gen | status = active, gen + 1. 새 gen을 응답 | 409와 현재 gen. 화면은 다시 읽고 사용자 동작을 다시 한다. 자동 재시도 없음 |
| 해지 | endpoint_hash | 조건 없음(멱등). 항상 받는다 | status = inactive, gen + 1, 암호문 3개 삭제. 항목이 없으면 키·inactive·gen 1 해지 기록을 만든다(암호문 없음, 늦은 첫 등록을 막는다) | 없음. 해지는 발송을 멈추는 쪽이라 늦게 와도 안전하다 |
| 구독 목록 조회 | 없음 | 본인 항목만 | endpoint_hash, status, gen | 없음. 화면은 이 gen을 `expected_gen`으로 보낸다 |

- 화면은 등록 전에 항상 구독 목록을 먼저 읽고, 읽은 gen을 `expected_gen`으로 보낸다. '없음'은 첫 등록일 때만 보낸다.
- 흐름 예
  1. 첫 등록: '없음' → gen 1 active.
  2. 해지: gen 2 inactive.
  3. 재구독: 화면이 gen 2를 보내 gen 3 active.
  4. 해지 전에 보낸 등록(expected 1)이 해지 뒤 도착: gen 2 ≠ 1 → 409. 되살아나지 않는다.
  5. 여러 탭: 탭 A가 해지해 gen 2가 되고, 탭 B가 옛 gen 1로 재구독을 보내면 409다. 탭 B는 목록을 다시 읽어야 한다.
  6. 해지 기록이 남아 있으면 늦은 첫 등록(expected '없음')도 항목이 있어 거부된다.
- 세션이 revoked이면 등록은 ConditionCheck에서 거부된다. 해지 뒤든 아니든 같다.
- 숨은 비용: 해지 기록이 사용자의 구독 수만큼 쌓인다. 탈퇴 삭제 기한 전까지 항목 수가 늘어난다. 이 증가는 구독 수에 비례하므로 작다고 본다(측정 NOT_RUN).
- 알려진 한계: 여러 탭에서 해지를 늦게 보내면 사용자가 새로 연 구독을 끈다. 해지는 조건 없이 받는다. 발송이 멈추는 쪽으로 실패하므로 이를 허용한다.

### 9.5 숨은 비용

결정 12는 2026-12-23 승인됐다. 다만 Identity 계약 개정(§15.4)과 조회 호출 비용은 아직 확인하지 않았으므로 이 가용성·호출 비용 영향은 추정이다(§12).

## 10. (h) 이벤트 Envelope 명명 차이 해소

### 10.1 결론

정본 snake_case envelope을 그대로 쓴다. 입력 명세의 camelCase 후보 필드는 envelope이 아니라 payload 또는 Producer 계약으로 옮긴다. Foundation envelope은 바꾸지 않는다.

### 10.2 매핑 표

| 입력 명세 후보 | 적용 위치 | 결정 |
|---|---|---|
| eventId | envelope `event_id` | 정본 사용. 결정적이며 재발행 때 바뀌지 않는다 |
| schemaVersion | envelope `schema_version` | 정본 사용 |
| eventType | envelope `event_type` | 정본 사용 |
| producer | envelope `producer` | 정본 사용 |
| occurredAt | envelope `occurred_at` | 정본 사용(업무 사실 시각) |
| correlationId | envelope `correlation_id` | 정본 사용 |
| (없음) | envelope `causation_id` | 정본 선택 필드. 예약 발화가 만든 Intent는 원천 event_id를 기록 |
| (없음) | envelope `aggregate_version` | 예약 관련 이벤트는 필수(§6.5) |
| (없음) | envelope `aggregate_type`, `aggregate_id` | 필수. Producer 업무 대상 |
| productId | payload `product` | 템플릿 허용 목록 |
| tenant / workspaceId | payload `tenant_id` | 조직 경계 필요 시 |
| recipientId | payload `recipient_id` | Producer가 확정한 수신자. 발송 시 Notification이 재검증 |
| businessKey | payload `business_key` | scoped key 구성 요소 |
| templateKey, templateVersion | payload `template_key`, `template_version` | 템플릿 식별 |
| minimalParameters | payload `params` | allowlist 검사 |
| expiresAt | payload `expires_at` | Intent 만료 |

### 10.3 명명 규칙

- 이벤트 이름: `<domain>.<aggregate-or-capability>.<past-tense-fact>`, 소문자, 하이픈.
- 예시(확정 아님): `devai.research-task.completed`, `finance.analysis.completed`, `carelog.follow-up.scheduled`.
- 명령형 이름(`send-…`, `notify-…`)은 금지한다.
- 이름 책임은 Producer에 있다. Notification은 allowlist에 있는 이름만 소비한다.

### 10.4 숨은 비용

- Producer마다 payload 계약 문서를 써야 한다(정본 §12 위치: `<producer>/docs/contracts/published-events.md`).
- `aggregate_type`/`aggregate_id`가 필수라서 가상 aggregate를 만들면 안 된다. 실제 대상이 없으면 Producer 설계를 다시 본다.

## 11. (i) DLQ 런북, 재처리, 관측, 큐 수, SES 결과 수신

### 11.1 큐 구성과 보존

- 환경별 수신 큐 1개(`<env>-notification-intake`) + DLQ 1개(`<env>-notification-intake-dlq`). ADR-0023 §7 규칙 `<environment>-<service>-<purpose>[-dlq]`을 따른다. 정확한 이름은 Use Case 계약이다.
- 카테고리별 큐와 채널별 큐는 만들지 않는다.
- 수신 큐 보존 4일, DLQ 보존 14일. ADR-0023 §5는 DLQ 보존을 Source보다 길게 검토하라고 권고한다. 그 검토 권고에 따라 이 값을 쓴다(Drift D20).
- 처리 기록(ProcessedEvent, 30일)과의 관계: DLQ의 최대 생존 시간 Q = 14일은 §6.3의 I-12 식에 들어간다. 수신 큐 보존 4일은 더하지 않는다. 표준 큐 만료는 enqueue 시각 기준이다. redrive는 보존을 다시 시작하므로 R로 본다.
- Standard 큐이므로 순서는 보장하지 않는다. 예약 순서는 §6.5가 맡는다.
- 큐·테이블·IAM 생성은 운영 세션(platform-infra) 요청으로 분리한다. 이 문서는 생성을 승인하지 않는다.

### 11.2 DLQ 런북

1. 알람 확인: DLQ 메시지 수 > 0.
2. 원인 분류: 검증 실패, 미지원 타입·스키마, 무결성 위반(Quarantine 조회), 일시 오류 누적, 독성 payload.
3. 원인별 조치:
   - 검증 실패·미지원 타입: Consumer가 이 버전을 지원하는지 확인한다. 미지원이면 Consumer 배포 후 재처리. 계약 위반이면 Producer 티켓으로 전달하고 재처리하지 않는다
   - 무결성 위반: Quarantine 항목의 payload_hash를, Producer Outbox에 있는 같은 `event_id` 원본의 정규화 JSON으로 같은 방식(SHA-256, §6.3) 계산해 비교한다. Producer Outbox 원본은 발행 완료 뒤 보존 7일(§4.6, 확장 E-1 뒤 적용)이므로 그 안에 조사한다. 원본 조회는 운영자 역할(읽기 전용, §15.4 Outbox 운영자 권한)만 한다. 원본이 이미 없으면 원인을 특정하지 못한 채 기록만 남긴다. 기존 기록은 바꾸지 않는다
   - 일시 오류 누적: 원인 복구 후 재처리
   - 독성 payload: 격리 유지. 개인정보 여부 확인 뒤 삭제 판단
4. 재처리: 같은 환경 DLQ에서 수신 큐로 재이동. 메시지를 하나씩 받아 §6.3의 재발행 기한을 판정하고, 통과한 것만 메시지 속성을 그대로 복사해 다시 보낸다. 속도 제한을 건다. 이동 전 건수와 샘플을 확인한다. 기한을 넘긴 메시지는 옮기지 않고 사람이 확인한다. DLQ 메시지는 보존 14일이 지나면 사라진다(§6.3의 Q). 재처리 가능 기간은 그 전까지다. 재이동이 보존 기간을 다시 시작하는 것은 기한 판정의 근거로 쓰지 않는다.
5. 재처리 기록: 날짜, 건수, 원인, 실행자를 운영 기록에 남긴다.
6. 재생(replay, Outbox 쪽): 같은 `event_id`로 Outbox에서 재발행한다. 발행 완료 항목의 재발행은 모듈 확장 E-2가 있어야 한다(§4.7). Consumer 멱등성이 중복 효과를 막는다. DEAD 건은 실제로 큐에 도착했을 수 있으므로 재처리 전에 처리 이력(ProcessedEvent)을 확인한다. 재발행 기한(P + 14일, §6.3)을 넘겼거나 P를 모르면 자동 재발행하지 않고 사람이 정본을 확인한다. 기한 안에서는 I-12의 근거에 따라 처리 이력이 남아 있다.

원칙:
- 원인을 고치기 전에 무한 재처리하지 않는다.
- Production DLQ 메시지를 Dev로 옮기지 않는다.
- DLQ 조회·이동 권한은 Consumer 실행 역할과 분리한다.
- Quarantine 원본 대조와 해시 계산은 운영자 역할만 한다. Consumer·Dispatch 역할에는 Producer Outbox 읽기 권한을 주지 않는다.
- 메시지 본문은 로그에 출력하지 않는다.

### 11.3 알람

| 지표 | 임계 | 조치 |
|---|---|---|
| 수신 큐 가장 오래된 메시지 나이 | > 5분 경고, > 30분 호출 | Consumer 오류·동시성 확인 |
| DLQ 메시지 수 | > 0 호출 | §11.2 |
| Streams 반복 나이(IteratorAge, 주력) | > 5분 경고 | Relay 확인 |
| Outbox 미발행 나이(주력, 샤드별 가장 이른 `due_at`이 지난 시간의 최댓값) | > 30분 호출. 측정값이 없어도 호출 | Relay 예외, 막힌 샤드 확인. 막힌 항목이 없을 때만 보정 주기 때문에 약 10분을 넘지 않는다. 막힌 항목이 샤드 앞쪽에 많으면 정상 건이 여러 실행 동안 밀린다(§4.3) |
| Relay Lambda 오류 수(시간 초과 포함) | 연속 2회 경고 | 로그의 예외 확인. 발행이 실제로 밀리면 위 행이 호출한다 |
| Outbox 격리 건수(주력, `QUARANTINE` 파티션) | > 0 호출 | 손상 원인을 고친 뒤 `releaseQuarantined`하고 바로 Relay를 한 번 실행한다(§4.4). 아래 Consumer의 Quarantine 생성과 다르다 |
| Outbox DEAD 건수(주력, `DEAD` 파티션) | > 0 호출 | 발행기가 시도 한도까지 실패로 돌려준 건이다. 실제로는 큐에 도착했을 수 있다. 원인을 고친 뒤 재처리 전에 §6.3의 재발행 기한(P + 14일)을 판정한다. 기한 안이면 처리 이력을 확인하고 `requeueDead`로 재처리한다(§4.4). 기한 밖이거나 P를 모르면 자동 재처리하지 않고 사람이 확인한다 |
| Outbox 발행 정체(`stalled()`가 true) | 연속 2회 호출 | 색인 앞쪽의 막힌 항목 확인. dev에 병합돼 있다(§4.7) |
| Relay가 기한에 닿았는데 발행 0건(`deadlineReached`이고 `published = 0`) | 연속 2회 경고 | 조회가 느리면 정체가 이 모양으로 나타난다. 조회 시간과 기한 확인. dev 모듈에 이미 있는 값이다 |
| 전환기 Outbox 미발행 나이(깨어 있는 동안, 보정 시도가 끝난 뒤 앱이 잰 값. 성공과 실패를 가리지 않는다) | > 1시간 호출 | Producer와 Relay 점검. 정상 보정은 수 분 안에 끝난다. 회수 실행이 잰 값은 이 지표에 넣지 않는다 |
| 전환기 회수 직전 나이(방식 C, 회수 실행이 잰 값) | > 4시간 경고 | 정상 상한은 약 3시간(강제 보정 주기 + 5분 유예)이다. 넘으면 앞선 회수가 그 건을 처리하지 못한 것이다 |
| 하트비트 기준 보정 실패 | 연속 2회 | Relay 역할과 IAM 확인 |
| 전환기 회수 성공 신호(방식 C) | 7시간 동안 0건이면 경고. 신호가 전혀 없어도 0건으로 본다 | 스케줄, 실행 권한, 회수 실행 로그 확인(§3.9) |
| Dispatch due 미처리 수(샤드별) | 누적 증가 경고 | Dispatch 동시성·SES 한도 확인 |
| 조회 실패로 retry_wait인 건의 나이 | > 1시간 경고. 72시간이 되면 dead 호출 | Identity 경로 가용성 확인 |
| 계정 없음·비활성으로 suppressed된 건의 비율 | 평소보다 급증하면 경고(임계는 Dev 측정 뒤 확정) | 경로·Identity 계약 구성 오류 의심. 조회 응답 형식 확인(§7.3) |
| Dispatch dead 전환 건수(사유별: 시도 소진, lease 만료, 조회 72시간 초과) | 시도 소진·lease 만료는 > 0이면 일일 검토, 급증 시 경고. 조회 72시간 초과는 위 행의 호출을 따른다 | 사유는 `last_error_code`로 구분한다. 제공자 장애, 함수 중단, Identity 경로 순으로 확인 |
| unknown_outcome 건수 | > 0이면 일일 검토 | 조정 대상 확인(§7.4) |
| SES 반송률·불만율 | 기준 초과 | 발송 중지 여부 확인(§11.5) |
| 예약 포인터 잔존 | 발화 시각이 지났는데 1시간 넘게 남음 | §8.2 원인 확인 |
| 발화되지 않은 정본(ACTIVE이고 fire_at이 1시간 넘게 지났는데 대응 포인터 없음) | > 0 호출 | 포인터 누락 원인 확인(§8.2) |
| DynamoDB 조절 오류 | > 0 경고 | 용량 모드·핫 키 확인 |
| Quarantine 생성 | > 0 호출 | 무결성 위반 조사(§6.3, §11.2) |

- 임계 숫자는 Dev 측정 뒤 정한다. 여기서는 종류와 방향만 확정한다.
- 전환기 회수 성공 신호의 측정:
  - 신호는 회수 실행이 스스로 남긴다(성공 조건은 §3.9). 0건 판정은 회수 실행이 아니라 지표 알람이 한다. 회수가 시작조차 못 해도 울리게 하기 위해서다.
  - 7시간은 3시간 주기 두 번에 여유 1시간을 더한 값이다. 한 번 실패로는 울리지 않고 두 번 연속 실패하면 울린다. 첫 성공 신호를 확인한 뒤 알람을 켠다.
- Outbox 미발행 나이·격리·DEAD 건수의 측정:
  - Relay와 같은 배포물 안에 읽기 전용 Lambda 함수를 하나 더 두고 10분 주기로 부른다. Relay 실행과 분리돼 있어 Relay가 예외로 끝나도 측정된다. 새 서비스나 저장소는 만들지 않는다.
  - 샤드마다 due 색인에서 가장 앞 항목 1건의 정렬 키만 읽는다. `due_at`이 미래이면 나이는 0이다. 임대 중이거나 재시도 대기 중인 항목은 `due_at`이 미래라서 잡히지 않는다.
  - 같은 색인의 `DEAD`, `QUARANTINE` 파티션은 건수만 센다. payload는 읽거나 로그에 남기지 않는다.
  - 필요한 권한은 §15.4에 적는다. 배포물이나 권한이 함께 깨지면 측정도 멈춘다. 그래서 측정값이 없는 상태도 호출로 처리한다.

### 11.4 Producer 보정과 알람 해석

- 깨어 있을 때 보정은 수 분 안에 끝나는 것이 정상이다. 미발행 나이가 1시간을 넘으면 Relay 장애다.
- 트래픽이 없어 3시간 강제 보정만 도는 시간대에는 미발행 나이가 약 3시간까지 정상이다. 그래서 회수 실행이 잰 나이는 별도 지표와 임계(4시간)로 본다(결정 1 제안 기본값의 결과).
- 꺼져 있던 앱이 켜지면 오래된 건이 남아 있을 수 있다. 앱은 보정 시도가 한 번 끝난 뒤에 나이를 재므로 정상 회수가 1시간 호출을 울리지 않는다. 보정이 실패로 끝나도 나이를 잰다. 성공했을 때만 재면 보정이 계속 실패하는 동안 지표가 비어 호출이 울리지 않는다.

### 11.5 SES 결과 수신과 평판 위험

- 실제 메일 발송 전 필수 조건(DEC-212 N1): 계정 단위 평판 위험(O-14)을 Owner가 확인하기 전에는 SES 발송 스위치를 끈 상태로 둔다. 기본값은 꺼짐이고, 확인 뒤에만 켠다. 이 조건은 발효 조건이 아니라 발송 전 조건이다.
- 알림 전용 configuration set(`notification-<env>`)을 만들고, 모든 알림 메시지에 태그 `dispatch_key_hash`를 붙인다(결정 11 승인, 평판 위험 수용은 미결).
- 이벤트 대상: Send, Delivery, Bounce, Complaint, Reject를 이벤트 수신 경로(EventBridge 또는 SNS → 수신 Lambda)로 보낸다.
- 수신 Lambda는 태그로 Dispatch를 찾아 결과를 조건부로 갱신한다(delivered, bounced, complained). 전달 확인이 없으면 `unknown_outcome`은 그대로 남는다.
- `sending` 상태에서 먼저 도착한 결과는 버리지 않는다(검수 MINOR-D). 처리 실패로 응답해 이벤트 재시도에 맡기고, 재시도 한도를 넘기면 수신 경로의 실패 목적지(DLQ)로 보낸다(RPL-581에서 만든다). 상태가 `provider_accepted`나 `unknown_outcome`으로 바뀌면 재시도된 결과가 적용된다. 따로 저장해 두고 나중에 합치는 방식은 쓰지 않는다. 두 번째 쓰기 경로와 병합 규칙이 생기기 때문이다. `sending`은 응답을 받거나 lease가 끝날 때까지 수십 초 안에 바뀌므로 재시도로 대부분 흡수된다. 재시도 설정 값은 RPL-581에서 정하며 NOT_RUN이다. 처리 순서: (1) 상태가 `sending`이면 예외로, 위 문장대로 처리 실패로 응답해 재시도한다. (2) 그 밖의 상태에서 §7.1 전이 표에 없는 늦은 결과는 무시하고 성공으로 응답한다. 옛 값으로 덮지 않고 실패 목적지로 보내지 않는다(검수 NOTE-3). `delivered` 상태에 온 Complaint는 전이 표대로 `complained`로 바꾼다(§7.1). 상태가 바뀌지 않는 늦은 Bounce·Complaint도 `SUPPRESS#` 등록은 상태 갱신과 따로 항상 처리한다(아래 Bounce·Complaint 규칙, 기존 규칙). 발송 중단 목록에 오르는 것을 상태 판정에 묶지 않는다.
- Bounce·Complaint는 `SUPPRESS#` 항목을 만들어 이후 발송을 막는다. 상태 갱신과 따로, 상태가 바뀌지 않는 늦은 Bounce·Complaint에도 항상 처리한다. 같은 주소의 `SUPPRESS#`가 이미 있으면 조건 실패를 성공으로 처리한다(재시도 중 중복 실행 대비).
- 공유 평판 위험: 같은 SES 계정의 평판이 인증 메일(OTP)과 공유된다. 알림 발송의 반송률이 오르면 OTP 도달률이 떨어질 수 있다.
  - 완화: 알림 전용 발신 하위 도메인과 configuration set 분리, 반송률 임계 초과 시 알림 발송 자동 중지(킬 스위치), 발송 상한(Dispatch 동시성 제한)(결정 11 승인, 평판 위험 수용은 미결).
  - 잔존 위험(명시): 계정 단위 평판은 분리되지 않는다. 반송·불만 증가로 자동 중단이 발동하면 같은 SES 계정의 다른 메일, 인증 메일(OTP 등)도 도달이 떨어지거나 제한될 수 있다. 이 위험 수용은 2026-12-23 Owner 지시에 없으므로 미결이다(§19 O-14).
  - 자동 중단 동작(기준 수치는 제안값, Dev 측정 뒤 확정): 반송률 또는 불만율이 임계를 넘으면 새 발송과 대기 중(pending·retry_wait) Dispatch를 보류한다. 재개할 때 각 Dispatch의 Intent 만료, 수신 설정, 계정 상태, 억제 목록을 다시 확인한다. 보류 중 만료된 건은 보내지 않고 suppressed로 둔다. 이미 sending인 건은 §7.2 규칙을 따른다(재발송 없음).

### 11.6 숨은 비용

- 알람이 많으면 피로가 생긴다. 호출 알람은 표에서 '호출'로 적은 열 가지로 제한한다: 수신 큐 30분 초과, DLQ, 주력 Outbox 미발행 30분 초과, Outbox 격리, Outbox DEAD, Outbox 발행 정체, 전환기 Outbox 미발행 1시간 초과, 발화되지 않은 정본, 조회 실패로 인한 dead, Consumer Quarantine 생성. unknown_outcome과 반송률은 일일 검토·발송 중지 확인 대상이며 호출이 아니다.

## 12. (j) 비용 추정

### 12.1 주의

- 이 절은 추정이다. AWS 공개 가격 페이지를 이번 작업에서 조회하지 않았다(NOT_RUN). 단가는 재확인 전 **UNKNOWN 추정**이다.
- 가정 트래픽: 월 이벤트 5만 건, 발송 시도 10만 건(이메일 3만, Web Push 7만), 월 Inbox 쓰기 5만, 읽음 갱신 10만, 활성 사용자 5,000명, 리전 ap-northeast-2.
- 환경 배수: Dev와 Prod를 따로 계산한다. Dev는 트래픽이 작지만 고정 항목(알람, 키, 시크릿)은 같다고 가정한다.

### 12.2 항목별 추정

| 항목 | 가정 계산 | 추정 월 비용 | 상태 |
|---|---|---|---|
| SQS 요청 | 발행 5만 + 수신 약 2만(배치) + 삭제 5만 + 보정 | 무료 구간 내 가능성 높음 | 단가 UNKNOWN |
| DynamoDB 쓰기 | 항목당 2배(트랜잭션) × 약 4항목 × 5만 + 갱신 약 30만 → 약 70만~100만 WRU | 약 1~2 USD | 단가 UNKNOWN |
| DynamoDB 읽기 | 약 100만 RRU + 계정 상태 읽기(발송 건당 1회, 약 10만 RRU) + Outbox 측정(Producer별 월 약 5.2만 회 질의: 샤드 10 + 파티션 2, 10분 주기) | 1 USD 미만 | 단가 UNKNOWN |
| DynamoDB 저장·PITR | 보존: Inbox 90일, ProcessedEvent 30일(§6.3). ProcessedEvent 항목 수 = 월 이벤트 5만 × 보존 일수 ÷ 30. 16일이면 약 2.7만 항목(50,000 × 16 ÷ 30 = 26,667), 30일이면 5만 항목(50,000 × 30 ÷ 30). 증가율은 30 ÷ 16 = 1.875배(약 1.9배). 쓰기와 읽기 횟수는 변하지 않는다. TTL 삭제가 늦으면 실제 항목 수는 더 많다. PITR은 Prod만 켠다고 가정 | 1~3 USD(기존 전체 추정. 단가와 항목 크기가 UNKNOWN이라 16→30일 증분의 달러 값은 계산하지 못함) | UNKNOWN |
| 용량 모드 | On-demand 가정(DEC-093과 같은 방식) | 사용량에 따름 | 확인 필요 |
| KMS 키 | 환경별 고객 관리형 키 1개 + 요청 수. `dest_hash`와 주소·endpoint 암호화에 사용 | 키당 고정비 + 소액 | UNKNOWN |
| Secrets Manager | VAPID 키 등 환경별 1~2개 | 시크릿당 고정비 | UNKNOWN |
| Lambda | 호출 약 50만, 평균 0.2초 × 512MB | 무료 구간 내 가능성 높음 | 단가 UNKNOWN |
| EventBridge 주기·발화 | 1분 발화 약 4.3만 + Outbox 측정 약 4,300(Producer별) + 전환기 보정 | 무료 구간 또는 소액 | UNKNOWN |
| SES | 3만 건 × 0.10 USD/1,000 | 약 3 USD | 단가 UNKNOWN |
| SES 결과 수신 경로 | 이벤트 수 × 경로 단가 | 소액 | UNKNOWN |
| Identity 계정 상태 조회 | 결정 12 (나) 경로와 같은 호출로 발송 배치마다 최대 한 번. Identity 서버가 발송 시간대에 깨어 있어야 한다 | Identity 쪽 깨움 비용이 추가된다 | 단가 UNKNOWN |
| Identity 이메일 조회 경로(결정 12 (나), 2026-12-23 승인) | 발송 배치(1분 주기)마다 최대 1회 호출. 최악은 하루 1440회 연속이며 Identity 서버가 상시 깨어 있게 된다. 발송이 있을 때만 호출하면 깨움은 발송 시간대에 한정된다 | Identity 쪽 깨움 시간에 따라 변동. 최악 상한은 상시 가동 | UNKNOWN(Identity 런타임 확인 필요) |
| 전환기 Relay VPC 경로 | §3.9 방식 A·B·C. 방식 A가 최대 고정비(약 20 USD 이상) | 방식별 상이 | 단가 UNKNOWN |
| CloudWatch 알람·로그 | 알람 약 20종. Outbox 알람은 Producer마다 따로 생긴다 + 로그 수 GB | 수 USD | UNKNOWN |
| 전환기 Aurora 깨움 | §3.4의 시간 상한 | ACU 단가 미확인 | Aurora ACU 단가 UNKNOWN |

### 12.3 요약

- 주력 경로(DynamoDB Streams, 공용 엔드포인트 Lambda)는 VPC 고정비가 없다.
- 발송 비용을 좌우하는 것은 Identity 조회 경로다. 결정 12 선택지에 따라 Identity 쪽 깨움 비용이 달라진다. 이메일 채널이 없으면 이 비용은 없다.
- 전환기 Relay의 VPC 비용과 Aurora 깨움은 §3에서만 다룬다. 전환기 종료와 함께 사라진다.
- Prod는 PITR, KMS, 알람이 추가된다.

### 12.4 확인할 것

- AWS 공개 가격(ap-northeast-2) 재확인(NOT_RUN)
- Identity 서버의 런타임과 깨움 특성 확인(결정 12 전제, NOT_RUN)
- Aurora ACU 단가, 재개 시간, 열린 연결의 영향 측정(NOT_RUN)
- 실제 Producer 이벤트량 측정 뒤 재계산

## 13. (k) 물리 결정표

| 항목 | 결정 | 근거 |
|---|---|---|
| DynamoDB 테이블 수 | 2(`notification-core`, `notification-pipeline`) | 사용자 중심 읽기와 발송 파이프라인의 쓰기 패턴을 나눈다. 두 테이블 트랜잭션 허용 |
| GSI 수 | 2(sparse). core: unread, pipeline: dispatch-due | 필요한 질의만 인덱싱 |
| 수신 큐 수 | 환경별 1 | ADR-0023 구독자별 큐 원칙. 카테고리별 금지 |
| DLQ 수 | 환경별 1 | 실패 격리와 재처리 단일 절차 |
| 큐 보존 | 수신 4일, DLQ 14일 | ADR-0023 §5 |
| Streams 샤드 | Outbox 테이블 기준, 쓰기 수에 따라 자동 | 측정 전 고정하지 않음 |
| Relay 빠른 경로 | 커밋 직후 | 지연 최소 |
| 전환기 Relay 보정 | 깨어 있을 때(하트비트 600초 이내) + 3시간 강제 | Aurora 깨움 최소화(§3.4). 주력 경로와 무관 |
| 하트비트 위치 | `notification-pipeline`의 `HEARTBEAT#<producer>` | 쓰기는 Producer, 읽기는 Relay만(§3.8) |
| 전환기 보정 한 호출 상한 | 500건, 60초 시간 예산 | Lambda 제한 시간과 DB 부하 |
| 발화·발송 주기 | 1분(due 포인터, Dispatch due) | 지연과 질의 수 균형 |
| 샤드 수 | 10 | 쓰기 쏠림 방지 측정 전 기본값. Outbox 샤드 수는 앱·Relay·측정이 같은 값을 쓰고, 바꿀 때는 이주로 다룬다. Outbox Relay는 조회 페이지 상한 11 이상 필요(§4.3) |
| lease | 60초 | 발송 제한 10초와 함수 30초 기준 |
| attempt 한도 | 5 | 독성 Dispatch 차단 |
| ProcessedEvent TTL | 30일(DEC-212, 2026-12-26 Owner 승인. 이 검수 PR에서 반영) | §6.3 |
| Quarantine TTL | 90일 | 무결성 위반 조사 기간 |
| Inbox 보존 | 90일(Owner 승인 2026-12-23, 결정 3) | 개인정보와 저장 비용 기준 |

## 14. (l) Drift 목록

분류: (1) 실제 제품·보안·비용 결정 → §16에서 Owner에게 올린다. (2) 필수 계약 수정 → 정본 문서 개정 PR이 필요하다. (3) 선택적 개선 또는 설계 기본값으로 확정. (4) 단순 문서 정합화.

| ID | 분류 | 충돌·공백 | 해소안 | 연결 |
|---|---|---|---|---|
| D1 | 2 | DynamoDB Outbox 정본 없음 | ADR-0027. 정본 distributed-consistency §5에 저장소 종류와 보존 규칙 추가 PR | ADR-0027 |
| D2 | 4 | Envelope 명명(camelCase 후보 vs snake_case 정본) | 정본 snake_case. §10 매핑 | — |
| D3 | 4 | 이벤트 명명 규칙 미정 | 정본 `<domain>.<aggregate>.<past-tense-fact>` 적용 | — |
| D4 | 3 | 순서·fan-out 요구 | 전역 순서 없음. 예약 순서는 §6.5. SNS 보류 | — |
| D5 | 3 | DLQ 런북 소유자 없음 | §11.2 초안. 운영 세션이 소유자 지정 | — |
| D6 | 3 | Aurora 접근 Relay의 VPC 비용 | 전환기 한정. 방식 A·B·C 비교(§3.9) | 결정 4 |
| D7 | 2 | ADR-0025·0026은 dev에 있다. 머리말은 둘 다 document_status: proposed, decision_status: accepted_with_constraints(dev 74431a2 확인) | 발효를 전제하지 않는다. 기본값은 진행. 두 문서의 방향이 바뀌면 Carelog·Finance Outbox 위치와 Relay를 재검토한다 | 결정 8 |
| D8 | 3 | SQS Gate 1 미승인(gate.sqs-introduction deferred) | 본 문서는 Gate 1 입력. Dev 큐 생성은 별도 승인 | 결정 7 |
| D9 | 4 | Shared Audit 책임 중복 위험 | Notification 사건은 감사 사실이 아니다. RPL-107·RPL-111과 책임을 나눈다. 본문 확인 NOT_RUN | — |
| D10 | 4 | Finance 저장소의 NATS 문구 | 본 저장소에 근거 없음. Finance 저장소에서 확인 NOT_RUN | — |
| D11 | 4 | causation_id 사용 | 정본 선택 필드. 예약 발화 Intent는 원천 event_id 기록 | — |
| D12 | 4 | Finance 알림 범위(사실 통지만) | 템플릿 allowlist로 강제. 정책 원문은 Finance 정본 확인 NOT_RUN | — |
| D13 | 1 | Carelog 리마인더 트리거 소유자 없음 | Carelog가 업무 사실을 발행, Notification은 발송 예약만 소유(권장) | 결정 5 |
| D14 | 2 | AWS V1 런타임(ADR-0022 in_review: 독립 EC2 4대)과 서버리스 가정의 충돌 | 정본 런타임 기준 확인 후 ADR-0022 또는 본 설계를 개정 | 결정 8 |
| D15 | 4 | Aurora 파라미터(min 0, auto_pause 900s) 근거 없음 | platform-infra Terraform 확인 NOT_RUN. §3.2 전제 | — |
| D16 | 3 | VAPID 키 보관 | Secrets Manager. 생성은 운영 세션, 승인 뒤 | 결정 9 |
| D17 | 4 | 입력 상태 목록에 `sending`·`unknown_outcome` 없음 | §7.1에 추가 | — |
| D18 | 4 | 입력 요청의 레인 명명(B~F)과 명세(A~D) 불일치 | §15.1 티켓 기준 | — |
| D19 | 2 | ADR-0023 §8 "내부 Job = Spring Boot Worker + JPA"와 Lambda + DynamoDB lease 차이 | ADR-0027 §4.4에 명시적 예외를 둔다(2026-12-24 Owner 승인, DEC-208, Shared Notification 한정). ADR-0023 본문은 바꾸지 않고 상호 참조만 둔다 | 결정 13 |
| D20 | 4 | ADR-0023 §5 DLQ 보존 | ADR-0023 §5는 DLQ 보존을 길게 "검토"하라고 권고한다. 그 권고에 따라 수신 4일, DLQ 14일로 반영(§11.1) | — |
| D21 | 2 | 정본 distributed-consistency §5 요구(결정적 ID, 보존, 재생) | §3.10, §4.6, §11.2 반영. 정본 개정 PR은 D1과 함께 | D1 |
| D22 | 2 | Identity 계약(`identity.account.*`, 내부 조회 API)이 Draft 후보 | Identity 계약 승인이 RPL-581 시작 조건 | §15.4 |
| D23 | 1 | 연락처 이메일을 이벤트에 싣는 방식이 정본 민감정보 규칙(§13)과 충돌 | 이벤트에 싣지 않는다. 발송 직전 조회로만 얻는다(결정 12 승인, 2026-12-23) | 결정 12 |
| D24 | 2 | DEC-093: 계정 정본 복제 금지. 초안의 투영 방식은 위반이었다 | 복제하지 않는다. 계정 상태는 Identity 정본을 결정 12 (나) 경로로 조회한다. 이 조회 주체 추가는 계약 개정 선행(정정 완료) | D25 |
| D25 | 2 | platform-v2-auth-contract §3.2: `account_status` 정본 읽기 범위는 Identity다. Notification 조회는 계약 밖이다 | 계약 개정으로 Identity의 서비스 인증 조회 경로(결정 12 (나))에 Notification 호출 주체를 추가한다. 다른 테이블의 IAM 읽기 권한은 대안으로만 남긴다 | §15.4 |
| D26 | 2 | 세션 폐기 이벤트 계약 없음 | `identity.session.revoked` 계약 추가 | §15.4 |
| D27 | 2 | 하트비트 쓰기 역할이 Producer에서 `notification-pipeline`에 쓰는 cross-service IAM(방식 A·B에서만 필요) | 키 조건으로 자기 producer 키만 허용. 운영 세션이 IAM 생성. 방식 C는 불필요 | §3.8 |
| D28 | 3 | 제품 멤버십 재검증 원천 없음 | v1 제외(Producer 이벤트 시점 확인). 한계로 기록 | §9.1, §17 |

### 14.1 Owner 결정 후보 14건 분류

| 결정 | 분류 | 처리 |
|---|---|---|
| 1 Relay 방치 건 최악 지연 | 3 | 설계 기본값: 3시간 강제 보정 + 깨어 있을 때 보정. 6시간이나 30분을 택하면 비용·지연 결정이 된다 |
| 2 이메일 결과 불명 건 재발송 | 1 | §16 |
| 3 Inbox 보존 기간 | 1 | §16 |
| 4 전환기 Relay VPC 방식 | 3 | 설계 기본값: C(Producer 앱 안 보정, 전환기 한정). A를 택하면 고정비(약 20 USD 이상) 결정이 된다 |
| 5 Carelog 리마인더 원천 | 1 | §16 |
| 6 저장소 해석 | 3 | 설계 기본값: 기존 DynamoDB 사용 범위 내 2 테이블 |
| 7 SQS Gate 1 승인 | 3 | 기존 Gate 유지. 큐 생성은 Gate 1 승인 뒤 운영 세션이 한다. 이 문서로 승인되지 않는다 |
| 8 ADR-0025·0026을 document_status proposed 상태로 두고 진행(dev 반영) | 2 | D7, D14 정본 확인. 기본값 진행 |
| 9 VAPID 키 | 3 | 기존 Gate 유지. 비밀값 생성은 승인 뒤 운영 세션이 Secrets Manager에 둔다 |
| 10 DLQ 장기 보관 | 3 | 설계 기본값 14일, 장기 보관 없음 |
| 11 SES 발신 분리와 평판 위험 | 1 | §16 |
| 12 이메일·계정 조회 방식 | 1 | §16 |
| 13 ADR-0023 §8 해석 | 4 | D19 문서 정합(ADR-0023 본문은 바꾸지 않고 상호 참조만 둔다) |
| 14 코드 호스팅과 API 노출 | 3 | 설계 기본값: 공유 플랫폼 서비스 저장소의 모듈, 기존 Gateway 경유, 수신자는 인증 주체에서 얻는다. 별도 저장소는 새 MSA처럼 보이므로 버린다 |

### 14.2 분류 요약

- (1) 실제 결정: D13, D23 → Owner 결정 5건(§16: 2, 3, 5, 11, 12)
- (2) 정본 개정 필요: D1, D7, D14, D19, D21, D22, D24, D25, D26, D27 → 10건
- (3) 설계 기본값: D4, D5, D6, D8, D16, D28 → 6건. 번호 결정 1, 4, 6, 7, 9, 10, 14는 제안 기본값이며 Owner 결정이 아니다. Owner 결정은 5건(2·3·5·11·12)이다
- (4) 문서 정합화: D2, D3, D9, D10, D11, D12, D15, D17, D18, D20 → 10건

## 15. (m) 구현 레인과 의존 순서

### 15.1 레인 대응

입력 명세의 레인 A~D와 Jira 티켓 구성이 다르다. 아래는 티켓 기준이다(D18).

| 레인 | 티켓 | 범위 | 계약 경계(소비하는 절) |
|---|---|---|---|
| A | RPL-578 (이 문서) | ADR, 상세 설계, 스키마 동결본 | 계약 원본 |
| B | RPL-579 | (선행 입력: RPL-599 공통 Outbox 모듈, dev 병합됨. 현황과 차이 정리는 §4.7) 모듈 확장 E-1·E-2, Producer Outbox 연결, SQS 발행 구현, 주력 Streams Relay, 전환기 Relay(결정 4 방식 따름), 수신 큐·DLQ, Consumer 검증·원자 기록 | §3, §4, §6 |
| C | RPL-580 | Intent, Inbox, 읽음·전체 읽음, 조회 API, 수신 설정 API, 구독 등록 API | §5.2, §9.4 |
| D | RPL-581 | Dispatch 상태 기계, SES 어댑터, Web Push 어댑터, 발송 직전 재검증, 계정 상태 읽기, SES 결과 수신 | §5.3, §7, §9, §11.5 |
| E | RPL-585 | Schedule 정본과 포인터, 발화, 변경·취소 | §5.4, §6.5, §8 |
| F | RPL-590 | 통합 테스트, DLQ 리허설, 알람, 비용 실측, E2E | 전 절 |

### 15.2 의존 순서

```text
A(RPL-578 계약 승인, 스키마 동결)
  └─> 선행 의존(계약 개정·IAM, §15.4): 계정 상태 읽기, 세션 폐기 이벤트, 이메일 조회 경로
        └─> RPL-599(F4 공통 Outbox 모듈) 입력을 받아 B(RPL-579: Outbox 적용·Relay·Consumer 골격)
              └─> C(RPL-580: Intent·Inbox·구독 API)
                    ├─> D(RPL-581: Dispatch 어댑터, 재검증) ── RPL-580 스키마 동결 뒤 시작(§15.3)
                    └─> E(RPL-585: 예약) ── O-10 결정 뒤 시작(결정 5는 2026-12-23 승인됨)
                          └─> F(RPL-590: 통합·복구·관측·비용·E2E)
```

### 15.3 병렬 가능 여부

- B와 C 일부: §5.2 스키마 동결 뒤 C의 API와 B의 Consumer 원자 기록이 병렬 가능하다.
- C와 D: §5.3 Dispatch 스키마 동결 뒤 D를 시작한다. 어댑터 작업은 Test Double로 시작할 수 있다. D의 실제 재검증은 선행 의존이 끝나야 한다.
- D 중 결정 2·11·12에 걸린 부분(재발송 규칙, SES 발신 분리, 이메일·계정 조회 경로)은 2026-12-23 승인으로 설계가 확정됐다. 실제 조회 연결과 발송 설정은 선행 의존(Identity 계약 개정, 서비스 인증 키 권한, SES 전용 주소)이 끝난 뒤 붙인다. 나머지 골격은 Test Double로 먼저 시작할 수 있다.
- E: O-10(예약 정본 종결 기록) 결정 전에는 시작하지 않는다. 결정 5는 승인됐다.
- F: 모든 레인 뒤. 실제 Dev 큐 검증(Gate 2)은 Gate 1 승인 뒤에만.

### 15.4 선행 의존과 후속 티켓 후보 (생성하지 않음)

| 항목 | 이유 | 담당 후보 | 시작 조건 |
|---|---|---|---|
| 계정 상태 조회 경로 계약 개정과 서비스 인증 키 권한 | D25. 결정 12 (나)와 같은 경로 하나로 계정 상태와 이메일을 조회한다. RPL-581 재검증의 선행 | Identity 계약, Gateway, 운영 세션(IAM) | RPL-581 시작 전 |
| 이메일 주소 조회 경로(결정 12 (나)) | D23, D25. 서비스 인증 조회 경로 신설 | Identity, Gateway | 결정 12는 2026-12-23 승인됨. 계약 개정 뒤 |
| 세션 폐기 이벤트 `identity.session.revoked` | D26. 구독 비활성화 원천 | Identity | RPL-580 구독 API 전 |
| 계정 상태 변경 이벤트(`identity.account.*`) | 계정 비활성화 우선 발행. Draft | Identity | 계약 승인 뒤 |
| 하트비트 쓰기 IAM(방식 A·B에서만, C는 불필요) | D27 | 운영 세션 | 전환기 Relay 시작 전 |
| Outbox 측정 함수의 읽기 권한 | §11.3 미발행 나이·격리·DEAD 건수. Producer Outbox의 due 색인 조회만 허용한다. 색인에 payload도 들어 있으므로 키 속성만 읽게 제한하고, 건수도 키로 센다. 쓰기와 기본 테이블 읽기는 주지 않는다. Relay와 다른 역할을 쓴다 | 운영 세션(IAM) | 요구 확정은 RPL-579 시작 전, 생성은 Gate 1 승인 뒤 |
| 지표 전송 권한 | §11.3에서 코드가 직접 남기는 지표. 측정 함수, Relay, Consumer, Dispatch, 예약 발화, 전환기 회수 실행의 역할에 각각 준다. 알림 지표 이름 공간으로 제한한다 | 운영 세션(IAM) | 위와 같음 |
| Outbox 운영자 권한 | DEAD·격리 항목의 조회와 `requeueDead`·`releaseQuarantined`(§4.4). 조회와 재처리를 나누고, Relay·측정 역할과 분리한다 | 운영 세션(IAM) | 첫 Producer 연결 전 |
| Producer Outbox 원본 읽기 권한(운영자 역할) | §11.2 무결성 대조. 읽기 전용, 해당 Producer의 Outbox 테이블 조회만 허용한다. Consumer·Dispatch 역할에는 주지 않는다 | 운영 세션(IAM) | 첫 Producer 연결 전 |
| 전환기 강제 보정 스케줄과 실행 권한(방식 C를 쓸 때만) | §3.9. 스케줄 역할은 정해진 회수 실행만 시작할 수 있다. 회수 실행은 앱과 다른 역할과 DB 사용자를 쓰며, Outbox 테이블 조회·갱신과 수신 큐 전송만 허용한다. 지표 전송은 위 "지표 전송 권한" 행을 따른다 | 운영 세션, 제품 저장소 | 전환기 Relay 시작 전 |
| 실제 메일 발송 전 조건(O-14, DEC-212 N1) | 계정 단위 평판 위험을 Owner가 확인하기 전에는 SES 발송 스위치를 끈다 | Owner 확인, 운영 세션 | 실제 메일 발송을 켜기 전 |
| 큐·테이블·IAM 생성 요청 | 운영 세션 소유 | platform-infra | Gate 1 승인 뒤 |
| Producer Outbox 구현(제품별 1건)과 published-events 계약 | 이 설계를 쓰는 Producer가 없으면 알림이 생기지 않는다 | 제품 저장소별 | 각 제품 계획 |
| SES 결과 수신 경로와 configuration set | §11.5 | RPL-581 또는 운영 세션 | RPL-581 |
| RPL-599 공통 Outbox 모듈(F4) | B(RPL-579)의 입력. DynamoDB Adapter와 Relay 실행기는 dev 병합됨. PostgreSQL Adapter·SQS 발행·앱 연결은 없음(§4.7) | 플랫폼 구현 레인(RPL-595) | 확장 E-1·E-2(§4.7)는 첫 Producer 연결 전 |

### 15.5 숨은 비용

- 선행 의존이 빠지면 구현이 끝나도 발송되지 않는다. 계정 상태 조회 경로 계약과 서비스 인증 키 권한이 RPL-581 시작 조건이다.
- 이 의존은 Identity 쪽 계약 개정이 필요하므로 일정이 Notification 자체 구현보다 길어질 수 있다.

## 16. Owner 결정 (분류 1: 실제 제품·보안·비용 결정)

Owner에게 올리는 결정은 5건이다(실제 제품·보안·비용). 각 항목은 추천 1개다. 기술 세부(결정 1·4·6·7·9·10·14)는 제안 기본값으로 두고 §14.1에서 처리한다. 결정 1·4를 A로 바꾸면 고정비·지연 결정이 생기므로 그때 다시 올린다. 큐 생성과 비밀값 생성은 기존 Gate가 그대로 적용된다. 답은 해당 결정만 승인한다.

| # | 결정 | 선택지 | 추천 | 추천 근거 |
|---|---|---|---|---|
| 2 | 일반 이메일·Web Push 결과 불명 건 | A: 재발송 금지 / B: 재발송 | A — **승인 2026-12-23** | 중복은 되돌릴 수 없다. 누락은 In-App 설정이 켜진 경우 Inbox로 보완된다(§7.4). 이메일 조정은 결정 11의 결과 수신을 전제로 한다. 필수 보안 알림은 기존 계약을 유지한다 |
| 3 | Inbox 보존 기간 | 90일 / 365일 / 무기한 | 90일 — **승인 2026-12-23** | 개인정보 최소화와 저장 비용 |
| 5 | Carelog 리마인더 원천 소유자 | Carelog가 업무 사실 발행, Notification은 발송 예약 소유 / Notification이 업무 판단까지 소유 | 전자 — **승인 2026-12-23** | 일정 사실과 변경·취소의 정본은 Carelog가 소유한다. Notification은 발송 예약과 전달을 담당한다 |
| 11 | SES 알림 발신 분리와 평판 위험 | 알림 전용 발송 주소 + configuration set + 반송·불만 증가 시 자동 중단 / 인증 메일과 발신 경로 공유 | 전자 — **승인 2026-12-23(전용 주소·자동 중단). 자동 중단 기준 수치는 제안값. 계정 단위 평판 위험 수용은 미결(§19 O-14)** | 인증 메일 도달률을 보호한다. 계정 단위 평판은 분리되지 않아 자동 중단 시 다른 메일도 제한될 수 있다 |
| 12 | 이메일 주소와 계정 상태 조회 방식 | (가) Identity 서버 안에서 발송 / (나) 서비스 인증 조회 경로 신설 / (다) 연락처 최소 사본 | (나) — **승인 2026-12-23** | 이메일 주소는 저장하지 않고 발송 직전 Identity에서 조회한다. 계정 상태는 모든 채널에서 발송 직전 계정 단위 조회로 확인한다. 이메일 주소는 이메일 채널에서만 같은 계약의 응답으로 추가로 받는다. Identity 계약 개정과 서비스 인증 키 권한이 선행이다(§15.4) |

### 16.1 결정 12 선택지 비교

| 항목 | (가) Identity 서버 안 발송 | (나) 서비스 인증 조회 경로(추천) | (다) 연락처 사본(DEC-093 예외) |
|---|---|---|---|
| 도달 경로 | 발송 책임이 Identity로 이동 | Notification Lambda → Gateway 서비스 인증 경로 → Identity | 사본을 Notification 저장소에 둔다 |
| VPC 필요 | 없음(Identity 쪽 경로) | 없음(공용 엔드포인트 호출) | 없음 |
| Identity 서버 꺼짐 시 | 발송 불가. 재시도 기간 동안 대기 | 조회 실패 → retry_wait. 72시간 뒤 dead | 발송 가능(사본이 있으면) |
| 비용 | Identity 쪽 깨움과 SES 호출이 Identity로 이동 | 발송 배치마다 조회 호출. 깨움은 발송 시간대에 한정 | 사본 저장 비용은 작다. 동기화와 정합성 확인 비용이 든다 |
| 결합도 | 높음. 발송 채널이 Identity에 묶인다 | 중간. 인증 계약과 Gateway 정책을 개정한다 | 낮음 |
| 보안 | 연락처가 Identity 밖으로 나가지 않는다 | 서비스 인증 토큰으로만 접근. 계정 단위 조회로 범위를 제한한다 | 연락처 사본이 생긴다. DEC-093과 충돌한다 |
| 추천 여부 | 보류(결합도) | 추천 | 추천하지 않음(DEC-093 복제 금지) |

- (나)의 선행 의존: Identity 인증 계약 개정, Gateway 경로 신설, 서비스 인증 키 발급 정책(운영 세션). 결정 승인 뒤 §15.4로 진행한다.
- (나)의 보안 조건: 서비스 인증 키 권한을 조회 전용으로 제한한다. 호출 한도를 계정 단위와 전체 단위로 둔다. 계정이 없음과 비활성을 같은 응답으로 돌려 계정 존재를 노출하지 않는다. 인증 키 교체 주기와 긴급 폐기 절차를 둔다. Notification 쪽 로그에는 조회 결과의 식별자를 남기지 않는다.

### 16.2 결정 기록 규칙

- Owner가 확정하면 결정 기록에 한 줄을 추가한다(날짜·결정·근거 링크·Jira 키). 이 문서에는 링크만 둔다.

### 16.3 2026-12-23 승인 기록과 승인 밖 항목

- 승인 원문 요지(2026-12-23 Owner가 Platform Main 세션에 직접 지시, DEC-199): 일반 이메일·Web Push unknown_outcome 자동 재발송 금지, Inbox 90일, 일정 사실·변경·취소 정본은 Carelog, 알림 전용 발송 주소와 자동 중단(기준 수치는 제안값), 이메일 주소 미저장과 발송 직전 Identity 조회, 필수 보안 알림과 인증 메일은 기존 계약을 유지한다(승인 원문). 이 경로에 넣지 않는다는 것은 설계 해석이다.
- 승인으로 풀린 항목: 결정 2·3·5·11(전용 주소·자동 중단)·12. DEC-093 해석(계정 정본 복제 금지)은 이 승인에서 이메일 주소에 대해 확정됐다(O-8).
- 승인으로 풀리지 않은 항목: 계정 단위 SES 평판 위험 수용(O-14). 필수 보안 알림의 이 경로 제외는 설계 해석이다(Owner 승인 원문은 기존 계약 유지). 기존 발송 경로의 코드 존재는 UNKNOWN. Identity 계약 개정과 서비스 인증 키 권한. 재시도·임계 수치는 모두 제안값이다.

## 17. 알려진 한계 (병합 전 수정 대상 아님)

- 제품 멤버십은 발송 직전 재검증에서 제외했다(D28). 멤버십이 끝난 뒤 발송 전까지 지연 동안 알림이 갈 수 있다.
- 발화 뒤 취소는 대기 중 발송만 억제한다. 이미 제공자에 전달된 발송은 회수하지 않는다.
- 재검증과 외부 호출 사이 수 초의 창에서 취소가 들어오면 발송된다.
- 취소 이벤트의 발행이 최대 약 10분 늦을 수 있어, 그 안에 발화하는 예약은 취소했는데도 발송될 수 있다(§8.4). Streams 배치 대기 1~2초로 신호를 놓치는 경우를 줄일 수 있는지는 RPL-579에서 검토한다. 정한 값이 아니다.
- 전환기 PostgreSQL 경로는 트래픽이 없을 때 방치 건이 최대 3시간 지연된다(결정 1, 제안 기본값).
- 웹 푸시(Web Push) 응답 불명 건은 재발송하지 않으므로 사용자가 받지 못할 수 있다. 제공자 결과 수신 경로가 없어 확인할 수 없다. In-App 설정이 켜진 경우에만 Inbox가 보완한다(§7.4).
- 재개 위치 손실: 실행마다 새 어댑터를 만드는 Lambda에서는 샤드 앞쪽 막힌 항목이 많을 때 같은 샤드의 정상 건이 여러 실행 동안 밀린다. 측정값은 §4.3이다. 재개 위치를 저장소에 남기는 방식은 스키마·권한 변경이 필요해 이번 설계에 넣지 않았다.
- 격리 본문 미보관(ADR-0023 §4와의 차이): 무결성 위반 메시지는 ACK하므로 SQS에도 Quarantine에도 본문이 남지 않는다. Quarantine은 해시와 메타데이터만 둔다. ADR-0023 §4는 "제한된 Quarantine·Alert·Terminal Handling"을 요구하며, 본문 보관 여부는 원문에 없다. 원본 대조는 Producer Outbox 원본과 해시 비교로만 한다(§6.3, §11.2).
- DEAD 재처리 중복: DEAD 건은 실제로 큐에 도착했을 수 있다. 재처리는 처리 이력 확인 뒤 한다(§4.4, §11.2).
- 승인 뒤 남는 한계: 일반 알림 재발송 금지로 Web Push 응답 불명 건은 사용자가 받지 못할 수 있다. 계정 단위 SES 평판은 자동 중단 시 다른 메일까지 영향받을 수 있다(§11.5, O-14).
- 재시도 수치(백오프, 72시간, 시도 상한 약 20회, 알람 임계)는 제안값이다. Dev 측정 뒤 확정한다.
- 하트비트 600초 판정은 기록 간격 300초와 시계 편차를 가정한다. 편차가 크면 깨어 있음 판정이 틀릴 수 있다.
- 대상별 발행 상태(목적지별 성공 여부)는 향후 과제다. 지금은 Outbox 행 단위 `published_at`만 있다.
- 템플릿 본문의 다국어 처리는 v1 범위가 아니다. `template_version` 기준으로만 고정한다.
- 예약 정밀도는 1분이다. 초 단위 정밀도가 필요하면 §8.5 대안을 검토한다.
- Web Push 여러 기기에 대한 전송 순서·우선순위는 정하지 않았다.
- 전체 읽음 처리가 대량 항목이면 완료 시점은 비동기이며 응답 시점과 다를 수 있다.
- 잠금 화면 민감정보 노출 여부는 플랫폼별 동작에 따라 다를 수 있다. 일반 문구만 쓰는 것으로 완화한다.

## 18. 검증 계획과 NOT_RUN

### 18.1 이번 작업에서 실행한 검사

- `ohmyai knowledge check <저장소 경로>`: 문서 계약 검사(저장소 knowledge-check 워크플로와 같은 명령). 결과는 작업 보고에 기록한다. 상대 링크 존재 확인은 별도로 실행했다.
- 이 저장소에는 Makefile·package.json 검사 스크립트가 없다. CI는 knowledge-check.yml 템플릿 기준이며 PR에서만 돈다.

### 18.2 실행하지 않은 검사

| 항목 | 상태 | 이유 |
|---|---|---|
| AWS 공개 가격 재확인 | NOT_RUN | 가격 파일이 크고 이번 범위 밖 |
| SES 멱등 토큰 지원 확인 | NOT_RUN | 공식 문서 조회 범위 밖 |
| Aurora ACU·재개 시간·열린 연결 영향 측정 | NOT_RUN | 실환경 측정은 Dev Gate 이후 |
| RDS Proxy와 일시 정지 관계 | NOT_RUN | 공식 문서·측정 필요 |
| EventBridge Scheduler 1회성 예약 한도·취소 API | NOT_RUN | 검토 대안이며 채택 전 확인 |
| Finance·Carelog 저장소 문구 확인 | NOT_RUN | 이 저장소 밖 |
| RPL-107·RPL-111 본문 확인 | NOT_RUN | Jira 조회 없이 문서만 작성 |
| 부하·DLQ 리허설, Dev 실측 | NOT_RUN | 구현 전 |
| PR 체크(knowledge-check 워크플로) | NOT_RUN | pull_request 트리거에서만 돈다. 이 변경의 PR이 열린 뒤 PR 페이지에서 확인한다. 이 문서에는 실행 결과를 적지 않는다 |
| Identity 계약 개정 PR 검수, IAM 정책 검증 | NOT_RUN | 계약 개정은 이 PR 범위 밖이다(D25, D26) |

### 18.3 구현 뒤 시험 항목 (계정 조회 경로, 전부 NOT_RUN)

| 시험 | 기대 결과 | 상태 |
|---|---|---|
| 탈퇴 계정의 Web Push 거절 | 발송 직전 계정 단위 조회가 명시 응답 코드를 돌려주면 Web Push를 보내지 않고 suppressed로 처리한다. 구독이 남아 있어도 같다 | NOT_RUN(구현 전) |
| 명시 코드 밖의 404 응답 | suppressed로 바꾸지 않고 retry_wait와 알람 | NOT_RUN(구현 전) |

## 19. 열린 설계 항목 (설계로 닫지 않은 검수 지적)

이 절의 항목은 새 설계가 아니라 질문으로만 남긴다. 해결 전에는 구현 착수 근거로 쓰지 않는다.

- O-1 (정리됨) Streams 실패 목적지 큐는 두지 않는다(§4.2). 따라서 "수신 큐 1 + DLQ 1" 수치는 그대로다.
- O-2 (닫음) 큐 이름을 ADR-0023 §7 규칙(`<environment>-<service>-<purpose>[-dlq]`)에 맞춰 `<env>-notification-intake`, `<env>-notification-intake-dlq`로 고쳤다(§11.1). 원문 §7을 직접 확인했다. 정확한 이름은 Use Case 계약이라는 §7 단서를 따른다.
- O-3 (닫음) ADR-0023 §4 원문은 무결성 위반을 "제한된 Quarantine·Alert·Terminal Handling"으로 보내라고 한다. §11.3의 "Quarantine 생성 > 0 호출" 행이 Alert를 맡는다. 본문 보관 여부는 원문에 없어 차이로 §17에 적는다.
- O-4 SES 결과 조회 경로(§11.5): `dispatch_key_hash` 태그로 Dispatch를 찾는 접근 경로가 없다. GSI는 unread와 dispatch-due 두 개뿐이다. 역인덱스 추가 또는 조회 키 재설계가 필요하다.
- O-5 "ACTIVE 정본인데 대응 포인터가 없음"을 찾는 질의(§11.3 알람, §8.2)에 맞는 인덱스가 없다. 전체 스캔은 금지 원칙과 충돌한다.
- O-6 `address_hash`(§5 SUPPRESS 키)는 정의가 없다. 해시 방식, 키 사용 여부, 입력 정규화가 미정이다.
- O-7 §5의 "100항목" 한도가 채널별인지 대상(target)별인지 불명확하다.
- O-8 (닫음, 2026-12-23 승인) 이메일 주소와 계정 상태는 Notification에 저장하지 않고 발송 직전 Identity에서 조회한다(결정 12 승인). DEC-093(계정 정본은 복제하지 않는다)과 맞다. Identity 쪽 상태 범위는 계약 개정 때 확인한다.
- O-9 SES 송신 API의 호출자 지정 멱등 토큰 지원 여부(§7.4)는 NOT_RUN이다.
- O-10 예약 정본은 종결 400일 뒤 TTL로 지워진다(§5.3). 그 뒤 같은 `schedule_id`의 이벤트가 오면 §6.5의 `attribute_not_exists` 조건이 새 예약으로 받아들인다. 정본이 남아 있는 동안에는 되살아나지 않는다. 아직 결정하지 않았으며 RPL-585 시작 전에 정한다.

  | 선택지 | 방법 | 얻는 것 | 대가 |
  |---|---|---|---|
  | A. 정본 없는 변경 거부 | 생성만 새 정본을 만든다. 정본이 없는 변경은 ACK하지 않고 재수신한다 | 저장 항목이 늘지 않는다 | 변경이 생성보다 먼저 오면 재수신이 필요하고, 5회를 넘으면 DLQ로 간다. 400일 뒤의 생성 재발행은 막지 못한다 |
  | B. 종결 기록 유지(추천) | 종결할 때 템플릿 필드를 지우고 판정에 쓰는 값(식별자, 상태, 버전, 취소 표시)만 남긴다. TTL은 걸지 않는다 | 늦은 생성과 변경을 모두 막는다. §6.5 순서 규칙은 그대로다 | 예약마다 작은 항목이 계속 남는다. 식별자를 기한 없이 두어도 되는지 보존 정책 확인이 필요하다 |

  추천은 B다. 이미 종결된 예약이 다시 발송되는 것을 도착 순서와 관계없이 막기 때문이다. 새 테이블이나 정리 작업은 필요 없다.
- O-13 (좁힘) 계정 없음·탈퇴·비활성 응답은 Identity 계약이 정한 명시적 응답 코드만 suppressed로 처리한다. 404 등 그 밖의 비정상 응답은 retry_wait + 알람이다. 응답 코드 목록과 형식은 RPL-581 시작 전 Identity 계약 개정에서 정한다.
- O-14 (미결) SES 계정 단위 평판 위험 수용. 2026-12-23 승인 원문에 수용 문구가 없다. 자동 중단이 발동하면 같은 SES 계정의 인증 메일 도달이 영향받을 수 있다. Owner 확인이 필요하다(§11.5, 결정 11). 제안(미결정): 발효 조건에서 빼고 '실제 메일 발송을 켜기 전 조건'으로 옮기는 안을 Owner에게 올린다. [2026-12-26 DEC-212(N1)로 결정, 발효 전: 발효 조건에서 뺐다. 위험 수용이 아니며, 실제 메일 발송 전 필수 조건으로 옮겼다.]
- O-11 방향은 정리했다. 공통 모듈에 설계를 맞춘다(§4.7). 남은 것은 모듈 확장 E-1·E-2의 구현과, RPL-579가 정할 Relay 시도 한도·대기·임대 시간·페이지 상한 값이다.
- O-12 PostgreSQL Adapter가 공통 계약 시험의 임대·세대 비교를 §3.7의 한 트랜잭션 방식과 어떻게 함께 만족할지 정하지 않았다. 새 규칙은 여기서 만들지 않는다. Adapter를 만들기 전에 정한다. 재발행 기한의 `first_attempt_at`(E-3)도 같은 Adapter에서 쓴다(§3.10).

### 19.1 시작 전 결정 시한

| 항목 | 필요한 시점 | 근거 |
|---|---|---|
| O-10 예약 정본 400일 TTL과 종결 기록 | RPL-585 시작 전 | §5.3, §8, §19 O-10 |
| O-4 SES 결과 조회 키(`dispatch_key_hash` 태그로 Dispatch 찾기) | RPL-581 시작 전 | §11.5 |
| O-6 `address_hash` 정의(SUPPRESS 키) | RPL-581 시작 전 | §5.2 |
| D25 Identity 계약 개정과 서비스 인증 키 권한 | RPL-581 시작 전 | §15.4 |
| O-13 Identity 응답 코드 계약 | RPL-581 시작 전 | §9.1, §19 O-13 |
| SDK 자동 재시도 끄기와 SES 5xx 분류 | RPL-581 시작 전 | §7.2, §11.5 |
| O-14 실제 메일 발송 전 조건(DEC-212 N1) | 메일 발송을 켜기 전 | §11.5 |

RPL-579 시작 조건:
- 처리 기록(ProcessedEvent) 보존 30일, 최초 기록 시각(T0) 기준. 결정: DEC-212(N3, 2026-12-26). 충족.
- 재발행 허용 기한: P + 14일(§6.3). 결정: DEC-212(N3). 충족.
- Intent 보존: 미결. 결정 주체는 Owner로 통일한다(추천 90일, §19.2 결정 2). 재처리 가능 기간보다 길어야 하며, 무기한 보존은 개인정보 검토가 필요하다. RPL-579와 RPL-580의 Intent TTL 속성을 막는다.

### 19.2 미결 Owner 결정 (2026-12-28 최종 검수 반영)

아래 5건은 Owner가 아직 정하지 않았다. 추천안은 검수가 낸 제안이며 결정이 아니다. 결정 전에는 해당 항목을 확정된 값으로 구현하지 않는다. 결정이 나면 결정 기록에 한 줄을 추가하고 이 표를 고친다.

| 번호 | 결정 | 상태 | 추천안(미결) | 막는 티켓과 이유 |
|---|---|---|---|---|
| 1 | 보조 Lambda(SES 결과 수신, Outbox 측정, 만료된 sending 보정)를 ADR-0023 §8 예외에 포함할지(C-2) | 미결 | 포함 | RPL-579(측정 함수의 실행 형태), RPL-581(만료 sending 보정과 SES 결과 수신 Lambda). 미결 동안 이 셋은 DEC-208 예외 대상으로 읽지 않는다 |
| 2 | Intent 보존 기간 | 미결 | 90일(생성 시각 기준). 기한 밖 재처리는 사람이 확인 | RPL-579 시작 조건(§19.1), RPL-580의 Intent TTL 속성 |
| 3 | 탈퇴 뒤 알림 데이터 삭제 기한 | 미결 | 탈퇴 시각 뒤 7일(DEC-210과 같은 기준). 대상은 Inbox, Preference, 구독, Session 색인. SUPPRESS는 account_id를 지우고 address_hash만 남긴다. 구독 해지 기록(키·status·gen)과 탈퇴 표시(`ACCOUNT_CLOSED`)의 삭제 시점, 그리고 TTL 속성 없음(§9.4)은 이 결정에 따른다. 암호문은 해지 즉시 지운다(§9.4) | RPL-580(Inbox·Preference·구독 보관과 삭제). 기한이 없으면 구현자가 보존 기간을 추측해야 한다 |
| 4 | 수신 설정 항목이 없을 때 기본값 | 미결 | In-App과 Email은 켜짐, Web Push는 구독 등록을 동의로 본다 | RPL-580(수신 설정 API와 기본값), RPL-581(발송 직전 수신 설정 판정, §9.1). 꺼짐이면 알림이 전부 나가지 않고, 켜짐이면 동의 문제가 생긴다 |
| 5 | 결과 불명(`unknown_outcome`) 건의 수동 재발송을 v1에서 허용할지 | 미결 | 허용하지 않는다. 결과 불명 건은 자동·수동 재발송 없이 사람이 확인만 한다. §7.4의 "운영자가 수동 판단" 문구를 이 결정에 맞춰 고친다 | RPL-581(재발송 경로와 운영 화면). §7.4와 충돌하므로 결정 전에는 §7.4를 바꾸지 않는다. 늦게 온 결과 처리(§11.5)는 이 결정과 무관하다 |

확인 요청(결정 아님):
- Inbox 90일의 기준 시각은 생성 시각으로 적었다(§5.2). 승인 원문에는 기준 시각이 없다. 결정 3과 함께 확인받는다.
- 탈퇴 표시(`ACCOUNT_CLOSED`)가 DEC-093(계정 정본 비복제)과 양립하는지 확인받는다. 이 설계는 탈퇴 사실 한 비트 복사로 본다(§9.4 (e)).
- 탈퇴 표시를 쓰는 Identity 탈퇴 이벤트 계약은 Identity 계약 개정 뒤에 정한다. 지금은 Draft 후보(`identity.account.deleted`)만 있다(§9.4 (d)).
- VAPID 키 저장소: §9.3과 D16은 Secrets Manager, DEC-201은 SSM 기본이다. 상세 설계는 Secrets Manager를 따르며 차이는 확인 대기다(결정 9).


## 부록 A. 알림 Outbox와 감사 Producer가 같이 쓰는 것과 따로 두는 것

알림과 감사는 합치지 않는다. 같이 쓰는 것은 이벤트 필드의 뜻과 Outbox 라이브러리 코드뿐이다. 큐, DLQ, Consumer, 저장소는 각각 둔다. 알림 이벤트를 감사 기록으로 쓰거나 감사 이벤트로 알림을 만들지 않는다.

이 부록은 비교표이며 감사 계약을 바꾸지 않는다. 감사의 정본은 [ADR-0021](../../adr/ADR-0021-shared-audit-foundation-architecture.md), [ADR-0023](../../adr/ADR-0023-sqs-messaging-and-environment-isolation.md) §6, [Shared Audit Producer 계약](../../contracts/backend-service-foundation/shared-audit-event-contract.md)이다. 감사 필드는 platform-services dev `5db629b`의 `platform-core/shared-audit` `AuditEvent`에서 확인했다. 이 모듈에는 감사 Outbox나 큐 발행 구현이 없다. 유일한 수집 구현은 항상 "사용 불가"를 돌려주는 `UnavailableAuditEventCapture`다.

### A.1 이벤트 필드

| 필드 | 알림(§10) | 감사(`AuditEvent`) | 같이 쓸 수 있나 |
|---|---|---|---|
| `event_id`, `event_type`, `schema_version`, `occurred_at`, `producer` | 필수 | 필수 | 예. 재발행 때 `event_id`를 바꾸지 않는 규칙도 같다 |
| `correlation_id`, `causation_id`, `trace_id` | 조건부 | 선택 | 예 |
| `payload` | 템플릿별 허용 키와 타입 | 문자열 키·값. 이벤트별 허용 키 | 이름만 같다. 허용 목록은 따로 둔다 |
| 제품, 테넌트 | payload의 `product`, `tenant_id` | 최상위 `product`, `tenant`(유형 + ID), 선택 | 아니오. 위치와 구조가 다르다 |
| 대상 | `aggregate_type`, `aggregate_id` 필수. 예약은 `aggregate_version`도 필수 | `resource`(유형 + ID), 선택. 익명 사건에 대상 ID를 만들어 넣지 않는다 | 아니오 |
| 업무 전용 | `recipient_id`, `business_key`, `template_key`, `template_version`, `params`, `expires_at` | `actor`, `originating_actor`, `action`, `outcome` | 아니오 |

공통 모듈의 `OutboxEvent`에는 `eventId`, `eventType`, `partitionKey`, `payload`(문자열), `createdAt`만 있다. 나머지 Envelope 필드는 `payload` 문자열 안에 직렬화해야 한다. `eventId`는 `[A-Za-z0-9._-]{1,128}`만 받는다. `createdAt`은 Outbox 기록 시각이며 `occurred_at`을 대신하지 않는다.

### A.2 따로 둘 것

| 항목 | 알림 | 감사 |
|---|---|---|
| 큐 | `<env>-notification-intake` | 감사 전용 큐. 이름과 설정은 미정(AU-G3). 알림 큐 이름은 §11.1을 따른다 |
| DLQ | `<env>-notification-intake-dlq` | 감사 전용 DLQ. 조회·재처리 권한도 따로 둔다 |
| 보존 | 큐 4일, DLQ 14일. Inbox 보존은 결정 3 승인(90일, 2026-12-23) | 큐 보존은 미정. Ledger 보존은 `retention_class`로 분류하며 기간은 미정(AU-G4). 큐는 감사 보관소가 아니다 |
| 완료의 뜻 | Consumer가 Intent·Inbox·Dispatch를 기록한 뒤 ACK. 발송 성공이 아니다 | Append-only Ledger에 Commit한 뒤 메시지 삭제. SQS 전송 성공은 완료가 아니다 |
| 실패의 뜻 | 알림이 늦거나 빠진다. 만료·수신 거부는 `suppressed`, 한도 초과는 `dead`로 끝낼 수 있다 | 기록 누락이다. `SECURITY_CRITICAL`은 업무 Commit 뒤 유실을 허용하지 않으므로 알림의 `dead` 종료 규칙을 가져다 쓰지 않는다. 복구 방식은 AU-G8에서 정한다 |
| Outbox 위치 | 알림 Producer 자신의 저장소 | 감사 Producer 자신의 저장소. 현재 계약은 PostgreSQL `identity.audit_outbox`를 예정하며, 공통 모듈에 PostgreSQL Adapter가 없어 지금은 쓸 수 없다 |
