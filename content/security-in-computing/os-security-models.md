---
id: os-security-models
title: Operating System Security Models
subject: security-in-computing
unit: 3
type: theory
syllabus: [UITVI-001]
status: draft
sources:
  - "Charles P. Pfleeger, Shari L. Pfleeger and Jonathan Margulies, Security in Computing, 5th ed., chapter on operating systems and security models (verify)"
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on operating system security models (verify)"
  - "D. E. Bell and L. J. LaPadula, Secure Computer Systems: Mathematical Foundations, MITRE, 1973; K. J. Biba, Integrity Considerations for Secure Computer Systems, MITRE, 1977"
---

## Why should you care?

Every file, every program and every user on a computer is managed by the operating system. When you open a file, the OS decides whether you may. When a program tries to read another program's memory, the OS decides whether it may. If that decision-maker can be fooled or bypassed, no other security matters.

So how do designers decide what the rules should be? Should a junior clerk be able to read a "Secret" file? Should a top-secret program be allowed to write into a public file, where it might leak secrets? Should an untrusted download be able to change system files?

Security models answer these questions precisely. They are the theory behind file permissions in Linux, integrity levels in Windows and security labels in military systems.

## In one line

An OS security model is a formal set of rules that defines how subjects (users and processes) may access objects (files and resources), so that the system can enforce confidentiality, integrity or both.

## Diagram

```mermaid
flowchart LR
  accTitle: Reference monitor
  accDescr: Every access request from a subject such as a user or process passes through the reference monitor, which checks the security policy and either allows or denies access to the object such as a file.
  S[Subject: user or process] -->|access request| RM{Reference monitor: check policy}
  RM -->|allow| O[Object: file, memory, device]
  RM -->|deny| X[Access denied + logged]
```

> [!card] lock · Bell-LaPadula (confidentiality)
> No read up, no write down. Secrets cannot leak downward.

> [!card] shield-check · Biba (integrity)
> No read down, no write up. Bad data cannot flow upward.

## Analogy and real-life example

**Analogy: an army office.** A clerk with "Confidential" clearance may not read "Secret" files (no read up). A general may not copy secret notes onto the public notice board (no write down). That is Bell-LaPadula. In a hospital, a nurse may not change a doctor's prescription based on a rumour from the canteen (no read down for integrity), and a visitor may not write in a patient's chart (no write up). That is Biba.

**Real example: Windows and Linux.** Windows marks processes with integrity levels (Low, Medium, High, System); a browser running at Low cannot write to files owned by Medium-level programs, which follows the Biba idea. Linux distributions such as Fedora ship SELinux, which enforces mandatory access control labels on every process and file.

## Explained

### Q1. What is an OS security model? ⭐

==An OS security model is a precise description of a security policy (who may access what, and how) that an operating system can enforce and that can be checked for correctness.==

- ==**Subjects:**== active entities: users and processes.
- ==**Objects:**== passive resources: files, memory, devices.
- ==**Access modes:**== read, write, execute, append.
- ==**Goal:**== confidentiality (Bell-LaPadula), integrity (Biba, Clark-Wilson) or conflict-of-interest control (Chinese Wall).

### Q2. What are the reference monitor and the trusted computing base? ⭐

==A reference monitor is the part of the OS that checks every access by a subject to an object against the security policy.==

It must be:

- ==**Always invoked**== (complete mediation): no access bypasses it.
- ==**Tamper-proof:**== it cannot be modified by attackers.
- ==**Small enough to verify:**== it can be tested and analysed fully.

==The Trusted Computing Base (TCB) is all the hardware, firmware and software that enforces security, including the reference monitor and the security kernel.== If any part of the TCB fails, security fails.

### Q3. Explain the Bell-LaPadula model. ⭐

==Bell-LaPadula (BLP) is a confidentiality model that prevents information from flowing from higher security levels to lower ones.==

Levels: Top Secret > Secret > Confidential > Unclassified.

- ==**Simple security property, "no read up":**== a subject may not read an object at a higher level.
- ==**Star (*) property, "no write down":**== a subject may not write to an object at a lower level, so secrets cannot be copied down.
- ==**Discretionary property:**== access must also be allowed by an access matrix.

Used in military and government systems. It does not address integrity.

### Q4. Explain the Biba model. ⭐

==Biba is an integrity model that prevents low-integrity (less trusted) data from contaminating high-integrity data.==

- ==**Simple integrity property, "no read down":**== a subject may not read lower-integrity data, so it is not misled by untrusted input.
- ==**Star integrity property, "no write up":**== a subject may not write to higher-integrity objects.
- ==**Opposite of Bell-LaPadula**==, because it protects integrity instead of confidentiality.

Example: Windows integrity levels stop a low-integrity browser process from changing system files.

### Q5. Explain the Clark-Wilson model.

==Clark-Wilson is a commercial integrity model that allows data to be changed only through controlled, well-formed transactions, with separation of duties.==

- ==**Constrained Data Items (CDIs):**== protected data, such as account balances.
- ==**Transformation Procedures (TPs):**== the only approved programs that may change CDIs.
- ==**Integrity Verification Procedures (IVPs):**== check that CDIs are in a valid state.
- ==**Access triple:**== user → program → data; users cannot change data directly.
- ==**Separation of duties**== and audit logging of every change.

Banking's maker–checker process follows this idea.

### Q6. What is the Chinese Wall (Brewer-Nash) model? [2M]

==The Chinese Wall model prevents conflicts of interest: once a user accesses one company's data, they are blocked from a competing company's data.==

- **Example:** a consultant who has read Bank A's files cannot then open Bank B's files.
- ==**Access rights change dynamically**== based on what the user has already accessed.

### Q7. Compare the Bell-LaPadula and Biba models. ⭐ [2M]

| Point | Bell-LaPadula | Biba |
|---|---|---|
| ==Protects== | Confidentiality | Integrity |
| ==Read rule== | No read up | No read down |
| ==Write rule== | No write down | No write up |
| ==Typical use== | Military secrecy | Preventing data corruption |

### Q8. What are protection rings? [2M]

==Protection rings are hardware-enforced privilege levels, with the most trusted code in the innermost ring.==

- **Ring 0:** OS kernel (full access to hardware).
- **Ring 3:** user applications (restricted).
- ==**A user program must ask the kernel (system call)**== to access hardware, so it cannot bypass security.

### Q9. How do real operating systems enforce access control?

- ==**Discretionary access control (DAC):**== owners set permissions; Linux `rwx` permissions and Windows ACLs.
- ==**Mandatory access control (MAC):**== the system enforces labels; SELinux and AppArmor on Linux.
- ==**Integrity levels:**== Windows Mandatory Integrity Control (Low, Medium, High, System).
- ==**Least privilege:**== `sudo` and User Account Control (UAC) give admin rights only when needed.
- ==**Process isolation:**== each process gets its own memory space.

> [!beyond] Beyond the syllabus
> Modern phones go further: Android and iOS run every app in its own sandbox with its own user identity and strict permissions, which is why one app cannot simply read another's data.

## Key points

> [!important] Key points
> - Security model: formal rules for subjects (users, processes) accessing objects (files, memory) in modes (read, write, execute).
> - Reference monitor: checks every access; always invoked, tamper-proof, verifiable. TCB: all components enforcing security.
> - Bell-LaPadula (confidentiality): no read up (simple), no write down (*).
> - Biba (integrity): no read down (simple), no write up (*).
> - Clark-Wilson (commercial integrity): CDIs changed only via TPs; IVPs; access triple; separation of duties.
> - Chinese Wall: blocks access to competitors' data after accessing one company's data.
> - Protection rings: ring 0 kernel, ring 3 user; system calls cross the boundary.
> - Real OSs: DAC (rwx, ACLs), MAC (SELinux, AppArmor), Windows integrity levels, sudo/UAC, process isolation.

## Common mistakes

> [!warning] Common mistake
> Mixing up the BLP and Biba rules. Remember: BLP protects **secrets**, so it stops writing **down**; Biba protects **trust**, so it stops reading **down**.

> [!warning] Common mistake
> Thinking BLP prevents data corruption. BLP allows "write up", so a low-level user could overwrite a higher-level file; integrity needs Biba or Clark-Wilson.

## Sources

- Charles P. Pfleeger, Shari L. Pfleeger and Jonathan Margulies, *Security in Computing*, 5th ed., Pearson, chapter on operating systems and security models (verify).
- Mark Rhodes-Ousley, *Information Security: The Complete Reference*, 2nd ed., McGraw-Hill, chapter on operating system security models (verify).
- D. E. Bell and L. J. LaPadula, *Secure Computer Systems: Mathematical Foundations*, MITRE, 1973; K. J. Biba, *Integrity Considerations for Secure Computer Systems*, MITRE, 1977.
