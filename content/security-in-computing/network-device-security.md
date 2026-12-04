---
id: network-device-security
title: Network Device Security (Router and Switch Hardening)
subject: security-in-computing
unit: 3
type: theory
syllabus: [UITVI-001]
status: draft
sources:
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on network device security (verify)"
  - "Cisco, Cisco Guide to Harden Cisco IOS Devices (verify current version)"
  - "Center for Internet Security, CIS Benchmarks for Cisco IOS (verify current version)"
---

## Why should you care?

Every packet in a network passes through routers and switches. Whoever controls them controls the network: they can read traffic, redirect it, or switch everything off.

Yet many devices still run with the factory password, Telnet switched on, and every unused switch port live. An attacker who plugs a laptop into a free port in a corridor, or guesses `admin/admin` on a router, does not need to hack anything else.

Hardening means switching off what is not needed and locking down what is. You have already done parts of it in practicals 1–4 (OSPF authentication, NTP, syslog, SSH, AAA). This lecture puts the whole checklist together.

## In one line

Network device hardening secures routers and switches by protecting their management access, disabling unneeded services and ports, and controlling the traffic and protocols they accept.

## Diagram

```mermaid
flowchart LR
  accTitle: Hardening areas of a network device
  accDescr: A router or switch is hardened in three areas. Management access: strong passwords, SSH, AAA and logging. Services: unused services and ports disabled. Traffic and protocols: routing authentication, ACLs and switch port protections.
  D[Router or switch] --> M[Management access: secrets, SSH, AAA, logging]
  D --> S[Services: disable unused services and ports]
  D --> T[Traffic: routing authentication, ACLs, port security]
```

> [!card] key-round · Management plane
> How admins reach and configure the device: console, SSH, SNMP. Protect it first.

> [!card] route · Control plane
> How the device decides where traffic goes: routing protocols such as OSPF.

> [!card] arrow-right-left · Data plane
> The user traffic the device forwards.

## Analogy and real-life example

**Analogy: a railway signal cabin.** The cabin controls which train goes where. You lock the cabin door (management access), remove levers that are not in use (unused services), and make sure only genuine signals from the next station are accepted (routing authentication). A stranger in the cabin is far more dangerous than a stranger on the platform.

**Real example: exposed routers.** Security researchers regularly find thousands of internet-facing routers and switches with default passwords or open management ports. Attackers use them to build botnets for DDoS attacks and to spy on traffic. Simple hardening would have closed most of them.

## Explained

### Q1. Why must network devices be secured? ⭐

==Network devices must be secured because whoever controls them controls all traffic passing through the network.==

- ==**Traffic interception:**== a compromised router can copy or redirect data.
- ==**Network-wide outage:**== changing one setting can stop all communication.
- ==**Pivot point:**== attackers use devices to reach other systems.
- ==**Often neglected:**== devices run for years with old software and default settings.
- ==**Hard to notice:**== devices have no antivirus, so compromise can go undetected.

### Q2. What are the three planes of a network device?

| Plane | What it does | Example protections |
|---|---|---|
| ==Management plane== | Admin access and configuration | Enable secret, SSH, AAA, ACL on VTY lines, logging |
| ==Control plane== | Builds routing and switching tables | OSPF authentication, STP protections |
| ==Data plane== | Forwards user traffic | ACLs, port security, firewalls |

Hardening covers all three, starting with the management plane.

### Q3. How is a router hardened? ⭐

- ==**Strong secrets:**== `enable secret` (hashed), `service password-encryption`, minimum password length.
- ==**Secure remote access:**== SSH version 2 only; Telnet disabled; ACL limiting who may connect (practicals 3 and 6).
- ==**Individual accounts with AAA**== and session timeouts (practical 4).
- ==**Disable unneeded services**== (Q4).
- ==**Logging and time:**== syslog server and NTP (practical 2).
- ==**Routing protocol authentication**== (practical 1), plus updated software and configuration backups.

### Q4. Which unnecessary services should be disabled on a router? [2M]

==Every running service is a possible way in, so services that are not needed are turned off.==

- ==**HTTP server**== (web management) if not used.
- ==**CDP**== on interfaces facing untrusted networks; it reveals device details.
- ==**IP source routing**== and **small servers** (old test services).
- ==**Unused interfaces:**== `shutdown`.

### Q5. How is a switch hardened? ⭐

- ==**Shut unused ports**== and place them in an unused VLAN.
- ==**Port security:**== limit which MAC addresses may use a port (Q6).
- ==**Disable trunk negotiation:**== set user ports to `switchport mode access`, so attackers cannot form a trunk.
- ==**Change the native VLAN**== from VLAN 1 on trunks.
- ==**STP protection:**== BPDU guard on access ports, root guard on the right ports.
- ==**DHCP snooping and Dynamic ARP Inspection**== to stop fake DHCP servers and ARP spoofing.

You configure several of these in practicals 9 and 10.

### Q6. What is port security? [2M]

==Port security limits which and how many MAC addresses may send traffic through a switch port.==

- **Actions on a violation:** `shutdown` (port disabled), `restrict` (drop and log) or `protect` (drop silently).
- ==**Stops**== unknown devices plugging in, and CAM table overflow attacks.

### Q7. What is the difference between `enable password` and `enable secret`? [2M]

- ==`enable password` stores the password in plain text== (or weakly scrambled with `service password-encryption`).
- ==`enable secret` stores a one-way hash==, which cannot simply be read back.
- If both are set, `enable secret` is used. Always use `enable secret`.

### Q8. What is a login banner and why is it used? [2M]

==A login banner is a message shown before login that warns that access is for authorised users only and is monitored.==

- ==**Legal value:**== supports action against intruders, who cannot claim they were not warned.
- It should **not** reveal device model, location or software version.

> [!beyond] Beyond the syllabus
> **Control Plane Policing (CoPP)** limits how much traffic can reach a router's own CPU, so a flood of packets aimed at the router cannot overload it and stop routing.

## Key points

> [!important] Key points
> - Network devices control all traffic; a compromised device means interception, outage or a pivot point.
> - Three planes: management (admin access), control (routing/switching decisions), data (user traffic).
> - Router hardening: enable secret, password encryption, SSH v2 only, VTY ACLs, AAA, timeouts, disable unneeded services, syslog + NTP, routing authentication, updates and backups.
> - Disable: HTTP server (if unused), CDP on untrusted links, source routing, small servers, unused interfaces.
> - Switch hardening: shut unused ports, port security, access mode on user ports, change native VLAN, BPDU/root guard, DHCP snooping, DAI.
> - Port security violation modes: shutdown, restrict, protect.
> - `enable secret` is hashed; `enable password` is not.

## Common mistakes

> [!warning] Common mistake
> Thinking `service password-encryption` makes passwords safe. It only applies a weak, easily reversed scrambling; it stops shoulder surfing, not attackers. Use `secret` wherever possible.

> [!warning] Common mistake
> Leaving unused switch ports active "in case someone needs them". Every live port in a corridor or lab is an open door.

## Sources

- Mark Rhodes-Ousley, *Information Security: The Complete Reference*, 2nd ed., McGraw-Hill, chapter on network device security (verify).
- Cisco, *Cisco Guide to Harden Cisco IOS Devices* (verify current version).
- Center for Internet Security, *CIS Benchmark for Cisco IOS* (verify current version).
