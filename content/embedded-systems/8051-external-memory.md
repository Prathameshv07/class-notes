---
id: 8051-external-memory
title: External Memory Interfacing in the 8051
subject: embedded-systems
unit: 3
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 14 (verify)"
  - "Intel, MCS-51 Microcontroller Family User's Manual, external memory access (verify)"
  - "Ajay V. Deshmukh, Microcontrollers: Theory and Applications, Tata McGraw Hill (verify)"
---

## Why should you care?

A data logger in a cold-storage warehouse records the temperature every minute for a month: about 43,000 readings. The 8051 has only 128 bytes of RAM. A ticket-vending machine needs a program of 20 KB, but the 8051 has only 4 KB of ROM.

The 8051 was designed for this. It can connect up to 64 KB of extra program memory and 64 KB of extra data memory outside the chip, using its ports as an address and data bus. Knowing how this works explains why Port 0 and Port 2 behave strangely, and what the ALE, PSEN, RD and WR pins are for.

## In one line

The 8051 can address up to 64 KB of external code memory (read with PSEN) and 64 KB of external data memory (read with RD, written with WR), using Port 0 as a multiplexed low-address/data bus latched by ALE, and Port 2 as the high address byte.

## Diagram

```mermaid
flowchart LR
  accTitle: 8051 external memory connection
  accDescr: Port 0 carries the low address byte and then the data. A 74LS373 latch, clocked by ALE, holds the low address byte A0 to A7. Port 2 gives A8 to A15. Together they address an external EPROM for code, read with PSEN, and an external RAM for data, read with RD and written with WR.
  P0[P0: AD0-AD7] --> L[74LS373 latch]
  ALE[ALE] --> L
  L -- A0-A7 --> M[External ROM and RAM]
  P2[P2: A8-A15] --> M
  P0 <-->|D0-D7| M
  PSEN[PSEN: read code] --> M
  RW[RD, WR: data] --> M
```

```flow
map-pin: P0 puts out the low address -> flag: ALE latches it in the 74LS373 -> cable: P2 gives the high address -> memory-stick: P0 carries the data byte -> play: PSEN or RD reads it
```

## Analogy and real-life example

### Analogy

A courier with only one phone line. First he calls the warehouse and reads out the shelf number; the clerk writes it down on a slip (ALE and the latch). Then, on the same line, the clerk reads out what is on that shelf (data). One line, used twice, saves running a second cable: that is the multiplexed bus on Port 0.

### Real system: an old cash register

Early electronic cash registers used an 8031 (no ROM) with an external 27C256 EPROM holding a 32 KB program and a 6264 RAM chip (8 KB) holding the day's item counts and totals. The 8051 family's external-memory signals let one cheap CPU handle a program and data far larger than its own chip.

## Explained

### Q1. Why is external memory needed with the 8051? [2M]

- ==**On-chip memory is small**==: 4 KB ROM and 128 bytes RAM.
- ==**Larger programs**== (menus, tables, communication stacks) need more code memory, up to 64 KB.
- ==**Large data**== (logged readings, buffers) needs more RAM, up to 64 KB.
- ==**ROM-less chips (8031)**== must use external code memory.

### Q2. Explain how external memory is interfaced to the 8051. ⭐

==Port 0 sends the low address byte and then carries data; ALE latches the address into a 74LS373; Port 2 sends the high address byte.==

- ==**Address/data multiplexing:**== to save pins, P0 is AD0–AD7: first address, then data.
- ==**ALE (address latch enable):**== goes high, then low, to latch A0–A7 into the 74LS373 before P0 switches to data.
- ==**Port 2:**== gives A8–A15, so the full address is 16 bits (64 KB).
- ==**Control signals:**== PSEN for code; RD (P3.7) and WR (P3.6) for data.
- ==**EA:**== tied low to run entirely from external code memory, high to use internal ROM first.

### Q3. Differentiate between external code memory and external data memory. ⭐

| Point | External code memory | External data memory |
|---|---|---|
| ==Type of chip== | ROM, EPROM, flash | RAM (SRAM) |
| ==Maximum size== | 64 KB | 64 KB |
| ==Read signal== | PSEN | RD (P3.7) |
| Write signal | None (read-only) | WR (P3.6) |
| ==Instruction== | MOVC A, @A+DPTR | MOVX A, @DPTR / MOVX @DPTR, A |
| Keil C keyword | `code` | `xdata` |

### Q4. What is the role of the EA pin? [2M]

- ==**EA high (to VCC):**== the 8051 fetches code from internal ROM for addresses 0000H–0FFFH, and from external memory above that.
- ==**EA low (to ground):**== all code is fetched from external memory, even if the chip has internal ROM.
- ==**8031 (no ROM):**== EA must be 0.

### Q5. What are the disadvantages of using external memory?

- ==**Ports lost:**== P0 and P2 (and P3.6, P3.7) are taken by the bus, leaving only P1 and part of P3 for I/O.
- ==**Extra chips:**== latch and memory chips increase cost, board size and power.
- ==**Slower access:**== external reads take more time than internal ones.
- ==**Modern answer:**== choose a variant with more on-chip flash and RAM (for example P89V51RD2 with 64 KB flash) instead.

## Key points

> [!important] Key points
> - Up to 64 KB external code (PSEN, MOVC) and 64 KB external data (RD, WR, MOVX).
> - P0 = multiplexed AD0–AD7; ALE latches A0–A7 into a 74LS373; P2 = A8–A15.
> - EA = 1: internal ROM first; EA = 0: all code external (needed for the 8031).
> - Keil C: `code` for ROM tables, `xdata` for external RAM.
> - Cost: P0, P2, P3.6, P3.7 lost to the bus; extra chips; slower access.

## Common mistakes

> [!warning] Common mistake
> **Using MOVX to read a table in code memory.** MOVX accesses external data memory (RD); tables in code memory are read with MOVC (PSEN). In C, a table declared `code` is read correctly by the compiler.

> [!warning] Common mistake
> **Forgetting the latch.** Without the 74LS373 and ALE, the low address disappears from P0 as soon as data appears on it, and the memory sees a wrong address.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 14 (8031/51 interfacing to external memory) (verify).
- Intel, *MCS-51 Microcontroller Family User's Manual*, external program and data memory access (verify).
- Ajay V. Deshmukh, *Microcontrollers: Theory and Applications*, Tata McGraw Hill, external memory interfacing (verify).
