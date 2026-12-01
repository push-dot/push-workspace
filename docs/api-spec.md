# Push API 명세

- 버전: 2.4
- 작성일: 2026-11-17
- 개정 메모: 2026-11-17. 2026-11-11 이후 push-be 변경(프로필 PDF, 저장한 글과 정렬, Bot별 사용량, 공고 없는 서류, 마감 일정, 동의 게이트, 승인 카드 무기한, 소셜 계정 전화 로그인)을 push-be `299677a` 기준으로 반영했다
- 개정 메모: 2026-11-23. 봇 카드 이벤트 여덟 가지를 `a2ui` 프레임으로 바꾼 변경(A2UI 서피스, `A2UI-Version` 헤더)을 push-be `feat/a2ui-surfaces` 기준으로 반영했다(3.3, 3.17)
- 개정 메모: 2026-11-30. 코드가 처리하지만 이 문서에 없던 경로(봇 예약·사이트 허용, 서류 공유, 기억, 연락처, 차단, 제안 보관·신고, 프로필 변경 되돌리기, 마이 추천 목록, `GET /skills` 등)를 push-be `develop` `e327cff` 기준으로 채웠다
- 기준: push-be `develop` `f2ce453`, push-fe `develop` `38a04e70`. 코드가 OpenAPI(`packages/contracts/openapi.json`)와 다르면 코드를 따른다.
- 이전 버전: `docs/api.md` (커밋 `72fe539`에서 삭제)
- 관련 문서: [PRD.md](PRD.md), [feature-spec.md](feature-spec.md)

## 1. 범위와 구성

- 클라이언트는 데스크톱(Tauri), 모바일(Expo), fo-web(기업·구직자 웹, 일부 화면은 앱 WebView)이고 모두 같은 API를 쓴다. 모바일 앱은 개인 에이전트를 봇(Push Bot 하나와 회사마다 봇 하나)이라 부르고 웹은 에이전트라 부른다. API 이름은 바뀌지 않는다.
- 접두사는 `/api/v1`이다. 요청은 gateway Worker가 먼저 받는다. `routes/owner.ts`의 `ownerOf`가 담당을 정한다.

| 담당 | 위치 | 처리하는 요청 |
|---|---|---|
| gateway | `services/gateway` | `/healthz`, `GET /auth/me`, 대화 목록·메시지 조회, `GET .../messages/stream/active`, 메시지 스트림의 SSE, `GET /ai/models`, `GET /integrations/job-sites`, 봇 채팅의 보내기·스트림·취소(`POST /bots/{id}/messages/stream`, `GET /bots/{id}/stream`, `POST /bots/{id}/stream/cancel`) |
| core | `services/core-api` | `isCore`에 있는 경로. auth, 대화 쓰기, 서류, 출처, 이미지, 결제, 채용, 허브, 소셜, 회사, 캘린더, Google 연동, `/api/v1/bots` 및 `/api/v1/bots/`로 시작하는 경로와 `/api/v1/materials`(위 gateway 세 경로는 제외, `services/gateway/src/routes/owner.ts`) |
| ai | `services/ai` | `isPython`에 있는 실행 경로만. 봇 기록(`GET /bots/{id}/transcript`), 생성, 이력서 실행, 공고 분석, 면접 준비, 문서 개정·내보내기, 근거 가져오기, 프로필 초안, 내 프로필 PDF(`GET /me/profile/pdf`), 블루프린트, 검증, operation, approval, 대화 공유·산출물 목록 |

- `/internal`과 `/internal/*`는 gateway가 넘기지 않는다.
- `//`, `%2F`, `%5C`가 들어 있는 경로는 넘기지 않는다.
- 위 표에 없는 경로는 넘기지 않는다. ai로 떨어지지 않는다.
- ai가 HTTP로 올리는 라우터는 `main.py`에 있는 것만이다. evidence, jobs, applications, documents, projects, interviews, conversations, approvals, operations, ai, internal. auth·billing·calendar용 HTTP 라우터는 없다. 그 경로는 core가 처리한다.

`isPython` 경로

- `POST /ai/generate`
- `POST /applications/{id}/resume-run`
- `POST /jobs/{id}/analyze`
- `POST /interviews/{id}/prepare`
- `POST /documents/{id}/revisions`
- `GET /documents/{id}/versions/{versionId}/export`
- `POST /career-evidence/import`
- `GET /sources/{id}/profile-draft`
- `GET /me/profile/pdf`
- `POST /projects/blueprints`
- `POST /projects/{id}/evidence/{evidenceId}/verify`
- `GET /operations/{id}`, `GET /operations/{id}/events`
- `POST /operations/{id}/input`, `POST /operations/{id}/cancel`
- `GET`·`POST /approvals`, `GET /approvals/{id}`, `POST /approvals/{id}/decision`
- `POST /conversations/{id}/share`
- `GET /conversations/shared/{token}`
- `GET /conversations/{id}/artifacts`
- `GET /conversations/{id}/turns`

## 2. 공통 계약

### 2.1 주소·형식

- 개발: `http://localhost:8080/api/v1` (ai uvicorn). gateway와 core는 `wrangler dev`로 띄운다.
- 운영: `https://push-be.<account>.workers.dev/api/v1`
- 요청과 응답은 UTF-8 JSON이고 필드 이름은 camelCase다. ID는 UUID, 시각은 RFC3339 UTC(마이크로초까지), 날짜는 `YYYY-MM-DD`다.
- ai 요청 스키마는 모르는 필드를 받지 않고 타입을 엄격하게 검사한다(`extra=forbid, strict`).
- 서버가 관리하는 필드(`userId`, `createdAt`, `revision` 등)를 요청 본문에 넣으면 거부한다.
- 모든 응답에 `x-request-id`가 붙는다. 클라이언트가 `^[A-Za-z0-9._:-]{1,128}$`에 맞는 값을 보내면 그대로 돌려주고, 아니면 `req_<uuid>`를 새로 만든다.

### 2.2 인증

- 형식은 `Authorization: Bearer <accessToken>`이다. access token은 900초, refresh token은 30일이다.
- OAuth state는 10분, exchange code는 60초, 기업 가입 메일 코드는 10분(다시 받기 대기 60초, 5회), 가입 토큰은 24시간, 비밀번호 재설정 링크는 1시간이다. 기업 가입은 링크 대신 6자리 코드를 쓴다. 이미 보낸 가입 링크는 24시간 동안 `POST /auth/email/verify`로 계속 쓴다.
- 휴대폰 인증번호 기본 수명은 180초, 다시 보내기 대기 168초, 틀린 입력은 5회까지다.
- `APP_ENV=development`일 때 `DEV_AUTH_TOKEN`과 같은 bearer를 개발용으로 받는다.
- 다른 사용자의 리소스는 존재 여부를 드러내지 않고 404로 응답한다.

공개 경로. 토큰 없이 호출한다.

- `GET /auth/{provider}/start`(`google|github|apple`)
- `GET /auth/{provider}/callback`(`google|github`). Apple의 GET callback은 400 `VALIDATION_ERROR` "apple callback is POST form_post"
- `POST /auth/apple/callback`, `POST /auth/apple/native`
- `POST /auth/exchange`, `POST /auth/refresh`, `POST /auth/logout`
- `POST /auth/email/signup|signup/code|signup/business|signup/phone/send|signup/phone|verify|login|password-reset|password-reset/confirm`
- `GET /auth/email/password-reset/{token}`
- `POST /auth/phone/send`, `POST /auth/phone/verify`. OpenAPI는 send를 인증 필요로 표시하지만 핸들러는 공개다. bearer가 있으면 개인 계정만 받는다. 기업 bearer는 403 "phone auth is for personal accounts"
- `POST /billing/webhook`, `POST /billing/webhook/app-store`, `POST /billing/webhook/google-play`
- `GET /companies/invites/{token}`
- `GET /uploads/images/{key}`
- `GET /integrations/google/callback`
- `GET /documents/shared/{token}`
- `/healthz`
- 게스트 조회(토큰이 없으면 게스트): `GET /postings`, `GET /postings/locations`, `GET /postings/facets`, `GET /postings/{uuid}`, `GET /postings/{uuid}/applicant-counts`, `GET /skills`, `GET /search`, `GET /search/counts`, `GET /search/trending`. `applicant-counts`는 멤버 검사를 다시 해서 게스트는 404다. 사람·게시글 검색은 게스트에게 401이다. counts와 trending은 게스트가 본다.

`GET /auth/me`는 gateway가 답한다. core로 넘기지 않는다.

### 2.3 응답

- 단건: `{"data": {...}}`
- 목록: `{"data": [...], "page": {"nextCursor": "...|null", "hasMore": bool}}`. 일부 목록은 `page.total`을 더한다.
  - `limit`은 1–100(기본 50)이고 `cursor`는 불투명한 값이다.
  - 정렬 기본은 `createdAt DESC, id DESC`다. 대화 목록만 `updatedAt DESC, id DESC`다.
- 비동기 작업은 202와 `Operation`을 돌려준다.
- 오류: `{"error": {"code", "message", "requestId", "details"}}`
  - `details`에는 복구에 필요한 값만 담는다. 예: `{field}`, `{currentRevision}`, `{accountType}`, `{retryAfterSec}`, `{requiredPlan}`, `{reason}`

| HTTP | code |
|---|---|
| 200 / 201 / 202 / 204 | 성공: 조회·수정 / 생성 / 비동기 접수 / 본문 없음 |
| 400 | `VALIDATION_ERROR`, `EMAIL_NOT_VERIFIED`(exchange), `PHONE_CODE_INVALID`, `PHONE_CODE_EXPIRED` |
| 401 | `UNAUTHENTICATED`, `TOKEN_EXPIRED`, `INVALID_CREDENTIALS` |
| 403 | `FEATURE_DISABLED`, `FORBIDDEN`, `EMAIL_NOT_VERIFIED`(로그인), `CONSENT_REQUIRED`, `BUSINESS_NOT_VERIFIED`, `PLAN_REQUIRED`, `SEAT_LIMIT`, `BOT_LIMIT`(회사 봇 생성 한도. `details`: `{limit, plan}`), `DEFAULT_BOT_PROTECTED`(Push Bot 삭제·보호), `SCHEDULE_LIMIT`(봇 예약 한도. `details`: `{limit}`), `BLOCKED`(상대가 나를 차단) |
| 404 | `NOT_FOUND` (ai는 405도 `NOT_FOUND`로 돌려준다) |
| 409 | `ATTACHMENT_GONE`(`details`: `{kind, id}`), `APPROVAL_SUPERSEDED`, `REVISION_CONFLICT`, `INVALID_TRANSITION`, `APPROVAL_REQUIRED`, `APPROVAL_STALE`, `UNSUPPORTED_CLAIM`, `INTEGRATION_REQUIRED`, `IDEMPOTENCY_CONFLICT`, `CONFLICT`, `EMAIL_TAKEN`, `PHONE_TAKEN`, `ADMIN_TRANSFER_REQUIRED`, `ALREADY_SUBSCRIBED`, `COMPANY_EXISTS` |
| 413 | `PAYLOAD_TOO_LARGE` |
| 422 | `VERIFICATION_FAILED`, `DOCUMENT_NOT_FINALIZED`, `BUSINESS_NOT_VERIFIED`, `VALIDATION_ERROR`(설정 enum) |
| 429 | `RATE_LIMITED`(`details.retryAfterSec`. 봇 생성 락 대기 종료·분당 한도 등. 휴대폰 재발송 168초·이메일 60초와 값이 다를 수 있음), `QUEUE_BUSY` |
| 500 | `INTERNAL` |
| 502 | `PROVIDER_ERROR` |
| 503 | `NOT_CONFIGURED`, `TEMPORARILY_UNAVAILABLE` |

`GET /auth/me`에서 토큰이 없으면 401 `UNAUTHENTICATED` "missing bearer token", 만료면 401 `TOKEN_EXPIRED` "access token expired"다. 캐시는 `private, no-cache`다.

### 2.4 동시성·멱등성

- **revision**: 버전이 있는 리소스의 PATCH와 상태를 바꾸는 POST·DELETE에는 `expectedRevision`이 필요하다.
  - 값이 다르면 409 `REVISION_CONFLICT`와 `{currentRevision}`을 돌려준다.
  - 성공하면 revision이 1 올라간다.
- **Idempotency-Key**: 로그인한 사용자의 POST에는 UUID가 필요하다. 경로가 `/stream`으로 끝나면 빠진다. 공개 POST, `POST /internal/notifications/*`도 빠진다. PATCH, PUT, DELETE에는 쓰지 않는다. ai도 로그인한 POST이고 경로가 `/stream`으로 끝나지 않으면 같은 규칙을 쓴다.
  - 같은 사용자, 경로, 키에 같은 본문(SHA-256)을 보내면 저장된 응답을 그대로 돌려준다.
  - 본문이 다르거나 처리 중이면 409 `IDEMPOTENCY_CONFLICT`다.
  - 2xx가 아닌 응답이 나면 예약이 풀려서 같은 키를 다시 쓸 수 있다. 5분 넘게 처리 중인 예약은 지운다.

### 2.5 한도

- **속도**
  - 인증 사용자: 분당 600회. gateway, core, ai가 Neon `rate_limits`를 함께 쓴다. gateway 읽기는 `limit - floor(limit/10)`에서 멈춘다. 600이면 540이다. `limit`이 10 미만이면 그대로다.
  - Worker는 같은 UTC 분 버킷이 이미 가득 찬 것으로 기억한 뒤의 거절에서 Neon 왕복을 생략한다(#274).
  - VPS의 AI 요청 경로는 Postgres `rate_limits`를 쓰지 않는다. Redis가 있으면 Redis이고, 없거나 Redis 오류면 그 프로세스 메모리의 슬라이딩 윈도다.
  - 공개 경로: IP당 분당 60회
- **본문**: ai는 20MiB가 넘으면 413이다. 필드별 제한은 각 엔드포인트에 적는다.
- **CORS 허용 Origin**: `tauri://localhost`, `http://tauri.localhost`, `https://tauri.localhost`, localhost와 127.0.0.1(모든 포트). fo-web 배포 Origin은 gateway가 허용한다(push-be #285).
- **허용 헤더**: `Origin`, `Content-Type`, `Accept`, `Authorization`, `Idempotency-Key`, `X-Request-Id`. preflight `Access-Control-Max-Age`는 600초다.
- **허용 메서드**: GET, POST, PATCH, PUT, DELETE, OPTIONS

### 2.6 공통 타입

- `Operation`: `{id, type, applicationId, status, progress, result:{kind, value}, error, inputRequest, createdAt, updatedAt}`
  - status: `QUEUED | RUNNING | NEEDS_INPUT | SUCCEEDED | FAILED | CANCELLED`
- `AiOptions`: `{provider*, model*, effort, ultraResume, webSearch, models}`
  - provider: `OPENAI | OPENROUTER | CLAUDE | GEMINI | GROK`. 이것은 모델 계열 이름이다. 호출은 OpenRouter로 간다(3.14).
  - effort: `LOW | MEDIUM | HIGH | MAX`. 요청에 넣어도 플랜이 다시 정한다(3.14).
- `Session`: `{accessToken, refreshToken, expiresIn: 900, user}`. user는 `{id, displayName, locale, accountType, companyId, companyRole}`이다.

### 2.7 크레딧

화면에는 크레딧 숫자를 보여주지 않는다. 모바일이 월 한도를 알아차리는 신호는 보내기와 카드 답에서 오는 402 `INSUFFICIENT_CREDITS`다(enqueue에서 막는다). 앱은 이 신호로 채팅 머리의 한도 배너를 띄운다. 다시 채워지는 날은 `GET /billing`의 `creditsRefillAt`(다음 UTC 월의 첫 순간)이고, ULTRA가 아닌 플랜은 플랜 업그레이드, ULTRA는 크레딧 구매로 이어지며 충전하면 막힘이 풀린다. 원장과 `costMicroCredits` 같은 내부 이름은 그대로 둔다. 표시 단위 1크레딧은 6000 마이크로크레딧이다.

| 대상 | 플랜 | 월 마이크로크레딧 | 표시 크레딧 |
|---|---|---|---|
| 개인 | FREE | 1,800,000 | 300 |
| 개인 | PRO | 27,000,000 | 4,500 |
| 개인 | ULTRA | 108,000,000 | 18,000 |
| 기업 | BASIC | 18,000,000 | 3,000 |
| 기업 | PRO | 90,000,000 | 15,000 |
| 기업 | ULTRA | 180,000,000 | 30,000 |

- 월 지급은 결제 조회 때 `monthly:YYYY-MM` 참조로 넣고, 원장 type은 `PURCHASE`다. 기준은 UTC 월이다.
- core가 넣는 원장 type은 `PURCHASE`뿐이다. ai의 `LEDGER_REFUND`는 정의만 있고 쓰지 않는다. 스토어 `REFUND|EXPIRED|REVOKE`는 플랜을 바꾸고 원장 type을 만들지 않는다.
- 인앱 크레딧 상품 기본량은 300크레딧(`IAP_TOPUP_CREDITS`, 비어 있으면 300)이다.

## 3. 엔드포인트

표 보는 법: `*`는 필수다. 🔑은 `Idempotency-Key`가 필요하다는 뜻이다. "page"는 목록 응답이다. 경로는 `/api/v1` 뒤를 적는다.

### 3.1 health (gateway)

| 메서드·경로 | 비고 |
|---|---|
| `GET /healthz` | 공개, 속도 제한 없음 → `{status:"ok"}` |
| `GET /api/v1/healthz` | 공개, IP당 분당 60회 |

### 3.2 auth (core, `GET /auth/me`만 gateway)

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `GET /auth/{provider}/start` | `provider`는 `google\|github\|apple`. `codeChallengeMethod*`=S256, `codeChallenge*`, `redirectUri*` (`push://auth/callback` 또는 `http://localhost:5173/auth/callback`), `accountType`(`PERSONAL\|EMPLOYER`, 기본 `PERSONAL`) | `{authorizationUrl, state, expiresAt}`. GitHub·Apple에 `EMPLOYER`면 400 `VALIDATION_ERROR` |
| `GET /auth/{provider}/callback` | `provider`는 `google\|github`. `code`, `state` | 302 → `{finalUri}?code=` |
| `POST /auth/apple/callback` | form `code*`, `state*`, `user`(JSON, 선택) | 302 또는 Session 교환용 code. Apple 웹 로그인 |
| `POST /auth/apple/native` | `identityToken*`, `nonce*`. audience는 `APPLE_BUNDLE_ID`. 계정은 `PERSONAL`로 고정 | Session. 새 개인 계정은 번호 없이 바로 만든다(`created:true`) |
| `POST /auth/exchange` | `code*`, `codeVerifier*` | Session. 제공사 이메일이 인증되지 않았으면 400 `EMAIL_NOT_VERIFIED`(GitHub은 `verified`인 기본 이메일만). 이메일이 다른 계정 종류로 이미 있으면 409 `EMAIL_TAKEN`(`details.accountType`) |
| `POST /auth/email/signup` | `email*`, `accountType*`(`EMPLOYER`만. `PERSONAL`은 400), `displayName*`(1–80), `agreeTerms*`(true). 비밀번호는 받지 않는다 | 202 `{cooldownSeconds:60, expiresAt}`. 가입 대기 행을 만들고 "[Push] 이메일 인증 코드" 메일로 6자리 코드를 보낸다(10분, 5회). 같은 본문으로 다시 보내면 재발송이고 이전 코드는 닫힌다. 60초 안이면 429 `RATE_LIMITED`(`retryAfterSec` 남은 초). 무료 메일은 422 `FREE_MAIL_DOMAIN`, 이메일이 이미 있으면 409 `EMAIL_TAKEN`(`details.accountType`) |
| `POST /auth/email/signup/code` | `email*`, `code*` 6자리 | 200 `{token}`(가입 토큰). 코드가 틀리면 400 `EMAIL_CODE_INVALID`(`attemptsLeft`), 만료 400 `EMAIL_CODE_EXPIRED`, 5회 초과 429 `RATE_LIMITED`(`reason` `TOO_MANY_ATTEMPTS`) |
| `POST /auth/email/signup/business` | `token*`, `bNo*`, `startDt*`, `pNm*`, `bNm*`, `legalName` | 200 `{bNo, name, legalName}`. `POST /companies/verify`와 같은 국세청 확인과 오류(422 `BUSINESS_NOT_VERIFIED`, 503 `NOT_CONFIGURED`, 502 `PROVIDER_ERROR`). 이미 회사가 있는 사업자번호는 409 `COMPANY_EXISTS` |
| `POST /auth/email/signup/phone/send` | `token*`, `phone*` E.164 | 202 `{cooldownSeconds, expiresAt}`. 대표자 휴대폰으로 인증번호를 보낸다. 대기·오류는 `POST /auth/phone/send`와 같다(SMS 설정이 없으면 503 `NOT_CONFIGURED`). 사업자 확인 전이면 409 `SIGNUP_STEP_REQUIRED`(`step` `BUSINESS`) |
| `POST /auth/email/signup/phone` | `token*`, `phone*`, `code*` | 200 `{phone}`. 보낸 번호만 받는다. 오류는 `POST /auth/phone/verify`의 코드 오류와 같다 |
| `POST /auth/email/verify` | `token*`, `password*`(8–128) | Session. 가입 토큰이면 앞 단계를 모두 마쳐야 하고(아니면 409 `SIGNUP_STEP_REQUIRED`, `step`), 기업 사용자(확인한 휴대폰 포함), 사업자 확인된 회사, 그 회사의 ADMIN 멤버를 한 번에 만든다. 이미 보낸 예전 링크 토큰이면 기업 계정만 만들고 사업자 인증은 로그인 뒤 `POST /companies/verify`로 한다. 만료는 410 `TOKEN_EXPIRED`(`details.email`) |
| `POST /auth/email/login` | `email*`, `password*` | Session. 인증 전이면 403 `EMAIL_NOT_VERIFIED`, 틀리면 401 `INVALID_CREDENTIALS` |
| `POST /auth/email/password-reset` | `email*` | 202. 이메일 존재 여부를 드러내지 않는다 |
| `GET /auth/email/password-reset/{token}` | – | 200 `{email}`. 재설정 화면이 링크를 먼저 확인한다. 토큰은 쓰지 않는다. 모르거나 이미 쓴 토큰은 401 `UNAUTHENTICATED`, 만료는 410 `TOKEN_EXPIRED`(`details.email`) |
| `POST /auth/email/password-reset/confirm` | `token*`, `password*` | 204. 그 사용자의 refresh token을 모두 폐기한다 |
| `POST /auth/phone/send` | `phone*` E.164 `+[1-9]\d{7,14}` | 202 `{cooldownSeconds, expiresAt}`. 대기가 남으면 429 `RATE_LIMITED` `retryAfterSec`. SMS 설정이 없으면 503 `NOT_CONFIGURED`. `PHONE_SMS_MODE=log`는 development에서만 쓴다. 발송 업체는 미결이다 |
| `POST /auth/phone/verify` | `phone*`, `code*` 6자리 | 200 Session과 `created`. 그 번호의 개인 계정으로 로그인하고(`created:false`), 없으면 번호만 있는 계정을 만든다(`created:true`). 소셜 로그인은 연결하지 않고, 예전 앱이 보내는 `pendingToken`은 무시한다. 코드가 틀리면 400 `PHONE_CODE_INVALID`. 만료는 해시보다 먼저 보고 400 `PHONE_CODE_EXPIRED`. 5회를 넘으면 429 `RATE_LIMITED`. 번호 로그인이 다른 계정에 연결돼 있으면 409 `PHONE_TAKEN` "this login is already linked to another account" |
| `POST /auth/refresh` | `refreshToken*` | Session. refresh token을 새로 바꾼다. 폐기된 토큰을 다시 쓰면 그 사용자의 토큰을 전부 폐기한다 |
| `POST /auth/logout` | `refreshToken*` | 204 |
| `DELETE /me` 🔑 | – | 204. 기업 관리자에게 다른 멤버가 있으면 409 `ADMIN_TRANSFER_REQUIRED` "transfer admin before deleting the account". 관리자뿐이면 `companies.deletion_requested_at`을 찍고, 회사 Stripe 고객이 사용자와 다르면 그 구독을 해지한다. 해지 실패는 502 `PROVIDER_ERROR` "stripe subscription cancel failed"이고 시각을 되돌린다. 성공하면 `users.deletion_requested_at`을 찍고 토큰을 폐기한다. 다시 로그인하면 그 시각을 지운다. 30일이 지나면 삭제 작업이 사용자 행을 지운다. 유예 중에는 허브 프로필과 소셜 글이 목록·상세에서 빠진다. 개인 구독은 인앱 결제라 서버가 해지하지 않는다 |
| `GET /auth/me` | – | `{id, displayName, locale, createdAt, accountType, companyId, companyRole, email, provider, plan}`. plan은 `FREE\|PRO\|ULTRA`. phone과 구독 상태는 없다 |

### 3.3 conversations

읽기·목록·진행 중 스트림은 gateway, 쓰기와 메시지 접수는 core, 공유와 산출물 목록은 ai, 산출물 한 건은 core다.

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `GET /conversations` | page, `applicationId`, `q`, `audience`(`PERSONAL\|EMPLOYER`, 기본 PERSONAL), `archived`(`true`만 보관 목록) | page. 기본 목록은 `archived=false`. 기업 audience에 회사가 없으면 403 `BUSINESS_NOT_VERIFIED`. 항목 `{id, revision, applicationId, title, pinned, createdAt, updatedAt, status, lastMessagePreview, createdBy:{displayName}, postingId}`. status는 `NEEDS_APPROVAL\|RUNNING\|DONE`. 봇 대화는 이 목록에 나오지 않고, 이 항목에 `botId`도 없다. `/conversations/{id}` 아래 모든 경로는 봇 대화 id에 404를 돌려준다 |
| `POST /conversations` 🔑 | `title*`(≤300), `applicationId`, `audience`(`PERSONAL\|EMPLOYER`), `postingId` | 201 Conversation. 개인은 참고 데이터 동의가 없거나 `allowAiReadMyFiles`가 꺼져 있으면 403 `CONSENT_REQUIRED` "reference data consent is required". 기업은 사업자 확인 전이면 403 `BUSINESS_NOT_VERIFIED` |
| `GET /conversations/{id}` | – | gateway. Conversation(목록 항목과 같은 모양). 내 개인 대화만 본다. 기업 대화와 남의 대화는 404 |
| `PATCH /conversations/{id}` | `expectedRevision*`, `title`, `pinned` | Conversation |
| `DELETE /conversations/{id}` | – | 204 |
| `POST /conversations/{id}/archive` 🔑 | `expectedRevision*` | Conversation. 이 대화에서만 쓰던 근거도 함께 보관한다. 보관을 해제해도 그 자료와 첨부는 돌아오지 않는다 |
| `POST /conversations/{id}/unarchive` 🔑 | `expectedRevision*` | Conversation. 보관만 푼다 |
| `POST /conversations/{id}/share` 🔑 | – | ai. 200 `{token, path, expiresAt}`. 링크는 30일이다. 만든 사람만 부른다(아니면 404) |
| `DELETE /conversations/{id}/share` | – | ai. 200 `{revoked:true}`. 대화를 볼 수 있는 멤버면 누구나 끈다 |
| `GET /conversations/shared/{token}` | – | 공개. ai |
| `GET /conversations/{id}/messages` | page | page `Message{id, conversationId, role, text, attachments[], operationId, createdAt}`. 첨부 제목·이름·`fileName`이 `.md`로 끝나거나 mime이 `text/markdown`이면 뺀다 |
| `POST /conversations/{id}/messages` 🔑 | 아래 | 202 `{type:"CHAT_MESSAGE", result:{kind:"CHAT_MESSAGE", value:{jobId}}}` |
| `POST /conversations/{id}/messages/stream` | 같은 본문. Idempotency-Key 없음 | 202가 아니면 그대로 반환. 202면 gateway가 SSE를 seq 0부터 연다 |
| `GET /conversations/{id}/messages/stream/active` | `after` 또는 `Last-Event-ID`. 숫자가 아니면 0. `after`가 우선 | SSE. 진행 중인 작업이 없으면 204 |
| `POST /conversations/{id}/stream/cancel` 🔑 | – | 진행 중 작업을 취소하고 `cancelled` 이벤트를 남긴다 |
| `GET /conversations/{id}/turns` | page, `A2UI-Version` 헤더 | ai. page. 작업 하나가 항목 하나이고 최신이 먼저다. 다시 연 대화가 카드를 다시 그릴 수 있게 저장한 프레임(`status`와 `done`은 빼고 `seq` 포함)을 담는다. 카드는 `a2ui` 프레임이고 답한 상태가 데이터 모델에 들어 있다. 대화를 볼 수 없으면 404 |
| `POST /conversations/{id}/approvals/{approvalId}` 🔑 | `optionId`, `optionIds[]` | 200. 승인·선택 서피스의 답. `{approvalId}`는 그 서피스의 `surfaceId`다 |
| `POST /conversations/{id}/attachments` 🔑 | multipart `file`. PDF, 10MiB | 201. 기업 대화의 PDF. 개인 채팅 첨부가 아니다 |
| `GET /conversations/{id}/artifacts` | – | ai. 메시지 첨부 중 `DOCUMENT_VERSION`이거나 `documentId`가 있는 항목. 마크다운은 뺀다 |
| `GET /conversations/{id}/artifacts/{name}` | – | core. 워크스페이스 파일 바이트. 이름이 `.`으로 시작하면 거절. 이름을 알면 `.md`도 받는다. 목록과 스트림은 이 파일을 보여주지 않는다 |

메시지 본문. 다른 키는 400이다.

- `text*` 1–20000
- `accessMode`: `ALWAYS_ASK|AUTO|BYPASS|SUGGEST|CONFIRM_ACTIONS`. `SUGGEST`는 `AUTO`, `CONFIRM_ACTIONS`는 `ALWAYS_ASK`. 생략하면 저장한 `aiAccessMode`, 없으면 `AUTO`
- `context`: `documentId`, `versionId`, `evidenceIds[]`(UUID). 생략하면 `{}`
- `ai`: 있으면 `provider`와 `model`이 필수. 계열은 2.6. `effort`는 저장했다가 플랜 값으로 덮는다. `ultraResume`은 ULTRA가 아니면 403 `FEATURE_DISABLED`
- `intent`: `posting|review|interview|general|match_posting|fit|gaps|experience|boost|find_postings|deadline_postings|applications|calendar|hub_profile|offer_reply|coffee_chat|career_post`. 개인 전용 intent를 기업 대화에 쓰면 400. `interview`는 기업 플랜 잠금(`assertPlanAllows`)
- `applicationId`

개인 대화(`company_id`가 null)의 생성과 메시지는 `requireAgentConsent`를 탄다. 동의 행이 없거나 `reference_data`가 false이거나 설정의 `allowAiReadMyFiles`가 꺼져 있으면 403 `CONSENT_REQUIRED`다(동의 게이트). 봇 만들기, 봇 보내기, 봇 카드 답도 같은 검사를 받는다. 동의나 읽기 스위치를 끈 뒤에 이미 큐에 들어간 작업은 ai가 실행 전에 같은 검사로 `CONSENT_REQUIRED`로 끝낸다. "내 자료 읽기 꺼짐" 안내 줄과 도구별 접근 검사는 없다.

채팅 첨부. 개인 앱은 `POST /conversations/{id}/attachments`를 쓰지 않는다.

1. `POST /sources` multipart. 앱은 `kind=RESUME`과 `file`을 보낸다. 서버는 `kind`가 비어 있지 않은 문자열인지만 보고, 저장하지 않는다.
2. `POST /conversations/{id}/messages`의 `context.evidenceIds`에 그 source id를 넣는다.
3. 마이 › 서류의 "AI로 고치기"는 글 `"이 서류를 고쳐 줘"`와 `evidenceIds:[서류 id]`로 대화를 만든다.

올린 이력서로 이력서 흐름에 들어가는 조건. `intent`가 없고, 글에 `고쳐|고치|맞춰|맞추|개선|tailor|improve`가 있고, `evidenceIds`의 파일이 pdf·word MIME이거나 이름이 `.pdf|.docx|.doc`으로 끝나면 `inputs.source`는 `external`이다. 결과 이벤트의 `source`도 `external`이다. `intent`가 있으면 이 갈림으로 가지 않는다.

큐. `QUEUE_BACKEND=redis`면 큐에 넣는다. 아니면 `chat_jobs`에 넣고 `AI_ORIGIN`의 `/internal/chat/schedule`을 깨운다. 가득 차면 429 `QUEUE_BUSY`와 `retryAfterSec`다.

**SSE(채팅)**

- 첫 프레임은 `retry: 400`이다. `event:` 줄은 없다. `id: <seq>`와 `data: {..., seq}`다.
- `{type:"token", text, seq}`
- `{type:"status", text, seq}`. 봇 채팅에서는 `phase`(`queued\|thinking\|working\|waiting`), `since`, `ahead`(대기), `for`와 `cardId`(기다림)가 붙는다. 마지막으로 `phase`가 있는 `status`가 작업의 현재 단계다
- `{type:"notice", text, seq}`. 한 단계가 실패했지만 작업이 이어질 때 이용자에게 보여 줄 문장. 모르는 클라이언트는 무시한다
- `{type:"error", error:{code, message, details}, seq}`
- `{type:"done", operation, awaiting?, sources?, seq}`. 봇 차례의 `operation.result.value`는 메시지 전문이 아니라 메시지 id(`{assistantMessageId, userMessageId?, approvalIds}`)다. `sources`는 답에 쓴 출처다
- `{type:"cancelled", resumable?, seq}`. `resumable`은 문서 흐름이 살아 있어 다음 메시지가 이어 가는 경우 true다
- 봇 채팅의 모든 프레임에는 `at`(ISO 시각)과 `turn`(불투명한 차례 id)이 붙는다. 모든 작업은 `done`, `error`, `cancelled` 중 하나로 끝나며, 작업 상태를 바꾸는 트리거(`0055`)가 이를 보장한다. 쓰이지 않은 채 `DEAD`나 `FAILED`로 끝나면 `error` 코드 `JOB_FAILED`다
- `token` 프레임 사이에 `status`만 있으면 같은 글 한 덩어리다. 그 밖의 프레임이 끼면 새 덩어리다. `tool`과 `think`는 웹을 위해 남고 앱은 그리지 않는다
- 봇이 그리는 카드는 모두 `{type:"a2ui", kind, surfaceId, messages, seq}` 프레임으로 온다(아래 A2UI 서피스). 그 밖은 `{type, ...payload, seq}`다.
- 빈 조회는 `: ping`을 보낸다. 주기는 250ms에서 시작해 두 배씩 늘리고 1000ms에서 멈춘다. 한 페이지가 200건이면 ping도 sleep도 없다.
- `SSE_MAX_POLLS` 기본 20이다. 횟수를 다 쓰면 오류 프레임 없이 연결을 닫는다. 앱은 `GET /conversations/{id}/messages/stream/active?after=<마지막 seq>`로 다시 붙는다. `after`가 없으면 쿼리에서 뺀다. `Last-Event-ID` 헤더는 보내지 않는다. `done|error|cancelled`까지 반복한다.
- 조회가 실패하면 `id` 없는 `{"type":"error","error":{"code":"INTERNAL","message":"internal error","details":null}}` 하나를 보낸다.
- `type:file`이고 이름이 `.md`로 끝나거나 mime이 `text/markdown`이면 프레임을 보내지 않는다. `save_artifact`도 마크다운 file 이벤트를 내지 않는다. PDF 바이트는 워크스페이스에 남는다.

**A2UI 서피스** (`type:a2ui`). 봇이 그리는 카드는 모두 이 프레임으로 온다. 서버는 저장한 카드로 서피스를 만든다(`services/ai/src/app/domain/a2ui.py`). 모델은 서피스를 쓰지 않는다. 예전 카드 이벤트 여덟 가지(`approval`, `choice`, `plan`, `paper`, `todo`, `diff`, `fit`, `result`)는 더 이상 보내지 않는다. 예전 카드 필드는 저장한 행에만 남는다.

- 프레임은 `{type:"a2ui", kind, surfaceId, messages, seq, at, turn}`이다. `kind`는 위 여덟 가지 중 하나다. 다른 카드 프레임은 없다.
- 같은 모양이 세 곳에서 온다. 스트림(`POST .../messages/stream`, `GET .../messages/stream/active`, 3.17의 봇 스트림), 봇 기록(`GET /bots/{id}/transcript`. `turn`은 없다), 대화 차례 목록(`GET /conversations/{id}/turns`)이다.
- `messages`는 서피스 전체를 담은 스냅샷이다. 순서는 `createSurface`, `updateComponents`, `updateDataModel`이다. 모든 메시지의 `version`은 요청한 A2UI 버전이다. `createSurface`에는 `surfaceId`와 `catalogId`만 있고 테마는 없다. `updateDataModel`의 `path`는 늘 `/`이다.
- 서피스 안의 글자는 일반 텍스트다. 클라이언트는 마크다운으로 읽지 않는다.
- 서버가 스스로 답한 게이트(`auto`)는 프레임을 보내지 않는다. 봇이 고른 것을 `token`으로 말한다("자동으로 골랐어요: …").
- 진행 프레임 `token`, `status`, `think`, `tool`, `notice`, `done`, `error`, `cancelled`는 바뀌지 않았다.

**`A2UI-Version` 요청 헤더**. 프레임을 돌려주는 경로에 보낸다. 대상은 `POST /conversations/{id}/messages/stream`, `GET /conversations/{id}/messages/stream/active`, `GET /conversations/{id}/turns`, `POST /bots/{id}/messages/stream`, `GET /bots/{id}/stream`, `GET /bots/{id}/transcript`다. iOS와 웹은 `1.0`, Android는 `v0.9.1`을 보낸다. 헤더가 없거나 다른 값이면 `v0.9.1`이다. gateway는 CORS에서 이 헤더를 허용한다. 두 버전은 `messages`만 다르다. 프레임, 서피스 id, 컴포넌트 id와 속성, 데이터 모델은 같다.

**서피스 id**

| kind | `surfaceId` |
|---|---|
| `approval`, `choice` | 승인 id. 답하는 경로의 `{approvalId}`와 같다 |
| `plan`, `paper`, `todo` | `{kind}:{id}:{작업 id}`(예: `plan:strategy:<uuid>`). 같은 차례의 다음 프레임이 그 서피스를 제자리에서 바꾼다. 다음 차례는 새 서피스를 받는다. id가 없는 할 일은 `todo:todo:{작업 id}`다 |
| `fit`, `diff`, `result` | 행을 저장할 때 만든 uuid. 서피스 이전에 저장한 행은 `{kind}:{seq}`로 다시 보낸다 |

작업 id는 프레임의 `turn`과 같다. 봇 기록과 대화 차례 목록은 스트림이 보낸 id를 그대로 돌려준다.

**카탈로그**. 서피스는 Push 카탈로그(`catalogId` `https://push.app/a2ui/catalogs/push/v1/catalog.json`)의 컴포넌트로만 만든다. 기본 컴포넌트에 `PushChoice`, `PushTodo`, `PushDiff`, `PushPlan`, `PushFit`, `PushDocument`, `PushJobCard`를 더한다. 아직 `PushJobCard`를 보내는 카드는 없다. 컴포넌트와 속성은 push-be의 아래 파일에서 확인한다.

- `packages/contracts/a2ui/README.md`: 버전 차이, 컴포넌트 속성, 클라이언트가 할 일
- `packages/contracts/a2ui/push-catalog.json`(v0.9.1), `push-catalog.v1.json`(1.0)
- `packages/contracts/a2ui/fixtures/*.json`(v0.9.1), `fixtures/v1.0/*.json`(1.0): 같은 이름의 예시 프레임 23개

**클라이언트가 할 일**

1. `surfaceId`로 서피스를 넣거나 바꾼다. 그 서피스가 있으면 `createSurface`를 버리고 `updateComponents`와 `updateDataModel`을 적용한다. 없으면 셋을 모두 적용한다.
2. 답을 받는 서피스는 `approval`과 `choice`뿐이다(`PushChoice`). 가장 최근에 답을 기다리는 서피스 하나만 켠다. `phase`가 `waiting`인 `status`의 `cardId`가 그 서피스이고, `done.awaiting`은 차례가 멈췄다는 뜻이다. 다른 서피스는 `/open`이 true여도 끈다.
3. `answer` 동작이 오면 `POST /bots/{id}/approvals/{surfaceId}` 또는 `POST /conversations/{id}/approvals/{surfaceId}`에 동작의 `context`를 본문으로 보낸다. 경로와 본문(`{optionId?, optionIds?}`)은 바뀌지 않았다.
4. 답한 뒤에는 그 서피스의 데이터 모델을 직접 고친다. `/open`은 false, `/picked`는 보낸 id다(`optionIds`가 있으면 그 값, 없으면 `[optionId]`). 서버는 갱신 프레임을 보내지 않는다. 다시 연 채팅은 답한 상태가 들어간 데이터 모델을 받는다. 만료된 카드와 글로 답한 카드는 `/picked`가 `[]`이다.
5. 서피스가 답을 기다리는 동안 입력한 글이 답이다. 클라이언트는 `/open`을 false, `/picked`를 `[]`로 고친다.

`answer` 동작의 본문

| 답한 방법 | 본문 |
|---|---|
| `answer:"pick"`, 하나를 고름 | `{optionId}` |
| `answer:"pick"`, 여러 개를 고름 | `{optionId: 처음 고른 id, optionIds: 고른 id 전부(선택지 순서)}` |
| `answer:"submit"`, 제출 버튼 | `{optionId:"submit", optionIds:["submit", …답할 수 있는 질문마다 고른 id(질문 순서)]}` |
| `secondary` 버튼 | `{optionId: secondary.id}` |

앱이 처리하고 서버로 보내지 않는 동작은 `open_review`(`{documentId}`), `share`(`{documentId}`), `result_action`(`{id, method?, path?}`), `open_plan`, `change`(`{optionId}`), `open_posting`(`{postingId}`)이다. `result_action`은 네 id만 실행한다. `apply`는 공고에 지원하고, `convert`는 `method`와 `path`(`POST /api/v1/documents/{id}/profile`)를 부르고, `view`는 Push 프로필을 열고, `retry_save`는 채팅에 "내 서류에 저장해 줘"를 보낸다.

**결과 서피스** (`kind:result`). 요약 한 줄, "• "로 시작하는 줄, `PushDocument` 순서다.

- 올린 파일을 고친 경우(`source:external`): 제목 "이력서를 저장했어요", 파일 이름, `A4 {n}쪽 · {size}`, 공유 버튼. 공고 회사가 있으면 `apply`("{company}에 바로 지원하기"), 저장되고 `documentId`가 있으면 `convert`("프로필로 전환")를 둔다.
- 저장에 실패한 경우: 제목 "내 서류에 저장하지 못했어요. 네트워크를 확인해 주세요."와 `retry_save`("다시 저장하기")만 둔다. 공유 버튼은 없다.
- 프로필을 고친 경우(`source:profile`): 제목 "Push 프로필에 저장했어요", 이름 `"{name} · {headline}"` 또는 "Push 프로필", 줄 "Push 프로필 · 방금 수정". 동작은 같은 `apply` 규칙과 `view`("프로필 보기")다. 공유 버튼은 없다.
- 저장한 행의 `taskLine`과 `checklist`는 결과 서피스에 그리지 않는다.

파일 이름. `edited_pdf_name`이다. 이름 조각은 프로필 표시 이름이다. 공고 회사가 있으면 `{이름}_{회사}_{직무}.pdf`다. 빈 조각은 뺀다. `/ \ : * ? " < > |`와 공백을 지우고, 80자를 넘기면 자른다. 직무는 공고의 `role`, `jobCategory`, `category`에서 고른다. `dev|data|design|plan|marketing|sales|hr|ops`는 건너뛴다. 그 칸이나 제목에 프론트엔드, 백엔드, 풀스택, 데이터, 디자인, 기획, 마케팅, 머신러닝, devops, ios, android, qa가 있으면 그 단어를 쓴다. 회사가 없으면 `{원본 줄기}_수정본.pdf`다. `_수정본`도 80자에 넣는다. 줄기가 없으면 `이력서`다.

**확인 게이트** (`kind:choice`, 저장한 카드의 `kind`는 `RESUME_GATE`). 이력서 흐름의 게이트는 선택 서피스로 온다. 질문 제목은 아래 표다. 서피스는 선택지 "그만하기"와 "취소"를 "닫기"로 보여준다.

| gate | title |
|---|---|
| `mode_select` | 어떤 방식으로 진행할까요? |
| `output_targets` | 어떤 산출물을 만들까요? |
| `tone` | 어떤 말투로 쓸까요? |
| `intake` | 입력한 자료를 확인했어요. 분석을 시작할까요? |
| `analyze` | 이 공고에 맞춰 이력서를 고칠까요? |
| `feedback` | 피드백을 반영해서 수정할까요? |
| `strategy` | 이 전략대로 초안을 쓸까요? |
| `craft` | 첫 번째 초안(v1)이에요. 이대로 검토할까요? |
| `review` | 검증을 마쳤어요. 어떤 디자인을 적용할까요? |
| `approach` | 어떤 접근 방식으로 진행할까요? |
| `level` | 병목 강도를 어느 정도로 할까요? |
| `prevention` | 어떤 문제를 예방할까요? |
| `projects` | 어떤 프로젝트를 구현할까요? |
| `validate_cap` | 검증을 통과하지 못했어요. 다른 방향으로 다시 고를까요? |
| `boost` | 점수를 한 번 더 올릴까요? |

결과 확인 게이트(`present`)는 묻지 않는다. 흐름은 저장하고 바로 이어 가며, 이 게이트는 프레임도 `token`도 보내지 않는다.

**페이지 읽기 카드** (봇 채팅의 `approval` 서피스, 도구 카드). 봇이 스스로 고른 페이지를 열기 전에 묻는다. 선택지 id는 `approve`(한 번 허용), `approve_always`(그 봇과 그 사이트 항상 허용), `reject`(거절)다. 카드는 답할 때까지 기다린다. 새 카드에는 `expiresAt`이 없고(null) 만료되지 않는다. 지금 서버가 묻는 카드는 모두 그렇고, 이 변경 전에 만든 카드만 시간을 가진다. 서피스는 만료 시각을 싣지 않는다. 그런 오래된 카드가 만료되면 `/open` false, `/picked` `[]`로 다시 온다. 다시 요청 경로(`POST /bots/{id}/approvals/{cardId}/retry`)는 남아 있다. 선택지와 꼬리말은 `harness/approval.py` 표 한 곳이 정한다. 선택 카드와 수정 카드에는 `expiresAt`이 없다. 이용자가 이 봇에게 준 주소(같은 대화의 메시지에 든 링크, 이 대화에 붙인 링크 자료, 내 자료 읽기 허용이 켜진 때의 저장한 링크)는 카드 없이 읽고, 어떤 실행 방식에서도 마찬가지다. 허용은 한 사이트(host)에만 미친다. 다른 사이트로 넘어가는 리디렉션은 멈추고, 그 사이트를 읽으려면 새로 묻는다. 항상 허용은 `bot_site_grants(bot_id, host)`에 저장되고 봇을 지우면 함께 지워진다. 이 카드는 3.4의 `approvals` 승인 종류 넷과 별개다.

`review` 선택지는 `CLASSIC|MODERN|COMPACT|ATS`다. `AUTO`는 카드에서 멈춘다. `BYPASS`는 `mode_select`, `validate_cap`, 첨부가 없는 `intake`를 빼고 자동으로 답한다.

서류 목록(웹의 에이전트). 문서 목록(기본 limit 50)과 출처 `origin IN ('UPLOAD','AI')` 최신 50건(`created_at DESC, id DESC`)을 함께 본다. 올린 파일이 들어간다. 이름 `.md` 또는 mime `text/markdown`은 뺀다.

### 3.4 approvals (ai)

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `GET /approvals` | page, `applicationId`, `status` | page Approval |
| `POST /approvals` 🔑 | `kind*`, `targetId*`, `applicationId`, `targetRevision` | 201 Approval |
| `GET /approvals/{id}` | – | `{approval, target}` |
| `POST /approvals/{id}/decision` 🔑 | `expectedRevision*`, `decision*`(`APPROVED\|DENIED`) | Approval |

- kind: `EVIDENCE_USE | DOCUMENT_FINALIZE | APPLICATION_SUBMIT | CLI_EXECUTE`
- status: `PENDING | APPROVED | DENIED | EXPIRED | CONSUMED`. 기본 유효 기간은 24시간이다. 채팅의 도구 확인 카드(3.3)에는 이 기한이 없다.
- 채팅 확인 카드의 답은 이 경로가 아니라 3.3의 conversation approval이다.

### 3.5 operations (ai)

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `GET /operations/{id}` | – | Operation |
| `POST /operations/{id}/input` 🔑 | `fields{}`(작업이 요청한 키만), `sourceId` | Operation |
| `POST /operations/{id}/cancel` 🔑 | – | Operation |
| `GET /operations/{id}/events` | – | SSE. `event: progress\|result\|error`, `data:{operationId, sequence, payload}`. 채팅 SSE와 형식이 다르다 |

type: `EVIDENCE_IMPORT, JOB_ANALYSIS, DOCUMENT_GENERATE, DOCUMENT_REVISE, PROJECT_BLUEPRINTS, PROJECT_VERIFY, INTERVIEW_PREPARE, RESUME_WORKFLOW, AI_GENERATE, CHAT_MESSAGE, GOOGLE_SYNC, APPLICATION_SUBMIT`

`GET /ai/jobs/{id}`는 core다. `{id, type, status, progress, result, error, createdAt, updatedAt}`

### 3.6 jobs: 내 공고 (core, 분석은 ai)

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `GET /jobs` | page, `archived`, `query`(회사·제목 ILIKE) | page Job |
| `POST /jobs` 🔑 | `company*`(1–200), `title*`(1–300), `sourceKind*`(`URL\|TEXT\|DOM`), `sourceText*`(1–200000), `language*`, `sourceUrl`(URL·DOM일 때 필수, 자격증명 없는 http(s)), `requirements[]`, `preferred[]`, `deadline` | 201 Job |
| `GET /jobs/{id}` | – | Job |
| `PATCH /jobs/{id}` | `expectedRevision*`, `company`, `title`, `requirements`, `preferred`, `deadline`(null이면 지움) | Job |
| `GET /jobs/{id}/analyses` | page | page `GapAnalysis{matched, missing, preferredMissing, risks, fitScore, stale, ...}` |
| `POST /jobs/{id}/analyze` 🔑 | `applicationId*`, `expectedRevision*`, `evidenceIds[]`, `ai` | 202 `JOB_ANALYSIS`. ai |

Job: `{id, revision, company, title, sourceKind, sourceUrl, sourceText, requirements, preferred, keywords, risks, deadline, language, createdAt, updatedAt}`

### 3.7 applications (core, `resume-run`만 ai)

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `GET /applications` | page, `stage`, `query` | page Application |
| `POST /applications` 🔑 | `jobId*`, `notes` | 201 |
| `POST /applications/import` 🔑 | `jobId*`, `stage*`(DISCOVERED 제외), `appliedAt*`, `confirmed`(true), `notes` | 201 |
| `GET /applications/{id}` | – | Application |
| `PATCH /applications/{id}` | `expectedRevision*`, `stage`, `notes`, `nextActionAt` | Application. APPLIED로 직접 바꾸면 `INVALID_TRANSITION`. 이 PATCH는 `APPLICATION_STAGE` 알림을 보내지 않는다 |
| `GET /applications/{id}/timeline` | page | page 이벤트 |
| `POST /applications/{id}/resume-run` 🔑 | `ai` | 202 `RESUME_WORKFLOW`. ai |
| `GET /applications/{id}/checklist` | – | 체크리스트 |
| `POST /applications/{id}/submission-drafts` 🔑 | `expectedRevision*`, `mode*`(`MANUAL_RECORD\|ADAPTER`), `adapter`, `documentVersionIds[]`(1개 이상), `confirmedSubmitted` | 201. 확정 안 된 문서가 있으면 422 `DOCUMENT_NOT_FINALIZED` |
| `POST /applications/{id}/submissions` 🔑 | `expectedRevision*`, `draftId*`, `approvalId*` | 201. 409 `APPROVAL_STALE` |
| `GET /applications/{id}/submissions` | page | page |

stage: `DISCOVERED, PREPARING, READY, APPLIED, SCREENING, INTERVIEW, OFFER, ACCEPTED, REJECTED, WITHDRAWN`

끝 단계 `ACCEPTED|REJECTED|WITHDRAWN`에서 다시 바꾸면 409 `INVALID_TRANSITION`이다.

### 3.8 documents

대부분 core다. `POST .../revisions`와 `GET .../export`만 ai다. `POST .../generate`는 core가 작업을 넣는다.

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `GET /documents` | page, `applicationId`, `kind`, `archived=1`(최근 30일 안 보관 서류. `archivedAt`, `purgeAt`=보관 시각+30일. 이 목록에만 있음) | page |
| `POST /documents` 🔑 | `applicationId`(생략하거나 null이면 공고에 속하지 않는 서류. 허브 프로필과 포트폴리오 사본이 그렇다. 값이 있으면 내 지원이어야 하고 아니면 404), `title*`(1–300), `kind*`(`RESUME\|PORTFOLIO\|COVER_LETTER\|CAREER_STATEMENT\|HUB_PROFILE`), `language*`, `template` | 201. 저장 template은 alias를 적용한 값 |
| `GET /documents/{id}` · `PATCH /documents/{id}` | PATCH: `expectedRevision*`, `title`, `template`, `language` | Document |
| `GET /documents/{id}/versions` · `GET /documents/{id}/versions/{versionId}` | 목록은 page | page Version / Version |
| `POST /documents/{id}/versions` 🔑 | `expectedRevision*`, `content*`, `blocks[{id, text, evidenceRefs[{evidenceId, start, end}]}]`, `changeNote` | 201 `{document, version}` |
| `POST /documents/{id}/edits` 🔑 | `hunks[{sign, text}]`, `revisionId`(최신 버전 id, 선택) | 200 `{document, version}`. `sign` `+`·`-`가 아닌 줄은 문맥이다. 맞는 글이 없으면 409 `REVISION_CONFLICT`. OpenAPI에는 없고 core와 gateway `isCore`에 있다 |
| `POST /documents/{id}/generate` 🔑 | `expectedRevision*`, `evidenceIds[]`, `analysisId`, `ai`, `language` | 202 `DOCUMENT_GENERATE` |
| `POST /documents/{id}/revisions` 🔑 | `expectedRevision*`, `versionId*`, `selection*{from, to, text}`, `action*`(`REWRITE\|SHORTEN\|EMPHASIZE_METRICS\|CHANGE_TONE\|TAILOR_TO_JOB`), `instruction`, `ai` | 202 `DOCUMENT_REVISE`. ai |
| `POST /documents/{id}/revisions/{revisionId}/apply` 🔑 | `expectedRevision*` | `{document, version}` |
| `POST /documents/{id}/review` 🔑 | `versionId*` | `{quality, blocks}` |
| `POST /documents/{id}/finalize` 🔑 | `expectedRevision*`, `versionId*`, `approvalId*` | Document. 409 `UNSUPPORTED_CLAIM` |
| `POST /documents/{id}/archive` 🔑 | `expectedRevision*` | Document |
| `POST /documents/{id}/restore` 🔑 | `expectedRevision*`. `finalizedVersionId`가 있으면 `FINALIZED`, 없으면 `DRAFT`. revision 1 증가, 검색 색인 재삽입. 없거나 남의 서류거나 파기됐으면 404. revision 다르면 409. 보관 중이 아니면 200으로 그대로(#268, `0048`) | Document |
| `GET /documents/{id}/versions/{versionId}/export` | `format`(`PDF\|DOCX`), `template`, `photo` | 파일. ai. 확정된 버전만 |
| `POST /documents/{id}/exports` 🔑 · `GET /documents/{id}/exports` | `versionId*`, `format*`, `rendererVersion*` | 201 Export |
| `POST /documents/{id}/exports/{exportId}/result` 🔑 | `sha256*`, `byteLength*`, `status*`(`SUCCEEDED\|FAILED`), `pageCount`, `validation{koreanText, links, atsText}`, `errorCode` | Export |
| `POST /documents/{id}/profile` 🔑 | `target`(`hub\|application`, 없으면 `application`), `applicationId`, `expectedRevision` | 200. 기본은 지원 서류용 프로필(kind `HUB_PROFILE`). `applicationId`가 없으면 허브 프로필을 고치지 않는다. `target=hub`만 `base-profile`과 같은 쓰기로 허브 프로필을 바꾼다 |
| `POST /documents/{id}/base-profile` 🔑 | `{}` | 200 `{documentId, profileUserId}`. 서류 주인만. 제목·소개·경력·기술 스택을 바꾸고, 링크 제목이 있으면 링크도 바꾼다. 한 번에 써서 실패하면 예전 프로필이 남는다 |
| `POST /documents/{id}/share` 🔑 | `versionId`(선택. 없으면 최신 버전). 빈 본문도 받는다 | 200 `{token, path, versionId, createdAt}`. 그 버전에 고정한 공개 링크를 만들고 이 서류의 이전 링크는 끈다. 버전이 없으면 404, 보관 중이면 409 `INVALID_TRANSITION`. 공유 테이블이 없으면 404 `SHARING_UNAVAILABLE` |
| `DELETE /documents/{id}/share` | – | 200 `{revoked}`. 내가 만든 켜진 링크가 없으면 `false` |
| `GET /documents/shared/{token}` | – | 공개. 200 `{title, kind, content, blocks}`. 끈 링크와 보관한 서류는 404 |

`template`로 받는 값: `SIMPLE|MODERN|CREATIVE|ATS|CLASSIC|COMPACT`. `CLASSIC`은 `SIMPLE`, `COMPACT`는 `ATS`로 저장한다. 저장 값은 `SIMPLE|MODERN|CREATIVE|ATS` 네 개다. 확인 카드에는 `CLASSIC|MODERN|COMPACT|ATS`만 있고 `CREATIVE`는 없다.

### 3.9 career-evidence · sources

career-evidence 조회·생성·보관은 core, import는 ai, sources는 core, `profile-draft`만 ai다.

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `GET /career-evidence` | page, `kind`, `query` | page Evidence |
| `POST /career-evidence` 🔑 | `kind*`(`RESUME\|GITHUB\|CAREER\|EDUCATION\|SKILL\|PROJECT`), `title*`(1–200), `sourceText*`(1–100000), `sourceUrl`, `skills[]`(≤100), `supersedesId` | 201 |
| `GET /career-evidence/{id}` | – | Evidence |
| `POST /career-evidence/import` 🔑 | `text*`, `contentHash*`, `format*`(`TEXT\|MARKDOWN\|PDF\|DOCX\|GITHUB`), `kind*`, `title*`, `sourceId`, `sourceUrl` | 202 `EVIDENCE_IMPORT` |
| `POST /career-evidence/{id}/archive` 🔑 | `expectedRevision*` | Evidence |
| `POST /sources` 🔑 | multipart `kind*` 비어 있지 않은 문자열, `file*` ≤20MiB. MIME `application/pdf`, docx, `text/plain`, `text/markdown`, `application/octet-stream` | 201 `{id, fileName, mimeType, size, sha256, status:"STORED", jobId}`. ingest 작업을 넣는다. `kind`는 저장하지 않는다. `origin` 기본값은 `UPLOAD` |
| `GET /sources` | page, `kind`(`UPLOAD\|AI`만. 없으면 둘 다) | 출처와 문서를 합쳐 최신순. AI 문서는 `origin:"AI"`, `mimeType:"application/json"`, `size:0`. 파일 이름이 `.md`로 끝나거나 mime이 `text/markdown`이면 뺀다 |
| `GET /sources/{id}` · `GET /sources/{id}/content` | – | Source / 원본 바이트 |
| `PATCH /sources/{id}` | `fileName*`(앞뒤 공백을 빼고 1–200) | 200 목록 항목과 같은 모양. 이름만 바꾼다. 남의 출처는 404 |
| `DELETE /sources/{id}` | – | 204. 경력 근거에 막히면 409 `INVALID_TRANSITION`, `details.reason`=`REFERENCED_BY_EVIDENCE`, `details.evidenceCount`(#268) |
| `GET /sources/{id}/profile-draft` | – | ai |

경력 근거 kind와 채팅 업로드의 multipart `kind`는 다른 값이다. 목록 쿼리 `kind`도 다르다.

### 3.10 projects

조회·실행·근거 쓰기는 core, `POST /projects/blueprints`와 verify는 ai다.

| 메서드·경로 | 요청 |
|---|---|
| `GET /projects`, `GET /projects/{id}` | page, `applicationId` |
| `POST /projects/blueprints` 🔑 | `applicationId*`, `gapAnalysisId*`, `ai` → 202 `PROJECT_BLUEPRINTS` |
| `POST /projects/{id}/select` 🔑 | `expectedRevision*` → `{blueprint, manifest}` |
| `GET /projects/{id}/runs` · `POST /projects/{id}/runs` 🔑 | `provider*`(`CODEX\|CLAUDE_CODE\|GROK_BUILD`), `workingDirectory*`(절대 경로), `prompt*` |
| `POST /projects/{id}/runs/{runId}/start` 🔑 | `expectedRevision*`, `approvalId*`, `detectedVersion*`, `deviceId*` |
| `POST /projects/{id}/runs/{runId}/launch` 🔑 | `expectedRevision*`, `deviceId*`, `payloadHash*`, `launchStatus*`(`CLAIMED\|STARTED\|UNKNOWN`), `process{pid, startedAt}` |
| `POST /projects/{id}/runs/{runId}/recover` 🔑 | `expectedRevision*`, `deviceId*`, `decision*`(`REATTACH\|MARK_FAILED`), `failureReason`, `process` |
| `POST /projects/{id}/runs/{runId}/result` 🔑 | `expectedRevision*`, `exitCode*`, `stdoutHash*`, `stderrHash*`, `commitSha` |
| `GET /projects/{id}/evidence` · `POST /projects/{id}/evidence` 🔑 | `runId*`, `commitUrl*`, `testCommand*`, `testOutput*`, `exitCode*`, `summary*`, `metrics[]` |
| `POST /projects/{id}/evidence/{evidenceId}/verify` 🔑 | `expectedRevision*` → 202 `PROJECT_VERIFY` |

run state: `DRAFT, APPROVAL_REQUIRED, RUNNING, VERIFYING, VERIFIED, FAILED`

### 3.11 interviews (core, prepare는 ai)

| 메서드·경로 | 요청 |
|---|---|
| `GET /interviews` | page, `applicationId`, `from`, `to` |
| `POST /interviews` 🔑 | `applicationId*`, `title*`, `scheduledAt*`, `timeZone*`(IANA), `durationMinutes`, `evidenceIds[]`, `companySources[≤10]`, `notes` |
| `GET /interviews/{id}` · `PATCH /interviews/{id}` | `expectedRevision*`, `title`, `scheduledAt`, `companySources`, `notes`, `reflection` |
| `POST /interviews/{id}/prepare` 🔑 | `expectedRevision*`, `ai` → 202 `INTERVIEW_PREPARE` |

### 3.12 calendar (core)

| 메서드·경로 | 요청 |
|---|---|
| `GET /calendar/events` | `from*`, `to*`(기간 ≤366일), `applicationId`, page |
| `POST /calendar/events` 🔑 | `type*`(`INTERVIEW\|DEADLINE\|FOLLOW_UP\|CUSTOM\|COFFEE_CHAT`), `title*`, `startsAt*`, `endsAt*`, `timeZone`, `notes`, `remindAt`, `applicationId` |
| `PATCH /calendar/events/{id}` | `expectedRevision*`, `title`, `startsAt`, `endsAt`, `timeZone`, `notes` |
| `DELETE /calendar/events/{id}` | 본문 `expectedRevision*` → 204 |

공고 마감일은 서버가 캘린더에 넣는다. 공고를 북마크하거나 지원하면 `DEADLINE` 일정이 사용자와 공고마다 하나 생기고(`source=POSTING`), 마감일 23:59(Asia/Seoul)다. 북마크나 지원을 되풀이해도 일정은 늘지 않는다. 북마크를 해제하거나 북마크를 휴지통에서 지우면 일정도 지운다. 지원한 공고의 일정은 지우지 않는다. 휴지통에서 북마크를 되살리면 일정도 돌아온다. 마감일이 없는 공고는 일정이 없고, 마감일이 지난 공고는 지원했을 때만 일정이 생긴다. 일정 경로(`POST`, `PATCH`, `DELETE`)는 그대로다. 기존 북마크와 지원의 마감 일정은 마이그레이션 `0064`가 한 번 채운다. 사용자와 공고당 하나, 직접 만든 일정은 건드리지 않고 여러 번 실행해도 늘지 않는다(지원은 마감이 지났어도 만들고, 북마크는 마감이 오늘 이후일 때만 만든다). 이 동작은 마이그레이션 `0063` 이후에 켜진다. 앞서 배포된 core-api는 그 컬럼이 없으면 일정 없이 북마크·지원·휴지통을 처리한다.

### 3.13 integrations

Google은 core, `GET /integrations/job-sites`는 gateway다.

| 메서드·경로 | 요청 |
|---|---|
| `GET /integrations/google` · `DELETE /integrations/google` | 상태 조회 / 연결 해제(204) |
| `POST /integrations/google/connect` 🔑 | `codeChallenge*`, `codeChallengeMethod*`=S256, `redirectUri*` |
| `GET /integrations/google/callback` | 공개, 302 |
| `POST /integrations/google/complete` 🔑 | `integrationCode*`, `codeVerifier*` |
| `POST /integrations/google/sync` 🔑 | → 202 `GOOGLE_SYNC` |
| `GET /integrations/google/messages` | page, `applicationId`. Gmail 베타 플래그가 꺼져 있으면 403 |
| `GET /integrations/google/events` | page, `from`, `to` |
| `POST /integrations/google/messages/{id}/link` 🔑 | `applicationId*` |
| `GET /integrations/job-sites` | `[{provider(WANTED\|JUMPIT\|JOBKOREA), enabled, permissionVerified, mode:"MANUAL_CHECKLIST", ...}]` |

### 3.14 ai · 모델 경로

| 메서드·경로 | 담당 | 요청 | 응답 |
|---|---|---|---|
| `GET /ai/models` | gateway | `provider` | `[{provider, model, label, available, supportedEfforts}]` |
| `GET /ai/usage` | core | page, `from`, `to` | page `{provider, model, inputTokens, outputTokens, costMicroCredits, status}` |
| `POST /ai/generate` 🔑 | ai | `prompt*`, `applicationId*`, `ai*`, `evidenceIds[]` | 202 `AI_GENERATE` |
| `GET /ai/jobs/{id}` | core | – | 작업 한 건 |

모델 호출은 OpenRouter다. 키는 `OPENROUTER_API_KEY`이고 기본 주소는 `https://openrouter.ai/api/v1`이다. `OPENAI_API_KEY`는 쓰지 않는다. 카탈로그와 사용량 행의 `provider: OPENAI`는 계열 이름이고, 요청은 OpenRouter로 간다. 계열 enum은 `OPENAI|OPENROUTER|CLAUDE|GEMINI|GROK`다. 클라이언트가 보낸 provider와 model은 저장했다가 플랜 레버가 무시한다. 사용량 행의 provider 문자열은 `OPENAI`로 남는다.

예외. 모델 id가 `opencode-go/`로 시작하면 `OPENCODE_GO_API_KEY`와 `https://opencode.ai/zen/go/v1`을 쓴다. 그 키가 없으면 "OpenCode Go is not configured"다. 임베딩은 `EMBEDDING_API_KEY`가 있으면 그 키, 없으면 `OPENROUTER_API_KEY`다.

키가 없을 때

- 요청에 `ai`가 있고 `MANAGED_AI`가 꺼져 있으면 큐에 넣기 전에 503 `NOT_CONFIGURED` "managed AI is not configured"다. fo-mobile은 `ai`를 보내지 않아서 이 분기를 타지 않는다.
- 모델 호출에 들어갈 키가 비어 있으면 오류 이벤트 하나와 `finish FAILED` `NOT_CONFIGURED`다. 워커는 ack하고 지연 재시도를 하지 않는다. 다른 예외는 attempt가 3 미만이면 다시 넣는다.
- 요청에 `ai`가 없고 키도 없으면 기본 모델을 고르지 못해 StubModel로 돈다. 이 경로는 `NOT_CONFIGURED`를 내지 않는다.
- SDK `ChatOpenAI`는 timeout 60초, `max_retries=1`이다. provider 오류는 큐 재시도 없이 작업을 실패시킨다.

플랜 레버. 클라이언트 `effort`는 아래 값으로 덮인다. 무료 DeepSeek은 OpenRouter `provider.order` `Together,Fireworks,Novita`, `provider.ignore` `DeepSeek`이다(`OPENROUTER_DEEPSEEK_PROVIDERS`).

| 대상 | 플랜 | 모델 | effort | 참고 범위 | 월 마이크로 |
|---|---|---|---|---|---|
| 개인 | FREE | `deepseek/deepseek-v4.1-flash` | LOW | basic | 1,800,000 |
| 개인 | PRO | `anthropic/claude-sonnet-5-5` | MEDIUM | extended | 27,000,000 |
| 개인 | ULTRA | `anthropic/claude-opus-5-5` | HIGH | full | 108,000,000 |
| 기업 | 없음·BASIC | `anthropic/claude-sonnet-5-5` | MEDIUM | extended | 0 / 18,000,000 |
| 기업 | PRO | `anthropic/claude-opus-5-5` | HIGH | full | 90,000,000 |
| 기업 | ULTRA | `anthropic/claude-fable-5-1` | MAX | full | 180,000,000 |

`allowChat`은 요청에 `ai`가 있을 때만 돈다. 한도는 `users.plan`을 개인 표(FREE 1,800,000 / PRO 27,000,000 / ULTRA 108,000,000)에 맞춘다. 표에 없는 plan은 0이라 바로 403 `FEATURE_DISABLED`다. `ai`가 없으면 이 한도 검사를 건너뛴다. 회사 정보 검색은 `web_search=True`(OpenRouter `:online`)다. 기업 대화는 요청에서 모델을 고르지 않고 회사 플랜으로 정한다. 면접 준비는 Pro부터, 기업 PDF 첨부는 Ultra다. 잠기면 403 `PLAN_REQUIRED`(`details.requiredPlan`).

### 3.15 billing (core)

기업 결제는 fo-web에서 토스페이먼츠로 한다(원화). 관리자만 부른다. `POST /billing/toss/billing-auth`(빌링키 등록 준비: `customerKey`, `amount`), `POST /billing/toss/billing-confirm`(빌링키로 첫 달 결제, 이후 매달 갱신), `POST /billing/toss/topup` · `POST /billing/toss/topup-confirm`(크레딧 팩, 주문 금액과 결제 금액이 같아야 한다), `POST /billing/toss/cancel`(다음 갱신부터 해지). 아래 Stripe 기업 경로는 남아 있지만 fo-web은 쓰지 않는다.

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `GET /billing` | – | 아래. 개인 또는 기업 멤버. 기업인데 회사가 없으면 404 |
| `POST /billing/checkout` 🔑 | `planId*` 기업 `BASIC\|PRO\|ULTRA`만. interval 없음 | 200 `{url, expiresAt}`. 기업 관리자만. 개인과 비관리자는 403. 다른 planId는 400 `details.field=planId`. Stripe `mode=subscription`, quantity 1, 가격 `STRIPE_PRICE_EMPLOYER_*`. 코드는 recurring interval을 넣지 않는다. 크레딧 주기는 UTC 월이다. OpenAPI enum에는 개인 `PRO\|ULTRA`가 남아 있지만 핸들러는 거절한다 |
| `POST /billing/topup` 🔑 | `amount*` 정수 1–100000 | 200 `{url}`만. 기업 관리자만. 개인은 403. `amount`는 `STRIPE_PRICE_TOPUP` 수량. 메타 `amountMicroCredits = amount * 6000`, audience `EMPLOYER`. `mode=payment`. 크레딧은 Stripe webhook이 회사 원장에 넣는다 |
| `POST /billing/iap/verify` 🔑 | `platform*`(`APP_STORE\|GOOGLE_PLAY`), `productId*`. Apple은 `signedTransaction`, Google은 `purchaseToken` | 200 `{plan, periodEndsAt}`. 사용자는 가리지 않고 `users`에 쓴다. 구독 상품은 plan, `subscription_status=ACTIVE`, `period_ends_at`, 원장 `PURCHASE`(개인 월 지급량). 소모 상품은 plan을 바꾸지 않고 `iapTopupMicro`(기본 300크레딧)를 더한다. 구독이 `ACTIVE`이고 `stripeCustomerId`가 있으며 상품이 topup이 아니면, 스토어 확인 전에 409 `ALREADY_SUBSCRIBED`. 같은 거래·같은 사용자는 멱등. 다른 계정이면 409 `CONFLICT` "purchase belongs to another account". 만료면 400 "purchase is not valid" |
| `POST /billing/portal` 🔑 | – | 200 `{url}`. `users.stripe_customer_id`가 있는 사용자. 없으면 409 `INVALID_TRANSITION` "no billing account". 회사 row의 고객 id는 보지 않는다. 관리자 검사가 없다. 돌아오는 주소는 `STRIPE_PORTAL_RETURN_URL`. 플랜을 내리는 전용 경로는 없다 |
| `GET /billing/ledger` | page, limit 1–100 기본 50 | 개인 원장 또는 회사 원장. 기업인데 회사가 없으면 404. 항목 `{id, type, amountMicroCredits, balanceAfter, referenceId, createdAt}` |
| `POST /billing/webhook` | 공개. `Stripe-Signature`, 허용 오차 300초, HMAC SHA-256 `v1` | `{received:true}`. `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `customer.subscription.updated`, `customer.subscription.deleted`. `stripe_events`로 중복을 막는다. 서명이 나쁘면 400, 비밀이 없으면 503 |
| `POST /billing/webhook/app-store` | 공개. raw JWS 또는 `{signedPayload}` | 200 |
| `POST /billing/webhook/google-play` | 공개. JSON과 `Authorization: Bearer` OIDC RS256. iss `https://accounts.google.com`, aud `GOOGLE_OIDC_AUDIENCE` | 200 |

`GET /billing` 필드: `subscriptionStatus`, `plan`, `periodEndsAt`, `balanceMicroCredits`, `reservedMicroCredits`, `monthlyMicroCredits`, `spentMicroCredits`, `audience`, `source`, `creditsRefillAt`(선택. 다음 UTC 월의 첫 순간), `usageByBot`(개인만. 아래). `usagePercent`는 없다. 잔액은 최신 원장 `balance_after`에서 정산된 `ai_usage`와 열린 `credit_reservations`를 뺀 값이다. `reservedMicroCredits`는 `RESERVED` 합이다. `spentMicroCredits`는 이번 UTC 월에 정산된 사용량이다. 기업 `periodEndsAt`은 항상 null이다. 개인 `periodEndsAt`은 구독 종료다. 개인 `source`는 활성 인앱이면 `APP_STORE|GOOGLE_PLAY`, 아니면 구독이 `ACTIVE`일 때 `STRIPE`, 아니면 null이다. 기업 `source`는 plan이 있으면 `STRIPE`, 없으면 null이다. 화면 퍼센트는 `spentMicroCredits / monthlyMicroCredits`로 계산한다.

`usageByBot`은 개인 응답에만 있는 배열 `[{id, name, usedMicroCredits}]`이다. 이번 UTC 월에 정산된 사용량을 그 사용량이 돈 작업의 대화가 속한 Bot별로 합하고, 많이 쓴 Bot부터 준다. Bot 대화 밖의 사용량(적합도, 서류)과 지운 Bot, 0인 Bot은 넣지 않는다. 기업 응답에는 없다.

스토어 webhook은 해지 때 원장 행을 넣지 않는다. `REFUND|EXPIRED|REVOKE|GRACE_PERIOD_EXPIRED`는 `iap_subscriptions.status=CANCELED`, 사용자 plan `FREE`, `subscription_status=CANCELED`다. `PURCHASE|RENEWAL|SUBSCRIBED|DID_RENEW`는 그 거래 id가 이미 claim된 뒤에만 크레딧 또는 plan과 `PURCHASE`를 넣는다. 모르는 type은 200이고 쓰지 않는다. `iap_subscriptions` 행이 없는 첫 구매는 무시한다.

### 3.16 experiments (core)

`GET /experiments/{key}/assignment` · `POST /experiments/{key}/events` 🔑 `{event*}` → 201 · `GET /experiments/{key}/stats` · `GET /experiments/{key}/results`

### 3.17 봇 (core, 채팅 스트림은 gateway, 기록은 ai)

계약: `packages/contracts/spec/bots.ts`, `services/core-api/src/routes/bots.ts`, `bot-chat.ts`, `bot-approvals.ts`, `materials.ts`. 앱은 개인 에이전트를 봇이라 부른다. 개인 앱은 모든 것을 봇 기준으로 부르고, 봇에는 대화가 하나뿐이다. 그 대화를 담는 `conversations` 행은 서버만 안다. 봇 경로의 본문과 스트림 프레임은 그 id를 싣지 않는다.

모든 `/bots/{id}*` 경로에서 `{id}`는 봇 uuid이거나 문자열 `push`다. `push`는 호출자의 Push Bot이고, core의 `resolveBot`이 없으면 만든다. 클라이언트는 Push Bot의 id를 계산하지 않는다.

**봇 관리 (core)**

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `GET /bots` | `postingId`(uuid, 선택) | 200 `{data: Bot[], limit?}`. `postingId`가 없으면 Push Bot을 먼저, 회사 봇은 `lastActivityAt` 내림차순(같으면 `id` 내림차순). 페이지 없음. `limit`은 `{plan, max, used, table}`이고 Push Bot은 세지 않는다. `postingId`가 있으면 그 공고 회사의 내 회사 봇이 0개 또는 1개이고 `limit`은 없다 |
| `POST /bots` 🔑 | 닫힌 본문 `{postingId*, displayName?(1–120), color?}`. 다른 키는 400이다. `companyId`, `companyName`, `postingUrl`도 거절한다 | 새로 만들면 201 Bot. 그 회사 봇이 이미 있으면 200 Bot이고 본문의 이름과 색은 무시한다. 403 `CONSENT_REQUIRED`, 생성 경로에서만 403 `BOT_LIMIT`(`details`: `{limit, plan}`), 404(없는 공고), 429 `RATE_LIMITED` |
| `POST /bots/link-preview` 🔑 | `{url*}` | `{status:"found", postingId, company, title, deadline, careerMin, careerMax, location, host}` 또는 `{status:"not_a_posting"}`. Push가 이미 가진 공고만 찾는다. 밖의 페이지는 가져오지 않는다 |
| `GET /bots/search` | `q*`(≤200), `cursor`, `limit`(20, 최대 50. 빈 `limit=`은 20) | 200 `{data: {bots, botTotal, messages, messageTotal}, page}`. `bots`는 이름·회사·공고 제목에 `q`가 든 봇(각각 `line` 포함), `messages`는 봇 대화 메시지(`snippet`)이고 `page`는 메시지 쪽을 넘긴다. 400(`q`) |
| `GET /bots/{id}` | – | 200 BotDetail(`Bot` + `posting`, `fit`, `materialCount`). 404 |
| `PATCH /bots/{id}` | `expectedRevision*`, `displayName`, `notificationsMuted`, `color`. `avatarKey`와 `mascotKey`는 거절한다. Push Bot은 `notificationsMuted`만 받는다 | 200 Bot(상태 포함). 409 `REVISION_CONFLICT`(`details`: `{currentRevision}`) |
| `DELETE /bots/{id}` | – | 204. 봇 행을 지우고 대화, 메시지, 작업, 이벤트, 카드, 작업 공간 파일, 작업 완료 알림, 읽음 표시, 사이트 허용이 연쇄로 함께 지워진다. 모델 체크포인트는 같은 트랜잭션에서 트리거(0057)가 지우고 15분마다 남은 것을 쓸어 담는다. 그 달 사용량 행은 남는다. Push Bot은 403 `DEFAULT_BOT_PROTECTED` |
| `DELETE /bots/{id}/transcript` | – | 204. 대화 행만 지워서 위와 같이 연쇄로 지운다. 봇, 설정, 읽음 표시, 사이트 허용은 남는다. 대화가 없는 봇도 204. 지운 대화는 되살릴 수 없다 |
| `POST /bots/{id}/read` 🔑 | – | 200 `{readAt}`. 첫 목록 전에도 `push`로 부를 수 있다 |
| `GET /bots/{id}/site-grants` | – | 200 `[{host, kind, grantedAt}]`. 페이지 읽기 카드에서 "항상 허용"한 사이트. `host` 오름차순. `kind`는 `posting\|company\|other`. 404(봇) |
| `DELETE /bots/{id}/site-grants/{host}` | – | 204. 그 사이트 허용을 지운다. 없어도 204. `host`는 디코드해 소문자로 맞추고 1–255자가 아니면 400 |

**예약 (core)**

정해 둔 시각에 이용자 대신 봇 대화에 글 하나를 보낸다. 시각은 한국 시간이다. core 크론이 매시 15분에 돌며 때가 된 예약을 보낸다(`accessMode` `ALWAYS_ASK`). 봇이 돌고 있거나 답을 기다리는 카드가 있으면 그 회차를 건너뛰고 `lastError`에 `BOT_BUSY`를 남긴다. 동의를 끈 사용자도 보내지 않고 `lastError`에 `CONSENT_REQUIRED`를 남긴다. 지운 봇과 탈퇴 유예 중인 사용자의 예약은 돌지 않는다. 오류 코드는 같은 회차 한 번만 남고, 다음 회차는 다시 돈다.

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `GET /bots/{id}/schedules` | – | 200 `Schedule[]`. 만든 순서. 페이지 없음 |
| `POST /bots/{id}/schedules` 🔑 | 닫힌 본문 `{prompt*(1–500, 공백만은 400), cadence*(DAILY\|WEEKDAYS\|WEEKLY), hour*(0–23), weekday}`. `weekday`(0 일요일–6 토요일)는 `WEEKLY`에만 넣고 그때는 필수다 | 201 Schedule. 403 `CONSENT_REQUIRED`, 403 `SCHEDULE_LIMIT`(사용자당 모든 봇 합쳐 5개, `details`: `{limit}`), 404(봇) |
| `PATCH /bots/{id}/schedules/{scheduleId}` | `prompt`, `cadence`, `hour`, `weekday`, `enabled`. 빠진 값은 지금 값을 쓴다 | 200 Schedule. 시각이 바뀌거나 다시 켜면 `nextRunAt`을 다시 셈한다. 404 |
| `DELETE /bots/{id}/schedules/{scheduleId}` | – | 204. 404 |

`Schedule`: `{id, botId, prompt, cadence, hour, weekday, enabled, nextRunAt, lastRunAt, lastError}`. `weekday`는 `WEEKLY`가 아니면 null이다.

**봇 채팅**

담당은 경로마다 다르다. 보내기, 스트림, 취소는 gateway, 답과 다시 요청은 core, 기록은 ai(Python), 검색은 core다. 봇 대화는 `GET /conversations` 목록에 나오지 않고, `/conversations/{id}` 아래 모든 경로는 봇 대화 id에 404 `NOT_FOUND`를 돌려준다(gateway 가드 하나). 봇 대화가 없는 기존 대화는 그대로다.

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `POST /bots/{id}/messages/stream` | `A2UI-Version` 헤더. `SendBody{text*(1–20000), attachments?(≤10), intent?, accessMode?, ai?}`. `attachments`는 `{kind: file\|document\|posting\|link, id}` | 200 SSE. 첫 보내기에서 대화를 만든다. 스트림은 종료 이벤트 뒤에만 닫힌다. 403 `CONSENT_REQUIRED`, 402 `INSUFFICIENT_CREDITS`, 429 `QUEUE_BUSY`(`retryAfterSec`, `ahead`), 409 `ATTACHMENT_GONE`(`{kind, id}`), 404(보내는 중 봇이 지워진 경우도) |
| `GET /bots/{id}/stream` | `after`(seq) 또는 `Last-Event-ID`, `A2UI-Version` 헤더 | 진행 중 작업을 `after`부터 다시 이어 준다. 돌고 있는 작업이 없으면 204 |
| `POST /bots/{id}/stream/cancel` 🔑 | – | 200 `{status:"CANCELLED", resumable}`. 돌고 있는 작업이 없으면 409 `CONFLICT` |
| `POST /bots/{id}/approvals/{cardId}` 🔑 | `optionId` 또는 `optionIds` | 승인·선택 서피스의 답. `{cardId}`는 그 서피스의 `surfaceId`다. 200 `{id, status, optionId}`. 실행이 이어지면 202이고 앱은 `GET /bots/{id}/stream`을 따라간다. 403 `CONSENT_REQUIRED`, 402 `INSUFFICIENT_CREDITS`, 409 `APPROVAL_ALREADY_RESOLVED`, 410 `APPROVAL_EXPIRED`(`reject`는 만료 뒤에도 200으로 카드를 닫는다) |
| `POST /bots/{id}/approvals/{cardId}/retry` 🔑 | – | 200 `{id, status:"PENDING", openedAt, expiresAt}`. 수명이 있는 오래된 도구 카드만 받는다(없으면 404). 새 메시지가 그 뒤에 왔으면 409 `APPROVAL_SUPERSEDED` |
| `GET /bots/{id}/transcript` | `cursor`, `limit`(30, 최대 100), `A2UI-Version` 헤더 | ai. 200 `{data: Turn[], page, live}`. 최신 차례가 먼저이고 `live`는 첫 페이지에만 있다(`{turnId, lastSeq}`) |
| `GET /bots/{id}/transcript/matches` | `q*`(≤200) | 200 `{data:{total, items:[{messageId, turnId, at}]}}`. 최신순, 최대 200건 |

한 차례(`Turn`)는 `{id, status, createdAt, user, answer, events, assistant}`이다. `events`에는 `done`이 없고, 붙어 있는 `token`은 하나로 합쳐지며, 종료 이벤트는 첫 번째만 남는다. 진행 중인 차례는 단계(`phase`)가 있는 `status`를 모두 남기고, 끝난 차례는 기다림(`waiting`)만 남긴다. 기다림의 `since`는 그 카드가 열린 시각이다. 카드는 3.3의 `a2ui` 프레임이고 `seq`와 `at`이 붙는다. `surfaceId`는 스트림이 보낸 값과 같다. 답한 상태는 데이터 모델에 들어 있다(`/open` false, `/picked`). 카드에는 `resolution`, `openedAt`, `expiresAt`, `retryable`이 따로 붙지 않는다. 카드로 시작한 차례는 `answer`(`{approvalId, optionId, optionIds?}`)에 그 답을 담는다. `assistant.sources`는 답에 쓴 출처다.

**자료 (core)**

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `GET /materials` | `tab`(`all\|doc\|bookmark\|link`, 기본 `all`), `q`(≤200), `bot`(uuid 또는 `push`), `cursor`, `limit`(20, 최대 100) | 200 `{data:{counts, sections}}`. `counts`는 `doc`, `bookmark`, `link` 셋을 항상 담고 `q`로 거른다. `tab=all`은 세 구간을 미리보기 길이(서류 4, 북마크 3, 링크 3)로 자르고 `nextCursor`가 없다 |
| `GET /materials/{kind}/{id}` | – | 200 Material + `usedBy`(붙였거나 읽은 봇과 만든 봇). 404 |
| `DELETE /materials/{kind}/{id}` | – | 204. 종류마다 규칙이 다르다. `file`은 원본을 지우고 경력 근거가 참조하면 409 `INVALID_TRANSITION`(`reason: REFERENCED_BY_EVIDENCE`), `document`는 30일 보관함으로 보내고, `posting`은 북마크를 풀고, `link`는 소프트 삭제한다 |
| `POST /materials/{kind}/{id}/restore` 🔑 | – | 204. 지운 자료를 되돌린다 |

`kind`는 `file\|document\|posting\|link`다. `Material`은 종류별 합타입이고 서류(`file`, `document`)에는 `origin`(`UPLOAD\|AI`)과 만든 봇 `createdBy`가 있다. 링크 항목에는 `linkKind`, `host`, `addedAt`, `lastCheckedAt`, `lastCheckOk`가 있다. 링크 종류는 저장된 다섯 가지 그대로이고 `linkedin`은 종류가 아니다. LinkedIn 표시는 `host`로 앱이 만든다. `lastCheckedAt`은 봇이 그 링크를 열었을 때만 쓰며 따로 도는 링크 검사는 없다. 북마크 날짜(`bookmarkedAt`)는 `/me/bookmarks`가 아니라 `GET /materials`에서 온다.

`Bot`: `id`, `kind`(`push`\|`company`), `displayName`(Push Bot 또는 회사 이름), `companyName`(Push Bot은 빈 문자열), `color`(11가지 이름. Push Bot은 null), `postingId`(만든 공고. 공고가 사라지면 null), `notificationsMuted`, `revision`, `createdAt`, `lastActivityAt`, `lastMessage`(`{preview, at, fromBot}`. `preview`는 최대 140자), `unread`, `activity`, `outcome`. `outcome`은 `{kind: expired\|failed, at}`이거나 null이다. 아무것도 돌지 않고 열린 카드도 없을 때만 있고, 가장 새 카드가 답 없이 만료됐으면 `expired`, 가장 새 채팅 작업이 실패했으면 `failed`다. 새 메시지, 카드, 작업이 오면 지워진다. `activity`는 아무것도 돌지 않고 열린 카드도 없으면 null이고, 아니면 `{phase: queued\|thinking\|working\|waiting, since, ...}`다. `queued`는 `ahead`, `thinking`과 `working`은 `label`, `waiting`은 `for`(`answer\|confirm`), `cardId`, `cardTitle`, `expiresAt`을 더한다. 서버는 마스코트 상태를 이름 붙이지 않는다. `activity`와 `unread`는 사실이고, 다섯 상태와 우선순위는 앱의 규칙이다. S12가 끝날 때까지 `companyId`(항상 null), `avatarKey`, `mascotKey`, `postingUrl`, `updatedAt`, `lastMessagePreview`, `status`가 옛 앱을 위해 남아 있으며 새 코드는 읽지 않는다.

Push Bot 표시 이름은 `Push Bot`이다. 회사 봇 한도(Push Bot은 제외): FREE 3, PRO 20, ULTRA 무제한(`max: null`). 알 수 없는 플랜은 FREE 3이다. FREE·PRO 생성은 트랜잭션 안에서 `lock_timeout` 3초, 사용자 행 `FOR NO KEY UPDATE` 뒤에 센다. 락 타임아웃(55P03)은 429 `RATE_LIMITED`(`retryAfterSec` 1)다.

한 회사에 봇은 하나(`bots.company_key = lower(btrim(company_name))`, 사용자별 유일 인덱스)이고 한 봇에 대화는 하나(`conversations_bot_thread_uidx`)다. 봇은 항상 공고에서 만든다. 공고가 없는 회사 이름으로는 만들지 않는다. 봇이 생기기 전의 대화는 옮기거나 합치거나 지우지 않는다. 웹을 위해 대화 API에 그대로 남는다.

**제거된 경로**: `GET /bots/{id}/conversations`, `POST /bots/{id}/conversations`, `GET /bots/{id}/library`, `GET /bots/companies/search`. 대화는 첫 보내기가 만들고, 자료는 `/materials`가, 공고 후보는 `GET /postings?q=`가 대신한다.

**상태 이벤트 규칙**은 3.3의 SSE 규칙을 따른다. 작업 완료 알림은 `recordAiDone`이 한 곳에서 정한다. 봇 대화는 `notify_ai_done`이 꺼졌거나 봇이 음소거됐거나 이미 읽었으면 건너뛰고, 작업 id로 중복을 막으며, 제목 "Bot 작업 완료", 본문은 마지막 메시지 미리보기, 대상 `{kind:"bot", id}`다. 카드에서 끝난 차례, 취소, 실패에는 알리지 않는다.

## 4. 채용 · 허브 · 소셜 · 회사

이 경로는 core다. gateway `isRecruiting`과 `isCore`에 등록돼 있다.

### 4.1 공고

기업 공고(`job_postings`, 마감되지 않은 것)를 찾는다. 모바일에는 공고 추가 화면이 없다. 모바일 내 공고는 봇에 붙여넣은 링크·본문으로 만든다(`jobs`, `sourceKind: URL|TEXT`).

#### `GET /postings`

게스트 가능. 토큰이 없으면 `bookmarked`와 `applied`는 false다.

| 쿼리 | 값 |
|---|---|
| `q` | 제목과 회사. 일반 부분 일치에 더해 초성, 입력 중인 자모, 영타도 받는다 |
| `category` | `dev\|data\|design\|plan\|marketing\|sales\|hr\|ops`. 쉼표로 여러 개 |
| `skills` | 쉼표로 여러 개 |
| `careerYears` | `0\|1-3\|4-6\|7-9\|10+`. 쉼표로 여러 개 |
| `location` | `시·도`, `시·도 구` 또는 `원격`. 쉼표로 여러 개 |
| `employmentType` | `full_time\|contract\|intern\|freelance\|dispatch`. 쉼표로 여러 개 |
| `sort` | `latest\|deadline\|popular`. `popular`는 전체 기간 `view_count`이고 cursor를 무시한다 |
| `deadlineWithin` | `7`만 |
| `limit`, `cursor` | page |

목록 항목: `{id, company, title, jobCategory, imageUrl, skills, careerMin, careerMax, location, employmentType, deadline, bookmarked, applied, sourceUrl, createdAt}`. `page.total`은 필터를 적용한 전체 개수다.

`status`는 `DRAFT|OPEN|CLOSED`다. 마감한 공고는 다시 열지 않는다.

#### `GET /postings/locations`

`GET /postings`와 같은 필터에서 지역 쿼리를 빼고 `[{location, count}]`를 준다.

#### `GET /postings/facets`

같은 필터로 패싯 개수를 준다.

#### `GET /skills`

게스트 가능. 열린 공고의 기술과 그 공고 수 `[{name, postingCount}]`를 준다. `q`(≤40자, 부분 일치. 앞에서 맞는 것을 먼저)와 `limit`(기본 20, 1–50)을 받는다. 그다음은 공고 수 내림차순, 이름 오름차순이다.

#### `GET /postings/{id}`

목록 항목에 `description`, `requirements[]`, `preferred[]`, `workConditions`를 더한다. `sourceUrl`은 원문 링크다.

#### `POST /postings` 🔑

사업자 확인을 통과한 회사의 담당자가 아니면 403 "verified company required". 공고는 `company_id` 소유다.

`title*`(1–300), `jobCategory*`, `careerMin*`, `careerMax`, `location*`, `employmentType*`, `description*`(1–50000), `skills[]`, `requirements[]`, `preferred[]`, `workConditions`, `imageKey`, `deadline`, `sourceUrl`, `company`, `status`(`DRAFT|OPEN`)

#### `PATCH /postings/{id}` 🔑 · `POST /postings/{id}/close` 🔑

회사 소유만. 둘 다 `expectedRevision*`. revision이 다르면 409 `REVISION_CONFLICT` `{currentRevision}`. 마감은 `closed_at`을 기록한다.

#### `GET /companies/me/postings`

우리 회사 공고(마감 포함). `status`, page.

#### `POST /postings/{id}/bookmark` 🔑 · `DELETE /postings/{id}/bookmark`

반복해도 같다. 204.

#### `POST /postings/{id}/apply` 🔑

`documentIds[]`와 `sourceIds[]`. 기업 계정이면 403 "employer account required". 이미 지원했으면 기존 행을 201로 돌려준다. 최신 버전을 `application_snapshots`(`document_id`, `title`, `content`)에 복사하고 `sourceIds`는 `application_files`에 복사한다. 이벤트 payload는 `{postingId, documentIds}`다.

#### `POST /postings/{id}/fit` 🔑

`documentId*` → 202 `{jobId}`

#### 지원자

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `GET /postings/{id}/applicants` | page, `stage` | page `[{applicationId, applicant:{displayName, headline, isNew}, stage, appliedAt}]`. `isNew`는 `company_seen_at`이 비어 있으면 참, 상세 첫 조회가 지운다. 다른 회사는 404 |
| `GET /postings/{id}/applicants/{applicationId}` | – | `{application, documents:[스냅샷], profileSource, capturedAt}`. `profileSource`는 `SUBMITTED\|CURRENT`. 지원 시 `applications.applicant_snapshot`에 headline, jobCategory, tenureYears, careers, skills, capturedAt을 넣는다(`0050`). 스냅샷 없으면 현재 프로필·`CURRENT`. email, displayName, hubProfileId는 항상 현재값(#269) |
| `GET /postings/{id}/applicants/{applicationId}/files/{fileId}` | – | 파일 |
| `GET /postings/{id}/applicant-counts` | – | 멤버만. 게스트는 404 |
| `PATCH /postings/{id}/applicants/{applicationId}` | `stage*`(`SCREENING\|INTERVIEW\|OFFER\|REJECTED`) | 200. `APPLICATION_STAGE` 알림 제목 "지원 상태가 바뀌었어요". 끝 단계에서 다시 바꾸면 409 `INVALID_TRANSITION` |

### 4.2 검색

| 메서드·경로 | 쿼리 | 응답 |
|---|---|---|
| `GET /search` | `q*`, `type`(`postings\|people\|posts`), 사람·게시글용 `category`, `tenure`, `status`, `explore`, page | type에 맞는 page. 게스트의 사람·게시글 검색은 401 |
| `GET /search/counts` | `q*` | 게스트 가능 |
| `GET /search/trending` | – | `{terms:[{term, count}]}` 최근 7일, 최대 8개, 열린 공고의 기술. 게스트 가능 |

검색마다 `search_queries`에 검색어만 넣는다. 사용자 id는 없다. 개인 최근 검색 목록과 모두 지우기는 없다. "이번 주 많이 본 공고" 경로는 없다. 게시글 `period=week`는 글 `created_at`이고 공고 조회수가 아니다.

허브 검색창은 `GET /profiles?q=`를 쓴다.

### 4.3 허브 · 마이

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `GET /profiles` | `q`, `category`(쉼표), `tenure`(`0\|1-2\|3-5\|6-9\|10+`. 화면 라벨 신입·1–2년·3–5년·6–9년·10년+. 서버는 예전 `0-2`를 `[0,2]`로 거름), `status`(`satisfied\|seeking\|feedback`), `explore`(`recommended\|offers`), page | page Profile |
| `GET /profiles/{userId}` | – | Profile + `following`, `offered` |
| `POST /profiles/{userId}/offer` 🔑 | `message*`(1–500), `postingId` | 201. 다시 보내면 409 `CONFLICT`, 자기 자신에게 보내면 400 |
| `GET /me/offers` | `box*`=`received\|sent`, `archived`(`1`이면 보관함, 기본 `0`), page | page Offer `{id, sender, recipient, message, posting, status(SENT\|READ\|ACCEPTED\|DECLINED), readAt, archivedAt, canSend, createdAt}`. 내가 차단한 상대의 제안은 뺀다 |
| `GET /me/offers/{id}` | – | Offer. 받은 제안이면 `READ`와 `readAt` |
| `POST /me/offers/{id}/accept` 🔑 | `reply`(선택) | Offer |
| `POST /me/offers/{id}/decline` 🔑 | – | Offer |
| `POST /me/offers/{id}/archive` 🔑 · `POST /me/offers/{id}/unarchive` 🔑 | – | 200 Offer. 나에게만 보관한다(`archivedAt`). 반복해도 같다. 당사자가 아니면 404 |
| `POST /me/offers/{id}/report` 🔑 | `reason`(선택, 1–500). 빈 본문도 받는다 | 204. 그 제안의 상대를 신고한다. 당사자가 아니면 404 |
| `GET /me/offers/{id}/messages` | page | 당사자만 |
| `POST /me/offers/{id}/messages` 🔑 | `body*` | 201. `ACCEPTED`가 아니면 409 `CONFLICT`. 상대가 나를 차단했으면 403 `BLOCKED` |
| `GET /me/blocks` | page | page `{user:{id, displayName}, createdAt}`. `page.total` 포함 |
| `POST /me/blocks` 🔑 | `userId*` | 204. 반복해도 같다. 자기 자신이면 400, 없는 사용자는 404. 차단당한 사람은 내게 제안(`POST /profiles/{userId}/offer`)과 제안 메시지를 보내지 못한다(403 `BLOCKED`) |
| `DELETE /me/blocks/{userId}` | – | 204. 없어도 204 |
| `GET /me/links` | `kind`(`job\|github\|portfolio\|blog\|other`), page | page Link `{id, kind, url, title, status, fitCount, aiRead, createdAt}` |
| `POST /me/links` 🔑 | `url*`(자격증명 없는 http(s)), `kind`, `title`, `aiRead` | 201. kind를 생략하면 주소로 판별 |
| `PATCH /me/links/{id}` | `url`, `kind`, `title`, `aiRead` | 200 |
| `DELETE /me/links/{id}` | – | 204 |
| `POST /me/links/{id}/restore` 🔑 | – | 소프트 삭제 뒤 되돌림. 지워지지 않은 링크면 404. `DELETE /me/links/{id}`를 다시 불러도 204 |
| `POST /me/devices` 🔑 | `token*`(1–4096), `platform*`(`ios\|android`) | 201 `{token, platform}` |
| `DELETE /me/devices/{token}` | 경로 값이 토큰이다. OpenAPI 이름만 `{id}` | 204. 없어도 204 |
| `GET /me/notifications` | page | `{id, type(DEADLINE\|OFFER\|COMMENT\|AI_DONE\|APPLICATION_STAGE), title, body, target, readAt, createdAt}`. 봇 대화의 `AI_DONE`은 제목 "Bot 작업 완료", 대상 `{kind:"bot", id}`이고, 음소거한 봇과 이미 읽은 봇에는 만들지 않는다(3.17). 봇이 없는 대화는 예전 제목과 `{kind:"conversation", id}`다. 앱은 `POST /me/devices`로 기기를 등록해야 푸시를 받는다 |
| `GET /me/notifications/unread` | – | `{count}` |
| `POST /me/notifications/read` 🔑 | `all:true` 또는 `ids` | 읽음 |
| `GET /me/settings` · `PATCH /me/settings` | 아래 | Settings |
| `POST /users/{userId}/follow` 🔑 · `DELETE /users/{userId}/follow` | – | 204. 자기 자신이면 400 |
| `GET /me/profile` · `PATCH /me/profile` | 아래 | Profile |
| `GET /me/profile/changes/{id}` | – | 200 `{id, fields, undone, createdAt}`. 봇 실행이 바꾼 프로필 필드 목록. `PATCH /me/profile`에 UUID `Idempotency-Key`를 붙여 값이 바뀌면 이전 값을 저장하고 응답에 `changeId`를 더한다. 그 키가 id다. 404 |
| `POST /me/profile/changes/{id}/undo` 🔑 | – | 200 Profile. 저장한 이전 값으로 한 번만 되돌린다. 다시 부르면 409 `CONFLICT`. 404 |
| `GET /me/contact` | – | 200 `{phone, email, loginEmail}`. 기업이 지원자에게 연락할 번호와 메일. `loginEmail`은 인증된 로그인 메일이다. 개인 계정만(기업은 403 `FORBIDDEN`) |
| `POST /me/contact/phone` 🔑 | `phone*`, `code*`(`POST /auth/phone/send`로 받은 6자리), `moveDocuments` | 200 `{phone}`. 코드 오류는 `POST /auth/phone/verify`와 같다. 다른 개인 계정의 번호면 코드를 열어 둔 채 409 `PHONE_TAKEN`(`details`: `{conflict, provider, canMoveDocuments}`). 같은 코드에 `moveDocuments:true`를 보내면 번호와 전화 로그인을 이 계정으로 옮기고, 응답에 `moved:{documents, files}`가 붙는다. `canMoveDocuments:true`는 그 계정이 번호로만 로그인하는 계정이라는 뜻이고, 그때만 서류(최신 버전)와 파일을 먼저 복사한다. `false`면 그 계정에 다른 로그인 수단이 있어 번호만 옮기고 `moved`는 `{documents:0, files:0}`이다 |
| `POST /me/contact/email/send` 🔑 | `email*` | 인증된 로그인 메일과 같으면 바로 저장하고 200 `{email, verified:true}`. 아니면 202 `{cooldownSeconds, expiresAt}`이고 6자리 코드를 보낸다. 60초 안이면 429 `RATE_LIMITED`(`retryAfterSec`) |
| `POST /me/contact/email` 🔑 | `email*`, `code*` | 200 `{email, verified:true}`. 400 `EMAIL_CODE_INVALID`(`attemptsLeft`), 400 `EMAIL_CODE_EXPIRED`, 429 `RATE_LIMITED`(`TOO_MANY_ATTEMPTS`) |
| `GET /me/memories` | – | 200 `[{id, text, createdAt, updatedAt}]`. 봇이 기억한 문장. `updatedAt` 내림차순, 최대 200개. 페이지 없음 |
| `PATCH /me/memories/{id}` | 닫힌 본문 `{text*}`(1–300, 공백을 하나로 줄인다) | 200 Memory. 내 다른 기억과 같은 문장이 되면 그 행으로 합치고 그 행을 돌려준다. 동시에 고치다 부딪히면 409 `CONFLICT`. 404 |
| `DELETE /me/memories/{id}` | – | 204. 404 |
| `DELETE /me/memories` | – | 204. 내 기억을 모두 지운다 |
| `GET /me/company-verification` | – | `CompanyVerification \| null` `{email, emailDomain, companyName, verifiedAt, expiresAt, expired}`. 개인 계정만(기업은 403). `companyName`은 읽을 때마다 계산한다: 사업자 확인(`companies.verified_at`)을 마친 회사의 기업 회원 로그인 메일이 같은 도메인이면 그 회사 이름, 그런 회사가 없거나 둘 이상이면 null. 만료된 인증도 `expired:true`로 돌려준다 |
| `POST /me/company-verification/email` 🔑 | `email*` | 202 `{cooldownSeconds, expiresAt}`. 6자리 코드를 메일로 보낸다(10분, 5회). 재발송 대기 60초는 연락처 메일과 따로 센다(429 `RATE_LIMITED` `retryAfterSec`). 무료 메일이면 422 `FREE_MAIL_DOMAIN`, 다른 계정이 쓰는 인증 중인 메일이면 409 `EMAIL_IN_USE` |
| `POST /me/company-verification` 🔑 | `email*`, `code*` 6자리 | 200 CompanyVerification. 가장 최근 코드를 보낸 메일이어야 한다. 400 `EMAIL_CODE_INVALID`(`attemptsLeft`), 400 `EMAIL_CODE_EXPIRED`, 429 `RATE_LIMITED`(`TOO_MANY_ATTEMPTS`), 422 `FREE_MAIL_DOMAIN`, 409 `EMAIL_IN_USE`. 12개월 동안 유효하고 이전 인증을 바꾼다 |
| `DELETE /me/company-verification` | – | 204. 멱등 |
| `GET /me/bookmarks` | page | page Posting |
| `GET /me/posting-views` | page | page Posting. 상세를 열어 본 열린 공고. 마지막으로 본 날 내림차순. `page.total` 포함 |
| `GET /me/posting-document-status` | `postingIds*`(쉼표, uuid, 최대 50) | 200 `{items:[{postingId, status, label}]}`. 공고마다 내 지원 서류 상태. `status`는 `NONE\|DRAFT\|READY`, 라벨은 "서류 없음", "초안 있음", "서류 준비됨". 확정 서류나 지원 스냅샷이 있으면 `READY` |
| `GET /me/suggested-experiences` | – | 200 `{items:[{id, title, sub, meta, postingId, applicationId}]}`. 최근 공고 분석의 우대·자격 요건 중 빠진 것, 중복 없이 최대 5개. `sub`는 "우대 사항" 또는 "자격 요건" |
| `GET /me/career-topics` | – | 200 `{items:[{id, title, sub, source}]}`. 프로필 경력, 진행 중인 지원, 최근 역량 보완에서 하나씩, 최대 3개. `source`는 `career\|application\|gap` |
| `GET /me/match-chips` | – | 200 `{chips}`. 프로필의 직군·직무, 경력 구간, 기술로 만든 문자열 최대 8개. 프로필이 없으면 `[]` |
| `GET /me/follows` · `GET /me/followers` | page | page Profile |
| `GET /me/posts` | page, `sort`(`latest\|views\|comments`, 기본 `latest`) | 내가 쓴 글 |
| `GET /me/commented-posts` | page, `sort` | 댓글 단 글 |
| `GET /me/saved-posts` | page, `sort` | 저장한 글. 저장 시각이 최신인 것부터. 글쓴이가 탈퇴 중인 글은 뺀다 |
| `POST /posts/{id}/save` 🔑 · `DELETE /posts/{id}/save` | – | 204. 둘 다 멱등이다. 없는 글을 저장하면 404 |
| `GET /me/profile/pdf` | `photo`(`1`이면 아바타를 첫 쪽에 넣는다. 다른 값은 넣지 않는다) | ai. `application/pdf` 파일. 이름, 한 줄 소개, 소개, 경력, 기술 스택을 AI 호출 없이 그린다. 내용이 없는 섹션은 뺀다. 파일 이름은 `{이름} 프로필.pdf` |
| `GET /me/consents` | – | `{referenceData, updatedAt, terms}` |
| `PUT /me/consents` 🔑 | `referenceData*` bool | 200. false면 그 사용자의 `reference_samples`를 지운다 |
| `PUT /me/consents/terms` 🔑 | `age14`, `serviceTerms`, `privacy`, `marketing`, `termsVersion` | 200. 셋 중 하나라도 보내면 `age14`, `serviceTerms`, `privacy`가 모두 true여야 한다. 켠 뒤에는 끄지 못한다(400). `marketing`은 선택 bool. `termsVersion`은 1–64자, 없으면 `1.0`. 다른 버전이면 이전 행을 `user_consent_history`에 복사한 뒤 덮어씀(#267, `0049`). 같은 버전은 멱등. 가입 요청에는 저장하지 않는다 |

`sort`는 `me/posts`, `me/commented-posts`, `me/saved-posts`가 같이 쓴다. `latest`는 최신순(저장한 글은 저장 시각순)이다. `views`는 조회수순, `comments`는 댓글 수순이고 같으면 최신순이다. 이 둘은 cursor를 읽지 않고 처음 `limit`개만 주며 `hasMore`는 false, `nextCursor`는 null이다. 다른 값은 422 `VALIDATION_ERROR`(`details.field=sort`)다.

Settings 응답: `notifyDeadline`, `notifyOffer`, `notifyComment`, `notifyAiDone`, `notifyApplicationStage`(null이면 true), `locale`(`ko|en`), `profilePublic`, `careerStatusVisibility`(`everyone|followers|private`), `hideFromCurrentCompany`, `contactVisibility`(`accepted|followers|everyone|private`), `defaultTone`(`as_is|professional|confident|concise|technical|friendly`), `allowAiReadMyFiles`, `aiAccessMode`(`ALWAYS_ASK|AUTO|BYPASS`, null·빈 값은 `AUTO`). 잘못된 enum은 422 `VALIDATION_ERROR`, 잘못된 bool은 400 "must be a boolean"이다. `chatRetentionDays`, `defaultEffort`, `confirmBeforeEdit`는 응답에 없고 PATCH는 모르는 키를 무시한다.

Profile: `{userId, displayName, avatarUrl, headline, jobCategory, tenureYears, careerStatus, openToOffers, intro, careers, skills, followerCount, followingCount, postCount, resumeSourceId, contact, verifiedCompany, updatedAt}`. `verifiedCompany`는 `{name} | null`이다. 주인의 회사 인증이 살아 있고 회사와 연결됐을 때만 채운다(재직 인증 배지). 메일과 도메인은 내보내지 않는다. "회사 숨기기"는 주인의 인증 도메인(없으면 가입 메일 도메인)과 보는 사람의 도메인(개인은 인증 도메인, 기업은 가입 메일 도메인)을 비교한다. 상세는 `following`, `offered`를 더한다. PATCH 필드는 `displayName`, `avatarKey`, `headline`, `jobCategory`, `tenureYears`, `careerStatus`, `openToOffers`, `intro`, `careers[{company, role, startedOn, endedOn, description}]`, `skills[]`, `resumeSourceId`(본인 source), `contact`다. 서버가 관리하는 개수 필드를 넣으면 400 "server-managed field"다. 프로필이 없으면 404다.

별도 `/offers` 리소스는 없다.

### 4.4 소셜

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `GET /posts` | `category`(`work\|dev\|daily\|career\|talk\|coffeechat\|marketing`), `q`, `sort`, `period`, page | page Post |
| `POST /posts` 🔑 | `category*`, `title*`(1–100), `body*`(1–5000), `imageKeys[≤4]` | 201 Post |
| `GET /posts/{id}` | – | Post |
| `GET /posts/{id}/comments` | page | page |
| `POST /posts/{id}/comments` 🔑 | `body*`(1–1000), `parentId` | 201 |

`Post`: `{id, author:{id, displayName}, category, title, body, imageUrls[], commentCount, viewCount, saved, createdAt}`. `saved`는 읽는 사용자가 이 글을 저장했는지(bool)다. 상세, 목록, 검색, `me/*` 글 목록, 작성 응답에 모두 들어가며 비로그인은 false다.

### 4.5 이미지 (core)

`POST /uploads/images` 🔑 multipart `file*`(jpeg, png, webp, heic, ≤10MiB) → 201 `{key, url}`

`GET /uploads/images/{key}`는 공개다. DB에는 key만 저장한다.

### 4.6 회사

사업자 확인은 국세청 진위확인과 상태조회를 서버에서 호출한다.

| 메서드·경로 | 요청 | 응답 |
|---|---|---|
| `POST /companies/verify` 🔑 | `bNo*`(10자리), `startDt*`(`YYYYMMDD`), `pNm*`, `bNm*` | 201 Company. 호출한 사람이 관리자. 불일치·휴업·폐업은 422 `BUSINESS_NOT_VERIFIED`(`details.reason`: `MISMATCH\|SUSPENDED\|CLOSED`). 이미 있으면 409 `COMPANY_EXISTS`. 기업 계정이 아니면 403 |
| `GET /companies/me` | – | `{id, bNo, name, plan, verifiedAt, role, seats:{used, limit}}` |
| `PATCH /companies/me` | `logoKey`, `industry`, `website`, `intro`, `representativeName` | 200 |
| `GET /companies/me/members` | – | `[{userId, email, role, joinedAt}]` |
| `POST /companies/me/invites` 🔑 관리자 | `email*` | 201. 자리 한도는 PRO 2, ULTRA 5, 그 밖(BASIC과 null 포함)은 0. 관리자는 수에 넣지 않는다. 넘으면 403 `SEAT_LIMIT` |
| `GET /companies/me/invites` | – | 멤버도 본다. 초대 목록 |
| `POST /companies/me/invites/{id}/resend` 🔑 관리자 | – | 토큰 갱신. 60초 안이면 429. 메일 실패 502, 옛 토큰 유지(#267) |
| `DELETE /companies/me/invites/{id}` 관리자 | – | 204. 수락 전 초대를 지운다. 없거나 수락했거나 다른 회사 초대면 404. 관리자가 아니면 403 |
| `GET /companies/invites/{token}` | – | 공개. 만료 초대 미리보기 `{reason, companyName, inviterName, expiresAt}` |
| `POST /companies/invites/{token}/accept` 🔑 | – | 204. 기업 계정만. 이미 다른 회사면 409 |
| `DELETE /companies/me/members/{userId}` 🔑 관리자 | – | 204 |
| `PATCH /companies/me/members/{userId}` 🔑 관리자 | `role*`(`ADMIN`) | 204. 관리자는 한 명 |

재직 중인 회사를 이메일로 확인하는 경로는 없다.

### 4.7 기업 대화

- `POST /conversations`에 `audience:'EMPLOYER'`, `postingId`, `applicationId`. 목록은 `GET /conversations?audience=EMPLOYER`.
- 대화는 회사 소유다. 같은 회사 담당자가 함께 본다.
- Ultra PDF는 `POST /conversations/{id}/attachments`. 그 대화에만 붙고, 대화를 지우면 함께 지운다.
- 사업자 확인 전이면 403 `BUSINESS_NOT_VERIFIED`.
- 공고 초안은 메시지 안의 `posting-draft` 펜스다. 담당자가 고친 뒤 `POST /postings`로 등록한다.

## 5. DB

스키마는 push-be `db/migrations/0001_init.sql`부터 `0060_bot_outcome.sql`까지다. 라우트가 이 컬럼을 읽는다. 배포 절차는 이 문서가 적지 않는다. `0001`–`0046`은 이전 버전과 같다.

| 파일 | 요지 |
|---|---|
| `0047_ai_usage_reservation_gen.sql` | `ai_usage.reservation_gen`. 기본 1 |
| `0048_documents_purge_index_fit_cache_fk.sql` | 보관 서류 부분 인덱스, `posting_fit_cache` FK CASCADE |
| `0049_user_consent_history.sql` | 약관 버전 교체 전 동의 행 |
| `0050_application_applicant_snapshot.sql` | `applications.applicant_snapshot jsonb`, 기존 행 NULL |
| `0051_conversation_list_ai_jobs.sql` | 대화 목록용 `ai_jobs` 부분 인덱스. API 필드 변경 없음(#272) |
| `0052_bots.sql` | `bots`, `bot_read_markers`, `conversations.bot_id`. 기존 대화 UPDATE 없음 |
| `0053_bot_identity.sql` | `bots.color`(11가지 검사), 생성된 `bots.company_key`와 사용자별 유일 인덱스, 대화의 `bot_id` 유일 인덱스와 `ON DELETE CASCADE`, `workspace_files.conversation_id`와 `notifications.conversation_id`의 연쇄 키. 중복 봇은 소프트 삭제하고 봇 뒤의 대화는 떼어 낸다 |
| `0054_bot_state.sql` | 상태 인덱스와 뷰 `bot_state_v`(마지막 메시지, 열린 카드, 진행 단계, 순번, 마지막 활동, 읽지 않음). 이전 채팅 작업 기록에서 메시지 본문을 지우고 id만 남긴다 |
| `0055_job_end_event.sql` | 종료 이벤트 없이 끝난 채팅 작업에 이벤트를 쓰는 트리거 `ai_jobs_end_event`, 함수 `chat_run_resumable` |
| `0056_materials.sql` | `sources.created_by_bot_id`, `documents.created_by_bot_id`, `user_links.last_checked_at`, `last_check_ok`, 첨부 GIN 인덱스. 링크 종류는 그대로 |
| `0057_thread_erase_checkpoints.sql` | 대화가 지워질 때 같은 트랜잭션에서 모델 체크포인트를 지우는 트리거 |
| `0058_bot_site_grants.sql` | `bot_site_grants(bot_id, host)`. 봇을 지우면 연쇄로 지운다 |
| `0059_approval_asks_again.sql` | 수명이 있는 도구 카드만 다시 요청할 수 있다는 규칙(`approval_expires`)을 한 곳에 둔다 |
| `0060_bot_outcome.sql` | `bot_state_v`에 `outcome_kind`, `outcome_at` 두 컬럼을 더한다(인덱스 없음). 답 없이 만료된 카드와 실패한 채팅 작업을 목록 행이 따로 그리게 한다 |
| `0061_post_saves.sql` | `post_saves(user_id, post_id)`와 목록 인덱스. 사용자와 글을 지우면 연쇄로 지운다. 되돌리기는 `DROP TABLE post_saves` |
| `0062_open_postings_index.sql` | 열린 공고만 담는 부분 인덱스. `GET /postings`의 총계와 facets, `GET /search/trending`이 쓴다 |
| `0063_calendar_posting_deadline.sql` | `calendar_events.posting_id`와 (사용자, 공고) 부분 유일 인덱스. 북마크·지원이 마감 일정을 넣는 근거다 |
| `0064_calendar_deadline_backfill.sql` | 기존 북마크·지원의 마감 일정을 멱등하게 채운다. 2026-11-17에 staging에만 적용했다 |
| `0083_personal_company_verification.sql` | `contact_email_codes.purpose`(`CONTACT\|COMPANY`, 기본 `CONTACT`)와 `(user_id, purpose, sent_at)` 인덱스, `personal_company_verifications(user_id PK, email UNIQUE, email_domain, verified_at, expires_at)`. 회사 id는 저장하지 않는다. 코드 배포 전에 직접 적용해야 한다 |

적용 메모(2026-11-11): `0053`–`0064`은 develop에 머지됐을 뿐 어느 환경에도 적용했다고 적지 않는다. 적용은 `Migrate database` 워크플로를 소유자가 돌릴 때다. `0047`–`0052`는 staging에 적용됐고 prod에는 아직 없다는 운영 메모가 있다. 이 저장소와 GitHub PR 본문만으로는 Neon 적용 로그를 확인하지 못했다(#269 머지 시점 본문은 staging·prod 모두 미적용). 적용 완료를 배포 절차처럼 단정하지 않는다.

## 6. 남은 차이

- 서버는 프로필 저장 확인 같은 확인 게이트를 보내지 않는다. 프로필은 묻지 않고 저장하고, 앱이 바뀐 필드를 보여 주며 `되돌리기`(`POST /me/profile/changes/{id}/undo`)를 둔다. 지원·제안 수락·지원자 단계 변경, 글·제안·팔로우 같은 밖으로 나가는 쓰기는 그대로 승인을 묻는다. 기업 대화는 "바로 실행"이 없다. 공고 게시 · 마감 · 게시한 공고 수정 · 제안 · 회사 글도 승인 카드가 있어야 core가 받는다(`internal-auth.ts` `APPROVAL_ROUTES`).
- 개인 최근 검색 목록과 모두 지우기가 없다. 많이 찾는 검색어는 `GET /search/trending`이다.
- "이번 주 많이 본 공고" 경로가 없다. `sort=popular`는 전체 기간 조회수다.
- 서류 보관은 `POST /documents/{id}/restore`, 내 링크는 `POST /me/links/{id}/restore`로 되돌린다. 경력 근거(source) 삭제는 되돌리는 경로가 없고, 근거가 참조하면 409다.
- 별도 `/offers` 리소스는 없다. 허브 제안은 4.3이다.
- 플랜을 내리는 전용 경로가 없다. 포털은 사용자 Stripe 고객 id만 연다.
- `GET /billing`에 `usagePercent` 필드는 없다. 퍼센트는 `spentMicroCredits / monthlyMicroCredits`이고, 다시 채움은 UTC 월 지급이며 날짜는 `creditsRefillAt`이다.
