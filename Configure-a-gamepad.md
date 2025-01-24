# Configure a gamepad

Applicable to rq_ui v34

## General details
The Roboquest UI supports one gamepad instance from just a few specific gamepads. The ID string for the supported gamepads are:

* ©Microsoft Corporation Controller (STANDARD GAMEPAD Vendor: 045e Product: 028e)
* 046d-c21d-Logitech Gamepad F310
* Logitech Gamepad F310 (STANDARD GAMEPAD Vendor: 046d Product: c21d)
* Xbox 360 Controller (XInput STANDARD GAMEPAD)

Gamepads are only capable of publishing information to the rq_core backend. They cannot consume and display information. Each gamepad model provides a quantity of buttons and a quantity of axes.

### Gamepad buttons

Buttons produce only a state change. They do not include a numerical value. As one would expect, parts of the gamepad which look and feel like buttons are handled as buttons. However, parts which sort of appear like a joystick, such as a D-PAD, are also handled as buttons.

Critically, buttons produce their state change only when they are pressed. They do NOT produce a state change when they are released.

### Gamepad axes

Axes produce a value each time their position changes, including when they are released and return to their neutral position. The range of joystick values is [-1.0, 1.0]. 

### Gamepad triggers

Triggers are a special case. Some gamepad models define them as a normal button, with only a state change. Others define them as a button, but include a numerical value. Yet other gamepad models define triggers as axes.

## Controlling the robot

Similar to the way UI widgets (buttons, sliders, and joysticks) are used to control the robot, a gamepad can control the robot. However since all of the gamepad's buttons and axes are grouped together, the gamepad has limitations which the UI widgets don't have.

First, only the press of a gamepad button has an action. The release of the button is ignored. Next, each specific combination of interface and attributes can be assigned to up to one row in the gamepad configuration. If that same combination is assigned to more than one row, only the last row will be effective.


