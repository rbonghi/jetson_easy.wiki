If you want run the DEBUG mode you can only create a new file called "DEBUG" inside the folder of the project
```console
nvidia@tegra-ubuntu:~$ cd jetson_easy
nvidia@tegra-ubuntu:~/jetson_easy$ touch DEBUG
```
The system run in debug MODE and you can use this toolkit on your PC.

If you want emulate an NVIDIA Jetson you can edit the file DEBUG and add environment variables, look like this example:
```bash
JESTON_BOARD="TX2"
JETSON_DESCRIPTION="DEBUG test $JESTON_BOARD"
JETSON_L4T="28.1"
JETSON_JETPACK="XX.X"
JETSON_CUDA="7.0.1"
```