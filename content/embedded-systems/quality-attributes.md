---
id: quality-attributes
title: Quality Attributes of Embedded Systems
subject: embedded-systems
unit: 1
type: theory
syllabus: [UITIV-005, UDSIV-005]
lectures: 0.5
status: draft
sources:
  - "Shibu K V, Introduction to Embedded Systems, McGraw Hill, Ch. 3, quality attributes (verify)"
  - "Raj Kamal, Embedded Systems: Architecture, Programming and Design, Tata McGraw Hill, Ch. 1 (verify)"
---

## Hook

Two UPI soundboxes have the same features and the same price. Six months later shopkeepers love one and avoid the other: one announces every payment instantly and never hangs; the other lags, freezes and must be sent back for a fix. The features were equal; the **quality attributes** were not. They decide whether a working device is also a **good** device.

## Explained

### Q1. What are quality attributes? Explain operational and non-operational attributes. ⭐

==Quality attributes are the non-functional requirements of an embedded system: functional requirements say what it must do, quality attributes say how well it must do it.==

- ==**Operational attributes:**== judged while the system is running.
- ==**Response and throughput:**== how fast one event is handled (brake controller in milliseconds); how many are handled per unit time (scanner, 50 items a minute).
- ==**Reliability, maintainability:**== how long it works without failure (MTBF); how quickly it is repaired (MTTR).
- ==**Security and safety:**== protect data from unauthorised access (confidentiality, integrity, availability); never cause harm even when it fails (lift brakes lock).
- ==**Non-operational attributes:**== judged during design, production and later life.
- ==**Testability, evolvability, portability, time to market, cost:**== easy to test and debug; easy to upgrade; easy to move to another chip (C over assembly); quick to build (COTS helps); per-unit and total cost.

```mermaid
flowchart TB
  accTitle: Groups of quality attributes
  accDescr: Quality attributes divide into operational ones, response, throughput, reliability, maintainability, security and safety, and non-operational ones, testability, evolvability, portability, time to market and cost.
  Q["Quality attributes"] --> O["Operational: response, throughput, reliability, maintainability, security, safety"]
  Q --> N["Non-operational: testability, evolvability, portability, time to market, cost"]
```

**Everyday example:** a smart electricity meter must read correctly every second (response), run for ten years (reliability), take firmware fixes remotely (maintainability) and hide each home's usage (security).

### Q3. What is reliability? Explain MTBF, MTTR and availability. ⭐

==Reliability is how long a system works without failure; it is measured by MTBF, and together with MTTR it gives availability.==

- ==**MTBF (Mean Time Between Failures):**== average working time between two failures; higher is better.
- ==**MTTR (Mean Time To Repair):**== average time to repair and restart after a failure; lower is better.
- ==**MTTR also measures maintainability.**==
- ==**Availability:**== the share of time the system is working.
- ==**Raise availability**== by raising MTBF (better parts, watchdog timer) or cutting MTTR (remote updates, plug-in modules).

$$\text{Availability} = \frac{\text{MTBF}}{\text{MTBF} + \text{MTTR}} \times 100\%$$

**Worked example:** a traffic-signal controller has MTBF of 2,000 h and MTTR of 4 h. Availability = 2000 / (2000 + 4) × 100 = 2000 / 2004 × 100 ≈ **99.8%**.

```mermaid
flowchart LR
  accTitle: Working and repair cycle
  accDescr: A system works for MTBF hours on average, fails, is repaired in MTTR hours on average, and works again; availability is working time divided by total time.
  W["Working (MTBF)"] --> F["Failure"] --> R["Repair (MTTR)"] --> W
```

**Everyday example:** a bank's ATM network quotes about 99% uptime; the bank raises it by sending technicians fast (lower MTTR) and using reliable cash dispensers (higher MTBF).

## Quick quiz

### Q6. An embedded system has MTBF of 1,000 h and MTTR of 10 h. Find its availability.

> [!answer]- Answer
> Availability = MTBF / (MTBF + MTTR) × 100 = 1000 / (1000 + 10) × 100 = 1000 / 1010 × 100 ≈ **99.0%**. The system is available about 99% of the time.

## Summary

- Quality attributes = **how well** the system works; functional requirements = **what** it does.
- **Operational:** response, throughput, reliability, maintainability, security, safety.
- **Non-operational:** testability, evolvability, portability, time to prototype and market, cost.
- Availability = MTBF / (MTBF + MTTR) × 100%.
- **Mistake to avoid:** mixing up MTBF and MTTR. MTBF should be high (reliability); MTTR should be low (maintainability).
