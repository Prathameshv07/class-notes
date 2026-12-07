---
id: asa-dhcp-aaa-ssh-practical
title: "Practical 13: ASA DHCP, AAA and SSH"
subject: security-in-computing
unit: 4
type: practical
practical: 13
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, Cisco ASA Series General Operations CLI Configuration Guide: DHCP, AAA and management access (verify exact titles for your ASA version)"
  - "Cisco Networking Academy, CCNA Security Packet Tracer activity: Configure ASA Basic Settings and Firewall Using CLI (verify)"
---

## Aim

To configure the ASA as a DHCP server for the inside network, and to allow secure SSH management of the ASA with AAA local authentication from chosen networks only.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later.
- **File:** **Base C** (`practical12.pkt`, see [[lab-network]]). **Save As** `practical13.pkt`.
- **Logins:** ASA enable password **ciscoenpa55**; new ASA user **admin / adminpa55**.
- **Revise:** [[aaa-local-authentication-practical]] and [[ssh-remote-access-practical]]: the same ideas, in ASA syntax; [[cisco-cli-basics]].

## Diagram

```mermaid
flowchart LR
  accTitle: ASA DHCP and SSH management
  accDescr: PC-C on the inside gets its address from the ASA's DHCP server and manages the ASA over SSH. PC-A at head office, 192.168.1.3, is the one outside host also allowed to manage the ASA over SSH through the outside interface. The ASA checks logins against its local user database.
  PCC[PC-C: DHCP client, SSH] -->|inside 192.168.3.1| ASA[CCNAS-ASA: DHCP server, AAA LOCAL]
  PCA[PC-A 192.168.1.3 outside] -->|SSH to 209.165.200.226| ASA
```

## Steps

1. ==**Open Base C and save a copy**== as `practical13.pkt`.
   → **You should see:** all links green.
2. ==**Create the DHCP address pool for the inside network.**== ⭐
   ```text
   enable
   configure terminal
   dhcpd address 192.168.3.5-192.168.3.36 inside
   ```
   → **You should see:** no error.
3. ==**Turn on the DHCP server on the inside interface.**==
   ```text
   dhcpd enable inside
   ```
   → **You should see:** no error.
4. ==**Make PC-C a DHCP client.**== PC-C → Desktop → IP Configuration → **DHCP**.
   → **You should see:** an address from 192.168.3.5 upwards, mask 255.255.255.0 and gateway 192.168.3.1.
5. ==**Create a local user and use it for SSH logins.**== ⭐
   ```text
   username admin password adminpa55
   aaa authentication ssh console LOCAL
   ```
   → **You should see:** no error.
6. ==**Generate the RSA key pair.**== ⭐ Answer `yes` if asked to replace existing keys.
   ```text
   crypto key generate rsa modulus 1024
   ```
   → **You should see:** a message that the keys are being generated, then the prompt again.
7. ==**Allow SSH only from the inside network and the outside host.**== ⭐
   ```text
   ssh 192.168.3.0 255.255.255.0 inside
   ssh 192.168.1.3 255.255.255.255 outside
   ssh timeout 10
   ```
   → **You should see:** no error.
8. ==**Log in from PC-C.**== Command Prompt: `ssh -l admin 192.168.3.1`, password `adminpa55`.
   → **You should see:** `Password:`, then `CCNAS-ASA>`.
9. ==**Log in from outside.**== PC-A: `ssh -l admin 209.165.200.226`; then try the same from the server (192.168.1.5), Command Prompt.
   → **You should see:** `CCNAS-ASA>` from PC-A; the server is refused (it is not in an `ssh` line).
10. ==**Save.**== `write memory` on the ASA; File → Save.
    → **You should see:** `[OK]`.

## Verify it worked

- PC-C received a 192.168.3.x address and can still ping PC-A (192.168.1.3).
- `show ssh` lists the two allowed sources, and SSH as **admin** works from the inside network and from PC-A only.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
C:\>ipconfig
   IPv4 Address......................: 192.168.3.5
   Subnet Mask.......................: 255.255.255.0
   Default Gateway...................: 192.168.3.1
```

```output
C:\>ssh -l admin 192.168.3.1

Password:

CCNAS-ASA>
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| PC-C shows `DHCP request failed` or a 169.254.x.x address | `dhcpd enable inside` missing, or pool not on the inside subnet | Repeat Steps 2–3; the pool must be inside 192.168.3.0/24 |
| `% Connection refused by remote host` on SSH | No RSA keys, or the source is not in an `ssh` line | Do Step 6; check `show ssh` |
| SSH works from inside but not from outside | Outside host address in the `ssh` line is wrong | `ssh 192.168.1.3 255.255.255.255 outside` |
| `% Login invalid` / authentication failed | Wrong user or password, or AAA line missing | Check `username admin` and `aaa authentication ssh console LOCAL` |
| PC-C loses the outside after switching to DHCP | Wrong gateway handed out | `show dhcpd binding`; gateway should be 192.168.3.1 |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; Base C (ASA at the branch).
- **Diagram:** DHCP to PC-C and SSH from inside and from PC-A (above).
- **Main steps:** `dhcpd address 192.168.3.5-192.168.3.36 inside` and `dhcpd enable inside`; PC-C on DHCP; `username admin password …` and `aaa authentication ssh console LOCAL`; `crypto key generate rsa modulus 1024`; `ssh <network> <mask> <interface>` for allowed sources; test.
- **Output:** PC-C's DHCP address and successful SSH logins.
- **Conclusion:** the ASA served inside addresses by DHCP and allowed SSH management, authenticated locally, from approved sources only.

> [!example]- Full configuration (reference)
> ```text
> dhcpd address 192.168.3.5-192.168.3.36 inside
> dhcpd enable inside
> username admin password adminpa55
> aaa authentication ssh console LOCAL
> crypto key generate rsa modulus 1024
> ssh 192.168.3.0 255.255.255.0 inside
> ssh 192.168.1.3 255.255.255.255 outside
> ssh timeout 10
> ```

## Why it works

- ==`dhcpd` turns the ASA into a DHCP server==; it gives out addresses from the pool and its own inside address as the gateway.
- ==`aaa authentication ssh console LOCAL` makes SSH logins use the ASA's own user database==, so each admin has an account.
- ==The ASA accepts SSH only from sources listed in `ssh <address> <mask> <interface>` lines==: an access list for management, applied per interface.
- SSH needs RSA keys, just as on a router.

| What you see or type | Meaning |
|---|---|
| `dhcpd address 192.168.3.5-192.168.3.36 inside` | Pool of 32 addresses; .1 (ASA) to .4 stay free for fixed devices |
| `dhcpd enable inside` | Start the DHCP service on the inside interface |
| Gateway `192.168.3.1` handed out | The ASA gives its own inside address as the gateway |
| `username admin password adminpa55` | Local ASA account (the ASA stores it encrypted) |
| `aaa authentication ssh console LOCAL` | SSH logins are checked against the local database; `LOCAL` is in capitals on the ASA |
| `modulus 1024` | RSA key length in bits |
| `ssh 192.168.3.0 255.255.255.0 inside` | Any host on the inside network may use SSH (the ASA uses a normal mask, not a wildcard) |
| `ssh 192.168.1.3 255.255.255.255 outside` | Only PC-A from outside; `255.255.255.255` = exactly one host |
| `ssh timeout 10` | Disconnect an idle SSH session after 10 minutes |
| `209.165.200.226` | PC-A must use the ASA's outside address; it has no route to 192.168.3.1 |
| `CCNAS-ASA>` | Logged in at user level; `enable` gives `#` |

## Try it

Remove the outside `ssh` line. Can the outside host still log in? Why is limiting outside management important?

## Viva questions

1. Which command enables DHCP on an ASA interface? *`dhcpd enable <interface name>`.*
2. What does `aaa authentication ssh console LOCAL` do? *Authenticates SSH logins against the local user database.*
3. How does the ASA restrict who may use SSH? *With `ssh <address> <mask> <interface>` lines.*
4. Why generate RSA keys? *SSH uses them to set up the encrypted session.*
5. Why allow SSH from outside only from one host? *To reduce the attack surface on the firewall's management.*

## Sources

- Cisco, *Cisco ASA Series General Operations CLI Configuration Guide*: DHCP, AAA, management access (verify exact titles for your ASA version).
- Cisco Networking Academy, CCNA Security Packet Tracer activity: Configure ASA Basic Settings and Firewall Using CLI (verify).
