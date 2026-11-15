# Source review and publication notes

Reviewed: November 15, 2026. Local source is the basis for App-specific facts;
AR Drawing documents supplied structure and publisher contact information only.

## Source evidence

- `app/src/main/res/values/strings.xml`: installed name Reaction Lab.
- Release merged manifest: package com.khoaidev.reactiontraining; minSdk 24;
  VIBRATE permission; allowBackup=true; no INTERNET, camera, microphone, location,
  contacts, media-read or broad-storage permissions. AndroidX also declares an
  app-scoped signature permission for receiver compatibility, not user content.
- `gradle/libs.versions.toml` and module dependencies: AndroidX/Compose/Kotlin;
  no AdMob, Firebase analytics/crash reporting or Billing SDK in the current app.
- `TrainingLocalDataSource.kt`: local history capped at 500, favorites and
  preferences; clearing history preserves favorites/preferences.
- `DuelLocalDataSource.kt`: separate match history capped at 200.
- `TrainingUseCases.kt`: local match records currently use default player labels;
  clears both histories; no user-entered real-name/account registration flow.
- `MainActivity.kt`: accelerometer and volume-key events are used during play.
- `SignalEffects.kt`: generated tones and vibration; no microphone recording.
- `HistorySettings.kt`: history-delete, favorites and settings controls.

## External references checked

- Google Play User Data policy: https://support.google.com/googleplay/android-developer/answer/10144311
  Privacy documents should describe actual data use, contact, retention and
  deletion, and be available through the listing and the app.
- Android Auto Backup: https://developer.android.com/identity/data/autobackup
  Eligible preferences can be copied by system backup; local deletion is
  separate from provider-controlled backup copies.
- Google Play Data safety: https://support.google.com/googleplay/android-developer/answer/10787469
  The form covers the actual distributed app and applicable SDK practices, not
  just a draft or a different app from the same publisher.

## Before publication

1. Match app/developer names and contact email to the actual Play listing. The
   current installed name is Reaction Lab; this draft also identifies Reaction
   Training so either name resolves to the same package. Target audience, store
   age rating and distribution countries cannot be established from source alone.
2. Hosting: the independent Reaction_Training_Privacy_Policy repository uses
   GitHub Pages (main branch, root). The policy identifies GitHub as the website
   host and links its Privacy Statement. Verify both public pages after deployment.
3. Add Privacy Policy and Terms access inside the App, and set the public privacy
   URL in Play Console. The app interface has not been modified; publishing the separate legal
   website does not automatically add access inside the app.
4. Review the Data safety form against the actual signed release and all active
   versions, countries and SDKs. Offline local processing should not be confused
   with data sent to the developer. Do not blindly copy AR Drawing's ads/billing
   disclosures or Data safety answers.
5. Confirm support handling and any region-specific legal obligations with the
   publisher. This draft does not assert universal legal compliance, choose a
   governing country, invent a registered address, or set an unsupported minimum
   age. Mandatory consumer/privacy rights are preserved in the wording.
