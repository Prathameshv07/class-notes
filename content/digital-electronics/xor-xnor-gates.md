---
id: xor-xnor-gates
title: XOR and XNOR Gates
subject: digital-electronics
unit: 2
type: theory
syllabus: [UITII-004, UDSII-005]
status: draft
sources:
  - "M. Morris Mano, Digital Logic and Computer Design, Ch. 2 (verify)"
  - "Floyd, Digital Fundamentals, Ch. 3 (verify)"
  - "Texas Instruments, SN74LS86 datasheet"
---

## Why should you care?

A staircase light has two switches, one at the bottom and one at the top. Flip **either** switch and the light changes. When both switches are in the same position, the light is off; when they differ, it is on. This "on when different" rule is the **XOR** gate.

XOR is everywhere in computing:
- the **sum bit** of every adder (Unit 3) is an XOR;
- **parity checks** that catch errors in memory and data transfers use XOR;
- simple **encryption** mixes data with a key using XOR.

Its partner **XNOR** gives 1 when the inputs are the **same**, which makes it a one-bit **equality checker**.

## In one line

The XOR (exclusive-OR) gate gives output 1 when its two inputs are different, $Y = A \oplus B = \overline{A}B + A\overline{B}$, and the XNOR gate gives output 1 when its inputs are the same, $Y = \overline{A \oplus B} = \overline{A}\,\overline{B} + AB$.

## Diagram

```mermaid
flowchart LR
  accTitle: XOR built from basic gates
  accDescr: A and B are each inverted. One AND gate combines A bar with B, another combines A with B bar. An OR gate combines the two AND outputs, giving A XOR B.
  A[A] --> NA[NOT: A bar]
  B[B] --> NB[NOT: B bar]
  NA --> AND1["AND: A bar · B"]
  B --> AND1
  A --> AND2["AND: A · B bar"]
  NB --> AND2
  AND1 --> OR["OR"]
  AND2 --> OR
  OR --> Y["Y = A ⊕ B"]
```

## Analogy and real-life example

### Analogy: the staircase light

Two-way switches at the bottom and top of a staircase make the light behave like XOR. Coming home, you flip the bottom switch and the light comes on (switches differ). Upstairs, you flip the top switch and it goes off (switches same again). Either person can change the light from either end.

### Real system: parity in data transfer

When a microcontroller sends a byte over a serial line (UART, which you meet with the 8051 in Sem 4), it can add a **parity bit**: the XOR of all 8 data bits. The receiver XORs the 8 bits it receives and compares with the parity bit. If one bit was flipped by electrical noise, the parity no longer matches, and the error is detected. ECC memory in servers uses many XORs in the same spirit to find and correct errors.

## Explained

### Q1. Explain the XOR gate with its expression and truth table. ⭐

==The XOR (exclusive-OR) gate gives output 1 when its inputs are different.==

- ==**Expression:**== $Y = A \oplus B = \overline{A}B + A\overline{B}$.
- ==**Symbol:**== the OR shape with an extra curved line at the input side.
- ==**Differs from OR in one row:**== when A = B = 1, OR gives 1 but XOR gives 0 ("exclusive": one or the other, not both).
- ==**IC:**== 7486 (four 2-input XOR gates).

| A | B | Y = A ⊕ B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### Q2. Explain the XNOR gate with its expression and truth table. ⭐

==The XNOR (exclusive-NOR) gate gives output 1 when its inputs are the same.==

- ==**Expression:**== $Y = \overline{A \oplus B} = \overline{A}\,\overline{B} + AB$, also written $A \odot B$.
- ==**Symbol:**== the XOR shape with a bubble at the output.
- ==**It is the complement of XOR**== in every row.
- ==**Also called the equality (coincidence) gate.**==

| A | B | Y = $\overline{A \oplus B}$ |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### Q3. How do you get the XOR expression from its truth table? [2M]

==Write one AND term for each row where the output is 1, and OR them together.==

| Row with Y = 1 | Inputs | AND term |
|---|---|---|
| 2nd | A = 0, B = 1 | $\overline{A}B$ |
| 3rd | A = 1, B = 0 | $A\overline{B}$ |

So $Y = \overline{A}B + A\overline{B}$. A variable that is 0 in that row is written with a bar. This method (sum of products) is used for every circuit in Unit 3.

### Q4. How does XOR behave with three or more inputs? [2M]

==A multi-input XOR gives 1 when an odd number of inputs are 1.==

$Y = A \oplus B \oplus C$:

| A B C | Number of 1s | Y |
|---|---|---|
| 000 | 0 | 0 |
| 001, 010, 100 | 1 (odd) | 1 |
| 011, 101, 110 | 2 (even) | 0 |
| 111 | 3 (odd) | 1 |

That is why XOR is called an **odd function**, and why it is used to build **parity** circuits.

### Q5. What are the properties and applications of XOR? ⭐

**Properties:**
- ==$A \oplus 0 = A$ and $A \oplus 1 = \overline{A}$:== XOR acts as a **controlled inverter**.
- ==$A \oplus A = 0$:== XOR-ing a value with itself clears it.
- ==Commutative and associative:== order does not matter.

**Applications:**
- ==**Adders:**== the sum bit of a half adder is $A \oplus B$ (Unit 3).
- ==**Parity generators and checkers:**== detect single-bit errors in data.
- ==**Comparators:**== XNOR gives 1 when two bits are equal.
- **Subtractor control:** XOR gates invert B when the ALU subtracts (lecture on complement subtraction).

### Q6. How is XOR built using basic gates and using NAND gates only? [2M]

==**Using basic gates:**== two NOT gates, two AND gates and one OR gate, following $Y = \overline{A}B + A\overline{B}$.

==**Using NAND gates only (4 gates):**==
1. N1 = $\overline{AB}$
2. N2 = NAND(A, N1)
3. N3 = NAND(B, N1)
4. Y = NAND(N2, N3) = $A \oplus B$

**Check A = 1, B = 1:** N1 = 0, N2 = 1, N3 = 1, Y = NAND(1, 1) = 0. Correct.

### Q7. Compare OR, XOR and XNOR. [2M]

| A | B | OR | XOR | XNOR |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | **0** | 1 |

- ==**OR:**== 1 if any input is 1.
- ==**XOR:**== 1 if inputs differ.
- ==**XNOR:**== 1 if inputs are equal.

> [!tip] Try it in a simulator
> 1. In **CircuitVerse** (circuitverse.org → Launch Simulator), place two **Input** blocks, one **XOR** gate and one **XNOR** gate (from **Gates**), and two **Output** blocks.
> 2. Wire both inputs to both gates, and each gate to its own output.
> 3. Click the inputs through 00, 01, 10, 11. The two outputs are always opposite: XOR lights for "different", XNOR for "same".
> 4. Bonus: build the 4-NAND XOR from Q6 and check it matches the XOR gate.

## Key points

> [!important] Key points
> - XOR: $Y = A \oplus B = \overline{A}B + A\overline{B}$; output 1 when inputs differ. IC 7486.
> - XNOR: $Y = \overline{A \oplus B} = \overline{A}\,\overline{B} + AB$; output 1 when inputs are equal.
> - XOR differs from OR only when both inputs are 1 (XOR gives 0).
> - Multi-input XOR gives 1 for an odd number of 1s (odd function, used for parity).
> - $A \oplus 0 = A$, $A \oplus 1 = \overline{A}$, $A \oplus A = 0$.
> - XOR from NAND only: 4 gates. XNOR from NOR only: 4 gates.
> - Uses: adders (sum bit), parity, comparators, controlled inverters.

## Common mistakes

> [!warning] Common mistake
> **Writing XOR as $A + B$.** Plain + means OR. XOR needs the circled plus $\oplus$, or the full form $\overline{A}B + A\overline{B}$.

> [!warning] Common mistake
> **Thinking 3-input XOR is 1 when "exactly one" input is 1.** It is 1 when an **odd** number of inputs are 1, so 111 also gives 1.

## Sources

- M. Morris Mano, *Digital Logic and Computer Design*, Prentice Hall, Ch. 2, exclusive-OR (verify).
- Floyd, *Digital Fundamentals*, Pearson, Ch. 3, XOR and XNOR gates (verify).
- Texas Instruments, *SN74LS86* quadruple 2-input exclusive-OR gates datasheet.
- University syllabus, Sem 2 Digital Electronics: BSc IT UITII-004 and BSc DS UDSII-005 (same units), Unit 2 (BOS 05/06/2026).
