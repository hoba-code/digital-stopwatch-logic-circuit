# Digital Stopwatch (Microcontroller-Free Hardware Project)

A fully functional **Digital Stopwatch** built purely using discrete digital logic ICs—with no microcontroller—as part of the Digital Logic Design coursework in Mechatronics Engineering at the **Egyptian Academy for Engineering and Advanced Technology (EAEAT)**.

## Features
- **Accurate Timekeeping:** Counts minutes and seconds using cascaded decade counters.
- **No Microcontroller:** Implemented strictly with combinational and sequential logic ICs.
- **Start / Pause / Reset Control:** Controlled via logic gating and flip-flop state handling.
- **Simulation & Hardware:** Designed and verified in **NI Multisim** before full breadboard assembly.

## Components Used
- **NE555 Timer IC** (Clock pulse generator)
- **74LS90D** (Decade counters)
- **74LS47D / 74LS48D** (BCD to 7-Segment decoders)
- **74LS74D / 74LS74N** (Dual D Flip-Flop for Start/Pause control)
- **74LS08D & 74LS32D** (AND / OR logic gates for reset & gating logic)
- **7-Segment Displays** (Common Anode / Common Cathode setup)
- Breadboards, jumper wires, resistors, capacitors, push buttons, and 5V DC power supply

## Repository Contents
- `/simulation` — NI Multisim schematic file (`.ms14`)
- `/media` — Photos/videos of the working breadboard prototype and simulation screenshots

## Team Members (Group 2)
- **Mohab Hesham**
- **Ahmed Hassanin**
- **Amr Ibrahim**
- **Mohamed Moamen**