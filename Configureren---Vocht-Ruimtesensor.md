De vocht ruimtesensor/bedieningsschakelaar leest de vochtigheid en de temperatuur uit. <br />Om deze waarden uit te lezen activeer je de "External Humidity sensor"-plugin. 

# Configureren van External Humidity Sensor (P156) 

## Plugin activeren
Om de plugin te activeren volg je de volgende stappen:

* Ga naar het tabblad ‘**devices**’
* Klik op ‘**Add**’ bij een van de taken die leeg zijn
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task.jpg" width="550"></td></tr></table>

* Selecteer in de dropdown lijst ‘**DUCO Serial GW - External Humidity Sensor**’
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task_select_plugin.jpg" width="550"></td></tr></table>


## Plugin configureren
* Om de plugin te configureren vul je de volgende velden in:
   * **Name**: geef de taak een naam (geen spaties en speciale tekens)
   * **Enabled**: vink dit vak aan om de plugin te activeren
   * **Sensor Node address**: vul hier het adres van je bedieningsschakelaar in. Je kan deze achterhalen in de Duco Network tool. Een alternatief is om door Trial-and-error vanaf adres 2 te kijken of er een geldige temperatuur en vochtigheidswaarde binnenkomt (Ducobox is adres 1). 
   * **Log serial messages to syslog**: optioneel - als je dit aanvinkt kun je de seriële berichten van je Ducobox terugzien in de logs

<br />
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/BEDIENINGSSCHAKELAAR_HUMIDITY_tasksettings.png" width="550"></td></tr></table>
 <br />

* Klik op ‘**Submit**’ om de gegevens op te slaan.
<br />

Binnen ongeveer 60 seconden zal de plugin de informatie opvragen bij de Ducobox. <br />
Wanneer je de 'devices' pagina opnieuw opent zie je de temperatuur en vochtigheidspercentage onder het tabblad "**devices**". <br />

<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/BEDIENINGSSCHAKELAAR_HUMIDITY_devicepage.png" width="550"></td></tr></table>

<br /><br />