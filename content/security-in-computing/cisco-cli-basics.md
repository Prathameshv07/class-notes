---
id: cisco-cli-basics
title: "Revision: Cisco CLI and Packet Tracer Basics"
subject: security-in-computing
unit: 0
type: theory
syllabus: [UITVI-002]
status: draft
sources:
  - "Cisco, Using the Cisco IOS Command-Line Interface (verify exact title for your IOS version)"
  - "Cisco Networking Academy, Cisco Packet Tracer documentation and tutorials (netacad.com)"
---

## Why should you care?

Every practical in this subject is done by typing commands into a Cisco router, switch or firewall. Most of the errors students hit in the first lab are not security mistakes at all:

- typing an interface command at the wrong prompt,
- the router "freezing" after a typo,
- forgetting `no shutdown`,
- closing Packet Tracer without saving the configuration.

Ten minutes with this page saves hours of confusion in every practical that follows.

## In one line

The Cisco command-line interface has a few modes, each with its own prompt; you move between them with `enable`, `configure terminal`, `exit` and `end`, check things with `show`, undo things with `no`, and save with `copy running-config startup-config`.

## Diagram

```mermaid
flowchart LR
  accTitle: Cisco CLI modes
  accDescr: From user mode R1 greater-than, enable leads to privileged mode R1 hash. Configure terminal leads to global configuration mode. From there, interface or router ospf commands lead to interface or routing sub-modes. Exit goes back one level and end returns straight to privileged mode.
  U["R1> user"] -->|enable| P["R1# privileged"]
  P -->|configure terminal| G["R1(config)# global"]
  G -->|interface g0/1| I["R1(config-if)#"]
  G -->|router ospf 1| O["R1(config-router)#"]
  I -->|end| P
  O -->|end| P
```

## Analogy and real-life example

**Analogy: rooms in an office.** The reception (user mode) lets you look around but change nothing. With a staff pass (`enable`) you reach the office (privileged mode), where you can see everything. The control room (configuration mode) is where settings are changed, and each machine in it (interface, OSPF) has its own panel. The prompt always tells you which room you are standing in.

**Real example: network engineers' daily work.** Engineers in banks, ISPs and data centres configure thousands of Cisco devices through exactly this CLI, usually over SSH. The commands you learn here are the same ones used in real networks and in CCNA certification.

## Explained

### Q1. What are the CLI modes and their prompts?

| Prompt | Mode | What you can do | How to get there |
|---|---|---|---|
| `R1>` | User EXEC | Basic checks only | Starting point |
| `R1#` | Privileged EXEC | All `show` commands, save, reload | `enable` |
| `R1(config)#` | Global configuration | Settings for the whole device | `configure terminal` |
| `R1(config-if)#` | Interface configuration | Settings for one interface | `interface g0/1` |
| `R1(config-router)#` | Routing configuration | OSPF settings | `router ospf 1` |
| `R1(config-line)#` | Line configuration | Console and remote-login settings | `line console 0` / `line vty 0 4` |

==**Read the prompt before typing:**== most "invalid input" errors come from being in the wrong mode.

### Q2. How do you move between modes?

- ==`enable`:== user → privileged.
- ==`configure terminal` (`conf t`):== privileged → global configuration.
- ==`exit`:== back **one** level.
- ==`end` (or Ctrl+Z):== straight back to privileged mode from anywhere in configuration.
- ==`disable`:== privileged → user.

### Q3. How do you get help and save typing?

- ==**`?`**== lists the commands or options possible at that point (`show ?`, `ip ospf ?`).
- ==**Tab**== completes a partly typed word (`conf` + Tab → `configure`).
- ==**Abbreviations**== work if unambiguous: `sh ip int br` = `show ip interface brief`.
- ==**Up arrow**== recalls earlier commands.
- ==**`do`**== runs a privileged command from configuration mode: `do show ip interface brief`.

### Q4. What do `no`, `show` and the two configurations mean?

- ==**`no` undoes a command:**== `no shutdown` turns an interface on; `no ip domain-lookup` turns lookup off.
- ==**`show` commands only display**==; they never change anything.
- ==**Running configuration:**== the settings in use now, held in memory; lost when the device restarts.
- ==**Startup configuration:**== the saved copy, loaded at boot.
- ==**Save with `copy running-config startup-config`**== (or `write memory`); press Enter at `Destination filename [startup-config]?`.

### Q5. What do common router messages mean?

| Message | Meaning |
|---|---|
| `% Invalid input detected at '^' marker.` | Typo, or wrong mode; the `^` points to the problem |
| `% Incomplete command.` | Something is missing; type `?` |
| `% Ambiguous command:` | The abbreviation matches more than one command |
| `Translating "xyz"...domain server` | A typo was treated as a hostname to look up; prevented by `no ip domain-lookup` |
| `%LINK-5-CHANGED: … changed state to up` | An interface came up (5 = severity "notification") |
| `Would you like to enter the initial configuration dialog?` | First boot; answer `no` |

### Q6. What do you need to know about Packet Tracer itself?

- ==**Tabs:**== **CLI** (type commands), **Config** (rename device, simple settings), **Desktop** on PCs (IP Configuration, Command Prompt, Web Browser).
- ==**Cables:**== **Copper Straight-Through** joins different device types (PC–switch, switch–router); **Copper Cross-Over** joins the same type (router–router, switch–switch). The lightning-bolt "Automatically Choose Connection Type" picks for you.
- ==**Link lights:**== red = down; amber = starting up; green = up.
- ==**Fast Forward Time**== (bottom bar) skips waiting for timers such as OSPF's 40 seconds.
- ==**Save twice:**== `copy running-config startup-config` on each device, **and** File → Save for the `.pkt` file.
- ==**Interface names:**== `G0/1` = GigabitEthernet slot 0 port 1; `Fa0/1` = FastEthernet 0/1.

## Key points

> [!important] Key points
> - Modes: `R1>` user, `R1#` privileged, `(config)#` global, `(config-if)#` interface, `(config-router)#` routing, `(config-line)#` lines.
> - Move: `enable`, `configure terminal`, `exit` (one level), `end` (back to `#`).
> - Help: `?`, Tab, abbreviations, up arrow, `do` in configuration mode.
> - `no` undoes; `show` only displays.
> - Running config = in use now; startup config = saved; save with `copy running-config startup-config`.
> - Packet Tracer: CLI/Config/Desktop tabs; straight-through for different devices, cross-over for same; Fast Forward Time; save the device and the .pkt file.

## Common mistakes

> [!warning] Common mistake
> Configuring everything and closing Packet Tracer without `copy running-config startup-config` and File → Save. The work is lost, and the next practical cannot start from it.

> [!warning] Common mistake
> Typing `show` commands inside configuration mode without `do`. Either use `end` first or put `do` in front.

## Sources

- Cisco, *Using the Cisco IOS Command-Line Interface* (verify exact title for your IOS version).
- Cisco Networking Academy, Cisco Packet Tracer documentation and tutorials, netacad.com.
