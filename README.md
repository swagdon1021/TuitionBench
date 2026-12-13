# TuitionBench

TuitionBench is an Android app for tuition teachers and coaching centres in India. It keeps a batch's attendance, fees, timetable, exams and chat in one place, for a single teacher or a centre with several teachers.

**App page and download: [tuitionbench.pages.dev](https://tuitionbench.pages.dev)**

- Classes 1 to 12, subjects per class, fees by month
- Attendance in one tap, with a message home for anyone absent
- Fee dues, receipts and who has paid
- Exam marks, with a progress graph for each student
- A chat room for every batch: text, photos and voice notes
- Join requests the head teacher approves

The app is not on the Play Store. It installs from the APK on the website, and updates itself from inside the app after that.

## This repository

This repository holds only the files the app downloads: the update manifest, the web update bundles and the Android APK. It does not hold source code.

- `manifest.json` tells the app which web update is the latest. The app checks it quietly, at most every few hours.
- Each bundle is a zip of the app's web files. The app checks its SHA-256 and a signature before it uses it. If a new bundle does not start correctly, the app goes back to the previous one by itself.
- A new APK is only needed when the phone part of the app changes.

Made in West Bengal. Developed by Rajdeep.
