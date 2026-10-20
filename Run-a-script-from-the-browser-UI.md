rq_ui v37 enhanced the Button widget, allowing it to execute a user-provided script on the robot.

This facility is similar to [Add a ROS node to roboquest](https://github.com/billmania/roboquest_ui/wiki/Adding-a-ROS-node-to-Roboquest), with one major difference. The script described here requires a browser UI button to start it.

The script is executed as a separate process within the same rq_core docker container. The OS version inside the container is ubuntu 22.04.5 LTS and the Python version is 3.10.12.

# Setup
On the robot, create the directory /opt/persist/scripts. Change both its owner and group to **roboquest**. Change the mode to **0750**.
Place your Python 3.10 script in the directory /opt/persist/scripts. There is a sample script at [sample_user_script.py](https://github.com/billmania/roboquest_core/raw/refs/heads/138-implement-the-run_user_script-service/scripts/sample_user_script.py)
# Log files
## On the rq_core backend
The log entries from rq_core, where the script is actually executed, can be found in the /opt/docker/volumes/ros_logs/_data directory on the robot, in a file matching the pattern 'python3*.log'. There are many files like this, for example python3_32_1792504935750.log.
## For the script itself
Log entries from the script are collected in /opt/persist/scripts, if you followed the example in sample_user_script.py.
## For the rq_ui frontend
Any log entries from the frontend are recorded in /opt/persist/rq_server.log.