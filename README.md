<p align="center"><img src="assets/banner.svg" alt="Tatak QR Attendance" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase">
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android">
</p>

<p align="center">
  <b><a href="https://github.com/Levi-crown/TATAK-qr-code-attendance-/releases/latest">Download the latest APK</a></b><br>
  <sub>Android 7.0 or newer. One app for students, one for teachers.</sub>
</p>

<br>

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/s-home.jpg" width="190" alt="The student home screen with Scan Session, Join a Class and the enrolled subjects"></td>
    <td align="center"><img src="assets/screenshots/s-attendance.jpg" width="190" alt="The student attendance report: a donut of present and absent sessions and the attendance heartbeat chart"></td>
    <td align="center"><img src="assets/screenshots/t-dashboard.jpg" width="190" alt="The teacher dashboard with subjects, students and the attendance rate"></td>
    <td align="center"><img src="assets/screenshots/t-subject.jpg" width="190" alt="A subject with Start Attendance and its four enrolled students"></td>
  </tr>
  <tr>
    <td align="center"><sub>Student home</sub></td>
    <td align="center"><sub>Your attendance</sub></td>
    <td align="center"><sub>Teacher dashboard</sub></td>
    <td align="center"><sub>Subject and students</sub></td>
  </tr>
</table>

<details>
<summary><b>More screenshots</b></summary>
<br>
<table>
  <tr>
    <td align="center"><img src="assets/screenshots/t-reports.jpg" width="190" alt="Teacher reports: attendance across subjects, by subject and the attendance heartbeat"></td>
  </tr>
  <tr>
    <td align="center"><sub>Reports</sub></td>
  </tr>
</table>
</details>

## About

Tatak is QR code attendance for schools. The teacher opens a session, the class scans its QR code, and every check-in is recorded with the time. No paper sign-in sheets and no roll call.

<p align="center"><img src="assets/flow.svg" alt="How attendance works: create class, join with code, start attendance, scan and selfie" width="100%"></p>

There are two apps. **Tatak Student** is for joining classes and checking in. **Tatak Teacher** is for creating subjects, running sessions and reading reports.

## What it can do

**For students**

- **Join a class.** Enter the join code your teacher shares.
- **Check in.** Scan the session QR code. It works only while the session is open.
- **Your attendance.** See how many sessions you attended in each subject, with a chart of every session.
- **Classmates.** See who else is enrolled in a subject, and who the teacher is.

**For teachers**

- **Subjects.** Create a subject and share its join code with the class.
- **Sessions.** Start a session now or schedule one, with a start and an end date and time. Students can check in only within that window.
- **Students.** See who is enrolled in each subject and remove a student when needed.
- **Reports.** Attendance per session, per subject and per student, lowest attendance first.

**For everyone**

- **Accounts.** Sign in with email and password, change your name, password and profile photo, or delete your account.
- **Updates in the app.** Settings, App Update checks for a new version, downloads it and opens the installer.

## Download

Get the newest version from **[Releases](https://github.com/Levi-crown/TATAK-qr-code-attendance-/releases/latest)**.

> [!IMPORTANT]
> **Make sure you download the latest version.** Pick the release marked **Latest**, not an older one.

| File | Pick this if |
| :--- | :--- |
| `Tatak-Student-x.x.x.apk` | You are a student. |
| `Tatak-Teacher-x.x.x.apk` | You are a teacher. |

> [!NOTE]
> The apps need the Tatak server your school runs. Ask your school for access.

## Privacy

- Passwords are never stored as written. Only a salted PBKDF2 hash is kept.
- Classmates see only your name, course and section. Email addresses are never shown.
- No ads and no tracking.

Built with Flutter, Dart, Kotlin and FastAPI.

## Legal

Tatak QR Attendance is free to use, but it is not open source. All rights reserved.

<br>

<p align="center">
  <sub>Made in the Philippines by <a href="https://github.com/Levi-crown">Levi Crown</a></sub>
</p>
