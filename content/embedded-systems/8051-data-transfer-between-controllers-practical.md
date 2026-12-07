---
id: 8051-data-transfer-between-controllers-practical
title: Data Transfer Between Two 8051 Microcontrollers Using I/O Ports
subject: embedded-systems
unit: 1
type: practical
practical: 6
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 4 and Ch. 7 (verify)"
  - "Labcenter Electronics, Proteus help: multiple microcontrollers in one design (verify)"
---

## Aim

To demonstrate parallel data transfer between two 8051 microcontrollers using general-purpose I/O ports, with a strobe (handshake) signal, where the sender transmits a count and the receiver displays each received byte on LEDs.

## Before the lab

- **Tools:** **Keil µVision 5** (C51) for both programs and for testing the receiver alone; **Proteus 8** for the two-chip circuit (Keil simulates only one chip at a time).
- **Folders:** `sender` and `receiver`, one Keil project in each.
- **Revise:** [[8051-gpio-ports-practical]] (write 1 to make an input), [[8051-io-programming]], parallel communication in [[communication-interfaces]], and hex ↔ binary from [[binary-octal-hex-conversion]].
- **Idea:** a **strobe** is a "data ready" signal on its own wire.

## Diagram

```mermaid
flowchart LR
  accTitle: Parallel transfer between two 8051s
  accDescr: The sender's Port 1 drives eight data lines to the receiver's Port 1. The sender's P3.2 drives a strobe line to the receiver's P3.2. Both share ground. The receiver shows each byte on eight active-low LEDs on Port 2.
  S[Sender U1] -- "8 data lines, P1 to P1" --> R[Receiver U2]
  S -- "strobe, P3.2 to P3.2" --> R
  R -- P2 --> L[8 LEDs, active-low]
```

| Sender (U1) | Receiver (U2) | Purpose |
|---|---|---|
| P1.0 … P1.7 | P1.0 … P1.7 | 8 data lines |
| P3.2 | P3.2 | Strobe: low means "data is ready" |
| GND | GND | Common ground (essential on real boards) |
| | P2.0 … P2.7 → 330 Ω → LEDs → +5 V | Show the received byte |

## Steps

1. ==**Build the sender**== in project `sender` and press **F7**. ⭐
   ```c
   #include <reg51.h>

   sbit STB = P3^2;                  // strobe line

   void delay_ms(unsigned int ms)    // practical 2
   {
       unsigned int i, j;
       for (i = 0; i < ms; i++)
           for (j = 0; j < 1275; j++);
   }

   void main(void)
   {
       unsigned char count = 0;
       STB = 1;                      // strobe idle high
       while (1) {
           P1 = count;               // 1. data on the 8 lines
           STB = 0;                  // 2. strobe low: "data ready"
           delay_ms(1);              //    hold it long enough
           STB = 1;                  // 3. strobe back high
           count++;
           delay_ms(500);            // one byte every half second
       }
   }
   ```
   → **You should see:** `"sender" - 0 Error(s), 0 Warning(s).` and `sender.hex`.
2. ==**Build the receiver**== in project `receiver`. ⭐
   ```c
   #include <reg51.h>

   sbit STB = P3^2;

   void main(void)
   {
       P1 = 0xFF;                    // Port 1 as input
       STB = 1;                      // P3.2 as input
       while (1) {
           while (STB == 1);         // 1. wait for strobe low
           P2 = ~P1;                 // 2. read, show on active-low LEDs
           while (STB == 0);         // 3. wait for strobe to end
       }
   }
   ```
   → **You should see:** `"receiver" - 0 Error(s), 0 Warning(s).` and `receiver.hex`.
3. ==**Test the receiver alone in Keil.**== In the `receiver` project: Ctrl+F5, open **Port 1**, **Port 2** and **Port 3**, F5. Type `0x05` in Port 1's **Pins** value, then untick P3.2's Pins box and tick it again (a strobe pulse).
   → **You should see:** Port 2 change from 0xFF to **0xFA** only after the strobe pulse. End with Ctrl+F5.
4. ==**Place two AT89C51s**==, eight LED-RED and eight 330 Ω in Proteus.
   → **You should see:** U1 and U2 on the sheet.
5. ==**Connect data and strobe**==: U1 P1.0–P1.7 to U2 P1.0–P1.7, U1 P3.2 to U2 P3.2. (Tip: same **net label**, D0 … D7 and STB, on both ends.)
   → **You should see:** nine connections between the chips.
6. ==**Wire the LEDs on U2's Port 2**==, active-low.
   → **You should see:** LEDs only on the receiver.
7. ==**Load a different HEX into each chip.**== U1 → `sender.hex`, U2 → `receiver.hex`, both 11.0592 MHz. ⭐
   → **You should see:** each chip holding its own program.
8. ==**Run**== the simulation.
   → **You should see:** the receiver's LEDs count up in binary, one step every half second.
9. ==**Test the handshake.**== Stop, delete the strobe wire, run again; then put it back.
   → **You should see:** the LEDs freeze without the strobe: the receiver never reads.

## Verify it worked

- The receiver's LEDs count 0, 1, 2 … in binary, in step with the sender.
- Removing the strobe stops the count; restoring it restarts it.

## Output

```output
Sender:   P1 = 00 (strobe pulse) -> 01 (strobe pulse) -> 02 (strobe pulse) -> ...
Receiver: data 05H + strobe        -> P2 = FAH  (LEDs P2.0 and P2.2 ON: binary 0000 0101)
          data changes to 06H,
          strobe stays high        -> P2 stays FAH (no new strobe, so no new read)
          strobe pulse             -> P2 = F9H  (LEDs P2.1 and P2.2 ON: binary 0000 0110)
```

<!-- For Prathamesh: both programs verified separately with SDCC + s51: the sender's P1 values and strobe
     pulses were traced, and the receiver was driven with data and strobe on its pins (05H, 06H) to check
     that it reads only on a strobe. Two-chip timing in Proteus not tested here. Add a Proteus screenshot. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| Receiver LEDs never change | Strobe missing, or on different pins on each chip | Connect U1 P3.2 to U2 P3.2 |
| Both chips behave the same | Same HEX loaded into both | U1 `sender.hex`, U2 `receiver.hex` |
| LEDs show the opposite pattern | `~` left out, or LEDs active-high | `P2 = ~P1;` with active-low LEDs |
| Wrong or jumping values on real boards | No common ground | Join the two GNDs |
| Receiver skips counts | Strobe pulse too short | Keep `delay_ms(1)` between `STB = 0;` and `STB = 1;` |
| Net labels do not connect | Spelling or case differs (`D0` vs `d0`) | Use identical label text |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), Proteus 8; two AT89C51, 8 LEDs, 8 × 330 Ω.
- **Diagram:** the block diagram and connection table (above).
- **Main steps:** sender puts data on P1, then pulses the strobe low on P3.2; receiver waits for strobe low, reads P1, waits for strobe high; load `sender.hex` and `receiver.hex` into separate chips; run.
- **Output:** the sender/receiver trace (or a screenshot).
- **Conclusion:** bytes were transferred in parallel over 8 port lines, and the strobe made the receiver read each byte exactly once.

## Why it works

==Parallel transfer sends all 8 bits of a byte at once, one bit per wire==: fast and simple, but it needs many pins and suits short distances. Data goes out first, then the strobe, so the receiver never reads half-changed data; waiting for the strobe to end makes it read each byte once.

| What you typed or saw | What it means |
|---|---|
| `STB = 1` idle, `STB = 0` pulse | Strobe high = nothing new; low = "data ready" |
| `delay_ms(1)` | Holds the strobe low about 1 ms, long enough for the receiver to see it |
| `count++`, `delay_ms(500)` | Sends 0, 1, 2 … one byte every half second |
| `P1 = 0xFF;` (receiver) | Makes Port 1 an input |
| `while (STB == 1);` / `while (STB == 0);` | Wait for the strobe to start / to end (polling) |
| `P2 = ~P1;` | Shows the byte on active-low LEDs: a 1-bit must become 0 to light |
| 05H → FAH, 06H → F9H | 0000 0101 inverted is 1111 1010; 0000 0110 inverted is 1111 1001 |
| Net labels D0 … D7, STB | Same label = same wire in Proteus, without drawing it |
| Common GND | Both chips measure voltages from the same 0 V |

## Try it

Make the sender send only even numbers. Which line changes? What do the LEDs show?

> [!answer]- Answer
> `count = count + 2;`. Bit 0 never becomes 1, so the P2.0 LED never lights; the others count up in binary.

## Viva questions

1. **What is parallel data transfer?** Sending all bits of a byte at the same time on separate wires.
2. **Why is a strobe used?** To tell the receiver when the data lines hold a valid byte.
3. **Why must the boards share ground?** Levels are measured against ground; without a common reference they are read wrongly.
4. **What is handshaking?** Exchanging control signals (strobe, acknowledge) to coordinate a transfer.
5. **What is polling?** Repeatedly checking a pin or flag in a loop until it changes.
6. **How could an interrupt handle the strobe?** Connect it to INT0 (P3.2) and read the data in the INT0 service routine.
7. **Parallel versus serial between two controllers?** Parallel is faster but needs about 10 wires; serial (UART) needs TX, RX and ground.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 4 (I/O ports) and Ch. 7 (I/O in C) (verify).
- Labcenter Electronics, *Proteus* help on simulating multiple microcontrollers (verify).
