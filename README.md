# TuitionBench releases

Release files for the TuitionBench app. This repository holds only the files the app downloads: the update manifest, web update bundles and the Android APK. It does not hold source code.

- `manifest.json` tells the app which web update is the latest. The app checks it quietly, at most every few hours.
- Each bundle is a zip of the app's web files. The app checks its SHA-256 and a signature before it uses it. If a new bundle does not start correctly, the app goes back to the previous one by itself.
- A new APK is only needed when the phone part of the app changes.

Developed by Rajdeep.
