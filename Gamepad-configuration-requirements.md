# Requirements for gamepad functionality

To be implemented in rq_ui v35.1

1. any topic/attribute combination can be assigned to 0 or more buttons and axes
1. any service/attribute combination can be assigned to 0 or more buttons
1. the value of the axis is assigned to the first attribute, if and only if the first attribute doesn't have an associated constant
1. when the same topic/attribute is assigned to more than one button or axis, only the pressed button or the non-zero axis value will be used
1. any configured gamepad axis will continue to publish its "released" value periodically
1. any attribute can have an associated constant, separated from its attribute by a colon and of the data type int, float, or string
1. when more than one attribute is assigned to a row, the attributes are separated by a semi-colon
1. when more than one attribute is assigned to a row, all but the first attribute must include a constant
1. attribute constant types must match the type of their associated attribute
1. when a gamepad axis is configured for a topic and a widget with a non-zero topic period has the same topic/ attribute combination, the widget will be disabled when the gamepad is enabled
