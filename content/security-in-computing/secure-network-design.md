---
id: secure-network-design
title: Secure Network Design
subject: security-in-computing
unit: 3
type: theory
syllabus: [UITVI-001]
status: draft
sources:
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on secure network design (verify)"
  - "NIST SP 800-41 Rev. 1, Guidelines on Firewalls and Firewall Policy"
  - "Cisco, Enterprise Campus design guides: hierarchical network model (verify)"
---

## Why should you care?

A college wants a new campus network for 2,000 students. The principal asks for three things:

- "It must be **fast**": online exams and video lectures cannot lag.
- "It must **never go down**": admissions and results run on it.
- "It must be **secure**": the exam server and accounts data must be safe.

These pull against each other. Every firewall adds a little delay. Every backup link adds cost. Encrypting everything uses processing power. A network built only for speed is easy to attack; one built only for security may be too slow and fragile to use.

Secure network design is the skill of balancing performance, availability and security from the start, instead of bolting security on later.

## In one line

Secure network design plans a network's structure, zones, redundancy and controls so that it meets its performance and availability needs while protecting its data and services.

## Diagram

```mermaid
flowchart TB
  accTitle: Three-layer secure campus design
  accDescr: The internet connects through redundant firewalls to a core layer of two switches. The core connects to distribution switches, which connect to access switches serving staff, labs and the server zone. Two of everything at the top removes single points of failure.
  I[Internet: two ISP links] --> F1[Firewall 1] & F2[Firewall 2]
  F1 & F2 --> C1[Core switch 1] & C2[Core switch 2]
  C1 & C2 --> D[Distribution switches]
  D --> A1[Access: staff]
  D --> A2[Access: labs]
  D --> A3[Server zone]
```

## Analogy and real-life example

**Analogy: designing a railway station.** It must move crowds quickly (performance), keep running even if one platform or track fails (availability), and stop people walking onto the tracks or into the control room (security). A good station does all three through its layout: separate entry gates, spare tracks, and staff-only zones. You cannot add these easily after it is built.

**Real example: UPI.** NPCI's payment network processes crores of transactions a day within seconds (performance), runs on redundant data centres (availability), and separates banks, apps and switching systems behind strict controls (security). All three were designed in from the beginning.

## Explained

### Q1. What is secure network design? ⭐

==Secure network design is the planning of a network so that security is built into its structure, not added afterwards.==

It decides:

- ==**Structure:**== how the network is divided into layers and zones.
- ==**Placement of controls:**== where firewalls, IDS and access controls sit.
- ==**Redundancy:**== which links and devices are duplicated.
- ==**Traffic flow:**== which zones may talk to which, and through which checkpoints.
- ==**Monitoring points:**== where traffic and logs are collected.

### Q2. What requirements must a network design balance? ⭐

| Requirement | Meaning | Measured by |
|---|---|---|
| ==Performance== | Data moves fast enough for its users | Bandwidth, latency (delay), jitter |
| ==Availability== | The network keeps working when parts fail | Uptime percentage, recovery time |
| ==Security== | Data and services are protected | CIA of data, controlled access, monitoring |

==No design maximises all three; the right balance depends on what the network carries.== An exam server needs high security and availability; a student Wi-Fi needs performance more than strict controls.

### Q3. How is availability designed into a network? ⭐

==Availability is built by removing single points of failure through redundancy.==

- ==**Redundant links:**== two paths between key switches; two internet providers.
- ==**Redundant devices:**== two core switches, a firewall pair (active and standby).
- ==**Gateway redundancy:**== protocols such as HSRP let a backup router take over the default gateway automatically.
- ==**Power redundancy:**== UPS, dual power supplies, generator.
- ==**Load balancing:**== spread traffic so no single server is overloaded.
- ==**Monitoring and quick recovery:**== know at once when something fails.

### Q4. How does security affect performance?

- ==**Inspection adds delay:**== firewalls, IPS and proxies examine every packet.
- ==**Encryption uses processing power:**== VPNs and TLS need capable devices.
- ==**Choke points:**== sending all traffic through one firewall can create a bottleneck.

Good designs reduce the cost:

- ==**Size devices properly**== for peak traffic, with room to grow.
- ==**Inspect where it matters:**== deep inspection at zone boundaries, not on every internal hop.
- ==**Use hardware acceleration**== for encryption.

### Q5. What principles guide secure network design? ⭐

- ==**Defense in depth:**== several layers of controls ([[defense-models]]).
- ==**Segmentation:**== divide the network into zones of trust ([[zones-of-trust]]); separate VLANs for staff, labs, servers and guests.
- ==**Least privilege for traffic:**== allow only the flows each zone needs; default deny.
- ==**No single point of failure**== for critical services.
- ==**Secure management:**== devices managed only from a separate management network, using SSH.
- ==**Keep it simple and documented:**== complex, undocumented networks hide mistakes.

### Q6. What is the hierarchical (three-layer) network model?

==The hierarchical model divides a network into core, distribution and access layers, each with a clear job.==

| Layer | Job | Security role |
|---|---|---|
| ==Core== | Fast, reliable backbone between buildings | Redundancy; little filtering, to keep it fast |
| ==Distribution== | Connects access switches; routing between VLANs | Main place for ACLs and policy between zones |
| ==Access== | Connects end devices (PCs, phones, APs) | Port security, VLAN assignment, 802.1X |

The layered structure makes the network easier to scale, troubleshoot and secure.

### Q7. What does 99.99% availability mean? [2M]

==Availability is the percentage of time a service is working.==

- 99.9% ("three nines") allows about **8.8 hours** of downtime a year.
- 99.99% ("four nines") allows about **53 minutes** a year.

Each extra nine needs much more redundancy and cost.

### Q8. What is a single point of failure? [2M]

==A single point of failure is any one component whose failure stops the whole service.==

- **Examples:** one internet link, one core switch, one firewall, one power supply.
- ==**Fix:**== duplicate it, so a backup takes over automatically.

> [!beyond] Beyond the syllabus
> Large organisations now add **zero trust network access** and software-defined networking, where policies follow users and applications instead of fixed network locations.

## Key points

> [!important] Key points
> - Secure network design builds security into structure: zones, control placement, redundancy, traffic flow, monitoring.
> - It balances performance (bandwidth, latency), availability (uptime) and security (CIA).
> - Availability comes from redundancy: links, devices, gateways (HSRP), power, load balancing.
> - Security costs performance (inspection, encryption, choke points); size devices and inspect at boundaries.
> - Principles: defense in depth, segmentation, least privilege for traffic, no single point of failure, secure management, simplicity.
> - Hierarchical model: core (fast backbone), distribution (policy, ACLs), access (end devices, port security).
> - 99.9% ≈ 8.8 h downtime a year; 99.99% ≈ 53 min.

## Common mistakes

> [!warning] Common mistake
> Building a flat network (everything in one VLAN) because it is "simpler". It is simpler for attackers too: one infected PC can reach every server.

> [!warning] Common mistake
> Adding redundancy to devices but not to power or the internet link. The single point of failure just moves.

## Sources

- Mark Rhodes-Ousley, *Information Security: The Complete Reference*, 2nd ed., McGraw-Hill, chapter on secure network design (verify).
- NIST Special Publication 800-41 Revision 1, *Guidelines on Firewalls and Firewall Policy*.
- Cisco, Enterprise Campus design guides, hierarchical network model (verify).
