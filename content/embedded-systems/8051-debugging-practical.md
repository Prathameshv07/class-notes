---
id: 8051-debugging-practical
title: Debugging and Testing 8051 Programs in Keil
subject: embedded-systems
unit: 1
type: practical
practical: 3
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Arm Keil, µVision User's Guide: debugging, breakpoints, Watch and Memory windows, Performance Analyzer (keil.com)"
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 7 (verify)"
---

## Aim

To debug and test an 8051 program in Keil µVision using breakpoints, single-stepping and the Watch window, by finding and fixing an overflow bug in a program that averages five students' marks, and to measure a software delay with the simulator's stopwatch.

## Before the lab

- **Tool:** **Keil µVision 5** (C51) and its simulator only. No Proteus or board.
- **Revise:** [[8051-programming-environment-practical]], data-type ranges in [[8051-c-data-types]] (`unsigned char` 0–255, `unsigned int` 0–65535), debugging in [[compiling-linking-debugging]], and hex from [[binary-octal-hex-conversion]].
- **On paper first:** the total and average of 85, 90, 78, 92 and 88. You will compare the program's answer with yours.
- **Debug keys:** **F9** breakpoint (red dot) · **F5** run to breakpoint · **F11** step one line · **F10** step over a function · **Ctrl+F5** start/stop debugging.

## Steps

1. ==**Create project `marks_debug` with the buggy program**== (practical 1 Steps 1–5) and press **F7**.
   ```c
   #include <reg51.h>

   unsigned char marks[5] = {85, 90, 78, 92, 88};

   void main(void)
   {
       unsigned char sum = 0;       // BUG: 8 bits hold only 0 to 255
       unsigned char i, avg;
       for (i = 0; i < 5; i++)
           sum = sum + marks[i];    // total should be 433
       avg = sum / 5;               // average should be 86
       P1 = avg;
       while (1);
   }
   ```
   → **You should see:** `0 Error(s), 0 Warning(s)`. The bug does not stop the build.
2. ==**Start debugging**== with **Ctrl+F5**.
   → **You should see:** the debug layout and a yellow arrow at the start of `main`.
3. ==**Watch the variables.**== Right-click `sum` → **Add 'sum' to … Watch 1**; do the same for `i` and `avg`. ⭐
   → **You should see:** sum, i and avg listed in Watch 1.
4. ==**Set a breakpoint**== on `avg = sum / 5;` (click the grey margin, or **F9**). ⭐
   → **You should see:** a red dot on that line.
5. ==**Run to the breakpoint**== with **F5**.
   → **You should see:** the program stop at the red dot with **sum = 0xB1 (177)**, not 433.
6. ==**Find where it breaks: single-step.**== **Debug → Reset CPU**, then press **F11** through the loop, watching `sum`. ⭐
   → **You should see:** sum go 85, 175, 253, then **89**: the overflow happens when 92 is added.
7. ==**Fix the cause.**== End the session (Ctrl+F5), change the declaration to `unsigned int sum = 0;` and build (**F7**).
   → **You should see:** `0 Error(s), 0 Warning(s)`.
8. ==**Re-test.**== Ctrl+F5, then F5 to the breakpoint, then one **F10**.
   → **You should see:** **sum = 433 (0x01B1)**, then **avg = 86 (0x56)**.
9. ==**Part B: add a delay to time.**== Put practical 2's `delay_ms` above `main`, and this line just before `while (1);`. Set breakpoints on it and on `while (1);`.
   ```c
   delay_ms(1);
   ```
   → **You should see:** two red dots.
10. ==**Measure with the sec counter.**== F5 to the first breakpoint, note **sec**; F5 again, note **sec**. ⭐
    → **You should see:** two times; the difference is the time of `delay_ms(1)`. Record it.

## Verify it worked

- The fixed program shows **sum = 433** and **avg = 86** (P1 = 0x56), matching your paper calculation.
- Part B gives a measured time for `delay_ms(1)`, written in your journal.

## Output

```output
                     Program 1 (bug)          Program 2 (fixed)
Watch: sum           177  (0xB1)              433  (0x01B1)
Watch: avg           35   (0x23)              86   (0x56)
Port 1 (P1)          0x23                     0x56

Stepping sum in Program 1:  85 -> 175 -> 253 -> 89 -> 177
Part B: delay_ms(1) = (second sec) - (first sec) = ______ ms   <- your Keil reading
```

<!-- For Prathamesh: final values verified by compiling both programs with SDCC and running them in the s51
     simulator (P1 = 0x23 with the bug, 0x56 when fixed). The step-by-step sum values are arithmetic.
     Part B's time depends on the compiler, so students record their own Keil reading in the journal. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| Breakpoint shows a hollow or grey dot, or never stops | The optimiser merged or removed that line | Use the next line, or set **Options for Target → C51 → Optimization** to level 0 |
| Watch shows a strange value for a local variable | Not in scope yet, or kept in a register by the optimiser | Stop inside `main` after it is set; use optimisation level 0 |
| `*** WARNING L16: UNCALLED SEGMENT, IGNORED FOR OVERLAY PROCESS` | `delay_ms` written but never called | Harmless; call it (Step 9) or delete it |
| F11 inside `delay_ms` needs thousands of presses | Step enters every loop pass | Use **F10** (Step Over) |
| **sec** does not change between breakpoints | Stepped instead of run, or both breakpoints on one line | Use **F5** between two different lines |
| `error C202: 'avg': undefined identifier` | Declaration deleted or misspelt while editing | Keep `unsigned char i, avg;` |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51) simulator.
- **Main steps:** add `sum`, `i`, `avg` to Watch; breakpoint on `avg = sum / 5;`; single-step to find the overflow (253 + 92); change `sum` to `unsigned int`; re-test; time `delay_ms(1)` with the **sec** counter.
- **Output:** the bug/fixed table and your measured delay.
- **Conclusion:** breakpoints, single-stepping and the Watch window located an overflow bug, which was fixed by choosing a larger data type; the stopwatch measured the software delay.

## Why it works

==Debugging is finding and fixing the cause of wrong behaviour.== A program can build with 0 errors and still be wrong: the compiler checks grammar, not logic. Method: reproduce → predict → observe → fix the cause → re-test.

| What you typed or saw | What it means |
|---|---|
| 85, 90, 78, 92, 88 | Total 433, average 86 (your paper answer) |
| sum = 0xB1 (177) | 433 does not fit in 8 bits: it wraps past 255, 433 − 256 = 177 (**overflow**) |
| 85 → 175 → 253 → 89 | Adding 92 to 253 gives 345 − 256 = 89: the exact step where it breaks |
| avg = 0x23 (35) | 177 ÷ 5 = 35 (integer division drops the remainder) |
| sum = 0x01B1 (433), avg = 0x56 (86) | Correct once `sum` is `unsigned int` (16 bits, up to 65,535) |
| Red dot / yellow arrow | Breakpoint / the next line to run |
| Watch 1 | Shows chosen variables, in hex or decimal, while paused |
| Optimisation level 0 | Compiler keeps every line as written, so breakpoints and Watch work reliably |
| **sec** (Registers window, Sys group) | Simulated time since reset; the difference between two stops is the time of the code between them |
| `WARNING L16: UNCALLED SEGMENT` | A function is written but never called; harmless |

## Try it

Change all five marks to 100. Predict `sum` and `avg` for the fixed program, then check in Watch. What would the buggy one show?

> [!answer]- Answer
> Fixed: sum = 500, avg = 100. Buggy: 500 − 256 = 244, avg = 48. Extreme inputs catch such bugs early.

## Viva questions

1. **Syntax error versus logic error?** A syntax error stops the build; a logic error builds fine but gives a wrong result.
2. **What is a breakpoint?** A marked line where the debugger pauses before running it.
3. **Step (F11) versus Step Over (F10)?** Step enters a called function line by line; Step Over runs it as one step.
4. **What is the Watch window for?** To see chosen variables while the program is paused or stepping.
5. **What is overflow?** A result too large for its data type, so the extra part is lost and the value wraps round.
6. **Ranges of `unsigned char` and `unsigned int` in Keil C51?** 0–255 and 0–65535.
7. **How do you measure execution time in the Keil simulator?** Read **sec** at two breakpoints and subtract.

## Sources

- Arm Keil, *µVision User's Guide*: debugging, breakpoints, Watch and Memory windows (keil.com).
- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 7 (data types and time delays in 8051 C) (verify).
