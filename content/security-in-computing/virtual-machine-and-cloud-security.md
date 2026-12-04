---
id: virtual-machine-and-cloud-security
title: Virtual Machine and Cloud Security
subject: security-in-computing
unit: 4
type: theory
syllabus: [UITVI-001]
status: draft
sources:
  - "Mark Rhodes-Ousley, Information Security: The Complete Reference, 2nd ed., chapters on virtual machines and cloud computing security (verify)"
  - "NIST SP 800-125, Guide to Security for Full Virtualization Technologies"
  - "NIST SP 800-145, The NIST Definition of Cloud Computing"
  - "Cloud Security Alliance, Top Threats to Cloud Computing (verify current edition)"
---

## Why should you care?

Today, most new applications in India do not run on a server in the office. They run on virtual machines in a cloud data centre: an EdTech app on AWS, a startup's database on Azure, a government portal on the national cloud, MeghRaj.

This changes security in two ways. First, many customers now share the same physical hardware, separated only by software. Second, a whole company's servers can be created, copied or exposed with a few clicks. Many of the largest data leaks of recent years were not clever hacks: someone left a cloud storage bucket public, or an admin account had no MFA.

To work in IT today, you must know what the cloud provider protects and what is still your job.

## In one line

VM and cloud security protects virtual machines, the hypervisors that run them and services rented from cloud providers, by securing the virtualisation layer and by the customer correctly managing identities, configuration and data under the shared responsibility model.

## Diagram

```mermaid
flowchart TB
  accTitle: Shared responsibility in IaaS, PaaS and SaaS
  accDescr: In all three cloud models the provider secures the physical data centre and hardware. In IaaS the customer secures the operating system, applications, data and access. In PaaS the customer secures applications, data and access. In SaaS the customer secures data and access only.
  subgraph Customer[Customer always secures]
    DA[Data and user access]
  end
  subgraph Provider[Provider always secures]
    PH[Physical data centre, hardware, hypervisor]
  end
  IaaS[IaaS: customer also secures OS and applications] --> DA
  PaaS[PaaS: customer also secures applications] --> DA
  SaaS[SaaS: provider runs everything else] --> DA
  PH --> IaaS & PaaS & SaaS
```

## Analogy and real-life example

**Analogy: renting a flat.** The building owner looks after the structure, the main gate and the lift (the provider). You are responsible for locking your own door and deciding who gets a key (the customer). Renting a furnished flat (SaaS) leaves you less to manage than an empty one (IaaS), but nobody else will lock your door for you.

**Real example: exposed cloud storage.** Security researchers have repeatedly found cloud storage buckets belonging to Indian and global companies left open to the public, exposing customer documents. The cloud provider's security did not fail; the customer's configuration did.

## Explained

### Q1. What are a virtual machine and a hypervisor? ⭐

==A virtual machine (VM) is a software-based computer that runs its own operating system on shared physical hardware; a hypervisor is the software that creates and isolates VMs.==

- ==**Isolation:**== each VM should not see or affect others on the same host.
- ==**Type 1 (bare-metal) hypervisor:**== runs directly on hardware (VMware ESXi, Microsoft Hyper-V, KVM).
- ==**Type 2 (hosted) hypervisor:**== runs on top of a normal OS (VirtualBox, VMware Workstation).
- ==**Benefits:**== better hardware use, quick setup, snapshots, easy testing.

### Q2. What are the security threats to virtual machines? ⭐

- ==**VM escape:**== code inside a VM breaks out and controls the hypervisor or other VMs (Q6).
- ==**Hypervisor vulnerabilities:**== one flaw affects every VM on the host.
- ==**VM sprawl:**== forgotten, unpatched VMs pile up (Q8).
- ==**Inter-VM traffic:**== VMs on one host talk through a virtual switch that physical firewalls cannot see.
- ==**Snapshot and image leakage:**== copies of VMs contain passwords and data.
- ==**Management console compromise:**== whoever controls the console controls all VMs.

### Q3. What are the cloud service models and the shared responsibility model? ⭐

| Model | Provider gives | Customer still secures | Example |
|---|---|---|---|
| ==IaaS== | Virtual servers, storage, network | OS, applications, data, access | AWS EC2, Azure VMs |
| ==PaaS== | A platform to run code | Applications, data, access | Google App Engine, Azure App Service |
| ==SaaS== | A complete application | Data and user access | Gmail, Microsoft 365, Zoho |

==Under the shared responsibility model, the provider secures the cloud itself and the customer secures what they put in it and who can reach it.==

### Q4. What are the main threats to cloud computing? ⭐

- ==**Misconfiguration:**== public storage buckets, open ports, overly broad permissions. The most common cause of cloud breaches.
- ==**Account hijacking:**== stolen admin credentials without MFA.
- ==**Insecure APIs:**== cloud services are controlled through APIs; weak keys expose everything.
- ==**Data breaches and loss:**== weak encryption, deleted data with no backup.
- ==**Insider threats:**== at the customer or the provider.
- ==**Lack of visibility:**== not knowing what resources exist or who changed them.

### Q5. How are VMs and cloud services secured?

- ==**Harden and patch the hypervisor**== and each VM; remove unused VMs.
- ==**Protect management access:**== MFA, least privilege, separate admin network.
- ==**Identity and Access Management (IAM):**== individual accounts, roles, no shared root keys.
- ==**Encrypt data**== at rest and in transit; manage keys carefully.
- ==**Logging and monitoring:**== cloud audit logs into a SIEM ([[siem]]).
- ==**Configuration checks:**== cloud security posture tools that flag public buckets and open ports.

### Q6. What is VM escape? [2M]

==VM escape is an attack in which a program inside a virtual machine breaks out of its isolation and gains control of the hypervisor or other VMs.==

- **Impact:** one compromised VM can expose every VM on the host.
- ==**Defence:**== patch hypervisors promptly; limit VM features such as shared folders.

### Q7. What is the difference between Type 1 and Type 2 hypervisors? [2M]

| Point | Type 1 (bare-metal) | Type 2 (hosted) |
|---|---|---|
| ==Runs on== | Directly on hardware | On a host operating system |
| ==Security and speed== | Smaller attack surface, faster | Host OS adds risk and overhead |
| ==Used for== | Data centres and clouds | Labs, testing, personal use |

### Q8. What is VM sprawl? [2M]

==VM sprawl is the uncontrolled growth of virtual machines that are no longer managed, patched or needed.==

- **Risk:** forgotten VMs with old software become easy targets.
- ==**Fix:**== keep an inventory, assign an owner to every VM, and delete unused ones.

> [!beyond] Beyond the syllabus
> **Containers** (Docker, Kubernetes) share the host's OS kernel instead of running a full OS per workload. They are lighter than VMs but give weaker isolation, so container image scanning and runtime security are separate skills.

## Key points

> [!important] Key points
> - VM: software computer on shared hardware. Hypervisor: creates and isolates VMs. Type 1 bare-metal (ESXi, Hyper-V, KVM); Type 2 hosted (VirtualBox).
> - VM threats: VM escape, hypervisor flaws, VM sprawl, invisible inter-VM traffic, snapshot leakage, console compromise.
> - Cloud models: IaaS (customer secures OS up), PaaS (applications up), SaaS (data and access).
> - Shared responsibility: provider secures the cloud; customer secures what is in it and who reaches it.
> - Cloud threats: misconfiguration (most common), account hijacking, insecure APIs, data breach/loss, insiders, poor visibility.
> - Controls: hardening and patching, protected management, IAM with MFA, encryption, logging to SIEM, configuration checks.

## Common mistakes

> [!warning] Common mistake
> Assuming the cloud provider is responsible for everything. The provider will not stop you from making a storage bucket public or giving everyone admin rights.

> [!warning] Common mistake
> Treating VMs on the same host as physically separate. Traffic between them may never reach a physical firewall, so virtual firewalls or segmentation are needed.

## Sources

- Mark Rhodes-Ousley, *Information Security: The Complete Reference*, 2nd ed., McGraw-Hill, chapters on virtual machines and cloud security (verify).
- NIST Special Publication 800-125, *Guide to Security for Full Virtualization Technologies*.
- NIST Special Publication 800-145, *The NIST Definition of Cloud Computing*.
- Cloud Security Alliance, *Top Threats to Cloud Computing* (verify current edition).
