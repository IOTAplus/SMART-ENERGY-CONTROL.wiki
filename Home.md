# SMART ENERGY CONTROL
Welcome to the SMART ENERGY CONTROLL WIKI!
This is about Smart Home, Smart Energy Controll and Data Marketplace

## Introduction

The first Smart Homes already exist smart Citys are in planing. Machines will work far away following your commands. 
You need to trust the incoming data to make decisions about further actions of the machine. Maybe to switch something "OFF" or "ON".
In many cases this decicions can be made already before like: "Charge an amount per energy used and shut down if there are no more balance."   

## The Problem

The Smart Home solucions we know today have a centralized data flow. 

## The Solucion
This project uses the IOTA tecnology stream to back up the dataflow in the tangle. 
iot2tangles keepy tracks the datas and the gateway push it to the tangle. 
After a few seconds when the transfer succeded, a channelID is generated and will be automatically saved in the keepy database.
The connection of the cloned local data witch the channelID makes it possible to proof the data with the inmutable once on the tangle. 

You can choose to charge for the consumed energy. If you charge for the energy you will need the  <a href="https://github.com/IOTAplus/SMART-ENERGY-CONTROLL/tree/main/PythonWallet">Python Wallet!</a>  