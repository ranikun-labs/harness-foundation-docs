# Identity 이관 준비용(staging)·백업·복구 계획 (RPL-565, 전체 이관 V-03·V-04)

- Status: Proposed. Owner 승인 전. 이 문서는 계획이다. AWS 리소스 생성, 권한 부여, 실제 PostgreSQL·DynamoDB 접근, 실제 적재, 쓰기 정지, PITR 활성화, 전환을 승인하지 않는다.
- Scope: [전체 이관 설계](./identity-dynamodb-full-migration.md) §8.6의 V-03(staging 테이블·IAM)과 V-04(PITR·백업 계획)를 채운다. 단계와 규칙은 full-migration §8.5의 M 번호와 매핑 명세를 그대로 쓰고, 여기서는 다시 정하지 않는다.
- 기준: 에픽 브랜치 `epic/RPL-559-identity-dynamodb` `aa70ebeb`. 이관 도구·계약 코드는 platform-services `09368b12`(에픽 브랜치에만 있고 dev에는 없다).
- 관련: [매핑 명세](./identity-dynamodb-mapping-spec.md)(V-01), [인증 계약](../../contracts/backend-service-foundation/platform-v2-auth-contract.md) 부록 R·M-13·N.5, [결정 기록](../../decisions/decision-log.md).

## 1. 결론

- 준비용 적재는 full-migration M3(Staging 적재)로 한다. 준비용 테이블은 운영과 같은 키와 속성을 쓰고, 운영 테이블과 이름만 다르게 둔다. 검증은 M4·M5에 따른다.
- 운영 적재는 준비용 결과를 복사하지 않고 같은 도구를 운영 테이블에 다시 실행한다. 되돌리기 도구(삭제)는 전환 전에만 쓴다. 전환 뒤 되돌리기는 M6의 역변환 경로만 쓴다.
- 백업과 복구는 PITR 35일(고정)과 원본 백업을 기준선으로 잡고, 복원 뒤에는 M-13 절차로 마커를 올린 뒤에만 트래픽을 연다.
- 막힌 것: (1) 0단계 집계 건수가 UNKNOWN이다. (2) 이관 도구는 dev에 없다. (3) 열린 Owner 결정이 §4에 있다. 이 셋이 풀리기 전에는 실행하지 않는다.
- 지금 할 수 있는 것: 이 계획 검토, §4 결정, 도구 변경 준비(문서와 시험 설계). 하지 않는 것: 리소스 생성, 권한 부여, 적재, 쓰기 정지, 백업 활성화, 전환.
- 단계 표기: full-migration 문서에는 M0~M7까지 있다. M8~M10은 없다.

## 2. 할 일(순서)

| 순서 | 내용 | 연결 | 승인 |
|---|---|---|---|
| 0 | 환경별 건수 집계(읽기 전용, 건수만). 집계 못 하면 UNKNOWN이고 멈춘다. 모두 0건이면 적재 도구를 생략할 수 있다 | full-migration §8.5 0단계 | Owner |
| 1 | staging 테이블 정의: 운영과 같은 키, 이름 `dev-identity-stg-<실행ID 앞 8자>-identity`·`…-account-status`, PITR 끔. 생성은 운영 세션 한 곳만 | V-03, DEC-085 | Owner Gate |
| 2 | M1 Export: 읽기 전용 역할로 한 번에 스냅샷을 읽는다. 도구는 REPEATABLE READ 읽기 전용 트랜잭션을 쓴다 | M1, 도구 `JdbcIdentitySource` | Owner Gate |
| 3 | M2 Mapping: 매핑 명세 §1 규칙을 쓴다. 격리는 §4.4 규칙을 쓴다 | M2, 매핑 §1·§4.4 | — |
| 4 | M3 Staging 적재: `attribute_not_exists` 조건 쓰기. 키셋 체크포인트로 재시작한다 | M3 | Owner Gate |
| 5 | M4 검증: 건수, 키 집합, 유일성, 이메일 잠금 보호, 시각, 회수 유지, 체크섬, 재실행 멱등, 부분 실패 재개 | M4 체크리스트 | — |
| 6 | M5 역변환 round-trip: 역변환 결과를 원천과 비교한다 | M5 | — |
| 7 | M6 Cutover(전환): 쓰기 정지 목록 전체, 최종 변경분 처리, 전환 판정 | M6, 쓰기 정지 목록 | Owner Gate |
| 8 | M7 보관·제거: Aurora identity 스키마는 보관 기간 동안 읽기 전용. 제거는 별도 Gate | M7, O-10 | Owner Gate |

- 검증 실패 시: M4 실패면 준비용을 비운 뒤 M3부터 다시 한다. 이유는 §5 제안 2.
- 재개(resume): 재개 실행은 준비 단계에서만 쓴다. 전환 판정은 처음부터 한 번에 읽은 실행만 쓴다(§5 제안 3).
- 쓰기 정지: 정지 목록은 full-migration §8.5를 따른다. 정지 중 확인은 건수와 최신 `updated_at` 두 번 비교다.

## 3. V-03 권한과 도구 API

도구가 실제로 부르는 DynamoDB API(platform-services `09368b12`, `DynamoIdentityTransferTarget.java`):

| 작업 | 도구 호출 | IAM 액션 | 역할(제안) |
|---|---|---|---|
| 조회·재비교 | GetItem(강한 일관성), Scan(페이지), Query(회원 항목 `pk`) | GetItem, Scan, Query | 이관 확인 읽기 역할 |
| 적재 | TransactWriteItems 안의 Put(`attribute_not_exists`) | PutItem | 이관 적재 역할(준비용 또는 운영 기간만) |
| 되돌리기 | TransactWriteItems 안의 Delete(값 일치, 회수 속성 4개 부재) | DeleteItem, 확인용 GetItem·Query·Scan | 이관 되돌리기 역할(승인 시만) |
| 원천 읽기 | SELECT만(세 표) | — | PostgreSQL 읽기 전용 역할 |

- ConditionCheckItem은 도구가 쓰지 않으므로 넣지 않는다.
- 회원 서비스(Identity Lambda) 권한은 바꾸지 않는다. Scan·Query·Delete를 넣지 않는다.
- 테이블 생성, 설정 변경은 운영 세션 한 곳만 한다(DEC-085, RPL-400). `github-terraform-apply` 역할은 데이터 본문 읽기가 거부되어 있으므로 이 역할에 이관 권한을 붙이지 않는다.
- 권한을 더 좁히려면 키 접두어 조건(`dynamodb:LeadingKeys`)을 쓴다. Scan은 접두어로 좁히기 어려우므로 기간을 짧게 둔다. 확인이 필요하다.

## 4. Owner 결정(열린 O 번호와 새 질문)

추천은 1개다. "확정"은 이미 Owner가 정한 항목이다.

| 번호 | 질문 | 상태 | 추천 | 이유와 버리는 것 |
|---|---|---|---|---|
| O-10 | Aurora 보존 기간, 롤백 기준, 백업 보관 기간 | 열림 | 원본 백업 보관 35일(PITR과 같은 기간). PITR 35일 유지. 잔존 기간 135일을 명시 기록 | 두 백업의 복구 시점 간격을 맞춘다. 버리는 것: 더 긴 롤백 창과 저장 비용(UNKNOWN). 135일은 파생 값이다(§6.2) |
| O-20 | 비밀번호 없는 계정 | 열림 | 먼저 수를 센다(UNK-K). 1건 이상이면 비밀번호 항목 없이 옮기도록 변환기를 바꾼다. 0건이면 거절을 유지한다 | 이전 초안의 "제외" 추천을 버리고 O-20을 따른다 |
| O-12 | 이전 계정의 이메일 잠금 | 확정(2026-12-22). 재인증 흐름은 열림 | `legacyUnverified` 표식. 재인증 흐름은 전환 전 확정 | 표식과 검사 3경로(R.1 선행 조건)가 준비되기 전에는 잠금을 쓰지 않는다 |
| O-21 | 옮기지 않는 시각 열의 보존과 `linkedAt` 출처 | 열림 | 옮기지 않고 원본 스냅샷에만 보존. `linkedAt`은 `created_at` | 역변환으로 복원하지 못하는 열이 생긴다 |
| O-22 | Carelog 가입 기록(완료·충돌) | 열림 | 옮기지 않는다. `PENDING`이 있으면 전환을 멈춘다 | 전체 이력 보존 비용 |
| O-23 | 격리 계정이 남았을 때 전환 조건 | 열림 | (가) 격리 0건이어야 전환한다 | 격리 계정은 DynamoDB에 없어 역변환 대조가 실패한다 |
| O-18 | 중복 이메일 처리 | 열림 | 발견하면 이전을 멈추고 Owner가 계정별로 정한다. 자동 병합 금지 | 빠른 전환. 도구는 현재 격리 방식이다(§6.2) |
| O-28 | 회수 목록의 보관 위치, 완전성 확인, 조회 방법 | 열림 | 빈 목록으로 보는 안은 제안이다(확정 아님) | 회수 목록은 삭제 대장(§4 번호 없음 1)과 다르다. PITR 재적용 기록(M-13 3번)을 같은 곳에 둘지는 확인이 필요하다 |
| O-7 | refresh 세션 이전 | 확정 | 옮기지 않는다. 전환 때 한 번 다시 로그인 | 계약 부록 R.3. DEC-185 B-3과 같다 |
| O-16 | 기존 세션·refresh | 확정 | O-7과 같음 | 매핑 §1.4 |
| O-19 | Finance 이용 자격 | 확정 | `ACCT#<id>` / `ENT#FINANCE_HARNESS`, `state`·`grantedAt`·`revokedAt`·`source` | 계약 부록 R.2. 원천은 `external_identities`의 `provider='finance-reference'` 행이다(매핑 §1.2a) |
| O-14 | 시각 형식 | 확정 | epoch 초 숫자. 마이크로초는 `<속성>Micros`에 보존 | 매핑 §4.3 |
| O-15 | 이메일 정규화 | 확정 | trim → NFC → 소문자. NFKC 결과가 다르면 거부 | 매핑 §4.1. 배포 전 기존 `owner_hmac` 행을 확인 |
| — | 이메일 잠금 키 | 확정(DEC-167) | `<keyId>#HMAC`. 평문 키는 만들지 않는다 | 설계 §4.2 표기를 고친다(§6.2) |
| — | 삭제 대장 위치 | 번호 없음 | 운영 세션이 계정 저장소와 분리된 곳에 만든다 | 인증 계약 N.9가 미정으로 남겼다. O-28과 다른 것이다 |
| — | 운영자 직접 쓰기 예외 | 번호 없음 | 이관 기간에만, Identity Lambda와 분리된 역할 | 설계 §4.4 표와 충돌한다. Owner 확인 필요 |
| — | shared_signup 기존 행 이전과 `IN_PROGRESS` 처리 | 번호 없음 | `IN_PROGRESS`가 있으면 전환을 멈추고, 행 존재를 먼저 센다(UNK-8) | 저장 위치 `SIGNUP#`은 계약 §3.11.2(DEC-170 발효)다. 기존 행을 옮길지는 정해지지 않았다 |
| — | 로그인 ID 평문 키 | 번호 없음 | 이번에는 그대로 둔다. 백업 보관(O-10)에 포함해 기록한다 | 런타임 조회 키라 바꾸면 런타임 변경이다 |

- DEC-192는 DEC-188의 계정 표 구조 부분을 대체했다. DEC-188을 인용할 때 이 대체를 함께 적는다.
- 재인증 흐름(R.1)은 O-12의 열린 부분이다. 전환 전에 확정해야 하며, 확정 전에는 표식을 지우지 않는다.

## 5. 설계 변경 제안

아래는 에픽 설계와 다른 안이다. 이유를 함께 적는다. Owner 승인 후 설계 문서를 고친다.

1. 적재 전 대상 확인을 넣는다(M3 앞). 이유: 도구의 적재 `complete()`는 대상 잔여를 보지 않는다(`IdentityTransferRunner` 168~185행). 되돌리기의 잔여 검사만 있다(210~212행). 기존 항목이 1개라도 있으면 중단한다. 도구 변경이 필요하다.
2. M4 실패 시 준비용을 비운 뒤 M3부터 다시 한다. 이유: 조건부 쓰기는 실패한 항목을 "이미 있음"으로 남긴다. 비우지 않으면 잘못된 값이 검증을 통과한 것처럼 남는다.
3. 전환 판정(M6)은 처음부터 한 번에 읽은 실행만 쓴다. 이유: 도구는 체크포인트 커서부터 이어 읽고, 판정(`switchable`)은 `readFromStart`를 요구한다(`Report.switchable`, 192~193행). 재개는 같은 시점의 원천이 아니다.
4. 적재의 되돌리기(삭제)는 전환 전 준비 단계에서만 쓴다. 전환 뒤에는 M6 Rollback(역변환 후 Aurora 반영)만 쓴다. 이유: 도구 되돌리기는 계정 묶음을 지우는 조작이라, 전환 뒤에 쓰면 실제 사용자 데이터를 지운다.
5. 운영자 직접 쓰기 예외를 설계 §4.4 IAM 표에 기간 한정으로 적는다(O 번호 없음, 위 §4). 이유: 도구가 직접 쓴다.
6. 준비용 이름 접두어 `dev-identity-stg-`를 쓰고, 운영 감사 선택기(`dev-platform-` 접두어)에 준비용 접두어를 함께 넣는다. 이유: `dev-platform-*` 권한 범위에 준비용 개인정보 테이블이 들어가지 않게 한다. 감사 선택기는 운영 세션이 바꾼다.
7. 이메일 잠금 키 표기를 설계 §4.2에서 `<keyId>#HMAC`로 고친다. 근거: 매핑 §1.3, DEC-167.

## 6. 백업과 복구(V-04)

### 6.1 기준선과 복구 절차

- 백업 시점: T0 쓰기 정지 직전(원본 PostgreSQL 전체 백업, 두 DynamoDB 테이블의 PITR 기준 시각 기록), T1 운영 적재 뒤 판정 전, T2 전환 직후(원본 읽기 전용 보관).
- DynamoDB PITR: 계정 상태 테이블은 켬, 삭제 보호 켬(`dynamodb-platform.tf`). 회원 항목 테이블은 켬, 삭제 보호와 `prevent_destroy` 켬(`identity-lambda/main.tf`). Handoff nonce 테이블은 끔(소비된 nonce가 되살아나지 않게 한다). 활성화는 Owner Gate다(V-04, O-10).
- PITR 복원은 새 테이블을 만든다. 되돌리는 절차가 아니다. 복원 뒤 Lambda 설정을 바꾸는 일은 Owner 승인이다.
- 복원 뒤 절차는 인증 계약 M-13을 따른다. (1) 복원 완료 시각 T 기록. (2) 복원된 `account_status` 기존 행에만 `attribute_exists` 조건으로 두 마커를 `max(기존, T + O-2)`로 올린다. (3) 복원 뒤 차단·회수·탈퇴·삭제를 테이블 밖 기록에서 다시 적용한다. (4) (2)·(3)이 끝나기 전에는 로그인, 연결, refresh, MCP, Snapshot 트래픽을 열지 않는다. (5) 재조정을 1회 돌린다.
- 테이블 밖 기록이 없으면 복원 뒤 바뀐 계정을 가릴 수 없다. 전체 `devAiAccess`를 검토하기 전까지 MCP를 열지 않는다(M-13 마지막 문장).
- 대장을 읽을 수 없으면 서비스를 열지 않는다(인증 계약 N.5).
- RTO와 RPO는 `target_not_verified`다(ADR-0016 21행, 111행). full-migration 356~358행의 후보(RPO 5분 PITR, RTO 60분)는 근거가 없는 추정이다. 복원 훈련 전에 확정하지 않는다.

### 6.2 보관 기간과 잔존(파생 값)

- 탈퇴 계정의 최소 기록은 `withdrawnAt` + 100일 안에 지운다. 근거: 인증 계약 부록 N.2 표 "상한" 행(에픽 계약 4029행), DEC-194.
- 백업에는 삭제 뒤에도 PITR 최대 35일이 남는다. 근거: 같은 부록 N.2 4032행. "상한은 운영 저장소의 기간이며 백업에서 사라지는 날이 아니다".
- 따라서 최악의 잔존은 약 135일(100 + 35)이다. 이 값은 두 근거를 더한 산술 값이며, 문서에 직접 적힌 값이 아니다. O-10에서 받아들이는지 결정한다.

### 6.3 되돌리기 시 유실되는 값

full-migration §8.5의 목록을 그대로 쓴다. 로그인 세션, 이메일 원문 표기, 두 마커(Aurora에 대응 열이 없다), `verifiedAt`과 `legacyUnverified` 표식, Finance 자격의 `revokedAt`·`source`, 옮기지 않는 휘발 항목(O-17)이 여기에 든다. 회수된 Finance 자격은 회수 목록으로 지킨다(계약 R.2).

## 7. 도구와 설계의 차이

### 7.1 에픽 설계 기준으로 풀린 것

- 버전: 전환 설계 §7.2는 `version`을 원본 값 그대로 옮긴다(0 포함). 매핑 §1.1과 도구(`IdentityItemConverter` 196행)도 같다. 일치한다.
- refresh 세션: 옮기지 않는다(O-7, O-16). 도구도 읽지 않는다.
- 제품 클라이언트: 저장하지 않고 코드 목록으로 확인한다(매핑 §1.5a). 도구는 읽지 않는다. 실제 행과 코드 목록 비교는 남는다(T-08a, Owner 승인 후).
- 이메일 잠금 표식: 도구가 `legacyUnverified`를 쓴다(`IdentityItemConverter` 183~186행). O-12와 일치한다. 재인증 흐름만 남는다.
- 로그인 ID 키: 설계와 런타임이 같은 형식이다. 차이가 아니다. 개인정보 문제는 §4 번호 없음 항목에 남긴다.

### 7.2 남은 차이

| 항목 | 설계·매핑 | 도구(`09368b12`) | 조치 |
|---|---|---|---|
| 이메일 잠금 키 | 설계 §4.2 `EMAIL#<normalized>` / 매핑 §1.3 HMAC | HMAC 키(`IdentityItemConverter` 122~123행) | 설계 §4.2 정정(§5-7) |
| 중복 이메일 | O-18 추천: 중단 | 항목 수준 검사 후 계정 격리(`DUPLICATE_KEY` 71행 등) | O-18 결정 후 도구를 맞춘다 |
| 자격 증명 없는 계정 | O-20 열림 | `MISSING_VALUE`로 계정 전체 거절(145~146행) | O-20 결정 |
| 외부 연결 provider | 매핑 §1.2a: `google`(코드), `kakao`·`finance-reference`(설계) | `google`만 변환, 나머지는 `UNKNOWN_ENUM` 격리(44~45행, 164~166행) | 거부 목록이 0건이 아니면 전환하지 않는다. Finance 행 변환은 도구 확장이 필요하다(O-19 확정) |
| 운영자 직접 쓰기 | 설계 §4.4: 없음 | 직접 쓴다 | §4 번호 없음, §5-5 |
| 진행 중 가입 | 매핑 §1.5c 후보 | 읽지 않는다 | §4 번호 없음 |
| Carelog 등록 | O-22 열림 | 읽지 않는다 | O-22 결정 |
| 적재 판정과 대상 잔여 | 설계 없음 | 잔여를 보지 않는다 | §5-1 |
| 재개와 전환 판정 | 설계 M3·M6에 명시 없음 | 재개는 커서부터, 판정은 처음부터만 | §5-3 |
| 시각 열 | O-21 열림 | 옮기지 않는 열은 입력에 없다 | O-21 결정 |

## 8. 검사와 근거

### 8.1 검사 결과

- 문서 검사 `knowledge check`: 1회 실행한다. 결과는 커밋 뒤 보고에 적는다.
- 상대 링크: 이 문서의 상대 링크가 실제 파일을 가리키는지 확인한다.
- 개인정보와 비밀: 계정 ID, 이메일, ARN, 키 값을 쓰지 않는다.

### 8.2 근거 목록

- 전체 이관 설계 `identity-dynamodb-full-migration.md`: §5.1(O 번호), §5.2(UNK), §8.5(M0~M7, 쓰기 정지, 검증, Rollback), §8.6(V-03·V-04, DoD), §8.7.
- 매핑 명세 `identity-dynamodb-mapping-spec.md`: §0, §1.1~1.6, §4.1~4.4, §6.1(O 번호), §6.1a(닫힌 항목).
- 전환 설계 `identity-dynamodb-transition-design.md`: §4.2, §4.4, §7.2, §7.3, §13, §14.
- 인증 계약 `platform-v2-auth-contract.md`: M-13(본문 383·391행), 부록 N.2(4029·4032행), N.5, N.9, 부록 R.1~R.3(4797행 이후).
- 전환 설계 §4.4 API 표 169행(운영자 도구), §7.2 Schema Mapping(248행 이후).
- 결정 기록: DEC-167, DEC-170, DEC-185, DEC-189, DEC-192, DEC-193, DEC-194.
- 도구와 계약: platform-services `09368b12`의 `DynamoIdentityTransferTarget.java`, `IdentityTransferRunner.java`, `IdentityItemConverter.java`, `JdbcIdentitySource.java`, 계약 §3.5~3.9와 §4.
- 인프라: platform-infra `origin/dev`의 `dynamodb-platform.tf`, `identity-lambda/main.tf`, `operator-audit/main.tf`, `github-terraform-apply/main.tf`, `release-boundaries/README.md`.

### 8.3 확인하지 못한 것(NOT_RUN)

- 실제 DB 건수와 원본 백업 존재, 실제 DynamoDB 상태, AWS 권한 시뮬레이션.
- 도구의 빌드와 시험, DynamoDB Local 시험, PostgreSQL 포함 왕복 시험(T12). 계약의 기록만 인용했다.
- PITR 복원 훈련과 RTO·RPO 측정.
- 법률 검토(보관 기간, 삭제 범위). 인증 계약 N.9에 열려 있다.
- 재인증 흐름의 세부(O-12의 열린 부분).
