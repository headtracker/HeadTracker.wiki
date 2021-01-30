## RC HeadTracker Wiki - Home

If your an RC enthusiast like myself with a FPV headset at some point you thought wouldn't it be cool if I could turn my head and the camera would follow. That is the intention of this project. It is a continuation of the work started by Dennis Frie, Mark Mansur and others.

You can sense the orientation of your FPV headset by using an IMU (Inertial Measurement Unit) which is a chip that can sense which way it's pointing relative to the earth. There are many such IC's available on the market today. This software only supports two at the moment. For new users I would recommend purchasing a Arduino Nano 33 BLE. The other one supported is the Arduino Nano with a BNO055 sensor.

The Arduino Nano 33 BLE is an all in one solution, it has a processor and the sensor already to go.

The Arduino Nano and BNO055 requires soldering the sensor to an Arduino Nano. This solution is less expensive and works equally well. I'm not recommending this at this time as the extra work to source and assemble extra components doesn't justify the minor extra cost and extra power of the BLE33 IMO.

Once you have your board mounted to your headset you have to zero it out so your camera and the way your facing line up. There are two ways to do this. 
1. With a physical switch soldered to two pins
2. With an onboard sensor that can detect gestures
  ** If you have an FRSky with PARA support this is the simplest way no soldering required

* Choose your desired board. Click the Link For Build Instructions
  * Arduino BLE 33 Sense https://store.arduino.cc/usa/nano-33-ble-sense
  * Arduino BLE 33 https://store.arduino.cc/usa/nano-33-ble * **Recommended**
  * Arduino Nano + BNO055