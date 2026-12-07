---
id: timer-led-blinking-practical
title: Timer-Based LED Blinking vs Software Loop Delay
subject: embedded-systems
unit: 2
type: practical
practical: 10
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 9 (verify)"
  - "SDCC Compiler User Guide and ucsim s51 simulator (used to compare delays)"
---

## Aim

To blink an LED every 500 ms using Timer 0 of the 8051, and to compare this timer-based delay with a software loop delay in terms of accuracy, dependence on the compiler and use of the CPU.

<!-- Covers syllabus Unit 2 practicals 5 (timer-based LED blinking) and 6 (compare timer delay with software loop delay). -->

## Before the lab

- **Tool:** **Keil µVision 5** (C51), AT89C51, Xtal 11.0592 MHz; all measurements in Keil. Proteus optional: one LED with 330 Ω on P1.0, active-low.
- **Revise:** [[8051-time-delay-programs]] (both delay methods), [[8051-timer-registers-practical]] (4C00H, TF0, TR0), the **sec** stopwatch from [[8051-debugging-practical]], and practical 2's `delay_ms`.
- **In your journal:** a table with columns Method, Measured time, Depends on compiler?, CPU free?

## Steps

1. ==**Build the timer-based blink**== in project `tblink` (practical 1 Steps 1–5), **F7**. ⭐
   ```c
   #include <reg51.h>

   sbit LED = P1^0;

   void delay_50ms(void)                 // exact 50 ms with Timer 0 (practical 4)
   {
       TMOD = (TMOD & 0xF0) | 0x01;
       TH0 = 0x4C;  TL0 = 0x00;          // 4C00H
       TR0 = 1;
       while (TF0 == 0);
       TR0 = 0;  TF0 = 0;
   }

   void delay_500ms(void)                // 10 x 50 ms
   {
       unsigned char k;
       for (k = 0; k < 10; k++) delay_50ms();
   }

   void main(void)
   {
       while (1) { LED = ~LED;  delay_500ms(); }   // 1 blink per second
   }
   ```
   → **You should see:** `"tblink" - 0 Error(s), 0 Warning(s).`
2. ==**Breakpoint on `LED = ~LED;`**== after Ctrl+F5 (**F9**).
   → **You should see:** a red dot on that line.
3. ==**Time the timer delay.**== F5, note **sec**; F5 again, note **sec**. ⭐
   → **You should see:** a difference of about **0.500 s**. Record it as "Timer".
4. ==**Swap in the software loop.**== End the session; add `delay_ms` from practical 2 above `main` and change the call to `delay_ms(500);`. Build.
   → **You should see:** `0 Error(s)`, perhaps the harmless warning L16 for the unused timer functions.
5. ==**Time the software loop**== the same way. ⭐
   → **You should see:** near 0.5 s but not exact. Record it as "Software loop".
6. ==**Change the optimisation level**== (**Options for Target → C51 → Optimization**), rebuild, time again. ⭐
   → **You should see:** the loop time may change; the timer time cannot. Record both.

## Verify it worked

- The timer version measures **500 ms** (±0.2 ms) every time.
- Your table shows the software loop changing with the compiler setting and the timer not.

## Output

```output
Timer-based delay, measured time between toggles:      500.2 ms   (set by the crystal, not the compiler)

Software loop delay_ms(500) with the 1275-count loop:
  Keil C51 (the value the 1275 was chosen for):        about 500 ms   <- measure and record in your journal
  SDCC (another 8051 C compiler), same C code:         4851 ms        (almost 10 times longer)
```

| Point | Software loop delay | Timer-based delay |
|---|---|---|
| Accuracy | Approximate; found by trial | Exact; calculated from the crystal |
| Depends on compiler and optimisation? | Yes | No |
| Depends on crystal? | Yes | Yes (recalculate the count) |
| CPU use | Busy counting all the time | Only waits for TF0 (free with an interrupt) |
| Best for | Rough, short delays (switch debounce) | Precise timing: clocks, baud rates, waveforms |

<!-- For Prathamesh: 500.2 ms (5,532,216 clock cycles) was measured with SDCC + s51 at 11.0592 MHz; the timer
     value depends only on the crystal, so Keil gives the same apart from a few microseconds of overhead.
     4851 ms is the SDCC + s51 measurement of the software loop (53,646,276 cycles). The Keil figure is not
     measured here: students record it with the stopwatch. Add a Logic Analyzer screenshot, with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `*** WARNING L16: UNCALLED SEGMENT, IGNORED FOR OVERLAY PROCESS` | A delay function is no longer called | Harmless; delete the unused function |
| Measured 50 ms, not 500 ms | Breakpoint inside `delay_50ms` | Put it on `LED = ~LED;` in `main` |
| Time is 0 or does not change | Stepped (F10/F11) instead of run | Use **F5** between the two stops |
| Hangs in `while (TF0 == 0);` | `TR0 = 1;` missing | Start the timer before waiting |
| Proteus blinks at the wrong speed, Keil time right | Proteus clock not 11.0592 MHz | Set **Clock Frequency** in the AT89C51 |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), AT89C51, 11.0592 MHz; optional Proteus LED on P1.0.
- **Main steps:** 50 ms Timer 0 delay (TMOD = 01H, 4C00H, TR0, TF0) repeated 10 times; toggle P1.0; time with **sec**; replace with `delay_ms(500)` and time again; change optimisation and repeat.
- **Output:** your measured times and the comparison table.
- **Conclusion:** the timer gave an exact 500 ms set by the crystal; the software loop's time depended on the compiler and its settings.

## Why it works

==A timer delay depends only on the crystal frequency, so it is accurate and repeatable.== A software loop's time depends on the machine code the compiler makes. Here the CPU still **polls** TF0; a Timer 0 interrupt (vector 000BH) would free it.

| What you typed or saw | What it means |
|---|---|
| TH0 = 4CH, TL0 = 00H | Start value for 46,080 counts × 1.085 µs = 50 ms (practical 4) |
| `k < 10` in `delay_500ms` | 10 × 50 ms = 500 ms, because one mode 1 delay reaches only about 71 ms |
| `LED = ~LED;` | Toggles P1.0: 500 ms on, 500 ms off, one blink per second |
| 500.2 ms | 500 ms of counting plus about 0.2 ms for reloading and calling ten times |
| 1275 in `delay_ms` | Inner-loop count that makes about 1 ms with Keil C51 (found by trial) |
| 4851 ms with SDCC | The same C loop compiled by another compiler: almost 10 × longer (about 9.7 ms per count) |
| Optimisation level | How hard the compiler shortens code; it changes loop times, never timer times |
| `WARNING L16` | A delay function left in the file but no longer called; harmless |
| sec difference | Simulated time between two stops at `LED = ~LED;`: one half-period |

## Try it

Blink **twice per second** (250 ms on, 250 ms off). What changes?

> [!answer]- Answer
> Loop 5 times instead of 10 in `delay_500ms()` (rename it `delay_250ms()`). TH0 and TL0 stay the same.

## Viva questions

1. **Why is a timer delay more accurate than a software loop?** The timer counts hardware cycles at a fixed rate; a loop's time depends on the compiler's code.
2. **Why did the same C loop take different times with Keil and SDCC?** Each compiler generates different machine code.
3. **How is 500 ms made with a timer that reaches only about 71 ms?** Repeat a 50 ms delay 10 times.
4. **What is polling?** Checking a flag (TF0) repeatedly until it changes.
5. **How does an interrupt improve timer blinking?** The CPU is free between overflows; an ISR handles the LED.
6. **Vector address of the Timer 0 interrupt?** 000BH.
7. **When is a software delay acceptable?** Short, non-critical waits, such as 20 ms switch debounce.
8. **With a 12 MHz crystal, what changes?** The count: 50 ms = 50,000 counts; load 65,536 − 50,000 = 3CB0H.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 9 (timer programming in C) (verify).
- SDCC (Small Device C Compiler) user guide and the ucsim s51 simulator, used here to measure both delays.
