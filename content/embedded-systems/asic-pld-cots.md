---
id: asic-pld-cots
title: ASICs, Programmable Logic Devices and COTS Components
subject: embedded-systems
unit: 1
type: theory
syllabus: [UITIV-005, UDSIV-005]
lectures: 0.5
status: draft
sources:
  - "Shibu K V, Introduction to Embedded Systems, McGraw Hill, Ch. 2, ASICs, PLDs and COTS (verify)"
  - "Frank Vahid and Tony Givargis, Embedded System Design, Wiley India, Ch. 1, IC technologies (verify)"
---

## Hook

Think of a ₹1,500 fitness band. Its first prototype was built in weeks from **ready-made modules** bought online: a Bluetooth module and a heart-rate sensor board (**COTS**). Its custom logic was tested on a **reprogrammable chip** that could be rewired again and again (an **FPGA**, a kind of PLD). Once the design was final and lakhs of bands were to be sold, the company had **one chip made only for this band** (an **ASIC**): tiny, low-power and cheap per piece. Three ways to get the hardware, chosen by stage and volume.

## Explained

### Q1. What is an ASIC? State its advantages and disadvantages. ⭐

==An ASIC (Application-Specific Integrated Circuit) is a chip designed and manufactured for one particular application.==

- ==**Only what the application needs:**== no unused circuits on the chip.
- ==**Advantages:**== smallest size, lowest power, highest speed.
- ==**Very cheap per chip**== when made in lakhs or crores.
- ==**Disadvantage, high NRE cost:**== the one-time design cost (non-recurring engineering) runs into crores, and design takes months.
- ==**Cannot be changed**== after manufacture: a design bug means a new chip.
- ==**ASSP:**== an application-specific chip sold to many companies (e.g. a standard Ethernet controller).

```mermaid
flowchart LR
  accTitle: When an ASIC pays off
  accDescr: An ASIC has a high one-time design cost but a very low cost per chip, so it pays off only at very large volumes. At small volumes a microcontroller or FPGA is cheaper overall.
  D["Design once: high NRE (crores)"] --> M["Mass production"]
  M --> C["Very low cost per chip"]
  C --> V{"Volume?"}
  V -- "lakhs to crores" --> A["ASIC pays off"]
  V -- "hundreds to thousands" --> F["Use a microcontroller or FPGA"]
```

**Everyday example:** the chip in a quartz wall clock or a fitness band is an ASIC: crores of identical units, each costing only a few rupees.

### Q3. What is a programmable logic device (PLD)? Explain its types. ⭐

==A PLD is a chip whose internal logic circuits are configured by the user after manufacture to form custom hardware.==

- ==**Wired, not programmed:**== a microcontroller runs instructions one at a time; a PLD is configured into circuits, so many operations happen in parallel.
- ==**SPLD (simple PLD):**== PAL, PLA, GAL: small logic, a few gates.
- ==**CPLD (complex PLD):**== several SPLD blocks on one chip; keeps its configuration when power is off.
- ==**FPGA (field-programmable gate array):**== thousands to millions of logic blocks; very flexible; reloads its configuration at power-on.
- ==**Uses:**== prototyping ASICs, high-speed signal processing (radar, 5G, medical imaging), low-volume custom hardware.
- ==**Versus ASIC:**== no big design cost and can be changed (even in the field), but costs more per unit and uses more power.

```mermaid
flowchart TB
  accTitle: Types of programmable logic devices
  accDescr: PLDs divide into simple PLDs such as PAL, PLA and GAL, complex PLDs, and FPGAs, from smallest to largest.
  P["PLD"] --> S["SPLD: PAL, PLA, GAL (small)"]
  P --> C["CPLD (medium, keeps configuration)"]
  P --> F["FPGA (large, very flexible)"]
```

**Everyday example:** mobile-network base stations use FPGAs, so the operator can update the radio hardware's behaviour for a new standard by loading a new configuration instead of replacing the board.

## Quick quiz

### Q5. What are COTS components? Give two examples and one advantage and one disadvantage.

> [!answer]- Answer
> **COTS (Commercial Off-The-Shelf)** components are ready-made hardware or software parts bought and used directly in a product. Examples: a GSM/4G module, an ESP8266 Wi-Fi module, a GPS module, an RTOS. Advantage: fast, low-cost, already-tested development. Disadvantage: dependence on the vendor; the part may be discontinued.

## Summary

- **ASIC:** chip made for one application; small, fast, low power, cheap per unit at high volume; high NRE; cannot be changed.
- **PLD:** user-configurable hardware logic; types SPLD (PAL, PLA, GAL), CPLD, FPGA.
- **COTS:** ready-made parts (GSM, Wi-Fi, GPS modules, RTOS) for fast development.
- Choose ASIC for huge fixed volumes, FPGA for prototypes or changing designs, COTS to build quickly.
- **Mistake to avoid:** "an FPGA runs a program like a microcontroller". It is configured into circuits that work in parallel.
