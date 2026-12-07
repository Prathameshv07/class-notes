---
id: stepper-motor-practical
title: Stepper Motor Control (Clockwise and Anticlockwise) with the 8051
subject: embedded-systems
unit: 4
type: practical
practical: 15
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 17, stepper motor interfacing (verify)"
  - "Texas Instruments, ULN2003A Darlington transistor array datasheet"
  - "Labcenter Electronics, Proteus help: MOTOR-STEPPER (verify)"
---

## Aim

To interface a unipolar stepper motor with the 8051 through a ULN2003 driver, and to rotate it clockwise and anticlockwise using a step sequence table, with the direction chosen by a switch.

<!-- Covers syllabus Unit 4 practicals 1 (interface a stepper motor), 2 (clockwise) and 3 (anticlockwise). -->

## Before the lab

- **Tools:** **Keil µVision 5** (C51) to build and check the Port 2 sequence; **Proteus 8** for the motor: AT89C51, **ULN2003A**, **MOTOR-STEPPER** (unipolar), SWITCH.
- **Revise:** lookup tables from [[led-patterns-practical]], switches as inputs from [[8051-gpio-ports-practical]], `&` masking in [[8051-logic-operations]], and actuators in [[sensors-and-actuators]].
- **Know:** a port pin gives only milliamps; a motor coil needs hundreds of milliamps, so a **driver** (ULN2003) switches the coils for the 8051.

## Diagram

| From | To | Note |
|---|---|---|
| P2.0, P2.1, P2.2, P2.3 | ULN2003 inputs 1B, 2B, 3B, 4B | Logic 1 turns a coil on |
| ULN2003 outputs 1C, 2C, 3C, 4C | Motor coils A, B, C, D | Driver sinks the coil current |
| Motor centre taps, ULN2003 COM | +12 V | COM carries the protection diodes |
| SWITCH on P3.2 | to ground | Open (1) = clockwise, closed (0) = anticlockwise |

| Step | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Coils on (D C B A) | 1 0 0 1 | 1 1 0 0 | 0 1 1 0 | 0 0 1 1 |
| P2 value | 09H | 0CH | 06H | 03H |

Clockwise: 09 → 0C → 06 → 03 → 09 …; anticlockwise: the same table read backwards.

## Steps

1. ==**Create project `stepper`**== (practical 1 Steps 1–5); start `main.c` with the step table. ⭐
   ```c
   #include <reg51.h>

   sbit DIR = P3^2;                                   // 1 = clockwise, 0 = anticlockwise
   unsigned char code step_seq[4] = {0x09, 0x0C, 0x06, 0x03};   // full-step, 2 coils on
   ```
   → **You should see:** no error when saved.
2. ==**Add practical 2's `delay_ms`**== below the table.
   → **You should see:** no error when saved.
3. ==**Add the stepping loop**== and build (**F7**). ⭐
   ```c
   void main(void)
   {
       unsigned char k = 0;
       DIR = 1;                                // input
       while (1) {
           P2 = step_seq[k];                   // energise the coils for this step
           delay_ms(20);                       // speed: time per step
           if (DIR == 1)
               k = (k + 1) & 0x03;             // next step: clockwise
           else
               k = (k - 1) & 0x03;             // previous step: anticlockwise
       }
   }
   ```
   → **You should see:** `"stepper" - 0 Error(s), 0 Warning(s).`
4. ==**Check the step sequence in Keil.**== Ctrl+F5, open **Port 2** and **Port 3**, F5; then untick P3.2's **Pins** box (switch closed).
   → **You should see:** Port 2 cycling 0x09, 0x0C, 0x06, 0x03 (low four boxes), then the reverse order 0x09, 0x03, 0x06, 0x0C after unticking. End with Ctrl+F5.
5. ==**Place the parts**== in Proteus: AT89C51, ULN2003A, MOTOR-STEPPER, SWITCH, POWER (+12V).
   → **You should see:** the four parts on the sheet.
6. ==**Wire 8051 → ULN2003 → motor**== as in the Diagram table; centre taps and COM to +12 V. ⭐
   → **You should see:** four wires from P2.0–P2.3 to the ULN2003 inputs, four from its outputs to the motor.
7. ==**Wire the direction switch**== from P3.2 to ground.
   → **You should see:** the switch open.
8. ==**Load stepper.hex and run**== with the switch open.
   → **You should see:** the motor's angle display increasing: clockwise rotation.
9. ==**Close the switch**== while running. ⭐
   → **You should see:** the motor stop and turn the other way (angle decreasing).

## Verify it worked

- Switch open: P2 cycles 09, 0C, 06, 03 and the motor turns clockwise.
- Switch closed: P2 cycles 09, 03, 06, 0C and the motor turns anticlockwise.

## Output

```output
Switch open  (DIR = 1):  P2 = 09, 0C, 06, 03, 09, 0C ...   -> clockwise
Switch closed (DIR = 0): P2 = 09, 03, 06, 0C, 09, 03 ...   -> anticlockwise

1.8 degree motor: 4 steps = 7.2 degrees; 200 steps = one full revolution
```

<!-- For Prathamesh: both P2 sequences, including the direction change when P3.2 is pulled low, were verified with
     SDCC + s51. The rotation direction shown by Proteus depends on how the coil wires are ordered; if CW and CCW
     appear swapped, swap the order of two coil wires. Add a Proteus screenshot, with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| Motor only vibrates, does not turn | Coil wires in the wrong order | Wire coils A, B, C, D in sequence (swap the middle two if needed) |
| Motor does not move at all | No +12 V on centre taps / COM, or motor connected straight to the port | Supply +12 V; always drive through the ULN2003 |
| Direction does not change | Switch to +5 V instead of ground, or `DIR = 1;` missing | Switch to ground; write 1 to P3.2 first |
| Motor misses steps or stalls | Delay too short for the motor | Increase `delay_ms(20)` |
| Rotation direction reversed | Coil order reversed in wiring | Swap the table order, or swap coil wires A and D |
| Real ULN2003 gets hot | No COM connection (diodes unused) | Connect COM to the motor supply |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), Proteus 8; AT89C51, ULN2003A, unipolar stepper motor, switch, +12 V supply.
- **Diagram:** the connection table and the step-sequence table (above).
- **Main steps:** step table 09, 0C, 06, 03 in `code` memory; write each step to P2 with a delay; index +1 for clockwise, −1 for anticlockwise (`& 0x03` wraps 0–3); direction from the switch on P3.2.
- **Output:** the two P2 sequences.
- **Conclusion:** the stepper motor was driven through a ULN2003 and rotated clockwise or anticlockwise by playing the step table forwards or backwards.

## Full configuration

> [!example]- Full program (reference)
> ```c
> #include <reg51.h>
>
> sbit DIR = P3^2;
> unsigned char code step_seq[4] = {0x09, 0x0C, 0x06, 0x03};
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
>     unsigned char k = 0;
>     DIR = 1;
>     while (1) {
>         P2 = step_seq[k];
>         delay_ms(20);
>         if (DIR == 1) k = (k + 1) & 0x03;
>         else          k = (k - 1) & 0x03;
>     }
> }
> ```

## Why it works

==A stepper motor turns by a fixed angle each time its coils are energised in the next order of a sequence.== Reading the table forwards or backwards reverses the rotation; the delay per step sets the speed.

| What you typed or saw | What it means |
|---|---|
| 09, 0C, 06, 03 | Coils D C B A = 1001, 1100, 0110, 0011: two coils on at a time (**full-step**, more torque than one coil) |
| `(k + 1) & 0x03` | Next index 0–3; after 3 it returns to 0. `(k − 1) & 0x03` turns 0 − 1 into 3 |
| `delay_ms(20)` | 20 ms per step: 50 steps per second |
| 1.8° per step, 200 steps | 360° ÷ 1.8° = 200 steps for one revolution; 4 steps = 7.2° |
| `sbit DIR = P3^2`, `DIR = 1` | Direction switch input: open = 1 = clockwise, closed = 0 = anticlockwise |
| ULN2003, logic 1 = coil on | Each input switches a Darlington transistor that sinks the coil current (the port cannot) |
| COM to +12 V | Connects the ULN2003's built-in diodes, which absorb the coil's back-EMF |

## Try it

Make the motor turn exactly **one revolution** (200 steps for a 1.8° motor) clockwise, stop for 2 seconds, then repeat.

> [!answer]- Answer
> Use a counter: `for (n = 0; n < 200; n++) { P2 = step_seq[n & 0x03]; delay_ms(20); }` then `delay_ms(2000);` inside `while (1)`, with `n` an `unsigned char`.

## Viva questions

1. **What is a stepper motor?** A motor that rotates in fixed angular steps when its coils are energised in sequence.
2. **What is the step angle? Steps per revolution for 1.8°?** The angle per step; 360 / 1.8 = 200.
3. **Why is a ULN2003 needed?** Port pins cannot supply coil current; the ULN2003 switches it and has protection diodes.
4. **How is the direction reversed?** By sending the step sequence in reverse order.
5. **How is the speed changed?** By changing the delay between steps.
6. **Wave drive versus full-step drive?** Wave: one coil at a time (less torque). Full-step: two coils at a time (more torque).
7. **Give two applications of stepper motors.** Printers and CNC machines; also camera lenses and 3D printers.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 17, "Stepper motor interfacing" (verify).
- Texas Instruments, *ULN2003A High-Voltage, High-Current Darlington Transistor Array* datasheet.
- Labcenter Electronics, *Proteus* help, MOTOR-STEPPER model (verify).
