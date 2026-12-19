# Feature Map
> 이 프로젝트의 기능 목록과 서로의 연결. 코드와 같은 커밋에서 갱신된다.
> 갱신 규칙: s-skills `skills/_conventions/feature-map.md`

## 흐름
```mermaid
flowchart LR
  F01[docs-organize] --> F08[sj-company]
  F02[harness] --> F01
  F02 --> F26[test-scenario]
  F02 --> F04[pw-loop]
  F02 --> F08
  F02 --> F06[sj-agent-review]
  F02 --> F05[sj-agent-dev]
  F04 --> F25[sj-tech-lead]
  F06 --> F05
  F08 --> F18[sj-pm]
  F08 --> F25
  F08 --> F19[sj-qa]
  F08 --> F03[obsidian-writer]
  F08 --> F07[sj-automation]
  F08 --> F22[sj-seo]
  F08 --> F16[sj-marketing]
  F08 --> F24[sj-spec]
  F08 --> F13[sj-investigate]
  F08 --> F05
  F08 --> F09[sj-cso]
  F08 --> F23[sj-ship]
  F08 --> F17[sj-outsource]
  F08 --> F20[sj-retro]
  F08 --> F10[sj-design]
  F08 --> F21[sj-secretary]
  F08 --> F26
  F08 --> F04
  F08 --> F01
  F08 --> F15[sj-loop]
  F08 --> F12[sj-gpt]
  F08 --> F14[sj-law]
  F08 --> F27[sj-seed]
  F08 --> F28[sj-screencast]
  F08 --> F29[sj-convert]
  F08 --> F32[sj-mobile]
  F08 --> F33[sj-jev]
  F33 --> F05
  F08 --> F34[sj-motion]
  F08 --> F35[sj-e2e]
  F08 --> F36[sj-rea]
  F08 --> F37[sj-questionnaire]
  F08 --> F38[sj-wizard]
  F08 --> F40[sj-scrape]
  F08 --> F41[sj-raea]
  F08 --> F42[sj-store]
  F34 --> F41
  F16 --> F22
  F19 --> F18
  F20 --> F08
  F20 --> F15
  F25 --> F18
  F25 --> F24
  F25 --> F10
```

## 기능
| ID | 기능 | 진입점 | 핵심 파일 | 테스트 | 의존 |
|----|------|--------|-----------|--------|------|
| F01 | docs-organize — 코드베이스 분석·docs/ 생성·건강 점수 산출, remediate 모드, architecture 모드(깊은 모듈 후보 보고 + 질문 라운드) | `skills/docs-organize/SKILL.md` | `skills/docs-organize/` | `docs/superpowers/fixtures/behavior/libscan/` | F08 |
| F02 | harness — 프로젝트 상태 감지 후 docs-organize/test-scenario/pw-loop 오케스트레이션 (`/s-skills`) | `skills/harness/SKILL.md` | `skills/harness/` | 없음 | F01, F26, F04, F08, F06, F05 |
| F03 | obsidian-writer — Obsidian 볼트에 기능·작업·프로젝트 문서 작성 | `skills/obsidian-writer/SKILL.md` | `skills/obsidian-writer/` | 없음 | — |
| F04 | pw-loop — 기능 단위 Playwright 테스트 반복 루프 | `skills/pw-loop/SKILL.md` | `skills/pw-loop/` | 없음 | F25 |
| F05 | sj-agent-dev — 비즈니스 에이전트 아키텍처 설계·구현 안내 (10가지 설계 축) | `skills/sj-agent-dev/SKILL.md` | `skills/sj-agent-dev/` | 없음 | — |
| F06 | sj-agent-review — 에이전트 코드 리뷰, sj-agent-dev 10축 기준 PASS/WARN/FAIL 판정 | `skills/sj-agent-review/SKILL.md` | `skills/sj-agent-review/` | 없음 | F05 |
| F07 | sj-automation — PC 자동화 + UI 조작 + 네이티브 앱 제작 통합 | `skills/sj-automation/SKILL.md` | `skills/sj-automation/` | 없음 | — |
| F08 | sj-company — 하네스 v4 디스패처, RESOLVER 라우팅 + 연결 표(Step C) + 크기별 파이프라인 실행 (`/sj-company`) | `skills/sj-company/SKILL.md` | `skills/sj-company/` | `docs/superpowers/fixtures/behavior/routing/` | F18, F25, F19, F03, F07, F22, F16, F24, F13, F05, F09, F23, F17, F20, F10, F21, F26, F04, F01, F15, F12, F14, F27, F28, F29, F32, F33, F34, F35, F36, F37, F38, F40, F41, F42 |
| F09 | sj-cso — security-audit(Cloudflare) 다단계 보안 감사 + 하네스 보고 | `skills/sj-cso/SKILL.md` | `skills/sj-cso/` | 없음 | — |
| F10 | sj-design — 레퍼런스 DNA 기반 디자인 생성, 3안 제시 후 선택 구현 | `skills/sj-design/SKILL.md` | `skills/sj-design/` | 없음 | — |
| F11 | sj-dev-si — SI 문서(제안서·WBS·결과보고서 등) 6종 + 주간보고·견적서·도메인 맵 작성 | `skills/sj-dev-si/SKILL.md` | `skills/sj-dev-si/` | 없음 | — |
| F12 | sj-gpt — codex MCP 경유 GPT 자문 위임(리서치·세컨드 오피니언) | `skills/sj-gpt/SKILL.md` | `skills/sj-gpt/` | 없음 | — |
| F13 | sj-investigate — 가설 검증 기반 체계적 루트코즈 디버깅 | `skills/sj-investigate/SKILL.md` | `skills/sj-investigate/` | 없음 | — |
| F14 | sj-law — korean-law MCP로 법령·판례 원문 조회 + 인용 검증 | `skills/sj-law/SKILL.md` | `skills/sj-law/` | 없음 | — |
| F15 | sj-loop — 루프 프롬프트 생성 + 드라이런/세션 반복/클라우드 스케줄 실행 | `skills/sj-loop/SKILL.md` | `skills/sj-loop/` | 없음 | — |
| F16 | sj-marketing — SNS/블로그 마케팅 콘텐츠 기획·작성·검수 | `skills/sj-marketing/SKILL.md` | `skills/sj-marketing/` | 없음 | F22 |
| F17 | sj-outsource — 막힌 작업을 전문가에게 위임하는 리포트 생성 + 메일 초안 | `skills/sj-outsource/SKILL.md` | `skills/sj-outsource/` | 없음 | — |
| F18 | sj-pm — 요구사항·리스크·우선순위 분석, pm-brief.md 산출 | `skills/sj-pm/SKILL.md` | `skills/sj-pm/` | `docs/superpowers/fixtures/behavior/pmtask/` | — |
| F19 | sj-qa — pm-brief + 실제 변경분 독립 검증, PASS/FAIL/CONDITIONAL 판정 | `skills/sj-qa/SKILL.md` | `skills/sj-qa/` | `docs/superpowers/fixtures/behavior/qastale/` | F18 |
| F20 | sj-retro — 주간 회고, 배송 지표 + friction 로그로 Keep/Improve/Try 도출 | `skills/sj-retro/SKILL.md` | `skills/sj-retro/` | `docs/superpowers/fixtures/behavior/retrofriction/` | F08, F15 |
| F21 | sj-secretary — 전 프로젝트 PROJECT.md 기반 상태 보고 (읽기 전용) | `skills/sj-secretary/SKILL.md` | `skills/sj-secretary/` | `docs/superpowers/fixtures/behavior/triage/` | — |
| F22 | sj-seo — Google Search Console + Naver Search Advisor 색인 자동화 | `skills/sj-seo/SKILL.md` | `skills/sj-seo/` | 없음 | — |
| F23 | sj-ship — 테스트 → 커버리지 감사 → PR 오픈 릴리즈 자동화 | `skills/sj-ship/SKILL.md` | `skills/sj-ship/` | 없음 | — |
| F24 | sj-spec — 모호한 의도를 질문 라운드(결정 트리·추천 답)와 5단계로 실행 가능한 스펙으로 변환, 용어는 GLOSSARY.md에 기록 | `skills/sj-spec/SKILL.md` | `skills/sj-spec/` | `docs/superpowers/fixtures/behavior/mapped/` | — |
| F25 | sj-tech-lead — pm-brief 기반 전문 서브에이전트 병렬 디스패치 + 리뷰 통합 | `skills/sj-tech-lead/SKILL.md` | `skills/sj-tech-lead/` | 없음 | F18, F24, F10 |
| F26 | test-scenario — 기능별 테스트 시나리오 생성 + 통과율 추적 사이클 | `skills/test-scenario/SKILL.md` | `skills/test-scenario/` | 없음 | — |
| F27 | sj-seed — 당근 SEED 디자인 시스템, 볼트 취향 프로필 `preserve` 계약 + 토큰·공식 컴포넌트로만 조립 | `skills/sj-seed/SKILL.md` | `skills/sj-seed/` | 없음 | — |
| F28 | sj-screencast — OpenScreen CLI로 화면 설명 영상 녹화·줌/주석 편집·자막·MP4/GIF 렌더 | `skills/sj-screencast/SKILL.md` | `skills/sj-screencast/` | 없음 | — |
| F29 | sj-convert — markitdown으로 Read 툴이 못 읽는 포맷(docx·pptx·xlsx·epub·zip·오디오·YouTube)을 Markdown으로 변환 | `skills/sj-convert/SKILL.md` | `skills/sj-convert/` | 없음 | — |
| F31 | ADHD 출력 규칙 SessionStart 훅 — i-have-adhd 저장소를 받아 규칙 본문을 세션 컨텍스트에 주입 (캐시 24h·비차단·중복 방지) | `hooks/hooks.json` | `hooks/adhd-bootstrap.mjs` | 없음 | — |
| F32 | sj-mobile — ARTEMIS MCP로 안드로이드 실기기·에뮬레이터 조작·탐색, 스크린샷/UI 트리/logcat 증거 수집 | `skills/sj-mobile/SKILL.md` | `skills/sj-mobile/` | 없음 | — |
| F33 | sj-jev — TypeSafe Jev(System One)로 에이전트 판단 지점을 타입 있는 답(Choice·Score·Noul)+confidence로 배선, 라이브 문서 계약 직독 | `skills/sj-jev/SKILL.md` | `skills/sj-jev/` | 없음 | F05 |
| F34 | sj-motion — 2D 모션그래픽 광고 영상 생성 프롬프트 작성(텍스트 원문 보존·2D 카메라 제약·길이 실측 검증) | `skills/sj-motion/SKILL.md` | `skills/sj-motion/` | 없음 | F41 |
| F35 | sj-e2e — tester-army e2e로 자연어 에이전트 E2E 테스트(웹·iOS 시뮬레이터·안드로이드 에뮬레이터) 작성·실행, 재생 캐시·explore·버그 배시, 설치 버전 가이드 직독 | `skills/sj-e2e/SKILL.md` | `skills/sj-e2e/` | 없음 | — |
| F36 | sj-rea — REA MCP로 소스 없는 배포물(네이티브·.NET·Electron·APK·펌웨어·WASM·캡처) 리버스 엔지니어링, Evidence ID 기반 관찰/추론/미확인 보고, 업스트림 스킬 vendor 정본 | `skills/sj-rea/SKILL.md` | `skills/sj-rea/` | 없음 | — |
| F37 | sj-questionnaire — 답을 가진 제3자 한 사람에게 보낼 Markdown 질문지 작성, 보내는 일(받는 사람·돌려받을 것)만 묻고 항목→질문 대응표로 완료 확인, 발송은 사람 게이트 | `skills/sj-questionnaire/SKILL.md` | `skills/sj-questionnaire/` | 없음 | — |
| F38 | sj-wizard — 사람만 할 수 있는 단계(키 발급·콘솔·시크릿·루트 계정)를 대화형 bash 위저드로 생성, 업스트림 template.sh vendor 정본, 정적 검증만 하고 실행은 사람 | `skills/sj-wizard/SKILL.md` | `skills/sj-wizard/` | 없음 | — |
| F39 | sj-wait — 사용자 호출 전용 `/잠깐`, 방금 답을 맥락을 붙여 쉬운 말·GLOSSARY 용어로 다시 설명 | `skills/sj-wait/SKILL.md` | `skills/sj-wait/` | 없음 | — |
| F40 | sj-scrape — Scrapling으로 웹 스크래핑·크롤링(CLI 추출·스파이더), robots·약관 선확인, 봇 차단 우회·로그인·프록시는 사람 게이트, 결과에 source_url·crawl-log, 업스트림 스킬 vendor 레퍼런스 | `skills/sj-scrape/SKILL.md` | `skills/sj-scrape/`, `skills/sj-scrape/scripts/robots_check.py` | 없음 | — |
| F41 | sj-raea — raea(Render Anything Engine)로 영상·모션그래픽·3D·게임을 TSX로 쓰고 GPU 렌더, 스틸 육안 확인 + `raea check` P0·P1 0까지, 설치·`raea gen`·대용량 다운로드·게시는 사람 게이트, API는 설치본 `raea skill`/`raea guide`에서 읽음(사본 없음) | `skills/sj-raea/SKILL.md` | `skills/sj-raea/` | 없음 | — |
| F42 | sj-store — 앱 스토어 출시: Google Play 는 fastlane `supply`, App Store 는 asc CLI. 현재 상태 읽기 → 반려 사유 9항목 선점검 → 검토 전송 없이 저장(`changes_not_sent_for_review`·`--dry-run`) → 검토 전송·프로덕션·결제·D-U-N-S 확인은 사람 게이트. asc 업스트림 스킬 7개 vendor 레퍼런스, supply 옵션은 소스에서 옮긴 references | `skills/sj-store/SKILL.md` | `skills/sj-store/`, `skills/sj-store/references/play-fastlane.md`, `skills/sj-store/vendor/asc/` | 없음 | — |

## 미매핑
- `skills/RESOLVER.md` — 라우팅 단일 사실 테이블 자체. 스킬(기능)이 아니라 F08(sj-company)이 소비하는 설정 파일이라 행으로 만들지 않았다.
- `skills/manifest.json`, `skills/VERSION` — 생성/버전 메타데이터, 스킬 아님.
- `skills/_conventions/` — 규칙 폴더(컨벤션 20개 + README), 스킬 아님. 태스크 브리핑 지시에 따라 제외.
- `/Users/songseungju/S-skills/test-scenario/SKILL.md` (repo 루트, `skills/` 밖) — `skills/test-scenario/`와 별개의 고아 사본으로 보인다. 어느 manifest·RESOLVER에도 연결되지 않아 기능으로 등록하지 않았다. Concerns 참고.
