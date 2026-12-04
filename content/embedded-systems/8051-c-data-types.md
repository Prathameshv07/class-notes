---
id: 8051-c-data-types
title: Data Types in 8051 C
subject: embedded-systems
unit: 3
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 7 (verify)"
  - "Arm Keil, Cx51 Compiler User's Guide: data types and memory types (keil.com)"
---

## Why should you care?

In practical 3, a program averaging five marks gave 35 instead of 86. The code was correct C; the data type was wrong. An `unsigned char` holds only 0 to 255, and the total of 433 silently wrapped round.

On a PC, using `int` for everything costs nothing. On an 8051 with 128 bytes of RAM and an 8-bit CPU, every variable's type decides how much memory it takes, how fast the code runs, and whether the result is even correct. Choosing data types is the first skill of 8051 C programming.

## In one line

8051 C (Keil C51) uses the standard C types, chosen by size (unsigned char 8-bit, int 16-bit, long 32-bit), plus 8051-specific types (`sbit`, `bit`, `sfr`, `sfr16`) to reach single bits and special function registers; because the CPU is 8-bit and RAM is tiny, `unsigned char` is preferred wherever the value fits in 0–255.

## Diagram

| Data type | Size | Range |
|---|---|---|
| `unsigned char` | 8 bits | 0 to 255 |
| `signed char` | 8 bits | −128 to +127 |
| `unsigned int` | 16 bits | 0 to 65,535 |
| `signed int` | 16 bits | −32,768 to +32,767 |
| `unsigned long` | 32 bits | 0 to 4,294,967,295 |
| `float` | 32 bits | about ±1.2 × 10⁻³⁸ to ±3.4 × 10³⁸ |
| `sbit` | 1 bit | one bit of a bit-addressable SFR |
| `bit` | 1 bit | 0 or 1, in the bit-addressable RAM (20H–2FH) |
| `sfr` | 8 bits | an SFR at a given address (80H–FFH) |
| `sfr16` | 16 bits | a 16-bit SFR such as DPTR |

## Analogy and real-life example

### Analogy

Choosing a container in the kitchen. To store one spoon of salt you take a small box, not a 20-litre drum: the drum wastes shelf space and is slow to carry. But a box too small for the rice you are storing overflows. Data types are containers: pick the smallest one that safely holds the value.

### Real system: a fuel pump display

A petrol pump controller counts litres with an `unsigned long` (it can pass 65,535 millilitres in one fill), stores the nozzle number (1 to 8) in an `unsigned char`, and uses `sbit` names for the nozzle switch and the pump motor relay. Using `long` for everything would fill its small RAM; using `char` for the litre count would make the reading wrap to zero mid-fill.

## Explained

### Q1. Explain the data types used in 8051 C. ⭐

==8051 C uses standard C data types chosen by size and range, plus special types for bits and SFRs.==

- ==**`unsigned char`:**== 8-bit, 0–255; the most used type, because the 8051 is 8-bit (counters, port values, ASCII characters).
- ==**`signed char`:**== 8-bit, −128 to +127; for small values that can be negative (for example temperature).
- ==**`unsigned int` / `signed int`:**== 16-bit; for larger values (delay counts, totals), but slower.
- ==**`sbit`:**== names one bit of an SFR, for example `sbit LED = P1^0;`.
- ==**`bit`:**== a 1-bit variable in bit-addressable RAM, for flags.
- ==**`sfr` and `sfr16`:**== name SFRs by address, for example `sfr P1 = 0x90;` (already done in `reg51.h`).

### Q2. Why is `unsigned char` preferred in 8051 programming? ⭐

- ==**It matches the 8-bit CPU**==: one instruction handles it; a 16-bit `int` needs several.
- ==**It saves RAM**==: 1 byte instead of 2 (or 4), important with only 128 bytes.
- ==**It fits most embedded values**==: port values, counters up to 255, ASCII codes.
- ==**But check the range**==: if a value can exceed 255 (a total, a long delay count), use `unsigned int`.

### Q3. What is the difference between `sbit` and `bit`? [2M]

| Point | `sbit` | `bit` |
|---|---|---|
| ==Refers to== | One bit of an SFR (port pin, flag) | A new 1-bit variable |
| ==Located in== | SFR area (80H–FFH) | Bit-addressable RAM (20H–2FH) |
| Example | `sbit SW = P3^2;` | `bit flag = 0;` |

### Q4. Explain the memory types in Keil C51. [2M]

- ==**`data`:**== the first 128 bytes of internal RAM; fastest; the default for small programs.
- ==**`idata`:**== internal RAM accessed indirectly (all 256 bytes on an 8052).
- ==**`xdata`:**== external data memory (up to 64 KB), accessed with MOVX; slowest.
- ==**`code`:**== program memory (ROM/flash); read-only; used for constant tables, for example `unsigned char code table[] = {...};`.

### Q5. Write an 8051 C program to send the values −4 to +4 to Port 1. ⭐

```c
#include <reg51.h>

void main(void)
{
    signed char num[] = {-4, -3, -2, -1, 0, 1, 2, 3, 4};
    unsigned char i;
    for (i = 0; i < 9; i++)
        P1 = num[i];          // negative values appear in 2's complement
    while (1);
}
```

- ==**`signed char` holds the negative values**==; they are stored in 2's complement.
- ==**Port 1 shows**== FC, FD, FE, FF, 00, 01, 02, 03, 04 (−4 = FCH).
- ==**`unsigned char i`**== is the loop counter, because it never goes above 9.

### Q6. What happens when a value exceeds its data type's range? [2M]

- ==**The value wraps round (overflows)**==: an `unsigned char` holding 255 becomes 0 after `+1`.
- ==**No error is shown**==: C does not check, so the program gives a wrong result silently.
- ==**Example:**== 200 + 100 in an `unsigned char` gives 44 (300 − 256).

## Key points

> [!important] Key points
> - unsigned char 8-bit 0–255; signed char −128 to +127; unsigned int 16-bit 0–65,535; signed int −32,768 to +32,767; long 32-bit.
> - 8051-specific: `sbit` (bit of an SFR), `bit` (1-bit variable in 20H–2FH), `sfr`, `sfr16`.
> - Prefer `unsigned char`: 8-bit CPU, small RAM. Use `int` only when the range needs it.
> - Memory types: `data`, `idata`, `xdata`, `code` (constant tables in ROM).
> - Overflow wraps round silently: check ranges.

## Common mistakes

> [!warning] Common mistake
> **Using `int` for every loop counter "to be safe".** Each `int` takes 2 bytes and needs extra instructions on the 8-bit CPU. Use `unsigned char` for counters that stay below 256.

> [!warning] Common mistake
> **Using `float` for sensor calculations.** The 8051 has no floating-point hardware; one float operation takes hundreds of instructions and adds kilobytes of library code. Use integers scaled by 10 or 100 instead (for example, store 25.6 °C as 256).

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 7, "Data types and time delay in 8051 C" (verify).
- Arm Keil, *Cx51 Compiler User's Guide*, data types and memory types (keil.com).
