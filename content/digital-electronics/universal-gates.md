---
id: universal-gates
title: Universal Gates (NAND and NOR)
subject: digital-electronics
unit: 2
type: theory
syllabus: [UITII-004, UDSII-005]
status: draft
sources:
  - "M. Morris Mano, Digital Logic and Computer Design, Ch. 2 and 3 (verify)"
  - "Floyd, Digital Fundamentals, Ch. 3 and 5 (verify)"
  - "Texas Instruments, SN74LS00 and SN74LS02 datasheets"
---

## Why should you care?

Imagine a factory that makes only **one kind of brick**, yet builders can make every house, school and bridge from it. Chip factories work like this.

The **NAND** gate is that brick. Using only NAND gates you can build NOT, AND, OR, adders, memory, an entire processor. Flash memory in your phone and pen drive is called **NAND flash** because its memory cells are wired in a NAND-like way.

Using one type of gate everywhere makes chips cheaper to design and manufacture. That is why NAND and NOR are called **universal gates**, and why the exam loves asking you to "implement X using only NAND gates".

## In one line

NAND (NOT-AND) and NOR (NOT-OR) are called universal gates because any Boolean function, and therefore every other gate, can be built using only NAND gates or only NOR gates.

## Diagram

```mermaid
flowchart LR
  accTitle: OR gate built from three NAND gates
  accDescr: Input A goes into NAND 1 with both inputs tied, giving A bar. Input B goes into NAND 2 the same way, giving B bar. NAND 3 combines A bar and B bar, giving A plus B.
  A[A] --> N1["NAND 1 (inputs tied) = A bar"]
  B[B] --> N2["NAND 2 (inputs tied) = B bar"]
  N1 --> N3["NAND 3"]
  N2 --> N3
  N3 --> Y["Y = A + B"]
```

## Analogy and real-life example

### Analogy: LEGO with one brick

With enough identical LEGO bricks you can build almost any shape. You do not need special pieces; you only need more bricks and a plan. NAND is the one brick of digital design: more gates, but only one kind.

### Real system: NAND flash in your phone

The storage in phones, SSDs and pen drives is **NAND flash**. Its memory cells are connected in series strings, like the transistors inside a NAND gate, which packs them tightly and makes storage cheap. Inside processors, standard-cell libraries also rely heavily on NAND and NOR, because in CMOS technology they are smaller and faster than AND and OR (an AND gate is really a NAND plus an inverter).

## Explained

### Q1. Explain the NAND gate with its expression and truth table. ⭐

==The NAND gate is an AND gate followed by a NOT; its output is 0 only when all inputs are 1.==

- ==**Expression:**== $Y = \overline{A \cdot B}$.
- ==**Symbol:**== the AND shape with a bubble at the output.
- ==**Rule:**== any 0 input gives output 1.
- ==**IC:**== 7400 (four 2-input NAND gates).

| A | B | A·B | Y = $\overline{AB}$ |
|---|---|---|---|
| 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

### Q2. Explain the NOR gate with its expression and truth table. ⭐

==The NOR gate is an OR gate followed by a NOT; its output is 1 only when all inputs are 0.==

- ==**Expression:**== $Y = \overline{A + B}$.
- ==**Symbol:**== the OR shape with a bubble at the output.
- ==**Rule:**== any 1 input gives output 0.
- ==**IC:**== 7402 (four 2-input NOR gates).

| A | B | A + B | Y = $\overline{A+B}$ |
|---|---|---|---|
| 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 |

### Q3. Why are NAND and NOR called universal gates? [2M]

==A gate is universal if every Boolean function can be built using only that gate.==

- ==**AND, OR and NOT together can build any function.**==
- ==**NAND alone can make NOT, AND and OR,**== so NAND alone can build any function. The same is true for NOR.
- ==**Practical benefit:**== one gate type means one IC type in stock, simpler chip design and lower cost.

### Q4. How do you build NOT, AND and OR using only NAND gates? ⭐

| Gate | NAND-only circuit | Why it works | NANDs |
|---|---|---|---|
| ==**NOT**== | ==Tie both inputs together:== $\overline{A \cdot A}$ | $A \cdot A = A$, so output is $\overline{A}$ | 1 |
| ==**AND**== | ==NAND, then a NAND used as NOT== | $\overline{\overline{AB}} = AB$ | 2 |
| ==**OR**== | ==Invert A and B with two NANDs, then NAND them== | $\overline{\overline{A} \cdot \overline{B}} = A + B$ (De Morgan) | 3 |

**Check OR for A = 0, B = 1:** $\overline{A} = 1$, $\overline{B} = 0$, NAND(1, 0) = 1 = A + B. Correct.

### Q5. How do you build NOT, OR and AND using only NOR gates? ⭐

| Gate | NOR-only circuit | Why it works | NORs |
|---|---|---|---|
| ==**NOT**== | ==Tie both inputs together:== $\overline{A + A}$ | $A + A = A$, so output is $\overline{A}$ | 1 |
| ==**OR**== | ==NOR, then a NOR used as NOT== | $\overline{\overline{A+B}} = A + B$ | 2 |
| ==**AND**== | ==Invert A and B with two NORs, then NOR them== | $\overline{\overline{A} + \overline{B}} = AB$ (De Morgan) | 3 |

Notice the pattern is the **dual** of the NAND case: AND and OR swap roles.

### Q6. How do you build a NOR gate using only NAND gates? [2M]

==NOR = OR followed by NOT.==

1. ==Build OR from 3 NANDs== (Q4): gives $A + B$.
2. ==Add one NAND as NOT:== gives $\overline{A + B}$.

Total: **4 NAND gates**. In the same way, a NAND gate needs **4 NOR gates** (AND from 3 NORs, then a NOR as NOT).

### Q7. How many NAND or NOR gates does each gate need? [2M]

| Gate to build | Using NAND only | Using NOR only |
|---|---|---|
| NOT | 1 | 1 |
| AND | 2 | 3 |
| OR | 3 | 2 |
| NAND | 1 | 4 |
| NOR | 4 | 1 |
| XOR | 4 | 5 |
| XNOR | 5 | 4 |

The XOR and XNOR circuits come in the next lecture.

> [!tip] Try it in a simulator
> 1. In **CircuitVerse** (circuitverse.org → Launch Simulator), place two **Input** blocks, three **NAND** gates (from **Gates**) and one **Output**.
> 2. Wire A to both inputs of NAND 1, and B to both inputs of NAND 2. These two act as NOT gates.
> 3. Wire the outputs of NAND 1 and NAND 2 into NAND 3, and NAND 3 to the output.
> 4. Click the inputs through 00, 01, 10, 11. The output follows the OR truth table: you have built OR from NANDs.

## Key points

> [!important] Key points
> - NAND: $Y = \overline{AB}$; output 0 only when all inputs are 1. IC 7400.
> - NOR: $Y = \overline{A + B}$; output 1 only when all inputs are 0. IC 7402.
> - Universal gate: any Boolean function can be built using only that gate.
> - NAND only: NOT = 1, AND = 2, OR = 3, NOR = 4, XOR = 4 gates.
> - NOR only: NOT = 1, OR = 2, AND = 3, NAND = 4, XNOR = 4 gates.
> - NOT from NAND or NOR: tie both inputs together.
> - Universal gates mean one IC type, simpler design, lower cost.

## Common mistakes

> [!warning] Common mistake
> **Thinking NAND output is "AND then 1".** NAND is the complete opposite of AND in every row: where AND is 1, NAND is 0, and vice versa.

> [!warning] Common mistake
> **Mixing up the gate counts.** OR needs 3 NANDs but only 2 NORs; AND needs 2 NANDs but 3 NORs. Remember: the gate built from its own "family" (AND from NAND, OR from NOR) needs just 2.

## Sources

- M. Morris Mano, *Digital Logic and Computer Design*, Prentice Hall, Ch. 2–3, NAND and NOR implementation (verify).
- Floyd, *Digital Fundamentals*, Pearson, Ch. 3 and 5, universal property of NAND and NOR (verify).
- Texas Instruments, *SN74LS00* and *SN74LS02* datasheets.
- University syllabus, Sem 2 Digital Electronics: BSc IT UITII-004 and BSc DS UDSII-005 (same units), Unit 2 (BOS 05/06/2026).
