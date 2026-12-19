# Google Play — fastlane supply 레퍼런스

확인 기준: fastlane **2.243.0** (2026-12-11 릴리스, `master` 55bcaf6e), 옵션 이름은
`supply/lib/supply/options.rb`, 폴더 규칙은 공식 문서 `docs/generated/actions/supply.md` 에서 옮겼다.
버전이 다르면 `fastlane action supply` 로 옵션을 다시 확인한다 — 이 파일보다 설치본이 정본이다.

## 설치 · 인증

```bash
brew install fastlane            # macOS 기본 ruby(2.6)로 gem 설치하지 않는다
fastlane --version
```

인증은 **Google Cloud 서비스 계정 JSON 키** 하나다(`--json_key <경로>` 또는 `SUPPLY_JSON_KEY`).
키 만들기 · Play Console 에서 권한 주기는 사람이 한다 — sj-wizard 로 안내한다. 키 파일은 저장소 밖
(예: `~/.config/<앱>/play-service-account.json`, 권한 600)에 두고 내용을 출력하지 않는다.

첫 빌드는 Play Console 에서 손으로 한 번 올려 둬야 supply 가 붙는다(공식 문서 Quick Start).

## 기본값이 위험하다

| 옵션 | 기본값 | 그대로 두면 |
|:--|:--|:--|
| `track` | `production` | 프로덕션 트랙에 들어간다 |
| `release_status` | `completed` | 전체 출시로 잡힌다 |
| `changes_not_sent_for_review` | `false` | 편집을 커밋하는 순간 **검토로 전송**된다(관리형 게시가 꺼진 앱은 승인 즉시 공개) |

그래서 이 스킬에서는 **항상 명시한다** — 사람이 「검토 제출해」라고 하기 전까지:

```bash
--changes_not_sent_for_review true   # 콘솔에 저장만, 검토 전송은 사람이 콘솔에서
```

빌드를 올릴 때는 `--track internal --release_status draft` 부터. 프로덕션 · `completed` 는 사람 게이트.

## 자주 쓰는 명령

```bash
# 0) 지금 콘솔에 있는 문구 · 이미지를 내려받는다(로컬 metadata/ 가 없을 때만 changelogs 도 채운다)
fastlane supply init --package_name <패키지> --json_key <키> --metadata_path fastlane/metadata/android

# 1) 검증만 — 실제로 바꾸지 않는다
fastlane supply --package_name <패키지> --json_key <키> --metadata_path fastlane/metadata/android \
  --skip_upload_aab true --skip_upload_apk true --validate_only true

# 2) 등록정보 문구 · 이미지만 저장(검토 전송 없음)
fastlane supply --package_name <패키지> --json_key <키> --metadata_path fastlane/metadata/android \
  --skip_upload_aab true --skip_upload_apk true --changes_not_sent_for_review true

# 3) AAB 를 내부 테스트에 초안으로
fastlane supply --package_name <패키지> --json_key <키> --aab <파일.aab> \
  --track internal --release_status draft --skip_upload_metadata true --skip_upload_images true \
  --skip_upload_screenshots true --changes_not_sent_for_review true
```

그 밖의 옵션(실제 이름): `version_code` · `rollout`(0~1) · `track_promote_to` · `track_promote_release_status` ·
`skip_upload_changelogs` · `sync_image_upload`(sha256 비교로 같은 그림은 건너뜀) · `clear_missing_screenshot_types` ·
`mapping` / `mapping_paths`(mapping.txt · native-debug-symbols.zip) · `in_app_update_priority`(0~5) ·
`rescue_changes_not_sent_for_review` · `ack_bundle_installation_warning`(150MB 넘는 번들).
`release_status` 값: `completed` · `draft` · `halted` · `inProgress`. 기본 트랙: `production` · `beta` · `alpha` · `internal`.

## 폴더 규칙

```
fastlane/metadata/android/<언어코드>/      # en-US · ko-KR · ja-JP · th · ar …(콘솔의 언어 코드 그대로)
  title.txt  short_description.txt  full_description.txt  video.txt
  changelogs/<versionCode>.txt  changelogs/default.txt
  images/icon.png  images/featureGraphic.png  images/promoGraphic.png  images/tvBanner.png
  images/phoneScreenshots/  sevenInchScreenshots/  tenInchScreenshots/  tvScreenshots/  wearScreenshots/
```

- 스크린샷은 **파일 이름 알파벳순**으로 스토어에 놓인다 → `01_chat.png`, `02_market.png` 처럼 번호를 붙인다.
- 올린 이미지 · 스크린샷은 콘솔의 것을 **추가가 아니라 교체**한다. 한 장만 바꿀 때도 그 언어 폴더의 전체 세트를 둔다.
- `changelogs/` 파일 이름은 그 빌드의 versionCode 와 정확히 같아야 한다. 없으면 `default.txt`.
