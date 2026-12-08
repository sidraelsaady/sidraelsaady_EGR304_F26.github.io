---
title: Hardware V2.0
---

# Hardware V2.0

This page describes what I would change if I built a second version of my humidity sensing board. Every item comes from a problem I ran into while assembling, testing and connecting the Version 1 board to my team. The schematic below is the Version 1 design, and each section refers to the part of it that would change.

![Version 1 schematic](../04-Schematic/SCHEMATIC_IMAGE.png)

## 1. Sensor

**Problem:** My sensor comes in a 2.5 × 2.5 mm DFN-8 package with no leads and a ground pad underneath. It has to be reflowed with solder paste, and we did not have solder paste for the reflow oven, so the sensor was never installed. I had to use a photoresistor from TP4 to GND, with R2 as its pull up, as a stand in so the rest of the analog path could still be tested.

**V2.0 change:** Replace the bare DFN footprint with a header for a pre assembled SHT31 breakout board or keep the footprint and add a through hole header beside it so either option can be used. A breakout can be soldered with a regular iron and replaced without rework. 

## 2. Match the op amp footprint to a part we can solder and replace

**Problem:** U4 used a SOT-23-5 footprint for the MCP6001T. When the first op amp stopped working, removing it lifted pad 2 (GND), and the replacement had to be an MCP6002-I/P on a protoboard, wired to the board's pads and test points.

**V2.0 change:** Use an 8-pin DIP footprint with a socket for an MCP6002-I/P. A socketed through hole part can be swapped in seconds and won't damage the pads. Focusing on through hole parts instead of surface mounts wouldve made this easier.

## 3. Protect the analog rail from overvoltage

**Problem:** A bad solder joint on the L7805CV (U2) let the 5 V rail rise to about 8.5 V. Reflowing the regulator brought it back to 5 V, but the MCP6001 is rated for 6.0 V maximum and did not work afterward. Nothing on the board limited how high the rail could go.

**V2.0 change:** Add a diode from +5V to GND after the regulator so a fault clamps the rail instead of reaching the sensor, op amp and Nano. I would also add a series resistor so the clamp has something to work against. 

## 4. Match the team connector pinout and the UART pins

**Problem:** On J2, my board receives on pin 1 and transmits on pin 2. A ribbon cable connects pin 1 to pin 1 and pin 2 to pin 2 so the pinout has to be agreed on by the whole team, with one board's TX landing on the other board's RX. For the final demo, I moved the team UART to the spare header J4 (pins 1 and 2, RC4/RC5) to connect to Zander's hub board.

**V2.0 change:** Re check J2's pin assignment against the team block diagram before layout, and label TX and RX on the silkscreen next to the connector. Also, on the PIC18F57Q43, only UART1 can put both TX and RX on port C, so the UART pins should be checked against it before.

## 5. Add a ground pin to the spare GPIO header

**Problem:** J4 brings out eight spare GPIO pins but has no ground. When I used J4 for the team UART, ground had to come from a separate wire on J2 pin 8 or TP2.

**V2.0 change:** Make J4 a 1×10 header with GND and +5V at the ends so anything plugged into it has a reference and power on the same connector.

## 6. Remove parts the final design didn't need

**Problem:** R4 and R5 were drawn as a 5 V to 3.3 V divider for the UART, but the team UART runs at 5 V, so R5 was not needed. 

**V2.0 change:** Replace the divider with a single series resistor on TX. This simplifies the board

