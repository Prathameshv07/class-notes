---
id: dac-square-wave-practical
title: Interfacing a DAC0808 with the 8051 and Generating a Square Wave
subject: embedded-systems
unit: 3
type: practical
practical: 13
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 13, DAC interfacing (verify)"
  - "Texas Instruments (National Semiconductor), DAC0808 8-bit D/A converter datasheet"
---

## Aim

To interface a DAC0808 digital-to-analog converter with Port 1 of the 8051, convert digital values to analog voltages, and generate a square wave by writing alternately 00H and FFH to the DAC.

<!-- Covers syllabus Unit 3 practicals 5 (interface a D/A converter) and 6 (square wave using a DAC). -->

## Before the lab

- **Tools:** **Keil µVision 5** (C51) to build and check P1 in the Port window; **Proteus 8** for the analog part: AT89C51, **DAC0808**, **741** op-amp, RES, CAP, POWER terminals, the **Oscilloscope** instrument and a DC voltmeter.
- **Revise:** [[sensors-and-actuators]] (analog versus digital), byte I/O from [[8051-io-programming]], and binary place values from [[number-systems]] (D = 0–255).
- **On paper first:** with a 5 V reference and equal resistors, Vout = 5 V × (D ÷ 256). Work out Vout for D = 0, 64, 128 and 255.

## Diagram

| DAC0808 pin | Connection |
|---|---|
| 5–12 (A1–A8) | **A1 = MSB** ← P1.7, A2 ← P1.6 … A8 (LSB) ← P1.0 |
| 13 (VCC) | +5 V |
| 3 (VEE) | −12 V |
| 14 (Vref+) | +5 V through 5 kΩ (sets Iref = 1 mA) |
| 15 (Vref−) | Ground through 5 kΩ |
| 16 (Comp) | 0.1 µF capacitor to VEE |
| 4 (Iout) | 741 inverting input (pin 2); 5 kΩ feedback from 741 output (pin 6) to pin 2 |
| 2 (GND) | Ground; 741 pin 3 also to ground; 741 supplies +12 V (pin 7), −12 V (pin 4) |

The 741 converts the DAC's output current into a voltage: **Vout = 5 V × D / 256** (0 V to 4.98 V). Pin numbers are from the DAC0808 datasheet: check them against your Proteus part.

## Steps

1. ==**Build the DAC test program**== in project `dac` (practical 1 Steps 1–5); **F7**. ⭐
   ```c
   #include <reg51.h>

   void delay_ms(unsigned int ms)      // practical 2
   {
       unsigned int i, j;
       for (i = 0; i < ms; i++)
           for (j = 0; j < 1275; j++);
   }

   void main(void)
   {
       P1 = 0x80;                      // test value: half scale
       delay_ms(1000);
       while (1) {
           P1 = 0xFF;  delay_ms(5);    // high level
           P1 = 0x00;  delay_ms(5);    // low level
       }
   }
   ```
   → **You should see:** `"dac" - 0 Error(s), 0 Warning(s).`
2. ==**Check the digital side in Keil.**== Ctrl+F5, **Peripherals → I/O-Ports → Port 1**, F5.
   → **You should see:** P1 = **0x80** first (only the P1.7 box ticked), then all boxes switching between ticked (0xFF) and empty (0x00). These are the numbers the DAC will turn into voltages. End with Ctrl+F5.
3. ==**Place the parts**== in Proteus: AT89C51, DAC0808, 741, four 5 kΩ resistors (3 used, 1 spare), one 0.1 µF capacitor.
   → **You should see:** the parts on the sheet.
4. ==**Wire the data lines with A1 as the MSB**==: P1.7 → A1 … P1.0 → A8. ⭐
   → **You should see:** eight wires, crossed in order (P1.7 at the top goes to A1).
5. ==**Wire supplies, reference and op-amp**== as in the Diagram table (POWER terminals set to +5V, +12V, −12V).
   → **You should see:** Iout going into the 741's inverting input, 5 kΩ feedback.
6. ==**Add a DC voltmeter and the oscilloscope**== on the 741 output (channel A).
   → **You should see:** both instruments connected to pin 6 of the 741.
7. ==**Load dac.hex and run.**== Read the voltmeter in the first second. ⭐
   → **You should see:** about **2.5 V** (D = 80H = 128), then the meter jumping between 0 V and 5 V.
8. ==**Read the square wave**== on the oscilloscope (set about 2 V/div, 5 ms/div). ⭐
   → **You should see:** a square wave from 0 V to about 5 V, roughly 10 ms per cycle.

## Verify it worked

- D = 80H gives about 2.5 V: the DAC and op-amp are wired correctly.
- The oscilloscope shows a square wave with levels near 0 V and 4.98 V.

## Output

```output
D (hex)  D (dec)   Vout = 5 V x D / 256
00       0         0.00 V
40       64        1.25 V
80       128       2.50 V
FF       255       4.98 V

Square wave on the 741 output: 0 V <-> 4.98 V, about 5 ms high and 5 ms low (period about 10 ms, about 100 Hz)
```

<!-- For Prathamesh: the voltages are calculated from the DAC0808 transfer function with Iref = 1 mA and
     Rf = 5 kOhm; the program logic (P1 = 80, then FF/00 alternating) was checked with SDCC + s51. The period
     depends on the Keil delay loop (about 1 ms per count), so read it from the oscilloscope. Proteus pin labels
     for DAC0808 and 741 should be checked in the first lab. Add an oscilloscope screenshot, with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| Output is always 0 V | VEE (−12 V) missing, or 741 supplies missing | Connect −12 V to DAC pin 3 and 741 pin 4, +12 V to 741 pin 7 |
| 80H does not give half scale; levels look random | Data lines reversed (P1.0 to A1) | A1 is the **MSB**: P1.7 → A1 |
| Output is negative | Op-amp inputs swapped, or reference on the wrong pin | Iout to the inverting input (pin 2); +5 V via 5 kΩ to Vref+ (pin 14) |
| Wave is a slow ramp, not square | Oscilloscope timebase far too slow or fast | Set about 5 ms/div |
| Oscillation or noise on the output | Compensation capacitor missing | 0.1 µF from pin 16 to VEE |
| Proteus says a part has no model | A non-simulating part was picked | Use the parts named DAC0808 and 741 from the library |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), Proteus 8; AT89C51, DAC0808, 741 op-amp, 3 × 5 kΩ, 0.1 µF, ±12 V and +5 V supplies, oscilloscope.
- **Diagram:** the DAC0808 connection table (above).
- **Main steps:** P1.7 → A1 (MSB) … P1.0 → A8; Iref = 5 V / 5 kΩ = 1 mA; op-amp converts current to voltage; write 80H and check 2.5 V; alternate FFH and 00H with a delay.
- **Output:** the D/Vout table and the square wave.
- **Conclusion:** the DAC0808 converted 8-bit values from Port 1 into voltages (Vout = 5 V × D/256), and alternating FFH and 00H produced a square wave.

## Why it works

==A DAC converts a binary number into a proportional analog output.== The DAC0808 gives a current Io = Iref × D / 256; the 741 turns it into a voltage. A square wave needs only two values, held for equal times.

| What you typed or saw | What it means |
|---|---|
| D (0–255) on P1 | The 8-bit number the DAC converts; P1.7 → A1 because **A1 is the MSB** |
| +5 V through 5 kΩ to Vref+ | Iref = 5 V ÷ 5 kΩ = 1 mA, the full-scale current |
| 5 kΩ feedback on the 741 | Vout = Io × 5 kΩ = 5 V × D / 256 |
| −12 V (VEE), ±12 V for the 741 | Negative supply the DAC and op-amp need to work |
| 0.1 µF on pin 16 | Compensation: keeps the DAC's reference amplifier stable |
| 0x80 → 2.50 V | 128 / 256 × 5 V: a quick check that wiring and scaling are right |
| 0xFF → 4.98 V | 255 / 256 × 5 V (the DAC never quite reaches 5 V) |
| 19.5 mV | One step: 5 V ÷ 256 (8-bit resolution) |
| `delay_ms(5)` twice | About 5 ms high + 5 ms low = 10 ms period ≈ 100 Hz |
| 2 V/div, 5 ms/div | Oscilloscope scale: each grid square is 2 V tall and 5 ms wide |

## Try it

Make a square wave with a **25 % duty cycle** (high for one quarter of the period).

> [!answer]- Answer
> `P1 = 0xFF; delay_ms(2); P1 = 0x00; delay_ms(6);`: high 2 parts, low 6 parts of every 8.

## Viva questions

1. **What is a DAC?** A device that converts a digital number into a proportional analog voltage or current.
2. **What is the resolution of an 8-bit DAC with a 5 V full scale?** 5 V / 256 ≈ 19.5 mV.
3. **Why is an op-amp used with the DAC0808?** The DAC0808 gives a current; the op-amp converts it to a voltage.
4. **Which DAC0808 input is the MSB?** A1.
5. **Vout for D = 80H with a 5 V reference?** 5 × 128 / 256 = 2.5 V.
6. **How do you change the frequency of the square wave?** Change the delay between the two values.
7. **Give two applications of DACs.** Waveform generators and audio output; also motor speed control.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 13, "DAC interfacing" (DAC0808 with an op-amp) (verify).
- Texas Instruments (National Semiconductor), *DAC0808 8-Bit D/A Converter* datasheet: pin functions, typical application.
