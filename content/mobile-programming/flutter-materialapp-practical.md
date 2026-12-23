---
id: flutter-materialapp-practical
title: Customising MaterialApp Properties
subject: mobile-programming
unit: 1
type: practical
practical: 3
syllabus: [UITIV-008]
status: draft
sources:
  - "Flutter API documentation, MaterialApp, ThemeData, ColorScheme.fromSeed (api.flutter.dev)"
  - "Flutter documentation, Use themes to share colors and font styles (docs.flutter.dev)"
  - "Alessandro Biessek, Flutter for Beginners, Packt (syllabus reference book; chapter: verify)"
---

## Aim

To understand the main properties of the `MaterialApp` widget and use them to customise the title, colours, text styles and light or dark theme of a Flutter app.

## Before the lab

- **Tools:** same as [[flutter-hello-world-practical]].
- **Files to create:** project `C:\flutter_labs\theme_app`; we replace the code in `lib\main.dart`.
- **Revise:** `runApp`, `MaterialApp`, `Scaffold`, `AppBar` and hot reload. On a Flutter older than 3.50, use the old import line given in practical 2.

`MaterialApp` is the outer cover of the app: a colour or text style set here applies to every page.

| Property | What it does |
|---|---|
| `home` | The first screen of the app |
| `title` | The app name that the phone or browser shows |
| `debugShowCheckedModeBanner` | Shows or hides the red DEBUG ribbon |
| `theme` | Colours and text styles for light mode |
| `darkTheme` | Colours and text styles for dark mode |
| `themeMode` | Light, dark, or the phone's own setting |

## Steps

1. **Create and open the project.**
   ```powershell
   cd C:\flutter_labs
   flutter create --empty theme_app
   cd theme_app
   code .
   ```
   → **You should see:** a new VS Code window with the `theme_app` files.

2. **Write the starting program.** Delete everything in `lib\main.dart`, type this and save.
   ```dart
   import 'package:material_ui/material_ui.dart';

   void main() {
     runApp(const ThemeApp());
   }

   class ThemeApp extends StatelessWidget {
     const ThemeApp({super.key});

     @override
     Widget build(BuildContext context) {
       return MaterialApp(
         home: const HomePage(),
       );
     }
   }

   class HomePage extends StatelessWidget {
     const HomePage({super.key});

     @override
     Widget build(BuildContext context) {
       return Scaffold(
         appBar: AppBar(title: const Text('College Fest')),
         body: Center(
           child: Column(
             mainAxisAlignment: MainAxisAlignment.center,
             children: [
               Text(
                 'Welcome!',
                 style: Theme.of(context).textTheme.headlineMedium,
               ),
               const SizedBox(height: 16),
               const Text('Registration is open for all SY students.'),
               const SizedBox(height: 16),
               FilledButton(
                 onPressed: () {
                   ScaffoldMessenger.of(context).showSnackBar(
                     const SnackBar(content: Text('You are registered')),
                   );
                 },
                 child: const Text('Register'),
               ),
             ],
           ),
         ),
       );
     }
   }
   ```
   → **You should see:** no red lines under the code.

    > [!explain]
    > - `ThemeApp` holds the settings of the whole app; `HomePage` is one page.
    > - `Theme.of(context).textTheme.headlineMedium`: takes the text style from the theme of MaterialApp, so it changes when the theme changes.
    > - `onPressed: () { … }`: this code runs when the button is tapped.
    > - `SnackBar`: a short message at the bottom of the page.

3. **Run it and keep it running.**
   ```powershell
   flutter run
   ```
   → **You should see:** the page **College Fest** with a purple button and the DEBUG ribbon. Tap **Register**: **You are registered** appears at the bottom.

    > [!explain]
    > - Purple is Flutter's default colour, because no theme is set yet.
    > - In steps 4–7 change only the `MaterialApp( … )` part. After each step, save and press `r`.

4. **Set the title and remove the ribbon.** ⭐
   Type these two lines just above `home:`
   ```dart
   title: 'College Fest App',
   debugShowCheckedModeBanner: false,
   ```
   → **You should see:** the DEBUG ribbon is gone. The bar still says **College Fest**.

    > [!explain]
    > - `title` is the name of the **app**, not of the page. The text on the bar comes from `AppBar`.
    > - In Chrome, `title` appears on the browser tab; some Android phones show it in the recent apps list.

5. **Set the app colour.** ⭐
   Type this below `debugShowCheckedModeBanner` and above `home:`
   ```dart
   theme: ThemeData(
     colorScheme: ColorScheme.fromSeed(seedColor: Colors.teal),
   ),
   ```
   → **You should see:** the button turns dark teal and the page gets a very light green shade.

    > [!explain]
    > - `ThemeData` holds all the colours and text styles of the app.
    > - `ColorScheme.fromSeed` makes a full set of matching colours from one **seed** colour.

6. **Style the bar and the text.** Inside `ThemeData( … )`, below the `colorScheme` line:
   ```dart
   appBarTheme: const AppBarTheme(
     backgroundColor: Colors.teal,
     foregroundColor: Colors.white,
     centerTitle: true,
   ),
   textTheme: const TextTheme(
     headlineMedium: TextStyle(fontSize: 34, fontWeight: FontWeight.bold),
     bodyMedium: TextStyle(fontSize: 18),
   ),
   ```
   → **You should see:** a teal bar with a white title in the centre, a big bold **Welcome!**, and larger normal text.

    > [!explain]
    > - `appBarTheme`: the style of the bar on every page.
    > - `headlineMedium`: used by **Welcome!**, which asks for this style.
    > - `bodyMedium`: used by page text that has no style of its own.

7. **Add a dark theme.** ⭐
   Type this below the closing `),` of `theme` and above `home:`
   ```dart
   darkTheme: ThemeData(
     colorScheme: ColorScheme.fromSeed(
       seedColor: Colors.teal,
       brightness: Brightness.dark,
     ),
   ),
   themeMode: ThemeMode.dark,
   ```
   → **You should see:** a dark page with light text and a light teal button. Now change `ThemeMode.dark` to `ThemeMode.light`, save and press `r`: the light page comes back.

    > [!explain]
    > - `Brightness.dark` makes dark backgrounds with light text.
    > - `themeMode`: `dark` always uses `darkTheme`, `light` always uses `theme`, `system` follows the phone's setting.
    > - The bar is no longer teal and the text is smaller in dark mode, because `appBarTheme` and `textTheme` were set only in `theme`.

8. **Verify it worked.** The `ThemeApp` class should now match this; `HomePage` has not changed. Press `q` to stop.
   ```dart
   class ThemeApp extends StatelessWidget {
     const ThemeApp({super.key});

     @override
     Widget build(BuildContext context) {
       return MaterialApp(
         title: 'College Fest App',
         debugShowCheckedModeBanner: false,
         theme: ThemeData(
           colorScheme: ColorScheme.fromSeed(seedColor: Colors.teal),
           appBarTheme: const AppBarTheme(
             backgroundColor: Colors.teal,
             foregroundColor: Colors.white,
             centerTitle: true,
           ),
           textTheme: const TextTheme(
             headlineMedium: TextStyle(fontSize: 34, fontWeight: FontWeight.bold),
             bodyMedium: TextStyle(fontSize: 18),
           ),
         ),
         darkTheme: ThemeData(
           colorScheme: ColorScheme.fromSeed(
             seedColor: Colors.teal,
             brightness: Brightness.dark,
           ),
         ),
         themeMode: ThemeMode.light,
         home: const HomePage(),
       );
     }
   }
   ```
   → **You should see:** the same light page as at the end of step 7, with no ribbon.

## Output

![Three screens of the College Fest app. First: default purple button, DEBUG ribbon and the message You are registered. Second: light theme with a teal bar and centred title. Third: dark theme with light text.](../assets/img/mobile-programming/flutter-materialapp-practical.png)

<!-- For Prathamesh: the starting, light and dark versions run on Flutter 3.50.3 in DartPad; screenshots are from there. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `Cannot invoke a non-'const' constructor where a const expression is expected.` | `const` written before `MaterialApp`, but `ThemeData` is not constant | Write `return MaterialApp(` without `const` |
| `No named parameter with the name 'colourScheme'.` | British spelling | Flutter uses American spelling: `colorScheme`, `centerTitle` |
| `Expected ',' before this.` | Comma missing after a property | Put a comma after every property |
| The dark theme does not appear | `themeMode` is still `light`, or `darkTheme` is inside `theme` | Set `ThemeMode.dark`; keep `darkTheme:` at the same level as `theme:` |
| The bar colour does not change | `appBarTheme` is outside `ThemeData`, or dark mode is on | Move it inside `theme: ThemeData( … )`; set `ThemeMode.light` |
| Changing `title` does not change the bar | `title` is the app name | Change the `Text` inside `AppBar` |
