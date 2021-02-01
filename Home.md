# RC Head Tracker Wiki - Home
If you want to remote control a camera you are going to need a few things.

* Sensor board which will mount to your headset
  * [Arduino BLE 33 Sense](https://store.arduino.cc/usa/nano-33-ble-sense) (Can use gestures/proximity to reset center with this one, e.g. No Button)
  * [Arduino BLE 33](https://store.arduino.cc/usa/nano-33-ble)
  * [Arduino Nano](https://store.arduino.cc/usa/arduino-nano) and a [BNO055](https://www.ebay.com/sch/i.html?_from=R40&_trksid=p2380057.m570.l1313&_nkw=BNO055&_sacat=0)
* Camera gimbal with input support or a basic Tilt/Roll/Pan mount. Lots of choices here.
  * HakRC Storm32 (This was my first one)
  * Tarot GOPRO T4-3D https://tarot-rc.com/tarot-gopro-t4-3d-dual-suspension-3-axis-gimbal-tl3d02-p2580270.html
  * 3D Printed One with RC servos
    * https://www.thingiverse.com/thing:1246142
    * https://www.thingiverse.com/thing:3138478
* FPV Headset and Camera
* A RC Transmitter with at least 3 free channels for Tilt / Roll and Pan Outputs and Supports Either,
  * PPM/Trainer input. You will need a 3.5mm **mono** audio cable or whatever your connector your transmitter uses. Please refer to your manual.
  * [FRSky Para Wireless Trainer System](https://www.frsky-rc.com/how-to-use-para-wireless-trainer-system/)

## 1 - Choosing a board 

You can sense the orientation of your FPV headset by using an IMU (Inertial Measurement Unit) which is a chip that can sense which way it's pointing relative to the earth. There are many such IC's available on the market today. 

This software supports the three boards listed above. For new users I would recommend purchasing a Arduino Nano 33 BLE Sense. 

The Arduino Nano 33 BLE or BLE Sense is an all in one solution, it has an IMU and sensors so you don't need to solder on extra switches. If want a physical switch or intend to hide the Nano 33ble behind covers than just purchase the Nano33BLE and solder the switch to the pins and save a bit of money.

### [Nano33BLE Build Instructions](https://github.com/dlktdr/HeadTracker/wiki/Nano33BLE-Build-Instructions) ** Recommended
### [BNO 055 Build Instructions](https://github.com/dlktdr/HeadTracker/wiki/BNO055-Build-Instructions)

## 2 - Camera Gimbal

There are lot of choices here from purchasing one to 3D printing your own. I used a HaackRC storm32 controller on my first one but you can choose whatever you want. It needs to support some kind of input from the RC receiver or in my case through a serial link from the flight controller.

A 3d printed one and three servo's is a great cheap way to get started.

## 3 - FPV Headset and Camera

Once you have assembled the tracker you need to mount it to your headset. I used a bit of hot glue and stuck it to the top of mine. Most FPV headsets have a USB port on them. Using a short [USB micro to USB micro cable](https://www.amazon.ca/CableCreation-Micro-Kindle-Android-Tablet/dp/B01M5GZ3N0/ref=sr_1_5?crid=FDU598PG0HPC&dchild=1&keywords=micro+to+micro+usb+cable&qid=1612026248&sprefix=micro+to+mic%2Caps%2C208&sr=8-5) you can power the tracker board this way. On the BLE use a micro to mini cable.

Once you have your board mounted to your headset you have to zero it out so your camera and the way your facing line up. There are two ways to do this. 
1. With a physical switch soldered to two pins
2. With the onboard sensor that can detect gestures

## 4 - RC Transmitter

Your remote will need to accept a trainer input. Most modern remotes do this with a 3.5mm mono audio cable plugged into it. You can use a stereo one they do still work but you will only connect the tip and base the other wire will be unused.

FRSky Para Remotes require no wires