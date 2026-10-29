**Adding a ROS node to the Roboquest application**

This facility is similar to [Run a script from the browser UI](https://github.com/billmania/roboquest_ui/wiki/Run-a-script-from-the-browser-UI) with one major difference. The ROS node described here is started automatically when the robot boots and normally is always running.
For an example of adding a more complex ROS node, see [Adding a complex ROS node](https://github.com/billmania/roboquest_ui/wiki/Example-adding-a-complex-ROS-node).

There are a few steps required in order to add a ROS node to the Roboquest application. They are:
1. Write the node in Python for ROS Humble and place it on the robot
1. Write a ROS Humble launch file and place it on the robot
1. Edit the file /opt/persist/ui/ros_interfaces.js
1. Edit the file /opt/persist/ui/widget_interface.js

### Write the node in Python for ROS Humble and place it on the robot

An example node is available at [example_publisher_node.py](https://github.com/billmania/roboquest_core/blob/main/roboquest_core/example_publisher_node.py). Place a copy of this file onto the robot's filesystem in /opt/persist/nodes. The file must be marked executable.

The steps for this are:
1. ssh to the robot as the user roboquest
1. cd to the /opt/persist directory
1. sudo mkdir /opt/persist/nodes
1. from your local copy of the repo
    1. scp example_publisher_node.py roboquest@IP-address:/tmp/
1. on the robot
    1. sudo mv /tmp/example_publisher_node.py /opt/persist/nodes
    1. sudo chmod +x /opt/persist/nodes/example_publisher_node.py


### Write a ROS Humble launch file and place it on the robot

An example launch file is available at [user_nodes.launch.py](https://github.com/billmania/roboquest_core/blob/main/launch/user_nodes.launch.py). Place a copy of this file onto the robot's filesystem in /opt/persist/nodes. The name for this file on the robot must always be exactly "user_nodes.launch.py". Changing it in any way will cause it to be ignored.

### Edit the file /opt/persist/ui/ros_interfaces.js

The file ros_interfaces.js on the robot is how the Roboquest server is informed of the topics and services available, as well as the ROS interfaces used with those topics or services. The file describes several JSON objects containing that configuration information. The file is located on the robot's filesystem at /opt/persist/ui. The file name must be ros_interfaces.js and the file must be readable. It's possible, and recommended, to edit the file locally and then install it onto the robot.

### Edit the file /opt/persist/ui/widget_interface.js

The file widget_interface.js is similar. It contains a JSON object describing the relationship between UI widgets and the ROS topics and services. It must always be named widget_interface.js and must be readable.

### After modification

If either of the files in /opt/persist/ui are modified while the Roboquest application is running, the rq_ui container must be restarted.

1. **docker container kill rq_ui**
1. wait for updater.py to restart the container (**docker container ls**)
1. reload the browser page