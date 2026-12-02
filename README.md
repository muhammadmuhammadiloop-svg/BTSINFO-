# BTSINFO

BTSINFO Android application wrapper for the live BTSINFO app.

## Android debug build

The GitHub Actions workflow at `.github/workflows/build-apk.yml` builds a debug APK on pushes to `main` and manual workflow runs. The APK is uploaded as the `BTSINFO-debug-apk` artifact for 14 days.

## Signed release build

The manual workflow at `.github/workflows/release-apk.yml` creates a signed release APK. Before running it, configure these four GitHub Actions repository secrets under **Settings → Secrets and variables → Actions → New repository secret**:

- `ANDROID_KEYSTORE_BASE64`: Base64-encoded contents of your private release keystore (.jks).
- `ANDROID_KEYSTORE_PASSWORD`: keystore password.
- `ANDROID_KEY_ALIAS`: key alias.
- `ANDROID_KEY_PASSWORD`: key password.

Never commit the keystore or passwords to this repository or send them in chat. Back up the keystore securely; losing it can prevent updates to the same store listing. After adding all four secrets, open **Actions → Build signed BTSINFO release APK → Run workflow**. The signed APK is uploaded as the `BTSINFO-release-apk` artifact for 30 days.

The app currently loads the live BTSINFO service at https://btsinfo-znvl1r.v2.appdeploy.ai/. The current package ID is `com.btsinfo.app`.
