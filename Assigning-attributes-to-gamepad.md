# Assigning attributes to gamepad buttons and axes

Applies to rq_ui v35.1

This is not an exhaustive list of the possible permutations of attribute assignments. It is instead a collection of example assignments which are supported on the Chrome browser. All but the trigger assignments are also supported on the Firefox browser.

Also, attributes assigned to buttons and triggers are only used when they're depressed. It's not possible to assign a separate attribute assignment to be used when the button or trigger is released. Axes, on the other hand, produce values at all times, regardless of whether they're deflected from their rest position or at the rest position.

It's important to note that all of the buttons, triggers, and axes on the gamepad are read and processed together, on each loop. They're also processed in the order shown on the gamepad configuration table. Because of this, when the same attribute is assigned to more than one row and both rows are activated at the same time, only the last row's assignment will be used.

## How attribute assignment works

To begin, space characters are not allowed in the attribute assignment field.

The simplest way an attribute is assigned to a gamepad is one attribute, with no constant.
```
twist.angular.z
```
In this format, the value of the gamepad joystick or trigger will be assigned to the attribute. It may be obvious, then, that this attribute format won't work for a button, because a button doesn't produce a value.

Each attribute can include a constant. The constant can be any of an integer or floating point value, signed or not. The constant can also be a string. A constant is never surrounded with apostrophes or quotation marks. It is specified after the attribute and separated from it by a colon. **I now realize an equal sign would be much more intuitive**
```
twist.angular.z:-0.1
```
This attribute assignment would work with a button. Each time the button is pressed, the attribute will be assigned the value -0.1. It may not be obvious that using this format with a joystick or trigger is allowed, but will always ignore the actual value of the joystick or trigger.


For maximum flexibility in assigning attributes, multiple attributes can be assigned to a single button, trigger, or joystick, in almost any combination of the above formats. The one constraint is that a joystick or trigger will only assign its value to the first attribute (and only if the attribute doesn't include a constant). Multiple attributes are separated from each other by a semi-colon. **Maybe allowing either a semi-colon or a comma will be helpful.**

```
twist.angular.z;twist.linear.x:0.2 # for a joystick
twist.angular.z:0.0;twist.linear.x:0.0 # for a button as the brakes
servo1.angle_deg:servo1.command_type:1
set_motors:ON;set_fet1:OFF;set_charger:ON # for a single button to set three switches
```

The attributes assigned to a single joystick, trigger, or button must all be from the interface assigned to that device. In other words, if the interface is TwistStamped, none of the servo attributes can be specified.

## Buttons

Think of these like a light switch, where something is turned OFF or ON, or set to a fixed value or position, and remains that way for a while. Since buttons do not produce a separate value, all attributes assigned to a button must include a constant.

### Switches

The Control interface. Typical examples are:

```
set_motors:ON
set_servos:ON;set_fet1:ON
set_fet1:OFF
```

### Servos

Buttons, including D-PADs, can be used to control servos but, because buttons don't produce a value, the attributes always require constants. Servos can be controlled by a button using the Servos interface. Examples are:

```
servo1.angle_deg:45;servo1.command_type:1 # moves the servo to a specific position

servo1.speed_dps:2;servo1.command_type:3 # starts the servo moving and doesn't stop it

servo1.angle_incr_deg:10;servo1.command_type:2 # increments the servo's position
```

Bear in mind that servo1 will remain at position 45 when the button is released. To return the servo to a "default" position would require assigning something like the following example to a separate button:

```
servo1.angle_deg:90;servo1.command_type:1
```

### Drive motors

Drive motors are also not a good candidate for a button, unless the intent is to stop all motion. This would enable a button to implement an "emergency stop" capability, using the TwistStamped interface.

```
twist.linear.x:0.0;twist.angular.z:0.0
```

## Triggers

Think of these like a button, but by squeezing the trigger, it can be changed to a different state, with a numerical value and when released returns to the default value. Triggers produce values in the range [0.0, 1.0].

### Switches

### Servos

```
servo4.angle_deg;servo4.command_type:1 # set the servo position, release back to 0
servo5.angle_incr_deg;servo5.command_type:2 # increment the servo position (scaling sign sets direction) and leave it there
servo6.speed_dps;servo6.command_type:3 # move the servo (scaling sign sets direction), release stops
```
 
### Drive motors

Use the scaling sign to set the direction.

```
twist.linear.x
twist.angular.z
```

## Joysticks

### Switches

While it's possible to use a joystick like a switch, it's not an efficient use. In order to use a joystick as a switch, the attribute requires a constant.

### Servos

Joysticks produce values in the range [-1.0, 1.0]. The angle_deg attribute isn't a good candidate because its range is [0, 1]. See the Attributes description section below, for the details of the command_type attribute.

```
servo1.angle_incr_deg:5;servo1.command_type:2
servo2.speed_dps:1;servo2.command_type:3
```

### Drive motors

Joysticks are the best match for controlling drive motors. Since the value range of gamepad joysticks are [-1.0, 1.0], an appropriate signed scaling floating point value is required. 

On a vertical joystick:
```
twist.linear.x
```

and on a horizontal joystick:
```
twist.angular.z
```
# Interface attribute descriptions

## TwistStamped

* twist.linear.x - The forward and back motion of the robot, expressed in floating point meters per second where positive values move the robot forward. The robot is capable of a maximum speed around 0.3 meters per second.
* twist.angular.z - The turning velocity of the robot, expressed in floating point radians per second where positive values turn the robot to the left. The robot is capable of a maximum rotational speed around 2.56 radians per second.

## Servos

* servo#.angle_deg;servo#.command_type:1 - Moves the servo to a specific position, expressed in unsigned integer degrees, typically in the range [0, 180].
* servo#.angle_incr_deg;servo#.command_type:2 - Increases or decreases the servo's current position, expressed as a signed integer. 
* servo#.speed_dps;servo#.command_type:3 - Moves the servo from its current position, expressed in signed integer degrees per second.

## Control

Each of the following requires one of the string constants ON, OFF, or IGNORE. ON provides power to the component, OFF removes power, and IGNORE doesn't change the current setting for the component.

* set_charger
* set_fet1
* set_fet2
* set_motors
* set_servos

## MotorSpeed

* max_rpm - Sets the maximum speed of both drive motors, expressed as unsigned integer RPMs in the range [0, 150].

## GPIOOutput

Each of the following requires one of the string constants INPUT or OUTPUT. The configuration of the pin remains set until it is explicitly changed.

* gpio6_direction
* gpio16_direction
* gpio19_direction
* gpio20_direction
* gpio26_direction 

And each of these following requires one of the string constants LOW or HIGH. The setting is ignored if the corresponding _direction attribute was assigned the constant INPUT.

* gpio6_state
* gpio16_state
* gpio19_state
* gpio20_state
* gpio26_state

More information about using the GPIOOutput interface is available in the [GPIO control](https://github.com/billmania/roboquest_core/wiki/GPIO-control) page.