# UrbanFix Civilian

Android app for civilians to report local issues, upload evidence, and track complaint updates.

## Suggested GitHub Repository Name

`UrbanFix-Civilian`

## Tech Stack

- Kotlin
- Android ViewBinding
- Firebase Auth, Realtime Database, Storage, Messaging
- Google Maps and Location Services
- Appwrite Storage
- ML Kit and TensorFlow Lite

## Local Setup

1. Open the project in Android Studio.
2. Make sure your Android SDK path is set in `local.properties`.
3. Add your own Firebase config file at `app/google-services.json`.
4. Add your Maps key to `local.properties`:

```properties
MAPS_API_KEY=your_maps_api_key_here
```

5. If you use FCM HTTP v1 sending from the app, place your service account file at:

```text
app/src/main/assets/service-account.json
```

This file is intentionally ignored and should never be committed.

## Build

```bash
./gradlew :app:assembleDebug
```

## Notes Before Publishing

- `app/google-services.json` is ignored so you do not expose Firebase project configuration in a public repository.
- `service-account.json` is ignored because it is a private credential.
- The Google Maps API key is now read from `local.properties` instead of being hardcoded in source.
