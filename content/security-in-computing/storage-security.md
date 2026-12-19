---
id: storage-security
title: Storage Security
subject: security-in-computing
unit: 2
type: theory
syllabus: [UITVI-001]
lectures: 0.5
status: draft
sources:
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapter on storage security (verify)"
  - "NIST SP 800-209, Security Guidelines for Storage Infrastructure"
  - "NIST SP 800-88 Rev. 1, Guidelines for Media Sanitization"
---

## Hook

A company sells its old laptops after "formatting" the disks. A student runs a free recovery tool and finds salary slips and passwords. Another company leaves a cloud storage bucket set to "public" after a quick test; months later lakhs of customer records are found open on the internet. No server was hacked: data **at rest** was simply guarded less carefully than data on the move.

## Explained

### Q1. What is storage security? Explain how storage and its security evolved. ⭐

==Storage security is the set of controls that protect stored data, and the systems that hold it, from unauthorised access, change, loss and destruction.==

- ==**DAS (Direct-Attached Storage):**== disks inside one server; security = physical security of that server.
- ==**NAS (Network-Attached Storage):**== a file server shared on the network; security = file permissions and network access.
- ==**SAN (Storage Area Network):**== a separate high-speed storage network for servers; security = zoning, LUN masking, admin access.
- ==**Cloud storage:**== rented over the internet; security = correct configuration, identity and encryption.
- ==**The shift:**== from physical locks to access control, encryption and correct configuration.

```mermaid
flowchart LR
  accTitle: Evolution of storage and its main security control
  accDescr: Storage moved from direct-attached disks protected by physical security, to network-attached storage protected by file permissions, to storage area networks protected by zoning and LUN masking, to cloud storage protected by identity, encryption and configuration.
  A["DAS: physical security"] --> B["NAS: file permissions"] --> C["SAN: zoning, LUN masking"] --> D["Cloud: identity, encryption, configuration"]
```

**Everyday example:** a college moving its files from one office PC (DAS) to a shared drive (NAS) and then to Google Drive (cloud) must move from locking the room to managing who may open which folder.

### Q2. What are the risks to stored data? Explain risk remediation and modern protection. ⭐

==Risk remediation means finding the weaknesses in storage and taking action to remove or reduce them.==

- ==**Risks:**== weak permissions or public buckets, stolen laptops and pen drives, careless disposal, ransomware, disk failure, insider misuse.
- ==**Remediate in order:**== classify data → find exposures → prioritise by risk ([[risk-analysis]]) → fix → verify and monitor.
- ==**Encrypt at rest:**== BitLocker, phone storage, cloud server-side encryption, keys kept separately.
- ==**Least-privilege access**== and separate storage admin accounts with MFA.
- ==**Offline or immutable backups**== (3-2-1 rule), so ransomware cannot reach every copy.
- ==**Secure disposal:**== overwrite, cryptographic erase or physical destruction; a normal format does not remove data.

```mermaid
flowchart LR
  accTitle: Storage risk remediation cycle
  accDescr: Remediation runs in a loop: classify the data, find exposures, prioritise by risk, fix the weaknesses, then verify and monitor, which feeds back into classifying again.
  C["Classify data"] --> F["Find exposures"] --> P["Prioritise by risk"] --> X["Fix: restrict, encrypt, isolate"] --> V["Verify and monitor"] --> C
```

**Everyday example:** in the 2022 AIIMS ransomware attack, connected backup servers were encrypted too; data came back from secondary servers that were not infected and were quickly disconnected.

## Quick quiz

### Q3. Why is a normal format not enough before disposing of a disk?

A format removes only the index; the data stays on the disk until it is overwritten, and free recovery tools can read it back. Proper sanitisation overwrites the disk, uses cryptographic erase, or physically destroys it.

## Summary

- **Storage security** protects data at rest: disks, NAS, SAN, backups, cloud.
- **Evolution:** DAS → NAS → SAN → cloud; protection moved from locks to access control, encryption and configuration.
- **Remediation:** classify → find exposures → prioritise → fix → verify.
- **Protection:** encryption at rest, least privilege, offline/immutable backups, secure disposal.
- **Mistake to avoid:** thinking "format" erases data; it only removes the index.
