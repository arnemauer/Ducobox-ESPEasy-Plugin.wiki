
## Hardware aanmaken in Domoticz
### **1. Dummy hardware aanmaken**
* Als je al een hardware dummy hebt ga dan naar stap 2.
* Open de Domoticz webpagina in je browser
* Open het menu **Setup ** en klik op **Hardware **
* Vul de volgende velden in: \
**Name**: een eigen gekozen naam, bijvoorbeeld "Virtual" (de naam wordt alleen intern in Domoticz gebruikt)\
**Type**: "Dummy (does nothing, use for virtual switches only)"
* Klik op '**Add**' 

### **2. Maak een virtuele sensor aan** 
* Klik op 'Create Virtual Sensors' in de hardware tabel 
* Vul de volgende velden in: \
**Name**: "Ventilatie" (deze naam zie je terug op het dashboard) \
**Sensor type**: "Switch" 
* Click 'Ok' 
 
### **3. Configureren van de schakelaar**
* Ga naar het tabblad **"Switches"** en zoek de schakelaar **"Ventilatie"**.
* Klik op** "Edit"**
* Fill in: \
**Switch Type**: "Selector"\
**Switch Icon**: "Fan"\
**Protected**: "Off"\
**Hide Off level**: "On"\
**Selector Levels**:


<img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/domoticz-selector-level.jpg" width="500">
