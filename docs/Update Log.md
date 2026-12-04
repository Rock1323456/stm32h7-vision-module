### Update Log for Vision Board

## 26/11/2026
Began research on potential MCUs for the project. Settled on the STM32H723 as it had enough pins for the external RAM and flash along with other peripherials
Began STM32CubeMX pinout allocation
Began researh on potential external RAM solutions. Settled on 16MB of SDRAM in the W9825G6KH-6 package
Imported the MCU and the SDRAM into KiCad and began routing the schematic
Added initial MCU power and decoupling capacitors

![RAM Schematic1](./images/Initial%20RAM%20schematic.png)
![RAM Schematic2](./images/Initial%20RAM%20MCU%20schematic.png)

## 27/11/2026
Researched potential Flash ICs for the project. Settled on the W25Q128JVPIQ_TR IC and begain routing it in the schematic
Investigated a dual ideal diode ORing system for the Vbus and external 5V power inputs. This was rejected as it was more complex than required
Settled on two ORing Schottky diodes
![Rejected 5V Power Solution](./images/Rejected%205V%20Power%20Solution.png)

Added USB connector and ESD protection taken from a prior design
Began initial 3.3v mcu buck and camera LDO power schematics
![Initial Power Converters](./images/Initial%20Power%20Converters.png)

## 29/11/2026
Routed a power measurement IC using a shunt resistor
![Half Finished Schematic](./images/Half%20Finished%20Schematic.png)

Began initial attempt at RAM routing to MCU and settled with not rotating the MCU for ease of routing.
![Initial RAM Routing](./images/Initial%20RAM%20placements.png)

Tried a fixed LDO (DS8571-12S5) for the camera AVDD supply along with a NPN transistor status LED

## 30/11/2026
Began researching a micro SD card part and created a footprint
Worked on schematic with minor fixes

## 1/12/2026
Verified footprints for the SDRAM and added mounting holes.
Changed fixed AVD LDO to adjustable LDO to cover both 1.2V and 1.3V with the same part
Finalised Schematic
![Final Schematic](./images/Final%20Schematic.png)

## 2/12/2026
Imported schematic to PCB editor
![Initial Import to PCB Editor](./images/Initial%20Import%20to%20PCB%20Editor.png)

Placed and iterated rough placements on the 50x50mm board. Placed mounting holes in 30.5x30.5mm grid for potential future use in drone stackups
![Initial Rough Placements](./images/Initial%20Rough%20Placements.png)

Further iterated rough placements by moving SD card and SDRAM
![Reorganised rough placements](./images/Reorganised%20Rough%20Placements.png)

## 3/12/2026
Placed all components onto the board and began routing the SDRAM, flash, and OSC to the MCU with care taken to reduce difference in trace length
![RAM routing to MCU](./images/RAM%20routing%20to%20MCU.png)

## 4/12/2026
Begin routing power