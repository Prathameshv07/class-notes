---
id: ipv4-ipv6-acl-practical
title: "Practical 6: IPv4 and IPv6 ACLs for Remote Access Control and Attack Mitigation"
subject: security-in-computing
unit: 2
type: practical
practical: 6
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, Security Configuration Guide: Access Control Lists, IPv4 and IPv6 (verify exact title for your IOS version)"
  - "Cisco Networking Academy, CCNA Security Packet Tracer activities: Configure IP ACLs to Mitigate Attacks; Configure IPv6 ACLs (verify)"
  - "RFC 2827 (BCP 38), Network Ingress Filtering"
---

## Aim

To restrict SSH management of a router to one admin PC, block spoofed and unwanted ICMP traffic with an IPv4 ACL, and configure an IPv6 ACL.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later.
- **File:** **Base A** (`practical4.pkt`, see [[lab-network]]). Do not start from Practical 5.
- **Logins:** R1 console **Admin1 / admin1pa55** (enable **ciscoenpa55**); R3 SSH **SSHadmin / ciscosshpa55**.
- **Revise:** ACL order and implicit deny ([[extended-numbered-acl-practical]]); spoofing and ping sweeps ([[threats-and-attacks]]); [[ospf-basics]].

## Diagram

| Device | IPv6 address (Part C) | Gateway |
|---|---|---|
| R1 G0/0 · G0/1 | 2001:db8:1::1/64 · 2001:db8:12::1/64 | — |
| R2 G0/1 · G0/2 | 2001:db8:12::2/64 · 2001:db8:23::2/64 | — |
| R3 G0/1 · G0/0 | 2001:db8:23::1/64 · 2001:db8:3::1/64 | — |
| PC-A · Server · PC-C | 2001:db8:1::3 · 2001:db8:1::5 · 2001:db8:3::3 (/64) | router's LAN address |

## Steps

1. ==**Open Practical 4 and save a copy**== as `practical6.pkt`.
   → **You should see:** all links green.
2. ==**Allow SSH to R3 only from PC-A.**== ⭐ On R3:
   ```text
   configure terminal
   access-list 10 permit host 192.168.1.3
   line vty 0 4
    access-class 10 in
   end
   ```
   → **You should see:** `R3#`.
3. ==**Test SSH from both PCs.**== `ssh -l SSHadmin 192.168.3.1` from PC-C, then from PC-A.
   → **You should see:** PC-C gets `% Connection refused by remote host`; PC-A gets `Password:` and `R3>`.
4. ==**Build the edge-filtering ACL on R1.**== ⭐
   ```text
   configure terminal
   access-list 120 deny ip 192.168.1.0 0.0.0.255 any
   access-list 120 deny ip 127.0.0.0 0.255.255.255 any
   access-list 120 deny icmp any 192.168.1.0 0.0.0.255 echo
   access-list 120 permit ip any any
   ```
   → **You should see:** no message.
5. ==**Apply it inbound on R1's WAN interface.**==
   ```text
   interface g0/1
    ip access-group 120 in
   end
   ```
   → **You should see:** `R1#`.
6. ==**Test ping in both directions.**== PC-C: `ping 192.168.1.3`; PC-A: `ping 192.168.3.3`.
   → **You should see:** PC-C's ping fails (`Destination host unreachable` or time-outs); PC-A's ping replies.
7. ==**Enable IPv6 routing and OSPFv3 on each router.**== R1 shown; use router ID 2.2.2.2 on R2 and 3.3.3.3 on R3.
   ```text
   configure terminal
   ipv6 unicast-routing
   ipv6 router ospf 10
    router-id 1.1.1.1
   exit
   ```
   → **You should see:** no message.
8. ==**Add IPv6 addresses and OSPFv3 to each router interface.**== R1 shown; repeat with each router's addresses from the table.
   ```text
   interface g0/0
    ipv6 address 2001:db8:1::1/64
    ipv6 ospf 10 area 0
   interface g0/1
    ipv6 address 2001:db8:12::1/64
    ipv6 ospf 10 area 0
   end
   ```
   → **You should see:** `%OSPFv3-5-ADJCHG: Process 10, Nbr … from LOADING to FULL, Loading Done` once neighbours are configured.
9. ==**Address the PCs and server, then test.**== Desktop → IP Configuration → IPv6 Static, using the table. PC-C: `ping 2001:db8:1::3`.
   → **You should see:** replies.
10. ==**Create and apply the IPv6 ACL on R3.**== ⭐
    ```text
    configure terminal
    ipv6 access-list BLOCK-PING-PCA
     deny icmp 2001:db8:3::/64 host 2001:db8:1::3
     permit ipv6 any any
    interface g0/0
     ipv6 traffic-filter BLOCK-PING-PCA in
    end
    ```
    → **You should see:** `R3#`.
11. ==**Test and save.**== PC-C: `ping 2001:db8:1::3` and `ping 2001:db8:1::5`; then `copy running-config startup-config` on each router.
    → **You should see:** the ping to PC-A fails; the ping to the server replies.

## Verify it worked

- SSH to R3 works only from PC-A; PC-C cannot ping PC-A over IPv4 but PC-A can ping PC-C.
- `show ipv6 access-list` on R3 shows matches on the `deny icmp` line.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
R3# show ipv6 access-list
IPv6 access list BLOCK-PING-PCA
    deny icmp 2001:DB8:3::/64 host 2001:DB8:1::3 (4 match(es)) sequence 10
    permit ipv6 any any (8 match(es)) sequence 20
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `% Invalid input detected` on `ip access-group 10 in` under `line vty` | Lines use `access-class` | Use `access-class 10 in` |
| SSH from PC-A also refused | Wrong host in ACL 10 | `show access-lists 10` must show `permit host 192.168.1.3`; fix from R3's console |
| PC-A's own pings fail after Step 5 | ICMP blocked too broadly | Block only `echo` towards 192.168.1.0 |
| `% IPv6 routing not enabled` | `ipv6 unicast-routing` missing | Enter it first, then repeat |
| No OSPFv3 neighbour | `ipv6 ospf 10 area 0` missing on an interface | Check `show ipv6 ospf neighbor` and `show ipv6 interface brief` |
| `% Invalid input` in the IPv6 ACL | Wildcard mask used | IPv6 uses prefixes: `2001:db8:3::/64` |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; Practical 4 topology with IPv6 addresses added.
- **Diagram:** the IPv6 addressing table (above) on the Practical 1 topology.
- **Main steps:** `access-list 10 permit host 192.168.1.3` with `access-class 10 in` on R3's VTY; ACL 120 (deny spoofed sources, deny inbound echo, permit rest) with `ip access-group 120 in` on R1 G0/1; IPv6 + OSPFv3 on all routers; `ipv6 access-list BLOCK-PING-PCA` with `ipv6 traffic-filter … in` on R3 G0/0.
- **Output:** test results and `show ipv6 access-list`.
- **Conclusion:** IPv4 ACLs restricted remote management and blocked spoofed and inbound ping traffic; an IPv6 ACL filtered IPv6 traffic.

> [!example]- Full configuration (reference)
> ```text
> ! R3
> access-list 10 permit host 192.168.1.3
> line vty 0 4
>  access-class 10 in
> ipv6 access-list BLOCK-PING-PCA
>  deny icmp 2001:db8:3::/64 host 2001:db8:1::3
>  permit ipv6 any any
> interface g0/0
>  ipv6 traffic-filter BLOCK-PING-PCA in
> ! R1
> access-list 120 deny ip 192.168.1.0 0.0.0.255 any
> access-list 120 deny ip 127.0.0.0 0.255.255.255 any
> access-list 120 deny icmp any 192.168.1.0 0.0.0.255 echo
> access-list 120 permit ip any any
> interface g0/1
>  ip access-group 120 in
> ! All routers: ipv6 unicast-routing; ipv6 router ospf 10 (router-id);
> ! ipv6 address … and ipv6 ospf 10 area 0 on each interface
> ```

## Why it works

- ==`access-class` filters access to the router's own VTY lines==; `ip access-group` filters traffic passing through an interface.
- ==Packets arriving from outside should never carry R1's own LAN or loopback addresses==; if they do, they are spoofed.
- ==IPv6 ACLs are named, use prefixes and are applied with `ipv6 traffic-filter`==; IPv4 ACLs never filter IPv6.

| What you see or type | Meaning |
|---|---|
| `access-list 10 permit host 192.168.1.3` | ACL 10: numbers 1–99 are **standard** ACLs, which match only the source |
| `access-class 10 in` | Apply ACL 10 to incoming remote logins on the VTY lines |
| `access-list 120 …` | Extended ACL on R1 (100–199) |
| `deny ip 192.168.1.0 0.0.0.255 any` | Arriving from outside with R1's own LAN as source = spoofed |
| `127.0.0.0 0.255.255.255` | Loopback range (127.x.x.x); never valid on a real network |
| `deny icmp any 192.168.1.0 0.0.0.255 echo` | Drop incoming ping requests to the head-office LAN; replies still pass |
| `ip access-group 120 in` on G0/1 | Check packets entering R1 from the ISP side |
| `Reply from 10.1.1.1 … unreachable` | R1 dropped the ping and answered from its ISP-facing address |
| `ipv6 unicast-routing` | Let the router forward IPv6 (off by default) |
| `ipv6 router ospf 10` / `router-id` | OSPF for IPv6 (OSPFv3), process 10; the ID is still written like an IPv4 address |
| `2001:db8:…/64` | `2001:db8::` is the range reserved for examples; `/64` is the normal LAN prefix |
| `::` | A run of zero groups written once (2001:db8:1::1 = 2001:db8:1:0:0:0:0:1) |
| `ipv6 ospf 10 area 0` | Turn OSPFv3 on for this interface (OSPFv3 has no `network` command) |
| `BLOCK-PING-PCA` | A name you choose; IPv6 ACLs are always named |
| `ipv6 traffic-filter … in` | Apply the IPv6 ACL to packets entering the interface |
| `sequence 10`, `20` | Line numbers inside the named ACL |

## Try it

Allow SSH to R3 from PC-A **and** from R2's 10.2.2.2. Which single line do you add to ACL 10?

## Viva questions

1. `access-class` versus `ip access-group`? *VTY access versus traffic through an interface.*
2. Why is a standard ACL enough for VTY restriction? *Only the admin PC's source address matters.*
3. What is IP spoofing? *Faking the source address to hide or impersonate.*
4. Why block inbound echo but not echo-reply? *Stops outside ping sweeps but lets inside users test outward.*
5. How do IPv6 ACLs differ from IPv4? *Always named, use prefixes, `ipv6 traffic-filter`, implicit permits for Neighbor Discovery.*
6. Does an IPv4 ACL filter IPv6 traffic? *No.*

## Sources

- Cisco, *Security Configuration Guide: Access Control Lists* for IOS, IPv4 and IPv6 (verify exact title for your IOS version).
- Cisco Networking Academy, CCNA Security Packet Tracer activities: Configure IP ACLs to Mitigate Attacks; Configure IPv6 ACLs (verify).
- RFC 2827 (BCP 38), *Network Ingress Filtering*.
