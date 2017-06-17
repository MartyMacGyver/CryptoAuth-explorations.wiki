## Adding a header

The [AT88CK590 evaluation kit](http://www.atmel.com/tools/AT88CK590.aspx) dongle is in a simple plastic housing - pry the top and bottom halves apart to release the board.

At this point you can solder a standard 1x5 pin 0.1" socket header to the holes on the end, or run wires out. If you choose the latter, be sure to reinforce the wire at the board with hot glue or such (the solder joint between a wire and a board will not take a lot of flexing due to solder wicking and mechanical fatigue.)

Below, we see the dongle connected via the header to a breadboard, upon which is a ZIF-type SOIC-8 150mil test socket (an extremely handy tool if you are experimenting and expect to waste a few chips in the process) as well as an (unwired) SOIC-8 soldered to a DIP-8 carrier board for more durable prototyping.

[[[images/wired_to_ext_chip-s.jpg|frame]]](images/wired_to_ext_chip.jpg)

## I/O signalling

The MCU is the [Atmel AT90USB1287](http://www.atmel.com/images/doc7593.pdf).

Per [the schematic](http://www.atmel.com/Images/Atmel-CryptoAuth-AT88CK590_Schematics.pdf) [(local copy)](docs/Atmel-CryptoAuth-AT88CK590_Schematics.pdf), you'll have the following signals available on the header (MCU port name in parens where applicable):

* `Gnd` - ground
* `Vcc` - power +5V (100 mA to 500 mA, depending on what the USB port is configured for)
* `SDA (PB2)` - I<sup>2</sup>C data (3.9KΩ pull-up)
* `SCL (PB1)` - I<sup>2</sup>C clock (3.9KΩ pull-up)
* `/CS (PB0)` - chip select (active low) - wired to AES chip, unused in I<sup>2</sup>C mode

Note: `SO` (PB3), which wires to the AES chip, is not broken out.

The blue LEDs are mediated as follows:
* `AES (PD5)`
* `SHA (PD4)`
* `ECC (PD3)`

The four JTAG signals are broken out to pogo-friendly pads on the back of the board:
* `TCK (PF4)`
* `TMS (PF5)`
* `TDO (PF6)`
* `TDI (PF7)`

Even the differential USB signals are broken out to pads:
* `DM (D-)`
* `DP (D+)`

## Breadboarding

The SOIC chips are relatively easy to work with, and are quite inexpensive.

Note: at Mouser the part number may be suffixed with `-T` (tape) or `-B` (bulk).

As you can see in the photos, the chip markings are, fittingly, rather _cryptic_. It is a good practice to log the chip markings of the units you get so you can tell them apart later. Otherwise, learning to scan and detect chips in-circuit will be your first project.

Here are the `8-pin SOIC` (aka `8S1`) equivalents to the `8-UDFN (2x3)` (aka `8MA2`) chips the board comes with, linked to their pages at Microchip/Atmel:

* __ATAES132A-SHER__ - AES-128 device [(main page)](http://www.atmel.com/products/security-ics/cryptoauthentication/aes-128.aspx)
* __ATSHA204A-SSHDA__ - SHA-256 device [(main page)](http://www.atmel.com/products/security-ics/cryptoauthentication/sha-256.aspx)
* __ATECC108A-SSHDA__ - ECDSA NIST B283 / K283 ECC device [(main page)](http://www.atmel.com/products/security-ics/cryptoauthentication/ecc-256.aspx)
  * Not present on the board but a cousin to the more powerful ECC508A
* __ATECC508A-SSHDA__ - ECDSA NIST B283 / K283 / P256 ECC device with ECDH [(main page)](http://www.atmel.com/products/security-ics/cryptoauthentication/ecc-256.aspx)

The full datasheets for the ATECC108/508 devices are only available under NDA, making these devices less accessible to the maker / hobbyist. However, existing libraries on the manufacturer site and elsewhere should cover the common use cases (such as are necessary for IoT authentication and more basic functionality like random number generation and hashing functions).

* * *
