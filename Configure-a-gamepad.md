# Configure a gamepad

Applicable to rq_ui v34

## General details
The Roboquest UI supports up to one gamepad instance of two specific gamepads. The ID string for the supported gamepads, depending on the operating system and browser, are:

* ©Microsoft Corporation Controller (STANDARD GAMEPAD Vendor: 045e Product: 028e)
    * Firefox on MS-Windows
* 046d-c21d-Logitech Gamepad F310
    * Firefox on ubuntu
* Logitech Gamepad F310 (STANDARD GAMEPAD Vendor: 046d Product: c21d)
    * Chrome on ubuntu 
* Xbox 360 Controller (XInput STANDARD GAMEPAD)
    * Chrome on MS-Windows

Gamepads are only capable of publishing information to the Roboquest system. They cannot consume and display information. Each gamepad model provides a mix of buttons and axes.

### Gamepad buttons

Buttons produce only a state change. They do not include a numerical value. As one would expect, parts of the gamepad which look and feel like buttons are handled as buttons. However, parts which look like a joystick, such as a D-PAD, are also handled as buttons.

Critically, buttons produce their state change only when they are depressed. They do NOT produce a state change when they are released.

### Gamepad axes

Axes produce a value each time their position changes, including when they are released and return to their neutral position. The range of joystick values is [-1.0, 1.0]. 

### Gamepad triggers

Triggers are a special case. The Chrome browser defines them as a button which produces both a "pressed" state and a value. The Firefox browser defines them as an axis.

## Controlling the robot

Similar to the way the UI widget types button, slider, and joystick are used to control the robot, a gamepad can control the robot. However, since all of the gamepad's buttons and axes are grouped together, the gamepad has limitations which the UI widgets don't have.

First, only the depress of a gamepad button has an action. The release of the button has no effect. Next, each specific combination of interface and attributes can be assigned to either zero or one row in the gamepad configuration. If that same combination is assigned to more than one row, only the last row will be effective. Lastly, all of the buttons and axes are read and processed together, every 100 milliseconds.

Although the gamepad configuration UI will allow the same interface and attribute combination to more than one row, only the bottom-most row's configuration will be effective.

### Specifying attributes

Configuring a gamepad involves assigning combination of an interface and one or more attributes to buttons and axes. The interface is select from a pulldown menu. The choice of available attributes is set from the chosen interface. Each attribute entry field on the gamepad configuration UI must include at least on attribute and can include multiple attributes. Space characters are not allowed in the attribute field, except in a special case described further on. When multiple attributes are assigned, they must be separated from each other by a semi-colon.

An attribute can also be configured with a constant value. The constant can be any of an integer, a floating point number, or a string. The constant follows the attribute and is separated from it by a colon. Examples of attribute assignments follow.

```
twist.angular.z
twist.angular.z:1.9;twist.linear.x:0.2
servo15.angle_deg;servo15.command_type:1
set_motors:OFF
```

### Servos attributes usage

The Servos interface has some extra complexity, compared to the other interfaces. The interface has a total of four possible attributes. To use the interface, choose one of the following:

* angle_deg - set a specific, unsigned, integer degree position
* angle_incr_deg - move the servo by a signed, integer quantity of degrees from its current position
* speed_dps - move the servo a signed, integer quantity of degrees per second

Each of these three attributes can also accept a constant value. However, unlike the other interfaces, the Servos interface requires a second attribute be included with the three attributes above. angle_deg must include command_type:1. angle_incr_deg must include command_type:2. Finally, speed_dps must include command_type:3.

The special command_type:0 tells the Roboquest system to ignore all three attributes.


### Scaling values

As stated earlier in this document, gamepad axes produce values in a narrow range. In order to convert the axis value to something actually useful, a scaling value can be provided. The scaling value is a signed, floating point value.

### Configuring buttons

Since buttons do not produce a value, the first attribute assigned to a button must include a constant.

### Configuring axes

Axes do produce a value, which changes when their position is changed. That value is assigned to the first attribute specified, if the attribute doesn't also specify a constant. Before the value is actually assigned, it's multiplied by the value in the **scaling** field of the row.

See [Control motion from the UI](https://github.com/billmania/roboquest_ui/wiki/Control-robot-motion-from-the-UI) for more context on controlling robot motion. For a list of which combinations of interface and attributes can be assigned to buttons and axes, see [Assigning attributes to gamepad](https://github.com/billmania/roboquest_ui/wiki/Assigning-attributes-to-gamepad)
