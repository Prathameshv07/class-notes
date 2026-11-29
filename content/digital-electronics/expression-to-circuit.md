---
id: expression-to-circuit
title: From Boolean Expression to Logic Circuit
subject: digital-electronics
unit: 2
type: theory
syllabus: [UITII-004, UDSII-005]
status: draft
sources:
  - "M. Morris Mano, Digital Logic and Computer Design, Ch. 2 and 3 (verify)"
  - "Floyd, Digital Fundamentals, Ch. 4 and 5 (verify)"
---

## Why should you care?

A college talent show has three judges. A contestant goes through if **at least two** judges press "yes". Can you build the box that lights the green bulb?

This lecture puts the whole unit together. You will go from a **word problem** to a **truth table**, then to a **Boolean expression**, **simplify** it with the laws, and **draw the circuit** with gates. You will also go backwards: read an unknown circuit and find what it does. Finally, you will convert any circuit to use **only NAND gates**, the way real chips are built.

These are exactly the skills Unit 3 needs, where every adder, multiplexer and decoder is designed this way.

## In one line

A logic circuit is drawn from a Boolean expression by giving each NOT, AND and OR operation its own gate in the order the expression is evaluated, and simplifying the expression first gives an equivalent circuit with fewer gates.

## Explained

### Q1. How do you draw a logic circuit from a Boolean expression? ⭐

==Follow the order of evaluation: NOT first, then AND, then OR.==

1. ==**Write the inputs**== (A, B, C …) on the left.
2. ==**Add a NOT gate**== for every complemented variable ($\overline{A}$, $\overline{B}$ …).
3. ==**Add one AND gate per product term;**== its inputs are that term's literals.
4. ==**Add one OR gate**== whose inputs are the outputs of all the AND gates.
5. ==**Label each gate's output**== with its sub-expression.
6. ==**Count the gates**== and, if you can, simplify first to reduce them.

### Q2. Draw the logic circuit for $Y = A\overline{B} + BC$. [2M]

| Gate | Inputs | Output |
|---|---|---|
| G1: NOT | B | $\overline{B}$ |
| G2: AND | A, $\overline{B}$ | $A\overline{B}$ |
| G3: AND | B, C | $BC$ |
| G4: OR | G2, G3 | $Y = A\overline{B} + BC$ |

==Total: 1 NOT, 2 AND, 1 OR = 4 gates.== Draw inputs on the left, the NOT on B, the two ANDs in the middle and the OR on the right.

### Q3. How do you find the Boolean expression of a given circuit? ⭐

==Work from inputs to output, writing the expression at each gate's output.==

**Example circuit:** G1 = NAND(A, B); G2 = OR(G1, C); Y = AND(A, G2).

| Gate | Output expression |
|---|---|
| G1 | $\overline{AB}$ |
| G2 | $\overline{AB} + C$ |
| Y | $A(\overline{AB} + C)$ |

**Simplify:**
- $A(\overline{A} + \overline{B} + C)$ (De Morgan)
- $A\overline{A} + A\overline{B} + AC$ (distributive)
- $A\overline{B} + AC$ (complement: $A\overline{A} = 0$)

So the circuit gives 1 when A = 1 and either B = 0 or C = 1.

### Q4. Simplify $Y = ABC + AB\overline{C} + \overline{A}BC$ and compare the circuits before and after. ⭐

**Simplify:**
- $AB(C + \overline{C}) + \overline{A}BC = AB + \overline{A}BC$
- $B(A + \overline{A}C) = B(A + C)$ (absorption)

| Circuit | Gates needed |
|---|---|
| ==**Before:**== $ABC + AB\overline{C} + \overline{A}BC$ | 2 NOT, 3 three-input AND, 1 three-input OR = **6 gates** |
| ==**After:**== $B(A + C)$ | 1 two-input OR, 1 two-input AND = **2 gates** |

==Same truth table, one-third of the gates.== Fewer gates also means fewer gate levels, so the output settles faster.

### Q5. What are SOP and POS forms? [2M]

| Form | Meaning | Example | Two-level circuit |
|---|---|---|---|
| ==**SOP (sum of products)**== | Product (AND) terms joined by OR | $AB + \overline{A}C$ | AND gates feeding one OR |
| ==**POS (product of sums)**== | Sum (OR) terms joined by AND | $(A + B)(\overline{A} + C)$ | OR gates feeding one AND |

==SOP comes straight from a truth table:== one AND term for each row where the output is 1 (as for XOR in an earlier lecture).

### Q6. How do you convert an AND-OR (SOP) circuit into a NAND-only circuit? ⭐

==Replace every AND gate and the final OR gate with NAND gates. The circuit still works because of double inversion and De Morgan's theorem.==

**Example:** $Y = AB + CD$

| Step | Expression | Law |
|---|---|---|
| 1 | $AB + CD$ | Given |
| 2 | $\overline{\overline{AB + CD}}$ | Involution (double bar) |
| 3 | $\overline{\overline{AB} \cdot \overline{CD}}$ | De Morgan on the inner bar |

So: ==NAND(A, B) and NAND(C, D) feed a third NAND.== **3 NAND gates**, the same count as 2 AND + 1 OR, but only one IC type (7400). A single literal entering the OR level needs a NAND used as NOT.

### Q7. How do you convert a POS circuit into a NOR-only circuit? [2M]

==Replace every OR gate and the final AND gate with NOR gates== (the dual of Q6).

**Example:** $Y = (A + B)(C + D) = \overline{\overline{(A + B)(C + D)}} = \overline{\overline{A + B} + \overline{C + D}}$

So NOR(A, B) and NOR(C, D) feed a third NOR: **3 NOR gates** (IC 7402).

### Q8. Design a circuit for three judges where a contestant passes if at least two judges say yes.

**Step 1: truth table** (A, B, C = judges; 1 = yes)

| A B C | Y | A B C | Y |
|---|---|---|---|
| 000 | 0 | 100 | 0 |
| 001 | 0 | 101 | 1 |
| 010 | 0 | 110 | 1 |
| 011 | 1 | 111 | 1 |

**Step 2: SOP from the 1 rows:** $Y = \overline{A}BC + A\overline{B}C + AB\overline{C} + ABC$

**Step 3: simplify** (repeat ABC three times, as in the simplification lecture): $Y = AB + BC + AC$

**Step 4: circuit:** three 2-input AND gates (AB, BC, AC) feeding one 3-input OR gate.

> [!tip] Try it in a simulator
> 1. In **CircuitVerse** (circuitverse.org → Launch Simulator), place three **Input** blocks (judges A, B, C) and one **Output**.
> 2. Add three **AND** gates for AB, BC and AC, and one **OR** gate with three inputs (select the gate and set its input count in the properties panel).
> 3. Wire them as in Q8 and click the inputs through all 8 combinations. The output lights for 011, 101, 110 and 111 only.
> 4. Bonus: CircuitVerse can build a circuit from a truth table for you (look for **Combinational Analysis** in the menus). Enter the table from Q8 and compare its circuit with yours.

## Analogy and real-life example

### Analogy: a recipe card

An expression is a recipe: "chop the onions (NOT), mix each group of ingredients (AND), then combine all the bowls (OR)". The circuit is the kitchen laid out in that order. Simplifying the recipe first ("you don't need to chop the onions twice") means fewer bowls and less washing up.

### Real system: safety voting in trains and aircraft

Critical systems often use **three** sensors or computers and act on the **majority** (two-out-of-three voting), so one faulty unit cannot cause a wrong decision. The voting logic is exactly $AB + BC + AC$ from Q8. Railway signalling and aircraft flight-control computers use this idea, called triple modular redundancy.

## Diagram

```mermaid
flowchart LR
  accTitle: Majority circuit for three judges
  accDescr: Inputs A, B and C feed three AND gates producing AB, BC and AC. The three AND outputs feed one OR gate, whose output Y is 1 when at least two judges say yes.
  A[A] --> G1["AND: AB"]
  B[B] --> G1
  B --> G2["AND: BC"]
  C[C] --> G2
  A --> G3["AND: AC"]
  C --> G3
  G1 --> OR["OR"]
  G2 --> OR
  G3 --> OR
  OR --> Y["Y = AB + BC + AC"]
```

## Key points

> [!important] Key points
> - Expression to circuit: NOT gates for complements, one AND per product term, one OR to combine.
> - Circuit to expression: label each gate's output from inputs to output, then simplify.
> - Simplify before drawing: same truth table, fewer gates, faster and cheaper.
> - SOP = AND terms ORed together (AND-OR circuit); POS = OR terms ANDed together (OR-AND circuit).
> - SOP (AND-OR) converts directly to NAND-NAND; POS (OR-AND) converts directly to NOR-NOR.
> - Design steps: word problem → truth table → SOP → simplify → circuit.
> - Majority of three: $Y = AB + BC + AC$.

## Common mistakes

> [!warning] Common mistake
> **Drawing a separate NOT gate for every appearance of a variable.** One NOT gate for $\overline{A}$ can feed every AND gate that needs $\overline{A}$.

> [!warning] Common mistake
> **Converting to NAND-only but forgetting single literals.** In $Y = AB + C$, the lone C goes to the output NAND through an extra NAND used as NOT; otherwise the circuit gives the wrong output.

## Sources

- M. Morris Mano, *Digital Logic and Computer Design*, Prentice Hall, Ch. 2–3, implementation and NAND/NOR circuits (verify).
- Floyd, *Digital Fundamentals*, Pearson, Ch. 4–5, Boolean analysis of logic circuits and universal gates (verify).
- University syllabus, Sem 2 Digital Electronics: BSc IT UITII-004 and BSc DS UDSII-005 (same units), Unit 2 (BOS 05/06/2026).
