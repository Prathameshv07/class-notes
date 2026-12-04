---
id: physical-security-basics
title: "Physical Security: Asset Classification, Vulnerability Assessment and Site Selection"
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

A company can have the best firewall, encryption and passwords, and still lose everything because:

- a delivery person walks into the server room behind an employee and leaves with a backup disk,
- the server room is in the basement and floods during the monsoon,
- an old laptop with customer data is thrown out with office scrap.

Physical security is the oldest layer of the onion ([[defense-models]]), and the one IT people most often forget. If someone can touch a computer, they can usually own it: boot it from a USB drive, pull out its disk, or simply carry it away.

This lecture covers how to decide what needs protecting, how to find physical weaknesses, and how to choose a safe site in the first place.

## In one line

Physical security protects people, equipment and information from physical threats such as theft, intrusion, fire, flood and power failure, starting with classifying assets, assessing physical vulnerabilities and choosing a secure site.

## Diagram

```flow
list-checks: Identify and classify assets -> search: Assess physical vulnerabilities -> map-pin: Choose and secure the site -> lock: Apply access controls -> eye: Monitor and review
```

## Analogy and real-life example

**Analogy: a jewellery shop.** The owner first decides what is most valuable (diamonds in the safe, silver on display). Then she walks around looking for weak points: a back door with a cheap lock, a window without grills. When opening a new branch, she avoids a lonely street with no lighting and a building prone to flooding. Information assets need the same thinking.

**Real example: monsoon flooding.** Data centres and server rooms in flood-prone parts of Mumbai and Chennai have been hit during heavy rains. Organisations that put their servers on upper floors, with backup sites in another city, kept running; those with basement server rooms lost equipment and days of service.

## Explained

### Q1. Why is physical security important for information security? ⭐

==Physical security is important because anyone with physical access to a system can usually bypass its technical controls.==

- ==**Theft:**== laptops, disks, backup tapes and phones carry data out of the building.
- ==**Direct access:**== booting from USB, resetting passwords, installing keyloggers.
- ==**Damage and disasters:**== fire, flood, power surges destroy equipment and data.
- ==**Availability:**== a cut cable or power failure stops services as surely as a DDoS attack.
- ==**People's safety**== is part of physical security too.

### Q2. What is asset classification? ⭐

==Asset classification identifies an organisation's assets, assigns each a value and owner, and places it in a category that decides how strongly it must be protected.==

1. ==**Identify assets:**== hardware, software, data, documents, facilities, people.
2. ==**Assign an owner**== responsible for each asset.
3. ==**Value the asset:**== impact on confidentiality, integrity and availability if lost or exposed.
4. ==**Classify:**== for example Public, Internal, Confidential, Restricted.
5. ==**Label and protect**== according to the class; review regularly.

**Example:** the exam question paper server is **Restricted** and sits in a locked room; the college brochure is **Public**.

### Q3. What is a physical vulnerability assessment? ⭐

==A physical vulnerability assessment examines a site to find weaknesses that could let physical threats harm people, equipment or information.==

- ==**Walk-through inspection:**== doors, windows, locks, ceilings, cable routes, server room.
- ==**Check access control:**== who can enter where; are visitor and tailgating controls working?
- ==**Check environmental protection:**== fire detection and suppression, flood risk, air-conditioning, power backup.
- ==**Review surveillance:**== CCTV coverage and recording, lighting, guard patrols.
- ==**Test:**== try to enter restricted areas (with permission) to see if staff challenge you.
- ==**Report and rank risks,**== then fix the most serious first ([[risk-analysis]]).

### Q4. What factors are considered in secure site selection? ⭐

- ==**Natural disaster risk:**== flood zones, earthquake zones, cyclone-prone coasts.
- ==**Crime rate and neighbourhood:**== risk of theft, vandalism or unrest.
- ==**Utilities:**== reliable power from more than one source, water, telecom links from different providers.
- ==**Access for emergency services:**== distance to fire station, police and hospital.
- ==**Visibility:**== a low-profile building draws less attention than one labelled "Data Centre".
- ==**Distance from the primary site**== for backup sites, so one disaster cannot hit both.

### Q5. What are the categories of physical threats?

| Category | Examples |
|---|---|
| ==Natural== | Flood, earthquake, cyclone, lightning |
| ==Environmental / technical== | Fire, power failure or surge, overheating, water leaks |
| ==Human, intentional== | Theft, burglary, sabotage, vandalism, tailgating intruders |
| ==Human, accidental== | Spilled coffee, wrong cable unplugged, accidental fire |

### Q6. What environmental controls protect a server room? [2M]

- ==**Fire detection and suppression:**== smoke detectors; gas-based suppression that does not damage electronics.
- ==**Power protection:**== UPS, generator, surge protection.
- ==**Climate control:**== air-conditioning and humidity control; temperature alarms.
- ==**Water protection:**== raised floors, leak detectors, no water pipes overhead.

### Q7. What is the difference between asset classification and asset valuation? [2M]

- ==**Asset valuation**== estimates how much an asset is worth or how much harm its loss would cause.
- ==**Asset classification**== uses that value to place the asset in a protection category (Public, Internal, Confidential, Restricted).
- Valuation comes first; classification decides the controls.

> [!beyond] Beyond the syllabus
> **CPTED** (Crime Prevention Through Environmental Design) uses lighting, landscaping and building layout to make intruders feel watched, for example clear sightlines to entrances and no hiding places near doors.

## Key points

> [!important] Key points
> - Physical access usually defeats technical controls; physical security protects against theft, direct access, disasters, outages, and protects people.
> - Asset classification: identify → assign owner → value (C, I, A impact) → classify (Public, Internal, Confidential, Restricted) → label and protect.
> - Physical vulnerability assessment: walk-through, access control checks, environmental protection, surveillance, testing, ranked report.
> - Site selection: natural disaster risk, crime and neighbourhood, utilities and redundant links, emergency access, low visibility, distance between primary and backup sites.
> - Threat categories: natural, environmental/technical, human intentional, human accidental.
> - Server room controls: fire detection/suppression, UPS and generator, climate control, water protection.

## Common mistakes

> [!warning] Common mistake
> Putting the server room in the basement because space is available there. Basements flood; servers belong on upper floors with proper drainage.

> [!warning] Common mistake
> Putting the backup site in the same building or the same area as the main site. A flood or fire that hits one will hit both.

## Sources

- Mark Rhodes-Ousley, *Information Security: The Complete Reference*, 2nd ed., McGraw-Hill, chapter on physical security (verify).
- Nina Godbole, *Information Systems Security*, Wiley India, chapter on physical and environmental security (verify).
- ISO/IEC 27001:2022, Annex A, physical controls (A.7).
