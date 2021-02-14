# Para Wireless Interface
You can use a second Nano33BLE as a wireless bridge to allow removal of the cable down to your transmitter if you desire. You will need a second Nano33BLE, don't buy the sense model for this one.

## Assemble
* Connect Your PPM output cable to D10 and GND. D10 should connect to the Tip, GND to the base if your transmitter uses a 3.5mm plug
* Attach power the same way you do with the the Main Tracker board
* D9 Can be used for PPM input
* D10 is PPM output
* D2 or D3 Reset to center

## Programming
* In the Headtracker GUI firmware window select **ArduinoNano33BLE - PPM PARA Master** and upload it. Be sure to make sure it's in programming mode by double tapping the reset button first then choosing the correct port.

## Usage

* Place your remote in **Slave/Bluetooth** mode for this to work
* There is no configuration with this firmware and it won't connect to the GUI. It connects to the first PARA Slave it finds. Receives the 8 channels and outputs them on the PPM pin (D10, not adjustable).
* The Blue LED on the board will light up when it's connected to a Master PARA device and data is being received.
* You can open a serial monitor on this port if your having issues and want to see what's going on.
## Source Code

The code for this project is under https://github.com/dlktdr/Para_Master




