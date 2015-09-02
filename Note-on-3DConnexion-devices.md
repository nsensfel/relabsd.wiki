If you are unable to open the (real) input device, you can try creating /etc/udev/rules.d/41-spacenavigator.rules, and put in:
```
SUBSYSTEM=="input", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="c603", SYMLINK+="input/spacemouse", ENV{ID_INPUT_JOYSTICK}="1", ENV{ID_CLASS}="joystick"
SUBSYSTEM=="input", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="c621", SYMLINK+="input/spaceball", ENV{ID_INPUT_JOYSTICK}="1", ENV{ID_CLASS}="joystick"
SUBSYSTEM=="input", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="c623", SYMLINK+="input/spacetraveler", ENV{ID_INPUT_JOYSTICK}="1", ENV{ID_CLASS}="joystick"
SUBSYSTEM=="input", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="c626", SYMLINK+="input/spacenavigator", ENV{ID_INPUT_JOYSTICK}="1", ENV{ID_CLASS}="joystick"
```
You can then apply the new rules using:
```
# udevadm trigger
```

Your device should now be available in /dev/input/