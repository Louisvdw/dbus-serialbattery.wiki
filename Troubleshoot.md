# Troubleshoot
### Check the [FAQ](https://github.com/Louisvdw/dbus-serialbattery/wiki/FAQ) for answers
### Check your Alarm Logs in your [VRM](https://vrm.victronenergy.com/)
### Check the log files on your device
There are 2 important log files on the VenusOS device to look at.
* /data/log/serial-starter/current
  - serial starter will show if the driver was started against a USB port.
  > Create daemontools service dbus-serialbattery.ttyUSB0
  
  > Start service dbus-serialbattery.ttyUSB0 once
* /data/log/dbus-serialbattery.ttyUSB0/current where ttyUSB0 will be your USB port (ttyUSB0/ttyUSB1/ttyUSB2/etc.)
  > INFO:__main__:dbus-serialbattery

  > INFO:__main__:Battery connected to dbus from /dev/ttyUSB0
    
    If you see an error like below your battery is most likely connecting using a different ttyUSB port
  > ERROR:__main__:ERROR >>> No battery connection at /dev/ttyUSB3

The log file will tell you what the driver did and where it failed.
If there is no log folder under /data/log/dbus-serialbattery* then check
   - Did the install have any error. Reinstall the driver, also trying an alternative method.
   - Is the connection picked up by serial-starter? Use the command `tail -f /data/log/serial-starter/current` to show the last part of the log file as it updates, and plug your USB device in and out to see if it is picked up and what tty port it uses.
   - Check your cable connections if the log file shows to reply from the battery.

### Forum help
Forum thead for this driver can be found at:
* https://energytalk.co.za/t/diy-serial-battery-driver-for-victron-gx/80 (primary)
* https://community.victronenergy.com/questions/76159/victron-venusos-driver-for-serial-connected-bms-av.html
* https://diysolarforum.com/threads/victron-venusos-driver-for-serial-connected-bms-available-ltt-power-jbd-battery-overkill-solar-smart-bms.17847/

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Z8Z73LCW1) or using [Paypal.me](https://paypal.me/innernet)