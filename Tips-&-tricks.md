# Plug and play
You should be able to set up your device manager so that it spawns a relabsd virtual device whenever you plug in the relevant physical device (see for example [this page](https://unix.stackexchange.com/questions/65891/how-to-execute-a-shellscript-when-i-plug-in-a-usb-device) if you are using (e)udev). The relabsd instance will automatically close if it cannot read from the physical device, so unplugging the physical device will terminate it

# Debug output
A lot of debug output can be activated. It will print all the information on the console. To enable it, edit `include/relabsd/debug.h` and set all the `RELABSD_DEBUG_*` to 1.