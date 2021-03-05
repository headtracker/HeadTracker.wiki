You can check if your current version is compatible using your cell phone.
Install the app called BLE scanner or nRF Connect. I'm sure there are others too.
Put your radio's trainer mode to Slave/Bluetooth
Use the scanner app to find the transmitter and connect to it. It will have the name "Hello"
It will show a list of Services, look for the Service 0xFFF0 and expand it.
It should show a Characteristic 0xFFF6. Open it
There should be a button for notify on your phone. Click this button and you will see all the channels data being sent should start with 7E80..... If you move the sticks around you will see the data change.

If you see this data it will work!

Included a photo of the steps in BLE scanner app.

![](https://github.com/dlktdr/HeadTracker/raw/master/docs/ParaCheck.png)