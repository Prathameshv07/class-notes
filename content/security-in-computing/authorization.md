---
id: authorization
title: Authorization and Access Control
subject: security-in-computing
unit: 2
type: theory
syllabus: [UITVI-001]
lectures: 0.5
status: draft
sources:
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on authentication and authorization (verify)"
  - "Charles P. Pfleeger, Shari L. Pfleeger and Jonathan Margulies, Security in Computing, 5th ed., Ch. 2, access control (verify)"
  - "NIST SP 800-162, Guide to Attribute Based Access Control (ABAC)"
---

## Hook

In the college ERP, a student, a teacher, the exam controller and the principal all log in successfully. Should they all be able to change marks? No: the student only **views** his marks, the teacher **enters** marks for her own subjects, the exam controller **publishes** results. Logging in answered "who are you?". Authorization answers "what are you allowed to do?"

## Explained

### Q1. What is authorization? Explain the principles that guide it. ⭐

==Authorization decides which resources an authenticated user may access and which actions they may perform.==

- ==**Subject, object, permission:**== who asks (user, program), what is accessed (file, table), which action (read, write, approve).
- ==**Least privilege:**== give only the access the job needs, nothing more.
- ==**Need to know:**== see information only when the task requires it.
- ==**Separation of duties:**== no one person completes a critical task alone (one enters marks, another approves).
- ==**Default deny:**== if no rule allows it, access is refused.
- With authentication and accounting it forms **AAA** ([[aaa-local-authentication-practical]]).

```mermaid
flowchart LR
  accTitle: How an authorization decision is made
  accDescr: An authenticated subject asks to perform an action on an object. The system checks the rules; if a rule allows it, access is granted, otherwise it is denied by default.
  S["Subject (logged-in user)"] --> R{"Rule allows this action on this object?"}
  R -- yes --> A["Allowed"]
  R -- no --> D["Denied (default deny)"]
```

**Everyday example:** a hotel key card opens only your room, the gym and the pool, and only until check-out. The lock does not care who you are; it checks what the card allows.

### Q2. Explain DAC, MAC and RBAC. ⭐

==Access control models decide who sets the rules: the owner (DAC), the system's security labels (MAC) or the user's role (RBAC).==

| Point | DAC | MAC | RBAC |
|---|---|---|---|
| ==Who decides== | Owner of the object | System labels: clearance vs classification | Role assigned to the user |
| Flexibility | High | Low | Medium |
| ==Main risk== | Careless sharing | Rigid, hard to manage | Roles grow too broad |
| Example | Sharing a Google Drive file | Military Secret / Top Secret files | College ERP, banking, hospitals |

- ==**DAC:**== owners share as they like; malware running as the owner gets all the owner's rights.
- ==**MAC:**== access only if the user's clearance is high enough; owners cannot change labels (SELinux).
- ==**RBAC:**== permissions belong to roles; when a teacher joins, assign the Teacher role; when she leaves, remove it.

```mermaid
flowchart LR
  accTitle: Role-based access control in a college ERP
  accDescr: Users get permissions only through roles. A student role can view own marks, a teacher role can enter marks for own subjects, and an exam controller role can approve and publish results.
  U1["Student user"] --> R1["Role: Student"] --> P1["View own marks"]
  U2["Teacher user"] --> R2["Role: Teacher"] --> P2["Enter marks, own subjects"]
  U3["Exam controller"] --> R3["Role: Exam controller"] --> P3["Approve and publish"]
```

**Everyday example:** in a hospital, the receptionist sees appointments, the nurse sees her ward's records, the doctor updates his own patients' records: each by role.

## Quick quiz

### Q3. Differentiate between authentication and authorization.

Authentication asks **who are you?** and is checked with a password, OTP or fingerprint; it comes first. Authorization asks **what may you do?** and is decided by roles, permissions and policies; it comes after authentication. Example: logging in to the ERP versus being allowed to enter marks only for your own subjects.

## Summary

- **Authorization** = deciding what an authenticated user may access and do.
- **Principles:** least privilege, need to know, separation of duties, default deny.
- **DAC:** owner decides; **MAC:** system labels decide; **RBAC:** role decides.
- Most business systems use **RBAC**; military systems use **MAC**.
- **Mistake to avoid:** mixing up the two A's; authentication is who you are, authorization is what you may do.
