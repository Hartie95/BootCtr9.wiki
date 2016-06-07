# How to build it

## BootCTR9 Dev builds 
BootCTR9 Dev Builds are frequently released on gbatemp, check out the arm9loaderhax technical discussion thread to find them.

## Requirements
### BootCTR9

* devkitARM r45

### BootCTRs ARM9loaderhax fork

#### Software

* devkitARM r45
* libctru (ver. 1.0.0)
* Python 2.7 with PyCcrypto
* GCC or MinGW (Only needed to compile the buildt-in tool, you can download a pre-compiled windows build here, place it in common folder)

#### Files

Some files are needed in order to make the setup compilable, be sure to put the following files in the **data_input** folder, you have to find them on your own:

| Name                  | Description                                    | SHA-256                                   |
| --------------------- | ---------------------------------------------- | ----------------------------------------- |
| **new3ds10.firm**     | New3DS NATIVE_FIRM from system version 10.2.   | d253c1cc0a5ffac6b383dac1827cfb3b2d3d566c6a1a8e5254e389c2950623e5 |
| **new3ds90.firm**     | New3DS NATIVE_FIRM from system version 9.0.    | d7be76e1813f398dcea85572d0c058f7954761a1d5ea03b5eb5047ac63ac5d6b |
| **secret_sector.bin** | The New 3DS secret 0x96 key sector.            |    82f2730d2c2da3f30165f987fdccac5cbab24b4e5f65c981cd7be6f438e6d9d3 |
| **otp.bin**           | A dump of your console OTP data from region 0x10012000-0x10012100. Using other console's OTP will result in a brick. |     |


## Build commands
* **make** : This will compile all the files
* **make bootloader** : This will only build BootCTR9 (arm9bootloader.bin) and the BootCTR9 loader (armloaderhax.bin)
* **make hax** : This will skip the 3DSX installer compilation
* **make stage2_update** : This will generate an updater pack with only the secondary payload, mainly for updating the exploit files.