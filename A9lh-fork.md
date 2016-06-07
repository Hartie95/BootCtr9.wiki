# Arm9loaderhax BootCTR9 Fork

This fork of ARM9loaderhax supports the direct loading of on arm9bootloader.bin into the memory. Besides this it supports loading a arm9laoderhax.bin as fallback, and it will directly setup the ARM11 thread for the upcoming ARM11-API.

## How to install it

After the compilation you'll have three files in the **data_output** directory:

* arm9loaderhax.3dsx
* arm9loaderhax.bin
* arm9loaderhax.pack

The *.pack* file contains all the content that will be installed (in case of a full package, your console-unique data too), and has to be placed in the root of your SD card.

The *.bin* file is an indipendent payload that can be launched from Brahma2, CakeHax, Arm9LoaderHax itself (mainly for update the exploit), and so on.
It is the installeing software, once you find your way to launch it, just follow the instruction.

The *.3dsx* file is a pre-buildt Brahma2 3dsx that can be launched on consoles with firmware below 9.2 through the Homebrew Launcher.
It is a loader for the *.bin* file, wich is included in the 3dsx.

## Software Update

When some essential parts of the software will be released, you'll be able to update your setup with the installer by using  *.pack* files that i will provide in future releases.

## How to Update it
