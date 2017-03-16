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
 Measure the real resistance of R6

  [[/img/cal01.png]]

 it should be 100, but you need to measure it at least down to 0.1 Ohm (like 99.5Ohms)

 - Step 2
 Calculate the total Value of R7 and R8(Potentiometer)

  [[img/cal02.png]]

 The calculation is simple: R7+R8 = (R6 * 95)-R6

 For our example: R7+R8 = (99.5 * 95)-99.5 = (9452.5)-99.5 = 9352.5

 So we need to set R7 and R8 to 9352.5 Ohms.

 - Step 3
 Set R7 and R8 to the calculated value.
 
  [[img/cal03.png]]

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

Connect all the sensors like described here: [[hardware_sensor_connection]]

## connect the actuators

Connect all the actuators like described here: [[hardware_actuator_connection]]

## connect bluetooth module

[[hardware_bluetooth_connection]]


Done!
