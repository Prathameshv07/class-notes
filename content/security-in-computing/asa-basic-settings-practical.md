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

To configure a Cisco ASA firewall's basic settings: named interfaces with security levels, a default route, dynamic NAT for the inside network, and ICMP inspection.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later.
- **File:** none; you build a new ASA lab. Practicals 13 and 14 continue from it, so **save it as `practical12.pkt`**.
- **Revise:** [[firewalls]] (stateful inspection) and [[firewall-design-and-deployment]] (DMZ, default deny); what NAT does.
- **ASA prompts:** `ciscoasa>` → `enable` (press Enter for a blank password the first time) → `ciscoasa#` → `configure terminal`. If asked `Would you like to enable anonymous error reporting...?`, answer `N`.

## Diagram

```mermaid
flowchart LR
  accTitle: ASA basic topology
  accDescr: PC-B on the inside network 192.168.1.0/24 connects through switch S2 to the ASA's inside interface G1/2. The ASA's outside interface G1/1 connects to router R1, the ISP, which connects to an outside host at 172.16.3.3.
  PCB[PC-B inside 192.168.1.3] --- S2[S2] --- ASA[ASA 5506-X]
  ASA ---|outside G1/1 209.165.200.226/29| R1[R1 ISP 209.165.200.225]
  R1 --- H[Outside host 172.16.3.3]
```

| Device | Interface | Address | Gateway |
|---|---|---|---|
| ASA | G1/2 inside (level 100) · G1/1 outside (level 0) | 192.168.1.1/24 · 209.165.200.226/29 | — |
| R1 | G0/0 · G0/1 | 209.165.200.225/29 · 172.16.3.1/24 | — |
| PC-B | NIC | 192.168.1.3/24 | 192.168.1.1 |
| Outside host | NIC | 172.16.3.3/24 | 172.16.3.1 |

## Steps

1. ==**Build the lab.**== Place an **ASA 5506-X**, a **2911** router (R1), a **2960** switch (S2), PC-B and an outside PC. Cable as in the diagram (Straight-Through; ASA G1/1 to R1 G0/0). Address PC-B, the outside host and R1's interfaces (with `no shutdown`).
   → **You should see:** R1's links green; the ASA links stay red until Step 3.
2. ==**Set the ASA's name, domain and enable password.**==
   ```text
   enable
   configure terminal
   hostname CCNAS-ASA
   domain-name ccnasecurity.com
   enable password ciscoenpa55
   ```
   → **You should see:** the prompt `CCNAS-ASA(config)#`.
3. ==**Configure the inside and outside interfaces with security levels.**== ⭐
   ```text
   interface g1/2
    nameif inside
    security-level 100
    ip address 192.168.1.1 255.255.255.0
    no shutdown
   interface g1/1
    nameif outside
    security-level 0
    ip address 209.165.200.226 255.255.255.248
    no shutdown
   exit
   ```
   → **You should see:** the ASA links turn green. (After `nameif outside`, the ASA sets level 0 by itself.)
4. ==**Add a default route to the ISP.**== ⭐
   ```text
   route outside 0.0.0.0 0.0.0.0 209.165.200.225
   ```
   → **You should see:** no error. `ping 209.165.200.225` from the ASA now succeeds.
5. ==**Translate the inside network to the outside address (dynamic PAT).**== ⭐
   ```text
   object network inside-net
    subnet 192.168.1.0 255.255.255.0
    nat (inside,outside) dynamic interface
   exit
   ```
   → **You should see:** no error.
6. ==**Test before inspection.**== PC-B: `ping 172.16.3.3`.
   → **You should see:** `Request timed out.` The request goes out, but the ASA drops the ICMP replies because nothing allowed them back.
7. ==**Turn on ICMP inspection.**== ⭐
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
   → **You should see:** no error (Packet Tracer may report that the policy already exists; that is fine).
8. ==**Test again and check the translation.**== PC-B: `ping 172.16.3.3`; then on the ASA: `show xlate`.
   → **You should see:** replies; a translation from 192.168.1.3 to 209.165.200.226.
9. ==**Test from outside.**== Outside host: `ping 192.168.1.3`.
   → **You should see:** it fails. Outside cannot start connections inward.
10. ==**Save.**== On the ASA: `write memory`; File → Save As `practical12.pkt`.
    → **You should see:** `[OK]`.

## Verify it worked

- `show nameif` lists `inside` (100) and `outside` (0).
- PC-B can ping the outside host; `show xlate` shows the PAT translation; the outside host cannot reach PC-B.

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
| Interfaces stay red | `no shutdown` missing, or wrong port | Check `show interface ip brief` |
| PC-B's ping fails even after Step 7 | NAT missing, or no default route | Check `show nat` and `show route` |
| Ping works from the ASA but not from PC-B | PC-B's gateway is wrong | Gateway must be 192.168.1.1 |
| `ERROR: Policy map global_policy is already configured as a service policy` | The default policy exists | Ignore; the `inspect icmp` line is still added |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; ASA 5506-X, 2911 router, 2960 switch, two PCs.
- **Diagram:** inside, ASA, outside ISP and host (above).
- **Main steps:** `nameif inside` / `security-level 100` and `nameif outside` / `security-level 0` with addresses; `route outside 0.0.0.0 0.0.0.0 209.165.200.225`; object `inside-net` with `nat (inside,outside) dynamic interface`; `inspect icmp` in `global_policy`; tests.
- **Output:** `show nameif`, `show xlate`, ping results.
- **Conclusion:** the ASA allowed inside users out through NAT and inspection while blocking connections started from outside.

> [!example]- Full configuration (reference)
> ```text
> hostname CCNAS-ASA
> domain-name ccnasecurity.com
> enable password ciscoenpa55
> interface g1/2
>  nameif inside
>  security-level 100
>  ip address 192.168.1.1 255.255.255.0
>  no shutdown
> interface g1/1
>  nameif outside
>  security-level 0
>  ip address 209.165.200.226 255.255.255.248
>  no shutdown
> route outside 0.0.0.0 0.0.0.0 209.165.200.225
> object network inside-net
>  subnet 192.168.1.0 255.255.255.0
>  nat (inside,outside) dynamic interface
> class-map inspection_default
>  match default-inspection-traffic
> policy-map global_policy
>  class inspection_default
>   inspect icmp
> service-policy global_policy global
> ```

## Why it works

- ==Security levels (0–100) set default trust: traffic may flow from a higher level to a lower one, but not the reverse, unless allowed.==
- ==Dynamic PAT (`dynamic interface`) hides all inside hosts behind the outside address==, so the internet never sees private addresses.
- The ASA is stateful for TCP and UDP, but ==ICMP replies are dropped unless ICMP inspection tracks the ping== and lets its reply back.

## Try it

Remove `inspect icmp` (`no inspect icmp` under the class). Can PC-B still open a web page on an outside server? Why does web work when ping does not?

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
