# Flashing the TTGO firmware to the TTGO

There are actually different ways. 
The easier one would be with the Arduino app, the other with Arduino app:

## Flashing with ESP-IDF
It is mandatory to have the esp-idf 4.0, version or above.

It is also required to have a TTGO library to compile the project.

Install it and open the esp-idf and finally run the command below in the TTGO folder

```idf.py all```

Now you can flash the firmware to the board with the following command

```idf.py flash```

if it does't detect the right COM PORT try this:

```idf.py -p COM1 flash``` 

If you face problems you can use also the Arduino app to do the upload.
***


## Flashing over Arduino

If you decide to flash over arduino just follow this guide:
[How to start with TTGO ESP32 T-Display in Arduino IDE](https://www.youtube.com/watch?v=qj9dN-Ginxc)