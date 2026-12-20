---
id: database-application-security
title: Database Application Security
subject: security-in-computing
unit: 2
type: theory
syllabus: [UITVI-001]
lectures: 0.5
status: draft
sources:
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on database security, application security (verify)"
  - "OWASP, SQL Injection Prevention Cheat Sheet (cheatsheetseries.owasp.org)"
  - "OWASP Top 10:2021, A03 Injection"
---

## Hook

A college result website asks: "Enter your roll number". A student types `' OR '1'='1` instead, and the page shows the marks of **every** student in the college. The database was well protected; the hole was in the **application** that talks to it. Users almost never reach a database directly; they reach it through apps, so a careless app opens the front door past every layer in [[database-security-layers]].

## Explained

### Q1. What is SQL injection? How is it prevented? ⭐

==SQL injection is an attack in which user input is inserted into a SQL query in a way that changes the query's meaning.==

Unsafe code glues the input into the query:

```sql
SELECT * FROM results WHERE roll_no = '' OR '1'='1';
```

`'1'='1'` is always true, so every row is returned; other inputs can change or delete data.

- ==**Parameterised queries (prepared statements):**== the query and the input are sent separately, so input is always data, never SQL code. **The main defence.**
- ==**Input validation:**== accept only the expected format (a roll number is digits only).
- ==**Least privilege:**== a read-only app account cannot drop tables even if injection succeeds.
- ==**Hide database errors:**== raw error messages reveal table names.
- ==**Web Application Firewall (WAF):**== an extra layer, never a replacement.

```mermaid
flowchart LR
  accTitle: Unsafe versus parameterised query
  accDescr: In the unsafe path, user input is glued into the SQL text, so the attacker's input becomes part of the command and every row is returned. In the safe path, the query and the input are sent separately, so the input is treated only as a value and no row matches.
  I["Input: ' OR '1'='1"] --> U["Glued into SQL text"] --> X["All rows returned"]
  I --> P["Parameterised: query + value sent separately"] --> S["Treated as a value: no match"]
```

**Everyday example:** with `cursor.execute("SELECT * FROM results WHERE roll_no = %s", (roll,))` in Python, the attack text is just a strange roll number that matches nobody.

### Q2. How should applications connect to a database securely? ⭐

==Database application security controls how applications connect to and query a database, so the application cannot be turned against the data.==

- ==**Three tiers:**== browser → application server → database; users never connect to the database directly.
- ==**Dedicated application account**== with least privilege (e.g. SELECT and INSERT on a few tables, no DROP); never the DBA account.
- ==**Credentials outside the code:**== protected configuration, environment variables or a secrets manager; never in source code that may reach GitHub.
- ==**Encrypted connection**== (TLS), and a firewall that admits only the app servers.
- ==**Check each record belongs to the user:**== changing `?id=1045` to `1046` must not show someone else's report (the IDOR mistake).
- ==**Log the real user**==, not only the shared app account.

```mermaid
flowchart LR
  accTitle: Three-tier access to a database
  accDescr: Users in a browser connect over HTTPS to the application server, which validates input and checks the user's rights. Only the application server connects to the database, with a least-privilege account, parameterised queries and TLS. Users have no direct path to the database.
  B["Browser / mobile app"] -->|HTTPS| A["App server: validates input, checks user rights"]
  A -->|"least-privilege account, TLS, parameterised queries"| D[("Database")]
  B -. "no direct access" .-> D
```

**Everyday example:** a bank teller fetches only what your form asks for and reads it as data; customers never walk into the vault.

## Quick quiz

### Q3. Why should an application not use the DBA account?

The DBA account can read, change or drop every database on the server. If the application is hacked, the attacker gets all of that power. A dedicated least-privilege account limits the damage to what the application actually needs.

## Summary

- **SQL injection:** input changes the meaning of a SQL query.
- **Main defence:** parameterised queries; plus validation, least privilege, hidden errors.
- **Connect safely:** three tiers, dedicated least-privilege account, TLS, credentials outside code.
- Check every record belongs to the logged-in user (no IDOR).
- **Mistake to avoid:** thinking input validation alone stops injection; parameterised queries are the real fix.
