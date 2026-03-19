# shadPS4 Android

This directory contains the Android frontend for shadPS4.

## Build Requirements

- Android Studio
- Android SDK (min SDK 26, target SDK 34)
- Android NDK (we recommend using the one installed via Android Studio's SDK manager)
- CMake (we recommend using the one installed via Android Studio's SDK manager)
- Gradle

## Build Instructions

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/shadps4-emu/shadPS4.git
    cd shadPS4
    git submodule update --init --recursive
    ```

2.  **Open in Android Studio:**
    - Open Android Studio.
    - Select "Open an existing project".
    - Navigate to the `shadPS4/android` directory and click "OK".

3.  **Sync and Build:**
    - Android Studio will automatically sync the project with Gradle.
    - Once the sync is complete, you can build the APK by going to `Build -> Build Bundle(s) / APK(s) -> Build APK(s)`.
    - Alternatively, you can run the application directly on an emulator or a connected physical device by clicking the "Run" button (green triangle) in the toolbar.

## CLI Build Instructions

If you prefer building from the command line, you can use Gradle:

1.  Navigate to the `android` directory:
    ```bash
    cd android
    ```
2.  Make the Gradle wrapper executable (if it exists, otherwise use your system's gradle):
    ```bash
    chmod +x gradlew
    ```
3.  Build the debug APK:
    ```bash
    ./gradlew assembleDebug
    ```
    The APK will be generated at `android/app/build/outputs/apk/debug/app-debug.apk`.

To build a release APK:
```bash
./gradlew assembleRelease
```
The APK will be generated at `android/app/build/outputs/apk/release/app-release-unsigned.apk`. You will need to sign it manually before it can be installed on a device.
