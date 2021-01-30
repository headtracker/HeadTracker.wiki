# RC HeadTracker Wiki - Home
If you want to remote control a camera you are going to need a few things.

* Sensor board which will mount to your headset
  * Arduino BLE 33 Sense https://store.arduino.cc/usa/nano-33-ble-sense * **Recommended**
  * Arduino BLE 33 https://store.arduino.cc/usa/nano-33-ble 
  * Arduino Nano + BNO055 
* Camera gimbal with input support or a basic Tilt/Roll/Pan system
  * 
  * 3D Printed One
    * https://www.thingiverse.com/thing:1246142
    * https://www.thingiverse.com/thing:3138478
* FPV Headset
* A RC Transmitter with at least 3 free channels for Tilt / Roll and Pan Outputs and Supports Either,
  * PPM/Trainer input
  * FRSky Para Wireless Trainer System https://www.frsky-rc.com/how-to-use-para-wireless-trainer-system/

## 1 - Choosing a board 

You can sense the orientation of your FPV headset by using an IMU (Inertial Measurement Unit) which is a chip that can sense which way it's pointing relative to the earth. There are many such IC's available on the market today. 

This software supports the three boards listed above. For new users I would recommend purchasing a Arduino Nano 33 BLE Sense. 

The Arduino Nano 33 BLE Sense is an all in one solution, it has an IMU and sensors so you don't need to solder on extra switches.

## 2 - Camera Gimbal

There are lot of choices here from purchasing one 3D printing your own. I used a HaackRC storm32 controller on my first one but you can choose whatever you want

Once you have your board mounted to your headset you have to zero it out so your camera and the way your facing line up. There are two ways to do this. 
1. With a physical switch soldered to two pins
2. With an onboard sensor that can detect gestures
  ** If you have an FRSky with PARA support this is the simplest way no soldering required

* Choose your desired board. Click the Link For Build Instructions
