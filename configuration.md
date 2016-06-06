# The configuration file

To know what it should load and do, BootCTR9 needs a configuration file, that's based on BootCTR ones.



## BootCTR9s main configuration

The main option of BootCTR9 itself are in the [BOOTCTR9] region of your configuration 

| Name                  | Description                                     | Default Value |
| --------------------- | ----------------------------------------------  | ------------- |
| key_delay             | Time in ms to wait for a button press           | 100             |
| enableAutosoftboot    | Enable or disable the automatic selection of the latest selected configuration on softboot (for example KEY_UP)                                                           | 0             |
| enableSoftbootSplash  | Enable or disable splashes and animation on softboot | 0        |
| boot_splash           | Enables or disables the splash or animation that is shown while waiting for a button press. This also defines the type of media that is shown                         | 0             |
| boot_splash_image     | Path to the image or animation you want to use as boot splash | |
| fileLog               | Enables or disables the logging to a file       | 0             |
| screenLog             | Enable or disable the printing of debug output to the screen | 0 |
| screenEnabled         | Enable or disable the Screen at boot            | 1             | 
| screenBrightness      | Set the screen brightness used while BootCTR9 is running | 0xFF |

## Payload configuration

This category allows you to defines on which buttonpress which payload is loaded. It also defines how BootCTR9 should load it. 

| Name                  | Description                                                                    | Default Value |
| --------------------- | ------------------------------------------------------------------------------ | ------------- |
| path                  | The path of the payload BootCTR9 should load                                   |               |
| delay                 | The delay between loading the payload and jumping to it                        | 0             |
| payload               | The payload time, this is only left in for backwards compatibility with BootCTRs configution, to show error messages of the user tries to load a .3dsx file                                            | -1            |
| offset                | The payloads arm9 binary offset, for arm9loaderhax payloads this should be 0, for .dat payloads its normaly 0x12000                                                                                      | 0x0           |
| enableSoftbootSplash  | Enables or disables the splashscreen or animation on Softboot                  | 0             |
| splash                | Enables or disables the splash or animation that is shown before the delay and jumping to the payload. This also defines the type of media that is shown                                               | 0             |
| splash_image          | Path to the image or animation you want to use as splash image for the payload |               |
| screenEnabled         | Enables or disables the screen when jumping to the screen                      | 1             |
| screenBrightness      | Sets the payloads screen brightness                                            | 0xFF          |
| enablePathFix         | This got included mainly for LumaCFW and allows you to simple drag and drop lumas payload to your SD-card, without the need to always use the path changer.                                           | 0             |

## Splash types

| Value | Result                                                                               |
| ----- | ------------------------------------------------------------------------------------ |
| 0     | The splash screen is disabled                                                        |
| 1     | An Splash images it used                                                             |
| 2     | An ASCII splash is shown                                                             |
| 3     | An Splash images it used, if its not loadable an ASCII splash is used as fallback    |
| 4     | An animation it used, if its not loadable an ASCII splash is used as fallback        |

