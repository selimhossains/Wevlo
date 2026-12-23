# Wevlo (v4.1.2) — Offline Android APK & Cloud App Builder

Wevlo is a native Kotlin + Jetpack Compose Android IDE and APK builder designed for HTML, CSS, JavaScript, Website-to-App, Kotlin Android (Gradle), and Flutter projects. All features—including offline APK signing, asset encryption, biometric app lock, push notifications, monetization ads, and bottom navigation—are 100% free and unlocked.

## Prerequisites & Setup

1. **Android Studio / Gradle**
   - Java 17+ and Android SDK (configured automatically in AI Studio).
2. **Embedded WebView Template APK**
   - The offline APK patcher uses `app/src/main/assets/template/template.apk` built from the `:webview-template` module.
   - To rebuild and refresh the embedded runtime template:
     ```bash
     ./gradlew copyTemplateApk
     ```
3. **Firebase Authentication (`google-services.json`)**
   - Place your Firebase `google-services.json` inside `app/` (`com.srmlab.one.wevlo`).
   - Enable **Google** and **Email/Password** providers in Firebase Console and register your debug/release SHA-1 & SHA-256 signing fingerprints.
4. **GitHub OAuth Device Flow (`GITHUB_CLIENT_ID`)**
   - Create a GitHub OAuth App with **Enable Device Flow** checked.
   - Add `GITHUB_CLIENT_ID=<your_client_id>` in the AI Studio **Secrets panel** (or enter a Personal Access Token with `repo` and `workflow` scopes directly in **GitHub Build**).

## Building & Testing

```bash
# Refresh WebView template APK
./gradlew copyTemplateApk

# Run JVM & Robolectric unit tests
./gradlew :app:testDebugUnitTest

# Build debug APK
./gradlew :app:assembleDebug
```

## Troubleshooting

1. **"Template APK missing"**: Run `./gradlew copyTemplateApk` so `app/src/main/assets/template/template.apk` exists.
2. **"App not installed" / Package conflict**: Enable *Install unknown apps* for Wevlo in Android Settings, or uninstall any previous build signed with a different keystore.
3. **Google Sign-In error 10 / Developer Error**: Add your keystore's SHA-1 fingerprint (shown in *Website to App -> Google Sign-In & Firebase*) to Firebase Console -> Project Settings.
4. **GitHub Device Flow disabled**: Ensure *Enable Device Flow* is checked in your GitHub OAuth App settings, or use the *Use Token* PAT option.
5. **FCM Push 401/403**: Re-upload a valid Firebase Service Account JSON (`project_id`, `client_email`, `private_key`) with Firebase Cloud Messaging API enabled.

## Developer

- **MD. Selim Hossain** — `selimhossainmd749@gmail.com` · [Telegram](https://t.me/selimhossains)
