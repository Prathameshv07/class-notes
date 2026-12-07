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
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 4 and Ch. 7 (verify)"
  - "Microchip (Atmel), AT89C51 datasheet, port descriptions"
---

## Aim

To configure the general-purpose I/O ports of the 8051 as inputs and outputs, by reading eight switches on Port 2 and showing their state on eight LEDs on Port 1 (byte-wise I/O), and by controlling one LED on P3.7 from one switch on P3.2 (bit-wise I/O).

## Before the lab

- **Tools:** **Keil µVision 5** (C51) to build and test with simulated pins; **Proteus 8** for the switch and LED circuit.
- **File:** the eight-LED Proteus circuit from [[8051-reprogrammable-system-practical]]; you add switches to it.
- **Proteus parts:** **SWITCH** (click it while running to open/close), **BUTTON** (pressed while you hold the mouse), **GROUND** terminal.
- **Revise:** [[8051-pins-and-ports]] (port structure, pull-ups, Port 3 functions), [[8051-io-programming]] (byte and bit I/O) and hex ↔ binary from [[binary-octal-hex-conversion]].

## Diagram

| Part | Connection |
|---|---|
| AT89C51 | EA (pin 31) to +5 V |
| 8 × SWITCH | Between P2.0 … P2.7 and ground |
| 8 × LED-RED + 330 Ω | +5 V → resistor → LED → P1.0 … P1.7 (active-low) |
| 1 × BUTTON | Between P3.2 and ground |
| 1 × LED-GREEN + 330 Ω | +5 V → resistor → LED → P3.7 |

| Port | Pull-ups | Other use |
|---|---|---|
| P0 | None (open drain): needs external pull-ups | Low address/data bus for external memory |
| P1 | Internal | Plain I/O only |
| P2 | Internal | High address byte for external memory |
| P3 | Internal | RXD, TXD, INT0, INT1, T0, T1, WR, RD |

## Steps

1. ==**Create project `gpio`**== as in practical 1 Steps 1–3.
   → **You should see:** Target 1 → Source Group 1.
2. ==**Type the I/O program**== as `main.c`, add it and press **F7**. ⭐
   ```c
   #include <reg51.h>

   sbit SW  = P3^2;          // one push button
   sbit LED = P3^7;          // one indicator LED

   void main(void)
   {
       P2 = 0xFF;            // write 1s: Port 2 pins become inputs
       SW = 1;               // write 1: P3.2 becomes an input
       while (1) {
           P1 = P2;          // byte I/O: 8 switches to 8 LEDs
           LED = SW;         // bit I/O: one switch to one LED
       }
   }
   ```
   → **You should see:** `"gpio" - 0 Error(s), 0 Warning(s).` and a HEX file created.
3. ==**Test it in Keil first.**== Ctrl+F5, open **Peripherals → I/O-Ports → Port 1** and **Port 2**, press F5. In the Port 2 window, untick the **Pins** boxes for P2.1 and P2.3 (a closed switch pulls a pin to 0).
   → **You should see:** Port 1 change from 0xFF to **0xF5**, the same two boxes empty. End with Ctrl+F5.
4. ==**Add eight switches from P2 to ground**== in the practical 2 circuit. ⭐
   → **You should see:** each switch with one side on a P2 pin, the other on a ground symbol.
5. ==**Add the P3 button and green LED**==: BUTTON from P3.2 to ground; +5 V → 330 Ω → green LED → P3.7.
   → **You should see:** both wired to Port 3.
6. ==**Load gpio.hex and run.**== Double-click the AT89C51: **Program File** = `gpio.hex`, clock 11.0592 MHz; **Run**.
   → **You should see:** all LEDs off (no switch closed).
7. ==**Close the switches on P2.1 and P2.3**== (click them while running).
   → **You should see:** the LEDs on P1.1 and P1.3 light.
8. ==**Hold the P3.2 button**== down with the mouse.
   → **You should see:** the green LED on while you hold it, off when you release.

## Verify it worked

- Each red LED lights exactly while its P2 switch is closed.
- The green LED follows the P3.2 button.

## Output

```output
Switches on P2 pressed   P2 read   P1 written   LEDs ON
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
| LEDs show the opposite of the switches | LEDs active-high, or `P1 = ~P2;` | Use the active-low circuit and `P1 = P2;` |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), Proteus 8; AT89C51, 8 switches, 1 button, 9 LEDs, 9 × 330 Ω.
- **Diagram:** the connection table and the port features table (above).
- **Main steps:** write 1s to make inputs (`P2 = 0xFF;`, `SW = 1;`); byte I/O `P1 = P2;`; bit I/O with `sbit` (`LED = SW;`); switches to ground; test in Proteus.
- **Output:** the switch/LED table.
- **Conclusion:** Port 2 and P3.2 were configured as inputs and Port 1 and P3.7 as outputs; byte-wise and bit-wise I/O both worked.

## Why it works

==8051 port pins have no direction register: write 1 to use a pin as an input; write any value to use it as an output.== Writing 1 turns the pin's output transistor off; the internal pull-up holds it high, so a switch to ground can pull it to 0.

| What you typed or saw | What it means |
|---|---|
| `P2 = 0xFF;`, `SW = 1;` | Write 1s so Port 2 and P3.2 can be used as inputs (they are FFH after reset too) |
| `P1 = P2;` | **Byte I/O**: all 8 switch states copied to the 8 LEDs at once |
| `sbit SW = P3^2;`, `LED = SW;` | **Bit I/O**: names one pin and copies one bit |
| Keil Port 2 window, **Pins** row | The voltage on the pins; unticking a box acts like a closed switch |
| 0xF5 = 1111 0101 | P2.1 and P2.3 are 0 (switches closed); P1 gets the same value, so LEDs P1.1 and P1.3 light |
| 0x7E = 0111 1110 | P2.7 and P2.0 pressed |
| Pressed = 0, LED on = 0 | Active-low input and active-low LED, so each LED lights while its switch is pressed |
| Port 0 has no pull-ups | Its pins cannot go high by themselves; use P1–P3 or add 10 kΩ pull-ups |

## Try it

Make each LED **on when its switch is open** and off when pressed.

> [!answer]- Answer
> Invert the input: `P1 = ~P2;` and `LED = !SW;`. The circuit does not change.

## Viva questions

1. **How do you make an 8051 port pin an input?** Write 1 to it, then read it.
2. **Why does Port 0 need external pull-ups?** Its pins are open-drain: they pull low but cannot drive high.
3. **Value of all ports after reset?** FFH.
4. **What is `sbit`?** A Keil C51 keyword that names one bit of a bit-addressable SFR, e.g. `sbit LED = P1^0;`.
5. **Why is a pressed switch read as 0?** It connects the pin to ground, overriding the pull-up.
6. **Two alternate functions of Port 3?** P3.0 RXD and P3.1 TXD; also INT0, INT1, T0, T1, WR, RD.
7. **Byte I/O versus bit I/O?** Byte I/O uses all 8 pins of a port; bit I/O uses one pin.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 4 (I/O port programming) and Ch. 7 (bit-wise I/O in C) (verify).
- Microchip (Atmel), *AT89C51* datasheet, port pin descriptions (internal pull-ups on P1–P3; Port 0 open drain).
