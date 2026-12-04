---
id: temperature-monitoring-practical
title: Temperature Monitoring and Control System Using the 8051
subject: embedded-systems
unit: 4
type: practical
practical: 17
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 13, ADC0804 and LM35 interfacing (verify)"
  - "Texas Instruments, LM35 precision centigrade temperature sensor datasheet"
  - "Texas Instruments (National Semiconductor), ADC0804 8-bit A/D converter datasheet"
---

## Aim

To design and implement a temperature monitoring and control system with the 8051: read an LM35 sensor through an ADC0804, send the temperature to a terminal every few seconds, and switch a cooling fan on above 35 °C and off below 33 °C.

## Before the lab

- **Software:** Keil µVision 5 (C51), Xtal 11.0592 MHz; Proteus 8: AT89C51, **LM35**, **ADC0804**, BC547, MOTOR (DC), DIODE, RES, CAP, Virtual Terminal.
- **Revise:** [[sensors-and-actuators]] (LM35 as a sensor, fan as an actuator), the UART functions from [[serial-communication-practical]], and binary-to-ASCII from [[8051-data-conversion]].
- **On paper first:** LM35 gives **10 mV per °C**. With Vref/2 = 1.28 V, the ADC0804 full scale is 2.56 V and one step is **10 mV**, so the ADC reading equals the temperature in °C. What does the ADC give at 36 °C? (36 = 24H.)

## Diagram

| From | To | Note |
|---|---|---|
| LM35 Vout | ADC0804 Vin+ (pin 6) | Vin− (pin 7) and AGND (pin 8) to ground |
| ADC0804 DB0–DB7 (pins 18 … 11) | P1.0–P1.7 | Digital temperature |
| ADC0804 RD (pin 2), WR (pin 3), INTR (pin 5) | P2.5, P2.6, P2.7 | CS (pin 1) to ground |
| ADC0804 Vref/2 (pin 9) | 1.28 V | Divider or a 1.28 V POWER terminal |
| ADC0804 CLK R (19), CLK IN (4) | 10 kΩ between 19 and 4; 150 pF from 4 to ground | On-chip clock, about 640 kHz |
| P2.0 | 4.7 kΩ pull-up to +5 V; 1 kΩ → BC547 base; collector → fan motor → +12 V | The pull-up supplies the base current (the port's own pull-up is too weak); diode across the motor |
| P3.1 (TXD), P3.0 (RXD) | Virtual Terminal RXD, TXD | 9600 8N1 |

## Steps

1. ==**Create project `tempctl`**== (practical 1 Steps 1–3, Xtal 11.0592). Start `main.c` with the pin names.
   ```c
   #include <reg51.h>

   sbit ADC_RD = P2^5;
   sbit ADC_WR = P2^6;
   sbit INTR   = P2^7;     // low = conversion finished
   sbit FAN    = P2^0;     // 1 = fan on (through the transistor)
   ```
   → **You should see:** no error when saved.
2. ==**Paste the UART functions**== `uart_init`, `send` and `send_text` from practical 11, and practical 2's `delay_ms`.
   → **You should see:** no error when saved.
3. ==**Add the ADC read function.**== ⭐
   ```c
   unsigned char read_adc(void)
   {
       unsigned char v;
       ADC_WR = 0;  ADC_WR = 1;     // low-to-high pulse on WR starts a conversion
       while (INTR == 1);           // wait: INTR goes low when done
       ADC_RD = 0;                  // enable the ADC's outputs
       v = P1;                      // read the result
       ADC_RD = 1;
       return v;
   }
   ```
   → **You should see:** no error when saved.
4. ==**Add the monitor-and-control loop**== and build (**F7**). ⭐
   ```c
   void main(void)
   {
       unsigned char t, fan = 0;               // fan state kept in a variable
       P1 = 0xFF;  INTR = 1;  ADC_RD = 1;  ADC_WR = 1;   // inputs and idle levels
       uart_init();
       while (1) {
           t = read_adc();                         // temperature in degrees C
           if (t >= 35)      fan = 1;              // too hot: fan on
           else if (t <= 33) fan = 0;              // cool enough: fan off
           FAN = fan;
           send_text("Temp: ");
           send(t / 10 + '0');  send(t % 10 + '0');
           send_text(" C  Fan ");
           send_text(fan ? "ON\r\n" : "OFF\r\n");
           delay_ms(2000);
       }
   }
   ```
   → **You should see:** `"tempctl" - 0 Error(s), 0 Warning(s).`
5. ==**Build the circuit in Proteus**== from the Diagram table. ⭐
   → **You should see:** sensor → ADC → Port 1; ADC control on P2.5–P2.7; fan driver on P2.0; terminal on P3.0/P3.1.
6. ==**Load tempctl.hex and run**==; set the LM35 to **30 °C** (click its arrows).
   → **You should see:** `Temp: 30 C  Fan OFF` on the terminal.
7. ==**Raise the LM35 to 36 °C, then lower it to 34 °C and 32 °C.**== ⭐
   → **You should see:** fan ON at 36, still ON at 34, OFF at 32.

## Verify it worked

- The terminal temperature matches the LM35 setting (±1 °C).
- The fan turns on at 35 °C or more and off only at 33 °C or less.

## Output

```output
Temp: 30 C  Fan OFF
Temp: 36 C  Fan ON
Temp: 34 C  Fan ON      <- between 33 and 35: keeps its last state (hysteresis)
Temp: 32 C  Fan OFF
```

<!-- For Prathamesh: verified with SDCC + s51 by driving Port 1 with 36, 34 and 32 and holding INTR (P2.7) low; the
     serial output (via s51 file I/O) was "Temp: 36 C  Fan ON", "Temp: 34 C  Fan ON", "Temp: 32 C  Fan OFF".
     The LM35 + ADC0804 analogue path is from the datasheets and was not simulated here: check it in Proteus in the
     first lab (ADC0804 clock and Vref/2). Add a Proteus screenshot, with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| Program stops at `while (INTR == 1);` | ADC has no clock (missing 10 kΩ / 150 pF), or CS not grounded | Add the RC clock; CS (pin 1) to ground |
| Reading is about double the temperature | Vref/2 left open, so full scale is 5 V | Give pin 9 exactly 1.28 V |
| Reading always 255 or 0 | Data pins reversed, or RD never pulled low | DB0 (pin 18) → P1.0; check `ADC_RD = 0;` |
| Fan never turns on | Fan driven straight from the pin, no transistor | Use BC547 (or a relay driver) with 1 kΩ base resistor |
| Fan flickers on and off near 35 °C | Single set point with no gap | Keep the 35 / 33 °C hysteresis |
| Terminal says OFF while the fan runs (real board) | Program read the FAN pin back; the transistor base holds it near 0.7 V | Keep the state in a variable (`fan`), as shown |
| Garbage on the terminal | Baud rate or crystal wrong | 9600 8N1, 11.0592 MHz |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), Proteus 8; AT89C51, LM35, ADC0804, BC547, DC fan motor, diode, resistors, 150 pF, Virtual Terminal.
- **Diagram:** the connection table (above).
- **Main steps:** Vref/2 = 1.28 V so 1 step = 10 mV = 1 °C; start conversion with a WR pulse; wait for INTR low; read P1 with RD low; fan on at ≥ 35 °C, off at ≤ 33 °C; send the reading over the UART.
- **Output:** the terminal lines for 30, 36, 34 and 32 °C.
- **Conclusion:** the system monitored temperature through the LM35 and ADC0804 and controlled the fan with hysteresis, reporting each reading to a terminal.

## Full configuration

> [!example]- Full program (reference)
> ```c
> #include <reg51.h>
>
> sbit ADC_RD = P2^5;
> sbit ADC_WR = P2^6;
> sbit INTR   = P2^7;
> sbit FAN    = P2^0;
>
> void uart_init(void) { TMOD = 0x20; TH1 = 0xFD; SCON = 0x50; TR1 = 1; }
> void send(unsigned char c) { SBUF = c; while (TI == 0); TI = 0; }
> void send_text(char *s) { while (*s) send(*s++); }
>
> void delay_ms(unsigned int ms)
> {
>     unsigned int i, j;
>     for (i = 0; i < ms; i++)
>         for (j = 0; j < 1275; j++);
> }
>
> unsigned char read_adc(void)
> {
>     unsigned char v;
>     ADC_WR = 0;  ADC_WR = 1;
>     while (INTR == 1);
>     ADC_RD = 0;  v = P1;  ADC_RD = 1;
>     return v;
> }
>
> void main(void)
> {
>     unsigned char t, fan = 0;
>     P1 = 0xFF;  INTR = 1;  ADC_RD = 1;  ADC_WR = 1;
>     uart_init();
>     while (1) {
>         t = read_adc();
>         if (t >= 35)      fan = 1;
>         else if (t <= 33) fan = 0;
>         FAN = fan;
>         send_text("Temp: ");
>         send(t / 10 + '0');  send(t % 10 + '0');
>         send_text(" C  Fan ");
>         send_text(fan ? "ON\r\n" : "OFF\r\n");
>         delay_ms(2000);
>     }
> }
> ```

## Why it works

==The LM35 turns temperature into a voltage, the ADC0804 turns the voltage into a number, and the 8051 compares it with set points to control the fan.==

- **Scaling:** LM35 = 10 mV/°C; ADC step = Vref ÷ 256 = 2.56 V ÷ 256 = 10 mV, so reading = °C (0–255 °C range, 1 °C resolution).
- **ADC handshake:** WR starts the conversion, INTR signals the end, RD puts the result on the data pins.
- **Hysteresis:** on at 35, off at 33; between them the fan keeps its state, so it does not switch rapidly at the threshold.
- **Driver:** the port cannot power a motor (and sources only about 60 µA); the external pull-up feeds the transistor's base, the transistor switches the fan current, and the diode absorbs the motor's back-EMF.

## Try it

Add an alarm LED on P2.1 that lights above **45 °C** and goes off below 43 °C.

> [!answer]- Answer
> `sbit ALARM = P2^1;` (active-low LED: 0 = on). In the loop: `if (t >= 45) ALARM = 0; else if (t <= 43) ALARM = 1;`. Write `ALARM = 1;` at start-up.

## Viva questions

1. **What is the output of an LM35?** 10 mV per °C, linear.
2. **Why is Vref/2 set to 1.28 V?** Full scale becomes 2.56 V, so one ADC step is 10 mV = 1 °C.
3. **What is the role of INTR in the ADC0804?** It goes low when a conversion is complete.
4. **How is a conversion started?** A low-to-high pulse on WR (with CS low).
5. **What is hysteresis and why is it used?** Different on and off thresholds, so the fan does not switch on and off rapidly near one set point.
6. **Why is a transistor used for the fan?** The port pin cannot supply the motor's current.
7. **What is the resolution of an 8-bit ADC with a 2.56 V full scale?** 2.56 V / 256 = 10 mV.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 13, "ADC0804 interfacing" and "LM35 temperature sensor" (verify).
- Texas Instruments, *LM35 Precision Centigrade Temperature Sensors* datasheet.
- Texas Instruments (National Semiconductor), *ADC0804 8-Bit µP Compatible A/D Converter* datasheet: pin functions, clock, Vref/2.
