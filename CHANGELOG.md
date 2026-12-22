# Changelog

> [Keep a Changelog](https://keepachangelog.com/ko/1.1.0/) 형식을 따르며, **최신 항목이 위**에 온다.
> 분류는 `### Added` / `### Changed` / `### Fixed` 헤더를 사용한다.
> 오래된 이력(6개월 이상)은 `archive/CHANGELOG-<범위>.md`로 분리한다 (현재는 분량이 적어 아카이브 없음).
> (구 `change_notes.md` + `Todo.md`를 2026-08-24 이 파일로 통합 — 원문 무손실)

## Todo

- [ ] (선택) `report:summary` 가 mochawesome JSON 을 보존하도록 설정 보완 (현재 HTML 리포트는 정상)
- [ ] (선택) `Test.allTheThings() T-Shirt` 등 특수문자 slug 상품 케이스 추가
- [ ] (선택) `cy.session` 기반 로그인 캐싱 도입 검토 (P10 — 동작 변경이라 별도 검토)
- [ ] (선택) problem_user / performance_glitch_user 시나리오 스펙 추가

## [2026-12-23]

### Changed
- `teams_card.py`: 4개 저장소가 같은 파일을 쓴다.
  - 「이미 실행 중」 판단에서 테스트가 이미 끝난 실행은 뺐다 — 뒤 잡이 도는 몇십 초 동안 온 새 요청이 결과 카드 없이 건너뛰어지지 않게 한다.
  - 「시작하지 못함」 카드(`not-started` 명령)를 더했다. iOS 저장소에서만 부른다.

## [2026-12-22]

### Added
- **Teams 카드의 「재실행 - 실패만」** — 결과 카드에 실패한 테스트만 다시 돌리는 버튼이 나온다.
  - Teams 요청 · 정기 실행이 실패하면 실패가 든 spec 의 경로를 `failed-tests.json` 으로 모아 아티팩트 `teams-failed-tests`(보관 7일)로 올린다. 만들거나 올리지 못하면 「실패만」 버튼이 빠질 뿐 잡 결과는 그대로다.
  - 버튼을 누르면 확인을 통과한 목록(`failed-items.txt`)만 돌린다 — spec 을 쉼표로 이어 `--spec` 에 넘긴다(spec 단위라 그 안의 통과한 테스트도 함께 돈다). 목록을 쓸 수 없으면 전체를 돌리지 않고 「실패 목록 없음」 카드를 보낸다(카드를 못 보내면 테스트 잡이 실패로 끝난다).
  - 그 밖의 실행(정기 · push · 수동 · 「재실행 - 전체」)의 테스트 명령은 그대로다.
  - 결과 요약과 결과 카드의 「spec N개 중 M개만 결과가 있어요」 확인은 「실패만」이면 전체 7개와 비교하지 않는다. 비교할 폴더를 잡 환경 변수 `TEAMS_CYPRESS_SPECS` 로 옮기고, 「실패만」이면 비워 둔다.
  - 받은 목록은 확인하기 전이라 작업 폴더 밖(`runner.temp`)에 푼다. `duplicate-check` 의 받기 단계는 잡 제한(5분)을 넘지 않게 1분에서 끊는다.
  - `failed-items.txt` · `failed-tests.json` 은 `.gitignore` 에 넣었다 — 커밋되면 정기 · push 실행도 그 목록만 돌기 때문이다.
- **Teams 카드의 「재실행 - 전체」 요청 받기** — 통과가 아닌 결과 카드에 「재실행 - 전체」 버튼을 넣고, 버튼이 보낸 `repository_dispatch` 요청(`mode` · `run_id`)을 받아 전체 테스트를 다시 돌린다.
  - 시작할 때 「재실행 중」 카드를 보내고, 실행 제목(`[Teams] Regression Test - 전체`)과 결과 카드에 재실행 종류를 적는다. 버튼이 있던 카드의 실행이 아직 끝나지 않았어도 그 실행에는 막히지 않는다.
  - `duplicate-check` 의 건너뛰기 기준을 카드 파일이 있는지에서 스크립트의 판단(이미 실행 중 · 실패 목록 없음)으로 바꿨다. 「재실행 중」 카드도 파일이 생기지만 테스트는 돌아야 하기 때문이다.
  - 테스트 잡의 토큰 권한을 `actions: read` · `contents: read` 로 정했다(다른 실행의 실패 목록을 받는 데 필요). 버튼이 보낸 값은 환경 변수로만 받는다.
  - 테스트 실행 명령은 그대로다 — 정기 · push · 수동 실행과 Teams 선택 카드의 실행은 전과 같이 돈다.

### Changed
- **재실행 카드 문구** — 시작 알림을 「재실행 중」에서 「재실행 시작」으로, 그 버튼을 「실행 기록 보기」로 바꿨다(이 카드는 끝난 뒤에도 채팅에 남는다). 결과 카드는 제목에도 재실행 종류를 적고(`… 회귀 테스트 (재실행 - 전체) — 27/27 통과`), 안내 줄에 3일이 지나면 실행되지 않는다고 적는다.
  - `teams_card.py`: 버튼에서 온 값(실행 번호 · mode)은 영문 · 숫자 · `_` · `-` 만 남기고 40자까지만 로그에 찍는다. mode 는 GitHub 식처럼 대소문자를 가리지 않는다. 읽지 못한 파일의 내용은 로그에 찍지 않는다.

## [2026-12-21]

### Changed
- **테스트 잡 이름 `test` → `regression-test`** — Actions 화면에서 웹 2개 · 모바일 4개 워크플로의 두 번째 잡이 같은 이름(`duplicate-check` → `regression-test`)으로 보이게 잡 ID를 바꿨다(사용자 요청). 동작은 같다. 잡 ID·이름을 참조하는 곳(다른 잡의 `needs` · `github.job` · Teams 카드 스크립트 · 브랜치 보호 필수 검사)이 없어 다른 설정은 바꾸지 않는다.
- **중복 확인 잡 이름 `busy` → `duplicate-check`** — Actions 화면에서 이름만 보고도 하는 일을 알 수 있게 잡·단계 ID와 참조(`needs` · 출력 `skip`)를 바꿨다(사용자 요청). 동작은 같다. Teams 흐름은 잡 ID를 쓰지 않아 설정을 바꾸지 않는다. 스크립트 명령 `teams_card.py busy`는 화면에 안 보여 그대로 둔다.

## [2026-12-18]

### Added
- **Teams 결과 알림** — Teams 버튼 실행(`repository_dispatch`)은 항상, 정기 실행은 통과가 아닐 때만 결과 카드를 Teams 그룹 채팅으로 보낸다(통과·실패 개수, 실패한 테스트, 걸린 시간, 리포트·재실행 버튼).
  - 단계 3개 추가: 시작 시각 기록 · 환경 값 모으기 · Teams 결과 알림. 알림이 실패해도 잡 결과는 바뀌지 않는다.
  - `.github/scripts/teams_card.py`: `report_summary.py` 파서로 결과를 읽어 카드를 만든다(표준 라이브러리만).
  - 웹후크 주소는 시크릿 `TEAMS_RESULT_WEBHOOK_URL` 로만 받는다. 시크릿이 없으면 보내지 않는다.
- **같은 테스트 중복 요청 건너뛰기** — 앞 잡 `busy` 가 같은 워크플로의 Teams 실행이 아직 돌고 있는지 보고, 돌고 있으면 이번 요청은 테스트를 돌리지 않고 「이미 실행 중」 카드를 보낸다. 확인이 실패하면 막지 않는다.

## [2026-12-16]

### Added
- **Teams 버튼으로 회귀 테스트 실행** — Teams 채팅방 카드의 버튼(Power Automate)이 보내는 `repository_dispatch` 이벤트 `teams-regression`을 받아 정기 실행과 같은 테스트를 돌린다. 런 제목은 `[Teams] Regression Test`.
  `repository_dispatch` 는 기본 브랜치(main)의 워크플로 파일만 동작한다. 요청자(Teams 사용자) 정보는 이벤트 페이로드에 넣지 않는다.

## [2026-12-15]

### Fixed
- **실행이 중간에 죽으면 리포트 아티팩트가 통째로 비던 문제** — 12-03 · 05 · 06 실패 런은 아티팩트가 0개였다
  (로그: `No files were found with the provided path`). 리포터는 spec 별 결과 JSON 을 숨김 폴더
  `cypress/reports/html/.jsons` 에 쌓고 실행이 끝날 때 HTML 로 합치는데, 두 번째 spec 에서 Cypress 가 죽어 HTML 이 없었고,
  남아 있던 JSON 은 upload-artifact 가 기본으로 숨김 파일을 빼서 올라가지 않았다. 업로드에 `include-hidden-files: true` 추가.

### Added
- **CI 결과 요약(Job Summary)**: 실행 화면 Summary 탭에 전체 · 통과 · 실패 · 건너뜀 · **재시도 후 통과** 수와 실패 사유를 표로 남긴다.
  mochawesome 리포트는 재시도(attempts) 정보를 남기지 않아(`saveAllAttempts: false` 와 별개), `cypress.config.js` 의 `after:spec` 이
  spec 마다 결과와 시도 횟수를 `cypress/reports/summary/*.json` 에 남기고 요약이 이를 읽는다. spec 이 끝날 때마다 쓰므로
  실행이 중간에 죽어도 끝난 spec 결과는 남고, 대상 spec 수와 비교해 "7개 중 N개만 결과" 경고를 띄운다. 이 폴더도 아티팩트에 넣었다.
  같은 스크립트(`.github/scripts/report_summary.py`)를 playwright-saucedemo · cypress-saucedemo · appium_saucelabs · maestro_sauceLabs 4곳에 똑같이 두었다 — 고치면 함께 고친다. 테스트 단계가 실패로 끝났는데 결과에 실패가 없으면(기기 연결이 끊겨 중간 종료 등) '중간에 멈췄어요' 경고를 띄우고, 업로드된 파일이 없으면 열라는 안내를 뺀다.

### 검증
- 로컬(Cypress 15.21.2 · electron): saucedemo 2 spec 실행 → spec 별 JSON 생성 확인. 임시 spec 으로 재시도 후 통과 · 실패 · 건너뜀을
  만들어 요약 표에 각각 잡히는 것과 '중간 멈춤' 경고 확인(임시 spec 은 삭제). actionlint · YAML 파싱 · `node --check` 통과.
- CI: 런 49495034830(작업 브랜치 `ci/report-summary`) ✅ — 요약(통과 27), 아티팩트에 `reports/html/index.html` 과 spec 별 요약 7개 포함 확인.
  `.jsons` 는 정상 실행에서는 리포트로 합쳐진 뒤 지워지므로, `include-hidden-files` 효과는 중간에 멈춘 날에만 드러난다.

## [2026-12-06]

### Fixed

- **CI 야간 회귀가 11-28부터 매일 실패하던 문제** — 첫 spec 은 통과하고 두 번째 spec 을 여는 순간
  `Error: * is not a valid URL` 로 Cypress 가 멈췄다.
  - 원인: GitHub 러너 이미지가 Chrome 157 → 158 로 바뀜(11-27 성공 · 11-28 실패, Cypress 는 둘 다 15.14.1).
    Cypress 공식 변경 이력에 같은 증상이 있다(#35195, 15.21.2 · 16.3.0 에서 수정).
  - 조치: `package.json` cypress `15.14.1` → `15.21.2` (정확 고정 유지, 같은 메이저라 설정 변경 없음).
    직접 의존성 중 바뀐 것은 cypress 하나뿐이고 나머지 lock 변경은 cypress 하위 패키지다.
    15.21.2 에는 `cypress open` 보안 취약점 수정 2건(GHSA-pgrh-36vg-cqj7 · GHSA-x3c4-839h-qv4x)도 들어 있다.
  - `docs/Setup-Guide.md`: 회사망 캐시 절의 고정 버전 표기를 15.21.2 로 고치고 올린 이유를 적었다.

### 검증

- 수정 전: 로컬 Chrome 158 + Cypress 15.14.1 에서 `cart` → `checkout` 2 spec 실행 시 CI 와 같은 에러 재현
- 수정 후: 로컬 Chrome 158 + Cypress 15.21.2 에서 saucedemo 7 스펙 / 27 테스트 전부 통과

## [2026-11-05]

### Added
- **README 에 GitHub Actions 상태 배지 추가** — 제목 바로 아래에 워크플로 배지(기본 브랜치 최신 실행 상태)와
  실행 이력 링크를 넣었다. 형식은 `playwright-saucedemo` README 와 같다.

## [2026-09-24]

### Changed

- **`npm test` 등 실행 스크립트의 기본 범위를 saucedemo 스위트로 한정** (Todo "`npm test` 스코프 방침 결정" 해소)
  - 배경: `specPattern` 이 20 스펙 전체를 잡아, 대상 앱 미설정 스텁 `sample/` 2건 때문에 `npm test` 가 **항상 실패**했다.
    "항상 실패"는 진짜 실패를 가린다.
  - 결정: 세 선택지 중 **스크립트 한정**. `sample/` 은 README 의 `DomBasePage`·`IframeBasePage` 패턴 예시로 쓰여 삭제하면 문서가 깨지고,
    `specPattern` 을 좁히면 `--spec sample` 로 명시 실행하는 경로까지 막힌다.
  - `test`·`test:chrome`·`test:electron`·`repeat`·`test:history` 에 `--spec "cypress/e2e/saucedemo/**/*.cy.js"` 추가 (CI 와 동일 범위).
    docker 3개 서비스의 `SPEC_FILE` 기본값도 같은 값으로 변경.
  - 덮어쓰기: `npm test -- --spec "경로"` — Cypress 는 **마지막 `--spec` 을 채택**함을 실측 확인.
  - Windows `cmd.exe` 호환을 위해 글롭은 큰따옴표로 감쌌다.
- 문서 동기화: README·`Setup-Guide`·`Shell-Scripts-Guide`·`cypress_shortKey`·`ci-guide` 의 스크립트 표와 설명.

### Fixed

- **`cypress_shortKey.md` 반복 실행 예시 오류**: `SPEC_FILE=… REPEAT_COUNT=5 npm run repeat` 로 안내했지만 로컬 `repeat` 스크립트는
  두 변수를 읽지 않는다(Docker 용 `shell/run-repeat.sh` 전용). 로컬은 `npm run repeat -- --spec`, 횟수 변경은 `npx cypress-repeat run -n N`,
  환경변수 방식은 `npm run docker:repeat` 으로 구분해 고쳤다.

### 검증

- `npm test` → 7 스펙 / 27 테스트 전부 통과 · `npm test -- --spec sample.dom` → 1 스펙만 선택
- `npm run repeat -- --spec cart` → cart 3회 통과 · `npm run test:history -- --spec cart` → `_pass` 폴더 보관
- docker 는 로컬 미설치라 실행 미검증 (YAML 기본값 치환만 확인)

## [2026-08-28]

### Changed

- **저장소명 변경: `cypress_swagLabs` → `cypress-saucedemo`** (GitHub 리네임 + 로컬 리모트 URL 갱신)
  - 워크플로 이름: `"Cypress E2E - Swag Labs"` → `"cypress - saucedemo"` (저장소명은 `cypress-saucedemo`)
  - `run-name` 추가 — Actions 목록의 **런 표시명**을 이벤트별로 지정:
    schedule → `[Daily] Regression Test`, workflow_dispatch → `[Manual] Regression Test — <actor>`,
    push/PR → 빈 문자열이라 GitHub 기본값(커밋 메시지)이 그대로 표시된다
    (워크플로 이름과 런 표시명은 서로 다른 값이다 — 목록 굵은 제목은 후자)
  - `[` 로 시작하는 값은 YAML 이 배열로 해석하므로 따옴표 필수. 여러 줄 표현식은 `>-` 폴딩 시
    들여쓰기를 통일해야 개행이 공백으로 접힌다(들여쓰기가 다르면 문자열에 개행이 남는다)
  - `package.json`: `name` `cypress-template` → `cypress-saucedemo`, `description` 를 실제 프로젝트 내용으로 갱신
    (템플릿 시절 값이 남아 있었음). `package-lock.json` 도 함께 동기화 — 불일치 시 CI 의 `npm ci` 가 실패한다
  - `docs/Setup-Guide.md`: clone 주소·`cd` 경로 갱신
  - `README.md`: 구조 트리 루트 `cypress_template/` → `cypress-saucedemo/`
  - 워크플로 파일명은 `cypress.yml` 유지 (문서 3곳의 `gh workflow run cypress.yml` 명령과 일치)
- **문서 줄 길이 정리** — 직접 작성한 6곳(142~323자)을 110자 기준으로 분리
  (README 2 / CHANGELOG 2 / Setup-Guide 1 / Shell-Scripts-Guide 1), README 연속 빈 줄 1건 제거
  - 렌더링이 깨지는 지점은 없었음 — GitHub 마크다운 API 로 표·코드블록·리스트를 실측 확인
  - 저장소 `.md` 는 개행을 `<br>` 로 바꾸지 않으므로(실측 `<br>` 0개) 줄바꿈이 표시에 영향을 주지 않는다.
    커밋본 대비 렌더링 HTML 완전 일치 확인
  - 기존 문서(특히 Kitchen-Sink 가이드 86줄)의 긴 줄은 대량 diff 를 피하려 손대지 않음

## [2026-08-27]

### Added

- **GitHub Actions 데일리 회귀 CI 구축** — `.github/workflows/cypress.yml`
  - 트리거 4종: `main` push / PR / `workflow_dispatch`(수동) / `schedule`
  - 야간 회귀: `cron: '17 18 * * *'` = UTC 18:17 = **KST 03:17** (정시는 GitHub 부하로 지연되므로 비정시)
  - CI 에서만 실패 시 2회 재시도(`--config retries=2`) — 실행 인자라 로컬 `npm test` 동작은 불변
  - HTML 리포트 + 실패 스크린샷을 아티팩트로 업로드(`if: !cancelled()`, 보관 30일)
  - Cypress 바이너리 캐시를 `npm ci` 앞에 배치 — 순서가 바뀌면 매 실행 ~300MB 재다운로드
  - 시크릿 불필요: 환경값이 전부 saucedemo 공개 데모값이라 `cypress.env.example.json` 복사로 해결
  - 커밋 전 2겹 검증(YAML 파싱 + actionlint 스키마) 수행 — 콜론 미인용으로 워크플로가 통째로 무효화되는 사고 방지
  - 회귀 대상은 `--spec` 으로 saucedemo 스위트(7 스펙 / 27 테스트)로 한정 — `sample/`(미설정 플레이스홀더, 로컬에서도 실패)·`example/`(외부 사이트 학습 예제) 제외
  - 첫 런(Chrome 151 / Node 22)에서 위 사전 문제가 드러나 스코프를 조정함 — saucedemo 27개는 첫 런에서도 전부 통과
  - 액션은 최신 메이저 사용(checkout v7 · setup-node v7 · cache v6 · upload-artifact v7) — Node 20 deprecation 경고 제거
- **`docs/ci-guide.md` 신설** — 트리거·동작 흐름·리포트 확인·확장(매트릭스·concurrency)·YAML 검증 절차

### Changed

- `.gitignore`: `package-lock.json` 제외 규칙 제거 → lockfile 커밋 (CI 에서 `npm ci` 로 재현 설치·캐시 활용)
- `.gitattributes`: `*.yml`·`*.yaml` 을 LF 로 고정 (CI 러너는 Linux)
- `README.md`: 실행 절에 CI 안내 추가, docs 표에 `ci-guide.md` 추가(7종 → 8종), 구조 트리에 `.github/` 반영
- `cypress.config.js`: Cypress 15.4.0 에서 제거된 `experimentalStudio` 옵션 삭제 (매 실행 경고 출력)

## [2026-08-24]

### Added

- **실행 결과 히스토리 보관 기능 추가** — `shell/archive-report.mjs`
  - mochawesome 리포트가 매 실행 덮어쓰기되어 직전 결과만 남는 문제 대응
  - `cypress-history/<날짜_시각>[_pass|_fail]/`에 리포트 전체(HTML·비디오) 복사
  - npm script: `test:history`(실행+보관) / `report:archive`(보관만) 추가
  - 테스트 **실패 시에도 보관**하고 cypress 종료 코드를 그대로 전파(CI 호환)
  - `HISTORY_DIR`(위치)·`HISTORY_KEEP`(보관 개수) 환경변수 지원, `cypress-history/` gitignore 등록
  - Windows Node 20+ 에서 `.cmd` 래퍼 spawn 이 차단(EINVAL)되는 문제 대응 — `npx` 대신 `createRequire` 로 cypress CLI 를 해석해 `process.execPath` 로 직접 실행
  - **코드 리뷰 반영(적대적 리뷰 8건 중 5건 수정)**: ① 이번 실행이 리포트를 만들지 않았을 때 직전 리포트를 결과로 오인 보관하던 문제(mtime 검사로 차단) ② 보관 실패 시
    통과로 보고하던 종료 코드 ③ 인자를 넘기면 `--browser chrome` 기본값이 사라져 Electron 으로 실행되던 문제 ④ 복사 중 실패한 반쪽 폴더가 정상 이력으로 남던
    문제(`.partial` → rename) ⑤ 이력 삭제 실패(Windows 파일 점유)가 통과한 실행을 실패로 만들던 문제
  - 정리(`HISTORY_KEEP`) 대상을 "폴더명 형식 일치 + `index.html` 존재"로 제한 — 다른 도구·사용자 폴더 삭제 방지
- **`docs/Shell-Scripts-Guide.md` 갱신** — `archive-report.mjs` 항목·호출 관계도·npm 대응표·환경변수 표 추가
- **`docs/Setup-Guide.md` 신설 — 환경 세팅 통합 가이드**
  - clone → 설치 → 설정 파일 생성 → 스모크 테스트 검증까지 단일 문서로 통합
  - 회사망 SSL 인터셉트로 인한 Cypress 바이너리 다운로드 실패 해결 절차(실측) 수록
  - 구 `docs/Mac-Dev-Setup-Guide.md` 내용을 macOS 절로 흡수 후 원본 삭제 (참조 1건 갱신)

### Changed

- `README.md`: 서두에 테스트 대상 사이트(Swag Labs/saucedemo) 소개 추가, 빠른 시작 절에 Setup-Guide 링크 추가, docs 표 갱신
- `package.json`: cypress `^15.14.1` → `15.14.1` 정확 고정 (회사망에서 캐시 바이너리와 버전 일치 보장, 커밋 181ecb4)

## [2026-07-02]

### Changed

- **기본 실행 브라우저를 Chrome 으로 변경 + 크로스브라우저 검증**
  - `package.json`: `test` → `cypress run --browser chrome`, `repeat` → `--browser chrome`, 내장 Electron 폴백용 `test:electron` 스크립트 추가
  - 전체 스위트를 Chrome 149 stable 로 재실행 → 27/27 통과 (Electron 과 동일 결과, 크로스브라우저 확인)

## [2026-06-30]

### Added

- **saucedemo 전체 E2E 테스트 스위트 구현 완료 (POM)** — 7개 스펙 / 27개 테스트
  - `sphh12/cypress-template` 클론 → 가이드(W1~W8 대기, P1~P10 POM) 숙지
  - 실제 Cypress로 saucedemo 전 화면 DOM 탐색 → `data-test` 셀렉터 전수 검증
  - `cypress.env.json`: standard(local)/problem/performance 로그인 프로필 + lockedUser + 배송 테스트데이터
  - **base 수정(사용자 승인)**: `DomBasePage.body(timeout)` Cypress 15 호환 — timeout 미지정 시 옵션 없이 `cy.get('body')` 호출 (1줄)
  - **공용 컴포넌트**: `HeaderComponent` (장바구니 배지/링크 + 버거 메뉴, body/waitUntil 게이트 주입 합성 P4)
  - **페이지 객체(dom)**: LoginPage, InventoryPage, ProductDetailPage, CartPage, CheckoutInfoPage, CheckoutOverviewPage, CheckoutCompletePage
  - **스펙(cypress/e2e/saucedemo/)**: login(5) / inventory(7) / product_detail(3) / cart(4) / checkout(5) / menu(2) / purchase.basic(1)
  - **결과**: 전체 27/27 통과 · cypress-repeat 3회 반복 전부 통과(누적 81 실행, flaky 0)
  - **적대적 리뷰**(대기/POM/셀렉터/Cypress15 4차원): POM·셀렉터·Cypress15 CLEAN, W5 메뉴 전환 타임아웃만 20s로 정렬
  - 참고: `report:summary`(generate-summary.mjs)는 리포터가 HTML 병합 후 `.jsons`를 비워 단독 실행 시 JSON 미발견 → HTML 리포트(`cypress/reports/html/index.html`)는 정상

---

## 부록 — 구 `Todo.md` 완료 목록 (원문 보존, 2026-06-30~07-02 작업분)

- [x] 템플릿 클론 + 구조/가이드 숙지
- [x] saucedemo 전체 화면 DOM 탐색 + 셀렉터 검증
- [x] 기본 구매 플로우 POM + 스펙 + 반복 테스트 통과
- [x] DomBasePage Cypress 15 호환 수정 (사용자 승인)
- [x] 전체 스위트 구현(7 스펙 / 27 테스트): 로그인·인벤토리·상세·장바구니·체크아웃·메뉴
- [x] 반복 실행 안정성 검증 (3회 × 27 = 81 실행, flaky 0)
- [x] 적대적 리뷰 4차원 통과
