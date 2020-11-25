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

## [The p.ino File](https://github.com/IOTAplus/SMART-ENERGY-CONTROL/blob/main/TTGO/programm/p.ino)

This file contains the initial method ```setup()``` and calls all the method in the files.

In this file between the lines 10 and 17 you can find the variable relayPin to define.
This project used pin 21. Change it to another one if you used another device or other pins.

```//---------------------------------------------//
// CHOOSE THE RIGHT PIN FOR THE RELAIS IF YOU  //
// CONNECTED ONE. IF NOT YOU WOULD STILL SEE   //
// THE ENERGY CONSUMPTION ON THE MOBILE APP    //
//                                             //               
            int relayPin = 21;                 //
//                                             //
//---------------------------------------------//
```
## [The data.ino File](https://github.com/IOTAplus/SMART-ENERGY-CONTROL/blob/main/TTGO/programm/data.ino)

You already did it. This is the last file to change settings.
* Set your Wifi name and password
* Change the Voltage if you use a different power source than 5V
* If your project is more for your home to realize your Smart Home ideas you can let the ```iotaPerWhPrice = "0";``` on 0
and you have later not to run the Python Wallet app.
If you choose a price above 0 you have to install the Python Wallet because the TTGO needs to know how many IOTAs arrived to the Python Wallet.
* The latest change is very important! Choose the right URL where you run keepy!  

```
//----------------------------------------------------------------------------------//
// HERE YOU HAVE TO SET YOUR WIFI PNAME AND PASSWORD                                 //
                  const char* ssid = "YOUR+SSID";                                    //                              
               const char* password = "YOUR+PASSWORD";                               //
//                                                                                   //
// HERE YOU CAN CHANGE THE VOLTAGE YOU ARE USING TO CALCULATE THE POWER WATT [W]     //
               double volt = 5;                                                      //
//                                                                                   //  
//                                                                                   //
// CHANGE HERE THE PRICE YOU WANT PER Wh IN IOTA                                     //
// IF IT IS AT 0 IT'S FOR FREE TO USE THE DEVICE AND YOU WILL BE ABLE TO USE IT      //
// JUST LIKE A SMART RELLAIS WITH WHERE YOU SEE THE CONSUMPTION OR YOU PUT AN AMOUNT // 
// HIGHER THAN 0 FOR EXAMPLE 1000 IOTA PER Wh BUT THAN YOU CAN JUST SWITCH ON THE    //
// RELLAIS IF YOU HAVE  ENOUGH IOTA ON THE GATEWAY PYTHON WALLET                     //
// put here 1000 for 1000 IOTA/Wh price. Icalculated it with energy price            //
//  0.2USD / 1 kWh and the IOTA price 0.2 USD/MIOTA                                  //
//                                                                                   //
              const char* iotaPerWhPrice = "0";                                      //
//                                                                                   //
// CHOOSE HERE YOUR URL ON WHERE KEEPY IS RUNNING. DON'T FORGET THE PORT.            //
              String URL = "http://192.168.1.200:3002/messages";                     //
//                                                                                   //
//                                                                                   //
//-----------------------------------------------------------------------------------//

```
