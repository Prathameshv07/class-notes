---
id: led-interfacing-practical
title: Interfacing LEDs with the 8051
subject: embedded-systems
unit: 2
type: practical
practical: 7
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 4 and Ch. 7 (verify)"
  - "Microchip (Atmel), AT89C51 datasheet, DC characteristics (port current limits)"
---

## Aim

To interface LEDs with the 8051 microcontroller: calculate the series resistor, wire the LEDs active-low, keep one LED on as a power indicator and blink another LED once per second using single-bit control.

## Before the lab

- **Tools:** **Keil µVision 5** (C51) for the program and its Port window; **Proteus 8** for the LEDs (AT89C51, LED-RED, LED-GREEN, RES).
- **Revise:** Ohm's law (V = I × R), [[8051-pins-and-ports]] (sink and source current), `sbit` from [[8051-io-programming]], and [[sensors-and-actuators]] (an LED is an actuator).
- **On paper first, the series resistor:** a red LED drops about 2 V; for about 10 mA from 5 V,

  $$R = \frac{V_{CC} - V_{LED}}{I_{LED}} = \frac{5 - 2}{0.010} = 300\ \Omega$$

  The next standard value is **330 Ω**, giving (5 − 2) / 330 ≈ **9 mA**.

## Diagram

| Part | Connection |
|---|---|
| Red LED + 330 Ω | +5 V → resistor → LED → **P1.0** (blinking LED) |
| Green LED + 330 Ω | +5 V → resistor → LED → **P1.7** (power indicator) |
| AT89C51 | EA (pin 31) to +5 V |

| | Active-low (current sink) | Active-high (current source) |
|---|---|---|
| Wiring | +5 V → resistor → LED → pin | Pin → resistor → LED → ground |
| LED on when pin is | 0 | 1 |
| Good on the 8051? | Yes: a pin sinks up to 10 mA | No: a pin sources only about 60 µA |

## Steps

1. ==**Build the LED program**== in project `led` (practical 1 Steps 1–5), **F7**. ⭐
   ```c
   #include <reg51.h>

   sbit LED = P1^0;                  // blinking red LED
   sbit PWR = P1^7;                  // green "power on" LED

   void delay_ms(unsigned int ms)    // about 1 ms per count in Keil (practical 3)
   {
       unsigned int i, j;
       for (i = 0; i < ms; i++)
           for (j = 0; j < 1275; j++);
   }

   void main(void)
   {
       PWR = 0;                      // green LED on, stays on (active-low)
       while (1) {
           LED = 0;  delay_ms(500);  // red on
           LED = 1;  delay_ms(500);  // red off
       }
   }
   ```
   → **You should see:** `"led" - 0 Error(s), 0 Warning(s).` and `led.hex`.
2. ==**Pick the parts**== in Proteus (**P**): `AT89C51`, `LED-RED`, `LED-GREEN`, `RES`; place one 8051, two LEDs, two resistors.
   → **You should see:** five parts on the sheet.
3. ==**Set both resistors to 330 Ω.**== ⭐
   → **You should see:** "330" under each resistor.
4. ==**Wire both LEDs active-low**==: +5 V → resistor → red LED → P1.0; +5 V → resistor → green LED → P1.7. ⭐
   → **You should see:** each LED's bar (cathode) side facing the 8051 pin.
5. ==**Load led.hex and run**== (Program File, 11.0592 MHz, **Run**).
   → **You should see:** the green LED on all the time, the red LED blinking.
6. ==**Watch the pin-state square**== beside P1.0.
   → **You should see:** it turn red (high: LED off) and blue (low: LED on) in turn.
7. ==**Link Keil's tick boxes to the LEDs.**== Keep Proteus running. In Keil: Ctrl+F5, **Peripherals → I/O-Ports → Port 1**, F5. Place the Keil Port 1 window beside the Proteus LEDs. ⭐
   → **You should see:** the **P1.7** box always **empty** while the green LED is **on**, and the **P1.0** box switching between empty and ticked like the red LED blinks (the two simulators run separately, so not in step). **Empty box = 0 = LED on; ticked = 1 = LED off** (active-low).

## Verify it worked

- Green LED stays on; red LED blinks about once a second.
- P1 alternates between 0x7E and 0x7F.

## Output

```output
P1 = 0x7E  ->  green LED (P1.7) ON, red LED (P1.0) ON
P1 = 0x7F  ->  green LED (P1.7) ON, red LED (P1.0) OFF
... repeats: red LED blinks (on half the time), green LED stays on
```

<!-- For Prathamesh: the P1 sequence 7E/7F was verified with SDCC + s51. The blink period depends on the
     delay loop, which is about 1 s in Keil (500 ms on + 500 ms off) but much longer with SDCC;
     practical 10 uses this difference as its lesson. Add a Proteus screenshot, with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| An LED never lights | LED the wrong way round | Cathode (bar) to the pin |
| LED very dim or off | Resistor still at the default 10k | Set 330 Ω |
| `LED = 0` turns the LED **off** | LED wired active-high | Wire +5 V → resistor → LED → pin |
| `error C202: 'P1': undefined identifier` at the `sbit` line | `#include <reg51.h>` missing above it | Put the include first |
| Red LED seems always on, or blinks very slowly | Simulation not in real time, or wrong delay count | Check for the CPU-load message; measure `delay_ms` as in practical 3 |
| A real LED or pin gets hot | No resistor, or too small | Always use 330 Ω or more |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), Proteus 8; AT89C51, red and green LEDs, 2 × 330 Ω.
- **Diagram:** the connection table and the active-low/active-high table (above), and the resistor calculation (300 Ω → 330 Ω).
- **Main steps:** calculate R; wire LEDs active-low on P1.0 and P1.7; `sbit` for each LED; `PWR = 0` once; toggle `LED` every 500 ms.
- **Output:** P1 = 7E / 7F; green steady, red blinking.
- **Conclusion:** LEDs were interfaced active-low with calculated series resistors and controlled one bit at a time.

## Why it works

==On the 8051, LEDs are wired active-low because a pin sinks far more current than it sources.== A lit LED has almost no resistance, so the series resistor sets the current.

| What you typed or saw | What it means |
|---|---|
| 2 V, 10 mA, 300 Ω → 330 Ω | LED voltage drop (red; about 3 V for blue or white), target current, calculated and nearest standard resistor |
| 9 mA | (5 − 2) ÷ 330 with the standard resistor |
| `sbit LED = P1^0;`, `PWR = P1^7;` | Names for the two pins; writing one changes only that pin |
| `PWR = 0;` once | Green LED on for good (0 = on, active-low) |
| `LED = 0` / `LED = 1`, `delay_ms(500)` | Red on / off, each for about half a second: one blink per second |
| P1 = 0x7E / 0x7F | 0111 1110 (P1.7 and P1.0 low: both on) / 0111 1111 (only P1.7 low: red off) |
| Pin-state square: red / blue | Proteus shows high (1) in red and low (0) in blue |
| Keil box empty / ticked | 0 / 1 on that pin: empty = LED on here |
| 10 mA, 15 mA, 71 mA | AT89C51 sink limits per pin, per port (P1–P3), total; two LEDs (18 mA) slightly exceed one port: use 470 Ω on a real board |

## Try it

Add a third LED on P1.3 that blinks **twice as fast** as the red one.

> [!answer]- Answer
> `sbit FAST = P1^3;` Split each 500 ms delay into two 250 ms delays and toggle `FAST = ~FAST;` after each.

## Viva questions

1. **Why a resistor in series with an LED?** To limit the current and protect the LED and the pin.
2. **Resistor for a red LED (2 V) at 10 mA from 5 V?** (5 − 2) / 0.01 = 300 Ω; use 330 Ω.
3. **What is active-low connection?** LED between +5 V and the pin; it lights when the pin is 0.
4. **Why active-low on the 8051?** Pins sink current well but source very little.
5. **Maximum current per pin and per port (AT89C51)?** 10 mA per pin; 15 mA per port (P1–P3), 26 mA for P0.
6. **Why does a blue LED need a different resistor?** Its forward voltage is higher (about 3 V).
7. **What if an LED has no resistor?** Excess current flows; the LED or the pin can be damaged.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 4 (I/O ports) and Ch. 7 (bit-wise I/O in C) (verify).
- Microchip (Atmel), *AT89C51* datasheet, DC characteristics: IOL limits per pin and per port, IOH of ports 1–3.
