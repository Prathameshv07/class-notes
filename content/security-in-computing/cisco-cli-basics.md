---
id: cisco-cli-basics
title: "Revision: Cisco CLI and Packet Tracer Basics"
subject: security-in-computing
unit: 0
type: theory
syllabus: [UITVI-002]
lectures: 0.5
status: draft
sources:
  - "Cisco, Using the Cisco IOS Command-Line Interface (verify exact title for your IOS version)"
  - "Cisco Networking Academy, Cisco Packet Tracer documentation and tutorials (netacad.com)"
---

## Hook

In an office, the reception lets you look around but change nothing. With a staff pass you reach the office, where you can see everything; settings are changed only in the control room, and each machine there has its own panel. A Cisco router works the same way, and the **prompt always tells you which room you are in**. Most first-lab errors are not security mistakes at all: a command typed at the wrong prompt, a forgotten `no shutdown`, or work not saved.

## Explained

### Q1. What are the Cisco CLI modes, and how do you move between them? ⭐

==The Cisco CLI has user, privileged and configuration modes, each with its own prompt; `enable`, `configure terminal`, `exit` and `end` move between them.==

| Prompt | Mode | Get there with |
|---|---|---|
| `R1>` | User: basic checks only | starting point |
| `R1#` | Privileged: all `show` commands, save | `enable` |
| `R1(config)#` | Global configuration | `configure terminal` |
| `R1(config-if)#` | One interface | `interface g0/1` |
| `R1(config-router)#` | OSPF settings | `router ospf 1` |

- ==**Read the prompt before typing**==: most `% Invalid input` errors come from the wrong mode.
- ==**`exit`**== goes back one level; ==**`end`**== (Ctrl+Z) jumps straight back to `R1#`.
- ==**`?`**== lists what can be typed next; ==**Tab**== completes a word; abbreviations work (`sh ip int br`).
- ==**`do`**== runs a `show` command from configuration mode: `do show ip interface brief`.

```mermaid
flowchart LR
  accTitle: Cisco CLI modes
  accDescr: From user mode, enable leads to privileged mode. Configure terminal leads to global configuration. From there, interface or router ospf lead to their sub-modes. End returns straight to privileged mode.
  U["R1> user"] -->|enable| P["R1# privileged"]
  P -->|configure terminal| G["R1(config)#"]
  G -->|interface g0/1| I["R1(config-if)#"]
  G -->|router ospf 1| O["R1(config-router)#"]
  I -->|end| P
  O -->|end| P
```

**Everyday example:** network engineers in banks and ISPs configure thousands of Cisco devices through exactly these prompts, usually over SSH.

### Q2. What do `no`, `show`, running and startup configuration mean? How do you save? ⭐

==`show` only displays, `no` undoes a command, the running configuration is what the router uses now and the startup configuration is the saved copy loaded at boot.==

- ==**`no` undoes:**== `no shutdown` turns an interface on; `no ip domain-lookup` stops typos being looked up as hostnames.
- ==**`show` never changes anything**==: `show ip interface brief`, `show running-config`.
- ==**Running configuration:**== in memory (RAM); **lost** when the router restarts.
- ==**Startup configuration:**== saved in NVRAM; loaded at boot.
- ==**Save:**== `copy running-config startup-config`, press Enter at `Destination filename [startup-config]?`.
- ==**In Packet Tracer, save twice:**== on every device, and File → Save for the `.pkt` file.

| Message | Meaning |
|---|---|
| `% Invalid input detected at '^' marker.` | Typo or wrong mode; `^` points at the problem |
| `% Incomplete command.` | Something missing; type `?` |
| `Translating "xyz"...domain server` | A typo looked up as a hostname; `no ip domain-lookup` prevents it |
| `%LINK-5-CHANGED: … changed state to up` | An interface came up (severity 5, notification) |

```mermaid
flowchart LR
  accTitle: Running and startup configuration
  accDescr: Commands change the running configuration in memory. The copy running-config startup-config command saves it to the startup configuration, which is loaded when the router boots.
  C["Your commands"] --> R["Running config (RAM, lost on restart)"] -->|"copy running-config startup-config"| S["Startup config (NVRAM, loaded at boot)"]
```

**Everyday example:** editing a document without pressing Save: it looks fine until the power goes off.

## Quick quiz

### Q3. Which cable joins two routers, and what do the red, amber and green link lights mean in Packet Tracer?

**Copper Cross-Over** joins devices of the same kind (router–router); **Copper Straight-Through** joins different kinds (router–switch, switch–PC). Red = link down (often `no shutdown` missing), amber = starting up (a switch port waits about 30 s), green = up.

## Summary

- **Prompts:** `>` user, `#` privileged, `(config)#` configuration; read the prompt before typing.
- **Move:** `enable`, `configure terminal`, `exit` (one level), `end` (back to `#`).
- **`no`** undoes, **`show`** only displays.
- **Save:** `copy running-config startup-config` on each device, then File → Save.
- **Mistake to avoid:** forgetting `no shutdown`; router interfaces start switched off.
