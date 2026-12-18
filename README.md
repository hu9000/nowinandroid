# Running Now in Android locally with Android Studio

This guide explains how to build and run the app on your machine using Android Studio.

## Prerequisites

- **Android Studio**: the latest stable version from
  [developer.android.com/studio](https://developer.android.com/studio). The project uses Android
  Gradle Plugin 9.x, Gradle 9.x and Kotlin 2.3, which older Android Studio versions don't support.
- **JDK 17 or newer**: the JetBrains Runtime bundled with Android Studio works.
- **Android SDK**: the project compiles against **API 37**. Install it from
  **Settings → Languages & Frameworks → Android SDK** if it isn't installed yet.
- A device or emulator running **API 24 (Android 7.0) or newer**.

## 1. Open the project

1. Clone the repository:
   ```bash
   git clone https://github.com/hu9000/nowinandroid.git
   ```
2. In Android Studio, choose **File → Open** and select the root `nowinandroid` folder (not `app/`).
3. Wait for the Gradle sync to finish. The first sync downloads many dependencies and can take
   several minutes.

If Android Studio doesn't create `local.properties` for you, create it in the project root and set
your SDK path in it:

```properties
sdk.dir=/path/to/Android/Sdk
```

## 2. Check the Gradle JDK

Open **Settings → Build, Execution, Deployment → Build Tools → Gradle** and set **Gradle JDK** to
the embedded JetBrains Runtime or another JDK, version 17 or newer.

## 3. Select the build variant

Open **View → Tool Windows → Build Variants** and set the `:app` module to **`demoDebug`**.

| Flavor | Description |
|--------|-------------|
| `demo` | Uses static local data. Works offline. **Use this one.** |
| `prod` | Makes network calls to a backend that is not publicly available. |

## 4. Select the run configuration

In the toolbar's run configuration dropdown, select **`app`**.

Other configurations, such as `app-nia-catalog` (a UI component catalog) and the benchmark
configurations, aren't the main app.

## 5. Set up a device

**Emulator**

1. Open **Device Manager → Create Virtual Device**.
2. Pick a phone (for example, a Pixel) and a system image (API 34 or newer is recommended).
3. On Linux, hardware acceleration needs KVM. Check that `/dev/kvm` exists and that your user is in
   the `kvm` group.

**Physical device**

1. Turn on **Developer options** and **USB debugging** on the phone.
2. Connect the phone over USB and accept the debugging prompt.
3. Check that `adb devices` lists the phone.

## 6. Run

Press **Run ▶** (`Shift+F10`). Android Studio builds the app and installs it on the selected device.

## macOS

On a Mac, everything you need (JDK, Android SDK and emulator) comes with Android Studio.

1. **Install Android Studio.** Download the build for your chip (Apple Silicon or Intel) from
   [developer.android.com/studio](https://developer.android.com/studio), or run
   `brew install --cask android-studio`.
2. **Run the setup wizard.** On first launch, choose the **Standard** setup. It installs the
   Android SDK in `~/Library/Android/sdk` along with the emulator.
3. **Install API 37.** Go to **Android Studio → Settings → Languages & Frameworks → Android SDK**
   and check **Android API 37** under **SDK Platforms**.
4. **Open the project and run it.** Follow steps 1–6 above. The menu paths are the same, but
   **Settings** is under the **Android Studio** menu (`⌘,`).
5. **Create an emulator.** Open **Device Manager → Create Virtual Device**, pick a phone and a
   system image:
    - **Apple Silicon (M1/M2/M3/M4):** use an **arm64-v8a** image. x86_64 images won't run.
    - **Intel Mac:** use an **x86_64** image.

   You don't need to set up acceleration: the emulator uses macOS's built-in Hypervisor
   framework. The KVM steps above apply only to Linux.

If you build from the terminal, run `./gradlew` from the project root. If you need to create
`local.properties` yourself, set `sdk.dir=/Users/<you>/Library/Android/sdk` in it.

## Command-line alternative

```bash
./gradlew assembleDemoDebug   # build the APK
./gradlew installDemoDebug    # install it on a connected device or emulator
```

Other useful commands:

```bash
./gradlew demoDebugTest              # run local unit tests
./gradlew verifyRoborazziDemoDebug   # run local screenshot tests
./gradlew spotlessApply              # fix formatting
```

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `SDK location not found` | Create `local.properties` with `sdk.dir=...` (see step 1). |
| "Android Gradle Plugin version is not supported" | Update Android Studio to the latest stable version. |
| Gradle sync runs out of memory | Increase the IDE heap in **Help → Change Memory Settings**, or set `org.gradle.jvmargs` in `~/.gradle/gradle.properties`. |
| Strange sync or indexing errors | Use **File → Invalidate Caches → Restart**. |
| Emulator is very slow or won't start (Linux) | Check that KVM is set up and that your user has access to `/dev/kvm`. |
