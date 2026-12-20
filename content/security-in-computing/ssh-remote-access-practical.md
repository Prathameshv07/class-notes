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
- **File:** your saved **practical2.pkt**. SSH is configured on **R3**.
- **Roll number:** Add your roll number to every hostname (hostname R1-<roll>), e.g. `hostname R1-23`, so it appears in every prompt and output in your journal. (Already done if you did it in Practical 1.)
- **Logins used:** user **SSHadmin** / **ciscosshpa55**; enable secret **ciscoenpa55**; old Telnet password **ciscovtypa55** (Steps 2–3 only).
- **Revise first (5 minutes):**
    - **Remote management:** admins configure routers over the network, through the router's 5 virtual lines (VTY 0–4), instead of a console cable.
    - **Telnet vs SSH:** Telnet (TCP 23) sends everything, including passwords, as plain text; SSH (TCP 22) encrypts the whole session.
    - **Key pair:** SSH uses a public/private key pair to set up the encryption. See [[public-key-encryption]] Q1.
    - **Line configuration mode:** `R3(config-line)#`. See [[cisco-cli-basics]].

## Steps

![Topology: the Practical 2 network (R1, R2, R3 in a row; Server0 and PC0 on Switch0 under R1; PC1 192.168.3.2 on Switch1 under R3). R3 is the SSH server: PC1 connects to it at 192.168.3.1 and R2 at 11.2.2.1 using SSH version 2 as user SSHadmin; Telnet to R3 is refused.](../assets/img/security-in-computing/ssh-remote-access-practical.svg)

**Given (setup, Step 1): start from Practical 2.**

1. ==**Open Practical 2 and save a copy.**== Open `practical2.pkt`, then **File → Save As** `practical3.pkt`.
    → **You should see:** the Practical 2 topology with the server, all links green.

**You do (the actual practical, Steps 2–11): see the problem with Telnet, then replace it with SSH.**

2. ==**Set an enable secret and a Telnet password on R3.**== This is the old, insecure way, so you see the problem first.
    ```text
    configure terminal
    enable secret ciscoenpa55
    line vty 0 4
     password ciscovtypa55
     login
    end
    ```
    → **You should see:** `R3#`, no error.

    > [!explain]
    > - `enable secret ciscoenpa55`: password for privileged mode (`#`), stored as a hash.
    > - `line vty 0 4`: the **5** virtual lines (0 to 4) used for remote logins, so up to 5 admins at once.
    > - `password` + `login`: one shared password for anyone connecting; nobody can tell the admins apart.

3. ==**Telnet in from PC1.**== PC1 → **Desktop → Command Prompt**: `telnet 192.168.3.1`, password `ciscovtypa55`.
    → **You should see:** `Trying 192.168.3.1 ...Open`, then `R3>`. It works, but the password crossed the network as **plain text**. Type `exit`.

    > [!explain]
    > - `192.168.3.1`: R3's G0/0, the router interface nearest to PC1.

4. ==**Set a domain name and create a local user on R3.**== ⭐
    ```text
    configure terminal
    ip domain-name ccnasecurity.com
    username SSHadmin secret ciscosshpa55
    ```
    → **You should see:** no message.

    > [!explain]
    > - `ip domain-name ccnasecurity.com`: needed because the key pair is named *hostname.domain* (`R3.ccnasecurity.com`). Without it, Step 5 fails.
    > - `username SSHadmin secret ciscosshpa55`: a personal account; `secret` stores the password as a hash.

5. ==**Generate the RSA key pair.**== Type the command, then answer `1024` at `How many bits in the modulus [512]:`. ⭐
    ```text
    crypto key generate rsa
    ```
    → **You should see:** `% Generating 1024 bit RSA keys, keys will be non-exportable...[OK]` and `%SSH-5-ENABLED: SSH 1.99 has been enabled`.

    > [!explain]
    > - **RSA key pair:** the public key goes to whoever connects; the private key stays on R3. They set up the encrypted session.
    > - **Modulus `[512]` → `1024`:** key length in bits. 512 is the default but too short; SSH version 2 needs at least 768.
    > - `SSH 1.99`: versions 1 **and** 2 both allowed, until Step 6.

6. ==**Set SSH version 2, a timeout and a retry limit.**==
    ```text
    ip ssh version 2
    ip ssh time-out 90
    ip ssh authentication-retries 2
    ```
    → **You should see:** no error.

    > [!explain]
    > - `ip ssh version 2`: allow only version 2 (version 1 has known weaknesses).
    > - `time-out 90`: 90 seconds to finish logging in.
    > - `authentication-retries 2`: disconnect after 2 wrong passwords, which slows password guessing.

7. ==**Allow only SSH, with local users, on the VTY lines.**== ⭐
    ```text
    line vty 0 4
     login local
     transport input ssh
    end
    ```
    → **You should see:** `R3#`.

    > [!explain]
    > - `login local`: ask for a username and password from R3's own user list (Step 4), not the shared line password.
    > - `transport input ssh`: accept only SSH on these lines; Telnet is refused.

8. ==**Try Telnet again from PC1.**== `telnet 192.168.3.1`
    → **You should see:** `% Connection refused by remote host`. Telnet is now blocked.

9. ==**Connect with SSH from PC1.**== `ssh -l SSHadmin 192.168.3.1` (lowercase L), password `ciscosshpa55`.
    → **You should see:** `Password:`, then `R3>`. Type `exit`.

    > [!explain]
    > - `-l SSHadmin`: `-l` = login (user) name.

10. ==**Connect with SSH from R2.**== On R2: `ssh -v 2 -l SSHadmin 11.2.2.1`, password `ciscosshpa55`.
    → **You should see:** `Password:`, then `R3>`. Type `exit`.

    > [!explain]
    > - `-v 2`: use SSH version 2.
    > - `11.2.2.1`: R3's G0/2, its address on the R2–R3 link; R2 reaches R3 directly over that link.

11. ==**Verify, then save.**== On R3: `show ip ssh`. Then `copy running-config startup-config` on R3, and **File → Save**. ⭐
    → **You should see:** `SSH Enabled - version 2.0` and `Authentication timeout: 90 secs; Authentication retries: 2`, then `Building configuration... [OK]`.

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
| `Invalid Command.` on the PC | SSH typed wrongly | `ssh -l SSHadmin 192.168.3.1` (lowercase L) |
| R2 cannot reach `11.2.2.1` | Wrong address on R3 G0/2 | `show ip interface brief` on R3; G0/2 must be 11.2.2.1/30 |
