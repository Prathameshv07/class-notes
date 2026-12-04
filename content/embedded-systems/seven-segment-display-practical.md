---
id: seven-segment-display-practical
title: Seven-Segment Display Interfacing and a 0–99 Counter
subject: embedded-systems
unit: 3
type: practical
practical: 12
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 12 (verify)"
  - "Ajay V. Deshmukh, Microcontrollers: Theory and Applications, Tata McGraw Hill, seven-segment interfacing (verify)"
---

## Aim

To interface common-anode seven-segment displays with the 8051, display the digits 0–9 using a lookup table of segment codes, and generate a counting sequence from 00 to 99 on two displays.

<!-- Covers syllabus Unit 3 practicals 3 (interface a seven-segment display) and 4 (counting 0 to 99). -->

## Before the lab

- **Software:** Keil µVision 5 (C51) and Proteus 8 (parts **7SEG-COM-ANODE**, AT89C51).
- **Revise:** active-low outputs from [[led-interfacing-practical]] and lookup tables (`code`) from [[led-patterns-practical]].
- **On paper first:** for a common-anode display a segment lights on **0**. Work out the code for "2": segments a, b, d, e, g on → bits g f e d c b a = 0 1 0 0 1 0 0 → with dp off, **A4H**.

## Diagram

| Port bit | P2.7 | P2.6 | P2.5 | P2.4 | P2.3 | P2.2 | P2.1 | P2.0 |
|---|---|---|---|---|---|---|---|---|
| Segment | dp | g | f | e | d | c | b | a |

| Digit | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| Code (common anode) | C0 | F9 | A4 | B0 | 99 | 92 | 82 | F8 | 80 | 90 |

Units display on **Port 2**, tens display on **Port 1** (same bit order); both common anodes to +5 V. On a real board add 330 Ω in series with every segment.

## Steps

1. ==**Create project `seg99`**== (practical 1 Steps 1–3) and start `main.c` with the segment table. ⭐
   ```c
   #include <reg51.h>

   // common anode: 0 = segment ON; bit order dp g f e d c b a
   unsigned char code seg[10] = {0xC0, 0xF9, 0xA4, 0xB0, 0x99,
                                 0x92, 0x82, 0xF8, 0x80, 0x90};
   ```
   → **You should see:** no error when saved.
2. ==**Add practical 2's `delay_ms`**== below the table.
   → **You should see:** no error when saved.
3. ==**Add the 00–99 counter**== and build (**F7**). ⭐
   ```c
   void main(void)
   {
       unsigned char count = 0;
       while (1) {
           P1 = seg[count / 10];      // tens digit
           P2 = seg[count % 10];      // units digit
           delay_ms(500);
           count++;
           if (count == 100) count = 0;
       }
   }
   ```
   → **You should see:** `"seg99" - 0 Error(s), 0 Warning(s).`
4. ==**Check in the Keil simulator**==: Ctrl+F5, open Port 1 and Port 2, F5.
   → **You should see:** P1 = C0 with P2 going C0, F9, A4 …; after P2 = 90, P1 becomes F9. End with Ctrl+F5.
5. ==**Place two 7SEG-COM-ANODE displays**== in Proteus next to the AT89C51 (tens on the left).
   → **You should see:** two displays with pins A–G, DP and a common pin.
6. ==**Wire the segments**==: units A–G, DP to P2.0–P2.7; tens A–G, DP to P1.0–P1.7; both common pins to a POWER terminal (+5 V). ⭐
   → **You should see:** 16 segment wires and two common wires to +5 V.
7. ==**Load seg99.hex and run.**== ⭐
   → **You should see:** 00, 01, 02 … 09, 10, 11 … 99, then 00 again.

## Verify it worked

- Each digit shows the correct shape (check 1, 4 and 7, the most commonly wrong).
- After 09 the display shows 10, and after 99 it shows 00.

## Output

```output
count   P1 (tens)   P2 (units)   Display
00      C0          C0           0 0
01      C0          F9           0 1
02      C0          A4           0 2
09      C0          90           0 9
10      F9          C0           1 0
11      F9          F9           1 1
99      90          90           9 9   -> then back to 00
```

<!-- For Prathamesh: the P1/P2 code sequence was verified with SDCC + s51 (00 to 12 traced, with a short delay);
     the 99 -> 00 wrap follows from the if statement. Add a Proteus screenshot showing e.g. "47", with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| All segments dark | Common pin to ground instead of +5 V | Common anode goes to **+5 V** |
| Shows the "negative" of each digit | Common-cathode display used with common-anode codes | Use 7SEG-COM-ANODE, or invert the codes (`~seg[n]`) |
| Digits look scrambled | Segment wires in the wrong order | P2.0 → A, P2.1 → B … P2.6 → G, P2.7 → DP |
| Tens and units swapped | Ports swapped | P1 = tens, P2 = units, or swap the two lines |
| Counts past 99 to strange shapes | `if (count == 100) count = 0;` missing | Reset the counter at 100 |
| `error C249: 'DATA': SEGMENT TOO LARGE` in bigger programs | Table without `code` | `unsigned char code seg[10]` |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), Proteus 8; AT89C51, two common-anode seven-segment displays (16 × 330 Ω on hardware).
- **Diagram:** the segment-bit table and the digit-code table (above).
- **Main steps:** store segment codes in a `code` table; tens = `count / 10`, units = `count % 10`; write `seg[...]` to P1 and P2; 500 ms delay; reset at 100.
- **Output:** the count/P1/P2 table.
- **Conclusion:** two common-anode seven-segment displays were interfaced and showed a 00–99 count using a lookup table of segment codes.

## Full configuration

> [!example]- Full program (reference)
> ```c
> #include <reg51.h>
>
> unsigned char code seg[10] = {0xC0, 0xF9, 0xA4, 0xB0, 0x99,
>                               0x92, 0x82, 0xF8, 0x80, 0x90};
>
> void delay_ms(unsigned int ms)
> {
>     unsigned int i, j;
>     for (i = 0; i < ms; i++)
>         for (j = 0; j < 1275; j++);
> }
>
> void main(void)
> {
>     unsigned char count = 0;
>     while (1) {
>         P1 = seg[count / 10];
>         P2 = seg[count % 10];
>         delay_ms(500);
>         count++;
>         if (count == 100) count = 0;
>     }
> }
> ```

## Why it works

==A seven-segment display is eight LEDs (a–g and dp) in one package; a lookup table turns each digit into the byte that lights the right segments.==

- **Common anode:** all anodes join to +5 V; a port bit of 0 sinks current and lights that segment, matching the 8051's strong sink.
- `count / 10` gives the tens digit, `count % 10` the units: 47 → 4 and 7.
- Two ports drive two displays directly (static drive). For four or more digits, displays share the segment lines and are switched on one at a time very fast (**multiplexing**), saving pins.

## Try it

Make the counter count **down** from 99 to 00 and repeat.

> [!answer]- Answer
> Start with `count = 99;`, use `if (count == 0) count = 99; else count--;` after the delay. The table and wiring stay the same.

## Viva questions

1. **What is a seven-segment display?** Seven LED segments (a–g), plus a decimal point, arranged to show digits.
2. **Common anode versus common cathode?** Common anode: anodes to +5 V, segment on with 0. Common cathode: cathodes to ground, segment on with 1.
3. **Segment code for 0 on a common-anode display?** C0H (all segments on except g and dp).
4. **Why is a lookup table used?** Segment patterns cannot be calculated from the digit; a table maps each digit to its code.
5. **How are the tens and units digits found?** `count / 10` and `count % 10`.
6. **What is multiplexing?** Sharing segment lines between displays and enabling one display at a time quickly, so all appear lit.
7. **Why a resistor for each segment?** Each segment is an LED and needs its current limited.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 12 (interfacing displays) (verify).
- Ajay V. Deshmukh, *Microcontrollers: Theory and Applications*, Tata McGraw Hill, seven-segment display interfacing (verify).
