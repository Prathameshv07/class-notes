---
id: 8051-pins-and-ports
title: 8051 Pin Diagram, I/O Ports and Port Circuits
subject: embedded-systems
unit: 3
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 4 and Ch. 8 (verify)"
  - "Microchip (Atmel), AT89C51 datasheet, pin configuration and port descriptions"
  - "Intel, MCS-51 Microcontroller Family User's Manual, I/O port structure (verify)"
---

## Why should you care?

In practical 2, an LED stayed dark because one wire went to the wrong pin. In practical 5, switches on Port 0 gave random readings while the same switches on Port 2 worked perfectly.

Both problems come from the same gap: not knowing what each of the 40 pins does, and how the circuit behind each port pin behaves. Wiring a board, reading a schematic or answering "draw the pin diagram of the 8051" all need this knowledge.

## In one line

The 8051 is a 40-pin chip with 32 I/O pins in four 8-bit ports (P0–P3) plus power, crystal, reset and external-memory control pins (EA, ALE, PSEN); each port pin has a latch and a driver, with internal pull-ups on P1–P3 but an open-drain output on P0, and several pins have a second (alternate) function.

## Diagram

| Pin | Name | Pin | Name |
|---|---|---|---|
| 1–8 | P1.0–P1.7 | 40 | VCC (+5 V) |
| 9 | RST | 39–32 | P0.0–P0.7 (AD0–AD7) |
| 10–17 | P3.0–P3.7 | 31 | EA / VPP |
| 18 | XTAL2 | 30 | ALE / PROG |
| 19 | XTAL1 | 29 | PSEN |
| 20 | GND | 21–28 | P2.0–P2.7 (A8–A15) |

> [!card] plug · Port 0 (pins 32–39)
> Open drain: needs external pull-ups. Doubles as the low address and data bus (AD0–AD7).

> [!card] plug-zap · Port 1 (pins 1–8)
> Internal pull-ups. Plain I/O only: the easiest port for LEDs and switches.

> [!card] cable · Port 2 (pins 21–28)
> Internal pull-ups. Gives the high address byte (A8–A15) for external memory.

> [!card] radio · Port 3 (pins 10–17)
> Internal pull-ups. Every pin has a second job: serial, interrupts, timers, RD and WR.

## Analogy and real-life example

### Analogy

A railway station with four platforms. Platform 1 is for local trains only (plain I/O). Platforms 0 and 2 are also used by the long-distance express when it comes through (external memory). On platform 3 every track has a special use on some days (serial, interrupts, timers). The station master's office (RST, XTAL, EA, ALE, PSEN) controls the timing and decides which trains run.

### Real system: a lab trainer kit

On a typical 8051 trainer kit, the LEDs sit on Port 1, the keypad on Port 2, the RS-232 connector on P3.0 and P3.1 (RXD, TXD), and an interrupt push button on P3.2 (INT0). Port 0 goes to a header with a resistor pack (pull-ups) for students who want to use it.

## Explained

### Q1. Draw the pin diagram of the 8051 and explain the function of each pin. ⭐

==The 8051 is a 40-pin DIP with 32 I/O pins and 8 power, clock, reset and memory-control pins.==

- ==**VCC (40), GND (20):**== +5 V supply and ground.
- ==**XTAL1 (19), XTAL2 (18):**== crystal (commonly 11.0592 MHz) with two 30 pF capacitors for the on-chip oscillator.
- ==**RST (9):**== active-high reset; high for two machine cycles restarts the program from 0000H.
- ==**EA (31):**== high = run from internal ROM; low = fetch all code from external memory.
- ==**ALE (30), PSEN (29):**== ALE latches the low address byte from P0; PSEN reads external code memory.
- ==**P0, P1, P2, P3:**== 32 I/O pins, with alternate functions on P0, P2 and P3.

### Q2. Explain the alternate functions of Port 3. ⭐

| Pin | Name | Function |
|---|---|---|
| ==P3.0== | RXD | Serial data in |
| ==P3.1== | TXD | Serial data out |
| ==P3.2== | INT0 | External interrupt 0 |
| ==P3.3== | INT1 | External interrupt 1 |
| ==P3.4== | T0 | Timer 0 external input (counter mode) |
| ==P3.5== | T1 | Timer 1 external input |
| P3.6 | WR | Write strobe for external data memory |
| P3.7 | RD | Read strobe for external data memory |

A P3 pin used for its alternate function is not free for general I/O.

### Q3. Explain the structure of a port pin. Why does Port 0 need pull-up resistors? ⭐

==Each port pin has a D latch (which holds the value written), an output driver transistor and two input buffers (one reads the latch, one reads the pin).==

- ==**Writing 0:**== the latch turns the driver on; the pin is pulled to ground.
- ==**Writing 1:**== the driver turns off; on P1–P3 an **internal pull-up** makes the pin high.
- ==**Port 0 has no internal pull-up**== (open drain): writing 1 leaves the pin floating, so P0 needs external pull-ups (about 10 kΩ) when used as general I/O.
- ==**As input:**== write 1 first, so the driver is off and an external device can pull the pin low.

### Q4. What is the difference between "read pin" and "read latch"? [2M]

- ==**Read pin**== (for example `MOV A, P1`, or `x = P1;` in C) reads the actual voltage on the pins.
- ==**Read latch**== is used by **read-modify-write** instructions (such as `ANL P1, A`, `CPL P1.0`, `SETB P1.2`), which read the latch, change it and write it back.
- ==**Why it matters:**== a heavily loaded output pin may read as 0 on the pin while its latch holds 1; reading the latch avoids changing the other bits by mistake.

### Q5. How much current can 8051 port pins handle? [2M]

- ==**Sink (pin low):**== up to 10 mA per pin, 15 mA per 8-bit port (26 mA for P0), 71 mA total (AT89C51).
- ==**Source (pin high):**== only about 60 µA through the weak pull-up.
- ==**So loads are wired active-low**== (LED from +5 V to the pin), and larger loads such as relays and motors need a driver (transistor or ULN2803).

## Key points

> [!important] Key points
> - 40 pins: P1 (1–8), RST (9), P3 (10–17), XTAL2 (18), XTAL1 (19), GND (20), P2 (21–28), PSEN (29), ALE (30), EA (31), P0 (32–39), VCC (40).
> - P0: open drain, needs pull-ups; AD0–AD7. P2: A8–A15. P1: plain I/O. P3: RXD, TXD, INT0, INT1, T0, T1, WR, RD.
> - Port pin = latch + driver + two input buffers; write 1 to use a pin as input.
> - Read-modify-write instructions read the latch, not the pin.
> - Sink 10 mA per pin; source only about 60 µA, so drive loads active-low.

## Common mistakes

> [!warning] Common mistake
> **Using Port 0 for switches or LEDs without pull-up resistors.** Without them, a 1 written to P0 leaves the pin floating, and inputs read random values. Add a 10 kΩ resistor pack or use Port 1 or 2.

> [!warning] Common mistake
> **Connecting EA to ground on an AT89C51 that has the program in internal flash.** With EA low, the chip fetches code from external memory, finds nothing and does not run. Tie EA to VCC.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 4 (I/O port programming) and Ch. 8 (8051 hardware connection, pin descriptions) (verify).
- Microchip (Atmel), *AT89C51* datasheet, pin configuration, port descriptions and DC characteristics.
- Intel, *MCS-51 Microcontroller Family User's Manual*, I/O port structure (verify).
