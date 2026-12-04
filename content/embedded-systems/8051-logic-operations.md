---
id: 8051-logic-operations
title: Logic Operations in 8051 C
subject: embedded-systems
unit: 3
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 7 (verify)"
  - "Brian W. Kernighan and Dennis M. Ritchie, The C Programming Language, Ch. 2, bitwise operators"
---

## Why should you care?

A washing machine controller keeps eight on/off facts in one byte: door closed, water full, motor on, heater on, and so on. To check "is the door closed?" it must look at one bit without disturbing the other seven. To start the motor it must set one bit, and to stop the heater it must clear another.

That is what bitwise logic operations do. In practicals 8 and 9 you already used `~` to invert LEDs and `<<` to move a light along a row. Masking, setting, clearing and shifting bits is daily work in embedded C, and a favourite exam question.

## In one line

Logic operations in 8051 C are the bitwise operators AND (`&`), OR (`|`), XOR (`^`), NOT (`~`), shift right (`>>`) and shift left (`<<`), which work on each bit of a byte separately and are used to clear, set, toggle, test, extract and move bits in ports and variables.

## Diagram

| Operator | Meaning | Example | Result | Typical use |
|---|---|---|---|---|
| `&` | AND | 0x35 & 0x0F | 0x05 | Clear bits, mask (keep some bits) |
| `\|` | OR | 0x04 \| 0x68 | 0x6C | Set bits |
| `^` | XOR | 0x54 ^ 0x78 | 0x2C | Toggle bits |
| `~` | NOT (invert) | ~0x55 | 0xAA | Invert all bits (active-low) |
| `>>` | Shift right | 0x9A >> 3 | 0x13 | Move bits right, divide by 2ⁿ |
| `<<` | Shift left | 0x06 << 4 | 0x60 | Move bits left, multiply by 2ⁿ |

## Analogy and real-life example

### Analogy

A row of eight light switches on a wall, with a cardboard stencil that has holes over some switches. **AND** with the stencil: only switches under holes keep their state, the rest are forced off. **OR**: switches under holes are forced on. **XOR**: switches under holes are flipped. **NOT**: every switch is flipped. **Shift**: everyone moves one switch to the left or right.

### Real system: reading a BCD keypad byte

A digital clock reads its setting switches as one byte from a port, where the low four bits are the hour digit and the high four bits are a mode. `hour = P2 & 0x0F;` keeps only the low four bits, and `mode = P2 >> 4;` moves the high four bits down. Two short lines replace a long chain of `if` statements.

## Explained

### Q1. Explain the bitwise operators in 8051 C with examples. ⭐

==Bitwise operators act on each bit position of their operands independently.==

- ==**AND (`&`):**== a result bit is 1 only if both bits are 1. 0x35 & 0x0F = 0x05 (high nibble cleared).
- ==**OR (`|`):**== 1 if either bit is 1. 0x04 | 0x68 = 0x6C.
- ==**XOR (`^`):**== 1 if the bits differ. 0x54 ^ 0x78 = 0x2C.
- ==**NOT (`~`):**== inverts every bit. ~0x55 = 0xAA.
- ==**Shift (`>>`, `<<`):**== moves bits; empty places fill with 0. 0x9A >> 3 = 0x13; 0x06 << 4 = 0x60.

### Q2. How do you set, clear, toggle and test a bit? ⭐

| Task | C statement | Mask idea |
|---|---|---|
| ==Set bit 3 of P1== | `P1 = P1 \| 0x08;` | OR with 1 sets |
| ==Clear bit 3 of P1== | `P1 = P1 & 0xF7;` (or `& ~0x08`) | AND with 0 clears |
| ==Toggle bit 3 of P1== | `P1 = P1 ^ 0x08;` | XOR with 1 flips |
| ==Test bit 3 of P1== | `if (P1 & 0x08)` | AND keeps only that bit |

==With `sbit`, single bits are simpler==: `LED = 1;`, `LED = 0;`, `LED = ~LED;`, `if (SW == 0)`.

### Q3. Bitwise versus logical operators: what is the difference? ⭐ [2M]

| Point | Bitwise (`&`, `\|`, `~`) | Logical (`&&`, `\|\|`, `!`) |
|---|---|---|
| ==Works on== | Each bit | The whole value as true (non-zero) or false (0) |
| ==Result== | A number (for example 0x05) | 1 or 0 |
| ==Example== | 0x35 & 0x0F = 0x05 | 0x35 && 0x0F = 1 |
| Use | Port and register bits | Conditions in `if` and `while` |

### Q4. Write a program to swap the nibbles of a byte and send it to Port 1. [2M]

```c
#include <reg51.h>
void main(void)
{
    unsigned char x = 0x47;
    P1 = (x << 4) | (x >> 4);   // 0x70 | 0x04 = 0x74
    while (1);
}
```

- ==**`x << 4`**== moves the low nibble up (0x70; the top nibble is lost in 8 bits).
- ==**`x >> 4`**== moves the high nibble down (0x04).
- ==**OR joins them**==: P1 = 0x74.

### Q5. Write a program to toggle all bits of Port 1 continuously. ⭐

```c
#include <reg51.h>
void delay_ms(unsigned int ms)
{
    unsigned int i, j;
    for (i = 0; i < ms; i++)
        for (j = 0; j < 1275; j++);
}
void main(void)
{
    P1 = 0x55;
    while (1)
    {
        P1 = ~P1;          // 0x55 <-> 0xAA
        delay_ms(250);
    }
}
```

==Inverting P1 flips every bit== (`~P1`), so the port alternates between 0x55 and 0xAA (the alternate pattern of practical 9).

## Key points

> [!important] Key points
> - `&` clears / masks; `|` sets; `^` toggles; `~` inverts all; `>>`, `<<` shift (fill with 0).
> - Worked results: 0x35 & 0x0F = 0x05; 0x04 | 0x68 = 0x6C; 0x54 ^ 0x78 = 0x2C; ~0x55 = 0xAA; 0x9A >> 3 = 0x13; 0x06 << 4 = 0x60.
> - Set bit n: `| (1 << n)`; clear: `& ~(1 << n)`; toggle: `^ (1 << n)`; test: `& (1 << n)`.
> - Bitwise works per bit and gives a number; logical (`&&`, `||`, `!`) gives 1 or 0.
> - Swap nibbles: `(x << 4) | (x >> 4)`.

## Common mistakes

> [!warning] Common mistake
> **Writing `&&` when `&` is meant.** `P1 && 0x0F` gives 1 (true) whenever both values are non-zero, not the low nibble. Use `&` to mask bits.

> [!warning] Common mistake
> **Clearing a bit with `P1 = 0x08;`.** That writes the whole byte, setting every other pin to 0. To change one bit, AND or OR with a mask, or use an `sbit`.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 7, "Logic operations in 8051 C" (verify).
- Brian W. Kernighan and Dennis M. Ritchie, *The C Programming Language*, 2nd ed., Section 2.9, bitwise operators.
