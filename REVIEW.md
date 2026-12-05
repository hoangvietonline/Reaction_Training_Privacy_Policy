# Source review and publication notes

Reviewed: December 5, 2026. App-specific statements were checked against the current Android source. This review does not assert universal legal compliance or confirm Play Console configuration.

## Source evidence

- App package `com.khoaidev.reactiontraining`, installed name Reaction Lab; publisher KhoaiStore, support hvdevelopapplication@gmail.com.
- `gradle/libs.versions.toml`: AdMob Compose wrapper 1.0.9 and Billing wrapper 1.0.4.
- `AdMobSettings.kt`: UMP gates ad requests, rewarded callbacks grant access, privacy options appear when required; verified Premium disables advertising requests. Debug uses sample ads. Real release ad IDs remain unconfigured at review time.
- `AppBillingConfiguration.kt`: non-consumable `free_lifetime`, purchase option `buy-lifetime`. `PremiumBilling.kt`: localized Play price, purchase flow, entitlement verification/refresh, restore, and no-backup entitlement cache. No separate developer verification server is configured.
- `ExerciseAccess.kt` and `ExerciseAccessStore.kt`: five unlimited free exercises, shared daily allowance for other exercises, rewarded grants, local no-backup access storage; history deletion does not clear these access records.
- `TrainingLocalDataSource.kt` / `DuelLocalDataSource.kt`: local histories capped at 500 solo / 200 match records; clearing history preserves preferences and favorites.
- Merged debug manifest: VIBRATE, INTERNET, ACCESS_NETWORK_STATE, AD_ID, BILLING, READ_BASIC_PHONE_STATE and SDK playback/service permissions; no camera, microphone, contacts, location, media-read, or broad-storage permission.
- `MainActivity.kt` and `SignalEffects.kt`: accelerometer, volume keys, generated sound and vibration; no microphone recording.
- `LegalLinks.kt`, `HistorySettings.kt`, `PremiumScreen.kt`: shared policy URLs reachable from Settings and Premium, independent of billing configuration.

## Official references

- Next-Gen Ads SDK data disclosure: https://developers.google.com/admob/android/next-gen/privacy/play-data-disclosure
- UMP: https://developers.google.com/admob/android/privacy
- Google privacy and advertising: https://policies.google.com/privacy and https://policies.google.com/technologies/ads
- Google Play terms: https://play.google.com/about/play-terms/
- Google Play refunds: https://support.google.com/googleplay/answer/2479637
- Android backup: https://developer.android.com/identity/data/autobackup
- Play User Data / Data safety: https://support.google.com/googleplay/android-developer/answer/10144311 and https://support.google.com/googleplay/android-developer/answer/10787469

## Release configuration still to verify

1. Configure real release ad IDs and UMP messages; test consent, rewarded completion/early close/no fill, privacy options, and Premium ad suppression on a device.
2. Activate the exact Play product/purchase option; test purchase, pending payment, restoration and refund/revocation with a Play license tester. Source and local tests do not establish successful real transactions.
3. Match Play Console Data safety, ads declaration, target audience and age treatment to the actual distributed SDKs and release. Do not treat local training storage as meaning that AdMob collects no data. Do not infer child-directed ad settings from this policy.
4. Verify both GitHub Pages URLs after deployment and set the Privacy Policy URL in Play Console. HTML and Markdown contain the same section text and update date.
5. Publisher must confirm support practices, target countries/audience, and any regional obligations; no unsupported minimum age or registered address is invented here.
