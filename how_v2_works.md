# Introduction 

The multidisplay consists off 3 pcb´s and a Seeeduino Mega.

The MD01 pcb with the Seeduino Mega is the "Brain" where also the LCD and so on are connected.

The MD03 with the MD02 on top is where all the Sensors get connectet. 

The MD01 and the MD02 are connected with a RJ45 cable


# Main print, MD01 & Seeeduino Mega 

[[img/mainprint_V2.png]]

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

[[img/interface_V2.png]]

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

### Connections

MCP3208/1:

|1|VDO 1|
|---|:----|
|2|VDO 2|
|3|VDO 3|
|4|VDO 4|
|5|VDO 5|
|6|VDO 6|
|7|Boost 1 (MPX4250AP)|
|8|Boost 2 (MPX4250AP)|

MCP3208/2:

|1|Input from LTC1050|
|---|:-----------------|
|2|Input from LM35   |
|3|Lambda            |
|4|RPM (LM2907)      |
|5|LMM               |
|6|Throttle          |
|7|Open              |
|8|Open              |

PCF8574:

|1|74HTC4051 S0|
|---|:-----------|
|2|74HTC4051 S1|
|3|74HTC4051 S2|
|4|MCP3208/1 CS|
|5|MCP3208/2 CS|
|6|Open        |
|7|Open        |
|8|Open        |

Interface

|1|5V|
|---|---|
|2|SDA|
|3|SCL|
|4|DOUT|
|5|DIN|
|6|CLK|
|7|GND|
|8|GND|
(Ground over Shield)

