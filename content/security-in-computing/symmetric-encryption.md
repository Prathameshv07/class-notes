---
id: symmetric-encryption
title: Symmetric Encryption
subject: security-in-computing
unit: 2
type: theory
syllabus: [UITVI-001]
lectures: 0.5
status: draft
sources:
  - "William Stallings, Cryptography and Network Security, chapters on classical encryption, block ciphers, DES and AES (verify)"
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on encryption (verify)"
  - "NIST FIPS 197, Advanced Encryption Standard (AES)"
---

## Hook

Your WhatsApp messages and UPI PIN cross college Wi-Fi, mobile towers and internet exchanges that you do not control. Anyone on the path could copy them. The only protection on someone else's network is to scramble the data so only the receiver can unscramble it. The fastest way to do that uses **one shared key**, like a locker that you and a friend open with copies of the same key.

## Explained

### Q1. What is symmetric encryption? Explain with an example and name common algorithms. ⭐

==Symmetric (secret-key) encryption uses the same shared key to encrypt and decrypt data.==

- ==**Plaintext → ciphertext:**== the readable message is turned into unreadable data with key $K$: $C = E_K(P)$, and back with the same key: $P = D_K(C)$.
- ==**Algorithm public, key secret:**== security depends only on keeping the key secret (Kerckhoffs's principle).
- **Example (Caesar cipher, key 3):** shift each letter 3 places: `HELLO` → `KHOOR`; the receiver shifts back 3.
- ==**DES:**== 56-bit key; broken by brute force, not used now.
- ==**AES:**== 128, 192 or 256-bit keys; today's standard (NIST, 2001).
- ==**Fast:**== used for Wi-Fi (WPA2/WPA3), disk encryption, VPNs and HTTPS data.

```mermaid
flowchart LR
  accTitle: Symmetric encryption
  accDescr: The sender encrypts plaintext with shared key K to get ciphertext, which crosses the network. The receiver decrypts it with the same key K to get the plaintext back.
  P1["Plaintext"] --> E["Encrypt with key K"] --> C["Ciphertext over network"] --> D["Decrypt with same key K"] --> P2["Plaintext"]
```

**Everyday example:** your phone encrypts all its storage with AES; the key is unlocked by your PIN or fingerprint, so a thief reading the chip sees only ciphertext.

### Q2. What is the key distribution problem in symmetric encryption? ⭐

==The key distribution problem is that both parties must share the same secret key safely before they can communicate securely.==

- ==**Sending the key over the network is unsafe:**== an attacker who copies it can read everything.
- ==**Keys grow fast:**== every pair needs its own key, so $n$ users need $\frac{n(n-1)}{2}$ keys.
- **Worked numerical:** 50 users need $50 \times 49 / 2 =$ **1,225 keys**; 100 users need 4,950.
- ==**No non-repudiation:**== both sides hold the same key, so either could have written a message.
- ==**Solution:**== use public-key cryptography to exchange the key, then symmetric encryption for the data ([[public-key-encryption]]).

```mermaid
flowchart LR
  accTitle: Keys needed by four users
  accDescr: Four users A, B, C and D each need a separate shared key with every other user, which makes six keys in total, using the formula n times n minus one over two.
  A((A)) --- B((B))
  A --- C((C))
  A --- D((D))
  B --- C
  B --- D
  C --- D
```

**Everyday example:** you and a friend each hold a copy of one locker key; it works, but you had to hand over the copy in person. Posting it would let the postman make his own copy.

## Quick quiz

### Q3. What is the difference between a block cipher and a stream cipher?

A **block cipher** encrypts fixed-size blocks of data, for example 128 bits at a time (DES, AES). A **stream cipher** encrypts one bit or byte at a time by mixing the data with a key stream (ChaCha20, used in mobile HTTPS).

## Summary

- **Symmetric encryption:** one shared key encrypts and decrypts.
- The algorithm can be public; only the **key** must stay secret.
- **AES** is the current standard; **DES** (56-bit) is broken.
- **Key distribution problem:** the key must be shared safely; $n$ users need $n(n-1)/2$ keys.
- **Mistake to avoid:** thinking the algorithm must be secret; strong ciphers are public, the key is the secret.
