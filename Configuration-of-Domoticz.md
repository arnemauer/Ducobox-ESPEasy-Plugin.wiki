
**1. Create dummy hardware**\
Go to Setup -> Hardware\
If you already have a dummy device, skip this step and go to step 2.\
Name: anything, e.g. "Ele_Consumption" (this name is only used internally)\
Type: "Dummy (does nothing, use for virtual switches only)"\
Click on 'Add' \

**2. Create a sensor for receiving ventilationmode-value from DUCO gateway**\
Click on 'Create Virtual Sensors' from the table of hardware above\
Name: "VentilationModeReceiver" (this name is displayed on the dashboard etc.)\
Sensor type: "Custom" \
Axis Label: "mode" \
Click 'Ok' \

**3. Create a sensor for controlling the ventilationmode** \
Click on 'Create Virtual Sensors' from the table of hardware above \
Name: "VentilationMode" (this name is displayed on the dashboard etc.) \
Sensor type: "Switch" \
Click 'Ok' \
 
**4. Change settings of ventilationMode control device**\
* Go to Switches and find device "VentilationMode".\
* Click on "Edit"\
Switch Type: "Selector"\
Switch Icon: "Fan"\
Protected: "Off"\
Hide Off level: "On"\
Selector Levels:\
<img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/domoticz-selector-level.jpg" width="500">





