---
title: Home
---

<div style="text-align: center;" markdown>

<h2>Sidra Elsaady Datasheet</h2>
<p>as part of</p>
<h1>Environmental Monitoring Device</h1>
<p>for</p>
<h3>Team 202</h3>
<p><b>Submission: </b>Final Report</p>

</div>

## Introduction

This datasheet documents the **Humidity Sensing Subsystem** I designed for Team 202's
Environmental Monitoring Device in EGR 304. It follows the design from block diagram to
component selection, schematic, power budget, and PCB, and then covers how the board was
actually built, tested, and what I would change in a second version.

## Project Summary

Team 202 is building an **Environmental Monitoring Device** a set of connected boards that
each measure part of the surrounding environment and report it to a central hub board with an
LCD display. Each teammate designs their own board, and the boards share data over UART.

My board was designed to measure **relative humidity**. In the original design, a Sensirion
SHT31-ARP-B analog sensor produces a voltage proportional to humidity, an MCP6001 op amp
buffers it, an RC low-pass filter removes noise, and the PIC18F57Q43 Curiosity Nano converts
it to a number with its 12-bit ADC.

During assembly, the SHT31's tiny DFN package couldn't be hand soldered reliably, so the
final build uses a **photoresistor** as a stand in sensor on the same analog signal path. The
original op amp was damaged during soldering and was replaced with an **MCP6002**. The PIC reads
the light level, decides whether it is day or night, and sends **'TOD,DAY'** or
**'TOD,NIGHT'**  to Zander hub board over UART once per second, where it is displayed.
The details of these changes are on the PCB Design and Hardware V2.0 pages. 

See the full system in our [team report](https://asu-egr304-2026-f-202.github.io/ASU-EGR304-2026-F-202/).

## My Contribution

I am responsible for the humidity sensing subsystem, from sensor selection through the
schematic, PCB, assembly, and firmware. Use the sections below to navigate:

- [Block Diagram](01-Block-Diagram/Block-Diagram/): how power and signals flow through my board
- [Component Selection](02-Component-Selection/Component-Selection/): the options I compared and why I chose each part
- [Bill of Materials](03-BOM/BOM/): parts list for the board
- [Schematic](04-Schematic/schematic/): the full KiCad schematic with PDF and project files
- [Power Budget](05-Power-Budget/Power-Budget/): current draw and regulator/fuse sizing
- [PCB Design](06-PCB-Design/PCB-Design/): board layout, fabrication files, photos, and verification
- [Hardware V2.0](07-Hardware-V2/Hardware-V2/): what I would improve in a second revision
- [Resources](08-Resources/Resources/): final MPLAB X code project and downloads
