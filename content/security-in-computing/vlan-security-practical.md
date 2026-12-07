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

To segment the head-office network with VLANs and secure the trunk and unused ports, so that staff and student traffic stay separate and VLAN hopping is prevented.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later.
- **File:** **Base B** (`base-B.pkt`, see [[lab-network]]). If you do not have it, do Step 1 of [[layer2-security-practical]] first. **Save As** `practical10.pkt`.
- **Revise:** what a VLAN and a trunk are; [[zones-of-trust]] (segmentation); [[network-device-security]] Q5; [[cisco-cli-basics]].

## Diagram

```mermaid
flowchart LR
  accTitle: Topology for VLAN security
  accDescr: Head-office switches S1 and S2 are joined by two trunk links, Fa0/23 and Fa0/24, carrying VLAN 1 for the existing head-office devices, VLAN 10 for staff and VLAN 20 for students, with VLAN 99 as the native VLAN. Each switch gets one staff PC and one student PC.
  R1[R1, PC-A, server: VLAN 1] --- S1[S1]
  ST1[Staff1 VLAN 10 Fa0/11] --- S1
  SD1[Student1 VLAN 20 Fa0/12] --- S1
  S1 ===|trunk Fa0/23-24, native 99| S2[S2]
  S2 --- ST2[Staff2 VLAN 10 Fa0/11]
  S2 --- SD2[Student2 VLAN 20 Fa0/12]
  S2 --- PCB[PC-B VLAN 1 Fa0/18]
```

| New PC | Switch port | VLAN | Address /24 |
|---|---|---|---|
| Staff1 · Staff2 | S1 Fa0/11 · S2 Fa0/11 | 10 STAFF | 192.168.10.11 · .12 |
| Student1 · Student2 | S1 Fa0/12 · S2 Fa0/12 | 20 STUDENTS | 192.168.20.11 · .12 |

PC-A, the server, R1 and PC-B stay in VLAN 1 (192.168.1.0/24), untouched.

## Steps

**Setup (Step 1): add the four PCs.** The security part starts at Step 2.

1. ==**Add the PCs.**== Open `base-B.pkt`, **Save As** `practical10.pkt`. Add four PCs, cable them as in the table (Straight-Through) and set the addresses (no gateway).
   → **You should see:** all links green.
2. ==**Create the VLANs on S1 and S2.**== ⭐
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
3. ==**Assign the new PC ports as fixed access ports.**== On both switches:
   ```text
   interface fa0/11
    switchport mode access
    switchport access vlan 10
   interface fa0/12
    switchport mode access
    switchport access vlan 20
   exit
   ```
   → **You should see:** `show vlan brief` shows Fa0/11 in VLAN 10 and Fa0/12 in VLAN 20.
4. ==**Secure the trunk on S1.**== ⭐
   ```text
   interface range fa0/23 - 24
    switchport mode trunk
    switchport trunk native vlan 99
    switchport trunk allowed vlan 1,10,20,99
    switchport nonegotiate
   exit
   ```
   → **You should see:** `%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered …`. **Expected** until S2 matches.
5. ==**Secure the trunk on S2 the same way.**== Use the Step 4 commands on S2.
   → **You should see:** the mismatch messages stop.
6. ==**Shut unused ports into the black-hole VLAN.**== ⭐ On S2 only (its used ports are all known: Fa0/11, 12, 18, 23, 24):
   ```text
   interface range fa0/1 - 10 , fa0/13 - 17 , fa0/19 - 22 , g0/1 - 2
    switchport mode access
    switchport access vlan 999
    shutdown
   end
   ```
   → **You should see:** the unused ports listed as `administratively down`.
7. ==**Check the trunk.**== ⭐ `show interfaces trunk` on S1.
   → **You should see:** Mode `on`, Native vlan `99`, VLANs allowed `1,10,20,99`.
8. ==**Test the segmentation.**== Staff1: `ping 192.168.10.12`, then `ping 192.168.20.12`. PC-B: `ping 192.168.1.3`.
   → **You should see:** the first and third pings reply (same VLAN across the trunk); the second fails (different VLAN, no router).
9. ==**Save.**== `copy running-config startup-config` on both; File → Save.
   → **You should see:** `Building configuration... [OK]`.

## Verify it worked

- Staff PCs reach each other and student PCs reach each other, but staff cannot reach students; PC-B still reaches PC-A.
- `show interfaces trunk` shows native VLAN 99, allowed VLANs 1, 10, 20, 99, mode `on` (no negotiation).

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
S1# show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Fa0/23      on           802.1q         trunking      99
Fa0/24      on           802.1q         trunking      99

Port        Vlans allowed on trunk
Fa0/23      1,10,20,99
Fa0/24      1,10,20,99
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `%CDP-4-NATIVE_VLAN_MISMATCH` keeps repeating | Native VLAN differs on the two trunk ends | Set `switchport trunk native vlan 99` on both |
| `Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.` | Seen on switches that support two trunk types | Enter `switchport trunk encapsulation dot1q` first (not needed on the 2960) |
| `% Invalid input` on `switchport nonegotiate` | Port not yet set to `mode trunk` (or `mode access`) | Set the mode first |
| Staff1 cannot reach Staff2 | VLAN 10 not created on both switches, or not allowed on the trunk | Check `show vlan brief` and `show interfaces trunk` on both |
| PC-B can no longer reach PC-A | VLAN 1 left out of `allowed vlan` | Use `allowed vlan 1,10,20,99` on both trunk ends |
| A PC in use stopped working after Step 6 | Its port was in the unused range | `no shutdown` and set its correct VLAN |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; Base B plus four PCs.
- **Diagram:** S1–S2 trunk with staff and student VLANs beside the head-office VLAN 1 (above).
- **Main steps:** create VLANs 10, 20, 99, 999; `switchport mode access` and `switchport access vlan` on Fa0/11–12; trunk Fa0/23–24 with `switchport trunk native vlan 99`, `switchport trunk allowed vlan 1,10,20,99`, `switchport nonegotiate`; unused S2 ports into VLAN 999 and `shutdown`; test pings.
- **Output:** `show interfaces trunk` and the ping results.
- **Conclusion:** VLANs separated staff and student traffic; the trunk and unused ports were secured against VLAN hopping and rogue connections.

> [!example]- Full configuration (reference)
> ```text
> ! S1 and S2
> vlan 10
>  name STAFF
> vlan 20
>  name STUDENTS
> vlan 99
>  name NATIVE
> vlan 999
>  name BLACKHOLE
> interface fa0/11
>  switchport mode access
>  switchport access vlan 10
> interface fa0/12
>  switchport mode access
>  switchport access vlan 20
> interface range fa0/23 - 24
>  switchport mode trunk
>  switchport trunk native vlan 99
>  switchport trunk allowed vlan 1,10,20,99
>  switchport nonegotiate
> ! S2 only
> interface range fa0/1 - 10 , fa0/13 - 17 , fa0/19 - 22 , g0/1 - 2
>  switchport mode access
>  switchport access vlan 999
>  shutdown
> ```

## Why it works

- ==VLANs split one switch into separate broadcast domains==; without a router, devices in different VLANs cannot talk.
- ==Fixed access ports and `nonegotiate` stop an attacker's PC from negotiating a trunk== (switch spoofing) and reaching every VLAN.
- ==A native VLAN that no PC uses (99) blocks double-tagging VLAN hopping==, and limiting allowed VLANs keeps the trunk to what is needed.
- Unused ports, shut and parked in VLAN 999, give a plugged-in intruder nothing.

| What you see or type | Meaning |
|---|---|
| `vlan 10` + `name STAFF` | Create VLAN number 10; the name is only a label |
| `192.168.10.x`, `192.168.20.x` | Each VLAN gets its own subnet, as if it were a separate LAN |
| No gateway on the new PCs | There is no router for these VLANs, so they cannot leave their VLAN |
| VLAN `1` | The default VLAN; the existing head-office devices stay in it |
| `99` NATIVE | Untagged traffic on the trunk goes here; no PC uses it |
| `999` BLACKHOLE | A VLAN with nothing in it, for unused ports |
| `switchport mode access` | The port belongs to one VLAN and never becomes a trunk |
| `switchport mode trunk` | The port carries many VLANs, each frame tagged with its VLAN number |
| `802.1q` | The tagging standard; a 4-byte tag holds the VLAN number |
| `allowed vlan 1,10,20,99` | Only these VLANs may cross the trunk |
| `nonegotiate` | Turn off DTP, the protocol switches use to agree on trunking |
| Mode `on` | The trunk is fixed, not negotiated |
| `NATIVE_VLAN_MISMATCH` | CDP noticed the two ends disagree on the native VLAN |
| `administratively down` | Shut down by a command, not by a fault |

## Try it

Add a router on a stick (a router's G0/0 to S1 as a trunk, subinterfaces for VLANs 10 and 20). Staff and students can now reach each other. How would you let staff reach students but not the reverse? (Hint: an ACL on the subinterfaces.)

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
