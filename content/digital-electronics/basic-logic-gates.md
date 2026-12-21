---
id: basic-logic-gates
title: Basic Logic Gates (AND, OR, NOT)
subject: digital-electronics
unit: 2
type: theory
syllabus: [UITII-004, UDSII-005]
status: reviewed
sources:
  - "M. Morris Mano, Digital Logic and Computer Design, Ch. 2 (verify)"
  - "Floyd, Digital Fundamentals, Ch. 3 (verify)"
  - "Texas Instruments, SN74LS08, SN74LS32 and SN74LS04 datasheets"
---

## Why should you care?

A two-wheeler starts only if the **key is turned AND the brake is pressed**. A house alarm rings if the **front door OR the window** is opened. A street light turns on when it is **NOT daytime**.

Each of these is a tiny decision made from yes/no inputs. In a circuit, "yes" is 1 and "no" is 0, and the small building block that makes one such decision is called a **logic gate**.

Every processor, phone and calculator is made of billions of gates. The three in this lecture, **AND, OR and NOT**, are the basic ones: every other gate, and every digital circuit in this course, can be built from them.

## In one line

A logic gate is an electronic circuit that takes one or more binary inputs and produces one binary output according to a fixed logical rule; the three basic gates are AND (1 only if all inputs are 1), OR (1 if any input is 1) and NOT (inverts the input).

## Diagram

```mermaid
flowchart LR
  accTitle: The three basic gates and their rules
  accDescr: The AND gate gives 1 only when all inputs are 1. The OR gate gives 1 when any input is 1. The NOT gate has one input and gives its opposite.
  A1[A] --> AND["AND: Y = A·B, 1 only if all inputs are 1"]
  B1[B] --> AND
  A2[A] --> OR["OR: Y = A + B, 1 if any input is 1"]
  B2[B] --> OR
  A3[A] --> NOT["NOT: Y = A bar, gives the opposite"]
```

## Analogy and real-life example

### Analogy: switches and a bulb

- **AND = switches in series.** Two switches in a line with a bulb: current flows only if switch A **and** switch B are both on.
- **OR = switches in parallel.** Two switches side by side: either one alone lights the bulb.
- **NOT = a push-to-break switch.** The bulb is on when you are **not** pressing the button.

### Real system: a lift door and a fire alarm

- A lift moves only if **door closed AND weight within limit AND floor selected**: a 3-input AND.
- A building's fire panel sounds the siren if **smoke detector 1 OR smoke detector 2 OR a manual call point** is triggered: a 3-input OR.
- An automatic street light uses a light sensor and a NOT: light present (1) gives lamp off (0).

## Explained

### Q1. What is a logic gate? [2M]

==A logic gate is a digital circuit that produces one binary output from one or more binary inputs, following a logical rule.==

- ==**Inputs and output are 0 or 1:**== 0 is a low voltage (about 0 V), 1 is a high voltage (about 5 V or 3.3 V).
- ==**Its behaviour is shown by a truth table:**== every possible input combination and the output for each.
- ==**n inputs give $2^n$ rows**== in the truth table: 2 inputs, 4 rows; 3 inputs, 8 rows.
- ==**It is described by a Boolean expression,**== such as $Y = A \cdot B$.

### Q2. Explain the AND gate with its symbol, expression and truth table. ⭐

==The AND gate gives output 1 only when all its inputs are 1.==

- ==**Expression:**== $Y = A \cdot B$ (read "A AND B"; the dot is often dropped: $Y = AB$).
- ==**Symbol:**== a D-shaped body with a flat back; inputs on the flat side, output from the curved side.
- ==**Rule to remember:**== any 0 input forces the output to 0.
- ==**IC:**== 7408 (four 2-input AND gates).

| A | B | Y = A·B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### Q3. Explain the OR gate with its symbol, expression and truth table. ⭐

==The OR gate gives output 1 when at least one of its inputs is 1.==

- ==**Expression:**== $Y = A + B$ (read "A OR B"; the + is not addition).
- ==**Symbol:**== a curved, shield-like body with a pointed output end.
- ==**Rule to remember:**== any 1 input forces the output to 1.
- ==**IC:**== 7432 (four 2-input OR gates).

| A | B | Y = A + B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

Note: $1 + 1 = 1$ in Boolean OR, not 2.

### Q4. Explain the NOT gate with its symbol, expression and truth table. ⭐

==The NOT gate (inverter) has one input and gives the opposite value at the output.==

- ==**Expression:**== $Y = \overline{A}$ (read "A bar" or "NOT A"; also written $A'$).
- ==**Symbol:**== a triangle with a small circle (**bubble**) at the output. The bubble always means "invert".
- ==**Only one input,**== so the truth table has just two rows.
- ==**IC:**== 7404 (six NOT gates, a "hex inverter").

| A | Y = $\overline{A}$ |
|---|---|
| 0 | 1 |
| 1 | 0 |

### Q5. How do AND and OR gates work with three inputs? [2M]

==The same rule holds for any number of inputs:==

- ==**3-input AND:**== $Y = ABC$ is 1 only for A = B = C = 1 (1 row out of 8).
- ==**3-input OR:**== $Y = A + B + C$ is 0 only for A = B = C = 0 (1 row out of 8).

| A | B | C | ABC | A + B + C |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

### Q6. Compare AND, OR and NOT gates. [2M]

| Point | AND | OR | NOT |
|---|---|---|---|
| ==**Inputs**== | 2 or more | 2 or more | Exactly 1 |
| ==**Output is 1 when**== | All inputs are 1 | Any input is 1 | Input is 0 |
| ==**Expression**== | $A \cdot B$ | $A + B$ | $\overline{A}$ |
| ==**Like a switch circuit**== | Switches in series | Switches in parallel | Opposite of the switch |
| **IC** | 7408 | 7432 | 7404 |

### Q7. Find the output of $Y = \overline{A} \cdot B + C$ for all inputs. [2M]

==Work column by column: first $\overline{A}$, then $\overline{A}B$, then OR with C.==

| A | B | C | $\overline{A}$ | $\overline{A}B$ | Y |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 |
| 0 | 1 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 | 1 |
| 1 | 1 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | 0 | 0 | 1 |

Y is 1 when C = 1, or when A = 0 and B = 1.

> [!tip] Try it in a simulator
> 1. Open **circuitverse.org** and click **Launch Simulator** (sign in, free, only if you want to save).
> 2. From **Input**, drag two **Input** blocks; from **Gates**, drag an **AND** gate; from **Output**, drag an **Output** (or a Digital LED).
> 3. Drag wires from each input to the gate, and from the gate to the output.
> 4. Click the inputs to switch them between 0 and 1. The output changes to 1 only when both are 1.
> 5. Replace the AND gate with **OR** and **NOT** and check their truth tables the same way.

## Key points

> [!important] Key points
> - Logic gate: a circuit giving one binary output from binary inputs by a fixed rule.
> - n inputs give $2^n$ rows in a truth table.
> - AND: $Y = AB$; output 1 only when all inputs are 1. IC 7408.
> - OR: $Y = A + B$; output 1 when any input is 1. IC 7432.
> - NOT: $Y = \overline{A}$; one input, inverts it. IC 7404. The bubble means invert.
> - AND is like switches in series; OR like switches in parallel.
> - In Boolean OR, $1 + 1 = 1$.

## Common mistakes

> [!warning] Common mistake
> **Treating + as addition.** In Boolean algebra $1 + 1 = 1$ (OR), not 2 and not 10.

> [!warning] Common mistake
> **Missing rows in a truth table.** Always write all $2^n$ combinations in binary counting order (000, 001, 010 … 111), so none is skipped.

> [!warning] Common mistake
> **Giving a NOT gate two inputs.** NOT always has exactly one input.

## Sources

- M. Morris Mano, *Digital Logic and Computer Design*, Prentice Hall, Ch. 2, digital logic gates (verify).
- Floyd, *Digital Fundamentals*, Pearson, Ch. 3, logic gates (verify).
- Texas Instruments, *SN74LS08*, *SN74LS32* and *SN74LS04* datasheets.
- University syllabus, Sem 2 Digital Electronics: BSc IT UITII-004 and BSc DS UDSII-005 (same units), Unit 2 (BOS 05/06/2026).
