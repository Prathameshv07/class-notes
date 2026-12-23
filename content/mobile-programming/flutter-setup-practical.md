---
id: flutter-setup-practical
title: Installing and Configuring the Flutter SDK
subject: mobile-programming
unit: 1
type: practical
practical: 1
syllabus: [UITIV-008]
status: draft
sources:
  - "Flutter documentation, Install Flutter with VS Code (docs.flutter.dev/install/with-vs-code)"
  - "Flutter documentation, Set up Android development (docs.flutter.dev/platform-integration/android/setup)"
  - "Flutter documentation, Installation troubleshooting (docs.flutter.dev/install/troubleshoot)"
---

## Aim

To install and configure the Flutter SDK with VS Code and an Android device, and to verify the setup using the `flutter doctor` command.

## Before the lab

- **Computer:** Windows 10 or 11 (64-bit), 8 GB RAM or more, about 20 GB free space, good internet. The downloads are large, so start them early.
- **Download (all free):** Git for Windows (`git-scm.com/downloads/win`), Visual Studio Code (`code.visualstudio.com`), Android Studio (`developer.android.com/studio`) and Google Chrome.
- **Phone (optional):** Android 7.0 or newer, with a USB data cable. On a PC with 8 GB RAM, a phone is faster than the emulator.
- **Files to create:** none.
- **Revise:** what an SDK is, how to open a terminal, and what the PATH variable does (it tells Windows where to find commands).

## Steps

1. **Install Git.** Run the installer with the default options. Open a new PowerShell window and check:
   ```powershell
   git --version
   ```
   → **You should see:** `git version 2.` followed by more numbers.

    > [!explain]
    > - Flutter uses Git to download and update itself, so Git comes first.

2. **Install VS Code.** Keep the option **Add to PATH** ticked.
   → **You should see:** VS Code opens with a Welcome page.

3. **Add the Flutter extension.** In VS Code press **Ctrl+Shift+X**, search for `Flutter`, and install the one by Dart Code.
   → **You should see:** both **Flutter** and **Dart** in the installed list. Dart is added by itself.

4. **Download the Flutter SDK.** Make an empty folder `C:\src`. Then in VS Code:
   - Press **Ctrl+Shift+P**, type `flutter`, choose **Flutter: New Project**.
   - Click **Download SDK**, select `C:\src`, click **Clone Flutter** and wait a few minutes.
   - Click **Add SDK to PATH**.
   - If VS Code now asks for a project template, press **Esc**. The first project comes in practical 2.

   → **You should see:** `The Flutter SDK was added to your PATH`.

    > [!explain]
    > - **Why `C:\src`:** Flutter must write files in its own folder. Windows protects `C:\Program Files`, so never install it there.
    > - **PATH:** after this, the `flutter` command works in every terminal.

5. **Check that Flutter works.** ⭐
   Close VS Code and all terminals so they read the new PATH. In a new PowerShell window:
   ```powershell
   flutter --version
   ```
   → **You should see:** `Flutter 3.x.x • channel stable` and, a few lines below, the Dart version. The first run is slow because Flutter downloads some tools.

    > [!explain]
    > - Dart comes inside the Flutter SDK. It is never installed separately.
    > - **channel stable** is the tested version meant for normal use.

6. **Run Flutter Doctor for the first time.** ⭐
   ```powershell
   flutter doctor
   ```
   → **You should see:** a checklist. The **Android toolchain** line is not ready yet; this is normal.

    > [!explain]
    > - `flutter doctor` checks every tool Flutter needs and says what is missing.
    > - `[√]` ready, `[!]` partly ready, `[X]` missing.

7. **Install Android Studio and the Android SDK.**
   - Run the installer, open Android Studio, choose the **Standard** setup.
   - On the Welcome screen: **More Actions → SDK Manager**.
   - **SDK Platforms** tab: tick API Level **36**.
   - **SDK Tools** tab: tick **Android SDK Build-Tools**, **Android SDK Command-line Tools**, **Android Emulator**, **Android SDK Platform-Tools**, **CMake** and **NDK (Side by side)**.
   - Click **Apply**, **OK**, and **Finish** at the end.

   → **You should see:** the status **Installed** beside each ticked item.

    > [!explain]
    > - We write code in VS Code; Android Studio is needed only for the Android SDK and the emulator.
    > - **API Level 36** is the Android version that Flutter 3.50 builds with. A later Flutter may ask for a higher one; `flutter doctor` will say so.

8. **Accept the Android licences.** ⭐
   In a new PowerShell window, type `y` and Enter for each licence:
   ```powershell
   flutter doctor --android-licenses
   ```
   → **You should see:** `All SDK package licenses accepted.`

9. **Set up one device.**

    | Device | What to do |
    |---|---|
    | **Phone** | **Settings → About phone**, tap **Build number** seven times. In **Developer options** turn on **USB debugging**. Connect by USB and tap **Allow**. |
    | **Emulator** | Android Studio: **More Actions → Virtual Device Manager → +**. Choose **Phone**, a model, a system image, **Finish**. Click the **Run** icon. |
    | **Chrome** | Nothing to set up. Use it on a slow PC. |

   → **You should see:** a permission message on the phone, or a phone window on the PC (the first start takes a few minutes).

    > [!explain]
    > - Tapping **Build number** seven times unlocks the hidden Developer options.
    > - **USB debugging** lets the PC install and run your app on the phone.

10. **Check that Flutter sees the device.**
    ```powershell
    flutter devices
    ```
    → **You should see:** your phone or emulator with the word `android`, and also `Chrome (web)`.

11. **Verify it worked.** ⭐
    ```powershell
    flutter doctor
    ```
    → **You should see:** `[√]` beside **Flutter**, **Android toolchain**, **Chrome** and **Connected device**.

    > [!explain]
    > - *Visual Studio* may still show `[X]`. It is not VS Code; it is needed only for Windows desktop apps. Ignore it.

## Output

Sample output; your version numbers will be different.

```output
Doctor summary (to see all details, run flutter doctor -v):
[√] Flutter (Channel stable, 3.50.3, on Microsoft Windows ..., locale en-IN)
[√] Windows Version (11 Home 64-bit, 24H2, 2009)
[√] Android toolchain - develop for Android devices (Android SDK version 36.1.0)
[√] Chrome - develop for the web
[X] Visual Studio - develop Windows apps
    X Visual Studio not installed; this is necessary to develop Windows apps.
[√] Connected device (3 available)
[√] Network resources

! Doctor found issues in 1 category.
```

<!-- For Prathamesh: steps follow the official Flutter docs, checked Dec 2026 (Flutter 3.50). Not run on a
     Windows PC. Try once on a lab PC and replace the sample output with the real one before marking reviewed. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `'flutter' is not recognized as an internal or external command` | Flutter is not in PATH, or the terminal is old | Reopen all terminals. If it still fails, add `C:\src\flutter\bin` to **Path** under **Edit environment variables for your account** |
| `cmdline-tools component is missing` | One Android tool is not installed | Step 7: tick **Android SDK Command-line Tools**, click **Apply** |
| `Android license status unknown.` | Licences not accepted | Install the command-line tools, then do step 8 |
| `Unable to locate Android SDK.` | Android Studio never opened, or the SDK is in another folder | Open it once and finish the setup, or run `flutter config --android-sdk "D:\Android\Sdk"` with your folder |
| `The Flutter SDK is installed in a protected folder and may not function correctly.` | Flutter is in `C:\Program Files` | Move the `flutter` folder to `C:\src` and correct PATH |
| Phone missing in `flutter devices` | Charge-only cable, USB debugging off, or driver missing | Use a data cable, choose **File transfer**, turn USB debugging off and on, install the phone maker's USB driver |
| Emulator does not start or is very slow | Virtualisation off in BIOS, or low RAM | Turn on **Intel VT-x** or **AMD SVM** in the BIOS, or use a phone or Chrome |
