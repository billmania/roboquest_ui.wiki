[rq_ui Issue 153](https://github.com/billmania/roboquest_ui/issues/153) requires a mechanism allowing the user to change the ROS configuration of the Roboquest user interface. This is accomplished by moving two configuration files into the persistent file space, so the user can make changes.

The two files are:
1. src/ros_interfaces.js
1. public/js/widget_interface.js

To edit the files, the user must use ssh to gain access to the robot's filesystem and then use a local text editor to make changes. It's also possible to maintain copies of each file in some external filesystem, and then copy them to the robot.

This implementation consists of several enhancements:
## Modify the Dockerfile

Don't copy the ros_interfaces.js file from the src directory to the public/js directory and don't modify the copy. This is now done by start.sh

## Separate the widgetInterface object from the public/js/widget_config.js module

The definition of the widgetInterface object was removed from widget_config.js and placed in the new file widget_interface.js. widget_interface.js is included by index.htm now.

## Modify scripts/start.sh

If either ros_interfaces.js or widget_interface.js doesn't exist in the PERSIST directory (/opt/persist_ui), copy the missing file(s) from the container.

If the files do exist in the PERSIST directory, copy ros_interfaces.js to the src directory. Copy a modified version to the public/js directory. Copy widget_interface.js to public/js.