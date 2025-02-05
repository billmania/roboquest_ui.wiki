# Requirements for gamepad functionality

To be implemented in rq_ui v35.1

1. any topic/attribute combination can be assigned to 0 or more buttons and axes
1. any service/attribute combination can be assigned to 0 or more buttons
1. the value of the axis is assigned to the first attribute, if and only if the first attribute doesn't have an associated constant
1. a topic/attribute assigned to a button is only active when the button is pressed
1. any configured gamepad axis will continue to publish its "released" value periodically
1. any attribute can have an associated constant
1. more than one attribute can be assigned to a gamedpad button, trigger, or axis
1. when more than one attribute is assigned to a gamepad row, all but the first attribute must include a constant
1. attribute constant types must match the type of their associated attribute
1. when a gamepad is enabled, UI joystick widget intervals will be disabled
