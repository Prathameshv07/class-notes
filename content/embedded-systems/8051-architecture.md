---
id: 8051-architecture
title: 8051 Architecture and Hardware Components
subject: embedded-systems
unit: 3
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 2 (verify)"
  - "Intel, MCS-51 Microcontroller Family User's Manual, architecture and memory organisation (verify)"
  - "Ajay V. Deshmukh, Microcontrollers: Theory and Applications, Tata McGraw Hill, Ch. 2 (verify)"
---

## Why should you care?

In practical 1 you wrote `P1 = sum;` and the result appeared on eight pins. In practical 4 you wrote `TH0 = 0x4C;` and a timer started counting. Those names are not magic: each one is a register inside the 8051, at a fixed address.

To write correct programs, choose the right variables and debug strange results (like the overflow in practical 3), you need a mental picture of what is inside the chip: the CPU and its registers, the memory map, and where each peripheral sits. That picture is the 8051 architecture, and it is one of the most-asked exam questions in this subject.

## In one line

The 8051 architecture is an 8-bit CPU (ALU, accumulator A, register B, PSW) with a 16-bit program counter and data pointer, connected by an internal bus to 4 KB ROM, 128 bytes of RAM, special function registers, two timers, a serial port, an interrupt controller and four I/O ports, all on one chip with separate program and data memory (Harvard architecture).

## Diagram

```mermaid
flowchart TB
  accTitle: 8051 internal block diagram
  accDescr: The oscillator and timing block drives the CPU. The CPU contains the ALU, accumulator, B register and PSW, and uses the program counter and data pointer. An internal bus connects the CPU to 4 KB ROM, 128 bytes RAM, the special function registers, Timer 0 and Timer 1, the serial port, the interrupt control and the four ports P0 to P3. Bus control signals ALE, PSEN and EA manage external memory.
  OSC[Oscillator and timing, XTAL1 XTAL2] --> CPU
  subgraph CPU[CPU]
    ALU[ALU] --- ACC[Accumulator A, B] --- PSW[PSW flags]
  end
  CPU --- PC[PC 16-bit, DPTR 16-bit, SP]
  CPU <--> BUS((Internal 8-bit bus))
  BUS <--> ROM[4 KB ROM, code]
  BUS <--> RAM[128 B RAM]
  BUS <--> SFR[SFRs 80H to FFH]
  BUS <--> T[Timer 0, Timer 1]
  BUS <--> S[Serial port]
  BUS <--> INT[Interrupt control]
  BUS <--> P[Ports P0 P1 P2 P3]
  BUS <--> BC[Bus control: ALE, PSEN, EA]
```

## Analogy and real-life example

### Analogy

A small shop. The **shopkeeper** is the CPU: he does the calculations (ALU) on the counter in front of him (accumulator). His **notebook of daily orders** is the ROM: written once, read every day. The **scratch pad** beside the counter is the RAM. The **wall of labelled switches and meters** (lights, fan, cash drawer) is the SFR area: each switch has a fixed place and a name. The **four doors** of the shop are the four I/O ports.

### Real system: a digital weighing scale

In a shop's weighing scale, the program (read the load cell, convert, show the weight, add the price) sits in ROM. The current weight and price are in RAM. A timer refreshes the display, the serial port can send the bill to a printer, and the ports drive the display and read the keypad: every block of the architecture is in use.

## Explained

### Q1. Draw and explain the block diagram of the 8051. ⭐

==The 8051 has an 8-bit CPU, 4 KB ROM, 128 bytes RAM, two timers, a serial port, interrupt control and four I/O ports, connected by an internal bus.==

- ==**CPU:**== ALU for arithmetic and logic; A and B hold operands and results; PSW holds flags.
- ==**Program counter (PC):**== 16-bit; holds the address of the next instruction in code memory (up to 64 KB).
- ==**ROM (4 KB):**== the program; **RAM (128 bytes):** variables, stack, register banks.
- ==**Timers 0 and 1:**== 16-bit timer/counters for delays and counting pulses.
- ==**Serial port, interrupt control, ports P0–P3**== connect the chip to the outside world.
- ==**Oscillator:**== crystal on XTAL1, XTAL2; one machine cycle = 12 clock periods.

### Q2. Explain the important registers of the 8051. ⭐

| Register | Size | Use |
|---|---|---|
| ==A (accumulator)== | 8-bit | Main register for arithmetic, logic and data transfer |
| ==B== | 8-bit | Used with A in multiply (MUL AB) and divide (DIV AB) |
| ==PSW== | 8-bit | Flags: carry, auxiliary carry, overflow, parity, register bank select |
| ==PC== | 16-bit | Address of the next instruction; 0000H after reset |
| ==DPTR== (DPH, DPL) | 16-bit | Points to external data memory or tables in code memory |
| ==SP== | 8-bit | Stack pointer; 07H after reset, so the stack starts at 08H |
| R0–R7 | 8-bit each | General-purpose registers in the selected bank |

### Q3. Explain the PSW (program status word). ⭐

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| Flag | CY | AC | F0 | RS1 | RS0 | OV | – | P |

- ==**CY (carry):**== set when an addition carries out of bit 7 (or a subtraction borrows).
- ==**AC (auxiliary carry):**== carry from bit 3 to bit 4; used in BCD arithmetic.
- ==**F0:**== a general flag for the programmer.
- ==**RS1, RS0:**== select register bank 0, 1, 2 or 3.
- ==**OV (overflow):**== set when a signed result is too large for 8 bits.
- ==**P (parity):**== 1 if the accumulator holds an odd number of 1s.

### Q4. Explain the internal RAM organisation of the 8051. ⭐

| Address | Area | Use |
|---|---|---|
| ==00H–1FH== | 4 register banks × 8 bytes | R0–R7 of bank 0, 1, 2, 3 (bank chosen by RS1, RS0) |
| ==20H–2FH== | Bit-addressable area, 16 bytes | 128 single bits (bit addresses 00H–7FH) for flags |
| ==30H–7FH== | Scratch pad, 80 bytes | General variables and the stack |
| ==80H–FFH== | Special function registers | Only the defined addresses: A (E0H), B (F0H), P0 (80H), P1 (90H), P2 (A0H), P3 (B0H), TMOD (89H), TCON (88H) … |

==After reset the stack pointer is 07H==, so the first push goes to 08H, which is inside bank 1. Programs that use bank 1 move the stack higher (for example SP = 2FH).

### Q5. What is Harvard architecture? Why is the 8051 called a Harvard machine? [2M]

- ==**Harvard architecture uses separate memory spaces for program and data**==, with separate address ranges and access signals.
- ==**8051:**== code memory (ROM, up to 64 KB, read with PSEN) and data memory (RAM, up to 64 KB external, read with RD and written with WR) are separate.
- ==**Benefit:**== the program cannot be overwritten by a data write, which suits fixed firmware.

### Q6. What happens when the 8051 is reset? [2M]

- ==**RST (pin 9) held high for at least two machine cycles**== resets the chip.
- ==**PC becomes 0000H**==, so execution starts at the first instruction in ROM.
- ==**SP becomes 07H and all ports FFH**==; A, B, PSW and DPTR = 00H; internal RAM contents are not changed.

## Key points

> [!important] Key points
> - Blocks: 8-bit CPU (ALU, A, B, PSW), PC, DPTR, SP, 4 KB ROM, 128 B RAM, SFRs, 2 timers, serial port, interrupt control, P0–P3, oscillator.
> - Machine cycle = 12 clock periods (1.085 µs at 11.0592 MHz).
> - PSW: CY, AC, F0, RS1, RS0, OV, –, P.
> - RAM: 00–1FH register banks; 20–2FH bit-addressable; 30–7FH scratch pad; 80–FFH SFRs.
> - Harvard: separate code (PSEN) and data (RD, WR) spaces, 64 KB each.
> - Reset: PC = 0000H, SP = 07H, ports = FFH.

## Common mistakes

> [!warning] Common mistake
> **Saying the 8051 has 256 bytes of RAM because the internal addresses go up to FFH.** Only 00H–7FH is general RAM (128 bytes); 80H–FFH holds the special function registers. The 8052 is the one with 256 bytes.

> [!warning] Common mistake
> **Forgetting that RS1 and RS0 select the register bank.** R0 in bank 0 is address 00H, but R0 in bank 2 is address 10H. A program that changes banks without knowing this reads the wrong data.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 2 (8051 architecture, registers, PSW, RAM organisation) (verify).
- Intel, *MCS-51 Microcontroller Family User's Manual*, architecture and memory organisation (verify).
- Ajay V. Deshmukh, *Microcontrollers: Theory and Applications*, Tata McGraw Hill, Ch. 2 (verify).
