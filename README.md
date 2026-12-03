<p align="center">
  <img src="assets/logo.png" alt="Tatak logo" width="180">
</p>

<h1 align="center">Tatak QR Code Attendance</h1>

<p align="center">
  Attendance in one scan. The teacher shows a QR code, the class scans it, done.
</p>

<p align="center">
  <a href="https://github.com/Levi-crown/TATAK-qr-code-attendance-/releases/latest"><img src="https://img.shields.io/github/v/release/Levi-crown/TATAK-qr-code-attendance-?label=latest&color=0B7D4F" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Android-7.0%2B-0B7D4F?logo=android&logoColor=white" alt="Android 7.0 or newer">
  <img src="https://img.shields.io/badge/Flutter-3.50-02569B?logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Firebase-Auth%20%2B%20Firestore-FFCA28?logo=firebase&logoColor=black" alt="Firebase">
</p>

<p align="center">
  <b><a href="https://github.com/Levi-crown/TATAK-qr-code-attendance-/releases/latest">Download the APK</a></b>
</p>

<br>

<table align="center">
  <tr>
    <td align="center"><img src="assets/screenshots/s-home.jpg" width="190" alt="The student home screen with Scan Session, Join a Class and the enrolled subjects"></td>
    <td align="center"><img src="assets/screenshots/s-attendance.jpg" width="190" alt="The student attendance report: a donut of present and absent sessions and the attendance chart"></td>
    <td align="center"><img src="assets/screenshots/t-dashboard.jpg" width="190" alt="The teacher dashboard with subjects, students and the attendance rate"></td>
    <td align="center"><img src="assets/screenshots/t-subject.jpg" width="190" alt="A subject with Start Attendance and its enrolled students"></td>
  </tr>
  <tr>
    <td align="center"><sub>Student home</sub></td>
    <td align="center"><sub>Your attendance</sub></td>
    <td align="center"><sub>Teacher dashboard</sub></td>
    <td align="center"><sub>Subject and students</sub></td>
  </tr>
</table>

## What is Tatak?

Tatak replaces paper sign-in sheets and roll call. There are two apps:

- **Tatak Student**: join classes, scan the session QR code, see your attendance.
- **Tatak Teacher**: create subjects, run sessions, read reports.

## Features

**Students**

- Join a class with the join code your teacher shares.
- Check in by scanning the teacher's screen. It works only while the session is open.
- See your attendance per subject, with a chart of every session.
- See your classmates and teacher in each subject.

**Teachers**

- Create subjects and share the join code.
- Start a session now or schedule one with a start and end time.
- The QR code changes after every scan, so a photo of it cannot be reused.
- Reports per session, per subject and per student, lowest attendance first.

**Everyone**

- Email and password accounts, with profile photo, name and password changes, and account deletion.
- Works offline: records are kept on the phone and synced when the connection returns.
- Built-in updates: Settings, App Update downloads the newest version, checks it and opens the installer.

## Download

1. Open **[Releases](https://github.com/Levi-crown/TATAK-qr-code-attendance-/releases/latest)** and pick the one marked **Latest**.
2. Download the APK for you:

| File | For |
| :--- | :--- |
| `Tatak-Student-x.x.x.apk` | Students |
| `Tatak-Teacher-x.x.x.apk` | Teachers |

3. Open the file on your phone and allow the install.

> [!IMPORTANT]
> **Coming from a version older than 1.1.0?** Uninstall the old app first, then install the new one. Version 1.1.0 is signed with a new key, so it cannot install over the old version.

## Tech stack

| Part | Built with |
| :--- | :--- |
| App | [Flutter](https://flutter.dev) 3.50 and Dart |
| Native Android code | Kotlin (in-app updater, integrity checks) |
| Accounts | Firebase Authentication |
| Cloud database | Cloud Firestore, locked down with Firestore Security Rules |
| Local database | SQLite, encrypted with SQLCipher (`sqflite_sqlcipher`) |
| Key storage | Android Keystore (`flutter_secure_storage`) |
| QR codes | `qr_flutter` to show them, `mobile_scanner` to scan them |
| Charts | `fl_chart` |
| Reminders | `flutter_local_notifications` |
| Design | Custom liquid-glass UI, Plus Jakarta Sans and JetBrains Mono fonts |
| Hardening | R8 shrinking, Dart obfuscation, BLA anti-reverse-engineering |
| Distribution | GitHub Releases, with SHA-256 checks on every update |

## Security

- **No fake check-ins.** Only the teacher's phone can read the live QR code. A student must scan it in person, and each code works once.
- **Tamper protection.** A modified or re-signed copy of the app refuses to open.
- **Anti-cracking.** The app will not run next to tools like MT Manager, APK Editor, Lucky Patcher, GameGuardian, Xposed/LSPosed, Frida or app cloners, or on rooted phones.
- **Encrypted on the phone.** The local attendance database is encrypted, and its key lives in the Android Keystore.
- **Private by default.** Classmates see only your name, course and section, never your email. No ads and no tracking.

## Legal

Tatak QR Code Attendance is free to use, but it is not open source. The source code is not published. All rights reserved.

<br>

<p align="center">
  <sub>Made in the Philippines by <a href="https://github.com/Levi-crown">Levi Crown</a></sub>
</p>
