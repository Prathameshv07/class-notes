---
id: os-basics-and-types
title: Operating System Basics and Types of Operating Systems
subject: embedded-systems
unit: 4
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Shibu K V, Introduction to Embedded Systems, McGraw Hill, Ch. 10 (verify)"
  - "Raj Kamal, Embedded Systems: Architecture, Programming and Design, Tata McGraw Hill, Ch. 8 (verify)"
  - "Abraham Silberschatz, Peter Galvin and Greg Gagne, Operating System Concepts, Wiley, Ch. 1 (verify)"
---

## Why should you care?

Your 8051 programs have no operating system: one super loop does everything. That works for an LED blinker. But a car's engine controller must read sensors every millisecond, fire injectors at exact moments, talk to the dashboard and log faults, all at the same time and all on time.

Writing that as one loop becomes impossible. Products like this use an operating system, often a special kind called a real-time operating system (RTOS). Before you can understand an RTOS, you need to know what any operating system does and what kinds there are.

## In one line

An operating system (OS) is system software that manages a computer's hardware and provides services to application programs, with a kernel at its core handling processes, memory, I/O and time; operating systems are broadly general-purpose (GPOS, for flexibility and throughput, such as Windows and Linux) or real-time (RTOS, for predictable timing, such as FreeRTOS and VxWorks).

## Diagram

```mermaid
flowchart TB
  accTitle: Layers of a system with an operating system
  accDescr: Applications sit on top and call the operating system through system calls. The OS kernel provides process management, memory management, I/O and device management, file management and time management. Device drivers connect the kernel to the hardware at the bottom.
  APP[Applications] --> API[System calls / API]
  API --> K[Kernel]
  K --> PM[Process management]
  K --> MM[Memory management]
  K --> IO[I/O and device management]
  K --> FM[File management]
  K --> TM[Time management]
  PM & MM & IO & FM & TM --> DRV[Device drivers]
  DRV --> HW[Hardware]
```

## Analogy and real-life example

### Analogy

A hotel manager. Guests (applications) do not walk into the kitchen or the laundry themselves; they ask the reception (system calls). The manager (kernel) decides who gets which room (memory), in what order staff serve guests (scheduling), and who may use the lift and the hall (devices). A **general** hotel manager tries to keep everyone reasonably happy. A **hospital emergency ward manager** (RTOS) has one rule above all: the most urgent case is handled within a fixed time, every time.

### Real system: a smartphone and its modem

A smartphone runs two OSes. Android (a GPOS) runs apps, where a short pause is acceptable. The baseband modem chip inside runs an RTOS, because radio timing slots of a fraction of a millisecond must never be missed, or the call drops.

## Explained

### Q1. What is an operating system? What are its functions? ⭐

==An operating system is system software that acts as a bridge between the user applications and the hardware, managing resources and providing services.==

- ==**Process management:**== creating, scheduling and ending tasks (processes).
- ==**Memory management:**== giving memory to tasks and protecting one task's memory from another.
- ==**I/O and device management:**== controlling devices through drivers.
- ==**File management:**== storing and organising files (not always present in small embedded systems).
- ==**Time management:**== system clock, timers and delays for tasks.
- ==**Protection and interrupt handling:**== safe access to resources; responding to hardware events.

### Q2. What is a kernel? Differentiate between monolithic and microkernel. ⭐

==The kernel is the core of the OS that runs with full hardware access and provides the basic services to all other software.==

| Point | Monolithic kernel | Microkernel |
|---|---|---|
| ==Services== | All OS services run inside the kernel | Only essentials (scheduling, IPC, memory) in the kernel; others run as separate servers |
| ==Speed== | Fast: no message passing | Slower: services talk by messages |
| ==Reliability== | One faulty driver can crash the system | A faulty service can be restarted alone |
| Examples | Linux, MS-DOS | QNX, Minix |

### Q3. What are the types of operating systems? ⭐

- ==**General-purpose OS (GPOS):**== for PCs, laptops and phones; aims at flexibility and good average performance; timing not guaranteed. Examples: Windows, Linux, Android.
- ==**Real-time OS (RTOS):**== for systems with deadlines; guarantees predictable (deterministic) response. Examples: FreeRTOS, VxWorks, QNX, µC/OS-II.
- ==**Other classifications**== by use: batch, multi-programming, multitasking (time-sharing), multi-user, distributed and network OS.

### Q4. Differentiate between a GPOS and an RTOS. ⭐

| Point | GPOS | RTOS |
|---|---|---|
| ==Goal== | Throughput and fairness | Meeting deadlines (predictability) |
| ==Scheduling== | Fair share, time-sliced | Priority-based, pre-emptive |
| ==Response time== | Varies; not guaranteed | Bounded; deterministic |
| ==Size== | Large (GB) | Small (KB) |
| Used in | PCs, servers, phones (apps) | Engine control, medical devices, avionics, modems |
| Examples | Windows, Linux | FreeRTOS, VxWorks, QNX |

### Q5. What is a task (process) and what are its states? [2M]

- ==**A task is a program in execution**== with its own code, stack and data, managed by the OS.
- ==**States:**== **Ready** (waiting for the CPU), **Running** (on the CPU), **Blocked/Waiting** (waiting for an event such as a timer or input), and Created/Terminated.
- ==**The scheduler**== decides which ready task runs next.

## Key points

> [!important] Key points
> - OS: system software between applications and hardware; manages processes, memory, I/O, files, time, protection.
> - Kernel: core of the OS. Monolithic (all services inside, fast, Linux) vs microkernel (minimal kernel, services as servers, reliable, QNX).
> - Types: GPOS (Windows, Linux, Android) and RTOS (FreeRTOS, VxWorks, QNX, µC/OS-II); also batch, multitasking, multi-user, distributed.
> - GPOS: throughput, fairness, unbounded timing. RTOS: deadlines, priority pre-emption, deterministic timing, small size.
> - Task states: ready, running, blocked.

## Common mistakes

> [!warning] Common mistake
> **Thinking "real-time" means "very fast".** An RTOS is about being **predictable**: a response always within a known maximum time. A fast GPOS can still miss a deadline occasionally; an RTOS must not.

> [!warning] Common mistake
> **Saying every embedded system has an OS.** Many simple ones (like our 8051 practicals) run a super loop with no OS at all. An OS or RTOS is used when the number of tasks and deadlines grows.

## Sources

- Shibu K V, *Introduction to Embedded Systems*, McGraw Hill, Ch. 10, "Real-time operating system based embedded system design": OS basics, types of OS, tasks and process states (verify).
- Raj Kamal, *Embedded Systems: Architecture, Programming and Design*, Tata McGraw Hill, Ch. 8, operating system services (verify).
- Abraham Silberschatz, Peter Galvin and Greg Gagne, *Operating System Concepts*, Wiley, Ch. 1 (verify).
