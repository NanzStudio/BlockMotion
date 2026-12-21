# BlockMotion

**Bring Your Minecraft Character To Life**

BlockMotion is an Android project intended to turn camera-captured movement into animation for Minecraft-style characters.

## Current build status

This ZIP contains an **initial Android camera-preview foundation**:
- Native Kotlin Android app.
- CameraX live preview.
- Front/rear camera switching.
- Runtime camera permission handling.
- GitHub Actions workflow for building a debug APK.

**Not implemented yet:** pose estimation, face/hand tracking, Minecraft skin import, 3D character rendering, automatic/manual rigging, motion recording, or motion-data export. This is a starter foundation, not the finished motion-capture application.

## Requirements

- Android Studio with JDK 17.
- Android SDK Platform 35.
- Android 9 (API 28) or newer for the app.
- A camera-equipped Android device for runtime testing.

## Build locally

Open this folder in Android Studio and allow Gradle sync to finish, then run the `app` configuration on a device.

Or build from a terminal with Gradle 8.9 installed:

```bash
gradle assembleDebug
```

APK output:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## Build on GitHub

1. Upload the contents of this ZIP to the root of your `BlockMotion` repository.
2. Commit the files to the `main` branch.
3. Open the **Actions** tab.
4. Select **Android Debug APK** and wait for the workflow to finish.
5. Download the `BlockMotion-debug` artifact from the successful workflow run.

The workflow builds an APK; it does not prove that future tracking features work. Test the APK on a physical device.

## Project structure

```text
BlockMotion/
├── .github/workflows/android-debug.yml
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/studio/nanz/blockmotion/MainActivity.kt
│       └── res/
├── build.gradle.kts
├── gradle.properties
└── settings.gradle.kts
```

## Roadmap

- [x] Camera preview foundation
- [x] Front/rear camera switching
- [x] GitHub Actions debug build workflow
- [ ] Body pose tracking
- [ ] Live skeleton overlay
- [ ] Minecraft skin import and 3D rendering
- [ ] Automatic and manual rigging
- [ ] Motion recording and playback
- [ ] Motion-data export
- [ ] Face and hand tracking

## Technical limitations

Single-camera pose estimation cannot perfectly recover hidden or out-of-frame body parts or full 3D depth. Tracking quality and frame rate depend on lighting, camera quality, and device performance. These limitations will need to be addressed as tracking is integrated.

## License

No license has been selected. Until a license is added, all rights are reserved.
