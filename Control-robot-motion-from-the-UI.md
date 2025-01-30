Applies to rq_core v24.1 and rq_ui v35.1

# Controlling robot motion using the UI

The robot is moved using its drive motors and the connected tracks. The motion is controlled by setting the rotational speed and direction. There are two controls related to the drive motors.

## Wiring the motors

Before making the following configuration changes, confirm the robot motors are wired correctly. The left motor must be connected to the MOTOR1 connector on the motor controller board. The right motor connects to MOTOR2.

## Limits

The speed of the robot, for both linear and angular motion, is limited by the maximum RPM of each motor. The current motors and their respective controllers have a maximum rotational velocity of about 150 RPM. That translates to a maximum linear velocity of about 0.3 meters per second and an angular maximum of about 2.56 radians per second. Changing the radius of the drive sprocket or the length of the track will affect these maximums.

## Setting maximum motor RPM

This is typically done using a slider widget and is intended as a safety. It overrides the speed commands from the UI. The minimum RPM setting where the motor still rotates is about 5 RPM. The maximum possible RPM for the motor is about 150 RPM. Therefore, a recommended range for the slider is 0 to 150, in increments of 5 RPM. Setting the maximum greater than 150 will have the same effect as setting it to 150. Setting the maximum RPM to less than 5 will prevent the motors from rotating. The maximum RPM setting is applied to both motors.

To configure the slider, select the **motor_speed** topic, choose **publish**, use the **rq_msgs/msg/MotorSpeed** interface, and the **max_rpm** attribute.

## Setting the speed and direction

The robot is commanded to move by setting a linear velocity and an angular velocity. The Roboquest application software then converts and combines those two values into a specific RPM for each motor. The relevant pieces are the **cmd_vel** topic, **publish**, the **geometry_msgs/msg/TwistStamped** interface, and the two attributes **twist.angular.z** and **twist.linear.x**. Additionally, a scaling value is required for each attribute, in order to convert the widget or gamedpad values to angular and linear velocity.

### joystick widget

The joystick widget produces two floating point values, the first of which is from the horizontal axis and the second from the vertical. Because of that order, the attributes must be specified in the order **twist.angular.z;twist.linear.x**. To scale the values into radians per second and meters per second, set the scale parameters to **-0.0256;0.003**.

### gamepad axes

Configuring a gamepad to control robot motion is similar, with one major difference. The axes are not combined like the joystick widget. Therefore, there will be two rows in the gamepad configuration. Assign one of **twist.angular.z** and **twist.linear.x** to one axis and the remaining attribute to a separate axis. The attributes can be assigned to two vertical axes, two horizontal axes, or one of each. The topic and interface name are the same as the joystick widget, but the scale values are different. For **twist.angular.z** use a scale of -2.56 and for **twist.linear.x** use -0.3.

See [Configure a gamepad](https://github.com/billmania/roboquest_ui/wiki/Configure-a-gamepad) for more details about using a gamepad to control the drive motors. [Assigning attributes to gamepad](https://github.com/billmania/roboquest_ui/wiki/Assigning-attributes-to-gamepad) has a complete description of all of the attributes and examples of using them.