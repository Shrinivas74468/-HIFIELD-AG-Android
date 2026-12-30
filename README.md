# HIFIELD-AG Android APK project

This project packages the supplied `index.html` as an Android WebView app.

## Build without installing Android Studio (GitHub Actions)
1. Create/sign in to a GitHub account.
2. Create a new **public or private** repository named `HIFIELD-AG`.
3. Upload the contents of this folder to the repository (the `.github` folder must be included).
4. Open the repository's **Actions** tab.
5. Select **Build HIFIELD-AG APK** and press **Run workflow** (or push to `main`).
6. When the workflow finishes with a green check, open its run and download the `HIFIELD-AG-debug-apk` artifact.
7. Extract the downloaded ZIP on your phone and install `app-debug.apk`. If Android asks, allow installation from that browser/file manager.

## Important dependency note
The supplied HTML currently loads Tailwind CSS and the Inter font from public CDNs. The app's HTML, JavaScript, product data and local bill storage are packaged in the APK, but the first screen styling may require internet because Tailwind is not bundled locally yet. Do not treat this build as fully offline-ready until those CDN assets are replaced with local assets and tested in airplane mode.

## Package
`in.kle.hifieldag` — minimum Android 6.0 (API 23).
