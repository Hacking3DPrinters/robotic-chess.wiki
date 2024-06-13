# gcode

A low-level module letting you write gcode from python.

## Parsing functions

These functions take Python functions to write gcode.

### _class_ gcode.**Parser**

An object representing one .gcode file.


_class method_ .**setup**(_rel\_pos=True, mm=True, home=[0,20,0]_)

Setup `Parser` object by setting position mode according to _rel\_pos_, setting measurement mode according to _mm_ and setting home coordinates to _home[x,y,z]_.


_class method_ .**add_movement**(_x=0, y=0, z=0, speed=200_)

Add a movement command to the gcode file, to move _x_ in the x axis, _y_ in the y axis, and _z_ in the z axis, at _speed_mm/second.


_class method_ .**add_home**()

Add a movement command to the gcode file, to move to the specified home location.


_class method_ .**add_fan**(_speed=255_)

Add a fan command to the gcode file, to turn the fan on at _speed_ power (max 255).


_class method_ .**change_pos**(_rel\_pos=True_)

Add a mode command to the gcode file, to change the relative / absolute position mode.


_class method_ .**change_mm**(_mm=True_)

Add a mode command to the gcode file, to change the mm / inches measurement mode.


_class method_ .**change_home**(_home=[0,20,0]_)

Change the set home to _home[x,y,z]_.


_class method_ .**parse**(_target=‘’_)

Save or output the gcode file to _target_.

If _target_ is _’stdout’_, parse will `return` the gcode.

If _target_ is _’’_, parse will save the gcode to output.gcode.

Otherwise, parse will save the gcode to _target_.


_class method_ .**clear**()

Clear the list of saved commands.



