### Features
The driver will act as Battery Monitor inside VenusOS and update the following values:
* State Of Charge
* Voltage
* Current 
* Power
* Can handle batteries with from 3 - 32 cells
* battery temperature
* min/max cell voltages
* raise alarms from the BMS
* available capacity
* history of charge cycles
* set battery parameters
    - Charge Voltage Limit(CVL)
    - Charge Current Limit(CCL)
    - Discharge Current Limit(DCL)
    - CVL (Battery Max) automatically adjusted by cell count * 3.45V
    - Battery Min automatically adjusted by cell count * 3.1V
<img src="https://github.com/Louisvdw/dbus-serialbattery/blob/master/images/GXvalues.png" alt="VenusOS values" width="50%" height="50%">
  
* Charge current control management.
  CCCM limits the charge/discharge current depending on the SOC
    - between 98% - 100% => 1A charge
    - between 95% - 97% => 4A charge
    - between 91% - 95% => 1/2 Max charge
    - else Max charge and Max discharge
      
    - between 30% - 35% => 1/2 Max discharge
    - between 20% - 30% => 1/4 Max discharge
    - below < 20% => 5A

<img src="https://github.com/Louisvdw/dbus-serialbattery/blob/master/images/VRMChargeLimits.png" alt="VenusOS values" width="50%" height="50%">
