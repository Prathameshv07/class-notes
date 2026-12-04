---
id: embedded-industry-trends
title: "Trends in the Embedded Industry: IoT and Edge Computing"
subject: embedded-systems
unit: 4
type: theory
syllabus: [UITIV-005, UDSIV-005]
status: draft
sources:
  - "Shibu K V, Introduction to Embedded Systems, McGraw Hill, Ch. 16, trends in the embedded industry (verify)"
  - "Arshdeep Bahga and Vijay Madisetti, Internet of Things: A Hands-on Approach, Universities Press, Ch. 1 (verify)"
  - "Pete Warden and Daniel Situnayake, TinyML, O'Reilly (verify)"
---

## Why should you care?

Twenty years ago, an embedded system was a lonely box: a washing machine controller knew nothing of the world outside the machine. Today the same controller can tell your phone that the wash is done, download a new wash program, and report a failing motor to the service centre before it breaks.

The 8051 skills you learned are the foundation, but the products you will build or maintain in your career will be connected, smarter and often battery-powered. Knowing where the industry is going helps you choose what to learn next, and the syllabus asks specifically about IoT and edge computing.

## In one line

The main trends in the embedded industry are connectivity (the Internet of Things, where devices sense, communicate and are controlled over networks), edge computing (processing data on or near the device instead of only in the cloud, now including AI on microcontrollers), more powerful yet low-power processors and SoCs, open-source hardware and software, and a growing focus on security.

## Diagram

```mermaid
flowchart LR
  accTitle: Device, edge and cloud in an IoT system
  accDescr: Sensors and actuators on devices connect to an edge gateway or the device itself, which processes data locally for fast decisions. Summaries go to the cloud for storage, analytics and dashboards, which users reach through phone apps. Commands flow back down.
  D[Devices: sensors, actuators, MCU] <--> E[Edge: local processing, fast decisions]
  E <--> C[Cloud: storage, analytics, dashboards]
  C <--> U[Users: phone apps, web]
```

```flow
thermometer: Sensor reads data -> cpu: Edge device processes -> wifi: Sends summary -> cloud: Cloud stores and analyses -> smartphone: User sees and controls
```

## Analogy and real-life example

### Analogy

A large company's branch offices. Small decisions (giving a customer a receipt, fixing a jammed door) are made on the spot by the branch manager (edge), because waiting for head office would be too slow. Monthly reports go to head office (cloud), which studies trends across all branches and sends back new policies. IoT connects the branches; edge computing decides what is handled locally.

### Real system: smart farming in Maharashtra

Soil-moisture sensors in a sugarcane field are read by a low-power microcontroller with a LoRa radio. The node itself decides to open the drip valve when moisture falls below a threshold (edge), even if the internet is down. Every hour it sends a short summary to a cloud dashboard, where the farmer sees the field's history on a phone and receives weather-based advice.

## Explained

### Q1. What is the Internet of Things (IoT)? ⭐

==The Internet of Things is a network of physical devices with embedded sensors, processors and communication that collect and exchange data over the internet and can be monitored and controlled remotely.==

- ==**Things:**== embedded devices with sensors and actuators (meters, cameras, appliances, vehicles).
- ==**Connectivity:**== Wi-Fi, Bluetooth Low Energy, Zigbee, LoRaWAN, NB-IoT and cellular.
- ==**Cloud and apps:**== store data, analyse it and present it on dashboards and phones.
- ==**Examples:**== smart meters, fitness bands, smart homes, connected cars, smart agriculture.

### Q2. What is edge computing? Why is it needed? ⭐

==Edge computing processes data on the device or a nearby gateway, close to where it is produced, instead of sending all of it to a distant cloud.==

- ==**Low latency:**== decisions in milliseconds (machine safety, braking), without a round trip to the cloud.
- ==**Less bandwidth and cost:**== only summaries or events are sent, not raw data.
- ==**Works offline:**== the device keeps working when the network fails.
- ==**Privacy:**== sensitive data (camera images, health readings) can stay on the device.

### Q3. Compare cloud computing and edge computing for IoT. [2M]

| Point | Cloud | Edge |
|---|---|---|
| ==Where data is processed== | Remote data centre | On or near the device |
| ==Response time== | Slower (network delay) | Fast |
| ==Best for== | Long-term storage, big analytics, many devices | Real-time decisions, offline operation, privacy |

Most real systems use **both**: the edge for quick local action, the cloud for history and analytics.

### Q4. Explain the major trends in the embedded industry. ⭐

- ==**Connected devices (IoT):**== most new products include wireless connectivity.
- ==**AI at the edge (TinyML):**== small machine-learning models run on microcontrollers for wake-word detection, gesture and fault prediction.
- ==**More powerful, lower-power processors:**== 32-bit ARM Cortex-M and RISC-V chips at 8-bit prices; System-on-Chip (SoC) with radio, processor and memory on one chip.
- ==**Open-source hardware and software:**== Arduino, Raspberry Pi, RISC-V, FreeRTOS, Zephyr.
- ==**Security by design:**== secure boot, encrypted communication, signed over-the-air (OTA) firmware updates.
- ==**Energy efficiency and harvesting:**== devices that run for years on a coin cell or on solar power.

### Q5. What are the challenges of IoT-based embedded systems? [2M]

- ==**Security and privacy:**== millions of connected devices can be hacked if not protected.
- ==**Power:**== battery devices must transmit rarely and sleep most of the time.
- ==**Interoperability:**== devices from different makers using different protocols must work together.
- ==**Updates and maintenance:**== firmware in the field must be updated safely over the air.

## Key points

> [!important] Key points
> - IoT: embedded devices with sensors, processing and connectivity, monitored and controlled over the internet.
> - Edge computing: process data on or near the device; low latency, less bandwidth, works offline, better privacy.
> - Cloud for storage and analytics; edge for real-time local decisions; usually both together.
> - Trends: IoT, AI at the edge (TinyML), 32-bit low-power MCUs and SoCs, RISC-V and open source, security by design (secure boot, OTA), energy harvesting.
> - Challenges: security, power, interoperability, safe field updates.

## Common mistakes

> [!warning] Common mistake
> **Thinking edge computing replaces the cloud.** Edge devices handle quick local decisions; the cloud still stores history and analyses data from many devices. Most IoT systems use both.

> [!warning] Common mistake
> **Calling any device with Wi-Fi "IoT" without its other parts.** An IoT system also needs sensing or actuation, data handling and remote monitoring or control; connectivity alone is not enough.

## Sources

- Shibu K V, *Introduction to Embedded Systems*, McGraw Hill, Ch. 16, "Trends in the embedded industry" (verify).
- Arshdeep Bahga and Vijay Madisetti, *Internet of Things: A Hands-on Approach*, Universities Press, Ch. 1 (verify).
- Pete Warden and Daniel Situnayake, *TinyML: Machine Learning with TensorFlow Lite on Arduino and Ultra-Low-Power Microcontrollers*, O'Reilly (verify).
