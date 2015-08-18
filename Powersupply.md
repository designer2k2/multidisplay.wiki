# Introduction

The powersupply for whole thing, transforms the ~12V into stable 5V.

# Details

First, the car has not 12V, there is more a 14.4V during driving, 8V while starting, -100V if a relay releases or 100V if a cable from the alternator is loose.
Then you have noise from the ignition, injectors and so on...

To survive this conditions only a 7805 will not do it!

So this will hopefully do it:

[[img/Supply01.gif]]

The Target Schematics can be downloaded here: [[Versorgung01.T3001]](files/Versorgung01.T3001)

  * L1 is ratet at 2A, to handle the current.
  * D1 is also ratet at 2A.
  * D2 like said above is a 20V zener diode.
  * C1 should be "ULTRA-LOW-ESR".
  * C3 is not a must, but not wrong if you use it :)
  * C2 is there becouse the datasheet from the 7805 wants it.
  * IC1 is a 7805 in a TO220 case. Will be mountet with a heatsink.

Depending on the current draw, the 7805 will need a different size heatsink

Im using this one:

[[img/170420091273_small.jpg]] [[img/170420091273_small.jpg]]
[[img/170420091278_small.jpg]] [[img/170420091278_small.jpg]]

looks big, but like here cut in half its only enough for 0,4A! Even the full one only suits 0,7A.

Im going to take some temperature measurements inside the case, just to make shure its not overheating or something...

Assembled in "fly-style" it looks like this:

[[img/170420091283_small.jpg]] [[img/170420091283_small.jpg]]
[[img/170420091284_small.jpg]] [[img/170420091284_small.jpg]]

After some Testing, the 7805 with its heatsink where replaced:

[[img/080520091562_small.jpg]]

now a DC/DC converter is in its place, needs MUCH less power and is not getting hot!

Sources for the DC/DC Converter:

http://www.recom-international.de/pdf/Innoline-2008/R-78xx-0.5.pdf

http://www.dimensionengineering.com/DE-SW050.htm
