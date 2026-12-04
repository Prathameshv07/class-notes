---
id: embedded-development-environment
title: Embedded Development Environment, Cross Compilation and File Types
subject: embedded-systems
unit: 4
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Shibu K V, Introduction to Embedded Systems, McGraw Hill, Ch. 13, the embedded system development environment (verify)"
  - "Arm Keil, µVision User's Guide and BL51/OH51 documentation: output files (keil.com)"
---

## Why should you care?

After building `add_p1` in practical 1, open its folder: you will find a dozen files you never created, with extensions like .lst, .obj, .m51, .hex and .uvprojx. Students often delete them, copy the wrong one to the programmer, or submit a .c file when the lab asks for the HEX file.

Every one of those files has a purpose. Knowing the tools of an embedded development environment, why the code is cross-compiled on a PC, and what each output file is for, is basic professional knowledge, and a common exam question.

## In one line

An embedded development environment is the set of tools on a host PC (an IDE with editor, cross compiler, assembler, linker, simulator and debugger) used to build firmware for a different target processor, and it produces a set of files (source, list, object, map and HEX) at each stage of the build.

## Diagram

```mermaid
flowchart LR
  accTitle: Host and target in embedded development
  accDescr: On the host PC, the IDE combines the editor, cross compiler, assembler, linker, simulator and debugger. The finished HEX file goes through a programmer or in-system programming cable to the target board with the 8051, and a debug link can bring information back.
  subgraph HOST[Host PC]
    ED[Editor] --> CC[Cross compiler, assembler, linker]
    CC --> SIM[Simulator, debugger]
  end
  CC -- HEX file --> PRG[Programmer / ISP]
  PRG --> T[Target board: 8051]
  T -. debug link .-> SIM
```

> [!card] file-code · Source files (.c, .h, .a51)
> What you write: C code, header files and assembly.

> [!card] list-checks · List file (.lst)
> The compiler's report: your code, line numbers, errors and memory use.

> [!card] package · Object file (.obj)
> Machine code for one file, not yet given final addresses.

> [!card] file-output · HEX file (.hex)
> The final program in Intel HEX text format, loaded into the chip.

## Analogy and real-life example

### Analogy

A bakery that supplies wedding cakes. The cake is designed and baked in the bakery's kitchen (host PC), with its own ovens and tools, not in the wedding hall (target). Only the finished cake is carried to the hall. The kitchen also keeps the recipe card, the order slip and the delivery note (list, map and object files) in case something must be checked later.

### Real system: an EV charger company

Engineers at an electric-vehicle charger company write firmware on laptops in an IDE (Keil MDK or VS Code with an ARM cross compiler), test it on a simulator, then flash the HEX or BIN file into test chargers over a debug cable. The map file is kept for every release, so if a charger in the field reports a fault address, they can find exactly which function was running.

## Explained

### Q1. What is an IDE? What tools does an embedded IDE contain? ⭐

==An Integrated Development Environment (IDE) is a single program that brings together all the tools needed to write, build, test and download firmware.==

- ==**Editor:**== writing C and assembly with syntax colouring.
- ==**Project manager:**== the list of files, target device and build options.
- ==**Cross compiler, assembler, linker:**== turn the source into the HEX file.
- ==**Simulator:**== runs the program on the PC with virtual peripherals.
- ==**Debugger:**== breakpoints, stepping, watch windows, on the simulator or real hardware.
- ==**Programmer interface:**== downloads the HEX file to the chip.

Examples: **Keil µVision** (8051, ARM), MPLAB X (PIC), STM32CubeIDE, Arduino IDE.

### Q2. What is cross compilation? Why is it used in embedded systems? ⭐ [2M]

- ==**Cross compilation is compiling on one platform (the host) to produce code for another platform (the target).**== Example: Keil C51 runs on a Windows PC and produces 8051 code.
- ==**Target is too small**==: the 8051 has no screen, keyboard, disk or memory to run a compiler.
- ==**Host is faster and better equipped**==: big screen, editor, simulator and debugger.
- ==**Native compilation**== (compiling on the same machine that runs the code) is what a PC does for PC programs.

### Q3. Explain the different files generated during embedded firmware development. ⭐

| File | Extension (Keil) | Contents |
|---|---|---|
| ==Source== | .c, .h, .a51 | Code written by the programmer |
| ==List file== | .lst | Source with line numbers, generated code size, errors and warnings |
| ==Object file== | .obj | Relocatable machine code of one source file |
| ==Map file== | .m51 (Keil), .map | Memory map: where each function and variable was placed; memory use |
| ==HEX file== | .hex | Final program in Intel HEX format, for the programmer or simulator |
| Project file | .uvprojx | Device, file list and build settings |

### Q4. What is a HEX file? Explain the Intel HEX record format. [2M]

==A HEX file stores machine code as text, one record per line, so it can be checked and sent easily to a programmer.==

Each record: `:LLAAAATT[DD…]CC`
- ==**LL**== = number of data bytes; **AAAA** = load address; **TT** = record type (00 data, 01 end of file).
- ==**DD…**== = data bytes; **CC** = checksum (2's complement of the sum of all bytes in the record).
- Example end-of-file record: `:00000001FF`.

### Q5. What is the map file used for? [2M]

- ==**It shows where everything is in memory**==: the address and size of each function, variable and segment.
- ==**It shows how full the memory is**==, warning before the program outgrows the chip.
- ==**It helps debugging**==: a crash address can be matched to the function at that address.

## Key points

> [!important] Key points
> - Embedded development environment: host PC tools for a different target; IDE = editor + project manager + cross compiler + assembler + linker + simulator + debugger + programmer interface.
> - Cross compilation: compile on the host for the target (Keil C51 on a PC → 8051 code).
> - Files: source (.c, .h, .a51), list (.lst), object (.obj), map (.m51), HEX (.hex), project (.uvprojx).
> - Intel HEX record: `:LL AAAA TT DD… CC`; type 00 data, 01 end; checksum = 2's complement.
> - Map file: memory layout and use; helps find crash locations.

## Common mistakes

> [!warning] Common mistake
> **Loading the .c or .obj file into the programmer or Proteus.** The chip needs the final HEX file. The .obj file has no final addresses, and the .c file is not machine code at all.

> [!warning] Common mistake
> **Confusing the list file with the map file.** The list file reports one source file's compilation; the map file reports the whole linked program's memory layout.

## Sources

- Shibu K V, *Introduction to Embedded Systems*, McGraw Hill, Ch. 13, "The embedded system development environment": IDE, cross compilation, files generated during cross-compilation (verify).
- Arm Keil, *µVision User's Guide*; *BL51 Linker/Locator* and *OH51 Object-Hex Converter* documentation (keil.com).
