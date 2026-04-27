# IPTV Player Pro — Flutter Source Code

A Flutter mobile application matching the ibp PLAYER PRO interface.

## Project Structure

```
flutter-iptv/
├── lib/
│   ├── main.dart                    # App entry point
│   └── screens/
│       ├── home_screen.dart         # Main menu (Live TV, Movies, Series...)
│       ├── live_tv_screen.dart      # Channel list with categories
│       ├── movies_screen.dart       # Movies grid with genre filters
│       ├── series_screen.dart       # TV Series grid
│       ├── account_screen.dart      # Account/subscription info
│       ├── change_server_screen.dart # Server configuration form
│       └── settings_screen.dart     # App settings
├── android/                         # Android-specific config
├── pubspec.yaml                     # Flutter dependencies
└── README.md
```

## Requirements

- Flutter SDK 3.0.0 or higher
- Dart SDK 3.0.0 or higher
- Android Studio / VS Code with Flutter plugin
- Android SDK (for building APK)

## Setup & Build Instructions

### 1. Install Flutter
Download Flutter from: https://flutter.dev/docs/get-started/install

### 2. Clone / Extract this project
Extract the zip file to your local machine.

### 3. Get dependencies
```bash
cd flutter-iptv
flutter pub get
```

### 4. Run on device/emulator
```bash
flutter run
```

### 5. Build Release APK
```bash
flutter build apk --release
```
The APK will be at: `build/app/outputs/flutter-apk/app-release.apk`

### 6. Build App Bundle (for Google Play)
```bash
flutter build appbundle --release
```

## Notes
- The app uses a dark red theme matching the ibp PLAYER PRO design
- All screens are fully navigable
- Add your real M3U playlist URL in the Change Server screen
- Internet permission is included in AndroidManifest.xml
