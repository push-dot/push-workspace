# A2UI 전환 결정 기록

> 상태: 2026-11-23 완료. 봇 카드를 A2UI 화면(surface)으로 보내도록 바꾼 작업에서 내린 결정과 근거를 남긴다. 계약은 [api-spec.md](api-spec.md) 3.3·3.17, 화면과 동작은 [feature-spec.md](feature-spec.md) 2·13.1·15.5·15.7·15.8을 따른다.

## 결과

| 저장소 | PR | 머지 |
| --- | --- | --- |
| push-be | [#385](https://github.com/push-dot/push-be/pull/385) feat(chat): send Bot cards as A2UI surfaces | 2026-11-23 18:44 UTC |
| fo-mobile | [#162](https://github.com/push-dot/fo-mobile/pull/162) | 2026-11-23 18:44 UTC |
| fo-web | [#44](https://github.com/push-dot/fo-web/pull/44) | 2026-11-23 18:44 UTC |
| push-fe | [#313](https://github.com/push-dot/push-fe/pull/313) feat(api-client): read bot cards as a2ui surfaces | 2026-11-23 18:49 UTC |

## 핵심 결정

### 프로토콜 버전

- iOS와 웹은 A2UI 1.0, Android는 v0.9.1을 쓴다. 서버는 요청 헤더 `A2UI-Version`을 보고 버전을 고른다.
- 이유: Android 렌더러 1.0.0-alpha02가 v0.9.1만 읽는다.
- 서버는 버전마다 픽스처 23개를 둔다. contract-check가 두 세트를 모두 검사한다.

### 공유 계약

- 프론트엔드 계약 타입, `answerBody` 헬퍼, 픽스처는 push-fe `api-client`에 둔다. 두 앱이 옮기기 전에 같은 모양을 써야 해서다.
- `make contract-check STRICT=1`: 27개 일치, 드리프트 0, 픽스처 46개 동일.

### 머지 순서

1. push-be는 검증이 끝나도 앱 PR이 준비될 때까지 머지를 미뤘다. develop에 머지하면 staging에 배포되는데, 앱이 없으면 staging 앱이 카드를 그리지 못한다.
2. 처음에는 mobile을 먼저 머지하려 했다. 이 계획은 버렸다.
3. fo-mobile, fo-web, push-fe는 셋 다 검증된 뒤 연달아 머지했다. 앱 하나만 먼저 머지하면 그 앱의 develop CI가 깨진다. 앱 CI는 push-fe develop 기준으로 설치하는데, 그 lockfile에 새 의존성이 없다(`ERR_PNPM_OUTDATED_LOCKFILE`). push-fe도 두 앱이 모두 옮겨 가기 전까지 초록이 될 수 없다.
4. 앱 PR마다 push-fe 보조 브랜치를 따로 만들었다. mobile은 `feat/a2ui-surfaces`, web은 `feat/a2ui-surfaces-web`이다. 앱 CI는 다른 앱을 고정 커밋으로 설치하므로, lockfile이 "새 앱 + 다른 앱의 이전 버전"과 맞아야 한다.

### PR 범위

- fo-mobile과 fo-web PR은 깨끗한 워크트리에서 만들었다. 공유 체크아웃에는 A2UI와 상관없는 작업과 EAS 설정이 섞여 있었다.
- EAS 설정은 머지 권한 범위(A2UI 작업만)에 없어서 머지 직전 단계에서 멈췄다.

### 검증 방식

- 초록 CI를 합격 판정으로 보지 않았다. PR마다 작성자가 아닌 검증 에이전트 두 개를 따로 돌렸다.
  - gates + diff 감사: CI 명령을 캐시 없이 다시 실행하고 변이 테스트를 돌린다.
  - 실행 lane: push-be는 실제 gateway로 프레임 흐름을, mobile은 iOS·Android 기기를, web은 headless 브라우저를 확인한다.
- 테스트만 바뀐 패치는 이전 판정을 이어받는다. push-be 3fbbec3은 7a8c2e7에 Postgres 테스트 파일 하나(49줄)만 더해서 다시 검증하지 않았다.

## 검증에서 나온 문제와 처리

| 영역 | 문제 | 처리 |
| --- | --- | --- |
| push-be | 픽스처 테스트가 기대값을 스스로 덮어써서 낡은 픽스처를 잡지 못함 | 낡으면 실패하도록 수정. 검증자가 바이트를 바꾸고 파일을 지워 실패를 확인 |
| push-be | 수정 라운드 뒤 카드 재생(replay) 쿼리를 Postgres로 도는 테스트가 없어짐 | answered·multi-answered·expired·pending 재생 테스트 추가(`test_bot_transcript_pg.py`) |
| mobile | iOS에서 답한 카드 위로 행이 겹쳐 그려짐 | 원인은 높이 계산이 아니라 Host 안 safe area가 내용을 47pt 밀어낸 것. 화면 view에 `ignoresSafeArea` 적용 |
| mobile | gates 검증 FAIL: `.turbo/*.log` 커밋, 실패할 수 없는 가드 테스트(변이 20개 중 9개 생존) | 로그 제거, 가드 테스트 수정 |
| web | `inert`가 답하지 않은 화면을 접근성 트리에서 빼서 fit·upgrade·retry 버튼에 닿을 수 없음 | 머지 전에 고치기로 함 |
| web | 보내기가 성공하기 전에 입력한 답이 카드를 닫음, prototype 이름 id가 `PushChoice`를 망가뜨림, 모르는 prop 하나에 strict 스키마가 카드를 비움 | 머지 전에 고치기로 함 |
| web | 리터럴 텍스트·이미지 URL 테스트 없음, diff·할 일 표시에 스크린 리더 텍스트 없음 | 머지 전에 고치기로 함 |

## 남은 한계

- 모델 키가 없어서 실제 그래프의 approval, plan, diff, fit, result 카드는 실행 lane에서 끝까지 확인하지 못했다.
- 상태 표의 게이트 제목 세 개가 `graph.py`와 다르다. 이번 작업에서는 고치지 않았다.

> 기록은 2026-11-23 17:47 UTC, web 수정 라운드를 정한 시점에서 끝난다. 그 수정이 들어간 커밋은 fo-web #44에서 확인한다.
