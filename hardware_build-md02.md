# How to populate the MD02 Print.

## Introduction

This is the MD02 Print:
http://multidisplay.googlecode.com/svn/pictures/pcb-pics/md23_3d.png

The Print has 2x8 Analog Inputs and 6 I/O Lines what makes it like a interface print

## Details

You can find all the information inside the Target File:

http://multidisplay.googlecode.com/files/MD02_02.T3001

The latest Version: (2nd Edition):

http://multidisplay.googlecode.com/files/MD02_03.T3001

Please also use this to create the Layout for etching!

Circuit diagram with polarity markings:
![pcb scheme](http://mycorrado.de/public/md/md02-aufbau.jpg)

## Positions

Top:
http://multidisplay.googlecode.com/svn/pictures/pcb-pics/md23_Stop.png

**WARNING, do not assemble the bottom 3 SMD Leds & Resistors! They are wired on MD03 to the Multiplexer, if the Leds are connectet the Multiplexer does not work properly!**


Bottom:
http://multidisplay.googlecode.com/svn/pictures/pcb-pics/md23_Sbot.png
(attention, this view is "through", not flipped like it would be in real!) 


### Partlist

Amount|Name|Value|Body|Layer|
|-----|---|----|---|----|
|1     |C1  |470µF|C\_ELKO\_RM5,08\_DM10|top  |
|3     |C2,C3,C4|100NF|C\_RM5,08|top  |
|1     |D1  |CS1  |1206|top  |
|5     |D2,D3,D4,D5,D6|SMD LED|1206|top  |
|2     |IC1,IC2|MCP3208|DIL16|top  |
|1     |IC6 |PCF8574P|DIL16|top  |
|1     |K1  |V1   |RJ45\_GESCHIRMT\_LIEGEND\_NIEDRIG|top  |
|1     |K2  |MCP\_2|1X08\_BUCHSE|bottom|
|1     |K3  |MCP\_1|1X08\_BUCHSE|bottom|
|1     |K4  |IO   |1X06\_BUCHSE|bottom|
|1     |K5  |5V   |1X04\_BUCHSE|bottom|
|1     |K6  |GND  |1X04\_BUCHSE|bottom|
|6     |R1,R2,R3,R4,R5,R6|150  |1206|top 

## Assembly
SMD:
 http://lh4.ggpht.com/_06lZfFsoZas/Stinzy3I7vI/AAAAAAAAEcA/Lox73ci0WYM/s288/161020092203.jpg

*WARNING, do not assemble the bottom 3 SMD Leds & Resistors! They are wired on MD03 to the Multiplexer, if the Leds are connectet the Multiplexer does not work properly!


Top finished
 http://lh6.ggpht.com/_06lZfFsoZas/Stin7DbhnmI/AAAAAAAAEaU/ZE25E1fvQRw/s400/161020092209.jpg

Bottom finished:
 http://lh6.ggpht.com/_06lZfFsoZas/Stin8DR5lWI/AAAAAAAAEaY/WLRd7qFpwNM/s400/161020092210.jpg
(END)
