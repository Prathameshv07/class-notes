---
id: embedded-program-structure
title: Structure of Embedded Programs and the Infinite Loop
subject: embedded-systems
unit: 4
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Michael Barr, Programming Embedded Systems in C and C++, O'Reilly, Ch. 2 (verify)"
  - "Shibu K V, Introduction to Embedded Systems, McGraw Hill, Ch. 9, super loop based approach (verify)"
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 7 (verify)"
---

## Why should you care?

Every program you wrote in practicals 1–10 ended with `while (1)`. In a PC program, an endless loop is a bug: the program hangs and you press Ctrl+C. In an embedded program, it is the most important line.

A calculator, a set-top box or an ECG monitor must keep working from power-on until power-off. There is no operating system to return to and no user to restart the program. Knowing the standard structure of an embedded program, and why it is built around an infinite loop, makes every program you write easier to read, test and extend.

## In one line

An embedded program has a fixed structure (header files and definitions, global variables, functions, and a `main` that first initialises the hardware and then runs an infinite "super loop" that reads inputs, processes them and updates outputs), because firmware must run for as long as the device is powered.

## Diagram

```mermaid
flowchart TB
  accTitle: Structure of an embedded program
  accDescr: At power-on or reset the program starts, initialises the ports, timers, serial port and variables once, then enters an infinite super loop that reads inputs, processes data and updates outputs, repeating forever. Interrupt service routines run when an interrupt occurs and then return to the loop.
  P[Power-on / reset] --> I[Initialise ports, timers, serial, variables]
  I --> L1[Read inputs]
  L1 --> L2[Process]
  L2 --> L3[Update outputs]
  L3 --> L1
  ISR[Interrupt service routine] -. returns to .-> L1
```

```flow
power: Power-on -> settings: Initialise once -> scan: Read inputs -> cpu: Process -> lightbulb: Update outputs
```

## Analogy and real-life example

### Analogy

A security guard's night duty. At the start of the shift he does the set-up once: collects the keys, switches on the lights, signs the register (initialisation). Then, all night, he repeats the same round: check the gate, check the doors, check the cameras, write the log, and start again (super loop). If the alarm rings, he goes to it immediately and then returns to his round (interrupt).

### Real system: a digital weighing scale

At power-on, the scale's firmware sets up the ADC, display and keypad, and sets the tare to zero. Its super loop then reads the load cell, converts it to grams, checks the "tare" key, and updates the display, about ten times a second, until the scale is switched off.

## Explained

### Q1. Explain the structure of an embedded C program. ⭐

==An embedded C program has header files and definitions, global declarations, functions, and a main function with initialisation followed by an infinite loop.==

```c
#include <reg51.h>               // 1. headers: SFR names
#define ON 0                     //    definitions and constants
sbit LED = P1^0;                 // 2. global declarations: pins, variables
unsigned char count = 0;

void delay_ms(unsigned int ms);  // 3. function prototypes

void main(void)
{
    P1 = 0xFF;                   // 4. initialisation: runs once
    while (1)                    // 5. super loop: runs forever
    {
        LED = ON;  delay_ms(500);
        LED = !ON; delay_ms(500);
    }
}

void delay_ms(unsigned int ms)   // 6. function definitions
{
    unsigned int i, j;
    for (i = 0; i < ms; i++)
        for (j = 0; j < 1275; j++);
}
```

### Q2. Why does an embedded program use an infinite loop? ⭐

- ==**The device must work as long as it is powered**==: a washing machine or a remote does its job again and again.
- ==**There is no operating system to return to**==: if `main` ended, the CPU would run whatever bytes follow the program in memory (in many compilers it simply restarts or halts).
- ==**The loop keeps checking inputs and updating outputs**==, so the system responds to the user and the environment at all times.

### Q3. What is a super loop? Give its advantages and disadvantages. ⭐

==A super loop is an infinite loop in `main` that calls all the tasks one after another, in a fixed order, forever.==

| Advantages | Disadvantages |
|---|---|
| ==Simple to write and understand== | ==A slow task delays all others== |
| No OS needed: small memory, low cost | Hard to meet strict deadlines |
| Easy to test task by task | One task stuck (waiting forever) hangs the whole system |
| Predictable order of tasks | Adding many tasks makes timing hard to manage |

==Super loops suit simple systems== (toys, remotes, small controllers); complex systems with deadlines use interrupts or an RTOS.

### Q4. How do interrupts improve a super-loop program? [2M]

- ==**Urgent events are handled at once**==: an interrupt service routine (ISR) runs as soon as, for example, a key is pressed or a byte arrives on the serial port.
- ==**The loop does the routine work**==; the ISR does the urgent work and returns. This is the **foreground/background** structure.
- ==**Keep ISRs short**==: set a flag or store a byte, and let the loop do the rest.

### Q5. What is done in the initialisation part of an embedded program? [2M]

- ==**Ports:**== set directions (write 1 to inputs) and safe output states (motors and relays off).
- ==**Peripherals:**== timer modes (TMOD), serial port (SCON, baud rate), interrupts (IE).
- ==**Variables:**== counters, flags and buffers set to starting values.
- ==**Safety:**== enable the watchdog, if used.

## Key points

> [!important] Key points
> - Structure: headers and definitions → globals (`sbit`, variables) → prototypes → `main` (initialise once, then infinite loop) → function definitions.
> - Infinite loop: the device must keep running; there is no OS to return to.
> - Super loop: tasks called in a fixed order forever. Simple and cheap, but a slow or stuck task delays all others.
> - Foreground/background: ISRs handle urgent events; the loop does routine work.
> - Initialise ports (safe states), peripherals, variables, watchdog.

## Common mistakes

> [!warning] Common mistake
> **Putting initialisation inside the loop.** Writing `TMOD = 0x01;` or `count = 0;` inside `while (1)` re-runs it on every pass, resetting counters and timers. Initialise once, before the loop.

> [!warning] Common mistake
> **A `while (1)` inside a task function.** The task never returns, so the super loop stops and every other task freezes (see practical 9). Only `main` has the endless loop.

## Sources

- Michael Barr, *Programming Embedded Systems in C and C++*, O'Reilly, Ch. 2 (the infinite loop) (verify).
- Shibu K V, *Introduction to Embedded Systems*, McGraw Hill, Ch. 9, "Super loop based approach" (verify).
- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 7 (verify).
