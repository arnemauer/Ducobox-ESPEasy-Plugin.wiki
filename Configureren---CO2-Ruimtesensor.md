De CO2 ruimtesensor/bedieningsschakelaar leest de CO2 PPM en de temperatuur uit. Om de CO2 PPM uit te lezen activeer je **tweemaal** de "External CO2 Sensor (CO2 & Temperature)"-plugin. Eenmaal voor het uitlezen van de CO2 waarde en eenmaal voor het uitlezen van de temperatuur.

# Configureren van External CO2 Sensor (P154) voor het uitlezen van CO2 PPM 

## Plugin activeren
Om de plugin te activeren volg je de volgende stappen:

* Ga naar het tabblad ‘**devices**’
* Klik op ‘**Add**’ bij een van de taken die leeg zijn
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task.jpg" width="550"></td></tr></table>

* Selecteer in de dropdown lijst ‘**DUCO Serial GW - External CO2 Sensor (CO2 & Temperature)**’
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task_select_plugin.jpg" width="550"></td></tr></table>


## Plugin configureren
* Om de plugin te configureren vul je de volgende velden in:
   * **Name**: geef de taak een naam (geen spaties en speciale tekens)
   * **Enabled**: vink dit vak aan om de plugin te activeren
   * **Sensor type**: selecteer "**CO2 Sensor (CO2 PPM)**"
   * **Sensor Node address**: vul hier het adres van je bedieningsschakelaar in. Je kan deze achterhalen in de Duco Network tool. Een alternatief is om door Trial-and-error vanaf adres 2 te kijken of er een geldige CO2 waarde binnenkomt (Ducobox is adres 1). 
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
# Configureren van External CO2 Sensor (P154) voor het uitlezen van temperatuur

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
   * **Sensor type**: selecteer "**CO2 Sensor (Temperature)**"
   * **Sensor Node address**: vul hier het adres van je bedieningsschakelaar in. Je kan deze achterhalen in de Duco Network tool. Een alternatief is om door Trial-and-error vanaf adres 2 te kijken of er een geldige temperatuur waarde binnenkomt (Ducobox is adres 1). 
   * **Log serial messages to syslog**: optioneel - als je dit aanvinkt kun je de seriële berichten van je Ducobox terugzien in de logs

<br />
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/BEDIENINGSSCHAKELAAR_CO2_TEMP_tasksettings.png" width="550"></td></tr></table>
 <br />

* Klik op ‘**Submit**’ om de gegevens op te slaan.
<br />

Binnen ongeveer 60 seconden zal de plugin de informatie opvragen bij de Ducobox. <br />
Wanneer je de 'devices' pagina opnieuw opent zie je de temperatuur van de CO2 bedieningsschakelaar onder het tabblad "**devices**". <br />
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/BEDIENINGSSCHAKELAAR_CO2_devicepage.png" width="550"></td></tr></table>

