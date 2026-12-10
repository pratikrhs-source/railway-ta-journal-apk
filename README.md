# Railway S&T – Travelling Allowance Journal Generator

Android WebView wrapper for the published Google AI Studio application.

## Build APK (mobile-only workflow)
1. Open the **Actions** tab in this repository.
2. Select **Build Android APK**.
3. Tap **Run workflow** and confirm the `main` branch.
4. Wait until the workflow finishes with a green check.
5. Open that workflow run, scroll to **Artifacts**, and download `railway-ta-journal-debug-apk`.
6. Extract the downloaded ZIP. Install `app-debug.apk` on your Android phone.

The Android app loads:
https://railway-s-t-travelling-allowance-journal-generato.ai.studio/

The Android wrapper includes WebView navigation, an app launcher icon, and a Blob-URL PDF download bridge that saves supported PDF downloads into the Android Downloads folder.

**Important:** The first build is a debug APK. Test the app and PDF output on the phone before relying on it. The existing website's own PDF generation and all live app content remain hosted by Google AI Studio.
