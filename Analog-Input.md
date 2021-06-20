[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/donate?hosted_button_id=NMU3B9Z82JB3A)
[![Join the Discord chat](https://img.shields.io/discord/827622724565467196?style=flat-square)](https://discord.gg/ux5hEaNSPQ)

# Analog Input Wiring

As of v1.0 the head tracker software supports two analog inputs on pins A6 and A7 with a 0 to 3.3V range. They can be used for anything you wish but the initial intention was for them to be used as a throttle and rudder input. This will allow you to use this software as a single handed controller. Using roll for aileron and tilt for elevator. Rudder can't use the pan output because if you spin your body the rudder will also change which is why it's using an analog input.

## Options

There are two setups for wiring below. The first option is the easiest but you will notice that the channels have some jitter on them. This is because it is using the Nano33BLE's 3.3V switch mode regulator for the reference voltage. All switch mode regulators have some ripple which ends up showing on the channels. **For most applications this will not matter so keep it simple**

If you need silky smooth analog. An option is to use an external 3.3v linear regulator which has a nice flat output. See the below for wiring

## Basic analog input

<br><br><br>
<img src="https://raw.githubusercontent.com/wiki/dlktdr/HeadTracker/media/analog/AnalogInput.png">
<br><br>

## Silky smooth analog input

Additional Parts required
* [AP7381-33V-A](https://www.digikey.ca/en/products/detail/diodes-incorporated/AP7381-33V-A/7914843) - 3.3V Linear Regulator
* [2.2uF Capacitor](https://www.digikey.ca/en/products/detail/samsung-electro-mechanics/CL31B225KBHVPNE/5961219) > 20V Rated
* [1uF Capacitor](https://www.digikey.ca/en/products/detail/samsung-electro-mechanics/CL31F105ZBFNNNE/3886862) > 3.3V Rated

I picked larger surface mount capacitors above so that you can solder them directly onto the 3.3V linear regulator, making a clean setup. Another trick is you can solder the VOUT pin onto the 5V Pad of the BLE. Normally this pad isn't connected to anything so you can use it as a mount and no extra wires are dangling around. (**DO NOT** solder the SJ1 pad on the bottom of the board if you do this)

### Schematic
<img src="https://raw.githubusercontent.com/wiki/dlktdr/HeadTracker/media/analog/AnalogInputLinReg.png">
<br><br>

### Photo
<img src="https://raw.githubusercontent.com/wiki/dlktdr/HeadTracker/media/analog/AnalogInputLinRegWiring.png">

## GUI Settings
* Analog channel settings are under the Extras Tab in the GUI
* Gain sets the scale in uS/Volt. A 0-3.3V signal with a max channel value of 1024us works out to 1024/3.3=310.3 (Which is the GUI default)
* Offset allows you to tweak the zero point for your signal, if your pot doesn't go all the way to zero for instance.
* Inverting an analog channel isn't as obvious but it can be done in the GUI instead of re-wiring. Set the gain to negative (-310.3) and set offset to 1012