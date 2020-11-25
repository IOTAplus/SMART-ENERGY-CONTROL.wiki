# Flashing the TTGO firmware to the TTGO

There are actually different ways. 
If you prefer the terminal solution go for this:

It is mandatory to have the esp-idf 4.0, version or above.

It is also required to have a TTGO library to compile the project.

After installing it open esp-idf and run the following command in the AIcam folder

```idf.py all```

Now it it possible to flash the firmware into the board with the command

idf.py flash

if it does not detect automatically the COM PORT use the command

idf.py -p COM1 flash
***

If you face problems you can use also the Arduino app to do so.