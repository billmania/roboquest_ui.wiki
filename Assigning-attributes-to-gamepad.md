# Assigning attributes to gamepad buttons and axes

Applies to rq_ui v34.1

This is not an exhaustive list of supported assignments. It is instead a collection of example assignments which are supported on MS-Windows systems using the Chrome browser.

Also, buttons and triggers are only read when they're depressed. They have no effect when they are released or are in their released state. Axes, on the other hand, produce values at all times, so their released state is usable, too.

It's important to note that all of the buttons, triggers, and axes on the gamepad are read and processed together. They're also processed in the order shown on the gamepad configuration table. Because of this, when the same attribute is assigned to more than one row and both rows are activated at the same time, only the last row's assignment will be used.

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

Servos are not a typical candidate for a button, because buttons don't produce a value. However, servos can still be controlled by a button using the Servos interface. Examples are:

```
servo1.angle_deg:45;servo1.command_type:1
```

Bear in mind that servo1 will remain at position 45 when the button is released. To return the servo to a "default" position would require assigning something like the following example to a separate button:

```
servo1.angle_deg:90;servo1.command_type:1
```

### Drive motors

## Triggers

Think of these as a control which is usually in one state. By squeezing the trigger, it can be changed to a different state, with a numerical value, but, when released returns to the default value.

### Switches

### Servos

### Drive motors

## Joysticks

### Switches

### Servos

### Drive motors