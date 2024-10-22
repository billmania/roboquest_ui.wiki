[rq_ui Issue 153](https://github.com/billmania/roboquest_ui/issues/153) requires a mechanism allowing the user to change the ROS configuration of the Roboquest user interface. This is accomplished by moving two configuration files into the persistent file space, so the user can make changes.

The two files are:
1. src/ros_interfaces.js
1. public/js/widget_interface.js

To edit the files, the user must use ssh to gain access to the robot's filesystem and then use a local text editor to make changes. It's also possible to maintain copies of each file in some external filesystem, and then copy them to the robot.

This implementation consists of several enhancements:
## Modify the Dockerfile
## Modify scripts/start.sh
## Separate the widgetInterface object from the public/js/widget_config.js module