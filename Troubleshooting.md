# Generating extra output using the built-in debug flags
If for whatever reason your device isn't working, try enabling debug in include/debug.h to see extra output from relabsd. Right now this isn't exposed via any commandline options, so you need to set the flags in the header file and recompile to enable/disable a certain debug mode.

* **RELABSD_DEBUG_REAL_EVENTS** makes relabsd dump the events it receives to the console. This is especially useful to see if relabsd is receving events from the device in the way you are expecting them to come in.

* **RELABSD_DEBUG_VIRTUAL_EVENTS** makes relabsd dump the events it generates in its virtual device to the console. This is useful for debugging the way relabsd reacts to certain events. If e.g. the motion of the virtual device were not what you expect, this would show you the events generated for a given input. It is also useful for seeing the effects of configuration changes made.


# Troubleshooting Tips and Tricks
* If you do not see any events coming in, another process might be hogging your input device. One notable example is spacenavd, which will block relabsd from "seeing" any events from the space mouse if it is running. Note that running spnavd_ctl x11 stop is not enough to get the device back, you have to shutdown the service completely using systemctl.
* The best way to find out what an event device is doing is the evtest utility. Run as root, even if the device is currently grabbed, it will at least tell you so.
* If two processes compete for the same device, it's likely neither will work. Running fuser -v /device as root will tell you which processes are trying to claim it.