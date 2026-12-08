---
title: PCB Design
---

## Overview

**Sidra Elsaady| Team 202 Weather Gadget | Revision L.1**


## PCB layout

### Front

![Front layout showing component placement, top copper, silkscreen, and the board outline](sidrapcbfront.png)

### Back

![Back layout showing bottom copper, silkscreen, and the board outline as viewed from the back](sidrapcbback.png)

## Raw PCB 
(ADD PHOTO)

#### Finished PCB (After Soldering and Testing)

![Finished PCB front](FINISHED_FRONT.jpg)
![Finished PCB back](FINISHED_BACK.jpg)

## As Built Changes

The board was built from the Revision L.1 design with these changes, made during assembly and testing:

- **Sensor (U3):** The SHT31-ARP-B was not installed.A photoresistor wired from TP4 to GND, with R2 (10 kΩ to +5VA) as its pull Up, is used as a stand in sensor.
- **Op amp (U4):** The MCP6001T stopped working after a bad solder joint on the L7805 let the 5 V rail rise to about 8.5 V, and pad 2 lifted while I was removing it. An MCP6002-I/P on a small protoboard replaces it, wired to the board's test points and remaining U4 pads.
- **Team UART:** The UART to Zander's hub board was moved from the ribbon connector J2 to the spare GPIO header J4 (pin 1 = TX on RC4, pin 2 = RX on RC5), with ground shared through J2 pin 8.

These changes are discussed further on the Hardware V2.0 page.


## Downloads

| File | Contents |
| --- | --- |
| [PCB layout PDF](SidraElsaady202_PCB_Layout.pdf) | Front and back views in one document |
| [Editable KiCad project ZIP](finalkicaddec.zip) | Schematic, PCB, project settings, and custom libraries. Extract and open `Revision-L.kicad_pro` in KiCad 10. |
| [Gerber and drill ZIP](gerberfilestest2.zip) | Fabrication files for both copper layers, solder mask, silkscreen, and board outline, with separate plated and unplated drill files |
| [KiCad DRC confirmation](finaldrccheck.pdf) | The full PCB and Design Rules Checker results in one screenshot |

## Verification

I brought the board up one section at a time, checking each with a multimeter before moving on:

1. **Power input:** With the 9 V adapter connected, the 5 V rail first measured about 8.5 V because of a bad solder joint on the L7805. After I reflowed the regulator, TP1 (+5V) measured 5 V.
2. **Shorts check:** With the power off, there was no short between +5VA and GND, and the decoupling capacitors' solder joints were checked for continuity.
3. **Analog path:** After the op amp replacement, TP5 (op amp output) followed TP4 (input), reading about 5 V with the input tied high and about 0 V with it tied low.
4. **Microcontroller:** The Curiosity Nano was programmed through MPLAB X and printed ADC readings and button presses to the USB serial port.
5. **Team connection:** The board sent 'TOD,DAY' / `TOD, NIGHT' messages over UART to Zander's hub board.

