# Introduction 

The multidisplay consists off 3 pcb´s and a Seeeduino Mega.

The MD01 pcb with the Seeduino Mega is the "Brain" where also the LCD and so on are connected.

The MD03 with the MD02 on top is where all the Sensors get connectet. 

The MD01 and the MD02 are connected with a RJ45 cable


# Main print, MD01 & Seeeduino Mega 

https://multidisplay.googlecode.com/svn/pictures/mainprint_V2.png

## Supply 

12V Input

## USB 

The USB Port on the Seeeduino mega

## Bluetooth serial 

Bluetooth module connection, to communicate with the mUI app

## KL line 

KL line interface, commonly used by bosch motronics

## Speed sensor 

same as the RPM interface on the MD03, used to determine vehicle speed

It is a frequency to voltage converter

## N75 PWM 

PWM output with mosfet stage to drive the N75 valve used for boost regulation.

## LCD & LCD led 

8 Bit LCD Port and PWM background light

## Buttons 

4 Buttons, 2 are currently used to operate the multi display

## Shift led 

3 Stage shift light connection

# Interface print, MD02 & MD03 

https://multidisplay.googlecode.com/svn/pictures/interface_V2.png

## 7 Pin connection 

RJ45 connection to interface with the main print

## 74HCT4051 

Analog mux, used to switch between the 8 thermocouples

## LTC1050 

Amplifier for the thermocouples

## LM35 

Measure the temperature on the MD03, used for the ice point compensation for the thermocouple read in.

## VDO Resistors 

the VDO sensors need a resistor to make a voltage divider

## MCP3208 

Analog to digial converters for all the sensor signals

## PCF8574 

Port expander to generate additional I/O needed for the analog mux