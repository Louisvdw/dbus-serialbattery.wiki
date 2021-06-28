## Notice
The driver currently implement some hard limits. Make sure your device is set up correctly and can handle these limits before you install.
 * 50A charge
 * 60A discharge
 * 3.1V min cell voltage
 * 3.45V max cell voltage

The cell voltages is used along with the cell count to set the battery voltage(e.g. for 16cells your battery min voltage will be 3.1x16=49.6V and max coltage 3.45x16=55.2V


## To install
1. You need to have a VenusOS device set up and running on your GX system (VenusGX, Cerbo, Raspberry Pi).
2. You also need to connect your BMS to the VenusOS device using a serial interface. Use a Victron branded USB->RS485 or USB->Ve.Direct(RS232) cable for best compatibility. Most FTDI/FT232R USB->serial also works (make sure it is not a fake if you don't want issues, as fakes do not have unique serialnumbers which cause problems). The FT232R already has a driver included in the VenusOS. **NB!  Only connect the Ground, Rx & Tx to the BMS** unless using a isolated cable like the Victron cables.
3. [Option] Automatic Installer: Download and copy the [latest release venus-data.tar.gz](https://github.com/Louisvdw/dbus-serialbattery/releases) to the root of a USB flash drive or SD card(SD car option not for Raspberry Pi as you already boot from it), plug the flash drive/SD into the Venus device and reboot. It will automatically extract and install to the correct locations and try the driver on any connected devices. (The Cerbo GX currently has an known issue where this install method is not working. It should be fixed in future VenusOS releases.)
4. Another [Option] is the SSH installer script ( Require [root access](https://www.victronenergy.com/live/ccgx:root_access) ): Log into your VenusOS device and run this script to install the latest version. This can also be used to update to the latest version. 
  > curl -s https://api.github.com/repos/Louisvdw/dbus-serialbattery/releases/latest | grep "browser_download_url.*gz" | cut -d : -f 2,3 | tr -d \\" | wget -O venus-data.tar.gz -qi - | tar -zxf venus-data.tar.gz -C /data
5. [Option] Manual install ( Require [root access](https://www.victronenergy.com/live/ccgx:root_access) ): 
    <details>
      <summary>Show details</summary>
   
      Use an FTP client that support SFTP to copy the driver files to the rooted VenusOS device. The files in the archive have to go into /data/ folder keeping the file structure from the archive as below. [Filezilla](https://filezilla-project.org/) is a good option.
       
      - copy the /etc/dbus-serialbattery folder from the archive to `/data/etc/`
      - copy rc.local to `/data/`
      - copy /conf/serial-starter.d to `/data/conf/`
      - change permissions to allow execute (rwxr-xr-x)
      - reboot your VenusOS device and check if your battery is connected
          
   > chmod 755 /data/rc.local /data/etc/dbus-serialbattery/dbus-serialbattery.py /data/etc/dbus-serialbattery/service/log/run /data/etc/dbus-serialbattery/service/run
   
     </details>
6. On your GX device you need to set DVCC On. All the Share Sense option can be Off. <img src="https://github.com/Louisvdw/dbus-serialbattery/blob/master/images/DVCC.png" alt="DVCC values" width="50%" height="50%">
7. The current versions use a hard coded current limit for the BMS (50A charge/60A discharge). If your battery cannot handle that please edit the MAX_BATTERY_CURRENT and MAX_BATTERY_DISCHARGE_CURRENT constants at the top of the file etc/dbus-serialbattery/utils.py . If you only need to lower these current limits, the latest VenusOS (2.65+) have to option to set a lower limit under the DVCC settings. The lowest of these values will be the limit used. There is an open [issue](https://github.com/Louisvdw/dbus-serialbattery/issues/4) to fix this. 
