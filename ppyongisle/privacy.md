---
title: "뿅아일 개인정보 처리방침"
permalink: /ppyongisle/privacy/
layout: single
author_profile: false
share: false
---

시행일: 2026년 12월 17일 · 개정일: 2026년 12월 30일 (내 사진 사냥감 기능 추가)

이 방침은 iPhone(iOS) 게임 **뿅아일(Ppyong Isle)**에 적용됩니다. 뿅아일에는 회원가입·로그인이 없고, 별도의 게임 서버도 없습니다. 게임 진행 정보는 기기 안에만 저장됩니다. 사진 기능에서 고른 사진도 기기 밖으로 나가지 않습니다(1-1항). 앱 밖으로 나가는 정보는 아래 세 가지뿐입니다.

- 익명 분석 (Google Analytics)
- 크래시 보고 (Firebase Crashlytics)
- 광고 (Google AdMob)

## 1. 기기에 저장되는 정보

아래 정보는 **사용자의 기기 안에만** 저장되며 전송되지 않습니다.

- 골드, 레벨, 경험치, 진행 중인 섬과 스테이지
- 보유한 총과 강화 단계, 기념품·도감 기록
- 언어, 소리, 조준 감도, 익명 분석 사용 여부 등 설정

앱을 삭제하거나 일시정지 화면에서 '저장 초기화'를 누르면 위 정보가 삭제됩니다.

## 1-1. 내 사진 사냥감

설정의 '내 사진 사냥감'에서 사진을 고르면(최대 3장) 그 얼굴이 게임 속 사냥감 '얼굴몬'의 얼굴로 나옵니다.

- 사진은 iPhone의 사진 선택 화면에서 **직접 고른 사진만** 읽습니다. 사진 보관함 전체에는 접근하지 않습니다.
- 고른 사진에서 얼굴 위치를 찾고 그 부분만 작게 오리는 작업은 **기기 안에서** 합니다(Apple Vision). 얼굴을 알아보거나 사람을 식별하지는 않습니다.
- 오린 얼굴 이미지는 **이 기기에만** 저장됩니다. 서버·분석(Google Analytics)·크래시 보고·광고(Google AdMob) 어디에도 보내지 않으며, iCloud 백업에도 포함하지 않습니다.
- **지우는 방법**: 설정 → '내 사진 사냥감'에서 사진마다 삭제할 수 있고, 앱을 삭제해도 모두 지워집니다. ('저장 초기화'로는 사진이 지워지지 않습니다.)
- 다른 사람의 사진은 그 사람의 동의를 받은 경우에만 등록해 주세요.

## 2. 익명 분석 (Google Analytics)

게임을 개선하기 위해 플레이 흐름을 **Google Analytics 4**로 보냅니다. 예를 들어 처음 스코프를 연 시점, 첫 처치, 스테이지 클리어, 보상형 광고 시청 결과 같은 게임 이벤트입니다.

- 함께 보내는 정보: 앱이 처음 실행될 때 만든 무작위 식별값, 앱 버전, 게임 언어, 진행 중인 스테이지, 이벤트 발생 시각
- 성능 정보: 게임이 끊기는 기기를 찾아 고치기 위해, 플레이 중 몇 분마다 화면 속도(초당 프레임 수, 끊긴 횟수)와 함께 기기 모델(예: iPhone15,2), iOS 버전, 화면 주사율, 저전력 모드 여부, 기기 발열 상태를 보냅니다. 기기를 특정하는 고유번호는 포함하지 않습니다.
- 이름, 이메일, 전화번호, 광고 식별자(IDFA) 같은 개인 식별 정보는 보내지 않습니다.
- 전송 과정에서 Google이 IP 주소를 처리할 수 있습니다.
- **끄는 방법**: 게임 화면의 일시정지 버튼 → '익명 분석 보내기'를 끄면 분석과 크래시 보고(3항)를 모두 보내지 않습니다.

## 3. 크래시 보고 (Firebase Crashlytics)

앱이 비정상 종료(크래시)되면 원인을 찾기 위해 다음 실행 때 **Google Firebase Crashlytics**로 크래시 보고를 보냅니다.

- 보내는 정보: 크래시가 난 코드 위치(스택 추적), 앱 버전, iOS 버전, 기기 모델, 게임 언어, 진행 중인 스테이지, Firebase가 앱 설치마다 만드는 무작위 식별값
- 이름, 연락처, 광고 식별자(IDFA) 같은 개인 식별 정보는 보내지 않습니다. 크래시 정보는 광고에 쓰지 않습니다.
- Firebase Analytics(Google 애널리틱스 for Firebase)는 쓰지 않습니다.
- 크래시 보고는 Google이 약 90일 동안 보관한 뒤 삭제합니다.
- 2항의 '익명 분석 보내기'를 끄면 크래시 보고도 보내지 않습니다.

## 4. 광고 (Google AdMob)

뿅아일은 **Google AdMob** 보상형 광고를 씁니다. 보스를 처치한 뒤 '광고 보고 골드 2배'나 선물 상자처럼 **사용자가 원할 때만** 광고를 보여 줍니다. 배너 광고는 없습니다. 광고를 표시하고 성과를 측정하기 위해 Google이 다음 정보를 수집할 수 있습니다.

- 기기 정보(기종, OS 버전)
- IP 주소로 추정한 대략적인 위치
- 광고 노출·클릭 등 광고와의 상호작용, 오류 진단 정보
- 사용자가 추적을 허용한 경우 광고 식별자(IDFA)

**앱 추적 허용(ATT)**: 처음 실행할 때 iPhone의 추적 허용 팝업이 뜹니다.

- **허용**하면 Google이 광고 식별자를 사용해 관심사에 맞는 광고를 보여 줄 수 있습니다.
- **허용하지 않으면** 광고 식별자를 쓰지 않습니다. 광고는 계속 표시되지만 맞춤 광고가 아닙니다.
- 선택은 언제든 iPhone 설정 > 개인정보 보호 및 보안 > 추적에서 바꿀 수 있습니다.

**유럽경제지역(EEA)·영국·스위스 사용자**: 광고를 보여 주기 전에 Google의 동의 화면으로 동의를 받습니다. 동의 내용은 일시정지 화면의 '개인정보 및 광고 설정'에서 언제든 바꿀 수 있습니다.

자세한 내용은 [Google 개인정보처리방침](https://policies.google.com/privacy)과 [Google 광고 정책](https://policies.google.com/technologies/ads)을 참고하세요.

## 5. 제3자 제공 및 처리 위탁

| 받는 곳 | 목적 | 정보 |
|---|---|---|
| Google (Analytics) | 게임 이용 분석 | 2항의 익명 분석 정보 |
| Google (Firebase Crashlytics) | 크래시 진단 | 3항의 크래시 보고 |
| Google (AdMob) | 광고 표시 | 4항의 광고 관련 정보 |

위 경우를 제외하고 사용자의 정보를 제3자에게 제공하거나 판매하지 않습니다.

## 6. 삭제 요청

뿅아일은 이름이나 연락처를 받지 않으므로, 분석·크래시 정보를 특정 사용자와 연결할 수 없습니다.

- 기기에 저장된 게임 정보는 앱을 삭제하거나 '저장 초기화'로 지울 수 있습니다.
- 앱을 삭제하면 분석용 무작위 식별값도 함께 삭제되며, 다시 설치하면 새 값이 만들어집니다.
- 그 밖에 궁금한 점은 아래 이메일로 문의해 주세요.

## 7. 아동의 개인정보

뿅아일은 만 13세 미만 아동을 대상으로 하지 않으며, 아동의 개인정보를 의도적으로 수집하지 않습니다.

## 8. 변경 및 문의

이 방침이 바뀌면 이 페이지에 게시합니다. 문의는 [soolbe@gmail.com](mailto:soolbe@gmail.com)으로 연락해 주세요.

---

## Privacy Policy (English)

Effective date: December 17, 2026 · Updated: December 30, 2026 (added Photo Prey)

This policy applies to the iPhone (iOS) game **Ppyong Isle (뿅아일)**. The game has no accounts, no logins and no game server. Your game progress stays on your device. Only the following leaves the app:

- anonymous analytics (Google Analytics)
- crash reports (Firebase Crashlytics)
- advertising (Google AdMob)

**On-device data.** Gold, level, experience, current island and stage, owned guns and upgrades, souvenir and codex records, and settings (language, sound, aim sensitivity, analytics on/off) are stored only on your device. Deleting the app or tapping "Reset save" on the pause screen deletes them.

**Photo prey.** In Settings, you can pick up to 3 photos, and the face appears on an in-game prey called "Facemon". The game reads only the photos you pick in the iPhone photo picker, never your whole library. Finding and cropping the face happens on your device (Apple Vision); faces are not recognized or identified. The cropped image is stored only on this device. It is never sent to any server, analytics, crash reports or ads, and it is excluded from iCloud backup. You can delete each photo in Settings, and deleting the app removes them all ("Reset save" does not). Please add someone else's photo only with their permission.

**Anonymous analytics (Google Analytics).** To improve the game, gameplay events are sent to **Google Analytics 4**, for example the first scope open, the first kill, stage clears and rewarded-ad results.

- Sent with each event: a random identifier created on first launch, app version, game language, current stage and event time
- Performance data: to find and fix devices where the game stutters, every few minutes of play we send the frame rate and stutter count together with the device model (for example iPhone15,2), iOS version, screen refresh rate, whether Low Power Mode is on and the device's thermal state. No identifier unique to your device is included.
- Your name, email, phone number and advertising identifier (IDFA) are never sent.
- Google may process your IP address in transit.
- **To turn it off**, tap the pause button and turn off "Send anonymous analytics". This also stops crash reports.

**Crash reports (Firebase Crashlytics).** If the app crashes, a report is sent to **Google Firebase Crashlytics** on the next launch to find the cause. It contains where the crash happened (stack trace), app version, iOS version, device model, game language, current stage and a random per-install identifier created by Firebase. It never includes your name, contact details or advertising identifier, and it is not used for advertising. Firebase Analytics is not used. Google keeps crash reports for about 90 days.

**Advertising (Google AdMob).** The game uses Google AdMob rewarded ads, shown **only when you choose to watch one** (for example to double the boss gold or open a gift box). There are no banner ads. Google may collect:

- device information (model, OS version)
- approximate location from your IP address
- ad interactions and diagnostics
- your advertising identifier (IDFA), only if you allow tracking

**App Tracking Transparency.** On first launch, iPhone asks whether to allow tracking.

- If you **allow** it, Google may use your advertising identifier to show ads that match your interests.
- If you **don't**, the advertising identifier is not used. Ads still appear, but they are not personalized.
- You can change this anytime in iPhone Settings > Privacy & Security > Tracking.

**Users in the EEA, UK and Switzerland** are asked for consent through Google's consent screen before ads are shown. You can change your choice anytime under "Privacy & ad settings" on the pause screen.

See the [Google Privacy Policy](https://policies.google.com/privacy) and [how Google uses information from apps](https://policies.google.com/technologies/ads).

**Third parties.**

- Google Analytics (usage analytics)
- Google Firebase Crashlytics (crash diagnostics)
- Google AdMob (ads)

No information is sold or otherwise shared.

**Deletion.** The game never collects your name or contact details, so analytics and crash data cannot be linked to you. Deleting the app or using "Reset save" removes your game data, and deleting the app also removes the random analytics identifier.

The game is not directed to children under 13. Changes to this policy will be posted on this page. Contact: [soolbe@gmail.com](mailto:soolbe@gmail.com)
