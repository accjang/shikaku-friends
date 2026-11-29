# 이어서 하기 — 출시 작업 인계(2026-11-29)

클라우드 세션에서 하던 출시 준비를 **맥에서 이어 가기 위한 정리**다. 맥에서 Claude를 열면 이 문서부터 읽는다.
작업 브랜치는 `claude/admiring-edison-vat4m9`(맥의 `~/shikaku-friends`도 이 브랜치). 사용자에게는 한국어로, 단계별로 자세히 안내한다.

## 1. 끝난 것
- **게임**: 300스테이지, 하트 3개(실수 제한), 오늘의 퍼즐·연속 기록 보호·지난 퍼즐 달력, 이유를 알려 주는 힌트, 그림 앨범 20장, 마을 꾸미기, 19시 로컬 알림, 28개 언어. Expo SDK 58. 사용자 iPhone에서 개발 빌드로 동작 확인.
- **스토어 자료**: 28개 언어 문구(`docs/store/listing/`)·스크린샷·대표 이미지(`docs/store/art/`), 개인정보처리방침·지원 페이지(https://accjang.github.io/shikaku-privacy/ , `/support/`), 소개자료 PDF(`docs/intro/`).
- **App Store Connect**(사용자가 웹에서 입력): 앱 레코드, 앱 정보, 연령 등급, 개인정보 설문, 가격 무료·142개국, 인앱 상품 `shikaku_remove_ads`(₩1,900/US$1.99, 가족 공유 켜짐 — 되돌릴 수 없음), 세금 양식 제출.
- **fastlane 업로드**(2026-11-29 사용자 확인 "전부 다 됐어"): 26개 언어 이름·부제·설명·키워드·주소·스크린샷, 심사 메모·연락처. 다시 올릴 때 `fastlane ios store_text` / `fastlane ios store_all`(`docs/store/asc-setup.md` 9장). 맥의 `fastlane/.env`에 API 키 3값 + 심사 연락처 4값이 들어 있다(git에 없음).
- **AdMob**: 앱 2개·광고 단위 4개 실제 ID 반영(`app.json`, `src/core/config.ts`), 사용자 iPhone을 테스트 기기로 등록.
- **RevenueCat**: 프로젝트·App Store 앱·권한 `ad_free`·상품 연결, iOS 공개 키 반영(`config.ts`).
- 유료 앱 계약도 사용자가 "됐다"고 함 — App Store Connect › 비즈니스에서 **활성**인지 한 번 더 확인할 것.

## 2. 지금 할 일 — iOS 빌드 올리기
맥(Xcode 27, fastlane 2.242 설치됨)에서:
```bash
cd ~/shikaku-friends && git pull && npm install
rm -rf ios && npx expo prebuild --platform ios
open ios/*.xcworkspace
```
1. Xcode › 타깃 › Signing & Capabilities: Automatically manage signing, Team은 **회사 팀(CHUNGLIMJUNGWON)** — Personal Team 아님. Bundle ID `app.shikakufriends.mobile`.
2. 기기 선택을 **Any iOS Device (arm64)** 로 → Product › Archive → Organizer › Distribute App › App Store Connect › Upload.
   - 명령으로 하려면 `xcodebuild archive` + `-allowProvisioningUpdates -authenticationKeyPath/-authenticationKeyID/-authenticationKeyIssuerID`(값은 `fastlane/.env`) 뒤 `xcodebuild -exportArchive`(method `app-store-connect`, destination `upload`). fastlane `release` 레인으로 묶어도 된다(아직 없음).
3. 다시 올릴 때마다 `app.json`의 `ios.buildNumber` +1(지금 `1`, 버전 `1.0.0`).

## 3. 그다음 — TestFlight 확인
빌드 처리(10~30분) 뒤 TestFlight › 내부 테스트 그룹에 사용자 추가 → iPhone의 TestFlight 앱으로 설치. 확인할 것:
- 전면 광고: 5판 뒤 3판째 "다음"에서. **"Test Ad" 표시**가 보여야 한다(없으면 진짜 광고 — 누르지 않는다).
- 보상형 광고: 힌트가 0일 때, 하트 3개를 다 썼을 때 이어 하기.
- 광고 제거 구매(TestFlight는 돈이 안 나감)·구매 복원. 안 되면 RevenueCat 대시보드에서 상품 상태 **Pull from store**.
- ATT 추적 동의 창(첫 광고 전), 19시 알림, 언어 전환.

## 4. 마지막 — 심사 제출(App Store Connect 웹)
1. 버전 1.0 페이지 › **빌드** 선택.
2. 같은 페이지 **앱 내 구입 및 구독**에 `shikaku_remove_ads` 추가(첫 인앱 상품은 앱 버전과 함께 심사).
3. 인앱 상품 페이지에 **심사용 스크린샷**(설정 화면의 "광고 제거" 줄 캡처)과 심사 메모(`docs/store/asc-setup.md` 5장) — 상태가 "제출 준비 완료"여야 한다.
4. 앱 심사 정보(연락처·메모)는 fastlane으로 들어가 있음 — 로그인 필요 체크 꺼짐 확인.
5. 출시 방식(수동/자동) 고르고 **심사에 추가 → 제출**.

## 5. 나중에
- 출시 뒤: AdMob에 스토어 앱 연결·app-ads.txt, RevenueCat 실결제 확인. **출시 뒤에는 기존 스테이지를 다시 생성하지 않는다.**
- Android: Google Play Console 조직 계정 가입 → 앱·인앱 상품 → RevenueCat Play 앱(`goog_` 키를 `config.ts`에) → `.aab` 빌드(`docs/RELEASE.md` 3·4장). 스토어 그림은 `docs/store/art/<코드>/play-*.jpg`·`feature.png` 준비됨.

## 6. 주의
- **비밀 값은 채팅·git에 넣지 않는다**: `.p8`, API 키 ID·Issuer ID, RevenueCat `sk_` 키, `fastlane/.env`, 심사 연락처, 계좌. 저장소에는 공개 값(AdMob ID, RevenueCat `appl_` 공개 키)만 있다.
- `ios/`는 prebuild 생성물(gitignore). SDK를 올렸거나 이상하면 지우고 다시 만든다(옛 `ios/`는 iOS 27에서 켜자마자 꺼졌다). 이상하면 `~/Library/Developer/Xcode/DerivedData`도 지운다.
- zsh에서는 큰따옴표 안의 `!`가 오류를 낸다 — 사용자에게 주는 명령은 작은따옴표로.
- 바꾼 뒤 `npm test && npm run typecheck && npm run lint`. PR은 사용자가 요청할 때만.
