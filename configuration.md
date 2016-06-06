# The configuration file

To know what it should load and do, BootCTR9 needs a configuration file, that's based on BootCTR ones.



## BootCTR9s main configuration

The main option of BootCTR9 itself are in the [BOOTCTR9] region of your configuration 

| Name                  | Description                                 |
| --------------------- | -----------                                 |
| key_delay             | Time in ms to wait for a button press           |
| enableAutosoftboot    | Enable or disable the automatic selection of the latest selected configuration on softboot (for example KEY_UP) |
| enableSoftbootSplash  | Enable or disable splashes and animation on softboot |
| boot_splash           | Enables or disables the splash or animation that is shown wile waiting for a button press. This also defines the type of media that is shown |
| boot_splash_image     | Path to the image or animation you want to use as boot splash |
| fileLog               | Enables or disables the logging to a file |
| screenLog             | Enable or disable the printing of debug output to the screen |
| screenEnabled         | Enable or disable the Screen at boot |
| screenBrightness      | Set the screen brightness used while BootCTR9 is running |

## Payload configuration

| Name                  | Description                   |
| --------------------- | ------------                  |
| path                  | Description                   |
| delay                 | Description                   |
| payload               | Description                   |
| offset                | Description                   |
| splash                | Description                   |
| splash_image          | Description                   |
| enableSoftbootSplash  | Description                   |
| screenEnabled         | Description                   |
| screenBrightness      | Description                   |
| enablePathFix         | Description                   |

