---
id: serial-communication-practical
title: Serial Communication Between the 8051 and a PC
subject: embedded-systems
unit: 3
type: practical
practical: 11
syllabus: [UITIV-006, UDSIV-006]
status: draft
sources:
  - "Muhammad Ali Mazidi and Janice Mazidi, The 8051 Microcontroller and Embedded Systems, Pearson, Ch. 10 (verify)"
  - "Arm Keil, µVision User's Guide: Serial Windows in the simulator (keil.com)"
  - "Labcenter Electronics, Proteus help: Virtual Terminal (verify)"
---

## Aim

To configure the serial port (UART) of the 8051 for 9600 baud, 8 data bits, no parity, 1 stop bit, and to exchange data with a PC: the 8051 sends a message and then echoes back every character typed on the PC, also showing it on Port 1.

<!-- Covers syllabus Unit 3 practicals 1 (configure serial communication) and 2 (exchange serial data with a PC). -->

## Before the lab

- **Tools:** **Keil µVision 5** (C51), Xtal **11.0592 MHz**, with its **UART #1** serial window (enough to prove it works); **Proteus 8** with the **Virtual Terminal** instrument. On a real board: a MAX232 (or USB-to-TTL adapter) and a terminal program such as PuTTY or Tera Term.
- **Revise:** [[communication-interfaces]] (UART, baud rate, start and stop bits), [[8051-pins-and-ports]] (P3.0 RXD, P3.1 TXD), Timer 1 modes from [[8051-time-delay-programs]] and ASCII codes in [[8051-data-conversion]].
- **Know these registers:** **SCON** (serial control; TI = byte sent, RI = byte received), **SBUF** (serial buffer), **TMOD/TH1** (Timer 1 sets the baud rate).

## Diagram

```mermaid
flowchart LR
  accTitle: 8051 to PC serial connection
  accDescr: The 8051's TXD pin P3.1 goes to the receive input of the Virtual Terminal or PC, and the PC's transmit output goes to the 8051's RXD pin P3.0. On a real board a MAX232 or USB-to-TTL adapter sits between the 8051 and the PC. Both share ground.
  T[8051 TXD P3.1] --> R1[RXD of terminal / PC]
  T2[TXD of terminal / PC] --> R2[8051 RXD P3.0]
```

| Setting | Value | How |
|---|---|---|
| Baud rate | 9600 | Timer 1, mode 2 (auto-reload), TH1 = FDH |
| Frame | 8 data bits, no parity, 1 stop bit (8N1) | SCON = 50H (mode 1, receive enabled) |

## Steps

1. ==**Create project `serial`**== (practical 1 Steps 1–3, Xtal 11.0592).
   → **You should see:** Target 1 → Source Group 1.
2. ==**Write the UART set-up**== at the top of `main.c`. ⭐
   ```c
   #include <reg51.h>

   void uart_init(void)
   {
       TMOD = 0x20;          // Timer 1, mode 2: 8-bit auto-reload
       TH1  = 0xFD;          // 9600 baud at 11.0592 MHz
       SCON = 0x50;          // mode 1 (8-bit UART), REN = 1 (receive on)
       TR1  = 1;             // start Timer 1
   }
   ```
   → **You should see:** no error when saved.
3. ==**Add send and receive functions.**== ⭐
   ```c
   void send(unsigned char c)
   {
       SBUF = c;             // start sending
       while (TI == 0);      // wait until the byte has gone
       TI = 0;
   }

   unsigned char receive(void)
   {
       while (RI == 0);      // wait for a byte
       RI = 0;
       return SBUF;
   }

   void send_text(char *s)
   {
       while (*s) send(*s++);
   }
   ```
   → **You should see:** no error when saved.
4. ==**Add the main program**== and build (**F7**).
   ```c
   void main(void)
   {
       unsigned char c;
       uart_init();
       send_text("8051 READY\r\n");
       while (1) {
           c = receive();    // character from the PC
           P1 = c;           // show its ASCII code on Port 1
           send(c);          // echo it back
       }
   }
   ```
   → **You should see:** `"serial" - 0 Error(s), 0 Warning(s).`
5. ==**Test in the Keil simulator.**== Ctrl+F5, **View → Serial Windows → UART #1**, then F5. ⭐
   → **You should see:** `8051 READY` in the UART #1 window.
6. ==**Type in the UART #1 window**== (click inside it first), for example `Hi`.
   → **You should see:** `Hi` echoed, and Port 1 (Peripherals → I/O-Ports) showing 0x69 after the `i`.
7. ==**Build the Proteus circuit**==: AT89C51; from **Instruments**, a **VIRTUAL TERMINAL**; wire P3.1 (TXD) → terminal RXD and terminal TXD → P3.0 (RXD).
   → **You should see:** two crossed wires between the chip and the terminal.
8. ==**Set the terminal to 9600 8N1**== (double-click: Baud Rate 9600, Data Bits 8, Parity NONE, Stop Bits 1); load `serial.hex` (11.0592 MHz) and run.
   → **You should see:** a terminal window with `8051 READY`; typed characters echo back.

## Verify it worked

- The terminal shows `8051 READY` once after reset.
- Every character typed comes back, and Port 1 holds its ASCII code (A = 0x41, i = 0x69).

## Output

```output
Terminal (PC side):
8051 READY
Hi                     <- typed on the PC, echoed by the 8051

Port 1 after the last character 'i':  P1 = 0x69
```

<!-- For Prathamesh: verified by compiling the same program with SDCC and running it in the s51 simulator with
     its serial port connected to files: output "8051 READY\r\n" followed by the echoed input "Hi"; P1 = 0x69
     after the last character. Add a Proteus Virtual Terminal screenshot, with alt text. -->

## Common errors and fixes

| Message or symptom | Cause | Fix |
|---|---|---|
| Garbage characters on the terminal | Baud rate mismatch, or Xtal not 11.0592 MHz | Terminal 9600; Xtal 11.0592 in Keil and Proteus |
| Nothing at all on the terminal | TXD and RXD not crossed, or `TR1 = 1;` missing | P3.1 → terminal RXD; start Timer 1 |
| Only the first character is sent | `TI = 0;` missing, so the next wait ends at once and bytes overwrite | Clear TI after each byte |
| Program never reacts to typing | `SCON = 0x40` (REN = 0, receive off) | Use `SCON = 0x50` |
| Typing does nothing in Keil | UART #1 window not clicked, or program not running (F5) | Click inside the window while running |
| Terminal shows text on one line, no new lines | `\r\n` missing | End messages with `\r\n` |

## Journal

Write these in your journal:

- **Aim:** as above.
- **Requirements:** Keil µVision 5 (C51), Proteus 8 (Virtual Terminal), AT89C51, 11.0592 MHz; or a board with MAX232/USB-TTL and a PC terminal.
- **Diagram:** the TXD/RXD connection and the settings table (above).
- **Main steps:** `TMOD = 0x20`, `TH1 = 0xFD`, `SCON = 0x50`, `TR1 = 1`; send with `SBUF = c` and wait for TI; receive by waiting for RI and reading SBUF; echo and show on P1.
- **Output:** the terminal text and the P1 value.
- **Conclusion:** the 8051 UART was configured for 9600 baud 8N1 and exchanged data with the PC in both directions.

## Full configuration

> [!example]- Full program (reference)
> ```c
> #include <reg51.h>
>
> void uart_init(void)
> {
>     TMOD = 0x20;
>     TH1  = 0xFD;
>     SCON = 0x50;
>     TR1  = 1;
> }
>
> void send(unsigned char c)
> {
>     SBUF = c;
>     while (TI == 0);
>     TI = 0;
> }
>
> unsigned char receive(void)
> {
>     while (RI == 0);
>     RI = 0;
>     return SBUF;
> }
>
> void send_text(char *s)
> {
>     while (*s) send(*s++);
> }
>
> void main(void)
> {
>     unsigned char c;
>     uart_init();
>     send_text("8051 READY\r\n");
>     while (1) {
>         c = receive();
>         P1 = c;
>         send(c);
>     }
> }
> ```

## Why it works

==The 8051 UART sends and receives bytes serially through SBUF; Timer 1 in mode 2 sets the baud rate, and the TI and RI flags signal "sent" and "received".== Writing SBUF starts sending; reading SBUF collects a received byte.

| What you typed or saw | What it means |
|---|---|
| `TMOD = 0x20` | 0010 0000: Timer 1 (high nibble) in mode 2, 8-bit auto-reload; Timer 0 unused |
| `TH1 = 0xFD` | Baud = 11,059,200 ÷ 12 ÷ 32 ÷ (256 − TH1) = 28,800 ÷ 3 = **9600**; 256 − 3 = 253 = FDH. 11.0592 MHz is chosen because this divides exactly |
| `SCON = 0x50` | 0101 0000: mode 1 (start bit, 8 data bits, stop bit, rate from Timer 1) and REN = 1 (receive on) |
| `TR1 = 1` | Starts Timer 1, which clocks the UART |
| TI / RI | Set by hardware when a byte has been sent / received; cleared by your program |
| 9600 8N1 | 9600 bits per second, 8 data bits, no parity, 1 stop bit: both ends must match |
| `\r\n` | Carriage return (0DH) and line feed (0AH): start a new line on the terminal |
| P1 = 0x69 | ASCII code of `i`, the last character received (A = 41H) |
| Keil **UART #1** window | Keil's built-in terminal: shows what the 8051 sends and sends what you type |
| MAX232 / USB-TTL | Converts the 8051's 0/5 V levels to a PC's RS-232 (±12 V) or USB |

## Try it

Make the 8051 reply with the **uppercase** form of every lowercase letter typed.

> [!answer]- Answer
> Before `send(c);` add `if (c >= 'a' && c <= 'z') c = c - 32;` (or `c & 0xDF`). Typing `hi` returns `HI`.

## Viva questions

1. **What is the baud rate?** The number of signal bits sent per second, for example 9600.
2. **Why is an 11.0592 MHz crystal used for serial communication?** It divides exactly to standard baud rates (TH1 = FDH for 9600).
3. **What is the use of SBUF?** Writing it sends a byte; reading it gets the received byte.
4. **What do TI and RI indicate?** TI: transmission complete; RI: a byte has been received. Both must be cleared by software.
5. **Which timer and mode set the baud rate?** Timer 1, mode 2 (8-bit auto-reload).
6. **Why is a MAX232 needed with a real PC serial port?** To convert between the 8051's TTL levels (0/5 V) and RS-232 levels (±12 V).
7. **What is 8N1?** 8 data bits, no parity, 1 stop bit.

## Sources

- Muhammad Ali Mazidi and Janice Mazidi, *The 8051 Microcontroller and Embedded Systems*, Pearson, Ch. 10, "8051 serial port programming" (verify).
- Arm Keil, *µVision User's Guide*, Serial Windows in the simulator (keil.com).
- Labcenter Electronics, *Proteus* help, Virtual Terminal instrument (verify).
