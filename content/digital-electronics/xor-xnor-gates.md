---
id: xor-xnor-gates
title: XOR and XNOR Gates
subject: digital-electronics
unit: 2
type: theory
syllabus: [UITII-004, UDSII-005]
lectures: 0.5
status: reviewed
sources:
  - "M. Morris Mano, Digital Logic and Computer Design, Ch. 2, exclusive-OR (verify)"
  - "Floyd, Digital Fundamentals, Ch. 3, XOR and XNOR gates (verify)"
  - "Texas Instruments, SN74LS86 quadruple 2-input exclusive-OR gates datasheet"
---

## Hook

A staircase light has two switches, one at the bottom and one at the top. Flip **either** switch and the light changes. When the two switches are in **different** positions the light is on; when they are the **same**, it is off. That "on when different" rule is the **XOR** gate, and its opposite, "on when same", is **XNOR**.

## Explained

### Q1. Explain the XOR and XNOR gates with their expressions, symbols and truth tables. ⭐

==The XOR (exclusive-OR) gate gives 1 when its inputs are different; the XNOR (exclusive-NOR) gate gives 1 when its inputs are the same.==

| A | B | XOR $A \oplus B$ | XNOR $\overline{A \oplus B}$ |
|---|---|---|---|
| 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

- ==**XOR expression:**== $Y = A \oplus B = \overline{A}B + A\overline{B}$ (one AND term for each row where Y = 1).
- ==**XOR symbol:**== the OR shape with an extra curved line at the input side; IC 7486.
- ==**Differs from OR in one row:**== when A = B = 1, OR gives 1 but XOR gives 0.
- ==**XNOR expression:**== $Y = \overline{A \oplus B} = \overline{A}\,\overline{B} + AB$, also written $A \odot B$.
- ==**XNOR symbol:**== the XOR shape with a bubble at the output.
- ==**XNOR is the equality gate:**== it is the complement of XOR in every row.

![XOR gate: OR shape with an extra curved line at the inputs, Y = A XOR B, 1 when inputs differ, IC 7486. XNOR gate: the XOR shape with an output bubble, 1 when inputs are the same.](../assets/img/digital-electronics/xor-xnor-symbols.svg)

![XOR from basic gates: NOT gates give NOT A and NOT B; one AND gate makes NOT A·B, the other A·NOT B; an OR gate combines them into A XOR B.](../assets/img/digital-electronics/xor-from-basic-gates.svg)

**Everyday example:** the staircase light is XOR (on when the switches differ). An OTP check is XNOR on each bit: it passes only when every typed bit **equals** the expected bit.

### Q2. What are the properties and applications of the XOR gate? ⭐

==XOR is a gate whose output shows whether an odd number of its inputs are 1; this makes it the gate for adding, checking and inverting bits.==

| A B C | Number of 1s | $A \oplus B \oplus C$ |
|---|---|---|
| 000 | 0 | 0 |
| 001, 010, 100 | 1 (odd) | 1 |
| 011, 101, 110 | 2 (even) | 0 |
| 111 | 3 (odd) | 1 |

- ==**Odd function:**== a multi-input XOR gives 1 when an odd number of inputs are 1.
- ==**Controlled inverter:**== $A \oplus 0 = A$ and $A \oplus 1 = \overline{A}$.
- ==**Self-cancelling:**== $A \oplus A = 0$; order does not matter (commutative, associative).
- ==**Adders:**== the sum bit of a half adder is $A \oplus B$ (Unit 3).
- ==**Parity generators and checkers:**== detect a single flipped bit in data.
- ==**Comparators:**== XNOR gives 1 when two bits are equal.

![Three-input XOR: A and B feed the first XOR gate; its output and C feed a second XOR gate, giving Y = A XOR B XOR C, which is 1 when an odd number of inputs are 1.](../assets/img/digital-electronics/xor-three-input-parity.svg)

**Everyday example:** when a microcontroller sends a byte to a PC over a serial cable, it can add a **parity bit**, the XOR of all 8 data bits. If electrical noise flips one bit, the receiver's XOR no longer matches, and the error is caught.

## Quick quiz

### Q3. In which one row do OR and XOR differ? What does a 3-input XOR give for inputs 1, 1, 1?

> [!answer]- Answer
> They differ only when **A = B = 1**: OR gives 1, XOR gives 0. For 1, 1, 1 a 3-input XOR gives **1**, because three 1s is an odd number ($1 \oplus 1 = 0$, then $0 \oplus 1 = 1$).

## Summary

- XOR: $Y = A \oplus B = \overline{A}B + A\overline{B}$; 1 when inputs differ; IC 7486.
- XNOR: $Y = \overline{A \oplus B} = \overline{A}\,\overline{B} + AB$; 1 when inputs are equal (equality gate).
- Multi-input XOR is an odd function: 1 for an odd number of 1s, used for parity.
- $A \oplus 0 = A$, $A \oplus 1 = \overline{A}$, $A \oplus A = 0$; uses: adders, parity, comparators.
- **Mistake to avoid:** writing XOR as $A + B$. Plain + is OR; XOR needs $\oplus$ or $\overline{A}B + A\overline{B}$.
