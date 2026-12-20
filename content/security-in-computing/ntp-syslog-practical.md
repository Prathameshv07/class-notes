---
id: ntp-syslog-practical
title: "Practical 2: NTP and Syslog on Cisco Routers"
subject: security-in-computing
unit: 1
type: practical
practical: 2
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, Basic System Management Configuration Guide: NTP and system message logging (verify exact titles for your IOS version)"
  - "Cisco Networking Academy, CCNA Security Packet Tracer activity: Configure Cisco Routers for Syslog, NTP, and SSH Operations (verify)"
  - "RFC 5905 (NTPv4); RFC 5424 (The Syslog Protocol)"
---

## Aim

To synchronise router clocks with an authenticated NTP server and send router log messages, with timestamps, to a central syslog server.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later.
- **File:** your saved **practical1.pkt** (OSPF with MD5 working). You add one server to the left LAN.
- **Roll number:** Add your roll number to every hostname (hostname R1-<roll>), e.g. `hostname R1-23`, so it appears in every prompt and output in your journal. (Already done if you did it in Practical 1.)
- **Revise first (5 minutes):**
    - **Why logs matter:** logs answer "what happened, where?"; they are the evidence after an attack ([[security-methodology]], detective controls).
    - **Why time matters:** without the same correct time on every device, events from different routers cannot be put in order.
    - **Message severity:** every router message has a number from 0 (emergency) to 7 (debugging), e.g. `%LINK-5-CHANGED` is level 5. See [[cisco-cli-basics]].

## Steps

![Topology: the Practical 1 network (R1, R2, R3 in a row; PC0 192.168.1.2 on Switch0 under R1; PC1 192.168.3.2 on Switch1 under R3) plus Server0, the NTP and syslog server at 192.168.1.5 with gateway 192.168.1.1, connected from its Fa0 port to Switch0 Fa0/1 by a straight-through cable.](../assets/img/security-in-computing/ntp-syslog-practical.svg)

**Given (setup, Steps 1–3): add the server.** The security part starts at Step 4.

1. ==**Open Practical 1 and save a copy.**== Open `practical1.pkt`, then **File → Save As** `practical2.pkt`.
    → **You should see:** the Practical 1 topology, all links green.

2. ==**Add and address the server.**== **End Devices → Server**, place it left of Switch0. Connect Server **Fa0** to Switch0 **Fa0/1** (Copper Straight-Through). Server → **Desktop → IP Configuration → Static**: `192.168.1.5`, mask `255.255.255.0`, gateway `192.168.1.1`.
    → **You should see:** the link turns green (amber for about 30 seconds first). On R3: `ping 192.168.1.5` gives `!!!!!` or `.!!!!`.

    > [!explain]
    > - `192.168.1.5`: a free address on R1's LAN (R1 is .1, PC0 is .2).
    > - Ping from **R3**, the farthest router: if R3 reaches the server, every router does. The first `.` is ARP, as in Practical 1.

3. ==**Turn on NTP and syslog on the server.**== Server → **Services → NTP**: **On**; **Authentication: Enable**; Key `1`; Password `NTPpa55`. Then **Services → SYSLOG**: **On**.
    → **You should see:** the server's date and time on the NTP page; an empty table on the SYSLOG page.

    > [!explain]
    > - **NTP server:** the time source every router will copy.
    > - **Key `1`, password `NTPpa55`:** the shared secret; the routers must use the same key number and password (case-sensitive).

**You do (the actual practical, Steps 4–9): trusted time, then central logs.**

4. ==**Configure authenticated NTP on R1.**== ⭐
    ```text
    configure terminal
    ntp authenticate
    ntp authentication-key 1 md5 NTPpa55
    ntp trusted-key 1
    ntp server 192.168.1.5 key 1
    ntp update-calendar
    end
    ```
    → **You should see:** no error.

    > [!explain]
    > - `ntp authenticate`: accept time **only** from an authenticated server.
    > - `ntp authentication-key 1 md5 NTPpa55`: define key **1**, made with an **MD5** fingerprint, secret **NTPpa55**. Same idea as Practical 1: the fingerprint proves the time came from a server that knows the key.
    > - `ntp trusted-key 1`: key 1 may be used to trust a server.
    > - `ntp server 192.168.1.5 key 1`: take time from this server, checked with key 1.
    > - `ntp update-calendar`: also set the router's hardware clock, so the time survives a restart.

5. ==**Repeat Step 4 on R2 and R3.**== Type the same seven lines on each.
    → **You should see:** no error on either router.

6. ==**Check that the clocks are synchronised.**== Click **Fast Forward Time** two or three times, then on each router: `show ntp status` and `show clock`. ⭐
    → **You should see:** `Clock is synchronized, stratum 2, reference is 192.168.1.5`, and `show clock` shows today's date with no `*` in front.

    > [!explain]
    > - `stratum 2`: the server is stratum 1 (the time source); each step away adds 1. `stratum 16` means "not synchronised".
    > - `*` before the time in `show clock`: the clock is not yet trusted.
    > - NTP uses **UDP port 123**.

7. ==**Turn on timestamps and remote logging on R1.**== ⭐
    ```text
    configure terminal
    service timestamps log datetime msec
    logging host 192.168.1.5
    end
    ```
    → **You should see:** `%SYS-5-CONFIG_I: Configured from console by console`, now starting with today's date and time.

    > [!explain]
    > - `service timestamps log datetime msec`: stamp every message with date and time, to the millisecond.
    > - `logging host 192.168.1.5`: send a copy of every message to the syslog server (**UDP port 514**). The router's own log is small, lost on restart, and can be erased by an intruder; the server keeps the evidence.
    > - `%SYS-5-CONFIG_I`: "the configuration was changed" (severity 5, notification). Leaving configuration mode with `end` creates it, so it is the first message the server receives.

8. ==**Repeat Step 7 on R2 and R3.**==
    → **You should see:** the same `%SYS-5-CONFIG_I` message with a date on each router.

9. ==**Verify on the server, then save.**== Server → **Services → SYSLOG**. Then `copy running-config startup-config` on each router (Enter at `Destination filename`), and **File → Save**. ⭐
    → **You should see:** one `%SYS-5-CONFIG_I` row per router, with matching times, from HostName `192.168.1.1` (R1), `10.1.1.2` (R2) and `11.2.2.1` (R3); then `Building configuration... [OK]`.

    > [!explain]
    > - **HostName:** each router sends from the interface facing the server, so R2 appears as `10.1.1.2` and R3 as `11.2.2.1`, not their LAN addresses.
    > - **Severity levels:** 0 emergency, 1 alert, 2 critical, 3 error, 4 warning, 5 notification, 6 informational, 7 debugging. A lower number is more serious.
    > - **Matching times** on all three rows prove NTP worked: events from different routers can now be put in order.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
R1# show ntp status
Clock is synchronized, stratum 2, reference is 192.168.1.5
```

```output
Time                      HostName       Message
<date> 10:16:03.120       11.2.2.1       %SYS-5-CONFIG_I: Configured from console by console
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `Clock is unsynchronized, stratum 16, no reference clock` for long | NTP off on the server, key or password mismatch, or server unreachable | Check Services → NTP (Key 1, `NTPpa55`, case-sensitive); ping 192.168.1.5; Fast Forward Time |
| R3 cannot ping 192.168.1.5 | Wrong server address or gateway, or Practical 1 not working | Check the server's IP Configuration; ping from PC0 first |
| Syslog table stays empty | SYSLOG off, typo in `logging host`, or no new message since | Turn SYSLOG on; `show logging` must list `Logging to 192.168.1.5`; enter `configure terminal` then `end` again |
| `% Invalid input detected at '^' marker.` on `logging host` | Some Packet Tracer versions accept only the short form | Use `logging 192.168.1.5` |
| Log lines show `*00:15:22` with no date | Timestamps missing or clock not synced | Do Step 7; fix NTP (Step 6) first |
