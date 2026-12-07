---
id: ios-ips-practical
title: "Practical 8: IOS Intrusion Prevention System (IPS)"
subject: security-in-computing
unit: 2
type: practical
practical: 8
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, Security Configuration Guide: Cisco IOS Intrusion Prevention System (verify exact title for your IOS version)"
  - "Cisco Networking Academy, CCNA Security Packet Tracer activity: Configure IOS Intrusion Prevention System (IPS) Using CLI (verify)"
---

## Aim

To configure IOS IPS on a router using the CLI, modify a signature to alert and drop matching packets, and verify the alerts on the syslog server.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later.
- **File:** **Base A** (`practical4.pkt`, see [[lab-network]]). The syslog server must be on. IPS goes on **R1**, the head-office router.
- **Logins:** R1 console **Admin1 / admin1pa55**, enable **ciscoenpa55**.
- **Revise:** [[ids-ips]] (signatures, IDS versus IPS); syslog levels from [[ntp-syslog-practical]].

## Diagram

```mermaid
flowchart LR
  accTitle: IOS IPS on R1
  accDescr: Traffic from PC-C travels through R3 and R2 to R1. IPS on R1's LAN interface inspects packets leaving towards PC-A and the server. ICMP echo requests matching signature 2004 are dropped and an alert is sent to the syslog server.
  PCC[PC-C] --> R3[R3] --> R2[R2] --> R1[R1: IPS on G0/0 out]
  R1 -->|clean traffic| LAN[PC-A and server]
  R1 -->|alert| SYS[Syslog server 192.168.1.5]
```

## Steps

1. ==**Open Practical 4 and save a copy**== as `practical8.pkt`. Then PC-C: `ping 192.168.1.3`.
   → **You should see:** replies; after the IPS this must fail.
2. ==**Enable the security licence on R1, then save and reload.**== Answer `yes` at `ACCEPT? [yes/no]:` and press Enter at the reload prompt.
   ```text
   enable
   configure terminal
   license boot module c2900 technology-package securityk9
   end
   copy running-config startup-config
   reload
   ```
   → **You should see:** R1 restarts and asks `Username:`. Log in again and type `enable`.
3. ==**Create a folder for signature files.**== `mkdir ipsdir`, then press Enter at `Create directory filename [ipsdir]?`.
   → **You should see:** `Created dir flash:ipsdir`.
4. ==**Create the IPS rule and send alerts to syslog.**== ⭐
   ```text
   configure terminal
   ip ips config location flash:ipsdir
   ip ips name iosips
   ip ips notify log
   ```
   → **You should see:** no error.
5. ==**Load only the basic signature set.**== Press **Enter** at `Do you want to accept these changes? [confirm]`.
   ```text
   ip ips signature-category
    category all
     retired true
    exit
    category ios_ips basic
     retired false
    exit
   exit
   ```
   → **You should see:** `R1(config)#` again.
6. ==**Apply the IPS rule to traffic leaving towards the LAN.**== ⭐
   ```text
   interface g0/0
    ip ips iosips out
   exit
   ```
   → **You should see:** messages such as `%IPS-6-ENGINE_BUILDS_STARTED` while signatures load.
7. ==**Make signature 2004 (ICMP echo request) alert and drop.**== ⭐ Press **Enter** at the `[confirm]` prompt.
   ```text
   ip ips signature-definition
    signature 2004 0
     status
      retired false
      enabled true
     exit
     engine
      event-action produce-alert
      event-action deny-packet-inline
     exit
    exit
   exit
   ```
   → **You should see:** `R1(config)#`.
8. ==**Ping from outside into R1's LAN.**== PC-C: `ping 192.168.1.3`.
   → **You should see:** `Request timed out.` four times, and an `%IPS-4-SIGNATURE: Sig:2004 …` message on R1's console.
9. ==**Ping from inside out.**== PC-A: `ping 192.168.3.3`.
   → **You should see:** replies (PC-A's requests leave through G0/1).
10. ==**Save.**== `copy running-config startup-config`; File → Save.
    → **You should see:** `Building configuration... [OK]`.

## Verify it worked

- Server → Services → SYSLOG shows the `%IPS-4-SIGNATURE: Sig:2004` alert.
- `show ip ips all` on R1 shows `Outgoing IPS rule is iosips` under GigabitEthernet0/0.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
%IPS-4-SIGNATURE: Sig:2004 Subsig:0 Sev:25 ICMP Echo Request [192.168.3.3:0 -> 192.168.1.3:0] VRF:NONE RiskRating:25
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `% Invalid input detected` on any `ip ips` command | Licence not active | Do Step 2 including the reload |
| `%Error Creating dir flash:ipsdir (Directory already exists)` | Folder already made | Nothing to fix; continue |
| Category or signature changes have no effect | `n` typed, or Enter not pressed, at `[confirm]` | Repeat Step 5 or 7 and press **Enter** |
| PC-C's ping still works | Signature not enabled, or IPS on the wrong interface or direction | `show ip ips all`; repeat Steps 6–7 |
| Ping blocked but no alert on the server | `ip ips notify log` or `logging host` missing, or SYSLOG off | Add the command; turn SYSLOG on |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; Practical 4 topology with the syslog server; security licence on R1.
- **Diagram:** IPS on R1 G0/0 out, alerts to the syslog server (above).
- **Main steps:** enable `securityk9` and reload; `mkdir ipsdir`; `ip ips config location flash:ipsdir`, `ip ips name iosips`, `ip ips notify log`; retire all, un-retire `ios_ips basic`; `ip ips iosips out` on G0/0; signature 2004 `enabled true` with `produce-alert` and `deny-packet-inline`.
- **Output:** the failed ping and the `%IPS-4-SIGNATURE` alert.
- **Conclusion:** IOS IPS detected and blocked ICMP echo requests into the LAN and logged an alert to the syslog server.

> [!example]- Full configuration (reference)
> ```text
> ! R1 (after the securityk9 licence and reload; privileged mode: mkdir ipsdir)
> ip ips config location flash:ipsdir
> ip ips name iosips
> ip ips notify log
> ip ips signature-category
>  category all
>   retired true
>  category ios_ips basic
>   retired false
> interface g0/0
>  ip ips iosips out
> ip ips signature-definition
>  signature 2004 0
>   status
>    retired false
>    enabled true
>   engine
>    event-action produce-alert
>    event-action deny-packet-inline
> ```

## Why it works

- ==An IPS compares traffic with signatures (attack patterns) and can act on a match in real time.==
- ==`produce-alert` logs the event; `deny-packet-inline` drops the packet==, turning detection into prevention.
- Applied **out** on G0/0, it inspects packets heading into the head-office LAN; PC-A's own outgoing pings leave by G0/1.

| What you see or type | Meaning |
|---|---|
| `securityk9` licence | IPS is part of the router's security feature set |
| `mkdir ipsdir` / `flash:ipsdir` | A folder in the router's flash memory for signature files |
| `ip ips name iosips` | The IPS rule's name (you choose it) |
| `ip ips notify log` | Report alerts as syslog messages |
| `category all` → `retired true` | Unload every signature (to save memory) |
| `ios_ips basic` → `retired false` | Load back only the basic set |
| `[confirm]` | Press Enter to accept; anything else discards the changes |
| `ip ips iosips out` | Inspect packets **leaving** this interface |
| `signature 2004 0` | Signature 2004 = ICMP echo request; `0` = its sub-signature |
| `retired false` / `enabled true` | Load the signature and switch it on |
| `%IPS-6-ENGINE_BUILDS_STARTED` | Signatures are being compiled (severity 6, informational) |
| `%IPS-4-SIGNATURE` | An alert (severity 4, warning) |
| `Sig:2004 Subsig:0 Sev:25` | Which signature fired, and its severity score |
| `[192.168.3.3:0 -> 192.168.1.3:0]` | Source → destination; port `0` because ICMP has no ports |
| `RiskRating:25` | The IPS's risk score for this event (0–100) |

## Try it

Remove `deny-packet-inline` (keep `produce-alert`). Does PC-C's ping now work? Is the alert still logged? What have you turned the IPS into?

## Viva questions

1. What is an IPS? *An inline system that matches traffic against signatures and can alert and block.*
2. IDS versus IPS? *IDS only alerts; IPS sits inline and can drop.*
3. What is a signature? *A pattern identifying a known attack.*
4. Why retire most categories? *To save router memory and CPU.*
5. `produce-alert` and `deny-packet-inline`? *Log the event; drop the packet.*
6. What is a false positive? *Legitimate traffic wrongly blocked as an attack.*

## Sources

- Cisco, *Security Configuration Guide: Cisco IOS Intrusion Prevention System* (verify exact title for your IOS version).
- Cisco Networking Academy, CCNA Security Packet Tracer activity: Configure IOS Intrusion Prevention System (IPS) Using CLI (verify).
