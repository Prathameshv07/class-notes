---
id: boolean-algebra-laws
title: Boolean Algebra Laws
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

Suppose a circuit needs 12 gates. Every gate costs money, takes space on the chip, uses power and adds delay. If the same job can be done with 3 gates, the device becomes cheaper, cooler and faster.

How do we know two circuits do the same job? Building and testing both is slow. **Boolean algebra** lets us prove it on paper, the same way ordinary algebra shows that $2x + 3x = 5x$.

This lecture lists the laws. The next two lectures use them to simplify expressions, and then to turn the simplified expressions into smaller circuits.

## In one line

Boolean algebra is the algebra of variables that take only the values 0 and 1, using the operations AND (·), OR (+) and NOT (‾), and its laws let us rewrite and simplify logic expressions without changing their truth tables.

## Explained

### Q1. What is Boolean algebra? [2M]

==Boolean algebra is a system of algebra in which variables have only two values, 0 and 1, and the operations are AND, OR and NOT.==

- ==**Developed by George Boole (1854);**== applied to switching circuits by Claude Shannon (1937).
- ==**Variables:**== A, B, C … each 0 (false) or 1 (true).
- ==**Operations:**== AND ($A \cdot B$), OR ($A + B$), NOT ($\overline{A}$).
- ==**Order of operations:**== brackets first, then NOT, then AND, then OR.
- ==**Purpose:**== analyse and simplify logic circuits.

### Q2. What are the basic laws of Boolean algebra? ⭐

| Law | OR form | AND form |
|---|---|---|
| ==**Identity**== | $A + 0 = A$ | $A \cdot 1 = A$ |
| ==**Null (annulment)**== | $A + 1 = 1$ | $A \cdot 0 = 0$ |
| ==**Idempotent**== | $A + A = A$ | $A \cdot A = A$ |
| ==**Complement**== | $A + \overline{A} = 1$ | $A \cdot \overline{A} = 0$ |
| ==**Involution (double NOT)**== | $\overline{\overline{A}} = A$ | |

Each can be proved by trying A = 0 and A = 1. For example, complement: if A = 0, then $0 + 1 = 1$; if A = 1, then $1 + 0 = 1$.

### Q3. State the commutative, associative and distributive laws. ⭐

| Law | OR form | AND form |
|---|---|---|
| ==**Commutative**== | $A + B = B + A$ | $AB = BA$ |
| ==**Associative**== | $(A + B) + C = A + (B + C)$ | $(AB)C = A(BC)$ |
| ==**Distributive**== | $A + BC = (A + B)(A + C)$ | $A(B + C) = AB + AC$ |

- The AND form of the distributive law works like ordinary algebra.
- ==**The OR form, $A + BC = (A + B)(A + C)$, has no match in ordinary algebra.**== It is special to Boolean algebra (proved in Q5).

### Q4. What are the absorption laws? ⭐

| Law | Statement | Proof |
|---|---|---|
| ==**Absorption 1**== | $A + AB = A$ | $A(1 + B) = A \cdot 1 = A$ |
| ==**Absorption 2**== | $A(A + B) = A$ | $AA + AB = A + AB = A$ |
| ==**Absorption 3 (redundancy)**== | $A + \overline{A}B = A + B$ | $(A + \overline{A})(A + B) = 1 \cdot (A + B)$, using the OR-distributive law |
| ==**Absorption 4**== | $A(\overline{A} + B) = AB$ | $A\overline{A} + AB = 0 + AB$ |

These four save the most gates in practice.

### Q5. Prove $A + BC = (A + B)(A + C)$. ⭐

**Algebraic proof** (start from the right side):

| Step | Expression | Law used |
|---|---|---|
| 1 | $(A + B)(A + C)$ | Given |
| 2 | $AA + AC + AB + BC$ | Multiply out |
| 3 | $A + AC + AB + BC$ | Idempotent: $AA = A$ |
| 4 | $A(1 + C + B) + BC$ | Factor out A |
| 5 | $A \cdot 1 + BC$ | Null: $1 + \text{anything} = 1$ |
| 6 | $A + BC$ | Identity |

**Truth-table proof:** for all 8 combinations of A, B, C, both sides give the same output (both are 1 when A = 1, or when B = C = 1).

### Q6. What is the principle of duality? [2M]

==Every Boolean law stays true if we swap AND with OR and 0 with 1 (variables are not complemented).==

| Law | Its dual |
|---|---|
| $A + 0 = A$ | $A \cdot 1 = A$ |
| $A + AB = A$ | $A(A + B) = A$ |
| $A(B + C) = AB + AC$ | $A + BC = (A + B)(A + C)$ |

So each law comes in a pair: prove one, and its dual is true automatically.

### Q7. How do you prove a Boolean identity using a truth table? [2M]

==Write every input combination, evaluate both sides, and check that the two output columns are identical.==

Prove $A + \overline{A}B = A + B$:

| A | B | $\overline{A}B$ | $A + \overline{A}B$ | $A + B$ |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 |

The last two columns match in every row, so the identity is true.

> [!beyond] Beyond the syllabus
> Boolean algebra is used far outside circuits. Every `if` condition in Python, every SQL `WHERE` clause and every search filter ("price under ₹500 AND rating above 4") is a Boolean expression. Compilers and database query optimisers apply these same laws to make conditions run faster.

## Analogy and real-life example

### Analogy: an online shopping filter

Search for "phones under ₹15,000" (A) AND "phones under ₹15,000 OR 5G" (A + B). Every phone in the first list is already in the second, so the combined filter is just "under ₹15,000". That is absorption: $A(A + B) = A$.

### Real system: chip design software

Engineers describe a chip in a hardware language such as Verilog. A **logic synthesis** tool then applies Boolean laws automatically to reduce millions of gates before the chip is made. The rules it uses are the same identities in this note.

## Diagram

```mermaid
flowchart TB
  accTitle: Groups of Boolean laws
  accDescr: Boolean laws fall into basic laws (identity, null, idempotent, complement, involution), structural laws (commutative, associative, distributive), absorption laws, and De Morgan's theorem, all linked by the principle of duality.
  L[Boolean algebra laws] --> B1["Basic: identity, null, idempotent, complement, involution"]
  L --> B2["Structural: commutative, associative, distributive"]
  L --> B3["Absorption: A + AB = A, A + A bar B = A + B"]
  L --> B4["De Morgan's theorem (later lecture)"]
  L --> D["Duality: swap + with · and 0 with 1"]
```

## Key points

> [!important] Key points
> - Boolean algebra: variables are 0 or 1; operations AND, OR, NOT.
> - Identity: $A + 0 = A$, $A \cdot 1 = A$. Null: $A + 1 = 1$, $A \cdot 0 = 0$.
> - Idempotent: $A + A = A$, $AA = A$. Complement: $A + \overline{A} = 1$, $A\overline{A} = 0$. Involution: $\overline{\overline{A}} = A$.
> - Commutative, associative and distributive laws hold for both + and ·.
> - Special distributive law: $A + BC = (A + B)(A + C)$.
> - Absorption: $A + AB = A$, $A(A + B) = A$, $A + \overline{A}B = A + B$.
> - Duality: swap + ↔ · and 0 ↔ 1 to get another true law.

## Common mistakes

> [!warning] Common mistake
> **Using ordinary algebra results.** In Boolean algebra $A + A = A$ (not 2A) and $A \cdot A = A$ (not $A^2$). There are no coefficients or powers.

> [!warning] Common mistake
> **Complementing variables when taking the dual.** Duality swaps only the operators and constants. The dual of $A + \overline{A} = 1$ is $A \cdot \overline{A} = 0$: the bar on A stays.

## Sources

- M. Morris Mano, *Digital Logic and Computer Design*, Prentice Hall, Ch. 2, Boolean algebra postulates and theorems (verify).
- Floyd, *Digital Fundamentals*, Pearson, Ch. 4, laws and rules of Boolean algebra (verify).
- University syllabus, Sem 2 Digital Electronics: BSc IT UITII-004 and BSc DS UDSII-005 (same units), Unit 2 (BOS 05/06/2026).
