---
id: led-patterns-practical
title: Sequential, Alternate and Table-Driven LED Patterns
subject: embedded-systems
unit: 2
type: practical
practical: 9
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 7 (verify)"
  - "Arm Keil, C51 User's Guide: the code memory type (verify)"
---

## Aim

To generate sequential and alternate LED patterns using the 8051's I/O ports, and to design an LED control application that plays a pattern stored in a lookup table, as a decorative light controller.

<!-- Covers syllabus Unit 2 practicals 3 (sequential patterns), 4 (alternate blinking) and 7 (LED control applications). -->

## Before the lab

- **Tools:** **Keil µVision 5** (C51) to build and check the P1 sequence in the Port window; **Proteus 8** to see the patterns.
- **File:** the eight-LED circuit from [[led-binary-counter-practical]] (active-low, P1.7 on the left).
- **Revise:** the bit operators in [[8051-logic-operations]] (`<<`, `|`, `~`), lookup tables in [[8051-c-data-types]] (`code`), and the super loop in [[embedded-program-structure]].
- **On paper first:** 0x55 and 0xAA in binary, and which LEDs each lights.

## Steps

1. ==**Create project `patterns`**== (practical 1 Steps 1–5). Start `main.c` with `#include <reg51.h>` and practical 2's `delay_ms`.
   → **You should see:** `main.c` under Source Group 1.
2. ==**Pattern 1, alternate:**== add this function below `delay_ms`. ⭐
   ```c
   void alternate(void)               // odd and even LEDs take turns
   {
       unsigned char k;
       for (k = 0; k < 4; k++) {
           P1 = 0x55;  delay_ms(300); // P1.7, P1.5, P1.3, P1.1 ON (active-low)
           P1 = 0xAA;  delay_ms(300); // P1.6, P1.4, P1.2, P1.0 ON
       }
   }
   ```
   → **You should see:** no error when saved.
3. ==**Pattern 2, fill up:**== add the shifting function. ⭐
   ```c
   void fill_up(void)                 // LEDs fill one by one from the right
   {
       unsigned char led = 0x00, k;
       for (k = 0; k < 8; k++) {
           led = (led << 1) | 0x01;   // shift left, add a 1 on the right
           P1 = ~led;                 // invert for active-low
           delay_ms(300);
       }
   }
   ```
   → **You should see:** no error when saved.
4. ==**Pattern 3, lookup table:**== put the table just below the `#include`, and the function below `fill_up`. ⭐
   ```c
   unsigned char code meet[6] = {0x81, 0x42, 0x24, 0x18, 0x24, 0x42};  // 1 = ON

   void meet_in_middle(void)
   {
       unsigned char k;
       for (k = 0; k < 6; k++) { P1 = ~meet[k];  delay_ms(300); }
   }
   ```
   → **You should see:** no error when saved.
5. ==**The super loop:**== add `main` at the end and press **F7**.
   ```c
   void main(void)
   {
       while (1) { alternate(); fill_up(); meet_in_middle(); }
   }
   ```
   → **You should see:** `"patterns" - 0 Error(s), 0 Warning(s).`
6. ==**Check in the Keil simulator**==: Ctrl+F5, **Peripherals → I/O-Ports → Port 1**, F5.
   → **You should see:** 55 and AA four times, then FE, FC, F8 … 00. End with Ctrl+F5.
7. ==**Load patterns.hex**== in Proteus and run.
   → **You should see:** odd/even LEDs alternating, then filling from the right, then two lights meeting in the middle; then it repeats.

## Verify it worked

- The Port 1 values match the Output below, in order.
- In Proteus all three patterns play and repeat.

## Output

```output
Pattern 1 (alternate):   P1 = 55, AA, 55, AA, 55, AA, 55, AA
                          ●.●.●.●.  then  .●.●.●.●  (four times)
Pattern 2 (fill up):     P1 = FE, FC, F8, F0, E0, C0, 80, 00
                          .......●  ......●●  ...  ●●●●●●●●
Pattern 3 (meet):        P1 = 7E, BD, DB, E7, DB, BD
                          ●......●  .●....●.  ..●..●..  ...●●...  ..●..●..  .●....●.
Then the whole sequence repeats.   (● = LED on, P1.7 on the left)
```

<!-- For Prathamesh: the full P1 sequence above was verified with SDCC + s51 (21 consecutive outputs).
     Add a Proteus screenshot or short screen recording of the patterns, with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| `error C249: 'DATA': SEGMENT TOO LARGE` | Large tables without `code` go into the 128-byte RAM | `unsigned char code name[] = {...};` |
| `warning C206: 'alternate': missing function-prototype` | Pattern function written below `main` | Functions above `main`, or add prototypes |
| Patterns mirror-imaged | P1.0 placed on the left | Put P1.7 on the left |
| Fill-up from the wrong end, or all at once | `>>` instead of `<<`, or `| 0x01` missing | `led = (led << 1) | 0x01;` |
| Meet-in-the-middle inverted | `~` missing | `P1 = ~meet[k];` |
| Only the first pattern plays | A `while (1)` inside a pattern function | Only `main` has the endless loop |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), Proteus 8; AT89C51, 8 LEDs, 8 × 330 Ω.
- **Main steps:** alternate 0x55 / 0xAA; fill up with `(led << 1) | 0x01`; lookup table in `code` memory played with `~meet[k]`; super loop calling the three pattern functions.
- **Output:** the P1 sequence with the ● pictures.
- **Conclusion:** sequential, alternate and table-driven LED patterns were generated on Port 1, forming a simple decorative light controller.

## Full configuration

> [!example]- Full program (reference)
> ```c
> #include <reg51.h>
>
> unsigned char code meet[6] = {0x81, 0x42, 0x24, 0x18, 0x24, 0x42};
>
> void delay_ms(unsigned int ms)
> {
>     unsigned int i, j;
>     for (i = 0; i < ms; i++)
>         for (j = 0; j < 1275; j++);
> }
>
> void alternate(void)
> {
>     unsigned char k;
>     for (k = 0; k < 4; k++) {
>         P1 = 0x55;  delay_ms(300);
>         P1 = 0xAA;  delay_ms(300);
>     }
> }
>
> void fill_up(void)
> {
>     unsigned char led = 0x00, k;
>     for (k = 0; k < 8; k++) {
>         led = (led << 1) | 0x01;
>         P1 = ~led;
>         delay_ms(300);
>     }
> }
>
> void meet_in_middle(void)
> {
>     unsigned char k;
>     for (k = 0; k < 6; k++) { P1 = ~meet[k];  delay_ms(300); }
> }
>
> void main(void)
> {
>     while (1) { alternate(); fill_up(); meet_in_middle(); }
> }
> ```

## Why it works

==An LED pattern is a sequence of bytes written to a port, with a delay between them.== Each byte is one frame; the delay sets the speed. One function per pattern makes `main` read like a playlist.

| What you typed or saw | What it means |
|---|---|
| 0x55 / 0xAA | 0101 0101 / 1010 1010: exact opposites, so odd and even LEDs take turns |
| `k < 4` in `alternate` | Four on-off pairs before the next pattern |
| `(led << 1) \| 0x01` | Shift left and add a 1 on the right: 01, 03, 07 … FF (one more LED each time) |
| FE, FC, F8 … 00 | Those values inverted by `~` for the active-low LEDs |
| `code meet[6]` = 81, 42, 24, 18 | 1000 0001, 0100 0010 …: two lights moving towards the middle; `code` keeps the table in flash, not in the 128-byte RAM |
| 7E, BD, DB, E7 | The table values inverted for the LEDs |
| `delay_ms(300)` | About 0.3 s per frame |
| Keil Port window | Empty boxes = LEDs on, so the boxes show each pattern as it plays |

## Try it

Add a **"Knight Rider"** pattern: one LED moves right to left and back, without pausing at the ends. Write it as a table.

> [!answer]- Answer
> `unsigned char code rider[14] = {0x01,0x02,0x04,0x08,0x10,0x20,0x40,0x80,0x40,0x20,0x10,0x08,0x04,0x02};` played with `P1 = ~rider[k];` for k = 0 to 13.

## Viva questions

1. **What is a lookup table?** An array of precalculated values read in order instead of calculated.
2. **Why the `code` keyword?** To keep the table in flash, saving the small RAM.
3. **0x55 and 0xAA in binary?** 0101 0101 and 1010 1010, each the inverse of the other.
4. **What does `(led << 1) | 0x01` do?** Shifts left by one and sets bit 0: one more lit LED.
5. **How do you change a pattern's speed?** Change the delay between frames.
6. **Why `~` before writing table values?** The table stores 1 = ON, but the LEDs are active-low.
7. **Two real applications of LED patterns?** Festival serial-light controllers and LED level meters.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 7 (logic and shift operations in 8051 C) (verify).
- Arm Keil, *C51 User's Guide*, memory types: `code` (verify).
