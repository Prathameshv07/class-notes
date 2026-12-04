---
id: compiling-linking-debugging
title: Compiling, Linking and Debugging Embedded Programs
subject: embedded-systems
unit: 4
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Michael Barr, Programming Embedded Systems in C and C++, O'Reilly, Ch. 3 and Ch. 5 (verify)"
  - "Arm Keil, Cx51 Compiler and BL51 Linker/Locator user's guides (keil.com)"
  - "Shibu K V, Introduction to Embedded Systems, McGraw Hill, Ch. 9 and Ch. 13 (verify)"
---

## Why should you care?

When you press F7 in Keil, the Build Output window shows "compiling main.c…", "linking…", "creating hex file…". Most students treat this as a black box until it fails with a message like `UNRESOLVED EXTERNAL SYMBOL` or `SEGMENT TOO LARGE`, and then they have no idea which stage went wrong.

Knowing what each build stage does tells you where an error comes from and how to fix it. And knowing the debugging tools (breakpoints, single-stepping, watch windows, which you used in practical 3) turns hours of guessing into minutes of finding.

## In one line

Building firmware turns C source into a HEX file in stages (the preprocessor expands `#include` and `#define`, the compiler translates each C file into an object file, the linker joins the object files and libraries and fixes their addresses, and the object-to-hex converter makes the file the programmer loads), and debugging finds and fixes logic errors using breakpoints, stepping and watch windows in a simulator or on the hardware.

## Diagram

```flow
file-code: main.c source -> settings: Preprocess and compile -> package: Object file .obj -> link: Link with libraries -> file-output: HEX file -> upload: Burn into chip
```

```mermaid
flowchart LR
  accTitle: Build process for 8051 firmware
  accDescr: Each C file is preprocessed and compiled into an object file; assembly files are assembled into object files. The linker and locator join all object files with library code, assign final addresses and produce an absolute object file and a map file. The object-to-hex converter turns it into a HEX file for the programmer.
  C1[main.c] --> CC[Compiler C51] --> O1[main.obj]
  A1[startup.a51] --> AS[Assembler A51] --> O2[startup.obj]
  O1 --> LK[Linker / locator BL51]
  O2 --> LK
  LIB[Library C51S.LIB] --> LK
  LK --> ABS[Absolute object + map file]
  ABS --> OH[OH51 converter] --> HEX[program.hex]
```

## Analogy and real-life example

### Analogy

Publishing a book. Each author writes a chapter (source files). An editor checks the language of each chapter separately (compiler). The publisher puts the chapters together, adds the standard pages (library), numbers all the pages and fixes "see page 45" references (linker). The printer makes the final printed copy (HEX file → chip).

### Real system: a firmware update for a smart meter

A smart-meter company keeps its firmware in several C files: metering, display, communication. A build server compiles each one, links them with the compiler's library, and produces a HEX file and a map file. Before release, testers run it in a simulator and on a test meter, using breakpoints to check the energy calculation. Only then is the HEX file sent to the meters.

## Explained

### Q1. Explain the steps of converting an embedded C program into a HEX file. ⭐

==C source is preprocessed, compiled into object code, linked with libraries and other objects, located at final addresses and converted to a HEX file.==

1. ==**Preprocessing:**== `#include` files are inserted and `#define` names replaced.
2. ==**Compiling:**== each C file becomes a relocatable **object file** (.obj); syntax errors appear here.
3. ==**Assembling:**== assembly files (.a51) become object files too.
4. ==**Linking:**== joins all object files and needed **library** functions; resolves references between them.
5. ==**Locating:**== final addresses assigned; a **map file** lists them.
6. ==**HEX conversion:**== the absolute object file becomes an Intel HEX file for the programmer or simulator.

### Q2. What is the difference between compiling and linking? ⭐ [2M]

| Point | Compiling | Linking |
|---|---|---|
| ==Input== | One source file (.c) | All object files and libraries |
| ==Output== | Relocatable object file (.obj) | One absolute program with fixed addresses |
| ==Checks== | Syntax and types in that file | Missing or duplicate functions and variables across files |
| Typical error | `C141: syntax error` | `L1: UNRESOLVED EXTERNAL SYMBOL` |

### Q3. What is a cross compiler? Why is it needed? [2M]

- ==**A cross compiler runs on one computer**== (the host PC) but produces code for a different processor (the target, the 8051).
- ==**Needed because**== the 8051 has no keyboard, screen or space to run a compiler itself.
- ==**Examples:**== Keil C51, SDCC (for the 8051), arm-none-eabi-gcc (for ARM).

### Q4. What is debugging? Explain common debugging techniques. ⭐

==Debugging is finding and correcting errors in a program so that it behaves as specified.==

- ==**Breakpoints:**== pause the program at a chosen line to inspect the state.
- ==**Single-stepping:**== run one line (or instruction) at a time and watch the effect.
- ==**Watch and memory windows:**== see variables, registers and memory while paused.
- ==**Output tracing:**== send values out on a serial port, or toggle an LED at key points.
- ==**Timing measurement:**== simulator stopwatch, logic analyzer or oscilloscope on a pin.

### Q5. Classify the errors found during the build and test of firmware. [2M]

- ==**Compile-time (syntax) errors:**== missing `;`, undeclared names (C141, C202); the build stops.
- ==**Link-time errors:**== a function called but not defined, or memory segments too large (L1, L107, C249 data segment).
- ==**Run-time (logic) errors:**== the program builds but behaves wrongly, such as the overflow in practical 3; found by debugging.

## Key points

> [!important] Key points
> - Build stages: preprocess → compile (.obj) → assemble → link (with libraries) → locate (map file) → HEX.
> - Compiler: one file, syntax errors. Linker: all files, unresolved or duplicate symbols, final addresses.
> - Cross compiler: runs on the host PC, makes code for the target (Keil C51, SDCC).
> - Debugging tools: breakpoints, single-step, watch/memory windows, serial or LED tracing, timing tools.
> - Errors: compile-time, link-time, run-time (logic).

## Common mistakes

> [!warning] Common mistake
> **Thinking "0 Error(s)" means the program is correct.** The compiler and linker check form, not meaning. Logic errors only show when the program is run and tested.

> [!warning] Common mistake
> **Fixing a link error by editing the line the error points to.** `UNRESOLVED EXTERNAL SYMBOL` usually means a file is not added to the project or a function name is misspelt in another file; look at the project and all files, not just one line.

## Sources

- Michael Barr, *Programming Embedded Systems in C and C++*, O'Reilly, Ch. 3 (compiling, linking and locating) and Ch. 5 (debugging) (verify).
- Arm Keil, *Cx51 Compiler User's Guide* and *BL51 Linker/Locator User's Guide* (keil.com).
- Shibu K V, *Introduction to Embedded Systems*, McGraw Hill, Ch. 9 (embedded firmware development) and Ch. 13 (verify).
