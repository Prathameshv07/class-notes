---
id: lab-network
title: "Revision: The Lab Network (one design for all 14 practicals)"
subject: security-in-computing
unit: 0
type: theory
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco Networking Academy, CCNA Security Packet Tracer activities (the lab topology follows their three-router pattern) (verify)"
  - "RFC 1918, Address Allocation for Private Internets"
---

## Why should you care?

Every practical in this subject uses the **same imaginary organisation**: a college with a head office and a branch, connected through an internet provider. The names (R1, R2, R3, PC0, PC1) and the addresses (192.168.1.0, 10.1.1.0 …) never change from one practical to the next.

That means you learn the network once. After Practical 1 you already know where every device is and what every address means, so each new practical is only about its new security feature, not a new map.

This page is the map. Keep it open during every lab.

## In one line

All 14 practicals use one network design and one address plan, saved as three ready-made base files (A, B, C), so any practical can start from a known state, in class, at home or in the exam.

## Diagram

```mermaid
flowchart LR
  accTitle: The lab network used by all practicals
  accDescr: Head office router R1 serves LAN 192.168.1.0/24 through switches S1 and S2, with PC0, PC-B and the NTP and syslog server. R1 links to the ISP router R2 over 10.1.1.0/30. R2 links to the branch over 11.2.2.0/30, where router R3 serves branch LAN 192.168.3.0/24 with PC1. In Base C the branch router R3 is replaced by an ASA firewall with a DMZ 192.168.2.0/24 and a public link 209.165.200.224/29.
  subgraph HQ[Head office]
    PCA[PC0 .2] --- S1[S1]
    SRV[Server .5] --- S1
    S1 ---|Base B| S2[S2] --- PCB[PC-B .4]
    S1 --- R1[R1]
  end
  R1 ---|10.1.1.0/30| R2[R2 ISP]
  R2 ---|11.2.2.0/30, or 209.165.200.224/29 in Base C| B[R3, or ASA in Base C]
  subgraph BR[Branch]
    B --- S3[S3] --- PCC[PC1 .2]
    B -.->|Base C| DMZ[DMZ server 192.168.2.3]
  end
```

## Analogy and real-life example

**Analogy: one school building for every science practical.** You do not build a new laboratory for each experiment; the same lab, benches and gas taps are used all year, and only the experiment changes. The lab network is our bench.

**Real example: training networks.** Cisco Networking Academy, and most companies that train network engineers, use one standard practice topology for a whole course, so that learners spend their time on the new feature, not on drawing a new network each week.

## Explained

### Q1. What are the parts of the lab network?

| Part | Devices | Network |
|---|---|---|
| ==Head office LAN== | R1 (G0/0), switch S1, PC0, NTP/syslog server | 192.168.1.0/24 |
| ==HQ–ISP link== | R1 G0/1 ↔ R2 G0/1 | 10.1.1.0/30 |
| ==ISP== | R2 (plays the internet provider) | — |
| ==ISP–branch link== | R2 G0/2 ↔ R3 G0/2 | 11.2.2.0/30 |
| ==Branch LAN== | R3 (G0/0), switch S3, PC1 | 192.168.3.0/24 |

All three routers run OSPF in area 0 ([[ospf-basics]]).

### Q2. What is the full address plan?

| Device | Interface | Address | Gateway | Used from |
|---|---|---|---|---|
| R1 | G0/0 · G0/1 | 192.168.1.1/24 · 10.1.1.1/30 | — | P1 |
| R2 | G0/1 · G0/2 | 10.1.1.2/30 · 11.2.2.2/30 | — | P1 |
| R3 | G0/2 · G0/0 | 11.2.2.1/30 · 192.168.3.1/24 | — | P1 |
| PC0 | NIC | 192.168.1.2/24 | 192.168.1.1 | P1 |
| PC1 | NIC | 192.168.3.2/24 | 192.168.3.1 | P1 |
| NTP/syslog server | NIC | 192.168.1.5/24 | 192.168.1.1 | P2 |
| PC-B | NIC (on S2) | 192.168.1.4/24 | 192.168.1.1 | P9 |
| VLAN 10 STAFF · VLAN 20 STUDENTS | PCs on S1/S2 | 192.168.10.0/24 · 192.168.20.0/24 | none (no routing) | P10 |
| IPv6 | all links and LANs | 2001:db8:1::/64, :12::, :23::, :3:: | router's LAN address | P6 |
| ASA (replaces R3) | G1/1 outside · G1/2 inside · G1/3 dmz | 209.165.200.226/29 · 192.168.3.1/24 · 192.168.2.1/24 | — | P12–14 |
| R2 in Base C | G0/2 | 209.165.200.225/29 | — | P12–14 |
| DMZ web server | NIC | 192.168.2.3/24 (public 209.165.200.227) | 192.168.2.1 | P14 |

==Every address in a practical comes from this table.== The 209.165.200.224/29 block plays the "public addresses" the ISP gives the branch; it is the range Cisco uses in its training labs.

### Q3. What are the three base files?

==A base file is a saved Packet Tracer file in a known, working state that a practical starts from.==

| Base | What it contains | How it is made | Practicals that start from it |
|---|---|---|---|
| ==Base A (routers)== | Head office, ISP and branch with OSPF + MD5, NTP/syslog, SSH, AAA | End of Practical 4 (`practical4.pkt`) | 5, 6, 7, 8, 11 |
| ==Base B (switch block)== | Base A plus switch S2 and PC-B (S2 Fa0/18) under R1, two links S1–S2 (Fa0/23–24) | First step of Practical 9 or 10 (`base-B.pkt`) | 9, 10 |
| ==Base C (firewall)== | Base A with the ASA in place of R3, basic ASA settings working | End of Practical 12 (`practical12.pkt`) | 13, 14 |

Practicals 1–4 build Base A step by step; Practical 12 builds Base C.

### Q4. Why does each practical start from a base file instead of from the previous practical?

- ==**Features clash:**== an ACL from Practical 5 or the firewall from Practical 7 would block the tests of the next practical.
- ==**Exam-safe:**== in the practical exam you get one practical and limited time; starting from a base file means you never depend on a file you might have lost.
- ==**Easy recovery:**== if a practical goes wrong, reopen the base file and start again.

> [!tip] Keep your base files safe
> Save `practical4.pkt`, `base-B.pkt` and `practical12.pkt` in one folder and never overwrite them. Always use **File → Save As** with the new practical's name.

### Q5. Which logins are used across the practicals?

| Device | Login | Password / secret | Set in |
|---|---|---|---|
| R1–R3 | enable secret | ciscoenpa55 | P3 (R3), P4 (R1) |
| R3 | SSH user SSHadmin | ciscosshpa55 | P3 |
| R1 | console and SSH user Admin1 | admin1pa55 | P4 |
| ASA | enable password | ciscoenpa55 | P12 |
| ASA | SSH user admin | adminpa55 | P13 |
| OSPF | MD5 key 1 | MD5pa55 | P1 |
| NTP | key 1 | NTPpa55 | P2 |
| VPN | pre-shared key | vpnpa55 | P11 |

These are **lab passwords** chosen to be easy to type. Real networks use long, unique secrets.

## Key points

> [!important] Key points
> - One organisation for all practicals: head office (R1, 192.168.1.0/24) – ISP (R2) – branch (R3, 192.168.3.0/24); links 10.1.1.0/30 and 11.2.2.0/30 (11.2.2.0 is a public range, harmless in an offline lab).
> - Additions: server 192.168.1.5 (P2), S2 + PC-B 192.168.1.4 (P9), VLANs 192.168.10/20.0 (P10), IPv6 2001:db8:… (P6), ASA with DMZ 192.168.2.0/24 and public 209.165.200.224/29 (P12–14).
> - Base A = end of P4 (for P5–8, P11); Base B = Base A + S2/PC-B (for P9–10); Base C = end of P12 (for P13–14).
> - Start every practical from its base file with File → Save As; never overwrite a base file.

## Common mistakes

> [!warning] Common mistake
> Continuing Practical 6 in the Practical 5 file. Practical 5's ACL is still active and silently breaks Practical 6's tests. Start from Base A.

> [!warning] Common mistake
> Pressing Save instead of Save As and overwriting `practical4.pkt`. Every later practical loses its starting point.

## Sources

- Cisco Networking Academy, CCNA Security Packet Tracer activities (three-router pattern) (verify).
- RFC 1918, *Address Allocation for Private Internets*.
