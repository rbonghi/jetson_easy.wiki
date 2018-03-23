This script generate the easy environment variables to know which is your Hardware version of the Jetson and which Jetpack you have already installed.

This file is locate in `/usr/local/bin/jetson_release`

When you load this script in your code you have this variables:
* `JETSON_BOARD` - The version of your NVIDIA Jetson [TK1, TX1, TX2]
* `JETSON_DESCRIPTION` - The verbose description of your NVIDIA Jetson board
* `JETSON_L4T` = (`JETSON_L4T_RELEASE`.`JETSON_L4T_REVISION`) - It's the version of Linux For Tegra (L4T) installed
* `JETSON_JETPACK` - The verbose description of the NVIDIA Jetpack installed