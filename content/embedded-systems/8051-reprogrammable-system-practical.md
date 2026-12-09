---
id: 8051-reprogrammable-system-practical
title: A Reprogrammable Embedded System with the 8051
subject: embedded-systems
unit: 1
type: practical
practical: 2
syllabus: [UITIV-006, UDSIV-006]
status: reviewed
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 7 (verify)"
  - "Microchip (Atmel), AT89C51 datasheet: DC characteristics, IOL limits"
  - "Labcenter Electronics, Proteus help: loading a program file into a microcontroller (verify)"
---

## Aim

To design and develop a reprogrammable embedded system using the 8051 microcontroller, by loading two different programs into the same LED circuit and observing that the behaviour changes without changing the hardware.

## Before the lab

- **Tools:** **Keil µVision 5** (C51) for the programs and HEX files; **Proteus 8** to simulate the circuit. A real lab board (for example with an AT89S52) can run the same HEX files through the lab's programmer.
- **Folders:** `blink` and `runlight`, one Keil project in each.
- **Revise:** [[8051-programming-environment-practical]] (project, HEX file, Port window), [[8051-pins-and-ports]] (Port 1, EA pin, sink current), [[embedded-firmware]] and hex ↔ binary from [[binary-octal-hex-conversion]].

## Diagram

```mermaid
flowchart LR
  accTitle: Active-low LED connection on Port 1
  accDescr: Plus 5 volts goes through a 330 ohm resistor to the LED anode; the LED cathode goes to a Port 1 pin of the AT89C51. The same connection is repeated for all eight pins P1.0 to P1.7. Pin 31, EA, is tied to plus 5 volts.
  V[+5 V] --> R[330 Ω] --> L[LED] --> P[P1.0 ... P1.7]
  P --- MCU[AT89C51, EA pin 31 to +5 V]
```

| Part (Proteus name) | Connection |
|---|---|
| AT89C51 | Pin 31 (EA) to +5 V, so it runs from internal flash |
| 8 × LED-RED | Anode through a resistor to +5 V, cathode to P1.0 … P1.7 |
| 8 × RES, 330 Ω | One in series with each LED |

Proteus supplies clock and reset. A real board also needs an 11.0592 MHz crystal with two 33 pF capacitors and a reset circuit on pin 9.

## Steps

1. ==**Create project `blink`**== in the `blink` folder, as in practical 1 Steps 1–3 (AT89C51, 11.0592 MHz, Create HEX File).
   → **You should see:** Target 1 → Source Group 1.
2. ==**Add Program 1 and build.**== Save as `main.c`, add it to the project, press **F7**. ⭐
   ```c
   #include <reg51.h>

   void delay_ms(unsigned int ms)     // about 1 ms per count in Keil C51 (approximate)
   {
       unsigned int i, j;
       for (i = 0; i < ms; i++)
           for (j = 0; j < 1275; j++);
   }

   void main(void)
   {
       while (1) {
           P1 = 0x00;  delay_ms(500);   // all pins low: all LEDs ON (active-low)
           P1 = 0xFF;  delay_ms(500);   // all pins high: all LEDs OFF
       }
   }
   ```
   → **You should see:** `"blink" - 0 Error(s), 0 Warning(s).` and `creating hex file from "blink"...`.
   **Check it in Keil:** Ctrl+F5, **Peripherals → I/O-Ports → Port 1**, F5.
   → **You should see:** the 8 boxes switch between all empty (P1 = 0x00, LEDs on) and all ticked (0xFF, LEDs off). End with Ctrl+F5.
3. ==**Create project `runlight` with Program 2**== and build. Keep `#include` and `delay_ms` from Program 1; replace `main` with:
   ```c
   void main(void)
   {
       unsigned char led = 0x01;      // the 1-bit marks the LED that is ON
       while (1) {
           P1 = ~led;                 // invert: LEDs are active-low
           delay_ms(300);
           led = led << 1;            // next LED
           if (led == 0) led = 0x01;  // after P1.7, start again at P1.0
       }
   }
   ```
   → **You should see:** `"runlight" - 0 Error(s), 0 Warning(s).`
4. ==**Start a Proteus project.**== **File → New Project**, name it, **Next** through the wizard (no PCB, no firmware project), **Finish**.
   → **You should see:** an empty blue-grid sheet.
5. ==**Pick the parts.**== Press **P**; double-click `AT89C51`, `LED-RED` and `RES`; close.
   → **You should see:** the three parts in the **Devices** list.
6. ==**Draw the circuit**== as in the Diagram table, with a **POWER** terminal for +5 V.
   → **You should see:** each anode reaching +5 V through a resistor, each cathode a P1 pin.
7. ==**Set every resistor to 330 Ω**== (double-click, **Resistance** = `330`).
   → **You should see:** the labels change from 10k to 330.
8. ==**Load blink.hex into the 8051.**== Double-click the AT89C51: **Program File** = `blink.hex`, **Clock Frequency** = `11.0592MHz`, **OK**. ⭐
   → **You should see:** the dialog close; nothing moves yet.
9. ==**Run**== the simulation.
   → **You should see:** all eight LEDs turn on and off together.
10. ==**Reprogram: stop, load runlight.hex, run again.**== ⭐
    → **You should see:** one LED moving from P1.0 to P1.7 and starting again. Same circuit, new behaviour.

## Verify it worked

- With `blink.hex`, all LEDs flash together; with `runlight.hex`, one LED runs P1.0 → P1.7.
- Nothing in the circuit was changed between the two runs: only the Program File.

## Output

```output
Program 1 (blink.hex):     P1 = 00 (all LEDs ON) -> FF (all OFF) -> 00 -> FF ...

Program 2 (runlight.hex):  P1 = FE -> FD -> FB -> F7 -> EF -> DF -> BF -> 7F -> FE ...
                           LED ON:  P1.0  P1.1  P1.2  P1.3  P1.4  P1.5  P1.6  P1.7  P1.0 ...
```

<!-- For Prathamesh: both P1 sequences were verified by compiling the same logic with SDCC and stopping the
     s51 simulator at each delay call. The 1275-count delay is the usual Keil C51 figure for about 1 ms at
     11.0592 MHz; it is compiler-dependent and not measured here (Practical 3 measures it with Keil's stopwatch).
     Add two Proteus screenshots (one per program) to ../assets/img/embedded-systems/, with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| LEDs never light, or glow very dimly | Resistors still at the default **10k** | Step 7 |
| One LED never lights | LED placed the wrong way round | Anode (triangle) to the resistor, cathode (bar) to the pin |
| Log says the program file cannot be loaded | Wrong path, or no HEX file made | Rebuild with Create HEX File ticked; browse to the `.hex` again |
| `Simulation is not running in real time due to excessive CPU load.` | PC cannot keep up with 11.0592 MHz | Harmless: the LEDs just change more slowly |
| `warning C206: 'delay_ms': missing function-prototype`, `error C267: ... requires ANSI-style prototype` | `delay_ms` written **below** `main` | Move it above `main`, or declare it before `main` |
| LEDs behave the opposite way | LEDs wired active-high (pin → LED → ground) | Wire them active-low as in the table |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), Proteus 8; AT89C51, 8 LEDs, 8 × 330 Ω.
- **Diagram:** the LED connection and parts table (above).
- **Main steps:** build `blink.hex` and `runlight.hex`; draw the Port 1 LED circuit; load `blink.hex` as the Program File and run; stop, load `runlight.hex`, run again.
- **Output:** the two P1 sequences (or two screenshots).
- **Conclusion:** the same hardware showed two behaviours by changing only the firmware, so the 8051 system is reprogrammable.

## Why it works

==A reprogrammable system changes its function by loading new firmware, not new hardware.== The AT89C51 keeps its program in **flash**, which can be erased and rewritten (older chips used mask ROM or one-time-programmable ROM).

| What you typed or saw | What it means |
|---|---|
| `P1 = 0x00` / `0xFF` | All pins low (all LEDs on) / all pins high (all off): the LEDs are **active-low** |
| `delay_ms(500)`, count 1275 | About 1 ms per count in Keil C51 (found by trial, measured in practical 3); 500 ≈ half a second |
| `led = 0x01`, `~led` | 0000 0001 marks P1.0; `~` inverts it to 1111 1110 (FEH), so only P1.0 is low (on) |
| `led << 1` | Moves the 1 to the next pin: 01, 02, 04 … 80H; after 80H it becomes 00, so the program restarts at 01 |
| FE, FD, FB … 7F | The P1 values of Program 2: one 0 moving from bit 0 to bit 7 |
| 330 Ω | (5 V − 2 V) ÷ 330 Ω ≈ 9 mA per LED. Eight together (72 mA) exceed the AT89C51's 15 mA per-port limit on real hardware: use a driver or 2.2 kΩ |
| EA (pin 31) to +5 V | Run from internal flash |
| Proteus **Program File**, **Clock Frequency 11.0592MHz** | The HEX file the virtual chip runs, and its crystal (same as Keil's Xtal) |
| "not running in real time" message | The PC is slower than a real 11.0592 MHz chip; only the speed changes |

## Try it

Write Program 3: the light runs **backwards**, P1.7 to P1.0. Which three lines of Program 2 change?

> [!answer]- Answer
> Start with `led = 0x80;`, shift with `led = led >> 1;`, and reset with `if (led == 0) led = 0x80;`. The circuit does not change.

## Viva questions

1. **What is a reprogrammable embedded system?** One whose behaviour can be changed by loading new firmware, without changing the hardware.
2. **Which memory makes the AT89C51 reprogrammable?** Its on-chip flash memory.
3. **Mask ROM, OTP and flash: the difference?** Mask ROM is fixed at the factory; OTP can be written once; flash can be erased and rewritten many times.
4. **Why is pin 31 (EA) connected to +5 V?** EA high makes the 8051 run from internal memory; EA low uses external program memory.
5. **What does "active-low" mean?** The device turns on when the pin is 0.
6. **Why a 330 Ω resistor with each LED?** To limit the current through the LED and the pin; the port's total limit (15 mA on the AT89C51) also matters.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 7 (time delays and I/O programming in C) (verify).
- Microchip (Atmel), *AT89C51 8-bit Microcontroller with 4K Bytes Flash* datasheet, DC characteristics (current limits per pin and per port).
- Labcenter Electronics, *Proteus* help on microcontroller simulation and program files (verify).
