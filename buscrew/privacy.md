---
title: "BusCrew 개인정보 처리방침"
permalink: /buscrew/privacy/
layout: single
author_profile: false
share: false
---

시행일: 2027년 1월 1일

운영자: 장엔진 (Jangnjin) · 문의: [contact@jangnjin.com](mailto:contact@jangnjin.com)

이 방침은 **BusCrew**(기사님 앱)와 **BusCrew 가족**(가족 앱)에 함께 적용되며, iPhone(iOS)과 Android 앱 모두에 적용됩니다. 두 앱 모두 회원가입·로그인이 없습니다. 근무 정보는 기본적으로 기기 안에만 저장되며, 사용자가 아래 기능을 직접 사용할 때만 해당 정보가 BusCrew 서버로 전송됩니다.

- 사진으로 노선 시간표 등록
- 노선 받기
- 가족 공유
- 실시간 운행 보기 (노선 번호만 보내며, 개인 정보는 보내지 않습니다)

이 밖에 BusCrew는 서비스 운영 현황을 파악하기 위해 앱 이용 현황(4항)을 서버로 보내고, 두 앱은 앱을 개선하기 위해 사용 통계(4항)를 Google 애널리틱스로 보냅니다. 이름과 근무 일정은 포함되지 않습니다.

## 1. 기기에 저장되는 정보

아래 정보는 **사용자의 기기 안에만** 저장되며, 3항의 가족 공유를 켜지 않는 한 전송되지 않습니다.

- 이름(표시용), 노선, 근무 타입, 순번, 휴무 요일 등 근무 설정
- 날짜별 수정 내용(연차, 휴무, 순번 조정), 메모, 차량번호
- 알람 설정, 정산 설정(휴무 요일, 통상시급, 무사고포상 금액)

앱을 삭제하면 위 정보도 함께 삭제됩니다.

## 2. 사진으로 노선 시간표 등록 (BusCrew)

버스 시간표 사진으로 노선 시간표를 등록할 수 있습니다. 분석 전에 짧은 보상형 광고를 봅니다('광고 제거' 구입자는 제외). 처음 사용할 때 앱에서 동의를 받습니다.

- **사진 분석**: 사용자가 고른 시간표 사진(최대 4장)은 BusCrew 서버를 거쳐 **OpenAI**(미국 AI 서비스)로 전송됩니다. OpenAI가 글자를 읽어 시간표로 바꿉니다.
  - BusCrew 서버는 관리자가 읽은 시간표가 맞는지 확인하도록 사진을 **30일 동안 보관한 뒤 자동으로 삭제**합니다. 사진은 관리자만 볼 수 있으며 다른 사용자에게 공개되지 않습니다.
  - OpenAI는 API로 받은 데이터를 AI 학습에 사용하지 않습니다. 남용 방지를 위해 최대 30일 보관한 뒤 삭제할 수 있습니다([OpenAI 개인정보처리방침](https://openai.com/policies/privacy-policy)).
  - 얼굴이나 개인정보가 담긴 사진은 고르지 마세요.
- **분석 결과**: 사용자가 저장할 수 있도록 서버에 24시간 보관한 뒤 삭제합니다.
- **노선 등록**: 저장하면 다음 정보가 서버에 등록됩니다.
  - 시간표, 요일별 운행 대수, 설정의 이름(별칭), 기기 식별값
  - 관리자가 확인해 승인한 노선의 시간표는 다른 사용자도 받을 수 있습니다. 이름과 기기 식별값은 공개되지 않습니다.
  - 등록한 노선은 관리자가 삭제하거나 사용자가 삭제를 요청할 때까지 보관됩니다.
- **이용 기록**: 남용 방지와 비용 관리를 위해 분석 요청 기록을 보관합니다. 기기 식별값, 노선 번호, 시각, 사진 수, AI 사용량, 분석 전 광고 시청 결과가 포함됩니다.

## 3. 가족 공유 (BusCrew · BusCrew 가족)

기사님이 BusCrew 설정에서 가족 공유를 켜면, 초대 코드를 받은 가족이 BusCrew 가족 앱으로 근무 일정을 볼 수 있습니다.

- **기사님 앱이 서버에 보내는 정보**:
  - 이름(별칭), 노선
  - 날짜별 근무 일정(지난달부터 3개월 뒤까지의 순번, 근무 타입, 휴무·연차 여부, 출발 시간)
  - 메모와 차량번호는 '함께 보여 주기'를 켠 경우에만 보냅니다.
- **가족 앱이 서버에 보내는 정보**:
  - 가족이 입력한 이름(예: 엄마)
  - 마지막으로 일정을 본 시각
  - 가족 앱은 기기 안(iOS는 키체인, Android는 암호화된 앱 저장소)에 접속용 토큰을 저장합니다. 서버에는 이 토큰을 알아볼 수 없게 바꾼 값(해시)만 저장됩니다.
- **볼 수 있는 사람**: 기사님이 초대한 가족만 볼 수 있습니다. 초대 코드는 24시간 뒤 만료됩니다. 기사님은 보는 가족을 언제든 내보낼 수 있습니다.
- **가족 응원**: 가족은 가족 앱에서 기사님께 응원을 보낼 수 있습니다.
  - 서버에 저장하는 정보: 정해진 응원 문구 중 고른 것, 가족이 직접 쓴 한마디(선택, 30자 이내), 보낸 가족의 이름, 보낸 시각
  - 응원은 그 공유의 기사님만 볼 수 있으며 **90일 동안 보관한 뒤 자동으로 삭제**합니다.
  - 남용을 막기 위해 가족 한 명이 하루에 보낼 수 있는 횟수를 제한합니다.
- **응원 알림 (기사님 앱)**: 응원이 오면 알림으로 알려 드리기 위해, 가족 공유를 켠 기사님 앱은 기기의 **푸시 알림 토큰**을 서버에 저장합니다.
  - 푸시 알림 토큰은 iPhone은 Apple 푸시 알림 서비스(APNs), Android는 Google의 Firebase 클라우드 메시징(FCM)에서 받습니다.
  - 알림을 보낼 때 이 토큰과 알림 문구(보낸 가족 이름, 응원 문구, 한마디)를 Apple 또는 Google에 보냅니다.
  - 알림을 받지 않으려면 휴대전화 설정에서 BusCrew 알림을 끄면 됩니다. 알림을 꺼도 응원은 앱을 열면 볼 수 있습니다.
- **보관 기간**: 기사님이 가족 공유를 끄면 서버의 일정, 가족 목록, 받은 응원, 푸시 알림 토큰이 즉시 삭제됩니다. **180일 동안 갱신되지 않은 공유**도 자동으로 삭제됩니다.

## 4. 기기 인증 (App Attest · Play Integrity)

서버를 보호하기 위해, 사진 분석·노선 등록·가족 공유를 요청할 때 정품 앱인지 확인합니다.

- **iPhone**: Apple의 App Attest를 사용합니다. 이때 만들어지는 기기별 키 식별값을 서버에 저장합니다.
- **Android**: Google의 Play Integrity API를 사용합니다. 앱이 Google에서 받은 확인 토큰을 서버가 Google에 보내 Google Play에서 설치한 정품 앱인지, 정상 기기인지 확인합니다. 확인 결과만 쓰고 토큰은 저장하지 않으며, 요청이 같은 기기에서 왔는지 구분하는 데는 앱이 만든 무작위 식별값을 씁니다.

이 값들은 요청이 같은 기기에서 왔는지 구분하는 데만 쓰이며, 광고나 추적에는 쓰이지 않습니다.

**앱 이용 현황 (BusCrew)**: 앱을 열 때(최대 6시간에 한 번)와 보상형 광고를 본 뒤에 다음 정보를 기기별 무작위 식별값과 함께 서버로 보냅니다. 서비스 운영 현황(사용자 수, 앱 버전, 광고 시청)을 파악하는 데만 쓰이며, 이름과 근무 일정은 보내지 않습니다.

- 앱 버전, 기종, OS 버전(iOS 또는 Android), 설정한 노선 번호
- '광고 제거' 구입 여부, 보상형 광고 시청 결과(끝까지 봄·중간에 닫음·불러오지 못함)와 시각

**사용 통계 (BusCrew · BusCrew 가족)**: 어떤 화면과 기능이 쓰이는지 알고 앱을 개선하기 위해 **Google 애널리틱스 for Firebase**를 사용합니다.

- **보내는 정보**:
  - 본 화면(달력, 시간표, 설정, 정산 등)
  - 기능을 쓴 기록과 결과: 첫 설정 완료, 날짜 수정 종류(휴무·연차·순번 등), 메모·차량번호 저장 여부, 알람 켜기·끄기와 알람 알림으로 앱을 연 것, 사진 분석 시작(사진 장수, 광고 시청 결과)·결과(성공 또는 실패 사유)·노선 등록 결과, '광고 제거' 구입·복원 결과, 정산 잠금 해제 성공 여부와 정산 설정 여부, 가족 초대 코드 만들기·공유·내보내기, 가족 앱 연결 결과, 응원 보내기(응원 종류, 한마디를 썼는지 여부, 결과)와 응원 알림으로 앱을 연 것
  - 설정 상태: 기사님 앱·가족 앱 구분, 노선 번호, 알람·정산 사용 여부, '광고 제거' 구입 여부
  - Google 애널리틱스가 자동으로 수집하는 정보: 앱 설치마다 만들어지는 무작위 식별값(앱 인스턴스 ID), 앱 버전, 기종, OS 버전, 언어, IP 주소로 추정한 국가·지역, 첫 실행·사용 시간
- **보내지 않는 정보**: 이름, 날짜별 근무 일정, 메모와 차량번호 내용, 응원 한마디 내용, 시급·급여 금액, 사진, 초대 코드
- 사용 통계에는 광고 식별자(IDFA·광고 ID)를 수집하지 않고, 광고 개인화와 Google과의 데이터 공유 설정은 모두 끕니다. 통계는 집계해서만 보며, 광고나 다른 앱·웹사이트 활동 추적에는 쓰이지 않습니다. (광고에 쓰이는 정보는 5항을 보세요.)
- Google 애널리틱스의 데이터 보관 기간(2개월)이 지나면 사용자별 기록은 삭제됩니다. 앱을 삭제했다가 다시 설치하면 새 식별값이 만들어져 이전 기록과 연결되지 않습니다. 자세한 내용은 [Google이 데이터를 사용하는 방법](https://policies.google.com/technologies/partner-sites)을 참고하세요.

## 5. 광고 (Google AdMob)

두 앱은 화면 하단에 Google AdMob 배너 광고를 표시하고, BusCrew는 사진 분석 전에 전체 화면 보상형 광고를 표시합니다. 광고를 표시하고, 관심사에 맞는 광고(맞춤 광고)를 고르고, 성과를 측정하기 위해 Google이 다음 정보를 수집할 수 있습니다.

- 기기 정보(기종, OS 버전), 광고 식별자(iPhone의 IDFA·Android의 광고 ID)
- IP 주소로 추정한 대략적인 위치
- 광고 노출·클릭 등 광고와의 상호작용, 오류 진단 정보

앱은 **맞춤 광고**를 요청합니다. Google은 광고 식별자로 다른 회사의 앱·웹사이트 활동과 연결해 관심사에 맞는 광고를 고를 수 있습니다.

- **iPhone**: 앱이 처음에 '앱 추적 허용(ATT)'을 묻습니다. 허용한 경우에만 광고 식별자(IDFA)가 광고에 쓰입니다. 거부해도 앱은 똑같이 쓸 수 있으며, 이때 Google은 광고 식별자 없이 제한된 범위에서 광고를 고릅니다. 나중에 iPhone 설정 > 개인정보 보호 및 보안 > 추적에서 바꿀 수 있습니다.
- **Android**: 광고 ID가 광고에 쓰입니다. 휴대전화 설정 > 개인정보 보호(또는 Google) > 광고에서 광고 ID를 삭제하거나 재설정할 수 있으며, 삭제하면 맞춤 광고에 쓰이지 않습니다.

이름, 근무 일정, 급여 등 앱 안의 정보는 광고에 쓰이지 않습니다. 자세한 내용은 [Google 개인정보처리방침](https://policies.google.com/privacy)과 [Google 광고 정책](https://policies.google.com/technologies/ads)을 참고하세요.

**광고 제거**: BusCrew 설정의 '광고 제거'를 한 번 구입하면 배너·보상형 광고와 광고 요청이 모두 중단됩니다.

## 6. 기기 기능 사용

- **사진**: 사용자가 시스템 사진 선택 화면에서 직접 고른 사진만 앱이 받습니다. 사진 보관함 전체에는 접근하지 않습니다.
- **Face ID·지문 / 기기 암호**: 정산 화면을 보호하는 데 사용합니다. 인증은 iOS 또는 Android가 처리하며, 앱은 얼굴·지문 정보나 암호에 접근하지 않습니다.
- **알림·알람**: 기상과 출발 시간을 알려 주는 데 사용합니다. 알람은 기기 안에서만 예약됩니다. 가족 응원 알림은 3항과 같이 푸시 알림으로 받습니다. Android에서는 정확한 시각에 울리도록 '알람 및 리마인더' 권한을 쓰고, 기상 알람은 잠금 화면 위에 전체 화면으로 표시합니다.

## 7. 제3자 제공 및 처리 위탁

| 받는 곳 | 목적 | 정보 |
|---|---|---|
| OpenAI (미국) | 시간표 사진 분석 | 사용자가 고른 시간표 사진 |
| Google (AdMob) | 광고 표시 | 5항의 광고 관련 정보 |
| Google (Google 애널리틱스 for Firebase) | 사용 통계 | 4항의 사용 통계 정보 |
| Apple | 기기 인증, 구입 처리 (iPhone) | App Attest, 앱 내 구입 |
| Google (Google Play) | 기기 인증, 구입 처리 (Android) | Play Integrity 확인 토큰, Google Play 결제 |
| Apple (APNs) | 가족 응원 알림 (iPhone) | 푸시 알림 토큰, 알림 문구 |
| Google (Firebase 클라우드 메시징) | 가족 응원 알림 (Android) | 푸시 알림 토큰, 알림 문구 |

위 경우를 제외하고 사용자의 정보를 제3자에게 제공하거나 판매하지 않습니다.

## 8. 삭제 요청

- **가족 공유**: BusCrew 설정에서 가족 공유를 끄면 서버의 공유 정보(일정, 가족 목록, 받은 응원, 푸시 알림 토큰)가 즉시 삭제됩니다. 가족 앱에서는 '그만 보기'로 직접 나갈 수 있습니다.
- **그 밖의 정보**: 서버에 저장된 노선 등록 정보나 이용 기록의 삭제를 원하시면 아래 이메일로 노선 번호와 등록 날짜를 알려 주세요. 확인 후 삭제합니다.

## 9. 아동의 개인정보

두 앱은 아동을 대상으로 하지 않으며, 아동의 개인정보를 의도적으로 수집하지 않습니다.

## 10. 변경 및 문의

이 방침이 바뀌면 이 페이지에 게시합니다. 문의는 [contact@jangnjin.com](mailto:contact@jangnjin.com)으로 연락해 주세요.

---

## Privacy Policy (English)

Effective date: January 1, 2027

Operator: Jangnjin (장엔진) · Contact: [contact@jangnjin.com](mailto:contact@jangnjin.com)

This policy applies to **BusCrew** (driver app) and **BusCrew Family** (family app) on both iPhone (iOS) and Android. Neither app has accounts or logins. Work information stays on your device. It is sent to the BusCrew server only when you use one of these features:

- registering a route timetable from photos
- downloading routes
- family sharing
- viewing live bus locations (only the route number is sent, no personal information)

BusCrew also sends app usage status (see "App usage status" below), and both apps send usage statistics to Google Analytics (see "Usage statistics" below) so we can understand how the service is used and improve the apps. Neither includes your name or work schedule.

**On-device data.** Work settings (display name, route, shift type, order, days off), per-day changes, memos, vehicle numbers, alarm and pay-settlement settings are stored only on your device unless you turn on family sharing. Deleting the app deletes this data.

**Timetable photos (BusCrew).** You can register a route timetable from photos. A short rewarded ad is shown before each analysis (not for "Remove Ads" buyers). The app asks for your consent the first time.

- **Photo analysis.** Up to 4 photos you choose are sent through the BusCrew server to **OpenAI** (a US AI service) to read the timetable.
  - The BusCrew server keeps the photos for **30 days** so an administrator can check the result, then deletes them automatically. Only administrators can see them; they are never shown to other users.
  - OpenAI does not use API data for training and may keep it for up to 30 days for abuse monitoring.
- **Analysis results** are kept for 24 hours so you can save them.
- **Route registration.** When you save, the server keeps the timetable, bus counts per day, your display name and a device identifier.
  - Once an administrator approves a timetable, other users can download it. Your name and device identifier are never shown.
- **Usage records.** Analysis requests are logged for abuse prevention and cost control: device identifier, route, time, photo count, AI usage and the rewarded-ad result.

**Family sharing.**

- When a driver turns on family sharing, the server stores:
  - the driver's display name and route
  - the day-by-day schedule from last month to three months ahead
  - memos and vehicle numbers only if those options are on
- Family members join with an invite code that expires after 24 hours. Each family member provides:
  - a display name
  - the time they last viewed the schedule
  - The family app keeps its access token on the device (Keychain on iOS, encrypted app storage on Android). The server stores only a hash of it.
- **Family cheers.** Family members can send the driver a cheer from the family app. The server stores the chosen preset cheer, an optional short message (up to 30 characters), the sender's display name and the time. Only that share's driver can see cheers, and they are deleted automatically after **90 days**. The number of cheers per family member per day is limited to prevent abuse.
- **Cheer notifications (BusCrew).** To notify the driver of a new cheer, a BusCrew app with family sharing on stores the device's **push notification token** on the server. The token comes from Apple Push Notification service (iPhone) or Google Firebase Cloud Messaging (Android); when a cheer arrives, the token and the notification text (sender name, cheer, message) are sent to Apple or Google. Turn off BusCrew notifications in your phone's settings to stop them; cheers still appear when you open the app.
- Turning sharing off immediately deletes the schedule, family list, cheers and push notification token. Shares not updated for 180 days are deleted automatically.

**Device attestation.** Requests for photo analysis, route registration and family sharing are checked to come from the genuine app. On iPhone, Apple App Attest is used and the resulting per-device key identifier is stored. On Android, the Google Play Integrity API is used: the server sends the app's token to Google to confirm the app was installed from Google Play on a genuine device. Only the verdict is used and the token is not stored; a random app-generated identifier tells requests from the same device apart. These are never used for advertising or tracking.

**App usage status (BusCrew).** When the app is opened (at most once every 6 hours) and after a rewarded ad, the app sends the following with a random per-device identifier. It is used only to understand how the service is used (number of users, app versions, ad views). Your name and work schedule are never sent.

- app version, device model, OS version (iOS or Android), selected route number
- whether "Remove Ads" was purchased, rewarded-ad results (watched, closed early, failed to load) and their times

**Usage statistics (BusCrew and BusCrew Family).** Both apps use **Google Analytics for Firebase** to learn which screens and features are used.

- **Sent:**
  - screens viewed (calendar, timetable, settings, settlement and so on)
  - feature use and its outcome: finishing first setup, the kind of day edit (day off, annual leave, order and so on), saving a memo or vehicle number, turning alarms on or off and opening the app from an alarm, starting a photo analysis (photo count, rewarded-ad result) and its result (success or failure reason), route registration result, "Remove Ads" purchase and restore results, settlement unlock success and whether settlement is set up, creating, sharing and revoking family invites, the family app's join result, sending a cheer (cheer kind, whether a message was written, result) and opening the app from a cheer notification
  - settings state: driver or family app, route number, whether alarms and settlement are on, whether "Remove Ads" was purchased
  - collected automatically by Google Analytics: a random per-install identifier (app instance ID), app version, device model, OS version, language, country and region estimated from your IP address, first open and engagement time
- **Never sent:** your name, day-by-day schedule, memo and vehicle number text, cheer message text, hourly wage or pay amounts, photos, invite codes
- Usage statistics do not collect advertising identifiers (IDFA, Android advertising ID), and ad personalization and data sharing with Google are turned off for them (see "Advertising" for ads). Statistics are viewed only in aggregate and are never used for advertising or to track you across other apps or websites.
- User-level records are deleted after the Google Analytics retention period (2 months). Reinstalling the app creates a new identifier that is not linked to earlier records. See [How Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites).

**Advertising.** Both apps show Google AdMob banner ads, and BusCrew shows a full-screen rewarded ad before photo analysis. Ads may collect the following:

- device information and advertising identifiers (IDFA on iPhone, advertising ID on Android)
- approximate location from your IP address
- ad interactions and diagnostics

The apps request **personalized ads**. Google may link the advertising identifier with your activity in other companies' apps and websites to choose relevant ads.

- **iPhone:** the app asks for App Tracking Transparency permission. The IDFA is used for ads only if you allow it. You can deny it and still use the app fully; you can change it later in Settings > Privacy & Security > Tracking.
- **Android:** the advertising ID is used for ads. You can delete or reset it in your phone's settings (Privacy or Google > Ads).

Information in the app, such as your name, schedule or pay, is never used for ads. A one-time "Remove Ads" purchase in BusCrew stops all banner and rewarded ads and ad requests.

**Device features.**

- **Photos.** Only photos you pick in the system photo picker are accessed.
- **Face ID, fingerprint / passcode.** Protects the settlement screen. Authentication is handled by iOS or Android.
- **Alarms.** Scheduled on the device only. On Android, the app uses the "Alarms & reminders" permission for exact times and shows the wake-up alarm full screen over the lock screen.

**Third parties.**

- OpenAI (photo analysis)
- Google AdMob (ads)
- Google Analytics for Firebase (usage statistics)
- Apple (attestation and purchases on iPhone)
- Google Play (Play Integrity attestation and Google Play billing on Android)
- Apple Push Notification service and Google Firebase Cloud Messaging (cheer notifications)

No information is sold or otherwise shared.

**Deletion.** Turn off family sharing to delete shared data, or leave a share from the family app. To delete route registrations or usage records, email us with the route number and date.

The apps are not directed to children. Changes to this policy will be posted on this page. Contact: [contact@jangnjin.com](mailto:contact@jangnjin.com)
