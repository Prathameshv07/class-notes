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
- **File:** your saved **practical1.pkt** (OSPF with MD5 working).
- **Revise:** why logs and correct time matter ([[security-methodology]], detective controls); syslog severity levels 0–7; NTP uses UDP 123, syslog UDP 514.

## Diagram

```mermaid
flowchart LR
  accTitle: Topology for NTP and syslog
  accDescr: The practical 1 topology with one extra server, the NTP and syslog server at 192.168.1.5, on switch S1 beside PC-A. R1, R2 and R3 take time from it and send logs to it.
  SRV[NTP + Syslog server 192.168.1.5] --- S1[S1]
  PCA[PC-A 192.168.1.3] --- S1
  S1 --- R1[R1] --- R2[R2] --- R3[R3] --- S3[S3] --- PCC[PC-C]
```

## Steps

1. ==**Open Practical 1 and save a copy**== as `practical2.pkt`.
   → **You should see:** the Practical 1 topology, all links green.
2. ==**Add the server.**== End Devices → **Server**; connect FastEthernet0 to S1 Fa0/2 (Copper Straight-Through). Desktop → IP Configuration → Static: 192.168.1.5 / 255.255.255.0, gateway 192.168.1.1.
   → **You should see:** the link turn green.
3. ==**Turn on NTP and syslog on the server.**== Services → **NTP**: On; Authentication Enable; Key `1`; Password `NTPpa55`. Services → **SYSLOG**: On.
   → **You should see:** the server's date and time on the NTP page; an empty syslog table.
4. ==**Check that routers reach the server.**== On R3: `ping 192.168.1.5`.
   → **You should see:** `Success rate is 100 percent (5/5)` (the first try may show 80 percent).
5. ==**Configure authenticated NTP on R1.**== ⭐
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
6. ==**Repeat Step 5 on R2 and R3.**==
   → **You should see:** no error on either router.
7. ==**Check that the clocks are synchronised.**== ⭐ Click **Fast Forward Time** two or three times, then on each router: `show ntp status`.
   → **You should see:** `Clock is synchronized, stratum 2, reference is 192.168.1.5`.
8. ==**Turn on timestamps and remote logging on R1.**== ⭐
   ```text
   configure terminal
   service timestamps log datetime msec
   logging host 192.168.1.5
   end
   ```
   → **You should see:** the prompt `R1#`, no error.
9. ==**Repeat Step 8 on R2 and R3.**==
   → **You should see:** no error.
10. ==**Generate a log message on each router.**== Shut and re-enable an unused interface (R1 and R3: g0/2; R2: g0/0):
   ```text
   configure terminal
   interface g0/2
    shutdown
    no shutdown
   end
   ```
   → **You should see:** `%LINK-5-CHANGED: Interface GigabitEthernet0/2, changed state to administratively down`, now starting with today's date.
11. ==**Save.**== `copy running-config startup-config` on each router; File → Save.
    → **You should see:** `Building configuration... [OK]`.

## Verify it worked

- `show ntp status` on each router shows `Clock is synchronized, stratum 2, reference is 192.168.1.5`.
- Server → Services → SYSLOG lists messages from 192.168.1.1, 10.1.1.2 and 10.2.2.1 with matching times.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
R1# show ntp status
Clock is synchronized, stratum 2, reference is 192.168.1.5
```

```output
Time                      HostName       Message
<date> 10:16:03.120       10.2.2.1       %LINK-5-CHANGED: Interface GigabitEthernet0/2, changed state to administratively down
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `Clock is unsynchronized, stratum 16, no reference clock` for long | NTP off on the server, key/password mismatch, or server unreachable | Check Services → NTP (Key 1, `NTPpa55`, case-sensitive); ping 192.168.1.5; Fast Forward Time |
| Syslog table stays empty | SYSLOG off, typo in `logging host`, or no new events | Turn SYSLOG on; `show logging` must list `Logging to 192.168.1.5`; repeat Step 10 |
| `% Invalid input detected at '^' marker.` on `logging host` | Some Packet Tracer versions accept only the short form | Use `logging 192.168.1.5` |
| Log lines show `*00:15:22` with no date | Timestamps missing or clock not synced | Do Step 8; fix NTP first |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; Practical 1 topology plus one Server-PT.
- **Diagram:** the topology with the NTP/syslog server (above).
- **Main steps:** enable NTP (key 1) and SYSLOG on the server; on each router `ntp authenticate`, `ntp authentication-key 1 md5 NTPpa55`, `ntp trusted-key 1`, `ntp server 192.168.1.5 key 1`; then `service timestamps log datetime msec` and `logging host 192.168.1.5`; verify with `show ntp status`.
- **Output:** `show ntp status` and the server's syslog table.
- **Conclusion:** router clocks were synchronised with an authenticated NTP server and logs were sent to a central syslog server with correct timestamps.

> [!example]- Full configuration (reference)
> ```text
> ! Same on R1, R2 and R3
> ntp authenticate
> ntp authentication-key 1 md5 NTPpa55
> ntp trusted-key 1
> ntp server 192.168.1.5 key 1
> ntp update-calendar
> service timestamps log datetime msec
> logging host 192.168.1.5
> ```

## Why it works

Logs answer "what happened, where?"; correct time answers "when?", and lets events from many devices be put in order.

- ==NTP authentication makes routers accept time only from a server that knows the shared key==, so an attacker cannot shift clocks and spoil the logs as evidence.
- `ntp update-calendar` saves the time to the hardware clock so it survives a reload.
- ==`logging host` sends a copy of every message to the server==, so an intruder cannot erase the evidence on the router alone.
- In `%LINK-5-CHANGED`, the **5** is the severity: 0 Emergency … 7 Debugging; lower is more serious.

## Try it

On R1, enter `logging trap warnings` and repeat Step 10. Does the level-5 message still reach the server? Why?

## Viva questions

1. Why must devices share the same time? *To order events from different devices during investigations; logs are evidence.*
2. NTP port and purpose? *UDP 123; synchronises clocks over a network.*
3. What is an NTP stratum? *Distance from a reference clock; each hop adds 1.*
4. Why authenticate NTP? *So routers accept time only from a trusted server.*
5. Syslog port? *UDP 514.*
6. Which is more serious, level 2 or 6? *Level 2 (Critical).*
7. Why send logs to a server? *The router's buffer is small, lost on reload, and an intruder could delete it.*

## Sources

- Cisco, *Basic System Management Configuration Guide*, NTP and system message logging (verify exact titles for your IOS version).
- Cisco Networking Academy, CCNA Security Packet Tracer activity on syslog, NTP and SSH (verify).
- RFC 5905, *Network Time Protocol Version 4*; RFC 5424, *The Syslog Protocol*.
