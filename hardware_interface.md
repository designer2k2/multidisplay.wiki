This shows how to attach the LCD and the Buttons to the Multidisplay

# LCD

The LCD is attached on K9 on the MD01 Print

K7 gives the 5V Supply for the LCD Background, it is also PWM controlled.

### Pins on K9:

|Pin|Function|
|---|:-------|
|1  |Ground  |
|2  |5V      |
|3  |Contrast for the LCD|
|4  |LCD\_RS |
|5  |LCD\_Enable|
|6  |LCD\_DB4|
|7  |LCD\_DB5|
|8  |LCD\_DB6|
|9  |LCD\_DB7|

for more Information please see [LCD connection](LCD.md)

# Buttons / Shiftlight

The Buttons and the Shiftlight are attached on K8 on the MD01 Print,

###Pins on K8 (POTENTIAL ERROR: label on PCB v053 says K5 instead):

|Pin|Function|
|---|--------|
|1  |Ground  |
|2  |Button 1|
|3  |Button 2|
|4  |Ground  |
|5  |Shiftlight (5V)|

The Buttons should be wired so that they Pull to Ground!

You can get a maximum of 20mA for the Shiftlight, it is PWM controlled.