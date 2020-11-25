![TTGO PINS](https://ae01.alicdn.com/kf/H39c2130da52e43e7ac7ccee871075b46E.jpg)

# Connections from TTGO to the Relais

Please make sure you connect on the low voltage side.
![Relay](https://www.circuitbasics.com/wp-content/uploads/2015/11/5V-Relay-Pinout1-1024x478.png)

## Relais Pin Connections

Connect them like that to be able to switch "ON" and "OFF".

| TTGO        |Relais   
| ------------- |:-------------:|
| Pin 21        |  Signal|
| G / GND          |  Ground-|
| 5V          |  5v+|

# Connections from the TTGO to the ACS712

![ACS712 Pins](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fw4krl.com%2Fwp-content%2Fuploads%2FACS712.jpg&f=1&nofb=1)

## ACS712 Pin Connections

Connect the Pins like that to be able to measure.

| TTGO        | ACS712          | Extern 5V source |
| ------------- |:-------------:|:----------:
| Pin 36        |  out/Analog out|
|           | VCC| 5V+
|           | GND| GND-


# High Power Circuit
If you made everything well than the TTGO could switch and the ACS712 would measure. 
Now we need to make the circuit which goes outside the TTGO but passes the Relay and the ACS712.
I really recommend you to use a 5V LED and a 5V energy source like a powerbank or a normal mobile charger.
As the ACS712 measures AC and not DC it will show strange numbers but to test it works ok. 
When everything works and you dont have to touch anything on the project start planing to connect the real AC.   

## High Power Circuit Pin Connections
 
| Extern Energy Source| ACS712          | Relay | CONSUMER(LED Lamp)
| --------------------|:---------------:|:-----:|:-------------:|
|  5V+                |                 |    NO   |               
|                      |      +          |     C      |
|                    |       -      | | -    |
|  GND- |||+|

