---
id: database-security-layers
title: Database Security Layers
subject: security-in-computing
unit: 2
type: theory
syllabus: [UITVI-001]
lectures: 0.5
status: draft
sources:
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on database security (verify)"
  - "Center for Internet Security, CIS Benchmarks for MySQL, PostgreSQL, Oracle and SQL Server (verify current versions)"
  - "Charles P. Pfleeger, Shari L. Pfleeger and Jonathan Margulies, Security in Computing, 5th ed., chapter on databases (verify)"
---

## Hook

A bank keeps its valuables behind a guard at the door, in a strong room in the basement, with keys held by only a few staff, inside individual lockers, sealed in envelopes. A thief who gets past the guard still faces four more barriers. A college ERP database holding marks, phone numbers and Aadhaar details needs the same thing: one barrier at every path to the data.

## Explained

### Q1. Explain the layers of database security. ⭐

==Database security layers are independent levels of protection around the data, each guarding a different path to it, so a failure at one layer does not expose the data.==

- ==**Physical:**== the server in a locked server room; only authorised staff can touch it.
- ==**Network:**== the database in a restricted zone ([[zones-of-trust]]); the firewall allows its port (e.g. 3306 for MySQL) only from the application servers; connections encrypted with TLS.
- ==**Operating system:**== patched and hardened; the database runs under its own low-privilege account; only that account can read the data files.
- ==**DBMS:**== one account per person or application, no default or blank passwords, no DBA rights for applications.
- ==**Object:**== `GRANT`/`REVOKE` rights on specific tables, roles, views and procedures.
- ==**Data:**== encryption at rest, masking and row-level security protect the values themselves.

```mermaid
flowchart TB
  accTitle: Layers of database security
  accDescr: Six layers surround the data, from outside to inside: physical server, network zone and firewall, operating system, database software and accounts, objects such as tables and views, and finally the data itself with encryption and masking.
  L1["Physical: locked server room"] --> L2["Network: restricted zone, firewall, TLS"] --> L3["OS: hardened, low-privilege service account"] --> L4["DBMS: separate accounts, least privilege"] --> L5["Object: GRANT/REVOKE, roles, views"] --> L6["Data: encryption, masking, row-level security"]
```

**Everyday example:** in the college ERP, only the ERP server can reach the database (network), the ERP uses a limited account (DBMS), teachers see marks through views of their own subjects (object), and Aadhaar numbers are stored encrypted and shown masked (data).

### Q2. How do privileges, roles, views and masking protect data inside a database? ⭐

==Object and data level security decide exactly which tables, columns, rows and values each user can see or change.==

- ==**Privileges:**== grant only specific rights on specific objects: `GRANT SELECT ON results TO teacher_role;`.
- ==**Roles:**== group privileges once (`teacher_role`) and assign the role to each user.
- ==**Views:**== a stored query showing only chosen columns or rows; grant on the view, never on the base table.
- ==**Stored procedures:**== users update marks only through a controlled procedure, without direct `UPDATE` rights.
- ==**Masking:**== show `XXXX-XXXX-1234` to users who do not need the full Aadhaar number.
- ==**Row-level security:**== each teacher sees only the rows of her own classes.

```mermaid
flowchart LR
  accTitle: A view hides columns and rows
  accDescr: The base students table has name, marks, phone and Aadhaar columns for all classes. A teacher's view shows only name and marks for her own classes, and the teacher is granted access to the view, not the table.
  T["students table: name, marks, phone, Aadhaar (all classes)"] --> V["teacher view: name, marks (own classes only)"] --> U["Teacher (GRANT on view only)"]
```

**Everyday example:** a hospital receptionist sees appointment times, a nurse sees her ward's charts and a doctor sees full records of his own patients; it is all one database.

## Quick quiz

### Q3. What is data masking?

Data masking shows only part of a sensitive value to users who do not need the whole, for example an Aadhaar number shown as `XXXX-XXXX-1234`. The real value stays unchanged in the database; only what is displayed is hidden.

## Summary

- **Layers:** physical → network → OS → DBMS → object → data.
- **Network:** restricted zone; database port open only to app servers.
- **DBMS:** separate accounts, no defaults, least privilege.
- **Object/data:** GRANT/REVOKE, roles, views, encryption, masking, row-level security.
- **Mistake to avoid:** granting users rights on the base table instead of on a view.
