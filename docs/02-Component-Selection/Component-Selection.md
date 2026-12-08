---
title: Component Selection
---

# Component Selection

**Team 202: Environmental Monitoring Device**
**Sidra Elsaady: Humidity Sensing Subsystem (Sensor)**

This page compares at least three candidate solutions for each major block in my subsystem's block diagram, then gives the part I selected and why. Every selection below belongs to the Humidity Sensing Subsystem unless noted otherwise.

The Microchip PIC18F57Q43 Curiosity Nano was selected for us, so it does not get a selection table (it is still included in the power budget). Passives, connectors, pushbuttons, standard LEDs and fuses are excluded from the assignment.

## Final Major Components

This table lists the major components used in the final, as built version of my subsystem. Passives, connectors, pushbuttons, LEDs and fuses are not included.

| Block | Final Part | Manufacturer | Part Number | Notes |
|---|---|---|---|---|
| Microcontroller | PIC18F57Q43 Curiosity Nano | Microchip | DM164150 | Provided by the course, socketed on the PCB |
| Sensor (final build) | Photoresistor (light dependent resistor) | — | — | Stand in for the SHT31-ARP-B; measures light level for day/night |
| Sensor (original design) | Analog humidity/temperature sensor | Sensirion | SHT31-ARP-B | Designed in, but not installed (see Final Design Changes) |
| Op amp | Dual rail-to-rail op amp, PDIP-8 | Microchip | MCP6002-I/P | Replaced the MCP6001T-I/OT, mounted on a protoboard |
| 5 V regulator | 5 V 1.5 A linear regulator, TO-220 | STMicroelectronics | L7805CV | Unchanged |
| Power source | 9 V 1.2 A wall adapter | CUI Devices | SWI12-9-N-P5 | Unchanged |

**Final Design Changes**

The PCB was built from the schematic on the Schematic page, but three things changed during assembly and testing. Each one is explained in more detail in its section below.

- **Sensor:** The SHT31-ARP-B needs solder paste and a reflow oven, and we did not have solder paste, so a photoresistor is used as a stand in sensor (see section 1).
- **Op amp:** The MCP6001T stopped working after an overvoltage on the 5 V rail, so it was replaced with an MCP6002-I/P on a protoboard (see section 2).
- **Team UART:** The UART to Zander's hub board was moved from the ribbon connector J2 (RC2/RC3) to the spare GPIO header J4 (pins 1 and 2, RC4/RC5). On the PIC18F57Q43, only UART1 can put both TX and RX on port C, so UART1 is used for the team link and UART5 sends debug output to the Nano's USB port (see the pin table).

## Design Constraints Used to Judge Options

| Constraint | Value | Source |
|---|---|---|
| Microcontroller | PIC18F57Q43 Curiosity Nano, 12-bit ADCC on RA0 (ANA0) | Course requirement |
| Supply | 9 V DC wall adapter → barrel jack → 5 V linear regulator | Course requirement / PR 1.5 |
| Logic and sensor rail | 5 V (must never exceed 5.5 V at sensor pins) | PR 6.2 |
| Humidity range and accuracy | 0–100 %RH, ±3 %RH or better | PR 2.1 |
| Update rate | New reading at least every 2 s | PR 2.4 |
| Signal path | Real-world signal → conditioning (amplify/filter) → ADC | Project brief |
| Input current limit | ≤ 1.5 A | PR 6.1 |
| Assembly | Hand-solderable by the team | Assignment guidance / PR 5.1 |
| Availability | In stock at an authorized distributor at time of order | PR 5.2 |

*Prices are qty-1 prices from authorized distributors as of October 2026 and should be rechecked when ordering.*

---

---

## 1. Humidity Sensor — **Humidity Sensing Subsystem**

1. Sensirion SHT31-ARP-B analog humidity/temperature sensor

    ![SHT31-ARP-B](sht31-arp-b.jpg)

    * $5.00/each (Digi-Key)
    * [SHT31-ARP-B on Digi-Key](https://www.digikey.com/en/products/detail/sensirion-ag/SHT31-ARP-B/5872251)

    | Pros | Cons |
    |---|---|
    | ±2 %RH typical accuracy, which beats our ±3 %RH requirement (PR 2.1) | 2.5 × 2.5 mm DFN-8 package with no leads, so hand soldering needs extended pads, flux and a fine-tip iron (hot air is easier if available) |
    | Factory calibrated, so no humidity chamber is needed to calibrate it | Output can source/sink only ±100 µA, so it needs a high impedance op amp stage before the filter and ADC |
    | Ratiometric analog output (10–90 % of VDD) shares the same 5 V reference as the PIC ADC, so supply drift cancels out | Sensitive to heat from nearby parts, so it must be placed away from the L7805 regulator |
    | Runs on 2.4–5.5 V, so it works directly from our 5 V rail |  |
    | Low supply current (350 µA max) |  |
    | Analog output gives our subsystem a real signal-conditioning path (amplifier + filter + ADC)), as the project brief requires |  |
    | In stock at multiple authorized distributors |  |

1. Honeywell HIH-4000-001 analog humidity sensor

    ![HIH-4000-001](hih-4000-001.jpg)

    * $241.59/each (Digi-Key)
    * [HIH-4000-001 on Digi-Key](https://www.digikey.com/en/products/detail/honeywell-sensing-and-productivity-solutions/HIH-4000-001/859092)

    | Pros | Cons |
    |---|---|
    | 3-pin through-hole SIP package that is easy to hand solder | ±3.5 %RH accuracy does **not** meet our ±3 %RH requirement |
    | Designed for a 5 V supply (4–5.8 V), matching our rail | Very expensive for one sensor ($241.59 at Digi-Key), with one Digi-Key listing marked not available and a 99-week lead time at another distributor |
    | Near-linear analog voltage output that goes straight to the ADC | Needs temperature compensation in firmware for best accuracy, and we have no separate temperature reading |
    | Long industry track record with lots of example circuits | Larger, so it takes more space near the enclosure vent |

1. Custom: TE Connectivity HPP801A031 (HS1101LF) capacitive humidity sensor + 555 timer oscillator

    ![HS1101LF](hs1101lf.jpg)

    * about $9 in total
    * [HPP801A031 (HS1101LF) on Digi-Key](https://www.digikey.com/en/products/detail/HS1101LF/HS1101LF-ND/697731)

    | Pros | Cons |
    |---|---|
    | Through-hole leads that are easy to solder | Not factory calibrated; capacitance-to-RH conversion needs a curve fit and calibration with a reference hygrometer |
    | Frequency output can be measured with a PIC timer, which is immune to analog noise on the ribbon cable | Rated ±2 %RH for the sensor alone, but the full circuit's accuracy depends on our own oscillator and calibration, which makes PR 2.1 hard to verify |
    | Building the oscillator ourselves demonstrates custom circuit design | More parts (timer IC + precision resistors) and more board area |
    |  | Limited stock at major distributors at time of research |

**Choice:** Option 1: Sensirion SHT31-ARP-B

**Rationale:** The SHT31-ARP-B is the only option that meets the ±3 %RH accuracy requirement out of the box, because it is factory calibrated at ±2 %RH. Its ratiometric output scales with the same 5 V rail that the PIC ADC uses as a reference, so small regulator variations don't show up as humidity errors. The analog output also fits the course requirement to condition a real-world signal before digitizing it. The HIH-4000 is easier to solder, but it misses the accuracy spec and costs about 48 times as much on Digi-Key with very limited availability. The HS1101LF would need a calibration process we can't verify against PR 2.1. The main risk with the SHT31 is its small DFN package (0.5 mm pitch with a center pad). JLCPCB can fabricate pads at this pitch without trouble, but the part still has to be soldered by hand, which turned out to be the real problem (see below). 

**Final build:** The SHT31-ARP-B was not installed on the final board. It could not be soldered reliably with a soldering iron, and the lab had no paste for the reflow oven. To keep the analog signal path working, I used a photoresistor as a stand in sensor. It connects from the op amp input (TP4) to ground, and R2 (10 kΩ to +5VA, originally the sensor's RESET pull up) acts as its pull up. Bright light lowers its resistance and pulls the voltage down, and darkness raises it. The signal then goes through the same op amp, RC filter and ADC input as the original design. The firmware turns the reading into a day/night decision and sends 'TOD, DAY' or 'TOD, NIGHT' to the team hub. The SHT31 remains the recommended sensor for a future revision, mounted on a breakout board or soldered with hot air (see Hardware V2.0).

---

## 2. Signal Amplifier (Op Amp) — **Humidity Sensing Subsystem**

1. Microchip MCP6001T-I/OT single rail-to-rail op amp (SOT-23-5)

    ![MCP6001T-I/OT](mcp6001.jpg)

    * =$0.30/each
    * [MCP6001T-I/OT on Digi-Key](https://www.digikey.com/en/products/result?keywords=MCP6001T-I%2FOT)

    | Pros | Cons |
    |---|---|
    | Rail-to-rail input and output, so it passes the full 0.5–4.5 V sensor range on a single 5 V supply | SOT-23-5 is small (0.95 mm pitch) but still hand-solderable |
    | Very low quiescent current (100 µA typical, 170 µA max) | Only one amplifier per package, so a second filter stage would need another chip |
    | Runs on 1.8–6.0 V, so it works on our 5 V rail | 1 MHz GBW is more than enough here but limits reuse for faster signals |
    | Very high input impedance doesn't load the SHT31's ±100 µA output |  |
    | Same manufacturer as the PIC, with lots of application notes and a SPICE model |  |

1. Microchip MCP6002-I/P dual rail-to-rail op amp (PDIP-8)

    ![MCP6002-I/P](mcp6002.jpg)

    * = $0.45/each
    * [MCP6002-I/P on Digi-Key](https://www.digikey.com/en/products/result?keywords=MCP6002-I%2FP)

    | Pros | Cons |
    |---|---|
    | Same rail-to-rail performance and 100 µA per amplifier as the MCP6001 | Much larger footprint than SOT-23-5 |
    | Through-hole DIP package is the easiest to solder and can be socketed for replacement | Unused second amplifier must be tied off properly to avoid oscillation |
    | The second amplifier could build an active low-pass filter | Roughly doubles quiescent current if both amplifiers are powered |

1. Texas Instruments LM358P dual general-purpose op amp (PDIP-8)

    ![LM358P](lm358p.jpg)

    * = $0.35/each
    * [LM358P on Digi-Key](https://www.digikey.com/en/products/result?keywords=LM358P)

    | Pros | Cons |
    |---|---|
    | Very common and inexpensive, with many second sources | Output is **not** rail-to-rail; on a 5 V supply it only reaches about 3.5 V, so readings above roughly 75 %RH would clip |
    | Through-hole package that is easy to solder | Input common-mode range does not reach the positive rail |
    | Wide supply range (3–32 V) | Higher supply current (about 0.7 mA typical) than the MCP600x parts |

**Choice:** Option 1: Microchip MCP6001T-I/OT

**Rationale:** The amplifier has to pass the sensor's full 0.5-4.5 V output on a single 5 V supply without loading the sensor, which can only drive ±100 µA and 5 nF. The MCP6001's rail to rail input and output handles this, and its 170 µA max draw barely affects the power budget. I set it up as a non inverting amplifier with R11 = 330 Ω and R12 = 10 kΩ, which gives a gain of 1.03. That keeps the output just inside the rails, so it uses nearly the whole 0-5 V ADC range without clipping. The LM358 was rejected because its output tops out around 3.5 V, which would cut off the top quarter of the humidity range. The MCP6002 works the same way and is easier to solder, so I ordered it as the breadboard version and as a backup.

**Final build** The MCP6001 on the PCB was damaged when a bad solder joint on the L7805's ground leg let the 5 V rail rise to about 8.5 V, which is above the MCP6001's 6 V maximum. Pad 2 of the footprint also lifted while I was removing the damaged part. I replaced it with the MCP6002-I/P backup, mounted on a small protoboard and wired to the board's test points and remaining U4 pads, using the same R11/R12 gain resistors on the PCB. The unused second amplifier is tied off (+IN B to GND, −IN B to OUT B) so it can't oscillate.
 
---

## 3. Low-Pass Filter — **Humidity Sensing Subsystem**

The filter block is built from passives, which the assignment excludes. It is included here briefly because it is a block on my diagram.

1. Passive first-order RC filter (R3 = 10 kΩ, C6 = 1 µF, fc = 15.9 Hz)

    * = $0.10 in parts

    | Pros | Cons |
    |---|---|
    | Only two parts, no extra power draw | Only −20 dB/decade roll-off |
    | Humidity changes slowly (8 s response time), so a 16 Hz cutoff removes noise without hiding real changes | Output impedance of the RC slightly affects ADC acquisition time |
    | The capacitor also serves as the ADC's charge reservoir during sampling |  |

1. Active second-order Sallen-Key filter using the second half of an MCP6002

    * = $0.45 + passives

    | Pros | Cons |
    |---|---|
    | −40 dB/decade roll-off with low output impedance | More parts and tuning for little benefit on a slow signal |
    | Reuses the spare amplifier if the MCP6002 is chosen | Requires changing to a dual op amp |

1. Firmware-only filtering (moving average in the PIC, or the ADCC's built-in averaging mode)

    | Pros | Cons |
    |---|---|
    | No hardware cost; the ADCC can average automatically | Does not prevent aliasing of high-frequency noise picked up before the ADC |
    | Filter strength can be changed in code without a board revision | Doesn't satisfy the project's analog signal-conditioning requirement on its own |

**Choice:** Option 1 in hardware, plus Option 3 averaging in firmware.

**Rationale:** The RC filter is the simplest solution that removes noise well above the sensor's bandwidth. In the final firmware, each reading is the average of 16 ADC samples, which smooths the remaining noise and still updates once per second.

---

## 4. 5 V Voltage Regulator — **Humidity Sensing Subsystem power**

1. STMicroelectronics L7805CV 5 V linear regulator (TO-220)

    ![L7805CV](l7805cv.jpg)

    * $1.08/each (Digi-Key)
    * [L7805CV on Digi-Key](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805CV/585964)

    | Pros | Cons |
    |---|---|
    | 1.5 A output is far above our 49.7 mA budget (with 25% margin) | Needs about 2 V of headroom (dropout), so input must stay above 7 V |
    | Built-in short-circuit current limiting and thermal shutdown support PR 6.1 and PR 6.2 | Wastes (9 − 5) V × I as heat (about 0.27 W at our budget, so no heatsink is needed) |
    | Through-hole TO-220 is easy to solder and can take a heatsink | Quiescent current up to 8 mA |
    | Same regulator as the rest of Team 202, so spare parts and layouts are shared |  |

1. Texas Instruments LM2940CT-5.0 low-dropout regulator (TO-220)

    ![LM2940CT-5.0](lm2940.jpg)

    * $0.71/each at 1,000 units from TI (LM2940CT-5.0/NOPB); about 2.04 USD for one from Mouser
    * [LM2940CT-5.0 on Texas Instruments](https://www.ti.com/product/LM2940C)

    | Pros | Cons |
    |---|---|
    | Only about 0.5 V dropout, so it keeps working as a supply sags | Costs nearly twice as much as the L7805 when buying just one (about 2.04 USD vs 1.08 USD) |
    | Reverse-battery and overvoltage protection built in | Needs a large output capacitor (≥ 22 µF) with controlled ESR for stability |
    | 1 A output, also through-hole | Low dropout gives no benefit with a 9 V input |

1. STMicroelectronics LD1117V50 5 V LDO (TO-220)

    ![LD1117V50](ld1117v50.jpg)

    * $0.57/each (Digi-Key)
    * [LD1117V50 on Digi-Key](https://www.digikey.com/en/products/detail/stmicroelectronics/LD1117V50/1663515)

    | Pros | Cons |
    |---|---|
    | About 1 V dropout, at low cost | Only 800 mA output |
    | Same family as the LD1117V33 used on the team hub board | Different pinout from the 78xx (GND/OUT/IN), which is a common layout mistake |
    |  | Needs a 10 µF output capacitor for stability |

**Choice:** Option 1: STMicroelectronics L7805CV

**Rationale:** With a fixed 9 V input there is 4 V of headroom, so the L7805's 2 V dropout is not a limitation and the extra cost of an LDO buys nothing. Its built-in current limit and thermal shutdown directly support our safety requirements, and at our 49.7 mA budget it dissipates only about 0.27 W (about a 14 °C rise), so it needs no heatsink. Using the same regulator as the rest of the team also simplifies layout reviews and spare parts.

---

## 5. Power Source — **Humidity Sensing Subsystem power**

1. CUI Devices SWI12-9-N-P5 9 V 1.2 A wall adapter (5.5 × 2.1 mm plug)

    ![SWI12-9-N-P5](swi12-9.jpg)

    * =$17.59/each
    * [SWI12-9-N-P5 on Digi-Key](https://www.digikey.com/en/products/result?keywords=SWI12-9-N-P5)

    | Pros | Cons |
    |---|---|
    | Regulated 9 V output with plenty of current margin (1.2 A vs 59.7 mA needed) | Requires an outlet near the device |
    | Standard 5.5 × 2.1 mm center-positive plug | More expensive than smaller adapters |
    | Safety-certified supply from a reputable manufacturer | The course's PJ-002A jack has a 2.0 mm center pin, so the 2.1 mm plug fit must be checked before ordering |
    | No batteries to drain during long demos |  |

1. Bel Power Solutions  SWI6-9-N-P5 9 V 0.67 A wall adapter

    ![SWI6-9-N-P5](swi6-9.jpg)

    * $16.13/each (Digi-Key)
    * [SWI6-9-N-P5 on Digi-Key](https://www.digikey.com/en/products/detail/bel-power-solutions/SWI6-9-N-P5/5415074)

    | Pros | Cons |
    |---|---|
    | Still about 11 times the 59.7 mA my board needs | Less margin if the team ever powers more than one board from one adapter |
    | Smaller and slightly less expensive than the 12 W version | Requires an outlet |
    | Same plug and polarity |  |

1. Adafruit 248 6 × AA battery holder with 5.5 × 2.1 mm plug (=9 V)

    ![6xAA holder](6aa-holder.jpg)

    * $2.50/each + batteries
    * [Adafruit 6 × AA holder](https://www.adafruit.com/product/248)

    | Pros | Cons |
    |---|---|
    | Portable, matching the replaceable-battery goal in PR 1.3 | Voltage falls from about 9.6 V to 6 V as cells discharge, dropping below the L7805's ~7 V minimum input well before the cells are empty |
    | No mains wiring | Batteries are an ongoing cost |

**Choice:** Option 1: CUI Devices SWI12-9-N-P5 9 V 1.2 A wall adapter

**Rationale:** The course requires a 9 V supply through a barrel jack, and a regulated wall adapter keeps the L7805 input steady for accurate ratiometric readings. The 1.2 A rating leaves a large margin over my 59.7 mA draw and stays below the team's 1.5 A input limit (PR 6.1). A battery pack would drop below the L7805's dropout limit partway through discharge, which would cause the 5 V rail and the humidity reading to drift.

---



## Pin Table — PIC18F57Q43 Curiosity Nano (Final Firmware)

The firmware configures every pin directly in `main.c`. UART TX/RX are assigned with Peripheral Pin Select (PPS).

| PIC Pin | Nano Pin | Function | Connected To | Direction | Signal |
|---|---|---|---|---|---|
| RA0 | 43 | ANA0 (12-bit ADCC input) | Photoresistor - op amp (G = 1.03) - R3/C6 filter (TP6, HUM_ADC) | Input | Analog, 0–5 V |
| RB0 | 46 | Digital input | Pushbutton SW1 (R9 10 kΩ pull up, R10/C7 debounce) | Input | Digital, active low. Prints "button pressed" and resets the day/night calibration |
| RC4 | 11 | U1TX (UART1 transmit) | J4 pin 1 to Zander's hub RX | Output | 5 V UART, 9600 baud, sends 'TOD,DAY' / `TOD,NIGHT' once per second |
| RC5 | 12 | U1RX (UART1 receive) | J4 pin 2 ← Zander's hub TX | Input | 5 V UART, 9600 baud |
| RF0 | — | U5TX (UART5 transmit) | Nano on board debugger (USB virtual COM port) | Output | Debug output, 9600 baud |
| RF1 | — | U5RX (UART5 receive) | Nano on board debugger (USB virtual COM port) | Input | Debug, 9600 baud |
| RF3 | — | Digital output | Nano on board LED0 | Output | Heartbeat, toggles once per second |
| RA1 | 44 | Not used in final firmware | SHT31 T (temperature) output, sensor not installed | — | — |
| RC2 / RC3 | 7 / 8 | Not used in final firmware | Original ribbon UART path (R4 to JP2 to J2 pin 2, J2 pin 1 → JP3 → R6) | — | — |
| RD0 / RD1 | 20 / 21 | Not used in final firmware | Heartbeat and debug LEDs (D2/D3) | — | — |
| RC6, RC7, RE0, RE1, RF4, RF5 | 13, 19, 31, 32, 34, 35 | Spare GPIO | J4 pins 3–8 | — | — |
| GND | 52 | Ground | Board ground (J4 has no GND pin, so ground is shared through J2 pin 8 or TP2) | — | — |
| VTG | 51 | 5 V supply input | L7805CV output via JP9 | Power in | 5 V |
| VOFF | 55 | Disable on-board regulator | Tied to GND | — | Required when VTG is powered externally |

---

