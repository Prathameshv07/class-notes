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

To secure the head-office switches by fixing the root bridge, protecting STP with PortFast, BPDU guard and root guard, and preventing CAM table overflow and rogue devices with port security.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later.
- **File:** **Base A** (`practical4.pkt`). Step 1 turns it into **Base B** of the [[lab-network]] (switch S2 and PC-B added under R1); Practical 10 also starts from Base B.
- **Revise:** what STP does (stops loops by blocking a redundant link; the root bridge is the centre of the tree); the MAC address table (CAM); [[network-device-security]] Q5–Q6; [[cisco-cli-basics]].

## Diagram

```mermaid
flowchart LR
  accTitle: Topology for Layer 2 security
  accDescr: In the head office, switch S1 connects to router R1, PC-A and the server. A new switch S2 connects to S1 with two links, Fa0/23 and Fa0/24, and PC-B connects to S2. S1 is made the root bridge.
  R1[R1 192.168.1.1] --- S1[S1: root bridge]
  PCA[PC-A .3 Fa0/1] --- S1
  SRV[Server .5 Fa0/2] --- S1
  S1 ===|Fa0/23 and Fa0/24| S2[S2]
  S2 --- PCB[PC-B 192.168.1.4 Fa0/18]
```

| New device | Port | Address / gateway |
|---|---|---|
| S2 | Fa0/23, Fa0/24 to S1 Fa0/23, Fa0/24 | — |
| PC-B | S2 Fa0/18 | 192.168.1.4 /24 · 192.168.1.1 |

## Steps

**Setup (Step 1): make Base B.** The security part starts at Step 2.

1. ==**Build Base B.**== Open `practical4.pkt`, **File → Save As** `base-B.pkt`. Add a **2960** switch and a PC. Cable S1 Fa0/23–S2 Fa0/23 and S1 Fa0/24–S2 Fa0/24 (Copper Cross-Over), PC-B to S2 Fa0/18 (Straight-Through). On S2: `enable`, `configure terminal`, `hostname S2`, `end`. Give PC-B 192.168.1.4 /24, gateway 192.168.1.1. Ping 192.168.1.1 from PC-B, then save and **Save As** `practical9.pkt`.
   → **You should see:** after about 30 seconds one S1–S2 link shows an amber dot (STP blocked it to stop a loop), and the ping replies.

**The point of the practical (Steps 2–9).**

2. ==**Check who is root now.**== On S1: `show spanning-tree`.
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
   interface range fa0/23 - 24
    spanning-tree guard root
   end
   ```
   → **You should see:** no error.
5. ==**Enable PortFast and BPDU guard on host ports.**== ⭐ On S1 use `fa0/1 - 2` (PC-A, server); on S2 use `fa0/1 - 22` (every port except the links to S1).
   ```text
   configure terminal
   interface range fa0/1 - 22
    switchport mode access
    spanning-tree portfast
    spanning-tree bpduguard enable
   end
   ```
   → **You should see:** a warning that PortFast should be used only on ports to hosts. This is expected.
6. ==**Turn on port security on S2 Fa0/18.**== ⭐
   ```text
   configure terminal
   interface fa0/18
    switchport port-security
    switchport port-security maximum 1
    switchport port-security mac-address sticky
    switchport port-security violation shutdown
   end
   ```
   → **You should see:** no error.
7. ==**Let the switch learn PC-B's address.**== From PC-B: `ping 192.168.1.1`. On S2: `show port-security interface fa0/18`.
   → **You should see:** replies; `Port Status : Secure-up` and `Sticky MAC Addresses : 1`.
8. ==**Test a rogue device.**== Delete PC-B's cable, add a laptop (192.168.1.10 /24) on S2 Fa0/18 and ping 192.168.1.1 from it.
   → **You should see:** `%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred …` and the port shuts down (red).
9. ==**Test BPDU guard.**== Connect a spare 2960 switch to S2 Fa0/10.
   → **You should see:** `%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port FastEthernet0/10 with BPDU Guard enabled. Disabling port.`
10. ==**Restore and save.**== Remove the laptop and spare switch; reconnect PC-B. On S2 Fa0/18: `shutdown`, then `no shutdown`. `copy running-config startup-config` on S1 and S2; File → Save.
    → **You should see:** Fa0/18 green again, PC-B pings 192.168.1.1, and `[OK]`.

## Verify it worked

- `show spanning-tree` on S1: `This bridge is the root`.
- `show port-security interface fa0/18` on S2: secure, maximum 1, violation mode Shutdown; any other device on the port shuts it down.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
S2# show port-security interface fa0/18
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
| `Command rejected: FastEthernet0/18 is a dynamic port.` | Port security needs a fixed access port | Enter `switchport mode access` first |
| Port stays red after a violation or BPDU guard | Port is in **err-disabled** state | Remove the cause, then `shutdown` and `no shutdown` on that port |
| S1 is still not root | Command typed on S2, or wrong VLAN number | `spanning-tree vlan 1 root primary` on S1; check `show spanning-tree` |
| `Sticky MAC Addresses : 0` | No traffic from PC-B yet | Ping from PC-B first (Step 7) |
| S1–S2 links go down after Step 5 | PortFast/BPDU guard put on Fa0/23–24 | Use them only on host ports, never on switch-to-switch links |
| PC-B cannot ping 192.168.1.1 in Step 1 | Wrong gateway, or R1 not reachable from S1 | Check PC-B's settings; ping from PC-A to confirm Base A still works |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; Base A plus a 2960 switch (S2) and PC-B.
- **Diagram:** head-office switches S1 and S2 with two links, PC-A, server and PC-B (above).
- **Main steps:** `spanning-tree vlan 1 root primary` on S1; `spanning-tree guard root` on S1 Fa0/23–24; `spanning-tree portfast` and `spanning-tree bpduguard enable` on host ports; `switchport port-security` with `maximum 1`, `mac-address sticky`, `violation shutdown` on S2 Fa0/18; tests with a rogue laptop and a rogue switch.
- **Output:** `show spanning-tree` on S1, `show port-security interface fa0/18` on S2, and the violation messages.
- **Conclusion:** the root bridge was fixed and protected, a rogue switch was blocked by BPDU guard, and port security stopped an unknown device and CAM table overflow.

> [!example]- Full configuration (reference)
> ```text
> ! S1
> spanning-tree vlan 1 root primary
> interface range fa0/23 - 24
>  spanning-tree guard root
> interface range fa0/1 - 2
>  switchport mode access
>  spanning-tree portfast
>  spanning-tree bpduguard enable
> ! S2
> hostname S2
> interface range fa0/1 - 22
>  switchport mode access
>  spanning-tree portfast
>  spanning-tree bpduguard enable
> interface fa0/18
>  switchport port-security
>  switchport port-security maximum 1
>  switchport port-security mac-address sticky
>  switchport port-security violation shutdown
> ```

## Why it works

- ==Setting the root bridge stops an attacker's switch from becoming root== and pulling traffic through itself; root guard blocks any port that hears a better root claim.
- ==PortFast lets host ports come up at once; BPDU guard shuts a host port that receives STP messages==, which only a switch would send.
- ==Port security limits which and how many MAC addresses a port accepts.== A CAM overflow attack floods fake MAC addresses to fill the switch's table so it floods traffic everywhere; with a maximum of 1, the port shuts down instead.

| What you see or type | Meaning |
|---|---|
| Two links S1–S2 (Fa0/23, Fa0/24) | Deliberate redundancy, so STP has a loop to break |
| Amber dot on one link | That port is **blocking**: kept as a spare, carries no traffic |
| `vlan 1` | STP runs per VLAN; all head-office ports are in the default VLAN 1 |
| `root primary` | Lower S1's priority (to 24576) so it wins the root election |
| Default priority `32768` | Every switch starts equal, so the lowest MAC address wins by chance |
| `This bridge is the root` | S1 won the election |
| `guard root` | If a better root claim arrives on this port, block the port |
| `range fa0/1 - 22` | The same commands on ports 1 to 22 at once |
| `portfast` | Skip the ~30-second STP wait on a host port |
| `bpduguard enable` | Disable the port if a BPDU (STP message from a switch) arrives |
| `maximum 1` | Only one MAC address allowed on the port |
| `mac-address sticky` | The first MAC learned is saved into the configuration |
| `violation shutdown` | On a wrong MAC, disable the port (err-disabled); other modes: `restrict`, `protect` |
| `Secure-up` | Port security on and the port working |
| `Security Violation Count` | How many times a wrong device was seen |
| `PSECURE_VIOLATION` / `BLOCK_BPDUGUARD` | Severity 2 (critical) messages for a rogue device and a rogue switch |

## Try it

Change S2 Fa0/18 to `violation restrict`. Repeat Step 8. Does the port stay up? What happens to the rogue laptop's traffic and to the violation count?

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
