# How to use the: IOTA+ Smart Home App

The Windows and The Android App have the same design.
This guide works with both systems. Anyway it's very simple.


# Home
The first page you will ses is the "Home" page shown here below.

![Home](https://github.com/IOTAplus/SMART-ENERGY-CONTROL/blob/main/Images/home.png)

As you se it's just a welcome page with the information, that this is a iot2tangle hackathon project 2020 by IOTA+.

# Add

Click or tap on the "ADD" button.
You should see this;


Put now your Keepy URL into the inputfield and tap Add Gateway.

![Home](https://github.com/IOTAplus/SMART-ENERGY-CONTROL/blob/main/Images/add1.png)

You can add as many URLs as you want. Maybe you want to connect to your devices outside your Wifi, so put the also your public URL. 
If you have different Server / Gateway / Keepy URLs, here is the place you can connect all.
The Smart Home app will than be able to communicate aswell with Keepy to get and send data.

![Home](https://github.com/IOTAplus/SMART-ENERGY-CONTROL/blob/main/Images/add3.png)

If you clicked the "Add Gateway" button twice you will see that your URL is in the app.
These URLs you put here and nothing else will be stored on your device. 
So when you restart the app or your system, these URLs will appear again when you start the Smart Home app.


# App
Click on the button "App" if you just put in the right URL, the TTGO and the Server with Keepy and the Gateway is set up and running than you can see now all devices sending data to Keepy and shows them up as sepparate buttons.

Just tap it to switch the Rellay "ON" and "OFF"! The Information arrives fast but the TTGO has just one prozessor and cannot do things while doing others. So we have to waite passing a full loop of the TTGO untill it react. All togheter takes like 10 seconds. 

![App](https://github.com/IOTAplus/SMART-ENERGY-CONTROL/blob/main/Images/Screenshot%202020-11-26%20003823.png)

Just by the way:
With small changes in unity this app could show also sensor datas of other projects which use the same json format.
The only thing to add would be which data are measured: like temperature, humidity and so on. The Icons are already in the Unity Folder.
The app automatically generates for each - device name - a new button field. This works already, but like I mentioned the sensors field must be prepared, otherwise you will see a new device but the data field would be just empty. Everything is contructed modular and the app reacts dynamically on new devices connected.
 
To delete an stored URL you have to write the exact URL in the inputfield and than click the button "Remove Gateway"

# Me
Click the button "Me". If you have running the Pyhton Wallet(because you chose to charge IOTAs for the Energy consumption) than it will appeare here.


![Me](https://github.com/IOTAplus/SMART-ENERGY-CONTROL/blob/main/Images/me1.1.png)


As you see there is not just the Device name and the sensorname but also the amount of IOTA the Gateway has.
The question now is how to charge the Server / Gateway / Python Wallet. As you maybe remember the Python Wallet app sends the last unused address to keepy. This information is used here. Just click on the Gateway Button to switch the view.

![Me-balance](https://github.com/IOTAplus/SMART-ENERGY-CONTROL/blob/main/Images/me2.png)

Here you see a QR code, which contains the IOTA address. Scan it to copy and paste it in your favourite IOTA Wallet and send some IOTAs to it to charge your devices with balance / credits so that they work. 

If you are on the Android app you will ask me: 
"But how do I scan my phone screen?"

The solution(Android and Windows): 
Just click on the QR-Code(it will appear like grey like in the pic above) and the IOTA address will automatically be copied into your clipboard. Just go to your favourite IOTA Wallet and send some IOTAs there.


Here we are. Thank you very much for watching my work.

You can always write me if you have some new ideas for the app, questions or whatever. 
I can help you or we can maybe work togheter to make it better for everyone and a greener world.


