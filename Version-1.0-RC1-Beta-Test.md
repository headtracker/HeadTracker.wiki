Below is a list of changes in V1.0 RC1 to be aware of.

# Firmware flashing
 * **Don't** double tap the white reset to put the board into bootloader mode. The GUI detects when the board is plugged in so you can hide this button behind a case.
* Both the head and remote board are now the same firmware. Try to keep the head and remote board programmed with the same version for the best compatibility.

# Option 3 - Remote BLE board users (Please read)
* Program with the same firmware as the head board.
* On the board you want to be the remote, connect to it from the GUI. Under the Bluetooth tab choose Bluetooth Receiver. You do not need to worry about calibration on this board as it is simply a receiver and since the Tilt/Roll/Pan outputs are not going to be used leave these channels as off (default).
* All of the functions available on the Head/Transmitter board are available here now too.
* I'm still having issues with Bluetooth disconnecting. If it disconnects while your setting up the GUI, save to NVM and reset both the head and remote boards.
* Remote BT is low pass filtered to correct for any dropped packets or slow updates. Beware of this if your passing information other that Tilt/Roll/Pan from the head board. Like a student trainer. (Which I do **not recommended**, use a cable for reliability if your doing this, SBUS or PPM)

## Order of operations
Below is the order on how the channels are built. If you set multiple outputs to the same channel only the last one in the list will be output.

1. Reset all channels to disabled
1. Set PPMin channels if available
1. Set SBUSin channels if available (**Not currently functional**)
1. Set received BT channels if available
1. Reset Center on channel > 1800us (If enabled)
1. Set auxiliary functions 1 then 2
1. Set analog channels 6 then 7
1. Set pan/tilt/roll channels
1. Any channels that haven't been used are set to Center (1500us)
1. Output to PPMout
1. Output to Bluetooth
1. Output to SBUS
1. Output PWM channels

# What's New
 * Channel viewer in GUI
 * More automated Firmware uploader
 * Board orientation now has completely customizable angles
 * SBUS support is now hardware based and fast
 * 4x PWM outputs available on A0-A3
 * 2x Analog inputs are available on A6,A7
 * Firmware combined, giving more freedom to remote Option 3 board
 * Some auxiliary functions available
 * Improved real-time data sending, reducing CPU load

# Download, Version 1.01 - Release Candidate 1

[Download - Head Tracker RC1](https://github.com/dlktdr/HeadTracker/raw/master/gui/bin/HeadTrackerGUI_x64%20-%20V1.01%20RC1.zip)
**No online firmware available, a copy is included in this zip**

  * Update May 7,2021 - Had the boards disconnect again, will have to postpone release a while longer.
  * Update May 10, 2021 - Here is RC1.. Bluetooth may randomly disconnect. For test purpose only, be sure to have an override switch programmed in case of Bluetooth signal loss.
  * May 15, 2021 - Fix Z Accel output issue. Re-download to get firmware
