# Running the code
Running the Roboquest browser UI backend outside a docker container is non-trivial, but can be done.
1. cd roboquest/ros2ws/src/roboquest_ui
2. source /opt/ros/humble/setup.bash
3. install the Javascript modules where the two package.json files are found, using **npm install**
3. cd roboquest/ros2ws
3. colcon build --packages-select rq_msgs roboquest_ui
4. source install/setup.bash
5. cd roboquest/ros2ws/src/roboquest_ui
5. npx generate-ros-messages
6. export ROS_DOMAIN_ID=##
7. Install ros_interfaces.js
    1. cd roboquest/ros2ws/src/roboquest_ui/src
    2. cp ros_interfaces.js ../public/js
    3. sed -i '/^export default ros/d' ../public/js/ros_interfaces.js
8. cd roboquest/ros2ws/src/roboquest_ui
9. adjust RQ_PARAMS in src/params.js
9. adjust logger default level in src/logger.js
9. node src/rq_server.js
10. pkill -f -9 'node src/rq_server.js'

# Debugging the code
Prepare for debugging by following the Running procedure above.
[NodeJS Debugger](https://nodejs.org/download/release/latest-v24.x/docs/api/debugger.html)
1.  node inspect src/rq_server.js
