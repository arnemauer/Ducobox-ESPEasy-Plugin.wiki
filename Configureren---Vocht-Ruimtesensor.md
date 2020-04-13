De vocht ruimtesensor/bedieningsschakelaar leest de vochtigheid en de temperatuur uit. Om deze waarden uit te lezen activeer je de "External Humidity sensor"-plugin. Eenmaal voor het uitlezen van de CO2 waarde en eenmaal voor het uitlezen van de temperatuur.

# Configureren van External Humidity Sensor (P156) 

## Plugin activeren
Om de plugin te activeren volg je de volgende stappen:

* Ga naar het tabblad ‘**devices**’
* Klik op ‘**Add**’ bij een van de taken die leeg zijn
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task.jpg" width="550"></td></tr></table>

* Selecteer in de dropdown lijst ‘**External CO2 Sensor (CO2 & Temperature)**’
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task_select_plugin.jpg" width="550"></td></tr></table>


## Plugin configureren
* Om de plugin te configureren vul je de volgende velden in:
   * **Name**: geef de taak een naam (geen spaties en speciale tekens)
   * **Enabled**: vink dit vak aan om de plugin te activeren
   * **Sensor type**: selecteer "**CO2 Sensor (CO2 PPM)**"
   * **Log serial messages to syslog**: optioneel - als je dit aanvinkt kun je de seriële berichten van je Ducobox terugzien in de logs

<br />
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/BEDIENINGSSCHAKELAAR_CO2_CO2_tasksettings.png" width="550"></td></tr></table>
 <br />

* Klik op ‘**Submit**’ om de gegevens op te slaan.
<br />

Binnen ongeveer 60 seconden zal de plugin de informatie opvragen bij de Ducobox. <br />
Wanneer je de 'devices' pagina opnieuw opent zie je de CO2 PPM onder het tabblad "**devices**". <br />

<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/BEDIENINGSSCHAKELAAR_CO2_devicepage.png" width="550"></td></tr></table>

<br /><br />