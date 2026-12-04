---
id: physical-access-control
title: "Physical Access Control: Access Systems, Locks and Intrusion Detection"
subject: security-in-computing
unit: 4
type: theory
syllabus: [UITVI-001]
status: draft
sources:
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on physical security (verify)"
  - "Nina Godbole, Information Systems Security, chapter on physical and environmental security (verify)"
  - "ISO/IEC 27001:2022 Annex A, physical controls (A.7)"
---

## Why should you care?

Think about how you enter your college. There may be a gate with a guard, an ID card check, a staff room with a key, and a server room that only two people can open. Each of these decides **who** gets **where**, and **when**.

Now imagine the server room door is propped open with a chair because the air-conditioning is weak. Or the guard lets in anyone carrying a box. Or the CCTV has not recorded anything for three months. Each lapse cancels every control behind it.

Physical access control turns a building into layers, like the zones of trust in a network, and makes sure only the right people pass each layer, with a record when they do.

## In one line

Physical access control decides and enforces who may enter which physical areas, using access control systems, locks and barriers, and detects and records intrusions using alarms, sensors and surveillance.

## Diagram

```mermaid
flowchart LR
  accTitle: Layers of physical access control
  accDescr: A visitor passes through four layers. The perimeter has a fence, gate and guard. The building entrance has ID cards and turnstiles. The office floor has card readers. The server room has card plus PIN or biometric, a mantrap, CCTV and alarms.
  P[Perimeter: fence, gate, guard] --> B[Building: ID card, turnstile, reception]
  B --> F[Floor or office: card reader]
  F --> S[Server room: card + PIN/biometric, mantrap, CCTV, alarm]
```

## Analogy and real-life example

**Analogy: an airport again.** Anyone can reach the terminal road (perimeter). A ticket and ID get you into the terminal (building). A boarding pass and security check get you to the gate (floor). Only crew with special passes enter the cockpit (server room). Each layer is stricter, and cameras watch them all.

**Real example: bank branches.** A typical Indian bank branch has a guard at the entrance, CCTV inside and out, a strong room with a time-locked door and dual custody (two officers needed), and an alarm linked to a monitoring centre or police. Together they make theft difficult, detectable and recorded.

## Explained

### Q1. What is physical access control? ⭐

==Physical access control is the set of measures that allow only authorised people to enter specific physical areas, and record or detect any entry.==

It answers:

- ==**Who:**== identification of the person (card, PIN, biometric).
- ==**Where:**== which zones each person may enter.
- ==**When:**== allowed times (staff hours only).
- ==**Record:**== logs of every entry and exit.
- ==**Detect:**== alarms and cameras for unauthorised entry.

### Q2. What types of physical access control systems are used? ⭐

- ==**Guards and reception:**== check identity, register visitors, issue badges.
- ==**Proximity cards and smart cards:**== tapped on a reader to open doors; each card can be cancelled when lost.
- ==**PIN keypads:**== something you know; often combined with cards.
- ==**Biometric readers:**== fingerprint, face or iris; cannot be lent to others easily.
- ==**Turnstiles and mantraps:**== let only one person through at a time (Q5).
- ==**Visitor management:**== pre-registration, escorts and time-limited badges.

### Q3. What types of locks are used, and what are their weaknesses? ⭐

| Lock type | How it works | Weakness |
|---|---|---|
| ==Mechanical key lock== | A physical key turns the cylinder | Keys copied or lost; locks picked; no record of use |
| ==Combination lock== | A code opens it | Code shared or observed; must be changed when staff leave |
| ==Electronic (card or PIN) lock== | Controlled by an access control system | Needs power and backup; cards can be lent |
| ==Biometric lock== | Opens on a fingerprint or face | Costly; false rejections; privacy concerns |
| ==Smart lock== | Electronic lock managed over a network or phone | Network and software vulnerabilities |

==Electronic locks are preferred for sensitive rooms because access can be changed instantly and every entry is logged.==

### Q4. What is physical intrusion detection? ⭐

==Physical intrusion detection uses sensors and surveillance to detect unauthorised entry and alert security staff.==

- ==**Door and window contacts:**== alarm when opened.
- ==**Motion sensors (PIR):**== detect movement by body heat in empty rooms.
- ==**Glass-break detectors:**== detect the sound of breaking glass.
- ==**Vibration sensors:**== on walls, safes and fences.
- ==**CCTV:**== watches, records and deters (Q8).
- ==**Alarm monitoring:**== alerts go to guards, a monitoring centre or police.

### Q5. What is a mantrap? [2M]

==A mantrap is a small space with two interlocking doors, where the second door opens only after the first has closed and the person is authenticated.==

- ==**Prevents tailgating**== and lets only one person through at a time.
- Used at data centre and server room entrances.

### Q6. What is tailgating (piggybacking)? [2M]

==Tailgating is when an unauthorised person follows an authorised person through a secured door without using their own credentials.==

- Often succeeds through politeness ("let me hold the door for you").
- ==**Defences:**== mantraps and turnstiles, staff training to challenge strangers, CCTV.

### Q7. What is layered physical security?

==Layered physical security places several independent barriers between the outside world and the most valuable assets, with stronger controls at each inner layer.==

| Layer | Typical controls |
|---|---|
| ==Perimeter== | Fence, gate, guard, lighting, CCTV |
| ==Building== | Reception, ID cards, turnstiles, visitor badges |
| ==Floor / department== | Card readers, locked doors |
| ==Server room / vault== | Card + PIN or biometric, mantrap, CCTV, intrusion alarm, entry log |
| ==Equipment== | Locked racks, cable locks, encrypted disks |

### Q8. What is the role of CCTV in physical security? [2M]

- ==**Deter:**== visible cameras discourage intruders.
- ==**Detect:**== monitored live feeds spot problems as they happen.
- ==**Record:**== footage serves as evidence during investigations.

Cameras must be **recorded, kept for a set period and actually reviewed**, or they deter only until people realise no one is watching.

> [!beyond] Beyond the syllabus
> Modern physical access systems are networked devices themselves. Card readers, cameras and smart locks must be patched and segmented like any IT system, or they become a way into the network.

## Key points

> [!important] Key points
> - Physical access control: who may enter where and when, with records and detection.
> - Access systems: guards and reception, proximity/smart cards, PIN keypads, biometrics, turnstiles and mantraps, visitor management.
> - Locks: mechanical key, combination, electronic (card/PIN), biometric, smart; electronic locks allow instant changes and logs.
> - Intrusion detection: door/window contacts, PIR motion sensors, glass-break and vibration sensors, CCTV, alarm monitoring.
> - Mantrap: two interlocking doors; stops tailgating. Tailgating: following an authorised person in.
> - Layered physical security: perimeter → building → floor → server room → equipment.
> - CCTV: deter, detect, record; only useful if recorded and reviewed.

## Common mistakes

> [!warning] Common mistake
> Propping open secure doors for convenience. An open server room door defeats every lock, card reader and alarm on it.

> [!warning] Common mistake
> Installing CCTV that is never recorded or checked. It may deter for a while, but it gives no evidence and no detection.

## Sources

- Mark Rhodes-Ousley, *Information Security: The Complete Reference*, 2nd ed., McGraw-Hill, chapter on physical security (verify).
- Nina Godbole, *Information Systems Security*, Wiley India, chapter on physical and environmental security (verify).
- ISO/IEC 27001:2022, Annex A, physical controls (A.7).
