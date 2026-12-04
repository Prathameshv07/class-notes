---
id: firewalls
title: "Firewalls: Concepts and Capabilities"
subject: security-in-computing
unit: 3
type: theory
syllabus: [UITVI-001]
status: draft
sources:
  - "William Stallings, Cryptography and Network Security, chapter on firewalls (verify)"
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on firewalls (verify)"
  - "NIST SP 800-41 Rev. 1, Guidelines on Firewalls and Firewall Policy"
---

## Why should you care?

Connect a new, unprotected computer directly to the internet and, within minutes, automated scanners will start knocking on its ports, trying known passwords and exploits. They are not after you personally; they scan every address, all the time.

A firewall decides which of those knocks are answered. It is the most common security device in the world: in your home Wi-Fi router, in your laptop's operating system, in every company and data centre.

But a firewall is often misunderstood. It is not a magic shield. Knowing what each type of firewall can and cannot see is what lets you use it well.

## In one line

A firewall is a hardware or software system that enforces an access policy between networks or hosts by allowing or blocking traffic according to rules.

## Diagram

```mermaid
flowchart LR
  accTitle: Firewall between an internal network and the internet
  accDescr: Traffic from the internet reaches the firewall, which checks it against its rule base. Allowed traffic passes to the internal network; blocked traffic is dropped and logged.
  I[Internet: untrusted] --> F{Firewall: check rules}
  F -->|allowed| N[Internal network]
  F -->|blocked| X[Dropped and logged]
```

> [!card] filter · Packet filter
> Checks each packet's addresses and ports. Fast, no memory.

> [!card] layers · Stateful firewall
> Remembers connections; lets replies back in.

> [!card] scan-search · Application gateway
> Understands the application, such as HTTP or email.

> [!card] shield-check · Next-generation firewall
> Adds application identity, users and intrusion prevention.

## Analogy and real-life example

**Analogy: the security desk of an office building.** A basic guard checks only the visitor's company name on a list (packet filter). A better guard also remembers who went in and lets only those people come back out with their visitor pass (stateful). The best desk opens each parcel and checks what is inside (application gateway).

**Real example: your Wi-Fi router.** Your home router blocks all connections started from the internet, but allows replies to the websites you open. That is a stateful firewall. It is why a PC behind a home router is much safer than one connected directly to the internet.

## Explained

### Q1. What is a firewall? ⭐

==A firewall is a system that controls traffic between networks or hosts according to a security policy, allowing permitted traffic and blocking the rest.==

- ==**Placed at a boundary:**== between the internet and a company, or between internal zones ([[zones-of-trust]]).
- ==**Works from a rule base:**== an ordered list of allow and deny rules.
- ==**Default deny:**== traffic not explicitly allowed is blocked.
- ==**Can be hardware or software:**== a dedicated appliance, or software on a host.

### Q2. What are the capabilities of a firewall? ⭐

- ==**Traffic filtering:**== by address, port, protocol, connection state or application.
- ==**Network Address Translation (NAT):**== hides internal addresses behind a public one.
- ==**VPN termination:**== encrypted tunnels for remote users and branch offices.
- ==**Logging and alerting:**== records allowed and blocked traffic for investigation.
- ==**Zone separation:**== enforces rules between DMZ, internal and restricted zones.
- ==**Application control (NGFW):**== allows or blocks specific applications.

### Q3. Explain packet-filtering firewalls. ⭐

==A packet-filtering firewall checks each packet's header against rules and allows or drops it, without remembering earlier packets.==

- ==**Checks:**== source and destination IP address, protocol, source and destination port, interface.
- ==**Advantages:**== simple, fast, cheap; built into every router (router ACLs, practical 5).
- ==**Disadvantages:**== no memory of connections, so return traffic needs extra rules; cannot see application content; fooled by spoofed addresses.

### Q4. What is a stateful inspection firewall? ⭐

==A stateful firewall keeps a state table of active connections and allows packets that belong to a connection it has seen started.==

- ==**State table:**== records source, destination, ports and connection state for each session.
- ==**Replies allowed automatically:**== only traffic matching an existing session from inside may come back in.
- ==**Safer than packet filters:**== outsiders cannot start connections inward unless a rule allows it.
- **Example:** the Zone-Based Policy Firewall in practical 7, and every home router.

### Q5. What is an application-level gateway (proxy firewall)?

==An application-level gateway acts as a middleman for a specific application: clients connect to the proxy, and the proxy connects to the server on their behalf.==

- ==**Sees full content:**== can block specific commands, files or websites.
- ==**Hides internal hosts:**== the outside sees only the proxy.
- ==**Strong logging**== of user activity.
- ==**Slower,**== and needs a separate proxy for each application.

A **circuit-level gateway** works at the session level: it checks that a TCP session is valid, then relays data without inspecting it.

### Q6. What is a next-generation firewall (NGFW)?

==A next-generation firewall combines stateful filtering with application awareness, user identity and intrusion prevention in one device.==

- ==**Application identification:**== recognises WhatsApp or YouTube regardless of port.
- ==**User-based rules:**== "staff may use social media; labs may not".
- ==**Built-in IPS**== and malware filtering.
- ==**TLS inspection**== to examine encrypted traffic (with privacy and performance costs).

### Q7. What are the limitations of firewalls?

- ==**Insider threats:**== cannot stop misuse by people already inside the boundary.
- ==**Allowed channels:**== attacks through permitted ports (a malicious website over HTTPS) may pass.
- ==**Encrypted traffic:**== content is hidden unless the firewall decrypts it.
- ==**Bypass paths:**== a personal hotspot or rogue Wi-Fi goes around the firewall.
- ==**Misconfiguration:**== one overly broad rule can open everything.
- ==**Social engineering**== targets people, not packets.

### Q8. Compare stateless and stateful firewalls. [2M]

| Point | Stateless (packet filter) | Stateful |
|---|---|---|
| ==Memory of connections== | None; each packet judged alone | Keeps a state table |
| ==Return traffic== | Needs separate rules | Allowed automatically |
| ==Security== | Lower | Higher |
| ==Speed== | Faster | Slightly slower |

### Q9. What is the difference between a host-based and a network-based firewall? [2M]

- ==**Network-based:**== a separate device protecting a whole network at a boundary (for example a Cisco ASA).
- ==**Host-based:**== software on one computer protecting only that host (for example Windows Defender Firewall).
- Use both: the host firewall still protects a laptop on public Wi-Fi.

> [!beyond] Beyond the syllabus
> Cloud providers offer firewalls as services (security groups, web application firewalls, cloud firewalls), configured through policy instead of physical boxes.

## Key points

> [!important] Key points
> - Firewall: enforces an access policy between networks or hosts using an ordered rule base with default deny.
> - Capabilities: filtering, NAT, VPN termination, logging, zone separation, application control.
> - Packet filter: checks headers only; fast but no memory, no content inspection.
> - Stateful: state table of connections; replies allowed automatically.
> - Application gateway (proxy): full content inspection per application; slower. Circuit-level gateway: validates sessions only.
> - NGFW: stateful + application identity + user identity + IPS (+ TLS inspection).
> - Limitations: insiders, attacks via allowed ports, encrypted traffic, bypass paths, misconfiguration, social engineering.

## Common mistakes

> [!warning] Common mistake
> Believing a firewall stops all attacks. It controls which traffic may pass; it does not make allowed traffic safe or stop insiders.

> [!warning] Common mistake
> Confusing stateful inspection with application inspection. A stateful firewall tracks connections but does not read the application content; an application gateway does.

## Sources

- William Stallings, *Cryptography and Network Security*, Pearson, chapter on firewalls (verify).
- Mark Rhodes-Ousley, *Information Security: The Complete Reference*, 2nd ed., McGraw-Hill, chapter on firewalls (verify).
- NIST Special Publication 800-41 Revision 1, *Guidelines on Firewalls and Firewall Policy*.
