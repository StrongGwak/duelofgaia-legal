---
title: Privacy Policy — Duel Of Gaia
---

# Privacy Policy — Duel Of Gaia

**English** · [한국어](#개인정보처리방침--duel-of-gaia)

---

**Last updated:** August 28, 2026
**Applies to:** Duel Of Gaia for Android (package `com.DoGStudio.DuelofGaia`)
**Operator:** DoG Studio

## 1. Overview

DoG Studio ("we", "us") operates the game **Duel Of Gaia** ("the Game"). This
Privacy Policy explains what information the Game collects, why we collect it,
who processes it on our behalf, and how you can have it deleted.

The Game signs you in automatically through **Google Play Games Services** the
first time you launch it. There is no sign-up form and we never ask for your
name, email address, or password. We do, however, create a server-side record so
that your match history and statistics survive across devices, and the Game
displays advertisements. Both are described below.

This Policy replaces the version dated August 15, 2026, which stated that the
Game collected no information. That statement was accurate for the build
published at the time and is no longer accurate for the current build.

## 2. Information We Collect

### 2.1 Account and identifier

When you first launch the Game, our server asks Google Play Games Services for
your player profile and creates an account record.

| Data | Purpose |
|---|---|
| Play Games player ID | Identifies your account. Stored as `pgs_<player ID>` |
| Play Games display name | Shown in-game so you can confirm which account is active |
| Platform (`android`) | Distinguishes Android accounts from Steam accounts |
| Account creation time, last sign-in time | Account maintenance |

This identifier is **pseudonymous**. We receive no email address, no real name,
and no Google account password. The identifier is derived from your Play Games
player ID, so if you delete your account and sign in again, the same identifier
is produced — but no data from before the deletion is restored.

### 2.2 Gameplay records

Each time you finish a match, the Game uploads a record of it.

| Data | Purpose |
|---|---|
| Stage played, win or loss, difficulty setting | Progress and statistics |
| Your deck name, theme, type, and card list | Deck performance statistics |
| Opponent deck name, theme, type, and card list | Matchup statistics |
| Time the match was played | Ordering and statistics |

We also keep running totals derived from these records (per deck, per stage, per
matchup, per card combination).

We do **not** collect your location, contacts, photos, files, microphone or
camera input, or any content you did not generate inside the Game.

### 2.3 Advertising

The Game displays advertisements supplied by **Google AdMob**. To serve and
measure ads, the Google Mobile Ads SDK collects the following from your device:

| Data | Purpose |
|---|---|
| Advertising ID (AAID) | Ad selection, frequency capping, measurement |
| Device and network information (model, OS version, coarse region, IP address) | Ad delivery and fraud prevention |
| Ad interaction events (impressions, clicks) | Ad measurement and billing |

Ads are **personalized** by default where permitted. See section 6.

### 2.4 What we do not use

The Game contains **no** analytics SDK, **no** crash reporting SDK, and **no**
in-app purchases. We do not build advertising or marketing profiles of you, and
we do not sell your information to anyone.

## 3. Information Stored Only on Your Device

The following is written to the Game's private storage on your device and is
never transmitted to us.

| File | Contents |
|---|---|
| `save.json` | Game progress, unlock status, deck configuration |
| `settings.json` | Volume, language, display, and other user settings |
| `pending_sessions.json` | Match records waiting to upload when you are offline |
| App preferences | Cached display name, ad frequency counter, your advertising consent choices |

These files are removed when you uninstall the Game or clear its data. Note that
`pending_sessions.json` holds records that have not yet reached our server; once
uploaded they are covered by section 2.2.

## 4. Who Processes Your Information

We use **Google LLC** as a data processor. We disclose your information to no
one else.

| Service | Role |
|---|---|
| Google Play Games Services | Sign-in and player profile |
| Firebase Authentication | Issues the session credential for your account |
| Cloud Firestore, Cloud Functions | Stores account, match, and statistics data |
| Google AdMob | Serves and measures advertisements |

Google processes this data under its own terms as our processor, except for
AdMob, where Google also acts as an independent controller for advertising
purposes. Google's privacy policy: <https://policies.google.com/privacy>

## 5. Where Your Information Is Stored

Our Cloud Firestore database and Cloud Functions run in the **`asia-northeast3`
(Seoul, Republic of Korea)** region. Your account record, match records, and
statistics are stored in the Republic of Korea.

Two components are processed outside the Republic of Korea:

| Component | Data | Destination |
|---|---|---|
| Firebase Authentication | Account identifier and session credential | Google infrastructure; no region selection is offered |
| Google AdMob | The data listed in section 2.3 | Google advertising infrastructure |

By using the Game you consent to this transfer. If you do not consent, do not
use the Game; you may delete your account at any time under section 9.

## 6. Advertising Choices

The Game shows a full-screen advertisement after a match, and only when you
leave to the stage selection screen. It never interrupts play.

**In the European Economic Area, the United Kingdom, and Switzerland**, the Game
presents a Google-certified consent form the first time you play, and serves
personalized ads only if you consent. You can reopen that form and change your
choice at any time.

**Elsewhere**, ads are personalized by default. You can limit this on your
device:

- **Android 12 and earlier:** Settings › Google › Ads › *Opt out of Ads
  Personalization*
- **Android 13 and later:** Settings › Privacy › Ads › *Delete advertising ID*

Google's ad settings are also available at <https://adssettings.google.com>.

## 7. Permissions

The Game requests the following. It does **not** request location, camera,
microphone, contacts, or access to your photos and media.

| Permission | Reason |
|---|---|
| `INTERNET`, `ACCESS_NETWORK_STATE` | Sign-in, uploading match records, loading ads |
| `AD_ID`, `ACCESS_ADSERVICES_*` | Advertising identifier, as described in section 2.3 |
| `VIBRATE` | Haptic feedback |
| `WAKE_LOCK`, `FOREGROUND_SERVICE`, `POST_NOTIFICATIONS` | Required by bundled Google libraries |

## 8. Children's Privacy

The Game is directed to users **aged 13 and over** and is not intended for
children under 13 (or the equivalent minimum age in your jurisdiction).

We do not knowingly collect information from children under that age. If you
believe a child under that age has used the Game and created an account, contact
us at the address in section 12 and we will delete the account and all associated
data.

## 9. Retention and Deletion

We keep your account record, match records, and statistics for as long as your
account exists. We retain nothing after deletion — there is no backup copy, no
anonymized residue, and no legal-hold exception.

You can delete your account and all of the data in sections 2.1 and 2.2 in two
ways:

1. **In the Game:** Settings › Delete Account.
2. **On the web:** <https://stronggwak.github.io/duelofgaia-legal/delete-account/>

Deletion removes your account record, every match record, every statistic
derived from them, and your Firebase Authentication user. It does not affect
your Google account or your Play Games profile, which belong to Google.

Data stored only on your device (section 3) is removed by uninstalling the Game
or by clearing its data in **Settings › Apps › Duel Of Gaia › Storage**.

Advertising data held by Google is governed by Google's own retention practices;
use the controls in section 6 to limit it.

## 10. Security

Access to our database is restricted by server-side security rules that permit
each account to read and write only its own records. Traffic between the Game
and our servers uses HTTPS. Data saved on your device is isolated from other
applications by the Android application sandbox.

No system is perfectly secure. If a breach affecting your information occurs, we
will notify affected users and the competent authority as required by applicable
law.

## 11. Changes to This Policy

If we revise this Policy we will post the revised version here and update the
"Last updated" date. If a future version of the Game introduces a feature that
collects data not described here, we will update this Policy before that feature
ships.

## 12. Contact

- **Operator:** DoG Studio
- **Email:** rhkrrkdgks@gmail.com

---
---

# 개인정보처리방침 — Duel Of Gaia

[English](#privacy-policy--duel-of-gaia) · **한국어**

---

**최종 수정일:** 2026년 8월 28일
**적용 대상:** Duel Of Gaia (Android, 패키지명 `com.DoGStudio.DuelofGaia`)
**운영자:** DoG Studio

## 1. 개요

DoG Studio(이하 "당사")는 게임 **Duel Of Gaia**(이하 "본 게임")를 운영합니다. 본
방침은 본 게임이 어떤 정보를 수집하고, 왜 수집하며, 누가 당사를 대신해 처리하고,
어떻게 삭제할 수 있는지를 설명합니다.

본 게임은 최초 실행 시 **Google Play 게임즈 서비스**를 통해 자동으로 로그인합니다.
회원가입 절차가 없으며 이름·이메일·비밀번호를 요구하지 않습니다. 다만 전적과 통계를
기기 간에 유지하기 위해 서버에 계정 기록을 생성하며, 광고를 게재합니다. 두 항목을
아래에서 설명합니다.

본 방침은 "정보를 수집하지 않는다"고 기재했던 2026년 8월 15일자 방침을 대체합니다.
해당 문구는 당시 배포본 기준으로는 정확했으나 현재 배포본에는 해당하지 않습니다.

## 2. 수집하는 정보

### 2.1 계정 및 식별자

최초 실행 시 당사 서버가 Google Play 게임즈 서비스로부터 플레이어 프로필을 조회하여
계정 기록을 생성합니다.

| 항목 | 목적 |
|---|---|
| Play 게임즈 플레이어 ID | 계정 식별. `pgs_<플레이어 ID>` 형태로 저장 |
| Play 게임즈 표시 이름 | 게임 내 표시 — 어떤 계정이 활성인지 확인용 |
| 플랫폼(`android`) | Android 계정과 Steam 계정 구분 |
| 계정 생성 시각, 최근 로그인 시각 | 계정 관리 |

이 식별자는 **가명 정보**입니다. 당사는 이메일 주소, 실명, Google 계정 비밀번호를
전달받지 않습니다. 식별자는 Play 게임즈 플레이어 ID로부터 생성되므로, 계정을 삭제한
뒤 다시 로그인하면 동일한 식별자가 만들어집니다. 다만 삭제 이전의 데이터는 복구되지
않습니다.

### 2.2 게임 플레이 기록

한 판이 끝날 때마다 해당 경기 기록을 업로드합니다.

| 항목 | 목적 |
|---|---|
| 플레이한 스테이지, 승패, 난이도 설정 | 진행도 및 통계 |
| 사용한 덱의 이름·테마·유형·카드 구성 | 덱 성능 통계 |
| 상대 덱의 이름·테마·유형·카드 구성 | 상성 통계 |
| 경기 시각 | 정렬 및 통계 |

위 기록으로부터 산출한 누적 집계(덱별·스테이지별·상성별·조합별)도 함께 보관합니다.

당사는 위치정보, 연락처, 사진, 파일, 마이크·카메라 입력, 그 밖에 이용자가 본 게임
안에서 생성하지 않은 어떠한 내용도 수집하지 않습니다.

### 2.3 광고

본 게임은 **Google AdMob**이 제공하는 광고를 게재합니다. 광고 게재 및 성과 측정을
위해 Google Mobile Ads SDK가 이용자 기기로부터 다음을 수집합니다.

| 항목 | 목적 |
|---|---|
| 광고 식별자(AAID) | 광고 선택, 노출 빈도 제한, 성과 측정 |
| 기기 및 네트워크 정보(모델, OS 버전, 대략적 지역, IP 주소) | 광고 전송 및 부정 방지 |
| 광고 상호작용 기록(노출, 클릭) | 광고 성과 측정 및 정산 |

광고는 허용되는 지역에서 기본적으로 **맞춤 광고**로 제공됩니다. 6절을 참조하십시오.

### 2.4 사용하지 않는 것

본 게임에는 분석(Analytics) SDK, 충돌 보고 SDK, 인앱 결제가 **없습니다.** 당사는
이용자에 대한 광고·마케팅 프로필을 구축하지 않으며, 이용자의 정보를 누구에게도
판매하지 않습니다.

## 3. 기기에만 저장되는 정보

다음은 이용자 기기의 앱 전용 저장 영역에 기록되며 당사로 전송되지 않습니다.

| 파일 | 내용 |
|---|---|
| `save.json` | 게임 진행도, 해금 상태, 덱 구성 |
| `settings.json` | 음량, 언어, 화면 등 사용자 설정 |
| `pending_sessions.json` | 오프라인 상태에서 업로드를 대기 중인 경기 기록 |
| 앱 설정값 | 표시 이름 캐시, 광고 노출 카운터, 광고 동의 선택값 |

앱을 삭제하거나 데이터를 삭제하면 함께 제거됩니다. 다만 `pending_sessions.json`은
아직 서버에 도달하지 않은 기록이며, 업로드된 뒤에는 2.2절의 적용을 받습니다.

## 4. 정보를 처리하는 자

당사는 **Google LLC**를 수탁자로 이용합니다. 그 외 제3자에게 이용자의 정보를
제공하지 않습니다.

| 서비스 | 역할 |
|---|---|
| Google Play 게임즈 서비스 | 로그인 및 플레이어 프로필 |
| Firebase Authentication | 계정 세션 자격 증명 발급 |
| Cloud Firestore, Cloud Functions | 계정·경기·통계 데이터 저장 |
| Google AdMob | 광고 게재 및 성과 측정 |

Google은 자사 약관에 따라 당사의 수탁자로서 위 데이터를 처리합니다. 다만 AdMob의
경우 Google은 광고 목적에 한하여 독자적인 처리자의 지위도 함께 가집니다.
Google 개인정보처리방침: <https://policies.google.com/privacy>

## 5. 정보의 보관 위치

당사의 Cloud Firestore 데이터베이스와 Cloud Functions는 **`asia-northeast3`
(대한민국 서울)** 리전에서 운영됩니다. 계정 기록, 경기 기록, 통계는 대한민국 내에
저장됩니다.

다음 두 항목은 국외에서 처리됩니다.

| 구성 요소 | 이전되는 정보 | 이전 국가·목적 |
|---|---|---|
| Firebase Authentication | 계정 식별자 및 세션 자격 증명 | Google 인프라. 리전 선택 기능이 제공되지 않음 |
| Google AdMob | 2.3절에 기재된 정보 | Google 광고 인프라. 광고 게재 및 측정 |

이전받는 자는 Google LLC이며, 이전 시기는 각 기능이 동작하는 시점(로그인 시, 광고
요청 시)입니다. 보유 기간은 9절과 같습니다.

본 게임을 이용함으로써 위 국외 이전에 동의하는 것으로 봅니다. 동의하지 않으시는
경우 본 게임을 이용하지 마시고, 9절에 따라 언제든지 계정을 삭제할 수 있습니다.

## 6. 광고 관련 선택권

본 게임은 한 판이 끝나고 스테이지 선택 화면으로 나갈 때에만 전면 광고를 게재하며,
플레이 도중에는 광고로 화면을 가리지 않습니다.

**유럽경제지역·영국·스위스**에서는 최초 실행 시 Google 인증 동의 양식을 표시하고,
동의한 경우에만 맞춤 광고를 제공합니다. 해당 양식은 언제든 다시 열어 선택을 변경할
수 있습니다.

**그 외 지역**에서는 맞춤 광고가 기본 제공됩니다. 기기에서 다음과 같이 제한할 수
있습니다.

- **Android 12 이하:** 설정 › Google › 광고 › *광고 개인 최적화 선택 해제*
- **Android 13 이상:** 설정 › 개인정보 보호 › 광고 › *광고 ID 삭제*

Google 광고 설정: <https://adssettings.google.com>

## 7. 앱 권한

본 게임이 요청하는 권한은 다음과 같습니다. 위치, 카메라, 마이크, 연락처,
사진·미디어 접근 권한은 **요청하지 않습니다.**

| 권한 | 사유 |
|---|---|
| `INTERNET`, `ACCESS_NETWORK_STATE` | 로그인, 경기 기록 업로드, 광고 수신 |
| `AD_ID`, `ACCESS_ADSERVICES_*` | 2.3절의 광고 식별자 처리 |
| `VIBRATE` | 진동 피드백 |
| `WAKE_LOCK`, `FOREGROUND_SERVICE`, `POST_NOTIFICATIONS` | 포함된 Google 라이브러리의 요구 사항 |

## 8. 아동의 개인정보

본 게임은 **만 13세 이상**을 대상으로 하며, 만 13세(또는 각국 법령이 정한 최소
연령) 미만 아동을 대상으로 하지 않습니다.

당사는 해당 연령 미만 아동의 정보를 고의로 수집하지 않습니다. 해당 연령 미만
아동이 본 게임을 이용하여 계정이 생성된 것으로 판단되는 경우, 12절의 연락처로
알려주시면 해당 계정과 관련 데이터 전부를 삭제합니다.

## 9. 보유 기간 및 삭제

당사는 계정이 존재하는 동안 계정 기록, 경기 기록, 통계를 보유합니다. 삭제 이후에는
어떠한 정보도 보유하지 않습니다 — 별도의 백업본, 익명화 잔여 데이터, 법령상 보존
예외 항목이 모두 없습니다.

2.1절 및 2.2절의 데이터 전부는 다음 두 가지 방법으로 삭제할 수 있습니다.

1. **게임 내:** 설정 › 계정 삭제
2. **웹:** <https://stronggwak.github.io/duelofgaia-legal/delete-account/>

삭제 시 계정 기록, 모든 경기 기록, 그로부터 산출된 모든 통계, Firebase
Authentication 사용자가 제거됩니다. Google 계정과 Play 게임즈 프로필은 Google에
귀속된 정보이므로 영향을 받지 않습니다.

기기에만 저장된 정보(3절)는 앱을 삭제하거나 **설정 › 애플리케이션 › Duel Of Gaia ›
저장공간**에서 데이터를 삭제하면 제거됩니다.

Google이 보유하는 광고 관련 데이터는 Google의 보유 정책을 따릅니다. 6절의 설정으로
제한할 수 있습니다.

## 10. 안전성 확보 조치

당사 데이터베이스는 서버 측 보안 규칙으로 접근을 통제하며, 각 계정은 자신의 기록만
읽고 쓸 수 있습니다. 본 게임과 당사 서버 간 통신에는 HTTPS를 사용합니다. 기기에
저장된 데이터는 Android 운영체제의 애플리케이션 샌드박스에 의해 다른 앱으로부터
격리됩니다.

완전한 보안은 존재하지 않습니다. 이용자의 정보가 관련된 침해 사고가 발생하는 경우
관계 법령에 따라 이용자와 관계 기관에 통지합니다.

## 11. 방침의 변경

본 방침이 변경되는 경우 변경된 내용을 본 페이지에 게시하고 상단의 "최종 수정일"을
갱신합니다. 향후 본 방침에 기재되지 않은 정보를 수집하는 기능이 추가되는 경우,
해당 기능이 배포되기 전에 본 방침을 갱신합니다.

## 12. 문의처

- **운영자:** DoG Studio
- **이메일:** rhkrrkdgks@gmail.com
