---
id: web-application-security
title: Web Application Security
subject: security-in-computing
unit: 4
type: theory
syllabus: [UITVI-001]
status: draft
sources:
  - "OWASP Top 10:2021 (owasp.org/Top10); check owasp.org for the latest edition"
  - "OWASP Cheat Sheet Series: XSS Prevention, CSRF Prevention, Session Management (cheatsheetseries.owasp.org)"
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on web application security (verify)"
---

## Why should you care?

Nearly everything you do online runs through web applications: the college ERP, results portals, online banking, shopping, government services. A web application is open to the whole internet, all day, and talks directly to a database full of valuable data.

That makes it the favourite target of attackers. A single input box that does not check its input can leak a whole database ([[database-application-security]]). A comment box that displays text without cleaning it can let an attacker run code in every visitor's browser. A missing ownership check lets one user read another's records just by changing a number in the URL.

The OWASP Top 10 lists the most common of these mistakes, and most of them are surprisingly simple to prevent.

## In one line

Web application security protects websites and web services from attacks such as broken access control, injection, cross-site scripting and session hijacking, using secure design, input handling, authentication, session management and protective controls such as HTTPS and WAFs.

## Diagram

```mermaid
flowchart LR
  accTitle: Web application layers and where attacks land
  accDescr: A user's browser connects over HTTPS through a web application firewall to the web server and application, which talks to the database. Cross-site scripting targets the browser, broken access control and CSRF target the application logic, and injection targets the database.
  B[Browser: XSS lands here] -->|HTTPS| W[WAF]
  W --> A[Web application: access control, CSRF, sessions]
  A --> D[(Database: injection lands here)]
```

## Analogy and real-life example

**Analogy: a bank's front desk.** The desk accepts forms from anyone who walks in. A careless clerk who obeys anything written on a form (injection), lets you see any account number you ask for (broken access control), or pins customers' notes on the public board without reading them (XSS) would be a disaster. Web applications are that front desk, open 24×7 to the whole world.

**Real example: IDOR leaks.** Several Indian and global services have leaked customer data because a URL like `/invoice?id=1045` showed someone else's invoice when the number was changed. This is **broken access control**, the number one risk in the OWASP Top 10:2021.

## Explained

### Q1. Why are web applications a major target for attackers? ⭐

==Web applications are major targets because they are publicly reachable, constantly available and connected to valuable data.==

- ==**Open to everyone:**== no physical access needed; attacks come from anywhere.
- ==**Direct path to data:**== they sit in front of databases.
- ==**Complex and custom:**== each app has its own code and its own bugs.
- ==**Fast development:**== features are often shipped before security is checked.
- ==**Automated attacks:**== bots scan every site for known flaws.

### Q2. What is the OWASP Top 10? ⭐

==The OWASP Top 10 is a widely used list of the ten most critical web application security risks, published by the Open Worldwide Application Security Project.==

The 2021 edition:

1. Broken Access Control
2. Cryptographic Failures
3. Injection (including SQL injection and XSS)
4. Insecure Design
5. Security Misconfiguration
6. Vulnerable and Outdated Components
7. Identification and Authentication Failures
8. Software and Data Integrity Failures
9. Security Logging and Monitoring Failures
10. Server-Side Request Forgery (SSRF)

### Q3. What is cross-site scripting (XSS)? ⭐

==Cross-site scripting is an attack in which an attacker injects malicious script into a web page, which then runs in other users' browsers.==

- ==**Effect:**== steal session cookies, show fake login forms, deface pages.
- ==**Stored XSS:**== the script is saved on the site (a comment) and runs for every visitor.
- ==**Reflected XSS:**== the script is in a link and reflected back in the response.
- ==**Prevention:**== encode output before displaying it, validate input, use a Content Security Policy, mark cookies `HttpOnly`.

### Q4. What is cross-site request forgery (CSRF)? ⭐

==CSRF tricks a logged-in user's browser into sending an unwanted request to a site where the user is authenticated.==

- **Example:** a hidden form on a malicious page submits "transfer ₹10,000" to your bank while you are logged in.
- ==**Works because**== the browser automatically sends the site's cookies.
- ==**Prevention:**== anti-CSRF tokens in forms, `SameSite` cookies, re-authentication for sensitive actions.

### Q5. How should sessions be managed securely? ⭐

==A session links a user's requests after login, usually through a session ID stored in a cookie; if stolen, the attacker becomes that user.==

- ==**Random, long session IDs**== generated by the server.
- ==**Secure cookie flags:**== `Secure` (HTTPS only), `HttpOnly` (no JavaScript access), `SameSite`.
- ==**New session ID after login**== to prevent session fixation.
- ==**Timeouts:**== expire idle and very long sessions; log out properly.
- ==**HTTPS everywhere**== so session IDs are not sniffed.

### Q6. What measures protect web applications?

- ==**Enforce access control on the server**== for every request (check ownership).
- ==**Parameterised queries and input validation**== against injection.
- ==**Output encoding**== against XSS.
- ==**Strong authentication:**== MFA, rate limiting, account lockout.
- ==**HTTPS with current TLS**== and security headers.
- **Patch components, secure configuration, logging and monitoring.**

### Q7. What is a Web Application Firewall (WAF)? [2M]

==A WAF is a firewall that inspects HTTP traffic to and from a web application and blocks common attacks such as SQL injection and XSS.==

- Works at the **application layer**, unlike a network firewall.
- ==**An extra layer**==, not a replacement for secure code.

### Q8. What is the difference between stored and reflected XSS? [2M]

| Point | Stored XSS | Reflected XSS |
|---|---|---|
| ==Where the script lives== | Saved on the server (comment, profile) | In a crafted link or request |
| ==Who is affected== | Every visitor to the page | Users who click the link |
| ==Danger== | Higher, spreads by itself | Needs the victim to click |

### Q9. What is broken access control? [2M]

==Broken access control is a flaw where users can act outside their permissions, such as viewing or changing other users' data.==

- **Example:** changing `id=1045` to `id=1046` in a URL shows another person's record.
- ==**Fix:**== check on the server, for every request, that the user owns or may access the object.

> [!beyond] Beyond the syllabus
> APIs used by mobile apps have their own list, the **OWASP API Security Top 10**, where broken object-level authorisation (the API version of IDOR) is the most common problem.

## Key points

> [!important] Key points
> - Web apps are targets: public, always on, connected to data, custom code, fast releases, automated scanning.
> - OWASP Top 10:2021: broken access control (#1), cryptographic failures, injection, insecure design, misconfiguration, outdated components, authentication failures, integrity failures, logging failures, SSRF.
> - XSS: injected script runs in victims' browsers; stored vs reflected; prevent with output encoding, validation, CSP, HttpOnly.
> - CSRF: forged requests using the victim's logged-in session; prevent with anti-CSRF tokens and SameSite cookies.
> - Sessions: random IDs, Secure/HttpOnly/SameSite cookies, new ID after login, timeouts, HTTPS.
> - Protection: server-side access control, parameterised queries, output encoding, MFA, HTTPS, patching, logging; WAF as an extra layer.

## Common mistakes

> [!warning] Common mistake
> Confusing XSS and CSRF. XSS runs the attacker's **script** in your browser; CSRF makes your browser send a **request** you did not intend.

> [!warning] Common mistake
> Hiding admin links in the page and assuming users cannot reach them. If the server does not check permissions, anyone who guesses the URL gets in.

## Sources

- OWASP Top 10:2021, owasp.org/Top10 (check owasp.org for the latest edition).
- OWASP Cheat Sheet Series: Cross Site Scripting Prevention; Cross-Site Request Forgery Prevention; Session Management.
- Mark Rhodes-Ousley, *Information Security: The Complete Reference*, 2nd ed., McGraw-Hill, chapter on web application security (verify).
