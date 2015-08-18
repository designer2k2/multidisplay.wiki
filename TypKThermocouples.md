# Introduction

with a [74HCT4051](http://www.nxp.com/acrobat_download/datasheets/74HC_HCT4051_3.pdf)(ADMux) multiple sources can be switched. Followed by a [LTC1050](http://cds.linear.com/docs/Datasheet/1050fb.pdf) (OPAMP) what amplifies it 100times.
Read the Airtemp with a [LM35](http://www.national.com/ds/LM/LM35.pdf) for calibration.

Apply a factor of 0,2968 and a offset of -4,0491, will give you +-5°C up to 1200°C

Or make it with a Lookup Table. Im using a Lookup Table, more in the Details.


# Details

## Schematics

The Schematics: [[TypK_Mux2.T3001]](files/TypK_Mux2.T3001)

The Print in 3d:

[[img/TypKMux10_O.jpg]]

<table border='1'>
<blockquote><tr>
<blockquote><th>Pin</th><th>Signal</th>
</blockquote></tr>
<tr>
<blockquote><td>1</td><td>Analog Out</td>
</blockquote></tr>
<tr>
<blockquote><td>2</td><td>Ground</td>
</blockquote></tr>
<tr>
<blockquote><td>3</td><td>Ground</td>
</blockquote></tr>
<tr>
<blockquote><td>4</td><td>5V In</td>
</blockquote></tr>
<tr>
<blockquote><td>5</td><td>Select 2</td>
</blockquote></tr>
<tr>
<blockquote><td>6</td><td>Select 1</td>
</blockquote></tr>
<tr>
<blockquote><td>7</td><td>Select 0</td>
</blockquote></tr>
</table></blockquote>


The Print Buildup:

[[img/TypKMux10_B_O.jpg]]

[[img/TypKMux10_B_U.jpg]]

## Code

A LM35 provides the Temperature at the Connection. So we need to add the Typ K Temperature to get the Temperature at the end of the Sensor.

To Convert the Voltage from the Amp to °C it uses a Lookup Table:

```
 //Lookup Table for the TypK:
 //from 0-1350°C in steps of 50°C, the list is in µV according to that Temp.
 const unsigned int tempTypK[] PROGMEM = 
 { 
  0,
  2023,
  4096,
  6138,
  8138,
  10153,
  12209,
  14293,
  16397,
  18516,
  20644,
  22776,
  24905,
  27025,
  29129,
  31213,
  33275,
  35313,
  37326,
  39314,
  41276,
  43211,
  45119,
  46995,
  48838,
  50644,
  52410,
  54138
};
```

Now all it takes is to lookup the Values:

```
   Temp = ((5.0*read_adc(AGTPin))/4096.0)*10000;   //gets the Volts and makes µV out of it (100 is already added from the Amp)
   Temp = GetTypKTemp(Temp);                       //Converts the µV into °C 
   Temp += int(CalCaseTemp);                       //apply the Correction
```

The CalCaseTemp Function:

```

  //CaseTemp:
  CalCaseTemp = 500.0*AnaIn[CaseTempPin]/4096.0;  //thats how to get °C out from a LM35 with 12Bit ADW

```

and the Function:

```
//This converts the thermocouple µV reading into some usable °C
int GetTypKTemp(unsigned int microVolts)
{
  int LookedupValue;
  //This searches the 2 surrounding values, and then linear interpolates between them.
  for(int i = 0; i<tempTypKReadings;i++)
  {
   if(microVolts >= pgm_read_word(&tempTypK[i]) && microVolts <= pgm_read_word(&tempTypK[i+1]))
   {
    LookedupValue = ((i)*50) + ((50L *(microVolts - pgm_read_word(&tempTypK[i]))) / ((pgm_read_word(&tempTypK[i+1]) - pgm_read_word(&tempTypK[i]))));
    break;
   }
  }
   
  return LookedupValue;
 }
```

Thats all it takes :)
