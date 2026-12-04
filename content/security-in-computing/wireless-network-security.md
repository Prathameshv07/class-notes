---
id: wireless-network-security
title: Wireless Network Security
subject: security-in-computing
unit: 3
type: theory
syllabus: [UITVI-001]
status: draft
sources:
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on wireless security (verify)"
  - "William Stallings, Cryptography and Network Security, chapter on wireless network security (verify)"
  - "Wi-Fi Alliance, WPA3 Specification and security overview (wi-fi.org)"
  - "NIST SP 800-153, Guidelines for Securing Wireless Local Area Networks"
---

## Why should you care?

A wired network ends at the wall socket. A wireless network does not end at all: its signal leaks into the corridor, the car park and the café next door.

Anyone within range can listen. They can set up a hotspot called "College-WiFi-Free" and wait for students to connect. They can guess a weak Wi-Fi password from outside the gate. In India, free public Wi-Fi at stations and cafés is everywhere, and so are fake hotspots.

Wireless security is about making a network that anyone can hear, but only the right people can use or understand.

## In one line

Wireless network security protects Wi-Fi networks from eavesdropping, unauthorised access and fake access points, mainly through strong encryption (WPA2/WPA3), proper authentication and careful configuration.

## Diagram

```flow
smartphone: Device connects -> wifi: Access point asks for identity -> server: RADIUS server checks the user -> key-round: Encryption keys created -> shield-check: Secure Wi-Fi access
```

## Analogy and real-life example

**Analogy: talking in a crowded hall.** Wired is a private phone call. Wireless is speaking in a crowded hall: everyone can hear you. Encryption is speaking in a code only your friend knows. Authentication is checking that the person replying really is your friend and not someone who just answered to the same name (an evil twin).

**Real example: fake public hotspots.** At busy places, attackers set up hotspots with names like "Railway_Free_WiFi". Users who connect may be shown a fake login page asking for phone numbers or card details, or their traffic may be captured. CERT-In has repeatedly advised users to avoid sensitive transactions on public Wi-Fi.

## Explained

### Q1. Why is a wireless network harder to secure than a wired one? ⭐

==Wireless networks are harder to secure because radio signals spread beyond physical walls, so anyone in range can receive them.==

- ==**No physical boundary:**== attackers need no access to the building.
- ==**Easy eavesdropping:**== traffic can be captured without connecting.
- ==**Easy impersonation:**== anyone can broadcast a network with any name.
- ==**Shared medium:**== jamming or deauthentication can disrupt everyone.
- ==**Many unmanaged devices:**== personal phones and laptops join the network.

### Q2. What are the main threats to wireless networks? ⭐

- ==**Eavesdropping:**== capturing traffic of open or weakly encrypted networks.
- ==**Unauthorised access:**== cracking weak passwords to use the network.
- ==**Rogue access point:**== an unapproved AP plugged into the wired network (Q6).
- ==**Evil twin:**== a fake AP copying a real network's name (Q5).
- ==**Deauthentication and jamming:**== knocking users off the network (a denial of service).
- ==**War driving:**== moving around to find and map vulnerable networks.

### Q3. Compare WEP, WPA, WPA2 and WPA3. ⭐

| Standard | Encryption | Status |
|---|---|---|
| ==WEP (1999)== | RC4 with short 24-bit IV | Broken; can be cracked in minutes. Never use |
| ==WPA (2003)== | TKIP (RC4-based), a stop-gap | Deprecated; weak |
| ==WPA2 (2004)== | AES-CCMP | Still widely used; secure with a strong passphrase |
| ==WPA3 (2018)== | AES with SAE handshake | Current standard; resists offline password guessing |

==Use WPA3 where all devices support it, otherwise WPA2 with AES; never WEP or TKIP.==

### Q4. What is the difference between Personal and Enterprise mode? ⭐

| Point | Personal (PSK / SAE) | Enterprise (802.1X) |
|---|---|---|
| ==Login== | One shared passphrase for everyone | Individual username and password or certificate |
| ==Checked by== | The access point | A RADIUS server |
| ==Removing a user== | Change the passphrase for everyone | Disable that one account |
| ==Use== | Homes, small offices | Colleges, companies, hospitals |

The diagram above shows the Enterprise (802.1X) login flow.

### Q5. What is an evil twin attack? [2M]

==An evil twin is a fake access point that copies the name of a real Wi-Fi network to trick users into connecting to it.==

- The attacker can then **capture traffic** or show **fake login pages**.
- ==**Defence:**== WPA2/WPA3-Enterprise with server certificate checks, and VPN on public Wi-Fi.

### Q6. What is a rogue access point? [2M]

==A rogue access point is an unauthorised AP connected to an organisation's wired network.==

- Often plugged in by an employee for convenience, it creates an **unprotected back door** into the internal network.
- ==**Defence:**== wireless intrusion detection, switch port security and 802.1X on wired ports.

### Q7. What are the best practices for securing a wireless network?

- ==**Use WPA3 or WPA2-AES**== with a long passphrase (Personal) or 802.1X (Enterprise).
- ==**Disable WPS**==, whose PIN can be guessed.
- ==**Change the AP's default admin password**== and update its firmware.
- ==**Separate guest Wi-Fi**== from the internal network, with internet-only access.
- ==**Monitor for rogue APs**== using a wireless IDS.
- ==**Limit signal spread**== by placing APs well and adjusting power.

### Q8. Why are MAC filtering and hiding the SSID weak protections? [2M]

- ==**MAC filtering:**== MAC addresses are sent unencrypted and are easy to copy (spoof).
- ==**Hidden SSID:**== the name still appears in device probe and connection traffic, so tools reveal it.
- They add inconvenience, not real security; ==**encryption and authentication are what matter.**==

> [!beyond] Beyond the syllabus
> WPA3 also adds **Enhanced Open (OWE)**, which encrypts traffic on open networks such as cafés without a password, and a 192-bit security mode for high-security Enterprise networks.

## Key points

> [!important] Key points
> - Wireless is harder to secure: no physical boundary, easy eavesdropping and impersonation, shared medium, unmanaged devices.
> - Threats: eavesdropping, unauthorised access, rogue AP, evil twin, deauthentication/jamming, war driving.
> - WEP (broken) → WPA/TKIP (deprecated) → WPA2/AES-CCMP (secure with strong passphrase) → WPA3/SAE (current).
> - Personal mode: one shared passphrase. Enterprise mode: 802.1X with a RADIUS server and individual credentials.
> - Evil twin: fake AP with a real name. Rogue AP: unauthorised AP on the wired network.
> - Best practice: WPA3/WPA2-AES, disable WPS, change AP defaults, separate guest Wi-Fi, monitor rogue APs, control signal spread.
> - MAC filtering and hidden SSIDs are weak.

## Common mistakes

> [!warning] Common mistake
> Thinking a Wi-Fi password protects users from each other. On a WPA2-Personal network, anyone who knows the passphrase can potentially decrypt others' traffic. Enterprise mode or WPA3 is needed for real separation.

> [!warning] Common mistake
> Calling every unknown network a "rogue AP". A rogue AP is connected to **your** wired network; a neighbour's Wi-Fi is just a nearby network.

## Sources

- Mark Rhodes-Ousley, *Information Security: The Complete Reference*, 2nd ed., McGraw-Hill, chapter on wireless security (verify).
- William Stallings, *Cryptography and Network Security*, Pearson, chapter on wireless network security (verify).
- Wi-Fi Alliance, WPA3 security overview, wi-fi.org.
- NIST Special Publication 800-153, *Guidelines for Securing Wireless Local Area Networks (WLANs)*.
