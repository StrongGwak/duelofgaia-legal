---
title: Account & Data Deletion — Duel Of Gaia
permalink: /delete-account/
---

# Account & Data Deletion — Duel Of Gaia

**English** · [한국어](#계정-및-데이터-삭제--duel-of-gaia)

---

**Last updated:** August 26, 2026
**Applies to:** Duel Of Gaia for Android (package `com.DoGStudio.DuelofGaia`)
**Operator:** DoG Studio

## 1. What "your account" means

Duel Of Gaia has no sign-up form. When you first launch the Android version, the
Game signs you in through **Google Play Games Services** using the Google account
already on your device. At that moment we create a server-side record identified
by your Play Games player ID.

That record — and everything attached to it — is what this page lets you delete.

**This does not affect your Google account or your Google Play Games profile.** We
cannot delete those and a request made here leaves them untouched. Play Games
profile and achievement data is held by Google and is managed from your Google
account settings.

## 2. What is deleted

A deletion request removes **all** of the following from our servers:

| Data | Where it lives |
|---|---|
| Account record — player ID, gamer tag, sign-up and last sign-in times | `users` collection |
| Aggregated statistics — win/loss counts by deck, stage, and matchup | `userStats` collection and its sub-collections |
| Individual match records — stage, decks used, opponent decks, result, timestamp | `sessions` collection |
| Authentication record | Firebase Authentication |

We keep **no copy, backup, or anonymised remnant** of this data after deletion,
and we retain nothing for legal, security, or fraud-prevention purposes.

## 3. What is not deleted

Data stored only on your own device is untouched by a deletion request, because
we have no access to it:

| File | Contents |
|---|---|
| `save.json` | Game progress, unlock status, deck configuration |
| `settings.json` | Volume, language, display, and other user settings |

To remove these, uninstall the Game or open **Settings › Apps › Duel Of Gaia ›
Storage** and tap **Clear data**.

One exception: the pending-upload queue (`pending_sessions.json`), which holds
match records that have not reached our servers yet, **is** cleared when you
delete your account from inside the Game.

## 4. How to request deletion

### Option A — inside the Game (immediate)

1. Open **Options › System**.
2. Tap **Delete account**.
3. Confirm.

Deletion happens immediately and cannot be undone. This is the fastest route and
requires no identity check, because you are already signed in. Requires the
latest version of the Game.

### Option B — on the web (no installation needed)

Use this if you have already uninstalled the Game.

**[Submit a deletion request](https://docs.google.com/forms/d/e/1FAIpQLSet9H3HZqvDD2gzB1sugl542xyJkxZnj9xyelhUlpcRCdqwKQ/viewform)**

The form asks for:

- Your **Play Games gamer tag** — this is how we locate your record
- An **email address** we can reply to
- Confirmation that you understand the deletion is permanent

We may contact you at that address if the gamer tag matches more than one record
or none at all.

## 5. How long it takes

| Route | Time |
|---|---|
| In-app | Immediate |
| Web request | Within 30 days of receipt; usually within 7 days |

We email you at the address you provided once the deletion is complete.

## 6. After deletion

Deleting your account does not stop you from playing. If you sign in again later
with the same Google Play Games account, your record starts over from empty. Your
account is identified in the same way as before, but nothing recorded before the
deletion is restored.

If you delete your account from inside the Game, the Game stops signing in on that
device. To sign in again, open **Options › System** and tap **Link account**.

## 7. Contact

- **Operator:** DoG Studio
- **Email:** rhkrrkdgks@gmail.com

See also: [Privacy Policy](https://stronggwak.github.io/duelofgaia-legal/)

---
---

# 계정 및 데이터 삭제 — Duel Of Gaia

[English](#account--data-deletion--duel-of-gaia) · **한국어**

---

**최종 수정일:** 2026년 8월 26일
**적용 대상:** Duel Of Gaia (Android, 패키지명 `com.DoGStudio.DuelofGaia`)
**운영자:** DoG Studio

## 1. "계정"이란

Duel Of Gaia에는 회원가입 절차가 없습니다. Android 버전을 처음 실행하면 기기에
이미 로그인되어 있는 Google 계정을 통해 **Google Play 게임즈 서비스**로 자동
로그인되며, 이때 Play 게임즈 플레이어 ID를 식별자로 하는 서버 기록이 생성됩니다.

본 페이지는 그 기록과 그에 연결된 모든 데이터를 삭제하기 위한 안내입니다.

**이 삭제는 이용자의 Google 계정이나 Play 게임즈 프로필에는 영향을 주지 않습니다.**
당사는 해당 계정을 삭제할 수 없으며, 본 페이지를 통한 요청은 그 계정을 건드리지
않습니다. Play 게임즈 프로필과 업적 데이터는 Google이 보유하며 Google 계정 설정에서
관리합니다.

## 2. 삭제되는 데이터

삭제 요청 시 당사 서버에서 다음 **전부**가 제거됩니다.

| 데이터 | 보관 위치 |
|---|---|
| 계정 기록 — 플레이어 ID, 게이머태그, 최초 생성 시각, 최종 로그인 시각 | `users` 컬렉션 |
| 통계 집계 — 덱·스테이지·상대 덱별 승패 기록 | `userStats` 컬렉션 및 하위 컬렉션 |
| 개별 대전 기록 — 스테이지, 사용한 덱, 상대 덱, 승패, 시각 | `sessions` 컬렉션 |
| 인증 정보 | Firebase Authentication |

삭제 후 당사는 **사본, 백업, 비식별 잔여 데이터를 일절 보유하지 않으며**, 법령·
보안·부정 방지 등 어떠한 사유로도 데이터를 남기지 않습니다.

## 3. 삭제되지 않는 데이터

이용자 기기에만 저장되는 데이터는 당사가 접근할 수 없으므로 삭제 요청의 대상이
아닙니다.

| 파일 | 내용 |
|---|---|
| `save.json` | 게임 진행도, 해금 상태, 덱 구성 |
| `settings.json` | 음량, 언어, 화면 등 사용자 설정 |

해당 파일을 지우려면 앱을 삭제하거나, **설정 › 애플리케이션 › Duel Of Gaia ›
저장공간**에서 **데이터 삭제**를 선택하십시오.

한 가지 예외로, 아직 서버에 전송되지 않은 대전 기록을 담고 있는 전송 대기 큐
(`pending_sessions.json`)는 **게임 안에서 계정을 삭제할 때 함께 삭제됩니다.**

## 4. 삭제 요청 방법

### 방법 A — 게임 안에서 (즉시 처리)

1. **옵션 › 시스템**을 엽니다.
2. **계정 삭제**를 누릅니다.
3. 확인합니다.

즉시 삭제되며 되돌릴 수 없습니다. 이미 로그인된 상태이므로 별도의 본인 확인이
필요 없어 가장 빠릅니다. 게임 최신 버전이 필요합니다.

### 방법 B — 웹에서 (앱 설치 불필요)

이미 앱을 삭제한 경우 이 방법을 사용하십시오.

**[삭제 요청서 제출하기](https://docs.google.com/forms/d/e/1FAIpQLSet9H3HZqvDD2gzB1sugl542xyJkxZnj9xyelhUlpcRCdqwKQ/viewform)**

요청서에 다음을 입력합니다.

- **Play 게임즈 게이머태그** — 기록을 찾는 기준입니다
- 회신받을 **이메일 주소**
- 삭제가 영구적임을 확인하는 동의 항목

게이머태그가 여러 기록과 일치하거나 일치하는 기록이 없는 경우, 입력하신 주소로
연락드릴 수 있습니다.

## 5. 처리 기간

| 경로 | 기간 |
|---|---|
| 게임 내 삭제 | 즉시 |
| 웹 요청 | 접수 후 30일 이내, 통상 7일 이내 |

삭제가 완료되면 입력하신 이메일 주소로 결과를 알려드립니다.

## 6. 삭제 이후

계정을 삭제해도 게임은 계속 이용할 수 있습니다. 다만 이후 같은 Play 게임즈 계정으로
다시 로그인하면 기록이 빈 상태에서 새로 시작됩니다. 계정을 식별하는 방식은 이전과
같지만, 삭제 이전에 기록된 내용은 복구되지 않습니다.

게임 안에서 계정을 삭제한 경우, 해당 기기에서는 자동 로그인이 중지됩니다. 다시
로그인하려면 **옵션 › 시스템**에서 **계정 연결**을 누르십시오.

## 7. 문의처

- **운영자:** DoG Studio
- **이메일:** rhkrrkdgks@gmail.com

함께 보기: [개인정보처리방침](https://stronggwak.github.io/duelofgaia-legal/)
