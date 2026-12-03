# cynopta_flutter

Flutter plugin for the **Cynopta SDK**.

Automatically pulls in the native Cynopta SDKs — Android (`com.github.Cynopta:android-sdk-dist`) and iOS (`github.com/Cynopta/ios-sdk-dist`, through Swift Package Manager) — and packages your `cynopta.json` license file. **No native Kotlin/Java, Swift, Gradle, Podfile or Xcode edits required.**

## Requirements

- **Android:** Flutter 3.10 or later.
- **iOS:** Flutter **3.41** or later (the plugin's Swift package depends on `FlutterFramework`), with **Swift Package Manager** turned on, and iOS 13.0 or later. Swift Package Manager is Flutter's default from 3.44; on 3.41-3.43 run `flutter config --enable-swift-package-manager`. The plugin's `pubspec.yaml` still accepts older Flutter versions so that Android-only apps aren't blocked; on those versions the iOS build fails.

## Setup (3 Steps)

### 1. Add the Flutter Plugin

<!-- TODO(Cynopta): replace RELEASE_TAG_WITH_IOS (both places below) with the first release tag that includes iOS. v1.0.29 and older tags are Android only. -->
> **Placeholder:** `RELEASE_TAG_WITH_IOS` stands for the first `cynopta_flutter` release tag that includes iOS, which Cynopta hasn't published yet. Tags up to `v1.0.29` support Android only.

```bash
flutter pub add cynopta_flutter --git-url=https://github.com/Cynopta/cynopta-flutter.git --git-ref=RELEASE_TAG_WITH_IOS
```
Or in `pubspec.yaml`:
```yaml
dependencies:
  cynopta_flutter:
    git:
      url: https://github.com/Cynopta/cynopta-flutter.git
      ref: RELEASE_TAG_WITH_IOS
```

### 2. Android: Place Its `cynopta.json` in Your Flutter Project Root
For now each platform has its own license file with its own key: download one from Cynopta's setup page for your **Android package name** and one for your **iOS bundle ID**.

Put the Android file in the **root of your Flutter project** (right next to `pubspec.yaml`). The plugin copies it into the Android app at build time; **don't** declare it as a Flutter asset.

```text
your_flutter_app/
├── pubspec.yaml
├── cynopta.json          <-- Android license (your Android package name), not an asset
├── assets/
│   └── cynopta.json      <-- iOS license (your iOS bundle ID), declared as an asset (step 3)
└── lib/
    └── main.dart
```

### 3. iOS: Place Its `cynopta.json` in `assets/` and Declare It
Put the iOS file at `assets/cynopta.json` and declare it in your `pubspec.yaml`, so that Flutter bundles it into the iOS app only:

```yaml
flutter:
  assets:
    - path: assets/cynopta.json
      platforms: [ios]
```

- Don't declare the root `cynopta.json` as an asset: the iOS SDK reads `flutter_assets/cynopta.json` before `flutter_assets/assets/cynopta.json`, so it would pick up the Android license, which doesn't list your bundle ID.
- Keep both files. Android's build uses `assets/cynopta.json` only when the root file is missing, and the iOS license doesn't list your Android package name.
- If you declare the whole `assets/` folder instead, the iOS file is bundled into the Android app too. That doesn't change which license Android uses (the root file), but `platforms: [ios]` keeps it out.

---

## iOS Details

- **Swift Package Manager only:** the plugin supports iOS through Swift Package Manager (see [Requirements](#requirements)). Other plugins can keep using CocoaPods in the same app. If your app has Swift Package Manager turned off, the iOS build stops with "The following plugin(s) are only compatible with Swift Package Manager: cynopta_flutter"; turn it back on with `flutter config --enable-swift-package-manager`, or remove `enable-swift-package-manager: false` from your `pubspec.yaml` (see [Swift Package Manager for app developers](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers)).
- **SDK:** Cynopta iOS SDK 1.0.28, from [`Cynopta/ios-sdk-dist`](https://github.com/Cynopta/ios-sdk-dist); Xcode downloads it on the first build.
- **App Store:** what the SDK reads and sends, the App Privacy answers and a paragraph for App Review's notes are in the ["Privacy and App Review" section](https://github.com/Cynopta/ios-sdk-dist#3-privacy-and-app-review) of `ios-sdk-dist`'s README.
- **Startup:** the SDK starts itself when the app finishes launching, unless `cynopta.json` sets `"autoStart": false` or the app called `Cynopta.stop()` (then it waits for `Cynopta.start()`, across launches), as on Android.
- **Permissions and background:** none requested; the SDK doesn't use location, runs only while the app does (no background tasks or wake-ups, so no `UIBackgroundModes` or `BGTaskSchedulerPermittedIdentifiers` entries), and keeps nothing in device backups.
- **Real scores need a release or profile build on an iPhone.** The SDK treats the Simulator and an attached debugger as automation, by design: the score drops to 0. A debug run (`flutter run`, or Run in Xcode) is under the debugger. Install a release or profile build on an iPhone (for example `flutter run --release`), stop it, and start the app from the home screen.

---

## Usage in Dart
```dart
import 'package:cynopta_flutter/cynopta_flutter.dart';

Future<void> verifyCheckout() async {
  final eval = await Cynopta.evaluateActionTrust('CHECKOUT_SUBMIT');
  if (eval.score < 0) {
    // License or lease inactive (-1.00): apply your fallback policy
  } else if (eval.score < 0.35) {
    // Trigger MFA or block request
  } else {
    // Forward eval.attestationPayload in the X-Cynopta-Attestation header
  }
}

// Optional: toggle periodic telemetry reporting at runtime
await Cynopta.setReportingEnabled(true);
final isReporting = await Cynopta.isReportingEnabled();
```
