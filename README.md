# Phone Info

A minimal Android launcher app that attempts to open the Android hidden Testing / Phone information screen.

## Build with GitHub Actions

1. Upload the contents of this folder to the root of a GitHub repository.
2. Open the repository's **Actions** tab.
3. Select **Build Phone Info APK** and run the workflow (or push to `main`).
4. Open the completed workflow run and download the `PhoneInfo-debug-apk` artifact.
5. Extract the ZIP and install `app-debug.apk` on your phone.

## Compatibility note

The hidden `RadioInfo` / Testing activities are not public Android APIs. Some Realme/Oppo firmware versions block direct launch. If blocked, the app displays a fallback explaining how to enter `*#*#4636#*#*` in the dialer. The app does not require phone, SMS, or location permissions and does not collect device identifiers.
