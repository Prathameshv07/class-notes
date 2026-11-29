---
id: boolean-simplification
title: Simplifying Boolean Expressions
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

A housing society wants its gate barrier to open when a resident's tag is read. The first design, written straight from the rules, needed ten gates. After simplification it needed two. Same behaviour, a fifth of the hardware.

Simplification is the most common numerical in this unit. You take a long expression and apply the laws from the last lecture, step by step, until nothing more can be removed. Each step must name the law used, so the examiner can follow your reasoning.

The good news: a handful of patterns appear again and again. Once you spot them, most questions take only four or five lines.

## In one line

Simplifying a Boolean expression means applying Boolean laws step by step to get an equivalent expression with fewer terms and fewer variables, so that the circuit needs fewer gates.

## Explained

### Q1. Why do we simplify Boolean expressions? [2M]

==Simplification gives an equivalent expression with fewer terms and literals, so the circuit is smaller.==

- ==**Fewer gates:**== lower cost and less chip area.
- ==**Fewer gate levels:**== faster circuit (less propagation delay).
- ==**Lower power use**== and less heat.
- ==**Fewer connections:**== more reliable, easier to test.

A **literal** is a variable or its complement (A, $\overline{A}$). "Simplest" usually means fewest literals and terms.

### Q2. What steps should you follow to simplify an expression? ⭐

1. ==**Remove brackets**== by multiplying out (distributive law) where it helps.
2. ==**Look for a common factor**== and take it out: $AB + A\overline{B} = A(B + \overline{B})$.
3. ==**Apply complement and identity:**== $B + \overline{B} = 1$, $A \cdot 1 = A$.
4. ==**Apply absorption:**== $A + AB = A$, $A + \overline{A}B = A + B$.
5. ==**Use idempotent to repeat a term**== when one term can help two others: $X = X + X$.
6. ==**Stop when no law reduces it further**,== and check with a truth table if time allows.

Write the law name beside every step.

### Q3. Simplify $Y = AB + A\overline{B}$. [2M]

| Step | Expression | Law |
|---|---|---|
| 1 | $AB + A\overline{B}$ | Given |
| 2 | $A(B + \overline{B})$ | Distributive (take out A) |
| 3 | $A \cdot 1$ | Complement |
| 4 | $A$ | Identity |

$Y = A$. The circuit needs **no gates**: just a wire from A.

### Q4. Simplify $Y = AB + ABC + A\overline{B}$. [2M]

| Step | Expression | Law |
|---|---|---|
| 1 | $AB + ABC + A\overline{B}$ | Given |
| 2 | $AB(1 + C) + A\overline{B}$ | Distributive |
| 3 | $AB + A\overline{B}$ | Null ($1 + C = 1$), identity |
| 4 | $A(B + \overline{B}) = A$ | Distributive, complement, identity |

$Y = A$.

### Q5. Simplify $Y = (A + B)(A + \overline{B})$. [2M]

| Step | Expression | Law |
|---|---|---|
| 1 | $(A + B)(A + \overline{B})$ | Given |
| 2 | $A + B\overline{B}$ | Distributive: $(A + B)(A + C) = A + BC$ |
| 3 | $A + 0$ | Complement |
| 4 | $A$ | Identity |

$Y = A$. (This is the **dual** of Q3.)

### Q6. Simplify $Y = \overline{A}\,\overline{B} + \overline{A}B + AB$. ⭐

| Step | Expression | Law |
|---|---|---|
| 1 | $\overline{A}\,\overline{B} + \overline{A}B + AB$ | Given |
| 2 | $\overline{A}(\overline{B} + B) + AB$ | Distributive (first two terms) |
| 3 | $\overline{A} \cdot 1 + AB = \overline{A} + AB$ | Complement, identity |
| 4 | $\overline{A} + B$ | Absorption: $\overline{A} + AB = \overline{A} + B$ |

$Y = \overline{A} + B$.

**Check (truth table):** Y is 0 only for A = 1, B = 0, both in the original (no term matches 10) and in $\overline{A} + B$. Correct.

### Q7. Simplify $Y = \overline{A}BC + A\overline{B}C + AB\overline{C} + ABC$. ⭐

This is the **majority function**: Y is 1 when at least two inputs are 1. The trick is to **repeat ABC** (idempotent law), because it pairs with each of the other three terms.

| Step | Expression | Law |
|---|---|---|
| 1 | $\overline{A}BC + A\overline{B}C + AB\overline{C} + ABC$ | Given |
| 2 | $\overline{A}BC + A\overline{B}C + AB\overline{C} + ABC + ABC + ABC$ | Idempotent: $ABC = ABC + ABC + ABC$ |
| 3 | $(\overline{A}BC + ABC) + (A\overline{B}C + ABC) + (AB\overline{C} + ABC)$ | Commutative, associative (regroup) |
| 4 | $BC(\overline{A} + A) + AC(\overline{B} + B) + AB(\overline{C} + C)$ | Distributive |
| 5 | $BC + AC + AB$ | Complement, identity |

$Y = AB + BC + AC$: 3 two-input ANDs and one OR, instead of 4 three-input ANDs, 3 NOTs and one OR.

### Q8. Simplify $Y = AB + \overline{A}C + BC$. ⭐

The term BC is **redundant** (the consensus of AB and $\overline{A}C$).

| Step | Expression | Law |
|---|---|---|
| 1 | $AB + \overline{A}C + BC$ | Given |
| 2 | $AB + \overline{A}C + BC(A + \overline{A})$ | Complement, identity ($BC = BC \cdot 1$) |
| 3 | $AB + \overline{A}C + ABC + \overline{A}BC$ | Distributive |
| 4 | $AB(1 + C) + \overline{A}C(1 + B)$ | Distributive (regroup) |
| 5 | $AB + \overline{A}C$ | Null, identity |

$Y = AB + \overline{A}C$.

### Q9. Simplify $Y = ABC + AB\overline{C} + \overline{A}BC$. [2M]

| Step | Expression | Law |
|---|---|---|
| 1 | $ABC + AB\overline{C} + \overline{A}BC$ | Given |
| 2 | $AB(C + \overline{C}) + \overline{A}BC$ | Distributive |
| 3 | $AB + \overline{A}BC$ | Complement, identity |
| 4 | $B(A + \overline{A}C)$ | Distributive (take out B) |
| 5 | $B(A + C)$ | Absorption: $A + \overline{A}C = A + C$ |

$Y = B(A + C) = AB + BC$.

> [!beyond] Beyond the syllabus
> Algebraic simplification needs practice and some luck in spotting patterns. Engineers use a graphical method called the **Karnaugh map (K-map)**, which finds the simplest form systematically for up to 4–5 variables, and computer algorithms (Quine–McCluskey, Espresso) for larger circuits. You may meet K-maps in later courses.

## Analogy and real-life example

### Analogy: simplifying directions

"Turn left, walk 100 m, turn right, turn right again, turn right once more" is the same as "turn left, walk 100 m, turn left". Three right turns make one left turn. Simplification removes the wasted moves without changing where you end up.

### Real system: the gate barrier

A society barrier opens if (tag valid AND gate is the main gate) OR (tag valid AND gate is not the main gate) OR (tag valid AND guard override). With T = tag valid, M = main gate, G = override: $Y = TM + T\overline{M} + TG$. Using Q3's pattern, $TM + T\overline{M} = T$, and then $T + TG = T$ by absorption. So $Y = T$: the barrier only needs the tag reader. The "main gate" and "override" inputs never mattered.

## Diagram

```mermaid
flowchart TB
  accTitle: Majority function before and after simplification
  accDescr: The expression with four three-variable terms needs four 3-input AND gates, three NOT gates and a 4-input OR. After simplification to AB plus BC plus AC, it needs three 2-input AND gates and one 3-input OR.
  O["Before: A bar·BC + A·B bar·C + AB·C bar + ABC (4 AND3, 3 NOT, 1 OR4)"] -->|"idempotent + distributive + complement"| S["After: AB + BC + AC (3 AND2, 1 OR3)"]
```

## Key points

> [!important] Key points
> - Simplify to reduce gates, delay, power and cost; the truth table stays the same.
> - Common patterns: $AB + A\overline{B} = A$; $(A + B)(A + \overline{B}) = A$.
> - Absorption: $A + AB = A$; $A + \overline{A}B = A + B$.
> - Repeat a term with the idempotent law ($X = X + X$) when it can pair with several others.
> - Consensus: $AB + \overline{A}C + BC = AB + \overline{A}C$.
> - Majority: $\overline{A}BC + A\overline{B}C + AB\overline{C} + ABC = AB + BC + AC$.
> - Name the law at every step; verify with a truth table.

## Common mistakes

> [!warning] Common mistake
> **Cancelling terms as in ordinary algebra.** You cannot "cancel" A from $A + AB$ to get B. Use absorption: $A + AB = A$.

> [!warning] Common mistake
> **Dropping a bar.** $\overline{A}B$ and $AB$ are different terms. Copy every bar carefully at each step; most wrong answers come from a lost bar.

> [!warning] Common mistake
> **Writing steps without law names.** In exams, the law at each step carries marks.

## Sources

- M. Morris Mano, *Digital Logic and Computer Design*, Prentice Hall, Ch. 2, algebraic manipulation (verify).
- Floyd, *Digital Fundamentals*, Pearson, Ch. 4, simplification using Boolean algebra (verify).
- University syllabus, Sem 2 Digital Electronics: BSc IT UITII-004 and BSc DS UDSII-005 (same units), Unit 2 (BOS 05/06/2026).
