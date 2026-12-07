---
id: zone-based-firewall-practical
title: "Practical 7: Zone-Based Policy Firewall"
subject: security-in-computing
unit: 2
type: practical
practical: 7
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, Security Configuration Guide: Zone-Based Policy Firewall (verify exact title for your IOS version)"
  - "Cisco Networking Academy, CCNA Security Packet Tracer activity: Configuring a Zone-Based Policy Firewall (ZPF) (verify)"
---

## Aim

To configure a Zone-Based Policy Firewall on a router so that inside hosts can start connections outward, while connections started from outside into the inside zone are blocked.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later.
- **File:** **Base A** (`practical4.pkt`, see [[lab-network]]). The firewall goes on **R3**, the branch router.
- **Logins:** R3 SSH **SSHadmin / ciscosshpa55**; R1 console **Admin1 / admin1pa55**.
- **Revise:** [[zones-of-trust]] and stateful inspection in [[firewalls]].

## Diagram

```mermaid
flowchart LR
  accTitle: Zone-based firewall on R3
  accDescr: R3 places its LAN interface G0/0 in IN-ZONE and its WAN interface G0/1 in OUT-ZONE. Traffic started from IN-ZONE to OUT-ZONE is inspected and allowed, and replies return. Traffic started from OUT-ZONE to IN-ZONE is dropped.
  PCC[PC-C in IN-ZONE, G0/0] -->|inspected, allowed| R3[R3 firewall]
  R3 -->|OUT-ZONE, G0/1| NET[R2, R1, PC-A, server]
  NET -.->|new connections dropped| R3
```

## Steps

1. ==**Open Practical 4 and save a copy**== as `practical7.pkt`. Then PC-A: `ping 192.168.3.3`.
   → **You should see:** replies; after the firewall this must fail.
2. ==**Enable the security licence on R3, then save and reload.**== Answer `yes` at `ACCEPT? [yes/no]:` and press Enter at `Proceed with reload? [confirm]`.
   ```text
   configure terminal
   license boot module c2900 technology-package securityk9
   end
   copy running-config startup-config
   reload
   ```
   → **You should see:** `% use 'write' command to make license boot config take effect on next boot`, then R3 restarts. `show version` now lists `securityk9` in the `security` row.
3. ==**Create the two zones.**== ⭐
   ```text
   enable
   configure terminal
   zone security IN-ZONE
   exit
   zone security OUT-ZONE
   exit
   ```
   → **You should see:** the prompt `R3(config-sec-zone)#` inside each zone.
4. ==**Choose the traffic: an ACL and a class map.**==
   ```text
   access-list 101 permit ip 192.168.3.0 0.0.0.255 any
   class-map type inspect match-all IN-NET-CLASS-MAP
    match access-group 101
   exit
   ```
   → **You should see:** `R3(config-cmap)#`, then `R3(config)#`.
5. ==**Choose the action: a policy map that inspects it.**== ⭐
   ```text
   policy-map type inspect IN-2-OUT-PMAP
    class type inspect IN-NET-CLASS-MAP
     inspect
    exit
   exit
   ```
   → **You should see:** `R3(config-pmap-c)#`, then `R3(config)#`.
6. ==**Choose the direction: a zone pair with the policy attached.**== ⭐
   ```text
   zone-pair security IN-2-OUT-ZPAIR source IN-ZONE destination OUT-ZONE
    service-policy type inspect IN-2-OUT-PMAP
   exit
   ```
   → **You should see:** `R3(config-sec-zone-pair)#`, then `R3(config)#`.
7. ==**Put both interfaces into their zones.**== ⭐
   ```text
   interface g0/0
    zone-member security IN-ZONE
   interface g0/1
    zone-member security OUT-ZONE
   end
   ```
   → **You should see:** `R3#`.
8. ==**Test inside to outside.**== PC-C: `ping 192.168.1.3`, and Web Browser `http://192.168.1.5`.
   → **You should see:** replies, and the web page loads.
9. ==**Test outside to inside.**== PC-A: `ping 192.168.3.3`.
   → **You should see:** `Request timed out.` four times.
10. ==**Save.**== `copy running-config startup-config` on R3; File → Save.
    → **You should see:** `Building configuration... [OK]`.

## Verify it worked

- PC-C reaches the outside; PC-A cannot start a ping to PC-C.
- With PC-C's web page open, `show policy-map type inspect zone-pair sessions` on R3 shows an established session from 192.168.3.3 to 192.168.1.5 port 80.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
Zone-pair: IN-2-OUT-ZPAIR
  Service-policy inspect : IN-2-OUT-PMAP
    Class-map: IN-NET-CLASS-MAP (match-all)
      Inspect
        Established Sessions
         Session ... (192.168.3.3:1025)=>(192.168.1.5:80) http SIS_OPEN
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `% Invalid input detected at '^' marker.` on `zone security` | Licence not active yet | Do Step 2 including the reload; check `show version` |
| R3 lost its configuration after reload | Not saved before `reload` | Always `copy running-config startup-config` first |
| PC-C reaches nothing | Only one interface in a zone (zoned ↔ unzoned traffic is dropped) | Put both G0/0 and G0/1 in zones; check `show zone security` |
| PC-C still blocked with both zones set | Zone pair reversed, policy not attached, or wrong ACL 101 | `show zone-pair security` must show source IN-ZONE, destination OUT-ZONE |
| Error at `class type inspect IN-NET-CLASS-MAP` | Class map name differs | Names are case-sensitive; check `show class-map type inspect` |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; Practical 4 topology; security licence on R3.
- **Diagram:** IN-ZONE and OUT-ZONE on R3 (above).
- **Main steps:** enable `securityk9` and reload; `zone security IN-ZONE` / `OUT-ZONE`; ACL 101 and `class-map type inspect`; `policy-map type inspect` with `inspect`; `zone-pair security … source IN-ZONE destination OUT-ZONE` with the service policy; `zone-member security` on G0/0 and G0/1.
- **Output:** test results and the inspected session.
- **Conclusion:** the stateful zone-based firewall allowed connections started inside and blocked connections started outside.

> [!example]- Full configuration (reference)
> ```text
> ! R3 (after the securityk9 licence and reload)
> zone security IN-ZONE
> zone security OUT-ZONE
> access-list 101 permit ip 192.168.3.0 0.0.0.255 any
> class-map type inspect match-all IN-NET-CLASS-MAP
>  match access-group 101
> policy-map type inspect IN-2-OUT-PMAP
>  class type inspect IN-NET-CLASS-MAP
>   inspect
> zone-pair security IN-2-OUT-ZPAIR source IN-ZONE destination OUT-ZONE
>  service-policy type inspect IN-2-OUT-PMAP
> interface g0/0
>  zone-member security IN-ZONE
> interface g0/1
>  zone-member security OUT-ZONE
> ```

## Why it works

- ==Zones group interfaces; a class map picks traffic; a policy map picks the action; a zone pair picks the direction.==
- ==`inspect` makes the firewall stateful==: it remembers connections PC-C starts and lets only their replies back in.
- ==Traffic between two different zones is dropped unless a zone pair allows it.==

| What you see or type | Meaning |
|---|---|
| `license boot module c2900 technology-package securityk9` | Turn on the 2911's security feature set (needed for the firewall) |
| `% use 'write' command …` / `reload` | The licence takes effect only after saving and restarting |
| `IN-ZONE`, `OUT-ZONE` | Zone names you choose: branch LAN side and ISP side |
| `access-list 101 permit ip 192.168.3.0 0.0.0.255 any` | Selects traffic coming from the branch LAN |
| `class-map type inspect match-all` | A traffic class for the firewall; `match-all` = every `match` line must be true |
| `policy-map type inspect` + `inspect` | What to do with the class: track it statefully |
| `pass` / `drop` (other actions) | Allow one way without state / discard |
| `zone-pair … source IN-ZONE destination OUT-ZONE` | The policy applies to traffic **started** from inside going out |
| `zone-member security IN-ZONE` | Put this interface in that zone |
| `Session … (192.168.3.3:1025)=>(192.168.1.5:80)` | PC-C's temporary port 1025 talking to the server's web port 80 |
| `SIS_OPEN` | The session is open and being tracked |
| Self zone | The router itself; OSPF and SSH to R3 are allowed by default |

## Try it

Add an OUT-2-IN zone pair that inspects only ICMP from OUT-ZONE to IN-ZONE. Can PC-A now ping PC-C? Can it open a web page there?

## Viva questions

1. What is a zone-based policy firewall? *An IOS firewall applying inspection policies to traffic between zones of interfaces.*
2. Default action between two zones? *Drop, unless a zone pair allows it.*
3. `inspect`, `pass`, `drop`? *Stateful allow; one-way allow without state; discard.*
4. What is the self zone? *Traffic to and from the router itself; allowed by default.*
5. Why is stateful better than an ACL here? *Replies are allowed automatically without return rules.*
6. Why the security licence? *ZPF is in the securityk9 package on ISR G2 routers.*

## Sources

- Cisco, *Security Configuration Guide: Zone-Based Policy Firewall* for IOS (verify exact title for your IOS version).
- Cisco Networking Academy, CCNA Security Packet Tracer activity: Configuring a Zone-Based Policy Firewall (ZPF) (verify).
