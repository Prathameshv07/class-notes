---
id: 8051-family-overview
title: Overview of the 8051 Family
subject: embedded-systems
unit: 3
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 1 (verify)"
  - "Ajay V. Deshmukh, Microcontrollers: Theory and Applications, Tata McGraw Hill, Ch. 1 (verify)"
  - "Microchip (Atmel), AT89C51 and AT89S52 datasheets"
---

## Why should you care?

Open a TV remote, a digital weighing scale, an inverter's control board or an old washing machine controller, and there is a good chance you will find a chip whose design started in 1980: the Intel 8051.

More than 40 years later, dozens of companies still make chips that run the same 8051 instructions. A student who learns one of them can program all of them, which is why almost every Indian university, including ours, teaches embedded systems with the 8051. All our practicals use one family member, the AT89C51.

## In one line

The 8051 family is a group of 8-bit microcontrollers, started by Intel in 1980 and now made by many manufacturers, that all share the same core and instruction set but differ in on-chip ROM type and size, RAM size, timers and extra peripherals.

## Diagram

```mermaid
flowchart TB
  accTitle: The 8051 family tree
  accDescr: Intel's 8051 is the original. Intel's own variants are the 8031 without ROM, the 8751 with UV-EPROM, and the 8052 with more ROM, RAM and a third timer. Other makers produce compatible chips: Atmel AT89C51 and AT89S52 with flash, Dallas DS89C4x0 with a faster core, and NXP P89V51 with large flash.
  I[Intel 8051, 1980: 4 KB ROM, 128 B RAM, 2 timers]
  I --> A[8031: no ROM]
  I --> B[8751: 4 KB UV-EPROM]
  I --> C[8052: 8 KB ROM, 256 B RAM, 3 timers]
  I --> D[Compatible chips from other makers]
  D --> E[Atmel AT89C51, AT89S52: flash]
  D --> F[Dallas DS89C4x0: faster core]
  D --> G[NXP P89V51: up to 64 KB flash]
```

## Analogy and real-life example

### Analogy

Think of a car model such as a popular hatchback sold in petrol, diesel and CNG versions, with different trim levels. The steering, pedals and gear pattern are the same in all of them, so anyone who can drive one can drive the others. The 8051 core and instruction set are the "controls"; ROM type, memory size and extra features are the "versions".

### Real system: one program, three chips

A small company makes a digital temperature controller. It first used the AT89C51 (4 KB flash). When the program grew, it moved to the AT89S52 (8 KB flash, in-system programming) and later to a P89V51 with 64 KB flash for a version with more menus. The same C program, recompiled, ran on all three, because they are all 8051-compatible.

## Explained

### Q1. What is the 8051 microcontroller? ⭐ [2M]

==The 8051 is an 8-bit microcontroller introduced by Intel in 1980, with CPU, ROM, RAM, timers, a serial port and I/O ports on one chip.==

- ==8-bit CPU==: it processes 8 bits of data at a time.
- ==On-chip memory==: 4 KB ROM for the program and 128 bytes RAM for data.
- ==On-chip peripherals==: two 16-bit timers, one serial port, four 8-bit I/O ports and five interrupt sources.

### Q2. State the features of the 8051. ⭐

| Feature | 8051 |
|---|---|
| ==CPU== | 8-bit |
| ==On-chip ROM== | 4 KB |
| ==On-chip RAM== | 128 bytes |
| ==Timers== | 2 (16-bit) |
| ==I/O pins== | 32 (four 8-bit ports) |
| Serial port | 1 (full duplex UART) |
| Interrupt sources | 5 (6 counting reset) |
| External memory | Up to 64 KB code and 64 KB data |
| Package | 40-pin DIP |

### Q3. Compare the 8051, 8052 and 8031. ⭐

| Feature | 8051 | 8052 | 8031 |
|---|---|---|---|
| ==On-chip ROM== | 4 KB | 8 KB | None (external ROM needed) |
| ==On-chip RAM== | 128 bytes | 256 bytes | 128 bytes |
| ==Timers== | 2 | 3 | 2 |
| I/O pins | 32 | 32 | 32 |
| Serial port | 1 | 1 | 1 |
| Interrupt sources | 6 | 8 | 6 |

==The 8052 is a superset of the 8051==: every 8051 program runs on an 8052. ==The 8031 is a ROM-less 8051==, so its program must be stored in an external ROM chip.

### Q4. Name the types of 8051 by on-chip program memory. ⭐

- ==**Mask ROM (8051):**== the program is fixed at the factory; cheapest in very large quantities.
- ==**UV-EPROM (8751):**== erased by ultraviolet light through a quartz window (about 20 minutes), then reprogrammed.
- ==**Flash (AT89C51, AT89S52):**== erased and rewritten electrically in seconds; the usual choice today.
- ==**NV-RAM (Dallas DS5000):**== battery-backed RAM that keeps the program when power is off and can be changed one byte at a time.
- ==**ROM-less (8031):**== no on-chip program memory; uses external ROM.

### Q5. Name some 8051-compatible chips from other manufacturers. [2M]

- ==**Atmel (now Microchip) AT89C51 / AT89S52:**== 4 KB / 8 KB flash; the AT89S52 adds in-system programming and a watchdog timer.
- ==**Dallas (now Maxim) DS89C4x0:**== a faster core that needs fewer clock cycles per instruction.
- ==**NXP (Philips) P89V51RD2:**== up to 64 KB flash, used in many college lab kits.
- ==**Silicon Labs C8051F series:**== 8051 core with built-in ADC and DAC.

### Q6. Why is the 8051 still taught and used? ⭐

- ==**Simple, well-documented architecture**==: easy to learn registers, ports and timers.
- ==**One instruction set across makers**==: skills and code carry over to many chips.
- ==**Low cost and wide availability**==, with free tools (Keil evaluation, SDCC) and simulators (Proteus).
- ==**Still used**== in remote controls, smart meters, small appliances and as a core inside larger chips such as USB and wireless controllers.

## Key points

> [!important] Key points
> - 8051: Intel, 1980; 8-bit CPU, 4 KB ROM, 128 B RAM, 2 timers, 1 serial port, 32 I/O pins, 5 interrupt sources, 40-pin DIP.
> - 8052: 8 KB ROM, 256 B RAM, 3 timers (superset of 8051). 8031: no ROM.
> - Program-memory types: mask ROM, UV-EPROM (8751), flash (AT89C51), NV-RAM (DS5000), ROM-less (8031).
> - Compatible makers: Atmel/Microchip, Dallas/Maxim, NXP, Silicon Labs.
> - All share the same core and instruction set, so programs carry over.

## Common mistakes

> [!warning] Common mistake
> **Saying the 8051 is a 16-bit processor because it has 16-bit registers.** The PC and DPTR are 16-bit (to address 64 KB), but the CPU and ALU work on 8 bits at a time, so the 8051 is an 8-bit microcontroller.

> [!warning] Common mistake
> **Writing "the 8031 has 4 KB ROM".** The 8031 has no on-chip ROM; that is its defining feature.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 1, "Overview of the 8051 family" (verify).
- Ajay V. Deshmukh, *Microcontrollers: Theory and Applications*, Tata McGraw Hill, Ch. 1 (verify).
- Microchip (Atmel), *AT89C51* and *AT89S52* datasheets, features.
