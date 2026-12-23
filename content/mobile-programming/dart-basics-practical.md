---
id: dart-basics-practical
title: "Dart Programs: Variables, Arithmetic, If-Else, Loops and Switch"
subject: mobile-programming
unit: 1
type: practical
practical: 4
syllabus: [UITIV-008]
status: draft
sources:
  - "Dart documentation, Variables, Operators, Loops, Branches, Sound null safety (dart.dev/language)"
  - "Alessandro Biessek, Flutter for Beginners, Packt (syllabus reference book; chapter: verify)"
---

## Aim

To write and run Dart programs using variables, arithmetic operations, conditional statements, loops and switch-case statements.

## Before the lab

- **Tools:** the setup from [[flutter-setup-practical]]. Dart comes with Flutter. No phone or emulator is needed; these programs run in the terminal.
- **No setup yet?** Run the same programs at `dartpad.dev` in any browser, even on a phone.
- **Files to create,** in `C:\flutter_labs\dart_basics`: `variables.dart`, `arithmetic.dart`, `if_else.dart`, `loops.dart`, `switch_case.dart`.
- **Revise:** data types, operators, if-else and loops from any language you know (C, Java or Python).

## Steps

1. **Make a folder and open it in VS Code.**
   ```powershell
   mkdir C:\flutter_labs\dart_basics
   cd C:\flutter_labs\dart_basics
   code .
   ```
   Open **Terminal → New Terminal** and type `dart --version`.
   → **You should see:** `Dart SDK version: 3.x.x (stable)`.

2. **Variables.** ⭐
   Make `variables.dart`, type this, save, and run `dart variables.dart`.
   ```dart
   void main() {
     String name = 'Asha';
     int rollNo = 12;
     double marks = 78.5;
     bool isPresent = true;
     var city = 'Mumbai';
     final year = DateTime.now().year;
     const maxMarks = 100;
     String? phone;

     marks = 81.0;

     print('Name: $name, Roll no: $rollNo');
     print('Marks: $marks out of $maxMarks');
     print('Present: $isPresent, City: $city');
     print('Marks lost: ${maxMarks - marks}');
     print('Year: $year');
     print('Phone: ${phone ?? 'not given'}');
   }
   ```
   → **You should see:** 6 lines, from `Name: Asha, Roll no: 12` to `Phone: not given`.

    > [!explain]
    > - `String` text, `int` whole numbers, `double` decimal numbers, `bool` true or false.
    > - `var`: Dart finds the type itself; here it becomes `String`.
    > - `final`: set once, while the program runs. `const`: a fixed value known before it runs. Neither can change.
    > - `String?`: the `?` allows the variable to be **null** (empty). This is **null safety**: without `?`, Dart does not allow null.
    > - `$name` puts a variable inside text; `${maxMarks - marks}` is for a calculation.
    > - `phone ?? 'not given'`: if the left side is null, use the right side.

3. **Arithmetic operators.** ⭐
   Make `arithmetic.dart`, save, and run `dart arithmetic.dart`.
   ```dart
   void main() {
     int a = 17;
     int b = 5;

     print('a + b = ${a + b}');
     print('a - b = ${a - b}');
     print('a * b = ${a * b}');
     print('a / b = ${a / b}');
     print('a ~/ b = ${a ~/ b}');
     print('a % b = ${a % b}');

     a++;
     b += 10;
     print('After change: a = $a, b = $b');

     double average = (a + b) / 2;
     print('Average = ${average.toStringAsFixed(2)}');
   }
   ```
   → **You should see:** 8 lines. Compare `a / b = 3.4` with `a ~/ b = 3`.

    > [!explain]
    > - `/` always gives a `double`, even for two ints.
    > - `~/` divides and drops the decimal part; the answer is an `int`.
    > - `%` gives the remainder: 17 = 5 × 3 + 2, so 17 % 5 = 2.
    > - `a++` adds 1. `b += 10` is short for `b = b + 10`.
    > - `(a + b) / 2`: the bracket is calculated first: (18 + 15) ÷ 2 = 16.5.
    > - `toStringAsFixed(2)` shows exactly 2 digits after the point.

4. **If-else.** Make `if_else.dart`, save, and run `dart if_else.dart`.
   ```dart
   void main() {
     int marks = 68;

     if (marks < 0 || marks > 100) {
       print('Invalid marks');
     } else if (marks >= 75) {
       print('Result: Distinction');
     } else if (marks >= 60) {
       print('Result: First class');
     } else if (marks >= 40) {
       print('Result: Pass');
     } else {
       print('Result: Fail');
     }

     String type = marks % 2 == 0 ? 'even' : 'odd';
     print('$marks is an $type number');
   }
   ```
   → **You should see:** `Result: First class` and `68 is an even number`.

    > [!explain]
    > - Conditions are checked from top to bottom; only the **first true** block runs. 68 fails `>= 75` but passes `>= 60`, so the rest are skipped.
    > - `||` means OR. Wrong marks are caught first.
    > - `condition ? a : b` is a short if-else: `a` if true, `b` if false.

5. **Loops.** ⭐
   Make `loops.dart`, save, and run `dart loops.dart`.
   ```dart
   void main() {
     print('for loop: table of 5');
     for (int i = 1; i <= 5; i++) {
       print('5 x $i = ${5 * i}');
     }

     print('while loop: countdown');
     int count = 3;
     while (count > 0) {
       print(count);
       count--;
     }

     print('do-while loop: runs at least once');
     int n = 10;
     do {
       print('n = $n');
       n++;
     } while (n < 5);

     print('for-in loop: a list');
     List<String> subjects = ['Flutter', 'Python', 'DBMS'];
     for (String s in subjects) {
       print(s);
     }

     print('break and continue');
     for (int i = 1; i <= 10; i++) {
       if (i == 3) continue;
       if (i == 6) break;
       print(i);
     }
   }
   ```
   → **You should see:** the table of 5, then 3 2 1, then `n = 10` once, three subjects, and at the end 1 2 4 5.

    > [!explain]
    > - `for`: start at 1, repeat while `i <= 5`, add 1 after each round.
    > - `while`: the condition is checked **before** each round. Without `count--` it never stops.
    > - `do-while`: checked **after** the round, so the body runs once even though 10 < 5 is false.
    > - `for-in`: takes each value of the list, one by one.
    > - `continue` skips only this round (3 is missing). `break` ends the whole loop (nothing from 6 on).

6. **Switch-case.** ⭐
   Make `switch_case.dart`, save, and run `dart switch_case.dart`.
   ```dart
   void main() {
     int day = 3;

     switch (day) {
       case 1:
         print('Monday');
       case 2:
         print('Tuesday');
       case 3:
         print('Wednesday');
       case 6 || 7:
         print('Weekend');
       default:
         print('Another day');
     }

     int a = 20;
     int b = 4;
     String op = '*';

     String answer = switch (op) {
       '+' => '${a + b}',
       '-' => '${a - b}',
       '*' => '${a * b}',
       '/' => b == 0 ? 'Cannot divide by zero' : '${a / b}',
       _ => 'Unknown operator',
     };

     print('$a $op $b = $answer');
   }
   ```
   → **You should see:** `Wednesday` and `20 * 4 = 80`.

    > [!explain]
    > - The first `switch` is a **statement**: it runs the matching case. From Dart 3, `break` is not needed after a case that has code.
    > - `case 6 || 7`: one case for two values. `default` runs when nothing matches.
    > - The second is a **switch expression**: it gives back a value, stored in `answer`. `=>` means "gives".
    > - `_` means "anything else". `b == 0` is checked first, so we never divide by zero.

7. **Verify with other values.** Guess the answer first, then change, save and run: in `if_else.dart` set `marks = 35`; in `switch_case.dart` set `b = 0` and `op = '/'`.
   → **You should see:** `Result: Fail` and `35 is an odd number`; and `20 / 0 = Cannot divide by zero` as the last line of the second program.

## Output

The year is the current year on your PC.

```output
> dart variables.dart
Name: Asha, Roll no: 12
Marks: 81.0 out of 100
Present: true, City: Mumbai
Marks lost: 19.0
Year: 2026
Phone: not given

> dart arithmetic.dart
a + b = 22
a - b = 12
a * b = 85
a / b = 3.4
a ~/ b = 3
a % b = 2
After change: a = 18, b = 15
Average = 16.50

> dart if_else.dart
Result: First class
68 is an even number

> dart loops.dart
for loop: table of 5
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
while loop: countdown
3
2
1
do-while loop: runs at least once
n = 10
for-in loop: a list
Flutter
Python
DBMS
break and continue
1
2
4
5

> dart switch_case.dart
Wednesday
20 * 4 = 80
```

<!-- For Prathamesh: all five programs and every error message below were run on Dart 3.14.3 (Dec 2026). -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `Expected ';' after this.` | Semicolon missing | Add `;` where the `^` mark points |
| `A value of type 'double' can't be assigned to a variable of type 'int'.` | `int a = 7 / 2;` but `/` gives a double | `double a = 7 / 2;` or `int a = 7 ~/ 2;` |
| `A value of type 'String' can't be assigned to a variable of type 'int'.` | The number is inside quotes | Remove the quotes: `int marks = 68;` |
| `Non-nullable variable 'marks' must be assigned before it can be used.` | Null safety: the variable has no value yet | `int marks = 0;` |
| `Property 'length' cannot be accessed on 'String?' because it is potentially null.` | The variable may be null | `phone?.length`, or give a default with `??` |
| `Can't assign to the final variable 'year'.` | A `final` or `const` value cannot change | Use `var` or `int` if it must change |
| `Method not found: 'Print'.` | Dart is case-sensitive | Write `print` in small letters |
| `IntegerDivisionByZeroException` | `~/` or `%` with 0 on the right (with `/`, Dart prints `Infinity`) | Check `if (b != 0)` first |
| `The type 'String' is not exhaustively matched by the switch cases` | A switch expression must cover every value | Add `_ => 'Unknown operator',` |
| `Error when reading 'loops.dart'` | Wrong folder or file name | `cd` to the folder, then `dir` to see the names |
| The program never stops | The loop condition is always true | Press **Ctrl+C** and correct the loop |
