---
id: dac-waveforms-practical
title: Triangular and Sine Waveforms Using a DAC and Lookup Tables
subject: embedded-systems
unit: 3
type: practical
practical: 14
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 13, generating a sine wave (verify)"
  - "Texas Instruments (National Semiconductor), DAC0808 datasheet"
---

## Aim

To generate triangular and sine waveforms with the 8051 and a DAC0808: the triangular wave by counting the DAC value up and down, and the sine wave by playing a lookup table of precalculated values.

<!-- Covers syllabus Unit 3 practicals 7 (triangular waveform using lookup tables and DAC) and 8 (sine waveform using lookup tables and DAC). -->

## Before the lab

- **Tools:** **Keil µVision 5** (C51), whose Logic Analyzer can draw P1 as a curve; **Proteus 8** for the DAC circuit and oscilloscope.
- **File:** the DAC0808 + 741 circuit from [[dac-square-wave-practical]] (Vout = 5 V × D / 256), with the oscilloscope.
- **Revise:** lookup tables in `code` memory from [[led-patterns-practical]] and [[8051-c-data-types]], and loops in [[8051-time-delay-programs]].
- **On paper first:** the sine table value for angle θ is D = 128 + 127 × sin θ. Work out D for 0°, 90°, 180° and 270° (128, 255, 128, 1).

## Diagram

| Angle θ | 0° | 30° | 60° | 90° | 120° | 150° | 180° | 210° | 240° | 270° | 300° | 330° |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| sin θ | 0 | 0.5 | 0.866 | 1 | 0.866 | 0.5 | 0 | −0.5 | −0.866 | −1 | −0.866 | −0.5 |
| D = 128 + 127 sin θ | 128 | 192 | 238 | 255 | 238 | 192 | 128 | 64 | 18 | 1 | 18 | 64 |

The program uses the same formula every 10° (36 values) for a smoother wave.

## Steps

1. ==**Create project `waves`**== (practical 1 Steps 1–5). Start `main.c` with `#include <reg51.h>`.
   → **You should see:** `main.c` in the project.
2. ==**Add the triangular wave function.**== ⭐
   ```c
   void triangle(void)                // one cycle: up 0 to 255, down 255 to 0
   {
       unsigned char d = 0;
       do { P1 = d; } while (++d != 255);   // ramp up
       do { P1 = d; } while (--d != 0);     // ramp down
   }
   ```
   → **You should see:** no error when saved.
3. ==**Add the sine table**== (below the `#include`) **and its function.** ⭐
   ```c
   // D = 128 + 127 sin(theta), theta = 0, 10, 20 ... 350 degrees
   unsigned char code sine[36] = {
       128, 150, 171, 192, 210, 225, 238, 247, 253, 255, 253, 247,
       238, 225, 210, 192, 171, 150, 128, 106,  85,  64,  46,  31,
        18,   9,   3,   1,   3,   9,  18,  31,  46,  64,  85, 106 };

   void sine_wave(void)               // one cycle from the table
   {
       unsigned char k;
       for (k = 0; k < 36; k++) P1 = sine[k];
   }
   ```
   → **You should see:** no error when saved.
4. ==**Add `main`**== to play 50 triangle cycles, then 200 sine cycles, forever; build (**F7**).
   ```c
   void main(void)
   {
       unsigned char n;
       while (1) {
           for (n = 0; n < 50;  n++) triangle();
           for (n = 0; n < 200; n++) sine_wave();
       }
   }
   ```
   → **You should see:** `"waves" - 0 Error(s), 0 Warning(s).`
5. ==**See the waves in Keil's Logic Analyzer.**== Ctrl+F5, **View → Analysis Windows → Logic Analyzer**, **Setup**, add `PORT1` (or `P1`), set **Display Type** to **Analog**, range 0x00–0xFF; F5, stop after a second. (Setup names vary slightly by Keil version.)
   → **You should see:** P1 drawn as a triangle, then as a sine curve: the numbers already have the wave's shape before any DAC. End with Ctrl+F5.
6. ==**Load waves.hex into the practical 13 circuit**== and run.
   → **You should see:** the oscilloscope trace start.
7. ==**Set the oscilloscope**== to about 1 V/div and 1–2 ms/div. ⭐
   → **You should see:** a triangle wave from 0 V to about 5 V, then a sine wave between about 0 V and 5 V, centred on 2.5 V; the two take turns.

## Verify it worked

- The triangle rises and falls in straight lines between about 0 V and 4.98 V.
- The sine wave is smooth and symmetric around 2.5 V (D = 128).

## Output

```output
Triangle:  P1 = 0, 1, 2 ... 254, 255, 254 ... 2, 1, 0, 1 ...   (510 steps per cycle)
           Vout rises 0 -> 4.98 V, falls 4.98 -> 0 V
Sine:      P1 = 128, 150, 171, 192 ... 255 ... 128 ... 1 ... 106, 128 ...   (36 steps per cycle)
           Vout = 5 x D / 256: 2.50 V -> 4.98 V -> 2.50 V -> 0.02 V -> 2.50 V
```

<!-- For Prathamesh: the sine table was generated with D = round(128 + 127 sin theta) and checked; the program
     was compiled with SDCC and the P1 sequence traced in s51 for the first values of each wave. Frequencies are
     not quoted, because they depend on the compiler's loop speed; read them from the oscilloscope. Add a
     Proteus oscilloscope screenshot of each wave, with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| Sawtooth instead of triangle (sharp drop) | Only the ramp-up loop written | Add the ramp-down loop |
| Flat line at the top of the triangle | Loop with `d <= 255` never ends (an `unsigned char` is always ≤ 255) | Use the `do … while (++d != 255)` form shown |
| Sine looks like steps | Timebase too fast, or too few table entries | 1–2 ms/div; use 36 or more entries |
| Sine is clipped or upside down | Wrong table values, or DAC data lines reversed | Check the table; P1.7 → A1 (MSB) |
| `error C249: 'DATA': SEGMENT TOO LARGE` | Table without `code` | `unsigned char code sine[36]` |
| No output at all | Circuit from practical 13 incomplete (VEE, op-amp supplies) | Re-check practical 13's table |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), Proteus 8; the DAC0808 + 741 circuit from practical 13, oscilloscope.
- **Diagram:** the 30° sine table (above).
- **Main steps:** triangle: write D = 0 → 255 → 0 to P1; sine: table D = 128 + 127 sin θ in `code` memory, played to P1 in order; repeat each cycle.
- **Output:** the P1 sequences and the two waveforms (sketch them).
- **Conclusion:** a triangular wave was generated by counting up and down, and a sine wave by a lookup table, both through the DAC0808.

## Full configuration

> [!example]- Full program (reference)
> ```c
> #include <reg51.h>
>
> unsigned char code sine[36] = {
>     128, 150, 171, 192, 210, 225, 238, 247, 253, 255, 253, 247,
>     238, 225, 210, 192, 171, 150, 128, 106,  85,  64,  46,  31,
>      18,   9,   3,   1,   3,   9,  18,  31,  46,  64,  85, 106 };
>
> void triangle(void)
> {
>     unsigned char d = 0;
>     do { P1 = d; } while (++d != 255);
>     do { P1 = d; } while (--d != 0);
> }
>
> void sine_wave(void)
> {
>     unsigned char k;
>     for (k = 0; k < 36; k++) P1 = sine[k];
> }
>
> void main(void)
> {
>     unsigned char n;
>     while (1) {
>         for (n = 0; n < 50;  n++) triangle();
>         for (n = 0; n < 200; n++) sine_wave();
>     }
> }
> ```

## Why it works

==A DAC turns a sequence of numbers into a voltage that follows them; the shape of the wave is the shape of the number sequence.== The triangle can be calculated; sin θ is too slow to calculate on an 8-bit CPU with no floating point, so its values are stored in advance.

| What you typed or saw | What it means |
|---|---|
| `++d != 255`, `--d != 0` | Count 0 → 255, then 255 → 0: 510 steps per triangle cycle. (`d <= 255` would loop forever: a `char` is always ≤ 255) |
| D = 128 + 127 sin θ | 128 is the middle (2.5 V); ±127 swings to 255 and 1, never below 0, which the DAC cannot give |
| 36 entries, 10° apart | One full cycle (360°); more entries = smoother but slower wave |
| `code sine[36]` | Table kept in flash, not in the 128-byte RAM |
| 50 triangles, 200 sines | Shows both waves in turn on the oscilloscope |
| 2.50 V → 4.98 V → 0.02 V | Sine peaks: 5 V × 128, 255 and 1 ÷ 256 |
| Logic Analyzer, Analog display | Keil draws a port's value over time as a curve: proof without any hardware |
| 1 V/div, 1–2 ms/div | Oscilloscope scale per grid square |

## Try it

Make a **sawtooth** wave (ramp up, then drop at once to 0).

> [!answer]- Answer
> `unsigned char d = 0; while (1) { P1 = d; d++; }`: d wraps from 255 to 0 by itself, giving the sudden drop.

## Viva questions

1. **What is a lookup table, and why is it used for the sine wave?** A table of precalculated values; the 8051 cannot calculate sin θ quickly.
2. **Why is 128 added in D = 128 + 127 sin θ?** To shift the wave up so the DAC never needs a negative value.
3. **Why does the triangle not need a table?** Its values rise and fall by 1, which is easy to calculate.
4. **How do more table entries affect the sine wave?** Smoother wave, but lower frequency (more steps per cycle).
5. **How can the frequency be increased?** Fewer table entries, or a faster crystal.
6. **Why is the table stored in `code` memory?** It is constant and would use too much of the 128-byte RAM.
7. **What is the peak-to-peak voltage of the sine wave here?** About 5 × (255 − 1) / 256 ≈ 4.96 V.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 13, "Generating a sine wave" with a DAC (verify).
- Texas Instruments (National Semiconductor), *DAC0808* datasheet.
