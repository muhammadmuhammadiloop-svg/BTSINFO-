# BTSINFO

BTSINFO Android application wrapper for the live BTSINFO app.

## Android build

The GitHub Actions workflow at `.github/workflows/build-apk.yml` builds a debug APK on pushes to `main` and manual workflow runs. The APK is uploaded as the `BTSINFO-debug-apk` artifact for 14 days.

The app currently loads the live BTSINFO service at https://btsinfo-znvl1r.v2.appdeploy.ai/.

This debug build is for testing only. A release APK for store distribution must be signed with a private release keystore. Keep that keystore and its passwords private and backed up; never commit them to this repository.
