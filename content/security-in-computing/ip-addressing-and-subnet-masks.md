---
id: ip-addressing-and-subnet-masks
title: "Revision: IP Addressing, Subnet Masks and Wildcard Masks"
subject: security-in-computing
unit: 0
type: theory
syllabus: [UITVI-002]
status: draft
sources:
  - "Behrouz A. Forouzan, Data Communications and Networking, chapter on IPv4 addresses (verify)"
  - "RFC 1918, Address Allocation for Private Internets; RFC 4632, Classless Inter-domain Routing (CIDR)"
  - "Cisco Networking Academy, CCNA: Introduction to Networks, IPv4 addressing modules (verify)"
---

## Why should you care?

In Practical 1 you type addresses like `10.1.1.1 255.255.255.252` and `network 10.1.1.0 0.0.0.3 area 0`. If those numbers mean nothing to you, every later practical becomes copying without understanding, and one wrong digit stops the whole network with no idea where to look.

You only need four ideas to read every address in these practicals: what an IP address is, how a subnet mask splits it, how many devices a network holds, and what a wildcard mask is. This revision note covers exactly those, using the addresses from our own lab.

## In one line

An IPv4 address identifies a device and its network; the subnet mask says which part is the network and which part is the device; the wildcard mask is the mask turned inside out, used by OSPF and ACLs.

## Diagram

```mermaid
flowchart LR
  accTitle: Network part and host part of 192.168.1.3 /24
  accDescr: The address 192.168.1.3 with mask 255.255.255.0 splits into a network part 192.168.1, fixed for every device on the LAN, and a host part 3, different for each device.
  A[192.168.1.3 / 255.255.255.0] --> N[Network part: 192.168.1 same for the whole LAN]
  A --> H[Host part: .3 different for each device]
```

## Analogy and real-life example

**Analogy: a postal address.** "Flat 3, Sai Krupa Building, Vile Parle" has a building part (shared by everyone in that building) and a flat part (unique to each family). The postman first finds the building, then the flat. An IP address works the same way: routers find the **network**, then the network delivers to the **host**.

**Real example: your home Wi-Fi.** Most home routers in India hand out addresses like 192.168.1.5, 192.168.1.6 and so on, with mask 255.255.255.0. Every device shares `192.168.1`; only the last number changes. The router itself is usually 192.168.1.1: your **default gateway**.

## Explained

### Q1. What is an IPv4 address?

==An IPv4 address is a 32-bit number that identifies a device on a network, written as four decimal numbers (0–255) separated by dots.==

- **Example:** `192.168.1.3`. Each of the four parts is 8 bits (an **octet**), so 4 × 8 = 32 bits.
- ==**Unique within its network:**== two devices on the same network cannot share an address.
- ==**Two parts:**== a **network** part and a **host** part; the subnet mask says where one ends and the other begins.

### Q2. What does a subnet mask do?

==A subnet mask marks which bits of an address belong to the network (1s) and which belong to the host (0s).==

| Mask | Prefix | Network part of 192.168.1.3 | Host part |
|---|---|---|---|
| 255.255.255.0 | /24 | 192.168.1 | .3 |
| 255.255.255.252 | /30 | first 30 bits | last 2 bits |

- ==**Prefix notation:**== `/24` simply counts the 1s in the mask (24 ones = 255.255.255.0).
- ==**Same network test:**== two devices are on the same network if their network parts match. Otherwise they need a router.

### Q3. How many devices can a network hold?

==Usable hosts = 2^(host bits) − 2.==

- One address is the **network address** (all host bits 0), one the **broadcast address** (all host bits 1); neither can be given to a device.

| Prefix | Mask | Host bits | Usable hosts | Used in our lab for |
|---|---|---|---|---|
| /24 | 255.255.255.0 | 8 | 2^8 − 2 = **254** | LANs (192.168.1.0, 192.168.3.0) |
| /29 | 255.255.255.248 | 3 | 2^3 − 2 = **6** | ASA outside link (Practicals 12–14) |
| /30 | 255.255.255.252 | 2 | 2^2 − 2 = **2** | Router-to-router links (10.1.1.0, 11.2.2.0) |

==A /30 is used between two routers because it gives exactly two usable addresses, one for each end.==

### Q4. Worked example: the link 10.1.1.0 /30

| Address | Role |
|---|---|
| 10.1.1.0 | Network address (cannot be used) |
| 10.1.1.1 | R1's G0/1 |
| 10.1.1.2 | R2's G0/1 |
| 10.1.1.3 | Broadcast address (cannot be used) |

The next /30 starts at 10.1.1.4. In our lab, the R2–R3 link uses a different network, 11.2.2.0 /30, to keep the numbers easy to read.

### Q5. What are private addresses?

==Private addresses are ranges reserved for use inside organisations; they are not routed on the internet.==

| Range | Example in our lab |
|---|---|
| 10.0.0.0 – 10.255.255.255 | Router link 10.1.1.0 (11.2.2.0 is public, used only because the lab is offline) |
| 172.16.0.0 – 172.31.255.255 | Not used in our lab |
| 192.168.0.0 – 192.168.255.255 | LANs 192.168.1.0, 192.168.3.0, DMZ 192.168.2.0 |

To reach the internet, private addresses are translated to a public one by **NAT** (you configure this on the ASA in Practical 12).

### Q6. What is a default gateway?

==The default gateway is the router address a device sends packets to when the destination is not on its own network.==

- PC0 (192.168.1.2) wants PC1 (192.168.3.2): different network, so it sends the packet to its gateway, **192.168.1.1** (R1).
- ==**The gateway must be on the PC's own network**==; a wrong gateway is the most common reason a PC can ping its own LAN but nothing else.

### Q7. What is a wildcard mask?

==A wildcard mask is the inverse of a subnet mask: 0 means "this bit must match", 1 means "ignore this bit".== OSPF `network` commands and ACLs use it.

==**Quick rule:**== wildcard = 255.255.255.255 − subnet mask.

| Subnet mask | Wildcard | Matches |
|---|---|---|
| 255.255.255.0 (/24) | 0.0.0.255 | A whole /24, e.g. `192.168.1.0 0.0.0.255` |
| 255.255.255.252 (/30) | 0.0.0.3 | A /30 link, e.g. `10.1.1.0 0.0.0.3` |
| 255.255.255.255 | 0.0.0.0 | One single address (ACLs also write this as `host`) |

## Key points

> [!important] Key points
> - IPv4 address: 32 bits, four octets 0–255; network part + host part.
> - Subnet mask: 1s = network, 0s = host. /24 = 255.255.255.0; /30 = 255.255.255.252.
> - Usable hosts = 2^(host bits) − 2 (network and broadcast addresses excluded). /24 → 254, /29 → 6, /30 → 2.
> - /30 on router-to-router links: exactly two usable addresses.
> - Private ranges: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16; NAT translates them for the internet.
> - Default gateway: the router address on the PC's own network.
> - Wildcard mask = 255.255.255.255 − subnet mask; 0 = match, 1 = ignore.

## Common mistakes

> [!warning] Common mistake
> Typing a subnet mask where a wildcard is needed: `network 10.1.1.0 255.255.255.252 area 0`. Routers accept some of these but match the wrong addresses. OSPF and ACLs need the wildcard, `0.0.0.3`.

> [!warning] Common mistake
> Giving a PC a gateway on another network (for example 10.1.1.1 for PC0). The gateway must be the router's address on the PC's own LAN, 192.168.1.1.

## Sources

- Behrouz A. Forouzan, *Data Communications and Networking*, McGraw-Hill, chapter on IPv4 addresses (verify).
- RFC 1918, *Address Allocation for Private Internets*; RFC 4632, *Classless Inter-domain Routing (CIDR)*.
- Cisco Networking Academy, *CCNA: Introduction to Networks*, IPv4 addressing modules (verify).
