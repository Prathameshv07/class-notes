---
id: ssh-remote-access-practical
title: "Practical 3: SSH for Secure Remote Access"
subject: security-in-computing
unit: 1
type: practical
practical: 3
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, Secure Shell Configuration Guide (verify exact title for your IOS version)"
  - "Cisco Networking Academy, CCNA Security Packet Tracer activity: Configure Cisco Routers for Syslog, NTP, and SSH Operations (verify)"
  - "RFC 4251, The Secure Shell (SSH) Protocol Architecture"
---

## Aim

To configure SSH version 2 on a Cisco router for encrypted remote management, and to block insecure Telnet access.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later.
- **File:** your saved **practical2.pkt**. SSH is configured on **R3**, the branch router of the [[lab-network]].
- **Logins used:** user **SSHadmin** / **ciscosshpa55**; enable secret **ciscoenpa55**; old Telnet password **ciscovtypa55** (Step 2 only).
- **Revise:** [[public-key-encryption]] in outline (SSH uses a key pair); [[cisco-cli-basics]] (line configuration mode).

## Diagram

```mermaid
flowchart LR
  accTitle: Topology for SSH remote access
  accDescr: PC-C connects through switch S3 to router R3. R2 is connected to R3. Both PC-C and R2 open SSH sessions to R3; Telnet to R3 is blocked.
  PCC[PC-C 192.168.3.3] -->|SSH| R3[R3: SSH server]
  R2[R2] -->|SSH| R3
  PCC -.->|Telnet blocked| R3
```

## Steps

1. ==**Open Practical 2 and save a copy**== as `practical3.pkt`.
   → **You should see:** the topology with the NTP/syslog server.
2. ==**Set an enable secret and a Telnet password on R3**== (to see the problem first).
   ```text
   configure terminal
   enable secret ciscoenpa55
   line vty 0 4
    password ciscovtypa55
    login
   end
   ```
   → **You should see:** `R3#`, no error.
3. ==**Telnet in from PC-C.**== Command Prompt: `telnet 192.168.3.1`, password `ciscovtypa55`.
   → **You should see:** `R3>`. It works, but the password crossed the network as plain text. Type `exit`.
4. ==**Set a domain name and create a local user on R3.**== ⭐
   ```text
   configure terminal
   ip domain-name ccnasecurity.com
   username SSHadmin secret ciscosshpa55
   ```
   → **You should see:** no message.
5. ==**Generate the RSA key pair.**== ⭐ Answer `1024` at `How many bits in the modulus [512]:`.
   ```text
   crypto key generate rsa
   ```
   → **You should see:** `% Generating 1024 bit RSA keys, keys will be non-exportable...[OK]` and `%SSH-5-ENABLED: SSH 1.99 has been enabled`.
6. ==**Set SSH version 2, a timeout and a retry limit.**==
   ```text
   ip ssh version 2
   ip ssh time-out 90
   ip ssh authentication-retries 2
   ```
   → **You should see:** no error.
7. ==**Allow only SSH with local users on the VTY lines.**== ⭐
   ```text
   line vty 0 4
    login local
    transport input ssh
   end
   ```
   → **You should see:** `R3#`.
8. ==**Try Telnet again from PC-C.**== `telnet 192.168.3.1`
   → **You should see:** `% Connection refused by remote host`.
9. ==**Connect with SSH from PC-C.**== `ssh -l SSHadmin 192.168.3.1` (lowercase L), password `ciscosshpa55`.
   → **You should see:** `Password:`, then `R3>`. Type `exit`.
10. ==**Connect with SSH from R2.**== `ssh -v 2 -l SSHadmin 10.2.2.1`
    → **You should see:** `Password:`, then `R3>`. Type `exit`.
11. ==**Save.**== `copy running-config startup-config` on R3; File → Save.
    → **You should see:** `Building configuration... [OK]`.

## Verify it worked

- `show ip ssh` on R3 shows `SSH Enabled - version 2.0`.
- Telnet to R3 is refused; SSH as SSHadmin works from PC-C and R2.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
R3# show ip ssh
SSH Enabled - version 2.0
Authentication timeout: 90 secs; Authentication retries: 2
```

```output
C:\>telnet 192.168.3.1
Trying 192.168.3.1 ...
% Connection refused by remote host
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `% Please define a domain-name first.` | Keys generated before the domain name | Do Step 4, then Step 5 again |
| A message starting `Please create RSA keys` after `ip ssh version 2` | Keys missing or only 512 bits | Repeat Step 5 with `1024`; answer `yes` if asked to replace keys |
| `Password required, but none set` in Step 3 | `login` set without a `password` | Add `password ciscovtypa55` under `line vty 0 4` |
| `% Connection refused by remote host` when using **SSH** | No keys, or `transport input ssh` missing | `show ip ssh` must say `SSH Enabled`; check Step 7 |
| `% Login invalid` | Wrong username or password | Both are case-sensitive |
| `Invalid Command.` on the PC | SSH typed wrongly | `ssh -l SSHadmin 192.168.3.1` |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; Practical 2 topology.
- **Diagram:** SSH from PC-C and R2 to R3 (above).
- **Main steps:** test Telnet; set `ip domain-name` and `username SSHadmin secret …`; `crypto key generate rsa` (1024); `ip ssh version 2`; on the VTY lines `login local` and `transport input ssh`; verify Telnet refused and SSH working.
- **Output:** `show ip ssh`, the refused Telnet and a successful SSH login.
- **Conclusion:** SSH v2 was configured for encrypted remote management and Telnet was disabled.

> [!example]- Full configuration (reference)
> ```text
> ! R3
> enable secret ciscoenpa55
> ip domain-name ccnasecurity.com
> username SSHadmin secret ciscosshpa55
> crypto key generate rsa
> ! (1024 at the modulus prompt)
> ip ssh version 2
> ip ssh time-out 90
> ip ssh authentication-retries 2
> line vty 0 4
>  login local
>  transport input ssh
> ```

## Why it works

Telnet sends everything, including passwords, as plain text; anyone capturing traffic can read them.

- ==SSH encrypts the whole session using keys created by `crypto key generate rsa`.==
- ==`transport input ssh` refuses Telnet; `login local` checks individual usernames== instead of one shared line password.

| What you see or type | Meaning |
|---|---|
| `enable secret ciscoenpa55` | Password for privileged mode, stored as a hash |
| `line vty 0 4` | The 5 virtual lines (0 to 4) used for remote logins: up to 5 sessions at once |
| `password …` + `login` | One shared line password (the weak method SSH replaces) |
| `Trying 192.168.3.1 ...Open` | Telnet reached R3's LAN address, its nearest interface to PC-C |
| `ip domain-name ccnasecurity.com` | Needed because keys are named hostname.domain (R3.ccnasecurity.com) |
| `username SSHadmin secret …` | A personal account, password stored as a hash |
| Modulus `[512]` → `1024` | Key length in bits; 512 is the default but too short for SSH v2 (minimum 768) |
| `SSH 1.99 has been enabled` | "1.99" means versions 1 and 2 both allowed, until `ip ssh version 2` |
| `ip ssh time-out 90` | Seconds allowed to finish logging in |
| `ip ssh authentication-retries 2` | Disconnect after 2 wrong passwords |
| `% Connection refused by remote host` | R3 rejected Telnet because the lines accept only SSH |
| `ssh -l SSHadmin 192.168.3.1` | `-l` = login (user) name |
| `ssh -v 2 -l SSHadmin 10.2.2.1` | `-v 2` = use SSH version 2; 10.2.2.1 is R3's address on the R2–R3 link |

## Try it

From PC-C, enter a wrong password twice. What happens after the second failure, and which command controls it?

## Viva questions

1. Why is Telnet insecure? *It sends everything, including passwords, in plain text.*
2. SSH port? *TCP 22 (Telnet uses TCP 23).*
3. Why set a domain name before generating keys? *The key pair is named from hostname and domain.*
4. Minimum RSA key size for SSHv2? *768 bits; 1024 or more in practice.*
5. What does `transport input ssh` do? *Allows only SSH on the VTY lines.*
6. `login` versus `login local`? *Line password versus usernames from the local database.*

## Sources

- Cisco, *Secure Shell Configuration Guide* for IOS (verify exact title for your IOS version).
- Cisco Networking Academy, CCNA Security Packet Tracer activity on syslog, NTP and SSH (verify).
- RFC 4251, *The Secure Shell (SSH) Protocol Architecture*.
