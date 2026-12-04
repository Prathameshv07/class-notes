---
id: siem
title: Security Information and Event Management (SIEM)
subject: security-in-computing
unit: 3
type: theory
syllabus: [UITVI-001]
status: draft
sources:
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on security monitoring and SIEM (verify)"
  - "NIST SP 800-92, Guide to Computer Security Log Management"
  - "Wazuh documentation (open-source SIEM/XDR), wazuh.com (verify)"
---

## Why should you care?

A mid-sized company has 500 PCs, 40 servers, 10 firewalls and a cloud account. Together they produce millions of log lines every day. Somewhere in there:

- 300 failed logins on one account in five minutes,
- followed by one successful login from another country,
- followed by that account downloading the customer database.

Each event, alone, looks normal enough to be ignored. Together, they are an attack in progress. No human can read millions of lines and spot the connection in time.

A SIEM collects every log in one place, connects related events, and raises a single clear alert: "possible account takeover". It is the central screen of every Security Operations Centre.

## In one line

A SIEM system collects logs and security events from across an organisation, normalises and correlates them, and raises alerts and reports so that attacks can be detected, investigated and proven.

## Diagram

```flow
server: Log sources -> download: Collect -> list-filter: Normalise -> git-merge: Correlate -> bell-ring: Alert -> search: Investigate
```

## Analogy and real-life example

**Analogy: a city's traffic control room.** Hundreds of cameras and signals send information to one room. Operators do not watch each camera; the system highlights patterns: an accident here, a jam building there, a vehicle jumping several signals. A SIEM is that control room for an organisation's security events.

**Real example: correlating a brute-force attack.** A college's SIEM receives logs from the ERP, the VPN and the firewall. A rule says: "more than 20 failed logins for one user, then a success, within 10 minutes". When it fires at 11 p.m. for a teacher's account from an unknown IP, the security team blocks the IP and resets the password before marks are touched.

## Explained

### Q1. What is SIEM? ⭐

==SIEM (Security Information and Event Management) is a system that gathers logs and security events from many sources into one place, analyses them together, and alerts on suspicious activity.==

It combines two older ideas:

- ==**SIM (Security Information Management):**== long-term storage, reporting and compliance.
- ==**SEM (Security Event Management):**== real-time monitoring, correlation and alerting.

Examples: Splunk Enterprise Security, Microsoft Sentinel, IBM QRadar, and the open-source Wazuh.

### Q2. Why do organisations need a SIEM? ⭐

- ==**Too many logs for humans:**== millions of events a day from many systems.
- ==**Attacks span many systems:**== only combined views show the full story.
- ==**Faster detection:**== real-time alerts instead of finding out weeks later.
- ==**Investigation:**== one place to search what happened, where and when.
- ==**Compliance and evidence:**== retained logs for audits, laws such as the DPDP Act, and CERT-In reporting.
- ==**Central visibility**== for the Security Operations Centre.

### Q3. What are the main functions of a SIEM? ⭐

1. ==**Log collection:**== from firewalls, servers, applications, IDS, cloud and endpoints (via syslog, agents or APIs).
2. ==**Normalisation:**== converting different log formats into one common structure (Q8).
3. ==**Correlation:**== linking related events across sources using rules (Q4).
4. ==**Alerting:**== notifying analysts when a rule or anomaly fires.
5. ==**Dashboards and reports:**== showing trends and compliance status.
6. ==**Retention and search:**== storing logs securely for investigation and audits.

### Q4. What is log correlation? Give an example. ⭐

==Log correlation is linking related events from different sources and times to detect a pattern that no single event reveals.==

**Example rule:** "Alert if one account has more than 20 failed logins, then a successful login, then accesses a sensitive database, within 15 minutes."

- Firewall log: many connections from IP X.
- ERP log: 25 failed logins for user T, then a success.
- Database log: user T exports the marks table.

Individually ordinary; ==**together, an account takeover.**==

### Q5. What is a Security Operations Centre (SOC), and what is the SIEM's role in it?

==A SOC is the team, processes and tools that monitor an organisation's security round the clock and respond to incidents.==

- ==**SIEM is the SOC's main screen:**== analysts watch its alerts and dashboards.
- ==**Triage:**== analysts decide whether an alert is real or a false positive.
- ==**Investigation:**== they search SIEM data to find the cause and scope.
- ==**Response:**== they contain the attack (block IPs, disable accounts) and report it.

### Q6. What are the challenges of using a SIEM?

- ==**Alert overload:**== poorly tuned rules flood analysts with false positives.
- ==**Cost:**== licences often charge by data volume; storage is expensive.
- ==**Skilled staff:**== rules and investigations need trained analysts.
- ==**Missing sources:**== a system that does not send logs is a blind spot.
- ==**Time sync:**== without NTP, events cannot be put in order ([[ntp-syslog-practical]]).

### Q7. What is the difference between a SIEM and an IDS? [2M]

| Point | IDS | SIEM |
|---|---|---|
| ==Sees== | Traffic or activity at one sensor | Logs from the whole organisation, including IDS alerts |
| ==Main job== | Detect attacks in what it watches | Correlate events, alert, report, retain |

An IDS is one of the sources a SIEM uses.

### Q8. What is log normalisation? [2M]

==Log normalisation converts logs from different devices and formats into one standard structure (time, source, user, action, result).==

- A firewall, Windows and Linux all describe a "failed login" differently.
- ==**Normalised logs**== can be searched and correlated together.

> [!beyond] Beyond the syllabus
> **SOAR** (Security Orchestration, Automation and Response) tools work alongside a SIEM and run automatic playbooks, for example blocking an IP on the firewall and opening a ticket as soon as a high-confidence alert fires.

## Key points

> [!important] Key points
> - SIEM = SIM (storage, reporting) + SEM (real-time monitoring, correlation, alerting).
> - Needed because logs are too many for humans, attacks span systems, and laws need evidence.
> - Functions: collect → normalise → correlate → alert → dashboards/reports → retain and search.
> - Correlation links events across sources to reveal attacks (for example brute force → success → data export).
> - SOC: team + processes + tools; the SIEM is its main screen for triage, investigation and response.
> - Challenges: alert overload, cost, skills, missing sources, time sync.
> - IDS is one source; SIEM correlates many.

## Common mistakes

> [!warning] Common mistake
> Thinking a SIEM detects attacks out of the box. Without the right log sources and tuned correlation rules, it is just an expensive log store.

> [!warning] Common mistake
> Confusing SIEM with a firewall or IDS. A SIEM does not sit in the traffic path and does not block anything by itself; it analyses logs from those devices.

## Sources

- Mark Rhodes-Ousley, *Information Security: The Complete Reference*, 2nd ed., McGraw-Hill, chapter on security monitoring (verify).
- NIST Special Publication 800-92, *Guide to Computer Security Log Management*.
- Wazuh documentation, wazuh.com (verify).
