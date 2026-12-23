---
id: flutter-hello-world-practical
title: Basic Flutter Apps, including Hello World
subject: mobile-programming
unit: 1
type: practical
practical: 2
syllabus: [UITIV-008]
status: draft
sources:
  - "Flutter documentation, Create a new Flutter app and Hot reload (docs.flutter.dev)"
  - "Flutter blog, What's new in Flutter 3.50 (flutter.dev/blog/whats-new-in-flutter-3-50), for the material_ui package"
  - "Eric Windmill, Flutter in Action, Manning (syllabus reference book; chapter: verify)"
---

## Aim

To create, run and modify basic Flutter applications in Dart: a Hello World app and a Student Card app.

## Before the lab

- **Tools:** the setup from [[flutter-setup-practical]]; `flutter doctor` shows `[√]` for Flutter and at least one device.
- **Internet:** needed the first time, because Flutter downloads packages.
- **Files to create:** project `C:\flutter_labs\hello_app`; in it, `lib\main.dart` (made by Flutter, we replace its code) and `lib\student_card.dart` (new).
- **Revise:** functions and `main()`. In Flutter everything on the screen is a **widget**: a text, a button, even the whole page.

> [!warning] Old and new import line
> From Flutter 3.50 the Material widgets come from the package `material_ui`. Older books and videos write `import 'package:flutter/material.dart';`. It still works in 3.50 but is marked deprecated. If your PC has a Flutter **older than 3.50**, use that old line; the rest of the code stays the same.

## Steps

1. **Create the project.** ⭐
   ```powershell
   mkdir C:\flutter_labs
   cd C:\flutter_labs
   flutter create --empty hello_app
   ```
   → **You should see:** `All done!` near the end, then the commands to run the app.

    > [!explain]
    > - `flutter create` makes a complete project folder.
    > - `--empty` gives a very small starting program instead of the long counter example.
    > - Project names use small letters, digits and underscores only.

2. **Open the project in VS Code.**
   ```powershell
   cd hello_app
   code .
   ```
   → **You should see:** the project files on the left. If asked, click **Yes, I trust the authors**.

    > [!explain]
    > - The dot means "this folder". Open `hello_app` itself, not the folder above it.
    > - `lib\main.dart`: your code; the app starts here.
    > - `pubspec.yaml`: the project name and its list of packages.
    > - `android`: files needed to build the Android app.

3. **Write the Hello World program.** ⭐
   Delete everything in `lib\main.dart`, type this, and save with **Ctrl+S**.
   ```dart
   import 'package:material_ui/material_ui.dart';

   void main() {
     runApp(const HelloApp());
   }

   class HelloApp extends StatelessWidget {
     const HelloApp({super.key});

     @override
     Widget build(BuildContext context) {
       return MaterialApp(
         home: Scaffold(
           appBar: AppBar(title: const Text('My First App')),
           body: const Center(
             child: Text('Hello World!', style: TextStyle(fontSize: 32)),
           ),
         ),
       );
     }
   }
   ```
   → **You should see:** no red lines under the code.

    > [!explain]
    > - `import …`: brings in ready-made widgets such as Text, AppBar and Scaffold.
    > - `runApp(const HelloApp());`: starts the app and puts HelloApp on the screen.
    > - `StatelessWidget`: a part of the screen that does not change by itself.
    > - `build()`: returns what must be drawn on the screen.
    > - `MaterialApp`: the outer cover of the app; `home` is its first screen.
    > - `Scaffold`: an empty page layout with places for a bar and a body.
    > - `Center`: puts its child in the middle. `fontSize: 32` sets the text size.

4. **Run the app.** ⭐
   Start the emulator or connect the phone. In VS Code open **Terminal → New Terminal**:
   ```powershell
   flutter run
   ```
   → **You should see:** the bar **My First App** and **Hello World!** in the middle of the page. The terminal shows `Flutter run key commands.`

    > [!explain]
    > - `flutter run` builds the app, installs it and starts it. The first Android build takes several minutes; later ones are fast.
    > - If a list of devices appears, type the number of yours. For Chrome: `flutter run -d chrome`.

5. **Try hot reload.** ⭐
   Keep the app running. Change `'Hello World!'` to `'Hello, Flutter!'` and save. Click in the terminal and press small `r`.
   → **You should see:** the new text on the device in a second or two, and a line starting with `Reloaded`. Change it back and press `r` again.

    > [!explain]
    > - **Hot reload** puts the changed code into the running app without building it again.
    > - Capital `R` is **hot restart**: it starts the app again from `main()`.

6. **Stop the app.** Press `q` in the terminal.
   → **You should see:** `Application finished.`

7. **Write the second app.** Right-click `lib` → **New File** → `student_card.dart`. Use your own name and roll number.
   ```dart
   import 'package:material_ui/material_ui.dart';

   void main() {
     runApp(const StudentCardApp());
   }

   class StudentCardApp extends StatelessWidget {
     const StudentCardApp({super.key});

     @override
     Widget build(BuildContext context) {
       const String name = 'Asha Patil';
       const int rollNo = 12;
       const String course = 'SY BSc IT';

       return MaterialApp(
         home: Scaffold(
           appBar: AppBar(
             title: const Text('Student Card'),
             backgroundColor: Colors.indigo,
             foregroundColor: Colors.white,
           ),
           body: const Center(
             child: Column(
               mainAxisAlignment: MainAxisAlignment.center,
               children: [
                 Icon(Icons.account_circle, size: 100, color: Colors.indigo),
                 SizedBox(height: 16),
                 Text(
                   name,
                   style: TextStyle(fontSize: 28, fontWeight: FontWeight.bold),
                 ),
                 Text('Roll no: $rollNo', style: TextStyle(fontSize: 20)),
                 Text(course, style: TextStyle(fontSize: 20)),
               ],
             ),
           ),
         ),
       );
     }
   }
   ```
   → **You should see:** no red lines under the code.

    > [!explain]
    > - `const String name = 'Asha Patil';`: an ordinary Dart variable, shown later by `Text(name)` without quotes.
    > - `backgroundColor` and `foregroundColor`: colour of the bar, and of the text on it.
    > - `Column`: places its `children` one below the other. `children` takes a list, so it can hold many widgets.
    > - `MainAxisAlignment.center`: keeps them in the middle from top to bottom.
    > - `SizedBox(height: 16)`: an empty gap.
    > - `'Roll no: $rollNo'`: `$` puts the value of the variable inside the text.

8. **Run the second app and verify.**
   ```powershell
   flutter run -t lib/student_card.dart
   ```
   → **You should see:** a blue bar **Student Card**, a person icon, and your name, roll number and course. Press `q` to stop.

    > [!explain]
    > - `-t` means **target**, the file to start from. Without it Flutter always runs `lib/main.dart`.

## Output

![Two app screens. Left: the bar My First App with Hello World in the middle. Right: a blue bar Student Card with a person icon, the name Asha Patil, roll number 12 and SY BSc IT.](../assets/img/mobile-programming/flutter-hello-world-practical.png)

On a phone, the status bar (time and battery) also appears at the top. The red DEBUG ribbon is normal; [[flutter-materialapp-practical]] removes it.

<!-- For Prathamesh: both apps run on Flutter 3.50.3 in DartPad, which is where the screenshots come from. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `"HelloApp" is not a valid Dart package name.` | Capital letters, spaces or hyphens in the project name | Use `hello_app` |
| `Error: No pubspec.yaml file found.` | The terminal is not inside the project | `cd C:\flutter_labs\hello_app`, then run again |
| `Couldn't resolve the package 'material_ui'` or `Target of URI doesn't exist` | Package not downloaded, or Flutter older than 3.50 | Run `flutter pub add material_ui`; on an older Flutter use the old import line |
| `Expected ';' after this.` or `Expected ',' before this.` | A semicolon, comma or bracket is missing | Check the line in the message and the line above it |
| `No supported devices connected.` | Emulator not running or phone not connected | Start it and run `flutter devices`, or use `flutter run -d chrome` |
| The change does not appear | File not saved, or the change is in `main()` | Save, then press capital `R` |
| The first build stops with a download error | Internet dropped, or the network blocks it | Run `flutter run` again, or use a mobile hotspot once |
