# Building a Head Tracker with an Arduino Nano 33 BLE

## Required items
* [Arduino Nano 33 BLE](https://store.arduino.cc/usa/nano-33-ble) (Or [Sense](https://store.arduino.cc/usa/nano-33-ble-sense) if you want reset with proximity sensor)
* A way to power the board.
  * You can supply between 5 and 20 volts to the board. Wire the positive(+) to the Vin pin and negative(-) to a GND Pin. If your using a LiPo battery source, do not exceed 4s.
  * If your headset has a powered USB port using a Micro-Micro USB cable between the two is the easiest.
* A [push button](https://www.amazon.com/s?k=momentary+mini+switch&crid=2R6KXTK8A1LQD&sprefix=momentary+mini%2Caps%2C212&ref=nb_sb_ss_ts-a-p_1_14) switch if you want a physical way to reset zero. With the BLE Sense board you can reset by putting you hand close to the board and this isn't required.
* A way of getting the data into your transmitter
  * FRSky Para Trainer (Option 1) - No additional items required 
  * PPM/Trainer output cable (Option 2) - You will need a [3.5mm Mono Audio cable](https://www.amazon.com/Hosa-CMM-305-Same-Interconnect-Cable/dp/B001O5J47U/ref=sr_1_3?crid=29IGP0B8D7C13&dchild=1&keywords=3.5mm+mono+cable&qid=1612036746&sprefix=3.5mm+mono%2Caps%2C224&sr=8-3) OR [make one](https://www.digikey.ca/en/products/detail/schurter-inc/4832-1220/2646629) which will be soldered to two pins of the NanoBLE. Check the manual of your transmitter to verify the right connector and pin-out. A stereo cable should also work for most radios. The middle will not be used.
  * Using another Arduino Nano 33 BLE(non-Sense) as a PPM wireless link (Option 3) - See https://github.com/dlktdr/HeadTracker/wiki/Nano33BLE-Para-Master

### Please visit the forum at [RC Groups](https://www.rcgroups.com/forums/showthread.php?3822641-FPV-Head-Tracker-Single-board-wireless-easy) for discussion

## Options
There are three possible ways to hookup this head tracker.<br>
<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/BLEHookup1.png"  width="800"><br>
<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/BLEHookup2.png"  width="800"><br>
<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/BLEHookup3.png"  width="800">

## Assembly
1. Connect your method of powering the board. If your powering via battery be sure to use +Vin and gnd with a battery between 5-20Volts
1. If your using a physical trainer cable (3.5mm mono audio) Connect the tip pin to D10 and the base to a Gnd pin. (You can actually use any D pin on the BLE, D10 is just the default)
1. If you want to use a physical switch solder button pins to D2 and the other to GND. (You can actually use any D pin, D2 is just the default)

Check out [User Cases](https://github.com/dlktdr/HeadTracker/wiki/User-Built-Cases) for mounting options.

## Programming
1. Download the current release from [https://github.com/dlktdr/HeadTracker/releases](https://github.com/dlktdr/HeadTracker/releases) and extract the zip file to a folder on your computer.
1. Open Headtracker.exe file from the extracted folder. 
1. Choose **Firmware->Upload Firmware** from the menu. 
1. **Quickly press the white reset button twice on the Nano 33 BLE** to put it into programming/bootloader mode. The amber led should go dim .. bright .. dim .. bright
1. Once in programming/bootloader mode the **COM port will change**. Use the refresh button beside the com port list and pick the new port.
1. A list of current available firmware files is presented. Highlight the one you want and click **Upload Selected**. 
    * _If your running a 0.7x GUI only the 0.7x firmware are compatible. For example, a 0.8 GUI would work with 0.80, 0.82, 0.87 but not 0.73_ (Future releases will not show incompatible firmware)
1. You should see the status then Programming Successful! _Double check the board is in programming/bootloader mode if you have issues._
1. The amber led should now fast blink, indicating the software is running.
1. Close the firmware window

Note: If your using the wireless bridge method (Option 3) to hook up. Program the slave board with the **ArduinoNano33BLE - PPM PARA Master** choice in the uploader window. **Note: You will not be able to connect to this board from the GUI**

## Connecting to the board
* After flashing the firmware you can now connect to the board.
* Refresh the COM port list
* Choose the correct Com Port from the list then click "Connect". It will pause for a few seconds, and say "Waiting for board to boot..." After this it tries to determine which board is connected. You should see the 
* You will see a message pop up saying it hasn't been calibrated. You **MUST** calibrate this board before use. If you don't the output, especially in the PAN axis will be unstable.

## Calibration
Click the calibrate button after your connected. This will start the wizard. 

**Note:** You will get the best calibration with your board mounted to your headset with it powered up. Like it would be in normal operation

1. Gyrometer Calibration - Gyro's always have some drift associated with them. This step will help remove some of that drift. Leave it completely still and wait for the blue values to stabilize, where you see minimal changes. **Can take up to a minute**
1. Magnetometer Calibration - Every magnetometer will have offsets associated with the outputs depending on what permanent magnetic sources and permeable elements are mounted around it. The soldering process affects the sensor of the chip as well. 

This is the most important step without a good magnetic calibration your going to get drift/instability in the pan axis. **Be sure to do this as far away from magnetic sources (computers, speakers, power cables, etc... as your USB cable length will allow. 

<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/ScreenCapture1009.png"  width="300">
<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/ScreenCapture1010.png"  width="300">

If your curious what calibration data was recorded you can see it in the Diagnostics Window

**NOTE:** THE Nano33BLE doesn't have a EEPROM on the board so if you re-flash the program you will loose this calibration data. After you have your tracker setup please remember to save the config file to your computer as well as Save to NVM. If you do re-flash just connect then open your saved settings to restore.

## Usage
* After your calibrated you should see the tracker responding to your motion input. 
* Use the sliders on the Tilt, Roll and Pan to set your servo limits.
* Use the gain sliders to adjust the sensitivity (How much travel they have)
* Press Reset Center to simulate a button press
* Center on Wave check box will reset the orientation to zero if you wave Left/Right, Up/Down over the gesture sensor
* PPM Output Pin allows you to pick which pin you have your transmitter connected to
* PPM Input Pin if your using a ppm source and overriding channels and outputting ppm again set the input pin here. **The BLE33 is a 3.3V device, check your ppm signal. If you have a 5v or 7v signal this will damage the BLE33. You need to use a voltage divider with two resistors** See here for details [PPM Input](https://github.com/dlktdr/HeadTracker/wiki/PPM-Input)
* Bluetooth Mode - If you have a FRSky Para Transmitter you can wirelessly send the trainer data.
  * Choose the Para Mode in the GUI which will enable it.
  * On the FRSky Transmitter Be sure you have BT trainer mode setup. After go to Master/Bluetooth and click discover. The current address is shown below the Bluetooth mode drop down in the GUI. Be patient after you click the button, it takes a bit for it to find available devices.
* If your not using a feature it's best to leave it **Disabled**
* Remember to click **Save to NVM** to save it to flash or you will loose these settings on reset.
* After a reset it takes a few seconds for the pan axis to stabilize the filters, just move a bit it will stabilize. 
* Low Pass Filters adjust the response from the tracker to the transmitter. Lower values filter more.

## Known Issues
* While connected to the GUI using PARA it will disconnect "Trainer connection lost". Intermittent and being difficult to track down. Working on it... Stable once GUI is disconnected. The I2C sensor reading takes up soo much CPU along with Serial Data it causes a glitch in the Bluetooth library. **Until this is sorted out please "Save to NVM" and reset the board.**
* Some users have been getting "TLS initialization failed when you try to upload a firmware. This is due to a missing Visual C Runtime library OpenSSL uses. Please install [Microsoft Visual C Redistributable 2015](https://www.microsoft.com/en-ca/download/details.aspx?id=48145)
* If your installing on an Windows 8.1 or older you need to install a driver before the board will be detected. Please see [Windows Driver Issue](https://github.com/dlktdr/HeadTracker/issues/19)

### Compiling Code
I used VS Code & Platform IO to write this. It should work equally well in Arduino's IDE if that's your preference. Please rename Nano33BLE.cpp to Nano33BLE.ino. It will complain about the start-up folder, allow it to move it. I've had an issue with the most recent JSON library so I downgraded to 6.15.2.

You will need to patch the Arduino BLE library or you will get an error "BLEAutoSubscribe' was not declared in this scope". Please see
[](https://github.com/ysoldak/ArduinoBLE/compare/master...ysoldak:cccd_hack) or Download source from [](https://github.com/dlktdr/ArduinoBLE) and replace your local copy.

In BLELocalDevice.h you will get an error "reference to 'Stream' is ambiguous" modify line 81 
virtual void debug(Stream& stream); ---> virtual void debug(arduino::Stream& stream);

### How to support this project
* Your feedback, good or bad helps. Post on the RC Groups link above.
* Did it work great and want to show off your build. Show it off on RC Groups too! Post your videos
* If you've designed a case or custom option let me know I can add a link to the wiki.
* **Any issues with the GUI or tracker please add them here, not the forum** it's easier to keep track of them and search. [Current and Old Issues](https://github.com/dlktdr/HeadTracker/issues?q=is%3Aissue)
* Want to contribute, I have a list on the main page of features/issues to be resolved. Please fork this project, tackle one of them and create a pull request. Feel free to ask any questions along the way.