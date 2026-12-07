---
id: aaa-local-authentication-practical
title: "Practical 4: AAA with Local Authentication"
subject: security-in-computing
unit: 1
type: practical
practical: 4
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, Authentication, Authorization, and Accounting Configuration Guide (verify exact title for your IOS version)"
  - "Cisco Networking Academy, CCNA Security Packet Tracer activity: Configure AAA Authentication on Cisco Routers, Part 1 (verify)"
---

## Aim

To enable AAA on a Cisco router and authenticate console and SSH logins against local user accounts.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later (free from Cisco Networking Academy).
- **File:** your saved **practical3.pkt** (Practicals 1–3 working). AAA is configured on **R1**. Saved at the end, this file is **Base A** of the [[lab-network]]: keep it safe.
- **Logins used:** user **Admin1** / **admin1pa55**; enable secret **ciscoenpa55**.
- **Revise:** [[authentication]] and [[authorization]] (what A, A and A mean); the SSH steps in [[ssh-remote-access-practical]]; [[cisco-cli-basics]].

> [!warning] Avoid locking yourself out
> After Step 3 the console asks for a username. Create the user in Step 2 **before** turning AAA on.

## Diagram

```mermaid
flowchart LR
  accTitle: Topology for AAA local authentication
  accDescr: An administrator logs in to R1 directly through the console and remotely from PC-A using SSH. R1 checks both logins against its local user database through AAA.
  CON[Console] -->|login| R1[R1: AAA with local database]
  PCA[PC-A 192.168.1.3] -->|SSH| R1
```

## Steps

1. ==**Open Practical 3 and save a copy**== as `practical4.pkt`.
   → **You should see:** the Practical 3 topology, all links green.
2. ==**Create the local user and an enable secret**== on R1. ⭐
   ```text
   configure terminal
   username Admin1 secret admin1pa55
   enable secret ciscoenpa55
   ```
   → **You should see:** no message.
3. ==**Turn on AAA.**== ⭐
   ```text
   aaa new-model
   ```
   → **You should see:** no message; your current session stays open.
4. ==**Create the default login list**== using the local database. ⭐
   ```text
   aaa authentication login default local
   ```
   → **You should see:** no message.
5. ==**Apply the default list to the console.**==
   ```text
   line console 0
    login authentication default
   end
   ```
   → **You should see:** the prompt `R1#`.
6. ==**Test the console login.**== Type `exit`, then press Enter.
   → **You should see:** `User Access Verification` and `Username:`. Log in as Admin1; you reach `R1>`. Type `enable` and the secret to reach `R1#`.
7. ==**Prepare SSH on R1**== (R1 has no keys yet). Answer `1024` at the modulus prompt.
   ```text
   configure terminal
   ip domain-name ccnasecurity.com
   crypto key generate rsa
   ip ssh version 2
   ```
   → **You should see:** `% Generating 1024 bit RSA keys, keys will be non-exportable...[OK]`.
8. ==**Create a named login list for SSH.**== ⭐
   ```text
   aaa authentication login SSH-LOGIN local
   ```
   → **You should see:** no message.
9. ==**Apply the named list to the VTY lines**== and allow only SSH.
   ```text
   line vty 0 4
    login authentication SSH-LOGIN
    transport input ssh
   end
   ```
   → **You should see:** `R1#`, and no `AAA: Warning` message.
10. ==**Log in from PC-A over SSH.**== Command Prompt: `ssh -l Admin1 192.168.1.1`, password `admin1pa55`.
    → **You should see:** `Password:`, then `R1>`.
11. ==**Save.**== `copy running-config startup-config` on R1; File → Save.
    → **You should see:** `Building configuration... [OK]`.

## Verify it worked

- **Console:** after logging out, R1 asks for `Username:` and accepts only Admin1.
- **SSH:** PC-A logs in as Admin1; a wrong password gives `% Login invalid`.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
User Access Verification

Username: Admin1
Password:

R1>
```

```output
C:\>ssh -l Admin1 192.168.1.1

Password:

R1>
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| Every console login gives `% Login invalid` | AAA turned on before the user existed, or a typo (both are case-sensitive) | Close **without saving**, reopen `practical3.pkt`, and do Step 2 before Step 3 |
| `AAA: Warning authentication list "SSH-LOGIN" is not defined for LOGIN.` | List name on the VTY lines differs from Step 8 | Use exactly `SSH-LOGIN` in both places |
| Console asks only `Password:`, not `Username:` | Step 3 or Step 5 missing | Repeat Steps 3–5 |
| `% Connection refused by remote host` from PC-A | No RSA keys on R1, or `transport input ssh` missing | Do Step 7 on **R1**; check `show ip ssh` says `SSH Enabled` |
| `% Please define a domain-name first.` | Keys generated before the domain name | Set `ip domain-name`, then generate the keys |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; Practical 3 topology (three 2911 routers, two switches, PC-A, PC-C, server).
- **Diagram:** the console and SSH logins to R1 (above).
- **Main steps:** create the local user (`username Admin1 secret …`); turn on AAA (`aaa new-model`); default list (`aaa authentication login default local`) on the console; named list (`aaa authentication login SSH-LOGIN local`) on the VTY lines with SSH only; test both logins.
- **Output:** the console `Username:` login and the SSH login from PC-A.
- **Conclusion:** AAA with local authentication was configured; console and SSH logins now require an individual username and password.

> [!example]- Full configuration (reference)
> ```text
> username Admin1 secret admin1pa55
> enable secret ciscoenpa55
> aaa new-model
> aaa authentication login default local
> aaa authentication login SSH-LOGIN local
> ip domain-name ccnasecurity.com
> crypto key generate rsa
> ip ssh version 2
> line console 0
>  login authentication default
> line vty 0 4
>  login authentication SSH-LOGIN
>  transport input ssh
> ```

## Why it works

Shared line passwords cannot tell admins apart. AAA gives each admin an individual account and one login policy for every access method.

- ==`aaa new-model` switches login control from line passwords to AAA method lists.==
- ==A **default** list applies to every line without a named list; a **named** list applies only where you assign it.==

| What you see or type | Meaning |
|---|---|
| `username Admin1 secret admin1pa55` | Personal account; `secret` stores a hash |
| `aaa new-model` | Turn on AAA; from now on, method lists decide logins |
| `aaa authentication login default local` | The **default** list checks the **local** user database |
| `line console 0` | The physical console port (only one: 0) |
| `login authentication default` | Use the default list on this line |
| `User Access Verification` / `Username:` | The AAA login prompt, replacing the old `Password:` prompt |
| `SSH-LOGIN` | A list name you choose; it must match exactly where it is used |
| `line vty 0 4` | The 5 remote-login lines |
| `% Login invalid` | Username or password wrong (both case-sensitive) |
| `AAA: Warning authentication list … is not defined` | A line uses a list name that was never created |
| `group tacacs+ local` (in real networks) | Ask the central server first, fall back to local accounts if it is down |

## Try it

Create a second user `Admin2` and log in with it over SSH. Why are individual accounts better than one shared line password?

## Viva questions

1. What does AAA stand for? *Authentication, Authorization and Accounting.*
2. What does `aaa new-model` do? *Enables AAA; logins are then controlled by method lists instead of line passwords.*
3. What is a method list? *An ordered list of authentication methods (local, TACACS+, RADIUS) applied to a login type.*
4. Default versus named method list? *The default applies to all lines automatically; a named list only to lines it is assigned to.*
5. Why is local AAA weaker than server-based AAA? *Accounts live on each device separately and there is no central accounting log.*
6. Name two AAA server protocols. *TACACS+ (Cisco, TCP 49) and RADIUS (open standard, UDP 1812/1813).*

## Sources

- Cisco, *Authentication, Authorization, and Accounting Configuration Guide* for IOS (verify exact title for your IOS version).
- Cisco Networking Academy, CCNA Security Packet Tracer activity: Configure AAA Authentication on Cisco Routers, Part 1 (verify).
