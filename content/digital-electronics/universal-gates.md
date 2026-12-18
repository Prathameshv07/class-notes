---
id: universal-gates
title: Universal Gates (NAND and NOR)
subject: digital-electronics
unit: 2
type: theory
syllabus: [UITII-004, UDSII-005]
lectures: 1
status: draft
sources:
  - "M. Morris Mano, Digital Logic and Computer Design, Ch. 2 and 3, NAND and NOR implementation (verify)"
  - "Floyd, Digital Fundamentals, Ch. 3 and 5, universal property of NAND and NOR (verify)"
  - "Texas Instruments, SN74LS00 and SN74LS02 datasheets"
---

## Hook

A child with a big box of **only one kind of LEGO brick**, the plain 2×4, can still build a house, a car and a bridge: it just takes more bricks and a plan. Chip designers have such a brick too. With enough **NAND** gates (or enough **NOR** gates) you can build NOT, AND, OR and, from them, every digital circuit, even a whole processor. That is why NAND and NOR are called **universal gates**, and why the exam asks you to "build X using only NAND gates".

## Explained

### Q3. What is a universal gate? Why are NAND and NOR called universal gates? ⭐

==A universal gate is a gate from which every Boolean function, and so every other gate, can be built using only that one gate type.==

| A | B | NAND $\overline{AB}$ | NOR $\overline{A+B}$ |
|---|---|---|---|
| 0 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |

- ==**NAND = AND + NOT:**== output 0 only when all inputs are 1 (IC 7400).
- ==**NOR = OR + NOT:**== output 1 only when all inputs are 0 (IC 7402).
- ==**AND, OR and NOT can build any function,**== so a gate that can make all three is enough.
- ==**NAND alone makes NOT, AND and OR**== (Q4), and so does NOR alone (Q5).
- ==**Benefit:**== one IC type to stock, simpler chip design, lower cost.

```mermaid
flowchart LR
  accTitle: Why NAND is universal
  accDescr: NAND gates alone can build NOT, AND and OR. NOT, AND and OR together can build any Boolean function, so NAND alone can build any function.
  N["NAND only"] --> X["NOT"]
  N --> Y["AND"]
  N --> Z["OR"]
  X & Y & Z --> F["Any Boolean function"]
```

**Everyday example:** the storage in your phone and pen drive is **NAND flash**: billions of cells wired in the NAND pattern, because one repeated structure packs tightly and is cheap to make.

### Q4. Construct NOT, AND and OR gates using only NAND gates. Prove each with a truth table. ⭐

==Any gate can be made from NAND gates alone: NOT needs 1, AND needs 2 and OR needs 3.==

- ==**NOT, 1 NAND:**== tie both inputs together: $\overline{A \cdot A} = \overline{A}$.
- ==**AND, 2 NANDs:**== a NAND followed by a NAND used as NOT: $\overline{\overline{AB}} = AB$.
- ==**OR, 3 NANDs:**== invert A and B with two NANDs, then NAND them: $\overline{\overline{A}\cdot\overline{B}} = A + B$ (De Morgan).

**NOT from NAND**

```mermaid
flowchart LR
  accTitle: NOT gate from one NAND gate
  accDescr: Input A is connected to both inputs of a single NAND gate, whose output is A bar.
  A["A"] -->|input 1| N1["NAND"]
  A -->|input 2| N1
  N1 --> Y["Y = A̅"]
```

| A | Y = NAND(A, A) |
|---|---|
| 0 | 1 |
| 1 | 0 |

**AND from NAND**

```mermaid
flowchart LR
  accTitle: AND gate from two NAND gates
  accDescr: A and B go into NAND 1, giving the complement of A B. That output goes to both inputs of NAND 2, which inverts it to give A B.
  A["A"] --> N1["NAND 1"]
  B["B"] --> N1
  N1 -->|"X = NOT(AB), to both inputs"| N2["NAND 2 as NOT"]
  N2 --> Y["Y = AB"]
```

| A | B | X = NAND(A, B) | Y = NAND(X, X) | A·B |
|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 1 | 1 |

**OR from NAND**

```mermaid
flowchart LR
  accTitle: OR gate from three NAND gates
  accDescr: A goes to both inputs of NAND 1, giving A bar. B goes to both inputs of NAND 2, giving B bar. NAND 3 combines A bar and B bar, giving A plus B.
  A["A"] -->|both inputs| N1["NAND 1 = A̅"]
  B["B"] -->|both inputs| N2["NAND 2 = B̅"]
  N1 --> N3["NAND 3"]
  N2 --> N3
  N3 --> Y["Y = A + B"]
```

| A | B | A̅ | B̅ | Y = NAND(A̅, B̅) | A + B |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 | 1 |
| 1 | 1 | 0 | 0 | 1 | 1 |

In every table the last two columns match, which proves each circuit.

**Everyday example:** a lab kit has only 7400 (NAND) chips, but a shop alarm must ring if **door OR window** is open. Three NAND gates from one 7400 make that OR gate, with one gate to spare.

### Q5. Construct NOT, OR and AND gates using only NOR gates. Prove each with a truth table. ⭐

==Any gate can be made from NOR gates alone: NOT needs 1, OR needs 2 and AND needs 3.==

- ==**NOT, 1 NOR:**== tie both inputs together: $\overline{A + A} = \overline{A}$.
- ==**OR, 2 NORs:**== a NOR followed by a NOR used as NOT: $\overline{\overline{A+B}} = A + B$.
- ==**AND, 3 NORs:**== invert A and B with two NORs, then NOR them: $\overline{\overline{A}+\overline{B}} = AB$ (De Morgan).
- ==**Dual of the NAND case:**== AND and OR swap roles.

**NOT from NOR**

```mermaid
flowchart LR
  accTitle: NOT gate from one NOR gate
  accDescr: Input A is connected to both inputs of a single NOR gate, whose output is A bar.
  A["A"] -->|input 1| N1["NOR"]
  A -->|input 2| N1
  N1 --> Y["Y = A̅"]
```

| A | Y = NOR(A, A) |
|---|---|
| 0 | 1 |
| 1 | 0 |

**OR from NOR**

```mermaid
flowchart LR
  accTitle: OR gate from two NOR gates
  accDescr: A and B go into NOR 1, giving the complement of A plus B. That output goes to both inputs of NOR 2, which inverts it to give A plus B.
  A["A"] --> N1["NOR 1"]
  B["B"] --> N1
  N1 -->|"X = NOT(A+B), to both inputs"| N2["NOR 2 as NOT"]
  N2 --> Y["Y = A + B"]
```

| A | B | X = NOR(A, B) | Y = NOR(X, X) | A + B |
|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 |

**AND from NOR**

```mermaid
flowchart LR
  accTitle: AND gate from three NOR gates
  accDescr: A goes to both inputs of NOR 1, giving A bar. B goes to both inputs of NOR 2, giving B bar. NOR 3 combines A bar and B bar, giving A B.
  A["A"] -->|both inputs| N1["NOR 1 = A̅"]
  B["B"] -->|both inputs| N2["NOR 2 = B̅"]
  N1 --> N3["NOR 3"]
  N2 --> N3
  N3 --> Y["Y = AB"]
```

| A | B | A̅ | B̅ | Y = NOR(A̅, B̅) | A·B |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 1 | 1 |

**Everyday example:** the Apollo Guidance Computer that helped land astronauts on the Moon was built almost entirely from one chip type, a NOR gate, because using one well-tested part made it more reliable.

## Quick quiz

### Q6. How many NAND gates are needed to build a NOR gate? How?

> [!answer]- Answer
> **4 NAND gates:** build OR from 3 NANDs (Q4), then add one NAND as NOT, giving $\overline{A+B}$. In the same way a NAND gate needs 4 NOR gates.

### Q7. How many NAND gates and how many NOR gates does an AND gate need, and an OR gate?

> [!answer]- Answer
> AND: **2 NANDs** or **3 NORs**. OR: **3 NANDs** or **2 NORs**. A gate built from its own family (AND from NAND, OR from NOR) needs only 2.

## Summary

- Universal gate: every Boolean function can be built from that one gate type; NAND and NOR are universal.
- NAND $= \overline{AB}$ (0 only when all inputs are 1, IC 7400); NOR $= \overline{A+B}$ (1 only when all inputs are 0, IC 7402).
- NOT from either gate: tie both inputs together.
- NAND only: NOT 1, AND 2, OR 3. NOR only: NOT 1, OR 2, AND 3.
- **Mistake to avoid:** swapping the counts. OR needs 3 NANDs but only 2 NORs; AND needs 2 NANDs but 3 NORs.
