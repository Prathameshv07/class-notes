---
id: firewall-design-and-deployment
title: Firewall Design and Deployment
subject: security-in-computing
unit: 3
type: theory
syllabus: [UITVI-001]
status: draft
sources:
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on firewalls, design and deployment (verify)"
  - "William Stallings, Cryptography and Network Security, chapter on firewalls, firewall configurations (verify)"
  - "NIST SP 800-41 Rev. 1, Guidelines on Firewalls and Firewall Policy"
---

## Why should you care?

Two colleges buy exactly the same firewall model.

- College A places it between the internet and the campus, with clear rules: the website sits in a DMZ, students reach only the internet, and only the accounts office reaches the finance server.
- College B plugs it in, adds "allow any any" to make a complaint go away, and never looks at it again.

Same box, opposite results. A firewall is only as good as **where** it is placed and **which rules** it enforces. Firewall breaches are far more often caused by bad design and forgotten rules than by flaws in the firewall itself.

## In one line

Firewall design chooses the architecture (where firewalls sit and which zones they separate) and the rule base (what traffic each boundary allows); deployment puts it in place and keeps it correct over time.

## Diagram

```mermaid
flowchart LR
  accTitle: Screened subnet (DMZ) with two firewalls
  accDescr: The internet connects to an outer firewall. Behind it is the DMZ holding the web and mail servers. An inner firewall separates the DMZ from the internal network. Internet users can reach only the DMZ; internal users reach the DMZ and the internet through both firewalls.
  I[Internet] --> F1[Outer firewall]
  F1 --> DMZ[DMZ: web and mail servers]
  DMZ --> F2[Inner firewall]
  F2 --> N[Internal network]
```

## Analogy and real-life example

**Analogy: an airport.** The public can enter the departure hall (DMZ) freely. A security check (inner firewall) stands between the hall and the gates (internal network). The rules at each checkpoint are written down, applied to everyone, and reviewed when threats change. Moving the check to the wrong place, or waving people through "just this once", defeats the design.

**Real example: bank networks.** Indian banks keep internet banking web servers in a DMZ. The web servers can talk only to specific application servers, which in turn are the only systems allowed to reach the core banking database. Each step is a separate firewall boundary with narrow rules.

## Explained

### Q1. What is firewall design? ⭐

==Firewall design is the planning of where firewalls are placed, which zones they separate, and which traffic each boundary allows.==

It answers:

- ==**Architecture:**== screening router, screened host, or screened subnet (DMZ).
- ==**Zones:**== which systems sit in the internet, DMZ, internal and restricted zones.
- ==**Rule base:**== the allowed flows between those zones.
- ==**Availability:**== whether firewalls are paired for failover.
- ==**Management:**== who changes rules, how changes are approved and reviewed.

### Q2. What are the common firewall architectures?

| Architecture | Description | Weakness |
|---|---|---|
| ==Screening router== | A router with ACLs at the internet edge | Packet filtering only; one layer |
| ==Dual-homed host== | A host with two network cards that does not route between them; traffic passes only through its proxy | Host is a single point of failure |
| ==Screened host== | Screening router plus a bastion (hardened) host that all traffic must pass through | Internal network still close to the internet |
| ==Screened subnet (DMZ)== | Public servers in a separate zone between two firewalls (or on a third interface) | More devices and rules to manage |

### Q3. What is a screened subnet (DMZ) architecture? ⭐

==A screened subnet places public-facing servers in a separate network (the DMZ) between the internet and the internal network, with firewall control on both sides.==

- ==**Outer side:**== internet users may reach only specific DMZ services (web on 443, mail on 25).
- ==**Inner side:**== DMZ servers may reach only specific internal services, if any.
- ==**Containment:**== a hacked DMZ server is still outside the internal network.
- ==**Two forms:**== two separate firewalls (strongest), or one **three-legged** firewall with interfaces for internet, DMZ and inside (cheaper).

You build a DMZ on the Cisco ASA in practical 14.

### Q4. How should a firewall rule base be designed? ⭐

- ==**Default deny:**== the last rule blocks everything not explicitly allowed.
- ==**Least privilege:**== allow only the needed source, destination and port, never "any any".
- ==**Specific rules first:**== the firewall uses the first match, so narrow rules go above broad ones.
- ==**Document every rule:**== purpose, owner, date, ticket number.
- ==**Log important rules,**== especially denies and access to sensitive zones.
- ==**Review regularly**== and remove rules that are no longer needed.

### Q5. Where are firewalls deployed in a network? ⭐

- ==**Internet perimeter:**== between the organisation and the internet.
- ==**In front of the DMZ**== and between the DMZ and the internal network.
- ==**Internal segmentation:**== between departments, labs and staff, or in front of the data centre.
- ==**On hosts:**== host-based firewalls on servers and laptops.
- ==**At branch offices and remote users,**== usually combined with VPN.
- ==**In the cloud:**== security groups and cloud firewalls around cloud servers.

### Q6. How are firewalls managed after deployment?

- ==**Change management:**== every rule change is requested, approved, tested and recorded.
- ==**High availability:**== an active–standby pair so one failure does not cut the network.
- ==**Monitoring:**== logs go to a syslog server or SIEM ([[siem]]); alerts on unusual denies.
- ==**Periodic rule review:**== remove shadowed, duplicate and unused rules.
- ==**Patching**== the firewall's own software.
- ==**Testing:**== port scans and audits confirm the rules do what the policy says.

### Q7. What is "default deny"? [2M]

==Default deny means the firewall blocks all traffic unless a rule explicitly allows it.==

- **Opposite:** default allow, which blocks only known-bad traffic and lets everything new through.
- ==**Safer**== because forgotten or new services stay blocked.

### Q8. Why does the order of firewall rules matter? [2M]

==Firewalls check rules from top to bottom and apply the first rule that matches.==

- A broad "allow" placed above a narrow "deny" makes the deny useless (a **shadowed** rule).
- **Rule:** specific rules first, general rules later, default deny last.

> [!beyond] Beyond the syllabus
> Large organisations use firewall management tools that analyse rule bases automatically, find shadowed or risky rules, and simulate whether a proposed change would break an application before it is applied.

## Key points

> [!important] Key points
> - Firewall design = architecture (placement and zones) + rule base (allowed flows) + availability + management.
> - Architectures: screening router, dual-homed host, screened host (with bastion host), screened subnet (DMZ).
> - DMZ: public servers between two firewalls (or on a three-legged firewall); a hacked DMZ server is still outside the internal network.
> - Rule base: default deny, least privilege, specific before general, documented, logged, reviewed.
> - Deployment points: perimeter, DMZ boundaries, internal segmentation, hosts, branches, cloud.
> - After deployment: change management, HA pair, monitoring, rule reviews, patching, testing.

## Common mistakes

> [!warning] Common mistake
> Adding a temporary "allow any any" rule to fix a problem and never removing it. Temporary rules are one of the most common causes of firewall breaches.

> [!warning] Common mistake
> Putting the public web server on the internal network and opening a port to it. If it is hacked, the attacker is already inside. It belongs in the DMZ.

## Sources

- Mark Rhodes-Ousley, *Information Security: The Complete Reference*, 2nd ed., McGraw-Hill, chapter on firewalls (verify).
- William Stallings, *Cryptography and Network Security*, Pearson, chapter on firewalls, firewall basing and configurations (verify).
- NIST Special Publication 800-41 Revision 1, *Guidelines on Firewalls and Firewall Policy*.
