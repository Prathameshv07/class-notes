---
id: elevator-control-practical
title: Elevator Control System Using the 8051
subject: embedded-systems
unit: 4
type: practical
practical: 18
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 7, 9 and 12 (verify)"
  - "Raj Kamal, Embedded Systems: Architecture, Programming and Design, Tata McGraw Hill, state machines (verify)"
---

## Aim

To design and implement a four-floor elevator control system with the 8051: read floor-request buttons, move the car up or down one floor at a time (shown by UP and DOWN lamps), display the current floor on a seven-segment display, and open the door on arrival.

## Before the lab

- **Tools:** **Keil µVision 5** (C51) to build and test with simulated buttons; **Proteus 8** for the panel: AT89C51, 7SEG-COM-ANODE, 4 × BUTTON, 3 LEDs (UP, DOWN, DOOR), RES.
- **Revise:** switches from [[8051-gpio-ports-practical]], `&` masking in [[8051-logic-operations]], the segment table from [[seven-segment-display-practical]], and the timer delay and state idea from [[traffic-signal-controller-practical]].
- **On paper first:** if the car is at floor 0 and floor 3 is pressed, list what the display and lamps show each second until the door opens.

## Diagram

| Signal | Pin | Note |
|---|---|---|
| Floor buttons 0, 1, 2, 3 | P2.0, P2.1, P2.2, P2.3 | Each BUTTON to ground (pressed = 0) |
| Floor display (a–g, dp) | P1.0–P1.7 | Common anode to +5 V |
| DOOR lamp | P3.5 | Active-low LED |
| UP lamp (motor up) | P3.6 | Active-low LED |
| DOWN lamp (motor down) | P3.7 | Active-low LED |

```mermaid
flowchart LR
  accTitle: Elevator control flow
  accDescr: The controller waits for a floor request. If the target floor is above the current floor it moves up one floor per second, updating the display; if below, it moves down. On arrival it stops the motor, opens the door for two seconds, closes it and waits for the next request.
  W[Wait for a request] --> C{Target vs current floor}
  C -- above --> U[UP on, 1 s, floor + 1] --> C
  C -- below --> D[DOWN on, 1 s, floor - 1] --> C
  C -- same --> O[Motor off, door open 2 s] --> W
```

## Steps

1. ==**Create project `lift`**== (practical 1 Steps 1–5); start `main.c` with names and the floor table.
   ```c
   #include <reg51.h>

   sbit DOOR = P3^5;                                   // 0 = door open lamp on
   sbit UP   = P3^6;                                   // 0 = moving up
   sbit DOWN = P3^7;                                   // 0 = moving down
   unsigned char code seg[4] = {0xC0, 0xF9, 0xA4, 0xB0};   // 0, 1, 2, 3
   ```
   → **You should see:** no error when saved.
2. ==**Paste `delay_50ms` and `delay_s`**== from practical 16.
   → **You should see:** no error when saved.
3. ==**Add the button reader.**== ⭐
   ```c
   unsigned char get_request(void)           // floor 0-3, or 0xFF if none pressed
   {
       unsigned char k = P2;
       if ((k & 0x01) == 0) return 0;
       if ((k & 0x02) == 0) return 1;
       if ((k & 0x04) == 0) return 2;
       if ((k & 0x08) == 0) return 3;
       return 0xFF;
   }
   ```
   → **You should see:** no error when saved.
4. ==**Add the control loop**== and build (**F7**). ⭐
   ```c
   void main(void)
   {
       unsigned char floor = 0, target;
       P2 = 0xFF;  UP = 1;  DOWN = 1;  DOOR = 1;  P1 = seg[0];
       while (1) {
           target = get_request();
           if (target == 0xFF) continue;               // no request
           while (floor < target) { UP = 0;   delay_s(1); floor++; P1 = seg[floor]; }
           UP = 1;
           while (floor > target) { DOWN = 0; delay_s(1); floor--; P1 = seg[floor]; }
           DOWN = 1;
           DOOR = 0;  delay_s(2);  DOOR = 1;           // arrived: door open 2 s
       }
   }
   ```
   → **You should see:** `"lift" - 0 Error(s), 0 Warning(s).`
5. ==**Test it in Keil.**== Ctrl+F5; open **Port 1**, **Port 2**, **Port 3**; F5. In Port 2, untick P2.3's **Pins** box briefly, then tick it again (floor 3 pressed).
   → **You should see:** P1 go C0 → F9 → A4 → B0 (0, 1, 2, 3) with P3.6 empty (UP on), then P3.5 empty for 2 s (door). End with Ctrl+F5.
6. ==**Build the Proteus circuit**== from the Diagram table (buttons to ground, display common to +5 V, lamps active-low with 330 Ω). ⭐
   → **You should see:** four buttons on P2, the display on P1, three lamps on P3.5–P3.7.
7. ==**Load lift.hex**== into the AT89C51 and run.
   → **You should see:** display **0**, all lamps off.
8. ==**Press floor 3, then floor 1**== (click and hold each button briefly). ⭐
   → **You should see:** UP on, display 1, 2, 3, then UP off and DOOR on for 2 s; then DOWN on, display 2, 1, DOOR on again.

## Verify it worked

- The display changes one floor per second in the right direction, and only one of UP/DOWN is ever on.
- The door lamp lights only when the car has stopped at the requested floor.

## Output

```output
Request floor 3 (from 0):  P1 = F9 (1), A4 (2), B0 (3) with UP on   (P3 = BF)
                           arrived: UP off, DOOR on 2 s             (P3 = DF)
Request floor 1 (from 3):  P1 = A4 (2), F9 (1) with DOWN on         (P3 = 7F)
                           arrived: DOWN off, DOOR on 2 s           (P3 = DF)
```

<!-- For Prathamesh: the full sequence above (display codes and P3 lamp values) was verified with SDCC + s51 by
     pulling P2.3 and then P2.1 low, with shortened delays. Add a Proteus screenshot, with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| Nothing happens when a button is pressed | Buttons to +5 V, or `P2 = 0xFF;` missing | Buttons to ground; write 1s to P2 first |
| Display jumps straight to the target floor | Display update outside the move loops | Update `P1` inside each one-floor step |
| UP and DOWN on together | `UP = 1;` missing before moving down | Turn UP off after the up loop |
| Door lamp lights but floor wrong | Floor table order wrong | seg[0] = C0 (0), seg[1] = F9 (1) … |
| Pressing the current floor does nothing visible | Already there, so only the door opens | Correct behaviour: the door opens for 2 s |
| Car moves to a floor nobody pressed | A button wire touching ground, or two buttons wired to one pin | Check each button goes to its own P2 pin |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), Proteus 8; AT89C51, common-anode display, 4 buttons, 3 LEDs, resistors.
- **Diagram:** the pin table and the control flow (above).
- **Main steps:** read buttons on P2 (pressed = 0); compare target with current floor; step one floor per second with UP or DOWN on, updating the display; on arrival, motor off and door open 2 s.
- **Output:** the two request sequences.
- **Conclusion:** a four-floor elevator controller moved the car to each requested floor one floor at a time, showed the floor, and opened the door on arrival.

## Full configuration

> [!example]- Full program (reference)
> ```c
> #include <reg51.h>
>
> sbit DOOR = P3^5;
> sbit UP   = P3^6;
> sbit DOWN = P3^7;
> unsigned char code seg[4] = {0xC0, 0xF9, 0xA4, 0xB0};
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
> unsigned char get_request(void)
> {
>     unsigned char k = P2;
>     if ((k & 0x01) == 0) return 0;
>     if ((k & 0x02) == 0) return 1;
>     if ((k & 0x04) == 0) return 2;
>     if ((k & 0x08) == 0) return 3;
>     return 0xFF;
> }
>
> void main(void)
> {
>     unsigned char floor = 0, target;
>     P2 = 0xFF;  UP = 1;  DOWN = 1;  DOOR = 1;  P1 = seg[0];
>     while (1) {
>         target = get_request();
>         if (target == 0xFF) continue;
>         while (floor < target) { UP = 0;   delay_s(1); floor++; P1 = seg[floor]; }
>         UP = 1;
>         while (floor > target) { DOWN = 0; delay_s(1); floor--; P1 = seg[floor]; }
>         DOWN = 1;
>         DOOR = 0;  delay_s(2);  DOOR = 1;
>     }
> }
> ```

## Why it works

==The elevator is a state machine: idle, moving up, moving down, door open, driven by comparing the requested floor with the current floor.== UP and DOWN are never on together, and the door opens only when stopped.

| What you typed or saw | What it means |
|---|---|
| `(k & 0x01) == 0` … `0x08` | Tests P2.0 … P2.3 one at a time; a pressed button reads 0 |
| `0xFF` from `get_request` | "No button pressed" (not a floor number) |
| `seg[4]` = C0, F9, A4, B0 | Common-anode codes for 0, 1, 2, 3 (practical 12) |
| `UP = 0`, `DOWN = 0`, `DOOR = 0` | Active-low lamps: 0 = on |
| P3 = BF / 7F / DF | 1011 1111 (P3.6 low, UP), 0111 1111 (P3.7 low, DOWN), 1101 1111 (P3.5 low, DOOR) |
| `delay_s(1)`, `delay_s(2)` | 1 s travel per floor; door open 2 s (20 × 50 ms timer delays per second) |
| `continue` | Skips the rest of the loop when there is no request, and checks again |

## Try it

Make the car **return to floor 0** automatically if no button is pressed for 10 seconds after the door closes.

> [!answer]- Answer
> Count idle time in the loop: when `target == 0xFF`, call `delay_50ms()` and increase an `unsigned int idle`; at 200 (10 s), set `target = 0` and fall through to the move code; reset `idle = 0` whenever a request arrives.

## Viva questions

1. **How does the controller know which floor was requested?** It reads P2; a pressed button pulls its pin to 0.
2. **How is the direction decided?** Target above current → up; below → down; same → just open the door.
3. **Why is the display updated inside the move loop?** To show each floor as the car passes it.
4. **Why must UP and DOWN never be on together?** Both motor directions at once would damage the motor or driver.
5. **What would replace the 1 s delay in a real lift?** Floor position sensors (limit switches) at each floor.
6. **Which embedded concepts does this practical combine?** Inputs, seven-segment output, timer delays and a state machine.
7. **How could a watchdog improve safety here?** It resets the controller if the program hangs, so the lift does not stay stuck.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 7 (I/O), Ch. 9 (timers) and Ch. 12 (displays) (verify).
- Raj Kamal, *Embedded Systems: Architecture, Programming and Design*, Tata McGraw Hill, state-machine design (verify).
