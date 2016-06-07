# How to build it

## BootCTR9 Dev builds 
BootCTR9 Dev Builds are frequently released on gbatemp, check out the arm9loaderhax technical discussion thread to find them.

## Requirements
### BootCTR9

* devkitARM r45

### BootCTRs ARM9loaderhax fork

* devkitARM r45
* libctru (ver. 1.0.0)
* Python 2.7 with PyCcrypto
* GCC or MinGW (Only needed to compile the buildt-in tool, you can download a pre-compiled windows build here, place it in common folder)

## Build commands
* **make** : This will compile all the files
* **make bootloader** : This will only build BootCTR9 (arm9bootloader.bin) and the BootCTR9 loader (armloaderhax.bin)
* **make hax** : This will skip the 3DSX installer compilation
* **make stage2_update** : This will generate an updater pack with only the secondary payload, mainly for updating the exploit files.