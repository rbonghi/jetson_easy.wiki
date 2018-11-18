The **jetson_easy** store all data in a folder called "**config**" inside that is written a file **setup.txt**

Folder organization:
```
config/
   - setup.txt
   - X-config.sh (optional)
   - {project}.rosinstall (optional)
```



If you want write an extra script or add your ROS .rosinstall file in your project follow the this guides:
* [Add ws-tool script](Configuration-file-and-folder#add-ws-tool-script)
* [Add an extra script](Configuration-file-and-folder#add-extra-script)

## setup.txt

## Personalize configuration file

If you want personalize your script you can rename the folder name and add extra options for your NVIDIA Jetson, following the tree (chaging **{NAME}** with your new folder name)
```
{NAME}/
   - setup.txt
   - X-{NAME}.sh (optional)
   - {project}.rosinstall (optional)
```

To build your personalized configuration file, I suggest to follow this steps:
1. Launch **./biddibi_boddibi_boo.sh**
2. **Save** the configuration
3. **Close** the script
4. **Rename** the folder project name

# Add ws-tool script

If in your NVIDIA Jetson you want add an extra .rosinstall file following [ROS wstool](http://wiki.ros.org/wstool) you can add the file in the config folder and when the system run in the "ROS" configuration you can select your file like this image:

For other information you can follow this tutorial to build your file: [rosws_tutorial](http://docs.ros.org/independent/api/rosinstall/html/rosws_tutorial.html)

# Add extra script

To build your extra script 




