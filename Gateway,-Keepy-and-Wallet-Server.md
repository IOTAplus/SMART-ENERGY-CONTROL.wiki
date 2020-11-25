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

# Installation of the [Python Wallet](https://github.com/IOTAplus/SMART-ENERGY-CONTROL/tree/main/PythonWallet)

If you are doing it on a Raspberry Pi first install Pyhon like this:
```sudo apt update```
```sudo apt install python3 idle3```

If you are using another operating system you can just follow [this](sudo apt update
sudo apt install python3 idle3) guide to install it.

After you installed python lets go to the [post_balance_address.py] https://github.com/IOTAplus/SMART-ENERGY-CONTROL/tree/main/PythonWallet file and make 
some changes

