# dbus-serialbattery
This is a driver for VenusOS devices (any GX device sold by Victron or a Raspberry Pi running the VenusOS image). 

The driver will communicate with a Battery Management System (BMS) that support serial communication (RS232 or RS485) 
Modbus RTU type commands and publish this data to the dbus used by VenusOS. The main purpose is to supply up to date State Of Charge (SOC) values
to the inverter, but many extra parameters is also published if available from the BMS.

Donations:

If you would like to donate to this project, you can buy me a Ko-Fi. Get in contact if you would like to donate hardware.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Z8Z73LCW1) or using [Paypal.me](https://paypal.me/innernet)


Driver support:
## !NB! driver is not yet compatible with VenusOS 2.8. 
 * GX device running VenusOS version 2.40 or later. 

 * LLT Power BMS
 * Jiabaida JDB BMS
 * Overkill Solar BMS
 * Smart Daly BMS (not the 3/4 cell version yet)
 * ANT BMS

<img src="https://github.com/Louisvdw/dbus-serialbattery/blob/master/images/GXvalues.png" alt="VenusOS values" width="50%" height="50%">
<img src="https://github.com/Louisvdw/dbus-serialbattery/blob/master/images/VRMChargeLimits.png" alt="VenusOS values" width="50%" height="50%">

