## Overview

A power budget adds up the worst case current every part of my board can draw, so I can check that the regulator, the fuse, and the wall adapter are sized correctly and that nothing will overheat. This is Version 2, updated for the final build. I listed every part that draws current on the regulated +5 V rail. The Curiosity Nano, the photoresistor and its R2 pull up (the stand in for the SHT31-ARP-B humidity sensor), the MCP6002 op amp and its gain resistors, the three indicator LEDs, and the button pull up. Each value is the maximum current from the part's datasheet, or a worst case calculation for resistors and LEDs. I then added a 25 % safety margin and carried the result back to the +9 V input rail, where the L7805CV's own quiescent current is added.


![Power budget, page 1: summary and major components](finalpowerbudgetphoto1.png)

![Power budget, continued](finalpowerbudgetphoto2.png)


## Conclusions

From the final power budget:

* **+5 V rail:** the board draws at most 39.1 mA, or 48.9 mA with a 25 % margin. The L7805CV can supply 1.5 A leaving  1.45 A unused so the regulator is far from its limit. The three LEDs are the largest load.
* **+9 V input:** including the L7805's 8 mA current, the board needs at most 58.9 mA from the wall adapter. The CUI SWI12-9-N-P5 is rated for 1.2 A, so it has plenty of headroom. (PR 6.1).
* **Fuse:** the 500 mA fuse is about 8.5× the worst case input current. It will not blow during normal operation, and it will still open on a short circuit.
* **Regulator heat:** the L7805 dissipates about 0.27 W. 
* **Total board power** is about 0.53 W from the 9 V supply.
* **UART level:** the team UART runs at 5 V, so the R4/R5 level shift divider is not needed. 
* **Final build changes:** swapping the SHT31 for a photoresistor swapping the single MCP6001 for the dual MCP6002 and leaving out R5 lowered the total by less than 1 mA. 
## Resources

The power budget is available as a [PDF download](finalpowerbudgetdecsubmission.pdf) and an [Microsoft Excel sheet](finalpowerbudgetdecsubmission.numbers)
