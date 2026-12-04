---
id: vlan-security-practical
title: "Practical 10: VLAN Security"
subject: security-in-computing
unit: 3
type: practical
practical: 10
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, Catalyst 2960 Switch Software Configuration Guide: VLANs and Trunks (verify exact title for your IOS version)"
  - "Cisco Networking Academy, CCNA Security Packet Tracer activity: Configure VLANs and Trunking security (verify)"
---

## Aim

To segment a network with VLANs and secure the trunk and unused ports, so that staff and student traffic stay separate and VLAN hopping is prevented.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later.
- **File:** none; you build a new two-switch lab. Save it as `practical10.pkt`.
- **Revise:** what a VLAN and a trunk are; [[zones-of-trust]] (segmentation); [[network-device-security]] Q5.

## Diagram

```mermaid
flowchart LR
  accTitle: Topology for VLAN security
  accDescr: Switches S1 and S2 are joined by a trunk on G0/1 carrying VLAN 10 for staff and VLAN 20 for students, with VLAN 99 as the native VLAN. Each switch has one staff PC and one student PC.
  ST1[Staff1 VLAN 10] --- S1[S1]
  SD1[Student1 VLAN 20] --- S1
  S1 ===|trunk G0/1, native 99| S2[S2]
  S2 --- ST2[Staff2 VLAN 10]
  S2 --- SD2[Student2 VLAN 20]
```

| PC | Switch port | VLAN | Address /24 |
|---|---|---|---|
| Staff1 · Staff2 | S1 Fa0/1 · S2 Fa0/1 | 10 STAFF | 192.168.10.11 · .12 |
| Student1 · Student2 | S1 Fa0/11 · S2 Fa0/11 | 20 STUDENTS | 192.168.20.11 · .12 |

## Steps

1. ==**Build the lab.**== Two **2960** switches, four PCs. Cable S1 G0/1–S2 G0/1 (Cross-Over) and the PCs as in the table. Set the PC addresses; name the switches S1 and S2.
   → **You should see:** all links green.
2. ==**Create the VLANs on both switches.**== ⭐
   ```text
   configure terminal
   vlan 10
    name STAFF
   vlan 20
    name STUDENTS
   vlan 99
    name NATIVE
   vlan 999
    name BLACKHOLE
   exit
   ```
   → **You should see:** `show vlan brief` lists VLANs 10, 20, 99 and 999.
3. ==**Assign PC ports as fixed access ports.**== On both switches:
   ```text
   interface fa0/1
    switchport mode access
    switchport access vlan 10
   interface fa0/11
    switchport mode access
    switchport access vlan 20
   exit
   ```
   → **You should see:** `show vlan brief` shows Fa0/1 in VLAN 10 and Fa0/11 in VLAN 20.
4. ==**Secure the trunk on S1.**== ⭐
   ```text
   interface g0/1
    switchport mode trunk
    switchport trunk native vlan 99
    switchport trunk allowed vlan 10,20,99
    switchport nonegotiate
   exit
   ```
   → **You should see:** `%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered …`. **Expected** until S2 matches.
5. ==**Secure the trunk on S2 the same way.**== Use the Step 4 commands on S2.
   → **You should see:** the mismatch messages stop.
6. ==**Shut unused ports into the black-hole VLAN.**== ⭐ On both switches:
   ```text
   interface range fa0/2 - 10 , fa0/12 - 24 , g0/2
    switchport mode access
    switchport access vlan 999
    shutdown
   end
   ```
   → **You should see:** the unused ports listed as `administratively down`.
7. ==**Check the trunk.**== ⭐ `show interfaces trunk` on S1.
   → **You should see:** Mode `on`, Native vlan `99`, VLANs allowed `10,20,99`.
8. ==**Test the segmentation.**== Staff1: `ping 192.168.10.12`, then `ping 192.168.20.12`.
   → **You should see:** the first ping replies (same VLAN across the trunk); the second fails (different VLAN, no router).
9. ==**Save.**== `copy running-config startup-config` on both; File → Save.
   → **You should see:** `Building configuration... [OK]`.

## Verify it worked

- Staff PCs reach each other and student PCs reach each other, but staff cannot reach students.
- `show interfaces trunk` shows native VLAN 99, allowed VLANs 10, 20, 99, mode `on` (no negotiation).

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
S1# show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      99

Port        Vlans allowed on trunk
Gig0/1      10,20,99
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `%CDP-4-NATIVE_VLAN_MISMATCH` keeps repeating | Native VLAN differs on the two trunk ends | Set `switchport trunk native vlan 99` on both |
| `Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.` | Seen on switches that support two trunk types | Enter `switchport trunk encapsulation dot1q` first (not needed on the 2960) |
| `% Invalid input` on `switchport nonegotiate` | Port not yet set to `mode trunk` (or `mode access`) | Set the mode first |
| Staff1 cannot reach Staff2 | VLAN 10 not created on both switches, or not allowed on the trunk | Check `show vlan brief` and `show interfaces trunk` on both |
| A PC in use stopped working after Step 6 | Its port was included in the unused range | `no shutdown` and set its correct VLAN |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; two 2960 switches, four PCs.
- **Diagram:** S1–S2 trunk with staff and student VLANs (above).
- **Main steps:** create VLANs 10, 20, 99, 999; `switchport mode access` and `switchport access vlan` on PC ports; trunk with `switchport trunk native vlan 99`, `switchport trunk allowed vlan 10,20,99`, `switchport nonegotiate`; unused ports into VLAN 999 and `shutdown`; test pings.
- **Output:** `show interfaces trunk` and the ping results.
- **Conclusion:** VLANs separated staff and student traffic; the trunk and unused ports were secured against VLAN hopping and rogue connections.

> [!example]- Full configuration (reference)
> ```text
> ! S1 and S2 (identical)
> vlan 10
>  name STAFF
> vlan 20
>  name STUDENTS
> vlan 99
>  name NATIVE
> vlan 999
>  name BLACKHOLE
> interface fa0/1
>  switchport mode access
>  switchport access vlan 10
> interface fa0/11
>  switchport mode access
>  switchport access vlan 20
> interface g0/1
>  switchport mode trunk
>  switchport trunk native vlan 99
>  switchport trunk allowed vlan 10,20,99
>  switchport nonegotiate
> interface range fa0/2 - 10 , fa0/12 - 24 , g0/2
>  switchport mode access
>  switchport access vlan 999
>  shutdown
> ```

## Why it works

- ==VLANs split one switch into separate broadcast domains==; without a router, devices in different VLANs cannot talk.
- ==Fixed access ports and `nonegotiate` stop an attacker's PC from negotiating a trunk== (switch spoofing) and reaching every VLAN.
- ==A native VLAN that no PC uses (99) blocks double-tagging VLAN hopping==, and limiting allowed VLANs keeps the trunk to what is needed.
- Unused ports, shut and parked in VLAN 999, give a plugged-in intruder nothing.

## Try it

Add a router on a stick (router G0/0 to S1 G0/2 as a trunk, subinterfaces for VLANs 10 and 20). Staff and students can now reach each other. How would you let staff reach students but not the reverse? (Hint: an ACL on the subinterfaces.)

## Viva questions

1. What is a VLAN? *A logical group of switch ports forming a separate broadcast domain.*
2. What is a trunk? *A link carrying several VLANs, tagged with 802.1Q.*
3. What is VLAN hopping? *Reaching another VLAN's traffic without a router, by switch spoofing or double tagging.*
4. Why change the native VLAN? *Double tagging relies on the native VLAN; an unused native VLAN defeats it.*
5. What does `switchport nonegotiate` do? *Stops DTP, so trunks cannot be negotiated by an attacker.*
6. Why a black-hole VLAN? *Unused ports are isolated in a VLAN with no service, as well as shut down.*

## Sources

- Cisco, *Catalyst 2960 Switch Software Configuration Guide*: VLANs and VLAN trunks (verify exact title for your IOS version).
- Cisco Networking Academy, CCNA Security Packet Tracer activity on VLAN and trunk security (verify).
