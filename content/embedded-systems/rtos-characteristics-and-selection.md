---
id: rtos-characteristics-and-selection
title: Real-Time Characteristics and Selection of an RTOS
subject: embedded-systems
unit: 4
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Shibu K V, Introduction to Embedded Systems, McGraw Hill, Ch. 10, real-time kernel and how to choose an RTOS (verify)"
  - "Raj Kamal, Embedded Systems: Architecture, Programming and Design, Tata McGraw Hill, Ch. 8 and 9 (verify)"
  - "Richard Barry, Mastering the FreeRTOS Real Time Kernel, freertos.org (verify)"
---

## Why should you care?

When a car crashes, the airbag controller must detect the impact and fire the airbag within about 30 milliseconds. Fire it at 300 ms and the passenger has already hit the steering wheel. The answer was correct, but too late, so it was wrong.

Systems where a late answer is a wrong answer are called real-time systems. They need software whose timing can be guaranteed, which is what a real-time operating system provides. Knowing what makes an OS "real-time", and how engineers choose one for a product, connects everything in this unit.

## In one line

A real-time system must produce correct results within fixed deadlines; an RTOS supports this through deterministic, priority-based pre-emptive scheduling with small, bounded interrupt latency and task-switch times, and an RTOS is selected by functional needs (processor support, memory, real-time performance, kernel services) and non-functional ones (cost, licence, tools, support, certification).

## Diagram

```mermaid
flowchart LR
  accTitle: Hard, firm and soft real-time systems
  accDescr: In a hard real-time system, missing a deadline is a failure, as in an airbag or pacemaker. In a firm real-time system, a late result is useless but not dangerous, as in a video frame. In a soft real-time system, a late result is still useful but quality drops, as in streaming audio or an ATM.
  RT[Real-time systems] --> H[Hard: missed deadline = failure. Airbag, pacemaker, ABS]
  RT --> F[Firm: late result is useless. Video frame, stock quote]
  RT --> S[Soft: late result less useful. Audio streaming, ATM]
```

> [!card] timer · Determinism
> The worst-case response time is known and guaranteed, not just the average.

> [!card] zap · Priority pre-emption
> A higher-priority task takes the CPU from a lower one at once.

> [!card] hourglass · Low, bounded latency
> Interrupt latency and task-switch time are small and have a fixed upper limit.

## Analogy and real-life example

### Analogy

A hospital. In the general OPD, patients are seen in turn, and a 30-minute wait is fine (GPOS). In the emergency ward, a heart-attack patient is seen within minutes, even if someone with a cut finger was there first (priority pre-emption), and the hospital promises a maximum waiting time for each category (determinism). A pacemaker is a hard real-time case; a delayed lab report is soft.

### Real system: ABS braking

An anti-lock braking system reads four wheel-speed sensors and controls brake pressure every few milliseconds. Its controller runs an RTOS (often one certified to the automotive standard ISO 26262) with the wheel-control task at the highest priority, so no lower task, such as logging or diagnostics, can ever delay it.

## Explained

### Q1. What is a real-time system? Differentiate between hard and soft real-time. ⭐

==A real-time system is one whose correctness depends on both the result and the time at which it is produced.==

| Point | Hard real-time | Soft real-time |
|---|---|---|
| ==Missed deadline== | System failure; may be dangerous | Reduced quality; still usable |
| ==Timing guarantee== | Must be met every time | Met most of the time |
| Examples | Airbag, pacemaker, ABS, flight control | Audio/video streaming, ATM, online booking |

A **firm** real-time system lies between: a late result is useless (discarded) but causes no harm, such as a dropped video frame.

### Q2. What are the characteristics of a real-time operating system? ⭐

- ==**Determinism:**== the worst-case time for every OS service and response is known.
- ==**Priority-based pre-emptive scheduling:**== the highest-priority ready task always runs, interrupting lower ones.
- ==**Low, bounded interrupt latency:**== the delay from an interrupt to its service routine is small and has a fixed maximum.
- ==**Fast, bounded context switch:**== switching from one task to another takes a short, known time.
- ==**Inter-task communication and synchronisation:**== semaphores, mutexes, queues, events, with priority inheritance to avoid priority inversion.
- ==**Small footprint:**== the kernel fits in a few KB, suitable for microcontrollers.

### Q3. Explain interrupt latency and context switch time. [2M]

- ==**Interrupt latency**== is the time from the moment an interrupt occurs to the start of its service routine. An RTOS keeps it small and bounded.
- ==**Context switch time**== is the time to save the running task's state (registers, stack pointer) and load the next task's state.
- ==**Both must have a known maximum**==, because they add to every deadline calculation.

### Q4. What factors are considered when selecting an RTOS? ⭐

==An RTOS is selected on functional requirements (what it must do technically) and non-functional requirements (cost, support and practical matters).==

**Functional**
- ==**Processor support:**== the RTOS must be ported to the chosen processor.
- ==**Memory requirement:**== kernel ROM and RAM size must fit the microcontroller.
- ==**Real-time capability:**== scheduling policy, interrupt latency, context switch time.
- ==**Kernel services:**== IPC, timers, memory management, networking (TCP/IP, CAN, USB) if needed.

**Non-functional**
- ==**Cost and licence:**== free/open source (FreeRTOS, MIT licence) or commercial with royalties (VxWorks, QNX).
- ==**Tools, support and certification:**== debugger and IDE support, vendor help, safety certification (DO-178C avionics, ISO 26262 automotive, IEC 62304 medical).

### Q5. Name some popular RTOSes and where they are used. [2M]

- ==**FreeRTOS:**== free, very small; IoT devices, ESP32, STM32 boards.
- ==**VxWorks:**== commercial; aerospace, defence, Mars rovers.
- ==**QNX:**== microkernel; car infotainment and digital dashboards.
- ==**µC/OS-II / µC/OS-III:**== certified for medical and avionics use; popular in teaching.
- ==**RTX51 Tiny:**== a very small Keil RTOS for the 8051.

## Key points

> [!important] Key points
> - Real-time: correct result **and** on time. Hard (miss = failure), firm (late = useless), soft (late = lower quality).
> - RTOS characteristics: determinism, priority pre-emptive scheduling, low bounded interrupt latency, fast bounded context switch, IPC and synchronisation, small footprint.
> - Selection, functional: processor support, memory, real-time capability, kernel services and networking.
> - Selection, non-functional: cost and licence, tools, vendor support, safety certification.
> - Examples: FreeRTOS, VxWorks, QNX, µC/OS, RTX51 Tiny (8051).

## Common mistakes

> [!warning] Common mistake
> **Classifying an ATM or a video player as hard real-time.** A slow ATM response is annoying but not a failure, so it is soft real-time. Hard real-time is where a missed deadline causes failure or danger.

> [!warning] Common mistake
> **Choosing an RTOS only on price.** A free RTOS that is not ported to your processor, does not fit its memory or lacks the safety certification your product needs will cost far more in the end.

## Sources

- Shibu K V, *Introduction to Embedded Systems*, McGraw Hill, Ch. 10, real-time kernel characteristics and "How to choose an RTOS" (functional and non-functional requirements) (verify).
- Raj Kamal, *Embedded Systems: Architecture, Programming and Design*, Tata McGraw Hill, Ch. 8 and 9, RTOS services (verify).
- Richard Barry, *Mastering the FreeRTOS Real Time Kernel*, freertos.org (verify).
