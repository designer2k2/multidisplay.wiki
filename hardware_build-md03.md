# How to populate the MD03 Print.

## Introduction

This is the MD03 Print:
[[img/md33_3d.png]]

The print has a 8 channel typK sensor, a rpm meter, provides 6 VDO sensing channels and 2 pressure sensors.

## Details

You can find all the information inside the Target File:

[MD03_02.T3001](files/MD03_02.T3001)

The latest Version: (2nd Edition):

[MD03_03.T3001](files/MD03_03.T3001)

Please also use this to create the Layout for etching!

**Please read the [RPM Measurement](RPM) section first, so you choose the
right values for your engine!**

Circuit diagram with polarity markings:
[[img/md03-aufbau.jpg]]


## Partlist

### Positions

Top:
[[img/md33_Stop.png]]

### Partlist

|Amount|Name|Value|Body|
|:-----|:---|:----|:---|
|2     |C1,C2|1µF |C\_RM5,08|
|1     |C3  |47nF |6X10R7,62|
|1     |C4  |22µF|C\_ELKO\_RM2\_DM5|
|1     |C5  |0,1µF|C\_ELKO\_RM2,54\_DM6|
|1     |D1  |1N4148|DO35|
|1     |IC1 |LM2907(DIL8)|DIL8|
|1     |IC2 |74HC4051N|DIL16|
|1     |IC3 |LTC1050CN8|DIL8|
|1     |K1  |IO   |1X03|
|2     |K3,K11|Power|1X02|
|1     |K6  |SignalIn|1X08\_BUCHSE|
|1     |K7  |Ground|1X08\_BUCHSE|
|1     |K8  |ADW1 |1X08|
|1     |K9  |ADW2 |1X08|
|1     |K10 |IO   |1X06|
|1     |K12 |AD   |1X02|
|1     |KL1 |VD01 |KLEMME2|
|1     |KL2 |VDO2 |KLEMME2|
|1     |KL3 |VDO3 |KLEMME2|
|1     |KL4 |VDO4 |KLEMME2|
|1     |KL5 |VDO5 |KLEMME2|
|1     |KL6 |VDO6 |KLEMME2|
|1     |KL7 |MPX  |KLEMME4|
|1     |KL9 |Other|KLEMME4|
|2     |R1,R2|22K  |0207\_MET|
|1     |R3|470  |0207\_MET|
|1     |R4|133k |0207\_MET|
|1     |R5|10K  |0207\_MET|
|1     |R6|100  |0207\_MET|
|1     |R7|9k   |0207\_MET|
|1     |R8|2K   |VISHAY\_64W|
|6     |R9,R10,R11,R12,R13,R14|220  |0207\_STEHEND\_MET|
|1     |T1  |BC557B|TO92|
|1     |T2  |LM35DZ|TO92|


## Assembly

small pieces:
[[img/161020092213.jpg]]
 
rpm circuit:
[[img/161020092216.jpg]]
 
headers and typK:
[[img/161020092217.jpg]]
 
Top finished
[[img/161020092219.jpg]]

Stacked with the MD02 Interface print:
[[img/161020092220.jpg]]
(END)
