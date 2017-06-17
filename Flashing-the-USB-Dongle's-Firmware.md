## Entering DFU Mode

Per [http://www.atmel.com/images/doc7769.pdf](http://www.atmel.com/images/doc7769.pdf), during reset the HWB needs to be pulled low after RST goes low, and held low for a bit after RST goes high.

Since reset occurs at power-on, an easy way is to bodge a wire from the HWB line to a momentary or normally-open switch to ground. Switch that shunt on, plug it in, switch it off, and you should be in DFU mode (red LED on; blue LEDs should neither flash, turn on or stay on)

Sadly, there is no pad broken out for this, but the bottom of C8 is convenient for momentary grounding (I put a bit of putty atop the ground points to reduce the chance I'd short anything). Here's the circuit:

[[[images/schematic_detail-HWB.png|frame]]](images/schematic_detail-HWB.png)

Here we see a bit of breadboard wire pointing to where you would short HWB to ground:

[[[images/DFU_via_HWB_grounding.jpg|frame]]](images/DFU_via_HWB_grounding.jpg)

Sure would be nice to be able to trigger this from software, eh? __The `dev_software_dfu_init` of the code has a firmware rev that will allow software triggering of DFU mode (WIP).__ More info at [http://www.atmel.com/Images/doc7618.pdf](http://www.atmel.com/Images/doc7618.pdf)

Either way, you'll need to trigger HWB electrically at least once, so get used to how to do it safely. Adding a fine wire to a momentary switch or something? Good! Trying to do it via a breadboard wire, a USB extension cable and a steady hand? Not wise. (But do-able if you are ready to buy another board if you slip... some non-condictive putty and a USB extension cable are your friends here.)

* * *

## Updating the Firmware

To load the firmware, we use [Atmel's Flip 3.4.7](http://www.atmel.com/tools/flip.aspx):

**DO NOT FLASH** `CombinedLibrariesCdc.hex`!

[http://www.avrfreaks.net/forum/at90usb1286-atlibusbdfudll-not-found-windows-7](http://www.avrfreaks.net/forum/at90usb1286-atlibusbdfudll-not-found-windows-7)

--> Replace the `AT90USB128` driver with the one in `C:\Atmel\Flip 3.4.7\usb`

(...which is just an old version of the same lib. `1.2.2.0` works, `1.2.3.0` doesn't. No idea why.)

`File -> Load Hex file`

Choose the firmware you built (or the original `590HID Firmware 1_0_5.hex` to fall back): `DevelopmentKits\AT88CK590\CombinedLibraries\AtmelStudio6\CombinedLibraries\OutputConfigDefault\CombinedLibrariesHid.hex`

Operational Flow:

* Erase -> Program -> Verify
* Click "Run" - should flash successfully
* Tick "Reset" and click "Start Application" to reboot the board.
* Run ACES and see that things are good!


* * *
