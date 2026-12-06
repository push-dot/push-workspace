# push-workspace

Push의 저장소 다섯 개를 한곳에서 묶는 슈퍼프로젝트예요.

Push는 구직자가 공고를 읽고 서류를 쓰고 지원하는 일, 채용 담당자가 공고를 만들고 지원자를 검토하는 일을 AI 대화로 처리하는 서비스예요. 이 저장소는 제품 코드를 직접 담지 않아요. 앱과 API 저장소를 서브모듈로 고정하고, 제품 설계 문서와 로컬 실행 명령, 자체 호스팅 구성, 저장소 사이 계약 검사를 함께 둬요.

## 구성

| 저장소 | 역할 |
| --- | --- |
| [push-fe](https://github.com/push-dot/push-fe) | 웹·모바일 pnpm 워크스페이스예요. 공용 패키지와 앱 두 개의 실행 설정을 담아요. |
| [push-be](https://github.com/push-dot/push-be) | `/api/v1` API예요. Cloudflare Worker 게이트웨이·코어와 VPS의 Python AI 서비스를 담아요. |
| [push-bot](https://github.com/push-dot/push-bot) | Push Bot을 따로 떼어 낸 iPhone 앱이에요. Bun과 Exact로 만들어요. |
| [fo-mobile](https://github.com/push-dot/fo-mobile) | Push 모바일 앱이에요. push-fe의 `apps/fo-mobile`에 중첩 서브모듈로 들어가요. |
| [fo-web](https://github.com/push-dot/fo-web) | 개인·기업 웹 앱이에요. push-fe의 `apps/fo-web`에 중첩 서브모듈로 들어가요. |

```text
push-workspace
├─ push-be                 API, 워커, AI 서비스
├─ push-bot                Push Bot iPhone 앱
└─ push-fe                 웹·모바일 워크스페이스
   ├─ apps/fo-mobile       모바일 앱
   └─ apps/fo-web          웹 앱
```

세 서브모듈은 모두 `develop`을 따라가요. 이 저장소가 핀한 커밋은 각 저장소 `develop`보다 뒤일 수 있어요. 동작의 기준은 각 저장소 `develop`이에요.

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
