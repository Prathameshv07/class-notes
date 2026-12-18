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
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 9, timer programming (verify)"
  - "Intel, MCS-51 Microcontroller Family User's Manual, timer/counters (verify)"
---

## Aim

To configure the timer registers (TMOD, TCON, TH0, TL0) of the 8051 and use Timer 0 in mode 1 to generate an exact 50 ms delay, producing a 10 Hz square wave on pin P1.0.

<!-- Covers syllabus Unit 1 practicals 5 (configure timer control registers) and 6 (generate a specific delay). -->

## Before the lab

- **Tool:** **Keil µVision 5** (C51) simulator, device AT89C51. Proteus is optional (a virtual oscilloscope on P1.0 shows the wave).
- **File:** none; a new project.
- **Revise:** [[8051-time-delay-programs]] (timer delay steps), [[control-and-status-registers]] (TMOD, TCON), the **sec** stopwatch from [[8051-debugging-practical]], and hex from [[binary-octal-hex-conversion]].

## Steps

1. **Create project `timer50`** as in practical 1 Steps 1–3: device **AT89C51**, **Options for Target → Target → Xtal (MHz) = 11.0592**, **Output → Create HEX File** ticked.
   → **You should see:** Target 1 → Source Group 1 in the Project window.

    > [!explain]
    > - **Xtal 11.0592 MHz:** the crystal on the board ticks 11,059,200 times a second. Keil uses this number to turn clock cycles into the seconds shown as **sec**. Every timer calculation below starts from it.

2. **Work out the timer count on paper.** ⭐
   ```text
   Timer clock   = 11.0592 MHz ÷ 12 = 921.6 kHz   → one count = 1.085 µs
   Counts needed = 0.050 s × 921,600 = 46,080
   Start value   = 65,536 − 46,080 = 19,456 = 4C00H  → TH0 = 4CH, TL0 = 00H
   ```
   → **You should see:** 4C00H on your paper before you type any code.

    > [!explain]
    > - **÷ 12:** one machine cycle of the 8051 is 12 clock ticks, and the timer adds 1 once per machine cycle.
    > - **65,536:** a 16-bit timer counts up to FFFFH (65,535); the next count rolls it over to 0000H. That rollover (**overflow**) ends the delay.
    > - The timer counts **up**, so we start it 46,080 counts below the overflow.
    > - **TH0 / TL0:** the high and low bytes of the 16-bit count: 4C00H splits into 4CH and 00H.
    > - Some books give 4BFDH, from dividing by the rounded 1.085 µs; 4C00H is exact.

3. **Start `main.c` with the header and the output pin.** **File → New**, save as `main.c`, right-click **Source Group 1 → Add Existing Files**.
   ```c
   #include <reg51.h>
   sbit WAVE = P1^0;          // square wave output pin
   ```

    > [!explain]
    > - `reg51.h`: gives the names TMOD, TH0, TL0, TR0, TF0 and P1 their addresses inside the 8051.
    > - `sbit WAVE = P1^0;`: the name WAVE now means pin 0 of Port 1. `^` here means "bit number", not power.

4. **Start the delay function and select Timer 0, mode 1, in TMOD.** ⭐
   ```c
   void delay_50ms(void)
   {
       TMOD = (TMOD & 0xF0) | 0x01;   // Timer 0, mode 1; Timer 1 bits unchanged
   ```

    > [!explain]
    > TMOD holds 4 bits for each timer:
    >
    > | Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
    > |---|---|---|---|---|---|---|---|---|
    > | Name | GATE | C/T | M1 | M0 | GATE | C/T | M1 | M0 |
    > | Timer | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
    > | Our value | keep | keep | keep | keep | 0 | 0 | 0 | 1 |
    >
    > - `0x01` = 0000 0001: Timer 0 with GATE 0 (start by software), C/T 0 (count machine cycles, i.e. a timer, not a counter of outside pulses), **M1 M0 = 01: mode 1, 16-bit**.
    > - `& 0xF0` keeps the upper 4 bits (Timer 1) as they were; `| 0x01` sets the lower 4. Writing plain `TMOD = 0x01;` also works here because Timer 1 is unused.
    > - Modes: 00 = 13-bit, **01 = 16-bit**, 10 = 8-bit auto-reload, 11 = split.

5. **Load the start count into TH0 and TL0.**
   ```c
       TH0 = 0x4C;                    // high byte of 4C00H
       TL0 = 0x00;                    // low byte
   ```

    > [!explain]
    > - `0x` tells C the number is hex: `0x4C` = 76 decimal. Loading inside the function means every call starts from 4C00H again.

6. **Start the timer, wait for the overflow, stop and clear.** ⭐
   ```c
       TR0 = 1;                       // start Timer 0
       while (TF0 == 0);              // wait until it overflows
       TR0 = 0;                       // stop Timer 0
       TF0 = 0;                       // clear the flag for the next call
   }
   ```

    > [!explain]
    > - **TR0** (TCON bit 4, Timer 0 Run): 1 = count, 0 = stop.
    > - **TF0** (TCON bit 5, Timer 0 Flag): the 8051 sets it to 1 by itself when the count rolls over from FFFFH to 0000H. The `while` line does nothing but wait for that moment: 46,080 counts = 50 ms.
    > - `TF0 = 0;`: the flag stays 1 until the program clears it; otherwise the next delay would end at once.

7. **Write `main()` to toggle the pin forever.**
   ```c
   void main(void)
   {
       while (1) {
           WAVE = ~WAVE;              // flip P1.0
           delay_50ms();              // 50 ms high, 50 ms low
       }
   }
   ```

    > [!explain]
    > - `~WAVE`: flip the bit (1 becomes 0, 0 becomes 1). Port pins are 1 after reset, so the first flip makes P1.0 low.
    > - 50 ms high + 50 ms low = 100 ms period → 1 ÷ 0.1 s = **10 Hz**.
    > - `while (1)`: firmware never ends; there is no operating system to return to.

8. **Build.** Press **F7**.
   → **You should see:** `"timer50" - 0 Error(s), 0 Warning(s).` and a line saying the HEX file was created

9. **Open the debugger windows.** **Ctrl+F5** (Start/Stop Debug Session), then **Peripherals → Timer → Timer 0** and **Peripherals → I/O-Ports → Port 1**.
   → **You should see:** the Timer 0 window with Mode, TH0 = 0x00, TL0 = 0x00, TR0 and TF0 boxes unticked; Port 1 = 0xFF.

    > [!explain]
    > - **Timer 0 window:** live values of TMOD's Timer 0 bits, TH0, TL0, and tick boxes for TR0 (running) and TF0 (overflowed).
    > - **Port 1 window:** top row = what the program wrote (latch), bottom row **Pins** = the voltage on the pins; a tick = 1.
    > - **Registers window → sec:** simulated time since reset, worked out from Xtal 11.0592 MHz.

10. **Stop at the toggle line.** Click on `WAVE = ~WAVE;` and press **F9** (breakpoint), then **F5** (Run). Note **sec** in the Registers window.
    → **You should see:** the program halt at the red dot; sec a small value, well under 1 ms (the start-up code and first toggle).

11. **Measure one delay.** ⭐
    Press **F5** again and note **sec**. Subtract the two values.
    → **You should see:** a difference of about **0.0500 s**, and P1.0 changed in the Port 1 window.

    > [!explain]
    > - The extra 0.02 ms over 50 ms is the time for loading TH0/TL0, starting the timer and flipping the pin (216 clock cycles).

12. **Verify it worked.** Press **F9** to remove the breakpoint, then **F5**. Watch the Timer 0 and Port 1 windows; end with **Ctrl+F5**.
    → **You should see:** TH0/TL0 counting up from 4C00H, TF0 flicking to 1 at each overflow, P1.0 ticking on and off. The two checks that prove success: the **sec** difference is about **50 ms**, and the Timer 0 window shows **mode 1** with TH0 starting at **4CH**.

## Output

```output
Time between toggles of P1.0 : 50.02 ms   (553,176 clock cycles at 11.0592 MHz)
Square wave on P1.0          : 50 ms high, 50 ms low, period 100 ms, frequency about 10 Hz
```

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
| Measured about 46 ms, not 50 ms | Xtal left at 12 MHz, not 11.0592 | Fix Xtal in Options for Target, or recalculate for 12 MHz |
| `sec` does not change | Debug session not started | Press Ctrl+F5 first |
