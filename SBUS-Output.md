# SBUS setup on a RadioMaster TX16S and on a Taranis

As of v2, HeadTracker supports SBUS output by default on pin P1.03. It is activated always, thus there is no GUI checkbox to activate it. In case you need an inverted SBUS signal, attach to pin P1.10 instead.

## Setup on RadioMaster TX16S

You can connect your HeadTracker based on Arduino Nano 33 BLE / BLE Sense to TX16S AUX1 or AUX2 port as follows:

### Connections (AUX1 or AUX2)
* GND to GND
* VIN to 5V pin, and
* TX of Nano P1.03 (=non-inverted SBUS output) to RX of TX16S

TX16S AUX TX remains unconnected. The Arduino Nano 33 BLE / BLE Sense gets powered via RadioMaster TX16S AUX port, no extra power is required.

<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/BLEHookupRMTX16S.png"  width="800"><br><br>

### Settings in OpenTX
* set SYSTEM -> HARDWARE -> Serial port (TTL) to SBUS Trainer

[[media/sbus/sbus_opentx_step1.png]]

Please note that OpenTX (up to v2.3.12) erroneously lists TTL for serial ports - TX16S uses 3.3V logic levels!

* In MODEL -> MODEL SETUP -> Trainer, set Mode to Master/Serial

[[media/sbus/sbus_opentx_step2.png]]

* You can assign a switch to enable/disable input from HeadTracker. For this, lets create a special function for `Trainer` `Chans` and enable it (the rightmost checkbox). The following example uses switch C position up for HeadTracker activation:

[[media/sbus/sbus_opentx_step3.png]]

#### Verifying the operation

* To verify that all works as expected, select from main menu (long roller press) Monitors:

[[media/sbus/sbus_opentx_step4.png]]

* Check the channel values in Channels Monitor. Flipping switch C up, should show the HeadTracer channels in the upper bars of each channel:

[[media/sbus/sbus_opentx_step5.png]]

With SBUS, you can transmit up to 16 channels to your radio.

* You most likely only want to override a few specific channels. For your permanent setup choose TR(x) in mixes page on the specific channels you want.

## Connections for Taranis x9D, Same setup as above

Thanks to [SilentZen](https://github.com/SilentZen) for this.

Pins,
* 1 (Ground)
* 2 (VMAIN)
* 4 (UART_R-SBUS_INPUT)

<img src="https://user-images.githubusercontent.com/16260816/113578745-33aa1500-961b-11eb-9a73-cab76ea4911d.PNG" width="800"><br><br>
<img src="https://user-images.githubusercontent.com/16260816/113579100-b9c65b80-961b-11eb-973e-ed3e8a1afebd.jpg">