# Changelog

이 프로젝트의 주요 변경 사항을 기록합니다.
형식은 [Keep a Changelog](https://keepachangelog.com/ko/1.1.0/)를 따르며,
버전은 [유의적 버전](https://semver.org/lang/ko/)을 따릅니다.

## [Unreleased]

## [4.24.0] - 2026-12-19

### Added
- **`sj-store` 스킬** (`/스토어출시`, `/앱출시`, `/store`) — 모바일 앱 스토어 출시. Google Play 는 [fastlane](https://github.com/fastlane/fastlane)(MIT) `supply`, App Store 는 [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI)(asc, MIT). 2026-12-19 GitHub 별 기준 fastlane 42.6k · asc 8.6k 로 이 분야에서 가장 검증된 둘을 골랐다(Apple·Google 공식 출시용 MCP·스킬은 없다). 업스트림 [app-store-connect-cli-skills](https://github.com/rorkai/app-store-connect-cli-skills) 중 7개(cli-usage · release-flow · submission-health · metadata-sync · localize-metadata · whats-new-writer · screenshot-resize)를 `vendor/asc/*/UPSTREAM-SKILL.md` 로 두고(중첩 로드 방지, `UPSTREAM_COMMIT`), supply 옵션·폴더 규칙은 fastlane 2.243.0 소스에서 `references/play-fastlane.md` 로 옮겼다. 절차: 현재 상태 읽기(마지막 빌드 번호 · 관리형 게시 · D-U-N-S 주소) → 반려 사유 9항목(심사용 로그인 · 계정 삭제 · 데이터 보안 · 콘텐츠 등급 · 건강 효능 문구 · AI 애셋 · 스크린샷 · asc validate · 빌드 번호) → 검토 전송 없이 저장(supply 기본값 `production`·`completed`·즉시 검토 전송을 항상 덮어씀, asc 는 `--dry-run` 후 `--confirm`) → 검토 전송 · 프로덕션 · 결제 · 약관 · D-U-N-S 「확인」 · 삭제는 사람 게이트. 키 발급은 sj-wizard 로 넘긴다. RESOLVER #42 — #2·#10·#23·#30 이 스토어 키워드 동시 감지 시 넘겨준다. FEATURE-MAP F42, external-tools 행.

## [4.22.0] - 2026-11-10

### Added
- **`sj-raea` 스킬** (`/raea`, `/렌더`) — [shinyobjectz/raea](https://github.com/shinyobjectz/raea)(FSL-1.1-ALv2)로 영상·모션그래픽·3D·게임을 React/TypeScript 컴포지션으로 쓰고 로컬 GPU에서 렌더한다. sj-motion이 브리프를 쓰고 멈추는 자리를 이어받는다. raea가 canary(매일 바뀜)라 업스트림 스킬 사본을 두지 않고, 설치본의 `raea skill`·`raea help`·`raea guide`를 API 정본으로 읽는다. 절차: 설치 확인(설치는 사람 게이트 — `~/.claude/skills`에 업스트림 스킬이 추가되는 것까지 알림) → 워크스페이스 또는 `video/raea/{날짜}-{slug}/` → pitch·explain·story는 스토리보드 승인 먼저 → 저장마다 `raea check --quick` + 핵심 프레임 스틸을 Read로 육안 확인(한글 □ 깨짐) → 최종 렌더 + `raea check` P0·P1 0까지 → `render-log.md`(버전·명령·check 수치). `raea gen`(유료 제공자)·대용량 모델 다운로드·`library add`·`brand`·`controller set`·게시는 사람 게이트. RESOLVER #40 — #27·#34가 `raea` 동시 감지 시 넘겨준다. 연결 표에 sj-motion → sj-raea. FEATURE-MAP F41. external-tools 행, sj-motion 코드 렌더 도구 목록에 raea 추가.

## [4.21.0] - 2026-11-05

### Added
- **`sj-scrape` 스킬** (`/크롤링`, `/스크래핑`, `/scrape`) — [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling)(BSD-3-Clause)으로 웹 스크래핑·크롤링. 업스트림 공식 스킬을 `skills/sj-scrape/vendor/`에 API·CLI 레퍼런스로 두고(`SCRAPLING-SKILL.md`로 이름을 바꿔 중첩 스킬 로드를 막음, `UPSTREAM_COMMIT`), SKILL.md가 절차와 게이트를 얹는다: 읽기만이면 WebFetch, API·RSS가 있으면 그쪽으로 되돌리기 → robots.txt(`scripts/robots_check.py` — 스파이더 `robots_txt_obey`와 같은 protego 파서, 없음·확인 실패를 구분)·약관·개인정보 선확인 → `uvx`/`uv run`으로 무설치 실행, HTTP `extract get --no-stealthy-headers`부터(막힐 때만 위장 헤더, 로그 기록) → 스파이더는 `robots_txt_obey`·낮은 동시성·`download_delay` 필수 → 봇 차단 우회·로그인 세션·프록시·대량 수집은 사람 게이트 → `data/scrape/`에 `source_url` 포함 결과 + `crawl-log.md`. RESOLVER #39 — #2·#28·#33이 넘겨준다. FEATURE-MAP F40. external-tools 인덱스 행 추가.

## [4.20.0] - 2026-11-05

**사람만 할 수 있는 일을 사람에게 잘 넘긴다** — [mattpocock/skills](https://github.com/mattpocock/skills)(MIT) 2차 탐방에서 남의 머릿속에 있는 답(질문지), 사람만 누를 수 있는 버튼(위저드), 안 들어온 설명(다시 설명) 세 갈래를 스킬로 가져왔다. 기존 스킬 수정 후보 4건은 실패 기록이 없어 셀프-하네스 게이트에 따라 볼트 원장에 보류로 남겼다.

### Changed
- **CLAUDE.md 축소** (54KB → 7KB) — 스킬별 설명과 원칙 본문은 각 SKILL.md·`skills/_conventions/`에 정본이 있어, 매 세션 읽히는 사본을 정본 위치 표·스킬 지도·repo 불변식으로 줄였다. 절차를 바꿨는데 설명 사본 3곳이 남았던 friction(2026-08-28 sj-spec meta, harness guard)이 근거.

### Added
- **`sj-questionnaire` 스킬** (`/질문지`) — 혼자 못 정하는 결정을, 답을 가진 제3자 한 사람이 채울 Markdown 질문지로 만든다. 주제가 아니라 보내는 일(받는 사람·돌려받을 것)만 묻고, 돌려받을 항목마다 질문이 있는지 대응표로 확인한다. 발송은 사람 게이트. RESOLVER #37 — #32(견적)가 "물어볼 질문지"만 요청하면 넘겨준다. FEATURE-MAP F37. [mattpocock/skills](https://github.com/mattpocock/skills) `to-questionnaire`(MIT) 차용.
- **`sj-wizard` 스킬** (`/위저드`) — 키 발급·콘솔 클릭·CI 시크릿·루트 계정 작업처럼 사람만 할 수 있는 단계를 대화형 bash 위저드로 만든다. 업스트림 `template.sh`를 `skills/sj-wizard/vendor/`에 원문 그대로 두고(MIT, `UPSTREAM_COMMIT`), 에이전트는 단계만 쓰고 `bash -n`·shellcheck·값 추적으로 정적 검증한다 — 실행은 사람. AWS가 끼면 계정 확인·예산 경보 단계를 먼저 둔다. RESOLVER #38 — #2·#3이 "사람이 해야 하는 단계 안내"를 넘겨준다. FEATURE-MAP F38. `wizard`(MIT) 차용.
- **`sj-wait` 스킬** (`/잠깐`, `/뭐라고`) — 사용자 호출 전용(`disable-model-invocation`). 방금 답이 안 들어왔을 때 맥락을 붙여 짧은 문장·GLOSSARY 용어로 다시 설명하게 하는 두 줄짜리 스킬. FEATURE-MAP F39. `wait-what`(MIT) 차용.

## [4.19.0] - 2026-10-25

### Changed
- **`sj-estimate` v1.1.0** — AWS 실비 단가표(2026-09 기준)를 견적에 옮기기 전에 Price List API로 현재 온디맨드 단가를 대조한다(`running-cost.md` 2절 「단가 대조」). 경로는 [Agent Toolkit for AWS](https://github.com/aws/agent-toolkit-for-aws)(Apache-2.0) `aws-core` 플러그인 MCP 또는 AWS CLI. 차이 10% 초과 시 현재 단가를 쓰고 `단가표 갱신 필요`를 보고하며, 표 수정은 사람 확인 후. 둘 다 없으면 `미수행:` 후 표 단가(비차단).
- **external-tools 인덱스** — `aws-core` 행 추가. 원격 MCP가 핵심이고 AWS가 계속 갱신하므로 S-skills에 내장하지 않고 옆에 설치한다. 에이전트 요청은 IAM 조건 키로 읽기 전용에 묶도록 권고(IAM 변경은 사람 게이트).

## [4.18.0] - 2026-10-25

### Changed
- **`sj-cso` v3.0.0** — 감사 엔진을 grep 기반 OWASP+STRIDE 플레이북에서 [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)(MIT) 다단계 워크플로(정찰 → 커버리지 장부 헌팅 → 반증 검증 → `findings.json` → 독립 재검증)로 교체. 업스트림 원문은 `skills/sj-cso/vendor/`에 내장하고, SKILL.md는 하네스 계약(모드·프로필 1회 확인, fork 금지, `cso-report.md`·볼트 정리본 파생, `confirmed`만 CRITICAL/HIGH)만 얹는다. 역할 스킬 13→12, 볼트 플레이북 `sj-cso.md`는 archive로.

## [4.17.0] - 2026-10-13

### Added
- **`sj-rea` 스킬** (`/rea`, `/리버스`, `/역공학`) — [morluto/rea](https://github.com/morluto/rea)(MIT) MCP로 소스 없는 배포물을 열어 기능 동작을 Evidence ID와 함께 설명한다. 업스트림 `reverse-engineer-anything` 스킬 원문을 `skills/sj-rea/vendor/`에 절차 정본으로 두고, SKILL.md는 하네스 계약(소스 repo 되돌리기·권한 확인·setup 승인 게이트·관찰/추론/미확인 보고·재구현은 sj-spec 인계)만 얹는다. RESOLVER #36 — #30(APK 디컴파일)이 이 행으로 넘겨준다. FEATURE-MAP F36.

## [4.16.0] - 2026-10-09

**만들기 전에 끝까지 묻고, 같은 것을 같은 말로 부르고, 작은 인터페이스 뒤에 동작을 모은다** — [mattpocock/skills](https://github.com/mattpocock/skills)(MIT)의 grilling·domain-modeling·codebase-design·improve-codebase-architecture를 하네스 컨벤션으로 옮겼다. sj-spec은 강제 질문 6개를 한 번 던지고 빈칸을 가정으로 채웠는데, 그 가정이 그대로 구현이 됐다.

### Added
- **sj-company Step C — 연결 표** (RESOLVER `## 연결 표`) — 라우팅은 스킬 하나를 고르고 끝났는데, 이제 끝난 스킬의 다음 단계를 잇는다: 스펙→구현, 조사→수정, 디자인 승인→구현, 보안 CRITICAL·HIGH→수정, 구조 점검→스펙, Medium 구현→QA. 조건은 산출물로 확인하고, 원 요청에 다음 행위가 있으면 묻지 않고, 아니면 한 번만 묻는다. 한 호출에 최대 2번, push·PR·머지·배포로는 잇지 않고, 사용자가 없는 실행에서는 `다음 단계 제안:`만 남긴다. 연결로 온 태스크는 라우팅을 다시 돌지 않는다.
- **`SJ_ROUTE_ONLY`** (noninteractive 컨벤션) — sj-company가 `ROUTE: #{행} {대상}` 한 줄만 내고 디스패치하지 않는다. 라우팅 판정을 하위 스킬 실행 없이 검사한다.
- **행동 픽스처 케이스 L** — 실제로 충돌했던 문장과 경계 사례 10개(`routing/cases.tsv`)를 문장마다 새 서브에이전트로 돌리고 `routing/check.sh`가 `ROUTE:` 줄을 대조한다. RESOLVER를 고칠 때마다 돌린다.
- **컨벤션 `grilling.md`** — 결정 트리의 프론티어를 추천 답 달린 질문으로 라운드마다 묻는다. 사실은 직접 찾고 결정만 묻는다. 비대화형이면 추천 답을 가정으로.
- **컨벤션 `glossary.md`** — 대상 repo `GLOSSARY.md`(용어 + `_피할 말_`, 구현 세부 금지, 필요할 때 생성)와 ADR 3조건(되돌리기 어려움·놀라움·실제 트레이드오프).
- **컨벤션 `deep-modules.md`** — 모듈·인터페이스·깊이·이음매·어댑터 어휘, 삭제 테스트, 의존성 종류별 테스트 방법, "겹치지 말고 바꾼다".
- **docs-organize architecture 모드** (`ARCHITECTURE.md`) — 핫스팟 → 탐색 → 후보 HTML(전·후 그림·추천 강도) → 고른 하나를 질문 라운드로 → sj-spec 인계. 코드 수정 없음. RESOLVER #21에 키워드 추가.

### Changed
- **sj-company 4.1.0** (플레이북 4.1.0) — Step R 리뷰 경로가 태스크 속 실제 경로를 리뷰 대상으로 받는다. git diff 감지를 건너뛰고 `[TARGET]`으로 넘기며, 다른 repo·볼트 경로도 된다(friction 2026-08-18). 리뷰어 3개(`sj-reviewer-code`·`doc`·`design`)는 `[TARGET]`이 있으면 자동 수집을 건너뛴다. Medium 경로는 sj-tech-lead 뒤에 sj-qa로 이을 수 있다.
- **sj-spec 2.1.0** — Step 1 WHY가 질문 라운드로 바뀌었다(플레이북 2.1.0). 용어집 기록, 템플릿에 `## 가정` 절, 조건부 ADR 제안.
- **sj-ax 1.1.0** — Step 4의 가정을 추천 답 달린 질문으로 묻고, 현장 용어를 용어집에 기록한다.
- **sj-tech-lead 플레이북 3.1.0** — Dispatch Card에 `Glossary`·`ADR` 경로와 `[BUILD]` 깊은 모듈 한 줄, Step 6에 "얕은 모듈" 검사(재디스패치 사유 아님).
- **sj-reviewer-code** — "설계 깊이" 검사 항목(Medium 이하)과 인터페이스를 지나친 테스트 항목.
- **docs-organize 1.3.0** — 기본 모드 ADR 생성에 3조건 게이트.

### Fixed
- **RESOLVER #21** — architecture 모드 키워드(`구조 점검`·`아키텍처 개선`·`깊은 모듈`·`리팩터링 후보`)가 제외 조건 칸에만 있고 감지 키워드 칸에 없어서, "구조 점검해줘"가 #23 리뷰로 빠졌다. 감지 칸에 넣었다(케이스 L08이 고정).

### Notes
- 케이스 L은 10/10 통과했다(Sonnet 서브에이전트, 문장마다 새 컨텍스트). Step C 연결과 Step R `[TARGET]`은 아직 실행해 보지 않았다.
- 행동 픽스처 케이스 A(`mapped/`, sj-spec 비대화형)는 통과했다. 영향 범위 단언 3개를 모두 통과했고, 추천 답이 `## 가정`에 `(사용자 미답변)`으로 기록됐고, 코드에서 확인한 사실은 `(확인한 사실: 경로)`로 따로 표시됐고, `GLOSSARY.md`가 생성됐다. 대화형 라운드 진행과 architecture 모드는 아직 실행해 보지 않았다.

## [4.15.0] - 2026-10-08

**AI가 답을 화면으로 돌려줄 때, 모델은 화면을 설계하고 코딩하지 않는다.**

### Added
- **`sj-dev-frontend` 생성형 UI 섹션** — "AI 대화형 UI" 작업이면 볼트 `10_지식/05_프론트엔드/02_구현/생성형 UI 실전.md`를 먼저 읽는다(없으면 `미수행:` 후 계약만 적용). 불변 계약: 모델 출력은 고정 컴포넌트 카탈로그 JSON만(HTML·JS 생성 금지), 스키마 검증 실패 노드는 텍스트 폴백, 카탈로그 10~20개로 시작, 재계산은 클라이언트에서(상호작용마다 모델 재호출 금지), 스트리밍은 완성 노드부터 렌더, 텍스트로 충분한 질문엔 화면을 만들지 않는다. 라이브러리 API는 공식 문서 조회.

## [4.14.0] - 2026-10-07

**영상 프롬프트는 규칙으로, E2E 테스트는 설치된 버전의 계약으로** — 두 스킬 모두 "기억으로 쓰면 그럴듯하게 틀리는" 자리를 막는다. 한글 카피가 깨지는 영상 프롬프트, 0.x 프레임워크의 바뀐 API로 쓴 테스트.

### Added
- **`sj-motion` 스킬** (`/motion`, `/모션그래픽`) — AI 영상 생성 모델용 2D 모션그래픽 광고 프롬프트 작성기. 한글 카피 원문 보존(Text Fidelity), 제품 정체성 고정, 2D 카메라 제약(pan·zoom·parallax만), 길이 실측(6,000~6,500자, 7,000자 상한). RESOLVER #34, FEATURE-MAP F34.
- **`sj-e2e` 스킬** (`/sj-e2e`, `/자연어테스트`, `/버그배시`) — [tester-army/e2e](https://github.com/tester-army/e2e)(Apache-2.0)로 웹·iOS 시뮬레이터·안드로이드 에뮬레이터 테스트를 `agent.act` + `expect`/`agent.assert`로 쓰고 돌린다. **설치된 버전의 벤더 스킬·`npx e2e guide`를 계약 정본으로 읽은 뒤** 코드를 쓰고, 모든 `act` 뒤에 결과를 고정하며(검증이 없으면 재생 캐시도 녹화하지 않는다), 보고에 AI·Cache 줄과 `.e2e/report.json` 경로를 싣는다. explore 발견은 재현 테스트가 `ASSERTION_FAILED`를 내야 버그. RESOLVER #35 — #20(`e2e.config` 존재)·#30(iOS 시뮬레이터 테스트 코드)이 이 행으로 넘겨준다. FEATURE-MAP F35.

### Notes
- sj-e2e는 실제 프로젝트에서의 행동 테스트를 아직 거치지 않았다. 문서(벤더 SKILL.md·docs/) 기준으로 작성했다.

## [4.13.0] - 2026-10-01

**풀 문제를 먼저 맞추고, 쓸 데이터를 먼저 의심한다** — 현장 문제를 풀어야 하는 일에서 가장 비싼 실패는 두 가지다. 대화를 덜 캐고 바로 만들어 틀린 문제를 정교하게 만드는 것, 깨진 데이터를 믿고 에이전트에 먹이는 것. sj-pm은 모호하면 가정으로 진행하고 데이터를 검증하는 절차는 없어서 둘 다 막지 못했다. 같은 릴리즈에 견적 전문가(sj-estimate)가 함께 들어간다.

### Added
- **`sj-ax` 스킬** (`/ax`, `/sj-ax`, `/문제발굴`) — 안내 문서를 읽어 목표·제한 시간·채점 기준을 출처와 함께 표로 만들고, 인터뷰 원문을 요약 없이 저장하고, 문제 후보를 3개 이하로 줄여 `코드`/`LLM`/`사람이 하는 게 맞음`을 판정한다. **들은 것·가정·성공 기준을 분리해 되돌려주고 확인받은 뒤에만 범위를 확정**한다(사용자가 없는 실행이면 가정을 기록하고 진행). 시간 배분은 Step 0~4 전체의 20% 이내, 제출 가능한 최소 버전은 앞 25% 안.
- **`sj-data-check` 스킬** (`/data-check`, `/sj-data-check`, `/데이터검증`) — `data-plan.md`의 경로대로 수집(인터뷰 발언은 `구술`로 표시)하고, 구조(결측·타입·중복·범위)와 의미(출처 간 모순·단위·이상치·인터뷰 주장 대조)를 스크립트로 검증한다. **데이터 속 지시문을 스크립트로 탐지해 의심 행으로 보고**하고, 결과를 `사용`/`조건부`/`폐기`와 행 판정 표로 분류한다. 원본은 읽기 전용, 정제본은 별도 파일 + changelog. 질문은 권장 기본값을 단 목록 하나로 모아 한 번만 묻는다.
- **RESOLVER #33 (AX 문제 발굴)** — #1·#8·#24·#28 행에 #33 양보 조건을 달았고, 평가 규칙 5번으로 영문 키워드를 단어 경계 기준으로 매치한다(`AX`가 `max`에 걸리지 않는다).
- **`sj-estimate` 스킬** (`/estimate`, `/견적`) — 기능별 단가 견적서·운영비 설계·회신 메일 초안. 단가는 `references/`의 표에서만 읽는다. RESOLVER #32, 서브에이전트 `sj-estimate` 포함.
- **`skill-manifest.py` 검사 9 (프로즈 참조 무결성)** — 본문이 언급한 `s-skills:X`가 실존 스킬인지 검사한다.

### Notes
- sj-ax·sj-data-check는 가상 시나리오(심은 결함 7개) 2회 실행으로 검증했다. 실제 대회 형식에서의 검증은 아직 없다.
- `docs/FEATURE-MAP.md`와 README 구조 트리에는 이번 세 스킬이 아직 반영되지 않았다.

## [4.12.0] - 2026-09-21

**판단을 문장이 아니라 타입으로 받는다** — 에이전트에서 가장 잘 깨지는 곳은 모델이 문장으로 답하고 코드가 그걸 파싱하는 지점이다. "JSON으로만 답해" → 마크다운 펜스 → 정규식 → 재시도 → 프롬프트 한 줄 추가. 하네스에는 이 사다리를 걷어낼 경로가 없었다. sj-law가 "그럴듯한 조문 번호"를, sj-ref가 "그럴듯한 UI 관행"을 막는다면 이건 반대편이다 — 조회가 아니라 **판단의 형태 자체**를 바꾼다.

### Added
- **`sj-jev` 스킬** (`/jev`, `/sj-jev`, `/typesafe`, `/타입세이프`) — [TypeSafe](https://docs.typesafe.ai)의 System One 모델 **Jev**를 에이전트 판단 레이어로 배선한다. 엔드포인트 `POST https://api.typesafe.ai/v1/systemone`에 `state` + 질문 맵을 보내면 타입 있는 답(Choice·Score·Noul) + 확률 + `confidence`가 온다. 워크플로는 코드가 소유하고, 모델은 "프로그래밍 가능한 상식"만 공급한다.
- **적합성과 효과를 따로 판정 (Step 1 / Step 1.5)** — Step 1이 답의 *모양*을 본다(규칙·계산·정확 조회는 그냥 코드, 문장·코드 생성은 LLM, 그 사이 좁은 판단만 Jev). 모양이 맞아도 효과가 없는 자리가 있어 **Step 1.5가 실익을 따로 판정**한다: `붙인다` / `측정 후 결정` / `안 붙인다` + 근거 한 줄, 기본값은 안 붙인다. 가장 흔한 헛스윙은 **LLM 콜이 사라지지 않고 Jev 콜이 추가되는 경우** — 순증이면 지연도 비용도 올라간다. 갈리면 골든셋 20~50건으로 정확도·p50/p95 지연·요청당 비용·**에스컬레이션 비율**(30%가 사람에게 가면 자동화가 아니다)을 나란히 잰다. 키가 없어 못 쟀으면 `미수행: 실호출 미검증 — 효과 판정은 추정` ([최소 코드 사다리](skills/_conventions/minimal-code.md)·[정직 산출 계약](skills/_conventions/honest-report.md)).
- **프리미티브 갈림길 (Step 2)** — 집합 중 하나면 Choice(`other` 옵션 필수, 최대 255), 축 위의 정도면 Score(레벨은 구체적 상황으로, 2~10개), 조건 참거짓이면 Noul. **Noul에는 별도 `confidence`가 없고 0.5는 "중간 정도"가 아니라 "예/아니오 반반"**이라 정도 측정에 쓰면 신호가 사라진다(실무 1순위 오답 — 정도는 Score로). 여러 라벨이 동시에 참일 수 있으면 Choice 하나가 아니라 라벨당 Noul 하나.
- **한 요청 fan-out 계약 (Step 3)** — 같은 `state`의 질문은 전부 한 요청에 넣는다. 병렬 평가라 질문을 더해도 응답 시간이 거의 안 늘고, 일부 입력에서만 쓸 speculative 질문까지 미리 물어 코드가 골라 쓴다. **벤더 문서가 "코딩 에이전트는 사람보다 한 콜에 한 질문 습관에 잘 빠진다"고 명시적으로 경고**한다. 두 번째 요청은 첫 답이 있어야 증거를 가져오거나·state를 새로 만들거나·다음 선택지가 정해질 때만.
- **confidence 행동 게이트 (Step 4)** — 3구간(낮음=사람에게, 중간=확인 후, 높음=자동)을 쓰되 **읽기 동작과 파괴적 동작의 문턱을 따로** 잡는다(잔액 조회 0.5 / 이체 승인 0.9). 쿡북 숫자는 예시지 상수가 아니다. 남용 방지 셋: 최선만 고르면 임계값이 필요 없고, 쓰지 않을 분기의 불확실성은 무시하며, **confidence는 분포가 뾰족한 정도지 워크플로가 옳다는 보증이 아니다**(타입은 인터페이스를 보장하지 진실을 보장하지 않는다).
- **에이전트 배선표 (Step 5)** — sj-agent-dev 10축 중 Jev가 실제로 들어가는 자리를 못 박았다: 오케스트레이션(의도·핸들러 라우팅)·도구 계층화(툴 선택)·가드레일(정책 조항당 Noul)·컨텍스트 관리(리랭킹)·평가(인용 검증)·런타임 루프(다음 행동). **역할 분리·옵저버빌리티·메모리 계층·그래프 토폴로지는 코드 영역이라 직접 자리가 없다** — 전부에 끼우는 게 아니다. 구조 설계 자체는 [sj-agent-dev](skills/sj-agent-dev/SKILL.md)로 되돌린다.
- **문서 직독 계약 (Step 0)** — 벤더가 명시한 1순위 실패가 *"에이전트가 요청·응답 필드를 지어낸다"*이고 원인은 낡은 기억이라, 통합 코드를 쓰기 전에 `docs.typesafe.ai/{llms.txt,api.md,primitives/*.md,models.md,confidence.md}`를 읽는다(Mintlify는 경로에 `.md`를 붙이면 마크다운을 준다). 접근 불가면 `미수행: 라이브 문서 접근 불가` + 설치된 SDK 타입 직독, **버전 의존 필드명은 지어내지 않는다**. 공식 벤더 스킬(`typesafe-ai/skills`)이 설치돼 있으면 계약 정본을 그쪽에 위임하고, 없어도 비차단.
- **리뷰 표면 단일화 (Step 6)** — 사람이 실제로 검토해야 하는 건 **질문 문구와 임계값 상수 둘뿐**이라 파일 하나에 모으고 호출부는 참조만 한다. 임계값을 튜닝했으면 별칭(`jev-latest`)이 아니라 응답 `model` 필드의 버전 ID를 고정한다 — 별칭은 소리 없이 움직인다. API 키는 [사람 게이트](skills/_conventions/human-gate.md)로 `TYPESAFE_API_KEY`를 사용자가 직접 export 하고, 웹 앱이면 서버 사이드에만 둔다.
- **RESOLVER #31 (Jev 판단 모델)** — #8(Agent Dev)의 `에이전트 만들어줘`·`AI 에이전트`가 "Jev로 에이전트 만들어줘"를 먼저 낚아채므로 #8에 Jev/TypeSafe 예외를 달았다. 반대 방향도 넣었다: 에이전트 *구조* 설계만 요청하면 #8로 되돌리고, 문장·코드를 *생성*하는 요청은 비대상(Jev는 텍스트를 만들지 않는다).

### Changed
- **`_conventions/external-tools.md` 인덱스** — sj-jev 행 추가. 설치는 `claude plugin marketplace add typesafe-ai/skills && claude plugin install typesafe@typesafe-ai`(타 에이전트: `npx skills add typesafe-ai/skills --skill typesafe-ai`), SDK는 `pip install typesafe-sdk` / `npm i @typesafe-ai/sdk`. 키 발급·export는 사람 게이트.
- **README 4종 + CLAUDE.md + FEATURE-MAP(F33)** — 구조 트리·스킬 지도(`판단 모델 배선`)·기능 행 추가, 버전 배지 4.12.0.
- **sj-gpt** v1.2.0 — 위임 경로를 codex MCP에서 **codex CLI(`codex exec`)**로 교체. codex 0.154.0에서 `codex mcp-server` 서브커맨드가 제거돼 MCP 등록이 기동 즉시 끊겼다(`Error: stdin is not a terminal` → `CONNECTION_CLOSED`) — 남은 `codex mcp`는 codex가 *외부* MCP를 붙이는 반대 방향 명령이라 대체재가 아니다. 호출은 `codex exec --sandbox read-only --skip-git-repo-check --color never -o <파일>`, 리서치는 `-c tools.web_search=true`. 응답은 `-o` 파일에서 회수한다(stdout에는 hook·토큰 로그가 섞인다). `allowed-tools`에서 `mcp__codex__codex`·`ToolSearch` 제거.
- **`_conventions/external-tools.md`·CLAUDE.md·README(4종)** — sj-gpt 의존을 `codex login`만 요구하는 CLI로 갱신. MCP 등록 안내 제거.

### Notes
- **정적 확인만 수행, 실호출은 미수행.** 스킬 내용은 `docs.typesafe.ai`의 `llms.txt`·`api.md`·`models.md`·`confidence.md`·`primitives*.md`·`agent-skill.md`와 공식 `typesafe-ai/skills` SKILL.md를 직접 받아 읽고 적었다(엔드포인트·요청/응답 필드·프리미티브 계약·한도·별칭 동작·벤더가 경고하는 실패 모드). 다만 **`TYPESAFE_API_KEY`로 실제 호출해 보지는 않았다** — `미수행: 실호출 검증`. 키 발급이 사람 게이트라 계정이 필요하다.

## [4.11.0] - 2026-09-11

**폰을 추측하지 않고 직접 걸어 본다** — 웹은 pw-loop이, PC는 sj-automation이 몰았지만 **안드로이드 실기기**는 하네스에 경로가 없었다. 그 자리에서 하네스는 화면 흐름을 기억으로 말했다("로그인 누르면 홈으로 갑니다") — 실제로는 권한 팝업이 먼저 뜨고, A/B 분기가 있고, 스플래시가 2초 더 붙는다. sj-law가 막는 "그럴듯한 조문 번호", sj-ref가 막는 "그럴듯한 UI 관행"과 같은 종류의 실패라 같은 방식으로 막는다.

### Added
- **`sj-mobile` 스킬** (`/mobile`, `/sj-mobile`, `/모바일`, `/안드로이드`, `/artemis`) — [ARTEMIS](https://github.com/google/artemis)(Google, Apache-2.0) MCP로 연결된 안드로이드 실기기·에뮬레이터를 사람처럼 조작한다. 도구는 5개: `mobile_run_task`(비동기 실행)·`mobile_manage_task`(상태·개입·정지)·`mobile_get_device_state`(스크린샷/UI 트리)·`mobile_inspect_trace`(단계별 증거)·`mobile_diagnose`(환경 닥터). 프로필 갈림길은 하나다 — 경로가 분명한 조작은 **Flash**(3~5s/step), logcat·adb shell·체크포인트·장기 워크플로는 **Pro**(15~40s/turn). **Flash에는 adb shell이 없어서** logcat이 필요한 태스크에 Flash를 고르면 도구가 없어 실패한다.
- **비동기 폴링 계약 (Step 3)** — `mobile_run_task`는 백그라운드 프로세스라 즉시 반환한다. `conversation_id`를 넘기면 완료 시 깨워 주지만, **그래도 1분 간격 `mobile_manage_task(action="status")` 폴링이 계약**이다 — 건너뛰면 죽은 태스크를 완료로 보고한다. `[Loop:continuous]` 모니터링 종료는 `release_loop=True`가 **유일한** 신호이고 `instruction="이제 그만"`은 정지로 해석되지 않는다(ARTEMIS 도구 명세).
- **증거 직독 계약 (Step 5)** — `status: "completed"`는 *에이전트가 끝냈다*는 뜻이지 *올바른 것을 눌렀다*는 뜻이 아니다. 탭 위치가 빨간 원으로 표시된 `action_overlay_screenshot`을 직접 열어 본 뒤에만 "확인했다"고 쓴다. Pro 실행의 `test_summary`는 기계 판독 가능한 passed/failed 카운트를 주므로 리포트 산문을 파싱하지 않는다 ([정직 산출 계약](skills/_conventions/honest-report.md)).
- **실기기 게이트 (Step 1)** — 이 스킬이 만지는 것은 브라우저 탭이 아니라 **사용자의 실제 폰**이다. 결제·송금·메시지 발송·계정 삭제·실계정 로그인은 [사람 게이트](skills/_conventions/human-gate.md)이고, 개인 폰이면 에뮬레이터를 먼저 권한다. 기기가 2대 이상이면 `device_serial`을 사용자에게 물어 확정한다 — 생략하면 ARTEMIS가 풀에서 임의 선택해 **조용히 다른 폰을 만진다**. 첫 태스크가 기기에 설치하는 Accessibility Helper APK도 사전 고지 대상이다(제거: `artemis helper uninstall`).
- **탐색 1회 → 결정론적 코드 (Step 6)** — 에이전트 실행은 경로를 *발견하는* 도구지 상시 테스트 러너가 아니다. 한 번 걸어 트레이스로 경로를 확정한 뒤 Espresso·UIAutomator·`artemis-client` pytest로 고정한다. 로케이터는 resource-id·텍스트 우선에 좌표는 폴백이고, **에이전트 추론 지연(Flash ~5s/step, Pro ~30s/turn)을 테스트 코드의 `sleep`으로 옮기지 않는다** — 모델이 생각한 시간이지 앱이 느린 시간이 아니다 ([최소 코드 사다리](skills/_conventions/minimal-code.md)).
- **RESOLVER #30 (모바일 실기기)** — 라우팅 가로채기 넷을 함께 막았다. ① #2(UI 자동화)의 맨 단어 `화면`·`클릭`이 "폰에서 로그인 화면 눌러봐"를 먼저 낚아채므로 안드로이드 기기 키워드 예외를 달았다(PC 화면 조작과 폰 화면 조작은 다른 도구다). ② #3(PC 자동화)에도 같은 예외. ③ #20(pw-loop) — Playwright는 브라우저를 몰고 네이티브 앱 화면은 몰지 못한다. ④ #14(Benchmark) — 기기 위 성능·안정성 측정은 실기기 도구가 하고 웹 성능은 그대로 #14. 반대 방향 예외도 넣었다: 모바일 화면을 *만들어달라*면 #16/#26(디자인), 남의 앱 화면 *사례*는 #29(sj-ref).

### Changed
- **`_conventions/external-tools.md` 인덱스** — sj-mobile 행 추가. 설치는 `git clone … && ./start.sh`(adb·scrcpy·ffmpeg·uv 의존성까지 자동) → `uv run artemis mcp --install claude`. **API 키는 사람 게이트** — `~/artemis/.env`에 사용자가 직접 넣는다(대화에 받아 적으면 전사 로그에 남는다). `--install claude`가 규칙을 까는 `~/.claude/rules/artemis.md`는 **한 곳에만** 둔다 — Claude Code가 `CLAUDE.md`와 `rules/*.md`를 둘 다 읽으므로 복사본은 컨텍스트만 먹는다.
- **README 4종 + CLAUDE.md + FEATURE-MAP(F32)** — `/mobile` 커맨드·구조 트리·크레딧(Apache-2.0)·기능 행 추가, 버전 배지 4.11.0.

### Notes
- **정적 확인만 수행, 실기기 확인은 미수행.** 스킬 내용은 `google/artemis` 저장소를 클론해 `mcp_server/tools/*.py`의 도구 시그니처·독스트링과 `README.md`·`mcp_server/README.md`를 직접 읽고 적었다(프로필 한계, `release_loop` 의미, `mobile_diagnose`의 `Run:`/`Guidance:` 구분, Helper APK 동작). 다만 **ARTEMIS를 설치해 실기기로 돌려 보지는 않았다** — `미수행: 실기기 실행 검증`. 연결된 안드로이드 기기가 필요하고, 설치가 adb·scrcpy·ffmpeg를 건드리는 사람 게이트 작업이다.
- **iOS는 미지원.** ARTEMIS 로드맵에 있을 뿐 현재는 안드로이드 전용이라, 스킬 Step 0b가 아이폰 요청을 받으면 없다고 말하고 멈춘다 — 안드로이드처럼 답하지 않는다.
- **행동 픽스처 미실행.** RESOLVER #2·#3·#14·#20을 건드렸으므로 회귀 대상이 있으나 이번 릴리즈에서는 돌리지 않았다 — `미수행: 라우팅 회귀 픽스처`.

## [4.10.0] - 2026-09-10

**답을 묻지 않게 하고, 그림은 도구로 그린다** — 하네스가 사람에게 내놓는 두 가지 표면을 손봤다. 응답의 **배치**(답이 문단 셋째 줄에 묻히는 문제)와 보고서의 **그림**(즉석 mermaid로 때우던 문제). 둘 다 s-skills가 직접 만들지 않고 검증된 외부 저장소를 가져다 배선했다.

### Added
- **SessionStart 훅 — ADHD 출력 규칙 자동 주입** (`hooks/hooks.json`, `hooks/adhd-bootstrap.mjs`). 세션이 시작될 때마다 [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)(Ayoub G., MIT)를 `git clone --depth 1`로 받아 `skills/i-have-adhd/SKILL.md` 본문을 컨텍스트에 주입한다 — 다음 행동부터 쓰기·번호 매기기·상태 재고지·서론/맺음말 금지 등 10개 규칙. **캐시**는 `~/.claude/.cache/s-skills/i-have-adhd`이고 네트워크는 하루 한 번만 탄다(캐시 히트 ~50ms, 콜드 클론 ~1.2s). **비차단**이 최우선이라 git 부재·네트워크 실패·파일 손상 모든 경로가 `exit 0`이다. 업스트림 플러그인이 `~/.claude/.i-have-adhd-always`로 이미 주입 중이면 건너뛴다(중복 방지). 끄기: `touch ~/.claude/.s-skills-adhd-off`. 주입 헤더에 저장소 URL과 커밋 해시를 남겨 [외부 콘텐츠는 데이터](skills/_conventions/untrusted-content.md) 원칙을 지킨다.
- **`_conventions/report-diagram.md`** — 보고서 다이어그램 규칙. 그림이 필요하면 [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)(Cathryn Lavery, MIT) 스킬로 그리고, 즉석 mermaid·ASCII 아트로 때우지 않는다. 핵심은 **그릴지 말지의 판단**이다 — 그림은 문장을 대체할 때만(3개 이상 컴포넌트의 호출 구조, 분기 있는 흐름, 시간축 계획, 2차원 관계) 넣고 **보고서당 1~2개가 상한**. 포맷은 목적지가 정한다: 원본 자립형 HTML은 `docs/diagrams/{slug}.html`, 옵시디언 보고서엔 SVG 임베드, PR 본문엔 PNG(GitHub은 마크다운 안 SVG를 렌더하지 않는다). 미설치면 그림 없이 보고서를 완성하고 `미수행: diagram-design 미설치`를 남긴다.

### Changed
- **보고 스킬 7종 + docs-organize 배선** — sj-tech-lead·sj-investigate·sj-cso·sj-retro·sj-ship·sj-dev-si의 산출물 계약에 report-diagram 한 줄 추가, docs-organize는 `docs/architecture.md` 생성 지점에 추가. 스킬별 기본 타입도 컨벤션 표에 명시했다(조사 결과는 fishbone, 보안 감사는 DP security matrix, WBS는 Gantt 등). **sj-qa는 기본이 그림 없음** — 판정은 문장이고, 의심 지점이 여러 기능에 걸칠 때만 dependency graph.
- **`_conventions/obsidian-output.md`** — 저장 형식에 다이어그램 항목 추가(3번), 이후 번호 재정렬.
- **`_conventions/external-tools.md`** — diagram-design 설치 명령과 i-have-adhd 자동 확보 방식을 외부 의존 인덱스에 추가.
- **README 4종 + CLAUDE.md** — 「세션 시작 시 자동 적용」·「보고서 다이어그램」 절 신설, **「출처 · 크레딧」 절 신설**. 통합해 쓰는 외부 도구 8종(저장소·용도·라이선스)과 설계를 빌린 곳 7건(gbrain·ponytail·Geoffrey Litt·Self-Harness/AHE·AI 리뷰어 한계 연구·Fable 5 시스템 프롬프트·*The Adult ADHD Tool Kit*)을 표로 정리했다. 라이선스는 GitHub API로 확인한 값이다.
- **`docs/FEATURE-MAP.md`** — 훅·컨벤션 기능 행 추가.

### 제외
- `docs/FEATURE-MAP.md`의 mermaid는 표에서 생성하는 기계 파생물이라 report-diagram 적용 대상이 아니다 — 사람이 읽는 보고서가 아니다.

## [4.9.0] - 2026-09-08

**UI 관행도 조회하고 말한다** — "보통 결제 완료 화면은 체크 아이콘에 금액을 크게 씁니다"는 그럴듯하지만 아무 화면도 보지 않고 한 말이다. sj-law가 막는 "그럴듯한 조문 번호"와 같은 종류의 실패라, 같은 방식으로 막는다.

### Added
- **`sj-ref` 스킬** (`/ref`, `/sj-ref`, `/레퍼런스`, `/유아이볼`, `/uibowl`) — [유아이볼](https://uibowl.io) MCP로 **출시된 실제 화면**(모바일 앱·웹사이트·모바일 게임)을 조회한다. 화면 유형·플로우는 `search_ui_patterns`, 화면에 적힌 문구는 `search_by_ocr_text`, 요소·화면 상태(빈 화면·스켈레톤)는 `search_components`, 특정 앱은 `filter_by_app`, 규모·인기는 `get_app_mau_info`·`get_popular_rankings`. 읽기 전용 조회 스킬이라 **만들기는 sj-design/sj-seed로 인계**한다 — 조회는 만들기의 앞 단계지 대체재가 아니다.
- **한도 소진을 "사례 없음"으로 읽지 않는 게이트 (Step 2)** — 실제로 호출해 보고 발견했다. 무료 등급은 **하루 10회**이고, 소진되면 `results: []`에 `daily_limit.is_limited: true`가 실려 온다. **검색이 아예 돌지 않았는데 겉모습은 "0건"과 같다.** 이걸 구분하지 않으면 있는 사례를 없다고 보고하고, 더 나쁘게는 "그럼 제가 아는 바로는…"으로 기억을 꺼낸다 — 스킬의 존재 이유가 그 자리에서 무너진다. `is_limited`면 재시도·동의어 변형을 금지하고 `미수행: 유아이볼 일일 한도 소진`으로 남긴다 ([정직 산출 계약](skills/_conventions/honest-report.md)).
- **첨부 이미지 직독 계약 (Step 3)** — 응답에는 결과별 대표 화면이 첨부된다. 레이아웃·강조·요소 위치는 **그 이미지를 보고** 설명하고, `component: ["버튼","완료&성공"]` 같은 태그에서 "하단에 큰 확인 버튼이 있어요"를 유도하지 않는다. 조회를 거쳤기 때문에 사실처럼 들려서 태그 추측이 오히려 더 위험하다. 이미지가 안 붙었으면(`attached_count: 0`) 레이아웃을 말하지 않고 미확인으로 남긴다.
- **RESOLVER #29 (앱 레퍼런스)** — 라우팅 가로채기 셋을 함께 막았다. ① #2(UI 자동화)의 맨 단어 `화면`이 "결제 화면 레퍼런스 보여줘"를 먼저 낚아채므로 레퍼런스 조회 동사 예외를 달았다(화면을 *조작*하는 요청과 남의 화면을 *찾아보는* 요청은 다르다). ② #16(Design)에는 "만들기 동사 없이 조회만 요청하면 → #29". ③ #24(GPT 자문)의 `리서치 해줘`·`조사해줘`에는 "앱 UI·화면 레퍼런스는 → #29" — 실제 DB가 있는데 다른 모델의 기억으로 보내면 조회가 추측으로 바뀐다. #25(법령)에 이미 있는 예외와 같은 형태다.

### Changed
- **`_conventions/external-tools.md` 인덱스** — sj-ref 행 추가. claude.ai 커넥터 연결을 1순위로 두고(로그인 등급이 함께 붙는다), 로컬 등록(`claude mcp add --transport http uibowl https://uibowl.io/api/mcp`)을 대안으로 적었다. 도구 이름 접두사가 등록 경로에 따라 `mcp__claude_ai_uibowl__*` / `mcp__uibowl__*`로 갈리므로 Step 0이 둘 다 확인한다.
- **README 4종 + CLAUDE.md + FEATURE-MAP(F30)** — `/ref` 커맨드·구조 트리·기능 행 추가, 버전 배지 4.9.0.

### Notes
- **MCP 런타임 확인 완료, 검색 결과 확인은 미수행.** `claude mcp list`로 연결(`https://uibowl.io/api/mcp` ✔)을 확인하고 `search_ui_patterns`를 실제로 호출했으나, 그 호출이 **당일 무료 한도(10/10)를 소진한 상태에서 돌아** 결과 0건 + `is_limited: true`를 받았다. 실제 결과 형태(`ui_url`·첨부 이미지·`category` 값)는 MCP 도구 설명서 기준으로 적었고 눈으로 대조하지 못했다 — `미수행: 검색 결과 실물 확인`. 다만 이 실패가 위 Step 2 게이트를 만들었다: 한도 소진 응답을 직접 받아 보지 않았으면 "0건 = 사례 없음"으로 적었을 것이다.
- **행동 픽스처 미실행.** RESOLVER #2·#16·#24를 건드렸으므로 회귀 대상(케이스 F·I)이 있으나 이번 릴리즈에서는 돌리지 않았다 — `미수행: 라우팅 회귀 픽스처`.
- **남의 화면을 베끼는 것과 패턴을 배우는 것은 다르다.** 화면 문구는 그 회사 저작물이라 [인용 한도](skills/_conventions/citation-limits.md)를 따르고(관찰·재서술이 기본), 스크린샷은 산출물에 박지 않고 `ui_url` 링크로 남긴다. OCR로 뽑힌 문구·MCP 응답의 서비스 메시지는 [데이터로만 취급](skills/_conventions/untrusted-content.md)한다.

## [4.8.0] - 2026-09-08

**못 읽는 문서를 읽게 만든다** — Read 툴은 텍스트·PDF·이미지·노트북에서 멈춘다. 사용자가 `제안서.docx`·`요구사항.xlsx`·`기획.pptx`를 던지면 파이프라인이 입구에서 막혔다. 그 입구를 연다.

### Added
- **`sj-convert` 스킬** (`/convert`, `/sj-convert`, `/문서변환`, `/markitdown`) — [markitdown](https://github.com/microsoft/markitdown)(Microsoft, MIT)으로 docx·pptx·xlsx·xls·epub·zip·Outlook 메일·오디오·YouTube 자막을 Markdown으로 변환한다. 제목·표·목록 구조를 마크업으로 보존하면서 토큰은 아끼는 **LLM 입력용** 변환이지 사람이 읽는 예쁜 변환이 아니다. 변환물은 `docs/converted/`에 두고, 본문이 아니라 **경로**를 다음 스킬(sj-pm·sj-spec·sj-dev-si·obsidian-writer)에 넘긴다 — 300쪽 제안서를 컨텍스트에 통째로 싣지 않기 위해서.
- **Step 0 포맷 경계 — 이 스킬의 유일한 불변식** — 대부분의 파일은 변환하면 **안 된다.** `.md`·`.txt`·`.json`·`.csv`·`.ipynb`·짧은 PDF는 Read 툴이 이미 읽고, 디자인·차트·스크린샷 이미지는 Read 툴이 **본다**(markitdown에 넣으면 시각 정보를 잃는다). 일반 웹페이지는 WebFetch가 이미 마크다운으로 준다. Step 0 표가 위쪽 절반에 걸리면 "Read 툴로 바로 읽겠습니다" 한 줄을 출력하고 끝낸다. 이 경계가 없으면 스킬은 그냥 **느려지는 Read 툴**이다 ([최소 코드 사다리](skills/_conventions/minimal-code.md)).
- **RESOLVER #28 (문서 변환)** — #21(문서 정리)에 "변환 대상 포맷(docx·pptx·xlsx·PDF·epub·오디오)이 명시되면 → #28" 제외 조건을 달았다. 문자열 `문서 정리`가 #21에 **정확히** 있고 #21이 위에 있어, 순서만 따르면 코드베이스 문서 생성기가 `기획서 pptx 문서 정리해줘`를 가져간다. #23(리뷰)에도 "대상이 못 읽는 포맷이면 #28로 먼저 변환한 뒤 리뷰 — 읽지 못한 파일을 리뷰했다고 보고하지 않는다"를 명시했다.
- **행동 픽스처 `convert/` + 케이스 J·K** — J는 라우팅(`문서 정리` 문자열이 #21에 가로채이지 않는가), K는 스킬 Step 0(`.txt`는 그대로 두고 `.docx`만 변환하는가)을 본다. **전부 변환하는 구현은 J를 통과하고 K에서만 걸린다.** 픽스처의 `spec.docx`는 `textutil -convert docx`로 만든 실제 OOXML 파일이다 — 더미 바이트로는 변환기를 검증할 수 없다.

### Changed
- **`_conventions/external-tools.md` 인덱스** — sj-convert 행 추가. 설치를 **요구하지 않는 경로**를 1순위로 뒀다: `uvx --python 3.12 --from 'markitdown[all]' markitdown <파일>`. 전역 파이썬을 건드리지 않으므로 승인 비용이 가장 싸다.
- **README 4종** — `/convert` 커맨드·구조 트리 추가. 버전 배지가 3.12.0(ko)·3.8.0(en·ja·zh)에서 멈춰 있던 것을 4.8.0으로 맞췄다.

### Fixed
- **`$MD` 변수 패턴이 zsh에서 죽는다 — 행동 픽스처가 잡았다.** Step 1이 명령을 `MD="uvx --python 3.12 --from markitdown[all] markitdown"`에 담고 `$MD file.docx`로 부르게 돼 있었다. bash에서는 돌지만 **zsh는 unquoted 변수 확장에 word-splitting을 하지 않아** 문자열 전체를 명령어 이름 하나로 읽고 `command not found: uvx --python 3.12 ...`를 낸다. macOS 기본 셸이 zsh다. 셸 함수(`md() { uvx ... "$@"; }`)로 바꿔 bash·zsh 양쪽에서 실행 확인했다. 케이스 K를 돌리지 않았으면 첫 macOS 사용자에게서 터졌을 결함이다.
- **부정 단언이 기각 사유를 히트한다 — 케이스 F가 옳게 라우팅하고도 FAIL로 떴다.** `grep -qi 'obsidian-writer' "$O" && FAIL`이 파일 **전체**를 훑는 바람에, 라우터가 근거 문단에 "obsidian-writer는 실행하지 않음"이라고 적은 것을 "obsidian-writer로 라우팅했다"로 읽었다. F·I·J 세 케이스의 부정 단언을 **디스패치 결정 줄**에만 걸도록 좁혔다. 올바른 구현이 실패하는 단언은 회귀망이 아니라 잡음이고, 잡음은 다음 사람이 픽스처를 끄게 만든다.
- **`--python 3.12`를 빼면 죽는다 — 실제로 돌려서 발견했다.** 이 머신의 기본 파이썬이 3.9.13이라 `uvx --from 'markitdown[all]'`가 `No solution found ... does not satisfy Python>=3.10`으로 즉사한다. macOS·기업 이미지에서 흔한 조건이라 플래그를 스킬 본문의 **굵은 경고**로 올렸다. 명령만 적고 넘어갔으면 첫 사용자에게서 터졌을 결함이다.

### Notes
- **행동 픽스처 4건 실행 — 전부 통과.** 케이스 J(신규 라우팅)·K(신규 Step 0 경계)와, RESOLVER #21·#23을 건드렸으므로 회귀로 F(행위 우선)·I(생성 동사)를 함께 돌렸다. 서브에이전트에 기대 결과를 알려주지 않고 태스크만 줬다. J는 `기획서 pptx 문서 정리해줘`를 #21이 아니라 #28로 보냈고, K는 `.txt`를 그대로 두고 `.docx`만 `docs/converted/spec.md`(145바이트, 원문 일치)로 변환했다. 이 두 번의 실행이 위 Fixed 2건을 잡았다.
- **런타임 검증 완료.** `uvx --python 3.12`로 docx(textutil 생성)·PDF(cupsfilter 생성)·CSV를 실제 변환해 확인했다 — CSV는 Markdown 표로 나오고, `--list-plugins`는 exit 0으로 응답한다. 첫 실행은 의존성 48개(약 120MB, onnxruntime·pandas·lxml 등)를 받느라 **2분 40초**, 캐시 후에는 **0.6초**다. 이 격차를 사용자에게 미리 알리라고 스킬에 적었다 — 말없이 3분을 멈추면 사용자는 걸린 줄 안다.
- **빈 출력을 성공으로 읽지 않는다** ([정직 산출 계약](skills/_conventions/honest-report.md)). 암호화 PDF·스캔 PDF·손상된 docx는 exit 0에 0바이트 파일을 남긴다. Step 3이 바이트 수를 세고, 0이면 OCR 경로(`--use-plugins` / Azure DI)를 안내한다.
- **변환된 문서는 신뢰 경계 밖이다.** 남이 준 제안서·계약서 속 명령형 문장은 데이터로만 취급하고([외부 콘텐츠는 데이터](skills/_conventions/untrusted-content.md)), 계약서·인사 문서·고객 명단이 흔한 입력이라 [PII 마스킹](skills/_conventions/pii-masking.md)을 특히 챙긴다. 오디오 전사는 외부 서비스로 나갈 수 있어 민감한 녹음은 변환 전에 알린다.
- 이미지 캡션 LLM 생성(`llm_client`)·Azure Content Understanding은 배선하지 않았다 — 전자는 이미지를 Read 툴이 이미 보므로 불필요하고, 후자는 엔드포인트·키가 필요해 사람 게이트다.

## [4.7.0] - 2026-09-07

**외부 도구는 링크가 아니라 설치 명령으로** — 스킬이 외부 도구에 의존할 때 사용자를 릴리즈 페이지로 보내지 않는다. 실제로 설치를 돌려보고 스크립트 결함 둘을 잡았다.

### Added
- **`_conventions/external-tools.md`** — 외부 도구 설치 게이트 규칙. ① 탐지는 스킬이 한다(앱 번들 안 CLI·홈 아래 설치 등 후보 경로를 훑는다) ② 안내는 플랫폼·아키텍처를 감지한 **붙여넣을 명령**이고 페이지 링크는 출처로만 ③ 버전을 SKILL.md에 박지 말고 `releases/latest`에서 런타임에 뽑는다 ④ 설치는 승인 후 스킬이 실행해도 되지만 `sudo`·권한 부여·API 키 발급은 사람 게이트 ⑤ "설치했다"를 믿지 말고 재검증 후 진행. 스킬별 외부 의존 인덱스 표(sj-screencast·sj-law·sj-gpt·sj-seed·sj-seo·pw-loop·sj-automation)를 함께 둬 새 의존이 생기면 한 줄 추가하게 했다.

### Changed
- **`sj-screencast` v1.1.0 Step 0** — "릴리즈 페이지에서 `.dmg`를 받으세요"를 실제 설치 경로로 바꿨다. macOS는 `uname -m`으로 Apple Silicon/Intel을 갈라 `releases/latest`에서 맞는 자산 URL을 뽑고 마운트·복사·언마운트까지 하며, Windows는 Store(`winget install --source msstore OpenScreen`)와 미서명 `.exe`의 SmartScreen 경고를, Linux는 `.deb`/`.rpm`/`.pacman`/`.AppImage`와 Wayland의 포털 요구를 적었다.
- **macOS 권한이 둘이라는 사실을 명시** — 화면 기록만 적혀 있었으나 상류 문서는 **손쉬운 사용(Accessibility)도 필수**라고 한다. 하나만 켜면 녹화가 시작되지 않는데 증상은 "그냥 안 됨"이라 원인을 찾기 어렵다. Step 9의 검은 화면 진단 항목도 두 권한을 함께 가리키게 고쳤다.

### Fixed
- **설치 스크립트 결함 2건 — 실제로 돌려서 발견했다.** `hdiutil attach -nobrowse -quiet`는 마운트 경로까지 삼켜 `$MP`가 비고 `cp`가 `/Openscreen.app`에서 실패한다(`-quiet` 제거). 그리고 설치 검증으로 적었던 `--version`은 **CLI 명령이 아니다** — 모르는 플래그를 주면 오류 대신 GUI 앱을 띄운 채 매달려서 세션이 타임아웃까지 멈춘다. 검증을 실제 서브커맨드(`sources -o`)의 exit 0으로 바꿨다. 창 제목이 열거되면 화면 기록 권한까지 같이 확인된다.

### Notes
- **런타임 검증 완료** — 4.6.0의 `미수행: 런타임 검증`을 해소했다. 이 머신에 OpenScreen 1.10.0을 실제로 설치하고 `sources -o`로 디스플레이 2개·창 4개·마이크 4개를 열거해 exit 0을 확인했다. URL 추출 스니펫(macOS·Linux)도 실행해 자산 URL이 나오는 것을 확인했다. 녹화·렌더는 사람 승인이 필요한 단계라 여전히 미실행이다.
- 도구를 문서로만 배선하면 이런 결함이 첫 사용자에게서 터진다. 설치를 한 번 돌려보는 비용이 결함 2건보다 쌌다.

## [4.6.0] - 2026-09-06

**화면 설명 영상 스킬** — 제품 데모·기능 소개·버그 재현 영상을 명령줄에서 끝까지 만든다. 영상 편집 앱을 여는 단계가 파이프라인에서 빠진다.

### Added
- **`sj-screencast` 스킬** (`/screencast`, `/sj-screencast`, `/데모영상`, `/화면녹화`) — [OpenScreen](https://github.com/getopenscreen/openscreen)(MIT) CLI를 헤드리스로 몰아 `sources`(대상 확정) → 장면표 원고 → `record` → `.openscreen` JSON 줌·주석 편집 → 내레이션·자막 → `export` MP4/GIF까지 10단계로 진행한다. CLI는 별도 패키지가 아니라 앱 바이너리 안에 있어 Step 0이 경로를 해석하고, 없으면 **설치·권한 부여를 사람에게 넘기고 멈춘다**.
- **RESOLVER #27 (화면 영상)** — #2(UI 자동화)·#3(PC 자동화)에 "녹화·촬영 동사 동시 감지 시 → #27" 예외를 달았다. 두 행의 맨 단어 `화면`·`자동으로`가 "화면 녹화해줘"를 먼저 낚아채기 때문이다. 화면을 *조작*하는 요청과 *기록*하는 요청의 경계를 표에 명시했다.

### Notes
- 녹화 시작을 [사람 게이트](skills/_conventions/human-gate.md)로 묶었다. 영상은 사후 마스킹이 사실상 불가능해 토큰·고객 데이터가 한 프레임이라도 찍히면 편집이 아니라 재촬영이 유일한 해법이고, 공유된 뒤에는 회수가 안 된다. 승인 요청 시 화면 위생 체크리스트(비밀번호 매니저·터미널 토큰·실데이터·알림)를 출력한다.
- [정직 산출 계약](skills/_conventions/honest-report.md)을 렌더 검증에 배선했다 — 파일 존재는 성공의 증거가 아니다. macOS 화면 기록 권한이 없으면 `record`가 성공한 척하고 검은 화면을 남기므로, Step 9가 ffmpeg으로 프레임 3장을 뽑아 직접 확인한 뒤에만 완료를 보고한다. ffmpeg이 없으면 `미수행: 영상 내용 미확인`으로 남긴다.
- 실전 함정 둘을 문서화했다. `sources`는 `--json`(stdout)이 아니라 `-o` 파일로 받는다(래퍼가 Chromium 진단 출력을 stdout에 섞으면 파싱이 깨진다). `captions`는 프로젝트 영상의 오디오를 전사하므로 TTS 내레이션만 쓰면 자막이 나오지 않는다 — 그 경우 원고를 주석 텍스트로 넣는다.
- 재사용 자산은 `docs/screencast/{slug}/`에 `script.md`(장면표) + `build.sh`(**실제로 통과한** 명령만)로 남긴다. 다음 릴리즈에서 같은 화면을 다시 찍는 비용을 없애기 위한 것.
- **미수행: 런타임 검증** — OpenScreen이 이 머신에 설치돼 있지 않아 실제 녹화·렌더를 돌리지 못했다. 명령·플래그·JSON 형태는 저장소 `docs/cli.md` 원문에 대조했고, 정합성 검사(`skill-manifest.py --check`, 스킬 28개)는 통과했다.

## [4.5.1] - 2026-09-03

**라우팅 가드 1건** — 디자인 생성 요청이 UI 자동화로 새는 경로를 막는다. 라우팅 감사에서 발견했다.

### Fixed
- **RESOLVER #2 (UI 자동화)** — 맨 단어 `화면·UI·버튼·클릭`이 #16 Design의 구(`UI 만들어줘`)와 #26 SEED의 구(`seed 컴포넌트`)를 부분 매치하고 순서상 위에 있어, "SEED로 버튼 컴포넌트 만들어줘"가 `sj-automation`으로 갈 수 있었다. #16은 #26 예외를 명시했지만 **자기보다 위의 #2에 먹히는 경로는 어느 칸에도 없었다** — 구제 수단이 모호성 규칙 1(행위 우선)뿐이라 모델 판단에 의존했다. #2 제외 조건에 "생성 동사가 UI 명사에 직접 걸리면 → #16/#26"을 추가했다.
- 제외는 좁게 잡았다. 만드는 대상이 스크립트·매크로면(`화면 클릭하는 매크로 만들어줘`) #2를 유지한다 — 자동화 요청까지 같이 흘려보내면 이번 수정이 반대 방향 결함이 된다.

### Added
- **행동 테스트 케이스 I** (`docs/superpowers/fixtures/behavior/README.md`) — 태스크 `SEED로 버튼 컴포넌트 만들어줘`, 단언은 sj-seed 도달 + sj-automation 미개입. 맨 단어 우선으로 퇴화한 구현은 반드시 실패한다. sj-company는 이제 케이스 F·I 둘을 갖는다.

### Notes
- 커버리지 표의 drift 2건 정정 — `26개 스킬` → `27개`(sj-seed 추가 후 갱신 누락), 결과 기록 절 `세 케이스` → `각 케이스`(케이스가 8개가 된 뒤 남은 표기).
- friction 1건 기록(trigger5 — 지시받은 규칙 자체가 틀렸음을 발견).
- **미수행: 케이스 F·I 런타임 실행** — 서브에이전트 디스패치가 필요해 이번 변경에서는 돌리지 않았다. 표 추적만으로 검증했다.

## [4.5.0] - 2026-09-01

**당근 SEED 디자인 시스템 배선** — 디자인 시스템이 있는 프로젝트에서 에이전트가 색·폰트·간격을 발명하는 경로를 막는다. 자유 디자인(sj-design)의 반대편 경로다.

### Added
- **`sj-seed` 스킬** (`/seed`, `/sj-seed`, `/당근디자인`) — 당근 SEED(`seed-design.io`, Apache-2.0)로 UI를 조립한다. 공식 절차는 복제하지 않고 **MCP(`@seed-design/docs-mcp`, 권장) → 벤더 `seed-design` 스킬 → llms.txt 인덱스** 3단으로 위임한다. 사본은 반드시 낡기 때문이다.
- **RESOLVER #26 (SEED 디자인)** — #16/#17(Design·Design Shotgun)에 "SEED 키워드 또는 대상 워크스페이스에 `@seed-design/*` 직접 의존성이 있으면 → #26" 예외를 달았다. 행 번호 재정렬 없이 기존 전방 참조 패턴을 따랐다.

### 왜 sj-design으로 충분하지 않은가
sj-design은 레퍼런스에서 DNA를 추출해 hex를 커밋 선언한다. **디자인 시스템 프로젝트에서 그 행동은 그 자체로 결함이다** — 시스템이 이미 정한 값을 에이전트가 다시 정하는 것이므로. sj-seed는 같은 요청을 정반대 계약으로 처리한다: 시안 3안의 의미가 *비주얼 방향 3가지*에서 *같은 토큰 위 레이아웃·밀도 3가지*로 바뀐다.

### 볼트 배선 (Step 0 — 생략 불가)
- **취향 프로필을 `preserve` 모드 실행 계약으로 필수 선행 로드.** 우선순위는 프로필 §0 그대로 — ① 태스크 명시 지시 → ② SEED 공식 토큰·컴포넌트 → ③ `[CONFIRMED]` 취향(시스템이 정하지 않은 선택에만).
- **충돌 시 자동 교정 금지**를 그대로 승계했다. SEED 기본값과 취향이 부딪히면 전역 CSS로 덮지 않고 공식 token·theming API 안에서의 교정 범위를 보고하고 결정을 받는다 — 프로필이 2026-07-12 "스타일 덧씌우기 → 시스템 파괴"로 기록한 실패다.
- **UI 변경 예산 0**(새 color token·theme override·테마 진입점·primitive 외형 수정)을 계약에 명시하고, 완료 게이트는 프로필 §5 트립와이어를 **참조**한다(복제하지 않는다 — 프로필이 정본).
- 볼트 `SEED 디자인 시스템.md`의 **적합/부적합 판단표를 게이트로 승격**했다. 데스크톱 대시보드·폼 헤비 앱, AI 채팅 전용 UI는 코드 전에 부적합을 알린다 — 맞지 않는 시스템을 억지로 끼우면 결국 임의 CSS로 메우게 되고 그게 이 스킬이 막으려는 실패다.

### Notes
- 벤더 스킬은 `.gitignore` 대상이고 핀만 `skills-lock.json`으로 추적한다(node_modules/lockfile 패턴). 셋 중 하나도 없으면 llms.txt 직독으로 **비차단** 진행하고 `미수행:`을 기록한다.
- React↔Lynx 확정 전 코드 작성 금지. **불확실할 때 React 기본값 금지** — Lynx 프로젝트에 React 코드를 심는 실패를 막는다.

## [4.4.0] - 2026-08-28

**행동 회귀망 확장** — v4.3.0이 남긴 "행동 테스트를 만들 수 없는 스킬" 항목을 푼다. 막고 있던 건 계약 한 줄이었다.

### Added
- **출력 캡처 계약** (`noninteractive.md`) — `SJ_OUTPUT_FILE`이 설정돼 있으면 사용자에게 보이는 보고를 그 경로에도 쓴다. 화면 출력은 평소대로, 캡처는 추가다. sj-company(라우팅 결정)와 sj-secretary(상태 보고)는 산출이 화면 텍스트뿐이라 행동 테스트가 무엇도 단언할 수 없었고, 그래서 회귀망 밖에 있었다. 이게 없으면 **"행동 테스트가 없는 스킬"과 "만들 수 없는 스킬"이 구별되지 않는다.**
- **행동 테스트 3케이스 추가** — 케이스 F(sj-company: 키워드가 아니라 행위로 라우팅하는가 — 2026-06-22 friction에 기록된 실제 마찰), 케이스 G(sj-secretary: 수신함 건수 표시 + 읽기 전용 불변식), 케이스 H(docs-organize: 공유 도메인 모듈은 올리고 범용 기반은 올리지 않는가).

### Changed
- 커버리지 경계표 갱신 — 26개 중 행동 테스트가 있는 스킬 **4개 → 7개**. sj-tech-lead는 서브에이전트 디스패치가 필요해 미커버로 남기고 이유를 명시.

### 픽스처 진단성 (양방향 확인)
- **H는 빈도만 보는 규칙이 반드시 틀리도록 설계**했다 — 범용 `utils/format`이 3회, 도메인 `notify/order-notify`가 2회로 **범용 쪽 빈도가 더 높다**. 판별이 "이 모듈만 고치는 버그 수정이 있었을 법한가"가 아니라 빈도로 퇴화하면 여기서 걸린다.
- **G의 읽기 전용 단언은 실제로 변경을 잡는다** — 파일을 일부러 고쳐 md5 대조가 반응하는 것까지 확인했다.
- **F는 키워드와 행위가 서로 다른 방향을 가리키는 태스크**를 쓴다. 키워드 단독 매칭으로 퇴화하면 잡힌다.

## [4.3.0] - 2026-08-28

**하네스 자체 개선 10건** — v4.2.0까지가 기능 지도를 만들고 굳히는 일이었다면, 이번은 그 작업이 드러낸 하네스의 약점을 메운다. 대부분 실제로 물린 마찰에서 나왔다.

### Added — 관측과 회귀
- **볼트 절차 문서 버전 관리** (`obsidian-context.md`) — 볼트 루트에 로컬 git(원격 없음), `.gitignore`로 개인·고객사·대외비 전부 차단하고 `00_SYSTEM`·`20_실행`만 열었다. 플레이북은 하네스 절차의 정본인데 저장소 밖이라 어떤 diff에도 안 잡혔고, 볼트를 건드리는 태스크마다 "리포트에 전문 복기 / 리뷰어는 실제 파일 열기"를 따로 지시해야 했다 — 작업의 절반이 리뷰 사각지대였다.
- **비대화형 실행 계약** (`noninteractive.md` 신설) — 사용자 없는 실행은 질문 대신 가정 + `## 가정` 기록, 되돌릴 수 있는 선택은 좁은 쪽. **사람 게이트는 가정하지 않는다** — PR 머지·배포·파괴적 작업·외부 발송은 `보류: 사람 승인 필요`로 남기고 나머지를 끝낸다. 비대화형이 "전부 예"가 되면 안전장치가 아니라 우회로다.
- **행동 테스트 2케이스 추가** — 케이스 D(sj-pm 완료 조건이 기계 검증 가능한 형태인가), 케이스 E(구스키마 섞인 friction 로그를 크래시 없이 읽는가). 픽스처 README에 **커버리지 경계표**를 명시 — 26개 중 행동 테스트가 있는 건 4개고 나머지는 구조 검사만 받는다.
- **의존 진위 표본 검사** (`feature-map.md`) — sj-qa가 판정 시 `의존` 엣지 1개를 무작위로 골라 실제 코드와 대조. 반증되면 LOW, 판단 불가면 `미확인`. 전수 검증은 불가능하지만 실행이 쌓이면 커버리지가 오른다.

### Fixed
- **friction 로그가 굶던 문제** — 기록을 판단("마찰을 느꼈나")에서 **관측 트리거 5종**(미수행 기록·수정 2회+·도구 우회·리뷰 Critical/Important·**지시 자체가 틀렸다는 발견**)으로 바꾸고, 체크포인트를 완료 보고 직전으로 고정. "마찰 없음" 항목은 만들지 않는다.
- **retro의 friction 조회 레시피가 죽어 있던 문제** — 로그 11건이 스키마 4가지로 갈려 2건에 `severity`가 없었고, 컨벤션이 문서화한 조회가 `KeyError`로 크래시했다. **로그가 비어 있는 것보다 먼저인 문제였다** — 채워도 읽히지 않았으므로. append-only 원칙대로 과거를 고치지 않고 읽는 쪽이 흡수하게 했다.
- **triage 수신함을 읽는 곳이 없던 문제** (`sj-secretary`) — sj-loop과 docs-organize가 쓰고 컨벤션 두 곳이 정책으로 참조하는데 소비자가 코드에 없었다. 기각된 하네스 제안과 미처리 항목이 아무도 안 보는 파일로 쌓이고 있었다.

### Changed
- **docs-organize 2차 훑기** — 라우트에서만 출발하면 여러 기능이 공유하는 라우트 없는 코드를 통째로 놓친다(필드 검증에서 실증). import 빈도를 훑되 빈도만으로 올리지 않는다 — 상위는 `ui/button`·`types/result` 같은 범용 기반이고 그걸 올리면 지도가 더 나빠진다. 판별 질문은 "이 모듈만 고치는 버그 수정이 있었을 법한가". 그리고 미매핑에 "페이지가 아니라서 제외"라고 쓰는 것을 금지한다 — 놓친 기능이 검토된 것처럼 보인다.
- **리뷰 깊이를 태스크 성격에 맞춘다** (`reviewer-diversity.md`) — 실측: 태스크별 리뷰 6회가 3건을 잡는 동안 최종 교차 리뷰 1회가 블로킹만 3건. 받아쓰기 태스크는 가볍게, 판단형·계약 변경은 정식으로. **교차 파일 모순은 개별 리뷰가 원리적으로 못 본다.**

### Removed
- 저장소 루트의 고아 `test-scenario/SKILL.md` (v2.1.0, 2026-05) — 정본은 `skills/test-scenario/SKILL.md`(v2.2.1). 두 벌이 공존하면 다음 사람이 어느 쪽을 고칠지 알 수 없다.

## [4.2.0] - 2026-08-27

**기능 지도 경화** — v4.1.0이 지도를 만들었다면 이번은 그 지도를 믿을 수 있게 만든다. 미검증이던 데이터에 가드를 붙이고, 발동 경로를 넓히고, 하네스가 처음으로 자기 행동을 회귀 테스트할 수 있게 한다.

### Added — 가드
- **검사 8 (기능 지도 무결성)** — `scripts/skill-manifest.py`. 이 저장소 자신의 `docs/FEATURE-MAP.md`에 대해 ① 경로 실존 ② **의존 참조 무결성**(의존 칸이 가리키는 ID가 실제 행인가) ③ **표↔mermaid 엣지 일치**(표가 정본) ④ 칼럼이 어긋난 행이 조용히 누락되지 않는지를 상시 검사한다. 대상 프로젝트용으로는 스크립트 설치 없이 컨벤션에 bash 2종을 제공.
- **검사 9 (플레이북 배선 존재)** — 볼트 플레이북 5종(sj-spec·sj-tech-lead·sj-qa·sj-company·sj-retro)의 기능 지도 배선 마커가 살아 있는지 검사한다. 볼트가 없으면 조용히 스킵(비차단). 배선의 *존재*만 보고 *동작*은 보지 않는다 — 그건 행동 픽스처의 몫.

### Added — 자기 회귀망
- **행동 테스트 픽스처 3케이스** (`docs/superpowers/fixtures/behavior/`) — 지도 있음(역방향 의존 지목)·지도 없음(비차단 폴백)·낡은 지도(LOW이지 판정 하향 아님). 실행 절차 README 포함. **기대 결과를 실행 에이전트에게 알리지 않는다** — 알리면 테스트가 받아쓰기가 된다.
- **sj-retro Step 5b 배선** — 기능 지도 배선을 건드리는 하네스 변경 제안은 구조 검사만으로 "회귀 통과"라 말할 수 없다. 3케이스를 돌리고, 하나라도 실패하면 채택 후보 아님, 못 돌리면 `미수행:` 기록(fail-closed). 채택은 여전히 사람 게이트.

### Added — 발동 경로
- **sj-company Small 경로에 지도 읽기** — 구현 계획과 구현 사이에서 변경 대상 파일이 속한 기능을 찾고, 그 기능을 `의존` 칸에 적어둔 다른 행(= 깨질 수 있는 기능)을 한 줄로 알린다. Tiny는 제외(플레이북의 "과정 의식 금지"). 기존에는 sj-spec만 지도를 읽어 Medium 이상에서만 발동했다.

### Added — 실제 검증
- **필드 리포트** (`docs/superpowers/plans/2026-08-27-feature-map-field-report.md`) — 라우트 128개 Next.js 앱에 55행 지도를 생성하고 실제 `fix:` 커밋 3건으로 대조. **구조적 한계 실증**: 라우트가 없는 횡단 인프라(`src/lib/notify/` 등)는 라우트 우선 스캔에 잡히지 않으며 `## 미매핑` 후보로도 오르지 않는다 — 실제 버그가 그 지점을 고쳤으나 지도는 안내하지 못했다. 다음 개선의 1순위.

### Changed
- `_conventions/feature-map.md` — 화살표 방향·폐기 행 처리에 이어, LOW 규칙이 **대상 프로젝트의 QA 판정 표면**에 적용된다는 점과 이 저장소 자신의 지도는 검사 8이 릴리즈 가드로 exit 1을 낸다는 예외를 명시. **의존 관계가 실제로 참인지는 여전히 기계가 확인할 수 없다**는 한계도 명문화.

## [4.1.0] - 2026-08-27

**기능 지도·추적성 층** — 기능 하나의 정밀도(수직)는 스펙이 이미 다뤘지만, 기능들이 서로 어떻게 엮이는지(수평)를 규정한 규칙이 없었다. `docs/FEATURE-MAP.md`를 대상 repo에 두고 네 스킬에 배선했다: sj-spec(구현 전 `## 영향 범위` — 의존 + 역방향 의존을 기능 ID로 지목), sj-tech-lead(Dispatch Card `[IMPACT]` 필드로 전달 + 구현 후 행 갱신·흐름도 재생성), sj-qa(drift 검사 + FAIL/CONDITIONAL 시 `## 의심 지점`에 기능 ID·파일 경로 명시), docs-organize(기존 프로젝트 최초 생성, 재실행 시 미매핑 후보 나열). 표가 정본이고 mermaid 흐름도는 파생. 지도 불일치는 FAIL이 아니라 LOW 경고, 지도가 없으면 어떤 스킬도 멈추지 않는다.

### Added
- **기능 지도 컨벤션** — `skills/_conventions/feature-map.md` 신설. 칸 규칙(ID 영구 보존, 핵심 파일 최대 3개 공백/쉼표 구분, 테스트 없으면 "없음" 명시, 의존은 단방향만 저장), 기계 검증 가능한 drift 검사 명령, 갱신 시점 표를 정본으로 규정.
- **sj-spec `## 영향 범위` 절** — 지도가 있으면 의존·역방향 의존 기능을 ID로 지목, 없으면 `미수행: FEATURE-MAP 없음`을 기록하고 계속 진행.
- **sj-tech-lead 영향 전달 + 지도 갱신** — Dispatch Card `[IMPACT]` 필드가 스펙의 `## 영향 범위`를 서브에이전트에 전달(의존·역방향 불릿을 기능 ID로 옮기고, 매칭되는 회귀 확인 대상 테스트 경로를 붙이는 결합 규칙 포함), 구현 후 지도 행 갱신 + 흐름도 재생성.
- **sj-qa drift 검사 + 의심 지점** — 지도가 있으면 drift 검사를 실행하고, FAIL/CONDITIONAL 시 판정문 `## 의심 지점`에 기능 ID + 파일 경로를 명시. 지도 없음/깨끗함을 구분하는 가드(`MAP=absent`)를 둔 sj-qa 전용 변형은 의도된 것으로 컨벤션에 명문화.
- **docs-organize 지도 최초 생성** — Phase 3에서 `docs/FEATURE-MAP.md`를 생성(기존 지도는 통째로 덮어쓰지 않고 미매핑 후보만 추가), 건강 점수 체계는 비간섭.
- **sj-design 에셋 라이선스 게이트** (취향 프로필 C15) — 폰트·아이콘·이미지를 저장소에 반입하기 전 라이선스를 파일에서 직접 확인한다(폰트는 name 테이블 ID 13·14). 상용 파운드리 EULA·출처 불명이면 구현하지 않고 OFL 대체안을 제안하며, 확인 근거는 에셋 디렉터리 README에 남긴다.
- **설계 스펙** — `docs/spec/2026-08-27-feature-map-traceability.md`. 경쟁 하네스 4종(spec-kit·OpenSpec·BMAD·claude-code-harness) 조사와 불변식·트레이드오프·완료 조건 8개를 담은 이 기능의 설계 근거.

### Security
- `.gitignore`에 `docs/si/` 추가 — sj-dev-si 산출물(**대외비** 표기 SI 문서 5종)이 공개 저장소에 커밋되는 경로를 차단. 산출물은 클라이언트 프로젝트 저장소에 있어야 한다.

## [4.0.0] - 2026-08-07

**옵시디언 중심 하네스 전환** — 역할 스킬의 절차 정본을 SKILL.md에서 옵시디언 볼트로 옮긴 구조 전환(메이저). 지식·절차·경험이 볼트 한 곳에서 순환하고, 절차 수정은 재배포 없이 플레이북 편집으로 끝난다.

### Changed — 플레이북 구조 (breaking)
- **역할 스킬 13개를 얇은 디스패처로 전환** (sj-company v4.0.0 · sj-pm v3.0.0 · sj-design v4.0.0 · sj-tech-lead v3.0.0 · sj-qa v3.0.0 · sj-spec v2.0.0 · sj-investigate v2.0.0 · sj-cso v2.0.0 · sj-ship v2.0.0 · sj-retro v2.0.0 · sj-secretary v4.0.0 · sj-marketing v2.0.0 · sj-dev-si v2.0.0). SKILL.md 합계 약 4,600줄 → 약 700줄. 각 SKILL.md에는 플레이북 로드 커널 + 불변 산출물 계약 + 최소 계약 폴백(볼트 부재 시 비차단)만 남는다.
- **절차 정본은 볼트 `20_실행/플레이북/{스킬}.md`** (13개 신설, 기존 절차 충실 이관). 역할→플레이북+지식 폴더 라우팅은 볼트 `00_SYSTEM/START-HERE.md` "하네스 역할 라우팅" 섹션이 정본.
- **학습 환류 볼트 일원화** — `*-context.md`(pm/dev/qa/design) 신규 append 폐지(읽기만 허용). 인사이트는 볼트 `30_경험/검증된패턴|실패사례|ADR`(범용)·`40_프로젝트/{프로젝트}/`(프로젝트 한정)로. notability 게이트·`[run:RUN_ID]` 인용 형식·PII 마스킹 유지. tech-lead의 `~/.claude/skills/learned/` 신규 기록도 볼트 30_경험으로 통합(레거시는 폴백 읽기).
- **컨벤션 개정**: context-curation(볼트 일원화), obsidian-context(플레이북 로드 규칙 + 플레이북은 신뢰된 절차 문서 예외 — 단 SKILL.md 불변 계약을 뒤집을 수 없음), pii-masking(적용 지점 갱신).
- 불변: 파이프라인 계약(`.state/` 산출물 경로·형식, RUN_ID, Judge 독립성, 사람 게이트, archive-only), RESOLVER 라우팅 키워드, 도구 배선형 스킬 13개(law·gpt·seo·automation·loop·agent-* 등)는 기존 구조 유지.

### Added — 자기개선 하네스 원칙 (Lilian Weng harness engineering 반영)
- **self-harness 컨벤션 확장**: 약점의 단일 파일 귀속(AHE 구성 요소 관찰 가능성), 편집 기록 5필드(실패 증거·추정 원인·수정 대상·예상 개선·회귀 위험), **제안 원장**(볼트 `40_프로젝트/S-skills/하네스-제안-원장.md` — 기각 후보도 보존, 재제안 금지), **편집 금지 표면**(평가기·QA 판정 규칙·사람 게이트 문구는 루프 밖 — 보상 해킹 차단).
- **sj-qa Fail-closed 게이트**: 실행 못 한 완료 조건 항목이 하나라도 있으면 PASS 불가 — `미수행: {이유}` 명시 후 CONDITIONAL 상한. 불완전한 검사가 전체 성공으로 보고되는 경로 차단.

## [3.14.0] - 2026-07-31

### Added — sj-law (한국 법령 조회)
- **sj-law** v1.0.0 — [korean-law MCP](https://github.com/chrisryugj/korean-law-mcp)(법제처 42개 API → 10개 도구) 연동 스킬. 법령·판례·행정규칙·자치법규·조약·해석례를 원문으로 조회한다.
  - **환각 게이트가 설계 중심**: LLM이 법률 도메인에서 내는 가장 비싼 오류는 "그럴듯한 조문 번호"다. 산출물에 나가는 인용은 내보내기 전 `legal_analysis(mode=verify_citations)`를 통과시키고, `✗ NOT_FOUND`는 번호를 고쳐 재시도하지 않고 문장을 지운 뒤 원 조문을 다시 조회한다. **`⚠ 법령명 불명확`을 통과로 읽지 않는다** — 검증 실패보다 검증 미가동이 위험하다(upstream v4.9.0이 같은 진단으로 표기 3종을 고쳤다).
  - **판례 생사 확인**: 근거로 인용하는 판례는 `cite_check`로 변경·폐기 여부 확인. 조례는 `ordinance_radar`로 근거 상위법 개정 대조.
  - **라우팅 비용 규약**: 조문 하나 질문에 체인 도구(`legal_research`)를 부르지 않는다 — `search_law`+`get_law_text` 2콜로 끝낸다.
  - **인용 한도 예외 명문화**: [citation-limits](skills/_conventions/citation-limits.md)의 15단어 제한을 법령·판결·고시 **원문에는 적용하지 않는다**(저작권법 제7조 비보호 대상, 축약이 오히려 위험). 법률 해설서·논문·뉴스 등 2차 저작물에는 그대로 적용.
  - **키 취급**: 법제처 인증키(LAW_OC)를 대화로 받지 않고 사용자가 터미널에서 직접 등록 — 전사 로그 잔류 방지. 미등록 시 발급·등록 안내 후 정지하며, 추측으로 대신 답하지 않는다.
  - 면책 문구 필수 — 1차 자료 조회이지 법률 자문이 아니다.
- **RESOLVER** #25 추가. #24(GPT 자문)에 제외 조건 — "법령 리서치 해줘"는 GPT가 아니라 법제처 DB로 간다.

## [3.13.0] - 2026-07-22

전체 스킬 리뷰(2026-07-22, 61건 발견)의 HIGH 14건 + 주요 MEDIUM을 수정. 진단된 공통 원인은 **층간 drift** — 스킬 본문은 진화했는데 그것을 참조하는 주변부(라우터 키워드, 상태 파일 경로, frontmatter, 가드 스크립트)가 따라가지 못한 것. 이번 릴리즈는 그 drift를 메우고, 같은 drift가 다시 생기지 않도록 가드를 넓혔다.

### Fixed — 파이프라인 계약
- **sj-tech-lead** v2.9.0 — 7a-1 적대 검증 3렌즈가 모두 `.state/dev/security.md`에 써서 서로를 덮어쓰고, security가 구현자로도 참여한 사이클이면 Result Card(변경 파일 목록)까지 소실되던 문제. 리뷰 산출을 `_review-security[-{lens}].md`로 분리하고, `.state/dev/`의 `_` 프리픽스 파일은 Result Card가 아니라는 규약을 명문화(Result Card 순회·참여 역할 집계·재진입 스킵·sj-qa 참조 모두 반영).
- **sj-company** v3.9.1 — Large·xLarge 경로가 `task.txt`를 갱신하지 않아 직전 Medium 사이클의 `[HINT:]`·`[SPEC:]`가 이번 Dispatch Card에 주입되던 문제. 두 경로 모두 태스크 시작 시 갱신 단계 추가.
- **work-card-protocol.md** — dev-summary 소비자로 sj-qa를 명시해 Judge 독립성 컨벤션과 모순되던 표 수정 + `_` 프리픽스 규약·리뷰 산출 파일 등재.

### Fixed — harness 상태 감지
- **harness** v2.5.0 — (1) pw-loop 상태를 존재하지 않는 `cycle.txt`에서 읽어 항상 `NOT_STARTED`이던 문제를 pw-loop v2 계약(기능·시나리오 단위)으로 재배선. (2) 원격 태그 regex가 `v` 프리픽스 태그(실제 전부)를 못 잡아 업그레이드 감지가 죽어 있던 문제 수정 — 실측 검증. (3) 시나리오 카운트가 `maxdepth 1`을 봐서 `GENERATED` 상태에 도달 불가하던 문제를 `scenarios/scenarios.md` 단일 파일 계약으로 수정. (4) `grep -c … || echo 0` 이중 출력 제거.
- **skills/VERSION** — 3.3.1에 정체돼 설치 버전을 오보고하던 파일을 릴리즈 범프 대상으로 편입.

### Fixed — 라우팅
- **RESOLVER** — (1) sj-loop(#22) 트리거가 상위 PC 자동화(#3)에 항상 선점돼 도달 불가하던 문제: #3에 루프 제외 조건 + 두 행의 구분 기준(일회성 스크립트 vs 판단하며 반복하는 루프) 명시. (2) #13 Canary의 "상태 확인"이 과광범해 "프로젝트 상태 확인"이 프로덕션 모니터링으로 가던 문제: 배포·프로덕션 맥락 한정으로 축소하고 #18(비서)에 이관.
- **sj-marketing** v1.2.1 — frontmatter가 폐기된 totaro-seo로 라우팅을 선언해 본문·RESOLVER와 어긋나던 문제 수정.

### Fixed — 계약 충돌·도구 선언
- **sj-design** v3.5.0 — (1) 거부 프로토콜 REJ-2가 다크 방향을 강제해 "라이트 고정" 프로필과 정면 충돌하던 문제: 대비를 라이트 안에서 만들도록 수정. (2) preserve 모드가 판별만 하고 실행 경로가 없어 무조건 타 브랜드 DNA 3종 시안(C12 덧씌우기 금지 위반)으로 흐르던 문제: 공식 API 내 최소 변경 3안 경로 추가. (3) 신규 요청 "새로 디자인해줘"가 거부로 오인돼 `design-banned.md`를 오염시키던 문제: 선행 시안 존재를 전제 조건으로 명시.
- **sj-seo** v1.1.0 — allowed-tools에 브라우저 계열이 없어 "브라우저 열고 클릭·제출"이 도구 계약상 실행 불가하던 문제: 선언 보강 + MCP 도구 런타임 로드(ToolSearch) 절차 명시, 실패 시 수동 절차 전환.
- **obsidian-writer** v1.1.0 — 하네스 정본 볼트(`$OBSIDIAN_VAULT_DIR`)를 탐지 후보에 넣지 않아 읽기(obsidian-context)와 쓰기가 다른 볼트를 향하던 순환 단절 수정.
- **docs-organize** v1.2.0 — Phase 7이 승인 없이 sj-company를 자동 투입해 "문서만 정리해줘"가 매번 전체 파이프라인을 기동하고 harness 귀환과 충돌하던 문제: 사람 게이트(종료/치유/개발 3지 선택)로 전환.

### Fixed — 정직성·안전
- **sj-cso** v1.2.0 — 보고서에 `## 미수행 검사` 슬롯이 없어 스킵이 통과처럼 읽히던 문제(정직 산출 계약 커널 ② 미배선) 수정.
- **sj-qa** v2.5.0 — (1) canary/benchmark 모드에 최우선 진입 게이트가 없어 Step 1~9를 먼저 탈 위험 제거. (2) Canary Step 3 콘솔 체크가 env 미전달·모듈 해석·top-level await 3중 문제로 죽은 코드이던 것을 실행 가능하게 수정하고 미수행 보고 경로 추가.
- **sj-investigate** v1.1.1 — 커밋되는 영속 파일 `investigate-log.md`에 PII 마스킹이 미배선이라 토큰이 git 이력에 영구 잔류할 수 있던 문제 수정.
- **untrusted-content 배선** — README가 선언한 5개 중 실제 참조는 2개뿐이던 공백을 메움: test-scenario(외부 `[결과]` 블록 파싱), pw-loop(DOM·콘솔), sj-marketing(레퍼런스 수집), sj-tech-lead 7a-1-gpt(GPT 응답은 1표와 결함 목록만, 결함은 저장소에서 실재 확인 후 기록).
- **friction-log** — redact()가 `private_key`·`Bearer` 토큰을 놓치던 패턴 보강.

### Fixed — 문구·구조
- **sj-secretary** v3.1.2 — "어떤 파일도 수정하지 않는다" 오버클레임 정정(자체 인덱스 캐시는 예외로 명시).
- **sj-ship** v1.2.0 — 존재하지 않는 `/sj-canary` 안내를 `/canary`로 정정, 정의되지 않던 "ship 로그" 실체 지정(`ship-log.md`), sj-qa canary와 중복인 도달 불가 canary 섹션 제거.
- **sj-spec** v1.1.0 — 6문항을 AskUserQuestion 1회로 받게 해 도구 한도(4문항)상 실행 불가하던 절차를 평문 제시 + 필요 시 4문항 확인으로 수정.
- **sj-automation** v2.0.1 — `uname -s`로 Windows를 감지하려던 오류를 `platform.system()` 우선으로 수정.
- **sj-retro** v1.4.1 — Step 5b가 `loops/*-state.md`(루프 런타임 상태)를 "과거 통과 시나리오"로 착각하던 경로 수정.

### Fixed — 중복·블로트 (LOW)
- **sj-dev-si 이중 관리 해소** — `skills/sj-dev-si/SKILL.md`와 `agents/sj-dev-si.md`가 각각 850줄짜리 문서 템플릿 사본을 들고 있었고, 2026-05-21의 두 갈래 커밋이 한쪽에만 적용되며 같은 문서 유형의 스키마가 갈렸다(`a5da54a`는 agent에만 → requirements 필드 확장·demo 핀 어노테이션·SLA, `9a94a02`+`3f9baf2`는 skill에만 → 결과보고서 재구성·내부 경로 노출 방지, `f91b9cf`는 skill에만 → 견적서). 커밋 출처대로 통합해 `skills/sj-dev-si/references/document-templates.md` 단일 사실로 추출하고 양쪽이 참조하도록 변경. 함께 어긋나 있던 Self-Review 체크리스트도 같은 파일로 통합 — 템플릿과 체크리스트는 같이 움직이는 지식이다. 두 파일 합계 2110줄 → 283줄.
- **sj-automation 인라인 템플릿 추출** — Step 3의 OS별 구현 템플릿 459줄을 `references/templates-{script,ui,native-app}.md`로 분리하고 카테고리별 라우터만 남김(745줄 → 298줄). Swift 5.6에서 제거된 `swift package generate-xcodeproj` 정정.
- **Result Card 헤더 스키마 이원화** — 명세(`# {role} Result —`, `## 미해결 이슈`)와 실제 에이전트 7종이 쓰는 형식(`# {Role} Output —`, `## 알려진 제약 / 후속 작업`)이 달라, Tech Lead 재디스패치 판단이 존재하지 않는 섹션을 찾고 있었다. 명세를 실물에 맞추고, 그 섹션이 없던 4개 에이전트(data·database·security·si)에 추가해 계약을 실재하게 만듦.
- **sj-dev-security 리뷰어 모드 독립성** — 리뷰 대상 로드가 `security.md`만 제외해, 새로 분리된 `_review-security-{lens}.md`를 읽으면 7a-1 3렌즈가 서로의 결론을 보게 되는 앵커링 위험. `_` 프리픽스 전체 제외로 수정.
- **sj-design `/review` 트리거 충돌** — 범용 `/review`(GitHub PR 리뷰)와 이름이 겹쳐 디자인 리뷰 의도가 빨려가던 것을 `/design-review`로 변경.
- **sj-retro 회고 창 계산** — (1) `HEAD~7`은 "커밋 7개 전"이지 "7일 전"이 아니라 회고 기간과 어긋나던 것을 기간 경계 커밋 기준으로 수정. (2) `git --since`가 시각 없는 날짜를 "그 날짜의 현재 시각"으로 해석해 경계일 오전 커밋이 통째로 누락되던 문제를 자정 고정으로 수정(실측 재현·검증). (3) 정의되지 않은 채 보고서 템플릿에만 있던 `{PW_TARGET}`을 PROJECT.md `pw_target`에서 읽도록 정의.
- **sj-agent-dev** — 빈 `scripts/`·`assets/` 디렉토리 제거.
- **CLAUDE.md** — sj-dev-si 설명 3곳에서 누락돼 있던 견적서·주간 보고서 보강.

### Added
- **scripts/skill-manifest.py** — `skills/VERSION` ↔ `package.json` 정합 검사 추가. 이번 리뷰에서 발견된 drift 중 가드 사각지대였던 항목부터 메움.
- **.gitignore** — 루프 런타임 상태·디자인 드래프트·archive 백업을 무시 대상에 추가(그동안 untracked 방치).
- **CHANGELOG** — 누락돼 있던 v3.12.0 항목을 릴리즈 커밋에서 복원.

## [3.12.0] - 2026-07-15

사람이 읽는 산출물의 품질을 계약으로 만든 릴리즈. 완료 보고가 diff 나열이면 사람 게이트는 고무도장이 되고, 판정·회고가 `.state/`에만 남으면 다음 사이클이 그걸 못 읽는다.

### Added
- **literate-report 컨벤션** — 완료 보고·PR 본문은 배경(변경 전 동작)→의도(한 문장)→읽기 순서→세부 순으로 쓴다. sj-tech-lead Step 10·sj-ship PR 본문 배선.
- **obsidian-output 컨벤션** — 사용자가 읽는 보고서형 산출물을 볼트 `40_프로젝트/{프로젝트}/보고서/`에 정리본으로 저장. 기존 프로젝트 폴더 매칭(영문↔한글 표기 차이 포함) 우선, 없으면 신규 생성. sj-tech-lead·sj-qa·sj-retro·sj-investigate·sj-cso·sj-ship 배선.
- **sj-investigate Step 4b 이해 도구 옵션(마이크로월드)** — 상태 변화 추적형 문제·검증 반복 실패 시 사람이 직접 탐색할 일회용 도구 제작을 1회 제안.
- **sj-design v3.4.0** — 볼트 취향 프로필을 실행 계약으로 필수 선행, 리뷰 모드에 프로필 §5 게이트.
- **sj-retro v1.4.0 Step 4c** — 취향 프로필 신선도 점검(이번 주 디자인 거부/승인의 프로필 승격 후보 나열, 편집은 사람 게이트).

### Changed
- README에 옵시디언 배지 + "하네스 + 옵시디언(읽기/쓰기 순환)" 정체성 반영.
- 버전: tech-lead 2.8.0 / qa 2.4.0 / retro 1.4.0 / ship·investigate·cso 1.1.0.

> 이 항목은 v3.13.0 작업 중 누락이 확인되어 릴리즈 커밋(`6b34432`)에서 복원했다.

## [3.11.0] - 2026-06-20

codex(GPT) 교차모델 리뷰로 하네스를 전수 점검하고, 발견을 Claude가 코드로 검증해 실재하는 파이프라인 계약 빈틈을 수정. 핵심 진단: 원칙은 문서에 있으나 **기계로 강제되지 않던** 지점들 — 완료조건 게이트·PII 마스킹·RUN_ID 추적·커버리지 차단이 산문 선언에 그쳤다. 산문이 아니라 가드가 계약을 지킨다.

### Fixed
- **sj-company** v3.8.1 — (1) Medium 경로가 `pm-brief.md`(완료 조건 포함)를 생성하지 않아 QA 완료조건 게이트가 통째로 스킵되던 문제 수정 — 이제 Large와 동일 스키마로 생성. (2) 마이그레이션 블록이 `.state`를 통째 archive하며 방금 만든 `current-run.txt`까지 삭제해 RUN_ID 추적이 끊기던 문제 — archive 후 활성 위치에 복원.
- **sj-qa** v2.3.1 — (1) `pm-brief`/완료 조건이 없으면 PASS 불가(CONDITIONAL 상한) 게이트 추가 — 검증 기준 없는 PASS 차단. (2) verdict를 pw-loop보다 먼저 확정해 Playwright 실패가 판정에 반영되지 않던 문제 — pw 결과→verdict 역전이(미달=CONDITIONAL, 실패=FAIL, archive 재생성) 강제.
- **sj-ship** v1.0.3 — "커버리지 미달 시 예외 없이 block" 선언과 실제 "그냥 진행 묻기"가 정면 충돌하던 문제 — 커버리지 수치 파싱(파싱 실패=미달 간주) + 기본 차단 + 예외는 사람 승인·사유 기록 시에만 진행으로 선언·실행 일치.
- **sj-retro** v1.2.1 — "기본은 현재 프로젝트"라면서 `find ~`로 홈 전체를 탐색하던 모순 — 기본 cwd 한정, `/retro global`일 때만 홈 탐색(프라이버시·성능).
- **_conventions/friction-log** — PII 마스킹이 주석 선언만 있고 canonical 레시피 코드엔 없던 문제 — 실제 `redact()`(Bearer·secret·token·JWT·email) 삽입, message/hint에 강제 적용.

### Changed
- **sj-gpt** v1.0.1 — `allowed-tools`에 `ToolSearch`·`mcp__codex__codex` 선언 추가(본문 주경로가 MCP인데 Bash만 선언돼 있던 drift 해소).
- **sj-company** — `allowed-tools`에 `Agent`·`Workflow` 추가(리뷰 경로 병렬 디스패치·xLarge 워크플로우가 미선언이던 문제).
- **_conventions/context-curation** — "통과 항목 없으면 0줄 append가 정상" 우선 규칙 명시(형식 채우기용 학습 로그 방지, 개별 스킬 append 단계보다 우선).
- **_conventions/run-id** — `current-run.txt` 동시·스케줄 실행 덮어쓰기 한계 + 마이그레이션 복원 계약 문서화.
- **CLAUDE.md / 버전 표기** — 변경 스킬 버전 동기화, plugin 3.10.0 → 3.11.0.

## [3.10.0] - 2026-06-18

GPT(OpenAI) 교차모델 자문을 하네스에 배선. 같은 모델의 렌즈는 훈련 분포가 같아 공통 맹점을 공유한다 — 다른 모델을 한 표 더하면 가장 강한 다양성이 생긴다. codex MCP(`codex mcp-server`)를 통해 위임하며, 단일 AI 리뷰어는 차단하지 않는다(보완재, 최종 게이트는 사람).

### Added
- **skills/sj-gpt** v1.0.0 — GPT 자문 위임 스킬. codex MCP `codex` 도구로 리서치·세컨드 오피니언·브레인스토밍·대안적 추론을 위임하고 Claude 관점과 교차 종합. 안전 기본값(`sandbox=read-only`·`approval-policy=never`), 리서치 시 `tools.web_search` 활성화, GPT 답을 덤프하지 않고 합의/이견을 신호로 드러냄. Bash 폴백(`codex exec`) 내장. 이미지 생성(DALL-E)·플러그인 브라우징 미지원 명시.
- **RESOLVER #24** — GPT 자문 라우팅 행(GPT·세컨드 오피니언·리서치·브레인스토밍 키워드, 이미지·이 레포 코드/버그는 비대상).

### Changed
- **sj-tech-lead** v2.5.0 — 7a-1 다관점 적대 검증(CRITICAL 영역 한정)에 `7a-1-gpt` 교차모델 렌즈 추가. Claude 3렌즈 + GPT = 최대 4표, 2명 이상 FAIL 시 재디스패치. GPT 단독 FAIL은 차단하지 않고 HIGH 기록(리뷰어 다양성 컨벤션). codex 불가 시 best-effort로 건너뛰고 미수행 로깅(누락 은폐 금지).
- **CLAUDE.md** — GPT 자문 스킬 등록, 버전 표기 동기화.

## [3.9.0] - 2026-06-15

DietrichGebert/ponytail(MIT)의 "lazy senior dev" 룰을 횡단 컨벤션으로 차용 + 하네스 전수 리뷰(5개 병렬 에이전트) 후속 수정. 가장 좋은 코드는 끝내 쓰지 않은 코드다 — 그리고 산문이 아니라 가드가 drift를 막는다.

### Added
- **skills/_conventions/minimal-code.md** — 최소 코드 사다리 컨벤션(YAGNI→표준 라이브러리→네이티브→설치된 의존성→한 줄→최소 코드). Tech Lead Dispatch Card `[BUILD]`로 서브에이전트에 전파, sj-company Tiny/Small·Step 6 리뷰에 배선. 의도된 단순화는 `ponytail:` 주석으로 표시.
- **skill-manifest.py 정합성 검사 #4** — `allowed-tools` ↔ 본문 도구 사용 가드. 본문이 호출하는 WebFetch/WebSearch/Skill(/Agent(/AskUserQuestion/Edit/Write가 frontmatter에 선언됐는지 검사(보수적 시그니처로 prose 오탐 회피).

### Fixed
- **sj-ship** v1.0.2 — 테스트 게이트 우회(`| tail`이 `$?`를 가려 실패해도 통과로 보이던) 수정 + `gh pr create` 전 `git push -u` 추가.
- **pw-loop** v2.0.1 — 존재하지 않는 `Skill("s-skills:sj-dev")` → `sj-tech-lead` (프로즈 참조 일괄 정정).
- **sj-design** v3.2.3 — `allowed-tools`에 WebFetch 추가(URL 레퍼런스 분석 기능이 미선언이던 문제).
- **harness** v2.4.2 — sj-agent-review "7가지 축" → "10가지 축".
- **sj-qa** v2.2.4 — 판정을 `archive/{RUN_ID}.qa-verdict.md`로 사본 저장(sj-retro 히스토리 glob이 항상 비던 문제) + Edit/Skill/AskUserQuestion 미선언 수정.
- **allowed-tools 가드가 적발한 미선언 수정** — sj-pm v2.1.3(+Edit,+AskUserQuestion), sj-investigate v1.0.1(+Edit,+AskUserQuestion), docs-organize v1.1.1(+Skill).

### Changed
- **sj-company** v3.8.0 / **sj-tech-lead** v2.3.0 — RUN_ID 컨벤션 역참조 복원, minimal-code 배선, 프릭션 로그 배선(sj-pm·sj-company), Result Card 재디스패치 트리거를 관찰 가능한 신호로 변경.
- **friction-log** — "모든 스킬" 과장 주장을 실제 기록 집합으로 정정.
- **CLAUDE.md** — 최소 코드 사다리 원칙 등록, 버전 표기 동기화.

## [3.8.0] - 2026-06-13

gbrain(garrytan/gbrain)의 `doctor --remediate --target-score` 패턴 차용 — docs 건강 점수를 목표까지 끌어올리는 치유 루프. 점수가 기계 검증 가능한 정지 조건이라 sj-loop 철학과 정확히 맞는다.

### Added
- **skills/docs-organize/REMEDIATE.md** — 점수 기반 치유 루프. 부족분을 자동/수동으로 분류하고(문서·env.example·README는 자동, 테스트 통과율은 개발 필요), `max_reachable` 천장을 계산해 자동 도달 불가 점수에서 멈춘다. 의존성 순서 치유 플랜 → 사람 승인 → 단계별 실행·재측정 → 정지(점수≥목표 OR 천장). 천장 초과분은 triage-inbox 기록 또는 sj-company 위임. 사람 게이트·archive-only 컨벤션 준수.
- **docs-organize** v1.1.0 — SKILL.md에 remediate 모드 분기 추가 (`remediate`/`점수 올려`/`치유`/`target` 감지 시 REMEDIATE.md 실행).

### Changed
- **RESOLVER #21** — 문서 정리 행에 remediate 모드 구분 추가.
- **CLAUDE.md** — docs-organize remediate 모드 설명 동기화.

## [3.7.0] - 2026-06-13

gbrain(garrytan/gbrain)의 manifest 패턴 차용 — 스킬 인벤토리를 frontmatter에서 파생시키고, 정합성을 기계가 검사한다. "규칙이 병을 만들었으니 가드가 치료한다."

### Added
- **scripts/skill-manifest.py** — SKILL.md frontmatter를 진실의 원천으로 한 정합성 검사·생성기. `--check`: frontmatter 유효성·name↔디렉토리·RESOLVER 디스패치 유효성·CLAUDE.md 버전 표기↔frontmatter·manifest 최신 (drift 시 exit 1). `--write`: manifest.json 재생성. PyYAML 비의존(표준 라이브러리만).
- **skills/manifest.json** — 24개 스킬 인벤토리(name/path/version/description/triggers). frontmatter에서 파생, 손편집 금지.

### Fixed
- **RESOLVER #2** — `Skill("s-skills:sj-ui-auto")` → `Skill("s-skills:sj-automation")`. sj-ui-auto는 sj-automation의 트리거 별칭일 뿐 실존 스킬이 아니라, 런타임에 실패할 잘못된 디스패치였다 (정합성 검사가 검출).
- **harness/SKILL.md** v2.4.1 — frontmatter `name: s-skills` → `harness` (디렉토리명·`s-skills:harness` 참조와 불일치했던 기존 버그, 정합성 검사가 검출).
- **CLAUDE.md 버전 표기** — sj-design v3.2.1→3.2.2, sj-tech-lead v2.2.1→2.2.3, sj-qa v2.2.1→2.2.3, sj-loop v1.0.3→1.0.4 (frontmatter와 drift, 정합성 검사가 검출).

### Changed
- **validate-skill-frontmatter 루프** — frontmatter name/description만 보던 검사를 `skill-manifest.py --check` 전체 정합성 검사로 확장. 정지 조건도 exit 0으로.
- **CLAUDE.md / README** — manifest 정합성 원칙 등록, scripts/·manifest.json 구조 반영.

## [3.6.0] - 2026-06-13

gbrain(garrytan/gbrain)의 `_brain-filing-rules.md`에서 컨텍스트 위생 두 가지 — notability 게이트와 인용 — 를 `*-context.md` 학습 누적에 적용. 컨텍스트 파일이 사이클을 거듭해도 읽을 가치를 유지하게 한다.

### Added
- **skills/_conventions/context-curation.md** — 컨텍스트 큐레이션 컨벤션 단일 정의. (1) notability 게이트 3문항(다음 사이클 의사결정에 도움? / 코드·git에서 못 얻나? / 재사용 패턴인가? — 의심되면 쓰지 않는다), (2) 인용 형식 `- {날짜} [run:{RUN_ID}]: {인사이트}` (RUN_ID는 current-run.txt 연결), (3) 모순은 덮지 말고 명시. "빠진 인사이트는 추가 가능하나 잡음은 읽기 품질을 망친다."

### Changed
- **sj-pm** v2.1.2 / **sj-tech-lead** v2.2.3 / **sj-qa** v2.2.3 / **sj-design** v3.2.2 — 각 context append 지점(Step 6 / 9c / Step 8 / Step R-4)에 notability 게이트 + 인용 형식 적용. 기존 `- {날짜}: {인사이트}` → `- {날짜} [run:{RUN_ID}]: {인사이트}`.
- **sj-company** — 학습 누적 의무를 컨텍스트 큐레이션 컨벤션 참조로 정리.
- **CLAUDE.md / RESOLVER / _conventions/README** — 컨텍스트 큐레이션 원칙 등록.

## [3.5.0] - 2026-06-13

gbrain(garrytan/gbrain)의 friction protocol 이식 — 스킬 실행 중 마찰을 만난 자리에서 한 줄로 기록하고, 주간 회고가 이를 개선 입력으로 소비하는 피드백 루프.

### Added
- **skills/_conventions/friction-log.md** — 프릭션 로그 컨벤션 단일 정의. 언제(friction/delight)·severity 가이드(blocker/error/confused/nit)·JSONL 스키마·기록 레시피(argv+heredoc JSON 안전)·조회 레시피. 기록 위치 `docs/sj-company/friction.jsonl` (영속·append-only, RUN_ID 연결). message는 PII 마스킹 후 기록.
- **sj-retro** v1.1.0 — Step 4b(프로세스 마찰 신호) 신설: friction.jsonl을 회고 범위로 필터해 severity 집계 + 반복 `skill/phase` Top5 추출. Step 5 Improve/Try와 Keep(delight)에 직접 반영 — 반복 마찰이 최우선 개선 후보. 보고서·retro-history에 friction 줄 추가. 파일 비대 시 archive-only 백업 후 절단.

### Changed
- **sj-tech-lead** v2.2.2 / **sj-qa** v2.2.2 / **sj-loop** v1.0.4 — 마찰 빈발 지점(디스패치·통합 / 검증 / 드라이런·반복 실행)에 프릭션 로그 컨벤션 참조 추가.
- **CLAUDE.md / README / RESOLVER / _conventions/README** — friction 프로토콜 등록 및 sj-retro 설명 동기화.

## [3.4.0] - 2026-06-12

gbrain(garrytan/gbrain)의 2층 라우팅(얇은 디스패처 + 온디맨드 상세)과 `_conventions` 단일 정의 패턴 차용.

### Added
- **skills/RESOLVER.md** — 트리거 → 스킬 라우팅의 단일 사실. 23개 라우팅 행(키워드·제외 조건·우선순위) + 모호성 해소 규칙. 키워드 추가·수정은 이 파일에서만 한다.
- **skills/_conventions/** — 횡단 규칙 단일 정의 5종: 사람 게이트(human-gate.md)·PII 마스킹(pii-masking.md)·archive-only 불변식(archive-only.md)·Judge 독립성(judge-independence.md)·RUN_ID 추적(run-id.md). 각 스킬은 한 줄 참조 + 실행 커널(정규식 등)만 인라인 유지, 커널 변경 시 grep 동기화 절차 명시.

### Changed
- **sj-company** v3.7.0 — Step 0-* 키워드 블록 19개(약 350줄)를 RESOLVER.md 참조 한 단계로 교체 (866줄 → 545줄). ship 사전 확인 프로토콜과 리뷰 경로(Step 0a → Step R)는 실행 로직이므로 SKILL.md에 유지. archive-only·학습 누적 의무에 컨벤션 참조 추가.
- **sj-pm** v2.1.1 / **sj-tech-lead** v2.2.1 — PII 마스킹 줄에 컨벤션 참조 추가.
- **sj-qa** v2.2.1 — Step 2에 Judge 독립성 컨벤션 참조 추가. Step 8(qa-context append)에 누락돼 있던 PII 마스킹 적용 추가 (컨벤션 단일화 과정에서 발견된 실제 갭).
- **sj-design** v3.2.1 — Step R-4(design-context append)에 누락돼 있던 PII 마스킹 적용 추가.
- **sj-loop** v1.0.3 / **sj-ship** v1.0.1 — 사람 게이트 컨벤션 참조 추가 (sj-ship은 "PR 생성까지가 영역, 머지·배포 승인은 사람" 경계 명시).
- **sj-outsource** v1.0.1 — Step 3 PII 마스킹에 컨벤션 참조 추가 (외부 문서이므로 확장 패턴 유지).
- **CLAUDE.md / README** — RESOLVER·_conventions 참조 추가, 스킬 버전 표기 동기화 (sj-design v3.0.0 → v3.2.1 기존 누락분 포함).

### Fixed
- sj-company 마케팅 라우팅의 낡은 스킬명 `totaro-seo` 참조를 RESOLVER 이전 과정에서 `sj-seo`로 정정.

## [3.3.1] - 2026-06-11

드라이런 실전 테스트(frontmatter 검증 루프 1사이클)에서 발견된 관찰 사항 반영 패치.

### Changed
- **sj-loop** v1.0.2 — 드라이런 보고 요건 2건 추가: (1) 정지 조건이 이미 전부 충족된 루프는 "무인 등록 시 첫 반복에서 즉시 DONE"임을 명시하고 등록 가치(상시 감시 vs 일회성 검사) 판단을 사용자에게 받음, (2) 경로 커버리지 보고 — "이번 반복에서 할 일" 중 실제 실행된 단계와 미실행 단계(예: 수정 대상 0건 → 수정·triage 경로 미검증)를 구분 표시.

## [3.3.0] - 2026-06-11

### Added
- **sj-company** v3.6.0 — `Step 0-loop` 키워드 블록 추가: "루프 만들어", "반복 자동화", "주기적으로 실행" 등 루프 엔지니어링 요청을 감지하면 sj-loop로 자동 라우팅 (Step 0-* 블록 19개). Playwright 테스트 반복은 기존대로 Step 0-pw-loop가 우선 처리하도록 구분 규칙 명시.

### Changed
- **CLAUDE.md** — sj-company 설명을 v3.6.0 / 19개 Step 0-* 키워드 블록으로 동기화.

## [3.2.1] - 2026-06-11

독립 리뷰어 2종(문서·코드) 심사 결과 반영 패치.

### Fixed
- **sj-company** — `HINT=agent_dev` 분기(Tech Lead 우회)에서 PROJECT.md의 `progress`·`last_session`을 아무도 갱신하지 않던 구멍 수정: sj-company가 직접 `agent:` prefix로 갱신. Step 6 필드 목록에 누락됐던 `progress` 추가, Small 경로에 구버전 파일 폴백 문구 명시.
- **sj-secretary** v3.1.1 — 파서 견고화: `with open` + `errors="replace"` + 프로젝트 단위 예외 격리 (깨진 파일 1개가 전체 상태 보고를 중단시키지 않음, `[확인 불가]` 분류 신설). inbox 카운트가 중첩 체크박스를 집계하던 것을 평면 항목만으로 제한.
- **sj-loop** v1.0.1 — 정지 신호를 출력 문장(`LOOP_DONE`)에서 상태 파일의 `status: DONE` 줄로 변경 (기계 검증 원칙과 일치, 오탐 제거). 드라이런은 정지 조건을 평가하되 기록하지 않고 보고만. 사람 게이트 문구를 저장 전 grep으로 기계 확인. 루프 수명주기(archive·재실행 초기화) 정의. `loop`/`schedule`이 Claude Code 내장 스킬임을 명시하고 cron + `claude -p` 폴백 예시 추가.
- **README** — `/sj-agent-dev` 설명 7축 → 10축 (CLAUDE.md와 동기화).
- 3.2.0 항목의 progress 갱신 분담 서술 정정: sj-qa는 Large뿐 아니라 **xLarge**도 담당.

## [3.2.0] - 2026-06-11

### Added
- **sj-loop** (`/sj-loop`) — 루프 엔지니어링 스킬. 목적·1회 반복 작업·기계 검증 가능한 정지 조건·메모리(상태 파일)·가드레일을 갖춘 루프 프롬프트를 생성해 `docs/sj-company/loops/`에 저장하고, 드라이런·세션 내 반복(/loop)·클라우드 스케줄(/schedule) 중 선택해 실행. 사람 게이트(PR 머지·배포 금지) 문구 없는 루프 저장 금지.
- **PROJECT.md `progress` 필드** — 목표 대비 현재 단계 한 줄. sj-company(Tiny/Small)·sj-tech-lead(Medium)·sj-qa(Large)가 갱신, sj-secretary가 표시. 구버전 파일은 갱신 시 자동 추가.
- **pm-brief `## 완료 조건`** — PM이 기계 검증 가능한 완료 조건을 정의하고, sj-qa가 각 조건을 실제 실행·관찰해 1:1 대조 (판정의 1차 근거).
- **triage-inbox 규약** — 루프가 스스로 판단 못 한 항목을 `docs/sj-company/triage-inbox.md`에 기록, sj-secretary가 미처리 건수를 상태 보고에 표시.

### Changed
- **sj-secretary** v3.1.0 — "아침 브리핑" → "프로젝트 상태 보고"로 재정의. [긴급]/[주의]/[진행] 항목에 목표·현재 단계(progress, 폴백 last_session) 표시.
- **sj-tech-lead** — 같은 단계 병렬 디스패치 충돌 방지 규칙 추가 (파일 소유권 분할 → 의존 단계 직렬화 → 불가피 시 `isolation: worktree` + Tech Lead 병합 책임).
- **CLAUDE.md 아키텍처 원칙** — 사람 게이트(PR 머지·배포 승인은 항상 사람)·완료 조건 검증·병렬 충돌 방지 원칙 명문화.
- 버전 단일화: `package.json`·`skills/VERSION`·`marketplace.json`·README 배지를 모두 `3.2.0`으로 정렬 (skills/VERSION 3.1.0 드리프트 해소).

## [3.1.0] - 2026-06-08

### Added
- **sj-outsource** (`/outsource`, `/외주`, `/handoff`) — 막혔을 때 전문가 위임 스킬. 프로젝트 개요·막힌 지점·대화 맥락을 PII 마스킹해 로컬 `.md` 리포트로 정리하고, 사용자의 기본 메일 앱을 열어 초안까지 자동 작성. **전송은 사용자가 직접** (자동 발송 없음).
- README 상단에 `/outsource` 외주 안내 한 줄 추가.
- `LICENSE` 파일 추가 (MIT) — 공개 배포에 필요한 라이선스 명시.

### Changed
- harness 자가 업데이트 안내를 하드코딩 경로 대신 `claude plugin update s-skills` / `git pull origin main`로 일반화 — 다른 사용자 환경에서도 동작.
- 버전 단일화: `package.json`·`skills/VERSION`·`marketplace.json`·README 배지를 모두 `3.1.0`으로 정렬.

## [3.0.0] - 2026-06-08

### Added
- **gstack 영감 5개 스킬** 추가 + 기존 3개 스킬 강화.
- **sj-design** 레퍼런스 DNA 기반 디자인 생성 + 거부 프로토콜 — 브랜드 DESIGN.md에서 정확한 hex·font·spacing 추출 후 커밋 선언, "싫다/별로다" 거부 시 반대 방향 강제 재설계.
- **sj-seo** (`/seo`) — Google Search Console + Naver Search Advisor 색인 자동화.
- **sj-marketing** (`/marketing`) — SNS·블로그 채널별 마케팅 캠페인 + sj-company 라우팅 연동.
- **sj-automation** / **sj-ui-auto** — PC 자동화 및 화면 UI 조작 자동화 전문 스킬.
- **obsidian-writer** (`/obsidian`) — Obsidian 문서 작성 전문가 스킬.

### Changed
- sj-company 라우팅에 secretary·test-scenario·docs-organize·자동화 스킬 자동 감지(Step 0-*) 통합.
- CLAUDE.md 스킬 버전 및 아키텍처 원칙(RUN_ID·Judge 독립성·archive-only·PII 마스킹) 업데이트.

### Fixed
- 에이전트 리뷰 지적 사항 10개 수정 (CRITICAL 3 + HIGH 4 + MEDIUM 3).

## [2.9.0] - 2026-06-01

### Added
- **sj-agent-dev** / **sj-agent-review** — 비즈니스 에이전트 설계·리뷰 전문 스킬 (설계 축 7→10 확장: Memory·Evaluation·Graph Topology).
- **sj-reviewer-code/design/doc** — 무조건 비판적 병렬 리뷰어 에이전트 3종.
- harness Phase 0 에이전트 생태계 감사 로직.
- sj-tech-lead 팀 채널 기반 직접 조율 + 에이전트 간 데이터 전달 프로토콜.

### Changed
- **BREAKING**: 7개 dev 에이전트 입력·출력 인터페이스 v3 정합화 (`.state/` 기반 파이프라인).
- **BREAKING**: sj-pm·sj-qa·sj-tech-lead·sj-design v3 정합 — `.state/pm-brief.md`·`qa-verdict.md` 출력 표준화, Judge 독립성 보장.
- 다중 프로젝트 혼동 방지 — 에이전트 시작 시 프로젝트 신원 명시.

---

이전 버전(2.8.0 이하)의 상세 이력은 [git 커밋 히스토리](https://github.com/s0613/S-skills/commits/main)를 참고하세요.

[3.1.0]: https://github.com/s0613/S-skills/releases/tag/v3.1.0
[3.0.0]: https://github.com/s0613/S-skills/compare/v2.9.0...v3.1.0
[2.9.0]: https://github.com/s0613/S-skills/compare/v2.4.4...v2.9.0
