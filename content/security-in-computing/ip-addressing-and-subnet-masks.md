---
id: ip-addressing-and-subnet-masks
title: "Revision: IP Addressing, Subnet Masks and Wildcard Masks"
subject: security-in-computing
unit: 0
type: theory
syllabus: [UITVI-002]
lectures: 0.5
status: draft
sources:
  - "Behrouz A. Forouzan, Data Communications and Networking, chapter on IPv4 addresses (verify)"
  - "RFC 1918, Address Allocation for Private Internets; RFC 4632, Classless Inter-domain Routing (CIDR)"
  - "Cisco Networking Academy, CCNA: Introduction to Networks, IPv4 addressing modules (verify)"
---

## Hook

"Flat 3, Sai Krupa Building, Vile Parle": the postman first finds the **building** (shared by every family in it), then the **flat** (unique to one family). An IP address works the same way: routers find the **network**, then the network delivers to the **device**. In Practical 1 you type `10.1.1.1 255.255.255.252` and `network 10.1.1.0 0.0.0.3 area 0`; this note makes every one of those numbers readable.

## Explained

### Q1. What is an IPv4 address? What does a subnet mask do? ⭐

==An IPv4 address is a 32-bit number, written as four numbers 0–255, that identifies a device and its network; the subnet mask marks which part is the network (1s) and which part is the device (0s).==

- ==**Network part + host part:**== in `192.168.1.2 /24`, `192.168.1` is the network, `.2` the device.
- ==**Prefix:**== `/24` counts the 1s in the mask: /24 = `255.255.255.0`, /30 = `255.255.255.252`.
- ==**Same network?**== If the network parts match, devices talk directly; otherwise they need a router.
- ==**Usable hosts = 2^(host bits) − 2**== (the network and broadcast addresses can't be used): /24 → **254**, /30 → **2**.
- ==**/30 between two routers:**== exactly two usable addresses, one for each end.
- ==**Private ranges:**== 10.x.x.x, 172.16–31.x.x, 192.168.x.x, used inside organisations. Our `11.2.2.0/30` link is a public range, used only because the lab is offline.

```mermaid
flowchart LR
  accTitle: Network part and host part of 192.168.1.2 /24
  accDescr: The address 192.168.1.2 with mask 255.255.255.0 splits into a network part 192.168.1, the same for every device on the LAN, and a host part 2, different for each device.
  A["192.168.1.2 / 255.255.255.0"] --> N["Network part: 192.168.1 (whole LAN)"]
  A --> H["Host part: .2 (this device)"]
```

**Everyday example:** your home Wi-Fi gives out 192.168.1.5, 192.168.1.6 … with mask 255.255.255.0: every device shares `192.168.1`, only the last number changes.

### Q2. What are the default gateway and the wildcard mask? ⭐

==The default gateway is the router address a device sends packets to when the destination is on another network; a wildcard mask is the subnet mask turned inside out, used by OSPF and ACLs.==

- ==**Gateway in action:**== PC0 (192.168.1.2) wants PC1 (192.168.3.2), a different network, so it sends the packet to its gateway **192.168.1.1** (R1).
- ==**Gateway must be on the PC's own network**==; a wrong gateway lets a PC ping its LAN but nothing else.
- ==**Wildcard bits:**== 0 = "must match", 1 = "ignore".
- ==**Quick rule:**== wildcard = 255.255.255.255 − subnet mask.
- ==**In Practical 1:**== `0.0.0.255` matches a whole /24 LAN; `0.0.0.3` matches a /30 link.

| Subnet mask | Wildcard | Example |
|---|---|---|
| 255.255.255.0 (/24) | 0.0.0.255 | `network 192.168.1.0 0.0.0.255 area 0` |
| 255.255.255.252 (/30) | 0.0.0.3 | `network 10.1.1.0 0.0.0.3 area 0` |

```mermaid
flowchart LR
  accTitle: How PC0 reaches PC1 through its gateway
  accDescr: PC0 sees that PC1 is on a different network, so it sends the packet to its default gateway R1 at 192.168.1.1, which routes it on towards PC1.
  P0["PC0 192.168.1.2"] -->|"other network? send to gateway"| R1["R1 192.168.1.1"] --> P1["… R2, R3 → PC1 192.168.3.2"]
```

**Everyday example:** a letter for another city goes to your local post office (the gateway), not straight to the house; the post office knows the way on.

## Quick quiz

### Q3. List the four addresses of the link 10.1.1.0 /30 and the role of each.

`10.1.1.0` is the network address (cannot be used); `10.1.1.1` is R1's G0/1; `10.1.1.2` is R2's G0/1; `10.1.1.3` is the broadcast address (cannot be used). The next /30 would start at 10.1.1.4.

## Summary

- **IPv4:** 32 bits, four numbers 0–255; network part + host part.
- **Mask:** /24 = 255.255.255.0 (254 hosts); /30 = 255.255.255.252 (2 hosts, router links).
- **Gateway:** the router's address on the PC's own LAN.
- **Wildcard** = 255.255.255.255 − mask; 0 = match, 1 = ignore.
- **Mistake to avoid:** typing the subnet mask in an OSPF `network` command; it needs the wildcard (`0.0.0.3`, not `255.255.255.252`).
