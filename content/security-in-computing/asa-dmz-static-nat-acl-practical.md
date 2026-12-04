---
id: asa-dmz-static-nat-acl-practical
title: "Practical 14: ASA DMZ, Static NAT and ACLs"
subject: security-in-computing
unit: 4
type: practical
practical: 14
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, Cisco ASA Series Firewall CLI Configuration Guide: NAT and access rules (verify exact titles for your ASA version)"
  - "Cisco Networking Academy, CCNA Security Packet Tracer activity: Configure ASA Basic Settings and Firewall Using CLI, DMZ part (verify)"
---

## Aim

To add a DMZ to the ASA, publish a DMZ web server to the outside with static NAT, and permit only web and ping to it with an access list.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later.
- **File:** your saved **practical13.pkt**.
- **Logins:** ASA enable password **ciscoenpa55**.
- **Revise:** [[firewall-design-and-deployment]] (screened subnet, DMZ) and [[zones-of-trust]].

## Diagram

```mermaid
flowchart LR
  accTitle: ASA with inside, DMZ and outside
  accDescr: The ASA has three interfaces. Inside, level 100, holds PC-B. DMZ, level 70, holds the web server 192.168.2.3, published to the outside as 209.165.200.227 by static NAT. Outside, level 0, leads to the ISP router and the outside host.
  PCB[Inside 100: PC-B] --- ASA[CCNAS-ASA]
  DMZ[DMZ 70: web server 192.168.2.3] --- ASA
  ASA --- OUT[Outside 0: R1, outside host]
  OUT -.->|http to 209.165.200.227| DMZ
```

| Device | Interface / address | Gateway |
|---|---|---|
| ASA G1/3 (dmz, level 70) | 192.168.2.1/24 | — |
| DMZ server | 192.168.2.3/24 (public 209.165.200.227) | 192.168.2.1 |

## Steps

1. ==**Open Practical 13 and save a copy**== as `practical14.pkt`.
   → **You should see:** all links green.
2. ==**Add the DMZ server.**== Place a **Server**, connect it to ASA G1/3 (Straight-Through), and set 192.168.2.3 / 255.255.255.0, gateway 192.168.2.1. Check Services → HTTP is On.
   → **You should see:** a red link until Step 3.
3. ==**Configure the DMZ interface.**== ⭐
   ```text
   enable
   configure terminal
   interface g1/3
    nameif dmz
    security-level 70
    ip address 192.168.2.1 255.255.255.0
    no shutdown
   exit
   ```
   → **You should see:** the link turn green.
4. ==**Publish the server with static NAT.**== ⭐
   ```text
   object network dmz-server
    host 192.168.2.3
    nat (dmz,outside) static 209.165.200.227
   exit
   ```
   → **You should see:** no error.
5. ==**Test from outside before the ACL.**== Outside host: `ping 209.165.200.227`.
   → **You should see:** it fails: traffic from level 0 to level 70 is blocked by default.
6. ==**Permit only ping and web to the DMZ server.**== ⭐
   ```text
   access-list OUTSIDE-DMZ extended permit icmp any host 192.168.2.3
   access-list OUTSIDE-DMZ extended permit tcp any host 192.168.2.3 eq www
   ```
   → **You should see:** no error. Note: ASA ACLs use the server's **real** address.
7. ==**Apply the ACL inbound on the outside interface.**== ⭐
   ```text
   access-group OUTSIDE-DMZ in interface outside
   end
   ```
   → **You should see:** `CCNAS-ASA#`.
8. ==**Test from outside.**== Outside host: `ping 209.165.200.227` and Web Browser `http://209.165.200.227`.
   → **You should see:** replies, and the server's web page.
9. ==**Test the other directions.**== Outside host: `ping 192.168.1.3` (PC-B). PC-B: `ping 192.168.2.3`. DMZ server: `ping 192.168.1.3`.
   → **You should see:** outside → inside fails; inside → DMZ replies; DMZ → inside fails.
10. ==**Save.**== `write memory`; File → Save.
    → **You should see:** `[OK]`.

## Verify it worked

- The outside host reaches the web server only through 209.165.200.227 (ping and web), and never reaches PC-B.
- `show xlate` shows the static translation 192.168.2.3 ↔ 209.165.200.227; `show access-list OUTSIDE-DMZ` shows hit counts.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
CCNAS-ASA# show access-list OUTSIDE-DMZ
access-list OUTSIDE-DMZ; 2 elements
access-list OUTSIDE-DMZ line 1 extended permit icmp any host 192.168.2.3 (hitcnt=4)
access-list OUTSIDE-DMZ line 2 extended permit tcp any host 192.168.2.3 eq www (hitcnt=2)
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| Outside host still cannot reach the server | ACL uses the public address 209.165.200.227 | ASA ACLs use the real address: `host 192.168.2.3` |
| ACL exists but has no hits | `access-group` missing or on the wrong interface | `access-group OUTSIDE-DMZ in interface outside` |
| DMZ link stays red | `no shutdown` missing or wrong port | Check `show interface ip brief` |
| Web page times out but ping works | HTTP service off on the server, or `eq www` line missing | Turn HTTP on; check the ACL |
| PC-B can no longer reach the outside | The new ACL was applied to the inside interface by mistake | Remove it: `no access-group OUTSIDE-DMZ in interface inside` |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; Practical 13 ASA topology plus a server.
- **Diagram:** inside, DMZ and outside on the ASA (above).
- **Main steps:** `nameif dmz`, `security-level 70` on G1/3; object `dmz-server` with `nat (dmz,outside) static 209.165.200.227`; `access-list OUTSIDE-DMZ` permitting ICMP and `www` to 192.168.2.3; `access-group OUTSIDE-DMZ in interface outside`; tests in all directions.
- **Output:** web page from outside, ping results and ACL hit counts.
- **Conclusion:** the DMZ server was published to the outside with static NAT and protected by an ACL, while the inside network stayed unreachable from outside and from the DMZ.

> [!example]- Full configuration (reference)
> ```text
> interface g1/3
>  nameif dmz
>  security-level 70
>  ip address 192.168.2.1 255.255.255.0
>  no shutdown
> object network dmz-server
>  host 192.168.2.3
>  nat (dmz,outside) static 209.165.200.227
> access-list OUTSIDE-DMZ extended permit icmp any host 192.168.2.3
> access-list OUTSIDE-DMZ extended permit tcp any host 192.168.2.3 eq www
> access-group OUTSIDE-DMZ in interface outside
> ```

## Why it works

- ==The DMZ's level 70 sits between inside (100) and outside (0)==: inside may reach the DMZ, but the DMZ may not start connections to inside.
- ==Static NAT gives the server a fixed public address==, so outside users can find it while its real address stays private.
- ==Traffic from a lower to a higher level needs an ACL==; OUTSIDE-DMZ opens only ping and web to one host, a least-privilege hole in a default-deny wall.

## Try it

Allow the outside host to reach the DMZ server by FTP too. Which single ACL line do you add, and where?

## Viva questions

1. What is a DMZ? *A separate zone for public servers between the inside and outside networks.*
2. Why level 70 for the DMZ? *Below inside (100) so the DMZ cannot reach inside by default; above outside (0).*
3. Static versus dynamic NAT? *Static maps one real address to one fixed public address; dynamic shares a pool or interface address.*
4. Why do ASA ACLs use the real IP? *Since ASA 8.3, access rules are checked against real (untranslated) addresses.*
5. What does `access-group … in interface outside` do? *Applies the ACL to traffic entering the outside interface.*
6. Can a hacked DMZ server attack the inside network here? *Not by default: DMZ (70) to inside (100) is blocked.*

## Sources

- Cisco, *Cisco ASA Series Firewall CLI Configuration Guide*: NAT and access rules (verify exact titles for your ASA version).
- Cisco Networking Academy, CCNA Security Packet Tracer activity: Configure ASA Basic Settings and Firewall Using CLI, DMZ part (verify).
