---
id: spec.configuration-and-secret-management-contract
type: spec
status: draft
owner: architecture
supersedes: []
---

# 설정과 비밀 관리 계약 (제안, RPL-636)

- Status: Proposed. 발효 아님. AWS 리소스와 서비스 코드는 이 계약으로 바꾸지 않는다.
- Scope: ECS·Lambda·EC2 서비스 전부의 일반 설정, 비밀, 자동 교체 비밀, 빌드 고정 공개 값, 배포 메타데이터, 배포 권한 값
- Canonical owner: `harness-foundation-docs`
- Jira: RPL-636 (에픽 RPL-174 아래)
- Owner 전략 지시: 2026-12-24 (KST) 직접 지시. 결정 기록 DEC-201 (상태: 전략 방향, 계약 발효 아님)
- 근거 조회: 2026-12-23 origin/dev 기준 구현 사실, 내부 단가·조사 메모(읽기만, 이 문서에 옮기지 않음). AWS 공식 문서 URL은 각 항목에 적는다. 메모의 실제 이름 목록과 계정 정보는 이 문서에 옮기지 않는다.
- 기록하지 못한 것: 2026-12-15·12-21 논의 기록은 저장소·Jira·Confluence에서 찾지 못했다. 그 논의 결과는 근거로 쓰지 않는다.

## 1. 결론과 상태표

이 계약의 목적은 한 가지다. 모든 서비스가 설정과 비밀을 같은 이름 규칙, 같은 읽기 방식, 같은 검증 규칙으로 다루게 하는 것이다. 값을 어디에 두는지보다 "누가 바꾸고, 누가 읽고, 어떻게 틀린 값을 막는지"를 정한다.

| 구분 | 항목 | 상태 |
|---|---|---|
| 확정 (기존 결정 유지) | DEC-118: OAuth 기동 키는 SSM SecureString에 고정 보관, 값 없으면 기동 실패 | 확정 |
| 확정 (구현·실사용 확인) | RPL-387: Carelog 적용 SHA를 SSM String에 둔다(배포 역할 읽기·쓰기 1개 ARN) | 확정 |
| 전략 방향 (Owner 지시, 계약 발효 전) | 일반 설정은 SSM Standard String, 일반 비밀은 SSM Standard SecureString, 자동 교체 비밀은 Secrets Manager | DEC-201, 발효 전 |
| 제안 | 경로 규칙, 읽기 계약, 교체 절차, IAM·KMS 규칙, Drift 검증, 서비스별 순서 | 제안 |
| 발효 뒤 검증 대기 (7절, 전환 금지) | VPC Lambda의 SSM 접근 경로(IPv6 경로 검증 결과 대기) | 발효 조건 아님 |
| 미정 (13절 결정 4) | VAPID 키 저장소 충돌 | 결정 4 답에 따른다 |
| 승인됨, 발효 전 (13절 결정 3, DEC-211) | Lambda 캐시 TTL 300초와 콜드 스타트 재시도 2회 | 발효 전. 계약 상태는 Proposed 유지 |

충돌: 공통 알림 설계는 VAPID 개인키를 Secrets Manager에 두기로 한다 [docs/architecture/backend-service-foundation/shared-notification-detailed-design.md:664]. Owner 전략(SSM 기본)과 다르다. 이 계약은 Notification을 처음부터 새 계약으로 적용하되, VAPID 저장소의 추천은 SSM SecureString이다(13절 결정 4, Owner 확인 전).

## 2. 분류와 단일 정본

### 2.1 분류

| 분류 | 예 | 저장소 | 쓰는 주체 | 읽는 주체 | 반영 방식 |
|---|---|---|---|---|---|
| 일반 설정 | 공개 주소, 기능 스위치, 한도 값 | SSM String | 운영자(또는 배포 역할, 값 목록 기준) | 해당 서비스 실행 역할 | ECS: 시작 때 1회 주입. Lambda: 콜드 스타트 1회 읽기 |
| 비밀 | DB 계정, 서버 간 인증 키, 외부 API 키 | SSM SecureString | 운영자 | 해당 서비스 실행 역할(값 단위 권한) | 위와 같음 |
| 자동 교체 비밀 | RDS 관리 비밀번호, 자동 교체 대상 값 | Secrets Manager 유지 | 서비스 수명주기 도구 | 해당 서비스 실행 역할 | 교체 후 캐시 TTL로 반영 |
| 빌드 고정 공개 값 | 웹 빌드 변수(`VITE_*`) | 저장소 빌드 설정(GitHub Variables) | 저장소 관리자 | 빌드 파이프라인 | 값 변경은 재빌드와 승격 필요. SSM에 두지 않는다 |
| 배포 메타데이터 | 적용 SHA, 이미지 digest, 버전 | SSM String | 배포 역할(단조 증가 규칙) | 배포 워크플로 | 배포 단계에서 검사 |
| 배포 권한 값 | 배포 역할 ARN, 리전, 환경 이름 | GitHub Variables(최소 집합) | 저장소 관리자 | 배포 워크플로 | SSM을 읽기 전에 필요하므로 GitHub에 남는다 |

### 2.2 저장 위치 기본 규칙과 예외

기본 규칙: 일반 설정은 SSM String, 비밀은 SSM SecureString, 자동 교체가 필요한 비밀은 Secrets Manager에 둔다. Terraform 환경 변수는 아래 네 조건을 모두 만족하는 비밀 아닌 값에만 쓴다(2026-12-26 승인, S1).

이전 제안(세 질문: 배포 없이 운영자가 바꾸는가, 둘 이상의 서비스가 공유하는가, 비밀인가)은 S1로 대체됐다. 저장 위치 판단 기준으로 쓰지 않는다.

예외(2026-12-26 Owner 승인, S1): 다음 네 조건을 모두 만족하는 비밀 아닌 값만 Terraform 환경 변수로 직접 넣을 수 있다. (1) 비밀이 아니다. (2) 한 서비스만 쓴다. (3) 배포할 때만 바뀐다. (4) 설정 목록에 예외로 적혀 있다. 하나라도 어긋나면 2.2절 기본 규칙(일반 설정은 SSM String, 비밀은 SecureString, 자동 교체 비밀은 Secrets Manager)을 따른다. Owner 기본값(일반 설정은 SSM String)과 다른 점이며 13.1절 표가 기준이다.

## 3. 경로 규칙

- 서비스 값: `/ranikun/<env>/<service>/<key>`
- 공용 값: `/ranikun/<env>/shared/<key>` (여러 서비스가 읽는 값. 읽는 서비스 이름을 값 목록에 적는다)
- `<env>`: `dev`, `prod`. `<key>`: 소문자와 `-`, 값 하나당 파라미터 하나.
- 기존 예외: 공개된 Dev AI 설정 경로 중 `/dev/platform/*` 형식은 지금 옮기지 않는다. 별칭을 만들지 않고 "기존 예외"로 목록에 등록한다. 옮길 때는 다음 절차를 따른다.
  1. 새 경로에 같은 값을 복사하고 해시로만 같음을 확인한다. 값은 화면·로그·명령 인자에 나오지 않는다.
  2. 실행 역할에 새 경로 읽기를 더한다(옛 권한은 남긴다).
  3. 새 경로를 읽는 설정으로 배포하고 정상 시작을 확인한다.
  4. 옛 읽기 권한을 뺀다.
  5. 옛 값은 마지막에 지운다. SSM Standard는 삭제 복구 기간이 없다(9절).
- 승인(2026-12-26, S5): 새 값은 `/ranikun/<env>/<service>/<key>`만 쓴다. 옛 `/dev/platform/*` 아래에 새 값을 추가하지 않는다. 옮길 때는 서비스별로 따로 승인받는다(13.1절).
- 값 목록(설정 목록 파일, 8절)에 이름, 분류, 서비스, 필수 여부를 적는다. 실제 이름의 전체 목록은 비공개 목록에 둔다.

## 4. 읽기 계약

### 4.0 값이 새는 경로 (금지)

- Lambda 환경 변수: 파라미터 이름(참조)만 둘 수 있다. 값을 환경 변수에 넣지 않는다. 단, 2.2절 S1 예외(비밀 아님, 한 서비스만 사용, 배포할 때만 변경, 설정 목록 예외 등록)를 모두 만족하는 값은 Terraform이 환경 변수로 넣을 수 있다. 비밀 값은 예외가 없다.
- 실패 로그와 예외 메시지: 속성 이름과 사유 문구만. 참조, ARN, 파라미터 경로, 값, 길이, 앞뒤 문자 금지.
- Terraform plan·apply 출력: SecureString은 Terraform이 읽지 않으므로 값이 나올 경로가 없어야 한다. 비밀이 아닌 String의 값은 plan 출력에 나올 수 있으므로 `sensitive`로 표시한다.
- 운영자가 값을 넣을 때: 셸 기록(history), 명령 인자, 화면 출력에 남기지 않는다. 입력은 표준 입력(stdin)이나 권한을 제한한 임시 파일로만 받고, 쓴 뒤 즉시 지운다.
- ECS 작업 정의: 비밀 값은 `secrets`(`valueFrom`) 주입으로만 앱에 들어간다. 작업 정의의 평문 `environment`에는 비밀을 넣지 않는다. 비밀은 로그, 응답, 설정 덤프(actuator 등)로 내보내지 않는다.

### 4.1 공통

- 필수 값이 없거나, 빈 값이거나, placeholder(`REPLACE_ME` 등)이면 기동을 실패시킨다.
- 오류 메시지에는 속성 이름과 사유 문구만 기록한다. 참조, ARN, 파라미터 경로, 값, 값의 길이, 앞뒤 문자는 기록하지 않는다.
- 값 형식 검사는 서비스가 한다. SSM은 문자열만 준다.

### 4.2 ECS

- 시작할 때 1회 주입한다. 값이 바뀌면 새 배포(새 태스크)로 반영한다.
- 공통 모듈 `modules/ecs-service`는 SSM과 Secrets Manager ARN을 모두 받고 `ssm:GetParameters`를 허용한다 [구현 사실: platform-infra `modules/ecs-service/main.tf:93-104, :173`]. 주입과 권한은 이미 SSM을 받는다.
- Secrets Manager 주소만 받도록 검사하는 위치는 SSM 주소도 받도록 바꾼다 (platform-infra origin/dev `6c386a7` 기준, Main 확인): `modules/ecs-service/variables.tf:63`(cloudflared), `environments/dev/platform/variables.tf:209`, `environments/dev/finance/variables.tf:33, :75`, `environments/dev/carelog/variables.tf:83`.
- 위 목록 밖에 Secrets Manager 전용 검사가 더 있다(platform-infra origin/dev 기준, 확인 완료): `environments/dev/finance-bootstrap/variables.tf:47`(실행 비밀 목록), `environments/dev/release/carelog/variables.tf:72`(마이그레이션 비밀 이름 패턴), `environments/dev/platform/devai-grant-operator.tf:97`(이메일 HMAC 비밀). 이 세 곳은 용도를 확인한 뒤 SSM 허용 여부를 정한다(13절 결정 9). `environments/dev/finance/variables.tf:97`(공용 DB 관리 비밀)은 Secrets Manager 전용으로 둘지 같이 확인한다(13절 결정 9).
- 이미 SSM을 허용하는 곳(변경 없음): `environments/dev/carelog/variables.tf:129`(runtime.secrets, Secrets Manager 또는 SSM ARN), `modules/product-lambda/variables.tf:189-190`(보호 참조, SSM ARN은 #key 없이 허용. #149(`37044cf`)로 해소됨). `modules/product-lambda/variables.tf:171`(`secret_arns`)은 Secrets Manager 전용으로 유지하며, 위 목록에서 product-lambda는 이 한 줄로만 다룬다.

### 4.3 Lambda — 목표 규칙(현재 차이는 아래 표)

구현 상태 (먼저 읽는다):
- 지금 코드(finance `611856206c`, carelog `059c54e`, platform-infra `37044cf`)는 보호 참조만 지원한다. 보호 참조는 Secrets Manager 비밀과 SSM SecureString 비밀이다.
- 일반 설정(SSM String) 읽기와 공용 경로(`/ranikun/<env>/shared/<key>`) 읽기는 구현 전이다. 아래 "일반 설정"과 "공용 경로" 규칙은 목표 규칙이며, 구현은 14절 6·7번 조각에서 만든다.
- TTL 캐시와 인증 실패 뒤 1회 재읽기도 구현 전이다(13절 결정 3번에 따른다). 현재 코드에는 TTL 기반 재읽기가 없다. 구현 조각은 14절 11번이다.

참조 형식:
- 환경 변수 `APP_PROTECTED_VALUE_REFS`는 JSON 객체 `{"<Spring 속성>": "<참조>"}`이다. 참조 문자열은 위치 정보이므로 환경 변수에 둘 수 있다. 값은 넣지 않는다.
- 비밀 참조(현재 지원):
  - Secrets Manager: `<secret ARN>[#<key>]`. `#key`는 선택이다. 생략하면 비밀 문자열 전체를 쓴다.
  - SSM SecureString: `arn:aws:ssm:<region>:<account>:parameter/ranikun/<env>/<service>/<key>`. `#key`는 쓸 수 없다.
- 일반 설정 참조(목표, 구현 전): SSM String의 정확한 ARN. 비밀 목록과 분리한다. 환경 변수 이름(`APP_SETTING_VALUE_REFS`)은 구현 때 확정한다.
- 공용 경로 참조(목표, 구현 전): `arn:aws:ssm:<region>:<account>:parameter/ranikun/<env>/shared/<key>`의 정확한 ARN. 해당 값의 `readers`(8.1절)에 적힌 서비스만 허용한다. 막는 장치는 IAM(정확한 ARN)과 CI(readers와 실제 참조 대조)다. 실행 중 readers 검사는 하지 않는다.

읽기 규칙 (목표 규칙, 현재 차이는 아래 표):
- SSM 참조는 `GetParameters`로 묶어 읽는다. `WithDecryption=true`를 반드시 쓴다. 요청 항목은 정확한 ARN이며 와일드카드와 경로 접두 조회는 쓰지 않는다. 묶음은 10개 이하다. 공식 문서([API_GetParameters](https://docs.aws.amazon.com/systems-manager/latest/APIReference/API_GetParameters.html))는 `Names`에 이름 또는 ARN을 받고, `WithDecryption`을 "Return decrypted secure string value"로, `InvalidParameters`를 응답 항목으로 적는다(이 Writer가 HTTP 200으로 열어 확인).
- 대조 기준은 ARN 하나다. 응답의 파라미터 ARN이 요청 ARN과 같아야 한다. 이름으로 대응시키지 않는다(계정이 다르면 같은 이름이 섞일 수 있기 때문이다).
- 중단 조건(하나라도 해당하면 시작을 멈춘다): 응답에 요청 ARN이 없거나 다름, `InvalidParameters`가 비어 있지 않음, 값이 비었거나 자리표시 값(`PLACEHOLDER` 접두, `REPLACE_ME`).
- 종류 검사(목록을 분리한 이유):
  - 비밀 목록: `Type`이 `SecureString`이어야 한다. String이 오면 중단한다.
  - 일반 설정 목록(목표): `Type`이 `String`이어야 한다. SecureString이 오면 중단한다.
- 공용 경로(목표): 막는 장치는 두 가지다. IAM은 정확한 ARN에만 읽기를 허용한다. CI는 `readers`와 실제 참조를 대조한다(8절). 실행 중 readers 검사는 하지 않는다. 공용 값도 정확한 ARN으로만 읽는다.
- 오류 메시지에는 속성 이름과 사유 문구만 쓴다. 값, 참조, ARN, 계정, 응답 본문은 쓰지 않는다.

구현 대조 (확인한 코드 기준):

| 검사 | finance `611856206c` | carelog `059c54e` | platform-infra `37044cf` |
|---|---|---|---|
| 요청 항목 | ARN (`Names`에 ARN을 넣음) | 이름(`/ranikun/...`)을 넣고, 응답 ARN으로 대조. 다르면 중단 | 해당 없음 |
| 대조 기준 | 응답 ARN을 키로 대조 | 요청 ARN과 응답 ARN을 비교 | 해당 없음(IAM 리소스 ARN만 검사) |
| 응답에 없음·ARN 다름 | `missing in response or ARN differs` | `SSM 응답에 파라미터가 없다` / `SSM 응답 ARN이 요청과 다르다` | 해당 없음 |
| InvalidParameters | `parameter invalid or not found` | `SSM 파라미터를 읽을 수 없다` | 해당 없음 |
| SecureString 아님 | `parameter is not a SecureString` | `SSM 파라미터가 SecureString이 아니다` | 해당 없음 |
| 빈 값 | `parameter value is empty` | `SSM 값이 비어 있다` | 해당 없음 |
| 자리표시 값 | `parameter holds a placeholder value` | `SSM 값이 자리표시 값이다` | 해당 없음 |
| 읽기 권한 | `WithDecryption=true` | `WithDecryption` | `ssm:GetParameters`를 정확한 ARN에만 허용, `kms:Decrypt`는 `kms:ViaService`와 `kms:EncryptionContext:PARAMETER_ARN`으로 한정 |
| 참조 형식 | 계정 포함 ARN | 4단계 경로 `ranikun/<env>/<service>/<key>` 정규식 | `parameter/ranikun/<env>/<product>/` 접두, `#key` 금지 |

- 목표는 세 구현이 같은 문구 하나를 쓰는 것이다. 현재 문구는 세 구현이 다르다. 어느 쪽을 기준으로 할지는 구현 조각 5번에서 정한다. 이 계약은 사유를 구분하는 규칙만 정하고 문구는 구현 조각 5번에서 맞춘다.
- 차이는 문구뿐이 아니다. 요청 항목(finance는 ARN, carelog는 이름)과 참조 형식 검사 위치도 다르다. 응답 ARN 대조와 SecureString 검사는 같은 방향이다. 이 차이는 14절 5번 구현 조각에서 해소한다: 요청 항목은 ARN으로 통일하고, 세 구현이 같은 오류 문구 하나를 쓴다(기준은 5번 조각에서 정한다).

- 콜드 스타트 때 1회 읽고 메모리에 캐시한다. 요청마다 읽지 않는다.
- 필수 값이 없거나 중단 조건에 걸리면 시작을 멈춘다. 콜드 스타트 중 일시 실패는 2회까지 재시도하고, 그 뒤에도 실패하면 시작을 멈춘다. 이 재시도 횟수는 13절 결정 3번에 함께 묶인다.
- TTL: 자동 교체되는 값(Secrets Manager 관리 교체)에만 둔다. 값은 300초이며 13절 결정 3번에 따른다. 2026-12-26 Owner 승인(S3). 남는 위험: 교체 직후 최대 5분은 옛 값을 쓸 수 있다. 인증 실패(DB 인증 오류 등)가 나면 캐시를 버리고 1회만 다시 읽은 뒤 재시도한다. 1회 재읽기 뒤에도 실패하면 실패로 응답한다.
  - PostgreSQL에서 이미 열린 연결은 일반적으로 비밀번호 교체의 영향을 받지 않는다. 이는 PostgreSQL의 일반 동작이며 이 프로젝트에서는 미검증이다. 연결 풀 재생성은 재읽기 성공 뒤에만 한다. 근거: Lambda 확장의 기본 TTL 300초, 범위 0~300초 [https://docs.aws.amazon.com/systems-manager/latest/userguide/ps-integration-lambda-extensions.html].
  - SSM 일반 값과 비밀은 TTL 없이 배포로만 바꾼다.
- JSON 키 선택은 Secrets Manager 문법이다. SSM은 값 하나당 파라미터 하나를 쓴다.
- SnapStart 함수의 읽기 시점은 5절의 SnapStart 규칙을 따른다.

### 4.4 EC2

- 현재 이 계약의 적용 대상 서비스는 없다. 같은 규칙(이름 규칙, 필수 검사, 값 비노출)을 따른다. 읽는 방식은 실행 역할로 `GetParameters`를 쓴다(UNKNOWN: EC2 대상 서비스 목록).

### 4.5 Cloudflare 웹 빌드 변수 (`VITE_*`)

- 대상: Cloudflare Pages 빌드에 넣는 웹 빌드 변수. 값은 번들에 들어가 누구나 볼 수 있으므로 공개 값만 쓴다. 비밀, 토큰, 계정 식별자는 넣지 않는다.
- 필수 목록의 정본은 제품 저장소다. 각 제품 저장소가 쓰는 `VITE_*` 이름 목록을 소유하고, 이 계약은 규칙만 둔다(13절 Owner 결정 7).
- 필수 값이 빈 값이거나 형식이 틀리면 빌드를 실패시킨다. 빈 값을 기본값으로 바꿔 빌드를 통과시키지 않는다.
- 값 검증 로그에는 값 자체를 찍지 않고 존재 여부와 형식 통과 여부만 남긴다.
- 값을 바꾸면 재빌드와 재배포가 필요하다. 런타임 반영은 없다.
- 배포 후 확인: 빌드 산출물에 기대한 값 경로가 들어갔는지 검사하고, 확인 결과는 PASS·FAIL·NOT_RUN으로 기록한다.

## 5. 교체(Rotation)

교체는 정지 없이 한다. 값마다 "새 값과 옛 값을 함께 받는 기간"이 필요한지 정한다.

| 값 | 함께 받는 기간 | 이유 | 절차 |
|---|---|---|---|
| 서명 키(토큰 발급) | 필요 | 발급된 토큰이 만료될 때까지 옛 키로도 검증해야 한다 | 1) 검증 쪽에 새 키 추가(옛 키 유지) 2) 발급 쪽을 새 키로 전환 3) 옛 토큰 만료 뒤 옛 키 제거 |
| 서비스 간 인증 키 | 필요 | 두 서비스가 같은 시점에 바뀌지 않는다 | 호출 측과 수신 측 모두 새 값을 먼저 받게 한 뒤 옛 값을 뺀다 |
| DB 비밀번호 | 필요(계정 두 개) | 연결 풀을 끊지 않고 바꾼다 | 대체 계정에 새 비밀번호를 설정하고 서비스를 전환한 뒤 옛 계정을 바꾼다 |
| 외부 API 키 | 보통 불필요 | 제공자 설정이 바로 반영된다 | 새 키 발급, 배포, 옛 키 폐기 |

- SnapStart 함수: 초기화 때 읽은 비밀은 스냅샷에 남고, 새 버전을 게시하기 전까지 옛 값이 유지될 수 있다. 따라서 SnapStart 함수는 복원 뒤 첫 사용 때 읽는다(초기화 단계에서 비밀을 읽지 않는다). 교체 절차는 새 버전 게시와 확인을 거친 뒤 alias를 옮긴다. 제품 Lambda는 현재 SnapStart가 꺼져 있다(제품 인프라 문서 기준). 켜기 전에 이 규칙을 시험한다.
- **규칙 (비밀):** SecureString은 Terraform이 리소스로도 data source로도 읽지 않는다. 파라미터와 값은 운영 절차(운영자 역할의 CLI, 값 입력은 표준 입력이나 비밀 저장 도구)로 만든다. Terraform은 이름으로 조립한 ARN 참조와 IAM 정책만 관리한다. 이 구성은 Core DB 점검 구성의 선례를 따른다.
- **규칙 (비밀이 아닌 String, 예: 적용 SHA): Owner 확인 전.** 비밀 값은 어떤 형태로도 state에 두지 않는다. DEC-201의 "값은 state에 넣지 않는다"를 비밀 값으로 한정해 읽는다. 비밀이 아닌 String은 state에 보여도 되며, 값을 바꾸는 주체(Terraform 또는 운영 절차)는 13절 결정 8번으로 올린다. 구현 현황: platform-infra `f81398d`는 적용 SHA를 자리표시 값과 `ignore_changes`로 만들고, plan 갱신 때 실제 값이 state에 읽힌다.
- **대안 (미확인):** write-only 인자로 값을 state에 남기지 않는 방식은 이 저장소가 쓰는 Terraform 버전과 provider 버전에서 지원되는지 확인하기 전까지 UNKNOWN이다. 확인 전에는 쓰지 않는다.
- 값 변경 기록은 운영자 절차 기록에 남긴다. 기록에는 값을 쓰지 않는다.
- 키가 노출됐다고 의심되면 즉시 교체하고 옛 값을 폐기한다. 함께 받는 기간이 있는 값은 기간을 짧게 줄인다.

## 6. IAM과 KMS

- 읽기: 파라미터 이름 단위로 준다. 경로 와일드카드(`/ranikun/dev/*`)는 쓰지 않는다. 실행 역할은 자기 서비스 값과 자기가 읽는 공용 값만 받는다.
- 쓰기: 운영자 역할과 배포 역할의 특정 이름만 준다. 삭제 권한은 운영자 역할에만 준다.
- KMS: 기본 키는 `alias/aws/ssm`(관리형 키)이다. 고객 관리형 키의 월 요금은 https://aws.amazon.com/kms/pricing/ 에서 서울 리전 단가를 재확인해야 한다(이 문서의 1.00달러는 내부 단가 메모 기준이며 재확인 전까지 참고값). 추천은 관리형 키다. 고객 관리형 키는 키 정책을 따로 관리해야 할 때만 쓴다.
- 권한 조건: `kms:ViaService`를 SSM 서비스 주소로 한정하고, 암호화 컨텍스트를 요구한다. 두 조건은 관리형 키와 고객 관리형 키 모두에 적용한다.
- 제약: plan 역할은 SSM 읽기 이름 목록이 고정돼 있다 [구현 사실: platform-infra `github-terraform-apply/main.tf:270-273`, 고정 6개 이름]. 새 파라미터를 `platform` 또는 `shared` 루트에 만들면 plan 역할 이름 목록을 먼저 고쳐야 plan이 돈다. 이 순서를 어기면 plan이 실패한다.

## 7. 네트워크: VPC 안 Lambda가 SSM에 닿는 길

- 문제: Finance와 Carelog Lambda는 Aurora 접속을 위해 VPC 안에 있다. VPC 안에서 SSM API에 닿으려면 경로가 필요하다.
- 비용 사실(서울, 2026-11-01 단가 파일, 개수와 시간 기준):
  - 인터페이스 엔드포인트: 시간당 0.013달러, 730시간 기준 월 9.49달러(AZ 1개). AZ 2개면 18.98달러.
  - NAT 게이트웨이: 월 43.07달러 + 데이터 처리 요금.
  - SSM Standard 저장과 표준 처리량 API: 0. Secrets Manager 비밀 1개: 월 0.40달러.
- 비교: Secrets Manager 19개를 SSM으로 옮기면 절감은 약 7.20달러(7.60에서 0.40 차감)다. 엔드포인트 하나(9.49달러)가 이 절감보다 크다. 그래서 엔드포인트를 기본으로 두면 전환 이익이 사라진다.
- 후보: SSM 서비스 주소에 IPv6 주소가 있다는 DNS 확인이 있다. VPC IPv6 + egress-only 인터넷 게이트웨이(시간 요금 없음)로 고정비 없이 닿을 수 있는지 가능성이 있다. 실제 AWS에서 검증하지 않았으므로 미검증이다. Secrets Manager 주소에는 같은 IPv6 경로가 확인되지 않았다(UNKNOWN).
- 추천 1개: 실제 개발 계정에서 IPv6 egress-only 경로로 SSM 읽기를 먼저 검증한다. 성공하면 그 경로를 쓴다. 실패하면 비용을 보고하고 Owner가 엔드포인트(월 9.49달러 이상) 또는 Lambda 밖 읽기 방식을 고른다. 검증 전에는 VPC Lambda의 SSM 전환을 하지 않는다.
- 숨은 비용: IPv6 경로는 서비스 주소 이름을 DNS로 해석해야 하고, 실패 시 원인 파악이 어렵다. 시험 항목에 DNS 해석과 연결 확인을 포함한다.
- 승인(2026-12-26, S2): 방향은 위 추천(검증 먼저)이다. 시험은 가짜 값과 임시 자원으로 한다. 실패하면 엔드포인트 비용을 다시 보고한다. 평문 비밀을 환경 변수에 넣는 우회는 하지 않는다. AWS 적용은 따로 승인받는다.

## 8. Drift와 필수 값 검증

- 정본: 설정 목록 파일 1개(8.1절의 여덟 필드). 저장 위치는 각 저장소의 설정 디렉터리다.

### 8.1 설정 목록 파일 최소 형식 (제안)

필드는 여덟 개로 고정한다.

| 필드 | 값 | 예 |
|---|---|---|
| `name` | 파라미터 이름의 `<key>` 부분 또는 속성 이름 | `example-issuer-url` |
| `class` | `general-setting`, `secret`, `auto-rotated-secret`, `build-public`, `deploy-metadata`, `deploy-permission` | `general-setting` |
| `service` | 서비스 이름 | `example-service` |
| `env` | `dev` 또는 `prod` | `dev` |
| `source_kind` | `ssm-string`, `ssm-securestring`, `secrets-manager`, `github-variable`, `terraform-env` | `ssm-string` |
| `required` | `true` 또는 `false` (빈 값 금지 여부는 required와 같다) | `true` |
| `copies` | 이 이름을 복제해 둔 파일 경로 목록(저장소 상대 경로) | `["infra/env/dev/example/variables.tf"]` |
| `readers` | 이 값을 읽는 서비스 이름 목록. 공용 경로 값은 readers가 비면 검사 실패 | `["example-service"]` |

금지: 값, 계정 번호, 실제 ARN의 계정 부분, 호스트 주소의 실제 값. 예시 파일에도 실제 값을 쓰지 않는다.

발효 전 확인할 것(2026-12-26, 미정): S1 예외 표시를 `source_kind`의 `terraform-env` 값으로 쓰는 안. 필드를 늘리지 않고 기존 필드로 예외를 적는 방식이다. 여덟 필드 고정 규칙과 맞는지 확인한 뒤 정한다. 확정 전에는 이 방식을 적용된 규칙으로 읽지 않는다(16절).

```yaml
- name: example-issuer-url
  class: general-setting
  service: example-service
  env: dev
  source_kind: ssm-string
  required: true
  copies: ["infra/env/dev/example/variables.tf"]
  readers: ["example-service"]
- name: example-db-password
  class: secret
  service: example-service
  env: dev
  source_kind: ssm-securestring
  required: true
  copies: []
  readers: ["example-service"]
- name: example-app-version
  class: deploy-metadata
  service: example-service
  env: dev
  source_kind: ssm-string
  required: false
  copies: []
  readers: ["deploy-workflow"]
```

- CI는 다음 셋을 목록과 대조한다.
  1. 코드의 필수 이름(읽는 곳)
  2. Terraform 참조(파라미터 리소스와 참조 이름)
  3. Cloudflare 빌드 필수 값(웹 빌드 변수)
- 불일치 종류: 목록에 있는데 코드가 안 읽음, 코드가 읽는데 목록에 없음, 참조가 없음, 목록에 필수인데 참조가 빈 값, 공용 값인데 readers가 비어 있음. 불일치가 있으면 CI를 실패시킨다.
- 첫 대상: 여러 곳에 복제된 표 이름과 발급자 주소(예: 발급자 주소가 여러 함수와 웹에 복제됨). 복제 목록을 한 곳으로 모은다.
- 새 프레임워크는 만들지 않는다. 기존 CI에 검사 스크립트 한 개를 더한다.
- 존재 확인은 값 없이 이름 메타데이터로만 한다(파라미터 목록 조회처럼 값을 반환하지 않는 호출). CI와 기동 검사 모두 값을 읽지 않는다. 값이 비었는지, placeholder인지는 서비스 기동 때 값을 읽은 뒤 검사한다(4.1).
- 한계: 값 자체의 정확성은 검사하지 않는다.

## 9. Migration SHA와 복구

### 9.1 실패 동작 (구현 사실)

- 공통 배포 워크플로(platform-infra `.github/workflows/dev-ecs-release.yml`)는 SSM을 지정하면 Variable을 무시한다. SSM이 실패하거나, 값이 비거나, 0이거나, 형식이 틀리면 배포를 중단한다 [구현 사실: platform-infra `.github/workflows/dev-ecs-release.yml:33-34, :143, :181-186`].
- Variable fallback은 구현돼 있지 않다. Variable 경로는 빈 값·0·조상 아님이면 배포를 건너뛰고 성공으로 표시한다 [구현 사실: platform-infra `.github/workflows/dev-ecs-release.yml:187-205`]. 이 동작은 위험하다. 계약 발효 뒤 14절 3번에서, 호출부를 SSM으로 바꾸기 전에 정리한다. 그때까지 이 위험은 남아 있다.
- 호출부: Core와 Finance 배포는 Variable을 쓴다 [구현 사실, 호출부 저장소: platform-services `.github/workflows/dev-ecs-release.yml:179, :189`, Finance 저장소 `dev-release.yml:74, :85-87`]. 고정 커밋에는 SSM 입력이 없다.

### 9.2 Core·Finance 전환 순서

1. 파라미터와 권한을 준비한다. SecureString 값은 운영 절차로 넣고(Terraform 밖), 비밀이 아닌 String의 생성 방식은 13절 결정 8번에 따른다. 배포는 아직 옛 Variable을 쓴다.
2. 실제 DB 적용 사실을 먼저 확인한다. 확인한 뒤에만 값을 기록한다.
   - Core: V4~V6 적용은 보류 중이다. 적용하기 전에는 값을 기록하지 않는다.
   - Finance: 실제 V1~V5 적용을 확인한 뒤에만 값을 기록한다.
3. 호출부를 SSM 읽기로 바꾼다. 배포 실패 시 중단이 맞는지 시험한다.
4. Variable을 제거한다. Variable을 지우는 것은 마지막 단계다.

### 9.3 복구와 감사

- SSM Parameter Store는 값의 버전 이력을 남긴다. 옛 버전으로 되돌릴 수 있다.
- 삭제에는 복구 기간이 없다(Standard). Secrets Manager는 복구 기간이 있다. 삭제 권한은 운영자 역할에만 준다.
- CloudTrail 기록의 세부(보존 기간, 값 노출 여부)는 https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-concepts.html 를 HTTP 200으로 열었지만 보존 기간 문구를 확인하지 못했다. UNKNOWN 유지.

## 10. 서비스별 적용 계획

| 서비스 | 지금 상태 | 전환 순서 | 검증 | 롤백 | Owner Gate |
|---|---|---|---|---|---|
| Identity | 비밀은 Secrets Manager 조회, TTL 없음(프로세스당 1회 캐시) [구현 사실: SecretsManagerSecretFetcher.java:24-66] | 신규 비밀부터 SSM. 기존 비밀은 교체 절차(5절)와 함께 옮긴다 | 기동 실패 시험, 교체 반영 시험 | 옛 읽기 권한 되살림 | 비밀 이동 승인 |
| Gateway | Cloudflare 연결 토큰은 Secrets Manager. 나머지 설정 혼재 | 공용 값과 함께 이동 | 기동 시험, 연결 확인 | 이전 배포 설정 | 비밀 이동 승인 |
| Dev AI | 설정 값 다수(환경 변수 중심), 일부 비밀은 Secrets Manager, 일부는 SSM 경로 사용. 세부는 내부 조사 기록에 있으며 이 문서에 옮기지 않는다 | 마지막. 값·위치·권한을 바꾸지 않는다. Dev AI 담당과 합의 뒤 시작 | 합의된 시점에 로그인 확인 | 합의된 롤백 절차 | Dev AI 담당 합의와 Owner 승인 |
| Finance | 비밀이 Secrets Manager 주소 기준. DB 계정, Gateway 연동, DART 키 | 첫 시험 대상(서버가 꺼져 있어 안전). 전용 DB 계정부터 | 기동 시험, 값 누락 시험 | 옛 읽기 권한 되살림 | 비밀 이동 승인 |
| Carelog | 적용 SHA는 SSM String으로 이미 사용 중(RPL-387). 나머지는 Secrets Manager | 인증서·DB 구조 변경 계정. Dev AI 출시 직후 확인 뒤 | 인증서 크기 확인(4KB 한도), 기동 시험 | 옛 읽기 권한 되살림 | 비밀 이동 승인 |
| Notification | 아직 구현 전. 설계는 Secrets Manager 전제 [docs/architecture/backend-service-foundation/shared-notification-detailed-design.md:664] | 처음부터 이 계약으로 구현. VAPID 저장소는 결정 4 | 기동 실패 시험 | 구현 전이므로 해당 없음 | VAPID 저장소 결정 |
| Document Hub | Dev AI Main 담당 | 이 계약만 제공. 구현은 담당 쪽 | 해당 없음(계약 제공) | 해당 없음 | 담당 합의 |

공통 원칙: 여러 서비스가 읽는 값은 마지막 서비스까지 옮긴 뒤에 옛 값을 지운다. 옮기는 동안 두 곳에 같은 값이 있으므로 값을 바꾸지 않는다.

## 11. 비용 비교 (서울, 개수 기준)

| 항목 | 단가 | 개수 | 월 비용 |
|---|---|---|---|
| Secrets Manager 비밀 | 0.40달러/개 | 19 | 7.60달러 |
| Secrets Manager 비밀 (남는 관리 비밀) | 0.40달러/개 | 1 | 0.40달러 |
| SSM Standard 저장 | 0 | 제한 없음(한도 4KB/값) | 0 |
| KMS 관리형 키(`aws/ssm`) | 0 | 1 | 0 |
| KMS 고객 관리형 키 | 1.00달러/개 | 0(추천) | 0 |
| 인터페이스 엔드포인트(AZ 1) | 0.013달러/시간 | 1 | 9.49달러 |
| NAT 게이트웨이 | 0.059달러/시간 | 1 | 43.07달러(+데이터) |

- 절감 판단: 19개를 SSM으로 옮기면 절감 약 7.20달러. 엔드포인트 한 개(9.49달러)가 이 절감보다 크다(7절).
- 금액은 개수와 공개 단가 기준이다. 실제 청구는 세금과 요청 요금이 더해진다.

## 12. 시험 계획

- 콜드 스타트 시험: 3회 이상. 각 회차의 읽기 시간과 기동 성공 여부를 기록한다.
- warm 캐시 시험: 두 번째 요청부터 파라미터 읽기가 없음을 확인한다.
- 권한 거부 시험: 허용되지 않은 이름을 읽으면 실패하고, 실패 메시지에 값이 없음을 확인한다.
- 값 누락 시험: 필수 값 없음, 빈 값, placeholder 각각 기동 실패.
- 교체 반영 시험: ECS는 새 배포 뒤 새 값, Lambda는 TTL 뒤 또는 새 배포 뒤 새 값.
- VPC 경로 시험: IPv6 egress-only 경로로 DNS 해석과 SSM 읽기 성공 여부(7절). 결과는 실제 AWS에서만 확인한다.
- Drift 시험: 목록과 코드 불일치 각 종류가 CI를 실패시키는지.
- 상태: 모든 시험은 NOT_RUN(이 문서 작성 단계, 구현 전).

## 13. Owner 결정 목록 (추천 1개씩)

1. 예외 규칙: 배포 없이 안 바뀌고 한 서비스만 쓰는 비밀 아닌 값을 Terraform 환경 변수로 둘지. 승인(2026-12-26, DEC-211): 예외로 허용하고, 2.2절의 네 조건을 모두 만족하는 값에만 적용한다. 이전 세 질문 기준은 대체됐다. 버리는 것: 모든 값의 저장 위치가 한 곳으로 통일되는 단순함.
2. VPC Lambda 경로: IPv6 egress-only를 먼저 실제 검증할지. 추천: 검증한다. 실패 시 엔드포인트 비용(월 9.49달러 이상)을 보고하고 다시 결정한다.
3. Lambda TTL: 자동 교체 비밀에만 TTL을 두고 값 300초로 할지, 콜드 스타트 일시 실패 재시도를 2회까지로 할지. 추천: 둘 다 그렇게 한다. 버리는 것: 교체 즉시 반영.
4. VAPID 개인키 저장소 (추천: SSM SecureString, Owner 확인 전): 자동 교체가 필요 없다고 보고 SSM SecureString을 쓴다. 공통 알림 설계(`shared-notification-detailed-design.md:664`)의 Secrets Manager 전제를 고친다. 교체가 필요해지면 그때 예외로 다시 정한다. 버리는 것: 공통 알림 설계의 자동 교체 전제.
5. 기존 예외 경로: `/dev/platform/*` 형식을 지금 옮길지. 추천: 옮기지 않고 기존 예외로 등록한다. 옮길 때는 3절 절차를 따른다.
6. Dev AI 전환 시점: 합의 뒤 어느 시점에 할지. 추천: 마지막 서비스로 둔다. Dev AI 담당과 날짜를 합의한 뒤에만 한다.
7. 값 목록 정본 위치: 각 저장소의 설정 디렉터리 또는 이 계약 저장소. 추천: 각 제품 저장소에 두고 이 계약 저장소는 규칙만 둔다.
8. 비밀이 아닌 String의 값 관리 주체 (Owner 확인). 근거: DEC-201 원문 "값은 state에 넣지 않는다"는 비밀 값으로 한정해 읽는다. platform-infra `f81398d`는 적용 SHA를 자리표시와 `ignore_changes`로 만들고, plan 갱신 때 실제 값이 state에 읽힌다. 추천: 비밀(SecureString)은 어떤 형태로도 state에 두지 않고, 비밀이 아닌 String은 운영 절차가 값을 관리하고 Terraform은 자리표시와 `ignore_changes`로 이름만 관리한다(`f81398d` 방식 유지). 버리는 것: Terraform으로 값까지 일관되게 관리하는 방식.
9. Secrets Manager 전용 검사 위치 4곳(`finance-bootstrap/variables.tf:47`, `release/carelog/variables.tf:72`, `platform/devai-grant-operator.tf:97`, `finance/variables.tf:97`)의 SSM 허용 여부. 추천: 용도별로 확인해 SSM이 맞는 곳만 연다. 공용 DB 관리 비밀은 Secrets Manager 전용으로 둔다. 버리는 것: 한 번에 모든 위치를 바꾸는 단순함.

## 13.1 Owner 결정 기록 (2026-12-26, 결정 5건, 예외는 S1·S5)

- 원문(2026-12-26 Owner): "SSM S1~S5와 Notification N1~N3의 기존 결정 자료를 재사용한다. 특히 S1·S5·N1의 기존 계약 대비 예외와 변경 사항을 명확히 표시한다. 이미 승인한 결정 4건은 다시 묻지 않는다. Owner 결정 이후 계약 발효 및 기존 승인 범위의 구현을 이어간다." 이어서: "전부 허가하니까 나한테 뭍지마 오너결정임".
- "이미 승인한 결정 4건"은 Owner가 4건을 승인했다고 말한 근거다. 4건은 13절의 결정 4·6·8·9다. 개별 승인 기록 위치는 이 저장소에서 찾지 못했다(UNKNOWN).
- 해석: Main이 추천안 A 8건의 승인으로 해석했다(추천안 A로 해석). 아래 표는 SSM 5건이다. Notification 3건은 ADR-0027·ADR-0030·상세 설계에 기록했다(DEC-212).
- 상태: 이 승인은 계약 발효가 아니다. 계약 상태 줄은 Proposed 그대로다. 구현, AWS 리소스 변경, 배포는 포함하지 않는다.
- 기록 위치: `docs/decisions/decision-log.md`의 DEC-211.

| 결정 | 승인 내용 | 기존 계약과의 관계 | 바뀌는 점 |
|---|---|---|---|
| 1 · S1 | 비밀 아닌 값을 Terraform 환경 변수로 넣는 예외 (네 조건, 2.2절) | 예외. 기존 기본값은 DEC-201 "일반 설정은 SSM String" | 예외 신설. 설정 목록 예외 등록 조건 추가. 4.0절 문구 좁힘 |
| 2 · S2 | VPC Lambda의 SSM 경로는 IPv6 경로를 먼저 검증한다 | 충돌 없음 | 시험은 가짜 값·임시 자원. 평문 비밀 환경 변수 우회 금지. AWS 적용은 별도 승인 |
| 3 · S3 | 자동 교체 비밀만 300초 재읽기. 시작 재시도 2회, 인증 실패 시 1회 재읽기. 일반 비밀은 배포로 반영 | 충돌 없음 | 남는 위험: 교체 직후 최대 5분 옛 값 |
| 5 · S5 | 기존 `/dev/platform/*` 이름은 정확히 등록해 유지. 새 값은 `/ranikun/<env>/<service>/<key>`만 | 예외. DEC-201 새 경로 규칙의 예외 | 옛 경로 아래 새 값 추가 금지. 옮기기는 서비스별 별도 승인 |
| 7 · S7 | 설정 목록은 각 제품 저장소가 소유한다. 값은 적지 않는다. 공통 저장소는 규칙과 형식만 둔다. CI가 목록과 실제 참조를 대조한다 | 충돌 없음 | 13절 결정 7의 추천을 승인으로 확정 |

### S1 예외 표 (기존 규칙 대비)

| 항목 | 내용 |
|---|---|
| 기존 규칙 | 일반 설정은 SSM String을 기본으로 한다(DEC-201). 이 계약 초안의 세 질문 기준은 S1로 대체됐다(2.2절 표시) |
| 바뀌는 점 | 네 조건을 모두 만족하는 비밀 아닌 값은 Terraform이 Lambda·ECS 환경 변수로 직접 넣을 수 있다. 4.0절의 "환경 변수에 값을 넣지 않는다"는 이 예외 값에만 좁혀 적용한다 |
| 적용 조건 | (1) 비밀이 아니다 (2) 한 서비스만 쓴다 (3) 배포할 때만 바뀐다 (4) 설정 목록에 예외로 적혀 있다. 하나라도 어긋나면 2.2절 기본 규칙(일반 설정은 SSM String, 비밀은 SecureString, 자동 교체 비밀은 Secrets Manager)을 따른다 |
| 미정 | 8.1절 설정 목록은 필드 여덟 개로 고정돼 있어 "예외 등록"을 적을 필드가 없다. 발효 전에 표현 방식을 정한다 |

### S5 예외 표 (기존 규칙 대비)

| 항목 | 내용 |
|---|---|
| 기존 규칙 | 새 경로 규칙 `/ranikun/<env>/<service>/<key>`(DEC-201) |
| 바뀌는 점 | 이미 쓰는 `/dev/platform/*` 이름은 예외 목록에 정확한 이름으로 등록하고 유지한다. 옛 경로 아래 새 값을 추가하지 않는다(새 규칙) |
| 적용 조건 | 이미 쓰는 이름만 예외다. 옮기기는 서비스별로 따로 승인받는다. Dev AI 설정은 마지막에 조율한다(결정 6) |

- 이번 승인에 없는 것: 결정 4(VAPID 키 저장소), 6(Dev AI 전환 시점), 8, 9(Secrets Manager 전용 검사 위치)는 이 절이 바꾸지 않는다.
- 결정 8은 둘로 나눠 적는다.
  - 8a. 비밀 값을 Terraform 상태에 두지 않는다. 근거: DEC-201 "값은 state에 넣지 않는다"(비밀 값으로 한정해 읽음). 위 "4건 승인"에 든다고 본다.
  - 8b. 비밀이 아닌 String의 값 관리 주체(운영 절차 또는 Terraform). 근거 기록 없음(UNKNOWN). 위 "4건 승인"에 든다고 확인되지 않았다. Owner 확인이 필요하다.
- 발효 전 남은 조건(16절): 결정 8의 보완 DEC 작성, 8b 확인, S1 예외 표시 방식(8.1절 terraform-env 안), 독립 검수, 상태 줄 변경 때 "추천·미정·승인 뒤" 표시 정리. 이 절은 상태를 바꾸지 않는다.

## 14. 구현 조각 (순서)

구현 근거 PR(Finance #92 `611856206c`, Carelog #118 `059c54e`, infra #149 `37044cf`)은 Lambda 보호 참조에 Secrets Manager ARN과 SSM 참조를 받게 하는 변경이다. 이 PR들이 병합된 뒤 아래 조각을 진행한다.

1. 계약 발효 결정(Owner, 13절 결정 1~9)과 발효 DEC 기록 한 줄. DEC-201은 전략 방향 상태로 이미 기록돼 있다.
2. 설정 목록 파일 형식과 CI 검사 스크립트(8절). 첫 대상은 복제된 표 이름과 발급자 주소.
3. platform-infra: Secrets Manager 전용 검사 위치(4.2절 목록과 추가 확인 4곳, 13절 결정 9)를 용도별로 SSM 주소도 받게 바꾼다. 실패 동작 정리(9.1).
4. plan 역할 이름 목록 갱신 절차를 먼저 적용한 뒤 파라미터 리소스 추가(6절 제약).
5. Lambda 보호 참조 읽기 정리(현재 지원 범위): 세 구현의 실패 문구와 요청 항목(finance는 ARN, carelog는 이름)을 하나로 맞춰 4.3 표의 차이를 해소한다. 요청 항목은 ARN으로 통일한다. 시험: 빈 값, 자리표시, 응답 ARN 불일치, InvalidParameters, SecureString 자리에 String이 온 경우.
6. Lambda 일반 설정 읽기(구현 전, 목표 규칙): 새 환경 변수 `APP_SETTING_VALUE_REFS`(이름은 구현 때 확정)에 정확한 SSM String ARN만 받는다. 비밀 목록과 분리하고, 비밀 자리에 String이 오면 시작을 멈춘다. IAM은 정확한 ARN에만 `ssm:GetParameters`를 주고 경로 와일드카드는 쓰지 않는다. 콜드 스타트 1회 읽기, 필수 값이 없으면 시작 중단. 시험: 정확하지 않은 ARN 거절, 와일드카드 거절, SecureString 거절.
7. 공용 경로 읽기(구현 전, 목표 규칙): `/ranikun/<env>/shared/<key>`의 정확한 ARN만 받고, 8.1절의 `readers`에 적힌 서비스만 허용한다. 막는 장치는 IAM(정확한 ARN)과 CI(readers와 실제 참조 대조)다. 실행 중 readers 검사는 하지 않는다. 시험: CI가 readers 밖의 참조를 실패시키는지.
8. VPC 경로 검증(7절). 결과에 따라 엔드포인트 결정.
9. 서비스별 전환(10절 순서). Finance 첫 대상, Carelog, Identity, Gateway, Notification, 마지막 Dev AI.
10. Variable 제거(9.2 4단계).
11. TTL 캐시와 인증 실패 뒤 1회 재읽기(13절 결정 3번에 따른다. 5절과 4.3절 기준): 자동 교체 비밀에만 TTL 300초를 둔다. 인증 실패 시 캐시를 버리고 1회 재읽기 뒤 재시도한다. 시험: 교체 뒤 새 값 반영, 재읽기 실패 시 실패 응답.

## 15. 확인하지 못한 것 (UNKNOWN)

- CloudTrail 기록 세부(보존 기간, 값 노출 여부): 공식 URL을 HTTP 200으로 열었지만 보존 기간 문구를 찾지 못함.
- IPv6 egress-only 경로의 실제 동작(미검증).
- Lambda 콜드 시작 실측(내부 조사의 0.5초는 로컬 근사, DEV 재측정 필요).
- Java 확장과 SSM 읽기의 영향(미확인).
- Carelog 인증서 묶음 크기(4KB 한도 대비, 값을 읽어야 알 수 있음).
- write-only Terraform 인자의 지원 여부(사용 중인 Terraform·provider 버전 기준, 미확인).
- kms:Decrypt 권한 필요 범위(SecureString 읽기 경로별, 미검증).
- 일반 설정과 공용 경로 읽기: 구현 전이므로 동작은 미검증(14절 6·7번).
- 구현 대조 완료: carelog `059c54e`와 infra `37044cf`는 로컬 worktree에서 확인해 4.3 표에 반영했다.

## 16. 발효 조건 (상태는 Proposed 유지, 발효 전 확인)

- Owner가 13절 결정 1~9에 답한다. 추천대로 승인되면 그 내용을 DEC로 기록한다.
- 결정 8번 확정과 DEC-201 보완 기록: DEC-201 원문은 바꾸지 않고, "값은 state에 넣지 않는다"를 비밀 값으로 한정해 읽는다는 새 DEC를 추가한다. 이 DEC 없이는 5절 문장을 발효로 쓰지 않는다.
- CI와 독립 검수가 같은 HEAD에서 통과한다(Writer 자체 검증은 검수가 아니다).
- 상태 줄을 바꾸는 커밋에는 1·2.2·4.3·5·13·14절에 "Owner 확인 전", "미정", "추천", "승인 뒤" 같은 표시가 남아 있지 않아야 한다. 같은 커밋에서 결정 결과를 그 절들에 반영한다.
- VPC Lambda 경로(7절)는 발효 조건이 아니다. 발효 뒤 검증 대기로 두고, 검증 전에는 VPC Lambda의 SSM 전환을 하지 않는다.
- 발효 Gate 뒤에만 상태 줄을 바꾼다. 변경 전 `- Status: Proposed. 발효 아님. ...`, 변경 후 `- Status: Effective (발효일, Owner 승인 근거 링크, DEC 번호). ...`.
- 발효 전에는 이 문서의 어떤 규칙도 적용된 정책으로 쓰지 않는다.
- 2026-12-26 추가(발효 전 확인할 것): (a) 8.1절 S1 예외 표시를 `source_kind`의 `terraform-env` 값으로 쓸지. (b) 13.1절 결정 8b(비밀 아닌 String의 관리 주체)의 Owner 확인. 둘 다 확인 전에는 발효 조건을 충족한 것으로 읽지 않는다.
