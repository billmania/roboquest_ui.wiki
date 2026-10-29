The wiki page [Adding a ROS node to Roboquest](https://github.com/billmania/roboquest_ui/wiki/Adding-a-ROS-node-to-Roboquest) describes the procedure for adding a simple ROS node to the Roboquest application. This page provides the details for adding a more complex ROS node. It builds upon the simple example.

## Installing the more complex example

The source code for the complex example can be retrieved from [example_complx_node.py](https://github.com/billmania/roboquest_core/raw/refs/heads/main/roboquest_core/example_complex_node.py). Use this node in the section [Write the node and place it on the robot](https://github.com/billmania/roboquest_ui/wiki/Adding-a-ROS-node-to-Roboquest#write-the-node-in-python-for-ros-humble-and-place-it-on-the-robot).

A launch file is included for this complex example and is available from [example_nodes.launch.py](https://github.com/billmania/roboquest_core/raw/refs/heads/main/launch/example_nodes.launch.py). Use it in the section [Write a lucnh file and place it on the robot](https://github.com/billmania/roboquest_ui/wiki/Adding-a-ROS-node-to-Roboquest#write-a-ros-humble-launch-file-and-place-it-on-the-robot). Remember to set the name to **user_nodes.launch.py**.

## Updating ros_interfaces.js

In order to interact with the complex example from the Roboquest browser GUI, the examples services and topics must be added to ros_interfaces.js.  

## Updating widget_interface.js

In order to interact with the complex example from the Roboquest browser GUI, it's also necessary to modify two widget definitions, Button and Value.
