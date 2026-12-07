---
id: led-binary-counter-practical
title: 8-Bit Binary Counter on LEDs
subject: embedded-systems
unit: 2
type: practical
practical: 8
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 7 (verify)"
---

## Aim

To simulate an 8-bit binary up-counter (0 to 255) using eight LEDs on Port 1 of the 8051, displaying each count in binary for half a second.

## Before the lab

- **Tools:** **Keil µVision 5** (C51) to build and check P1 in the Port window; **Proteus 8** for the eight LEDs.
- **File:** the eight-LED active-low circuit from [[8051-reprogrammable-system-practical]], with **P1.7 on the left** and P1.0 on the right. On a real board use a driver chip or 2.2 kΩ resistors, as up to eight LEDs are lit together.
- **Revise:** binary place values in [[number-systems]] and [[binary-octal-hex-conversion]], the `unsigned char` range in [[8051-c-data-types]], and `~` for active-low LEDs from [[led-interfacing-practical]].

## Diagram

| LED | P1.7 | P1.6 | P1.5 | P1.4 | P1.3 | P1.2 | P1.1 | P1.0 |
|---|---|---|---|---|---|---|---|---|
| Place value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

Each LED is one bit; +5 V → 330 Ω → LED → pin (active-low).

## Steps

1. ==**Build the counter program**== in project `counter` (practical 1 Steps 1–5), **F7**. ⭐
   ```c
   #include <reg51.h>

   void delay_ms(unsigned int ms)    // about 1 ms per count in Keil (practical 3)
   {
       unsigned int i, j;
       for (i = 0; i < ms; i++)
           for (j = 0; j < 1275; j++);
   }

   void main(void)
   {
       unsigned char count = 0;      // 8-bit: 0 to 255
       while (1) {
           P1 = ~count;              // invert: active-low LEDs show 1-bits as ON
           delay_ms(500);
           count++;                  // after 255, wraps round to 0
       }
   }
   ```
   → **You should see:** `"counter" - 0 Error(s), 0 Warning(s).`
2. ==**Check it in the Keil simulator.**== Ctrl+F5, **Peripherals → I/O-Ports → Port 1**, F5.
   → **You should see:** P1 going FF, FE, FD, FC … End with Ctrl+F5.
3. ==**Order the LEDs like a binary number**== in Proteus: P1.7 left, P1.0 right. ⭐
   → **You should see:** the most significant LED on the left.
4. ==**Load counter.hex**== into the AT89C51 and run.
   → **You should see:** P1.0 change every step, P1.1 every two steps, and so on.
5. ==**Watch the wrap-round**== after all eight LEDs are on. ⭐
   → **You should see:** all LEDs go off: 255 wraps to 0 (about 2 minutes 8 seconds per full count).

## Verify it worked

- At any moment, the lit LEDs' place values add up to the count (e.g. P1.3, P1.1, P1.0 → 8 + 2 + 1 = 11).
- After 255 the display restarts at 0.

## Output

```output
count   binary      P1 (= ~count)   LEDs ON (P1.7 ... P1.0)
0       0000 0000   0xFF            . . . . . . . .
1       0000 0001   0xFE            . . . . . . . ●
2       0000 0010   0xFD            . . . . . . ● .
3       0000 0011   0xFC            . . . . . . ● ●
4       0000 0100   0xFB            . . . . . ● . .
...
255     1111 1111   0x00            ● ● ● ● ● ● ● ●
0       0000 0000   0xFF            . . . . . . . .    (wraps round and starts again)
```

<!-- For Prathamesh: P1 = FF, FE, FD, FC, FB verified with SDCC + s51, and the 255 -> 0 wrap verified
     separately. A full cycle takes 256 x 0.5 s = 128 s in Keil (about 2 minutes). Add a Proteus screenshot. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| 1-bits shown as **off** | `~` missing | `P1 = ~count;` |
| Count reads backwards | P1.0 placed on the left | Put P1.7 leftmost |
| LEDs never change | `count` declared **inside** `while (1)`, reset every pass | Declare it before the loop |
| Counting too fast to follow | Delay too short or missing | Keep `delay_ms(500);` in the loop |
| Counter stops at 255 | An `if (count < 255)` was added | Let `unsigned char` wrap by itself |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), Proteus 8; AT89C51, 8 LEDs, 8 × 330 Ω.
- **Diagram:** the place-value table (above).
- **Main steps:** 8-bit `count`; output `P1 = ~count;`; 500 ms delay; `count++` wraps 255 → 0; LEDs ordered P1.7 to P1.0.
- **Output:** the count/binary/P1 table.
- **Conclusion:** eight LEDs displayed an 8-bit binary up-count from 0 to 255, restarting automatically by overflow.

## Why it works

==An `unsigned char` holds 0 to 255, exactly what 8 LEDs can show, and wraps to 0 after 255.== Each bit changes at half the speed of the bit to its right.

| What you typed or saw | What it means |
|---|---|
| Place values 128 … 1 | Bit 7 is worth 128, bit 0 is worth 1; the lit LEDs add up to the count |
| `P1 = ~count;` | Inverts every bit, because the LEDs light on 0 |
| P1 = FF, FE, FD, FC … | ~0, ~1, ~2, ~3: the count with 0s and 1s swapped |
| Keil Port window | Ticked boxes = 1 = LED off here; the **empty** boxes show the count in binary |
| `count++` after 255 | 1111 1111 + 1 overflows to 0000 0000, so no `if` is needed |
| `delay_ms(500)` | Half a second per count; 256 counts × 0.5 s = 128 s for a full cycle |

## Try it

Make a **down-counter** from 255 to 0. Which lines change?

> [!answer]- Answer
> `unsigned char count = 255;` and `count--;`. After 0 it wraps to 255.

## Viva questions

1. **Why `unsigned char` for the counter?** It holds 0–255, matching 8 LEDs, and wraps to 0 after 255.
2. **Why write `~count`?** The LEDs are active-low, so a 1 must become 0 to light.
3. **Place value of the LED on P1.5?** 32.
4. **What happens after 255?** It overflows to 0.
5. **Which LED blinks fastest?** P1.0, the least significant bit.
6. **Count on 4 LEDs only?** `P1 = ~(count & 0x0F);` gives 0–15.
7. **Decimal value when only P1.7 and P1.0 are on?** 128 + 1 = 129.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 7 (I/O and logic operations in 8051 C) (verify).
