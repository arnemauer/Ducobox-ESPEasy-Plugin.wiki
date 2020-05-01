
## Hardware aanmaken in Domoticz
### **1. Dummy hardware aanmaken**
Als je al een hardware dummy hebt ga dan naar stap 2.

<img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/manual/domoticz_hardware_dummy.png" width="600">

* Open de Domoticz webpagina in je browser
* Open het menu **Setup** en klik op **Hardware**
* Vul de volgende velden in: \
**Enabled**: zet het schuifje op groen\
**Name**: een eigen gekozen naam, bijvoorbeeld "Virtual" (de naam wordt alleen intern in Domoticz gebruikt)\
**Type**: selecteer "Dummy (does nothing, use for virtual switches only)"

* Klik op '**Add**' 
<img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/manual/domoticz_hardware_add_dummy.png" width="600">


### **2. Maak een virtuele sensor aan** 
* Klik op **'Create Virtual Sensors'** in de hardware tabel 
<img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/manual/domoticz_hardware_dummy.png" width="600">
<br /><br />

* Vul de volgende velden in: \
**Name**: "Ventilatie" (deze naam zie je terug op het dashboard) \
**Sensor type**: "Switch" 
* Klik op **'Ok'**
<img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/manual/domoticz_hardware_create_virtual_sensor.png" width="300">


 
### **3. Configureren van de schakelaar**
* Ga naar het tabblad **"Switches"** en zoek de schakelaar **"Ventilatie"**.
<img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/manual/domoticz_switches_new_virtual_sensor.png" width="600">

* Klik op **"Edit"**
* Vul de volgende velden in: \
**Switch Type**: "Selector"\
**Switch Icon**: "Fan"\
**Protected**: "Off"\
**Hide Off level**: "On"\
**Selector Levels**: voeg opeenvolgend de volgende waarden toe in **"Level name:"** en klik op **"Add"**\
_Level 0_  => OFF (NA)\
_Level 10_ => AUTO\
_Level 20_ => LOW\
_Level 30_ => MIDDLE\ 
_Level 40_ => HIGH\
_Level 50_ => NOTHOME\
 \
**Selector actions:** Voeg de onderstaande url's toe bij het juiste level. Past xxx.xxx.xxx.xxx aan naar het ip-adres van jou gateway.\
_Level 10_ => http://xxx.xxx.xxx.xxx/tools?cmd=VENTMODE,AUTO \
_Level 20_ => http://xxx.xxx.xxx.xxx/tools?cmd=VENTMODE,LOW \
_Level 30_ => http://xxx.xxx.xxx.xxx/tools?cmd=VENTMODE,MIDDLE \
_Level 40_ => http://xxx.xxx.xxx.xxx/tools?cmd=VENTMODE,HIGH \
_Level 50_ => http://xxx.xxx.xxx.xxx/tools?cmd=VENTMODE,NOTHOME 

<img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/manual/domoticz_switches_ventilation_configuration.png" width="500">

### **4. Configureren van rules in de gateway**
* Open de gateway webpagina in je browser
* Ga naar het tabblad **'Tools'** en klik op **'Advanced'**
* Vink "Rules" aan

<img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/manual/domoticz_gateway_rules_settings.png" width="600">

* Klik op **'Submit'**


