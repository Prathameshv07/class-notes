---
id: authentication
title: Authentication
subject: security-in-computing
unit: 2
type: theory
syllabus: [UITVI-001]
lectures: 0.5
status: draft
sources:
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on authentication and authorization (verify)"
  - "Charles P. Pfleeger, Shari L. Pfleeger and Jonathan Margulies, Security in Computing, 5th ed., Ch. 2, authentication (verify)"
  - "NIST SP 800-63B, Digital Identity Guidelines: Authentication and Lifecycle Management"
---

## Hook

To send ₹500 by UPI you need two things: **your phone** with its registered SIM, and **your UPI PIN**. A thief who learns your PIN cannot pay from his own phone; a thief who steals your phone still needs the PIN. That pairing is authentication done well: the system checks who you are with more than one kind of proof before it lets you in.

## Explained

### Q1. What is authentication? Explain the factors of authentication. ⭐

==Authentication is the process of verifying a claimed identity before granting access.==

- ==**Identification first:**== you claim an identity (username, card); authentication is the **proof** of that claim.
- ==**Before authorization:**== first "who are you?", then "what may you do?" ([[authorization]]).
- ==**Something you know:**== password, PIN.
- ==**Something you have:**== phone receiving an OTP, smart card, hardware token.
- ==**Something you are:**== fingerprint, face, iris (biometrics).
- ==**Applies to devices too:**== a router accepting OSPF updates only with the right key ([[ospf-md5-authentication-practical]]).

```mermaid
flowchart LR
  accTitle: Steps of authentication
  accDescr: A user first claims an identity, then proves it with one or more factors (something known, something owned, something the user is). The system checks the proof and either grants or denies access.
  C["Claim: username or card"] --> P["Prove: know / have / are"]
  P --> V{"Proof valid?"}
  V -- yes --> G["Access granted"]
  V -- no --> X["Access denied"]
```

**Everyday example:** at an ATM, inserting the card is the claim and the thing you **have**; typing the PIN is the thing you **know**.

### Q2. What is multi-factor authentication? Why is a password alone not enough? ⭐

==Multi-factor authentication (MFA) requires two or more factors of different types, so stealing one factor is not enough.==

- ==**Passwords are weak alone:**== guessed, reused on many sites, phished on fake pages, seen over a shoulder.
- ==**Stored as a salted hash:**== good systems keep a one-way fingerprint, never the password itself.
- ==**Different types only:**== password + OTP is MFA; password + security question is **not** (both are "know").
- ==**Stops most stolen-password attacks:**== the attacker also needs your phone or your finger.
- **Biometric limits:** a fingerprint ==**cannot be changed if stolen**==, and sensors make two errors: wrongly accepting (FAR) or wrongly rejecting (FRR).

```mermaid
flowchart LR
  accTitle: Multi-factor login
  accDescr: A net-banking login asks for a password, something the user knows, then an OTP sent to the user's phone, something the user has. Only when both are correct is access granted.
  A["Password (know)"] --> B["OTP on phone (have)"]
  B --> C["Both correct: access granted"]
```

**Everyday example:** net banking asks for your password, then an OTP on your phone; a leaked password alone gets the attacker nowhere.

## Quick quiz

### Q3. What are FAR and FRR in biometric authentication?

**FAR (False Acceptance Rate)** is how often a wrong person is accepted: dangerous, an impostor gets in. **FRR (False Rejection Rate)** is how often the right person is rejected: annoying, a genuine user is locked out. A stricter sensor lowers FAR but raises FRR.

## Summary

- **Authentication** = verifying a claimed identity; identification is the claim, authentication the proof.
- It always comes **before** authorization.
- **Factors:** something you know, have, are.
- **MFA:** two or more factors of **different** types; passwords are stored as salted hashes.
- **Mistake to avoid:** calling password + security question "two-factor"; both are things you know.
