---
id: voip-and-pbx-security
title: VoIP and PBX Security
subject: security-in-computing
unit: 3
type: theory
syllabus: [UITVI-001]
status: draft
sources:
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapters on VoIP and PBX security (verify)"
  - "NIST SP 800-58, Security Considerations for Voice Over IP Systems"
---

## Why should you care?

A company comes back after a long weekend to a telephone bill of several lakh rupees. Over two days, its office phone system made thousands of calls to premium-rate international numbers. Nobody in the office made them.

Attackers had found the phone system's remote access with its default PIN and used it to sell cheap international calls. This is **toll fraud**, and it costs businesses worldwide large sums every year.

Office phones today are no longer separate copper lines; they are computers on the same network as everything else. That means they inherit all the network's attacks, plus a few of their own.

## In one line

VoIP and PBX security protects voice systems from eavesdropping, toll fraud, impersonation and denial of service, by securing the phone system, the network that carries calls, and the protocols used for signalling and audio.

## Diagram

```mermaid
flowchart LR
  accTitle: A business VoIP system and its main protections
  accDescr: IP phones on a separate voice VLAN connect to the IP PBX call server. The PBX connects to the telephone network or internet through a session border controller and firewall. Signalling uses SIP over TLS and audio uses SRTP for encryption.
  P[IP phones on voice VLAN] -->|SIP over TLS + SRTP| PBX[IP PBX call server]
  PBX --> SBC[Session border controller + firewall]
  SBC --> T[Internet telephony provider / PSTN]
```

## Analogy and real-life example

**Analogy: a hotel switchboard.** The old switchboard operator connected guests' calls and kept a register. If a stranger walks in, pretends to be the manager and tells the operator to connect long-distance calls all night, the hotel pays. Today the "operator" is software, and the "stranger" can call in from anywhere if the system is left with default passwords.

**Real example: vishing in India.** Fraudsters call pretending to be bank officers, often spoofing caller IDs, to get OTPs and card details. Telecom regulators and banks repeatedly warn customers that banks never ask for OTPs on calls. Caller ID spoofing works because VoIP signalling lets the caller set the displayed number unless the network verifies it.

## Explained

### Q1. What is VoIP and how does it work? ⭐

==VoIP (Voice over IP) carries voice calls as data packets over an IP network instead of traditional telephone lines.==

- ==**Signalling:**== sets up, manages and ends calls; usually **SIP** (Session Initiation Protocol).
- ==**Media (audio):**== the voice itself, carried by **RTP** (Real-time Transport Protocol).
- ==**IP PBX:**== the call server that registers phones and routes calls.
- ==**Advantages:**== cheaper calls, one network for voice and data, softphones on PCs and mobiles.

### Q2. What are the main threats to VoIP? ⭐

- ==**Eavesdropping:**== capturing unencrypted RTP packets and replaying the conversation.
- ==**Toll fraud:**== attackers make expensive calls billed to the victim (Q3).
- ==**Caller ID spoofing and vishing:**== faking the displayed number to trick people (Q6).
- ==**Denial of service:**== flooding the PBX with SIP requests so real calls fail.
- ==**Registration hijacking:**== registering an attacker's phone as a real extension to receive its calls.
- ==**SPIT:**== spam over internet telephony (robocalls).

### Q3. What is toll fraud? ⭐ [2M]

==Toll fraud is the unauthorised use of an organisation's phone system to make calls, usually to expensive international or premium numbers, billed to that organisation.==

- Often happens through **default PINs**, weak voicemail passwords or exposed remote access.
- ==**Defences:**== strong PINs, block unneeded international and premium destinations, alert on unusual call volume.

### Q4. What is a PBX, and what are its security risks? ⭐

==A PBX (Private Branch Exchange) is an organisation's private telephone switch, which connects internal extensions to each other and to outside lines.==

- ==**Default passwords**== on admin and maintenance accounts.
- ==**Remote maintenance ports**== (modems or web interfaces) left open.
- ==**DISA misuse:**== Direct Inward System Access lets callers dial in and get an outside line; weak PINs lead to toll fraud.
- ==**Voicemail hacking:**== weak PINs expose messages and settings.
- ==**Unpatched software**== on IP PBX servers.

### Q5. How is a VoIP system secured? ⭐

- ==**Separate voice VLAN**== keeps phones apart from PCs; limits eavesdropping and DoS.
- ==**Encrypt signalling and audio:**== SIP over TLS and SRTP (Secure RTP).
- ==**Session border controller (SBC)**== at the edge (Q7).
- ==**Strong authentication:**== no default passwords; strong extension and voicemail PINs.
- ==**Restrict calling:**== block international and premium destinations not needed; time-of-day limits.
- ==**Patch and monitor:**== update PBX software; review call detail records (CDRs) for unusual patterns.

### Q6. What is vishing? [2M]

==Vishing (voice phishing) is a social engineering attack over phone calls that tricks people into revealing sensitive information or sending money.==

- Often uses **spoofed caller IDs** showing a bank or government number.
- ==**Defence:**== awareness: never share OTPs or PINs on calls; call back on the official number.

### Q7. What is a session border controller (SBC)? [2M]

==An SBC is a device at the edge of a VoIP network that controls and protects the signalling and media of calls entering or leaving it.==

- Acts as a **VoIP-aware firewall**: hides internal addresses, blocks malformed SIP messages, limits call rates against DoS, and can encrypt calls.

### Q8. Why should voice traffic be on a separate VLAN? [2M]

- ==**Security:**== an infected PC cannot easily reach phones or capture call traffic.
- ==**Quality:**== voice traffic can be prioritised (QoS) so calls do not break up.
- ==**Control:**== separate ACLs and monitoring for the voice network.

> [!beyond] Beyond the syllabus
> To fight caller ID spoofing, some countries now require operators to digitally sign caller IDs (for example STIR/SHAKEN in the USA), and Indian telecom regulators have introduced measures to block spoofed international calls showing Indian numbers.

## Key points

> [!important] Key points
> - VoIP carries voice as IP packets: SIP for signalling, RTP for audio, IP PBX as the call server.
> - Threats: eavesdropping, toll fraud, caller ID spoofing/vishing, DoS (SIP floods), registration hijacking, SPIT.
> - Toll fraud: unauthorised calls billed to the victim; via default PINs, voicemail, remote access.
> - PBX risks: default passwords, open maintenance ports, DISA misuse, voicemail hacking, unpatched software.
> - Controls: voice VLAN, SIP over TLS + SRTP, session border controller, strong PINs, calling restrictions, patching, CDR monitoring.
> - Vishing: phishing by voice, often with spoofed caller ID.

## Common mistakes

> [!warning] Common mistake
> Treating phones as "just phones" outside IT security. An IP phone and PBX are computers on the network and need patching, passwords and monitoring like any server.

> [!warning] Common mistake
> Trusting the caller ID shown on the screen. With VoIP, the caller can set it unless the network verifies it.

## Sources

- Mark Rhodes-Ousley, *Information Security: The Complete Reference*, 2nd ed., McGraw-Hill, chapters on VoIP and PBX security (verify).
- NIST Special Publication 800-58, *Security Considerations for Voice Over IP Systems*.
