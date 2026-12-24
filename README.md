<div align="center">
  <img src="assets/rehat.png" width="92" alt="Rehat">
  <h1>Rehat</h1>
  <p>A Flutter focus timer for Android with scheduled breaks and an Indonesian interface.</p>
  <p><a href="https://play.google.com/store/apps/details?id=com.rakaalpiansyah.rehat_app"><strong>Get Rehat on Google Play</strong></a> · <a href="#coba-rehat">Panduan Indonesia</a> · <a href="#for-developers">For developers</a></p>
</div>

Set a focus goal and decide when to rest. The timer pauses your focus countdown during breaks, so a 60-minute goal gives you 60 minutes of work.

<p align="center">
  <img src="https://play-lh.googleusercontent.com/moSPTXezXSH-HEXESTMUMHjh3oRS2WrDEOiu06cJeH8oLdErm_QTCAEeV6clFPdwkkWNp9QUnnzYopPgM3D2pWo=h960" width="30%" alt="Set total focus time, interval length and break duration">
  <img src="https://play-lh.googleusercontent.com/82Alj2nII8TEwrS7h0OmBfMcG1I7p15_6ZNtVU64pHitC7au7r8aiHdA9-n6xEkSHrJmgmBC3cVUp-oT1pnhMnc=h960" width="30%" alt="Active session showing total time remaining and the next break">
  <img src="https://play-lh.googleusercontent.com/Kb3AXMa1ayT63PbpFNh_6dx7BdPEcp59x08xevybhBwe7M8ImuK6ZiyyriBTy-MQ5Av_Aw1ZjVGZAxNJJGaa=h960" width="30%" alt="Schedule editor with weekdays and start and end times">
</p>

*Screenshots from the [Rehat listing by LABKOMIF UIN Bandung](https://play.google.com/store/apps/details?id=com.rakaalpiansyah.rehat_app).*

## Try a 60-minute focus session

On **Beranda**, set **Total Sesi** to 60 minutes, **Interval Fokus** to 30 and **Istirahat** to 5. Tap **Mulai Sekarang**.

| Elapsed time | What happens |
| --- | --- |
| 0–30 min | Work on your first task. |
| 30–35 min | Take a break. You still have 30 minutes of focus time left. |
| 35–65 min | Finish your second focus interval. The session ends without another break. |

For a weekly routine, open **Jadwal** and tap **+**. Pick the days and hours, then tap **Simpan Jadwal**. You can change the notification sound, vibration and dark mode in **Pengaturan**.

## Coba Rehat

Mau belajar satu jam sambil tetap punya waktu istirahat? Di **Beranda**, atur **Total Sesi** ke 60 menit, **Interval Fokus** ke 30 menit, dan **Istirahat** ke 5 menit. Ketuk **Mulai Sekarang**. Dua sesi belajar dan satu jeda akan memakan waktu sekitar 65 menit.

Untuk mengulang rutinitas ini, buka **Jadwal**, ketuk **+**, lalu pilih hari dan jamnya. Ketuk **Simpan Jadwal**. Kalau pengingat tidak muncul, cek izin notifikasi dan alarm Rehat di pengaturan Android.

## For developers

This repository uses Flutter, Dart and SQLite. The Android project uses the application ID `com.example.rehat_app`. The Google Play release uses `com.rakaalpiansyah.rehat_app`.

| Start here | What to look for |
| --- | --- |
| [Session setup](lib/screens/home_screen.dart) | Slider ranges and the values passed to the timer |
| [Focus timer](lib/screens/active_focus_screen.dart) | Transitions between focus, break, pause and finish |
| [Schedule storage](lib/services/database_helper.dart) | Local SQLite tables and queries |
| [Notifications](lib/services/notification_service.dart) | Scheduling and alarm handling on Android |

### Local setup

Use Flutter 3.35 or later with Dart 3.9 or later, an Android SDK and JDK 17. See the [lockfile](pubspec.lock) and [Android build configuration](android/app/build.gradle.kts) for the dependency and Java requirements.

```sh
git clone https://github.com/rakaalpiansyah/rehat-app.git
cd rehat-app
flutter doctor
flutter pub get
```

Run `flutter analyze` to check the Dart source before making changes.

### Android builds

The current [Gradle script](android/app/build.gradle.kts) reads release signing properties during configuration, even for a debug build. Without `android/key.properties`, Gradle can fail before launching the app.

For a **debug-only checkout**, create an untracked `android/key.properties` file with the following placeholders if the file does not already exist. Keep any existing signing setup intact.

```properties
storeFile=unused-for-debug.jks
storePassword=unused
keyAlias=unused
keyPassword=unused
```

The debug build uses the Android debug signing key. These placeholders only satisfy the Gradle configuration step and cannot sign a release. Never commit signing keys or credentials.

Connect an Android device or start an emulator, then run `flutter run --debug`. Allow notifications and exact alarms when prompted if you want to test reminders.

## Feedback

If a reminder arrives late, [open an issue](https://github.com/rakaalpiansyah/rehat-app/issues/new) with the Android version, device model, schedule settings and expected versus actual alert times. Leave out personal notifications and private schedule names.

If Rehat helps you focus or the timer code helps with your own Flutter app, a star makes the project easier to find again.
