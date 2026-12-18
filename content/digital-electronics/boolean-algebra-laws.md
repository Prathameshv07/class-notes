---
id: boolean-algebra-laws
title: Boolean Algebra Laws
subject: digital-electronics
unit: 2
type: theory
syllabus: [UITII-004, UDSII-005]
lectures: 0.5
status: draft
sources:
  - "M. Morris Mano, Digital Logic and Computer Design, Ch. 2, Boolean algebra postulates and theorems (verify)"
  - "Floyd, Digital Fundamentals, Ch. 4, laws and rules of Boolean algebra (verify)"
---

## Hook

On a shopping app you set two filters: "phones under ₹15,000" AND "phones under ₹15,000 OR with 5G". The result is just "phones under ₹15,000": the second filter added nothing. You simplified a logic expression in your head. **Boolean algebra** gives the rules for doing this on paper, so a 12-gate circuit can be proved equal to a 3-gate one before anything is built.

## Explained

### Q1. State the basic laws of Boolean algebra. ⭐

==Boolean algebra is the algebra of variables that are only 0 or 1, with the operations AND (·), OR (+) and NOT (‾); its laws rewrite an expression without changing its truth table.==

| Law | OR form | AND form |
|---|---|---|
| Identity | $A + 0 = A$ | $A \cdot 1 = A$ |
| Null (annulment) | $A + 1 = 1$ | $A \cdot 0 = 0$ |
| Idempotent | $A + A = A$ | $A \cdot A = A$ |
| Complement | $A + \overline{A} = 1$ | $A \cdot \overline{A} = 0$ |
| Involution | $\overline{\overline{A}} = A$ | |
| Commutative | $A + B = B + A$ | $AB = BA$ |
| Associative | $(A + B) + C = A + (B + C)$ | $(AB)C = A(BC)$ |
| Distributive | $A + BC = (A + B)(A + C)$ | $A(B + C) = AB + AC$ |

- ==**Identity and null:**== OR with 0 or AND with 1 changes nothing; OR with 1 gives 1, AND with 0 gives 0.
- ==**Idempotent:**== repeating a variable changes nothing ($A + A = A$, not 2A).
- ==**Complement:**== a variable OR its complement is 1; AND is 0.
- ==**Involution:**== two NOTs cancel.
- ==**Special distributive law:**== $A + BC = (A + B)(A + C)$ has no match in ordinary algebra.
- ==**Duality:**== swap + with · and 0 with 1, and every law stays true; that is why each law has two forms.

```mermaid
flowchart LR
  accTitle: Duality pairs the two forms of each law
  accDescr: Swapping OR with AND and 0 with 1 turns each law into its partner, for example A plus 0 equals A becomes A times 1 equals A.
  O["OR form: A + 0 = A"] -->|"swap + ↔ · and 0 ↔ 1"| D["AND form: A · 1 = A"]
  O2["A + BC = (A + B)(A + C)"] -->|"dual"| D2["A(B + C) = AB + AC"]
```

**Everyday example:** a hostel gate rule "students may leave if they have a pass, OR have a pass" is just "have a pass" (idempotent: $A + A = A$).

### Q2. State and prove the absorption laws. Prove $A + BC = (A + B)(A + C)$. ⭐

==Absorption laws remove a term that is already covered by another term in the expression.==

| Law | Statement | Proof |
|---|---|---|
| Absorption 1 | $A + AB = A$ | $A(1 + B) = A \cdot 1 = A$ |
| Absorption 2 | $A(A + B) = A$ | $AA + AB = A + AB = A$ |
| Absorption 3 | $A + \overline{A}B = A + B$ | $(A + \overline{A})(A + B) = 1 \cdot (A + B)$ |
| Absorption 4 | $A(\overline{A} + B) = AB$ | $A\overline{A} + AB = 0 + AB$ |

**Prove $A + BC = (A + B)(A + C)$** (start from the right side):
1. ==**Multiply out:**== $AA + AC + AB + BC$
2. ==**Idempotent ($AA = A$):**== $A + AC + AB + BC$
3. ==**Factor out A:**== $A(1 + C + B) + BC$
4. ==**Null ($1 + \ldots = 1$):**== $A \cdot 1 + BC$
5. ==**Identity:**== $A + BC$. Proved.

```mermaid
flowchart LR
  accTitle: Absorption removes a covered term
  accDescr: In A plus A B, every case where A B is 1 already has A equal to 1, so the A B term adds nothing and the expression is just A.
  E["A + AB"] -->|"AB is 1 only when A is 1"| R["A"]
  E2["A(A + B)"] -->|"dual"| R
```

**Everyday example:** "phones under ₹15,000" (A) AND "under ₹15,000 OR 5G" (A + B) gives just A: absorption 2, $A(A + B) = A$.

## Quick quiz

### Q3. Prove $A + \overline{A}B = A + B$ using a truth table.

> [!answer]- Answer
> | A | B | $\overline{A}B$ | $A + \overline{A}B$ | $A + B$ |
> |---|---|---|---|---|
> | 0 | 0 | 0 | 0 | 0 |
> | 0 | 1 | 1 | 1 | 1 |
> | 1 | 0 | 0 | 1 | 1 |
> | 1 | 1 | 0 | 1 | 1 |
>
> The last two columns match in every row, so the identity is true.

## Summary

- Identity $A + 0 = A$, $A \cdot 1 = A$; null $A + 1 = 1$, $A \cdot 0 = 0$.
- Idempotent $A + A = A$; complement $A + \overline{A} = 1$, $A\overline{A} = 0$; involution $\overline{\overline{A}} = A$.
- Special distributive $A + BC = (A + B)(A + C)$; absorption $A + AB = A$, $A + \overline{A}B = A + B$.
- Duality: swap + ↔ · and 0 ↔ 1 to get the partner law.
- **Mistake to avoid:** using ordinary algebra. $A + A = A$ (not 2A) and $A \cdot A = A$ (not $A^2$).
