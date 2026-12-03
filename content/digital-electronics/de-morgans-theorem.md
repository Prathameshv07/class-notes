---
id: de-morgans-theorem
title: De Morgan's Theorem
subject: digital-electronics
unit: 2
type: theory
syllabus: [UITII-004, UDSII-005]
status: draft
sources:
  - "M. Morris Mano, Digital Logic and Computer Design, Ch. 2 (verify)"
  - "Floyd, Digital Fundamentals, Ch. 4 (verify)"
---

## Why should you care?

An exam rule says: "You fail if you are **not** (present **and** passed)." That means: you fail if you were **not present, or did not pass**. Breaking the "not" over a pair of conditions flips AND into OR. This simple idea is **De Morgan's theorem**.

It matters in circuits because a long bar over a whole expression is hard to build directly. De Morgan breaks the bar into smaller bars on single variables. It is also the reason a NAND gate can act as an OR gate with inverted inputs, which is how designers turn any circuit into a NAND-only or NOR-only circuit.

## In one line

De Morgan's theorem states that the complement of a product equals the sum of the complements, $\overline{AB} = \overline{A} + \overline{B}$, and the complement of a sum equals the product of the complements, $\overline{A + B} = \overline{A} \cdot \overline{B}$.

## Diagram

```mermaid
flowchart LR
  accTitle: De Morgan's two theorems as gate equivalences
  accDescr: A NAND gate is equivalent to an OR gate with both inputs inverted. A NOR gate is equivalent to an AND gate with both inputs inverted.
  N1["NAND: (A·B) bar"] <-->|"equals"| E1["Bubbled OR: A bar + B bar"]
  N2["NOR: (A+B) bar"] <-->|"equals"| E2["Bubbled AND: A bar · B bar"]
```

## Analogy and real-life example

### Analogy: the attendance rule

"You may sit the exam if you are NOT (absent OR defaulter)" means "you may sit if you are NOT absent AND NOT a defaulter". Pushing the NOT inside turned OR into AND: $\overline{A + D} = \overline{A}\,\overline{D}$. That is De Morgan's second theorem in everyday language.

### Real system: active-low signals

Many chips use **active-low** pins, which act when the signal is 0 (written with a bar, like $\overline{CS}$ for "chip select"). If a memory chip must be selected when either of two conditions holds, designers often build it as a NAND (that is, a bubbled OR) instead of an OR plus inverter. In the 8051 you will meet active-low signals such as $\overline{EA}$ and $\overline{PSEN}$ in Sem 4.

## Explained

### Q1. State De Morgan's theorems. ⭐

==**First theorem:** the complement of a product is the sum of the complements.==

$$\overline{A \cdot B} = \overline{A} + \overline{B}$$

==**Second theorem:** the complement of a sum is the product of the complements.==

$$\overline{A + B} = \overline{A} \cdot \overline{B}$$

==**Easy rule: "break the bar, change the sign".**== When you split a bar, AND becomes OR and OR becomes AND.

The theorems work for any number of variables:
- $\overline{ABC} = \overline{A} + \overline{B} + \overline{C}$
- $\overline{A + B + C} = \overline{A}\,\overline{B}\,\overline{C}$

### Q2. Prove De Morgan's first theorem using a truth table. ⭐

Prove $\overline{AB} = \overline{A} + \overline{B}$:

| A | B | AB | $\overline{AB}$ | $\overline{A}$ | $\overline{B}$ | $\overline{A} + \overline{B}$ |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 0 | 0 | 0 | 0 |

==The $\overline{AB}$ and $\overline{A} + \overline{B}$ columns are identical in every row,== so the theorem is proved.

### Q3. Prove De Morgan's second theorem using a truth table. ⭐

Prove $\overline{A + B} = \overline{A} \cdot \overline{B}$:

| A | B | A + B | $\overline{A+B}$ | $\overline{A}$ | $\overline{B}$ | $\overline{A} \cdot \overline{B}$ |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 1 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 | 0 | 0 |

==The $\overline{A+B}$ and $\overline{A}\cdot\overline{B}$ columns are identical in every row,== so the theorem is proved.

### Q4. What are bubbled gates? How does De Morgan's theorem relate gates? [2M]

==De Morgan's theorem shows that each gate has an equivalent form with inverted inputs (a "bubbled" gate).==

| Gate | Equivalent form | From |
|---|---|---|
| ==**NAND**== | ==Bubbled OR== (OR with inverted inputs) | $\overline{AB} = \overline{A} + \overline{B}$ |
| ==**NOR**== | ==Bubbled AND== (AND with inverted inputs) | $\overline{A+B} = \overline{A}\,\overline{B}$ |

This is why a NAND gate can do the job of an OR gate when its inputs are already inverted, the key idea behind NAND-only design.

### Q5. Simplify $Y = \overline{\overline{A} + B}$ using De Morgan's theorem. [2M]

| Step | Expression | Law |
|---|---|---|
| 1 | $\overline{\overline{A} + B}$ | Given |
| 2 | $\overline{\overline{A}} \cdot \overline{B}$ | De Morgan (second theorem) |
| 3 | $A\overline{B}$ | Involution: $\overline{\overline{A}} = A$ |

$Y = A\overline{B}$.

### Q6. Simplify $Y = \overline{\overline{AB} + C}$. [2M]

| Step | Expression | Law |
|---|---|---|
| 1 | $\overline{\overline{AB} + C}$ | Given |
| 2 | $\overline{\overline{AB}} \cdot \overline{C}$ | De Morgan (break the outer bar) |
| 3 | $AB\overline{C}$ | Involution |

$Y = AB\overline{C}$.

### Q7. Find the complement of $F = A\overline{B} + C$. ⭐

==To complement an expression: apply De Morgan to the whole, then to each term.== (Equivalently: swap + and ·, and complement every variable.)

| Step | Expression | Law |
|---|---|---|
| 1 | $\overline{F} = \overline{A\overline{B} + C}$ | Complement both sides |
| 2 | $\overline{A\overline{B}} \cdot \overline{C}$ | De Morgan (second theorem) |
| 3 | $(\overline{A} + \overline{\overline{B}}) \cdot \overline{C}$ | De Morgan (first theorem) |
| 4 | $(\overline{A} + B)\,\overline{C}$ | Involution |

$\overline{F} = (\overline{A} + B)\overline{C} = \overline{A}\,\overline{C} + B\overline{C}$.

**Check A = 1, B = 0, C = 0:** F = 1·1 + 0 = 1, and $\overline{F} = (0 + 0)\cdot 1 = 0$. Correct.

### Q8. Simplify $Y = \overline{\overline{A + B} + \overline{A + \overline{B}}}$. [2M]

| Step | Expression | Law |
|---|---|---|
| 1 | $\overline{\overline{A + B} + \overline{A + \overline{B}}}$ | Given |
| 2 | $\overline{\overline{A + B}} \cdot \overline{\overline{A + \overline{B}}}$ | De Morgan (outer bar) |
| 3 | $(A + B)(A + \overline{B})$ | Involution |
| 4 | $A + B\overline{B} = A$ | Distributive, complement, identity |

$Y = A$.

> [!tip] Try it in a simulator
> 1. In **CircuitVerse** (circuitverse.org → Launch Simulator), place two **Input** blocks and two **Output** blocks.
> 2. Circuit 1: wire both inputs into a **NAND** gate, then to Output 1.
> 3. Circuit 2: pass each input through its own **NOT** gate, then into an **OR** gate, then to Output 2.
> 4. Click through 00, 01, 10, 11. Both outputs always match: $\overline{AB} = \overline{A} + \overline{B}$.
> 5. Repeat with NOR versus NOT–NOT–AND to see the second theorem.

## Key points

> [!important] Key points
> - First theorem: $\overline{AB} = \overline{A} + \overline{B}$.
> - Second theorem: $\overline{A + B} = \overline{A} \cdot \overline{B}$.
> - Rule: break the bar, change the sign (· ↔ +).
> - Works for any number of variables: $\overline{ABC} = \overline{A} + \overline{B} + \overline{C}$.
> - NAND = bubbled OR; NOR = bubbled AND.
> - Complement of an expression: swap + and ·, complement each variable.
> - Proof: truth table with matching columns for every input combination.

## Common mistakes

> [!warning] Common mistake
> **Breaking the bar without changing the sign.** $\overline{AB} \neq \overline{A}\,\overline{B}$. When the bar is split, AND must become OR: $\overline{AB} = \overline{A} + \overline{B}$.

> [!warning] Common mistake
> **Breaking two bars at once.** In $\overline{\overline{AB} + C}$, break the **outer** bar first. Splitting inner and outer bars in one step causes sign errors.

## Sources

- M. Morris Mano, *Digital Logic and Computer Design*, Prentice Hall, Ch. 2, DeMorgan's theorem (verify).
- Floyd, *Digital Fundamentals*, Pearson, Ch. 4, DeMorgan's theorems (verify).
- University syllabus, Sem 2 Digital Electronics: BSc IT UITII-004 and BSc DS UDSII-005 (same units), Unit 2 (BOS 05/06/2026).
