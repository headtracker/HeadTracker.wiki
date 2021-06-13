# SBUS setup on a RadioMaster TX16S and on a Taranis

## Setup on RadioMaster TX16S

You can connect your HeadTracker based on Arduino Nano 33 BLE / BLE Sense to TX16S AUX1 or AUX2 port as follows:

### Connections (AUX1 or AUX2)
* GND to GND
* VIN to 5V pin, and
* TX of Nano P1.03 (=non-inverted SBUS output) to RX of TX16S

TX16S AUX TX remains unconnected. The Arduino Nano 33 BLE / BLE Sense gets powered via RadioMaster TX16S AUX port, no extra power is required.

### Settings in OpenTX/EdgeTX
* set SYSTEM -> HARDWARE -> Serial port (TTL) to SBUS Trainer
* In MODEL -> MODEL SETUP -> Trainer, set Mode to Master/Serial

### Verification of all trainer channels at once
You can verify all the trainer channels at once by:
* In MODEL -> SPECIAL FUNCTIONS, configure arbitrary SF to activate on a switch (for example _SC up_), as function, choose _Trainer_ and as value _Chans_. Be sure to enable it (tick the box)
* Go into (long roller press) Monitors -> Channels Monitor. Flipping Switch C up, you can see all the trainer inputs easily.
* You most likely only want to override a few specific channels. For your permanent setup choose TR(x) in mixes page on the specific channels you want.

### Connection Diagram for Radio Master TX16S

<img src="https://github.com/dlktdr/HeadTracker/raw/master/docs/BLEHookupRMTX16S.png"  width="800"><br><br>

## Connections for Taranis x9D, Same setup as above

Thanks to [SilentZen](https://github.com/SilentZen) for this.

Pins,
* 1 (Ground)
* 2 (VMAIN)
* 4 (UART_R-SBUS_INPUT)

<img src="https://user-images.githubusercontent.com/16260816/113578745-33aa1500-961b-11eb-9a73-cab76ea4911d.PNG" width="800"><br><br>
<img src="https://user-images.githubusercontent.com/16260816/113579100-b9c65b80-961b-11eb-973e-ed3e8a1afebd.jpg">