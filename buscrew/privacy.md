---
title: "BusCrew 개인정보 처리방침"
permalink: /buscrew/privacy/
layout: single
author_profile: false
share: false
---

시행일: 2026년 12월 12일

BusCrew(이하 '앱')와 가족용 앱 'BusCrew 가족'은 회원가입·로그인이 없습니다. 근무 정보는 기본적으로 기기 안에만 저장되며, 사용자가 아래 기능을 직접 사용할 때에만 필요한 정보를 개발자가 운영하는 서버로 보냅니다.

## 1. 기기에 저장되는 정보

아래 정보는 **사용자의 기기 안에만** 저장됩니다. 앱을 삭제하면 함께 삭제됩니다.

- 이름(표시용), 노선, 근무 타입, 순번, 휴무 요일 등 근무 설정
- 날짜별 수정 내용(연차, 휴무, 순번 조정), 메모, 차량번호
- 알람 설정
- 정산 설정(휴무 요일, 통상시급, 무사고포상 금액)

## 2. 서버로 보내는 정보

다음 기능을 사용할 때에만 개발자가 운영하는 서버로 정보를 보냅니다.

**노선 시간표 사진 등록**
- 보내는 정보: 사용자가 고른 시간표 사진, 노선 번호, 올린 사람 이름(선택 입력)
- 사진은 시간표를 읽기 위해 **OpenAI**의 API로 전달되어 분석되며, 개발자의 서버에는 사진을 저장하지 않습니다. OpenAI의 처리 방식은 [OpenAI 개인정보처리방침](https://openai.com/policies/privacy-policy)을 참고하세요.
- 분석된 시간표는 관리자 검토를 거쳐 승인되면 같은 노선의 다른 사용자에게 제공됩니다.

**가족 공유**
- 보내는 정보: 기사님 이름(별칭), 노선, 오늘부터 일정 기간의 근무 일정(근무 타입, 순번, 출발 시간, 휴무·연차). 메모와 차량번호는 '메모 공유'·'차량번호 공유'를 켰을 때에만 보냅니다.
- 공유 일정은 기사님이 초대한 가족만 볼 수 있습니다. 가족 앱에서는 가족이 정한 표시 이름(예: 엄마)과 마지막으로 일정을 본 시각을 저장합니다.
- 기사님이 공유를 중지하면 서버의 공유 일정과 가족 연결이 즉시 삭제됩니다. 기사님 앱에서 **180일 동안 일정이 갱신되지 않으면** 자동으로 삭제됩니다.

**기기 확인과 구입 확인**
- 서버를 정상적인 앱에서만 사용할 수 있도록 Apple App Attest로 만든 기기 키를 사용합니다. 이 키는 개인을 식별하지 않으며, 요청 횟수 제한과 위 기능 제공에만 사용합니다.
- 시간표 사진 등록은 '광고 제거' 구입자만 사용할 수 있어, Apple이 서명한 구입 증명을 함께 보냅니다. 서버는 구입 여부를 확인하고, 하루 사용 횟수 관리를 위해 구입 거래 번호만 저장합니다. 결제 정보는 받지 않습니다.

서버로 보낸 정보는 위 목적으로만 사용하며 판매하거나 광고에 사용하지 않습니다.

## 3. 광고(Google AdMob)

앱은 무료로 제공되며, 화면 하단에 Google AdMob 광고를 표시합니다. 광고를 표시하고 성과를 측정하기 위해 Google이 다음 정보를 수집할 수 있습니다.

- 기기 정보(기종, OS 버전), 광고 식별에 필요한 기기 내 식별자
- IP 주소로 추정한 대략적인 위치
- 광고 노출·클릭 등 광고와의 상호작용, 오류 진단 정보

앱은 **비맞춤형 광고만** 요청하며, 앱 추적 허용(ATT)을 요청하지 않으므로 다른 회사의 앱·웹사이트 활동을 추적하는 데 사용하지 않습니다. 자세한 내용은 [Google 개인정보처리방침](https://policies.google.com/privacy)과 [Google 광고 정책](https://policies.google.com/technologies/ads)을 참고하세요.

**광고 제거**: 설정의 '광고 제거'를 한 번 구입하면 광고와 광고 요청이 모두 중단됩니다. 결제는 Apple이 처리하며, 앱은 결제 정보에 접근하지 않습니다.

## 4. 기기 기능 사용

- **Face ID / 기기 암호**: 정산 화면을 보호하기 위해 사용합니다. 인증은 iOS가 처리하며, 앱은 얼굴 정보나 암호에 접근하지 않습니다.
- **사진**: 시간표 사진 등록 시 사용자가 고른 사진에만 접근합니다.
- **알림·알람**: 기상 및 출발 시간을 알려 드리기 위해 사용합니다. 알람은 기기 안에서만 예약됩니다.

## 5. 제3자 제공

다음을 제외하고 사용자의 정보를 제3자에게 제공하지 않습니다.

- Google AdMob: 광고 제공(3항)
- OpenAI: 시간표 사진 분석(2항)

## 6. 정보 삭제 요청

가족 공유는 앱에서 공유를 중지하면 바로 삭제됩니다. 그 밖의 정보 삭제를 원하시면 아래 메일로 요청해 주세요.

## 7. 아동의 개인정보

앱은 아동을 대상으로 하지 않으며, 아동의 개인정보를 의도적으로 수집하지 않습니다.

## 8. 변경 및 문의

이 방침이 바뀌면 이 페이지에 게시합니다. 문의는 [soolbe@gmail.com](mailto:soolbe@gmail.com)으로 연락해 주세요.

---

## Privacy Policy (English)

Effective date: December 12, 2026

BusCrew and the companion app "BusCrew 가족" (BusCrew Family) have no account or login. Your work information is stored on your device, and is sent to the developer's server only when you use the features below.

**On-device data.** Work settings (display name, route, shift type, order, days off), per-day changes, memos, vehicle numbers, alarm settings and pay-settlement settings are stored only on your device. Deleting the app deletes this data.

**Data sent to our server.**
- *Timetable photo registration:* the photos you select, the route number and an optional uploader name. Photos are sent to **OpenAI**'s API to read the timetable and are not stored on our server ([OpenAI Privacy Policy](https://openai.com/policies/privacy-policy)). After review, an approved timetable is offered to other users of the same route.
- *Family sharing:* your display name, route and upcoming work schedule (shift, order, departure times, days off); memos and vehicle numbers only if you turn those options on. Only family members you invite can see it. The family app stores the label the family member chooses and when they last viewed the schedule. Stopping sharing deletes it immediately; shares not updated for **180 days** are deleted automatically.
- *Device and purchase checks:* an Apple App Attest device key, used only to protect the server and apply usage limits; for timetable registration (available to Remove Ads purchasers), an Apple-signed purchase proof; the server stores only the transaction ID to apply daily limits and never receives payment details.

We use this data only for these purposes and never sell it or use it for advertising.

**Advertising.** The app shows banner ads from **Google AdMob**. Google may collect device information (model, OS version), an on-device identifier used for advertising, approximate location derived from your IP address, ad interactions and diagnostic data. The app requests **non-personalized ads only** and does not ask for App Tracking Transparency permission. See the [Google Privacy Policy](https://policies.google.com/privacy) and [how Google uses information from apps that use its services](https://policies.google.com/technologies/ads). A one-time "Remove Ads" purchase stops all ads and ad requests; payments are handled by Apple.

- **Face ID / device passcode** protects the settlement screen; authentication is handled by iOS.
- **Photos** — the app accesses only the photos you select for timetable registration.
- **Notifications / alarms** are scheduled on the device only.

Apart from Google AdMob (advertising) and OpenAI (timetable photo analysis), we do not share your information with third parties. To request deletion of other data, email us. The app is not directed to children and does not knowingly collect children's personal information.

Changes to this policy will be posted on this page. Contact: [soolbe@gmail.com](mailto:soolbe@gmail.com)
