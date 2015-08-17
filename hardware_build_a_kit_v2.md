# How to build / compile a kit

## Introduction

This should give a short guide how to make one MultiDisplay :)


## PCB assembly

How to make the PCB´s:


[Build the V2-MD01, the V2 main Print](hardware_build_v2-md01)

[Build the MD02, the interface Print](hardware_build-md02)

[Build the MD03, the sensor Print](hardware_build-md03)


## TypK circuit calibration

on the MD03 print the amplifier gain from the LTC1050 must be set to 95, but its easy to do :)

 - Step 1
 Measure the real resistance of R11

  http://lh5.ggpht.com/_06lZfFsoZas/StyjY2A9VAI/AAAAAAAAEds/Z0E7YJzeHs0/s800/cal01.png

 it should be 100, but you need to measure it at least down to 0.1 Ohm (like 99.5Ohms)

 - Step 2
 Calculate the total Value of R7 and R8(Potentiometer)

  http://lh3.ggpht.com/_06lZfFsoZas/StykmFlSxdI/AAAAAAAAEdw/Hwg7gl-mrFI/s800/cal02.png

 The calculation is simple: R7+R8 = (R11*95)-R11
 For our example: R7+R8 = (100*95)-100 = (9500)-100 = 9400

 So we need to set R7 and R8 to 9400Ohms.

 - Step 3
 Set R7 and R8 to the calculated value.
 
  http://lh6.ggpht.com/_06lZfFsoZas/StymXfZ0gzI/AAAAAAAAEd0/REBti-wZwOA/s800/cal03.png

 on IC3 (LTC1050) Pin 2 and Pin 6, marked red , you can measure R7 and R8. 

 The measurement must be done without the LTC1050 chip installed!!!

 So put your probes in Pin 2 and Pin 6, then take a screwdriver and adjust R8 (marked yellow)

 Adjust as close as you can to get the calculated value. 

 Done :)

## connect the LCD and the Buttons

Connect the LCD and the Buttons like described here: [[hardware_interface]]


## install the software V2

build and flash the software as its described here [[software_eclipse]]
or flash one of the prebuild images [V2FlashPrebuildImages]

## connect the sensors

Connect all the sensors like described here: [[hardware_sensor_conncetion|Connect the Sensors]]

## connect the actuators

Connect all the actuators like described here: [[hardware_actuator_connection|Connect the Actuators]]

## connect bluetooth module

[[hardware_bluetooth_connection|connect a bluetooth module]]


Done!
