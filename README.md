# Creative Flow — Android App (BinauralPure Exact Replica)

Native Android app wrapping the offline **Creative Flow** binaural beats synthesizer (`10.0 → 7.5 Hz` beat ramp, `240.0 → 210.42 Hz` sine carrier ramp, `25 min`, `60%` volume) with:

- **100% offline audio & UI** (no internet required)
- **Background playback keep-alive** (`AudioKeepAliveService` foreground notification + wake lock so audio continues with the screen locked)
- **Native Downloads export** (saves rendered stereo `.wav` directly to your Android Downloads folder)

## Option 1: Build APK with Android Studio (Local)
1. Unzip `creative-flow-android-app.zip`.
2. Open Android Studio → **Open** → select the `creative-flow-android-app` folder.
3. Let Gradle sync finish, then click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Transfer `app/build/outputs/apk/debug/app-debug.apk` to your Android phone and tap to install.

## Option 2: Build APK Automatically on GitHub (No Android Studio Needed)
1. Create a new GitHub repository and upload all files from this folder (including `.github/workflows/build-apk.yml`).
2. Open the **Actions** tab → select **Build Android APK** → click **Run workflow**.
3. Once the build finishes (~2 minutes), download **CreativeFlow-Android-APK** from the Artifacts section and install `app-debug.apk` on your phone.
