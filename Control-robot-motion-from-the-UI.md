**Controlling robot motion using the UI**

The robot is moved using its drive motors and the connected tracks. The motion is controlled by setting the rotational speed and direction. There are two controls related to the drive motors.

## Setting maximum motor RPM

This is typically done using a slider widget. The minimum RPM setting where the motor still rotates is about 5 RPM. The maximum possible RPM for the motor is about 150 RPM. Therefore, a recommended range for the slider is 0 to 150, in increments of 5 RPM. Setting the maximum greater than 150 will have the same effect as setting it to 150. Setting the maximum RPM to less than 5 will prevent the motors from rotating. The maximum RPM setting is applied to both motors.

To configure the slider, select the **motor_speed** topic, choose **publish**, use the **rq_msgs/msg/MotorSpeed** interface, and the **max_rpm** attribute.

## Setting the speed and direction

The robot is commanded to move 