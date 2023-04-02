# Circuit block diagram

![Circuit block diagram](./images/Diagrama de bloques(v1).png)

## Table of circuit parts

|ID|Name                 |Description(use)                   |
|--|---------------------|-----------------------------------|
|1 |Input Voltage        |Charge port(5v)                    |
|2 |BMS		         |Battery Management system          |
|3 |Battery Pack         |10 cells with 1.2v, 2.5A each      |
|4 |USB hub	         |4 USB ports                        |
|5 |Screen               |5in HDMI Display (800x480px)       |
|6 |Boost-converter      |Elevate 1.2v to 5v                 |
|7 |SBC                  |Raspberry Pi Zero                  | 
|8 |MCU                  |Voltage output control             |
|9 |Buck-Boost converter |Voltage output(IC)                 |
|10|Voltage output       |Voltage output(range to be defined)|
|11|Exposed pins         |Access to GPIO and Buses           |

