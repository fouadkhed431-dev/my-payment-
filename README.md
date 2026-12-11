# My Payments — Professional Offline Edition

An Android expense and income tracker designed to work offline. Transaction records are stored on the device in a Room database; the app does not require an account or cloud service.

## Project source

The complete Android Studio source project is currently packaged in [MyPayments_Professional_Offline_Project.zip](./MyPayments_Professional_Offline_Project.zip).

## Build an APK

1. Open the **Actions** tab.
2. Select **Build My Payments APK**.
3. Run the workflow using **Run workflow** (or wait for the push-triggered build).
4. Open the completed run and download the **My-Payments-Professional-APK** artifact.
5. Extract `app-debug.apk` and install it on an Android device.

## Current scope

- Add, edit, search, and delete expenses and income.
- Store amounts in minor currency units to avoid floating-point storage errors.
- Dashboard totals, monthly budget, and category report.
- Local Room database; no Internet permission or cloud synchronization.

## Release status

This is a development build, not a verified production release. The Android project must pass the GitHub Actions build and be tested on a physical device before being treated as release-ready. Export/restore, app lock, and additional security hardening are not yet included.
