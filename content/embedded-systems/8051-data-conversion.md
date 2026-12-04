---
id: 8051-data-conversion
title: Data Conversion Programs in 8051 C
subject: embedded-systems
unit: 3
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 7, data conversion programs in 8051 C (verify)"
  - "SDCC compiler and ucsim s51 simulator (used to check the results shown)"
---

## Why should you care?

A digital clock chip (RTC) gives the time as packed BCD: 0x29 means 29 minutes. An LCD or a PC terminal needs ASCII characters: '2' (0x32) and '9' (0x39). A temperature sensor gives a binary number such as 0xFD, but the display must show "253". And when the 8051 sends a block of data over a wire, the receiver needs a checksum to know it arrived undamaged.

None of these devices speak the same "number language". Data conversion programs translate between them, and the syllabus names them explicitly.

## In one line

Data conversion programs change numbers between the forms that devices use: packed BCD to ASCII and back (for RTCs, keypads and displays), binary to decimal digits and ASCII (for showing a value), and a checksum byte (for checking that stored or sent data is intact).

## Diagram

| Form | Example for the number 29 | Used by |
|---|---|---|
| Binary | 0001 1101 (0x1D) | Calculations inside the CPU |
| Unpacked BCD | 0000 0010, 0000 1001 | One digit per byte |
| Packed BCD | 0010 1001 (0x29) | RTC chips, BCD keypads |
| ASCII | 0x32, 0x39 ('2', '9') | LCDs, PC terminals, printers |

```flow
binary: Packed BCD 0x29 -> scissors: Split nibbles 2 and 9 -> plus: OR each with 0x30 -> type: ASCII '2' and '9'
```

## Analogy and real-life example

### Analogy

A translator at a meeting between a Marathi speaker and a Tamil speaker. Neither changes what is meant; the translator only changes the form so the other side can understand. Data conversion is the translator between a clock chip that speaks BCD and a display that speaks ASCII.

### Real system: a railway platform clock

A platform clock reads hours and minutes from an RTC chip in packed BCD, converts each digit to ASCII for its LED-matrix controller, and every night sends the time over a serial line to the station's master clock with a checksum byte, so a corrupted message is rejected instead of setting a wrong time.

## Explained

### Q1. What are BCD and ASCII? Why is conversion needed? ⭐ [2M]

- ==**BCD (binary coded decimal) stores each decimal digit in 4 bits**==: 29 → 0010 1001. **Packed** BCD puts two digits in one byte; **unpacked** BCD uses one byte per digit.
- ==**ASCII codes the digits 0–9 as 0x30–0x39**==, the form used by LCDs, keyboards and terminals.
- ==**Conversion is needed**== because RTCs and keypads give BCD, while displays and PCs need ASCII.

### Q2. Write an 8051 C program to convert packed BCD 0x29 to ASCII and send it to P1 and P2. ⭐

```c
#include <reg51.h>
void main(void)
{
    unsigned char bcd = 0x29, x, y;
    x = (bcd >> 4) | 0x30;        // high digit 2 -> '2' (0x32)
    y = (bcd & 0x0F) | 0x30;      // low digit 9  -> '9' (0x39)
    P1 = x;
    P2 = y;
    while (1);
}
```

- ==**Shift right by 4**== brings the high digit down; ==**AND with 0x0F**== keeps the low digit.
- ==**OR with 0x30**== turns a digit 0–9 into its ASCII code.
- ==**Result:**== P1 = 0x32 ('2'), P2 = 0x39 ('9').

### Q3. Write a program to convert ASCII '4' and '7' to packed BCD. ⭐

```c
unsigned char a = '4', b = '7', bcd;
bcd = ((a & 0x0F) << 4) | (b & 0x0F);    // 0x47
P1 = bcd;
```

- ==**AND with 0x0F removes the ASCII 3**==: '4' (0x34) → 4.
- ==**Shift the first digit left by 4**== to the high nibble, then **OR** the second digit in.
- ==**Result:**== 0x47, packed BCD for 47.

### Q4. What is a checksum? Calculate it for 25H, 62H, 3FH, 52H. ⭐

==A checksum byte is the 2's complement of the sum of the data bytes; adding it to the data gives 0 if nothing was changed.==

1. ==**Add the bytes, ignoring carries beyond 8 bits**==: 25 + 62 + 3F + 52 = 118H → 18H.
2. ==**Take the 2's complement**==: 100H − 18H = **E8H** (the checksum).
3. ==**To check**==: add all the data bytes and the checksum: 18H + E8H = 100H → **00H** means the data is good; anything else means corruption.

```c
unsigned char data_bytes[4] = {0x25, 0x62, 0x3F, 0x52};
unsigned char sum = 0, i, chk;
for (i = 0; i < 4; i++)
    sum = sum + data_bytes[i];    // 8-bit sum: 0x18
chk = ~sum + 1;                   // 2's complement: 0xE8
```

### Q5. Write a program to convert the binary value 0xFD to decimal and ASCII. [2M]

```c
unsigned char v = 0xFD, x, d1, d2, d3;
x  = v / 10;        // 25
d1 = v % 10;        // 3  (units)
d2 = x % 10;        // 5  (tens)
d3 = x / 10;        // 2  (hundreds)
P0 = d3 | 0x30;     // '2'
P1 = d2 | 0x30;     // '5'
P2 = d1 | 0x30;     // '3'
```

==Repeated division by 10 separates the decimal digits== (0xFD = 253); OR with 0x30 turns each into ASCII.

## Key points

> [!important] Key points
> - Packed BCD: two digits per byte (29 → 0x29). ASCII digits: 0x30–0x39.
> - BCD → ASCII: `(bcd >> 4) | 0x30` and `(bcd & 0x0F) | 0x30`. 0x29 → 0x32, 0x39.
> - ASCII → BCD: `((a & 0x0F) << 4) | (b & 0x0F)`. '4', '7' → 0x47.
> - Checksum = 2's complement of the 8-bit sum; data + checksum = 00 if good. 25, 62, 3F, 52 → E8H.
> - Binary → decimal: divide by 10 repeatedly (0xFD → 2, 5, 3), then OR 0x30 for ASCII.

## Common mistakes

> [!warning] Common mistake
> **Adding 0x30 to the whole packed BCD byte.** 0x29 + 0x30 = 0x59, which is 'Y', not "29". Split the two digits first, then convert each.

> [!warning] Common mistake
> **Forgetting the "+1" in the checksum.** `~sum` alone is the 1's complement (0xE7 here); the checksum is the 2's complement, `~sum + 1` (0xE8).

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 7, "Data conversion programs in 8051 C" (verify).
- All results above (0x32/0x39, 0x47, 0x18/0xE8 with a verify sum of 00, and '2' '5' '3') were checked by compiling the code with SDCC and running it in the ucsim s51 simulator.
