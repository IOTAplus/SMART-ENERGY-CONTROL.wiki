# SMART ENERGY CONTROL
Welcome to the SMART ENERGY CONTROLL WIKI!
This is about Smart Home, Smart Energy Controll and Data Marketplace

## Introduction

The first Smart Homes already exist smart Citys are in planing. Machines will work far away following your commands. 
You need to trust the incoming data to make decisions about further actions of the machine. Maybe to switch something "OFF" or "ON".
In many cases this decicions can be made already before like: "Charge an amount per energy used and shut down if there are no more balance."   

## The Problem

The Smart Home solucions we know today have a centralized data flow. They have weeknesses like data corruption or even loss, loss of ownership, hacking attacks to mention a few. 

## The Solucion
This project uses the IOTA tecnology stream to back up the dataflow in the tangle. 
iot2tangles keepy tracks the datas and the gateway push it to the tangle. 
After a few seconds when the transfer succeded, a channelID is generated and will be automatically saved in the keepy database.
The connection of the cloned local data witch the channelID makes it possible to proof the data with the inmutable once on the tangle. 

### IOTA SMART HOME -> ON AND OFF
This is a solution how to save and read the energy consumption data of any AC device(with small changes also DC devices).

Setup this example project and monitor some data like Watt or the consumed energy directly on the Android app. You can connect as many TTGO or other devices (just sending data with the correct JSON format) the Android app will automatically recognize and show them. You dont just receive the energy data you can controll each device monitored seperate over the phone to switch "ON" and "OFF" a rellais and so the the energy circuit. Connect to this circuit an device like a lamp and it will switch on and off with just tapping a button on your phone.

There is more.

### THE BUISNESS MODEL -> RECEIVE IOTA PER WATT HOURS USED

The TTGO / ESP32 is also programmed to count the energy passed calculate the price and discount the balance.
This model could be used by energy grid companies or even small hotels to count and charge the energy which was really used.

If you want to charge the power used from someone you can change the price in the code of the TTGO to more than 0 IOTA per Wh.

The TTGO counts now the balance down to 0. So there is an additional tool needed the  <a href="https://github.com/IOTAplus/SMART-ENERGY-CONTROL/tree/main/PythonWallet">Python Wallet!</a>
It is a programm which contains a very small IOTA Wallet. It checks the balance and the last save address where people can send IOTA to and post it to keepy and from there to the IOTA tangle. Install it on any device which can run python. If you have running the iot2tangle Gateway, Keepy, the Python wallet and at least one TTGO with relais and ACS712 you can check the mobile app. Add the keepy url you are sending to with the other devices. Now you can watch all data and controll the devices connected.

If you charge the energy consumption you will need the  <a href="https://github.com/IOTAplus/SMART-ENERGY-CONTROLL/tree/main/PythonWallet">Python Wallet!</a>  

## What do I have to know to make this project run by myself


As mentioned if you dont want to charge IOTA for the energy used you will have to run the TTGO and the Mobile app otherwise you have to make the Python Walletprogramm also running. 
You can run this on the same system you run the iot2tangle "keepy" and "gateway".

In my case I had all 3 programms Keepy, the Gateway and the Python Wallet running on the Raspberry Pi