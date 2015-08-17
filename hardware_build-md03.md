# How to populate the MD03 Print.

## Introduction

This is the MD03 Print:
http://multidisplay.googlecode.com/svn/pictures/pcb-pics/md33_3d.png

The print has a 8 channel typK sensor, a rpm meter, provides 6 VDO sensing channels and 2 pressure sensors.

## Details

You can find all the information inside the Target File:

http://multidisplay.googlecode.com/files/MD03_02.T3001

The latest Version: (2nd Edition):

http://multidisplay.googlecode.com/files/MD03_03.T3001

Please also use this to create the Layout for etching!

**Please read the [RPM Measurement](RPM) section first, so you choose the
right values for your engine!**

Circuit diagram with polarity markings:
![pcb scheme](http://mycorrado.de/public/md/md03-aufbau.jpg)


## Partlist

### Positions

Top:
http://multidisplay.googlecode.com/svn/pictures/pcb-pics/md33_Stop.png

### Partlist

<table>
  <tr><td>Amount</td><td>Name</td><td>Value</td><td>Body</td></tr>
  <tr><td>2</td><td>C1,C2</td><td>1µF</td><td>C_RM5,08</td></tr>
  <tr><td>1</td><td>C3</td><td>47nF</td><td>6X10R7,62</td></tr>
  <tr><td>1</td><td>C4</td><td>22µF</td><td>C_ELKO_RM2_DM5</td></tr>
  <tr><td>1</td><td>C5</td><td>0,1µF</td><td>C_ELKO_RM2,54_DM6</td></tr>
  <tr><td>1</td><td>D1</td><td>1N4148</td><td>DO35</td></tr>
  <tr><td>1</td><td>IC1</td><td>LM2907(DIL8)</td><td>DIL8</td></tr>
  <tr><td>1</td><td>IC2</td><td>74HC4051N</td><td>DIL16</td></tr>
  <tr><td>1</td><td>IC3</td><td>LTC1050CN8</td><td>DIL8</td></tr>
  <tr><td>1</td><td>K1</td><td>IO</td><td>1X03</td></tr>
  <tr><td>2</td><td>K3,K11</td><td>Power</td><td>1X02</td></tr>
  <tr><td>1</td><td>K6</td><td>SignalIn</td><td>1X08_BUCHSE</td></tr>
  <tr><td>1</td><td>K7</td><td>Ground</td><td>1X08_BUCHSE</td></tr>
  <tr><td>1</td><td>K8</td><td>ADW1</td><td>1X08</td></tr>
  <tr><td>1</td><td>K9</td><td>ADW2</td><td>1X08</td></tr>
  <tr><td>1</td><td>K10</td><td>IO</td><td>1X06</td></tr>
  <tr><td>1</td><td>K12</td><td>AD</td><td>1X02</td></tr>
  <tr><td>1</td><td>KL1</td><td>VD01</td><td>KLEMME2</td></tr>
  <tr><td>1</td><td>KL2</td><td>VDO2</td><td>KLEMME2</td></tr>
  <tr><td>1</td><td>KL3</td><td>VDO3</td><td>KLEMME2</td></tr>
  <tr><td>1</td><td>KL4</td><td>VDO4</td><td>KLEMME2</td></tr>
  <tr><td>1</td><td>KL5</td><td>VDO5</td><td>KLEMME2</td></tr>
  <tr><td>1</td><td>KL6</td><td>VDO6</td><td>KLEMME2</td></tr>
  <tr><td>1</td><td>KL7</td><td>MPX</td><td>KLEMME4</td></tr>
  <tr><td>1</td><td>KL9</td><td>Other</td><td>KLEMME4</td></tr>
  <tr><td>2</td><td>R1,R2</td><td>22K</td><td>0207_MET</td></tr>
  <tr><td>1</td><td>R3</td><td>470</td><td>0207_MET</td></tr>
  <tr><td>1</td><td>R4</td><td>133k</td><td>0207_MET</td></tr>
  <tr><td>1</td><td>R5</td><td>10K</td><td>0207_MET</td></tr>
  <tr><td>1</td><td>R6</td><td>100</td><td>0207_MET</td></tr>
  <tr><td>1</td><td>R7</td><td>9k</td><td>0207_MET</td></tr>
  <tr><td>1</td><td>R8</td><td>2K</td><td>VISHAY_64W</td></tr>
  <tr><td>6</td><td>R9,R10,R11,R12,R13,R14</td><td>220</td><td>0207_STEHEND_MET</td></tr>
  <tr><td>1</td><td>T1</td><td>BC557B</td><td>TO92</td></tr>
  <tr><td>1</td><td>T2</td><td>LM35DZ</td><td>TO92</td></tr>
</table>

## Assembly

small pieces:
 http://lh6.ggpht.com/_06lZfFsoZas/Stin--7qTzI/AAAAAAAAEak/KKooEFFjr24/s288/161020092213.jpg
 
rpm circuit:
 http://lh4.ggpht.com/_06lZfFsoZas/StioARWiXvI/AAAAAAAAEas/qR2vO-MyWhA/s288/161020092216.jpg
 
headers and typK:
 http://lh6.ggpht.com/_06lZfFsoZas/StioBFi5KBI/AAAAAAAAEaw/AKOlaZby38Q/s288/161020092217.jpg
 
Top finished
 http://lh3.ggpht.com/_06lZfFsoZas/StioB2E7XzI/AAAAAAAAEa0/UnfituA3qv8/s400/161020092219.jpg

Stacked with the MD02 Interface print:
 http://lh4.ggpht.com/_06lZfFsoZas/StioC6aYvwI/AAAAAAAAEa4/Jiq4CYh-75k/s400/161020092220.jpg
(END)
