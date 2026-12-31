# Hazri Tankhwah

A personal Android app for attendance and salary, Saudi expenses, money sent
to Pakistan, and mutual lending/borrowing (udhaar) in SAR and PKR. It works
in Urdu and English, stores all records on the phone, and backs up to a
folder the user chooses. This repository contains no personal data; it only
hosts the app update files described below.

## Update files

The app checks for updates from the files at the root of this repository's
`main` branch:

- `update.json` — latest version info: `versionCode`, `versionName`,
  `apkFileName`, the SHA-256 of the APK, and release notes in Urdu/English.
- `hazri-tankhwah.apk.b64` — the Android APK encoded as base64 text. The app
  downloads it, decodes it, verifies the SHA-256 from `update.json`, and
  only then offers to install. Android also requires the same package and
  signing key, so an update cannot replace the app with a foreign one, and
  existing records are preserved.
- `README.md` — this file.

Current version: 4.19 (versionCode 26).

The optional small offline Urdu voice model uses the TinyASR engine
(Apache License 2.0, github.com/dkaraush/tinyasr) with Silero VAD
(MIT licence). The model file itself downloads only when the user
taps download in Settings; it is not bundled in the APK.

The internet is used by the app only when the user taps "Check for update"
or "Download and install" in Settings, or turns on automatic checking
(off by default). No records ever leave the phone through the updater.
