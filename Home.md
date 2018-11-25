The idea of this project is automatically update and setup your [NVIDIA Jetson][NVIDIA Jetson] [TK1, TX1, TX2, TX2i] embedded board without wait a lot of time. Visit the [Official website](http://rnext.it/project/jetson-easy/)

Main features:
* [**Biddibi Boddibi Boo**](Biddibi-Boddibi-Boo) is an automatic  NVIDIA Jetson installer, from update&upgrade, patch the kernel or install [ROS][ROS]
* The [**Jetson_performance**](https://github.com/rbonghi/jetson_stats/wiki/jetson_performance) is a service to control the performance of the board, [**jetson_variables**](https://github.com/rbonghi/jetson_stats/wiki/jetson_variables) add new environments variables and [**jetson_release**](https://github.com/rbonghi/jetson_stats/wiki/jetson_release) show the information about the board.

If you want start with this toolkit you can write on the bash of your board:
```console
nvidia@tegra-ubuntu:~$ git clone https://github.com/rbonghi/jetson_easy.git
nvidia@tegra-ubuntu:~$ cd jetson_easy
nvidia@tegra-ubuntu:~/jetson_easy$ ./biddibi_boddibi_boo.sh
```

### Interactive user interface
When you launch the script you can read the information about your board, from user and hostname, release of the kernel to the NVIDIA Jetson hardware release if installed the version of [ROS][ROS]
![Biddibi Boddibi Boo - page 1](http://rnext.it/wp-content/uploads/2018/03/page1.jpg)

In second menu you can setup your board and setup which type of installation you like. Finally you can save and store all infromation in a file and use same setup for the future.
![Biddibi Boddibi Boo - page 2](http://rnext.it/wp-content/uploads/2018/03/page2.jpg)

Finally you can startup the installer and wait that **jetson_easy** complete the installation for you!

[NVIDIA]: https://www.nvidia.com/
[NVIDIA Jetson]: http://www.nvidia.com/object/embedded-systems-dev-kits-modules.html
[ROS]: http://www.ros.org/