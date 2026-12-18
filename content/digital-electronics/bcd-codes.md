---
id: bcd-codes
title: BCD Codes (8421 and 2421)
subject: digital-electronics
unit: 1
type: theory
syllabus: [UITII-004, UDSII-005]
lectures: 0.5
status: draft
sources:
  - "M. Morris Mano, Digital Logic and Computer Design, Ch. 1, binary codes and BCD (verify)"
  - "R. P. Jain, Modern Digital Electronics, Ch. 2, codes (verify)"
  - "Analog Devices (Maxim Integrated), DS1307 Serial Real-Time Clock datasheet: time registers in BCD"
---

## Hook

Look at a petrol pump while it fills your bike: **₹ 395** shows in three separate windows, [3] [9] [5], and each window changes on its own. The pump does not store 395 as one binary number (1 1000 1011), because then it would have to divide by 10 again and again to find each window's digit. It stores **each digit separately**, in its own group of 4 bits. That is **BCD**, Binary Coded Decimal.

## Explained

### Q1. What is BCD? Explain the 8421 and 2421 codes. Convert (395)₁₀ to 8421 BCD. ⭐

==BCD (Binary Coded Decimal) represents each decimal digit separately by its own 4-bit group.==

| Decimal | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| 8421 | 0000 | 0001 | 0010 | 0011 | 0100 | 0101 | 0110 | 0111 | 1000 | 1001 |
| 2421 | 0000 | 0001 | 0010 | 0011 | 0100 | 1011 | 1100 | 1101 | 1110 | 1111 |

- ==**4 bits per digit:**== 3 bits give only 8 patterns; 10 digits need 4.
- ==**8421 code:**== bit weights 8, 4, 2, 1 (0111 = 4 + 2 + 1 = 7).
- ==**Six invalid 8421 patterns:**== 1010 to 1111 (10 to 15) never appear.
- ==**2421 code:**== bit weights 2, 4, 2, 1 (1101 = 2 + 4 + 1 = 7); digits 5–9 start with 1.
- ==**2421 is self-complementing:**== inverting the bits gives 9 − digit (3 = 0011 → 1100 = 6).
- ==**Decimal to BCD:**== replace each digit by its 4-bit code, keeping all four bits.

**Worked:** 3 → 0011, 9 → 1001, 5 → 0101, so $(395)_{10} = (0011\;1001\;0101)_{BCD}$.

```mermaid
flowchart LR
  accTitle: Decimal 395 converted to 8421 BCD
  accDescr: Each digit of 395 is coded separately: 3 becomes 0011, 9 becomes 1001 and 5 becomes 0101; together they give the 12-bit BCD number 0011 1001 0101.
  D["395"] --> A["3 → 0011"]
  D --> B["9 → 1001"]
  D --> C["5 → 0101"]
  A & B & C --> R["0011 1001 0101 (BCD)"]
```

**Everyday example:** the petrol pump's three windows each receive one 4-bit group: 0011 lights "3", 1001 lights "9", 0101 lights "5".

### Q2. Compare BCD with pure binary. Where are BCD codes used? ⭐

==BCD codes each decimal digit separately; pure binary codes the whole number at once.==

| Point | Pure binary | 8421 BCD |
|---|---|---|
| 395 needs | 9 bits (1 1000 1011) | 12 bits (0011 1001 0101) |
| Storage | Efficient | Wastes 6 of 16 patterns per digit |
| Showing on a display | Needs repeated division by 10 | Direct: one 4-bit group per digit |
| Arithmetic | Simple | Needs a correction step |

- ==**BCD needs more bits**== than binary for the same number.
- ==**BCD drives displays directly:**== no division by 10.
- ==**Seven-segment displays:**== a BCD-to-7-segment decoder (IC 7447) turns one 4-bit group into one lit digit.
- ==**Clocks and meters:**== digital clocks, the DS1307 clock chip, petrol pumps, fare meters, calculators.
- ==**2421 code:**== decimal arithmetic circuits, because it is self-complementing.

```flow
clock: Clock chip keeps seconds in BCD -> binary: 0011 0000 = digits 3 and 0 -> cpu: 7447 decoder per digit -> monitor: Display shows 3 0
```

**Everyday example:** at 10:59:30 a DS1307 clock chip holds the seconds as 0011 0000: the 3 and the 0 sit in separate halves, ready for two display digits.

## Quick quiz

### Q3. Convert (1001 0111 0100)BCD and (1011 0010)BCD to decimal.

> [!answer]- Answer
> Split into groups of 4: 1001 = 9, 0111 = 7, 0100 = 4, so the first is **974**. In the second, 1011 = 11 is not a decimal digit, so it is **not valid 8421 BCD**.

## Summary

- BCD codes **each decimal digit separately** in 4 bits.
- 8421: weights 8, 4, 2, 1; digits 0–9 = 0000–1001; 1010–1111 are invalid.
- 2421: weights 2, 4, 2, 1; 5–9 = 1011, 1100, 1101, 1110, 1111; self-complementing.
- BCD uses more bits than binary but drives decimal displays directly: displays, clocks, meters, calculators.
- **Mistake to avoid:** converting the whole number to binary. 25 in BCD is 0010 0101, not 11001.
