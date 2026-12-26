# Document Hub Contract (문서 허브 계약)

- Status: Proposed (발효 전. 구현 승인이나 공개 승인의 근거가 아니다)
- Scope: Dev AI 이용자의 개인 문서 허브에 쓰는 데이터, Web API, AI 도구, 권한, 삭제 규칙
- Canonical owner: `harness-foundation-docs`
- Jira: RPL-633
- Web API 정본: [document-hub-openapi.yaml](./document-hub-openapi.yaml)
- AI 도구 입력·출력 정본: oh-my-ai [`contracts/document-hub-tools.schema.json`](https://github.com/ranikun-labs/oh-my-ai/blob/cde9cc8e82deaf9347c1879c5c31f3cdd32206d5/contracts/document-hub-tools.schema.json)
- 대조한 코드: `ranikun-labs/platform-services@c6c3858bb7cb449dc484b582450379b6ab423f46`(`platform-core/document-hub`), DynamoDB 저장소는 `3e1aaecbad9db962e7a5d8ad70a3863c17be3de8`, 호출 제한은 `6f6931f3551e6863e60b5a1d7729259fb98fe70d`(PR 179), `ranikun-labs/oh-my-ai@cde9cc8e82deaf9347c1879c5c31f3cdd32206d5`
- Implementation completed: No (부분 구현, §1.3)
- Runtime supported: No
- Product released: No
- **발효 조건.** 이 문서가 `dev`나 `main`에 병합돼도 발효하지 않는다. Owner가 발효를 따로 승인하고, 그 승인을 이 머리의 Status에 적은 변경이 `main`에 병합된 때 효력이 생긴다(DEC-179의 `main` 발효 규칙에 별도 승인 조건을 더한 것이다). 발효는 배포나 기능 활성화의 승인이 아니다.

## 1. 목적과 범위

### 1.1 해결할 문제

이용자가 AI로 만든 Markdown 글을 자기 계정에 저장하고, 웹에서 관리하고, 다른 AI에서 다시 찾아 읽게 한다.
웹과 AI가 서로 다른 규칙으로 저장하면 용량 초과, 덮어쓰기, 중복 생성이 생긴다. 그래서 두 경로가 같은 규칙을 쓰도록 이 문서 한 곳에 고정한다.

| 경로 | 할 수 있는 일 |
|---|---|
| 웹 | 카테고리와 문서의 조회, 생성, 수정, 이동, 삭제, 원문 다운로드, 사용량 보기 |
| AI 연결(MCP) | 카테고리·문서 조회와 **새로 만들기만**. 사용량 보기 |

### 1.2 범위 밖

- 이미지와 첨부 파일, 외부 이미지 자동 표시
- 본문 검색, 의미 검색, 초성 검색, 오타 보정
- 팀 공유, 공개 링크, 여러 단계 카테고리
- 버전 이력, 휴지통, 여러 건 한꺼번에 처리하기
- 다른 제품의 데이터 저장, 공통 CRUD 서버

### 1.3 지금 있는 것과 없는 것

| 부분 | 상태 |
|---|---|
| 도메인 규칙, 서비스, 저장 포트와 포트 계약 시험 | 병합됨 |
| DynamoDB 저장소(항목 형식, 읽기, 쓰기 거래) | 병합됨. 앱에 연결하지 않았다 |
| 계정별 호출 제한 | 코드 있음, 앱에 연결 안 됨 |
| Web 요청·응답 처리 | 병합됨. 앱에 연결하지 않았고, 계정 확인의 기본값은 모두 거부다 |
| AI 도구 6개의 계약과 처리기 | 병합됨. 서버에 등록하지 않았다 |
| 실제 계정 확인 | 구현 후보(platform-services PR 181). 기본 꺼짐, 활성화 전 |
| 허브의 AI 진입점 | 구현 전 |
| 새 권한과 동의, 계정 삭제 연결, 표와 실행 역할 | 구현 전 |

"구현 전"인 부분에 적은 규칙은 앞으로의 구현이 지킬 목표다. MUST, MUST NOT은 발효한 뒤의 의무다.

## 2. 소유권과 계정 확인

1. 모든 카테고리와 문서는 계정 하나에 속한다. 앱이나 AI 연결에 속하지 않는다.
2. 계정은 서버가 확인한 인증 정보에서만 얻는다(MUST). 본문, 주소, 다른 헤더, 도구 입력에 적힌 계정 값은 쓰지 않는다(MUST NOT).
3. 다른 계정의 자원은 없는 자원과 똑같이 응답한다(MUST). 존재 여부를 알리지 않는다.
   - 하나를 지정한 요청은 404다.
   - 문서 목록을 없는 카테고리나 남의 카테고리로 거르면 빈 목록이다. 404가 아니다.
4. 계정 확인은 다른 처리보다 먼저 한다(MUST). 확인되지 않은 요청의 본문은 읽지 않는다.
5. 확인 수단이 연결되지 않았으면 모든 요청을 거부한다(MUST).
6. 문서 허브의 표는 문서 허브만 읽고 쓴다(MUST). MCP 서버와 다른 서비스는 표에 직접 접근하지 않는다. 예외는 계정 삭제 전용 도구다(§10).
7. 저장소 전체를 훑는 조회(Scan)는 쓰지 않는다(MUST NOT). 모든 조회는 계정 하나의 파티션 안에서 한다.

웹의 계정 확인은 Identity의 토큰 확인을 요청마다 부르는 방식을 제안한다(DH-3).

- 계정 상태, Dev AI 이용 권한, 폐기 여부를 매번 확인하고 결과를 저장해 두지 않는다.
- 확인하지 못했거나 시간이 초과하면 503이다. 통과시키지 않는다.

## 3. 데이터 모델

계정 1 — N 카테고리 1 — N 문서 1 — 1 본문. 계정 1 — 1 사용량.

### 3.1 카테고리

| 항목 | 규칙 |
|---|---|
| id | 서버가 만든 UUID |
| name | 앞뒤 공백을 뺀 1~50자(코드 포인트). 줄바꿈과 제어문자는 거부한다 |
| 이름 중복 | 정규화한 이름(§6)이 같으면 중복이다. 자기 이름의 대소문자만 바꾸는 것은 된다 |
| documentCount | 안에 있는 문서 수 |
| version | 1부터 시작하고 **이름을 바꿀 때만** 오른다. 문서가 늘고 줄 때는 오르지 않는다 |

카테고리는 한 단계다. 기본 카테고리를 서버가 만들지 않는다.

### 3.2 문서

| 항목 | 규칙 |
|---|---|
| id | 서버가 만든 UUID. 다시 쓰지 않는다 |
| title | 앞뒤 공백을 뺀 1~200자(코드 포인트). 줄바꿈과 제어문자는 거부한다. 같은 제목을 허용한다 |
| categoryId | 필수. 카테고리 없는 문서는 없다 |
| content | Markdown 원문. 받은 그대로 보관한다. 줄바꿈도 바꾸지 않는다. 빈 본문을 허용한다 |
| sizeBytes | 제목과 본문의 UTF-8 바이트 합 |
| version | 1부터 시작하고 수정이나 이동이 성공할 때마다 1 오른다 |
| source | 만든 경로. `web` 또는 `mcp`. 수정해도 바뀌지 않는다 |
| createdAt, updatedAt | 서버 시각, 밀리초 정밀도, UTC |

짝이 없는 대리 문자가 있는 글은 거부한다. 저장하면 다른 글자로 바뀌기 때문이다.

### 3.3 저장 항목 (DynamoDB)

전용 표 하나를 쓴다. 키 속성은 `pk`, `sk`(문자열)이고 GSI는 없다. 자동 삭제 속성은 `ttl`이다. 아래 항목의 `pk`는 모두 `ACCT#<accountId>`다.

| 항목 | `sk` | `type` | 속성 |
|---|---|---|---|
| 사용량 | `USAGE` | `USAGE` | usedBytes, documentCount, categoryCount, status(`OPEN`·`CLOSED`), limitBytes(개별 한도가 있을 때만) |
| 카테고리 | `CAT#<id>` | `CAT` | name, nameHash, documentCount, version, createdAt, updatedAt |
| 이름 중복 방지 | `CATNAME#<이름 해시>` | `CATNAME` | categoryId |
| 문서 정보 | `DOC#<id>` | `DOC` | title, titleNorm, categoryId, sizeBytes, version, contentVersion, source(`WEB`·`MCP`), createdAt, updatedAt |
| 본문 | `BODY#<id>` | `BODY` | content, version |
| 중복 요청 | `IDEM#<동작>#<키 해시>` | `IDEM` | fingerprint, resultId, expiresAt, ttl |
| 최근 같은 내용(AI 생성) | `IDEM#mcp-fp#<내용 해시>` | `MCP_FP` | resultId, expiresAt, ttl |

- 모든 항목에 `type`과 `schemaVersion`(현재 1)을 둔다(MUST).
- 읽은 항목의 형식이 다르면 기본값으로 채우지 않는다(MUST NOT). 503으로 끝낸다.
- 시각은 epoch 밀리초 숫자다. `ttl`만 epoch 초이고 올림한다.
- 만료는 `expiresAt`과 서버 시각으로 판단한다(MUST). `ttl` 삭제는 늦을 수 있어 청소에만 쓴다.
- 중복 요청의 동작 이름은 `category.create`와 `document.create`다.
- 해시는 값마다 4바이트 길이를 앞에 붙여 이은 바이트의 SHA-256(소문자 16진수)이다. 키에 이용자 글을 원문으로 넣지 않는다.
- `nameHash`는 지금 잡고 있는 이름 항목의 해시다. 이름을 바꾸거나 지울 때는 이름에서 다시 계산하지 않고 이 값을 쓴다(MUST). 정규화 규칙이 바뀌어도 이전 이름이 잡힌 채 남지 않게 하기 위해서다.
- `limitBytes`가 있으면 용량 판정과 사용량 표시에 모두 그 값을 쓴다(MUST). 없으면 서버 설정값을 쓴다. 이 값을 저장하는 기능은 아직 없다.

**호출 횟수 기록**(코드 있음, 앱에 연결 안 됨). 계정 항목과 다른 파티션에 둔다.

| 속성 | 값 |
|---|---|
| `pk` | `RL#<accountId>#<종류>`. 종류는 `READ`, `WEB_WRITE`, `AI_CREATE` 세 가지다 |
| `sk` | `MINUTE#<구간 시작>` 또는 `DAY#<구간 시작>`. 구간 시작은 epoch 초다 |
| `type`, `schemaVersion` | `RL`, 1 |
| `count` | 그 구간에서 센 횟수 |
| `ttl` | 구간 끝 + 60초(epoch 초). 청소에만 쓴다 |

**본문을 나눠 저장하는 이유.** 목록과 검색이 본문을 읽지 않게 하기 위해서다. 본문을 다른 저장소에 두면 한 거래로 묶을 수 없어 쓰지 않는다.

**짝 맞추기.** `DOC.contentVersion`은 본문을 마지막으로 쓴 때의 문서 `version`이고 `BODY.version`과 같아야 한다. 제목만 고치거나 옮기면 `DOC.version`만 오른다.

| 문서를 읽은 결과 | 처리(MUST) |
|---|---|
| `DOC` 없음 | 404. `BODY`가 남아 있어도 같다 |
| 둘 다 있고 `contentVersion = BODY.version` | 돌려준다 |
| 값이 다르거나 `BODY`가 없음 | 둘 다 한 번 다시 읽는다. 그래도 어긋나면 503. 빈 본문으로 돌려주지 않는다 |

## 4. 불변식

### 4.1 원자성과 일관성

1. 쓰기 하나는 전부 반영되거나 전혀 반영되지 않는다(MUST). 문서, 본문, 카테고리 문서 수, 사용량, 중복 방지 기록은 한 거래로 묶는다.
2. 저장이 확정된 뒤에만 성공을 돌려준다(MUST). 결과를 모르면 `TEMPORARILY_UNAVAILABLE`이다.
3. 읽기는 이미 끝난 쓰기를 항상 본다(MUST). 강한 일관 읽기를 쓴다.
4. 목록은 끝까지 읽는다(MUST). 중간에 실패하면 503이며 일부만 돌려주지 않는다.
5. 같은 계정의 쓰기가 몰리면 `TEMPORARILY_UNAVAILABLE`이 나올 수 있다. 생성은 같은 키로, 수정과 삭제는 같은 버전으로 다시 보내면 두 번 반영되지 않는다.

### 4.2 용량

1. 사용량은 지금 있는 모든 문서의 `sizeBytes` 합이다(MUST). 카테고리 이름, 번호, 시각, 중복 방지 기록, 백업은 세지 않는다.
2. 용량 확인과 갱신은 같은 거래에서 한다(MUST). 동시에 저장해도 한도를 넘지 않는다.
3. 한도는 **늘어날 때만** 본다. 이미 한도를 넘은 계정도 조회, 다운로드, 삭제, 이동, 같은 크기나 더 작은 크기로 고치기를 할 수 있다.
4. 한도를 넘는 글을 잘라서 저장하지 않는다(MUST NOT).

### 4.3 버전

1. 수정, 이동, 이름 변경, 삭제는 `expectedVersion`이 필수다. 다르면 `VERSION_CONFLICT`이고 덮어쓰지 않는다(MUST NOT).
2. 문서의 제목, 본문, 카테고리는 한 요청으로 함께 바꿀 수 있고 함께 반영된다. 이동은 `categoryId`를 바꾸는 수정이다.
3. 성공한 수정을 같은 버전으로 다시 보내면 `VERSION_CONFLICT`다. 화면은 다시 읽어 확인한다.

### 4.4 중복 생성 방지 (멱등)

1. 생성은 멱등 키가 필수다. 형식은 `^[A-Za-z0-9][A-Za-z0-9._~-]{0,127}$`다. 원문은 저장하지 않고 해시만 저장한다(MUST).
2. 키는 계정과 동작(`category.create`, `document.create`) 안에서 구분한다. 웹과 AI 생성은 같은 키 공간을 쓴다.
3. 24시간 안에 같은 키가 다시 오면 다음과 같다.

   | 내용 | 결과 |
   |---|---|
   | 같음 | 새로 만들지 않고 그때 만든 자원의 **지금 상태**를 돌려준다 |
   | 같지만 만든 자원이 지워짐 | `CATEGORY_NOT_FOUND` 또는 `DOCUMENT_NOT_FOUND` |
   | 다름 | `IDEMPOTENCY_KEY_REUSED` |

4. 내용은 동작, 제목, 카테고리, 본문(카테고리 생성은 동작과 이름)으로 비교한다.
5. **AI의 문서 생성에만** 다음 규칙을 더한다. 새 키라도 10분 안에 같은 내용이 오면 앞선 문서를 돌려주고 새 키도 그 문서에 묶는다.
   - 앞선 문서가 만든 그대로(`version` 1)일 때만 중복이다(MUST). 고치거나 옮기거나 지웠으면 새로 만든다. 보낸 글이 없어졌는데 "저장됨"이라고 답하는 일을 막기 위해서다.
   - 새 키를 묶는 거래 안에서도 `version` 1인지 확인한다(MUST).
   - 묶어도 10분을 늘리지 않는다.
   - 카테고리 생성과 웹 생성에는 이 규칙이 없다.

### 4.5 카테고리 삭제

1. 비어 있는 카테고리만 지운다(MUST). 문서가 있으면 `CATEGORY_NOT_EMPTY`다. 안의 문서를 함께 지우거나 옮기지 않는다.
2. 없는 카테고리에 속한 문서는 생기지 않는다(MUST). 삭제와 생성·이동이 겹치면 하나만 성공한다.

### 4.6 닫힌 계정

사용량의 `status`가 `CLOSED`면 새로 반영되는 쓰기가 없다(MUST). 오류는 `DOCUMENT_HUB_CLOSED`다. 계정 삭제 중에 저장이 끼어드는 일을 막는다.

### 4.7 오류 순서

여러 조건이 함께 실패하면 앞선 오류를 준다(MUST).

| 동작 | 순서 |
|---|---|
| 카테고리 생성 | 같은 키의 앞선 결과 → `DOCUMENT_HUB_CLOSED` → `CATEGORY_LIMIT_REACHED` → `CATEGORY_NAME_CONFLICT` |
| 카테고리 이름 변경 | `DOCUMENT_HUB_CLOSED` → `CATEGORY_NOT_FOUND` → `VERSION_CONFLICT` → `CATEGORY_NAME_CONFLICT` |
| 카테고리 삭제 | `DOCUMENT_HUB_CLOSED` → `CATEGORY_NOT_FOUND` → `CATEGORY_NOT_EMPTY` → `VERSION_CONFLICT` |
| 문서 생성 | 같은 키의 앞선 결과 → `DOCUMENT_HUB_CLOSED` → (AI) 최근 같은 내용의 문서 → `DOCUMENT_LIMIT_REACHED` → `STORAGE_QUOTA_EXCEEDED` → `CATEGORY_NOT_FOUND` |
| 문서 수정·이동 | `DOCUMENT_HUB_CLOSED` → `DOCUMENT_NOT_FOUND` → `STORAGE_QUOTA_EXCEEDED`(늘어날 때만) → `VERSION_CONFLICT` → `CATEGORY_NOT_FOUND` |
| 문서 삭제 | `DOCUMENT_HUB_CLOSED` → `DOCUMENT_NOT_FOUND` → `VERSION_CONFLICT` |

거래가 실패한 뒤 다시 읽었을 때 원인이 사라졌으면 `TEMPORARILY_UNAVAILABLE`이다. 원인을 추측해 답하지 않는다.

## 5. 한도 (모두 제안값, DH-2)

| 한도 | 제안값 | 넘으면 | 코드 |
|---|---|---|---|
| 계정 전체 용량 | 10MiB(10,485,760바이트) | `STORAGE_QUOTA_EXCEEDED` | 기본값 있음 |
| 카테고리 | 30개 | `CATEGORY_LIMIT_REACHED` | 기본값 있음 |
| 문서 | 200개 | `DOCUMENT_LIMIT_REACHED` | 기본값 있음 |
| 문서 하나의 본문 | 102,400바이트(UTF-8) | `DOCUMENT_TOO_LARGE` | 기본값 있음 |
| Web 요청 본문 | 640KiB(655,360바이트) | 문서는 `DOCUMENT_TOO_LARGE`, 카테고리는 `INVALID_REQUEST` | 고정값 있음 |
| 멱등 기록 보관 | 24시간 | 새 요청으로 본다 | 고정값 있음 |
| AI의 같은 내용 확인 | 10분 | 새 문서로 본다 | 고정값 있음 |
| 읽기 호출(웹과 AI 합산) | 계정당 분당 60회 | `RATE_LIMITED` | 코드 있음, 앱에 연결 안 됨 |
| 웹 쓰기 | 계정당 분당 20회, 하루 500회 | `RATE_LIMITED` | 코드 있음, 앱에 연결 안 됨 |
| AI 생성 | 계정당 분당 10회, 하루 100회 | `RATE_LIMITED` | 코드 있음, 앱에 연결 안 됨 |

- 용량, 개수, 본문 크기는 설정값이다. 값을 바꿔도 데이터 형식은 바뀌지 않는다.
- 카테고리 한도를 100개보다 크게 하려면 AI 도구 계약을 먼저 바꾼다(MUST). `document_hub_category_list`의 응답은 100개까지다. 본문 한도 102,400바이트도 도구 계약에 고정돼 있어 바꿀 때 함께 바꾼다.
- 문서 한도를 크게 올릴 때는 GSI 없이 계정의 문서 정보를 모두 읽는 방식(§3.3, §6)을 다시 검토한다.
- 호출 횟수의 구간은 UTC의 분과 날짜에 맞춘다. 하루 한도는 한국 시각 오전 9시에 다시 시작한다.
- 호출 횟수는 계정을 확인한 뒤, 입력을 읽기 전에 센다(MUST). 형식이 틀린 요청도 한 번으로 센다.
- 호출 횟수를 기록하지 못하면 읽기와 쓰기 모두 503이다(MUST). 세지 못한 요청을 통과시키지 않는다.

**사용량 표시.** 퍼센트는 내림한다. 한도에 닿기 전에는 99까지만 나온다. 응답에는 바이트 값을 넣지 않는다.

| state | 조건 |
|---|---|
| `empty` | 사용량 0 |
| `normal` | 90% 미만 |
| `near_limit` | 90% 이상, 한도 미만 |
| `full` | 한도 이상 |

`empty`가 아닌데 0%면 화면은 "1% 미만"으로 보여 준다.

## 6. 목록과 제목 검색

- 정규화는 NFKC, 앞뒤 공백 제거, 연속 공백 한 칸, 소문자 순서다. 원래 글자는 바꾸지 않는다.
- 정규화한 제목에 정규화한 검색어가 그대로 들어 있으면 일치한다. 여러 단어도 한 덩어리로 본다. 본문은 검색하지 않는다.
- 검색어는 앞뒤 공백을 뺀 1~100자다.
- 문서는 `updatedAt` 내림차순이고, 같으면 `id` 문자열 내림차순이다. 카테고리는 정규화한 이름순이며 페이지가 없다.
- 페이지 크기는 웹이 기본 20, 최대 50이고 AI 도구가 기본 10, 최대 20이다.
- 커서는 뜻을 해석하지 않는 문자열이며 512자 이하다. 계정 번호를 넣지 않는다(MUST NOT). 형식이 다르거나 다른 검색 조건에서 나온 커서는 `INVALID_CURSOR`다.
- 페이지를 넘기는 사이 문서가 바뀌면 순서가 달라져 빠져 보일 수 있다. 새로 고치면 맞춰진다.

## 7. Web API

경로, 요청, 응답의 정본은 [document-hub-openapi.yaml](./document-hub-openapi.yaml)이다. 아래는 OpenAPI만으로 드러나지 않는 규칙이다.

| 메서드 | `/api/v1/document-hub` 아래 경로 | 동작 |
|---|---|---|
| GET, POST | `/categories` | 전체 목록, 생성 |
| PATCH, DELETE | `/categories/{categoryId}` | 이름 변경, 삭제 |
| GET, POST | `/documents` | 목록·필터·검색, 생성 |
| GET, PATCH, DELETE | `/documents/{documentId}` | 본문 포함 조회, 수정·이동, 삭제 |
| GET | `/documents/{documentId}/download` | 원문 파일 |
| GET | `/usage` | 사용량 |

- API Gateway에는 위 경로만 하나씩 등록한다(MUST). 모든 경로를 받는 설정은 쓰지 않는다.
- **AI 연결 토큰은 이 API에서 쓸 수 없다(MUST NOT).** 401이다.
- 모든 응답에 `Cache-Control: no-store`와 `X-Content-Type-Options: nosniff`를 붙인다.
- 모르는 항목, 두 번 보낸 항목, 다른 형식은 400으로 거부한다. 요청 본문이 없는 동작에 본문을 보내도 400이다.
- 주소의 카테고리·문서 번호가 UUID 형식이 아니면 400이 아니라 404다.
- 생성은 새로 만들었든 앞선 결과를 돌려주든 201이다. 응답만으로는 둘을 구분하지 않는다.
- 다운로드는 항상 `attachment`다. 파일 이름은 제목에서 제어문자, 방향 제어 문자, 경로 문자를 없애 만들고 RFC 5987로 적는다. 토큰을 주소에 넣지 않는다(MUST NOT).
- CORS는 정해진 Dev AI 웹 주소만 허용한다. 쿠키는 쓰지 않는다. 허용 헤더는 `Authorization`, `Content-Type`, `Idempotency-Key`다(구현 전).

### 7.1 오류

모양은 `{"error":"CODE"}`다. 어느 입력이 문제인지 알 때만 `field`에 계약에 있는 입력 이름을 더한다. 입력값과 모르는 항목의 이름은 돌려주지 않는다(MUST NOT).

| HTTP | code |
|---|---|
| 400 | `INVALID_REQUEST`, `INVALID_CURSOR` |
| 401 | `UNAUTHENTICATED` |
| 403 | `DEV_AI_NOT_GRANTED`, `DOCUMENT_HUB_CLOSED` |
| 404 | `CATEGORY_NOT_FOUND`, `DOCUMENT_NOT_FOUND` |
| 409 | `VERSION_CONFLICT`, `CATEGORY_NAME_CONFLICT`, `CATEGORY_NOT_EMPTY`, `CATEGORY_LIMIT_REACHED`, `DOCUMENT_LIMIT_REACHED`, `STORAGE_QUOTA_EXCEEDED`, `IDEMPOTENCY_KEY_REUSED` |
| 413 | `DOCUMENT_TOO_LARGE` |
| 429 | `RATE_LIMITED`와 `Retry-After`(다시 보낼 때까지 기다릴 초). 코드 있음, 앱에 연결 안 됨 |
| 503 | `TEMPORARILY_UNAVAILABLE`. 예상하지 못한 오류도 여기에 든다 |

503을 받은 쓰기는 반영됐는지 알 수 없다. 생성은 같은 키로, 수정과 삭제는 같은 버전으로 다시 보낸다.
삭제를 다시 보냈을 때 404면 이미 지워진 것이다.

### 7.2 화면 표시

- 저장한 Markdown은 믿을 수 없는 입력이다. 화면은 글 속 스크립트를 실행하지 않고, 외부 이미지를 자동으로 불러오지 않는다(MUST NOT).
- 작성 화면에 비밀번호나 주민등록번호 같은 정보를 저장하지 말라고 안내한다.
- 운영자가 데이터를 볼 수 없다고 안내하지 않는다(MUST NOT). 종단 간 암호화가 아니기 때문이다.

## 8. AI 도구

입력, 출력, 오류 문구의 정본은 머리에 적은 도구 계약 파일이다. 도구는 여섯 개뿐이다.

| 도구 | 하는 일 | 필요 권한 |
|---|---|---|
| `document_hub_category_list` | 카테고리 목록 | `documents:read` |
| `document_hub_category_create` | 새 카테고리 | `documents:create` |
| `document_hub_search` | 제목 검색과 목록. 본문은 주지 않는다 | `documents:read` |
| `document_hub_get` | 문서 하나를 나눠 읽기 | `documents:read` |
| `document_hub_create` | 새 문서 | `documents:create` |
| `document_hub_usage` | 사용량 | `documents:read` |

**금지(MUST NOT).** 수정, 삭제, 이동, 이름 변경, 덮어쓰기, 여러 건 처리는 도구로도 입력으로도 두지 않는다. 계정을 입력으로 받지 않는다. 추가하려면 이 계약을 먼저 바꾸고 Owner 승인을 받는다.

- 생성 도구는 `request_id`가 필수이며 §4.4의 멱등 키로 쓴다. 결과의 `replayed`가 true면 앞서 저장된 것이다.
- 생성에서 허브가 일시 오류를 주거나, 응답이 없거나, 응답을 해석할 수 없으면 `RESULT_UNKNOWN`이다(MUST). 저장됐다거나 안 됐다고 말하지 않는다. 같은 `request_id`로 다시 보내면 두 개가 생기지 않는다.
- 긴 문서는 코드 포인트 단위로 나눠 준다. 기본 12,000자, 최대 20,000자다.
- 이어 읽기(`offset` > 0)는 `expected_version`이 필수다. 그 사이 바뀌었으면 `VERSION_CONFLICT`다. 다른 버전의 글이 이어 붙는 일을 막는다.
- 이용자 글이 든 출력에는 `content_trust: "untrusted_user_data"`를 붙인다. 글을 도구 설명, 서버 안내문, 오류 문구에 섞지 않고 글 속 주소를 열지 않는다(MUST NOT).
- 이 표시만으로 AI가 글 속 지시를 따르는 일을 막을 수는 없다. 그래서 도구를 조회와 생성으로 제한하고 계정을 토큰으로 고정한다. AI 앱이 읽은 글을 다른 도구로 보내는 일은 이 서버가 막지 못하므로 이용 안내에 적는다.
- `document_hub_search`의 오류 목록에는 `CATEGORY_NOT_FOUND`가 있지만 허브는 빈 목록을 준다(§2의 3).

## 9. 권한, 동의, 신뢰 경계 (제안, DH-4·DH-5)

### 9.1 새 권한

| 권한 | 뜻 |
|---|---|
| `documents:read` | 내 문서와 카테고리를 찾고 읽기, 사용량 보기 |
| `documents:create` | 새 문서와 카테고리 만들기. 고치거나 지울 수 없다 |

- **기존 `mcp:read`는 넓히지 않는다(MUST NOT).** 문서 읽기를 포함하지 않는다.
- 이미 연결한 앱의 토큰, 연결, 동의 기록에 새 권한을 덧붙이지 않는다(MUST NOT). 토큰 갱신으로 권한이 늘지 않는다.
- 새 권한은 이용자가 다시 연결하면서 동의해야 생긴다(MUST). 동의 화면은 권한마다 할 수 있는 일을 보여 준다.
- 권한이 없는 연결이 문서 도구를 부르면 `RECONNECT_REQUIRED`다. 다른 도구는 그대로 쓸 수 있다.
- 이용자는 앱이 요청한 권한 전체에 동의하거나 전체를 거절한다. 일부만 골라 동의할 수 없다. 거절하면 새 권한이나 연결을 만들지 않는다(MUST).
  - 이미 연결한 이용자: 서버는 기존 `mcp:read` 연결과 동의 기록을 바꾸지 않는다. 기존 도구는 계속 쓸 수 있고 문서 도구는 쓸 수 없다. 앱이 가지고 있던 토큰을 스스로 버리는지는 확인하지 못했다.
  - 처음 연결하는 이용자: 연결이 생기지 않는다. 함께 요청한 `mcp:read`도 받지 못해 기존 도구도 쓸 수 없다. 쓰려면 다시 연결해 동의해야 한다.
- 저장에는 카테고리 번호가 필요하다. 앱이 `documents:create`만 요청하면 카테고리 목록을 읽지 못하므로 동의 화면에서 이 점을 알린다.
- 연결을 끊으면 두 권한도 끝난다. 저장한 문서는 남는다.
- 이 절은 [platform-v2-auth-contract.md](./platform-v2-auth-contract.md)를 바꾸지 않는다. 권한 목록과 동의 규칙은 그 계약의 개정안(부록 T, §17.3의 문서 허브 행)이 별도 Owner 승인으로 발효해야 효력이 생긴다. 지금은 발효 전이라 허브 호출(§9.2)도 허용하지 않는다.

### 9.2 MCP 서버 → 허브

- MCP 서버는 허브 함수를 IAM 권한으로 직접 부른다. AI 전용 진입점만 부를 수 있다(MUST). 웹용 진입점과 표에는 접근 권한을 주지 않는다.
- 이용자 토큰을 Web API로 넘기지 않는다(MUST NOT). 공유 비밀값과 공개 함수 주소도 쓰지 않는다.
- AI 전용 진입점은 아래 여섯 동작만 안다. 다른 이름은 거부한다(MUST). 어느 진입점인지는 요청 내용이 아니라 실행 환경의 정보로 판단하고, 판단할 수 없으면 거부한다.

```json
{
  "contractVersion": 1,
  "operation": "document.create",
  "caller": {"accountId": "…", "clientId": "…", "grantId": "…", "scope": "…"},
  "requestId": "…",
  "body": {"title": "…", "categoryId": "…", "content": "…"}
}
```

| operation | body | 성공 result |
|---|---|---|
| `category.list` | 빈 객체 | `items[]` |
| `category.create` | `name` | `category`, `replayed` |
| `document.search` | `q`, `categoryId`, `limit`, `cursor` | `items[]`, `nextCursor` |
| `document.get` | `documentId` | `document`, `content` |
| `document.create` | `title`, `categoryId`, `content` | `document`, `replayed` |
| `usage.get` | 빈 객체 | `usedPercent`, `state`, `documentCount`, `categoryCount` |

- 응답은 `{"ok":true,"result":…}` 또는 `{"ok":false,"error":"CODE","field":…,"retryAfterSeconds":…}`다. `field`와 `retryAfterSeconds`는 있을 때만 보낸다. 자원의 항목 이름과 모양은 Web API와 같다.
- `requestId`는 생성에만 보낸다.
- `caller`는 토큰을 확인한 MCP 서버가 채운다. 도구 입력에서 온 값을 넣지 않는다(MUST NOT).
- 권한은 도구 처리기와 허브가 각각 확인한다(MUST). 처리기의 확인은 있고 허브의 확인은 구현 전이다.
- 허브가 요청을 거부할 때의 코드는 다음과 같다(MUST). 모두 저장을 시작하기 전에 판단한다.

  | 거부 이유 | `error` |
  |---|---|
  | `caller.scope`에 동작에 필요한 권한(§8)이 없음 | `RECONNECT_REQUIRED` |
  | 모르는 `operation` | `INVALID_REQUEST`(`field` 없음) |
  | 지원하지 않는 `contractVersion` | `INVALID_REQUEST`(`field` 없음) |

  두 코드는 여섯 도구의 오류 목록에 모두 있다. 지금 처리기는 그대로 전달하고 생성에서도 `RESULT_UNKNOWN`으로 바꾸지 않으므로 처리기를 고칠 필요가 없다.
- 허브는 MCP 서버가 넘긴 계정을 믿는다. 그래서 이 경로에는 조회와 생성만 두고 계정별 호출 제한을 건다.
- 자동 재시도를 하지 않는다(MUST NOT). 호출이 성공했더라도 `ok`가 true가 아니면 실패다.

## 10. 삭제와 복원

### 10.1 이용자가 지울 때

문서 삭제는 되돌릴 수 없다. 문서 정보와 본문을 함께 지우고 사용량을 줄인다. 화면은 지우기 전에 확인을 받는다.
앱 연결을 끊거나 계정이 정지돼도 문서는 지우지 않는다. 접근만 막힌다.

### 10.2 계정 삭제

인증 계약 부록 N의 탈퇴 절차에 문서 허브를 더하는 제안이다. 어느 단계 사이에 끼우는지는 그 계약의 개정안 N.10에 있다. 개정안은 발효 전이며, 발효하기 전에는 허브를 열지 않는다(MUST NOT).

1. 사용량의 `status`를 `CLOSED`로 바꾼다. 항목이 없으면 `CLOSED`로 만든다. 진행 중이던 저장은 거래 조건에서 실패한다.
2. 계정 파티션을 끝까지 읽어 사용량 항목을 뺀 모든 항목을 지운다. 호출 횟수 기록은 다른 파티션에 있으므로 `RL#<accountId>#READ`, `RL#<accountId>#WEB_WRITE`, `RL#<accountId>#AI_CREATE` 세 파티션도 끝까지 읽어 지운다(MUST). `ttl` 삭제에 맡기지 않는다.
3. 강한 일관 읽기로 네 파티션에 남은 항목이 없는지 확인한다. 계정 파티션의 `CLOSED` 항목은 5번까지 남긴다. 읽기 실패는 0건이 아니다.
4. 결과를 삭제 대장에 남긴다. 제목이나 본문은 적지 않는다(MUST NOT).
5. 웹과 AI 연결의 Access가 모두 만료된 뒤 `RL#<accountId>#<종류>` 세 파티션을 한 번 더 지우고 남은 항목이 없는지 확인한다(MUST). 그 결과를 삭제 대장에 더한다. 늦게 도착한 요청이 횟수 기록을 다시 만들 수 있기 때문이다. `CLOSED` 항목은 그 뒤 마지막에 지운다. 항목이 없으면 새 계정처럼 열린 상태로 보기 때문이다. 시점은 이미 발급된 접근 수단이 모두 만료된 뒤를 제안한다(DH-8).

- 모르는 `type`을 만나면 지우지 않고 멈춘다(MUST).
- 계정 단위 삭제는 삭제 전용 역할만 한다. 평소 실행 역할로는 하지 않는다.

### 10.3 백업과 복원

- 지운 문서는 백업에 최대 35일 남는다. 개인정보 안내에 적는다(DH-7).
- 백업에서 복원하면 서비스를 열기 전에 삭제 대장으로 계정 삭제를 다시 적용한다(MUST).
- 복원 뒤 사용량, 문서 수, 카테고리별 문서 수를 실제 항목으로 다시 세어 맞춘 뒤 연다(MUST).
- 이용자가 하나씩 지운 문서는 계정 삭제 대장에 없다. 복원으로 되살아난 문서를 어떻게 할지는 정하지 않았다(DH-9).

## 11. 로그와 암호화

**로그에 남기지 않는 것(MUST NOT)**

- 본문, 제목, 카테고리 이름, 파일 이름, 검색어, 커서
- 토큰, 멱등 키 원문
- 요청·응답 전체, 검색어가 든 주소 전체, 저장 요청 객체
- 이용자 글이 섞일 수 있는 예외 메시지

**남겨도 되는 것:** 동작 이름, 결과 코드, 고정 로그 코드, 걸린 시간, 바이트 구간, 충돌 횟수, 요청 번호, 해시한 계정.

요청이나 응답 내용을 적는 프레임워크 DEBUG 로그와 AWS SDK 요청 로그는 켜지 않는다(MUST NOT).

**암호화.** 모든 구간은 TLS다. 저장 암호화는 AWS 소유 키를 제안한다(DH-6). 항목별 암호화는 제안하지 않는다. DynamoDB 안의 제목으로 바로 찾을 수 없고 키 관리가 늘어난다.

## 12. 기본 꺼짐과 켜는 조건

기본은 꺼짐이다(MUST). 꺼져 있으면 웹 경로, AI 도구, 새 권한, 화면 메뉴가 모두 없다. 설정이 없거나 알 수 없는 값이면 꺼짐으로 본다.

아래를 모두 갖춘 뒤 켠다(MUST). 병합이나 배포만으로 켜지지 않는다.

1. 이 계약의 발효 승인(DH-1)
2. 쓰기 거래 구현과 실제 엔진에서의 동시 저장·중복·삭제 경쟁 시험
3. 실제 계정 확인과 호출 제한
4. 계정 삭제 절차와 도구가 문서 허브 항목을 모두 다룸
5. 인증 계약 개정과 새 권한 승인(AI 도구를 켤 때). §17.3의 MCP 리소스 Lambda 권한 행 개정을 포함한다
6. 개인정보 안내와 이용 안내 개정
7. DEV에서 웹과 AI 경로의 전체 시험과 독립 검수
8. 공개에 대한 별도 Owner 승인

웹과 AI 도구는 따로 켤 수 있다. 끌 때도 표와 문서는 지우지 않는다(MUST NOT).

## 13. 아직 정하지 않은 Owner 결정

"제안"은 작성자의 추천이며 결정이 아니다.

| ID | 결정할 것 | 제안 |
|---|---|---|
| DH-1 | 이 계약의 발효 | 독립 검수 뒤 승인 |
| DH-2 | 용량, 개수, 크기, 호출 횟수 한도(§5) | 표의 값 |
| DH-3 | 웹의 계정 확인 방식(§2) | Identity의 토큰 확인을 요청마다 호출 |
| DH-4 | 새 권한 두 개와 재동의(§9.1) | 승인. 기존 연결은 자동으로 넓히지 않음 |
| DH-5 | MCP 서버가 허브를 직접 부르는 권한(§9.2) | AI 전용 진입점만 허용 |
| DH-6 | 저장 암호화 키 | AWS 소유 키 |
| DH-7 | 지운 문서가 백업에 최대 35일 남는 점 | 허용하고 안내에 명시 |
| DH-8 | 계정 삭제에서 문서를 지우는 때와 `CLOSED` 항목을 지우는 때 | 문서는 접근 차단을 확인한 뒤 가입 정보와 같은 단계. `CLOSED`는 부록 N의 하한(91일) 뒤 계정 상태 행과 한 거래로. 문서 허브 표를 만들기 전에 정해야 한다 |
| DH-9 | 복원으로 되살아난, 이용자가 하나씩 지운 문서의 처리 | 제안 없음. 복원 절차를 정하기 전에 결정 |
| DH-10 | 휴지통 | 이번 범위에서 제외. 삭제 전 확인 |
| DH-11 | 카테고리 없는 문서 | 허용하지 않음. 첫 저장 때 화면이 카테고리를 만들도록 안내 |
| DH-12 | 기능을 끈 동안 조회와 다운로드를 남길지 | 이미 저장한 이용자에게는 남김. 채택하면 §12의 "꺼짐" 정의를 고친다 |

## 14. 관련 문서

- [platform-v2-auth-contract.md](./platform-v2-auth-contract.md): 로그인, AI 연결, 동의, 계정 삭제(부록 N)
- [ADR-0025](../../adr/ADR-0025-relational-first-dynamodb-first-runtime.md): 관계형으로 먼저 설계하고 DynamoDB를 우선 쓰는 방향
- [결정 기록](../../decisions/decision-log.md): DEC-179(발효 규칙)
