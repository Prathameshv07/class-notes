---
id: communication-interfaces
title: Communication Interfaces in Embedded Systems
subject: embedded-systems
unit: 1
type: theory
syllabus: [UITIV-005, UDSIV-005]
lectures: 0.5
status: draft
sources:
  - "Shibu K V, Introduction to Embedded Systems, McGraw Hill, Ch. 2, onboard and external communication interfaces (verify)"
  - "NXP Semiconductors, UM10204 I2C-bus specification and user manual (verify)"
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 10, serial communication (verify)"
---

## Hook

Open a smartwatch: a microcontroller, a heart-rate sensor, a motion sensor, a display, a flash chip and a Bluetooth radio, all on a board smaller than a coin. If each chip needed its own bundle of wires, it would never fit on your wrist. So the chips inside talk over **2–4 shared wires** (I2C, SPI), and the watch talks to your phone over **Bluetooth**. Those agreed "languages" are **communication interfaces**: **onboard** ones inside the device, **external** ones to the outside world.

## Explained

### Q1. Explain the onboard communication interfaces of an embedded system. ⭐

==Onboard communication interfaces connect the chips on the same circuit board (processor, sensors, memory, display) to each other.==

- ==**Parallel vs serial:**== parallel sends 8 bits at once on 8 wires (fast, many pins); serial sends one bit after another on 1–2 wires (fewer pins, longer reach).
- ==**UART:**== 2 lines, TX and RX; asynchronous (no clock wire, both sides agree a baud rate such as 9600); each byte framed by start and stop bits; the 8051 has one (P3.0 RXD, P3.1 TXD).
- ==**I2C:**== 2 wires, SDA (data) and SCL (clock); each device has an **address**; half duplex, about 100–400 kbit/s; sensors, RTC, EEPROM.
- ==**SPI:**== 4 wires, MOSI, MISO, SCLK and SS (one select line per device); full duplex and faster (several Mbit/s); SD cards, displays.
- ==**1-Wire:**== one data line plus ground for slow devices (DS18B20 temperature sensor).
- ==**Parallel bus:**== 8051 port driving an LCD with 8 data lines.

```mermaid
flowchart LR
  accTitle: Onboard interfaces in a smartwatch
  accDescr: The microcontroller talks to the motion sensor and clock chip over I2C with two wires, to the display and flash memory over SPI with four wires, and to the Bluetooth module over UART with two wires.
  M["Microcontroller"] -- "I2C (SDA, SCL)" --> S["Motion sensor, clock chip"]
  M -- "SPI (MOSI, MISO, SCLK, SS)" --> D["Display, flash memory"]
  M -- "UART (TX, RX)" --> B["Bluetooth module"]
```

**Everyday example:** in a fitness band, the step-counting motion sensor sits on I2C (only 2 wires), and the screen on SPI (fast enough to redraw it smoothly).

### Q2. Explain the external communication interfaces of an embedded system. ⭐

==External communication interfaces connect an embedded system to other devices, PCs or networks, by wire or wirelessly.==

- ==**RS-232:**== old serial standard for PC COM ports, about 15 m; needs a MAX232 level converter.
- ==**RS-485:**== differential serial, over 1 km and many devices on one pair; industry and energy meters.
- ==**USB:**== fast, plug-and-play, also supplies power; programming boards, connecting to PCs.
- ==**Infrared (IrDA) and Bluetooth:**== short range: TV remotes (line of sight), earphones and fitness bands (about 10 m, low power).
- ==**Wi-Fi and ZigBee:**== Wi-Fi for high speed and internet (smart plugs, CCTV); ZigBee for low-power mesh networks (home and industrial automation).
- ==**GSM/4G (GPRS):**== cellular, long distance: vehicle trackers, UPI soundboxes.

```mermaid
flowchart TB
  accTitle: Groups of external interfaces
  accDescr: External interfaces divide into wired ones, RS-232, RS-485 and USB, and wireless ones, infrared, Bluetooth, Wi-Fi, ZigBee and GSM.
  E["External interfaces"] --> W["Wired: RS-232, RS-485, USB"]
  E --> L["Wireless: IrDA, Bluetooth, Wi-Fi, ZigBee, GSM/4G"]
```

**Everyday example:** a shop's UPI soundbox receives each payment over **4G** and announces it; it is charged and configured over **USB**.

## Quick quiz

### Q3. Compare I2C and SPI.

> [!answer]- Answer
> | Feature | I2C | SPI |
> |---|---|---|
> | Wires | 2 (SDA, SCL) | 4 (MOSI, MISO, SCLK, SS) |
> | Selecting a device | Address | Separate SS line per device |
> | Direction | Half duplex | Full duplex |
> | Speed | Slower (100–400 kbit/s) | Faster (several Mbit/s) |
> | Typical use | Sensors, RTC, EEPROM | SD cards, displays, flash |

## Summary

- **Onboard** interfaces join chips on one board: UART, I2C, SPI, 1-Wire, parallel bus. **External** ones reach other devices: RS-232, RS-485, USB, IrDA, Bluetooth, Wi-Fi, ZigBee, GSM.
- Parallel = many bits at once on many wires; serial = one bit at a time on few wires.
- UART: TX, RX, no clock, agreed baud rate. I2C: 2 wires, addresses. SPI: 4 wires, select line, faster.
- **Mistake to avoid:** calling UART synchronous. UART has no clock wire; I2C and SPI do.
