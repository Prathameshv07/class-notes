---
id: secure-application-design
title: Secure Application Design and the Secure Development Lifecycle
subject: security-in-computing
unit: 4
type: theory
syllabus: [UITVI-001]
status: draft
sources:
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on secure application design (verify)"
  - "NIST SP 800-218, Secure Software Development Framework (SSDF)"
  - "OWASP, Secure Product Design and Threat Modeling Cheat Sheets (cheatsheetseries.owasp.org)"
  - "Microsoft, STRIDE threat model (Microsoft Threat Modeling Tool documentation)"
---

## Why should you care?

A student team builds a college event-registration app in two weeks. It works well. Then someone notices that changing `id=105` to `id=106` in the URL shows another student's phone number and payment status. Fixing it means changing the database queries, every page, and the login logic: weeks of work, after launch, with data already exposed.

Had someone asked "who should see this data?" during design, the fix would have been one line in a plan.

Studies of software projects consistently find that a security flaw costs far more to fix after release than during design. Secure application design is about asking the security questions at the start, and at every stage after.

## In one line

Secure application design builds security into software from the start, by following security principles and adding security activities to every phase of the development lifecycle.

## Diagram

```flow
clipboard-list: Requirements: security needs -> pencil-ruler: Design: threat modelling -> code: Code: secure coding and review -> bug: Test: security testing -> rocket: Deploy: hardening -> activity: Maintain: patching and monitoring
```

## Analogy and real-life example

**Analogy: building a house.** You decide where the doors, locks and fire exits go on the blueprint, not after the walls are plastered. Adding a fire exit later means breaking walls. Security in software is the same: cheap on paper, expensive in concrete.

**Real example: IDOR bugs in apps.** Many data leaks in web and mobile apps come from "insecure direct object references": the app checks that you are logged in but not whether the record you asked for is yours. A design that says "every request must check ownership" prevents the whole class of bugs.

## Explained

### Q1. What is secure application design? ⭐

==Secure application design is the practice of building security into an application from its requirements and architecture onward, instead of adding it after development.==

- ==**Security requirements**== written alongside functional ones ("only the student and the admin may see a student's marks").
- ==**Threat modelling**== to find how the design could be attacked.
- ==**Security principles**== applied to every component.
- ==**Security checks at every phase**== of the lifecycle.
- ==**Cheaper and stronger**== than fixing flaws after release.

### Q2. What is the Secure Development Lifecycle (SDLC)? ⭐

==A Secure Development Lifecycle adds specific security activities to each phase of software development.==

| Phase | Security activity |
|---|---|
| ==Requirements== | Define security and privacy requirements; classify data |
| ==Design== | Threat modelling; choose secure architecture and controls |
| ==Implementation== | Secure coding standards; code review; static analysis (SAST) |
| ==Testing== | Dynamic testing (DAST), penetration testing, fuzzing |
| ==Deployment== | Harden servers; secure configuration; secrets management |
| ==Maintenance== | Patch vulnerabilities; monitor; respond to incidents |

### Q3. What principles guide secure application design? ⭐

- ==**Least privilege:**== each component and user gets only the access it needs.
- ==**Defense in depth:**== several layers, so one flaw is not fatal.
- ==**Secure defaults and fail securely:**== safe settings out of the box; errors deny access.
- ==**Validate all input; never trust the client:**== check data on the server.
- ==**Minimise the attack surface:**== fewer features, ports and endpoints exposed (Q6).
- ==**Keep it simple and use proven components:**== no home-made encryption.

### Q4. What is threat modelling? Explain STRIDE. ⭐

==Threat modelling is a structured way of finding, during design, how an application could be attacked and what controls are needed.==

STRIDE is a checklist of six threat types:

| Letter | Threat | Property violated |
|---|---|---|
| ==S== | Spoofing identity | Authentication |
| ==T== | Tampering with data | Integrity |
| ==R== | Repudiation (denying an action) | Non-repudiation |
| ==I== | Information disclosure | Confidentiality |
| ==D== | Denial of service | Availability |
| ==E== | Elevation of privilege | Authorisation |

### Q5. What types of security testing are used?

- ==**Code review:**== developers check each other's code for security flaws.
- ==**SAST (static analysis):**== tools scan source code without running it.
- ==**DAST (dynamic analysis):**== tools attack the running application from outside.
- ==**Dependency scanning:**== checks third-party libraries for known vulnerabilities.
- ==**Penetration testing:**== skilled testers try to break in like real attackers.
- ==**Fuzzing:**== sending random or malformed input to find crashes.

### Q6. What is the attack surface of an application? [2M]

==The attack surface is the total set of points where an attacker can try to enter or extract data from an application.==

- **Includes:** pages, APIs, input fields, open ports, file uploads, admin interfaces.
- ==**Reduce it**== by removing unused features and closing unneeded endpoints.

### Q7. What is the difference between SAST and DAST? [2M]

| Point | SAST | DAST |
|---|---|---|
| ==Tests== | Source code, without running it | The running application, from outside |
| ==When== | Early, during coding | Later, in testing |
| ==Finds== | Insecure code patterns | Real exploitable behaviour |

### Q8. Why should security be considered early in development? [2M]

- ==**Cheaper:**== a design change costs far less than rewriting released code.
- ==**Stronger:**== whole classes of flaws are prevented, not patched one by one.
- ==**Less risk:**== users' data is not exposed while fixes are made.

> [!beyond] Beyond the syllabus
> **DevSecOps** automates these checks inside the build pipeline: every code change is scanned (SAST, dependency checks, secret detection) before it can be deployed, so security keeps pace with frequent releases.

## Key points

> [!important] Key points
> - Secure application design builds security in from requirements and architecture onward.
> - Secure SDLC: requirements (security needs) → design (threat modelling) → code (secure coding, SAST) → test (DAST, pen test) → deploy (hardening) → maintain (patching).
> - Principles: least privilege, defense in depth, secure defaults, fail securely, validate input, never trust the client, minimise attack surface, simplicity, proven components.
> - STRIDE: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege.
> - Testing: code review, SAST, DAST, dependency scanning, penetration testing, fuzzing.
> - Fixing flaws early is far cheaper than after release.

## Common mistakes

> [!warning] Common mistake
> Leaving security to a final "security test" before release. By then, design flaws are expensive or impossible to fix.

> [!warning] Common mistake
> Checking input only in the browser with JavaScript. Attackers bypass the browser; validation must happen on the server.

## Sources

- Mark Rhodes-Ousley, *Information Security: The Complete Reference*, 2nd ed., McGraw-Hill, chapter on secure application design (verify).
- NIST Special Publication 800-218, *Secure Software Development Framework (SSDF)*.
- OWASP Cheat Sheet Series: Secure Product Design; Threat Modeling.
- Microsoft, STRIDE threat model documentation.
