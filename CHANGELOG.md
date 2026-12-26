## 1.0.36

* Updated the Cynopta Android SDK to `1.0.32` and the Cynopta iOS SDK to `1.0.35`.

## 1.0.35

* Updated the Cynopta Android SDK to `1.0.31` and the Cynopta iOS SDK to `1.0.34`.
* SDK reports identify this integration as Flutter on both platforms.

## 1.0.33

* iOS: Cynopta iOS SDK `1.0.33`. Fewer false flags on real phones: narrower integrity checks, stronger evidence before
  the farm, rack and power findings, Android's perfect-swipe rule, and AssistiveTouch counted as assistive technology.
  Saved trust history starts again after the update. About 0.08 MB smaller in an app.
* Cynopta Android SDK dependency stays at `1.0.29`.

## 1.0.32

* iOS: Cynopta iOS SDK `1.0.32`. Each daily trust report now carries a `ReportID`, the same when it's resent, so
  Cynopta's backend can drop duplicate deliveries.
* Cynopta Android SDK dependency stays at `1.0.29`.

## 1.0.31

* Added iOS support with the Cynopta iOS SDK `1.0.31` (`github.com/Cynopta/ios-sdk-dist`), through Swift Package Manager only.
* iOS SDK `1.0.31` is the trust-only SDK made for App Review: no installed-app detection, location, background
  wake-ups, remote configuration, downloadable code or profiling collectors, and nothing in device backups; its
  README's "Privacy and App Review" section has the App Privacy answers and a Notes-for-Review paragraph.
* The Dart API is the same on Android and iOS.
* On iOS, put the iOS `cynopta.json` (for the iOS bundle ID) in `assets/` and declare it as a Flutter asset; Android's
  stays at the project root. iOS needs Flutter 3.41+ with Swift Package Manager on, iOS 13.0+ and Xcode 26.4+.
* Cynopta Android SDK dependency stays at `1.0.29`.

## 1.0.30

* Updated Cynopta Android SDK dependency to `1.0.30`.

## 1.0.29

* Updated Cynopta Android SDK dependency to `1.0.29`.

## 1.0.28

* Updated Cynopta Android SDK dependency to `1.0.28`.

## 1.0.27

* Updated Cynopta Android SDK dependency to `1.0.27`.

## 1.0.26

* Updated Cynopta Android SDK dependency to `1.0.26`.

## 1.0.25

* Updated Cynopta Android SDK dependency to `1.0.25`.

## 1.0.24

* Updated Cynopta Android SDK dependency to `1.0.24`.

## 1.0.23

* Updated Cynopta Android SDK dependency to `1.0.23`.

## 1.0.22

* Updated Cynopta Android SDK dependency to `1.0.22`.
