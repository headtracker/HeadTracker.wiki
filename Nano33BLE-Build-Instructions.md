[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/donate?hosted_button_id=NMU3B9Z82JB3A)
[![Join the Discord chat](https://img.shields.io/discord/827622724565467196?style=flat-square)](https://discord.gg/ux5hEaNSPQ)

# Building a Head Tracker with an Arduino Nano 33 BLE

## Required items
* [Arduino Nano 33 BLE](https://store.arduino.cc/usa/nano-33-ble) (Or [Sense](https://store.arduino.cc/usa/nano-33-ble-sense) if you want reset with proximity sensor) [**See here for the difference**](https://github.com/dlktdr/HeadTracker/wiki/Board-Variants-BLE-vs-BLE-Sense)
* A way to power the board.
  * You can supply between 5 and 20 volts to the board. Wire the positive(+) to the Vin pin and negative(-) to a GND Pin. If your using a LiPo battery source, do not exceed 4s.
  * If your headset has a powered USB port using a Micro-Micro USB cable between the two is the easy.
* A [push button](https://www.amazon.com/s?k=momentary+mini+switch&crid=2R6KXTK8A1LQD&sprefix=momentary+mini%2Caps%2C212&ref=nb_sb_ss_ts-a-p_1_14) switch. This allows you to align the camera with the way you are facing. With the BLE Sense board you can reset by putting you hand close to the board and this isn't required.
* A way of getting the data into your radio
  * FRSky Para Trainer (Option 1) - No additional items required 
  * PPM/Trainer output cable (Option 2) - You will need a [3.5mm Mono Audio cable](https://www.amazon.com/Hosa-CMM-305-Same-Interconnect-Cable/dp/B001O5J47U/ref=sr_1_3?crid=29IGP0B8D7C13&dchild=1&keywords=3.5mm+mono+cable&qid=1612036746&sprefix=3.5mm+mono%2Caps%2C224&sr=8-3) OR [make one](https://www.digikey.ca/en/products/detail/schurter-inc/4832-1220/2646629) which will be soldered to two pins of the NanoBLE. Check the manual of your radio to verify the right connector and pin-out. A stereo cable should also work for most radios. The middle will not be used.
  * Using another Arduino Nano 33 BLE(non-Sense) as a PPM wireless link (Option 3) - See https://github.com/dlktdr/HeadTracker/wiki/Nano33BLE-Para-Remote-Board
    * SBUS output support added to the remote board. See [SBUS Output + Radio Master TX16S setup](https://github.com/dlktdr/HeadTracker/wiki/SBUS-Output) for details

#### Please visit the forum at [RC Groups](https://www.rcgroups.com/forums/showthread.php?3822641-FPV-Head-Tracker-Single-board-wireless-easy) for discussion
#### If you have an issue with the GUI or the board please look at the [known issues](#known-issues) below. If that doesn't help add it here on github, not the forum. It's easier to keep track of here. Other questions feel free to ask on the forum.

### Check out the build video by [Painless 360](https://youtu.be/Q9Av10UxBEI)

Much thanks to Yuri for the BLE Para work + Madgwick initial orientation fix. Check out his project here https://github.com/ysoldak/HeadTracker. Thank you to Dennis from the other build, and everyone else that has contributed that got me into this.

## Options
There are three possible ways to hookup this head tracker.<br><br>
<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/BLEHookup1.png"  width="800"><br><br>
<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/BLEHookup2.png"  width="800"><br><br>
<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/BLEHookup3.png"  width="800">

## Assembly
1. Connect your method of powering the board. If your powering via battery be sure to use +Vin and gnd with a battery between 5-20Volts. That is 2-4s if your using a lipo.
1. If your using a physical trainer cable (3.5mm mono audio) Connect the tip pin to D10 and the base to a Gnd pin. (You can actually use any D pin on the BLE, D10 is just the default)
1. If you want to use a physical switch solder button pins to D2 and the other to GND. (You can actually use any D pin, D2 is just the default)

Check out [User Cases](https://github.com/dlktdr/HeadTracker/wiki/User-Built-Cases) for mounting options.

## Programming
1. If your running an Windows 7 or 8 please install the drivers, available here [Windows 7,8](https://github.com/dlktdr/HeadTracker/issues/19). Windows 10 will work out of the box.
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

Note: If your using the wireless bridge method (Option 3) to hook up. Program the remote board with the **ArduinoNano33BLE - PPM PARA Master** choice in the uploader window. **Note: You will not be able to connect to this board from the GUI** You cannot changed the pin numbers on this board, they are fixed.

## Connecting to the board
* After flashing the firmware you can now connect to the board.
* Refresh the COM port list
* Choose the correct Com Port from the list then click "Connect". It will pause for a few seconds, and say "Waiting for board to boot..." After this it tries to determine which board is connected. You should see the graph come to life.
* You will see a message pop up saying it hasn't been calibrated. You **MUST** calibrate this board before use. If you don't the output, especially in the PAN axis will be unstable.

## Calibration
Click the calibrate button after your connected. This will start the wizard. 

**Note:** You will get the best calibration with your board mounted to your headset with the headset powered up. Like it would be in normal operation.

1. Gyrometer Calibration - Gyro's always have some drift associated with them. This step will help remove some of that drift. Leave it completely still and wait for the blue values to stabilize, where you see minimal changes. **Can take up to a minute**
1. Magnetometer Calibration - Every magnetometer will have offsets associated with the outputs depending on what permanent magnetic sources and permeable elements are mounted around it. The soldering process affects the sensor of the chip as well.

This is the most important step without a good magnetic calibration your going to get drift/instability in the pan axis. **Be sure to do this as far away from magnetic sources (computers, speakers, power cables, etc... as your USB cable length will allow.**

<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/ScreenCapture1009.png"  width="300">
<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/ScreenCapture1010.png"  width="300">

If your curious what calibration data was recorded you can see it in the Diagnostics Window. (mag*off, gyr*off, soo*)

**NOTE:** THE Nano33BLE doesn't have a EEPROM on the board so if you re-flash the program you will lose this calibration data. After you have your tracker setup please remember to save the config file to your computer as well as Save to NVM. If you do re-flash just connect then open your saved settings to restore.

## Usage
* After your calibrated you should see the tracker responding to your motion input. 
* Use the sliders on the Tilt, Roll and Pan to set your servo limits.
* Use the gain sliders to adjust the sensitivity to the tilt and roll
* Press Reset Center to simulate a button press
* Reset on proximity checkbox will reset the orientation to zero when you place an object close to the proximity sensor.
* PPM Output Pin allows you to pick which pin you have your radio connected to
* PPM Input Pin if your using a ppm pass through this sets the input pin. **The BLE33 is a 3.3V device, check your ppm signal. If you have a 5v or 7v signal this will damage the BLE33. You need to use a voltage divider with two resistors** See here for details [PPM Input](https://github.com/dlktdr/HeadTracker/wiki/PPM-Input)
* Bluetooth Mode - If you have a FRSky Para Radio you can wirelessly send the trainer data.
  * Choose the Para Mode in the GUI which will enable it.
  * On the FRSky Radio Be sure you have BT trainer mode setup. After go to Master/Bluetooth and click discover. The current address is shown below the Bluetooth mode drop down in the GUI. Be patient after you click the button, it takes a bit for it to find available devices.
  * If your using a second BLE 33 in the bridge method (Option 3) be sure to turn on blue-tooth here as well.
* If your not using a feature it's best to leave it disabled
* Remember to click **Save to NVM** to save it to flash or you will lose these settings on reset.
* Under file save your settings to the computer, if you need to flash again you can easily restore them.
* After a reset it takes a while for the pan axis to stabilize and will drift for a while **Fixed in v0.8 w/initial orientation estimate**
* Low Pass Filters adjust the response from the tracker to the radio. Lower values filter more.

## How to support this project
* Your feedback, good or bad helps. Post on the RC Groups link above.
* Did it work great and want to show off your build. Show it off on RC Groups too! Post your videos!
* If you've designed a case or custom option let me know I can add a link to the wiki.
* Want to contribute? I have a list on the main page of features/issues to be resolved. Please fork this project, tackle one of them and create a pull request. Feel free to ask any questions along the way. Send me a PM on the forum for my email address.
* If you absolutely loved it, Donations would be muchly appreciated. I can pay back the debugger or buy a coffee to keep myself awake :)

## Known Issues
* While connected to the GUI using PARA it will disconnect "Trainer connection lost". Intermittent and being difficult to track down. Working on it. Stable once GUI is disconnected. The I2C sensor reading takes up so much CPU along with serial data it causes a glitch in the Bluetooth library. **Until this is sorted out please "Save to NVM" and reset the board.**
* Some users have been getting **TLS initialization failed** when you try to upload a firmware. This is due to a missing Visual C Runtime library OpenSSL uses. Please install [Microsoft Visual C Redistributable 2015](https://www.microsoft.com/en-ca/download/details.aspx?id=48145) these files are included with new releases under the drivers folder in the zip.
* There are buttons that disappear after connecting that say start/stop and raw data, this is normal. They stay if you connect to the older BNO055. (Changed in 0.8)
* Drift in the pan axis 
  * This is normal on Startup while the filters are stabilizing and will stop. How long it takes depends how far away from magnetic north it was rotated on power up. (I'll try to make this quicker) **This has been fixed in Version 0.8**
  * Be sure you are running Firmware version 0.72 or newer, old versions had a flaw in the calibration.
  * If you are still getting drift after there may be something interfering with the compass. Any magnetic fields, metal or power wiring too close to the sensor will cause issues. Re-calibrate with everything mounted to your headset and the headset powered up will help account for some of it. Try to keep power wiring away from the IC's as much as possible
* If your still having a problem please check the [Current and Old Issues](https://github.com/dlktdr/HeadTracker/issues?q=is%3Aissue) in github. If not create a new issue and I will do my best to help out.

## Compiling Code
If you want to tackle modifying the code I used VS Code & Platform IO to write this. It should work equally well in Arduino's IDE if that's your preference. Rename Nano33BLE.cpp to Nano33BLE.ino. It will complain about the start-up folder, allow it to move it. You need to the ArduinoBLE 1.2.0, ArduinoJSON 6.15.2, Arduino_APSD9660 1.03 libraries installed.

You will need to patch the Arduino BLE library or you will get an error "BLEAutoSubscribe' was not declared in this scope". Download the modified source from [](https://github.com/dlktdr/ArduinoBLE) and replace your local copy.
