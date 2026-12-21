---
id: universal-gates
title: Universal Gates (NAND and NOR)
subject: digital-electronics
unit: 2
type: theory
syllabus: [UITII-004, UDSII-005]
lectures: 0.5
status: reviewed
sources:
  - "M. Morris Mano, Digital Logic and Computer Design, Ch. 2 and 3, NAND and NOR implementation (verify)"
  - "Floyd, Digital Fundamentals, Ch. 3 and 5, universal property of NAND and NOR (verify)"
  - "Texas Instruments, SN74LS00 and SN74LS02 datasheets"
---

## Hook

Your lab kit has a box full of **7400 chips (NAND gates) and nothing else**, but tomorrow's circuit needs a NOT, an AND and an OR. Do you run to the shop? No. Like a child building a whole house from one kind of LEGO brick, you can wire NAND gates together to make every other gate. This lecture shows exactly how: NOT, AND and OR from **only NAND**, and then from **only NOR**.

## Explained

### Q1. What is a universal gate? Why are NAND and NOR called universal gates? ⭐

==A universal gate is a gate from which every Boolean function, and so every other gate, can be built using only that one gate type.==

- ==**NAND = AND + NOT:**== output 0 only when all inputs are 1 (IC 7400).
- ==**NOR = OR + NOT:**== output 1 only when all inputs are 0 (IC 7402).
- ==**AND, OR and NOT can build any function,**== so a gate that can make all three is enough.
- ==**NAND alone makes NOT, AND and OR**== (Q2), and so does NOR alone (Q3).
- ==**Benefit:**== one IC type to stock, simpler chip design, lower cost.

![NAND gate: AND shape with an output bubble, Y = NOT(A·B), IC 7400. NOR gate: OR shape with an output bubble, Y = NOT(A+B), IC 7402.](../assets/img/digital-electronics/nand-nor-symbols.svg)

**Everyday example:** the storage in your phone and pen drive is **NAND flash**: billions of cells repeated in one NAND-like pattern, because one repeated structure packs tightly and is cheap to make.

### Q2. Construct NOT, AND and OR gates using only NAND gates. Prove each with a truth table. ⭐

==Any gate can be made from NAND gates alone: NOT needs 1, AND needs 2 and OR needs 3.==

- ==**NOT, 1 NAND:**== tie both inputs together: $\overline{A \cdot A} = \overline{A}$.
- ==**AND, 2 NANDs:**== a NAND followed by a NAND used as NOT: $\overline{\overline{AB}} = AB$.
- ==**OR, 3 NANDs:**== invert A and B with two NANDs, then NAND them: $\overline{\overline{A}\cdot\overline{B}} = A + B$ (De Morgan).

**NOT from NAND**

![NOT from one NAND gate: input A goes to both inputs of the NAND gate, so the output is NOT A.](../assets/img/digital-electronics/nand-not.svg)

| A | Y = NAND(A, A) |
|---|---|
| 0 | 1 |
| 1 | 0 |

**AND from NAND**

![AND from two NAND gates: NAND 1 gives X = NOT(A·B); X feeds both inputs of NAND 2, which inverts it to give A·B.](../assets/img/digital-electronics/nand-and.svg)

| A | B | X = NAND(A, B) | Y = NAND(X, X) | A·B |
|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 1 | 1 |

**OR from NAND**

![OR from three NAND gates: NAND 1 and NAND 2, each with its inputs tied, give NOT A and NOT B; NAND 3 combines them to give A+B.](../assets/img/digital-electronics/nand-or.svg)

| A | B | A̅ | B̅ | Y = NAND(A̅, B̅) | A + B |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 | 1 |
| 1 | 1 | 0 | 0 | 1 | 1 |

In every table the last two columns match, which proves each circuit.

**Everyday example:** a shop alarm must ring if the **door OR the window** is opened, and the kit has only a 7400. Three of its four NAND gates make the OR gate, with one gate to spare.

### Q3. Construct NOT, OR and AND gates using only NOR gates. Prove each with a truth table. ⭐

==Any gate can be made from NOR gates alone: NOT needs 1, OR needs 2 and AND needs 3.==

- ==**NOT, 1 NOR:**== tie both inputs together: $\overline{A + A} = \overline{A}$.
- ==**OR, 2 NORs:**== a NOR followed by a NOR used as NOT: $\overline{\overline{A+B}} = A + B$.
- ==**AND, 3 NORs:**== invert A and B with two NORs, then NOR them: $\overline{\overline{A}+\overline{B}} = AB$ (De Morgan).
- ==**Dual of the NAND case:**== AND and OR swap roles.

**NOT from NOR**

![NOT from one NOR gate: input A goes to both inputs of the NOR gate, so the output is NOT A.](../assets/img/digital-electronics/nor-not.svg)

| A | Y = NOR(A, A) |
|---|---|
| 0 | 1 |
| 1 | 0 |

**OR from NOR**

![OR from two NOR gates: NOR 1 gives X = NOT(A+B); X feeds both inputs of NOR 2, which inverts it to give A+B.](../assets/img/digital-electronics/nor-or.svg)

| A | B | X = NOR(A, B) | Y = NOR(X, X) | A + B |
|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 |

**AND from NOR**

![AND from three NOR gates: NOR 1 and NOR 2, each with its inputs tied, give NOT A and NOT B; NOR 3 combines them to give A·B.](../assets/img/digital-electronics/nor-and.svg)

| A | B | A̅ | B̅ | Y = NOR(A̅, B̅) | A·B |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 1 | 1 |

**Everyday example:** a bike starts only when the **key is on AND the brake is pressed**. With only a 7402 (NOR) chip, three NOR gates give that AND.

## Quick quiz

### Q4. How many NAND gates are needed to build a NOR gate, and how many NOR gates to build a NAND gate?

> [!answer]- Answer
> **4 each.** NOR from NAND: build OR from 3 NANDs (Q2), then one more NAND as NOT gives $\overline{A+B}$. NAND from NOR: build AND from 3 NORs (Q3), then one more NOR as NOT gives $\overline{AB}$.

## Summary

- Universal gate: every Boolean function can be built from that one gate type; NAND and NOR are universal.
- NOT from either gate: tie both inputs together.
- NAND only: NOT 1, AND 2, OR 3. NOR only: NOT 1, OR 2, AND 3.
- OR from NAND and AND from NOR use the same trick: invert each input first, then one more gate (De Morgan).
- **Mistake to avoid:** swapping the counts. OR needs 3 NANDs but only 2 NORs; AND needs 2 NANDs but 3 NORs.
