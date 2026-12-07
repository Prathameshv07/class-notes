---
id: proteus-keil-simulation-practical
title: Simulating an Embedded System with Proteus and Keil (Interrupt-Driven Stopwatch)
subject: embedded-systems
unit: 4
type: practical
practical: 19
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 11, interrupt programming (verify)"
  - "Arm Keil, Cx51 Compiler User's Guide: interrupt functions (keil.com)"
  - "Labcenter Electronics, Proteus help: microcontroller simulation and debugging (verify)"
---

## Aim

To simulate a complete embedded system using Keil µVision and Proteus: an interrupt-driven 00–99 second stopwatch that counts with a Timer 0 interrupt, starts and stops with a push button on INT0, shows the time on two seven-segment displays, and is checked with Proteus's debugging windows.

## Before the lab

- **Tools:** **Keil µVision 5** (C51), Xtal 11.0592 MHz, with its Interrupt and Port windows; **Proteus 8**: AT89C51, 2 × 7SEG-COM-ANODE, BUTTON.
- **Revise:** the 00–99 display from [[seven-segment-display-practical]], the 50 ms timer from [[8051-timer-registers-practical]], [[memory-io-interrupt-map]] (interrupt vectors), [[embedded-program-structure]] (foreground/background) and [[simulators-emulators-debuggers]].
- **Know:** an **interrupt** makes the CPU leave the main loop, run a short function (ISR) and come back. Keil marks an ISR with `interrupt n`: Timer 0 is **1** (vector 000BH), INT0 is **0** (vector 0003H).

## Diagram

| From | To | Note |
|---|---|---|
| P1.0–P1.7 | Tens display a–g, dp | Common anode to +5 V |
| P2.0–P2.7 | Units display a–g, dp | Common anode to +5 V |
| BUTTON | P3.2 (INT0) to ground | Each press = falling edge = start/stop |

```flow
timer: Timer 0 overflows every 50 ms -> zap: ISR counts 20 ticks -> plus: seconds + 1 -> monitor: Main loop shows seconds
```

## Steps

1. ==**Create project `stopwatch`**== (practical 1 Steps 1–3); start `main.c` with the table and shared variables.
   ```c
   #include <reg51.h>

   unsigned char code seg[10] = {0xC0, 0xF9, 0xA4, 0xB0, 0x99,
                                 0x92, 0x82, 0xF8, 0x80, 0x90};
   unsigned char ticks = 0, seconds = 0;   // changed by the ISRs
   bit running = 0;                        // 1 = counting
   ```
   → **You should see:** no error when saved.
2. ==**Write the Timer 0 interrupt routine.**== ⭐
   ```c
   void timer0_isr(void) interrupt 1       // every 50 ms
   {
       TH0 = 0x4C;  TL0 = 0x00;            // reload for the next 50 ms
       if (running) {
           if (++ticks == 20) {            // 20 x 50 ms = 1 s
               ticks = 0;
               if (++seconds == 100) seconds = 0;
           }
       }
   }
   ```
   → **You should see:** no error when saved.
3. ==**Write the INT0 (button) interrupt routine.**== ⭐
   ```c
   void ext0_isr(void) interrupt 0         // button pressed
   {
       running = !running;                 // start / stop
   }
   ```
   → **You should see:** no error when saved.
4. ==**Enable the interrupts in `main`**== and build (**F7**). ⭐
   ```c
   void main(void)
   {
       TMOD = 0x01;  TH0 = 0x4C;  TL0 = 0x00;
       ET0 = 1;  TR0 = 1;                  // Timer 0 interrupt on, timer running
       IT0 = 1;  EX0 = 1;                  // INT0 on falling edge, enabled
       EA  = 1;                            // global interrupt enable
       while (1) {
           P1 = seg[seconds / 10];         // the main loop only displays
           P2 = seg[seconds % 10];
       }
   }
   ```
   → **You should see:** `"stopwatch" - 0 Error(s), 0 Warning(s).`
5. ==**Test it in Keil.**== Ctrl+F5; open **Peripherals → Interrupt**, **Port 1** and **Port 2**; F5. Untick P3.2's **Pins** box in **Port 3** and tick it again (one button press).
   → **You should see:** EA, ET0 and EX0 ticked in the Interrupt window; Port 2 stepping C0 → F9 → A4 … (00, 01, 02 …) after the press. End with Ctrl+F5.
6. ==**Draw the circuit in Proteus**== from the Diagram table.
   → **You should see:** two displays on P1 and P2, the button from P3.2 to ground.
7. ==**Load stopwatch.hex**== (11.0592 MHz) and run.
   → **You should see:** **00** on the displays; nothing counts yet.
8. ==**Press the button, wait, press again.**== ⭐
   → **You should see:** 01, 02, 03 … one per second; the second press freezes the count; a third press continues.
9. ==**Inspect the chip with Proteus's debugger**==: click **Pause**, then open **Debug → 8051 CPU → Registers** and **Special Function Registers** (window names vary slightly by version).
   → **You should see:** the program paused, with TH0/TL0 counting up from 4C00H and IE = 83H (EA, ET0, EX0 set).

## Verify it worked

- The count advances once per second only after the first press, and stops and restarts with each press.
- In the paused debugger, IE = 83H and TMOD = 01H.

## Output

```output
Power-on:        displays 00            (P1 = C0, P2 = C0)
Press button:    01, 02, 03 ... 1 per second
Press again:     count frozen (e.g. 07)
Press again:     continues 08, 09, 10 ... up to 99, then 00
Debugger (paused): TMOD = 01  IE = 83  TH0:TL0 counting up from 4C00
```

<!-- For Prathamesh: verified with SDCC + s51 (SDCC's __interrupt(n) syntax in place of Keil's interrupt n): the display
     stayed at 00 before the first INT0 edge, showed 01 about 1.9 s after the first press, and stayed at 01 after a
     second press. Proteus debug window names should be checked in the first lab. Add a screenshot, with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| Display stays 00 after pressing | `EA = 1;` missing, or `EX0 = 1;` missing | Enable both global and INT0 interrupts |
| Counts even before the button is pressed | `running` starts at 1 | `bit running = 0;` |
| Counts far too fast | `TH0`/`TL0` not reloaded in the ISR (mode 1 does not auto-reload) | Reload 4CH and 00H at the start of the ISR |
| One press starts and stops at once (real board) | Switch bounce gives several edges | Add a 20 ms debounce, or a capacitor across the switch |
| Builds fine but an ISR never runs | Wrong interrupt number after `interrupt` | Timer 0 = 1, INT0 = 0, INT1 = 2 |
| Button does nothing | Button wired to +5 V | Wire it from P3.2 to ground (falling edge) |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), Proteus 8; AT89C51, two common-anode displays, push button, 11.0592 MHz.
- **Diagram:** the connection table (above).
- **Main steps:** Timer 0 mode 1, 4C00H, reloaded in the ISR (`interrupt 1`); 20 ticks = 1 s; INT0 (`interrupt 0`, `IT0 = 1`) toggles `running`; enable ET0, EX0, EA; main loop displays `seconds`; check registers in the Proteus debugger.
- **Output:** the count behaviour and register values.
- **Conclusion:** an interrupt-driven stopwatch was built and simulated with Keil and Proteus; the timer interrupt kept accurate time while the main loop only updated the display.

## Full configuration

> [!example]- Full program (reference)
> ```c
> #include <reg51.h>
>
> unsigned char code seg[10] = {0xC0, 0xF9, 0xA4, 0xB0, 0x99,
>                               0x92, 0x82, 0xF8, 0x80, 0x90};
> unsigned char ticks = 0, seconds = 0;
> bit running = 0;
>
> void timer0_isr(void) interrupt 1
> {
>     TH0 = 0x4C;  TL0 = 0x00;
>     if (running) {
>         if (++ticks == 20) {
>             ticks = 0;
>             if (++seconds == 100) seconds = 0;
>         }
>     }
> }
>
> void ext0_isr(void) interrupt 0
> {
>     running = !running;
> }
>
> void main(void)
> {
>     TMOD = 0x01;  TH0 = 0x4C;  TL0 = 0x00;
>     ET0 = 1;  TR0 = 1;
>     IT0 = 1;  EX0 = 1;
>     EA  = 1;
>     while (1) {
>         P1 = seg[seconds / 10];
>         P2 = seg[seconds % 10];
>     }
> }
> ```

## Why it works

==With interrupts, the timer and the button get attention exactly when they need it, and the main loop is free for other work.== Keil checks the code; Proteus runs the same HEX in a circuit with displays, buttons and debug windows.

| What you typed or saw | What it means |
|---|---|
| `interrupt 1`, `interrupt 0` | Timer 0 ISR (vector 000BH) and INT0 ISR (vector 0003H) |
| TH0 = 4CH, TL0 = 00H in the ISR | 50 ms per overflow (practical 4); mode 1 does not reload by itself |
| `++ticks == 20` | 20 × 50 ms = 1 s |
| `++seconds == 100` | After 99 the stopwatch returns to 00 |
| `bit running` | A 1-bit flag in bit-addressable RAM: 1 = counting |
| `IT0 = 1` | INT0 edge-triggered: one interrupt per press (high to low) |
| ET0, EX0, EA | Enable the Timer 0 interrupt, the INT0 interrupt, and all interrupts |
| IE = 83H | 1000 0011: EA (bit 7), ET0 (bit 1), EX0 (bit 0) set |
| TMOD = 01H | Timer 0, mode 1 (16-bit) |
| 1.9 s → 01 | One whole second counted after the press (it shows whole seconds) |

## Try it

Add a **reset** button on P3.3 (INT1) that sets the stopwatch back to 00 and stops it.

> [!answer]- Answer
> `void ext1_isr(void) interrupt 2 { running = 0; seconds = 0; ticks = 0; }` and in `main`: `IT1 = 1; EX1 = 1;` (IE becomes 87H). Wire a second button from P3.3 to ground.

## Viva questions

1. **What is an interrupt?** A signal that makes the CPU pause the main program, run a service routine, and return.
2. **Interrupt numbers and vectors of Timer 0 and INT0?** Timer 0: 1, 000BH. INT0: 0, 0003H.
3. **What do EA, ET0 and EX0 do?** EA enables all interrupts; ET0 the Timer 0 interrupt; EX0 the INT0 interrupt.
4. **Edge-triggered versus level-triggered INT0?** Edge (IT0 = 1): one interrupt per falling edge. Level (IT0 = 0): interrupt while the pin is low.
5. **Why are TH0 and TL0 reloaded in the ISR?** Mode 1 does not reload automatically.
6. **Why is an interrupt better than polling here?** Accurate timing and no missed presses, while the main loop only displays.
7. **Why simulate in Proteus before building hardware?** Errors in code and wiring are found quickly, safely and at no cost.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 11, "8051 interrupts" and "Programming timer and external hardware interrupts" (verify).
- Arm Keil, *Cx51 Compiler User's Guide*, interrupt functions (keil.com).
- Labcenter Electronics, *Proteus* help: microcontroller simulation and debug windows (verify).
