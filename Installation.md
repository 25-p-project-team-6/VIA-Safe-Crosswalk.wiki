# Installation

## Requirements

- Android Studio with a recent Android Gradle Plugin compatible environment.
- JDK suitable for the Android Gradle Plugin version in the project.
- Android SDK platform 35 installed.
- Android device or emulator. A real device is recommended because camera, orientation, haptic, and location behavior are hardware-dependent.

## Build configuration

The Android app module is configured with:

- `compileSdk = 35`
- `minSdk = 24`
- `targetSdk = 35`
- Application namespace: `kr.co.gachon.pproject6.via`

## Local build

From the app repository root:

```bash
cd pproject
./gradlew.bat assembleDebug
```

On Linux/macOS, use the executable Gradle wrapper if available:

```bash
cd pproject
./gradlew assembleDebug
```

The debug APK is produced under `app/build/outputs/apk/debug/`.

## Device permissions

The app requires camera access for frame analysis and location access for support-only crossing context. Location and motion context must not be treated as primary truth for a walk signal; the visual signal policy remains conservative.

## Recommended validation

For source changes, run the project checks used by the team:

```bash
./gradlew.bat testDebugUnitTest
./gradlew.bat lintDebug
./gradlew.bat assembleDebug
```

For documentation-only changes, a Markdown/link review and source diff whitelist check are usually sufficient.
