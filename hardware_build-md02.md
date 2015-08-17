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

<table>
  <tr><td>Amount</td><td>Name</td><td>Value</td><td>Body</td><td>Layer</td></tr>
  <tr><td>1</td><td>C1</td><td>470µF</td><td>C_ELKO_RM5,08_DM10</td><td>top</td></tr>
  <tr><td>3</td><td>C2,C3,C4</td><td>100NF</td><td>C_RM5,08</td><td>top</td></tr>
  <tr><td>1</td><td>D1</td><td>CS1</td><td>1206</td><td>top</td></tr>
  <tr><td>5</td><td>D2,D3,D4,D5,D6</td><td>SMD LED</td><td>1206</td><td>top</td></tr>
  <tr><td>2</td><td>IC1,IC2</td><td>MCP3208</td><td>DIL16</td><td>top</td></tr>
  <tr><td>1</td><td>IC6</td><td>PCF8574P</td><td>DIL16</td><td>top</td></tr>
  <tr><td>1</td><td>K1</td><td>V1</td><td>RJ45_GESCHIRMT_LIEGEND_NIEDRIG</td><td>top</td></tr>
  <tr><td>1</td><td>K2</td><td>MCP_2</td><td>1X08_BUCHSE</td><td>bottom</td></tr>
  <tr><td>1</td><td>K3</td><td>MCP_1</td><td>1X08_BUCHSE</td><td>bottom</td></tr>
  <tr><td>1</td><td>K4</td><td>IO</td><td>1X06_BUCHSE</td><td>bottom</td></tr>
  <tr><td>1</td><td>K5</td><td>5V</td><td>1X04_BUCHSE</td><td>bottom</td></tr>
  <tr><td>1</td><td>K6</td><td>GND</td><td>1X04_BUCHSE</td><td>bottom</td></tr>
  <tr><td>6</td><td>R1,R2,R3,R4,R5,R6</td><td>150</td><td>1206</td><td>top</td></tr>
</table>

## Assembly
SMD:
 http://lh4.ggpht.com/_06lZfFsoZas/Stinzy3I7vI/AAAAAAAAEcA/Lox73ci0WYM/s288/161020092203.jpg

*WARNING, do not assemble the bottom 3 SMD Leds & Resistors! They are wired on MD03 to the Multiplexer, if the Leds are connectet the Multiplexer does not work properly!


Top finished
 http://lh6.ggpht.com/_06lZfFsoZas/Stin7DbhnmI/AAAAAAAAEaU/ZE25E1fvQRw/s400/161020092209.jpg

Bottom finished:
 http://lh6.ggpht.com/_06lZfFsoZas/Stin8DR5lWI/AAAAAAAAEaY/WLRd7qFpwNM/s400/161020092210.jpg
(END)
