**Adding a ROS node to the Roboquest application**

There are a few steps required in order to add a ROS node to the Roboquest application. They are:
1. Write the node in Python for ROS Humble and place it on the robot
1. Write a ROS Humble launch file and place it on the robot
1. Edit the file /opt/persist/ui/ros_interfaces.js
1. Edit the file /opt/persist/ui/widget_interface.js

### Write the node in Python for ROS Humble and place it on the robot

An example node is available at [example_publisher_node.py](https://github.com/billmania/roboquest_core/blob/76-support-user-ros-nodes/roboquest_core/example_publisher_node.py). Place a copy of this file onto the robot's filesystem in /opt/persist/nodes. The file must be marked executable.

### Write a ROS Humble launch file and place it on the robot

An example launch file is available at [user_nodes.launch.py](https://github.com/billmania/roboquest_core/blob/76-support-user-ros-nodes/launch/user_nodes.launch.py). Place a copy of this file onto the robot's filesystem in /opt/persist/nodes. The name for this file on the robot must always be exactly "user_nodes.launch.py". Changing it in any way will cause it to be ignored.
