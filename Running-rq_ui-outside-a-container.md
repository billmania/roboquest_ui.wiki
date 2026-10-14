Running the Roboquest browser UI backend outside a docker container is non-trivial, but can be done.
1. cd roboquest_ui/ros2ws
2. source /opt/ros/humble/setup.bash
3. colcon build --packages-select rq_msgs roboquest_ui
4. source install/setup.bash
5. npx generate-ros-messages
6. export ROS_DOMAIN_ID=##