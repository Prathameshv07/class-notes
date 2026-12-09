---
id: 8051-programming-environment-practical
title: Study of the 8051 and Its Programming Environment (Keil µVision)
subject: embedded-systems
unit: 1
type: practical
practical: 1
syllabus: [UITIV-006, UDSIV-006]
status: reviewed
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 1 and Ch. 7 (verify)"
  - "Arm Keil, µVision User's Guide and C51 documentation (keil.com)"
  - "Intel, MCS-51 Microcontroller Family User's Manual (verify)"
---

## Aim

To study the architecture and programming environment of the 8051 microcontroller, and to write, compile and execute a basic Embedded C program that adds two numbers and displays the result on Port 1.

<!-- Covers syllabus practicals 1 and 2 of Unit 1 (architecture study; write, compile, execute), as grouped in _index.md. -->

## Before the lab

- **Tool:** **Keil µVision 5** with the **C51** compiler only (free evaluation version from keil.com). No Proteus and no board: Keil's built-in simulator runs the program.
- **Revise:** [[8051-architecture]] (CPU, ROM, RAM, ports), [[8051-pins-and-ports]] (Port 1 = 8 pins), [[8051-c-data-types]] (`unsigned char`), and hex ↔ binary from [[binary-octal-hex-conversion]] (0x59 = 0101 1001).

## Diagram

```mermaid
flowchart LR
  accTitle: Simplified 8051 block diagram
  accDescr: The 8-bit CPU connects over an internal bus to 4 KB ROM, 128 bytes RAM, two timers, the serial port and the four I/O ports P0 to P3. An oscillator drives the CPU and an interrupt control block feeds it.
  OSC[Oscillator] --> CPU[8-bit CPU]
  INT[Interrupt control] --> CPU
  CPU <--> BUS((Internal bus))
  BUS <--> ROM[4 KB ROM]
  BUS <--> RAM[128 B RAM]
  BUS <--> TMR[Timer 0, Timer 1]
  BUS <--> SER[Serial port]
  BUS <--> IO[Ports P0-P3]
```

| 8-bit CPU | 4 KB ROM | 128 B RAM | 4 ports × 8 pins (P0–P3) | 2 × 16-bit timers | 1 UART | 5 interrupt sources | 40-pin DIP |
|---|---|---|---|---|---|---|---|

## Steps

1. ==**Create a new project.**== Keil → **Project → New µVision Project**, make a folder `add_p1`, name the project `add_p1`, click **Save**.
   → **You should see:** the **Select Device for Target** window.
2. ==**Select the AT89C51.**== Type `AT89C51` in the search box (under Microchip, or Atmel in older versions), click **OK**, then **No** when asked to copy `STARTUP.A51`.
   → **You should see:** **Target 1 → Source Group 1** in the Project pane.
3. ==**Set the crystal and turn on the HEX file.**== **Project → Options for Target 'Target 1'**: on the **Target** tab set **Xtal (MHz)** to `11.0592`; on the **Output** tab tick **Create HEX File**; click **OK**. ⭐
   → **You should see:** the dialog close with no message.
4. ==**Type the program**== in **File → New** and save it as `main.c` in the project folder. ⭐
   ```c
   #include <reg51.h>          // names for P0-P3, ACC and the other SFRs

   void main(void)
   {
       unsigned char a = 0x25, b = 0x34, sum;
       sum = a + b;            // 0x25 + 0x34 = 0x59
       P1 = sum;               // result on the 8 pins of Port 1
       while (1);              // an embedded program never ends
   }
   ```
   → **You should see:** keywords turn blue once the file is saved as `.c`.
5. ==**Add main.c to the project.**== Right-click **Source Group 1 → Add Existing Files to Group…**, select `main.c`, **Add**, **Close**.
   → **You should see:** `main.c` under Source Group 1.
6. ==**Build with F7.**== ⭐
   → **You should see:** `"add_p1" - 0 Error(s), 0 Warning(s).` and `creating hex file from "add_p1"...`.
7. ==**Start the simulator with Ctrl+F5.**== Click **OK** on the evaluation-limit message.
   → **You should see:** the debug layout, with registers on the left.
8. ==**Open the Port 1 window.**== **Peripherals → I/O-Ports → Port 1**. Its 8 tick boxes are the 8 pins, **P1.7 on the left … P1.0 on the right**; ticked = 1 = high.
   → **You should see:** P1 = 0xFF, all eight boxes ticked (every port is FFH after reset).
9. ==**Run with F5.**== ⭐
   → **You should see:** P1 change to **0x59**: boxes ticked in the pattern 0 1 0 1 1 0 0 1 (bits 6, 4, 3 and 0). This change is the proof the program ran.
10. ==**End the debug session**== with Ctrl+F5.
    → **You should see:** the normal editor layout.

## Verify it worked

- Build Output ends with **0 Error(s)** and a `.hex` file appears in the project folder.
- In the Port 1 window, **0xFF before F5 changes to 0x59 after F5** (P1.6, P1.4, P1.3, P1.0 ticked).

## Output

```output
Build Output:  "add_p1" - 0 Error(s), 0 Warning(s).

Peripherals -> I/O-Ports -> Port 1
P1 = 0x59     bits 7..0 = 0 1 0 1 1 0 0 1
```

<!-- For Prathamesh: P1 = 0x59 verified with SDCC + s51. Add a Keil Port 1 screenshot as
     ../assets/img/embedded-systems/add-p1-port1.png, with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `error C202: 'P1': undefined identifier` | `#include <reg51.h>` missing or misspelt | Make it the first line |
| `error C141: syntax error near ...` | Missing `;` or `}` on that line or the line **before** it | Check the end of the previous line first |
| Build Output shows only `linking...`, no `compiling main.c...` | `main.c` saved but not added to the project | Do Step 5 |
| No `creating hex file` line | **Create HEX File** not ticked | Do Step 3, build again |
| Port 1 still shows 0xFF | Program not run, or window opened outside a debug session | Ctrl+F5, then F5 |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** PC with Keil µVision 5 (C51), AT89C51 selected, 11.0592 MHz crystal setting.
- **Diagram:** the 8051 block diagram and the features row (above).
- **Main steps:** create project and select AT89C51; set Xtal and **Create HEX File**; type and add `main.c`; build (**F7**); simulate (**Ctrl+F5**, **F5**) and read Port 1.
- **Output:** the Build Output line and P1 = 0x59 (or your screenshot).
- **Conclusion:** the Embedded C program was written, compiled into a HEX file and executed in the Keil simulator; Port 1 showed the sum 0x59.

## Why it works

==Embedded C → cross compiler → HEX file → simulator or chip.== **C51** runs on the PC but makes 8051 code (a **cross compiler**); the **HEX file** is that machine code as text, later burnt into the chip.

| What you typed or saw | What it means |
|---|---|
| AT89C51 | A Microchip (Atmel) 8051 with 4 KB flash; selecting it tells Keil which registers and memory exist |
| **No** to STARTUP.A51 | Keil links its own standard start-up code (clears RAM, sets the stack, jumps to `main`) |
| Xtal 11.0592 MHz | The crystal clock. One machine cycle = 12 clock ticks = 1.085 µs. It divides exactly into baud rates such as 9600; it does not change this program's result, only its timing |
| Create HEX File | Makes `add_p1.hex`, the file a programmer or Proteus loads |
| 2 KB evaluation message | The free Keil version builds programs up to 2 KB; ours are far smaller |
| `0 Error(s), 0 Warning(s)` | The grammar is correct; it does not prove the logic is correct |
| `#include <reg51.h>` | Gives the name `P1` to Port 1's register (address 90H) |
| `unsigned char` | 8 bits, 0–255, the 8051's natural size |
| 0x25, 0x34 | Hex for 37 and 52; the `0x` prefix means hexadecimal |
| 0x59 | 37 + 52 = 89 = 59H = 0101 1001: each 1 makes one pin high |
| P1 = 0xFF at the start | Reset value of every port: all pins high |
| `while (1);` | Keeps the CPU here; there is no operating system to return to |

## Try it

Change the numbers to `a = 200;` and `b = 100;`. Predict Port 1 before running.

> [!answer]- Answer: P1 = 0x2C (44)
> 200 + 100 = 300, but an `unsigned char` holds only 0 to 255. The extra 256 (the carry) is lost: 300 − 256 = 44 = 0x2C. On an 8-bit microcontroller the data type matters.

## Viva questions

1. **What is a microcontroller? How is it different from a microprocessor?** A microcontroller has CPU, memory, I/O ports and timers on one chip; a microprocessor has only the CPU and needs external chips for the rest.
2. **State the on-chip ROM, RAM, ports and timers of the 8051.** 4 KB ROM, 128 bytes RAM, four 8-bit ports, two 16-bit timers.
3. **What is a cross compiler?** A compiler that runs on one machine (the PC) but produces code for another processor (the 8051).
4. **What is a HEX file and why do we create it?** It holds the machine code in text form; a programmer loads it into the microcontroller's ROM.
5. **Why does an embedded C program end with `while(1)`?** There is no operating system to return to, so the program must keep running.
6. **Why is 11.0592 MHz a common crystal frequency for the 8051?** It divides evenly to give standard serial baud rates such as 9600.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 1 (8051 features) and Ch. 7 (8051 programming in C) (verify).
- Arm Keil, *µVision User's Guide* and *C51 Compiler documentation*, keil.com.
- Intel, *MCS-51 Microcontroller Family User's Manual* (verify).
