# USB01

This small project was created in order to provide USB-power for Raspberry Pi's and for charging LiPo batteries.

Requirements:
* Being able to monitor output voltage and current consumption.
* Read key values on a small display and via MQTT (for instance using Home Assistant).
* Set display mode using a small push-button or MQTT.

Here is an overview of the project:
![Schematics](https://github.com/ralmaas/USB-Power/blob/main/Pictures/schematics.png)

In the final design I could not fit in the fifth USB connector, nor the banana plugs....

Here is a screen-dump of the KiCAD schematics.
![KiCAD schematics](https://github.com/ralmaas/USB-Power/blob/main/Pictures/Electronics.png)

PS: I could have designed a PCB for mounting the different modules, but ended up (for now) just using a perf-board.
## How does it work ?
The Wemos D1 is the main component in the design and it will configure the ADC to read data from the ACS758 Hall-sensor.
The ADC is configured in differential mode measuring the voltage from the ACS758 indicating current consumption - 40 mV/Amp
At zero current the output will be 1/2 the supply voltage and this output is measured against a resistor divider (R3/R4) that will always be at 1/2 supply voltage.

This voltage offset is then multiplied with a constant to get the actual mA readout.

Input 2&3 are used to measure the output voltage using the resistor divider (R1/R2) to get the voltage within the resolution of the ADC.

## Wemos D1 program
The Arduino sketch is designed around the following flow:
* Setup:
* Configure the ADC using I2C
* Configure the SSD1306 display using I2C
* Perform a small initialization routine to establish the "0mA" reference line. (The output of the ACS758 and the resistor-divider R3/R4 are not at the absolute same voltage readout).
* Connect to the WiFi network
* Connect to the MQTT server

Next up is the loop with the following main functions:
* Read out Voltage and Ampere
* Based on the display mode set - display the information
* Transmit MQTT data every 30 seconds
* If the correct MQTT command is received change the display mode
The display mode is one of six differnt modes:
* 0 Show alternating voltage and mA on the screen
* 1 Show a graph with max range of 500 mA
* 2 Show a graph with max range of 1 A
* 3 Show a graph with max range of 2 A
* 4 Show a graph with max range of 5 A
* 5 Show a graph with max range of 10 A
The mode is selected either using the push-button or transmitting a MQTT command.

Here is a picture of the front-panel with Display Mode set to 2.![Front Panel](https://github.com/ralmaas/USB-Power/blob/main/Pictures/display.png)
## To be done
* Enable all to work OK even if the WiFi is not available
* Configure OTA in order to do a faster reconfiguration of the Wemos D1

## View of the internals:
![Inside view...](https://github.com/ralmaas/USB-Power/blob/main/Pictures/picture.png)

## Home Assistant Integration
See separate page in this Wiki
[HASSIO Wiki](https://github.com/ralmaas/USB-Power/wiki/Home-Assistant)