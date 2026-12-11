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
  accTitle: OSPF MD5 authentication topology matching the Packet Tracer screenshot
  accDescr: PC0 (192.168.1.2) connects through Switch0 to R1. R1 connects to middle router R2 over 10.1.1.0/30. R2 connects to R3 over 11.2.2.0/30. R3 connects through Switch1 to PC1 (192.168.3.2). All routers use OSPF area 0.
  PC0[PC0<br/>192.168.1.2] --- SW0[Switch0] --- R1[R1]
  R1 ---|10.1.1.0/30| R2[R2]
  R2 ---|11.2.2.0/30| R3[R3]
  R3 --- SW1[Switch1] --- PC1[PC1<br/>192.168.3.2]
```

### Addressing table

| Device | Interface | IP address / mask | Default gateway |
|---|---|---|---|
| R1 (left router) | G0/0 | 192.168.1.1 /24 | — |
| R1 (left router) | G0/1 | 10.1.1.1 /30 | — |
| R2 (middle router) | G0/1 | 10.1.1.2 /30 | — |
| R2 (middle router) | G0/2 | 11.2.2.2 /30 | — |
| R3 (right router) | G0/2 | 11.2.2.1 /30 | — |
| R3 (right router) | G0/0 | 192.168.3.1 /24 | — |
| PC0 | NIC | 192.168.1.2 /24 | 192.168.1.1 |
| PC1 | NIC | 192.168.3.2 /24 | 192.168.3.1 |

**Important interface mapping from the screenshot:** R1 uses G0/1 for the R1–R2 link; R2 uses G0/1 toward R1 and G0/2 toward R3; R3 uses G0/2 toward R2. The LAN-facing interfaces are G0/0 on R1 and R3.

### Cabling and port table (from the screenshot)

The **dashed** lines in the screenshot are **Copper Cross-Over** cables (router to router). The **solid** lines are **Copper Straight-Through**.

| # | From (device · port) | To (device · port) | Cable |
|---|---|---|---|
| 1 | R1 · G0/1 | R2 · G0/1 | Copper Cross-Over (dashed) |
| 2 | R2 · G0/2 | R3 · G0/2 | Copper Cross-Over (dashed) |
| 3 | R1 · G0/0 | Switch0 · Gig0/1 | Copper Straight-Through |
| 4 | Switch0 · Gig0/2 | PC0 · Fa0 | Copper Straight-Through |
| 5 | R3 · G0/0 | Switch1 · Fa0/1 | Copper Straight-Through |
| 6 | Switch1 · Gig0/2 | PC1 · Fa0 | Copper Straight-Through |

**Name mapping:** Packet Tracer labels the devices Router0 (left), Router1 (middle) and Router2 (right). This practical calls them **R1**, **R2** and **R3**; you set those names with the `hostname` command, so no renaming in the GUI is needed. **The switches need no configuration.**

## Steps

**Part A: build the network (Steps 1–3).**

1. ==**Place the devices.**==
    - Bottom-left panel → **Network Devices → Routers** → drag a **2911** onto the workspace three times (left, middle, right).
    - **Network Devices → Switches** → drag a **2960** (2960-24TT) twice, one below the left router and one below the right router.
    - **End Devices** → drag a **PC** twice, one below each switch.

    → **You should see:** 3 routers, 2 switches, 2 PCs laid out like the screenshot. The 2911 already has the three ports G0/0, G0/1 and G0/2, so no extra module is needed.
2. ==**Cable the devices.**== Click **Connections** (the lightning-bolt icon, bottom-left). For each row of the cabling table above:
    - Choose the cable type (**Copper Cross-Over** is the dashed icon; **Copper Straight-Through** is the solid icon).
    - Click the first device, pick its port from the list, then click the second device and pick its port.

    → **You should see:** six links. The router ends show **red** dots (router ports are off until `no shutdown`). Switch ends turn amber, then green after about 30 seconds.
3. ==**Address the PCs.**== Click the PC → **Desktop → IP Configuration** → select **Static**, then fill in:
    - PC0: IPv4 Address `192.168.1.2`, Subnet Mask `255.255.255.0`, Default Gateway `192.168.1.1`.
    - PC1: IPv4 Address `192.168.3.2`, Subnet Mask `255.255.255.0`, Default Gateway `192.168.3.1`.

    **Check:** close the window, open **Desktop → Command Prompt** and type:
    ```text
    ipconfig
    ```
    → **You should see:** the IPv4 address, subnet mask and default gateway you just typed.

**Part B: configure the interfaces (Steps 4–6).** Pings to the router will not work until its interface is up.

4. ==**Configure R1 (left router).**== Click the router → **CLI** tab. If you see `Would you like to enter the initial configuration dialog? [yes/no]:`, type `no` and press Enter, then press Enter again at `Press RETURN to get started!`.
    ```text
    enable
    configure terminal
    hostname R1
    no ip domain-lookup
    interface g0/0
     ip address 192.168.1.1 255.255.255.0
     no shutdown
    exit
    interface g0/1
     ip address 10.1.1.1 255.255.255.252
     no shutdown
    exit
    end
    ```
    → **You should see:** `%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up`. The dot at R1's G0/0 turns green; the one at G0/1 stays red until R2 is configured.

    **Check on R1:**
    ```text
    show ip interface brief
    ```
    ```output
    Interface              IP-Address      OK? Method Status                Protocol
    GigabitEthernet0/0     192.168.1.1     YES manual up                    up
    GigabitEthernet0/1     10.1.1.1        YES manual down                  down
    GigabitEthernet0/2     unassigned      YES unset  administratively down down
    ```
    G0/1 is `down` for now because the other end (R2) is not on yet. **Check from PC0** (Command Prompt): `ping 192.168.1.1` → replies (the first may time out while the PC learns the router's address; the switch light must be green).
5. ==**Configure R2 (middle router).**== Same start (CLI tab, answer `no`).
    ```text
    enable
    configure terminal
    hostname R2
    no ip domain-lookup
    interface g0/1
     ip address 10.1.1.2 255.255.255.252
     no shutdown
    exit
    interface g0/2
     ip address 11.2.2.2 255.255.255.252
     no shutdown
    exit
    end
    ```
    → **You should see:** `%LINK-5-CHANGED … GigabitEthernet0/1, changed state to up`; the R1–R2 link turns green at both ends. The R2–R3 link stays red at R2's end.

    **Check on R2:**
    ```text
    show ip interface brief
    ping 10.1.1.1
    ```
    → **You should see:** G0/1 `up up` with `10.1.1.2`; G0/2 `down down` with `11.2.2.2` (until R3 is on). The ping shows `!!!!!` (or `.!!!!`: the first reply may be lost; 80–100 % success is fine).
6. ==**Configure R3 (right router).**==
    ```text
    enable
    configure terminal
    hostname R3
    no ip domain-lookup
    interface g0/2
     ip address 11.2.2.1 255.255.255.252
     no shutdown
    exit
    interface g0/0
     ip address 192.168.3.1 255.255.255.0
     no shutdown
    exit
    end
    ```
    → **You should see:** all link dots in the topology are now green.

    **Check on R3:**
    ```text
    show ip interface brief
    ping 11.2.2.2
    ```
    → **You should see:** G0/0 `192.168.3.1` and G0/2 `11.2.2.1`, both `up up`; ping `!!!!!`. **Check from PC1:** `ping 192.168.3.1` → replies.

    **Link-by-link check before OSPF** (this isolates cabling/addressing faults from OSPF faults): on R1 run `ping 10.1.1.2`; on R2 run `ping 11.2.2.1`. Both must succeed. If either fails, fix it now using the table under *Common errors and fixes*.

**Part C: configure OSPF (Steps 7–10).** Do R1, then R2, then R3.

7. ==**Start OSPF on R1.**==
    ```text
    configure terminal
    router ospf 1
     router-id 1.1.1.1
     network 192.168.1.0 0.0.0.255 area 0
     network 10.1.1.0 0.0.0.3 area 0
     passive-interface g0/0
    end
    ```
    → **You should see:** no message yet; R1 has no neighbour until R2 runs OSPF.

    **Check on R1:**
    ```text
    show ip protocols
    ```
    → **You should see** these lines (others omitted):
    ```output
    Routing Protocol is "ospf 1"
      Router ID 1.1.1.1
      Routing for Networks:
        192.168.1.0 0.0.0.255 area 0
        10.1.1.0 0.0.0.3 area 0
      Passive Interface(s):
        GigabitEthernet0/0
    ```
8. ==**Start OSPF on R2.**==
    ```text
    configure terminal
    router ospf 1
     router-id 2.2.2.2
     network 10.1.1.0 0.0.0.3 area 0
     network 11.2.2.0 0.0.0.3 area 0
    end
    ```
    → **You should see** (within about 40 seconds; use **Fast Forward Time** to skip the wait):
    ```output
    %OSPF-5-ADJCHG: Process 1, Nbr 1.1.1.1 on GigabitEthernet0/1 from LOADING to FULL, Loading Done
    ```

    **Check on R2:** `show ip ospf neighbor` → `1.1.1.1` in state `FULL/BDR` (or `FULL/DR`; the role can differ). `3.3.3.3` is not listed yet because R3 is not running OSPF.
9. ==**Start OSPF on R3.**==
    ```text
    configure terminal
    router ospf 1
     router-id 3.3.3.3
     network 11.2.2.0 0.0.0.3 area 0
     network 192.168.3.0 0.0.0.255 area 0
     passive-interface g0/0
    end
    ```
    → **You should see** (up to about 40 seconds):
    ```output
    %OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet0/2 from LOADING to FULL, Loading Done
    ```

    **Check the neighbours (run on each router):**
    ```text
    show ip ospf neighbor
    ```

    | Router | Neighbour IDs that must be `FULL` |
    |---|---|
    | R1 | `2.2.2.2` |
    | R2 | `1.1.1.1` and `3.3.3.3` |
    | R3 | `2.2.2.2` |

    **Check the learned routes (run on each router):**
    ```text
    show ip route ospf
    ```
    → **You should see** lines starting with `O` (metrics are the OSPF cost; each Gigabit hop adds 1):

    | Router | Learned OSPF routes (`O`) |
    |---|---|
    | R1 | `11.2.2.0/30` [110/2] via `10.1.1.2`; `192.168.3.0/24` [110/3] via `10.1.1.2` |
    | R2 | `192.168.1.0/24` [110/2] via `10.1.1.1`; `192.168.3.0/24` [110/2] via `11.2.2.1` |
    | R3 | `10.1.1.0/30` [110/2] via `11.2.2.2`; `192.168.1.0/24` [110/3] via `11.2.2.2` |
10. ==**Test the network before adding security.**== On PC0 (Command Prompt):
    ```text
    ping 192.168.3.2
    tracert 192.168.3.2
    ```
    → **You should see:** replies from `192.168.3.2` (the first request may time out; wait for the next ones). `tracert` lists four hops: `192.168.1.1`, `10.1.1.2`, `11.2.2.1`, `192.168.3.2`.

    **Baseline check:** on R1 run `show ip ospf interface g0/1`. The output has **no** authentication line yet. Save the project now as `practical1_before_md5.pkt` (File → Save As): if Step 11–13 go wrong, you can reopen this file instead of rebuilding.

    **If this ping fails, stop.** Do not add security to a network that is not working. Go back to the checks in Steps 4–9.

**Part D: the security part (Steps 11–16): enable MD5 on every router-to-router interface.** The key goes on **every interface that has an OSPF neighbour** (R1 G0/1; R2 G0/1 and G0/2; R3 G0/2). The LAN interfaces (G0/0) are passive and have no neighbours, so they need no key.

11. ==**Enable MD5 authentication on R1.**==
    ```text
    configure terminal
    interface g0/1
     ip ospf message-digest-key 1 md5 MD5pa55
    exit
    router ospf 1
     area 0 authentication message-digest
    end
    ```
    → **You should see** (within 40 seconds; use **Fast Forward Time**):
    ```output
    %OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet0/1 from FULL to DOWN, Neighbor Down: Dead timer expired
    ```
    This is **expected**: R2 has no key yet, so R1 ignores R2's messages.

    **Check on R1:**
    ```text
    show ip ospf interface g0/1
    show ip ospf neighbor
    ```
    → **You should see:** `Message digest authentication enabled` and `Youngest key id is 1`; the neighbour table is now **empty**.
12. ==**Enable MD5 authentication on R2** (both router-to-router interfaces).==
    ```text
    configure terminal
    interface g0/1
     ip ospf message-digest-key 1 md5 MD5pa55
    exit
    interface g0/2
     ip ospf message-digest-key 1 md5 MD5pa55
    exit
    router ospf 1
     area 0 authentication message-digest
    end
    ```
    → **You should see:** the R1–R2 neighbour comes back: `Nbr 1.1.1.1 on GigabitEthernet0/1 from LOADING to FULL, Loading Done`. Within 40 seconds the R2–R3 neighbour goes down: `Nbr 3.3.3.3 on GigabitEthernet0/2 from FULL to DOWN, Neighbor Down: Dead timer expired`. **Expected:** R3 has no key yet.

    **Check on R2:**
    ```text
    show ip ospf interface g0/1
    show ip ospf interface g0/2
    show ip ospf neighbor
    ```
    → **You should see:** `Message digest authentication enabled` and `Youngest key id is 1` for **both** interfaces; only `1.1.1.1` in the neighbour table.
13. ==**Enable MD5 authentication on R3.**==
    ```text
    configure terminal
    interface g0/2
     ip ospf message-digest-key 1 md5 MD5pa55
    exit
    router ospf 1
     area 0 authentication message-digest
    end
    ```
    → **You should see:** `Nbr 2.2.2.2 on GigabitEthernet0/2 from LOADING to FULL, Loading Done`. If it does not appear, use **Fast Forward Time** and wait up to 40 seconds.

    **Check on R3:**
    ```text
    show ip ospf interface g0/2
    show ip ospf neighbor
    ```
    → **You should see:** `Message digest authentication enabled`, `Youngest key id is 1`, and `2.2.2.2` in state `FULL`.
14. ==**Verify the whole network.**== Run the checks below on the router shown.

    | Router | Commands | Must show |
    |---|---|---|
    | R1 | `show ip ospf interface g0/1` · `show ip ospf neighbor` | MD5 enabled, key id 1 · `2.2.2.2` FULL |
    | R2 | `show ip ospf interface g0/1` · `show ip ospf interface g0/2` · `show ip ospf neighbor` | MD5 enabled, key id 1 on both · `1.1.1.1` and `3.3.3.3` FULL |
    | R3 | `show ip ospf interface g0/2` · `show ip ospf neighbor` | MD5 enabled, key id 1 · `2.2.2.2` FULL |
    | All | `show ip route ospf` | The same `O` routes as in Step 9 |

    **Extra cross-checks (any router):**
    ```text
    show ip ospf
    show running-config | include message-digest
    ```
    → **You should see:** under `Area BACKBONE(0)` the line `Area has message digest authentication`; and in the second command `ip ospf message-digest-key 1 md5 MD5pa55` once per router-to-router interface, plus `area 0 authentication message-digest`. If your Packet Tracer rejects the `|` filter, use `show running-config` and scroll.

    **Do not worry about this:** `show ip ospf interface g0/0` (R1 or R3) says `Message digest authentication enabled` and `No key configured, using default key id 0`. The area-wide command applies to that LAN interface too, but it is passive, so it never sends OSPF messages and needs no key.

    **Note:** the key is stored in plain text in `show running-config` (unless `service password-encryption` is on); anyone who can read the configuration can read the key.
15. ==**Test end-to-end connectivity.**== On PC0:
    ```text
    ping 192.168.3.2
    tracert 192.168.3.2
    ```
    Then on PC1: `ping 192.168.1.2`.

    → **You should see:** replies in both directions (the first request may time out) and the same four hops in `tracert`. Traffic flows, and OSPF now works only with neighbours that hold the key.
16. ==**Save.**== On each router (R1, R2, R3):
    ```text
    copy running-config startup-config
    ```
    Press Enter at `Destination filename [startup-config]?`.

    → **You should see:** `Building configuration... [OK]`. Then File → Save As → `practical1.pkt`.

## Verify it worked

- `show ip ospf interface g0/1` on R1; `g0/1` and `g0/2` on R2; `g0/2` on R3 all show **Message digest authentication enabled** and **Youngest key id is 1**.
- `show ip ospf neighbor` on R2 shows router IDs `1.1.1.1` and `3.3.3.3` in **FULL** state; R1 and R3 each show `2.2.2.2` in FULL.
- `show ip ospf` shows **Area has message digest authentication** on every router.
- PC0 (`192.168.1.2`) can ping PC1 (`192.168.3.2`) and the reverse.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
R2# show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.1           1   FULL/BDR        00:00:33    10.1.1.1        GigabitEthernet0/1
3.3.3.3           1   FULL/DR         00:00:37    11.2.2.1        GigabitEthernet0/2

Example only: DR/BDR roles and dead-time values can differ in your run.
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `% Invalid input detected at '^' marker.` | Typo, or wrong mode | Check the `^` position and the prompt |
| Router freezes on `Translating "…"...domain server` | A mistyped word was looked up as a hostname | Wait or press Ctrl+Shift+6; Step 4's `no ip domain-lookup` prevents it |
| Router-side dot stays red | `no shutdown` missing, or wrong cable | `show ip interface brief`; if `administratively down`, enter `no shutdown` on that interface |
| Interface stays `down down` even after `no shutdown` | Other end is still shut down, wrong port, or a straight-through cable between two routers | Configure the other router; compare ports with the cabling table; router-to-router must be **Cross-Over** |
| Switch light stays amber | Spanning tree is still starting | Wait about 30 seconds |
| Link-by-link ping fails in Step 6 | Wrong IP address or mask | `show ip interface brief` on both ends; the two addresses must be in the same /30 |
| No neighbour before Step 11 | Wrong `network` line or wildcard | Compare `show ip protocols` with Steps 7–9 |
| Neighbour never returns after Steps 12–13 | Key or key ID differs (case-sensitive), the key is missing from one router-to-router interface, or the `area 0` line is missing on one router | Check R1 G0/1, R2 G0/1 and G0/2, and R3 G0/2. Re-enter `MD5pa55` exactly and check `area 0 authentication message-digest` on all three routers |
| Neighbour on the right-hand link does not form | Wrong address or interface | Confirm R2 G0/2 is `11.2.2.2/30` and R3 G0/2 is `11.2.2.1/30`; both belong to `11.2.2.0/30` |
| PC ping fails but OSPF is `FULL` | Wrong PC address or gateway | `ipconfig` on the PC; the gateway must be the router's LAN address |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; three 2911 routers, two 2960 switches, two PCs.
- **Diagram:** three routers in a line: R1–R2 uses `10.1.1.0/30`; R2–R3 uses `11.2.2.0/30`; LANs are `192.168.1.0/24` and `192.168.3.0/24`.
- **Main steps:** build and cable the topology (cross-over between routers); address the PCs; configure the screenshot's interface/IP mapping and test each link; configure OSPF area 0; apply MD5 key ID 1 on R1 G0/1, R2 G0/1 and G0/2, and R3 G0/2; enable `area 0 authentication message-digest` on all routers; verify neighbours and ping.
- **Output:** R2's neighbour table with router IDs 1.1.1.1 and 3.3.3.3 in FULL state.
- **Conclusion:** OSPF was secured with MD5 authentication; routers form neighbourships only with peers that hold the same key.

> [!example]- Full configuration (reference)
> These are complete router configurations matching the screenshot. Apply each block to its corresponding router.
>
> **R1 — left router**
> ```text
> hostname R1
> no ip domain-lookup
> interface g0/0
>  ip address 192.168.1.1 255.255.255.0
>  no shutdown
> exit
> interface g0/1
>  ip address 10.1.1.1 255.255.255.252
>  ip ospf message-digest-key 1 md5 MD5pa55
>  no shutdown
> exit
> router ospf 1
>  router-id 1.1.1.1
>  network 192.168.1.0 0.0.0.255 area 0
>  network 10.1.1.0 0.0.0.3 area 0
>  passive-interface g0/0
>  area 0 authentication message-digest
> ```
>
> **R2 — middle router**
> ```text
> hostname R2
> no ip domain-lookup
> interface g0/1
>  ip address 10.1.1.2 255.255.255.252
>  ip ospf message-digest-key 1 md5 MD5pa55
>  no shutdown
> exit
> interface g0/2
>  ip address 11.2.2.2 255.255.255.252
>  ip ospf message-digest-key 1 md5 MD5pa55
>  no shutdown
> exit
> router ospf 1
>  router-id 2.2.2.2
>  network 10.1.1.0 0.0.0.3 area 0
>  network 11.2.2.0 0.0.0.3 area 0
>  area 0 authentication message-digest
> ```
>
> **R3 — right router**
> ```text
> hostname R3
> no ip domain-lookup
> interface g0/2
>  ip address 11.2.2.1 255.255.255.252
>  ip ospf message-digest-key 1 md5 MD5pa55
>  no shutdown
> exit
> interface g0/0
>  ip address 192.168.3.1 255.255.255.0
>  no shutdown
> exit
> router ospf 1
>  router-id 3.3.3.3
>  network 11.2.2.0 0.0.0.3 area 0
>  network 192.168.3.0 0.0.0.255 area 0
>  passive-interface g0/0
>  area 0 authentication message-digest
> ```

## Why it works

**How do the networks talk?** PC0 and PC1 sit on different networks. Each PC sends anything not on its own network to its **gateway** (its router), and routers pass packets along, hop by hop.

**How do routers learn routes?** Each router knows only the networks plugged into it. OSPF makes neighbouring routers share what they know until every router knows every network.

**What if a fake router lies?** OSPF believes its neighbours. A rogue router could announce false routes and pull traffic through itself. ==MD5 authentication makes every OSPF message carry a fingerprint made with a shared secret; messages without the right fingerprint are ignored.==

| What you see or type | Meaning |
|---|---|
| `/24` = `255.255.255.0` | LAN mask: 254 usable addresses |
| `/30` = `255.255.255.252` | Link mask: exactly 2 usable addresses, one per router |
| `192.168…`, `10…` | Private addresses, for use inside organisations |
| `11.2.2.0/30` | **Not** a private range (it belongs to the public Internet). The screenshot uses it, and it is harmless here because the lab never connects to the Internet; a real network would use a private range such as `10.2.2.0/30` |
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
| `TTL` in ping replies | Depends on the endpoint OS and the number of routed hops; do not use it as the main success check |

## Try it

Change the key on R3 G0/2 only to `WrongKey`:

```text
R3(config)# interface g0/2
R3(config-if)# ip ospf message-digest-key 1 md5 WrongKey
```

After the dead interval, what does `show ip ospf neighbor` on R2 show for router ID `3.3.3.3`, and why?

*Answer:* `3.3.3.3` disappears from R2's table and R2 logs `Neighbor Down: Dead timer expired`, because the digest R3 now sends does not match R2's key, so R2 ignores R3's messages. Reusing key ID 1 replaces the old key. To restore, re-enter `ip ospf message-digest-key 1 md5 MD5pa55` on R3 G0/2.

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
