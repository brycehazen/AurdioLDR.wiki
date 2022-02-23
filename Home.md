### Arduino mini pro takes LDR to controls Stepper motor. 

Made my wife an umbrella that detects direct sunlight to protect her plants. Started on a Arduino uno, but ended up using a pro mini.

## Parts: 
* HiLetgo FT232RL FTDI Mini USB to TTL Serial Converter Adapter Module
* ELEGOO 5 Sets 28BYJ-48 ULN2003 5V Stepper Motor
* ULN2003 Driver Board
* Uxcell a15071300ux0102 
* Pro Mini Atmega328P 
* QEBIDUM Mini Breadboard
* Coupling Coupler ( stepper to umbrella shaft)
* Meifan Large Rave Folding Hand Fan (the "umbrella" lol)

![Capture](https://user-images.githubusercontent.com/39276420/155247517-2f2b0fb2-ce60-47d9-a2f2-ce078cca5642.PNG)

```#include <Stepper.h>


const int stepsPerRev = 2048;
const int lightPin = A0;
int rotateOpen = 0;
int rotateClose = 0;
int rotateStart = 0;
int lightVal = 0; 
int motorSpeed=10;
int dt = 2;

Stepper stepperMotor(stepsPerRev, 8, 10, 9, 11);

void setup()
{
Serial.begin(9600);
stepperMotor.setSpeed(motorSpeed);
}

void loop(){
  lightVal=analogRead(lightPin); 
  Serial.println(lightVal);

  if (lightVal >= 600 && rotateStart == 0)
  {
    rotateOpen = (0.5 * stepsPerRev);
    stepperMotor.step(rotateOpen);
    rotateStart = 1;
    // delay(dt);
  }
  else if (lightVal <= 600 && rotateStart == 1)
  {
    rotateClose = (0.5 * -stepsPerRev);
    stepperMotor.step(rotateClose);
    rotateStart = 0;
   // delay(dt);
  }
}
```