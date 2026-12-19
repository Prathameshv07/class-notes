---
id: ospf-basics
title: "Revision: OSPF Basics"
subject: security-in-computing
unit: 0
type: theory
syllabus: [UITVI-002]
lectures: 0.5
status: draft
sources:
  - "RFC 2328, OSPF Version 2"
  - "Behrouz A. Forouzan, Data Communications and Networking, chapter on unicast routing, OSPF (verify)"
  - "Cisco Networking Academy, CCNA: Enterprise Networking, Security, and Automation, single-area OSPFv2 modules (verify)"
---

## Hook

You know the roads around your house; your friend knows the roads around hers. You meet, compare notes, and now both of you know both areas. If a road closes, whoever notices tells the others. OSPF routers do exactly this, all the time. In Practical 1, R1 has never heard of PC1's network until OSPF lets the three routers share what they know.

## Explained

### Q1. What is routing? Explain how OSPF works. ⭐

==Routing is choosing the path a packet takes between networks; OSPF is a link-state routing protocol in which neighbouring routers share their links until every router has the same map and calculates the shortest path to every network.==

- ==**Connected vs static vs dynamic:**== connected routes are known automatically; static routes are typed by hand; dynamic routes are learned through a protocol like OSPF and adapt when links fail.
- ==**Hello:**== a small "I'm here" message every **10 seconds**.
- ==**Dead interval:**== no hello for **40 seconds** → the neighbour is declared down.
- ==**FULL:**== the two routers' maps match (`from LOADING to FULL, Loading Done`).
- ==**Shortest path:**== each router runs Dijkstra's algorithm using **cost** (based on link speed).
- ==**Learned routes**== appear as `O` in the routing table.

```mermaid
flowchart LR
  accTitle: How OSPF builds routes
  accDescr: Routers send hellos to find neighbours, agree and reach the FULL state, exchange their link maps until every router has the same map, then calculate the shortest paths and install them as routes.
  H["Hello to neighbours"] --> A["Neighbours agree: FULL"] --> E["Exchange link maps"] --> M["Same map on every router"] --> S["Shortest paths → O routes"]
```

**Everyday example:** when a fibre between two campus buildings is cut, OSPF moves traffic to another path within seconds, without anyone typing a command.

### Q2. Explain the OSPF configuration values: process ID, router ID, network, area and passive interface. ⭐

==An OSPF configuration names the process and the router, selects the interfaces that run OSPF, places them in an area and silences the LAN side.==

```text
router ospf 1
 router-id 1.1.1.1
 network 192.168.1.0 0.0.0.255 area 0
 network 10.1.1.0 0.0.0.3 area 0
 passive-interface g0/0
```

- ==**Process ID**== (`router ospf 1`): local to this router; it need **not** match other routers.
- ==**Router ID**== (`1.1.1.1`): the router's unique name inside OSPF, written like an address.
- ==**`network` selects interfaces**== whose address falls in the range (written with a **wildcard**); it is not an "add a route" command.
- ==**Area 0:**== the backbone; a small network uses only area 0, and neighbours must agree on it.
- ==**Passive interface:**== advertise the LAN but send no hellos to the PCs, so no device on the LAN can join OSPF.
- **DR/BDR:** on Ethernet one router is the Designated Router, one the Backup (`FULL/DR`, `FULL/BDR`); what matters is `FULL`.

**Everyday example:** the process ID is like the room number of a meeting in **your** office; the other office can use a different room number, but both must attend the same meeting (area 0).

## Quick quiz

### Q3. Which commands check OSPF, and what does each show?

`show ip ospf neighbor` shows neighbours and their state (FULL); `show ip route ospf` shows routes learned through OSPF (marked `O`); `show ip ospf interface g0/1` shows OSPF settings on one interface, including authentication; `show ip protocols` shows the router ID and the networks OSPF runs on.

## Summary

- **OSPF:** link-state protocol; same map on every router, shortest path by cost.
- **Hello** every 10 s, **dead** after 40 s; **FULL** = maps match.
- **Process ID** is local; **router ID** must be unique; **area 0** must match.
- `network` + wildcard selects interfaces; `passive-interface` silences the LAN side.
- **Mistake to avoid:** thinking the process ID must match on every router; only the area (and, later, the key) must match.
