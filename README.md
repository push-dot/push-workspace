# push-workspace

Push의 저장소 다섯 개를 한곳에서 묶는 슈퍼프로젝트예요.

Push는 구직자가 공고를 읽고 서류를 쓰고 지원하는 일, 채용 담당자가 공고를 만들고 지원자를 검토하는 일을 AI 대화로 처리하는 서비스예요. 이 저장소는 제품 코드를 직접 담지 않아요. 앱과 API 저장소를 서브모듈로 고정하고, 제품 설계 문서와 로컬 실행 명령, 자체 호스팅 구성, 저장소 사이 계약 검사를 함께 둬요.

## 구성

| 저장소 | 역할 | 브랜치 |
| --- | --- | --- |
| [push-be](https://github.com/push-dot/push-be) | `/api/v1` API예요. Cloudflare Worker 게이트웨이·코어와 VPS의 Python AI 서비스, SMS 중계를 담아요. | `develop` 기본, `main` 릴리스 |
| [push-bot](https://github.com/push-dot/push-bot) | Push Bot을 따로 떼어 낸 iPhone 앱이에요. Bun과 Exact로 만들어요. | `develop` 기본, `main` 릴리스 |
| [push-fe](https://github.com/push-dot/push-fe) | 웹·모바일 pnpm 워크스페이스예요. 공용 패키지와 앱 두 개의 실행 설정을 담아요. | `develop` 기본, `main` 릴리스 |
| [fo-mobile](https://github.com/push-dot/fo-mobile) | Push 모바일 앱이에요. push-fe의 `apps/fo-mobile`에 중첩 서브모듈로 들어가요. | `develop` 기본, `main` 릴리스 |
| [fo-web](https://github.com/push-dot/fo-web) | 개인·기업 웹 앱이에요. push-fe의 `apps/fo-web`에 중첩 서브모듈로 들어가요. | `develop` 기본, `main` 릴리스 |

다섯 저장소 모두 `develop`이 기본 브랜치고 `main`이 릴리스 브랜치예요. `.gitmodules`와 각 저장소의 원격 브랜치에서 확인했어요.

```text
push-workspace
├─ push-be                 API, 워커, AI 서비스
├─ push-bot                Push Bot iPhone 앱
└─ push-fe                 웹·모바일 워크스페이스
   ├─ apps/fo-mobile       모바일 앱
   └─ apps/fo-web          웹 앱
```

세 서브모듈은 모두 `develop`을 따라가요. 이 저장소가 핀한 커밋은 각 저장소 `develop`보다 뒤일 수 있어요. 동작의 기준은 각 저장소 `develop`이에요.

## 전체 아키텍처

```mermaid
flowchart LR
  subgraph CLIENT["클라이언트"]
    MOBILE["fo-mobile<br/>iOS · Android<br/>Expo · React Native"]
    WEB["fo-web<br/>개인 · 기업 웹<br/>Vite · React"]
    BOT["push-bot<br/>iPhone 앱<br/>Exact · Rust"]
    API["@push/api-client<br/>ky · SSE 파서"]
  end

  subgraph CF["Cloudflare"]
    FWW["fo-web Worker<br/>정적 자산 · 공고 상세"]
    GW["services/gateway<br/>공개 API · 인증 · SSE"]
    CORE["services/core-api<br/>계정 · 채용 · 결제 · 자료"]
  end

  subgraph VPS["Hostinger VPS · Docker"]
    DISP["dispatcher<br/>작업 분배"]
    AIB["push-bot<br/>FastAPI · LangGraph"]
    AIA["push-agent<br/>FastAPI · LangGraph"]
    SMS["sms-api<br/>SMS 중계"]
    REDIS[("Redis 8.12<br/>Streams · 캐시")]
    VOL[("VPS 볼륨 /data<br/>소스 · 이력서 파일")]
  end

  subgraph DATA["데이터 · 계약"]
    PG[("Neon Postgres 16<br/>pgvector · 업로드 이미지")]
    CONTR["packages/contracts<br/>OpenAPI · A2UI"]
    R2[("오브젝트 스토리지 R2<br/>아직 미사용")]
  end

  subgraph EXT["외부"]
    OR["OpenRouter<br/>관리형 LLM"]
    BYOK["Anthropic<br/>BYOK 프로젝트 키"]
    SENS["Naver SENS"]
    GH["GitHub App"]
    STORE["App Store · Google Play<br/>StoreKit · Play Billing"]
    TOSS["토스페이먼츠"]
    EXPO["Expo Push<br/>APNs · FCM"]
    RESEND["Resend"]
  end

  MOBILE --> API
  WEB --> API
  API -->|"/api/v1"| GW
  WEB -->|"정적 자산 · 공고 상세"| FWW
  FWW -->|"/api/v1"| GW
  BOT -->|"/api/v1"| GW

  GW -->|"CORE 서비스 바인딩"| CORE
  GW -->|"AI_ORIGIN · HTTPS"| AIB
  GW -->|"AGENT_ORIGIN · HTTPS"| AIA
  GW --> PG
  CORE --> PG

  CORE -->|"작업 kick"| DISP
  DISP --> REDIS
  AIB --> REDIS
  AIA --> REDIS
  AIB --> PG
  AIA --> PG
  AIB -->|"HMAC 서명"| GW
  AIA -->|"HMAC 서명"| GW
  AIB --> VOL
  AIA --> VOL

  CORE -->|"문자 발송"| SMS
  SMS --> SENS
  CORE -->|"설치 토큰 · 워크플로"| GH
  CORE -->|"영수증 검증"| STORE
  MOBILE -->|"인앱 결제"| STORE
  BOT -->|"StoreKit"| STORE
  WEB -->|"결제창"| TOSS
  CORE -->|"결제 승인"| TOSS
  CORE -->|"푸시"| EXPO
  CORE -->|"메일"| RESEND
  AIB -->|"관리형 LLM"| OR
  AIA --> OR
  GH -->|"push-project 실행"| BYOK
  CONTR -.->|"타입 · 스키마"| API
  CONTR -.->|"스펙 검증"| GW
  R2 -.->|"전환 예정"| CORE
  R2 -.->|"전환 예정"| AIB
```

모든 클라이언트는 게이트웨이의 `/api/v1` 하나로 들어와요. 게이트웨이는 인증·SSE·일부 읽기를 직접 처리하고, CRUD는 CORE 서비스 바인딩으로 core-api에, AI 대화는 HTTPS로 VPS의 push-bot·push-agent에 넘겨요. core-api는 Neon Postgres에 쓰고, AI 작업은 디스패처를 거쳐 Redis Streams에 넣어 push-bot·push-agent 워커가 처리해요. AI 서비스는 core-api 공개 주소가 없어서 게이트웨이에 HMAC 서명 요청으로만 돌아와요. 문자는 core-api가 VPS sms-api를 거쳐 SENS로 보내고, 결제·GitHub·푸시·메일은 core-api가 각 공급자와 직접 통신해요.

## 기술 스택

| 레이어 | 언어 | 프레임워크 · 런타임 | 버전 |
| --- | --- | --- | --- |
| 모바일 (`fo-mobile`) | TypeScript | Expo, React Native, Expo Router | TypeScript ~6.0.3, Expo ~58.0.16, React Native 0.88.0, React 19.3.0 |
| 웹 (`fo-web`) | TypeScript | React, Vite, React Router, Cloudflare Workers | TypeScript ~5.8.3, React ^19.1.0, Vite ^6.3.5, Wrangler 4.158.0 |
| Push Bot (`push-bot`) | Rust | Exact, Bun | Bun 1.4.2, Rust는 Exact 고정 툴체인 |
| API (`services/gateway`, `services/core-api`) | TypeScript | Cloudflare Workers, Wrangler, Neon serverless | TypeScript 7.0.2, Wrangler 4.165.0, @neondatabase/serverless 1.2.1, Node 22 |
| AI (`services/ai`) | Python | FastAPI, LangGraph, uvicorn | Python 3.12 이상 (이미지 3.15.2), FastAPI >=0.165.0, LangGraph >=1.2.25,<2, uvicorn >=0.55.0, uv 0.13.5 |
| DB | SQL | PostgreSQL + pgvector, Redis | PostgreSQL 16, Redis 8.12.0 |
| 인프라 | — | Cloudflare Workers, Neon, Docker, Traefik | Traefik v3.8.0, Caddy 2 (자체 호스팅) |
| CI | — | GitHub Actions, pnpm, uv, Bun | Node 22, pnpm 11.0.4, Bun 1.4.2 |

버전은 각 저장소의 `package.json`, `pyproject.toml`, CI 워크플로, `compose.yaml`, `Dockerfile`에서 확인했어요.

## 클론과 동기화

서브모듈과 그 안의 중첩 서브모듈까지 함께 받아요.

```sh
git clone --recurse-submodules https://github.com/push-dot/push-workspace.git
cd push-workspace
git submodule update --init --recursive
```

이미 받은 저장소에서 서브모듈을 채우거나 핀을 맞출 때도 같은 명령을 써요.

```sh
git submodule update --init --recursive    # 핀한 커밋으로 맞춤
git submodule update --remote --recursive  # 각 저장소 develop 끝으로 올림
```

`--remote`는 작업 트리의 핀을 바꿔요. 올린 뒤에는 gitlink를 커밋해야 해요.

## 개발 흐름

각 저장소의 기본 브랜치는 `develop`이에요. 작업 브랜치는 `develop`에서 만들고 PR도 `develop`으로 열어요. 이 저장소도 같고, PR 브랜치는 `docs/readme`처럼 `category/short-kebab` 형태, 제목은 `docs(readme): rewrite README`처럼 `category(scope): 소문자 시작` 형태여야 해요. `.github/workflows/policy.yml`이 이 규칙과 `make legal-check`, `make contract-check`를 검사해요.

앱 코드 변경은 앱 저장소에서 시작해요. `fo-mobile`·`fo-web` PR을 머지하면 `push-fe`가 Dependabot PR로 앱 gitlink를 올리고, 그 PR이 머지되면 이 저장소가 `push-fe` gitlink를 올려요. `push-be`·`push-bot`은 각 저장소 PR을 머지한 뒤 이 저장소에서 핀을 올려요.

```sh
git submodule update --remote push-be push-fe push-bot
git add push-be push-fe push-bot
git commit -m "chore(workspace): bump submodules"
```

## 이 저장소에 있는 것

- `docs/` — 제품 설계 문서예요. `PRD.md`, `feature-map.md`, `feature-spec.md`, `api-spec.md`, `tech-stack.md`, `security.md`가 있어요.
- `Makefile` — 서브모듈의 설치·실행·테스트 명령을 묶었어요. `make setup`, `make web`, `make api`, `make test`처럼 불러요.
- `compose.yml`, `deploy/Caddyfile` — Postgres(pgvector 16), Push AI 서비스, Caddy를 묶은 자체 호스팅 구성이에요.
- `tools/contract-check/` — push-fe api-client 타입과 push-be OpenAPI 타입이 어긋나는지 확인해요. `make contract-check`로 실행해요.

## 관련 링크

- [제품 문서](https://github.com/push-dot/push-workspace/tree/develop/docs)
- [서비스 웹](https://push.devcyjoon.tech)
- [push-fe](https://github.com/push-dot/push-fe) · [push-be](https://github.com/push-dot/push-be) · [push-bot](https://github.com/push-dot/push-bot) · [fo-mobile](https://github.com/push-dot/fo-mobile) · [fo-web](https://github.com/push-dot/fo-web)
