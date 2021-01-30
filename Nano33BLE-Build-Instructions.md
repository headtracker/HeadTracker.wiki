## Whats needed to Build tracker with a Arduino Nano BLE

* Arduino Nano 33 BLE (Or Sense)
* A way to power the board.
  * You can supply up to 21 volts to the board if you wire + to the Vin pin and - to a Gnd Pin. Allowing you to use a Y cable off your headset battery.
  * If your headset has a powered USB port using a Micro-Micro Usb cable between the two is the easiest.
* A push button switch if you want a physical way to reset zero. With the BLE Sense board you can reset by waving over the top of the board. and this isn't needed.
* A way of getting the data into your transmitter
  * PPM/Trainer output cable - You will need a 3.5mm Mono Audio cable for most transmitters which one side will be soldered to two pins of the NanoBLE
  * FRSky Para Trainer - No additional items required
  * To a remote HM10+NANO receiver (**NOTE:** Not working yet, stay tuned) If you really can't stand the wire.

## Assembly
1. Connect your method of powering the board

## Programming
1. Download the current release from https://github.com/dlktdr/HeadTracker and extract the zip file to a folder on your computer.
1. Open Headtracker.exe file from the extracted folder.
1. Choose **Firmware->Upload Firmware** from the menu.
1. **Quickly press the white reset button twice on the Nano 33 BLE** to put it into programming mode. The amber led should go dim..bright..dim..bright
1. The com port will likely change when it's in programming mode. Use the refresh button beside the com port list to update and pick the right one.
1. A list of current available firmware files is presented. Highlight the one you want and click **Upload Selected**.
1. It should show the status and show pop up Programming Successful!
1. Close the firmware window

## Connecting to the board
* Be sure the board is connected to your computer
* Choose the correct Com Port from the list and click connect (You may need to refresh the list). After a second you should see **HT: Sending Settings!** in the log.
* You will see a message pop up saying it hasn't been calibrated. You **must** calibrate this board before use. If you don't the output, especially in the PAN axis will be unstable.

## Calibration
Click the calibrate button after your connected. This will start the wizard. 

