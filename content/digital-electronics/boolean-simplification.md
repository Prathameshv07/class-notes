---
id: boolean-simplification
title: Simplifying Boolean Expressions
subject: digital-electronics
unit: 2
type: theory
syllabus: [UITII-004, UDSII-005]
lectures: 0.5
status: draft
sources:
  - "M. Morris Mano, Digital Logic and Computer Design, Ch. 2, algebraic manipulation (verify)"
  - "Floyd, Digital Fundamentals, Ch. 4, simplification using Boolean algebra (verify)"
---

## Hook

"Turn left, walk 100 m, then turn right three times" gets you to the same place as "turn left, walk 100 m, turn left". The extra turns were wasted. A logic expression written straight from a rule book often has the same kind of waste. **Simplifying** it with the Boolean laws and De Morgan's theorem gives the same truth table with fewer gates: cheaper, faster and using less power.

## Explained

### Q1. Simplify $Y = \overline{A}BC + A\overline{B}C + AB\overline{C} + ABC$ and compare the circuits. ⭐

==Simplifying a Boolean expression means applying Boolean laws step by step to get an equivalent expression with fewer terms and literals, so the circuit needs fewer gates.==

This is the **majority function** (1 when at least two inputs are 1). The trick is to repeat ABC, because it pairs with each of the other three terms.

1. ==**Idempotent, repeat ABC:**== $\overline{A}BC + A\overline{B}C + AB\overline{C} + ABC + ABC + ABC$
2. ==**Regroup in pairs:**== $(\overline{A}BC + ABC) + (A\overline{B}C + ABC) + (AB\overline{C} + ABC)$
3. ==**Distributive, take out the common part:**== $BC(\overline{A} + A) + AC(\overline{B} + B) + AB(\overline{C} + C)$
4. ==**Complement and identity:**== $Y = AB + BC + AC$
5. ==**Gate saving:**== from 3 NOT, 4 three-input AND and 1 four-input OR to 3 two-input AND and 1 OR.

```mermaid
flowchart LR
  accTitle: Majority circuit after simplification
  accDescr: Inputs A, B and C feed three AND gates producing AB, BC and AC. The three outputs feed one OR gate, giving Y equals AB plus BC plus AC.
  A["A"] --> G1["AND: AB"]
  B["B"] --> G1
  B --> G2["AND: BC"]
  C["C"] --> G2
  A --> G3["AND: AC"]
  C --> G3
  G1 & G2 & G3 --> OR["OR"]
  OR --> Y["Y = AB + BC + AC"]
```

**Everyday example:** in a talent show with three judges, a contestant goes through when at least two press "yes". The voting box is exactly $AB + BC + AC$.

### Q2. Simplify $Y = \overline{\overline{A + B} + \overline{A + \overline{B}}}$ using De Morgan's theorem and Boolean laws. ⭐

==A De Morgan simplification first breaks the outer bar, then uses the Boolean laws on what is left.==

1. ==**De Morgan on the outer bar:**== $\overline{\overline{A + B}} \cdot \overline{\overline{A + \overline{B}}}$
2. ==**Involution (double bars cancel):**== $(A + B)(A + \overline{B})$
3. ==**Special distributive law:**== $A + B\overline{B}$
4. ==**Complement ($B\overline{B} = 0$):**== $A + 0$
5. ==**Identity:**== $Y = A$
6. ==**Name the law at every step:**== the law carries marks in the exam.

```flow
scissors: Break the outer bar -> undo-2: Cancel double bars -> split: Distributive law -> sparkles: Y = A
```

**Everyday example:** a society barrier rule reads "open if (tag valid AND main gate) OR (tag valid AND NOT main gate)", that is $TM + T\overline{M}$, which simplifies to **T**. The barrier needs only the tag reader; the main-gate sensor never mattered.

## Quick quiz

### Q3. Simplify $Y = \overline{A}\,\overline{B} + \overline{A}B + AB$.

> [!answer]- Answer
> $\overline{A}(\overline{B} + B) + AB = \overline{A} + AB$ (distributive, complement), then absorption $\overline{A} + AB = \overline{A} + B$. So $Y = \overline{A} + B$.

## Summary

- Simplify to cut gates, delay and power; the truth table stays the same.
- Patterns: $AB + A\overline{B} = A$; $(A + B)(A + \overline{B}) = A$; $A + \overline{A}B = A + B$.
- Repeat a term with the idempotent law when it pairs with several others (majority: $AB + BC + AC$).
- With bars over sums or products, apply De Morgan to the outer bar first.
- **Mistake to avoid:** dropping a bar while copying a step. Most wrong answers come from a lost bar.
