---
id: asa-basic-settings-practical
title: "Practical 12: Cisco ASA Basic Settings (Security Levels, Routing, NAT, Inspection)"
subject: security-in-computing
unit: 4
type: practical
practical: 12
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, Cisco ASA Series General Operations CLI Configuration Guide (verify exact title for your ASA version)"
  - "Cisco Networking Academy, CCNA Security Packet Tracer activity: Configure ASA Basic Settings and Firewall Using CLI (verify)"
---

## Aim

To replace the branch router with a Cisco ASA firewall and configure its basic settings: named interfaces with security levels, a default route, dynamic NAT for the inside network, and ICMP inspection.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later.
- **File:** **Base A** (`practical4.pkt`). **Save As** `practical12.pkt`. Saved at the end, this file is **Base C** of the [[lab-network]]; Practicals 13 and 14 start from it.
- **Revise:** [[firewalls]] (stateful inspection) and [[firewall-design-and-deployment]] (DMZ, default deny); what NAT does; [[ospf-basics]] (network statements, passive interfaces).
- **ASA prompts:** `ciscoasa>` → `enable` (press Enter for a blank password the first time) → `ciscoasa#` → `configure terminal`. If asked `Would you like to enable anonymous error reporting...?`, answer `N`.

## Diagram

```mermaid
flowchart LR
  accTitle: Base C topology with the ASA at the branch
  accDescr: The branch router R3 is replaced by an ASA. PC-C on the inside network 192.168.3.0/24 connects through switch S3 to the ASA's inside interface G1/2. The ASA's outside interface G1/1 connects to the ISP router R2 on 209.165.200.224/29. R2 connects to head-office router R1 and PC-A, which now play the outside world.
  PCC[PC-C inside 192.168.3.3] --- S3[S3] --- ASA[ASA 5506-X]
  ASA ---|outside G1/1 .226 /29| R2[R2 ISP G0/2 .225]
  R2 ---|10.1.1.0/30| R1[R1] --- PCA[PC-A 192.168.1.3: outside host]
```

| Device | Interface | Address | Gateway |
|---|---|---|---|
| ASA | G1/2 inside (level 100) · G1/1 outside (level 0) | 192.168.3.1/24 · 209.165.200.226/29 | — |
| R2 | G0/2 (changed) | 209.165.200.225/29 | — |
| PC-C · PC-A | NIC (unchanged) | 192.168.3.3/24 · 192.168.1.3/24 | 192.168.3.1 · 192.168.1.1 |

## Steps

**Setup (Steps 1–2): swap R3 for the ASA.** The firewall work starts at Step 3.

1. ==**Put the ASA in R3's place.**== Open `practical4.pkt`, **Save As** `practical12.pkt`. Delete R3. Place an **ASA 5506-X**; cable ASA G1/2 to S3 (where R3 was) and ASA G1/1 to R2 G0/2 (Copper Straight-Through).
   → **You should see:** red links on the ASA until Step 4.
2. ==**Re-point R2 to the ASA.**== On R2 (password `ciscoenpa55` if asked):
   ```text
   enable
   configure terminal
   interface g0/2
    ip address 209.165.200.225 255.255.255.248
   router ospf 1
    no network 10.2.2.0 0.0.0.3 area 0
    network 209.165.200.224 0.0.0.7 area 0
    passive-interface g0/2
   end
   ```
   → **You should see:** no error; R1's `show ip route` soon lists `O 209.165.200.224/29`.

**The point of the practical (Steps 3–10).**

3. ==**Set the ASA's name, domain and enable password.**==
   ```text
   enable
   configure terminal
   hostname CCNAS-ASA
   domain-name ccnasecurity.com
   enable password ciscoenpa55
   ```
   → **You should see:** the prompt `CCNAS-ASA(config)#`.
4. ==**Configure the inside and outside interfaces with security levels.**== ⭐
   ```text
   interface g1/2
    nameif inside
    security-level 100
    ip address 192.168.3.1 255.255.255.0
    no shutdown
   interface g1/1
    nameif outside
    security-level 0
    ip address 209.165.200.226 255.255.255.248
    no shutdown
   exit
   ```
   → **You should see:** the ASA links turn green. (After `nameif outside`, the ASA sets level 0 by itself.)
5. ==**Add a default route to the ISP.**== ⭐
   ```text
   route outside 0.0.0.0 0.0.0.0 209.165.200.225
   ```
   → **You should see:** no error. `ping 209.165.200.225` from the ASA now succeeds.
6. ==**Translate the inside network to the outside address (dynamic PAT).**== ⭐
   ```text
   object network inside-net
    subnet 192.168.3.0 255.255.255.0
    nat (inside,outside) dynamic interface
   exit
   ```
   → **You should see:** no error.
7. ==**Test before inspection.**== PC-C: `ping 192.168.1.3`.
   → **You should see:** `Request timed out.` The request goes out, but the ASA drops the ICMP replies because nothing allowed them back.
8. ==**Turn on ICMP inspection.**== ⭐
   ```text
   class-map inspection_default
    match default-inspection-traffic
   exit
   policy-map global_policy
    class inspection_default
     inspect icmp
   exit
   exit
   service-policy global_policy global
   ```
   → **You should see:** no error (Packet Tracer may say the policy already exists; that is fine).
9. ==**Test again and check the translation.**== PC-C: `ping 192.168.1.3`; then on the ASA: `show xlate`.
   → **You should see:** replies; a translation from 192.168.3.3 to 209.165.200.226.
10. ==**Test from outside.**== PC-A: `ping 192.168.3.3`.
    → **You should see:** it fails. Outside cannot start connections inward.
11. ==**Save Base C.**== On the ASA: `write memory`; on R2: `copy running-config startup-config`; File → Save.
    → **You should see:** `[OK]`.

## Verify it worked

- `show nameif` lists `inside` (100) and `outside` (0).
- PC-C can ping PC-A; `show xlate` shows the PAT translation; PC-A cannot reach PC-C.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
CCNAS-ASA# show nameif
Interface                Name                     Security
GigabitEthernet1/1       outside                    0
GigabitEthernet1/2       inside                   100
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `ERROR: % Invalid input detected at '^' marker.` on IOS-style commands | ASA syntax differs from routers (for example `route outside …`, not `ip route`) | Type the commands exactly as in the steps |
| An error about the DHCP pool when setting 192.168.3.1 | The ASA's factory DHCP pool is on 192.168.1.x | `no dhcpd enable inside`, then retry the address (Practical 13 makes a new pool) |
| Interfaces stay red | `no shutdown` missing, or wrong port | Check `show interface ip brief` |
| PC-C's ping fails even after Step 8 | NAT missing, no default route, or R1 has no route to 209.165.200.224/29 | Check `show nat`, `show route`, and Step 2 on R2 |
| Ping works from the ASA but not from PC-C | PC-C's gateway is wrong | Gateway must be 192.168.3.1 |
| `ERROR: Policy map global_policy is already configured as a service policy` | The default policy exists | Ignore; the `inspect icmp` line is still added |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; Base A with an ASA 5506-X in place of R3.
- **Diagram:** inside, ASA, ISP and outside host (above).
- **Main steps:** R2 G0/2 readdressed and advertised in OSPF; `nameif inside` / `security-level 100` and `nameif outside` / `security-level 0` with addresses; `route outside 0.0.0.0 0.0.0.0 209.165.200.225`; object `inside-net` with `nat (inside,outside) dynamic interface`; `inspect icmp` in `global_policy`; tests.
- **Output:** `show nameif`, `show xlate`, ping results.
- **Conclusion:** the ASA allowed inside users out through NAT and inspection while blocking connections started from outside.

> [!example]- Full configuration (reference)
> ```text
> ! R2
> interface g0/2
>  ip address 209.165.200.225 255.255.255.248
> router ospf 1
>  no network 10.2.2.0 0.0.0.3 area 0
>  network 209.165.200.224 0.0.0.7 area 0
>  passive-interface g0/2
> ! ASA
> hostname CCNAS-ASA
> domain-name ccnasecurity.com
> enable password ciscoenpa55
> interface g1/2
>  nameif inside
>  security-level 100
>  ip address 192.168.3.1 255.255.255.0
>  no shutdown
> interface g1/1
>  nameif outside
>  security-level 0
>  ip address 209.165.200.226 255.255.255.248
>  no shutdown
> route outside 0.0.0.0 0.0.0.0 209.165.200.225
> object network inside-net
>  subnet 192.168.3.0 255.255.255.0
>  nat (inside,outside) dynamic interface
> class-map inspection_default
>  match default-inspection-traffic
> policy-map global_policy
>  class inspection_default
>   inspect icmp
> service-policy global_policy global
> ```

## Why it works

**What changed?** The branch is now protected by a dedicated firewall instead of a router. Head office (R1, PC-A) now plays "the internet" for the branch.

**Who may talk to whom?** ==Security levels (0–100) set default trust: traffic may flow from a higher level to a lower one, but not the reverse, unless allowed.==

**How do replies get back?** ==Dynamic PAT (`dynamic interface`) hides all inside hosts behind the outside address==, so the outside only ever sees 209.165.200.226. The ASA is stateful for TCP and UDP, but ==ICMP replies are dropped unless ICMP inspection tracks the ping== and lets its reply back.

| What you see or type | Meaning |
|---|---|
| `209.165.200.224/29` | Public addresses from the ISP: .225 R2, .226 ASA, .227 kept for the DMZ server (P14) |
| `255.255.255.248` / `0.0.0.7` | The /29 mask and its wildcard: 8 addresses, 6 usable |
| `no network 10.2.2.0 …` | The old R2–R3 link no longer exists |
| `passive-interface g0/2` | Advertise the /29 but send no OSPF to the ASA (it does not run OSPF here) |
| `O 209.165.200.224/29` on R1 | R1 learned the route, so it can return replies to the ASA's public address |
| `nameif inside` / `outside` | The interface's name, used in every ASA rule |
| `security-level 100` / `0` | Most trusted / least trusted |
| `route outside 0.0.0.0 0.0.0.0 209.165.200.225` | Default route: anything unknown goes out the outside interface to R2 |
| `object network inside-net` | A named object for the inside subnet |
| `nat (inside,outside) dynamic interface` | Traffic from inside to outside takes the outside interface's address (PAT) |
| `class-map inspection_default` / `match default-inspection-traffic` | The built-in class of common protocols |
| `policy-map global_policy` / `inspect icmp` | Add ICMP to the stateful inspection list |
| `service-policy global_policy global` | Apply the policy on all interfaces |
| `show xlate` | The current NAT translations |
| `Request timed out.` (Step 7) | Request left, reply blocked at the ASA |
| `write memory` | ASA version of `copy running-config startup-config` |

## Try it

Remove `inspect icmp` (`no inspect icmp` under the class). Can PC-C still open the web page on the head-office server (192.168.1.5)? Why does web work when ping does not?

## Viva questions

1. What is a security level on an ASA? *A trust value 0–100; traffic flows by default from higher to lower.*
2. Default levels of inside and outside? *Inside 100, outside 0.*
3. What does `nameif` do? *Gives the interface its name, used in all policies.*
4. What is dynamic PAT? *Many inside addresses share one outside address, distinguished by port.*
5. Why was `inspect icmp` needed? *Without it the ASA drops returning ICMP replies.*
6. ASA default route command? *`route outside 0.0.0.0 0.0.0.0 <next hop>`.*

## Sources

- Cisco, *Cisco ASA Series General Operations CLI Configuration Guide* (verify exact title for your ASA version).
- Cisco Networking Academy, CCNA Security Packet Tracer activity: Configure ASA Basic Settings and Firewall Using CLI (verify).
