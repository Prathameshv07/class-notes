---
id: sensors-and-actuators
title: Sensors and Actuators
subject: embedded-systems
unit: 1
type: theory
syllabus: [UITIV-005, UDSIV-005]
lectures: 0.5
status: draft
sources:
  - "Shibu K V, Introduction to Embedded Systems, McGraw Hill, Ch. 2, sensors and actuators (verify)"
  - "Texas Instruments, LM35 Precision Centigrade Temperature Sensor datasheet (verify)"
  - "Raj Kamal, Embedded Systems: Architecture, Programming and Design, Tata McGraw Hill (verify)"
---

## Hook

An automatic street light switches itself on at dusk and off at dawn, and nobody presses a button. A **sensor** (a light-dependent resistor, LDR) measures how dark it is; the microcontroller compares the reading with a limit; an **actuator** (a relay) switches the 230 V lamp on. A microcontroller on its own only moves bits: sensors are its eyes and ears, actuators are its hands.

## Explained

### Q1. What is a sensor? Explain the types of sensors. ⭐

==A sensor detects a physical quantity and converts it into an electrical signal that an embedded system can read.==

- ==**Physical quantities:**== temperature, light, sound, pressure, distance, motion, gas.
- ==**Input transducer:**== a transducer converts energy from one form to another; a sensor is the input kind.
- ==**Analog sensor:**== continuous voltage output, needs an ADC (LM35: 10 mV per °C; LDR).
- ==**Digital sensor:**== output 0/1 or a digital number, connects straight to a port pin (PIR, push button, DHT11).
- ==**Active sensor:**== needs external power (LM35, ultrasonic); ==**passive sensor:**== makes its own signal (thermocouple, piezo).
- ==**Contact or non-contact:**== thermometer probe or IR thermometer.

```mermaid
flowchart LR
  accTitle: How a microcontroller reads an analog sensor
  accDescr: A physical quantity such as temperature is measured by a sensor, which gives a voltage; an ADC converts the voltage to a number that the microcontroller reads.
  Q["Temperature 32 °C"] --> S["LM35: 320 mV"] --> A["ADC: number"] --> M["Microcontroller reads 32 °C"]
```

**Everyday example:** a mobile phone has many sensors: a light sensor dims the screen in the dark, an accelerometer rotates the screen when you turn the phone.

### Q4. What is an actuator? Why is a driver needed between the 8051 and an actuator? ⭐

==An actuator converts an electrical signal from the controller into a physical action such as motion, light or sound.==

- ==**Examples:**== LED (light), buzzer (sound), DC motor (rotation), stepper motor (fixed steps), servo (set angle), relay (switches a high-power circuit), solenoid valve (opens a pipe).
- ==**Output transducer:**== electrical energy in, physical action out.
- ==**Port pins are weak:**== only a few milliamperes at 5 V; a motor needs about an ampere and a lamp runs on 230 V AC.
- ==**Transistor or driver IC**== (ULN2003, L293D) for motors.
- ==**Relay**== for mains devices: a small coil current switches a separate high-power circuit.
- ==**Optocoupler**== keeps the high-voltage side electrically isolated from the controller.

```mermaid
flowchart LR
  accTitle: Temperature-controlled fan
  accDescr: The LM35 sensor feeds an ADC; the microcontroller compares the reading with a set limit and drives a transistor or relay, which switches the fan.
  T["LM35 sensor"] --> A["ADC"] --> M["Microcontroller: above 30 °C?"] --> D["Driver / relay"] --> F["Fan (actuator)"]
```

**Everyday example:** in a washing machine the controller opens a **solenoid valve** to let water in and runs the **drum motor** through a driver; the 8051-sized chip never carries the motor's current itself.

## Quick quiz

### Q6. Differentiate between analog and digital sensors with one example each.

> [!answer]- Answer
> An **analog** sensor gives a continuous voltage or current and needs an ADC before the microcontroller (LM35, LDR). A **digital** sensor gives 0/1 or a digital number and connects directly to a port pin or serial bus (PIR module, push button, DHT11).

## Summary

- **Sensor:** physical quantity → electrical signal (input transducer); **actuator:** electrical signal → physical action (output transducer).
- Sensor types: analog / digital, active / passive, contact / non-contact.
- Analog sensors need an ADC (the basic 8051 has none: use an ADC0804).
- Actuators need a driver: transistor or ULN2003 for motors, relay for 230 V, optocoupler for isolation.
- **Mistake to avoid:** connecting a motor or lamp straight to a port pin; a pin gives only a few milliamperes.
