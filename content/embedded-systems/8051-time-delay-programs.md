---
id: 8051-time-delay-programs
title: Time Delay Programs in 8051 C
subject: embedded-systems
unit: 3
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 7 and Ch. 9 (verify)"
  - "Intel, MCS-51 Microcontroller Family User's Manual, timer/counters (verify)"
---

## Why should you care?

Almost every embedded program needs to wait: an LED blinks every half second, a traffic light stays green for 30 seconds, a stepper motor needs a pause between steps, a serial byte must be sent at exactly 9600 bits per second.

In practical 10 you saw that the same C delay loop took 0.5 s with one compiler and almost 5 s with another, while the timer version gave 500.2 ms every time. Knowing the two ways to make a delay, how to calculate them and when to use each, is basic embedded programming.

## In one line

A time delay in 8051 C is made either by a software loop (simple, but its time depends on the crystal, the machine cycle and the compiler's code) or by an on-chip timer loaded with a calculated count (exact, set only by the crystal frequency).

## Diagram

```mermaid
flowchart LR
  accTitle: Two ways to make a delay
  accDescr: A software loop delay runs empty loops; its time depends on the crystal, machine cycle and compiler. A timer delay loads a calculated count into TH and TL, starts the timer and waits for the overflow flag; its time depends only on the crystal.
  D[Time delay] --> S[Software loop: for loops]
  D --> T[Timer: TMOD, TH/TL, TR, TF]
  S --> S1[Depends on crystal, machine cycle and compiler]
  T --> T1[Depends on crystal only: exact]
```

```flow
settings: Set TMOD mode -> hash: Load TH and TL -> play: Start with TR = 1 -> hourglass: Wait for TF = 1 -> square: Stop TR, clear TF
```

## Analogy and real-life example

### Analogy

Timing an egg. You can count "one, two, three…" in your head (software loop): it works, but you count faster when excited and slower when tired. Or you can set a kitchen timer (hardware timer): it rings at exactly 5 minutes whatever you are doing, and you are free to make tea meanwhile.

### Real system: a microwave oven

A microwave oven's display counts down seconds while the magnetron heats the food. Its controller uses a hardware timer for the one-second tick, so "1:30" really is 90 seconds, and the CPU is free to read the keypad and check the door switch in between.

## Explained

### Q1. What factors affect a time delay in the 8051? ⭐

==The delay of a program depends on the crystal frequency, the machine cycle and, for software loops, the compiler.==

- ==**Crystal frequency:**== a faster crystal makes every instruction (and every timer count) shorter.
- ==**Machine cycle:**== the original 8051 needs 12 clock periods per machine cycle; newer variants (for example DS89C4x0) need fewer, so the same loop runs faster.
- ==**Compiler:**== different compilers (and optimisation levels) turn the same C loop into different machine instructions.

At 11.0592 MHz: machine cycle = 12 ÷ 11.0592 MHz = **1.085 µs**.

### Q2. Write a software delay function in 8051 C. What are its limitations? ⭐

```c
void delay_ms(unsigned int ms)        // about 1 ms per count in Keil C51
{
    unsigned int i, j;
    for (i = 0; i < ms; i++)
        for (j = 0; j < 1275; j++);   // inner loop count found by trial
}
```

- ==**Simple:**== no hardware needed; good for short, rough delays such as switch debouncing.
- ==**Not exact:**== the count 1275 is found by trial and must be measured in the simulator.
- ==**Compiler-dependent:**== another compiler or optimisation level changes the time (practical 10).
- ==**CPU fully busy:**== nothing else can run during the delay.

### Q3. How is a timer used to generate a delay? Give the steps. ⭐

1. ==**Choose the mode in TMOD**==: for Timer 0, mode 1 (16-bit): `TMOD = 0x01;`.
2. ==**Calculate and load the count**== into TH0 and TL0.
3. ==**Start the timer**== with `TR0 = 1;`.
4. ==**Wait for the overflow**==: `while (TF0 == 0);`.
5. ==**Stop the timer and clear the flag**==: `TR0 = 0; TF0 = 0;`.
6. ==**Repeat**== the steps for the next delay.

### Q4. Calculate the TH0, TL0 values for a 5 ms delay at 11.0592 MHz (mode 1). ⭐

1. ==**Timer clock period**== = 12 ÷ 11.0592 MHz = 1.085 µs.
2. ==**Counts needed**== = 5 ms ÷ 1.085 µs = 4608.
3. ==**Start value**== = 65,536 − 4608 = 60,928 = **EE00H**.
4. ==**Load**== TH0 = EEH, TL0 = 00H.

General formula for mode 1: **start value = 65,536 − (delay ÷ 1.085 µs)**.

### Q5. What is the largest delay with a mode 1 timer? How are longer delays made? [2M]

- ==**Largest delay**== = 65,536 × 1.085 µs ≈ **71.1 ms** (start value 0000H).
- ==**Longer delays repeat a shorter one**==: 1 s = 20 × 50 ms.

```c
void delay_1s(void)
{
    unsigned char k;
    for (k = 0; k < 20; k++)
        delay_50ms();     // TH0 = 0x4C, TL0 = 0x00 (practical 4)
}
```

### Q6. Compare software loop delay and timer delay. [2M]

| Point | Software loop | Timer |
|---|---|---|
| ==Accuracy== | Approximate | Exact |
| ==Depends on compiler?== | Yes | No |
| CPU during delay | Busy | Free (with an interrupt) |
| Hardware used | None | A timer |

## Key points

> [!important] Key points
> - Delay depends on crystal frequency, machine cycle (12 clocks on the classic 8051) and compiler.
> - Machine cycle at 11.0592 MHz = 1.085 µs.
> - Software loop: simple, approximate, compiler-dependent, CPU busy.
> - Timer delay: TMOD → load TH/TL → TR = 1 → wait TF → TR = 0, TF = 0.
> - Mode 1 start value = 65,536 − (delay ÷ 1.085 µs). 50 ms → 4C00H; 5 ms → EE00H.
> - Mode 1 maximum ≈ 71.1 ms; repeat for longer delays.

## Common mistakes

> [!warning] Common mistake
> **Loading 4608 (the number of counts) into TH0/TL0.** The timer counts **up** to the overflow, so load 65,536 − 4608 = 60,928 (EE00H), not 4608.

> [!warning] Common mistake
> **Using a 12 MHz formula with an 11.0592 MHz crystal.** At 12 MHz one count is 1 µs, at 11.0592 MHz it is 1.085 µs. Always use the crystal actually fitted.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 7 (time delay in 8051 C) and Ch. 9 (timer programming) (verify).
- Intel, *MCS-51 Microcontroller Family User's Manual*, timer/counters (verify).
