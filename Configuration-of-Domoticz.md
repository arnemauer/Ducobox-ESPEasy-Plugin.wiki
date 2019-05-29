
**1. Create dummy hardware**\
Go to Setup -> Hardware\
If you already have a dummy device, skip this step and go to step 2.\
Name: anything, e.g. "Ele_Consumption" (this name is only used internally)\
Type: "Dummy (does nothing, use for virtual switches only)"\
Click on 'Add' 

**2. Create a sensor for receiving ventilationmode-value from DUCO gateway**\
Click on 'Create Virtual Sensors' from the table of hardware above\
Name: "VentilationModeReceiver" (this name is displayed on the dashboard etc.)\
Sensor type: "Custom" \
Axis Label: "mode" \
Click 'Ok' 

**3. Create a sensor for controlling the ventilationmode** \
Click on 'Create Virtual Sensors' from the table of hardware above \
Name: "VentilationMode" (this name is displayed on the dashboard etc.) \
Sensor type: "Switch" \
Click 'Ok' 
 
**4. Change settings of ventilationMode control device**
* Go to Switches and find device "VentilationMode".
* Click on "Edit"\
Switch Type: "Selector"\
Switch Icon: "Fan"\
Protected: "Off"\
Hide Off level: "On"\
Selector Levels:
<img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/domoticz-selector-level.jpg" width="500">

**5. Create dzVents scripts**
* Firstly we need to make a script that stores a global variable. You can only have one globaldata-script! If you already have a global Data-script you can add the variables to it.
* Go to Setup => more options => Events
* Click on "+" to add a new automation script
* Select "dzVents" => "Global Data"
* Replace the script with:

```
-- this scripts holds all the globally persistent variables and helper functions
-- see the documentation in the wiki
-- NOTE:
-- THERE CAN BE ONLY ONE global_data SCRIPT in your Domoticz install.

return {
	-- global persistent data
	data = {
		ventilationModeChangedByDucoBox = { initial = false }
	},

	-- global helper functions
	helpers = {
		myHelperFunction = function(domoticz)
			-- code
		end
	}
}

```

* Click on "+" to add a new automation script
* Select "dzVents" => "Minimal"
* Replace the script with:




