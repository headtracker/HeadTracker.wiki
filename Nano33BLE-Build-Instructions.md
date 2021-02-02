## Whats needed to Build tracker with a Arduino Nano BLE

* [Arduino Nano 33 BLE](https://store.arduino.cc/usa/nano-33-ble) (Or [Sense](https://store.arduino.cc/usa/nano-33-ble-sense) if you want reset with wave/proximity sense)
* A way to power the board.
  * You can supply between 5 and 20 volts to the board if you wire + to the Vin pin and - to a Gnd Pin. Allowing you to use a Y cable off your headset battery.
  * If your headset has a powered USB port using a Micro-Micro Usb cable between the two is the easiest.
* A [push button](https://www.amazon.com/s?k=momentary+mini+switch&crid=2R6KXTK8A1LQD&sprefix=momentary+mini%2Caps%2C212&ref=nb_sb_ss_ts-a-p_1_14) switch if you want a physical way to reset zero. With the BLE Sense board you can reset by putting you hand close to the board and this isn't required.
* A way of getting the data into your transmitter
  * PPM/Trainer output cable - You will need a [3.5mm Mono Audio cable](https://www.amazon.com/Hosa-CMM-305-Same-Interconnect-Cable/dp/B001O5J47U/ref=sr_1_3?crid=29IGP0B8D7C13&dchild=1&keywords=3.5mm+mono+cable&qid=1612036746&sprefix=3.5mm+mono%2Caps%2C224&sr=8-3) OR [make one](https://www.digikey.ca/en/products/detail/schurter-inc/4832-1220/2646629) for most transmitters which will be soldered to two pins of the NanoBLE. Check the manual of your transmitter for the right connector.
  * FRSky Para Trainer - No additional items required
  * Using another Arduino Nano 33 BLE(non-Sense) as a PPM wireless link. See https://github.com/dlktdr/HeadTracker/wiki/Nano33BLE-Para-Master

## Options
There are three possible ways to hookup this head tracker.<br>
<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/BLEHookup1.png"  width="800"><br>
<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/BLEHookup2.png"  width="800"><br>
<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/BLEHookup3.png"  width="800">

## Assembly
1. Connect your method of powering the board. If your powering via battery be sure to use +Vin and gnd with a battery between 5-20Volts
1. If your using a physical trainer cable (3.5mm mono audio) Connect the tip pin to D10 and the base to a Gnd pin. (You can actually use any D pin on the BLE, D10 is just the default)
1. If you want to use a physical switch solder button pins to D2 and the other to GND. (You can actually use any D pin, D2 is just the default)

## Programming
1. Download the current release from https://github.com/dlktdr/HeadTracker and extract the zip file to a folder on your computer.
1. Open Headtracker.exe file from the extracted folder.
1. Choose **Firmware->Upload Firmware** from the menu.
1. **Quickly press the white reset button twice on the Nano 33 BLE** to put it into programming mode. The amber led should go dim..bright..dim..bright
1. The com port will likely change when it's in programming mode. Use the refresh button beside the com port list to update and pick the right one.
1. A list of current available firmware files is presented. Highlight the one you want and click **Upload Selected**.
1. It should show the status then Programming Successful!
1. Close the firmware window

Note: If your using the wireless bridge method to hook up. Program the board with the PPM wire going to your remote with the **ArduinoNano33BLE - PPM/PARA Slave** choice in the uploader window.

## Connecting to the board
* Be sure the board is connected to your computer
* Choose the correct Com Port from the list and click connect (You may need to refresh the list). After a second you should see **HT: Sending Settings!** in the log.
* You will see a message pop up saying it hasn't been calibrated. You **MUST** calibrate this board before use. If you don't the output, especially in the PAN axis will be unstable.

## Calibration
Click the calibrate button after your connected. This will start the wizard come up.

1. Gyrometer Calibration - Gyro's always have some drift associated with them. This step will help remove some of that drift. Leave it completely still and wait for the blue values to stabilize, where you see minimal changes. **Can take up to a minute**
1. Magnetometer Calibration - Every magnetometer will have offsets associated with the outputs depending on what permanent magnetic sources and permeable elements are mounted around it. The soldering process affects the sensor of the chip as well. This is the most important step without a good magnetic calibration your going to get drift/instability in the pan axis. **Be sure to do this as far away from magnetic sources (computers, speakers, power cables, etc... as your USB cable length will allow. You will not see anything until you get a few data points received and it centers. After you rotate it around enough it will allow you to save.
<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/ScreenCapture1009.png"  width="300">
<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/ScreenCapture1010.png"  width="300">

If your curious what calibration data was recorded you can see it in the Diagnostics Window

**NOTE:** THE NanoBLE doesn't have a EEPROM on board so if you re-flash the program you will loose this calibration data. After you have your tracker setup please remember to save the config file to your computer as well as Save to NVM. If you do re-flash just connect and open your saved settings.

## Usage
* After your calibrated you should see the tracker responding to your motion input. 
* Use the sliders on the Tilt, Roll and Pan to set your servo limits.
* Use the gain sliders to adjust the sensitivity (How much travel they have)
* Press Reset Center to simulate a button press
* Center on Wave check box will reset the orientation to zero if you wave Left/Right, Up/Down over the gesture sensor
* PPM Output Pin allows you to pick which pin you have your transmitter connected to
* PPM Input Pin if your using a ppm source and overriding channels and outputting ppm again set the input pin here. (**NOTE NOT FUNCTINAL, Need to work on this**)
* Bluetooth Mode - If you have a FRSky Para Transmitter you can wirelessly send the trainer data.
  * Choose the Para Mode in the GUI which will enable it.
  * On the FRSky Transmitter Be sure you have BT trainer mode setup. After go to Master/Bluetooth and click discover. You want to connect to this board. The current address is shown below the Bluetooth mode drop down. Be patient after you click the button, it takes a bit for it to find available devices.
  * **You will sometimes get "Trainer Connection Lost" on the transmitter while connected to the PC** It appears stable after you disconnect. (Working on a solution, may have found the cause..)
* If your not using a feature it's best to leave it **Disabled**
* Remember to click **Save to NVM** to save it to flash or you will loose these settings on reset.
* After a reset it takes a few seconds for the pan axis to stabilize the filters, just move a bit it will stabilize. 
* Low Pass Filters adjust slows the response from the tracker to the transmitter. Lower values filter more.

## Known Issues
* PPM input does not work. I've disabled it for the time being. Due to the nature of using interrupts to measure the pulses it was highly unstable. Currently working on this one. Have a solution just have to implement it.
* While connected to the GUI using PARA it will disconnect. Intermittent and being difficult to track down. Working on it... Seems stable once gui is disconnected. **Update... I've found its related to something in the Gesture library or IC.. Stay tuned.. Also probably related to the issue below**
* Gesture sensor not working? Please let me know if yours isn't working either. I think it's just my board. I've added a proximity setting / gesture 
 to reset zero instead.
* **DeserializeJson() Failed** in log - Change a value, then change it back to cause a resend. Due to a communication loss due to a patch to try to have an iffy? non-blocking serial library. (I could use help on this one)
 