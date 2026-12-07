---
id: ospf-md5-authentication-practical
title: "Practical 1: OSPF MD5 Authentication"
subject: security-in-computing
unit: 1
type: practical
practical: 1
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, IP Routing: OSPF Configuration Guide, OSPF message digest (MD5) authentication (verify exact title for your IOS version)"
  - "Cisco Networking Academy, CCNA Security lab on OSPF authentication (verify)"
  - "RFC 2328, OSPF Version 2, Appendix D (Authentication)"
---

## Aim

To configure OSPF between three routers and secure it with MD5 authentication, so routers accept routing updates only from neighbours that know the shared key.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later (free from Cisco Networking Academy).
- **File:** none; you build the head office–ISP–branch part of the [[lab-network]]. Practicals 2–4 grow it into **Base A**, so save it carefully.
- **Revise first:** [[ip-addressing-and-subnet-masks]] (/24 and /30), [[ospf-basics]] (neighbours, area 0), [[cisco-cli-basics]] (the `>`, `#` and `(config)#` prompts), and [[authentication]].

## Diagram

```mermaid
flowchart LR
  accTitle: Topology for OSPF MD5 authentication
  accDescr: PC-A connects through switch S1 to router R1. R1 connects to R2, R2 connects to R3, and R3 connects through switch S3 to PC-C. All three routers are in OSPF area 0.
  PCA[PC-A 192.168.1.3] --- S1[S1] --- R1[R1]
  R1 ---|10.1.1.0/30| R2[R2]
  R2 ---|10.2.2.0/30| R3[R3]
  R3 --- S3[S3] --- PCC[PC-C 192.168.3.3]
```

| Device | Interface | IP address / mask | Gateway |
|---|---|---|---|
| R1 | G0/0 · G0/1 | 192.168.1.1 /24 · 10.1.1.1 /30 | — |
| R2 | G0/1 · G0/2 | 10.1.1.2 /30 · 10.2.2.2 /30 | — |
| R3 | G0/1 · G0/0 | 10.2.2.1 /30 · 192.168.3.1 /24 | — |
| PC-A · PC-C | NIC | 192.168.1.3 /24 · 192.168.3.3 /24 | 192.168.1.1 · 192.168.3.1 |

## Steps

**Setup (Steps 1–6): build a working OSPF network.** This is groundwork; the security part starts at Step 7.

1. ==**Build the topology.**== Place three **2911** routers, two **2960** switches and two PCs. Cable router to router with **Copper Cross-Over** (R1 G0/1–R2 G0/1, R2 G0/2–R3 G0/1), and PC → switch Fa0/1 → router G0/0 with **Copper Straight-Through**.
   → **You should see:** red dots on the router ends until the interfaces are switched on.
2. ==**Address the PCs.**== Desktop → IP Configuration → Static, from the table.
   → **You should see:** the values saved.
3. ==**Configure R1's name and interfaces.**== CLI tab; answer `no` to the initial configuration dialog.
   ```text
   enable
   configure terminal
   hostname R1
   no ip domain-lookup
   interface g0/0
    ip address 192.168.1.1 255.255.255.0
    no shutdown
   interface g0/1
    ip address 10.1.1.1 255.255.255.252
    no shutdown
   exit
   ```
   → **You should see:** `%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up`; the dots turn green.
4. ==**Start OSPF on R1.**== ⭐
   ```text
   router ospf 1
    router-id 1.1.1.1
    network 192.168.1.0 0.0.0.255 area 0
    network 10.1.1.0 0.0.0.3 area 0
    passive-interface g0/0
   end
   ```
   → **You should see:** no message yet; R1 has no neighbour until R2 is ready.
5. ==**Configure R2 and R3 the same way.**== Use their addresses from the table, then:
   ```text
   ! R2
   router ospf 1
    router-id 2.2.2.2
    network 10.1.1.0 0.0.0.3 area 0
    network 10.2.2.0 0.0.0.3 area 0
   ! R3
   router ospf 1
    router-id 3.3.3.3
    network 192.168.3.0 0.0.0.255 area 0
    network 10.2.2.0 0.0.0.3 area 0
    passive-interface g0/0
   ```
   → **You should see:** `%OSPF-5-ADJCHG: Process 1, Nbr … from LOADING to FULL, Loading Done` on each router.
6. ==**Test before adding security.**== PC-A: `ping 192.168.3.3`.
   → **You should see:** replies (the first may time out).

**The point of the practical (Steps 7–11): make the routers prove who they are.**

7. ==**Turn on MD5 authentication on R1.**== ⭐
   ```text
   configure terminal
   interface g0/1
    ip ospf message-digest-key 1 md5 MD5pa55
   exit
   router ospf 1
    area 0 authentication message-digest
   end
   ```
   → **You should see:** within 40 seconds, `Nbr 2.2.2.2 … from FULL to DOWN, Neighbor Down: Dead timer expired`. **Expected:** R2 has no key yet. (**Fast Forward Time** skips the wait.)
8. ==**Do the same on R2 and R3.**== Same commands as Step 7. R2 needs the key line under **both** `g0/1` and `g0/2`; R3 under `g0/1`.
   → **You should see:** each neighbour return with `from LOADING to FULL`.
9. ==**Check authentication on an interface.**== ⭐ On R1: `show ip ospf interface g0/1`.
   → **You should see:** `Message digest authentication enabled` and `Youngest key id is 1`.
10. ==**Check neighbours and test.**== ⭐ On R2: `show ip ospf neighbor`; then PC-A: `ping 192.168.3.3`.
    → **You should see:** 1.1.1.1 and 3.3.3.3 in state `FULL`; four replies.
11. ==**Save.**== `copy running-config startup-config` on each router; File → Save As `practical1.pkt`.
    → **You should see:** `Building configuration... [OK]`.

## Verify it worked

- `show ip ospf interface g0/1` shows **Message digest authentication enabled** on every router link.
- `show ip ospf neighbor` on R2 shows both neighbours **FULL**, and PC-A can ping PC-C.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
R2# show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.1           1   FULL/BDR        00:00:33    10.1.1.1        GigabitEthernet0/1
3.3.3.3           1   FULL/DR         00:00:37    10.2.2.1        GigabitEthernet0/2
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `% Invalid input detected at '^' marker.` | Typo, or wrong mode | Check the `^` position and the prompt |
| Router freezes on `Translating "…"...domain server` | A mistyped word was looked up as a hostname | Wait or press Ctrl+Shift+6; Step 3's `no ip domain-lookup` prevents it |
| Router-side dot stays red | `no shutdown` missing, or wrong cable | `show ip interface brief`; if `administratively down`, enter `no shutdown` |
| No neighbour before Step 7 | Wrong `network` line or wildcard | Compare `show ip protocols` with the table |
| Neighbour never returns after Step 8 | Key or key ID differs (case-sensitive), or the `area 0` line is missing on one router | Re-enter `MD5pa55` exactly on both ends |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; three 2911 routers, two 2960 switches, two PCs.
- **Diagram:** the topology and addressing table above.
- **Main steps:** build and address the topology; configure OSPF (`router ospf 1`, `network … area 0`); add the key on each link (`ip ospf message-digest-key 1 md5 MD5pa55`); enable it for the area (`area 0 authentication message-digest`); verify (`show ip ospf interface`, `show ip ospf neighbor`).
- **Output:** the neighbour table with both neighbours FULL.
- **Conclusion:** OSPF was secured with MD5 authentication; routers form neighbourships only with peers that hold the same key.

> [!example]- Full configuration (reference)
> ```text
> ! R1 (R2 and R3 follow the same pattern; see Steps 5 and 8)
> hostname R1
> no ip domain-lookup
> interface g0/0
>  ip address 192.168.1.1 255.255.255.0
>  no shutdown
> interface g0/1
>  ip address 10.1.1.1 255.255.255.252
>  ip ospf message-digest-key 1 md5 MD5pa55
>  no shutdown
> router ospf 1
>  router-id 1.1.1.1
>  network 192.168.1.0 0.0.0.255 area 0
>  network 10.1.1.0 0.0.0.3 area 0
>  passive-interface g0/0
>  area 0 authentication message-digest
> ```

## Why it works

**How do the networks talk?** PC-A and PC-C sit on different networks. Each PC sends anything not on its own network to its **gateway** (its router), and routers pass packets along, hop by hop.

**How do routers learn routes?** Each router knows only the networks plugged into it. OSPF makes neighbouring routers share what they know until every router knows every network.

**What if a fake router lies?** OSPF believes its neighbours. A rogue router could announce false routes and pull traffic through itself. ==MD5 authentication makes every OSPF message carry a fingerprint made with a shared secret; messages without the right fingerprint are ignored.==

| What you see or type | Meaning |
|---|---|
| `/24` = `255.255.255.0` | LAN mask: 254 usable addresses |
| `/30` = `255.255.255.252` | Link mask: exactly 2 usable addresses, one per router |
| `192.168…`, `10…` | Private addresses, for use inside organisations |
| `G0/1` | GigabitEthernet, slot 0, port 1 |
| Cross-over cable | Joins two devices of the same kind (router to router) |
| `no shutdown` | Router interfaces start switched off |
| `router ospf 1` | OSPF process number; local only, need not match other routers |
| `router-id 1.1.1.1` | The router's name inside OSPF, written like an address |
| `network … 0.0.0.255 area 0` | Run OSPF on interfaces in that range; `0.0.0.255` is a wildcard (0 = must match) |
| `area 0` | The backbone area; a single-area design uses 0 |
| `passive-interface g0/0` | Advertise the LAN, but send no OSPF messages to PCs |
| `%OSPF-5-ADJCHG … LOADING to FULL` | Severity 5 notice: the two routers' maps now match |
| `message-digest-key 1 md5 MD5pa55` | Key number 1, MD5 algorithm, secret `MD5pa55`; number and secret must match on both ends |
| `area 0 authentication message-digest` | Require MD5 on every interface in area 0 |
| 40 seconds | Dead timer: four missed hellos (sent every 10 s) |
| `Youngest key id is 1` | Key 1 is the one in use |
| `Pri`, `FULL/DR`, `FULL/BDR` | Priority 1 (default); on Ethernet one router is Designated Router, one Backup |
| `Dead Time 00:00:33` | Seconds left before the neighbour is declared down; resets with each hello |
| `TTL=125` in ping replies | 128 minus 3 routers crossed |

## Try it

Change the key on R3 only to `WrongKey`. After 40 seconds, what does `show ip ospf neighbor` on R2 show, and why?

## Viva questions

1. Why does a routing protocol need authentication? *A rogue router could inject fake routes and redirect traffic.*
2. Plain-text versus MD5 authentication? *Plain text sends the password in each packet; MD5 sends only a fingerprint made with the key.*
3. Which two commands enable OSPF MD5 authentication? *`ip ospf message-digest-key <id> md5 <key>` on the interface and `area <n> authentication message-digest` under OSPF.*
4. What happens if the keys do not match? *Messages are ignored and the neighbourship drops after the dead interval.*
5. Why `passive-interface` on LAN interfaces? *To advertise the LAN without sending OSPF messages to hosts.*
6. Is MD5 still strong? *No; HMAC-SHA authentication is preferred where supported.*

## Sources

- Cisco, *IP Routing: OSPF Configuration Guide*, OSPF MD5 authentication (verify exact title for your IOS version).
- Cisco Networking Academy, CCNA Security lab on OSPF authentication (verify).
- RFC 2328, *OSPF Version 2*, Appendix D: Authentication.
