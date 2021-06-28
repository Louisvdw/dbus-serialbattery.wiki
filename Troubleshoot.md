### Troubleshoot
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
   - Do you have all the files and folders as in the downloaded archive?
   - Do the files have execute permissions?
   - Confirm all the file locations as per the manual install option 4. 
   - Look at the logfile at /data/log/serial-starter/current to see if the serial-starter service found any error starting the serialbattery driver.

### Forum help
Forum thead for this driver can be found at:
* https://energytalk.co.za/t/diy-serial-battery-driver-for-victron-gx/80 (primary)
* https://community.victronenergy.com/questions/76159/victron-venusos-driver-for-serial-connected-bms-av.html
* https://diysolarforum.com/threads/victron-venusos-driver-for-serial-connected-bms-available-ltt-power-jbd-battery-overkill-solar-smart-bms.17847/
