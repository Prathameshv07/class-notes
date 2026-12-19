---
id: public-key-infrastructure
title: Public Key Infrastructure (PKI)
subject: security-in-computing
unit: 2
type: theory
syllabus: [UITVI-001]
lectures: 0.5
status: draft
sources:
  - "William Stallings, Cryptography and Network Security, chapter on key management and X.509 certificates (verify)"
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on encryption, PKI (verify)"
  - "Controller of Certifying Authorities (CCA), Government of India, cca.gov.in"
  - "RFC 5280, Internet X.509 Public Key Infrastructure Certificate and CRL Profile"
---

## Hook

On fake café Wi-Fi, an attacker sends you **his own** public key and says "this is your bank's key". You encrypt your password with it; he reads it and passes it on. Nobody notices. You trust a stranger's **passport** only because you trust the government that issued it. The internet needs the same thing: a trusted issuer that vouches "this key belongs to this bank". That is PKI.

## Explained

### Q1. What is PKI? Explain its components. ⭐

==Public Key Infrastructure (PKI) is the framework of authorities, certificates, policies and procedures that binds public keys to verified identities.==

- ==**Certificate Authority (CA):**== issues and signs certificates; the trusted third party.
- ==**Registration Authority (RA):**== checks the applicant's identity before the CA issues a certificate; it does not sign.
- ==**Certificate repository:**== a public directory where certificates can be found.
- ==**CRL / OCSP:**== tell whether a certificate was cancelled (revoked) before expiry.
- ==**Policies and end entities:**== rules for checking identities; the users, servers and devices holding certificates.
- **India:** the Controller of Certifying Authorities (CCA) runs the Root CA of India under the IT Act 2000 and licenses CAs that issue Digital Signature Certificates.

```mermaid
flowchart LR
  accTitle: How PKI issues a certificate
  accDescr: The applicant sends a key and identity to the Registration Authority, which verifies identity and passes the request to the Certificate Authority. The CA signs the certificate, publishes it in the repository and lists revoked certificates in a CRL or OCSP service.
  A["Applicant: public key + identity"] --> RA["RA: verifies identity"] --> CA["CA: signs certificate"]
  CA --> REP["Repository"]
  CA --> REV["CRL / OCSP: revoked list"]
```

**Everyday example:** for a DSC, an office checks your PAN and Aadhaar (RA), and a licensed CA issues the certificate on a USB token.

### Q2. What is a digital certificate? Explain the chain of trust. ⭐

==A digital certificate (X.509) is an electronic document, signed by a CA, that links a public key to its owner's identity.==

- ==**Contains:**== subject (e.g. `www.examplebank.in`), subject's public key, issuer (CA), validity dates, serial number, and the CA's signature.
- ==**Chain of trust:**== the certificate is linked, through intermediate CAs, to a root CA the browser already trusts.
- ==**Root CA:**== self-signed certificate pre-installed in browsers and operating systems (the **trust store**); kept offline.
- ==**Intermediate CA:**== signed by the root; issues certificates to websites.
- ==**Browser checks**== every signature up to the root, the name, the dates and revocation; any failure shows a warning.

```mermaid
flowchart TB
  accTitle: Chain of trust
  accDescr: A root CA in the browser's trust store signs an intermediate CA, which signs the website certificate. The browser verifies the chain from the website up to the root.
  R["Root CA (in browser trust store)"] -->|signs| I["Intermediate CA"] -->|signs| W["Website certificate + public key"]
  B["Browser"] -.->|verifies up to root| W
```

**Everyday example:** the padlock on your bank's site appears only after the browser has checked the bank's certificate up the chain to a trusted root.

## Quick quiz

### Q3. What is a CRL? How is OCSP different?

A **CRL (Certificate Revocation List)** is a signed list of cancelled certificates that the CA publishes at intervals; the verifier downloads the whole list. **OCSP (Online Certificate Status Protocol)** answers "is this one certificate still valid?" in real time, so it is faster and more up to date.

## Summary

- **PKI** binds public keys to verified identities.
- **Components:** CA (signs), RA (verifies identity), repository, CRL/OCSP, policies, end entities.
- **Certificate (X.509):** subject, public key, issuer, validity, serial number, CA signature.
- **Chain of trust:** website → intermediate CA → root CA in the trust store.
- **Mistake to avoid:** saying the RA issues certificates; the RA only verifies, the **CA** signs.
