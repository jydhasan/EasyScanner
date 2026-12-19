
[Gemeni link](https://share.gemini.google/gJWdhpjZvFeu)
# EasyScanner

An Android document scanner app built with **Kotlin**, **Jetpack Compose (Material 3)**, and **Google ML Kit Document Scanner**. It captures multi-page documents, generates PDFs locally, organizes scans into folders, supports file renaming and moving, and shares individual PDFs or ZIP bundles via `FileProvider`.

## Features

- **Document Scanning & PDF Output:** Launches ML Kit Document Scanner (`SCANNER_MODE_FULL`) with gallery import support and saves PDFs to internal storage (`filesDir/scans/`).
- **Folder Organization:** Create nested folders, navigate up/down directory levels, and scan directly into the active folder.
- **File Management:** Rename PDFs (with automatic filename sanitization) and move files across folders.
- **Single & ZIP Sharing:** Share individual PDFs or select multiple files/folders to package them into a `.zip` archive in `cacheDir/exports/` and share via Android's share sheet (`FileProvider`).
- **Offline Behavior:** On-device scanning and local storage work offline once the Google Play services scanner module is already downloaded; initial module download and external sharing require connectivity.

## Tech Stack

- **Language:** Kotlin
- **UI:** Jetpack Compose, Material 3
- **Scanner API:** `com.google.android.gms:play-services-mlkit-document-scanner:16.0.0`
- **File Sharing:** AndroidX `FileProvider` (`Intent.ACTION_SEND`)
- **Archival:** Standard Java/Kotlin `ZipOutputStream` on a background thread

## Project Structure

```text
app/
├── build.gradle.kts
└── src/
    └── main/
        ├── AndroidManifest.xml
        ├── java/com/example/easyscanner/
        │   └── MainActivity.kt
        └── res/xml/
            └── file_paths.xml
