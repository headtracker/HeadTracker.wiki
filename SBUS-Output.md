# SBUS setup on a RadioMaster TX16S and on a Taranis

As of v2, HeadTracker supports SBUS output by default on pin P1.03. It is activated always, thus there is no GUI checkbox to activate it. In case you need an inverted SBUS signal, attach to pin P1.10 instead (as of future FW 2.1x, SBUS out will always be via P1.03 and there will be an option in GUI to select if the signal should be output normal or inverted). With SBUS, you can transmit up to 16 channels from HeadTracker to your radio.

## Setup on RadioMaster TX16S

You can connect your HeadTracker based on Arduino Nano 33 BLE / BLE Sense to TX16S AUX1 or AUX2 port as follows:

### Connections (AUX1 or AUX2)
* GND to GND
* VIN to 5V pin, and
* TX of Nano P1.03 (=non-inverted SBUS output) to RX of TX16S

TX16S AUX TX remains unconnected. The Arduino Nano 33 BLE / BLE Sense gets powered via RadioMaster TX16S AUX port, no extra power is required.

<img src="https://raw.githubusercontent.com/wiki/dlktdr/HeadTracker/media/hookupoptions/BLEHookupRMTX16S.png" width="800"><br><br>

### Settings in EdgeTX/OpenTX
* set SYSTEM -> HARDWARE -> Serial port to SBUS Trainer (left image shows EdgeTX, right image OpenTX):

<img src="https://raw.githubusercontent.com/wiki/dlktdr/HeadTracker/media/sbus/sbus_edgetx_step1.png" width="400"> <img src="https://raw.githubusercontent.com/wiki/dlktdr/HeadTracker/media/sbus/sbus_opentx_step1.png" width="400">

Please note that OpenTX (up to v2.3.12) erroneously lists TTL for serial ports - TX16S uses 3.3V logic levels!

* In MODEL -> MODEL SETUP -> Trainer, set Mode to Master/Serial

<img src="https://raw.githubusercontent.com/wiki/dlktdr/HeadTracker/media/sbus/sbus_edgetx_step2.png" width="400"> <img src="https://raw.githubusercontent.com/wiki/dlktdr/HeadTracker/media/sbus/sbus_opentx_step2.png" width="400">

* For testing purposes, the next example enables all 16 SBUS channels from HeadTracker. Lets create for this under MODEL -> SPECIAL FUNCTIONS a special function `Trainer` with value `Chans` and lets enable it (tick the checkbox). The following example uses switch C position up for overriding all 16 SBUS channels with data from HeadTracker:

<img src="https://raw.githubusercontent.com/wiki/dlktdr/HeadTracker/media/sbus/sbus_edgetx_step3.png" width="400"> <img src="https://raw.githubusercontent.com/wiki/dlktdr/HeadTracker/media/sbus/sbus_opentx_step3.png" width="400">

In a permanent setup, you most likely only want to override a few specific channels from HeadTracker - for this, skip the special function and choose TR(x) in mixes page on the specific channels you want to include, instead.

#### Verifying the operation

* To verify that all works as expected, select from main menu (long roller press) Channel Monitor (EdgeTX) or Monitors (OpenTX):

<img src="https://raw.githubusercontent.com/wiki/dlktdr/HeadTracker/media/sbus/sbus_edgetx_step4.png" width="400"> <img src="https://raw.githubusercontent.com/wiki/dlktdr/HeadTracker/media/sbus/sbus_opentx_step4.png" width="400">

* Check the channel values in the channel monitor. Flipping switch C up, should show the HeadTracker channels in the upper bars of each channel (the examples here show a signal for only the first 3 channels):

<img src="https://raw.githubusercontent.com/wiki/dlktdr/HeadTracker/media/sbus/sbus_edgetx_step5.png" width="400"> <img src="https://raw.githubusercontent.com/wiki/dlktdr/HeadTracker/media/sbus/sbus_opentx_step5.png" width="400">

## Connections for Taranis x9D, Same setup as above

Thanks to [SilentZen](https://github.com/SilentZen) for this.

Pins,
* 1 (Ground)
* 2 (VMAIN)
* 4 (UART_R-SBUS_INPUT)

<img src="https://user-images.githubusercontent.com/16260816/113578745-33aa1500-961b-11eb-9a73-cab76ea4911d.PNG" width="800"><br><br>
<img src="https://user-images.githubusercontent.com/16260816/113579100-b9c65b80-961b-11eb-973e-ed3e8a1afebd.jpg">