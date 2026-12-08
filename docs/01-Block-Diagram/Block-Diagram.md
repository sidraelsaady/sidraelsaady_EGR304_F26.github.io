---
title: Individual Block Diagram
---

# Individual Block Diagram

## Overview

This block diagram shows how my humidity sensing board is laid out and how it connects to the rest of Team 202's Environmental Monitoring Device. My board was designed to measure relative humidity and send the reading to Zander Boward's hub board, which shows it on the LCD. In the final build, a photoresistor stands in for the humidity sensor, and my board sends a time of day status to the hub based on the light level.

The dashed boxes show the two power levels on my board. The bottom box is the unregulated 9 V side and a 500 mA fast blow fuse protects everything after it. The L7805CV regulator sits across both boxes because it takes in 9 V and puts out a steady 5 V. 

The main signal path runs left to right across the top. The sensor block feeds an analog voltage into a Microchip op amp set up as a non inverting amplifier with a gain of about 1.03 which buffers the signal so the sensor isn't loaded down. A passive RC low pass filter with a cutoff around 16 Hz then cleans up noise before the signal reaches the ADC on pin RA0.

In the original design the sensor is a Sensirion SHT31-ARP-B, which outputs about 0.5 V at 0 %RH to 4.5 V at 100 %RH. Because we did not have solder paste to reflow its DFN package, the final build uses a photoresistor with a 10 kΩ pull-up in the sensor block instead: bright light gives a low voltage and darkness gives a high voltage. The op amp is an MCP6002-I/P on a protoboard, which replaced the original MCP6001 after it was damaged.

My board connects to Zander's hub over a 5 V UART at 9600 baud. The PCB has a 2x4 IDC ribbon header (J2) for this, with RX on pin 1, TX on pin 2 and ground on pin 8. In the final build, the UART runs through the spare GPIO header J4 instead: J4 pin 1 is TX (RC4), J4 pin 2 is RX (RC5), and ground is shared through J2 pin 8.

This subsystem is sensing only, so there's no actuator.

## Old lock Diagram

Old block Diagram

![Individual block diagram](Sidrablockdiagram.png)

## New block Diagram

![Individual new block diagram](SidraElsaadyfinaldec.drawio.png) 



## How Each Block Meets the Team Product Requirements

| Block | What it does | Requirement it supports |
|---|---|---|
| 9 V wall adapter + barrel jack | Supplies the board from a standard 9 V adapter | Course supply requirement, PR 1.5 |
| 500 mA fuse | Opens on a short circuit replaceable in clips | PR 6.1 (input current ≤ 1.5 A) |
| L7805CV 5 V regulator | Steady 5 V rail, with built in current limit and thermal shutdown | PR 6.2  |
| Sensor (SHT31-ARP-B, photoresistor in final build) | Converts the real world quantity into an analog voltage | PR 2.1 (the SHT31 is ±2 %RH, better than ±3 %RH) and the project's real-world signal requirement |
| Op amp (gain = 1.03) | Buffers the sensor so it isn't loaded, keeps the signal inside the 0-5 V ADC range | Project signal conditioning requirement |
| RC low-pass filter | Removes noise above about 16 Hz before the ADC | Project signal conditioning requirement, PR 2.4 (fast enough for a reading every 2 s) |
| Curiosity Nano (PIC18F57Q43) | Reads the ADC, makes the day/night decision, and sends messages to the hub | PR 2.4 (sends an update every second), course microcontroller requirement |
| UART link to the hub (J2 / J4) | Carries messages to Zander's hub board over the team's 5 V UART | PR 1.4 (team ribbon/UART standard) |
| Isolation jumpers (JP1, JP2, JP3, JP9) and test points | Let each section be disconnected and measured on its own | PR 2.5, PR 2.6 (test the board alone before connecting to the team) |
| Pushbutton (RB0) | User input with hardware debounce, resets the day/night | Debugging and user input |
| LEDs (power, heartbeat, debug) | Show power and program status | Debugging |

