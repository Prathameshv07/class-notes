---
id: 8051-timer-registers-practical
title: Configuring 8051 Timer Registers to Generate a Time Delay
subject: embedded-systems
unit: 1
type: practical
practical: 4
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 9 (verify)"
  - "Intel, MCS-51 Microcontroller Family User's Manual, timer/counters (verify)"
---

## Aim

To configure the timer control registers (TMOD, TCON) of the 8051 and use Timer 0 in mode 1 to generate an exact 50 ms delay, producing a 10 Hz square wave on pin P1.0.

<!-- Covers syllabus Unit 1 practicals 5 (configure timer control registers) and 6 (generate a specific delay). -->

## Before the lab

- **Tool:** **Keil µVision 5** (C51) simulator, AT89C51, Xtal **11.0592 MHz**. Proteus is optional (a virtual oscilloscope on P1.0 shows the wave).
- **Revise:** [[8051-time-delay-programs]] (timer delay steps), [[control-and-status-registers]] (TMOD, TCON, TF0, TR0), the **sec** stopwatch from [[8051-debugging-practical]], and hex from [[binary-octal-hex-conversion]].
- **On paper first, the count for 50 ms:**
  1. Timer clock = 11.0592 MHz ÷ 12 = **921.6 kHz**; one count ≈ **1.085 µs**.
  2. Counts for 50 ms = 0.050 × 921,600 = **46,080**.
  3. Mode 1 overflows at 65,536, so start from 65,536 − 46,080 = 19,456 = **4C00H**: TH0 = 4CH, TL0 = 00H.

  Some books show 4BFDH, from dividing by the rounded 1.085 µs; 4C00H is exact.

## Diagram

| TMOD bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| Name | GATE | C/T | M1 | M0 | GATE | C/T | M1 | M0 |
| Timer | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| Our value | – | – | – | – | 0 | 0 | 0 | 1 |

TCON: **TF0** (bit 5) = Timer 0 overflow flag; **TR0** (bit 4) = Timer 0 run control. TH0, TL0 = high and low bytes of the 16-bit count.

## Steps

1. ==**Create project `timer50`**== as in practical 1 Steps 1–3 (AT89C51, Xtal 11.0592, Create HEX File).
   → **You should see:** Target 1 → Source Group 1.
2. ==**Type the timer program**== as `main.c`, add it to the project and press **F7**. ⭐
   ```c
   #include <reg51.h>

   sbit WAVE = P1^0;                   // square wave output pin

   void delay_50ms(void)
   {
       TMOD = (TMOD & 0xF0) | 0x01;    // Timer 0, mode 1; Timer 1 bits unchanged
       TH0 = 0x4C;                     // start count 4C00H
       TL0 = 0x00;
       TR0 = 1;                        // start Timer 0
       while (TF0 == 0);               // wait for overflow
       TR0 = 0;                        // stop
       TF0 = 0;                        // clear the flag for next time
   }

   void main(void)
   {
       while (1) {
           WAVE = ~WAVE;               // toggle P1.0
           delay_50ms();               // 50 ms high, 50 ms low: 10 Hz
       }
   }
   ```
   → **You should see:** `"timer50" - 0 Error(s), 0 Warning(s).`
3. ==**Open the Timer 0 window.**== **Ctrl+F5**, then **Peripherals → Timer → Timer 0**.
   → **You should see:** mode, TH0, TL0, TR0 and TF0.
4. ==**Set a breakpoint**== on `WAVE = ~WAVE;` (**F9**).
   → **You should see:** a red dot.
5. ==**Run to it**== with **F5** and note **sec** (Registers window).
   → **You should see:** the program stop at the red dot.
6. ==**Run once more and subtract.**== **F5**, note **sec** again. ⭐
   → **You should see:** a difference of about **0.0500 s**, and P1.0 changed in **Peripherals → I/O-Ports → Port 1**.
7. ==**Watch the timer count.**== Remove the breakpoint (F9) and press **F5**. ⭐
   → **You should see:** TH0/TL0 counting up from 4C00H, TF0 flicking to 1 at each overflow, and P1.0 toggling.

## Verify it worked

- The **sec** difference between two toggles is about **50 ms**.
- The Timer 0 window shows mode 1 and TH0 starting at 4CH.

## Output

```output
Time between toggles of P1.0 : 50.02 ms   (553,176 clock cycles at 11.0592 MHz)
Square wave on P1.0          : 50 ms high, 50 ms low, period 100 ms, frequency about 10 Hz
```

The extra 0.02 ms (216 cycles) is the time to reload TH0/TL0, start the timer and toggle the pin.

<!-- For Prathamesh: the 50.02 ms was measured by compiling the same program with SDCC and timing the toggles in
     the s51 simulator at 11.0592 MHz. Keil's reload overhead may differ by a few microseconds. Add a Logic Analyzer
     or Proteus oscilloscope screenshot to ../assets/img/embedded-systems/, with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| Stops forever at `while (TF0 == 0);` | `TR0 = 1;` missing, so the timer never runs | Start the timer before the wait |
| Delays after the first are far too short | `TF0 = 0;` missing; the flag is still 1 | Clear TF0 after each overflow |
| Delay about 71 ms, or very short | TH0/TL0 not reloaded each call, or swapped | Load TH0 = 0x4C, TL0 = 0x00 inside the function |
| Timer 1 changes instead of Timer 0 | `TMOD = 0x10` (Timer 1, mode 1) | Use `0x01` for Timer 0 |
| Build error on `TH0 = 4C;` | Hex needs the `0x` prefix | Write `TH0 = 0x4C;` |
| Measured about 46 ms, not 50 ms | Xtal set to 12 MHz, not 11.0592 | Fix Xtal, or recalculate for 12 MHz |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51) simulator, AT89C51, 11.0592 MHz.
- **Diagram:** the TMOD bit table and the TCON bits (above), and the count calculation (46,080 counts, 4C00H).
- **Main steps:** `TMOD = 0x01` (Timer 0, mode 1); load TH0 = 4CH, TL0 = 00H; `TR0 = 1`; wait for TF0; stop and clear; measure with **sec**.
- **Output:** 50.02 ms between toggles; 10 Hz square wave on P1.0.
- **Conclusion:** Timer 0 in mode 1, loaded with 4C00H, gave an exact 50 ms delay set by the crystal, not by the compiler.

## Why it works

==Timer 0 is set by TMOD (mode), run and watched through TCON (TR0, TF0), and counts in TH0/TL0.== Once TR0 = 1 it counts up every 1.085 µs by itself; at FFFFH → 0000H it sets TF0. The delay depends only on the crystal, not the compiler.

| What you typed or saw | What it means |
|---|---|
| 11.0592 MHz ÷ 12 = 921.6 kHz | The timer counts once per machine cycle (12 clock ticks): one count = 1.085 µs |
| 46,080 and 4C00H | Counts for 50 ms, and the start value 65,536 − 46,080 = 19,456 = 4C00H (the timer counts **up** to the overflow) |
| TH0 = 4CH, TL0 = 00H | The high and low bytes of 4C00H |
| `TMOD = (TMOD & 0xF0) \| 0x01` | Mode 1 (16-bit) for Timer 0 (low 4 bits = 0001); `& 0xF0` keeps Timer 1's bits unchanged |
| Modes M1 M0 | 00 = 13-bit, **01 = 16-bit**, 10 = 8-bit auto-reload, 11 = split |
| `sbit WAVE = P1^0` | The name WAVE for pin P1.0 |
| Timer 0 window: TH0, TL0, TR0, TF0 | Count going up from 4C00; TR0 ticked = running; TF0 ticked for an instant at each overflow |
| sec difference ≈ 0.0500 | 50 ms between two toggles: the proof the delay is right |
| 50.02 ms, 553,176 cycles | 46,080 × 12 clock cycles plus 216 cycles (0.02 ms) for reloading, starting and toggling |
| 10 Hz | 50 ms high + 50 ms low = 100 ms period → 1 ÷ 0.1 s = 10 Hz |
| 71.1 ms | Longest mode 1 delay (65,536 counts); longer delays repeat a shorter one |

## Try it

Make a **25 ms** delay (20 Hz wave). Calculate TH0 and TL0.

> [!answer]- Answer
> Counts = 0.025 × 921,600 = 23,040; start = 65,536 − 23,040 = 42,496 = **A600H**: TH0 = 0xA6, TL0 = 0x00.

## Viva questions

1. **Timer clock for an 11.0592 MHz crystal?** 11.0592 MHz ÷ 12 = 921.6 kHz; one count ≈ 1.085 µs.
2. **TMOD value for Timer 0, mode 1?** 01H.
3. **What does TF0 indicate?** Timer 0 has overflowed (FFFFH to 0000H).
4. **Why clear TF0 after each delay?** It stays 1 until cleared, so the next wait would end at once.
5. **Maximum mode 1 delay at 11.0592 MHz?** About 71.1 ms.
6. **Timer versus counter?** A timer counts internal machine cycles; a counter counts pulses on the T0/T1 pin. The C/T bit selects.
7. **What is mode 2 used for?** 8-bit auto-reload, mainly serial baud rates with Timer 1.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 9 (timer programming) (verify).
- Intel, *MCS-51 Microcontroller Family User's Manual*, timer/counters (verify).
