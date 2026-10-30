This feature requires rq_core v26 and rq_ui v37.

The wiki page [Adding a ROS node to Roboquest](https://github.com/billmania/roboquest_ui/wiki/Adding-a-ROS-node-to-Roboquest) describes the procedure for adding a simple ROS node to the Roboquest application. This page provides the details for adding a more complex ROS node. It builds upon the simple example.

## What the example demonstrates

The ROS node in this example demonstrates several standard ROS features.

* providing a service
* calling a service
* publishing topics
* use dynamic ROS parameters
* the structure of a ROS node in Python
* Python coding style

## Installing the example

The source code for the complex example can be retrieved from [example_complex_node.py](https://github.com/billmania/roboquest_core/raw/refs/heads/main/roboquest_core/example_complex_node.py). Use this node in the section [Write the node and place it on the robot](https://github.com/billmania/roboquest_ui/wiki/Adding-a-ROS-node-to-Roboquest#write-the-node-in-python-for-ros-humble-and-place-it-on-the-robot).

```
cd /opt/persist/nodes
wget https://github.com/billmania/roboquest_core/raw/refs/heads/main/roboquest_core/```
cd /opt/persist/nodes
wget https://github.com/billmania/roboquest_core/raw/refs/heads/main/roboquest_core/example_complex_node.py
chmod +x example_complex_node.py
```

A launch file is included for this complex example and is available from [example_nodes.launch.py](https://github.com/billmania/roboquest_core/raw/refs/heads/main/launch/example_nodes.launch.py). Use it in the section [Write a launch file and place it on the robot](https://github.com/billmania/roboquest_ui/wiki/Adding-a-ROS-node-to-Roboquest#write-a-ros-humble-launch-file-and-place-it-on-the-robot). Remember to set the name to **user_nodes.launch.py**.

```
cd /opt/persist/nodes
wget -O user_nodes.launch.py https://github.com/billmania/roboquest_core/raw/refs/heads/main/launch/example_nodes.launch.py
```
```

A launch file is included for this complex example and is available from [example_nodes.launch.py](https://github.com/billmania/roboquest_core/raw/refs/heads/main/launch/example_nodes.launch.py). Use it in the section [Write a launch file and place it on the robot](https://github.com/billmania/roboquest_ui/wiki/Adding-a-ROS-node-to-Roboquest#write-a-ros-humble-launch-file-and-place-it-on-the-robot). Remember to set the name to **user_nodes.launch.py**.

```
cd /opt/persist/nodes
wget -O user_nodes.launch.py https://github.com/billmania/roboquest_core/raw/refs/heads/main/launch/example_nodes.launch.py
```
chmod +x 
```

A launch file is included for this complex example and is available from [example_nodes.launch.py](https://github.com/billmania/roboquest_core/raw/refs/heads/main/launch/example_nodes.launch.py). Use it in the section [Write a launch file and place it on the robot](https://github.com/billmania/roboquest_ui/wiki/Adding-a-ROS-node-to-Roboquest#write-a-ros-humble-launch-file-and-place-it-on-the-robot). Remember to set the name to **user_nodes.launch.py**.

```
cd /opt/persist/nodes
wget -O user_nodes.launch.py https://github.com/billmania/roboquest_core/raw/refs/heads/main/launch/example_nodes.launch.py
```

## Updating widget_interface.js

The Roboquest browser GUI uses widgets to configure the specific details of the GUI. The details of how each type of widget can interact with the ROS services and topics, the /opt/persist/ui/widget_interface.js file provides those details.

Two widgets are updated to work with the complex example: Button and Value.

### Button

In the button configuration, between control_hat and run_user_script, insert the following:
```
       servo_trigger: {
         'std_srvs/srv/Trigger': [
         ]
       },

```
### Value

In the value configuration, before telemetry, insert the following:

```
        servo_trigger_status: {
          'actionlib_msgs/msg/GoalStatus': [
            'status'
          ]
        },

```
## Updating ros_interfaces.js

The Roboquest browser GUI is written in Javascript. The file /opt/persist/ui/ros_interfaces.js defines how the Javascript code can interact with the Roboquest ROS backend server. To add support for the complex example, N parts of ros_interfaces.js must be updated:

### destinationMap

Add 'servo_trigger_status' to the topic section and 'servo_trigger' to the service section.

### interfacesMap

Insert the following:

```
servo_trigger_status: 'actionlib_msgs/msg/GoalStatus',
servo_trigger: 'std_srvs/srv/Trigger',
```

### attributesLists

Insert the following:

```
    'actionlib_msgs/msg/GoalStatus': [
      'status:X'
    ],
    'std_srvs/srv/Trigger': [
    ],
```

### interfaceObjects

Insert the following:

```
    'std_srvs/srv/Trigger': {
      reset: function () {
      }
    },

```

## Restarting Roboquest

Because the frontend doesn't connect with a particular backend feature until that feature is associated with a browser GUI widget, the Roboquest application will require two restarts. The first restart is after ros_interfaces.js and widget_interface.js have been modified, so the browser GUI will know about the new service and topic. Then, after adding a Button widget and Value widget, which use the /servo_trigger service and /servo_trigger_status topic respectively, the application must be restarted again.

On the robot, as the user roboquest, restart the Roboquest application with
```
sudo systemctl reboot
```
### Log files

There are log files for the three major components of the Roboquest application.

#### updater.py (the orchestrator)

```
tail -f /opt/updater/updater.log
```

#### rq_core (the backend) and the example node

```
cd /opt/docker/volumes/ros_logs/_data
# find the most recent files which 'python3_*log' and use tail or cat
```

#### rq_ui (the frontend)

```
tail -f /opt/persist/rq_server.log
```