---
id: traffic-signal-controller-practical
title: Traffic Signal Controller Using the 8051
subject: embedded-systems
unit: 4
type: practical
practical: 16
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 7 and Ch. 9 (verify)"
  - "Raj Kamal, Embedded Systems: Architecture, Programming and Design, Tata McGraw Hill, state machines (verify)"
---

## Aim

To design and implement a traffic signal controller for a two-road junction (North–South and East–West) using the 8051, with red, yellow and green lights for each road, cycling through four states with timer-based delays.

## Before the lab

- **Tools:** **Keil µVision 5** (C51) to build and check the P1 states in the Port window; **Proteus 8** for the lights: AT89C51, LED-RED, LED-YELLOW, LED-GREEN, RES (330 Ω).
- **Revise:** active-low LEDs from [[led-interfacing-practical]], the timer delay from [[timer-led-blinking-practical]] and [[8051-time-delay-programs]], lookup tables from [[led-patterns-practical]], and hex ↔ binary from [[binary-octal-hex-conversion]].
- **On paper first:** draw the four states (who is green, who is red) and work out each P1 value using the bit table below.

## Diagram

| Port bit | P1.0 | P1.1 | P1.2 | P1.3 | P1.4 | P1.5 |
|---|---|---|---|---|---|---|
| Light | NS red | NS yellow | NS green | EW red | EW yellow | EW green |

All six LEDs active-low: +5 V → 330 Ω → LED → pin.

| State | North–South | East–West | Time | Lights on (bits) | P1 (= inverted) |
|---|---|---|---|---|---|
| 1 | Green | Red | 10 s | P1.2, P1.3 | F3H |
| 2 | Yellow | Red | 3 s | P1.1, P1.3 | F5H |
| 3 | Red | Green | 10 s | P1.0, P1.5 | DEH |
| 4 | Red | Yellow | 3 s | P1.0, P1.4 | EEH |

```mermaid
flowchart LR
  accTitle: Traffic signal state cycle
  accDescr: State 1, North-South green and East-West red for 10 seconds, goes to state 2, North-South yellow for 3 seconds, then state 3, East-West green and North-South red for 10 seconds, then state 4, East-West yellow for 3 seconds, and back to state 1.
  S1[1: NS green, EW red, 10 s] --> S2[2: NS yellow, EW red, 3 s]
  S2 --> S3[3: NS red, EW green, 10 s] --> S4[4: NS red, EW yellow, 3 s] --> S1
```

## Steps

1. ==**Create project `traffic`**== (practical 1 Steps 1–5); start `main.c` with the two state tables. ⭐
   ```c
   #include <reg51.h>

   unsigned char code light[4] = {0xF3, 0xF5, 0xDE, 0xEE};   // P1 pattern per state
   unsigned char code secs[4]  = {10, 3, 10, 3};             // time per state
   ```
   → **You should see:** no error when saved.
2. ==**Add the timer delays**== (practical 4's 50 ms, repeated). ⭐
   ```c
   void delay_50ms(void)
   {
       TMOD = (TMOD & 0xF0) | 0x01;
       TH0 = 0x4C;  TL0 = 0x00;
       TR0 = 1;  while (TF0 == 0);  TR0 = 0;  TF0 = 0;
   }

   void delay_s(unsigned char s)             // s seconds
   {
       unsigned char k;
       while (s--)
           for (k = 0; k < 20; k++) delay_50ms();
   }
   ```
   → **You should see:** no error when saved.
3. ==**Add the state machine**== and build (**F7**). ⭐
   ```c
   void main(void)
   {
       unsigned char state = 0;
       while (1) {
           P1 = light[state];                // show this state's lights
           delay_s(secs[state]);             // hold for its time
           state = (state + 1) & 0x03;       // next state: 0, 1, 2, 3, 0 ...
       }
   }
   ```
   → **You should see:** `"traffic" - 0 Error(s), 0 Warning(s).`
4. ==**Check the states in Keil**==: Ctrl+F5, open Port 1, F5.
   → **You should see:** P1 = F3, then F5, DE, EE, F3 … (simulated time; it may be slower than real time).
5. ==**Place six LEDs in Proteus**== in two columns (red, yellow, green for NS and EW), each with 330 Ω.
   → **You should see:** two traffic-light columns.
6. ==**Wire them active-low to P1.0–P1.5**== in the order of the bit table.
   → **You should see:** six wires, NS on P1.0–P1.2, EW on P1.3–P1.5.
7. ==**Load traffic.hex**== into the AT89C51 and run.
   → **You should see:** NS green with EW red, then NS yellow, then EW green with NS red, then EW yellow, repeating.

## Verify it worked

- Only one road is ever green or yellow; the other road is red at the same time.
- Green lasts about 10 s, yellow about 3 s (Proteus real-time permitting).

## Output

```output
State 1:  P1 = F3   NS GREEN   EW RED      10 s
State 2:  P1 = F5   NS YELLOW  EW RED       3 s
State 3:  P1 = DE   NS RED     EW GREEN    10 s
State 4:  P1 = EE   NS RED     EW YELLOW    3 s
then State 1 again (cycle = 26 s)
```

<!-- For Prathamesh: the P1 sequence F3, F5, DE, EE, F3 ... was verified with SDCC + s51 (with shortened delays).
     The 1 s delay is 20 x the Timer 0 50 ms delay measured in practical 4, so the timing comes from the crystal.
     Add a Proteus screenshot of one state, with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| Both roads green together | Wrong P1 value in the table | Recalculate: lights on are 0 (active-low) |
| Lights show the opposite of the table | LEDs wired active-high | Wire +5 V → resistor → LED → pin |
| States change far too fast | `delay_s` loop count not 20, or 12 MHz assumed | 20 × 50 ms = 1 s at 11.0592 MHz |
| Stuck in one state | `TR0 = 1;` missing or `TF0` not cleared | Check `delay_50ms` against practical 4 |
| Sequence skips states | `state` changed elsewhere, or `& 0x03` wrong | Only `state = (state + 1) & 0x03;` |
| `error C249: 'DATA': SEGMENT TOO LARGE` in bigger versions | Tables without `code` | Declare both tables `code` |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), Proteus 8; AT89C51, 2 × (red, yellow, green) LEDs, 6 × 330 Ω.
- **Diagram:** the bit table, the state table and the state cycle (above).
- **Main steps:** P1 pattern and time per state in `code` tables; 1 s = 20 × 50 ms Timer 0 delay; state machine `state = (state + 1) & 0x03`.
- **Output:** the four states with P1 values and times.
- **Conclusion:** a two-road traffic signal controller was implemented as a four-state machine with crystal-accurate timer delays.

## Full configuration

> [!example]- Full program (reference)
> ```c
> #include <reg51.h>
>
> unsigned char code light[4] = {0xF3, 0xF5, 0xDE, 0xEE};
> unsigned char code secs[4]  = {10, 3, 10, 3};
>
> void delay_50ms(void)
> {
>     TMOD = (TMOD & 0xF0) | 0x01;
>     TH0 = 0x4C;  TL0 = 0x00;
>     TR0 = 1;  while (TF0 == 0);  TR0 = 0;  TF0 = 0;
> }
>
> void delay_s(unsigned char s)
> {
>     unsigned char k;
>     while (s--)
>         for (k = 0; k < 20; k++) delay_50ms();
> }
>
> void main(void)
> {
>     unsigned char state = 0;
>     while (1) {
>         P1 = light[state];
>         delay_s(secs[state]);
>         state = (state + 1) & 0x03;
>     }
> }
> ```

## Why it works

==A traffic controller is a state machine: it moves through fixed states, each with its own outputs and duration.== The tables hold each state's pattern and time, so the program is just "show, wait, next". Yellow always comes between green and red, and no state has two greens.

| What you typed or saw | What it means |
|---|---|
| F3H for state 1 | Lights on: P1.2 (NS green) and P1.3 (EW red) = 0000 1100 = 0CH; inverted for active-low LEDs = 1111 0011 = F3H |
| F5, DE, EE | The same method for states 2, 3, 4 (lights on 0AH, 21H, 11H, inverted) |
| `secs[4] = {10, 3, 10, 3}` | Green 10 s, yellow 3 s; one full cycle = 26 s |
| `k < 20` in `delay_s` | 20 × 50 ms Timer 0 delays = 1 s, accurate to the crystal |
| `state = (state + 1) & 0x03` | Next state 0, 1, 2, 3, then back to 0 |
| Keil Port 1 window | Empty boxes = lights on; four patterns in turn (simulated time can be slower than real time) |

## Try it

Add a pedestrian "walk" LED on P1.6 that is on only while both roads are red. Which states change?

> [!answer]- Answer
> No state has both roads red, so add a fifth state: NS red, EW red and walk on. Lights on are P1.0, P1.3, P1.6 = 49H, so P1 = ~49H = **B6H**, for 8 s. Make both tables 5 long and wrap with `if (++state == 5) state = 0;`.

## Viva questions

1. **What is a state machine?** A system that is always in one of a fixed set of states and moves between them by rules (here, by time).
2. **Why are the patterns stored in a table?** Easy to change and keeps the program short.
3. **Why is a timer used instead of a software loop?** Accurate, compiler-independent timing.
4. **What does `& 0x03` do in `state = (state + 1) & 0x03;`?** Keeps the state in 0–3, wrapping 3 back to 0.
5. **Why must yellow come between green and red?** To warn drivers before the road turns red.
6. **What P1 value turns on NS green and EW red?** Bits P1.2 and P1.3 on: 0000 1100 inverted = F3H.
7. **How would a watchdog help this system?** It resets the controller automatically if the program hangs.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 7 (I/O in C) and Ch. 9 (timer programming) (verify).
- Raj Kamal, *Embedded Systems: Architecture, Programming and Design*, Tata McGraw Hill, state-machine programming (verify).
