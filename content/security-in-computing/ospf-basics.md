---
id: ospf-basics
title: "Revision: OSPF Basics"
subject: security-in-computing
unit: 0
type: theory
syllabus: [UITVI-002]
status: draft
sources:
  - "RFC 2328, OSPF Version 2"
  - "Behrouz A. Forouzan, Data Communications and Networking, chapter on unicast routing, OSPF (verify)"
  - "Cisco Networking Academy, CCNA: Enterprise Networking, Security, and Automation, single-area OSPFv2 modules (verify)"
---

## Why should you care?

PC-A and PC-C sit on different networks with two routers between them. Out of the box, R1 knows only the networks plugged into it; it has never heard of 192.168.3.0. Without help, PC-A's ping dies at R1.

You could type every route by hand on every router (static routes), but in a real network with dozens of routers and links that fail, that is slow and error-prone. **OSPF** lets routers discover each other and share what they know automatically, and re-route by themselves when a link goes down.

Practicals 1–8 and 11 all run on top of OSPF. Practical 1 then secures it. You need to know what OSPF is doing before you can see why it needs protecting.

## In one line

OSPF (Open Shortest Path First) is a routing protocol in which neighbouring routers exchange information about their links, so that every router builds the same map of the network and calculates the shortest path to every destination.

## Diagram

```flow
radio: Hello to neighbours -> handshake: Neighbours agree -> refresh-cw: Exchange link maps -> map: Same map on every router -> route: Shortest paths calculated
```

## Analogy and real-life example

**Analogy: friends sharing directions.** You know the roads around your house; your friend knows the roads around hers. You meet, compare notes, and both now know both areas. If a road closes, whoever notices tells the others. OSPF routers do this constantly, so all of them carry the same "road map".

**Real example: ISP and campus networks.** Large college campuses and internet providers run OSPF (or similar protocols) so that if a fibre between two buildings is cut, traffic shifts to another path within seconds, without anyone typing a command.

## Explained

### Q1. What is routing, and why is a routing protocol needed?

==Routing is choosing the path a packet takes from one network to another; a routing protocol lets routers learn those paths automatically.==

- ==**Connected routes:**== networks plugged directly into the router; known without any configuration.
- ==**Static routes:**== typed by hand; simple but do not adapt when links fail.
- ==**Dynamic routes:**== learned from other routers through a routing protocol such as OSPF; adapt automatically.

### Q2. How does OSPF work?

==OSPF is a link-state protocol: each router describes its own links to its neighbours, every router collects these descriptions into one map, and each runs the shortest-path (Dijkstra) algorithm on that map.==

1. ==**Find neighbours**== with hello messages.
2. ==**Exchange link information**== until both maps match.
3. ==**Calculate shortest paths**== using **cost** (based on link speed).
4. ==**Install the best routes**== in the routing table.
5. ==**Watch for changes**== and recalculate when a link goes up or down.

### Q3. What are hellos, the dead timer and neighbour states?

- ==**Hello:**== a small "I'm here" message sent every **10 seconds** on Ethernet.
- ==**Dead interval:**== if no hello arrives for **40 seconds** (four hellos), the neighbour is declared down.
- ==**Neighbour states:**== Down → Init → 2-Way → ExStart → Exchange → **Loading** → **Full**.

==**FULL** means the two routers' maps are identical.== That is the `from LOADING to FULL, Loading Done` message in Practical 1.

### Q4. What are the process ID and router ID?

- ==**Process ID**== (`router ospf 1`): a number that identifies the OSPF process **on this router only**. It does not need to match between routers.
- ==**Router ID**== (`router-id 1.1.1.1`): the router's name inside OSPF, written like an IPv4 address. It must be **unique**; neighbours list each other by it.
- If you do not set a router ID, the router picks its highest interface address, which can change. Setting it makes output easy to read.

### Q5. What does the `network` command do?

`network 192.168.1.0 0.0.0.255 area 0`

==The `network` command turns OSPF on for every interface whose address falls in the given range, and advertises those networks to neighbours.==

- ==**The range is written with a wildcard mask**== ([[ip-addressing-and-subnet-masks]] Q7): `0.0.0.255` covers a /24, `0.0.0.3` a /30.
- ==**It is not an "add a route" command**==; it selects interfaces.

### Q6. What are OSPF areas, and why area 0?

==An area is a group of routers that share the same detailed map; large networks are split into areas to keep maps small.==

- ==**Area 0 is the backbone:**== all other areas must connect to it.
- ==**A small network uses just area 0**==; all our practicals are single-area.
- Neighbours must agree on the area number, or they will not become neighbours.

### Q7. What are passive interfaces and DR/BDR?

- ==**Passive interface:**== OSPF still advertises the interface's network, but sends no hellos on it. Used on LAN ports facing PCs, so no device on the LAN can join OSPF.
- ==**DR and BDR:**== on Ethernet links, one router becomes the **Designated Router** and one the **Backup**, to reduce the number of exchanges. You see these as `FULL/DR` and `FULL/BDR` in `show ip ospf neighbor`. On a two-router link they do not matter much; what matters is `FULL`.

### Q8. Which commands check OSPF?

| Command | Shows |
|---|---|
| `show ip ospf neighbor` | Neighbours, their state (FULL), dead-time countdown |
| `show ip route ospf` | Routes learned through OSPF (marked `O`) |
| `show ip ospf interface g0/1` | OSPF settings on one interface (area, timers, authentication) |
| `show ip protocols` | Which networks OSPF is running on, router ID |

## Key points

> [!important] Key points
> - Routes are connected, static (by hand) or dynamic (learned by a protocol).
> - OSPF is link-state: neighbours exchange link information, all routers hold the same map, each runs Dijkstra's shortest path.
> - Hello every 10 s; dead interval 40 s; state FULL = maps synchronised.
> - Process ID (`router ospf 1`) is local; router ID must be unique.
> - `network <address> <wildcard> area <n>` enables OSPF on matching interfaces.
> - Area 0 is the backbone; single-area networks use area 0.
> - Passive interface: advertise the LAN without sending hellos to PCs. DR/BDR appear on Ethernet links.
> - Check with `show ip ospf neighbor`, `show ip route ospf`, `show ip ospf interface`, `show ip protocols`.

## Common mistakes

> [!warning] Common mistake
> Thinking the process ID must match on both routers. It is local; only the area number (and authentication settings) must match.

> [!warning] Common mistake
> Using a subnet mask in the `network` command. OSPF expects a wildcard mask: `0.0.0.255`, not `255.255.255.0`.

## Sources

- RFC 2328, *OSPF Version 2*.
- Behrouz A. Forouzan, *Data Communications and Networking*, McGraw-Hill, chapter on unicast routing protocols (verify).
- Cisco Networking Academy, *CCNA: Enterprise Networking, Security, and Automation*, single-area OSPFv2 modules (verify).
