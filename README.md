# remove Android's external-display confirmation dialog

A tiny Magisk module that automatically allows mirroring to external display


## What it does
The Google Pixel 8 series (which ships with Android 14) is the first Pixel to support native DP/HDMI alt mode via its USB-C port. Perhaps for that reason, on Android 14 and later, it will need the user to manually provide confirmation on other flagship devices' internal screen when connecting them to an external display.


According to https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/core/java/com/android/server/display/ExternalDisplayPolicy.java,
the system first checks whether the device has finished booting and verifies its thermal status. Subsequently, automatic output to an external display upon connection is allowed only if `ro.build.type` (build type) is set to `eng` or `userdebug`, and the `persist.sys.display.enable_on_connect.external` property is set to `1`.

So, this module simply resets those two related properties while the device is booting. Then resets the sensitive property to avoid integrity issues.


## Tested on:

Nothing OS 4.1 (Android 16 BP2A)

crDroid (Android 16 BP3A)
