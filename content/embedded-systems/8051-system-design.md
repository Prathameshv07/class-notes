---
id: 8051-system-design
title: Designing Embedded Systems with the 8051
subject: embedded-systems
unit: 4
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 1, choosing a microcontroller (verify)"
  - "Raj Kamal, Embedded Systems: Architecture, Programming and Design, Tata McGraw Hill (verify)"
  - "Frank Vahid and Tony Givargis, Embedded System Design, Wiley, Ch. 1 (verify)"
---

## Why should you care?

A startup in Pune wants to build a smart water-level controller: it reads a float sensor, runs a pump through a relay, shows the level on four LEDs and sounds a buzzer when the tank is dry. They will sell 20,000 units a year at a price farmers can afford.

Should they use an AT89C51, an AT89S52, an ARM chip or an Arduino board? How will they connect the sensor, relay and buzzer, and how will they know the parts work together? Choosing the controller and planning the design is the first engineering decision in every embedded product, and a wrong choice is expensive to undo after thousands of boards are made.

## In one line

Designing an embedded system with the 8051 means choosing a suitable family member against the product's computing needs, cost and tool support, planning the hardware and software around the design constraints (power, size, timing, reliability, cost), and integrating and testing the hardware and firmware together as one working system.

## Diagram

```mermaid
flowchart LR
  accTitle: Steps in designing an 8051-based system
  accDescr: The design starts from the requirements, then the microcontroller is selected, then hardware and software are designed in parallel, then they are integrated and tested, and finally the product is released.
  R[Requirements] --> S[Select microcontroller]
  S --> H[Hardware design: circuit, PCB]
  S --> W[Software design: firmware]
  H --> I[System integration and testing]
  W --> I
  I --> P[Product]
```

## Analogy and real-life example

### Analogy

Choosing a vehicle for a business. A courier in a crowded city needs a scooter, a vegetable vendor needs a three-wheeler, a transporter needs a truck. Nobody buys the biggest truck "to be safe": it costs more, uses more fuel and does not fit the lanes. A microcontroller is chosen the same way: big enough for the job, no bigger.

### Real system: the water-level controller

Needs: about 10 I/O pins, one timer, a 2 KB program, low cost. An AT89C51 (4 KB flash, 32 I/O, 2 timers) easily fits; the AT89S52 adds a watchdog and in-system programming for a few rupees more, which matters for a pump left unattended. An ARM chip would work but costs more and needs more complex tools. The team picks the AT89S52, designs the relay and sensor circuits, writes the firmware in Keil, and tests the pump, sensor and buzzer together on the bench before production.

## Explained

### Q1. What criteria are used to select a microcontroller? ⭐

==A microcontroller is selected by how well it meets the product's computing needs, the availability of development tools, and the availability and cost of the chip.==

- ==**Speed:**== fast enough for the work (8051 at 11.0592 MHz, or a faster variant).
- ==**Memory:**== enough ROM/flash for the program and RAM for the data, with room to grow.
- ==**I/O and peripherals:**== number of pins, timers, serial ports, ADC, PWM, interrupts.
- ==**Power and package:**== battery life, 40-pin DIP for kits or small surface-mount packages for products.
- ==**Tools:**== compiler, simulator, debugger and programmer available and affordable.
- ==**Cost and availability:**== price per unit in the planned quantity, from more than one reliable supplier.

### Q2. Why is the 8051 a good choice for many small products? [2M]

- ==**Low cost and many sources**==: Microchip, NXP, Silicon Labs and others make compatible chips.
- ==**Mature tools**==: Keil C51, SDCC, Proteus and cheap programmers.
- ==**Enough for simple control**==: 32 I/O pins, two timers and a UART suit appliances, meters and controllers.

### Q3. What are the main design considerations for an embedded system? ⭐

- ==**Functionality:**== what the system must do, written as clear requirements.
- ==**Timing:**== which actions have deadlines (for example a pump must stop within 1 s of "tank full").
- ==**Power:**== mains or battery; use low-power modes (8051 Idle and Power Down) if on battery.
- ==**Cost:**== part cost × quantity; every extra chip matters at 20,000 units.
- ==**Size and environment:**== board size, heat, dust, water, vibration, electrical noise.
- ==**Reliability and safety:**== watchdog, brown-out reset, safe state on failure.
- ==**Upgradability:**== flash and in-system programming so the firmware can be updated.

### Q4. What is system integration? Explain its steps. ⭐

==System integration is joining the separately built hardware and software into one system and checking that they work together.==

1. ==**Test the hardware alone**==: power supply, crystal, reset, each port with a simple test program.
2. ==**Test the software alone**==: in a simulator (Keil, Proteus), with simulated inputs.
3. ==**Integrate step by step**==: add one peripheral at a time (LEDs, then sensor, then relay).
4. ==**Test the whole system**==: normal cases, limits and faults (sensor disconnected, power dip).
5. ==**Fix and repeat**== until all requirements pass.

### Q5. Why is the hardware and software designed together (co-design)? [2M]

- ==**Some functions can be done in either**==: a delay by a timer (hardware) or a loop (software); debounce by a capacitor or by code.
- ==**Deciding early saves cost**==: moving a function to software can remove a chip; moving it to hardware can save CPU time.
- ==**Interfaces must match**==: pin assignments, voltage levels and timing are agreed before the PCB is made.

## Key points

> [!important] Key points
> - Selection criteria: speed, memory, I/O and peripherals, power, package, tools, cost per unit, availability from several suppliers.
> - Choose "big enough, no bigger"; leave room for growth.
> - Design considerations: functionality, timing, power, cost, size and environment, reliability and safety, upgradability.
> - Integration: test hardware alone → software alone (simulator) → add one peripheral at a time → test whole system → fix and repeat.
> - Hardware-software co-design decides which functions go where.

## Common mistakes

> [!warning] Common mistake
> **Choosing the most powerful chip available.** A 32-bit processor for a water-level controller wastes money on every unit and makes the design and tools harder. Match the chip to the job.

> [!warning] Common mistake
> **Connecting everything and testing only at the end.** When the whole system fails, nobody knows which part is wrong. Integrate and test one part at a time.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 1, "Criteria for choosing a microcontroller" (verify).
- Raj Kamal, *Embedded Systems: Architecture, Programming and Design*, Tata McGraw Hill, design process and system integration (verify).
- Frank Vahid and Tony Givargis, *Embedded System Design: A Unified Hardware/Software Introduction*, Wiley, Ch. 1 (design challenges and metrics) (verify).
