# Push 기술 스택

- 버전: 2.0
- 작성일: 2026-10-20
- 개정 메모: 2026-12-01. 결제(토스페이먼츠), 메일(Resend), 문자(Naver SENS)를 코드에 맞췄다. 인프라 맵을 연결했다. 이전: 2026-11-13, push-be `dd505bb`, push-fe `866b3f6`.
- 상태: 기존 스택은 각 저장소의 설정 파일 기준이다. 모바일은 2026-10-18 npm 최신판 기준이다.
- 관련 문서: [PRD.md](PRD.md), [api-spec.md](api-spec.md), [infra-map.json](infra-map.json)(노드와 연결)

## 1. 저장소

세 저장소는 서브모듈로 연결하고 커밋을 고정해서 관리한다.

```
push-workspace           문서, 루트 Makefile, compose.yml, deploy/
├─ push-fe               pnpm 11 + turbo 모노레포
│  ├─ apps/fo-web        🆕 기업·구직자 웹 (상세 페이지는 앱 WebView에도 사용)
│  ├─ apps/fo-mobile     🆕 iOS·Android 앱 (Expo)
│  └─ packages/
│     ├─ design-system   vanilla-extract + Mantine (웹·데스크톱)
│     └─ api-client      🆕 ky 기반 타입·엔드포인트·SSE 파서 (웹·RN 공용)
│  (데스크톱 앱은 [push-desktop](https://github.com/push-dot/push-desktop). 이 워크스페이스 서브모듈이 아니다)
└─ push-be               서비스 모노레포 (npm workspaces + Python)
   ├─ services/gateway   TS Worker `push-be`
   ├─ services/core-api  TS Worker `push-be-core`
   ├─ services/ai        Hostinger VPS의 FastAPI 프로세스 (LangGraph, 큐 워커)
   ├─ packages/contracts FastAPI OpenAPI → TS 타입
   ├─ db/migrations      SQL `0001`–`0052`
   └─ infra              로컬 docker compose
```

## 2. 클라이언트

### 2.1 공통
| 영역 | 선택 |
|---|---|
| 언어 | TypeScript |
| 서버 상태 | TanStack Query 5 |
| 클라이언트 상태 | zustand 5 |
| i18n | i18next (ko, en), Locize(선택). 일본어·베트남어는 두지 않는다 |
| 모니터링 | Sentry |

### 2.2 데스크톱 (fo-desktop)
| 영역 | 선택 |
|---|---|
| 셸 | Tauri 2 (deep-link, opener 플러그인), macOS DMG·Windows NSIS |
| UI | React 19, Vite 6, react-router 7, Mantine 8, vanilla-extract, `@push/design-system` |
| 에디터 | TipTap 3 |
| HTTP | ky (Bearer, 401이면 refresh를 한 번만 시도) |
| 구조 | FSD v2.1 (`app / pages / features / shared`) |
| 테스트 | Vitest, Playwright(웹 e2e), WebdriverIO(Tauri e2e) |

### 2.3 모바일 (fo-mobile) 🆕
| 영역 | 선택 |
|---|---|
| 런타임 | Expo SDK 58, React Native 0.88, dev build (`expo run:ios\|android`) |
| 내비게이션 | Expo Router 58: `expo-router/native-tabs`(NativeTabs), Stack(`headerLargeTitle`, `Stack.SearchBar`, `Stack.Toolbar`) |
| 네이티브 UI | `@expo/ui` 58: `swift-ui`(TextField, Picker, Button + `glassEffect`), `jetpack-compose`(TextField, FilterChip, Bottom Sheet) |
| 글래스 | `expo-glass-effect` |
| 마스코트 | `react-native-svg` (봇 마스코트 다섯 상태) |
| WebView | `react-native-webview` 14 (fo-web 상세 전용) |
| 저장 | `expo-secure-store` (토큰) |
| 푸시 알림 | `expo-notifications` (APNs, FCM), 딥링크로 화면 이동 |
| 인증 | `expo-web-browser` (`openAuthSessionAsync`), `expo-crypto` (PKCE). iOS Apple 로그인은 네이티브(`expo-apple-authentication`). Android 앱에는 Apple 버튼이 없다. 웹 Apple 로그인은 fo-web이 처리한다 |
| 파일·이미지 | `expo-document-picker`, `expo-image-picker`, `expo-image` |
| 한글 검색 | `es-hangul` 2.4 (토스). 초성(`getChoseong`), 자모(`disassemble`), 영타 변환(`convertQwertyToHangul`) |
| 스트리밍 | `expo/fetch` (`ReadableStream`) |
| 플랫폼 분기 | `{name}.ios.tsx` / `{name}.android.tsx` |
| 글꼴 | Noto Sans KR. 웨이트 400–800은 `NotoSansKR-Regular|Medium|SemiBold|Bold|ExtraBold`(`apps/fo-mobile/src/theme/fonts.ts`). 문서 기준 패밀리는 Noto Sans KR이다. `packages/design-system/tokens/push-app.json`의 `fontFamily`는 Pretendard가 앞에 있으나, 실제 패밀리는 `design-system.json`의 Noto Sans KR이다 |

### 2.4 디자인 시스템 (모바일) 🆕
기준은 Claude Design "Push 디자인 시스템" 아티팩트다. 자세한 내용은 [feature-spec.md](feature-spec.md) 13장에 있다.

| 영역 | 내용 |
|---|---|
| 문구 | "~요" 존댓말, 버튼은 결과를 말하는 동사, 숫자 우선 |
| 토큰 | 색 22개(라이트·다크), 글자 h1–c2, 간격 6단계, 모서리 6단계, 그림자 2개 |
| 컴포넌트 | 15개. 기본 10개(버튼, 글래스 버튼, 칩, 배지, 세그먼트, 스위치, 입력창, 설정 그룹, 바텀 시트, 공고 카드), 에이전트 5개(빠른 시작 알약, 입력창, 작업 상태 줄, 도구 줄, 승인 패널) |
| 상태 화면 | 로딩은 움직이지 않는 회색 스켈레톤(시머 없음). 큰 글씨(Dynamic Type)에서는 버튼과 칩도 함께 커진다 |
| 아이콘 | 선 아이콘 38개, 3D 아이콘 13개(SVG 자리 표시). 최종 3D 렌더는 아직 없다 |
| 로고 | 마스코트 로고와 "Push." 워드마크로 확정 |

### 2.5 fo-web 🆕
Vite, React 19, react-router, TanStack Query, `@push/design-system`을 쓴다. 본문 글꼴은 Noto Sans KR 토큰(`packages/design-system/src/tokens.ts`)이다. 데스크톱(5173)과 겹치지 않게 포트 5174를 쓰고, 에뮬레이터에서 접속할 수 있게 `host: true`로 띄운다. 앱 WebView 페이지와 개인·기업 웹을 함께 서빙한다. 웹 로그인은 개인 OAuth(Google · Apple · GitHub) · 휴대폰 번호와 기업 이메일 · Google을 직접 처리한다(WebView는 토큰 주입). 기업 결제는 토스페이먼츠 결제창으로 연다(`VITE_TOSS_CLIENT_KEY`).

## 3. 백엔드

| 영역 | 선택 |
|---|---|
| API 입구 | gateway: TS Worker. 인증 캐시(최대 5초), 속도 제한, Cache API, 라우팅(`ownerOf`) |
| CRUD | core-api: TS 5.9 Worker, wrangler 4, `@neondatabase/serverless`(HTTP) |
| AI | Python 3.12 이상(이미지·CI 상한 3.15). FastAPI, LangGraph, asyncpg(로컬) / Neon WebSocket(Workers) |
| 채팅 실행 | 운영 큐는 VPS Redis Streams(`q:chat`, `q:chat:priority`, `q:document`, `q:ingest`, `q:notify`). `QUEUE_BACKEND=postgres`일 때만 프로세스 안 채팅 폴러가 `chat_jobs`를 `FOR UPDATE SKIP LOCKED`로 가져간다 |
| 브라우저 | Playwright (SSRF 검증 프록시 경유). VPS AI에서만 실행한다 |
| 문서 | ReportLab(PDF), zip+XML(DOCX), opendataloader-pdf / pypdf(텍스트 추출) |
| RAG | pgvector top-k (evidence 청크) |
| LLM | OpenRouter, OpenAI 호환, 역할별 모델 라우팅. AI는 항상 Push가 제공하는 모델로 돌린다. 플랜별 모델(DeepSeek · Sonnet · Opus · Fable 최신), 추론 강도 `LOW\|MEDIUM\|HIGH\|MAX`(플랜이 정한다), 웹 검색은 OpenRouter `:online`, DeepSeek는 제공사 라우팅으로 미국 호스팅만 |
| 결제 | 토스페이먼츠(fo-web 기업만, 원화). 플랜은 카드 빌링키 정기결제, 크레딧은 팩 일반결제다. 가격은 core-api `TOSS_PRICES`가 정한다. Stripe 기업 경로(`/billing/checkout`, `/billing/topup`)는 서버에 남아 있지만 fo-web은 쓰지 않는다. 개인 카드 결제는 없다 |
| 인앱 결제 | App Store · Google Play 구독과 소모성 상품(개인 결제는 이것만). 서버 검증, App Store Server Notifications V2, Google Play RTDN. 클라이언트 라이브러리는 구현할 때 정한다 |
| 메일 | 기업 이메일 인증 · 비밀번호 재설정 · 담당자 초대, 개인 회원 회사 인증. core-api가 `RESEND_API_KEY`가 있으면 Resend로 보내고, 없으면 Cloudflare `EMAIL` 바인딩으로 보낸다(지금 wrangler에 바인딩은 없다) |
| 문자(SMS) | 개인 휴대폰 번호 인증. Naver Cloud SENS(`SENS_*`). staging은 `PHONE_SMS_MODE=log`로 보내지 않고 로그만 남긴다 |
| 사업자 확인 | 국세청 사업자등록정보 진위확인 및 상태조회 API(공공데이터포털) |
| 테스트 | core·gateway: `node --test`, `tsc --noEmit`. ai: pytest |

## 4. 데이터

| 영역 | 선택 |
|---|---|
| DB | PostgreSQL 16 + pgvector, 🆕 `pg_trgm` (검색용 초성·자모 컬럼은 `es-hangul`로 만든다) |
| 운영 DB | Neon (Direct 호스트, `sslmode=require`). core Worker는 요청마다 Neon 연결 하나(ContextVar). VPS는 asyncpg 풀 |
| 연결 풀(VPS) | `DB_POOL_MIN_SIZE` 기본 0, `DB_POOL_MAX_SIZE` 기본 10, `CHECKPOINTER_POOL_MAX_SIZE` 기본 4. Worker 경로에는 적용되지 않는다 |
| 마이그레이션 | `db/migrations/NNNN_*.sql` (`0001`–`0052`). 운영은 수동 실행(Actions "Migrate database"). 적용 메모는 5장 |
| 파일 | 로컬: 디스크(`./data/sources`). Workers: `sources.content`. 🆕 이미지는 로컬 디스크를 쓰고 배포할 때 R2로 바꾼다. |

## 5. 인프라·배포

| 영역 | 선택 |
|---|---|
| Edge | Cloudflare Workers: `push-be`(gateway), `push-be-core` |
| VPS 🆕 | Hostinger KVM 2 (2 vCPU / 8GB), Docker, Traefik. AI 서비스와 Playwright를 여기서 돌린다. Dokploy 패널은 제거된 구성이다(`infra/vps/README.md`, `infra/vps/compose.yaml` 머리말) |
| AI → Core | AI VPS는 Core API를 Gateway로만 부른다. `push-be-core`는 `workers_dev: false`라 공개 주소가 없으므로 `CORE_ORIGIN`은 Gateway 공개 URL이다. |
| 로컬 | `push-be/infra/docker-compose.yml` (Postgres 5434, ai 8080). gateway와 core는 `wrangler dev`로 띄우고, 🆕 Neon HTTP 프록시가 필요하다. |
| CI/CD | GitHub Actions. push-be 배포 순서: VPS 이미지 → Worker `push-be-core` → Worker `push-be`. 스키마는 수동 워크플로 **Migrate database**. push-fe는 typecheck, lint, test, build. |
| 브랜치 | `develop` 기준 squash merge. 릴리스는 develop → main PR로 한다. |

## 6. 선택 이유

- **디자인 기준**: Claude Design 세션 "Push 채용 앱 모바일 UI 디자인" 캔버스와 "Push 디자인 시스템" 아티팩트. 토스·당근·원티드 느낌 + iOS 글래스, 포인트 색 `#5B4CF0`. 필터는 iOS에서도 바텀 시트다.
- **NativeTabs와 Stack**: 탭 바, 헤더, 검색창, 툴바가 시스템 컴포넌트로 그려진다. iOS 26 글래스를 직접 만들지 않아도 된다.
- **`@expo/ui`**: 입력창과 칩을 SwiftUI와 Compose로 그려서 각 플랫폼 기본 모양을 얻는다.
- **fo-web**: 기업과 구직자가 함께 쓰는 웹이다. 공고 상세와 프로필 상세는 앱 WebView에서도 같은 화면으로 쓴다. 외부 사이트는 WebView로 열지 않는다.
- **v2 CRUD는 core-api(TS)**: 저장소가 이미 AI가 아닌 경로를 TS로 옮기는 중이다.
- **Playwright는 서버에서만**: 휴대폰에서는 브라우저 자동화를 돌릴 수 없다. 사용자가 준 링크와, 사용자가 허용한 페이지(봇별·사이트별 허용, 그 사이트 안에서만)만 읽고 그 사용자 데이터로만 쓴다.
- **AI만 VPS로**: Workers Python 런타임 제약과 Browser Rendering 한도 등 때문에 AI 실행 경로만 VPS에 둔다. 읽기와 CRUD는 Workers에 그대로 둔다.
