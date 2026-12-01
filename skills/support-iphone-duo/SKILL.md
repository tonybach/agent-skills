---
name: support-iphone-duo
description: Use when making an iOS app or its widgets work on iPhone Duo (Apple's foldable iPhone), testing in the iPhone Duo simulator or Xcode Device Hub, adapting a portrait-only SwiftUI or Flutter iPhone app to resizable windows, wide or short layouts, vertical toolbars, or iOS 27.1 SDK changes, or when Xcode 27.1 builds fail after upgrading.
---

# Supporting iPhone Duo

Learned from adapting a portrait-only SwiftUI journal app (SwiftData, RevenueCat, Firebase, xcodegen) in Oct 2026 and verifying it in the Xcode 27.1 iPhone Duo simulator. Follow the phases in order. The verification phase holds most of the traps.

## Ground rules

- The user must do three things themselves: accept the Xcode license (`sudo xcodebuild -license`), install Xcode 27.1 and the iOS 27.1 runtime, and grant Accessibility permission if you need to drive Device Hub. Never change security settings, and never click macOS permission dialogs. Read a dialog's text and tell the user what it asks.
- Do not claim a pose is verified until you have seen a screenshot of it. Say which poses you could not reach.

## Phase 1: Facts to know

**Requirements:** Apple silicon Mac, macOS 26.6 or later, Xcode 27.1, iOS 27.1 simulator runtime. Xcode 26.x has no Duo device type.

**What the SDK the app is built with does:**

| Built with | On iPhone Duo |
|---|---|
| iOS 26 SDK or earlier | Not resized. Centered with empty space when open; fixed 375 x 667 pt window. |
| iOS 27.0 SDK | Resizes, but avoids the status bar edge. Bars stay horizontal. |
| iOS 27.1 SDK | Edge to edge on both displays. Toolbars and tab bars become a **vertical rail on the trailing edge** when closed and when open in portrait-width layouts. |

**Window sizes (27.1 SDK) and size classes:**

| Pose | Window (pt) | Size class (w / h) |
|---|---|---|
| Closed (outer display) | 466 x 678 | compact / regular |
| Closed, turned | 678 x 466 | compact / compact |
| Open, Book ("Partially Open") | 951 x 669 | regular / regular |
| Open or Book, turned | 669 x 951 | regular / regular |

- Outer display: 1398 x 2034 px. Inner display: 2007 x 2853 px native (shown landscape when open). The status bar sits on the **right edge** of the closed display.
- Folding or unfolding resizes the running app. Re-read sizes on every change; never cache launch-time sizes.
- On the inner display the app should look like its iPad layout.

## Phase 2: Audit the code

Search for and remove each of these:

```bash
grep -rn -E "UIScreen\.main|userInterfaceIdiom|UIDevice\.current\.orientation|statusBarOrientation|interfaceOrientation|UIWindow\(frame|bounds\.(width|height) *==" <AppSources>
```

- `UIScreen.main.bounds` → view/window bounds, `GeometryReader`, or `onGeometryChange`. Scale → `@Environment(\.displayScale)`. `UIScreen.main.traitCollection` (e.g. for the system light/dark style) → the window scene's `traitCollection`.
- Idiom or device-size checks → size classes or available space. `horizontalSizeClass == .regular` now runs on iPhone. An `isIPad` flag that picks large type and compact spacing maps to `horizontalSizeClass == .regular && verticalSizeClass == .regular` (open Duo, iPad).
- `UIWindow(frame:)` → `UIWindow(windowScene:)`.
- `.scaledToFill()` hero media can crop badly on wide windows.

Then look for layout problems a clean grep will not find:

1. **Portrait-only iPhone apps.** `UISupportedInterfaceOrientations` with only portrait blocks the turned poses. Add `UIInterfaceOrientationLandscapeLeft` and `UIInterfaceOrientationLandscapeRight` (in `project.yml` too if you use xcodegen). This also enables landscape on every iPhone, so check landscape on a normal iPhone before you ship.
2. **Fixed-height pages** (onboarding, paywalls) built from `VStack` + `Spacer()` clip on the 466 pt closed-turned height.
3. **Full-width content** stretches across 951 pt.
4. **Text-only toolbar items.** The 27.1 vertical rail only shows items with a symbol. `Button("Done") { }` needs a symbol.
5. **Horizontal `ScrollView` rows** inside a vertical scroll draw into the safe area and slide under the vertical rail.
6. **Stacked layouts** (for example a calendar above a list) leave no room in compact height.

## Phase 3: Fix patterns

Copy `scripts/AdaptiveLayout.swift` into the app. In an older project that lists files by hand, a copied file is not compiled until it is in the project: `grep -c PBXFileSystemSynchronizedRootGroup <App>.xcodeproj/project.pbxproj` returns 0 there. Add the file with the Ruby `xcodeproj` gem, or put the helpers you need in an existing file. Never edit the `.pbxproj` by hand. The file has:

- `readableWidth(_:)`: caps width and centers. Use about 480 pt for single-column pages and about 700 pt for lists and editors. Use the same width for a header and the content below it, or they misalign.
- `FillingScrollView`: fills the height like a `VStack` (so `Spacer`s still center the content), and scrolls when the window is too short.
- `PinnedActionPage`: content scrolls above a bottom-pinned action area. Put the primary button **and anything the user decides on** (for example the price) in the pinned area. If the price stays in the scroll area, it ends up half hidden behind the buttons.

Other fixes that worked:

```swift
// Toolbar items: give every item a symbol so it can move into the vertical rail
Button("Done", systemImage: "checkmark") { dismiss() }          // .confirmationAction
Button("Cancel", systemImage: "xmark") { dismiss() }            // .cancellationAction

// Horizontal rows inside a vertical ScrollView: keep them out from under the rail
ScrollView(.horizontal, showsIndicators: false) { ... }
    .clipped()

// Two panes when wide OR short; stacked otherwise
@Environment(\.horizontalSizeClass) private var hSize
@Environment(\.verticalSizeClass) private var vSize
private var sideBySide: Bool { hSize == .regular || vSize == .compact }
// In the side pane, wrap the fixed part (calendar) in a ScrollView so it fits compact height.

// Grids: adaptive columns instead of a fixed count
LazyVGrid(columns: [GridItem(.adaptive(minimum: 150), spacing: 12)], spacing: 12) { ... }

// Medium-only sheets are cramped at 466 pt tall
.presentationDetents([.medium, .large])
```

```swift
// Wide vs stacked without hard-coded widths: the first child that fits wins.
// Compact height is side by side too (same rule as sideBySide above), but with a narrower,
// scrolling side column; check it first, because ViewThatFits only measures width.
if vSize == .compact { shortSideBySide } else { ViewThatFits(in: .horizontal) { wideSideBySide; stacked } }

// Inside ViewThatFits, a LazyVGrid of wrapping text reports its unwrapped (huge) ideal width,
// so it never "fits" and the fallback always wins. Give it a fixed ideal width: the narrowest
// width where two columns still read well (560 pt for icon + title + one-line description rows).
LazyVGrid(columns: [GridItem(.flexible()), GridItem(.flexible())]) { ... }
    .frame(minWidth: 560, idealWidth: 560, maxWidth: .infinity)
```

- **Fixed-column grids drawn to the width** (calendars, year or life grids): on the open display, dots sized to 951 pt push most rows off screen. On regular width, size each cell to `min(widthFit, heightFit)` and center the grid, so the whole grid fits. Keep width sizing plus scrolling on compact width, where height-fit cells would be too small. Use the same origin and step in the tap handler.
- A `.title2` question in a fixed `VStack` was truncated to one line on the 466 pt outer display. Add `.fixedSize(horizontal: false, vertical: true)` and `.multilineTextAlignment(.center)`.
- Cards with `Color(.systemGray6)` vanish on iPad and Duo form sheets, because the sheet background is the same gray. Use `Color(.tertiarySystemFill)`.
- `ForEach(Calendar.current.veryShortWeekdaySymbols, id: \.self)` drops the repeated "S" and "T". Wide layouts make the missing columns obvious. Use `Array(symbols.enumerated())` with `id: \.offset`.
- Page indicators overlaid at the bottom collide with scrolled content. Put the pinned actions in a `safeAreaInset(edge: .bottom)` with a background, and keep the dots in the inset's bottom padding.

**Flutter apps.** Flutter resizes with the window on its own, but two Duo layouts break by default:

- **Right-edge status bar (closed).** Flutter reports it as a right inset, and only widgets inside a `SafeArea` respect it. Screens without one (settings lists, pushed pages) draw cards under the status bar. Fix it once for every route in `MaterialApp.builder`:
  ```dart
  builder: (context, child) => ColoredBox(
    color: Theme.of(context).scaffoldBackgroundColor,
    child: SafeArea(top: false, bottom: false, child: child ?? const SizedBox.shrink()),
  ),
  ```
- **Bottom sheets in the closed, turned pose (466 pt tall).** A default `showModalBottomSheet` with a `Column` overflowed by 61 px and hid its primary button, and inside a `StatefulShellRoute` it opened behind the tab bar. Use one helper for every sheet: `useRootNavigator: true`, `isScrollControlled: true`, a `maxHeight` of 90% of the window, and the content in a `SingleChildScrollView`.
- Put content in a centered `ConstrainedBox` (about 560 pt) and switch the bottom `NavigationBar` to a `NavigationRail` at 760 pt or wider, which covers the open poses.
- **Quiz or lesson screens in the closed, turned pose.** A mascot (about 100 pt), large speaker buttons and an empty answer area above a pinned **Check** button pushed the word tiles and answer options below the fold at 466 pt. No overflow error shows, because the area scrolls. Check `MediaQuery.sizeOf(context).height < 520` and then shrink decorative art and big buttons, cut gaps, and put art beside the controls instead of above them.
- **Paywalls.** At 466 x 678 and 678 x 466 pt, a stacked paywall (art, feature list, plans, buy button) hid the plans and the button below the fold. Put plans and the button beside the features when the window is 760 pt wide, or short (under 520 pt) and at least 600 pt wide. When short, also pin the buy button and terms under the scrolling plans.

## Phase 4: Build with Xcode 27.1

- **RevenueCat 5.59.0 does not compile** with the Xcode 27.1 Swift compiler: `PaywallColor.swift: error: invalid redeclaration of synthesized memberwise 'init(stringRepresentation:)'`. 5.96.0 works. A `majorVersion: 5.0.0` range does not help, because `Package.resolved` pins the old version, and `xcodebuild -resolvePackageDependencies` reuses the cached checkout.
- To bump a pin, edit `Package.resolved`. Set `version`, and set `revision` to the **commit** hash. For an annotated tag that is the peeled `^{}` line of `git ls-remote <repo> refs/tags/<v> 'refs/tags/<v>^{}'`, not the tag-object hash. Then delete the DerivedData `SourcePackages` and rebuild.
- RevenueCat 5.55.2 fails too, with `CustomerCenterConfigData.swift: error: ambiguous use of 'init(stringRepresentation:)'`. In a plain `.pbxproj` project, raising `minimumVersion` in the `XCRemoteSwiftPackageReference` to `5.96.0` and running `xcodebuild -resolvePackageDependencies` updated `Package.resolved` correctly. Deleting only the pin from `Package.resolved` did not: the cached checkout re-pinned the old version.
- **Xcode Cloud "Latest Release" can still mean Xcode 27.0.** The app then ships with the 27.0 SDK behaviour (resizes, but no vertical rail). Pin Xcode 27.1 in the workflow when it is a release version; see the `publish-ios-app-store` skill.
- `ibtoold no longer exists at path ... exiting immediately` / `CompileAssetCatalogVariant failed` means Xcode was replaced mid-build. Rerun after the install finishes.
- `You have not agreed to the Xcode license agreements` blocks `simctl` and builds. The user runs `sudo xcodebuild -license`.

## Phase 5: Verify in the Duo simulator

**Use your own simulator.** Other sessions test other apps on the shared "iPhone Duo" at the same time: another app appeared on it mid-test, and rebooting it disrupted the other session. Create one per project, and pass its UDID everywhere:

```bash
xcrun simctl create "iPhone Duo - <App>" com.apple.CoreSimulator.SimDeviceType.iPhone-Duo com.apple.CoreSimulator.SimRuntime.iOS-27-1
xcrun simctl boot <udid> && xcrun simctl bootstatus <udid> -b
```

Never shut down or erase a device you did not create. The simulator UI is **Device Hub** (`/Applications/Xcode.app/Contents/Applications/DeviceHub.app`). There is no separate `Simulator.app` in Xcode 27.

**Claude Code iOS Simulator panel tool** (the fastest way to tap and screenshot):
- If it says `Failed to initialize simulator device set`, it still has the old Xcode's simulator framework loaded. Ask the user to restart the Claude app; after that it worked with Xcode 27.1.
- Each new device needs the user's approval ("Let Claude use it"). Ask once, then wait.
- Pass `device: <udid>` on **every** call. Without it, a tap went to a different booted Duo and timed out.
- Its screenshots follow the active display (outer when closed, inner when open), and tap coordinates are points of the current pose (466 x 678 closed, 951 x 669 open, and so on).
- Right after a boot, `tap` can fail with "input connection is still starting up". Wait 10 to 12 seconds and retry once.
- The panel the user sees can show a different booted simulator from the one you drive. If the user says the panel shows the wrong device, ask them to pick your device by name.
- Wait 1 to 2 seconds after a scroll before you tap. A list that was still scrolling sent taps to the wrong row: one opened a "Delete Account" confirmation, another opened a paywall's Terms link in Safari. Do not tap near destructive rows or external links while content may move. If you reach a destructive alert by mistake, cancel it; never confirm it.
- `text` input can arrive late and be entered twice. Take a screenshot after each text entry and check the field before you go on.

**Screenshots:**
- Do not trust the default display of `xcrun simctl io <udid> screenshot`: one run gave the inner display (black while closed), and another, with the device open, gave the outer display (black, 2034x1398). List the displays with `xcrun simctl io <udid> enumerate` and capture with `--display=<uuid>`. Pick the display by `Default width` (1398 = outer, 2007 = inner). **The UUIDs change between launches**, so look them up every time.
- A `simctl io ... screenshot` call can hang. Wrap it: `perl -e 'alarm 8; exec @ARGV' xcrun simctl io ...`.
- If both displays capture black, even on the Home Screen, the simulator is at fault, not the app. Check the Home Screen first to tell the two apart. Then restart the simulator, but only one you created: `xcrun simctl shutdown <udid> && xcrun simctl boot <udid> && xcrun simctl bootstatus <udid> -b`.
- `XCUIScreen.main.screenshot()` and `XCUIScreen.screens` return **black images** on the Duo simulator. Use the handshake in `scripts/ScreenTourUITests.swift` + `scripts/duo-capture-watcher.sh`: the test writes `<id>.ready`, the host script captures both displays with simctl and writes `<id>.done`.
- Pass `TEST_RUNNER_SHOT_DIR=... TEST_RUNNER_POSE=...` to `xcodebuild test`; the test reads them as `SHOT_DIR` and `POSE`. The simulator shares the host file system, so the test can write marker files to a host path.

**Driving the app:** Use a temporary UI-testing target (the template above) and remove it before you commit. Launch arguments `-key value` override `@AppStorage` / `UserDefaults` for one launch: `["-hasCompletedOnboarding", "NO"]`. To write persistent prefs instead, run `xcrun simctl spawn <udid> defaults write <data-container>/Library/Preferences/<bundle-id> key -type value`. A host-side `defaults write` to that plist is ignored, because the simulator's `cfprefsd` caches values. For prefs in an **App Group** (shared with widgets), get the folder with `xcrun simctl get_app_container <udid> <bundle-id> group.<id>` and write to `<that folder>/Library/Preferences/group.<id>` the same way; terminate the app first. This is also how to turn on a DEBUG-only premium flag for testing paid screens.

**Flutter screen tour:** there is no need for an XCUITest target. Add a temporary Dart file that runs only with `--dart-define=DUO_TOUR=<host dir>`. After the first frame it walks every route with the app's `GoRouter` (`go` for tabs, `push` with built `extra` arguments for pushed pages, one lesson per exercise type), writes `<pose>-<id>.ready` into the host folder, and waits for `<id>.done` from `scripts/duo-capture-watcher.sh`. Run one `flutter run` per pose with `--dart-define=DUO_POSE=<pose>`, then `grep overflowed` in the run log. The log catches overflow, but only screenshots catch content pushed below the fold. Delete the file and its hook before you commit.

The panel tool's first screenshot after a tap can still show the screen from before the tap. Take a second screenshot before you judge a change.

**Flutter runs:** a debug `.app` from `flutter build ios --simulator --debug`, launched without the Flutter tool, shows a blank white screen. Run it with `flutter run -d <udid>` instead. To hot reload from a script, start it with stdin from a FIFO (`mkfifo in; tail -f /dev/null > in & flutter run -d <udid> < in`) and write `r` or `R` into the FIFO.

**Closed, turned without Device Hub:** the Claude Code iOS Simulator panel's `rotate` action turns the closed Duo to 678 x 466 pt. This pose catches most clipping and overflow bugs, so check it even when Device Hub is out of reach.

**Poses (the hard part):**
- `simctl` has no fold/hinge command. `simctl io screenConfig ... power off` does not fold the device. XCUITest has no fold API, and `XCUIDevice.shared.orientation` **does nothing** on the Duo.
- Only Device Hub can change poses. Use its window buttons **Closed**, **Partially Open** (Book), **Open** and **Rotate Right**. Its menus (**Controls → Rotate Left/Right**, **Device → Orientation**) could not be reached through Accessibility.
- With the user's Accessibility permission, `scripts/devicehub.swift` presses those buttons. Build it once into a scratch folder (`swiftc -O scripts/devicehub.swift -o <scratch>/devicehub`), then run `<scratch>/devicehub press "Open"`. If the user has not granted permission yet, say what it allows and that they can turn it off afterwards; without it, ask them to press the pose buttons.
- **Rotate Right cycles four orientations, and one of them is upside-down portrait.** iPhone apps without `UIInterfaceOrientationPortraitUpsideDown`, and the iPhone Home Screen, ignore that one. So a press can seem to do nothing. Check the screenshot's width and height after each press, and count presses (four bring you back to the start). `devicehub menu Controls "Rotate Right"` reported "menu item not found"; the window button works. System Events cannot see Device Hub's window (it reports unix id 0), and `NSRunningApplication` reports pid -1, so the script uses the AX API with the pid from `pgrep`.
- **Do not quit Device Hub.** Quitting it shuts down the booted Duo. After a restart, its window's accessibility tree was broken for a while (the window reported itself as the app, recursively), so pose buttons and device menu items were unreachable. It recovered later on its own. If `./devicehub dump` shows no buttons, wait and retry rather than restarting again. Change poses in one Device Hub session where you can, in this order: Closed (default after boot) → Rotate Right → back → Open → Rotate Right → back → Partially Open.
- Device Hub can show several devices. `dump` prints the window title (for example `iPhone Duo – iOS 27.1`). Check that it names the Duo before you press anything. Device Hub may open on another session's device, and `devicehub` cannot select a device in the sidebar. If the title names a device you did not create, do not press pose buttons: ask the user to select your Duo, or verify with `rotate` only.
- Cover at least: closed, closed turned, open, open turned, Book. Book has the same window size as open, but sheets anchor to the leading half.
- The Duo has Touch ID, not Face ID. Biometric lock screens fall back to the passcode prompt until you choose **Device → Touch ID → Enrolled**.
- On Face ID simulators (for the same app on a normal iPhone), enroll and match without Device Hub:
  ```bash
  xcrun simctl spawn <udid> notifyutil -s com.apple.BiometricKit.enrollmentChanged 1
  xcrun simctl spawn <udid> notifyutil -p com.apple.BiometricKit.enrollmentChanged   # enrolled
  xcrun simctl spawn <udid> notifyutil -p com.apple.BiometricKit_Sim.pearl.match     # matching face
  xcrun simctl spawn <udid> notifyutil -p com.apple.BiometricKit_Sim.pearl.nomatch   # wrong face
  ```

**Widgets:** check every widget family in every pose too. The Home Screen grid changes: two columns when closed, a wider grid when open, and in Book the widgets move to the trailing half.
- Add them by hand: long-press an empty area → the brush button on the trailing rail → **Add Widget** → search the app name → swipe to the family → **Add Widget**.
- Gallery previews are cached snapshots, so they can show an old or "set up" state. Judge the placed widget instead, after you launch the app once so it calls `WidgetCenter.shared.reloadAllTimelines()`.
- Widget-only bugs found this way: a small widget truncating "46%" to "46…" (fix: tighter padding plus `.lineLimit(1)` and `.minimumScaleFactor`), and widgets stuck on "Open app to set up" because the app wrote the shared values only in `didSet` when they changed. When setup finishes, write every value the widgets read, then reload the timelines.

**When the Duo simulator is unavailable:** iPad simulators in windowed mode (iPadOS 26+) can approximate Duo windows. Drag the bottom-right resize corner to about 466 x 678, 678 x 466 and 951 x 669 pt. This catches clipping, scrolling and width problems, but not the vertical rail or the 27.1 safe areas.

## Review checklist per screenshot

- Nothing hides under the right-edge status bar or the vertical rail (look closely at horizontal scroll rows).
- Primary actions are visible without scrolling in closed turned (466 pt tall).
- No full-width text lines on the inner display; headers align with the content below them.
- Sheets stay readable at medium height and can expand.
- Grids reflow to more columns when wide; fixed-column grids fit the whole grid on regular width.
- Widgets show real data, without truncation, in every pose.
