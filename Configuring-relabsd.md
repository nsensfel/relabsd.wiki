# Configuration file syntax
* Empty lines are ignored/allowed.
* Spaces at the beginning of a line are ignored/allowed.
* A line is either a comment or an axis descriptor (you can't have both on the same line).
* Comments start with a '#'.
* An (absolute) axis is described by: ```AXIS_CODE MIN_VALUE MAX_VALUE FUZZ FLAT RESOLUTION```
* The supported values for ```AXIS_CODE``` are: ```X```, ```Y```, ```Z```, ```RX``` (X rotation), ```RY```, ```RZ```, ```WL``` (wheel), ```MC``` (misc).