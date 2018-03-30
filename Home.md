The idea of this project is automatically update and setup your [NVIDIA Jetson][NVIDIA Jetson] [TK1, TX1, TX2, TX2i] embedded board without wait a lot of time. Visit the [Official website](http://rnext.it/project/jetson-easy/)

Main features:
* [**Biddibi Boddibi Boo**](Biddibi-Boddibi-Boo) is an automatic  NVIDIA Jetson installer, from update&upgrade, patch the kernel or install [ROS][ROS]
* The [**Jetson_performance**](jetson_performance) is a service to control the performance of the board, [**jetson_variables**](jetson_variables) add new environments variables and [**jetson_release**](jetson_release) show the information about the board.

If you want start with this toolkit you can write on the bash of your board:
```console
nvidia@tegra-ubuntu:~$ https://github.com/rbonghi/jetson_easy.git
nvidia@tegra-ubuntu:~$ cd jetson_easy
nvidia@tegra-ubuntu:~/jetson_easy$ ./biddibi_boddibi_boo.sh
```

[NVIDIA]: https://www.nvidia.com/
[NVIDIA Jetson]: http://www.nvidia.com/object/embedded-systems-dev-kits-modules.html
[ROS]: http://www.ros.org/