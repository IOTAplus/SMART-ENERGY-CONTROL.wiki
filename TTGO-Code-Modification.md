# Introduction

The TTGO code is made to communicate with the phone it receives and sends http request.
So it needs to connect to the Wifi and we have to make these and other settings in the code.

## Modifications
Let's go thrue the variable we have to change and the once we can change if we want.


### [The ACS.ino](https://github.com/IOTAplus/SMART-ENERGY-CONTROL/blob/main/TTGO/programm/ACS.ino)

In the file ACS.ino you see on the first line that you can change the pin if you connected it to another one or if you ouse another divice.
Choose the calibration factor after measuring the real current.

```//--------------------------------------------------------------------------------------------------------
//CHOOSE THE PIN YOU FINALLY CONNECTED. THE EXAMPLE IS ON A TTGO PIN=36 BUT IF YOU USE A ESP32 CHANGE IT TO THE ONE USED.
   int pin = 36;

// PLEASE MEASURE THE CURRENT WITH A DIFFEREN DEVICE AND COMPARE IT WITH THE OUTPUT Current: x mAmpere.
// CHOOSE THE RIGHT CALIBRATIONFACTOR TO GET THE RIGHT CURRENT AND POWER OUTPUT.
   double calibrationFactor = 1;

//---------------------------------------------------------------------------------------------------------
//---------------------------------------------------------------------------------------------------------
```

## [The JSONConverter_Mobile.ino](https://github.com/IOTAplus/SMART-ENERGY-CONTROL/blob/main/TTGO/programm/JSONConverter_Mobile.ino)

In this file between the lines 5 and 11 you can find the sensor String.
IF you have connected just one TTGO you can let it how it is. 
If you connect a second you you have to change it to make it on the Mobile app visible
as seperated device.

```
//--------------------------------------   //
// THE SENSOR NAME.CHANGE THE NAME IF YOU  //
// CONNECT VARIOUS TTGO SIMULTANIUSLY      //
//                                         //    
     String sensor = "TTGO-Relais";        //
//                                         //
//-----------------------------------------//
```

## [The JSONConverter_Mobile.ino](https://github.com/IOTAplus/SMART-ENERGY-CONTROL/blob/main/TTGO/programm/JSONConverter_Mobile.ino)

