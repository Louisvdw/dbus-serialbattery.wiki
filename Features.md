## Features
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
* remaining capacity
* total Ah drawn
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
    - between 99% - 100% => 5A charge
    - between 95% - 98% => 1/4 Max charge
    - between 91% - 95% => 1/2 Max charge
    
    - 30% - 91% => Max charge and Max discharge
      
    - between 20% - 30% => 1/2 Max discharge
    - between 10% - 20% => 1/4 Max discharge
    - below <= 10% => 5A

<img src="https://github.com/Louisvdw/dbus-serialbattery/blob/master/images/VRMChargeLimits.png" alt="VenusOS values" width="50%" height="50%">



| Feature | JBD/LLT | Daly | ANT | MNB | JKBMS | RENOGY |
| ---: | --- | --- | --- | --- | --- | --- |
| State Of Charge | Yes | Yes | Yes | Yes | Yes | Yes |
| Voltage | Yes | Yes | Yes | Yes | Yes | Yes |
| Current | Yes | Yes | Yes | Yes | Yes | Yes |
| Power | Yes | Yes | Yes | Yes | Yes | Yes |
| battery temperature | Yes | Yes | Yes | Yes | Yes | Yes |
| min/max cell voltages | Yes | Yes | Yes | Yes | Yes | Yes |
| raise alarms from the BMS | Yes | ~~No~~ | Yes | Yes | Yes | Yes |
| available capacity | Yes | Yes | Yes | Yes | Yes | Yes |
| remaining capacity | Yes | Yes | Yes | Yes | Yes | Yes |
| total Ah drawn | ~~No~~ | ~~No~~ | Yes | ~~No~~ | ~~No~~ | ~~No~~ |
| history of charge cycles | Yes | Yes | Yes | Yes | Yes | Yes |
| set battery parameters | Fixed | Fixed | Fixed | Fixed | Fixed | Fixed |
| Charge current control | Yes | Yes | Yes | Yes | Yes | Yes |
