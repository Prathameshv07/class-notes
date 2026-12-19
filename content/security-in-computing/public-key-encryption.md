---
id: public-key-encryption
title: Public-Key Encryption and Digital Signatures
subject: security-in-computing
unit: 2
type: theory
syllabus: [UITVI-001]
lectures: 0.5
status: draft
sources:
  - "William Stallings, Cryptography and Network Security, chapters on public-key cryptography, RSA, and digital signatures (verify)"
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on encryption (verify)"
  - "W. Diffie and M. Hellman, 'New Directions in Cryptography', IEEE Transactions on Information Theory, 1976"
---

## Hook

You open your bank's website for the first time. You have never met the bank or exchanged a key with it, and strangers sit on the network in between. Yet within a second the padlock appears. Think of a **letterbox with a slot**: anyone can drop a letter in (the public key), but only the owner can open the box (the private key). That is how strangers communicate securely.

## Explained

### Q1. What is public-key encryption? How is it used for confidentiality and digital signatures? ⭐

==Public-key (asymmetric) encryption uses two related keys: a public key shared with everyone and a private key kept only by its owner.==

- ==**What one key locks, only the other unlocks**==; the private key cannot be worked out from the public key.
- ==**Confidentiality:**== encrypt with the **receiver's public key**; only the receiver's private key decrypts it.
- ==**Digital signature:**== the sender signs a hash of the document with **his private key**; anyone verifies with his public key.
- ==**A signature proves**== authentication (who sent it), integrity (not changed) and non-repudiation (cannot deny it).
- ==**Fewer keys:**== $n$ users need only $n$ key pairs.
- **Algorithms:** RSA (encryption, signatures), Diffie–Hellman (key agreement), ECC (short keys, used on phones).

```mermaid
flowchart TB
  accTitle: Public-key encryption and digital signatures
  accDescr: For confidentiality, Riya encrypts with Amit's public key and only Amit's private key decrypts. For a signature, Amit signs the document's hash with his private key and anyone verifies it with Amit's public key.
  subgraph Confidentiality
    A1["Riya: plaintext"] -->|"Amit's PUBLIC key"| B1["Ciphertext"] -->|"Amit's PRIVATE key"| C1["Amit reads it"]
  end
  subgraph Signature
    A2["Amit: hash of document"] -->|"Amit's PRIVATE key"| B2["Signature"] -->|"Amit's PUBLIC key"| C2["Anyone: valid or not"]
  end
```

**Everyday example:** income-tax and GST returns are signed with a Digital Signature Certificate on a USB token; the private key never leaves the token, and the portal checks the signature with the public key.

### Q2. Explain the RSA algorithm with a small example. ⭐

==RSA is a public-key algorithm whose security rests on the difficulty of factoring the product of two large primes.==

1. ==**Choose two primes**== $p = 3$, $q = 11$; then $n = p \times q = 33$.
2. ==**Compute**== $\phi(n) = (p-1)(q-1) = 2 \times 10 = 20$.
3. ==**Choose $e$**== sharing no factor with 20: $e = 3$. **Public key** $= (3, 33)$.
4. ==**Find $d$**== with $e \times d \bmod 20 = 1$: $d = 7$ (since $21 \bmod 20 = 1$). **Private key** $= (7, 33)$.
5. ==**Encrypt**== $M = 4$: $C = 4^3 \bmod 33 = 64 \bmod 33 = 31$.
6. ==**Decrypt:**== $31^7 \bmod 33 = 4$, the original message.

```mermaid
flowchart LR
  accTitle: RSA key generation and use
  accDescr: Two primes give n and phi of n; e is chosen and d is calculated, giving the public key e, n and the private key d, n. The message is encrypted with e and decrypted with d.
  P["p, q primes"] --> N["n = p × q, φ(n)"] --> K["choose e, find d"] --> U["C = M^e mod n; M = C^d mod n"]
```

**Everyday example:** real RSA uses primes hundreds of digits long (keys of 2048 bits or more), so factoring $n$ would take longer than any computer can manage.

## Quick quiz

### Q3. Why are symmetric and public-key encryption used together?

Public-key encryption solves key distribution but is hundreds of times slower; symmetric encryption is fast but needs a shared key. **Hybrid encryption** uses public-key cryptography once to exchange a random symmetric key, then fast AES for all the data. HTTPS, secure email and VPNs work this way.

## Summary

- **Public-key encryption:** a public key for everyone, a private key for the owner only.
- **Confidentiality:** encrypt with the receiver's **public** key.
- **Signature:** sign with the sender's **private** key; verify with his public key.
- **RSA:** $n = pq$, $\phi(n) = (p-1)(q-1)$, $ed \bmod \phi(n) = 1$.
- **Mistake to avoid:** "a signature is made with the public key". It is made with the **private** key.
