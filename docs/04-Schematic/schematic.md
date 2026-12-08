# Schematics

![Humidity Sensing Subsystem schematic](Kicadhumiditypic.png)


- [Schematic PDF](KiCAD304_Humidity_SE.pdf)
- [Kicad project ZIP (includes custom symbol and footprint libraries)](SidraElsaady2.zip)
# Schematics


---
title: Schematics
---

# Schematics

![Humidity sensing subsystem schematic](SCHEMATIC_IMAGE.png)

* [Schematic PDF](KiCAD304_Humidity_SE.pdf)
* [KiCad project ZIP (includes custom symbol and footprint libraries)](SidraElsaady_KiCad_Final.zip)

## Overview

This is the full schematic for my humidity sensing board. I split it into five sections so it's easier to follow: Power Input, Amplified Analog Sensor, Microcontroller, Team Ribbon Connector & UART, and Debug. The PCB was fabricated from this schematic. A few parts were changed while building and testing the board, and those are listed under As Built Changes at the bottom of this page.

## How the Design Works and Meets Our Requirements

### Power Input

Power comes in from a 9 V wall adapter through a PJ-002A barrel jack. Right after the jack there's a 500 mA fast-blow fuse in a 5x20 mm holder, so if something shorts, the fuse blows and can be swapped out instead of damaging the board. My power budget shows the board draws about 59 mA at most from the adapter so the fuse has around 8 times headroom for normal use while keeping us well under the team's 1.5 A limit (PR 6.1).

The fuse feeds L7805CV, which turns the 9 V into a steady 5 V for the whole board. I used the 0.33 µF input and 0.1 µF output capacitors that its datasheet recommends. The L7805 also has built in current limiting and thermal shutdown. A green LED (D1) on the 5 V rail shows that the board has power.

### Amplified Analog Sensor

This is the main job of my board. The Sensirion SHT31-ARP-B puts out an analog voltage between 10 % and 90 % of its supply, which works out to about 0.5 V at 0 %RH and 4.5 V at 100 %RH. It's factory calibrated to ±2 %RH, which beats our ±3 %RH requirement (PR 2.1). Any small drift in the regulator cancels out instead of showing up as a humidity error. Jumper JP1 connects +5V to the sensor's +5VA rail, so the analog section can be disconnected for testing.

The sensor can only drive about 100 µA and 5 nF, so I send its output straight into a Microchip MCP6001 op amp before any filtering. The op amp is set up as a non inverting amplifier with a gain of about 1.03, set by R11 and R12 (1 + 330 Ω / 10 kΩ).

After the op amp, R3 (10 kΩ) and C6 (1 µF) form a low pass filter with a cutoff around 16 Hz. Humidity changes over seconds, so this cuts out electrical noise without slowing down real readings. The PIC easily gets a fresh value at least every 2 seconds (PR 2.4). Test points TP4, TP5 and TP6 let me measure the signal before the op amp, after it, and at the ADC input.

### Microcontroller

The Nano reads the filtered signal on RA0 using its 12 bit ADC. The sensor's temperature output is also routed to RA1 (and test point TP7).

The Nano gets its power from my 5 V rail through the VTG pin, with a 0.1 µF bypass capacitor (C3) right next to it. VOFF is tied to ground, which the Curiosity Nano user guide says you have to do when you power the board externally, so its own regulator turns off and doesn't fight mine. Jumper JP9 lets me disconnect the Nano from the board's 5 V if I need to. Pins I'm not using are marked as no connect.

### Team Ribbon Connector & UART

My board connects to Zander's hub board through a 2x4 IDC header (J2) using the class ribbon cable standard (PR 1.4). Pin 1 is my UART RX, pin 2 is my UART TX, and pin 8 is ground. Pins 3 through 7 aren't used.

Our team agreed on 5 V UART signals so no level shifting is needed. On the TX side, R4 (1.8 kΩ) is in series between the PIC and the connector to limit current. R5 was originally drawn as the bottom half of a 3.3 V divider. On the RX side, R6 is in series to protect the PIC pin. Jumpers JP2 and JP3 let me disconnect TX and RX from the ribbon, so I can test my board by itself before plugging into anyone else's (PR 2.5, PR 2.6). Test points TP8 and TP9 are on the ribbon side of each line.

### Debug

I added a few things to make testing easier. There's a yellow LED (D2) on RD0 for a heartbeat and a red LED (D3) on RD1 for debugging. There's also a pushbutton (SW1) on RB0 with a 10 kΩ pull up (R9) and an RC debounce made from R10 (1 kΩ) and C7 (1 µF), so one press doesn't register as several. Ten test points cover the power rails, the raw, buffered and filtered sensor signal, the temperature output, and both UART lines, and an 8 pin header (J4) brings out spare GPIO pins (RC4–RC7, RE0, RE1, RF4, RF5) in case I need to add anything later.

### Component Ratings

Every part has a value and a rating listed. All capacitors are 50 V parts, well above the highest voltage on the board (about 12 V at C1 with a 9-12 V adapter). All resistors are 1/8 W with at least 50 % margin. The ones working hardest are the LED resistors, at about 30 mW each.

## As-Built Changes

The board was built from this schematic with these changes, made during assembly and testing. The schematic itself was not changed.

- **U3 (SHT31-ARP-B) was not installed.** Its DFN-8 package needs solder paste and a reflow oven, and we did not have solder paste. A photoresistor connected from TP4 to GND is used as a stand in sensor. R2, originally the sensor's RESET pull-up, is jumped to TP4 so it acts as the photoresistor's 10 kΩ pull-up to +5VA.
- **U4 was replaced with an MCP6002-I/P.** The MCP6001T stopped working after a bad solder joint on the L7805 let the 5 V rail rise to about 8.5 V and pad 2 lifted during removal. The MCP6002 is mounted on a protoboard and wired to U4's pads and test points. It uses the same R11/R12 gain resistors, and its unused second amplifier is tied off.
- **The team UART was moved to J4.** The final firmware sends 'TOD,DAY' / 'TOD,NIGHT' to Zander's hub board on J4 pin 1 (RC4, TX) and receives on J4 pin 2 (RC5, RX), with ground shared through J2 pin 8. The J2 path (RC2/RC3, R4, R6, JP2, JP3) is still on the board but is not used by the final firmware.
- **The LEDs (D1–D3) were not installed** for the final demo.


### Component Ratings

Every part has a value and a rating listed. All capacitors are rated at least 25 % above the voltage they'll see. All resistors are 1/8 W with at least 50 % margin. The ones working hardest are the LED resistors, at about 27 mW each.
