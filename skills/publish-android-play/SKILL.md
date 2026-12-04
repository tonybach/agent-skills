---
name: publish-android-play
description: Use when preparing, uploading, or releasing an Android app on Google Play, setting up Play subscriptions or one-time products (especially with RevenueCat), filling Play Console "Set up your app" / App content forms, or automating Play uploads with fastlane; also when Play Console shows policy warnings the code already meets, a release (R8) build fails but debug works, Play products cannot be created, or an Android app is tested on a physical phone or its own emulator.
---

# Publishing an Android app to Google Play

Learned from shipping two Kotlin/Compose + RevenueCat apps in Oct 2026. Follow the phases in order. Each phase lists what Claude can do, what only the user can do, and the traps that cost time.

## Ground rules

- **Never read, print, type, or store passwords or private keys.** The user types keystore passwords and creates key files. Claude may check a file's *structure* (keys present / `"type": "service_account"`) without printing secret values.
- **Ask before:** accepting any terms of service, downloading files, installing tools, creating store products, changing live RevenueCat offerings, "Save and publish" on store settings, promoting to production, and "Send changes for review". Group small approvals into one table the user can approve at once.
- Release with **drafts**; the user (or an explicit "send it") starts every rollout.
- **Permission-check denials are expected** in auto mode for: creating service accounts/keys (`gcloud iam ...`), creating paid products through the Play API, `attach-products-to-entitlement`, `attach-products-to-package` on a live offering, and `create-product` for a probe (denied as "Modify Shared Resources"). Before any write to a live offering or a probe, ask one question that names the product IDs, packages and offering ("attach `app.annual:yearly` to `$rc_annual` in `default`?"). Do not retry in another form. Give the user the exact command or console steps, or ask them to allow that one tool, then continue.
- Exception to the password rule: only when the user explicitly asks Claude to create the upload key, generate the password with `openssl rand`, write it only to git-ignored `keystore.properties` (chmod 600), keep a backup outside the repo (e.g. `~/.<app>/`), never print it, and tell the user to back up that folder.
- Record IDs and state in the project's release guide (e.g. `PlayStoreRelease.md`) with a status table, and commit it.

## Phase 0 — Inventory (Claude)

1. Read the project's release guide, `app/build.gradle.kts` (`applicationId`, `versionCode`, `targetSdk` — Play requires the current target API for new apps), `libs.versions.toml` (RevenueCat SDK version), `AndroidManifest.xml`.
2. Ask the user: **Personal or Organization developer account?** Personal accounts created after Nov 13 2023 need a closed test with 12+ testers for 14 days before production. Organization accounts skip it. If Play Console is open in the browser, read it instead of asking: the account home shows "Organization account" or "Personal account" under the developer name.
3. **Entitlement ID check:** grep the app (Android *and* iOS) for `entitlements["..."]` and compare with the RevenueCat entitlement `lookup_key` from `list-entitlements`. A mismatch (code `"lifetime"`, dashboard `"<App> Pro"`) makes paid users look unpaid after a restart and makes Restore find nothing, even though the purchase call "succeeds".
4. If the listing or Data safety will claim data stays on the device, check `android:dataExtractionRules` / `fullBackupContent` exclude app data from cloud backup; Auto Backup uploads to Google Drive by default.
5. The Play app record must exist before any API or fastlane call; only the user can create it (Play Console → Create app). The first AAB can be uploaded in the console (Internal testing → Create release).
6. **Scheduled notifications (Flutter):** `flutter_local_notifications` does not merge its receivers into the app. If the app calls `zonedSchedule` and `AndroidManifest.xml` has no `com.dexterous.flutterlocalnotifications.ScheduledNotificationReceiver` and `ScheduledNotificationBootReceiver` (with `BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`, `QUICKBOOT_POWERON` filters), scheduled reminders never fire on Android, with no error. Add both (`android:exported="false"`), then check: `adb shell dumpsys package <id> | grep ScheduledNotification`, schedule one a few seconds ahead, and read `dumpsys notification`.
7. **Generative AI features:** Play's AI-Generated Content policy needs a way to report or flag offensive AI output inside the app; a support email in Settings is not enough. Add a report control on each AI reply (chat lines, explanations) that saves the reply text, context and reason for a person to review.
8. Check what already exists before creating anything: Play app record, RevenueCat apps, products, entitlements, offerings (`list-apps`, `list-products`, `list-offerings` with `expand`). Earlier sessions often created things already; a 409 "already exists" means look, not retry.
9. **Logging user content (Flutter):** `debugPrint` still prints in release builds, so speech-to-text results, chat text or IDs reach logcat, and a Play review check flagged it. Wrap such logs in `if (kDebugMode)`.
10. **Policy warnings on an app that already meets them** ("Must use Google Play Billing Library 8.0.0 or later", "Must target Android 16 (API 36)", banner "App updates with these issues will be rejected") come from an **old versionCode still active on another track**, often Internal testing. List the releases on every track (`GET .../edits/<id>/tracks`) and replace the old one with the current code (`PUT .../tracks/internal`, `status: completed`, commit). Pre-flight item: no old build active on any track, test tracks included.
11. **Onboarding shown again after restart** (Compose): `rememberCoroutineScope().launch { save() }` on a screen that navigation pops right away is cancelled before the DataStore write ends. Await the save before you navigate, or save in an app/ViewModel scope.

## Phase 1 — Signing and the release bundle

- `keystore.properties` and `*.jks` must be git-ignored. Give the user a `printf` command that writes every non-secret line, then they fill `storePassword`/`keyPassword`.
- **Find the key alias without the password:** `echo "" | keytool -list -keystore app.jks` prints the alias (`Certificate chain length: 0` is fine). A wrong alias shows as `No key with alias 'X' found`. The alias is not secret; Claude may fix that one line with `sed`.
- Lost password and no build uploaded yet → new upload key with `keytool -genkeypair ... -alias upload`. Build already uploaded → Play Console → App integrity → request upload key reset.
- Java: if `java` is missing, use `JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"`.
- Make release builds **fail on purpose** when signing values are missing or the RevenueCat key is not `goog_` (prevents shipping a Test Store key).
- If other sessions are editing the code, build from a clean `git worktree` at HEAD. A new worktree has **none of the git-ignored files**: `keystore.properties`, `.jks`, `secrets.json` (for `--dart-define-from-file`), `google-services.json`, `GoogleService-Info.plist`, `play-service-account.json`. Keep master copies in `~/.<app>/`, copy them in at the start, delete them after. Rebuild if main moves with changes that should ship.
- Flutter: run `flutter clean` before the release AAB when `build/` holds old output.
- **Run `./gradlew bundleRelease` after adding any dependency**, before you commit; R8 runs only in release. `com.google.android.play:review-ktx` fails with "Missing classes detected while running R8" (`NoNullnessRewrite`); add `-dontwarn com.google.android.gms.common.annotation.NoNullnessRewrite` to `proguard-rules.pro`.
- `flutter build appbundle --release` ending in "failed to strip debug symbols" means the SDK **Command-line Tools** are missing (Flutter's check needs `apkanalyzer`); the AAB is still fine. Install them in Android Studio → SDK Manager → SDK Tools. To check meanwhile: `llvm-readelf -S` on each `.so` shows no `.debug_` sections.
- **Verify the AAB before upload:**
  - `jarsigner -verify -verbose -certs app-release.aab` → `jar verified`, expected signer.
  - Unzip to a temp dir; `grep -a -o -E "(goog|test)_[A-Za-z0-9]{20,}"` over `*.dex` → only the `goog_` key.
  - `base/manifest/AndroidManifest.xml` contains `com.android.vending.BILLING` if there are purchases.
  - Merged manifest (`app/build/intermediates/merged_manifest/release/...`): note whether `com.google.android.gms.permission.AD_ID` is present — needed for the advertising ID declaration.
- **Smoke-test the R8 release build** before upload: `apksigner sign --ks ~/.android/debug.keystore --ks-pass pass:android --out test.apk app-release-unsigned.apk`, uninstall the debug app (signatures differ), install, and open each screen. Cold-start time: `adb shell am start -W -n <pkg>/.MainActivity` → `TotalTime` (measure 2–3 runs; the first run after install is slow).
- **Press every purchase button before upload, with any debug premium bypass off.** Play rejects a build for "Broken Functionality: unresponsive UI elements" when a paywall button does nothing, and a bypass hides the paywall from your own testing. Common Compose cause: inside `ModalBottomSheet` or `Dialog`, `LocalContext` is a `ContextWrapper`, so `context as? Activity` is null and the click returns silently. Unwrap it (`tailrec fun Context.findActivity(): Activity? = when (this) { is Activity -> this; is ContextWrapper -> baseContext.findActivity(); else -> null }`) and show an error instead of a silent `return`.
- A sideloaded release build on the emulator cannot load Play products (RevenueCat logs `BILLING_UNAVAILABLE`, "Billing service unavailable on device"). That is an emulator limit. Check the purchase sheet with the debug build (RevenueCat Test Store), and real Play purchases with the internal-track build on a phone signed in as a license tester.
- Use that emulator limit as a free error test: the paywall must end in an error with a retry button, not a spinner. Flutter + Riverpod 3 trap: failed providers are retried automatically (backoff up to ~6 s, forever) and stay in loading, so `AsyncValue.when(error: ...)` never runs. RevenueCat then logs "Error fetching offerings" every ~7 s while the screen spins. Fix app-wide with `ProviderScope(retry: (_, _) => null, ...)` (or `retry:` on the provider).
- Compose UI tests under Robolectric need `ui-test-manifest`, which is `debugImplementation`, so `./gradlew test` fails on the release variant ("Unable to resolve activity ... ComponentActivity"). Run `./gradlew testDebugUnitTest`. Inside a `ModalBottomSheet`, `performClick()` can miss the button because of the sheet window's bounds; use `performSemanticsAction(SemanticsActions.OnClick)`.
- In-App Review (`review-ktx`) never shows its card in a sideloaded build (only for installs from Play). Check only that the request flow runs without error.
- **Persistence smoke test:** finish onboarding, `adb shell am force-stop <pkg>`, open again; it must not show onboarding.
- Testing scheduled notifications on the emulator: grant first with `adb shell pm grant <pkg> android.permission.POST_NOTIFICATIONS`. WorkManager jobs do not show in `dumpsys jobscheduler`; read `no_backup/androidx.work.workdb` through `adb shell run-as <pkg>`.
- Local backend from the emulator: the host is `10.0.2.2`. Allow cleartext only in `android/app/src/debug/AndroidManifest.xml`, never in `main`.
- **versionCode may already be taken** by an earlier manual upload ("Version code 1 has already been used"). Check first with `fastlane run google_play_track_version_codes track:internal ...`, then bump `versionCode` and rename `changelogs/<code>.txt`.

### Emulators and physical phones

- **One AVD per app.** Another session on a shared AVD keeps launching its own app. Make one without `avdmanager`: copy `~/.android/avd/<Existing>.avd/config.ini` into `~/.android/avd/<App>.avd/`, edit `AvdId` and `avd.ini.displayname`, and write `~/.android/avd/<App>.ini` with `path=` and `target=`. Start with `emulator -avd <App> -port 556x` and pin `ANDROID_SERIAL=emulator-556x` in every command. "System UI isn't responding" on a fresh boot: tap **Wait**.
- **Physical phone:** if `system_profiler SPUSBHostDataType` sees it but `adb devices` is empty, USB debugging is off (Samsung: About phone → Software information → tap Build number 7×, then Developer options → USB debugging, then accept "Allow USB debugging"). Install with `adb install -r` (keeps data and placed widgets), launch with `adb shell monkey -p <pkg> -c android.intent.category.LAUNCHER 1`, check for a lock screen with `adb shell dumpsys window | grep mCurrentFocus`.
- Debug, release and Play builds have different signatures; switching needs an uninstall, which loses local data (and anonymous accounts). Sideloaded builds cannot use Play Billing: test purchases with a license tester and the internal-test opt-in link.
- If the phone's screen changes on its own, the user is using it: stop tapping and ask.
- **Host memory pressure:** captures that show only the splash screen, `am start -W` → `Status: timeout`, and then `cmd: Can't find service: activity` (the emulator's system server died) mean the Mac is swapping. Check `vm_stat` (tiny "Pages free", large "Swapouts") and `uptime`. Shut down iOS simulators you do not need (`xcrun simctl shutdown <udid>`), stop old daemons (`./gradlew --stop`, `pkill -f KotlinCompileDaemon`), cold-boot the AVD (`adb emu kill`, then `emulator -avd <App> -no-snapshot-load`), and run one device or build at a time. Give fixed waits in capture scripts a variable (`WAIT=${WAIT:-12}`) and open the app once to warm it up first.
- `uiautomator dump` can fail silently and leave the **old** `/sdcard/*.xml`, so you tap or read a screen that is gone. `adb shell rm -f /sdcard/u.xml` before each dump, retry when the file is empty, and confirm with `screencap` when the tree looks wrong.
- `pm uninstall` or "deletePackageX" in logcat that you did not run means another session installs on the same AVD. Check `ps` for `adb -s <serial> install` and stop until it is done.
- Commands for the user: with no system JDK, `keytool` fails with "Unable to locate a Java Runtime". Give the full path, `"/Applications/Android Studio.app/Contents/jbr/Contents/Home/bin/keytool"`.

## Phase 2 — Store assets (Claude)

- Feature graphic 1024×500: write HTML (app icon, name, tagline, a visual motif), render with
  `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --force-device-scale-factor=1 --window-size=1024,500 --screenshot=out.png file://.../page.html`. Keep the HTML source in the repo.
- **Keep the name, slogan and icon out of the cutoff zones.** Play's guidelines ("Highly recommended") say key elements may be cut off depending on the format; the developer page shows the graphic as a 16:9 card (889 of 1024 px, about 68 px off each side). Text placed at x≈70 touches the card edge there. Keep key content at least ~120 px from each side, center the text-plus-mascot group (or center a text column in the panel it sits in, not on its own box), and let only background (patterns, rays) run to the edges. Check with a 16:9 center crop before uploading. A dark app-icon tile on a dark background shows only its glyph, so the icon looks offset from the text: give the tile a thin light border.
- Replace only the feature graphic on a live app (no fastlane listing lane, which also re-sends text and the icon): one edit with `DELETE .../edits/<id>/listings/<lang>/featureGraphic`, `POST /upload/.../listings/<lang>/featureGraphic?uploadType=media`, `:validate`, plain `:commit`. Dry run first: same calls, then `DELETE .../edits/<id>` instead of commit. A commit while a release is in review goes to review with it.
- Phone screenshots: launch a debug build on the emulator (`./gradlew :app:installDebug`), drive it with `adb shell input tap/text/swipe`, capture with `adb exec-out screencap -p`. Use the debug premium bypass to reach paid screens; add realistic sample data (entries, lists, history). Play limits the long side to 2× the short side: crop 1080×2400 to 1080×2160 with `sips -c 2160 1080 --cropOffset 120 0`.
- No cropping needed if you set the emulator to exactly 9:16 first: `adb shell wm size 1080x1920`. Clean status bar with SystemUI demo mode: `adb shell settings put global sysui_demo_allowed 1`, then `am broadcast -a com.android.systemui.demo -e command <enter|clock -e hhmm 0941|battery -e level 100 -e plugged false|network -e wifi show -e level 4 -e fully true|notifications -e visible false>`. Afterwards: `wm size reset` and `-e command exit`.
- Emulator traps: a cold boot drops the screen-lock PIN (`adb shell locksettings set-pin 1234` before shooting lock screens; an app may refuse to enable its lock without one). `adb shell input text` can double letters with Gboard. Gboard's floating toolbar covers the left edge and swallows taps/swipes: start swipes at x > 300 or press Back to close the keyboard. Find tap targets with `uiautomator dump` + bounds instead of guessing pixels.
- No Chrome? A short Swift/AppKit script (`NSBitmapImageRep` 1024×500, draw icon + `NSAttributedString`, write PNG) also renders the feature graphic.
- **Remove alpha** (Play wants 24-bit PNG/JPEG): `sips -s format jpeg x.png --out t.jpg && sips -s format png t.jpg --out x.png`; check with `sips -g hasAlpha`.
- Check the icon for stray marks (e.g. an AI-generator watermark in a corner). A watermark also means the **AI asset declaration** in Phase 5 needs "Label assets" for the icon and any graphic that contains it — ask the user.
- Adapting App Store text: fetch the live description with `curl "https://itunes.apple.com/lookup?id=<appStoreId>&country=us"` and replace iOS-only words (iPhone, Face ID/Touch ID, Apple storage, iCloud). Assert none remain before saving.
- Write the listing text (name ≤30, short ≤80, full ≤4000) for every app language; count lengths with Python before saving.

## Phase 3 — In-app products and RevenueCat

**Tools:** RevenueCat MCP via the plugin (`claude plugins marketplace add RevenueCat/ai-toolkit`, `claude plugins install revenuecat`). The user authenticates with `/mcp` **in the same session that will use it** (signing in from another session does not carry over). If a call says "needs you to sign in again", ask for `/mcp` again.

- Quick read-only check of what the SDK will receive: `curl -H "Authorization: Bearer <public appl_/goog_ key>" -H "X-Platform: iOS|android" https://api.revenuecat.com/v1/subscribers/<any_id>/offerings`.
- **Attach new products to the entitlement before swapping them into packages**, or buyers pay and get nothing. Keep legacy products on the entitlement so existing buyers keep access.
- `get-product-store-state` can fail transiently with `store_unauthorized`; run `validate-app-credentials` and retry before blaming keys.
- **Play subscriptions via RevenueCat** (`create-product-store-state-plan` → `plan-...` → poll `get-...` → user approves → `apply-...`):
  - Store identifier is `subscriptionId:basePlanId` (e.g. `app.monthly:monthly`). Ask/decide base plan IDs up front; a probe product with a guessed ID shows `not_found` + empty `base_plans` when the subscription does not exist yet — archive the probe after.
  - Blocker "credentials cannot create or update products" → user grants the service account **Manage store presence** in Play Console.
  - Blocker on `display_name` already used (even by an archived product) → use a distinct name like "Pro Monthly (Play)".
  - `other_regions_config` prices apply only to **future** regions. After apply only the explicit regions are live; tell the user to open each base plan → **Edit prices** to convert to all regions (RevenueCat cannot do Google's currency conversion). Then re-read store state and count priced regions (e.g. 174 of 174). RevenueCat's "175 territories" warning is about Apple pricing; ignore it for Play.
- **Play blocks product creation until a bundle is on a track.** Upload a draft AAB to Internal testing first. Until then RevenueCat's "subscription purchases" credential check says "package name not found"; that is normal.
- **Wrong billing text** (an iOS or Android paywall shows "one-time purchase" for a subscription, `storeProduct.subscriptionPeriod` is nil): the offering's packages still point at old products (e.g. non-renewing `.nr`). Read the offerings curl above before changing code. Fix with attach-to-entitlement first (keep the old ones), then swap the packages, then curl again.
- **RevenueCat cannot create or read Play one-time products.** The user creates them in Play Console: Product ID matching iOS, Buy purchase option (e.g. ID `lifetime`), **backwards compatible ON**, multi-quantity OFF, US price then convert, activate. In RevenueCat mark it non-consumable (`is_consumable: false`, needs Android SDK ≥ 7.11).
- RevenueCat **Test Store** keys need a recent Android SDK; on old SDKs the debug paywall spins forever with "Billing is not available". Upgrade the SDK and give the paywall an error + retry state.
- Get the public SDK key with `list-app-public-api-keys` → `revenueCatGoogleApiKey` in `keystore.properties`.
- New Play app in an existing RevenueCat project: `create-app` (`type: play_store`, `play_store.package_name`) → `create-product` (`store_identifier` = the Play product ID, same as iOS; `type: non_consumable` comes back as `one_time`) → `attach-products-to-entitlement` → `attach-products-to-package` (`eligibility_criteria: all`) on the existing `$rc_lifetime` package. Re-read with `get-products-from-entitlement` and `list-packages`. After the user uploads the JSON key, `validate-app-credentials` (`google_play_service_account`) must report all three checks `valid`.
- **Payments profile first.** Play refuses paid products until the user sets up a payments profile (Monetize with Play → Products prompts for it). Symptom on the API side: `pricing:convertRegionPrices` → 403 "The caller does not have permission".
- The same 403 can last **hours after the service-account invite** even with a payments profile. Do not wait: have the user create the products in the console (or do it in a signed-in browser with approval). Region checkboxes appear only after **Set prices**. The free-trial phase defaults to 1 month; change the unit if the trial is in weeks or days. Product IDs cannot change later, and typed text can land twice (`app_monthlyapp_monthly`): read each `input.value` with JS before **Create**.
- A service-account invite can fail to save without an error. When credential validation fails, first check that the email is listed in Play Console → Users and permissions.
- RevenueCat MCP `update-app` can set the App Store Connect key ID and issuer, but cannot upload `.p8` or JSON key files, and cannot set the webhook auth header; the user does those in the dashboard. The iOS **In-App Purchase key** (`SubscriptionKey_*.p8`) is a different key from the App Store Connect API key; check which one RevenueCat has.
- **Creating the service account** (user runs it, or allows it): reuse the app's Firebase/GCP project.
  ```bash
  gcloud services enable androidpublisher.googleapis.com --project <gcp-project>
  gcloud iam service-accounts create revenuecat-play --project <gcp-project> --display-name "RevenueCat Play access"
  gcloud iam service-accounts keys create ~/.<app>/revenuecat-play-service-account.json --iam-account revenuecat-play@<gcp-project>.iam.gserviceaccount.com
  ```
  Then the user invites that email in Play Console → **Users and permissions** (account level: leave the app via "All apps"; only owners/admins see it) → App permissions → the app → the permissions above → Invite. The user uploads the JSON on the RevenueCat app page (Claude must not paste credentials into forms).

### Play Developer API without fastlane

`play_token.py` (next to this file) mints an access token from the JSON key with openssl only: `T=$(python3 -I play_token.py key.json)`; never echo `$T`. Base URL `https://androidpublisher.googleapis.com/androidpublisher/v3/applications/<pkg>`.
- Read checks that prove access: `GET .../oneTimeProducts` (empty body = no products yet), `GET .../reviews`.
- One-time products use **`oneTimeProducts`**; the old `inappproducts` returns 403 "Please migrate to the new publishing API". Create = `PATCH .../onetimeproducts/<id>?allowMissing=true&regionsVersion.version=2022%2F02&updateMask=listings,purchaseOptions` with `purchaseOptions[].buyOption.legacyCompatible: true`. Read the discovery doc (`https://androidpublisher.googleapis.com/$discovery/rest?version=v3`) for field names.
- **Free trial on an existing base plan:** `POST .../subscriptions/<id>/basePlans/<basePlan>/offers?offerId=<offer>&regionsVersion.version=<latest>` with one phase `{recurrenceCount: 1, duration: "P7D", regionalConfigs: [{regionCode, free: {}}] for every base-plan region, otherRegionsConfig: {free: {}}}`, `targeting.acquisitionRule.scope.anySubscriptionInApp`, offer-level `regionalConfigs[].newSubscriberAvailability: true` and `otherRegionsConfig.otherRegionsNewSubscriberAvailability: true`. An old `regionsVersion` fails with "Region code ET is not billable"; a wrong one returns "latest value is ...versionId=YYYY/MM", so use that value. The offer starts as `DRAFT`: `POST .../offers/<offer>:activate` with body `{packageName, productId, basePlanId, offerId}` (an empty body returns no JSON). Google shows the offer only to eligible users, and RevenueCat's `defaultOption` picks it.
- Listing edits on a **draft** app: `POST .../edits`, `PUT .../listings/<lang>`, image uploads to `/upload/...` all succeed, but `:validate` and `:commit` returned 403 even with Manage store presence granted. Do not wait for propagation; fill the listing in the console (Phase 5). `:commit?changesNotSentForReview=true` → 400 "Changes are sent for review automatically". Uncommitted edits expire on their own. The same applies to a listing-only `details` edit (`contactWebsite`, `contactEmail`): 400, then a plain `:commit` → 403. Set contact details in Store settings; the privacy URL is under App content, which has no API.
- **Once the app is live, listing edits work through the API.** In one edit: `PUT .../listings/<lang>` (title, short and full description), `POST /upload/.../listings/<lang>/icon?uploadType=media`, `DELETE .../listings/<lang>/phoneScreenshots` then one upload per screenshot (they keep upload order), `PUT .../tracks/production` with the new build `status: completed`, `:validate`, plain `:commit`. The commit sends everything for review at once; `?changesNotSentForReview=true` → 400. Save console-only changes (Data safety, App content) **before** the commit: Play bundles them into the same submission.
- **Stage a Production draft next to the live build** without sending anything: `PUT .../tracks/production` with `releases: [{versionCodes:[<live>], status:"completed"}, {versionCodes:[<new>], status:"draft", releaseNotes:[...]}]`, then `:commit` (200; a draft is not reviewed).
- Useful side effect: images uploaded in a draft-app edit **do land in the asset library** even though `:commit` returns 403. The browser cannot upload files, so upload by API, then attach from the library slot by slot (Phase 5).

## Phase 4 — Upload with fastlane (Google Play Developer API)

- `brew install fastlane` (ask first). Run with `LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8 FASTLANE_SKIP_UPDATE_CHECK=1 FASTLANE_HIDE_CHANGELOG=1`.
- **Key file:** RevenueCat keeps its service account key server-side and never returns it. Reuse the same service account but have the user create **another JSON key** for it, saved as git-ignored `play-service-account.json`. Grant it in Play Console: Release to testing tracks, Release to production, Manage store presence. Validate with `validate_play_store_json_key` (lane `check_access`).
- Metadata layout: `fastlane/metadata/android/<locale>/{title,short_description,full_description}.txt`, `changelogs/<versionCode>.txt`, `images/{icon.png,featureGraphic.png,phoneScreenshots/1_x.png...}`. Use Play's locale codes (for example `de-DE`, `ja-JP`); some differ from App Store codes. Translations reuse default-language graphics.
- Lanes that work:
  ```ruby
  lane :internal do   # AAB + listing + notes in ONE edit
    upload_to_play_store(track: "internal", aab: AAB, release_status: "draft")
  end
  lane :production do
    version_code = File.read("../app/build.gradle.kts")[/versionCode = (\d+)/, 1].to_i
    version_name = File.read("../app/build.gradle.kts")[/versionName = "([^"]+)"/, 1]
    upload_to_play_store(
      track: "internal", version_code: version_code, version_name: version_name,
      track_promote_to: "production",
      track_promote_release_status: "draft",   # default "completed" PUBLISHES IMMEDIATELY
      skip_upload_changelogs: true, skip_upload_aab: true, skip_upload_metadata: true,
      skip_upload_images: true, skip_upload_screenshots: true)
  end
  ```
- Traps: a listing-only upload fails with "Could not find release for version code ''" until a release exists — upload the listing together with the first AAB. Without `version_code`, promote may pick an **older** build still on the track. Verify after every promote with `fastlane run google_play_track_version_codes track:production ...`. Without `version_name`, a promote names the new production release "1.0.0" in Play Console. Users still see the bundle's version, but renaming a release that is in review sends it for review again, so pass `version_name` on every promote (Flutter: the `--build-name` you built with).
- On an app that was never published, a full `upload_to_play_store` (AAB + listing + images) can fail at "Uploading all changes" with 403 "The caller does not have permission", even with Manage store presence. Upload the AAB alone: add `skip_upload_metadata:true skip_upload_images:true skip_upload_screenshots:true` (release notes still go up). Change the listing in the console.
- The `internal` lane uploads the listing and images again every time. For a build-only update, add `skip_upload_metadata: true, skip_upload_images: true, skip_upload_screenshots: true`. fastlane warns that `deactivate_on_promote` is deprecated; remove it from lanes.
- `json_key_file` in the Appfile is relative to the directory fastlane runs from (the one holding `fastlane/`), not to `fastlane/`.
- A Production draft without fastlane: `POST .../edits` → `PUT .../edits/<id>/tracks/production` with `{"releases":[{"versionCodes":["N"],"status":"draft","releaseNotes":[...]}]}` → `POST .../edits/<id>:commit`. In zsh, write `"$B/edits/${E}"':commit'`: in `"$E:commit"` the shell reads `:c` as a modifier and the request 404s.

## Phase 5 — Play Console "Set up your app" (browser)

Only the user can sign in. Use the built-in browser; set a 1280×1000 viewport if the pane is small. Do the forms in this **dependency order**:

1. **Privacy policy** URL (curl it first: must return 200).
2. **Sign in details (App access)** — answer **Yes** whenever *any* content is paid; Google's reviewers cannot buy. Give access with a **Play promo code**:
   - Monetize with Play → Promo codes → accept the Promo codes ToS (ask) → One-time product → pick the lifetime purchase option → 1 code → start time **in the future** (a past time fails with "Start and end dates must be in the future") → Create.
   - The code is only in **Download codes** (CSV). The built-in browser cannot download; ask the user to click it, then read `~/Downloads/promotion_codes.csv`.
   - Instructions (English, ≤500 chars): free features, path to the paywall, "choose Redeem code on the Google Play purchase sheet and enter <code>", expiry date.
   - Check "details give full access including paid content". **Turn OFF** "allow Google to use these sign-in details for testing on partner devices" — it is a switch that is **on by default** after you add details, and it can burn a single-use code. Check `[role=switch]` `aria-checked="false"` before Save.
   - Promo code form: the date picker ignores clicks on a day until you pick it by its gridcell (`find` "4 November 2026"); then pick a time from the list. The first Save may fail with "Enter a value for number of codes" when the typed value landed in another field: set the `Number of codes` input directly. A "Create promo code?" confirm dialog follows.
3. **Ads** declaration.
4. **Content rating** (IARC; accept terms only with approval). Answer "online content not in the download" = **Yes** if the app fetches content packs; this can raise Brazil to 14+. Digital purchases = Yes. Save, then Next, then Save on the summary. Educational references to alcohol, tobacco or medicine (with "Use" for alcohol), leaderboards and AI replies still gave Everyone / PEGI 3.
5. **Target audience** (locked until Sign in details is done). 18+ for mature themes; leave the optional "block minors" off unless asked.
6. **Data safety** (cannot be *submitted* until Target audience is saved — "Save as draft" before). List only data that leaves the device (e.g. RevenueCat: Purchase history + Device or other IDs; collected, not shared, required, App functionality, not ephemeral, encrypted in transit, no accounts). Leave the optional "users can request deletion" unanswered unless the user decides. **Apps with accounts** (OAuth sign-in, even optional) must give a web URL for account deletion; a privacy-page section that explains how to delete the account (and that the in-app button does it) was accepted.
7. **Government apps**, Financial features, Health.
8. **Advertising ID** declaration — not on the dashboard list but **blocks submission** in quick checks. Answer from the merged manifest (`AD_ID` present or not). Do it up front.
9. **Store settings**: category, contact email/website. **"Save and publish" opens a second confirm dialog** — confirm it or nothing saves; re-check the page after.

10. **Store listing** (Grow users → Store presence; first time: Store listings → **Create default store listing** → `/store-listings/default/edit`).
    - Long text: set values with the native setter + `input` event, then check the "N / 30", "N / 80", "N / 4000" counters (typing 4000 chars is slow).
    - **The built-in browser cannot upload files.** Images the user uploads may land only in the **asset library**, not in the slots. Attach per slot: "Add assets" → library panel → hover the row → → arrow → **Add**. The library is newest-first, so add screenshots oldest-first to keep their order. Verify "1 / 1" (icon), "1 / 1" (feature graphic), "N / 8" (screenshots).
    - **Next → Review** has the **AI asset declaration**: "Don't label assets" or "Label assets as created or edited using AI" → select the AI assets → "Label assets and submit". Ask the user; never guess.
    - Translations: the language dropdown → **Manage languages** → tick (e.g. "German – de-DE") → Apply. The new language opens with empty text; fill it, Save as draft → Next → Save. Graphics fall back to the default language.

Other answers that came up: Financial features → tick "My app doesn't provide any financial features" (Next then Save in step 2). Health → "My app does not have any health features" (for example, a journal with mood emojis is not a health app). Content rating → contact email = the public support address, category "All Other App Types". Data safety with RevenueCat follows RevenueCat's own guide (`https://www.revenuecat.com/docs/platform-resources/google-platform-resources/google-plays-data-safety.md`): Financial info → Purchase history, collected, not shared, not ephemeral, required, purposes App functionality + Analytics; no accounts → "My app does not allow users to create an account" and "login with accounts created outside the app" = No.

Console URL map (`/console/u/0/developers/<devId>/app/<appId>/...`): `app-dashboard`, `app-content/overview` (each "Start declaration" opens `app-content/<privacy-policy|testing-credentials|ads-declaration|ad-id-declaration|government-apps|finance|health|target-audience-content|content-rating-overview|data-privacy-security>`), `store-settings`, `store-listings`, `tracks/production`, `publishing`.

After each save Play asks "Go to Publishing overview?" — choose **Not now** and send everything together at the end.

## Phase 6 — Release and review

0. Production → **Countries / regions** tab → tick the header checkbox (all 177) → Save; Publishing overview then also lists "Add rest of world".
1. Production → Create/Edit release → **Add from library** (pick the internal-test build) → release notes use language tags, one block per listing language (`<en-US>…</en-US>\n<de-DE>…</de-DE>`; check "Release notes provided for N of N languages") → Next → read every warning (missing native debug symbols is non-blocking) → Save.
   - Error "Your app cannot be published yet. Complete the steps listed on the Dashboard" → open the dashboard: "Set up your app" shows "N of 11 complete" with the open task. A task can look done but not be saved (contact details behind the second confirm dialog) — re-open its page and read the values.
2. Publishing overview → wait for quick checks, fix issues → **Submit N changes for review** → confirm. Status becomes "Changes in review"; reviews take up to ~7 days.
3. Tell the user whether **Managed publishing** is off (goes live on approval) or on (they press Publish). Google may send **no email** when it approves: the approval shows in the Play Console Inbox and Publishing overview ("Last published on …"). Ask the user to turn on email in Settings → Notification preferences, and check the public page (`curl .../store/apps/details?id=<pkg>&hl=en`: HTTP 200, an `Install` button, "Updated on …") instead of waiting for mail.
4. **After a rejection:** fix the issue, bump `versionCode`, upload, and replace the release on the production track (a `PUT .../tracks/production` with the new code and `status: completed` works). The API then refuses to send it: `:commit` → 400 "Changes cannot be sent for review automatically". Commit with `?changesNotSentForReview=true`; then the user (or Claude in a signed-in browser, with approval) presses Publishing overview → **Submit N changes for review** → **Send changes for review**. On an app that never went live, N includes every first-release change again (listings, countries, app content), not only the new build. This is the reverse of a normal update, where `changesNotSentForReview=true` fails with "Changes are sent for review automatically".
4b. **Replace a build that is still in review** (not rejected): `PUT .../tracks/production` with the new versionCode and `status: completed`, then a plain `:commit`. It goes to review at once and the review restarts; only the new code stays on Production.
5. Later updates: bump `versionCode`/`versionName` → `./gradlew bundleRelease` → `fastlane internal` → test with a license tester → `fastlane production` → user rolls out.

## Browser automation notes (Play Console)

- Prefer `find` refs and read state with small JS snippets (checked radios/checkboxes, input values) instead of trusting a click.
- `form_input` can look as if it did nothing when it worked; typing again doubles the text. Read `input.value` with JS before you retype.
- A sticky footer covers the bottom of the page: `scrollIntoView({block:'center'})` the target first. In a scaled pane, screenshot coordinates = CSS px × device ratio (often 2).
- The first click after a scroll sometimes only focuses a radio; re-check and click again.
- Play's help slideshows (e.g. Data safety) block the form: step through to "Start" or press Escape.
- Labels are often detached from inputs; map each radiogroup to its question text before clicking, and verify the full answer list before saving.
- In a Data safety type dialog, answering a radio adds the next questions and moves everything below. Read a checkbox's coordinates again right before each click (one checkbox per call), then list the checked inputs with their labels before Save; a stale position ticked "Developer communications" in place of "Analytics".
- IARC questions appear one by one as you answer, and some answers add follow-ups (digital purchases → "random items"). Answer one question at a time and re-read the list; a fixed answer list shifts onto the wrong question.
- Data safety step 3 is an accordion: opening a category closes the others, so a JS loop over all "Show" buttons leaves only one open. Open one category (`find` "Show content: <category>"), tick its types, then the next. In step 4 each type opens with a button labelled "Open <type> questions".
- Play Console screenshots are often blank right after a navigation; take a second one, or read the DOM.
- **Narrow pane:** the final Save of multi-step forms (Financial features step 2, Data safety preview) hides behind a `more_vert` overflow button → open it, pick Save. Viewport emulation via `resize_window` gave blank Play Console screenshots; use the desktop preset instead.
- Click coordinates from a JS rect: `x * frameWidth / innerWidth` (the screenshot frame and CSS pixels often differ, e.g. 800 vs 691).
- JS `.click()` works on Play radio inputs (IARC, Data safety). Material checkboxes often ignore it: click the box at its coordinates, then confirm with the next button's `disabled` state or `input.checked`. Screenshots can lag one step behind the DOM; trust JS state.
