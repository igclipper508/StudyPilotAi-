# StudyPilot AI Android project

This is an Android Studio project that wraps the supplied StudyPilot AI HTML prototype in an Android WebView.

## Build an APK
1. Install Android Studio (current stable) and Android SDK Platform 35.
2. Open this folder (`StudyPilotAI_Android`) in Android Studio.
3. Allow Gradle sync and install any requested SDK/build components.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio will show the generated APK location (usually `app/build/outputs/apk/debug/app-debug.apk`).

## Important
- The current login is a local prototype using browser storage. It is not secure production authentication and does not sync accounts across devices.
- The app opens external learning links in the device browser.
- For a production release, add a backend authentication/database, privacy policy, app icon, signing key, and test on target Android versions.
