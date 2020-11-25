# Introduction

For this project I used a Paspberry Pi 3b but you actually could use any system to run the 3 needed apps.

* [Streams-http-gateway](https://github.com/iot2tangle/Streams-http-gateway) 
* [Keepy](https://github.com/iot2tangle/Keepy)
* [Python Wallet](https://github.com/IOTAplus/SMART-ENERGY-CONTROL/tree/main/PythonWallet)


# Installation of the [Streams-http-gateway](https://github.com/iot2tangle/Streams-http-gateway) 

Click to open the [Streams-http-gateway](https://github.com/iot2tangle/Streams-http-gateway) on GitHub. 
Follow the instructions to make it running.

Be aware that you put int the [config.json](https://github.com/iot2tangle/Streams-http-gateway/blob/master/config.json) all the devices you connect.
If you let the will TTGO device name how it is you can make it look like the following: 
```
{
    "whitelisted_device_ids": [
        "Mobile",
        "Raspi-HTTP",
	"TTGO"
    ],
  
```

# Installation of [Keepy](https://github.com/iot2tangle/Keepy)
Make the installation process like described but make sure that you make in the 

[.env File](https://github.com/iot2tangle/Keepy/blob/main/.env.example)
the modification to ```BUFFER_ENABLED=TRUE```and set the ```BUFFER_SIZE=20```.

```
GATEWAY_URL=http://YOUR_GATEWAY_IP:8080/sensor_data
GATEWAY_BUNDLE_URL=http://YOUR_GATEWAY_IP:8080/bundle_data
BUFFER_ENABLED=FALSE
BUFFER_SIZE=10
```

If you are doing it on the Raspbery Pi you maybe get an error when doing this:
```sudo apt install git nodejs npm mysql-server```

you can fix this with installing mariadb instead. 
```sudo apt install mariadb-server-10.0```
If it doesn't work check the "-10.0" version ending. It's maybe old.

# Installation of the [Python Wallet](https://github.com/IOTAplus/SMART-ENERGY-CONTROL/tree/main/PythonWallet)

If you want that the TTGO will charge for the energy cumsumed you have to make this running aswell otherwise just skip this step.

This app is a small one file wallet. It can check the balance on your SEED and search the last unused address. After it found these 2 informations it post's it to keepy. The TTGO will note that and add it as balance. If you have various TTGO connected, each one would add the new balance. So you maybe want to increase the Wh price.

If you are doing it on a Raspberry Pi first install Pyhon like this:
```sudo apt update```
```sudo apt install python3 idle3```

If you are using another operating system you can just follow [this](https://raspberrytips.com/install-mariadb-raspberry-pi/) guide to install it.

After you installed python lets go to the [post_balance_address.py](https://github.com/IOTAplus/SMART-ENERGY-CONTROL/tree/main/PythonWallet) file and make some changes between the lines 11 and 18.
* Change your SEED to yours. If you dont have one you can write just a different one(yes this works). But dont change the amount of caracters and just use "A"-"Z" in caps lock and "9" as number, nothing else.
* Change the URL to the one where keepy received post requests
* Change the node to one you like

```
#--------------------------------------------------------------------------------------------------------------------
# This is a demonstration seed, always generate your own seed!
my_seed = 'EDFCUGAMUKFUTSNERKXBVFTMRPGQRLFMYOHHSVCYDTZRJWULKHKRTGCEUMPD9NPFGWFTRTKLQSQRWZDMY'
# This is a demonstration url, put yours. It's the one for keepy it's the same for the TTGO / ESP32!
url = "http://192.168.1.200:3002/messages"
# This node should work but you can use your own or another one. Here you find more: https://thetangle.org/nodes 
node = 'https://nodes.thetangle.org:443'
#--------------------------------------------------------------------------------------------------------------------

```
## Run the Python Wallet
Finally run the python script with the command: 

```python /post_balance_address.py```

