## NB!! Before you begin
The driver currently implement some hard limits. Make sure your device is set up correctly and can handle these limits before you install.
 * 50A charge (to lower this see 2. below Settings for your GX)
 * 60A discharge (to lower this see 2. below Settings for your GX)
 * 3.1V min cell voltage
 * 3.45V max cell voltage

The cell voltages is used along with the cell count to set the battery voltage(e.g. for 16cells your battery min voltage will be 3.1x16=49.6V and max coltage 3.45x16=55.2V

## Settings for your GX device
1. You need to have a VenusOS device set up and running on your GX system (VenusGX, Cerbo, Raspberry Pi, etc.) and connected to your inverter. 
In [VRM](https://vrm.victronenergy.com/) look under the device list under your installation. If you can see the Gateway (GX) and Ve.Bus System (inverter) then your GX is ready.
2. On your GX device you need to set DVCC On. All the Share Sense option can be Off. If your battery works with lower limits, enable Limit Charge Current , Limit managed battery Charge Voltage and set the lower values as required. You can also enable Limit inverter power for Discharge Current limit under ESS. These settings will be remembered between updates. **require VenusOS (2.65+)**
<img src="https://github.com/Louisvdw/dbus-serialbattery/blob/master/images/DVCC.png" alt="DVCC values" width="50%" height="50%">

3. You also need to connect your BMS to the VenusOS device using a serial interface. Use a Victron branded USB->RS485 or USB->Ve.Direct(RS232) cable for best compatibility. Most FTDI/FT232R USB->serial also works (make sure it is not a fake if you don't want issues, as fakes do not have unique serialnumbers which cause problems). The FT232R already has a driver included in the VenusOS. **NB!  Only connect the Ground, Rx & Tx to the BMS** unless using a isolated cable like the Victron cables.


## To install or Update
**CerboGX users cannot use the the Automatic installer**

### Automatic Installer option: 
1. Download and copy the [latest release venus-data.tar.gz](https://github.com/Louisvdw/dbus-serialbattery/releases) to the root of a USB flash drive that is in Fat32 format. (A SD card is also an option for GX devices, but not for Raspberry Pi)
2. Plug the flash drive/SD into the Venus device and reboot. It will automatically extract and install to the correct locations and try the driver on any connected devices. 

(The Cerbo GX currently has an known issue where this install method is not working. It should be fixed in future VenusOS releases.)


### SSH installer script option:
**( Require [root access](https://www.victronenergy.com/live/ccgx:root_access) )**
1. Log into your VenusOS device using a SSH client like Putty or bash 
2. Run these commands to install or update to the latest release version. 
  > wget https://raw.githubusercontent.com/Louisvdw/dbus-serialbattery/master/etc/dbus-serialbattery/installrelease.sh

  > sh installrelease.sh


### install Spesific version/testing option:
**( Require [root access](https://www.victronenergy.com/live/ccgx:root_access) )**
1. Log into your VenusOS device using a SSH client like Putty or bash 
2. Download the version you need using the command below replacing the URL with the link to the venus-data.tar.gz version you need
  > wget _**venus-data-URL**_
3. Run this script command to install the update from the same location 
  > tar -zxf venus-data.tar.gz -C /data


## Disable the driver

### Disable
You can disable the driver so that it will not be run by the GX device. 
To do that run the following command in SSH.
 > sh /data/etc/dbus-serialbattery/disabledriver.sh

### Enable
To enable the driver again you can run the installer
 > sh /data/etc/dbus-serialbattery/installrelease.sh

***


## How to increase the default limits
The driver currently use a fixed upper current limit for the BMS:
* 50A charge
* 60A discharge 

If you require more current and your battery can handle that, you can make changes to the source code for that. (Note any updates will override this change)

Edit the source to update the constants.
/data/etc/dbus-serialbattery/utils.py

`MAX_BATTERY_CURRENT = 50.0`

`MAX_BATTERY_DISCHARGE_CURRENT = 60.0`

There is an open [issue](https://github.com/Louisvdw/dbus-serialbattery/issues/4) to fix this fixed upper limit. 
