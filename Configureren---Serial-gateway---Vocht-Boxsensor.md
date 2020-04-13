De Vocht boxsensor leest de luchtvochtigheid en temperatuur uit. Om de Vocht boxsensor uit te lezen activeer je de "Box Sensor - Temperature & humidity sensor"-plugin. 

# Configureren van Box Sensor - Temperature & humidity sensor (P153)

## Plugin activeren
Om de plugin te activeren volg je de volgende stappen:

* Ga naar het tabblad ‘**devices**’
* Klik op ‘**Add**’ bij een van de taken die leeg zijn
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task.jpg" width="550"></td></tr></table>

* Selecteer in de dropdown lijst ‘**DUCO Serial GW - Box Sensor - CO2 (temp) & humidity sensor (temp & hum)**’
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task_select_plugin.jpg" width="550"></td></tr></table>


## Plugin configureren
* Om de plugin te configureren vul je de volgende velden in:
   * **Name**: geef de taak een naam (geen spaties en speciale tekens)
   * **Enabled**: vink dit vak aan om de plugin te activeren
   * **Sensor type**: selecteer "**Humidity Sensor (Temperature & Humidity)**"
   * **Log serial messages to syslog**: optioneel - als je dit aanvinkt kun je de seriële berichten van je Ducobox terugzien in de logs

<br />
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/boxsensor_hum_temp_tasksettings.png" width="550"></td></tr></table>
 <br />

* Klik op ‘**Submit**’ om de gegevens op te slaan.
<br />

Binnen ongeveer 60 seconden zal de plugin de informatie opvragen bij de Ducobox. <br />
Wanneer je de 'devices' pagina opnieuw opent zie je de ventilatiestand onder het tabblad "**devices**". <br />
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/boxsensor_hum_temp_devicepage.png" width="550"></td></tr></table>







