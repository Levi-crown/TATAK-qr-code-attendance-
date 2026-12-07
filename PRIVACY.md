# Privacy Policy

**Tatak QR Code Attendance** · Effective: December 7, 2026

Tatak is a free attendance app for schools, made of two apps: Tatak Teacher and Tatak Student. It has no ads and no analytics, and nothing in it is sold or shared for marketing. This page lists what the apps keep, who can see it, and how to remove it.

## What the apps keep

- **Your account.** Your email address and a password. Passwords are handled by Firebase Authentication and are never stored by Tatak itself.
- **Your profile.** Your name and whether you are a teacher or a student. Students also give their course and section, and get a student code. Students may add their school student number; it is optional. You can add a profile photo.
- **Your classes.** The subjects a teacher creates, their join codes, and which students joined them.
- **Attendance.** Each session's time window and who checked in, with the time of each check-in.
- **Face ID.** A student registers their face once before they can scan. The phone turns the face into a face print with an on-device machine learning model. The face print and the camera pictures never leave the phone. Online, Tatak keeps only whether the student is verified.
- **This phone's ID.** The Android ID of the phone a student last signed in on, so the account can only check in from that phone.

## Where it is kept

Every record is kept first in a database on your phone. That database is encrypted with SQLCipher, and its key stays in the Android Keystore.

To let the teacher's and students' phones see each other, some of it also goes to [Cloud Firestore](https://firebase.google.com/products/firestore), a Google service:

| What | How long it stays online |
| :--- | :--- |
| Your profile, photo, student number, Face ID status (verified or not) and phone ID | Until you delete your account |
| Subjects, join codes and class lists | Until the teacher deletes their account or removes the student |
| The running session and its check-ins | Only while the session runs. They are removed when it closes. |
| A summary of each finished session: who was present and their names | Until the teacher deletes their account. It lets the apps rebuild your records on a new phone. |

## Who can see what

- **Teachers** see the names, course, section, student number, Face ID status and photos of the students in their classes, and each student's check-ins for their own sessions. Teachers never see a student's face print.
- **Students** see their own attendance, and the names, course and section of the teacher and classmates in their classes. Nobody sees anyone else's email address.
- **Google** runs Firebase and stores the online data under its own [privacy policy](https://policies.google.com/privacy). Scanning the QR code and reading your face for Face ID are done by Google ML Kit and TensorFlow Lite on your phone; the camera picture does not leave the phone for either.
- **GitHub** is asked whether a new version is out, and serves the update download. It learns nothing about you except what any website sees.

Firestore Security Rules decide who can read and write each record, so a student can't read another class, and only the teacher's phone can read the live QR code.

## What the apps never do

- Show ads or read an advertising ID.
- Follow you across other apps or websites.
- Sell your data, or hand it to anyone for their own use.
- Use your location.

## Keeping it safe

Everything the apps send travels over HTTPS.

## Notifications

The notifications ("Session started", "Attendance recorded") are made on your phone from what the app already knows. There is no push server. Turning notifications off in Settings stops them.

## Removing your data

In the app, open Settings, then Delete Account. That deletes your account, your online data and the database on this phone. For a teacher, it also deletes their subjects, sessions and attendance records.

Uninstalling the app deletes what it kept on the phone, but leaves your account online.

## Children

Tatak is meant for schools. Students under 13, or under the minimum age for online services in their country, should use it only with permission from a parent or guardian and their school.

## Support payments

This GitHub page links to Buy Me a Coffee. If you choose to support the app there, Buy Me a Coffee handles your payment and details under its own privacy policy. The apps never see them.

## Changes

If this policy changes, the new version is published here and the date at the top changes with it.

## Contact

- Telegram: [t.me/levicrown](https://t.me/levicrown)
- GitHub: [github.com/Levi-crown/TATAK-qr-code-attendance-](https://github.com/Levi-crown/TATAK-qr-code-attendance-)
