**Installing an APK**

Ensure the VM is running in bridged mode.

Start the Virtual Machine and press ALT + F1

`$netcfg`

This will show a list of adapters.

Find the IP Address of eth0 and take note of it.

Press ALT + F7 to return to the GUI

On your host machine, locate adb.exe within the Android SDK folder and type the following command:

`adb connect <ip of vm>:5555`

**To Confirm this device is detected by adb:**
`adb devices`

Finally to install an APK:
`adb install /path/to/app.apk`

**Pushing a file**

`adb push /path/to/local/file /mnt/sdcard/path/to/file`

**Connecting to the shell**

`adb shell`

