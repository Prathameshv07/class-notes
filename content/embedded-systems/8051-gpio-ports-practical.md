---
id: 8051-gpio-ports-practical
title: Configuring 8051 General-Purpose I/O Ports
subject: embedded-systems
unit: 1
type: practical
practical: 5
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 4 (I/O port programming) and Ch. 7 (bit-wise I/O in C) (verify)"
  - "Microchip (Atmel), AT89C51 datasheet, port pin descriptions (internal pull-ups on P1–P3; Port 0 open drain)"
---

## Aim

To configure the general-purpose I/O ports of the 8051 as inputs and outputs, by reading eight switches on Port 2 and showing their state on eight LEDs on Port 1 (byte-wise I/O), and by controlling one LED on P3.7 from one button on P3.2 (bit-wise I/O).

## Before the lab

- **Tools:** **Keil µVision 5** (C51) to build and test with simulated pins; **Proteus 8** for the switch and LED circuit.
- **File:** the eight-LED Proteus circuit from [[8051-reprogrammable-system-practical]]; you add switches to it.
- **Proteus parts:** **SWITCH** (click it while running to open/close), **BUTTON** (pressed while you hold the mouse), **GROUND** terminal.
- **Revise:** [[8051-pins-and-ports]] (port structure, pull-ups, Port 3 functions), [[8051-io-programming]] (byte and bit I/O) and hex ↔ binary from [[binary-octal-hex-conversion]].

## Steps

1. **Create project `gpio`** as in practical 1 Steps 1–3 (AT89C51, Xtal 11.0592 MHz, Create HEX File ticked).
   → **You should see:** Target 1 → Source Group 1.

2. **Start `main.c` with names for the two single pins.** **File → New**, save as `main.c`, add it to Source Group 1.
   ```c
   #include <reg51.h>
   sbit SW  = P3^2;          // one push button (input)
   sbit LED = P3^7;          // one indicator LED (output)
   ```

    > [!explain]
    > - `sbit SW = P3^2;`: SW now means pin 2 of Port 3 (`^` = bit number). This is what makes **bit-wise I/O** possible: one pin at a time.
    > - P3.2 is also INT0 and P3.7 is also RD; here we use both as plain I/O pins.

3. **Make Port 2 and P3.2 inputs.** ⭐
   ```c
   void main(void)
   {
       P2 = 0xFF;            // write 1s: Port 2 pins become inputs
       SW = 1;               // write 1: P3.2 becomes an input
   ```

    > [!explain]
    > - The 8051 has **no direction register**. Rule: **write 1 to a pin to use it as an input**; write anything to use it as an output.
    > - Writing 1 switches the pin's output transistor off; the internal **pull-up** resistor then holds the pin high (1), and a switch to ground can pull it to 0.
    > - `0xFF` = 1111 1111: all eight Port 2 pins set to 1.
    > - All ports are already FFH after reset; writing it again makes the intent clear and is safe.
    > - **Port 0 has no internal pull-ups** (open drain), so it is not used for switches without external 10 kΩ pull-ups. P1, P2 and P3 have them.

4. **Copy the inputs to the outputs, forever.** ⭐
   ```c
       while (1) {
           P1 = P2;          // byte I/O: 8 switches to 8 LEDs
           LED = SW;         // bit I/O: one button to one LED
       }
   }
   ```

    > [!explain]
    > - `P1 = P2;` **byte I/O**: reads all 8 pins of Port 2 at once and writes the same byte to Port 1.
    > - `LED = SW;` **bit I/O**: copies one pin to one pin.
    > - A closed switch connects its pin to ground, so it reads **0**. With switches on P2.1 and P2.3 closed, P2 reads `0xF5` = 1111 0101 (bits 1 and 3 are 0).
    > - The LEDs are **active-low** (on when the pin is 0), so the LED lights exactly while its switch is closed.

5. **Build.** Press **F7**.
   → **You should see:** `"gpio" - 0 Error(s), 0 Warning(s).` and a line saying the HEX file was created.

6. **Test in Keil first.** **Ctrl+F5**, open **Peripherals → I/O-Ports → Port 1** and **Port 2**, press **F5**. In the Port 2 window, untick the **Pins** boxes for bits 1 and 3.
   → **You should see:** Port 1 change from 0xFF to **0xF5**, with the same two boxes empty. End with **Ctrl+F5**.

    > [!explain]
    > - **Port 2 window, Pins row:** the voltage arriving at the pins. Unticking a box acts like closing a switch to ground.
    > - **Port 1 window, top row:** what the program wrote; here the same byte as Port 2.

7. **Add eight switches from P2 to ground in Proteus.** ⭐
   Open the practical 2 circuit (AT89C51, EA pin 31 to +5 V, eight red LEDs from +5 V through 330 Ω to P1.0–P1.7). Add:

    | Part | Connection |
    |---|---|
    | 8 × SWITCH | One side to P2.0 … P2.7, the other side to a **GROUND** terminal |

   → **You should see:** each switch between a P2 pin and a ground symbol.

    > [!explain]
    > - The switch goes to **ground**, not to +5 V: the pull-up already gives 1, so the switch only needs to pull the pin to 0.

8. **Add the button and the green LED on Port 3.**

    | Part | Connection |
    |---|---|
    | 1 × BUTTON | Between P3.2 and ground |
    | 1 × LED-GREEN + 330 Ω | +5 V → resistor → LED → P3.7 |

   → **You should see:** both wired to Port 3.

    > [!explain]
    > - **330 Ω:** limits the LED current to about 10 mA ((5 V − 1.8 V LED drop) ÷ 330 Ω), safe for the LED and the pin.
    > - LED anode to +5 V and cathode to the pin makes it **active-low**: the pin sinks the current when it is 0.

9. **Load the program and run.** Double-click the AT89C51: **Program File** = `gpio.hex`, **Clock Frequency** = 11.0592 MHz; click **Run** (▶).
   → **You should see:** all LEDs off (no switch closed, every input reads 1).

10. **Close the switches on P2.1 and P2.3** (click them while running).
    → **You should see:** the red LEDs on P1.1 and P1.3 light; the rest stay off.

11. **Hold the P3.2 button** down with the mouse, then release.
    → **You should see:** the green LED on while you hold it, off when you release.

12. **Verify it worked.** Close P2.0 and P2.7 instead, then open every switch; stop the simulation.
    → **You should see:** LEDs P1.0 and P1.7 light (P2 = 0x7E), then all off. The two checks that prove success: **each red LED lights exactly while its own switch is closed**, and **the green LED follows the button**.

## Output

```output
Switches on P2 closed    P2 read   P1 written   LEDs ON
None                     0xFF      0xFF         none
P2.1 and P2.3            0xF5      0xF5         P1.1, P1.3
P2.0 and P2.7            0x7E      0x7E         P1.0, P1.7

Button on P3.2           P3.2      P3.7         Green LED
Pressed                  0         0            ON
Released                 1         1            OFF
```

<!-- For Prathamesh: verified with SDCC + the s51 simulator by driving the Port 2 and Port 3 pins
     (0xF5, 0x7E, P3.2 low/high) and reading P1 and P3.7. Add a Proteus screenshot, with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| Switches have no effect | Switches wired to +5 V, not ground | Connect each switch's other side to **GROUND** |
| Pins read random values, or always 0 | Switches on **Port 0**, which has no pull-ups | Use Port 2, or add 10 kΩ pull-ups on P0 |
| An input never reads 1 again | The program wrote 0 to that input pin | Write 1 first (`P2 = 0xFF;`) |
| `error C202: 'p3': undefined identifier` | C is case-sensitive | Write `P3` with a capital P |
| The button "does nothing" | Clicked briefly, or while paused | Run, then hold the mouse down on it |
| LEDs show the opposite of the switches | LEDs wired active-high, or `P1 = ~P2;` typed | Use the active-low circuit and `P1 = P2;` |
| Proteus: "No program file" or LEDs never change | HEX file not loaded into the AT89C51 | Double-click the chip and select `gpio.hex` |
