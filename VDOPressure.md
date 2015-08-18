# Introduction

Oil-pressure is a important value, and to measure it just some parts are needed.


# Details

Sensor is a VDO 10Bar, whats basicaly a variable resistor.

See the datasheet: http://www.ljf-design.com/westfield/vdo_pressure_sensors.pdf

For the used 10Bar Sensor the chart is like following:

|Bar|R(Ohm)|
|:--|:-----|
|0  |10    |
|1  |31    |
|2  |52    |
|3  |71    |
|4  |90    |
|5  |107   |
|6  |124   |
|7  |140   |
|8  |156   |
|9  |170   |
|10 |184   |


The Lookup Table when a 200Ohm Resistor is used:
```
//Lookup Table for the Oilpressure: (12 Values)
 //from 0-10Bar in steps of 1Bar, the list is in 12Bit Digital Reading when supplyed with 5V and a 200Ohm Resistor in series 
 //(measuring the Voltage on the Sensor)
 //it has a increasing Resistance with the Pressure.
 const unsigned int tempVDOPressure[] PROGMEM = 
 {
  0 
  195,
  549,
  845,
  1073,
  1271,
  1427,
  1567,
  1686,
  1794,
  1881,
  1962
};
```

And the function to Convert it:

```
//Converts the ADW Reading into 0.1Bar (must be divided by 10 for Bar)
int GetVDOPressure(int ADWreading)
{
  int LookedupValue;
  //This searches the 2 surrounding values, and then linear interpolates between them.
  for(int i = 0; i<12;i++)
  {
   if(ADWreading >= pgm_read_word(&tempVDOPressure[i]) && ADWreading <= pgm_read_word(&tempVDOPressure[i+1]))
   {
    LookedupValue = ((i)*10) + ((10L *(ADWreading - pgm_read_word(&tempVDOPressure[i]))) / ((pgm_read_word(&tempVDOPressure[i+1]) - pgm_read_word(&tempVDOPressure[i]))));
    break;
   }
  }  
  
   LookedupValue -= 10;   //there is an offset of 10 due to my lazy coding

   LookedupValue = constrain(LookedupValue,0,999);    //Limits the Output to 99.9Bars, so an open circuit gets detectet!
 
   return LookedupValue;
}
```