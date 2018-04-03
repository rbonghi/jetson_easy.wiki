This module update the kernel and add new driver not in default, but usual in experimentation and robotics:
* FTDI driver
* ACM port

This script download the last version of the NVIDIA Jetson kernel and from sources downloaded in the folder `KERNEL_DOWNLOAD_FOLDER` update the code.

## Variables stored
In your setup folder after save the 
```bash
KERNEL_DOWNLOAD_FOLDER="/usr/src"
KERNEL_PATCH_LIST=""
KERNEL_REMOVE_FOLDER="yes"
```