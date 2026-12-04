---
id: layer2-security-practical
title: "Practical 9: Layer 2 Security (Root Bridge, STP Protection, Port Security)"
subject: security-in-computing
unit: 3
type: practical
practical: 9
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, Catalyst 2960 Switch Software Configuration Guide: STP, Optional STP Features, Port Security (verify exact titles for your IOS version)"
  - "Cisco Networking Academy, CCNA Security Packet Tracer activity: Layer 2 Security (verify)"
---

## Aim

To secure a switched network by fixing the root bridge, protecting STP with PortFast, BPDU guard and root guard, and preventing CAM table overflow and rogue devices with port security.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later.
- **File:** none; you build a new two-switch lab. Save it as `practical9.pkt`.
- **Revise:** what STP does (stops loops by blocking redundant links; the root bridge is the centre of the tree); MAC address table (CAM); [[network-device-security]] Q5–Q6.

## Diagram

```mermaid
flowchart LR
  accTitle: Topology for Layer 2 security
  accDescr: Switch S1 connects to switch S2 with two redundant links. PC1 and PC2 connect to S1, and PC3 connects to S2. S1 is made the root bridge.
  PC1[PC1 192.168.10.11] --- S1[S1: root bridge]
  PC2[PC2 192.168.10.12] --- S1
  S1 ===|G0/1 and G0/2| S2[S2]
  S2 --- PC3[PC3 192.168.10.13]
```

| Device | Port | Address |
|---|---|---|
| PC1 · PC2 | S1 Fa0/1 · S1 Fa0/2 | 192.168.10.11 · .12 /24 |
| PC3 | S2 Fa0/1 | 192.168.10.13 /24 |

## Steps

1. ==**Build the lab.**== Two **2960** switches (S1, S2) and three PCs. Cable S1 G0/1–S2 G0/1 and S1 G0/2–S2 G0/2 (Copper Cross-Over), and the PCs as in the table (Straight-Through). Set the PC addresses.
   → **You should see:** after about 30 seconds, one of the two switch links shows an amber dot: STP has blocked it to stop a loop.
2. ==**Name the switches and check who is root now.**== On each: `enable`, `configure terminal`, `hostname S1` (or S2), `end`; then `show spanning-tree`.
   → **You should see:** the root is whichever switch has the lowest MAC address, chosen by chance.
3. ==**Make S1 the root bridge.**== ⭐
   ```text
   configure terminal
   spanning-tree vlan 1 root primary
   end
   ```
   → **You should see:** `show spanning-tree` on S1 now says `This bridge is the root`.
4. ==**Protect the root with root guard on S1's links to S2.**==
   ```text
   configure terminal
   interface range g0/1 - 2
    spanning-tree guard root
   end
   ```
   → **You should see:** no error.
5. ==**Enable PortFast and BPDU guard on PC ports**== (S1 Fa0/1–2 and S2 Fa0/1). ⭐ S1 shown:
   ```text
   configure terminal
   interface range fa0/1 - 2
    switchport mode access
    spanning-tree portfast
    spanning-tree bpduguard enable
   end
   ```
   → **You should see:** a warning that PortFast should be used only on ports to hosts. This is expected.
6. ==**Turn on port security on S2 Fa0/1.**== ⭐
   ```text
   configure terminal
   interface fa0/1
    switchport port-security
    switchport port-security maximum 1
    switchport port-security mac-address sticky
    switchport port-security violation shutdown
   end
   ```
   → **You should see:** no error.
7. ==**Let the switch learn PC3's address.**== From PC3: `ping 192.168.10.11`. Then on S2: `show port-security interface fa0/1`.
   → **You should see:** replies; `Port Status : Secure-up` and `Sticky MAC Addresses : 1`.
8. ==**Test a rogue device.**== Delete PC3's cable, add a new PC (192.168.10.14) on S2 Fa0/1, and ping 192.168.10.11 from it.
   → **You should see:** `%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred …` and the port shuts down (red).
9. ==**Test BPDU guard.**== Connect a spare switch to S1 Fa0/2 instead of PC2.
   → **You should see:** `%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port FastEthernet0/2 with BPDU Guard enabled. Disabling port.`
10. ==**Restore and save.**== Reconnect PC3 and PC2; on each disabled port: `shutdown`, then `no shutdown`. Then `copy running-config startup-config` on both switches; File → Save.
    → **You should see:** the ports green again and `Building configuration... [OK]`.

## Verify it worked

- `show spanning-tree` on S1: `This bridge is the root`.
- `show port-security interface fa0/1` on S2: secure, maximum 1, violation mode Shutdown; a different device on the port shuts it down.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
S2# show port-security interface fa0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Sticky MAC Addresses       : 1
Security Violation Count   : 0
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `Command rejected: FastEthernet0/1 is a dynamic port.` | Port security needs a fixed access port | Enter `switchport mode access` first |
| Port stays red after a violation or BPDU guard | Port is in **err-disabled** state | Remove the cause, then `shutdown` and `no shutdown` on that port |
| S1 is still not root | Command typed on S2, or wrong VLAN number | `spanning-tree vlan 1 root primary` on S1; check `show spanning-tree` |
| `Sticky MAC Addresses : 0` | No traffic from PC3 yet | Ping from PC3 first (Step 7) |
| A link between switches goes down after Step 5 | PortFast/BPDU guard put on a switch-to-switch port | Use them only on PC ports (Fa0/1–2), never on G0/1–2 |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; two 2960 switches, three PCs.
- **Diagram:** S1 and S2 with redundant links and the PCs (above).
- **Main steps:** `spanning-tree vlan 1 root primary` on S1; `spanning-tree guard root` on S1's switch links; `spanning-tree portfast` and `spanning-tree bpduguard enable` on PC ports; `switchport port-security` with `maximum 1`, `mac-address sticky`, `violation shutdown` on S2 Fa0/1; test with a rogue PC and a rogue switch.
- **Output:** `show spanning-tree` on S1 and `show port-security interface fa0/1` on S2; the violation messages.
- **Conclusion:** the root bridge was fixed and protected, rogue switches were blocked by BPDU guard, and port security stopped unknown devices and CAM table overflow.

> [!example]- Full configuration (reference)
> ```text
> ! S1
> spanning-tree vlan 1 root primary
> interface range g0/1 - 2
>  spanning-tree guard root
> interface range fa0/1 - 2
>  switchport mode access
>  spanning-tree portfast
>  spanning-tree bpduguard enable
> ! S2
> interface fa0/1
>  switchport mode access
>  spanning-tree portfast
>  spanning-tree bpduguard enable
>  switchport port-security
>  switchport port-security maximum 1
>  switchport port-security mac-address sticky
>  switchport port-security violation shutdown
> ```

## Why it works

- ==Setting the root bridge stops an attacker's switch from becoming root== and pulling traffic through itself; root guard blocks any port that hears a better root claim.
- ==PortFast lets PC ports come up at once; BPDU guard shuts a PC port that receives STP messages==, which only a switch would send.
- ==Port security limits which and how many MAC addresses a port accepts.== A CAM overflow attack floods fake MAC addresses to fill the switch's table so it floods traffic everywhere; with a maximum of 1, the port shuts down instead.

## Try it

Change S2 Fa0/1 to `violation restrict`. Repeat Step 8. Does the port stay up? What happens to the rogue PC's traffic and to the violation count?

## Viva questions

1. What is the root bridge? *The switch at the centre of the spanning tree; all paths are calculated from it.*
2. Why set it manually? *So an attacker's or misconfigured switch cannot take over and redirect traffic.*
3. PortFast versus BPDU guard? *PortFast skips STP waiting on host ports; BPDU guard disables such a port if it receives BPDUs.*
4. What is root guard? *Blocks a port that receives superior BPDUs claiming to be root.*
5. What is a CAM table overflow attack? *Flooding fake MAC addresses until the switch floods all traffic like a hub.*
6. Port security violation modes? *Shutdown, restrict, protect.*
7. What is a sticky MAC address? *A learned MAC address saved into the configuration as allowed.*

## Sources

- Cisco, *Catalyst 2960 Switch Software Configuration Guide*: STP, Optional STP Features, Port Security (verify exact titles for your IOS version).
- Cisco Networking Academy, CCNA Security Packet Tracer activity: Layer 2 Security (verify).
