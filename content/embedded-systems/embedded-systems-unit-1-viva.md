---
id: embedded-systems-unit-1-viva
title: "Unit 1 Practical Viva: 8051 Programming and Basic Interfacing"
subject: embedded-systems
unit: 1
type: theory
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 4, 7 and 9 (verify)"
  - "Microchip (Atmel), AT89C51 datasheet (verify)"
---

## Viva questions

Practicals 1–6. Each question tests understanding, not recall: answer it in your own words, then open the answer.

**Q1. Why does the 8051 board use an 11.0592 MHz crystal, and what is one machine cycle at this frequency?**

> [!answer]- Answer
> 11.0592 MHz divides exactly into the standard serial baud rates (9600, 4800 …). One machine cycle is 12 clock ticks: 12 ÷ 11.0592 MHz ≈ 1.085 µs, so the timers count at 921.6 kHz.

**Q2. Why does every embedded C program end in `while(1)`, and what would happen without it?**

> [!answer]- Answer
> There is no operating system to return to. Without the loop, `main()` would end and the CPU would run whatever bytes follow in ROM, so the device would behave unpredictably.

**Q3. What is the HEX file, and what makes the AT89C51 reprogrammable?**

> [!answer]- Answer
> The HEX file is the machine code from the cross compiler, in text form, ready to be written into the chip. The AT89C51's on-chip **flash** can be erased and rewritten many times, so the same hardware takes new firmware.

**Q4. How do you measure how long a piece of code takes in the Keil simulator?**

> [!answer]- Answer
> Put breakpoints at the start and end, run to each, read **sec** in the Registers window at both, and subtract. Keil works sec out from the Xtal value, so Xtal must be set correctly.

**Q5. A 50 ms delay with Timer 0 uses TH0 = 4CH, TL0 = 00H. Show where these values come from.**

> [!answer]- Answer
> Counts = 0.050 × 921,600 = 46,080. The timer counts **up** and overflows after FFFFH, so start at 65,536 − 46,080 = 19,456 = 4C00H: TH0 = 4CH, TL0 = 00H.

**Q6. What do TMOD = 01H, TR0 and TF0 each do in the timer delay?**

> [!answer]- Answer
> TMOD = 01H selects Timer 0, mode 1 (16-bit), counting machine cycles and started by software. TR0 = 1 starts the timer, 0 stops it. TF0 is set to 1 by the hardware at the overflow; the program waits for it and must clear it, or the next delay ends at once.

**Q7. The longest mode 1 delay at 11.0592 MHz is about 71 ms. How would you make a 1-second delay?**

> [!answer]- Answer
> 65,536 counts × 1.085 µs ≈ 71.1 ms is the limit. Repeat a shorter delay: call the 50 ms delay 20 times in a loop.

**Q8. The 8051 has no direction register. How does a pin become an input, and why does a pressed switch read 0?**

> [!answer]- Answer
> Write 1 to the pin: its output transistor turns off and the internal pull-up holds it at 1. A switch to ground pulls the pin to 0 when pressed. Writing 0 to an input pin would hold it at 0 for ever.

**Q9. Why are switches not connected to Port 0 without extra parts?**

> [!answer]- Answer
> Port 0 is open drain: it has no internal pull-ups, so its pins can pull low but cannot go high by themselves. Add 10 kΩ pull-ups, or use Ports 1–3.

**Q10. Byte I/O versus bit I/O: give one line of C for each, and say when you would use a strobe between two controllers.**

> [!answer]- Answer
> Byte I/O moves all 8 pins at once (`P1 = P2;`); bit I/O moves one pin, named with `sbit` (`LED = SW;`). In a parallel transfer between two controllers, a strobe line tells the receiver when the 8 data lines hold a valid byte (with a shared ground).
