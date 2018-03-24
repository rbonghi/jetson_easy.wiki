This script generate the easy environment variables to know which is your Hardware version of the Jetson and which Jetpack you have already installed.

From your shell you can write `jetson_release` and will be a message look like:
```bash
nvidia@tegra-ubuntu:~$ jetson_release 
NVIDIA Jetson TX1
Jetpack 3.1 [L4T 28.1]
CUDA 8.0.84
```

Otherwise you can load this variables locate in `/usr/local/bin/jetson_release`:
* `JETSON_BOARD` - The version of your NVIDIA Jetson [TK1, TX1, TX2]
* `JETSON_DESCRIPTION` - Verbose description of your NVIDIA Jetson board
* `JETSON_L4T` = (`JETSON_L4T_RELEASE`.`JETSON_L4T_REVISION`) - It's the version of Linux For Tegra (L4T) installed
* `JETSON_JETPACK` - Verbose description of the NVIDIA Jetpack installed
* `JETSON_CUDA` - Cuda version

Cooming soon:
* `JETSON_VISIONWORKS` - Visionworks version