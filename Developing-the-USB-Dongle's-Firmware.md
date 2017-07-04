## Build the Firmware

The latest code [in the main repo on `master`](https://github.com/MartyMacGyver/CryptoAuth-explorations) is modded.

The code [in the main repo[tagged `baseline`](https://github.com/MartyMacGyver/CryptoAuth-explorations/tree/baseline) is the unmodified code (just cleaned up so as to build more readily in Atmel Studio 7).

* * *

Open `CombinedLibraries.atsln`

*   We need to build the HID version. There are some configs to choose from:

    *   `OutputConfigAT88ubaseECC108` is the default one initially
    *   `OutputConfigDefault` appears to be exactly the same

If you're doing this from the original unmodified code (not what's in the repo):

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
