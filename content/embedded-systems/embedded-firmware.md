---
id: embedded-firmware
title: Embedded Firmware
subject: embedded-systems
unit: 1
type: theory
syllabus: [UITIV-005, UDSIV-005]
lectures: 0.5
status: draft
sources:
  - "Shibu K V, Introduction to Embedded Systems, McGraw Hill, Ch. 2 and Ch. 9, firmware design approaches and languages (verify)"
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 7 (verify)"
---

## Hook

Two washing machines from the same factory have identical motors, sensors and boards. One is sold as the basic model with 6 wash programs, the other as the premium model with 12 programs and a quick wash. The only difference is the **program stored inside the chip**. That program is **firmware**: hardware decides what a device **can** do; firmware decides what it **does**.

## Explained

### Q1. What is embedded firmware? In which languages is it written? ⭐

==Firmware is the program stored in an embedded system's non-volatile memory that controls its hardware to perform its specific task.==

- ==**Non-volatile:**== kept in ROM or flash when power is off; runs as soon as the device is switched on.
- ==**Written by the manufacturer,**== not the user, for one fixed function.
- ==**Talks directly to the hardware:**== port pins, timers, displays (no operating system in between on small systems).
- ==**Assembly language:**== the processor's own mnemonics (MOV, ADD); smallest and fastest code, but hard to write and to move to another chip.
- ==**Embedded C (most common):**== C plus extensions for registers and pins; faster to write, readable, portable.
- ==**Mixed:**== C with a few assembly parts where speed matters.

```flow
file-code: Write in Embedded C -> settings: Cross compiler (Keil C51) -> file-output: HEX file -> upload: Programmer writes flash -> play: Runs at power-on
```

**Everyday example:** a TV remote's firmware is a few KB in flash; when you press a key it sends that key's code, and it never needs updating.

### Q2. Explain the two approaches to designing embedded firmware. ⭐

==Embedded firmware is designed either as a super loop (no operating system) or on top of an operating system (RTOS or embedded OS).==

- ==**Super loop:**== after setting up the hardware, `main()` runs one infinite loop that repeats a fixed list of tasks.
- ==**Super loop strengths:**== simple, small, predictable; suits small systems (8051, calculators, toys).
- ==**Super loop weakness:**== if one task takes long, all the others wait.
- ==**OS-based:**== an RTOS (FreeRTOS) or embedded OS (embedded Linux) schedules several tasks by priority.
- ==**OS-based suits complex systems**== that must do many things on time (phones, routers, cars), at the cost of more memory and complexity.
- ==**Never ends:**== in both, the firmware runs as long as the device is powered; there is no OS to "return" to on an 8051.

```mermaid
flowchart LR
  accTitle: Super-loop firmware
  accDescr: At power-on the firmware sets up ports, timers and the serial port once, then repeats forever: read keypad and sensors, decide, update display and actuators.
  P["Power-on"] --> I["Set up ports, timers, serial (once)"]
  I --> R["Read keypad, sensors"] --> D["Decide"] --> U["Update display, actuators"] --> R
```

**Everyday example:** a microwave oven runs a super loop (read keys, count down, run the magnetron); a smartphone runs an OS because calls, music and apps must all run at once.

## Quick quiz

### Q3. How is firmware different from application software on a PC?

> [!answer]- Answer
> Firmware is stored in ROM or flash inside the device, installed by the manufacturer, does one fixed job, accesses the hardware directly, is small (KB to a few MB), is rarely updated and never ends (infinite loop). PC application software is stored on a disk, installed by the user, does any task, reaches hardware through the operating system, is large, is updated often and closes when the user exits.

## Summary

- **Firmware:** the program in non-volatile memory (ROM/flash) that makes the hardware do its one job.
- Languages: assembly (smallest, fastest), **Embedded C** (most common), or a mix.
- Design: **super loop** for small systems; **RTOS/OS-based** for complex systems with many timed tasks.
- Path into the chip: Embedded C → cross compiler → HEX file → programmer → flash.
- **Mistake to avoid:** thinking `main()` should end. Firmware never ends; it runs in an infinite loop.
