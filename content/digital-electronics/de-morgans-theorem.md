---
id: de-morgans-theorem
title: De Morgan's Theorem
subject: digital-electronics
unit: 2
type: theory
syllabus: [UITII-004, UDSII-005]
lectures: 0.5
status: draft
sources:
  - "M. Morris Mano, Digital Logic and Computer Design, Ch. 2, DeMorgan's theorem (verify)"
  - "Floyd, Digital Fundamentals, Ch. 4, DeMorgan's theorems (verify)"
---

## Hook

The exam notice says: "You may sit the exam if you are **NOT (absent OR a defaulter)**." In plain words: you may sit if you are **NOT absent AND NOT a defaulter**. Pushing the NOT inside turned OR into AND. That everyday rewording is **De Morgan's theorem**, and it is the tool that breaks a long bar over an expression into short bars on single variables.

## Explained

### Q1. State and prove De Morgan's theorems. ⭐

==De Morgan's theorems state that the complement of a product is the sum of the complements, and the complement of a sum is the product of the complements.==

$$\overline{A \cdot B} = \overline{A} + \overline{B} \qquad\qquad \overline{A + B} = \overline{A} \cdot \overline{B}$$

| A | B | $\overline{AB}$ | $\overline{A} + \overline{B}$ | $\overline{A+B}$ | $\overline{A}\cdot\overline{B}$ |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 1 | 1 |
| 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 | 0 |

- ==**First theorem:**== $\overline{AB} = \overline{A} + \overline{B}$ (columns 3 and 4 match).
- ==**Second theorem:**== $\overline{A + B} = \overline{A}\,\overline{B}$ (columns 5 and 6 match).
- ==**Rule: break the bar, change the sign:**== splitting a bar turns · into + and + into ·.
- ==**Any number of variables:**== $\overline{ABC} = \overline{A} + \overline{B} + \overline{C}$.
- ==**NAND = bubbled OR:**== a NAND gate equals an OR gate with inverted inputs.
- ==**NOR = bubbled AND:**== a NOR gate equals an AND gate with inverted inputs.

```mermaid
flowchart LR
  accTitle: De Morgan's two theorems as gate equivalences
  accDescr: A NAND gate is equivalent to an OR gate with both inputs inverted. A NOR gate is equivalent to an AND gate with both inputs inverted.
  N1["NAND: (A·B) bar"] <-->|"equals"| E1["Bubbled OR: A̅ + B̅"]
  N2["NOR: (A+B) bar"] <-->|"equals"| E2["Bubbled AND: A̅ · B̅"]
```

**Everyday example:** "the gate stays shut if NOT (card valid AND face matched)" is the same as "shut if card NOT valid OR face NOT matched": the first theorem.

### Q2. Find the complement of $F = A\overline{B} + C$ using De Morgan's theorem. ⭐

==To complement an expression, apply De Morgan to the whole expression, then to each term, until bars sit only on single variables.==

1. ==**Complement both sides:**== $\overline{F} = \overline{A\overline{B} + C}$
2. ==**Break the outer bar (second theorem):**== $\overline{A\overline{B}} \cdot \overline{C}$
3. ==**Break the inner bar (first theorem):**== $(\overline{A} + \overline{\overline{B}}) \cdot \overline{C}$
4. ==**Involution ($\overline{\overline{B}} = B$):**== $(\overline{A} + B)\,\overline{C}$
5. ==**Check one row:**== A = 1, B = 0, C = 0 gives F = 1 and $\overline{F} = (0 + 0)\cdot 1 = 0$. Correct.
6. ==**Shortcut:**== swap + and ·, and complement every variable.

$\overline{F} = (\overline{A} + B)\overline{C} = \overline{A}\,\overline{C} + B\overline{C}$

```flow
layers: Complement the whole -> scissors: Break the outer bar, change the sign -> scissors: Break each inner bar -> check: Bars only on single variables
```

**Everyday example:** a lift alarm sounds when F = (door open AND NOT locked) OR overload. Its "all safe" signal is $\overline{F}$, found by exactly these steps.

## Quick quiz

### Q3. Simplify $Y = \overline{\overline{A} + B}$ using De Morgan's theorem.

> [!answer]- Answer
> Second theorem: $\overline{\overline{A} + B} = \overline{\overline{A}} \cdot \overline{B}$. Involution: $\overline{\overline{A}} = A$. So $Y = A\overline{B}$.

## Summary

- First theorem: $\overline{AB} = \overline{A} + \overline{B}$.
- Second theorem: $\overline{A + B} = \overline{A}\,\overline{B}$; both work for any number of variables.
- NAND = bubbled OR; NOR = bubbled AND.
- Complement an expression: break the outer bar first, then each inner bar (swap + ↔ ·, complement each variable).
- **Mistake to avoid:** breaking the bar without changing the sign. $\overline{AB} \neq \overline{A}\,\overline{B}$; it is $\overline{A} + \overline{B}$.
