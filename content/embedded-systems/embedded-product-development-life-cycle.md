---
id: embedded-product-development-life-cycle
title: Embedded Product Development Life Cycle (EDLC)
subject: embedded-systems
unit: 4
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Shibu K V, Introduction to Embedded Systems, McGraw Hill, Ch. 15, Embedded Product Development Life Cycle (verify)"
  - "Raj Kamal, Embedded Systems: Architecture, Programming and Design, Tata McGraw Hill (verify)"
---

## Why should you care?

A company decides to build a low-cost blood-glucose meter. Two years later it is in pharmacies; five years later an improved model replaces it; ten years later the last units are recalled and recycled. Between the idea and the recycling bin lie dozens of decisions, hundreds of tests and thousands of rupees per day of engineering time.

Without a planned life cycle, teams build the wrong product, miss the launch date, or ship one that fails certification. The Embedded Product Development Life Cycle (EDLC) is the roadmap every serious product follows, and it ties together everything in this subject: requirements, hardware, firmware, testing and support.

## In one line

The Embedded Product Development Life Cycle (EDLC) is the structured sequence of phases an embedded product goes through, from the need and the concept, through analysis, design, development, integration and testing, to deployment, support, upgrades and finally retirement, so that the product is built on time, within budget and with the required quality.

## Diagram

```mermaid
flowchart LR
  accTitle: Phases of the embedded product development life cycle
  accDescr: The phases run in order: need, conceptualisation, analysis, design, development and implementation, integration and testing, deployment, support, upgrades, and retirement or disposal. Feedback from support and upgrades can start a new need for the next product version.
  N[Need] --> C[Conceptualisation] --> A[Analysis] --> D[Design]
  D --> I[Development and implementation] --> T[Integration and testing]
  T --> DP[Deployment] --> S[Support] --> U[Upgrades] --> R[Retirement / disposal]
  U -. new version .-> N
```

## Analogy and real-life example

### Analogy

Building a house. First the family needs a home (need), then an architect sketches ideas and checks the budget (concept), lists rooms and rules (analysis), draws the plans (design), builders construct it (development), inspectors check wiring and plumbing (integration and testing), the family moves in (deployment), repairs happen over the years (support), a floor is added later (upgrade), and one day it is demolished (retirement).

### Real system: a two-wheeler's digital speedometer

A two-wheeler maker sees that buyers want a digital speedometer with a fuel gauge and trip meter (need). Engineers estimate cost and feasibility (concept), write requirements such as "readable in sunlight, −10 to 70 °C" (analysis), choose the microcontroller and display (design), build boards and firmware (development), test them on a vibration rig and in the rain (testing), fit them on the production line (deployment), fix bugs through service centres (support), add Bluetooth in the next model (upgrade), and stop making spare parts after ten years (retirement).

## Explained

### Q1. What is EDLC? Why is it needed? ⭐

==EDLC is a methodology that defines the phases, activities and outputs of developing an embedded product, from the first idea to its retirement.==

- ==**Ensures the right product is built**==: requirements are written and agreed before design starts.
- ==**Controls cost and schedule**==: each phase has outputs and reviews, so problems are found early, when they are cheap to fix.
- ==**Improves quality**==: planned testing and documentation.
- ==**Manages the whole life**==: support, upgrades and safe disposal are planned too.

### Q2. Explain the phases of the EDLC. ⭐

1. ==**Need:**== a new product, an improvement or a fix is required (from customers, market or regulation).
2. ==**Conceptualisation:**== feasibility study, cost-benefit analysis and a rough plan.
3. ==**Analysis:**== detailed functional and non-functional requirements; the requirements document.
4. ==**Design:**== system architecture, hardware and firmware design; hardware-software partitioning.
5. ==**Development and implementation:**== build the circuit and PCB, write the firmware, test each part.
6. ==**Integration and testing:**== combine hardware and firmware; unit, integration, system and acceptance tests.
7. ==**Deployment, support, upgrades, retirement:**== release and install; fix field problems; add features; withdraw and dispose of the product safely.

### Q3. What are the objectives of EDLC? [2M]

- ==**Ensure high quality**== of the product.
- ==**Manage risk**== by finding problems early.
- ==**Improve productivity**== by clear roles, phases and reuse.
- ==**Meet time and cost targets**==, to reach the market on time.

### Q4. Explain the EDLC modelling approaches. ⭐

- ==**Linear (waterfall) model:**== phases run one after another; each must finish before the next starts. Simple, but changes late in the project are costly.
- ==**Iterative (incremental) model:**== the product is built in repeated cycles, each adding features; early versions can be tested.
- ==**Prototyping model:**== a quick working model is built to clarify requirements with the customer, then refined or rebuilt.
- ==**Spiral model:**== combines iterations with **risk analysis** in every loop; suits large, high-risk products.

### Q5. Why is the "retirement/disposal" phase part of EDLC? [2M]

- ==**Products become obsolete**==: parts go out of production, or new technology replaces them.
- ==**Customers need notice and support**== while they move to a new product.
- ==**Electronic waste must be disposed of safely**==, following e-waste rules (in India, the E-Waste (Management) Rules).

## Key points

> [!important] Key points
> - EDLC: structured phases from idea to retirement; ensures right product, quality, cost and time control.
> - Phases: need → conceptualisation → analysis → design → development and implementation → integration and testing → deployment → support → upgrades → retirement/disposal.
> - Objectives: quality, risk management, productivity, time-to-market.
> - Models: linear/waterfall, iterative/incremental, prototyping, spiral (risk-driven).
> - Retirement is planned: obsolescence, customer support, safe e-waste disposal.

## Common mistakes

> [!warning] Common mistake
> **Ending the life cycle at "testing" or "deployment".** For embedded products, support, upgrades and retirement are part of the life cycle; a product in the field may need firmware fixes for years.

> [!warning] Common mistake
> **Treating EDLC as a software-only process.** Embedded products develop hardware (circuits, PCB, enclosure) and firmware side by side, and integration of the two is a phase of its own.

## Sources

- Shibu K V, *Introduction to Embedded Systems*, McGraw Hill, Ch. 15, "Embedded Product Development Life Cycle (EDLC)": phases, objectives and modelling approaches (verify).
- Raj Kamal, *Embedded Systems: Architecture, Programming and Design*, Tata McGraw Hill, design and development process (verify).
