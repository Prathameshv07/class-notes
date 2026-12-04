---
id: ids-ips
title: Intrusion Detection and Prevention Systems (IDS/IPS)
subject: security-in-computing
unit: 3
type: theory
syllabus: [UITVI-001]
status: draft
sources:
  - "William Stallings, Cryptography and Network Security, chapter on intruders and intrusion detection (verify)"
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on intrusion detection and prevention (verify)"
  - "NIST SP 800-94, Guide to Intrusion Detection and Prevention Systems (IDPS)"
---

## Why should you care?

A firewall is like a gate guard who checks tickets. But what if an attacker has a valid ticket? Many attacks travel through ports the firewall must allow: web traffic, email, DNS. Others start from inside, from an infected laptop.

Organisations need something that watches what traffic actually **does**: a scan sweeping through every address, a known exploit pattern hidden in a web request, a PC suddenly sending gigabytes to an unknown country at 3 a.m.

That is the job of an Intrusion Detection System, and its stricter cousin, the Intrusion Prevention System, which you configured on a router in practical 8.

## In one line

An IDS monitors network or host activity for signs of attack and raises alerts; an IPS sits in the traffic path and can also block the malicious activity it detects.

## Diagram

```mermaid
flowchart TB
  accTitle: IDS versus IPS placement
  accDescr: An IDS receives a copy of traffic from a switch mirror port and only sends alerts. An IPS sits inline between the firewall and the internal network, so traffic passes through it and malicious packets can be dropped.
  subgraph IDS[IDS: out of band]
    S1[Switch] -->|copy of traffic| D1[IDS] -->|alert| A1[Security team]
  end
  subgraph IPS[IPS: inline]
    F[Firewall] --> P[IPS] --> N[Internal network]
    P -->|drop + alert| A2[Security team]
  end
```

## Analogy and real-life example

**Analogy: CCTV versus a metal detector.** An IDS is like CCTV in a mall: it watches and alerts the guard, but cannot stop anyone itself. An IPS is like a metal-detector gate at an airport: everyone must pass through it, and it can stop a person on the spot. The gate is more protective, but if it is too sensitive, it blocks innocent travellers too.

**Real example: banks and SOCs.** Indian banks run Security Operations Centres where IDS/IPS alerts from branches, data centres and internet banking servers are watched round the clock. A sudden burst of failed logins or a known exploit signature triggers an alert and, for high-confidence attacks, an automatic block.

## Explained

### Q1. What is an Intrusion Detection System (IDS)? ⭐

==An IDS is a system that monitors network traffic or host activity, detects signs of intrusion or misuse, and raises alerts.==

- ==**Passive:**== it watches a copy of traffic and does not block by itself.
- ==**Generates alerts**== for the security team or a SIEM ([[siem]]).
- ==**Detects**== scans, exploits, malware communication, policy violations.
- ==**Examples:**== Snort, Suricata (open source), commercial NIDS appliances.

### Q2. What is the difference between NIDS and HIDS? ⭐

| Point | Network-based IDS (NIDS) | Host-based IDS (HIDS) |
|---|---|---|
| ==Watches== | Network traffic on a segment | Activity on one computer: logs, files, processes |
| ==Placed== | On a mirror port or network tap | Installed as software on each host |
| ==Sees encrypted traffic?== | No (only headers) | Yes, after decryption on the host |
| ==Detects well== | Scans, network attacks | File changes, privilege misuse, local malware |
| ==Example== | Snort on a SPAN port | Wazuh or OSSEC agent on a server |

### Q3. What are signature-based and anomaly-based detection? ⭐

- ==**Signature-based (misuse) detection:**== compares activity with a database of known attack patterns.
  - **Advantage:** accurate for known attacks, few false alarms.
  - **Disadvantage:** cannot detect new (zero-day) attacks; signatures must be updated.
- ==**Anomaly-based detection:**== learns normal behaviour and alerts on significant deviations.
  - **Advantage:** can detect new and unknown attacks.
  - **Disadvantage:** more false alarms; needs a learning period.

==Most modern systems combine both methods.==

### Q4. What is an IPS and how does it differ from an IDS? ⭐

==An IPS is an inline system that detects attacks and actively blocks them in real time.==

| Point | IDS | IPS |
|---|---|---|
| ==Position== | Out of band (copy of traffic) | Inline (traffic flows through it) |
| ==Action== | Alerts only | Alerts and blocks |
| ==Effect of a false positive== | An unnecessary alert | Legitimate traffic blocked |
| ==Effect on the network if it fails== | None | Traffic may stop unless it fails open |

### Q5. What are false positives and false negatives? [2M]

- ==**False positive:**== normal activity wrongly flagged as an attack. Wastes time; in an IPS, blocks real users.
- ==**False negative:**== a real attack that goes undetected. More dangerous.
- ==**Tuning**== the rules reduces both.

### Q6. Where are IDS and IPS placed in a network?

- ==**Behind the perimeter firewall,**== to see what gets past it.
- ==**In front of the DMZ,**== protecting public servers.
- ==**At internal boundaries,**== such as the data centre or finance zone.
- ==**On critical hosts**== (HIDS): servers, domain controllers, databases.

Placing a sensor outside the firewall shows every attack attempt but produces a flood of alerts; most designs place sensors inside.

### Q7. What actions can an IPS take when it detects an attack? [2M]

- ==**Drop the packet**== (deny inline).
- ==**Reset the connection**== (send TCP reset).
- ==**Block the source address**== for a period.
- ==**Generate an alert and log**== the event, as in practical 8.

### Q8. What are the limitations of IDS and IPS?

- ==**Encrypted traffic**== hides the content from network sensors.
- ==**False positives and negatives**== need constant tuning.
- ==**New attacks**== slip past signature-only systems.
- ==**Alert overload:**== too many alerts are ignored.
- ==**Performance:**== an inline IPS must keep up with full traffic speed.

> [!beyond] Beyond the syllabus
> Modern **EDR/XDR** (Endpoint and Extended Detection and Response) tools extend host-based detection with behaviour analysis and automatic response across all endpoints, and feed their alerts into the SIEM.

## Key points

> [!important] Key points
> - IDS: monitors and alerts (passive, out of band). IPS: inline, detects and blocks.
> - NIDS watches network traffic (mirror port/tap); HIDS watches one host (logs, files, processes).
> - Signature-based: accurate for known attacks, misses zero-days. Anomaly-based: finds new attacks, more false alarms. Most systems combine both.
> - False positive: normal flagged as attack. False negative: attack missed (more dangerous).
> - Placement: behind the perimeter firewall, in front of the DMZ, at internal boundaries, HIDS on critical hosts.
> - IPS actions: drop, reset, block source, alert/log.
> - Limitations: encryption, tuning, zero-days, alert overload, performance.

## Common mistakes

> [!warning] Common mistake
> Thinking an IDS blocks attacks. An IDS only alerts; blocking needs an IPS or a person to respond.

> [!warning] Common mistake
> Installing an IDS and never reading its alerts. An unmonitored IDS gives a false sense of security.

## Sources

- William Stallings, *Cryptography and Network Security*, Pearson, chapter on intruders and intrusion detection (verify).
- Mark Rhodes-Ousley, *Information Security: The Complete Reference*, 2nd ed., McGraw-Hill, chapter on intrusion detection and prevention (verify).
- NIST Special Publication 800-94, *Guide to Intrusion Detection and Prevention Systems (IDPS)*.
