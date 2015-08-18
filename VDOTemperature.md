# Introduction

Like for the Oil-pressure VDO Sensors are used.


# Details


The most common Sensors have a charactaristic like this:

|Temp (°C)|R(Ohm)|
|:---------|:-----|
|-30       |19149 |
|0         |3240  |
|30        |740   |
|40        |481   |
|50        |322   |
|60        |221   |
|70        |155   |
|80        |112   |
|90        |83    |
|100       |62    |
|110       |47    |
|120       |37    |
|130       |29    |
|140       |23    |
|150       |19    |
|160       |15    |

The lookup table:

```
 //Lookup Table for the VDOtemperature (22 Values) Its Calibration curve 92-027-006
 //from -30°C-180°C in steps of 10°C, the list is in 12Bit Digital Reading when supplyed with 5V and a 200Ohm Resistor in series 
 //(measuring the Voltage on the Sensor)
 //it has a decreasing Resistance with the Temperature
 const unsigned int tempVDOTemp[] PROGMEM = 
 { 
  4053,
  4019,
  3957,
  3857,
  3706,
  3497,
  3224,
  2893,
  2527,
  2150,
  1790,
  1471,
  1200,
  968,
  782,
  632,
  515,
  422,
  348,
  287,
  238,
  199
};
```

and the lookup function:

```
//Converts the ADW Reading into °C
int GetVDOTemp(int ADWreading)
{
  int LookedupValue;
  //This searches the 2 surrounding values, and then linear interpolates between them.
  for(int i = 0; i<22;i++)
  {
   if(ADWreading <= pgm_read_word(&tempVDOTemp[i]) && ADWreading >= pgm_read_word(&tempVDOTemp[i+1]))
   {
    LookedupValue = (i*10) + 10 - ((10L *(ADWreading - pgm_read_word(&tempVDOTemp[i+1]))) / ((pgm_read_word(&tempVDOTemp[i]) - pgm_read_word(&tempVDOTemp[i+1]))));
    break;
   }
  }  
 
  LookedupValue -= 30;   //must be reduced as the lookup table starts at -30°C.
 
  LookedupValue = constrain(LookedupValue,-40,999);    //Limits the Output to 999°C, so an open circuit gets detectet!
  
  return LookedupValue;
}
```