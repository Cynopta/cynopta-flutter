## 1.0.33

* One release for both platforms again: Cynopta Android SDK `1.0.30` and Cynopta iOS SDK `1.0.32`.
* `v1.0.30` was released from `main` after `v1.0.32` and supports Android only; use `v1.0.33` or later.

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

* Android only: released from `main`, without the iOS support of `1.0.31` and `1.0.32`.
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
