---
id: site-to-site-ipsec-vpn-practical
title: "Practical 11: Site-to-Site IPsec VPN"
subject: security-in-computing
unit: 3
type: practical
practical: 11
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, Security for VPNs with IPsec Configuration Guide (verify exact title for your IOS version)"
  - "Cisco Networking Academy, CCNA Security Packet Tracer activity: Configure and Verify a Site-to-Site IPsec VPN Using CLI (verify)"
  - "RFC 4301, Security Architecture for the Internet Protocol"
---

## Aim

To configure and verify a site-to-site IPsec VPN between two routers, so that traffic between their LANs is encrypted while crossing the network in between.

## Before the lab

- **Software:** Cisco Packet Tracer 8.x or later.
- **File:** **Base A** (`practical4.pkt`, see [[lab-network]]). R1 (head office) and R3 (branch) are the VPN gateways; R2 plays the ISP.
- **Logins:** R1 console **Admin1 / admin1pa55**, enable **ciscoenpa55**.
- **Revise:** [[symmetric-encryption]], [[public-key-encryption]] (key exchange) and hashes for integrity; [[lab-network]].

## Diagram

```mermaid
flowchart LR
  accTitle: Site-to-site IPsec VPN between R1 and R3
  accDescr: PC-A's LAN behind R1 and PC-C's LAN behind R3 are joined by an encrypted IPsec tunnel between R1's G0/1 address 10.1.1.1 and R3's G0/1 address 10.2.2.1. R2 in the middle forwards the encrypted packets but cannot read them.
  PCA[LAN 192.168.1.0/24] --- R1[R1 10.1.1.1]
  R1 ===|IPsec tunnel through R2| R3[R3 10.2.2.1]
  R3 --- PCC[LAN 192.168.3.0/24]
```

| Setting | Value (both routers) |
|---|---|
| Phase 1 (ISAKMP) | AES-256, pre-shared key `vpnpa55`, DH group 5 |
| Phase 2 (IPsec) | Transform set `VPN-SET`: `esp-aes esp-sha-hmac` |
| Interesting traffic | 192.168.1.0/24 ↔ 192.168.3.0/24 |

## Steps

1. ==**Open Practical 4 and save a copy**== as `practical11.pkt`. PC-A: `ping 192.168.3.3`.
   → **You should see:** replies (no VPN yet; traffic is not encrypted).
2. ==**Enable the security licence on R1 and R3, then save and reload each.**==
   ```text
   configure terminal
   license boot module c2900 technology-package securityk9
   end
   copy running-config startup-config
   reload
   ```
   → **You should see:** both routers restart; `show version` lists `securityk9`.
3. ==**Define the interesting traffic on R1.**== ⭐
   ```text
   configure terminal
   access-list 110 permit ip 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255
   ```
   → **You should see:** no message.
4. ==**Create the phase 1 (ISAKMP) policy and key on R1.**== ⭐
   ```text
   crypto isakmp policy 10
    encryption aes 256
    authentication pre-share
    group 5
   exit
   crypto isakmp key vpnpa55 address 10.2.2.1
   ```
   → **You should see:** no error.
5. ==**Create the phase 2 transform set and crypto map on R1.**== ⭐
   ```text
   crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
   crypto map VPN-MAP 10 ipsec-isakmp
    set peer 10.2.2.1
    set transform-set VPN-SET
    match address 110
   exit
   ```
   → **You should see:** `% NOTE: This new crypto map will remain disabled until a peer and a valid access list have been configured.` (before `set peer`); then no error.
6. ==**Apply the crypto map to R1's WAN interface.**== ⭐
   ```text
   interface g0/1
    crypto map VPN-MAP
   end
   ```
   → **You should see:** `%CRYPTO-6-ISAKMP_ON_OFF: ISAKMP is ON`.
7. ==**Mirror Steps 3–6 on R3.**==
   ```text
   configure terminal
   access-list 110 permit ip 192.168.3.0 0.0.0.255 192.168.1.0 0.0.0.255
   crypto isakmp policy 10
    encryption aes 256
    authentication pre-share
    group 5
   exit
   crypto isakmp key vpnpa55 address 10.1.1.1
   crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
   crypto map VPN-MAP 10 ipsec-isakmp
    set peer 10.1.1.1
    set transform-set VPN-SET
    match address 110
   exit
   interface g0/1
    crypto map VPN-MAP
   end
   ```
   → **You should see:** `%CRYPTO-6-ISAKMP_ON_OFF: ISAKMP is ON`.
8. ==**Send interesting traffic.**== PC-A: `ping 192.168.3.3`.
   → **You should see:** replies (the first may time out while the tunnel is set up).
9. ==**Check that packets are encrypted.**== On R1: `show crypto ipsec sa`.
   → **You should see:** `#pkts encaps` and `#pkts encrypt` counts above zero.
10. ==**Save.**== `copy running-config startup-config` on R1 and R3; File → Save.
    → **You should see:** `Building configuration... [OK]`.

## Verify it worked

- `show crypto ipsec sa` on R1 shows encrypted and decrypted packet counts rising after each ping.
- `show crypto isakmp sa` shows a phase 1 association between 10.1.1.1 and 10.2.2.1 in state `QM_IDLE`.

## Output

> [!warning] Replace with your own output
> Paste your real output, or a screenshot with alt text in `content/assets/img/security-in-computing/`.

```output
R1# show crypto ipsec sa
interface: GigabitEthernet0/1
    Crypto map tag: VPN-MAP, local addr 10.1.1.1
   local  ident (addr/mask/prot/port): (192.168.1.0/255.255.255.0/0/0)
   remote ident (addr/mask/prot/port): (192.168.3.0/255.255.255.0/0/0)
   current_peer 10.2.2.1 port 500
    #pkts encaps: 3, #pkts encrypt: 3, #pkts digest: 3
    #pkts decaps: 3, #pkts decrypt: 3, #pkts verify: 3
```

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `% Invalid input detected` on `crypto isakmp` | Security licence not active | Do Step 2 including the reload |
| Counters stay at 0 | No interesting traffic yet, or ACL 110 does not match | Ping between the LANs (not to router addresses); check ACL 110 on both routers |
| Pings fail after Step 6 but work again after Step 7 | Normal: R1 encrypts but R3 cannot decrypt until it is configured | Finish Step 7 |
| Tunnel never forms | Key, peer address or policy differs between R1 and R3 | Compare `show run` sections; key `vpnpa55`, peers 10.2.2.1 and 10.1.1.1 |
| Tunnel never forms after copying R1's commands to R3 | ACL 110 or the peer address was copied unchanged | On R3, ACL source is 192.168.3.0, destination 192.168.1.0, and the peer is 10.1.1.1 |

## Journal

- **Aim:** as above.
- **Requirements:** Cisco Packet Tracer; Practical 4 topology; security licence on R1 and R3.
- **Diagram:** the IPsec tunnel between R1 and R3 (above).
- **Main steps:** ACL 110 for interesting traffic; `crypto isakmp policy 10` (AES-256, pre-share, group 5) and `crypto isakmp key vpnpa55 address <peer>`; `crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac`; `crypto map VPN-MAP 10 ipsec-isakmp` with peer, transform set and ACL; `crypto map VPN-MAP` on G0/1; mirror on R3; verify.
- **Output:** `show crypto ipsec sa` with encrypt/decrypt counts.
- **Conclusion:** a site-to-site IPsec VPN encrypted all traffic between the two LANs across the untrusted network.

> [!example]- Full configuration (reference)
> ```text
> ! R1 (R3 mirrors: ACL source/destination swapped, peer 10.1.1.1)
> access-list 110 permit ip 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255
> crypto isakmp policy 10
>  encryption aes 256
>  authentication pre-share
>  group 5
> crypto isakmp key vpnpa55 address 10.2.2.1
> crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
> crypto map VPN-MAP 10 ipsec-isakmp
>  set peer 10.2.2.1
>  set transform-set VPN-SET
>  match address 110
> interface g0/1
>  crypto map VPN-MAP
> ```

## Why it works

**What is the problem?** Head-office and branch traffic crosses R2, the ISP. Anyone at the ISP could read or change it.

**How do the routers agree on a secret?** In **phase 1 (IKE)**, R1 and R3 prove who they are with the pre-shared key and use Diffie-Hellman to agree on keys without sending them.

**How is the data protected?** In **phase 2**, every packet between the two LANs is encrypted (AES) and fingerprinted (SHA) inside an IPsec tunnel. ==R2 still forwards the packets but sees only scrambled data.==

Steps 2–7 set up the tunnel; Steps 8–9 prove it works.

| What you see or type | Meaning |
|---|---|
| `access-list 110 permit ip 192.168.1.0 … 192.168.3.0 …` | "Interesting traffic": only head office ↔ branch LAN traffic is encrypted |
| `crypto isakmp policy 10` | Phase 1 settings; `10` is a priority number (lower is tried first) |
| `encryption aes 256` | Phase 1 encrypted with AES, 256-bit key |
| `authentication pre-share` | Routers prove identity with a shared key |
| `group 5` | Diffie-Hellman group 5 (1536-bit) for agreeing on keys |
| `crypto isakmp key vpnpa55 address 10.2.2.1` | The shared key, used only with this peer |
| `transform-set VPN-SET esp-aes esp-sha-hmac` | Phase 2: ESP encrypts with AES and checks integrity with SHA-HMAC |
| `crypto map VPN-MAP 10 ipsec-isakmp` | Ties it together; `10` = entry number; keys made by IKE |
| `set peer` / `match address 110` | The router at the other end / which traffic uses the tunnel |
| `%CRYPTO-6-ISAKMP_ON_OFF: ISAKMP is ON` | The interface is now ready to build tunnels |
| `local ident` / `remote ident` | The two LANs protected by the tunnel |
| `current_peer 10.2.2.1 port 500` | IKE talks on UDP port 500 |
| `#pkts encaps / encrypt / digest` | Packets wrapped, encrypted and fingerprinted on the way out |
| `#pkts decaps / decrypt / verify` | Packets unwrapped, decrypted and checked on the way in |
| `QM_IDLE` | Phase 1 is complete and idle, ready for phase 2 ("quick mode") |

## Try it

Ping from R1 itself to PC-C. Do the encryption counters increase? Why not? (Hint: which source address does the router use, and does it match ACL 110?)

## Viva questions

1. What is a site-to-site VPN? *An encrypted tunnel joining two networks across an untrusted network.*
2. What happens in IKE phase 1 and phase 2? *Phase 1 authenticates peers and builds a secure channel; phase 2 sets up the IPsec tunnel for data.*
3. What is a transform set? *The chosen IPsec protocols and algorithms, such as ESP with AES and SHA-HMAC.*
4. What is interesting traffic? *Traffic matched by the crypto ACL, which triggers and uses the tunnel.*
5. ESP versus AH? *ESP encrypts and authenticates; AH only authenticates.*
6. Why mirror ACLs on both peers? *Each side must agree which traffic belongs in the tunnel.*

## Sources

- Cisco, *Security for VPNs with IPsec Configuration Guide* (verify exact title for your IOS version).
- Cisco Networking Academy, CCNA Security Packet Tracer activity: Configure and Verify a Site-to-Site IPsec VPN Using CLI (verify).
- RFC 4301, *Security Architecture for the Internet Protocol*.
