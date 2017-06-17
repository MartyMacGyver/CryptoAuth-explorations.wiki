## Install [Atmel Studio 7](http://www.microchip.com/development-tools/atmel-studio-7):

*   [If the install hangs](http://www.avrfreaks.net/forum/atmel-studio-701006-installation-hangs) (old problem that may have been resolved)
*   If you get the following warning:

    *   _Please install the following Windows Updates:_
    *   _[Optional Windows Updates (Data Visualizer Rendering): KB2978092](https://support.microsoft.com/en-us/help/2978092)_
*   Check if you have the update (you probably do). You can click "Next" to ignore this. More details [in this thread](http://www.avrfreaks.net/forum/solved-atmel-studio-update-wont-install-flags-ms-update-kb2999226)
*   More install notes [in this thread](http://www.avrfreaks.net/forum/atmel-studio-701416701417?page=all) as well.
*   This will ask to install the _**ATmega_DFP**_ pack on project startup - do so
*   The _Device Pack Manager_ is intriguing but no changes are needed there

* * *

## Get the _"Atmel CryptoAuth AT88CK590 Project C code"_:

*   You can get it [direct from Atmel](http://www.atmel.com/tools/AT88CK590.aspx) (at the bottom of the page)
    *   ___-- or --___
*   See [my modded version(s) here in the Code tab](/MartyMacGyver/CryptoAuth-explorations)
    *   Advantage: you can immediately compile by opening:

`DevelopmentKits\AT88CK590\CombinedLibraries\AtmelStudio6\CombinedLibraries\CombinedLibraries.atsln`

That's a long path... there are even longer paths in the codebase. This leads to another caveat: the path to the root dir of the firmware tree needs to be relatively short. Otherwise, it can cause weird build errors (e.g., "`..\..\..\modules\usb\device_chap9\usb_standard_request.h: No such file or directory`") when a file is very obviously present.

(Why? Because NTFS is limited to 260 character path lengths, and there are a lot of relative references like the one shown that push the path length sent to GCC over the limit.)

* * *
