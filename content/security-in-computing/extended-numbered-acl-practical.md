---
id: extended-numbered-acl-practical
title: "Practical 5: Extended Numbered ACLs"
subject: security-in-computing
unit: 2
type: practical
practical: 5
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, Security Configuration Guide: Access Control Lists (verify exact title for your IOS version)"
  - "Cisco Networking Academy, CCNA Security Packet Tracer activity: Configuring Extended ACLs (verify)"
---

## Aim

To configure, apply and verify an extended numbered ACL that lets a remote LAN reach only web and ping on a server, and blocks its other traffic to the server LAN.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later.
- **File:** **Base A** (`practical4.pkt`, see [[lab-network]]). Save As `practical5.pkt`; never overwrite the base.
- **Logins:** R1 console **Admin1 / admin1pa55**, enable secret **ciscoenpa55**.
- **Revise:** wildcard masks in [[ip-addressing-and-subnet-masks]] (Q7); [[authorization]] (default deny).

## Diagram

```mermaid
flowchart LR
  accTitle: Topology and policy for the extended ACL
  accDescr: PC-C on the 192.168.3.0 network sends traffic through R3, R2 and R1. ACL 100 inbound on R3's LAN interface permits web and ping to the server 192.168.1.5, denies all other traffic to the 192.168.1.0 network, and permits everything else.
  PCC[PC-C 192.168.3.3] -->|ACL 100 in on R3 G0/0| R3[R3] --> R2[R2] --> R1[R1]
  R1 --> SRV[Server 192.168.1.5: web and ping allowed]
  R1 --> PCA[PC-A 192.168.1.3: blocked]
```

## Steps

1. ==**Open Practical 4 and save a copy**== as `practical5.pkt`.
   → **You should see:** all links green.
2. ==**Check the server's services.**== Server → Services: **HTTP** and **FTP** On (default).
   → **You should see:** both switched on.
3. ==**Test before the ACL.**== From PC-C: `ping 192.168.1.3`, `ping 192.168.1.5`, Web Browser `http://192.168.1.5`, and `ftp 192.168.1.5` (user `cisco`, password `cisco`, then `quit`).
   → **You should see:** all four work.
4. ==**Permit web and ping to the server.**== ⭐ On R3:
   ```text
   configure terminal
   access-list 100 permit tcp 192.168.3.0 0.0.0.255 host 192.168.1.5 eq www
   access-list 100 permit icmp 192.168.3.0 0.0.0.255 host 192.168.1.5 echo
   ```
   → **You should see:** no message.
5. ==**Deny the rest of the server LAN, then permit everything else.**==
   ```text
   access-list 100 deny ip 192.168.3.0 0.0.0.255 192.168.1.0 0.0.0.255
   access-list 100 permit ip any any
   ```
   → **You should see:** no message.
6. ==**Apply ACL 100 inbound on R3's LAN interface.**== ⭐
   ```text
   interface g0/0
    ip access-group 100 in
   end
   ```
   → **You should see:** `R3#`.
7. ==**Repeat the four tests from PC-C.**==
   → **You should see:** web page loads; ping to .5 replies; ping to .3 gives `Reply from 192.168.3.1: Destination host unreachable.`; FTP times out.
8. ==**See which rule matched.**== ⭐ On R3: `show access-lists`.
   → **You should see:** match counters such as `(12 match(es))` on the rules your tests hit.
9. ==**Save.**== `copy running-config startup-config`; File → Save.
   → **You should see:** `Building configuration... [OK]`.

## Verify it worked

- From PC-C: web and ping to 192.168.1.5 work; ping to PC-A and FTP to the server fail.
- `show ip interface g0/0` on R3 shows `Inbound access list is 100`.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
R3# show access-lists
Extended IP access list 100
    10 permit tcp 192.168.3.0 0.0.0.255 host 192.168.1.5 eq www (12 match(es))
    20 permit icmp 192.168.3.0 0.0.0.255 host 192.168.1.5 echo (4 match(es))
    30 deny ip 192.168.3.0 0.0.0.255 192.168.1.0 0.0.0.255 (8 match(es))
    40 permit ip any any
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `% Invalid input detected at '^' marker.` on `ip access-group 100 in` | Typed in global configuration | Enter `interface g0/0` first |
| No matches; nothing changes | Wrong interface or direction | `show ip interface g0/0` must show `Inbound access list is 100` |
| Web and ping to the server also blocked | `deny` line entered before the `permit` lines | `no access-list 100`, then re-enter in the order of Steps 4–5 |
| PC-C cannot reach anything beyond R3 | `permit ip any any` missing (implicit deny) | Add it |
| `no access-list 100 permit …` deleted the whole list | Numbered ACLs delete as a whole | Re-enter; to remove one line use `ip access-list extended 100`, then `no 20` |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; Practical 4 topology.
- **Diagram:** ACL 100 inbound on R3 G0/0 (above).
- **Main steps:** test first; `access-list 100 permit tcp … host 192.168.1.5 eq www`; `permit icmp … echo`; `deny ip 192.168.3.0 0.0.0.255 192.168.1.0 0.0.0.255`; `permit ip any any`; `ip access-group 100 in` on G0/0; verify with tests and `show access-lists`.
- **Output:** test results and `show access-lists` with match counts.
- **Conclusion:** the extended ACL allowed only web and ping from the remote LAN to the server and blocked its other traffic to the server LAN.

> [!example]- Full configuration (reference)
> ```text
> ! R3
> access-list 100 permit tcp 192.168.3.0 0.0.0.255 host 192.168.1.5 eq www
> access-list 100 permit icmp 192.168.3.0 0.0.0.255 host 192.168.1.5 echo
> access-list 100 deny ip 192.168.3.0 0.0.0.255 192.168.1.0 0.0.0.255
> access-list 100 permit ip any any
> interface g0/0
>  ip access-group 100 in
> ```

## Why it works

- ==Extended ACLs match source, destination, protocol and port==, so "web to one server" can be allowed while everything else is blocked.
- ==The router checks lines top to bottom and stops at the first match==; every ACL ends with an invisible `deny any`, which is why `permit ip any any` is needed.
- ==Extended ACLs go close to the source== (R3), so unwanted traffic is dropped before it crosses the network.

| What you see or type | Meaning |
|---|---|
| `100` | ACL number; 100–199 (and 2000–2699) mean **extended** |
| `permit` / `deny` | Allow or drop matching packets |
| `tcp`, `icmp`, `ip` | Protocol to match; `ip` matches every protocol |
| `192.168.3.0 0.0.0.255` | Source: the whole branch LAN (wildcard for a /24) |
| `host 192.168.1.5` | Destination: exactly one address (the server) |
| `eq www` | Destination port equal to 80 (HTTP) |
| `echo` | ICMP echo request: the "ping" packet itself |
| `any` | Any address |
| `ip access-group 100 in` | Apply ACL 100 to packets **entering** this interface |
| FTP user `cisco` / `cisco` | Packet Tracer server's default FTP login |
| `10`, `20`, `30`, `40` | Sequence numbers the router gives each line |
| `(12 match(es))` | How many packets that line has matched so far |
| `Reply from 192.168.3.1: Destination host unreachable.` | R3 dropped the packet and told PC-C so |
| `Inbound access list is 100` | ACL 100 is active in the `in` direction |

## Try it

Allow FTP from PC-C's LAN to the server too, without allowing ping to PC-A. Where must the new line go? (Hint: `ip access-list extended 100`, then `25 permit tcp … eq ftp`.)

## Viva questions

1. Standard versus extended ACL? *Standard matches source only; extended matches source, destination, protocol and port.*
2. Extended ACL number ranges? *100–199 and 2000–2699.*
3. What is a wildcard mask? *0 = must match, 1 = ignore; 0.0.0.255 matches a /24.*
4. What is the implicit deny? *An invisible `deny any` at the end of every ACL.*
5. Where are extended ACLs placed? *Close to the source.*
6. What does `eq www` mean? *Destination port 80.*

## Sources

- Cisco, *Security Configuration Guide: Access Control Lists* for IOS (verify exact title for your IOS version).
- Cisco Networking Academy, CCNA Security Packet Tracer activity: Configuring Extended ACLs (verify).
