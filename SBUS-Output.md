# SBUS Output + Setup on a Radio Master TX16S + Taranis

Support for SBUS output is now supported on the Remote Board, see Option 3 for wiring. Main/Head board in alpha test (Hookup option 2), see [issue #27](https://github.com/dlktdr/HeadTracker/issues/27) for a test firmware.

## Setup on Radio Master TX16S

Thanks to [Rotorman/Risto](https://github.com/rotorman) for this guide.

I flashed it to my Arduino Nano 33 BLE Sense. Enabled tilt, roll, pan as channels 9,10 and 11 and connected the Nano 33 BLE Sense using three wires to TX16S AUX1:

### Connections
* GND to GND
* VIN to 5V pin of AUX1, and
* TX of Nano P1.03 (=non-inverted SBUS output) to RX of TX16S.
* TX16S AUX1 TX remains unconnected. The Arduino Nano 33 BLE Sense gets powered via RadioMaster TX16S AUX port, no extra power required.

### Settings in OpenTX
* SYSTEM -> HARDWARE -> Serial port (TTL) set to SBUS Trainer.
* In MODEL -> MODEL SETUP -> Trainer, set Mode to Master/Serial.

### Verification of all trainer channels at once
You can verify all the trainer channels at once by going into,
* In MODEL -> SPECIAL FUNCTIONS, configure SF1 to SC up as Trainer Chans and enabled it (square box on right)
* Go into (long roller press) Monitors -> Channels Monitor. Flipping Switch C up you can see all the trainer inputs easily.
* You most likely only want to override a few specific channels. So for your permanent setup choose TR(x) in mixes page on the specific channels you want.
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



