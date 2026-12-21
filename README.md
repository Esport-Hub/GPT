# Chibi Gamer Overlay (Android Studio starter)

This is a native Kotlin starter project for an Android floating avatar, using a new anime gamer avatar based on the user's visual reference, now holding a smartphone.

## Included
- Android overlay window (`SYSTEM_ALERT_WINDOW`) so the avatar can sit above PUBG and other apps.
- Touch-and-drag positioning.
- Gyroscope-driven, damped avatar lean. The current artwork is a single image, so the phone and character lean together; independently rotating only the phone requires a layered/rigged character asset.
- Foreground notification while the overlay is active.
- Start/stop controls.

## Build
1. Open this folder in Android Studio (Giraffe or newer; recent Android Studio recommended).
2. Let Gradle sync. Use JDK 17.
3. Build > Build APK(s).
4. Install the debug APK on your Android phone.
5. Open Chibi Gamer, tap **Allow floating window**, enable permission, return to the app, then tap **Start avatar**.
6. Open PUBG and drag the avatar to a suitable corner. Stop it from the app when finished.

## Notes
- Android may restrict overlays over secure screens or certain system dialogs.
- Overlay visibility during screen recording depends on the recorder and Android/OEM settings.
- Some phones limit sensor updates in the background. The foreground service helps keep the overlay alive.
- The updated anime gamer image shows the character holding a smartphone and is used as a 2D cutout-style overlay. The cutout uses an approximate silhouette mask, so inspect it on-device. The gyroscope leans the complete image; independently moving the hands/controller requires a layered or rigged character asset.
- This starter is not a signed release APK. Build and test it in Android Studio on your device.


## Build the APK on GitHub

1. Create a new GitHub repository.
2. Upload/push the contents of this project folder to the repository (the `.github/workflows/build-apk.yml` file must be included).
3. Open the repository's **Actions** tab.
4. Select **Build Android APK**, then choose **Run workflow** (or wait for the push build).
5. Open the completed workflow run and download the **ChibiGamer-debug-apk** artifact.
6. Extract the downloaded artifact ZIP to get `app-debug.apk`, then install it on your Android phone.

GitHub Actions builds a debug APK. It is suitable for testing and sideloading; it is not a Play Store release-signed APK.
