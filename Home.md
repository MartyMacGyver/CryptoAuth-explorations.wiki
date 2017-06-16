[[[images/wired_to_ext_chip-crop.jpg|frame]]](images/wired_to_ext_chip.jpg)

Welcome to the CryptoAuth-explorations wiki!
Explorations of the Atmel CryptoAuthentication devices, particularly the AT88CK590 eval kit
* * *

# TODO

*   Split this page into multiple pages
*   Adding a connector - easy!
*   before and after firmware number images, etc.
*   Jumpering for DFU - not so easy, but looking at making this a one-time necessity
*   Set I2C address of a device on the board = can't see after that
*   At that point the same device on the bus externally is what it sees

_I usually try to be platform agnostic but many / most of the tools used here are Windows-only._

_I'm currently testing and developing this using Windows 7 Pro (64-bit)._

* * *

## Modding the dongle's firmware

Install [Atmel Studio 7](http://www.microchip.com/development-tools/atmel-studio-7):

*   [If the install hangs](http://www.avrfreaks.net/forum/atmel-studio-701006-installation-hangs) (old problem that may have been resolved)
*   If you get the following warning:

    *   _Please install the following Windows Updates:_
    *   _[Optional Windows Updates (Data Visualizer Rendering): KB2978092](https://support.microsoft.com/en-us/help/2978092)_
*   Check if you have the update (you probably do). You can lick "Next" to ignore this. More details [here](http://www.avrfreaks.net/forum/solved-atmel-studio-update-wont-install-flags-ms-update-kb2999226)
*   [More install notes here](http://www.avrfreaks.net/forum/atmel-studio-701416701417?page=all) as well.
*   This will ask to install the _**ATmega_DFP**_ pack on project startup - do so
*   The _Device Pack Manager_ is intriguing but no changes are needed there

Get the _"Atmel CryptoAuth AT88CK590 Project C code"_:

*   You can get it [direct from Atmel](http://www.atmel.com/tools/AT88CK590.aspx) (at the bottom of the page)
*   --or--
*   See [my modded version(s) in Github](https://github.com/MartyMacGyver/CryptoAuth-explorations)
*   Advantage: you can immediately compile by opening `DevelopmentKits\AT88CK590\CombinedLibraries\AtmelStudio6\CombinedLibraries\CombinedLibraries.atsln`

That's a long path... but you should see the other paths in there. This leads to another point: the path to the root dir of the firmware tree needs to be relatively short. Otherwise, it can cause weird build errors (e.g., `..\..\..\modules\usb\device_chap9\usb_standard_request.h: No such file or directory`) when a file is very obviously present.

Why? Because NTFS is limited to 260 character path lengths, and there are a lot of relative references like the one shown that push the path length sent to GCC over the limit.

* * *

### Build the firmware

Open `CombinedLibraries.atsln`

*   We need to build the HID version. There are some configs to choose from:

    *   `OutputConfigAT88ubaseECC108` is the default one initially
    *   `OutputConfigDefault` appears to be exactly the same

If you're doing this from the original unmodified code:

*   Edit `DevelopmentKits\AT88CK590\CombinedLibraries\KitModules\Combined_Discover.h`
    *   Choose a #define (this guide covers the CK590)
*   Edit `DevelopmentKits\AT88CK590\CombinedLibraries\KitModules\parserKitMicrobaseCombined.c`
    *   Update the version number here if you want (it'll be a nice visual indicator that things are working right)

When you successfully build the unmodded package, you get:

    Program Memory Usage : 18314 bytes 14.0 % Full
    Data Memory Usage : 5193 bytes 63.4 % Full
    EEPROM Memory Usage : 1 bytes 0.0 % Full

So, a fair amount of room for modding!

Build outputs are in `DevelopmentKits\AT88CK590\CombinedLibraries\AtmelStudio6\CombinedLibraries\OutputConfigDefault`

*   `590HID Firmware 1_0_5.hex` = original firmware (in the `FirmwareFiles` folder)
*   `CombinedLibrariesHid.hex` = your freshly-made firmware

* * *

### DFU

To load it, we use [Atmel's Flip 3.4.7](http://www.atmel.com/tools/flip.aspx):

Per [http://www.atmel.com/images/doc7769.pdf](http://www.atmel.com/images/doc7769.pdf), during reset the HWB needs to be pulled low after RST goes low, and held low for a bit after RST goes high.

Since reset occurs at power-on, an easy way is to bodge a wire from the HWB line to a momentary or normally-open switch to ground. Switch that shunt on, plug it in, switch it off, and you should be in DFU mode (red LED on; blue LEDs should neither flash, turn on or stay on)

Sadly, there is no pad broken out for this, but the bottom of C8 is convenient for this.

(Schematic ref. here)

Here we see a bit of breadboard wire pointing to where you would add that HWB wire.

(Photo here)

Sure would be nice to be able to trigger this from software, eh? More info at [http://www.atmel.com/Images/doc7618.pdf](http://www.atmel.com/Images/doc7618.pdf)

The enterprising user might add code to jump to the bootloader (e.g., `asm volatile ("ijmp" ::"z" (0xF000));`) on receiving a certain command over USB. How? Coming soon!

Either way, you'll need to trigger HWB electrically at least once, so get used to how to do it safely. Adding a fine wire to a momentary switch or something? Good! Trying to do it via a breadboard wire, a USB extension cable and a steady hand? Not wise. (But do-able if you are ready to buy another board if you slip...)

* * *

Updating firmware

**DO NOT FLASH** `CombinedLibrariesCdc.hex`!!!

[http://www.avrfreaks.net/forum/at90usb1286-atlibusbdfudll-not-found-windows-7](http://www.avrfreaks.net/forum/at90usb1286-atlibusbdfudll-not-found-windows-7)

--> Replace the `AT90USB128` driver with the one in `C:\Atmel\Flip 3.4.7\usb`

(...which is just an old version of the same lib. `1.2.2.0` works, `1.2.3.0` doesn't. No idea why.)

File -> Load Hex file

Choose the firmware you built (or the original `590HID Firmware 1_0_5.hex` to fall back): `DevelopmentKits\AT88CK590\CombinedLibraries\AtmelStudio6\CombinedLibraries\OutputConfigDefault\CombinedLibrariesHid.hex`

Operations Flow:

Erase -> Program -> Verify

Click "Run" - should flash successfully

Tick "Reset" and click "Start Application" to reboot the board.

Run ACES and see that things are good!


