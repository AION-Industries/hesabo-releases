<p align="center"><img src="assets/header.svg" alt="HESABO" width="100%"></p>

<p align="center"><img src="assets/chip-status.svg" alt="STATUS ACTIVE" height="30"> <img src="assets/chip-platform.svg" alt="PLATFORM ANDROID + WIN" height="30"> <img src="assets/chip-release.svg" alt="RELEASE v1.8.0" height="30"></p>

<img src="assets/sec-01-manifest.svg" alt="01 MANIFEST" width="100%">

```text
NAME     ::  HESABO
MAKER    ::  Aion Technologies
CLASS    ::  Personal finance — private, offline-first
PLATFORM ::  Android + Windows
RELEASE  ::  v1.8.0
CHANNEL  ::  Signed releases via the in-app updater
```

**Hesabo (حسابو)** is a private, offline-first personal finance app: budgets, goals and debts on both the Jalali and Gregorian calendars, in Persian and English — all stored on your own device.

> This repository contains **release artifacts only** — the signed update manifest (`version.json`) and, under [Releases](../../releases), the Android APKs and the Windows installer. **No application source code lives here.** The source is maintained in a separate private repository.

| File | Purpose |
| --- | --- |
| `version.json` | The signed update manifest the app reads on startup. |
| Releases → `vX.Y.Z` | The Android split APKs and the Windows installer for that version. |

<img src="assets/sec-02-arsenal.svg" alt="02 ARSENAL" width="100%">

- **Dual calendars.** Jalali and Gregorian side by side, with a fully bilingual (FA/EN) interface.
- **Budgets, goals and debts.** Tracked privately, on-device — no account, no server, no uploads.
- **Export and widgets.** Excel/CSV export for your records, plus home-screen widgets. Your data stays yours.
- **Honest updates.** The in-app updater verifies the Ed25519-signed `version.json`, then the exact size and SHA-256 of the download, before anything is installed.

<table>
<tr>
<td width="33%" valign="top"><img src="assets/card-01.svg" alt="Dual calendars" width="100%"></td>
<td width="33%" valign="top"><img src="assets/card-02.svg" alt="Budgets and goals" width="100%"></td>
<td width="33%" valign="top"><img src="assets/card-03.svg" alt="Export and offline" width="100%"></td>
</tr>
</table>

<table>
<tr>
<td width="33%" valign="top"><img src="assets/shot-01-home.svg" alt="Hesabo home screen: budgets, goals and debts" width="100%"></td>
<td width="33%" valign="top"><img src="assets/shot-02-fast.svg" alt="Hesabo quick-entry screen" width="100%"></td>
<td width="33%" valign="top"><img src="assets/shot-03-more.svg" alt="Hesabo more menu: data manager, settings and tools" width="100%"></td>
</tr>
</table>

<img src="assets/stack.svg" alt="Stack" width="100%">

<img src="assets/sec-03-get-it.svg" alt="03 GET IT" width="100%">

**Android**

1. Download the APK for your device from [the latest release](releases/latest) (currently [v1.8.0](releases/tag/v1.8.0)):
   - `Hesabo-1.8.0-arm64-v8a.apk` — most modern phones.
   - `Hesabo-1.8.0-armeabi-v7a.apk` — older 32-bit devices.
   - `Hesabo-1.8.0-x86_64.apk` — emulators and x86_64 devices.
2. Open it on Android and follow the standard installer. If Android asks, allow "install unknown apps" for your browser first.

**Windows**

Download `Hesabo-Setup-1.8.0.exe` from the same release and run it — it is a per-user Inno Setup package and never touches your user data; the app makes a database safety copy before updating.

Already installed? Hesabo checks this repository for newer signed builds on startup via `version.json`. If you are not the Hesabo app, you do not need anything from this repository.

**How the updater trusts this**

- `version.json` is signed with **Ed25519**. The app embeds only the public key and verifies the signature over canonical JSON before acting on it.
- Every asset URL is **HTTPS**. Each asset carries an exact `size` and `sha256`; the app re-checks both after download and refuses a mismatch.
- Android APKs are signed with the long-lived Hesabo release certificate, so an update can only replace an installation signed by the same key.
- The Windows installer is a per-user Inno Setup package; it never touches user data, and the app makes a database safety copy before running it.

**برای کاربران فارسی‌زبان**

این مخزن فقط فایل‌های انتشار برنامه‌ی «حسابو» را نگه می‌دارد: فایل امضاشده‌ی `version.json` و فایل‌های نصب در بخش Releases. کد منبع برنامه اینجا نیست. به‌روزرسانی داخل برنامه به‌صورت خودکار و امن از همین فایل‌ها انجام می‌شود؛ امضای دیجیتال و SHA-256 هر فایل پیش از نصب بررسی می‌شود.

<img src="assets/sec-04-signal.svg" alt="04 SIGNAL" width="100%">

Maintained by AION Industries. Issues with the app itself should be reported through the app's support channel, not this repository. For everything else Aion Technologies builds, visit the [organisation page](https://github.com/AION-Industries).

<p align="center"><img src="assets/footer.svg" alt="End of transmission" width="100%"></p>
