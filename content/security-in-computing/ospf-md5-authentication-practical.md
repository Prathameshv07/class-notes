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
- **File:** none; you build the network from blank. Practicals 2–4 grow this file, so save it carefully.
- **Missed the setup?** [Download the checkpoint](../assets/start/security-in-computing/practical1_before_md5.pkt) (`practical1_before_md5.pkt`: the network at the end of Step 7, OSPF working, no MD5 yet), then start at Step 8. You must still build it yourself from blank before the practical exam.
- **Roll number:** Add your roll number to every hostname (hostname R1-<roll>), e.g. `hostname R1-23`, so it appears in every prompt and output in your journal.
- **Revise first (10 minutes at the start of the lab):**
    - **Addresses and masks:** a PC talks directly only to its own network; `/24` (`255.255.255.0`) is a LAN, `/30` (`255.255.255.252`) is a link with room for exactly two routers. See [[ip-addressing-and-subnet-masks]].
    - **Gateway:** anything for another network goes to the PC's router (its gateway). See [[ip-addressing-and-subnet-masks]] Q6.
    - **OSPF:** routers tell their neighbours which networks they know, until every router knows every network. Neighbours that agree are `FULL`. See [[ospf-basics]].
    - **The CLI:** `>` user mode, `#` privileged mode (`enable`), `(config)#` configuration mode (`configure terminal`). See [[cisco-cli-basics]].
    - **The problem we solve:** OSPF believes any router that speaks to it. Authentication makes a router prove it knows a secret first. See [[authentication]].

## Steps

![Topology: routers R1, R2 and R3 in a row; R1 G0/1 to R2 G0/1 on 10.1.1.0/30 and R2 G0/2 to R3 G0/2 on 11.2.2.0/30 by cross-over cables; R1 G0/0 and R3 G0/0 each go by straight-through cable to a switch's G0/1, and the switch's G0/2 to PC0 (192.168.1.2) or PC1 (192.168.3.2). All routers run OSPF area 0.](../assets/img/security-in-computing/ospf-md5-authentication-practical.svg)

**Given (setup, Steps 1–7): build a working OSPF network.** This is groundwork; the security part starts at Step 8.

1. ==**Place and cable the devices.**==
    - **Network Devices → Routers** → drag a **2911** three times (left, middle, right). **Switches** → a **2960** twice, below the left and right routers. **End Devices** → a **PC** below each switch.
    - Click **Connections** (lightning bolt). For each row below, pick the cable, click the first device and its port, then the second device and its port.


    | # | From (device · port) | To (device · port) | Cable |
    |---|---|---|---|
    | 1 | R1 · G0/1 | R2 · G0/1 | Copper Cross-Over (dashed) |
    | 2 | R2 · G0/2 | R3 · G0/2 | Copper Cross-Over (dashed) |
    | 3 | R1 · G0/0 | Switch0 · Gig0/1 | Copper Straight-Through |
    | 4 | Switch0 · Gig0/2 | PC0 · Fa0 | Copper Straight-Through |
    | 5 | R3 · G0/0 | Switch1 · Gig0/1 | Copper Straight-Through |
    | 6 | Switch1 · Gig0/2 | PC1 · Fa0 | Copper Straight-Through |

    | Device | Interface | IP address / mask | Default gateway |
    |---|---|---|---|
    | R1 (left) | G0/0 · G0/1 | 192.168.1.1 /24 · 10.1.1.1 /30 | — |
    | R2 (middle) | G0/1 · G0/2 | 10.1.1.2 /30 · 11.2.2.2 /30 | — |
    | R3 (right) | G0/2 · G0/0 | 11.2.2.1 /30 · 192.168.3.1 /24 | — |
    | PC0 · PC1 | NIC | 192.168.1.2 /24 · 192.168.3.2 /24 | 192.168.1.1 · 192.168.3.1 |

    Packet Tracer names the routers Router0, Router1, Router2; the `hostname` command makes them R1, R2, R3. **The switches need no configuration.**

    → **You should see:** six links. Router ends show **red** dots (router ports start switched off); switch ends turn amber, then green after about 30 seconds.

    > [!explain]
    > - **Cross-Over** joins two devices of the same kind (router to router); **Straight-Through** joins different kinds (router to switch, switch to PC).
    > - **G0/1** = GigabitEthernet, slot 0, port 1. The 2911 has G0/0, G0/1, G0/2 built in.

2. ==**Address the PCs.**== Click the PC → **Desktop → IP Configuration → Static**:
    - PC0: `192.168.1.2`, mask `255.255.255.0`, gateway `192.168.1.1`.
    - PC1: `192.168.3.2`, mask `255.255.255.0`, gateway `192.168.3.1`.

    Check in **Desktop → Command Prompt**: `ipconfig`

    → **You should see:** the address, mask and gateway you typed.

    > [!explain]
    > - `255.255.255.0` (`/24`): the first three numbers are the network, so PC0 is on network 192.168.1.0 with up to 254 devices.
    > - **Gateway** `192.168.1.1`: R1's address on PC0's own LAN; PC0 sends everything for other networks there.

3. ==**Configure R1's name and interfaces.**== Router → **CLI** tab. At `Would you like to enter the initial configuration dialog? [yes/no]:` type `no`, then press Enter at `Press RETURN to get started!`.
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
    show ip interface brief
    ```
    → **You should see:** `%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up`. In the brief table, G0/0 is `up up`; G0/1 is `down down` until R2 is configured. From PC0, `ping 192.168.1.1` replies (the first may time out).

    > [!explain]
    > - `enable` → `R1#` privileged mode; `configure terminal` → `R1(config)#` configuration mode.
    > - `no ip domain-lookup`: a mistyped word is not treated as a hostname to look up (which freezes the CLI for a while).
    > - `255.255.255.252` (`/30`): only 2 usable addresses, one for each router on the link.
    > - `no shutdown`: router interfaces start switched off.
    > - `show ip interface brief`: one line per interface; `up up` = cable and protocol both working.

4. ==**Configure R2's interfaces.**== Same start (CLI tab, answer `no`).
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
    ping 10.1.1.1
    ```
    → **You should see:** the R1–R2 link turns green at both ends; the ping shows `!!!!!` or `.!!!!` (80–100 % is fine).

    > [!explain]
    > - `!` = a reply came back; `.` = no reply in time. The first packet is often lost while the router learns the neighbour's hardware address (ARP).

5. ==**Configure R3's interfaces and test each link.**==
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
    ping 11.2.2.2
    ```
    → **You should see:** every link dot green; ping `!!!!!`. Also: on R1 `ping 10.1.1.2` and from PC1 `ping 192.168.3.1` both reply. Fix any failure now (see *Common errors*); it is a cabling or address fault, not an OSPF fault.

    > [!explain]
    > - `11.2.2.0/30` is **not** a private range (it belongs to the public Internet). It is harmless here because the lab never connects to the Internet; a real network would use a private range such as `10.2.2.0/30`.

6. ==**Start OSPF on all three routers.**== On each router: `configure terminal`, then its block, then `end`. ⭐
    ```text
    ! R1
    router ospf 1
     router-id 1.1.1.1
     network 192.168.1.0 0.0.0.255 area 0
     network 10.1.1.0 0.0.0.3 area 0
     passive-interface g0/0
    ! R2
    router ospf 1
     router-id 2.2.2.2
     network 10.1.1.0 0.0.0.3 area 0
     network 11.2.2.0 0.0.0.3 area 0
    ! R3
    router ospf 1
     router-id 3.3.3.3
     network 11.2.2.0 0.0.0.3 area 0
     network 192.168.3.0 0.0.0.255 area 0
     passive-interface g0/0
    ```
    → **You should see** (within about 40 seconds; **Fast Forward Time** skips the wait): `%OSPF-5-ADJCHG: Process 1, Nbr 1.1.1.1 on GigabitEthernet0/1 from LOADING to FULL, Loading Done` on R2, and the same for `2.2.2.2` on R1 and R3.

    > [!explain]
    > - `router ospf 1`: start OSPF process number **1**. The number is local to this router and need not match the others.
    > - `router-id 1.1.1.1`: the router's name inside OSPF, written like an address; it is not an interface address.
    > - `network 10.1.1.0 0.0.0.3 area 0`: run OSPF on every interface whose address is in this range. `0.0.0.3` is a **wildcard** (the reverse of the mask `255.255.255.252`): `0` = must match, `3` = any value in the last 2 bits. `0.0.0.255` matches a whole /24.
    > - `area 0`: the backbone area; a one-area network always uses 0. It must match on both ends of a link.
    > - `passive-interface g0/0`: advertise the LAN, but send no OSPF messages towards the PCs. R2 has no LAN, so it has no passive line.
    > - `%OSPF-5-ADJCHG … LOADING to FULL`: severity 5 notice; the two routers' maps now match.

7. ==**Check the routes and test before adding security.**== On each router: `show ip ospf neighbor` and `show ip route ospf`. On PC0: `ping 192.168.3.2` and `tracert 192.168.3.2`.
    → **You should see:**

    | Router | Neighbours `FULL` | Learned `O` routes |
    |---|---|---|
    | R1 | `2.2.2.2` | `11.2.2.0/30` [110/2], `192.168.3.0/24` [110/3] via `10.1.1.2` |
    | R2 | `1.1.1.1`, `3.3.3.3` | `192.168.1.0/24` [110/2] via `10.1.1.1`; `192.168.3.0/24` [110/2] via `11.2.2.1` |
    | R3 | `2.2.2.2` | `10.1.1.0/30` [110/2], `192.168.1.0/24` [110/3] via `11.2.2.2` |

    The ping replies (the first may time out) and `tracert` lists four hops: `192.168.1.1`, `10.1.1.2`, `11.2.2.1`, `192.168.3.2`. On R1, `show ip ospf interface g0/1` has **no** authentication line yet.

    **Look inside a hello packet:** click **Simulation** (bottom right) → **Edit Filters** → tick only **OSPF** → **Play** until an OSPF envelope appears in the Event List → click it → **OSI Model** / **Inbound PDU Details** → find the OSPF header. → **You should see:** authentication type **0** (no authentication). Click **Realtime** to return.

    **File → Save As** `practical1_before_md5.pkt`. **If the ping fails, stop:** never add security to a network that does not work.

    > [!explain]
    > - `O` = learned by OSPF. `[110/2]`: 110 is OSPF's trust value (administrative distance); 2 is the cost, each Gigabit hop adds 1.
    > - `FULL/DR`, `FULL/BDR`: on Ethernet one router is the Designated Router and one the Backup; the roles can differ in your run.
    > - `Pri 1`: default priority. `Dead Time 00:00:33`: seconds left before the neighbour is declared down; it resets with each hello (sent every 10 s, dead after 40 s).

**You do (the actual practical, Steps 8–13): make the routers prove who they are.** The key goes on **every interface that has an OSPF neighbour** (R1 G0/1; R2 G0/1 and G0/2; R3 G0/2). The LAN interfaces are passive and have no neighbours, so they need no key.

8. ==**Enable MD5 authentication on R1.**== ⭐
    ```text
    configure terminal
    interface g0/1
     ip ospf message-digest-key 1 md5 MD5pa55
    exit
    router ospf 1
     area 0 authentication message-digest
    end
    ```
    → **You should see** (within 40 seconds): `%OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet0/1 from FULL to DOWN, Neighbor Down: Dead timer expired`. **Expected:** R2 has no key yet, so R1 now ignores R2. After that message, `show ip ospf neighbor` on R1 is empty (straight after the command it may still say `FULL`).

    > [!explain]
    > - `ip ospf message-digest-key 1 md5 MD5pa55`: on this interface, key ID **1**, algorithm **MD5**, secret **MD5pa55**. Key ID and secret must match on both ends (the secret is case-sensitive).
    > - `area 0 authentication message-digest`: every interface in area 0 must now use MD5. From now on each OSPF message carries a fingerprint made from the message and the secret; the secret itself is never sent.
    > - `Dead timer expired`: 40 seconds without an accepted hello, so the neighbour is dropped.

9. ==**Enable MD5 authentication on R2 (both router-to-router interfaces).**==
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
    → **You should see:** `Nbr 1.1.1.1 on GigabitEthernet0/1 from LOADING to FULL, Loading Done` (R1 and R2 now agree), then within 40 seconds `Nbr 3.3.3.3 on GigabitEthernet0/2 from FULL to DOWN`. **Expected:** R3 has no key yet.

10. ==**Enable MD5 authentication on R3.**==
    ```text
    configure terminal
    interface g0/2
     ip ospf message-digest-key 1 md5 MD5pa55
    exit
    router ospf 1
     area 0 authentication message-digest
    end
    ```
    → **You should see:** `Nbr 2.2.2.2 on GigabitEthernet0/2 from LOADING to FULL, Loading Done` (use **Fast Forward Time** if needed).

11. ==**Test end-to-end.**== On PC0: `ping 192.168.3.2` and `tracert 192.168.3.2`; on PC1: `ping 192.168.1.2`.
    → **You should see:** replies both ways and the same four hops as in Step 7. Traffic flows, and OSPF now works only between routers that hold the key.

12. ==**See MD5 inside a hello packet.**== Repeat the Simulation-mode check from Step 7 (filter **OSPF**, open an OSPF packet, find the OSPF header), then return to **Realtime**. ⭐
    → **You should see:** authentication type **2** (cryptographic, MD5) and key ID **1**, where Step 7 showed type **0**. The routes inside the packet are still readable.

    > [!explain]
    > - **Type 0** = no authentication; **type 1** = plain-text password (readable by anyone capturing packets); **type 2** = cryptographic (MD5).
    > - With type 2 the router adds a **fingerprint** (message digest) made from the packet **plus** the secret key. The receiver makes the same fingerprint with its own key and compares. A match proves the packet came from a router that knows the key (**authentication**) and was not changed on the way (**integrity**).
    > - **Not encryption:** the routing information still travels as plain text; MD5 proves it is genuine, it does not hide it.
    > - A **sequence number** in each packet stops an attacker from replaying an old packet.

13. ==**Verify it worked, then save.**== Run on the router shown: ⭐

    | Router | Commands | Must show |
    |---|---|---|
    | R1 | `show ip ospf interface g0/1` · `show ip ospf neighbor` | `Message digest authentication enabled`, `Youngest key id is 1` · `2.2.2.2` FULL |
    | R2 | `show ip ospf interface g0/1` and `g0/2` · `show ip ospf neighbor` | MD5 enabled, key id 1 on both · `1.1.1.1` and `3.3.3.3` FULL |
    | R3 | `show ip ospf interface g0/2` · `show ip ospf neighbor` | MD5 enabled, key id 1 · `2.2.2.2` FULL |
    | All | `show ip ospf` | `Area has message digest authentication` under `Area BACKBONE(0)` |

    Then on each router: `copy running-config startup-config` (press Enter at `Destination filename [startup-config]?`), and **File → Save As** `practical1.pkt`.

    → **You should see:** every row as in the table, then `Building configuration... [OK]`.

    > [!explain]
    > - `Youngest key id is 1`: key 1 is the one in use (a router can hold several keys while they are being changed).
    > - `show ip ospf interface g0/0` on R1 or R3 says `No key configured, using default key id 0`. Ignore it: the area-wide command reaches the LAN interface too, but it is passive, so it never sends OSPF messages.
    > - `show running-config` shows the key in plain text (unless `service password-encryption` is on): anyone who can read the configuration can read the key.
    > - `copy running-config startup-config`: copy the working settings (in RAM) to the saved settings (NVRAM), so they survive a restart.

## Output

Real output from a lab run. Dead times and DR/BDR roles differ from run to run.

**Before MD5 (Step 7):** R1 has learned both remote networks through OSPF.

```output
R1#show ip route ospf
     11.0.0.0/30 is subnetted, 1 subnets
O       11.2.2.0 [110/2] via 10.1.1.2, 00:01:31, GigabitEthernet0/1
O    192.168.3.0 [110/3] via 10.1.1.2, 00:01:21, GigabitEthernet0/1
```

**After MD5 (Step 13):** both of R2's neighbours are back, and R1 reports MD5 on its link.

```output
R2#show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.1           1   FULL/DR         00:00:30    10.1.1.1        GigabitEthernet0/1
3.3.3.3           1   FULL/BDR        00:00:33    11.2.2.1        GigabitEthernet0/2

R1#show ip ospf interface g0/1
GigabitEthernet0/1 is up, line protocol is up
  Internet address is 10.1.1.1/30, Area 0
  ...
  Message digest authentication enabled
    Youngest key id is 1
```

**End to end (Step 11):** PC0 still reaches PC1 by the same four hops.

```output
C:\>tracert 192.168.3.2

Tracing route to 192.168.3.2 over a maximum of 30 hops:

  1   0 ms      0 ms      0 ms      192.168.1.1
  2   0 ms      0 ms      5 ms      10.1.1.2
  3   0 ms      0 ms      0 ms      11.2.2.1
  4   0 ms      0 ms      0 ms      192.168.3.2

Trace complete.
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `% Invalid input detected at '^' marker.` | Typo, or wrong mode | Check the `^` position and the prompt |
| Router freezes on `Translating "…"...domain server` | A mistyped word was looked up as a hostname | Wait or press Ctrl+Shift+6; Step 3's `no ip domain-lookup` prevents it |
| Router-side dot stays red | `no shutdown` missing, or wrong cable | `show ip interface brief`; if `administratively down`, enter `no shutdown` on that interface |
| Interface stays `down down` even after `no shutdown` | Other end still shut down, wrong port, or straight-through cable between two routers | Configure the other router; compare ports with the cabling table; router-to-router must be **Cross-Over** |
| Switch light stays amber | Spanning tree is still starting | Wait about 30 seconds |
| Link ping fails in Step 4 or 5 | Wrong IP address or mask | `show ip interface brief` on both ends; the two addresses must be in the same /30 |
| No neighbour in Step 6 | Wrong `network` line or wildcard | Compare `show ip protocols` with Step 6 |
| Neighbour on the R2–R3 link does not form | Wrong address or interface | R2 G0/2 must be `11.2.2.2/30` and R3 G0/2 `11.2.2.1/30` |
| Neighbour never returns after Steps 9–10 | Key or key ID differs (case-sensitive), key missing on one router-to-router interface, or `area 0` line missing on one router | Check R1 G0/1, R2 G0/1 and G0/2, R3 G0/2; re-enter `MD5pa55` exactly; check `area 0 authentication message-digest` on all three |
| No OSPF packet appears in Simulation mode | Hellos come only every 10 seconds, or the filter hides OSPF | Keep pressing **Capture/Forward** (or Play) for a while; check **Edit Filters** has OSPF ticked |
| `OSPF: Key 1 already exists` | The key command was typed twice on the same interface | Harmless; the key is already set. To change it, enter `no ip ospf message-digest-key 1` first |
| `R1 con0 is now available` / `Press RETURN to get started.` | The console logged you out after about 10 minutes idle | Press Enter, then `enable` again; nothing is lost |
| Neighbour still `FULL` straight after Step 8 | The dead timer has not run out yet | Wait up to 40 seconds (or Fast Forward Time), then check again |
| PC ping fails but OSPF is `FULL` | Wrong PC address or gateway | `ipconfig` on the PC; the gateway must be the router's LAN address |
