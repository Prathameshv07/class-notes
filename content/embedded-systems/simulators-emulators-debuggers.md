---
id: simulators-emulators-debuggers
title: Simulators, Emulators and Debugging Tools
subject: embedded-systems
unit: 4
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Shibu K V, Introduction to Embedded Systems, McGraw Hill, Ch. 13, simulators, emulators and debugging (verify)"
  - "Raj Kamal, Embedded Systems: Architecture, Programming and Design, Tata McGraw Hill, Ch. 12 (verify)"
  - "Arm Keil, µVision User's Guide: simulation and target debugging (keil.com)"
---

## Why should you care?

In practicals 1–10 you never touched a real 8051 chip: Keil's simulator and Proteus ran every program. That is a simulator at work. In industry, engineers also need to see inside a real chip on a real board, stop it mid-instruction and read its registers while the motor it controls is actually turning.

Each tool for testing firmware (simulator, emulator, debugger, logic analyzer) answers a different question at a different cost. Knowing which tool to reach for saves days, and the differences between them are a standard exam question.

## In one line

A simulator imitates the target processor in software on the PC (no hardware needed), an in-circuit emulator replaces or mirrors the real processor on the target board to give full hardware-level control, and debugging tools (software debuggers, on-chip debug through JTAG/SWD, monitors, logic analyzers and oscilloscopes) let engineers stop, inspect and measure firmware as it runs.

## Diagram

```mermaid
flowchart LR
  accTitle: Where each debugging tool sits
  accDescr: A simulator runs entirely on the PC with no target hardware. An in-circuit emulator plugs into the target board in place of, or alongside, the processor and connects to the PC. On-chip debugging uses a small debug probe through a JTAG or SWD port. Logic analyzers and oscilloscopes measure signals on the board's pins.
  PC[Host PC: IDE and debugger] --> SIM[Simulator: software only]
  PC --> ICE[In-circuit emulator] --> B[Target board]
  PC --> PR[Debug probe: JTAG / SWD] --> B
  LA[Logic analyzer, oscilloscope] --> B
```

## Analogy and real-life example

### Analogy

Learning to fly. A **flight simulator** lets a trainee practise everything on the ground, safely and cheaply, but it is not a real aircraft. An **instructor sitting in the cockpit with dual controls** (emulator) is in the real plane and can take over and see everything. A **flight data recorder** (logic analyzer) records exactly what happened, second by second, for later study.

### Real system: testing a motor controller

A team building a ceiling-fan speed controller first tests its timing logic in the Keil simulator. On the first boards, they use an on-chip debug probe to stop the processor and read the speed variable while the fan spins. When the speed jumps randomly, an oscilloscope on the PWM pin shows electrical noise on the zero-crossing signal, something no simulator could have shown.

## Explained

### Q1. What is a simulator? Give its advantages and limitations. ⭐

==A simulator is software that imitates the target processor and its peripherals on the host PC, so firmware can be run and debugged without any target hardware.==

| Advantages | Limitations |
|---|---|
| ==No hardware needed==; start before boards exist | ==Not real time==: often slower than the real chip |
| Cheap, safe, easy to repeat | ==Real-world signals== (noise, sensor behaviour) are not modelled |
| Full view of registers, memory, peripherals | ==External hardware== must be modelled or is missing |
| Breakpoints and stopwatch timing (practical 3) | Hardware faults cannot be found |

Examples: **Keil µVision simulator**, Proteus (circuit and microcontroller), SDCC's s51.

### Q2. What is an in-circuit emulator (ICE)? ⭐

==An in-circuit emulator is a hardware tool that takes the place of (or connects to) the target processor on the real board and lets the engineer control and observe it from the PC.==

- ==**Real hardware, real time**==: the program runs on the actual board with real signals.
- ==**Full control**==: run, stop, single-step, breakpoints, read and change registers and memory.
- ==**Trace memory**==: records the instructions executed before a fault.
- ==**Drawbacks**==: expensive, and specific to one processor family.

### Q3. Differentiate between a simulator and an emulator. ⭐ [2M]

| Point | Simulator | Emulator |
|---|---|---|
| ==Nature== | Software only | Hardware (with software) |
| ==Target board== | Not needed | Needed |
| ==Speed== | Usually not real time | Real time |
| Real signals | No | Yes |
| ==Cost== | Low or free | High |
| Stage used | Early development | Integration and hardware debugging |

### Q4. Explain the debugging tools used in embedded development. ⭐

- ==**Software debugger (in the IDE):**== breakpoints, stepping, watch windows, with the simulator or target.
- ==**On-chip debugging (JTAG, SWD, BDM):**== the chip has debug hardware inside; a cheap probe connects it to the PC. The modern replacement for an ICE.
- ==**Monitor program (ROM monitor):**== a small program in the target's memory that talks to the PC over a serial port to load and debug code.
- ==**In-system programming (ISP):**== reprogramming the chip on the board, for quick test cycles (AT89S52 supports ISP).
- ==**Logic analyzer:**== captures many digital signals at once to check timing and protocols (UART, I²C, SPI).
- ==**Oscilloscope:**== shows the actual voltage waveform on a pin: noise, rise time, signal levels.

### Q5. Which tool would you use in each stage of development? [2M]

- ==**Before hardware exists:**== simulator.
- ==**First boards, firmware bugs:**== on-chip debugger or emulator.
- ==**Timing or protocol problems:**== logic analyzer.
- ==**Electrical problems (noise, wrong levels):**== oscilloscope and multimeter.

## Key points

> [!important] Key points
> - Simulator: software model of the target on the PC; no hardware, cheap; not real time, no real signals.
> - In-circuit emulator: hardware replacing/mirroring the processor on the real board; real time, full control, trace; costly.
> - On-chip debugging (JTAG/SWD/BDM): debug hardware inside the chip + cheap probe; modern standard.
> - Other tools: ROM monitor, ISP, logic analyzer (many digital signals, protocols), oscilloscope (voltage waveforms).
> - Simulator early → debugger/emulator on boards → logic analyzer for timing → oscilloscope for electrical issues.

## Common mistakes

> [!warning] Common mistake
> **Saying an emulator is "a better simulator".** A simulator is pure software and needs no board; an emulator is hardware that works on the real board in real time. They are different tools for different stages.

> [!warning] Common mistake
> **Trusting the simulator completely.** A program that works in Keil can still fail on the board because of switch bounce, noise, wrong wiring or current limits. Always test on real hardware before release.

## Sources

- Shibu K V, *Introduction to Embedded Systems*, McGraw Hill, Ch. 13, simulators, emulators, debugging tools (verify).
- Raj Kamal, *Embedded Systems: Architecture, Programming and Design*, Tata McGraw Hill, Ch. 12, testing, simulation and debugging (verify).
- Arm Keil, *µVision User's Guide*, simulation and target debugging (keil.com).
