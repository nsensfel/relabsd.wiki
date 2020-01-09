Make sure you've [set up relabsd](https://github.com/nsensfel/relabsd/wiki/Setting-up-relabsd) before continuing.

There should be an executable at ```build/relabsd```. It will in all likelihood require root privileges to be able to operate.
# Running relabsd
The executable expects at least 2 parameters:
```
# ./build/relabsd real_device config_file
```
But also accepts:
```
# ./build/relabsd real_device config_file virtual_device_name
```

```real_device``` should be the file representing the real input device in ```/dev/```. If you are having trouble finding which is your device, you can use:
```
$ cat /proc/bus/input/devices
```
The ```Handlers=``` part should tell you which ```/dev/input/event``` is for your device.

Your device might not be in ```/dev/input/``` at all though. If you are using a 3DConnexion device, you should check out [this wiki page](https://github.com/nsensfel/relabsd/wiki/3DConnexion-devices), as it contains instructions on how to create a symbolic link to your device in ```/dev/input/```, making it a lot easier to find. A possible alternative is mentioned in https://github.com/nsensfel/relabsd/issues/2.

If you are planning on using a mouse, you might want to tell your device manager to stop considering it as a mouse while it is used by relabsd, because otherwise the virtual device will also be considered to be a mouse, as it is a clone of the real device (it can be slightly annoying).

There is a serious lack of configuration files in ```conf/``` (sorry about that). If you're lucky enough to find your device in there, you're pretty much good to go.
Otherwise, you'll have to create your own configuration file (and maybe share it?).

Any virtual device created by relabsd has a name prefixed by "relabsd: " (or whatever you configured as ```RELABSD_DEVICE_PREFIX```), even with the ```virtual_device_name``` invocation parameter. This is to make it easier to identify (by you AND by the device manager).

# Stopping relabsd
You'll have to send ```SIGINT``` to relabsd. This can be done using ```CTRL+C``` or the ```kill```/```pkill``` command. Note that relabsd will not stop immediatly, as the signal does not interrupt its waiting for input events. It'll actually stop after receiving the next event from the input device.

# The configuration file
* Syntax based on ```/etc/fstab```.
* Empty lines are ignored/allowed.
* Spaces at the beginning of a line are ignored/allowed.
* A line is either a comment or an axis descriptor (you can't have both on the same line).
* Comments start with a '#'.
* An (absolute) axis is described by: ```AXIS_CODE MIN_VALUE MAX_VALUE FUZZ FLAT RESOLUTION OPTIONS```
* All parameters are enforced by relabsd to prevent incoherent events. The only exception is ```RESOLUTION```, because I don't know what its expected effect is.

***

## ```AXIS_CODE```
* The supported values are ```X```, ```Y```, ```Z```, ```RX``` (X rotation), ```RY```, ```RZ```, ```WL``` (wheel), ```MC``` (misc).

***

## ```MIN_VALUE```, ```MAX_VALUE```
* The lowest/highest value that can be sent by the emulated device.
* Integer.

***

## ```FUZZ```
* Noise threshold. If the difference between two consecutive events is lower, the latter is discarded.
* Behavior affected by the ```real_fuzz``` option.
* Integer.

***

## ```FLAT```
* The range in which all events values should be considered as zero.
* **Note:** SDL's reaction to this parameter can be surprising it seems to reduce the absolute value of the event by ```FLAT```, which does indeed create a _deadzone_, but also prevents the events to reach ```MIN_VALUE``` or ```MAX_VALUE```.\

***

### ```RESOLUTION```
* Added to the virtual device's configuration but not enforced, because I don't know what to do with it.

***

### ```OPTIONS```
* Separated by ```,```, no whitespaces.
* If an option accepts a value (none do at this time), it is to be set like so ```option_name=value```.
* Available options (set, ~~not set~~):
  * ```direct```: take the value of the relative events directly, recommended for devices that erroneously describe themselves as 'relative' despite giving 'absolute' values.
  * ~~```direct```~~: use the relative events as displacements and send the value that results from making that displacement from the previously sent value. In effect, this simulates an 'origin point' and use the current distance to this 'origin point', which is pretty much the definition of an 'absolute' axis.
  * ```framed``` (ignored if ```direct```): the simulated distance to the 'origin point' is restricted by ```MIN_VALUE``` and ```MAX_VALUE```. This ensures that any 'simulated distance' can be an 'emitted value'.
  * ~~```framed```~~ (ignored if ```direct```): the simulated distance to the 'origin point' can go beyond ```MIN_VALUE``` and ```MAX_VALUE```, in which case the closest extremum is used as an value (be careful not to get lost). It'll probably accept a value in the futur, to limit how far you can go beyond the extrema.
  * ```real_fuzz```: the 'fuzz' parameter is applied to the inputs of the real device.
  * ~~```real_fuzz```~~: the 'fuzz' parameter is applied to the inputs of the simulated device.
