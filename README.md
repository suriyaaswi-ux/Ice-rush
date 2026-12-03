# ICE RUSH — Android game project

A portrait-mode 2D retro pixel-style endless ice-skating game.

## Play the prototype
Open `app/src/main/assets/index.html` in a modern mobile or desktop browser.
- Swipe left/right to change lanes.
- Swipe up to jump over rocks.
- Swipe down to duck under branches.
- Collect snowflakes.

## Build the Android APK
1. Install Android Studio (current stable) with Android SDK Platform 35.
2. Open this `ice_rush_project` folder in Android Studio.
3. Let Gradle sync and install any requested SDK components.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

This environment does not include the Android SDK/Gradle build toolchain, so the APK itself has not been compiled here. The complete Android Studio source project and playable HTML game are included.

## Phone-only GitHub APK build
After uploading the extracted project files to a GitHub repository, open its Actions tab. The workflow builds on pushes to main or can be started with Run workflow. When finished, open the run and download the ICE-RUSH-debug-APK artifact.
