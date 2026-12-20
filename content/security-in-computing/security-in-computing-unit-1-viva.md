---
id: security-in-computing-unit-1-viva
title: "Unit 1 Practical Viva: Router Security and Authentication"
subject: security-in-computing
unit: 1
type: viva
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, IP Routing: OSPF Configuration Guide, OSPF message digest (MD5) authentication (verify exact title for your IOS version)"
  - "RFC 2328, OSPF Version 2, Appendix D (Authentication)"
---

## Viva questions

Covers Practicals 1–3 so far; Practical 4 questions are added when it is converted.

### Q1. Why does a routing protocol like OSPF need authentication?

OSPF believes any router that speaks to it. A rogue router could announce fake routes and pull traffic through itself (to read it) or into nowhere (to cut the network off). Authentication makes a router prove it knows a shared secret before its routes are accepted.

### Q2. How is MD5 authentication safer than plain-text authentication?

Plain-text authentication sends the password inside every OSPF packet, so anyone capturing traffic can read it. MD5 sends only a fingerprint made from the message and the secret; the receiver makes the same fingerprint and compares. The secret itself never travels.

### Q3. Which two commands turn on OSPF MD5 authentication, and where does each go?

`ip ospf message-digest-key 1 md5 <secret>` goes on each interface that has an OSPF neighbour; it sets the key. `area 0 authentication message-digest` goes under `router ospf`; it makes MD5 required in area 0.

### Q4. After you added the key on R1 only, the R1–R2 neighbour went down. Why, and why is that a good sign?

R1 now ignores hellos that carry no valid fingerprint, and R2 had no key yet. After 40 seconds (the dead timer) R1 dropped R2. It proves the check works: a router without the key is refused. The neighbour came back as soon as R2 had the same key.

### Q5. Why does the key go only on router-to-router interfaces and not on the LAN interfaces?

The LAN interfaces are passive: OSPF advertises the LAN but sends no hellos there, because only PCs are attached. With no OSPF neighbour on that interface, there is nothing to authenticate.

### Q6. Which values must match on both routers of a link, and which need not?

The area number, the key ID and the secret (case-sensitive) must match, or the routers never become neighbours. The OSPF process number (`router ospf 1`) and the router ID are local and may differ.

### Q7. Why must you test the network before adding authentication?

If the ping fails after adding security, you cannot tell whether the fault is cabling, addressing, OSPF or the key. Proving the network works first means any later failure must come from the authentication step.

### Q8. Is MD5 still a strong choice today?

No. MD5 has known weaknesses, so newer routers prefer HMAC-SHA authentication where supported. MD5 is still far better than no authentication or plain text, and it is what the syllabus and Packet Tracer use.

### Q9. Why should every router use the same authenticated time and send its logs to a syslog server?

Logs are evidence; correct, shared time (NTP, UDP 123) lets events from different routers be put in order, and NTP authentication stops an attacker from shifting the clocks to spoil that evidence. Sending logs to a syslog server (UDP 514) keeps a copy off the router, whose own log is small, lost on restart and could be erased by an intruder.

### Q10. Why is SSH used instead of Telnet, and what does a router need before SSH works?

Telnet (TCP 23) sends everything, including passwords, as plain text; SSH (TCP 22) encrypts the whole session. Before SSH works the router needs a hostname and a domain name (to name the key pair), an RSA key pair of at least 768 bits (1024 in our lab), a local user with `login local`, and `transport input ssh` on the VTY lines so Telnet is refused.
