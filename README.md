# PAL (Personal Anime List) 🍿

**PAL** is a standalone, cross-platform anime tracking application built with **Flutter**. It allows you to manage your anime watchlist locally on your device with full privacy and offline support.

> **Note:** This project previously used a Python backend but has been fully migrated to a standalone Flutter app.

## 🌟 Features

*   **Track Your Anime:** Mark anime as specific statuses (Planning, Watching, Completed, etc.).
*   **Live Search:** Instantly filter your local list.
*   **Global Search:** Search the entire internet (Jikan API) to discover new anime.
*   **Smart Recommendations:** Get personalized suggestions based on your highest-rated genres.
*   **Offline Mode:** Your data is stored locally. Images are cached for offline viewing.
*   **Import/Export:** Full support for MyAnimeList XML format. Move your data anywhere.
*   **Cross-Platform:** Runs natively on **Windows Desktop** and **Android**.

## 🚀 How to Run (User)

### Windows
1.  Go to `frontend/build/windows/runner/Release/`.
2.  Run **`PAL.exe`**.

### Android
1.  Install the `.apk` file located at `frontend/build/app/outputs/flutter-apk/app-release.apk`.

## 🛠️ How to Build (Developer)

**Prerequisites:** [Flutter SDK](https://flutter.dev/docs/get-started/install) installed.

### 1. Setup
```bash
cd frontend
flutter pub get
```

### 2. Build for Windows
```bash
flutter build windows --release
```
*Output: `frontend/build/windows/runner/Release/PAL.exe`*

### 3. Build for Android
(Requires Android Studio & SDK)
```bash
flutter build apk --release
```
*Output: `frontend/build/app/outputs/flutter-apk/app-release.apk`*

## 📂 Project Structure
*   `frontend/lib`: Main application source code (Dart).
*   `frontend/android`: Android-specific configuration.
*   `frontend/windows`: Windows-specific configuration.
*   `backend/`: (Legacy) Python prototype, no longer required.
